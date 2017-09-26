## zabbix server 3.0.6

> * [zabbix server 物理机安装(Centos6.5)](https://github.com/BillWang139967/zabbix_install/wiki/server_install)
> * [zabbix server docker(有网环境)](https://github.com/BillWang139967/zabbix_install/wiki/server_docker)
> * [zabbix server docker(离线环境)](https://github.com/BillWang139967/zabbix_install/wiki/server_offline_docker)

## zabbix agent

> * [zabbix agent Centos 6.5](https://github.com/BillWang139967/zabbix_install/wiki/agent_centos)
> * [zabbix agent suse 12](https://github.com/BillWang139967/zabbix_install/wiki/agent_suse)
> * [zabbix agent 源码编译安装](https://github.com/BillWang139967/zabbix_install/wiki/agent_install_src)
> * [zabbix agent 常用技巧](https://github.com/BillWang139967/zabbix_install/wiki/agent_skill)

## 部署

* [一键进行部署所有 zabbix agent/server](https://github.com/BillWang139967/zabbix_install/wiki/onekey_deploy)

## 其他
> * [安装包说明](https://github.com/BillWang139967/zabbix_install/wiki/packages)
> * [容器中检查服务状态](https://github.com/BillWang139967/zabbix_install/wiki/check_service)
> * [zabbix agent 常用配置](https://github.com/BillWang139967/zabbix_install/wiki/agentd_config)
> * [Linux agent key](https://github.com/BillWang139967/zabbix_install/wiki/agent_key)
> * [收藏内容](https://github.com/BillWang139967/zabbix_install/wiki/mark)

## 更新内容

> * [*]将邮件报警程序直接集成到安装包中，这样部署后无需重新进行添加报警脚本等操作(20170608)
> * [*]更新 monit 程序，修复主机名无法 ping 通时，无法启动 monit 程序问题(20170608)
> * [*]更新 Dockerfile，修复原将修改容器中 /var/lib/php 权限放到 entrypoint.sh 导致启动后的 zabbix 登陆时因为权限导致无法保存 /var/lib/php/session 问题(20170815)
