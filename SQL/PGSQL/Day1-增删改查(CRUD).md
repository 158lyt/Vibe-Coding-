# Day 1：增删改查（CRUD）— 逐行详解版

> **先记住 PGSQL 最重要的两个规则：**
> - **单引号 `' '`**：用来包裹"值"（字符串、日期、数字都可以用单引号），例如 `'张三'`、`'2026-08-10'`
> - **双引号 `" "`**：用来包裹"标识符"（表名、列名，通常不需要写，除非名字包含大写或特殊字符），例如 `"StudentName"`
>
> 这和 MySQL 相反——MySQL 用反引号 `` ` `` 包裹标识符。PGSQL 中双引号不是可选项，**只有当你建表时列名用了双引号，之后查这个列也才需要双引号**。日常 99% 的场景你不需要用到双引号。

---

## 一、数据库与表的操作

### 1.1 数据库操作

```sql
-- 【创建数据库】CREATE DATABASE 是最基础的建库命令
-- 每个 PGSQL 服务器可以有多个数据库，它们是相互独立的，数据不互通
CREATE DATABASE 数据库名;
-- 例：CREATE DATABASE my_shop;
-- 这条语句会创建一个空数据库，其他什么都不做

-- 【创建数据库（带参数）】OWNER指定拥有者，ENCODING指定字符编码
-- OWNER：这个数据库归哪个用户管理，默认是当前登录的用户
-- ENCODING 'UTF8'：强烈建议始终用UTF8，它是通用编码，支持中文、emoji等所有字符
CREATE DATABASE mydb OWNER postgres ENCODING 'UTF8';

-- 【查看所有数据库】两种方式：
-- 方式一：psql命令行工具的快捷命令 \l，只能在psql终端中使用
-- \l 是 psql 的元命令（meta-command），不是SQL语句，所以后面不需要分号 ;
\l

-- 方式二：标准的SQL查询
-- pg_database 是PGSQL内置的系统表，存了所有数据库的元信息
-- datname 是数据库名称的列名（dat = database，name = 名称）
SELECT datname FROM pg_database;

-- 【切换数据库】\c = connect的缩写
-- PGSQL中，客户端一次只能连接一个数据库，\c 就是用来切换的
\c 数据库名
-- 例：\c mydb   意思是断开当前连接，连接到 mydb 数据库

-- 【删除数据库】DROP DATABASE 是最基础的删库命令（慎用）
DROP DATABASE 数据库名;

-- 【安全删除】IF EXISTS 是"如果存在"的意思，加上它后：
-- 如果数据库存在 → 删除它
-- 如果数据库不存在 → 什么也不做，不会报错
-- 建议养成写 IF EXISTS 的习惯，避免脚本报错中断
DROP DATABASE IF EXISTS 数据库名;
```

### 1.2 建表（CREATE TABLE）— 逐字段详解

```sql
-- 【CREATE TABLE】创建一张新表，括号内定义每一列的属性
CREATE TABLE students (
    -- [字段1: id]
    -- SERIAL：PGSQL特有的自增整数类型，插入数据时不写id，它会自动变成1,2,3...
    --         SERIAL本质是创建了一个整数列 + 一个隐式序列（sequence），
    --         插入 NULL 或不写该字段时，自动从序列取下一个值
    -- PRIMARY KEY：主键约束 = NOT NULL（不能为空）+ UNIQUE（不能重复），
    --              一张表只能有一个主键，它是每条数据的唯一标识
    id          SERIAL PRIMARY KEY,

    -- [字段2: name]
    -- VARCHAR(50)：变长字符串，最多存50个字符
    --             VARCHAR和CHAR的区别：VARCHAR用多少占多少，CHAR(50)始终占满50字符，不够的填空格
    -- NOT NULL：非空约束，这个字段必须有值，不能为NULL
    name        VARCHAR(50)  NOT NULL,

    -- [字段3: age]
    -- INT：整数类型，范围约 -21亿~+21亿
    --      没有加NOT NULL，所以这个字段可以为空（NULL）
    age         INT,

    -- [字段4: gender]
    -- CHAR(1)：定长字符，固定1个字符长度
    --         通常用 'M' 表示男性（Male），'F' 表示女性（Female）
    gender      CHAR(1),

    -- [字段5: email]
    -- VARCHAR(100)：最长100字符的变长字符串
    -- UNIQUE：唯一约束，保证这个列的值在表中不能重复
    --         如果有两条数据的email相同，插入/更新时就会报错
    email       VARCHAR(100) UNIQUE,

    -- [字段6: score]
    -- DECIMAL(4,1)：精确小数，总宽度4位，小数部分1位
    --               例：999.9 可以，1000.0 不行（总宽度超了）
    --               DECIMAL适合存储金额、分数等需要精确精度的数据
    -- DEFAULT 0：默认值约束，插入数据时如果不写score，就自动填0
    score       DECIMAL(4,1) DEFAULT 0,

    -- [字段7: created_at]
    -- TIMESTAMP：日期时间类型，包含年月日时分秒，如 2026-08-10 14:30:00
    -- DEFAULT NOW()：NOW()函数返回当前日期时间，插入时自动记录当前时刻
    created_at  TIMESTAMP DEFAULT NOW()
);
```

**常用数据类型速查表：**

| 类型 | 说明 | 关键特征 |
|------|------|----------|
| `SERIAL` | 自增整数（1,2,3,4...） | PGSQL特有，等价于 INT + 序列；适合ID主键 |
| `BIGSERIAL` | 自增大整数 | 范围更大（约 -9×10¹⁸ ~ 9×10¹⁸），数据量很大的用这个 |
| `INT` / `INTEGER` | 整数（约 -21亿 ~ 21亿） | 最常用的整数类型 |
| `BIGINT` | 大整数 | 范围比 INT 大得多 |
| `DECIMAL(n,m)` | 精确小数（总n位，小数m位） | **存储金额必须用这个**，不会像FLOAT那样有精度丢失 |
| `NUMERIC(n,m)` | 同 DECIMAL | 两个完全等价 |
| `FLOAT` / `REAL` | 浮点数（近似值） | 速度快但有精度问题，不适合金额 |
| `VARCHAR(n)` | 变长字符串，最多n字符 | 用多少存多少，日常最常用 |
| `CHAR(n)` | 定长字符串，始终占n字符 | 不够n字符会自动填空格，适合固定长度的编码 |
| `TEXT` | 不限长度的文本 | 适合文章、评论等不确定长度的内容 |
| `BOOLEAN` | 布尔值 | 只有 TRUE / FALSE / NULL 三种可能 |
| `DATE` | 日期（年月日） | 格式如 `2026-08-10` |
| `TIME` | 时间（时分秒） | 格式如 `14:30:00` |
| `TIMESTAMP` | 日期+时间 | 格式如 `2026-08-10 14:30:00` |
| `JSON` | 存JSON原文 | 只做语法校验，每次读取都要重新解析 |
| `JSONB` | 二进制JSON（推荐） | 支持索引，查询快，PGSQL的强大特色功能 |
| `UUID` | 全局唯一标识符 | 分布式系统常用 |

### 1.3 删表 / 改表结构

```sql
-- 【删除整张表】DROP TABLE 会删掉表的结构和全部数据，不可恢复
-- IF EXISTS：表存在就删，不存在也不报错
DROP TABLE IF EXISTS students;

