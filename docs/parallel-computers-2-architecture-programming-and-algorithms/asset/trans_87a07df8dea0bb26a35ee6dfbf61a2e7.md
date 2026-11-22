

![](img/e827a1dffa5276576313dc41ef4c7c70_208_0.png)

图 2.28 Fujitsu VP-200 总体视图。右侧三个机柜用于内存、标量单元和通道处理器；左侧两个机柜为矢量单元和第二个内存机柜。

图 2.29 中的芯片尺寸约为 0.75 英寸 × 0.75 英寸 × 0.75 英寸，并安装在多芯片载板（mccs）上，每个载板可容纳多达 121 个组件，排列成 11 × 11 阵列，如图 2.30(a) 所示。mcc 是一块 31 × 31 cm² 的 14 层印刷电路板。随后，13 个这样的 mcc 水平安装在一个称为堆栈的 5 cm 立方体中，如图 2.30(b) 所示。VP-100/200 的主内存由访问时间为 55 ns 的 64K 位静态 MOS 芯片组成。这些芯片不需要散热鳍片来散热，并以扁平封装形式安装在 24 × 38 cm² 的 6 层印刷电路存储板上（未插图，但与任何其他此类板类似）。每块板包含 4 × 32 阵列的 64K 位数据芯片，或 1 Mbyte 的内存。

FACOM 矢量处理器的总体架构如图 2.31 所示。矢量单元的架构类似于 CRAY，即多个功能单元（用于浮点加法、乘法和除法）从矢量寄存器存储器（64 Kbyte）工作。然而，像 CYBER 205 一样，有一个独立的标量单元，配有 64 Kbyte 的缓冲存储器（5.5 ns

![](img/e827a1dffa5276576313dc41ef4c7c70_209_0.png)

(a)

![](img/e827a1dffa5276576313dc41ef4c7c70_209_1.png)

(b)

图 2.29 Fujitsu 矢量处理器的风冷芯片。（a）带有 400 个门的 ECL LSI 逻辑芯片。（b）四个 1 Kbit 存储芯片安装在一个模块上。

访问）。主内存（55 ns 访问）容量为 256 Mbyte，分为 256 个存储体，并通过两个加载/存储流水线连接到矢量寄存器。上述数据适用于 VP-200；VP-100 的主内存和矢量寄存器存储容量减半。还有 256 个掩码寄存器，每个

![](img/e827a1dffa5276576313dc41ef4c7c70_210_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_210_1.png)

32 位（VP-100 上为 16 位），用于存储掩码向量，以控制条件矢量操作和矢量编辑操作。

该计算机的一个独特功能是，矢量寄存器存储可以在程序控制下动态重新配置，既可以配置为 256 个 32 个 64 位元素的矢量寄存器、128 个 64 个元素的寄存器……等等，也可以配置为八个 1024 个元素的寄存器。矢量寄存器的长度由一个特殊寄存器指定，并可通过程序指令更改。

标量单元的时钟周期为 15 ns，称为主周期。然而，矢量单元的工作时钟周期为 7.5 ns，称为次周期。在 VP-200 上，浮点加法和乘法流水线每个时钟周期可输出两个 64 位结果，因此使用一个流水线进行寄存器到寄存器的二元运算的峰值性能为 267 Mflop/s，同时使用加法和乘法流水线进行寄存器到寄存器的三元运算的峰值性能为 533 Mflop/s。这些速率在 VP-100 上减半。除法流水线较慢，峰值性能为 38 Mflop/s。在 VP-200 上，每个加载/存储流水线每 15 ns 可输出四个 64 位字，即等效带宽为 267 Mword/s（VP-100 上为 133 Mword/s）。这些速率仅为支持将参数和结果存储在主内存中的二元运算所需带宽的 2/3。因此，与 CRAY X-MP 和 CYBER 205 不同，Fujitsu VP 的内存带宽不足以支持此类内存到内存的操作。这给编译器带来了更大的负担，要求其有效利用矢量寄存器存储中间结果，以限制与主内存之间的数据传输。

Fujitsu VP 的指令集与 IBM 370 相同，并添加了矢量指令；事实上，由 IBM-370 生成的加载模块可以在 VP 上无需更改即可运行。矢量指令包括：由掩码控制的矢量算术运算的条件求值（掩码每个向量元素一位，如 CYBER 205，§2.3.4）；根据条件压缩和扩展向量；以及矢量间接寻址，即类似于 §2.2.4 中描述的 CRAY X-MP 的随机散射/收集指令。该指令每 15 ns 可收集四个元素。

预计大多数用户将使用 FORTRAN 编写程序，正在开发一个广泛的交互式软件系统，用于此类程序的交互式优化和向量化（Kamiya, Isobe, Takashima and Takiuchi 1983, Matsuura, Miura and Makino 1985）。例如，IF 语句的向量化存在一个特殊问题，

FIGURE 2.30 Logic technology of the Fujitsu vector processor. (a) A multichip carrier (mcc) with space for 121 LSI chips. (b) A stack of 13 horizontally mounted mccs.

