---
tags: [MySQL, 数据库, SQL, 多表查询]
---

# MySQL 多表关系与连接查询教程

> 基础篇第 37–42 集。示例在 Windows 本机的 MySQL Community Server 8.0.46 上运行。

> **配套** 先看 [[MySQL_约束教程|MySQL 约束教程]] 的外键一节。

---

## 0. 一句话认识

**`JOIN` 把相关行的列放到一起，`UNION` 把列相容的查询结果上下叠在一起。** 写查询前，先确定结果里一行代表什么，以及哪些行必须保留。

---

## 1. 为什么需要它

查员工档案时，经常需要在一行里显示员工姓名、部门和上级。每张表只记录自己负责的数据，查询时通过编号关联。先确定是否要保留未分配部门的员工、没有员工的部门，再选连接方向。

---

## 2. 核心用法

### 2.1 多表关系（第 37 集）

| 关系  | 示例                     | 表结构怎么写                                                              |
| --- | ---------------------- | ------------------------------------------------------------------- |
| 一对多 | 一个部门有多名员工，一名员工最多属于一个部门 | 在多的一侧存外键，如 `emp.dept_id` 引用 `dept.id`                               |
| 多对多 | 一名员工可参与多个项目，一个项目可有多名员工 | 建中间表 `emp_project(emp_id, project_id)`，两列各自做外键，并用联合主键避免同一员工重复加入同一项目 |
| 一对一 | 一名员工最多有一条扩展资料          | 扩展表的 `emp_id` 既是主键也是外键，或给外键加 `UNIQUE`                               |

外键负责阻止无效引用，`JOIN ... ON` 写的是这一次查询要按什么条件配对。连部门时用 `e.dept_id = d.id`。增加工资等级之类的维表时，也可以用区间作为连接条件。外键的建表和删除规则见 [[MySQL_约束教程|MySQL 约束教程]]。

### 2.2 示例表和笛卡尔积（第 38 集）

后续子查询和练习共用下面的独立示例库。`emp` 和 `dept` 沿用前文的列名习惯，示例表额外包含工资、岗位和直属上级。建表段用于首次创建练习库。后续章节或新连接先执行 `USE mysql_join_demo;`。

```sql
CREATE DATABASE mysql_join_demo CHARACTER SET utf8mb4;
USE mysql_join_demo;

CREATE TABLE dept (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE
) ENGINE = InnoDB;

CREATE TABLE emp (
    id INT PRIMARY KEY,
    name VARCHAR(20) NOT NULL,
    job VARCHAR(20) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL,
    dept_id INT,
    manager_id INT,
    FOREIGN KEY (dept_id) REFERENCES dept(id),
    FOREIGN KEY (manager_id) REFERENCES emp(id)
) ENGINE = InnoDB;

INSERT INTO dept (id, name) VALUES
    (10, '研发部'), (20, '运营部'), (30, '财务部');

INSERT INTO emp (id, name, job, salary, dept_id, manager_id) VALUES
    (1, '张伟', '主管', 15000.00, 10, NULL),
    (4, '赵敏', '主管', 13000.00, 20, NULL),
    (6, '陈晨', '实习生', 6000.00, NULL, NULL);

INSERT INTO emp (id, name, job, salary, dept_id, manager_id) VALUES
    (2, '李娜', '开发', 12000.00, 10, 1),
    (3, '王磊', '开发', 9000.00, 10, 1),
    (5, '刘洋', '运营', 8000.00, 20, 4);
```

`CROSS JOIN` 会列出每种员工与部门的组合。这里有 6 名员工和 3 个部门，所以结果有 18 行。漏掉连接条件也可能得到这种笛卡尔积。

```sql
SELECT e.name AS 员工, d.name AS 部门
FROM emp AS e CROSS JOIN dept AS d;
```

### 2.3 内连接与外连接（第 39–40 集）

#### 内连接

```sql
SELECT e.name AS 员工, d.name AS 部门
FROM emp AS e
INNER JOIN dept AS d ON e.dept_id = d.id
ORDER BY e.id;
```

**本机实测**

| 员工 | 部门 |
| --- | --- |
| 张伟 | 研发部 |
| 李娜 | 研发部 |
| 王磊 | 研发部 |
| 赵敏 | 运营部 |
| 刘洋 | 运营部 |

