

**rad_admin stats on (urlf|appi|malware|av)**
启用 rad 守护进程 ThreatCloud 交互统计信息
页: 410

**sadf**
将 sar 数据导出为 XML 或数据库格式
页: 463

**sar**
系统活动报告器 – 查看 Gaia OS 统计信息
页: 139, 141, 459, 459, 461, 467

**sar -A**
查看所有 sar 统计信息
页: 460, 468

**sar -f /var/log/sa/sa19 -s 13:30:00 -P ALL**
查看历史 sar 数据
页: 461, 468

**sar -n EDEV**
查看包括错误/丢包/溢出在内的历史扩展网络接口统计信息
页: 139, 179, 468

**sar -P ALL**
查看各个核心利用率
页: 140, 461, 468

**sar -u**
显示汇总 CPU 利用率
页: 52

/sbin/cpuinfo
显示 SMT/超线程状态
页: 175, 222, 240

set interface ethX rx-ringsize X
设置接口 RX 环大小 (clish)
页: 199, 200

show route
显示 Gaia 路由表 (clish)
页: 92

show routed cluster-state detailed
显示 ClusterXL 故障切换时间线 (clish)
页: 156, 470

show route summary
显示路由表中路由的来源 (clish)
页: 91

sim affinity -a
设置 SecureXL 以管理接口亲和性
页: 222

sim affinity -s
通过 SecureXL 设置手动接口亲和性
页: 222

strace
跟踪进程系统调用执行 (未包含在 Gaia OS 中)
页: 121

**tc -s qdisc show**
验证所有接口的当前 FIFO 排队策略
页: 182

**tcptraceroute**
发送基于 TCP 的 traceroute 以测试路由和策略，代替 **ping**
页: 325, 326

**top**
实时监控 Gaia 进程、内存和 CPU 利用率
页: 117, 120, 121, 124, 141, 143, 174

**top -b -d 5 -n 720 > outputfile**
以批处理模式运行 top 命令
页: 143

**tracepath**
确定网络路径中的最小 MTU
页: 339

**traceroute**
跟踪网络路径
页: 44

**uptime**
检查 Gaia 系统运行时间
页: 48, 118, 180, 330

**vpn 加速**
启用/禁用 SecureXL IPSec VPN 加速
页: 343, 344, 345

## vpn show_tcpt

显示使用性能影响的“访客模式”增强功能的 VPN 用户
页: 397

## vpn tu mstats

监控多核 IPSec VPN (R80.10+) 的隧道统计信息
页: 330

## vpn tu tlist

监控多核 IPSec VPN (R80.10+) 的隧道统计信息
页: 330

## watch -d netstat -ni

监控网络计数器状态
页: 209

## 有用的 tcpdump 过滤器

tcpdump -vn -s 1500 -i (interface) 'ether[20:2] == 0x200'
使用解码捕获 Cisco Discovery Protocol (CDP) 数据包
页: 45

tcpdump -vn -s 1500 -i (interface) ether proto 0x88cc
使用解码捕获链路层发现协议 (LLDP) 数据包
页: 47

tcpdump -eni (interface) icmp and not icmp[0]=0 \
and not icmp[0]=8
捕获所有与 ping 测试流量无关的 ICMP 数据包
页: 106

tcpdump -eni any '((ip[6:2] > 0) and (not ip[6] = 64))'
OR
tcpdump -eni any "ip[6:2] & 0x1fff!=0"
仅捕获 IP 片段，显示 MAC 地址
页: 250

tcpdump -c100 -eni (interface) not ether proto 0x0800 \
and not ether proto 0x0806
仅捕获非 IPv4 数据包
页: 210

tcpdump -c 100 -eni (interface) not vlan
仅捕获未标记/本机流量
页: 212

tcpdump -vvv -ni (interface) stp
捕获交换机 BPDU 帧
页: 86

tcpdump -c100 -eni (interface) vlan
仅捕获 802.1q 标记流量
页: 211

tcpdump -c 100 -eni (interface) vlan and not \
" (ether[14:2] & 0x0fff = 4 or ether[14:2] & 0x0fff = 8 \
or ether[14:2] & 0x0fff = 96 )"
捕获未标记为已知 VLAN 4、8 或 96 的流量
页: 211

## 网络命令 – Cisco IOS

- **no lldp transmit**
  禁用在 Cisco 上发送 LLDP 流量
  页: 63

- **no lldp receive**
  禁用在 Cisco 上接收 LLDP 流量
  页: 63

- **service unsupported-transceiver**
  允许与某些基于 Mellanox 的网卡协同工作
  页: 63

- **set spantree portfast**
  将 Cisco 交换机端口设置为 portfast 模式
  页: 88

- **show buffers**
  显示包括丢包在内的 Cisco 缓冲区统计信息
  页: 48, 180

- **show cdp neighbors**
  通过 Cisco Discovery Protocol 显示相邻 Cisco 设备
  页: 47

- **show interface**
  显示 Cisco 接口计数器
  页: 48

- **show lldp neighbors**
  通过链路层发现协议显示相邻设备
  页: 47

- **show proc cpu**
  显示 Cisco CPU 利用率
  页: 48

- **show proc mem**
  显示 Cisco 内存利用率
  页: 48

- **show run interface (interface)**
  显示包括 portfast 状态在内的接口信息 (Cisco)
  页: 88

- **show spanning-tree detail**
  显示 Cisco STP 状态 – 详细
  页: 87

- **show spanning-tree summary**
  显示 Cisco STP 状态 – 摘要
  页: 87

- **show version**
  显示包括运行时间在内的 Cisco 常规信息
  页: 48, 69

- **spanning-tree portfast**
  在交换机端口上启用 STP portfast 模式 (Cisco)
  页: 88

![](img/5214c9d373b0b50ce0e82c177e1d30e2_514_0.png)

## Timothy C. Hall, CISSP

Hall 先生从事网络安全工作已有 20 多年，并自 1997 年起使用 Check Point 产品。作为 CheckMates 用户社区的长期顶级贡献者（发帖超过 1,400 篇），Hall 先生经常将其专业知识用于解决全球 Check Point 用户发布的问题。

本书通过发现、分析和修复的过程，探讨了 Check Point (R) 防火墙上性能相关问题的典型原因。本第三版已针对版本 R80.30 和 Gaia 内核 3.10 进行了全面更新，您将了解：

- ~ 常见 OSI 第 1-3 层性能问题
- ~ Gaia OS 优化
- ~ ClusterXL 运行状况评估
- ~ CoreXL & SecureXL 调优
- ~ 访问控制策略优化
- ~ IPsec VPN 性能增强
- ~ 威胁预防策略优化
- ~ 主动流式传输和 HTTPS 检查
- ~ 大象流/高负载连接
- ~ 诊断间歇性性能问题
- ~ 设置主动性能相关警报

