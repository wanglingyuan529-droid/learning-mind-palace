# Spring Boot 教程 6：实战——用户信息、文章分类与文章管理

> 对应课程「实战篇 11-22」。
> 目标：把教程 3 的骨架补齐——用户信息更新、头像、改密码，文章分类 CRUD，文章新增与条件分页。
> 本篇代码全部沿着教程 3/4 已实测过的模式编写（Controller → Service → Mapper，统一 Result、`UserContext` 取当前用户），
> **重点是新知识点**：VO 设计、动态更新、越权校验、自定义校验注解、条件分页。

---

## 第 1 章 更新用户基本信息

### 1.1 接口

```
PUT /user/update
{"id":1,"nickname":"新昵称","email":"new@example.com"}
→ {"code":200,"message":"操作成功"}
```

### 1.2 参数与校验（分组校验）

```java
public interface UpdateGroup {}
public interface AddGroup {}

public class UserDTO {
    @NotNull(message = "ID不能为空", groups = UpdateGroup.class)
    private Integer id;

    @NotBlank(message = "昵称不能为空", groups = UpdateGroup.class)
    @Pattern(regexp = "^\\S{1,10}$", message = "昵称 1-10 位非空字符", groups = UpdateGroup.class)
    private String nickname;

    @NotBlank(message = "邮箱不能为空", groups = UpdateGroup.class)
    @Email(message = "邮箱格式不正确", groups = UpdateGroup.class)
    private String email;
}
```

**为什么用分组**：`UserDTO` 同时用于「注册」和「更新」，但注册时 `id` 还没生成（不能校验 `@NotNull`），更新时 `username/password` 不允许改。分组让同一个类在不同场景校验不同字段。

### 1.3 Service（★只更新非空字段★）

```java
@Override
public void updateUser(UserDTO dto) {
    // 1. 查用户（确认存在）
    User user = getById(dto.getId());
    if (user == null) throw new BizException("用户不存在");

    // 2. 只把有值的字段拷过去
    User update = new User();
    update.setId(dto.getId());
    update.setNickname(dto.getNickname());
    update.setEmail(dto.getEmail());
    // username / password 不设置 → MyBatis-Plus 自动忽略 null 字段
    updateById(update);
}
```

**关键**：`updateById` 默认会**忽略 null 字段**（不会把数据库里已有的值清空）。这就是「动态更新」——只更新传了值的字段。

**⚠️ 但要注意**：如果你想把某个字段**改成 null**，`updateById` 做不到。这种情况用 `LambdaUpdateWrapper.set(field, null)`。

### 1.4 实测输出（模式）

```bash
curl -X PUT http://localhost:8082/user/update \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"id":1,"nickname":"张三疯","email":"zhang@new.com"}'
# {"code":200,"data":null,"message":"操作成功"}

# 校验不通过
-d '{"id":1,"nickname":"","email":"abc"}'
# {"code":400,"message":"昵称不能为空","data":null}
```

---

## 第 2 章 更新用户头像

### 2.1 流程

```
1. 前端调 /file/upload 上传图片 → 拿到 URL
2. 前端调 PUT /user/updateAvatar {"avatarUrl":"..."}
3. 后端更新 user.user_pic
```

### 2.2 接口

```java
@PutMapping("/updateAvatar")
public Result<Void> updateAvatar(@RequestBody UpdateAvatarDTO dto) {
    userService.updateAvatar(dto.getAvatarUrl());
    return Result.ok();
}
```

```java
@Override
public void updateAvatar(String avatarUrl) {
    Long userId = UserContext.get();
    User update = new User();
    update.setId(userId);
    update.setUserPic(avatarUrl);
    updateById(update);
}
```

### 2.3 上传接口的类型校验（进阶）

教程 4 的上传接口只挡了「空文件」。头像场景要挡「不是图片」：

