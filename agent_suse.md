## suse12 下 zabbix agent 安装

### 下载
```
curl -o suse12_agent.tar.gz https://raw.githubusercontent.com/BillWang139967/zabbix_install/master/other/suse12_agent.tar.gz
```
### 安装
```
#tar -zxvf suse12_agent.tar.gz
#cd suse12_agent
#bash suse_agent.sh server_ip hostname hostmeta
```
* server_ip 是zabbix server IP
* hostname 是zabbix agent 主机名
* hostmeta 用于主动注册时使用，可以用 "Linux"

### 附录(手动安装)
#### 安装
```
zypper addrepo http://download.opensuse.org/repositories/server:/monitoring/SLE_12/ server_monitoring
zypper install zabbix-agent
```
#### 启动zabbix-agentd服务并加入开机自启动
```
systemctl start zabbix-agentd
systemctl enable zabbix-agentd
```