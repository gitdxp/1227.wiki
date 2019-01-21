数据采集引擎
	0.准备实验环境：准备Oracle数据库
		用户sh   表:  sales  订单表(92万数据)
		Oracle的管理员用户为sys 和system
		二者的区别是sys是owner,system是管理员。
			sys的权限更高
			

	1.sqoop 采集关系型数据库中的数据
			用在离线计算的应用中
			强调 ：批量
			1.数据交换引擎：RDBMS ---- sqoop ---- HDFS,HBase,Hive
			2.底层依赖MapReduce
			3.依赖JDBC，
				注意：如果是Oracle数据库，大写：用户名、表名、列名
			sqoop 命令:
				(*) Available commands:
				(*)   codegen            Generate code to interact with database records
						根据表结构，自动对应的java类
						sqoop codegen --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SCOTT --password tiger --table EMP --outdir /root/sqoop
						thin：表示用瘦客户端的方式连接到数据库
				(*)   create-hive-table  Import a table definition into Hive
				(*)   eval               Evaluate a SQL statement and display the results
					在sqoop 执行SQL
					sqoop eval --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SCOTT --password tiger --query 'select * from emp'
				(*)   export             Export an HDFS directory to a database table
				(*)   help               List available commands
				(*)   import             Import a table from a database to HDFS
					导入表（HDFS上）
					sqoop import --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SCOTT --password tiger --table EMP --target-dir /sqoop/import/emp1
					
					导入指定列
					sqoop import --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SCOTT --password tiger
					--table EMP --columns ENAME,SAL --target-dir /sqoop/import/emp2

					导入订单表
					sqoop import --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SH --password sh --table SALES --target-dir /sqoop/import/sales


				(*)   import-all-tables  Import tables from a database to HDFS
					导入某个用户下的所有的表 默认路径：/user/root
					sqoop import-all-tables --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SCOTT --password tiger
				(*)   job                Work with saved jobs
				(*)   list-databases     List available databases on a server
					*mysql数据库 ，列出来的是数据库的名字
					*oralce数据库，数据库中所用用户的名字
					二者的区别 ：

					sqoop list-databases --connect jdbc:oracle:thin:@192.168.181.132:1521/orcl --username SYSTEM --password root


				(*)   list-tables        List available tables in a database
				(*)   merge              Merge results of incremental imports
				(*)   metastore          Run a standalone Sqoop metastore
				(*)   version            Display version information




	2.flume 采集日志  tomcat日志，http访问请求
			用在实时计算（流式计算）的应用中
			强调 ： 实时
			还有个kettle，用于数据的高效抽取，纯java语言编写 

flume采集数据需要三个组件 构成一个agent
agent = source + channel + sink
source:采集数据
channel:缓存数据
sink：保存
示例： a4.conf
******************************************************************
#bin/flume-ng agent -n a4 -f myagent/a4.conf -c conf -Dflume.root.logger=INFO,console
#定义agent名，source、channel、sink的名称
a4.sources = r1
a4.channels = c1
a4.sinks = k1

#具体定义source
a4.sources.r1.type = spooldir
a4.sources.r1.spoolDir = /root/training/logs

#具体定义channel
a4.channels.c1.type = memory
a4.channels.c1.capacity = 10000
a4.channels.c1.transactionCapacity = 100

#定义拦截器，为消息添加时间戳
a4.sources.r1.interceptors = i1
a4.sources.r1.interceptors.i1.type = org.apache.flume.interceptor.TimestampInterceptor$Builder

#具体定义sink
a4.sinks.k1.type = hdfs
a4.sinks.k1.hdfs.path = hdfs://192.168.181.6:9000/flume/%Y%m%d
a4.sinks.k1.hdfs.filePrefix = events-
a4.sinks.k1.hdfs.fileType = DataStream

#不按照条数生成文件
a4.sinks.k1.hdfs.rollCount = 0
#HDFS上的文件达到128M时生成一个文件
a4.sinks.k1.hdfs.rollSize = 134217728
#HDFS上的文件达到60秒生成一个文件
a4.sinks.k1.hdfs.rollInterval = 60

#组装source,channel,sink
a4.sources.r1.channels = c1
a4.sinks.k1.channel = c1	
*********************************************************************