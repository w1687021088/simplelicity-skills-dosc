# DCL

访问权限和安全级别，以及创建用户；

``` mysql
/*
  分配用户:
    create:创建
    user:用户
    'user1'@'localhost' : 用户名以及可以访问的主机地址
    IDENTIFIED BY '123' : 分配密码
    
    %:可以在任意远程主机上登录
*/
-- user1用户只能在localhost这个IP登录mysql服务器
CREATE USER 'user1'@'localhost' IDENTIFIED BY '123';
-- user2用户可以在任何电脑上登录mysql服务器
CREATE USER 'user2'@'%' IDENTIFIED BY '123';


/*
   grant:分配权限关键字
   grant后面跟的就是具体的操作权限:select insert update等,如果分配所有权限就写ALL
   
   on:后面跟的是数据库名字 -> 指定啥数据库那么用此用户登录就只能看到哪个数据库名字
   
   `220706_mysql03`.* -> 指定库中所有的表 * 代表所有,如果想要看到所有的库以及所有的表我们就写*.*
   
   to:指明此权限要给的用户
*/
-- 给用户1分配权限
GRANT SELECT ON `bj20260108_3`.* TO 'user1'@'localhost';

-- 给用户2分配权限
GRANT ALL ON *.* TO 'user2'@'%';

/*
  drop:删除用户关键字
*/
DROP USER 'user2'@'%';
DROP USER 'user1'@'localhost';
```





# DDL

DDL 定义数据库，表，列等；关键字：create、alter、drop；

创建数据库

``` mysql
CREATE DATABASE `数据库名`;
```

查看全部数据库

``` java
SHOW DATABASES;
```

删除库

``` mysql
DROP DATABASE `库名`;
```

切换数据库

``` mysql
USE `库名`;
```

创建表

``` mysql
-- 创建表
CREATE TABLE `user` (
	id INT, -- id
	name VARCHAR(50), -- 名称
	age INT -- 年龄
)
```

查看表

``` mysql
DESC `user`;
```

查看表接口

``` mysql
DESC TABLE `user`;
```

删除表

``` mysql
DROP TABLE `user`;
```

修改表名

``` mysql
RENAME TABLE `旧表名` TO `新表名`;
```

**修改表结构-添加列**

``` mysql
-- 修改表结构
ALTER TABLE `表名` ADD `新增列名` 新增列类型;
```

**修改表结构-修改数据类型**

``` mysql
-- 修改表结构数据类型
ALTER TABLE `表名` MODIFY `列名` 修改列类型;
```

**修改表结构-修改列名**

``` mysql
-- 修改表结构列表
ALTER TABLE `表名` CHANGE `旧列名` `新列名` 列类型;
```

**修改表结构-删除列**

``` mysql
-- 修改表删除列
ALTER TABLE `表名` DROP `列名`;
```

## 约束

约束是对指定列的数据进行约束；

### **主键**

1. 一张表中必须要有一个主键（不是强制性要求，但是必须有）;
2. 主键中的数据不能重复；
3. 主键中的数据不能是 null；

``` mysql
-- 创建表结构时设置
CREATE TABLE 表名 (
	id int primary key,
  name varchar(50)
);


-- constraint 区域
CREATE TABLE 表名 (
	id int,
  name varchar(50),
  PRIMARY KEY(id)
);

-- 通过更新列的方式
ALTER TABLE 表名 ADD PRIMARY KEY(id);
-- 删除主键
ALTER TABLE 表名 DROP PRIMARY KEY;
```

###  **联合主键**

特点：

1. 不局限于一列数据，可以多列数据组合；
2. 组合体必须是唯一；

``` mysql
CREATE TABLE 表名 (
	列名1 INT,
	列名2 VARCHAR(10),
	列名3 VARCHAR(50),
	PRIMARY KEY(列名1, 列名2) -- 代表 组合体必须是唯一
);
```

###  **递增**

特点：

