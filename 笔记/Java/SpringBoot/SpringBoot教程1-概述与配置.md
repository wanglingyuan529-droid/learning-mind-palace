# Spring Boot 教程 1：概述、入门与配置

> 对应课程「基础篇 01-05」。
> 目标：搞清楚 Spring Boot 到底解决了什么问题，跑通第一个接口，学会用 yml 写配置、用代码读配置。
> 本教程实测环境：**JDK 27 + Spring Boot 4.2.0 + Maven 3.10**。

---

## 第 1 章 学习路线与版本说明

### 1.1 这门课怎么学

课程分两块：

| 部分 | 集数 | 内容 |
|------|------|------|
| **基础篇** | 01-11 | Spring Boot 是什么、怎么建工程、配置文件、Bean 管理、自动配置原理、自定义 starter |
| **实战篇** | 01-33 | 一个完整的「文章管理系统」：注册登录、JWT 认证、用户信息、文章分类、文章、文件上传、Redis 优化、部署 |

**建议节奏**：基础篇 3-4 天，实战篇 7-10 天。

### 1.2 版本说明（重要）

课程录制时用的是 **Spring Boot 3.2.x**。你本机是 **JDK 27**，必须用 **Spring Boot 4.2.0**——Spring Boot 3.x 的 Spring Framework 6.2 不支持 JDK 27 的字节码版本（class file 71），启动会报错。

**Spring Boot 3 → 4 的变化对你影响**：

| 变化 | 影响的章节 | 处理方式 |
|------|-----------|---------|
| 自动配置包结构重构 | 基础篇 10 | 原理一致，类名包名变了，教程里给新的 |
| `mybatis-spring-boot-starter` 3.0.4 不兼容 SB4 | 基础篇 06 | **改用 MyBatis-Plus**（你已经学过，正好衔接） |
| Jackson 2 → Jackson 3 | 实战篇（JSON 返回） | 注解兼容，基本无感 |
| Jakarta 命名空间 | 全篇 | `javax.*` 全部换 `jakarta.*`（老教程会坑你） |

> **一句话**：跟着本教程的版本走，代码直接能跑；视频里看到的 `mybatis-spring-boot-starter`、`javax` 都按本教程的写法替换。

---

## 第 2 章 Spring Boot 概述

### 2.1 它是干什么的

**Spring Boot 是 Spring 的「脚手架」**：把 Spring 项目里那些又臭又长的配置（XML、依赖版本、Tomcat 部署）全部自动化。

传统 Spring 项目的痛（课程会逐条讲，这里列结论）：

1. **依赖繁琐**：用 Spring 要手动引 spring-core、spring-beans、spring-context……版本还得凑齐
2. **配置繁琐**：web.xml、applicationContext.xml、spring-mvc.xml 一堆 XML
3. **部署繁琐**：打 WAR 包，扔进外部 Tomcat

Spring Boot 的解法（四个特性）：

| 特性 | 意思 | 一句话 |
|------|------|--------|
| **起步依赖** | 一个 Maven 坐标打包好一整类功能 | `spring-boot-starter-web` 一个依赖 = Spring MVC + Tomcat + JSON |
| **自动配置** | 按约定自动注册 Bean | 引了 MySQL 驱动，自动给你配 DataSource |
| **内嵌服务器** | Tomcat 打进 jar 里 | `java -jar` 直接跑，不用装 Tomcat |
| **外部化配置** | 配置写在 yml/properties/环境变量 | 不用改代码换配置 |

### 2.2 💬 这段建议看视频

课程 01（12:41）讲了 Spring 家族全景：Spring Framework、Spring Boot、Spring Cloud、Spring Data、Spring Security 的关系。**这部分是概念铺垫，听一遍建立印象就行，不用记。**

本教程直接进 02 之后的可操作部分。

---

## 第 3 章 快速入门：第一个接口

### 3.1 三步跑起来

**第一步：pom.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 父工程：Spring Boot 统一管理所有依赖版本 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>sb-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>27</java.version>
    </properties>

    <dependencies>
        <!-- 起步依赖：web 开发全家桶 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
</project>
```

**第二步：启动类**

```java
package com.example.sb;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SbDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(SbDemoApplication.class, args);
    }
}
```

**第三步：Controller**

```java
package com.example.sb.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello Spring Boot";
    }
}
```

运行 `SbDemoApplication.main()`，浏览器打开 `http://localhost:8080/hello`，看到 `Hello Spring Boot`。

**这就是全部**。没有 XML，没有 web.xml，没有 Tomcat 安装。

### 3.2 三个注解拆开看

```java
@SpringBootApplication     // = @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan
```

| 注解 | 作用 |
|------|------|
| `@SpringBootConfiguration` | 标记这是配置类（本质是 `@Configuration`） |
| `@EnableAutoConfiguration` | **自动配置的总开关**：从依赖的 jar 里找配置类，自动注册 Bean |
| `@ComponentScan` | 扫描**当前包及其子包**下所有 `@Component`/`@Service`/`@Controller`/`@Repository` |