-- 【清空表数据，但保留表结构】两种方法，效果类似但原理不同：
-- 方法一：DELETE FROM
-- 逐行删除，会触发触发器（trigger），会写日志，数据量大会很慢
-- 好处：在事务中执行的话，可以用ROLLBACK回滚恢复
DELETE FROM students;

-- 方法二：TRUNCATE TABLE
-- 直接释放整个表的存储空间，瞬间完成，不逐行触发触发器
-- 坏处：不能回滚（PGSQL中TRUNCATE在事务中也是不可逆的）
-- 总结：确认不需要恢复的数据用TRUNCATE，需要安全操作用DELETE
TRUNCATE TABLE students;

-- 【给已有表添加新列】ADD COLUMN
-- 新列会追加在表的最后面，已有行的新列值初始为NULL
ALTER TABLE students ADD COLUMN phone VARCHAR(20);

-- 【删除已有列】DROP COLUMN
-- 列里的数据会一起被删除，这是不可逆的操作
ALTER TABLE students DROP COLUMN phone;

-- 【修改已有列的数据类型】ALTER COLUMN ... TYPE ...
-- 注意：类型要能兼容，比如INT改BIGINT没问题，VARCHAR改INT可能会失败
ALTER TABLE students ALTER COLUMN age TYPE BIGINT;

-- 【重命名列】RENAME COLUMN ... TO ...
-- 只改名字，不影响数据和类型
ALTER TABLE students RENAME COLUMN name TO student_name;

-- 【重命名整张表】RENAME TO ...
ALTER TABLE students RENAME TO student_records;
```

---

## 二、CREATE / INSERT — 插入数据

### 2.1 基本插入 — 三种写法

```sql
-- ===== 写法一：不指定列名，按建表顺序传值 =====
-- VALUES 里的值必须和建表时列的顺序一一对应，数量也必须一致
-- 例：students 表有7列（id, name, age, gender, email, score, created_at）
--     这里 VALUES 也必须是7个值，顺序要一模一样
INSERT INTO students VALUES (1, '张三', 20, 'M', 'zhangsan@qq.com', 88.5, NOW());
-- 缺点：如果表结构变了（比如加了新列），这条SQL就会出错
--       而且别人看不懂 1 是 id 还是 age，可读性差
-- 不推荐日常使用

-- ===== 写法二：指定列名，只传需要的值（推荐） =====
-- 在表名后用小括号写明要插入哪些列，VALUES 按同样顺序给值
INSERT INTO students (name, age, gender, email, score)
VALUES ('李四', 22, 'M', 'lisi@qq.com', 92.0);
-- 没有写的列（id 和 created_at）会自动处理：
--   id (SERIAL) → 自动生成下一个序列值
--   created_at (DEFAULT NOW()) → 自动填当前时间
-- 好处：表加新列不影响这条SQL，可读性好，强烈推荐
-- 注意：NOT NULL 的列必须出现在列表中，否则报错

