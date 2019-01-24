storm  大数据实时计算框架

1.什么是流式计算
	举例：
	自来水厂处理自来水
2.对比：离线计算和实时计算
  离线计算：mapreduce,批量处理(sqoop->HDFS->MR->HDFS)	
  实时计算：storm和spark， sparking,数据的实时性。（flume->kafka->storm->redis）

3.常见的实时计算，流式计算 代表
	1.apache  storm
	2.spark streaming
	3.apache flink :既可以流式计算，也可以离线计算。

安装和配置Apache Storm
1.前提条件：安装 ZK

1.storm 的伪分布模式 

 storm.zookeeper.servers:
      - "bigdata1"

 23 nimbus.seeds: ["bigdata1"]
 24 supervisor.slots:ports:
 25    - 6700
 26    - 6701
 27    - 6702
 28    - 6703
 storm.local.dir: 上传任务的存储位置
启动storm : bigdata1
主节点： storm nimbus &      //&表示后台启动的方式来启动
从节点： storm supervisor &
UI :     storm ui &
logviewer: storm logviewer &


2.storm的全分布模式  三台机器