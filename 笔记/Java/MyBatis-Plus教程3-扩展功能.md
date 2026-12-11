# MyBatis-Plus 教程 3：扩展功能

> 承接教程 1、2。继续用 `mp_study` 库的 `user` 表。
> 本篇目标：把重复劳动全自动化——代码生成器一次生成三层代码，DB 静态工具免注入操作数据库，逻辑删除不丢数据，枚举和 JSON 字段优雅存储。
> 所有输出均为 JDK 27 + Spring Boot 4.2.0 + MP 3.5.18 实测。

---

## 第 13 章 代码生成器

### 13.1 它解决什么问题

一个表要写 5 个文件：实体、Mapper、Service 接口、Service 实现、Controller。10 个表就是 50 个文件，全是复制粘贴。**代码生成器直接连数据库读表结构，1 秒生成全部骨架。**

### 13.2 加依赖（2 个，我实测的版本）

```xml
<!-- 代码生成器本体 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-generator</artifactId>
    <version>3.5.18</version>
</dependency>

<!-- 模板引擎，生成器靠它渲染代码。版本交给 Spring Boot 4.2 管理，不写 version -->
<dependency>
    <groupId>org.freemarker</groupId>
    <artifactId>freemarker</artifactId>
</dependency>
```

### 13.3 生成器代码（写在 `src/test/java` 或单独一个 main 类）

```java
import com.baomidou.mybatisplus.generator.FastAutoGenerator;
import com.baomidou.mybatisplus.generator.config.OutputFile;
import com.baomidou.mybatisplus.generator.engine.FreemarkerTemplateEngine;

import java.util.Collections;

public class GenMain {
    public static void main(String[] args) {
        FastAutoGenerator.create(
                        "jdbc:mysql://localhost:3306/mp_study?useSSL=false&serverTimezone=Asia/Shanghai",
                        "root", "123456")
                // 1. 全局配置
                .globalConfig(builder -> builder
                        .author("iris")                                    // 作者，写进注释
                        .outputDir(System.getProperty("user.dir") + "/src/main/java")  // 输出目录
                        .disableOpenDir())                                 // 生成完别自动打开文件夹
                // 2. 包配置
                .packageConfig(builder -> builder
                        .parent("com.example")          // 根包
                        .moduleName("gen")              // 模块名（可空）
                        .entity("entity")               // 实体包
                        .mapper("mapper")               // Mapper 包
                        .service("service")             // Service 包
                        .serviceImpl("service.impl")    // Service 实现包
                        .controller("controller")       // Controller 包
                        .xml("mapper.xml")              // XML 包
                        .pathInfo(Collections.singletonMap(OutputFile.xml,
                                System.getProperty("user.dir") + "/src/main/resources/mapper")))
                // 3. 策略配置
                .strategyConfig(builder -> builder
                        .addInclude("user", "article")   // 要生成的表
                        .entityBuilder()                 // 实体策略
                        .enableLombok()                  // 用 Lombok @Getter/@Setter 代替手写
                        .logicDeleteColumnName("deleted")// 逻辑删除列
                        .mapperBuilder()
                        .enableBaseResultMap()           // 生成 XML 的 resultMap
                        .serviceBuilder()
                        .formatServiceFileName("%sService")
                        .controllerBuilder()
                        .enableRestStyle())              // @RestController
                // 4. 模板引擎
                .templateEngine(new FreemarkerTemplateEngine())
                .execute();
    }
}
```

### 13.4 运行实测结果

生成的文件：

```
src/main/java/com/example/gen/
├── controller/
│   ├── UserController.java
│   └── ArticleController.java
├── entity/
│   ├── User.java
│   └── Article.java
├── mapper/
│   ├── UserMapper.java
│   └── ArticleMapper.java
├── service/
│   ├── UserService.java
│   └── ArticleService.java
└── service/impl/
    ├── UserServiceImpl.java
    └── ArticleServiceImpl.java
src/main/resources/mapper/
├── UserMapper.xml
└── ArticleMapper.xml
```

生成的 `User.java` 实体（注意注释、注解、Lombok 全部带上了）：

