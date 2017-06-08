# 简介
zabbix server 容器(meetbill/zabbix)提供以下服务

> * zabbix 服务端(端口为10051)
> * Zabbix Web 端口为80 (e.g. http://$container_ip )
> * MySQL instance supporting Zabbix, 用户为 `zabbix` 密码为`zabbix`
> * Monit deamon managing the processes (http://$container_ip:2812, user 'myuser' and password 'mypassword').

# 安装docker

安装docker可以查看[手册](https://billwang139967.gitbooks.io/op_practice_book/content/)中docker部分

# 运行容器
```
#mkdir -p /mnt/mysql/
#docker run -d  \
-p 10051:10051 \
-p 80:80 \
-p 2812:2812 \
-v /var/lib/zabbix/:/var/lib/mysql \
-v /etc/zabbix/alert:/etc/zabbix/alert \
--name zabbix meetbill/zabbix
```
执行上述命令后，会拉取`meetbill/zabbix`镜像，并指定启动后的容器名字为`zabbix`，启动容器后，会花费一点儿时间初始化数据库，可以通过下面命令查看初始化数据库进度

同时运行容器时加 
> * `-v /var/lib/zabbix:/var/lib/mysql` 将mysql数据存储在本地目录 /var/lib/zabbix 中
> * `-v /etc/zabbix/alert:/etc/zabbix/alert` 可以在此目录配置邮件监控发送邮箱配置

```
#docker logs -f zabbix
--------------------------------------------------------------出现以下内容初始化OK
Generated unique Monit id 9aef6cea978e42756e4e711fbd5a6d58 and stored to '/root/.monit.id'
Starting Monit 5.14 daemon with http interface at [*]:2812
```

# 连接容器
```
# docker exec -i -t zabbix /bin/bash
```
# 牛刀小试
**使用zabbix_server docker容器监控物理机(本机)**
```
(1)物理机器安装 zabbix_agent 时,配置 zabbix_server 的 IP 为 zabbix_server 的容器IP(docker inspect -f '{{.NetworkSettings.IPAddress}}' zabbix)
(2)zabbix server 配置物理机器的IP为(172.17.0.1)
```
