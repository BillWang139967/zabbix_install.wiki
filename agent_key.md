Linux系统：

| 类别 | key | 说明 | 
| :-: | :- | :- | 
|内存|vm.memory.size[available]|系统中已用内存量| 
|内存|vm.memory.size[total]|系统总共内存量|
|swap 空间|system.swap.size[,free]|剩余 swap|  	
|swap 空间|system.swap.size[,pfree]|剩余 swap率|	
|swap 空间|system.swap.size[,total]|swap 总量|


| 类别 | key | 说明 | 
| :-: | :- | :- | 
|CPU|system.cpu.switches|系统文件切换 （bps）|
|CPU|system.cpu.util[,user]|类似于对应系统中top命令查看CPU显示值|
|CPU|system.cpu.util[,nice]||
|CPU|system.cpu.util[,system]||
|CPU|system.cpu.util[,iowait]||
|CPU|system.cpu.util[,idle]||
|CPU|system.cpu.util[,interrupt]||
|CPU|system.cpu.util[,steal]||
|CPU|system.cpu.util[,softirq]||
|CPU|system.cpu.load[percpu,avg1]|系统CPU总负载/在线cpu个数平均1min的利用百分比system.cpu.load[percpu,avg5]	系统CPU总负载/在线cpu个数平均5min的利用百分比|
|CPU|system.cpu.load[percpu,avg15]|系统CPU总负载/在线cpu个数平均15min的利用百分比|


| 类别 | key | 说明 | 
| :-: | :- | :- | 
|磁盘空间（可用量）|vfs.fs.size[{#FSNAME},free]|可用磁盘空间大小|
|磁盘空间（使用百分比）|vfs.fs.size[{#FSNAME},pfree]|可用磁盘空间大小占分区总磁盘空间的百分比|
|磁盘空间（总量）|vfs.fs.size[{#FSNAME},total]|分区总磁盘空间大小|
|磁盘空间（使用量）|vfs.fs.size[{#FSNAME},used]|已使用磁盘空间大小|
|磁盘空间（节点数占用）|vfs.fs.inode[{#FSNAME},pfree]|可用磁盘节点数占总节点数的百分比|

| 类别 | key | 说明 | 
| :-: | :- | :- | 
|网络流量（进口）	|net.if.in[{#IFNAME}]	|网络进接口流量 （bps）|
|网络流量（出口）	|net.if.out[{#IFNAME}]	|网络出接口流量 （bps）|


| 类别 | key | 说明 | 
| :-: | :- | :- | 
|系统|proc.num[]	|系统中总进程数量，通过top查看|
|系统|proc.num[,,run]|系统中处于running的进程，通过top查看|
|系统|system.localtime|系统时间|
|系统|vfs.file.cksum[/etc/passwd]|系统文件passwd的文件总数|
|系统|system.boottime|系统启动的时间戳|
|系统|system.hostname|系统名称|
|系统|system.cpu.intr|设备中断|
|系统|kernel.maxfiles|系统支持打开文件的最大数量|
|系统|kernel.maxproc|系统支持打开进程的最大数量|
|系统|system.users.num|登陆系统的用户数|


| 类别 | key | 说明 | 
| :-: | :- | :- | 
|Agent|agent.ping|检查客户端可用性|
|Agent|agent.version|检查客户端使用版本|
|Agent|system.uname|系统详细信息|
|Agent|system.uptime|系统开启持续时间|
|Agent|agent.hostname|客户端主机名|


| 类别 | key | 说明 | 
| :-: | :- | :- | 
|端口|net.tcp.listen[port]|监控程序端口启用|
