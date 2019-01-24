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

Redis 的事务	：不是真正的事务,本质是将操作存放在队列里，批量执行。
	multi
	exec

	redis的锁  watch
	watch ticket 
	multi 
	incr ticket 
	exec 
	discard		事务的回滚命令
	Oracle 的回滚是 rollback

	redis的锁机制：
	当事务提交 的时候，如果监控的值，发生变化，则提交失败。
	watch

Redis的消息机制
	1.同步消息系统  ：需要等待对方的回答，才能干其他的事
	2.异步消息系统  ：不需要等待对方的回答，就可以去做其他的事

	1.消息类型：Queue   队列  点对点
	2.Topic  主题   	点对多  广播

	Redis 和 Kafka：只支持Topic（广播）。
	JMS:java message service  支持queue,topic。
	weblogic 服务器

	3.Redis的消息相关的命令
		publish:发布消息，指定频道
		subscribe: 订阅消息，指定频道
		eg:
			subsribe channel ch1
			publish ch1 "hello world"
			可以进行多台机器订阅频道
			一台机器进行发布消息，需要指定频道名称。

		psubscribe: 订阅消息，使用通配符来指定频道。
		eg:有两个频道都要发布消息，我想都接收到，
			这里需要使用通配符来指定频道名称
			psubscribe channel ch*
			而其他发布消息频道：publish ch1 "heleoe"
							  publish ch2 "dljfkf"
			psubscribe都可以接收到消息。


		JAVA API 来实现。



Redis的持久化	RDB  AOF  important!!!
	1.进行恢复，不会使数据丢失。
	dump.rdb 文件
	RDB:
		它就是快照方式
		就是一种备份
		每隔一段时间，这个时间可以通过参数来配置，把内存中的数据写到rdb文件中。
		redis.conf中的参数 
			save 900 1
			save 300 10
			save 60 10000

		规则是从下往上走的，
		save 60  10000 在60秒内如果有10000个key的value发生了变化，就产生rdb文件。
		save 300 10
		在5分钟内如果有10个key的value发生了变化，就产生RDB文件。
		save 900 1
		在15分钟内如果有1个key的value发生了变化，就产生RDB文件。

			stop-writes-on-bgsave-error yes

		如果在写RDB文件的时候产生了错误，停止新的数据写入。
			rdbcompression yes
		是否压缩（优点：节约了空间，缺点：读取恢复数据效率变低）实际生产中可以设置为NO
			 rdbchecksum yes
		校验和来检查RDB文件是否良好。恢复数据时，需要用校验和来看RDB文件是否完好。
			dbfilename dump.rdb
		如果在集群上，一台主机上运行多个redis的实例，建议区别rdb文件。
			dir ./ 
		保存日志的目录

	RDB的优点，缺点：
		优点：
			恢复的速度要快，比AOF要快
			Oracle 数据库的备份：备份集，镜像拷贝
		缺点：
			每隔一段时间才产生RDB文件，所以
			在两次RDB文件中发生了断电，那么，中间会丢失数据。
			例：第一次RDB文件保存了8点以前的数据，
				第二次RBD文件保存了10点以前的数据。
				如果断电发生在9点，那么数据从8点到9点中产生的就会丢失。

				为了解决两次RDB之间数据丢失的问题，就出现了AOF

	AOF:  append only file 记录日志
		操作一次redis，都会在文件中记录一条日志，
		重作日志，达到恢复目的。
		默认是禁用的。
			appendonly no 
			这里生产环境是要打开的。
			appendfilename "appendonly.aof"
			如果在集群下，一台主机运行多个redis实例，建议区别aof文件。

		什么时候记录日志？
			# appendfsync always
		    appendfsync everysec
		    # appendfsync no
		默认是每秒产生日志
		即使丢数据也会丢一秒的数据。
		always，是指每个操作都会记录日志。这个是最安全的，当然安全永远和效率和性能是相反的。最安全，效率最差。
			no-appendfsync-on-rewrite no
		当你重写的时候不要产生AOF日志，重写发生的时候，是否写入aof的新日志

		什么是aof的重写：rewrite
			set i 0 
			incr i 
			incr i
			...
			incr i 
			get  i  // 100 
  			加了一百次，如果是always,那么就会记录101条日志。这就会使日志过大。
  			解决的方法，就是aof的日志重写，
  			只需要记录一条日志、 set i 100 
  			aof日志会一直变大，大到一定的程度，就会变小，这就是aof的重写现象。
  			
  			auto-aof-rewrite-percentage 100
	    	auto-aof-rewrite-min-size 64mb

	    	什么时候执行aof重写：
	    	默认：
	    	如果发生重写的时候，aof文件比上次重写的时候，超过了100%,扩大了一倍，就会执行重写。
	    	当你产生日志文件大小大于64M就执行重写。
	    	模拟操作：
	    		bin/redis-benchmark -n 100000
	    		10万条日志
	    		aof文件会变大，然后又发生重写变小
	    	aof的优点和缺点：
	    		优点：数据一定不会丢失。
	    		缺点：相比RDB的恢复速度没有RDB的恢复速度快，在生产的时候，二者是结合使用的。

	    	类似于oracle中结合完全备份和增量备份。


