# MyBatis-Plus 教程 4：分页与综合实战

> 承接教程 1-3。本篇是终章：分页插件、通用分页实体、把前面所有知识拼成一个能跑的真实接口。
> 所有输出均为 JDK 27 + Spring Boot 4.2.0 + MP 3.5.18 + MariaDB 13.1.2 实测。

---

## 第 18 章 分页插件

### 18.1 为什么需要插件

普通做法：`SELECT * FROM user LIMIT 0, 10` 加一句 `SELECT COUNT(*) FROM user`。听起来简单，实际要处理：

- 动态条件时两条 SQL 的 WHERE 必须一致（复制粘贴容易漏）
- 加排序、加联表，拼 LIMIT 位置容易错
- 换数据库（MySQL/PG/Oracle 分页语法不同）要改代码

**MP 分页插件**：你只写一条查询，插件自动改写成 `COUNT` + `LIMIT` 两条。

### 18.2 依赖（教程 1 已经加过，这里说明为什么）

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.18</version>
</dependency>
```

**为什么分页要单独引包**：3.5.9 起 MP 把 SQL 解析器（JSqlParser）拆成独立模块。`mybatis-plus-jsqlparser` 提供 SQL 改写能力，分页、多租户、动态表名这些拦截器全靠它。不引的话分页插件**能编译但运行时报 ClassNotFound**。

### 18.3 配置类（必须手写，没有自动配置）

```java
package com.example.mp.config;

import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor());
        return interceptor;
    }
}
```

`PaginationInnerInterceptor` 无参构造默认**自动识别数据库类型**（MySQL/MariaDB 都走 MySQL 方言）。想显式指定：

```java
new PaginationInnerInterceptor(DbType.MYSQL);
```

### 18.4 ★头号坑：不配拦截器，分页静默失效★

我实测：**没有** `MybatisPlusConfig` 时调 `selectPage`，结果是——

```
GET /users?page=1&size=2
返回：{"total":0,"pages":0,"records":[4 条记录全返回]}
```

- **不报错**
- **不报错**
- **不报错**

只是：`LIMIT` 没加（全表查出来）、`total` 永远 0。这种"静默失效"最难排查——你以为代码对，其实分页压根没开。

**排查口诀**：`selectPage` 返回条数 = 表总数 且 `total=0` → 99% 是拦截器没配。

### 18.5 Page 对象

```java
Page<User> page = new Page<>(1, 2);   // current=1（第1页）, size=2（每页2条）
Page<User> result = userMapper.selectPage(page, null);
```

`Page` 的常用方法：

| 方法 | 含义 |
|------|------|
| `getCurrent()` | 当前页码（从 1 开始） |
| `getSize()` | 每页条数 |
| `getTotal()` | 总记录数 |
| `getPages()` | 总页数（自动算，`total/size` 向上取整） |
| `getRecords()` | 当前页数据 `List<T>` |
| `hasNext()` / `hasPrevious()` | 有没有下一页/上一页 |

### 18.6 实测：分页 SQL

配置拦截器后，同样的代码：

```java
Page<User> p = new Page<>(1, 2);
userService.lambdaQuery().orderByDesc(User::getId).page(p);
```

实测 SQL：

```
==>  Preparing: SELECT COUNT(*) AS total FROM user WHERE deleted=0
==>  Parameters: 
==>      Total: 1

==>  Preparing: SELECT id,name,age,... FROM user WHERE deleted=0 ORDER BY id DESC LIMIT ?
==>  Parameters: 2(Long)
```

返回：

```json
{"total":4, "pages":2, "current":1, "size":2,
 "records":[{"id":4,"name":"赵六"},{"id":3,"name":"王五"}]}
```

- 第一条 `COUNT(*)` 拿 total
- 第二条自动加 `LIMIT`
- `deleted=0` 由逻辑删除自动补上
- `pages` 自动算成 2

### 18.7 分页的三种写法

**写法 A：mapper 层 selectPage（最标准）**

```java
Page<User> page = new Page<>(1, 10);
UserMapper mapper = ...;
Page<User> result = mapper.selectPage(page, Wrappers.<User>lambdaQuery().ge(User::getAge, 18));
```

**写法 B：Service 层 lambdaQuery().page()（推荐，最简洁）**

```java
Page<User> result = userService.lambdaQuery()
        .like(StringUtils.hasText(name), User::getName, name)
        .ge(minAge != null, User::getAge, minAge)
        .orderByDesc(User::getId)
        .page(new Page<>(page, size));
