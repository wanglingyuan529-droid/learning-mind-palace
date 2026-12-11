# MyBatis-Plus 教程 2：核心功能

> 承接教程 1，继续用 `mp_study` 库和 `user` 表。本篇所有 SQL 日志都是真实运行输出。
> 本篇目标：把"能跑"练成"能干活"——条件查询、自定义 SQL、Service 层、批量操作。

本章的数据库状态（教程 1 结尾的真实数据）：

```
+----+--------+------+----------------------+--------+
| id | name   | age  | email                | gender |
+----+--------+------+----------------------+--------+
|  1 | 张三   |   18 | zhangsan@test.com    |      1 |
|  2 | 李四   |   20 | lisi@test.com        |      2 |
|  3 | 王五   |   22 | wangwu@test.com      |      1 |
|  4 | 赵六   |   25 | zhaoliu@test.com     |      2 |
+----+--------+------+----------------------+--------+
```

---

## 第 6 章 条件构造器 QueryWrapper

### 6.1 它解决什么问题

`selectList(null)` 查全部。要是查"年龄大于 18 且名字带张"，传统写法：

```java
// 不用 MP 的话，你得在 XML 里写 <where> <if> 一堆标签，或者自己拼字符串
String sql = "SELECT * FROM user WHERE age > 18 AND name LIKE '%张%'";
```

`QueryWrapper` 就是替代拼接字符串的——**链式调用翻译成 WHERE 条件**。

### 6.2 第一个例子：select + ge + like + orderBy

```java
QueryWrapper<User> qw = new QueryWrapper<>();
qw.select("id", "name", "age")
  .ge("age", 18)
  .like("name", "张")
  .orderByDesc("age");
List<User> list = userMapper.selectList(qw);
```

实测 SQL：

```
==>  Preparing: SELECT id,name,age FROM user WHERE deleted=0 AND (age >= ? AND name LIKE ?) ORDER BY age DESC
```

三个重点：

1. `select("id", "name", "age")` → 只查这三列，生成的 `SELECT id,name,age`，**不查 email/gender/info**，数据量小很多。
2. 你只写了 `age >= ? AND name LIKE ?`，但 SQL 里**自动多出 `deleted=0 AND (...)`**——这是教程 1 的 `@TableLogic` 在干活。你写的所有条件都被括进 `(...)` 里。
3. `like("name", "张")` 生成的是 `name LIKE '%张%'`（两边都带 %）。

### 6.3 常用条件方法速查

| 方法 | 生成的 SQL | 说明 |
|------|-----------|------|
| `eq("age", 18)` | `age = 18` | 等于 |
| `ne("age", 18)` | `age <> 18` | 不等于 |
| `gt / ge` | `>` / `>=` | 大于 / 大于等于 |
| `lt / le` | `<` / `<=` | 小于 / 小于等于 |
| `between("age", 18, 22)` | `age BETWEEN 18 AND 22` | 闭区间 |
| `like("name", "张")` | `name LIKE '%张%'` | 两边模糊 |
| `likeLeft("name", "张")` | `name LIKE '%张'` | 左模糊 |
| `likeRight("name", "张")` | `name LIKE '张%'` | 右模糊（能走索引） |
| `in("id", 1, 2, 3)` | `id IN (1,2,3)` | 集合查询 |
| `isNull("email")` | `email IS NULL` | 为空 |
| `isNotNull("email")` | `email IS NOT NULL` | 不为空 |
| `orderByAsc("age")` | `ORDER BY age ASC` | 升序 |
| `orderByDesc("age")` | `ORDER BY age DESC` | 降序 |
| `groupBy("gender")` | `GROUP BY gender` | 分组 |
| `having("count(*) > 1")` | `HAVING count(*) > 1` | 分组后过滤 |
| `last("limit 1")` | 直接拼在最后 | **慎用，见 6.6** |

### 6.4 or 的优先级：坑中坑

```java
QueryWrapper<User> qw = new QueryWrapper<>();
qw.like("name", "张").or().gt("age", 22);
```