这 5 名员工均已分配部门。陈晨的 `dept_id` 是 `NULL`，财务部没有员工，两者都不会出现在结果中。旧写法 `FROM emp e, dept d WHERE e.dept_id = d.id` 在这里等价，显式写 `JOIN ... ON` 更容易看出关联条件。

#### 外连接

```sql
-- 保留全部员工，陈晨的部门列为 NULL
SELECT e.name AS 员工, d.name AS 部门
FROM emp AS e
LEFT JOIN dept AS d ON e.dept_id = d.id
ORDER BY e.id;

-- 保留全部部门，财务部的员工列为 NULL
SELECT d.name AS 部门, e.name AS 员工
FROM dept AS d
LEFT JOIN emp AS e ON e.dept_id = d.id
ORDER BY d.id, e.id;
```

第二条也可以写成 `FROM emp AS e RIGHT JOIN dept AS d ON e.dept_id = d.id`。看见 `LEFT JOIN` 就找 `FROM` 后的保留表，看见 `RIGHT JOIN` 就找 `RIGHT JOIN` 后的保留表。一个部门匹配三名员工时会得到三行，保留部门不等于每个部门只出现一次。

报表需要保留所有部门，只列出工资至少 10000 的匹配员工时，把工资条件写在 `ON` 里。

```sql
SELECT d.name AS 部门, e.name AS 员工
FROM dept AS d
LEFT JOIN emp AS e
    ON e.dept_id = d.id AND e.salary >= 10000
ORDER BY d.id, e.id;
```

**本机实测**

| 部门 | 员工 |
| --- | --- |
| 研发部 | 张伟 |
| 研发部 | 李娜 |
| 运营部 | 赵敏 |
| 财务部 | NULL |

把 `e.salary >= 10000` 移到 `WHERE` 后，实测只剩前三行，财务部的补空行被过滤。

### 2.4 自连接（第 41 集）

员工和上级都存在 `emp` 表里。给同一张表起两个别名，再按员工的 `manager_id` 找上级的 `id`。

```sql
SELECT e.name AS 员工, m.name AS 直属上级
FROM emp AS e
LEFT JOIN emp AS m ON e.manager_id = m.id
ORDER BY e.id;
```

**本机实测**

| 员工 | 直属上级 |
| --- | --- |
| 张伟 | NULL |
| 李娜 | 张伟 |
| 王磊 | 张伟 |
| 赵敏 | NULL |
| 刘洋 | 赵敏 |
| 陈晨 | NULL |

只想查有直属上级的员工时，换成 `INNER JOIN`。

### 2.5 联合查询（第 42 集）

下面两组分别查研发部员工和工资至少 12000 的员工。有些人同时满足两组条件。

```sql
SELECT id, name FROM emp WHERE dept_id = 10
UNION ALL
SELECT id, name FROM emp WHERE salary >= 12000
ORDER BY id;
```

`UNION ALL` 返回 6 行，张伟和李娜各出现两次。改成 `UNION` 返回 4 行，因为它按选出的整行去重。两边的列数要一致，对应位置的类型要相容，结果列名来自第一个 `SELECT`。末尾的 `ORDER BY` 排的是合并后的结果。

---

## 3. 常见坑汇总

- 漏写连接条件可能让每个左侧行匹配右侧的每一行。本例的 `CROSS JOIN` 实测是 18 行。
- 一对多关系会增加结果行数。报表要求每个部门只显示一行时，连接后还要分组。
- `UNION` 比较投影后的整行，选出的列越少，业务实体被合并的可能性越高。

---

## 4. 什么时候用 / 不用

| 需求 | 选用 |
| --- | --- |
| 两侧都要有匹配行 | `INNER JOIN` |
| 所有员工都要保留 | 从员工表出发做 `LEFT JOIN` |
| 查员工与直属上级 | 在员工表的两个别名之间连接 |
| 合并两组相容的结果 | `UNION ALL`，需要整行去重时用 `UNION` |

---

## 5. 自测

- [ ] 为什么 `dept LEFT JOIN emp` 有 6 行，部门表却只有 3 行？
- [ ] 写出只显示未分配部门员工的查询，并说明条件要放在哪里。
- [ ] 自连接时漏掉 `e.manager_id = m.id`，结果的行数会变成多少？

下一篇 [MySQL 子查询教程](MySQL_子查询教程.md) 继续使用这组数据。
