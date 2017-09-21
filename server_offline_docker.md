# 简介
## (1)系统准备
> * centos7.3

## (2)离线安装 docker

安装docker可以查看[手册](https://billwang139967.gitbooks.io/op_practice_book/content/doc/cloud/docker.html)中 docker 安装部分

## (3)下载并导入 zabbix 镜像

`注意:百度云上镜像可能不是最新的镜像，最好是在有网环境下直接导出新的镜像进行离线使用`

[百度云下载](http://pan.baidu.com/s/1eRLTLbO) 密码：b0w5

导入镜像
```
#tar -zxvf zabbix_docker_offline3.0.6.tar.gz
#docker load -i zabbix_docker_offline3.0.6/zabbix3.0.6.tar
```
## (4)运行容器
```
#docker run -d  \
--restart always \
-p 10051:10051 \
-p 10080:80 \
-p 2812:2812 \
-v /var/lib/zabbix/:/var/lib/mysql \
-v /etc/zabbix/alert:/etc/zabbix/alert \
--name zabbix meetbill/zabbix
```
执行上述命令后，会使用 `meetbill/zabbix` 镜像，并指定启动后的容器名字为 `zabbix`，启动容器后，会花费一点儿时间初始化数据库，可以通过下面命令查看初始化数据库进度

同时运行容器时加 
> * `-v /var/lib/zabbix:/var/lib/mysql` 将mysql数据存储在本地目录 /var/lib/zabbix 中
> * `-v /etc/zabbix/alert:/etc/zabbix/alert` 可以在此目录配置邮件监控发送邮箱配置

```
#docker logs -f zabbix
--------------------------------------------------------------出现以下内容初始化OK
Running Monit... 
'mysqld' process is not running
 New Monit id: 82f51c8f1808824fa723284546da261e
 Stored in '/root/.monit.id'
Starting Monit 5.22.0 daemon with http interface at [*]:2812
'98a2937cc0ee' Monit 5.22.0 started
'mysqld' trying to restart
'mysqld' start: '/sbin/service mysqld start'
'mysqld' process is running with pid 567
'zabbix-server' start: '/sbin/service zabbix-server start'
'nginx' start: '/sbin/service nginx start'
'php-fpm' trying to restart
'php-fpm' start: '/sbin/service php-fpm start'
'php-fpm' process is not running
'php-fpm' process is running with pid 670
```
### (5)访问zabbix

访问`http://IP:10080`进行访问zabbix
