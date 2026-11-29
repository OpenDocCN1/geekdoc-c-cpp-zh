

是指当SR锁存器输入同时从SR = 11变为SR = 00时的亚稳态。输出状态取决于通往输出端路径中的门延迟。) 此示例可以生成这样的情况：执行顺序（在分布式算法意义上）会影响算法的结果。读/写冒险和缓存一致性是示例 [36]。

### 5.6.2 有限状态机

有限状态机的状态图可用于加强在第5.2.1节中介绍的图的概念。此外，有限状态机设计示例也可以传达PDC理念。在本节中，我们确定了三种此类常用示例。

位串行加法器：位串行加法器是只有一个全加器的进位波纹加法器。一个额外的触发器将一个比特位的进位输出传递到下一个比特位的进位输入。这种设计使用的元件较少，但速度较慢，并且对输入和输出有同步要求，说明了并行性中固有的成本性能权衡。

总线仲裁器：仲裁器根据某些规则（可以是简单的，也可以是教师希望的复杂规则）从一组竞争者中选择一个。当放在前面关于总线的讨论背景下时，这说明了共享资源中固有的开销。

模式识别器：模式识别器接受一串输入符号，每当最后k个输入与长度为k的固定参考字符串一致时，输出1。参考字符串从初始状态畅通无阻地通过状态图到达接受状态。任何偏离参考字符串的情况都会使进度稍微退后，远离接受状态。这类似于一个复杂的流水线，其中输入同步移动，直到发生类似预测失败的情况导致流水线重新开始。

### 5.6.3 Verilog

大多数现代数字逻辑课程还包括对Verilog等硬件描述语言的介绍。尽管Verilog在语法和某些语义上与C语言相似，但Verilog代码的工作方式与（顺序）C代码截然不同。这种差异可以用来说明顺序系统与并行系统之间的区别。Verilog代码本质上是并行的。例如，Verilog中对模块的两个或多个实例化会产生两个或多个有可能同时运行的硬件片段。另一方面，对C过程的多次调用会顺序地多次运行该过程。Verilog中的阻塞和非阻塞赋值也说明了并行性和（非）同步性。

### 5.6.4 从可编程逻辑器件到现场可编程门阵列

几乎所有数字逻辑教材都涵盖可编程逻辑器件，有些还会用篇幅介绍更高级的器件，如复杂可编程逻辑器件和现场可编程门阵列。特别是，现场可编程门阵列已作为加速器在并行计算和嵌入式系统中占据主流地位。一些现代现场可编程门阵列还具有嵌入式处理器核心。取决于数字逻辑课程的覆盖深度，现场可编程门阵列可用于让学生了解数字逻辑在PDC中的广泛应用范围，并可能介绍从互连结构到专用加速器和可重构计算在内的一般作用等概念 [22, 23]。

### 5.6.5 实际注意事项

时钟分配和时钟偏斜可以加强缩放的概念（在扇入、扇出、加法器和计数器的上下文中可见）。时钟分配树也可以用来重新审视树、互连和广播。描绘二进制数的树（图5.1）可以扩展以解释前缀码。

## 参考文献

