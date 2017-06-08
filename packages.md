# 安装包说明

本安装程序只安装3.0.x 版本

如何更新此项目为zabbix3.0.6 以上版本
```
[root@meetbill zabbix3.0.6]# tree 
.
├── agent
│   └── zabbix_agent.sh
└── server
    ├── conf
    │   ├── mysql
    │   │   └── my.cnf
    │   ├── nginx
    │   │   └── nginx.conf
    │   ├── php
    │   │   ├── php.ini
    │   │   └── www.conf
    │   └── zabbix
    │       ├── zabbix.conf.php
    │       └── zabbix_server.conf
    ├── Dockerfile
    ├── env
    │   └── lnmp.repo
    ├── packages
    │   ├── monit
    │   │   └── monit
    │   ├── zabbix-agent-3.0.6-1.el6.x86_64.rpm[需更新]
    │   ├── zabbix-get-3.0.6-1.el6.x86_64.rpm[需更新]
    │   ├── zabbix-server-mysql-3.0.6-1.el6.x86_64.rpm[需更新]
    │   ├── zabbix-web-3.0.6-1.el6.noarch.rpm[需更新]
    │   └── zabbix-web-mysql-3.0.6-1.el6.noarch.rpm[需更新]
    ├── scripts
    │   ├── alerts
    │   │   ├── alert.ini_tpl
    │   │   └── alerts.py
    │   ├── docker
    │   │   ├── create.sql.tar.gz[docker使用,需更新]
    │   │   ├── entrypoint.sh
    │   │   └── monitrc
    │   └── install
    │       ├── entrypoint.sh
    │       └── monitrc
    ├── zabbix_server.sh
    └── zabbix.tar.gz[需更新]
```
# 需要更新列表
> * zabbix 相关rpm包 [下载地址](http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/)
> * create.sql.tar.gz
docker使用,此文件在物理机安装后的(/usr/share/doc/zabbix-server-mysql-3.0.6)目录，需要使用gunzip解压，使用centos6.5 docker时，没有此目录，同时无法使用unzip命令，需要打为create.sql.tar.gz 包
> * zabbix.tar.gz
## zabbix.tar.gz 更新方法
zabbix.tar.gz 组成部分
```
    zabbix3.0.x 源码包下载 源码包中 zabbix-3.0.x/frontends/php
    graphtrees
    中文字库(zabbix-3.0.x/frontends/php/fonts/DejaVuSans.ttf)
```
更新步骤
```
(1)将zabbix3.0.x 源码包下载，并将 zabbix-3.0.x/frontends/php 拷贝出来后重命名为zabbix-3.0.x
(2)【非必须】根据[graphtrees](https://github.com/BillWang139967/graphtrees)将 graphtrees 添加到目录中
(3)【非必须】将旧项目中的fonts/DejaVuSans.ttf拷贝到新的zabbix-3.0.x
(4)将新的zabbix-3.0.x目录打包为zabbix.tar.gz
```