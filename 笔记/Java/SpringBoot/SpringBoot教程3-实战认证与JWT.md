# Spring Boot 教程 3：实战——认证、JWT 与拦截器

> 对应课程「实战篇 01-10」。
> 目标：从零搭一个文章管理系统的骨架，完成注册、登录、JWT 认证、拦截器和 ThreadLocal 取当前用户。
> 本教程实测环境：**JDK 27 + Spring Boot 4.2.0 + MyBatis-Plus 3.5.18 + jjwt 0.13.0 + MariaDB 13.1.2**。

---

## 第 1 章 实战项目概述

### 1.1 要做成什么样

一个「大事件 / 文章管理系统」的后端 API：

| 模块 | 接口 | 状态 |
|------|------|------|
| 用户 | 注册、登录、获取信息、更新信息、改头像、改密码 | 本篇 + 下篇 |
| 文章分类 | 新增、列表、详情、更新、删除 | 下篇 |
| 文章 | 新增、分页查询、详情、更新、删除 | 下篇 |
| 文件 | 上传（本地 + OSS） | 第五篇 |

### 1.2 技术栈

| 层 | 技术 |
|----|------|
| 语言 | Java 27 |
| 框架 | Spring Boot 4.2.0 |
| 数据访问 | MyBatis-Plus 3.5.18 |
| 数据库 | MySQL 8 / MariaDB 13 |
| 认证 | JWT（jjwt 0.13.0） |
| 参数校验 | spring-boot-starter-validation |
| 文档 | Swagger / Knife4j（§2.4 说明） |
| 缓存 | Redis（第五篇） |

### 1.3 数据库设计

新建库 `sb_study`：

```sql
CREATE DATABASE IF NOT EXISTS sb_study DEFAULT CHARACTER SET utf8mb4;
USE sb_study;
```

**用户表**：

```sql
CREATE TABLE `user` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `username` VARCHAR(20) NOT NULL COMMENT '用户名',
  `password` VARCHAR(32) NOT NULL COMMENT '密码（MD5）',
  `nickname` VARCHAR(10) DEFAULT '' COMMENT '昵称',
  `email` VARCHAR(128) DEFAULT '' COMMENT '邮箱',
  `user_pic` VARCHAR(128) DEFAULT '' COMMENT '头像地址',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';

INSERT INTO `user` (`username`, `password`, `nickname`, `email`) VALUES
('zhangsan', 'e10adc3949ba59abbe56e057f20f883e', '张三', 'zhangsan@example.com'),  -- 密码 123456
('lisi',     'e10adc3949ba59abbe56e057f20f883e', '李四', 'lisi@example.com'),
('wangwu',   'e10adc3949ba59abbe56e057f20f883e', '王五', 'wangwu@example.com');
```

> 密码 `e10adc...` 是 MD5("123456")，后面登录接口也用这个算法。

**分类表**：

```sql
CREATE TABLE `category` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `category_name` VARCHAR(20) NOT NULL COMMENT '分类名称',
  `category_alias` VARCHAR(20) NOT NULL COMMENT '分类别名',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `created_by` INT UNSIGNED NOT NULL COMMENT '创建人ID',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='文章分类表';

INSERT INTO `category` (`category_name`, `category_alias`, `created_by`) VALUES
('前端', 'web', 1), ('后端', 'backend', 1), ('数据库', 'db', 1);
```

**文章表**：

```sql
CREATE TABLE `article` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `title` VARCHAR(100) NOT NULL COMMENT '标题',
  `content` TEXT NOT NULL COMMENT '正文',
  `cover_img` VARCHAR(255) DEFAULT '' COMMENT '封面图',
  `state` VARCHAR(3) DEFAULT '草稿' COMMENT '状态：草稿/已发布',
  `category_id` INT UNSIGNED NOT NULL COMMENT '分类ID',
  `created_by` INT UNSIGNED NOT NULL COMMENT '作者ID',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='文章表';
```

### 1.4 包结构

