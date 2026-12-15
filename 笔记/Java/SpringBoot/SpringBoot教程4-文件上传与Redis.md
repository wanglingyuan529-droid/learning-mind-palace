# Spring Boot 教程 4：实战——文件上传、OSS 与 Redis 登录优化

> 对应课程「实战篇 23-29」。
> 目标：把文件上传（本地 + 阿里云 OSS）做通，再用 Redis 解决 JWT「令牌无法主动失效」的问题。
> 本教程实测环境：**JDK 27 + Spring Boot 4.2.0 + Redis 7（Docker）+ MariaDB 13.1.2**。

---

## 第 1 章 文件上传：本地存储

### 1.1 需求

用户上传头像 / 文章封面图。

```
POST /file/upload      (multipart/form-data, 字段名 file)
→ {"code":200,"data":"/uploads/xxx.png"}
```

### 1.2 前置：两个配置

**application.yml**：

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB        # 单个文件上限
      max-request-size: 10MB     # 整个请求上限（多文件时总大小）

app:
  upload:
    dir: /tmp/sb-uploads         # 上传目录（生产环境换成挂载盘路径）
```

**默认上限是 1MB**，不配的话传大图直接 `MaxUploadSizeExceededException`。

### 1.3 Controller

```java
@RestController
@RequestMapping("/file")
public class FileController {

    @Value("${app.upload.dir}")
    private String uploadDir;

    @PostMapping("/upload")
    public Result<String> upload(MultipartFile file) throws IOException {
        if (file == null || file.isEmpty()) {
            throw new BizException("文件不能为空");
        }
        // 1. 取扩展名（lastIndexOf 找不到返回 -1）
        String original = file.getOriginalFilename();
        int dot = original.lastIndexOf(".");
        String ext = dot >= 0 ? original.substring(dot) : "";

        // 2. 用 UUID 重命名，防重名 + 防路径穿越攻击
        String name = UUID.randomUUID().toString().replace("-", "") + ext;

        // 3. 确保目录存在
        File dir = new File(uploadDir);
        if (!dir.exists() && !dir.mkdirs()) {
            throw new BizException("创建上传目录失败");
        }

        // 4. 保存
        file.transferTo(new File(dir, name));

        // 5. 返回访问路径（不是磁盘路径！）
        return Result.ok("/uploads/" + name);
    }
}
```

**为什么用 UUID 而不是原文件名**：

- 两个用户都传 `a.png`，后传的会覆盖前传的
- 原文件名可能含 `../`（路径穿越），如 `../../etc/passwd`
- 中文名、空格、特殊字符会让 URL 很难处理

### 1.4 让文件能被访问：静态资源映射

`/uploads/xxx.png` 这个 URL 默认是访问不到的——Spring 只映射 classpath 下的静态资源。要把「磁盘目录」暴露成 URL：

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Value("${app.upload.dir}")
    private String uploadDir;

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/uploads/**")
                .addResourceLocations("file:" + uploadDir + "/");
    }
}
```

**注意 `file:` 前缀和结尾的 `/`**，缺一个就是 404。

### 1.5 实测

```bash
# 1. 先登录拿 token（上传接口要认证）
TOKEN=$(curl -s -X POST http://localhost:8082/user/login \
  -H "Content-Type: application/json" \
  -d '{"username":"zhangsan","password":"123456"}' | jq -r .data)

# 2. 上传
echo "hello spring boot upload" > /tmp/upload-test.txt
curl -s -X POST http://localhost:8082/file/upload \
  -F "file=@/tmp/upload-test.txt" \
  -H "Authorization: Bearer $TOKEN"
```

返回：

```json
{"code":200,"data":"/uploads/1de056c310204c82aa63088673c56cc2.txt","message":"操作成功"}
```

验证文件落盘 + 能通过 URL 访问：

```bash
ls /tmp/sb-uploads/
# 1de056c310204c82aa63088673c56cc2.txt

curl http://localhost:8082/uploads/1de056c310204c82aa63088673c56cc2.txt
# hello spring boot upload
```

