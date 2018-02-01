# zabbix server 进程说明

下面信息以容器中 zabbix 的进程为准 

> * 自身监控
>   * 自我监控(self-monitoring)——用于收集Zabbix系统内部的监控信息；
> * 配置及数据库相关
>   * 配置同步器(configuration syncer)——用于将配置文件中的配置信息同步到内存中缓存；
>   * 历史数据同步器(history syncer)——用于写历史数据表；
>   * 数据库看门狗(db watchdog)——该进程用于监视zabbix系统的数据库状态，当数据库状态变为不可用时，发送警告信息（服务器代理端不支持这类型进程）。
>   * 管家(housekeeper)——用于清理过期的历史数据的进程；
> * 采集信息相关
>   * 自动发现器(discoverer)——用于自动发现设备的进程；
>   * 轮询器(poller)——用于普通的被动监控项目的轮询；
>   * 服务器代理轮询(proxy poller)——用于服务器代理的被动轮询；
>   * 不可到达轮询器(unreachable poller)——用于轮询不可到达到的设备；
>   * HTTP 轮询器(http poller)——用于轮询web类的监控项目；
>   * Ping检查器(icmp pinger)——用于定期的进行ICMP PING检查；
>   * 陷入器(trapper)——用于处理主动采集、陷入以及分布式节点间或服务器代理的通信；
> * 处理数据相关
>   * 步骤(escalator)——用于处理动作中的步骤的进程；
>   * 定时器(timer)——用于处理触发器中与时间相关的函数和维护模式的进程；
> * 报警相关
>   * 报警器(alerter)——该类型的进程是用来发送报警通知的；












