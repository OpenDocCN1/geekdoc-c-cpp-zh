

我们系统的交换机，因此所有物理网络接口均设置为此交换机的端口，以连接其他外部物理网络设备。所有 VM 和 Hypervisor 通过虚拟网卡连接到 Open vSwitch 的内部端口，然后连接到外部物理网络设备。我们在该主机上安装 OSSEC 2.8 版 (HIDS) 和 Snort 2.9.6.0 版 (NIDS)，分别在我们的系统中模拟 HIDM 和 NIDM。OSSEC 收集 Hypervisor 生成的日志文件。此外，OSSEC 客户端代理部署在每个 VM 上，以便由代理传输客户操作系统生成的日志文件。所有通过 Open vSwitch 所有端口的流量都将转发到 Snort 的指定虚拟网络接口。该虚拟网络接口未分配 IP 地址，以避免被攻击者发现。

## 4.2 实验结果

实验模拟攻击者在云中实施不同类型的攻击。在实验中，选定的漏洞总数为 10 个。这些漏洞在不同类型的攻击和攻击方法上的利用已在系统上成功执行。攻击类型列于表 1 中。每种攻击方法包含若干用于测试的选定漏洞。例如，在 CVE-2014-4014 中，我们测试了从外部主机到 Hypervisor、从外部主机到 VM 以及从 VM 到其他 VM 的攻击。由于我们的实验仅模拟了针对云服务的恶意攻击，而未模拟正常用户的行为，因此拟议系统中无法评估误报率。

从表 2 可以看出，U2R 的检测率较低。这可能是因为系统时间段太短，无法捕捉 HIDM 的不当行为。DoS 攻击的检测率也较低，因为在我们的实验中，选定的漏洞是新披露的。在总体检测率中，可以看出 HIIDS 的检测率比其他两种 IDS 至少高 10%。根据表 3，我们发现我们的系统在检测 R2L 类型攻击方面具有优势，但在 U2R 类型中仅有 50% 的检测率。DoS 攻击的检测还需要进一步增强。

此外，由于我们的实验中使用的样本数量较少，HIIDS 和 NIDS 的检测率可达 100%。事实上，HIIDS 和 NIDS 的 NIDM 检测 R2L 类型的检测率较高，但 HIDS 对此类攻击的检测率较低。对于 U2R 类型，由于攻击者已获得合法用户的权限，他可以通过加密通信远程利用操作系统的漏洞，然后对 root 执行特权提升攻击。NIDS 无法检测加密数据包，因此此类攻击的检测率可能降至 0。相比之下，HIIDS 和 HIDS 可以有效检测 U2R，因为它们的检测方法以及与操作系统的集成。通过实验结果可以看出，HIIDS 保留了 NIDS 和 HIDS 的优势，并可以避免它们的缺点。

最后，我们考虑在 Hypervisor 上执行 HIIDS 所需的资源。假设云环境总共有 M 台物理主机。每台物理主机上运行一个 Hypervisor 和最多 N 个 VM。值得注意的是，我们在每个 VM 中部署一个轻量级代理，仅将日志文件传回主程序，因此代理不需要进行分析，只需少量 CPU 资源。因此，我们的系统在每台物理主机上所需的资源量几乎接近一个 HIDS 加一个 NIDS。但如果在所有 VM 和 Hypervisor 上部署 HIDS，系统需要安装 M(N+1) 个 HIDS。此外，我们的系统将 NIDM 和 HIDM 警报集成为一致的格式。

### 表 1. 实验中选定的漏洞