Redis的集群:		主从复制 	主写从读
	对集群来讲，配置不同的RDB和AOF
	主从复制 ：主节点上写入数据，从节点上读取数据
	读写分离：读操作和写操作分开。一般来说，都是读的压力要大。
			所以要分开
	任务分离：主节点和从节点做的任务不要一样。
			产生RDB和AOF的任务让从节点来做。
	两种架构：
			星型：主master  从slave 
				效率要快但是实现HA要比较麻烦	
			线型：
				实现HA要非常简单，效率要低点
		老师：使用星型模型的比较多，哨兵帮助实现HA
	搭建：星型
	主节点：关闭RDB和 AOF
	从节点：开启RDB和 AOF
			slaveof 主节点地址
			默认从节点是只读的
			可以修改参数
			slave-read-only yes
			这里可以改为no，这样从节点就不是只读的。

	主从节点通信的过程
		主节点    		从节点
			 <--------  发出同步请求
	  将RDB同步 ------>
	  将AOF同步 ------> 重做日志
	一定要注意问题：
		如果是集群，启动的时候，从节点的个数不要太多。
		有1000个从节点，同时启动起来，都会同步主节点，RDB文件比较大，
		给主节点造成太大的压力。

Redis的HA:哨兵机制
	sentinel.conf
	职责 ： 	监听master的心跳
			如果master挂掉，负责切换
				把其中的一个slave变成master
				把其他的slave连接到新的master上。
	sentinel monitor mymaster 192.168.181.6 6379 1	
					 别名	  主节点IP地址   端口 几个哨兵
	sentinel auth-pass <master-name> <password>
	配置连接主节点的密码
	sentinel down-after milliseconds mymaster 30000
	表示多少秒内，没有收到主节点的心跳，哨兵就认为主节点down
	sentinel parallel-syncs mymaster 1
	选举出新的主节点后，可以同时连接其他从节点的个数 
	sentinel failover-timeout mymaster 180000
	失败切换时，允许的最大时间。

	bin/redis-sentinel conf/sentinel.conf

	日志：
	2286:X 25 Jan 04:44:32.604 # +monitor master mymaster 192.168.181.6 6379 quorum 1
	2286:X 25 Jan 04:44:33.608 * +slave slave 192.168.181.6:6380 192.168.181.6 6380 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:44:33.611 * +slave slave 192.168.181.6:6381 192.168.181.6 6381 @ mymaster 192.168.181.6 6379
切换主节点:
	kill -9 masterid

	日志：

	2286:X 25 Jan 04:46:52.911 # +sdown master mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:52.912 # +odown master mymaster 192.168.181.6 6379 #quorum 1/1
	2286:X 25 Jan 04:46:52.912 # +new-epoch 1
	2286:X 25 Jan 04:46:52.912 # +try-failover master mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:52.914 # +vote-for-leader 2d1f8ae09b0bfed21e468a861dc2f7540d348299 1
	2286:X 25 Jan 04:46:52.914 # +elected-leader master mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:52.914 # +failover-state-select-slave master mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:52.975 # +selected-slave slave 192.168.181.6:6381 192.168.181.6 6381 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:52.975 * +failover-state-send-slaveof-noone slave 192.168.181.6:6381 192.168.181.6 6381 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:53.037 * +failover-state-wait-promotion slave 192.168.181.6:6381 192.168.181.6 6381 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:53.966 # +promoted-slave slave 192.168.181.6:6381 192.168.181.6 6381 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:53.966 # +failover-state-reconf-slaves master mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:54.058 * +slave-reconf-sent slave 192.168.181.6:6380 192.168.181.6 6380 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:54.988 * +slave-reconf-inprog slave 192.168.181.6:6380 192.168.181.6 6380 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:55.994 * +slave-reconf-done slave 192.168.181.6:6380 192.168.181.6 6380 @ mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:56.084 # +failover-end master mymaster 192.168.181.6 6379
	2286:X 25 Jan 04:46:56.085 # +switch-master mymaster 192.168.181.6 6379 192.168.181.6 6381
	2286:X 25 Jan 04:46:56.085 * +slave slave 192.168.181.6:6380 192.168.181.6 6380 @ mymaster 192.168.181.6 6381
	2286:X 25 Jan 04:46:56.085 * +slave slave 192.168.181.6:6379 192.168.181.6 6379 @ mymaster 192.168.181.6 6381


Redis的分片：
	1.集群有两大功能：
					failover 失败迁移，HA ---->  哨兵
					load balance 负载均衡 ---->  分片

	哨兵说的是主节点有了问题，怎么办的事
	分片说的是如果从节点有问题了，怎么办的事

	客户端的请求来了，哪个从节点来执行，这里需要一个路由规则。
	中间来个redis 的分片 ，
	功能：  接收客户端的请求。
			根据一定的规则转发这个请求。

	MongoDB,文档型数据库，也有分片（mongos,路由器）。

	注意:redis本身是没有实现分片的，但是有其他功能实现。

	这里装个nutcracker  分片的代理服务器
	./configure --prefix=/root/training/proxy
	make 
	make install

	分片的默认端口：22121
	检查配置文件是否正确
	bin/nutcracker -t conf/nutcracker.yml
	
	启动代理服务器
	bin/nutcracker -d -c conf/nutcracker.yml

