# Spring Boot 教程 2：数据访问与 Bean 管理

> 对应课程「基础篇 06-11」。
> 目标：让 Spring Boot 连上数据库，搞懂 Bean 是怎么被扫描、注册、按条件加载的，最后自己写一个 starter。
> 本教程实测环境：**JDK 27 + Spring Boot 4.2.0 + MyBatis-Plus 3.5.18 + MariaDB 13.1.2**。

---

## 第 7 章 整合数据访问（★本篇最大的版本坑★）

### 7.1 视频里的做法直接照抄会失败

课程「基础篇 06」教的是：

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>3.0.4</version>   <!-- 官方最新版 -->
</dependency>
```

我按这个在 Spring Boot 4.2.0 下实测，**启动直接失败**：

```
UnsatisfiedDependencyException: Error creating bean with name 'userMapper':
Property 'sqlSessionFactory' or 'sqlSessionTemplate' are required
```

### 7.2 为什么会失败（这是 SB4 的核心变化）

**Spring Boot 4 把自动配置按模块拆分了**。我直接翻 jar 包验证：

```bash
unzip -l spring-boot-autoconfigure-4.2.0.jar | grep AutoConfiguration.imports
unzip -p spring-boot-autoconfigure-4.2.0.jar META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
unzip -p spring-boot-jdbc-4.2.0.jar META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

结果：

| 模块 | 里面的自动配置 |
|------|---------------|
| `spring-boot-autoconfigure` | 只剩核心（Aop、context、admin…），**没有 DataSource 了** |
| `spring-boot-jdbc` | `org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration` |
| `spring-boot-webmvc` | `org.springframework.boot.webmvc.autoconfigure.WebMvcAutoConfiguration` |

**注意包名**：`org.springframework.boot.autoconfigure.jdbc.*` 变成了 `org.springframework.boot.jdbc.autoconfigure.*`。

而 `mybatis-spring-boot-autoconfigure 3.0.4` 里的代码是这样写的：

```java
@AutoConfiguration(after = DataSourceAutoConfiguration.class)   // 引用旧包 org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

**旧类在 SB4 里不存在 → 自动配置类加载失败 → 静默跳过 → 没有 sqlSessionFactory → 报错。**

**结论**：MyBatis 官方 starter 目前最高 3.0.4，**不支持 Spring Boot 4**。等官方出 4.x 才能用。

### 7.3 替代方案：MyBatis-Plus（你已经会了）

MP 3.5.18 提供了专门的 SB4 适配版：

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    <version>3.5.18</version>
</dependency>
<!-- 分页插件必须单独引 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.18</version>
</dependency>
<!-- 数据库驱动 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

> 你在 MyBatis-Plus 教程里学的全部内容直接通用，只是把「MP 教程」的库换成实战项目的库。

### 7.4 完整整合代码

**application.yml**：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mp_study?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    username: root
    password: "123456"
    driver-class-name: com.mysql.cj.jdbc.Driver

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true      # user_name → userName
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl   # 打印 SQL
```

**实体**：

```java
@TableName("user")
public class User {
    @TableId
    private Long id;
    private String name;
    private Integer age;
    private String email;
    // getter/setter
}
```

**Mapper**：

```java
public interface UserMapper extends BaseMapper<User> {
}
```

**启动类**（Mapper 接口需要被扫描到）：

```java
@SpringBootApplication
@MapperScan("com.example.sb.mapper")
public class SbTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SbTestApplication.class, args);
    }
}
```

**Controller**：

```java
@RestController
public class UserController {
    private final UserMapper userMapper;
    public UserController(UserMapper userMapper) { this.userMapper = userMapper; }

    @GetMapping("/users")
    public List<User> users() {
        return userMapper.selectList(Wrappers.<User>lambdaQuery().orderByAsc(User::getId));
    }
}
```

### 7.5 实测输出