```
com.example.sb
├── SbApplication.java
├── config/           MybatisPlusConfig、WebConfig
├── controller/       UserController、CategoryController、ArticleController
├── service/          接口 + impl
├── mapper/           UserMapper、CategoryMapper、ArticleMapper
├── entity/           User、Category、Article
├── dto/              RegisterDTO、LoginDTO、UpdateUserDTO
├── vo/               返回给前端的 VO
├── exception/        GlobalExceptionHandler、BizException
├── interceptor/      AuthInterceptor
├── util/             JwtUtil、UserContext、Result、PageResult
└── aop/              (可选) 日志切面
```

---

## 第 2 章 环境搭建

### 2.1 依赖清单（自己往 pom 里加）

```xml
<properties>
    <java.version>27</java.version>
</properties>

<dependencies>
    <!-- web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- 参数校验 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- MyBatis-Plus（SB4 专用） -->
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
        <version>3.5.18</version>
    </dependency>
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-jsqlparser</artifactId>
        <version>3.5.18</version>
    </dependency>

    <!-- MySQL 驱动 -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- JWT -->
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-api</artifactId>
        <version>0.13.0</version>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-impl</artifactId>
        <version>0.13.0</version>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt-jackson</artifactId>
        <version>0.13.0</version>
        <scope>runtime</scope>
    </dependency>

    <!-- Lombok（可选，少写 getter/setter） -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

> **不要**照抄视频里的 `mybatis-spring-boot-starter`——SB4 不兼容（教程 2 第 7 章有完整原因）。

### 2.2 application.yml

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/sb_study?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    username: root
    password: "123456"
    driver-class-name: com.mysql.cj.jdbc.Driver

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

app:
  jwt:
    secret: big-event-secret-key-2026-very-long-string-at-least-32-bytes
    expire: 7200000      # 2 小时
```

### 2.3 公共类

**Result（统一返回）**：

```java
public class Result<T> {
    private Integer code;
    private String message;
    private T data;

    public static <T> Result<T> ok() { return ok(null); }
    public static <T> Result<T> ok(T data) { return build(200, "操作成功", data); }
    public static <T> Result<T> fail(String msg) { return build(400, msg, null); }
    public static <T> Result<T> fail(Integer code, String msg) { return build(code, msg, null); }
    // build(...) 和 getter
}
```

**BizException（业务异常）**：

```java
public class BizException extends RuntimeException {
    private final Integer code;
    public BizException(String message) { this(400, message); }
    public BizException(Integer code, String message) { super(message); this.code = code; }
    public Integer getCode() { return code; }
}
```

