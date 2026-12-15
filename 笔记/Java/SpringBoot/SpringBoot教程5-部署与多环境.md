# Spring Boot 教程 5：部署、属性配置与多环境开发

> 对应课程「实战篇 30-33」。
> 目标：把项目打成可运行的 jar、讲清配置的加载优先级、用 profile 管理多环境配置。
> 本教程实测环境：**JDK 27 + Spring Boot 4.2.0**。

---

## 第 1 章 Spring Boot 项目部署

### 1.1 打包

```bash
mvn clean package -DskipTests
# 或 IDEA 右侧 Maven 面板 → Lifecycle → package
```

产物：`target/sb-test-0.0.1.jar`（约 46MB，叫 **fat jar / 可执行 jar**，把依赖全打进去了）。

### 1.2 ★血泪坑：`no main manifest attribute`★（实测踩到）

我第一次直接 `jar` 打包后运行：

```bash
java -jar target/sb-test-0.0.1.jar
# no main manifest attribute, in target/sb-test-0.0.1.jar
```

**原因**：普通 `maven-jar-plugin` 打出来的 jar 里 MANIFEST 只有 `Main-Class: JarLauncher` 之类的占位，**没有把启动类写进去**。Spring Boot 的 fat jar 需要 `spring-boot-maven-plugin` 的 `repackage` 目标重新打包一次。

**解决**：pom 里加插件（`spring-boot-starter-parent` 只做版本管理，**插件必须显式声明**才会执行）：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

重新 `mvn package` 后检查 MANIFEST：

```bash
unzip -p target/sb-test-0.0.1.jar META-INF/MANIFEST.MF | grep -E "Main-Class|Start-Class"
```

输出（Spring Boot 4）：

```
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: com.example.sbtest.SbTestApplication
```

- `Main-Class` = Spring Boot 的启动器（负责加载嵌套依赖）
- `Start-Class` = **你自己的 main 方法** ← 打包成功的关键标志

> 旧教程里 `Main-Class` 是 `org.springframework.boot.loader.JarLauncher`（没有 `.launch`），SB3.2+ 换包名了。

### 1.3 运行

```bash
# 前台（Ctrl+C 停止）
java -jar sb-test-0.0.1.jar

# 后台（简单版）
nohup java -jar sb-test-0.0.1.jar > app.log 2>&1 &
```

**实测启动输出**：

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \

Tomcat started on port 9090 (http) with context path '/'
Started SbTestApplication in 2.442 seconds (process running for 2.836)
```

**1.9-2.5 秒启动完毕**，这就是 Spring Boot 和内嵌 Tomcat 的便利。

### 1.4 停服务

```bash
# 找进程
ps -ef | grep "sb-test-0.0.1.jar" | grep -v grep

# 优雅停止
kill <pid>
# 强杀
kill -9 <pid>

# 按端口找（最实用）
lsof -i :8080
ss -tlnp | grep 8080
```

### 1.5 生产环境的最佳实践（了解）

| 方案 | 说明 |
|------|------|
| `nohup` + `kill` | demo 够用，重启机器不会自动拉起 |
| **systemd 服务** | 开机自启、崩溃重启、日志收集（推荐 Linux） |
| Docker | 打成镜像，环境隔离 |
| 云平台（云效/宝塔/K8s） | 课程演示的部署方式 |

**systemd 示例**（`/etc/systemd/system/sb-test.service`）：

```ini
[Unit]
Description=sb-test
After=network.target

[Service]
User=app
WorkingDirectory=/opt/sb-test
ExecStart=/usr/bin/java -jar /opt/sb-test/sb-test-0.0.1.jar
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sb-test
```

> 💬 课程「实战篇 30」演示的是在服务器上装 JDK、传 jar、启动、验证，**建议看视频**（涉及服务器操作界面）。

---

## 第 2 章 Spring Boot 属性配置方式

### 2.1 优先级（从高到低，部分）

```
命令行参数                --server.port=9090
  ↓
Java 系统属性             -Dserver.port=9090
  ↓
环境变量                  SERVER_PORT=9090
  ↓
application-{profile}.yml
  ↓
application.yml
  ↓
默认值
```

**记忆法**：越「临时的」优先级越高——你临时敲的命令行参数最该生效。

### 2.2 各种方式演示

**A. application.yml（最常用）**

```yaml
server:
  port: 8080