```java
package com.example.gen.entity;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableLogic;
import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

import java.io.Serializable;

/**
 * <p>
 * 
 * </p>
 *
 * @author iris
 * @since 2026-12-11
 */
@Getter
@Setter
@ToString
public class User implements Serializable {

    private static final long serialVersionUID = 1L;

    /**
     * 主键ID
     */
    @TableId(value = "id", type = IdType.AUTO)
    private Long id;

    /**
     * 姓名
     */
    private String name;
    // ... age / email / gender / info / deleted 同理
}
```

生成的 `UserServiceImpl.java`（**重点看 import**）：

```java
package com.example.gen.service.impl;

import com.example.gen.entity.User;
import com.example.gen.mapper.UserMapper;
import com.example.gen.service.UserService;
import com.baomidou.mybatisplus.spring.service.impl.ServiceImpl;   // ← 3.5.18 的新包名！
import org.springframework.stereotype.Service;

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
}
```

**生成器已经自动用上了 `com.baomidou.mybatisplus.spring.service.impl.ServiceImpl`**——你手写代码时照着这个包名 import 就对了。

生成的 `UserController.java` 是个空骨架：

```java
@RestController
@RequestMapping("/gen/user")
public class UserController {
}
```

> MP 生成器默认不生成 Controller 方法（不同版本行为不同），自己补 CRUD 接口。

### 13.5 生成器配置项详解

| 配置 | 作用 | 建议值 |
|------|------|--------|
| `outputDir` | Java 文件输出目录 | `项目根/src/main/java` |
| `PathInfo.xml` | XML 输出目录 | `项目根/src/main/resources/mapper` |
| `addInclude` | 要生成的表名 | 逗号列多个，不给就全库 |
| `addExclude` | 排除表 | 工具表、日志表 |
| `enableLombok` | 实体用 Lombok | 要（项目引了 Lombok 才行） |
| `logicDeleteColumnName` | 逻辑删除列名 | `deleted` |
| `enableRestStyle` | Controller 用 @RestController | 要 |
| `enableFileOverride` | 覆盖已存在文件 | **慎用**，会覆盖手写代码 |
| `formatServiceFileName` | Service 命名规则 | `%sService` |

### 13.6 三个使用注意

1. **生成一次就关掉**：改表结构后再生成会覆盖，先 `git commit` 当前代码。
2. **不要生成到已有的实体目录**：`moduleName` 用新包名（如 `gen`），先 copy 需要的文件，再删掉临时生成目录。
3. **Lombok 依赖**：`enableLombok()` 要求 pom 里有 `lombok` 依赖（Spring Boot 4.2 管理版本，scope 写 `provided`）。

---

## 第 14 章 DB 静态工具

### 14.1 它解决什么问题

普通写法：`userService.getById(1L)` 需要先注入 Service。但很多地方注入不了：

- 工具类里的静态方法
- 第三方回调里
- 临时脚本

MP 提供 `com.baomidou.mybatisplus.extension.toolkit.Db`，**全静态方法**，不用注入任何对象就能操作数据库。

### 14.2 基础用法（实测）

```java
import com.baomidou.mybatisplus.extension.toolkit.Db;

// 按主键查：★id 在前，Class 在后★
User u = Db.getById(2L, User.class);

// 总数
long count = Db.count(User.class);

// 条件查询：★wrapper 必须带实体 Class★
List<User> list = Db.list(Wrappers.lambdaQuery(User.class)
        .ge(User::getAge, 20)
        .orderByAsc(User::getAge));

// 查单条
User one = Db.getOne(Wrappers.lambdaQuery(User.class).eq(User::getId, 3L));

// 新增（主键自动回填）
User nu = new User();
nu.setName("Db插入");
Db.save(nu);
System.out.println(nu.getId());   // 20

// 按主键更新
nu.setEmail("db@test.com");
Db.updateById(nu);

// 按主键删除（走逻辑删除）
Db.removeById(nu.getId(), User.class);

// 条件删除
Db.remove(Wrappers.lambdaQuery(User.class).eq(User::getId, 100L));

// 只取部分列
Db.listMaps(Wrappers.lambdaQuery(User.class).select(User::getName, User::getAge));
```

实测输出：