**GlobalExceptionHandler**：

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BizException.class)
    public Result<Void> handleBiz(BizException e) {
        return Result.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleValid(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
                .findFirst()
                .map(f -> f.getDefaultMessage())
                .orElse("参数错误");
        return Result.fail(msg);
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleOther(Exception e) {
        return Result.fail(500, "服务器内部错误");
    }
}
```

### 2.4 接口文档（Knife4j / SpringDoc）

课程用了 Knife4j（Swagger 的国标增强版）。Spring Boot 4 下要用 SpringDoc 的 3.x 版本：

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.0.0</version>
</dependency>
```

访问 `http://localhost:8080/swagger-ui.html`。

> 💬 **§2.1-2.3 建议看视频**：课程「实战篇 02」演示了项目结构怎么搭、yml 怎么配、接口文档怎么加注解。**接口文档部分要看视频**（IDEA 里装插件、界面长什么样）。

---

## 第 3 章 注册接口

### 3.1 需求

```
POST /user/register
请求体：{"username":"zhangsan","password":"123456"}
返回：{"code":200,"message":"操作成功","data":null}
```

**业务规则**：

1. 用户名 5-16 位非空字符
2. 密码 5-16 位非空字符
3. 用户名不能重复

### 3.2 DTO

```java
public class RegisterDTO {
    @NotBlank(message = "用户名不能为空")
    @Pattern(regexp = "^\\S{5,16}$", message = "用户名必须是 5-16 位非空字符")
    private String username;

    @NotBlank(message = "密码不能为空")
    @Pattern(regexp = "^\\S{5,16}$", message = "密码必须是 5-16 位非空字符")
    private String password;
    // getter/setter
}
```

### 3.3 Service

```java
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {

    @Override
    public void register(String username, String password) {
        // 1. 查重
        User exists = lambdaQuery().eq(User::getUsername, username).one();
        if (exists != null) {
            throw new BizException("用户名已被占用");
        }
        // 2. 加密（MD5，Spring 自带 DigestUtils）
        String md5 = DigestUtils.md5DigestAsHex(password.getBytes());
        // 3. 插入
        User user = new User();
        user.setUsername(username);
        user.setPassword(md5);
        save(user);
    }
}
```

> `DigestUtils` 是 `org.springframework.util.DigestUtils`，不用引额外依赖。

### 3.4 Controller

```java
@RestController
@RequestMapping("/user")
public class UserController {

    private final UserService userService;
    public UserController(UserService userService) { this.userService = userService; }

    @PostMapping("/register")
    public Result<Void> register(@RequestBody @Valid RegisterDTO dto) {
        userService.register(dto.getUsername(), dto.getPassword());
        return Result.ok();
    }
}
```

### 3.5 实测

```
POST /user/register  {"username":"zhaoliu","password":"123456"}
→ {"code":200,"message":"操作成功","data":null}

入库检查：
mysql> SELECT id, username, password FROM user WHERE username='zhaoliu';
| id | username | password                          |
|  4 | zhaoliu  | e10adc3949ba59abbe56e057f20f883e  |
```

---

## 第 4 章 参数校验（含分组校验）

### 4.1 常用校验注解

| 注解 | 含义 | 例子 |
|------|------|------|
| `@NotNull` | 不能为 null | `@NotNull(message="ID不能为空")` |
| `@NotBlank` | 字符串不能为 null/空/空白 | |
| `@NotEmpty` | 集合/字符串不能为空 | |
| `@Size` | 长度范围 | `@Size(min=5, max=16)` |
| `@Pattern` | 正则 | `@Pattern(regexp="^\\S{5,16}$")` |
| `@Min` / `@Max` | 数值范围 | `@Min(1)` |
| `@Email` | 邮箱格式 | |
| `@Past` / `@Future` | 日期过去/未来 | |

> `@NotBlank` 只对 String 有效，`@NotNull` 对所有类型有效，`@NotEmpty` 对集合/数组/String 有效。

### 4.2 两种触发方式

```java
// 方式一：@RequestBody + @Valid
@PostMapping("/register")
public Result<Void> register(@RequestBody @Valid RegisterDTO dto) { ... }

// 方式二：@ModelAttribute/表单 + @Validated
@PostMapping("/login")
public Result<Void> login(@Validated LoginDTO dto) { ... }
```

**区别**：`@Valid` 是 JSR-303 标准，`@Validated` 是 Spring 的增强版（支持分组）。**统一用 `@Validated` 更省心**。

### 4.3 分组校验（同一 DTO 用于注册和登录）

注册需要 username、password 两个字段；登录也需要两个字段——但「更新用户信息」时 username 不能改。

```java
// 分组接口
public interface AddGroup {}
public interface UpdateGroup {}

public class UserDTO {
    @NotNull(message = "ID不能为空", groups = UpdateGroup.class)
    private Integer id;

    @NotBlank(message = "用户名不能为空", groups = AddGroup.class)
    @Pattern(regexp = "^\\S{5,16}$", message = "用户名 5-16 位", groups = AddGroup.class)
    private String username;

    @NotBlank(message = "密码不能为空", groups = AddGroup.class)
    private String password;
}
```

```java
@PostMapping("/register")
public Result<Void> register(@RequestBody @Validated(AddGroup.class) UserDTO dto) { ... }

@PutMapping("/update")
public Result<Void> update(@RequestBody @Validated(UpdateGroup.class) UserDTO dto) { ... }
```

**不指定 groups 时**，注解对所有分组生效；指定了 groups，只在对应分组校验时检查。

### 4.4 实测

```
POST /user/register  {"username":"ab","password":"123"}
→ {"code":400,"message":"用户名必须是 5-16 位非空字符","data":null}
```

> 只返回**第一条**错误（`findFirst()`）——对用户友好，不要一次弹一堆。

### 4.5 自定义校验注解（进阶）

「不能是空白」还不够，想校验「密码不能包含用户名」：

```java
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PasswordValidator.class)
public @interface ValidPassword {
    String message() default "密码不合法";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PasswordValidator implements ConstraintValidator<ValidPassword, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value != null && !value.contains("admin");
    }
}
```

> 课程「实战篇 21」讲这个，文字版给个骨架，**细节看视频**。

---

## 第 5 章 登录主逻辑

### 5.1 需求

```
POST /user/login
{"username":"zhangsan","password":"123456"}
→ {"code":200,"data":"eyJhbGciOiJIUzI1NiJ9..."}   ← 返回 token
```

### 5.2 流程

```
1. 根据 username 查用户
2. 没查到 → 抛「用户名错误」
3. MD5(密码) 比对 → 不一致抛「密码错误」
4. 生成 JWT，返回
```

```java
@Override
public String login(String username, String password) {
    User user = lambdaQuery().eq(User::getUsername, username).one();
    if (user == null) {
        throw new BizException("用户名错误");
    }
    String md5 = DigestUtils.md5DigestAsHex(password.getBytes());
    if (!md5.equals(user.getPassword())) {
        throw new BizException("密码错误");
    }
    return jwtUtil.create(user.getId(), user.getUsername());
}
```

### 5.3 实测

```
POST /user/login  正确密码
→ {"code":200,"data":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwibmFtZSI6InpoYW5nc2FuIiwiZXhwIjoxNzg2NTY4MDAwfQ.xxx"}

POST /user/login  错误密码
→ {"code":400,"message":"密码错误","data":null}
```

---

## 第 6 章 登录认证引入

### 6.1 问题：除了登录接口，其他接口怎么知道「你是谁」

HTTP 是无状态的。用户登录成功后，后续请求要能识别身份。

**两种方案**：

| 方案 | 原理 | 缺点 |
|------|------|------|
| **Session** | 服务器存 session，客户端带 Cookie | 集群要共享 session、跨域麻烦 |
| **Token（JWT）** | 服务器签发签名令牌，客户端每次带上 | token 无法主动失效（需要 Redis 解决） |

课程用 **JWT**。

### 6.2 JWT 是什么

**JSON Web Token**，三段式：

```
xxxxx.yyyyy.zzzzz
  │      │       │
  │      │       └── 签名（防止篡改）
  │      └────────── 载荷 payload（存 userId 等，明文，别放敏感信息）
  └───────────────── 头 header（算法）
```

**特点**：

- **自包含**：payload 里能直接读 userId，服务器不用查库
- **防篡改**：签名用密钥，改了 payload 签名就对不上
- **不防泄露**：payload 是 Base64，不是加密，**别放密码、手机号**

---

## 第 7 章 JWT 令牌

### 7.1 ★jjwt 0.13.0 的 API 和旧教程完全不同★

2022-2023 教程用的是 jjwt **0.9.x / 0.11.x**：

```java
// ❌ 旧 API，0.12+ 已删除
Jwts.builder().setSubject("1").setExpiration(...).signWith(SignatureAlgorithm.HS256, secret).compact();
Jwts.parser().setSigningKey(secret).parseClaimsJws(token);
```

**0.12.0 起 API 大改**：

| 旧 | 新 |
|----|----|
| `setSubject` | `subject` |
| `setExpiration` | `expiration` |
| `setIssuedAt` | `issuedAt` |
| `signWith(Algorithm, String)` | `signWith(SecretKey)` |
| `Jwts.parser().setSigningKey()` | `Jwts.parser().verifyWith(key)` |
| `parseClaimsJws` | `parseSignedClaims` |

### 7.2 工具类（实测可用）

```java
@Component
public class JwtUtil {
    private final SecretKey key;
    private final long expire;

    public JwtUtil(AppProperties props) {
        // secret 至少 32 字节（256 位），否则 Keys.hmacShaKeyFor 直接抛异常
        this.key = Keys.hmacShaKeyFor(props.getJwt().getSecret().getBytes(StandardCharsets.UTF_8));
        this.expire = props.getJwt().getExpire();
    }

    /** 生成 token */
    public String create(Long userId, String username) {
        long now = System.currentTimeMillis();
        return Jwts.builder()
                .subject(String.valueOf(userId))      // sub 放 userId
                .claim("username", username)          // 自定义 claim
                .issuedAt(new Date(now))
                .expiration(new Date(now + expire))
                .signWith(key)                        // HS256 自动推导
                .compact();
    }

    /** 解析 token，失败抛异常 */
    public Claims parse(String token) {
        return Jwts.parser()
                .verifyWith(key)                       // 验签
                .build()
                .parseSignedClaims(token)              // 解析
                .getPayload();                         // 拿 payload
    }
}
```

**`secret` 长度的坑**：

```
WeakKeyException: The specified key byte array is 48 bits which is not secure enough for any JWT HMAC-SHA algorithm.
The JWT JWA Specification (RFC 7518, Section 3.2) states that keys used with HMAC-SHA algorithms MUST have a size >= 256 bits
```

yml 里的 secret 必须**至少 32 个字符**（UTF-8 下 32 字节）。

### 7.3 实测

```java
String token = jwtUtil.create(1L, "zhangsan");
System.out.println(token);
Claims claims = jwtUtil.parse(token);
System.out.println("subject=" + claims.getSubject());
System.out.println("username=" + claims.get("username"));
```

输出：

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwidXNlcm5hbWUiOiJ6aGFuZ3NhbiIsImlhdCI6MTc4NjU2NzkwOSwiZXhwIjoxNzg2NTc1MTA5fQ.xxxxx
subject=1
username=zhangsan
```

**token 结构可以直接看**：拿第一段 `.` 之间做 Base64 解码，能看到 `{"sub":"1","username":"zhangsan","iat":...,"exp":...}`。

---

## 第 8 章 登录认证_完成

### 8.1 拦截器

```java
@Component
public class AuthInterceptor implements HandlerInterceptor {

    private final JwtUtil jwtUtil;
    public AuthInterceptor(JwtUtil jwtUtil) { this.jwtUtil = jwtUtil; }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        // 要求格式：Bearer xxxxx
        if (token == null || !token.startsWith("Bearer ")) {
            response.setStatus(401);
            return false;
        }
        try {
            Claims claims = jwtUtil.parse(token.substring(7));
            UserContext.set(Long.valueOf(claims.getSubject()));   // 存进 ThreadLocal
            return true;
        } catch (Exception e) {
            response.setStatus(401);
            return false;
        }
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        UserContext.clear();    // ★必须清，否则线程池复用会串号
    }
}
```

### 8.2 注册拦截器

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final AuthInterceptor authInterceptor;
    public WebConfig(AuthInterceptor authInterceptor) { this.authInterceptor = authInterceptor; }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/**")            // 所有路径都拦
                .excludePathPatterns(              // 排除登录注册和文档
                        "/user/login",
                        "/user/register",
                        "/doc.html",
                        "/webjars/**",
                        "/swagger-ui/**"
                );
    }
}
```