```
GET /users
[{"id":1,"name":"张三","age":18,"email":"..."},{"id":2,"name":"李四","age":20,...},...]
```

SQL 日志（yml 开了 StdOutImpl）：

```
==>  Preparing: SELECT id,name,age,email FROM user ORDER BY id ASC
==> Parameters:
<==      Total: 21
```

**启动耗时 1.8 秒，一次就通**。

### 7.6 数据源的其他细节

**连接池**：SB4 默认 HikariCP。想调参：

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000
```

**不配数据源也能启动**：如果只是写个不需要数据库的接口，删掉 datasource 配置和依赖就行，SB4 不会报错（`@ConditionalOnClass` 让 DataSource 自动配置跳过）。

**多数据源**：课程没讲，实战也用不到，知道 `@DS` 注解读一下即可（那是 dynamic-datasource 插件的）。

---

## 第 8 章 Bean 扫描

### 8.1 默认扫哪里

`@SpringBootApplication` 里包含 `@ComponentScan`，**默认扫描启动类所在包及其所有子包**。

```
com.example.sb
├── SbTestApplication.java        ← 启动类在这里
├── controller/UserController     ✓ 被扫到
├── service/UserService           ✓ 被扫到
├── mapper/UserMapper             ✓ 被扫到
└── utils/StringUtil              ✓ 被扫到

com.other.xxx.OtherService        ✗ 扫不到！
```

**新手第一个坑**：把 Controller 放到启动类的**平级包或上级包**，接口 404。因为扫描没覆盖到。

### 8.2 改扫描范围

```java
@SpringBootApplication(scanBasePackages = {"com.example.sb", "com.third.party"})
```

或者显式写：

```java
@SpringBootApplication
@ComponentScan(basePackages = {"com.example.sb", "com.third.party"})
```

> ★注意★：`@SpringBootApplication` 自带 `@ComponentScan`（扫描启动类所在包），你手动再加一个 `@ComponentScan` 会**覆盖**默认行为。要么用 `scanBasePackages`，要么显式把原包也列进去。

### 8.3 哪些注解会被扫

| 注解 | 等价 | 用途 |
|------|------|------|
| `@Component` | —— | 通用组件 |
| `@Controller` | `@Component` | MVC 控制器 |
| `@RestController` | `@Controller + @ResponseBody` | 返回 JSON 的控制器 |
| `@Service` | `@Component` | 业务层（语义） |
| `@Repository` | `@Component` | 数据层（语义，能翻译异常） |
| `@Configuration` | `@Component` | 配置类 |
| `@Bean` | —— | **不是注解在类上**，是在 `@Configuration` 方法上注册 Bean |

### 8.4 扫描的代价

`@ComponentScan` 是**在启动时扫 classpath**。包越大扫描越慢。启动 1.8 秒里，纯扫描可能占几百毫秒。

**优化建议**：

- 启动类放最外层，但别放到 `com` 这种极大包
- 精确指定 `scanBasePackages`，别扫第三方整个 jar

---

## 第 9 章 Bean 注册

### 9.1 三种注册方式对比

| 方式 | 写法 | 适用 |
|------|------|------|
| **@Component 扫描** | 类上加注解 | 自己的类 |
| **@Bean 方法** | `@Configuration` 类里写方法 | 第三方类、需要复杂初始化 |
| **@Import** | 类上 `@Import(Xxx.class)` | 精确控制导入哪些配置类 |

### 9.2 @Bean：注册第三方对象

场景：要用 `java.time.format.DateTimeFormatter`，它是 JDK 的类，加不了 `@Component`，而且想统一成 yyyy-MM-dd 格式。

```java
@Configuration
public class CommonConfig {

    @Bean
    public DateTimeFormatter dateTimeFormatter() {
        return DateTimeFormatter.ofPattern("yyyy-MM-dd");
    }

