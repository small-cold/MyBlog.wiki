# 一、B-Tree
B树是为了磁盘或其他直接存取的辅助存储设备而设计的一种平衡搜索树

B树与红黑树类似，但是降低磁盘IO方面更好

B树可以有很多孩子，从数个到数千个

每个内部节点x，包含x.n 个关键字，那么节点x就有x.n + 1 个孩子，节点x的关键字就是分隔点

叶子节点的高度相同，没有孩子节点，所以只有关键字

叶子节点的关键字包含有指向数据的指针，或者数据本身，对应到MySQL Innodb普通索引存的是主键（即指向数据的指针），主键索引（聚簇索引）存储的是数据本身

MySQL存储引擎使用的是B+树，每个叶子节点包含有指向相邻叶子节点的指针，双向的，如果倒序排列，只需反向查找即可

# 二、结合实际例子
```测试表结构
CREATE TABLE `user_info` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` bigint(20) NOT NULL DEFAULT '0' COMMENT '用户ID',
  `status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态',
  `name` varchar(255) NOT NULL DEFAULT '' COMMENT '姓名',
  `create_time` timestamp NOT NULL DEFAULT '2019-12-01 00:00:00' COMMENT '创建时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_userid` (`user_id`,`status`) USING BTREE
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8mb4
```
```测试数据集
mysql> select * from user_info;
+----+---------+--------+-----------+---------------------+---------------------+
| id | user_id | status | name      | create_time         | update_time         |
+----+---------+--------+-----------+---------------------+---------------------+
|  1 |       1 |      0 | 张三    | 2019-12-01 00:00:00 | 2019-12-09 23:33:07 |
|  2 |       1 |      1 | 李四    | 2019-12-01 00:00:00 | 2019-12-09 23:33:24 |
|  3 |       1 |      0 | 王五    | 2019-12-01 00:00:00 | 2019-12-13 20:01:34 |
|  4 |       3 |      1 | 张二胡 | 2019-12-01 00:00:00 | 2019-12-09 23:33:52 |
|  5 |       1 |      2 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-09 23:34:07 |
|  6 |       2 |      2 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-14 11:21:26 |
|  7 |       1 |      0 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-13 20:00:03 |
|  8 |       1 |      2 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-09 23:34:07 |
|  9 |       1 |      2 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-13 19:25:09 |
| 10 |       2 |      0 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-14 11:21:26 |
| 11 |       1 |      0 | 唐三彩 | 2019-12-01 00:00:00 | 2019-12-09 23:34:07 |
+----+---------+--------+-----------+---------------------+---------------------+

```

假设树的分子因子 t=3，根据B树的性质可知每个节点有 [3, 6]个孩子指针，并且有[2, 5] 个关键字
以上11 个数据，有多少个关键字呢？
KEY `idx_userid` (`user_id`,`status`) USING BTREE
user_id 范围为 1-3, status范围为0-2，共计9中组合，那么关键字是9个吗？显然不是的，叶子节点会将主键加入，作为区分

以上数据构建的B-Tree 结构如下：
![示例数据B+Tree结构](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=B%2BTree%E7%BB%93%E6%9E%84%E7%A4%BA%E4%BE%8B.drawio#R5Zpdk5sgFIZ%2FDZfpCGjUy3xtO51u25m96O4lVTbSNSFDSJP01xcUYwxmY3cTdaZeZOQIKM95OR4wAE8Wu4%2BCrJJ7HtMUICfeATwFCIX%2BUP1qwz43uCjIDXPB4twES8MD%2B0ON0THWDYvpulJRcp5KtqoaI75c0khWbEQIvq1We%2BZp9a4rMqeW4SEiqW39wWKZ5NYA%2BaX9E2XzpLgzHIb5lQUpKpuRrBMS8%2B2RCc8AngjOZX622E1oqtkVXPJ2d2euHh5M0KVs0uA5YTtx%2F7RaLXfB5%2BRbzPDXxQDlvfwm6aYY8MAZmL7Xcl9gEHyzjKnuyQF4vE2YpA8rEumrW%2BV3ZUvkIlUlqE5Nn1RIujv7sPCAQEmH8gWVYq%2BqmAbYQDOqwb4pb0sfDI0pOcJf2Ijx%2BvzQcQlGnRg2%2F8AJuxYoixGNlXJMkQuZ8DlfknRWWsdVimWdL5yvDLtfVMq9mQZkI3mV7FoK%2FkInPOUiuyd21DGZHJjrR3iduHpivhERfW2sZpoRMafylXrQq3ehoCmR7Hf1Qa7vkRrlwoHtldaVCy9L129TurZyFaaB1z2ooGegPAsU0rHQ6ZzU0O1ZNBzWkEKFtUNQvnMZlNcmqMAChVWQcrsH5fVMUbAunDtFkO%2BQVNg3UHXh3Bn4nYOCvZOUHc%2Bz3Lb75BY1SBHaRWUHdJ0jBJ2TchuIqtUcAfq1pMLOSXmoZ6SKIRyReoF6vD1YXSpdVWAdkoLOYNnr8Bf1%2FFOVgHYOC%2FuXYbUarZCdaLaw9Fa0xP5Rt%2F%2FgFcUn011WmO4qpb0pWUv2uzusjusu2VHTNTuqd3U7S3ZkJ3nRO4PBM0vTI7aT7LhSQhP0Tfd2kvff695tqHvcqe7tnD1CvdU9hn3TvZ2HdrHVehP9eg312%2BlWK7JXUtE7V%2BY31K%2BLe6ZfbCd3tqCX8Uh%2FrVKlKCXrNYsyCRIhbXOj7wFl2K4E7TKGnwnbdMfkYxH61flRK1UqG%2BlC0eaKEwI2nRBnAvqFjb7C1njemDt850yN5NzXKc85kU4%2BTNOoVI%2FVz8kO%2BGG1W%2FSTU7D6yVR4GPQ7hGnnY%2F0VZnORvTWYtqMd72RH0X2rePDJit%2BFLaun5q3Q32x%2BWIUFUbOXAr7ZS8HecgOzIQgmIPDBzANKJSHUJ6MpGIXmRBlnPghHIHCPKocgRCCwkyQFS1b5kpTNl3rKKmhUQR5rpCwi6chcWLA4ztMnumZ%2FyM%2BsK%2B24lVZRxsAbA2%2BqfaK6U0nTOs%2BfrrWJjE%2Fd5Flugk6Nn9DN%2FBR2ECObxrquYtjpZAreGMIgutDRjUNY8V21MglDMIJg7GXzygfj%2F2WmNfwG8YaJporlv5xy15V%2FFcOzvw%3D%3D)

可以看到，主键在树上的默认排序就是  order by user_id, status, id
单个叶子节点上的主键也不一定有序，如第三个节点，如果使用覆盖索引遍历主键，默认还是有序的

覆盖索引，指所有索引中的字段都是精确的，不能有范围查询，且覆盖了全部的索引字段
基于示例，
```
mysql> select id from user_info where user_id = 1 and status=0 limit 2;
+----+
| id |
+----+
|  1 |
|  3 |
+----+
2 rows in set (0.02 sec)
 
