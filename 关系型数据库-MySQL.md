SQL语言



create



drop



insert



select



update



DDL 定义数据库，表，列等；关键字：create、alter、drop；

创建数据库

``` mysql
CREATE DATABASE `数据库名`;
```

查看全部数据库

``` java
SHOW DATABASES;
```

![image-20261215144640769](./image/mysql/sql-01.png)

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

![image-20261215145918706](/Users/zhangjiewu/Documents/zjwqinque/docs/image/mysql/sql-02.png)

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

修改表结构-添加列

``` mysql
-- 修改表结构
ALTER TABLE `表名` ADD 新增列名 新增列类型;
```

修改表结构-修改数据类型

``` mysql
-- 修改表结构数据类型
ALTER TABLE `表名` MODIFY 列名 修改列类型;
```

修改表结构-修改列名

``` mysql
-- 修改表结构列表
ALTER TABLE `表名` CHANGE 旧列名 新列名 列类型;
```

修改表结构-删除列

``` mysql
-- 修改表删除列
ALTER TABLE `表名` DROP 列名;
```



DML 增删改；关键字：insert、delete、update；

插入数据

``` mysql
INSERT INTO `表名` (列名1, 列名2, 列名3) VALUES (值1, 值2, 值3);

-- 或者不指定列名，那么值就必须覆盖所有列；，如果列有 3 个，那么值必须 3 个；
INSERT INTO `表名` VALUES (值1, 值2, 值3);

-- 批量添加
INSERT INTO `表名` (列名1, 列名2, 列名3) VALUES (值1, 值2, 值3), (值1, 值2, 值3), (值1, 值2, 值3), ...;
```

删除数据

``` mysql
-- 清空数据
DELETE FROM `表名`;

-- 条件判断
DELETE FROM `表名` WHERE 逻辑运算;
```

更新数据

``` mysql
UPDATE `表名` SET `需要更新的列名` = '更新值' WHERE 逻辑运算;
```



DCL 访问权限和安全级别，以及创建用户；



DQL 查询；关键字：select、from，where；



约束

约束是对指定列的数据进行约束；

主键

1. 一张表中必须要有一个主键（不是强制性要求，但是必须有）;
2. 主键中的数据不能重复；
3. 主键中的数据不能是 null；

``` mysql
-- 创建表结构时设置
CREATE TABLE user (
	id int primary key,
  name varchar(50)
);


-- constraint 区域
CREATE TABLE user (
	id int,
  name varchar(50),
  PRIMARY KEY(id)
);

-- 通过更新列的方式
ALTER TABLE user ADD PRIMARY KEY(id);
-- 删除主键
ALTER TABLE user DROP PRIMARY KEY;
```



联合主键