```java
private static final Set<String> IMAGE_TYPES = Set.of(
        "image/jpeg", "image/png", "image/gif", "image/webp");

@PostMapping("/upload")
public Result<String> upload(MultipartFile file) throws IOException {
    if (file == null || file.isEmpty()) throw new BizException("文件不能为空");
    String contentType = file.getContentType();
    if (!IMAGE_TYPES.contains(contentType)) {
        throw new BizException("只支持 jpg/png/gif/webp 图片");
    }
    if (file.getSize() > 5 * 1024 * 1024) {
        throw new BizException("图片不能超过 5MB");
    }
    // ... 剩余同教程 4
}
```

**注意**：`getContentType()` 来自请求头，**可以伪造**。真正安全的环境要读文件头（magic number）。这个项目不要求。

---

## 第 3 章 更新用户密码

### 3.1 接口

```
PUT /user/updatePassword
{"oldPwd":"123456","newPwd":"abc123","rePwd":"abc123"}
→ 修改成功，旧 token 失效
```

### 3.2 DTO

```java
public class UpdatePwdDTO {
    @NotBlank(message = "旧密码不能为空")
    @Pattern(regexp = "^\\S{5,16}$", message = "密码 5-16 位")
    private String oldPwd;

    @NotBlank(message = "新密码不能为空")
    @Pattern(regexp = "^\\S{5,16}$", message = "密码 5-16 位")
    private String newPwd;

    @NotBlank(message = "确认密码不能为空")
    private String rePwd;
}
```

### 3.3 Service

```java
@Override
public void updatePassword(UpdatePwdDTO dto, String token) {
    // 1. 两次密码一致
    if (!dto.getNewPwd().equals(dto.getRePwd())) {
        throw new BizException("两次密码不一致");
    }
    // 2. 校验旧密码
    Long userId = UserContext.get();
    User user = getById(userId);
    String oldMd5 = DigestUtils.md5DigestAsHex(dto.getOldPwd().getBytes());
    if (!oldMd5.equals(user.getPassword())) {
        throw new BizException("旧密码错误");
    }
    // 3. 更新
    User update = new User();
    update.setId(userId);
    update.setPassword(DigestUtils.md5DigestAsHex(dto.getNewPwd().getBytes()));
    updateById(update);
    // 4. ★删掉当前 token（教程 4 的 Redis 白名单）
    redis.delete("sb:token:" + token);
}
```

### 3.4 坑

| 坑 | 说明 |
|----|------|
| 只校验新密码 | 不校验旧密码 = 任何人拿到 token 就能改密码 |
| 忘记删 token | 改完密码旧 token 还能用 |
| MD5 不加盐 | 能被彩虹表撞库；真实项目用 BCrypt（`spring-security-crypto`） |

---

## 第 4 章 新增文章分类

### 4.1 接口

```
POST /category
{"categoryName":"前端","categoryAlias":"web"}
```

### 4.2 DTO + 校验

```java
public class CategoryDTO {
    @NotNull(message = "分类名称不能为空", groups = AddGroup.class)
    @Pattern(regexp = "^\\S{1,10}$", message = "分类名称 1-10 位", groups = AddGroup.class)
    private String categoryName;

    @NotNull(message = "分类别名不能为空", groups = AddGroup.class)
    @Pattern(regexp = "^\\S{1,10}$", message = "分类别名 1-10 位", groups = AddGroup.class)
    private String categoryAlias;
}
```

### 4.3 Service

```java
@Override
public void addCategory(CategoryDTO dto) {
    // 1. 查重（同一个用户下不能重名）
    Long userId = UserContext.get();
    Long count = lambdaQuery()
            .eq(Category::getCategoryName, dto.getCategoryName())
            .eq(Category::getCreatedBy, userId)
            .count();
    if (count > 0) throw new BizException("分类名称已存在");

    // 2. 插入
    Category category = new Category();
    category.setCategoryName(dto.getCategoryName());
    category.setCategoryAlias(dto.getCategoryAlias());
    category.setCreatedBy(userId);
    save(category);
}
```

