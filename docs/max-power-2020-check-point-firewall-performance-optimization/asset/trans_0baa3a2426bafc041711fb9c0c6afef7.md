

| Blade | Process(es) | Purpose | Likely Reason |
| :--- | :--- | :--- | :--- |
| 防火墙 | fwd | 为域对象处理 DNS 查找 | 不安全, 等待 |
| IPSec VPN | vpnd | IKE P1/P2 协商, 未加速的 NAT-T 流量, 访客模式流量 | 不安全, 等待 |
| APCL** | rad | 未缓存的被分类为应用程序和小部件的网站 | 等待 |
| URLF** | rad | 未缓存的被分类为 URL 类别的网站 | 等待 |
| DLP | (多个) | 几乎所有基于进程的 | 不安全, 等待 |
| 反僵尸网络 | rad | 未缓存 IP 地址条目的信誉检查 | 等待 |
| 反病毒 | dlpu, rad | 存档/MD5 文件检查 | 不安全 |
| 威胁模拟*** | dlpu, ted | 未知可执行文件爆破 – 如果禁用“静态分析”，则会大幅增加 | 不安全, 新功能, 等待 |
| 威胁提取 | scrubd, scrub_cp_file_convertd | 从文档中删除任何活动内容 | 不安全, 新功能 |
| 身份感知**** | pdpd | 为访问角色对象形成用户到 IP 的映射 | 不安全, 等待 |
| 内容感知 | dlpda, cp_file_convertd | “DLP-lite” 和文件类型识别 | 新功能 |
| HTTPS 检查 | wstlsd, pkxld | 初始 HTTPS 协商, 非对称密钥计算 | 不安全, 等待 |

** 对于 APCL/URLF：仅当此屏幕上的“网站分类模式”设置为“Hold”时：

- 权限与管理员
- 蓄片
- 会话
- 修订版
- 标记
- 首选项
- 与 UserCenter 同步
- 常规
- 全局属性...
- 检查设置...
- 应用程序控制与 URL 过滤
- 高级设置...
- 应用程序控制 / URL 过滤设置
- 常规
- Check Point 在线
- 当 Web 服务不可用时阻止请求
- 网站分类模式：
- Hold - 在分类完成前阻止请求
- 后台 - 在分类完成前允许请求
- 自定义 - 根据服务配置不同设置
- URL 过滤：后台
- 社交网络小部件：后台
- 对社交网络小部件进行分类
- 确定 取消

图 11-152：APCL/URLF 网站分类模式

*** 对于威胁模拟，仅当在相关威胁防护配置文件的“威胁模拟...高级”下将“模拟连接处理模式”设置为“Hold”时，如下所示：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_408_0.png)

图 11-153：威胁模拟处理模式配置文件设置

**** 虽然防火墙身份感知进程 pdpd 可用的 CPU 周期不足不会直接影响用户的流量性能，但通过 AD 查询及时形成用户到 IP 地址的映射可能会滞后，并且由于缺乏身份，用户最初可能会被拒绝访问特权资源。在 R80.10+ 中，可以通过使用单独的 Identity Collector 软件将用户到 IP 映射的形成从防火墙上的 pdpd 安全服务器进程“外包”来避免这种情况。请参阅 sk108235：Identity Collector - 技术概述。

## 特例：DNS 和 rad 守护进程

资源顾问守护进程 (rad) 是前表中列出的许多常用蓄片的关键进程。rad 进程处理防火墙与 Check Point ThreatCloud 之间的交互，用于动态查找 URL 等内容；它需要可靠的 Internet 访问和及时的 DNS 响应，以避免用户流量出现潜在延迟。为确保 Gaia 中定义的所有 DNS 服务器均可访问并提供及时响应（rad 积极依赖此响应），请运行此快速测试：

- 在防火墙的专家模式下，运行 cat /etc/resolv.conf 并记录列出的 DNS 服务器。在我们的示例中，列出的 DNS 服务器将是 8.8.8.8 和 4.2.3.2。
- 现在，请确保列出的所有 DNS 服务器均可访问并使用 nslookup 命令及时响应，如下所示：

```
[Expert@fw:0]# nslookup
> server 8.8.8.8
Default server: 8.8.8.8
Address: 8.8.8.8#53
> www.shadowpeak.com
Server: 8.8.8.8
Address: 8.8.8.8#53
Non-authoritative answer:
www.shadowpeak.com canonical name = shadowpeak.com.
Name: shadowpeak.com
Address: 97.74.144.158
> server 4.2.3.2
Default server: 4.2.3.2
Address: 4.2.3.2#53
> www.shadowpeak.com
;; connection timed out; trying next origin
;; connection timed out; no servers could be reached
```

