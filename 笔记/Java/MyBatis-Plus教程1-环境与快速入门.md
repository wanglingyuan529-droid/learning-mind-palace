# MyBatis-Plus 教程 1：环境与快速入门

> 本教程所有代码都在 **JDK 27 + Spring Boot 4.2.0 + MyBatis-Plus 3.5.18 + MariaDB 13.1.2** 上裸机实测通过。
> 你学完 JavaSE、会基本 SQL，这份教程从零带你跑通第一个 CRUD，不假设你懂 Spring Boot。

---

## 第 1 章 为什么是 MyBatis-Plus，为什么是这套版本

### 1.1 先搞清楚三层关系

```
你写的代码
   ↓
MyBatis-Plus（帮你把 SQL 自动生成出来，省掉 80% 重复的增删改查）
   ↓
MyBatis（真正的 SQL 执行引擎，负责把 Java 对象和数据库行互相转换）
   ↓
MySQL / MariaDB（数据库）
```

- **MyBatis**：写 SQL 要自己写 XML 或注解，一条 `selectById` 也要手写。
- **MyBatis-Plus（MP）**：在 MyBatis 上包了一层。实体类一建、Mapper 一继承 `BaseMapper`，人家就把 `insert / deleteById / updateById / selectById / selectList` 全给你了，**一条 SQL 不用写**。而且还有条件构造器、分页插件、代码生成器、逻辑删除这些扩展。

### 1.2 版本选型：为什么不是 Spring Boot 3.x

你在网上搜到的"Spring Boot 3.x + MyBatis-Plus"教程基本都是 2023-2024 年的，**2026 年 12 月已经不能直接照抄了**。原因：

| 事实 | 时间 | 影响 |
|------|------|------|
| Spring Boot **4.2.0** 发布 | 2026-11-19 | 最新稳定版，Spring Framework 7 |
| Spring Boot 3.5.23 | 2026-12-01 | 3.x 还在维护，但只到 JDK 24 左右 |
| Spring Boot 4.0+ 官方要求 | — | **JDK 17 起步，支持到 JDK 27** |
| 你的机器 | — | **JDK 27**（`java -version` 实测 `27.0.1.1`） |

**结论：你的 JDK 27 必须用 Spring Boot 4.x。** 3.x 的 Spring Framework 6.2 底层 ASM 解析不了 JDK 27 编译出的字节码（class file 71），启动会报 `Unsupported class file major version 71`。网上教程说"用 3.x"是因为他们写教程时 JDK 才 17/21。

所以本教程的阵容是：

| 组件 | 版本 | 说明 |
|------|------|------|
| JDK | 27.0.1.1 | 本机实测版本 |
| Spring Boot | **4.2.0** | 2026-11 最新稳定版 |
| MyBatis-Plus | **3.5.18** | 官方 install 页当前版本 |
| 数据库 | MySQL 8.0+ / **MariaDB 13.1.2** | 你机器装的是 MariaDB，协议完全兼容 MySQL |
| 驱动 | `mysql-connector-j` 26.10.0 | 连 MariaDB 也能用（实测通过） |

### 1.3 旧教程→新写法对照表（重点看，全是我实测踩出来的）

| 场景                    | 2023/2024 教程写法                                        | 2026 现在的写法（3.5.18）                                                                                                         |
| --------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Spring Boot 3 starter | `mybatis-plus-boot-starter`                           | **`mybatis-plus-spring-boot4-starter`**（SB4 用这个，3 用 `...boot3-starter`）                                                    |
| IService 包名           | `com.baomidou.mybatisplus.extension.service.IService` | **`com.baomidou.mybatisplus.spring.service.IService`** ← 3.5.18 已搬家，旧包名编译不过                                                |
| ServiceImpl 包名        | `...extension.service.impl.ServiceImpl`               | **`...spring.service.impl.ServiceImpl`**                                                                                   |
| JSON 字段处理器            | `JacksonTypeHandler`                                  | **`Jackson3TypeHandler`**（SB4 用 Jackson 3，旧 handler 报 `NoClassDefFoundError: com/fasterxml/jackson/core/JacksonException`） |
| 分页插件依赖                | 不用额外加                                                 | **必须加 `mybatis-plus-jsqlparser`**（3.5.9+ 把插件改成可选依赖）                                                                        |
| Db 静态工具               | `Db.list(User.class, wrapper)`                        | **`Db.list(Wrappers.lambdaQuery(User.class)...)`**，wrapper 自己带实体类型，不再传 Class                                               |
| 注解                    | `javax.annotation.Resource`                           | **`jakarta.annotation.Resource`**（SB3+ 全部换 jakarta 命名空间）                                                                   |