直觉上以为会生成 `name LIKE '%张%' OR age > 22`，然后整个 WHERE 变成 `deleted=0 AND name LIKE ... OR age > 22`——**如果真这样，逻辑删除就失效了**。

实际实测输出：

```
==>  Preparing: SELECT ... FROM user WHERE deleted=0 AND (name LIKE ? OR age > ?)
```

MP 自动把你的条件**整体括起来**：`deleted=0 AND (name LIKE ? OR age > ?)`。**逻辑删除永远有效**，这个设计很贴心。

但 `and` 嵌套还是要自己写，比如查"（年龄小于 20 或 年龄大于 22）"：

```java
qw.and(w -> w.lt("age", 20).or().gt("age", 22));
```

```
==>  Preparing: SELECT ... FROM user WHERE deleted=0 AND ((age < ? OR age > ?))
```

`and(Consumer)` 接受一个 lambda，参数是同一个 wrapper，**里面的条件会被单独括起来**。多层嵌套就套多个 `and(...)`。

### 6.5 in + between 组合

```java
QueryWrapper<User> qw = new QueryWrapper<>();
qw.in("id", 1, 2, 3).between("age", 18, 22);
```

```
==>  Preparing: SELECT ... FROM user WHERE deleted=0 AND (id IN (?,?,?) AND age BETWEEN ? AND ?)
```

链式方法之间默认是 `AND`，不用自己写 `and()`。

### 6.6 last：直接把字符串拼到 SQL 末尾

```java
QueryWrapper<User> qw = new QueryWrapper<>();
qw.orderByDesc("age").last("limit 1");
```

```
==>  Preparing: SELECT ... FROM user WHERE deleted=0 ORDER BY age DESC limit 1
```

`last` 的内容**原样拼在 SQL 最后**，不走预编译。所以：
- 用来做 `limit`、`for update` 这类真没办法用别的方法表达的语句。
- **绝对不能把用户输入塞进 last**，会 SQL 注入（`last("order by " + userInput)` 直接是漏洞）。

能不用就不用。分页用第 18 章的 `Page`，别自己 `last("limit")`。

### 6.7 selectMaps / selectObjs：只取部分列

有时候不想要完整实体，只想要"姓名 + 年龄"这样的两列：

```java
List<Map<String, Object>> maps = userMapper.selectMaps(
        new QueryWrapper<User>().select("name", "age").orderByAsc("age"));
```

实测：

```
==>  Preparing: SELECT name,age FROM user WHERE deleted=0 ORDER BY age ASC
selectMaps: [{name=张三, age=18}, {name=李四, age=20}, {name=王五, age=22}, {name=赵六, age=25}]
```

只想要一列：

```java
List<Object> objs = userMapper.selectObjs(
        new QueryWrapper<User>().select("name").orderByAsc("age"));
// [张三, 李四, 王五, 赵六]
```

这两个方法适合做统计、下拉框选项、报表这类"只要值不要对象"的场景。

### 6.8 condition 参数：动态条件（动态 SQL 的替代）

需求：搜索框传了关键字才按名字模糊查，没传就查全部。旧写法是 `<if test="...">`，MP 的写法是：

```java
String keyword = null;   // 用户没输入
QueryWrapper<User> qw = new QueryWrapper<>();
qw.like(keyword != null, "name", keyword);   // 第一个参数是 boolean
userMapper.selectList(qw);
```

实测（keyword 为 null）：

```
==>  Preparing: SELECT ... FROM user WHERE deleted=0
```

`like(false, ...)` 时整个条件不生效。第一个参数是"是否拼接到这个条件"，**所有条件方法都重载了带 condition 的版本**：

```java
qw.gt(age != null, "age", age);
qw.in(ids != null && !ids.isEmpty(), "id", ids);
qw.between(start != null && end != null, "age", start, end);
```

### 6.9 UpdateWrapper：条件更新

`updateById` 只能按主键改。要按条件改，用 `UpdateWrapper`：

```java
int rows = userMapper.update(null, new UpdateWrapper<User>()
        .set("email", "wrapper_update@test.com")
        .eq("id", 1L));
```

实测：