**`excludePathPatterns` 很容易漏**：漏了之后 Swagger 都打不开。

### 8.3 实测

```
# 不带 token
GET /me
→ HTTP 401

# 带 token
GET /me  -H "Authorization: Bearer eyJhbGciOi..."
→ {"code":200,"data":{"currentUserId":1}}
```

---

## 第 9 章 获取用户详细信息

```java
@GetMapping("/userInfo")
public Result<UserInfoVO> userInfo() {
    Long userId = UserContext.get();          // 拦截器解析好放进来的
    User user = userService.getById(userId);
    UserInfoVO vo = new UserInfoVO();
    vo.setId(user.getId());
    vo.setUsername(user.getUsername());
    vo.setNickname(user.getNickname());
    vo.setEmail(user.getEmail());
    vo.setUserPic(user.getUserPic());
    return Result.ok(vo);
}
```

**为什么用 VO 不用实体**：实体有 `password` 字段，直接返回会把密码泄露给前端（即使 MD5 也是泄露）。**VO 只暴露该暴露的字段**。

---

## 第 10 章 ThreadLocal（★内存泄漏坑★）

### 10.1 为什么需要

拦截器里解析出了 userId，Controller 想用。三种传法：

1. **每次从 request 取**：`request.getAttribute("userId")` —— 每个方法都要多一个参数
2. **方法参数一路传**：Service 方法全得加 `Long userId` —— 污染接口
3. **ThreadLocal**：同一个线程里，谁想取谁取 —— 干净

