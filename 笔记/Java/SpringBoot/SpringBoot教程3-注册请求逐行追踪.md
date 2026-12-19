# 一条注册请求逐行追踪

这篇接 [[SpringBoot教程3-实战认证与JWT|Spring Boot 教程 3]]。只跟一条请求走到底。假设 `big-event` 已启动，MySQL 可以连接，`sb_study.user` 中还没有 `zhaoliu`。下面的行号对应 [本次上传的 big-event 源码](https://github.com/wanglingyuan529-droid/big-event/tree/99ec97c189d1ec046a4ac3d38894162ee87df02f)。所有 Java 文件的路径都从 `src/main/java/com/example/sb/` 往下找。在 VS Code 打开文件后，按 **Ctrl+G** 输入行号就能跳过去。

代码块左边的数字是源文件行号。只看写了什么和数据交给了谁，注释、空行和与注册无关的方法可以先略过。

## 1. PowerShell 发出 POST

在 PowerShell 里执行下面四行。第一列是本段的步骤编号。

```text
1  $base = 'http://127.0.0.1:8080'
2  $json = 'application/json; charset=utf-8'
3  $register = @{username='zhaoliu'; password='123456'} | ConvertTo-Json
4  Invoke-RestMethod -Method Post -Uri "$base/user/register" -ContentType $json -Body $register
```

| 行 | 这一行在做什么 |
| --- | --- |
| 1 | 把服务地址存进 `$base`。`127.0.0.1` 指自己的电脑，`8080` 是 Spring Boot 应用监听的端口。项目的 `src/main/resources/application.yml` 第 2、3 行设置了这两个值。 |
| 2 | 准备请求头 `Content-Type` 的值。它告诉服务端，请求正文是 UTF-8 编码的 JSON。 |
| 3 | 先在 PowerShell 里写两组键值，再用 `ConvertTo-Json` 转成文本。发出去的正文相当于 `{"username":"zhaoliu","password":"123456"}`。 |
| 4 | 真正发送请求。`-Method Post` 选请求方式，`-Uri` 拼出完整网址，`-ContentType` 设置请求头，`-Body` 放刚才的 JSON。PowerShell 在这里等服务器回答。 |

现在数据还是 **HTTP 请求里的 JSON 文本**。

## 2. Spring 根据 POST 和路径找到控制器

打开 **`controller/UserController.java`**。内嵌 Tomcat 收到请求后，Spring MVC 根据已经登记的请求方式和路径找方法。

```text
18  @RestController
19  @RequestMapping("/user")
20  public class UserController {
27      @PostMapping("/register")
28      public Result<Void> register(@RequestBody @Valid RegisterDTO dto) {
```

| 行 | 这一行在做什么 |
| --- | --- |
| 18 | 把这个类登记成处理 Web 请求的控制器。方法返回的数据可以由 Spring 写到 HTTP 响应正文。 |
| 19 | 给这里的接口统一加上 `/user` 前缀。 |
| 20 | 声明装着接口方法的类 `UserController`。 |
| 27 | 标记下面的方法处理 `POST /register`。和第 19 行的前缀拼起来，正好匹配 PowerShell 发来的 `POST /user/register`。 |
| 28 | 定下方法参数和返回类型。`@RequestBody` 要求从请求正文读 JSON，`RegisterDTO dto` 指定要装成什么对象，`@Valid` 要求执行校验。此时 Spring 正在准备参数，下一行的方法体还没执行。`Result<Void>` 表示最后会给一份回执，其中没有额外的业务数据。 |

## 3. 在执行方法体前，把 JSON 装进对象并检查

第 28 行的 `RegisterDTO` 指向 **`dto/RegisterDTO.java`**。Spring 的 JSON 转换器按 `username` 和 `password` 这两个名字取值，再创建一个 Java 对象。

```text
6  public record RegisterDTO(
7          @NotBlank(message = "用户名不能为空") @Pattern(regexp = "\\S{5,16}", message = "用户名须为 5–16 个非空白字符") String username,
8          @NotBlank(message = "密码不能为空") @Pattern(regexp = "\\S{5,16}", message = "密码须为 5–16 个非空白字符") String password) {
9  }
```

| 行 | 这一行在做什么 |
| --- | --- |
| 6 | 声明一份接收注册数据的 Java `record`。Java 会根据括号里的字段生成构造器和读取方法。 |
| 7 | 接收 `username`。`@NotBlank` 拒绝缺失、空串和全空白。`@Pattern` 要求 5 到 16 个非空白字符。本例的 `zhaoliu` 有 7 个字符，通过。 |
| 8 | 用同样的规则检查 `password`。本例的练习输入有 6 个字符，通过。 |
| 9 | 结束 record 声明。这里的类体是空的，字段和约束已写在上面。 |

这里真正执行校验的是 Spring 调用的校验器。`RegisterDTO.java` 给出字段与规则。你在第 4.4 节填 `ab` 时，就是第 7 行的规则未通过。本例通过后，Spring 可以执行控制器的方法体。

## 4. Controller 把两个字符串交给 Service

回到 **`controller/UserController.java` 第 29 行**。这才是你写的 `register()` 方法体里第一条执行的语句。

```text
29  userService.register(dto.username(), dto.password());
```

先执行 `dto.username()` 和 `dto.password()` 取出两个字符串，再把它们作为实参传给 `userService.register(...)`。至此，Service 接收的是 **两个普通的 Java 字符串**，和 Java SE 里调用方法一样。

这里容易卡在 `userService` 从哪来的。沿着下面几行能找到它指向谁。这些是启动时准备好的，收到请求后直接使用。

| 位置 | 代码 | 这行做了什么 |
| --- | --- | --- |
| `controller/UserController.java` 第 21 行 | `private final UserService userService;` | 给控制器留一个字段，用来保存注入的 Service 对象。 |
| 同文件第 23 行 | `public UserController(UserService userService) {` | 构造器声明创建控制器需要一个实现了 `UserService` 的对象。 |
| 同文件第 24 行 | `this.userService = userService;` | 把 Spring 传进来的对象存到第 21 行的字段。 |
| `service/UserService.java` 第 6 行 | `public interface UserService extends IService<User> {` | 定义接口类型，并继承 MyBatis-Plus 提供的通用操作声明。 |
| 同文件第 7 行 | `void register(String username, String password);` | 约定 `register` 收两个字符串。`void` 表示这个业务方法处理完直接返回，不带值。 |
| `service/impl/UserServiceImpl.java` 第 12 行 | `@Service` | 让 Spring 管理这个具体实现。 |
| 同文件第 13 行 | `public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {` | `implements UserService` 让它能传给上面的构造器。`extends ServiceImpl<UserMapper, User>` 让它继承此实体的查询和保存能力。 |
| 同文件第 29、30 行 | `@Override` 和 `public void register(String username, String password) {` | `@Override` 让编译器检查方法签名，实际执行从第 30 行定义的这个方法进入。 |

所以，控制器第 29 行发出调用后，接下来看的文件是 **`service/impl/UserServiceImpl.java`**。

## 5. Service 先查用户名是否已存在

```text
31  User existing = lambdaQuery().eq(User::getUsername, username).one();
32  if (existing != null) {
33      throw new BizException("用户名已被占用");
34  }
```

- **第 31 行**从左往右读。`lambdaQuery()` 准备查询，`eq(User::getUsername, username)` 设置“用户名等于 `zhaoliu`”这个条件，`one()` 执行查询并尝试取一条结果。`User::getUsername` 在这里用来识别字段，对应 **`entity/User.java` 第 28–30 行**的读取方法。它并没有在某个已有的 `User` 对象上读取用户名。
- **第 32 行**检查有没有查到记录。本例没有查到，`existing` 是 `null`，条件为假。
- **第 33 行**只在查到时才会抛出业务异常。本例跳过它，越过第 34 行的右括号，继续执行第 35 行。

第 31 行里，`one()` 通过 MyBatis-Plus 调用 Mapper，再由 JDBC 驱动把查询发到 MySQL。你可以在项目里找到这几处声明。

| 位置 | 代码 | 这行做了什么 |
| --- | --- | --- |
| `SbApplication.java` 第 8 行 | `@MapperScan("com.example.sb.mapper")` | 启动时让 MyBatis 找到 Mapper 接口，之后业务代码就能使用由框架提供的实现。 |
| `mapper/UserMapper.java` 第 6 行 | `public interface UserMapper extends BaseMapper<User> {` | 声明使用 MyBatis-Plus 已提供的查询和插入操作。项目中没有手写 `UserMapperImpl.java`。 |
| `entity/User.java` 第 8 行 | `@TableName("user")` | 指明 `User` 对应哪张数据库表。 |
| 同文件第 12 行 | `private String username;` | 这是 `User::getUsername` 对应的 Java 字段，查询条件最终使用表的 `username` 列。 |
| `src/main/resources/application.yml` 第 7 行 | `url: "jdbc:mysql://127.0.0.1:3306/sb_study?…"` | 数据库监听 3306。MySQL 驱动连这台机器上的 `sb_study` 库。省略号代表源码中已有的时区和编码参数。 |
| 同文件第 8、9 行 | `username: "${DB_USER}"` 和 `password: "${DB_PASSWORD}"` | 用应用启动时得到的 MySQL 账号和密码连接。它们和这次提交的注册用户名、注册密码是两组数据。 |
| 同文件第 10 行 | `driver-class-name: com.mysql.cj.jdbc.Driver` | 指定 Java 连接 MySQL 所用的驱动类。 |

把这次 SQL 简化成一句，就是 `SELECT … FROM user WHERE username = ?`，参数 `?` 是 `zhaoliu`。查询结果回到第 31 行的 `existing`。如果 MySQL 在这里拒绝账号登录，服务会在查询阶段出错，保存还没开始。

## 6. Service 准备一行数据，再把它写入 MySQL

仍在 **`service/impl/UserServiceImpl.java`**。现在从第 35 行按顺序看。

### 第 35 行创建一个 Java 对象

```text
35  User user = new User();
```

`new User()` 在内存里创建一个对象。`User.java` 没有显式写构造器，所以 Java 提供无参构造器。此时还没有发生插入。

### 第 36 行把用户名放进对象

```text
36  user.setUsername(username);
```

`username` 此时是 `zhaoliu`。跟进 **`entity/User.java` 第 32–34 行**。

```text
32  public void setUsername(String username) {
33      this.username = username;
34  }
```

第 32 行接收传入的用户名。第 33 行把它写入当前对象的字段，`this.username` 指对象里自己的位置。第 34 行结束方法，回到 Service。

### 第 37 行先处理练习密码，再放进对象

```text
37  user.setPassword(PasswordUtil.md5(password));
```

先执行括号里的 `PasswordUtil.md5(password)`。进入 **`util/PasswordUtil.java` 第 9–11 行**。

```text
 9  public static String md5(String password) {
10      return DigestUtils.md5DigestAsHex(password.getBytes(StandardCharsets.UTF_8));
11  }
```

- **第 9 行**接住刚才传进来的密码字符串。`static` 让调用者可以用类名 `PasswordUtil` 直接调用。
- **第 10 行**先按 UTF-8 把字符串转成字节，然后调用库里的方法得到课程示例使用的 MD5 摘要字符串，最后把它返回。这是为了沿用本地练习的已有数据。真实项目的密码存储应使用专门的慢密码哈希。
- **第 11 行**结束工具方法。回到第 37 行，把刚返回的摘要交给 `setPassword(...)`。

`setPassword(...)` 则在 **`entity/User.java` 第 40–42 行**。

```text
40  public void setPassword(String password) {
41      this.password = password;
42  }
```

第 40 行收到的已经是摘要字符串。第 41 行把它存进对象的 `password` 字段。第 42 行结束后，内存里的 `User` 有了用户名和摘要，可以交给保存方法。

### 第 38 行执行 INSERT

```text
38  save(user);
39  }
```

- **第 38 行**调用第 13 行继承来的 `save`。MyBatis-Plus 读取刚设好的字段，通过 **`mapper/UserMapper.java` 第 6 行**提供的插入能力和 JDBC 驱动向 MySQL 提交 INSERT。这和第 31 行查重是两次数据库操作。
- **MySQL** 在 `sb_study.user` 里新增一行。简化后的 SQL 是 `INSERT INTO user (username, password) VALUES (?, ?)`。两个参数是用户名和摘要。编号由数据库自增生成，Java 侧对应 **`entity/User.java` 第 10 行**的 `@TableId(type = IdType.AUTO)` 和第 11 行的 `id` 字段。没提供的列由表定义中的默认值处理。
- **第 39 行**走到 `register` 末尾。因为方法是 `void`，处理完成后直接回到调用它的控制器第 29 行，再接着执行控制器第 30 行。

**实际动数据库的是第 31 行的查询和第 38 行的保存。** 中间的 `new User()` 和两个 setter 都是在准备内存里的数据。

## 7. Controller 打包回执，PowerShell 收到结果

回到 **`controller/UserController.java` 第 30 行**。

```text
30  return Result.ok();
```

它会先调用 **`util/Result.java`** 的 `ok`，再把得到的对象交回 Spring。顺着下面的行号走一遍。

```text
3  public record Result<T>(int code, String message, T data) {
4      public static Result<Void> ok() {
5          return ok(null);
6      }
8      public static <T> Result<T> ok(T data) {
9          return new Result<>(200, "操作成功", data);
```

| 行 | 这一行在做什么 |
| --- | --- |
| 3 | 定义回执的三个字段。`T` 让 `data` 可以装不同类型的值。 |
| 4 | 对应控制器调用的无参数 `ok()`。注册完成时只需要给一份成功回执。 |
| 5 | 把 `null` 作为 `data`，转去调用第 8 行那个有参数的 `ok`。 |
| 6 | 无参数方法在这里收尾。它返回的是第 5 行得到的回执对象。 |
| 8 | 接收要放进回执的 `data`，本次为 `null`。 |
| 9 | 创建 `Result` 对象，把 `200`、`操作成功` 和 `null` 按顺序放进三个字段。 |

对象经由控制器第 30 行返回，Spring 把它转成响应正文。正常完成时，HTTP 状态是 200，正文里的 `code` 也是 200。前者是 HTTP 的状态，后者是 `Result.java` 第 9 行创建的业务字段。

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"code":200,"message":"操作成功","data":null}
```

最开始第 4 步的 `Invoke-RestMethod` 到这里收到响应，把 JSON 解析成 PowerShell 对象，再显示出来。你可以回到这一步确认自己收到了什么。

如果想用断点跟一遍，可以从 **`UserController.java` 第 29 行**开始，再到 **`UserServiceImpl.java` 第 31、35、38 行**，最后回到 **`UserController.java` 第 30 行**。每到一处，先看当前变量，再按 F5 继续到下一个断点。