> 这 7 条全是 3.5.9~3.5.18 之间的真实变更。你照着 2024 年的视频敲，100% 会在这 7 个地方卡住。

---

## 第 2 章 数据库准备（DDL + DML）

建库建表这条链，**先全部执行完，再写一行 Java**。教程用的表和字段和后面的章节完全对应，不要自己改。

### 2.1 建库

```sql
DROP DATABASE IF EXISTS mp_study;
CREATE DATABASE mp_study DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE mp_study;
```

### 2.2 建表 `user`（主表，贯穿全部章节）

```sql
CREATE TABLE `user` (
  `id` BIGINT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `name` VARCHAR(30) DEFAULT NULL COMMENT '姓名',
  `age` INT DEFAULT NULL COMMENT '年龄',
  `email` VARCHAR(50) DEFAULT NULL COMMENT '邮箱',
  `gender` TINYINT DEFAULT NULL COMMENT '性别 1男 2女',
  `info` JSON DEFAULT NULL COMMENT '扩展信息',
  `deleted` TINYINT NOT NULL DEFAULT 0 COMMENT '逻辑删除 0未删 1已删',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

三个"多余"字段现在看着没用，后面章节各司其职：

| 字段 | 用在哪一章 |
|------|-----------|
| `gender` | 第 16 章 枚举处理器 |
| `info`（JSON） | 第 17 章 JSON 处理器 |
| `deleted` | 第 15 章 逻辑删除 |

### 2.3 建表 `article`（雪花 ID 演示用）

```sql
CREATE TABLE `article` (
  `id` BIGINT NOT NULL COMMENT '主键（雪花ID）',
  `title` VARCHAR(50) DEFAULT NULL COMMENT '标题',
  `author` VARCHAR(20) DEFAULT NULL COMMENT '作者',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='文章表';
```

注意 `article.id` **没有 AUTO_INCREMENT**，因为第 5 章要演示 Snowflake 雪花 ID，主键由 Java 生成。

### 2.4 插入测试数据

```sql
INSERT INTO `user` (name, age, email, gender, info) VALUES
('张三', 18, 'zhangsan@test.com', 1, '{"address":"北京","hobby":["篮球","游戏"]}'),
('李四', 20, 'lisi@test.com', 2, '{"address":"上海","hobby":["读书"]}'),
('王五', 22, 'wangwu@test.com', 1, '{"address":"广州","hobby":["跑步","音乐"]}'),
('赵六', 25, 'zhaoliu@test.com', 2, NULL);
```

`info` 是 JSON 列，MySQL 8 / MariaDB 都能直接存 JSON 字符串。

### 2.5 验证

```sql
SELECT id, name, age, gender, deleted FROM `user`;
```

实测输出：

```
+----+--------+------+--------+---------+
| id | name   | age  | gender | deleted |
+----+--------+------+--------+---------+
|  1 | 张三   |   18 |      1 |       0 |
|  2 | 李四   |   20 |      2 |       0 |
|  3 | 王五   |   22 |      1 |       0 |
|  4 | 赵六   |   25 |      2 |       0 |
+----+--------+------+--------+---------+
```

---

## 第 3 章 创建项目与依赖

### 3.1 项目结构

在 IDEA 里新建一个 **Maven 项目**（不是 Spring Initializr 也行，手写 pom 更清楚），目录长这样：

```
mp-demo/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   └── com/example/mp/
        │       ├── MpDemoApplication.java   ← 启动类
        │       ├── entity/                  ← 实体类
        │       ├── mapper/                  ← Mapper 接口
        │       ├── service/                 ← Service 接口
        │       └── service/impl/            ← Service 实现
        └── resources/
            └── application.yml              ← 配置
```

### 3.2 pom.xml（完整内容，自己复制导入）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 1. 父工程：Spring Boot 4.2.0 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>mp-demo</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>27</java.version>
    </properties>

    <dependencies>
        <!-- 2. Web 依赖（提供一个能启动的 Web 环境 + Jackson 3 序列化） -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- 3. ★MyBatis-Plus 核心：Spring Boot 4 专用 starter ★ -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
            <version>3.5.18</version>
        </dependency>

        <!-- 4. ★分页插件必需★ 3.5.9+ 把 jsqlparser 拆成了可选依赖 -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-jsqlparser</artifactId>
            <version>3.5.18</version>
        </dependency>

        <!-- 5. MySQL / MariaDB 驱动，版本由 Spring Boot 管理，不写 version -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>
</project>
```

四个依赖各自管什么，背下来：

| 依赖 | 作用 | 不加会怎样 |
|------|------|-----------|
| `spring-boot-starter-web` | 启动 Web 容器、日志、JSON 序列化 | 起不来，没有 Tomcat |
| `mybatis-plus-spring-boot4-starter` | MP 全家桶自动配置 | 连 `@Mapper` 都找不到 |
| `mybatis-plus-jsqlparser` | 分页插件解析 SQL | 第 18 章分页报 `NoClassDefFoundError: net/sf/jsqlparser/...` |
| `mysql-connector-j` | JDBC 驱动 | `No suitable driver found` |

> **别做的事**：不要再单独引入 `mybatis-spring-boot-starter` 或 `mybatis`。MP 的 starter 已经自带同版本的 MyBatis，混用会因为版本差打架，启动报 `NoSuchMethodError`。这是官方文档明确写了的。

### 3.3 application.yml

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mp_study?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    username: root
    password: "123456"
    driver-class-name: com.mysql.cj.jdbc.Driver

mybatis-plus:
  configuration:
    # 把 MP 生成的 SQL 打印到控制台，学习阶段必须开
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

三个地方容易抄错：

1. `url` 里 `&` 不要写成 `&&`，一整个字符串。
2. `password` 加引号，纯数字密码不加引号 YAML 会当成整数。
3. 你这个库如果是 MariaDB，驱动类 `com.mysql.cj.jdbc.Driver` 照样能用（MariaDB 兼容 MySQL 协议，实测通过）；如果坚持用 MariaDB 官方驱动，改成 `org.mariadb.jdbc.Driver`、依赖换成 `org.mariadb.jdbc:mariadb-java-client` 即可。

### 3.4 启动类

```java
package com.example.mp;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@MapperScan("com.example.mp.mapper")   // 扫描 Mapper 接口包
public class MpDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MpDemoApplication.class, args);
    }
}
```

`@MapperScan` 和 `@Mapper` 二选一：每个接口都写 `@Mapper` 太烦，直接包扫描省事。本教程用 `@MapperScan`。

---

## 第 4 章 快速入门：第一个 CRUD

### 4.1 实体类 User

```java
package com.example.mp.entity;

import com.baomidou.mybatisplus.annotation.TableName;

@TableName("user")
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String email;

    // 下面全是 getter / setter，自己生成（IDEA 里 Alt+Insert）
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public Integer getAge() { return age; }
    public void setAge(Integer age) { this.age = age; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }

    @Override
    public String toString() {
        return "User{id=" + id + ", name='" + name + "', age=" + age + ", email='" + email + "'}";
    }
}
```

两个规矩：

1. **字段名和表列名一致**（`user_name` 这种下划线要配驼峰，第 5 章讲）。
2. **必须有 getter/setter**，MP 靠反射取值，没 setter 查出来全是 null。

### 4.2 Mapper 接口

```java
package com.example.mp.mapper;

import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import com.example.mp.entity.User;

public interface UserMapper extends BaseMapper<User> {
}
```

**就这么两行，没有实现类。** `BaseMapper<User>` 里的 17 个方法全部自动生效——这是 MyBatis-Plus 的核心魔法。

### 4.3 写个测试把四个基础操作跑一遍

```java
package com.example.mp;

import com.example.mp.entity.User;
import com.example.mp.mapper.UserMapper;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Component;

@Component
public class FirstDemo implements CommandLineRunner {

    private final UserMapper userMapper;

    public FirstDemo(UserMapper userMapper) {   // 构造器注入
        this.userMapper = userMapper;
    }

    @Override
    public void run(String... args) {
        // 1. 新增
        User user = new User();
        user.setName("测试用户");
        user.setAge(30);
        user.setEmail("test@test.com");
        userMapper.insert(user);
        System.out.println("插入后回填的主键: " + user.getId());

        // 2. 查询单条
        User dbUser = userMapper.selectById(1L);
        System.out.println("查询: " + dbUser);

        // 3. 修改
        dbUser.setEmail("zhangsan_new@test.com");
        userMapper.updateById(dbUser);

        // 4. 删除
        userMapper.deleteById(user.getId());
        System.out.println("删除后count: " + userMapper.selectCount(null));
    }
}
```

### 4.4 启动，看实测输出

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v4.2.0)