    @Bean("orderService")
    public OrderService orderService() {
        return new OrderService("订单服务");
    }
}
```

- `@Bean` 方法的**返回值类型**就是 Bean 类型
- 方法名默认是 Bean 名字，可以用 `@Bean("名字")` 指定
- 需要自定义初始化逻辑时最灵活：
  ```java
  @Bean
  public DataSource dataSource() {
      HikariDataSource ds = new HikariDataSource();
      ds.setJdbcUrl("...");
      ds.setMaximumPoolSize(10);
      return ds;
  }
  ```

### 9.3 @Import：三种用法

**用法一：直接导入普通类**

```java
@Configuration
@Import(ThirdPartyService.class)   // 这个类没有 @Component 也能注册
public class AppConfig {
}
```

**用法二：导入配置类**

```java
@Configuration
@Import({DataSourceConfig.class, RedisConfig.class})
public class AppConfig {
}
```

**用法三：ImportSelector（按条件选择导入哪些类）**

```java
public class MyImportSelector implements ImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata metadata) {
        // 返回要注册的类全限定名数组
        return new String[]{"com.example.sb.service.UserServiceImpl"};
    }
}

@Configuration
@Import(MyImportSelector.class)
public class AppConfig {
}
```

> 这是**自动配置的核心机制**——`@EnableAutoConfiguration` 内部就是用 `ImportSelector` 决定加载哪些自动配置类（第 11 章展开）。

**用法四：ImportBeanDefinitionRegistrar（手动注册 BeanDefinition）**

```java
public class MyRegistrar implements ImportBeanDefinitionRegistrar {
    @Override
    public void registerBeanDefinitions(AnnotationMetadata metadata, BeanDefinitionRegistry registry) {
        // 手动往容器里塞 BeanDefinition，最灵活，也最少用
    }
}
```

### 9.4 三种方式怎么选

```
自己的 Class，想被自动扫到      → @Component 系
第三方 Class，加不了注解        → @Bean
一堆配置类想一次性导入          → @Import(XXX.class)
框架级动态选择导哪些            → ImportSelector
```

### 9.5 Bean 名字冲突

```java
@Bean
public UserService userService() { ... }   // Bean 名 = userService

@Service
public class UserService { ... }           // Bean 名 = userService  ← 冲突！
```

同时存在会报：

```
BeanDefinitionOverrideException: Invalid bean definition ...
```

**解决**：

- 改其中一个的名字（`@Bean("userService2")` 或 `@Service("userService2")`）
- 或 yml 开覆盖（不推荐）：`spring.main.allow-bean-definition-overriding: true`

### 9.6 同类多个 Bean：@Primary 与 @Qualifier

```java
@Configuration
public class Config {
    @Bean("v1") public Cache cache1() { return new MemoryCache(); }
    @Bean("v2") public Cache cache2() { return new RedisCache(); }
}
```

注入时撞车：

```java
@Autowired
private Cache cache;   // NoUniqueBeanDefinitionException
```

```java
@Autowired
@Qualifier("v2")       // 指定名字
private Cache cache;

@Bean
@Primary               // 或者标记默认优先
public Cache cache1() { ... }
```

---

## 第 10 章 注册条件

### 10.1 什么是条件装配

**Bean 可以被"条件"控制是否注册**。Spring Boot 的自动配置就靠这个：类路径有这个类才配置、用户没自己定义才配置、配置项开了才配置。

### 10.2 常用条件注解

| 注解 | 含义 | 典型场景 |
|------|------|---------|
| `@ConditionalOnClass` | classpath 上有这个类才生效 | 引了 MySQL 驱动才配 DataSource |
| `@ConditionalOnMissingClass` | 没有才生效 | 引了 X 才用默认的 Y |
| `@ConditionalOnBean` | 容器里有这个 Bean 才生效 | 有 DataSource 才配 SqlSessionFactory |
| `@ConditionalOnMissingBean` | 容器里**没有**才生效 | **用户自己定义了就尊重用户** |
| `@ConditionalOnProperty` | 配置项满足才生效 | 功能开关 |
| `@ConditionalOnResource` | 有这个资源文件才生效 | 有 `logback.xml` 才配日志 |
| `@ConditionalOnWebApplication` | 是 Web 程序才生效 | Web 专用配置 |

### 10.3 实战：配置开关 + 尊重用户

```java
@Configuration
public class ReportConfig {