```
==>  Preparing: UPDATE user SET email=? WHERE deleted=0 AND (id = ?)
update 返回: 1
```

两点：

1. `set("列名", 值)` 是要改的字段，`eq(...)` 是 WHERE。
2. 第一个参数传 `null` 表示"不用实体对象，只用 wrapper 的 set"。也可以传实体对象 + wrapper（实体里的非空字段会被改）：
   ```java
   User u = new User();
   u.setAge(26);
   userMapper.update(u, new UpdateWrapper<User>().eq("id", 4L));
   // UPDATE user SET age=? WHERE ... 
   ```
3. `UPDATE user SET ... WHERE deleted=0`——逻辑删除条件同样自动加。

---

## 第 7 章 Lambda 条件构造器（推荐写法）

### 7.1 为什么推荐 Lambda 版

`QueryWrapper` 用**字符串列名**：`qw.eq("age", 18)`。风险：

- 列名写错不报错，运行时报 `Unknown column 'agee'`。
- 重构实体字段名时 IDEA 不会提示。
- 没有自动补全。

`LambdaQueryWrapper` 用**方法引用**：`qw.eq(User::getAge, 18)`。列名错误在**编译期**就报错。

### 7.2 基本用法（和 QueryWrapper 一一对应）

```java
LambdaQueryWrapper<User> lqw = new LambdaQueryWrapper<>();
lqw.eq(User::getAge, 18)
   .like(User::getName, "张")
   .orderByDesc(User::getAge);
userMapper.selectList(lqw);
```

实测（对应 6.2 的例子，用 lambda 写）：

```java
userMapper.selectList(Wrappers.<User>lambdaQuery()
        .gt(User::getAge, 20)
        .select(User::getName, User::getAge)
        .orderByAsc(User::getAge))
```

```
==>  Preparing: SELECT name,age FROM user WHERE deleted=0 AND (age > ?) ORDER BY age ASC
User{id=null, name='王五', age=22, ...}
User{id=null, name='赵六', age=25, ...}
```

注意 `SELECT name,age`——因为 `select(User::getName, User::getAge)` 只查两列，所以查出来 `id` 是 null，这是正常的（只查了两列）。

### 7.3 三种创建方式，选一个用

```java
// 方式一：new
LambdaQueryWrapper<User> w1 = new LambdaQueryWrapper<>();

// 方式二：Wrappers 工具类（推荐）
LambdaQueryWrapper<User> w2 = Wrappers.<User>lambdaQuery();

// 方式三：链式直接返回
userMapper.selectList(Wrappers.<User>lambdaQuery().eq(User::getId, 1L));
```

第三种最省事，单行就能写完。**注意 `<User>` 类型参数不能省**——省了会推断不了。

### 7.4 对应的更新/删除

| 操作 | Wrapper | 创建方式 |
|------|---------|----------|
| 查询 | `LambdaQueryWrapper<T>` | `Wrappers.lambdaQuery()` |
| 更新 | `LambdaUpdateWrapper<T>` | `Wrappers.lambdaUpdate()` |
| 删除 | `LambdaQueryWrapper<T>`（当条件用） | `Wrappers.lambdaQuery()` |

```java
// 按条件更新
userService.update(new LambdaUpdateWrapper<User>()
        .set(User::getEmail, "updated@test.com")
        .eq(User::getId, 1L));

// 按条件删除（逻辑删除）
userMapper.delete(Wrappers.<User>lambdaQuery().lt(User::getAge, 19));
```

`delete(wrapper)` 传查询 wrapper 当条件用，实际执行的是逻辑删除 UPDATE。

### 7.5 选择建议

| 场景 | 推荐 |
|------|------|
| 日常开发 | **Lambda 版**（编译期校验，重构安全） |
| 需要 `select("id", "name")` 这种列名字符串 | 两种都行，Lambda 的 `select(User::getId)` 也行 |
| 动态表名/列名（表名拼接） | QueryWrapper 字符串版 |
| 复杂 SQL 表达式（`having("count(*) > 1")`） | 字符串版 |