-- ===== 写法三：一次插入多行数据 =====
-- VALUES 后面跟多组小括号，每组用逗号分隔
INSERT INTO students (name, age, gender, email, score) VALUES
    ('王五', 21, 'F', 'wangwu@qq.com', 85.5),
    ('赵六', 23, 'M', 'zhaoliu@qq.com', 78.0),
    ('孙七', 19, 'F', 'sunqi@qq.com', 95.5);
-- 这是3个独立的括号组，一次请求插入3条数据
-- 比分开写3条 INSERT 语句效率高得多（减少网络往返）
-- 注意：这是一条SQL语句，要么全部成功，要么全部失败（原子性）
```

### 2.2 从查询结果插入

```sql
-- 【INSERT INTO ... SELECT】把一个查询的结果直接插入到表中
-- 前提：students_backup 表必须已经存在，且列结构能匹配 SELECT 的结果
INSERT INTO students_backup (name, age, gender, email, score)
SELECT name, age, gender, email, score
FROM students
WHERE score >= 90;
-- 这句话做了什么：
--   1. SELECT 从 students 表中查出所有 score >= 90 的行
--   2. 把这些查出来的数据插入到 students_backup 表中
-- 使用场景：
--   - 数据备份：把一部分数据复制到备份表
--   - 数据归档：把旧数据迁移到历史表
--   - 数据转换：查询的同时可以做计算、过滤、JOIN等
-- 注意：SELECT 出的列数、列顺序必须和 INSERT 指定的列一致
```

### 2.3 UPSERT — 冲突时更新或忽略（PGSQL 重磅特色）

```sql
-- ===== ON CONFLICT ... DO UPDATE：插入冲突时变为更新操作 =====
-- 场景：id=1 的张三已经存在于表中，再插入 id=1 就会报主键冲突
--       但我不想要报错，想要自动变成更新张三的年龄和分数
INSERT INTO students (id, name, age, gender, email, score)
VALUES (1, '张三', 21, 'M', 'zhangsan@qq.com', 90.0)
ON CONFLICT (id)                           -- 冲突检测：当 id 列发生冲突时
DO UPDATE SET age = EXCLUDED.age,           -- 更新 age 为"冲突的那一行"的 age 值
              score = EXCLUDED.score;       -- 更新 score 为"冲突的那一行"的 score 值

-- EXCLUDED 关键字解释：
--   EXCLUDED 是一张特殊的"虚拟表"，指代 VALUES 中要插入但冲突了的数据
--   EXCLUDED.age 就是 VALUES 里的 21
--   EXCLUDED.score 就是 VALUES 里的 90.0
--   而 students.age 是表中已存在的旧值
-- 总结：如果 id=1 已存在 → 用新值更新 age 和 score；如果 id=1 不存在 → 正常插入

-- ===== ON CONFLICT ... DO NOTHING：插入冲突时直接忽略 =====
INSERT INTO students (id, name, age, gender, email, score)
VALUES (1, '张三', 21, 'M', 'zhangsan@qq.com', 90.0)
ON CONFLICT (id) DO NOTHING;
-- 如果 id=1 已存在 → 什么都不做，这条数据被静默跳过
-- 如果 id=1 不存在 → 正常插入
-- 常用于"如果不存在就插入"的场景，避免先查后插的两步操作

-- ===== 冲突检测不一定是主键，任何 UNIQUE 列都可以 =====
INSERT INTO students (name, age, gender, email, score)
VALUES ('张三', 21, 'M', 'zhangsan_new@qq.com', 90.0)
ON CONFLICT (email) DO NOTHING;
-- 这次检测 email 是否冲突（email 列有 UNIQUE 约束）
-- 如果已有 zhangsan_new@qq.com → 忽略本次插入
-- ON CONFLICT 后面跟的列必须有 UNIQUE 约束或主键约束，否则会报错

-- UPSERT 总结：
--   即 Insert + Update 的合成词，PGSQL 9.5+ 支持
--   MySQL 对应的写法是 INSERT ... ON DUPLICATE KEY UPDATE
--   优势：一条语句完成"有则更新，无则插入"，减少网络开销
```

### 2.4 RETURNING — 插入后立即返回数据

```sql
-- 【RETURNING 子句】在 INSERT/UPDATE/DELETE 后，直接返回被操作的行
-- 不需要再查一次，一条SQL就完成了"写 + 读"

-- 例：插入后返回自增ID和创建时间
INSERT INTO students (name, age, gender, email, score)
VALUES ('周八', 20, 'M', 'zhouba@qq.com', 88.0)
RETURNING id, name, created_at;
-- 返回结果示例：
-- id | name | created_at
-- 8  | 周八 | 2026-08-10 14:30:00
-- 这里 id 是 SERIAL 自动生成的，created_at 是 NOW() 自动填的，
-- 如果不写 RETURNING，你还得再执行一次 SELECT 才能拿到这些值

