

```
Spx <- WM; // parameters initialization
Spy, SWB, SHB <- 0;
Id <- 1;
While(SWB < WM) //loop until completion
  SWB <- SWB + WB ; //first loop is based
  If((SWB-WB)>0) // on the width of map
    Epx <- SWB + WB ; //increase the width(X)
  Else
    Epx <- 0;
  End If
  While(SHB < HM) //second loop is based
    If((SHB-HB)<HM) //on the height of map
      Epy <- SHB + HB; //increase the height
      SHB <- Epy;
    Else
      Epy <- HM;
      SHB <- Epy ;
    End If
    //do partition
    partition((SWB,SHB),(Epx,Epy));
    block[Id] <- (SWB,SHB),(Epx,Epy);
    Id++;
  End While;
End While
End Function
```

## 自适应分区

固定分区的特点是形状和块大小固定。但是，由于每个块可能具有不同的道路覆盖率，因此可能存在较大的估计方差。例如，市中心的道路覆盖率可能大于市中心外围的道路覆盖率。换句话说，市中心内部的路灯密度大于市中心外围。因此，为了降低估计方差，我们提出了一种自适应分区算法，如表4所示，用于计算块大小以最小化方差。

在自适应算法中，概念与固定分区算法类似，只是自动调整块的高度。宽度最初是固定的，高度将根据块中的灯光数量是否超过系统限制而改变。自适应算法从地图的右上角开始，按列进行分区。当估计的灯光数量大于限制时，高度将逐渐降低以调整块大小，并再次统计块中的数量。重复这些步骤，直到完全扫描整个地图。

![](img/207b1156b3e1975e9436d1783250becc_1455_0.png)

**图 2.** 使用（a）固定算法和（b）自适应算法的分区结果

## 表 4. 自适应分区算法

```
Variables:
MLB, mLB : the Max limit and min limit in a block
NIB : the number of lights in the block
△ : a value that used to increase or decrease the block height

Function Adaptive_Partition()
Lights_Estimation(); //lights estimation
Sp ← (WM,0); //parameters initialization
SWB, SHB ← 0;
Id ← 1;
While(SWB < WM) //loop until completion
    SWB ← SWB + WB ;
    If((SWB-WB)>0)
        EWB ← SWB + WB ;
    Else
        EWB ← 0;
    End If
    While(SHB < HM)
        If(NIB > MLB)
            HB ← HB - △ ; //adjust the height
            Lights_Estimation();
        Else if(NIB < mLB)
            HB ← HB + △ ; //adjust the height
            Lights_Estimation();
        Else
            If((SHB+HB)>HM)
                EHB ← SHB ;
            Else
                EHB ← HM ;
            End If
            partition((SHB,SWB),(EHB,EWB));
            block[Id] ← (SHB,SWB),(EHB,EWB);
            SHB ← EHB;
            Id ++;
        End If
    End While;
End While
End Function
```

## 4 测量与评估

所提算法的实验在Intel Core 2 CPU、2G RAM、OpenCV软件和Windows 7环境下运行。我们使用台湾新北市的三个区，即三峡、板桥和汐止，分别作为测试环境来评估所提算法。此外，我们假设块中灯光的最大数量设置为1000。

表5显示了各区的道路覆盖率和估计灯光数量。在实验中，我们假设两盏路灯之间的距离为35米。此外，不准确度定义如下：

估计灯光数量 - 实际灯光数量 / 实际灯光数量

结果表明，除了三峡区外，准确度是可以接受的。原因是该区域有更多的山路且路灯较少。

在表6中，我们比较了板桥区两种算法（固定分区和自适应分区）的估计块数量。结果表明，与自适应分区相比，固定分区在灯光最小数量和灯光最大数量方面存在较大误差。

## 表 5. 道路覆盖率和灯光数量估计

| 区域 | 三峡 | 板桥 | 汐止 |
|---|---|---|---|
| 估计道路覆盖率 | 203.14 km | 369.55 km | 406.36 km |
| 估计灯光数量 | 11608 | 21117 | 11600 |
| 实际灯光数量（约） | 9000 | 20000 | 13000 |
| 不准确度(%) | +28.9 | +5.58 | -10.76 |

表7显示了所提算法的执行时间。结果表明，该结果合理，算法高效。

## 表 6. 板桥区估计块数

| 算法 | 固定分区 | 自适应分区 |
|---|---|---|
| 灯光最小数量 | 29 | 605 |
| 灯光最大数量 | 2721 | 994 |
| 块数量 | 25 | 25 |
| 异常情况 | 是 | 是 |

