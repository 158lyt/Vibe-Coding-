# Day 3：多表查询（JOIN）与子查询

---

## 一、JOIN 连接查询

### 1.1 JOIN 类型总览

```
INNER JOIN     返回两个表中匹配的行
LEFT JOIN      返回左表所有行 + 右表匹配的行（无匹配时右表为NULL）
RIGHT JOIN     返回右表所有行 + 左表匹配的行（无匹配时左表为NULL）
FULL JOIN      返回两表所有行（PGSQL支持，MySQL不支持）
CROSS JOIN     笛卡尔积（两表所有组合）
NATURAL JOIN   自动按同名列连接（不推荐）
```

**图解：**
```
表A：{1,2,3}   表B：{2,3,4}

INNER JOIN: {2,3}               → 两表交集
LEFT JOIN:  {1,2,3} + {NULL, B2, B3}   → A全部 + B匹配
RIGHT JOIN: {A2,A3,NULL} + {2,3,4}     → B全部 + A匹配
FULL JOIN:  {1,2,3,NULL} + {NULL,B2,B3,B4} → 两表全部
```

### 1.2 准备测试数据

```sql
-- 部门表
CREATE TABLE departments (
    id   SERIAL PRIMARY KEY,
    name VARCHAR(50)
);
INSERT INTO departments (name) VALUES ('技术部'), ('市场部'), ('人事部'), ('财务部');

-- 员工表
CREATE TABLE employees (
    id       SERIAL PRIMARY KEY,
    name     VARCHAR(50),
    dept_id  INT,                            -- 可能为NULL（没有部门）
    salary   DECIMAL(10,2)
);
INSERT INTO employees (name, dept_id, salary) VALUES
    ('张三', 1, 8000),
    ('李四', 1, 9000),
    ('王五', 2, 7000),
    ('赵六', 2, 7500),
    ('孙七', NULL, 6000),                    -- 没有部门
    ('周八', 3, 8500);
```

### 1.3 INNER JOIN（内连接）

```sql
-- 只返回两表都匹配的行
SELECT e.name AS 员工, d.name AS 部门, e.salary
FROM employees e
INNER JOIN departments d ON e.dept_id = d.id;

-- 结果：只显示有部门的员工（张三、李四、王五、赵六、周八）— 孙七没有部门，不出现
```

### 1.4 LEFT JOIN（左连接）

```sql
-- 左表所有行 + 右表匹配行
SELECT e.name AS 员工, d.name AS 部门, e.salary
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id;

-- 结果：所有员工都显示，孙七的"部门"为NULL
--       财务部(4)没有员工，不出现
```

**查没有部门的员工：**
```sql
SELECT e.name, e.salary
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id
WHERE d.id IS NULL;                        -- 找右表NULL的行
```

### 1.5 RIGHT JOIN（右连接）

```sql
-- 右表所有行 + 左表匹配行
SELECT e.name AS 员工, d.name AS 部门
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.id;

-- 结果：所有部门都显示，财务部(4)的"员工"为NULL
```

### 1.6 FULL OUTER JOIN（全外连接，PGSQL特有）

```sql
-- 两表所有行都保留，没有匹配的地方填NULL
SELECT e.name AS 员工, d.name AS 部门
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.id;

-- 结果：6个员工 + 4个部门，孙七的部门为NULL，财务部的员工为NULL
```

### 1.7 CROSS JOIN（交叉连接 = 笛卡尔积）

```sql
-- 两表所有行两两组合（慎用，结果 = A行数 × B行数）
SELECT e.name, d.name
FROM employees e
CROSS JOIN departments d;
-- 6×4 = 24 行
```

### 1.8 多表连接

```sql
-- 三表连接
SELECT o.id, c.name AS 客户, p.name AS 产品, o.quantity
FROM orders o
JOIN customers c ON o.customer_id = c.id
JOIN products p ON o.product_id = p.id;

-- 混合连接
SELECT e.name, d.name AS 部门, p.name AS 项目
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id
LEFT JOIN project_members pm ON e.id = pm.employee_id
LEFT JOIN projects p ON pm.project_id = p.id;
```

---

## 二、子查询（Subquery）

子查询是一个嵌套在另一个查询中的查询。

### 2.1 标量子查询（返回单个值）

```sql
-- 查询薪资高于平均薪资的员工
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- 配合其他运算符
SELECT name, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
```

### 2.2 IN / NOT IN 子查询

```sql
-- 查询属于"技术部"或"市场部"的员工
SELECT name, salary
FROM employees
WHERE dept_id IN (
    SELECT id FROM departments WHERE name IN ('技术部', '市场部')
);

-- 查询没有部门的员工
SELECT name FROM employees
WHERE dept_id NOT IN (
    SELECT id FROM departments
);
```

