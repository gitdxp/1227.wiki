项目实践：
改网络模式为 net模式
vm设置改了net,然后在编辑那里 虚拟网络编辑器
进 /etc/sysconfig/network-scripts/ifcfg-ens33
 
Linux网卡配置文件详解：
DEVICE=eth0 #指出设备名称
NM_CONTROLLED=yes #netwrok manager的参数，实时生效，不需要重启
BOOTPROTO=none #设置为none禁止DHCP，设置为static启用静态IP地址，设置为dhcp开启DHCP服务
IPADDR=192.168.159.11 #IP地址
GATEWAY=192.168.159.2 #设置网关
DNS1=8.8.8.8
DNS2=8.8.4.4
NETMASK=255.255.255.0 #子网掩码
ONBOOT=yes #设置为yes,开机自动启用网络连接

IPV6INIT=no  #禁止ipv6
USERCTL=no #是否允许非root用户控制该设备，设置为no，只能用root用户更改
HWADDR=00:00:,,,  #网卡的MAC地址
PREFIX=24
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
NAME="System eth0" #定义设备名称
TYPE=Ethernet  #网络类型为：Ethernet

vi /etc/resolv.conf
nameserver 8.8.8.8
nameserver 8.8.4.4
重启网络服务
service  network restart


IDEA 
大数据技术之Elasticsearch
1.特点：
	可以作为一个大型分布式集群（数百台服务器）技术，处理PB级数据，服务大公司，也可以运行在单机上，服务小公司，solr

	Elasticsearch不是什么新技术，主要是将全文检索，数据分析以及分布式技术，合并在了一起，才形成了独一无二的ES;
	lucene（全文检索），商用的数据分析软件 ，也是有的，分布式数据库，(mycat)

	对用户而言，是开箱即用的，非常简单，作为中小型的应用，直接3分钟 部署一下ES
	就可以作为生产环境的系统来使用，数据量 不大，操作不是太复杂。
	数据库的功能面对很多领域是不够用的，事务，还有各种联机事务型的操作，特殊的功能，比如 全文检索，同义词处理，
	相关度排名，复杂数据分析，海量数据的近实时处理，elasticsearch作为传统数据库的一个补充，提供了数据库所不能提供的很多功能。
核心概念：
	近实时， 1.从写入数据到可以被搜索有一个小的延时，大概1秒  2.基于es执行搜索和分析可以达到秒级。
	cluster集群：包含多个节点，每个节点属于哪个 集群是通过一个配置来决定的，
	Node节点：集群中的一个节点，也有一个名称，默认节点会去加入一个名称为elasticsearch的集群，如果直接启动一堆节点，那么 它们
			会自动组成一个elasticsearch集群。当然一个节点也可以组成一个elasticsearch集群。
	Index 索引 数据库

	Type 类型--表
		
安装 配置elasticsearch
解压安装包，
mkdir ./data     mkdir ./logs
useradd test 
chown -R test:test ~/training/el***/
---------------------------------------
su test
bin/elasticsearch
后台启动： bin/elasticsearch -d

测试是否启动成功： curl http://bigdata11:9200

