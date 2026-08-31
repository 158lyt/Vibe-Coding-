# Day 2：数据类型、约束与索引

---

## 一、常见约束（Constraint）

约束用于限制表中的数据，保证数据完整性和一致性。

### 1.1 约束总览

| 约束 | 说明 | 示例 |
|------|------|------|
| `NOT NULL` | 不能为空 | `name VARCHAR(50) NOT NULL` |
| `UNIQUE` | 值唯一，不能重复 | `email VARCHAR(100) UNIQUE` |
| `PRIMARY KEY` | 主键（NOT NULL + UNIQUE） | `id SERIAL PRIMARY KEY` |
| `FOREIGN KEY` | 外键，引用另一张表 | `dept_id INT REFERENCES dept(id)` |
| `CHECK` | 自定义检查条件 | `CHECK (age >= 0 AND age <= 120)` |
| `DEFAULT` | 默认值 | `created_at TIMESTAMP DEFAULT NOW()` |

### 1.2 约束的两种写法

```sql
-- 方式一：列级约束（写在列后面）
CREATE TABLE products (
    id       SERIAL PRIMARY KEY,                                    -- 主键
    name     VARCHAR(100) NOT NULL,                                 -- 非空
    sku      VARCHAR(50) UNIQUE,                                    -- 唯一
    price    DECIMAL(10,2) NOT NULL CHECK (price > 0),              -- 检查
    stock    INT DEFAULT 0,                                         -- 默认值
    category_id INT REFERENCES categories(id)                       -- 外键
);

-- 方式二：表级约束（写在所有列之后，可以命名约束）
CREATE TABLE products (
    id            SERIAL,
    name          VARCHAR(100) NOT NULL,
    sku           VARCHAR(50),
    price         DECIMAL(10,2) NOT NULL,
    stock         INT DEFAULT 0,
    category_id   INT,

    -- 表级约束
    CONSTRAINT pk_products     PRIMARY KEY (id),
    CONSTRAINT uq_products_sku UNIQUE (sku),
    CONSTRAINT ck_price_positive CHECK (price > 0),
    CONSTRAINT fk_category     FOREIGN KEY (category_id) REFERENCES categories(id)
);
```

### 1.3 CHECK 约束详解

```sql
-- 单列 CHECK
CREATE TABLE employees (
    id     SERIAL PRIMARY KEY,
    name   VARCHAR(50),
    age    INT CHECK (age >= 18 AND age <= 65),
    salary DECIMAL(10,2) CHECK (salary > 0)
);

-- 跨列 CHECK（表级约束）
CREATE TABLE events (
    id        SERIAL PRIMARY KEY,
    start_date DATE,
    end_date   DATE,
    CONSTRAINT ck_date_range CHECK (end_date > start_date)
);

-- 正则 CHECK
CREATE TABLE users (
    id    SERIAL PRIMARY KEY,
    email VARCHAR(100) CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    phone VARCHAR(20)  CHECK (phone ~ '^1[3-9]\d{9}$')
);
```

---

## 二、外键与表关联

### 2.1 创建外键关联

```sql
-- 父表
CREATE TABLE departments (
    id   SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

-- 子表（引用父表）
CREATE TABLE employees (
    id     SERIAL PRIMARY KEY,
    name   VARCHAR(50),
    dept_id INT REFERENCES departments(id)    -- 外键
);

-- 或者表级外键约束
CREATE TABLE employees (
    id       SERIAL PRIMARY KEY,
    name     VARCHAR(50),
    dept_id  INT,
    FOREIGN KEY (dept_id) REFERENCES departments(id)
);
```

### 2.2 外键删除/更新行为

```sql
CREATE TABLE employees (
    id       SERIAL PRIMARY KEY,
    name     VARCHAR(50),
    dept_id  INT REFERENCES departments(id)
        ON DELETE CASCADE      -- 父表删除时，子表也跟着删
        ON UPDATE CASCADE      -- 父表更新时，子表也跟着更新
);

-- 其他选项：
-- ON DELETE SET NULL    父表删除时，子表外键设为NULL
-- ON DELETE SET DEFAULT 父表删除时，子表外键设为默认值
-- ON DELETE RESTRICT    有子表数据时，禁止删除父表（默认行为）
-- ON DELETE NO ACTION   同RESTRICT，但检查时机不同
```