**一句话：默认用 Lambda，字符串版只留给表达式和动态拼接。**

---

## 第 8 章 自定义 SQL

### 8.1 什么时候需要自定义 SQL

MP 生成的 SQL 覆盖 80% 场景。剩下 20%：

- 多表关联查询（join）
- 复杂统计（`SUM/AVG/COUNT(DISTINCT)` + `GROUP BY`）
- 数据库特有函数（`DATE_FORMAT`、`FIND_IN_SET`）
- 批量更新、复杂 UPDATE

这些就在 Mapper 接口里写注解 SQL。

### 8.2 @Select / @Update / @Delete / @Insert

```java
public interface UserMapper extends BaseMapper<User> {

    // 1. 单表自定义查询
    @Select("SELECT id, name, age, email FROM user WHERE age > #{age}")
    List<User> selectByAgeGt(@Param("age") Integer age);

    // 2. 自定义更新
    @Update("UPDATE user SET email = #{email} WHERE id = #{id}")
    int updateEmail(@Param("id") Long id, @Param("email") String email);

    // 3. 自定义删除（注意：这是物理删除！不会走 @TableLogic）
    @Delete("DELETE FROM user WHERE id = #{id}")
    int deleteHardById(@Param("id") Long id);
}
```

三个规则：

1. **多参数必须加 `@Param("名字")`**，不然 XML/注解里用不了。单参数可以不写（但建议写）。
2. `#{age}` 是预编译占位符（防注入），`${}` 是字符串拼接（有注入风险，只用于表名/列名这种不能预编译的地方）。
3. **自定义 SQL 不自动应用 `@TableLogic` 逻辑删除**！`@Select` 查出来会包含 `deleted=1` 的脏数据，`@Delete` 是真删除。这是实测确认的行为（教程 1 第 4 章实测输出里，自定义 SQL 查出了逻辑删除的记录）。

### 8.3 自定义 SQL + Wrapper：两全其美

自定义 SQL 想用 Wrapper 的条件拼能力？用 `${ew.customSqlSegment}`：

```java
@Select("SELECT id, name, age, email FROM user ${ew.customSqlSegment}")
List<User> selectByWrapper(@Param(Constants.WRAPPER) Wrapper<User> wrapper);
```

`Constants.WRAPPER` 的值就是字符串 `"ew"`，等价于写 `@Param("ew")`。然后调用：

```java
userMapper.selectByWrapper(Wrappers.<User>lambdaQuery()
        .lt(User::getAge, 22)
        .orderByAsc(User::getAge));
```

实测：

```
==>  Preparing: SELECT id, name, age, email FROM user WHERE (age < ?) ORDER BY age ASC
```

`${ew.customSqlSegment}` 把 wrapper 里的条件 + ORDER BY **整段拼进去**：

- 有 `orderBy` 时会带 `ORDER BY ...`（所以自定义 SQL 里不能自己再写 ORDER BY）。
- 没有条件时是空字符串，SQL 变成 `SELECT ... FROM user `（注意末尾空格）。
- **加不加 `WHERE` 由 MP 决定**——有 eq 这类条件才生成 WHERE。

对比一下：

| 写法 | 逻辑删除 | 多表支持 |
|------|----------|----------|
| BaseMapper 方法 | ✅ 自动 | ❌ 单表 |
| `@Select` 纯手写 | ❌ 不自动 | ✅ |
| `@Select` + `${ew.customSqlSegment}` | ❌ 不自动 | ✅ |

> 自定义 SQL 里想保留逻辑删除，就自己在 SQL 里写 `AND deleted = 0`。

### 8.4 用 XML 写（Mapper 复杂时）

注解适合短 SQL。SQL 超过 20 行、有动态 `<if>` 标签，就上 XML：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mp.mapper.UserMapper">

    <select id="selectByAgeGtXml" resultType="com.example.mp.entity.User">
        SELECT * FROM user WHERE age > #{age} AND deleted = 0
    </select>