1. 整数类型，每次插入自动递增一位数；
2. 删除数据后，下一次的编号顺序不会是删除的位置，只会递增；
3. 一般主键 id 和递增约束使用；
4. 如果需要顺序化序号，需要摧毁表结构；

``` mysql
CREATE TABLE `表名` (
	id INT PRIMARY KEY AUTO_INCREMENT, -- 递增
);

-- 摧毁表结构，可以重置表的递增顺序
TRUNCATE `表名`;
```

### **非空**

特点：

1. 设置非空后，字段不允许为空；

``` mysql
CREATE TABLE `表名` (
	id INT NOT NULL, -- 非空
);
```

### **唯一**

特点：

1. 字段必须唯一；

``` mysql
CREATE TABLE `表名` (
	id INT UNIQUE, -- 非空
);
```



# DML

DML 增删改；关键字：insert、delete、update；

**插入**

``` mysql
INSERT INTO `表名` (列名1, 列名2, 列名3) VALUES (值1, 值2, 值3);

-- 或者不指定列名，那么值就必须覆盖所有列；，如果列有 3 个，那么值必须 3 个；
INSERT INTO `表名` VALUES (值1, 值2, 值3);

-- 批量添加
INSERT INTO `表名` (列名1, 列名2, 列名3) VALUES (值1, 值2, 值3), (值1, 值2, 值3), (值1, 值2, 值3), ...;
```

**删除**

``` mysql
-- 清空数据
DELETE FROM `表名`;

-- 条件判断
DELETE FROM `表名` WHERE 条件;
```

**更新**

``` mysql
UPDATE `表名` SET `需要更新的列名` = '更新值' WHERE 条件;
```



# DQL

DQL 查询；关键字：select、from，where；

书写顺序

``` mysql
select -> from -> where -> group by -> having -> order by
```

执行顺序

``` mysql
from -> where -> group by -> having -> select -> order by
```

先定位表，再用条件去查，查询结构再针对该结果进行排序；

## 简单查询

查询全部数据

``` mysql
SELECT * from 表名;
```

查询指定的列

``` mysql
SELECT 列名, 列名 from 表名;
```

去重

``` mysql
-- distinct 去重，金额去重
SELECT DISTINCT(price), 列名 FROM 表名;
```

别名

``` mysql
-- 给列中数据做计算，并且可以赋别名
SELECT 列名, 列名 + 100 `列别名` FROM 表名;

-- 表别名
SELECT 列名, 列名 FROM `表名` `表别名`;
```

## WHERE-条件查询

``` mysql
-- 区间查询：BETWEEN and 区间 600 - 100 的区间，等价于 >= AND <=，优先用 逻辑运行符
SELECT * FROM `products` WHERE price BETWEEN 600 AND 1000;
SELECT * FROM `products` WHERE price >= 600 AND price <= 1000;
-- in 显示在 in 列表的值，等价于 price = 40 or price = 650 or price = 800
SELECT * FROM `products` WHERE price IN(40, 650, 800);


-- 模糊查询：匹配结尾
SELECT * FROM `products` WHERE `name` LIKE '%1';
-- 模糊查询：匹配开头
SELECT * FROM `products` WHERE `name` LIKE '张%';
-- 模糊查询：查询某个字符 _ 代表一个字符；比如查询第二个字是“哈”；
 LIKE '_哈%';
-- 模糊查询：包含；
SELECT * FROM `products` WHERE `name` LIKE '%张%';


-- 空数据查询
SELECT * FROM `products` WHERE `desc` IS NULL;
-- 非空查询
SELECT * FROM `products` WHERE `desc` IS NOT NULL;

-- 逻辑运行符 与 and 或 or 非 not
SELECT * FROM `products` WHERE price >= 600 AND price <= 1000;
SELECT * FROM `products` WHERE price = 800 OR price = 40;
SELECT * FROM `products` WHERE NOT(price < 1000);
```

## ORDER BY-排序查询