- [1] L. Letunic, P. Bork, 生命互动树(iTOL): 用于系统发育树显示和注释的在线工具, Bioinformatics 23 (2007) 127-128, doi: 10.1093/bioinformatics/btl529.
- [2] iTOL: 生命互动树, URL http://itol.embl.de/.
- [3] A. Espinoza-Valdez, R. Femat, F.C. Ordoz-Salazar, 基于图论的肾动脉分支模型, Math. Biosci. 225 (2010) 36-43, doi:10.1016/j.mbs.2010.01.007.
- [4] W.J. Dally, B. Towles, 互连网络的原理与实践, Morgan Kaufmann Publishers, San Francisco, CA, USA, 2004, ISBN 0122007514, 978-0122007514.
- [5] J. Duato, S. Yalamanchili, L. Ni, 互连网络, Morgan Kaufmann Publishers, San Francisco, CA, USA, 2003, ISBN 1558608524, 978-1558608528.
- [6] F.T. Leighton, 并行算法与架构导论：数组、树、超立方体, Morgan Kaufmann Publishers, San Mateo, CA, USA, 1992, ISBN 1558601171, 978-1558601178.
- [7] M. Brazill, R. Graham, D. Thomas, M. Zachariasen, 关于欧几里得Steiner树问题的历史, Arch. Hist. Exact Sci. 68 (3) (2014) 327-354, ISSN 0003-9519, doi:10.1007/s00407-013-0127-z.
- [8] C.E. Leiserson, 胖树：用于硬件高效超级计算的通用网络, IEEE Trans. Comput. C-34 (1985) 892-901, doi:10.1109/TC.1985.6312192.
- [9] T.H. Cormen, C.E. Leiserson, R.L. Rivest, C. Stein, 算法导论, MIT Press, Cambridge, MA, USA, 2009, ISBN 0262033844, 978-0262033848.
- [10] IPv4 AS核心：在2013年宏观规模上可视化IPv4和IPv6互联网拓扑, URL http://www.caida.org/research/topology/as_core_network/.
- [11] L. Stockmeyer, U. Vishkin, 通过电路模拟并行随机访问机器, SIAM J. Comput. 13 (1984) 409-422, doi:10.1137/0213027.
- [12] PCI-SIG规范, URL http://www.pcisig.com/specifications/.
- [13] IEEE标准802.3-2012：以太网, URL http://standards.ieee.org/findstds/standard/802.3-2012.html.
- [14] IEEE标准1394-2008：高性能串行总线, URL http://standards.ieee.org/findstds/standard/1394-2008.html.
- [15] 通用串行总线(USB). URL http://www.usb.org/home.
- [16] Y.-K. Kwok, I. Ahmad, 将有向任务图分配给多处理器的静态调度算法, ACM Comput. Surv. 31 (1999) 406-471. doi:10.1145/344588.344618.
- [17] S. Pande, D.P. Agrawal, 可扩展并行系统的编译器优化：语言、编译技术和运行时系统, Springer-Verlag, Berlin, Germany, 2001. ISBN 3540419454, 978-3540419457.
- [18] M. Herlihy, N. Shavit, 多处理器编程的艺术, Morgan Kaufmann Publishers, Waltham, MA, USA, 2013. ISBN 0123973376, 978-0123973375.
- [19] N.R. Adiga, M.A. Blumrich, D. Chen, P. Coteus, A.Gara, M.E. Giampapa, P. Heidelberger, S. Singh, B. Steinmacher-Burow, T. Takken, M. Tsao, P. Vranas, Blue Gene/L 环形互连网络, IBM J. Res. Dev. 49 (2005) 265-276.
- [20] Cray XT5系统亮点, URL http://cray.com/Assets/PDFs/products/xt/CrayXTSBrochure.pdf.
- [21] Y. Akima, Y. Takagi, T. Inoue, S. Hiramoto, T. Shimizu, Tofu互连, in: 第19届IEEE高性能互连研讨会论文集, 2011, pp. 87-94.
- [22] S. Hauck, A. DeHon, 可重构计算：基于FPGA的计算的理论与实践, Morgan Kaufmann Publishers, Burlington, MA, USA, 2008. ISBN 0123705223, 978-0123705228.
- [23] R. Vaidyanathan, J.L. Trahan, 动态重构：架构与算法, Kluwer Academic Publishers, New York, NY, USA, 2004. ISBN 0306481898, 978-0306481895.
- [24] H. Atiya, J. Welch, 分布式计算：基础、仿真与高级主题（第2版）, John Wiley Interscience, Hoboken, NJ, USA, 2004. ISBN 0-471-453242.
- [25] N.A. Lynch, 分布式算法, Morgan Kaufmann Publishers Inc., San Francisco, CA, USA, 1996. ISBN 1558603844.
- [26] M.D. Hill, M.R. Marty, 多核时代的Amdahl定律, IEEE Comput. 41 (2008) 33-38. doi:10.1109/MC.2008.87.
- [27] R. Subramaniam, Y.N. Patt, E. Sprangle, A. Rohillah, A. Ghuloum, D. Carmean, 非对称芯片多处理器：平衡硬件效率与程序员效率 (TR-HPS-2007-001), 2007. URL http://hpcc.ece.utexas.edu/pub/TR-HPS-2007-001.pdf.
- [28] S. Aluru, N. Futamura, K. Mehrotra, 使用前缀计算进行并行生物序列比较, J. Parallel Distrib. Comput. 63 (2003) 264-272. doi:10.1016/S0743-7315(03)00010-8.
- [29] G.E. Blelloch, 前缀和及其应用, in: J.H. Reif (Ed.), 并行算法综合, Morgan Kaufmann Publishers, San Francisco, CA, USA, ISBN 155860135X, 978-1558601352, 1993, pp. 35-60.
- [30] H.P. Dharmasena, R. Vaidyanathan, 具有二叉树网络的网格：一种低总线负载的增强型网格, J. Interconnect. Netw. 05 (2004) 131-150. doi:10.1142/S0219265904001064.
- [31] J.Jajá, 并行算法导论, Addison Wesley Publishing Co., Reading, MA, USA, 1992. ISBN 0201548569, 978-0201548563.
- [32] P.M. Kogge, H.S. Stone, 求解一般类递推方程的高效并行算法, IEEE Trans. Comput. C-22 (1973) 786-793. doi:10.1109/TC.1973.5009159.