图 11-154：验证 rad 守护进程的 DNS 响应性

看到了吗？第二个 DNS 服务器的 IP 地址似乎有拼写错误（应为 4.2.2.2），请修复它！确保防火墙列表中的所有 DNS 服务器均正确且响应及时，否则 rad 守护进程经历的 DNS 解析延迟可能会传递到用户会话。防火墙本身 DNS 配置问题的另一个迹象是，在发起到防火墙的新 SSH 会话时，输入登录名与被提示输入密码之间出现长时间延迟。

如果“网站分类模式”已设置为 Hold，并且依赖 rad 守护进程的功能的用户遇到了不可接受的延迟（并且您已按上述详细说明成功测试了防火墙的 DNS 连接），则可以从 rad 进程收集更多统计信息以进行进一步故障排除。

命令是 rad_admin stats on (urlf|appi|malware|av)。启用后，运行 cpview 并选择 Advanced...RAD 以查看 ThreatCloud 交互统计信息：

```
CPVIEW.Advanced.RAD
----------------------------------------
Overview SysInfo Network CPU Software-blades Advanced
----------------------------------------
CPU-Profiler Memory CoreXL PrioQ Streaming RAD
- More info available by scrolling up ----------------------------------------
RAD Statistics Up Time 3 days, 05:53:51
----------------------------------------
Name                                         APPI   AB   AV   URLF
Found in LDB                                 N/A    N/A  N/A  0
Sent to Site                                 N/A    N/A  N/A  0
Round Trip (ms)                              N/A    N/A  N/A  0
Hit Count                                    N/A    N/A  N/A  0
Miss Count                                   N/A    N/A  N/A  0
Error Count                                  N/A    N/A  N/A  0
Cache Size (bytes)                           N/A    N/A  N/A  0
Max Cache Size (bytes)                       N/A    N/A  N/A  0
Cache Total Host Records                     N/A    N/A  N/A  0
Max Cache Total Host Records                 N/A    N/A  N/A  0
Avg Family Size                              N/A    N/A  N/A  0
Max Family Size                              N/A    N/A  N/A  0
- More info available by scrolling down ----------------------------------------
```

图 11-155：rad 守护进程统计信息

## 其他 rad 守护进程大用户群可扩展性问题

需要注意的另一个涉及 rad 守护进程的情况是：如果启用了 URL 过滤且 rad 守护进程似乎始终消耗大量 CPU 时间，则可能是 URL 过滤缓存不断溢出。此缓存默认最大容量为 20,000 个条目（通常足以支持多达 1,000 名用户），如果溢出，整个缓存将被清除，从而导致 rad 守护进程在重新填充缓存时向 Check Point ThreatCloud 发起大量 URL 过滤查询。如果缓存不断溢出，可能会导致 `rad` 守护进程持续高 CPU 使用率，并且如果“网站分类模式”设置为“Hold”，会导致用户 Web 流量出现明显延迟。可以使用以下命令检查当前的 URL 过滤缓存利用率：`fw tab -t urlf_cache_tbl -s`

```
[Expert@fw:0]# fw tab -t urlf_cache_tbl -s
HOST       NAME             ID #VALS #PEAK #SLINKS
localhost  urlf_cache_tbl   89   934    0      0
[Expert@fw:0]#
```

图 11-156：检查 URL 过滤缓存利用率

除非您确定防火墙中正在发生这种溢出情况，否则不应将 URL 过滤缓存大小从默认的 20,000 增加。要修改 URL 过滤缓存大小，请参阅：sk90422：如何修改 URL 过滤缓存大小？

就其本质而言，`rad` 进程是单线程的。在拥有极大量上网用户的环境中，原始单线程 `rad` 实现可能无法跟上用户请求的洪流，即使是在功能最强大的防火墙上也是如此。很高兴地报告，在 R80.30 Jumbo Take 107+ 中，`rad` 守护进程实现现在是多线程的，可以同时利用多个核心，而不仅仅是一个。此外，`rad` 守护进程遇到的任何问题的简洁日志将记录在文件 `$FWDIR/log/rad_events` 中。有关更多信息，请参阅 sk163793：如何扩展请求/响应 RAD 处理速率。

## HTTPS 检查

如果您已读到本章的此部分，并且仍看到至少 10% 的流量在 CPASXL 路径中由活动流处理，那么您几乎可以肯定已启用 HTTPS 检查（有时称为“TLS 检查”）。HTTPS 检查是一项功能，允许防火墙对您内部用户出站的 HTTPS 保护连接执行成功的“中间人”攻击，以