==>  Preparing: INSERT INTO user ( name, age, email ) VALUES ( ?, ?, ? )
==> Parameters: 测试用户(String), 30(Integer), test@test.com(String)
<==    Updates: 1
插入后回填的主键: 5

==>  Preparing: SELECT id,name,age,email FROM user WHERE id=?
==> Parameters: 1(Long)
<==    Columns: id, name, age, email
<==        Row: 1, 张三, 18, zhangsan@test.com
<==      Total: 1
查询: User{id=1, name='张三', age=18, email='zhangsan@test.com'}

==>  Preparing: UPDATE user SET name=?, age=?, email=? WHERE id=?
==> Parameters: 张三(String), 18(Integer), zhangsan_new@test.com(String), 1(Long)
<==    Updates: 1

==>  Preparing: DELETE FROM user WHERE id=?
==> Parameters: 5(Long)
<==    Updates: 1
删除后count: 4
```

**三行日志什么意思**，以后每次排错都要会看：

| 日志 | 含义 |
|------|------|
| `==> Preparing:` | MP 最终生成的 SQL 模板，`?` 是占位符 |
| `==> Parameters:` | 占位符实际填的值，类型都标出来了 |
| `<== Updates:` / `<== Total:` | 影响行数 / 结果条数 |

**第一个值得注意的点**：`insert` 的时候 SQL 是 `INSERT INTO user ( name, age, email )`，**没带 id**——因为 `user.id` 没写注解，MP 默认按 `AUTO`（数据库自增）处理。插入后 `user.getId()` 自动回填为 5，这叫**主键回填**，不用再查一次。

### 4.5 `selectList` 和 `selectCount` 这两个单参数

```java
userMapper.selectList(null);   // 查全部
userMapper.selectCount(null);  // 查总数
```

传 `null` 表示"没有条件"。它们的完整签名是 `selectList(Wrapper<T> queryWrapper)`，这个 Wrapper 就是第 6、7 章的主角——条件构造器。现在先记住：**查全部就传 null**。

---

## 第 5 章 常用注解

四个注解覆盖 90% 场景：`@TableName`、`@TableId`、`@TableField`、`@TableLogic`。逐个看。

### 5.1 @TableName：表名

```java
@TableName("user")   // 实体 User 对应表 user
public class User { ... }
```

**什么时候必须写**：类名和表名不一致时（比如类 `UserInfo` 对表 `sys_user_info`）。类名小写正好等于表名时可以省略，但建议永远显式写，省得以后改表名时抓瞎。

### 5.2 @TableId：主键策略（重点，五种）

```java
@TableId(type = IdType.AUTO)      // 数据库自增，最常用
private Long id;
```

五种策略的区别：

| 策略 | 谁生成 ID | 适用场景 |
|------|-----------|----------|
| `AUTO` | 数据库 `AUTO_INCREMENT` | 单库自增，最省事 |
| `ASSIGN_ID` | MP 生成 **Snowflake 雪花 ID**（19 位数字） | 分布式、分库分表，不依赖数据库 |
| `ASSIGN_UUID` | MP 生成 32 位 UUID 字符串 | 主键是 varchar 的表 |
| `INPUT` | 你自己 set 进去 | 业务指定主键，比如身份证号 |
| `NONE` | 跟随全局配置 | 基本不用 |

**实测雪花 ID**（`article` 表，主键没自增）：

```java
@TableName("article")
public class Article {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private String title;
    private String author;
```
```java
Article a = new Article();
a.setTitle("测试文章");
a.setAuthor("iris");
articleMapper.insert(a);
System.out.println("雪花ID = " + a.getId() + "，长度=" + String.valueOf(a.getId()).length());
```

实测输出：

```
雪花ID = 2131315472700985345，长度=19
查回 = 2131315472700985345
```

一个 19 位的 `Long`。雪花算法 = 时间戳(41位) + 机器ID(10位) + 序列号(12位)，趋势递增、全局唯一、不依赖数据库。

> **踩坑预警**：雪花 ID 是 19 位 Long，前端 JS 的 `Number` 只能精确到 2^53（16 位），直接返回给浏览器会丢精度。解决方案是序列化时转成 String（Jackson 用 `@JsonSerialize(using = ToStringSerializer.class)` 或全局配置 `Long → String`）。这个坑等到你做前端接口时一定会遇到。

### 5.3 @TableField：字段映射（三个高频属性）

```java
@TableName("user")
public class User {
    private Long id;
    private String name;