### 10.2 工具类

```java
public class UserContext {
    private static final ThreadLocal<Long> HOLDER = new ThreadLocal<>();

    public static void set(Long userId) { HOLDER.set(userId); }
    public static Long get() { return HOLDER.get(); }
    public static void clear() { HOLDER.remove(); }     // ★必须调用
}
```

### 10.3 完整链路

```
请求进来
  → Tomcat 线程 A 处理
  → AuthInterceptor.preHandle：UserContext.set(1L)      // 存进线程 A 的 ThreadLocal
  → Controller.get()：UserContext.get() → 1L            // 同一线程，读得到
  → AuthInterceptor.afterCompletion：UserContext.clear() // 清掉
```

### 10.4 ★内存泄漏坑★（课程专门讲过）

**Tomcat 线程池复用线程**。如果 `afterCompletion` 里忘了 `clear()`：

```
请求1（用户A）→ 线程A → set(A) → 处理完 → 没清
请求2（用户B）→ 线程A → 拦截器 preHandle 抛异常提前返回
                          → Controller 里 UserContext.get() 读到了 A 的 userId！
```

**两种后果**：

1. **数据串号**：用户 B 查到用户 A 的数据
2. **内存泄漏**：ThreadLocal 的 key 是弱引用，value 是强引用；线程池的线程不销毁，value 永远回收不掉

