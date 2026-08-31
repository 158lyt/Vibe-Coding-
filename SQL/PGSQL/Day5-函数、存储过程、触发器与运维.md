# Day 5：函数、存储过程、触发器与备份恢复

---

## 一、日期时间函数

```sql
-- 当前时间
SELECT NOW();                     -- 2026-08-10 14:30:00.123456+08
SELECT CURRENT_DATE;              -- 2026-08-10
SELECT CURRENT_TIME;              -- 14:30:00.123456+08
SELECT CURRENT_TIMESTAMP;         -- 当前日期+时间

-- 日期运算
SELECT NOW() + INTERVAL '1 day';          -- 明天
SELECT NOW() - INTERVAL '3 hours';        -- 3小时前
SELECT NOW() + INTERVAL '1 month';        -- 下个月

-- 日期差
SELECT AGE('2026-08-10', '2000-01-01');               -- 26 years 7 mons 9 days
SELECT DATE_PART('year', AGE('2026-08-10', '2000-01-01'));  -- 26

-- 提取日期部分
SELECT EXTRACT(YEAR FROM NOW())    AS 年;     -- 2026
SELECT EXTRACT(MONTH FROM NOW())   AS 月;     -- 8
SELECT EXTRACT(DOW FROM NOW())     AS 星期几;  -- 0=周日, 1=周一...
SELECT EXTRACT(EPOCH FROM NOW())   AS 时间戳;  -- Unix时间戳

-- 格式化日期
SELECT TO_CHAR(NOW(), 'YYYY-MM-DD HH24:MI:SS');    -- 2026-08-10 14:30:00
SELECT TO_CHAR(NOW(), 'YYYY年MM月DD日');            -- 2026年08月10日
SELECT TO_DATE('2026-08-10', 'YYYY-MM-DD');         -- 字符串→日期
SELECT TO_TIMESTAMP('2026-08-10 14:30', 'YYYY-MM-DD HH24:MI');  -- 字符串→时间戳

-- 日期截断
SELECT DATE_TRUNC('month', NOW());    -- 2026-08-01 00:00:00（月初）
SELECT DATE_TRUNC('year', NOW());     -- 2026-01-01 00:00:00（年初）
```

---

## 二、字符串函数

```sql
-- 连接
SELECT CONCAT('Hello', ' ', 'World');            -- Hello World
SELECT 'Hello' || ' ' || 'World';                -- Hello World（PGSQL专用）

-- 大小写
SELECT UPPER('hello');                           -- HELLO
SELECT LOWER('HELLO');                           -- hello
SELECT INITCAP('hello world');                   -- Hello World（首字母大写）

-- 长度
SELECT LENGTH('你好世界');                        -- 4（字符数）
SELECT CHAR_LENGTH('你好世界');                   -- 4（同上）

-- 截取
SELECT SUBSTRING('Hello World' FROM 1 FOR 5);    -- Hello
SELECT SUBSTRING('Hello World', 1, 5);           -- Hello
SELECT LEFT('Hello World', 5);                   -- Hello
SELECT RIGHT('Hello World', 5);                  -- World

-- 查找 & 替换
SELECT POSITION('World' IN 'Hello World');       -- 7（从1开始）
SELECT REPLACE('Hello World', 'World', 'PGSQL'); -- Hello PGSQL
SELECT REVERSE('Hello');                          -- olleH

-- 去除空格
SELECT TRIM('  hello  ');       -- 'hello'（去除两边空格）
SELECT LTRIM('  hello  ');      -- 'hello  '（去除左边空格）
SELECT RTRIM('  hello  ');      -- '  hello'（去除右边空格）

-- 分割 & 正则
SELECT SPLIT_PART('a,b,c', ',', 2);              -- 'b'（按逗号分割，取第2部分）
SELECT REGEXP_REPLACE('abc123def', '\d+', '-');  -- 'abc-def'
SELECT REGEXP_MATCHES('abc123def', '\d+');       -- {'123'}
```

---

## 三、数学与类型函数