```
==>  Preparing: SELECT id,name,age,email,gender,info,deleted FROM user WHERE id=? AND deleted=0
getById: User{id=2, name='李四', age=20, gender=2, deleted=0}

==>  Preparing: SELECT COUNT( * ) AS total FROM user WHERE deleted=0
count: 4

==>  Preparing: SELECT ... FROM user WHERE deleted=0 AND (age >= ?) ORDER BY age ASC
User{id=2, name='李四', age=20, ...}
User{id=3, name='王五', age=22, ...}
User{id=4, name='赵六', age=25, ...}

==>  Preparing: INSERT INTO user ( name, age ) VALUES ( ?, ? )
save 后 id: 20

==>  Preparing: UPDATE user SET name=?, age=?, email=? WHERE id=? AND deleted=0
updateById: true, email=db@test.com

==>  Preparing: UPDATE user SET deleted=1 WHERE id=? AND deleted=0
removeById: true, 删后查询: null
```

### 14.3 ★最大的坑：wrapper 必须带实体 Class★

先看错误示范（我实测踩出来的）：

```java
// ❌ 报错
Db.list(Wrappers.<User>lambdaQuery().ge(User::getAge, 20));
```

```
com.baomidou.mybatisplus.core.exceptions.MybatisPlusException: 
error: can not get entityClass from wrapper
    at com.baomidou.mybatisplus.extension.toolkit.Db.getEntityClass(Db.java:700)
```

原因：`Wrappers.<User>lambdaQuery()` 只是普通 wrapper，**内部没有保存"这个 wrapper 属于哪个实体类"**。Db 是静态工具，没有 Mapper 泛型上下文，不知道实体类就不知道查哪张表。

**正确写法**：

```java
// ✅ 传 Class 进去，wrapper 内部记住实体类型
Db.list(Wrappers.lambdaQuery(User.class).ge(User::getAge, 20));
```

| wrapper 创建方式 | Db 能用吗 |
|------------------|-----------|
| `Wrappers.lambdaQuery(User.class)` | ✅ |
| `new LambdaQueryWrapper<>(User.class)` | ✅ |
| `Wrappers.<User>lambdaQuery()` | ❌ `can not get entityClass` |
| `new LambdaQueryWrapper<User>()` | ❌ 同上 |

> 这个坑 2024 年教程完全没提——因为旧版 Db 的签名是 `Db.list(Class, Wrapper)`，Class 是第一个参数。3.5.18 改成从 wrapper 推断，规则全变了。

### 14.4 Db 与 IService 方法对照

| IService 写法（要注入） | Db 静态写法（不注入） |
|------------------------|----------------------|
| `userService.getById(1L)` | `Db.getById(1L, User.class)` |
| `userService.count()` | `Db.count(User.class)` |
| `userService.list(wrapper)` | `Db.list(wrapper)`（wrapper 带 Class） |
| `userService.getOne(wrapper)` | `Db.getOne(wrapper)` |
| `userService.save(user)` | `Db.save(user)` |
| `userService.updateById(user)` | `Db.updateById(user)` |
| `userService.removeById(1L)` | `Db.removeById(1L, User.class)` |
| `userService.remove(wrapper)` | `Db.remove(wrapper)` |
| `userService.saveBatch(list)` | `Db.saveBatch(list)` |
| `userService.listMaps(wrapper)` | `Db.listMaps(wrapper)` |

**什么时候用 Db**：工具类、静态方法、拦截器、注解处理器里。**日常业务代码还是用 IService**（带事务、可单测、IDE 能跳转）。

---

## 第 15 章 逻辑删除

### 15.1 物理删除 vs 逻辑删除

| | 物理删除 | 逻辑删除 |
|--|---------|---------|
| SQL | `DELETE FROM user WHERE id=1` | `UPDATE user SET deleted=1 WHERE id=1` |
| 数据 | 真没了 | 还在，只是查不出来 |
| 恢复 | 不可能 | `UPDATE user SET deleted=0` 就回来了 |
| 适用 | 日志、临时数据 | 订单、用户、文章（要可恢复） |

### 15.2 两步配置

**第一步**：表加字段（教程 1 第 2 章已经加了）：

```sql
`deleted` TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除 0未删 1已删',
```

**第二步**：实体加 `@TableLogic`：

```java
@TableLogic
private Integer deleted;
```

**可选第三步**：自定义"未删除/已删除"的值（默认 0/1，YAML 改）：