-- 例：返回所有列（*）
INSERT INTO students (name, age, gender, email, score)
VALUES ('吴九', 22, 'F', 'wujiu@qq.com', 91.0)
RETURNING *;
-- 返回整行数据，方便在程序中直接获取完整的记录对象

-- RETURNING 的优势（重要！）：
--   1. 减少一次数据库查询请求，提升性能
--   2. 可以直接拿到自增ID（很多场景需要立即用到这个ID）
--   3. 可以拿到默认值（如 NOW() 生成的时间戳）
--   4. MySQL 不支持 RETURNING，这是 PGSQL 的独有特性
```

---

## 三、SELECT — 查询数据（Day 1 最重要的部分）

### 3.1 基本查询

```sql
-- 【查全部列】* = 所有列
-- SELECT 后面跟什么，查询结果就显示什么列
-- * 是最简单的写法，但在正式代码中不推荐（表结构变化会影响结果集）
SELECT * FROM students;

-- 【查指定列】只查需要的列，逗号分隔
-- 和 * 相比：速度更快（减少传输数据量），结果更清晰（只看需要的）
SELECT name, age, score FROM students;
-- 返回3列：name, age, score，其他列不返回

-- ==================== DISTINCT 去重 ====================

-- 【DISTINCT 单列去重】把重复值压缩成一条
SELECT DISTINCT gender FROM students;
-- 假设表里有 M, F, M, M, F → 只返回 M 和 F 两条
-- DISTINCT 作用于它后面所有的列，不是只看第一列

-- 【DISTINCT ON】PGSQL特有！每组只取第一条
-- 语法：DISTINCT ON (分组列) 查询列
-- 必须配合 ORDER BY 使用，否则结果不确定
SELECT DISTINCT ON (gender) gender, name, age
FROM students
ORDER BY gender, score DESC;
-- 这句话做了什么：
--   1. 按 gender 分组（M一组，F一组）
--   2. ORDER BY gender, score DESC 决定了每组内部按score降序排列
--   3. DISTINCT ON (gender) 取每组排序后的第一条
--   所以：返回每个性别中成绩最高的人
-- 注意：ORDER BY 必须以 DISTINCT ON 的列开头，否则报错

-- ==================== AS 别名 ====================

-- 【列别名】用 AS 给查询结果列取个中文名（AS 可以省略）
SELECT name AS 姓名, age AS 年龄, score AS 成绩 FROM students;
SELECT name 姓名, age 年龄, score 成绩 FROM students;      -- AS省略，效果一样
-- 别名只改变查询结果的显示名称，不影响表结构
-- 注意：别名如果包含空格或特殊字符，要用双引号包裹，如 "学 生 姓 名"

-- ==================== 计算列 ====================

-- 【列之间的数学运算】SELECT 里不仅可以直接查列的值，还可以做计算
SELECT name, score, score * 1.2 AS 加权成绩 FROM students;
-- score * 1.2：原始成绩 × 1.2 倍
-- AS 加权成绩：给这个计算结果起个别名，否则列名会显示为 ?column?
-- 支持的运算：+  -  *  /  %（加减乘除取余）

-- ==================== 字符串拼接 ====================

-- 【方式一：用 || 拼接】PGSQL 特有且最常用的拼接方式
SELECT name || ' (' || age || '岁)' AS 信息 FROM students;
-- || 是PGSQL的字符串连接运算符
-- 解析过程：'张三' || ' (' = '张三 ('
--          再 || 20 时，20自动转为字符串'20'
--          再 || '岁)' 得到 '张三 (20岁)'
-- 注意：如果中间有NULL值，整个拼接结果就是NULL（|| 遇NULL则全为NULL）

-- 【方式二：用 CONCAT 函数】和 || 的区别在于它会忽略NULL
SELECT CONCAT(name, ' (', age, '岁)') AS 信息 FROM students;
-- CONCAT 函数会跳过 NULL 参数，不会导致整个结果为NULL
-- 例：CONCAT('张三', NULL, '你好') = '张三你好'（NULL被忽略了）
-- 而 '张三' || NULL || '你好' = NULL（|| 遇NULL就崩）
```

### 3.2 WHERE 条件筛选 — 逐运算符详解

```sql
-- ==================== 比较运算符 ====================
-- 这些和编程语言里的比较一样，写在WHERE后面用来筛选行

-- =（等于）：值相等就匹配
SELECT * FROM students WHERE age = 20;         -- 只取年龄恰好为20的

-- != 和 <>（不等于）：两者完全等价，用哪个都行
SELECT * FROM students WHERE age != 20;        -- 年龄不是20的
SELECT * FROM students WHERE age <> 20;        -- 同上，推荐用 <>（SQL标准）

-- > < >= <=（大于、小于、大于等于、小于等于）
SELECT * FROM students WHERE age >= 20;        -- 年龄≥20的

-- ==================== 逻辑运算符 ====================
-- AND：同时满足两个条件（交集）
SELECT * FROM students WHERE age >= 20 AND score > 80;
-- 必须同时满足 age>=20 且 score>80 的行才会被返回

-- OR：满足任意一个即可（并集）
SELECT * FROM students WHERE gender = 'M' OR score >= 90;
-- 性别是男，或者成绩≥90，满足一个就返回