```

**B. application.properties（等价，但 yml 更清晰）**

```properties
server.port=8080
```

**C. 命令行参数（测试最常用）**

```bash
java -jar sb-test-0.0.1.jar --server.port=9090
```

实测：

```
Tomcat started on port 9090 (http)
```

**D. 环境变量**（生产环境推荐，不改包）

```bash
export SERVER_PORT=9090
java -jar sb-test-0.0.1.jar
```

命名规则：**去掉前缀、大写、`. `变 `_`**。`spring.data.redis.host` → `SPRING_DATA_REDIS_HOST`。

**E. `-D` 系统属性**

```bash
java -Dserver.port=9090 -jar sb-test-0.0.1.jar
```

**F. 外部配置文件**（运维最爱）

```bash
java -jar sb-test-0.0.1.jar --spring.config.additional-location=/opt/config/
```

把 `application.yml` 放在 `/opt/config/` 下，**不动 jar 就能改配置**。

### 2.3 坑

| 坑 | 说明 |
|----|------|
| 环境变量里 `_` 和 `.` 混用 | 只支持 `.` → `_`，`SERVER_PORT` 有效，`SERVER.PORT` 无效 |
| 命令行参数顺序 | 必须在 `-jar jar` **之后** |
| 中文变量值 | yml 里的中文最好加引号 |
| 配置项拼错 | 不报错、不生效，**最难排查** |

---

## 第 3 章 多环境开发-基础

### 3.1 问题

开发连本地库、测试连测试库、生产连生产库。三种环境（dev / test / prod）的配置要能一键切换。

### 3.2 做法一：拆文件（最常用）

```
src/main/resources/
├── application.yml            ← 公共配置（不含 datasource）
├── application-dev.yml        ← 开发环境
├── application-test.yml       ← 测试环境
└── application-prod.yml       ← 生产环境
```

**application.yml**（公共部分 + 指定激活哪个）：

```yaml
spring:
  profiles:
    active: dev          # 默认开发环境

app:
  jwt:
    secret: big-event-secret-key-2026-very-long-string-at-least-32-bytes
    expire: 7200000
```

**application-dev.yml**：

```yaml
server:
  port: 8082
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/sb_study?useSSL=false&characterEncoding=utf8
    username: root
    password: "123456"
```

**application-prod.yml**：

```yaml
server:
  port: 8083
spring:
  datasource:
    url: jdbc:mysql://prod-db:3306/sb_study?useSSL=false&characterEncoding=utf8
    username: prod_user
    password: ${DB_PASSWORD}    # 生产密码走环境变量
app:
  upload:
    dir: /data/uploads
```

### 3.3 实测

```bash
# 默认（active: dev）
java -jar target/sb-test-0.0.1.jar
# Tomcat started on port 8082 (http)

# 切到 prod
java -jar target/sb-test-0.0.1.jar --spring.profiles.active=prod
# The following 1 profile is active: "prod"
# Tomcat started on port 8083 (http)
```

**改一行配置（`active: dev` → `active: prod`）就切换整套环境配置**。

### 3.4 ★坑：配置文件「独立」是假的★

`application-dev.yml` **不能单独运行**。它只在「被激活」时才被加载：

```
Spring 启动 → 读 application.yml → 看到 profiles.active: dev
           → 再去加载 application-dev.yml → 覆盖同名配置
```

如果 `application.yml` 里没写 `active`，`application-dev.yml` 里的配置**一个都不会生效**，而且不报错。

### 3.5 ★坑：Spring Boot 2.4+ 的配置分隔符★

旧教程（2.4 之前）在一个文件里用 `---` 分隔多环境：

```yaml
# ❌ SB2.4 之前的老写法
---
spring:
  profiles: dev
server:
  port: 8082
```

**2.4 之后 `spring.profiles` 改名为 `spring.config.activate.on-profile`**，且必须写在 `---` 段落里：

```yaml
# ✅ SB 2.4+ / 3.x / 4.x
---
spring:
  config:
    activate:
      on-profile: dev
server:
  port: 8082
```

内容一样的多环境，我更推荐**拆文件**（每个环境一个文件），比 `---` 清晰。

### 3.6 多环境 + 不同配置类的坑

不同环境的「开关」不只是数据库。比如开发环境要开 SQL 日志、关掉缓存，生产环境反过来：

```yaml
# application-dev.yml
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
app:
  debug: true
```

```yaml
# application-prod.yml
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl
app:
  debug: false
```

代码里用 `@Value("${app.debug:false}")` 读，**:false** 是默认值——防止环境文件没配时启动失败。

---

## 第 4 章 多环境开发-分组

### 4.1 为什么要分组

项目一多，配置按「功能」拆：

```
application-prod.yml           → 激活 3 个 group 成员
├── application-prod-db.yml    → 数据库
├── application-prod-redis.yml → 缓存
└── application-prod-oss.yml   → 对象存储
```

**好处**：每个文件单一职责；同一个 `prod` 环境能按需组合（比如某服务不接 OSS 就不加）。

### 4.2 配置

**application.yml**：

```yaml
spring:
  profiles:
    active: dev
    group:
      prod: prod-db, prod-redis, prod-oss
      test: test-db, test-redis
```

**application-prod-db.yml**：

```yaml
logging:
  level:
    root: WARN
app:
  jwt:
    expire: 1111000       # 用来验证 group 生效