```

**写法 C：自定义 SQL + Page 参数（第 8 章的 XML/@Select 也能分页）**

```java
@Select("SELECT * FROM user WHERE age > #{age} AND deleted = 0")
Page<User> selectByAgeGt(Page<User> page, @Param("age") Integer age);
```

```java
// 调用时把 Page 作为第一个参数传进去，插件自动改写
Page<User> page = new Page<>(1, 10);
Page<User> result = userMapper.selectByAgeGt(page, 18);
```

> 写法 C 要求**方法第一个参数是 Page** 且方法返回值是 `Page<T>` 或 `List<T>`，否则插件不认。

### 18.8 溢出处理

用户传 `page=999`（超过总页数）：

- 默认：返回空 records，total 正常
- `new PaginationInnerInterceptor(DbType.MYSQL).setOverflow(true)`：自动回到第一页

```java
PaginationInnerInterceptor pageInterceptor = new PaginationInnerInterceptor(DbType.MYSQL);
pageInterceptor.setOverflow(true);      // 页码超界回到 1
pageInterceptor.setMaxLimit(100L);      // 单页最多 100 条，防恶意 size=999999
```

### 18.9 参数规范化

`page`/`size` 用户随便传（0、负数、1000）会出问题。在 Service 层先校验：

```java
page = (page == null || page < 1) ? 1 : page;
size = (size == null || size < 1 || size > 100) ? 10 : size;
```

`setMaxLimit(100L)` 是插件层面的兜底，Service 层的校验是业务层面的——两道都要有。

---

## 第 19 章 通用分页实体

### 19.1 为什么不直接返回 Page

`Page` 对象的 JSON 长这样：

```json
{"records":[...], "total":4, "size":2, "current":1, "pages":2, "orders":[], "optimizeCountSql":true, "searchCount":true, "optimizeJoinOfCountSql":true, "maxLimit":null, "countId":null}
```

问题：

1. **前端用不上** `orders`、`optimizeCountSql`、`countId` 这些内部字段
2. **MP 升级可能改字段**，前端要跟着改
3. **项目里不止 MP 一种分页来源**（手写 SQL、其他框架），要统一

### 19.2 PageResult 封装

```java
package com.example.mp.common;

import com.baomidou.mybatisplus.core.metadata.IPage;

import java.util.List;

public class PageResult<T> {
    private long total;
    private long pages;
    private long current;
    private long size;
    private List<T> records;

    public static <T> PageResult<T> of(IPage<T> page) {
        PageResult<T> r = new PageResult<>();
        r.total = page.getTotal();
        r.pages = page.getPages();
        r.current = page.getCurrent();
        r.size = page.getSize();
        r.records = page.getRecords();
        return r;
    }

    // getter...
}
```

**关键点**：参数类型用 `IPage<T>`（接口）而不是 `Page<T>`（实现类）——这样 MP 内部任何分页实现都能转。

### 19.3 配合统一返回 Result

```java
public class Result<T> {
    private int code;
    private String message;
    private T data;

    public static <T> Result<T> ok(T data) { return build(200, "success", data); }
    public static <T> Result<T> fail(int code, String msg) { return build(code, msg, null); }
    // ...
}
```

最终接口返回：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "total": 4,
    "pages": 2,
    "current": 1,
    "size": 2,
    "records": [{"id":4,"name":"赵六","age":25}, {"id":3,"name":"王五","age":22}]
  }
}
```

前端只看 `data.total` 和 `data.records`，干净。

### 19.4 一图理清分层

```
Controller  →  返回 Result<PageResult<User>>
    ↓
Service     →  返回 PageResult<User>（业务语义）
    ↓
MP 分页      →  Page<User>（技术细节）
    ↓
拦截器      →  改写 SQL（COUNT + LIMIT）
```

每层只暴露自己该暴露的，技术细节（Page 的内部字段）不透传到 Controller 之外。

---

## 第 20 章 综合实战：用户管理接口

### 20.1 需求