</mapper>
```

配置里的 `mybatis-plus.mapper-locations` 指定 XML 位置（默认 `classpath*:/mapper/**/*.xml`），项目里放 `src/main/resources/mapper/` 就行。

> XML 里的 namespace 必须等于 Mapper 接口全类名，id 必须等于方法名，否则启动报 `Invalid bound statement (not found)`。

---

## 第 9 章 IService：Service 层自动生成

### 9.1 为什么要 IService

`BaseMapper` 是数据访问层。真实业务还要在 Mapper 外面包一层 Service（事务、多个 Mapper 组合、业务校验）。如果每个 Service 都写一遍 `list/getById/save`，又是重复劳动。

MP 的做法：Service 接口继承 `IService<T>`，实现类继承 `ServiceImpl<Mapper, T>`，**和 BaseMapper 一样的 19 个方法自动就有**。

### 9.2 ★新包名（3.5.18 变更，教程 1 对照表里提过）★

```java
import com.baomidou.mybatisplus.spring.service.IService;          // ← 新包名
import com.baomidou.mybatisplus.spring.service.impl.ServiceImpl; // ← 新包名
```

**不再是我 2024 年学到的 `com.baomidou.mybatisplus.extension.service.*`**。3.5.18 里这个包根本不存在，抄旧代码直接编译失败 `package com.baomidou.mybatisplus.extension.service does not exist`。

```java
// IUserService.java
public interface IUserService extends IService<User> {
}

// UserServiceImpl.java
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {
}
```

`ServiceImpl<UserMapper, User>` 两个泛型：Mapper 类型 + 实体类型。**不用自己注入 UserMapper**，父类里已经通过 `baseMapper` 字段注入了（需要时直接 `this.baseMapper` 或 `getBaseMapper()`）。

### 9.3 IService 方法大全（实测输出）

```java
userService.count();                                      // 总数
userService.getById(2L);                                  // 按主键查
userService.listByIds(List.of(1L, 2L));                   // 批量按主键查
userService.exists(Wrappers.<User>lambdaQuery().eq(User::getId, 1L));  // 是否存在
userService.getOne(Wrappers.<User>lambdaQuery().eq(User::getId, 3L));  // 查单条
userService.getMap(...);                                  // 单条转 Map
userService.getObj(...);                                  // 单条取一列
```

实测 SQL：

```
count: 4
==>  Preparing: SELECT COUNT( * ) AS total FROM user WHERE deleted=0
==>  Preparing: SELECT id,name,age,email,gender,info,deleted FROM user WHERE id=? AND deleted=0
getById: User{id=2, name='李四', age=20, gender=2, deleted=0}
==>  Preparing: SELECT ... FROM user WHERE id IN ( ? , ? ) AND deleted=0
listByIds: [User{id=1...}, User{id=2...}]
==>  Preparing: SELECT COUNT( * ) AS total FROM user WHERE deleted=0 AND (id = ?)
exists: true
==>  Preparing: SELECT ... FROM user WHERE deleted=0 AND (id = ?)
getOne: User{id=3, name='王五', age=22, gender=1, deleted=0}
==>  Preparing: SELECT name FROM user WHERE deleted=0 AND (id = ?)
getMap: {name=李四}
==>  Preparing: SELECT name FROM user WHERE deleted=0 AND (id = ?)
getObj: 李四
```

重点看 `getMap` / `getObj`：

```java
Map<String, Object> map = userService.getMap(
        Wrappers.<User>lambdaQuery().select(User::getName).eq(User::getId, 2L));
// {name=李四}

Object name = userService.getObj(
        Wrappers.<User>lambdaQuery().select(User::getName).eq(User::getId, 2L),
        Object::toString);
// 李四
```

`getObj` 的第二个参数是 `Function<Object, V>` 转换器（可选，一般直接 `Object::toString` 或 `String::valueOf`）。

### 9.4 getOne 的一条记录限制（坑）

`getOne(wrapper)` 如果查到 **多条** 记录，直接抛异常：

```
org.apache.ibatis.exceptions.TooManyResultsException: 
Expected one result (or null) to be returned by selectOne(), but found: 2
```

处理方式二选一：

```java
// 方式一：查到多条时取第一条（不抛异常）
User user = userService.getOne(wrapper, false);

