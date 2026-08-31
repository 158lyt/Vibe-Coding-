# PGSQL vs MySQL 对比学习笔记（MySQL → PGSQL 迁移手册）

> 你已经学完 MySQL，现在只要记住"差异点"，PGSQL 就能立刻上手。
> 本笔记按"MySQL 写法 → PGSQL 写法"一一对照，共 10 个章节。

---

## 一、五大核心认知差异（必须先建立）

### 1.1 引号体系 — 最容易搞混

| 场景 | MySQL | PGSQL |
|------|-------|-------|
| 包裹字符串值 | `'张三'` | `'张三'`（相同） |
| 包裹表名/列名（标识符） | `` `user` `` 反引号 | `"user"` 双引号 |
| 转义单引号 | `'it''s'` 或 `'it\'s'` | `'it''s'`（用两个单引号，不支持反斜杠转义） |

```sql
-- MySQL
SELECT `name` FROM `user` WHERE `name` = '张三';

-- PGSQL（列名表名不用引号，除非含大写/特殊字符）
SELECT name FROM "user" WHERE name = '张三';
-- 注意：PGSQL中未加双引号的标识符会自动转成小写！所以 User 和 user 是同一个表
```

**经典坑：** 在 MySQL 中 `` `desc` ``、`` `order` `` 等关键字需要用反引号；在 PGSQL 中同样需要用双引号 `"desc"`。

### 1.2 大小写敏感性

| 行为 | MySQL | PGSQL |
|------|-------|-------|
| 字符串比较（=`='） | 默认**不区分**大小写（utf8mb4_general_ci） | **区分**大小写 |
| 模糊匹配 LIKE | 默认不区分 | `LIKE` 区分；`ILIKE` 不区分 |
| 正则 | `REGEXP` 不区分（`REGEXP BINARY`区分） | `~` 区分；`~*` 不区分 |
| 表名大小写 | Windows不区分/Linux区分 | 默认全部折叠为小写 |

```sql
-- MySQL：WHERE name = 'zhangsan' 能匹配 'ZhangSan'
-- PGSQL：WHERE name = 'zhangsan' 匹配不到 'ZhangSan'！

-- PGSQL 解法一：忽略大小写比较
WHERE name ILIKE 'zhangsan';          -- ILIKE 不区分大小写
WHERE LOWER(name) = 'zhangsan';       -- 两边都转小写再比

-- PGSQL 解法二（推荐）：字段类型用 CITEXT（大小写不敏感的字符串）
CREATE EXTENSION IF NOT EXISTS citext;
CREATE TABLE users (username CITEXT UNIQUE);
```

### 1.3 NULL 的排序行为 — 面试高频坑

| 排序 | MySQL | PGSQL |
|------|-------|-------|
| `ORDER BY col ASC` | NULL **排最前**（NULL被视为最小值） | NULL 默认**排最后**（NULLS LAST） |
| `ORDER BY col DESC` | NULL **排最后** | NULL 默认**排最前**（NULLS FIRST） |

```sql
-- MySQL：ORDER BY score ASC  → NULL, 10, 20, 30
-- PGSQL：ORDER BY score ASC  → 10, 20, 30, NULL（默认NULLS LAST）
-- 如果想和MySQL一致，PGSQL要显式写：
SELECT * FROM students ORDER BY score ASC NULLS FIRST;
```

### 1.4 自增主键

```sql
-- MySQL
CREATE TABLE t (
    id INT PRIMARY KEY AUTO_INCREMENT
);