对 `user` 表提供 5 个接口：

| 方法 | 路径 | 功能 |
|------|------|------|
| GET | `/users?page=&size=&name=&minAge=&maxAge=` | 分页 + 条件查询 |
| GET | `/users/{id}` | 按 id 查单个 |
| POST | `/users` | 新增 |
| PUT | `/users/{id}` | 更新 |
| DELETE | `/users/{id}` | 逻辑删除 |

### 20.2 项目结构

```
src/main/java/com/example/mp/
├── Mp2Application.java
├── config/
│   └── MybatisPlusConfig.java        # 分页插件
├── common/
│   ├── Result.java                   # 统一返回
│   ├── PageResult.java               # 分页实体
│   └── BizException.java             # 业务异常
├── exception/
│   └── GlobalExceptionHandler.java   # 全局异常处理
├── entity/
│   └── User.java                     # 教程 1/3 的实体（autoResultMap + Jackson3TypeHandler）
├── mapper/
│   └── UserMapper.java
├── service/
│   ├── IUserService.java
│   └── impl/UserServiceImpl.java
└── controller/
    └── UserController.java
```

### 20.3 业务异常 + 全局处理

```java
// common/BizException.java
public class BizException extends RuntimeException {
    private final int code;
    public BizException(int code, String message) { super(message); this.code = code; }
    public BizException(String message) { this(400, message); }
    public int getCode() { return code; }
}
```

```java
// exception/GlobalExceptionHandler.java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BizException.class)
    public Result<Void> handleBiz(BizException e) {
        return Result.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public Result<Void> handleOther(Exception e) {
        return Result.fail(500, "服务器内部错误: " + e.getMessage());
    }
}
```

> `@RestControllerAdvice` 是 Spring 3.2+ 的注解，等于 `@ControllerAdvice` + `@ResponseBody`。异常统一转 JSON，前端永远拿到 `{code,message,data}` 格式，不会看到白页 500。

### 20.4 Service 层

```java
// service/IUserService.java
public interface IUserService extends IService<User> {
    PageResult<User> pageUser(Integer page, Integer size, String name, Integer minAge, Integer maxAge);
    User getByIdOrThrow(Long id);
    void createUser(User user);
    void updateUser(Long id, User user);
    void deleteUser(Long id);
    List<User> listAll();
}
```

```java
// service/impl/UserServiceImpl.java
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {

    @Override
    public PageResult<User> pageUser(Integer page, Integer size, String name, Integer minAge, Integer maxAge) {
        page = (page == null || page < 1) ? 1 : page;
        size = (size == null || size < 1 || size > 100) ? 10 : size;
        Page<User> p = new Page<>(page, size);
        lambdaQuery()
                .like(StringUtils.hasText(name), User::getName, name)
                .ge(minAge != null, User::getAge, minAge)
                .le(maxAge != null, User::getAge, maxAge)
                .orderByDesc(User::getId)
                .page(p);
        return PageResult.of(p);
    }

    @Override
    public User getByIdOrThrow(Long id) {
        User user = getById(id);
        if (user == null) {
            throw new BizException(404, "用户不存在: " + id);
        }
        return user;
    }

    @Override
    public void createUser(User user) {
        if (!StringUtils.hasText(user.getName())) {
            throw new BizException("姓名不能为空");
        }
        save(user);
    }

    @Override
    public void updateUser(Long id, User user) {
        getByIdOrThrow(id);          // 不存在直接抛 404
        user.setId(id);
        updateById(user);
    }

    @Override
    public void deleteUser(Long id) {
        getByIdOrThrow(id);
        removeById(id);              // 逻辑删除
    }

    @Override
    public List<User> listAll() {
        return list(Wrappers.lambdaQuery(User.class).orderByDesc(User::getId));
    }
}
```

**这段代码用到的 MP 特性**（全部来自前三篇）：

| 代码 | 来自 |
|------|------|
| `extends ServiceImpl<UserMapper, User>` | 教程 2 第 10 章（新包名） |
| `lambdaQuery().like/ge/le` | 教程 2 第 9 章 |
| `.like(boolean, ...)` 条件构造 | 教程 2 第 6.7 |
| `.page(p)` 分页 | 教程 4 第 18 章 |
| `PageResult.of` | 教程 4 第 19 章 |
| `removeById` 逻辑删除 | 教程 3 第 15 章 |
| `@TableLogic` | 教程 3 第 15 章 |