mysql> select id from user_info where user_id = 1 and status=0 and id > 3 limit 2;
+----+
| id |
+----+
|  7 |
| 11 |
+----+
2 rows in set (0.02 sec)
mysql> explain select id from user_info where user_id = 1 and status=0 limit 2,2;
+----+-------------+-----------+------+---------------+------------+---------+-------------+------+-------------+
| id | select_type | table     | type | possible_keys | key        | key_len | ref         | rows | Extra       |
+----+-------------+-----------+------+---------------+------------+---------+-------------+------+-------------+
|  1 | SIMPLE      | user_info | ref  | idx_userid    | idx_userid | 9       | const,const |    4 | Using index |
+----+-------------+-----------+------+---------------+------------+---------+-------------+------+-------------+
1 row in set (0.08 sec)
 
mysql> explain select id from user_info where user_id = 1 and status=0 and id > 3 limit 2;
+----+-------------+-----------+------+--------------------+------------+---------+-------------+------+--------------------------+
| id | select_type | table     | type | possible_keys      | key        | key_len | ref         | rows | Extra                    |
+----+-------------+-----------+------+--------------------+------------+---------+-------------+------+--------------------------+
|  1 | SIMPLE      | user_info | ref  | PRIMARY,idx_userid | idx_userid | 9       | const,const |    4 | Using where; Using index |
+----+-------------+-----------+------+--------------------+------------+---------+-------------+------+--------------------------+
1 row in set (0.02 sec)
```

如果使用覆盖索引，遍历主键，使用偏移量或者id>上一次最后一个，效率相同，都是需要遍历4条记录，舍弃前2个，不同点在于，limit 2,2 会直接舍弃前两个，id 大于需要挨个比较，用到了where条件。基于生产环境数据，覆盖索引总计 3w+，两种sql效率一致，都是90ms

```
mysql> explain select id from xxx where status=9 and searchable=0 and status2 = 5 and searchable2 = 0;
+----+-------------+--------------+------+---------------+------------+---------+-------------------------+-------+--------------------------+
| id | select_type | table        | type | possible_keys | key        | key_len | ref                     | rows  | Extra                    |
+----+-------------+--------------+------+---------------+------------+---------+-------------------------+-------+--------------------------+
|  1 | SIMPLE      | ad_promotion | ref  | idx_status    | idx_status | 6       | const,const,const,const | 31274 | Using where; Using index |
+----+-------------+--------------+------+---------------+------------+---------+-------------------------+-------+--------------------------+
1 row in set (0.02 sec)
```
limit 10000,10000 和 id > （limit 1000最后一个） limit 10000，效率相同，都是90ms