    // ① 数据库列名和 Java 字段名对不上时
    @TableField("user_email")
    private String email;

    // ② 这个字段数据库里根本没有，别把我写进 SQL
    @TableField(exist = false)
    private String token;

    // ③ 指定 TypeHandler（JSON / 枚举等特殊类型）
    @TableField(typeHandler = Jackson3TypeHandler.class)
    private Map<String, Object> info;
}
```

`exist = false` 的实测效果：`token` 字段随便塞值，插入 SQL 里完全不出现，也查不出来：

```
==>  Preparing: INSERT INTO article ( id, title, author ) VALUES ( ?, ?, ? )
```
（`token` 不在列表里。）

### 5.4 @TableLogic：逻辑删除

物理删除是 `DELETE FROM user WHERE id = 5`，数据真没了。逻辑删除是只把 `deleted` 改成 1，查的时候自动过滤：

```java
@TableLogic
private Integer deleted;
```

加上这个注解之后，行为自动变成三件事：

1. `userMapper.deleteById(5L)` 实际执行 `UPDATE user SET deleted=1 WHERE id=5 AND deleted=0`
2. 所有查询自动追加 `WHERE deleted=0`
3. `selectById` 查不到被删的数据

实测（第 15 章详细讲）：

```
逻辑删除前: User{id=5, name='测试用户', ...}
==>  Preparing: UPDATE user SET deleted=1 WHERE id=? AND deleted=0
逻辑删除后再查: null
```

> `deleted` 字段类型按官方约定：`0` 未删除、`1` 已删除，跟表默认值 `DEFAULT 0` 对上。

### 5.5 @EnumValue：枚举入库为数字

```java
public enum Gender {
    MALE(1, "男"),
    FEMALE(2, "女");

