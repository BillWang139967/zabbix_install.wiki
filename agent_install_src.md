## agent 源码编译安装
## 安装
### 添加用户群组
```
#groupadd zabbix
#useradd -g zabbix -m zabbix
```
### 解压安装包，编译安装
```
#tar -zxvf zabbix-3.0.4.tar.gz
#cd zabbix-3.0.4
#./configure --prefix=/usr/local/zabbix --enable-agent 
# make install
```
### 其他

* 将执行文件[原位置:/usr/local/zabbix/sbin/zabbix_agentd]放到 /usr/sbin/zabbix-agentd
* 将配置文件放到 /etc/zabbix
* 将启动文件放到 /usr/lib/systemd/system/(suse 12 & Centos 7)

启动文件模板如下
```
[Unit]
Description=Zabbix Monitor Agent
After=syslog.target network.target

[Service]
Type=simple
ExecStart=/usr/sbin/zabbix-agentd -f -c /etc/zabbix/zabbix_agentd.conf
User=zabbix
Group=zabbix
PrivateTmp=yes

[Install]
WantedBy=multi-user.target
```
## 管理服务
```
systemctl start zabbix-agentd
systemctl enable zabbix-agentd
```