| 攻击类型 | 攻击方法 | 选定的漏洞 |
| :--- | :--- | :--- |
| 远程到本地 (R2L) | 从外部主机到 VM 的攻击 从 VM 到其他 VM 的攻击 | 1. CVE-2008-4250，Microsoft Server Service 相对路径栈损坏 2. OSVDB-ID: 62134，EasyFTP Server CWD 命令栈缓冲区溢出 3. 字典攻击 |
| 用户到 root (U2R) | 从内部主机到 Hypervisor 的攻击 从外部主机到 VM 的攻击 从 VM 到其他 VM 的攻击 | 1. CVE-2014-4014，Linux Kernel - 本地特权提升 PoC (gid) 2. CVE-2013-2094，Ubuntu 12.04 LTS_x64- perf_swevent_init 内核本地 root 漏洞利用 |
| 拒绝服务 (DoS) | 从内部主机到 Hypervisor 的攻击 从外部主机到 VM 的攻击 从 VM 到其他 VM 的攻击 | 1. CVE-2014-4927，ACME micro_httpd - DoS 2. CVE-2014-0226，Apache 2.4.7 mod_status 记分板处理竞争条件 3. OSVDB-ID: 104019，GoAhead Web Server 3.1.x DoS 4. CVE-2001-0414，EXPLOIT ntpd 溢出尝试 5. CVE-1999-0016，Land IP DoS |

### 表 2. HIDS、NIDS 和 HIIDS 的检测率

| IDS 类型 | R2L | U2R | DoS | 总计 |
| :--- | :--- | :--- | :--- | :--- |
| HIDS | 33% | 50% | 20% | 30% |
| NIDS | 100% | 0% | 40% | 50% |
| HIIDS | 100% | 50% | 40% | 60% |

### 表 3. HIIDS 对三种攻击方法的检测率

| 攻击方法 | R2L | U2R | DoS |
| :--- | :--- | :--- | :--- |
| 从内部主机到 Hypervisor 的攻击 | - | 50% | 40% |
| 从外部主机到 VM 的攻击 | 100% | 50% | 40% |
| 从 VM 到其他 VM 的攻击 | 100% | 50% | 40% |

## 5 结论

针对云 IaaS 服务，我们提出了一种基于 Hypervisor 的集成 IDS。该系统可以及时监控虚拟机与 Hypervisor 之间的通信。此外，我们的系统适用于检测三种常见的攻击方法。我们还进行了一项仿真实验来测试该架构的可行性。实验结果表明，HIIDS 的检测率高于 HIDS 和 NIDS。此外，HIIDS 可以保留 NIDS 和 HIDS 的优势，并避免它们的缺点。虽然 NIDM 和 HIDM 的警报已在我们的系统中集成，但我们计划在未来提出一种算法，通过参考这两类警报来自动检索攻击尝试。例如，NIDM 发出的警报大多是误报，而 HIDM 发出的警报具有更高的准确率。通过使用相互验证集成这两类警报可以有效降低误报率。

## 参考文献

- 1. Mell, P., Grance, T.: 云计算的 NIST 定义。在：http://csrc.nist.gov/publications/nistpubs/800-145/SP800-145.pdf
- 2. Modia, C., Patela, D., Borisaniyaa, B., Patela, H., Patela, A., Rajarajan, M.: 云中入侵检测技术综述。在：网络与计算机应用杂志，第 36 卷，第 42-57 页 (2013)
- 3. Scarfone, K.A., Mell, P.M.: 入侵检测与防御系统 (IDPS) 指南。在：http://www.nist.gov/custom/get_pdf.cfm?pub_id=50951
- 4. Cox, P.: 云计算环境中的入侵检测。在：http://searchcloudcomputing.techtarget.com/tip/Intrusion-detection-in-a-cloud-computing-environment
- 5. Vieira, K., Schuler, A., Westphall, C.B., Westphall, C.M.: 网格和云计算的入侵检测。在：IEEE IT 专业杂志，第 12 卷，第 38-43 页 (2010)
- 6. Xu, J., Arshad, J., Towend, P.: 云集成入侵检测与严重性分析的抽象模型。在：国际云应用与计算杂志，第 1 卷，第 1-16 页 (2011)
- 7. Roschke, S., Cheng, F., Meinel, C.: 可扩展且与虚拟化兼容的 IDS 管理架构。在：第五届信息保障与安全国际会议 (IAS)，第 2 卷，第 130-134 页 (2009)
- 8. Hamad, H., Al-hoby, M.: 云网络中将入侵检测作为服务进行管理。在：国际计算机应用杂志，第 41 卷，第 35-40 页 (2012)
- 9. Garfinkel, T., Rosenblum, M.: 基于虚拟机内省的入侵检测架构。在：网络与分布式系统安全研讨会论文集，第 191-206 页 (2003)

