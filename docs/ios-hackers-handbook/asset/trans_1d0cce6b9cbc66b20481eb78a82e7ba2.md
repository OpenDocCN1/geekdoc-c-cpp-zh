

表 12.1: iOS 设备中使用的数字基带处理器

| 处理器 | 芯片所用设备 | RTOS |
|---|---|---|
| Infineon S-Gold 2 (ARM 926) | iPhone 2G | Nucleus PLUS (Mentor Graphics) |
| Infineon X-Gold 608 (ARM 926) | iPhone 3G/3GS, iPad 3G (GSM) | Nucleus PLUS (Mentor Graphics) |
| Infineon X-Gold 618 (ARM 1176) | iPhone 4, iPad 2 3G (GSM) | ThreadX (Express Logic) |
| Qualcomm MDM6600 (ARM 1136) | iPhone 4 (CDMA), iPad 2 3G (CDMA) | REX on OKL4 (Qualcomm) |
| Qualcomm MDM6610 (variation of MDM6600) | iPhone 4S | REX on OKL4 (Qualcomm) |

## GSM 基础

GSM 是一套用于数字蜂窝通信的标准。它在20世纪80年代由欧洲邮政和电信管理会议（CEPT）开发；1992年，开发工作转移至欧洲电信标准化协会（ETSI）。GSM 被视为第二代无线电话技术，用于为全球200多个国家的20多亿蜂窝用户提供服务。

国际电信联盟（ITU）为GSM技术分配了总共14个不同的频段；然而，其中只有四个相关。在北美，使用GSM-850和GSM-1900。在世界其他地区（南美和中美除外），使用GSM-900和GSM-1800。在南美，主要使用GSM-850和GSM-1900；然而，存在若干例外。所有支持GSM的iOS设备都是四频段设备，支持GSM-850、GSM-900、GSM-1800和GSM-1900。无论您在何地开启设备，都会扫描所有四个频段上的所有信道，以查找有效信号。

让我们现在快速剖析GSM协议栈。在物理层，GSM使用高斯最小移键控（GMSK）作为调制方案；信道宽度为200KHz，比特率约为270.833 kbit/s。频分多址（FDMA）和时分多址（TDMA）均被采用。为了实现同时发送和接收，采用了一种称为频分双工（Frequency Division Duplex）的技术：移动台（MS）与基站收发台（BTS）之间的传输在两个不同频率上进行，每个频段之间由固定双工距离分隔。从MS发送到BTS的数据通过上行链路发送；相应地，相反方向称为下行链路。在前述TDMA方案定义的物理信道之上，空口接口的第1层铺设了若干逻辑信道，这些逻辑信道通过复用映射到所使用的物理信道上。存在多种不同类型的逻辑信道——此处我们不再详细描述——但它们可以整齐地分为两类：用于传输用户数据的业务信道，以及用于在BTS和MS之间传输信令信息（如位置更新）的信令信道。

沿着GSM协议栈在Um接口上向上，你会到达第2层，该层使用LAPDm（ISDN LAPD的衍生物，ITU Q921，类似于HDLC）。在第2层上传输的数据被封装，使用无编号信息帧（如果不需要确认、流量控制和第2层纠错）或信息帧（提供正向确认、流量控制和第2层错误控制）。第2层连接终点（CEP）由所谓的数据链路连接标识符（DLCI）表示，DLCI由两个元素组成：服务接入点标识符（SAPI）和连接终点标识符（CEPI）。

蜂窝协议栈的下一层是第3层，分为三个子层：无线资源管理（RR）、移动性管理（MM）和连接管理（CM）。RR层负责建立MS与MSC之间的链路，并为此分配和配置专用信道。MM层处理与设备移动性相关的所有方面，例如位置管理，还包括移动用户的身份验证。CM层又可分为三个不同的子层，它们不是相互堆叠，而是并排存在：呼叫控制（CC）是负责呼叫建立和释放等功能的子层。其他子层是补充业务（SS）和短消息服务（SMS）。最后两个子层与呼叫无关。有关基带处理器上运行的蜂窝协议栈所提供的GSM Um接口的概述，请参见图11.2。

![](img/a4b144ae360abaea350d56658929f29a_351_0.png)

图 11.2: GSM Um接口层

## 搭建 OpenBTS

