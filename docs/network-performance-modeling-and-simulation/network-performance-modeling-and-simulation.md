# 网络性能建模与仿真







![](img/ee6f45e0bb55740277c3dd78c38f2d88_2_0.png)






本书献给所有为本书成功付出帮助的人。

编辑委员会 Patrick Dowd, Jason Lin 和 Darrell D. E. Long

![](img/ee6f45e0bb55740277c3dd78c38f2d88_6_0.png)

Taylor & Francis Group
http://taylorandfrancis.com

## 编者前言

性能建模和仿真在计算机和通信系统设计中已广泛应用一段时间。本书认为，这一话题已成为计算机科学与工程研究的核心问题，并应受到重视。其目的是引导参与该学科的研究人员、从业者和学生。本书在诸多方面独具特色，提供了重要主题的教程和综述，介绍了对该领域所有工作者都应感兴趣的新研究成果，并在此过程中涵盖了广泛的领域。每一章都介绍背景，描述和分析该领域的重要工作，并为读者指明未来工作和进一步阅读的方向。该书可供所有与计算机和通信系统相关的人士作为参考书使用。我们希望这套精心挑选的论文集能引起计算机和通信科学家及工程师的兴趣。

本书主要涉及与通信系统相关的理论、工具和技术。主题范围从 ATM 网络的流量模型（第 4 章和第 5 章）、仿真环境（第 2、3、8 和 10 章）、分析方法（第 6、7 和 11 章）到处理器间通信（第 1 章）以及进程架构评估（第 9 章）。即将出版的配套卷涉及网络模型和模拟器。

第 1 章是关于多处理器架构中处理器间通信的教程；它回顾了网络拓扑和路由算法。第 2 章描述了一个为可重用性设计的通信网络仿真环境。第三章是关于广义随机 Petri 网和随机良构网约简方法的教程。据我们了解，这些约简方法通过消除 GSPN 中的即时转换以及简化 SWN 中的颜色结构，生成一个聚合马尔可夫链。

在第 4 章中，Carey Williamson 描述了 MPEG 视频、以太网流量和 WWW 流量的流量模型。第 5 章是关于多种流量模型、其相关特性及其对源复用影响的教程。第 6 章推导了网络中延迟矩的界限。

Marco Combé 和 Onno Boxma 展示了如何使用马尔可夫调制排队系统来建模到达时间和服务时间之间存在依赖关系的系统（第 7 章）。第 8 章解释了一种用单个队列替换子模型的分层建模方法。

第 9 章详细介绍了评估基于任务和基于消息的进程架构的方法。第 10 章介绍了一个用于指定和执行协议的环境。

最后一章由 Gerardo Rubino 撰写，是关于基于随机图的可靠性理论的教程。

如果读者发现这些文章有用且大有裨益，我们将认为我们的努力是成功的。

## 致谢

加拿大萨斯喀彻温大学的 Carey Williamson 博士和台湾国立交通大学的 Jason Lin 教授值得特别提及，他们为许多撰稿人在准备其章节最终版本时所使用的 LaTeX 生成的脚本提供了帮助。许多其他作者为改进本书结构提供了反馈。感谢他们所有人。我们感谢审稿人、编辑委员会成员和所有撰稿人——他们应得到远不止感谢的回报。没有他们的帮助、耐心和合作，本书不可能出版。

Jean Walrand





![](img/ee6f45e0bb55740277c3dd78c38f2d88_12_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 贡献者

- Ian F. Akyildiz, 佐治亚理工学院电气工程学院, 美国佐治亚州亚特兰大 30332 电子邮件: ian@armani.mirc.gatech.edu
- Onno J. Boxma, CWI, 荷兰阿姆斯特丹 1090 GB 邮政信箱 94079 电子邮件: onno@cwi.nl
- Atika Cohen, 布鲁塞尔自由大学, 语音学与通信服务, CP 230, 凯旋大道, 1050 布鲁塞尔, 比利时 电子邮件: cohen@helios.iihe.rt.be
- Marco B. Combé, 荷兰市镇银行 N.V., 科宁宁内格拉赫特 2 号, 2514 AA 海牙, 荷兰
- Marco Conti, 意大利国家研究委员会 CNUCE 研究所, 圣玛丽大街 36 号, 56126 比萨, 意大利 电子邮件: M.Conti@cnuce.cnr.it
- Wlodek Dobosiewicz, 蒙茅斯大学计算机科学系, 美国新泽西州西长分支 07764-1898 电子邮件: dobo@moncol.monmouth.edu
- Susanna Donatelli, 都灵大学信息学系, 瑞士大道 185 号, 10149 都灵, 意大利 电子邮件: susi@di.unito.it
- Giuliana Franceschinis, 都灵大学信息学系, 瑞士大道 185 号, 10149 都灵, 意大利 电子邮件: giuliana@di.unito.it
- Pawel Gburzynski, 阿尔伯塔大学计算机科学系, 加拿大阿尔伯塔省埃德蒙顿 T6G 2H1 电子邮件: pawel@cs.ualberta.ca, http://web.cs.ualberta.ca/~pawel
- Yen-Wen Lu, 美国加利福尼亚州洛斯阿尔托斯大学大道 826 号 94024 电子邮件: yenwen@nova.stanford.edu
- Marco Ajmone Marsan, 都灵理工学院电子学系, 阿布鲁齐公爵大道 24 号, 10129 都灵, 意大利 电子邮件: marson@di.unito.it
- Raffaela Mirandola, 罗马「托尔维加塔」大学计算机科学实验室, 信息学、系统与生产系, 科学研究大道, 00133 罗马, 意大利 电子邮件: mira@di.uniipi.it
- Radouane Mrabet, 布鲁塞尔自由大学, 语音学与通信服务, CP 230, 凯旋大道, 1050 布鲁塞尔, 比利时
- Fabio Neri, 都灵理工学院电子学系, 阿布鲁齐公爵大道 24 号, 10129 都灵, 意大利 电子邮件: neri@polito.it
- Ioannis Nikolaidis, 欧洲计算机工业研究中心 GmbH, 阿拉贝拉大街 17 号, D-81925 慕尼黑, 德国 电子邮件: Yannis.Nikolaidis@ecrc.de
- Gerardo Rubino, IRISA, 博阿兰大学校园, 35042 雷恩塞德克斯, 法国 电子邮件: Gerardo.Rubino@irisa.fr
- Douglas C. Schmidt, 华盛顿大学计算机科学系, 乔利大厅 536 室, 校园邮箱 1045, 布鲁金斯大道 1 号, 美国密苏里州圣路易斯 63130-4899 电子邮件: schmidt@cs.wustl.edu
- Sridhar Seshadri, 纽约大学伦纳德·N·斯特恩商学院, 蒂施大厅 7-05 室, 美国纽约州纽约市西第四街 40 号 10012 电子邮件: sseshadh@stern.nyu.edu
- Vijay Srinivasan, IBM 公司, 网络架构部, 邮政信箱 12195, 美国北卡罗来纳州研究三角园 27709 电子邮件: vijay_srinivasan@vnet.ibm.com
- Tatsuya Suda, 加州大学欧文分校信息与计算机科学系, 美国加利福尼亚州欧文 92717-3425 电子邮件: suda@ics.uci.edu
- Carey L. Williamson, 萨斯喀彻温大学计算机科学系, 加拿大萨斯卡通校园大道 57 号 S7N 5A9 电子邮件: carey@cs.usask.ca

## 编辑委员会

- Patrick Dowd, 马里兰大学电气工程系, A.V. 威廉姆斯大楼, 美国马里兰州学院公园 20743 电子邮件: dowd@eng.umd.edu, http://tebbit.eng.umd.edu/
- Jason Lin, 国立交通大学计算机科学与信息工程系, 中国台湾新竹 电子邮件: liny@csie.nctu.edu.tw
- Darrell D. E. Long, 加州大学计算机科学系, 美国加利福尼亚州圣克鲁斯高街 1156 号 95064 电子邮件: darrell@ece.ucsc.edu

## 编辑

- Kallol Bagchi, 佛罗里达大西洋大学 DIS/商业系, 美国佛罗里达州博卡拉顿 33431 电子邮件: kbag3046@fauvm.scc.fau.edu
- Jean Walrand, 加州大学伯克利分校电气工程与计算机科学系, 科里大厅, 美国加利福尼亚州 94720-1770 http://www.eecs.berkeley.edu/~wlr
- George W. Zobrist, 密苏里大学罗拉分校计算机科学系, 美国密苏里州罗拉迈纳圆环 1870 号 65409-0350 电子邮件: zobrist@umr.edu

![](img/ee6f45e0bb55740277c3dd78c38f2d88_16_0.png)

## Taylor & Francis

## Taylor & Francis Group

http://taylorandfrancis.com

## 第 1 章

## 多处理器中的蠕虫洞数据路由：网络与算法

Yen-Wen Lu

### 1.1 引言

近年来，许多并行架构已被研究和构建。多处理器为各种应用提供了非常强大的计算能力。然而，随着技术和计算能力的不断提高，处理器之间的通信已成为性能瓶颈。处理器间通信的第一个关键问题是网络互连。当系统中拥有更多处理元素时，我们希望性能能随资源数量进行扩展，并且实现应以合理成本可行。

多处理器通信的第二个问题是数据路由方案。通信延迟和吞吐量是多处理器网络中的主要指标。快速且低成本的路由方案很有吸引力，可用于提高处理器间通信效率并改善多处理器系统的性能。蠕虫洞路由正在成为并行系统7,18,5中流行的路由方案。数据包被分割为若干个流控制数字（即 flit）以进行传输。当首部 flit 沿路径推进时，其余 flit 以流水线方式跟随。如果首部被阻塞，随后的 flit 可能会在网络中被阻塞并分布，或者根据每个节点的存储空间在多个节点中汇集。由于其低延迟和低缓冲区成本，蠕虫洞路由流控制已被大多数新一代多处理器采用。

本章其余部分组织如下。第 1.2 节概述了多处理器的网络互连，介绍并比较了不同的网络拓扑。第 1.3 节描述了一些期望的路由属性和路由流控制方案，例如存储-转发、蠕虫洞等，并介绍了虚拟信道概念。第 1.4 节介绍了不同类别的路由算法：确定性算法、完全自适应算法和部分自适应算法。我们描述了近年来提出的一些代表性路由算法，并展示了它们如何防止死锁。

### 1.2. 网络互连

多处理器网络由节点和通信信道组成，可以用一个有向图 G = (N, C) 表示，其中顶点 N = {n1, n2, ..., nm} 对应节点，边 C = {c1, c2, ..., cn} 对应节点之间的通信链路。高效的多处理器网络应能有效利用硬件资源。网络性能通常通过延迟和吞吐量来衡量。延迟是消息从源点传送到目的地所需的时间。吞吐量是网络中维持的数据速率。延迟和吞吐量都高度依赖于网络拓扑和路由算法。本节将描述网络的一些属性，并介绍不同的网络拓扑。

#### 1.2.1. 网络拓扑属性

有几个网络属性与网络性能和复杂度13直接相关。本节将描述这些网络属性，并在下一节中比较不同网络的这些属性。

##### 网络直径

网络直径是网络中任意两节点之间的最短路径的最大值。在流量负载较低时，直径是最坏情况下延迟的指示。设计者应保持网络直径较小以减少延迟。

##### 二分宽度

网络二分宽度是将网络切分为两个等大部分所需移除的最小信道数。因此，二分宽度与网络中两个分离部分之间支持的最大通信带宽相关。

##### 链路数量

链路总数与网络中提供的最大总带宽相关。在理想情况下，所有链路可以同时用于传输数据，从而提供网络的峰值吞吐量。因此，链路数量是通信并发程度的指示。链路数量也影响网络互连的成本。

##### 节点度

节点度是网络中每个节点关联的 I/O 端口数量。在设计可扩展网络时，我们希望节点度与网络规模无关以降低成本。当前 VLSI 封装技术中有限的线密度和引脚数限制了可行网络中的节点度。

##### 对称性

如果网络以任意节点为起点时与自身同构，则该网络是对称的。在对称网络中，从任何节点来看，网络都是相同的。对于均匀流量，对称网络在所有信道中具有相同的流量负载，并减少了可能在非对称网络中出现的“热点”效应。

##### 网络映射

无论我们设计何种形式的网络，都需要将网络映射到二维或三维空间中以实现。这种网络映射直接决定了物理信道宽度和线长。因此，传播延迟、时钟速度和传输功率都取决于网络映射。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_20_0.png)

图 1.1: 线性数组和环

### 数据路由

数据路由是网络执行的基本功能。不同的网络拓扑具有上述描述的不同属性、不同的节点寻址、通信路径和通道依赖性。因此，我们需要开发不同的数据路由算法来匹配拓扑。

### 可扩展性

理想情况下，网络性能应随着所用处理器数量的增加而线性扩展。例如，网络双分割宽度应随网络规模扩展，以支持增加流量所需的足够通信带宽。对于可扩展网络，节点度应保持不变，网络映射应紧凑，且不同规模网络的数据路由应相同。

### 1.2.2. 网络示例

在本节中，我们将简要介绍一些流行网络，并比较前一节定义的特性。

#### 线性数组和环

图 1.1 显示了线性数组和环的拓扑。线性数组和环非常简单且成本低，但由于流量竞争，长直径和低双分割宽度会导致延迟随节点数量增加而呈指数增长。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_21_0.png)

图 1.2: 树网络

#### 树

图 1.2(a) 显示了一棵二叉树。树由根、中间节点和叶子组成。不同分支叶子之间的长距离和低双分割宽度是树网络的主要缺点。提出了胖树（图 1.2(b)），以便在从叶子向上到根的过程中增加带宽，然后减少靠近根处的流量竞争。树结构的另一种变体是“X树”（图 1.2(c)）。在 X 树网络中，同一层级的所有节点也通过环连接，以减少跨层通信和靠近树根的瓶颈。所有树结构不仅限于二进制连接。这些结构可以扩展为多路树。

#### 超立方体和立方体连接环（CCC）

一般来说，超立方体是一个具有 N = 2^n 节点的 n-立方体。有 n 个维度，每个维度有两个节点。阶数 n 的超立方体可以由两个阶数 n – 1 的超立方体构建，但节点度从 n – 1 增加到 n（图 1.3(a)）。节点度取决于网络规模的特性使得超立方体不可扩展。立方体连接环（CCC）是超立方体的一种变体。n 维 CCC 是一个 n-立方体，其中每个顶点被替换为 n 个节点的环。因此，n-CCC 具有 N = n2^n 个节点，更长的网络直径，但恒定的节点度为 3。图 1.3(b) 显示了一个 3-立方体拓扑。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_22_0.png)

(a) 由两个 3-立方体构建 4-立方体

(b) 3-CCC

图 1.3: 超立方体和 CCC

#### 2-D 网格和环形网

图 1.4 显示了 2-D 网格和环形网的拓扑。环形网基本上是一种网格，每行和每列都有环绕连接以减少网络直径。图 1.4(c) 所示的折叠环形网可以轻松布局，而无需长环绕连接（这些连接会增加传播延迟）。由于其简单性、规则性、可扩展性和可行性，2-D 网格和环形网正变得越来越流行。

#### k-ary n-立方体

这是一种非常通用的网络拓扑，具有 n 个维度和每个维度 k 个节点。线性数组、环、超立方体、网格和环形网都属于这一家族。几位研究人员提供了支持低维网络的结果。在恒定线缆双分割宽度假设下，Dally 表明二维 k-ary n-立方体网络可以在线性线缆延迟模型下提供最小延迟。Agarwal 还表明，在其他一些约束下（例如固定节点大小、相当大的切换延迟等），三维或四维网络表现最好。几代新一代多处理器已选择 k-ary n-立方体家族作为其互连。

#### 共享总线

共享总线是连接多个主机的一种非常简单的方式（图 1.5(a)）。总线通常负载很重，具有长

![](img/ee6f45e0bb55740277c3dd78c38f2d88_23_0.png)

图 1.4: 2-D 网格和环形网

![](img/ee6f45e0bb55740277c3dd78c38f2d88_23_1.png)

图 1.5: 总线网络

传播延迟，并消耗更多能量。需要考虑总线仲裁，因为同一时间只能有一个处理器使用总线。因此，总线架构不可扩展性不强，无法支持大量处理器。已提出层次化总线结构以提高利用率和带宽，并减少竞争（图 1.5(b)）10。

#### 多级网络

多级互连网络（MIN）由多个阶段的交换元件组成，这些交换元件可以根据流量请求动态设置。处理节点（或内存）位于 MIN 的两端，流量从一端路由

![](img/ee6f45e0bb55740277c3dd78c38f2d88_24_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_24_1.png)

到另一端。为不同的 MIN 提出了不同的交换结构和互级连接。一些示例是 Omega（或 Shuffle-Exchange）、Butterfly、Baseline 网络等（图 1.6）。我们应该注意，一些多级网络实际上是等价的，例如，图 1.6 (a) 等价于 (b)，其中中间阶段的一些节点重新排序。MIN 中的所有路径都有相同的延迟，因此设计者在大多数应用中无法利用数据局部性。

#### 交叉开关

交叉开关是一种互连，其中每个输入通过包含单个交换节点的路径连接到每个输出（图 1.7）。它提供最少的流量竞争，但具有最高的复杂性。成本与 N^2 成正比，其中 N 是网络规模。由于成本高，交叉开关网络在大型系统中不可扩展性不强。

| 网络 | 规模 | 直径 | 双分割宽度 | 链路数 | 节点度 | 对称性 |
|---|---|---|---|---|---|---|
| 线性数组 | N | N - 1 | 1 | N - 1 | 2 | 否 |
| 环 | N | [N/2] | 1 | N | 2 | 是 |
| 二叉树 | N = 2^n - 1 | 2(n - 1) | 1 | N - 1 | 3 | 否 |
| 超立方体 | N = 2^n | n | 2^{n-1} | nN/2 | n | 是 |
| CCC | N = n2^n | 2n - 1 + [n/2] | 2^{n-1} | 3N/2 | 3 | 是 |
| 2-D 网格 | N = k^2 | 2(k - 1) | k | 2(N - k) | 4 | 否 |
| 2-D 环形网 | N = k^2 | 2[k/2] | 2k | 2N | 4 | 是 |
| k-ary n-立方体 | N = k^n | n[k/2] | 2k^{n-1} | nN | 2n | 是 |
| 共享总线 | N | 1 | 1 | 1 | 1 | 是 |
| Omega | N 个处理器 (N lg N)/2 个交换元件 | lg N + 1 | N/2 | N(lg N + 1) | 4 | 否 |
| 交叉开关 | N 个处理器 N^2 个交换元件 | 2 | N | N | 2 | 是 |

表 1.1: 网络属性摘要

表 1.1 提供了网络特性的摘要，显示了不同网络拓扑中这些属性与网络规模之间的关系。表 1.2 调查了一些并行系统中使用的拓扑。最近的大多数多处理器系统已选择低维 k-ary n-立方体作为网络互连，因为它们具有高带宽的可扩展性、更易于数据路由的规则性以及高效实现的简单性。

### 1.2.3. 网络分类

网络也可以根据互连状态或节点功能进行分类。网络互连可以是静态或动态的。静态网络（如网格和 k-ary n-立方体）的所有连接在执行期间都固定不变。另一方面，动态网络可能在运行时根据数据路由要求更改其通道配置，例如多级网络。

网络也可以是直接或间接的。在直接网络中，

| 机器 | 年份 | 拓扑 | 备注 |
|---|---|---|---|
| CMU/C-mmp | 1972 | 交叉开关 | 16 个处理器 × 16 个内存。 |
| Caltech/Cosmic Cube | 1983 | 超立方体 | 64 个节点连接成二进制 6-立方体。 |
| Intel/iPSC | 1985 | 超立方体 | 7 个 I/O 端口形成 7 维超立方体。 |
| IBM/RP3 | 1985 | Omega | 512 个处理器。互连由 2 个网络组成。一个具有 128 个端口（4 级 4 × 4）的网络和一个具有 64 个端口（6 级 2 × 2）的组合网络。 |
| TMC/CM-2 | 1987 | 超立方体 | CM-2 由 8 个子立方体组成。每个子立方体包含 16 个矩阵板。一个矩阵板有 512 个处理器。 |
| Cray/Y-MP | 1988 | 多级交叉开关 | 8 个处理器和 256 个内存模块通过 4 × 4 和 8 × 8 开关以及 1 × 8 解复用器连接。 |
| BBN/Butterfly | 1989 | 蝴蝶网络 | 由 8 × 8 开关构建的 3 级 512 × 512 蝴蝶网络。 |
| TMC/CM-5 | 1991 | 胖树 | 32 到 1024 个处理器（最大 16384 个 proc）1024 个节点的双分割宽度为 5GB/s |
| KSR-1 | 1991 | 胖树 | 具有胖树拓扑的 2 级 ALLCACHE Engine 层次结构。Eng:0 带宽为 1GB/s，Eng:1 具有 1、2 或 4GB/s 链路带宽：175MB/s 全双工最大双分割宽度：5.6GB/s |
| Intel/Paragon | 1991 | 2-D 网格 | 16 个集群（4 × 4 网格） |
| Stanford/DASH | 1992 | 2-D 网格 | 每个集群有 4 个 PE 可扩展至 512 个集群 |
| MIT/J-Machine | 1992 | 3-D 网格 | 1024 节点（8 × 8 × 16）。最大寻址限制：65536 个节点（32 × 32 × 64） |
| Caltech/Mosaic C | 1992 | 2-D 网格 | 64 个 Mosaic 芯片封装在电路板上的 8 × 8 阵列中。这些板可以构建任意大的 2-D 节点阵列 |
| Cray/T3D | 1993 | 3-D 环形网 | 2048 个处理器，峰值 300 Gflops |




所有节点既是处理单元也是交换元素，*即*，通信通道直接连接处理器。与直接网络不同，间接网络有一些仅用于交换的中间节点。处理节点之间的消息通过交换节点建立的路径进行路由。

动态网络通常是间接网络。例如，多级网络通常将其处理器（或内存）位于网络的两端，并将中间级仅作为交换机。但动态网络也可以是直接网络；例如，可重构网格可以更改其与邻居的连接，而所有节点都是处理单元。同样，静态网络可以是直接网络或间接网络。例如，如果所有节点都是处理器，静态树网络是直接网络；如果只有树的叶子是处理器，则是间接网络。

### 1.3. ROUTING FLOW CONTROL

数据路由是高性能多处理器网络中最重要的因素之一。在许多情况下，处理器之间的通信已成为性能瓶颈。例如，在共享内存系统中，处理器可能需要等待必须穿越网络的内存响应。因此，设计高效的路由流量控制方案和路由算法对于提升整体系统性能至关重要。

#### 1.3.1. Desired Routing Properties

任何类型的网络中都有三种基本的数据路由故障：*死锁*、*活锁*和*饥饿*。在网络系统中，所有消息都在争夺有限资源。除非路由冲突得到满意解决，否则将发生这些故障之一。理想的路由流量控制应无死锁、无活锁和无饥饿。

##### Deadlock

发生死锁有四个必要条件：*互斥*、*不可抢占*、*请求与保持*和*循环等待*<sup>60</sup>。换句话说，一个资源可能被一个进程占用，而该进程正在请求另一个被另一个进程占用的资源。如果在新请求被批准之前无法释放资源，并且进程之间存在循环请求依赖，则会发生死锁（图 1.8）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_29_0.png)

图 1.8：死锁：循环依赖

在数据路由中，资源可能是缓冲区（在存储转发网络中）或通道（在虫洞网络中），具体取决于路由流量控制方案（第 1.3.2 节）。当发生循环等待条件时，没有消息可以向前移动，并导致死锁。避免死锁在数据路由问题中至关重要。我们将在第 1.4 节讨论死锁避免方法。

##### Livelock

当数据包在网络中永远循环且永远无法到达目的地时，就会发生活锁情况。在活锁情况下，在网络中循环的数据包会消耗通道带宽并增加流量竞争。如果所有数据包都只走最短路径到达目的地，即，每一跳都减少到目的地的距离，那么活锁不可能发生，因为所有数据包都将经过有限步骤到达目的地。活锁可能发生在非最小路由算法中，当数据包遇到流量竞争时会绕道远离其目的地。

##### Starvation

当数据包与其他数据包竞争时，可能会无限期地等待资源。饥饿是由资源仲裁不公引起的。例如，低优先级数据包可能无法访问始终由其他高优先级数据包请求的通道。解决饥饿问题的一种方法是老化。为了防止无限期等待，老化会提高在网络中等待一定时间的数据包的优先级。老化还以计算数据包年龄所需的额外硬件和存储年龄所需的额外数据字段等形式增加了数据路由的开销。

#### 1.3.2. Routing Flow Control Schemes

流量控制是分配通信通道和缓冲区并确定消息推进步骤的方案<sup>3</sup>。在消息传递网络中，消息被分成多个数据包以在网络中传输。每个数据包包含其自身的路由信息头部，并可以独立路由。数据包进一步分为多个流量控制位或 flit。flit 是传输的基本单位。只有头部 flit 包含路由信息。其余的 flit 跟随头部，不能独立路由。

已提出并实现在并行机器中的多种路由控制方案。在本节中，我们将描述和比较这些不同的方案。

##### Store-and-Forward Routing

早期的多处理器采用存储转发作为路由流量控制。在存储转发网络中，数据包被视为不可分割的实体。当数据包到达中间节点时，整个数据包会在该节点中缓冲。只有当下一个节点有足够的缓冲区来保存数据包且通道空闲时，数据包才会被转发到目的地路径上的下一个节点。

##### Wormhole Routing

在虫洞网络中，只有头部 flit 携带路由信息。当头部沿路径推进时，其余所有 flit 以流水线方式跟随。中间节点可以在头部被解码并确定路由上的下一个节点后立即开始转发消息。如果头部被阻塞，后续 flit 将分布在路径上的中间节点中。

##### Virtual Cut-Through Routing

虚拟直通路由与虫洞路由类似，因为 flit 在网络中以流水线方式传输<sup>14</sup>。但是，当头部被阻塞时，停滞数据包的所有 flit 都会由发生阻塞的中间节点收集。

##### Pipelined Circuit Switching

流水线电路交换（PCS）<sup>10</sup> 是虫洞路由的一种变体。在 PCS 中，数据 flit 不会立即跟随头部进入网络。头部独自前往以寻找到达目的地的路径。当头部最终到达目的地时，确认 flit 会返回源节点。然后数据 flit 可以沿网络中建立的路径以流水线方式传输。

这些路由流量控制方案之间的第一个区别是它们的延迟。设 $L_p$ 为数据包长度，$L_f$ 为 flit 长度，$B$ 为通道带宽，$D$ 为源和目的地之间的距离。

$$T_{SAF} = \frac{L_p}{B} \times (D + 1)$$ (1.1)

$$T_{WH} = \frac{L_p}{B} + \frac{L_f}{B} \times D$$ (1.2)

$$T_{PCS} = \frac{L_p - L_f}{B} + 3 \times \frac{L_f}{B} \times D$$ (1.3)

图 1.9 提供了不同路由流量方案的延迟比较。$L_p$ 通常大于 $L_f$，因此存储转发的延迟大于虫洞家族的延迟。当 $L_p \gg L_f$ 时，虫洞路由的延迟对距离 $D$ 的敏感度较低。

其次，这三种方案的缓冲区要求不同。存储转发和虚拟直通路由需要缓冲整个数据包，因此每个节点内部需要至少存储一个完整数据包的存储内存。相比之下，虫洞和流水线电路交换路由允许在发生流量竞争时将数据包分布在中间节点中，因此每个节点需要的缓冲较少，因为只需存储数据包的一部分。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_31_0.png)

(a) 存储转发

![](img/ee6f45e0bb55740277c3dd78c38f2d88_31_1.png)

(b) 虫洞

![](img/ee6f45e0bb55740277c3dd78c38f2d88_31_2.png)

(c) 流水线电路交换

图 1.9：不同流量控制方案的延迟比较

第三，不同的路由流量控制方案具有不同的死锁避免特性。在存储转发和虚拟直通路由中，关键资源是数据包缓冲区，而在虫洞路由中，关键资源是通信通道。为了避免死锁，设计者必须消除数据包请求的资源之间的循环依赖。例如，在存储转发和虚拟直通网络中，消息可以根据一个容纳所有可能消息路由的无环有向缓冲区图，从一个缓冲区转发到下一个缓冲区。可以组织缓冲区使其形成偏序。当数据包位于给定缓冲区时，它只能存储在路径下一节点的受限缓冲区集合中，以使有向缓冲区图中不会出现循环依赖。在虫洞网络中，通道依赖用于资源分配。为了防止死锁，我们需要限制路由关系以使通道依赖无环。已提出虚拟通道来打破循环通道依赖。在 PCS 网络中，虫洞路由施加的一些路由约束被放宽，因为在数据包路由的设置阶段，只有头部在网络中遍历，只要头部具有无环依赖，就可以避免死锁<sup>10</sup>。但代价是 PCS 网络的延迟比虫洞网络更长。

虫洞路由流量控制已被大多数新一代多处理器采用：例如，Intel Paragon、Stanford DASH 等。因此，我们将在其余讨论中专注于虫洞路由。

#### 1.3.3. Virtual Channel

虚拟通道已被纳入多处理器网络，以防止死锁并提高性能。物理通道由多个虚拟通道共享，这些虚拟通道在同一链路上时分复用。

虚拟通道由一个可以存储一个或多个数据包 flit 的缓冲区组成。与其使用深度 FIFO，不如将缓冲区组织成多个独立车道，即虚拟通道（图 1.10）。每个虚拟通道中的缓冲区可以独立分配


![](img/ee6f45e0bb55740277c3dd78c38f2d88_33_0.png)

- (a) 一个深度 FIFO
- (b) 多个虚拟信道 FIFO

图 1.10：FIFO 队列配置。

其他虚拟信道，但与同一物理信道关联的虚拟信道将相互竞争信道带宽。

当某个虚拟信道因流量竞争而阻塞时，其他虚拟信道仍可使用物理信道而不会闲置。因此，对于负载较重的流量，虚拟信道可以显著提高网络吞吐量。添加虚拟信道并限制某些虚拟信道之间的路由关系，可以消除循环信道依赖以避免死锁（Sec. 1.4）。许多基于虚拟信道的虫洞路由算法用于死锁避免。我们将在 Sec. 1.4 中详细描述信道依赖和一些路由算法。

### 1.4. 虫洞路由算法

在本节中，我们将介绍理解虫洞数据路由所需的理论背景和定义。随后我们将在后续章节中开发路由算法。

路由算法根据数据包的源、目的地以及可能的本地流量条件来决定将数据包发送到何处。如 Sec. 1.2 所定义，互连网络是一个单向图 $G = (N,C)$，其中顶点 $N = \{n_1, n_2, \dots, n_n\}$ 对应节点，边 $C = \{c_1, c_2, \dots, c_n\}$ 对应节点之间的通信信道。对于信道 $c_i$，节点 $s_i$ 和 $d_i$ 分别是 $c_i$ 的源和目的地，即 source($c_i$)=$s_i$ 和 dest($c_i$)=$d_i$（图 1.11）。我们有以下定义：

#### 定义 1 路由函数 $R$

路由函数 $R : N \times N \rightarrow P(C)$，其中 $P(C)$ 是通信信道集合 $C$，它提供一组备选输出信道，用于将数据包从当前节点 $n_c$ 发送到目的地 $n_d$，即 $R(n_c, n_d) = \{c_{o_1}, c_{o_2}, \dots, c_{o_p}\}$，其中 source($c_o$)=$n_c$。

路由函数定义了所有允许的移动，这些移动可以根据当前位置和目的地防止死锁并保证正确交付。对于自适应路由，如果 $n_c \neq n_d$，路由函数可能提供多个可能的输出信道。另一方面，对于确定性路由，对于任意一对 $(n_c, n_d)$，如果 $n_c \neq n_d$，则只有一个可能的输出信道。

#### 定义 2 本地流量 $F$

本地流量 $F$ 指定节点中输出信道的流量条件。

本地流量变量 $F$ 可能非常简单。例如，它可能仅指示输出信道是否忙碌。它也可能很复杂。例如，我们可以将每个输出信道的流量负载（例如，接收器处剩余的可用缓冲区）作为本地流量变量 $F$。

#### 定义 3 选择函数 $S$

选择函数 $S : P(C \times F) \rightarrow C$ 考虑所有候选路由的流量条件，从路由函数 $R$ 提供的集合中选择一个输出信道。

选择函数会影响性能。例如，选择负载较轻的输出以避免流量竞争。选择函数还需要公平。当一个输出信道是多个数据包路由函数的候选项时，哪个数据包被授予使用该输出信道的选择必须是公平的，以确保不会发生饥饿。

#### 定义 4 信道依赖

对于给定的网络和路由函数 $R$，信道依赖图 $D = (C, E)$ 定义为：信道 $C$ 是 $D$ 的顶点，边 $E$ 是由 $R$ 连接的信道对：$E = \{(c_i, c_j) \mid c_i \in R(s_i, n) \text{ 且 } c_j \in R(d_i, n) \text{ 对于某个目的地 } n \in N\}$

我们将上述信道依赖定义称为直接依赖，因为我们可以在 $c_i$ 之后立即使用 $c_j$ 通过路径 $(c_i, c_j, \dots)$ 将数据传输到目的地 $n$。信道依赖对于数据路由中的死锁问题非常重要。

#### 定理 1 对于给定网络的路由函数 $R$，如果直接信道依赖图 $D$ 中没有环路，则该路由函数无死锁 8。

虚拟信道（Sec. 1.3.3）已被许多路由算法用于打破信道依赖图中的环路以防止死锁。图 1.12 展示了通过虚拟信道避免死锁的示例。通过添加虚拟信道并限制路由函数，例如，如果节点 $n_0$ 上的数据包来自信道 $C_3$，则它必须使用信道 $V_0$ 而不是 $C_0$ 到达节点 $n_1$，我们可以打破如图 1.12(b) 所示的循环信道依赖。

由于 $k$-ary $n$-cube 网络在多处理器近期发展中的重要性，我们将在后续章节中描述一些针对通用 $k$-ary $n$-cube 网络的特定路由算法。

#### 1.4.1. 确定性路由

在确定性路由中，路由路径仅取决于源和目的地。当数据包注入网络时，其源和目的地已确定唯一路径。在 $k$-ary $n$-cube 网络中，最常用的路由算法

![](img/ee6f45e0bb55740277c3dd78c38f2d88_36_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_36_1.png)

- (a) 添加虚拟信道 $V_0$ 和 $V_1$
- (b) 虚拟信道依赖

图 1.12：通过添加虚拟信道避免死锁。当 $C_3$ 是前一信道时，$V_0$ 代替 $C_0$ 使用。

即 e-cube 算法，也就是维序路由算法⁷。维序路由算法因其简单性和低成本已在大多数虫洞路由器设计中实现。在维序路由算法中，消息按维度的严格升序进行路由。每个数据包一次路由一个维度：它先在 dim0 中跳转（如果有），然后在 dim1 中跳转（如果有），依此类推，直到到达目的地。因此，任何一对源节点和目的地节点之间只有一条预定路径。如果每个维度中没有环绕连接，则维序路由是无死锁的，因为只有低维信道可以等待高维信道，而高维信道不会等待任何低维信道。由于所有维度中都没有环绕连接，同一维度中的信道不会出现循环等待。因此，其信道依赖中永远不会出现环路。

但是，如果存在环绕连接，则可能发生死锁。Dally 开发了一种针对带环绕连接的 $k$-ary $n$-cube 的无死锁路由算法，通过添加虚拟信道⁷。每个物理信道被分为两个虚拟信道：低信道和高信道。在源节点生成的数据包从其到达目的地路径上的最低维度的低信道开始。数据包继续在低信道中传输，直到必要时通过环绕连接。在经过环绕连接后，它跳转到高信道。当数据包路由到更高维度时，它返回低信道。

##### 定理 2 在带环绕连接的 $k$-ary $n$-cube 中，每个物理链路两个虚拟信道可以提供无死锁的维序路由。

证明：我们将每个虚拟信道标记为 $c_{(a_0, a_1, \dots, a_{n-1}), dir, dim, vc}$，其中 $(a_0, a_1, \dots, a_{n-1})$ 是该链路源节点的坐标，$dir$ 是虚拟信道方向（+ 或 -），$dim$ 是当前维度（从 0 到 $n-1$），而 $vc$ 表示它是低（$vc=0$）还是高（$vc=1$）虚拟信道。然后我们可以根据其标签为每个虚拟信道分配一个值 $V$：

```
V(c_{(a_0, a_1, \dots, a_{n-1}), dir, dim, vc}) = 
\begin{cases} 
2k \cdot (dim-1) + k + vc + a_{dim} & \text{if } dir = + \\
2k \cdot (dim-1) + k + vc + (k-1-a_{dim}) & \text{if } dir = - 
\end{cases} (1.4)
```

维序路由函数 $R$ 的信道依赖有以下可能关系：

- $(c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 0})$
- $(c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), -, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}=0, \dots, a_{n-1}), -, dim, 1})$
- $(c_{(a_0, a_1, \dots, a_{dim}, \dots, a_{n-1}), -, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}-1, \dots, a_{n-1}), -, dim, 0})$
- $(c_{(a_0, a_1, \dots, a_{dim}=0, \dots, a_{n-1}), -, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), -, dim, 1})$
- $(c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), +, dim, 1}, c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 0})$
- $(c_{(a_0, a_1, \dots, a_{dim}, \dots, a_{n-1}), +, dim, 1}, c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 1})$
- $(c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), +, dim, 1}, c_{(a_0, a_1, \dots, a_{dim}=0, \dots, a_{n-1}), +, dim, 0})$

根据 Eq. 1.4 的赋值，当数据包从源传输到目的地时，所有信道依赖仅增加虚拟信道值 $V$。因此，信道依赖图中没有环路，且无死锁。

图 1.13 展示了 2-D 环形网络中维序路由的示例。对于路径 (3,1) → (0,1) → (0,0) → (0,3)，由 Eq. 1.4 定义的虚拟信道值 $V$ 为 3 → 10 → 11，即严格升序。因为源和



![](img/ee6f45e0bb55740277c3dd78c38f2d88_38_0.png)

图 1.13: 二维环形网络中维序路由示例。仅显示输入缓冲区。为简化起见，省略了一些缓冲区。数据包从节点 (3,1) 路由到 (0,3) 以及从 (1,3) 路由到 (2,1)。由于环绕连接，最大数据包距离为环形网络大小的一半，因此一半的上行信道从未使用（阴影缓冲区）。

任何维度中的目的地距离均为环形网络大小的一半，因此一半的高级虚拟信道将永远不会被使用（图 1.13 中的阴影缓冲区）。尽管维序路由算法很简单，但在均匀随机流量条件下其性能表现相当出色。然而，如果流量模式中存在热点，性能将迅速下降。此外，维序路由算法不具备容错能力。

### 1.4.2. 全自适应路由

在多处理器网络中，通常存在从源节点到目标节点的多条路径。在自适应路由中，路由函数 R 可能有多个输出信道作为候选项，选择函数 S 将根据本地流量条件 F 从中选择一条。如果路由算法可以使用任意一对源节点和目标节点之间的所有可能最短路径，则它是全自适应路由算法。另一方面，如果路由算法只能使用可能路径的一个子集，则它是部分自适应算法。本节将介绍一些全自适应路由算法，下一节将介绍部分自适应路由算法。

#### 1.4.2.1. 虚拟网络算法

通过将物理网络划分为多个虚拟网络，可以实现无死锁的自适应路由^15。虚拟网络是一组虚拟信道的集合，其中不存在循环信道依赖。当生成数据包时，我们可以根据其源节点和目标节点决定使用哪个虚拟网络，该虚拟网络可以为该数据包提供所有可能的自适应路由路径，且不会发生死锁。

我们可以按如下方式定义虚拟网络：

定义 5 每个虚拟网络由一个向量 VN 标识，其中 VN = {d1, d2, ..., dn-1}，且对于 i ∈ [1, n-1]，di = {0 或 1}。虚拟网络 vnVN 定义为
vnVN = {
 维度 di 中，仅指向正方向的信道（如果 di = 1）
 维度 di 中，仅指向负方向的信道（如果 di = 0
}

图 1.14 显示了二维环形网络中虚拟网络的示例。在最短路径路由中，数据包在其路径上的任何维度都不会改变方向，例如，从正方向变为负方向。因此，数据包一旦被注入，就会停留在同一个虚拟网络中。如果没有环绕连接，则这些虚拟网络足以提供无死锁的自适应路由。对于 n-超立方体，数据包可能采用的环绕连接最多有 n 个。因此，我们将每个虚拟网络扩展为 n + 1 个级别。数据包从级别 0 开始，每当它采用环绕链路时，就会移动到更高级别。图 1.15 显示了二维环形网络中负虚拟网络的三级结构。我们将虚拟信道标记为 CVN,L(d0,...,dn-1),dir,dir，其中 VN = {d1,d2,...,dn-1} 是虚拟网络标识，L 是环绕连接的级别，(a0,a1,...,an-1) 是该链路源节点的坐标，dim 是当前维度（从 0 到 n - 1），dir 是虚拟信道方向（如果 dim > 0，则 dir = ddim）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_40_0.png)

图 1.14: 二维环形网络中的两个虚拟网络

![](img/ee6f45e0bb55740277c3dd78c38f2d88_40_1.png)

图 1.15: 在二维环形网络中将虚拟网络扩展为三个逻辑级别

##### 定理 3 在具有环绕连接的 k-ary n-超立方体中，虚拟网络自适应路由是无死锁的。

证明：

与维序路由的证明类似，我们可以为每个虚拟信道分配一个值，使得所有信道依赖均为严格递增顺序。

```
V(c_{VN,L,(a_0 \dots a_{n-1}), dir, dim}) = L \cdot k^n
+ \sum_{i=1}^{n-1} \{ a_i \cdot k^i \quad \text{if } d_i = 1
\quad \quad \quad \quad (k - 1 - a_i) \cdot k^i \quad \text{if } d_i = 0
+ \begin{cases} k & \text{if } dim \neq 0 \\ a_0 & \text{if } dim = 0 \text{ and } dir = + \\ (k - 1 - a_0) & \text{if } dim = 0 \text{ and } dir = - \end{cases}
```

其中 $d_i$ 是 $V_N$ 的向量元素。基于自适应路由函数 $R$，我们有以下信道依赖：

```
(c_{VN,L,(a_0 \dots a_{n-1}), \pm, 0}, c_{VN,L,(a_0 \pm 1 \dots a_{n-1}), dir, dim})
(c_{VN,L,(a_0 \pm 1 \dots a_{n-1}), +, 0}, c_{VN,L+1,(a_0 \pm 1 \dots a_{n-1}), dir, dim})
(c_{VN,L,(a_0 \dots a_{n-1}), -, 0}, c_{VN,L+1,(a_0 \pm 1 \dots a_{n-1}), dir, dim})
(c_{VN,L,(a_0 \dots a_{n-1}), dir, i}, c_{VN,L,(a_0 \dots a_{i-1} \dots a_{n-1}), dir2, dim2}) \quad \text{if } d_i = 1
(c_{VN,L,(a_0 \dots a_{n-1}), dir, i}, c_{VN,L,(a_0 \dots a_{i-1} \dots a_{n-1}), dir2, dim2}) \quad \text{if } d_i = 0
(c_{VN,L+1,(a_0 \dots a_{i-1} \dots a_{n-1})}, dir, i}, c_{VN,L+1,(a_0 \dots a_{i-1} \dots a_{n-1})}, dir2, dim2}) \quad \text{if } d_i = 1
(c_{VN,L+1,(a_0 \dots a_{i-1} \dots a_{n-1})}, dir, i}, c_{VN,L+1,(a_0 \dots a_{i-1} \dots a_{n-1})}, dir2, dim2}) \quad \text{if } d_i = 0
```

根据 Eq. 1.5 的赋值，当数据包沿所有可能路径从源节点传输到目标节点时，所有虚拟信道值均会增加。因此，信道依赖图中不存在循环，且无死锁。

图 1.16 显示了虚拟网络自适应路由的路由示例。对于路径 (2,1) -> (3,1) -> (0,0) -> (0,3)，由 Eq. 1.5 定义的虚拟信道值 V 为 10 -> 12 -> 15 -> 32。我们也可以在扩展的虚拟网络图（图 1.16）上查看该路径。当数据包采用环绕链路时，它会进入不同的逻辑级别。

虚拟网络方法的缺点是它需要大量的虚拟信道，因为没有任何虚拟网络可以共享虚拟信道。对于 k-ary n-超立方体网络，存在 2^(n-1) 个虚拟网络，每个虚拟网络有 (n+1) 个级别。因此，每个端口所需的虚拟信道总数为维度 0 的 (n+1)2^(n-1) 和其他维度的 (n+1)2^(n-2)，在高维网络中这可能不可行。虚拟网络算法的另一个缺点是，高级别网络的虚拟信道利用率非常低，因为数据包在其路径上采用许多环绕链路的概率很小。

#### 1.4.2.2. 维反转算法

数据包的维反转（DR）数是指该数据包从高维度路由到低维度的次数，这与维序相反。所有数据包均初始化为 DR = 0。每当数据包采用维反转路由时，数据包的 DR 就会递增。Dally 和 Aoki 开发了一种基于跟踪数据包维反转数的自适应路由算法^8。

与物理信道关联的虚拟信道分为两类：自适应信道和确定性信道。数据包在自适应信道中生成。在自适应信道中，数据包可以向任何方向路由。当数据包获取某个信道时，它会用其当前的 $DR$ 标记该虚拟信道。为了防止死锁，如果 $q \le p$，则 $DR = p$ 的数据包不能等待标记为 $DR = q$ 的繁忙虚拟信道。如果数据包到达一个节点，其中所有输出信道均繁忙且具有相等或更低的 $DR$ 标记，则该数据包将被迫切换到确定性信道，并在通往目标节点的其余路径上遵循维序路由，且不允许跳回自适应信道。

##### 定理 4 维反转自适应路由算法是无死锁的$^8$。

证明：假设网络发生死锁，则存在一组处于循环信道依赖情况的数据包 $P$。存在一个具有最大 $DR(p_{max})$ 的数据包 $p_{max}$。如果 $p_{max}$ 正在等待集合 $P$ 中由数据包 $p_j$ 占用且 $DR = r$ 的某个信道 $c$，则 $r \le DR(p_{max})$。但是，$p_{max}$ 不允许等待具有相等或更低 $DR$ 标记的信道。因此，存在矛盾且不会发生死锁。

当数据包在自适应信道中时，对路由数据包的方向没有限制。因此，如果最短路径上的所有输出信道均繁忙，数据包可能会采取增加到目标节点距离的跳跃，即非最小路由。在非最小路由中，可能会出现活锁问题（Sec. 1.3.1）。在实践中，由于计数器宽度、存储空间等原因，我们必须对 $DR$ 的最大数量设置限制。当数据包达到其 $DR$ 限制时，它不能再进行更多维反转，而必须进入确定性信道进行维序路由，并最终会被传送到目标节点。严格来说，维反转自适应路由算法并不真正是全自适应路由算法，因为在某些情况下，数据包在其余路径上必须采用确定性信道，从而失去了自适应的自由度。为了支持更多自适应性，我们必须提高 $DR$ 的上限并使用更多自适应虚拟信道。如果自适应虚拟信道的数量太少，数据包容易在这些自适应信道中拥塞并转换为确定性信道，$DR$ 算法的行为将更类似于维序路由算法。

#### 1.4.2.3. 星信道算法

星信道算法是一种全自适应、最小虫洞路由算法，需要少量恒定数量的虚拟通道（chan-



每个双向链路的通道数与 \(k\)-ary \(n\)-cube 网络的大小和维度无关³。

存在两种虚拟通道：星通道和非星通道。当数据包在维度顺序路径上路由时，使用星通道。当数据包采用维度顺序路由不允许的路径时，将使用非星通道。因此，对于节点 \((a_0, ..., a_i, ..., a_{n-1})\) 和 \((a_0, ..., (a_i + 1) \mod k, ..., a_{n-1})\) 之间的物理通道，与其关联的有三个虚拟通道：

```
\(c^*_{(a_0,...,a_i,...,a_{n-1}),+i,0}, c^*_{(a_0,...,a_i,...,a_{n-1}),+i,1}, c_{(a_0,...,a_i,...,a_{n-1}),+i}\)
```

同样，对于 \((a_0, ..., a_i, ..., a_{n-1})\) 和 \((a_0, ..., (a_i - 1) \mod k, ..., a_{n-1})\) 之间的链路，我们可能有

```
\(c^*_{(a_0,...,a_i,...,a_{n-1}),-i,0}, c^*_{(a_0,...,a_i,...,a_{n-1}),-i,1}, c_{(a_0,...,a_i,...,a_{n-1}),-i}\)
```

其中 c* 通道的定义与第 1.4.1 节中的维度顺序路由相同。假设数据包在维度 i 上传输。如果维度 i 是数据包在所有最小路径中需要传输的最低维度，则它在该维度上通过星通道 c*_i，否则它使用非星通道 c_i，因为维度 i 不是最低维度且不被维度顺序路由允许。每个星通道 c*_i 分为两个级别：c*_{i,0} 和 c*_{i,1}。如果数据包沿维度 i 使用了环绕链路，则它使用 c*_{i,1}，如果没有，则它选择 c*_{i,0}。当当前维度是维度顺序路由定义的最重要维度时，数据包将进入星通道，并且允许通过非星通道沿最小路径纠正任何其他维度（图 1.17）。

##### 定理 5 星通道路由算法是完全自适应且无死锁的。

证明。路由函数 R 允许所有可能的最小路径，因此它是完全自适应的。无死锁属性的正式证明可在参考文献 15 中找到。这里我们将给出一个直观的解释。星通道之间不存在循环，因为它们由维度顺序路由定义，如第 1.4.1 节所示。星通道永远不会无限期地等待特定的非星通道，因为在可能的最短路径上的下一步总是存在可以使用的星通道。同样，非星通道也永远不会无限期地等待另一个非星通道。因此，在任何条件下都不会出现对非星通道的无限等待。这意味着基于无环星通道依赖，非星通道不会引入无限等待循环。因此它是无死锁的。

星通道路由算法的直接通道依赖（定义 4）中存在循环。星通道路由算法是 *扩展通道依赖*5 的特例。关键点是基于具有无环通道依赖的无死锁路由构建自适应路由算法。我们将在下一节讨论 *扩展通道依赖* 的更正式构造和属性。星通道路由最重要的属性是，虽然数据包可以随时使用非星通道，但它永远不会无限期地等待非星通道，并且路由函数总会选择一个星通道。如果数据包被导向非星通道，则必须在非星通道缓冲区中在有限时间内处理它，以防止死锁。因此，非星通道缓冲区在接受任何新数据包之前必须为空，否则可能发生循环等待，数据包可能永远停留在队列中间。这一更严格的规则仅应用于非星通道而不应用于星通道，以避免星通道路由算法中的死锁。

### 1.4.2.4. 扩展通道依赖

定理 1 表明，如果直接通道依赖图中没有循环，则没有死锁。这是无死锁数据路由的充分条件。在本节中，我们将介绍 *扩展通道依赖图* 的概念，该图将基于 *直接* 和 *间接* 通道依赖，并给出更宽松的无死锁条件6。

直接通道依赖的定义已在定义 4 中给出。在给出间接通道依赖的定义之前，我们将首先定义路由子函数，然后定义 *扩展* 通道依赖图并给出无死锁数据路由的定理。

#### 定义 6 路由子函数

![](img/ee6f45e0bb55740277c3dd78c38f2d88_46_0.png)

图 1.17：2-D 环形网络中星通道路由示例。数据包从 (2,0) 路由到 (3,2) 以及从 (2,1) 路由到 (0,3)。

对于给定的路由函数 \( R \) 和通道子集 \( C_1 \subset C \)，定义的路由子段 \( R_1 \) 如下

```
R_1 : N \times N \rightarrow P(C_1)
R_1(z, y) = R(z, y) \cap C_1 \quad \forall z, y \in N
```

#### 定义 7 间接通道依赖

对于给定的网络 \( G=(N, C) \)、路由函数 \( R \)、定义路由子段 \( R_1 \) 的通道子集 \( C_1 \subset C \) 以及一对通道 \( c_i, c_j \in C_1 \)，当且仅当存在从 \( c_i \) 到 \( c_j \) 的间接依赖，即

```
\exists c_1, \hat{c}_2, ..., \hat{c}_k \in \bar{C} = C - C_1 \text{ such that}

\begin{cases}
c_i \in R_1(s_i, n) \\
\hat{c}_1 \in R(d_i, n) \\
\hat{c}_{m+1} \in R(d_m, n) \quad m = 1, ..., k-1 \\
c_j \in R_1(d_k, n)
\end{cases}
```

![](img/ee6f45e0bb55740277c3dd78c38f2d88_47_0.png)

其中 $s_i$ 和 $d_i$ 分别是链路 $c_i$ 的源节点和目标节点，$n$ 是 $N$ 中的一个节点。

我们可以为发往节点 $n$ 的数据包构建从节点 $s_i$ 到 $d_j$ 的路径。在 $s_i$ 和 $d_j$ 之间，$c_i$ 和 $c_j$ 是第一个和最后一个通道，也是唯一属于 $C_1$ 的通道。它们之间使用的所有其他通道都属于 $\bar{C} = C - C_1$（图 1.18）。因此，数据包在使用 $c_i$ 和 $\bar{C}$ 中的其他通道后将使用 $c_j$。因此，通道 $c_i$ 和 $c_j$ 之间存在 *间接依赖*。

基于 *间接通道依赖* 的定义，我们可以定义 *扩展通道依赖图*，它在保证无死锁的同时拥有更多自适应路由的自由度。

#### 定义 8 扩展通道依赖图

对于给定的网络和路由函数 $R$ 的路由子函数 $R_1$，扩展通道依赖图 $D_E = (C_1, E_E)$ 定义为：$D_E$ 的顶点是定义 $R_1$ 的通道集合 $C_1$，边 $E_E$ 是通道对 $(c_i, c_j) \in C_1$，使得存在从 $c_i$ 到 $c_j$ 的直接或间接依赖。

Duato 证明的一个非常重要的定理表明，我们可以为无死锁数据路由制定更宽松的规则$^8$。

#### 定理 6 对于给定网络的路由函数 $R$，如果存在通道子集 $C_1 \subset C$，它定义了连通的路由子函数 $R_1$，且扩展通道依赖图 $D_E$ 中没有循环，则该路由函数是无死锁的。

证明：参考文献 11。

*扩展* 通道依赖图背后的关键点是路由子函数 $R_1$。我们可以允许 $C$ 中的通道依赖图存在循环，但只要定义路由子函数 $R_1$ 的 $C_1$ 中的 *扩展* 通道依赖图没有循环，仍然可以实现无死锁。因此，$C_1$ 通道就像核心通道，由路由函数 $R_1$ 实现无死锁。我们添加其余通道 $\bar{C} = C - C_1$，它们提供更多替代路径和自适应性，同时不会在 *扩展* 通道依赖图中引入循环。如第 1.4.2.3 节所述，星通道算法是 *扩展* 通道依赖图的一个示例，其中星通道和维度顺序路由函数分别为 $C_1$ 和 $R_1$。属于 $\bar{C} = C - C_1$ 的非星通道用于在星通道之上增加自适应性。我们可以检查星通道的 *扩展* 通道依赖图中没有循环，因此它是无死锁的。另一条非常重要的规则是，$\bar{C}$ 中的通道没有无限期等待，以确保所有通道中不会出现等待循环。因此，$\bar{C}$ 中通道的缓冲区在接受新数据包之前必须为空。

### 1.4.3. 部分自适应路由

在部分自适应路由算法中，路由自由度被限制为从源到目标的可能路径子集。通过这种限制，死锁避免在硬件中实现更容易且成本更低。

#### 1.4.3.1. 转向模型

转向模型已被提出，通过禁止某些转向来打破通道依赖中的所有可能循环，从而避免死锁，而无需添加虚拟通道$^{11}$。基本思想是限制最少数量的转向以防止循环，同时保持尽可能的自适应性。事实上，维度顺序路由算法是转向模型的一个特例，其中不允许从高维度到低维度的转向。显然，维度顺序路由算法禁止的转向超出了必要范围，并失去了其自适应性。为了打破循环，可能需要消除不同的转向组合。例如，对于 2-D 网格，图 1.19 显示了两个



![](img/ee6f45e0bb55740277c3dd78c38f2d88_49_0.png)

图 1.19：在二维网格中打破循环依赖的两种不同可能方式，其中虚线转向被禁止

打破循环依赖的不同可能方式。在负优先路由中，负方向信道可以在任何维度中自适应地由负方向或正方向信道随后使用，但正方向信道不允许被任何负方向信道随后使用。因此，通过禁止所有可能转向的四分之一，我们可以在没有环绕连接的 n 维网格中防止死锁。

基于哪些转向被禁止，不同源和目标对之间具有不同程度的自适应性。例如，在二维网格的负优先路由中，如果目标位于源的右上方（xd > xs, yd > ys），则从源到目标是完全自适应的（图 1.20 (a)）。另一方面，如果目标位于源的左上方（xd < xs, yd > ys），则如果只能采用最短路径，它是严格确定性的；如果允许非最短路径，则是部分自适应的（图 1.20 (b)）。在图 1.20 中，路径 (c) 不被允许，因为它违反了负优先原则。

在没有环绕连接的 n 维网格中，限制负优先路由中的正向到负向转向足以避免死锁。然而，带有环绕连接的 n 维超立方需要更复杂的方法来防止死锁。一种方法是识别环绕链路的逻辑方向。例如，如果节点 (k - 1, y) 和 (0, y) 之间的环绕链路被标记为负方向信道，那么我们可以应用上述的负优先路由。然而，这种方法将降低这些环绕信道的自适应性和利用率。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_50_0.png)

图 1.20：二维网格中转向模型 *负优先* 算法的路径示例

### 1.5. 结论

本章概述了网络互连。最近的大多数多处理器系统都选择低维 k-ary n-超立方家族作为网络拓扑，因为它们具有高带宽的可扩展性、便于数据路由的规则性以及高效实现的简单性。

介绍并比较了不同的路由流量控制方案。与存储转发和流水线电路交换相比，虫洞路由具有最低延迟。除了延迟优势外，虫洞路由所需的缓冲存储也少于存储转发。因此，虫洞路由已被大多数新一代多处理器采用为路由流量控制方案。

详细描述了包括确定性、完全自适应和部分自适应算法在内的多种虫洞路由算法。信道依赖图是无死锁虫洞路由的关键概念。虚拟信道被用于打破信道依赖图中的循环以消除死锁。不同的算法具有不同的路由能力和适应性，还具有不同的虚拟信道需求和复杂性。这些是在路由性能和硬件成本之间的设计权衡。

### 参考文献

- 1. A. AGARWAL, “互连网络性能的局限性”, IEEE Trans. on Parallel and Distributed Systems, 2(4), 398-412 (1991).
- 2. P. E. BERMAN, L. GRAVANO, G. D. PIFARRE, and J. L. C. Sanz, “托鲁斯网络中所有最小路径的自适应无死锁和无活锁路由”, in Proc. 4th ACM SPAA, 3-12 (1992).
- 3. W. J. DALLY, “面向消息驱动计算机的网络和处理器架构”, in VLSI and Parallel Computation, edited by R. Suaya and G. Birtwistle (Morgan Kaufmann, 1990), 140-222.
- 4. W. J. DALLY, “K-ary N-超立方互连网络的性能分析”, IEEE Trans. on Comput., C-39(6), 775-785 (June 1990).
- 5. W. J. DALLY, “虚拟信道流量控制”, IEEE Trans. on Parallel and Distributed Systems, 3(2), 194-205 (Mar. 1992).
- 6. W. J. DALLY and H. AOKI, “使用虚拟信道的多计算机网络中无死锁自适应路由”, IEEE Trans. on Parallel and Distributed Systems, 4(4), 466-475 (Apr. 1993).
- 7. W. J. DALLY and C. L. SEITZ, “多处理器互连网络上的无死锁消息路由”, IEEE Trans. on Comput., 36(5), 547-553 (May 1987).
- 8. JOSE DUATO, “虫洞网络中无死锁自适应路由的新理论”, IEEE Trans. on Parallel and Distributed Systems, 4(12), 1320-1331 (Dec. 1993).
- 9. T. Y. FEN, “互连网络综述”, IEEE Computer, 12-27 (Dec. 1981).
- 10. P. T. GAUGHAN and S. YALAMANCHILI, “直接多处理器网络的一类容错路由协议”, IEEE Trans. on Parallel and Distributed Systems, 6(5), 482-497 (May 1995).
- 11. C. J. GLASS and L. M. NI, “自适应路由的转向模型”, in Proc. 19th Int. Symp. on Comput. Arch., 278-287 (1992).
- 12. L. GRAVANO, G. D. PIFARRE, P. E. BERMAN, and J. L. C. SANZ, “托鲁斯网络中所有最小路径的自适应无死锁和无活锁路由”, IEEE Trans. on Parallel and Distributed Systems, 5(12), 1233-1251 (Dec. 1994).
- 13. K. HWANG, 高级计算机体系结构 (McGraw-Hill, 1993).
- 14. P. KERMANI and L. KLEINROCK, “虚拟直通：一种新的计算机通信交换技术”, Computer Networks, 3(4), 267-286 (1979).
- 15. D. H. LINDER and J. C. HARDEN, “K-ary N-超立方的一种自适应容错虫洞路由策略”, IEEE Trans. on Comput., 40(1), 2-12 (Jan. 1991).
- 16. S. M. MAHNUD, “分层多处理器多级总线网络的性能分析”, IEEE Trans. on Comput., 43(7), 789-805 (July 1994).
- 17. P. M. MERLIN and P. J. SCHWEITZER, “存储转发网络中的死锁避免 I：存储转发死锁”, IEEE Trans. on Commun., 28(3), 345-354 (Mar. 1980).
- 18. L. M. NI and P. K. MCKINLEY, “直接网络中虫洞路由技术综述”, IEEE Computer, 26(2), 62-76 (Feb. 1993).
- 19. G. D. PIFARRE, L. GRAVANO, S. A. FELPERIN, and J. L. C. SANZ, “超立方体、网格和其他网络中完全自适应最小无死锁分组路由：算法与仿真”, IEEE Trans. on Parallel and Distributed Systems, 5(3), 247-263 (Mar. 1994).
- 20. A. SILBERSCHATZ, J. PETERSON, and P. CALVIN, 操作系统概念 (Addison Wesley, 第三版, 1991).
- 21. F. A. TOBAGI, “宽带综合业务数字网的快速分组交换机架构”, Proceeding of the IEEE, 78(1), 133-167 (Jan. 1990).

![](img/ee6f45e0bb55740277c3dd78c38f2d88_54_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 构建仿真环境和建模通信系统的可重用性技术

Atika Cohen 和 Radouane Mrabet

### 2.1. 引言

过去二十年来，通信网络的动态扩张显著增长，以满足高级用户日益增长的需求。局域网的广泛使用以及 ATM 和帧中继等新技术的出现，为电信网络的管理者和设计者带来了新问题。确实，此类系统的设计、分析和性能优化是一项非平凡的任务。

如今，仿真在通信网络的计算机辅助分析、设计和管理中发挥着重要作用。事实上，仿真技术正在成熟，并在设计、开发和运营阶段得到成功应用。当网络工程师需要就性能做出决策时，它是提供详细信息的唯一可能方式。

"先仿真，后购买或构建" 正在成为常态，特别是针对 OSISIM（开放系统集成仿真器）项目。这为期四年的研究项目由“布鲁塞尔自由大学”发起，由“远程信息处理与通信服务”代表，以及 SAIT Systems（一家专注于无线电和卫星通信的比利时公司）共同发起。该项目的两个主要目标是：i) 建立一个用于建模和仿真通信系统的环境，以及 ii) to



定义一种方法论，以通用方式对通信系统相关的机制、协议和服务进行建模。

对传统仿真建模最主要的批评之一是缺乏可重用性。然而，通过广泛应用模型可重用性，可以降低使用仿真技术的成本。此外，可重用性被广泛认为是提高开发效率和质量的关键。因此，可重用性一直是这项工作发展过程中的关键词。

我们在三个层面上探讨可重用性问题：
- 从已开发并测试的软件而非从零开始创建新软件系统的可重用性
- 从已建模的构建块创建复杂模型的可重用性
- 通过组合常见功能元素来创建构建块模型的可重用性

第一层可重用性（可被视为粗粒度可重用性）被广泛应用于构建建模与仿真环境。如我们稍后将看到，该环境的原型基于四个现有软件包，这些软件包已在各自领域证明了其有用性。

可重用性的另一种方法是创建用仿真语言表达的组件，并将它们分组到一个库中。因此，库可以定义为可重用组件的数据库。设计此类库时需要考虑的问题包括：库的粒度和应用领域是什么？；组件如何创建、插入和维护？；组件之间可以表达哪些关系？；以及从库中构建复合组件所需的知识是什么，同时在组件重用过程中保持组件不变？

这种可重用性类型被采用来定义第二层和第三层可重用性。两个层次的主要区别在于组件的粒度。对于第二层，组件是网络元素，如总线、环、协议、流量源、桥接器、卫星中继器等。而第三层可重用性（被视为细粒度可重用性）将协议的功能视为可重用单元，如流量控制、错误恢复、分段和速率控制功能。

本章将在接下来的三个部分中分别阐述这三个可重用性层次。第二部分侧重于AMS（建模与仿真工作室），即在OSISIM项目背景下开发的仿真环境。第三部分描述了通信网络模型单元，称为DBM（详细基本模型）。第四部分描述了协议实体建模单元，即功能。最后一部分得出结论。

### 2.2. 仿真环境：AMS

我们应用第一层可重用性来设计用于建模和仿真通信系统的仿真环境。该环境称为AMS（建模与仿真工作室）⁵，并以模块化方式设计，以允许集成多个现有软件。

AMS与现有工具（如OPNET⁶（优化网络工程工具）、TOPNET⁷（面向对象、基于Petri网的网络评估与测试工具）和BONeS⁸（面向块的网络仿真器））的主要区别在于形式化方法以及用于描述建模组件内部结构的方式。OPNET基于扩展有限状态机的图形描述和C语言。使用TOPNET时，建模组件由一种名为PROT网络的定时Petri网类描述。BONeS采用面向块的范式开发。块以图形方式组装，用C语言编写的原语位于最低抽象级别。

与这些方法不同，我们的方法基于排队网络。事实上，排队网络模型已广泛用作建模范式，用于推导分析性能指标和基于仿真的性能指标。它们在建模计算机通信系统方面尤其有效，包括点对点通信、广播系统、分布式多址系统等。QNAP²（排队网络分析包2）已被选为建模和仿真语言。它是一个用于描述、处理和求解大型复杂离散事件流系统的软件包。它包含一种面向对象的规范语言，用于模型描述及其求解控制。

为了提供广泛的功能以便于建模通信网络，AMS一方面包含一个基本模型库，最终用户可以从中构建大量传输系统和网络；另一方面包含多个工具，用于编辑架构、进行仿真和展示结果。

接下来的两个小节组织如下。前一小节更详细地描述了AMS的功能结构，后一小节介绍了我们基于该结构开发的原型。

#### 2.2.1 AMS的功能结构

AMS以模块化方式设计。构成AMS的主要模块分为四个阶段，每个阶段由一个或多个进程处理。这些阶段是编辑阶段、ADL（架构描述语言）阶段、仿真阶段和展示阶段。图2.1说明了该结构。此外，该工作室基于以非常模块化方式构建的基本模型库，以允许更大的灵活性。

- **编辑阶段：** 在此阶段，最终用户使用AMS库中的基本模型以图形方式构建通信系统。编辑阶段由一个名为图形编辑器的专用进程管理，该编辑器对应于网络设计师的世界观，带有代表环、总线、桥接器、协议等的图标。可以为特定架构创建多个基本模型实例，并通过链接连接。编辑器能够提供大量的用户交互，用于简单的参数更改或系统的重大重新配置，并允许为极大型和复杂的模型提供分层建模能力。另一方面，没有图形功能的最终用户必须直接在ADL语言中描述其架构。

- **ADL阶段：** 此阶段主要包括将用ADL语言编写的描述翻译成QNAP2仿真语言。此外，此阶段的目标是实现若干目标，主要是定义编辑阶段与仿真阶段之间的清晰边界。这种分离将强制执行由编辑器代表的工作室交互部分与主要由模拟器代表的计算部分之间的独立性。此阶段允许将编辑器的设计与工作室计算部分的设计分开，以便任何一方的修改都不太可能导致另一方的变化。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_59_0.png)

图2.1：AMS结构

- **仿真阶段：** 此阶段的主要目标是评估先前编辑的系统的性能。此阶段由三个进程处理，即实验者、模拟器和后处理器。实验者的目标是帮助形式化适当的实验设计，以用最少的实验次数获得最大信息。模拟器进程编译并执行由ADL进程生成的QNAP2代码。执行取决于最终用户定义的实验。执行结束时，将生成所有所需的原始结果。仿真记录的结果可以使用后处理器进行统计分析，以便报告感兴趣的聚合参数。

- **展示阶段：** 此阶段旨在允许以不同方式展示仿真结果。它为最终用户提供通过可视化仿真执行来监督仿真的可能性。换句话说，它提供高级动画，例如显示消息通过模拟架构传递。此阶段由三个进程处理，即绘图器、动画器和报告器。

- **基本模型库：** AMS的核心是基本模型库，其中包括标准网络，如流行的LAN技术（以太网、令牌环、FDDI等）、WAN（X25、TCP/IP）、卫星（TDMA、FDMA等）、无线网络，以及路由器、桥接器和网关等特殊网络组件。每个基本模型



corresponds to a communication entity; it is studied, verified, and validated separately. Depending on the phase where a basic model is used, it is represented by an icon, an ADL object, or by a QNAP2 object.

#### 2.2.2 AMS 原型

The first level of reusability is extensively applied. Indeed, a prototype of AMS is developed based on four existing and proven packages except the ADL language which is developed specially for the atelier. These packages are : QNAP2, GSS^10 (Graphical Support System), S-PLUS^11 and MODLINE^12.

Figure 2.2 shows the available tools in the prototype and on which packages they are based. The simulator is based on QNAP2, the post-processor is based on S-PLUS. The graphical editor and the animator are based on GSS which provides generic graph edition facilities to make the development of graphical performance modeling tools easier. The textual editing of an architecture can be done using ADL. The Reporter, Plotter, and Experimenter processes are based on MODLINE, a modeling environment conceived to assist in all stages of the performance analysis. On the other hand, AMS integrates all these packages through MODLINE which provides its graphical user's interface to the atelier. A prototype of the atelier has been developed on a SUN machine running the SunOS operating system. It is developed in C language. At present time, about 15000 lines have been coded.

### 2.3. 通信网络建模单元：DBM

So far, we said that the library is composed of basic models. More precisely, each basic model is to be detailed so as to reflect its exact behavior, and in the following it will be called DBM for Detailed Basic Model. We applied the second level of reusability, and DBM will be considered as a reusable unit for modeling communication network components. Accordingly, it has to implement, as precisely as possible, the operations performed by the target component, the component which is modeled by means of a DBM.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_61_0.png)

A DBM can be used either as a component of a communication network or as a component of a generic model (for example complex network component). Thus, a DBM should be constructed in a very modular fashion, in order to achieve easily and efficiently this high degree of composition between DBMs.

A DBM is composed of three blocks : the Behavior Engine Block (BEB), the Interfaces Block (IB) and the Measurements Block (MeB). The structure is designed to meet the following fundamental objectives :

- Each DBM is self-contained, namely the behavior of the target component is modeled inside the DBM, and all the interactions with the outside world take place through interfaces.
- We keep in mind that each DBM may be a component of a communication system. Hence, a DBM must be connected to other DBMs; connections are made via interfaces. Interfaces have another important role, which is to free the BEB of messages exchange between the DBM and the outside world. This intends that the BEB has to handle only the behavior of the target component and not the issue of how to structure the messages.
- The main objective of modeling is performance assessment. Hence, statistical results are required. They will be processed during the simulation phase. Each DBM is intended to offer one or several measurements, which must be meaningful to an end-user.

DBMs are designed as objects which can be instantiated several times. The instances are linked together so as to mimic a given network architecture or to specialize a generic model. The connection between DBM instances have to comply with a set of constraints, in order to construct coherent systems which can operate correctly during their execution.

A DBM can be characterized by a number of parameters. The parameters are classified into two classes, the configuration parameter's class and the performance parameter's class. The parameters of the first class are transparent for the end-user, their values depend on the context where the DBM is instantiated and/or on some characteristics of the DBM. Namely, the values of these parameters are set according to the configuration of the network where the DBM is used. The parameters of the second class can be used by the end-user to assess the performance of the DBM.

The following sub-sections explain the internal structure of a DBM more thoroughly.

#### 2.3.1 Behavior Engine Block

The behavior of a target component is modeled within the BEB of its associated DBM. The BEB is an open network of stations. Each station includes a queue with limited or unlimited capacity, and one or several servers. The network of stations is open because it receives from and/or sends to the outside, through the interfaces, different messages. The configuration of the network of stations and the services offered by each station are left to the responsibility of the modeler. The complexity of the network of stations heavily depends on the complexity of the target component.

#### 2.3.2 Interfaces Block

The interfaces block is an important part of a DBM for several reasons. The modularity aspect of a DBM is reinforced by its presence. It allows the modeler to develop a DBM independently of any system of which it can be a component. Well-defined interfaces also promote the reuse of the global model. Finally, it frees the BEB of the task of message exchange with the outside world.

A DBM can have several interfaces. Their number can either be a fixed value known during the modeling phase or it can vary. In the latter case, the modeler can progressively add new interfaces to the DBM. A given interface can be instantiated one or several times if an instance of the current DBM is connected to one or several instances of a DBM through this given interface.

An interface is represented by means of two stations (figure 2.3), each station is composed of a queue and a server. The station Qin receives messages from the outside, which are meant to be sent later to the BEB. Qout receives messages from the BEB to be sent later to another DBM, which is connected to it. The services inside Qout and Qin both depend on the type of DBM connected to the current DBM as well as the type of messages to be handled by the current DBM.

#### 2.3.3 Measurements Block

The measurements block contains two types of measures. The first type reflects the behavior of a DBM, and it is associated with the BEB. The second type is associated with the interfaces, and it mainly shows the data flow entering and exiting the DBM.

The modeler of a DBM defines a list of measurements. The measurements must be meaningful to an end-user who is not specialized in the field of queueing networks. All the aspects related to this field are transparent. These measurements must be related to some metrics currently used in the field of communication systems, e.g. throughput, response delay, etc.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_63_0.png)

FIGURE 2.3 : A STANDARD INTERFACE

### 2.4. 协议实体建模单元：函数

The fine grain unit of reusability is the concept of function. A function is defined in OSI RM[4], as part of the activity of a protocol entity, knowing that most protocol entities can be expressed in terms of functions. Based on this concept, we have developed a methodology[4,15] to model protocol entities as DBMs, especially, their behavior engine blocks. Presently, only the internal structure of a DBM has been defined and not the way to describe the BEB. This leaves to the modeler the hard task of its description.

Each function will be separately developed as a reusable unit, which will facilitate its implementation, verification, and if necessary its maintenance. Based on these reusable units, which interact in a simple and well-defined way, the modeler can rapidly build well-structured models of protocol entities. Thus, the proposed methodology will help the modeler to partly fill the gap between specifying and modeling protocol entities.

On the other hand, a high degree of service flexibility can be provided. Indeed, applications can use efficient communication subsystems tailored to their individual needs. Clearly, a protocol entity pattern will be composed of a sub-set of functions selected from a library called LoF, for Library of Functions. The selection is driven by the application's needs and the services offered by the underlying sub-networks.

This approach is pursued in many other projects, specially to design the new generation of high speed transport protocols for high speed communication systems[4,17,18,19,28].

#### 2.4.1 Function Concept

The Library of functions (LoF) is a set of simple functions. LoF = {f1, f2, ..., fn} with n≥2. A simple function is defined as a function performing one task, provided this task is atomic, i.e. it does not need the cooperation of other functions to be achieved. A cooperation between functions is possible when all or part of the functions are asked to provide a given service. Henceforward, only the term "function" will be used instead of "simple function".

Three types of functions are considered : Prerequisite, Selected and Pulled functions. A function is defined as prerequisite, if and only if, it is



无论所需服务如何，始终存在于协议实体模式中。“选定函数”是由建模者最初选择并在协议实体模式中存在的函数。作为规则，选定函数必须存在于协议实体的模式中。“拉取函数”是由“模式协议确定过程”选择的函数，既不是先决函数也不是选定函数。这种类型的函数必须存在于协议实体模式中，以使模式保持一致。

每个函数 f_i 可以以不同的方式执行其任务，这意味着它必须与不同的算法相关联（术语 mechanism 也被使用）。让我们表示：

- $\Delta_i$ : 与 f_i 关联的算法集 ($\Delta_i \neq \emptyset$)
- $\Pi_i$ : 包含至少一个算法的 $\Delta_i$ 的子集 ($\Pi_i \subseteq \Delta_i$ 且 $\Pi_i \neq \emptyset$)
- 此外，我们写 f_i/$\Pi_i$ 表示函数 f_i 与其算法的一个子集相关联。$\Pi_i$ 可能只包含一个算法 A_ij（f_i 的第 j 个算法）。

函数 f/A_i 被建模为一个模块，具有明确的边界，在我们的情况中，由输入和输出集表示。Sin(f, A_i) 是函数 f/A_i 在执行期间可以使用的对象属性值的集合。显然，当算法 A_ij 执行时，这些对象属性的值可能由函数 f_i 读取。Sin(f, A_i) 永远不为空，因为当函数由事件触发并必须执行某项工作时，它至少需要知道事件的类型和/或事件发生的上下文。

Sout(f, A_i) 是 f_i 在执行算法 A_i 期间更新的对象属性值的集合。与 Sin(f, A_i) 类似，Sout(f, A_i) 的所有对象属性可能不会全部被更新。Sout(f, A_i) 永远不为空。

LoF 的函数可以分为非空子集。分区基于协议实体处理的事件类，这些事件基本可分为三类。第一类由来自应用层（即请求服务的层）的消息到达定义。第二类由来自协议实体层下方子网的段到达定义，而第三类由定时器过期定义。这种分区将允许定义同一部分内函数之间的偏序，同时不排除不同部分函数之间存在关系的可能性。

#### 2.4.2 函数之间的关系

函数可以通过两种图类型与其他函数相关：优先图和 E-Graph。在第一种图类型中，捕获函数之间的偏序，而在 E-Graph 中，捕获协议中函数的共同存在。以下是对这两种图类型的正式描述。

- 1. 优先图。LoF 同一部分内函数之间的偏序定义为操作可以执行的可接受顺序。依赖关系的原因可以被视为一种由一个函数操作且由另一个函数所需的共享信息。因此，函数 f/Ap 优先于函数 f/Ak 的必要条件是：Sout(f/Ak) ∩ Sin(f/Ap) = ∅。定义了两种主要的优先类型：强优先和弱优先。

- 强优先：函数 f/Ap 被函数 f/Pi（i ≠ j）强优先意味着，如果 f/Ak 必须成为协议实体模式的一部分，那么 f_i 也必须成为该模式的一部分，并带有一个属于 Pi 的算法（设为 Ap）。语句“函数必须成为协议实体模式的一部分”是一个一般性陈述，间接意味着函数是先决函数、选定函数或拉取函数之一。

- 弱优先：假设函数 f/Ak 必须成为协议实体模式的一部分。如果函数 f/Ap 通过弱弧被函数 f/Pi（i ≠ j）优先，那么无论 f_i 是否成为该模式的一部分，f/Ak 都将始终执行。如果 f_i 必须成为模式的一部分，那么它必须与属于 Pi 的算法相关联。

定义：与子集 Fs 关联的优先图 Gp 是一个有向图。Gp 的顶点是 F 的函数。G 的弧表示函数之间的优先关系。弧要么是“强弧”，要么是“弱弧”。每条弧都有标签。如果它连接函数 f 和 fp，则标签表示为 Lpq（f/Ap 优先于 f/Ak）。G 有两个特殊顶点，“开始”顶点和“结束”顶点。前者不被任何其他顶点优先，后者不优先任何顶点。

- 2. E-Graph。E-Graph 是可能具有弧和边的图。连接器要么是弧，要么是边。E-Graph 的顶点是 LoF 的函数。连接器的两个端点必须属于 LoF 的两个不同部分。连接两个函数 f_i 和 f_j 的连接器要么由符号 Γ 标记，要么由符号 Λ 标记。

如果函数 f/Π 通过 Γ 标记（分别，Λ 标记）的连接器连接到 f/Π，并且函数 f_i 必须与属于 Π 的算法一起成为协议实体模式的一部分，那么函数 f_j 也必须成为该协议实体模式的一部分（分别，与属于 Π_i 的算法相关联的对等协议实体模式的一部分）。在连接器是弧的情况下，反之不成立。

#### 2.4.3 协议实体模式

协议实体必须建模为 DBM 才能添加到 AMS 库中。因此，必须考虑 DBM 的内部结构。图 2.4 显示了协议实体的结构，主要是建模行为引擎块（BEB）的排队网络。实际上，BEB 由三个站和一个特定进程组成。TiM 代表 Timers Manager，专门用于定时器管理。每个站的服务执行给定部分的选定函数。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_67_0.png)

图 2.4：协议实体的 BEB 结构

尽管 BEB 的结构简单，但它之所以高效，主要有两个原因：i) 建模者可以识别给定函数应在哪个站点服务中使用；ii) 站点数量仅限于三个，因此站点之间的交互也受到限制，从而减少了模型的仿真时间。

关于测量，它们与函数概念相关。测量将被视为对函数或函数子集的钩子。一个函数可以与零个、一个或多个测量相关联。如果至少有一个测量与一个函数相关联，则该测量将用于评估该函数的行为。如果测量与一组函数相关联，则仅当该组的所有函数都被选为协议实体模式的一部分时，才会计算该测量。

协议实体的模式将根据应用需求进行定制。因此，构建协议实体模式由所需服务驱动。给定服务可以看作是协议实体必须实现的一组函数。建模者在进行选择时，必须考虑通常来自子网的外部约束。确实，这些约束要么要求选择额外的函数，要么相反，取消预选的函数。

我们开发了一个特定过程，称为 PPDP（协议模式确定过程）。它用于从 LoF 构建将提供给定服务的协议实体模式。PPDP 使用为 LoF 中可用函数定义的优先图和 $\epsilon$-graph。PPDP 同时构建协议实体模式及其对等协议实体模式。在这两种模式中，先决函数必须存在，选定函数也必须存在，可能还有其他函数以赋予所组装函数集合连贯性。

#### 2.4.4 示例

XTP$^{21}$ 是最具前途的全功能轻量级传输协议之一；它提供网络层和传输层的功能。XTP 可以提供支持分布式系统所需的全套服务。XTP 的特性包括速率控制、选择性重传、无错误模式等。

我们使用上述描述的基于函数的方法建模 XTP。建模的函数存储在 LoF 中，并分为三部分：Fmsg、Fpack 和 Ftimer。每个部分与一个事件类相关联：消息到达、段到达或定时器过期。图 2.5 显示与 Fmsg 相关的优先图。图 2.6 描绘了 $\epsilon$-Graph，其中仅显示连接的



顶点已显示。我们假设每个函数仅与一个算法相关联。

LoF = {分片, 流量控制, 速率控制, 填充, 编号, 保留, 传输 DT, 回退 N on wtme, 合并, 去填充, 重排序, 选择性重传, RTT 估计, 传输 CNTL}

Fmsg = {分片, 流量控制, 速率控制, 填充, 编号, 保留, 传输 DT}

Ftimer = {回退 N on wtme}

Fpack = (合并, 去填充, 重排序, 选择性重传, RTT 估计, 传输 CNTL).

![](img/ee6f45e0bb55740277c3dd78c38f2d88_69_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_69_1.png)

### 2.5. 结论与未来方向

本工作在 OSISIM 项目背景下完成。主要贡献在于一方面强调可重用性概念，用于设计仿真环境；另一方面，用于定义可重用网络组件库的两种不同粒度级别。回顾起来，可以清楚地看到可重用性对高质量软件和模型开发所产生的积极潜在影响。

我们的名为 AMS 的仿真环境设计基于现有软件组件，这些组件在各自领域证明了其有用性。为了高效地进行此集成，提出了工作室的模块化结构。

AMS 的核心是其详细基本模型（DBM）库。每个 DBM 的设计旨在符合最重要的标准，即可重用性。确实，每个 DBM 可用于多种网络架构，并可作为通用和复合模型的组件。第 3 节专门描述了 DBM 的内部结构。

本研究最重要的贡献是定义了一种将协议实体建模为 DBM 的方法论。随后，我们尝试部分弥合规格说明与建模之间的差距。第 4 节介绍了基于函数概念的该方法论。简单函数被建模为可重用模块并存储在库中。

基于函数的方法论旨在帮助建模者高效、快速地构建针对新一代网络设计的新协议，这些网络可提供多种服务。这些新协议可根据用户要求动态定制。

本工作中完成的工作可在多个方向上改进。我们反思过程中出现的主要研究方向是应用混合仿真建模（HSM）技术 [25]，以解决仿真执行缓慢这一主要缺点。HSM 的目标是构建在一方面比纯分析模型更具代表性，另一方面相较于纯仿真模型能显著降低执行时间的模型。HSM 技术已用于特定情况，但未考虑可重用性。

为了更正式地定义 HSM，我们参考了 Shanthikumar 和 Sargent [24] 引入的分类，该分类通过考虑仿真与分析模型之间四种不同的交互方式，区分了四类 HSM。具体而言，其中两类（I 和 II）包括随时间结合仿真与分析解，无论是并行还是通过联合求解过程。其他两类（III 和 IV）考虑整个系统的纯分析或仿真模型，并分别使用仿真或分析解来表示系统的一部分。在我们的情况和为了可重用性目的，必须更彻底地研究第四类 HSM。实际上，整个系统只能通过仿真来求解，其中一部分或多个部分建模为分析模型。

### 2.6. 参考文献

- [1] W. TRACZ, 《软件复用：新兴技术》(IEEE Computer Society Press, 1990).
- [2] E.T. SAULNIER 和 B.J. BORTSCHELLER，“仿真模型可重用性”，IEEE Communications Magazine, 32, 64 (1994).
- [3] R. MRABET，“面向性能评估的通信系统可重用性与分层仿真建模：仿真环境、基本与通用模型、传输协议。”博士论文，应用科学学院，布鲁塞尔自由大学，比利时布鲁塞尔，1995 年 6 月.
- [4] A. COHEN 和 R. MRABET，“AMS：面向开放系统的集成仿真器”，IEEE GLOBECOM’93 会议论文集。（休斯顿，德克萨斯州，1993 年 11 月 29 日－12 月 2 日），656.
- [5] COHEN 和 R. MRABET，“通信系统建模与仿真环境：基于卫星骨干网系统的应用”，《国际卫星通信杂志》，13, 147 (1995).
- [6] F.H. DESBRANDES, S. BERTOLOTTI, 和 L. DUNAND，“OPNET 2.4：通信网络建模与仿真环境”，欧洲仿真研讨会论文集。（代尔夫特，荷兰，1993 年 10 月），609.
- [7] M. A. MARSAN, G. BALBO, G. BRUNO, 和 F. NERI，“TOPNET：通信网络可视仿真工具”，《IEEE 通信选区期刊》，8, 1735 (1990).
- [8] K. S. SHANMUGAN, V. S. FROST, 和 W. LARUE, "面向块的网络仿真器", Simulation, 83 (1992).
- [9] SIMULOG S.A. "QNAP2 用户手册", Version 10, (1992).
- [10] SIMULOG S.A. "GSS 用户指南", Version 4, (1992).
- [11] MATHSOFT INC. STASCI, "S-PLUS 用户指南", Version 3.2, (1993).
- [12] SIMULOG S.A "MODLINE 用户指南", Version 3.3, (1995).
- [13] ISO 国际标准 7498, "信息处理系统 — 开放系统互连：基本参考模型", (1984).
- [14] A. COHEN 和 R. MRABET, "面向性能评估的通信协议基于函数的建模方法论", Proceedings of International Conference on Communication Systems, (新加坡, 1994 年 11 月 14-18 日), 90.
- [15] A. COHEN 和 R. MRABET, "面向性能评估的基于函数的通信协议实体建模：XTP 应用", Proceedings of Twelfth International Conference on Computer Communication, (韩国首尔, 1995 年 8 月 21-24 日), 75.
- [16] D.D. CLARK 和 D.L. TENNENHOUSE, "新一代协议的架构考量", Computer Communications Review, 20, 200 (1990).
- [17] Z. HASS, "宽带 ISDN 高速通信协议结构", IEEE Network Magazine, 5, 64 (1991).
- [18] M. ZITTERBART, "高速传输组件", IEEE Network Magazine, 5, 54-63 (1991).
- [19] D.C. FELDMEIER, "高速通信系统架构概念框架", IEEE Journal on Selected Areas in Communications, 11, 480 (1993).
- [20] D.C. SCHMIDT 和 T. SUDA, "高性能通信系统传输系统架构服务", IEEE Journal on Selected Areas in Communications, 11, 489 (1993).
- [21] Protocol Engine Inc., Xpress 传输协议, Version 4.0 (1995).
- [22] V.S. FROST, W. WOOD LARUE, 和 K.S. SHANMUGAN, "计算机通信网络仿真高效技术", IEEE Journal on Selected Areas in Communications, 6, 146 (1988).
- [23] S. BALSAMO, M. CAPPUCCI, L. DONATIELLO, 和 R. MIRANDOLA, “关于混合仿真方法论的一些评述,” Proceedings of Summer Computer Simulation Conference, (加拿大卡尔加里, 1990 年 7 月 16-18 日), 30.
- [24] J.G. SHANTHIKUMAR 和 R.G. SARGENT, “混合仿真/分析模型与建模的统一视角”, Operations Research, 31, 1031 (1983).

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 第 3 章

## GSPN 和 SWN 中的约简：概述与应用示例

M. Ajmone Marsan, S. Donatelli
G. Franceschinis, F. Neri

### 3.1. 引言

用于不同类型真实系统（分布式计算机架构、电信网络、柔性制造系统等）性能分析的随机建模方法，可分为两大类：分析法和仿真法。两者都受到模型规模增长所带来的巨大复杂性增加的困扰，这本质上归因于所谓的“状态空间爆炸问题”，即模型中可能状态数量的非凡增加。

当状态空间变得异常庞大时，仿真变得昂贵，因为状态空间探索需要巨大的 CPU 时间，尤其是当许多状态很少被访问时（这种情况经常发生）。相反，分析方法难以应用，因为它们通常需要求解包含每个状态一个方程的方程组。





随机建模中唯一部分免受此规模问题影响的领域是产品形式排队网络。这就是产品形式排队网络被如此广泛使用，并在可能时被采用为建模范式的原因。然而，众所周知，许多重要的系统特征无法由产品形式排队网络模型捕获（同步、被动资源、客户拆分和合并、某些类型的阻塞和丢失等）。当这种情况发生时，性能建模的分析方法通常基于直接的马尔可夫系统描述，或者基于用某种版本的随机Petri网（SPN）表示系统特征。

与直接方法相比，SPN的优势在于系统动态的图形描述，以及可用于证明模型某些定性属性的结构的可用性。然而，为了推导定量性能结果，SPN模型必须转换为等价的连续时间马尔可夫链（CTMC）；然后使用标准技术求解该CTMC，并可从其解中计算所需的聚合性能指标。

SPN模型中*结构*的可用性也可以在求解步骤的初步阶段加以利用，以产生一个更小的CTMC，该CTMC将提供与原始模型完全相同的聚合性能预测。这可以通过应用*规约规则*来实现，这些规则允许简化SPN结构，并相应地减少状态数，这相当于对原始CTMC进行聚合。

本章概述了GSPN（广义SPN）和SWN（随机良构网——一种有色SPN）已知的规约规则。规约规则基于利用模型中的对称性以及消除即时转换。

对称随机轮询系统的GSPN和SWN模型被用作运行示例：规约规则应用于两者，展示了规约方法的有效性。

在我们的介绍中，我们假设读者对GSPN和SWN建模形式主义有一些，至少是初步的了解。读者可以在文献中找到GSPN的原始定义，以及允许在网级别指定概率参数的GSPN定义的第二个版本。关于GSPN的教程也可用³⁴。该主题的更广泛介绍由Ajmone等人的最近著作提供⁵。SWN形式主义的定义可以在Chiola等人¹²中找到。

关于GSPN规约技术的原始著作由Chiola等人⁹和Simone等人¹⁸发表。将GSPN规约技术首次应用于随机轮询系统模型是由Ajmone等人⁹提出的。描述对SWN模型进行规约的第一篇论文由Chiola等人⁷,¹⁰发表。

本章中使用的一些规约技术是新颖的。GSPN的一些较简单规则早已为人所知，但此处首次明确提出。SWN中的结构去色方法之前仅针对无时模型定义，其在有时域中应用的规则在此首次提出。本章还介绍了两个用于颜色组件部分去色的新规则。同样，消除即时转换的规则之前仅针对无颜色网定义，此处将其扩展到有颜色模型。

本章中描述的所有GSPN和SWN模型均使用GreatSPN 1.7软件包¹³开发和求解。

本章组织如下。第3.2节概述了最有用的GSPN规约技术，第3.3节提供了将GSPN规约规则应用于对称随机轮询GSPN模型分析的示例。第3.4节简要回顾了SWN形式主义，并介绍了SWN规约规则；第3.5节展示了如何通过应用SWN规约规则来减少随机轮询系统的SWN模型。第3.6节以对GSPN和SWN规约方法的比较结束，并指出将SWN规约过程自动化作为求解SWN模型的有用中间步骤的可能性。

### 3.2. GSPN规约

为了让读者初步了解本章所涉及的问题，我们可以使用一个非常简单的示例。考虑图3.1中的两个SPN模型。它们提供了三个开关动态的两种表示，这些开关保持打开和关闭

![](img/ee6f45e0bb55740277c3dd78c38f2d88_78_0.png)

图3.1. 三个开关的两个模型

指数分布的随机时间段。我们假设三个开关行为的概率描述相同：因此系统具有高度对称性。

顶部的SPN，标记为(a)，显示了一个模型，其中每个开关的身份被明确表示，并与单个开关动态基本描述的三个副本中的一个相关联。相反，底部的SPN，标记为(b)，显示了一个模型，其中开关的身份丢失。转换T1到T6的服务器语义无关紧要，而转换T7和T8是无限服务器类型，以正确表示多个开关同时保持打开（或关闭）的可能性。从模型(a)的演化中，可以知道有多少个开关是打开的，以及哪些是打开的。从模型(b)的演化中，只能知道有多少个开关是打开的，而不知道它们的身份。然而，对于性能指标的计算，鉴于系统的对称性，打开开关的身份无关紧要。因此，使用模型(b)来描述我们系统的动态可能就足够了，特别是如果这样做能带来收益。

我们获得的显然是状态空间大小的减少，这是由于消除了导致状态数量增长的组合元素之一。用N表示开关的数量（在我们的情况中N = 3，但结果可以扩展到任何N），两个模型的状态空间基数（即可达集RSa和RSb）为：

| 模型 | 状态空间基数 |
|-------|------------------------|
| RS_a | 2^N = 8 |
| RS_b | N + 1 = 4 |

尽管在这个非常简单的示例中我们只获得了2倍的收益，但读者应该注意，情况(a)中状态空间增长的规律是指数的，而在情况(b)中它是线性的。

从底层马尔可夫过程的角度来看，我们可以轻松理解模型(b)生成的CTMC对应于模型(a)得到的CTMC的聚合^16。

我们用作第一个示例的系统的简单性可能会让读者相信：i)规约方法仅适用于非常简单和特殊的情况；ii)规约规则的应用是平凡的。在本章中，我们展示规约规则确实可能非常强大，但有时应用起来棘手。此外，我们展示规约规则可以产生模型状态空间的剧烈减少。

由于本章的性质，我们对GSPN规约规则的概述相当非正式，并且由于空间限制相当简洁；希望了解更多细节和正式定义的读者请参阅原始论文^9,18。

#### $RR_1$: 隐式位置的删除

规则$RR_1$消除一个位置$p$及其所有输入和输出弧，如果该位置可以被识别为隐式，即，如果其标记是其他位置标记的确定性函数，并且它从不参与确定网的演化，或影响其输出转换的使能度^17,14（参见Simone^18中的规则$R1$）。

#### $RR_2$: 删除不修改标记的定时转换

规则$RR_2$删除一个定时转换$T$及其所有输入和输出弧，如果定时转换的触发不修改GSPN的标记，即，如果转换的输入集与转换的输出集重合。





#### $RR_3$: 删除冗余即时转换

规则 RR3 消除只有一个输入场所、且该场所的唯一输出转换为 t，并且只有一个输出场所（该场所的令牌使能优先级不高于 t 的转换）的即时转换 t；t 的输入场所和输出场所合并为一个。

#### $RR_4$: 非冲突定时转换的规约

规则 RR4（在 Simone$^{19}$ 中编号为 R2）考虑一个具有无限服务器语义且与其他转换不冲突、且只有一个输入场所的定时转换 T。该场所是 k 个持久的即时转换 t1,...,tk 的唯一输出（如果一个转换一旦被使能，在触发前不能被禁用，则称其为持久）。

定时转换 T 和 k 个即时转换 t1,...,tk 被替换为 k 个定时转换 T1,...,Tk，每个定时转换的输入集合为对应的即时转换的输入集合（T1 对应 t1，以此类推），输出集合为 T 的输出集合。每个定时转换 T1,...,Tk 都具有无限服务器语义，且与 T 具有相同的速率。

#### $RR_5$: 表观冲突的规约

规则 RR5 将一组冲突转换 u1,...,uk（优先级相等的即时转换，或具有单服务器或无限服务器语义的定时转换）及其权重 w1,...,wk 规约为仅一个转换 u，前提是所有转换具有相同的输入场所和输出场所集合，以及相同的输入弧和输出弧权重。

唯一剩余的转换 u 具有权重 W(u) = \sum_{i=1}^k w_i。

#### $RR_6$: 互斥转换集的规约

规则 RR6 将一组互斥转换 u1,...,uk（优先级相等的即时转换，或具有单服务器或无限服务器语义的定时转换）及其相同权重 w 规约为仅一个转换 u，前提是满足以下条件：
- 所有转换在标记上引起相同的修改；
- k 个原始转换中每个的使能条件可表示为 Phi_i /\ Psi_i，i = 1,...,k，且 V_{i=1}^k Phi_i = TRUE 以及 V_i : j != j, Psi_j /\ Psi_i = FALSE（Phi_i 和 Psi_i 表示为关于场所标记的条件的合取）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_81_0.png)

图 3.2. 规则 $RR_6$ 的应用 - a) 原始子网 - b) 规约子网。

唯一剩余的转换 u 具有权重 w，且其输入弧、输出弧和抑制弧使其在标记上引起与原始转换 u_j（j = 1, ..., k）相同的修改，且其使能条件为 $\Psi$。

图 3.2 显示了该规则应用的示例，其中 $\Phi_1 = (p_1 > 0) \wedge (p_2 > 0)$，$\Phi_2 = (p_1 = 0) \wedge (p_2 > 0)$，$\Phi_3 = (p_1 > 0) \wedge (p_3 = 0)$，$\Phi_4 = (p_1 = 0) \wedge (p_3 = 0)$，且 $\Psi = (p_2 > 0)$。

如果转换 u 为具有无限服务器语义的定时转换，则可能需要将新定时转换 u 的速率转换为与标记相关的速率，以考虑到某些输入场所可能与转换断开连接，因此其使能程度可能受到规约的影响。

#### $RR_7$: 即时子网的规约

规则 $RR_7$ 将具有一个唯一使能标记的即时转换子网规约为（扩展的）自由选择即时转换冲突。这是通过显式考虑即时子网内所有可能路径来完成的。

考虑一个开放子网 A，其边界转换通过输入场所 $q_1, ..., q_r$ 与网的其余部分连接，并通过输出场所 $p_{11}, ..., p_{k_{s_a}}$ 连接（注意某些 $p_{ij}$ 可能与某些 $q_h$ 重合，且 $p_{ij}$ 不必全部不同）。

规约网包含一个即时转换 $t_i$，对应于从输入接口场所 $q_1, ..., q_r$ 的（唯一）初始标记 ($M_{0A}$) 到每个可能最终标记 $M_i$ 的每个即时转换序列 $\sigma_i$。如果只有一个 \(\sigma_i\) 导致标记 \(M_i\)，则相应即时转换的权重为 \(\sigma_i\) 中所有转换触发概率的乘积。

如果存在多个从 \(M_{0A}\) 到每个 \(M_i\) 的序列，则即时转换权重可轻松计算为触发概率乘积的求和（参见 Simone\(^{18}\) 中的规则 \(R4\)）。

#### $RR_8$: 即时转换自由选择冲突的操作

规则 $RR_8$ 将由定时转换前置的即时转换自由选择冲突转换为定时转换的自由选择冲突，如图 3.3 所示，其中转换 \(T_1, ..., T_n\) 为定时转换，转换 \(t_1, ..., t_k\) 为具有相同优先级的即时转换。

场所 \(p\) 扮演缓冲区的角色，无论转换向其中放入或取出令牌，它都接收并发送相同数量的令牌。所有新转换均为定时转换，速率如下：

![](img/ee6f45e0bb55740277c3dd78c38f2d88_82_0.png)

在此情况下，定时转换的无限服务器语义是允许的（参见 Simone\(^{18}\) 中的规则 \(R5\)）。

#### $RR_9$: 非自由选择即时转换冲突的操作

规则 $RR_9$ 将由定时转换前置的非自由选择即时转换冲突转换为定时转换的非自由选择冲突。图 3.4 显示了此类转换的示例，其中转换 \(T\) 为定时转换，转换 \(t_1, t_2\) 为具有相同优先级的即时转换。如果多个定时转换向即时转换的输入场所放入令牌，或从抑制场所撤出令牌，则在即时转换从网中移除之前，必须对每个定时转换应用该规则。

必须考虑定时转换触发后非自由选择冲突中即时转换的每种可能演化，并且在规约网中每种演化对应一个定时转换。新创建的定时转换的速率为原始定时转换速率与相关触发序列概率的乘积。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_83_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_83_1.png)

图 3.3. 规则 $RR_8$ 的应用 – a) 原始子网 – b) 规约子网

![](img/ee6f45e0bb55740277c3dd78c38f2d88_84_0.png)

图 3.4. 规则 $RR_9$ 的应用 - a) 原始子网 - b) 规约子网

作为规约的结果，某些（输出）场所（定时转换的）可能与网的其余部分断开连接：这些场所可以从规约网中移除。

如果定时转换具有无限服务器语义，则可能需要将新创建的定时转换的速率转换为与标记相关的速率，以考虑到引入了可能改变转换使能程度的新输入场所。

该规则的首次介绍可见于 Chiola et al.$^{9}$，其中包含更多细节。

#### $RR_{10}$: 即时转换冲突与定时转换冲突的交换

规则 $RR_{10}$ 允许即时转换和定时转换自由选择冲突的反转，隐式地识别并消除底层随机过程的一些对称性。这相当于对 GSPN 底层 CTMC 进行聚合。

规则 $RR_{10}$ 操作即时转换和定时转换自由选择冲突的组合，如图 3.5 所示。转换 $t_i$ 为优先级相等的即时转换，而转换 $T_{ij}$ 为定时转换，且 $k$ 个自由选择定时冲突中的任何一个中的 $n$ 个定时转换具有相同顺序的相同速率（对于任何 $j$，$W(T_{ij}) = w_j$）。即时转换 $t_i$ 具有权重 $W(t_i) = w'_i$。

在规约网中，转换 $X_j$ 为定时转换，其权重为 $W(X_j) = w_j$。所有其他转换均为即时转换，具有相同优先级，权重为 $W(x_{ji}) = w'_i$，且 $W(v) = 1$。

在此情况下，为了使规约规则成立，定时转换的无限服务器语义是必要的（参见 Simone$^{18}$ 中的规则 $R6$）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_85_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_85_1.png)

图 3.5. 规则 $RR_{10}$ 的应用 – a) 原始子网 – b) 规约子网

#### $RR_{11}$: 相同子网的折叠

规则 $RR_{11}$ 允许将 $N$ 个相同子网叠加（折叠）为一个子网。

应用 $RR_{11}$ 的前提是 $N$ 个子网均为状态机，每个子网的输入弧指向单个场所，且每个子网的输出弧指向所有副本共享的同一组场所。此外，所有定时转换应具有无限服务器语义。

在规约网中仅存在一个子网，所有输入弧均指向单个输入场所。

该规则也识别并消除底层随机过程的一些对称性，对应于 GSPN 底层 CTMC 的聚合。

### 3.3. 轮询系统 GSPN 模型的规约

单服务器循环轮询系统（最简单、最常见的轮询系统）由一组接收外部世界到达的等待队列，以及一台循环访问队列、为之后离开系统的客户提供服务的服务器组成。

虽然传统轮询模型仅考虑一台服务器的可用性，但一个新兴的研究领域是多服务器轮询模型，也称为多服务器多队列（MSMQ）系统。

描述多服务器轮询系统的行为需要定义多个参数和操作规则。在此，我们考虑多服务器轮询模型，其中：*队列数量* 等于 $N (\ge 1)$；每个队列的*存储容量* 等于 1，因此任何时候每个队列中最多只能有一个客户；the



每个队列的客户到达过程为速率 $\lambda$ 的泊松过程，由于存储容量有限而出现中断；服务器数量等于 $S$ ($1 \le S \le N$)；每个队列和每个服务器的客户服务时间为独立、服从指数分布的随机变量，均值为 $1/\mu$；轮询顺序为随机：下一个被访问的队列根据涵盖所有队列（包括刚刚访问过的队列）的均匀分布选择；服务器从一个队列走到下一个队列的时间为独立、服从指数分布的随机变量，均值为 $1/\omega$。

由于存储容量限制为一个客户，无需指定排队规则（通常为 FCFS）、服务规则（通常为 limited、gated 或 exhaustive）以及服务器利用策略（即在一个队列中可同时提供服务的服务器最大数量）。

图 3.6 展示了一个描述具有四个队列的多服务器随机轮询系统的 GSPN 模型。它明显由四个队列子模型的副本组成，通过描述队列选择和服务器移动的子模型连接。我们将使用上标 (q) 来表示某个位置（或转换）属于队列 q 的模型。初始标记（在位置 $p_0^{(q)}$ 中有 $S$ 个标记，在位置 $p_q^k$ 中有一个标记，q = 0, 1, 2, 3）定义了系统中的服务器数量，以及它们的初始位置和各个队列的初始状态。

考虑描述各个队列内部组织的子网。转换 $T_a^{(q)}$ 模拟队列 q（q = 0, 1, 2, 3）的客户到达过程。等待服务器的客户排队在位置 $p_0^{(q)}$ 中，而位置 $p_q^k$ 中的一个标记表示在轮询队列 q 时的服务器。如果服务器在轮询队列时发现有等待客户，则转换 $t_q^f$ 触发，从而可以提供服务；如果服务器没有发现等待客户，则 $t_q^0$ 触发，服务器移动到下一个队列。位置 $p_q^k$ 中的一个标记表示正在接受服务的队列 q 的客户，以及在队列 q 提供服务时的服务器。$T_q$ 是定时转换，延迟等于客户服务时间。如果发现有等待客户，服务器在队列 q 的访问结束时（由 $T_q$ 触发表示服务完成后）移动到路由位置 $p_q^k$；如果没有发现等待客户，则在 $t_q^0$ 触发后移动)。

现在考虑描述下一个被访问队列的选择及向该队列移动的子网。离开队列 q 的服务器由

![](img/ee6f45e0bb55740277c3dd78c38f2d88_88_0.png)

图 3.6. 多服务器随机轮询系统的第一个 GSPN 模型

| 转换 | 权重 | 优先级/语义 |
|---|---|---|
| $t_4^{(q)}$ | 1 | 1 |
| $t_5^{(q)}$ | 1 | 1 |
| $t_6^{(q)}$ | 1 | 1 |
| $T_a^{(q)}$ | $\lambda$ | 无关 |
| $T_s^{(q)}$ | $\mu$ | 无关 |
| $T_\omega^{(q)}$ | $\omega$ | 无限服务器 |

表 3.1. 多服务器随机轮询系统第一个 GSPN 模型中转换的特征（p, q = 0, 1, 2, 3）

位置 $p^{(q)}$ 中的一个标记建模；下一个队列的选择由四个即时转换 $t_{r_0}^{(q)}, t_{r_1}^{(q)}, t_{r_2}^{(q)}$ 和 $t_{r_3}^{(q)}$ 组成的自由选择冲突建模。转换 $t_i^{(q)}$ 的触发对应于选择索引为 p 的队列作为下一个被访问的队列。由于下一个被访问的队列必须根据涵盖所有队列的均匀分布选择，因此四个即时转换具有相同的权重。选择下一个队列后，服务器走向所选队列。定时转换 $T_{up}^{(q)}, p = 0, 1, 2, 3$ 模拟从队列 q 到达队列 p 的行走时间；由于它们具有无限服务器语义，在标记 M 中它们被赋予速率 $M(p_{up}^{(q)})\omega$，其中 $\omega^{-1}$ 是从一个队列移动到下一个队列所需的平均行走时间，M(p) 是位置 p 中的标记数量。

图 3.6 中 GSPN 模型的定时转换和即时转换的特征总结于表 3.1。最后一列给出了即时转换的优先级和定时转换的服务语义；对于转换 $T_a^{(q)}$ 和 $T_s^{(q)}$，此规范无关紧要，因为它们的使能度最多为一。

图 3.6 中 GSPN 模型的对称性可用于模型规约。这种规约通常可以通过应用前面介绍的规约规则来实现；其他时候则需要建模人员的干预。

作为第一步，可以将规则 $RR_{11}$ 应用于图 3.6 的 GSPN 模型，以折叠描述下一个队列选择及向该队列移动的子网。这样，我们得到图 3.7 的 GSPN 模型，其中位置 $p_*$ 是位置 \( p_i^{(0)}, p_i^{(1)}, p_i^{(2)} \) 和 \( p_i^{(3)} \) 的折叠等价项，图 3.7 中表示下一个实例选择的四个即时转换中的每一个都是通过折叠图 3.6 中的四个即时转换获得的；例如，\( t_{i0} \) 表示选择队列 0，并源自 \( t_{i0}^{(0)}, t_{i0}^{(1)}, t_{i0}^{(2)} \) 和 \( t_{i0}^{(3)} \) 的折叠。对定时转换和位置进行了类似的折叠。

现在可以将规约规则 \( RR_{10} \) 应用于图 3.7 的 GSPN 模型，以获得图 3.8 的 GSPN 模型。为了应用规则 \( RR_{10} \)，我们必须考虑仅存在一个位置 \( q_i \)（即位置 \( p_i \)）的简单情况，且转换 \( t_i \) 的角色由 \( t_{iq} \) 扮演，其中 \( q = 0, 1, 2, 3 \)。每组转换 \( T_{ij} \) 则仅包含定时转换 \( T_{wi} \)。

在图 3.8 中，转换 \( T_w \) 是类型 \( X_i \) 的唯一转换，转换 \( x_{ij} \) 的角色由转换 \( t_{ri} \) 扮演。请注意，由于仅存在一个位置 \( q_i \)，通过 \( RR_{10} \) 应用产生的转换 \( v \) 通过 \( RR_3 \) 被消除。

从模型角度来看，最后一步规约预先执行了服务器在选择下一个队列之前的行走；由于离开队列的服务器必须行走，且行走时间与下一个队列无关，因此下一个队列的选择可以在行走后进行。

表 3.2 的第二、第三和第四列显示了在两个服务器（\( S = 2 \)）且队列数量增加的情况下，图 3.6、3.7 和 3.8 中三个 GSPN 模型的可触及和消失状态空间的基数。尽管在三种情况下，总状态数随 \( N \) 的增长始终是组合性的，但对称性的利用带来了非常显著的规约，特别是对于较大的 \( N \) 值（当 \( N = 6 \) 时，规约超过一个数量级）。

请注意，迄今我们所介绍的所有模型都对服务器数量 \( S\) 参数化，但不对系统中的队列数量 \( N\) 参数化；确实，要改变 \( S \) 的值，我们只需更改初始标记，而要改变 \( N \) 的值，则必须修改网的结构。

由于系统是完全对称的，即所有队列都可以用相同的参数来表征，并且下一个队列的选择基于均匀概率分布，因此可以生成一个非常紧凑的模型，其中队列不单独建模。这产生了一个 GSPN 模型，具有相对于队列数量参数化的显著属性。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_91_0.png)

图 3.7. 通过将规则 $RR_{11}$ 应用于图 3.6 的 GSPN 模型获得的 GSPN 模型

![](img/ee6f45e0bb55740277c3dd78c38f2d88_91_1.png)

图 3.8. 通过将规则 $RR_{10}$ 和 $RR_3$ 应用于图 3.7 的 GSPN 模型获得的 GSPN 模型





| N | Fig. 3.6 | Fig. 3.7 | Fig. 3.8 | Fig. 3.9 | Fig. 3.10 |
|---|---|---|---|---|---|
| 2 | 57/62 | 21/34 | 9/24 | 6/8 | 6/5 |
| 3 | 474/384 | 90/141 | 26/80 | 9/12 | 9/7 |
| 4 | 2712/1744 | 312/476 | 72/240 | 12/16 | 12/9 |
| 5 | 12480/6640 | 960/1435 | 192/672 | 15/20 | 15/11 |
| 6 | 49776/22560 | 2736/4026 | 496/792 | 18/24 | 18/13 |
| 7 | — | 7932/10745 | 1248/4608 | 21/28 | 21/15 |
| 8 | — | 19200/27640 | 3072/11520 | 24/32 | 24/17 |
| 9 | — | — | 7424/28160 | 27/36 | 27/19 |
| 10 | — | — | 17664/67584 | 30/40 | 30/21 |
| 50 | — | — | — | 150/200 | 150/101 |
| 100 | — | — | — | 300/400 | 300/201 |

表 3.2. 各种带有两台服务器且队列容量均为一的随机轮询系统 GSPN 模型的状态空间基数（有形/消失）

队列也是如此。

需要注意的是，尽管描述单个站点的子网是相同的，但我们无法应用规则 RR11，因为相同的子网不是状态机，因此缩减过程不是自动的。

由于假设所有队列的存储容量均为 1，系统中正在接受服务的客户总数等于有客户正在接受服务的队列数，等待的客户总数等于有客户在等待的队列数。这使得系统的全局状态可以被识别为各队列单独状态的总和。

下一待访问队列的等可能选择使得在下一队列提供服务的概率可以写为 Nq/N = Cq/N，其中 Nq 和 Cq 分别是有等待客户的队列数和系统中等待客户的总数。同样，由于服务正在进行而无法在下一队列提供服务的概率可以写为 Ns/N = Cs/N，其中 Ns 和 Cs 分别是有客户正在接受服务的队列数和系统中正在接受服务的客户总数。最后，由于缓冲区为空而无法在下一队列提供服务的概率可以写为 Na/N = Ca/N，其中 Na 和 Ca 分别是缓冲区为空的队列数和系统中空缓冲区的总数。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_93_0.png)

图 3.9. 对称多服务器随机轮询系统的抽象 GSPN 模型

| transition | weight | priority/semantics |
| :--- | :--- | :--- |
| $t$ | 1 | 2 |
| $t_a$ | $M(p_a)/N$ | 1 |
| $t_q$ | $M(p_q)/N$ | 1 |
| $t_s$ | $M(p_s)/N$ | 1 |
| $T_a$ | $\lambda$ | infinite-server |
| $T_s$ | $\mu$ | infinite-server |
| $T_w$ | $\omega$ | infinite-server |

表 3.3. 对称多服务器随机轮询系统紧凑 GSPN 模型中迁移的特性

如图 3.9 所示，可以构建带有 $N$ 个队列的对称多服务器随机轮询系统的紧凑 GSPN 模型。该 GSPN 模型中迁移的特性总结于表 3.3。

系统的全局状态由三个量定义：缓冲区为空的队列数（$N_a$）、有等待客户的队列数（$N_q$）和行走服务器的数量。需要注意的是，由服务器服务的队列数（$N_s$）仅仅是前两个量之和相对于 $N$ 的补数（$N_s = N - N_a - N_q$），这也等于忙碌服务器的数量。

这些汇总量在 GSPN 中由场所 \(p_a, p_0, p_w\) 和 \(p_s\) 的标记表示。场所 \(p_a\) 中的代币表示缓冲区为空的队列（\(M(p_a) = N_a\)），场所 \(p_s\) 中的代币表示有等待客户的队列（\(M(p_s) = N_s\)），场所 \(p_w\) 中的代币表示行走服务器。场所 \(p_s\) 中的代币还模拟正在接受服务的队列以及忙碌服务器（\(M(p_s) = N_s\)）。

因此，\(T_s\) 是一个速率为 \(M(p_s)\lambda\) 的定时迁移，模拟中断的泊松到达过程的叠加，\(T_s\) 具有速率 \(M(p_s)\mu\)，并模拟 \(M(p_s)\) 个并行服务活动，\(T_w\) 具有速率 \(M(p_w)\omega\) 以模拟当前正在进行的服务器行走。

场所 \(p_s\) 是决定下一待访问队列的场所：该选择通过触发三个冲突的即时迁移 \(t_a, t_q\) 或 \(t_s\)（均优先级为 1）之一来实现，分别对应选择缓冲区为空的队列、有等待客户的队列或服务正在进行的队列。

我们带有 \(N\) 个队列和 \(S\) 台服务器的多服务器随机轮询系统 GSPN 模型的初始参数化标记在场所 \(p_a\) 中有 \(N\) 个代币，在场所 \(p_s\) 中有 \(S\) 个代币。

模型的原理如下。当服务器在一个队列终止服务（触发 \(T_s\)）时，它必须执行一次行走（触发 \(T_w\)），如前所述，这可以在选择下一待访问队列之前完成。在这个抽象模型中，队列不是单独建模的，因此我们不是显式地建模下一待访问队列的选择，而是建模选择的原因和后果（这是从底层随机模型角度来看唯一相关的信息）。服务器以概率 \(M(p_s)/N\) 选择一个有等待客户的队列。该选择以存在至少一个有等待客户的队列为条件，并在 GSPN 中由即时迁移 \(t_q\) 建模，其权重（概率）是 \(M(p_s)/N\)。作为这一选择的结果，一个客户将被服务；因此等待客户数 \(M(p_s)\) 减 1，而正在接受服务的队列数 \(M(p_s)\) 加 1（通过优先级为 2 的即时迁移 \(t\) 的触发），并且可以开始新的服务（定时迁移 \(T_s\) 被启用）。或者，服务器可以以概率 \(M(p_a)/N\) 选择缓冲区为空的队列，或者可以以概率 \(M(p_s)/N\) 选择服务正在进行的队列。第一个选择由

by transition \( t_a \)，而第二个选择由 transition \( t_s \) 建模。同样，这两个选择都以存在至少一个处于所需情况的队列为条件，即在适当的场所中存在至少一个代币，这解释了连接 \(t_a\) 到 \(p_a\) 和 \(t_s\) 到 \(p_s\)（以及 \(t_s\) 到 \(p_a\)）的测试弧的存在。这两个选择的后果是服务器必须执行另一次行走（返回场所 \(p_w\) 以执行 \(T_w\)），然后重复下一待访问队列的选择（回到决策场所 \(p_r\)）。

与队列单独描述的模型相比，状态空间大小的缩减在表 3.2 中显示。对于较大的 \(N\) 值，状态数量的差异变得显著，这是由于与 \(N\) 的线性增长，可以通过消除单个队列状态可能的对称组合的组合增长来预期。还值得注意的是，生成的模型在队列数量和服务器数量方面都是参数化的。参数化是利用系统对称性的结果，但这并非来自缩减规则的自动应用，而是需要建模者的干预。

可以通过将规则 \(RR_7\) 应用于由两个即时迁移 \(t_q\) 和 \(t\) 组成的子网来进一步缩减图 3.9 的抽象 GSPN 模型，这两个迁移总是连续触发。场所 \(p_r\) 和 \(p_q\) 扮演输入接口场所 \(q_i\) 的角色，\(p_b\) 是唯一的内部场所，\(t_q\) 和 \(t\) 是内部迁移，最后 \(p_s\) 扮演输出接口场所 \(p_{ij}\) 的角色。转换时考虑的初始标记 \(M_{0A}\) 是 \(p_r + p_{q_i}\)；唯一的最终标记是 \(p_s\)。图 3.10 以重新排列的布局显示了缩减后的 GSPN 模型。

我们现在有能力处理由三个即时迁移（\(t_a, t_q, t_s\)）组成的非自由选择冲突，这些迁移从 \(p_r\) 中移除由定时迁移 \(T_w\) 的触发存入的代币。

应用缩减规则 \(RR_6\) 消除了三个即时迁移，并产生图 3.11 所示的 SPN 模型，其中一个定时迁移和三个即时迁移已被十二个定时迁移（三组四个副本）取代，并且消失场所 \(p_r\) 已被移除（请注意，移除 \(p_r\) 需要不同的初始标记定义，将代表服务器的 \(S\) 个代币放置在场所 \(p_w\) 中）。

此 SPN 的状态与 *tangible* 状态同构





![](img/ee6f45e0bb55740277c3dd78c38f2d88_96_0.png)

图 3.10. 通过应用规则 RR6 从图 3.9 的模型得到的 GSPN 模型

图 3.10 的 GSPN 模型，其状态总数已被削减，代价是使得到的 SPN 中充满了定时变迁和弧。

我们现在可以继续通过对每个副本组应用规则 RR6 来进行约简，因为同一组副本中的所有变迁具有相同的速率，并且以相同的方式修改 SPN 标记，因为它们实际上对应于同一变迁的触发。

考虑第一组副本中变迁的速率。记 W(Tz) 为变迁 Tz 的速率，则有

```
W(Tw1) = M(pw) \frac{M(pa)}{M(pa)} = M(pw) \frac{w}{N}
W(Tw2) = M(pw) \frac{M(pa)}{M(pa) + M(pz)} = M(pw) \frac{w}{N}
W(Tw3) = M(pw) \frac{M(pa)}{M(pa) + M(pz)} = M(pw) \frac{w}{N}
W(Tw4) = M(pw) \frac{M(pa)}{M(pa) + M(pz) + M(ps)} = M(pw) \frac{M(pa)}{N}
```

其中 M(pw) 是 Tw 的触发速率，第一个表达式提供算法分配的速率，而第二个表达式则是利用 P-不变式重写速率的方式。例如，第一个等式成立是因为仅当 tz 和 ts 均未使能时 Tw1 才处于使能状态，因此 pa 必须包含 N 个标记，从而 M(pa) + M(pz) = 1。对另外两组副本也有类似考虑。

因此我们可以应用规则 $RR_6$，并用一个具有相同速率的变迁替换这四个变迁。经过此替换得到的 SPN 如图 3.12 所示。

通过观察图 3.12 中的两个定时变迁 $T_{wg}$ 和 $T_{ws}$ 的前置条件等于后置条件，因此它们的触发不会修改 SPN 标记，可以进一步简化该 SPN。因此可以通过应用规则 $RR_2$ 将它们从模型中移除。我们于是得到了图 3.13(a) 所示的网。

在这个非常紧凑的模型中，网被两个 P-半流 $p_w+p_s+p_e$ 和 $p_a+p_w$ 覆盖是显而易见的。P-不变式帮助我们进一步简化模型，得到图 3.13(b) 所示的最终 SPN。为了完成这一最后一步，我们利用 $p_s$ 和 $p_w$ 中标记之和始终等于 $S$ 这一事实，因此可以将对 $p_w$ 中至少有一个标记的测试（从 $p_w$ 到 $T_{wg}$ 的输入弧）转换为对 $p_w$ 中少于 $S$ 个标记的测试（从 $p_s$ 到 $T_{wg}$ 且权重为 $S$ 的抑制弧）。变迁 $T_{wg}$ 的速率相应地从 $[M(p_w)]\cdot\omega(M(p_s))/N$ 更改为 $[S - M(p_w)]\omega(M(p_s))/N$。

此时，$T_{wg}$ 的使能性及其触发速率均与 $p_w$ 的标记无关，因此可以通过应用规则 $RR_1$ 移除 $p_w$。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_98_0.png)

图 3.12. 根据规则 $RR_6$ 约简定时变迁后的 SPN 模型

![](img/ee6f45e0bb55740277c3dd78c38f2d88_98_1.png)

图 3.13. SPN 模型的两项进一步简化

图 3.13(b) 中最终模型的惊人简单性值得几点说明。首先，请注意 SPN 模型对 $N$ 和 $S$ 均为参数化，但初始标记仅包含位置 $p_a$ 中的 $N$ 个标记：对 $S$ 的依赖性嵌入到弧权重和变迁速率中。其次，请注意服务器已从模型中消失；服务器利用策略并不明显，服务器可以连续执行多次行走这一点也不明显。第三，请注意我们最终得到了三个按圆形排列的变迁和三个位置；其中两个变迁具有无限服务器速率，而第三个变迁的速率是一个与标记相关的函数，用于考虑系统中的服务器数量和变迁输出位置中的标记数量。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_99_0.png)

最后，需要几句话来评论表 3.2 中的数值结果，该表报告了迄今所介绍的各种 GSPN 模型在两台服务器（S = 2）情况下，随队列数量增加而变化的可触及和消逝状态空间的基数。虽然图 3.9 的模型已经实现了与 N 的线性增长，并且其可触及状态空间基数已等于 3N，但即时变迁的约简允许消除消逝标记，因此最终模型的整个状态空间基数等于 3N。这比我们最初使用的简单 GSPN 模型的状态数要少得多！

### 3.4. SWN 约简

在彩色 Petri 网（CPN）中，标记具有一个称为“颜色”的标识。文献中定义了多种不同类型的 CPN。这里我们考虑随机良构网（SWN）⁸。在以下内容中，我们对 SWN 进行简要介绍，特别关注在本上下文中更相关的形式主义方面；风格非常非正式，主要基于示例，例如图 3.14 给出的一组三个开关的 SWN 模型，以及图 3.15 给出的随机轮询模型。读者可以参考文献¹²⁸ 以获取形式主义的完整定义，并研究 SWN 与其他彩色网之间的关系。

SWN 模型中的每个位置都有一个关联的集合，称为颜色域。给定位置 p，其颜色域 C(p) 标识位置 p 中标记的允许颜色。在图 3.14 所示的三个开关的 SWN 模型中，位置 P1 和 P2 具有相同的关联颜色域 Q = {q1, q2, q3}，即所有开关标识的集合。在图 3.15 所示的随机轮询系统的 SWN 模型中，颜色域为：排队索引集合 Q = {q1, ..., qN} 和服务器索引集合 R = {r1, ..., rs}。

颜色域可以是“结构化”的，即颜色域可以是有限个分量或集合（称为“颜色集”）的笛卡尔积。在图 3.15 的模型中，位置 p_s 的颜色域等于 Q x R：p_s 中颜色为 (q, r) 的标记建模为由服务器 r 服务的队列 q 中的客户。

变迁也具有关联的颜色域；在图 3.14 的开关示例中，所有变迁的颜色域均为 Q。对颜色 q ∈ Q 触发变迁 T1，表示开关 q 的状态从打开变为关闭。我们说“T1 对颜色实例 q 已触发”，以及“变迁实例的颜色为 q”。

在非彩色网中，变迁的输入弧和输出弧定义了变迁的使能条件以及变迁触发对状态所做的修改。在 SWN 中，使能和触发的规范通过函数（关联于输入和输出弧）进行扩展。变迁实例的颜色可以与从输入位置移除并添加到输出位置的标记的颜色以复杂的方式相关联，但在本章中我们只需要使用“简单”函数。从变迁 t 的颜色域到位置 p 的颜色域，或反之，的函数如果是恒等函数或是对颜色域某些分量的投影，则称为简单函数。在图 3.14 的 SWN 中，当 P2 中存在相同颜色的标记时，变迁 T1 对颜色 q 处于使能状态，T1 的触发从 P2 移除一个颜色为 q 的标记，并将一个颜色为 q 的标记放入位置 P1。恒等函数在开关示例中表示为 < >，用于 T1 的输入弧和输出弧。

图 3.15 的模型中可以找到更复杂的输入和输出函数组合。例如，考虑颜色为 Q x Q x R 的变迁 t_r，它建模下一个队列的选择。对颜色实例 (q, p, r) 触发 t_r，建模服务器 r 离开队列 q 以访问队列 p。输入弧上的函数为 < x, z >，而输出弧上的函数为 < x, y, z >。要对 (q, p, r) 触发 t_r，变量 x、y、z 实例化为 x = q、y = p、z = r，因此从位置 p_r 删除一个颜色为 (q, r) 的标记，并向位置 p_w 添加一个颜色为 (p, q, r) 的标记。请注意，变量 y 可以取 Q 中的任何值，因此 t_r 表示在 GSPN 术语中称为自由选择冲突的内容。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_101_0.png)

作为函数使用的另一个示例，请考虑图 3.15 中的过渡 \( t_s \)，它模拟了位置 \( p_p \) 和 \( p_q \) 中令牌之间的同步。对于过渡 \( t_s \) 以颜色 \( (q,r) \) 触发，变量 \( x \) 应绑定到 \( q \)，变量 \( z \) 绑定到 \( r \)。由于变量 \( x \) 出现在 \( t_s \) 的两个输入弧上，因此 \( p_p \) 中应有一个颜色为 \( (q,r) \) 的令牌，\( p_q \) 中应有一个颜色为 \( q \) 的令牌。请注意，当位置 \( p_p \) 中有一个颜色为 \( q \) 的令牌，且位置 \( p_q \) 中有两个颜色为（例如）\( (q,r_1) \) 和 \( (q,r_2) \) 的令牌时，过渡 \( t_s \) 可以针对两个颜色实例 \( (q,r_1) \) 和 \( (q,r_2) \) 触发，处于冲突状态。

在SWN中，过渡可以具有关联的谓词，以丰富由弧函数给出的使能定义。例如，为了模拟一个系统，其中离开队列的服务器会确定性地返回到同一队列，我们可以向图 3.15 中的过渡 \( t_s \) 添加谓词 \( x = y \)。

SWN模型的初始标记当然用彩色令牌表示，更一般地说，作为颜色集的函数。图 3.15 中网的初始标记将队列的颜色集 \( Q \) 分配给位置 \( p_q \)，表示每个队列到达一名客户，并将标记 \( M = (R, 1) \) 分配给位置 \( p_r \)，表示颜色集 \( R \) 的服务器，最初都坐在队列 1 中。

#### 3.4.1. 符号可达图

图 3.15 的随机轮询模型展示了SWN范式如何允许对复杂系统进行非常紧凑和参数化的表示。SWN相对于其他CPN形式主义的特殊之处在于，在定义颜色域和与网弧关联的函数时使用了高度结构化的语法。这种结构化语法允许自动利用大部分对称性，通过*符号标记*概念实现。

非正式地说，符号标记是系统一个或多个状态的抽象表示：实际上，符号标记是可聚合马尔可夫链中宏观状态的类比。根据其定义[12]，符号标记表示SWN模型状态空间上的一个等价类。等价性是指产生相同行为的可能颜色置换。SWN的有趣之处在于，与构建整个可达图（RG），然后将状态聚合为宏观状态（这是可聚合性的标准程序）不同，可以直接构建聚合可达图，即所谓的*符号可达图*（SRG），这样图中的每个符号状态都是一个宏观状态，表示一组具有共同行为的“普通”状态（我们将通过展开从SWN模型获得的等效GSPN模型的状态称为普通状态，即通过适当复制SWN结构，复制次数由颜色类的基数决定）。以这种方式进行的聚合使得马尔可夫链的强可聚合性条件得到满足[16]。此外，宏观状态中的所有状态都具有相同的概率[12];因此，可以在普通RG上计算的所有性能指标也可以在SRG上计算。

#### 3.4.2. SWN系统中归约的目标

为了解释SWN模型归约相关的问题，我们可以再次回到三开关示例，比较图 3.1 中的两个模型[网(a)和网(b)]以及图 3.14 中的模型[网(c)]。网(a)显示了系统的GSPN模型，其中保留了每个副本的身份，网(b)显示了不保留副本身份的GSPN模型，而网(c)是系统的SWN模型。SWN模型的所有位置和过渡都属于颜色类 Q = {q1, q2, q3}。

SWN模型的状态空间大小必须针对普通标记和符号标记两种情况进行计算，得到

$|RS_c| = 2^N = 8$
$|SRS_c| = N + 1 = 4$

其中 $RS$ 表示普通可达集，$SRS$ 表示符号可达集。我们可以观察到，如果考虑普通标记，网(a)和网(c)是完全等价的，即在(a)中计算和定义的任何内容都可以在(c)中计算和定义，反之亦然：实际上(a)是(c)的展开，(c)是(a)在开关集上的折叠。相反，如果考虑符号标记，网(c)的可达集变得与网(b)的可达集完全等价。

由于SRG构建成本高昂，且其复杂度取决于与位置和过渡关联的颜色，当某个颜色组件并非严格需要时，建议将其从网规范中消除。决定某个颜色组件为“冗余”并将其从（部分）网中消除的操作称为_去色化_，它将在归约过程中广泛使用。

#### 3.4.3. SWN归约规则

本章使用的SWN归约技术如下：
- i) SWN _结构去色化_，文献$^{7,10}$中仅针对非时序情况定义，并在此基础上扩展了两条新规则，允许部分去色化颜色组件并保留时序行为；以及
- ii) 消除即时过渡（因此也消除消逝状态），如为GSPN定义的那样，并在此基础上扩展到SWNs。

结构去色化是一种纯粹的结构方法，仅考虑网本身以及颜色和函数的定义；它包括识别和移除不影响模型行为的颜色规范部分。

##### $CR_R$: 冗余颜色组件的消除

该规则在过度规范的情况下简化模型的颜色结构。为了识别可以简化的颜色域，我们需要引入_颜色组件$^{7,10}$_的概念，该概念基于通过任何类型的弧连接的节点（位置或过渡）的颜色域中颜色类之间的依赖关系 $\mathcal{R}$ 的定义。通过查看弧上的（结构化）函数，可以轻松检查该关系。例如，考虑图 3.15 的SWN模型中的过渡 \(t_r\) 和位置 \(p_r\)，以及由变量元组 \(x, y\) 和 \(z\) 标识的 \(t_r\) 的通用实例（其中，前两个变量当然属于颜色 \(Q\)，第三个属于颜色 \(R\)）。如果 \(C(t) \downarrow_i\) 表示 \(C(t)\) 中的第 \(i\) 个颜色类，则我们有 \(C(t_r) \downarrow_1 \mathcal{R} C(p_r) \downarrow_1\)、\(C(t_r) \downarrow_3 \mathcal{R} C(p_r) \downarrow_1\)，这意味着 \(t_r\) 的颜色域的第一个组件映射到 \(p_r\) 的颜色域的第一个组件，且 \(t_r\) 的颜色域的第三个组件映射到 \(p_r\) 的第二个组件。

请注意，关系 \(\mathcal{R}\) 是对称和自反的，其传递闭合允许将SWN模型的颜色域组件划分为称为颜色组件的等价类。

根据其定义\(^{7,10}\)，当颜色组件从不被用于决定同步时，它被视为冗余。

作为用于决定同步的颜色组件示例，请考虑由位置 \(p_p\) 和 \(p_q\) 以及过渡 \(t_s\) 标识的子网。\(C(p_p) \downarrow_1 \mathcal{R} C(t_s) \downarrow_1\)、\(C(p_q) \downarrow_1 \mathcal{R} C(t_s) \downarrow_1\)，因此 \(C(p_p) \downarrow_1\)、\(C(t_s) \downarrow_1\) 和 \(C(p_q) \downarrow_1\) 属于同一个颜色组件，此外，该颜色组件用于决定 \(p_p\) 中的令牌（轮询站点的服务器）是否可以通过 \(t_s\) 实例的触发与 \(p_q\) 中的令牌（等待服务器的客户）“同步”（两个令牌只有在 \(p_p\) 中令牌的唯一组件与 \(p_q\) 中令牌的第一个组件相同时才能同步）。类似的考虑适用于过渡 \(t_w\)，其中 \(p_b\) 现在是一个抑制位置。

可以移除冗余颜色，产生具有简化颜色结构的等效SWN，通常会产生更小的SRG。

在 Chiola 等人的工作\(^{7,10}\)中，冗余颜色组件的定义未考虑时序方面：对于扩展到随机网，在结构去色化中，首先需要检查定性条件（非时序方面），然后证明符号状态的输出速率等于去色化后相应状态的输出速率，即证明CTMC速率由去色化保留。

影响状态输出速率的几个因素：使能过渡的集合、其使能度、与过渡关联的速率及其关联语义（单一、多重或无限-



server). 由于非时序情况^7,10中定义的规则保留了使能变迁的集合，因此只需检查：
- i) 每个去色变迁的速率 - 变迁速率不应依赖于特定颜色；
- ii) 每个去色变迁的语义 - 不应在特定颜色上定义语义。

例如，在图 3.14 的 SWN 中，如果我们要去色位 P1 和变迁 T2，那么 T2 的速率应独立于 T2 可以触发的特定颜色实例。这意味着，当位 P1 中恰好有一个标记时 T2 的速率等于 μ，当 P1 中有两个或更多标记时等于 ν 是允许的，而当 T2 为颜色 q1 触发时速率为 μ、对所有其他颜色为 ν 则不允许。此外，由于我们不允许变迁语义依赖于特定颜色值，我们可以允许一般的无限服务器策略，其变迁速率取决于 P1 中标记的总数，而显然不可能允许针对不同颜色的无限服务器语义，但在另一种颜色内部是单服务器（从建模角度来看，这意味着每个颜色都有专用服务器）。

可以定义两条新规则，允许消除颜色分量的部分而非整个分量。

##### $CRR_2$: 如果未立即使用则消除颜色

规则 CRR2 适用于变迁 t“创建”新颜色但该颜色未在同步中立即使用的情况。因此，新颜色的创建可以推迟。

该规约在图 3.16 中得到说明：要消除的颜色对应于变量 x。该变量由 t1“创建”，因为它仅出现在从 t1 到 p 的弧关联函数中一次，且未出现在 t1 的谓词中。我们假设 x 仅在 p 的输入和输出函数中出现一次，且该颜色未被变迁 t2 在同步中使用：确实，t2 仅有一个来自 p 的输入弧，其关联函数简单且仅包含 x 的一次出现。该同一变量至少出现在 t2 的一个输出弧函数中。此外，t1 的速率/权重不依赖于分配给 x 的特定值。我们进一步假设，不失一般性，x 对应于

![](img/ee6f45e0bb55740277c3dd78c38f2d88_106_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_106_1.png)

图 3.16. 颜色规约规则 $CRR_2$ 的效果

p 的颜色域中的第一个分量。

该规约从 $t_1$ 和 $p$ 的颜色域中移除了颜色；因此，变量 $x$ 从 $p$ 的输入和输出弧函数中消失。该规约的效果是将 $t_1$ 的所有具有相同变量 $x$ 值的颜色实例“合并”，并将 $p$ 的所有具有相同第一个分量的颜色实例“合并”。

通过观察该规约对展开的影响，可以意识到被合并的 $t_1$ 实例在原始网中处于自由选择冲突状态。如果 $C_1$ 是 $x$ 的类型，则通过应用该规则，$t_1$ 的并发使能实例数量（在任何标记中）减少了 $|C_1|$ 倍。因此，为了补偿并发性的损失，有必要将（每个实例的）$t_1$ 的权重/速率乘以 $|C_1|$。

相反，通过合并 $p$ 的实例，我们可能会增加 $t_2$ 的（可能）使能实例数量（$x$ 不再受 $p$ 标记的约束）。这仅在 $t_2$ 是定时变迁时才是问题。在这种情况下，我们要求 $t_2$ 具有无限服务器语义，并将其速率除以 $x$ 的颜色类 $C_1$ 的基数。除以 $|C_1|$ 的原因是，规约后，$t_2$ 在 $C_1$ 的对象中对 $x$ 的值进行（自由）选择，并且我们假设在 C1 上有均匀概率分布。

##### $CRR_3$: 消除被变迁“吞噬”的颜色

规则 CRR3 适用于颜色被变迁“销毁”（或吞噬），但本可在将标记放入变迁输入位的触发之前就已消除的情况。该规约提前了一步进行颜色消除。

该规约在图 3.17 中得到说明：要消除的颜色对应于变量 x。我们再次假设（不失一般性）x 对应于 p 的颜色域中的第一个分量（p 的输入和输出弧函数是简单函数，且 x 在所有函数中仅出现一次）。变量 x 被 t2“吞噬”（它未出现在任何输出弧函数中），但是，由于它未被 t2（p 的唯一输出变迁）在同步中使用，并且前提是与 t2 关联的速率/权重函数不依赖于分配给变量 x 的特定颜色，则可以将其从 t2 的颜色域中移除；因此，p 的相应颜色分量也应移除。规约后，x 可能被 p 的某个输入变迁“吞噬”（所有在任何输出弧函数中都没有变量 x 的变迁）。在图 3.17 中，我们考虑 x 未从 p 的输入变迁（t11, ..., t1k）的颜色域中消失的情况。请注意，变迁 t11, ..., t1k 不一定具有与图示相同数量的输入、输出和抑制位。

该规约的效果是合并所有具有相同第一个分量的 p 实例，以及所有具有相同 x 值的 t2 实例。如果 t2 具有无限服务器语义的定时变迁，则通过在规约后保留无限服务器语义可以保留定时行为。如果 t2 具有单服务器语义的定时变迁，则仅当其颜色域中任何颜色都是颜色安全的时规约才可能（位 p 对颜色 q 是颜色安全的，如果在任何可达状态中 p 中最多有一个颜色 q 的标记）：在这种情况下，t2 的语义在规约网中更改为无限服务器。如果 t2 是立即变迁，则不会出现问题，因为合并后的 t2 实例在原始网中是非冲突的（不同实例之间不存在冲突，也不对其他变迁存在冲突）。变迁 t11, ..., t1k 不受规约影响（其颜色域和使能条件保持不变）。

x 出现在 f1 中，或出现在 fxi 中，或出现在 f1 中

![](img/ee6f45e0bb55740277c3dd78c38f2d88_108_0.png)

x 出现在 f1n 中，或出现在 fxi 中，或出现在 f1n 中

![](img/ee6f45e0bb55740277c3dd78c38f2d88_108_1.png)

图 3.17. 颜色规约规则 CRR3 的效果

##### $CRR_4$: 处理立即变迁的非自由选择冲突

该规约规则是规则 RR9 对有色情况的扩展。当要规约的子网结构与规则 RR9 考虑的相同，而所有位和变迁都具有相同的颜色域且所有弧函数都是恒等函数时，可以应用该规则。确实，在这种情况下，有色子网只是若干个相同（未连接）无色网的叠加，规约规则同时对所有副本起作用。替换原始网中定时变迁和冲突立即变迁的新定时变迁集的颜色域等于源变迁的颜色域，所有弧函数仍然是恒等函数。

例如，让我们考虑一个与图 3.4(a) 中 GSPN 模型具有相同网结构的 SWN 模型，所有变迁和位的颜色域为 C1 x C2，但 p8 和 p9 除外（它们可能具有不同的颜色域），并且函数 < x, y > 关联到网中所有弧，除了 T 的输入弧可能关联到任何类型的函数，可能包含变量 x 和 y 的出现。这意味着包含 T1, t1, t2, p1, p2, p3 和 p4 的网有 |C1| |C2| 个相同（且未连接）的副本。规约后得到的 SWN 模型具有与图 3.4(b) 中 GSPN 模型相同的网结构，除 p8 和 p9 外所有位的颜色域为 C1 x C2（p8 和 p9 保持其先前的颜色域），所有变迁的颜色域也为 C1 x C2，并且函数 < x, y > 关联到网中所有弧（除了从 p8 和 p9 出去的弧保持不变）。

关于时序方面的规范，已在无色情况中做出的相同考虑适用。

请注意，在上述示例中，位 p 的输入和输出弧上的恒等函数实际上是使用相同的变量元组表达的。当位的所有输入/输出弧函数都是恒等函数但使用不同变量时（例如，如果示例中 T 的所有输入/输出弧函数都是 < a, b > 而不是 < x, y >），在变量重命名后仍可应用规约规则。确实，只要对同一变迁的输入、抑制和输出弧函数以及关联谓词中相同变量的所有出现进行一致重命名，SWN 模型的行为就不受变量重命名的影响。





同类型的扩展可以应用于约简规则 $RR_8$。

### 3.5. 轮询系统SWN模型的约简

图 3.15 所示的随机轮询系统 SWN 模型考虑了具有标识的服务器和队列，而第 3.3 节介绍的 GSPN 模型仅保留队列的标识。图 3.18(a) 展示了一个不带服务器标识的 SWN 模型，其中已舍弃颜色 $R$。读者可能希望验证，图 3.18(a) 的模型可以通过对服务器的颜色分量应用规则 $CRR_1$ 从图 3.15 的模型中得到。

变迁 $t_+$ 和 $T_w$ 以及场所 $p_u$ 具有颜色域 $Q \times Q$，这意味着每个标记都是一对（源，目的地），而模型中所有其他场所和变迁的颜色域均为 $Q$，分别表示服务器访问的队列或客户的队列。

该模型可视为队列子模型与服务器移动子模型的组合。我们先描述队列模型。

颜色为 $q$ 的变迁 $T_a$ 建模队列 $q$（$q \in Q$）处的客户到达过程；其被赋予速率 $\lambda$ 和“每种颜色单服务器”语义，这意味着每个变迁实例具有单服务器语义。等待服务器的客户在场所 $p_q$ 中排队，而场所 $p_q$ 中颜色为 $q$ 的标记表示在轮询队列 $q$ 时的服务器。如果颜色为 $q$ 的服务器在轮询队列时发现有颜色为 $q$ 的等待客户，则变迁 $t_a$ 对颜色 $q$ 触发，以便提供服务；如果颜色为 $q$ 的服务器未发现与其颜色相同的等待客户，则 $t_w$ 对颜色 $q$ 触发，服务器移动到下一个队列。场所 $p_s$ 中一个颜色为 $q$ 的标记表示正在接受服务的队列 $q$ 的客户，以及在队列 $q$ 提供服务时的服务器。$T_s$ 是定时的，延迟等于客户服务时间。该延迟与颜色无关。服务器在队列 $q$ 的访问结束时移动到场所 $p_r$（如果发现了等待客户，则在由 $T_s$ 对颜色 $q$ 的触发表示的服务完成之后；如果未发现等待客户，则在由 $t_w$ 对颜色 $q$ 的触发之后）。

现在考虑描述下一个待访问队列的选择及向该队列移动的子网。离开队列 $q$ 的服务器由场所 $p_r$ 中颜色为 $q$ 的标记建模；下一个队列的选择由即时变迁 $t_s$ 建模。如果场所 $p_r$ 中有一个颜色为 $q$ 的标记，则变迁 $t_s$ 对 $N$ 个实例启用，颜色为 $(q,q_i)$，其中 $i=1,\dots,N$。变迁 $t_s$ 对颜色 $(q,p)$ 的触发对应于选择索引为 $p$ 的队列作为下一个待访问队列。由于下一个待访问队列必须根据涵盖所有队列的均匀分布进行选择，因此即时变迁的 $N$ 个实例具有相同的权重。在选择下一个队列后，服务器步行至所选队列。定时变迁 $T_s$ 的颜色为 $(q,p)$ 的实例建模了从队列 $q$ 到达队列 $p$ 的步行时间；由于可能有多个服务器在同一对队列之间步行，因此所有实例都被赋予无限服务器语义，速率为 $\omega$。

图 3.18 中 SWN 模型的定时和即时变迁的特性总结于表 3.4。

| 变迁 | 权重 | 优先级/语义 |
|---|---|---|
| $t_s$ | 1 | 1 |
| $t_w$ | 1 | 1 |
| $t_r$ | 1 | 1 |
| $T_s$ | $\lambda$ | 每种颜色单服务器 |
| $T_s$ | $\varphi$ | 每种颜色单服务器 |
| $T_w$ | $\omega$ | 每种颜色无限服务器 |

表 3.4. 多服务器随机轮询系统第一个 SWN 模型中变迁的特性

#### 3.5.1. 第一个 SWN 模型的 SRG

表 3.5 的第二列显示了带有两个服务器且队列数量可变的图 3.18(a) 模型所获得的符号标记数量。括号中显示了相应的普通标记数量。后者数量由符号可达图算法作为附加信息计算：该计算仅基于颜色类的基数和每个符号标记的结构，不需要构建普通 RG（这解释了为什么可以处理数量级为 $10^9$ 的数字）。请注意，有形和消逝的普通状态空间与图 3.6 中 GSPN 模型生成的相同。

符号状态和普通状态数量之间的巨大差异源于系统的高度对称性：对称性在 SRG 构建过程中会被自动发现并加以利用。

对符号状态的分析表明，当无需严格保留队列索引时，SRG 构建能够“遗忘”队列索引：确实，每个符号标记代表一组普通状态，其特征是具有相同数量的等待客户的队列和相同数量的正在服务客户的队列。

#### 3.5.2. SWN 模型的约简

我们现在展示如何通过应用 SWN 约简规则，逐步约简图 3.18(a) 中的 SWN 模型，直到移除所有颜色，并得到一个等价的 GSPN 模型。

请注意，表示步行源的颜色分量部分（路径 \(T_r \rightarrow p_r \rightarrow t_r \rightarrow p_w \rightarrow T_w\) 上的变量 x）被变迁 \(T_w\)“吞噬”，并且该颜色在路径中未用于同步。因此，我们可以对子网 \(t_r, p_r, p_w\) 和 \(T_w\)，以及子网 \(t_w, T_r, p_r\) 和 \(t_r\) 应用规则 \(CRR_3\)。确实，在第一次约简后，变迁 \(t_r\) “吞噬”了对应于变量 x 的颜色，而在第二次约简后，该颜色被 \(t_w\) 吞噬，约简规则无法进一步应用，因为 x 被变迁 \(t_w\) 用于同步。请注意，\(p_r\) 的去颜色化也会导致其初始标记中的标记去颜色化。

约简后，图 3.18(a) 中的服务器移动子模型按图 3.18(b) 所示进行转换：请注意，场所 \(p_r\) 现在是中性的，因此已用 \(S\) 个中性标记进行初始化（在图中 \(S = 2\)）。新模型的符号标记数量和等价普通标记数量列于表 3.5 的第三列。

我们现在可以对子网 \(t_r - p_w - T_w\) 应用约简规则 \(CRR_2\)，针对变量 y 所代表的颜色：该颜色在变迁 $t_r$ 和 $t_w$ 之前未用于同步。此外，由于系统的对称性，该颜色从未用于为约简中涉及的变迁实例分配权重。请注意，根据规则 \(CRR_3\)，该变换要求 \(T_w\) 的速率除以队列数量（\(N\)）。

这种去颜色化使得（现在）中性的即时变迁

![](img/ee6f45e0bb55740277c3dd78c38f2d88_111_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_111_1.png)

图 3.18. 多服务器随机轮询系统的第一个 SWN 模型 (a) 及第一次约简的结果 (b)

| N | Fig. 3.18 (a) | Fig. 3.18 (b) | Fig. 3.19 | Fig. 3.20 |
|---|---|---|---|---|
| 2 | 31/31 ( 57/62) | 12/18 (21/34) | 6/13 (9/24) | 6 (9) |
| 3 | 91/69 (474/384) | 21/30 (90/141) | 9/20 (26/80) | 9 (26) |
| 4 | 161/107 (2712/1744) | 30/42 (312/476) | 12/27 (72/240) | 12 (72) |
| 5 | 231/145 (12480/6640) | 39/54 (960/1435) | 15/34 (192/672) | 15 (192) |
| 6 | 301/183 (49776/22560) | 48/66 (2736/4027) | 18/41 (496/1792) | 18 (496) |
| 7 | 371/221 (179424/70805) | 57/78 (7932/10745) | 21/48 (1248/4608) | 21 (1248) |
| 8 | 441/259 (599808/209436) | 66/90 (19200/27640) | 24/55 (3072/11520) | 24 (3072) |
| 9 | 511/297 (1.9 10^6/0.6 10^6) | 75/102 (46384/69111) | 27/62 (7424/28160) | 27 (7424) |
| 10 | 581/335 (5.7 10^6/1.6 10^6) | 84/114 (119040/168950) | -/30/69 (17664/67584) | 30 (17664) |
| 20 | - | 174/234 (479 10^6/660 10^6) | 60/139 (61 10^9/242 10^9) | 60 (61 10^6) |
| 30 | - | 264/354 (1.1 10^9/1.5 10^9) | -/90/209 (133 10^9/532 10^9) | 90 (133 10^9) |
| 100 | - | 894/1194 - (-) | 300/699 - (-) | 300 - (-) |

表 3.5. 带有两个服务器且队列容量等于一的随机轮询系统 SWN 模型的符号状态空间基数（有形/消逝）。括号中的数字指等价普通标记。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_115_0.png)

图 3.19. 应用规则 CRR2 后的约简 SWN 模型

$t_r$ 显然是冗余的，因此可以通过规则 $RR_3$ 将其移除，将子网 $p_r - t_r - p_w$ 约简为场所 $p_r$。

对图 3.18(b) 中的 SWN 应用约简规则所得到的 SWN 模型如图 3.19 所示。对于该模型，表 3.5 的第四列显示了符号标记和等价普通标记的数量。

请注意，此约简过程可以解释为即时迁移 $t$ 的 $N$ 个实例的自由选择冲突与定时迁移 $T_w$ 的实例之间的交换，其思路与 GSPN 规则 $RR_{10}$ 类似。

沿用与 GSPN 模型相同的过程，我们现在移除即时迁移以消除消逝标记。确实，我们可以将规则 $CRR_2$ 应用于由定时迁移 $T_w$、两个（冲突的）即时迁移 $t_r$ 和 $t_w$ 以及场所 $p_p$ 和 $p_r$ 组成的子网。请注意，由于 $t_r$ 和 $t_w$ 互斥，并且在 $T_w$ 触发后两者中必然有一个被使能，因此约简仅引入两个定时迁移。此外，场所 $p_p$ 与网的其余部分断开连接，可以移除。还请注意，在应用约简规则之前，需要将 $T_w$ 的变量 $y$ 重命名为 $x$。

此约简的结果是图 3.20(a) 中的 SWN 模型。该模型的符号状态数量列于表 3.5 的第五列。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_116_0.png)

图 3.20. 消除即时迁移后的 SWN 模型 (a)，以及移除非重要定时迁移后的模型 (b)

请注意，定时迁移 $T_{sw}$ 的任何实例都不修改标记，因此可以通过应用规则 $RH_2$ 将该迁移从模型中移除，该规则可以平凡地扩展到 SWN，得到如图 3.20(b) 所示的 SWN 模型。

作为最后一步，图 3.20(b) 中的 SWN 模型可以完全去色，因为颜色的标识在模型演化中不是必需的。通过对 SWN 去色得到的模型实际上是一个 GSPN，其状态数量等于图 3.20 中 SWN 的符号标记数量。我们得到的 GSPN 模型与 GSPN 模型约简过程结束时得到的模型相同，如图 3.13(a) 所示。

### 3.6. 结论

在本章中，我们介绍了适用于 GSPN 和 SWN 模型的共同约简规则框架，以及这些规则在对称多服务器随机轮询系统模型简化中的应用。

GSPN 模型的约简基于即时迁移的消除，以及在不改变模型行为的前提下对子网进行简化。SWN 模型的约简基于颜色结构的简化，以及即时迁移的消除。

本章中介绍和使用的一些约简技术是新颖的。SWN 中的结构性去色化方法之前仅针对无定时模型定义，其定时扩展在此首次提出；此外，针对 SWN 中颜色组件部分去色化的两条规则也是新的。SWN 中即时迁移消除规则是适用于 GSPN 的已知规则对彩色模型情况的新颖扩展。

非常有趣的是，无论是从同一多服务器随机轮询系统的 GSPN 模型还是 SWN 模型出发，我们都得到了同一个紧凑的 GSPN 模型。这可能会给人一种两种形式主义在约简能力上等价的印象。然而，在 SWN 的情况下，约简过程完全基于形式化的约简规则，而在 GSPN 的情况下，建模者的创造性是必要的，因为并非所有约简步骤都可以自动化。

这一差异表明，使用像 SWN 这样更强大的形式主义会促使建模者在表示中嵌入对系统高级行为的知识，特别是其对称性的描述，这些知识随后可以被自动利用以生成状态空间更小的模型。

这是支持 SWN 模型的一个非常重要的观点，并为将约简作为模型求解过程中的自动化初步步骤集成带来了希望。然而，仍需解决的问题是关于约简规则应用顺序的决定。确实，没有任何保证表明规则可以以任意顺序应用，并且在所有情况下最终结果都相同。在 Petri 网模型的约简对用户透明之前，在这方面仍需要更多研究。

### 参考文献

- 1. M. AJMONE MARSAN, G. BALBO, G. CONTE, “用于多处理器系统性能评估的一类广义随机 Petri 网”, ACM Transactions on Computer Systems, 2, 2 (1984 年 5 月).
- 2. M. AJMONE MARSAN, G. BALBO, G. CHIOLA, G. CONTE, “广义随机 Petri 网再探：随机开关与优先级”, 第二届 Petri 网与性能模型国际研讨会论文集 (PNPM87), (美国威斯康星州麦迪逊, 1987 年 8 月).
- 3. M. AJMONE MARSAN, “随机 Petri 网：初级介绍”, 载于: G. ROZENBERG (编), Petri 网进展 1989, 计算机科学讲义 424, (Springer Verlag, 1990).
- 4. M. AJMONE MARSAN, G. BALBO, G. CHIOLA, G. CONTE, S. DONATELLI, G. FRANCESCHINIS, “广义随机 Petri 网导论”, Microelectronics and Reliability, 31, 4 (1991).
- 5. M. AJMONE MARSAN, S. DONATELLI, F. NERI, U. “抽象 GSPN 的构建：一种 E 建模”, 第四届 Petri 网与性能模型国际会议论文集 (PNPM91), (澳大利亚墨尔本, 1991 年 12 月).
- 6. M. AJMONE MARSAN, G. BALBO, G. CONTE, S. DONATELLI, G. FRANCESCHINIS, 使用广义随机 Petri 网进行建模, (John Wiley & Sons, 1995).
- 7. G. CHIOLA, G. FRANCESCHINIS, “彩色 GSPN 模型与自动对称性检测”, 第三届 Petri 网与性能模型国际研讨会论文集 (PNPM89), (日本京都, 1989 年 12 月).
- 8. G. CHIOLA, C. DUTHEILLET, G. FRANCESCHINIS, S. HADDAD, “关于良形成色 Petri 网及其符号可达图”, 第十一届 Petri 网应用与理论国际会议论文集, (法国巴黎, 1990 年 6 月). [收录于《高级 Petri 网：理论与应用》，K. JENSEN 和 G. ROZENBERG (编), (Springer Verlag, 1991)]
- 9. G. CHIOLA, S. DONATELLI, G. FRANCESCHINIS, “GSPN 与 SPN：即时迁移的实际作用是什么?”, 第四届 Petri 网与性能模型国际会议论文集 (PNPM91), (澳大利亚墨尔本, 1991 年 12 月).
- 10. G. CHIOLA, G. FRANCESCHINIS, “良形成色 Petri 网中的结构性颜色简化”, 第四届 Petri 网与性能模型国际会议论文集 (PNPM91), (澳大利亚墨尔本, 1991 年 12 月).
- 11. G. CHIOLA, M. AJMONE MARSAN, G. BALBO, G. CONTE, “广义随机 Petri 网：网级定义及其影响”, IEEE Transactions on Software Engineering, 19, 2 (1993 年 2 月).
- 12. G. CHIOLA, C. DUTHEILLET, G. FRANCESCHINIS, S. HADDAD, “随机良形成色 Petri 网与对称建模应用”, IEEE Transactions on Computers, 42, 11 (1993 年 11 月).
- 13. G. CHIOLA, G. FRANCESCHINIS, R. GAETA, M. RIBAUDO, “GreatSPN 1.7：用于定时和随机 Petri 网的图形编辑器与分析器”, 性能评估：性能建模工具专刊, 24, 1-2 (1995 年 11 月).
- 14. J-M. COLOM, M. SILVA, “基于线性的 P/T 网特征描述的改进”, 第十届 Petri 网应用与理论国际会议论文集, (德国波恩, 1989 年 6 月).
- 15. K. JENSEN, 彩色 Petri 网：基本概念、分析方法与实践应用, (Springer Verlag, 1995).
- 16. J. G. KEMENY, J. L. SNELL, 有限马尔可夫链, (Van Nostrand, 1960).
- 17. M. SILVA, 自动化与信息学中的 Petri 网, (Ed. AC, 西班牙马德里, 1985).
- 18. C. SIMONE, M. AJMONE MARSAN, “EB-等价规则在 GSPN 模型结构约简中的应用”, Journal of Parallel and Distributed Computing, 15, 3 (1992 年 7 月).





![](img/ee6f45e0bb55740277c3dd78c38f2d88_120_0.png)

泰勒与弗朗西斯
泰勒与弗朗西斯集团
http://taylorandfrancis.com

## 第 4 章
ATM 网络的流量建模
Carey L. Williamson

### 4.1. 引言

工作负载建模是任何仿真研究的重要组成部分。仿真模型的输出高度依赖于提供给模型的输入，如果没有现实的输入工作负载模型，仿真结果的价值将微乎其微。

许多仿真研究使用非常简单的网络流量模型。典型的建模假设包括：假设数据包到达是泊松过程，数据包流量在网络上的所有主机之间均匀分布，且所有流量流相互独立。

对真实网络上数据包流量的测量研究表明，这些假设在实践中并不成立¹,²,³。数据包到达始终具有突发性，并且倾向于在惊人长的时间间隔内相关。长程相关性和其他非泊松行为已在局域网（LAN）流量¹、广域网（WAN）流量²和压缩视频流量³中被识别。因此，任何使用简单化流量建模假设的仿真研究都不太可能做出准确的性能预测。准确的仿真研究需要更现实的流量模型⁴。

本章的目的是描述三个非平凡的网络流量模型，这些模型已被设计并实现用于网络仿真⁵,⁶,⁷。特别是，这些流量模型是作为 TeleSim 项目的一部分构建的，该项目的目标是为电信网络的设计和分析设计高性能并行仿真工具。这些流量模型目前用于一个高保真单元级 ATM（异步传输模式）网络仿真器，称为 ATM-TN（ATM 流量和网络模型），由 TeleSim 项目参与者开发⁸。

TeleSim 项目流量建模工作的目标是设计一小组准确且具有代表性的工作负载模型，作为整体 ATM-TN 仿真引擎的输入。选择合成工作负载模型是为了为现有网络应用的工作负载特性提供简洁的数学表示，从而消除了对冗长的数据包级跟踪作为仿真输入的需求（由于灵活性、存储和仿真执行时间的原因，这种跟踪是不希望的）。

为高速网络上的应用选择了三种特定的输入流量类型作为代表性示例：MPEG（动态图像专家组）压缩视频、汇总以太网 LAN 流量以及 Internet 万维网（WWW）流量。视频流量是高速网络上最耗带宽的应用之一，而可变比特率视频（即压缩视频）是在 ATM 网络背景下需要考虑的最重要的视频类别之一。MPEG 视频模型旨在建模这种压缩视频流量。以太网 LAN 流量模型旨在建模跨越连接园区 LAN 的 ATM 骨干网络产生的汇总数据包流量。Internet 万维网模型旨在捕获应用协议的工作负载特性，该协议是 NSFNET 骨干网上增长最快的带宽消费者。

三个工作负载模型各自具有特定的工作负载特性和参数。在可能的范围内，工作负载模型的构建和参数化基于我们自身局域网环境中的实证网络流量测量和工作负载表征。这些模型还借鉴了近期发表文献中的网络测量结果和创新流量建模技术¹,²,³,⁹,¹⁰。

接下来的三个部分将描述这三个模型各自的设计和构建。

### 4.2. MPEG 视频流量模型

#### 4.2.1. 目的

ATM-TN 中的 MPEG 视频流量模型旨在建模 ATM 网络中单个可变比特率（VBR）压缩视频流的单向传输，其中视频源根据 MPEG 标准进行压缩。MPEG 定义了一种用于将全动态视频压缩为数字数据以供存储的标准化方法。对于观看，这些数据作为 MPEG 流通过网络传输，并在其目的地解码。

#### 4.2.2. 背景

MPEG 标准主要用于存储视频应用（例如，娱乐视频），但也可以支持一些有限的实时（即“直播”）视频应用，例如桌面视频会议，具体取决于可用的压缩硬件。由于 MPEG 视频序列的编码通常比解码花费的时间长得多，因此视频序列通常只编码一次并以压缩形式存储。然后可以按需播放任意次数。MPEG 视频序列的解码可以实时完成。

MPEG 视频流由一系列称为 *帧* 的图像组成，这些图像以短周期间隔（例如，每秒 30 帧）依次显示。MPEG 标准定义了三种压缩帧类型：

- I（帧内）帧仅使用单帧中可用的图像数据进行编码。由于 I 帧表示完整图像，它们为 MPEG 序列中其他两种图像类型提供了绝对参考点，后两者使用帧间编码（即，它们表达从一帧到下一帧的相对差异）。
- I 帧使用离散余弦变换（DCT）进行压缩，类似于用于单图像压缩的 JPEG（联合图像专家组）标准。I 帧压缩所需时间最少，但压缩率也最低。
- P（预测）帧。除了 DCT 压缩数据外，P 帧还包含从前一帧（I 或 P）预测的运动补偿数据。P 帧的编码时间比 I 帧长，解码速度比 I 帧快，且压缩率高于 I 帧。
- B（双向插值）帧与 P 帧类似，但它们包含来自前一帧和下一帧（I 或 P）的运动补偿数据。B 帧编码所需时间最长，但提供最高级别的压缩。

因此，MPEG 序列由 I、P 和 B 帧的模式组成，称为图片组（GOP）。GOP 模式必须在编码时指定，并且必须以 I 帧开头。然后在整个视频序列期间反复使用相同的编码模式，每个新的 I 帧开始一个新的 GOP。典型 MPEG 序列的示例是 IBBPBBPBIBBPBBPBBPBBI...，其中 GOP 模式为 IBBPBBPBB。在 MPEG 视频序列的帧大小中观察到了显著相关性（即自相关和互相关）⁹。

#### 4.2.3. 建模方法论

MPEG 视频源使用由 Melamed 等人开发的变换-扩展-采样（TES）建模方法⁹,¹⁰ 进行建模。TES 提供了一种快速生成自相关时间序列的方法。在此特定情况下，TES 用于生成与 MPEG 流输出非常相似的自相关时间序列数据。

使用三个独立的 TES 进程，每种 MPEG 帧类型一个。帧大小的边缘分布（即频率直方图）和自相关函数（分别针对 I、P 和 B 帧）是 TES 建模过程的关键输入。这些输入已用于为每种帧类型推导单独的 TES 模型。这些模型中的每一个都保存在 MPEG 源模型使用的 TES 模型规范文件中。然后根据 GOP 模式交错三种帧类型。帧类型之间的依赖关系（如在 MPEG 序列中观察到的那样）通过在每个 GOP 开头复制 I 帧的 TES 背景变量来创建。帧大小之间由此产生的互相关性提高了模型的准确性³,⁹。因此，最终的 MPEG



该模型是一个复合TES模型。该模型基于MPEG序列的实证研究进行了参数化（即，使用`testool`^{9,10}提供的MPEG数据）。

#### 4.2.4. 模型参数

最终MPEG模型有四个参数：（1）MPEG流的GOP（图片组）结构；（2）平均比特率的缩放因子；（3）显示视频的帧率；以及（4）用于塑造视频源的平滑参数。

#### 4.2.5. 模型验证

ATM-TN中的MPEG模型通过将其生成的帧大小与testool软件随附的示例MPEG数据和模型进行比较进行了验证。我们的MPEG模型与提供的所有三个痕迹非常吻合。我们的MPEG模型的一个版本也被参数化为生成与电影_星球大战_³可用的JPEG数据紧密匹配的流量。我们的视频流量模型能够同时匹配MPEG和JPEG实证痕迹，这说明了TES建模方法的强大性和通用性。

#### 4.2.6. 示例

图4.1展示了MPEG模型生成的帧大小信息示例。该图显示了MPEG模型生成的100帧，其中GOP为IBBPBBPBBI。假设帧显示速率为每秒30帧，此视频序列对应平均比特率为9 Mbps。I帧、P帧和B帧的独特模式在图中易于识别，同类型连续帧大小之间的显著相关性也是如此。

#### 4.2.7. 总结

压缩视频流量很可能成为未来高速网络上占主导地位的流量类型之一。ATM-TN中的MPEG流量模型能够对压缩视频流量流中实证观察到的精确结构和相关性进行建模。

### 4.3. 以太网局域网流量模型

![](img/ee6f45e0bb55740277c3dd78c38f2d88_126_0.png)

图4.1：MPEG模型生成的帧大小示例

网络测量的最新研究已经确立了聚合以太网局域网流量的“自相似”性质¹，以及互联网流量²和视频流量³中自相似性的存在。这种“非泊松”行为对基于不相关泊松流量假设设计的网络和系统的性能有严重影响。

因此，理解自相似流量的性能影响对网络设计者和规划者很重要，尤其在ATM网络环境下尤为相关。ATM-TN TeleSim项目因此已将自相似以太网流量模型纳入其ATM-TN网络模拟器的合成工作负载模型集中。

#### 4.3.1. 目的

ATM-TN TeleSim项目中的以太网局域网流量模型旨在表示现有局域网（如校园局域网）上聚合数据包流量的工作负载特征。该模型产生单向ATM单元流，其统计特征与聚合流量相匹配。

以太网模型能够生成具有不同自相似程度和不同网络利用率的自相似流量。该模型可用作网络骨干流量的背景流量生成器，以及ATM交换机和ATM网络的“最坏情况”压力测试。

#### 4.3.2. 背景

以太网性能建模研究常常做出许多简化假设，例如假设数据包到达过程是泊松过程。然而，一些最近的测量研究结果表明，流量远非泊松过程¹,²。特别是，以太网局域网流量被发现具有“分形”自相似性质。这种行为对高速单元网络的设计、控制、建模和分析可能有严重影响。

Leland等人的论文表明，以太网局域网流量在统计上是自相似的，这意味着没有自然的突发长度：从毫秒到秒再到分钟的时间尺度上，都能观察到外观相似的流量突发。从数学上讲，随机时间序列过程X = {X(t) : t = 0, 1, 2, ...}如果具有自相似Hurst参数H，则当该过程是协方差平稳的（即，该过程具有恒定均值和有限恒定方差）且相应的聚合过程与原始过程具有相同的相关结构（精确自相似）或在大间隔上与原始过程的相关结构渐近一致（渐近自相似）时，即称为自相似。

Hurst参数H提供了衡量流量自相似程度的指标。Hurst参数表达了重新缩放调整极差统计量（R/S统计量）在大样本量n下的行为。对于许多自然发生的时间序列（包括以太网流量），E[R(n)/S(n)]与nᴴ成正比，H通常约为0.7。对于仅具有短程依赖性的模型，H为0.5。这种差异称为Hurst效应¹。

自相似性以多种方式表现出来。一种表现是方差缓慢衰减。也就是说，如果取原始时间序列X，并通过对每组不重叠的m个观测值求平均来计算一个新的平滑时间序列以得到新的时间序列X(m)，那么新时间序列X(m)的样本均值方差减少的速度比样本量m慢（即，当m → ∞时，Var[X(m)] ≈ am⁻ᵝ，其中alpha是常数，且0 < beta < 1）。在X(m)方差与m的对数-对数图上，结果是一条斜率为（负）β的直线。Hurst参数H可以使用H = 1 - β/2来估计。第二种表现是形式为AF(k) ≈ ck⁻ᵝ的双曲衰减自相关函数，其中c为某个常数。如果X是自相似的，那么对于任何m值，X(m)的自相关函数与X的自相关函数无法区分。第三种表现是在R/S统计量的对数-对数图上斜率为β的直线。

以太网流量被发现具有这种自相似性质，且自相似程度往往随以太网负载水平的增加而增加¹。此外，自相似性质既存在于局域网内部的流量中，也存在于离开局域网面向互联网的流量中。简而言之，自相似性质普遍到足以值得将其纳入聚合局域网包流量的流量模型中。

#### 4.3.3. 建模方法论

采用两步法构建了自相似以太网流量的合成工作负载模型。

建模过程的第一步使用S程序基于快速傅里叶变换逆变换²生成自相似时间序列。S程序输出一个零均值时间序列，其自相似性由输入参数H（Hurst参数）控制。为五个不同的H值（即H = 0.5、0.6、0.7、0.8和0.9）生成了时间序列。然后将S程序的输出时间序列（在S内）进行平移和缩放，以生成具有指定平均网络利用率U的非负以太网数据包计数时间序列。这些合成生成的时间序列随后用作建模过程第二步的输入。

建模过程的第二步使用了TES建模方法论⁹。虽然TES目前（尚）无法真正建模自相似性，但TES提供了一种非常通用的方法来建模时间序列的一阶（即，频率直方图）和二阶（即，自相关函数）统计特征。在此情况下，感兴趣的时间序列是上述第一步中的“每间隔数据包计数”时间序列。使用testool¹⁰程序构建了一个抽象TES模型，该模型具有与（合成）以太网时间序列相同的频率直方图和自相关函数。为每个构建了一个TES模型。





所考虑的H值。生成的TES模型被（自动）转换为C++，并纳入ATM-TN模拟器。

#### 4.3.4. 参数

ATM-TN模拟器中的以太网流量模型有两个参数：

- H: Hurst参数 0.5 ≤ H < 1 表示流量中的自相似性程度。自相似性参数H值较高的数据集具有更高的“突发性”，从直观意义上讲。

- U: 网络利用率 0 ≤ U ≤ 1 决定以太网LAN提供的平均负载水平，占其总10 Mbps带宽的比例。大多数以太网在低到中等负载水平下运行（例如，1%到30%的利用率）。

以太网流量的实测值¹表明，聚合LAN流量的H值为 0.7 ≤ H ≤ 0.9。

实测发现利用率U会影响流量中观察到的自相似性程度¹。网络负载越高，通常观察到的自相似性程度越高。尽管文献中有此观察，但TeleSim项目中的以太网模型将H和U视为两个独立且正交的参数。

#### 4.3.5. 模型验证

以太网流量模型使用文献¹,²,³中描述的标准统计方法进行了测试。分析中使用的主要方法是方差-时间图，以及基于R/S统计量的时域分析。后者方法将给定的N个观测样本划分为K个非重叠块，并计算重新缩放调整极差统计量（R/S统计量）¹。图形R/S分析用于从图表的渐近斜率估计Hurst参数H。关于以太网模型测试的更多细节载于单独的论文⁶。

#### 4.3.6. 示例

图4.2展示了我们模型生成的两个合成以太网流量示例：一个为H = 0.5，另一个为H = 0.9。每个模型生成的流量显示在图4.2底部的图表行中。这些图表说明了合成生成的以太网痕迹的几个特性，例如其突发性和相关性。

此外，图4.2展示了对以太网流量时间序列进行聚合（在时域中）的效果，针对不同的Hurst参数H值和不同的聚合级别M。这些图表以与Leland et al.论文中图4类似的格式显示。当图4.2中H = 0.5时（即最左侧列），随着M从1增加到1000，时间序列会相当快地聚合为平滑流量。当H = 0.9时（即最右侧列），流量在时域中跨越三到四个数量级仍保持突发性，类似于Leland et al.论文中的流量。1 我们的流量模型比他们的流量更早变得平滑，因为我们的TES模型仅近似自相似性。也就是说，我们的TES模型捕获了流量中的短程和中程依赖性，但无法捕获真实流量中观察到的非常长程依赖性。尽管存在此缺陷，我们相信我们的合成工作负载模型是自相似流量的相当好的生成器。

#### 4.3.7. 总结

本节介绍了一种能够近似自相似以太网流量的合成工作负载模型。该模型捕获了以太网LAN流量近期测量中观察到的相关性和长程依赖性。1 自相似流量模型是网络仿真中的宝贵工具，可用于ATM网络的“最坏情况”压力测试。

### 4.4. 万维网流量模型

万维网（也称为WWW或Web）是一种基于超媒体的全球分布式信息系统。一种称为HTML（超文本标记语言）的标准语言用于定义文档（称为网页）的内容和结构，以及从一个网页到下一个网页的链接（称为超链接）。给定站点的网页

![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_0.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_1.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_2.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_3.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_4.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_5.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_6.png)
![](img/ee6f45e0bb55740277c3dd78c38f2d88_131_7.png)

图4.2：以太网流量模型的聚合效果：H = 0.5 vs H = 0.9

存储为Web服务器上的文件，世界各地的Web客户端可以使用Web浏览器访问这些页面。

两种最流行的Web浏览器是netscape和mosaic，它们都提供易于使用的图形用户界面，用于在Internet上导航和查看网页。一种称为HTTP（超文本传输协议）的标准协议用于在客户端和服务器之间传输网页。HTTP构建在传输控制协议（TCP）之上，TCP在TCP/IP互联网中的任何两个主机之间提供可靠的字节流传输。

万维网的全球性和易用性导致其普及度呈爆炸式增长。互联网上的Web流量持续呈指数级增长，WWW协议是NSFNET骨干网上增长最快的带宽消费者⁸。

#### 4.4.1. 目的

万维网流量模型旨在表示Internet上mosaic和netscape用户生成的广域网（WAN）流量工作负载。

#### 4.4.2. 背景

WWW流量模型的关键部分是建模WWW会话（即，单个人类用户坐在单个工作站上，使用netscape或mosaic作为图形用户界面来探索和搜索Internet上各处的信息）。典型的WWW会话可能持续几分钟或几小时。

单个WWW会话可以与Internet上的不同主机生成一个或多个对话，其中一次对话是指与单个目标主机进行的双向数据包交换。一次对话又可能包含一个或多个TCP连接，其中每个连接涉及与特定主机进行的双向数据包交换。每个连接传输一个信息单元的数据字节，例如文本文件、图像、图形等。作为一次对话的一部分，可能会连续多次连接到同一目标主机。下一次对话可能再次使用同一目标主机，也可能使用不同的主机。

#### 4.4.3. 建模方法

我们的WWW流量模型基于校园LAN上mosaic生成的Web流量的网络测量和工作负载特征构建并参数化，如早期论文*中所述。

#### 4.4.4. 模型参数

WWW流量模型有六个参数：（1）每个会话的对话数；（2）对话到达模型；（3）对话目标模型；（4）每个对话的连接数；（5）连接到达模型；以及（6）每个连接交换的字节数。

这些参数的详细描述如下：

- 每个会话的对话数。

该参数指定在一次WWW会话期间发起的对话平均数量。由于单个用户的WWW会话变化很大，很难确定此参数的适当设置。为简单起见，我们的模型假设对话数呈几何分布，平均每个会话有50个对话。

- 对话到达。

每个对话对应一个完整的网页。一次对话完成后，必须确定下一次对话的到达时间。如果用户正在选择项目列表中的连续链接，或正在遍历先前探索过的链接，下一次对话可能紧随上一次对话之后。如果用户在选择下一个链接之前花些时间阅读当前文档，或者用户让会话处于空闲状态以便稍后返回，下一次对话可能在暂停后进行。

实测发现，对话间到达时间（即一次对话开始到下一次对话开始的时间）和对话间隔时间（即一次对话结束到下一次对话开始的时间）均呈指数分布且相互独立。因此，一个简单的泊松到达模型是



用于对话。我们模型中的平均对话间隔时间为 33 秒。

- 对话目标。

当要启动一个对话时，必须确定对话的目标。在做出此选择时，必须考虑多个因素。

首先，当与特定目标建立对话时，在不久的将来很可能会有更多针对同一目标的对话。这种现象在文献中称为时间局部性或持续性，在计算机系统的许多领域中很常见。

确定下一个目标选择的第二个因素是互联网上网络流量工作负载的分布。由于万维网使得连接到互联网上的各个站点变得容易，并且单个用户对访问哪些站点有自己的偏好，因此合理地预期单个会话的 WWW 流量将遍布世界各地。然而，许多网络流量研究已经识别出大多数网络上流量的非均匀分布（即集中度）。例如，由于许多用户以默认 WWW 页面开始其 WWW 会话，因此会有许多指向常见超链接的引用。另一个例子是，互联网上的某些 ftp 站点往往比其他站点更受欢迎。

标准的持续性和集中度建模技术已被用于将这些特性纳入 WWW 流量模型。

- 每个对话的连接数。

该参数指定每个对话的平均 TCP 连接数（即一个网页所需的单独文件数）。在我们的模型中，每个对话的连接数服从均值为 2.5 的几何分布。

- 连接到达。

每个连接代表一个文件的传输，该文件可能是网页的一部分。在每个对话中，必须确定每个连接的到达时间。下一个连接可能紧随前一个连接之后（例如，网页上的图形在页面文本传输后立即传输），也可能在暂停后紧随其后（例如，当用户选择同一服务器上另一个页面的链接时）。仅前者使用连接到达进行建模。后者建模为对话到达。

与对话到达一样，实证测量发现连接到达是泊松分布的，连接间隔时间（即一个连接结束和下一个连接开始之间的时间）呈指数分布。因此，连接到达使用简单的泊松到达模型。我们模型中的平均连接间隔时间为 0.5 秒。

- 每个连接交换的字节数。

最后，WWW 流量模型需要选择每个方向要交换的信息量。实证测量显示流量是双向的。源发送相对较少的字节（通常为 1136 字节，正负几个字节），而目标发送相对更多的字节（从几百字节到几兆字节不等）。源字节使用正态分布建模。目标字节使用 Erlang 分布建模。该模型捕获短寿命和长寿命 TCP 连接。

#### 4.4.5. 模型验证

该模型已进行参数化，以生成与萨斯喀彻温大学收集的实证数据高度吻合的合成工作负载。在模型的所有关键特性上，都获得了紧密的一致性（通常在 2% 以内，几乎总是在 10% 以内）。

#### 4.4.6. 总结

由于万维网流量是 NSFNET 骨干网上聚合分组和字节流量中增长最快的组成部分，ATM-TN TeleSim 项目为互联网 WWW 流量设计并实现了一个合成工作负载模型。对这些万维网会话的工作负载特性进行建模，被认为对于互联网或未来高速网络的任何仿真研究都很重要。

### 4.5. 总结

本章概述了 ATM-TN 的网络流量工作负载模型设计。已选择三种特定流量模型进行实现：MPEG 压缩视频流量模型、以太网 LAN 流量模型和互联网万维网流量模型。

每个模型都是一个非平凡的合成工作负载模型，旨在准确捕获网络流量工作负载的显著特征。每个模型都有自己的参数和特定于应用程序的工作负载特性。每个模型都使用流量建模和工作负载表征的最新方法和结果进行设计和实现。每个模型都基于实证测量数据进行参数化，无论是来自我们自己的网络测量，还是来自已发表的文献。模型已被翻译成 SimKit，经过验证，并纳入整体 ATM-TN 仿真模型，目前用于 ATM 网络的仿真研究。

有关这三种流量模型的更多信息（包括模型的 C/C++ 源代码），可向作者（carey@cs.usask.ca）申请获取。

下一章将由 Nikolaidis 和 Akyildiz 对 ATM 网络中的流量源表征（以及网络流量自相似性）进行更严谨的论述。

### 参考文献

- 1. W. LELAND, M. TAQQU, W. WILLINGER, 和 D. WILSON，《以太网流量的自相似性（扩展版）》，IEEE/ACM Transactions on Networking, 2, 1, pp. 1–15（1994 年 2 月）。

一篇关于网络流量自相似性的里程碑论文。作者定义了自相似性，提出了几种测试自相似性和估计 Hurst 参数 H 的方法，并对其在四年期间收集于多个 Bellcore LAN 的大量以太网 LAN 流量数据进行了严谨分析。这是流量建模人员的“必读”文章。该论文的原始版本发表于 1993 年 ACM SIGCOMM 会议。

- 2. V. PAXSON 和 S. FLOYD，《广域流量：泊松建模的失败》，1994 年 ACM SIGCOMM 会议论文集（ACM，英国伦敦，1994 年 8 月），pp. 257-268。

一篇讨论基于泊松的流量模型在建模广域互联网流量方面局限性的论文。作者为 telnet 网络应用提出了详细的呼叫级和分组级模型，并提供了大量数据，表明其他广域网络流量具有非泊松结构。本论文的附录（仅扩展版本，可从 ee.lbl.gov 匿名 ftp 获得）介绍了其论文中使用的统计测试，以及一个用于生成（合成）自相似时间序列的高效 S 程序。

- 3. M. GARRETT 和 W. WILLINGER，《自相似 VBR 视频流量的分析、建模与生成》，载于 1994 年 SIGCOMM 会议论文集（ACM，英国伦敦，1994 年 8 月），pp. 269-280。

对电影《星球大战》生成的类 JPEG 压缩视频流量的详细研究。作者对视频痕迹进行了严谨的统计分析，提出了自相似视频流量模型，然后展示了复用 VBR 视频流量仿真研究的结果。

- 4. V. FROST 和 B. MELAMED，《电信网络流量建模》，IEEE Communications, 32, 3, pp. 70-81（1994 年 3 月）。

一篇关于高速网络流量建模所涉及问题的优秀讨论，并对网络流量测量、工作负载表征和工作负载建模（包括 TES 建模方法论）的几项重要研究进行了综述。这是非专业人士的极佳起点。

- 5. M. ARLITT, Y. CHEN, R. GURSKI, 和 C. WILLIAMSON，《ATM-TN TelSim 项目中的流量建模：设计、实现与性能评估》，载于 1995 年夏季计算机仿真会议论文集，T. Ören 和 L. Birtra 编（计算机仿真学会，加拿大渥太华，1995 年 7 月），pp. 847-851。

对 TelSim 项目的描述，以及为 ATM-TN 网络仿真器编写的三种流量模型的概述。





- 6. M. ARLITT 和 C. WILLIAMSON，“互联网 Mosaic 流量的合成工作负载模型”，《1995 年夏季计算机仿真会议论文集》，T. Ören 和 L. Birta 编（计算机仿真协会，加拿大渥太华，1995 年 7 月），第 831-837 页。

ATM-TN 的万维网流量描述，以及在模型构建之前进行的互联网 WWW 网络流量测量和工作负载表征。

- 7. Y. CHEN, Z. DENG 和 C. WILLIAMSON，“自相似以太网流量模型：设计、实现和性能影响”，《1995 年夏季计算机仿真会议论文集》，T. Ören 和 L. Birta 编（计算机仿真协会，加拿大渥太华，1995 年 7 月），第 852-857 页。

针对 ATM-TN 开发的以太网 LAN 流量模型描述，以及使用该模型进行的一些仿真实验，以评估自相似网络流量的性能影响。

- 8. B. UNGER, F. GOMES, X. ZHONG, P. GBURZYNSKI, T. ONOTESFAYE, S. RAMASWAMY, C. WILLIAMSON 和 A. COVINGTON，“高保真 ATM 流量和网络仿真器”，《1995 年冬季仿真会议论文集》（弗吉尼亚州阿灵顿，1995 年 12 月）。

ATM-TN（异步传输模式流量和网络模型）网络仿真器的高级描述，包括流量模型、交换机模型、信令协议、仿真接口和并行仿真执行器。

- 9. B. MELAMED，“视频流量的 TES 建模”，《IEEE 通信学报》，E75-B，第 1292-1300 页（1992 年）。

Transform-Expand-Sample（TES）建模方法的讨论，及其在压缩视频流量建模中的应用。

- 10. D. GEIST 和 B. MELAMED，“TEStool：一种用于自相关流量可视交互式建模的环境”，《1992 年国际通信会议论文集》（伊利诺伊州芝加哥，1992 年 6 月），第 1285-1289 页。

TEStool 建模包的描述。

## 第 5 章
ATM 网络中源表征概览

Ioanis Nikolaidis 和 Ian F. Akyildiz

### 5.1. 引言

分析性能结果用于计算机网络（包括异步传输模式（ATM）网络）的部署中的适当工程决策，例如缓冲区和链路尺寸确定。此外，此类结果也可用于 ATM 网络的呼叫接入控制（CAC），以便为被接入源所接收的服务质量（QoS）提供保证。分析结果的唯一替代方案是仿真。然而，仿真对于检查所有可能的系统参数场景效率低下，并且对于揭示系统参数与性能结果之间的基本关系无效。

计算机网络性能评估的分析方法可以大致分解为三项任务。第一项，源表征，是识别描述流量源活动的合适且准确的模型。第二项，节点性能，是在给定特定源模型的情况下，对节点中的调度规程进行建模和分析。根据调度规程，可以通过共享公共带宽分配（以及通常的公共缓冲）将多个可变比特率（VBR）流统计复用为一个逻辑流。将多个 VBR 流复用在一起，使用的带宽少于每个单独流所需带宽之和的能力，称为 *多路复用增益*。第三项任务，*端到端性能*，是在给定源模型和涉及的调度规程的情况下，推导端到端流量流（通常是一系列网络节点）的分析模型。由于产生的复杂性巨大，现有的分析技术无法同时准确地处理所有三项任务。

本章是对源表征领域一些最重要结果的综述。相关的统计复用结果也予以介绍，并且在可能的情况下，相关的端到端模型也予以回顾。假设统计复用是通过按照 FCFS 规程服务若干流量流来实现的。严格来说，统计复用不仅可以通过普通 FCFS 实现，而且 FCFS 在现有文献中占主导地位，并且也作为研究源模型准确性的标准设置。与非 FCFS 调度规程性能相关的问题值得单独进行综述，本章不予讨论。

事先还需要两点澄清。一是选择合适源模型的问题。最终，决定权留给工程师，由其评估哪个模型恰当地描述了预期流量，以及是否为统计复用器分析提供了足够准确的结果。采用某个流量模型意味着（a）对实际源流量的第一近似，（b）对关于此类源统计复用的可用分析结果类型的限制，以及（c）准确性与计算需求之间的特定权衡。

第二点澄清涉及这样一种直觉：参数更多的源模型必然优于参数较少的模型（因此“更粗糙”）。这种直觉不一定正确，因为模型的性质起着重要作用。例如，即使是一个拥有大量参数来描述其转换率和每状态到达强度的复杂马可夫调制泊松过程（MMPP），也无法捕捉仅由三个参数定义的分数高斯噪声中存在的自相关结构。

已努力呈现一套广泛的流量模型。因此，一些最初为变长分组网络提出的模型也予以介绍，理解它们可以针对 ATM 网络的固定分组长度进行专门化。此外，离散时间模型与连续时间模型一并介绍，理解其中任何一个都可以作为所研究源的合理近似的基础。此外，本章中分组和单元这两个术语混用，其中单元是 ATM 网络中定义的固定大小分组。上述假设的直接含义是，所有分组服务时间都是确定性的。所介绍的模型涵盖数据、视频和语音源，因为这是当今高速集成服务多媒体网络中的流量。

本章其余部分的组织如下：在第 5.2 节中，介绍了突发性的多种定义和定量措施，以及 ON/OFF 模型的概念。在第 5.3 节中，回顾了用于构建突发流量马可夫模型的相位过程，而在第 5.4 节中，介绍了将任意数量的 ON/OFF 源叠加近似为马可夫调制泊松过程（MMPP）的方法。另一种近似形式，即流体流近似，是第 5.5 节的主题，而与流体流模型相关的等效带宽概念在第 5.6 节中描述。第 5.7 节通过自回归模型，并在第 5.8 节扩展到更强大的模型，解决了表示更复杂相关形式的问题，这特别适用于视频流量。第 5.9 节介绍了用于推导量化速率以增强与视频流量相关的模型可处理性的方案。第 5.10 节重点介绍了关于数据和视频流量的长程相关性（LRD）和自相似模型的最新结果，并简要描述了自相似性对统计复用的潜在影响。最后，第 5.11 节提出了关于朝着流量建模技术集成方向的新研究方向的推测，强调了短程相关性（SRD）即使在存在 LRD 的情况下也可能对复用器性能产生的潜在影响。

### 5.2. 表征突发性

主导所有形式多媒体流量的单一共同特征是突发性。尽管关于突发性定量定义没有普遍共识，但最被接受的是



高流量变异性（变异系数（s.c.v.）大于一）的情况，而另一种常见定义是峰值（或短期）到达率与平均到达率的比率（其中，突发源是指比率显著大于一的源）。值得注意的是，上述定义不足以捕捉测量流量中存在的特定自相关结构。因此，由特定源模型引入其自身固有的自相关，在许多情况下被接受为一种合理的建模折衷。这种折衷的好处在于，它为使用许多可用的近似分析结果打开了可能性，尤其是针对语音流量源。然而，在视频和数据流量的背景下，这种折衷很难站得住脚，因为最近的研究1,2已表明正确捕捉自相关的重要性。

描述流量变异性（即突发性）的另一种方法是引入两个函数。即，间隔离散指数（IDI）和计数离散指数（IDC）3。它们的目的是提供信息，说明观察到的流量的变异性在长期内是否达到固定值。IDI 和 IDC 分别是滞后和时间间隔的函数。特别是，如果观察到的过程至少是弱平稳的，即具有时间不变的一阶和二阶矩，并且自协方差仅取决于滞后 k，那么对于一组间隔到达时间 Xi（其 s.c.v. 为 C_J^2，且滞后 k 处的自相关系数为 rho_k），IDI 由以下公式给出：

```
J_n = \frac{\text{var}(X_{t+1} + \cdots + X_{t+n})}{n E^2(X)} = C_J^2 \left[ 1 + 2 \sum_{k=1}^{n-1} \left( 1 - \frac{k}{n} \right) \rho_k \right] \tag{5.1}
```

而对于长度为 tau 的区间内一组到达计数 ci，在假设过程弱平稳且滞后 k 处的自相关系数为 xi_k 的情况下，IDC 由以下公式给出：

```
I_\tau = \frac{\text{var}(\sum_{i=1}^n c_i)}{E(\sum_{i=1}^n c_i)} = \frac{\text{var}(c_\tau)}{E(c_\tau)} \left[ 1 + 2 \sum_{k=1}^{n-1} \left( 1 - \frac{k}{n} \right) \xi_k \right] \tag{5.2}
```

请注意，尽管 Jn 和 It 的左侧方程在任何情况下都成立，但右侧方程仅在观察到的过程弱平稳的假设下成立。此外，对于泊松过程，无论 n 如何 Jn = 1，无论 t 如何 It = 1。

为了在流量到达中引入突发性以及一定程度的相关性，ON/OFF 模型已被广泛使用。ON/OFF 模型定义为源活动期（ON）和静默期（OFF）的严格交替。数据包到达仅发生在 ON 期间。ON 期间的间隔到达分布以及 ON 和 OFF 停留时间的分布及其之间的任何潜在依赖关系都是开放问题，并取决于特定的建模流量。然而，典型情况是 ON 状态下具有恒定间隔到达时间，以及指数分布的 ON 和 OFF 周期。从 OFF 到 ON 状态的转换率等于 \(\alpha\)，从 ON 到 OFF 状态的转换率等于 \(\beta\)，而 ON 状态期间的恒定到达率通常相对于模型中的所有其他速率归一化为 1。该模型通过在活动期间将到达分组来引入短期自相关。ON/OFF 模型最初的兴趣源于将 ON/OFF 模型与由语音活动检测（SAD）算法压缩的语音流量拟合的成功，出于同样的原因，它仍然是表征（至少）语音流量源的流行模型。ON/OFF 源引入的基本复杂性在于它们的叠加不是更新过程。用更新过程近似 ON/OFF 源的叠加即使对于平均延迟也会产生不准确的结果。因此，一个基本问题是构建描述 \(N\)（可能是异构的）ON/OFF 源向同一复用器馈送的叠加的随机过程。

### 5.3. 相位过程

Stern 首先引入了底层马尔可夫链（称为相位过程）的概念，对于 \(N\) 个同质 ON/OFF 源的叠加，该过程包含从 0 到 \(N\) 索引的 \(N + 1\) 个状态。MC 的状态捕捉任何时点同时活动源的数量。其构建基于 ON 和 OFF 间隔指数分布的假设，并通过以下转换率定义：

```
r_{i,i+1} = (N-i)\alpha \text{ for } i=0,...,N \quad (5.3)
```

```
r_{i,i-1} = i\beta \text{ for } i=1,...,(N+1) \quad (5.4)
```

除了 (5.3) 和 (5.4) 外，不允许状态之间的其他转换。设链路容量等于 C，并相对于 ON 状态的到达率进行归一化，则第 i 个状态对应队列积压变化率等于 (i - C)。MC 的状态 i 属于过载状态（如果 i - C > 0）或欠载状态（如果 i - C < 0）。显然，队列积压只能在过载状态下发生。此外，系统处于过载状态的时期与处于欠载状态的时期交替出现。

可以将过载/欠载（OL/UL）周期定义为相位过程的轨迹，该轨迹在进入 OL 状态时开始，在 OL 状态的停留期间继续，在进入 UL 状态时继续并在 UL 状态的停留期间继续，并在转回 OL 状态时结束。使用 OL/UL 周期定义，Stern 推导了连续 OL/UL 欠载周期之间时间点的队列长度分布。此外，该模型通过识别 OL 状态期间超过指定队列限制的队列剩余量，对丢失比率给出了第一近似。即，单元丢失比率是每个 OL 周期平均剩余量与完整 OL/UL 周期期间平均到达量的比率。尽管如此，该近似仅对小丢失比率有效，因为该模型不捕捉由于丢失导致的队列占用过程的波动。因此，对于完全相同的到达，根据模型的队列占用有时可能大于实际有限缓冲区复用器中的占用。

相位过程使用的一项重大改进来自 Daigle 和 Langford，他们引入了一个二维状态空间，其中每个状态 (i, j) 表示队列长度 i 和活动源数量 j（相位）。(i, j) 与状态 (i, j + 1) 和 (i, j - 1) 之间的转换遵循与 Stern 模型相同的逻辑，并且根据 j 的值，相同的 OL 和 UL 状态分类适用。此外，对于所有 UL 状态，定义了从 (i, j) 到 (i - 1, j) 的转换（表示队列长度减少），对于所有 OL 状态，也定义了从 (i, j) 到 (i + 1, j) 的转换（表示队列长度增加）。因此，模型不捕捉 UL 状态中的队列增加或 OL 状态中的队列减少。状态之间的转换构成半马尔可夫过程（SMP）。随后构建并求解了底层 MC，使用矩阵几何技术，提供进入状态 (i, j) 的转换的平衡分数。然后通过对底层马尔可夫链的平衡概率进行加权，得到半马尔可夫过程的遍历概率。

相位转换时期是 SMP 的更新时期。这一假设导致两个不准确之处：(a) 在相位转换时正在被服务的任何数据包从头开始重新服务，以及 (b) "遗忘"自上次队列增量或减量事件以来正在进行的任何剩余（部分）到达。这些不准确性的程度随着源的平均活动时间增加而降低。同时，该模型的固有局限性在于，控制状态转换的队列增长或队列减少速率定义为当前活动源的总到达率与链路容量 C 之间的差异。因此，到达过程并不完全捕捉单元级速率波动，在实际系统中，这些波动可能影响队列长度过程。结果是系统地低估队列长度为零。尽管该方法具有近似性质，但它是马尔可夫模型应用于 ON/OFF 源叠加的首批成功应用之一。此外，与仿真相比，它在生存函数（F(x) = Pr[队列长度 > z]）方面产生非常好的结果。

### 5.4. MMPP 方法

矩阵几何技术本质上是连续近似技术。近似的收敛性值得特别关注，因为根据参数不同，收敛可能很慢。因此，通常事先不知道总计算成本是多少。此外，在 Daigle 和 Langford 的 SMP 模型中，所操作矩阵的大小取决于叠加源的数量 N。Heffes 和 Lucantoni 的开创性工作中描述的一种替代方法是使用矩阵几何技术，但将叠加到达过程近似为 2 状态马尔可夫调制泊松过程（MMPP），从而减少所涉及矩阵的大小。该模型的贡献主要在于，一个由四个参数描述的 2 状态 MMPP（每个状态 i 一个泊松到达率 $\lambda_i$ 和每个状态 i 指向另一状态的一个转换率 $r_i$）被用于建模任意数量 ON/OFF 源的叠加。因此，通过匹配 ag-



将聚合到达过程特征聚合到2态MMPP，它力求在不将每个单独源的状态引入模型状态向量的情况下，对感兴趣的性能量达到合理的精度。

Heffes和Lucantoni提出的确定MMPP参数的技术被发现会导致即使是平均等待时间估计的不准确。因此，已提出了许多MMPP的替代参数估计技术，但它们都共享一个共同特征：试图匹配叠加到达的相关结构。通常，这是通过观察到达过程在短期以及渐近（t -> 无穷）上的方差，并求解MMPP的四个参数值，使得MMPP和叠加ON/OFF源的IDC在短期和渐近上都匹配来完成的。最后，复用器处的等待时间分布是通过拉普拉斯-斯蒂尔杰斯变换（LST）的数值反演推导出来的。Blondia详细描述了有限缓冲区的N/G/1排队的完全一般情况（MMPP/D/1/K是其特例），其中还可以找到虚拟等待时间的LST并应用于等待时间分布的推导，此外，还可以推导稳态丢失概率。总结来说，MMPP方法幸运的是与叠加源的数量无关，同时可以提供所有感兴趣的性能量。

MMPP已被广泛改进（例如异构ON/OFF源的叠加），其计算需求已被充分理解。Fischer和Meier-Hellstern给出了MMPP及其相关分析的广泛综述。此外，已提出了连续时间和离散时间中类似于MMPP（或更一般，如Lucantoni的批量马可夫到达过程）的过程。除了取决于特定扩展和/或改进的计算需求之外，MMPP基技术的共同原则和最强优点是能够用与叠加源数量无关的模型来近似叠加过程。此外，通过将MMPP过程作为研究排队网络的分析方法，Saito表明MMPP/D/1/∞排队的到达MMPP过程中的协方差可能很好地保留在复用器的聚合离开流量中。这种现象似乎与流量负载无关。在较高流量负载下，观察到总方差减少，但不一定自协方差有剧烈变化。这些观察加强并总结了研究大规模突发流量复用平滑概念的报告案例。也就是说，不仅聚合到达过程，而且复用器的聚合离开过程，即使对于相对较大的单独源聚合（例如一百个或更多语音源），也不能由泊松过程或更新过程充分描述。因此，对于承载突发流量的网络，使用相关流量到达模型进行端到端性能评估也很重要。

### 5.5. THE UAS APPROACH

一种无需矩阵几何解的方法是统一接入与服务（UAS）[14]（以及Tucker[19]针对有限缓冲区排队的后续扩展），它构成一种流体流近似。根据该近似，流体到达速率根据底层相位过程进行调制，而队列占用率是时间的连续函数。由于流体近似，未对分组过程进行建模，导致在单元级动态起重要作用时（例如，缓冲区大小较小时）出现不准确。假设F(x)是具有元素F_i(x)的向量，其中F_i(x)是i个源处于活动状态且队列长度小于或等于x的平衡概率，那么复用器的以下微分方程组成立：

```
D(dF(x))/dx = MF(x), 0 <= x <= \infty (5.5)
```

其中D是队列大小变化速率矩阵，M是控制活动源数量相位过程的转换速率矩阵（两个矩阵均为(N + 1) x (N + 1)）。该微分方程组具有一个优雅的解，其本质上是以下形式的队列长度过程的谱分解：

```
F_i(z) = \sum_k \alpha_k \{\Phi_k\}_i \exp(z x_k) (5.6)
```

其中z_k和Phi_k（{Phi_k}_i为向量的第i个元素）是由微分方程组矩阵定义的特征值及其对应的特征向量。\alpha_k是与第k个特征值相关的因子，（对于有限缓冲区的情况）是与微分方程初始条件相关的线性方程组的解。存在计算特定特征向量/特征值的高效技术，在某些情况下甚至可以以闭式形式实现。因此，UAS方法的核心是确定矩阵的特征值，不幸的是，其大小取决于叠加源的数量。

与基于MMPP的解决方案（使用适当的参数匹配方案）和半马可夫过程解决方案相比，UAS足够准确<sup>6</sup>，但小缓冲区大小运行模式除外。由于UAS模型是突发级模型，有必要为小缓冲区大小引入一种可以捕捉复用器单元级动态的修正。为此，Kröner等人<sup>18</sup>提出使用M/D/1/K排队的稳态队列长度分布。因此，系统的队列长度分布可以近似为UAS产生的队列长度分布与M/D/1/K分析产生的队列长度分布的卷积。通过根据该近似将队列长度分布的尾部与仿真结果<sup>8</sup>进行比较，已证明该近似确实准确。还观察到<sup>16</sup>，在第一个排队节点同时处于突发（ON）状态的源将在所有中间节点同时处于突发状态。该观察与Saito<sup>9</sup>的MMPP/D/1离开过程结果一致，在支持交通相关性在离开流中保留的陈述方面是一致的。因此，Kröner等人在构建近似端到端模型<sup>16</sup>时使用了相同的观察。构建端到端模型的基本技术是推导单个连接在复用器处产生的延迟的条件概率，条件是“在该复用器处处于活动状态”相遇的源的数量。

Kobayashi<sup>17</sup>证明，即使放松指数ON和OFF周期的假设，流体流模型近似也可以应用，而且，它可以用于推导统计复用器队列长度过程的瞬态行为。确实，叠加流量源的扩散近似采用Ornstein–Uhlenbeck扩散过程的形式，并且仅基于ON和OFF周期的均值和方差<sup>17</sup>。此外，可以推导<sup>18</sup>队列长度过程的一个表述，它提供如下形式的时间相关微分方程组：

```
\frac{d\mathbf{F}(x,t)}{dt} + \mathbf{D}\frac{d\mathbf{F}(x,t)}{dx} = \mathbf{M}\mathbf{F}(x,t) \quad (5.7)
```

其中$\mathbf{F}(x,t)$表示在时间$t$时队列长度为$x$的联合分布。值得注意的是，方程(5.5)只不过是方程(5.7)在$t \to \infty$时的极限，从而表示复用器的稳态行为。确定队列长度过程的程序比UAS的情况更复杂，因为它涉及在LST域中求解特征值/特征向量问题。尽管如此，它与UAS在最终将队列长度过程分解为其谱分量方面是一致的，并且它还提供了可在呼叫接入环境中找到应用的瞬态解。

### 5.6. EQUIVALENT BANDWIDTH

流体流模型（如UAS模型）的主要贡献之一是它们为队列长度分布的渐近行为提供了额外的洞察。可以证明，渐近地，从队列占用水平$x$开始的队列长度分布$G(x)$的尾部由以下给出：

```
$G(x) \sim Ae^{-zx} \text{ as } x \to \infty \quad (5.8)$
```

其中$z$是系统$(\mathbf{D}, \mathbf{M})$的主特征值，$A$是相关常数因子的简写。队列长度分布的指数尾部行为不是流体流模型的独有特征，但它很重要，因为它揭示了模型参数（通过主特征值）与队列长度分布尾部形状之间的定量关系。此外，存在计算主特征值的高效方法。

常数因子$A$以及$z$均以链路容量$C$和源模型参数来定义。因此，可以将队列长度分布关于链路容量$C$的渐近关系反演，从而得到关于（a）源模型参数，（b）队列长度分布尾部的规定质量$\epsilon$，（c）给定缓冲区大小（解释为队列长度分布尾部的起始点）$x$的$C$的表达式。这样的



对 $C$ 的表述被称为等效带宽，它表示在给定缓冲区大小 $x$ 下，能够保证丢失概率小于规定值 $\epsilon$（即，$G(x) \le \epsilon$）的最小带宽。

等效带宽在呼叫接入方案$^{10}$的定义中具有极其重要的意义。与其他方法相比，UAS 是唯一已知的等效带宽与系统参数之间关系明确且可高效求解的方法。同时，它继承了 UAS 在小缓冲区大小方面的不准确性。可以通过用描述同时活跃源数量的二项分布尾部来近似复用器处的丢失，从而克服小缓冲区大小下等效带宽的问题。因此，对于小缓冲区和 $N$ 个复用源：

\(\epsilon = \sum_{k=\lceil C \rceil + 1}^{N} \binom{N}{k} p^k (1-p)^{N-k}\) (5.9)

其中，$p$ 是源处于活跃状态的稳态概率。等效带宽解 $C$ 通过对上述方程关于 $C$ 求解得到。请注意，通过此最后近似得到的丢包与缓冲区大小无关，因为二项分布的尾部代表了丢失的零缓冲区近似。

等效带宽概念已扩展到大量马可夫过程$^{20}$，这主要基于能够直接计算方程 (5.8) 中出现的主特征值的结果。这些技术可应用于异构源的事实，导致查找队列长度分布界限以及建立此类源等效带宽的问题维数大幅降低。然而，应用这些结果的前提是源模型必须是马可夫的。因此，在应用任何现有的等效带宽结果之前，首先需要构建源流量的相当准确的马可夫近似，例如，能够充分近似测得自相关的近似。这种马可夫过程的构建通常并非易事，它经常是近似的，并且可能涉及高维过程甚至多个参数。

视频源是指数 ON/OFF 模型无法捕捉的具有特定自相关行为的流量源的一个示例。除了表现出强突发性（例如，很少发送突发，但以非常高的间隔到达率发送）之外，ON/OFF 周期的发生是周期性的。也就是说，如果与某帧相关的传输被分组在 ON 期间，那么直到下一帧生成时刻的其余时间即为 OFF 期间。因此，ON 和 OFF 间隔是相关的。尽管有人尝试刻画视频源的等效带宽，但仍然是一个事实：传统 ON/OFF 模型中存在的相关性并未正确描述视频帧之间的相关性跨越多个 ON（因此也跨越多个 OFF）周期的视频源。

### 5.7. 自回归模型

导致视频流特定自相关结构的因素有两个。一个是编码序列中的运动量，另一个是所使用的编码技术。编码技术包括帧间编码和帧内编码。帧间编码仅对图像基本元素（块）粒度上的后续帧之间的差异进行编码。帧间编码的一种形式是条件补帧，另一种可能性是使用运动向量以前一帧的块为单位描述场景中的运动。是选择帧内编码、帧间编码还是特定的帧间编码技术，取决于编码器设计。因此，编码器可以为每一帧甚至为帧内每个更小的数据组选择不同的技术。每种技术的选择取决于场景活动级别（在运动分类编解码器中）和/或基于注入帧内编码帧的刷新策略（每当后续帧间编码累积的错误变得不可接受时）。事实上，运动分类编解码器正在迅速成为视频编码的主导框架（例如 H.261、MPEG-1 等）。

k 阶自回归过程（AR(k)）是一种随机过程，在一定程度上捕获了视频流量的自相关，并且也可以用优雅的形式描述。也就是说，如果使用 AR(k) 来描述每个帧时刻的数据量，那么在第 n 帧产生的数据（或等效地，每帧比特率）λ(n) 采用以下形式：

\(\lambda(n) = a_0 + \sum_{j=1}^{k} a_j \lambda(n-j) + w(n) \quad (5.10)\)

其中，\(a_i\) 是常数，\(w(n)\) 是从称为 *残差分布* 的 i.i.d. 分布中取出的第 \(n\) 个样本。请注意，对于视频源，术语 *比特率* 用于描述特定帧产生的数据大小除以帧周期。由于特定源的帧周期始终固定，因此研究每帧产生的数据的统计特性与研究比特率过程的统计特性没有区别。Maglaris 等人$^{29}$ 的工作研究了一个一阶（\(k=1\)）AR 过程，其残差服从正态分布，并拟合了条件补帧编码器的观测数据。拟合的 AR(1) 表现出快速衰减的指数自相关和对称的稳态比特率分布，仅适用于建模使用条件补帧帧间编码生成的低动作电话会议场景的视频流量。

针对使用更复杂的编码方案以及可能出现突发场景变化和高运动水平的情况，已提出多种对 AR 模型的改进，以提高比特率分布的准确性。事实上，实验结果$^{23,24,25,26}$ 表明，单个视频源的稳态比特率分布不呈正态分布。相反，它呈现偏斜长尾分布。Gamma 分布就是这样一种偏斜分布，Heyman 等人$^{29}$ 在实际视频编码器中观察到了它。因此，有人提出使用 AR(2) 模型来建模每帧比特率，该模型既能捕捉偏斜分布，又能准确建模测得的自相关。AR(2) 的参数可以通过回归分析提取。尽管原则上可以任意提高 AR 模型的阶数以获得更好的准确性，但发现$^{23}$ 对于特定编码器流量，将 AR(2) 扩展为 AR(3) 模型并未带来任何显著改进。另一种方法是使用多个 AR(1) 过程，每个过程试图捕捉自相关的不同分量。在此思路下，Ramamurthy 和 Sengupta$^{27}$ 提出了两个独立 AR(1) 过程的叠加，并额外引入第三个过程以增加偶发的流量尖峰，从而建模场景变化。

然而，上述模型均无法捕捉运动分类编解码器的操作，因为建模场景活动与建模相应的编码技术变得难以区分。Yegenoglu 等人$^{26}$ 提出了解决此问题的一种方法。具体来说，使用了三个 AR(1)。每个 AR(1) 代表不同级别的运动活动及其对应的编码技术。特定编码器$^{26}$ 的编码技术为：(a) 低活动的帧间差分脉冲编码调制（DPCM），(b) 中等活动的帧间运动补偿 DPCM，以及 (c) 高活动帧的帧内技术。因此，可以合理地认为单源过程在每个帧时刻处于三种状态之一（每种编码级别选择对应一种状态）。因此，源可以由一个底层概率转移矩阵建模，该矩阵控制过程在帧与下一帧之间在这三种状态间的演化。然后，每个状态可以建模为单独的 AR 过程，以捕捉与前一帧的相关性。

各编码级别下每个 AR(1) 模型的参数是通过将 AR(1) 过程拟合到经验数据比特率直方图中可识别的三个峰值来确定的。因此，寻找模型参数的过程必然复杂，它涉及使用 Viterbi 算法进行统计判别分析，以确定经验每帧比特率的类别成员。类别成员还用于从经验数据中推导模型三种状态之间的转移概率。尽管确定其参数存在复杂性，但 Yegenoglu 等人$^{28}$ 提出的模型通过基本上分别建模编解码器中存在的每个单独编码技术，然后通过转移矩阵将它们组合起来，解决了建模运动分类编解码器的问题。这种对编码过程“微”行为的建模，对于运动分类编解码器而言，比将整个编码器视为“黑盒”的模型更准确。

### 5.8. 捕获自相关

所提出的自回归模型固有的问题是，它们没有提供一种系统的方法来准确近似边际比特率分布和特定的自相关结构。同时，提取必要的系数



可能并非一件轻而易举的事情，尤其是在涉及复杂的运动分类技术时。自回归移动平均 (ARMA) 视频流量模型已由 Grünenfelder 等人[28] 提出，它们提供了一种系统的方法来生成模型，该模型能够准确捕获测量数据的自相关性，但代价是无法准确捕获边际比特率分布。因此，尽管已证明 ARMA 模型对帧内编码[28]可能是准确的，但由于此类编码器表现出的非正态比特率分布，其在运动分类编码中的适用性有限。值得注意的是，所提出的 ARMA 模型的结构使其能够捕获重相关现象。

相关性（也称为伪周期性）存在于保持空间相关性的编码视频组件的统计分析中。也就是说，通过观察后续帧之间同一图像区域的切片（水平段），可以轻易确定它们由于在图像区域中的位置（即空间相关性）而产生相关的流量负载。因此，就切片统计而言，可以观察到与每帧编码切片数量相等的周期的伪周期性自相关（重相关）。切片级自相关函数的结果形状类似于指数衰减的周期函数[24]。

ARMA 视频源模型是由三个基本级联而成的过程。第一级是由零均值单位方差白噪声序列驱动的移动平均（MA）过程。第一级的输出馈送到 AR 过程，该过程通过衰减因子 α 将序列叠加到自身上，并且滞后 m 等于序列所需的重相关周期。最后，第二级的输出馈送到零均值非线性（ZMNL），它对随机序列（到目前为止该序列是有色 N(0,1) 过程）进行缩放和平移，以达到所需的均值和方差，同时确保输出序列的值严格为正。推导 ARMA 模型的参数涉及建模过程的均值和方差，以及从滞后 -m 到 +m 的自相关。经验数据的均值和方差通过 ZMNL 级引入。模型 MA 级参数的计算基于功率谱密度，该谱密度可通过对经验数据序列应用 FFT 获得。

变换-扩展-缩放 (TES) 技术为同时拟合大量边际分布和自相关结构的问题提供了更好的解答，该技术由 Melamed 提出，随后应用于视频源[29,30]。在最简单的形式中，TES 可以描述为一种在均匀随机变量中引入自相关的伪随机均匀变量生成技术。随后将反演技术应用于均匀随机变量，以生成符合任意边际分布（即可以使用反演方法的分布）的随机变量。因此，TES 大大简化了将模型拟合到边际比特率分布的任务。

指导 TES 均匀随机变量生成的参数（在 TES 最简单形式中为两个参数）的选择必须使得测量序列的自相关能够以较好的精度被 TES 序列近似。通常，起点（尽管不充分）是将模型的滞后-1 自相关与测量的滞后-1 自相关匹配。随后，根据 TES 模型在给定参数值下能多准确地模拟所需自相关，遵循一种试错过程，直到找到最佳参数设置。然而，TES 的一个微妙特性是，对基本思想稍作修改，就可以推导出表现出特定自相关特征（例如重相关）的 TES 变体。例如，Lazar 等人[30] 演示了，通过使用 TES 变体，可以对帧内离散余弦变换 (DCT) 编码器的帧级和切片级统计（各使用不同参数）进行建模，其中 TES 模型可以模拟切片级统计中观察到的重相关行为。

### 5.9. 比特率量化

所提出的 AR、TES 和 ARMA 模型目前仅用于生成合成流量，而不用于复用器的排队分析。此外，它们都构成帧级或切片级模型，而不是小元级模型。也就是说，它们描述帧或切片期间的总到达量，而不是单个小元的到达量。因此，尽管小元级负载波动会影响统计复用性能，但帧（或切片）周期内的传输问题仍未得到解决。因此，取决于什么构成突发（一个切片或一个帧的数据量），到达过程的特征可能会截然不同。例如，如果突发是按切片逐个形成的，则生成的流量中会出现表观的自相关伪周期性，而按帧逐个聚合流量到突发则倾向于抵消任何此类伪周期性行为[30]。此外，缺乏描述帧周期内小元间到达过程形式的特定模型，限制了可使用的排队分析技术的数量。因此，分析视频源统计复用器最流行的方法是使用对小元级动态不敏感的流体流模型。最后，关于什么是帧周期内到达的准确描述的结论性答案，可能将在不久的将来得到解答，这将取决于视频编码硬件/软件系统的发展。

从所提出的源模型开发排队模型的复杂性部分在于，所有这些模型都生成可以取无限集合中任何值的比特率。通过将比特率量化为基本比特率 \(\lambda_q\)（量化步长）的倍数，并生成将源活动描述为量化过程的源模型，避免了这种复杂性。Maglaris 等人[22] 提出了一种量化连续时间马尔可夫链模型，并由 Sen 等人[31] 改进。构建了一个与 Stern 早期关于开/关源的工作[5] 类似的底层相位过程，其中状态数为 \(M+1\)，表示从 0 到 \(M\) 倍比特率量化步长的比特率。相同的量化方案既适用于单个源，也适用于 \(N\) 个此类源的叠加。因此，尽管生成的 MC 具有二项分布的稳态分布，这不能代表单个源的比特率分布，但可以认为它对大量同源源的叠加描述在渐近意义上是准确的。例如，即使对于运动分类编码器[28]，多个同源叠加源的比特率分布也趋向于正态分布。尽管如此，该模型的自协方差仍然是快速衰减的指数形式：

\(C_\lambda(\tau) = C'_\lambda(0)e^{-(\alpha+\beta)\tau} = C_\lambda(0)e^{-\omega\tau}\) (5.11)

其中 \(\alpha\) 和 \(\beta\) 通过将测量数据的均值和方差与模型的均值和方差匹配来推导，模型的均值和方差分别由以下给出：

E(\lambda) = M\lambda_q p \quad C_s(0) = M\lambda_q^2 p(1-p) \quad (5.12)

其中 M 固定为能获得足够精度的值，且 \( p = \frac{\alpha}{\alpha+\beta} \)。事实上，通常更倾向于将 \(\lambda_q\) 也视为未知参数，并引入另一个方程，即 \(\omega = \alpha + \beta\)，其中 \(\omega\) 是模型自相关的指数衰减率，并与测量自相关的衰减率匹配。请注意，p 可以被视为开/关源处于开启状态的概率。然后可以利用这一观察将生成的模型描述为 M 个开/关微源的叠加，其中每个微过程在开启时以强度 \(\lambda_q\) 生成到达。因此，统计复用器性能可以使用 UAS 近似[14] 来处理，从而提供复用器队列长度分布的生存函数[22]。

量化 MC 中转换率的结构不允许从表示低到达率（即低场景活动）的状态直接转换到表示非常高到达率（即高场景活动）的状态。对该模型的一种改进是考虑一种替代的二维 MC[31]，其中一个维度上的转换遵循“小步”，而沿另一个维度的转换遵循“大步”。然而，与一维 MC 的情况相同的缺点仍然存在，即快速指数衰减的自相关。此外，必须注意的是，连续时间 MC 的状态转换并非由视频源流中的任何特定事件（如帧时刻等）驱动，而是简单地选择为指数分布，以便于统计复用器性能的解析推导。

比特率量化的另一种替代方案以及构建底层马尔可夫过程的不同方法是离散 AR (DAR) 模型[23]。该模型能够捕获负二项分布（Gamma 的离散时间等效）边际分布以及帧比特率的滞后-1 自相关。因此，帧周期内 k 个小元到达的概率由以下给出：

f_k = \binom{k+r-1}{k} p^r (1-p)^k \quad (5.13)

其中 p 和 r 可以通过匹配负二项分布的均值和方差直接推导





二项分布。该模型的基础是一个底层离散时间马尔可夫链，用于确定每帧产生的小元数量。其转移矩阵 \( P \) 构造如下：

\( P = \rho I + (1 - \rho)Q \) (5.14)

其中 \(\rho\) 为滞后-1自相关性，\( I \) 为单位矩阵，\( Q \) 为一个转移矩阵，其每一行形式为 \( (f_0, f_1, \dots, f_K, F_K) \)，其中 \( f_i \) 为每帧时段产生 \( i \) 个小元的边缘概率，\( F_K \) 对应于大于 \( K \) 的样本的二项分布尾部（\( F_K = \Sigma_{k>K} f_k \)）。请注意，关于测得滞后-1自相关性的信息是通过 \( \rho \) 引入的。因此，DAR(1) 模型仅需从测量数据中推导三个参数。此外，当 \( K \) 较大时，可通过将落在量化步长内的状态分组，并相应地对实际流量测量值进行分组，来减小数组的大小。与量化速率连续时间马尔可夫模型 22 相比，DAR(1) 模型在捕捉边缘比特率分布和滞后-1自相关性方面更为准确。然而，由于其转移矩阵的特殊构造，DAR(1) 模型的短期行为表现为倾向于保持在相同状态（每帧相同到达数）中，持续帧数服从参数为 \( \rho \) 的几何分布。当多个 DAR(1) 源叠加时，这一局限性的影响不那么明显。尽管如此，关于 DAR(1) 的重要结果是，它属于马尔可夫过程的一般类别，对于该类过程，统计复用中队列长度过程尾部的界限是已知的 20，因此，其等效带宽也可以计算。

### 5.10. LONG RANGE DEPENDENCE

本章迄今介绍的模型的特征是自相关性随滞后增大而衰减，对于非常大的滞后趋于零。多年来，这种自相关性减小一直是一个可接受的建模假设。然而，来自以太网局域网流量研究 3 的相反证据严重挑战了此类假设。后续研究采用与 Leland 等人 3 使用的类似统计检验，验证了长程相关性（LRD）的存在，并甚至将其扩展到视频流量的情况 1。LRD 通过自相关性即使在非常大的滞后下仍然持续存在来表现其存在，或者更正式地说，它表现出不可求和的自相关性（即，对于滞后 \(k\) 处的自相关性 \(r(k)\)，\(\sum_k r(k) = \infty\)）。因此，所有具有指数衰减自相关性的模型都无法准确表示此类过程。此外，到达的 IDC 单调增加，不会像马尔可夫模型那样稳定到一个固定值。

建模 LRD 流量的一种方法是使用自相似过程。自相似过程表现出的自相关性按照双曲函数衰减，即形式为：

\(r(k) \sim L(k)k^{-\gamma}\) (5.15)

其中 \(k\) 为滞后，\(L(k)\) 是无穷远处的慢变函数（可视为常数），且 \(0 < \gamma < 1\)。确实，方程 (5.15) 的自相关性是不可求和的。此外，在自相似过程中，相同的自相关结构在精确或渐近意义上持续存在，即使时间序列（每间隔的到达数）通过从每 \(m\) 个非重叠样本的均值中生成一个样本进行聚合。自相似模型提供的便利在于，其在所有时间尺度上的行为由单一参数 \(H\) 控制，该参数称为赫斯特参数，定义为 \(H = 1 - \gamma/2\)，其中 \(1/2 < H < 1\)。

针对各种网络设置和流量源识别自相似性，以及隔离观测过程的潜在非平稳行为可能被错误地视为自相似性的情况，仍有持续的研究。然而，通过自相似过程建模 LRD 这一独立任务本身已引起研究人员的兴趣。为此，一个流行的模型是分数高斯噪声（FGN），它由流量的测量均值、方差和 \(H\) 参数参数化。另一个（渐近）自相似模型是分数自回归积分移动平均（F-ARIMA）过程。事实上，可以使用有限差分技术构建一个仅取决于 \(H\) 值（\(d = H - 1/2\)）并捕获到达序列 LRD 的 ARIMA(0,d,0) 过程。为了同时捕获特定的重尾边缘分布，Garrett 和 Willinger 提出了一种类似于 TES 的过程。本质上，ARIMA(0,d,0) 产生的到达过程具有零均值正态边缘分布，随后将其转换为重尾分布，例如伽马分布和帕累托分布的组合。

自相似性的直接含义是，关于马尔可夫过程队列长度分布尾部的结果以及相关等效带宽的结果无法应用。特别是，已知马尔可夫模型中存在的队列长度尾部的指数渐近行为在自相似过程中不存在。确实，压倒性的仿真证据和初步分析结果表明，在假设马尔可夫流量的前提下进行的缓冲区维度设计对于 LRD 流量是不足的。事实上，最近的结果，例如 Norros 32 的结果，表明队列长度过程的尾部在渐近上与韦布尔分布一致，即：

\(G(x) \sim e^{-cx^{2(1-H)}} \quad (5.16)\)

其中 \(H\) 为赫斯特参数，\(c\) 为依赖于 \(H\) 的常数。因此，显然缓冲区大小的有效性受到严重限制，因为它被提升到 2(1 - H) <= 1 的幂次。对于较大的 \(H\) 值，缓冲区的有效性实际上已降低。此外，G(x) 对 \(H\) 的值非常敏感，由于对 \(H\) 的准确估计本身就是一个研究问题，上述公式对工程目的的益处有限。尽管如此，它仍为使用马尔可夫模型设计的复用器的丢失行为问题提供了洞察。此类复用器在面对自相似流量时，将产生更明显的丢失，并伴随无界方差，从而导致实时连接不可接受的抖动。

人们可能会预期，在引入自相似流量模型后，对 ON/OFF 模型的兴趣将会停止，因为它们无法捕获多个时间尺度上的突发性。然而，Willinger 等人最近的一项研究 33 发现，通过考虑具有无限方差的 ON 和 OFF 分布，可以扩展 ON/OFF 过程的概念，从而表现出所谓的诺亚效应。已证明，此类 ON/OFF 源的聚合会产生自相似流量。分析观察也发现与实验结果一致。在实验结果中，源到目的地的活动可以由具有无限方差的 ON/OFF 过程充分建模。在数据流量中决定什么是 ON 期、什么是 OFF 期，是一个选择时间阈值 \(t\) 的问题，其中间隔小于 \(t\) 的到达属于 ON 突发，间隔大于 \(t\) 的到达定义它们之间的 OFF 期。选择时间阈值的完全相同问题最初由 Jain 和 Routhier 34 在 *数据包列车* 的定义中提出。然而，最近对源到目的地流量的 33 分析中令人印象深刻的结论是，诺亚效应对 \(t\) 阈值的选择具有 *稳健*，因此，可以在广泛的时间尺度范围内决定 ON 和 OFF 期的划分（即，避免退化情况，例如每个数据包都是一个 ON 期且每个包间间隔是一个 OFF 期，或所有数据包形成一个单一 ON 期的情况）。

### 5.11. CONCLUSIONS

目前，自相似流量模型是否可以被视为所有类型流量源的“通用”模型仍是一个开放问题。即使解决了关于局域网和广域网中测量流量平稳性的问题，仍然是一个事实，即观察到的自相似性包括协议（主要是 TCP）流量控制的影响。因此，它既代表了源行为（就流量生成而言）的综合效应，也代表了协议行为（就流量控制和适应拥塞而言）的综合效应。TCP 是一个明确的例子，其中试图确保有效利用网络资源的机制也受时间变化行为的影响，即通过调整传输窗口大小。因此，不得忽视这样一个事实：局域网和广域网中的自相似性是在 *宏观* 尺度上观察到的行为，而 *微观* 尺度上单个连接的行为起着重要作用。同样，目前无法隔离单个连接对聚合流量自相似性（例如，对 \(H\) 值）的影响。

此外，虽然自相似模型受流量 LRD 组件的激励，但不应将其视为到达过程中唯一重要的组成部分。即，短程依赖（SRD）在复用器性能中仍起作用，并且可以由现有的马尔可夫模型建模。在什么条件下 SRD 组件比 LRD 组件更重要，以及针对哪些性能指标，尚不清楚。因此，即使 LRD 组件导致偶尔丢失，SRD 可能在延迟分布中起更重要的作用。在实时流量中，其中一个



延迟单元等同于丢失单元，SRD行为可能比LRD行为产生更重要的影响。事实上，由于LRD效应造成的损失甚至可能因编码方案而难以察觉。因此，马尔可夫模型以及一般捕获SRD的模型的价值并未因自相似模型的引入而受损。除非有确凿的统计证据支持其适用性，否则不鼓励其应用。因此，一个开放的研究领域是将SRD和LRD组件结合到源模型中，并理解它们对统计复用器性能指标的综合影响。

还必须强调，关于编码视频的自相似性结果在连续媒体流量的多播分发背景下非常重要。如果，如趋势所示，多播编码视频的数量大幅增加，则必须投入额外精力来表征，并可能控制此类视频流量源。此外，通过万维网（WWW）的网络服务普及，在计算机网络的使用中形成了一种新趋势，即短寿命TCP连接正在成为主导的流量类别，其对复用器瞬态行为的影响必须得到研究，并与呼叫接入和带宽分配技术相关联。

总而言之，有趣的是观察到，近十年前网络性能文献主要由泊松模型主导。由于构建具有足够带宽以支持多媒体流量的网络的新动机，该领域重新获得了显著动力。这种兴趣不仅基于流量源的多样性，还基于影响感知网络性能的各种性能结果。例如，描述实时流量中的抖动分量和ATM网络中极小的单元丢失比的需求，一方面促使人们推导准确的队列长度分布，另一方面促使人们理解大缓冲区复用器中损失的渐近行为。因此，已开发出众多模型，但其中大多数依赖于底层的ON/OFF源活动结构。新的挑战是将自相似模型的结果与“传统”模型结合起来，在统一的SRD+LRD性能分析技术的背景下进行。

### REFERENCES

- 1. M. W. GARRETT 和 W. WILLINGER, “自相似VBR视频流量的分析、建模与生成”, 载于 ACM SIGCOMM ’94 会议论文集, (伦敦, 英国, 1994年8月), 第 269–280 页.
- 2. W. E. LELAND, M. S. TAQQU, W. WILLINGER 和 D. V. WILSON, “以太网流量的自相似性（扩展版）”, IEEE/ACM 网络事务汇刊, 2, 1, 第 1–15 页 (1994年2月).
- 3. R. GUSELLA, “利用离散度指数表征到达过程的可变性”, IEEE 通信选区杂志, 9, 2, 第 203-212 页 (1991年2月).
- 4. P. T. BRADY, “双向对话中开-关语音模式生成模型”, 贝尔系统技术期刊, 48, 第 2445-2472 页 (1969年9月).
- 5. T. E. STERN, “分组语音排队分析”, 载于 IEEE GLOBECOM ’83 会议论文集, (圣地亚哥, 加利福尼亚, 1983年12月), 第 71–76 页.
- 6. J. N. DAIGLE 和 J. D. LANGFORD, “分组语音通信系统分析模型”, IEEE 通信选区杂志, 4, 6, 第 847-855 页 (1986年9月).
- 7. M. NEUTS, 随机模型中的矩阵几何解：一种算法方法, (约翰斯·霍普金斯大学出版社, 巴尔的摩, 马里兰, 1981).
- 8. H. HEFFES 和 D. LUCANTONI, “分组语音和数据流量及相关统计复用器性能的马尔可夫调制表征”, IEEE 通信选区杂志, SAC-4, 6, 第 856-868 页 (1986年9月).
- 9. R. NAGARAJAN, J. F. KUROSE 和 D. TOWSLEY, “有限缓冲语音复用器中分组丢失计算的近似技术”, IEEE 通信选区杂志, 9, 3, 第 368-377 页 (1991年4月).
- 10. C. BLONDIA, “N/G/1 有限容量排队系统”, 统计学报 – 随机模型, 5, 2, 第 273–294 页 (1989).
- 11. W. FISCHER 和 K. MEIER-HELLSTERN, “马尔可夫调制泊松过程（MMPP）手册”, 性能评估, 18, 2, 第 149–171 页 (1993).
- 12. D. M. LUCANTONI, “批量马尔可夫到达过程单服务器排队系统的新结果”, 统计学报 – 随机模型, 7, 1, 第 1–46 页 (1991).
- 13. H. SAITO, “N/G/1 排队系统的离开过程”, 性能评估, 11, 4, 第 241–251 页 (1990).
- 14. D. ANICK, D. MITRA 和 M. M. SONDHI, “多源数据处理系统的随机理论”, 贝尔系统技术期刊, 61, 8, 第 1871–1894 页 (1982年10月).
- 15. R. C. F. TUCKER, “有限延迟分组语音复用器分析的精确方法”, IEEE 通信事务汇刊, 36, 4, 第 479–483 页 (1988年4月).
- 16. H. KRÖNER, M. EBERSPÄCHER, T. H. THEIMER, P. J. KÜHN 和 U. BRIEM, “ATM 网络中端到端延迟的近似分析”, 载于 IEEE INFOCOM ’92 会议论文集, (佛罗伦萨, 意大利, 1992年5月), 第 978–986 页.
- 17. H. KOBAYASHI, “宽带 ISDN 的性能问题 第一部分：流量表征与统计复用”, 载于 ICCC’90 会议论文集, (新德里, 印度, 1990年11月), 第 349–355 页.
- 18. Q. REN 和 H. KOBAYASHI, “统计复用中缓冲区行为的瞬态解”, 性能评估, 23, 1, 第 65–87 页 (1995).
- 19. R. GUÉRIN, H. AHMADI 和 M. NAGHSHINEH, “等效容量及其在高速网络带宽分配中的应用”, IEEE 通信选区杂志, 9, 7, 第 968–981 页 (1991年9月).
- 20. A. I. ELWALID 和 D. MITRA, “一般马尔可夫流量源的有效带宽及高速网络接入控制”, IEEE/ACM 网络事务汇刊, 1, 3, 第 329–343 页 (1993年6月).
- 21. Z. ZHANG 和 A. S. ACAMPORA, “ATM 网络中异构源的等效带宽”, 载于 IEEE ICC ’94 (SUPERCOMM/ICC) 会议论文集, (新奥尔良, 路易斯安那, 1994年5月), 第 1025–1031 页.
- 22. B. MAGLARIS, D. ANASTASSIOU, P. SEN, G. KARLSSON 和 J. D. ROBBINS, “分组视频通信中统计复用的性能模型”, IEEE 通信事务汇刊, 36, 7, 第 834–844 页 (1988年7月).
- 23. D. P. HEYMAN, A. TABATABAI 和 T. V. LAKSHMAN, “ATM 网络中视频会议流量的统计分析与仿真研究”, IEEE 视频技术电路与系统事务汇刊, 2, 1, 第 49–59 页 (1992年3月).
- 24. P. PANCHA 和 M. EL ZARKI, “可变比特率视频传输的 MPEG 编码”, IEEE 通信, 32, 5, 第 54–66 页 (1994年5月).
- 25. W. VERBIEST 和 L. PINNOO, “异步传输模式网络的可变速率视频编解码器”, IEEE 通信选区杂志, 7, 5, 第 761–770 页 (1989年6月).
- 26. F. YEGENOGLU, B. JABBARI 和 Y.-Q. ZHANG, “可变比特率视频的运动分类自回归建模”, IEEE 视频技术电路与系统事务汇刊, 3, 1, 第 42–53 页 (1993).
- 27. G. RAMAMURTHY 和 B. SENGUPTA, “可变比特率视频复用器的建模与分析”, 载于 IEEE INFOCOM ’92 会议论文集, (佛罗伦萨, 意大利, 1992年5月), 第 817–823 页.
- 28. R. GRÜNFELDER, J. P. COSMAS, S. MANTHORPE 和 A. ODINMA-OKAFOR, “视频编解码器作为自回归移动平均过程的表征及相关排队系统性能”, IEEE 通信选区杂志, 9, 3, 第 284–293 页 (1991年4月).
- 29. D. S. LEE, B. MELAMED, A. R. REIBMAN 和 B. SENGUPTA, “视频复用器分析的 TES 建模”, 性能



评估，16，1-3，第 21-34 页（1992 年 11 月）。

- 30. A. A. LAZAR, G. PACIFICI 和 D. E. PENDARAKIS，“用于实时调度的视频源建模”，载于 IEEE GLOBECOM ’93 会议论文集，（1993 年 12 月），第 835-839 页。

- 31. P. SEN, B. MAGLARIS, N. RIKLI 和 D. ANASTASSIOU，“可变比特率视频源中的分组交换模型”，IEEE 通信选区杂志，7，5，第 865-869 页，1989 年 6 月。

- 32. I. NORROS，“具有自相似输入的存储模型”，排队系统理论与应用，16，3-4，第 387-396 页，1994 年。

- 33. W. WILLINGER, M. S. TAQQU, R. SHERMAN 和 D. V. WILSON，“通过高变异性实现自相似性：以太网 LAN 流量在源级的统计分析”，载于 ACM SIGCOMM ’95 会议论文集，（剑桥，马萨诸塞州，1995 年 8 月），第 100-113 页。

- 34. R. JAIN 和 S. A. ROUTHIER，“分组列车：计算机网络流量的测量与新模型”，IEEE 通信选区杂志，SAC-4，6，第 986-995 页（1986 年 9 月）。

## 第 6 章
高速通信网络中延迟估计与保证程序
Sridhar Seshadri 和 Vijay Srinivasan

### 6.1. 引言

新兴的高速宽带网络，例如基于异步传输模式（ATM）的网络，将承载包括视频、语音和数据在内的各种流量。使用这些网络的客户期望对其所接收服务的多个方面提供保证。服务质量指标包括交付分组的平均时间和最大时间、分组间交付时间的变化以及分组丢失。对客户的保证可以通过两种方式之一提供：(i) 可以对这些质量措施中的每一项给出硬保证，例如最大延迟不超过 200 ms；(ii) 可以以类似的方式作出软保证，例如规定延迟超过 200 ms 的概率将小于 10^-5。无论哪种情况，此类保证都需要在每次客户请求新连接时实时决定和给出。此外，此类服务保证必须构建到定价方案中，该方案结合其他因素（例如客户的实际使用情况和服务提供商提供的性能）。

确定可行保证集的问题已引起广泛关注。本文的重点是延迟保证。

包含延迟界限结果的许多论文包括 [8-10,15-20,22,30-32,41-44]。这些论文列表中引用了更多参考文献，该列表绝不打算以任何方式完整。关于单类开放排队网络的相关工作已在 [6,33] 中报道，多类开放排队网络的稳定性则在 [13,36] 中。

建立硬延迟保证的许多方法都遵循 Cruz^8,9 的开创性工作。我们首先试图在不使用任何技术论证的情况下，阐明用于获得界限的方法，因此，以下是对多类网络中稳定性和延迟问题的直观理解。确定延迟界限有两个主要方面：描述流量，以及指定网络中每个节点的调度规则。流量模型通常包括突发性的界限，以及源生成流量的平均速率和最大速率的规范。调度规则确定哪个分组（或连接）接下来获得服务以及服务多长时间。当缓冲区填满时，这些规则还需要与分组丢弃规则相结合。上述许多论文提供的关键见解，以及令人惊讶的是，即使在 Seshadri 和 Harche^36（参见第 6.2 节）所示的带有更新到达的随机环境中也是如此，即网络将保持稳定，只要每个连接以某种方式获得公平的服务份额。直观地讲，服务器公共享下的稳定性可以解释如下：如果服务器执行首行处理器共享，那么利用单类开放排队网络的结果，多类网络的稳定性将随之而来。那么，什么阻碍了服务器的公共享呢？实践中的问题示例包括来自单个会话的长突发阻塞服务器、会话囤积服务积分并利用它们处理长突发、分组长度随时间增长，以及服务器在选择服务下一个分组时不考虑过去完成的工作。此列表不包括行为不当的客户的示例，这些客户偏离其合同流量模式。鉴于网络用户将（至少从长远来看）遵守其流量合同中声称的平均速率（可以通过诸如漏桶之类的流量监管器来确保），服务器（们）的“公平”共享可以通过以下方式确保：(i) 仅当该会话的分组存在于队列中时，才向会话授予获得服务的积分；(ii) 确保满足每个会话所需的长期平均利用率；(iii) 使用工作守恒（即，只要队列中存在分组就执行工作）；以及 (iv) 假设分组长度存在上限。文献中已提出几种调度规则，这些规则包含了其中一些或全部元素，例如帧策略^18,19、VirtualClock^43、加权公平排队^1,41,32,33、速率控制调度器^1,7,44、公平处理器共享^36（FPS），以及最近基于 Cruz^11 给出的服务曲线统一概念的“规则推断”。

然而，尽管有这些理论结果，在实践中仍在提出确定网络延迟的非常简单的方法。这些方法要么假设分组始终遇到满缓冲区，从而在每个跳点都遭受最大延迟，要么对每个跳点处经历的延迟的独立性做出假设，并卷积（相加）延迟分布的尾部。在卷积分布时，[1] 中使用了正态性假设。选择简单方法的两个原因是：(i) 虽然可以使用文献中提出的方案计算延迟保证，但所需信息以及确定最佳延迟值所需的计算并不十分适合实时应用；(ii) 保证延迟所需的缓冲区管理系统以及调度算法通常太复杂，无法在实时中实现。第三个原因是，在许多情况下，保证将不得不取决于其他会话的流量参数。这些参数会随时间变化。第四个原因是，使用文献中提出的大多数方法，很难获得可靠的统计（或软保证）。

如 Keshav^27 所述，实现公平排队或类似算法的很大困难源于与交换机中可同时活动的大量虚拟连接相关的开销（例如队列维护）。处理此问题的一种方法是，为调度目的将连接组或束视为一个单位。鉴于这种连接聚合，我们的目标是确定延迟估计程序：

- 可以使用最少的网络信息在实时中实现，以及
- 基于对缓冲区管理和分组调度造成最小负担的调度政策。

我们基于以下假设描述了初步调查：单个连接被分组（或捆绑）到几个不同的类中，并分别在几个不同的有限缓冲区或一个公共缓冲区中进行管理。标准组织目前正在基于此类方案考虑服务，详情可见草案规范^6,47。我们将调查限于获得统计延迟保证。本研究的目标是提出可在高速网络中实时实现的实用缓冲区管理和调度政策。在下一节中，我们为通信网络开发延迟界限。在最后一节中，我们概述了这些界限在实践中的应用方法。

### 6.2. FPS 方案的描述与分析

有几种技术可用于近似各种排队系统中的平均延迟。另一方面，除了少数例外，例如可逆网络^28、电信网络^9,9 和单阶段排队系统^41，排队网络中界限或延迟精确值的闭式表达式不可用。在本节中，我们首先使用 Kingman^28 的经典技术，在 GI/G/1 排队中获得平均延迟的上界，以在假设每个交换机具有无限缓冲区容量、所有交换机上的独立同分布（i.i.d.）到达时间和独立同分布服务时间的前提下，为串联系统中的平均延迟提供界限。这些界限随后在推论 6.2.1 中专门用于 ATM 环境。

然后，我们定义了一种称为公平处理器共享（FPS）的调度规则，它模仿首行处理器共享调度规则。我们通过将其与单类先到先服务（FCFS）队列中完成的工作进行比较，构建了使用 FPS 规则的多类单阶段单服务器系统中完成工作的样本路径不等式。该不等式应用于建立 ATM 网络中平均延迟的界限（参见推论 6.2.3）。我们还指示了该技术如何扩展以获得延迟的二阶矩。

排队系统中平均延迟的当前可用界限分为两类，即单阶段系统的界限和网络的界限。Wolff^41 的书包含了一些单阶段系统的界限。对于网络环境中的结果，我们请读者参阅 Harrison 和 Nguyen^25 以及 Dai^12 提供的出色综述。





下面我们简要讨论MONQ的结果。已有若干负面结果表明，在给定的调度规则下，MONQ不一定稳定^1,2,13,36,40。在大多数这些论文中，到达过程和服务过程不是随机的，这使得不稳定现象更加令人惊讶。Dai^12的最新工作利用流体极限将Harris递归与排队网络的稳定性联系起来。在本文中，Dai表明多类前馈网络（以及其他系统）是稳定的。我们推测，使用本文提出的调度规则，可以放弃前馈假设，并且仍可证明MONQ是稳定的。

Cruz^8,9 展示了如何在分组交换网络的背景下计算延迟。Cruz使用的思想对若干其他处理分组交换网络中延迟的著作具有开创性意义^4,5,31,32,33。在所有这些论文中，网络的到达过程被假设为确定性的。据我们所知，Cruz的思想未被用于构建延迟边界的封闭形式表达式，无论是对串联系统还是MONQ，当网络的到达过程为更新类型时。最近，Zhang, Towsley 和 Kurose^45 在广义处理器共享规则（由 Parekh^31 引入）下使用了在 Yaron and Sidi^42 中引入的指数有限突发性（E.B.B.）过程模型，得到了延迟的边界。关于MONQ稳定性的另一条研究路线可以追溯到 Perkins and Kumar^34 的工作。从这篇论文开始，若干调度规则在MONQ中被研究其稳定性^29,30。在这些论文中，稳定性是通过样本路径构造和递归关系建立的。我们在第6.2.3节中用于获得样本路径不等式的方法类似。

我们的证明技术使用了文献中如下的思想。Chang and Thomas^6 通过缩放服务时间的方法证明了开放Jackson网络的稳定性。我们在第6.2.1节中使用该思想，以获得由单服务器队列组成的串联排队系统中平均延迟的边界。Parekh^31 提出了一种称为广义处理器共享（Generalized Processor Sharing, GPS）的调度规则，并指出在某些条件下，GPS与Demers, Keshav and Shenker^15 提出的公平排队规则相同。Parekh 使用GPS来计算任意拓扑网络中平均延迟的上界，假设到达过程为确定性^32,33。Parekh工作中的到达过程分别由最大突发量和交通流的长期平均速率来表征，如在Cruz^8中定义。上界^8,9,31,32,33的一个关键方面是，可以展示一种到达模式，使得最大队列长度和延迟的最坏情况边界实际上被实现（另见第6.2节中Corollary 6.2.1之后的注释）。与GPS相关的后续工作，这些工作对系统中延迟和数据包数量提供了紧边界，包括Georgiadis et al^16,17的工作。我们在第6.2.2节中定义了一种称为公平处理器共享（Fair Processor Sharing, FPS）的规则，以将第6.2.1节中为单服务器队列推导的边界扩展到MONQ。FPS规则与GPS相似，但也在两个方面有所不同：FPS是非预见性的，而GPS需要系统中数据包的服务时间信息，并且与GPS相比，FPS实现所需的工作量更少。

#### 6.2.1. 串联系统中延迟的边界

在本节中，我们建立了交换机串联系统中平均延迟的上界，以及当服务时间对所有数据包均为确定性且相等时，延迟前两个矩的上界。

我们考虑K个串联的交换机。外部到达到达第一个交换机。所有交换机都有无限的等待空间。数据包在第i个交换机（i = 1, 2, ..., K - 1）按先到先服务（First Come First Served, FCFS）顺序服务后，立即进入下一个交换机（i + 1）。在第K个交换机被服务后，数据包离开系统。我们为串联系统定义如下内容：

- K = 串联系统中的交换机数量（使用FCFS调度规则）
- \(\{S_n^k, n = 1, 2, ...\}\) 是交换机 \(k\) 上的独立同分布服务时间序列，其中 \(S_n^k\) 是在第 \(k\) 个交换机上被服务的第 \(n\) 个数据包的服务时间。我们假设 \(E[(S_1^k)^2] < \infty\)，\(k = 1, 2, ..., K\)，并将 \(S^k\) 的变异系数的平方记为 \(c_S^k^2\)，\(k = 1, 2, ..., K\)。
- \(\{T_n, n = 1, 2, 3, ...\}\) 是到达第一个交换机的数据包的独立同分布间到达时间序列，其中 \(T_n\) 是第 \(n\) 个数据包和第 \((n + 1)\) 个数据包到达之间的时间。\(E[T_1] = 1 / \lambda\)。我们假设 \(E[(T_1)^2]\) 是有限的，并将间到达时间的变异系数的平方记为 \(c_T^2\)。
- \(\rho_k = \lambda E[S_1^k]\)，\(k = 1, 2, ..., K\)，是提供给交换机 \(k\) 的负载，\(k = 1, 2, ..., K\)。我们假设所有 \(k\) 的 \(\rho_k < 1\)。
- \(W_k^n\) 和 \(D_k^n\) 分别是第 \(n\) 个数据包在第 \(k\) 个交换机花费的时间和在第 \(k\) 个交换机排队的延迟。

设置 \( W_0^k = D_0^k = 0 \) 并令
\( TS_n^k = \sum_{i=1}^n S_i^k; TS_0^k = 0, n = 1, 2, ..., k = 1, 2, ..., K, \)
\( TT_n = \sum_{i=1}^n T_i; TT_0 = 0, n = 1, 2, ..., k = 1, 2, ..., K, \)
\( B_n^k = TS_n^k - TT_n, n = 1, 2, ..., k = 1, 2, ..., K, \)
\( TW_n^k = \sum_{i=1}^n W_i^k; TW_0^k = 0, n = 1, 2, ..., k = 1, 2, ..., K, \) 和
\( TD_n^k = \sum_{i=1}^n D_i^k; TD_0^k = 0, n = 1, 2, ..., k = 1, 2, ..., K. \)

在这些定义中，\( TS_n^k \) 是交换机 \( k \) 上前 \( n \) 个服务时间的和，\( TT_n \) 是到达第一个交换机的前 \( n \) 个间到达时间的和，\( TW_n^k \) 是第 \( n \) 个数据包在前 \( k \) 个交换机花费的总时间，\( TD_n^k \) 是第 \( n \) 个数据包在前 \( k \) 个交换机经历的总延迟。我们关心的是 \( TD_n^K \)，即系统中排队的总平均延迟。Harrison^{24} 表明

\( TW_n^k = \max_{0 \le t_0 \le t_1 \le ... \le t_n = n} [(B_{t_n}^k - B_{t_{n-1}}^k) + (B_{t_{n-1}}^{k-1} - B_{t_{n-2}}^{k-1}) + ... + (B_{t_1}^1 - B_{t_0}^1)] + S_n^k \) (1)

此外，如果交换机的利用率严格小于1，则当 \( n \to \infty \) 时，随机向量 \( (TW_n^1, TW_n^2, ..., TW_n^K) \) 在分布上收敛到一个非缺陷随机向量（参见定理1，Harrison^{24}）。我们现在来处理串联系统中总延迟的上界。关系(1)可以重写为

\( D_{n+1}^k = \max_{t_{n-1} \le t \le n} [TW_{t-1}^{k-1} - TW_{t-1}^k + B_n^k - B_{t-1}^k] \)
\( = (D_n^k + S_n^k - (TW_{n+1}^{k-1} + T_n - TW_n^{k-1}))^+, \) (2)

其中，\( \left(TW_{n+1}^{k-1} + T_n - TW_n^{k-1}\right) \) 是第 \( n \) 个数据包和第 \( (n+1) \) 个数据包到达第 \( k \) 个交换机之间的间到达时间（要理解这一点，当第 \( n \) 个数据包到达时将时间设为零，那么第 \( n \) 个数据包在时间 \( TW_n^{k-1} \) 到达交换机 \( k \)，而第 \( (n+1) \) 个数据包在时间 \( TW_{n+1}^{k-1} + T_n \) 到达交换机 \( k \)）。以这种形式重写，方程(2)是单服务器队列延迟的标准Lindley递归（例如，参见Wolff^{41}）。第 \( (n+1) \) 个数据包必须至少等待时间 \( (TW_{n+1}^k - T_n) \)，即第 \( n \) 个数据包在前 \( (k-1) \) 个交换机花费的总时间减去第 \( n \) 个数据包和第 \( (n+1) \) 个数据包之间的间到达时间，然后才能在第 \( k \) 个交换机被服务。第 \( k \) 个交换机的服务时间加上 \( (TW_n^{k-1} - T_n) \) 给出了流时间 \( TW_{n+1}^k \) 的下界。

\( TW_{n+1}^k \ge TW_n^{k-1} - T_n + S_{n+1}^k. \) (3)

我们现在构建一个修改后的系统，以获得系统中平均延迟的上界。我们在新系统中用原系统对应量的上划线表示所有修改后的量。令 \(\rho_{max} = \max_{1 \le k \le K} [E[S_1^k] / E[T_1]]\)。在修改后的系统中，保留原系统的间到达时间序列，但用常数 \(a_k, k=1, 2, ..., K\) 缩放交换机 \(k\) 上的服务时间，使得

\( a_k E[S_1^k] / E[T_1] = \rho_{max} + \frac{(K-k)}{K}(1 - \rho_{max}). \) (4)

换句话说，新的服务时间为 \(\overline{S}_n^k = a_k S_n^k, n=1, 2, ...; k=1, 2, ..., K\)。我们可以看到

\( \rho_{max} + \frac{(K-1)}{K}(1 - \rho_{max}) = (K-1)/K + \rho_{max}/K < 1, \text{ if } \rho_{max} < 1. \) (5)

等式(4)和(5)表明，即使对服务时间进行了缩放，如果未缩放时的最大交换机利用率小于1，则修改后系统中的最大交换机利用率也不超过1。这反过来意味着，在假设 \(\rho_{max} < 1\) 下，该修改后系统中每个交换机排队延迟存在极限分布（参见Harrison^{24}）。可以使用Shanthikumar and Yao^{28}给出的样本路径构造来证明，与原系统相比，修改后系统中排队的总平均延迟更大。我们注意到，根据方程(4)，对于 \(k=2, 3, ..., K\)，

\( E[S_n^k - S_{n+1}^{k-1}] / E[T_1] = a_k \rho_k - a_{k-1} \rho_{k-1} = \rho_{max} + \frac{(K-k)}{K}(1 - \rho_{max}) - (\rho_{max} + \frac{(K-k+1)}{K}(1 - \rho_{max})) = -(1 - \rho_{max})/K \) (6)





$$E[S_n^1 - T_{n+1}]/E[T_1] = \rho_{max} + \frac{(K-1)}{K}(1-\rho_{max}) - 1 = -(1-\rho_{max})/K.$$
(7)

对修改后的系统应用关系式(2)和(3)（在指代修改后的系统时，如前所述使用上划线），可得

$$\overline{D}_{n+1}^k = (\overline{D}_n^k + T\overline{W}_n^{k-1} - T\overline{W}_{n+1}^{k-1} + \overline{S}_n^k - T_n)^+ \le |\overline{D}_n^k + \overline{S}_n^k - \overline{S}_{n+1}^{k-1}| \quad k=2,3,...,K,$$
(8)

$$\overline{D}_{n+1}^1 = (\overline{D}_n^1 + T\overline{W}_n^0 - T\overline{W}_{n+1}^0 + \overline{S}_n^1 - T_n)^+ \le |\overline{D}_n^1 + \overline{S}_n^1 - T_{n+1}|$$
(9)

$$\overline{D}_{n+1}^0 = 0.$$
(10)

第 $k$ 个交换机的排队延迟 $\overline{D}_n^k$ 与 $(\overline{S}_n^k - \overline{S}_{n+1}^{k-1})$ 独立，其中 $k=2,3,\dots,K$。利用这一事实，对(8)两边取平方，除以 $E[T_1]$，使用恒等式(6)和(7)，并整理后可得

$$\left(E[(\overline{D}_{n+1}^k)^2] - E[(\overline{D}_n^k)^2]\right)/E[T_1] + 2E[\overline{D}_n^k](1-\rho_{max})/K \le E\left[\overline{S}_n^k - \overline{S}_{n+1}^{k-1}\right]^2/E[T_1] \quad k=2,3,...,K.$$
(11)

同样，由于 $\overline{D}_n^1$ 与 $(\overline{S}_n^1 - T_{n+1})$ 独立，可得

$$\left(E[(\overline{D}_{n+1}^1)^2] - E[(\overline{D}_n^1)^2]\right)/E[T_1] + 2E[\overline{D}_n^1](1-\rho_{max})/K \le E\left[\overline{S}_n^1 - T_{n+1}\right]^2/E[T_1].$$
(12)

**定理 6.2.1** 给定一个具有 $K$ 个交换机且缓冲空间无限的串联系统，到第一个交换机的到达时间间隔为 i.i.d.，每个交换机的服务时间为 i.i.d.，所有服务时间和到达间隔时间分布的二阶矩有限，交换机负载 $\rho_k, k=1,2,\dots,K$ 以及最大利用率 $\rho_{max} = \max_k\{\rho_k\} < 1$，一个上界为

$$U(\rho_{max}) = K\left(2K + c_s^2 + 2(c_{s_1}^2 + \dots + c_{s_{K-1}}^2 + c_{s_K}^2)\right)/(2(1 - \rho_{max})) + \sum_{k=1}^K \rho_k.$$
(13)

其中 $c_s^2$ 和 $c_{s_k}^2, k=1, 2, \dots, K$ 分别表示到达间隔时间和服务时间的变差系数平方（scv），$1/\lambda$ 为平均到达间隔时间。

**证明** 令原系统中排队的稳态总平均延迟为 $E[TD^K]$，原系统和修改系统中第 $k$ 个交换机的稳态平均延迟分别为 $E[D^k]$ 和 $E[\overline{D}^k]$。结合不等式(11)和(12)，并利用每个交换机的排队延迟收敛到稳态分布这一事实，可写为

$$\begin{aligned} E[D^k] &\le E[\overline{D}^k] \\ &\le \lambda K(E[(S_1^k)^2] + E[(\overline{S}_{k-1}^{k-1})^2])/(2(1 - \rho_{max})), \\ &\quad k=2, 3, ..., K. \end{aligned}$$
(14)

$$E[D^1] \le E[\overline{D}^1] \le \lambda K(E[(\overline{S}_1^1)^2] + E[(T_1^2)])/(2(1 - \rho_{max})).$$
(15)

由方程(5)

$$\begin{aligned} E[(\overline{S}_1^k)^2] &= a_k^2 E[(S_1^k)^2] \\ &= \left(\rho_{max} + \frac{(K-k)}{K}(1 - \rho_{max})\right)^2 E[(T_1)^2] \\ &\le \frac{1}{\lambda^2}(1 + c_{s_k}^2). \end{aligned}$$
(16)

使用(14)、(15)和(16)，可得

$$\begin{aligned} E[TD^K] &= \sum_{k=1}^K E[D^k] \\ &\le \frac{K}{\lambda} \left( 2K + c_s^2 + 2\left(\sum_{i=1}^{K-1} c_{s_i}^2\right) + c_{s_K}^2 \right)/(2(1 - \rho_{max})). \end{aligned}$$
(17)

使用(17)和小定律（Little's law）

$$E[TN] = \lambda \left( E[TD^K] + \sum_{k=1}^K E[S_1^k] \right)$$

$$\le K \left( 2K + c_s^2 + 2 \sum_{i=1}^{K-1} c_{s_i}^2 + c_{s_K}^2 \right) / (2(1 - \rho_{max})) + \sum_{k=1}^K \rho_k.$$

**推论 6.2.1** 如果所有服务时间都是确定的，则平均分组数的上界等于 $U(\rho_{max}) = c_a^2 / ((1 - \rho_{max})) + \sum_{k=1}^K \rho_k$。延迟 $E[(TD^K)^2]$ 的二阶矩的上界由下式给出，
$$\lambda (E[TD^K]E[(s - T_i)^2] / (1 - \rho_{max}) + E[(s - T_i)^3] / (3(1 - \rho_{max}))),$$
其中 $s$ 为最大服务时间。

**证明.** 为了得到平均分组数的上界，将所有服务时间设为最大服务时间 $s$。然后根据关系式(8)，除了第一个队列外，任何队列中都没有延迟。该上界现源自Wolf [4]中给出的第一个交换机排队延迟的上界。延迟的二阶矩上界通过类似推理，并对不等式(9)两边三次方、消去并重排项后得到。

**注** 这些上界确实可以证明是紧的。例如，如果交换机 $k = 1, 2, \dots$ 的平均服务时间是非递增的，且到达间隔时间分布具有DMRL性质（参见Wolf [4]），则平均分组数的上界和下界之差小于1。当服务时间为确定性且到达过程的scv $c_a^2$ 不太大时，这些上界是紧的（与服务时间的顺序无关）。

#### 6.2.2. 公平处理器共享规则（FPS）

鉴于第6.2节介绍中提到的MONQs中的负面结果，有必要定义一个适当的调度规则，以便为多类开放排队网络建立上界。为了使这种调度规则广泛适用，我们希望该规则是非预知的、非抢占的且节省工作的。为此，在本节中，描述了一种称为公平处理器共享（FPS）的调度规则。本节将比较FPS与FCFS规则的性能。考虑一个有 $C$ 类分组到达的交换机。到达过程是任意的。每个类的服务时间序列由一组i.i.d.随机变量给出。此外，假设服务时间从下和上均一有界。所使用的记号和假设如下：

$C = \text{分组类的数量。} A_i(t) = \text{在时间 } [0, t] \text{ 内到达的 } i \text{ 类分组的数量。} \lambda_i, i = 1, 2, \dots, C, \text{ 是给定的有限严格正常数。在下一节中，这些将被解释为到达率，但对于本节，它们是受下面给定约束的任意数。} \{S_{n,i}, n = 1, 2, \dots\} \text{ 是服务时间的 i.i.d. 序列，其中 } S_{n,i} \text{ 是 } i \text{ 类第 } n \text{ 个分组的服务时间，} i = 1, 2, \dots, C. \rho_i = \lambda_i E[S_{1,i}], \rho_i > 0, i = 1, 2, \dots, C, \text{ 且 } \sum_{i=1}^C \rho_i < 1. 0 < L_i \le S_{1,i} \le U_i < \infty, i = 1, 2, \dots, C \text{ 且 } U = \max_{i=1,2,\dots,C} \{U_i\}. \theta_i = \rho_i / \rho, i = 1, 2, \dots, C. \text{ 分数 } \theta_i \text{ 被解释为必须用于服务 } i \text{ 类分组的时间比例。} D_i(\sigma, t) = \text{在使用调度规则 } \sigma \text{ 选择下一个服务哪个分组时，}[0, t] \text{ 期间离开队列的 } i \text{ 类分组的数量。} N_i(\sigma, t) = A_i(t) - D_i(\sigma, t), \text{ 是在使用调度规则 } \sigma \text{ 时，时间 } t \text{ 系统中 } i \text{ 类分组的数量。现在我们定义调度规则 FPS。令，}

$$l_i(t) = \sup\{s \ge 0 : N_i(FPS, s) = 0\} = \begin{cases} t, & \text{if } N_i(FPS, s) = 0 \text{ for some } s \in [0, t] \\ 0, & \text{otherwise} \end{cases}$$
(18)

$l_i(t)$ 的值是在时间 $t$ 之前，在FPS规则下不存在 $i$ 类分组的最后时刻。还令

$$Y_i(t) = \theta_i(t - l_i(t)), i = 1, 2, ..., C.$$
(19)

$Y_i(t)$ 可解释为在时间 $[l_i(t), t]$ 内，使用FPS规则本应用于服务 $i$ 类分组的时间比例。过程 $Y_i$ 和 $\theta_i$ 是与 Wein$^{39}$ 中定义的类似的量。定义，$W_i(\sigma, a, b) = \text{在调度规则 } \sigma \text{ 下，时间间隔 } [a, b] \text{ 内对 } i \text{ 类分组完成的工作量，} i = 1, 2, \dots, C. P(t) = \{i : N_i(FPS, t) > 0\}, \text{ 为时刻 } t \text{ 存在的分组类集合。}$





当使用 FPS 时，时间 t。所有按 t 索引的样本路径量均假设为右连续并具有左极限。

##### FPS 调度规则的定义

- (i) 如果在时间 t 完成一个分组服务，则如果队列中有等待的分组，下一服务将无延迟地启动，并且接下来被选取服务的分组将来自分组类 arg max_{i \in P(t)} Y_i(t) - W_i(FPS, H_i(t), t)。

- (ii) 同一类中的分组将按 FCFS 方式处理，并且一旦服务启动，在服务完成前不会被中断。

FPS 规则被称为工作守恒，即当有工作要做时交换机不会空闲，非预知性，且非抢占式，即分组的服务不会被中断（Wolff[4]）。在定义了 FPS 规则后，我们分析其仅针对第 1 类分组的系统离开性能。在分析性能时，我们使用第二个系统，称为 FCFS 系统。原系统称为 FPS 系统。只有第 1 类分组到达 FCFS 系统，其到达过程由 A_1(t) 给出，即第 1 类分组到达 FPS 系统的相同到达过程。FCFS 系统中第 n 个分组的服务时间将设置为 S_{1,n}/\theta_1，n = 1, 2, .... 这使得 FCFS 系统慢化了 \theta_1 倍。此外，如果 \rho_i 是各分组类带来的负载，则 FCFS 系统中的负载将为 \lambda_1 E[S_{1,1}]/\theta_1 = \rho_1 (\rho/\rho_1) = \rho，即 FPS 系统上的总负载。

##### 定理 6.2.2

给定一个 FPS 系统，具有 C 个任意分组到达过程 A_i(t)，i = 1, 2, ..., C，第 i 类分组的 i.i.d. 服务时间 (S_{i,n}, n = 1, 2, ...)，其统一上界由 U 和下界由 L_i 给出，i = 1, 2, ..., C，一组严格正数 \lambda_i，i = 1, 2, ..., C，并且系统在上述定义的 FPS 调度规则下运行。给定另一个系统（FCFS），其中只有第 1 类分组按 A_1(t) 到达。FCFS 系统中的服务时间序列由 {S_{1,n}/\theta_1, n = 1, 2, ...} 给出，其中 \theta_1 = \lambda_1 E[S_{1,1}] / (\sum_{i=1}^C \lambda_i E[S_{i,1}])。则 |D_1(FCFS, t) - D_1(FPS, t)|^+ \le CU/L_1，t \ge 0，其中 U 是所有服务时间的统一上界，L_1 是第 1 类服务时间的下界。

###### 证明

证明将分两部分给出。在第一部分中，我们将建立一个样本路径不等式，并在第二部分中使用该不等式来完成证明。为简化记号，定义

$H_i(t) = Y_i(t) - W_i(FPS, l_i(t_i(t), t), i = 1, 2, ..., C.$ (20)

$H_i(t)$ 将被视为时间 t 时对第 i 类分组所做工作的短缺，i = 1, 2, ..., C。根据 $l_i(t), Y_i$ 和 $H_i$ 的定义，每当 FPS 系统中第 i 类分组清空时，$H_i(t)$ 等于零（再生），i = 1, 2, ..., C。我们首先证明

如果 $\sum_{i=1}^C H_i(0)^+ \le CU$，则 $\sum_{i=1}^C H_i(t)^+ \le CU$，对所有 $t \ge 0$ 成立。(21)

(21) 的证明：固定 x 使得 $0 \le x \le S_{jn}$。设第 n 个第 j 类作业在时间 t 开始服务。在区间 $[t, t+x]$ 中，对于 $i \neq j$，$W_i$ 是非递增的。根据方程 (19)，$Y_i(t+x) - Y_i(t)$ 小于或等于 $x\theta_i$。因此，

$H_i(t+x) \le H_i(t) + x\theta_i, \forall i \neq j.$ (22)

由于在区间 $[t, t+x]$ 中正在对第 j 类进行工作，并且使用相同的定义，

$H_j(t+x) = H_j(t) - x(1-\theta_j).$ (23)

如果 $H_j(t) \ge x(1-\theta_j)$，则由 (22) 和 (23) 得到

$H_i(t+x)^+ \le H_i(t)^+ + x\theta_i, \forall i \neq j.$ (24)

$H_j(t+x)^+ = H_j(t) - x(1-\theta_j) = H_j(t)^+ - x(1-\theta_j).$ (25)

利用 (24)、(25) 以及 $\sum \theta_i = 1$ 这一事实，我们得到

$\sum_{i=1}^C H_i(t+x)^+ \le \sum_{i=1}^C H_i(t)^+.$ (26)

否则如果 $H_j(t) < x(1-\theta_j)$，由于调度规则 FPS 选择了服务 $H_i(t)$ 值最大的分组类，$i \in P(t)$，

$x(1-\theta_j) > H_j \ge H_i$，$i \in P(t)$ (27)

并且对于在时间 i 不存在的分组类，$l_i(t_i + x) > t$，对所有 $i \notin P(t)$ 成立 $\Rightarrow Y_i(t+x) \le x\theta_i$，对所有 $i \notin P(t)$ 成立

$\Rightarrow H_i(t+x) = Y_i(t+x) - W_i(FPS, l_i(t_i(t+x), t) \le x\theta_i$，对所有 $i \notin P(t)$ 成立。(28)

使用 (22)、(27) 和 (28) 我们得到

```
\sum_{i \in P(t), i \neq j} H_i(t+x)^+ \le \sum_{i \in P(t), i \neq j} (H_i(t)^+ + x\theta_i) \le (|P(t)| - 1)x(1 - \theta_j) + \sum_{i \in P(t), i \neq j} x\theta_i, (29)
```

```
\sum_{i \notin P(t)} H_i(t+x)^+ \le \sum_{i \notin P(t)} x\theta_i, (30)
```

其中 |A| 是集合 A 的基数。根据本例的假设，

```
H_j(t+x)^+ < x(1 - \theta_j). (31)
```

结合 (29)-(31) 我们最终得到

```
\sum_{i=1}^C H_i(t+x)^+ \le |P(t)|x(1 - \theta_j) + \sum_{i \notin P(t)} x\theta_i \le CU. (32)
```

不等式 (26) 和 (32) 完成了 (21) 的证明。可以检查证明的步骤来得出结论，(32) 中的界限不以任何方式取决于到达过程或服务时间的随机性。为了完成定理的证明，我们需要验证

```
(W_1(FCFS, 0, t) - W_1(FPS, 0, t))^+ \le CU. (33)
```

请注意，FCFS 系统中的交换机工作速度比 FPS 系统慢。因此，如果 FCFS 系统工作一个单位时间，则完成的工作将被计为 \(\theta_1\) 个单位的工作。证明不等式 (33) 将完成定理的证明，因为 (33) 表示在任何时间 t 时，对于第 1 类分组，FCFS 系统在 [0,t] 期间完成的总工作量超过 FPS 系统的最大量为 CU。

(33) 的证明：使用 \(H_1(t)\) 的定义，我们有

```
H_1(t) = \theta_1(t - l_1(t)) - W_1(FPS, l_1(t), t) \ge W_1(FCFS, l_1(t), t) - W_1(FPS, l_1(t), t), (34)
```

因为 FCFS 系统在 \([l_1(t), t]\) 期间不一定总是忙碌，并且慢化了 \(\theta_1\) 倍。不等式 (21)、(34) 和 \(l_1(t)\) 的定义意味着

```
(W_1(FCFS, l_1(t), t) - W_1(FPS, l_1(t), t))^+ \le CU (35)
```

```
N_1(FPS, l_1(t)) = 0 (36)
```

由于 \(A_1(t)\) 对两个系统相同，(36) 意味着

\(W_1(FPS, 0, l_1(t_1)) \ge W_1(FCFS, 0, l_1(t_1)).\) (37)

最后，使用 (35) 和 (37)，

\((W_1(FCFS, 0, t) - W_1(FPS, 0, t))^+ \le (W_1(FCFS, 0, l_1(t_1)) - W_1(FPS, 0, l_1(t_1)))^+ + (W_1(FCFS, l_1(t_1), t) - W_1(FPS, l_1(t_1), t))^+ \le 0 + CU = CU.\) (38)

##### 备注

- (1) 需要注意的是，定理 6.2.2 中的界限不取决于到达的随机性。FCFS 和 FPS 系统之间唯一的共同元素是单个共同到达过程 \(A_1(t)\)、共同值 \(\{S_{1,n}, n=1, 2, ...\}\) 以及参数 \(\theta_1\) 的值。

- (2) Parekh 定义了一种称为广义处理器共享（Generalized Processor Sharing, GPS）的调度规则。GPS 背后的想法是为每个类定义正数 \(\varphi_i, i=1, 2, ..., C\)。然后，如果类 \(i\) 在区间 \([t_1, t_2]\) 期间持续积压，并且在 \([t_1, t_2]\) 期间提供给类 \(i\) 的服务表示为 \(S_i[t_1, t_2]\)，则 GPS 确保 \(\frac{S_i[t_1, t_2]}{S_j[t_1, t_2]} \ge \frac{\varphi_i}{\varphi_j}\)。为了在不共享处理器的情况下实现 GPS，Parekh 进一步定义了一种称为分组级广义处理器共享（Packet-by-packet Generalized Processor Sharing, PGPS）的方案。PGPS 跟踪 GPS 将调度分组的顺序，并以非抢占方式实现 GPS 调度。PGPS 的此实现具有与 FPS 相似的特性。PGPS 需要在服务完成前了解分组的服务信息，因此不满足我们的非预知性标准。（ATM 网络中满足了 PGPS 的此要求，因为分组长度在到达时已知。）此外，还需要一些模拟来跟踪 GPS 将调度分组的顺序。FPS 避免了这种计算负担。

对于下一个定理，我们需要放松两个系统的到达过程相同的假设。我们给出一个将在后续中使用的定理推论。

##### 推论 6.2.2

如果在定理 6.2.2 中，第 1 类分组的到达过程为 \(A_1^{FCFS}(t)\) 和 \(A_1^{FPS}(t)\)；并且

\((A_1^{FCFS}(t) - A_1^{FPS}(t))^+ \le Q, t \ge 0,\)



则 $[D_1(FCFS, t) - D_1(FPS, t)]^+ \le (Q + CU/L_1)t, t \le 0.$

证明：与定理 6.2.2 中采用不等式 (37) 不同，我们使用假设 $[A_1^{FCFS}(t) - A_1^{FPS}(t)]^+ \le Q, t \ge 0,$ 以及时刻 $t_1(t)$ 没有第 1 类分组的事实，得出结论

```
$D_1(FPS, t_1(t)) = A_1^{FPS}(t_1(t)) - N_1(FPS, t_1(t))$
$= A_1^{FPS}(t_1(t))$
$\ge A_1^{FCFS}(t_1(t)) - Q$
$\ge D_1(FCFS, t_1(t)) - Q.$
```

由于不等式 (35) 仍然成立，利用 (39) 得到

```
$(D_1(FCFS, t) - D_1(FPS, t))^+$
$\le Q + (W_1(FCFS, t_1(t), t) - W_1(FPS, t_1(t), t))^+ / L_1$
$\le Q + CU/L_1.$
```

备注：如果服务时间是确定的且对所有分组类别相等，则 U/L = 1，且界限变为 (Q+C)。

#### 6.2.3. 具有确定服务时间的网络中延迟的界限

定理 6.2.1 和 6.2.2 的结果被用于构建多类开放排队网络（MONQ）中系统平均延迟的上界，该网络具有确定路由、每个分组路由每一步上均匀有界且独立同分布的服务时间，以及每类分组独立同分布的到达间隔时间（参考 Seshadri 和 Harcke$^{37}$）。下面我们只证明一个推论。设 $E[T|D]$ 为遵循某类会话路径的总平均延迟，该类会话具有（合并的）到达率 $\lambda$ 和独立同分布的到达间隔时间，交换机 $i$ 上的交换机利用率 $\rho_i$，沿着 $n$ 跳的路径。设 C 为路径上任何交换机的分组类别最大数，$\rho_{max} = max\{\rho_i\}$，以及 $c_s^2$ 为该类分组在第一个交换机上的到达间隔时间的 scv。路径上的每个交换机都使用 FPS 调度规则，为该路径上的分组分配权重 $\lambda$。

推论 6.2.3 如果所有交换机上所有类别的服务时间都是确定的且相等，则，

\( E[T|D] \le \left( c_s^2 / (2(1 - \rho_{max})) + \sum_{k=1}^n \rho_k \right) / \lambda + nC/\lambda. \)

证明：界限的第二项源自推论 6.2.2 后的备注以及对推论的重复应用。第一项源自推论 6.2.1。

推论 6.2.3 给出的延迟界限与文献中“确定”流量模型所发现的延迟界限具有显著相似性。特别是，项 \( c_s^2/(2(1-\rho)) \) 取代了通常用于突发量（\(\sigma\)）的项。界限中 C（即服务类别数量）的存在看起来可能没有那么令人担忧。在介绍中，我们提到在实际实现中，多个类别的流量将被合并以减少类别数量。可以为延迟的二阶矩构建类似的界限。这些界限随后可以应用于提供总延迟的统计界限。在未来工作中，我们希望将这些界限扩展到每个交换机存在多个优先类别的情况。

### 6.3. 应用

要在实践中应用这些结果，我们需要决定可接受的方法来合并流量流的参数，以获得合并流量的到达间隔时间的平方变异系数值。更重要的是，前一节给出的界限只有在路径上不同交换机（可能由不同制造商制造）的调度策略或服务曲线（Cru$^{11}$）预先已知时才能获得。GI/G/1 排队系统中稳态延迟的均值和标准差的近似可以基于丢失概率（参见 Borden$^1$），如下所述。考虑一个单阶段排队系统 GI/G/1，平均服务时间 \( E[S] \)，丢失概率 \( \epsilon \)，缓冲区大小 \( B \)，稳态延迟 \( D \)，以及服务器利用率等于 \( \rho \)。然后我们可以近似（参见定理 7.4.1，Ross$^{99}$），

\( E[D] \approx -BE[S]/\log(\epsilon). \) (41)

根据 M/D/1 系统中延迟二阶矩的表达式，我们可以进一步近似延迟的方差等于延迟一阶矩的平方。均值和标准差随后可以共同用于得出总延迟的统计估计。我们本可以使用推论 6.2.1 中给出的延迟二阶矩界限的表达式。对二阶矩界限的进一步分析表明，如果最后一项 \(E[(s - T)^2]/(3(1 - \rho_{max}))\) 可以忽略，且到达间隔时间的 scv 很大，那么二阶矩的界限大约是平均延迟界限的两倍。利用这些观察以及推论 6.2.3，我们得出：

#### 推论 6.3.1 在 ATM 网络中，设 \(\rho_{max}\) 为给定 \(n\) 跳路径上的最大交换机利用率，\(\lambda\) 为使用该路径的会话（或所有会话）的流量率，\(B\) 为所有交换机上的共同缓冲区大小，\(\epsilon\) 为可接受的丢失比例，\(\rho_i\) 为路径上的交换机利用率，设 \(s\) 为所有使用公平处理器调度规则来调度该路径上分组（权重为 \(\lambda\)）的交换机上的（共同）服务时间；那么使用该路径的分组的平均总延迟及其标准差可近似为

```
\(E[TD] \le -B\rho_{max}/(\lambda \log(\epsilon)) + (\sum_{k=1}^n \rho_k)/\lambda + nC/\lambda,\)
\(\sigma_{TD} \approx -B\rho_{max}/(\lambda \log(\epsilon)).\)
(42)
```

关于表达式 (42) 的重要观察是，延迟不会随着跳数以缓冲区大小为因子而增长（另请参见下文关于排队延迟的讨论）。可以直接使用推论 6.2.2 来获得总延迟的一个简单界限。在 FCFS 队列中，第一跳的最大延迟不会超过 \(B\rho_{max}/\lambda\)。因此，利用这一观察和推论 6.2.1，总延迟的另一个（但确定性）界限由以下给出

```
\(TD \le B\rho_{max}/\lambda + (\sum_{k=1}^{n} \rho_k)/\lambda + nC/\lambda.\)
(43)
```

最后，如果分组未丢失，且分组调度规则为 FCFS，那么分组的延迟肯定不会超过 \(Bn s\)。（FCFS 调度下不丢失分组的假设还意味着到达过程的 scv 比导致方程 (41) 所给延迟的 scv 要小。因此从某种意义上说，将方程 (42) 和 (43) 中的界限与 \(Bn s\) 进行比较是不公平的）。这些界限在图 6.1 和 6.2 中进行了比较。不同参数使用的值为，\(B = 1,200, s = 2.8 \times 10^{-4}\) 秒，n = 10 和 20，C = 20，λ = 142.9 分组/秒，利用率 = 0.8。在这些图中，“随机”界限对应方程 (42)，界限设为均值加上六倍标准差。“确定性”界限对应方程 (43)，FCFS 界限对应 Bns。从这些初步结果，我们可以推断随机界限的紧度随跳数增加和丢失概率降低而提高。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_186_0.png)

图 6.1: B=1200, s=2.7 × 10⁻⁴ 秒，n=10, C=20, λ = 142.9, ρ = 0.8

在推导推论 6.2.2 中的界限时，我们假设在第一个交换机处于某个类别的分组在整个路径上都保持在同一类别中，且路径上不会有其他分组加入该类别。可以通过假设分组离开交换机后加入权重为 λ 的类别来削弱这一假设。然而，这将意味着排队延迟沿路径累加（以缓冲区大小为因子增长），从而增加延迟界限。避免这一问题的一种方法是仔细选择路径，使得添加或丢弃的分组数量（或分组被添加或丢弃的次数）保持最小。我们目前正在研究结合路径选择和调度的方法，以减少中间交换机上排队延迟的影响。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_187_0.png)

图 6.2: B=1200,s=2.7 x 10^-4 sec., n=20, C=20, \lambda = 142.9, \rho = 0.8

### 6.4. 结论

我们在宽带网络中提供了一种确定延迟矩边界的方法。此类边界可用于提供软延迟保证。我们计划将此方法扩展到在分组类别被优先级排序时计算延迟矩。我们还表明，数据的突发性与到达间时间的变异系数平方之间存在密切关系。它们在最坏情况延迟和平均延迟的边界公式中显然是可互换的。我们的初步调查表明，在没有变异系数平方的测量值的情况下，我们可以求助于基于丢失概率的近似并计算“随机”边界。与小丢失概率值的确定性边界相比，该边界较紧。最后，为了在实践中应用所讨论的方法，我们指出调度和路由选择方法需要结合起来。

### 参考文献

- 1. M. BORDEN, “CDV及其累积特性”, ATM Forum, 95-0842, (1995).
- 2. M. BRAMSON, “具有快速服务时间的FIFO排队网络的不稳定性”, 手稿, 数学系, 威斯康星大学麦迪逊分校, Madison, WI 53706, (1993).
- 3. M. BRAMSON, “FIFO排队网络的不稳定性”, 手稿, 数学系, 威斯康星大学麦迪逊分校, Madison, WI 53706, (1993).
- 4. C.-S. CHANG, “稳定性、队列长度和延迟，第一部分：确定性排队网络” IBM研究报告 RC 17708 (No. 77962), Yorktown Heights, NY, February (1992).
- 5. C.-S. CHANG, “稳定性、队列长度和延迟，第二部分：随机排队网络” IBM研究报告 RC 17708 (No. 77963), Yorktown Heights, NY, February (1992).
- 6. C.-S. CHANG and J. A. Thomas, “开放网络的稳定性：基于随机优势的统一方法”, Queueing Systems, 15, pp. 239-260, (1994).
- 7. D. D. CLARK, S. SHENKER and L. ZHANG, “集成服务分组网络中实时应用的支持：架构和机制,” ACM计算机通信评论, 22, (1992).
- 8. R. L. CRUZ, “网络延迟微积分，第一部分：孤立的网络元素”, IEEE Trans. on Information Theory, 37, 1, pp. 114-131, (1991).
- 9. R. L. CRUZ, “网络延迟微积分，第二部分：网络分析”, IEEE Trans. on Information Theory, 37, 1, pp. 132-141, (1991).
- 10. R. L. CRUZ and H. LIU, “带丢失的单服务器队列：一种表述”, 信息系统与科学会议录, 约翰斯·霍普金斯大学, (1993).
- 11. R. L. CRUZ, “虚拟交换网络中的服务质量保证”, IEEE Journal on Selected Areas in Communications, 13, 6, pp. 1048-1056 (1995).
- 12. J. G. DAI, “多类排队网络中正Harris再现性：基于流体极限模型的统一方法”, 即将发表于应用概率年刊, (1994).
- 13. J. G. DAI and Y. WANG, “某些多类排队网络布朗模型的不存在,” Queueing Systems 13 pp. 41-46, (1993).
- 14. J. G. DAI, “多类排队网络中正Harris再现性：基于流体极限模型的统一方法。” 即将发表于应用概率年刊, (1994).
- 15. A. DEMERS, S. KESHAV and S. SHENKER, “公平排队算法的分析与模拟,” Internetworking: Research and Experience, 1, pp. 3-26 (1990).
- 16. L. GEORGIADIS, R. GUERIN and A. PAREKH, “单链路上的最优复用：延迟和缓冲区要求,” INFOCOM会议录, (1994).
- 17. L. GEORGIADIS, R. GUERIN, V. PERIS and K. SIVARAJAN, “基于每节点流量整形的高效网络配置,” 手稿, IBM T.J. Watson研究中心, Yorktown Heights, NY 10598, (1995).
- 18. S. J. GOLESTANI, “拥塞管理的帧策略,” IEEE J. Selected Areas in Communications, 9, 7, pp. 1064-1077, (1991).
- 19. S. J. GOLESTANI, “高速分组网络中的无拥塞通信,” IEEE Trans. on Communications, 39, 12, pp. 1802-1812, (1991).
- 20. S. J. GOLESTANI, “宽带应用的自时钟公平排队方案,” INFOCOM会议录, (1994).
- 21. S. J. GOLESTANI, “分组网络中延迟敏感流量的时长限制统计复用,” INFOCOM会议录, (1991).
- 22. S. J. GOLESTANI, “一类公平排队算法的网络延迟分析,” IEEE J. Selected Areas in Communications, 13, 6, pp. 1057-1070, (1995).
- 23. A. GREENBERG and N. MADRAS, “公平排队有多公平?” Journal of the ACM, 39, 3, pp. 568-598, (1991).
- 24. J. M. HARRISON, “串联单服务器队列的重交通近似,” Journal of Applied Probability, 10, pp. 613-629, (1973).
- 25. J. M. HARRISON and V. NGUYEN, “多类排队网络的布朗模型：现状与未解问题,” Queueing Systems: Theory and Applications, 13, pp. 5-40, (1993).
- 26. F. P. KELLY, 可逆性与随机网络, John Wiley, New York, (1979).
- 27. S. KESHAV, “公平排队的高效实现”, Internetworking: Research and Experience, 2, pp. 157-173, (1991).
- 28. J. F. C. KINGMAN, “队列GI/G/1的一些不等式”, Biometrika, 49, pp. 315-324, (1962).
- 29. P. R. KUMAR and T. I. SEIDMAN, “制造系统分布式实时调度中的动态不稳定性与稳定化方法,” IEEE Trans. Aut. Control, 35, pp. 289-298, (1990).
- 30. S. H. LU and P. R. KUMAR, “基于到期日和缓冲区优先级的分布式调度,” IEEE Trans. Aut. Control 36, pp. 1406-1416, (1991).
- 31. A. J. PAREKH, “集成服务网络中流量控制的广义处理器共享方法”, 博士论文, 电气工程及计算机科学系, MIT, (1992年2月).
- 32. A. J. PAREKH and R. G. GALLAGHER, “集成服务网络中流量控制的广义处理器共享方法：单节点情况”, IEEE/ACM Trans. Networking, 1, 1, pp. 344-357, (1993年6月).
- 33. A. J. PAREKH and R. G. GALLAGHER, “集成服务网络中流量控制的广义处理器共享方法：多节点情况”, IEEE/ACM Trans. Networking, 2, 1, pp. 137-150, (1994年4月).
- 34. J. R. PERKINS and P. R. KUMAR, “制造/装配(拆卸)系统的分布式实时调度的稳定性,” IEEE Trans. Automatic Control, AC-34, pp. 139-148, (1989).
- 35. S. M. ROSS, 随机过程, John Wiley, (1983).
- 36. T. I. SEIDMAN, “先到先服务是不稳定的!”, 手稿, 数学系, 马里兰大学巴尔的摩县分校, (1993).
- 37. S. SESHADRI and F. HARCHE, “某些多类开放排队网络中平均延迟的边界”, 纽约大学统计学与运筹学系, (1995).
- 38. J. G. SHANTHIKUMAR and D. D. YAO, “一般排队网络中的随机单调性,” J. Appl. Prob. 26, pp. 413-417, (1989).
- 39. L. M. WEIN, “两站布朗网络的最优控制,” Math. Operations Research, 15, 2, pp. 215-242, (1990).
- 40. W. WHITT, “确定性多类排队网络中的大波动” Management Science, 39, pp. 1020-1028, (1993).
- 41. R. W. WOLFF, 随机建模与排队论, Prentice-Hall, New Jersey, (1989).
- 42. O. YARON and M. SIDI, “基于稳健指数边界的通信网络性能与稳定性,” IEEE/ACM Trans. on Networking, 1, 3, pp. 372-385, (1993).
- 43. L. ZHANG, “VirtualClock: 分组交换网络的新流量控制算法,” ACM SIGCOMM会议录, (1990).
- 44. H. ZHANG and D. FERRARI, “速率控制服务规程,” 即将发表于高速网络期刊.
- 45. Z. ZHANG, D. TOWSLEY and J. KUROSE, “广义处理器共享调度规程的统计分析,” 手稿, 麻萨诸塞大学计算机科学系, MA, (1995).
- 46. 受控延迟服务质量规范, 互联网草案, S. Shenker, C. Partridge, C. Wroclawski (Eds.), (1995).
- 47. 预测服务质量规范, 互联网草案, S. Shenker, C. Partridge (Eds.), (1995).
- 48. 保证服务质量规范, 互联网草案, S. Shenker, C. Partridge (Eds.), (1995).





![](img/ee6f45e0bb55740277c3dd78c38f2d88_192_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 第 7 章
相关队列的BMAP建模

M.B. Combé, O.J. Boxma

### 7.1. 引言

在早期的排队模型中，到达和服务时间分布的特征随时间保持不变。因此，这些排队模型对现代通信网络典型流量特征（如突发到达过程和时变到达率）的建模能力有限。

在过去几十年中，针对通信网络排队模型典型特性的分析促进了马可夫调制排队系统（MMQS）理论的发展。在MMQS中，马可夫过程描述了某些到达和服务过程的时变行为。该马可夫过程的状态包含当前到达过程参数及系统中客户服务时间分布的信息，或可能包含当前系统特性（如服务器速度）的信息。例如，由On/Off源生成的客户到达率可以用马可夫过程很好地描述，某些状态表示源的On阶段，其他状态表示Off阶段。

*通信作者：O.J. Boxma*
*注：第一作者获得NFI支持*

排队系统中到达过程和服务特性时变行为的一个关键方面在于，它反映了客户间隔时间和服务时间序列中的多种依赖结构。Fendick et al. [11] 提到了三种依赖类型：相邻间隔时间之间、相邻服务时间之间，以及客户间隔时间和服务时间之间。

过去，大部分研究都集中在描述客户相邻间隔时间之间以及相邻服务时间之间的依赖关系；而间隔时间和服务时间之间的依赖关系研究较少。本章的目的是展示如何利用MMQS来建模具有后一种依赖结构的排队系统。特别是，我们应用了BMAP（批量马可夫到达过程）框架。使用BMAP的第一个原因是，BMAP/G/1排队系统（即以BMAP为到达过程的单服务器排队系统）已得到充分分析，并且对于BMAP/G/1排队系统的大多数感兴趣的性能指标都存在便捷的数值计算方法。使用BMAP框架的第二个原因是，它允许以一种构造性的方式建模间隔时间和服务时间之间的依赖关系。在一般的MMQS中，间隔时间和服务时间分布都可能取决于导向马可夫过程的状态，因此这些分布可以通过该状态相互依赖。然而，与其他MMQS相比，使用BMAP似乎能更方便地建模间隔时间和服务时间之间的相关结构。

客户间隔时间和服务时间之间的相关性在排队系统中自然产生。Kleinrock [14] 讨论了消息交换通信网络中消息流的流量特征。在相应的排队网络中，每个队列处消息的服务时间与消息长度成正比。例如，在串联配置中，同一消息的连续服务时间是相关的，从而在第二个队列处产生间隔时间和服务时间之间的正相关。第二个例子出现在通信网络之间的桥接队列中。不时地，网络中发往其他网络的消息会被收集并送至桥接队列。在这种情况下，桥接队列处连续两批收集消息到达之间的时间与收集的消息数量呈（正）相关。这种类型的相关结构已被 Borst et al. [3, 4] 和 Bisdikian et al. [2] 研究。

#### 本章概览。

在第7.2节中，我们描述了如何利用BMAP来建模客户间隔时间和服务时间之间存在相关性的排队系统。第7.3节通过多个示例说明了该建模技术。第7.4节从数值上展示了该建模技术在获取具有间隔时间和服务时间依赖关系的排队系统性能指标和洞察方面的潜力。在第7.5节中，我们考虑了各种依赖结构同时出现的排队模型。本章从多个方向扩展了早期关于具有间隔时间和服务时间依赖关系的排队模型的工作；我们以相关文献的讨论结束本引言。

#### 相关文献。

Bhat [1] 回顾了大量关于具有连续间隔时间依赖、连续服务时间依赖或间隔时间和服务时间依赖的排队系统的早期文献。Fendick et al. [11] 在分组通信网络性能分析框架内讨论了所有这些依赖关系。在我们的文献讨论中，我们现在将自己限制在间隔时间和服务时间之间的依赖关系上。

Cidon et al. [6] 考虑了一个单服务器队列，其中服务时间与随后的间隔时间相关。该模型可以作为普通GI/G/1队列进行分析，因为该队列的Lindley方程允许这种依赖关系。在[7]中，同一作者研究了一个M/G/1队列，其中第n个客户的服务时间 $\tau_n$ 与前一个间隔时间 $\sigma_n$ 线性相关：$\tau_n = \alpha \sigma_n + \tilde{\tau}_n$，其中 $0 < \alpha < 1$，$\tilde{\tau}_n$ 是与间隔时间独立的服务时间分量。Conolly [9] 和 Conolly 与 Hadidi [10] 已分析了不含 $\tilde{\tau}_n$ 分量的该模型。多位作者 [8, 12, 13, 17] 研究了一个M/M/1队列，其中服务时间和前一个间隔时间具有双指数密度，且呈正相关。Niu [18] 观察到，对于这种类型的依赖关系，间隔时间和服务时间是“关联”的。他随后证明，在具有关联间隔时间和服务时间的M/G/1队列中，平均等待时间最多等于具有独立间隔时间和服务时间的相应M/G/1队列的平均等待时间。

Borst et al. [3, 4] 考虑了一个M/G/1队列，其中服务时间以以下方式依赖于前一个间隔时间：

```
$E[e^{-\omega \tau_n} | \sigma_n = u] = e^{-\lambda(1-\beta(\omega))u}, \quad \omega \ge 0, \quad (1)$
```

其中 $\beta(\cdot)$ 是非负随机变量 b 的概率分布的Laplace-Stieltjes变换（LST）。$\sigma_n$ 和 $\tau_n$ 的协方差为非负：令 $\text{Eb} = \beta$，$\gamma$ 为队列的到达率，可以很容易地看出

```
$\text{cov}(\sigma_n, \tau_n) = \frac{\lambda \beta}{\gamma^2} \ge 0.$
```

(1) 中的相关结构包含上述提到的线性依赖和双指数情况。它出现在以下框架中：单个客户按照速率 $\lambda$ 的泊松过程到达某个收集点；它们需要具有变换 $\beta(\cdot)$ 的服务时间。它们按照间隔为 $\sigma_n$ 的泊松过程被收集，第 n 个收集批次形成一个具有服务时间 $\tau_n$ 的超级客户。Borst et al. [3, 4] 得到了由收集工作组成的客户的队列长度、等待时间和在系统时间的分布，以及到达收集点的单个客户的分布。

Boxma 和 Combé [5] 以以下方式扩展了 (1) 的相关结构：

```
$E[e^{-\omega \tau_n} | \sigma_n = u] = a(\omega)e^{-\phi(\omega)u}, \quad \omega \ge 0, \quad (2)$
```

其中 $\phi(0) = 0$，且 $\phi(\omega)$ 具有完全单调导数；$a(\omega)$ 是服务时间额外独立分量的变换。依赖部分对应于收集间隔期间累积的工作，即按照具有平稳独立增量的过程到达收集点的工作。后者过程包含复合泊松过程，作为 (1) 的基础的特例。

### 7.2. 使用BMAP建模依赖结构

在本节中，我们专注于利用批量对客户间隔时间和服务时间之间的相关性进行建模



马可维安到达过程。首先我们描述BMAP的特性。

#### 批量马尔可维安到达过程。

在BMAP中，顾客的到达间隔时间由定义在有限状态空间 \(E\) 上的连续时间马可夫过程 \(\{J(t), t \ge 0\}\) 控制。从状态 \(i\) 到状态 \(j\) 的转移可能引发一个*批量顾客*的到达，批量大小取决于 \(i\) 和 \(j\)。设在状态 \(i \in E\) 的停留时间服从参数为 \(\lambda_i > 0\) 的指数分布，并且在发生转移的条件下，设 \(p_{ij}\) 为从 \(i\) 到状态 \(j \in E \setminus \{i\}\) 的转移概率，\(\sum p_{ij} = 1\)。定义 \(p_{ii} = -1\)，则马可夫过程 \(\{J(t), t \ge 0\}\) 的生成元由矩阵 \(D = (p_{ij}\lambda_i)\) 给出。接下来，在从状态 \(i\) 到状态 \(j\) 转移的条件下，大小为 \(k\) 的批量到达的概率记为 \(a_{ij}^k, k = 0, 1, \cdots\)，其中 \(a_{ij}^0\) 可解释为无到达或空批量到达的概率。采用此记法，\(p_{ij}a_{ij}^k\lambda_i\) 是从状态 \(i\) 到状态 \(j\) 并引发大小为 \(k\) 的批量到达的转移率。BMAP完全由矩阵序列 \(D_k = (p_{ij}a_{ij}^k\lambda_i), k = 0, 1, \cdots, \sum_k D_k = D\) 表征。BMAP是一般马可夫调制到达过程的一个特殊变体；在后一种情况下，*服务时间*分布可能取决于 \(\{J(t), t \ge 0\}\) 中的转移。

BMAP/G/1排队系统定义为单服务器排队系统，其中BMAP描述批量顾客的到达过程，批量按先到先服务（FCFS）顺序服务，单个顾客的服务时间独立同分布，服从一般分布函数 \(H(\cdot)\)。

BMAP/G/1(-)已在Lucantoni[15, 16]中得到研究，其中可以找到大多数感兴趣的绩效指标的结果，例如顾客数量、等待时间和忙期。在附录中，我们收集了与本研究最相关的那些结果。

**注释 7.2.1：** 一个重要的观察是，批量到达可以被视为一组单个顾客的到达，也可以被视为一个（超级）顾客的到达，其服务时间分布为构成批量的顾客的服务请求之和。在本章中，我们将从后一种角度考虑BMAP；这种观点将使我们能够使服务时间依赖于到达间隔时间。

#### *模拟到达间隔时间与服务时间之间的相关性*

本章的主要观察之一是，到达间隔时间与服务时间之间的依赖关系可以通过将 \(\{J(t), t \ge 0\}\) 视为二维马可夫过程 \(\{(J_1(t), J_2(t)), t \ge 0\}\) 来建模。\(J_1\) 生成批量到达，\(J_1\) 的状态包含关于剩余到达间隔时间的信息；如果 \(J_1\) 的状态为 \(j_1\)，这可能例如意味着剩余到达间隔时间由 \(j_1\) 个指数阶段组成。分量 \(J_2\) 包含关于批量大小分布的信息；例如，\(J_2\) 的状态可能表示批量中的顾客数量（在本章余下部分，我们使用简便记法 \(J_i\) 表示 \(\{J_i(t), t \ge 0\}\), i=1,2）。

关键思想是通过让到达间隔时间（即 \(J_1\) 中两个批量生成时刻之间的时间）作为 \(J_2\) 中的时间参数来引入依赖关系。因此，随着两次到达之间时间的推移，批量大小分布由 \(J_2\) 的演化描述。批量到达前 \(J_2\) 的状态包含关于批量大小的信息。

这种机制的一个典型例子由复合泊松过程（Compound Poisson Process, CPP）给出，可以将其视为一种特殊的批量到达过程。批量的到达间隔时间服从指数分布，批量的大小是该间隔内由第二个泊松过程生成的顾客数量。在这个例子中，\(J_1\) 是一个单状态马可夫过程，描述批量顾客的指数分布到达间隔时间，\(J_2\) 是状态空间为 \(\{0, 1, ...\}\) 的马可夫链，描述批量的当前大小，即自上次批量到达以来在第二个泊松过程中到达的顾客数量。在这个例子中，第二个泊松过程中顾客的到达过程表示服务时间作为到达间隔时间函数的递增过程。

在下一节中，我们将通过以CPP为到达过程的排队模型来阐述这种构造的潜力。

考虑以下模型。在一个公交车站，顾客按照速率 \(\lambda\) 的泊松过程到达。按照速率 \(\gamma\) 的第二个泊松过程，一辆公交车访问该公交车站，收集等待的顾客，并将顾客作为一个批量送到单服务器服务设施。通过此程序，批量中的顾客数量与服务设施处批量的到达间隔时间呈正相关。确实，如果公交车的到达间隔时间相对较大（较小），那么也会有相对较多（较少）的顾客在公交车站到达，批量顾客的服务时间也将相对较大（较小）。公交车站顾客的到达过程可以被视为批量顾客服务时间作为到达间隔时间函数的递增过程。

源于这种收集或预订机制的排队模型，即一个具有到达间隔时间与服务时间典型依赖关系的M/G/1排队系统，已在Borst et al.[4]中得到研究。在[4]中，针对各种感兴趣的绩效指标（如等待时间、在系时间和顾客数量）给出了结果。再次指出，我们从批量顾客的角度处理依赖结构，其服务时间是构成批量顾客的单个顾客群体相关服务请求之和。

### 7.3. 探索模型

在本节中，我们使用BMAP来建模前一节描述的收集模型的若干变体（及推广）。

- 变体 1：有限公交车容量。

在Borst et al.[4]中，公交车中的顾客数量可以任意大。然而，[4]中用于分析这种情况的方法似乎不适用于公交车中顾客数量不能超过M的自然变体。使用BMAP，有两种方法来建模这种限制。

- 第一种方法。如果公交车站的顾客数量已达到M，则所有未来到达都将被拒绝，直到公交车收集了公交车站的M名顾客。这是该构造最纯粹形式的一个例子；马可夫过程J1仅描述到达过程的阶段，马可夫过程J2仅描述公交车中的顾客数量，两条链的相互作用仅限于在J1生成批量到达的时刻将J2重置为对应空公交车站的状态。J1的马可夫链只有一个状态，因为到达间隔时间服从指数分布，J2的马可夫链具有状态空间 E = {0, 1, ..., M}，每个状态表示公交车站的顾客数量。在这个第二个马可夫链中，M是一个吸收态。请注意，公交车的到达过程仍然是泊松过程。

在图7.1中展示了M=3时(J1, J2)的转移率图。节点编号为0, ..., 3，表示J2的状态。图7.2展示了生成矩阵D及其分解的矩阵D0, ..., D3。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_200_0.png)

图7.1：有限公交车容量和顾客阻塞的收集模型的转移率图。\(\gamma\) 是公交车的到达速率，\(\lambda\) 是公交车站顾客的到达速率。

D =

| | | | |
|---|---|---|---|
| \(-\lambda\) | \(\lambda\) | 0 | 0 |
| \(\gamma\) | \(-(\lambda + \gamma)\) | \(\lambda\) | 0 |
| \(\gamma\) | 0 | \(-(\lambda + \gamma)\) | \(\lambda\) |
| \(\gamma\) | 0 | 0 | \(-\gamma\) |

D0 =

| | | | |
|---|---|---|---|
| \(-\lambda\) | \(\lambda\) | 0 | 0 |
| 0 | \(-(\lambda + \gamma)\) | \(\lambda\) | 0 |
| 0 | 0 | \(-(\lambda + \gamma)\) | \(\lambda\) |
| 0 | 0 | 0 | \(-\gamma\) |

D1 =

| | | | |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| \(\gamma\) | 0 | 0 | 0 |
| \(\gamma\) | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |

D2 =

| | | | |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |
| \(\gamma\) | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |

D3 =

| | | | |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 |
| \(\gamma\) | 0 | 0 | 0 |

图7.2：有限公交车容量和顾客阻塞的收集模型的生成矩阵。

对于具有此类生成矩阵以及单个顾客服务时间一般分布函数 H(·) 的BMAP/G/1排队系统，Lucantoni[15]中给出了许多感兴趣的绩效指标（如等待时间、队列长度和忙期）的分析结果和数值评估程序；另请参见本研究的附录。当 M \(\rightarrow \infty\) 时，BMAP/G/1排队系统简化为Borst et al.[4]中研究的模型。作为这一结果的一个特例，我们能够近似忙期的高阶矩


在后一种模型中，可以达到任意所需的精度。在[4]中，我们只能得到忙期的第一阶矩。

- 第二种方法。这里我们让J1生成批量到达，但当公交站的客户数量达到M时，公交车也会访问公交站。因此，每当J2处于状态M - 1时，下一次转换（无论是公交车还是客户）都会生成一个批量到达。对于该模型，当M = 3时，图7.3和图7.4分别显示了(J1, J2)的转换速率图以及矩阵D0、D1、...、D3。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_201_0.png)

图7.3：有限公交容量且不阻塞客户的客户收集模型的转换速率图。

\( D = \left[ \begin{array}{ c c c } -\lambda & \lambda & 0 \\ \gamma & -(\lambda + \gamma) & \lambda \\ \lambda + \gamma & 0 & -(\lambda + \gamma) \end{array} \right] \, , \, D_0 = \left[ \begin{array}{ c c c } -\lambda & \lambda & 0 \\ 0 & -(\lambda + \gamma) & \lambda \\ 0 & 0 & -(\lambda + \gamma) \end{array} \right] \, , \)

\( D_1 = \left[ \begin{array}{ c c c } 0 & 0 & 0 \\ \gamma & 0 & 0 \\ 0 & 0 & 0 \end{array} \right] \, , \, D_2 = \left[ \begin{array}{ c c c } 0 & 0 & 0 \\ 0 & 0 & 0 \\ \gamma & 0 & 0 \end{array} \right] \, , \, D_3 = \left[ \begin{array}{ c c c } 0 & 0 & 0 \\ 0 & 0 & 0 \\ \lambda & 0 & 0 \end{array} \right] \)

图7.4：有限公交容量且不阻塞客户的客户收集模型的生成矩阵。

**注释7.3.1：** 在第一个示例中，到达的批量大小等于到达时刻J2的状态。在第二个示例中，批量到达可能由公交车的到达或公交站第M个客户的到达引起。因此，当J2处于状态M - 1时发生批量到达，批量大小以概率\(\frac{\lambda}{\lambda + \gamma}\)等于M - 1，以概率\(\frac{\gamma}{\lambda + \gamma}\)等于M。一般来说，J2的状态可能描述一个批量大小分布，而不仅仅是批量中的客户数量。

- 变体2：一般到达过程。

在Borst等人[4]的原始客户收集模型中，公交站客户的到达过程和公交车的到达过程均为泊松过程。对于更一般的到达过程，似乎难以扩展[4]的方法以获得解析结果。然而，当公交车和客户的到达间隔时间为半马可夫类型时，BMAP建模可以为无限公交容量情况提供近似，为有限公交容量情况提供精确结果。这里我们指出，BMAP/G/1的大多数理论结果似乎可以扩展到可数底层马可夫链的情况。然而，现有的数值方法主要针对有限底层马可夫链的情况开发。

作为更一般到达过程的示例，我们介绍了以下情况：公交车的到达间隔时间服从Erlang-2分布，客户按照泊松过程在公交站到达，一旦公交站满员，客户将被拒绝。图7.5显示了M = 3时的相应转换速率图。图7.5中的节点(j1, j2) ∈ {0, 1} × {0, 1, 2, 3}表示(J1, J2)的状态，J1是公交车到达间隔过程的状态，J2表示公交站的客户数量。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_202_0.png)

图7.5：批量到达间隔时间服从Erlang-2分布的客户收集模型的转换速率图。

- 变体3：其他类型的相关性。

上述带客户收集的模型变体均考虑了批量客户到达间隔时间与服务时间之间的正相关性。更具体地说，批量大小分布作为到达间隔时间的函数是随机非递减的。特别是，第一个示例中的马可夫链（参见图7.1）与出生过程相关。一个明显的扩展是在到达间隔时间和服务时间之间构建负相关性，例如，让批量大小分布作为到达间隔时间的函数是随机非递增的。第二个扩展是模拟公交站的客户行为；例如，当公交车“晚点”时，客户可能会在一段时间后离开公交站。这种带有不耐心客户的排队模型可以用马可夫过程J1和J2充分建模。

- 扩展的BMAP/G/1排队系统。

在前面的示例中，批量的服务时间由若干服务请求组成，请求数量取决于到达间隔时间。Boxma & Combe[5]研究了一种依赖结构（参见(2)），其中批量（超级）客户的服务时间由两个部分组成：一个取决于到达间隔时间的部分和一个与到达间隔时间无关的部分（即设置时间）。

我们指出，BMAP/G/1排队系统的虚拟等待时间过程分析（参见Lucantoni[15]）可以扩展到以下情况：批量到达由一批服务请求加上一个额外的服务时间组件组成。批量大小按标准方式由矩阵Di定义，单个服务请求具有分布函数H(·)及其LST h(·)。添加到每个批量的额外服务时间组件具有一般分布函数，设为A(·)及其LST α(·)。对于以这种工作到达过程作为输入过程的单服务器排队系统，虚拟等待时间的LST表达式可以解析确定，并且实际上与普通BMAP/G/1排队系统中的虚拟等待时间表达式非常相似。

借助这种扩展的BMAP过程，可以对[5]的依赖结构进行建模，适用于依赖组件可与复合泊松过程（即客户收集程序）相关联的情况。因此，可以对排队模型中到达间隔时间和服务时间之间的更广泛范围的相关性结构进行建模。并且，当实际依赖结构未知，但已测得到达间隔时间和服务时间之间的依赖性（相关系数、到达间隔时间和服务时间的第一阶和第二阶矩等）时，则（扩展的）BMAP可能

### 7.4. 数值结果

在本节中，我们通过数值方法说明我们模型的可能性。我们展示了无限客户收集模型如何可以由BMAP/G/1排队系统充分近似。我们关注最大批量大小的影响，并还研究了收集间隔分布对排队模型性能指标的影响。考虑的性能指标是等待时间和忙期长度。

我们仅限于少数示例，因为BMAP/G/1程序的数值探索不是本章的主要目的。对于批量和单个客户，Lucantoni[15]提出了许多结果和数值程序；另见下文附录。

*近似无限公交容量。* 在讨论变体2时，我们指出，BMAP/G/1排队系统的大多数数值方法主要针对有限底层马可夫链的情况。在表7.1中，我们考察了客户泊松到达和指数分布的收集间隔（变体1）情况下，各种性能指标作为该马可夫链维度的函数。考虑了三种服务时间分布：指数分布、确定分布和双指数分布H2。对于M趋于无穷，精确结果采用自Borst等人[4]。表7.1中使用的术语非强制收集和强制收集分别指变体1的第一种方法和第二种方法。在示例中，公交站客户的到达率lambda为1，客户的平均服务时间为0.5，收集间隔分布的参数为1。对于客户收集模型，可以区分两种忙期：忙期B（也包括长度为0的忙期，即由空公交车启动的忙期）和“真实”忙期B'（仅考虑严格正的忙期）。在表中，我们专注于B'。

我们注意到，对于适度的M，平均等待时间EW和平均忙期长度EB'的值已经相当接近M = 无穷时的值。M较小时的差异由


the fact that for unforced collect not all customers arriving at the bus stop will receive service; when J_2 = M, newly arriving customers are rejected. In connection with Remark 7.3.1 we note that this might be avoided by having a batch size distribution rather than fixing the batch size to M for J_2 = M.

| | 指数服务非强制收集 | | 强制收集 | | 确定性服务非强制收集 | | 强制收集 | |
|---|---|---|---|---|---|---|---|---|
| M | EW | EB' | EW | EB' | EW | EB' | EW | EB' |
| 5 | 0.594 | 1.507 | 0.630 | 1.528 | 0.398 | 1.454 | 0.417 | 1.441 |
| 6 | 0.639 | 1.554 | 0.657 | 1.562 | 0.436 | 1.491 | 0.446 | 1.487 |
| 7 | 0.666 | 1.579 | 0.675 | 1.582 | 0.459 | 1.511 | 0.464 | 1.510 |
| 8 | 0.682 | 1.591 | 0.686 | 1.592 | 0.473 | 1.522 | 0.475 | 1.522 |
| 9 | 0.690 | 1.597 | 0.692 | 1.597 | 0.481 | 1.528 | 0.482 | 1.528 |
| 10 | 0.695 | 1.600 | 0.696 | 1.600 | 0.485 | 1.531 | 0.486 | 1.531 |
| 20 | 0.701 | 1.603 | 0.701 | 1.603 | 0.491 | 1.533 | 0.491 | 1.533 |
| ∞ | 0.701 | 1.603 | 0.701 | 1.603 | 0.491 | 1.533 | 0.491 | 1.533 |

| | 超指数服务非强制收集 | | 强制收集 | |
|---|---|---|---|---|
| M | EW | EB' | EW | EB' |
| 5 | 0.753 | 1.528 | 0.785 | 1.551 |
| 6 | 0.796 | 1.576 | 0.810 | 1.585 |
| 7 | 0.821 | 1.600 | 0.828 | 1.604 |
| 8 | 0.836 | 1.612 | 0.838 | 1.614 |
| 9 | 0.843 | 1.618 | 0.845 | 1.619 |
| 10 | 0.848 | 1.618 | 0.849 | 1.622 |
| 20 | 0.853 | 1.625 | 0.853 | 1.625 |
| ∞ | 0.853 | 1.625 | 0.853 | 1.625 |

表 7.1：平均等待时间和平均忙期长度作为公交容量 M 的函数。

*收集间隔的分布。*

图 7.6 说明了变体 2，其中 M = ∞。平均忙期长度和平均等待时间作为 Erlang 分布的收集间隔变异系数的函数给出。平均收集间隔为 1，Erlang 收集间隔分布的相位数范围从 1 到 7，并且我们还研究了确定性分布的收集间隔的 EW、EB 和 EB'。对于后一种情况，我们进行了模拟实验（诉诸模拟的原因是确定性收集间隔不适合 BMAP 框架）。顾客按照速率为 1 的泊松过程到达，顾客的平均服务时间为 0.5。

图 7.6 说明了 BMAP 框架可以深入了解到达间隔时间与服务时间之间存在依赖关系的排队系统，特别是当这种依赖是收集/预约机制的结果时。图 7.6 的第一个观察是，随着收集间隔变得“更具确定性”，平均等待时间和忙期长度都在减少——正如人们所期望的那样。其次，且不太明显的是，绩效指标似乎是收集间隔分布变异系数的近似线性函数。最后，此处未显示，我们观察到忙期的变异系数保持近似不变。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_206_0.png)

图 7.6：收集间隔分布对平均等待时间和平均忙期长度的影响。

### 7.5. 集成各种依赖结构

通常，人们会考虑排队系统中三种类型的依赖：连续到达间隔时间之间、连续服务时间之间，以及顾客的到达间隔时间与服务时间之间。Fendick 等人 [11] 指出，在具有多类流量和可变分组长度的分组队列中，所有三种类型的依赖都 *同时* 发生。BMAP 允许我们建模这种现象。为了说明这一点，我们提出了一个示例，其中公交车的到达过程是一个两状态马可夫调制泊松过程 (MMPP)，批量大小对应于收集程序，且连续批量大小呈正相关。该示例包含所有三种类型的依赖。

两个连续批量大小之间的依赖可以以多种方式建模；例如，可以让公交站的顾客到达过程成为马可夫调制到达过程，或者假设当公交站的顾客数量等于公交车的最大容量 $M$ 时，新到达的顾客将等待下一班公交车。后者可以如下建模；在 $J_1$ 生成公交车到达的时刻，也允许 $J_2$ 转移到 0 以外的状态（该状态表示空批量）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_207_0.png)

图 7.7：收集器模型的转移速率图。公交车和顾客按照两状态 MMPP 到达。

在我们的示例中，我们选择使用两状态 MMPP 来建模连续服务时间的依赖。公交车和顾客到达的两状态 MMPP 如下：当底层马可夫过程处于状态 i 时，公交车到达过程（公交站顾客到达过程）的到达率为 gamma_i (lambda_i)，且在状态 i 的停留时间服从参数为 eta_i (i) 的指数分布，i = 1, 2。对于该模型，使用二维马可夫链 J_2 = (J_2^1, J_2^2) 来描述批量大小分布的演变很方便，J_2^1 表示单个顾客的 MMPP 状态，J_2^2 表示公交站的顾客数量。在图 7.7 中，给出了 M = 3 情况下的转移速率图。

### 参考文献

- [1] U.N. BHAT (1969). 具有一阶依赖的排队系统. Opsearch 6, 1-24.
- [2] C. BISDIKIAN, J.S. LEW, A.N. TANTAWI (1992). 广义 D^[X]/D/1 排队模型及其在桥接高速令牌环网络分析中的应用. IBM Res. Rep., RC 18387.
- [3] S.C. BORST, O.J. BOXMA, M.B. COMBE (1992). 顾客收集：一个相关的 M/G/1 排队模型. Perf. Eval. Review 20, 47-59.
- [4] S.C. BORST, O.J. BOXMA, M.B. COMBE (1993). 带有顾客收集的 M/G/1 排队模型. Stochastic Models 9, 341-371.
- [5] O.J. BOXMA, M.B. COMBE (1993). 相关的 M/G/1 排队模型. Delta EU 47, 330-335, 纪念 F. Pollaczek 的电信理论与工程专刊.
- [6] I. CIDON, R. GUERIN, A. KHAMISY, M. SIDI (1991). 关于到达间隔时间与服务时间成比例的排队模型. Tech. Rept. EE PUB. No. 811, Technion.
- [7] I. CIDON, R. GUERIN, A. KHAMISY, M. SIDI (1991). 通信系统中相关排队模型的分析. Tech. Rept. EE PUB. No. 812, Technion.
- [8] B. CONOLLY, Q.H. CHOO (1979). 具指数需求和服务的广义相关排队模型的等待时间过程. SIAM J. Appl. Math. 37, 263-275.
- [9] B. CONOLLY (1968). 某种相关排队模型的等待时间. Oper. Res. 15, 1006-1015.
- [10] B. CONOLLY, N. HADIDI (1969). 一个相关排队模型. J. Appl. Probab. 6, 122-136.
- [11] K.W. FENDICK, V.R. SAKSENA, W. WHITT (1989). 分组队列中的依赖. IEEE Trans. Comm. 37, 1173-1183.
- [12] N. HADIDI (1981). 具有部分相关性的排队模型. SIAM J. Appl. Math. 40, 467-475.
- [13] N. HADIDI (1985). 关于具有部分相关性的排队模型的进一步结果. Oper. Res. 33, 203-209.
- [14] L. KLEINROCK (1964). 通信网. (McGraw-Hill, New York).
- [15] D.M. LUCANTONI (1991). 具有批量马可夫到达过程的单服务器排队模型的新结果. Stochastic Models 7, 1-46.
- [16] D.M. LUCANTONI (1993). BMAP/G/1 排队模型：教程. 在：计算机与通信系统性能评估的模型与技术，编辑：L. Donatiello, R. Nelson (Springer, Berlin)，第 330-358 页.
- [17] C.R. MITCHELL, A.S. PAULSON, C.A. BESWICK (1977). 相关指数服务时间对单服务器串联排队模型的影响. Naval Research Logistics Quarterly 24, 95-112.
- [18] S.-C. NIU (1981). 关于具有依赖到达间隔时间和服务时间的排队模型. Naval Research Logistics Quarterly 28, 497-501.
- [19] L. TAKACS (1962). 排队论导论. (Oxford University Press, New York).





## A 附录：BMAP/G/1 队列

在本附录中，我们介绍了单服务器队列 BMAP/G/1 的一些主要结果。本附录中介绍的理论改编自 Lucantoni[15] 及同一作者的教程论文[16]，我们还参考了该文献中关于 BMAP 的示例及相关文献的详细综述。

在批量马可夫到达过程（BMAP）中，客户群的到达由有限状态空间 \(E\) 上的连续时间马可夫过程 \(\{I(t), t \ge 0\}\) 指导。BMAP 由转换速率矩阵 \(\{D_0, D_1, \dots\}\) 完全描述，其中 \(D = \sum_k D_k\) 是 \(\{I(t)\}\) 的生成矩阵。矩阵 \(D_k\) 的第 \(ij\) 个元素是从状态 \(i\) 到状态 \(j\) 并诱导大小为 \(k\) 的批量到达的转换速率。与此矩阵序列相关的矩阵生成函数为 \(D(z) = \sum_{k=0}^\infty D_k z^k, |z| \le 1\)。

马可夫过程的静态概率（行）向量通常用 \(\pi\) 表示，并满足条件 \(\pi D = 0\) 和 \(\pi e = 1\)，其中 \(e\) 是 \(|E|\) 维单位（列）向量。

BMAP/G/1 队列定义为由 BMAP 描述客户批次到达的单服务器队列。客户按到达顺序服务，其服务时间独立同分布，分布函数为 \(H(\cdot)\)，LST 为 \(h(\cdot)\)，有限第一阶和第二阶矩分别为 \(h_1\) 和 \(h_2\)。

BMAP/G/1 队列的分析与 M/G/1 队列的分析相近；BMAP/G/1 队列的大多数结果是 M/G/1 理论的矩阵推广。下面我们介绍两个主要性能指标的结果：忙周期和（虚拟）等待时间。

### 忙周期

定义
\((G_n(x,y))_{ij} := \text{Pr}\{ \text{已知在时刻 0 未完成服务请求的工作量为 } y \text{ 且 } I(0) = i \text{，忙周期在时刻 } z_1 \le x \text{ 结束且 } I(z_1) = j \text{，并且在忙周期内恰好有 } n \text{ 名新客户到达并被服务 } \}.\)

矩阵 \(G_n\) 类似于普通 M/G/1 队列中制定的忙周期表达式，主要区别在于此处我们还跟踪指导马可夫过程的变化。

定义 \( G(z, s) := \int_{y=0}^{\infty} \sum_{x=0}^{\infty} \int_{v=0}^{\infty} e^{-xs} dG_x(y, z) s^y dH(y) \)，它描述了忙周期内服务的客户数量和该忙周期的长度，可以证明该函数满足以下函数方程

```
\( G(z, s) = z \int_{x=0}^{\infty} e^{-xs} e^{D[G(z,s)]x} dH(x), \text{for } |z| \le 1, Re \ s \ge 0, \quad (3) \)
```

其中 \( D[G(z, s)] := \sum_{k=0}^{\infty} D_k (G(z, s))^k \)。

注意，表达式 (3) 可以看作普通 M/G/1 队列忙周期方程的矩阵等价形式：\( G(z, s) = z h(s + \lambda - \lambda G(z, s)) \)（参见 Takács[19] 第 32 页）。

矩阵 \( G(z, s) \) 及其派生矩阵 \( G(s) := G(1, s) \) 和 \( G := G(0) \) 是分析 \( BMAP/G/1 \) 静态性能指标的关键要素；忙周期与首通过时间和复现时间相关。一个重要的向量是 \( g \)，它满足 \( gG = g \) 和 \( ge = 1 \)。\( g\) 可以解释为静态概率向量 \( \lim_{t \to \infty} (\Pr\{J(t) = j | \text{server idle}\}) \)。\( BMAP/G/1 \) 队列的平均到达率为 \( \lambda' = \lambda D'(1)e \)，负载 \( \rho \) 由 \( \lambda'h_1 \) 给出。

### 虚拟等待时间

定义具有分布函数 \( V(\cdot) \) 的向量随机变量 \( \mathbf{V} \)

```
\( V_x(x) := \Pr\{ \text{At an arbitrary time the amount of work in the system is at most } x \text{ and the directing Markov process is in state } j \}.\)
```

令 \( v(s) \) 表示 \( V(\cdot) \) 的 LST，则 \( v(s) \) 满足

```
\( v(s) = s(1 - \rho)[syI + D(h(s))]^{-1}, Re \ s \ge 0, \quad (4) \)
\( v(0) = \pi. \)
```

再次注意，表达式 (4) 与普通 M/G/1 队列中虚拟等待时间的 LST \( \hat{v}(s) \) 之间存在相似性，后者为

```
\( \hat{v}(s) = \frac{s(1 - \rho)}{s - \lambda(1 - \hat{h}(s))}. \quad (5) \)
```

任意批量客户等待时间分布的 LST \( w(s) \) 可以通过在发生到达时条件化于指导马可夫过程的状态，从 (4) 得到。令 \(q_i = (\sum_{k=1}^\infty D_k e_i)/\lambda_i\) 表示从 \(i\) 发生转换并产生批量到达的概率，则

```
\(w(s) = \frac{v(s)q}{\pi q}, \quad Re s \ge 0.\) (6)
```

在我们的数值实验中，我们根据以下公式计算了平均虚拟等待时间

```
\(\text{EV} = (\text{EV})e\pi + \pi - ((1 - \lambda'h_1)g + h_1\pi D'(1))[e\pi + D]^{-1},\) (7)
```

其中 \((\text{EV})e\) 由以下公式给出

```
\((\text{EV})e = \frac{1}{2(1-\rho)} \left[ 2\rho - ((1-\rho)g + \pi h_1 D'(1)) [e\pi + D]^{-1} h_1 D'(1)e \right. \\
\left. + \pi (h_1^2 D'(1) + h_2 D'(1)e) \right].\) (8)
```

### 数值影响备注

性能指标矩的方程看起来很复杂；它们涉及矩阵的逆（例如 \([e\pi + D]^{-1}\)）以及函数方程和线性方程组的解（参见 (3) 或 \(gG = g\)）。然而，在实践中，数值计算可以非常高效地完成。例如，当服务时间分布的 LST 明确已知时，(3) 的解归纳为仅涉及基本算术运算的迭代过程。

## 第 8 章

## 计算机通信系统的分层性能建模

Marco Conti 和 Raffaela Mirandola

### 8.1. 引言

性能分析在网络架构设计、协议选择和网络调优中发挥着重要作用，通过提供以吞吐量、响应时间和网络利用率为指标的网络行为估计。系统性能评估主要有两种方法：第一种使用测量技术，第二种基于通过模型表示系统行为的表示。[1,21,22,23,36] 模型的解给出模型的性能指标，进而作为系统指标的估计。测量技术应用于真实系统，考虑真实和人工负载配置，或者应用于系统的原型。与使用模型相比，测量技术的优势在于获得的是真实系统的性能，而不是该系统模型的性能。然而，测量技术确实有其缺点。例如，需要有一个实际运行的系统（真实系统或其原型），从而可以进行测量。另一方面，使用模型可以避免与周期的每个阶段（即设计、开发、设置和修改阶段）相关的问题。在本章中，我们专注于在计算机网络性能评估中使用建模方法和技术。具体来说，我们专注于使用排队形式化定义的通信系统模型（即，单服务器队列 [26,27]、轮询模型 [40] 和排队网络 [22,38]）。通过模型评估系统性能包括两个步骤：i) 定义系统模型，ii) 使用各种技术求解模型，以获得构成系统指标估计的模型性能指标。

模型本质上有两类：第一类包括通过一组数学方程描述系统及其演化的分析模型；第二类包括描述系统状态演化的仿真模型。求解方法包括分析技术[21,2,25,30,36,7]和仿真技术。[24,8,29]

分析技术和仿真技术之间存在权衡。分析模型通常为简单的排队模型*提供精确结果，但为复杂模型提供近似结果。它们既高效又具有成本效益。[1,34] 然而，当分析模型在数学上难以处理时，计算机仿真是唯一的替代方案。仿真模型更接近真实系统，但需要掌握仿真语言（这可以通过使用 RESQ[29] 等仿真工具来解决），并且既昂贵又耗时。[24,8,29]

![](img/ee6f45e0bb55740277c3dd78c38f2d88_214_0.png)

计算机和通信系统通常表现出高结构复杂性和大尺寸。基于单层非结构化模型并直接应用分析或仿真技术对这些系统进行性能评估，在模型定义和分析方面可能不够准确。因此，可以将结构化分层建模（HM）方法[28]应用于系统的单层模型视图，以减小模型规模，从而降低模型分析的空间和时间复杂度。具体来说，在模型分析中，HM 从描述系统行为的排队模型（原始模型）出发，分三个主要步骤进行，这些步骤可以递归应用。在第一步（分解步骤）中，模型被划分为子模型。子模型被孤立分析（第二步）。通过此分析，可以定义每个子模型的更简单表示。在第三步（聚合步骤）中，在原始模型中，每个子模型被替换为一个单服务器队列（带有适当参数），该队列模仿了



子模型行为，随后使用分析或仿真技术分析缩减模型（聚合模型）。这种方法对大型模型可能非常有吸引力，否则这些模型可能难以处理。特别是，HM 方法论应用于分析计算机-通信系统十分有趣，原因有几点。

- 1. 通信网络的架构具有层次结构。网络功能被划分为多个层。如图 8.1 所示，每一层 i 通过利用层 i-1 提供的数据传输服务来执行一组功能。同时，层 i 执行的功能为层 i+1 提供增强的数据传输服务（相对于层 i-1 的传输服务）。网络架构的层次结构使得使用 HM 方法论成为自然选择。在 HM 方法论中，首先为每一层构建一个排队子模型，然后通过为每个子模型指定其输入和输出来获得网络模型。输入和输出定义了子模型之间的交互。

- 2. 通信协议的性能评估一直是密集研究的领域，但大多数研究都集中在单层协议上，其中较低层仅通过信息传输中的延迟来表示，而较高层是信息的源和宿。现在，人们越来越有兴趣评估多层协议对端到端性能指标（例如，端到端延迟）的影响。然而，多层模型表现出高结构复杂性和大维度，无法使用非结构化建模方法来处理。

- 3. 计算机网络通常由若干个站点组成（例如，100-200 个站点）。从性能分析的角度来看，其中许多站点表现出相同的统计行为，因此，采用层次化方法，在子模型分析阶段，我们只需研究其中一个站点。然后，我们可以使用描述其行为的过程，在聚合模型中表示所有其他表现出与所分析站点相同行为的站点。显然，这应该产生显著的计算收益。

在本章中，我们将在系统模型的定义和模型求解阶段介绍层次化建模方法。HM 已被多位作者应用于计算机系统模型 5,8,10 和通信系统模型 14,16,19,23,33 的性能分析。然而，HM 几乎总是作为一种技术方法来介绍，其有效性仅与分析者的技能相关。在这里，我们讨论了 HM 方法论的优点和缺点。此外，我们介绍并分析了混合仿真（HS）技术，该技术在层次化模型的求解中结合了分析和仿真技术。在大多数情况下，混合仿真是执行 HM 方法论的两个求解步骤（即，子模型分析和聚合模型分析）中最高效的技术。* 使用混合仿真技术，每个子模型都使用分析技术求解，然后使用仿真技术分析缩减系统模型。* 3,5,8 我们研究了 HS 相对于单层（非结构化）模型（纯仿真，PS）的仿真分析适用的条件。

在整个本章中，层次化建模和混合仿真的使用首先在一般环境下描述，然后在计算机网络分析的一个案例研究中举例说明。作为案例研究，我们考虑一个单一的分布式系统：个人计算机、文件服务器、主机、工作站、打印机通过高速局域网互连。系统分析的目标是在给定的网络配置和流量条件下评估端到端响应时间。各种架构方面影响端到端性能指标：流量控制技术、有限缓冲区策略和各种优先级结构。这些方面使得通信子系统的分析模型在分析上难以处理。此外，随着网络站点数量的增加，详细的仿真模型会迅速变得耗时，因此效率低下。我们因此展示了层次化建模和 HS 技术如何解决这个问题。

### 8.2. 模型定义中的层次化建模

HM 可以通过自顶向下逐步细化技术来定义系统模型。系统由一系列模型表示，每个模型在不同的详细级别下定义。在整个过程中，L 将表示层数。通过应用这种自顶向下的方法，我们从在最高抽象级别下定义的系统最不详细的模型开始。通过对第一个模型的某些组件进行更详细的指定，我们在第二个（较低）抽象级别下定义系统的新更详细模型。可以迭代此过程以获得适当详细级别的模型。通过这种自顶向下方法获得的一组模型在模型内容方面具有层次化关系。换句话说，HM 正式模型定义包括对指定步骤迭代 L 次。

#### 指定步骤。

从给定模型（例如，层 i 模型）开始，此步骤通过在更高详细级别下指定层 $i$ 模型的一些组件来定义新模型（即，层 i + 1 模型）。这是通过将层 $i$ 组件划分为一组子组件并定义它们之间的交互来实现的。层次结构中两个连续层级模型之间的典型关系定义了一个级别（例如，层 $i$）上的模型组件与更详细（较低）级别（层 $i+1$）上的一组子组件之间的对应关系。请注意，层次结构中的每个模型都是在给定抽象级别下的系统表示，可用于评估系统性能。可以在层次结构的各个级别上定义不同的性能目标。因此，层次结构中模型的数量 $L$ 取决于性能研究的目标。

这种自顶向下逐步的层次化性能建模方法，例如，在系统的设计和开发阶段可能很有用。每个指定步骤对应一个设计选择，例如，在分组交换节点中定义缓冲区策略。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_217_0.png)

#### 8.2.1. 分布式系统的层次化建模

在 $L=3$ 的情况下，使用 HM 定义我们简单局域网分布式系统模型的应用在图 8.2a-8.2c 中给出。起始模型（模型 1）由一组应用进程 $\{ A_1, \dots, A_{i_2}, \dots, A_{i_3}, \dots \}$ 和一个通信子系统特征（见图 8.2a）。不同节点之间交换的消息通过交换消息进行协作。在此模型（$L=1$）中，通信子系统被假定负责将消息从源节点传递到接收器，简单地由描述数据传输延迟的单服务器队列表示。通过首次应用指定步骤，我们定义了一个新模型（$L=2$ 模型），在该模型中，我们区分了应用程序执行数据传输所需的服务类型：*面向连接* 或 *无连接服务*。进程 $A_{i_1}$ 需要面向连接服务将其数据传输到 $A_{j,2}$，而简单的无连接服务足以满足 $A_{i,3}$ 和 $A_{j,3}$ 之间的协作。这意味着，错误检测、错误恢复和流量控制机制$^{39}$被通信系统用于为连接 $A_{i,1}$ - $A_{j,2}$ 提供所需的服务。具体来说，确认（Ack）、否定确认（Nack）和基于窗口的机制用于提供面向连接服务（见图 8.2b）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_218_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_218_1.png)





最后，通过在模型中表示分布式系统所基于的局域网（LAN）的特征，获得了详细程度最高的模型（L=3）（参见图 8.2c）。具体而言，假设我们有一个带有 k 限制服务规则的环网，它既可以表示令牌环网，也可以表示仅具有同步流量的 FDDI 网络。此外，为了模拟真实环境，假设在局域网上进行数据包传输之前对其进行排队的缓冲区具有有限大小。因此，得到的局域网模型是一种具有 k 限制服务规则的有限缓冲区轮询系统。

### 8.3. 模型分析中的 HM

HM 可应用于模型分析。请注意，要分析的模型可以通过在模型定义中应用 HM 获得（参见第 8.2 节），但也可以采用非层次方法定义。

HM 分析是一种基于不同详细程度定义的模型层次结构的自底向上方法。从最详细的模型开始：i) 通过定义模型组件集的划分，将模型分解为一组子模型；ii) 每个子模型与其余组件隔离进行分析；iii) 利用步骤 ii) 的结果，为每个子模型定义其在更高抽象级别上的聚合表示。该过程可以从这个第二个模型开始迭代应用，直到在最高抽象级别上定义的最后一个详细模型。这个最终模型通过应用经典非层次技术进行分析。换句话说，模型分析中的 HM 包括迭代这三个主要步骤：

- 1. 分解步骤。系统模型（原始模型）被分解为一组子模型。假设该模型对应于给定的抽象级别 L。
- 2. 子模型分析步骤。每个子模型与其余组件隔离进行分析。
- 3. 聚合步骤。通过利用步骤 2 的结果，为每个子模型定义聚合表示。然后，得到原始模型的聚合表示（对应于级别 L+1）：i) 通过用每个子模型的聚合表示替换每个子模型，以及 ii) 通过定义聚合子模型之间的交互。

图 8.3 给出了模型分析中 HM 应用的示例，针对 L=2。图 8.3.a 说明了由四个资源组成的通用系统模型（L=2 模型）。步骤 1 将模型分解为两个子模型 A 和 $A_2$，如图 8.3.b 所示。步骤 2 分析子模型 A，保持隔离（A 保持不变）。步骤 3 定义了新的聚合模型，由 A（保持不变）、表示子模型 $A_2$ 的聚合组件以及它们之间的交互组成，如图 8.3.d 所示。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_220_0.png)

图 8.3. a) 原始模型，b) 分解模型 c) 子模型分析，d) 聚合模型。

表 8.1. 求解技术的可能组合。

| | I | II | III | IV |
|---|---|---|---|---|
| 子模型分析 | 解析 | 解析 | 仿真 | 仿真 |
| 聚合模型分析 | 解析 | 仿真 | 解析 | 仿真 |

在每个迭代步骤中，可以应用各种求解技术来分析模型及其子模型。仅考虑一个详细程度的 HM，即 L=2，表 8.1 列出了子模型分析和最终模型求解中各种求解技术的可能组合。在这种情况下，在两个求解步骤中（即隔离子模型分析和整个系统求解），可以使用表 8.1 中概述的各种组合的解析技术和仿真技术。

子模型求解是 HM 的一个基本方面，因为它由此决定了效率和精确性。事实上，只有当聚合步骤准确执行时，各种抽象级别的模型才会等效。此外，子模型求解成本是求解过程中的一个基本步骤，因为它决定了整个求解成本。出于这些原因，解析技术应在子模型求解步骤中提供求解精度和计算成本之间的最佳折衷。Balsamo 和 Mirandola^3 表明，组合 II（即混合仿真）是 HM 方法论中系统分析最有前景的技术，并确定了一些影响 HS 在 HM 中适用性的标准。特别是，混合仿真的适用性标准，或者说 HS 比纯仿真更合适的情况，取决于以下因素：^3

- a) 要估计的性能指标类型：如果我们关注的是全局指标，即针对整个网络，那么我们需要考虑下面的其他因素（即 b-g），而如果我们关注的是局部于某个节点（非聚合网络中的节点）的性能指标，那么我们可以先验地说 HS 比 PS 更合适。
- b) 原始网络中服务速率取决于负载的服务中心数量少，可保证良好的 HS 性能。
- c) 聚合子网络数量少会提高 HS 性能。
- d) 当要聚合的子网络相同时，HS 是有效的。
- e) 当要聚合的子网络尺寸较大时，HS 是有效的。
- f) 网络的（近）可分解性保证了良好的 HS 性能。
- g) 特定的聚合过程可能进一步提高 HS 性能。

#### 关于分解步骤的说明。

执行分解步骤存在多种标准（例如 d、e、f）。系统的可分解性特征起着特殊作用。非正式地说，如果可以将系统划分为子系统，使得每个子系统内部的交互远高于子系统之间的交互，则该系统称为可分解。具体而言，如果系统由完全独立的子系统组成且可以单独分析，则该系统称为完全可分解（CD）。当子模型之间的交互（远）弱于子模型组件之间的交互时，该系统称为近似完全可分解（NCD）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_222_0.png)

图 8.4. 可分解网络示例。

为了澄清这些概念，让我们考虑图 8.4 中所示的排队模型，其中已识别出两个相同的子模型 Sub1 和 Sub2。在子模型 Sub1（Sub2）中，一个作业以概率 p 到达子模型 Sub2（Sub1），而以概率 (1 - p) 保留在 Sub1（Sub2）中。通过降低 p 值，Sub1 和 Sub2 之间的交互变得更松散，因此网络表现出可分解性属性。当 p = 0 时，网络是完全可分解的，即由两个不同的子网络组成。相反，通过增加 p 值，Sub1 和 Sub2 之间的交互变得更强。例如，当 p = 0.9 时，两个子网络 Sub1 和 Sub2 紧密连接，网络不表现出可分解性属性。

Courtois [3.6] 表明，对于通用马尔可夫网络，基于聚合和分解的近似解具有有界误差 \(\epsilon\)，该误差取决于子系统之间的最高耦合级别。因此，\(\epsilon\) 的低值表示 NCD 系统。显然，子系统划分的选择对于获得具有小 \(\epsilon\) 的分解至关重要。

#### 关于聚合步骤的说明。

聚合步骤包括定义聚合组件及其交互。由此获得的新模型称为聚合模型。当原始模型和聚合模型具有相同的行为时，即分析它们在某些性能指标方面得到相同的结果，则使用“精确聚合”这一术语。在这种情况下，两个模型是等效的。文献中已针对包括同质马尔可夫过程 [3.4.6] 和积形式排队网络 [3.1.3] 在内的模型类提出了精确聚合技术。在后一种情况下，存在一个被称为 Norton's 的定理。



定理或等效流定理，3, 12 这使我们能够精确定义聚合组件及其交互作用，从而利用对孤立模型分析所获得的结果。在此情况下，排队网络被分解为一组子网络，每个子网络都被替换为所谓的“流等效”服务中心，该中心代表子网络的聚合行为。聚合服务中心的服务速率取决于中心中的客户数量，并通过评估相应子网络的吞吐量来获得。

精确聚合技术只能应用于有限类别的模型。最常用的聚合模型基于“流等效”原则的使用，即使感兴趣的网络不满足乘积形式的约束。在此情况下，我们定义一个聚合节点，其服务速率模拟孤立分析的子模型的吞吐量。然而，在此情况下，引入了一个必须评估的近似误差。

在接下来的章节中，通过利用标准 a)–g)，我们调查 HM 和 HS 在我们案例研究分析中的有效性。

#### 8.3.1 分布式系统模型分析中的 HM 和 HS

在本节中，我们应用层次化方法论来分析分解阶段获得的分布式系统模型（参见图 8.2c）。目的是估计面向连接流量的端到端性能指标。为执行 HM 方法的步骤，我们使用前一节概述的标准 a)–g)。具体而言，这些标准指示如何将整个系统的模型划分为子模型，以及如何高效地执行聚合阶段。

##### 分布式系统分解

为将 HM 方法论应用于图 8.2c 所示模型的求解，我们需要识别子模型的划分，聚合其中一些或全部子模型，并求解由此获得的聚合模型，以便计算网络性能指标。首先，我们执行划分阶段。

分布式系统模型被划分为两个子系统：一个（S^(i)）包括 MAC 协议和无连接流量源，另一个（S^(ii)）包括受控流量源以及流量和错误控制机制，参见图 8.5。

S^(i) 具有大尺寸和高水平的结构复杂性，因此满足第 8.3 节中的标准 d) 和 e)。

为获得聚合模型，我们首先孤立地求解子模型 S^(i)，然后用单个聚合节点（聚合 S^(i)）替换它。最终模型由聚合 S^(i) 和 S^(ii) 组成，并通过仿真求解以获得系统性能指标。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_224_0.png)

图 8.5. 模型分解。

##### 分布式系统子模型分析

子模型求解步骤通过分析技术执行，利用文献中已知的求解方法来确定 MAC 性能。13 具体而言，我们使用用于分析轮询系统的算法。40 对于前一节描述的网络模型，即具有 k 限制服务规则的有限缓冲区轮询系统，没有精确解，因此为了求解它，我们扩展了 Tran-Gia 和 Raith 43 针对具有 1 限制服务规则的有限缓冲区轮询系统所提出的算法。13

![](img/ee6f45e0bb55740277c3dd78c38f2d88_224_1.png)

图 8.6. 轮询模型。

图 8.6 显示了我们的 MAC 协议模型。具体而言，服务器（即，令牌循环服务 $K$ 个队列 $\{Q_1, Q_2, \dots, Q_K\}$。服务器从 $Q_i$ 切换到 $Q_{i+1}$ 所需的时间间隔 $S_i$（切换时间）是常数，且仅取决于 $Q_i$ 和 $Q_{i+1}$ 之间的物理距离。我们假设一种门限 $k$ 限制服务规则，即服务器在一个周期内在 $Q_i$ 花费的时间 $Sp$ 取决于服务周期开始时（即令牌到达车站时刻）排队在该车站的数据包数量 $N_i$。具体而言，服务周期在服务 $\min\{k, N_i\}$ 个数据包后结束。周期长度 $C_i$，即服务器连续到达 $Q_i$ 之间的时间间隔，满足以下关系：

$C_i = \sum_{s=1}^K Sp_i + \sum_{s=1}^K J_s$.

按照速率 $\lambda_i$ 的泊松过程到达 $Q_i$ 的数据包被存储在大小为 $s$ 的有限缓冲区队列中，并按 FIFO 顺序服务。

通过利用任意算法，可以推导出任意时刻 $Q_i$ 中数据包数量的稳态分布，即 $\{p_i(0), p_i(1), \dots, p_i(s)\}$。最后，从 $\{p_i(0), p_i(1), \dots, p_i(s)\}$ 可以轻松获得丢包概率 $P_t(i)$ 和平均访问延迟 $E[R_i]$。$Q_i$ 处的丢包概率通过注意到，由于 PASTA 特性，可推导得出。

$P_t(i) = p_s(s)$,

而，根据 Little 定理，可得

$E[R_i] = \sum_{k=i}^s k \cdot p_i(k) [\lambda_i - (1 - P_t(i))]$.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_225_0.png)

图 8.7. 聚合模型。

##### 分布式系统子模型聚合

一旦子系统 $S^{(i)}$ 求解完成，我们就定义其聚合表示（聚合 $S^{(i)}$）。

我们考虑两种类型的聚合节点。第一种基于等效流定理经典定义，使得聚合节点具有指数服务时间分布、无限服务器（IS）以及等于 $S^{(i)}$ 中作业驻留时间的平均服务时间，即前一小节推导的 $E[R]$；此聚合节点将被称为 *聚合* $\tilde{IS}$。这样，单个车站与数据包之间的相关性未被测量。定义聚合节点的另一种方法基于观察 MAC 行为。对于每个车站 $i$（$i=1,\dots,K$），我们可以观察到车站接收服务的时期（*服务周期*）以及等待服务器的时期（*串访周期*）。在车站服务周期内，其数据包使用 FIFO 门限 $k$ 限制服务规则进行服务。这种情况可以由单个队列建模，具有泊松到达、服务时间等于 $7s$、FIFO 门限 $k$ 限制服务规则和服务器度假。* 度假的持续时间 $V$ 等于车站串访周期，即其他车站的服务周期之和加上车站之间的切换时间：

$V = \sum_{j \neq i} S_p + \sum_j S_j$ .

我们将这种第二种类型的聚合节点命名为带度假的 FIFO。这种表示似乎最现实地建模了轮询系统。此外，我们可以考虑车站中单个排队数据包之间的相关性。

通过在原始模型中替换 $S^{(i)}$ 的聚合表示，我们最终获得图 8.7 所示的聚合模型，该模型可以通过计算复杂度降低的仿真分析求解。

### 8.4. 纯仿真与混合仿真

在上一节中，我们描述了 HM 方法论在求解第 8.2 节概述的分布式系统模型中的应用。具体而言，子模型和聚合模型的求解是通过应用混合仿真获得的。该技术已被多位作者使用。几乎没有任何作品分析相对于经典仿真技术的成本效益和准确性。本节分析了使用结构化模型（参见第 8.3.1 节）的混合仿真相对于直接使用仿真（*纯仿真，PS*）来研究非结构化模型（参见图 8.2a）所获得的优势（在降低计算复杂性方面）。HS 与 PS 之间的比较将基于多个实验，改变网络参数。

#### 8.4.1 比较标准

我们在相同执行时间下获得的性能指标估计的准确性方面比较 HS 和 PS。换句话说，对于两层模型层次结构（参见第 8.3 节），我们在 HM 中应用 HS，



以及原模型中的PS。

为了定义通过（混合或纯）仿真分析获得的估计值的准确性度量，让我们简要回顾给定性能指标的置信区间定义。通过仿真获得的性能指标X（例如，吞吐量、平均访问延迟、服务器利用率）的估计可以用以下置信区间表示：28,29

[ \bar{X} \pm z_{\alpha/2} \bar{\sigma}/\sqrt{n} ]

其中 \bar{X} 表示 X 的样本均值，\bar{\sigma} 是 X 的估计标准差，n 是样本维度，即仿真实验中对 X 进行的独立同分布观测的数量，而 z_{\alpha/2} 表示自由度为 n-1 的标准正态（或 t-学生）分布的 (1-\alpha/2) 分位数，\alpha \in [0,1]。值 (1-\alpha) 表示置信水平。置信区间的宽度随后是 \bar{X} 准确性的度量，它是比值 \bar{\sigma}/\sqrt{n} 的函数。由于混合仿真需要对聚合模型进行仿真，为了评估 HS 的有效性，我们必须考虑聚合过程对该比值 (\bar{\sigma}/\sqrt{n}) 的影响。一些初步结果表明，在相同执行时间下，与 PS 相比，HS 导致观测数量 n 增加。然而，也观察到，在聚合模型的仿真中，标准差 \bar{\sigma} 是近似的，因此，HS 中聚合对置信区间宽度的影响必须仔细研究。

在下一小节中，将比较非结构化模型和聚合模型仿真所得结果，既包括执行时间节约，也包括通过测量引入的近似误差。请注意，HM 中的 HS 包含两个步骤，其执行时间取决于原模型中子模型的解析聚合以及聚合模型的仿真。

### 8.4.2 结果

待分析的模型如图 8.2c 所示。两个站之间的分组传输由 MAC 协议控制，可能受到流量控制和差错控制，如果检测到错误，则进行重传。对传输介质的访问由轮询策略调节，共享传输介质的站点数量 K 在 4、10 和 20 之间变化。各轮询站点具有相同的参数（对称系统）。我们通过参考实际情况（例如 FDDI 网络）来确定这些参数。服务时间服从常数分布，可以通过考虑消息长度与网络容量之比来得到。所考察网络的容量（C）等于 100 Mbit。因此，由于分组长度（L）等于 1000 bit，单个分组（即传输时间）的服务时间为 10 微秒。最大距离为 25 km，因此最大切换时间是通过将该距离除以信号传播时间（等于每秒 200000 km）得到的。19 流量控制机制使用等于 8 个分组的窗口 W。19 关于差错控制，我们假设在一个比特上检测到错误的概率（即比特误码率）等于 10E-05；因此，发现一个带有错误的分组的概率为 p = 0.01。k-限制规程由 k 的值表征，使得 k > W，具体我们选择 k = 10，队列的大小 s 设置为满足关系 s > k，具体 s = 12。数据报应用程序（即需要无连接服务的应用程序）生成的流量，相对于介质容量（称为提供负载）OL 归一化，具有以下值：0.2、0.5、0.8。根据 OL 值，我们计算由节点(i)生成的数据报流量的到达率 λ。事实上，λi = (U/K) (c - OL) / Li。最后，经过流量控制的流量到达率被选择，以导致窗口关闭。*

##### OL = 0.2
| 置信区间 | 百分比宽度 |
|---|---|
| 0.057 ... 0.070 | 23.2 |
| 0.059 ... 0.072 | 19.5 |
| 0.055 ... 0.069 | 22.6 |

##### OL = 0.8
| 置信区间 | 百分比宽度 |
|---|---|
| 0.02221 ... 0.0245 | 9.8 |
| ... 0.029 ... 0.0315 | 7.2 |
| 0.0257 ... 0.0277 | 7.3 |

##### OL = 0.5
| 置信区间 | 百分比宽度 |
|---|---|
| 0.034 ... 0.0425 | 20.9 |
| ... 0.041 ... 0.048 | 14.5 |
| 0.0336 ... 0.0402 | 18.0 |

图例：
- PS
- HS1
- HS2

图 8.8. 20 个站点网络（每次复制 200 次观测）的置信区间宽度比较。

* 光纤上的比特误码率远低于此值，但基于双绞线或铜线的 FDDI 更便宜的实现具有更高的比特率。

我们使用 IBM/RESQ38 来求解所考察模型的仿真解。我们通过应用独立复制法，对每个实验重复 30 次复制，并将成功传输的分组观测数量从每次复制 50 变化到 100 再到 200，来估计稳态性能指标。性能指标以 90% 的置信水平计算，并带有一个初始去极化，它消除了 10% 的事件。对于每组参数，仿真通过变化随机数生成器的种子来进行。28,29

| OL = 0.2 | | | OL = 0.8 | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 置信区间 | | 百分比宽度 | 置信区间 | | 百分比宽度 | | |
| 0.05342 | 0.06578 | 20.5 | 0.0228 | 0.0247 | 8.1 | | |
| | 0.062 | 0.0747 | 17.2 | | 0.0329 | 0.0349 | 5.7 |
| 0.0519 | 0.06702 | 25 | | 0.0277 | 0.030 | 7.7 | |
| OL = 0.5 | | | | | | | |
| 置信区间 | | 百分比宽度 | | | | | |
| 0.035 | 0.0459 | 22.9 | | | | | |
| | 0.0454 | 0.0526 | 13.2 | | | | |
| 0.0344 | 0.0426 | 21.3 | | | | | |

图 8.9. 10 个站点网络（每次复制 200 次观测）的置信区间宽度比较。

在图 8.8-8.10 中，我们展示了比较 PS 和 HS 对两种聚合类型所得的一些结果，既包括近似误差（图 8.8-8.9），也包括 CPU 时间节约（图 8.10）。所考虑的性能指标是流量控制流量的吞吐量（对于访问延迟，考虑聚合节点 1）。图 8.8.1 和 8.9 显示了使用 PS（实线）、使用 HS 且聚合节点为 IS（HS1，虚线）以及使用 HS 且聚合节点为带服务器休假的 FIFO-k-limited（HS2，点线）所获得的置信区间宽度。图 8.8 和 8.9 分别显示了 20 个站点和 10 个站点的结果。列 "% width" 中的值表示相对于区间中心值归一化的置信区间宽度。使用较少的网络站点或每次复制较少的观测数量也得到了类似结果。28 图 8.10 显示了所考虑的不同网络配置中 PS 和 HS* 执行时间的比率。可以看出，两种聚合程序在从 PS 过渡到 HS 时都能显著节省执行时间。这种节约随聚合子网络的规模和使用量的增加而增加。例如，如果我们在轮询中考虑四个站点，并且在聚合模型中子模型 \( S_l^0 \) 由 IS 节点表示，则节约因子分别为 \( OL = 0.2, 0.5, 0.8 \) 时的 5、7、11；而如果在原模型中有 20 个站点，则节约分别为 \( OL=0.2, 0.5, 0.8 \) 时的 8、10、15。最大节约是使用 IS 节点的聚合，而当存在带服务器休假和 k-限制服务规程的 FIFO 聚合节点时，节约较少，因为在仿真中此类节点的管理成本较高。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_230_0.png)

图 8.10. 按 CPU 时间节约比较聚合。

另一方面，对于聚合程序引入的误差，我们观察到第二种聚合节点定义（即 HS2）的性能更好，见图 8.8-8.9。此外，随着网络利用率的增加，近似误差也会增加。这种误差与由于站点缓冲区容量有限而导致分组丢失概率的估计有关。在解析解中，此值始终非常低，而在仿真中，此概率并不可忽略，并且随网络利用率的增加而增加。因此，随着网络利用率的增加，近似误差也随之增加。

* 对于 HS，两种类型的聚合节点都予以考虑。





### 8.5. 最后评论

分层建模是一种基于分解与聚合方法的标准性能建模技术，该技术可同时应用于模型定义和模型分析。

在模型分析中，该技术从代表系统的排队模型出发，将模型分解为子模型，其中每个子模型对应模型队列的一个子集。

然后用一个代表适当模型行为（即服务规则、到达率等）的单个节点替换一个（或多个）子模型。

得到的模型（聚合模型）以较低的计算复杂度求解。

有几个方面使得HM明显优于非结构化方法。

首先，复杂系统的分析被简化为对更简单、更小模型的求解。

因此，通过使用适当数量的层次，解的空间和时间复杂度可以大幅降低。

在分层方法论的第2阶段（子模型求解）和第3阶段（聚合模型求解）中使用多种解法来求解子模型的可能性也至关重要。

特别是，混合仿真技术是模型分析中最有前景的技术。

混合仿真潜在的加速结果源于这样一个事实：子模型只需在仿真的一小部分中求解，以创建其聚合表示。

然后在整个模型的仿真中，当客户通过子模型时可能发生的大量事件被仅两个事件所取代：客户从复合队列的到达和离开。

最后，使用HM和HS的另一个优势是，可以利用系统结构来识别合适的分区，这有助于减少聚合阶段需要求解的子模型数量。

例如，如果模型有若干相似或对称的子模型，这可能会降低求解此类子模型的成本。

总结，HM分析具有以下优势：

- 复杂模型的分析被简化为对维度更小的模型的分析。
- 可以在层次结构的不同级别定义不同的性能目标
- 可以在HM分析算法的第2步和第3步应用不同的求解技术（参见第8.3节）。
- 可以通过利用模型本身的结构来执行模型分解。

HM方法论和HS技术有时已用于计算机网络问题的分析。

然而，这些技术的优缺点尚未与纯仿真进行分析对比。

在这里，我们展示了与非结构化方法相比，HM方法论和HS技术在评估简单分布式系统性能方面的优势。

所得结果表明，使用结合分析和仿真技术来求解模型，使我们能够比使用纯分析模型和求解技术更详细地研究系统。

此外，与仅使用仿真相比，执行成本更低。

事实上，比较HS和PS突出了与全局模型仿真相比，聚合模型仿真所关联的执行时间节省，以及这种节省如何取决于聚合子模型的大小和所使用的聚合过程。

此外，聚合过程会影响近似误差。

当聚合过程应用于基于研究本身分析的模型时。

在我们考察的情况下，如果目标是最大限度降低成本，则应使用定义带有IS的聚合节点的过程；而如果我们希望保持近似误差较低，则应使用定义FIFO k-limited服务器度假聚合节点的过程。

根据本章所呈现的结果，这些技术（即HM和HS）可以成功地用于解决一些重要的网络问题，例如分析用户移动性对无线网络架构的影响。

无线网络基于通过有线网络互连的一组基站。

每个基站控制一个小型蜂窝环境（小区），小区内的无线终端通过无线电终端与该小区所指的基站通信。

无线终端可以是静态的（即，此类终端始终保留在同一小区内），也可以是动态的（即，控制此类终端传输的基站在长期内会变化）。

使用纯仿真技术分析无线网络，随着小区数量的增加，会迅速变得难以处理。

在这种情况下，分层建模方法和混合仿真是一种合适且成本效益高的方法，用于评估不同类型无线终端所体验的服务质量。

有两个主要特点使得HM和HS技术具有吸引力。

首先，系统由大量结构相同的小区组成。

其次，小区之间的交互（这些交互由执行切换操作的动态资源引起）通常较弱，即小区只能与少数其他小区交互。

因此，该系统的模型可以分解为大量表现出相同行为且具有弱交互（近似可分解性属性）的子模型。

### 8.6. 参考文献

- 1. ANSI, FDDI令牌环介质访问控制, (ANSI X3.139, 纽约, 1987).

- 2. K. BAGCHI, P.DAS AND B.BHAUMIK, 微处理与微编程. 16, 277 (1985).

- 3. S. BALSAMO, G. IAZEOLLA, IEEE软件工程汇刊 8, 298 (1982).

- 4. S. BALSAMO, M. CAPPUCCIO, L. DONATIELLO, R. MIRANDOLA, 在: 第2届国际性能混合仿真建模会议论文集 SCS 90, (加拿大卡尔加里 1990), 30-37.

- 5. S. BALSAMO, R. MIRANDOLA, 技术报告 RI.95.10, (计算机科学实验室, 罗马托尔维加塔大学, 1995年7月).

- 6. F. BASKETT, M.K. CHANDY, R.R. MUNTZ, F.G. PALACIOS, ACM期刊 22, 248 (1975).

- 7. P. BERTOLAZZI, G. GALLAGER, 数据网络, (Prentice-Hall International Inc., 新泽西州恩格尔伍德克利夫斯, 1992).

- 8. A. BLUM, L. DONATIELLO, P. HEIDELBERGER, S.S. LAVENBERG, E. MAC NAIR, 在: 性能分析建模技术与工具国际会议论文集, (INRIA, 1984), 1-18.

- 9. S. C. CHOW, W.J. PAUL, 性能评估 5, 175 (1985).

- 10. J.C. BROWNE, 等, IEEE论文集 63, 966 (1975).

- 11. BUZEN J.P., ACM通信 16, 527 (1973).

- 12. K.M. CHANDY, U. HERZOG, L. WOO, IBM研究与开发期刊 1, 36 (1975).

- 13. M. CONTI, E. GREGORI, L. LENZINI, "城域网", 在: 通信协议、建模与性能评估, (LNCS, Springer-Verlag, 柏林, 1993), 729, 81. Donatiello and R. Nelson (Springer Verlag, 柏林, 1993), 729, 81.

- 14. A.E. CONWAY, IEEE JSAC, 9, 1 (1991).

- 15. P.J. COURTOIS, ACM通信 18, 337 (1975).

- 16. P.J. COURTOIS, 可分解性：排队与计算机系统应用 (Academic Press, 纽约, 1977).

- 17. D. FERRARI, G. SERAZZI, A. ZEIGNER. 计算机系统的测量与调优 (Prentice Hall, 新泽西州恩格尔伍德克利夫斯, 1983).

- 18. J. FROST, W.W. LAURE, K.S. SHANMUGAN, IEEE JSAC, 6, 146 (1988).

通信系统性能指标预测的高效求解技术综述。重点在于混合建模和方差缩减技术的使用。





- 19. O. GIHR, P. KUEHN, "计算机和通信网络中新服务的建模" in 计算机网络与性能评估 edited by T. Hasegawa, H. Takagi, Y. Takahashi (Elsevier 1985)
- 20. J.L. HAMMOND, P.J. O'REILLY, 局域网计算机性能分析 (Addison-Wesley, 1986).
- 21. P.G. HARRISON, N.M. PATEL, 通信网络和计算机体系结构性能建模 (Addison-Wesley Publishing Company, 1993).
- 22. P. HEIDELBERG, S.S. LAVENBERG, IEEE Trans. Comput., 33, 1195 (1984).
- 23. H. KISHI, NISHIDA, T. YOKOHIRA, H. MIYAHARA, Proc. IEEE 78, 442 (1990).
- 24. R. JAIN, 计算机系统性能评估的艺术 (Wiley, New York, 1991).
- 25. K. KANT, 计算机系统性能评估导论 (McGraw Hill Int. Editions 1992).
- 26. L. KLEINROCK, 排队系统，1 (Wiley, New York, 1975).
- 27. L. KLEINROCK, 排队系统，2 (Wiley, New York, 1976).
- 28. S.S. LAVENBERG, 计算机性能手册 (Academic Press, New York, 1983).
- 29. A.M. LAW, W.D. KELTON, 仿真建模与分析 (McGraw Hill, New York, 1982).
- 30. E.D. LAZOWSKA, J.L. ZAHORJAN, G.S. GRAHAM, K.C. SEVCICK, 定量系统性能 (Prentice Hall, NJ, 1984).
- 31. V.K. LI, X. Qiu, Proc. IEEE 83, 1210 (1995).
- 32. R. MIRANDOLA, 用于评估处理和通信系统性能的分层模型, (博士论文, 计算机科学实验室, 罗马托尔维加塔大学, 1991).
- 33. M. MURATA, H. TAKAGI, IEEE Trans. Commun., 36, 1022 (1988).
- 34. M. REISER, S.S. LAVENBERG, J. ACM, 27, 313 (1980).
- 35. J.G. SANTHIKUMAR, R.G. SARGENT, Oper. Res., 31, 6, 1030 (1983).
- 36. C.H. SAUER, K.M. CHANDY, 计算机系统性能 (Prentice Hall, 1981).
- 37. K.W. ROSS, 宽带电信网络多服务丢失模型. (Springer Verlag, TNCS 系列, London, 1995).
- 38. C.H. SAUER, E. MACNAIR, 计算机通信系统仿真 (Prentice-Hall, Inc. Englewood Cliffs, NJ, 1983).
- 39. M. SCHWARTZ, 电信网络 (Addison Wesley 1987).
- 40. H. TAKAGI, ACM Comp Surveys 20, 5 (1988).
- 41. M. TAMENGEM, AND K. SAUER, IEEE JSAC, 9, 271 (1991).
- 42. P. TRAN-GIA, T. RAITH, Perf. Eval., 9, 1 (1988).

## CHAPTER 9

## 用于测量并行化通信子系统替代进程架构性能的框架

Douglas C. Schmidt and Tatsuya Suda

### 9.1. 引言

VLSI 和光纤技术的进步正在将性能瓶颈从底层网络转移到通信子系统。通信子系统由协议任务和操作系统机制组成。协议任务包括连接建立和终止、端到端流量控制、远程上下文管理、分段/重组、解复用、错误保护、会话控制和表示转换。操作系统机制包括进程管理、基于时间的流量控制和 I/O 事件通知、调度以及层间上下文切换。协议任务和操作系统机制共同支持由协议任务组成的通信协议栈的实现和执行。

在多处理器平台上并行执行协议栈是提高协议处理性能的一种有前景的技术。然而，只有当并行性带来的加速比超过并行处理相关的上下文切换和通信开销时，才有可能实现显著的性能提升。当执行中的进程自愿或非自愿地释放其关联的处理单元（PE）时，就会触发上下文切换。取决于底层操作系统和硬件平台，上下文切换

![](img/ee6f45e0bb55740277c3dd78c38f2d88_236_0.png)

图 9.1：进程架构组件及其相互关系

可能需要数十到数百条指令来刷新寄存器窗口、内存缓存、指令流水线和地址转换后备缓冲器。同步开销源于锁定机制，这些机制将对共享对象（如消息缓冲区、消息队列、协议连接记录和解复用映射）的访问串行化，这些共享对象在协议处理过程中使用。

已有多种进程架构被提出作为网络协议通信子系统的基础^3,4。进程架构有两种基本类型：基于任务的和基于消息的。基于任务的进程架构是通过将一个或多个 PE 绑定到协议功能单元（如表示层格式化、传输层端到端流量控制和网络层分段与重组）而形成的。在这种架构中，通过在独立的 PE 中执行协议任务，并在任务/PE 之间传递数据消息和控制消息来实现并行性。相比之下，基于消息的进程架构是通过将 PE 绑定到由协议处理任务和网络接口形成的数据对象和通信通道而构成的。在这种架构中，通过在独立的 PE 上同时传输多个数据消息和控制消息，使其通过一堆协议任务来实现并行性。

协议栈（如 TCP/IP 协议栈和 ISO OSI 7 层协议栈）可以使用基于任务或基于消息的进程架构来实现。然而，这两种进程架构表现出显著不同的性能特征，这些特征因操作系统和硬件平台而异。例如，在共享内存多处理器平台上，基于任务的进程架构由于操作系统和硬件的调度和缓存特性，往往表现出较高的上下文切换和数据移动开销^5。相比之下，在消息传递多处理器环境中，基于消息的进程架构由于对共享内存、同步对象或连接上下文信息等全局资源的高延迟访问，表现出高水平的同步开销³。

现有研究通常选择单一的基于任务或基于消息的进程架构并将其孤立地进行研究。此外，这些研究是在不同的操作系统和硬件平台上，使用不同的协议栈和实现技术进行的，这使得难以有意义地比较结果。本文描述了一种面向对象框架的设计与实现，该框架支持对多种替代并行进程架构进行受控实验。该框架由多个相关控制因素组成（如协议功能、网络通信策略、应用流量特征和网络接口），从而能够精确测量使用不同进程架构并行化通信协议栈的性能影响。本文报告了在广泛可用的共享内存多处理器平台上实现的多种基于消息和基于任务的进程架构的系统性、实证性性能比较结果。

本文的组织如下：第 9.2 节概述了两种基本进程架构，并相应地对相关工作进行分类。第 9.3 节描述了我们面向对象框架中的关键组件；第 9.4 节考察了使用该框架进行的实验的实证结果；第 9.5 节提出结论性意见。

### 9.2. 替代进程架构

图 9.1 (1) 说明了进程架构的以下基本元素：

- 数据消息和控制消息 – 由一个或多个应用程序和网络设备发送和接收
- 协议任务 – 处理控制消息和数据消息的协议功能单元
- 处理单元 (PE) – 执行协议任务

有两种基本类型的进程架构以不同的方式组织这些基本元素：

- 基于任务的进程架构 – 将一个或多个 PE 绑定到协议处理任务（如图 9.1 (2) 所示）。在这种架构中，任务是主动元素，而任务处理的消息是被动元素。
- 基于消息的进程架构 – 将 PE 绑定到从应用程序和网络接口接收的控制消息和数据消息（如图 9.1 (3) 所示）。在这种架构中，消息是主动元素，而处理消息的任务是被动元素。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_238_0.png)

图 9.2：基于任务的进程架构示例

本节其余部分简要考察了每个类别中的几种替代进程架构。

#### 9.2.1. 基于任务的进程架构示例

基于任务的进程架构将进程*与一个或多个协议任务的集群相关联。基于任务的进程架构的两个常见示例是层并行性和功能并行性。这两种进程架构之间的主要区别在于协议处理任务的粒度。协议层通常比协议任务更粗粒度，因为它们将多个任务聚集在一起形成复合服务（例如，ISO OSI 传输层提供的端到端传输服务）。

如图 9.2 (1) 所示，层并行性将单独的进程与协议栈中的每一层（例如，表示层、传输层和网络层）相关联。某些协议头部和数据字段仅对协议栈层有意义。当流量流经协议栈中的一系列层时，如果每一层中的处理活动

> *本文中，术语“进程”是指在地址空间内执行的一系列指令；该地址空间可能与其他进程共享。不同的术语（如轻量级进程或线程）也已用于表示相同的基本概念。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_239_0.png)

图 9.3：基于消息的进程架构示例

以不同速率执行。

功能并行性将单独的进程与各种协议任务（如头部组成、确认、重传、分段、重组和路由）相关联。如图 9.2 (2) 所示，这些协议任务并行执行，并通过相互传递控制消息和数据消息来协调并行协议处理。

#### 9.2.2. 基于消息的进程架构示例

基于消息的进程架构将进程与消息相关联，而不是与协议层或协议任务相关联。基于消息的进程架构的两个常见示例是连接并行性和消息并行性。这些进程架构之间的主要区别在于消息被多路分解到进程的点。连接并行性将所有面向同一连接的消息多路分解到同一进程，而消息并行性将消息多路分解到任何可用进程。连接并行性使用单独的进程来处理与每个连接关联的消息。如图 9.3 (1) 所示，连接 C1、C2、C3 和 C4 导致单独的进程，这些进程并行执行与各自连接关联的协议任务栈。在一个连接中，流经协议栈的每个消息会依次调用多个协议任务。传出消息通常从应用程序进程借用控制线程，并使用它将消息护送下行协议栈。对于传入消息，网络接口或数据包过滤器通常执行多路分解操作，以确定与每个消息关联的正确进程。

消息并行性将单独的进程与每个传入或传出消息相关联。如图 9.3 (2) 所示，一个进程从应用程序或网络接口接收消息，并将该消息护送通过协议栈中的协议处理任务。与连接并行性类似，传出消息通常从发起消息传输的应用程序借用控制线程。

#### 9.2.3. 相关工作

许多研究已调查了在消息传递或共享内存平台上运行的基于任务的进程架构的性能特征。5 使用非统一访问共享内存多处理器平台上的类 ADA 会合式层并行性，测量了 ISO OSI 参考模型中多个传输层和会话层实现的性能。6 在共享内存多处理器平台上测量了表示层和传输层功能的功能并行性性能。7 在消息传递 transputer 多处理器平台上使用功能并行性测量了去分层、面向功能的传输系统的性能。

其他研究已调查了基于消息的架构的性能特征。所有这些研究都利用了共享内存平台。8 在运行 2-kernel 的单处理器平台上使用消息并行性测量了 TCP、UDP 和 IP 协议的性能。9 使用多处理器版本的 x-kernel 研究了并行化基于 TCP 和基于 UDP 的协议栈中的性能问题。4 使用消息并行性测量了 ISO OSI 协议栈的性能，主要关注表示层和传输层。10 在 System V STREAMS 的多处理器版本中使用连接并行性测量了 TCP/IP 协议栈的性能。

本文通过在共同环境中测量多个并发基于任务和基于消息的进程架构的性能，扩展了现有工作。此外，我们的实验报告了上下文切换和同步开销对连接子系统性能的影响。除了测量数据链路层、网络层和传输层性能外，我们的实验还测量表示层性能。表示层被广泛认为是高性能通信子系统中的主要瓶颈 11。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_241_0.png)

图 9.4：ASX 框架中的类别

### 9.3. 用于进程架构实验的面向对象框架

为了便于对替代进程架构进行受控实验，我们开发了一个名为“ADAPTIVE 服务执行器”（ASX）的面向对象通信框架。该框架是一个组件的集合，为通信子系统内协议栈的开发和测试提供基础设施。

本文中，“组件”一词用于指代通信子系统中精确定义的抽象。ASX 框架中的组件如下所述，包括与通信协议栈相关的类、类继承层次结构、类别和对象。

在应用了多种替代设计后，我们识别并实现了图 9.4 中所示的类别。类别是一组协作以提供一组相关服务的组件。协议栈可以通过组合以下 Stream、Concurrency 和 Protocol Configurator 类别中的组件来配置，使用 C++ 语言特性，如继承、对象组合和模板实例化：

- Stream 类别 – 此类别中的组件负责协调 Streams 的安装时和运行时配置，Streams 是层次相关的协议任务的集合，这些任务组合形成通信协议栈。
- Concurrency 类别 – 此类别中的组件负责生成、执行、同步和优雅终止使用一个或多个控制线程并发执行的协议任务。
- Protocol Configurator 类别 – 此类别中的组件负责在运行时动态地将协议任务链接到或从通信子系统的地址空间中取消链接。

图 9.4 中连接类别的线条表示依赖关系。例如，实现特定协议栈的协议特定组件依赖于 Stream 组件。反过来，Stream 组件依赖于 Protocol Configurator 组件，后者为协议组件的动态配置和重新配置提供支持。由于 Concurrency 类别中的组件在 ASX 框架的协议特定和协议独立部分中均被使用，因此它们被标记为全局修饰以简化图形。

ASX 框架有助于控制多个混淆因素，例如协议功能、并发控制策略、应用程序流量特征和 ASX 框架接口。在第 9.4 节描述的实验中，ASX 框架用于保持协议功能固定，ASX 框架允许以受控方式系统地更改进程架构。

ASX 框架借鉴了多个现有通信框架的概念，例如 System V STREAMS 12、z-kernel 8 和 Conduit 13。这些框架包含支持通信子系统灵活配置的工具。这些工具支持互连构建块协议组件（例如消息管理器、基于定时器的事件分发器、连接解复用器 8 和其他可重用协议机制 14）以形成协议栈。除了提供构建块协议组件外，ASX 框架还扩展了现有通信框架提供的功能。特别是，ASX 框架提供将协议特定功能与通信子系统的以下结构和行为特征解耦的功能：

- 用于同步对共享对象访问的锁定机制类型
- 基于消息和基于任务的进程架构的使用
- 内核级与用户级执行代理的使用

这些 ASX 框架组件简化了功能等效但具有显著不同进程架构的协议栈的开发和实验。

本节其余部分描述了 ASX 框架每个类别中的主要组件。全文中，ASX 框架中的组件使用 Booch 表示法进行说明。实心云表示对象；嵌套表示对象之间的组合关系；无向边表示两个对象之间存在链接。虚线云表示抽象类；一端带有小箭头的无向边表示两个类之间存在组合或使用关系。实心矩形表示类别，它将许多相关类组合到一个公共命名空间中。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_243_0.png)

#### 9.3.1. Stream 类别

Stream 类别中的组件负责协调一个或多个 Stream 的安装时和/或运行时配置。Stream 是应用程序在运行时与之通信以在 ASX 框架中配置和执行协议栈的对象。如图 9.5 所示，Stream 包含一系列互连的 Module 对象。Module 对象用于将协议栈分解为功能上不同的级别。每个级别实现一组相关的协议任务（例如端到端传输服务或表示层格式化服务）。

任何需要在一个或多个相关 Stream 之间对消息进行复用和/或分复用的级别，都可以使用 Multiplexor 对象进行开发。Multiplexor 是一个容器对象，提供机制，允许一组 Stream 中的 Module 之间的消息在 Module 之间路由。Multiplexor 对象可以由 Stream 开发者在安装时，以及由应用程序在运行时灵活配置。

每个 Module 包含一对 Queue 对象，用于将一个级别划分为实现特定协议任务所需的读取侧和写入侧功能。Queue 提供一个抽象域类，可以特化以针对特定域（例如通信协议栈域或网络管理 API 域）。每个 Queue 包含一个 MessageList，即消息流抽象。每个 Queue 包含一个或多个消息和控制消息，用于后续处理。相邻 Module 中的协议任务通过 Queue 类定义的统一消息传递接口交换类型消息来进行通信。

ASX 框架采用多种设计技术（例如面向对象设计模式和分层软件分解以及 C++ 语言特性（如继承、动态绑定和参数化类型））。这些设计技术和语言特性使开发者能够在不修改可复用的协议无关框架组件的情况下，将特定于协议的功能灵活地配置到 Stream 中。例如，在安装时或运行时将新的协议功能级别合并到 Stream 中涉及以下步骤：

- 1. 从 Queue 类接口继承，并在新的 Queue 子类中选择性地重写几个方法（如下文所述），以实现特定于协议的功能
- 2. 分配一个新的 Module，该 Module 包含两个特定于协议的 Queue 子类的实例（一个用于读取侧，一个用于写入侧）
- 3. 将 Module 插入到 Stream 对象的适当级别（例如，传输层、网络层、数据链路层等）

为避免重复发明术语，Stream 类别中的许多组件名称与 System V STREAMS 框架 12 中的类似组件相对应。然而，两个框架中用于支持可扩展性和并发性的技术有显著差异。如上所述，将新的特定于协议的功能合并到 ASX Stream 中是通过从现有 ASX 框架组件继承接口和实现来完成的。与 System V STREAMS 中使用的指针到函数技术相比，使用继承来添加特定于协议的功能具有更高的类型安全性。此外，ASX Stream 类重新设计并重新实现了 System V STREAMS 中使用的基于协程的“轻量级”1 服务处理机制。这些 ASX 更改通过减少死锁的机会并简化 Stream 中 Queue 之间的流量控制，使在共享内存多处理平台上更有效地使用多个 PE 成为可能。本节其余部分讨论 ASX Stream 类别的主要组件：Stream 类、Module 类、Queue 类和 Multiplexor 类。

1 轻量级进程在运行时堆栈上执行，该堆栈也由其他进程使用。这使得编程变得复杂，并增加了死锁的潜在可能性，因为轻量级进程可能无法挂起执行以等待资源可用或事件发生10。

##### 9.3.1.1. STREAM 类

STREAM 类定义了与 Stream 的应用程序接口。STREAM 对象提供双向 get/put 样式接口，允许应用程序访问包含一系列互连 Module 的协议栈。应用程序通过构成 STREAM 对象的 Module 堆栈发送和接收数据及控制消息。此外，STREAM 类实现了 push/pop 样式接口，使应用程序能够通过插入和删除特定于协议的 Module 类对象在运行时配置 Stream。

##### 9.3.1.2. Module 类

Module 类定义了协议栈中一个不同的协议功能级别。Stream 通过将 Stream 中的每个 Module 对象与两个相邻的 Module 对象（一个“上游”和一个“下游”）连接起来而逐步形成。每个 Module 包含一对继承自第 9.3.1.3 节中描述的 Queue 类的对象。Module 使用其两个 Queue 子类对象来实现其双向的特定于协议的功能。Module 通过传递类型消息与其相邻的 Module 对象进行通信。通过在两个模块之间传递消息指针而不是复制数据来最小化消息传递开销。

图 9.5 中显示的 Stream_Head 和 Stream_Tail Module 对象在首次打开 Stream 时自动安装。这两个 Module 解释在运行时通过 Stream 的预定义 ASX 框架控制消息和数据消息。此外，Stream_Head Module 在应用程序和 Stream 之间提供同步消息排队接口。Stream_Tail Module 的读取侧将来自网络接口（或来自伪接口，例如环回设备）的传入消息转换为规范的内部消息格式。这些消息随后由 Streams 子系统中的高级别组件传递给应用程序。Stream_Tail Module 的写入侧将传出消息从其内部 Stream 格式转换为适当的网络消息格式，并将消息传递给网络接口。

##### 9.3.1.3. Queue 抽象类

Queue 抽象类⁴ 定义了一个接口，子类继承并选择性地重写该接口以在 Module 中提供读取侧和写入侧协议功能。Queue 类是一个抽象类，因为其接口定义了以下四个纯虚方法（open、close、put 和 svc）。通过将 Queue 定义为抽象类，协议无关组件（例如消息对象、消息列表和消息队列）可以由 Stream 框架操作，这些组件与继承并使用这些组件的特定于协议的子类（例如实现数据链路、IP、TCP、UDP 和 XDR 协议的子类）解耦。这种解耦增强了组件复用性并简化了协议栈的开发和配置。

⁴C++ 中的抽象类提供包含至少一个纯虚方法的接口。纯虚方法仅提供接口声明，而不提供方法的任何实现或默认定义。抽象类的子类必须为所有纯虚方法提供定义，然后才能实例化子类的任何对象。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_246_0.png)

图 9.6: 调用 put 和 svc 方法的替代方法

`Queue` 类中的 `open` 和 `close` 方法可以通过继承进行特化，以分别执行初始化和终止特定于协议的对象所需的活动。这些活动分配和释放资源，例如连接控制块、I/O 描述符和异步 I/O 处理程序。当 `Module` 被插入或从 Stream 中移除时，ASX 框架会自动调用 `Module` 的写入侧和读取侧 `Queue` 子类对象的 `open` 或 `close` 方法。

`Queue` 中的 `put` 方法由相邻 `Module` 中的 `Queue` 通过传递消息来调用。`put` 方法相对于其调用者以*同步*方式运行，通过从调用其 `put` 方法的 `Queue` 借用控制线程。此控制线程通常源自应用程序的上游、处理网络接口设备中断的进程的下游，或源自 `Stream` 内部的事件分发机制（例如定时器驱动的回调队列实用程序），以在面向连接的传输协议中触发重传。

`Queue` 中的 `svc` 方法可以特化为与其 Stream 中其他 `Queue` 相对于*异步*执行特定于协议的处理。`svc` 方法不会直接从相邻 `Queue` 调用。相反，它由与 `Queue` 关联的单独进程调用。此进程提供一个单独的控制线程来执行 `Queue` 的 `svc` 方法。该方法运行一个事件循环，等待传入消息被插入到 `Queue` 的 `MessageList` 中。`Message` 是包含 `Message::Message` 头的 `Stream` 消息。代码可以重用 `Message::List` 来排队数据消息和控制消息以供后续协议处理。当消息被插入到 `MessageList` 时，`svc` 方法将消息出队并



执行由 Queue 子类定义的协议特定处理任务。

在 put 或 svc 方法的实现中，消息可通过 Queue::put_next 方法转发到 Stream 中相邻的 Queue。put_next 调用相邻 Module 中下一个 Queue 的 put 方法。对 put 的此次调用可能会从其调用者借用控制线程并立即处理消息（即图 9.6 (1) 中所示的同步处理方式）。相反，put 方法可能会将消息入队，并将处理推迟到其 svc 方法，该方法在单独的控制线程中执行（即图 9.6 (2) 中所示的异步处理方式）。

一般来说，基于消息的进程架构在其 Queue 的 put 方法中执行协议特定的处理任务。例如，在基于 ASX 的层并行架构（Parallelism 进程架构）中，到达网络接口的消息与单独的控制线程相关联。该控制线程从预初始化进程池中获得（这些进程在图 9.6 (1) 中标记为活动对象）。传入消息被护送通过 Stream 中一系列互连的 Queue。会对相邻 Queue 中的 put 方法执行同步上调，以将消息传递给协议栈中的每个更高层级。

相比之下，基于任务的进程架构在 svc 方法的单独线程中执行其处理。这与它们在顺序控制线程中执行的 Queue 形成对比。例如，在基于 ASX 的层并行进程架构中，每个协议层都在单独的 Module 对象中实现，该对象与单独的进程相关联。从网络接口到达的消息在运行于单独进程中的 Queue 之间传递（这些进程在图 9.6 (2) 中标记为活动对象）。Stream 中的每个 Queue 在其 svc 方法中异步执行其协议特定任务。第 9.4 节说明了在共享内存多处理器平台上使用同步与异步处理来并行化通信协议栈的性能影响。

##### 9.3.1.4. 多路复用器类

多路复用器在实现分层协议栈的不同 Stream 之间路由消息。尽管分层多路复用和解复用通常不被高性能通信子系统所推崇，但大多数常规通信模型（例如 Internet 模型或 ISO/OSI 参考模型）都需要某种形式的多路复用。因此，ASX 框架提供支持该功能的机制。

多路复用器通过名为 MapManager 的 C++ 模板类实现。MapManager 类由外部标识符类型（作为映射中的搜索键）和内部标识符类型（包含与每个搜索键关联的信息）参数化。通过将特定的外部和内部标识符类型参数实例化到 MapManager 模板类中，可以形成协议特定的多路复用器。这种实例化会产生专用对象，以执行高效的 Stream 内消息路由。协议栈中常用的外部标识符包括网络地址、端口号或服务类型字段。同样，常用的内部标识符包括指向 Module 的指针或指向协议连接记录的指针。

#### 9.3.2. 并发类别

并发类别中的组件负责在运行时通过一个或多个控制线程来生成、执行、同步和优雅地终止服务。这些控制线程执行协议任务并在协议栈中的 Module 之间传递消息。以下部分概述了并发类别中的类。

##### 9.3.2.1. 同步类

Synch 类为两种基本同步机制（Mutex 对象和 Condition 对象）提供类型安全的 C++ 接口。Mutex 对象用于确保可能被多个进程并发访问的共享资源的完整性。Condition 对象允许一个或多个协作进程挂起其执行，直到涉及共享数据的某个条件表达式达到特定状态。

Mutex 对象通过定义临界区来串行化多个进程的执行，在该区域中同一时间只有一个控制线程可以执行其代码。要进入临界区，进程会调用 Mutex::acquire 方法。当进程离开其临界区时，它会调用 Mutex::release 方法。这两个方法通过原子硬件指令实现，以确保不会有两个进程同时执行原子硬件指令。自适应自旋锁使用原子硬件指令轮询指定的内存位置，直到发生以下条件之一：

- 当前拥有锁的进程会更改此位置处的值。这表示锁已释放，现在可以由自旋进程获取。
- 持有锁的进程进入睡眠状态。此时，自旋进程也会进入睡眠状态以避免不必要的轮询。

在多处理器上，自旋锁带来的开销相对较小。基于硬件的轮询不会导致系统总线竞争，因为它只影响正在对 Mutex 对象自旋的进程的本地 PE 缓存。

Condition 对象提供另一种同步机制。与自适应自旋锁 Mutex 对象不同，Condition 对象允许进程无限期地挂起自身（通过 Condition::wait 方法），直到涉及共享数据的条件表达式达到特定状态。当另一个协作进程指示共享数据的状态已更改（通过调用 Condition::signal 方法）时，关联的 Condition 对象会唤醒在该 Condition 对象上挂起的进程。新唤醒的进程随后会重新评估其条件表达式，如果共享数据已达到适当状态，则可能恢复处理。

Condition 对象同步未使用自旋锁实现。如果进程必须无限期等待特定条件变为信号状态，自旋锁会消耗过多资源。因此，Condition 对象通过睡眠锁实现，这些锁会触发上下文切换以允许另一个进程执行。第 9.4 节说明了上下文切换和同步对进程架构性能的影响。

第 9.3.1 节中描述的 Stream 类别中的组件包含最小的内部锁定机制。默认情况下，Synch 类提供的同步机制仅保护需要保护的 ASX 框架组件（例如，将消息入队到 Queue 的 Message_List、将消息多路复用到存储在 Multi_Demuxer 对象中的内部 Module 地址，或将 Event_Handler 对象注册到 Reactor）。这是一个悲观的多线程并行处理环境。这种悲观同步策略避免过度限制进程架构并发控制策略的粒度。

ASX 框架通过使用各种 Mutex 和 Condition 同步对象的组合来插装协议任务，从而使不同进程架构使用的并发控制策略可以被选择。当与参数化类型等 C++ 语言特性结合使用时，这些同步对象通过分区进程架构来帮助控制进程并发，而无需引入不可移植的控制策略代码。第 14 章举例说明了 ASX 框架同步对象如何透明地参数化到通信协议代码中。

##### 9.3.2.2. Process_Manager 类

Process_Manager 类包含一组用于原子方式操作多个控制线程的机制。通常，这些控制线程协作以实施集体操作（例如并行渲染大图像的不同部分）。Process_Manager 类还保护应用程序免受不同多线程机制（例如 POSIX 线程、MACH 线程、Solaris 线程和 Windows NT 线程）之间不可移植进程功能的影响。

Process_Manager 类提供方法（例如 suspend_all 和 resume_all），用于原子方式挂起和恢复一组协作的控制线程。此功能对于并行执行多个任务或处理多个消息的协议栈非常有用。对于



![](img/ee6f45e0bb55740277c3dd78c38f2d88_250_0.png)

图 9.7: 协议配置器类别中的组件

例如，使用层并行性进程架构实现的 Stream 由在独立控制线程中执行的 Modules 组成。在允许 Stream 中的 Queues 之间传递消息之前，至关重要的是 Stream 中的所有 Modules 必须完全互连。Process_Manager 类中的机制允许这些初始化活动以原子方式执行。

#### 9.3.3. 协议配置器类别

协议配置器类别中的组件负责在运行时动态地将协议任务链接到通信子系统的地址空间中或从中取消链接。动态链接使得无需修改、重新编译或重新启动正在运行的系统，即可配置和重新配置协议特定服务。协议配置器类别将在下文讨论。Protocol_Object 继承层次结构（图 9.7 (1)）和 Protocol_Config 类（图 9.7 (2)）。本讨论侧重于在配置应用定制协议栈的上下文中使用协议配置器类别。然而，这些组件在网络管理 16 和可配置分布式系统 17 等其他领域也很有用。

##### 9.3.3.1. ProtocolObject 继承层次结构

ProtocolObject 类是通过继承相关联的多级类型层次结构的焦点。此类型层次结构中抽象类提供的接口可由协议特定子类选择性地实现，以访问各种协议配置器功能。这些功能提供透明动态链接、协议特定 Modules 的注册、事件分离、动态调度以及对协议栈的运行时控制（例如，在运行时重新配置期间暂时挂起和恢复 Stream）。

ProtocolObject 继承层次结构将任务的协议特定部分与底层的协议独立协议配置器机制解耦。这种解耦减少了在运行时将协议栈和协议任务插入通信子系统或从中移除所需的工作。同样，通过使用纯虚方法，协议配置器确保 Protocol Object 履行提供某些配置相关信息的义务。随后，协议配置器使用这些信息在运行时自动链接、初始化、标识和取消链接协议栈中的 Modules。

ProtocolObject 继承层次结构由 Event Handler 和 SharedObject 抽象基类，以及 ProtocolObject 派生抽象类组成。这些类的功能如下概述。

- EventHandler 抽象基类 – 此基类提供一个抽象接口，用于定义和注册协议特定的处理程序，其方法会在响应事件时自动调用。典型事件包括（1）在通信端口上接收的基于 I/O 的事件，（2）由回调队列生成的基于时间的事件，以及（3）基于信号的事件。协议配置器类别会自动检测这些事件并调度预注册处理程序的关联方法。每个处理程序都作为定义协议特定方法以覆盖 EventHandler 基类接口的子类实现。

- SharedObject 抽象基类 – 此抽象基类指定了一个接口，用于将 Modules 动态地链接到通信子系统的地址空间中或从中取消链接。SharedObject 类指定了虚方法，在协议配置器提供的可重用组件与利用这些组件的协议特定 Modules 之间建立契约。

- ProtocolObject 派生类 – Protocol Object 类结合了从 EventHandler 和 SharedObject 抽象基类继承的接口。此外，此类定义了执行必要操作的方法，以在不取消链接的情况下挂起协议任务，以及恢复先前挂起的协议任务。`Queue` 类（来自第 9.3.1 节中描述的 `Stream` 类别）继承自 `Protocol_Object` 类（如图 9.7 (1) 所示）。这使得具有层次关系的协议特定 `Queues`（被分组在一起以形成 `Modules`）能够在运行时链接到 `Stream` 中或从中取消链接。

##### 9.3.3.2. Protocol_Config 类

如图 9.7 (2) 所示，`Protocol_Config` 类集成了其他 ASX 框架组件，例如 `Protocol_Repository` 和 `Reactor`。`Protocol_Repository` 是一个对象管理器，用于简化在 `Stream` 中实现协议栈所用 `Modules` 的运行时配置和管理。`Reactor` 是一个可扩展的事件分离器和事件处理程序调度器，它可移植地封装并增强各种 OS 事件分离机制的功能（例如 Windows NT `WaitForMultipleObjects` 和 UNIX `select` 和 `poll` 系统调用）。`Protocol_Repository` 和 `Reactor` 共同协作，将 `Protocol_Objects` 的协议独立和协议特定配置、分离和调度与这些对象中方法执行的协议特定功能解耦。

`Protocol_Config` 对象可在运行时用于协调包含一个或多个 `Streams` 的通信子系统的静态和/或动态配置。通信脚本指导 `Protocol_Config` 对象的初始配置及后续重新配置。通信子系统是使用配置脚本组成的。此脚本描述了一个或多个协议栈的基本属性。这些属性指定了每个动态链接模块的共享对象库位置，以及在运行时初始化每个协议栈所用的参数。通过将属性和安装参数合并到单个配置脚本中，通信子系统内 Streams 的管理得到了显著简化。此外，通过将框架提供的配置和重新配置机制与配置脚本中指定的协议特定属性和参数解耦，子系统配置也得到了简化。

### 9.4. 通信子系统性能实验

本节介绍了通过测量使用多种不同进程架构实现的协议栈的数据接收部分所获得的性能结果。实现了两种不同类型的协议栈：*面向连接* 和 *无连接*。在基于网络消息的基本进程架构中，使用了三种不同场景来并行化协议栈：*层并行性*（这是一种基于任务的进程架构），以及消息并行性和连接并行性（这是两种基于消息的进程架构）。

#### 9.4.1. 多处理器平台

所有实验均在一台否则处于空闲状态的 Sun SPARCCenter 2000 共享内存对称多处理器上进行。该 SPARCCenter 平台包含 640 MBytes 的 RAM 和 20 个超标量 SPARC 40 MHz 处理元件（PE），每个约为 135 MIPS。实验使用的操作系统是 SunOS 5.3 版。SunOS 5.3 提供多线程内核，允许多个系统调用和设备中断在 SPARCCenter 平台上并行执行 16。实验中的所有进程架构都使用独立的 SunOS 非绑定线程来执行协议任务。这些非绑定线程在 OS 进程内复用到 1、2、...、20 个 SunOS 轻量级进程（LWP）上。SunOS 内核将每个 LWP 直接映射到 PE 或内核线程。因此，对于多处理器实验，SunOS 中的 LWP 作为 PE 调度和执行单元，多个 LWP 在 SPARCCenter 的 20 个 PE 上并行运行协议任务。

SPARCCenter 平台的内存带宽约为 750 Mbits/sec。除了内存带宽外，通信子系统吞吐量还受多处理器平台的上下文切换和同步开销显著影响。调度和同步 SunOS LWP 需要内核级上下文切换。这些上下文切换会刷新寄存器并更新数据结构。这些数据结构是应用程序和转换后备缓冲区。在同一进程中运行的 LWP 之间执行这些活动大约需要 50 µsecs。在此期间，发生上下文切换的 PE 不会执行任何协议任务。

实验中同时使用了 ASX Mutex 和 Condition 对象。Mutex 对象使用 SunOS 自适应自旋锁实现，Condition 对象使用 SunOS 睡眠锁实现 16。与 Mutex 对象上的方法相比，在 condition 对象上调用的同步方法大约要贵两个数量级。例如，当没有其他 PE 争用锁时，创建或释放 Mutex 对象所需的时间为 4 µsecs。相比之下，当所有 20 个 PE 都争用 Mutex 对象时，执行锁定方法所需的时间增加到约 55 µsecs。

当没有其他 PE 争用锁时，使用 Condition 对象同步 LWP 大约需要 300 µsecs。相反，当所有 20 个 PE 都争用 Condition 对象时，执行锁定方法所需的时间增加到约 592 µsecs。Mutex 和 Condition 对象之间性能缺乏公平性是由于实现 Condition 对象方法所使用的更复杂算法造成的。此外，在 Condition 对象上执行 wait 方法会导致上下文



切换，这进一步增加了同步开销。相比之下，对使用自适应自旋锁实现的 Mutex 对象执行获取方法很少触发上下文切换。

#### 9.4.2. 通信协议栈的功能

实验中调查了两种类型的协议栈。一种基于无连接 UDP 传输协议；另一种基于面向连接 TCP 传输协议。两种协议栈都包含数据链路层、网络层、传输层和表示层。表示层被纳入实验，因为它代表了高性能通信子系统中的主要瓶颈^4,11。

无连接和面向连接的协议栈均通过子类化和参数化类型对 ASX 框架中的可重用组件进行特化来开发。如第 9.3.2.1 节所述，继承和参数化类型用于保持协议栈功能不变，同时系统地变化进程架构。协议栈中的每一层都实现为一个 Module，其读取端和写入端从 Queue 抽象类继承接口和实现。实现不同进程架构所需的同步和解复用机制使用 C++ 模板类参数进行参数化。如第 9.3.2.1 节所示，这些模板在正在测试的进程架构类型上实例化。

数据链路层协议被实现为由 DLP Module 接收的协议栈。该 Module 将从网络接口接收的网络数据包转换为 Stream 中互连 Queue 组件内部使用的规范消息格式。使用广泛可用的 ttcp 基准测试工具进行的初步测试表明，SPARCcenter 多处理器平台处理协议栈中的消息速度远快于我们 10 Mbps 以太网网络接口所能处理的速度。因此，在我们的进程架构实验中，网络接口由一个从环回模式读取消息的单个进程模拟。这种方法与文献^4,8 中使用的方法一致。

协议栈的网络层和传输层基于 BSD 4.3 Reno 版本中的 IP、UDP 和 TCP 实现。4.3 Reno TCP 实现包含 TCP 头部预测增强功能，以及 TCP 慢启动算法和拥塞避免特性。UDP 和 TCP 传输协议通过 UDP 和 TCP Module 配置到 ASX 框架中。网络层处理由 IP Module 执行。该 Module 处理 Internet Protocol (IP) 数据包的路由和分段/重组。

表示层功能在 XDR Module 中使用由 ONC eXternal Data Representation (XDR) 存根生成器生成的封装例程实现。
![](img/ee6f45e0bb55740277c3dd78c38f2d88_255_0.png)

图 9.8：基于消息的进程架构

ONC XDR 存根生成器将类型规范转换为封装例程。这些封装例程在异构处理器字节序的主机之间交换消息之前/之后对隐式类型消息进行编码/解码。ONC 表示层转换机制由一种类型规范语言（XDR）和一组库例程组成，这些库例程为内置整数类型（例如 char、short、int 和 long）以及实数类型（例如 float 和 double）实现适当的编码和解码规则。这些库例程可以组合起来，为任意复杂的用户定义复合类型（如记录、结构、联合、数组和指针）生成封装例程。ONC XDR 生成的消息明确传输封装数据，以牺牲运行时灵活性为代价提高封装性能。

为无连接和面向连接的协议栈生成的 XDR 例程将传入和传出消息转换为包含一组整数和实数值的结构的可变大小数组，反之亦然。XDR 处理涉及字节序转换，以及动态内存分配和释放。

#### 9.4.3. 进程架构的结构

本节其余部分概述了用于并行化上述无连接和面向连接协议栈的基于消息和基于任务的进程架构的结构。

##### 9.4.3.1. 基于消息的进程架构的结构

- 连接并行：图 9.8 (1) 中描绘的协议栈说明了第 9.2.2 节中概述的基于 ASX 的连接并行（CP）进程架构实现。每个进程为单个连接顺序执行数据链路层、网络层、传输层和表示层任务。协议任务被分为四个互连的 Module，分别对应数据链路层、网络层、传输层和表示层。数据处理由 CP_DLP Module 执行。该 Module 中的数据并行通过数据链路层上的数据包过滤器执行急切解复用。因此，CP_DLP Module 使用其 read-svc 方法将传入数据包解复用到适当的传输层连接。相比之下，CP_IP、CP_TCP 和 CP_XDR Module 在各自的 put 方法中同步执行处理。为了消除不必要的数据移动开销，Queue::put_next 方法在协议层之间传递消息指针。

- 消息并行：图 9.8 (2) 描绘了用于基于 TCP 的面向连接协议栈的消息并行（MP）进程架构。当传入消息到达时，由 MP_DLP::svc 方法处理。该方法管理一组预生成的 SunOS 非绑定线程。每个消息都与一个非绑定线程关联，该线程通过构成协议栈的一系列互连 Queues 同步执行消息。协议栈的每一层执行其 Queue 定义的协议任务。当消息完成一个操作时，它可以被向上传递到消息栈中的下一个相邻层，即应用程序任务。上调通过调用相邻层 Queue 中的 put 方法来执行。这个 put 方法从其调用者借用控制线程并执行与其层相关的协议任务。无连接协议栈的消息并行进程架构与用于实现面向连接协议栈的架构类似。两个协议栈之间的主要区别在于，无连接栈使用 UDP 传输功能，其复杂度低于 TCP。例如，UDP 不保证有序交付、不跟踪往返时间估计值，也不管理拥塞窗口。此外，无连接 MP_UDP::put 方法并发且独立地处理每个消息，而不显式保持消息间顺序。相比之下，面向连接 MP_TCP::put 方法使用多个 Mutex 同步对象。当来自同一连接的独立消息并行访问协议栈时，这些 Mutex 对象将对协议任务和数据结构的访问串行化。服务方法需要保护消息队列、协议连接记录、TCP 段重组和解复用表等共享资源免受竞争条件的影响。

连接并行和消息并行都通过使用 SunOS 线程特定存储^16 在消息流经协议栈时对其进行缓冲来优化消息管理。
![](img/ee6f45e0bb55740277c3dd78c38f2d88_257_0.png)

图 9.9：层并行

此优化利用了 SunOS 共享内存多处理器的缓存亲和性特性。此外，它将用于管理全局动态内存堆的同步操作成本降至最低。

##### 9.4.3.2. 基于任务的进程架构的结构

- 层并行：图 9.9 说明了实现基于 TCP 的面向连接协议栈的层并行（LP）协议架构的 ASX 框架组件。用于层并行的无连接 UDP 基础协议栈以类似方式设计。它们之间的主要区别在于，无连接传输层 Module（LP_UDP）中的读/写操作实现了更简单的 UDP 功能。

图 9.9 中每个协议层的协议特定处理在 Queue::svc 方法中执行。每个 svc 方法在与实现相应协议层的 Module 关联的独立进程中执行（例如，LP_XDR、LP_TCP、LP_IP 和 LP_DLP）。这些进程以生产者/消费者方式协作，并行处理与其特定协议层对应的消息头部和数据字段。每个 svc 方法在将消息传递给相邻 Module 编号或独立进程之前执行其协议层处理。

所有进程共享一个共同的地址空间，这消除了在相邻 Module 之间传递消息时复制消息的需要。然-



ever, 即使消息指针在进程之间传递，每个PE的数据缓存也可能被硬件缓存一致性协议失效。缓存失效通过增加SPARCCenter系统总线上的竞争程度来降低性能。此外，由于消息在PE之间传递，使用线程特定存储的内存管理优化技术（如第9.4.3.1节所述）不适用。

严格实现的层并行性将并行处理限制为仅包括可以在独立PE上运行的协议层数量。在拥有2到4个PE的平台上，这并不是一个严重问题，因为实验中使用的大多数协议栈只有4层。然而，在拥有20个PE的SPARCCenter平台上，这种方法将极大地限制层并行性利用可用处理资源的能力。为了缓解这一限制，实现了面向连接的层并行性进程架构来处理一组连接（即，每个4层协议栈5个连接，每层一个PE）。同样，无连接的层并行性进程架构被划分到5个网络接口上，以利用可用的并行性。

#### 9.4.4. 测量结果

本节介绍了使用第9.4.3节所述进程架构开发的协议栈的数据接收部分所获得的测量结果。对于进程架构和协议栈的每种组合，获得了三种类型的测量：平均吞吐量、带有同步开销的平均吞吐量。平均吞吐量测量了并行性对协议栈性能的影响。上下文切换和同步测量是为了帮助解释平均吞吐量测量的变化而获得的。

平均吞吐量是通过保持协议功能、应用程序流量和网络接口不变，同时系统地改变进程架构来测量的，以确定对性能的影响。每个基准测试运行测量处理20,000个4 kbyte运行所需的时间。此外，在每次运行开始时，通过协议栈传输了10,000个4 kbyte消息，以确保所有PE缓存都已完全初始化（处理这些初始10,000条消息所需的时间未用于计算吞吐量性能）。每个测试使用1、2、3、... 20个PE运行，每个测试重复十几次并取平均结果。重复测试的目的是确保来自内部操作系统进程管理任务的干扰量不会扰乱结果。

我们没有展示使用广泛可用的ttcp协议基准测试工具扩展版本所获得的结果。ttcp工具测量在发送进程和接收进程之间传输数据所需的操作系统处理资源、用户时间和系统时间。数据流是单向的，发送进程用用户指定数量的数据缓冲区淹没接收进程。各种发送和接收参数（例如传输的数据缓冲区数量、数据缓冲区大小和协议窗口大小）可以在运行时选择。

我们实验中使用的ttcp版本已修改为使用基于ASX的面向连接和无连接协议栈。这些协议栈是根据第9.4.3节所述的进程架构配置的。ttcp工具还得到了增强，以允许用户指定数量的连接同时处于活动状态，以便我们可以使用我们的工具来实现使用基于消息和基于任务的进程架构的面向连接协议栈上的多个连接的性能。

##### 9.4.4.1. 吞吐量测量

图9.10、9.11和9.12描绘了用于实现面向连接协议栈的基于消息的进程架构（连接并行性（CP）和消息并行性（MP））以及基于任务的进程架构（层并行性（LP））的平均吞吐量。这些面向连接的进程架构的每次测试运行都使用了20个连接。这些图表报告了平均吞吐量（以Mbits/sec为单位），既测量了带有表示层处理的情况，也测量了不带表示层处理的情况。这些图表说明了随着PE数量从1增加到20，吞吐量如何受到影响。

图9.10和9.11的结果表明，增加PE数量通常会提高基于消息的进程架构的平均吞吐量。面向连接的连接并行性在平均吞吐量方面表现出了最高性能。如图9.10所示，带有表示层处理的连接并行性的平均吞吐量在约100 Mbits/sec处达到峰值。不带表示层处理的平均吞吐量在略低于370 Mbits/sec处达到峰值。这些结果表明，表示层在整体协议栈开销中带来了显著的开销。带有表示层处理的连接并行性的平均吞吐量从1个PE稳步增加到12个PE，此时开始趋于平稳。这是由于表示层中执行的数据移动和同步带来的额外开销。

如图9.11所示，不带表示层处理的面向连接消息并行性实现的平均吞吐量在略低于150 Mbits/sec处达到峰值。当执行表示层处理时，平均吞吐量低1.5到3倍，峰值约为90 Mbits/sec。但是，请注意，不带表示层处理的平均吞吐量在8个PE后趋于平稳。这是由于传输层对共享同步对象的竞争增加而省略了表示层处理时发生的。这种同步开销将在第9.4.4.3节中进一步讨论。

相比之下，带有表示层处理的面向连接消息并行性的平均吞吐量从1个PE稳步增长到20个PE。这种行为表明，当协议栈包含表示层处理时，面向连接的消息并行性从并行性中获益更多。这一发现与[9]中报告的结果一致。

与连接并行性和消息并行性相反，面向连接的层并行性（如图9.12所示）的性能并未随着PE数量的增加而扩展。带有表示层处理的平均吞吐量在约36 Mbits/sec处达到峰值。这个数量远低于连接并行性和消息并行性所实现吞吐量的一半。当不使用表示层处理时，层并行性表现出的吞吐量为40 Mbits/sec。这比消息并行性高3倍，比连接并行性低约9倍。带有和不带表示层处理的平均吞吐量分别在10个和7个PE后增加。达到峰值后，平均吞吐量趋于平稳并逐渐开始下降。层并行性性能的这种下降是由于高水平的上下文切换（如第9.4.4.2节所讨论），以及高水平的Condition对象同步开销（如第9.4.4.5节所讨论）。

连接并行性的一个有限例外是，每个单独的连接按顺序执行。因此，当连接数量接近PE数量时，连接并行性最有效。相比之下，当连接数量远少于PE数量时，消息并行性更有效地利用多个PE。图9.13通过将平均吞吐量作为连接数量的函数进行图表绘制来说明这一点。此测试将PE数量保持在20个不变，同时将连接数量从1增加到20。当连接数量大于10时，连接并行性始终优于消息并行性。

图9.14和9.15描绘了用于实现无连接协议栈的基于消息和基于任务的进程架构的平均吞吐量（请注意，连接并行性不适用于无连接协议栈）。这些图表报告了既带有又不带表示层处理的吞吐量测量结果。

无连接的基于消息的进程架构（图9.14）显著优于基于任务的进程架构（图9.15）。这种行为与图9.10至图9.12所示的面向连接测试结果一致。带有表示层处理时，无连接消息并行性的吞吐量略高于图9.11所示的面向连接版本。但是，不带表示层处理时，无连接消息并行性的吞吐量显著更高（500 Mbits/sec 对比 130 Mbits/sec）。





![](img/ee6f45e0bb55740277c3dd78c38f2d88_261_0.png)

###### Figure 9.10: 面向连接的连接并行吞吐量

![](img/ee6f45e0bb55740277c3dd78c38f2d88_261_1.png)

###### Figure 9.13: 连接并行机制与消息并行机制的比较

![](img/ee6f45e0bb55740277c3dd78c38f2d88_261_2.png)

###### Figure 9.11: 面向连接的消息并行吞吐量

![](img/ee6f45e0bb55740277c3dd78c38f2d88_261_3.png)

###### Figure 9.14: 无连接的消息并行吞吐量

![](img/ee6f45e0bb55740277c3dd78c38f2d88_261_4.png)

###### Figure 9.12: 面向连接的层并行吞吐量

![](img/ee6f45e0bb55740277c3dd78c38f2d88_261_5.png)

###### Figure 9.15: 无连接的层并行吞吐量

无连接的层并行（如图 9.15 所示）的吞吐量遭受了与面向连接版本（如图 9.12 所示）相同的问题。如图 9.12 所示，无论是否执行表示层处理，平均吞吐量仅增加到 6 个 PEs。此时，系统性能开始下降。这种行为由下一节讨论的高水平层并行上下文切换所解释。

#### 9.4.4.2. 上下文切换测量

通过修改 ttcp 基准测试工具以使用 SunOS 5.3 /proc 进程文件系统，获得了上下文切换开销的测量结果。/proc 文件系统提供对系统中每个进程执行映像的访问。它报告了进程中 SunOS LWP 所发生的自愿和非自愿上下文切换的数量。图 9.16 至 9.20 说明了通过本研究中测量的进程架构和协议栈传输 20,000 个 4 KB 消息所发生的自愿和非自愿上下文切换的数量。

当协议任务使自身进入睡眠状态以等待某些资源（例如 I/O 设备或同步锁）变为可用时，会触发自愿上下文切换。例如，协议任务可能尝试获取一个无法立即获得的资源（例如，从队列中的空消息列表获取消息）。在这种情况下，协议任务通过调用 STREAMS C++ 工具包中的 _sleep_ 互斥锁使自身进入睡眠状态。这种控制机制允许 SunOS 内核抢占当前控制线程，并执行上下文切换到另一个能够立即执行协议任务的控制线程。对于进程架构和协议栈的每种组合，随着 PEs 数量从 1 增加到 20，自愿上下文切换会相当稳定地增加（如图 9.16 至 9.20 所示）。

当 SunOS 内核抢占一个正在运行的非绑定线程，以调度另一个具有可比或更高优先级的线程时，会发生非自愿上下文切换。当分配给其 LWP 的时间片到期时，SunOS 调度器每 10 毫秒抢占一次活动的控制线程。请注意，如图 9.16 至 9.20 所示，随着 PEs 数量增加，非自愿上下文切换的增长率保持相当一致。因此，平均吞吐量性能的大部分差异似乎是由自愿上下文切换，而非非自愿上下文切换所解释的。

基于任务的进程架构（如图 9.19 和 9.20 所示）表现出的自愿上下文切换水平大约是基于消息的进程架构（如图 9.16、9.17 和 9.18 所示）的 4 到 5 倍。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_263_0.png)

###### Figure 9.16: 面向连接的连接并行上下文切换

![](img/ee6f45e0bb55740277c3dd78c38f2d88_263_1.png)

###### Figure 9.19: 面向连接的并行上下文切换

![](img/ee6f45e0bb55740277c3dd78c38f2d88_263_2.png)

###### Figure 9.17: 面向连接的消息并行上下文切换

![](img/ee6f45e0bb55740277c3dd78c38f2d88_263_3.png)

###### Figure 9.20: 无连接的层并行上下文切换

![](img/ee6f45e0bb55740277c3dd78c38f2d88_263_4.png)

###### Figure 9.18: 无连接的消息并行上下文切换

这种差异源于层并行进程架构所使用的同步机制。

该进程架构使用睡眠锁来实现在不同 PEs 中运行的协议栈层之间的流量控制。这种流量控制是必要的，因为每个层中的处理活动可能以不同速率执行。在 SunOS 中，Condition 对象上的 wait 和 signal 方法是使用睡眠锁实现的，这些锁会触发自愿上下文切换。相比之下，连接并行和消息并行使用自适应自旋锁同步，其成本较低，因为它通常不会触发自愿上下文切换。

连接并行和消息并行所表现出的显著较低的自愿上下文切换开销，有助于解释它们在第 9.4.4.1 节中讨论的显著更高的吞吐量和更大的相对加速比。

如图 9.16 所示，连接并行在面向连接的协议栈中产生了最低水平的上下文切换。在此进程架构中，消息被多路分解到一个连接后，该连接的所有上下文信息都可在相关控制线程的地址空间中直接访问。通常，连接并行中的控制线程处理其连接的消息，而不会产生额外的上下文切换开销。

#### 9.4.4.3. 同步测量

收集了同步开销的测量结果，以确定在处理 20,000 个 4 KB 消息的协议处理期间，获取和释放 ASX 互斥锁和条件对象锁所花费的时间。与自适应切换不同，SunOS 5.3 proc 文件系统没有提供准确测量同步开销的方法。因此，这些测量结果是通过在 Mutex 和 Condition 方法调用周围插入 gethrtime 系统调用来获得的。该系统调用使用 SunOS 5.3 高分辨率计时器，该计时器以从过去某个任意时间开始的纳秒数表示时间。gethrtime 系统调用返回的时间不受重置或漂移的影响，因为它与当前日期时间不相关。

图 9.21 至 9.25 指示了用于获取和释放 Mutex 和 Condition 同步对象锁的总时间（以毫秒为单位）。这些测试使用了包含数据链路层、网络层、传输层和表示层功能的所有三种进程协议栈进行。基于消息的进程架构（连接并行和消息并行，如图 9.21、9.22 和 9.24 所示）使用了利用自适应自旋锁的 Mutex 同步机制（这些锁很少触发上下文切换）。相比之下，基于任务的进程架构（层并行，如图 9.23 和 9.25 所示）同时使用了 Mutex 和 Condition 对象（Condition 对象会触发上下文切换）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_265_0.png)

###### Figure 9.21: 面向连接的连接并行同步开销

![](img/ee6f45e0bb55740277c3dd78c38f2d88_265_1.png)

###### Figure 9.24: 无连接的消息并行同步开销

![](img/ee6f45e0bb55740277c3dd78c38f2d88_265_2.png)

###### Figure 9.22: 面向连接的消息并行同步开销

![](img/ee6f45e0bb55740277c3dd78c38f2d88_265_3.png)

###### Figure 9.25: 无连接的层并行同步开销

![](img/ee6f45e0bb55740277c3dd78c38f2d88_265_4.png)

###### Figure 9.23: 面向连接的层并行同步开销

面向连接的连接并行（如图 9.21 所示）表现出最低水平的同步开销，峰值约为 700 毫秒。这种同步开销大约比图 9.22 至 9.25 所示的结果低一个数量级。此外，随着 PEs 数量从 1 增加到 20，连接并行所产生的同步开销并未显著增加。这种行为发生的原因是，消息被多路分解到 PE/连接后，只需要很少的额外同步操作。此外，由于连接并行在单个 PE 缓存中处理消息，它利用了 SPARCenter 2000 多处理器缓存亲和性。

面向连接的消息并行（如图 9.22 所示）所产生的同步开销峰值略高于 6,000 毫秒。此外，随着 PEs 数量从 1 增加到 20，增长率相当稳定地增加。这种行为是由 `Mutex` 对象引起的锁竞争造成的，这些对象将对 `MapManager` 连接多路分解器的访问串行化（在第 9.3.2.1 节中讨论）。相比之下，无连接的消息并行协议栈不需要使用此连接多路分解器。因此，它所产生的同步开销要低得多，峰值低于 1,800 毫秒。

面向连接的层并行表现出两种类型的同步开销（如图 9.23 所示）。由 `Mutex` 对象产生的开销峰值略高于 2,000 毫秒，低于面向连接的消息并行（如图 9.22 所示）。然而，由 Condition 对象引起的同步开销要高得多，峰值约为 18,000 毫秒（如图 9.24 所示）。Condition 实现监视协议栈中在不同 PEs 上执行的独立层之间流量控制所实现的 Condition 对象。层并行的无连接版本也表现出高水平的同步开销（如图 9.25 所示）。

#### 9.4.4.4. 观察摘要

以下观察结果源于我们在对无连接和面向连接协议栈的替代进程架构进行性能实验时积累的经验：

- 实现基于任务的进程架构相对简单。这些进程架构使用众所周知的“生产者/消费者”设计映射到传统的分层通信模型。层内设计所需的同步很少。序列化在单个访问点（例如，网络层和传输层之间定义的服务访问点）上进行序列化。然而，正如性能实验所示，基于任务的层并行进程架构表现出高水平的上下文切换和



SunOS共享内存多处理器平台上的同步开销。

- 由于并发控制机制更加复杂，实现基于消息的进程架构具有挑战性。然而，与基于任务的进程架构相比，基于消息的进程架构更有效地利用了并行性。这部分是因为基于消息的进程架构并行性基于动态特性（例如消息或连接）。这种动态性使基于消息的进程架构能够有效地使用更多数量的PE。如第9.4.4.1节所述，基于消息的进程架构详细模型给出的相对加速比可用于使用相对较高数量的PE。相比之下，基于任务的进程架构所使用的并行性取决于相对静态特性（例如层数或协议任务的数量），这些特性无法扩展。此外，上下文切换和同步（在第4.4.2节和第4.4.3节中讨论）的较高增长率阻碍了层并行性有效利用大量PE的能力。

- 当连接数接近PE数量时，连接并行性比消息并行性更合适。另一方面，当活动连接数显著少于可用PE数量时，消息并行性更合适。此外，与连接并行性不同，消息并行性适用于连接应用程序。

- 当协议栈包含表示层处理时，面向连接的消息并行性似乎从并行性中获益更多。如图9.11所示，没有表示层处理的面向连接的消息并行性的平均吞吐量曲线在约8个PE时饱和。相比之下，当执行表示层处理时，平均吞吐量继续增加至16个PE。这种行为源于表示层并行处理相关的同步开销相对较低。相比之下，没有表示层处理的连接并行性的平均吞吐量继续稳步增加至20个PE（如图9.10所示）。在这种情况下，连接并行性表现良好，因为其同步开销较低，可以通过增加PE数量来克服。

- 同步操作的相对成本似乎对进程架构性能有重大影响。在运行SunOS 5.3的SPARCenter 2000共享内存多处理器上，基于消息的进程架构受益于其使用廉价的自适应自旋锁。相比之下，基于任务的进程架构受到了睡眠锁同步高得多（即高出两个数量级）成本的惩罚。我们推测，处理不同同步特性的多处理器平台将产生显著不同的结果。例如，如果将本文报告的实验复制到非共享内存、消息传递传输器平台³上，基于任务的进程架构的性能相对于基于消息的进程架构可能会提高。

### 9.5. 结语

本文描述了使用ASX框架获得的通信协议栈性能测量结果。该框架提供了一组集成的面向对象组件，便于在多处理器平台上进行基于消息和基于任务的进程架构实验。

ASX框架中的组件可通过匿名ftp从ics.uci.edu的文件gnu/C++/wrappers.tar.Z免费获取。该分发包包含ASX C++组件的完整源代码、文档和示例测试驱动程序。ASX框架中的组件已移植到UNIX和Windows NT。ASX框架目前正在多种商业应用中使用，包括AT&T 4-ess ATM信令软件产品14，以及Ericsson EOS项目17和Motorola Iridium全球个人通信系统中的网络管理端口子系统。

### 参考文献

- 1. D. C. SCHMIDT 和 T. SUDA，“面向高性能通信系统的传输系统架构服务，”IEEE 选定领域通信杂志，11，第489-506页（1993年5月）。

- 2. M. BJORKMAN 和 P. GUNNBERG，“多处理器协议实现中的锁定策略，”载于ACM SIGCOMM通信架构与协议研讨会论文集（1993）。

- 3. M. ZITTERBART，“高速传输组件，”IEEE 网络杂志，第54-63页（1991年1月）。

- 4. M. GOLDBERG, G. NEUFELD 和 M. ITO，“OSI面向连接协议的并行方法，”载于第3届IFIP高速网络协议研讨会论文集（1992年5月）。

- 5. C. M. WOODSIDE 和 R. G. FRANKS，“用于同步IPC的并行协议执行的替代软件架构，”IEEE/ACM 网络交易，1（1993年4月）。

- 6. B. LINDBREN, B. KRUPCZAK, M. AMMAR 和 K. SCHWAN，“高性能协议架构中的并行性与可配置性，”载于IEEE第二届高性能通信子系统架构与实现研讨会论文集（1993年9月）。

- 7. T. BRAUN 和 M. ZITTERBART，“并行传输系统设计，”载于第4届IFIP高性能网络会议论文集（1993）。

- 8. N. C. HUTCHINSON 和 L. L. PETERSON，“x-kernel：一种实现网络协议的架构，”IEEE 软件工程交易，17，第64–76页（1991年1月）。

- 9. E. M. NAHUM, D. J. YATES, J. F. KUROSE 和 D. TOWSLEY，“并行化网络协议中的性能问题，”载于ACM SIGCOMM设计与实现研讨会论文集，USENIX协会（1994年11月）。

- 10. S. SAXENA, J. K. PEACOCK, F. YANG, V. VERMA 和 M. KRISHNAN，“SVR4 STREAMS和其他无进程多播中的陷阱，”载于冬季USENIX会议论文集，第85–106页（1993年1月）。

- 11. D. D. CLARK 和 D. L. TENNENHOUSE，“新一代协议的架构考虑因素，”载于ACM SIGCOMM通信架构与协议研讨会论文集，第200–208页（1990年9月）。

- 12. D. RITCHIE，“一种流输入–输出系统，”AT&T 贝尔实验室技术杂志，63，第311–324页（1984年10月）。

- 13. J. M. ZWEIG，“导管：C++中的通信抽象，”载于第2届USENIX C++会议论文集，第191–203页，USENIX协会（1990年4月）。

- 14. D. C. SCHMIDT 和 T. SUDA，“用于评估并行化通信子系统进程架构的框架，”技术报告，加州大学欧文分校（1996）。

- 15. D. C. SCHMIDT 和 T. SUDA，“使用面向对象架构开发可扩展分布式系统管理软件的经验，”载于IEEE全球通信会议（GLOBECOM）论文集（1994年11月/12月）。

- 16. J. EYKHOLT, S. KLEIMAN, S. BARTON, R. FAULKNER, A. SHIVALINGIAH, M. SMITH, D. STEIN, J. VOLL, M. WEEKS 和 D. WILLIAMS，“超越多处理……对SunOS内核进行多线程处理，”载于夏季USENIX会议论文集（1992年6月）。

- 17. D. C. SCHMIDT 和 T. SUDA，“用于动态配置可扩展分布式通信系统的面向对象框架，”IEEE/BCS 分布式系统工程杂志（可配置分布式系统专刊），2，第280–293页（1994年12月）。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_270_0.png)

泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

## SMURPH：通信网络与协议的原型设计与建模工具

Wlodek Dobosiewicz 和 Pawel Gburzynski

### 10.1. 引言

我们介绍SMURPH——一种基于C++的面向对象编程环境，用于指定通信协议和建模通信网络。通信网络是指通过信道互连的站点配置，运行一组进程。这些进程实现的分布式算法称为通信协议。

与其他协议规范系统（例如，ESTELLE（Budkowski 和 Dembinski¹）、LOTOS（Bolognesi 和 Brinksma，² Logrippo 等人³）或 PROMELA（Holzmann⁴））不同，SMURPH 具有内置的时间概念。因此，它可以表达数据链路层和物理层边界处发生的协议操作和物理现象，例如介质访问控制（MAC）级别。

除了规范语言之外，该系统还提供了一个用于执行协议的虚拟环境。该环境基于事件驱动的离散时间模拟器。用户感觉到协议在现实环境中运行，该环境反映了真实网络中发生的所有相关物理现象，例如独立时钟的精度有限、竞争条件、故障信道。从这个意义上说，SMURPH 可以被视为网络模拟器。与其他网络模拟器和评估器（例如，COMNET（Mills 和 Skinner⁵）、GILDA（Palmer、Naghshineh、Chen⁶）、NETSIM（Jump 和 Lakshmananmurthy⁷））相比，SMURPH 具有许多独特的特性：



- SMURPH中的协议均已完全指定。原则上，SMURPH规范可以以机械的方式变得完全功能性。

- 在SMURPH中，网络和协议是仿真而非模拟。因此，使用SMURPH进行协议验证（例如，一致性测试）是有意义的。

- SMURPH并不宣称是一个无需编程的系统。有意地，SMURPH是一个协议原型环境，鉴于当前程序合成技术的水平，通过在屏幕上移动图标来产生新颖协议极其困难。另一方面，由于SMURPH规范的面向对象特性，构建网络、协议及其组件的库很容易。

SMURPH及其前身LANSF（Gburzynski和Rudnicki）已被用于研究多种局域网和城域网（LAN和MAN）协议的性能和正确性，例如Bertan、Gburzynski和Rudnicki，包括ATM网络（Gburzynski和Shankar）。在某些情况下，在SMURPH中建模揭示了看似简单协议的隐藏实现问题（例如，Gburzynski和Rudnicki）。

该软件包（可在多种流行平台上运行）可通过匿名ftp从ftp.cs.ualberta.ca（129.128.4.241）免费提供给研究社区。一本关于局域网和城域网协议的书（Gburzynski），包含大量SMURPH示例，最近已出版。

### 10.2. SMURPH的结构

软件包的结构如图10.1所示。由协议源代码、网络描述和流量规范组成的SMURPH程序由SMPP翻译成C++程序。然后将C++代码编译并与SMURPH库链接。这样就构建了一个独立的可执行模块，可以将其视为用户程序所描述系统的模拟器。

标准可链接的SMURPH库由一个类型源库（即“include”库）扩充，该库可由用户扩展。该库通常包含预定义的网络拓扑（即可参数化的网络配置）和流量模式。

运行时，模拟器产生的结果可能与模拟系统的观察性能或其行为的一些逻辑

![](img/ee6f45e0bb55740277c3dd78c38f2d88_273_0.png)

Figure 10.1: SMURPH的结构。

方面相关。还可以在线监视模拟系统的执行。这是通过DSD完成的——DSD是一个独立的显示程序，与模拟器通信并在一组窗口中显示选定的信息。DSD和模拟器不必在同一台机器上运行。

与直接运行模拟器相比，用户可以选择在SERDEL的控制下执行它，SERDEL为在局域网计算机环境中执行的多个模拟实验的协调提供支持。SERDEL负责将实验从繁忙机器迁移到空闲机器，在更多机器可用时启动新实验，定期检查点，检测机器/系统故障并从检查点文件重新启动受影响的实验，当机器所有者出现时从交互式机器中移除实验，等等。

### 10.3. 规范语言

用户提供的类型和数据定义连同协议进程的代码包含在一个文件或多个文件中。SMURPH规范语言是C++的扩展。提供了一个特殊工具（称为mks——即“make SMURPH”），其目的是组织将用户程序转换为可执行模拟器实例的过程。

#### 10.3.1. 时间

SMURPH以几乎任意精度建模时间。时间间隔以所谓的ITU（不可分割时间单位）表示，并表示为TIME类型的对象。TIME的精度由用户选择；此精度没有显式限制。例如，在同构LAN中，ITU可以设置为将单个比特插入网络所需的时间，而在异构环境中，ITU可能对应系统中出现的所有“自然”时间单位的最大公约数。对TIME类型对象的标准算术运算以及这些对象与其他数值实体的组合已通过重载常用算术运算符实现。

除了ITU，SMURPH还定义了另一个时间单位，即所谓的ETU，代表实验者时间单位。该单位用于呈现模拟结果。

#### 10.3.2. 内置SMURPH类的层次结构

所有用户可见的复合类型（TIME被视为简单类型）都组织在图10.2所示的层次结构中。该层次结构以C++子类概念反映了类型的包含关系。我们假设一个（不存在的）类型类是此层次结构的根。

所有表现出动态行为的对象都属于类型Object，该类型对用户不直接可见。Object的大多数标准子类型可以（有时必须）由用户扩展。例如，类型Station定义了创建站点（即网络节点）的骨架。通常，在可用于构建实际站点之前，此骨架需要添加一些特定于协议的元素。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_275_0.png)

Figure 10.2: 内置复合类型的SMURPH层次结构。

所有对象都是可暴露的，即，有一种标准方式可视化与其关联的信息。特别是，此信息可以在窗口中显示（由DSD），并在实验进行过程中自动更新。类型EObject为定义非标准动态和可暴露对象类型提供基类。

有一类特殊的动态对象称为活动解释器（AI）。这些对象定义了协议与外部世界的接口。AI可以被视为一个守护进程，它吸收协议活动并将其转换为未来事件。这些事件反过来可以被协议感知并影响其行为。通过定时未来事件，AI推进模拟时间。它们还用更高级别的接口封装了内部事件处理机制，该接口被协议进程视为一个现实的反应式环境。

不自行行动而是作为其他对象活动对象的对象类型是简单的类。此类类型的一个例子是Packet，它描述了一个数据包骨架。

#### 10.3.3. 类型声明

SMURPH提供的不仅仅是一个C++类库：它实际上扩展了C++的语法。例如，SMURPH类型声明的语法如下：

```
keyword typename : suptypename {
... 
};
```

其中，**关键字**标识描述对象共同超类的类别，例如：进程、站点、流量模式；**类型名**是定义类型的名称，而**超类型名**是包含新类型的直接超类型的标识符。如果定义的类型直接从相应的基类型派生，则最后一部分不需要出现（图10.2）。左花括号前有时会带有一个用括号括起来的所谓参数类型列表。参数类型将新类型与其他类型关联，而不将这些类型包含在新类型的继承前缀中。例如，进程由站点拥有。因此，进程类型通常与其拥有站点的类型关联。这种关联反映的是**所有权**关系，而不是继承。

还可以通过利用C++的**多重继承**机制，将已定义的类型组合定义为新类型。在这种情况下，**超类型名**是类型名称列表。该机制已在SMURPH中采用并修改。

声明体（花括号之间的文本）包含新属性和方法的声明。如果类型扩展声明了名为**设置**的方法，则在创建扩展类型的对象时会自动调用该方法。**设置**方法扮演对象**构造函数**的角色，并补充标准C++构造函数。

SMURPH提供了其专用的对象生成工具。此操作的两种形式语法如下：

```
ptr = create typename (...);
ptr = create (s) typename (...);
```

其中，**类型名**是创建对象的类型，而**s**是可选的站点标识符。操作**创建**可以被视为返回指向创建对象的指针的函数。类型名称后括号内的可选文本作为参数列表传递给对象的**设置**方法。

所有**对象**，由**创建**构建或静态声明，都会被分配标识符。有几类这样的标识符；其中大多数由DSD用于识别对象，以便在终端屏幕上**暴露**它们。一种简单的标识符类型是对象的序列号，通常反映对象创建的顺序。





某些对象，例如邮箱、端口、进程，由站点拥有。属于这些类型之一的对象始终在 *某个站点的上下文* 中创建。此上下文可以是隐式的（例如，由站点的设置方法创建的端口会自动分配给该站点），也可以是显式的，即在创建时直接指定。指示对象将分配给特定站点的一种方法是使用 `create` 的第二个变体，其中 `s` 可以是站点对象的指针或站点的序列号。SMURPH 对象的释放由标准 C++ 操作 `delete` 执行。

#### 10.3.4. 描述网络拓扑

建模网络的拓扑定义为 *站点*、*端口* 和 *链路* 的互连。站点是属于类型 `Station` 的对象；可以定义此类型的子类型来描述具有特定特征的站点。站点代表网络的动态元素：它们是能够执行协议进程的计算机，可能同时运行多个此类进程。

站点通常通过端口连接到链路（或多个链路）。端口（类型 `Port` 的对象）表示一个站点到一个链路的连接。链路（类型 `Link` 的对象）模拟一种通信介质，例如：光纤、同轴电缆或无线电信道（参见 Gburzynski 和 Rudnicki [16]）。

网络配置以动态方式描述，即由一个程序显式地将端口分配给站点，并将它们连接到特定位置的特定链路。链路的几何由 *距离矩阵* 决定，该矩阵确定连接到链路的所有端口对之间的距离。指定链路距离矩阵有多种方法；最自然的方式是显式地为连接到链路的每对端口分配一个距离。一对端口之间的距离可以通过调用端口方法 `setDto` 来分配，方式如下：`p1->setDto(p2, d)`，其中 `p1` 和 `p2` 是端口指针，`d` 是 `p1` 和 `p2` 之间分配的距离。SMURPH 有助于创建网络配置库。该软件包附带一个标准拓扑库，包括总线、环、星型和网状拓扑（例如，环面、超立方体）。

#### 10.3.5. 定义流量条件

建模系统中的流量由到达网络以供站点处理的 *消息* 组成。消息被转换为 *数据包*，站点可以在其端口上发送和接收这些数据包。流量分布由所谓的 *流量模式* 集合描述，这些模式是类型 Traffic 的对象。每个流量模式与特定的消息和数据包类型相关联。属于不同流量模式的消息和数据包可能具有不同的、依赖于协议的结构。流量模式的行为由一组虚函数和进程描述，这些函数和进程可以在用户创建的 Traffic 子类型中重新定义。流量模式库可以以自然的方式构建。

#### 10.3.6. 进程

进程由其私有数据区域和可能共享的代码组成。除了访问其私有数据外，进程还可以引用拥有该进程的站点的属性，以及构成所谓的 *进程环境* 的一些其他变量。进程可以以多种方式通信，即使它们不属于同一站点。

进程类型通常定义若干属性（可将其视为进程的局部数据区域）、一个可选的设置方法以及一个定义进程代码的特殊方法。进程类型声明具有以下语法：

```
process ptype : subtype (ftype, stype) {
    ... attributes methods ...
    setup (...) {
        ...
    };
    states (s0, s1, ... , sk);
    perform {
        ...
    };
};
```

其中，*ptype* 是声明的进程类型的名称，*subtype* 是先前定义的进程类型，*ftype* 是进程的 *父* 的类型，*stype* 是拥有该进程的站点的类型。与其他 SMURPH 类型一样，如果新进程类型直接从 Process 派生，则可以省略 *subtype*。括号中的两个参数也是可选的：如果它们对进程无用，可以跳过。

进程始终由另一个进程创建，该进程被视为其父进程。最初，在创建任何用户定义的进程之前，存在一个名为 Kernel 的内置系统进程。该进程创建一个名为 Root 的用户提供的进程实例。Root 的角色可以比作 C（或 C++）程序中函数 *main* 的角色。

进程代码方法类似于有限状态机的描述。**states** 声明为该机器的状态分配符号名称。列表中的第一个状态是初始状态：进程在创建后立即进入此状态。

进程的操作在于响应事件。进程等待的事件发生时，会唤醒进程并使其进入特定状态。然后，进程（其代码方法）执行一些操作并挂起自身。这些操作包括进程希望感知的未来事件的指示。典型的代码方法具有以下结构：

```
perform {
    state s0:
    ...
    state s1:
    ...
    state sk:
    ...
};
```

代码方法可用两个标准指针（其声明是隐式且不可见的）。它们是：F（类型为 fptype）指向进程的父进程，以及 S（类型为 stype）指向拥有该进程的站点。这样，除了自然访问其私有对象外，进程还可以引用其父进程和站点的公共属性。

#### 10.3.7. 活动解释器

驱动进程的事件由 *活动解释器*（AIs）生成。AI 与进程之间接口的一个共同元素是 AIs 的 `wait` 方法，可作为 `ai->wait(ev, st)` 调用。`wait` 的第一个参数标识一个事件；其类型和范围是 AI 特定的。第二个参数是进程状态标识符：在指示事件最近发生时，进程将在指定状态下被唤醒。

被唤醒的进程通常执行一系列与协议相关的操作，并发出多个 `wait` 请求来描述其未来的唤醒条件。最终，进程通过耗尽与其当前状态关联的语句列表或执行 `sleep` 来挂起自身。进程在一个状态下发出的所有 `wait` 请求都合并为唤醒条件的 *替代*：一旦满足这些条件之一，进程将在相应 wait 请求的第二个参数指示的状态下重新启动。然后取消其他待处理的 wait 请求。在进程活动期间，模拟时间不会流逝。这样，多个进程可以在同一 ITU 中同时处于活动状态。

标准活动解释器集合包括 Timer（用于实现闹钟）、Traffic 对象（负责流量生成）、Client（可视为所有 Traffic AI 的组合）、Port 对象（触发源自链路的通信事件）、Mailbox 对象（提供进程间通信手段）以及 Process 对象（也是活动解释器）。

同一站点运行的进程通过 Mailbox AI 交换信号进行通信。进程可以挂起自身，等待 Mailbox 上出现信号。然后，另一个进程可以提供此信号并重新启动等待的进程。根据 Mailbox 的复杂程度，多个待处理信号可以排队；它们还可以携带一些信息。另一种（直接）同步进程的方法是利用每个进程本身就是活动解释器这一事实。例如，进程 A 可以向另一个进程 B 发出等待请求，以便在 B 进入某个特定状态（特别是终止自身）时被唤醒。

#### 10.3.8. 用户界面

通常，协议建模程序读取一些输入数据并生成一些输出。SMURPH 提供用于读取输入数据的私有操作和用于生成输出结果的私有结构工具。大多数输出结果是通过暴露对象生成的，即调用与对象关联的特殊高级输出方法。

SMURPH 用户界面的另一部分是 DSD——一个通过 IPC 工具与模拟器通信的独立程序。可以在一台机器上运行模拟器，例如 CPU 服务器，并在另一台计算机上监控其执行，例如图形工作站。

DSD 可用于“在线”跟踪协议执行，并且对于调试也非常有用。DSD 显示的窗口可以“单步执行”。在此模式下，模拟器在每个与所选窗口内容相关的事件后停止。需要显式用户操作才能将模拟器推进到下一个“步骤”。这样，用户可以跟踪协议，例如，以查找其行为异常的原因或仅仅是为了理解其操作。





#### 10.3.9. 性能度量

一些标准性能度量在协议程序运行时会自动计算。SMURPH 提供用于创建非标准统计信息的工具。用户可以创建 RVARIABLE 类型的对象，并通过一组实现随机变量典型操作的标准方法对其进行处理，例如，添加新样本、将两个随机变量合并为一个，以及暴露（即打印或显示）随机变量的参数。

#### 10.3.10. 观察者

除了用于程序调试的常规工具，例如局部断言和协议跟踪函数外，SMURPH 还提供用于验证复合动态条件的手段，这些条件可以被视为对建模协议的替代规范。

观察者是类似进程的对象，可用于表达涉及多个常规进程组合行为的全局断言。它们在某种程度上让人想起 Groz 描述的同名工具。16

常规进程通过调用 wait 指定其唤醒条件，以 A/s 触发的事件为依据。观察者通过调用一系列 inspect 请求来指定其唤醒条件，这些请求用于识别常规协议进程的唤醒场景类别。通过调用 inspect (s, p, ps, os)，观察者表示当由站点 a 拥有的类型为 p 的进程在状态 ps 中被唤醒时，它希望在状态 os 中重新启动。符号 ANY 用于替代前三个参数中的任何一个，是一个通配符——它代表任意值。在这种情况下，观察者将由与 inspect 的其他参数匹配的任何事件重新启动。

inspect 请求的配置描述了观察者的转换函数，可以将其视为对整个协议进程集合中状态转换的描述。正如常规断言验证程序的某些布尔属性一样，观察者验证分布式系统中的状态转换，并确保这些转换符合一组规范。从这个意义上说，观察者是一致性测试工具。

### 10.4. SMURPH 中的 ATM 交换机模型

为了演示我们的包如何用于建模现实的网络解决方案，我们将讨论一个 ATM 交换机的 SMURPH 原型。本章篇幅有限，无法讨论现实 ATM 交换机的完整实现；然而，我们可以查看所有 ATM 交换机公共部分的通用模型。现实的 ATM 交换机可能存在不同的变体，具体取决于其交换结构、缓冲空间以及呼叫接入和流量 policing 方案的组织（例如，参见 Rooijolamini, Cherkassky, and Garver）。在我们的通用模型中，我们将所有 ATM 交换机的共同属性封装到一个基类型中，该类型可用于派生特定的交换机模型。

#### 10.4.1. 通用交换机架构

基 ATM 交换机类型可定义如下：

```
station Switch {
    Port **IPorts, **OPorts; int NPorts;
    Mailbox **Ready;
    virtual int vciSwitch (Cell*, int) { };
    virtual void callCell (Cell*, int) { };
    virtual void dataCell (Cell*, int) { };
    virtual CBuf *outCell (int) { return NULL; };
    void setup (int np) {
        NPorts = np; IPorts = new Port* [np];
        OPorts = new Port* [np]; Ready = new Mailbox* [np];
        for (i = 0; i < np; i++) Ready [i] = create Mailbox;
    };
};
```

ATM 交换机必须配备若干输入端口和相同数量的输出端口（ATM 链路是双向的）。这些元素由端口指针数组（IPorts 和 OPorts）表示。请注意，这些数组由交换机的 setup 方法创建，但端口本身不是。这将由单独的 "geometry" 模块负责，该模块将把交换机配置为一个网络。端口对的数量在创建交换机时指定（setup 的参数），并存储在 NPorts 中。

在此描述级别，我们交换机的功能由四个虚方法描述，这些方法充当占位符，每种特定交换机类型都必须提供交换机的功能模块。当信令单元到达时，会调用方法 callCell；其作用是执行连接建立协议。第一个参数指向单元本身，第二个参数给出单元到达的输入端口索引。方法 dataCell 用于将传出单元存入交换机的缓冲存储。第一个参数标识要存入的单元，第二个参数给出单元应重新传输的输出端口索引。另一个虚方法 outCell 从交换机的单元存储缓冲区中移除要在参数指定的输出端口上传输的下一个单元。邮箱（数组 Ready）的作用是通过在传出单元可用时触发事件来指示传出单元（按每个输出端口）的可用性。

VCI 交换由方法 vciSwitch 实现，该方法接收传入单元及其到达端口的索引，并生成单元应重新传输的输出端口索引。作为副作用，该函数还将单元头中的 VCI 编号替换为新值。

尽管我们的交换机远未完全规范，但其面向对象的组织使得无需担心实现细节即可编程其行为的通用部分。下面我们列出了负责接受到达交换机的单元的输入进程的完整规范。每个输入端口都会运行该进程的一个单独实例。

```
#define TheCell ((Cell*) ThePacket)

process Input (Switch) {
    Port *Iport; int PIndx;
    void setup (int pn) { IPort = S->IPorts [PIndx = pn] ; };
    states (WaitCell, Enter);
    perform {
        int op;
        state WaitCell:
        IPort->wait (BOT, Enter);
        state Enter:
        if (TheCell->Type != DATA)
            S->callCell (TheCell, PIndx);
        else
            if ((op = S->vciSwitch (TheCell, PIndx)) != NONE)
                S->dataCell (TheCell, op);
            skipto WaitCell;
    };
};
```

创建进程时，其 setup 方法将要由该进程服务的输入端口索引分配给其局部属性 PIndx，并将实际端口的指针分配给 IPort（S 是指向进程运行所在站点的标准属性）。执行从第一个状态（WaitCell）开始，进程在该状态下等待输入端口上的单元到达（事件 BOT）。当这种情况发生时，进程转移到状态 Enter，在那里它检查单元类型。

触发标准 BOT（传输开始）事件的单元到达后，该单元通过 TheCell 对进程可用，TheCell 是进程环境中属于标准指针 ThePacket 的别名。对于由数据包引起的任何事件，此指针会自动设置为指向负责该事件的数据包。

如果单元不是数据单元（即，它是信令单元），则进程调用交换机的 callCell 方法。否则，基于单元的 VCI 属性，将单元写入缓冲存储（通过 dataCell），并标记输出端口索引。VCI 不正确的数据单元（由 vciSwitch 返回的值 NONE 指示）将被忽略。完成一个传入单元的处理后，进程通过 skipto 操作返回到状态 WaitCell，以等待另一个单元到达。

交换机的输出端由一组输出进程服务，每个输出端口关联一个输出进程。

```
process Output (Switch) {
Port *OPort; int PIndx; CBuf *SBuf; Mailbox *Ready;
void setup (int pn) {
OPort = S->OPorts [PIndx = pn]; Ready = S->Ready [pn];
}
states {Acquire, XDone};
perform {
state Acquire:
if ((SBuf = S->outCell (PIndx) == NULL)
Ready->wait (NEWITEM, Acquire);
else
OPort->transmit (SBuf->cell (), XDone);
state XDone:
OPort->stop (); SBuf->free ();
proceed Acquire;
};
}
```

进程从状态 Acquire 开始，在那里它调用 outCell 尝试获取指向输出端口的就绪单元。如果此操作失败，进程将等待指示传出单元可用性的邮箱事件，然后再次尝试。请注意，outCell 返回指向单元缓冲区的指针。要获取单元，进程执行缓冲区的 cell 方法（参见下一节）。单元在输出端口上传输（操作 transmit），当此操作完成时，进程转移到状态 XDone。在那个状态，进程



终止小元传输，释放缓冲区，*并返回到状态 Acquire 以处理另一个传出小元。

#### 10.4.2. 消息、小元和缓冲区

SMURPH 消息（第 10.3.5 节）表示一对通信主机之间交换的逻辑信息单元，例如，传输的文件、视频场景或语音数据包。在我们的 ATM 模型中，此类单元具有以下结构：

```
message ATMMessage {
    int VCI, Type, SeqNum;
    FLAGS Attributes;
};
```

VCI 属性标识消息所属的会话。在主机端，ATM 会话由会话建立时其接口 ATM 交换机返回给主机的 VCI 标识。属性 Type 指示消息类型，用于识别各种信令消息，并区分数据消息和信令消息。SeqNum 是消息的序列号；其作用是使接收方能够检测丢失的消息。Attributes 是一组二进制标志，用于描述消息的一些属性。例如，在“数据”消息类中，某些消息可能实际承载数据，而其他一些消息可能表示确认。

消息的某些属性是隐式的，其自动声明不可见。此类属性的示例包括 Length（消息长度，以位为单位）和 Receiver（消息寻址的主机站标识符）。消息的全局属性及其一般特征（例如，长度分布、到达过程、延迟敏感性）在流量模式（第 10.3.5 节）中描述。

单个 ATM 小元由以下数据类型描述：

```
packet Cell {
    int VCI, Type, SeqNum; FLAGS Attributes;
    void setup (ATMMessage *m) {
        VCI = m -> VCI; Type = m -> Type;
        SeqNum = m -> SeqNum++; Attributes = m -> Attributes;
    };
};
```

*在该层级必须区分小元和小元缓冲区的原因，是为了能够正确实现释放传出小元所占存储的操作。

所有属性均继承自 ATMmessage。假设每个小元均源自某条消息。作为从消息（ATMmessage）中获取数据包（Cell）的标准 SMURPH 操作的副产品，数据包的 setup 方法会被调用，其参数指向数据包被提取自的方法。每次获取小元时，消息的序列号都会加一。因此，对于从同一消息派生的每两个连续小元，第二个小元的序列号等于第一个小元的序列号加 1。

到达交换机的小元在重传前会被缓冲。尽管缓冲存储的完整结构取决于缓冲策略，但我们可以考虑一种通用的小元缓冲区类型，其定义如下：

```
class CBuf {
  char CellHolder [sizeof (Cell)];
  void load (Cell *c) { *((Cell*) CellHolder) = *c; };
  Cell *cell () { return (Cell*) CellHolder; };
  virtual void free () { };
};
```

属性 CellHolder 只是一个能够容纳小元的字节数组。前两个方法用于访问此存储：load 方法用指示的小元加载缓冲区，cell 方法返回当前存储在缓冲区中的小元的指针。最后一个方法应调用以释放缓冲区：其内容取决于交换机处的缓冲池组织方式。

类型 CBuf 是通用的，必须扩展才能有用。一个完整的缓冲区类型通常会指定其他属性，例如，将缓冲区放入列表、集合或更复杂的层次结构所需的链接。这些属性将由交换机的 dataCell 方法和缓冲区的 free 方法引用。

#### 10.4.3. 交换机示例

在本节中，我们将讨论一种示例交换机架构的片段，该架构采用特定的缓冲策略：与每个输出端口关联的 FIFO 缓冲区池。该策略处理两种小元类型*，分别称为“红色”和“绿色”。如果端口队列中没有空间容纳新小元，交换机会先尝试丢弃一个红色小元。如果没有此类小元，交换机将丢弃一个绿色小元。

下面我们列出示例交换机的小元缓冲区类型声明。该类型是第 10.4.2 节中讨论的类型 CBuf 的扩展。

```
class FifoItem : public CBuf {
    friend class Fifo;
    FifoItem *prev, *next; Fifo *Pool;
    FifoItem (Cell *cl) {
        load (cl); prev = next = NULL; Pool = NULL;
    };
    void free () { Pool->Used--; delete this; };
};
```

该扩展包含三个指针；其中两个（prev 和 next）提供实现 FIFO 队列所需的双向列表链接，第三个（Pool）指向缓冲区链接所在的缓冲池（FIFO 队列）。标准构造函数根据指定的小元构建缓冲区，并将三个指针初始化为 NULL。free 方法释放分配给缓冲区结构的内存，并递减缓冲池的使用计数。

上述声明中提到的类 Fifo 作为 FifoItem 的“友元”，表示与给定输出端口关联的实际存储。其完整结构如下：

```
class Fifo {
    FifoItem *Head, *Tail; int MaxSize, Used;
    void discard (FifoItem *f) {
        if (f->prev != NULL) f->prev->next = f->next;
        if (f->next != NULL) f->next->prev = f->prev;
        if (f == Tail) Tail = f->prev;
        if (f == Head) Head = f->next;
        f->free ();
    };
    Fifo (int s) {
        Head = Tail = NULL; MaxSize = s; Used = 0;
    };
    CBuf *head () {
        CBuf *h;
        if (Head) {
            h = Head;
            if ((Head = Head->next) != NULL) Head->prev = NULL;
            return h;
        } else return NULL;
    };
    void add (Cell *cl) {
        FifoItem *f;
        if (Used == MaxSize) {
            for (f = Tail; f != NULL; f = f->prev)
                if (flagSet (f->cell) (). Attributes, RED) break;
                discard (? ? f : Tail);
        }
        f = new FifoItem (cl); f->Pool = this;
        if (Head) {
            Tail->next = f; f->prev = Tail; Tail = f;
        } else
            Tail = Head = f;
        Used++;
    };
};
```

两个指针属性 Head 和 Tail 分别指向队列中的第一个和最后一个小元缓冲区。MaxSize（由构造函数设置）给出缓冲池的最大容量，Used 指示当前队列中存储了多少个小元。head 方法从队列中移除第一个小元缓冲区，并返回指向该缓冲区的指针。请注意，直到负责传输小元的输出进程完成其任务并为小元缓冲区执行 free 之前，缓冲区都不会被释放（参见第 10.4.1 节）。

希望将小元存入 FIFO 存储的进程应调用 add 并将小元指针作为参数。如果缓冲池已满（Used == MaxSize），该方法将丢弃最后入队的红色小元，或者如果找不到红色小元，则直接丢弃最后一个小元。随后，add 创建一个包含该小元的新 FifoItem，将其追加到 FIFO 列表末尾，并将使用计数加一。

现在我们准备查看交换机类型的声明。

```
station ASwitch : Switch {
    ConnPool *Connections; Fifo **Buffers; TIME Ctimeout;
    int *RouteSize, *Routes, *Allocated, *Bandwidth;
    void setup (int np) {
        Switch::setup (np);
        Connections = new ConnPool; Buffers = new Fifo* [np];
        RouteSize = new int [np]; Routes = new int [np];
        Allocated = new int [np]; Bandwidth = new int [np];
        for (int i = 0; i < np; i++) Allocated [i] = 0;
    }
    void callCell (Cell*, int);
    int admit (Cell*);
    void cancel (Cell*, int);
    void dataCell (Cell *cl, int BIdx) {
Buffers [BIdx] -> add (cl);
Arrivals [BIdx] -> put ();
};
CBuf *acquire (int BIdx) {
return Buffers [BIdx] -> head ();
};
};
};
```

唯一未指定的类型是 ConnPool，用于描述交换机当前正在处理的连接集合。除 Connections 之外，连接建立过程（此处不讨论）还使用四个整数数组、属性 CTimeout 以及三个方法：callCell、admit 和 cancel。

数组 Buffers 表示与各个输出端口关联的 FIFO 缓冲区集合。尽管该数组由 ASwitch 的 setup 方法创建，但用缓冲池填充它（以及 setup 方法未填充的其他数组）的操作将由负责构建网络并为各个交换机分配特定配置参数的模块执行。

类型 ASwitch 重新定义了 Switch 的虚方法，用于描述其缓冲策略（dataCell 和 outCell）以及连接建立算法（callCell）。dataCell 执行的简单操作是将新小元添加到与端口关联的 FIFO 缓冲区中。同样，outCell 从指示输出端口对应的缓冲区中提取第一个传出小元（头部）。

### 参考文献

- 1. S. BUDKOWSKI and P. DEMBINSKI, Computer Networks and ISDN Systems, 3, 3-23, (1987).
- 2. T. BOLOGNESI and E. BRINKSMA, Computer Networks and ISDN Systems, 14, 25-59, (1987).
- 3. L. LOGRIPPO et al., Software Practice and Experience, 18, 557-563, (1988).
- 4. G. HOLZMANN, Design and Validation of Computer Protocols (Prentice-Hall, 1971).
- 5. R. MILLS and S. SKINNER, "CONMET III: The New Enterprise-wide Performance Analysis Tool," in Proceedings of MAS-COTS'93, (San Diego, CA, Jan. 1993), 349-350.





- 6. C. PALMER, M. NAGHSHINEH, 和 J. CHEN, “GILDA 局域网设计工具,” 在 MASCOTS’93 论文集中, (圣地亚哥, CA, 1993 年 1 月), 353-354.
- 7. J. JUMP 和 S. LAKSHMANAMURTHY, “NETSIM: 一种通用互连网络模拟器,” 在 MASCOTS’93 论文集中, (圣地亚哥, CA, 1993 年 1 月), 121-125.
- 8. P. GBURZYNSKI 和 P. RUDNICKI, 《软件实践与经验》, 21, 51-76, (1991).
- 9. B. R. BERTAN, 《IEEE 消费电子学汇刊》, 35, 557-563, (1989).
- 10. P. GBURZYNSKI 和 P. RUDNICKI, 《IEEE 通信选区期刊》, 7, 424-427, (1989).
- 11. P. GBURZYNSKI 和 P. RUDNICKI, “关于 MAC 层协议的可执行规格、验证与测试,” 在第 9 届 IFIP WG 6.1 国际协议规格、测试与验证研讨会论文集中, (北荷兰, 荷兰, 1989 年 6 月), 261-273.
- 12. P. GBURZYNSKI 和 G. SHANKAR, “面向 ATM 多媒体应用的分层视频编码算法,” 在第 33 届 Allerton 通信、控制与计算年会论文集中, (厄巴纳, IL, 1995 年 10 月), 付印中.
- 13. P. GBURZYNSKI 和 P. RUDNICKI, 《Infor》, 27, 183-205, (1989).
- 14. P. GBURZYNSKI, 《局域网与城域网协议设计》, (Prentice-Hall, 1996).
- 15. P. GBURZYNSKI 和 P. RUDNICKI, “关于通信信道的形式建模,” 在 IEEE INFOCOM’89 论文集中, (渥太华, 加拿大, 1989 年 4 月), 143-151.
- 16. R. GROZ, “基于观察者方法的仿真中协议属性的无限制验证,” 在 IFIP WG 6.1 协议规格、测试与验证研讨会论文集中, (北荷兰, 荷兰, 1986 年 6 月), 255-266.
- 17. R. ROOJOLAMINI, V. CHERKASSKY, 和 M. GARVER, 《IEEE 计算机》, 27, 17-28, (1994).

### 11.1. 引言

网络可靠性关注大类多组件系统的可靠性度量。一般来说，此类系统的结构由 $M$ 个二元变量的二元函数表示，其中 $M$ 是组件的数量。令 $\Phi$ 表示这样的结构函数。我们采用通常的约定：1 表示运行状态（设备、组件或系统处于运行或正常状态），0 表示故障或停机状态。此类系统的状态向量是一个向量 $\vec{x} = (x_1, \dots, x_M)$，其中 $x_i$ 是第 $i$ 个组件的可能状态，0 或 1。采用此记法，

```
\(\Phi : \{0, 1\}^M \longrightarrow \{0, 1\}\)
\(\vec{x} \mapsto \Phi(\vec{x}) = \begin{cases} 1 & \text{if the system is up when the state vector is } \vec{x}, \\ 0 & \text{if the system is down when the state vector is } \vec{x}. \end{cases}\)
```

结构函数 $\Phi$ 定义了整个系统被视为运行状态的条件。请注意，这取决于需要评估的方面。经常将多个结构函数与单个系统关联，以分析不同的功能或在不同假设下对其进行研究。通常假设结构函数是相干的，对应于验证以下属性的系统：(i) 当所有组件都停机（resp. 运行）时，系统停机（resp. 运行）；(ii) 如果系统运行（resp. 停机）且我们将某个组件的状态从 0 改为 1（resp. 从 1 改为 0），系统保持运行（resp. 停机）；(iii) 所有组件都是相关的。形式上，这可以写成如下方式：令 $\vec{0}$（resp. $\vec{1}$）表示所有条目均等于 0（resp. 等于 1）的状态向量，令 $\vec{x} \le \vec{y}$ 表示对所有 $i$ 的关系 $x_i \le y_i$，令 $\vec{x} < \vec{y}$ 表示 $\vec{x} \le \vec{y}$ 且存在某个 $j$ 使得 $x_j < y_j$ 的事实，并令 $(\vec{x}, 0_i)$（resp. $(\vec{x}, 1_i)$）表示从 $\vec{x}$ 构造的通过将 $x_i$ 设置为 0（resp. 设置为 1）得到的状态向量。那么，$\Phi$ 是相干的，当且仅当 (i) $\Phi(\vec{0}) = 0$, $\Phi(\vec{1}) = 1$; (ii) 如果 $\vec{x} < \vec{y}$ 则 $\Phi(\vec{x}) \le \Phi(\vec{y})$ 且 (iii) 对每个组件 $i$ 存在某个状态向量 $\vec{x}$ 使得 $\Phi(\vec{x}, 0_i) \neq \Phi(\vec{x}, 1_i)$（因此，由于 (ii)，$\Phi(\vec{x}, 0_i) = 0$ 和 \(\Phi(\vec{x}, 1_i) = 1\)）。在后续内容中，我们将始终假设所考虑的系统是相干的。

在指定函数 \(\Phi\) 后，定义一个概率结构。通常的框架是假设第 \(i\) 个组件的状态是一个随机二元（伯努利）变量（r.v.）\(X_i\)，并且 $M$ 个 r.v. \(X_1, ..., X_M$ 是独立的。这些 r.v. 的分布，即在此情况下的数值 \(r_i = Pr(X_i = 1)$（*基本可靠性*）是输入数据。输出参数是系统的可靠性 \(R$，定义为

\(R = Pr(\Phi(\vec{X}) = 1) = E(\Phi(\vec{X}))\) (1)

其中 \(\vec{X} = (X_1, ..., X_M)$。请注意，这是一个静态问题，即分析中未明确使用时间。当考虑时间关系时，上下文会发生变化，通常进行分析的一般框架是随机过程理论，特别是马尔可夫过程理论。有关一般理论（包括动态模型）的阐述，读者可参阅 Barlow 等人^8、Belyaev 等人^10 和 Gerstbakh^21。

指定结构函数有不同的方法。我们在这里关注的是最广为人知的一类模型，有时称为*随机图*或简单地称为*网络*。它们特别适用于通信网络分析，非常有用。例如，故障树是另一种类似且广泛使用的描述工具。随机图是其元素由概率加权的图。它们的主要应用领域是通信网络分析，我们将在此将其作为参考系统。线路由边（或在有向情况下由弧）建模，顶点表示节点。此类（以及本文中）的基本模型是带有完美节点的无向图（假设线路是双向的），完美节点对应于节点可靠性远高于线路可靠性的情况。假设图是连通的且没有自环。某一时刻线路 \(i$ 的状态是一个二元随机变量 \(X_i$。然后通过图的某些属性来指定结构函数 \(\Phi$。更具体地说，令 \(\mathcal{G} = (\mathcal{V}, \mathcal{E})$ 表示图，其中 \(\mathcal{V}$ 是顶点集，\(\mathcal{E}$ 是边集（在某些情况下，我们将明确考虑*多重图*，其中两个顶点之间可以有多条边）。在固定考虑时刻，运行线路集 \(\mathcal{E}'$ 定义了前一图的一个随机子图 \(\mathcal{G}' = (\mathcal{V}, \mathcal{E}')$。系统的可靠性随后是 \(\mathcal{G}'$ 具有某些图属性的概率。例如，如果我们关心所有节点能够相互通信，并希望量化网络支持此功能的能力，则相应的度量 $R_V$，称为全端可靠性，是 $G'$ 是连通的概率。另一个重要情况是用户只关心两个特定节点（通常称为源和终端）之间的通信。将这些节点表示为 $s$ 和 $t$，相关的度量是所谓的 2 端或源到终端可靠性，$R_{s,t}$，定义为在 $G'$ 中存在至少一条 $s$ 和 $t$ 之间且所有线路均运行的路径的概率。这种具有“入口”点 $s$ 和“出口”点 $t$ 的图的最后一种情况（即使图是无向的，术语也仍被使用）具有广泛的应用领域，因为它是描述系统结构、其框图的通用工具，不仅限于通信领域。例如，它广泛用于电路分析，或者更一般地说，用于电气系统的描述。先前考虑的度量是 $\mathcal{K}$–端可靠性的特例，其中定义了节点的一个子集 $\mathcal{K}$，相关的度量 $R_{\mathcal{K}}$ 是 $\mathcal{K}$ 中的所有节点都能通信的概率，即 $\mathcal{K}$ 的节点属于 $G'$ 的同一连通分量的概率。迄今为止，网络可靠性领域的大部分研究工作都集中在对该度量（精确或近似）的评估以及先前描述的两个特例（$R_V$ 和 $R_{s,t}$）上。

这些问题（以及其他几个相关的可靠性问题）已受到研究界的高度关注。大量已发表的论文致力于求解这些问题（参见，例如，Locks 等人^31、Colbourn^14 和 Ball 等人^5 以获取参考），主要由于两个原因：这些模型的广泛使用，特别是在通信网络领域，以及在一般情况下计算这些度量属于 #P–完全类（Valiant^61, Ball^1），这是一类已知不在 NP 中的 NP–难问题。请记住，#P–完全问题等同于计算一个 NP–完全问题的解的数量。这意味着 #P–完全问题至少和 NP–完全问题一样困难。这一最后事实证明了寻找更快求解方法的持续努力是合理的。即使在非常受限（且重要）的图族中，问题仍然属于 #P–完全类。例如，Provan^41 表明，$R_{s,t}$ 的计算在 $s,t$–平面图（即节点 $s$ 和 $t$ 位于边界的平面图）且顶点度至多等于三的图族中仍然是 #P–完全的。

网络可靠性技术有广泛的应用领域。




我们在电力网络、交通系统（尤其是城市交通系统，参见例如 Sanso et al.^46）、互连网络（即连接多处理机计算机内部处理器、存储器和其他设备的网络）、容错计算机体系结构等的评估中发现这些问题。如前所述，一个核心应用领域是通信系统的评估。诸如前文介绍的“连通性”度量等的有用性，在使用动态路由的分组交换通信网络中显而易见，该路由允许在链路失败时重新路由数据。必须指出，许多现代分组交换网络相当密集，所考虑的可靠性度量往往接近于1。这种“高可靠性”问题将在文本中再次出现，在第11.5节和第11.7节中。

本文旨在介绍该领域，并探讨如何分析实际规模问题这一实际问题。我们将在第11.2节和第11.4节讨论一些基本的精确计算方法，并在第11.3节讨论用于尝试减小模型规模的技术。必须指出，所有这些技术，事实上所有已知的精确技术，都无法处理拥有，比如说，一百个元件的网络（当然，特定类型的拓扑除外）。例如，在Hyang et al.^28于1981年发表的综述中，作者将大型系统（从可靠性评估角度）定义为拥有超过10个元件的系统，并表示超过20个元件通常会使可靠性计算不可行。在较近期的论文Provan^40中，阈值设定在约50个元件左右。我们的经验证实了这一最后数字。在通信网络领域，常见规模通常更大。例如，在Grotschel et al.^29中，作者报告了在确定性背景下分析真实光纤电话网络拓扑的计算结果。他们给出了由Bell Communications Research提供的七个网络的规模，范围从36个节点和65条边到116个节点和173条边。他们还表示，在这种通信系统中，实际实现中的节点数量不超过，比如说，200个节点。在Grotschel et al.^24中，同一作者报告了船舶全球通信系统中链路连接的一个现实模型，拥有494个节点和1096条边。不用说，在这些情况下精确方法毫无用处。然而，Monte Carlo算法似乎是获得（概率性）可靠性问题答案的一种有效方法，即使对于拥有，例如，超过一百个元件的网络也是如此。

第11.5节专门介绍这些技术。Monte Carlo方法有其自身的缺点；这里讨论了一些用于处理这些缺点的技术。对于小型模型，比如说拥有少于40或50个元件的模型，我们的经验表明最强大的技术是分解法（第11.4节）。第11.6节讨论了界限，在某些情况下可能是一种替代方案，特别是在无法获得精确结果或应用Monte Carlo方法时。结论在第11.7节中报告。

### 11.2. 直接方法

计算R最直接的暴力方法是简单地列出整个状态向量集合，检查每一个网络是否可运行。我们有

```
R = \sum_{\vec{x} \in \Phi(\vec{y}=1)} Pr(\vec{X} = \vec{x})
= \sum_{\vec{x} \in \Phi(\vec{y}=1)} \left( \prod_{i|x_i=1} r_i \right) \left( \prod_{j|x_j=0} (1-r_j) \right).
```

该公式显然对任何结构函数Phi都有效。问题是，由于涉及的项数，它很快就无法使用。对于我们的参考模型，一个具有完美节点和M条边的无向图，我们有2^M个状态向量。

第二种暴力方法是应用Poincare公式，使用最小路径或最小割集。让我们来发展最小路径版本。路径向量是使Phi(x) = 1的状态向量x。路径集，或简称为路径，是一组元件，如果它们都正常工作，则系统正常。如果x是路径向量，则边集O(x) = {i | x_i = 1}是一条路径；如果pi是一条路径，则任何使O(x) = pi的x都是路径向量，因为Phi是相干的。最小路径向量是路径向量x，使得对于任何y < x，都有Phi(y) = 0。同样，最小路径集（或简称为最小路径）是路径pi，使得它的任何真子集都不是路径。例如，关于R_st度量，路径对应于图论中节点s和t之间的标准路径概念；最小路径对应于源点和终点之间的基本路径（不访问任何节点超过一次的路径）。如果考虑全终端度量，则路径是G的生成子图，最小路径是G的生成树。

让我们用{pi_1, ..., pi_MP}表示某种顺序下的最小路径列表，并用$P_m$表示事件：“第m个最小路径中的每个链路都在工作”。那么，

```
\{\Phi(\vec{X}) = 1\} = \bigcup_{m=1}^{MP} P_m.
```

问题是这些事件不是互不相交的。应用Poincare公式，我们可以写

```
R = \sum_{m=1}^{MP} (-1)^{m-1} \sum_{1 \le h_1 < h_2 < \dots < h_m \le MP} \text{Pr} \left( \bigcap_{j=1}^m P_{h_j} \right)
```

这可以写得更明确为

```
R = \sum_{m=1}^{MP} (-1)^{m-1} \sum_{1 \le h_1 < h_2 < \dots < h_m \le MP} \prod_{i \in \cap_{j=1}^m s_{h_j}} r_i.
```

这甚至比完整状态枚举更糟糕（至少在天真实现中），因为前一个公式包含$2^{MP} - 1$项，而$MP$通常在网络规模（例如边数）中是指数级的。例如，可以很容易地证明，图11.1所示图中对应于标记节点之间源点到终端可靠性的最小路径数量（即图中这些节点之间基本路径的数量）是$MP = (\sqrt{2})^{M+1}$

![](img/ee6f45e0bb55740277c3dd78c38f2d88_296_0.png)

图11.1：“梯形”图

然而，Poincare公式导致许多项被抵消，一些研究工作遵循这一想法。例如，在Satyanarayana$^{48}$和Satyanarayana et al.$^{50}中，作者给出了仅生成结果项的算法。

从(2)，我们可以写

```
\{\Phi(\vec{X}) = 1\} = \bigcup_{m=1}^{MP} \left( P_m \cap \bigcup_{j=1}^{m-1} \overline{P_j} \right)
= P_1 \cup (\overline{P_1} \cap P_2) \cup (\overline{P_1} \cap \overline{P_2} \cap P_3) \cup \dots
```

这是所谓的*不相交乘积和*方法的起点。好处是事件$(P_m \cap_{j=1}^m P_j)$是不相交的，因此，我们可以简单地相加概率。现在的问题是构建这些事件（及其概率的计算）。这种方法的几个例子是Fratta et al.$^{20}$、Abraham$^1$、Ahmad$^2$、Ahmad et al.$^3$。另请参见Locks$^{30}$、Niessen et al.$^{36}$以及Colbourn$^{14}$中的其他参考文献。这些技术通常需要预先生成整个最小路径列表。在Marie et al.$^{32}$中，展示了如何通过改进Ahmad$^2$和Ahmad et al.$^3$提出的方法来避免这一问题。另一个有趣的案例是Granov et al.$^{22}$中提出的工作，而不是添加形式为$\prod_{i \in I} r_i$或形式为$\prod_{i \in I} r_i \prod_{j \in J} (1 - r_j)$的项（其中$I$和$J$是某些不相交的边集），构建的项形式为

```
$$\prod_{i \in I} r_i \prod_{h=1}^H \left( 1 - \prod_{j \in J_h} r_j \right),$$
```

其中$J_1, J_2, ...$也是不相交的边集。可以证明，这对应于许多第一种形式项的总和。底层关键概念是多变量立方体反演（参见Miller$^{44}$）。另请参见Heidtmann$^{26}$以了解类似方法。Granov et al.$^{22}$中提出的算法的不同代数表述及一些扩展已在Veeraraghavan et al.$^{52}$中发表。在Marie et al.$^{32}$中，相同方法以更紧凑和概率的形式呈现；此外，Marie et al.$^{32}$中的版本相对于原始版本降低了计算成本。

此处必须指出，还可以采用使用最小割集的对偶方法。*切向量*是使$\Phi(\vec{z}) = 0$的状态向量$\vec{z}$。*切集*，或简称为*切*，是一组元件，如果它们都失效，则系统失效。如果$\vec{z}$是切向量，则边集$Z(\vec{z}) = \{i | z_i = 0\}$是一个切；如果$\gamma$是一个切，则任何使$Z(\vec{z}) = \gamma$的$\vec{z}$都是切向量（$\Phi$是相干的）。*最小切向量*是切向量$\vec{z}$，使得对于任何$\vec{y} > \vec{z}$，都有$\Phi(\vec{y}) = 1$；*最小切*是切$\gamma$，使得它的任何真子集都不是切。在某些情况下，使用最小割集比使用最小路径有优势，因为图中最小割的数量通常少于最小路径的数量。例如，在图11.1所示的“梯形”拓扑情况下，相对于$R_{s,t}$度量，有$(M+1)^2/9$个最小割。一种极端情况是完全图的情况，如果$n$是节点数量（因此有$n(n-1)/2$条边），考虑全终端度量会导致$n^{n-2}$个最小路径（生成树）


和 2ⁿ⁻¹ - 1 个最小切集。我们没有足够的篇幅详细阐述两种方法之间的差异；建议读者查阅 Colbourn¹⁴ 及其中的参考文献。

还有许多其他论文给出了可被归类为“直接”的算法，这里的意思是系统的拓扑结构没有被显式利用。这些方法基本上涉及布尔代数，旨在减少展开式中的项数和/或尽可能高效地计算不相交乘积的概率。这些工作中探讨的另一点是，计算工作量对最小路径（或最小切集）列表的顺序敏感，并且已经提出了一些启发式方法来选择该顺序（例如，参见 Ball et al.⁷；另请参见 Ahmad et al.³ 对原始算法（发表于 Ahmad²）所作的改进）。

如前所述，这些精确方法在评估包含，例如，超过 50 个元件的网络时会失效，因为它们的计算时间成本。在下一节中，我们将回顾一些用于减小模型规模的技术。

### 11.3. 约简技术

这里的想法是开发低成本（实际上是多项式成本）的简化方法，这些方法可以作为预处理器应用，以减小原始问题的规模。这些方法不一定有效，也就是说，图可能对它们不可约，但与求解初始模型所需的总时间相比，额外开销可以忽略不计。在许多情况下，可以执行简化，并且总求解时间的收益显著高于应用它们所需的相关成本。

最广泛使用的约简技术是简化原始图的串-并部分图。考虑 K 端子可靠性。如果两条边 i 和 j 相邻，且它们唯一的公共顶点不属于 K，则称它们为 K-串联。可以轻松验证，将它们替换为一条新的单边，并将其基本可靠性设置为乘积 rᵢrⱼ，会得到一个具有相同可靠性 Rₖ 的新图。在并联边的情况下也可以进行类似操作，即考虑多重图（请注意，串联约简后可能会出现并联边）。这些众所周知约简的递归应用显然在数据规模上是多项式的。也找到了扩展。例如，请参见 Satyanarayana et al.⁴⁷ 了解所谓的多边形-链技术，它推广了串-并技术。作为示例，图 11.1 所示的图族（关于标记节点对是串-并不可约的）可以使用 Satyanarayana et al.⁴⁷ 中提出的技术，在边数上以多项式时间（实际上是线性时间）求解。

还采用了其他方法来处理平面图族的子类。一项调查可见于 Locks et al.³¹。连通性属性也可以用作分治方法。例如，假设考虑的度量是 R_{s,t}，且源节点和终端节点属于不同的块 G_1 和 G_2，并且 G 中恰好有两个块。换句话说，假设 G_1 和 G_2 是原始图的部分图，仅有一个顶点 v 共同，其中 s ∈ G_1 且 t ∈ G_2，v ≠ s, t。那么，很明显 R_{s,t} = R_{s,v}R_{v,t}，其中 R_{s,v} 涉及 G_1，R_{v,t} 涉及 G_2。这一观察导致了利用双连通分量分解，并可以推广到三连通分量（Hagstrom⁴⁵）。

无论如何，有时我们有小模型需要评估，也许代表某个更大系统的一部分，可以考虑精确技术。在下一节中，我们将回顾一类强大的精确方法，这些方法明确利用拓扑属性，并特别利用前面介绍的约简技术。

### 11.4. 分解法

对于图 G 的任意边 i，其收缩包括消除这条边并“合并”其两个端点；得到的图记为 Gᵢ，比 G 少一个节点和一条边。仅删除边 i 会得到图 G_d，它与 G 具有相同的节点集，但少一条边。

考虑无向图 G 上的 R_{s,t} 度量。分解法是一类基于以下关系的算法：对于任意边 i ≠ (s,t)，

```
R_{s,t}(G) = r_i R_{s,t}(G_i^c) + (1 - r_i) R_{s,t}(G_i^d). (3)
```

即使 i = {s,t}，通过定义 R_{s,s} = 1，该关系也成立。这可以推广到 R_K 度量：

```
R_K(G) = r_i R_K(G_i^c) + (1 - r_i) R_K(G_i^d) (4)
```

其中，如果边 i 的至少一个端点不在 \(\mathcal{K}\) 中，则 \(\mathcal{K}' = \mathcal{K}\)；如果 \(i = \{x, y\}\) 且 \(x, y \in \mathcal{K}\)，则 \(\mathcal{K}' = (\mathcal{K} - \{x, y\}) \cup \{z\}\)，节点 \(z\) 是一个新节点，表示收缩边 i 的端点 \(x\) 和 \(y\) 的结果。关系 (4) 仅通过条件化组件 \(i\) 的状态得到。它允许将原始问题归约为计算两个更小图的可靠性。回顾 \(M\) 是图的边数，递归使用 (4) 会导致一个具有 \(2^M - 1\) 个节点和 \(2^{M-1}\) 个叶子的二叉树。为了避免这种情况，在每个分解步骤之前应用约简技术。其想法是，迟早会出现简化，通过消除许多中间节点来减小构建树的规模。

报告的经验表明，一般来说这种方法运行速度快。当然，在最坏情况下，约简在树的构建过程中较晚出现，计算时间随网络规模呈指数增长。分解算法的另一个重要属性是它们需要 \(O(M^2)\) 的存储空间，因为用于实现递归过程的栈最多有 \(M - 1\) 的大小。回顾，相比之下，布尔技术通常需要从最小路径或最小切集集合开始，其基数通常随图中元素数量呈指数增长。

一旦用户选择了要应用的约简技术，算法的关键部分就是选择要条件化的边（*枢轴步骤*或*选择边步骤*）。首先可以观察到，不同的选择策略会导致大小不同的树。考虑到两端子可靠性度量，Satyanarayana et al.⁴⁹ 在串-并约简的情况下发展了一般理论，从而得出了一个最优边选择过程。最优意味着该过程在相关的二叉树中生成尽可能少的叶子节点，也就是说，树的大小是尽可能小的。关于更一般的多边形-链约简的类似结果，请参见 Wood⁵³。

让我们在此介绍应用串-并约简时最优选择方法的基本原理。度量是源到终端可靠性。如果 \(x\) 是 \(\mathcal{G}\) 的一个顶点，我们用 \(\mathcal{G} - x\) 表示通过删除节点 \(x\) 及其相邻边得到的 \(\mathcal{G}\) 的子图。如果 \(\mathcal{G}\) 有超过两个顶点且 \(\mathcal{G} - x\) 不连通，则顶点 \(x\) 是 \(\mathcal{G}\) 的 *割点*。设 \(u, v\) 为 \(\mathcal{G}\) 的两个不同顶点。如果 \(\mathcal{G}\) 的任何边都属于 \(u\) 和 \(v\) 之间的一条最小路径，则图 \(\mathcal{G}\) 是 \(u, v\)-*连贯* 的。设 \(\mathcal{G}\) 是一个 \(u, v\)-连贯图。如果 \(u\) 和 \(v\) 之间的一族最小路径 \(\mathcal{F} = \{\mu_1, \dots, \mu_L\}\) 的所有 \(\mu \in \mathcal{F}\) 的并集是 \(\mathcal{G}\)，则称其为 \(\mathcal{G}\) 的 \(u, v\)-*构造*。\(\mathcal{G}\) 的 *有符号支配数* $d_{u,v}$ 是奇数个最小路径的 \(u, v\)-构造数减去偶数个最小路径的 \(u, v\)-构造数。*支配数* $D_{u,v}$ 是 $d_{u,v}$ 的绝对值。这些定义扩展到任何图 \(\mathcal{G}\)：如果 \(\mathcal{G}\) 不是 \(u, v\)-连贯的，则设置 $d_{u,v} = 0$ 和 $D_{u,v} = 0$。可以证明，如果 \(\mathcal{G}\) 是 \(u, v\)-连贯的，则 $D_{u,v} > 0$。此外，\(\mathcal{G}\) 可以通过 \(u, v\)-串-并约简完全约简（为 \(u\) 和 \(v\) 之间的一条单边），当且仅当 $D_{u,v} = 1$。支配数具有许多有趣的性质。两个基本性质是，对于 \(\mathcal{G}\) 的任何边 $e$，

\[D_{s,t}(\mathcal{G}) = D_{s,t}(\mathcal{G}_e^c) + D_{s,t}(\mathcal{G}_e^d) \tag{5}\]

并且支配数在 \(s, t\)-串-并约简下保持不变。

Satyanarayana et al.⁴⁹ 的主要结果指出，如果 \(\mathcal{G}\) 没有约简为一条单边，如果它是一个 \(s, t\)-连贯图，并且它是 \(s, t\)-串-并不可约的，那么存在一条边 \(e\)，使得图 \(\mathcal{G}_e^c\) 和 \(\mathcal{G}_e^d\) 都是 \(s, t\)-连贯的。此外，如果由选择过程选择了这样的边，则二叉树在大小上是最优的（其叶子数正好等于 \(D_{s,t}(\mathcal{G})\)，即原始图 \(\mathcal{G}\) 的支配数，假设其为 \(s, t\)-连贯）。为了证明这一结果，关键属性是关系 (5)（参见 Wood⁴⁴）。在 Wood⁴³ 中，对多边形-链约简进行了这些结果的扩展；使用了一个称为 *最小支配数* 的不同不变量，但原理与串-并简化对应的原理相似。

实现一个有效的最优选择过程仍然是一个问题。主要参考文献 Satyanarayana et al.⁴⁹ 对此并不十分明确。一些细节可见于 Wood⁴⁴。该方法需要处理图的三连通分量。在 Hopcroft et al.²⁷ 中，作者给出了一种将图分解为其三连通分量的 \(O(M)\) 方法。可以说，实现他们的算法是一项艰巨的任务。例如，在 Resende⁴³ 中提出了一种不同的 \(O(M^2)\) 选择过程，而在 Page et al.³⁷ 中，作者建议随机选择下一条用于条件化的边，如果它不是好的则回溯。在 El Khadiri et al.¹⁷ 中，报告了最优策略实现的一些数值结果。为了说明算法的时间成本，让我们考虑具有 \(n\) 个节点的完全图 \(K_n$。表 11.1 给出了分解算法作为 \(n$ 的函数的执行时间以及任何最优树上的相应叶子数。

我们测试中使用的一种更稀疏的拓扑结构如图 11.2 所示。我们根据中央矩形的行数将此图记为 \(s_c$。





| n | 边数 | L = Ds,t | CPU 时间 |
|---|---|---|---|
| 8 | 28 | 720 | 3.5 秒 |
| 9 | 36 | 5040 | 25 秒 |
| 10 | 45 | 40320 | 3 分钟 20 秒 |
| 11 | 55 | 362880 | 30 分钟 |
| 12 | 66 | 3628800 | 4 小时 56 分钟 |

表 11.1：因式分解二叉树中叶子数 L 以及 Satyanarayana 等人$^{49}$ 的因式分解算法在完全图 Kn 的顶点数函数下的执行时间（秒，Sun-4）。Kn 的支配数为 Ds,t(Kn) = (n - 2)!。

图 s1 是源点和终点之间的一条单边；s2 是著名的“桥”拓扑。这个图族的一个良好性质是，如果所有基本可靠性都等于 1/2，则 Rs,t = 1/2（这由对偶性论证得出）。这允许用已知 Rs,t 可靠性且连通度不算很高的任意大规模网络来测试算法：在 sk 中有 $k^2 - k + 2$ 个节点，$2k^2 - 2k + 1$ 条边，平均度为 $4 - 6/(k^2 - k + 2)$，其值对所有 k > 2 都在 3 和 4 之间。与实际通信网络拓扑相比，由于其规则性，sk 具有相当高的线路密度。

![](img/ee6f45e0bb55740277c3dd78c38f2d88_302_0.png)

图 11.2：规则拓扑 s5

例如，因式分解法对图 s4 的评估只需几秒钟，对图 s5 的评估大约需要 15 分钟（在 Sun-4 上）。相应的支配数分别为 868 和 230274。我们的不相交乘积算法实现中，没有一个对 s4 的计算时间少于 30 秒，并且我们在对 s5 进行一天计算后停止了它们。

如果在 s5 中添加第五行构建一个“中心正方形”，即一个拥有 27 个节点（而非 22 个）和 50 条边（而非 41 条）的图，因式分解程序的计算时间将从 15 分钟增加到约 4 小时。然而，如果我们考虑 $s_e$，即一个拥有 32 个节点和 61 条边的网络，因式分解程序在运行一周后仍未完成计算便被停止。请注意，这些执行时间与 $r_i$ 的有效值和输出 $R_{st}$ 无关。这相对于下一节中介绍的对这些值敏感的统计方法是一个优势。然而，如果系统的可靠性不过高，统计方法允许分析精确方法失效的大型拓扑。这是下一节的主题。

### 11.5. 蒙特卡洛

标准蒙特卡洛法对可靠性 $R$ 的估计包括生成 $\vec{X}$ 的独立样本 $\vec{X}^{(1)}, \dots, \vec{X}^{(N)}$，并用无偏估计量估计未知参数 $R$：

$\hat{R} = \frac{1}{N} \sum_{n=1}^N \Phi(\vec{X}^{(n)})$.

估计量的精度由其方差衡量，“低”值意味着“良好”的估计。我们有 $V(\hat{R}) = R(1-R)/N$。该方差由其无偏估计量 $\hat{V} = \hat{R}(1-\hat{R})/(N-1)$ 估计，并用于应用中心极限定理为 $\hat{R}$ 构建置信区间。例如，置信水平为 95% 时，$R$ 的置信区间为 $[\hat{R} - 1.96\hat{V}^{1/2}, \hat{R} + 1.96\hat{V}^{1/2}]$。要在计算机上实现此实验，需为每个变量 $X_i$ 构造伪随机版本 $X_1^{(n)}, \dots, X_K^{(n)}$，并使用适当的程序检查每个 $n$ 是否满足 $\Phi(\vec{X}^{(n)}) = 1$，其中 $\vec{X}^{(n)} = (X_1^{(n)}, \dots, X_M^{(n)})$。为获得 $\epsilon$ 的统计误差所需的实现次数 $N$ 与 $R(1-R)/\epsilon^2$ 成正比；更具体地说，例如要使 $\text{Pr}(|\hat{R} - R| \le \epsilon) \ge 0.95$，$N$ 必须满足 $N \ge (1.96)^2 R(1-R)/\epsilon^2$。这里一个重要的说明是，结构函数 $\Phi$ 不需要是相干的：我们只需要一种（高效）计算任何状态向量 $\vec{x}$ 的 $\Phi(\vec{x})$ 的方法。正如我们稍后将看到的，蒙特卡洛方法的一个优点是其能够在相当一般的条件下处理任何可计算的结构函数。

现在考虑非常可靠网络的情况，这是通常的情况。例如，让我们考虑图 $s_4$（见第 11.4 节），它有 14 个节点、25 条边，平均度为 3.57，并考虑源点到终点的度量。如果所有基本可靠性都等于 0.99，则 \( R_{s,t} \approx 0.9999999582 \)（由因式分解算法计算）。为了在 _不可靠性_ \( 1 - R_{s,t} \) 中获得几位有效数字，例如对于 \( \varepsilon = 10^{-8} \)，我们至少需要约 \( 1.6 \times 10^{11} \) 次实现。根据该算法直接实现最多 \( 10^6 \) 次实现的执行时间进行外推，粗糙蒙特卡洛方法在 Sun-4 上需要超过三年。即使对于 \( \varepsilon = 10^{-7} \)，总执行时间也约为 12 天。换句话说，标准技术在高可靠性情况下无用。幸运的是，存在强大的方法来避免这一缺点，并且比 $s_4$ 大得多的网络可以被高效评估。请指出，“高可靠性”情况不仅在关键系统的经典领域（例如涉及人类生命高风险的系统，如核反应堆或飞机控制系统）变得非常重要，而且在银行系统或现代高速电信网络等其他领域也同样重要。

从用户角度来看，蒙特卡洛技术的质量由其 _效率_ 衡量，定义为所用估计量的执行时间 \( T \) 与方差 \( V \) 的乘积。这意味着，对于固定次数 \( N \) 的实现（或通过 _缩放效率_ \( T_i \times V_i / N \)），必须根据两种不同蒙特卡洛算法 \( A_1 \) 和 \( A_2 \) 各自的效率 \( T_1 \times V_1 \) 和 \( T_2 \times V_2 \) 进行比较。更为人所知的是所谓的 _方差缩减_ 技术，其数学工作在于设计比之前具有更低 \( V \) 值的新估计量。其中一些技术需要补充信息才能应用，即 minpaths 或 mincuts 列表；问题是构建这些列表是一项艰巨的计算任务。参见 Fishman<sup>19</sup> 了解几种蒙特卡洛技术的综述。另参见 Ross<sup>46</sup>，其中在所有基本可靠性相同的模型上比较了另外两种方法。当 mincuts 列表可用时，它们的效率最大。在 Cancela et al.<sup>13</sup> 中，该技术得到了改进，同一作者在 Cancela et al.<sup>12</sup> 中提出了另一种快速方差缩减算法，可应用于组件具有不同可靠性的网络。

作为网络可靠性背景下专用蒙特卡洛算法的示例，我们在此介绍一种适用于基本可靠性相同的图且无需 mincuts 列表的技术。它在高可靠性值的情况下特别高效。它使用 mincut 的最小尺寸 \( c \)，有时称为图的 _宽度_，可由经典流算法在多项式时间内计算 Colbourn$^{14}$。该方法是 El Khadiri 等人$^{17}$ 提出的方法的一个变体，也可以看作是 Kumamoto 等人$^{29}$ 提出的方法的一种专门化，并采用了更高效的采样技术。

令 $r$ 表示线路的共同基本可靠性，令 $D = |Z(\vec{X})|$ 表示失效线路的数量，它是参数为 $M$ 和 $r$ 的二项随机变量（回顾 $Z(\vec{X})$ 是 $\vec{X}$ 中 0 项的集合）。记

$R_c = \text{Pr}(D < c) = \sum_{i=0}^{c-1} C_M^i M^{-i} (1-r)^i.$

根据 mincut 的定义，如果少于 $c$ 条线路失效，则系统必然正常工作，因此 $R > R_c$。如果我们根据事件 $\{D < c\}$ 对 $\text{E}(\Phi(\vec{X}))$ 进行条件写法，则得到

$R = \text{E}(\Phi(\vec{X})) = \text{E}(\Phi(\vec{X})|D < c)R_c + \text{E}(\Phi(\vec{X})|D \ge c)(1 - R_c). \quad (6)$

右边的第一项是 $R_c$，因为 $\text{E}(\Phi(\vec{X})|D < c) = 1$。定义一个随机向量 $\vec{Y}$，其取值集合为 $\{\vec{x} \in \{0, 1\}^M \text{ such that } |Z(\vec{x})| \ge c\}$，分布如下：对于该集合中的任何 $\vec{x}$，

$\text{Pr}(\vec{Y} = \vec{x}) = \text{Pr}(\vec{X} = \vec{x} | D \ge c) = \frac{r^{|O(\vec{x})|}(1-r)^{|Z(\vec{x})|}}{1 - R_c}.$

如果用 $R_0$ 表示期望 $\text{E}(\Phi(\vec{Y}))$，则由 (6) 得

$R = R_c + (1 - R_c)R_0. \quad (7)$

这导致 $R$ 的一个新估计量 $\bar{R}$，定义为

$\bar{R} = R_c + (1 - R_c)\bar{R}_0$

其中

$\bar{R}_0 = \frac{1}{N} \sum_{n=1}^N \Phi(\vec{Y}^{(n)})$

且 $\vec{Y}^{(1)}, ..., \vec{Y}^{(n)}$ 是 $\vec{Y}$ 的一个样本。为构造它，采用以下方法。考虑一个取值为 $\{c, c + 1, ..., M\}$ 且分布为

$\text{Pr}(D_0 = k) = \text{Pr}(D = k | D \ge c) = \frac{\text{Pr}(D = k)}{\text{Pr}(D \ge c)} = \frac{C_M^k M^{-k}(1-r)^k}{\sum_{i=c}^M C_M^i M^{-i}(1-r)^i}.$

的随机变量 $D_0$。





给定 $D_0$，失效边子集的分布在基数为 $D_0$ 的所有子集的全集上是均匀的。例如，这意味着在 $\{D_0 = k\}$ 条件下某条线路失效的概率为 $k/M$。为了根据 $\tilde{Y}$ 进行采样，我们首先从 $D_0$ 中采样，然后均匀选择 $D_0$ 条边并将其状态设为 0，其余 $M - D_0$ 条线路的状态设为 1。

估计器的精度与其标准差成正比。我们有

$$
V(\tilde{R}) = (1 - R_e)^2 V(\hat{R}_0)
$$

和

$$
V(\hat{R}_0) = \frac{R_0(1 - R_0)}{N} = \frac{(R - R_e)(1 - R)}{N(1 - R_e)^2}
$$

从而得到

$$
V(\tilde{R}) = \frac{(R - R_e)(1 - R)}{N} = V(\hat{R}) - \frac{R_e(1 - R)}{N}
$$

由于上述关系，该技术是一种方差缩减方法，尽管实际上有效的方差缩减很小，因为 $R$ 通常接近 1；这里的收益在于在给定精度下的执行时间。令 $E_1 = T_1 \times V_1/N$ 表示如前所述的标准蒙特卡洛估计器的归一化效率，$E_2 = T_2 \times V_2/N$ 表示方差缩减技术的归一化效率。基本上，$T_1 = N(\tau_s + \tau_e)$，其中 $\tau_s$ 是采样向量状态 $\tilde{X}$ 所需的时间，$\tau_e$ 是检查 $\Phi(\tilde{X}) = 1$ 所需的时间（通常是一种 DFS 算法）。由于 $V_1 = R(1 - R)/N$，我们有 $E_1 = (\tau_s + \tau_e)R(1 - R)$。对于方差缩减技术，对于 $N$ 次实现，执行时间等于 $T_2 = N(\tau'_s + \tau_e)$，其中 $\tau'_s$ 是新的采样执行时间，$\tau'_s < \tau_s$（没有足够空间进一步展开分析）。方差 $V_2$ 由 $V(\tilde{R})$ 的表达式给出，从而得到 $E_2 = (\tau'_s + \tau_e)(R - R_e)(1 - R)$。让我们看一些数值示例。例如，让我们回到 $s_4$ 图，其所有基本可靠性均等于 0.99，系统可靠性约为 $4.18 \times 10^{-6}$。我们有 $c = 4$ 和 $1 - R_e = 1.06926534 \times 10^{-4}$。方差缩减方法在约 11 分 30 秒内给出不可靠性的 95% 置信区间为 $[4.10 \times 10^{-6}, 4.34 \times 10^{-6}]$。回顾一下，标准蒙特卡洛方法的直接实现为了获得类似精度的结果，计算时间约为十二天。如果设置 $r = 0.9999$，分解算法给出 $1 - R = 5.55 \times 10^{-16}$，而蒙特卡洛技术始终在置信水平为 0.95 的情况下给出区间 $]5.06 \times 10^{-16}, 5.83 \times 10^{-16}[$，耗时不到半小时。不用说，对于相同的置信区间，如前所述实现的粗糙蒙特卡洛技术肯定无法在同一台计算机上完成评估（因为在计算结束前将不再有计算机）！让我们指出，分解算法在几秒钟内求解该网络，适用于任何 r 值，表明在这类模型范围内，它远优于统计估计。为了说明蒙特卡洛方法的优点和缺点，让我们考虑图 $s_e$，其中分解算法在一周的计算后仍未结束。如果共同的基本可靠性为 r = 0.9，我们在约半小时内得到 $1 - R \approx 1.33 \times 10^{-5}$ 的估计值，其 95% 置信区间为 $]1.14 \times 10^{-5}, 1.52 \times 10^{-5}[$（粗糙蒙特卡洛需要约 5 小时才能给出类似精度的结果）。然而，增加 r 的值会导致计算时间大大延长。对于 r = 0.99，方差缩减方法本身也耗时太长：为了获得不可靠性的两位有效数字，我们的实现需要约十天的 Sun-4 计算机时间（置信水平为 95%）。如果有关于图的其他信息，如给定参考文献所示（参见 Fishman19 和 Kumamoto et al.29），蒙特卡洛技术可以得到改进。在无法进行蒙特卡洛估计的情况下，第三种可能性是尝试边界。本主题将在下一节中简要概述。

在离开蒙特卡洛方法之前，我们必须强调它们在处理更一般上下文时的灵活性。图可以是无向图、有向图或混合图，节点可以是完美的也可以失效，还可以考虑其他可靠性度量，这些技术的基本原理仍然有效。例如，考虑随机变量 CC = "图的连通分量数"，其取值集合为 {1, 2, ..., |V|}。请注意，全端可靠性为 $R_V = \text{Pr}(\text{CC} = 1)$。因此，关于网络行为的补充信息由 CC 的分布或其期望给出。可以从随机变量 "节点通信对数"（我们将其表示为 NCP）中获得更详细的信息，其取值集合为 {0, 1, ..., |E|(|E|-1)/2}。该度量在文献中也称为韧性。其期望例如在 Mata-Montero35 中进行了分析。从关系式 NCP = $\sum_t s_t$ [t connected] 可知，其中 [A] 是事件 A 的指示函数，我们看到 E(NCP) = $\sum_{s,t} R_{s,t}$。还请注意，$\text{Pr}(\text{CC} = 1) = \text{Pr}(\text{NCP} = |E|(|E| - 1)/2)$。对该随机变量的分析可以比全端可靠性等度量提供更多关于模型系统的洞察。在 Mata-Montero35 中

观察到，两个图可能具有相同的全端可靠性而具有不同的韧性。对先前蒙特卡洛方法进行修改以估计这些度量可以简单地完成。请注意，当失效边少于 c 条时，我们有 CC = 1 和 NCP = |E|(|E| - 1)/2，因此可以遵循带有方差缩减的先前技术来改进粗糙方法。例如，考虑图 11.3 中的图，它是著名的 Arpanet 网络的一个版本。我们将所有基本可靠性设置为 r = 0.9 以避免

![](img/ee6f45e0bb55740277c3dd78c38f2d88_308_0.png)

图 11.3: Arpanet 通信网络的一个版本

长时间的计算，并允许使用读者可以轻松实现的标准蒙特卡洛技术。全端可靠性约为 0.752。由于有 21 个节点，通信对的最大数量为 21 × 20/2 = 210。蒙特卡洛估计给出 E(CC) ≈ 1.31 和 E(NCP) ≈ 197。

作为蒙特卡洛方法灵活性的另一个示例，让我们考虑度量“在故障导致图断开为两个连通分量的条件下，通信对的平均数量”。它显然提供了关于网络支持许多潜在通信能力的补充洞察。如在引言中所述，现代分组交换网络通常非常稠密。这意味着，一般来说，很难基于经典度量比较依赖于同一组节点的两种不同拓扑，因为它们的值彼此太接近。在这种情况下，条件度量如 E(NCP|CC = 2) 可能很有用。在修改先前的算法以估计该条件期望后，对于 Arpanet 模型，我们得到 E(NCP|CC = 2) ≈ 167。例如，我们发现将 r 设置为 0.95 将全端可靠性提高到 ≈ 0.933，并将 E(CC) 降低到 ≈ 1.07，但通信对的数量变化不大：我们得到 E(NCP) ≈ 207 和 E(NCP|CC = 2) ≈ 171。

### 11.6. 边界

边界方法在某些情况下可以是成本与精度之间的良好折中。例如，基于 Poincare 公式或不相连乘积和，已发布了许多边界不同可靠性度量的方法。结果不规则，强烈依赖于不同的度量（$R_{s,t}$、$R_K$、全端可靠性），不规则性既体现在方法的成本上，也体现在精度上。在众多其他论文中，读者可以参见例如最近的著作 Brecht et al.11、Beichelt et al.9、Prekopa et al.39。该主题在专著 Colbourn14 中进行了广泛讨论。另见 Roberts et al.44。在组件具有相同基本可靠性 $r$ 并将可靠性视为 $r$ 的多项式的情况下，通过边界其系数已经获得了有趣的结果（参见例如 Provan40）。

在本文中，我们只想强调在高可靠系统且最小割集列表可用时所取得的良好结果（有关构建此类列表，请参见 Colbourn14 及其中的参考文献）。我们遵循 Gerstbakh21 中的表述。使用第 11.2 节给出的符号，对于一般连贯结构函数 $\Phi$，我们可以写出

$$
1 - R = \sum_{\mathcal{Z}|\Phi(\vec{z})=0} \text{Pr}(\vec{X} = \vec{z}).
$$

按失效线路数量对项进行排序，并用 $c$ 表示模型的 *广度*，即最小割集的大小，我们得到

$$
1 - R = \sum_{i=c}^{M} \sum_{\mathcal{Z}|\Phi(\vec{z})=0, |\mathcal{Z}(\vec{z})|=i} \text{Pr}(\vec{X} = \vec{z}).
$$

让我们写 $r_i = 1 - \epsilon \theta_i$，例如，$\epsilon = 1 - \max_i \{r_i\}$ 或 $\epsilon = 1 - \min_i \{r_i\}$（假设对于所有 $i$，$0 < r_i < 1$）。如果对于所有 $i$，$r_i \approx 1$，则 $\epsilon \approx 0$。将不可靠性 $1 - R$ 写成 $\epsilon$ 的函数并考虑其在 0 处的泰勒展开，我们得到

$$
1 - R = f(\vec{\theta}) \epsilon^c + O(\epsilon^{c+1})
$$

其中 $\vec{\theta} = (\theta_1, \dots, \theta_M)$ 且

$$
f(\vec{\theta}) = \sum_{\mathcal{Z}|\Phi(\vec{z})=0, |\mathcal{Z}(\vec{z})|=c} \prod_{i \in \mathcal{Z}(\vec{z})} \theta_i.
$$





在基本可靠性相同的情况下，该表达式简化为

$1 - R = MC_\epsilon e^\epsilon + O(e^{\epsilon+1})$

其中 $MC_\epsilon$ 是大小为 c 的（最小）割集的数量。例如，再次考虑模型 $s_4$，其中 r = 0.99。不可靠性为 $1 - R = 4.18\times 10^{-9}$。我们有 c = $MC_\epsilon = 4, \epsilon = 0.01$ 且 $MC_\epsilon e^\epsilon = 4\times 10^{-8}$，这相当不错。如果 r = 0.9999，分解算法给出 $1 - R = 5.55\times 10^{-16}$，而近似 $MC_\epsilon e^\epsilon$ 给出 $4\times 10^{-16}$。请注意，即使构建最小割集列表比构建整个割集列表要便宜得多，但如果网络很大，仅计算数量 $MC_\epsilon$ 也非常昂贵（实际上，这种计算本身就是一个NP-hard问题）。

### 11.7. 结论

关于网络可靠性评估的第一个重要点是其成本：这些指标的精确计算成本非常高；几乎所有相关问题都是NP-hard的，通常只有包含几十个元素的图才能进行精确评估。

需要注意的第二个重要点是，文献中考虑了许多不同的指标：$R_k$、随机变量（如NCP）的分布或矩，有向图（或混合图）中的相应指标，或者存在故障节点的图中的指标，等等。对于其中一些指标，有许多可用的评估技术，而对于其他措施，所知甚少。验证模型是否属于某个特定类别非常重要（例如，如果它是串并联图，或者如果它属于某些平面图家族）；在这种情况下，根据拓扑类型和所考虑的指标，可以应用简化或特定算法。

第三个重要点是，没有通用且广泛使用的软件包来将这项技术应用于工业。存在针对某些公司的特定代码开发和几个大学计算机程序，但在网络可靠性领域没有广泛分发的通用工具。

关于评估技术，如果需要精确结果（并且网络大小允许的话），分解算法在可用时似乎是最快的。这里的缺点如下：

- 分解算法复杂且难以实现。

- 理论结果仅在少数情况下可用（基本上，针对无向图和 $R_K$ 指标）。

就精确分析而言，请注意布尔技术非常通用。例如，对于任何结构函数 $\Phi$ 和任何所考虑的指标，如果用户可以生成最小路径（或最小割集）列表，则可以应用不相交积和等方法。

本文讨论的第二种替代方案是蒙特卡洛方法。其主要特点如下：

- 蒙特卡洛技术在许多实际感兴趣的情况下允许评估大型网络。这在通信领域尤其重要；使用精确技术无法进行此类评估。

- 它们的效率对基本可靠性（组件的可靠性）的数值敏感。一方面，这是一个缺点，因为当这些数据值趋近于1时，粗糙蒙特卡洛的计算成本会增加；另一方面，这一事实可以被利用来设计比粗糙方法表现更好的估计技术。

- 蒙特卡洛非常通用，可以轻松适应许多指标的评估。分析技术通常表现得恰恰相反，更改指标通常会导致新的问题类。从某种意义上说，这种现象与精确方法的效率成正比：它越强大（例如，参见分解），就越难将其适应（或修改）到新的可靠性度量或新类型的模型上。

最后，界限技术也可用，有时它们会导致快速评估。如果用户对其模型有一些额外信息，例如图的宽度或最小大小的割集数量，或这些割集的列表等，则尤其如此。还可以注意到，当有此类额外信息时，存在能够高效计算精确值（在复杂性理论意义上）的算法。例如，在 Ball et al.<sup>6</sup> 中，作者提出了一种方法，以最小路径数量的多项式时间计算全端可靠性

并在 Provan et al.<sup>42</sup> 中提出了一种计算源到端可靠性的算法，其时间复杂度与最小割集数量的多项式。

所有这些领域都打开了有趣的研究问题。鑒于精确技术的成本，需要对现有算法进行进一步改进或提出新想法，这与几乎所有NP-hard问题的情况一样。就我们而言，特别有趣的是对强大的分解方法家族的工作。这些问题通常涉及组合数学、图论和算法方法论。出于相同的复杂性原因，界限技术也是一个非常有前途的研究领域。针对网络可靠性问题的蒙特卡洛方法的工作才刚刚开始。只提出了少数几种算法。相关的研究问题将前面的要点与统计问题结合起来。如前所述，某些指标尚未得到广泛分析，并且在几篇论文中还有其他提案（如本节11.5中所做的那样）。其他有趣的主题是处理依赖组件的问题以及将框架扩展到多状态系统（例如，分别参见 Ebrahimi<sup>15</sup> 和 El Neweihi et al.<sup>19</sup>）。

论文中之前未提及的另一个领域，也是需要研究工作的领域是并行化。现在有了提供比以前大得多计算能力的新架构。然而，在大多数情况下，之前讨论的算法需要进行严重修改才能在这些计算机上高效运行。例如，参见 El Khadiri et al.<sup>16</sup> 关于在具有分布式内存的多处理器机器上进行蒙特卡洛评估的一些报告结果。

最后，让我们谈谈可执行性（performability）。这个概念最初由 Meyer<sup>23</sup> 引入，旨在将可靠性（或更广泛地说，可依赖性）和性能两个方面整合到单一指标中。当我们想要考虑网络拓扑和组件可靠性以外的其他因素时（例如，如果我们想在模型中整合线路容量或系统中的流量），可以使用可执行性技术。这通常会导致多状态系统（不仅仅是像本文中那样的二进制系统），并且原则上，模型更具信息性。另一方面，该技术才刚刚起步。关于此主题的良好讨论，我们参考 Ball et al.<sup>5</sup>。

## 主要参考书目（带注释）

让我们在此概述一些主要参考文献。它们是进入此应用领域的特别重要的文本（书籍或论文）。

- **鲍尔等人**<sup>5</sup> 一份近期调查。一篇优秀的文本，可以被视为本章的补充。它有一长串参考书目。读者可以找到此处未讨论的主题的信息（复杂性问题，可执行性模型）。

- **巴洛等人**<sup>8</sup>、**别利亚耶夫等人**<sup>10</sup> 一般可靠性理论中的两个基本参考文献。它们是面向数学的文本，涵盖了可靠性的大部分背景，不仅适用于本章中的静态模型，也适用于动态模型（随机过程）。

- **科尔本**<sup>14</sup> 这本书完全专门致力于网络可靠性领域。它相当偏向代数，例如，对相同组件的特殊情况有许多细节。还详细介绍了界限技术。

- **格茨巴赫**<sup>21</sup> 一本参考书，包含本列表前两个参考文献中未找到的许多最新发展。

- **洛克斯等人**<sup>31</sup> IEEE可靠性交易的一期特刊，包含使用随机图进行可靠性评估的最重要子主题的若干优秀调查论文。

- **罗伯茨等人**<sup>44</sup> 这基于在美国罗格斯大学举办的一个完全致力于该领域的研讨会。它有16篇论文，涵盖网络可靠性及相关领域的许多主题。

## 参考文献

- 1 ABRAHAM, J. A. – 网络可靠性的改进算法。IEEE Transactions on Reliability, vol. R-28 (1), 1979年4月, 第58–61页。

- 2 AHMAD, S. – 计算网络可靠性的简单技术。IEEE Transactions on Reliability, vol. R-31 (1), 1982年4月。





- 3 AHMAD, S. AND JAMIL, A. T. M. – 计算网络可靠性的一种改进技术。IEEE 可靠性汇刊, 卷 R-36 (5), 1987 年 12 月。

- 4 BALL, M. O. – 网络可靠性分析的计算复杂性：概述。IEEE 可靠性汇刊, 卷 R-35 (3), 1986。

- 5 BALL, M. O., COLBOURN, C. J. AND PROVAN, J. S. – 网络可靠性。– 技术报告 TR 92-74, 哈佛大学, 1992。

- 6 BALL, M. O. AND NEMHAUSER, G.L. – 子模与可靠性分析问题。运筹学数学, 卷 4, 1979, 页 132-143。

- 7 BALL, M. O. AND PROVAN, J. S. – 不相交乘积与可靠性的高效计算。运筹学, 卷 36, 1988, 页 703-716。

- 8 BARLOW, R. E. AND PROSCHAN, F. – 可靠性与寿命试验统计理论。– 纽约, Holt, Rinehart & Winston, 1975。

- 9 BEICHELT, F. AND SPROSS, L. – 二进制相干结构可靠性的界。IEEE 可靠性汇刊, 卷 R-38 (4), 1989。

- 10 BELYAYEV, Y. K., GNEDENKO, B. V. AND SOLOVYEV, A. D. – 可靠性理论的数学方法。– Academic Press, 纽约, 1969。

- 11 BRECHT, T. B. AND COLBOURN, C. J. – 两端子网络可靠性的下界。离散应用数学, 卷 21, 1988, 页 185-198。

- 12 CANCELA, H. AND KHADIRI, M. El. – 系统可靠性评估总危险率方法的改进。工程与信息科学概率, 1995。– 即将出版。

- 13 CANCELA, H. AND KHADIRI, M. El. – 通信网络可靠性估计的递归方差缩减方法。IEEE 可靠性汇刊, 1995。– 即将出版。

- 14 COLBOURN, C. J. – 网络可靠性的组合数学。– 纽约, 牛津大学出版社, 1987。

- 15 EBRAHIMI, N. – 含依赖元件的二元结构函数。应用概率杂志, 卷 22, 1990, 页 627–640。

- 16 EL KHADIRI, M., MARIE, R. AND RUBINO, G. – 基于粗糙蒙特卡洛技术的两端子网络可靠性并行估计。收录于：第六届计算机与信息科学国际研讨会，Baray, M. 和 Ozgüç, B. 编，页 559–570。– 1991。

- 17 EL KHADIRI, M. AND RUBINO, G. – 通信网络可靠性评估。收录于：1992 年计算机控制系统安全 (SAFECOMP'92) IFAC 研讨会，Frey, H. 编辑。– 1992。

- 18 EL NEWEIHI, E. AND PROSCHAN, F. – 可降级系统：多态系统理论综述。通信统计理论与方法, 卷 13 (4), 1984, 页 405–432。

- 19 FISHMAN, G. S. – 四种估计 s-t 连通性概率的蒙特卡洛方法比较。IEEE 可靠性汇刊, 卷 R-35 (2), 1986 年 6 月。

- 20 FRATTA, L. AND MONTANARI, U. G. – 通信网络端子可靠性计算的布尔代数方法。IEEE 电路理论汇刊, 卷 CT-20, 1973, 页 203–211。

- 21 GERTSBAKH, I. B. – 可靠性统计理论。– Marcel Dekker, Inc., 纽约和巴塞尔, 1989。

- 22 GRANOV, A., KLEINROCK, L. AND GERLA, M. – 计算机通信网络符号可靠性分析的新算法。收录于：太平洋电信会议论文集。– 1970 年 1 月。

- 23 GRÖTSCHEL, M., MONMA, C. L. AND STOER, M. – 用于设计低连通性约束通信网络的切平面算法计算结果。– 技术报告 188, 奥格斯堡大学, 德国, 数学研究所, 1989。

- 24 GRÖTSCHEL, M., MONMA, C. L. AND STOER, M. – 网络生存性的多面体方法。– 技术报告 189, 奥格斯堡大学, 德国, 数学研究所, 1990。

- 25 HAGSTROM, J. N. – 可靠性计算中网络分解树的应用。IEEE 可靠性汇刊, 卷 R-32, 1983, 页 71–78。

- 26 HEIDTMANN, K. D. – 通过子产品反演得到更小的不相交乘积和。IEEE 可靠性汇刊, 卷 R-38 (3), 1989。

- 27 Hopcroft, J. E. AND TARJAN, R. E. – 将图划分为三连通分量。SIAM 计算杂志, 卷 2, 1973 年 9 月。

- 28 HWANG, C. L., TILLMAN, F. A. AND LEE, M. H. – 复杂/大型系统的系统可靠性评估技术。IEEE 可靠性汇刊, 卷 R-30 (5), 1981。

- 29 KUMAMOTO, H., TANAKA, K. AND INOUE, K. – 基于蒙特卡洛方法的系统可靠性高效评估。IEEE 可靠性汇刊, 卷 R-26 (5), 1977 年 12 月。

- 30 LOCKS, M. O. – 递归不相交乘积：三种算法综述。IEEE 可靠性汇刊, 卷 R-31, 1982。

- 31 Locks, M. O. and SATYANARAYANA, A., 编辑。– 网络可靠性——技术现状。IEEE 可靠性汇刊。– 1986。

- 32 MARIE, R. AND RUBINO, G. – 两端子可靠性问题的直接方法。收录于：第三届计算机与信息科学国际研讨会，E.Gelembe, E.Orhun 和 E.Basar 编。爱琴大学，页 740–747。– 土耳其伊兹密尔切什梅, 1988。

- 33 MEYER, J. F. – 可降级计算系统可执行性评估。IEEE 计算机汇刊, 卷 C-29, 1980, 页 720–731。

- 34 MILLER, R. – 开关理论。第 1 卷：组合电路。– John Wiley & Sons, 1965。

- 35 MATA-MONTERO, E. – 含边和节点故障的部分 k-树网络的韧性。网络, 卷 21, 1991, 页 321–344。

- 36 NIESSSEN, U. AND SCHNEEWEISS, W. – 可靠性计算多种算法的实用比较。可靠性工程与系统安全, 卷 31, 1991, 页 309–319。

- 37 PAGE, L. B. AND PERRY, JO ELLEN. – 网络可靠性分解定理的实用实现。IEEE 可靠性汇刊, 卷 R-37 (3), 1988。

- 38 PAGE, L. B. AND PERRY, JO ELLEN. – 基于分解定理的有向网络可靠性。IEEE 可靠性汇刊, 卷 R-38 (5), 1989。

- 39 PRÉKOPA, A., BOROS, E. AND LIH, KEH-WEI. – 使用二项式矩来界定网络可靠性。DIMACS 离散数学与理论计算机科学丛书, 卷 5, 1991。

- 40 PROVAN, J. S. – "网络可靠性的界。" IEEE 可靠性汇刊, 卷 R-35 (3), 1986。

- 41 PROVAN, J. S. – 平面图和无环图中可靠性计算的复杂性。SIAM 计算杂志, 卷 15 (3), 1986 年 8 月。

- 42 PROVAN, J. S. AND BALL, M. O. – 与切集数成多项式时间的网络可靠性计算。运筹学, 卷 32, 1984, 页 516-526。

- 43 RESENDE, L. – 无向网络可靠性评估分解算法的实现。IEEE 可靠性汇刊, 卷 R-37 (5), 1988。

- 44 ROBERTS, F., HWANG, F. AND MONMA, C. – 计算机和通信网络的可靠性。– DIMACS 离散数学与理论计算机科学丛书, 卷 5, 1989。

- 45 ROSS, S. – 基于仿真的系统可靠性评估：随机危险与重要性抽样。工程与信息科学概率, 卷 6, 1992, 页 119-126。

- 46 SANSO, B. AND SOUMIS, F. – 基于路由模型的通信和交通网络可靠性。IEEE 可靠性汇刊, 卷 R-30 (5), 1981。

- 47 SATYANARAYANA, A. AND WOOD, K. – 串并网络中 k 端子可靠性的线性时间算法。SIAM 计算杂志, 卷 14 (4), 1985 年 11 月。

- 48 SATYANARAYANA, A. – 某些网络可靠性问题分析的统一公式。IEEE 可靠性汇刊, 卷 R-31, 1982, 页 23–32。

- 49 SATYANARAYANA, A. AND CHANG, M. K. – 网络可靠性与分解定理。网络, 卷 13, 1983。

- 50 SATYANARAYANA, A. AND PRABHAKAR, A. – 复杂网络可靠性分析的新拓扑公式和快速算法。IEEE 可靠性汇刊, 卷 R-27, 1978, 页 82–100。

- 51 VALIANT, L. G. – 枚举和可靠性问题的复杂性。SIAM 计算杂志, 卷 8, 1979, 页 410–421。

- 52 VEERARAGHAVAN, M. AND TRIVEDI, K. – 符号可靠性分析的改进算法。IEEE 可靠性汇刊, 卷 R-40 (3), 1991。

- 53 WOOD, K. – 用于计算 k 端子网络可靠性的基于多边形到链约简的分解算法。网络, 卷 15, 1985, 页 173–190。

- 54 WOOD, K. – 计算 k 端子网络可靠性的分解算法。IEEE 可靠性汇刊, 卷 R-35 (3), 1986。




## 贡献者注释

### 伊安·F·阿基尔迪兹

伊安·F·阿基尔迪兹于1978年、1981年和1984年分别获得德国埃朗根-纽伦堡大学计算机工程学士、硕士和博士学位。目前，他是乔治亚理工学院电气与计算机工程学院的正教授。他曾在智利费德里科·圣玛丽亚技术大学、法国巴黎六大（皮埃尔和玛丽·居里大学）以及法国巴黎国家高等电信学院担任客座教授。他在期刊和会议论文集上发表了100多篇技术论文。他是1982年由德国托伊布纳出版社出版的教科书《计算机系统分析》的合著者。他担任《计算机网络与ISDN系统杂志》、《IEEE计算机汇刊》、《ACM-Baltzer无线网络杂志》和《ACM-Springer多媒体系统杂志》的编辑。

他客座编辑了多个专刊，例如《ACM建模与仿真汇刊》上的并行与分布式仿真性能专刊，以及《IEEE通信选区杂志》上的都市区网络专刊。

阿基尔迪兹博士是IEEE会士，ACM（SIGCOMM）会员，自1989年起担任ACM全国讲师。他因对智利费德里科·圣玛丽亚大学的服务而获得「唐·费德里科·圣玛丽亚奖章」。阿基尔迪兹博士入选《世界名人录（白金版）》。他获得了1994年ACM杰出特邀讲师奖。

他目前的研究兴趣在于ATM和无线网络。

### 卡洛尔·巴格奇

卡洛尔·巴格奇在加尔各答大学获得数学硕士学位，并于1988年在印度加尔各答贾达夫普尔大学获得计算机科学博士学位。他在印度和芬兰的工业界工作过。1986年，他在芬兰奥卢大学讲授过一门课程。1987年至1992年，他担任丹麦奥尔堡大学计算机科学与工程系的助理教授和副教授。1993年，他访问了加州斯坦福大学。他还完成了纽约哥伦比亚大学的计算机网络证书课程。他的研究兴趣在于性能建模与仿真、并行系统。在这些领域，他撰写或合著了40多篇国际论文。近年来，他一直担任《计算机仿真国际杂志》的副编辑或编辑委员会成员，并客座编辑了该期刊的多期。1993年，他是SCS董事会成员。他入选《谁是谁》和《科学与工程名人录》。他是ACM和IEEE会员。自MASCOTS研讨会创办以来，他一直与之合作。目前，他正在佛罗里达大西洋大学攻读工商管理（DIS）第二个博士学位。

### 奥诺·J·博克斯马

奥诺·J·博克斯马获得乌特勒支大学数学博士学位。1978-1979年，他是纽约约克敦高地的IBM博士后研究员。自1985年8月起，他一直在CWI工作；自1989年起，他担任运筹学、统计学与系统理论系主任。他还在蒂尔堡大学担任运筹学教授。奥诺·博克斯马是IFIP工作组7.3成员，并担任《马尔可夫过程及相关领域》、《运筹学数学》、《性能评估》和《排队系统》等期刊的副编辑。

### 阿蒂卡·科恩

阿蒂卡·科恩出生于摩洛哥。她是一名数据处理工程师。1990年，她获得比利时布鲁塞尔大学计算机科学博士学位，自1986年起她一直是该校副教授。她目前的研究兴趣在于网络建模与仿真。

### 马尔科·B·康贝

马尔科·B·康贝于1990年获得荷兰莱顿大学数学硕士学位。随后，他在阿姆斯特丹的CWI（数学与计算机科学研究所）攻读博士学位，并于1995年在荷兰蒂尔堡大学答辩通过。自1995年起，他受雇于海牙的N.V. Bank Nederlandse Gemeenten。

### 马尔科·孔蒂

马尔科·孔蒂于1987年获得意大利比萨大学计算机科学学位。同年，他加入了意大利国家研究委员会（CNR）下属CNUCE研究所的网络与分布式系统部门，担任研究科学家。从1989年到1993年，他参与了为期五年的国家项目「最终电信项目」，旨在设计和调试意大利宽带网络基础设施。他曾从事都市区网络MAC协议的建模与性能评估工作。他在计算机通信系统的设计、建模与性能评估领域撰写了50多篇研究论文。他目前的研究兴趣包括ATM和无线网络的设计、建模与性能评估。

### 沃沃杰克·多博舍维奇

沃沃杰克·多博舍维奇获得华沙大学计算机科学硕士和博士学位。自1994年起，他一直是蒙茅斯大学的副教授。他目前正在研究高速计算机网络的MAC层协议。他还发表过关于排序的文章。

### 苏珊娜·多纳泰利

苏珊娜·多纳泰利于1984年获得意大利都灵大学计算机科学博士学位，1988年获得美国麻萨诸塞大学阿默斯特分校电气与计算机工程硕士学位，并于1990年再次获得都灵大学计算机科学博士学位。自1990年11月起，她一直是意大利都灵大学计算机科学系的研究员。多纳泰利博士是若干关于Petri网（理论与应用）以及通信网络和并行计算机架构性能建模与评估的论文的合著者。她最近合著了《约翰·威利并行计算丛书》中的《广义随机Petri网建模》一书。她最近的工作涉及使用广义随机Petri网对分布式软件进行定性和定量分析，这促成了EPOCA工具的开发。

### 朱丽安娜·弗朗切斯基尼斯

朱丽安娜·弗朗切斯基尼斯是意大利都灵大学计算机科学系的研究员。她持有都灵大学计算机科学学位（1986年）和同一大学计算机科学博士学位（1992年）。自1987年以来，她在评审期刊和会议上合著了20多篇发表的论文。她曾担任一项国际仿真会议和两项国际Petri网会议的科学方案委员会委员。她的研究兴趣在于Petri网理论与应用、性能评估、并行离散事件仿真、并行架构等领域。

### 帕维尔·格布热申斯基

帕维尔·格布热申斯基于1976年和1982年分别获得波兰华沙大学计算机科学硕士和博士学位。在1984年移居加拿大之前，他曾在华沙大学数学、信息学与力学系担任研究助理、系统程序员和顾问。自1985年起，他一直在阿尔伯塔大学计算机科学系任教，现为教授。格布热申斯基博士的研究兴趣在于通信网络、操作系统、仿真和性能评估。

### 严文温

严文温是斯坦福大学电气工程系的博士候选人和研究助理。他目前的研究兴趣包括并行数据路由、并行信号/图像处理和低功耗VLSI设计。他于1991年获得国立台湾大学学士学位，1993年获得斯坦福大学电气工程硕士学位。

### 马尔科·阿杰莫内·马尔桑

马尔科·阿杰莫内·马尔桑是意大利都灵理工大学电子学系的正教授。他持有都灵理工大学电子工程博士学位和加州大学洛杉矶分校理学硕士学位。从1975年11月至1987年10月，他先后在都灵理工大学电子学系担任研究员和副教授。从1987年11月至1990年10月，他是意大利米兰大学计算机科学系的正教授。他在通信和计算机科学领域合著了150多篇期刊和会议论文，以及两本书籍：MIT出版社出版的《多处理器系统性能模型》和约翰·威利出版社出版的《广义随机Petri网建模》。他目前的研究兴趣在于数据通信和计算机系统性能评估、通信网络和排队论等领域。

### 拉斐拉·米兰多拉

拉斐拉·米兰多拉于1989年获得意大利比萨大学计算机科学学位，1994年获得意大利罗马-托尔维加塔大学计算机科学博士学位。她目前在罗马-托尔维加塔大学计算机科学实验室担任研究助理。她的主要研究兴趣在于软件和计算机/通信系统性能与可靠性分析的方法论和工具。




## 贡献者说明

### RADUANE MRABET
RADUANE MRABET出生于摩洛哥。他的学位均为计算机科学专业。1995年，他获得比利时布鲁塞尔大学同领域的博士学位。目前，他是摩洛哥的副教授。

### FABIO NERI
FABIO NERI目前是意大利都灵Politecnico di Torino电子学系的副教授。他于1981年和1987年分别获得Politecnico di Torino的Dr. Ing.学位和电气工程博士学位。1982年至1983年，他是美国华盛顿特区乔治·华盛顿大学的访问学者。1991年至1992年，他担任意大利帕尔马大学帕尔马信息工程系副教授。他的研究兴趣包括离散事件仿真、排队理论以及通信网络性能评估。

### IOANIS NIKOLAIDIS
IOANIS NIKOLAIDIS是德国慕尼黑欧洲计算机工业研究中心的研究科学家。他于1967年出生于希腊塞雷斯。1989年，他获得希腊帕特拉斯大学计算机工程与信息学学士学位，以及1991年和1994年分别获得乔治亚理工学院计算机学院的硕士和博士学位。1991年夏天，他曾在北卡罗来纳州研究三角园区的IBM担任合作工程师。他的研究兴趣包括计算机与通信系统的性能与建模、并行仿真技术、高速网络协议和多媒体计算。他是IEEE和ACM会员。

### GERARDO RUBINO
GERARDO RUBINO在法国雷恩ENST-B工程学院担任教授职务。他还隶属于法国雷恩的IRISA计算机与控制研究实验室。他于1984年获得雷恩大学计算机科学博士学位。他的主要研究兴趣在建模领域，具体包括可靠性理论、性能评估和可执行性分析，既包括分析视角，也包括仿真目的。特别是，他在网络可靠性方面有研究活动，部分由工业合作伙伴支持。他是《Naval Research Logistics Journal》的副编辑。

### DOUGLAS SCHMIDT
DOUGLAS SCHMIDT是美国密苏里州圣路易斯华盛顿大学计算机科学助理教授。他的研究重点是面向对象技术的设计模式、实现和实验分析，用于在并行处理平台上开发运行于高速网络上的高性能分布式通信系统。Schmidt博士在IEEE、IFIP、ACM和USENIX的技术会议和期刊上广泛发表论文，内容涉及通信软件系统、高性能网络协议的并行处理、分布式对象计算以及面向对象设计模式和编程。他是1996年USENIX面向对象技术与系统会议（COOTS）和1996年编程模式语言会议的项目主席，并最近与AT&T贝尔实验室的Jim Coplien合编了一本名为《程序设计模式语言》的书。

### SRIDHAR SESHADRI
SRIDHAR SESHADRI于1978年获得印度印度理工学院马德拉斯分校的技术学士学位，1980年获得印度印度管理学院艾哈迈达巴德分校的管理研究生文凭，以及1993年获得加州大学伯克利分校管理科学博士学位。他的研究兴趣在于随机建模与优化领域，应用于制造、分销、电信、数据库设计和金融。他任职于纽约大学斯特恩商学院，担任助理教授。

### VIJAY SRINIVASAN
VIJAY SRINIVASAN于1992年获得北卡罗来纳州立大学计算机科学学士学位，1995年获得杜克大学计算机科学博士学位。自1995年5月起，他一直是北卡罗来纳州研究三角园区IBM网络架构组的研究员。他的研究兴趣包括开发用于网络服务控制和管理的算法、使用分析、数值和仿真技术评估这些算法，以及智能网络。他目前的工作涉及多协议路由以及不同子网技术上集成服务支持等问题。

### TATSUYA SUDA
TATSUYA SUDA分别于1977年、1979年和1982年获得日本京都大学应用数学与物理学的学士、硕士和工学博士学位。1982年至1984年，他是纽约哥伦比亚大学计算机科学系的博士后研究员。自1984年以来，他一直在加州大学欧文分校信息与计算机科学系任教，目前是一名**教授**。他于1983年获得IBM博士后奖学金。他曾任1989年至1991年的会议协调员，1991年至1993年的秘书兼财务主管，1993年至1995年的副主席，并目前担任IEEE计算机通信技术委员会主席。他担任《IEEE Transaction on Communications》编辑以及《International Journal of Computer and Software Engineering》领域编辑。他是Wiley and Sons出版的《Encyclopedia of Electrical and Electronics Engineering》编辑委员会成员。他曾担任第8届IEEE计算机通信研讨会主席，并目前是IEEE Infocom 97的TPC联合主席。

他一直从事计算机通信、高速网络、多媒体系统、分布式系统、面向对象通信系统以及性能建模与评估领域的研究。Dr. Suda是IEEE和ACM会员。

### JEAN WALRAND
JEAN WALRAND是加州大学伯克利分校电气工程与计算机科学系的**教授**，他于1981年加入该系，此前自1979年起在康奈尔大学担任助理教授。他的研究兴趣在于通信网络性能评估和随机模型。

他是《An Introduction to Queueing Networks》（Prentice-Hall, 1988）和《Communication Networks: A First Course》（IRWIN/AKSEN, 1991）的作者，也是《High Performance Communication Networks》（Morgan Kaufmann, 1996年10月）的合著者。

Walrand教授获得加州大学伯克利分校博士学位。他是IEEE会士，并获得美国运筹学会颁发的兰开斯特奖。

如需更多详情，请访问 http://www.eecs.berkeley.edu/~wlr

### CAREY WILLIAMSON
CAREY WILLIAMSON是加拿大萨斯卡通萨斯喀彻温大学计算机科学系的**副教授**，也是萨斯卡通电信研究实验室（TRLabs）的**兼职教授**。他于1992年获得斯坦福大学博士学位。Williamson博士的研究兴趣包括高速网络、网络流量测量、工作负载表征、网络流量建模、网络仿真、计算机系统性能评估以及ATM（异步转移模式）。他目前正在指导六名在这些领域工作的研究生。Williamson博士是ACM、IEEE、CMG（计算机测量组）和SCS（计算机仿真学会）会员。

### GEORGE W. ZOBRIST
GEORGE W. ZOBRIST分别于1958年和1965年获得密苏里大学-哥伦比亚分校电气工程学士和博士学位，并于1961年获得威奇托大学电气工程硕士学位。

在其职业生涯中，他曾受雇于工业界、政府实验室和多所大学。他目前是密苏里大学-罗拉分校计算机科学系的**主席/教授**。

他目前的研究兴趣包括：仿真、计算机辅助分析与设计、软件工程和局域网设计。他目前是《IEEE Potentials Magazine》、《VLSI Design》和《International Journal in Computer Simulation》的编辑。





## 作者索引

- Ian Akylidiz, 123
- Vijay Srinivasan, 177
- Ono J. Boxma, 177
- Tatsuya Suda, 219
- Atika Cohen, 39
- Jean Walrand, xi
- M. B. Combé, 177
- Carey Williamson, 105
- Marco Conti, 197
- Wlodek Dobosiewicz, 255
- Susanna Donatelli, 59
- Giuliana Franceschinis, 59
- Pawel Gburzynski, 255
- Yen-Wen Lu, 1
- Marco Ajmone Marsan, 59
- Raffaela Mirandola, 197
- Radouane Mrabet, 39
- Ioanis Nikolaidis, 123
- Fabio Neri, 59
- Gerardo Rubino, 275
- Douglas C. Schmidt, 219
- Sridhar Seshadri, 177

![](img/ee6f45e0bb55740277c3dd78c38f2d88_328_0.png)

## 泰勒与弗朗西斯

泰勒与弗朗西斯集团

http://taylorandfrancis.com

## 主题索引

- 自适应路由：
  - 维反转, 26
  - 星信道, 27
  - 转向模型, 32
  - 虚拟网络, 23

- 聚合, 206-207

- 替代进程架构, 221

- ARMA, 138

- 异步传输模式 (ATM), 151

- ATM 交换机模型, 265

- 自回归模型, 135

- BMAP, 178

- BMAP/G/1 排队, 193

- 界限, 293

- 宽带通信网络, 151

- 信道依赖：
  - 直接, 19
  - 扩展, 29

- 通信子系统, 219

- 计算机通信系统：
  - 分层, 198-199
  - 局域网 (LAN), 200-201, 203
  - 介质访问控制协议 (MAC), 207-208, 210

- 连接并行, 223

- 相关队列, 177

- DAR, 141

- DBM, 44

- 可分解系统：
  - 完全可分解 (CD), 205-206
  - 近似完全可分解 (NCD), 205-206

- 延迟近似：
  - 多类系统, 169

- 延迟界限：
  - 多类系统, 167, 168
  - 串联系统, 156, 159, 161

- 到达间隔时间与服务时间之间的依赖, 178

- 确定性路由：
  - 维序, 20
  - 路由流量控制, 11
  - 虚拟信道, 16

- 分布式系统：
  - 分层建模, 207-210
  - 性能评估, 210-214

- 端到端延迟界限，参见延迟界限

- 等效带宽, 133

- 以太网, 110

- F-ARIMA, 143

- 功能并行, 222

- 广义随机 Petri 网 (GSPN), 61

- GSPN 约简规则, 64

- 分层建模：
  - 聚合步骤, 198, 203, 205-207, 209
  - 分解步骤, 198, 203, 205-208
  - 规格说明步骤, 200-202
  - 子模型分析, 103-205, 208-209
  - 混合仿真, 199-200, 205, 210-216

- IDC, 126

- 层并行, 222

- 长程相关, 142

- 马尔可夫调制排队系统, 177

- 介质访问控制 (MAC) 层协议, 255

- 消息并行, 223

- 基于消息的进程架构, 221

- 最小割, 279

- 最小路径, 279

- MMPP, 129

- 蒙特卡洛, 287

- MPEG, 107

- 多重继承, 260

- 网络, 275

- 操作系统机制, 219

- ON/OFF, 127

- 路径选择，参见路由选择

- 轮询模型, 203, 208-210

- 轮询系统, 59, 69

- 优先图, 50

- 协议规格说明, 258

- 协议栈, 219

- 协议验证, 265

- 排队网络, 41

- 可靠性, 275

- 可重用性, 40

- 路由选择, 170

- 调度机制：
  - 公平处理器共享, 153, 161, 163
  - 帧策略, 153
  - 广义处理器共享, 155, 156, 166
  - 队首处理器共享, 152
  - 速率控制规程, 153
  - 服务曲线, 153
  - 虚拟时钟, 153
  - 加权公平排队, 153

- 服务质量度量, 151

- 仿真置信区间, 211-213

- 仿真, 198-200, 204-205, 210-216

- 排队系统稳定性, 155

- 统计复用, 123

- 随机良构网 (SWN), 83

- SWN 约简规则, 87

- 基于任务的进程架构, 221

- TES, 139

- 流量模型, 152

- 流量建模, 105

- UAS, 131

- 工作负载建模, 105

- 万维网, 114

- XTP, 52

