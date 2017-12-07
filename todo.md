## todo
* [x] 将邮件报警程序直接集成到安装包中，这样部署后无需重新进行添加报警脚本等操作(20170608)
* [x] 更新 monit 程序，修复主机名无法 ping 通时，无法启动 monit 程序问题(20170608)
* [x] 更新 Dockerfile，修复原将修改容器中 /var/lib/php 权限放到 entrypoint.sh 导致启动后的 zabbix 登陆时因为权限导致无法保存 /var/lib/php/session 问题(20170815)