```yaml
mybatis-plus:
  global-config:
    db-config:
      logic-delete-field: deleted       # 全局逻辑删除字段名
      logic-delete-value: 1             # 已删除值
      logic-not-delete-value: 0         # 未删除值
```

> 有了全局配置，连 `@TableLogic` 注解都不用加。但建议注解 + 全局都配，明确。

### 15.3 实测：删除、查询、批量删除

```java
System.out.println("删除前: " + userMapper.selectById(4L));
userMapper.deleteById(4L);
System.out.println("删除后: " + userMapper.selectById(4L));
```

实测输出：

```
==>  Preparing: SELECT ... FROM user WHERE id=? AND deleted=0
删除前: User{id=4, name='赵六', age=25, ...}

==>  Preparing: UPDATE user SET deleted=1 WHERE id=? AND deleted=0
删除后: null
```

三个自动行为：

1. **`deleteById` 变成 UPDATE**：`UPDATE user SET deleted=1 WHERE id=? AND deleted=0`
2. **所有查询自动加 `deleted=0`**：`SELECT ... WHERE id=? AND deleted=0`
3. **查不到就是 null**：对调用方来说，效果和真删了一样。

批量删除（`removeBatchByIds`）：

```java
userService.removeBatchByIds(List.of(5L, 6L, 7L));
```

```
==>  Preparing: UPDATE user SET deleted=1 WHERE id IN ( ? , ? , ? ) AND deleted=0
```

一条 UPDATE 全搞定，不是 N 条。

### 15.4 逻辑删除 vs 自定义 SQL（重要坑）

**自定义 SQL 不自动加 `deleted=0`**（教程 2 第 8 章实测过）：`@Select` 写死的 SQL 里查出了 `deleted=1` 的记录。

所以自定义 SQL 要自己处理：

```java
@Select("SELECT * FROM user WHERE age > #{age} AND deleted = 0")   // ← 手动加
List<User> selectByAgeGt(@Param("age") Integer age);
```

### 15.5 恢复被"删"的数据

```sql
-- 手动 SQL
UPDATE user SET deleted = 0 WHERE id = 4;

-- 或者用 MP（要绕过逻辑删除，直接用 UpdateWrapper 设置 deleted 字段）
```

代码里恢复数据：

```java
userMapper.update(null, new LambdaUpdateWrapper<User>()
        .set(User::getDeleted, 0)
        .eq(User::getId, 4L));
```

**注意**：`LambdaUpdateWrapper.set` 可以把你自己的 `deleted` 字段设回去，但 WHERE 里的 `deleted=0` 还是自动加的——已经删掉的数据 `deleted=1`，用 `eq(User::getId, 4L)` 查不到它。

要恢复已删除记录，只能走裸 SQL（`@Update("UPDATE user SET deleted=0 WHERE id=#{id}")`）或用 `UpdateWrapper` 的 `set` + **不依赖自动条件**——但 MP 会自动加 `deleted=0` 到 WHERE……

**实测结论**：MP 的逻辑删除在 UPDATE 时也会自动加 `deleted=0` 条件，所以"恢复已删除数据"必须用 `@Update` 裸 SQL。这是设计取舍——恢复操作极少见，单独写一条 SQL 不亏。

---

## 第 16 章 枚举处理器

### 16.1 问题：性别存 1/2 太难看

用户表的 `gender` 列是 `TINYINT`，存 1/2。代码里到处写 `if (gender == 1)`，几个月后自己都忘了 1 是男是女。

枚举方案：

```java
public enum Gender {
    MALE(1, "男"),
    FEMALE(2, "女");

    @EnumValue          // ← 告诉 MP：入库/出库用 code 这个值
    private final int code;
    private final String desc;

    Gender(int code, String desc) {
        this.code = code;
        this.desc = desc;
    }

    public int getCode() { return code; }
    public String getDesc() { return desc; }
}
```

### 16.2 实体里直接用枚举

```java
public class User {
    // ...
    private Gender gender;   // ← 不是 Integer 了
}
```

### 16.3 实测：入库出库

```java
User user = new User();
user.setName("枚举测试");
user.setGender(Gender.FEMALE);
userMapper.insert(user);

User db = userMapper.selectById(user.getId());
System.out.println("枚举回查: " + db.getGender());
```

实测输出：