```sql
-- 数学函数
SELECT ROUND(3.14159, 2);       -- 3.14（四舍五入）
SELECT CEIL(3.1);               -- 4（向上取整）
SELECT FLOOR(3.9);              -- 3（向下取整）
SELECT ABS(-10);                -- 10（绝对值）
SELECT POWER(2, 3);             -- 8（2的3次方）
SELECT SQRT(16);                -- 4（平方根）
SELECT MOD(10, 3);              -- 1（取余，等价于 10 % 3）
SELECT RANDOM();                -- 0~1之间的随机数
SELECT RANDOM() * 100::INT;     -- 0~99的随机整数

-- 类型转换
SELECT CAST('123' AS INTEGER);                  -- 123
SELECT '123'::INTEGER;                           -- 123（PGSQL简写）
SELECT 123::VARCHAR;                             -- '123'
SELECT '2026-08-10'::DATE;                       -- 日期类型
SELECT COALESCE(NULL, NULL, '默认值', '备选');    -- '默认值'（返回第一个非NULL值）
SELECT NULLIF(10, 10);                            -- NULL（两值相等时返回NULL）
SELECT NULLIF(10, 20);                            -- 10（不等时返回第一个值）
```

---

## 四、JSON / JSONB 操作（PGSQL特色）

```sql
-- 创建含JSON列的表
CREATE TABLE user_profiles (
    id   SERIAL PRIMARY KEY,
    name VARCHAR(50),
    data JSONB           -- 推荐用JSONB（二进制存储，支持索引）
);

-- 插入JSON数据
INSERT INTO user_profiles (name, data) VALUES
    ('张三', '{"age": 20, "city": "北京", "hobbies": ["读书", "编程"]}'),
    ('李四', '{"age": 22, "city": "上海", "hobbies": ["篮球", "游戏"]}');

-- JSON查询运算符
SELECT name, data->'age' FROM user_profiles;               -- 取字段（JSONB类型）
SELECT name, data->>'age' FROM user_profiles;               -- 取字段（文本类型）
SELECT name, data->'hobbies'->0 FROM user_profiles;         -- 取数组第一个元素
SELECT data @> '{"city": "北京"}' FROM user_profiles;       -- 包含查询（@>）
SELECT * FROM user_profiles WHERE data->>'city' = '北京';    -- 按JSON字段过滤

-- JSON函数
SELECT JSONB_PRETTY(data) FROM user_profiles;               -- 美化输出
SELECT data || '{"score": 95}'::JSONB FROM user_profiles;   -- 合并JSON（||）
SELECT data - 'age' FROM user_profiles;                     -- 删除字段
SELECT JSONB_EACH(data) FROM user_profiles;                 -- 展开为键值对
SELECT JSONB_ARRAY_ELEMENTS(data->'hobbies') FROM user_profiles WHERE name='张三';
-- 展开数组为行：'读书', '编程'
```

---

## 五、数组操作（PGSQL特色）

```sql
-- 声明数组
CREATE TABLE products (
    id    SERIAL PRIMARY KEY,
    name  VARCHAR(50),
    tags  TEXT[],                    -- 文本数组
    prices DECIMAL[]                 -- 数值数组
);

-- 插入数组
INSERT INTO products (name, tags, prices) VALUES
    ('手机', ARRAY['电子产品', '通讯'], ARRAY[2999, 3999, 4999]),
    ('电脑', '{"电子产品","办公"}',   '{5999, 7999, 9999}');  -- 花括号写法

-- 数组查询
SELECT * FROM products WHERE '电子产品' = ANY(tags);         -- 包含某元素
SELECT * FROM products WHERE tags @> ARRAY['电子产品'];      -- 包含整个子数组（@>）
SELECT name, tags[1] FROM products;                          -- 取第1个元素
SELECT name, ARRAY_LENGTH(tags, 1) FROM products;            -- 数组长度
SELECT UNNEST(tags) FROM products WHERE name = '手机';        -- 展开为行
SELECT ARRAY_AGG(name) FROM products;                        -- 聚合成数组：{手机,电脑}
```

---

## 六、自定义函数（Function）

### 6.1 PL/pgSQL 函数