### 20.5 Controller 层

```java
@RestController
@RequestMapping("/users")
public class UserController {

    private final IUserService userService;

    // 构造器注入（比 @Autowired 字段注入更好测）
    public UserController(IUserService userService) {
        this.userService = userService;
    }

    @GetMapping
    public Result<PageResult<User>> page(
            @RequestParam(required = false) Integer page,
            @RequestParam(required = false) Integer size,
            @RequestParam(required = false) String name,
            @RequestParam(required = false) Integer minAge,
            @RequestParam(required = false) Integer maxAge) {
        return Result.ok(userService.pageUser(page, size, name, minAge, maxAge));
    }

    @GetMapping("/all")
    public Result<List<User>> all() {
        return Result.ok(userService.listAll());
    }

    @GetMapping("/{id}")
    public Result<User> getById(@PathVariable Long id) {
        return Result.ok(userService.getByIdOrThrow(id));
    }

    @PostMapping
    public Result<Void> create(@RequestBody User user) {
        userService.createUser(user);
        return Result.ok();
    }

    @PutMapping("/{id}")
    public Result<Void> update(@PathVariable Long id, @RequestBody User user) {
        userService.updateUser(id, user);
        return Result.ok();
    }

    @DeleteMapping("/{id}")
    public Result<Void> delete(@PathVariable Long id) {
        userService.deleteUser(id);
        return Result.ok();
    }
}
```

### 20.6 实测记录（全部真实输出）

**分页查询**：`GET /users?page=1&size=2`

```json
{"code":200,"data":{"current":1,"pages":2,"records":[
  {"age":25,"email":"zhaoliu@test.com","gender":2,"id":4,"info":null,"name":"赵六"},
  {"age":22,"email":"wangwu@test.com","gender":1,"id":3,"info":{"address":"广州","hobby":["跑步","音乐"]},"name":"王五"}
],"size":2,"total":4},"message":"success"}
```

**第 2 页**：`GET /users?page=2&size=2`

```json
{"code":200,"data":{"current":2,"pages":2,"records":[
  {"age":20,"email":"lisi@test.com","gender":2,"id":2,"info":{"address":"上海","hobby":["读书"]},"name":"李四"},
  {"age":18,"email":"wrapper_update@test.com","gender":1,"id":1,"info":{"address":"北京","hobby":["篮球","游戏"]},"name":"张三"}
],"size":2,"total":4},"message":"success"}
```

**条件查询**：`GET /users?minAge=20&maxAge=22`

```json
{"code":200,"data":{"current":1,"pages":1,"records":[
  {"age":22,"name":"王五"},{"age":20,"name":"李四"}
],"size":10,"total":2},"message":"success"}
```

**按名字模糊查**：`GET /users?name=王`

```json
{"code":200,"data":{"current":1,"pages":1,"records":[{"age":22,"name":"王五"}],"size":10,"total":1},"message":"success"}
```

> ★curl 测中文参数必须 URL 编码★：`curl -s -G "http://localhost:8081/users" --data-urlencode "name=王"`。直接拼中文会得到 `HTTP 400 Bad Request`（Tomcat 拒绝未编码字符），这不是代码 bug。

**查单个**：`GET /users/2`

```json
{"code":200,"data":{"age":20,"email":"lisi@test.com","gender":2,"id":2,"info":{"address":"上海","hobby":["读书"]},"name":"李四"},"message":"success"}
```

**查不存在的**：`GET /users/999`

```json
{"code":404,"data":null,"message":"用户不存在: 999"}
```

**新增**：`POST /users -d '{"name":"综合实战","age":30,"email":"demo@test.com","info":{"city":"杭州"}}'`

```json
{"code":200,"data":null,"message":"success"}
```

**校验失败**：`POST /users -d '{"age":30}'`（没名字）

```json
{"code":400,"data":null,"message":"姓名不能为空"}
```

**更新**：`PUT /users/29 -d '{"email":"updated@test.com","age":31}'`

```json
{"code":200,"data":null,"message":"success"}
```

