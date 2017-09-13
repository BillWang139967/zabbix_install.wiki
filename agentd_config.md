## agent 常用配置
### 安装完 agent 后自动更新的配置有

```
LogFile=/var/log/zabbix/zabbix_agentd.log
EnableRemoteCommands=1
Server=xxx.xxx.xxx.xxx
ServerActive=xxx.xxx.xxx.xxx
Hostname=ceshi_115
HostMetadata=hostgroup1
Timeout=10
AllowRoot=1
UnsafeUserParameters=1
Include=/etc/zabbix/zabbix_agentd.d/
``` 
### 配置详解
AllowRoot
```
默认值：0
是否允许使用root身份运行zabbix，如果值为0，并且是在root环境下，zabbix会尝试使用zabbix用户运行，如果不存在会告知zabbix用户不存在。
0 - 不允许
1 - 允许
``` 
DebugLevel
```
取值范围：0-5
默认值：3
指定日志级别
0 - basic information about starting and stopping of Zabbix processes
1 - critical级别
2 - error级别
3 - warnings级别
4 - debug级别
5 - extended debugging (与级别4一样. 只能使用runtime control 来设置.)
``` 
EnableRemoteCommands
```
默认值：0
是否允许zabbix server在此服务器上执行远程命令
0 - 禁止
1 - 允许
``` 
HostMetadata
```
取值范围：0-255 字符
仅用于主机自动注册功能，如果当前值为定义，那么它的值默认为HostMetadataItem的值。这个选项在2.2.0之后加入，并且确保支付不能超过限制，以及字符串必须是UTF8，否则服务器无法启动
zabbix自动注册请参考：zabbix客户端自动注册（84）
``` 
HostMetadataItem
```
功能同上，如果HostMetadata值未设置，这个配置才有效。支持使用UserParameters、alias、system.run[]
``` 
Hostname
```
默认值：HostnameItem配置的值
主机名，必须唯一，区分大小写。Hostname必须和zabbix web上配置的一直，否则zabbix主动监控无法正常工作。为什么呢？因为agent拿着这个主机名去问server，我有配置主动监控项 吗？server拿着这个主机名去配置里面查询，然后返回信息。
支持字符：数字字母、'.'、' '、 '_'、 '-'，不超过64个字符
``` 
HostnameItem
```
默认值:system.hostname
设置主机名，只有当HostMetadata没设置，她才生效。不支持UserParameters 、aliases，支持system.run[]
```
 
ListenIP
```
默认值：0.0.0.0
监听IP地址，默认为所有接口，多个ip之间使用逗号分隔
``` 
ListenPort
```
取值范围：1024-32767
默认值10050
监听端口
``` 
LogFile
```
日志文件路径
如果未配置，日志会记录到syslog中
``` 
LogFileSize
```
取值范围:0-1024
默认值：1
日志文件大小，单位为MB。
0 - 关闭自动轮滚.
备注：如果日志文件到达了最大值并且文件轮滚失败，那么老日志文件会被清空掉。
``` 
LogRemoteCommands
```
默认值：0
记录原型执行的shell命令日志，级别为warrning
0 - disabled
1 - enabled
``` 
 
PidFile
```
默认值:/tmp/zabbix_agentd.pid
PID文件名
``` 
RefreshActiveChecks
```
取值范围：60-3600
默认值：120
多久时间（秒）刷新一次主动监控配置信息，如果刷新失败，那么60秒之后会重试一次
``` 
Server
```
zabbix server的ip地址，多个ip使用逗号分隔
```
ServerActive
```
zabbix 主动监控server的ip地址，使用逗号分隔多IP，如果注释这个选项，那么当前服务器的主动监控就被禁用了
``` 
 
 
Timeout
```
默认值：1-30
默认值：3
超时时间
``` 
UnsafeUserParameters
```
取值范围：0,1
默认值： 0
允许所有字符的参数传递给用户定义的参数。
``` 
User
```
默认值：zabbix
运行zabbix程序的用户，如果AllowRoot被禁用，才有效果
``` 
UserParameter
```
用户自定义key，格式: UserParameter=,
例如：serParameter=system.test,who|wc -l
```