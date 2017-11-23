## cetnos 下 zabbix agent 安装
```
#curl -o zabbix_agent.sh "https://raw.githubusercontent.com/BillWang139967/zabbix_install/master/zabbix3.0.6/agent/zabbix_agent.sh"
#curl -o zabbix-agent.rpm https://raw.githubusercontent.com/BillWang139967/zabbix_install/master/zabbix3.0.6/server/packages/zabbix-agent-3.0.6-1.el6.x86_64.rpm
#rpm -ivh zabbix-agent.rpm
#bash zabbix_agent.sh server_ip hostname hostmeta
```
* server_ip 是zabbix server IP
* hostname 是zabbix agent 主机名
* hostmeta 用于主动注册时使用，可以用 "Linux"

安装zabbix_agent时不会对 iptables 进行自动设置，如果 zabbix 被动监控时需要对 iptables 进行设置:
```
#vim /etc/sysconfig/iptables  
-A INPUT -m state --state NEW -m tcp -p tcp --dport 10050 -j ACCEPT  
```