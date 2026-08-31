# Day 4：高级查询、视图、窗口函数与事务

---

## 一、窗口函数（Window Functions）

窗口函数在分组内做计算，但**不会合并行**，保留每一行的同时做聚合计算。

### 1.1 基本语法

```sql
函数名() OVER (
    PARTITION BY 列1, 列2    -- 分组（可选）
    ORDER BY 列3             -- 排序（可选）
)
```

### 1.2 排名函数

```sql
CREATE TABLE scores (name VARCHAR(20), class VARCHAR(10), score INT);
INSERT INTO scores VALUES
    ('张三', '一班', 95), ('李四', '一班', 88), ('王五', '一班', 88),
    ('赵六', '二班', 92), ('孙七', '二班', 85), ('周八', '二班', 78);

-- ROW_NUMBER()：连续排名，不并列
SELECT name, class, score,
    ROW_NUMBER() OVER (ORDER BY score DESC) AS 总排名,
    ROW_NUMBER() OVER (PARTITION BY class ORDER BY score DESC) AS 班内排名
FROM scores;

-- RANK()：跳跃排名，并列的占同一个名次，下一个跳跃
SELECT name, score,
    RANK() OVER (ORDER BY score DESC) AS 排名
FROM scores;
-- 结果：张三(95)→第1, 李四(88)→第2, 王五(88)→第2, 赵六(92)→第4（跳过第3）

-- DENSE_RANK()：稠密排名，并列不跳跃
SELECT name, score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS 排名
FROM scores;
-- 结果：张三(95)→第1, 李四(88)→第2, 王五(88)→第2, 赵六(92)→第3

-- NTILE(n)：将数据分成n组
SELECT name, score,
    NTILE(3) OVER (ORDER BY score DESC) AS 分组
FROM scores;
-- 把所有人按分数高低分成3组
```

### 1.3 聚合窗口函数

```sql
-- SUM 累积求和（按月累积销售额）
SELECT month, revenue,
    SUM(revenue) OVER (ORDER BY month) AS 累积销售额
FROM monthly_sales;

-- AVG 移动平均（取前后各1行的平均值）
SELECT date, price,
    AVG(price) OVER (ORDER BY date ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING) AS 移动平均
FROM stock_prices;

-- 示例：每个班内部排名 + 班内平均分
SELECT name, class, score,
    RANK() OVER (PARTITION BY class ORDER BY score DESC) AS 班内排名,
    AVG(score) OVER (PARTITION BY class) AS 班内平均分
FROM scores;
```

### 1.4 偏移函数

```sql
-- LAG(列, 偏移量, 默认值)：取当前行之前第N行的值
-- LEAD(列, 偏移量, 默认值)：取当前行之后第N行的值
SELECT name, score,
    LAG(name, 1)  OVER (ORDER BY score DESC) AS 前一名,
    LEAD(name, 1) OVER (ORDER BY score DESC) AS 后一名,
    score - LAG(score, 1) OVER (ORDER BY score DESC) AS 与前一名分差
FROM scores;

-- FIRST_VALUE / LAST_VALUE：窗口内首/末行的值
-- NTH_VALUE(列, n)：窗口内第n行的值
SELECT name, score,
    FIRST_VALUE(name) OVER (PARTITION BY class ORDER BY score DESC) AS 班内第一
FROM scores;
```

### 1.5 窗口函数常用场景

```sql
-- 去重：每组取第一条
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY class ORDER BY score DESC) AS rn
    FROM scores
) AS t
WHERE rn = 1;
-- 每个班取分数最高的那条

-- 计算占比
SELECT class, score,
    score * 100.0 / SUM(score) OVER (PARTITION BY class) AS 占比百分比
FROM scores;

-- 累计百分比
SELECT name, score,
    SUM(score) OVER (ORDER BY score DESC) AS 累计分,
    SUM(score) OVER (ORDER BY score DESC) * 100.0 / SUM(score) OVER () AS 累计占比
FROM scores;
```

---