```sql
-- 基本函数：返回单个值
CREATE OR REPLACE FUNCTION add_numbers(a INT, b INT)
RETURNS INT AS $$
BEGIN
    RETURN a + b;
END;
$$ LANGUAGE plpgsql;

-- 调用
SELECT add_numbers(3, 5);    -- 返回 8

-- 返回查询结果（一行）
CREATE OR REPLACE FUNCTION get_employee_info(emp_name VARCHAR)
RETURNS TABLE(name VARCHAR, salary DECIMAL, dept VARCHAR) AS $$
BEGIN
    RETURN QUERY
    SELECT e.name, e.salary, d.name
    FROM employees e
    LEFT JOIN departments d ON e.dept_id = d.id
    WHERE e.name = emp_name;
END;
$$ LANGUAGE plpgsql;

SELECT * FROM get_employee_info('张三');

-- 带条件判断的函数
CREATE OR REPLACE FUNCTION grade_score(score INT)
RETURNS VARCHAR AS $$
BEGIN
    IF score >= 90 THEN
        RETURN '优秀';
    ELSIF score >= 80 THEN
        RETURN '良好';
    ELSIF score >= 60 THEN
        RETURN '及格';
    ELSE
        RETURN '不及格';
    END IF;
END;
$$ LANGUAGE plpgsql;

SELECT grade_score(85);    -- 返回 '良好'
```

### 6.2 SQL函数（简单查询可用）

```sql
CREATE OR REPLACE FUNCTION get_high_salary(min_salary DECIMAL)
RETURNS TABLE(name VARCHAR, salary DECIMAL) AS $$
    SELECT name, salary FROM employees WHERE salary > min_salary ORDER BY salary DESC;
$$ LANGUAGE SQL;

SELECT * FROM get_high_salary(7000);
```

---

## 七、存储过程（Procedure，PG11+）

存储过程可以做事务控制（COMMIT/ROLLBACK），函数不能。

```sql
-- 创建存储过程
CREATE OR REPLACE PROCEDURE transfer_money(
    from_id INT, to_id INT, amount DECIMAL)
LANGUAGE plpgsql
AS $$
BEGIN
    -- 扣钱
    UPDATE accounts SET balance = balance - amount WHERE id = from_id;
    -- 加钱
    UPDATE accounts SET balance = balance + amount WHERE id = to_id;
    -- 余额检查
    IF (SELECT balance FROM accounts WHERE id = from_id) < 0 THEN
        ROLLBACK;
        RAISE EXCEPTION '余额不足';
    END IF;
    COMMIT;
END;
$$;

-- 调用存储过程（必须用CALL）
CALL transfer_money(1, 2, 500);
```

**函数 vs 存储过程：**
| | 函数(Function) | 存储过程(Procedure) |
|---|---|---|
| 调用方式 | `SELECT func()` | `CALL proc()` |
| 返回值 | 必须返回 | 可以不返回 |
| 事务控制 | 不能 COMMIT/ROLLBACK | 可以 COMMIT/ROLLBACK |
| 在SQL中用 | 可以在SELECT中调用 | 不能，只能CALL |

---

## 八、触发器（Trigger）

触发器在特定表事件发生时自动执行函数。

### 8.1 基本语法

```sql
-- 步骤1：创建触发器函数
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();    -- NEW代表将插入/更新的新行
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 步骤2：创建触发器
CREATE TRIGGER trigger_update_timestamp
    BEFORE UPDATE ON students              -- 更新之前
    FOR EACH ROW                           -- 每行都触发
    EXECUTE FUNCTION update_updated_at();
```

### 8.2 审计日志触发器

```sql
-- 审计表
CREATE TABLE audit_log (
    id         SERIAL PRIMARY KEY,
    table_name VARCHAR(50),
    operation  VARCHAR(10),
    old_data   JSONB,
    new_data   JSONB,
    changed_at TIMESTAMP DEFAULT NOW()
);

-- 触发器函数
CREATE OR REPLACE FUNCTION log_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, new_data)
        VALUES (TG_TABLE_NAME, 'INSERT', ROW_TO_JSON(NEW)::JSONB);
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, old_data, new_data)
        VALUES (TG_TABLE_NAME, 'UPDATE', ROW_TO_JSON(OLD)::JSONB, ROW_TO_JSON(NEW)::JSONB);
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, old_data)
        VALUES (TG_TABLE_NAME, 'DELETE', ROW_TO_JSON(OLD)::JSONB);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 绑定触发器
CREATE TRIGGER audit_students
    AFTER INSERT OR UPDATE OR DELETE ON students
    FOR EACH ROW
    EXECUTE FUNCTION log_changes();
```