### 2.3 EXISTS / NOT EXISTS

```sql
-- EXISTS：子查询有结果则为TRUE
-- 查询至少有一个员工的部门
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1 FROM employees e WHERE e.dept_id = d.id
);

-- NOT EXISTS：子查询无结果则为TRUE（常用于"不存在"的查询）
-- 查询没有员工的部门
SELECT d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1 FROM employees e WHERE e.dept_id = d.id
);
```

**EXISTS vs IN 区别：**
- `EXISTS` 只关心子查询有没有结果，子查询可以引用外部表（**关联子查询**），效率通常更高
- `IN` 需要先执行子查询得到结果集，再逐一比较

### 2.4 行构造函数子查询

```sql
-- 查询和"张三"同部门且薪资相同的人
SELECT name, dept_id, salary
FROM employees
WHERE (dept_id, salary) = (
    SELECT dept_id, salary FROM employees WHERE name = '张三'
);
```

### 2.5 FROM 子句中的子查询（派生表）

```sql
-- 子查询作为临时表
SELECT 部门, 平均薪资
FROM (
    SELECT d.name AS 部门, AVG(e.salary) AS 平均薪资
    FROM departments d
    JOIN employees e ON d.id = e.dept_id
    GROUP BY d.name
) AS dept_stats
WHERE 平均薪资 > 7000;
```

### 2.6 ALL / ANY 子查询

```sql
-- ALL：满足所有子查询结果
-- 薪资高于所有市场部员工的人
SELECT name, salary FROM employees
WHERE salary > ALL (
    SELECT salary FROM employees WHERE dept_id = 2
);

-- ANY：满足任意一个子查询结果
-- 至少高于一个市场部员工的人
SELECT name, salary FROM employees
WHERE salary > ANY (
    SELECT salary FROM employees WHERE dept_id = 2
);

-- 等价于：
-- > ALL  ≈ > MAX
-- > ANY  ≈ > MIN
-- = ANY  ≈ IN
```

### 2.7 WITH (CTE) — 公用表表达式

CTE 让复杂查询更清晰，可以重复引用。**PGSQL 的 CTE 还支持数据修改（INSERT/UPDATE/DELETE）**。

```sql
-- 基本 CTE
WITH high_salary AS (
    SELECT name, salary, dept_id
    FROM employees
    WHERE salary > 7000
)
SELECT * FROM high_salary ORDER BY salary DESC;

-- 多个 CTE
WITH
    dept_avg AS (
        SELECT dept_id, AVG(salary) AS avg_salary
        FROM employees
        GROUP BY dept_id
    ),
    high_dept AS (
        SELECT dept_id, avg_salary
        FROM dept_avg
        WHERE avg_salary > 7500
    )
SELECT d.name AS 部门, hd.avg_salary AS 平均薪资
FROM high_dept hd
JOIN departments d ON d.id = hd.dept_id;

-- CTE 搭配数据修改（PGSQL特色：RETURNING + CTE）
WITH deleted AS (
    DELETE FROM employees
    WHERE salary < 6500
    RETURNING *
)
INSERT INTO former_employees SELECT * FROM deleted;
-- 先删除低薪员工，把被删的数据插入到离职员工表
```

---

## 三、UNION / INTERSECT / EXCEPT — 集合操作

```sql
-- UNION 并集（去重）
SELECT name FROM employees WHERE salary > 8000
UNION
SELECT name FROM employees WHERE dept_id = 1;

-- UNION ALL 并集（不去重，更快）
SELECT name FROM employees WHERE salary > 8000
UNION ALL
SELECT name FROM employees WHERE dept_id = 1;

-- INTERSECT 交集
SELECT name FROM employees WHERE salary > 8000
INTERSECT
SELECT name FROM employees WHERE dept_id = 1;
-- 结果：薪资>8000 且 部门1的人

-- EXCEPT 差集（A有B没有）
SELECT name FROM employees WHERE salary > 8000
EXCEPT
SELECT name FROM employees WHERE dept_id = 1;
-- 结果：薪资>8000 但 不在部门1的人
```

---

## 四、今日练习清单

- [ ] 建 departments 和 employees 表，填充测试数据
- [ ] 用 INNER JOIN 查出有部门的员工
- [ ] 用 LEFT JOIN 查出所有员工（包括没部门的）
- [ ] 用 LEFT JOIN + IS NULL 找出没被分配的部门
- [ ] 用 FULL OUTER JOIN 显示全部数据
- [ ] 用子查询找出薪资高于平均值的员工
- [ ] 用 EXISTS 找出有员工的部门
- [ ] 用 CTE 分步写一个复杂查询
- [ ] 练习 UNION / INTERSECT / EXCEPT
- [ ] 用 CTE + RETURNING 实现 "删除并记录" 操作