## 二、视图（View）

视图是**保存的查询语句**，像一个虚拟表，可以简化复杂查询。

### 2.1 基本操作

```sql
-- 创建视图
CREATE VIEW high_salary_employees AS
SELECT e.name, e.salary, d.name AS department
FROM employees e
JOIN departments d ON e.dept_id = d.id
WHERE e.salary > 7000;

-- 查询视图（和使用表一样）
SELECT * FROM high_salary_employees;
SELECT * FROM high_salary_employees WHERE department = '技术部';

-- 修改视图
CREATE OR REPLACE VIEW high_salary_employees AS
SELECT e.name, e.salary, d.name AS department, e.hire_date
FROM employees e
JOIN departments d ON e.dept_id = d.id
WHERE e.salary > 8000;

-- 删除视图
DROP VIEW IF EXISTS high_salary_employees;
```

### 2.2 物化视图（Materialized View）

物化视图会**实际存储查询结果**，查询更快，但需要手动刷新。

```sql
-- 创建物化视图
CREATE MATERIALIZED VIEW sales_summary AS
SELECT product_id, SUM(quantity) AS total_qty, SUM(amount) AS total_amount
FROM orders
GROUP BY product_id;

-- 查询物化视图
SELECT * FROM sales_summary;

-- 刷新数据（全量刷新）
REFRESH MATERIALIZED VIEW sales_summary;

-- 并发刷新（需要唯一索引，不锁表）
CREATE UNIQUE INDEX idx_sales_summary_pid ON sales_summary(product_id);
REFRESH MATERIALIZED VIEW CONCURRENTLY sales_summary;

-- 删除物化视图
DROP MATERIALIZED VIEW sales_summary;
```

### 2.3 何时用视图 vs 物化视图

| 视图(View) | 物化视图(Materialized View) |
|---|---|
| 不存储数据，每次查询实时执行 | 存储数据，需要手动刷新 |
| 始终是最新数据 | 可能有延迟 |
| 适合简单查询封装 | 适合复杂聚合、报表 |
| 写操作开销小 | 占用额外存储空间 |

---

## 三、事务（Transaction）

事务是一组要么全部成功、要么全部回滚的操作。

### 3.1 基本操作

```sql
-- 开启事务
BEGIN;
-- 或 START TRANSACTION;

    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;

-- 提交（确认修改）
COMMIT;

-- 回滚（撤销修改）
ROLLBACK;
```

### 3.2 保存点（Savepoint）

```sql
BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE id = 1;

    SAVEPOINT sp1;                                    -- 设置保存点

    UPDATE accounts SET balance = balance + 500 WHERE id = 2;

    -- 发现搞错了，只回滚到保存点
    ROLLBACK TO SAVEPOINT sp1;

    -- 重新执行
    UPDATE accounts SET balance = balance + 500 WHERE id = 3;

COMMIT;
-- 最终结果：id=1减500, id=3加500, id=2不变
```

### 3.3 事务隔离级别

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
|----------|------|-----------|------|
| READ UNCOMMITTED | 会 | 会 | 会 |
| READ COMMITTED（PGSQL默认） | 不会 | 会 | 会 |
| REPEATABLE READ | 不会 | 不会 | PGSQL不会 |
| SERIALIZABLE | 不会 | 不会 | 不会 |

```sql
-- 查看当前隔离级别
SHOW transaction_isolation;

-- 设置隔离级别
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
    -- ...
COMMIT;
```

---

## 四、今日练习清单

- [ ] 创建一张销售表，用窗口函数实现：
  - 按产品分组排名
  - 月度累积销售额
  - LAG/LEAD 计算环比增长
- [ ] 用 ROW_NUMBER() 去重（每组取第一条）
- [ ] 创建视图简化一个复杂查询
- [ ] 创建物化视图做报表统计，练习刷新
- [ ] 用事务实现转账操作（A减钱 + B加钱）
- [ ] 练习 SAVEPOINT 的使用
- [ ] 测试不同隔离级别的行为差异