``` mysql
-- ASC 升序默认
ORDER BY `列名` ASC;
-- DESC 降序
ORDER BY `列名` DESC;

-- 按价格排序默认升序
SELECT * FROM `products` ORDER BY `price`;
SELECT * FROM `products` ORDER BY `price` ASC; -- 可以不写 ASC 默认升序

SELECT * FROM `products` ORDER BY `price` DESC; -- 降序
```

## 聚合查询

``` mysql
关键字：用到的是聚合函数
select 聚合函数() from 表名 where 条件；

count(列名 或者 *) 统计一共多少条数据 , 如果指定列名的话，不包含统计 null；
sum(列名) 总和
avg(列名) 平均
max(列名) 最大值
min(列名) 最小值


-- 总数
SELECT COUNT(*) FROM products where 条件;
-- 总和
SELECT SUM(price) FROM products where 条件;
-- 平均值
SELECT AVG(price) FROM products where 条件;
--最大值
SELECT MAX(price) FROM products where 条件;
--最小值
SELECT MIN(price) FROM products where 条件;

```

## 分组查询

``` mysql
-- 分组查询，一行代表一组，查询一个列，有去重的功能
SELECT `name` FROM products GROUP BY `name`;
-- 按 name 分组，其他的字段想办法压缩合并
SELECT `name`, SUM(`price`) AS `sortPrice` FROM products GROUP BY `name`;


-- 分组查询，排序
SELECT `name`, SUM(`price`) AS `sortPrice` FROM products GROUP BY `name` ORDER BY `sortPrice` DESC;

-- 如果分组之后需要做条件判断需要加 having 而不是 where
-- having 执行在分组之后
SELECT `name`, SUM(`price`) AS `newprice` FROM `products` GROUP BY `name` HAVING `newprice` >= 88 ORDER BY `newprice`;
```

## 分页查询

``` mysql
-- 分页， m 每页起始位置， 从 0开始， n 每页显示条数， 
SELECT * FROM products LIMIT 0, 5;
```

## 备份与还原

``` shell
# mysqldump -u用户名 -p 密码 数据库名 > 备份的路径

mysqldump -uroot -p domesql01 > /Users/zhangjiewu/Desktop/02.sql

# 还原
mysql -uroot -p domesql01 < /Users/zhangjiewu/Desktop/02.sql
```

## 交叉查询

``` mysql
-- 交叉查询
SELECT * FROM category, products;

-- 需要防止笛卡尔乘积
SELECT * FROM category, products WHERE category.`cid` = products.`category_id`;

-- 内连接查询-两张表交集 -显式  
SELECT * FROM category AS c JOIN products AS p  ON c.`cid` = p.`category_id`;
-- 内连接查询 - 两张表交集 -显式 加条件， WHERE 也可以 AND
SELECT * FROM category AS c JOIN products AS p  ON c.`cid` = p.`category_id` WHERE c.`cid` = 'c003';
SELECT * FROM category AS c JOIN products AS p  ON c.`cid` = p.`category_id` WHERE c.`cid` = 'c003' OR c.`cid` = 'c001';

-- 内连接查询-两张表交集 -隐式  
SELECT
	*
FROM
	category AS c,
	products AS p
WHERE
	c.`cid` = p.`category_id` AND c.`cid` = 'c003';
	
-- 外链接
-- 外链接-两张表交集并包含左表 左外连接
SELECT * FROM `category` AS c LEFT JOIN `products` AS p ON c.`cid` = p.`category_id`;
	
-- 外链接-两张表交集并包含右表 右外连接
SELECT * FROM `category` AS c RIGHT JOIN `products` AS p ON c.`cid` = p.`category_id`;


-- 全外链接 -- 包含交集以及左表和右表
SELECT
	*
FROM
	`category` AS c
	LEFT JOIN products AS p ON c.`cid` = p.`category_id` UNION
SELECT
	*
FROM
	`category` AS c
	RIGHT JOIN products AS p ON c.`cid` = p.`category_id`;
	
-- 内连接用于“严格关联”，左连接用于“保留主表、补全可选信息、找缺失、做零值统计”
```