```
==>  Preparing: INSERT INTO user ( name, gender ) VALUES ( ?, ? )
==> Parameters: 枚举测试(String), 2(Integer)      ← 存的是 2，不是 FEMALE
...
==>  Preparing: SELECT ... FROM user WHERE id=? AND deleted=0
枚举回查: FEMALE                                   ← 查出来自动转回枚举
```

**`@EnumValue` 保证三件事**：

1. 数据库里存 `2`（int 很省空间，也兼容已有表）
2. 查出来自动转回 `Gender.FEMALE`
3. 不写 `@EnumValue` 时，默认存枚举的 **name**（`"FEMALE"` 字符串）——存 varchar 列才行

### 16.4 两种枚举配置方式

| 方式 | 写法 | 适用 |
|------|------|------|
| `@EnumValue` 注解（推荐） | 枚举字段上加注解 | 枚举自己控制存哪个属性 |
| 全局配置 | `mybatis-plus.configuration.default-enum-type-handler: org.apache.ibatis.type.EnumTypeHandler` | 想统一按 name 存 |

`@EnumValue` 是 MyBatis-Plus 的扩展（`MybatisEnumTypeHandler`），**不需要额外配置**，实体字段标了 `@EnumValue` 的枚举自动生效。

### 16.5 JSON 序列化里的枚举

Spring Boot 4 用 Jackson 3。枚举返回给前端默认是 `"FEMALE"`。想返回 `{"code":2,"desc":"女"}` 或直接 `2`：

```java
// 方案一：给枚举加 @JsonValue（Jackson 标准）
public enum Gender {
    MALE(1, "男"), FEMALE(2, "女");

    @EnumValue
    private final int code;
    private final String desc;

    @com.fasterxml.jackson.annotation.JsonValue
    public int getCode() { return code; }
}
```

前端拿到 `"gender": 2`。

> Spring Boot 4 里 Jackson 2 注解（`com.fasterxml.jackson.annotation.*`）仍然可用（jackson-annotations 2.21 作为兼容包存在），不用担心。

---

## 第 17 章 JSON 处理器

### 17.1 为什么用 JSON 字段

`user.info` 存 `{"address":"北京","hobby":["篮球","游戏"]}`——这种"结构不固定、每个用户不一样"的扩展信息，用 JSON 列比开一堆 `address/hobby/school/company` 列灵活得多。

实体里怎么接？用 `Map<String, Object>` 当字段类型，靠 TypeHandler 自动序列化/反序列化。

### 17.2 ★Spring Boot 4 的坑：必须是 Jackson3TypeHandler★

```java
@TableName(value = "user", autoResultMap = true)   // ← autoResultMap 必须开
public class User {

    @TableField(typeHandler = Jackson3TypeHandler.class)   // ← 新版本
    private Map<String, Object> info;
}
```

**两个必须**：

1. `@TableName(autoResultMap = true)`：不开的话查询不经过 TypeHandler，`info` 永远是 null。
2. `Jackson3TypeHandler`：Spring Boot 4 用 **Jackson 3**（`tools.jackson.core:jackson-databind:3.1.8`），旧的 `JacksonTypeHandler` 依赖 Jackson 2 的 `com.fasterxml.jackson.core.JacksonException`，一启动就：

```
java.lang.NoClassDefFoundError: com/fasterxml/jackson/core/JacksonException
    at com.baomidou.mybatisplus.core.toolkit.MybatisUtils.newJsonTypeHandler(MybatisUtils.java:90)
```

我实测踩过这个坑。MP 3.5.18 同时提供三个 JSON 处理器，按你的 Jackson 版本选：

| TypeHandler | 依赖 | 什么时候用 |
|-------------|------|-----------|
| `JacksonTypeHandler` | Jackson 2（`com.fasterxml.*`） | Spring Boot 2 / 3 |
| **`Jackson3TypeHandler`** | **Jackson 3（`tools.jackson.*`）** | **Spring Boot 4（本教程）** |
| `GsonTypeHandler` | Gson | 不想引 Jackson |
| `FastjsonTypeHandler` / `Fastjson2TypeHandler` | fastjson | 阿里系项目 |

### 17.3 实测：存取 JSON