## 表 7. 估计时间 (ms)

| 区域 | 三峡 | 板桥 | 汐止 |
|---|---|---|---|
| 估计时间 | 2063.13 | 19794.7 | 4289.12 |

## 5 结论

本文提出了一种基于城市环境中道路覆盖率计算地理地图块数量的自适应算法。我们还进行了一些实验来评估所提算法的性能。在该算法中，我们首先利用Google地图计算城市的道路覆盖率，然后根据给定的道路覆盖率将地图划分为众多分区。随后应用所提算法来计算分区块的数量，并帮助SLCS系统中的控制节点轻松高效地进行操作。

## 致谢：

该工作得到台湾中华民国科学技术部在编号为103-2218-E-305-002和103-2221-E-305-007的资助下支持。我们还要向所有匿名审稿人表示深深的感谢，感谢他们宝贵的意见。

## 参考文献

- 1. Google 地图, `https://maps.google.com.tw/`
- 2. OpenCV(开源计算机视觉库), `http://opencv.org/`
- 3. Krainyukov, Alexander, and Valery Kutev. "基于雷达监测的道路覆盖质量评估." 第11届国际会议《交通与通信可靠性与统计学(RelStat'11)》论文集. 2011.
- 4. Krainyukov, Alexander, and Valery Kutev. "基于GPR探测方法的道路覆盖质量评估问题." 运输与电信 12.4 (2011): 4-13.
- 5. Ho Lee, Sang, Hoon Han, Jung, Taik Leem, Yoon, & Yigitcanlar, Tan (2008) 迈向泛在城市：概念、规划与大韩民国的经验. In Yigitcanlar, Tan, Velibeyoglu, Koray, & Baum, Scott (Eds.), 基于知识的城市发展：信息时代的规划与应用. IGI Global, Information Science Reference, Hershey, Pa., pp. 148-169.
- 6. Dong-Hee Shin, "泛在城市：城市技术、城市基础设施与城市信息学," 信息科学期刊 2009年10月 vol. 35 no. 5 pp. 515-526.
- 7. Stephane Roche, "地理信息科学I：为什么智慧城市需要空间启用？人文地理学进展 2014年2月7日 pp. 1-9. doi: 10.1177/0309132513517365.
- 8. M.R. Garey, D.S. Johnson 计算机与不可处理性：NP完全性理论指南 (Freeman, New York (1979).
- 9. Patrice K.R. Ostergard, "最大团问题的快速算法," 离散应用数学，第120卷，第1–3期，2002年8月15日，第197–207页。

## 基于NetDPI的关联签名规则搜索方法

廖明义*，郑宗胜，杨祖兴

国立成功大学电机工程学系计算机与通信工程研究所，台南，中华民国

*myliao@mail.ee.ncku.edu.tw

### 摘要

越来越多的网络服务出现在云端。移动设备用于访问网络服务。保持网络服务的高安全性是一个重要问题。深度包检测系统用于对网络流量进行分类、网络流量统计和网络安全管理。在之前的工作中，NetDPI是基于Linux内核Netfilter的DPI系统。在这项工作中，我们为NetDPI系统提出了一种规则搜索算法，实验结果表明该方法在规则搜索方面具有更好的性能。

### 关键词：规则搜索；NetDPI；签名；Netfilter

## 1 引言

### 1.1 Netfilter 框架

通常，主机不会接收属于其他主机的帧。在以太网络中，主机发送数据包之前，需要查找路由表以决定数据包在第3层的下一跳。然后，主机必须查找ARP表，以找到映射到数据包目标IP地址的MAC（媒体访问控制）地址。当数据包被封装成帧时，主机将帧发送到以太网。当同一子网中的主机接收到单播帧时，它们首先检查目标MAC地址。如果目标MAC地址与其网络接口卡的MAC地址不匹配，则数据包将被丢弃。

当网络管理员试图查找网络问题时，他们会启用网络接口卡的混杂模式。在混杂模式下，网络接口卡接收所有传入的帧，并将其发送到操作系统的上层。操作系统应用层中有许多嗅探器。嗅探器从数据链路层套接字接收帧的副本，且帧不会被操作系统解封装。由于内核空间和用户空间之间数据复制的成本很高，我们发现Netfilter [1] 框架是一个很好的解决方案。Netfilter 是一个数据包处理框架，在