-- NOT：取反
SELECT * FROM students WHERE NOT (gender = 'M');
-- 等价于 WHERE gender != 'M'
-- NOT 后面跟括号可以反转整个条件组合，比如 NOT (a AND b)

-- 组合使用时的优先级：NOT > AND > OR
-- 为了代码清晰，不确定优先级时加括号：
SELECT * FROM students WHERE (age >= 20 OR score > 90) AND gender = 'M';

-- ==================== BETWEEN ====================
-- BETWEEN x AND y：范围查询，等价于  值 >= x AND 值 <= y
-- 注意：BETWEEN 是包含两端边界的，相当于闭区间 [x, y]
SELECT * FROM students WHERE age BETWEEN 20 AND 25;
-- 等价于 WHERE age >= 20 AND age <= 25
-- 取 20,21,22,23,24,25 岁的所有人

-- NOT BETWEEN：不在范围内
SELECT * FROM students WHERE age NOT BETWEEN 20 AND 25;
-- 等价于 WHERE age < 20 OR age > 25

-- ==================== IN ====================
-- IN (值1, 值2, 值3, ...)：判断值是否在给定的列表中
SELECT * FROM students WHERE age IN (19, 20, 21);
-- 等价于 WHERE age = 19 OR age = 20 OR age = 21
-- IN 里可以写任何类型：整数、字符串、日期等
SELECT * FROM students WHERE name IN ('张三', '李四', '王五');

-- NOT IN：不在列表中
SELECT * FROM students WHERE gender NOT IN ('M');
-- 等价于 WHERE gender != 'M'

-- ==================== LIKE 模糊匹配 ====================
-- LIKE 配合通配符做模式匹配
--   %（百分号）：匹配零个或多个任意字符
--   _（下划线）：匹配刚好一个任意字符

-- '张%'：以"张"开头，后面可以是任意内容（零个或多个字符）
SELECT * FROM students WHERE name LIKE '张%';
-- 匹配：张三、张小明、张（只有张字也匹配，因为%可以匹配零个字符）

-- '张_'：以"张"开头，后面必须恰好有一个字符（即：姓张且总共两个字）
SELECT * FROM students WHERE name LIKE '张_';
-- 匹配：张三、张四、张a
-- 不匹配：张（只有1个字）、张小明（3个字）

-- '%三%'：字符串中任意位置包含"三"
SELECT * FROM students WHERE name LIKE '%三%';
-- 匹配：张三、三毛、一二三四、三

-- '%@qq%'：字符串中任意位置包含@qq
SELECT * FROM students WHERE email LIKE '%@qq%';
-- 匹配：zhangsan@qq.com、my-qq@163.com

-- ==================== ILIKE — PGSQL特有！ ====================
-- ILIKE 和 LIKE 语法一样，但不区分大小写（i = case-insensitive）
SELECT * FROM students WHERE name ILIKE 'zhang%';
-- 匹配：ZHANG三、zhang小明、Zhang小华
-- MySQL 没有 ILIKE，这是 PGSQL 独有的方便特性

-- ==================== 正则表达式 — PGSQL特有！ ====================
-- ~（波浪线）：正则匹配运算符，区分大小写
SELECT * FROM students WHERE name ~ '^张';
-- ^ 表示"以...开头"，name ~ '^张' 等价于 name LIKE '张%'

-- ~*：不区分大小写的正则匹配
SELECT * FROM students WHERE name ~* '^zhang';
-- 匹配：ZHANG三、zhang小明、Zhang小华

-- !~：不匹配正则（取反）
SELECT * FROM students WHERE name !~ '^张';
-- 所有 name 不以"张"开头的行

-- 几个常用正则：
-- name ~ '三$'          以"三"结尾
-- name ~ '^[张李]'      以"张"或"李"开头
-- name ~ '^\d'          以数字开头
-- name ~ '[0-9]'        包含数字

-- ==================== NULL 判断 ====================
-- NULL 在SQL中代表"未知值"，它不是0，不是空字符串，就是"不知道"
-- NULL 不能用来比大小，不能用 = 或 !=，必须用专门的 IS NULL / IS NOT NULL

SELECT * FROM students WHERE email IS NULL;
-- 查找 email 为空的记录

SELECT * FROM students WHERE email IS NOT NULL;
-- 查找 email 不为空的记录

-- 【常见错误】
-- WHERE email = NULL      -- 错误！什么也查不到，因为NULL不等于任何值（包括自身）
-- WHERE email != NULL     -- 错误！同样查不到
-- NULL = NULL             -- 结果是 NULL（不是TRUE也不是FALSE）
-- 正确写法：WHERE email IS NULL
```

### 3.3 ORDER BY 排序

```sql
-- 【基本排序】ORDER BY 列名 [ASC|DESC]
-- ASC  = ascending  = 升序（从小到大），默认值，可以不写
-- DESC = descending = 降序（从大到小）

SELECT * FROM students ORDER BY score DESC;
-- 按成绩从高到低排列（分数最高的在最上面）

SELECT * FROM students ORDER BY score ASC;
-- 按成绩从低到高排列，和 ORDER BY score 效果一样（ASC可省略）