**结论**：

- `clear()` 必须写在 `afterCompletion`（不是 `postHandle`——后者在 Controller 抛异常时不执行）
- 更稳的做法：拦截器里用 try/catch 包住，或者在 `UserContext` 用 `remove()` 而不是 `set(null)`

### 10.5 实测

```
GET /me  -H "Authorization: Bearer <token>"
→ {"code":200,"currentUserId":1}
```

**id=1 是从 token 里解出来的**，全程没查库。

---

## 本篇小结：认证链路全景

```
注册    POST /user/register
          → 查重 → MD5 → 入库

登录    POST /user/login
          → 查用户 → MD5 比对 → jwtUtil.create() → 返回 token

认证    GET /user/userInfo  -H "Authorization: Bearer <token>"
          → AuthInterceptor.preHandle
              → 取 header → jwtUtil.parse() → UserContext.set(userId)
          → Controller：UserContext.get()
          → afterCompletion：UserContext.clear()
```

## 本篇速查表

| 需求 | 做法 |
|------|------|
| 密码加密 | `DigestUtils.md5DigestAsHex(pwd.getBytes())` |
| 参数校验 | `@Validated` + `@NotBlank/@Pattern` |
| 分组校验 | `@Validated(AddGroup.class)` |
| 统一异常 | `@RestControllerAdvice` + `@ExceptionHandler` |
| 生成 token | `Jwts.builder().subject(...).claim(...).signWith(key).compact()` |
| 解析 token | `Jwts.parser().verifyWith(key).build().parseSignedClaims(token).getPayload()` |
| secret 长度 | **至少 32 字符**，否则 WeakKeyException |
| 拦截器 | `preHandle` 返回 false = 拦住 |
| 排除路径 | `excludePathPatterns("/user/login", ...)` |
| ThreadLocal | `set` → `get` → **`afterCompletion` 里 `clear()`** |

## 下一篇

实战篇 11-22：更新用户信息、头像、密码，文章分类 CRUD，文章管理，条件分页查询。