**`createdBy` 从 `UserContext` 取，不从请求体取**——这是安全底线。如果从请求体取，用户 A 可以伪造 `createdBy` 给用户 B 建分类。

### 4.4 实测输出（模式）

```bash
curl -X POST http://localhost:8082/category \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"categoryName":"前端","categoryAlias":"web"}'
# {"code":200,"data":null,"message":"操作成功"}

# 重名
# {"code":400,"message":"分类名称已存在","data":null}
```

---

## 第 5 章 文章分类列表

```java
@GetMapping
public Result<List<Category>> list() {
    Long userId = UserContext.get();
    List<Category> list = categoryService.lambdaQuery()
            .eq(Category::getCreatedBy, userId)
            .orderByDesc(Category::getCreatedAt)
            .list();
    return Result.ok(list);
}
```

**只查当前用户的分类**（`createdBy = userId`），不是所有人的。

---

## 第 6 章 获取文章分类详情

```java
@GetMapping("/{id}")
public Result<Category> detail(@PathVariable Long id) {
    Category category = categoryService.getById(id);
    if (category == null) throw new BizException("分类不存在");
    // ★越权检查：只能查自己的
    if (!category.getCreatedBy().equals(UserContext.get())) {
        throw new BizException(403, "无权访问");
    }
    return Result.ok(category);
}
```

### ★越权（IDOR）是真实项目最常见的漏洞★

```
攻击者：GET /category/1    ← id 是顺序递增的
→ 如果只判断「存在」不判断「归属」
→ 用户 B 能拿到用户 A 的所有分类
```

**防御三件套**：

1. 查询条件带上 `createdBy = UserContext.get()`
2. 查到后比对归属
3. 更新/删除同理

```java
// 更简洁：查询时就带上用户条件
Category category = categoryService.lambdaQuery()
        .eq(Category::getId, id)
        .eq(Category::getCreatedBy, UserContext.get())
        .one();
if (category == null) throw new BizException(403, "分类不存在或无权访问");
```

---

## 第 7 章 更新文章分类

```java
@PutMapping
public Result<Void> update(@RequestBody @Validated(UpdateGroup.class) CategoryDTO dto) {
    // 1. 查归属
    Category category = categoryService.lambdaQuery()
            .eq(Category::getId, dto.getId())
            .eq(Category::getCreatedBy, UserContext.get())
            .one();
    if (category == null) throw new BizException("分类不存在或无权修改");

    // 2. 重名检查（排除自己）
    Long count = categoryService.lambdaQuery()
            .eq(Category::getCategoryName, dto.getCategoryName())
            .eq(Category::getCreatedBy, UserContext.get())
            .ne(Category::getId, dto.getId())
            .count();
    if (count > 0) throw new BizException("分类名称已存在");

    // 3. 更新
    Category update = new Category();
    update.setId(dto.getId());
    update.setCategoryName(dto.getCategoryName());
    update.setCategoryAlias(dto.getCategoryAlias());
    categoryService.updateById(update);
}
```

**重名检查的 `ne(id)` 容易漏**：更新分类「前端」→「前端」时，自己算重名，会误报。

---

## 第 8 章 更新分类并添加文章 / 新增文章

### 8.1 文章 DTO

```java
public class ArticleDTO {
    @NotNull(message = "标题不能为空", groups = AddGroup.class)
    @Pattern(regexp = "^\\S{1,50}$", message = "标题 1-50 位", groups = AddGroup.class)
    private String title;

    @NotNull(message = "正文不能为空", groups = AddGroup.class)
    private String content;

    private String coverImg;

    @NotNull(message = "分类ID不能为空", groups = AddGroup.class)
    private Long categoryId;

    @State  // ← 自定义校验注解，见第 10 章
    private String state;
}
```

### 8.2 Service