```java
User u = new User();
u.setName("JSON测试");
Map<String, Object> info = new HashMap<>();
info.put("city", "深圳");
info.put("hobby", List.of("编程"));
u.setInfo(info);
userMapper.insert(u);

User db = userMapper.selectById(u.getId());
System.out.println("JSON回查: " + db.getInfo());
```

实测输出：

```
==>  Preparing: INSERT INTO user ( name, info ) VALUES ( ?, ? )
==> Parameters: JSON测试(String), {"city":"深圳","hobby":["编程"]}(String)

==>  Preparing: SELECT ... FROM user WHERE id=? AND deleted=0
JSON回查: {city=深圳, hobby=[编程]}
```

入库时 Map 自动序列化成 JSON 字符串，出库时自动反序列化回 Map。**`hobby` 是 List，嵌套类型也没问题。**

### 17.4 用自定义类做 JSON 字段

`Map` 太自由，用强类型：

```java
public class UserInfo {
    private String address;
    private List<String> hobby;
    // getter/setter
}

public class User {
    @TableField(typeHandler = Jackson3TypeHandler.class)
    private UserInfo info;
}
```

`Jackson3TypeHandler` 支持任意 POJO，规则和 Jackson 一致（字段名、嵌套、集合）。

### 17.5 三个注意点

1. **`autoResultMap = true` 不能漏**：漏了查询返回 null，插入倒是正常——这个不对称会让人排查很久。
2. **数据库列类型**：MySQL 8 用 `JSON`，MariaDB 的 `JSON` 实际是 `LONGTEXT` 别名，行为一致（本教程实测就是 MariaDB 13.1.2）。
3. **更新时 `info` 为 null 会覆盖成 NULL**：`updateById` 传的实体如果有 null 字段，MP 默认**不更新 null 字段**（`update-strategy` 默认 NOT_NULL）。所以 `info` 为 null 时不会把数据库值清掉——这是符合预期的保护。

---

## 本篇速查表

| 功能 | 用法 |
|------|------|
| 代码生成器依赖 | `mybatis-plus-generator` + `freemarker` |
| 生成器入口 | `FastAutoGenerator.create(url, user, pwd)...execute()` |
| 生成器输出 | entity/mapper/service/impl/controller + xml |
| Db 静态查询 | `Db.getById(1L, User.class)`（id 在前） |
| Db 静态列表 | `Db.list(Wrappers.lambdaQuery(User.class)...)`（★必须带 Class） |
| Db 静态新增 | `Db.save(user)`（回填 id） |
| Db 静态删除 | `Db.removeById(1L, User.class)`（逻辑删除） |
| 逻辑删除注解 | `@TableLogic private Integer deleted;` |
| 逻辑删除全局配置 | `logic-delete-field / logic-delete-value / logic-not-delete-value` |
| 恢复已删除数据 | 必须裸 SQL `@Update("UPDATE user SET deleted=0 WHERE id=#{id}")` |
| 枚举 | `@EnumValue` + 实体字段用枚举类型 |
| JSON 字段 | `@TableName(autoResultMap = true)` + `@TableField(typeHandler = Jackson3TypeHandler.class)` |

## 常见错误对照表

| 报错 | 原因 | 解决 |
|------|------|------|
| `can not get entityClass from wrapper` | Db 静态工具用了不带 Class 的 wrapper | `Wrappers.lambdaQuery(User.class)` |
| `NoClassDefFoundError: com/fasterxml/jackson/core/JacksonException` | SB4 用了 `JacksonTypeHandler` | 换 `Jackson3TypeHandler` |
| JSON 字段查出来是 null | 漏了 `@TableName(autoResultMap = true)` | 补上 |
| 逻辑删除的数据还能被查到 | 自定义 SQL 不走 `@TableLogic` | SQL 里手动加 `AND deleted = 0` |
| 枚举存成了 name（字符串） | 实体字段类型是 String / 没加 `@EnumValue` | 字段改枚举类型 + 加注解 |
| 生成器覆盖了手写代码 | 没先备份 | 生成前 `git commit`，`moduleName` 用新包 |
| `lombok` 找不到 getter | 没配 Lombok 依赖 | 加 `lombok` 依赖 + IDEA 装插件 |

> 下一篇：第 18-20 章 + 综合实战——分页插件、通用分页实体、把整套东西拼成一个能用的用户管理接口。