    // 只有 yml 里 app.report.enabled=true 才注册
    @Bean
    @ConditionalOnProperty(prefix = "app.report", name = "enabled", havingValue = "true")
    public ReportService reportService() {
        return new ReportServiceImpl();
    }

    // 用户没自己定义才用默认实现
    @Bean
    @ConditionalOnMissingBean(name = "cacheManager")
    public CacheManager defaultCacheManager() {
        return new SimpleCacheManager();
    }
}
```

```yaml
app:
  report:
    enabled: true
```

**`@ConditionalOnProperty` 的细节**：

```java
@ConditionalOnProperty(
    prefix = "app.report",
    name = "enabled",
    havingValue = "true",   // 值等于 true 才生效
    matchIfMissing = false  // 配置项不存在时怎么办：false=不生效（默认），true=生效
)
```

### 10.4 条件的执行顺序（坑）

`@ConditionalOnMissingBean` 依赖「容器里有没有这个 Bean」。**Bean 注册顺序决定判断结果**，所以：

- `@ConditionalOnMissingBean` 要放在**自动配置类**里（自动配置在用户配置之后处理）
- 不要在同一个配置类里「先写 A 再写依赖 A 的 B」时用条件，容易判断错
- 用 `@AutoConfigureAfter` / `@AutoConfigureBefore` 明确调整顺序

### 10.5 条件不生效怎么排查

启动加参数：

```bash
java -jar app.jar --debug
```

日志里会打印 **Condition Evaluation Report**：

```
Positive matches:
-----------------
   UserConfig#reportService matched
      - @ConditionalOnProperty (app.report.enabled=true) matched

Negative matches:
-----------------
   RedisAutoConfiguration matched
      - @ConditionalOnClass found required class 'org.springframework.data.redis.core.RedisOperations'
   ...
      - @ConditionalOnProperty did not find property 'spring.data.redis.enabled'
```

**这是排查"为什么我的 Bean 没注册"的终极武器**，建议现在就记住 `--debug`。

---

## 第 11 章 自动配置原理

### 11.1 💬 这集必须看视频

课程「基础篇 10」（30:30）带着源码一层层点进去讲，**这集看视频的效率远高于看文字**。本教程只给结论和 SB4 的版本差异。

### 11.2 一句话原理

```
@SpringBootApplication
  └─ @EnableAutoConfiguration
       └─ @Import(AutoConfigurationImportSelector.class)
            └─ 读 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
                 └─ 拿到所有候选自动配置类的全限定名
                      └─ 用 @Conditional 系列过滤
                           └─ 剩下的注册为 Bean
```

### 11.3 自动配置清单文件的演进

| 版本 | 文件 | 说明 |
|------|------|------|
| Spring Boot 1.x | `META-INF/spring.factories`（key = `EnableAutoConfiguration`） | 最初的方式 |
| Spring Boot 2.7 | 新增 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` | 新方式，一行一个类名 |
| Spring Boot 3.x / 4.x | **只用 imports 文件** | `spring.factories` 里的自动配置**不再生效** |

**自定义 starter 要确保你的 jar 里有这个文件**（第 12 章会给）。

### 11.4 ★SB4 的模块拆分（重要版本差异）★

Spring Boot 4 把原来一个巨大的 `spring-boot-autoconfigure` 拆成了很多小模块。我实测验证过：