未认证上传：

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:8082/file/upload -F "file=@/tmp/upload-test.txt"
# 401
```

---

## 第 2 章 文件上传：阿里云 OSS

> ⚠️ **§2.1、§2.2 必须看视频**（实战篇 24-26）。
> AccessKey 要在阿里云控制台创建，文字教程替代不了控制台操作；而且 AccessKey 属于敏感凭据，**不要提交到 Git**。

### 2.1 OSS 是什么

阿里云对象存储。可以理解为一个「无限大的网盘」，文件通过 HTTP 直接访问。

**为什么不存本地**：

| 本地存储 | OSS |
|----------|-----|
| 单机磁盘，扩容麻烦 | 容量无上限 |
| 多台服务器无法共享 | 任意服务器都能访问 |
| 备份、CDN 要自己搞 | 自带 CDN 和多副本 |
| 服务器挂了文件就没了 | 99.9999999999% 持久性 |

### 2.2 准备工作（必须看视频 24）

1. 开通 OSS 服务
2. 创建 Bucket（选地域，如「华东1 杭州」）
3. 创建 AccessKey（RAM 用户，**只给 OSS 权限**，别用主账号 AK）
4. 记下 4 个值：`endpoint`、`bucketName`、`accessKeyId`、`accessKeySecret`

### 2.3 依赖

```xml
<dependency>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-sdk-oss</artifactId>
    <version>3.18.5</version>
</dependency>
```

> 上面的版本是 2026 年查到的 OSS SDK 最新版（旧教程写 3.17.x/3.16.x）。
> JDK 9+ 还需要 `jaxb-api`（SDK 内部依赖，通常 spring-boot 自带；报 `ClassNotFoundException: javax.xml.bind.JAXBException` 时再加）。

### 2.4 配置

**application.yml**：

```yaml
aliyun:
  oss:
    endpoint: oss-cn-hangzhou.aliyuncs.com
    bucket-name: your-bucket-name
    aksk: ${ALIYUN_AK_SK:}      # ← 从环境变量读，禁止硬编码
```

> **安全红线**：AccessKey 写进配置文件再提交到 Git = 泄露。
> 生产环境用环境变量、配置中心或 RAM 角色；本地开发用 `-Daliyun.ak=xxx` 或 IDEA 运行配置的环境变量。

### 2.5 工具类

```java
@Component
public class AliOssUtil {

    private final OSS ossClient;
    private final String bucketName;

    public AliOssUtil(@Value("${aliyun.oss.endpoint}") String endpoint,
                      @Value("${aliyun.oss.bucket-name}") String bucketName,
                      @Value("${aliyun.oss.aksk}") String aksk) {
        // aksk 格式：accessKeyId:accessKeySecret
        String[] arr = aksk.split(":");
        this.ossClient = new OSSClientBuilder().build(endpoint, arr[0], arr.length > 1 ? arr[1] : "");
        this.bucketName = bucketName;
    }

    /** 上传字节数组，返回公网 URL */
    public String upload(byte[] bytes, String objectName) {
        ossClient.putObject(bucketName, objectName, new ByteArrayInputStream(bytes));
        // 公网访问格式：https://<bucket>.<endpoint>/<objectName>
        return "https://" + bucketName + "." + endpoint.replace("http://", "").replace("https://", "") + "/" + objectName;
    }

    @PreDestroy
    public void shutDown() {
        if (ossClient != null) ossClient.shutdown();
    }
}
```

### 2.6 Controller（把本地存储换成 OSS）

```java
@PostMapping("/upload")
public Result<String> upload(MultipartFile file) throws IOException {
    if (file == null || file.isEmpty()) {
        throw new BizException("文件不能为空");
    }
    String original = file.getOriginalFilename();
    String ext = original.substring(original.lastIndexOf("."));
    String objectName = UUID.randomUUID().toString().replace("-", "") + ext;

    // 改这一行：本地目录 → OSS
    String url = aliOssUtil.upload(file.getBytes(), objectName);

    return Result.ok(url);
}
```

**就改一行**——这就是分层的意义：Controller 只负责「拿到文件、算文件名、调存储」，存哪由 Service/Util 决定。

> 💬 课程「实战篇 25/26」演示了 OSS 上传的实际效果和报错排查，**建议看视频**（尤其桶权限、跨域 CORS 配置）。

---

## 第 3 章 登录优化：为什么需要 Redis

### 3.1 纯 JWT 的问题

本篇第 1 节之前写的认证（教程 4 的篇 3）：**JWT 签出去就管不了**。

| 场景 | 纯 JWT 的行为 |
|------|--------------|
| 用户点「退出登录」 | token 仍然有效，直到过期 |
| 管理员封禁用户 | 封了也没用，token 还能用到过期 |
| 用户改了密码 | 旧 token 还是能访问（改密码防的是「密码泄露」，但已经发出去的 token 没失效） |
| 需要「在线用户列表」 | 查不到，JWT 是自包含的 |

**JWT 的 expiry 是签在 token 里的，服务器不存状态**——这正是它无状态、好扩展的原因，但代价就是「无法主动失效」。

### 3.2 解决方案：Redis 存一份

```
登录成功 → 生成 JWT → 同时写 Redis：key = token, value = userId, TTL = 2h
请求进来 → 拦截器先查 Redis：存在才放行，不存在直接 401
退出登录 → 删 Redis 里的 key → token 立即失效
```

**本质**：把「无状态令牌」变成「有状态白名单」。JWT 负责携带信息，Redis 负责判断有效性。

**白名单 vs 黑名单**：

| 方案 | 存什么 | 优点 | 缺点 |
|------|--------|------|------|
| 白名单（课程用） | 有效的 token | 退出/封禁立即生效 | 每个请求都查 Redis |
| 黑名单 | 已失效的 token | 请求少时快 | 要等 token 过期才能清 |

### 3.3 坑

- **TTL 必须设**：不设的话 Redis 里的 key 永远在，内存会涨
- **key 命名要规范**：`sb:token:<token>`（项目前缀 + 类型 + 标识）
- **token 太长**：JWT 约 200 字符当 key 没问题，但别拿超长字符串当 key
- **Redis 挂了怎么办**：拦截器里 catch 异常，降级为「只验 JWT 签名」（可用性优先），或者直接 503（安全优先）。课程没讲，实际项目要定策略

---

## 第 4 章 Spring Boot 集成 Redis

### 4.1 安装 Redis

```bash
# Arch Linux
sudo pacman -S --noconfirm redis && sudo systemctl start redis