-- 【多列排序】逗号分隔多个排序列，先按第一个排，相同的再按第二个排
SELECT * FROM students ORDER BY age ASC, score DESC;
-- 先按年龄从小到大排
-- 年龄相同的人，再按成绩从高到低排

-- 【NULLS FIRST / NULLS LAST】PGSQL特有！指定NULL排在哪
-- NULL 是什么？不知道的值，既然是"不知道"，那就没法比大小
-- 所以需要告诉数据库：NULL 应该排在最前面还是最后面

SELECT * FROM students ORDER BY score DESC NULLS LAST;
-- 成绩从高到低排列，NULL值排在最后（这是合理的：NULL成绩的人不应该排在最前面）

SELECT * FROM students ORDER BY score ASC NULLS FIRST;
-- 成绩从低到高排列，NULL值排在最前面

-- 如果不写 NULLS FIRST/LAST，默认行为：
--   ASC  时：NULLS LAST  （升序时NULL默认在最后）
--   DESC 时：NULLS FIRST （降序时NULL默认在最前）
```

### 3.4 LIMIT / OFFSET 分页

```sql
-- 【LIMIT】限制返回的行数
SELECT * FROM students ORDER BY score DESC LIMIT 5;
-- 取成绩最高的前5个人
-- 注意：LIMIT 通常和 ORDER BY 一起用，否则"前5条"没有意义（顺序不确定）

-- 【OFFSET】跳过前面N行，从第N+1行开始取
SELECT * FROM students ORDER BY score DESC LIMIT 5 OFFSET 3;
-- OFFSET 3：跳过前3条（第1,2,3名被跳过了）
-- LIMIT 5：取5条
-- 结果：返回第4名到第8名

-- 【通用分页公式】
-- 第 N 页的数据 = LIMIT pageSize OFFSET (N - 1) * pageSize
-- 例：每页10条（pageSize=10）

SELECT * FROM students ORDER BY id LIMIT 10 OFFSET 0;    -- 第1页（id 1~10）
SELECT * FROM students ORDER BY id LIMIT 10 OFFSET 10;   -- 第2页（id 11~20）
SELECT * FROM students ORDER BY id LIMIT 10 OFFSET 20;   -- 第3页（id 21~30）

-- 代码中：OFFSET = (page - 1) * pageSize
-- Java 示例：LIMIT 10 OFFSET ((page - 1) * 10)
```

### 3.5 聚合函数 + GROUP BY（分组聚合）

```sql
-- ==================== 聚合函数 — 把多行汇总成一个值 ====================

-- 【COUNT】统计行数，几种写法的区别很重要：
-- COUNT(*)：统计所有行，包括NULL值的行，只要整行存在就算
SELECT COUNT(*) AS 总人数 FROM students;
-- 结果：总共多少条数据

-- COUNT(列名)：统计该列不为NULL的行数，NULL的行被排除在外
SELECT COUNT(email) AS 有邮箱人数 FROM students;
-- 结果：有邮箱的人数（email为NULL的不算）
-- 关键区别：email为NULL的学生不会被 COUNT(email) 算入

-- COUNT(DISTINCT 列名)：去重后再统计
SELECT COUNT(DISTINCT gender) AS 性别种类 FROM students;
-- 结果：2（只有 M 和 F 两种），不是总人数
-- DISTINCT 先去重，COUNT 再统计

-- 【AVG】平均值：所有值加起来 ÷ 值的个数
-- 注意：自动忽略NULL值，NULL不计入分母
SELECT AVG(score) AS 平均分 FROM students;

-- 【MAX】最大值，【MIN】最小值
SELECT MAX(score) AS 最高分 FROM students;
SELECT MIN(score) AS 最低分 FROM students;

-- 【SUM】求和：所有值加起来
SELECT SUM(score) AS 总分 FROM students;

-- 几个聚合函数可以同时使用：
SELECT COUNT(*) AS 总人数,
       AVG(score) AS 平均分,
       MAX(score) AS 最高分,
       MIN(score) AS 最低分,
       SUM(score) AS 总分
FROM students;

-- ==================== GROUP BY 分组 — 按某一列的值分组 ====================
-- GROUP BY 把相同值的行放在一组，然后对每组应用聚合函数
-- 核心规则：SELECT 中的非聚合列必须出现在 GROUP BY 中

SELECT gender,                     -- 分组依据列，可以出现在SELECT中
       COUNT(*)    AS 人数,        -- 每组有多少人
       AVG(score)  AS 平均分,      -- 每组的平均分
       MAX(score)  AS 最高分,      -- 每组的最高分
       MIN(score)  AS 最低分       -- 每组的最低分
FROM students
GROUP BY gender;
-- 返回2行：M组一行，F组一行，带各组的统计数字

-- ==================== HAVING — 过滤分组后的结果 ====================
-- WHERE 在 GROUP BY 之前过滤行，HAVING 在 GROUP BY 之后过滤组
-- 这是最容易搞混的概念之一，务必理解：