> `@ComponentScan` 默认扫描启动类所在包。所以**启动类必须放在最外层包**，Controller 放子包才能被扫到——这是新手第一个坑。

### 3.3 起步依赖做了什么

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

打开它的依赖树：

```bash
mvn dependency:tree -Dincludes=org.springframework.boot:*
```

你会看到它带了：

- `spring-boot-starter`（自动配置核心）
- `spring-boot-starter-json`（Jackson 序列化）
- `spring-boot-starter-tomcat`（内嵌 Tomcat）
- `spring-web` / `spring-webmvc`（MVC）

**一个坐标 = 一整套功能**。想换服务器？把 tomcat 排除，换成 `spring-boot-starter-jetty`。

### 3.4 启动流程（了解即可）

```
main()
  └→ SpringApplication.run()
       ├→ 创建 SpringApplication 对象
       ├→ 准备环境（读 yml/properties/环境变量）
       ├→ 创建 ApplicationContext（IoC 容器）
       ├→ 刷新容器：扫描 Bean、执行自动配置
       └→ 启动内嵌 Tomcat，监听 8080
```

> 💬 这段课程讲得细，但对写代码没有直接影响。**听个大概即可**。

---

## 第 4 章 工程创建

### 4.1 三种方式

| 方式 | 命令/操作 | 适合 |
|------|---------|------|
| **start.spring.io** | 网页勾选依赖，下载 zip | 最推荐，版本清晰 |
| **IDEA 向导** | New Project → Spring Initializr | IDEA 用户习惯 |
| **手写 pom** | 复制 3.1 的 pom | 理解依赖结构 |

### 4.2 start.spring.io 怎么选

打开 <https://start.spring.io/>：

```
Project: Maven
Language: Java
Spring Boot: 4.2.0   ← 本机 JDK 27 必须选 4.x
Java: 27
Dependencies: Spring Web
```

点 Generate 下载 zip，解压用 IDEA 打开。

### 4.3 💬 IDEA 向导要看视频

课程「基础篇 03」（06:21）演示了 IDEA 里 New Project → Spring Initializr 的完整点击流程，**这个建议看视频**（窗口长什么样、路径怎么填，文字描述不如看一遍）。

如果你用命令行，等价操作：

```bash
curl https://start.spring.io/starter.zip \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=4.2.0 \
  -d javaVersion=27 \
  -d groupId=com.example \
  -d artifactId=sb-demo \
  -d dependencies=web \
  -o sb-demo.zip
```

### 4.4 目录结构

```
sb-demo/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/com/example/sb/
│   │   │   ├── SbDemoApplication.java     ← 启动类（必须在最外层）
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── mapper/
│   │   │   └── entity/
│   │   └── resources/
│   │       ├── application.yml            ← 配置文件
│   │       ├── static/                    ← 静态资源
│   │       └── templates/                 ← 模板（Thymeleaf）
│   └── test/
└── target/
```

`resources` 下的文件会被打进 classpath，类里用 `classpath:` 前缀访问。

### 4.5 自动生成的 mvnw

Spring Initializr 会带 `mvnw`、`mvnw.cmd`（Maven Wrapper），作用是不用装 Maven 也能构建。本机已经装了 Maven 3.10，直接用 `mvn` 就行，`mvnw` 可以不管。

---

## 第 5 章 配置文件

### 5.1 两种格式

**application.properties**：

```properties
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3306/test
app.name=sb-demo
```

**application.yml**（推荐，层级清晰）：

```yaml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/test
app:
  name: sb-demo
```

**两者功能完全等价**。同一个 key 同时存在时，**properties 优先级更高**（后加载覆盖先加载）。

### 5.2 常见配置项

```yaml
server:
  port: 8080                     # 端口
  servlet:
    context-path: /api           # 统一前缀（所有接口变成 /api/xxx）

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/db?useSSL=false&serverTimezone=Asia/Shanghai
    username: root
    password: "123456"           # 纯数字要加引号！否则 YAML 解析成数字
    driver-class-name: com.mysql.cj.jdbc.Driver
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true   # 数据库下划线 → Java 驼峰
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl   # 打印 SQL
```

> ★密码坑★：`password: 123456` 是数字，`password: "123456"` 是字符串。YAML 会把你没加引号的数字当 int，某些驱动读不到。**密码一律加引号**。

### 5.3 配置加载优先级

从高到低（只列常用的）：

```
1. 命令行参数 --server.port=9090
2. 环境变量 / JVM 参数 -Dserver.port=9090
3. application-{profile}.yml（如 application-dev.yml）
4. application.yml
5. 默认值
```

**实战用法**：`application.yml` 放公共配置，`application-dev.yml` 放开发环境（本地数据库），`application-prod.yml` 放生产环境。启动时指定：

```bash
java -jar app.jar --spring.profiles.active=prod
```

> 这部分课程在「实战篇 32-33」展开，基础篇先知道有这回事。

### 5.4 外部化配置：不用改代码

