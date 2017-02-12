# 简介
本容器提供以下服务
> * zabbix server at port 10051.
> * Zabbix Web UI at port 80 (e.g. http://$container_ip )
> * Zabbix Agent.
> * MySQL instance supporting Zabbix, user is zabbix and password is zabbix.
> * Monit deamon managing the processes (http://$container_ip:2812, user 'myuser' and password 'mypassword').

# 运行容器
```
#docker run -d -p 10051:10051 -p 80:80 -p 2812:2812 --name zabbix meetbill/zabbix
```
执行上述命令后，会拉取`meetbill/zabbix`镜像，并指定启动后的容器名字为`zabbix`，启动容器后，会花费一点儿时间初始化数据库，可以通过下面命令查看初始化数据库进度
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