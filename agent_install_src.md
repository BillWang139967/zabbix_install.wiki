## agent 源码编译安装
## 下载
源码包所有下载包如下(PC打不开可以使用 手机/pad 打开哈)，平常下载包我就是使用pad进行下载
```
https://sourceforge.net/projects/zabbix/files/ZABBIX%20Latest%20Stable/
```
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