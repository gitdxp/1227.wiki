redis内存数据库
	1.前身 是memcached
	2.和memcached的区别 ： 1.支持持久化 2.丰富的数据类型

	3.Redis的特点：
		1.基于内存
		2.支持持久化： RDB  AOF
		3.消息机制：  支持String   (Kafka 可以发送对象)，只支持topic消息(广播)
		4.丰富的数据类型
		5.支持简单的事务
		6.支持主从复制 
		7.支持HA（哨兵）：对版本有要求，版本太低不行。

Reids的安装和配置
	redis的相关命令：
		redis-benchamrk 基准  提供的压力测试工具
						模拟10万的操作

		redis-check-aof   检查AOF日志文件

		redis-check-dump  检查RDB快照文件

		redis-cli		命令行

		redis-sentinel	哨兵（HA）

		redis-server	服务器
	核心配置文件	  redis.conf    sentinel.conf(哨兵配置文件)
		redis.conf :  daenonize yes     port 6379
	启动：
		bin/redis-server conf/redis.conf	启动服务器
		bin/redis-cli						启动客户端
		*

Redis的操作：基于key-value形式   -->不作为重点
	1.命令行
		* 这块看教程书中的内容，都动手实践下。
		
	2.JAVA API

Redis 的事务	：不是真正的事务

Redis的消息机制

Redis的持久化	RDB  AOF  important!!!


Redis的集群:		主从复制 	主写从读


Redis的HA:哨兵机制