```

**application-prod-redis.yml**：

```yaml
mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
```

### 4.3 实测

```bash
java -jar target/sb-test-0.0.1.jar --spring.profiles.active=prod --server.port=8084
```

**三个观察点**：

1. **日志几乎没了** → `application-prod-db.yml` 里的 `logging.level.root: WARN` 生效
2. **Tomcat 在 8084** → 命令行参数覆盖生效
3. **登录 token 的 exp - iat = 1111 秒** → `application-prod-db.yml` 的 `app.jwt.expire: 1111000` 生效

```
payload: {'sub': '3', 'username': 'wangwu', 'iat': 1796983884, 'exp': 1796984995}
exp - iat = 1111 秒  (期望 1111)
```

**结论**：`--spring.profiles.active=prod` 激活了 `prod` 组，组内 3 个文件全部加载。

### 4.4 分组 vs 拆文件的取舍

| 场景 | 推荐 |
|------|------|
| 小项目（1-2 套环境） | 直接 `application-dev.yml` / `application-prod.yml` |
| 中大型（按功能拆） | `spring.profiles.group` |
| 微服务集群 | 配置中心（Nacos / Apollo），**不用本地文件** |

---

## 全教程总结：课程 → 教程映射

| 课程 | 对应位置 |
|------|---------|
| 基础篇 01 概述 | 教程 1 第 1 章 |
| 基础篇 02 入门 | 教程 1 第 2 章 |
| 基础篇 03 工程创建 | 教程 1 第 3 章 |
| 基础篇 04 配置文件 | 教程 1 第 4 章 |
| 基础篇 05 yml 书写和获取 | 教程 1 第 5-6 章 |
| 基础篇 06 整合 mybatis | 教程 2 第 1-4 章 |
| 基础篇 07 Bean 扫描 | 教程 2 第 5 章 |
| 基础篇 08 Bean 注册 | 教程 2 第 6 章 |
| 基础篇 09 注册条件 | 教程 2 第 7 章 |
| 基础篇 10 自动配置原理 | 教程 2 第 8 章（**看视频**） |
| 基础篇 11 自定义 starter | 教程 2 第 9 章（**看视频**） |
| 实战篇 01-02 概述与环境 | 教程 3 第 1-2 章（**看视频 02**） |
| 实战篇 03-05 注册/校验/登录 | 教程 3 第 3-5 章 |
| 实战篇 06-10 JWT/认证/ThreadLocal | 教程 3 第 6-10 章 |
| 实战篇 11-14 用户信息/头像/密码 | 教程 6 第 1-3 章 |
| 实战篇 15-22 分类/文章 | 教程 6 第 4-11 章 |
| 实战篇 23-26 文件上传/OSS | 教程 4 第 1-2 章（**OSS 看视频**） |
| 实战篇 27-29 Redis | 教程 4 第 3-5 章 |
| 实战篇 30-33 部署/多环境 | **本篇** |

## 六篇教程速览

| 篇 | 内容 |
|----|------|
| 1 | 概述、快速入门、工程创建、配置文件、yml 与属性绑定 |
| 2 | 数据访问（MyBatis 转换）、Bean 扫描/注册、条件装配、自动配置原理、自定义 starter |
| 3 | 实战：项目搭建、注册、参数校验、登录、JWT、拦截器、ThreadLocal |
| 4 | 实战：文件上传（本地/OSS）、Redis 登录优化、主动失效 |
| 5 | 部署、属性配置优先级、多环境 dev/test/prod、profiles 分组 |
| 6 | 实战：更新用户信息/头像/密码、文章分类 CRUD、文章管理、条件分页 |

## 本篇速查表

| 需求 | 做法 |
|------|------|
| 打可执行 jar | pom 里加 `spring-boot-maven-plugin` |
| 检查打包成功 | MANIFEST 里有 `Start-Class` |
| 后台运行 | `nohup java -jar xxx.jar > app.log 2>&1 &` |
| 按端口找进程 | `lsof -i :8080` |
| 命令行覆盖配置 | `--server.port=9090` |
| 环境变量覆盖 | `SERVER_PORT=9090`（`.` → `_` 大写） |
| 外部配置 | `--spring.config.additional-location=/opt/config/` |
| 多环境 | `spring.profiles.active: dev` + `application-dev.yml` |
| 多环境分组 | `spring.profiles.group.prod: prod-db, prod-redis` |
| 段落式多环境 | `spring.config.activate.on-profile: dev`（2.4+） |

## 学习路线建议

```
1. 五篇教程按顺序过一遍，每篇代码都敲一遍
2. 重点三块：数据访问（教程 2）、JWT 认证（教程 3）、Redis（教程 4）
3. 视频必看：基础篇 10/11（自动配置原理、自定义 starter）、实战篇 02/24-26（环境搭建、OSS）
4. 做完整项目：把教程 3-4 的接口全实现，再加文章模块，就是简历项目
5. 之后学：Redis 高级、MQ、微服务、Nginx
```