| 自动配置类（旧包名） | SB4 里的新模块 | SB4 里的新包名 |
|---------------------|---------------|---------------|
| `autoconfigure.jdbc.DataSourceAutoConfiguration` | `spring-boot-jdbc` | `org.springframework.boot.jdbc.autoconfigure.*` |
| `autoconfigure.web.servlet.WebMvcAutoConfiguration` | `spring-boot-webmvc` | `org.springframework.boot.webmvc.autoconfigure.*` |
| `autoconfigure.web.embedded.*` | `spring-boot-web-server` | `org.springframework.boot.web.server.*` |
| `autoconfigure.jmx.*`、`aop.*`、`context.*` | 仍在 `spring-boot-autoconfigure` | 包名不变 |

**这对你的影响**：

1. 网上搜到的「自定义 starter 教程」如果用了旧包名 `@AutoConfiguration(after = DataSourceAutoConfiguration.class)`，在 SB4 下**编译都过不去**
2. 自己写 starter 时，`spring-boot-autoconfigure` 依赖仍然要引，但相关的类可能要从新模块引（如 `spring-boot-jdbc`）

### 11.5 自动配置类长什么样

以自定义 starter 的自动配置为例（SB4 写法）：

```java
@AutoConfiguration                                    // 标记为自动配置类
@ConditionalOnClass(HelloService.class)               // 有这个类才生效
@EnableConfigurationProperties(HelloProperties.class) // 绑定配置
public class HelloAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean                          // 用户没定义才用默认
    public HelloService helloService(HelloProperties props) {
        HelloService service = new HelloService();
        service.setPrefix(props.getPrefix());
        return service;
    }
}
```

### 11.6 自动配置的执行时机

自动配置**在所有用户定义 Bean 之后**执行。这就是为什么 `@ConditionalOnMissingBean` 能"尊重用户的定义"——用户先注册，自动配置看到已存在就跳过。

### 11.7 看源码的入口

```
SpringApplication.run()
  → refreshContext()
    → ConfigurationClassParser 解析 @Import
      → AutoConfigurationImportSelector.selectImports()
        → AutoConfigurationImportSelector.getCandidateConfigurations()
          → loadFactoryNames() / ImportCandidates.load()
```

用 IDEA 打开 `AutoConfigurationImportSelector` 类，顺着 `getCandidateConfigurations()` 断点跟一遍，比看十篇文章都清楚。

---

## 第 12 章 自定义 starter

### 12.1 什么时候需要

公司内部有一批组件（统一日志、统一异常、内部 SDK），希望「别的项目引一个依赖就能用」。这就是 starter 的场景。

**核心思想**：starter 不是技术，是**打包约定**。

### 12.2 标准结构：两个模块

```
hello-spring-boot-starter/            ← 空壳，只有 pom，依赖下面那个
│   └── pom.xml
hello-spring-boot-autoconfigure/      ← 真正的代码
    ├── pom.xml
    └── src/main/java/com/hello/
        ├── HelloService.java                    ← 你要提供的功能
        ├── HelloProperties.java                 ← 配置项绑定
        └── HelloAutoConfiguration.java          ← 自动配置
    └── src/main/resources/META-INF/spring/
        └── org.springframework.boot.autoconfigure.AutoConfiguration.imports  ← ★核心文件
```

**为什么拆两个模块**：`starter` 只负责"引依赖"，`autoconfigure` 放代码。别人引 starter，等价于引你的代码 + 所有传递依赖。**小项目可以合成一个**，但拆开是规范做法。

### 12.3 完整代码

**hello-spring-boot-autoconfigure/pom.xml**：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-autoconfigure</artifactId>
    </dependency>
    <!-- 配置元数据生成，让 IDE 有自动补全 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-configuration-processor</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

**HelloService.java**：

```java
public class HelloService {
    private String prefix = "Hello";

    public void setPrefix(String prefix) { this.prefix = prefix; }

    public String say(String name) {
        return prefix + ", " + name + "!";
    }
}
```

**HelloProperties.java**：