-- 例：按性别分组，只保留平均分 > 80 的组
SELECT gender, COUNT(*) AS 人数, AVG(score) AS 平均分
FROM students
GROUP BY gender
HAVING AVG(score) > 80;
-- 执行过程：
--   ① FROM students：拿整张表
--   ② GROUP BY gender：按性别分两组
--   ③ 对每组算 AVG(score)
--   ④ HAVING AVG(score) > 80：平均分≤80的组被丢弃
--   ⑤ SELECT：返回最终结果

-- 【聚合列不能放WHERE中】
-- 错误示例：WHERE AVG(score) > 80        -- 报错！WHERE不能包含聚合函数
-- 正确做法：用 HAVING，因为HAVING在分组后才判断

-- ==================== SQL 完整执行顺序（非常重要！） ====================
-- 这不是写SQL的顺序，而是数据库内部执行的顺序：
--   FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

SELECT gender, AVG(score) AS avg_score              -- ⑥ SELECT：选出最终要显示的列
FROM students                                        -- ① FROM：确定要查哪张表
WHERE age >= 20                                      -- ② WHERE：先对原始行做筛选（年龄≥20）
GROUP BY gender                                      -- ③ GROUP BY：按性别分组
HAVING AVG(score) > 80                               -- ④ HAVING：对分组结果筛选（平均分>80）
ORDER BY avg_score DESC                              -- ⑤ ORDER BY：对结果排序
LIMIT 5;                                             -- ⑦ LIMIT：取前5条

-- 理解执行顺序的意义：
--   1. WHERE 里不能使用 SELECT 中的别名（因为WHERE先于SELECT执行）
--   2. HAVING 里可以用聚合函数（因为HAVING在GROUP BY之后）
--   3. ORDER BY 里可以用 SELECT 中的别名（因为ORDER BY在SELECT之后）
```

### 3.6 CASE WHEN — 条件表达式

```sql
-- 【CASE WHEN 的两种写法】

-- 写法一：搜索 CASE（基于条件判断，最常用）
-- 从上到下依次判断 WHEN 条件，匹配到第一个为 TRUE 的就返回 THEN 后面的值
-- 都不匹配则返回 ELSE 后面的值，没有 ELSE 则返回 NULL
SELECT name, score,
    CASE
        WHEN score >= 90 THEN '优秀'    -- 第1个判断：≥90 → 优秀
        WHEN score >= 80 THEN '良好'    -- 第2个判断：≥80 → 良好（此时一定<90）
        WHEN score >= 60 THEN '及格'    -- 第3个判断：≥60 → 及格（此时一定<80）
        ELSE '不及格'                   -- 以上都不满足 → 不及格
    END AS 等级                          -- CASE 必须以 END 结束，AS 取别名
FROM students;

-- 注意：WHEN 条件的顺序很重要！如果把 >=60 放在最前面，之后的 >=80 永远不会被执行
-- 因为 ≥90 的数据也满足 ≥60，会先被"及格"抢走

-- 写法二：简单 CASE（基于值匹配）
-- 括号里写要判断的列，WHEN 后面写具体的值
SELECT name, gender,
    CASE gender
        WHEN 'M' THEN '男'              -- 如果 gender = 'M' → 返回 '男'
        WHEN 'F' THEN '女'              -- 如果 gender = 'F' → 返回 '女'
        ELSE '未知'                      -- 既不是 M 也不是 F
    END AS 性别中文
FROM students;
-- 简单写法只适合"="判断，不能做 > < 等复杂条件
```
> PGSQL中 "!= NULL" 永远不成立，必须用 "IS NULL"。NULL 代表未知，不等于任何值，甚至不等于 NULL。

### 3.7 综合查询练习

```sql
-- 【练习一：男生中成绩前3名】
-- 把 WHERE、ORDER BY、LIMIT 组合起来
SELECT name, age, score
FROM students
WHERE gender = 'M'          -- ① 先过滤：只要男生
ORDER BY score DESC         -- ② 再排序：成绩从高到低
LIMIT 3;                    -- ③ 只取前3
-- 结果：男生中成绩最好的3个人

-- 【练习二：统计各年龄段的平均分，只显示人数≥2的】
SELECT age, COUNT(*) AS 人数, ROUND(AVG(score), 1) AS 平均分
-- ROUND(值, 1)：四舍五入保留1位小数，让平均分更好看
FROM students
GROUP BY age                -- 按年龄分组
HAVING COUNT(*) >= 2        -- 只保留人数≥2的年龄（过滤掉"独苗"）
ORDER BY 平均分 DESC;       -- 按平均分降序，这里直接用了SELECT中的别名（因为ORDER BY在SELECT之后）

-- 【练习三：给每人标注成绩等级，但只显示及格的】
SELECT name, score,
    CASE
        WHEN score >= 90 THEN '优秀'
        WHEN score >= 80 THEN '良好'
        WHEN score >= 60 THEN '及格'
        ELSE '不及格'
    END AS 等级
FROM students
WHERE score >= 60            -- 只取及格的（不及格的直接过滤掉）
ORDER BY score DESC;         -- 成绩降序排列
-- 虽然 CASE 中有 '不及格'，但因为 WHERE score >= 60，结果中不会有不及格的人
```

---

## 四、UPDATE — 更新数据

```sql
-- ==================== 基本更新 ====================