-- PGSQL（三种写法）
-- 写法一：SERIAL（最常用，底层自动创建序列）
CREATE TABLE t (
    id SERIAL PRIMARY KEY
);
-- 写法二：显式序列（更灵活）
CREATE SEQUENCE t_id_seq;
CREATE TABLE t (
    id INT PRIMARY KEY DEFAULT nextval('t_id_seq')
);
-- 写法三：IDENTITY（SQL标准，PG10+）
CREATE TABLE t (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
);
```

**获取最后插入的ID：**
```sql
-- MySQL：SELECT LAST_INSERT_ID();
-- PGSQL：直接 RETURNING id
INSERT INTO t (name) VALUES ('张三') RETURNING id;
```

### 1.5 存储引擎与编码

| 概念 | MySQL | PGSQL |
|------|-------|-------|
| 存储引擎 | InnoDB / MyISAM 等（建表时指定） | 无此概念（统一存储引擎） |
| 建表指定引擎/编码 | `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4` | 不需要，编码在**数据库级别**指定 |
| 单表结构 | `CREATE TABLE` 后面跟 ENGINE... | `CREATE TABLE` 没有后缀 |

```sql
-- MySQL
CREATE TABLE t (
    id INT PRIMARY KEY
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- PGSQL：不需要 ENGINE 和 CHARSET
CREATE TABLE t (
    id SERIAL PRIMARY KEY
);
```

---

## 二、建表语法对照

```sql
-- ============ MySQL ============
CREATE TABLE students (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(50)  NOT NULL,
    age         INT,
    gender      ENUM('M','F'),              -- MySQL有ENUM
    email       VARCHAR(100) UNIQUE,
    score       DECIMAL(4,1) DEFAULT 0,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ============ PGSQL ============
CREATE TABLE students (
    id          SERIAL PRIMARY KEY,
    name        VARCHAR(50)  NOT NULL,
    age         INT,
    gender      VARCHAR(1) CHECK (gender IN ('M','F')),  -- 用CHECK模拟ENUM
    email       VARCHAR(100) UNIQUE,
    score       DECIMAL(4,1) DEFAULT 0,
    created_at  TIMESTAMP DEFAULT NOW()
);
```

### 数据类型对照表

| MySQL | PGSQL | 说明 |
|-------|-------|------|
| `AUTO_INCREMENT` | `SERIAL` / `GENERATED AS IDENTITY` | 自增 |
| `TINYINT` | `SMALLINT` | 小整数 |
| `INT` | `INT` / `INTEGER` | 整数（一致） |
| `BIGINT` | `BIGINT` | 一致 |
| `DECIMAL(n,m)` | `DECIMAL(n,m)` / `NUMERIC(n,m)` | 一致 |
| `FLOAT` / `DOUBLE` | `REAL` / `DOUBLE PRECISION` | 浮点 |
| `VARCHAR(n)` | `VARCHAR(n)` | 一致 |
| `CHAR(n)` | `CHAR(n)` | 一致 |
| `TEXT` | `TEXT` | 一致 |
| `ENUM(...)` | **无** → 用 `CHECK (col IN (...))` | PGSQL没有ENUM |
| `SET(...)` | **无** → 用数组 `TEXT[]` | PGSQL没有SET |
| `BOOLEAN` / `BOOL` | `BOOLEAN` | 一致 |
| `DATE` | `DATE` | 一致 |
| `TIME` | `TIME` | 一致 |
| `DATETIME` | `TIMESTAMP` | PGSQL没有DATETIME |
| `TIMESTAMP` | `TIMESTAMPTZ`（带时区） | PGSQL推荐用带时区版 |
| `BLOB` | `BYTEA` | 二进制 |
| `JSON` | `JSON` / `JSONB`（推荐） | JSONB支持索引 |
| `UUID`（8.0+） | `UUID` | 一致 |

---

## 三、增删改（DML）对照

### 3.1 INSERT — UPSERT 三胞胎对照

| 功能 | MySQL | PGSQL |
|------|-------|-------|
| 冲突时忽略 | `INSERT IGNORE INTO ...` | `INSERT ... ON CONFLICT (id) DO NOTHING` |
| 冲突时更新 | `INSERT ... ON DUPLICATE KEY UPDATE` | `INSERT ... ON CONFLICT (id) DO UPDATE SET ...` |
| 冲突时先删后插 | `REPLACE INTO ...` | 无直接等价（用 ON CONFLICT DO UPDATE） |
| 插入后返回数据 | 不支持 | `RETURNING id` |

```sql
-- MySQL：冲突时忽略
INSERT IGNORE INTO students (id, name) VALUES (1, '张三');

-- PGSQL：冲突时忽略
INSERT INTO students (id, name) VALUES (1, '张三')
ON CONFLICT (id) DO NOTHING;

-- ================================
-- MySQL：冲突时更新
INSERT INTO students (id, name, score) VALUES (1, '张三', 90)
ON DUPLICATE KEY UPDATE score = VALUES(score);

-- PGSQL：冲突时更新（注意！VALUES(score) 的写法不同）
INSERT INTO students (id, name, score) VALUES (1, '张三', 90)
ON CONFLICT (id) DO UPDATE SET score = EXCLUDED.score;

-- MySQL 的 VALUES(列名) → PGSQL 用 EXCLUDED.列名
-- EXCLUDED 代表"VALUES里准备插入的那行数据"

-- ================================
-- MySQL：REPLACE INTO（先删除冲突行，再插入新行）
REPLACE INTO students (id, name, score) VALUES (1, '李四', 88);

-- PGSQL：没有 REPLACE INTO！用 ON CONFLICT DO UPDATE 替代
INSERT INTO students (id, name, score) VALUES (1, '李四', 88)
ON CONFLICT (id) DO UPDATE SET name = EXCLUDED.name, score = EXCLUDED.score;
-- 注意 REPLACE 的坑：它执行的是 DELETE+INSERT，自增ID会变，外键引用会出问题
-- PGSQL 的 ON CONFLICT DO UPDATE 是真正的UPDATE，更安全

-- ================================
-- 批量插入（两边语法相同）
INSERT INTO students (name, age) VALUES
    ('张三', 20), ('李四', 22), ('王五', 21);
```

### 3.2 多行插入的行数限制

| MySQL | PGSQL |
|-------|-------|
| 单条INSERT多行**不能超 65535 字节** | 无此限制（受 max_allowed_packet 影响） |

### 3.3 UPDATE / DELETE

```sql
-- 基本语法两边一样
UPDATE students SET age = 23 WHERE name = '张三';
DELETE FROM students WHERE name = '张三';

-- ================================
-- MySQL 8.0：UPDATE 支持 JOIN（多表更新）
UPDATE students s JOIN classes c ON s.class_id = c.id
SET s.score = s.score * 1.1 WHERE c.name = '高三班';

-- PGSQL：没有 UPDATE...JOIN！用子查询或 FROM 子句
UPDATE students s
SET score = s.score * 1.1
FROM classes c
WHERE s.class_id = c.id AND c.name = '高三班';
-- PGSQL 的 UPDATE...FROM 就是它的多表更新方式

-- ================================
-- 更新后返回数据
-- MySQL：不支持，需要再SELECT一次
UPDATE students SET score = 100 WHERE id = 1;
SELECT * FROM students WHERE id = 1;

-- PGSQL：一步搞定
UPDATE students SET score = 100 WHERE id = 1 RETURNING *;
-- DELETE 同样支持 RETURNING：
DELETE FROM students WHERE score < 60 RETURNING id, name;
```

### 3.4 清空表

```sql
-- 两者语法相同，但可回滚性不同！
TRUNCATE TABLE students;

-- MySQL：TRUNCATE 不可回滚
-- PGSQL：TRUNCATE 在事务中同样不可回滚
-- 两者 DELETE FROM 都可以回滚（在事务里）
```

---

## 四、查询（DQL）对照

### 4.1 字符串函数对照表（高频）

| 功能 | MySQL | PGSQL |
|------|-------|-------|
| 字符串拼接 | `CONCAT(a, b)` | `a \|\| b` 或 `CONCAT(a, b)` |
| 忽略NULL拼接 | `CONCAT_WS('-', a, b)` | `CONCAT_WS` 没有！用 `CONCAT_WS` 也不行 → 用 `array_to_string` |
| 取子串 | `SUBSTRING(s, 1, 5)` | `SUBSTRING(s FROM 1 FOR 5)` 或 `SUBSTRING(s, 1, 5)` |
| 从左取 | `LEFT(s, 5)` | `LEFT(s, 5)`（相同） |
| 从右取 | `RIGHT(s, 5)` | `RIGHT(s, 5)`（相同） |
| 字符串长度 | `CHAR_LENGTH(s)` | `CHAR_LENGTH(s)` 或 `LENGTH(s)`（相同） |
| 字节长度 | `LENGTH(s)` | `OCTET_LENGTH(s)` |
| 转大写/小写 | `UPPER(s)` / `LOWER(s)` | 相同 |
| 首字母大写 | `CONCAT(UPPER(LEFT(s,1)), SUBSTRING(s,2))` | `INITCAP(s)` |
| 去空格 | `TRIM(s)` / `LTRIM(s)` / `RTRIM(s)` | 相同 |
| 替换 | `REPLACE(s, 'a', 'b')` | 相同 |
| 查找位置 | `INSTR(s, 'a')` / `LOCATE('a', s)` | `POSITION('a' IN s)` / `STRPOS(s, 'a')` |
| 重复字符串 | `REPEAT(s, n)` | `REPEAT(s, n)`（相同） |
| 填充 | `LPAD(s, n, 'x')` / `RPAD(...)` | 相同 |
| 按分隔符拆分 | `SUBSTRING_INDEX(s, ',', 2)` | `SPLIT_PART(s, ',', 2)` |
| 聚合拼接 | `GROUP_CONCAT(name SEPARATOR ',')` | `STRING_AGG(name, ',')` |
| 判断空 | `IFNULL(a, b)` | `COALESCE(a, b)` |
| 判断空(条件) | `IF(expr, a, b)` | 无！用 `CASE WHEN` |
| 正则匹配 | `s REGEXP '^张'` | `s ~ '^张'` |
| 正则不区分大小写 | `s REGEXP '^zhang'` | `s ~* '^zhang'` |

```sql
-- 重点示例对照

-- 拼接
SELECT CONCAT(first_name, last_name) FROM users;   -- MySQL
SELECT first_name || last_name FROM users;          -- PGSQL（更简洁）
-- PGSQL的 || 遇NULL结果为NULL，CONCAT()会跳过NULL，注意差异

-- 取字符串中间
SELECT SUBSTRING('Hello World', 7, 5);              -- MySQL: World
SELECT SUBSTRING('Hello World' FROM 7 FOR 5);       -- PGSQL: World

-- 聚合拼接（最常用的对照！）
SELECT GROUP_CONCAT(name SEPARATOR ',') FROM students;     -- MySQL
SELECT STRING_AGG(name, ',') FROM students;                -- PGSQL
-- PGSQL的STRING_AGG还支持去重和排序：
SELECT STRING_AGG(DISTINCT name, ',' ORDER BY name) FROM students;

-- IFNULL vs COALESCE
SELECT IFNULL(phone, '无电话') FROM users;          -- MySQL
SELECT COALESCE(phone, '无电话') FROM users;         -- PGSQL
-- PGSQL的COALESCE可以接多个参数，返回第一个非NULL值：
SELECT COALESCE(phone, email, '无联系方式') FROM users;  -- MySQL做不到这么简洁

-- IF vs CASE（PGSQL没有IF()函数）
SELECT IF(score >= 60, '及格', '不及格') FROM students;  -- MySQL
SELECT CASE WHEN score >= 60 THEN '及格' ELSE '不及格' END FROM students;  -- PGSQL
```

### 4.2 日期函数对照表（高频）

| 功能 | MySQL | PGSQL |
|------|-------|-------|
| 当前日期时间 | `NOW()` | `NOW()`（相同） |
| 当前日期 | `CURDATE()` | `CURRENT_DATE` |
| 当前时间 | `CURTIME()` | `CURRENT_TIME` |
| 日期加减 | `DATE_ADD(d, INTERVAL 1 DAY)` | `d + INTERVAL '1 day'` |
| 日期减日期 | `DATEDIFF(d1, d2)` | `(d1 - d2)` 或 `d1::date - d2::date` |
| 取年/月/日 | `YEAR(d)` / `MONTH(d)` / `DAY(d)` | `EXTRACT(YEAR FROM d)` / `EXTRACT(MONTH FROM d)` / `EXTRACT(DAY FROM d)` |
| 取小时/分钟/秒 | `HOUR(t)` / `MINUTE(t)` / `SECOND(t)` | `EXTRACT(HOUR FROM t)` 等 |
| 星期几 | `DAYOFWEEK(d)`（1=周日） | `EXTRACT(DOW FROM d)`（0=周日） |
| 格式化 | `DATE_FORMAT(d, '%Y-%m-%d')` | `TO_CHAR(d, 'YYYY-MM-DD')` |
| 字符串转日期 | `STR_TO_DATE(s, '%Y-%m-%d')` | `TO_DATE(s, 'YYYY-MM-DD')` |
| 时间戳转日期 | `FROM_UNIXTIME(ts)` | `TO_TIMESTAMP(ts)` |
| 日期转时间戳 | `UNIX_TIMESTAMP(d)` | `EXTRACT(EPOCH FROM d)` |
| 本月第一天 | `DATE_FORMAT(NOW(), '%Y-%m-01')` | `DATE_TRUNC('month', NOW())` |

```sql
-- 重点示例对照

-- 日期加减
SELECT DATE_ADD(NOW(), INTERVAL 1 DAY);        -- MySQL: 明天
SELECT NOW() + INTERVAL '1 day';                -- PGSQL
SELECT NOW() + INTERVAL '1 month';              -- PGSQL: 下个月
SELECT NOW() - INTERVAL '2 hours';              -- PGSQL: 2小时前

-- 格式化
SELECT DATE_FORMAT(NOW(), '%Y年%m月%d日');       -- MySQL
SELECT TO_CHAR(NOW(), 'YYYY年MM月DD日');         -- PGSQL
-- 注意格式符完全不同：
--   MySQL: %Y %m %d %H %i %s
--   PGSQL: YYYY MM DD HH24 MI SS

-- 截断（PGSQL强力特性）
SELECT DATE_TRUNC('month', NOW());   -- 本月1号 00:00:00
SELECT DATE_TRUNC('day', NOW());     -- 今天 00:00:00
-- MySQL 没有 DATE_TRUNC，需要 DATE_FORMAT + 字符串拼接实现
```

### 4.3 分页

```sql
-- MySQL 两种写法
SELECT * FROM students LIMIT 10 OFFSET 0;     -- 推荐
SELECT * FROM students LIMIT 0, 10;            -- 旧语法（LIMIT offset, count）

-- PGSQL 只有一种写法
SELECT * FROM students LIMIT 10 OFFSET 0;
-- PGSQL 不支持 LIMIT offset, count 的旧写法！
-- 通用分页公式一致：LIMIT pageSize OFFSET (page-1)*pageSize
```

### 4.4 JOIN 对照

```sql
-- INNER JOIN / LEFT JOIN / RIGHT JOIN / CROSS JOIN：两边语法一致

-- ============ FULL OUTER JOIN ============
-- MySQL：不支持！只能 LEFT JOIN UNION RIGHT JOIN 模拟
SELECT * FROM a LEFT JOIN b ON a.id = b.id
UNION
SELECT * FROM a RIGHT JOIN b ON a.id = b.id;

-- PGSQL：原生支持
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.id;

-- ============ 多表更新 ============
-- MySQL
UPDATE students s JOIN classes c ON s.class_id = c.id
SET s.score = s.score + 5 WHERE c.name = '高三班';

-- PGSQL（前面提过，用 FROM）
UPDATE students s SET score = s.score + 5
FROM classes c
WHERE s.class_id = c.id AND c.name = '高三班';
```

### 4.5 分组聚合对照

```sql
-- COUNT / SUM / AVG / MAX / MIN：完全一致
SELECT COUNT(*), AVG(score), MAX(score) FROM students GROUP BY gender;

-- GROUP_CONCAT vs STRING_AGG（前面表格已列）
SELECT gender, GROUP_CONCAT(name) FROM students GROUP BY gender;      -- MySQL
SELECT gender, STRING_AGG(name, ',') FROM students GROUP BY gender;   -- PGSQL

-- 注意：MySQL 的 ONLY_FULL_GROUP_BY 模式下，SELECT非聚合列必须GROUP BY
-- PGSQL 同样强制要求：SELECT中的列必须出现在GROUP BY中或被聚合
-- 这一点两边行为一致
```

### 4.6 窗口函数对照（MySQL 8.0+ 才有）

```sql
-- MySQL 8.0 和 PGSQL 窗口函数语法基本一致
-- 但 PGSQL 支持得更早、更完善

SELECT name, score,
       RANK() OVER (ORDER BY score DESC) AS rk,
       ROW_NUMBER() OVER (ORDER BY score DESC) AS rn
FROM students;
-- 两边写法完全相同

-- PGSQL 独有优势：窗口函数可以配合 FILTER 子句
SELECT class,
       COUNT(*) FILTER (WHERE score >= 90) AS 优秀人数,   -- MySQL不支持FILTER
       COUNT(*) AS 总人数
FROM students GROUP BY class;
-- MySQL 要这样写：
-- COUNT(CASE WHEN score >= 90 THEN 1 END) AS 优秀人数
```

### 4.7 其他查询差异

```sql
-- 随机排序取N条
SELECT * FROM students ORDER BY RAND() LIMIT 3;       -- MySQL
SELECT * FROM students ORDER BY RANDOM() LIMIT 3;     -- PGSQL（RANDOM不是RAND）

-- 正则匹配
SELECT * FROM students WHERE name REGEXP '^张';       -- MySQL
SELECT * FROM students WHERE name ~ '^张';            -- PGSQL

-- 字符串存在判断
SELECT * FROM students WHERE INSTR(name, '张') > 0;   -- MySQL
SELECT * FROM students WHERE POSITION('张' IN name) > 0;  -- PGSQL
SELECT * FROM students WHERE name LIKE '%张%';        -- 两边都通用（推荐）

-- 布尔值
SELECT 1 = 1;                 -- MySQL: 1
SELECT 1 = 1;                 -- PGSQL: t（true）
SELECT TRUE, FALSE, NULL;     -- PGSQL输出 t, f, NULL
-- PGSQL中不能写 1=1 来当布尔值用，类型是 BOOLEAN

-- LIMIT 在子查询中
SELECT * FROM (SELECT * FROM t LIMIT 5) x;             -- MySQL 必须加别名x
SELECT * FROM (SELECT * FROM t LIMIT 5) x;             -- PGSQL 同样需要别名
```

---

## 五、事务对照

### 5.1 基本语法

```sql
-- MySQL
START TRANSACTION;
    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;   -- 或 ROLLBACK;

-- PGSQL（BEGIN 而不是 START TRANSACTION，两者也都可以）
BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;   -- 或 ROLLBACK;
-- PGSQL 也可以写 START TRANSACTION，但 BEGIN 是传统写法
```

### 5.2 关键差异

| 差异点 | MySQL | PGSQL |
|--------|-------|-------|
| 默认隔离级别 | REPEATABLE READ | READ COMMITTED |
| DDL（CREATE/ALTER） | **隐式提交**，不能回滚 | **可以回滚**（DDL在事务中） |
| autocommit | 有 `SET autocommit=0` | 没有autocommit开关，每条语句自动提交，`BEGIN`即开启事务 |
| 幻读处理 | 间隙锁 | MVCC（快照） |
| 保存点 | `SAVEPOINT sp1` | `SAVEPOINT sp1`（语法一致） |

```sql
-- PGSQL 强大的 DDL 回滚能力（MySQL做不到）
BEGIN;
    ALTER TABLE students ADD COLUMN phone VARCHAR(20);   -- 加一列
    DROP TABLE important_table;                           -- 甚至删表
    -- 发现搞错了...
ROLLBACK;  -- 全部撤销！表还在，列也没加
-- MySQL 中 DROP TABLE 会隐式提交，ROLLBACK 也救不回来！
```

### 5.3 锁机制

```sql
-- 行级锁
SELECT * FROM students WHERE id = 1 FOR UPDATE;   -- 两边语法一致（悲观锁）

-- 但注意：MySQL的FOR UPDATE需要事务包裹
-- PGSQL同样，FOR UPDATE必须在事务中使用才有效

-- MySQL 有表锁 LOCK TABLES t WRITE;
-- PGSQL 没有 LOCK TABLES，用 SELECT ... FOR UPDATE 或 LOCK TABLE t IN ACCESS EXCLUSIVE MODE;
```

---

## 六、索引对照

### 6.1 索引类型

| MySQL | PGSQL | 说明 |
|-------|-------|------|
| BTREE | BTREE（默认） | 常规索引，一致 |
| HASH（仅MEMORY引擎） | HASH | PGSQL任意引擎可用 |
| FULLTEXT | GIN + tsvector | 全文搜索 |
| SPATIAL | GiST | 空间数据 |
| 无 | **GIN** | JSONB、数组索引（PGSQL王牌） |
| 无 | **BRIN** | 超大表块索引 |

### 6.2 索引差异点

```sql
-- 基本创建语法一致
CREATE INDEX idx_name ON students(name);
CREATE UNIQUE INDEX idx_email ON students(email);

-- ============ PGSQL 支持而 MySQL 不支持的 ============

-- 部分索引（只索引满足条件的行，省空间提速）
CREATE INDEX idx_active_users ON users(email) WHERE is_active = true;
-- MySQL 不支持部分索引！

-- 表达式索引
CREATE INDEX idx_users_lower_email ON users(LOWER(email));
-- MySQL 8.0.13+ 也支持了（CREATE INDEX ... ON t ((LOWER(email)))）
-- 但 PGSQL 写法更简洁

-- 包含列索引（INCLUDE）
CREATE INDEX idx_users ON users(name) INCLUDE (email);
-- 索引里附带email，查email就不用回表了（覆盖索引）
-- MySQL 8.0.13+ 也支持 INCLUDE

-- ============ 查询计划查看 ============
EXPLAIN SELECT * FROM students WHERE name = '张三';    -- 两边都能用
EXPLAIN ANALYZE SELECT * FROM students WHERE name = '张三';  -- MySQL 8.0.18+ 也支持
-- 注意输出格式完全不同，MySQL是表格/树形，PGSQL是树形文本
```

### 6.3 全文搜索对比

```sql
-- MySQL
ALTER TABLE articles ADD FULLTEXT INDEX ft_idx (title, content);
SELECT * FROM articles WHERE MATCH(title, content) AGAINST ('数据库' IN NATURAL LANGUAGE MODE);

-- PGSQL（tsvector + tsquery，功能强大得多）
CREATE INDEX ft_idx ON articles USING GIN (
    to_tsvector('simple', title || ' ' || content)
);
SELECT * FROM articles
WHERE to_tsvector('simple', title || ' ' || content) @@ to_tsquery('simple', '数据库');
-- @@ 是全文匹配运算符
-- PGSQL 支持词形变化（go/going/gone）等高级功能，MySQL 8.0 的全文搜索功能较弱
```

---

## 七、视图对照

```sql
-- 普通视图语法一致
CREATE VIEW v_high AS SELECT * FROM students WHERE score > 80;
CREATE OR REPLACE VIEW v_high AS SELECT * FROM students WHERE score > 90;  -- 两边都支持
DROP VIEW IF EXISTS v_high;   -- 一致

-- ============ 物化视图 ============
-- MySQL：不支持！
-- PGSQL：原生支持（Day4已学）

CREATE MATERIALIZED VIEW mv_score AS
SELECT gender, AVG(score) AS avg_score FROM students GROUP BY gender;

REFRESH MATERIALIZED VIEW mv_score;                     -- 全量刷新
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_score;        -- 并发刷新（不锁表）
-- MySQL 只能用"定时任务 + 新建表 + 覆盖"模拟，非常麻烦
```

---

## 八、存储过程与函数对照

### 8.1 存储过程

```sql
-- ============ MySQL（需要 DELIMITER） ============
DELIMITER //
CREATE PROCEDURE GetHighSalary(IN min_salary DECIMAL(10,2))
BEGIN
    SELECT * FROM employees WHERE salary > min_salary;
END //
DELIMITER ;
CALL GetHighSalary(7000);

-- ============ PGSQL（不需要 DELIMITER） ============
CREATE OR REPLACE PROCEDURE get_high_salary(min_salary DECIMAL)
LANGUAGE plpgsql
AS $$
BEGIN
    PERFORM * FROM employees WHERE salary > min_salary;
END;
$$;
CALL get_high_salary(7000);
-- PGSQL 存储过程返回结果集不方便，通常用函数（RETURN QUERY）
```

### 8.2 函数

```sql
-- MySQL 函数
DELIMITER //
CREATE FUNCTION AddOne(x INT) RETURNS INT
BEGIN
    RETURN x + 1;
END //
DELIMITER ;
SELECT AddOne(5);

-- PGSQL 函数（更简洁，且可以在任何SQL里用）
CREATE FUNCTION add_one(x INT) RETURNS INT AS $$
BEGIN
    RETURN x + 1;
END;
$$ LANGUAGE plpgsql;
SELECT add_one(5);
```

### 8.3 差异总结

| 差异点 | MySQL | PGSQL |
|--------|-------|-------|
| DELIMITER | 必须 | 不需要（用 `$$` 包裹） |
| 过程语言 | SQL（存储过程内嵌SQL） | PL/pgSQL（完整编程语言） |
| 函数返回结果集 | 不可直接SELECT返回 | `RETURN QUERY SELECT ...` 完美支持 |
| 函数调用 | SELECT中可用（有限制） | SELECT/WHERE/任何地方都能用 |
| 流程控制 | IF/CASE/LOOP/WHILE | 同样有，语法类似 |
| 变量声明 | `DECLARE x INT` | `DECLARE x INT;` 但赋值用 `:=` |

```sql
-- PGSQL 变量赋值用 := （MySQL 用 SET）
CREATE FUNCTION test() RETURNS INT AS $$
DECLARE
    counter INT := 0;    -- 声明并初始化
BEGIN
    counter := counter + 1;
    RETURN counter;
END;
$$ LANGUAGE plpgsql;
```

---

## 九、触发器对照

| 差异点 | MySQL | PGSQL |
|--------|-------|-------|
| 触发时机 | BEFORE / AFTER | BEFORE / AFTER / **INSTEAD OF** |
| 触发级别 | 仅**行级**（FOR EACH ROW） | 行级 + **语句级**（FOR EACH STATEMENT） |
| 修改NEW值 | 不能（NEW不能改） | **可以**（NEW.age = 30; RETURN NEW;） |
| 条件触发 | 不支持 | 支持（WHEN 子句） |
| 约束触发器 | 不支持 | 支持 |

```sql
-- ============ MySQL ============
CREATE TRIGGER trg_audit
AFTER INSERT ON students
FOR EACH ROW
INSERT INTO audit_log (student_id, action) VALUES (NEW.id, 'INSERT');

-- ============ PGSQL ============
-- 步骤1：必须先写触发器函数
CREATE FUNCTION fn_audit() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO audit_log (student_id, action) VALUES (NEW.id, TG_OP);
    RETURN NEW;    -- PGSQL必须RETURN（INSERT/UPDATE返回NEW，DELETE返回OLD）
END;
$$ LANGUAGE plpgsql;

-- 步骤2：创建触发器
CREATE TRIGGER trg_audit
AFTER INSERT OR UPDATE OR DELETE ON students
FOR EACH ROW
EXECUTE FUNCTION fn_audit();

-- PGSQL 修改NEW值的例子（MySQL做不到）：
CREATE FUNCTION fn_set_default() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.score IS NULL THEN
        NEW.score := 60;    -- 插入时若没填成绩，自动填60
    END IF;
    RETURN NEW;    -- 返回修改后的行
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_default_score
BEFORE INSERT ON students FOR EACH ROW
EXECUTE FUNCTION fn_set_default();
```

---

## 十、运维与命令对照

### 10.1 客户端命令对照

| 功能 | MySQL | PGSQL |
|------|-------|-------|
| 连接数据库 | `mysql -u root -p` | `psql -U postgres` |
| 显示所有库 | `SHOW DATABASES;` | `\l` |
| 切换数据库 | `USE mydb;` | `\c mydb` |
| 显示所有表 | `SHOW TABLES;` | `\dt` |
| 查看表结构 | `DESC students;` / `SHOW CREATE TABLE students;` | `\d students` |
| 查看函数/过程 | `SHOW FUNCTION STATUS;` | `\df` |
| 查看索引 | `SHOW INDEX FROM students;` | `\di` |
| 退出 | `exit;` | `\q` |
| 执行sql文件 | `source backup.sql` | `\i backup.sql` |

### 10.2 元数据查询对照

```sql
-- 查看所有表
SELECT table_name FROM information_schema.tables WHERE table_schema = '数据库名';  -- MySQL
SELECT tablename FROM pg_tables WHERE schemaname = 'public';                        -- PGSQL

-- 查看列信息
SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'students';
-- 两边都能用 information_schema！这是SQL标准

-- 查看版本
SELECT VERSION();          -- 两边都支持
```

### 10.3 备份恢复

```bash
# MySQL
mysqldump -u root -p mydb > backup.sql
mysql -u root -p mydb < backup.sql

# PGSQL
pg_dump -U postgres mydb > backup.sql
psql -U postgres -d mydb < backup.sql

# PGSQL 独有的并行备份（pg_dumpall 备份所有库、角色）
pg_dumpall -U postgres > all_backup.sql
```

### 10.4 用户权限

```sql
-- MySQL
CREATE USER 'app'@'%' IDENTIFIED BY 'password';
GRANT SELECT, INSERT ON mydb.* TO 'app'@'%';
SHOW GRANTS FOR 'app'@'%';

-- PGSQL
CREATE USER app WITH PASSWORD 'password';
GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA public TO app;
\du    -- 查看用户
-- PGSQL没有 @'host' 的概念，用户不绑定主机
```

---

## 十一、特色功能速查：你有我无

### 11.1 PGSQL 有而 MySQL 没有的

| 功能 | 示例 | 价值 |
|------|------|------|
| `RETURNING` | `INSERT ... RETURNING id` | 拿自增ID不用再查 |
| `ON CONFLICT` | `ON CONFLICT (id) DO UPDATE` | 真正的UPSERT |
| `ILIKE` | `WHERE name ILIKE 'zhang%'` | 不区分大小写模糊匹配 |
| 正则运算符 | `WHERE email ~ '@qq\.com$'` | 强大正则过滤 |
| 数组类型 | `tags TEXT[]` | 原生数组支持 |
| JSONB | `data JSONB` + GIN索引 | 文档数据库能力 |
| 物化视图 | `CREATE MATERIALIZED VIEW` | 预计算报表 |
| `STRING_AGG` | `STRING_AGG(name, ',')` | 聚合拼接（可去重排序） |
| 部分索引 | `WHERE is_active = true` | 索引瘦身 |
| `FILTER` | `COUNT(*) FILTER (WHERE x)` | 条件聚合 |
| `DATE_TRUNC` | `DATE_TRUNC('month', d)` | 时间截断 |
| 序列 | `CREATE SEQUENCE` | 独立序列对象 |
| 事务内DDL | `BEGIN; ALTER TABLE...; ROLLBACK;` | DDL可回滚 |
| `FULL OUTER JOIN` | 原生支持 | 全外连接 |
| `INSTEAD OF` 触发器 | 视图上创建 | 视图可写 |
| 语句级触发器 | `FOR EACH STATEMENT` | 大事务只触发一次 |
| 窗口函数FILTER | `FILTER (WHERE)` | 高级聚合 |
| `EXCLUDE` 范围排除 | 时间冲突检测 | 会议室预定等场景 |

### 11.2 MySQL 有而 PGSQL 没有的

| 功能 | MySQL示例 | PGSQL替代方案 |
|------|-----------|---------------|
| `REPLACE INTO` | `REPLACE INTO t VALUES(...)` | `ON CONFLICT DO UPDATE` |
| `INSERT IGNORE` | `INSERT IGNORE INTO t...` | `ON CONFLICT DO NOTHING` |
| `ENUM` / `SET` | `ENUM('a','b')` | `CHECK (col IN ('a','b'))` |
| `IF()` 函数 | `IF(expr, a, b)` | `CASE WHEN ... THEN ... END` |
| `IFNULL()` | `IFNULL(a, b)` | `COALESCE(a, b)` |
| `GROUP_CONCAT` | `GROUP_CONCAT(x)` | `STRING_AGG(x, ',')` |
| `DATE_FORMAT` | `DATE_FORMAT(d, '%Y-%m')` | `TO_CHAR(d, 'YYYY-MM')` |
| `LIMIT offset, count` | `LIMIT 0, 10` | `LIMIT 10 OFFSET 0` |
| `RAND()` | `ORDER BY RAND()` | `ORDER BY RANDOM()` |
| `REGEXP` | `REGEXP 'x'` | `~ 'x'` |
| `SHOW CREATE TABLE` | 显示建表语句 | `pg_dump --schema-only -t 表名 库名` |
| `AUTO_INCREMENT` 属性 | 列属性 | `SERIAL` / IDENTITY |
| `INSERT ... VALUES(...) 65535字节限制` | 有 | 无 |
| 存储引擎选择 | `ENGINE=MyISAM` | 无（统一） |
| 表级 `LOCK TABLES` | `LOCK TABLES t WRITE` | `LOCK TABLE t IN ACCESS EXCLUSIVE MODE` |

---

## 十二、最常用 10 条迁移小抄（背下来就够用）

| # | MySQL | PGSQL |
|---|-------|-------|
| 1 | `` ` `` 反引号 | `"` 双引号 |
| 2 | `AUTO_INCREMENT` | `SERIAL` |
| 3 | `CONCAT(a, b)` | `a \|\| b` |
| 4 | `IFNULL(a, b)` | `COALESCE(a, b)` |
| 5 | `IF(c, a, b)` | `CASE WHEN c THEN a ELSE b END` |
| 6 | `GROUP_CONCAT(x)` | `STRING_AGG(x, ',')` |
| 7 | `LIMIT n, m` | `LIMIT m OFFSET n` |
| 8 | `REGEXP 'p'` | `~ 'p'` |
| 9 | `DATE_FORMAT(d, '%Y-%m')` | `TO_CHAR(d, 'YYYY-MM')` |
| 10 | `INSERT ... ON DUPLICATE KEY UPDATE ... VALUES(col)` | `INSERT ... ON CONFLICT (id) DO UPDATE SET col = EXCLUDED.col` |

---

## 附：针对你的5天计划的对比学习建议

| 天数 | 主题 | 对比学习的重点 |
|------|------|----------------|
| Day 1 | CRUD | 引号、UPSERT三种写法、RETURNING、NULL排序 |
| Day 2 | 约束与索引 | ENUM→CHECK、部分索引、全文搜索差异 |
| Day 3 | JOIN与子查询 | FULL JOIN、多表UPDATE（FROM语法）、CTE |
| Day 4 | 高级查询与事务 | 窗口函数（两边语法已趋同）、物化视图、DDL回滚 |
| Day 5 | 函数与触发器 | 字符串/日期函数对照表、触发器架构差异（函数+触发器） |

> **学习方法建议：** 每学一个 PGSQL 知识点，先问自己"MySQL 里是怎么写的？"，再对照本笔记找差异。有差异的地方重点记，没差异的地方（如 WHERE、GROUP BY、ORDER BY）直接用。