# Ubuntu / Debian
sudo apt install -y redis-server && sudo systemctl start redis-server

# 或者 Docker（本机实测用这个，最省事）
docker run -d --name redis-sb -p 6379:6379 redis:7
```

验证：

```bash
docker exec redis-sb redis-cli ping     # PONG
```

### 4.2 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

> 版本由 parent 管理（SB 4.2.0 对应 spring-data-redis 4.x），**不要自己写 version**。

### 4.3 配置（★SB3 起配置项改名了★）

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      # password:          # 有密码才配
      # database: 0        # 默认 0 号库
      timeout: 3000ms
```

**版本对比**：

| Spring Boot | 配置前缀 |
|-------------|---------|
| 2.x | `spring.redis.host` |
| **3.x / 4.x** | **`spring.data.redis.host`** |

旧教程照抄 `spring.redis.*` 在 SB4 下**不报错但也不生效**（连默认 localhost:6379），这是最阴的坑之一。

### 4.4 RedisTemplate 选哪个

| 模板 | key/value 类型 | 用途 |
|------|----------------|------|
| `RedisTemplate<Object, Object>` | JDK 序列化 | 存对象，但 key 是乱码 |
| **`StringRedisTemplate`** | **String** | **推荐**，key 可读，存 JSON |

Spring Boot 自动配置了 `StringRedisTemplate`，直接 `@Autowired` 注入即可，不用自己写配置类。

### 4.5 登录接口：写 Redis

```java
@PostMapping("/login")
public Result<String> login(@RequestBody @Validated LoginDTO dto) {
    User user = userMapper.selectOne(
            Wrappers.<User>lambdaQuery().eq(User::getUsername, dto.getUsername()));
    if (user == null) throw new BizException("用户名错误");

    String md5 = DigestUtils.md5DigestAsHex(dto.getPassword().getBytes());
    if (!md5.equals(user.getPassword())) throw new BizException("密码错误");

    String token = jwtUtil.create(user.getId(), user.getUsername());

    // ★登录成功：token 存 Redis，2 小时过期
    redis.opsForValue().set("sb:token:" + token, String.valueOf(user.getId()), Duration.ofHours(2));

    return Result.ok(token);
}
```

### 4.6 拦截器：查 Redis

```java
@Component
public class AuthInterceptor implements HandlerInterceptor {

    private final StringRedisTemplate redis;

    public AuthInterceptor(StringRedisTemplate redis) {
        this.redis = redis;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String auth = request.getHeader("Authorization");
        if (auth == null || !auth.startsWith("Bearer ")) {
            response.setStatus(401);
            return false;
        }
        String token = auth.substring(7);
        String userId = redis.opsForValue().get("sb:token:" + token);
        if (userId == null) {
            response.setStatus(401);        // 已退出登录 / 已失效
            return false;
        }
        UserContext.set(Long.valueOf(userId));
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse resp,
                                Object handler, Exception ex) {
        UserContext.clear();
    }
}
```

### 4.7 实测

```
登录成功：
{"code":200,"data":"eyJhbGciOiJIUzM4NCJ9.eyJzdWIiOiIxIiwidXNlcm5hbWUiOiJ6aGFuZ3NhbiIsImlhdCI6MTc5Njk4MzY2OCwiZXhwIjoxNzk2OTkwODY4fQ.R_TNqdsW...","message":"操作成功"}

Redis 里的 key：
docker exec redis-sb redis-cli keys 'sb:token:*'
sb:token:eyJhbGciOiJIUzM4NCJ9.eyJzdWIiOiIxIiwidXNlcm5hbWUiOiJ6aGFuZ3Nhbi...

带 token 访问：
GET /user/userInfo  -H "Authorization: Bearer <token>"
{"code":200,"data":{"id":1,"username":"zhangsan","nickname":"张三","email":"zhangsan@example.com"}}
```