近年来，出现了两个开源项目，开始构建搭建和运行GSM网络的解决方案。这大大降低了进行GSM安全研究的入门成本；事实上，可以说这是使基带攻击对普通黑客来说变得可行的关键事件。尽管这两个项目——OpenBSC和OpenBTS——目标相似，但采取了不同的方法。OpenBSC使用现有的商用GSM基站收发台（BTSes）并充当基站控制器（BSC），而OpenBTS使用软件定义无线电——USRP平台——完全在软件中运行GSM基站，包括调制和解调。OpenBTS将运行GSM基站的硬件成本降低到2000美元以下。接下来，我们将详细介绍如何为测试目的搭建自己的小型GSM网络。

> > **注意** GSM 在受许可频谱中运行。未经当地监管机构许可，在几乎所有国家运行GSM基站都是非法的。在继续之前，请咨询您的法律顾问和当地监管机构并获得所需的许可证。

### 所需硬件

OpenBTS采用软件定义无线电方法来实现Um接口的BTS端。要使用OpenBTS运行GSM网络，您目前需要Ettus Research, LLC（现由National Instruments拥有）的通用软件无线外设（USRP）；未来OpenBTS可能会支持更多数量的软件定义无线电。USRP包含多个模数转换器（ADC）和数模转换器（DAC），它们连接到FPGA。FPGA反过来通过USB或千兆以太网接口与主机计算机通信，具体取决于型号。实际的RF硬件包含在所谓的子板中，这些子板安装在USRP主板上。Ettus销售多种覆盖GSM频段的收发机子板，即覆盖750MHz至1050MHz的RFX900、覆盖1.5GHz至2.1GHz的RFX1800，以及覆盖50MHz至2.2GHz的WBX板。所有这些子板都可以同时发送和接收。但是，请注意，在使用单个子板操作USRP的情况下，发射信号会显著泄漏到接收电路中，从而有效限制了系统的范围。推荐的配置是使用两个RFX子板运行OpenBTS。另一个需要注意的是，RFX1800可以通过简单地重新烧写其EEPROM转换为RFX900子板。但是，RFX900子板包含一个滤波器，用于抑制900MHz ISM频段（频率范围：902-928 MHz）之外的信号。

因此，如果您为发射端购买了RFX900子板，则需要通过脱焊移除ISM滤波器，或者将自己限制在EGSM900频段的ARFCN 975-988。

不幸的是，USRP设备的内部时钟不够精确，无法与除最宽容的手机以外的任何设备可靠运行。此外，不建议以64MHz运行USRP用于GSM；相反，您应该使用GSM比特符号速率的倍数，以使下采样更高效。对于GSM，手持设备通常使用13MHz（GSM比特率的48倍）或26MHz的参考时钟来实现这一点，而对于USRP，最常见的选项是使用52MHz时钟。但是，您可以向USRP输入外部时钟信号来解决这两个问题。请注意，向USRP1输入外部时钟需要对USRP1主板进行重时钟改装，这涉及一些表面贴装焊接。这些步骤在ClockTamer安装页面（https://code.google.com/p/clock-tamer/wiki/ClockTamerUSRPInstallation）上有描述。ClockTamer是由一家名为FairWaves的俄罗斯公司制造的带有可选GPS同步的小型时钟发生器；同时，它也是一个开源硬件项目。该模块可以整齐地安装到USRP机箱中。

对于较新的USRP，例如USRP2、E1x0、N2x0和B1x0，不需要重时钟改装；时钟信号可以直接输入到外部时钟输入。但是，请注意，要操作这些设备，您需要支持UHD设备的OpenBTS版本。

注意 UHD设备在OpenBTS 2.8及更高版本中默认受支持，但不支持OpenBTS 2.6。支持UHD设备的OpenBTS 2.6分支存在于github上：https://github.com/ttsou/openbts-uhd。

## OpenBTS 安装与配置

我们将向您展示如何安装OpenBTS并设置最小配置，以扮演恶意基站的角色。本书的配套材料（www.wiley.com/go/ioshackershandbook）包含一个VirtualBox镜像，该镜像在首次启动时安装运行带有52MHz时钟的USRP1所需的所有依赖项，然后可以作为测试基带攻击的自包含游乐场使用。

以下是OpenBTS 2.6发行版中包含的示例配置与本章后面使用的配置之间的统一差异：

```
--- OpenBTS.conf.example        2012-03-12 11:31:27.112043.993739075 +0100
+++ OpenBTS.config      2012-03-12 11:31:27.029729225 +0100
@@ -30,3 +30,3 @@
 # The initial global logging level: ERROR, WARN, NOTICE, INFO, DEBUG, DEEPDEBUG
-Log.Level NOTICE
+Log.Level INFO
```