**更新后查询**：

```json
{"code":200,"data":{"age":31,"email":"updated@test.com","id":29,"info":{"city":"杭州"},"name":"综合实战"},"message":"success"}
```

**逻辑删除**：`DELETE /users/30`

```json
{"code":200,"data":null,"message":"success"}
```

**删后查询**：`GET /users/30`

```json
{"code":404,"data":null,"message":"用户不存在: 30"}
```

而数据库里 id=30 这条记录还在，只是 `deleted=1`：

```sql
mysql> SELECT id, name, deleted FROM user WHERE id = 30;
+----+--------+---------+
| id | name   | deleted |
+----+--------+---------+
| 30 | 测删除 |       1 |
+----+--------+---------+
```

### 20.7 这个接口还能怎么优化

1. **新增返回 id**：`POST /users` 返回 `Result.ok(user.getId())`，前端拿 id 跳详情
2. **DTO 隔离**：实体 `User` 直接当入参，`deleted` 字段会被前端篡改。生产用 `UserCreateDTO` / `UserUpdateDTO`
3. **雪花 ID 精度**：`IdType.ASSIGN_ID` 生成 19 位 Long，JS 的 `Number` 只能精确到 2^53，前端会丢精度。要么 `@JsonSerialize(using = ToStringSerializer.class)` 转字符串，要么前端用 BigInt
4. **参数校验**：`@Valid` + `@NotBlank` 比手写 `if` 优雅
5. **接口文档**：集成 SpringDoc OpenAPI（`springdoc-openapi-starter-webmvc-ui`）

### 20.8 运行方式

```bash
cd 你的项目目录
# 1. 确保 MySQL/MariaDB 已启动，mp_study 库和 user 表已建好（教程 1 第 2 章）
# 2. 启动
mvn spring-boot:run
# 3. 测试（端口看 application.yml，本教程配的是 8081）
curl "http://localhost:8081/users?page=1&size=2"
```

---

## 全教程总结

### 四篇讲了什么

| 篇 | 章节 | 核心内容 |
|----|------|---------|
| 1 | 1-5 | 版本选型、DDL/DML、pom/yml、第一个 CRUD、常用注解 |
| 2 | 6-12 | QueryWrapper 全家桶、Lambda 版、自定义 SQL、IService、批量 |
| 3 | 13-17 | 代码生成器、Db 静态工具、逻辑删除、枚举、JSON |
| 4 | 18-20 | 分页插件、PageResult、综合实战 |

### 版本关键变更清单（2022-2023 教程会坑你的地方）

| 变更 | 旧写法（3.5.3 及以前） | 新写法（3.5.18） |
|------|----------------------|-----------------|
| Starter | `mybatis-plus-boot-starter` | **`mybatis-plus-spring-boot4-starter`** |
| IService | `...extension.service.IService` | **`...spring.service.IService`** |
| ServiceImpl | `...extension.service.impl.ServiceImpl` | **`...spring.service.impl.ServiceImpl`** |
| 分页插件依赖 | starter 自带 | **必须加 `mybatis-plus-jsqlparser`** |
| JSON 处理器 | `JacksonTypeHandler` | **`Jackson3TypeHandler`**（SB4 用 Jackson 3） |
| Db 静态查询 | `Db.getById(Class, id)` | **`Db.getById(id, Class)`** |
| Db 静态列表 | `Db.list(Class, wrapper)` | **`Db.list(wrapper)`**，wrapper 必须带 Class |
| Spring Boot | 2.7 / 3.2 | **4.2.0**（JDK 27 环境唯一可靠选择） |

### 学习路线建议

```
第 1 篇（1 天）→ 跑通第一个 CRUD，感受 MP 省了多少代码
第 2 篇（2-3 天）→ 条件构造器是日常用得最多的，Lambda 版必须熟
第 3 篇（1-2 天）→ 代码生成器一次学会，以后建表即生成
第 4 篇（1 天）→ 综合实战把碎片串成完整接口
```

**下一步学什么**：

- Spring Boot 进阶：参数校验、统一异常、拦截器、AOP 日志
- MyBatis-Plus 剩余：多租户、动态表名、乐观锁、SQL 注入器
- 工程化：Maven 多模块、Nacos 配置中心、网关