// 方式二：先 count 判断
long count = userService.count(wrapper);
```

**业务里"按唯一键查单条"用 `getOne`，"按条件随便查一条"用 `getOne(wrapper, false)` 或 `list(wrapper).get(0)`。**

### 9.5 saveOrUpdate：有 id 就更新，没 id 就插入

```java
User user = new User();
user.setId(2L);           // 有 id
user.setName("李四改");
userService.saveOrUpdate(user);   // 执行 UPDATE

User newUser = new User();
newUser.setName("新用户");         // 没 id
userService.saveOrUpdate(newUser); // 执行 INSERT
```

判断依据：**主键是否为 null**。null → insert，非 null → updateById。

---

## 第 10 章 IService 开发业务接口

### 10.1 业务接口怎么定义

`IService<User>` 自带的方法只够 CRUD。真实业务接口要加自己的方法：

```java
public interface IUserService extends IService<User> {

    /** 1. 分页查询：按名字模糊 + 年龄区间 */
    Page<User> pageByNameAndAge(String name, Integer minAge, Integer maxAge,
                                long pageNum, long pageSize);

    /** 2. 批量启用：把一组 id 的用户标记为某个状态（自定义 SQL） */
    int enableByIds(List<Long> ids, Integer status);

    /** 3. 注册：校验邮箱唯一 + 插入 + 返回新用户 */
    User register(String name, String email);