### 8.3 触发器变量

| 变量 | 说明 |
|------|------|
| `NEW` | INSERT/UPDATE 后的新行 |
| `OLD` | UPDATE/DELETE 前的旧行 |
| `TG_OP` | 操作类型：INSERT / UPDATE / DELETE / TRUNCATE |
| `TG_TABLE_NAME` | 触发器所在表名 |
| `TG_WHEN` | 触发时机：BEFORE / AFTER / INSTEAD OF |

---

## 九、常用运维操作

### 9.1 备份与恢复

```bash
# 命令行备份（完整备份）
pg_dump -U postgres -h localhost -p 5432 数据库名 > backup.sql

# 只备份结构
pg_dump -U postgres -s 数据库名 > schema.sql

# 只备份数据
pg_dump -U postgres -a 数据库名 > data.sql

# 备份指定表
pg_dump -U postgres -t students 数据库名 > students_backup.sql

# 恢复
psql -U postgres -d 数据库名 < backup.sql
```

### 9.2 查看系统信息

```sql
-- 查看所有表
\dt
SELECT tablename FROM pg_tables WHERE schemaname = 'public';

-- 查看表结构
\d 表名
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'students';

-- 查看所有索引
\di
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'students';

-- 查看正在运行的查询
SELECT pid, query, state FROM pg_stat_activity WHERE state = 'active';

-- 杀死查询
SELECT pg_terminate_backend(pid);

-- 查看表大小
SELECT tablename,
       pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### 9.3 用户与权限

```sql
-- 创建用户
CREATE USER 用户名 WITH PASSWORD '密码';
-- 创建角色
CREATE ROLE 角色名 WITH LOGIN PASSWORD '密码';

-- 授予权限
GRANT ALL PRIVILEGES ON DATABASE mydb TO 用户名;
GRANT SELECT, INSERT, UPDATE ON students TO 用户名;
GRANT ALL ON ALL TABLES IN SCHEMA public TO 用户名;

-- 撤销权限
REVOKE ALL ON students FROM 用户名;

-- 查看权限
\du  -- 列出所有用户/角色
\dp students  -- 查看表的权限
```

---

## 十、5天学习总结与路线图

| 天数 | 内容 | 重点 |
|------|------|------|
| **Day 1** | CRUD（增删改查） | SELECT条件、分组聚合、INSERT/UPDATE/DELETE |
| **Day 2** | 约束与索引 | PRIMARY KEY、FOREIGN KEY、CHECK、索引优化 |
| **Day 3** | JOIN与子查询 | INNER/LEFT/RIGHT/FULL JOIN、子查询、CTE |
| **Day 4** | 高级查询与事务 | 窗口函数、视图、物化视图、事务隔离 |
| **Day 5** | 函数与触发器 | 日期/字符串函数、JSON/数组、存储过程、触发器 |

### 学习建议

1. **每天动手敲一遍代码**，不要只看
2. **Day 1-2 是基础中的基础**，务必熟练掌握
3. **JOIN 和子查询**要多练，是实际工作中用得最多的
4. **窗口函数**是面试高频考点
5. 遇到问题多用 `EXPLAIN ANALYZE` 分析
6. PGSQL 官方文档：https://www.postgresql.org/docs/

### PGSQL vs MySQL 常见差异备忘

| 功能 | PGSQL | MySQL |
|------|-------|-------|
| 标识符引用 | `" "` 双引号 | `` ` ` `` 反引号 |
| 字符串拼接 | `\|\|` | CONCAT() |
| 自增主键 | `SERIAL` | `AUTO_INCREMENT` |
| 大小写 | 默认区分大小写 | 默认不区分 |
| 数据库引擎 | 单一引擎 | InnoDB/MyISAM等 |
| 全文搜索 | 内置 `tsvector` | FULLTEXT索引 |
| JSON支持 | JSONB + GIN索引 | JSON |
| 窗口函数 | 非常完善 | 8.0+开始支持 |
| 物化视图 | 原生支持 | 不支持 |
| FULL JOIN | 支持 | 不支持 |
| ILIKE | 支持（不区分大小写） | 不支持 |
| RETURNING | 完美支持 | 不支持 |
| 数组 | 原生支持 | 不支持 |
