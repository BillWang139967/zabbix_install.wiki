# 简介
<!-- vim-markdown-toc GFM -->
* [1 系统准备](#1-系统准备)
* [2 离线安装 docker](#2-离线安装-docker)
    * [2.1 下载并导入 zabbix 镜像](#21-下载并导入-zabbix-镜像)
    * [2.2 运行容器](#22-运行容器)
    * [2.3 访问 zabbix](#23-访问-zabbix)
* [3 以 host 方式启动容器](#3-以-host-方式启动容器)
* [4 导出 zabbix 镜像](#4-导出-zabbix-镜像)

<!-- vim-markdown-toc -->

## 1 系统准备
> * centos7.3

## 2 离线安装 docker

安装 docker 可以查看 [手册](https://github.com/BillWang139967/op_practice_book/blob/master/doc/cloud/docker.md) 中 docker 安装部分

### 2.1 下载并导入 zabbix 镜像

`注意：百度云上镜像可能不是最新的镜像，最好是在有网环境下直接导出新的镜像进行离线使用`

[百度云下载](http://pan.baidu.com/s/1eRLTLbO) 密码：b0w5

导入镜像
```
#docker load -i zabbix3.0.6_20171026.tar
```
### 2.2 运行容器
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
> * `-v /var/lib/zabbix:/var/lib/mysql` 将 mysql 数据存储在本地目录 /var/lib/zabbix 中
> * `-v /etc/zabbix/alert:/etc/zabbix/alert` 可以在此目录配置邮件监控发送邮箱配置

```
#docker logs -f zabbix
-------------------------------------------------------------- 出现以下内容初始化 OK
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
### 2.3 访问 zabbix

访问`http://IP:10080`进行访问 zabbix

## 3 以 host 方式启动容器 

容器和主机共用网络资源，使用宿主机的IP和端口

```
#docker run -d --network=host --restart always  -v /var/lib/zabbix/:/var/lib/mysql -v /etc/zabbix/alert:/etc/zabbix/alert --name zabbix meetbill/zabbix
```

对于 zabbix 来说是个比较好的选择，因为 zabbix 容器使用这种方式时，物理机器的 zabbix agent 无需连接 zabbix 的容器 IP

## 4 导出 zabbix 镜像

```
docker save -o zabbix3.0.6_20171026.tar meetbill/zabbix
```
