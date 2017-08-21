## suse12 下 zabbix agent 安装

### 安装
```
zypper addrepo http://download.opensuse.org/repositories/server:/monitoring/SLE_12/ server_monitoring
zypper install zabbix-agent
```
### 配置
编辑/etc/zabbix/zabbix-agentd.conf文件
```
PidFile=/run/zabbix/zabbix_agentd.pid   
LogFile=/var/log/zabbix/zabbix_agentd.log
LogFileSize=5                                （设置zabbix日志当到达5M时自动回滚，0表示disabled）
Server=zabbix                                (zabbix server端的ip或主机名)
ListenPort=10050
ServerActive=zabbix                          （zabbix server端的ip或主机名，在这里可以改变端口号）
Hostname=zabbix_agent
Timeout=30
AllowRoot=1                                  （设置是否允许以root用户启动，值有1和0，0表示禁止以root用户启动）
UnsafeUserParameters=1                       （设置是否允许自定义监控，值有1和0，0表示disable）
EnableRemoteCommands=1                       （设置是否允许来自zabbix server端的远程命令，值有1和0,0表示不允许）
LogRemoteCommands=1                          （设置是否允许日志文件以warning级别记录来自zabbix server端的远程命令，值有1和0,0表示disabled）
```
### 启动zabbix-agentd服务并加入开机自启动
```
systemctl start zabbix-agentd
systemctl enable zabbix-agentd
```