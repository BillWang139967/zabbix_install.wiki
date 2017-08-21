## cetnos 下 zabbix agent 安装
```
#curl -o zabbix_agent.sh "https://raw.githubusercontent.com/BillWang139967/zabbix_install/master/zabbix3.0.6/agent/zabbix_agent.sh"
#curl -o zabbix-agent.rpm https://raw.githubusercontent.com/BillWang139967/zabbix_install/master/zabbix3.0.6/server/packages/zabbix-agent-3.0.6-1.el6.x86_64.rpm
#rpm -ivh zabbix-agent.rpm
#sh zabbix_agent.sh
```
安装agent时需要输入server端IP

安装zabbix_agent时会自动将iptables关闭，同样也可以如下设置:
```
#vim /etc/sysconfig/iptables  
-A INPUT -m state --state NEW -m tcp -p tcp --dport 10050 -j ACCEPT  
```