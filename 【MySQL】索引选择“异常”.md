# 一、问题描述
此异常指与期望不符，并非真的异常，是对MySQL 索引选择策略的不理解所致。示例复现如下

# 1.1 表结构如下：
```SQL
CREATE TABLE `user_info` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` bigint(20) NOT NULL DEFAULT '0' COMMENT '用户ID',
  `status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '状态',
  `name` varchar(255) NOT NULL DEFAULT '' COMMENT '姓名',
  `create_time` timestamp NOT NULL DEFAULT '2019-12-01 00:00:00' COMMENT '创建时间',
  `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_userid` (`user_id`) USING BTREE
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4;
```
# 1.2 创建测试数据
```
INSERT INTO `test`.`user_info` (`id`, `user_id`, `status`, `name`, `create_time`, `update_time`) VALUES ('1', '1', '0', '张三', '2019-12-01 00:00:00', '2019-12-09 23:33:07');
INSERT INTO `test`.`user_info` (`id`, `user_id`, `status`, `name`, `create_time`, `update_time`) VALUES ('2', '1', '1', '李四', '2019-12-01 00:00:00', '2019-12-09 23:33:24');
INSERT INTO `test`.`user_info` (`id`, `user_id`, `status`, `name`, `create_time`, `update_time`) VALUES ('3', '2', '0', '王五', '2019-12-01 00:00:00', '2019-12-09 23:33:36');
INSERT INTO `test`.`user_info` (`id`, `user_id`, `status`, `name`, `create_time`, `update_time`) VALUES ('4', '3', '1', '张二胡', '2019-12-01 00:00:00', '2019-12-09 23:33:52');
INSERT INTO `test`.`user_info` (`id`, `user_id`, `status`, `name`, `create_time`, `update_time`) VALUES ('5', '1', '2', '唐三彩', '2019-12-01 00:00:00', '2019-12-09 23:34:07');
```

# 1.3 问题SQL：
```
mysql> explain select * from user_info where user_id = 1 order by id limit 1000;
+----+-------------+-----------+-------+---------------+---------+---------+------+------+-------------+
| id | select_type | table     | type  | possible_keys | key     | key_len | ref  | rows | Extra       |
+----+-------------+-----------+-------+---------------+---------+---------+------+------+-------------+
|  1 | SIMPLE      | user_info | index | idx_userid    | PRIMARY | 8       | NULL |    5 | Using where |
+----+-------------+-----------+-------+---------------+---------+---------+------+------+-------------+
1 row in set
```
可以发现，明明命中了索引idx_userid，但是最终使用的索引却是PRIMARY ，并且是基于Where过滤的，为什么不是使用idx_userid，然后再按照ID排序呢？

# 二、问题分析
[参考资料：guanhui07/blog MySQL 索引选择](https://github.com/guanhui07/blog/issues/569#issue-476015707)

出现问题的原因：
1. 如果使用 idx_userid 进行查询，会先扫描索引上的主键ID，然后再用filesort 进行排序，如果有其他条件，还会Using where进行过滤，预估的成本会更高

2. 如果使用PRIMARY 进行查询，仅需要按顺序遍历数据，顺序IO，如果有其他条件，还会Using where进行过滤，不需要使用filesort，预估的成本更低

所以，MySQL会优先优化掉 filesort，也就是排序操作，看到的现象就是 order by 中的索引优先级更高
如果 where 命中普通索引A，order by 普通索引B，也会优先使用 索引B



# 三、如何避免

## 3.1 排序尽可能在索引中完成

特点：where 中的条件，全部在索引中，左匹配原则，注意主键也是索引中的隐含字段，
SELECT id ... order by id，还是会走where中的索引

如果中间的字段出现范围查询，可以使用 in (1,2,3) 可能的所有值，适用于枚举字段

```
mysql> explain select id from user_info where user_id = 1 order by id limit 1000;
+----+-------------+-----------+------+---------------+------------+---------+-------+------+--------------------------+
| id | select_type | table     | type | possible_keys | key        | key_len | ref   | rows | Extra                    |
+----+-------------+-----------+------+---------------+------------+---------+-------+------+--------------------------+
|  1 | SIMPLE      | user_info | ref  | idx_userid    | idx_userid | 8       | const |    3 | Using where; Using index |
+----+-------------+-----------+------+---------------+------------+---------+-------+------+--------------------------+
1 row in set

mysql> explain select id from user_info where user_id = 1 order by id limit 1000,100
;
+----+-------------+-----------+------+---------------+------------+---------+-------+------+--------------------------+
| id | select_type | table     | type | possible_keys | key        | key_len | ref   | rows | Extra                    |
+----+-------------+-----------+------+---------------+------------+---------+-------+------+--------------------------+
|  1 | SIMPLE      | user_info | ref  | idx_userid    | idx_userid | 8       | const |    3 | Using where; Using index |
+----+-------------+-----------+------+---------------+------------+---------+-------+------+--------------------------+
1 row in set
``` 

## 3.2 避免在where中和order by 中同时命中索引

## 3.3 force index idx_userid
 