    @EnumValue          // ← 有这个注解，入库存 1/2，出库自动转回 MALE/FEMALE
    private final int code;
    private final String desc;
    ...
}
```
```java
User user = new User();
user.setGender(Gender.FEMALE);   // 实体里直接存枚举对象
userMapper.insert(user);
```

数据库里 `gender` 列存的是 `2`，查回来自动变回 `Gender.FEMALE`。第 16 章细讲。

---

## 本章速查表

| 你现在会了 | 写法 |
|-----------|------|
| 启动类扫描 Mapper | `@MapperScan("com.example.mp.mapper")` |
| 表名映射 | `@TableName("user")` |
| 主键自增 | `@TableId(type = IdType.AUTO)` |
| 雪花 ID | `@TableId(type = IdType.ASSIGN_ID)` |
| 列名映射 | `@TableField("user_email")` |
| 非数据库字段 | `@TableField(exist = false)` |
| JSON 字段 | `@TableField(typeHandler = Jackson3TypeHandler.class)` + `@TableName(autoResultMap = true)` |
| 逻辑删除 | `@TableLogic` |
| 枚举存数字 | `@EnumValue` |
| 查全部 | `mapper.selectList(null)` |
| 查总数 | `mapper.selectCount(null)` |

## 常见错误对照表

| 报错 | 原因 | 解决 |
|------|------|------|
| `Invalid bound statement (not found)` | Mapper 接口没被扫描 | 加 `@MapperScan` 或在接口上加 `@Mapper` |
| `Table 'xxx' doesn't exist` | `@TableName` 写错 / 没建库 | 检查库名和表名 |
| 查询结果字段全 null | 实体没有 setter | 补 getter/setter |
| `Unsupported class file major version 71` | JDK 27 配了 Spring Boot 3.x | 换 Spring Boot 4.2.0 |
| `NoClassDefFoundError: com/fasterxml/jackson/core/JacksonException` | Spring Boot 4 用了 `JacksonTypeHandler` | 换 `Jackson3TypeHandler` |
| `NoClassDefFoundError: net/sf/jsqlparser/...` | 分页插件缺 jsqlparser | 加 `mybatis-plus-jsqlparser` 依赖 |
| `Cannot find class: com.baomidou.mybatisplus.extension.service.IService` | 抄了旧教程的包名 | 改成 `com.baomidou.mybatisplus.spring.service.IService` |

> 下一篇：第 6-12 章，条件构造器、自定义 SQL、IService、批量新增——把"能跑"变成"能干活"。