```bash
# 改端口
java -jar app.jar --server.port=9090
# 或
java -jar app.jar -Dserver.port=9090
# 或环境变量
SERVER_PORT=9090 java -jar app.jar
```

---

## 第 6 章 yml 配置信息书写和获取

### 6.1 yml 语法规则

| 语法 | 写法 | 例子 |
|------|------|------|
| 键值对 | `key: value`（冒号后**必须**有空格） | `server: ` `port: 8080` |
| 层级 | 缩进（**只能用空格，不能用 Tab**） | 见下 |
| 列表 | `- 元素` | `- Java` |
| 对象 | 缩进 | `person: {name: a}` 或折叠 |
| 字符串引号 | 含特殊字符时加引号 | `cron: "0 0 2 * * ?"` |

**缩进实例**：

```yaml
server:
  port: 8080
  servlet:
    context-path: /api
```

**列表实例**：

```yaml
app:
  hobbies:
    - 篮球
    - 游戏
```

**对象实例**：

```yaml
app:
  person:
    name: 张三
    age: 18
```

### 6.2 获取配置的三种方式

**方式一：@Value（简单类型）**

```java
@Component
public class AppConfig {
    @Value("${app.name}")
    private String appName;

    @Value("${app.jwt.expire}")
    private long expire;
}
```

- 适合零散的一两个值
- 缺点：不支持复杂类型（列表、对象）、不支持松散绑定（`app-name` 和 `appName` 不互通）

**方式二：Environment（代码里动态取）**

```java
@Autowired
private Environment env;

public void show() {
    String name = env.getProperty("app.name");
    Integer port = env.getProperty("server.port", Integer.class);
}
```

- 适合值在运行时才知道的场景
- 缺点：字符串 key，写错编译器不报

**方式三：@ConfigurationProperties（★推荐，批量绑定★）**

```java
@Component
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String name;
    private Jwt jwt = new Jwt();

    public static class Jwt {
        private String secret;
        private long expire;
        // getter/setter
    }
    // getter/setter
}
```

```yaml
app:
  name: sb-test
  jwt:
    secret: my-secret-key
    expire: 3600000
```

- **自动把 `app.*` 下的配置映射到对象字段**
- 支持嵌套对象、列表、Map
- 支持松散绑定：yml 写 `app-name`、`appName`、`APP_NAME` 都能绑定到 `name`
- 需要 getter/setter（Lombok 的 `@Data` 也行）

### 6.3 实测：三种方式一起用

写一个 Controller 暴露配置值：

```java
@RestController
public class HelloController {
    private final AppProperties appProperties;
    public HelloController(AppProperties appProperties) { this.appProperties = appProperties; }

    @GetMapping("/hello")
    public Map<String, Object> hello() {
        Map<String, Object> m = new HashMap<>();
        m.put("appName", appProperties.getName());
        m.put("jwtExpire", appProperties.getJwt().getExpire());
        return m;
    }
}
```

实测输出：

```
GET /hello
{"jwtExpire":3600000,"appName":"sb-test"}
```

**两个值都从 yml 自动绑定成功**，一行 `@Value` 都没写。

### 6.4 @ConfigurationProperties 的两种生效方式

| 方式 | 写法 | 说明 |
|------|------|------|
| 加 `@Component` | `@Component @ConfigurationProperties(prefix="app")` | 最简单，类直接注册为 Bean |
| 加 `@EnableConfigurationProperties` | 启动类 `@EnableConfigurationProperties(AppProperties.class)` | 第三方类不想动源码时用这个 |

第二种常用于自定义 starter（基础篇 11 会讲）。

### 6.5 配置校验（进阶）

`@ConfigurationProperties` 类可以加校验注解，启动时校验配置合法性：

```java
@Component
@ConfigurationProperties(prefix = "app")
@Validated
public class AppProperties {
    @NotBlank(message = "app.name 不能为空")
    private String name;

    @Min(value = 1000, message = "app.jwt.expire 至少 1000 毫秒")
    private long expire;
}
```

yml 配错了启动直接失败，不会跑到运行时才炸。

---

## 本篇实测环境小结

| 项 | 值 |
|----|----|
| JDK | 27.0.1.1 |
| Spring Boot | 4.2.0 |
| Maven | 3.10.0 |
| 启动耗时 | 约 1.8 秒 |
| 端口 | 8082（本教程测试用，你按自己 yml 配） |

## 本篇速查表

| 需求 | 做法 |
|------|------|
| 最小启动 | 父工程 + starter-web + `@SpringBootApplication` + `main()` |
| 改端口 | yml `server.port` 或 `--server.port=xxx` |
| 密码配置 | **必须加引号** `password: "123456"` |
| 取单个值 | `@Value("${key}")` |
| 批量绑定 | `@Component + @ConfigurationProperties(prefix="xxx")` |
| yml 缩进 | 只能空格，冒号后必须有空格 |
| 启动类位置 | 最外层包，否则子包 Bean 扫不到 |

## 下一篇

基础篇 06-11：**Spring Boot 整合 MyBatis-Plus**、Bean 扫描与注册、注册条件、自动配置原理、自定义 starter。