```java
@ConfigurationProperties(prefix = "hello")
public class HelloProperties {
    private String prefix = "Hello";   // 默认值
    public String getPrefix() { return prefix; }
    public void setPrefix(String prefix) { this.prefix = prefix; }
}
```

**HelloAutoConfiguration.java**：

```java
@AutoConfiguration
@EnableConfigurationProperties(HelloProperties.class)
public class HelloAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public HelloService helloService(HelloProperties properties) {
        HelloService service = new HelloService();
        service.setPrefix(properties.getPrefix());
        return service;
    }
}
```

**★关键文件★ `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`**：

```
com.hello.HelloAutoConfiguration
```

一行一个类全限定名，没有注释、没有 key。**这个文件写错（路径、名字、拼写），自动配置就不生效，而且没有任何报错**——starter 最常见的失败原因。

**使用方的 pom**：

```xml
<dependency>
    <groupId>com.hello</groupId>
    <artifactId>hello-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

**使用方的 application.yml**：

```yaml
hello:
  prefix: "你好"
```

**使用方代码**：

```java
@RestController
public class DemoController {
    private final HelloService helloService;
    public DemoController(HelloService helloService) { this.helloService = helloService; }

    @GetMapping("/hi")
    public String hi() {
        return helloService.say("Spring Boot");
    }
}
```

输出：`你好, Spring Boot!`

### 12.4 💬 这集必须看视频

课程「基础篇 11」（21:56）演示了 IDEA 里**多模块工程怎么建、怎么 install 到本地仓库、怎么在另一个项目里引用**。这部分全是 GUI 操作，**必须看视频**，文字讲不清楚窗口在哪点。

### 12.5 三个必踩的坑

**坑 1：Maven 多模块 install 顺序**

```
先 install autoconfigure，再 install starter
或者直接在父工程 mvn install
```

只引 starter 但没 install autoconfigure，会报 `Could not find artifact`。

**坑 2：imports 文件路径写错**

正确路径（注意 `META-INF/spring/` 和超长文件名）：

```
src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

写成 `META-INF/spring.factories`（老教程）在 SB3/SB4 下不算自动配置，**静默失效**。

**坑 3：使用方扫描不到你的包**

`@AutoConfiguration` 类**不需要**被 `@ComponentScan` 扫描到——它由 imports 文件直接加载。但 `HelloProperties` 需要 `@EnableConfigurationProperties` 注册（上面已写），`HelloService` 通过 `@Bean` 注册。**三个环节缺一个就报 NoSuchBeanDefinitionException**。

### 12.6 验证 starter 生效的三个检查点

```bash
# 1. 你的 jar 里有没有 imports 文件
unzip -l hello-spring-boot-autoconfigure-1.0.0.jar | grep imports

# 2. 启动日志有没有加载
java -jar app.jar --debug 2>&1 | grep -i "HelloAutoConfiguration"

# 3. 接口能不能调通
curl http://localhost:8080/hi
```

---

## 本篇速查表

| 需求 | 做法 |
|------|------|
| SB4 连数据库 | **MyBatis-Plus** `mybatis-plus-spring-boot4-starter`（官方 MyBatis starter 3.0.4 不兼容） |
| 扫不到 Bean | 检查启动类位置 / `scanBasePackages` |
| 注册第三方类 | `@Bean` 方法 |
| 批量导入配置类 | `@Import({A.class, B.class})` |
| 功能开关 | `@ConditionalOnProperty` |
| 尊重用户定义 | `@ConditionalOnMissingBean` |
| 排查 Bean 没注册 | 启动加 `--debug` 看 Condition Report |
| 自动配置清单 | `META-INF/spring/...AutoConfiguration.imports` |
| SB4 包名变化 | `autoconfigure.jdbc.*` → `org.springframework.boot.jdbc.autoconfigure.*` |

## 下一篇

实战篇 01-10：完整项目搭建、注册接口、参数校验、登录流程、JWT 认证、拦截器 + ThreadLocal。