and the FORTRAN 77/VP vectorising compiler selects the best of three possible methods. These are:
- conditional evaluation using a bit-mask;
- selection of the participating elements into a compressed vector before performing the arithmetic; and
- the use of the vector indirect addressing to select the participating elements.

The compiler compares the three methods, based on the relative frequency of load/store operations in the DO loop, and the fraction of the vector elements which are participating (the true ratio). If the true ratio is medium to high, a masked arithmetic operation is best; otherwise the compression method is best when the frequency of load/store operations is low, and indirect addressing is best when the frequency is high. Interaction takes the form of suggestions to the programmer on how to restructure his program to improve the level of vectorisation.

## 2.4.2 The Hitachi HITAC S-810

The Hitachi HITAC S-810 was the second of the Japanese vector processors to appear, the first customer delivery being to the University of Tokyo in

![](img/e827a1dffa5276576313dc41ef4c7c70_212_0.png)

FIGURE 2.31 Overall architectural block diagram of the Fujitsu vector processor. (FPR denotes floating-point registers and GPR denotes general-purpose registers.)

1984. Other machines have been installed for internal company use. The Hitachi S-810 model 10 and model 20 vector computers are similar in overall architecture to the Fujitsu machines, as can be seen by comparing figures 2.31 and 2.32. The principal difference is that the S-810 has more pipelines (Nagasawa, Inagami, Odaka and Kawabe 1984). There are three load and one load/store pipelines on the S-810 compared to only two load/store pipelines on the VP. This means that memory-to-memory dyadic operations can be supported on the S-810 at the full rate. The main memory size is 256 Mbyte (40 ns access time) and there is 64 Kbyte of vector register storage. Like the Fujitsu VP, this register storage can be reconfigured dynamically to hold vectors of different lengths.

The model 20 has 12 floating-point arithmetic pipelines (four add, two multiply/divide followed by add, and two multiply followed by add). The clock period for both models is 14 ns, which corresponds to a theoretical peak performance of 71.4 Mflop/s per pipeline for register-to-register operation, or 857 Mflop/s for the 12 pipelines. However, if one takes into account the time to load the vector registers from main memory this is reduced to a realistic maximum performance of 630 Mflop/s if all the pipelines are used. The design is optimised to evaluate expressions such as A = (B + C)*D which require three vector loads and one vector store and thus use the four load and three store pipelines. The model 10 has a 6 floating-point

![](img/e827a1dffa5276576313dc41ef4c7c70_213_0.png)

FIGURE 2.32 Overall architectural block diagram of the Hitachi S-810 model 10. (vMR denotes the vector mask register and L denotes logical operations.)

pipelines and half the vector register and main memory size. Its peak performance is quoted as 315 Mflop/s.

As with any of the computers discussed, performance on actual problems will be less than the above peak rates, because of problems of memory access. As a simple test, the ($r_\infty, n_{1/2}$) benchmark described in §1.3.3 has been executed for a number of vectorised DO loops (statement 10 of program segment (1.5)). The results are given in table 2.6 for the S-810 models 10 and 20 in both 32- and 64-bit precision. For the model 10 we observe a maximum performance of approximately 240 Mflop/s for the four-ops case, which is an expression that makes maximum use of the hardware. In this case, there are three input vectors and one output vector which occupy all the four pipelines to memory. In addition, the expression uses the two add and the two multiply pipelines. Since the pipelines have a clock period of 14 ns this corresponds to a maximum rate of 71 Mflop/s per pipeline, giving a maximum expected performance of 284 Mflop/s. The measured value of 240 Mflop/s is less than this, due to the time required to load the vector registers.

If there are more than three input vectors and one output vector, the memory bandwidth is insufficient to feed the arithmetic pipelines with data at the rate

TABLE 2.6 Results for the ($r_\infty, n_{1/2}$) benchmark on the Hitachi S-810/10 with figures for the model 20 in parentheses. Upper case variables are vectors, and lower case are scalars. (Data courtesy of M Yasumura, Hitachi Central Research Laboratory, Tokyo.)

| Operation: statement 10 program (1.5) | Stride | Precision bits | $r_\infty$ (Mflop/s) | $n_{1/2}$ |
|---|---|---|---|---|
| Dyad | 1 | 32 | 60( 97) | 60(130) |
| | | 64 | 62(119) | 73(143) |
| A = B + C | 8 | 32 | 31( 61) | 46(108) |
| | | 64 | 56(110) | 92(208) |
| Triad | 1 | 32 | 118(180) | 71(126) |
| | | 64 | 121(238) | 73(152) |
| A = B + c*C | 8 | 32 | 43( 85) | 27( 61) |
| | | 64 | 66(131) | 41(108) |
| Four-ops | 1 | 32 | 238(345) | 91(157) |
| | | 64 | 231(489) | 88(190) |
| A = B + (c*C + f*D) | 8 | 32 | 85(163) | 24( 58) |
| | | 64 | 134(263) | 49(111) |

