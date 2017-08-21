# 物理机下 zabbix server安装
## 环境
* centos6.5
## zabbix 服务端
```
#git clone https://github.com/BillWang139967/zabbix_install.git
#cd zabbix_install/zabbix3.0.*/server
#sh zabbix_server.sh
```

# FAQ
git clone 失败

现象
```
[root@localhost ~]# git clone https://github.com/BillWang139967/zabbix_install.git          
Initialized empty Git repository in /root/zabbix_install/.git/
error:  while accessing https://github.com/BillWang139967/zabbix_install.git/info/refs

fatal: HTTP request failed
```
解决方法
```
git config --global http.sslVerify false
```