    /** 4. 统计：每个性别多少人 */
    List<Map<String, Object>> countByGender();
}
```

### 10.2 实现（baseMapper 直接可用）

```java
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements IUserService {

    // 父类的 baseMapper 字段就是 UserMapper，不用再注入
    // 但如果要调用自定义 Mapper 方法，也可以构造器注入

    @Override
    public Page<User> pageByNameAndAge(String name, Integer minAge, Integer maxAge,
                                       long pageNum, long pageSize) {
        LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
        wrapper.like(StringUtils.hasText(name), User::getName, name)
               .ge(minAge != null, User::getAge, minAge)
               .le(maxAge != null, User::getAge, maxAge)
               .orderByDesc(User::getId);
        return page(new Page<>(pageNum, pageSize), wrapper);
    }

    @Override
    public int enableByIds(List<Long> ids, Integer status) {
        if (ids == null || ids.isEmpty()) return 0;
        return baseMapper.update(null, new LambdaUpdateWrapper<User>()
                .set(User::getGender, status)
                .in(User::getId, ids));
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public User register(String name, String email) {
        // 1. 唯一性校验
        long exists = count(new LambdaQueryWrapper<User>().eq(User::getEmail, email));
        if (exists > 0) {
            throw new RuntimeException("邮箱已注册: " + email);
        }
        // 2. 插入
        User user = new User();
        user.setName(name);
        user.setEmail(email);
        save(user);
        // 3. 返回带主键的对象（save 后 id 已回填）
        return user;
    }

    @Override
    public List<Map<String, Object>> countByGender() {
        return baseMapper.selectMaps(new QueryWrapper<User>()
                .select("gender, COUNT(*) AS cnt")
                .groupBy("gender"));
    }
}
```

### 10.3 三个业务写法要点

**要点 1：`baseMapper` 和 `getBaseMapper()`**

`ServiceImpl` 里的成员变量：

```java
protected M baseMapper;   // M 就是泛型里的 UserMapper
```

子类直接 `baseMapper.xxx()` 用。想更规范就 `getBaseMapper()`。

**要点 2：`save()` 后 id 自动回填**

```java
save(user);
System.out.println(user.getId());   // 已经有值了
```

这是 `insert` 的基操（教程 1 第 4 章）。注册接口返回新用户对象时直接返回，不需要再查一次。

**要点 3：`@Transactional` 从哪来**

```java
import org.springframework.transaction.annotation.Transactional;
```

Spring Boot 4 + MP 场景下，事务注解只有 `org.springframework.transaction.annotation.Transactional` 一个选择。`@Transactional(rollbackFor = Exception.class)` 保证受检异常也回滚。

---

## 第 11 章 IService 的 Lambda 方法

### 11.1 lambdaQuery / lambdaUpdate 链式入口

IService 提供了**直接从 Service 发起条件链**的入口，不用自己 new Wrapper：

```java
// 查询链：userService.lambdaQuery()
List<User> users = userService.lambdaQuery()
        .gt(User::getAge, 20)
        .orderByAsc(User::getAge)
        .list();                       // 终结方法

User one = userService.lambdaQuery()
        .eq(User::getId, 2L)
        .one();                        // 查单条

long count = userService.lambdaQuery().ge(User::getAge, 18).count();

boolean exists = userService.lambdaQuery().eq(User::getEmail, "x@x.com").exists();
```

```java
// 更新链：userService.lambdaUpdate()
boolean ok = userService.lambdaUpdate()
        .set(User::getEmail, "new@test.com")
        .eq(User::getId, 1L)
        .update();

// 删除链
boolean removed = userService.lambdaUpdate()   // 注意删除链也是 lambdaUpdate
        .eq(User::getId, 100L)
        .remove();
```

### 11.2 链式终结方法速查

| 链 | 终结方法 | 返回 |
|----|---------|------|
| `lambdaQuery()` | `.list()` | `List<T>` |
| | `.one()` | `T`（多条抛异常） |
| | `.oneOpt()` | `Optional<T>` |
| | `.count()` | `long` |
| | `.exists()` | `boolean` |
| | `.page(page)` | `IPage<T>` |
| | `.listObjs()` | `List<Object>` |
| `lambdaUpdate()` | `.update()` | `boolean` |
| | `.remove()` | `boolean`（逻辑删除） |
| | `.set(...)` 链式 | — |

### 11.3 和手动 new Wrapper 的区别

```java
// 写法 A：IService 链式
userService.lambdaQuery().gt(User::getAge, 20).list();

// 写法 B：手建 Wrapper
userService.list(Wrappers.<User>lambdaQuery().gt(User::getAge, 20));
```

A 更简洁（少一层括号），B 更灵活（能在最后一句精确控制是 list 还是 count）。两个都行，团队统一即可。

**注意：`lambdaQuery()` 的链式方法必须在最后调用终结方法**（`.list()` 之类），否则什么都不执行。

### 11.4 update 链的细节

```java
userService.lambdaUpdate()
        .set(User::getEmail, "a@test.com")     // SET
        .set(User::getAge, 30)                  // 可以多个 set
        .eq(User::getId, 1L)                    // WHERE
        .update();                              // 执行
```

`set` 对应 `UPDATE user SET email=?, age=?`，`eq` 对应 `WHERE`。

---

## 第 12 章 批量新增

### 12.1 saveBatch 三种写法

```java
List<User> batch = List.of(user1, user2, user3);

// 1. IService 批量（最常用）
userService.saveBatch(batch);

// 2. 指定批大小
userService.saveBatch(batch, 1000);

// 3. 拿 ID（saveBatch 后 id 自动回填）
userService.saveBatch(batch);
batch.forEach(u -> System.out.println(u.getId()));
```

### 12.2 实测

```java
List<User> batch = new ArrayList<>();
for (int i = 1; i <= 3; i++) {
    User u = new User();
    u.setName("批量" + i);
    u.setAge(10 + i);
    batch.add(u);
}
userService.saveBatch(batch);
System.out.println("批量后count: " + userService.count());
System.out.println("批量回填ID: " + batch.stream().map(User::getId).toList());
```

实测输出：

```
==>  Preparing: INSERT INTO user ( name, age ) VALUES ( ?, ? )
批量后count: 7
批量回填ID: [5, 6, 7]
```

日志里只有一条 INSERT 模板——因为 `saveBatch` 底层是 **JDBC 批处理**（同一个 PreparedStatement 循环 addBatch/executeBatch）。

### 12.3 批处理性能：为什么 1000 条只花几十毫秒

JDBC 批处理默认把 N 条 SQL 发给 MySQL，MySQL 会**逐条**执行。开启 `rewriteBatchedStatements=true` 后，驱动会把 N 条 INSERT **合并成一条** `INSERT ... VALUES (...), (...), (...)`，性能提升 5-10 倍。

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mp_study?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8&rewriteBatchedStatements=true
```

**批量导入数据时一定要加这个参数。**

### 12.4 批大小选多少

| 批大小 | 场景 |
|--------|------|
| 100 | 数据行宽（字段多、有 JSON/LOB） |
| 500-1000 | 普通单表（默认 1000，MP 默认值） |
| 2000+ | 窄表、纯数字列 |

太大反而慢：单次网络包过大、数据库临时内存压力高。**建议 500-1000 起步，压测后调整。**

### 12.5 updateBatchById / removeBatchByIds

```java
// 批量更新：逐条 UPDATE（按主键）
userService.updateBatchById(batch);

// 批量删除：一条 UPDATE ... WHERE id IN (...)
userService.removeBatchByIds(ids);
```

实测（`removeBatchByIds` 因为逻辑删除）：

```
==>  Preparing: UPDATE user SET deleted=1 WHERE id IN ( ? , ? , ? ) AND deleted=0
```

**注意区别**：`removeBatchByIds` 是逻辑删除，一条 SQL 搞定；`updateBatchById` 是 N 条 UPDATE（JDBC 批处理）。数据量大时 updateBatchById 也要 `rewriteBatchedStatements=true`。

---

## 本篇速查表

| 你要做的事 | 代码 |
|-----------|------|
| 条件查询 | `userMapper.selectList(Wrappers.<User>lambdaQuery().gt(User::getAge, 18))` |
| 指定列 | `.select(User::getName, User::getAge)` |
| 模糊查询 | `.like(User::getName, "张")` |
| 区间 | `.between(User::getAge, 18, 22)` |
| 集合 | `.in(User::getId, 1, 2, 3)` |
| 排序 | `.orderByDesc(User::getAge)` |
| 动态条件 | `.eq(condition, User::getId, id)` |
| 条件更新 | `userMapper.update(null, new LambdaUpdateWrapper<User>().set(...).eq(...))` |
| 条件删除 | `userMapper.delete(Wrappers.<User>lambdaQuery().lt(...))` |
| 自定义 SQL | `@Select("... #{param} ...")` + `@Param` |
| 自定义 SQL + Wrapper | `@Select("... ${ew.customSqlSegment}")` + `@Param(Constants.WRAPPER)` |
| Service 接口 | `extends IService<User>`（新包名 `spring.service`） |
| Service 实现 | `extends ServiceImpl<UserMapper, User>` |
| 链式查询 | `userService.lambdaQuery().gt(...).list()` |
| 链式更新 | `userService.lambdaUpdate().set(...).eq(...).update()` |
| 批量新增 | `userService.saveBatch(list)` |
| 批量删除 | `userService.removeBatchByIds(ids)` |

## 常见错误对照表

| 报错 | 原因 | 解决 |
|------|------|------|
| `package com.baomidou.mybatisplus.extension.service does not exist` | 抄了旧包名 | 改 `com.baomidou.mybatisplus.spring.service.IService` |
| `Invalid bound statement (not found)` | Mapper 方法没对应 SQL | 注解/XML 补上，或检查 namespace |
| `TooManyResultsException` | `getOne` 查到多条 | `getOne(wrapper, false)` 或先 count |
| `Unknown column 'xxx'` | QueryWrapper 字符串列名写错 | 换 Lambda 版 |
| `saveBatch` 后 ID 是 null | 没配 `IdType.AUTO` 或数据库没自增 | 检查 `@TableId` 和表结构 |
| 自定义 SQL 查出已删除数据 | 自定义 SQL 不走 `@TableLogic` | SQL 里自己加 `AND deleted = 0` |
| `@Param` 漏写导致 `Parameter 'xxx' not found` | 多参数没加注解 | 每个参数加 `@Param("名字")` |

> 下一篇：第 13-17 章，代码生成器、DB 静态工具、逻辑删除、枚举、JSON——把重复劳动全自动化掉。