### 2.3 自引用外键

```sql
-- 员工-上级关系（树形结构）
CREATE TABLE employees (
    id         SERIAL PRIMARY KEY,
    name       VARCHAR(50),
    manager_id INT REFERENCES employees(id)  -- 外键引用同一张表
);

INSERT INTO employees (name, manager_id) VALUES ('CEO', NULL);
INSERT INTO employees (name, manager_id) VALUES ('CTO', 1);
INSERT INTO employees (name, manager_id) VALUES ('工程师', 2);
```

---

## 三、索引（Index）

索引类似书的目录，加速查询但会减慢写入速度。

### 3.1 基本索引操作

```sql
-- 创建索引
CREATE INDEX idx_students_name ON students(name);
CREATE INDEX idx_students_age_score ON students(age, score);  -- 复合索引（联合索引）

-- 唯一索引（同时保证唯一性）
CREATE UNIQUE INDEX idx_students_email ON students(email);

-- 查看表上所有索引
\di
SELECT indexname FROM pg_indexes WHERE tablename = 'students';

-- 删除索引
DROP INDEX idx_students_name;
DROP INDEX IF EXISTS idx_students_name;
```

### 3.2 索引类型

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| `BTREE`（默认） | B树索引 | 等值查询、范围查询、排序 |
| `HASH` | 哈希索引 | 仅等值查询（=） |
| `GIN` | 倒排索引 | 数组、JSONB、全文搜索 |
| `GiST` | 通用搜索树 | 全文搜索、几何数据 |
| `BRIN` | 块范围索引 | 非常大的表，数据按物理顺序排列 |

```sql
-- 指定索引类型
CREATE INDEX idx_students_name_hash ON students USING HASH (name);  -- 哈希索引
CREATE INDEX idx_docs_content ON docs USING GIN (to_tsvector('english', content));  -- 全文索引

-- JSONB 索引
CREATE INDEX idx_data ON users USING GIN (data);           -- 对JSONB列创建GIN索引
```

### 3.3 部分索引与表达式索引

```sql
-- 部分索引（只对满足条件的行创建索引，节省空间）
CREATE INDEX idx_active_users ON users(email) WHERE is_active = true;

-- 表达式索引（对表达式结果建索引）
CREATE INDEX idx_users_lower_email ON users(LOWER(email));

-- 使用表达式索引的查询
SELECT * FROM users WHERE LOWER(email) = 'test@qq.com';
```

### 3.4 索引分析

```sql
-- 查看查询是否使用索引
EXPLAIN ANALYZE SELECT * FROM students WHERE name = '张三';

-- 查看表大小和索引大小
SELECT pg_size_pretty(pg_total_relation_size('students')) AS 表总大小,
       pg_size_pretty(pg_relation_size('students'))       AS 数据大小,
       pg_size_pretty(pg_indexes_size('students'))        AS 索引大小;
```

### 3.5 索引使用原则

- 经常在 WHERE、JOIN、ORDER BY 中使用的列 → 建索引
- 不要在小表上建索引
- 不要给频繁更新的列建过多索引
- 高基数列（值种类多）索引效果好；性别这种低基数列效果差
- 复合索引遵循**最左前缀**原则

---

## 四、今日练习清单

- [ ] 创建 departments 和 employees 两张表，建立主外键关联
- [ ] 使用 CHECK 约束限制 age 范围（18-65）和 salary > 0
- [ ] 测试外键的 CASCADE、SET NULL 行为
- [ ] 创建自引用外键（员工-经理层级）
- [ ] 在经常查询的列上创建索引
- [ ] 使用 EXPLAIN ANALYZE 查看索引效果
- [ ] 创建一个部分索引和一个表达式索引
