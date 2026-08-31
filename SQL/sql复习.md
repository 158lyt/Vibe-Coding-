# SQL

## 基础

先use，指定哪个数据库
或者create a database 创造数据库
### select

select * from 表格名称
**where**
可以用上in(数值,数值)、between、and、or、not
**IS NULL/NOT NULL**
**DISTINCT**-去除重复数据
**LIKE/REGEX** 指定格式数据
_表示一个字符
%表示任意长度字符
**ORDER BY xxx**根据xxx排列升序，
```sql
ORDER BY S1,S2 DESC;-- 先按照S1升序排列，再按照S2降序排列
```
**LIMIT 数值** 查询指定行数（limit 3）查询三行符合条件的数据
**AS** 列 AS 变量名，为某一列舍为某变量
### 连接
**本质是将两个表结合生成一个新的表**
#### 内连接（INNER JOIN）
`SELECT A.A1,B.B1 from A INNER JOIN B on A.A2 = B.B2;`
将通过A的A2和B的B2相连接，将A和B相连，查询A的A1和B
的B1.
如果后面加一个AS，就可以把这个表看作一个新的表。
`SELECT 表1.列, 表2.列 FROM 表1 INNER JOIN 表2 ON 表1.关联列 = 表2.关联列;`
如果在不同数据库，也可以通过数据库.表格的方式连接
*INNER可以省略*
**复合连接**
就是在on里多加几个条件（像where那样）
**自然连接 NATURAL JOIN**
不加条件，让系统自己看着办
**交叉连接 CROSS JOIN**
不加条件，让A的每个条键和B的每个条件连接
#### 外连接（OUTER JOIN）
**左连接 LEFT JOIN**
左表的全部内容加上右表中符合条件的内容。
**右连接 RIGHT JOIN**
右表的全部内容加上左表中符合条件的内容。
（一般都写左连接）
#### 多表连接
在单表连接基础上，多加个JOIN ON，让A表先连接B表，再连接C表
**多表内连接**
```sql
SELECT
	  p.client_id,
    p.amount,
    p.invoice_id,
    c.name,
    pm.name AS way
FROM payments p #这里选的是关键表，其他的表都与它逐个进行连接
JOIN clients c #先连接一张表
	ON p.client_id = c.client_id
JOIN payment_methods pm #再连接一张表
	ON p.payment_method = pm.payment_method_id
```
**多表外连接**
```sql
SELECT 
	  o.order_date,
    o.order_id,
    c.first_name,
    s.name AS shipper,
    os.name AS status
FROM orders o
LEFT JOIN customers c
	ON o.customer_id = c.customer_id
LEFT JOIN shippers s
	ON o.shipper_id = s.shipper_id
LEFT JOIN order_statuses os
	ON o.status = os.order_status_id
```
**USING**
如果条件中两个表的列名相同
`SELECT * FROM A INNER JOIN B ON A.ID = B.ID;`
就可以等价为
`SELECT * FROM A INNER JOIN B USING (ID);`

**UNION**
将两个连接出来的结果相加
```sql
-- 语法超级简单：中间用 UNION 隔开两个 SELECT
SELECT 列1, 列2 FROM A
UNION
SELECT 列1, 列2 FROM B;
```
```sql
SELECT 
	customer_id,
    first_name,
    points,
    'Bronze' AS type
FROM customers
WHERE points <= 2000
UNION
SELECT 
	customer_id,
    first_name,
    points,
    'Silver' AS type
FROM customers
WHERE points > 2000 AND points <= 3000
UNION
SELECT 
	customer_id,
    first_name,
    points,
    'Gold' AS type
FROM customers
WHERE points > 3000
```

- **列的数量必须完全一样**：第一个 SELECT 选了 3 列，第二个也必须选 3 列。
- **列的数据类型必须兼容**：第一列是数字，第二个第一列也得是数字或能转成数字的。
- **列名由第一个 SELECT 决定**：哪怕第二个 SELECT 里的列名叫别的，最终结果表的表头，都用第一个查询的列名。

**WHERE和ON的区别**
1. **where**形容的是当前表格或者结果表格，**on**形容的形容的是两张表（或结果集）之间的配对规则

#### 子查询

因为select返回的是一个表格，就可以在返回的这个表格基础上继续查询
在from后加上括号

### 插入数据
`INSERT INTO 表格 列,列,列` 表示仅再这几列插入数据

### 创建表格
create tabel xxx;

### 更新行数据
 update 表格 set 原数据 = 改后数据
 如果要更新多行，要取消“safe edit”模式，否则只能更新一行

#### 删除行
 delete from 表格 
 本质和select一样，记得加限制语句（where）
### 函数
#### 聚合函数
MAX(A1) FROM A，返回A中最大的A1
MIN(A1)
AVG()
SUM()
COUNT()
含义类似
#### 数字函数
ABS返回绝对值
CETL返回大于等于该数值的最小整数
FLOOR返回小于等于该数的最大整数
ROUND(VALUE,1)四舍五入到1位小数
#### 窗口函数
RANK() OVER (PARTUTUIN BY city ORDER BY points DEXS)
在原来基础上加上一条通过city划分的根据points逆序排列的数据
**几个排序的区别：**
![alt text](image-1.png)
### ALTER
表示对表格进行操作
`alter 表格 动作 数据  `
#### 添加数据ADD
`alter 表格 add 字段名字 类型  `
#### 修改数据MODIFY
`alter 表格 modify 字段名字 新类型  `
`alter 表格 add 旧字段名字 新字段名字 类型  `
#### 删除数据DROP
`alter 表格 drop 字段名字   `
## 补充学习
```sql
-- 更为常用的条件语句
CASE WHEN （） THEN
WHEN （） THEN
ELSE （） ;
```
```sql
-- 如果是该列数据是空值，就替换为V2值
IFNULL( lie,V2);
```
分组查询
```sql
GROUP BY(HAVING 条件)
```

## PLUS
### 外键

#### 物理外键
`Foreign key`
主要结构：
[constraint]   [外键名称]  foreign  key (外键字段名)   references   主表 (主表列名) 

修改为外键
`alter table emp  add  constraint  fk_dept_id  foreign key (dept_id)  references  dept(id);`
在原来`alter`的基础上加上`constraint 外键名称 foreign 字段名 references 主表列名`
添加外键后，删除主键的时候，如果没有删除这个主键关联的键，主键就不让删除

#### 逻辑外键


### 一对一

简化表格，将内容分为简化版本和详细版，在点击简化版的时候会跳转详细版本

步骤：
需要在一个表中添加一个字段作为主键

在任意一方加入外键，关联另外一方的主键，并且设置外键为唯一的(UNIQUE)

### 多对多

新建一个中间表，关联两个表的联系

### 多表查询

#### 内连接
查询A、B交集的数据
**显示内连接**


#### 外连接
左外连接：左加右表符合条件数据
右外连接：右表+左表符合条件数据