> 🎯 **一个意外的实测发现**：token header 解出来是 `{"alg":"HS384"}`，不是 HS256。
> 原因：`signWith(key)` 会**按 key 的长度自动选算法**——32 字节 → HS256，48 字节 → HS384，64 字节 → HS512。
> 教程里 secret 写了 60 字符，所以自动选了 HS384。想固定 HS256 就写 `signWith(key, Jwts.SIG.HS256)`。

---

## 第 5 章 Redis 主动失效

### 5.1 退出登录

```java
@PostMapping("/logout")
public Result<Void> logout(@RequestHeader("Authorization") String auth) {
    // 删掉 Redis 里的 token，令牌立即失效
    redis.delete("sb:token:" + auth.substring(7));
    return Result.ok();
}
```

### 5.2 实测

```
退出登录：
POST /user/logout  -H "Authorization: Bearer <token>"
{"code":200,"data":null,"message":"操作成功"}

再访问（同一个 token）：
POST /user/userInfo  -H "Authorization: Bearer <token>"
HTTP 401

Redis：
docker exec redis-sb redis-cli keys 'sb:token:*'
(空)
```

**同一个 token，退出前 200，退出后 401** —— 这就是「主动失效」。

### 5.3 改密码后让旧 token 失效

```java
@PutMapping("/updatePassword")
public Result<Void> updatePassword(@RequestBody UpdatePwdDTO dto,
                                   @RequestHeader("Authorization") String auth) {
    // 1. 校验旧密码
    // 2. 更新密码 MD5
    // 3. ★删掉当前 token
    redis.delete("sb:token:" + auth.substring(7));
    return Result.ok("密码已修改，请重新登录");
}
```

**局限**：只删了「当前这次请求带的 token」。如果用户在两台设备都登录了，另一台的 token 还在（各自的 key 不同）。

**完整方案**（项目里常见）：用「版本号」——用户表加一列 `token_version`，改密码时 +1；拦截器除了查 Redis，还比对 token 里的版本和库里的是否一致。课程没讲，知道有这回事就行。

### 5.4 坑清单

| 坑 | 后果 | 解决 |
|----|------|------|
| `spring.redis.*` | SB4 不生效，连默认地址 | 改 `spring.data.redis.*` |
| set 不带 TTL | Redis 内存涨满 | 第三个参数传 `Duration` |
| 拦截器里查 Redis 抛异常不 catch | Redis 挂了整个服务 503 | 明确降级策略 |
| 退出登录只删本地缓存 | token 仍然有效 | 必须删 Redis |
| 用 `RedisTemplate` 存字符串 | key 是二进制乱码，没法排查 | 用 `StringRedisTemplate` |

---

## 本篇小结：文件与登录优化全景

```
文件上传
  本地：MultipartFile → UUID 重命名 → transferTo(磁盘) → 静态映射 /uploads/**
  OSS ：MultipartFile → UUID 重命名 → aliOssUtil.upload → 返回 https://<bucket>.<endpoint>/xxx

登录优化
  login  → 生成 JWT → Redis.set("sb:token:"+token, userId, 2h) → 返回 token
  request → 拦截器：Redis.get("sb:token:"+token) 有则放行，无则 401
  logout → Redis.delete("sb:token:"+token) → token 立即失效
```

## 本篇速查表

| 需求 | 做法 |
|------|------|
| 上传文件 | `MultipartFile.transferTo(File)` |
| 文件大小 | `spring.servlet.multipart.max-file-size`（默认 1MB） |
| 防重名/防穿越 | `UUID.randomUUID()` + 保留扩展名 |
| 磁盘目录变 URL | `addResourceHandlers` + `file:` 前缀 |
| OSS SDK | `aliyun-sdk-oss:3.18.5` |
| OSS 上传 | `ossClient.putObject(bucket, objectName, new ByteArrayInputStream(bytes))` |
| Redis 依赖 | `spring-boot-starter-data-redis` |
| Redis 配置 | `spring.data.redis.host`（**不是** `spring.redis`） |
| 存值带过期 | `redis.opsForValue().set(key, val, Duration.ofHours(2))` |
| 删 key | `redis.delete(key)` |
| 主动失效 | 拦截器查 Redis 白名单 |

## 下一篇

实战篇 30-33：项目部署（jar 包 + 服务器）、属性配置的 3 种方式、多环境开发（`application-dev.yml` / `spring.profiles.group`）。