-- 【更新单列】SET 列名 = 新值 WHERE 条件
UPDATE students SET age = 23 WHERE name = '张三';
-- 找到 name = '张三' 的行，把 age 改为 23
-- WHERE 条件很重要！没有它会把所有人的 age 都改成 23

-- 【更新多列】多个 SET 用逗号分隔
UPDATE students
SET age = 24, score = 95, email = 'new_email@qq.com'
WHERE name = '张三';
-- 一次更新三个列，效率高于三次单独更新

-- ==================== 批量更新（危险但有用） ====================

-- 【不写 WHERE = 更新所有行】危险操作！
UPDATE students SET score = score + 5;
-- 每个人的成绩都加5分
-- 建议：先在事务中执行（BEGIN; ... 确认没问题再 COMMIT;）
-- 注意：SET score = score + 5 中，右边的 score 是当前行的旧值

-- ==================== 基于子查询更新 ====================

-- 【用子查询的结果来决定更新哪些行】
UPDATE students
SET score = score * 1.1         -- 成绩上浮10%
WHERE id IN (
    SELECT id FROM students WHERE score < 60
);
-- ① 子查询：找出所有 score < 60 的学生的 id
-- ② 外层UPDATE：id 在子查询结果中的行，score 乘以 1.1
-- 适用场景：不及格的人加10%的分数（调分）

-- ==================== RETURNING — 更新后立即返回数据 ====================

-- 【和INSERT一样，UPDATE也可以 RETURNING】
UPDATE students
SET score = 100
WHERE name = '张三'
RETURNING id, name, score, age;
-- 返回被更新行的 id, name, score, age
-- 可以确认到底更新了哪些行，以及更新后的值是什么
```

---

## 五、DELETE — 删除数据

```sql
-- ==================== 基本删除 ====================

-- 【删除满足条件的行】
DELETE FROM students WHERE name = '张三';
-- 只删除 name = '张三' 的那（几）行

DELETE FROM students WHERE score < 60;
-- 删除所有成绩不及格的学生

DELETE FROM students WHERE age < 18 OR age > 30;
-- 删除年龄不在 18~30 范围的

-- ==================== 危险操作 ====================

-- 【不写 WHERE = 删除所有数据！】
DELETE FROM students;
-- 逐行删除表中所有数据，一行一行删，会触发触发器
-- 好处：可以回滚（在事务中），删除后还能后悔

TRUNCATE TABLE students;
-- 瞬间清空整张表，不逐行处理，不触发触发器
-- 坏处：不能回滚（PGSQL 中 TRUNCATE 不可回滚），删了就真没了
-- 速度对比：TRUNCATE >> DELETE FROM

-- 如何选择：
--   确认不要数据了 → TRUNCATE（快）
--   可能还要反悔 → BEGIN; DELETE FROM; 检查无误后 COMMIT;

-- ==================== 基于子查询删除 ====================

DELETE FROM students
WHERE id IN (
    SELECT id FROM students ORDER BY score ASC LIMIT 3
);
-- ① 子查询：按成绩升序（最低分排最前面）取前3条，拿到3个id
-- ② 外层DELETE：删除这3个id对应的行
-- 结果：删除了成绩最低的3个学生

-- ==================== RETURNING — 删除后返回被删的数据 ====================

DELETE FROM students
WHERE score < 60
RETURNING id, name, score;
-- 删除不及格的学生，同时返回这些学生的 id, name, score
-- 实用场景：删掉异常数据的同时，把被删的内容记录下来留档
```

---

## 六、今日练习清单

> 每个练习建议先自己写，再对照答案。边写边理解，不要只复制粘贴。

- [ ] **建表**：创建一张 `employees` 表，包含以下字段：
  - `id`（自增主键）
  - `name`（姓名，不能为空，最长50字符）
  - `department`（部门，字符串）
  - `salary`（薪资，精确小数，默认值 5000）
  - `hire_date`（入职日期，默认当天）

- [ ] **插入数据**：向 `employees` 表中插入 10 条员工数据（不同部门、不同薪资）

- [ ] **WHERE 练习**：查出所有：
  - 薪资大于 8000 的员工
  - 不属于"技术部"的员工
  - 姓名以"王"开头的员工
  - 没有填写部门的员工（IS NULL）

- [ ] **排序+分页**：按部门分组排序，做分页查询（每页3条），分别查第1页和第2页

- [ ] **聚合统计**：统计每个部门的员工人数和平均薪资，只显示平均薪资 > 7000 的部门

- [ ] **CASE WHEN**：给每个员工标注薪资等级（高/中/低）

- [ ] **更新操作**：给"技术部"的所有员工涨薪 10%，并用 RETURNING 返回更新结果

- [ ] **删除操作**：删除薪资最低的 2 个人，并返回被删除的数据

- [ ] **UPSERT**：尝试插入一条 id=1 的员工，ON CONFLICT 时更新其薪资

- [ ] **综合查询**：写一个查询，显示各部门中薪资最高的员工姓名和薪资