## 子查询

``` mysql
SELECT * FROM products WHERE category_id = (SELECT cid FROM category WHERE cname = '化妆品');

SELECT*FROM `products` WHERE `category_id` IN (
SELECT `cid` FROM `category` WHERE `cname`='化妆品' OR `cname`='家电');
-- 或者
SELECT*FROM `products` WHERE `category_id` IN (
SELECT `cid` FROM `category` WHERE `cname` IN ('化妆品','家电'));

-- 子查询作为伪表使用
SELECT
	*
FROM
	(SELECT * FROM category WHERE cname = '化妆品') AS c
	JOIN products AS p ON c.`cid` = p.`category_id`
	
SELECT
	*
FROM
	(SELECT * FROM category WHERE cname IN('家电', '化妆品')) AS c
	JOIN products AS p ON c.`cid` = p.`category_id`
```



# 范式

确保每列的原子性；

每张表都要有主键；

一张表不要记录多张表的信息；

## 多表关系

设置外键

``` mysql
  ALTER TABLE 从表 ADD CONSTRAINT 外键名称自定义 FOREIGN KEY 从表(外键列名) REFERENCES 主表(主键列名);
```

### 一对一

### 一对多

### 多对多

建一个中间表，

``` mysql
	-- 订单主表
	CREATE TABLE `order` (
		id INT PRIMARY KEY AUTO_INCREMENT,
		totalPrice DECIMAL
	);
	
-- 中间表
CREATE TABLE `item` (product_id INT, order_id INT);
-- 设置商品外键
ALTER TABLE `item` ADD CONSTRAINT p_product_id FOREIGN KEY item(product_id) REFERENCES products(id);
-- 设置订单外键
ALTER TABLE `item` ADD CONSTRAINT p_order_id FOREIGN KEY item(order_id) REFERENCES `order`(id);
```



# 字符串函数

``` mysql
-- 拼接
SELECT CONCAT('你好', ',', uname) AS newName, age, sex FROM t_user;

-- 使用符号拼接
SELECT
	CONCAT_WS(',', '你好', uname) AS newName,
	age,
	sex
FROM
	t_user;
	
-- 转大写
SELECT UPPER(uname) AS newName, age, sex FROM t_user;

-- 移除空格
SELECT TRIM(uname) AS newName, age, sex FROM t_user;

-- 截取字符串
SELECT SUBSTRING(uname, 1,  1) AS newName, age, sex FROM t_user;

```

# 数值函数

``` mysql
-- 绝对值
SELECT ABS(age) AS newName, age, sex FROM t_user;

-- 向上取整
SELECT CEIL(age) AS newName, age, sex FROM t_user;

-- 向下取整
SELECT FLOOR(age) AS newName, age, sex FROM t_user;

pow

-- 随机数
rand  * 100
```

# 日期函数

``` mysql
-- 获取当前的日期(仅仅需要年月日)
SELECT CURDATE();

-- 获取当前的时间（仅仅需要时分秒）
SELECT CURTIME();


-- 获取当前日期时间（包含年月日时分秒）
SELECT NOW();


-- 时间间隔， 获取到2月10日还有多少天
SELECT DATEDIFF('2026-2-10',NOW());
```



# 流程函数_判断

``` mysql
-- IF 判断
-- 获取用户的姓名、性别，如果性别为1则显示'男'，否则显示'女'；要求使用if函数查询
SELECT uname, age, IF(sex = 1,'男','女') AS `性别` FROM t_user;

-- IFNULL 判断
-- 获取用户的姓名、性别，如果性别为null则显示为0；要求使用ifnull函数查询
SELECT uname, age, IFNULL(sex, 0) AS `性别` FROM t_user;

-- 
SELECT 
  uname,
  CASE
    WHEN age <= 12 
    THEN '儿童' 
    WHEN age <= 18 
    THEN '少年' 
    WHEN age <= 40 
    THEN '青年' 
    ELSE '中老年' 
  END age,
  sex 
FROM
  t_user ;
```
