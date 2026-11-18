

## 实验环境 - GPU 测试用例

主要实验是三种常见虚拟化监控程序之间的性能比较。实验旨在比较使用 1 个 CPU 或 4 个 CPU 的虚拟机的性能，以查看虚拟机中使用的 CPU 数量是否会影响 GPU 性能。我还通过比较原生机器和虚拟机的性能，展示了 PCI 直通导致 GPU 性能下降了多少。然后，我展示了哪一种在 PCI 直通下的 GPU 性能优于其他。

下表显示 PCI 直通对 C2050 和 C2070 可行，但目前在 KVM 中尚不可行。由于物理机 CPU 为 4 核，此处未进行 1 核 CPU 的实验。

表 1. 硬件/软件规格

| | K20 | C2050-C1 | C2075-KVM | C2075-XEN |
|---|---|---|---|---|
| CPU | Intel(R) Xeon(R) CPU X5660 @ 2.80GHz 3.33GHz | Intel(R) Core(TM) i7 CPU 920 @ 2.67GHz 950 | Intel(R) Xeon(R) CPU X5650 @ 2.67GHz 2.13GHz | Intel(R) Xeon(R) CPU X5650 @ 2.67GHz 2.13GHz |
| CPU 核心数 | 4 | 8 | 4 | 4 |
| 内存 | 18 GB | 6 GB | 24 GB | 14 GB |
| 操作系统 | CentOS 6.4 | CentOS 6.4 | CentOS 6.4 | CentOS 6.4 |
| 磁盘 | 6.4 GB | 6.4 GB | 6.2 GB | 6.2 GB |
| Linux 内核 | 2.6.32-358.6.2.el6.x86_64 | 2.6.32-358.6.2.el6.x86_64 | 3.2.51 (VMware ESXi 5.1) | 3.2.51 (VMware ESXi 5.1) |
| 监控程序 | NONE | NONE | VMware ESXi 5.1 / KVM | VMware ESXi 5.1 / Xen 4.1.3 |
| 虚拟化 | NONE | NONE | Full / Full | Full / Full |
| GPU | Tesla K20 | Tesla C2070 | Tesla C2075 / Tesla C2070 / Tesla C2050 | Tesla C2075 / Tesla C2070 / Tesla C2050 |

表 2. 虚拟机硬件/软件规格 - 第 1 部分

| | 2075-KVM-vm01 | 2075-XEN-vm01 |
|---|---|---|
| 虚拟机主机名 | 2075-KVM-vm01 | 2075-XEN-vm01 |
| CPU 核心数 | 14 | 14 |
| 内存 | 14 GB | 14 GB |
| 磁盘 | 16 GB | 16 GB |
| 操作系统 | CentOS 6.4 | CentOS 6.4 |
| 监控程序 | KVM | Xen 4.1.3 |
| GPU | Tesla C2075 | Tesla C2075 / Tesla C2070 / Tesla C2050 |

表 3. 虚拟机硬件/软件规格 - 第 2 部分

| | VWIB-1-vm01 | VWIB-1-vm02 | VWIB-2-vm01 | VWIB-2-vm02 |
|---|---|---|---|---|
| 虚拟机主机名 | VWIB-1-vm01 | VWIB-1-vm02 | VWIB-2-vm01 | VWIB-2-vm02 |
| CPU 核心数 | 2 | 2 | 2 | 2 |
| 内存 | 2 GB | 2 GB | 2 GB | 2 GB |
| 磁盘 | 16 GB | 16 GB | 16 GB | 16 GB |
| 操作系统 | CentOS 6.4 | CentOS 6.4 | CentOS 6.4 | CentOS 6.4 |
| 监控程序 | VMware ESXi 5.1 | VMware ESXi 5.1 | VMware ESXi 5.1 | VMware ESXi 5.1 |
| GPU | Tesla C2075 / Tesla C2070 / Tesla C2050 | Tesla C2075 | Tesla C2050 | Tesla C2070 |

表 4. PCI 直通工作情况（V：通过，X：失败。）

| | 原生 | VMware ESXi 5.1 | KVM | XEN |
|---|---|---|---|---|
| CPU 1 核 | X | V | V | |
| GPU C2075 | | V | V | |
| GPU C2075 , 核心 | V | | V | V |
| GPU C2070 | | V | X | V |
| GPU C2070 , 核心 | X | | | |
| GPU C2070 , 核心, V | | V | X | V |
| GPU C2070 , 核心, X | | V | X | V |
| GPU C2050 | | V | X | |
| GPU C2050 , 核心 | V | | X | V |

### 4.2 结果与讨论

我们的每个测试结果均为 10 次运行后的平均结果。GPU 测试旨在测试七个 SDK 程序并计算总时间。

结果与讨论 - GPU 测试用例。我们设置了八个对比基准：alignedTypes、asyncAPI、BlackScholes、clock、convolutionSeparable、fastWalshTransform、matrixMul、Bandwidthtest。前七个基准是 CUDA SDK 的移植版。从该套件的基准中，我们选取了 7 个代表性的 SDK 基准，它们的计算负载和数据大小各不相同，并使用了不同的 CUDA 特性。这些基准使用默认设置执行。所有 SDK 基准的执行时间均使用 CentOS 中的 time 命令测量。下表显示了每个基准的数据传输大小。

表 5. 基准的数据传输