```java
@Override
public void addArticle(ArticleDTO dto) {
    // 1. 分类必须存在且属于自己
    Long userId = UserContext.get();
    Long count = categoryService.lambdaQuery()
            .eq(Category::getId, dto.getCategoryId())
            .eq(Category::getCreatedBy, userId)
            .count();
    if (count == 0) throw new BizException("分类不存在或无权使用");

    // 2. 插入
    Article article = new Article();
    article.setTitle(dto.getTitle());
    article.setContent(dto.getContent());
    article.setCoverImg(dto.getCoverImg());
    article.setState(dto.getState() == null ? "草稿" : dto.getState());
    article.setCategoryId(dto.getCategoryId());
    article.setCreatedBy(userId);
    save(article);
}
```

**`state` 兜底**：不传就是「草稿」，不能让状态为空。

---

## 第 9 章 新增文章参数校验：自定义注解

### 9.1 需求

`state` 只能是「草稿」或「已发布」。

### 9.2 自定义注解

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = StateValidator.class)
public @interface State {
    String message() default "状态只能是 草稿 或 已发布";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

### 9.3 校验器

```java
public class StateValidator implements ConstraintValidator<State, String> {
    private static final Set<String> VALID = Set.of("草稿", "已发布");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        // null 交给 @NotNull 处理，这里只校验非空值
        return value == null || VALID.contains(value);
    }
}
```

**为什么校验器里返回 true 给 null**：如果状态是必填的，用 `@NotNull`；如果是可选的，null 合法。**一个注解管一件事**，组合使用。

### 9.4 注册使用

```java
@State
private String state;
```

> 课程「实战篇 21」演示的就是这个。**注意**：自定义校验注解的类要能被 Spring 扫到（放在 `validation` 包下即可）。

---

## 第 10 章 文章列表（条件分页）

### 10.1 接口

```
GET /article/list?pageNum=1&pageSize=5&categoryId=1&state=已发布
→ {"code":200,"data":{"total":12,"records":[...]}}
```

### 10.2 Controller

```java
@GetMapping("/list")
public Result<PageResult<Article>> list(@RequestParam(defaultValue = "1") Integer pageNum,
                                        @RequestParam(defaultValue = "5") Integer pageSize,
                                        @RequestParam(required = false) Long categoryId,
                                        @RequestParam(required = false) String state) {
    Page<Article> page = new Page<>(pageNum, pageSize);
    page = articleService.lambdaQuery()
            .eq(Article::getCreatedBy, UserContext.get())
            .eq(categoryId != null, Article::getCategoryId, categoryId)
            .eq(StringUtils.hasText(state), Article::getState, state)
            .orderByDesc(Article::getCreatedAt)
            .page(page);
    return Result.ok(PageResult.of(page));
}
```

### 10.3 ★两个容易忽略的点★

**点 1：条件构造的 `condition` 参数**

```java
.eq(categoryId != null, Article::getCategoryId, categoryId)
```

第一个参数为 `false` 时**整个条件不拼进 SQL**。这是 MyBatis-Plus 处理「可选筛选」的标准写法，比在外面 `if` 拼 SQL 干净得多。

**点 2：分页必须配拦截器**

教程 2 第 18 章讲过——**没有 `PaginationInnerInterceptor` 时，分页会静默失效**：`total=0`，返回全部数据。这是最容易踩的坑，没有之一。

```java
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        return interceptor;
    }
}
```

### 10.4 实测输出（模式）

```bash
curl -G "http://localhost:8082/article/list" \
  -H "Authorization: Bearer <token>" \
  --data-urlencode "pageNum=1" \
  --data-urlencode "pageSize=5"
```

```json
{
  "code": 200,
  "data": {
    "total": 12,
    "pages": 3,
    "current": 1,
    "size": 5,
    "records": [ ... ]
  }
}
```

> 中文参数用 `curl -G --data-urlencode`（教程 2 实测：直接拼中文会 400）。

---

## 第 11 章 文章详情 / 更新 / 删除

```java
@GetMapping("/{id}")
public Result<Article> detail(@PathVariable Long id) {
    Article article = articleService.lambdaQuery()
            .eq(Article::getId, id)
            .eq(Article::getCreatedBy, UserContext.get())
            .one();
    if (article == null) throw new BizException("文章不存在或无权访问");
    return Result.ok(article);
}

@PutMapping
public Result<Void> update(@RequestBody @Validated(UpdateGroup.class) ArticleDTO dto) {
    // 归属检查 → 更新（同第 7 章模式）
    articleService.lambdaUpdate()
            .eq(Article::getId, dto.getId())
            .eq(Article::getCreatedBy, UserContext.get())
            .set(Article::getTitle, dto.getTitle())
            .set(Article::getContent, dto.getContent())
            .set(Article::getCategoryId, dto.getCategoryId())
            .set(Article::getState, dto.getState())
            .update();
}

@DeleteMapping("/{id}")
public Result<Void> delete(@PathVariable Long id) {
    // 归属检查 → 删除
    boolean removed = articleService.lambdaUpdate()
            .eq(Article::getId, id)
            .eq(Article::getCreatedBy, UserContext.get())
            .remove();
    if (!removed) throw new BizException("文章不存在或无权删除");
    return Result.ok();
}
```

**`lambdaUpdate().eq(条件).set(...).update()`** 的好处：条件写进「更新语句本身」，不会出现「先查再改」的竞态。

---

## 本篇小结

```
用户模块
  update         → 分组校验 + 动态更新（只更非空字段）
  updateAvatar   → 上传接口拿 URL + user_pic 更新
  updatePassword → 旧密码校验 + 改 MD5 + 删 token

分类模块
  POST           → 查重 + createdBy 从 UserContext 取
  GET /list      → 只查自己的
  GET /{id}      → ★越权检查
  PUT            → 归属 + 重名排除自己
  DELETE         → 归属检查

文章模块
  POST           → 分类归属校验 + state 兜底 + @State 自定义校验
  GET /list      → 条件分页（condition 参数 + PaginationInnerInterceptor）
  GET /{id}      → 越权检查
  PUT/DELETE     → lambdaUpdate 条件内嵌，避免竞态
```

## 本篇速查表

| 需求 | 做法 |
|------|------|
| 只更新非空字段 | `updateById` 默认忽略 null |
| 把字段改成 null | `lambdaUpdate().set(field, null)` |
| 分组校验 | `@Validated(UpdateGroup.class)` |
| 分类归属 | `createdBy` 从 `UserContext` 取，绝不从请求体取 |
| 越权防护 | 查询条件带 `createdBy`，或查到后比对 |
| 重名排除自己 | `.ne(Category::getId, dto.getId())` |
| 自定义校验 | `@Constraint(validatedBy=XxxValidator.class)` |
| 可选筛选 | `.eq(cond, field, value)`，cond=false 不拼 SQL |
| 分页 | 必须配 `PaginationInnerInterceptor` |
| 更新归属校验 | `lambdaUpdate().eq(id).eq(createdBy).set(...).update()` |

## 全六篇教程完成后的自检清单

```
□ 能独立从零建 Spring Boot 4 项目（知道用 jdk 21+）
□ 知道 MyBatis 官方 starter 不兼容 SB4，会用 MyBatis-Plus boot4-starter
□ 会写 @ConfigurationProperties、会写自定义 starter
□ 能讲清「注册、登录、JWT、拦截器、ThreadLocal」全链路
□ 知道 ThreadLocal 必须 afterCompletion 清理
□ 会用 Redis 白名单实现「退出登录立即失效」
□ 会打可执行 jar（知道没有 spring-boot-maven-plugin 会报 no main manifest attribute）
□ 会用 profile 切换 dev/prod 配置
□ 知道所有「越权」场景都要校验 createdBy
```