| SDK 名称 | 数据传输 |
|---|---|
| Aligned Types | 100KB |
| Async API | 128.00MB |
| Black Scholes | 76.28MB |
| Clock Blocks | 100KB |
| Convolution Separable | 36.00MB |
| Convolution Transform | 36.00MB |
| Matrix Mul | 256.00KB |

- 用例 1：我们测试了“VMware ESXi 5.1”、“KVM”、“XEN”监控程序环境；主机相同，配备 1 核 CPU 和 Tesla C2075 GPU。

- 用例 2：我们测试了“原生”、“VMware ESXi 5.1”、“KVM”、“XEN”监控程序环境；主机相同，配备 4 核 CPU 和 Tesla C2075 GPU。

![](img/207b1156b3e1975e9436d1783250becc_1504_0.png)

图 4. GPU 直通用例 1、2

- 用例 3：我们测试了 VMware ESXi 5.1、XEN 监控程序环境；主机相同，配备 1 核 CPU 和 Tesla C2070 GPU。

- 用例 4：我们测试了原生、VMware ESXi 5.1、XEN 监控程序环境；主机相同，配备 4 核 CPU 和 Tesla C2070 GPU。

![](img/207b1156b3e1975e9436d1783250becc_1504_1.png)

图 5. GPU 直通用例 3、4

- 用例 5：我们测试了 VMware ESXi 5.1、XEN 监控程序环境；主机相同，配备 1 核 CPU 和 Tesla C2050 GPU。

- 用例 6：我们测试了原生、VMware ESXi 5.1、XEN 监控程序环境；主机相同，配备 4 核 CPU 和 Tesla C2050 GPU。

![](img/207b1156b3e1975e9436d1783250becc_1505_0.png)

图 6. GPU 直通用例 5、6

接下来，用例 7 和用例 8 测试在运行 CUDA 时，具有不同 GPU 型号组合的虚拟机性能。

- 用例 7：我们测试了 VMware ESXi 5.1 监控程序环境；主机相同，配备 1 核 CPU 和两块 Tesla C2075 GPU。

- 用例 8：我们测试了 VMware ESXi 5.1 监控程序环境；主机相同，配备 1 核 CPU 和 Tesla C2050 与 Tesla C2070 GPU。

## 5 结论

实验结果表明，GPU 在原生机器和虚拟机中的性能相似。无论虚拟机使用多少个 CPU，GPU 均通过 PCI 直通提供相同的性能。即使使用虚拟机，系统时间也少于真实机器；一个 CPU 的虚拟机的系统时间少于四个 CPU 的虚拟机。在这项工作中，实验旨在比较不同类型虚拟机上的总执行时间。VMware vSphere、KVM 和 XEN 用作监控程序环境。我们发现 VMware vSphere 可获得优于其他环境的结果。

![](img/207b1156b3e1975e9436d1783250becc_1506_0.png)

图 7. GPU 直通用例 7、8

## 参考文献

- 1. M. Ahmed 和 Yang Xiang. 信任票据部署：数据所有者在云计算中的信任概念。在《计算与通信中的信任、安全与隐私（TrustCom），2011 年 IEEE 第 10 届国际会议》中，第 111–117 页，2011。
- 2. F.N. Almari, P. Zavarsky, R. Ruhl, D. Lindskog, 和 A. Aljaedi. 虚拟环境中 Oracle 数据库的性能分析。在《高级信息网络与应用研讨会（WAINA），2012 年第 26 届国际会议》中，第 1238–1245 页，2012。
- 3. P. Alonso, R. Coria, F.J. Martinez-Zaldvar, 和 J. Ranimila. 多核和多核系统上的 Neville 消元：Openmp, mpi and cuda。《超级计算机期刊》，58(2):215–225，2011。
- 4. J. Duato, A.J. Pena, F. Silla, J.C. Fernandez, R. Mayo, 和 E.S. Quintana-Orti. 在虚拟机中使用 CUDA 启用 CUDA 加速。在《高性能计算（HiPC），2011 年第 18 届国际会议》中，第 1–10 页，2011。
- 5. J. Duato, A.J. Pena, F. Silla, R. Mayo, 和 E.S. Quintana-Orti. 高性能集群中 CUDA 虚拟化远程 GPU 的性能。在《并行处理（ICPP），2011 年国际会议》中，第 365–374 页，2011。
- 6. J. Duato, A.J. Pena, F. Silla, R. Mayo, 和 E.S. Quintana-Orti. CUDA：减少高性能集群中基于 GPU 的加速器数量。在《高性能计算与仿真（HPCS），2010 年国际会议》中，第 224–231 页，2010。
- 7. Giulio Guidi, Raffaele Montella, Giuseppe Agrillo, 和 Giuseppe Coviello. 高性能计算云中 GPGPU 透明虚拟化组件。在第 16 届国际 Euro-Par 并行处理会议论文集：第 I 部分，Euro-Par’10 中，第 379–391 页，柏林，海德堡，2010。Springer-Verlag。
- 8. Vishaka Gupta, Eva Galavrilovski, Karsten Schwan, Harishvardhan Kharche, Niraj Tolia, Vanish Talwar, 和 Parthasarathy Ranganathan. GVMI：GPU 加速虚拟机。在第 3 届 ACM 高性能计算系统级虚拟化研讨会论文集，HPCVirt ’09 中，第 17–24 页，纽约，纽约，美国，2009。ACM。

