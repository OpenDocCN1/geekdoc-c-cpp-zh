# C++ 编程讲义 [C++ 语言、库、工具及其他主题] (版本：2018-02-15) 基于 C++17 标准











- 1. M. D. Adams, 《多分辨率信号与几何处理：滤波银行、小波与细分》（2013-09-26 版），维多利亚大学，维多利亚，不列颠哥伦比亚省，加拿大，2013年9月，xxxviii + 538页，ISBN 978-1-55058-507-0（印刷版），ISBN 978-1-55058-508-7（PDF版）。可从Google Books、Google Play Books、维多利亚大学书店及作者网站 http://www.ece.uvic.ca/~mdadams/waveletbook 获取。

- 2. M. D. Adams, 《多分辨率信号与几何处理讲义》（2015-02-03 版），维多利亚大学，维多利亚，不列颠哥伦比亚省，加拿大，2015年2月，xi + 587页幻灯片，ISBN 978-1-55058-535-3（印刷版），ISBN 978-1-55058-536-0（PDF版）。可从Google Books、Google Play Books、维多利亚大学书店及作者网站 http://www.ece.uvic.ca/~mdadams/waveletbook 获取。

- 3. M. D. Adams, *连续时间信号与系统（2013-09-11 版）*，维多利亚大学，维多利亚，不列颠哥伦比亚省，加拿大，2013年9月，xxx + 308页，ISBN 978-1-55058-495-0（印刷版），ISBN 978-1-55058-506-3（PDF版）。可从Google Books、Google Play Books、维多利亚大学书店及作者网站 http://www.ece.uvic.ca/~mdadams/sigsysbook 获取。

- 4. M. D. Adams, *连续时间信号与系统讲义（2013-09-11 版）*，维多利亚大学，维多利亚，不列颠哥伦比亚省，加拿大，2013年12月，286页幻灯片，ISBN 978-1-55058-517-9（印刷版），ISBN 978-1-55058-518-6（PDF版）。可从Google Books、Google Play Books、维多利亚大学书店及作者网站 http://www.ece.uvic.ca/~mdadams/sigsysbook 获取。

- 5. M. D. Adams, *信号与系统讲义（2016-01-25 版）*，维多利亚大学，维多利亚，不列颠哥伦比亚省，加拿大，2016年1月，xvi + 481页幻灯片，ISBN 978-1-55058-584-1（印刷版），ISBN 978-1-55058-585-8（PDF版）。可从Google Books、Google Play Books、维多利亚大学书店及作者网站 http://www.ece.uvic.ca/~mdadams/sigsysbook 获取。

# Part 0

## Preface

### About These Lecture Slides

- 本文档构成了一套关于C++编程语言的详细讲义，并与C++17标准保持同步。

- 涵盖了C++语言从入门到进阶的许多方面。

- 还介绍了C++标准库的某些方面。

- 此外，还探讨了各种一般性编程相关主题。

### Acknowledgments

作者谨感谢Robert Leahy审阅了这些幻灯片的多个草稿并提供了许多有用的意见，这些意见显著提高了这些材料的质量。

- 这些幻灯片中包含了许多代码示例。

- 通常，为了使示例足够短以适应幻灯片，在良好的编程风格方面不得不做出妥协。

- 这些偏离良好风格的做法包括（但不限于）以下事项：
  - 1. 为了在代码清单中节省垂直空间，经常以不寻常的方式格式化源代码；
  - 2. 未使用注释充分记录源代码；
  - 3. 使用短小无意义的标识符名称；以及
  - 4. 从事其他不良行为，例如使用大量全局变量并采用诸如“using namespace std;”之类的结构。

- 在定义中，被定义的术语通常使用*像这样*的字体排版。

- 为了强调特定词汇，这些词汇使用*像这样*的字体排版。

# Part 1

## Software

### Why Is Software Important?

- 几乎所有电子设备都运行某些软件

- 汽车发动机控制系统、植入式医疗设备、遥控器、办公设备（例如，复印机）、家用电器（例如，电视机、冰箱、洗衣机/烘干机、洗碗机、空调）、电动工具、玩具、手机、媒体播放器、计算机、打印机、复印机、磁盘驱动器、扫描仪、网络摄像头、MRI机器

### Why Software-Based Solutions?

- 在软件中实现功能比在硬件中实现更具成本效益

- 软件错误易于修复，可向客户提供新的软件升级

- 硬件错误修复成本极高，客户寄回旧设备，制造商寄送替换设备

- 系统日益复杂，错误不可避免

- 允许稍后添加新功能

- 仅在硬件中实现绝对最小的功能，其余部分在软件中实现

### Software-Related Jobs

- 软件相关工作远多于硬件工作

- 相对较小的硬件设计师团队可生产类似iPhone的平台

- 数千家公司为平台开发应用程序

- 仅在绝对必要时（例如，出于性能原因）才直接在硬件中实现

### Which Language to Learn?

- C、C++、Fortran、Java、MATLAB、C#、Objective C

- 编程语言流行度

- http://www.tiobe.com/ TIOBE软件编程社区指数2011年1月：Java、C、C++位列前四，MATLAB（第23名）、Fortran（第27名）

- 编程语言流行度归一化比较 http://www.langpop.com/ 前三种语言：C、Java、C++

- 国际标准

- 厂商中立

- 由Dennis Ritchie于20世纪70年代在AT&T贝尔实验室创建

- 国际标准ISO/IEC 9899:2011（非正式地称为“C11”）

- 可在广泛的平台上使用，从微控制器到超级计算机；极少有平台没有C编译器可用

- 过程式，提供能高效映射到机器指令的语言结构

- 不直接支持面向对象或泛型编程

- 应用领域：系统软件、设备驱动程序、嵌入式应用、应用软件

- 对C++的发展产生了重大影响

- 如果某样东西在计算机行业中存活超过40年（比其创造者寿命更长），那它一定很好

- 由Bjarne Stroustrup在贝尔实验室创建

- 最初名为C with Classes，1983年更名为C++

- 该语言的最新规范为ISO/IEC 14882:2017（非正式地称为“C++17”）

- 过程式

- 广义上说是C的超集

- 直接支持面向对象和泛型编程

- 保持C的效率

- 应用领域：系统软件、应用软件、设备驱动程序、嵌入式软件、高性能服务器和客户端应用、视频游戏等娱乐软件、Android应用的原生代码

- 对C#和Java的发展产生了重大影响

### Java

- 由James Gosling在20世纪90年代于Sun Microsystems（后被Oracle公司收购）开发

- 事实上的标准，但不是国际标准

- 通常效率低于C和C++

- 简化的内存管理（带垃圾回收）

- 直接支持面向对象编程

- 应用领域：Web应用程序、Android应用程序




## Objective C

- 由 Stepstone 的汤姆·洛夫和布拉德·考克斯开发（后被 NeXT 收购，随后被 Apple 收购）
- 主要用于 Apple Mac OS X 和 iOS
- C 的严格超集
- 没有描述 Objective C 的官方标准
- Apple 提供的关于 Objective-C 2.0 的权威手册

## 为什么要学习 C++？

- 厂商中立
- 国际标准
- 通用目的
- 功能强大且高效
- 广义上讲，包含 C 作为子集；因此可以用一种语言的价格学习两种语言（C++ 和 C）
- 从 C++ 转到其他语言比较容易，但反向通常不行
- 许多其他流行语言受 C++ 启发

# 第二部分

## C++

### 2.1 节

### C++ 的历史

- 由比亚尼·斯特鲁斯特鲁普于 1979 年在美国新泽西州默里希尔贝尔实验室计算机科学研究中心开始开发
- 在英国剑桥大学剑桥计算机实验室进行博士研究
- 研究分布式系统系统软件组织的替代方案
- 需要开发相对大型且详细的模拟器
- 论文：
  - B. Stroustrup. *分布式计算机系统中的通信与控制*. 剑桥大学博士论文，英国剑桥，1979年。
- 1979年，完成博士学位后加入贝尔实验室
- 工作最初尝试分析 UNIX 内核，以确定其在多大程度上可以分布到通过局域网连接的计算机网络上
- 需要一种方法来建模系统的模块结构以及模块之间的通信模式
- 没有合适的工具可用

### 目标

- 在博士研究期间编写模拟器时有不好的经验；最初使用 Simula 编写模拟器；后来被迫为了速度重写为 BCPL；比 C 更低级；BCPL 使用起来很糟糕
- 这些经历激发了对良好工具应具备哪些属性的概念
- 适用于模拟器、操作系统、其他系统编程任务等项目的合适工具应：
  - 支持有效的程序组织（如 Simula 中那样）（即，类、某种形式的类层次结构、某种形式的并发支持、基于类的类型系统的强类型检查）
  - 生成运行速度快的程序（如使用 BCPL 时那样）
  - 能够轻松将单独可编译的单元组合成程序（如使用 BCPL 时那样）
  - 具有简单的链接约定，这对于将用 C、Algol68、Fortran、BCPL、汇编等语言编写的单元组合成单个程序至关重要
  - 允许高度可移植的实现（仅与操作系统有非常有限的联系）

1979年5月 开始着手 带类的 C 的工作

1979年10月 Cpre 的初始版本，一种向 C 添加类 Simula 类的预处理器；预处理器接受的语言后来开始被称为 带类的 C

1980年3月 Cpre 支持一个真实项目和多个实验（用于约 16 个系统）

1980年4月 第一篇关于 带类的 C 的贝尔实验室内部论文发表（后来于 1982 年 1 月发表在 ACM SIGPLAN Notices 上）

B. Stroustrup. Classes: An abstract data type facility for the C language. Bell Laboratories Computer Science Technical Report CSTR-84, Apr. 1980.

1980 年初始实现具有以下特性：

- 类
- 派生类
- public/private 访问控制
- 构造函数和析构函数
- 调用和返回函数（调用函数在每个成员函数的每次调用之前隐式调用；返回函数在每个成员函数的每次返回之后隐式调用；可用于同步）
- 友元类
- 函数参数的类型检查和转换

1981 年，添加了：

- 内联函数
- 默认参数
- 赋值运算符重载

1982年1月 第一篇关于 带类的 C 的外部论文发表

B. Stroustrup. Classes: An abstract data type facility for the C language. ACM SIGPLAN Notices, 17(1):42–51, Jan. 1982.

1983年2月 更详细的关于 带类的 C 的论文发表

B. Stroustrup. Adding classes to the C language: An exercise in language evolution. Software: Practice and Experience, 13(2):139–161, Feb. 1983.

- 带类的 C 非常成功；引起了相当大的兴趣
- 带类的 C 的第一个真实应用是网络模拟器
- 开始着手开发 带类的 C 的清理和扩展后继版本，最初称为 C84，后来重命名为 C++

**1982年春季** 开始着手 C84 的 Cfront 编译器前端；最初用 带类的 C 编写，然后转录为 C84；传统的编译器前端对语言的语法和语义进行完整检查，构建输入的内部表示，分析和重新排列表示，最后为某些代码生成器生成输出；生成 C 代码作为输出；在没有 C84 编译器的机器上难以引导；Cfront 软件包含从编译 Cfront 得到的 C 代码的特殊“半处理”版本，可以用本地 C 编译器编译，生成的可执行文件然后用于编译 Cfront

1983年12月 C84（带类的 C）重命名为 C++；名称在 1983 年 12 月准备的以下论文中使用

B. Stroustrup. Data abstraction in C. *贝尔实验室技术期刊*, 63(8):1701–1732, Oct. 1984.

(名称 C++ 由里克·马西蒂提出)

1983年 添加了虚函数

注意：从 带类的 C 到 C84 添加了：虚函数、函数名和运算符重载、引用、常量（*const*）、用户控制的自由存储内存控制、改进的类型检查

1984年1月 第一本 C++ 手册

B. Stroustrup. The C++ reference manual. AT&T Bell Labs Computer Science Technical Report No. 108, Jan. 1984.

1984年9月 描述运算符重载的论文发表

B. Stroustrup. Operator overloading in C++. In Proc. IFIP WG2.4 Conference on System Implementation Languages: Experience & Assessment, Sept. 1984.

1984年 流 I/O 库首次实现，后来在以下论文中介绍

B. Stroustrup. An extensible I/O facility for C++. In Proc. of Summer 1985 USENIX Conference, pages 57–70, June 1985.

- 1985年2月 Cfront 发布 E（首个外部发布）；“E”代表“教育”；可供大学使用
- 1985年10月 Cfront 发布 1.0（首个商业发布）
- 1985年10月 C++PL 第一版编写完成

B. Stroustrup. The C++ Programming Language. Addison Wesley, 1986.

(Cfront 发布 1.0 对应本书中定义的语言)

- 1985年10月 C++ 教程论文

B. Stroustrup. A C++ tutorial. In *ACM 年度计算范围会议论文集：80年代中期视角*, pages 56–64, Oct. 1985.

- 1986年6月 Cfront 发布 1.1；主要是修复版本
- 1986年8月 首次阐述 C++ 旨在提供支持的一组技术（而不是已实现和使用的功能）

B. Stroustrup. What is object-oriented programming? In *第14届模拟语言用户协会会议论文集*, 斯德哥尔摩, 瑞典, Aug. 1986.

**1986年9月** 第一届面向对象编程、系统、语言与应用 (OOPSLA) 会议（以 Smalltalk 为中心的 OO 炒作开始）

**1986年11月** 第一个商业 Cfront PC 移植版（Cfront 1.1, Glockenspiel [在爱尔兰]）

**1987年2月** Cfront 发布 1.2；主要是修复，但也添加了：
  - 成员指针
  - 保护成员

**1987年11月** 第一个专门针对 C++ 的会议：USENIX C++ 会议（美国新墨西哥州圣塔菲）

**1987年12月** 第一个 GNU C++ 发布版本（1.13）

**1988年1月** 第一个 Oregon Software（又名 TauMetric）C++ 发布版本

**1988年6月** 第一个 Zortech C++ 发布版本

**1988年10月** 首次在 USENIX C++ 会议（美国科罗拉多州丹佛）上发表论文介绍模板：


B. Stroustrup. C++的参数化类型. In *USENIX C++ Conference 论文集*, pages 1–18, Denver, CO, USA, Oct. 1988.

**Oct 1988** 首届USENIX C++实现者研讨会 (Estes Park, CO, USA)

**Jan 1989** 第一本C++期刊“The C++ Report”（来自SIGS出版物）开始出版

**Jun 1989** Cfront Release 2.0 重大清理；新增特性包括：

- 多重继承
- 类型安全链接
- 对重载函数更好的解析
- 赋值和初始化的递归定义
- 用户自定义内存管理的更好设施
- 抽象类
- 静态成员函数
- const成员函数
- protected成员函数（首次在Release 1.2中提供）
- 运算符 -> 的重载
- 成员指针（首次在Release 1.2中提供）

1989年Cfront 2.0的主要特性总结于

> B. Stroustrup. *C++的演进：1985–1989*. USENIX Computer Systems, 2(3), Summer 1989.

首次发表于

> B. Stroustrup. *C++的演进：1985–1987*. In Proc. of USENIX C++ Conference, pages 1–22, Santa Fe, NM, USA, Nov. 1987.

Nov 1989 描述异常的论文发表

> A. Koenig and B. Stroustrup. C++异常处理. In Proc. of “C++ at Work” Conference, Nov. 1989.

随后是

A. Koenig and B. Stroustrup. C++异常处理. In Proc. of USENIX C++ Conference, Apr. 1990.

- Dec 1989 ANSI X3J16组织会议 (Washington, DC, USA)
- Mar 1990 第一届ANSI X3J16技术会议 (Somerset, NJ, USA)
- Apr 1990 Cfront Release 2.1；错误修复版本，使Cfront大体与ARM保持一致
- May 1990 带注释的参考手册（ARM）出版

M. A. Ellis and B. Stroustrup. 带注释的C++参考手册. Addison Wesley, May 1990. (构成ANSI标准化的基础)

- May 1990 第一个Borland C++发布
- Jul 1990 模板被接受 (Seattle, WA, USA)
- Nov 1990 异常被接受 (Palo Alto, CA, USA)

Jun 1991 C++PL第二版出版

B. Stroustrup. *C++程序设计语言*. Addison Wesley, 2nd edition, June 1991.

Jun 1991 第一届ISO WG21会议 (Lund, Sweden)

Sep 1991 Cfront Release 3.0；添加了模板（如ARM中规定）

Oct 1991 估计C++用户数量400,000

Feb 1992 第一个DEC C++发布（包括模板和异常）

Mar 1992 运行时类型识别（RTTI）在以下文献中描述

B. Stroustrup and D. Lenkov. *C++的运行时类型识别*. *The C++ Report*, Mar. 1992.
(C++中的RTTI基于本文)

Mar 1992 第一个Microsoft C++发布（不支持模板或异常）

- May 1992 第一个IBM C++发布（包括模板和异常）
- Mar 1993 RTTI被接受 (Portland, OR, USA)
- Jul 1993 命名空间被接受 (Munich, Germany)
- 1993 在失败尝试添加异常支持后，放弃对Cfront Release 4.0的进一步工作
- Aug 1994 ANSI/ISO委员会草案登记
- Aug 1994 标准模板库（STL）被接受 (Waterloo, ON, CA); 在以下文献中描述

A. Stepanov and M. Lee. *标准模板库*. Technical Report HPL-94-34 (R.1), HP Labs, Aug. 1994.

- Aug 1996 `export`被接受 (Stockholm, Sweden)
- 1997 C++PL第三版出版

B. Stroustrup. *C++程序设计语言*. Addison Wesley Longman, Reading, MA, USA, 3rd edition, 1997.

Nov 1997 委员会对完整标准进行最终投票 (Morristown, NJ, USA)

Jul 1998 Microsoft发布VC++ 6.0，第一个提供接近完整ISO C++集的Microsoft编译器

Sep 1998 ISO/IEC 14882:1998（非正式称为C++98）出版 ISO/IEC 14882:1998 — 编程语言 — C++, Sept. 1998.

1998 Beman Dawes启动Boost（提供经过同行评审的可移植C++源代码库）

Feb 2000 C++PL特别版出版

B. Stroustrup. C++程序设计语言. Addison Wesley, Reading, MA, USA, special edition, Feb. 2000.

- Apr 2001 通过动议，请求新工作项：关于库的技术报告 (Copenhagen, Denmark); 后来成为ISO/IEC TR 19768:2007
- Oct 2003 ISO/IEC 14882:2003（非正式称为C++03）出版；本质上是错误修复版本；从程序员角度看语言没有变化

ISO/IEC 14882:2003 — 编程语言 — C++, Oct. 2003.

- 2003 C++0x（现称为C++11）工作开始
- Oct 2004 估计C++用户数量3,270,000
- Apr 2005 对C++0x特性的首次投票 (Lillehammer, Norway)
- 2005 **auto**, **static_assert**, 和右值引用原则上被接受
- Apr 2006 对C++0x特性的首次完整委员会（官方）投票 (Berlin, Germany)
- Sep 2006 性能技术报告（TR 18015）出版：

ISO/IEC TR 18015:2006 — 信息技术 — 编程语言、其环境和系统软件接口 — C++性能技术报告, Sept. 2006.

工作受早先关于为嵌入式系统标准化C++子集（称为Embedded C++或简称EC++）的提案所推动；
EC++出于性能考虑

- Apr 2006 决定将特殊数学函数移至单独的ISO标准 (Berlin, Germany); 被认为对大多数程序员来说过于专业

- Nov 2007 ISO/IEC TR 19768:2007（非正式称为C++TR1）出版；

ISO/IEC TR 19768:2007 — 信息技术 — 编程语言 — C++库扩展技术报告, Nov. 2007.

指定一系列库扩展，以后可能在C++中采纳

- 2009 另一本特别值得注意的C++图书出版

> B. Stroustrup. *使用C++的编程：原理与实践*. Addison Wesley, Upper Saddle River, NJ, USA, 2009.

- Aug 2011 ISO/IEC 14882:2011（非正式称为C++11）批准

> ISO/IEC 14882:2011 — 信息技术 — 编程语言 — C++, Sept. 2011.

- 2013 C++PL第四版出版

> B. Stroustrup. *C++程序设计语言*. Addison Wesley, 4th edition, 2013.

- 2014 ISO/IEC 14882:2014（非正式称为C++14）批准

> ISO/IEC 14882:2014 — 信息技术 — 编程语言 — C++, Dec. 2014.

2017 ISO/IEC 14882:2017（非正式称为C++17）批准

ISO/IEC 14882:2017 — 信息技术 — 编程语言 — C++, Dec. 2017.

## 使用C作为起点的原因：

- 灵活性（可用于大多数应用领域）
- 效率
- 可用性（大多数平台都有C编译器）
- 可移植性（源代码在不同平台之间相对可移植）

## C++构思的主要来源（除C外）是Simula、Algol68、BCPL、Ada、Clu、ML；特别是：

- Simula 提供了类
- Algol68 提供了运算符重载、引用、在块中任何位置声明变量的能力
- BCPL 提供了//注释
- 异常受ML影响
- 模板受Ada中的泛型和Clu中的参数化模块影响

## C++用户群体

| 时间 | 估计用户数量 |
|---|---|
| Oct 1979 | 1 |
| Oct 1980 | 16 |
| Oct 1981 | 38 |
| Oct 1982 | 85 |
| Oct 1983 | ??+2 (无Cpre计数) |
| Oct 1984 | ??+50 (无Cpre计数) |
| Oct 1985 | 500 |
| Oct 1986 | 2,000 |
| Oct 1987 | 4,000 |
| Oct 1988 | 15,000 |
| Oct 1989 | 50,000 |
| Oct 1990 | 150,000 |
| Oct 1991 | 400,000 |
| Oct 2004 | 超过3,270,000 |

- 上述数字是保守估计
- 1979至1991年：C++用户群体大约每7.5个月翻一番
- 此后增长稳定

- C++是非常成功的编程语言
- 并非运气或仅仅因为基于C
- 高效，提供对硬件的低级访问，但也支持抽象
- 非专有：1989年，语言的所有权从AT&T转移给标准机构（首先是ANSI，后来是ISO）
- 多范式语言，支持过程式、面向对象、泛型和函数式（例如，lambda函数）编程
- 不强制特定的编程风格
- 相当可移植
- 持续演进，融入新思想（例如，模板、异常、STL）
- 稳定：与早期版本的语言具有高度兼容性
- 非常倾向于提供通用设施，而非更多面向特定应用的设施





## Application Areas

- 银行与金融（资金转账、金融建模、柜员机）
- 经典系统编程（编译器、操作系统、设备驱动程序、网络层、编辑器、数据库系统）
- 小型商业应用（库存系统）
- 桌面出版（文档查看器/编辑器、图像编辑）
- 嵌入式系统（相机、手机、飞机、医疗系统、家电）
- 娱乐（游戏）
- GUI
- 硬件设计与验证
- 科学与数值计算（物理学、工程学、仿真、数据分析、几何处理）
- 服务器（Web服务器、计费系统）
- 电信系统（电话、网络、监控、计费、运营系统）

#### Section 2.1.1

### References

- B. Stroustrup. C++简史：1979–1991。载于ACM程序设计语言历史会议论文集，第271–298页，1993年3月。

- B. Stroustrup. *C++的设计与演化*. Addison Wesley, 1994年3月.

- B. Stroustrup. 在现实世界中及为现实世界演进语言：C++ 1991–2006。载于ACM SIGPLAN程序设计语言历史会议论文集，第4–1–4–59页，2007年.

- Cfront软件可从计算机历史博物馆的软件保护小组获得 http://www.softwarepreservation.org。（参见 http://www.softwarepreservation.org/projects/c_plus_plus/cfront）.

- ISO JTC1/SC22/WG21网站。http://www.open-std.org/jtc1/sc22/wg21/.

- ISO/IEC 14882:1998 — 编程语言 — C++, 1998年9月.
- ISO/IEC 14882:2003 — 编程语言 — C++, 2003年10月.
- ISO/IEC TR 18015:2006 — 信息技术 — 编程语言、其环境和系统软件接口 — C++性能技术报告，2006年9月.
- ISO/IEC TR 19768:2007 — 信息技术 — 编程语言 — C++库扩展技术报告，2007年11月.
- ISO/IEC 14882:2011 — 信息技术 — 编程语言 — C++, 2011年9月.
- ISO/IEC 14882:2014 — 信息技术 — 编程语言 — C++, 2014年12月.
- ISO/IEC TS 18822:2015 — 编程语言 — C++ — 文件系统技术规范，2015年7月.
- ISO/IEC TS 19570:2015 — 编程语言 — C++并行扩展技术规范，2015年7月.
- ISO/IEC TS 19841:2015 — C++事务性内存扩展技术规范，2015年10月.
- ISO/IEC TS 19217:2015 — 编程语言 — C++概念扩展，2015年11月.
- ISO/IEC TS 19571:2016 — 编程语言 — C++并发扩展技术规范，2016年2月.
- ISO/IEC TS 19568:2017 — 编程语言 — C++库基础扩展，2017年3月.
- ISO/IEC TS 21425:2017 — 编程语言 — C++范围扩展，2017年11月.
- ISO/IEC 14882:2017 — 信息技术 — 编程语言 — C++, 2017年12月.
- ISO JTC1/SC22/WG21网站。http://www.open-std.org/jtc1/sc22/wg21/.

## Section 2.2

### Getting Started

```
#include <iostream>

int main()
{
    std::cout << "Hello, world!\n";
}
```

- 程序打印消息“Hello, world!”然后退出
- C++程序执行的起点是名为main的函数；每个C++程序都必须定义名为main的函数
- #include预处理指令用于包含文件的完整内容
- iostream是定义与I/O相关的各种类型和变量的标准头文件
- std::cout是标准输出流（默认为用户的终端）
- 运算符<<用于输出

### Software Build Process

![](img/da2ec4e77cea642206efbf3f8d9a5caf_63_0.png)

- 从C++源代码文件（.cpp, .hpp）开始
- 编译：将源代码转换为目标代码
- 目标代码存储在目标文件（.o）中
- 链接：合并一个或多个目标文件（以及可能的一些库）的内容以生成可执行程序
- 然后可以直接运行可执行程序

g++命令同时提供编译和链接功能

命令行用法：
g++ [options] input_file ...

支持许多命令行选项

下一张幻灯片列出了一些特别有用的命令行选项

编译C++源文件 file.cpp 以生成目标代码文件 file.o：
g++ -c file.cpp

链接目标文件 file_1.o, file_2.o, ... 以生成可执行文件 executable：
g++ -o executable file_1.o file_2.o ...

网站：
http://www.gnu.org/software/gcc

GCC中的C++标准支持：
https://gcc.gnu.org/projects/cxx-status.html

### Common g++ Command-Line Options

- -c
  仅编译（即，不链接）

- -o file
  使用文件 *文件* 进行输出

- -g
  包含调试信息

- -On
  将优化级别设置为 *n*（0几乎不优化；3完全优化）

- -std=c++17
  符合C++17标准

- -Idir
  指定额外目录 *目录* 以搜索包含文件

- -Ldir
  指定额外目录 *目录* 以搜索库

- -llib
  与库 *库* 链接

- -pthread
  启用并发支持（通过pthreads库）

- -pedantic-errors
  严格强制符合标准

- -Wall
  启用大多数警告消息

- -Wextra
  启用一些 -Wall 未启用的额外警告消息

- -Wpedantic
  警告偏离严格标准合规的情况

- -Werror
  将所有警告视为错误

- -fno-elide-constructors
  在标准允许（但不要求）省略创建临时对象的优化的上下文中，不尝试执行此优化

- -fconstexpr-loop-limit=n
  - 将constexpr函数中循环的最大迭代次数设置为 *n*
- -fconstexpr-depth=n
  - 将constexpr函数的最大嵌套求值深度设置为 *n*

### Clang C++ Compiler

- clang++命令同时提供编译和链接功能
- 命令行用法：
  clang++ [options] input_file ...
- 支持许多命令行选项
- 命令行界面与GCC g++命令的界面在很大程度上兼容
- 网站：
  http://clang.llvm.org
- Clang中的C++标准支持：
  http://clang.llvm.org/cxx_status.html

### Common clang++ Command-Line Options

- clang++中许多更常用的命令行选项与g++相同

- 因此，下面仅列出少量clang++选项

- -fconstexpr-steps=n
  将constexpr函数中的最大计算步骤数设置为 n

- -fconstexpr-depth=n
  将constexpr函数的最大嵌套求值深度设置为 n

### Manually Building hello Program

- 构建 `hello` 程序有多种方式
- 通常分别编译每个源文件是有利的
- 可以按如下方式编译和链接：
  1. 编译源代码文件 `hello.cpp` 以生成目标文件 `hello.o`：
     `g++ -c hello.cpp`
  2. 链接目标文件 `hello.o` 以生成可执行程序 `hello`：
     `g++ -o hello hello.o`
- 一般来说，手动构建程序非常繁琐，尤其是当程序由多个源文件组成且需要指定其他编译器选项时
- 在实践中，我们使用工具来自动化构建过程（例如，CMake和Make）

## Section 2.3

### C++ Basics

- 由贝尔实验室的Bjarne Stroustrup创建
- 最初称为带类的C；1983年更名为C++
- 该语言的最新规范为ISO/IEC 14882:2017（非正式称为“C++17”）
- 下一版标准预计于2020年左右发布（非正式称为“C++20”）
- 过程式
- 广义上说是C的超集
- 直接支持面向对象和泛型编程
- 保持C的效率
- 应用领域：系统软件、应用软件、设备驱动程序、嵌入式软件、高性能服务器和客户端应用、视频游戏等娱乐软件、Android应用的原生代码
- 大大影响了C#和Java的发展





- 提供两种注释样式
- 注释以 // 开头，并持续到行尾
- 注释以 /* 开头，并持续到第一个 */

```
// This is an example of a comment.
/* This is another example of a comment. */
/* This is an example of a comment that
spans
multiple lines. */
```

- /*...*/ 样式的注释 *不支持嵌套*

```
/*
/* This sentence is part of a comment. */
This sentence is **not** part of any comment **and**
will probably cause a compile error.
*/
```

标识符用于命名实体，例如：类型、对象（即变量）和函数

有效标识符是由一个或多个字母、数字和下划线字符组成的序列，且不以数字开头

在许多情况下以下划线开头或包含双下划线的标识符保留给 C++ 实现使用，应避免使用

有效标识符示例：
- event_counter
- eventCounter
- sqrt_2
- f_o_o_b_a_r_4_2

标识符区分大小写（例如，counter 和 cOuNtEr 是不同的标识符）

标识符不能是任何保留关键字（参见下一张幻灯片）

标识符的作用域是标识符有效的上下文（例如，块、函数、全局）

## Reserved Keywords

| alignas | default | noexcept | this |
| --- | --- | --- | --- |
| alignof | delete | not | thread_local |
| and | do | not_eq | throw |
| and_eq | double | nullptr | true |
| asm | dynamic_cast | operator | try |
| auto | else | or | typedef |
| bitand | enum | or_eq | typeid |
| bitor | explicit | private | typename |
| bool | export | protected | union |
| break | extern | public | unsigned |
| case | false | register | using |
| catch | float | reinterpret_cast | virtual |
| char | for | return | void |
| char16_t | friend | short | volatile |
| char32_t | goto | signed | wchar_t |
| class | if | sizeof | while |
| compl | inline | static | xor |
| const | int | static_assert | xor_eq |
| constexpr | long | static_cast | override* |
| const_cast | mutable | struct | final* |
| continue | namespace | switch | |
| decltype | new | template | |

*注意：上下文相关*

## 第 2.3.1 节

## 预处理器

- 在编译之前，源代码由预处理器进行转换
- 预处理器输出随后传递给编译器进行编译
- 预处理器行为可通过预处理指令进行控制
- 预处理指令占据单行，并由以下部分组成：
- 1. 井号字符（即 "#"）
- 2. 预处理指令（即 define、undef、include、if、ifdef、ifndef、else、elif、endif、line、error 和 pragma）
- 3. 参数（取决于指令）
- 4. 换行符
- 预处理器可用于：
- 有条件地编译源文件的部分内容
- 定义宏并执行宏展开
- 包含其他文件
- 强制生成错误

### 预处理器

- 可使用预处理器 #include 指令在源代码中包含另一文件的内容
- 语法：
  #include <path_specifier>
  or
  #include "path_specifier"
- path_specifier 是路径名（可能包含目录），用于标识其内容将替换包含指令位置的文件
- 通常，尖括号用于系统头文件，双引号用于其他情况
- 示例：
  #include <iostream>
  #include <boost/tokenizer.hpp>
  #include "my_header_file.hpp"
  #include "some_directory/my_header_file.hpp"

- 可使用预处理器 #include 指令在源代码中包含另一文件的内容
- 语法：
  #include <path_specifier>
  or
  #include "path_specifier"
- path_specifier 是路径名（可能包含目录），用于标识其内容将替换包含指令位置的文件
- 通常，尖括号用于系统头文件，双引号用于其他情况
- 示例：
  #include <iostream>
  #include <boost/tokenizer.hpp>
  #include "my_header_file.hpp"
  #include "some_directory/my_header_file.hpp"

## 定义宏

- 可使用 `#define` 指令定义宏
- 语法：
  `#define name value`
- `name` 是宏的名称，`value` 是宏的值
- 示例：
  `#define DEBUG_LEVEL 10`
- 宏也可以接受参数
- 通常，应尽可能避免使用宏（即，当有其他更好的机制可用于实现所需效果时）
- 例如，虽然可以使用宏来实现函数内联，但应避免此类用法，因为语言机制已存在用于指定内联函数

- 可通过使用 if-elif-else 结构有条件地包含代码
- 条件预处理块由以下部分组成（按顺序）
- 1. #if、#ifdef 或 #ifndef 指令
- 2. 可选任意数量的 #elif 指令
- 3. 最多一个 #else 指令
- 4. #endif 指令
- if-elif-else 结构中所选分支的代码将传递给编译器，而其他分支中的代码将被丢弃
- 示例：

```
#if DEBUG_LEVEL == 1
// ...
#elif DEBUG_LEVEL == 2
// ...
#else
// ...
#endif
```

预处理谓词 __has_include 可用于预处理器表达式中，以测试头文件是否存在

示例：

```
#ifdef __has_include
#  if __has_include(<optional>)
#    include <optional>
#    define have_optional 1
#  elif __has_include(<experimental/optional>)
#    include <experimental/optional>
#    define have_optional 1
#    define experimental_optional
#  else
#    define have_optional 0
#  endif
#endif
```

## 第 2.3.2 节

## 对象、类型和值

- 布尔类型：**布尔型**
- 字符类型：
  - char（可能是有符号或无符号）
  - signed char
  - unsigned char
  - char16_t
  - char32_t
  - wchar_t
- **char** 是与 **signed char** 和 **unsigned char** 不同的类型
- 标准有符号整数类型：
  - signed char
  - signed short int
  - signed int
  - signed long int
  - signed long long int
- 标准无符号整数类型：
  - unsigned char
  - unsigned short int
  - unsigned int
  - unsigned long int
  - unsigned long long int

- 在（非字符）整数类型名称中可以省略 "int"（例如，"unsigned" 等价于 "unsigned int"，"signed" 等价于 "signed int"）
- 在有符号整数类型名称中可以省略 "signed"（signed char 除外）（例如，"int" 等价于 "signed int"）
- 布尔型、字符型和（有符号及无符号）整型统称为整型
- 整型必须使用二进制位值表示法；允许使用补码、反码和原点表示法
- 浮点型：
  - float
  - double
  - long double
- void（即不完整/无值）类型：void
- 空指针类型：`std::nullptr_t`（定义在头文件 `cstddef` 中）

## 字面量

- 字面量（又称字面常量）是按其预期解释方式原样写出的值

字面量示例：
- "Hello, world"
- "Bjarne"
- 'a'
- 'A'
- 123
- 123U
- 1'000'000'000
- 3.1415
- 1.0L
- 1.23456789e-10

### 字符字面量

- 字符字面量由可选前缀后跟一个或多个用单引号括起来的字符组成
- 字符字面量的类型由前缀（或没有前缀）决定，如下所示：

| 前缀 | 字面量 | 类型 |
| :--- | :--- | :--- |
| 无 | 普通 | 通常为 `char`（特殊情况下为 `int`） |
| u8 | UTF-8 | `char` |
| u | UCS-2 | `char16_t` |
| U | UCS-4 | `char32_t` |
| L | 宽字符 | `wchar_t` |

- 特殊字符可通过转义序列表示：

| 字符 | 转义序列 |
| :--- | :--- |
| 换行 (LF) | \n |
| 水平制表符 (HT) | \t |
| 垂直制表符 (VT) | \v |
| 退格 (BS) | \b |
| 回车 (CR) | \r |
| 换页 (FF) | \f |
| 警报 (BEL) | \a |
| 反斜杠 (\) | \\ |

| 字符 | 转义序列 |
| :--- | :--- |
| 问号 (?) | \? |
| 单引号 (') | \' |
| 双引号 (") | \" |
| 八进制数 ooo | \ooo |
| 十六进制数 hhh | \xhhh |
| 代码点 nnnn | \unnnn |
| 代码点 nnnnnnnn | \Unnnnnnnn |

字符字面量示例：
'a' '1' '!' '\n' u'a' U'a' L'a' u8'a'

## 字符字面量（续）

- 十进制数字字符在值上保证是连续的（例如，'1' 必须等于 '0' + 1）
- 对于普通字符字面量，字母字符在值上*不*保证是连续的（例如，'b' 不一定等于 'a' + 1）





- (非原始) 字符串字面量由可选前缀后跟零个或多个用双引号括起来的字符组成
- 字符串字面量具有字符数组类型
- 字符串字面量的类型由前缀（或没有前缀）确定，如下所示：

| 前缀 | 字面量 | 类型 |
| :--- | :--- | :--- |
| 无 | 窄字符 | `const char[]` |
| u8 | UTF-8 | `const char[]` |
| u | UTF-16 | `const char16_t[]` |
| U | UTF-32 | `const char32_t[]` |
| L | 宽字符 | `const wchar_t[]` |

- 字符串字面量示例：
  - "Hello, World!\n"
  - "123"
  - "ABCDEFG"

- 相邻的字符串字面量会被连接（例如，"Hel" "lo" 等价于 "Hello"）

- 字符串字面量由空字符隐式终止（即，'\0'）

- 例如，"Hi" 意味着 'H' 后跟 'i' 后跟 '\0'

## 原始字符串字面量

- 可以通过使用原始字面量来避免字符串字面量内转义序列（例如，"\n"）的解释
- 原始字面量的形式为：
  - `prefix R"delimiter(raw_characters)delimiter"`
- 可选前缀是字符串字面量前缀（例如，u8）
- 可选分隔符是用于协助界定字符串的字符序列
- raw_characters 是构成字符串的字符序列
- 原始字面量内不处理转义序列
- 原始字面量也可以包含换行符
- 原始字符串字面量示例：
  - `R"(He said, "No.")"`
  - `u8R"(He said, "No.")"`
  - `R"foo(The answer is 42.)foo"`
  - `R"(|+-) ?[:digit:]|+)"`

## 整数字面量

- 可以用十进制、二进制、十六进制和八进制指定

- 数字基数由前缀（或没有前缀）指示，如下所示：

| 前缀 | 数字基数 |
|---|---|
| 无 | 十进制 |
| 前导 0 | 八进制 |
| 0b 或 0B | 二进制 |
| 0x 或 0X | 十六进制 |

- 可以指定各种后缀来控制字面量的类型：
  - u 或 U
  - l 或 L
  - 同时指定 u 或 U 和 l 或 L
  - ll 或 LL
  - 同时指定 u 或 U 和 ll 或 LL

- 可以使用单引号作为数字分隔符（例如，1'000'000）

- 整数字面量示例：

```
42
1'000'000'000'000'000ULL
0xdeadU
```

- 整数字面量始终为非负数；例如，-1 是应用了取反运算的整数字面量 1

| 后缀 | 十进制字面量 | 非十进制字面量 |
| :--- | :--- | :--- |
| 无 | int<br>long int<br>long long int | int<br>unsigned int<br>long int<br>unsigned long int<br>long long int<br>unsigned long long int |
| u 或 U | unsigned int<br>unsigned long int<br>unsigned long long int | unsigned int<br>unsigned long int<br>unsigned long long int |
| l 或 L | long int<br>long long int | long int<br>unsigned long int<br>long long int<br>unsigned long long int |
| 同时指定 u 或 U<br>和 l 或 L | unsigned long int<br>unsigned long long int | unsigned long int<br>unsigned long long int |
| ll 或 LL | long long int | long long int<br>unsigned long long int |
| 同时指定 u 或 U<br>和 ll 或 LL | unsigned long long int | unsigned long long int |

- 字面量的类型由后缀（或没有后缀）指示，如下所示：

| 后缀 | 类型 |
|---|---|
| 无 | double |
| f 或 F | float |
| l 或 L | long double |

- 双精度浮点数字面量示例：

```
1.414
1.25e-8
```

- 单精度浮点数字面量示例：

```
1.414f
1.25e-8f
```

- 长双精度浮点数字面量示例：

```
1.5L
1.25e-20L
```

- 浮点数字面量始终为非负数；例如，-1.0 是应用了取反运算符的字面量 1.0

## 十六进制浮点数字面量的一般形式

- 1. 前缀 0x 或 0X
- 2. 数字的整数部分的十六进制数字（如果小数点后至少有一个数字，则可选）
- 3. 句点字符（即，小数点）
- 4. 数字的小数部分的十六进制数字（如果小数点前至少有一个数字，则可选）
- 5. p 字符（用于指定随后的指数）
- 6. 一个或多个十进制数字作为十六进制指数
- 7. 可选浮点数字面量后缀（例如，f 或 l）

### 十六进制浮点数字面量示例：

| 字面量 | 类型 | 值（十进制） |
|---|---|---|
| `0x.8p0` | `double` | 0.5 |
| `0x10.cp0` | `double` | 16.75 |
| `0x.8p0f` | `float` | 0.5 |
| `0xf.fp0f` | `float` | 15.9375 |
| `0x1p10L` | `long double` | 1024 |

## 布尔和指针字面量

- 布尔字面量：
  - true
  - false
- 指针字面量：
  - nullptr

## 声明和定义

- **声明** 为类型、对象（即，变量）或函数引入标识符（不一定提供有关标识符的完整信息）
  - 对于对象，指定类型（对象的类型）
  - 对于函数，指定参数的数量、每个参数的类型以及返回值的类型（如果未自动推断）
- 每个标识符在被使用（即，被引用）之前必须声明
- **定义** 提供有关标识符的完整信息，并导致与标识符关联的实体（如果有）被创建
  - 对于类型，提供有关类型的完整详细信息
  - 对于对象，为对象分配存储并创建对象
  - 对于函数，提供函数体的代码
- 对于对象，在大多数（但不是全部）上下文中，声明对象也会定义它
- 可以多次声明标识符，但只能定义一次
- 上述术语经常被滥用，“声明”和“定义”被互换使用

```
int count; // declare and define count
```

```
extern double alpha; // (only) declare alpha
```

```
void func() { // declare and define func
    int n; // declare and define n
    double x = 1.0; // declare and define x
    // ...
}
```

```
bool isOdd(int); // declare isOdd
```

```
bool isOdd(int x); // declare isOdd (x ignored)
```

```
bool isOdd(int x) { // declare and define isOdd
    return x % 2;
}
```

```
struct Thing; // declare Thing
```

```
struct Vector2 { // declare and define Vector2
    double x;
    double y;
};
```

- 变量声明（又称对象声明）引入命名对象的标识符并指定对象的类型
- 变量定义（又称对象定义）提供变量声明中包含的所有信息，并且还会导致对象被创建（例如，为对象分配存储）
- 示例：

```cpp
int count;
// declare and define count
double alpha;
// declare and define alpha
extern double gamma;
// declare (but do not define) gamma
```

*数组* 是一个或多个*相同*类型的对象的集合，这些对象在内存中*连续*存储

数组中的每个元素由（唯一）整数索引标识，索引从*零*开始

数组由 [] 表示

- 示例：
  ```cpp
  double x[10]; // array of 10 doubles
  int data[512][512]; // 512 by 512 array of ints
  ```

- 数组元素使用下标运算符 [] 访问

- 示例：
  ```cpp
  int x[10];
  // elements of arrays are x[0], x[1], ..., x[9]
  ```

- 通常更倾向于使用用户定义类型来表示数组，而不是使用数组类型

- 例如，*std::array* 和 *std::vector* 类型（稍后讨论）相对于数组类型具有众多实际优势

### 代码

```
**int** a[4] = {1, 2, 3, 4};
```

### 假设（针对某个完全虚构的 C++ 语言实现）：

- **sizeof(int)** 是 4
- **数组 a** 从地址 1000 开始

### 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 1 | a[0] |
| 1004 | 2 | a[1] |
| 1008 | 3 | a[2] |
| 1012 | 4 | a[3] |

- 指针是其值为内存中存储另一个对象的地址的对象
- 类型 T 的对象的指针表示为 T*
- 空指针是不引用任何有效内存位置的特殊指针值
- 空指针值由 nullptr 关键字提供
- 访问指针所指向的对象称为解引用
- 解引用指针通过间接运算符（即，“*”）执行
- 如果 p 是指针，*p 是指针所指向的对象
- 如果 x 是类型 T 的对象，&x 是（通常）对象的地址，其类型为 T*
- 示例：

```
char c;
char* cp = nullptr; // cp is pointer to char
char* cp2 = &c; // cp2 is pointer to char
```



## code:

```
int i = 42;
int* p = &i;
assert(*p == 42);
```

## assumptions (for some completely fictitious C++ language implementation):

- `sizeof(int) is 4`
- `sizeof(int*) is 4`
- `&i is ((int*) 1000)`
- `&p is ((int*) 1004)`

## memory layout:

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 42 | i |
| 1004 | 1000 | p |

## References

- 引用是对*已存在*对象的别名（即昵称）
- 引用有两种：
  - 左值引用
  - 右值引用
- 类型为 T 的对象的左值引用表示为 T&
- 类型为 T 的对象的右值引用表示为 T&&
- 初始化引用称为*引用绑定*
- 左值引用和右值引用在绑定属性上有所不同（即，引用可以绑定到什么样的对象）
- 在大多数情况下，通常需要左值引用
- 右值引用用于移动构造函数和移动赋值运算符的上下文中（稍后讨论）
- 示例：

```
int x;
int& y = x; // y is lvalue reference to int
int&& tmp = 3; // tmp is rvalue reference to int
```

## code:

```
int i = 42;
int& j = i;
assert(j == 42);
```

## assumptions (for some completely fictitious C++ language implementation):

- sizeof(int) is 4
- &i is ((int*)1000)

## memory layout:

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 42 | i, j |

- 引用和指针相似，因为两者都可以用来引用其他实体（例如，对象或函数）
- 引用和指针之间有两个关键区别：
  - 1. 引用必须引用某个东西，而指针可以有空值（nullptr）
  - 2. 引用不能重新绑定，而指针可以更改为指向不同的实体
- 引用的语法比指针更简洁，因为指针在每次使用时都必须解引用（解引用操作往往会使代码杂乱）
- 使用指针通常意味着需要内存管理（即，内存分配、释放等），如果操作不当，内存管理可能会引入各种各样的错误
- 在代码中经常面临使用指针还是引用的抉择
- 通常建议优先使用引用而非指针，除非有充分理由这样做，例如：
  - [ ] 必须能够处理引用无对象的情况
  - [ ] 必须能够更改被引用的实体

## Unscoped Enumerations

- 枚举类型提供了一种描述值范围的方法，这些值由名为枚举常量的命名常量表示
- 枚举类型的对象可以取枚举常量中的任何一个作为值
- 枚举常量的值由某种整型表示
- 枚举常量可以被赋予特定值（可能是负数）
- 如果枚举常量未赋予特定值，则如果它是枚举中的第一个枚举常量，值默认为零；否则为前一个枚举常量的值加一
- 示例：

```
enum Suit {
 Clubs, Diamonds, Hearts, Spades
};
 Suit suit = Clubs;
```

- 示例：

```
enum Suit {
 Clubs = 1, Diamonds = 2, Hearts = 4, Spades = 8
};
```

## Scoped Enumerations

- 作用域枚举类似于未作用域枚举，但有以下区别：
  - 所有枚举常量都放在枚举本身的作用域中
  - 用于保存枚举常量值的整型可以显式指定
  - 涉及作用域枚举的转换更严格（即，更类型安全）
- 在 enum 关键字后添加 class 或 struct 使枚举成为作用域枚举
- 作用域解析运算符（即，“::”）用于访问枚举常量
- 可能应该优先使用作用域枚举而非未作用域枚举
- 示例：

```
enum struct Season {
    spring, summer, fall, winter
};

enum struct Suit : unsigned char {
    clubs, diamonds, hearts, spades
};

Season season = Season::summer;
Suit suit = Suit::spades;
```

typedef 关键字用于为现有类型创建别名

示例：

```
typedef long long BigInt;
BigInt i; // i has type long long
typedef char* CharPtr;
CharPtr p; // p has type char*
```

- using 语句可以用于为现有类型创建别名
- 可能更倾向于使用 using 语句而非 typedef
- 示例：

```
using BigInt = long long;
BigInt i; // i has type long long

using CharPtr = char*;
CharPtr p; // p has type char*
```

- 翻译单元：C++ 中的基本编译单位（即，单个源代码文件加上其直接和间接包含的所有头文件）
- extern 关键字用于在单独的翻译单元中声明对象/函数
- 示例：

```
extern int evil_global_variable;
// declaration only
// actual definition in another file
```

- const 限定符指定对象具有*常量*值（即，不能更改）
- 应用于对象本身的限定符称为*顶层*
- 以下定义 x 为值为 42 且不可修改的 **int**：
- const int x = 42;

- 示例:
```cpp
const int x = 42;
x = 13; // ERROR: x is const
const int& x1 = x; // OK
const int* p1 = &x; // OK
int& x2 = x; // ERROR: x const, x2 not const
int* p2 = &x; // ERROR: x const, *p2 not const
```

- 示例:
```cpp
int x = 0;
const int& y = x;
x = 42; // OK
// y also changed to 42 since y refers to x
// y cannot be used to change x, however
// i.e., the following would cause compile error:
// y = 24; // ERROR: y is const
```

```
// with types that are not pointer or reference types, const
// can only be applied to object itself (i.e., top level)
// object itself may be const or non-const

int i = 0; // non-const int object
const int ci = 0; // const int object

i = 42; // OK: can modify non-const object
ci = 42; // ERROR: cannot modify const object

i = ci; // OK: can modify non-const object
ci = i; // ERROR: cannot modify const object
```

- 每个指针都关联两个对象：指针本身和被指对象（即，指针指向的对象）
- const 限定符可以应用于指针（即，顶层限定符）和被指对象中的每一个

```
int i = 42; // pointee
// p is pointer to int i
// for example:
// int* p = &i;
// const int* p = &i;
// int* const p = &i;
// const int* const p = &i;
```

![](img/da2ec4e77cea642206efbf3f8d9a5caf_112_0.png)

```
// with pointer types, const can be applied to each of:
// pointer and pointee
// pointer itself may be const or non-const (top-level)
// pointee may be const or non-const

int i = 0;
int j = 0;

int* pi = &i; // non-const pointer to a non-const int
pi = &j; // OK: can modify non-const pointer
*pi = 42; // OK: can modify non-const pointee

const int* pci = &i; // non-const pointer to a const int
// equivalently: int const* pci = &i;
pci = &j; // OK: can modify non-const pointer
*pci = 42; // ERROR: cannot modify const pointee

int* const cpi = &i; // const pointer to a non-const int
cpi = &j; // ERROR: cannot modify const pointer
*cpi = 42; // OK: can modify non-const pointee

const int* const cpci = &i; // const pointer to a const int
// equivalently: int const* const cpci = &i;
cpci = &j; // ERROR: cannot modify const pointer
*cpci = 42; // ERROR: cannot modify const pointee

pci = pi; // OK: adds const to pointee
pi = pci; // ERROR: discards const from pointee
```

- 引用是指对象的名称（即，被引用对象）
- 原则上，**const** 限定符可以应用于引用本身（即，顶层限定符）或被引用对象
- 由于引用不能重新绑定，引用本身实际上始终是常量
- 出于这个原因，为引用类型显式应用 **const** 作为顶层限定符没有意义，语言不允许这样做
- **const** 限定符只能应用于被引用对象

## Example: const Qualifier and Reference Types

```
// with reference types, const can only be applied to referee
// reference itself cannot be rebound (i.e., is constant)
// referee may be const or non-const
```

```
int i = 0; const int ci = 0;
int i1 = 0; const int ci1 = 0;
```

```
// reference to non-const int
int& ri = i;
ri = ci; // OK: can modify non-const referee
int& ri = i1; // ERROR: cannot redefine/rebind reference
```

```
// reference to const int
const int& rci = ci;
rci = i; // ERROR: cannot modify const referee
const int& rci = ci1;
// ERROR: cannot redefine/rebind reference
```

```
// ERROR: reference itself cannot be const qualified
int& const cri = i; // ERROR: invalid const qualifier
```

```
// ERROR: reference itself cannot be const qualified
const int& const crci = ci; // ERROR: invalid const qualifier
// also: int const& const crci = ci; // ERROR
```

```
const int& r1 = ci; // OK: adds const to referee
int& r2 = ci; // ERROR: discards const from referee
```





## const 限定符和指向指针的类型

- 对于给定类型 T，不能隐式地将 T** 转换为 const T**
- 虽然这种转换乍一看没问题，但实际上会为修改 const 对象创建后门
- 不过，可以隐式地将 T** 转换为 const T* const*
- 例如，如下所示的代码如果 T** 到 const T** 是有效转换，则可用于修改 const 对象：

```cpp
const int i = 42;
int* p;
const int** q = &p;
// Fortunately, this line is not valid code.
// ERROR: cannot convert int** to const int**
*q = &i;
// Change p (to which q points) to point to i.
// OK: *q is not const (only **q is const)
*p = 0;
// Set i (to which p points) to 0.
// OK: *p is not const
// This line would change i, which is const.
```

## 内联变量

- 内联变量：可以在多个翻译单元中定义的变量，只要所有定义都相同即可
- 通过让链接器简单选择一个相同定义并丢弃其他定义（如果存在多个），从而避免多重定义的潜在问题
- 可以在变量声明中包含 **内联** 限定符来请求将变量设为内联
- 内联变量必须具有静态存储持续时间（例如，静态类成员或命名空间作用域变量）
- 内联变量通常用于允许将变量定义放在头文件中而不会有多重定义的危险
- 内联变量在所有翻译单元中具有相同的地址

### 内联变量：示例

inline_variable_1_1.hpp

```
1 inline int magic = 42;
```

main.cpp

```
1 #include <iostream>
2 #include "inline_variable_1_1.hpp"
3 int main() {
4     std::cout << magic << "\n";
5 }
```

other.cpp

```
1 #include "inline_variable_1_1.hpp"
2 void func() {/* ... */}
```

## 第 2.3.3 节

### 运算符和表达式

### 算术运算符

| 运算符名称 | 语法 |
| :--- | :--- |
| 加法 | a + b |
| 减法 | a - b |
| 一元正号 | +a |
| 一元负号 | -a |
| 乘法 | a * b |
| 除法 | a / b |
| 取模（即余数） | a % b |
| 前递增 | ++a |
| 后递增 | a++ |
| 前递减 | --a |
| 后递减 | a-- |

### 位运算符

| 运算符名称 | 语法 |
| :--- | :--- |
| 按位非 | ~a |
| 按位与 | a & b |
| 按位或 | a \| b |
| 按位异或 | a ^ b |
| 算术左移 | a << b |
| 算术右移 | a >> b |

### 赋值和复合赋值运算符

| 运算符名称 | 语法 |
| :--- | :--- |
| 赋值 | a = b |
| 加法赋值 | a += b |
| 减法赋值 | a -= b |
| 乘法赋值 | a *= b |
| 除法赋值 | a /= b |
| 取模赋值 | a %= b |
| 按位与赋值 | a &= b |
| 按位或赋值 | a |= b |
| 按位异或赋值 | a ^= b |
| 算术左移赋值 | a <<= b |
| 算术右移赋值 | a >>= b |

### 逻辑/关系运算符

| 运算符名称 | 语法 |
| --- | --- |
| 相等 | a == b |
| 不相等 | a != b |
| 大于 | a > b |
| 小于 | a < b |
| 大于或等于 | a >= b |
| 小于或等于 | a <= b |
| 逻辑非 | !a |
| 逻辑与 | a && b |
| 逻辑或 | a \|\| b |

### 成员和指针运算符

| 运算符名称 | 语法 |
| --- | --- |
| 数组下标 | a [b] |
| 间接寻址 | *a |
| 取地址 | &a |
| 成员选择 | a.b |
| 成员选择 | a->b |
| 成员选择 | a.*b |
| 成员选择 | a->*b |

### 其他运算符

| 运算符名称 | 语法 |
| :--- | :--- |
| 函数调用 | a (...) |
| 逗号 | a, b |
| 三元条件 | a ? b : c |
| 作用域解析 | a::b |
| sizeof | sizeof(a) |
| 参数包 sizeof | sizeof...(a) |
| alignof | alignof(T) |
| 分配存储 | new T |
| 分配存储（数组） | new T[a] |
| 释放存储 | delete a |
| 释放存储（数组） | delete[] a |

### 其他运算符（续）

| 运算符名称 | 语法 |
| :--- | :--- |
| 类型 ID | typeid(a) |
| 类型转换 | (T) a |
| 常量转换 | **const_cast**<T> (a) |
| 静态转换 | **static_cast**<T> (a) |
| 动态转换 | **dynamic_cast**<T> (a) |
| 重解释转换 | **reinterpret_cast**<T> (a) |
| 抛出 | **throw** a |
| 不抛异常 | **noexcept** (e) |

| 优先级 | 运算符 | 名称 | 结合性 |
|---|---|---|---|
| 1 | :: | 作用域解析 | 无 |
| 2 | .<br>-><br>[]<br>()<br>++<br>-- | 成员选择（对象）<br>成员选择（指针）<br>下标运算<br>函数调用<br>后置递增<br>后置递减 | 从左到右 |

| 优先级 | 运算符 | 名称 | 结合性 |
| --- | --- | --- | --- |
| 3 | sizeof | 对象/类型的大小 | 从右到左 |
| | ++ | 前置递增 | |
| | -- | 前置递减 | |
| | ~ | 按位非 | |
| | ! | 逻辑非 | |
| | - | 一元负号 | |
| | + | 一元正号 | |
| | & | 取地址 | |
| | * | 间接寻址 | |
| | new | 分配存储 | |
| | new[] | 分配存储（数组） | |
| | delete | 释放存储 | |
| | delete[] | 释放存储（数组） | |
| | () | 强制类型转换 | |

| 优先级 | 运算符 | 名称 | 结合性 |
|---|---|---|---|
| 4 | .*<br>->* | 成员选择（对象）<br>成员选择（指针） | 从左到右 |
| 5 | *<br>/<br>% | 乘法<br>除法<br>取模 | 从左到右 |
| 6 | +<br>- | 加法<br>减法 | 从左到右 |
| 7 | <<<br>>> | 左移<br>右移 | 从左到右 |
| 8 | &lt; <br> &lt;= <br> &gt; <br> &gt;= | 小于<br>小于或等于<br>大于<br>大于或等于 | 从左到右 |
| 9 | ==<br>!= | 相等<br>不相等 | 从左到右 |

| 优先级 | 运算符 | 名称 | 结合性 |
| :--- | :--- | :--- | :--- |
| 10 | & | 按位与 | 从左到右 |
| 11 | ^ | 按位异或 | 从左到右 |
| 12 | \| | 按位或 | 从左到右 |
| 13 | && | 逻辑与 | 从左到右 |
| 14 | \|\| | 逻辑或 | 从左到右 |
| 15 | ? : | 三元条件 | 从右到左 |

### 运算符优先级（续 4）

| 优先级 | 运算符 | 名称 | 结合性 |
| :--- | :--- | :--- | :--- |
| 16 | = | 赋值 | 从右到左 |
| | *= | 乘法赋值 | |
| | /= | 除法赋值 | |
| | %= | 取模赋值 | |
| | += | 加法赋值 | |
| | -= | 减法赋值 | |
| | <<= | 左移赋值 | |
| | >>= | 右移赋值 | |
| | &= | 按位与赋值 | |
| | |= | 按位或赋值 | |
| | ^= | 按位异或赋值 | |
| 17 | throw | 抛出异常 | 从右到左 |
| 18 | , | 逗号 | 从左到右 |

### 替代标记

| 替代标记 | 主要标记 |
|---|---|
| `and` | `&&` |
| `bitor` | \| |
| `or` | \|\| |
| `xor` | `^` |
| `compl` | `~` |
| `bitand` | `&` |
| `and_eq` | `&=` |
| `or_eq` | `\|=` |
| `xor_eq` | `^=` |
| `not` | `!` |
| `not_eq` | `!=` |

- 以上替代标记最好避免使用，因为它们会导致代码更冗长





## Expressions

- 表达式是运算符和操作数的序列，用于指定计算。
- 表达式有一个类型，如果类型不是 void，则有一个值。
- 常量表达式是可以在编译时求值的表达式（例如，1 + 1）。
- 示例：

```cpp
int x = 0;
int y = 0;
int* p = &x;
double d = 0.0;
// Evaluate some
// expressions here.
```

| Expression | Type | Value |
| :--- | :--- | :--- |
| x | int | 0 |
| y = x | int & | 对 y 的引用 |
| x + 1 | int | 1 |
| x * x + 2 * x | int | 0 |
| y = x * x | int & | 对 y 的引用 |
| x == 42 | bool | false |
| *p | int & | 对 x 的引用 |
| p == &x | bool | true |
| x > 2 * y | bool | false |
| std::sin(d) | double | 0.0 |

| Expression | Fully-Parenthesized Expression |
| --- | --- |
| `a + b + c` | `((a + b) + c)` |
| `a = b = c` | `(a = (b = c))` |
| `c = a + b` | `(c = (a + b))` |
| `d = a && !b || c` | `(d = ((a && (!b)) || c))` |
| `++*p++` | `(++(*(p++)))` |
| `a | ~b & c ^ d` | `(a | (((~b) & c) ^ d))` |
| `a[0]++ + a[1]++` | `(((a[0])++) + ((a[1])++))` |
| `a + b * c / d % -g` | `(a + (((b * c) / d) % (-g)))` |
| `++p[i]` | `(++(p[i]))` |
| `--*++p` | `(--(*(++p)))` |
| `a += b += c += d` | `(a += (b += (c += d)))` |
| `z = a == b ? ++c : --d` | `(z = ((a == b) ? (++c) : (--d)))` |

- 逻辑与运算符（即 &&）：
  - 从左到右结合
  - 如果两个操作数都为真，则结果为真，否则为假
  - 如果第一个操作数为假，则 *不求值* 第二个操作数（针对内置逻辑与运算符的情况）

- 逻辑或运算符（即 ||）：
  - 从左到右结合
  - 如果任一操作数为真，则结果为真，否则为假
  - 如果第一个操作数为真，则 *不求值* 第二个操作数（针对内置逻辑或运算符的情况）

- 示例：

```cpp
int x = 0;
bool b = (x == 0 || ++x == 1);
// b equals true; x equals 0
b = (x != 0 && ++x == 1);
// b equals false; x equals 0
```

- 上述行为称为短路求值

## The static_assert Statement

- `static_assert` 允许在编译时测试布尔条件
- 用于测试代码的合理性或测试代码所做假设的有效性
- `static_assert` 有两个参数：
  - 1 布尔常量表达式（要测试的条件）
  - 2 字符串字面量，用于在布尔表达式不为真时打印的错误消息
- 第二个参数是可选的
- 静态断言失败会导致编译错误
- 示例：

```cpp
static_assert(sizeof(int) >= 4, "int is too small");
static_assert(1 + 1 == 2, "compiler is buggy");
```

- `sizeof` 运算符用于查询对象或对象类型的大小（即所需的存储量）
- 对于对象类型 T，`sizeof(T)` 以字节为单位返回 T 的大小（例如，`sizeof(int)`、`sizeof(int[10])`）
- 对于表达式 e，`sizeof e` 以字节为单位返回保存 e 结果所需的对象大小（例如，`sizeof(&x)`，其中 x 是某个对象）
- `sizeof(char)`、`sizeof(signed char)` 和 `sizeof(unsigned char)` 保证为 1
- 字节至少为 8 位（通常正好为 8 位，除非在更异域的平台上）

- 对象类型可以对该类型对象的起始地址有限制，称为对齐要求
- 对于给定的对象类型 T，类型 T 对象的起始地址必须是 N 字节的整数倍，其中整数 N 称为类型的对齐
- 对齐为 1 对应于没有对齐限制（因为对象的起始地址可以是内存中的任何地址）
- 对齐为 2 限制对象的起始地址必须是偶数（即 2 的整数倍）
- 出于效率原因和由于硬件施加的限制，特定类型的对齐可能大于 1
- `alignof` 运算符用于查询类型的对齐
- 对于对象类型 T，`alignof(T)` 返回用于此类型对象的对齐
- `alignof(char)`、`alignof(signed char)` 和 `alignof(unsigned char)` 保证为 1
- 大小大于 1 的基本类型通常具有大于 1 的对齐

- 声明变量时，可以使用 alignas 说明符指定其在内存中的对齐

- 示例：

```cpp
alignas(4096) static char x[8192];
static_assert(alignof(x) == 4096);
// x is aligned on 4096-byte boundary
alignas(double) float f;
static_assert(alignof(f) == alignof(double));
// f has same alignment as double
```

- constexpr 限定符表示对象具有常量表达式的值（即可以在编译时求值）
- constexpr 意味着 const（但反之不一定成立）
- 以下定义 x 为类型为 const int、值为 42 的常量表达式：
  constexpr int x = 42;

- 示例：

```cpp
constexpr int x = 42;
int y = 1;
x = 0; // ERROR: x is const
const int& x1 = x; // OK
const int* p1 = &x; // OK
int& x2 = x; // ERROR: x const, x2 not const
int* p2 = &x; // ERROR: x const, *p2 not const
int a1[x]; // OK: x is constexpr
int a2[y]; // ERROR: y is not constexpr
```

## Section 2.3.4

### 控制流构造：选择和循环

- 允许条件执行代码

- 语法形式为：

```
if (expression)
statement1
else
statement2
```

- 如果表达式 expression 为真，则执行语句 statement1；否则，执行语句 statement2

- 可以省略 else 子句，从而得到更简单的形式：

```
if (expression)
statement1
```

- 可以使用类似下面的构造来基于多个条件进行条件执行：

```
if (expression1)
statement1
else if (expression2)
statement2
...
else
statementn
```

- 在 if 的分支中包含多个语句时，必须使用花括号将语句分组为单个语句

```
if (expression) {
    statement1,1
    statement1,2
    statement1,3
    ...
} else {
    statement2,1
    statement2,2
    statement2,3
    ...
}
```

- 即使不需要，也建议始终包含花括号，因为这可以避免以后在 if 分支中添加更多语句时忘记添加括号而导致的潜在错误

- if 语句可以包含初始化器：

```cpp
if (initializer; expression)
    statement1;
else
    statement2;
```

- 上述构造等价于：

```cpp
{
    initializer;
    if (expression)
        statement1;
    else
        statement2;
}
```

- 如果 if 语句中的条件是常量表达式，可以在 **if** 关键字后添加 **constexpr** 关键字，从而产生所谓的 **constexpr**-if 语句
- **constexpr**-if 语句在编译时求值，未选中的 if 语句分支会被丢弃

### 带 else 子句的示例：

```cpp
int x = someValue;
if (x % 2 == 0) {
  std::cout << "x is even\n";
} else {
  std::cout << "x is odd\n";
}
```

### 不带 else 子句的示例：

```cpp
int x = someValue;
if (x % 2 == 0) {
  std::cout << "x is divisible by 2\n";
}
```

### 测试多个条件的示例：

```cpp
int x = someValue;
if (x > 0) {
  std::cout << "x is positive\n";
} else if (x < 0) {
  std::cout << "x is negative\n";
} else {
  std::cout << "x is zero\n";
}
```

### 带初始化器的示例：

```cpp
int execute_command();
if (int ret = execute_command(); ret == 0) {
    std::cout << "command successful\n";
} else {
    std::cout << "command failed with status " <<
        ret << '\n';
}
```

### constexpr-if 语句示例：

```cpp
constexpr int x = 10;
if constexpr (x < 0) {
    std::cout << "negative\n";
} else if constexpr(x > 0) {
    std::cout << "positive\n";
} else {
    std::cout << "zero\n";
}
```

## The switch Statement

### switch 语句

- 允许基于整数/枚举值的条件执行代码

- 语法形式为：

```
switch (expression) {
  case const_expr1:
    statements1
  case const_expr2:
    statements2
  ...
  case const_exprn:
    statementsn
  default:
    statements
}
```

- expression 是整数或枚举类型的表达式，或可隐式转换为该类型的表达式；const_expr_i 是转换/提升后与 expression 类型相同的常量表达式
- 如果 expression 等于 const_expr_i，则跳转到 statements_i 的开头；如果 expression 对于任何 i 都不等于 const_expr_i，则跳转到 statements 的开头
- 然后，继续执行语句，直到遇到 break 语句





- switch 语句也可以包含初始化器：

  ```
  switch (initializer; expression)
      statement
  ```

- 上述结构等价于：

  ```
  {
      initializer;
      switch (expression)
          statement
  }
  ```

## 无初始化器的示例：

```
int x = someValue;
switch (x) {
case 0:
// Note that there is no break here.
case 1:
std::cout << "x is 0 or 1\n";
break;
case 2:
std::cout << "x is 2\n";
break;
default:
std::cout << "x is not 0, 1, or 2\n";
break;
}
```

## 带初始化器的示例：

```
int get_value();
switch (int x = get_value(); x) {
case 0:
case 1:
    std::cout << "x is 0 or 1\n";
    break;
case 2:
    std::cout << "x is 2\n";
    break;
default:
    std::cout << "x is not 0, 1, or 2\n";
    break;
}
```

- 循环结构

- 语法形式为：

  ```
  while (expression)
  statement
  ```

- 如果表达式为真，则执行语句；此过程重复，直到表达式变为假

- 为了在循环体中执行多条语句，必须使用花括号将多条语句分组为单条语句

  ```
  while (expression) {
  statement1
  statement2
  statement3
  ...
  }
  ```

- 建议始终使用花括号，即使循环体只包含一条语句

## while 语句：示例

```
// print hello 10 times
int n = 10;
while (n > 0) {
    std::cout << "hello\n";
    --n;
}
```

```
// loop forever, printing hello
while (true) {
    std::cout << "hello\n";
}
```

## for 语句

- 循环结构

- 具有以下语法：

  ```
  for (statement1; expression; statement2)
  statement3
  ```

- 首先执行语句1；然后，当表达式为真时，执行语句3，随后执行语句2

- 语句1 和 语句2 可以省略；如果省略，表达式视为真

- 要在循环体中包含多条语句，必须使用花括号将多条语句分组为单条语句；建议始终使用花括号，即使循环体只包含一条语句：

  ```
  for (statement1; expression; statement2) {
  statement3,1
  statement3,2
  ...
  }
  ```

- 在语句1 中声明的任何对象在 for 循环结束后立即超出作用域

- 考虑 for 循环：

  ```
  for (statement1; expression; statement2)
  statement3
  ```

- 上述 for 循环可以等价地用 while 循环表示如下（continue 语句的行为除外，将在后面讨论）：

  ```
  {
    statement1;
    while (expression) {
      statement3
      statement2;
    }
  }
  ```

## 循环体中包含单条语句的示例：

```cpp
// Print the integers from 0 to 9 inclusive.
for (int i = 0; i < 10; ++i)
    std::cout << i << '\n';
```

## 循环体中包含多条语句的示例：

```cpp
int values[10];
// ...
int sum = 0;
for (int i = 0; i < 10; ++i) {
    // Stop if value is negative.
    if (values[i] < 0) {
        break;
    }
    sum += values[i];
}
```

## 关于作用域规则假设错误的示例：

```cpp
for (int i = 0; i < 10; ++i) {
    std::cout << i << '\n';
}
++i; // ERROR: i no longer exists
```

- 用于遍历范围中元素的 for 循环变体

- 示例：

```
int array[4] = {1, 2, 3, 4};
// Triple the value of each element in the array.
for (auto&& x : array) {
    x *= 3;
}
```

- 基于范围的 for 循环很好，因为它清楚地表达了程序员的意图（即，遍历集合中的每个元素）

## do 语句

- 循环结构

- 具有以下一般语法：

```
do
    statement
while (expression);
```

- 执行语句；
- 然后，求值表达式；
- 如果表达式为真，则整个过程从头开始重复

- 要在循环体中执行多条语句，必须使用花括号将多条语句分组为单条语句

```
do {
    statement1
    statement2
    ...
} while (expression);
```

- 建议始终使用花括号，即使循环体只包含一条语句

- 循环体中包含单条语句的示例：

```
// delay by looping 10000 times
int n = 0;
do
    ++n;
while (n < 10000);
```

- 循环体中包含多条语句的示例：

```
// print integers from 0 to 9 inclusive
int n = 0;
do {
    std::cout << n << '\n';
    ++n;
} while (n < 10);
```

- break 语句会立即终止封闭的循环或 switch

- 示例：

```
// Read integers from standard input until an
// error or end-of-file is encountered or a
// negative integer is read.
int x;
while (std::cin >> x) {
if (x < 0) {
break;
}
std::cout << x << '\n';
}
```

## continue 语句

- continue 语句会立即开始封闭循环的下一次迭代

- 示例：

```
int values[10];
...
// Print the nonzero elements of the array.
for (int i = 0; i < 10; ++i) {
    if (values[i] == 0) {
        // Skip over zero elements.
        continue;
    }
// Print the (nonzero) element.
    std::cout << values[i] << '\n';
}
```

## goto 语句

- goto 语句将控制权转移到由标签指定的另一条语句

- 通常应尽量*避免使用 goto 语句*

- 编写良好的代码很少有正当理由使用 **goto 语句**

- 示例：

```
int i = 0;
loop: // label for goto statement
do {
    if (i == 3) {
        ++i;
        goto loop;
    }
    std::cout << i << '\n';
    ++i;
} while (i < 10);
```

- 使用 **goto** 有一些限制（例如，不能跳过与 **goto** 位于同一块中的初始化）

```
goto skip; // ERROR
int i = 0;
skip:
++i;
```

## 第 2.3.5 节

## 函数

- **实参**（又称 **实际参数**）：实参是由调用者提供给函数的值；出现在函数调用运算符的括号中

- **形参**（又称 **形式参数**）：形参是作为函数一部分声明的对象/引用，在进入函数时获取值；出现在函数定义/声明中

- 尽管术语滥用，但形参和实参常被互换使用

- **返回值**：从函数传回给调用者的结果

```cpp
int square(int i) { // i is parameter
    return i * i; // return value is i * i
}
```

```cpp
void compute() {
    int i = 3;
    int j = square(i); // i is argument
}
```

函数声明引入命名函数的标识符，并指定函数的以下属性：

- 参数个数
- 每个参数的类型
- 返回值的类型（如果未自动推断）

示例：

```
bool isOdd(int); // declare isOdd
bool isOdd(int x); // declare isOdd (x ignored)
```

函数定义提供函数声明中包含的所有信息，以及函数体的代码

示例：

```
bool isOdd(int x) { // declare and define isOdd
    return x % 2;
}
```

函数声明和定义最基本的语法是将返回类型放在开头（即，前置返回类型语法）

函数声明的基本语法：

```
_return_type function_name(parameter_declarations);
```

函数声明示例：

**int min(int, int);**
**double square(double);**

函数定义的基本语法：

```
_return_type function_name(parameter_declarations)
{
    statements
}
```

函数定义示例：

**int min(int x, int y) {return x < y ? x : y;}**
**double square(double x) {return x * x;}**

## 后置返回类型语法

- 使用后置返回类型语法时，返回类型位于参数声明之后，并使用 auto 作为通常放置返回类型的位置的占位符

- 函数声明的后置返回类型语法：

  ```
  auto function_name(parameter_declarations) -> return_type;
  ```

- 函数声明示例：

  ```
  auto min(int, int) -> int;
  auto square(double) -> double;
  ```

- 函数定义的后置返回类型语法：

  ```
  auto function_name(parameter_declarations) -> return_type
  {
  statements
  }
  ```

- 函数定义示例：

  ```
  auto min(int x, int y) -> int
  {return x < y ? x : y;}
  auto square(double x) -> double {return x * x;}
  ```





## return 语句

- `return` 语句用于退出函数，并将指定的返回值（如果有）传回给调用者
- 函数中的代码会执行直到到达 `return` 语句，或者执行到函数末尾
- 如果函数返回类型不是 `void`，`return` 语句接受单个参数，指示要返回的值
- 如果函数返回类型是 `void`，函数不返回任何值，`return` 语句要么不接受参数，要么接受类型为 `void` 的表达式
- 从函数末尾“掉出”相当于执行不带值的 `return` 语句
- 示例：

```cpp
double unit_step(double x) {
    if (x >= 0.0) {
        return 1.0; // exit with return value 1.0
    }
    return 0.0; // exit with return value 0.0
}
```

## 自动返回类型推导

- 使用前置和后置返回类型语法时，可以将返回类型指定为 auto
- 在这种情况下，函数的返回类型将自动推导
- 如果函数定义没有 return 语句，返回类型推导为 void
- 否则，返回类型推导为与 return 语句表达式中的类型匹配，或者如果 return 语句没有表达式，则为 void
- 如果有多个 return 语句，所有 return 表达式必须使用相同的类型
- 当使用返回类型推导时，函数定义必须可见才能调用函数（因为否则无法确定返回类型）
- 示例：

```cpp
auto square(double x) {
    return x * x;
    // x * x has type double
    // deduced return type is double
}
```

## main 函数

- 程序的入口点始终是名为 main 的函数
- 返回类型为 int
- 可以声明为不接受参数，或接受两个参数，如下所示（尽管实现也可能支持其他可能性）：

```cpp
int main();
int main(int argc, char* argv[]);
```

- 两个参数的变体允许从程序运行的环境中向程序传递任意数量的 C 风格字符串
- argc：提供给程序的 C 风格字符串的数量
- argv：指向 C 风格字符串的指针数组
- argv[0] 是程序被调用的名称
- argv[argc] 保证为 0（即空指针）
- argv[1], argv[2], ..., argv[argc - 1] 通常对应命令行选项

- 假设给 shell 以下命令行：
  program one two three

- main 函数将按以下方式调用：
  int argc = 4;
  char* argv[] = {
  "program", "one", "two", "three", 0
  };
  main(argc, argv);

- main 的返回值通常传回给操作系统
- 也可以使用函数 void exit(int) 终止程序，将整数返回值传回给操作系统
- main 中的 return 语句是可选的
- 如果控制到达 main 末尾而未遇到 return 语句，效果等同于执行 "return 0;"

- 对象的生存期是对象存在的一段时间（例如，块、函数、全局）

```cpp
int x;
void wasteTime()
{
    int j = 10000;
    while (j > 0) {
        --j;
    }
    for (int i = 0; i < 10000; ++i) {
    }
}
```

- 在上述示例中：x 具有全局作用域和生存期；j 具有函数作用域和生存期；i 具有块作用域和生存期

- 函数参数可以按值传递或按引用传递
- 按值传递：函数获得调用者对象的副本
- 按引用传递：函数获得调用者对象的引用
- 要按引用传递参数，请为参数使用引用类型
- 示例：

```cpp
void increment(int& x)
// x is passed by reference
{
    ++x;
}
```

```cpp
double square(double x)
// x is passed by value
{
    return x * x;
}
```

如果函数需要更改调用者中对象的值，必须按引用传递

例如：

```cpp
void increment(int& x)
// x refers to object in caller
{
    ++x;
}
```

如果传递给函数的对象复制开销大（例如，非常大的数据类型），按引用传递始终更快

例如：

```cpp
double compute(const std::vector<double>& x)
// x refers to object in caller
// object is not copied
{
    double result;
    // ... (initialize result with value computed from x)
    return result;
}
```

- 考虑代码：

```cpp
void increment(int x) {
    ++x;
}

void func() {
    int i = 0;
    increment(i); // i is not modified
    // i is still 0
}
```

- 当 func 调用 increment 时，参数传递将 func 中 i 的值复制到 increment 中的局部变量 x：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_174_0.png)

- 当 increment 中的代码执行时，局部变量 x 被递增（而不是 func 中的 i）：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_174_1.png)

- 考虑代码：

```cpp
void increment(int& x) {
    ++x;
}

void func() {
    int i = 0;
    increment(i); // i is incremented
    // i is now 1
}
```

- 当 func 调用 increment 时，increment 中的引用 x 绑定到 func 中的对象 i（即，x 成为 i 的别名）：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_175_0.png)

- 当 increment 中的代码执行时，x 被递增，它是 func 中 i 的别名：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_175_1.png)

- const 限定符可用于函数声明，以对函数不会修改的非局部对象做出承诺
- 对于指针类型的函数参数，被指向对象（即 pointee）的 const 属性极其重要
- 如果 pointee 是 const，函数承诺不更改 pointee；例如：
  int strlen(const char*); // get string length
- 对于引用类型的函数参数，被引用对象（即 referee）的 const 属性极其重要
- 如果 referee 是 const，函数承诺不更改 referee；例如：
  std::complex<double>
  square(const std::complex<double>&);
  // compute square of number
- 对被指向或被引用对象的 const 属性做出不当选择将导致根本错误的代码
- 如果函数永远不会修改与函数参数关联的 pointee/referee，参数类型应设为指向/引用 const 对象的指针/引用

## 字符串长度示例：不符合 const 正确性

```cpp
// ERROR: parameter type should be const char*
int string_length(char* s) {
    int n = 0;
    while (*s++ != '\0') {++n;}
    return n;
}

int main() {
    char buf[] = "Goodbye";
    const char* const m1 = "Hello";
    char* const m2 = &buf[0];
    int n1 = string_length(m1);
    // must copy argument m1 to parameter s:
    //     char* s = m1;
    // convert from const char* const to char*
    // ERROR: must discard const from pointee
    int n2 = string_length(m2);
    // must copy argument m2 to parameter s:
    //     char* s = m2;
    // convert from char* const to char*
    // OK: constness of pointee unchanged
}
```

```cpp
// OK: pointee is const
int string_length(const char* s) {
    int n = 0;
    while (*s++ != '\0') {++n;}
    return n;
}

int main() {
    char buf[] = "Goodbye";
    const char* const m1 = "Hello";
    char* const m2 = &buf[0];
    int n1 = string_length(m1);
    // must copy argument m1 to parameter s:
    //     const char* s = m1;
    // convert from const char* const to const char*
    // OK: constness of pointee unchanged
    int n2 = string_length(m2);
    // must copy argument m2 to parameter s:
    //     const char* s = m2;
    // convert from char* const to const char*
    // OK: can add const to pointee
}
```

```cpp
#include <complex>

using Complex = std::complex<long double>;
// ERROR: parameter type should be reference to const
Complex square(Complex& z) {
    return z * z;
}

int main() {
    const Complex c1(1.0, 2.0);
    Complex c2(1.0, 2.0);
    Complex r1 = square(c1);
    // must bind parameter z to argument c1
    // Complex& z = c1;
    // convert from const Complex to Complex&
    // ERROR: must discard const from referee
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    // Complex& z = c2;
    // convert from Complex to Complex&
    // OK: constness of referee unchanged
}
```





## 平方示例：const 正确性

```cpp
#include <complex>

using Complex = std::complex<long double>;

// OK: parameter type is reference to const
Complex square(const Complex& z) {
    return z * z;
}

int main() {
    const Complex c1(1.0, 2.0);
    Complex c2(1.0, 2.0);
    Complex r1 = square(c1);
    // must bind parameter z to argument c1
    //   const Complex& z = c1;
    //   convert from const Complex to const Complex&
    // OK: constness of referent not discarded
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    //   const Complex& z = c2;
    //   convert from Complex to const Complex&
    // OK: can add const to referent
}
```

## 函数类型和 const 限定符

```
// top-level qualifiers of parameter types are
// not part of function type and should be omitted
// from function declaration

// BAD: const not part of function type
// (nothing here to which const can refer)
bool is_even(const unsigned int);

// OK
bool is_odd(unsigned int);

// OK: parameter with top-level const qualifier
// is ok in function definition
bool is_even(const unsigned int x) {
    // cannot change x in function
    return x % 2 == 0;
}

// OK
bool is_odd(unsigned int x) {
    // x can be changed if desired
    return x % 2 != 0;
}
```

## 内联函数

- 从一般编程意义上讲，**内联函数**是指编译器将函数定义中的代码直接复制到调用函数的代码中，而不是在内存中创建单独的指令集

- 由于代码直接复制到调用函数中，无需将控制权转移到单独的代码段再返回给调用者，*消除了函数调用的性能开销*

- 内联通常用于*非常短的函数*（此时调用函数的开销相对于执行函数内部代码的开销较大）

- 可以通过在函数返回类型旁包含**inline**限定符来请求将函数设为内联（但编译器可能会忽略该请求）

- 内联函数必须在使用该函数的每个翻译单元中定义，且所有定义必须相同；这是一处定义规则的例外

- 示例：

```cpp
inline bool isEven(int x) {
    return x % 2 == 0;
}
```

## 函数的内联

- 对 isEven 函数的内联将代码片段 1 转换为代码片段 2

- 代码片段 1：

```cpp
inline bool isEven(int x) {
    return x % 2 == 0;
}

void myFunction() {
    int i = 3;
    bool result = isEven(i);
}
```

- 代码片段 2：

```cpp
void myFunction() {
    int i = 3;
    bool result = (i % 2 == 0);
}
```

- **constexpr**限定符表示函数的返回值是常量表达式（即，可以在编译时求值）*前提是函数的所有参数都是常量表达式*

- 如果所有参数都是常量表达式且返回值*用于常量表达式*，则 constexpr 函数必须在编译时求值

- constexpr 函数隐式为内联

- constexpr 函数能做的事情受到很大限制（例如，无外部状态，只能调用 constexpr 函数，变量必须初始化）

- 示例：

```cpp
constexpr int factorial(int n) {
    return n >= 2 ? (n * factorial(n - 1)) : 1;
}
```

```cpp
int u[factorial(5)];
// OK: factorial(5) is constant expression
```

```cpp
int x = 5;
int v[factorial(x)];
// ERROR: factorial(x) is not constant
// expression
```

## constexpr 函数示例：square

```cpp
#include <iostream>

constexpr double square(double x) {
    return x * x;
}

int main() {
    constexpr double a = square(2.0);
    // must be computed at compile time

    double b = square(0.5);
    // might be computed at compile time

    double t;
    if (!(std::cin >> t)) {
        return 1;
    }

    const double c = square(t);
    // must be computed at run time

    std::cout << a << ' ' << b << ' ' << c << '\n';
}
```

```cpp
#include <iostream>

constexpr double power_int_helper(double x, int n) {
    return (n > 0) ? x * power_int_helper(x, n - 1) : 1;
}

constexpr double power_int(double x, int n) {
    return (n < 0) ? power_int_helper(1.0 / x, -n) :
        power_int_helper(x, n);
}

int main() {
    constexpr double a = power_int(0.5, 8);
    // must be computed at compile time

    double b = power_int(0.5, 8);
    // might be computed at compile time

    double x;
    if (!(std::cin >> x)) {return 1;}
    const double c = power_int(x, 2);
    // must be computed at run time

    std::cout << a << ' ' << b << ' ' << c << '\n';
}
```

## constexpr 函数示例：power_int（迭代）

```cpp
#include <iostream>

constexpr double power_int(double x, int n) {
    double result = 1.0;
    if (n < 0) {
        x = 1.0 / x;
        n = -n;
    }
    while (--n >= 0) {
        result *= x;
    }
    return result;
}

int main() {
    constexpr double a = power_int(0.5, 8);
    // must be computed at compile time

    double b = power_int(0.5, 8);
    // might be computed at compile time

    double x;
    if (!(std::cin >> x)) {return 1;}
    const double c = power_int(x, 2);
    // must be computed at run time

    std::cout << a << ' ' << b << ' ' << c << '\n';
}
```

## 编译时计算与运行时计算

- constexpr 变量和 constexpr 函数提供了将计算从运行时移至编译时的机制

- 编译时计算的优势包括：

- 1 运行时无执行时间开销
- 2 可促进编译器优化（例如，如果条件始终为真/假，则消除条件分支）
- 3 可减小代码体积，因为仅用于编译时计算的代码无需包含在可执行文件中
- 4 可在编译时和链接时而非运行时发现错误
- 5 无需担心初始化顺序（这对 const 对象不一定成立）
- 6 无需考虑同步问题（例如，多个线程尝试初始化对象）

- 当涉及浮点数时，编译时和运行时计算可能产生不同结果，原因包括以下方面的差异：

  - 生效的舍入模式
  - 用于计算的处理器架构（在交叉编译时）

- **函数重载**：只要参数的数量/类型不同，多个函数可以具有相同的名称

- 示例：

```cpp
void print(int x) {
  std::cout << "int has value " << x << '\n';
}

void print(double x) {
  std::cout << "double has value " << x << '\n';
}

void demo() {
  int i = 5;
  double d = 1.414;
  print(i); // calls print(int)
  print(d); // calls print(double)
  print(42); // calls print(int)
  print(3.14); // calls print(double)
}
```

- 可以为函数参数指定默认值

- 示例：

```cpp
// Compute log base b of x.
double logarithm(double x, double b) {
    return std::log(x) / std::log(b);
}
```

```cpp
// Declaration of logarithm with a default argument.
double logarithm(double, double = 10.0);
```

```cpp
void demo() {
    double x =
        logarithm(100.0); // calls logarithm(100.0, 10.0)
    double y =
        logarithm(4.0, 2.0); // calls logarithm(4.0, 2.0)
}
```

## 参数匹配

- 调用给定函数名时，选择与实际参数最匹配的函数

- 考虑作用域内所有存在一组转换（使得函数可能被调用）的函数

- 最佳匹配是每个参数上最佳匹配的函数集合的交集

- 匹配尝试按以下顺序进行：

- 1 精确匹配，伴随零个或多个平凡转换（例如，T 到 T&，T& 到 T，添加 const 和/或 volatile）；在这些匹配中，不向指针/引用添加 const 和/或 volatile 的优于添加的

- 2 提升匹配（例如，int 到 long，float 到 double）

- 3 标准转换匹配（例如，float 到 int，double 到 int）

- 4 用户定义转换匹配

- 5 省略号匹配

- 如果最佳匹配集恰好包含一个元素，则该元素被选为要调用的函数

- 如果最佳匹配集为空或包含多个元素，则函数调用无效（因为要么未找到匹配，要么找到多个同样优秀的匹配）





```cpp
int max(int, int);
double max(double, double);
```

```cpp
int i, j, k;
double a, b, c;
```

```cpp
// ...
k = max(i, j);
// best match on first argument: max(int, int)
// best match on second argument: max(int, int)
// best match: max(int, int)
// OK: calls max(int, int)
```

```cpp
c = max(a, b);
// best match on first argument: max(double, double)
// best match on second argument: max(double, double)
// best match: max(double, double)
// OK: calls max(double, double)
```

```cpp
c = max(i, b);
// best match on first argument: max(int, int)
// best match on second argument: max(double, double)
// best match: empty set
// ERROR: ambiguous function call
```

## assert 宏

- assert 宏允许在运行时测试布尔条件
- 通常用于测试代码的合理性（例如，测试前置条件、后置条件或其他不变量）或测试代码所做假设的有效性
- 定义在头文件 `<cassert>` 中
- 宏接受单个参数：布尔表达式
- 如果断言失败，程序通过调用 `std::abort` 终止
- 如果在包含 `cassert` 头文件时定义了 `NDEBUG` 预处理器符号，则所有断言均被禁用（即不进行检查）
- 示例：

```cpp
#include <cassert>

double sqrt(double x) {
    assert(x >= 0);
    // ...
}
```

## 第 2.3.6 节

## 输入/输出 (I/O)

## 基本 I/O

- 相关声明等位于头文件 `iostream` 中
- `std::istream`: 可从中读取字符/数据的流（即输入流）
- `std::ostream`: 可向其中写入字符/数据的流（即输出流）
- `std::istream std::cin` 标准输入流
- `std::ostream std::cout` 标准输出流
- `std::ostream std::cerr` 标准错误流
- 在大多数环境中，上述三个流默认指向用户的终端
- 输出运算符（插入符）`<<`
- 输入运算符（提取符）`>>`
- 流可用作 `bool` 表达式；如果流未遇到任何错误则转换为 `true`，否则转换为 `false`（例如，读取无效数据或发生 I/O 错误时）

```cpp
#include <iostream>

int main() {
    std::cout << "Enter an integer: ";
    int x;
    std::cin >> x;
    if (std::cin) {
        std::cout << "The integer entered was "
            << x << ".\n";
    } else {
        std::cerr <<
            "End-of-file reached or I/O error.\n";
    }
}
```

- 操纵符提供了一种方式来控制写入流的数据值的格式化以及从流读取的数据值的解析
- 与操纵符相关的声明信息可在以下头文件中找到：`<ios>`、`<iomanip>`、`<istream>` 和 `<ostream>`
- 大多数操纵符用于控制输出格式化
- 此处重点介绍与输出相关的操纵符
- 操纵符可能立即生效（例如，`endl`），仅影响下一个输出的数据值（例如，`setw`），或影响所有随后输出的数据值（例如，`setprecision`）

| 名称 | 描述 |
| :--- | :--- |
| setw | 设置字段宽度 |
| setfill | 设置填充字符 |
| endl | 插入换行并刷新 |
| flush | 刷新流 |
| dec | 使用十进制 |
| hex | 使用十六进制 |
| oct | 使用八进制 |
| showpos | 显示正号 |
| noshowpos | 不显示正号 |
| left | 左对齐 |
| right | 右对齐 |
| fixed | 以定点表示法写入浮点值 |
| scientific | 以科学计数法写入浮点值 |
| setprecision | 对于默认表示法，指定小数点前后要显示的有效数字的最大位数；对于定点和科学计数法表示法，指定小数点后要显示的精确位数（必要时用尾随零填充） |

```cpp
#include <iostream>
#include <ios>
#include <iomanip>

int main() {
    constexpr double pi = 3.1415926535;
    constexpr double big = 123456789.0;
    // default notation
    std::cout << pi << ' ' << big << '\n';
    // fixed-point notation
    std::cout << std::fixed << pi << ' ' << big << '\n';
    // scientific notation
    std::cout << std::scientific << pi << ' ' << big << '\n';
    // fixed-point notation with 7 digits after decimal point
    std::cout << std::fixed << std::setprecision(7) << pi << ' '
    << big << '\n';
    // fixed-point notation with precision and width specified
    std::cout << std::setw(8) << std::fixed << std::setprecision(2)
    << pi << ' ' << std::setw(20) << big << '\n';
    // fixed-point notation with precision, width, and fill specified
    std::cout << std::setw(8) << std::setfill('x') << std::fixed
    << std::setprecision(2) << pi << ' ' << std::setw(20) << big << '\n';
}
/* This program produces the following output:
3.14159 1.23457e+08
3.141593 123456789.000000
3.141593e+00 1.234568e+08
3.1415927 123456789.000000
3.14 123456789.00
xxx3.14 xxxxxxx123456789.00
*/
```

## 第 2.3.7 节

## 杂项

命名空间是为其中声明的标识符提供作用域的区域

命名空间提供了一种机制，用于降低命名冲突的可能性

命名空间的语法一般形式为：

```cpp
namespace name {
    body
}
```

name: 命名空间的标识符

body: 命名空间的主体（即代码）

在主体中声明的所有标识符（例如，变量、函数和类型的名称）都归属于与命名空间名称关联的作用域

相同的标识符可以在不同的命名空间中重复使用，因为每个命名空间都是独立的作用域

作用域解析运算符（即 `::`）可用于显式指定特定标识符所属的命名空间

using 语句可用于将其他命名空间中的标识符引入当前作用域

```cpp
#include <iostream>

using std::cout; // bring std::cout into current scope

namespace mike {
    int someValue;
    void initialize() {
        cout << "mike::initialize called\n";
        someValue = 0;
    }
}

namespace fred {
    double someValue;
    void initialize() {
        cout << "fred::initialize called\n";
        someValue = 1.0;
    }
}

void func() {
    mike::initialize(); // call initialize in namespace mike
    fred::initialize(); // call initialize in namespace fred
    using mike::initialize;
    // bring mike::initialize into current scope
    initialize(); // call mike::initialize
}
```

## 嵌套命名空间定义

- 命名空间声明中给出的名称可以是限定名称，以便简洁地指定嵌套命名空间

- 考虑以下命名空间声明：

```cpp
namespace foo {
    namespace bar {
        namespace impl {
            // ...
        }
    }
}
```

- 前面的声明可以更简洁地写为：

```cpp
namespace foo::bar::impl {
    // ...
}
```

- 标识符可以作为命名空间的别名引入

- 语法形式如下：

```cpp
namespace alias_name = ns_name;
```

- 标识符 `alias_name` 是命名空间 `ns_name` 的别名

- 命名空间别名特别适用于为深度嵌套的命名空间或名称较长的命名空间创建短名称

- 示例：

```cpp
#include <iostream>

namespace foobar {
    namespace miscellany {
        namespace experimental {
            int get_meaning_of_life() { return 42; }
            void greet() { (std::cout << "hello\n"); };
        }
    }
}

int main() {
    namespace n = foobar::miscellany::experimental;
    n::greet();
    std::cout << n::get_meaning_of_life() << '\n';
}
```

## 内联命名空间

- 命名空间可以设为内联，在这种情况下，命名空间中的所有标识符在封闭命名空间中也可见

- 内联命名空间很有用，例如，用于库版本控制

- 示例：

```cpp
#include <cassert>
// some awesome library
namespace awesome {
// version 1
namespace v1 {
int meaning_of_life() {return 41;}
}
// new and improved version 2
// which should be default for library users
inline namespace v2 {
int meaning_of_life() {return 42;}
}
}

int main() {
assert(awesome::v1::meaning_of_life() == 41);
assert(awesome::v2::meaning_of_life() == 42);
assert(awesome::meaning_of_life() == 42);
}
```





- 可以创建未命名命名空间（即，没有名称的命名空间）
- 未命名命名空间通常称为匿名命名空间
- 每个翻译单元可以包含其自身唯一的未命名命名空间
- 在未命名命名空间中定义的实体仅在其关联的翻译单元中可见（即，具有内部链接）
- 示例：

```
#include <iostream>

namespace {
const int forty_two = 42;
int x;
}

int main() {
    x = forty_two;
    std::cout << x << '\n';
}
```

- 要分配内存，请使用 **new** 语句
- 要释放使用 **new** 语句分配的内存，请使用 **delete** 语句
- 类似于 C 语言中的 `malloc` 和 `free`
- 分配有两种形式：1) 单个对象（即，非数组情况）和 2) 对象数组
- new/delete 的数组版本由 [] 区分
- 示例：

```
char* buffer = new char[64]; // allocate
             // array of 64 chars
delete [] buffer; // deallocate array
double* x = new double; // allocate single double
delete x; // deallocate single object
```

- 重要的是要匹配 **new** 和 **delete** 的非数组和数组版本：

```
char* buffer = new char[64]; // allocate
delete buffer; // ERROR: nonarray delete to
               // delete array
               // may compile fine, but crash
```

- C++ 有几类字面量（例如，字符、整数、浮点数、字符串、布尔和指针）
- 可以基于这些类别定义额外的字面量
- 用作用户定义字面量后缀的标识符必须以下划线开头
- 不以下划线开头的后缀保留给标准库使用
- 示例：

```
#include <iostream>
#include <complex>

std::complex<long double> operator "" _i(long double d) {
    return std::complex<long double>(0.0, d);
}

int main() {
    auto z = 3.14_i;
    std::cout << z << '\n';
}

// Program output:
// (0,3.14)
```

## 属性

- 属性为实现定义的语言扩展提供了统一语法

- 属性几乎可以在源代码的任何位置使用，并可应用于几乎任何事物（例如，类型、变量、函数、名称、代码块和翻译单元）

- 属性可应用的具体实体类型取决于所涉及的特定属性

- 属性说明符以两个连续的左方括号开始，并以两个连续的右方括号结束

- 示例：

```
[[deprecated]]
void some_very_old_function() { /* ... */ };
```

| 名称 | 描述 |
| --- | --- |
| `noreturn` | 函数不返回 |
| `deprecated` | 实体的使用已弃用（即，允许但不鼓励） |
| `fallthrough` | switch 语句中的贯穿是故意的 |
| `maybe_unused` | 实体（例如，变量）可能未使用 |
| `nodiscard` | 用于指示不应忽略函数的返回值 |

## GCC C++ 编译器

| 名称 | 描述 |
|---|---|
| gnu::noinline | 不内联函数 |
| gnu::no_sanitize_address | 不为地址消毒器插桩函数 |
| gnu::no_sanitize_undefined | 不为未定义行为消毒器插桩函数 |

## Clang C++ 编译器

| 名称 | 描述 |
|---|---|
| gnu::noinline | 不内联函数 |
| clang::no_sanitize | 不为消毒器插桩函数 |

## 第 2.3.8 节

## 参考文献

- 1. D. Saks. 在声明中放置 const。
  嵌入式系统编程，第 19–20 页，1998 年 6月。

- 2. D. Saks. const 究竟意味着什么。
  嵌入式系统编程，第 11–14 页，1998 年 8月。

- 3. D. Saks. const T 与 T const。
  嵌入式系统编程，第 13–16 页，1999 年 2月。

- 4. D. Saks. 函数参数中的顶层 cv 限定符。
  嵌入式系统编程，第 63–65 页，2000 年 2月。

## 第 2.4 节

## 类

- 由于语言提供的基本类型相当有限，语言提供了定义新类型（即，用户定义类型）的机制

- 类是用户定义类型

- 类指定：

- 1. 类对象的表示方式

- 2. 可对类对象执行的操作

- 类的所有部分并非都对所有代码直接可访问

- 接口是类中对其用户直接可访问的部分

- 实现是类中其用户仅通过接口间接访问的部分

## 第 2.4.1 节

## 成员和访问说明符

- 类由 *零个或多个成员* 组成

- 三种基本成员种类（不包括枚举常量）：

- 1. 数据成员

- 2. 函数成员

- 3. 类型成员

- **数据成员** 定义类对象的表示

- **函数成员** （也称为成员函数）提供对这些对象的操作

- **类型成员** 指定与类关联的任何类型

- 可以控制类用户对其成员的 *访问级别*

- 三个访问级别：

- 1. public

- 2. protected

- 3. private

- **public**: 成员可被任何代码访问

- **private**: 成员只能被类的其他成员和类的友元访问（稍后讨论）

- **protected**: 与继承相关（讨论推迟到稍后）

- public 成员构成类接口

- private 成员构成类实现

- 类通常采用以下形式：

```
class Widget // The class is named Widget.
{
public:
// public members
// (i.e., the interface to users)
// usually functions and types (but not data)
private:
// private members
// (i.e., the implementation details only
// accessible by members of class)
// usually functions, types, and data
};
```

- 类成员默认为 private

- 下面两个代码示例完全等价：

```cpp
class Widget {
    // ...
};
```

```cpp
class Widget {
private:
    // ...
};
```

struct 是成员默认为 public 的类

下面两个代码示例完全等价：

```
struct Widget {
  // ...
};
```

```
class Widget {
public:
  // ...
};
```

- 类示例：

```cpp
class Vector_2 { // Two-dimensional vector class.
public:
    double x; // The x component of the vector.
    double y; // The y component of the vector.
};

void func() {
    Vector_2 v;
    v.x = 1.0; // Set data member x to 1.0
    v.y = 2.0; // Set data member y to 2.0
}
```

- 上述类具有数据成员 x 和 y

- 成员通过成员选择运算符（即，“.”）访问

```
class example:
class Vector_2 { // Two-dimensional vector class.
public:
    void initialize(double newX, double newY);
    double x; // The x component of the vector.
    double y; // The y component of the vector.
};

void Vector_2::initialize(double newX, double newY) {
    x = newX; // "x" means "this->x"
    y = newY; // "y" means "this->y"
}

void func() {
    Vector_2 v; // Create Vector_2 called v.
    v.initialize(1.0, 2.0); // Initialize v to (1.0, 2.0).
}
```

- 上述类具有成员函数 initialize

- 在类体外引用类成员时必须使用作用域解析运算符（即，::）

- 例如，对于 initialize 函数，我们使用 Vector_2::initialize

- 成员函数始终具有指向类对象的隐式参数

## this 关键字

- 成员函数始终具有指向类对象的 *隐式参数*

- 隐式参数可通过 **this** 关键字在成员函数内部访问

- **this** 是指向正在调用其成员函数的对象的指针

- 数据成员可通过 **this** 指针访问

- 由于数据成员也可以直接通过其名称引用，因此通常不需要且一般避免显式使用 **this**

- 示例：

```
class Widget {
public:
    int updateValue(int newValue) {
        int oldValue = value; // "value" means "this->value"
        value = newValue; // "value" means "this->value"
        return oldValue;
    }

private:
    int value;
};

void func() {
    Widget x;
    x.updateValue(5);
    // in Widget::updateValue, variable this equals &x
}
```





## const 成员函数

- 成员函数具有对类对象的引用作为隐式参数（即，**this** 所指向的对象）

- 需要一种方式来指示成员函数是否可以更改对象的值

- **const** 成员函数不能更改对象的值

```cpp
class Counter {
public:
    int getCount() const
    {return count;} // count means this->count
    void setCount(int newCount)
    {count = newCount;} // count means this->count
    void incrementCount()
    {++count;} // count means this->count
private:
    int count; // counter value
};

void func() {
    Counter ctr;
    ctr.setCount(0);
    int count = ctr.getCount();
    const Counter& ctr2 = ctr;
    count = ctr2.getCount(); // getCount better be const!
}
```

- 在类体中提供定义的成员函数会自动成为 **inline**

- 下面两个代码示例完全等价：

```cpp
class MyInteger {
public:
// Set the value of the integer and return the old value.
    int setValue(int newValue) {
        int oldValue = value;
        value = newValue;
        return oldValue;
    }

private:
    int value;
};
```

```cpp
class MyInteger {
public:
// Set the value of the integer and return the old value.
    int setValue(int newValue);
private:
    int value;
};

inline int MyInteger::setValue(int newValue) {
    int oldValue = value;
    value = newValue;
    return oldValue;
}
```

- 示例：

```cpp
class Point_2 { // Two-dimensional point class.
public:
    using Coordinate = double; // Coordinate type.
    Coordinate x; // The x coordinate of the point.
    Coordinate y; // The y coordinate of the point.
};

void func() {
    Point_2 p;
    // ...
    Point_2::Coordinate x = p.x;
    // Point_2::Coordinate same as double
}
```

- 上述类具有类型成员 Coordinate

- 要在类体外引用类型成员，必须使用作用域解析运算符（即，::）

## 友元

- 通常，只有类才能访问其私有成员

- 有时，有必要允许另一个类或函数访问类的私有成员

- 类的友元是被允许访问类私有成员的函数/类

- 要使函数或类成为另一个类的友元，请使用 **friend** 语句

- 示例：

```cpp
class Gadget; // forward declaration of Gadget

class Widget {
// ...
friend void myFunc();
// function myFunc is friend of Widget
friend class Gadget;
// class Gadget is friend of Widget
// ...
};
```

- 通常，除非绝对必要，否则应避免使用友元

## 第 2.4.2 节

## 构造函数和析构函数

- 假设我们有两个相同类型的对象，并希望将一个对象（即源对象）的值传播到另一个对象（即目标对象）。

- 这可以通过两种方式之一实现：1) 复制或 2) 移动。

- 复制将源对象的值传播到目标对象，而不修改源对象。

- 移动将源对象的值传播到目标对象，并允许修改源对象。

- 移动的效率始终不低于复制，对于许多类型，移动比复制更高效。

- 对于某些类型，复制没有意义，而移动有意义（例如，std::ostream、std::istream）。

## 复制和移动

- *复制操作。* 通过复制将源对象 *source* 的值传播到目标对象 *destination*。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_232_0.png)

- 复制操作 *不修改* 源对象的值。

- *移动操作。* 通过移动将源对象 *source* 的值传播到目标对象 *destination*。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_232_1.png)

- 移动操作 *不保证保留* 源对象的值。移动操作后，源对象的值为 *未知*（即，未指定但有效）。

- 创建新对象时，通常希望立即将其初始化为某个已知状态

- 防止对象在初始化前被意外使用

- 构造函数是在创建对象时自动调用的成员函数，用于初始化其值

- 构造函数与类同名（即，类 T 的构造函数是函数 T::T）

- 构造函数没有返回类型（甚至不是 void）

- 构造函数不能直接调用（尽管 placement new 在极少数需要时提供了实现类似效果的机制）

- 构造函数可以重载

- 在进入构造函数体之前，所有类类型的数据成员首先被构造

- 在某些情况下，构造函数可能会自动提供

- 有时，自动提供的构造函数不会具有正确的行为

- 可以不带参数调用的构造函数称为默认构造函数

- 如果未指定构造函数，则会自动提供默认构造函数，它会为每个类类型的数据成员调用默认构造函数（对于内置类型的数据成员不执行任何操作）

```cpp
class Vector { // Two-dimensional vector class.
public:
    Vector() // Default constructor.
    {x_ = 0.0; y_ = 0.0;}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};

Vector v; // calls Vector::Vector(); v set to (0,0)
Vector x(); // declares function x that returns Vector
```

- 对于类 T，以 T 的左值引用作为第一个参数且可以用一个参数调用的构造函数称为复制构造函数

- 用于通过从已存在的对象 *复制* 来 *创建* 对象

- 类 T 的复制构造函数通常形式为 T(**const** T&)

- 如果 *无复制构造函数*（且未指定移动构造函数或移动赋值运算符），则会 *自动提供* 复制构造函数，它会复制每个数据成员（对类使用复制构造函数，对内置类型使用按位复制）

```cpp
class Vector { // Two-dimensional vector class.
public:
    Vector() {x_ = 0.0; y_ = 0.0;} // Default constructor
    Vector(const Vector& v) // Copy constructor.
    {x_ = v.x_; y_ = v.y_;}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};
Vector v;
Vector w(v); // calls Vector::Vector(const Vector&)
Vector u = v; // calls Vector::Vector(const Vector&)
```

- 对于类 T，以 T 的右值引用作为第一个参数且可以用一个参数调用的构造函数称为移动构造函数

- 用于通过从已存在的对象移动来创建对象

- 类 T 的移动构造函数通常形式为 T(T&&)

- 如果未指定移动构造函数（且未指定析构函数、复制构造函数或复制/移动赋值运算符），则会自动提供移动构造函数，它会移动每个数据成员（对类使用移动，对内置类型使用按位复制）

```cpp
class Vector { // Two-dimensional vector class.
public:
    Vector() {x_ = 0.0; y_ = 0.0;} // Default constructor
    Vector(Vector&& v) {x_ = v.x_; y_ = v.y_;} // Move constructor.
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};
```

```cpp
#include <utility>
Vector v;
Vector w(std::move(v)); // calls Vector::Vector(Vector&&)
Vector x = std::move(w); // calls Vector::Vector(Vector&&)
```





```cpp
class Vector { // Two-dimensional vector class.
public:
  // Default constructor.
  Vector() {x_ = 0.0; y_ = 0.0;}
  // Copy constructor.
  Vector(const Vector& v) {x_ = v.x_; y_ = v.y_;}
  // Move constructor.
  Vector(Vector& v) {x_ = v.x_; y_ = v.y_;}
  // Another constructor.
  Vector(double x, double y) {x_ = x; y_ = y;}
  // ...
private:
  double x_; // The x component of the vector.
  double y_; // The y component of the vector.
};
```

- 提供了四个构造函数

```cpp
// include definition of Vector class here

int main() {
    Vector u;
    // calls default constructor
    Vector v(1.0, 2.0);
    // calls Vector::Vector(double, double)
    Vector w(v);
    // calls copy constructor
    Vector x = u;
    // calls copy constructor
    Vector y = Vector(1.0, 0.0);
    // guaranteed copy/move elision
    // calls Vector::Vector(double, double), directly
    // constructing new object in y
    // does not call move constructor
    Vector z(Vector());
    // guaranteed copy/move elision
    // calls default constructor, directly constructing
    // new object in z
    // does not call move constructor
    Vector f();
    // declares function f that returns Vector
}
```

```cpp
#include <utility>
#include <cstdlib>
// include definition of Vector class here

// named RVO not possible
Vector func1() {
    Vector a(1.0, 0.0);
    Vector b(0.0, 1.0);
    if (std::rand() % 2) {return a;}
    else {return b;}
}

// RVO required
Vector func2() {return Vector(1.0, 1.0);}

int main() {
    Vector u(1.0, 1.0);
    Vector v(std::move(u));
    // move constructor invoked to propagate value from u
    // to v
    Vector w = func1();
    // move constructor invoked to propagate value of object
    // in return statement of func1 to object w in main
    // (named RVO not possible)
    Vector x = func2();
    // move constructor not invoked, due to guaranteed
    // copy/move elision (return value of func2 directly
    // constructed in object x in main)
}
```

- 在类的构造函数中，我们通常希望控制用于初始化每个数据成员的构造函数
- 由于所有数据成员在进入构造函数体 *之前* 就已经构造，因此无法在构造函数体内部控制这一点
- 为了允许控制用于初始化各个数据成员的构造函数，提供了一种称为初始化列表的机制
- 初始化列表强制在进入构造函数体之前使用特定构造函数来初始化各个数据成员
- 数据成员始终按照 *声明顺序* 进行初始化，与初始化列表中的顺序无关

```cpp
class ArrayDouble { // array of doubles class
public:
    ArrayDouble(); // create empty array
    ArrayDouble(int size); // create array of specified size
    // ...
private:
    // ...
};

class Vector { // n-dimensional real vector class
public:
    Vector(int size) : data_(size) {}
    // force data_ to be constructed with
    // ArrayDouble::ArrayDouble(int)
    // ...
private:
    ArrayDouble data_; // elements of vector
};
```

## 析构函数

- 当对象达到生命周期末尾时，通常在对象消亡前需要进行一些清理工作

- 析构函数是一种成员函数，当对象达到生命周期末尾时会自动调用，以执行任何必要的清理工作

- 对象通常可能拥有与其关联的已分配资源（例如，内存、文件、设备、网络连接、进程/线程）

- 当对象被销毁时，必须确保释放与对象关联的任何资源

- 析构函数通常用于释放与对象关联的资源

- 类 T 的析构函数始终命名为 T::~T

- 析构函数没有返回类型（甚至不是 void）

- 析构函数不能被重载

- 析构函数始终不接受任何参数

- 如果未指定析构函数，编译器会自动提供一个析构函数，用于调用类中每个类类型数据成员的析构函数

- 有时，自动提供的析构函数行为不正确

- 示例：

```cpp
class Widget {
public:
    Widget(int bufferSize) { // Constructor.
        // allocate some memory for buffer
        bufferPtr_ = new char[bufferSize];
    }
    ~Widget() { // Destructor.
        // free memory previously allocated
        delete [] bufferPtr_;
    }
    // copy constructor, assignment operator, ...
private:
    char* bufferPtr_; // pointer to start of buffer
};
```

- 如果没有显式提供的析构函数（即，由编译器自动提供的析构函数），与 bufferPtr_ 关联的内存将不会被释放

## 第 2.4.3 节

### 运算符重载

- 可以通过称为运算符重载的过程，为一个或多个用户定义类型作为操作数的运算符指定含义

- 可重载的运算符：

| 类别 | 运算符 |
|---|---|
| 算术 | + - * / % |
| 按位 | ^ & \| ~ << >> |
| 逻辑 | ! && \|\| |
| 关系 | < > <= >= == != |
| 赋值 | = |
| 复合赋值 | += -= *= /= %= ^= &= \|= <<= >>= |
| 递增/递减 | ++ -- |
| 下标 | [] |
| 函数调用 | () |
| 地址、间接 | & * |
| 其他 | ->* , -> new delete |

- 不能更改运算符的优先级/结合性或语法

- 运算符的含义由特殊命名的函数指定

- 运算符 @ 通过名为 `operator@` 的特殊函数进行重载

- 除少数例外外，运算符可以作为成员函数或非成员函数进行重载

- 如果运算符作为成员函数重载，则第一个操作数作为 *this 提供，其余操作数（如果有）作为函数参数提供

- 如果运算符作为非成员函数重载，则所有操作数作为函数参数提供

- 后置一元（递增/递减）运算符需要额外的类型为 `int` 的虚拟参数，以便与前置情况区分

- 涉及重载运算符的表达式解释如下：

| 类型 | 表达式 | 成员函数 | 非成员函数 |
|---|---|---|---|
| 二元 | `a@b` | `a.operator@(b)` | `operator@(a, b)` |
| 前置一元 | `@a` | `a.operator@()` | `operator@(a)` |
| 后置一元 | `a@` | `a.operator@(i)` | `operator@(a, i)` |

i 是类型为 `int` 的虚拟参数

### 运算符重载（续 2）

- 赋值、函数调用、下标和成员选择运算符必须作为成员函数进行重载

- 如果同时定义了成员函数和非成员函数，参数匹配规则决定调用哪一个

- 如果重载运算符的第一个操作数不是类类型的对象，则必须使用非成员函数

- 在大多数情况下，运算符可以针对用户定义类型进行相当任意的定义

- 例如，不要求 “++x”、“x += 1” 和 “x = x + 1” 等价

- 当然，可能不建议以非常反直觉的方式定义运算符，因为这不可避免地会导致代码中的错误

### 运算符重载（续 3）

一些示例展示了表达式如何转换为函数调用：

| 表达式 | 成员函数 | 非成员函数 |
| :--- | :--- | :--- |
| y = x | y.operator=(x) | — |
| y += x | y.operator+=(x) | **operator+=(y, x)** |
| x + y | x.operator+(y) | **operator+(x, y)** |
| ++x | x.operator++() | **operator++(x)** |
| x++ | x.operator++(int) | **operator++(x, int)** |
| x == y | x.operator==(y) | **operator==(x, y)** |
| x < y | x.operator<(y) | **operator<(x, y)** |

```cpp
class Vector { // Two-dimensional vector class
public:
Vector() : x_(0.0), y_(0.0) {}
Vector(double x, double y) : x_(x), y_(y) {}
double x() const { return x_; }
double y() const { return y_; }
private:
double x_; // The x component
double y_; // The y component
};

// Vector addition
Vector operator+(const Vector& u, const Vector& v)
{return Vector(u.x() + v.x(), u.y() + v.y());}

// Dot product
double operator*(const Vector& u, const Vector& v)
{return u.x() * v.x() + u.y() * v.y();}

void func() {
Vector u(1.0, 2.0);
Vector v(u);
Vector w;
w = u + v; // w.operator=(operator+(u, v))
double c = u * v; // calls operator*(u, v)
// since c is built-in type, assignment operator
// does not require function call
}
```



```cpp
class Array10 { // Ten-element real array class
public:
    Array10() {
        for (int i = 0; i < 10; ++i) { // Zero array
            data_[i] = 0;
        }
    }
    const double& operator[](int index) const {
        return data_[index];
    }
    double& operator[](int index) {
        return data_[index];
    }
private:
    double data_[10]; // array data
};

void func() {
    Array10 v;
    v[1] = 3.5; // calls Array10::operator[](int)
    double c = v[1]; // calls Array10::operator[](int)
    const Array10 u;
    u[1] = 2.5; // ERROR: u[1] is const
    double d = u[1]; // calls Array10::operator[](int) const
}
```

- 一些注意事项：访问私有成员；第一个操作数是否具有类类型

```cpp
class Complex { // Complex number type.
public:
    Complex(double x, double y) : x_(x), y_(y) {}
    double real() const { return x_; }
    double imag() const { return y_; }
    // Alternatively, overload as a member function.
    // Complex operator+(double b) const
    // {return Complex(real() + b, imag());}
private:
    double x_; // The real part.
    double y_; // The imaginary part.
};
// Overload as a nonmember function.
// (A member function could instead be used. See above.)
Complex operator+(const Complex& a, double b)
{return Complex(a.real() + b, a.imag());}
// This can only be accomplished with a nonmember function.
Complex operator+(double b, const Complex& a)
{return Complex(b + a.real(), a.imag());}
void myFunc() {
    Complex a(1.0, 2.0);
    Complex b(1.0, -2.0);
    double r = 2.0;
    Complex c = a + r; // could use nonmember or member function
    // operator+(a, r) or a.operator+(r)
    Complex d = r + a; // must use nonmember function
    // operator+(r, a)
    // since r.operator+(a) will not work
}
```

- 对于类 T，T::operator= 若恰有一个参数为 T 的左值引用，则称为复制赋值运算符
- 用于通过复制将另一个对象的值赋给已存在的对象
- 如果未指定复制赋值运算符（且未指定移动构造函数或移动赋值运算符），则会自动提供复制赋值运算符，它会对每个数据成员执行复制赋值（对于类类型使用数据成员的复制赋值运算符，对于内置类型使用按位复制）
- 类 T 的复制赋值运算符通常形式为 T& operator=(const T&)（返回对 *this 的引用）
- 复制赋值运算符返回（非常量）引用，以便允许以下语句有效（其中 x、y 和 z 为类型 T，且 T::modify 为非 const 成员函数）：

```cpp
x = y = z; // x.operator=(y.operator=(z))
(x = y) = z; // (x.operator=(y)).operator=(z)
(x = y).modify(); // (x.operator=(y)).modify()
```

- 注意正确考虑自赋值的情况

- 在实际中，自赋值通常发生在涉及引用（或指针）时
- 示例：

```cpp
void doSomething(SomeType& x, SomeType& y) {
    x = y; // self assignment if &x == &y
    // ...
}
```

```cpp
void myFunc() {
    SomeType z;
    // ...
    doSomething(z, z); // results in self assignment
    // ...
}
```

- 对于类 T，T::operator= 若恰有一个参数为 T 的右值引用，则称为移动赋值运算符
- 用于通过移动将另一个对象的值赋给已存在的对象
- 如果未指定移动赋值运算符（且未指定析构函数、复制/移动构造函数或复制赋值运算符），则会自动提供移动赋值运算符，它会对每个数据成员执行移动赋值（对于类类型使用移动，对于内置类型使用按位复制）
- 类 T 的移动赋值运算符通常形式为 T& operator=(T&&)（返回对 *this 的引用）
- 移动赋值运算符出于与复制赋值运算符相同的原因返回（非常量）引用
- 移动情况下不太可能发生自赋值（但出于防范“疯狂”代码的谨慎考虑，可以使用断言进行保护）（库实际上禁止移动自赋值）

```cpp
class Complex {
public:
    Complex(double x = 0.0, double y = 0.0) :
        x_(x), y_(y) {}
    Complex(const Complex& a) : x_(a.x_), y_(a.y_) {}
    Complex(Complex&& a) : x_(a.x_), y_(a.y_) {}
    Complex& operator=(const Complex& a) { // Copy assign
        if (this != &a) {
            x_ = a.x_; y_ = a.y_;
        }
        return *this;
    }
    Complex& operator=(Complex&& a) { // Move assign
        x_ = a.x_; y_ = a.y_;
        return *this;
    }

private:
    double x_; // The real part.
    double y_; // The imaginary part.
};

int main() {
    Complex z(1.0, 2.0);
    Complex v(1.5, 2.5);
    v = z; // v.operator=(z)
    v = Complex(0.0, 1.0); // v.operator=(Complex(0.0, 1.0))
}
```

```cpp
class Buffer { // Character buffer class.
public:
    Buffer(int bufferSize) { // Constructor.
        bufSize_ = bufferSize;
        bufPtr_ = new char[bufferSize];
    }
    Buffer(const Buffer& buffer) { // Copy constructor.
        bufSize_ = buffer.bufSize_;
        bufPtr_ = new char[bufSize_];
        for (int i = 0; i < bufSize_; ++i)
            bufPtr_[i] = buffer.bufPtr_[i];
    }
    ~Buffer() { // Destructor.
        delete [] bufPtr_;
    }
    Buffer& operator=(const Buffer& buffer) { // Copy assignment operator.
        if (this != &buffer) {
            delete [] bufPtr_;
            bufSize_ = buffer.bufSize_;
            bufPtr_ = new char[bufSize_];
            for (int i = 0; i < bufSize_; ++i)
                bufPtr_[i] = buffer.bufPtr_[i];
        }
        return *this;
    }
    // ...
private:
    int bufSize_; // buffer size
    char* bufPtr_; // pointer to start of buffer
};
```

如果没有显式提供的赋值运算符（即由编译器自动提供的赋值运算符），将导致内存泄漏和内存损坏

## 第 2.4.4 节

### 杂项

- 类模板 std::initializer_list 提供轻量级列表类型
- 要使用 initializer_list，需要包含头文件 initializer_list
- 声明：
- template <class T> initializer_list;
- T 是列表中元素的类型
- initializer_list 非常轻量级
- 可以查询列表中的元素数量并获取迭代器以访问这些元素
- initializer_list 通常作为构造函数的参数类型很有用

```cpp
#include <iostream>
#include <vector>

class Sequence {
public:
    Sequence(std::initializer_list<int> list) {
        for (std::initializer_list<int>::const_iterator i =
             list.begin(); i != list.end(); ++i)
            elements_.push_back(*i);
    }
    void print() const {
        for (std::vector<int>::const_iterator i =
             elements_.begin(); i != elements_.end(); ++i)
            std::cout << *i << '\n';
    }
private:
    std::vector<int> elements_;
};

int main() {
    Sequence seq = {1, 2, 3, 4, 5, 6};
    seq.print();
}
```

## 显式构造函数

- 可用 *单个* 参数调用的构造函数可用于隐式转换（例如，在函数调用时尝试为函数参数获取匹配类型）
- 通常，希望防止构造函数用于隐式转换
- 为满足此需求，可以将构造函数标记为 **显式**
- **显式构造函数** 是不能用于执行隐式转换的构造函数
- 在构造函数声明前加上 **显式** 关键字可使构造函数成为显式构造函数
- 示例：

```cpp
class Widget {
public:
    explicit Widget(int); // explicit constructor
    // ...;
};
```

## 没有显式构造函数的示例

```cpp
#include <cstdlib>
// one-dimensional integer array class
class IntArray {
public:
    // create array of int with size elements
    IntArray(std::size_t size) { /* ... */ };
    // ...
};

void processArray(const IntArray& x) {
    // ...
}

int main() {
    // following lines of code almost certain to be
    // incorrect, but valid due to implicit type
    // conversion provided by
    // IntArray::IntArray(std::size_t)
    IntArray a = 42;
    // probably incorrect
    // implicit conversion effectively yields code:
    // IntArray a = IntArray(42);
    processArray(42);
    // probably incorrect
    // implicit conversion effectively yields code:
    // processArray(IntArray(42));
}
```



#include <cstdlib>

// one-dimensional integer array class
class IntArray {
public:
    // create array of int with size elements
    explicit IntArray(std::size_t size) { /* ... */ };
    // ...
};

void processArray(const IntArray& x) {
    // ...
}

int main() {
    IntArray a = 42; // ERROR: cannot convert
    processArray(42); // ERROR: cannot convert
}

- 可以显式默认或删除特殊成员函数（即，默认构造函数、拷贝构造函数、移动构造函数、析构函数、拷贝赋值运算符和移动赋值运算符）

- 也可以删除非特殊成员函数

- 示例：

```cpp
class Thing {
public:
    Thing() = default;

    // Prevent copying.
    Thing(const Thing&) = delete;
    Thing& operator=(const Thing&) = delete;

    Thing(Thing&&) = default;
    Thing& operator=(Thing&&) = default;
    ~Thing() = default;
    // ...
};
// Thing is movable but not copyable.
```

## 委托构造函数

- 有时，类的一个构造函数需要执行另一个构造函数的所有工作，然后再执行一些额外工作

- 与其在两个构造函数中重复通用代码，不如让一个构造函数使用其初始化列表来调用另一个构造函数（初始化列表中只能有一个）

- 通过初始化列表调用另一个构造函数的构造函数称为委托构造函数

- 示例：

```cpp
class Widget {
public:
    Widget(char c, int i) : c_(c), i_(i) {}
    Widget(int i) : Widget('a', i) {}
    // delegating constructor
    ...
private:
    char c_;
    int i_;
};

int main() {
    Widget w('A', 42);
    Widget v(42);
}
```

- 有时希望有一个由类的所有对象共享的对象

- 由类的所有对象共享的数据成员称为静态数据成员

- 要使数据成员为静态，使用 static 限定符进行声明

- 静态数据成员必须（在大多数情况下）在类体之外定义

- 示例：

```cpp
class Widget {
public:
    Widget() {++count_;}
    Widget(const Widget&) {++count_;}
    Widget(Widget&&) {++count_;}
    ~Widget() {--count_;}
    // ...
private:
    static int count_; // total number of Widget
                     // objects in existence
};

// Define (and initialize) count member.
int Widget::count_ = 0;
```

## 静态成员函数

- 有时希望有一个不作用于类对象的成员函数

- 类中不作用于类对象（即没有 this 变量）的成员函数称为**静态成员函数**

- 要使成员函数为静态，使用 **static** 限定符进行声明

- 示例：

```cpp
class Widget {
public:
    // ...
    // convert degrees to radians
    static double degToRad(double deg)
    {return (M_PI / 180.0) * deg;}
private:
    // ...
};

void func() {
    Widget x; double rad;
    rad = Widget::degToRad(45.0);
    rad = x.degToRad(45.0); // x is ignored
}
```

- 与非成员函数一样，成员函数也可以被限定为 **constexpr**，以指示如果函数的所有参数都是常量表达式，则该函数可以在*编译时*计算

- 相对于非成员函数，constexpr 成员函数有一些额外限制（例如，不能是虚函数）

- constexpr 成员函数*隐式内联*

- constexpr 成员函数*不是隐式 const 的*（自 C++14 起）

- 构造函数也可以被限定为 **constexpr**，以指示如果构造函数的所有参数都是常量表达式，则对象构造可以在*编译时*执行

- constexpr 构造函数*隐式内联*

```cpp
#include <cmath>
#include <iostream>

// Two-dimensional vector class.
class Vector {
public:
    constexpr Vector() : x_(0), y_(0) {}
    constexpr Vector(double x, double y) : x_(x), y_(y) {}
    constexpr Vector(const Vector& v) : x_(v.x_), y_(v.y_) {}
    constexpr Vector& operator=(const Vector& v)
    {x_ = v.x_; y_ = v.y_; return *this;}
    constexpr double x() const {return x_;}
    constexpr double y() const {return y_;}
    constexpr double norm() const
    {return std::sqrt(x_ * x_ + y_ * y_);}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};

int main() {
    constexpr Vector v(3.0, 4.0);
    static_assert(v.x() == 3.0 && v.y() == 4.0);
    constexpr double d = v.norm();
    std::cout << d << '\n';
}
```

```cpp
class Widget {
public:
    constexpr Widget() : i_(42) {}
    constexpr const int& get() const {return i_;}
    constexpr int& get() /* what if implicitly const? */
        {return i_;}
    // ...
private:
    int i_;
};

constexpr int i = ++Widget().get();
static_assert(i == 43);
```

- 在上述代码示例中，我们希望 get 成员函数的 const 和非 const 重载都可以在常量表达式中使用

- 因此 get 的两个重载都需要是 constexpr

- 如果 constexpr 成员函数是隐式 const 的，那么就无法以我们希望的方式对 const 进行重载，因为 get 的第二个重载会自动成为 const 成员函数（导致 const 成员函数 get 有多个冲突定义）

- 数据成员的类型可以被限定为 **mutable**，意味着该成员不影响类的外部可见状态

- mutable 数据成员可以在 const 成员函数中被修改

- **mutable** 限定符常用于互斥量、条件变量、缓存值、用于性能分析或调试的统计信息

## 示例：用于统计信息的 Mutable 限定符

```cpp
#include <iostream>
#include <string>

class Employee {
public:
    Employee(int id, std::string& name, double salary) :
        id_(id), name_(name), salary_(salary), accessCount_(0) {}
    int getId() const {
        ++accessCount_; return id_;
    }
    std::string getName() const {
        ++accessCount_; return name_;
    }
    double getSalary() const {
        ++accessCount_; return salary_;
    }
    // ...
    // for debugging
    void outputDebugInfo(std::ostream& out) const {
        out << accessCount_ << '\n';
    }
private:
    int id_; // employee ID
    std::string name_; // employee name
    double salary_; // employee salary
    mutable unsigned long accessCount_; // for debugging
};
```

## 成员指针

- 成员指针是类似偏移量的构造，提供了间接引用类成员的方法

- 类 T 的成员指针对应的类型写作 T::*

- 类 T 中成员 m 的成员指针可以通过对 T::m 应用取地址运算符获得（即使用表达式 &T::m）

- 给定类型 T 的对象 x，可以通过将成员选择运算符 .* 应用于 x 来使用成员指针 ptm 访问成员，即使用表达式 x.*ptm

- 给定指向类型 T 对象的指针 p，可以通过将成员选择运算符 ->* 应用于 p 来使用成员指针 ptm 访问成员，即使用表达式 p->*ptm

- 可以将空指针赋值给成员指针以表示无成员

- 大致可以将成员指针视为从对象起始位置到特定成员的偏移量

- 成员指针需要与对象配合使用

```cpp
#include <iostream>

class Widget {
public:
    Widget(bool flag) {
        op_ = flag ? &Widget::op_2 : &Widget::op_1;
    }

    void modify() {
        // ...
        (this->*op_)(); // invoke member function
        // ...
    }

    // ...

private:
    void op_1() {std::cout << "op_1 called\n";}
    void op_2() {std::cout << "op_2 called\n";}
    void (Widget::*op_)();
    // pointer to member function of Widget class that
    // takes no parameters and returns no value
    // ...
};

int main() {
    Widget u(false);
    Widget v(true);
    u.modify(); // modify invokes op_1
    v.modify(); // modify invokes op_2
}
```



- 流插入符将数据写入输出流
- 重载 operator<<
- 具有通用形式

std::ostream& operator<<(std::ostream&, T) 其中类型 T 通常是 const 左值引用类型

- 示例:

```cpp
std::ostream& operator<<(std::ostream& outStream,
const Complex& a)
{
    outStream << a.real() << ' ' << a.imag();
    return outStream;
}
```

- 流插入符和流提取符应使用兼容格式（即，流插入符写入的内容应能被流提取符读取）

- 流提取符从输入流读取数据
- 重载 operator>>
- 具有通用形式
  std::istream& operator>>(std::istream&, T) 其中类型 T 通常是非 const 左值引用类型

- 示例:
  ```cpp
  std::istream& operator>>(std::istream& inStream,
                           Complex& a)
  {
      double real = 0.0;
      double imag = 0.0;
      inStream >> real >> imag;
      a = Complex(real, imag);
      return inStream;
  }
  ```

## 结构化绑定

- 结构化绑定允许通过单条语句，使用 pair、tuple、数组或结构体中的值来声明并初始化多个变量
- 声明使用 auto 关键字
- 变量用括号括起来
- 多个变量之间用逗号分隔

## 结构化绑定示例

```cpp
#include <tuple>
#include <array>
#include <cassert>
int main() {
  int a[3] = {1, 2, 3};
  auto [a0, a1, a2] = a;
  assert(a0 == a[0] && a1 == a[1] && a2 == a[2]);
  int b[3] = {0, 2, 3};
  auto& [b0, b1, b2] = b;
  ++b0;
  assert(b[0] == 1);
  std::array<int, 3> c = {1, 2, 3};
  auto [c0, c1, c2] = c;
  assert(c0 == c[0] && c1 == c[1] && c2 == c[2]);
  auto t = std::make_tuple(true, 42, 'A');
  auto [tb, ti, tc] = t;
  assert(tb == true && ti == 42 && tc == 'A');
}
```

```cpp
#include <map>
#include <string>
#include <iostream>

int main() {
    std::map<std::string, int> m = {
        {"apple", 1},
        {"banana", 2},
        {"orange", 3},
    };
    for (auto& [key, value] : m) {
        std::cout << key << ' ' << value << '\n';
    }
}
```

## 字面量类型

- 以下各类型均称为字面量类型：
  - `void`
  - 标量类型（例如，整型、浮点型、指针、枚举、成员指针）
  - 引用类型
  - 同时具有以下所有属性的类类型：
    - 具有平凡析构函数
    - 要么是：聚合类型；或至少具有一个非拷贝或移动构造函数的 constexpr 构造函数的类型；或闭包类型
    - 所有非静态数据成员和基类均为非易失性字面量类型
  - 字面量类型的数组

- 字面量类型示例：
  - `int`、`double` 和 `std::complex<double>`

- 不是字面量类型的类型示例：
  - `std::vector<int>` 和 `std::string`

- 字面量类型在 constexpr 变量、函数和构造函数的上下文中很重要

- constexpr 变量必须满足以下要求：
  - 其类型必须是字面量类型
  - 必须立即初始化
  - 其初始化的完整表达式必须是常量表达式（包括所有隐式转换和构造函数调用）

- constexpr 函数必须满足以下要求：
  - 不能是虚函数
  - 其返回类型必须是字面量类型
  - 每个参数必须是字面量类型
  - 函数体必须是 deleted 或 defaulted，或者只能包含以下语句以外的任何语句：
    - asm 声明
    - goto 语句
    - 除 `case` 和 `default` 以外的带标签语句
    - try 块
    - 非字面量类型变量的定义
    - 静态或线程存储持续时间变量的定义
    - 未执行初始化的变量的定义
  - 如果函数是默认的拷贝/移动赋值，则其所属类不能具有可变成员

- constexpr 构造函数必须满足以下要求：
  - 每个参数必须是字面量类型
  - 类不能有任何虚基类
  - 构造函数不能有函数 try 块
  - 构造函数体必须是 deleted 或 defaulted，或者满足以下约束：
    - 构造函数体的复合语句必须满足 constexpr 函数体的约束
    - 每个基类子对象和每个非静态数据成员必须被初始化
    - 用于初始化非静态成员和基类的每个构造函数都必须是 constexpr 构造函数
  - 如果构造函数是默认的拷贝/移动构造函数，则其所属类不能具有可变成员

## 第 2.4.5 节

## 临时对象

- 临时对象是由编译器引入的无名对象。

- 临时对象在以下情况中使用：
  - 表达式求值
  - 参数传递
  - 函数返回（按值返回）
  - 引用初始化

- 了解何时会引入临时对象非常重要，因为临时对象的引入会影响性能。

- 表达式求值：

```cpp
std::string s1("Hello ");
std::string s2("World");
std::string s;
s = s1 + s2; // must create temporary
// std::string tmp(s1 + s2);
// s = tmp;
```

- 参数传递：

```cpp
double func(const double& x);
func(3); // must create temporary
// double tmp = 3;
// func(tmp);
```

- 引用初始化：

```cpp
int i = 2;
const double& d = i; // must create temporary
// double _tmp = i;
// const double& d = _tmp;
```

- 函数返回：

```cpp
std::string getMessage();
std::string s;
s = getMessage(); // must create temporary
// std::string _tmp(getMessage());
// s = _tmp;
```

- 在大多数（但并非所有）情况下，临时对象在包含创建临时对象的位置的完整表达式求值的最后一步被销毁。

## 临时对象示例

```cpp
class Complex {
public:
    Complex(double re = 0.0, double im = 0.0) : re_(re),
        im_(im) {}
    Complex(const Complex& a) = default;
    Complex(Complex&& a) = default;
    Complex& operator=(const Complex& a) = default;
    Complex& operator=(Complex&& a) = default;
    ~Complex() = default;
    double real() const {return re_;}
    double imag() const {return im_;}

private:
    double re_; // The real part.
    double im_; // The imaginary part.
};

Complex operator+(const Complex& a, const Complex& b) {
    return Complex(a.real() + b.real(), a.imag() + b.imag());
}

int main() {
    Complex a(1.0, 2.0);
    Complex b(1.0, 1.0);
    Complex c;
    // ...
    c = a + b;
}
```

### 原始代码:

```cpp
int main() {
    Complex a(1.0, 2.0);
    Complex b(1.0, 1.0);
    Complex c;
    // ...
    c = a + b;
}
```

### 显示临时对象的代码:

```cpp
int main() {
    Complex a(1.0, 2.0);
    Complex b(1.0, 1.0);
    Complex c;
    // ...
    Complex _tmp(a + b);
    c = _tmp;
}
```

## 前置与后置递增/递减

```cpp
class Counter {
public:
    Counter() : count_(0) {}
    int getCount() const {return count_;}
    Counter& operator++() { // prefix increment
        ++count_;
        return *this;
    }
    Counter operator++(int) { // postfix increment
        Counter old(*this);
        ++count_;
        return old;
    }
private:
    int count_; // counter value
};
int main() {
    Counter x;
    Counter y;
    y = ++x; // no temporaries, int increment, operator=
    y = x++; // 1 temporary, 1 named, 2 constructors,
             // 2 destructors, int increment, operator=
}
```

```cpp
#include <complex>
using std::complex;

int main() {
    complex<double> a(1.0, 1.0);
    complex<double> b(1.0, -1.0);
    complex<double> z(0.0, 0.0);

    // 2 temporary objects
    // 2 constructors, 2 destructors
    // 1 operator=, 1 operator+, 1 operator*
    z = b * (z + a);

    // no temporary objects
    // only 1 operator+= and 1 operator*=
    z += a;
    z *= b;
}
```





## 临时对象的生存期

- 通常，临时对象在求值包含创建该临时对象的位置的完整表达式的最后一步被销毁。

- 第一例外：当带有一个或多个默认参数的默认构造函数被调用以初始化数组的一个元素时。

- 第二例外：当*引用绑定到临时对象*（或临时对象的子对象）时，临时对象的生存期被延长以*与引用的生存期匹配*，有以下*例外*：

- 在构造函数初始化列表中绑定到引用成员的临时对象将持续存在，直到构造函数退出。

- 在函数调用中绑定到引用参数的临时对象将持续存在，直到包含该调用的完整表达式完成。

- 在 return 语句中绑定到函数返回值的临时对象不会被延长生存期，而是在 return 语句的完整表达式结束时被销毁。

- 在 new 表达式中使用的初始化器中绑定到引用的临时对象将持续存在，直到包含该 new 表达式的完整表达式结束。

## 示例：

```
void func() {
    std::string s1("Hello");
    std::string s2(" ");
    std::string s3("World!\n");
    const std::string& s = s1 + s2 + s3;
    std::cout << s; // OK?
}
```

## 示例：

```
const std::string& getString() {
    return std::string("Hello");
}
void func() {
    std::cout << getString(); // OK?
}
```

## 返回值优化（RVO）

- 返回值优化（RVO）是一种编译器优化技术，它消除了从函数中*未命名*局部对象向调用者对象复制返回值的操作。

- 示例：

```
SomeType function() {
    return SomeType(); // returns temporary object
}

void caller() {
    SomeType x = function();
}
```

- 不使用 RVO 时：函数的返回值（局部于函数）被复制到调用者中的一个新临时对象（因此当函数返回时返回值不会丢失）；然后，新临时对象的值被复制到将保存返回值的对象中。

- 使用 RVO 时：函数的返回值被直接放置在将保存返回值的对象中（在调用者中）。

- 通过避免需要一个临时对象来保存返回值，消除了移动/复制构造函数和析构函数的调用。

- 如稍后所示，C++ 要求执行这种优化。

- 命名返回值优化（NRVO）是 RVO 的一种变体，其中返回值是一个命名对象（即，不是临时对象）。

- 示例：

```
SomeType function() {
    SomeType result;
    // ...
    return result; // returns named object
}

void caller() {
    SomeType x = function();
}
```

- 编译器在函数中优化掉了 `result`，返回值直接在 `x` 中构造。

- 实际上，`result` 变成了对 `x` 的引用。

- 使用 NRVO 的代码更高效（即，移动/复制构造函数和析构函数的调用被消除）。

- 通常，编译器被禁止对会改变代码可观察行为的代码应用优化（即所谓的“as if”规则）。

- as-if 规则的一个重要例外是复制省略。

- 复制省略是一种代码转换，通过在将来将被复制/移动的位置直接构造对象来省略复制/移动操作。

- 复制省略允许消除复制/移动操作（从而避免复制/移动构造函数的开销）。

- 复制省略在多种上下文中是允许或必需的，这些上下文与以下内容相关：
  - 按值返回
  - 按值传递
  - 按值抛出和捕获异常

## 强制复制省略

- 如果纯右值（prvalue）用作同类型对象的初始化器，则该对象必须直接初始化。

- 在常量表达式和常量初始化中，所有复制省略都是保证的。

- 保证的复制省略在处理不可复制、不可移动类型时提供了更大的灵活性。

在具有类返回类型的函数的 return 语句中，当表达式是与函数返回类型具有相同 cv-未限定类型的非易失性自动对象（函数或 catch 子句参数除外）的名称时，该自动对象可以直接在函数的返回值中构造。

## 示例：

```
#include <iostream>

class Widget {
public:
    Widget() {}
    Widget(const Widget&) { std::cout << "copy\n"; }
    Widget(Widget&&) { std::cout << "move\n"; }
    // ...
};

Widget func1() { return Widget(); }
Widget func2() { Widget w; return w; }

int main() {
    Widget w = func1(); // required copy elision
    Widget x = func2(); // possible copy elision
}
```

- 在函数调用中，当未绑定到引用的临时类对象将被复制/移动到具有相同 cv-未限定类型的类对象时，该临时对象可以直接构造在省略的复制/移动的目标中。

- 示例：

```
1 #include <iostream>
2
3 class Widget {
4 public:
5     Widget() : x_(42) {}
6     Widget(const Widget&) { std::cout << "copy\n"; }
7     Widget(Widget&&) { std::cout << "move\n"; }
8     int get() const { return x_; }
9     // ...
10 private:
11     int x_;
12 };
13
14 void func(Widget w) { std::cout << w.get() << '\n'; }
15
16 int main() {
17     func(Widget()); // required copy elision
18 }
```

在 throw 表达式中，当操作数是非易失性自动对象（函数或 catch 子句参数除外）的名称，且其作用域不延伸至最内层封闭 try 块（如果有的话）的末尾时，可以通过将自动对象直接构造到异常对象中来省略从操作数到异常对象的复制/移动操作。

## 示例：

```
#include <iostream>

class Widget {
public:
    Widget() {}
    Widget(const Widget &) { std::cout << "copy\n"; }
    Widget(Widget&&) { std::cout << "move\n"; }
    // ...
};

void f() {
    throw Widget(); // required copy elision
}

int main() {
    try { f(); }
    catch (Widget foo) { std::cout << "catch\n"; }
}
```

当异常处理程序的异常声明声明了与异常对象具有相同类型（除了 cv-限定）的对象时，如果程序的含义除了异常声明所声明对象的构造函数和析构函数的执行之外保持不变，则可以通过将异常声明视为异常对象的别名来省略复制/移动操作。

## 示例：

```
#include <iostream>

class Widget {
public:
    Widget() {}
    Widget(const Widget &) { std::cout << "copy\n"; }
    Widget(Widget&&) { std::cout << "move\n"; }
    // ...
};

void f() { throw Widget(); }

int main() {
    try { f(); }
    catch (Widget foo) { // possible copy elision
        std::cout << "catch\n";
    }
}
```

## 强制复制省略示例：工厂函数

```
class Widget {
public:
    Widget() {/* ... */}
    // not copyable
    Widget(const Widget&) = delete;
    Widget& operator=(const Widget&) = delete;
    // not movable
    Widget(Widget&&) = delete;
    Widget& operator=(Widget&&) = delete;
    // ...
};

Widget make_widget() {
    return Widget();
}

int main() {
    Widget w(make_widget());
    // OK: copy elision required
    Widget v(Widget());
    // OK: copy elision required
}
```

```
1 #include <iostream>
2
3 struct Widget {
4   Widget *p;
5   constexpr Widget() : p(this) {}
6 };
7
8 constexpr Widget func() {
9   Widget w;
10  return w; // NOTE: returning named object
11 }
12
13 constexpr Widget a;
14 static_assert(a.p == &a);
15
16 constexpr Widget b = func();
17 static_assert(b.p == &b);
18 // OK: required copy elision (NRVO guaranteed here)
19
20 int main() {
21  Widget c = func();
22  // c.p may point to c or to a temporary
23  std::cout << (c.p == &c) << '\n';
24 }
```

## 第 2.4.6 节

## **函数对象（仿函数）**

- 函数对象（也称为仿函数）是一个可以像普通函数一样被调用或呼叫的对象。

- 提供重载 `operator()` 的成员函数的类称为仿函数类，该类的对象称为仿函数。

- 仿函数比函数更灵活，因为仿函数是对象，因此可以携带任意状态信息。

- 仿函数非常有用，尤其是在泛型编程中。

- 如稍后所示，标准库大量使用仿函数。





## 函子示例：小于

```cpp
struct LessThan { // Functor class
    bool operator()(double x, double y) const {
        return x < y;
    }
};

void myFunc() {
    double a = 1.0;
    double b = 2.0;
    LessThan lessThan; // Functor
    bool result = lessThan(a, b);
    // calls LessThan::operator()(double, double)
    // lessThan is functor, not function
    // result == true
}
```

## 带状态的函子示例

```cpp
class IsGreater { // Functor class
public:
    IsGreater(int threshold) : threshold_(threshold) {}
    bool operator()(int x) const {
        return x > threshold_;
    }
private:
    // state information for functor
    int threshold_; // threshold for comparison
};

void myFunc() {
    IsGreater isGreater(5); // functor
    int x = 3;
    bool result = isGreater(x);
    // calls IsGreater::operator()(int)
    // result == false
}
```

## 第 2.5 节

### 模板

- *泛型编程*：以稍后指定的类型为基础编写的算法（即，算法在适用于满足某些非常基本约束的任何类型这一意义上是泛型的）
- 模板有助于泛型编程
- 极其重要的语言特性
- 避免代码重复
- 产生高度高效且可定制的代码
- 促进代码复用
- C++ 标准库大量使用模板（实际上，标准库的大部分由模板组成）
- 许多其他库也大量使用模板（例如，CGAL、Boost）

## 第 2.5.1 节

### 函数模板

### 函数模板的动机

- 考虑以下函数：

  ```
  int max(int x, int y)
  {return x > y ? x : y;}

  double max(double x, double y)
  {return x > y ? x : y;}

  // more similar-looking max functions...
  ```

- 上述每个函数都有相同的一般形式；也就是说，对于某个类型 T，我们有：

  ```
  T max(T x, T y)
  {return x > y ? x : y;}
  ```

- 最好是不必反复输入、调试、测试和维护几乎相同的代码

- 实际上，希望代码可以按类型 T 参数化

### 函数模板

- 函数模板是由一个或多个参数参数化的函数系列
- 每个模板参数可以是：非类型（例如，整型常量）、类型、模板或参数包（在可变模板的情况下）
- 模板函数的语法一般形式为：
  `template <parameter_list> function_declaration`
- parameter_list：模板函数所依赖的参数
- function_declaration：函数声明或定义
- 类型参数由 class 或 typename 关键字指定
- 模板参数由 template 关键字指定
- 模板模板参数必须使用 class 关键字
- 非类型参数由其类型指定（例如，bool、int）
- 示例：

  ```
  // declaration of function template
  template <class T> T max(T x, T y);
  
  // definition of function template
  template <class T> T max(T x, T y)
  {return x > y ? x : y;}
  ```

- 要显式识别模板的特定实例，请使用语法：
  `function<parameters>`

- 示例：
- 对于函数模板声明：
  `template <class T> T max(T x, T y);`
- `max<int>` 指的是 `int max(int, int)`
- `max<double>` 指的是 `double max(double, double)`

- 编译器仅在实例化（即使用）函数模板时才为其生成代码

- 因此，函数模板的定义必须在其实例化的位置可见

- 因此，函数模板定义通常出现在头文件中

- 模板代码只需通过基本语法检查，除非实际实例化

```
// compute minimum of two values
template <class T>
T min(T x, T y) {
    return x < y ? x : y;
}

// compute square of value
template <typename T>
T sqr(T x) {
    return x * x;
}

// swap two values
template <class T>
void swap(T& x, T& y) {
    T tmp = x;
    x = y;
    y = tmp;
}

// invoke function/functor multiple times
template <int N = 1, typename F, typename T>
void invoke(F func, const T& value) {
    for (int i = 0; i < N; ++i) {
        func(value);
    }
}
```

重载解析按以下顺序进行：

- 1. 在（非模板）函数中查找带有零个或多个平凡转换的精确匹配；如果找到，则调用它
- 2. 查找可以生成可带有零个或多个平凡转换的精确匹配调用的函数的函数模板；如果找到，则调用它
- 3. 尝试对函数进行普通重载解析；如果找到函数，则调用它；否则，调用出错

- 在每个步骤中，如果找到多个匹配，则调用是歧义的并且是错误

- 除非显式强制，否则模板函数仅在精确匹配的情况下使用

示例：

```
template <class T>
T max(T x, T y) {return x > y ? x : y;}

void func(int i, int j, double x, double y) {
    double z = max(x, y); // calls max<double>
    int k = max(i, j); // calls max<int>
    z = max(i, x); // ERROR: no match
    z = max<double>(i, x); // calls max<double>
}
```

### 限定名称

- 限定名称是指定作用域的名称

- 示例：

```cpp
#include <iostream>

int main(int argc, char** argv) {
    for (int i = 0; i < 10; ++i) {
        std::cout << "Hello, world!" << std::endl;
    }
}
```

- 在上述示例中，名称 std::cout 和 std::endl 是限定的，而 main、argc、argv 和 i 等名称不是限定的

### 依赖名称

- 依赖名称是依赖于模板参数的名称

- 示例：

```cpp
template <class T>
void func(const T& x) {
    int i = T::magicValue;
    // ...
}
```

- 名称 T::magicValue 是依赖的

### 限定依赖名称

- 为避免任何潜在歧义，编译器会自动假设限定依赖名称不命名类型，除非使用 typename 关键字
- 必须在命名类型的限定依赖名称之前使用 typename
- 在以下示例中，请注意 typename 关键字的使用：

```cpp
#include <vector>

template <class T>
void func(const T& x) {
    std::vector<T> v(42, x);
    // std::vector<T>::const_iterator is
    // qualified dependent name
    for (typename std::vector<T>::const_iterator i =
            v.begin(); i != v.end(); ++i) {
       // std::vector<T>::value_type is
       // qualified dependent name
       typename std::vector<T>::value_type x = *i;
       // ...
    }
// ...
}
```

### 为什么需要 typename

```
int x = 42;

template <class T> void func() {
  // The compiler must be able to check syntactic
  // correctness of this template code without
  // knowing T. Without knowing T, however, the
  // meaning of following line of code is ambiguous.
  // Is it a declaration of a variable x or an
  // expression consisting of a binary operator*
  // with operands T::foo and x?
  T::foo* x; // Does T::foo name a type or an object?
  // ...
}

struct ContainsType {
  using foo = int; // foo is type
  // ...
};

struct ContainsValue {
  static int foo; // foo is value
  // ...
};

int main() {
  // Only one of the following lines should be valid.
  func<ContainsValue>();
  func<ContainsType>();
}
```

```
// templates_1_0.cpp

#include <iostream>
#include <complex>
#include "templates_1_1.hpp"

int main() {
    std::complex a(0.0, 1.0);
    auto b = square(a);
    std::cout << b << '\n';
}
```

```
// templates_1_1.hpp

template <class T>
T square(const T &);
```

```
// templates_1_1.cpp

#include "templates_1_1.hpp"

template <class T>
T square(const T & x) {
    return x * x;
}
```

## 第 2.5.2 节

### 类模板

- 考虑几乎相同的复数类：

```
class ComplexDouble {
public:
    ComplexDouble(double x = 0.0, double y = 0.0) : x_(x), y_(y) {}
    double real() const { return x_; }
    double imag() const { return y_; }
    // ...
private:
    double x_, y_; // real and imaginary parts
};

class ComplexFloat {
public:
    ComplexFloat(float x = 0.0f, float y = 0.0f) : x_(x), y_(y) {}
    float real() const { return x_; }
    float imag() const { return y_; }
    // ...
private:
    float x_, y_; // real and imaginary parts
};
```

- 上述两个类都是下面按类型 T 参数化的类的特例：

```
class Complex {
public:
    Complex(T x = T(0), T y = T(0)) : x_(x), y_(y) {}
    T real() const { return x_; }
    T imag() const { return y_; }
    // ...
private:
    T x_, y_; // real and imaginary parts
};
```

- 同样，最好是不必反复输入、调试、测试和维护几乎相同的代码




- 类模板是对一个或多个参数进行参数化的类族

- 每个模板参数可以是：非类型（例如，整型常量）、类型、模板或参数包（在可变模板的情况下）

- 语法的一般形式为：

```
template <parameter_list> class_declaration
```

- parameter_list: 类的参数列表

- class_declaration: 类/结构体声明或定义

- 示例：

```
// declaration of class template
template <class T, unsigned int size>
class MyArray;

// definition of class template
template <class T, unsigned int size>
class MyArray {
// ...
T array_[size];
};

MyArray<double, 100> x;
```

- 编译器仅在类模板被实例化（即使用）时才生成其代码

- 由于编译器仅在类模板被实例化时才生成其代码，因此模板的定义必须在实例化点可见

- 因此，类模板代码通常放在头文件中

- 模板代码只需通过基本语法检查，除非实际被实例化

- 与类模板相关的编译错误通常非常长且难以解析（尤其是，当模板类具有参数为模板类的参数，而这些模板类又具有参数为模板类的参数，以此类推时）

## 类模板示例

```cpp
// complex number class template
template <class T>
class Complex {
public:
    Complex(T x = T(0), T y = T(0)) :
        x_(x), y_(y) {}
    T real() const {
        return x_;
    }
    T imag() const {
        return y_;
    }
    // ...
private:
    T x_; // real part
    T y_; // imaginary part
};

Complex<int> zi;
Complex<double> zd;
```

- 类模板参数可以有*默认值*

- 示例：

```
template <class T = int, unsigned int size = 2>
struct MyArray {
    T data[size];
};

MyArray<> a; // MyArray<int, 2>
MyArray<double> b; // MyArray<double, 2>
MyArray<double, 10> b; // MyArray<double, 10>
```

## 限定依赖名称

- 限定依赖名称默认不被视为类型名称，除非前面有 **typename** 关键字

- 在以下示例中，请注意 **typename** 关键字的使用：

```cpp
#include <vector>

template <class T> class Vector {
public:
    using Coordinate = typename T::Coordinate;
    using Distance = typename T::Distance;
    Vector(const std::vector<Coordinate>& coords) :
        coords_(coords) {}
    Distance squaredLength() const {
        Distance d = Distance(0);
        for (typename
             std::vector<Coordinate>::const_iterator i =
             coords_.begin(); i != coords_.end(); ++i) {
            typename std::vector<Coordinate>::value_type
                x = *i;
            d += x * x;
        }
        return d;
    }
// ...
private:
    std::vector<Coordinate> coords_;
};
```

```cpp
#include <vector>
#include <list>
#include <deque>
#include <memory>

template <template <class, class> class Container, class Value>
class Stack {
public:
    // ...
private:
    Container<Value, std::allocator<Value>> data_;
};

int main() {
    Stack<std::vector, int> s1;
    Stack<std::list, int> s2;
    Stack<std::deque, int> s3;
}
```

- 类模板的模板参数可以根据传递给构造函数的参数进行推导

- 示例：

```
std::tuple t(42, 'A');
// OK: deduced as tuple<int, char>
```

- 仅在未提供模板参数时才执行推导

- 示例：

```
std::tuple<int> t(1, 2);
// ERROR: missing template parameter, as
// no template parameter deduction takes place
```

```cpp
#include <vector>
#include <tuple>
#include <set>
#include <string>

using namespace std::string_literals;

auto get_tuple() {
    return std::tuple("Zaphod"s, 42);
    // deduces tuple<std::string, int>
}

int main() {
    std::vector v{1, 2, 3};
    // deduces vector<int>
    std::tuple t{true, 'A', 42};
    // deduces tuple<bool, char, int>
    std::pair p(42, "Hello"s);
    // deduces pair<int, std::string>
    std::set s{0.5, 0.25};
    // deduces set<double>
    //auto ptr = new std::tuple(true, 42);
    // should deduce tuple<bool, int>?
    // fails to compile with GCC 7.1.0
}
```

可以提供额外规则，用于确定在未提供类模板参数时应如何推导这些参数。

此类规则称为推导指南。

推导指南本身可以是模板，也可以是非模板。

推导指南必须在与类模板相同的作用域中引入。

示例：
// 类定义
template <class T> smart_ptr {/* ... */};
// 推导指南
template <class T>
smart_ptr(T*) -> smart_ptr<T>;

示例：
// 类定义
template <class T> name {/* ... */};
// 推导指南
name(const char*) -> name<std::string>;

```cpp
#include <string>
#include <type_traits>

using namespace std::string_literals;

template <class T>
class Name {
public:
    Name(T first, T last) : first_(first), last_(last) {}

    // ...
private:
    T first_;
    T last_;
};

// deduction guide
Name(const char*, const char*) -> Name<std::string>;

int main() {
    Name n("Zaphod", "Beeblebrox");
    // deduces Name<std::string> via deduction guide
    static_assert(std::is_same_v<decltype(n), Name<std::string>>);
    Name n2("Jane", "Doe");
    // deduces Name<std::string> (without deduction guide)
    static_assert(std::is_same_v<decltype(n2), Name<std::string>>);
}
```

- 可对非类型模板参数使用 auto 关键字

- 在这种情况下，非类型模板参数的类型将被推导

- 示例：

```cpp
template <auto v>
struct constant {
    static constexpr decltype(v) value = v;
};
using forty_two_type = constant<42>;
// template parameter v deduced to have type int
```

- 非类型模板参数类型推导可能对模板元编程最有用

## 不使用 auto 非类型模板参数的示例

```cpp
#include <cstdlib>
#include <iostream>

template<class T, T v>
struct integral_constant {
    using value_type = T;
    static constexpr value_type value = v;
    using type = integral_constant;
    constexpr operator value_type() const noexcept {
        return value;
    }
    constexpr value_type operator()() const noexcept {
        return value;
    }
};

using forty_two_type = integral_constant<int, 42>;

int main() {
    constexpr forty_two_type x;
    constexpr auto v = x.value;
    std::cout << v << '\n';
}
```

```cpp
#include <cstdint>
#include <iostream>

template<auto v>
struct integral_constant {
    using value_type = decltype(v);
    static constexpr value_type value = v;
    using type = integral_constant;
    constexpr operator value_type() const noexcept {
        return value;
    }
    constexpr value_type operator()() const noexcept {
        return value;
    }
};

using forty_two_type = integral_constant<42>;

int main() {
    constexpr forty_two_type x;
    constexpr auto v = x.value;
    std::cout << v << '\n';
}
```

## 第 2.5.3 节

## 变量模板

变量模板是对一个或多个参数进行参数化的变量族。

每个模板参数可以是：非类型（例如，整型常量）、类型、模板或参数包（在可变模板的情况下）。

虽然不如函数模板和类模板常用，但变量模板在某些情况下非常有用。

语法的一般形式为：
template <parameter_list> variable_declaration

parameter_list: 变量模板的参数列表

variable_declaration: 变量声明或定义

示例：

```
template <class T>
T meaning_of_life = T(42);

int x = meaning_of_life<int>;
```

```cpp
#include <limits>
#include <complex>
#include <iostream>

template <typename T>
constexpr T pi =
    T(3.14159265358979323846264338327950288419716939937510L);

int main() {
    std::cout.precision(
        std::numeric_limits<long double>::max_digits10);
    std::cout << pi<int> << '\n';
    std::cout << pi<float> << '\n';
    std::cout << pi<double> << '\n';
    std::cout << pi<long double> << '\n';
    std::cout << pi<std::complex<float>> << '\n';
    std::cout << pi<std::complex<double>> << '\n';
    std::cout << pi<std::complex<long double>> << '\n';
}
```


## Section 2.5.4
### 别名模板

- 别名模板是一组参数化于一个或多个参数的类型族
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 语法的一般形式为：

```
template <parameter_list> alias_declaration
```

- parameter_list：类的参数列表
- alias_declaration：别名声明（即，使用 using）
- 示例：

```
template <class Value,
class Alloc = std::allocator<Value>>
using GreaterMultiSet =
std::multiset<Value, std::greater<Value>, Alloc>;

GreaterMultiSet<int> x{4, 1, 3, 2};
```

```cpp
1 #include <iostream>
2 #include <set>
3 
4 // alias template for set that employs std::greater for
5 // comparison
6 template <typename Value,
7 typename Alloc = std::allocator<Value>>
8 using GreaterSet = std::set<Value,
9 std::greater<Value>, Alloc>;
10 
11 int main() {
12 std::set<int> x{1, 4, 3, 2};
13 GreaterSet<int> y{1, 4, 3, 2};
14 for (auto i : x) {
15 std::cout << i << '\n';
16 }
17 std::cout << '\n';
18 for (auto i : y) {
19 std::cout << i << '\n';
20 }
21 }
```

## Section 2.5.5
### 可变模板

- 语言提供了指定可以接受可变数量参数的模板的能力
- 可以接受可变数量参数的模板称为可变模板
- 别名模板、类模板、函数模板和变量模板都可以是可变的
- 可变数量的参数通过使用所谓的参数包来指定
- 参数包是接受（即，作为占位符）零个或多个参数（同一种类）的参数
- 参数包用于模板的参数列表中，以允许可变数量的模板参数
- 省略号（即，“...”）用于与参数包相关的各种上下文中
- 模板参数列表中，模板参数类型标识符后的省略号指定该参数是参数包
- 参数包参数后的省略号以上下文相关的方式展开参数包

- 为名为 *Args* 且包含类型为 *type*（例如，*bool*、*int*、*unsigned int*）的元素的 *非类型* 模板参数包的语法：
  
  type... Args

- 示例：
  
  **template** <int... Is> /* ... */
  
  Is 是（非类型）模板参数包，对应于零个或多个类型为 **int** 的（编译时常量）值

- 为名为 *Args* 的 *类型* 模板参数包的语法：
  
  **typename**... *Args*
  或等价地
  
  **class**... *Args*

- 示例：
  
  **template** <**typename**... Ts> /* ... */
  **template** <**class**... Ts> /* ... */
  
  Ts 是（类型）模板参数包，对应于零个或多个类型

- 为名为 Args 的模板模板参数包的语法：
  template <parameter_list> typename... Args
  或等价地
  template <parameter_list> class... Args

- 示例：
  template <template <class T> class... Ts>
  /* ... */
  Ts 是（模板）模板参数包，对应于零个或多个模板

- 为名为 args 且其元素类型与类型模板参数包 Args 的元素对应的函数参数包的语法：
  Args... args

- 示例：
  template <class... Ts> void func(Ts... args);
  args 是（函数）参数包，对应于零个或多个函数参数，其类型与类型参数包 Ts 的元素对应

在模板参数**无法推导**（例如，主类模板）的上下文中，*只有最后*一个模板参数可以是参数包

在模板参数**可以推导**（例如，函数模板和类模板偏特化）的上下文中，模板参数包*不必是*最后一个模板参数

示例：

```
template <class U, class... Ts> class C1 { /* ... */ };
// OK: Ts is last template parameter

template <class... Ts, class U> class C2 { /* ... */ };
// ERROR: Ts not last and U not deduced

template <class... Ts, class U> void f1(Ts... ts)
{ /* ... */ } // NOT OK: Ts not last and U not deduced

template <class... Ts, class U> void f2(Ts... ts, U u)
{ /* ... */ } // OK: Ts not last but U is deduced

int main() {
    f1<int, int, bool>(1, 2, true);
    // ERROR: no matching function call

    f2<int, int>(1, 2, true); // OK
    f2(1, 2, true); // ERROR: one argument expected
}
```

### 参数包展开

参数包展开：将参数包展开为其组成元素

必须包含参数包的表达式模式的参数包展开语法：

pattern...

示例：

```
template <class... Ts> void f(Ts... t) { /* ... */ }
template <class... Us> void g(Us... u) {
    f(u...);
    // u... is pack expansion
    // when g is called by main,
    // u... expands to 1, 2.0, 3.0f
}
int main() {
    g(1, 2.0, 3.0f);
}
```

```cpp
#include <tuple>

// variadic alias template
template <class... T>
using My_tuple = std::tuple<bool, T...>;

// variadic class template
template <int... Values>
class Integer_sequence {
    // ...
};

// variadic function template
template <class... Ts>
void print(const Ts&... values) {
    // ...
}

// variadic variable template
template <typename T, T... Values>
constexpr T array[] = {Values...};

int main() {
    Integer_sequence<1, 3, 4, 2> x;
    auto a = array<int, 1, 2, 4, 8>;
    My_tuple<int, double> t(true, 42, 42.0);
    print(1'000'000, 1, 43.2, "Hello");
}
```

- 参数包展开允许在以下上下文中使用：
  - 函数调用运算符的括号内
  - 模板实参列表中
  - 函数参数列表中
  - 模板参数列表中
  - 类声明中的基类说明符
  - 成员初始化列表
  - 花括号初始化列表
  - lambda 捕获
  - 折叠表达式
  - using 声明中

- sizeof... 运算符返回参数包中的元素数量

- 示例：

```cpp
template <int... Values>
constexpr int num_parms = sizeof...(Values);

static_assert(num_parms<1, 2, 3> == 3, "");
static_assert(num_parms<> == 0, "");
```

- 示例：

```cpp
#include <cassert>

template <typename... Ts>
int number_of_arguments(const Ts&... args) {
    return sizeof...(args);
}

int main() {
    assert(number_of_arguments(1, 2, 3) == 3);
    assert(number_of_arguments() == 0);
}
```

```cpp
#include <iostream>
#include <string>
using namespace std::string_literals;
template <class T>
auto sum(T x) {
    return x;
}

template <class T, class... Args>
auto sum(T x, Args... args) {
    return x + sum(args...);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
    // sum(); // ERROR: no matching function call
}

/* Output:
The answer is 42.
*/
```

```cpp
#include <type_traits>
#include <string>
#include <cassert>

using namespace std::string_literals;

template <typename T>
T maximum(const T& a) { return a; }

template <typename T1, typename T2>
typename std::common_type_t<const T1&, const T2&>
maximum(const T1& a, const T2& b) {
    return a > b ? a : b;
}

template <typename T1, typename T2, typename... Args>
typename std::common_type_t<const T1&, const T2&,
    const Args&...>
maximum(const T1& a, const T2& b, const Args&... args) {
    return maximum(maximum(a, b), args...);
}

int main() {
    assert(maximum(1) == 1);
    assert(maximum(1, 2, 3, 4, -1.4) == 4);
    assert(maximum(-1'000'000L, -42L, 10, 42.42) == 42.42);
    assert(maximum("apple"s, "zebra"s, "c++"s) == "zebra"s);
}
```

### 带模板模板参数的可变函数模板：print_container

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <set>

template <template <class, class...>
class ContainerType, class ValueType, class... Args>
bool print_container(const ContainerType<ValueType, Args...>&
c) {
    for (auto i = c.begin(); i != c.end(); ) {
        std::cout << *i;
        if (++i != c.end()) {std::cout << ' ';}
    }
    std::cout << '\n';
    return bool(std::cout);
}

int main() {
    using namespace std::string_literals;
    std::vector vi{1, 2, 3, 4, 5};
    std::set si{5, 4, 3, 2, 1};
    std::set ss{"world"s, "hello"s};
    print_container(vi);
    print_container(si);
    print_container(ss);
}
```



## 可变参数类模板：Integer_sequence

```cpp
#include <iostream>
#include <cstdint>

template <class T, T... Values>
class Integer_sequence {
public:
    using value_type = T;
    using const_iterator = const T*;
    constexpr std::size_t size() const
    {return sizeof...(Values);}
    constexpr T operator[](int i) const {return values_[i];}
    constexpr const_iterator begin() const
    {return &values_[0];}
    constexpr const_iterator end() const
    {return &values_[size()];}
private:
    static constexpr T values_[sizeof...(Values)] =
    {Values...};
};

template <class T, T... Values>
constexpr T
Integer_sequence<T, Values...>::values_[sizeof...(Values)];

int main() {
    Integer_sequence<std::size_t, 1, 2, 4, 8> seq;
    std::cout << seq.size() << '\n' << seq[0] << '\n';
    for (auto i : seq) {std::cout << i << '\n';}
}
```

```cpp
#include <iostream>

template <int... Args>
constexpr int int_array[] = {Args...};

int main() {
    for (auto i : int_array<1,2,4,8>) {
        std::cout << i << '\n';
    }
}

/* Output:
1
2
4
8
*/
```

```cpp
#include <iostream>
#include <string>
#include <tuple>

template <class... Ts>
using My_tuple = std::tuple<bool, Ts...>;

int main() {
    My_tuple<int, std::string> t(true, 42,
       "meaning of life");
    std::cout << std::get<0>(t) << ' '
       << std::get<1>(t) << ' '
       << std::get<2>(t) << '\n';
}

/* Output:
1 42 meaning of life
*/
```

## 折叠表达式

- 可能希望对参数包中的所有元素应用二元运算符（如 +）
- 折叠表达式通过二元运算符将参数包归约（即折叠）
- op：二元运算符
- E：包含未展开参数包的表达式
- I：不包含未展开参数包的表达式

| 折叠 | 语法 | 展开 |
|---|---|---|
| 一元左 | `( ... op E )` | `( (E1 op E2) op ... ) op EN` |
| 一元右 | `(E op ... )` | `E1 op ( ... op (EN-1 op EN) )` |
| 二元左 | `(I op ... op E)` | `( ( (I op E1) op E2 ) op ... ) op EN` |
| 二元右 | `(E op ... op I)` | `E1 op ( ... op (EN-1 op (EN op I) ) )` |

- 对空参数包的一元折叠：

| 运算符 | 空参数包的值 |
|---|---|
| `&&` | `true` |
| `||` | `false` |
| `,` | `void()` |

## 未使用折叠表达式的求和示例

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

template <class T>
auto sum(T x) {
    return x;
}

template <class T, class... Args>
auto sum(T x, Args... args) {
    return x + sum(args...);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
    // sum(); // ERROR: no matching function call
}

/* Output:
The answer is 42.
*/
```

## 使用折叠表达式的求和示例

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

template <class T, class... Args>
auto sum(T x, Args... args) {
    return x + (... + args);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
    // sum(); // ERROR: no matching function call
}

/* Output:
The answer is 42.
*/
```

## 未使用折叠表达式的打印示例

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

std::ostream& print() {return std::cout;}

template <class T>
std::ostream& print(const T& value) {
    return std::cout << value;
}

template <class T, class... Args>
std::ostream& print(const T& value, const Args&... args) {
    if (!(std::cout << value)) {
        return std::cout;
    }
    return print(args...);
}

int main() {
    print("The "s, "answer "s, "is "s, 42, ".\n"s);
    print(); // OK: no-op
}

/* Output:
The answer is 42.
*/
```

## 使用折叠表达式的打印示例

```cpp
#include <iostream>
#include <string>
using namespace std::string_literals;
template <class... Args>
std::ostream& print(const Args&... args) {
    return (std::cout << ... << args);
}
int main() {
    print("The "s, "answer "s, "is "s, 42, ".\n"s);
    print(); // OK: no-op
}
/* Output:
The answer is 42.
*/
```

```cpp
#include <cassert>
template <class... Args>
bool all(Args... args)
{return (... && args);}
template <class... Args>
bool any(Args... args)
{return (... || args);}
template <class... Args>
bool one(Args... args)
{return (0 + ... + args) == 1;}
template <class... Args>
bool even(Args... args)
{return (1 + ... + args) % 2;}
int main() {
    assert(all(false, true, true) == false);
    assert(all(true, true, true) == true);
    assert(any(false, false, true) == true);
    assert(any(false, false, false) == false);
    assert(one(true, false, false) == true);
    assert(one(true, true, false) == false);
    assert(even(true, true, false) == true);
    assert(even(true, false, false) == false);
    assert(even() == true && one() == false);
}
```

## constexpr 友好的异构列表示例

```cpp
#include <iostream>
#include <tuple>
// heterogeneous list of constant values
template <auto... vs> class value_list {
public:
    constexpr value_list() : v_(vs...) {}
    template <int n> constexpr auto get() const
    {return std::get<n>(v_);}
    constexpr int size() const {return sizeof...(vs);}
private:
    std::tuple<decltype(vs)...> v_;
};

int main() {
    constexpr value_list<42, true, 'A'> v;
    constexpr auto n = v.size();
    constexpr auto a = v.get<0>();
    constexpr auto b = v.get<1>();
    constexpr auto c = v.get<2>();
    std::cout << n << ' ' << a << ' ' << b << ' ' << c << '\n';
}
```

## constexpr 友好的同构列表示例

```cpp
#include <iostream>
#include <tuple>

// homogeneous list of constant values
template <auto v1, decltype(v1)... vs> class value_list {
public:
    constexpr value_list() : v_(v1, vs...) {}
    template <int n> constexpr auto get() const
    {return std::get<n>(v_);}
    constexpr int size() const {return 1 + sizeof...(vs);}
private:
    std::tuple<decltype(v1), decltype(vs)...> v_;
};

int main() {
    constexpr value_list<1, 2, 3> v;
    constexpr auto n = v.size();
    constexpr auto a = v.get<0>();
    constexpr auto b = v.get<1>();
    constexpr auto c = v.get<2>();
    std::cout << n << ' ' << a << ' ' << b << ' ' << c << '\n';
}
```

## 第 2.5.6 节

## 模板特例化

## 模板特例化

- 有时为特定模板参数选择提供模板的定制版本是可取的
- 模板的定制版本可以通过称为模板特例化的语言特性来指定
- 两种特例化：显式和偏特化
- 显式特例化（较非正式地称为全特化）：所有模板参数均固定的模板定制版本
- 偏特化：仅部分模板参数固定的模板定制版本
- 类模板、函数模板和变量模板均可特例化
- 别名模板不能特例化
- 类模板和变量模板可以偏特化或显式特例化
- 函数模板只能显式特例化（不能偏特化）

- 显式特例化的语法：
  `template <> declaration`

- _declaration_: 模板化实体（例如，函数、类、变量）的声明

- 示例：

```cpp
// unspecialized template
template <class T, class U>
void func(T x, U y) { /* ... */ }

// explicit specialization of template
// (for when template parameters are bool, bool)
template <>
void func<bool, bool>(bool x, bool y) { /* ... */ }
```

## 偏特化

- 类模板偏特化的语法：
  template <parameter_list> class_key
  class_name <argument_list> declaration

- 变量模板偏特化的语法：
  template <parameter_list> type_name
  variable_name <argument_list> declaration

- class_key：class 或 struct 关键字（用于类模板）

- class_name：正在被特例化的类（用于类模板）

- type_name：变量的类型（用于变量模板）

- variable_name：正在被特例化的变量（用于变量模板）

- argument_list：模板参数列表

- declaration：模板化实体（例如，类、变量）的声明

- 示例：

```cpp
// unspecialized template
template <class T, int N> class Widget { /* ... */ };

// partial specialization of template
// (for when first template parameter is bool)
template <int N> class Widget<bool, N> { /* ... */ };
```



```cpp
#include <iostream>

// unspecialized version
template <class T>
typename std::ostream& printPointee(
    typename std::ostream& out, const T* p)
    {return out << *p << '\n';}

// specialization
template <>
typename std::ostream& printPointee<void>(
    typename std::ostream& out, const void* p)
    {return out << *static_cast<const char*>(p) << '\n';}

int main() {
    int i = 42;
    const int* ip = &i;
    char c = 'A';
    const void* vp = &c;
    printPointee(std::cout, ip);
    printPointee(std::cout, vp);
}

/* Output:
42
A
*/
```

## 显式特化的类模板：is_void

```cpp
template <class T>
struct is_void
{static constexpr bool value = false;};

template <>
struct is_void<void>
{static constexpr bool value = true;};

template <>
struct is_void<const void>
{static constexpr bool value = true;};

template <>
struct is_void<volatile void>
{static constexpr bool value = true;};

template <>
struct is_void<const volatile void>
{static constexpr bool value = true;};

static_assert(is_void<int>::value == false, "");
static_assert(is_void<double*>::value == false, "");
static_assert(is_void<void>::value == true, "");
static_assert(is_void<const void>::value == true, "");
static_assert(is_void<volatile void>::value == true, "");
static_assert(is_void<const volatile void>::value == true, "");

int main() {}
```

```cpp
#include <iostream>

// unspecialized version
template <typename T, typename V>
struct Widget {
  Widget() {std::cout << "unspecialized\n";}
};

// partial specialization
template <typename T>
struct Widget<int, T> {
  Widget() {std::cout << "partial\n";}
};

// explicit specialization
template <>
struct Widget<int, int> {
  Widget() {std::cout << "explicit\n";}
};

int main() {
  Widget<double, int> w1; // unspecialized version
  Widget<int, double> w2; // partial specialization
  Widget<int, int> w3; // explicit specialization
}
```

## 部分特化的类模板：std::vector

- std::vector 类采用特化
- 考虑类型为 T 的元素的 vector
- 存储元素最自然的方式是作为 T 的数组
- 如果 T 是 bool，这种方法内存利用率非常低，因为每个 bool 对象需要一个字节的存储空间
- 如果 T 是 bool，使用 unsigned char 数组并在每个字节中打包多个 bool 对象会内存高效得多
- std::vector 通过为 T 为 bool 的情况提供（部分）特化来实现这一点
- std::vector 的基模板及其当 T 为 bool 时的部分特化的声明如下：

```cpp
template <class T, class Alloc = allocator<T>>
class vector; // unspecialized version
```

```cpp
template <class Alloc>
class vector<bool, Alloc>; // partial specialization
```

```cpp
template <class T>
constexpr bool is_void_v<T> = false;

template <>
constexpr bool is_void_v<void> = true;

template <>
constexpr bool is_void_v<const void> = true;

template <>
constexpr bool is_void_v<volatile void> = true;

template <>
constexpr bool is_void_v<const volatile void> = true;

static_assert(is_void_v<int> == false, "");
static_assert(is_void_v<double*> == false, "");
static_assert(is_void_v<void> == true, "");
static_assert(is_void_v<const void> == true, "");
static_assert(is_void_v<volatile void> == true, "");
static_assert(is_void_v<const volatile void> == true, "");

int main() {}
```

```cpp
template <unsigned long long N>
constexpr unsigned long long
factorial = N * factorial<N - 1>;

template <>
constexpr unsigned long long
factorial<0> = 1;

int main() {
static_assert(factorial<5> == 120,
"factorial<5> failed");
static_assert(factorial<12> == 479'001'600,
"factorial<12> failed");
}
```

```cpp
#include <limits>

// unspecialized version
template <int X, int Y>
constexpr int quotient = X / Y;

// partial specialization (which prevents division by zero)
template <int X>
constexpr int quotient<X, 0> = (X < 0) ?
    std::numeric_limits<int>::min() :
    std::numeric_limits<int>::max();

static_assert(quotient<4, 2> == 2, "");
static_assert(quotient<5, 3> == 1, "");
static_assert(quotient<4, 0> ==
    std::numeric_limits<int>::max(), "");
static_assert(quotient<-4, 0> ==
    std::numeric_limits<int>::min(), "");

int main() {}
```

## 第 2.5.7 节

## 杂项

## 重载决议与替换失败

- 在为重载决议创建候选集（函数）时，该集合中的一些或所有候选项可能是用模板参数替换相应模板参数后实例化的模板的结果
- 将模板参数替换为相应模板参数的过程可能导致无效代码
- 如果在以下任何情况中替换导致某些类型的无效代码，则认为发生了替换失败：
    - 函数类型中使用的所有类型（即返回类型和所有参数的类型）
    - 模板参数声明中使用的所有类型
    - 函数类型中使用的所有表达式
    - 模板参数声明中使用的所有表达式
- 替换失败不被视为错误
- 相反，替换失败仅导致重载从候选集中移除
- 这种行为通常被称为“替换失败不是错误（SFINAE）”
- SFINAE 行为常用于模板元编程

## 替换失败的几种类型

- 尝试实例化包含长度不同的多个参数包的展开
- 尝试创建元素类型为 **void**、函数类型、引用类型或抽象类类型的数组
- 尝试创建大小为零或负数的数组
- 尝试在限定名称中使用不是类或枚举类型的类型
- 尝试在限定 ID 的嵌套名称说明符中使用类型，当类型不包含指定成员时，或
- 指定成员在需要类型的地方不是类型
- 指定成员在需要模板的地方不是模板
- 指定成员在需要非类型的地方不是非类型
- 尝试创建指向引用类型的指针
- 尝试创建指向 **void** 的引用
- 尝试创建指向 T 成员的指针，而 T 不是类类型
- 尝试为非类型模板参数提供无效类型
- 尝试在模板参数表达式或函数声明中使用的表达式中执行无效转换
- 尝试创建参数类型为 **void** 的函数类型，或返回类型为函数类型或数组类型的函数类型
- 尝试创建参数类型或返回类型为抽象类的函数类型

## SFINAE 示例：截断

```cpp
class Real {
public:
    using rounded_type = long long;
    rounded_type truncate() const {
        rounded_type result;
        // ...
        return result;
    }
    // ...
};

// function 1
template <class T>
typename T::rounded_type truncate(const T& x) {return x.truncate();}
// NOTE: example would not compile if return type specified as auto

// function 2
int truncate(double x) {return x;}

int main() {
    Real r;
    float f = 3.14f;
    auto rounded_r = truncate(r);
    // calls function 1 (only trivial conversions)
    auto rounded_f = truncate(f);
    // function 2 requires nontrivial conversions
    // function 1 would only require trivial conversions but
    // substitution failure occurs
    // calls function 2 (with conversions)
}
```

[链接：重载决议]

```cpp
class Real {
public:
    using rounded_type = long long;
    rounded_type truncate() const {
        rounded_type result;

        // ...
        return result;
    }
    // ...
};

// function 1
template <class T, class = typename T::rounded_type>
auto truncate(const T& x) {return x.truncate();}

// function 2
int truncate(double x) {return x;}

int main() {
    Real r;
    float f = 3.14f;
    auto rounded_r = truncate(r);
    // calls function 1 (only trivial conversions)
    auto rounded_f = truncate(f);
    // function 2 requires nontrivial conversions
    // function 1 would only require trivial conversions but
    // substitution failure occurs
    // calls function 2 (with conversions)
}
```





## std::enable_if 和 std::enable_if_t

- 为更方便地利用 SFINAE，提供了类模板 std::enable_if 和别名模板 std::enable_if_t

- 类模板 enable_if 的声明：
- template <bool B, class T = void>
- struct enable_if;

- 如果 B 为 true，则类具有定义为 T 的成员类型 type；否则，类没有 type 成员

- enable_if 的可能实现：
- 1 template <bool B, class T = void>
- 2 struct enable_if {};
- 3
- 4 template <class T>
- 5 struct enable_if<true, T> {
- 6     using type = T;
- 7 };

- 别名模板 enable_if_t 的声明：
- template <bool B, class T = void>
- using enable_if_t = typename enable_if<B, T>::type;

- 如果 enable_if_t 的第一个参数为 false，则会导致替换失败

## SFINAE 示例：取模

```cpp
#include <type_traits>
#include <cassert>
#include <iostream>

// ISO-Pascal modulo operator for signed integral types
template <class T> inline
std::enable_if_t<std::is_integral_v<T> && std::is_signed_v<T>, T>
mod(T x, T y) {
    assert(y > 0);
    if (x < 0) { x += (((-x) / y) + 1) * y; }
    return x % y;
}

// ISO-Pascal modulo operator for unsigned integral types
template <class T> inline
std::enable_if_t<std::is_integral_v<T> && std::is_unsigned_v<T>, T>
mod(T x, T y) {
    return x % y; }

int main() {
    auto si = mod(-4, 3); // uses signed version
    auto ui = mod(5u, 3u); // uses unsigned version
    auto slli = mod(-5ll, 3ll); // uses signed version
    auto ulli = mod(4ull, 3ull); // uses unsigned version
    // auto f = mod(3.0, 4.0);
    // ERROR: no matching function call
    std::cout << si << ' ' << ui << ' ' << slli << ' ' << ulli << '\n';
}
```

## 检测惯用法示例

```cpp
#include <iostream>
#include <experimental/type_traits>

class Widget {
public:
    void foo() const {}
    // ...
};

class Gadget {
public:
    void foo() {}
    // ...
};

// helper template for testing if class has member function called
// foo that can be invoked on const object with no arguments.
template <class T>
using has_usable_foo_t = decltype(std::declval<const T&>().foo());

int main() {
    std::cout
    << "Widget "
    << std::experimental::is_detected_v<has_usable_foo_t, Widget>
    << '\n'
    << "Gadget "
    << std::experimental::is_detected_v<has_usable_foo_t, Gadget>
    << '\n';
}
```

## 第 2.5.8 节

## 参考文献

- 1. D. Vandevoorde 和 N. M. Josuttis. *C++ 模板：完全指南*. Addison Wesley, 2002.

- 2. P. Sommerlad. *可变参数模板和变量模板*. *Overload*, 126:14–17, 2015 年 4 月. 在线可用 http://accu.org/index.php/journals/2087.

- 3. A. Sutton. *概念简介*. *Overload*, 129:4–8, 2015 年 10 月. 在线可用 http://accu.org/index.php/journals/2157.

- 4. A. Sutton. *定义概念*. *Overload*, 131:4–8, 2016 年 2 月. 在线可用 http://accu.org/index.php/journals/2198.

- 1. Peter Sommerlad. C++11/C++14 中的可变参数模板：简介, CppCon, Bellevue, WA, USA, 2015 年 9 月 21 日. 在线可用 https://youtu.be/R1G3P5SRXCw.

- 2. Arthur O'Dwyer. 模板正常编程. CppCon, Bellevue, WA, USA, 2016 年 9 月 19 日. 在线可用 https://youtu.be/vwrXHznaYLA 和 https://youtu.be/VIz6xBvwYd8.（此演讲分为两部分。）

- 3. Arthur O'Dwyer, SFINAE 少许, CppCon, Bellevue, WA, USA, 2017 年 9 月 27 日. 在线可用 https://youtu.be/ybaE9qlhHvw.

- 4. Marshall Clow, 检测惯用法：一种更好的 SFINAE 方式, C++Now, Aspen, CO, USA, 2017 年 5 月 19 日. 在线可用 https://youtu.be/U3jGdnRL3KI.

尽管该演讲的标题如此，但此演讲实际上关于与 is_detected、detected_or、is_detected_exact 和 is_detected_convertible 相关的库基础 TS 功能。

- 5 Walter E. Brown, 现代模板元编程：合集，第 I 部分, CppCon, Bellevue, WA, USA, 2014 年 9 月 9 日. 在线可用 https://youtu.be/Am2is2QCvxY.

- 6 Walter E. Brown, 现代模板元编程：合集，第 II 部分, CppCon, Bellevue, WA, USA, 2014 年 9 月 9 日. 在线可用 https://youtu.be/a0FLiKwcwXE.

## 第 2.6 节

## Lambda 表达式

## Lambda 表达式的动机

- 函子类非常有用，尤其是用于泛型编程

- 编写函子类定义有些乏味，尤其是当有许多此类类时

- 函子类都具有相同的一般结构（即，构造函数、函数调用运算符、零个或多个数据成员）

- 如果能在不显式编写函子类定义的情况下创建函子，那将很好

- Lambda 表达式为创建函子提供了紧凑的表示法

- 便利功能（Lambda 表达式并非根本性的新事物，使用它们能做的事情，在没有它们的情况下也已经可以完成）

## Lambda 表达式

- Lambda 表达式由以下部分组成：
  - 介绍符：方括号中的捕获列表
  - 说明符：括号中的参数列表，后跟使用后置返回类型语法的返回类型
  - 花括号中的复合语句
- 捕获列表指定要作为数据成员捕获的对象
- 说明符指定函数调用运算符的参数列表和返回类型
- 复合语句指定函数调用运算符的函数体
- 如果未指定说明符，则默认为 ()
- 如果未指定返回类型，则默认为 return 语句中表达式的类型，如果没有 return 语句则为 void
- 求值时，Lambda 表达式产生一个称为闭包的对象（本质上是一个函子）
- 示例：

```cpp
[] (double x) ->int{return floor(x); }
[] (int x, int y) {return x < y;}
[] {std::cout << "Hello, World!\n";}
```

## Lambda 表达式（续）

- 闭包对象是无名的（临时对象）

- 闭包类型是无名的

- **operator()** 始终是内联的

- **operator()** 是 const 成员函数，除非使用了 **mutable** 关键字

- 如果闭包类型是字面量类型，则闭包类型的所有成员自动为 constexpr

- 如果没有捕获，闭包类型提供转换为函数指针的转换函数，该函数具有与闭包类型的函数调用运算符相同的参数和返回类型；返回的值是函数的地址，调用该函数的效果与调用闭包类型的函数调用运算符相同（函数指针不与闭包对象的生命周期绑定）

- 尽管闭包中的 **operator()** 与普通函子的情况非常相似，但并非所有方面都相同（例如，闭包类型中的 **operator()** 成员无法访问闭包类型的 **this** 指针）

```cpp
#include <iostream>

int main() {
  [](std::cout << "Hello, World!\n";)();
}
```

```cpp
#include <iostream>

struct Hello {
  void operator()() const {
    std::cout << "Hello, World!\n";
  }
};

int main() {
  Hello hello;
  hello();
}
```

```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

int main() {
  std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
  std::sort(v.begin(), v.end(),
            [](int x, int y) {return std::abs(x) < std::abs(y);});
  for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

struct abs_less {
  bool operator()(int x, int y) const {
    return std::abs(x) < std::abs(y);
  }
};

int main() {
  std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
  std::sort(v.begin(), v.end(), abs_less());
  for (auto x : v) std::cout << x << '\n';
}
```

## 捕获对象

- 局部变量只有在被捕获时才可用；非局部变量始终可用

- 可以按值或按引用捕获

- 不同的局部变量可以以不同方式捕获

- 可以指定默认捕获模式

- 可以显式列出要捕获或不捕获的对象

- 明确列出所有要捕获的对象（在可行时）可能是明智的，以避免意外捕获对象（例如，由于拼写错误）

- 在成员函数中，要按值捕获类对象，请捕获 *this

- 在成员函数中，也可以捕获 this

- this 必须按值捕获





- 一元版本的 `std::transform` 将给定的一元运算符应用于由一对迭代器指定的范围中的每个元素，并将结果写入由另一个迭代器指定的位置

- `std::transform` 的定义通常如下所示：

```cpp
template <class InputIterator, class OutputIterator,
         class UnaryOperator>
OutputIterator transform(InputIterator first,
                         InputIterator last, OutputIterator result,
                         UnaryOperator op) {
  while (first != last) {
    *result = op(*first);
    ++result;
    ++first;
  }
  return result;
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
  int m = 2;
  std::vector<int> v{0, 1, 2, 3};
  std::transform(v.begin(), v.end(), v.begin(),
    [m](int x) { return x % m; });
  for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

class mod {
public:
  mod(int m_) : m(m_) {}
  int operator()(int x) const { return x % m; }
private:
  int m;
};

int main() {
  int m = 2;
  std::vector<int> v{0, 1, 2, 3};
  std::transform(v.begin(), v.end(), v.begin(), mod(m));
  for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
class mod {
public:
    mod(int m_) : m(m_) {}
    int operator() (int x) const {return x % m;}
private:
    int m;
};
int main() {
    int m = 2;
    std::vector<int> v{0, 1, 2, 3};
    std::transform(v.begin(), v.end(), v.begin(), mod(m));
    for (auto x : v) std::cout << x << '\n';
}
```

- 生成函子大约需要 8.5 行代码

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    int m = 2;
    std::vector<int> v{0, 1, 2, 3};
    std::transform(v.begin(), v.end(), v.begin(),
                   [m](int x){return x % m;});
    for (auto x : v) std::cout << x << '\n';
}
```

- m 按值捕获

- 生成函子大约需要 0.5 行代码

- `std::for_each` 将给定的函数/函子应用于由一对迭代器指定的范围中的每个元素

- `std::for_each` 的定义通常如下所示：

```cpp
template<class InputIterator, class Function>
Function for_each(InputIterator first,
                  InputIterator last, Function func) {
    while (first != last) {
        func(*first);
        ++first;
    }
    return std::move(func);
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(),
                [&prod](int x) ->void{prod *= x;});
    std::cout << prod << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

class cum_prod {
public:
    cum_prod(int& prod_) : prod(prod_) {}
    void operator()(int x) const {prod *= x;}
private:
    int& prod;
};

int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(), cum_prod(prod));
    std::cout << prod << '\n';
}
```

## 产品示例：不使用 Lambda 表达式

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
class cum_prod {
public:
    cum_prod(int& prod_) : prod(prod_) {}
    void operator()(int x) const {prod *= x;}
private:
    int& prod;
};
int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(), cum_prod(prod));
    std::cout << prod << '\n';
}
```

- 生成函子大约需要 8.5 行代码

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
  std::vector<int> v{2, 3, 4};
  int prod = 1;
  std::for_each(v.begin(), v.end(),
                [&prod](int x) ->void{prod *= x;});
  std::cout << prod << '\n';
}
```

- prod 按引用捕获

- 生成函子大约需要 1 行代码

```cpp
double a = 2.14;
double b = 3.14;
double c = 42.0;
```

```cpp
// capture all objects by reference (i.e., a, b, and c)
[&](double x, double y){return a * x + b * y + c;}
```

```cpp
// capture all objects by value (i.e., a, b, and c)
[=](double x, double y){return a * x + b * y + c;}
```

```cpp
// capture all objects by value, except a
// which is captured by reference
[=,&a](double x, double y){return a * x + b * y + c;}
```

```cpp
// capture all objects by reference, except a
// which is captured by value
[&,a](double x, double y){return a * x + b * y + c;}
```

- 可以为闭包类型中的捕获对象指定名称

```cpp
int a = 1;
auto f = [x = a]() { return x; };
```

- 可以捕获表达式的结果（例如，为了执行移动而不是复制，或向闭包类型添加任意新状态）

```cpp
std::vector<int> v(1000, 1);
auto f = [v = std::move(v)] () ->
const std::vector<int>& { return v; };
```

```cpp
#include <iostream>

int main() {
    int x = 0;
    int y = 1;
    auto f = [&count = x, inc = y + 1]() {
        return count += inc;
    };
    std::cout << f() << ' ';
    std::cout << f() << '\n';
}

// output: 2 4
```

## 泛型 Lambda 表达式

- 可以允许编译器推断 Lambda 函数参数的类型

- 生成带有模板化函数调用运算符的闭包类型

- Lambda 表达式参数声明子句中每个出现的 **auto** 对应一个模板类型参数

```cpp
#include <iostream>
#include <complex>
#include <string>

int main() {
    using namespace std::literals;
    auto add = [](auto x, auto y) {return x + y;};
    std::cout << add(1, 2) << ' ' << add(1.0, 2.0) << ' '
              << add(1.0, 2.0i) << ' ' << add("Jell"s, "o"s) << '\n';
}
```

```cpp
#include <iostream>
#include <complex>
#include <string>

struct Add {
    template <class T, class U>
    auto operator() (T x, U y) {return x + y;};
};

int main() {
    using namespace std::literals;
    Add add;
    std::cout << add(1, 2) << ' ' << add(1.0, 2.0) << ' '
              << add(1.0, 2.0i) << ' ' << add("Jell"s, "o"s) << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
  std::vector<int> v{0, 1, 2, 3, 4, 5, 6, 7};
  // sort elements of vector in descending order
  std::sort(v.begin(), v.end(),
      [](auto i, auto j) { return i > j; });
  std::for_each(v.begin(), v.end(),
      [](auto i) { std::cout << i << '\n'; });
}
```

- 闭包类型未命名这一事实在需要引用闭包类型时会造成麻烦

- 有用的语言特性：**auto**、**decltype**

- 有用的库特性：`std::function`

- 闭包可以使用 **auto** 或 `std::function` 存储

- 不捕获的闭包可以通过赋值给函数指针来“存储”

## 使用 auto、decltype 和 std::function

```cpp
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [=](double x){return a * x + b;};
}
int main() {
    // type of f is std::function<double(double)>
    auto f = linear(2.0, -1.0);
    // g has closure type
    auto g = [](double x){return 2.0 * x - 1.0;};
    double (*u)(double) = [](double x){return 2.0 * x - 1.0;};
    // h has same type as g
    decltype(g) h = g;
    for (double x = 0.0; x < 10.0; x += 1.0) {
        std::cout << x << ' ' << f(x) << ' ' << g(x) <<
            ' ' << h(x) << (*u)(x) << '\n';
    }
}
```

- 对 f 应用函数调用运算符比对 g 和 h 慢得多

- 使用 `std::function` 时，被调用函数可能无法内联

- 直接使用函子（通过函数调用运算符）时，内联的可能性很大

- 存储闭包时优先使用 auto 而非 `std::function`

```cpp
#include <iostream>

int main()
{
    int count = 5;
    // Must use mutable in order to be able to
    // modify count member.
    auto get_count = [count]() mutable -> int {
        return count++;
    };

    int c;
    while ((c = get_count()) < 10) {
        std::cout << c << '\n';
    }
}
```

- 除非使用 mutable 关键字，否则 operator() 被声明为 const 成员函数

- const 成员函数不能更改（非静态）数据成员




## constexpr Lambda 表达式

```cpp
#include <iostream>
#include <array>

template <typename T>
constexpr auto multiply_by(T i) {
    return [i](auto j) {return i * j;};
    // OK: lambda is literal type so members
    // are automatically constexpr
}

int main() {
    constexpr auto mult_by_2 = multiply_by(2);
    std::array<int, mult_by_2(8)> a;
    std::cout << a.size() << '\n';
}
```

## 容器的比较仿函数

```cpp
#include <iostream>
#include <vector>
#include <set>

int main() {
   // The following two lines are the only important ones:
   auto cmp = [](int* x, int* y){return *x < *y;};
   std::set<int*, decltype(cmp)> s(cmp);

   // Just for something to do:
   // Print the elements of v in sorted order with
   // duplicates removed.
   std::vector<int> v = {4, 1, 3, 2, 1, 1, 1};
   for (auto& x : v) {
      s.insert(&x);
   }
   for (auto x : s) {
      std::cout << *x << '\n';
   }
}
```

- 请注意 s 不是默认构造的
- 由于闭包类型不可默认构造，以下代码将失败：
  std::set<int*, decltype(cmp)> s;
- 请注意使用 decltype 来指定仿函数的类型

```cpp
#include <iostream>
#include <vector>
#include <functional>

std::vector<int> vec{2000, 4000, 6000, 8000, 10000};
std::function<int(int)> func;

void do_stuff()
{
    int modulus = 10000;
    func = [&](int x){return x % modulus;};
    for (auto x : vec) {
        std::cout << func(x) << '\n';
    }
}

int main()
{
    do_stuff();
    for (auto x : vec) {
        std::cout << func(x) << '\n';
    }
}
```

上述代码存在非常严重的 bug；是什么？

- 如果某些对象按引用捕获，闭包可能持有悬空引用
- 程序员有责任避免此类问题
- 如果不会导致性能问题，可能最好按值捕获（以避免悬空引用的问题）
- 悬空引用示例：

```cpp
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [&](double x){return a * x + b;};
}
int main() {
    auto f = linear(2.0, -1.0);
    // bad things will happen here
    std::cout << f(1.0) << '\n';
}
```

## 第 2.6.1 节

### 参考文献

- 1. Herb Sutter. Lambda 表达式，随处皆是，Professional Developers Conference (PDC)，Redmond, WA, USA，2010 年 10 月 27–29 日。可在线查阅 https://youtu.be/rcgRY7s0A58.
- 2. Herb Sutter. C++0x Lambda 函数，Northwest C++ Users' Group (NWCPP)，Redmond, WA, USA，2011 年 5 月 18 日。可在线查阅 https://vimeo.com/23975522.

## 第 2.7 节

### 类和继承

## 第 2.7.1 节

### 派生类和类层次结构

### 派生类

- 有时，希望表达类之间的共性
- 希望通过添加新成员或替换（即隐藏/重写）现有成员，从现有类创建新类
- 可以通过称为继承的语言特性实现
- 生成一个新类，包含已存在类的所有成员，但特殊成员函数除外（即构造函数、赋值运算符和析构函数）
- 新类称为派生类，原始类称为基类
- 派生类据说从基类继承
- 可以向派生类添加新成员（基类中不存在的成员）
- 可以用新版本隐藏或重写基类中的成员函数
- 指定派生类的语法：
  `class derived_class : base_class_specifiers`
- derived_class 是派生类的名称；base_class_specifiers 提供基类信息

- 可以通过明确识别类之间的关系来更清晰地表达意图
- 可以通过利用现有代码来促进代码复用
- 接口继承：允许通过公共基类提供的接口，使不同的派生类可以互换使用
- 实现继承：通过共享基类提供的功能来节省实现工作

```cpp
#include <string>

class Person {
public:
    Person(const std::string& family_name,
           const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {}
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}

    // ...

private:
    std::string family_name_;
    std::string given_name_;
};
```

```cpp
1 #include <string>
2
3 class Student {
4 public:
5     Student(const std::string& family_name,
6             const std::string& given_name) :
7             family_name_(family_name), given_name_(given_name) {}
8     // NEW
9     std::string family_name() const {return family_name_;}
10    std::string given_name() const {return given_name_;}
11    std::string full_name() const
12    {return family_name_ + ", " + given_name_;}
13    std::string student_id() {return student_id_;} // NEW
14 private:
15    std::string family_name_;
16    std::string given_name_;
17    std::string student_id_; // NEW
18 };
```

```cpp
// 此处包含 Person 类的定义

class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id_(student_id) {}
    std::string student_id() {return student_id_;}
private:
    std::string student_id_;
};
```

### 完整的继承示例

```cpp
#include <string>
class Person {
public:
    Person(const std::string& family_name,
           const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {}
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}
    // ... (包括虚析构函数)
private:
    std::string family_name_;
    std::string given_name_;
};
class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id_(student_id) {}
    std::string student_id() {return student_id_;}
private:
    std::string student_id_;
};
```

### 类层次结构

- 类之间的继承关系形成所谓的类层次结构
- 类层次结构通常由有向（无环）图表示，其中节点对应类，边对应继承关系
- 类定义：
```cpp
class A { /* ... */ };
class B : public A { /* ... */ };
class C : public A { /* ... */ };
class D : public B { /* ... */ };
class E : public B { /* ... */ };
```
- 继承图：
![](img/da2ec4e77cea642206efbf3f8d9a5caf_426_0.png)

### 类定义：

```cpp
class Person { /* ... */ };
class Employee : public Person { /* ... */ };
class Student : public Person { /* ... */ };
class Alumnus : public Person { /* ... */ };
class Faculty : public Employee { /* ... */ };
class Staff : public Employee { /* ... */ };
class Grad : public Student { /* ... */ };
class Undergrad : public Student { /* ... */ };
```

### 继承图：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_427_0.png)

Employee、Student 和 Alumnus 均为 Person；Faculty 和 Staff 均为 Employee；Undergrad 和 Grad 均为 Student

- 此前，介绍了类成员的 **public** 和 **private** 访问说明符
- 在继承的上下文中，另一个访问说明符变得相关，即 **protected**
- 在类的 protected 部分声明的成员只能由以下内容访问：
  - 该类的成员函数和友元；以及
  - *派生类*的成员函数和友元
- protected 成员用于为派生类的开发者提供访问基类某些内部工作机制的途径，而无需将这些内部工作机制暴露给所有人
- 通常，为数据成员使用 protected 访问是不好的主意（原因与为数据成员使用 public 访问通常是不好的主意类似）
- protected 访问通常用于函数成员




## 继承类型

- 就访问保护而言，有三种继承类型：public、protected 和 private
- 这三种继承类型在派生类中可访问的从基类继承的成员的可访问性方面有所不同
- 基类的私有部分在派生类中始终不可访问，无论使用 public、protected 还是 private 继承
- 如果不是这样，所有访问保护都可以简单地通过使用继承来绕过
- 派生类中可访问成员的访问说明符选择如下：

| 基类中的访问说明符 | Public 继承 | Protected 继承 | Private 继承 |
| :--- | :--- | :--- | :--- |
| public | public | protected | private |

## 继承类型（续）

- 对于 struct，默认为 public 继承
- 对于 class，默认为 private 继承
- public 继承和 protected/private 继承有不同的用例，稍后我们将看到

## 继承和成员访问示例

```
class Base {
public:
void f();
protected:
void g();
private:
int x;
};

class Derived_1 : public Base {
// f is public
// g is protected
// x is not accessible from Derived_1
};

class Derived_2 : protected Base {
// f is protected
// g is protected
// x is not accessible from Derived_2
};

class Derived_3 : private Base {
// f is private
// g is private
// x is not accessible from Derived_3
};
```

## Public 继承示例

```
1 class Base {
2 public:
3   void func_1();
4 protected:
5   void func_2();
6 private:
7   int x_;
8 };
9
10 class Derived : public Base {
11 public:
12   void func_3() {
13     func_1(); // OK
14     func_2(); // OK
15     x_ = 0; // ERROR: inaccessible
16   }
17 };
18
19 struct Widget : public Derived {
20   void func_4() { func_2(); } // OK
21 };
22
23 int main() {
24   Derived d;
25   d.func_1(); // OK
26   d.func_2(); // ERROR: inaccessible
27   d.x_ = 0; // ERROR: inaccessible
28 }
```

## Protected 继承示例

```
class Base {
public:
    void func_1();
protected:
    void func_2();
private:
    int x_;
};

class Derived : protected Base {
public:
    void func_3() {
        func_1(); // OK
        func_2(); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4() { func_2(); } // OK
};

int main() {
    Derived d; // OK: defaulted constructor is public
    d.func_1(); // ERROR: inaccessible
    d.func_2(); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

```cpp
1 class Base {
2 public:
3     void func_1();
4 protected:
5     void func_2();
6 private:
7     int x_;
8 };
9
10 class Derived : private Base {
11 public:
12     void func_3() {
13         func_1(); // OK
14         func_2(); // OK
15         x_ = 0; // ERROR: inaccessible
16     }
17 };
18
19 struct Widget : public Derived {
20     void func_4() { func_2(); } // ERROR: inaccessible
21 };
22
23 int main() {
24     Derived d; // OK: defaulted constructor is public
25     d.func_1(); // ERROR: inaccessible
26     d.func_2(); // ERROR: inaccessible
27     d.x_ = 0; // ERROR: inaccessible
28 }
}
```

## Public 继承

- public 继承是传统面向对象编程意义上的继承
- public 继承模拟一种 *is-a* 关系（即，派生类对象是基类对象）
- 最常见的继承形式
- 继承关系对所有代码可见

```
#include <string>

class Person {
public:
    Person(const std::string& family_name, const std::string&
           given_name) : family_name_(family_name),
           given_name_(given_name) {}
    std::string family_name() const
    {return family_name_;}
    std::string given_name() const
    {return given_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}

private:
    std::string family_name_;
    std::string given_name_;
};

class Student : public Person {
public:
    Student(const std::string& family_name, const std::string&
            given_name, const std::string& student_id) :
            Person(family_name, given_name), student_id_(student_id) {}
    std::string student_id() const
    {return student_id_;}

private:
    std::string student_id_;
};
```

- protected 和 private 继承不是传统面向对象编程意义上的继承（即，没有 is-a 关系）
- 实现继承的一种形式
- *以...实现* 关系（即，派生类对象通过基类对象来实现）
- 在 protected 继承的情况下，继承关系仅由派生类及其友元以及类本身及其友元可见
- 在 private 继承的情况下，继承关系仅由类本身及其友元可见（不包括派生类及其友元）
- 除特殊情况外，通常不建议使用继承来实现组合
- private/protected 继承的一个良好用例是基于策略的设计，它利用空基类优化（EBO）

## 基于策略的设计示例：内存使用率低下

```
#include <mutex>

class ThreadSafePolicy {
public:
    void lock() {mutex_.lock();}
    void unlock() {mutex_.unlock();}
private:
    std::mutex mutex_;
};

class ThreadUnsafePolicy {
public:
    void lock() {} // no-op
    void unlock() {} // no-op
};

template<class ThreadSafetyPolicy>
class Widget {
    ThreadSafetyPolicy policy_;
    // ...
};

int main() {
    Widget<ThreadUnsafePolicy> w;
    // w.policy_ has no data members, but
    // sizeof(w.policy_) >= 1
    // inefficient use of memory
}
```

## 基于策略的设计示例：Private 继承和 EBO

```
#include <mutex>

class ThreadSafePolicy {
public:
    void lock() {mutex_.lock();}
    void unlock() {mutex_.unlock();}
private:
    std::mutex mutex_;
};

class ThreadUnsafePolicy {
public:
    void lock() {} // no-op
    void unlock() {} // no-op
};

template<class ThreadSafetyPolicy>
class Widget : ThreadSafetyPolicy {
// ...
};

int main() {
    Widget<ThreadUnsafePolicy> w;
    // empty-base optimization (EBO) can be applied
    // no memory overhead for no-op thread-safety policy
}
```

## 继承和构造函数

- 默认情况下，构造函数不被继承
- 通常，派生类会引入基类中没有的新数据成员
- 由于基类构造函数无法初始化派生类的数据成员，因此默认从基类继承构造函数是个坏主意（例如，可能导致数据成员未初始化）
- 但是，在某些情况下，基类构造函数可能足以初始化派生类对象
- 在这种情况下，可以使用 using 语句继承所有非特殊的基类构造函数
- 特殊构造函数（即默认构造函数、拷贝构造函数和移动构造函数）不能被继承
- 使用 using 语句要继承的构造函数仍可能被派生类中的构造函数隐藏

```cpp
class Base {
public:
    Base() : i_(0.0), j_(0) {}
    Base(int i) : i_(i), j_(0) {}
    Base(int i, int j) : i_(i), j_(j) {}
    // ... (other non-constructor members)
private:
    int i_, j_;
};

class Derived : public Base {
public:
    // inherit non-special constructors from Base
    // (default constructor not inherited)
    using Base::Base;
    // default constructor is implicitly declared and
    // not inherited
};

int main() {
    Derived a;
    // invokes non-inherited Derived::Derived()
    Derived b(42, 42);
    // invokes inherited Base::Base(int, int)
}
```

## 继承构造函数示例

```
class Base {
public:
    Base() : i_(0), j_(0), k_(0) {}
    Base(int i, int j) : i_(i), j_(j), k_(0) {}
    Base(int i, int j, int k) : i_(i), j_(j), k_(k) {}
    // ... (other non-constructor members)
private:
    int i_, j_, k_;
};

class Derived : public Base {
public:
    // inherit non-special constructors from Base
    // (default constructor not inherited)
    using Base::Base;
    // following constructor hides inherited constructor
    Derived(int i, int j, int k) : Base(-i, -j, -k) {}
    // no implicitly-generated default constructor
};

int main() {
    Derived b(1, 2);
    // invokes inherited Base::Base(int, int)
    Derived c(1, 2, 3);
    // invokes Derived::Derived(int, int, int)
    // following would produce compile-time error:
    // Derived a; // ERROR: no default constructor
}
```




## 继承、赋值运算符和析构函数

- 默认情况下，赋值运算符不被继承（原因与构造函数的情况类似）
- 可以使用 *using* 语句继承所有非特殊基类赋值运算符
- 拷贝和移动赋值运算符不能被继承
- 通过 *using* 语句要继承的赋值运算符仍可能被派生类中的赋值运算符隐藏
- 不能继承析构函数

```cpp
class Base {
public:
    explicit Base(int i) : i_(i) {}
    Base& operator=(int i) {
        i_ = i;
        return *this;
    }
    // ...
private:
    int i_;
};

class Derived : public Base {
public:
    // inherit non-special constructors
    using Base::Base;
    // inherit non-special assignment operators
    using Base::operator=;
    // ...
};

int main() {
    Derived d(0);
    // invokes inherited Base::Base(int)
    d = 42;
    // invokes inherited Base::operator=(int)
}
```

- 对象构造期间，其所有基类对象首先被构造
- 构造顺序：
  1. 按类型定义中从左到右列出的基类对象
  2. 按类型定义中从上到下列出的数据成员
  3. 构造函数体
- 析构顺序是构造顺序的精确逆序，即：
  1. 析构函数体
  2. 按类型定义中从下到上列出的数据成员
  3. 按类型定义中从右到左列出的基类对象

```cpp
#include <vector>
#include <string>
class Base {
public:
    Base(int n) : v_(n, 0) {}
    // ...
private:
    std::vector<char> v_;
};
class Derived : public Base {
public:
    Derived(const std::string& s) : Base(1024), s_(s)
    { i_ = 0; }
    // ...
private:
    std::string s_;
    int i_;
};
int main() {
    Derived d("hello");
}
```

Derived 构造函数的构造顺序：1) 基类对象，2) 数据成员 s_，3) Derived 构造函数体（初始化数据成员 i_）

可以在派生类中提供成员函数的新版本以隐藏基类中的原始函数

```cpp
#include <iostream>

class Fruit {
public:
    void print() const { std::cout << "fruit\n"; }
};

class Apple : public Fruit {
public:
    void print() const { std::cout << "apple\n"; }
};

class Banana : public Fruit {
public:
    void print() const { std::cout << "banana\n"; }
};

int main() {
    Fruit f;
    Apple a;
    Banana b;
    f.print(); // calls Fruit::print
    a.print(); // calls Apple::print
    b.print(); // calls Banana::print
}
```

## 向上转型

- 派生类对象始终包含基类子对象
- 给定派生类对象的引用或指针，可能希望找到对应基类对象的引用或指针
- 向上转型：将派生类指针或引用转换为基类指针或引用
- 向上转型允许我们将派生类对象视为基类对象
- 向上转型始终是安全的，因为它不会导致类型不正确（因为每个派生类对象也是基类对象）
- 只要目标类型可访问，就可以不使用显式类型转换运算符进行向上转型；C 风格转换可用于绕过访问保护（尽管不推荐）
- 示例：

```cpp
class Base { /* ... */ };
class Derived : public Base { /* ... */ };
void func() {
    Derived d;
    Base* bp = &d;
}
```

## 向下转型

- 向下转型：将基类指针或引用转换为派生类指针或引用
- 向下转型允许我们强制将基类对象视为派生类对象
- 向下转型并不总是安全的（因为并非每个基类对象必然也是派生类对象）
- 只有在已知对象实际具有派生类型时才能进行向下转型（dynamic_cast 的情况除外）
- 向下转型始终需要显式转换（例如 static_cast，用于多态情况下动态检查转换的 dynamic_cast，或 C 风格转换）
- 示例：

```cpp
class Base { /* ... (nonpolymorphic) */ };
class Derived : public Base { /* ... */ };
void func() {
    Derived d;
    Base* bp = &d;
    Derived* dp = static_cast<Derived*>(bp);
}
```

## 向上转型/向下转型示例

```cpp
class Base { /* ... (nonpolymorphic) */ };

class Derived : public Base { /* ... */ };

int main() {
    Base b;
    Derived d;
    Base* bp = nullptr;
    Derived* dp = nullptr;
    bp = &d;
    // OK: upcast does not require explicit cast
    dp = bp;
    // ERROR: downcast requires explicit cast
    dp = static_cast<Derived*>(bp);
    // OK: downcast with explicit cast and
    // pointer (bp) refers to Derived object
    Base& br = d;
    // OK: upcast does not require explicit cast
    Derived& dr1 = *bp;
    // ERROR: downcast requires explicit cast
    Derived& dr2 = *static_cast<Derived*>(bp);
    // OK: downcast with explicit cast and
    // object (*bp) is of Derived type
    dp = static_cast<Derived*>(&b);
    // BUG: pointer (&b) does not refer to Derived object
}
```

```cpp
class Base { /* ... */ };

class Derived : public Base { /* ... ... */ };

void func_1(Base& b) { /* ... */ }

void func_2(Base* b) { /* ... ... */ }

int main() {
    Base b;
    Derived d;
    func_1(b);
    func_1(d); // OK: Derived& upcast to Base&
    func_2(&b);
    func_2(&d); // OK: Derived* upcast to Base*
}
```

## 非多态行为

```cpp
#include <iostream>
#include <string>

class Person {
public:
    Person(const std::string& family, const std::string& given) :
        family_(family), given_(given) {}
    void print() const {
        std::cout << "person: " << family_ << ','
                  << given_ << '\n';
    }
protected:
    std::string family_; // family name
    std::string given_; // given name
};

class Student : public Person {
public:
    Student(const std::string& family, const std::string& given,
            const std::string& id) : Person(family, given), id_(id) {}
    void print() const {
        std::cout << "student: " << family_ << ','
                  << given_ << ", " << id_ << '\n';
    }
private:
    std::string id_; // student ID
};

void processPerson(const Person& p) {
    p.print(); // always calls Person::print
    // ...
}

int main() {
    Person p("Ritchie", "Dennis");
    Student s("Doe", "John", "12345678");
    processPerson(p); // invokes Person::print
    processPerson(s); // invokes Person::print
}
```

如果 `processPerson` 调用与函数参数 `p` 所引用对象的 *实际* 类型对应的 `print` 版本就好了

- 对象切片：将派生类对象复制或移动到基类对象（例如在构造或赋值期间），在此过程中丢失部分信息
- 示例：

```cpp
class Base {
  // ...
  int x_;
};
class Derived : public Base {
  // ...
  int y_;
};
int main() {
  Derived d1, d2;
  Base b = d1;
  // slicing occurs
  Base& r = d1;
  r = d2;
  // more treacherous case of slicing
  // slicing occurs
  // d1 now contains mixture of d1 and d2
  // (i.e., base part of d2 and derived part of d1)
}
```

## 继承与重载

- 函数不跨作用域重载
- 可以使用 *using* 语句将基类成员引入作用域以进行重载

## 继承与重载示例

```cpp
#include <iostream>

class Base {
public:
    double f(double d) const { return d; }
    // ...
};

class Derived : public Base {
public:
    int f(int i) const { return i; }
    // ...
};

int main() {
    Derived d;
    std::cout << d.f(0) << '\n';
    // calls Derived::f(int) const
    std::cout << d.f(0.5) << '\n';
    // calls Derived::f(int) const; probably not intended
    Derived* dp = &d;
    std::cout << dp->f(0) << '\n';
    // calls Derived::f(int) const
    std::cout << dp->f(0.5) << '\n';
    // calls Derived::f(int) const; probably not intended
}
```

```cpp
#include <iostream>

class Base {
public:
    double f(double d) const { return d; }
    // ...
};

class Derived : public Base {
public:
    using Base::f; // bring Base::f into scope
    int f(int i) const { return i; }
    // ...
};

int main() {
    Derived d;
    std::cout << d.f(0) << '\n';
    // calls Derived::f(int) const
    std::cout << d.f(0.5) << '\n';
    // calls Base::f(double) const
    Derived* dp = &d;
    std::cout << dp->f(0) << '\n';
    // calls Derived::f(int) const
    std::cout << dp->f(0.5) << '\n';
    // calls Base::f(double) const
}
```




- 模板中的名称查找分为两个阶段：
  - 1 在模板定义时
  - 2 在模板实例化时

- 在模板定义时，编译器解析模板并查找任何非依赖名称

- 非依赖名称查找的结果在模板的所有实例化中必须相同（因为，按定义，非依赖名称不依赖于模板参数）

- 在模板实例化时，编译器查找任何依赖名称

- 依赖名称查找的结果在不同的模板实例化之间可能不同（因为，按定义，依赖名称依赖于模板参数）

- 两阶段名称查找可能以有时会导致代码中出现意外问题的方式与继承交互

- 可能需要添加“this->”或使用 using 语句使名称变为依赖名称（否则它将是非依赖名称）

```cpp
#include <iostream>

template <class T>
struct Base {
    using Real = T;
    Base(Real x_ = Real()) : x(x_) {}
    void f() {std::cout << x << "\n";};
    Real x;
};

template <class T>
struct Derived : Base<T> {
    Derived(Real y_ = Real()) : y(y_) {}
    // ERROR: Real (which is nondependent and looked up at
    // template definition time) is assumed to be defined
    // outside class
    void g() {
        x = y;
        // ERROR: x assumed to be object outside class
        f();
        // ERROR: f assumed to be function outside class
    }
    Real y;
};

int main() {
    Derived<double> w(0.0);
    w.g();
}
```

## 名称查找示例（正确代码）

```cpp
#include <iostream>

template <class T>
struct Base {
    using Real = T;
    Base(Real x_ = Real()) : x(x_) {}
    void f() {std::cout << x << "\n";}
    Real x;
};

template <class T>
struct Derived : Base<T> {
    using Real = typename Base<T>::Real;
    // OK: Base<T>::Real dependent
    Derived(Real y_ = Real()) : y(y_) {}
    void g() {
        this->x = y; // OK: this->x dependent
        this->f(); // OK: this->f() dependent
    }
    Real y;
};

int main() {
    Derived<double> w(0.0);
    w.g();
}
```

## 第 2.7.2 节

## 虚函数和运行时多态

- 多态的特征是能够在不同的上下文中为某事物赋予不同的含义

- 发生在运行时的多态称为运行时多态（也称为动态多态）

- 在继承的上下文中，运行时多态的关键类型是多态函数调用（也称为动态分派）

- 当两个类之间存在继承关系时，对象的引用或指针的类型可能与引用或指针所引用对象的实际动态（即运行时）类型不符

- 也就是说，类型 T 的引用或指针实际上可能引用类型 D 的对象，其中 D 是直接或间接从 T 派生的

- 通过指针或引用调用成员函数时，可能希望实际调用的函数由指针或引用所引用对象的动态类型决定

- 具有此属性的函数调用称为多态

## 虚函数

- 在类层次结构的上下文中，多态函数调用通过使用虚函数实现

- 虚函数是具有多态行为的成员函数

- 当通过引用或指针调用虚函数时，实际调用的函数将由被引用对象的动态类型决定

- 要使成员函数成为虚函数，在函数声明中添加关键字 virtual

- 示例：

```cpp
class Base {
public:
    virtual void func(); // virtual function
    // ...
};
```

## 虚函数（续）

- 一旦函数被声明为虚函数，它将在所有派生类中*自动*成为虚函数，无论在派生类中是否使用 **virtual** 关键字

- 因此，在派生类中不需要重复 **virtual** 限定符（而且也许最好不要这样做）

- 虚函数必须在首次声明它的类中定义，除非是纯虚函数（稍后将讨论）

- 派生类从其基类继承每个虚函数的定义，但可以用新定义覆盖每个虚函数

- 派生类中与基类虚函数具有相同名称和相同参数类型集的函数将覆盖基类版本的虚函数

```cpp
#include <iostream>
#include <string>

class Person {
public:
    Person(const std::string& family, const std::string& given) :
    family_(family), given_(given) {}
    virtual void print() const
    { std::cout << "person: " << family_ << ',' << given_ << '\n'; }
protected:
    std::string family_; // family name
    std::string given_; // given name
};

class Student : public Person {
public:
    Student(const std::string& family, const std::string& given,
    const std::string& id) : Person(family, given), id_(id) {}
    void print() const {
    std::cout << "student: " << family_ << ',' << given_ << ',' << id_ << '\n';
    }

private:
    std::string id_; // student ID
};

void processPerson(const Person& p) {
    p.print(); // polymorphic function call
    // ...
}

int main() {
    Person p("Ritchie", "Dennis");
    Student s("Doe", "John", "12345678");
    processPerson(p); // invokes Person::print
    processPerson(s); // invokes Student::print
}
```

- 查看派生类的代码时，通常无法确定成员函数是否旨在覆盖基类（或其某个基类）中的虚函数

- 有时会导致错误，程序员期望成员函数覆盖虚函数，但该函数并非虚函数

- **override** 限定符用于指示成员函数预期覆盖父类中的虚函数；必须出现在函数声明的末尾

- 示例：

```cpp
class Person {
public:
    virtual void print() const;
    // ...
};

class Employee : public Person {
public:
    void print() const override; // must be virtual
    // ...
};
```

## 覆盖控制：final 限定符

- 有时，可能希望防止在任何后续派生类中进一步覆盖虚函数

- 向虚函数声明添加 **final** 限定符可防止函数在任何后续派生类中被覆盖

- 防止进一步覆盖有时可以允许编译器进行更好的优化（例如，通过去虚拟化）

- 示例：

```cpp
class A {
public:
    virtual void doStuff();
    // ...
};

class B : public A {
public:
    void doStuff() final; // prevent further overriding
    // ...
};

class C : public B {
public:
    void doStuff(); // ERROR: cannot override
    // ...
};
```

```cpp
class Worker {
public:
    virtual void prepareEnvelope();
    // ...
};

class SpecialWorker : public Worker {
public:
    // prevent overriding function responsible for
    // overall envelope preparation process
    // but allow functions for individual steps in
    // process to be overridden
    void prepareEnvelope() final {
        stuffEnvelope(); // step 1
        lickEnvelope(); // step 2
        sealEnvelope(); // step 3
    }
    virtual void stuffEnvelope();
    virtual void lickEnvelope();
    virtual void sealEnvelope();
    // ...
};
```

- 除在非常罕见的情况外，类层次结构中的析构函数需要是虚函数

- 否则，通过基类指针/引用调用析构函数将只销毁对象的基类部分，而留下派生类对象的其余部分未被触动

- 通常，在构造函数或析构函数内部调用虚函数是个坏主意

- 对象的动态类型在构造过程中会发生变化，并在销毁过程中再次发生变化

- 虚函数的最终覆盖函数将取决于在层次结构中的哪个位置进行虚函数调用

- 当执行构造函数/析构函数时，对象恰好是该类型，永远不是从它派生的类型

- 虽然构造和销毁期间虚函数调用的语义定义明确，但很容易编写出实际覆盖函数不是预期的代码（甚至可能是纯虚函数）




## 带有非虚析构函数的问题代码

```cpp
class Base {
public:
    Base() {}
    ~Base() {} // non-virtual destructor
    // ...
};

class Derived : public Base {
public:
    Derived() : buffer_(new char[10'000]) {}
    ~Derived() { delete[] buffer_; }
    // ...
private:
    char* buffer_;
};

void process(Base* bp) {
    // ...
    delete bp; // always invokes only Base::~Base
}

int main() {
    process(new Base);
    process(new Derived); // leaks memory
}
```

```cpp
1 class Base {
2 public:
3     Base() {}
4     virtual ~Base() {} // virtual destructor
5     // ...
6 };
7
8 class Derived : public Base {
9 public:
10     Derived() : buffer_(new char[10'000]) {}
11     ~Derived() { delete[] buffer_; }
12     // ...
13 private:
14     char* buffer_;
15 };
16
17 void process(Base* bp) {
18     // ...
19     delete bp; // invokes destructor polymorphically
20 }
21
22 int main() {
23     process(new Base);
24     process(new Derived);
25 }
```

## 防止创建派生类

- 在某些情况下，可能希望防止从类派生
- 语言提供了实现此目的的手段
- 在类/结构体声明中，在类名后可以添加关键字 **final** 以防止从类派生
- 示例：

```cpp
class Widget final { /* ... */ };
class Gadget : public Widget { /* ... */ };
// ERROR: cannot derive from Widget
```

- 可能希望防止从具有非虚析构函数的类派生
- 防止派生有时还可以促进更好的编译器优化（例如，通过去虚拟化）
- 可能希望防止派生，以便对象可以安全地复制而无需担心对象切割

## 协变返回类型

- 在某些特殊情况下，语言允许放宽重写函数 f 的类型必须与其重写的虚函数 f 的类型相同的规则
- 特别是，放宽了返回类型必须相同的要求
- 派生类函数的返回类型可以是基类函数返回类型的派生类型（直接或间接）
- 这种对返回类型的放宽更正式地称为协变返回类型
- 指针返回类型的情况：如果原始返回类型为 B*，重写函数的返回类型可以是 D*，前提是 B 是 D 的公有基类（即，可以返回更派生类型的指针）
- 引用返回类型的情况：如果原始返回类型为 B&（或 B&&），重写函数的返回类型可以是 D&（或 D&&），前提是 B 是 D 的公有基类（即，可以返回更派生类型的引用）
- 有时可以利用协变返回类型来避免类型转换的需要

```cpp
class Base {
public:
    virtual Base* clone() const {
        return new Base(*this);
    }
    // ...
};

class Derived : public Base {
public:
    // use covariant return type
    Derived* clone() const override {
        return new Derived(*this);
    }
    // ...
};

int main() {
    Derived* d = new Derived;
    Derived* d2 = d->clone();
    // OK: return type is Derived*
    // without covariant return type, would need cast:
    // Derived* d2 = static_cast<Derived*>(d->clone());
}
```

- 有时希望要求派生类重写虚函数
- 纯虚函数：必须在每个派生类中重写的虚函数
- 要将虚函数声明为纯虚函数，在声明末尾添加“= 0”
- 示例：

```cpp
class Widget {
public:
    virtual void doStuff() = 0; // pure virtual
    // ...
};
```

- 纯虚函数仍然可以定义，尽管可能仅在虚析构函数的情况下有用

- 具有一个或多个纯虚函数的类称为抽象类
- 不能直接实例化抽象类的对象（只能将其用作基类对象）
- 从抽象类派生的类不需要重写其所有纯虚方法
- 不重写抽象基类所有纯虚方法的类也将是抽象类
- 最常见的是，抽象类没有状态（即，数据成员）并用于提供接口，这些接口可以被其他类继承
- 如果类没有纯虚函数但希望它是抽象类，可以将析构函数设为纯虚函数（但必须提供析构函数的定义，因为派生类会调用它）

## 抽象类示例

```cpp
#include <cmath>

class Shape {
public:
    virtual bool isPolygon() const = 0;
    virtual float area() const = 0;
    virtual ~Shape() {};
};

class Rectangle : public Shape {
public:
    Rectangle(float w, float h) : w_(w), h_(h) {}
    bool isPolygon() const override {return true;}
    float area() const override {return w_ * h_;}

private:
    float w_; // width of rectangle
    float h_; // height of rectangle
};

class Circle : public Shape {
public:
    Circle(float r) : r_(r) {}
    float area() const override {return M_PI * r_ * r_;}
    bool isPolygon() const override {return false;}

private:
    float r_; // radius of circle
};
```

```cpp
class Abstract {
public:
    virtual ~Abstract() = 0; // pure virtual destructor
    // ... (no other virtual functions)
};

inline Abstract::~Abstract()
{ /* possibly empty */ }
```

## dynamic_cast 运算符

- 在继承层次结构中，通常需要进行向上转型和向下转型（以及横向转型）
- dynamic_cast 可用于安全地对类的指针和引用执行类型转换
- 语法：dynamic_cast<T>(expr)
- 涉及的类型必须是多态的（即，至少有一个虚函数）
- 检查关于类型的运行时信息，以确定是否可以安全地执行转换
- 如果转换有效（即，expr 可以有效地转换为 T），则将 expr 转换为类型 T 并返回结果
- 如果转换无效，转换失败
- 如果 expr 是指针类型，失败时返回 nullptr
- 如果 expr 是引用类型，失败时会抛出 std::bad_cast 异常（异常将在后面讨论）

```cpp
#include <cassert>

class Base {
public:
    virtual void doStuff() { /* ... */ };
    // ...
};

class Derived1 : public Base { /* ... */ };
class Derived2 : public Base { /* ... */ };

bool isDerived1(Base& b) {
    return dynamic_cast<Derived1*>(&b) != nullptr;
}

int main() {
    Base b;
    Derived1 d1;
    Derived2 d2;
    assert(isDerived1(b) == false);
    assert(isDerived1(d1) == true);
    assert(isDerived1(d2) == false);
}
```

## 运行时多态的代价

- 通常，运行时多态并非没有运行时代价，无论是时间还是内存方面
- 在某些情况下，代价可能很大
- 通常，虚函数使用虚函数表实现
- 每个多态类都有一个包含该类所有虚函数指针的虚函数表
- 每个多态类对象都有一个指向虚函数表的指针
- 存储虚函数表以及每个多态对象中表指针的内存代价
- 在大多数情况下，编译器无法内联虚函数调用，因为要调用的函数直到运行时才能确定
- 每个虚函数调用都是通过指针进行的，这增加了开销

- 当在编译时知道派生类型时，可能希望获得类似虚函数的行为但没有运行时代价（通过在编译时而非运行时执行绑定）
- 可以使用一种称为奇异递归模板模式（CRTP）的技术来实现
- 类 Derived 从使用 Derived 本身作为模板参数的类模板实例化派生
- 示例：

```cpp
template <class Derived>
class Base {
  // ...
};

class Derived : public Base<Derived> {
  // ...
};
```

```cpp
#include <iostream>

template <class Derived>
class Base {
public:
    void interface() {
        std::cout << "Base::interface called\n";
        static_cast<Derived*>(this)->implementation();
    }
    // ...
};

class Derived : public Base<Derived> {
public:
    void implementation() {
        std::cout << "Derived::implementation called\n";
    }
    // ...
};

int main() {
    Derived d;
    d.interface();
    // calls Base::interface which, in turn, calls
    // Derived::implementation
    // no virtual function call, however
}
```





```cpp
class TreeNode {
public:
enum Kind { RED, BLACK }; // kinds of nodes
TreeNode *left(); // get left child node
TreeNode *right(); // get right child node
Kind kind(); // get kind of node
// ...
};
template <class Derived>
class GenericVisitor {
public:
void visit_preorder(TreeNode* node) {
if (node) {
process_node(node);
visit_preorder(node->left());
visit_preorder(node->right());
}
}
void visit_inorder(TreeNode* node) { /* ... */ }
void visit_postorder(TreeNode* node) { /* ... */ }
void process_red_node(TreeNode* node) { /* ... */ }
void process_black_node(TreeNode* node) { /* ... */ };
private:
Derived& derived() { return *static_cast<Derived*>(this); }
void process_node(TreeNode* node) {
if (node->kind() == TreeNode::RED) {
derived().process_red_node(node);
} else {
derived().process_black_node(node);
}
}
};
class SpecialVisitor : public GenericVisitor<SpecialVisitor> {
public:
void process_red_node(TreeNode* node) { /* ... */ }
};
int main() { SpecialVisitor v; }
```

```cpp
1 #include <cassert>
2
3 template<class Derived>
4 struct Comparisons {
5     friend bool operator==(const Comparisons<Derived>& x,
6                  const Comparisons<Derived>& y) {
7         const Derived& xr = static_cast<const Derived&>(x);
8         const Derived& yr = static_cast<const Derived&>(y);
9         return !(xr < yr) && !(yr < xr);
10     }
11     // operator!= and others
12 };
13
14 class Widget : public Comparisons<Widget> {
15 public:
16     Widget(bool b, int i) : b_(b), i_(i) {}
17     friend bool operator<(const Widget& x, const Widget& y)
18     {return x.i_ < y.i_;}
19 private:
20     bool b_;
21     int i_;
22 };
23
24 int main() {
25     Widget w1(true, 1);
26     Widget w2(false, 1);
27     assert(w1 == w2);
28 }
```

## CRTP 示例：对象计数

```cpp
#include <iostream>
#include <cstddef>

template <class T>
class Counter {
public:
    Counter() {++count_;}
    Counter(const Counter&) {++count_;}
    ~Counter() {--count_;}

    static std::size_t howMany() {return count_;}

private:
    static std::size_t count_;
};

template <class T>
std::size_t Counter<T>::count_ = 0;

// inherit from Counter to count objects
class Widget: private Counter<Widget> {
public:
    using Counter<Widget>::howMany;
    // ...
};

int main() {
    Widget w1; int c1 = Widget::howMany();
    Widget w2, w3; int c2 = Widget::howMany();
    std::cout << c1 << ' ' << c2 << '\n';
}
```

## 第 2.7.3 节

### 多重继承与虚拟继承

- 语言允许派生类从多个基类继承
- 多重继承（MI）：从多个基类派生
- 尽管多重继承并非大多数问题的最佳解决方案，但确实有一些令人信服的用例
- 一个令人信服的用例是通过从没有数据成员的抽象基类派生来继承接口
- 当被滥用时，多重继承可能导致非常晦涩难懂的代码
- 在多重继承上下文中，可能会出现命名歧义
- 例如，如果类 Derived 从类 Base1 和 Base2 继承，而这两个类都有一个名为 x 的成员，那么在某些上下文中名称 x 可能会产生歧义
- 可以使用作用域解析运算符来解决名称歧义

```cpp
class Base1 {
public:
    void func();
// ...
};

class Base2 {
    void func();
// ...
};

class Derived : public Base1, public Base2 {
public:
// ...
};

int main() {
    Derived d;
    d.func(); // ERROR: ambiguous function call
    d.Base1::func(); // OK: invokes Base1::func
    d.Base2::func(); // OK: invokes Base2::func
}
```

## 多重继承示例

```cpp
class Input_stream {
public:
    virtual ~Input_stream() {}
    virtual int read_char() = 0;
    virtual int read(char* buffer, int size) = 0;
    virtual bool is_input_ready() const = 0;
    // ...(all pure virtual, no data)
};

class Output_stream {
public:
    virtual ~Output_stream() {}
    virtual int write_char(char c) = 0;
    virtual int write(char* buffer, int size) = 0;
    virtual int flush_output() = 0;
    // ... (all pure virtual, no data)
};

class Input_output_stream : public Input_stream,
    public Output_stream {
    // ...
};
```

- 使用多重继承可能导致所谓的可怕的菱形场景
- 可怕的菱形继承模式具有以下形式：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_490_0.png)

- 类 D 将有两个类 A 的子对象，因为类 D（间接地）从类 A 继承了两次
- 如上述情况可能不受欢迎，并且通常是设计不佳的迹象

```cpp
class Base {
public:
// ...
protected:
int data_;
};

class D1 : public Base { /* ... */ };

class D2 : public Base { /* ... */ };

class Join : public D1, public D2 {
public:
void method() {
data_ = 1; // ERROR: ambiguous
D1::data_ = 1; // OK: unambiguous
}
};

int main() {
Join* j = new Join();
Base* b;
b = j; // ERROR: ambiguous
b = static_cast<D1*>(j); // OK: unambiguous
}
```

- 使用多重继承时，可能希望确保基类对象的只有一个实例出现在派生类对象中
- **虚拟基类**：即使从多个路径派生，在派生类中也只包含一次的基类
- **虚拟继承**：当派生类从虚拟基类继承时
- 虚拟继承可以用于避免像可怕的菱形模式这样的情况
- 构造顺序：虚拟基类首先按深度优先从左到右遍历基类图构造，其中从左到右指的是基类名称出现的顺序

```cpp
class Base {
public:
// ...
protected:
int data_;
};

class D1 : public virtual Base { /* ... */ };

class D2 : public virtual Base { /* ... */ };

class Join : public D1, public D2 {
public:
void method() {
data_ = 1; // OK: unambiguous
}
};

int main() {
Join* j = new Join();
Base* b = j; // OK: unambiguous
}
```

## 第 2.7.4 节

### 参考文献

- 1. N. Meyers. C++ 的空基类优化。Dr. Dobb's Journal, Aug. 1997. Available online at http://www.cantrip.org/emptyopt.html.
- 2. J. O. Coplien. 奇异递归模板模式。C++ Report, pages 24–27, Feb. 1995.
- 3. S. Meyers. 在 C++ 中计数对象。C++ User's Journal, Apr. 1998. Available online at http://www.drdobbs.com/cpp/counting-objects-in-c/184403484.
- 4. A. Nasonov. 奇异递归模板模式的更好封装。Overload, 70:11–13, Dec. 2005.

## 第 2.8 节

### C++ 标准库

- C++ 标准库提供了大量功能（比 C 标准库多几个数量级）
- 使用 std 命名空间（以避免命名冲突）
- 值得花精力熟悉库中的所有功能，以避免不必要地编写代码

- 功能可以分为以下子库：
  - 1. 语言支持库（例如，异常、内存管理）
  - 2. 诊断库（例如，断言、异常、错误代码）
  - 3. 通用实用程序库（例如，函数对象、日期/时间）
  - 4. 字符串库（例如，C++ 和 C 风格字符串）
  - 5. 本地化库（例如，日期/时间格式化和解析、字符分类）
  - 6. 容器库（例如，序列容器和关联容器）
  - 7. 迭代器库（例如，流迭代器）
  - 8. 算法库（例如，搜索、排序、合并、集合操作、堆操作、最小值/最大值）
  - 9. 数值库（例如，复数、数学函数）
  - 10. 输入/输出（I/O）库（例如，流）
  - 11. 正则表达式库（例如，正则表达式匹配）
  - 12. 原子操作库（例如，原子类型、栅栏）
  - 13. 线程支持库（例如，线程、互斥量、条件变量、futures）





## 语言支持库

| 头文件 | 描述 |
| --- | --- |
| cstdlib | 运行时支持，类似于 C 中的 stdlib.h（例如，exit） |
| limits | 基本类型的属性（例如，numeric_limits） |
| exception | 异常处理支持（例如，set_terminate, current_exception） |
| initializer_list | initializer_list 类模板 |

## 诊断库

| 头文件 | 描述 |
| --- | --- |
| cassert | 断言（例如，assert） |
| stdexcept | 预定义的异常类型（例如，invalid_argument, domain_error, out_of_range） |

## 通用实用库

| 头文件 | 描述 |
| :--- | :--- |
| utility | 基本函数和类模板（例如，swap, move, pair） |
| memory | 内存管理（例如，unique_ptr, shared_ptr, addressof） |
| functional | 函数对象（例如，less, greater） |
| type_traits | 类型特征（例如，is_integral, is_reference） |
| chrono | 时钟（例如，system_clock, steady_clock, high_resolution_clock） |

## 字符串库

| 头文件 | 描述 |
| :--- | :--- |
| string | C++ 字符串类（例如，string） |
| cstring | C 风格字符串，类似于 C 中的 string.h（例如，strlen） |
| cctype | 字符分类，类似于 C 中的 ctype.h（例如，isdigit, isalpha） |

## 容器、迭代器和算法库

| 头文件 | 描述 |
|---|---|
| `array` | `array` 类 |
| `vector` | `vector` 类 |
| `deque` | `deque` 类 |
| `list` | `list` 类 |
| `set` | set 类（即，set, multiset） |
| `map` | map 类（即，map, multimap） |
| `unordered_set` | unordered set 类（即，unordered_set, unordered_multiset） |
| `unordered_map` | unordered map 类（即，unordered_map, unordered_multimap） |
| `iterator` | 迭代器（例如，reverse_iterator, back_inserter） |
| `algorithm` | 算法（例如，min, max, sort） |
| `forward_list` | `forward_list` 类 |

## 数值库

| 头文件 | 描述 |
| :--- | :--- |
| `cmath` | C 数学库，类似于 C 中的 `math.h`（例如，`sin`, `cos`） |
| `complex` | 复数（例如，`complex`） |
| `numeric` | 泛化数值运算（例如，`gcd`, `lcm`, `inner_product`） |
| `random` | 随机数生成（例如，`uniform_int_distribution`, `uniform_real_distribution`, `normal_distribution`） |

## I/O 库

| 头文件 | 描述 |
| :--- | :--- |
| iostream | iostream 对象（例如，cin, cout, cerr） |
| istream | 输入流（例如，istream） |
| ostream | 输出流（例如，ostream） |
| ios | 流的基类和其他声明（例如，ios_base, hex, fixed） |
| fstream | 文件流（例如，fstream） |
| sstream | 字符串流（例如，stringstream） |
| iomanip | 操纵符（例如，setw, setprecision） |

## 正则表达式库

| 头文件 | 描述 |
| :--- | :--- |
| regex | 正则表达式（例如，basic_regex） |

## 原子操作和线程支持库

| 头文件 | 描述 |
| :--- | :--- |
| atomic | 原子操作（例如，atomic） |
| thread | 线程（例如，thread） |
| mutex | 互斥量（例如，mutex, recursive_mutex, timed_mutex） |
| condition_variable | 条件变量（例如，condition_variable） |
| future | future（例如，future, shared_future, promise） |

## 第 2.8.1 节

### 容器、迭代器和算法

- C++ 标准库的很大一部分是称为标准模板库（STL）的类/函数模板集合
- STL 由三个基本构建块组成：
  1. 容器
  2. 迭代器
  3. 算法
- 容器存储要处理的元素（例如，vector）
- 迭代器允许访问要处理的元素（这些元素通常，但不一定，在容器中）
- 算法执行实际处理（例如，search, sort）

### 容器

- 容器：表示元素集合/序列的类
- 通常容器类是模板类
- 序列容器：每个元素都有特定位置的集合，该位置取决于插入的时间和位置
- 序列容器示例包括：
  - array（固定大小数组）
  - vector（动态大小数组）
  - list（双向链表）
- 有序/无序关联容器：元素位置取决于其值或关联键以及某些预定义的排序/哈希标准的集合
- 关联容器示例包括：
  - set（唯一键的集合，按键排序）
  - map（键值对的集合，按键排序，键唯一）

### 序列容器

| 名称 | 描述 |
| --- | --- |
| array | 固定大小数组 |
| vector | 动态大小数组 |
| deque | 双端队列 |
| forward_list | 单向链表 |
| list | 双向链表 |

### 容器适配器

| 名称 | 描述 |
| --- | --- |
| stack | 栈 |
| queue | FIFO 队列 |
| priority_queue | 优先队列 |

### 有序关联容器

| 名称 | 描述 |
| :--- | :--- |
| set | 唯一键的集合，按键排序 |
| map | 键值对的集合，按键排序，键唯一 |
| multiset | 键的集合，按键排序，允许重复键 |
| multimap | 键值对的集合，按键排序，允许重复键 |

### 无序关联容器

| 名称 | 描述 |
| :--- | :--- |
| unordered_set | 唯一键的集合，按键哈希 |
| unordered_map | 键值对的集合，按键哈希，键唯一 |
| unordered_multiset | 键的集合，按键哈希，允许重复键 |
| unordered_multimap | 键值对的集合，按键哈希，允许重复键 |

### 典型序列容器成员函数

下面列出了序列容器类通常提供的一些成员函数（其中 T 表示容器类的名称）

| 函数 | 描述 |
| --- | --- |
| `T ()` | 创建空容器（默认构造函数） |
| `T (const T&)` | 复制容器（复制构造函数） |
| `T (T&&)` | 移动容器（移动构造函数） |
| `~T` | 销毁容器（包括其元素） |
| `empty` | 测试容器是否为空 |
| `size` | 获取容器中的元素数量 |
| `push_back` | 在容器末尾插入元素 |
| `clear` | 从容器中删除所有元素 |
| `operator=` | 将一个容器的所有元素赋值给另一个容器 |
| `operator[]` | 访问容器中的元素 |

### 容器示例

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values;

    // append elements with values 0 to 9
    for (int i = 0; i < 10; ++i) {
        values.push_back(i);
    }

    // print each element followed by space
    for (int i = 0; i < values.size(); ++i) {
        std::cout << values[i] << ' ';
    }
    std::cout << '\n';
}

/* This program produces the following output:
0 1 2 3 4 5 6 7 8 9
*/
```

### 迭代器的动机

- 不同容器在内存中以不同方式组织元素（容器中的元素）
- 希望以统一的方式访问任意容器中的元素

数组/vector 容器中元素的组织：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_512_0.png)

双向链表容器中元素的组织：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_512_1.png)

- 考虑带有 int 元素的 array/vector 容器：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_513_0.png)

- 假设我们想将容器中所有元素设置为零

- 我们可以使用如下代码：

```
// int* begin; int* end;
for (int* iter = begin; iter != end; ++iter)
    *iter = 0;
```

- 我们能否让类似的代码适用于更复杂的组织，例如双向链表？

- 可以，创建用户定义类型，提供上面使用的所有指针操作（例如，解引用、递增、比较、赋值）

- 这引出了迭代器的概念

### 迭代器

- 迭代器：允许遍历元素集合的对象，其中元素通常（但不一定）在容器中
- 迭代器支持与指针相同的许多操作
- 在某些情况下，迭代器可能实际上是指针；更常见的是，迭代器是用户定义类型
- 五种不同的迭代器类别：1) 输入，2) 输出，3) 前向，4) 双向，和 5) 随机访问
- 迭代器具有特定的功能级别，取决于类别
- 访问顺序有三种可能性之一：
  1. 前向（即，仅一个方向）
  2. 前向和后向
  3. 任意顺序（即，随机访问）
- 读/写访问有三种可能性之一：
  1. 只能读取引用的元素（一次或多次）
  2. 只能写入引用的元素（一次或多次）
  3. 可以读取和写入引用的元素（一次或多次）
- const 和 mutable（即，非 const）变体（即，分别为只读或读/写访问）





## 迭代器类别的能力

| 类别 | 能力 | 提供者 |
|---|---|---|
| 输入 | 仅向前读取（一次性） | istream (istream_iterator) |
| 输出 | 仅向前写入（一次性） | ostream (ostream_iterator), inserter_iterator |
| 向前 | 向前读取和写入 | forward_list, unordered_set, unordered_multiset, unordered_map, unordered_multimap |
| 双向 | 向前和向后读取和写入 | list, set, multiset, map, multimap |
| 随机访问 | 随机访问读取和写入 | (内置) array, array, vector, deque, string |

| 表达式 | 效果 |
|---|---|
| `T(a)` | 复制迭代器（拷贝构造函数） |
| `*a` | 作为右值解引用（即只读）；不能在旧位置解引用 |
| `a->m` | 在旧位置解引用 |
| `++a` | 向前移动（返回新位置） |
| `a++` | 向前移动 |
| `a == b` | 相等性测试 |
| `a != b` | 不等性测试 |

- 不可赋值（即，没有赋值运算符）

| 表达式 | 效果 |
|---|---|
| `T(a)` | 复制迭代器（拷贝构造函数） |
| `*a<br>a->m` | 作为左值解引用（即只写）；每个位置只能解引用一次；不能在旧位置解引用 |
| `++a` | 向前移动（返回新位置） |
| `a++` | 向前移动（返回旧位置） |

- 不可赋值（即，没有赋值运算符）
- 没有比较运算符（即，`operator==`、`operator!=`）

## 向前迭代器

| 表达式 | 效果 |
| :--- | :--- |
| T() | 默认构造函数 |
| T(a) | 拷贝构造函数 |
| a = b | 赋值 |
| *a<br>a->m | 解引用 |
| ++a | 向前移动（返回新位置） |
| a++ | 向前移动（返回旧位置） |
| a == b | 相等性测试 |
| a != b | 不等性测试 |

必须确保在解引用迭代器之前该迭代器是有效的

## 双向迭代器

- 双向迭代器是向前迭代器，提供额外的功能，能够向后遍历元素
- 双向迭代器具有向前迭代器的所有功能，以及下表中列出的功能

| 表达式 | 效果 |
| --- | --- |
| --a | 向后移动（返回新位置） |
| a-- | 向后移动（返回旧位置） |

## 随机访问迭代器

- 随机访问迭代器提供双向迭代器的所有功能，并提供对元素的随机访问
- 随机访问迭代器提供双向迭代器的所有功能，以及下表中列出的功能

| 表达式 | 效果 |
| :--- | :--- |
| a[n] | 解引用索引 n 处的元素（n 可以为负数） |
| a += n | 向前移动 n 个元素（n 可以为负数） |
| a -= n | 向后移动 n 个元素（n 可以为负数） |
| a + n | 第 n 个下一个元素的迭代器 |
| n + a | 第 n 个下一个元素的迭代器 |
| a - n | 第 n 个上一个元素的迭代器 |
| a - b | 从 a 到 b 的距离 |
| a < b | 测试 a 是否在 b 之前 |
| a > b | 测试 a 是否在 b 之后 |
| a <= b | 测试 a 是否不在 b 之后 |
| a >= b | 测试 a 是否不在 b 之前 |

- 指针（内置于语言中）是随机访问迭代器的示例

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values(10);

    std::cout << "number of elements: " <<
        (values.end() - values.begin()) << '\n';

    // initialize elements of vector to 0, 1, 2, ...
    for (std::vector<int>::iterator i = values.begin();
        i != values.end(); ++i) {
        *i = i - values.begin();
    }

    // print elements of vector
    for (std::vector<int>::const_iterator i =
        values.cbegin(); i != values.cend(); ++i) {
        std::cout << ' ' << *i;
    }
    std::cout << '\n';
}
```

## 迭代器陷阱

- 除非已知迭代器有效地引用某个对象，否则不要解引用迭代器
- 容器上的某些操作可能会*使无效*引用容器中元素的某些或所有迭代器
- 至关重要的是要知道*哪些操作会使无效*迭代器，以避免使用已被使无效的迭代器
- 将迭代器递增超过容器*末尾*或将迭代器递减到容器*开头之前*会导致未定义行为
- 输入和输出迭代器在每个位置只能解引用*一次*

- 算法：应用于某些泛型类型的一系列计算
- 算法使用迭代器来访问参与计算的元素
- 通常使用一对迭代器来指定要执行某些计算的元素*范围*
- 以下仅对算法进行简要总结
- 有关算法的更多详细信息，请参见：
  - http://www.cplusplus.com/reference/algorithm
  - http://en.cppreference.com/w/cpp/algorithm

## 不修改序列的操作

| 名称 | 描述 |
|---|---|
| all_of | 测试范围内所有元素是否满足条件 |
| any_of | 测试范围内任意元素是否满足条件 |
| none_of | 测试范围内无元素是否满足条件 |
| for_each | 对范围应用函数 |
| for_each_n | 对序列中前 n 个元素应用函数 |
| find | 在范围中查找值 |
| find_if | 在范围中查找元素 |
| find_if_not | 在范围中查找元素（否定） |
| find_end | 在范围中查找最后一个子序列 |
| find_first_of | 在范围中查找集合中的元素 |
| adjacent_find | 在范围中查找相邻相等元素 |
| count | 计算范围中值的出现次数 |
| count_if | 计算范围中满足条件的元素数量 |
| mismatch | 获取两个范围不同的第一个位置 |
| equal | 测试两个范围中的元素是否不同 |
| search | 在范围中查找子序列 |
| search_n | 在范围中查找连续相等值的序列 |

## 修改序列的操作

| 名称 | 描述 |
| --- | --- |
| copy | 复制元素范围 |
| copy_if | 复制范围中的某些元素 |
| copy_n | 复制 n 个元素 |
| copy_backward | 向后复制元素范围 |
| move | 移动元素范围 |
| move_backward | 向后移动元素范围 |
| swap | 交换两个对象的值（在 utility 头文件中） |
| swap_ranges | 交换两个范围的值 |
| iter_swap | 交换两个迭代器引用的对象的值 |
| transform | 对范围应用函数 |
| replace | 在范围中替换值 |
| replace_if | 在范围中替换值 |
| replace_copy | 复制范围并替换值 |
| replace_copy_if | 复制范围并替换值 |
| sample | 从序列中选择 n 个随机元素 |

## 修改序列的操作（续）

| 名称 | 描述 |
| :--- | :--- |
| fill | 用值填充范围 |
| fill_n | 用值填充序列 |
| generate | 用函数为范围生成值 |
| generate_n | 用函数为序列生成值 |
| remove | 从范围中移除值（通过移动元素） |
| remove_if | 从范围中移除元素（通过移动元素） |
| remove_copy | 复制范围并移除值 |
| remove_copy_if | 复制范围并移除值 |
| unique | 移除范围中连续重复项 |
| unique_copy | 复制范围并移除重复项 |
| reverse | 反转范围 |
| reverse_copy | 复制并反转范围 |
| rotate | 旋转范围中的元素 |
| rotate_copy | 复制并旋转范围中的元素 |
| shuffle | 随机排列范围中的元素 |

## 分区操作

| 名称 | 描述 |
|---|---|
| is_partitioned | 测试范围是否由谓词分区 |
| partition | 将范围分为两部分 |
| partition_copy | 将范围分区复制为两部分 |
| stable_partition | 将范围分为两部分（稳定顺序） |
| partition_point | 获取分区点 |

## 排序

| 名称 | 描述 |
|---|---|
| is_sorted | 测试范围是否已排序 |
| is_sorted_until | 查找范围中第一个未排序的元素 |
| sort | 对范围中的元素进行排序 |
| stable_sort | 对范围中的元素进行排序，保留等价元素的顺序 |
| partial_sort | 部分对范围中的元素进行排序 |
| partial_sort_copy | 复制并部分排序范围 |
| nth_element | 对范围中的元素进行排序 |





## 二分查找（作用于有序范围）

| 名称 | 描述 |
| --- | --- |
| lower_bound | 获取下界迭代器 |
| upper_bound | 获取上界迭代器 |
| equal_range | 获取相等元素的子范围 |
| binary_search | 测试值是否存在于有序范围中 |

## 集合操作（作用于有序范围）

| 名称 | 描述 |
| --- | --- |
| merge | 合并有序范围 |
| inplace_merge | 合并连续的有序范围 |
| includes | 测试有序范围是否包含另一个有序范围 |
| set_union | 两个有序范围的并集 |
| set_intersection | 两个有序范围的交集 |
| set_difference | 两个有序范围的差集 |
| set_symmetric_difference | 两个有序范围的对称差集 |

## 堆操作

| 名称 | 描述 |
| --- | --- |
| is_heap | 测试范围是否为堆 |
| is_heap_until | 第一个不符合堆序的元素 |
| push_heap | 将元素压入堆范围 |
| pop_heap | 从堆范围弹出元素 |
| make_heap | 从范围构建堆 |
| sort_heap | 对堆元素进行排序 |

## 最小值/最大值

| 名称 | 描述 |
| --- | --- |
| min | 获取给定值的最小值 |
| max | 获取给定值的最大值 |
| minmax | 获取给定值的最小值和最大值 |
| min_element | 获取范围中最小的元素 |
| max_element | 获取范围中最大的元素 |
| minmax_element | 获取范围中最小和最大的元素 |
| clamp | 将值限制在一对边界值之间 |
| lexicographic_compare | 字典序小于比较 |
| is_permutation | 测试范围是否为另一个范围的排列 |
| next_permutation | 将范围转换为下一个排列 |
| prev_permutation | 将范围转换为前一个排列 |

## 数值操作

| 名称 | 描述 |
| --- | --- |
| iota | 用连续值填充范围 |
| accumulate | 累积范围中的值 |
| adjacent_difference | 计算范围的相邻差 |
| inner_product | 计算范围的内积 |
| partial_sum | 计算范围的部分和 |
| reduce | 类似于 accumulate，但顺序不固定 |
| exclusive_scan | 类似于 partial_sum，第 i 个和不包含第 i 个输入元素 |
| inclusive_scan | 类似于 partial_sum，第 i 个和包含第 i 个输入元素 |
| transform_reduce | 应用函子，然后无序归约 |
| transform_exclusive_scan | 应用函子，然后计算独占扫描 |
| transform_inclusive_scan | 应用函子，然后计算包含式扫描 |

## 未初始化内存上的操作

| 名称 | 描述 |
| --- | --- |
| `uninitialized_copy` | 将对象范围复制到未初始化的内存区域 |
| `uninitialized_copy_n` | 将指定数量的对象复制到未初始化的内存区域 |
| `uninitialized_fill` | 将对象复制到由范围定义的未初始化内存区域 |
| `uninitialized_fill_n` | 将对象复制到由起始位置和数量定义的未初始化内存区域 |
| `uninitialized_move` | 将对象范围移动到未初始化的内存区域 |
| `uninitialized_move_n` | 将指定数量的对象移动到未初始化的内存区域 |

## 未初始化内存上的操作（续）

| 名称 | 描述 |
| --- | --- |
| `uninitialized_default_construct` | 在由范围定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_default_construct_n` | 在由起始位置和数量定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_value_construct` | 在由范围定义的未初始化内存区域中通过值初始化构造对象 |
| `uninitialized_value_construct_n` | 在由起始位置和数量定义的未初始化内存区域中通过值初始化构造对象 |
| `destroy_at` | 销毁给定地址处的对象 |
| `destroy` | 销毁对象范围 |
| `destroy_n` | 销毁范围中指定数量的对象 |

## 其他数值算法

| 名称 | 描述 |
| --- | --- |
| gcd | 计算两个整数的最大公约数 |
| lcm | 计算两个整数的最小公倍数 |

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <random>

int main() {
    std::vector<int> values;

    int x;
    while (std::cin >> x) { values.push_back(x); }

    std::cout << "zero count: " << std::count(
        values.begin(), values.end(), 0) << '\n';

    std::default_random_engine engine;
    std::shuffle(values.begin(), values.end(), engine);
    std::cout << "random order:";
    for (auto i : values) { std::cout << ' ' << i; }
    std::cout << '\n';

    std::sort(values.begin(), values.end());
    std::cout << "sorted order:";
    for (auto i : values) { std::cout << ' ' << i; }
    std::cout << '\n';
}
```

- 考虑 std::transform 函数模板：

```cpp
template <class InputIterator, class OutputIterator,
class UnaryOperator>
OutputIterator transform(InputIterator first,
InputIterator last, OutputIterator result,
UnaryOperator op);
```

- 将 op 应用于范围 [first,last) 中的每个元素，并将每个返回值存储在从 result 开始的范围中

- std::transform 可能写作：

```cpp
template <class InputIterator, class OutputIterator,
class UnaryOperator>
OutputIterator transform(InputIterator first,
InputIterator last, OutputIterator result,
UnaryOperator op) {
while (first != last) {
*result = op(*first);
++first;
++result;
}
return result;
}
```

- op 是可以使用函数调用语法的实体（即，函数或函子）

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

struct MultiplyBy { // Functor class
 MultiplyBy(double factor) : factor_(factor) {}
 double operator()(double x) const
 {return factor_ * x;}
 private:
 double factor_; // multiplicative factor
};

int main() {
 MultiplyBy mb(2.0);
 std::vector v{1.0, 2.0, 3.0};
 // v contains 1 2 3
 std::transform(v.begin(), v.end(), v.begin(), mb);
 // v contains 2 4 6
 for (auto i : v) {std::cout << i << '\n';}
}
```

## 第 2.8.2 节

## std::array 类模板

一维数组类型，数组大小在编译时固定

数组声明为：

```
template <class T, std::size_t N>
class array;
```

T：数组中元素的类型

N：数组中元素的数量

以下内容仅旨在提供 array 的概述

有关 array 的更多详细信息，请参见：

- http://en.cppreference.com/w/cpp/container/array
- http://www.cplusplus.com/reference/stl/array

| 成员类型 | 描述 |
| --- | --- |
| `value_type` | `T`（即，元素类型） |
| `size_type` | 用于测量大小的类型（即，`std::size_t`） |
| `difference_type` | 用于测量距离的类型（即，`std::ptrdiff_t`） |
| `reference` | `value_type&` |
| `const_reference` | `const` `value_type&` |
| `pointer` | `value_type*` |
| `const_pointer` | `const` `value_type*` |
| `iterator` | **随机访问** 迭代器类型 |
| `const_iterator` | `const` **随机访问** 迭代器类型 |
| `reverse_iterator` | 反向迭代器类型（即，`reverse_iterator<iterator>`） |
| `const_reverse_iterator` | `const` 反向迭代器类型（即，`reverse_iterator<const_iterator>`） |

## 构造、析构和赋值

| 成员名称 | 描述 |
| --- | --- |
| constructor | 初始化数组 |
| destructor | 销毁数组的每个元素 |
| operator= | 用另一个数组的对应元素覆盖数组的每个元素 |

## 迭代器

| 成员名称 | 描述 |
| --- | --- |
| begin | 返回指向开头的迭代器 |
| end | 返回指向末尾的迭代器 |
| cbegin | 返回指向开头的常量迭代器 |
| cend | 返回指向末尾的常量迭代器 |
| rbegin | 返回指向开头的反向迭代器 |
| rend | 返回指向末尾的反向迭代器 |
| crbegin | 返回指向开头的常量反向迭代器 |
| crend | 返回指向末尾的常量反向迭代器 |

## 容量

| 成员名称 | 描述 |
| --- | --- |
| empty | 测试数组是否为空 |
| size | 返回大小 |
| max_size | 返回最大大小 |

## 元素访问

| 成员名称 | 描述 |
| --- | --- |
| operator[] | 访问元素（无边界检查） |
| at | 访问元素（带边界检查） |
| front | 访问第一个元素 |
| back | 访问最后一个元素 |
| data | 返回指向元素数据起始位置的指针 |

## 修改器

| 成员名称 | 描述 |
| --- | --- |
| fill | 用指定值填充容器 |
| swap | 交换两个数组的内容 |





```cpp
#include <array>
#include <iostream>
#include <algorithm>
#include <experimental/iterator>

int main() {
    std::array<int, 3> a1{3, 1, 2};
    std::array<int, 3> a2;
    a2.fill(42);
    for (auto i : a2) {
        std::cout << i << '\n';
    }
    a2 = a1;
    std::sort(a1.begin(), a1.end());
    std::copy(a1.begin(), a1.end(),
    std::experimental::make_ostream_joiner(std::cout, ", "));
    std::cout << '\n';
    for(auto i = a2.begin(); i != a2.end(); ++i) {
        std::cout << *i;
        if (i != a2.end() - 1) {std::cout << ", ";}
    }
    std::cout << '\n';
}
```

```cpp
#include <array>
#include <iostream>
#include <algorithm>

int main() {
  // Fixed-size array with 4 elements.
  std::array<int, 4> a{2, 4, 3, 1};

  // Print elements of array.
  for (auto i = a.cbegin(); i != a.cend(); ++i) {
    std::cout << ' ' << *i;
  }
  std::cout << '\n';

  // Sort elements of array.
  std::sort(a.begin(), a.end());

  // Print elements of array.
  for (auto i = a.cbegin(); i != a.cend(); ++i) {
    std::cout << ' ' << *i;
  }
  std::cout << '\n';
}
```

## 第 2.8.3 节

### std::vector 类模板

### std::vector 类模板

- 动态大小的一维数组类型，其中数组元素的类型和存储分配器由模板参数指定

- vector 的声明如下：
  ```cpp
  template <class T, class Allocator = allocator<T>>
  class vector;
  ```

- T：vector 中元素的类型

- Allocator：用于处理存储分配的对象类型（除非需要自定义存储分配器，否则使用默认的 allocator<T>）

- 以下内容仅旨在提供 vector 的概述

- 有关 vector 的更多详细信息，请参见：
  - http://www.cplusplus.com/reference/stl/vector
  - http://en.cppreference.com/w/cpp/container/vector

### 成员类型

| 成员类型 | 描述 |
| :--- | :--- |
| value_type | T（即元素类型） |
| allocator_type | Allocator（即分配器） |
| size_type | 用于测量大小的类型（通常是无符号整型） |
| difference_type | 用于测量距离的类型（通常是有符号整型） |
| reference | value_type& |
| const_reference | const value_type& |
| pointer | allocator_traits<Allocator>::pointer |
| const_pointer | allocator_traits<Allocator>::const_pointer |
| iterator | 随机访问迭代器类型 |
| const_iterator | const 随机访问迭代器类型 |
| reverse_iterator | 反向迭代器类型（reverse_iterator<iterator>） |
| const_reverse_iterator | const 反向迭代器类型（reverse_iterator<const_iterator>） |

### 构造、析构和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| constructor | 构造 vector（重载） |
| destructor | 销毁 vector |
| operator= | 赋值 vector |

### 迭代器

| 成员名称 | 描述 |
| :--- | :--- |
| begin | 返回指向开头的迭代器 |
| end | 返回指向结尾的迭代器 |
| cbegin | 返回指向开头的 const 迭代器 |
| cend | 返回指向结尾的 const 迭代器 |
| rbegin | 返回指向开头的反向迭代器 |
| rend | 返回指向结尾的反向迭代器 |
| crbegin | 返回指向开头的 const 反向迭代器 |
| crend | 返回指向结尾的 const 反向迭代器 |

### 容量

| 成员名称 | 描述 |
| :--- | :--- |
| empty | 测试 vector 是否为空 |
| size | 返回大小 |
| max_size | 返回最大大小 |
| capacity | 返回已分配的存储容量 |
| reserve | 请求更改容量 |
| shrink_to_fit | 收缩以适应 |

### 元素访问

| 成员名称 | 描述 |
| :--- | :--- |
| operator[] | 访问元素（无边界检查） |
| at | 访问元素（带边界检查） |
| front | 访问第一个元素 |
| back | 访问最后一个元素 |
| data | 返回指向元素数据起始位置的指针 |

### 修改器

| 成员名称 | 描述 |
| --- | --- |
| clear | 清除内容 |
| assign | 赋值 vector 内容 |
| insert | 插入元素 |
| emplace | 插入元素，原地构造 |
| push_back | 在末尾添加元素 |
| emplace_back | 在末尾插入元素，原地构造 |
| erase | 擦除元素 |
| pop_back | 删除最后一个元素 |
| resize | 更改大小 |
| swap | 交换两个 vector 的内容 |

### 分配器

| 成员名称 | 描述 |
| --- | --- |
| get_allocator | 获取 vector 使用的分配器 |

- capacity：vector 在无需重新分配内存的情况下可以容纳的元素总数

- 任何导致重新分配用于存储 vector 元素的内存的操作都会使指向 vector 中元素的所有迭代器、引用和指针失效

- 任何更改 vector 容量的操作都会导致内存重新分配

- 任何添加或删除元素的操作都可能使引用、迭代器和指针失效

- 可能使指向 vector 中元素的引用、迭代器和指针失效的操作包括：
  - insert, erase, push_back, pop_back, emplace, emplace_back，
  - resize, reserve, operator=, assign, clear, shrink_to_fit, swap
  - （仅限尾后迭代器）

### 迭代器失效示例

- start 表示指向存储 vector 元素的数组中第一个元素的指针

- i 是 vector 的迭代器（例如，vector<T>::const_iterator 或 vector<T>::iterator）

- 初始 vector 有三个元素，容量为三

![](img/da2ec4e77cea642206efbf3f8d9a5caf_552_0.png)

- 调用 push_back (d)

- 分配新的更大数组（例如，原数组大小的两倍），将旧数组的内容移动到新数组，然后添加新元素

![](img/da2ec4e77cea642206efbf3f8d9a5caf_552_1.png)

- 旧数组中的元素被销毁，旧数组的内存被释放；迭代器 i 现在已失效：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_552_2.png)

```cpp
std::vector<double> v0;
// empty vector
```

```cpp
std::vector<double> v1(10);
// vector with 10 elements, default constructed
// (which for double means uninitialized)
```

```cpp
std::vector<double> v2(10, 5.0);
// vector with 10 elements, each initialized to 5.0
```

```cpp
std::vector<int> v3{1, 2, 3};
// vector with 3 elements: 1, 2, 3
// std::initializer_list (note brace brackets)
```

```cpp
#include <iostream>
#include <vector>
int main() {
    std::vector v{0, 1, 2, 3};
    for (auto& i : v) {++i;}
    for (auto i : v) {
        std::cout << ' ' << i;
    }
    std::cout << '\n';
    for (auto i = v.begin(); i != v.end(); ++i) {
        --(*i);
    }
    for (auto i = v.cbegin(); i != v.cend(); ++i) {
        std::cout << ' ' << *i;
    }
    std::cout << '\n';
    for (auto i = v.crbegin(); i != v.crend(); ++i) {
        std::cout << ' ' << *i;
    }
    std::cout << '\n';
}
```

程序输出：
1 2 3 4
0 1 2 3
3 2 1 0

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<double> values;

    // ...

    // Erase all elements and then read elements from
    // standard input.
    values.clear();
    double x;
    while (std::cin >> x) {
        values.push_back(x);
    }

    std::cout << "number of values read: " <<
        values.size() << '\n';

    // Loop over all elements and print the number of
    // negative elements found.
    int count = 0;
    for (auto i = values.cbegin(); i != values.cend(); ++i) {
        if (*i < 0.0) {
            ++count;
        }
    }

    std::cout << "number of negative values: " << count <<
        '\n';
}
```

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<std::vector<int>> v{{1, 2, 3}, {4, 5, 6}};
    v.emplace_back(10, 0);
    // The above use of emplace_back is more efficient than:
    // v.push_back(std::vector<int>(10, 0));
    for (const auto& i : v) {
        for (const auto& j : i) {
            std::cout << ' ' << j;
        }
        std::cout << '\n';
    }
}
```

程序输出：

```
1 2 3
4 5 6
0 0 0 0 0 0 0 0 0 0
```

## 第 2.8.4 节

### std::basic_string 类模板




- 字符串类型，按字符类型、字符特性和存储分配器参数化
- basic_string 的声明如下：

```
template <class CharT,
class Traits = char_traits<CharT>,
class Allocator = allocator<CharT>>
class basic_string;
```

- CharT：字符串中字符的类型
- Traits：描述 CharT 某些属性的类（通常使用默认值）
- Allocator：用于处理存储分配的对象类型（除非需要自定义存储分配器，否则使用默认值）
- string 只是 basic_string<char> 的缩写
- 以下内容仅旨在提供 basic_string 模板类（及 string 类）的概述
- 有关 basic_string 的更多详细信息，请参见：

- http://www.cplusplus.com/reference/string/basic_string
- http://en.cppreference.com/w/cpp/string/basic_string

| 成员类型 | 描述 |
| :--- | :--- |
| traits_type | Traits（即字符特性） |
| value_type | Traits::char_type（即字符类型） |
| allocator_type | Allocator |
| size_type | allocator_traits<Allocator>::size_type |
| difference_type | allocator_traits<Allocator>::difference_type |
| reference | value_type& |
| const_reference | const value_type& |
| pointer | allocator_traits<Allocator>::pointer |
| const_pointer | allocator_traits<Allocator>::const_pointer |
| iterator | 随机访问迭代器类型 |
| const_iterator | const 随机访问迭代器类型 |
| reverse_iterator | 反向迭代器类型（reverse_iterator<iterator>） |
| const_reverse_iterator | const 反向迭代器类型（reverse_iterator<const_iterator>） |

## 构造、析构和赋值

| 成员名称 | 描述 |
|---|---|
| constructor | 构造 |
| destructor | 销毁 |
| operator= | 赋值 |

## 迭代器

| 成员名称 | 描述 |
|---|---|
| begin | 返回指向开头的迭代器 |
| end | 返回指向结尾的迭代器 |
| cbegin | 返回指向开头的 const 迭代器 |
| cend | 返回指向结尾的 const 迭代器 |
| rbegin | 返回指向反向开头的反向迭代器 |
| rend | 返回指向反向结尾的反向迭代器 |
| crbegin | 返回指向反向开头的 const 反向迭代器 |
| crend | 返回指向反向结尾的 const 反向迭代器 |

## 容量

| 成员名称 | 描述 |
|---|---|
| empty | 测试字符串是否为空 |
| size | 获取字符串长度 |
| length | 与 size 相同 |
| max_size | 获取字符串的最大尺寸 |
| capacity | 获取已分配存储的大小 |
| reserve | 更改容量 |
| shrink_to_fit | 收缩以适应 |

## 元素访问

| 成员名称 | 描述 |
|---|---|
| operator[] | 访问字符串中的字符（无边界检查） |
| at | 访问字符串中的字符（带边界检查） |
| front | 访问字符串的第一个字符 |
| back | 访问字符串的最后一个字符 |

## 操作

| 成员名称 | 描述 |
| --- | --- |
| clear | 清空字符串 |
| assign | 将内容赋值给字符串 |
| insert | 向字符串插入内容 |
| push_back | 向字符串追加字符 |
| operator+= | 向字符串追加内容 |
| append | 向字符串追加内容 |
| erase | 从字符串删除字符 |
| pop_back | 删除字符串的最后一个字符 |
| replace | 替换字符串的一部分 |
| resize | 调整字符串大小 |
| swap | 与另一个字符串交换内容 |

## 操作（续）

| 成员名称 | 描述 |
| :--- | :--- |
| c_str | 获取不可修改的 C 风格字符串等价物 |
| data | 获取指向字符串第一个字符的指针 |
| copy | 从字符串复制字符序列 |
| substr | 生成子串 |
| compare | 比较字符串 |

## 搜索

| 成员名称 | 描述 |
| :--- | :--- |
| find | 查找字符串中内容的第一次出现 |
| rfind | 查找字符串中内容的最后一次出现 |
| find_first_of | 查找字符串中字符的第一次出现 |
| find_first_not_of | 查找字符串中字符的第一次缺失 |
| find_last_of | 查找字符串中字符的最后一次出现 |
| find_last_not_of | 查找字符串中字符的最后一次缺失 |

## 分配器

| 成员名称 | 描述 |
| :--- | :--- |
| get_allocator | 获取分配器 |

## 数值转换

| 名称 | 描述 |
| :--- | :--- |
| `stoi` | 将字符串转换为 `int` |
| `stol` | 将字符串转换为 `long` |
| `stoll` | 将字符串转换为 `long long` |
| `stoul` | 将字符串转换为 `unsigned long` |
| `stoull` | 将字符串转换为 `unsigned long long` |
| `stof` | 将字符串转换为 `float` |
| `stod` | 将字符串转换为 `double` |
| `stold` | 将字符串转换为 `long double` |
| `to_string` | 将整型或浮点型值转换为 `string` |
| `to_wstring` | 将整型或浮点型值转换为 `wstring` |

```
#include <iostream>
#include <string>

int main() {
    std::string s;
    if (!(std::cin >> s)) {
        s.clear();
    }
    std::cout << "string: " << s << '\n';
    std::cout << "length: " << s.size() << '\n';
    std::string b;
    for (auto i = s.crbegin(); i != s.crend(); ++i) {
        b.push_back(*i);
    }
    std::cout << "backwards: " << b << '\n';

    std::string msg = "Hello";
    msg += ", World!"; // append ", World!"
    std::cout << msg << '\n';

    const char* cstr = s.c_str();
    std::cout << "C-style string: " << cstr << '\n';
}
```

```cpp
#include <iostream>
#include <string>

int main() {
    double x = 42.24;
    // Convert double to string.
    std::string s = std::to_string(x);
    std::cout << s << '\n';

    s = "3.14";
    // Convert string to double.
    x = std::stod(s);
    std::cout << x << '\n';

}
```

## 第 2.8.5 节

### 其他容器类

### std::pair 类模板

- 两个异构对象的集合
- pair 的声明如下：

```
template <class T1, class T2>
struct pair;
```

- T1：pair 中第一个元素的类型
- T2：pair 中第二个元素的类型
- first 和 second 元素分别通过数据成员 first 和 second 访问
- pair 的元素也可以通过 std::get 函数模板访问
- pair 可以通过 std::make_pair 函数模板创建
- pair 实际上等效于带有两个元素的 std::tuple（稍后讨论）

```
#include <tuple>
#include <cassert>

int main() {
    std::pair p(true, 42);
    assert(p.first && p.second == 42);
    assert(p.first == std::get<0>(p) &&
           p.second == std::get<1>(p));
    std::pair q = std::make_pair(true, 42);
    assert(p == q);
    p = std::make_pair(false, 0);
    assert(p != q);
    p.swap(q);
    auto [b, i] = p;
    assert(b == true && i == 42);
    assert(std::get<bool>(p) && std::get<0>(p));
    assert(std::get<int>(p) == 42 &&
           std::get<1>(p) == 42);
}
```

### std::tuple

- 异构值的固定大小集合
- tuple 是 std::pair 的推广
- tuple 的声明如下：

```
template <class... Ts>
class tuple;
```

- Ts：tuple 所持有的元素类型（可能为空）
- tuple 的元素可以通过 std::get 函数模板访问
- tuple 可以通过 std::make_tuple 函数模板创建

```
#include <tuple>
#include <cassert>

int main() {
  std::tuple t(true, 42, 'Z');
  auto u = std::make_tuple(true, 42, 'Z');
  assert(t == u);
  assert(std::get<bool>(t) && std::get<0>(t));
  assert(std::get<char>(t) == 'Z' && std::get<2>(t) == 'Z');
  std::get<0>(t) = false;
  assert(t != u);
  std::tuple v(false, 0, '0');
  u = std::make_tuple(true, 1, '1');
  v.swap(u);
  assert(std::get<0>(v));
}
```

### std::optional

- 管理可选值（即可能存在也可能不存在的值）的简单容器
- 声明：

```
template <class T> class optional;
```

- T 是可选值的类型
- T 不能是引用类型
- 在任意给定时间点，对象要么包含值，要么不包含值
- 对象可以通过初始化或赋值获得值
- 常见用例是可能失败的函数的返回值
- 对象可以通过工厂函数 std::make_optional 创建
- std::bad_optional_access 异常表示对不包含值的可选对象进行检查访问
- 可选值必须直接存储在 optional 对象本身中





## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| constructor | 构造 optional 对象 |
| destructor | 销毁 optional 对象（及其包含的值） |
| operator= | 赋值内容 |

## 观察者

| 名称 | 描述 |
|---|---|
| operator-> | 访问包含的值 |
| operator* | 访问包含的值 |
| operator bool | 测试对象是否包含值 |
| has_value | 测试对象是否包含值 |
| value | 返回包含的值 |
| value_or | 如果可用则返回包含的值，否则返回指定的默认值 |

## 修改器

| 名称 | 描述 |
| :--- | :--- |
| swap | 交换内容 |
| reset | 清除任何包含的值 |
| emplace | 原地构造包含的值 |

```cpp
#include <optional>
#include <string>
#include <exception>
#include <cassert>
#include <iostream>

int main() {
    auto s = std::make_optional<std::string>("Hello!");
    assert(s && s.has_value());
    assert(s.value() == "Hello!");
    auto t = std::make_optional<std::string>("Goodbye!");
    s.swap(t);
    assert(*s == "Goodbye!" && *t == "Hello!");
    s.reset();
    assert(!s && !s.has_value());
    std::cout << s.value_or("Goodbye!") << '\n';
    try { std::cout << s.value() << '\n'; }
    catch (const std::bad_optional_access&) {
        std::cout << "caught exception\n";
    }
    s.emplace("Salut!");
    std::cout << s.value() << '\n';
}
```

## 示例：可能失败的函数的返回类型

```cpp
#include <optional>
#include <string>
#include <fstream>
#include <iostream>

std::optional<std::string> read_file(const char* file_name) {
  std::ifstream in(file_name);
  std::optional<std::string> result;
  result.emplace(std::istreambuf_iterator<char>(in),
                 std::istreambuf_iterator<char>());
  if (in.fail() && !in.eof()) {
    result.reset();
  }
  return result;
}

int main(int argc, char** argv) {
  if (argc <= 1) {return 1;}
  auto s = read_file(argv[1]);
  if (!s) {
    std::cerr << "unable to read file\n";
    return 1;
  }
  std::cout << *s;
}
```

- 对应类型安全联合体的简单容器
- 可以容纳一组允许类型中的单个值
- 声明：

```
template <class... Ts> class variant;
```

- Ts 参数包，包含对象中可存储值的所有允许类型
- 容器不能容纳引用、数组或 void
- 可以多次容纳相同类型，也可以容纳同一类型的不同 cv 限定版本
- 默认初始化的 variant 容纳第一个备选项的值，该值被默认构造
- std::monostate 可用作空类型的占位符
- 对 variant 对象值的无效访问会导致抛出 std::bad_variant_access 异常

## 构造、析构和赋值

| 名称 | 描述 |
| :--- | :--- |
| constructor | 构造 variant 对象 |
| destructor | 销毁 variant 对象（及其包含的值） |
| operator= | 赋值 variant |

## 观察者

| 名称 | 描述 |
| :--- | :--- |
| index | 返回 variant 所持备选项的基于零的索引 |
| valueless_by_exception | 测试 variant 是否处于无效状态 |

## 修改器

| 名称 | 描述 |
| :--- | :--- |
| emplace | 原地在 variant 中构造值 |
| swap | 与另一个 variant 交换值 |

```cpp
1 #include <variant>
2 #include <cassert>
3 #include <iostream>
4
5 int main() {
6   std::variant<int, double> x;
7   std::variant<int, double> y;
8   x = 2;
9   assert(std::get<int>(x) == std::get<0>(x));
10  assert(!x.valueless_by_exception());
11  y = 0.5;
12  assert(std::get<double>(y) == std::get<1>(y));
13  std::cout << std::get<int>(x) << '\n';
14  std::cout << std::get<double>(y) << '\n';
15  try {std::cout << std::get<double>(x) << '\n';}
16  catch (const std::bad_variant_access&) {
17    std::cout << "bad variant access\n";
18  }
19 }
```

- 任何类型单个值的类型安全容器
- 容器也可能不持有值
- 声明：

```
class any;
```

- 在任何给定时间，对象可能持有值，也可能不持有
- 非成员函数 any_cast 提供对包含对象的类型安全访问
- 当 any_cast 的值返回形式发生类型不匹配时，会抛出 std::bad_any_cast 异常

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| constructor | 构造 `any` 对象 |
| destructor | 销毁 `any` 对象 |
| `operator=` | 赋值 `any` 对象 |

## 观察者

| 名称 | 描述 |
|---|---|
| `has_value` | 测试对象是否持有值 |
| `type` | 返回包含值的 typeid |

## 修改器

| 名称 | 描述 |
|---|---|
| `emplace` | 通过原地构造新值来更改包含的对象 |
| `reset` | 清除任何包含的对象 |
| `swap` | 交换两个 `any` 对象的内容 |

```cpp
1 #include <any>
2 #include <cassert>
3 #include <string>
4 #include <iostream>
5
6 int main() {
7     std::any x{std::string("Hello")};
8     assert(x.has_value() && x.type() == typeid(std::string));
9     std::any y;
10    assert(!y.has_value());
11    x.swap(y);
12    assert(!x.has_value() && y.has_value());
13    x = y;
14    std::cout << std::any_cast<std::string>(x) << '\n';
15    y.reset();
16    assert(!y.has_value());
17    try {std::any_cast<int>(x);}
18    catch (const std::bad_any_cast&) {
19    std::cout << "any_cast failed\n";
20    }
21 }
```

## 第 2.8.6 节

## 时间测量

## 时间测量

- 由标准库的通用实用工具库的一部分提供的时间测量功能
- 头文件 chrono
- 命名空间 std::chrono 中的标识符
- 时间点：相对于纪元测量的特定时间点
- 持续时间：时间间隔
- 时钟：以时间点为单位测量时间
- 提供了多个用于测量时间的时钟
- 以下内容仅旨在提供库 chrono 部分的概述
- 有关库 chrono 部分的更多信息，请参见：
  - http://www.cplusplus.com/reference/chrono
  - http://en.cppreference.com/w/cpp/chrono

## 时间点和间隔

| 名称 | 描述 |
| --- | --- |
| duration | 时间间隔 |
| time_point | 时间点 |

## 时钟

| 名称 | 描述 |
| --- | --- |
| system_clock | 系统时钟（可能被调整） |
| steady_clock | 以恒定速率滴答的单调时钟 |
| high_resolution_clock | 可用最短滴答周期的时钟 |

```cpp
#include <iostream>
#include <chrono>
#include <cmath>

double get_result() {
  double sum = 0.0;
  for (long i = 0L; i < 10000000L; ++i) {
    sum += std::sin(i) * std::cos(i);
  }
  return sum;
}

int main() {
  // Get the start time.
  auto start_time =
    std::chrono::high_resolution_clock::now();
  // Do some computation.
  double result = get_result();
  // Get the end time.
  auto end_time = std::chrono::high_resolution_clock::now();
  // Compute elapsed time in seconds.
  double elapsed_time = std::chrono::duration<double>(
    end_time - start_time).count();
  // Print result and elapsed time.
  std::cout << "result " << result << '\n';
  std::cout << "time (in seconds) " << elapsed_time << '\n';
}
```

## std::chrono 示例：确定时钟分辨率

```cpp
#include <iostream>
#include <chrono>
// Get the granularity of a clock in seconds.
template <class C>
double granularity() {
    return std::chrono::duration<double>(
        typename C::duration(1)).count();
}

int main() {
    std::cout << "system clock:\n" << "period "
        << granularity<std::chrono::system_clock>() << '\n'
        << "steady "
        << std::chrono::system_clock::is_steady << '\n';
    std::cout << "high resolution clock:\n" << "period "
        << granularity<std::chrono::high_resolution_clock>()
        << '\n' << "steady "
        << std::chrono::high_resolution_clock::is_steady << '\n';
    std::cout << "steady clock:\n" << "period "
        << granularity<std::chrono::steady_clock>() << '\n'
        << "steady "
        << std::chrono::steady_clock::is_steady << '\n';
}


## 第 2.8.7 节
### 杂项

## std::basic_string_view 类模板

- std::basic_string_view 类模板表示 char 类对象的常量连续序列（即字符串的只读视图）

- basic_string_view 的声明如下：

```
template <class CharT,
class Traits = char_traits<CharT>>
class basic_string_view;
```

- CharT：字符串中字符的类型

- Traits：描述 CharT 某些属性的类（通常使用默认值）

- string_view 只是 basic_string_view<char> 的缩写

- 有关 basic_string_view 的更多详细信息，请参见：
  http://en.cppreference.com/w/cpp/string/basic_string_view

```cpp
#include <string_view>
#include <string>
#include <iostream>
#include <cassert>

void output(std::string_view s) {
    std::cout << s << '\n';
}

int main() {
    std::string_view hello("hello");
    assert(!hello.empty());
    std::string_view he = hello.substr(0, 2);
    assert(he.size() == 2);
    assert(he[0] == 'h' && he[1] == 'e');
    assert(hello.find("ell") == 1);
    assert(hello.rfind("l") == 3);

    std::string goodbye("goodbye");
    std::string_view bye(goodbye);
    bye.remove_prefix(4);
    std::cout << bye << '\n';
    std::string_view good(goodbye);
    good.remove_suffix(3);
    std::cout << good << '\n';
    assert(goodbye.substr(4, 3) == bye);
    output(bye);
}
```

## 第 2.9 节
### 杂项

## 名称查找

- 由于 C++ 名称查找规则相当复杂，此处仅对其进行简化（因此不完全正确）的描述。

- 限定查找。如果名称 `A` 前面是作用域解析运算符，如 `::A` 或 `X::A`，则使用限定名称查找。
  - 第一种情况，在全局命名空间中查找 `A`。第二种情况，查找 `X`，然后在其内部查找 `A`。
  - 如果 `X` 是类且 `A` 不是其直接成员，则查找 `X` 的所有直接基类（然后是它们各自的基类）。如果在多个基类中找到 `A`，则失败。

- 实参相关查找。否则，如果名称用作函数调用，如 `A(X)`，则使用实参相关查找。
  - 在声明 `X` 类型的命名空间中查找 `A`，在 `X` 的友元中查找，如果 `X` 是模板实例化，则对每个涉及的实参同样处理。

- 非限定查找。如果实参相关查找不适用，则从非限定查找开始。
  - 从当前作用域开始，向外查找直到找到名称。
  - 实参相关查找（ADL）适用于非限定函数名的查找
  - 在 ADL 期间，可能会搜索正常查找中未考虑的其他命名空间
  - 特别是，声明每个函数实参类型的命名空间包含在搜索中
  - ADL 通常也称为 Koenig 查找

```cpp
1 #include <iostream>
2
3 namespace N {
4     class C { /* ... */ };
5     void f(C x) {std::cout << "N::f\n";}
6     void g(int x) {std::cout << "N::g\n";}
7     void h(C x) {std::cout << "N::h\n";}
8 }
9
10 struct D {
11     struct E {};
12     static void p(E e) {std::cout << "D::p\n";};
13 };
14
15 void h(N::C x) {std::cout << "::h\n";}
16
17 int main() {
18     N::C x;
19     f(x); // OK: calls N::f via ADL
20     N::f(x); // OK: calls N::f
21     g(42); // ERROR: g not found
22     N::g(42); // OK: calls N::g
23     h(x); // ERROR: ambiguous function call due to ADL
24     ::h(x); // OK: calls ::h
25     N::h(x); // OK: calls N::h
26     D::E e;
27     p(e); // ERROR: ADL only considers namespaces
28     D::p(e); // OK: calls D::p
29 }
```

```cpp
#include <iostream>

namespace N {
  struct W {};
  void f(W x) {std::cout << "N::f\n";}
}

struct C {
  void f(N::W x) {std::cout << "C::f\n";}
  void g() {
    N::W x;
    f(x); // calls C::f (not N::f)
  }
};

int main() {
  C c;
  c.g();
}
```

## ADL 示例

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

namespace N {
struct C {};
void f(int) {std::cout << "N::f\n";}
void g(C x) {std::cout << "N::g\n";}
void h(const std::string& x) {std::cout << "N::h\n";}
namespace M {
void f(int x) {std::cout << "N::M::f\n";}
// hides N::f
void g(int x) {std::cout << "N::M::g\n";}
// hides N::g
void h() {std::cout << "N::M::h\n";} // hides N::h
void u() {
N::C c;
f(42); // calls N::M::f (ADL looks nowhere)
g(c); // calls N::g via ADL (ADL looks in N)
h("hi"s); // ERROR: lookup finds N::M::h
// (ADL does not look in N)
}
}
}
int main() {N::M::u();}
```

考虑两个类类型 T 的对象 x 和 y，需要交换它们的值。

如果类 T 出于效率原因提供了自己的 swap 函数，通常希望使用它。

在没有此类函数的情况下，通常希望回退到使用 std::swap。

可以使用如下代码实现上述行为：

```
using std::swap;
swap(x, y);
```

如果类型 T 提供了自己的 swap 函数，则对 swap 的名称查找将通过 ADL 得到此函数。

否则，名称查找将找到 std::swap。

因此，如上述代码所示，如果可用，将使用更高效的 swap 函数，否则使用 std::swap 函数作为回退。

# 第 3 部分
### 更多 C++

## 第 3.1 节
### 内存管理

- 如果对象的生命周期与创建对象的作用域无关（即对象的生命周期不会在显式结束之前结束），则称该对象具有动态存储持续时间

- 经常需要使用具有动态存储持续时间的对象（或对象数组）

- 在以下内容中，我们将考虑如何管理此类对象

- new 表达式用于创建具有动态存储持续时间的对象或对象数组

- delete 表达式用于销毁此类对象

- 为了处理任何必要的内存分配和释放，new 和 delete 表达式反过来使用：

- 单对象 operator new（即 operator new）

- 数组 operator new（即 operator new[]）

- 单对象 operator delete（即 operator delete）

- 数组 operator delete（即 operator delete[]）

## 内存管理中可能出现的问题

- 泄漏对象：不再需要时已创建但未销毁的对象

- 泄漏对象是有问题的，因为可能导致程序浪费内存或耗尽所有可用内存

- 过早删除（又称悬垂引用）：当对象的一个或多个引用仍然存在时，对象被删除

- 过早删除是有问题的，因为如果在删除后访问对象，这样做的结果将是不可预测的（例如，读取垃圾值或覆盖程序中的其他变量）

- 重复删除：对象被删除两次，析构函数被调用两次

- 重复删除是有问题的，因为对不存在的对象调用析构函数是不可预测的，而且重复删除通常会损坏内存分配器使用的数据结构

### 第 3.1.1 节
### new 和 delete 表达式

- `std::max_align_t` 是实现在所有上下文中支持的最大对齐量的类型

- `extended alignment` 是超过 `alignof(std::max_align_t)` 的对齐量

- 在某些上下文中，可能可以使用扩展对齐量

- 每个对齐值必须是非负的 2 的幂

### new 表达式

- new 表达式用于创建具有动态存储持续时间的对象或对象数组

- new 表达式有以下几种形式之一：

```
scope_prefix new placement_args type initializer
scope_prefix new placement_args (type) initializer
```

- scope_prefix：可选的一元 :: 运算符，用于控制分配函数的查找

- placement_args：内存分配函数的可选附加参数列表，用括号括起来

- type：要创建的对象的类型，可以是数组类型

- initializer：用于初始化新创建的对象或数组的可选参数列表（例如，类类型对象的构造函数参数）

- 提供可选置放参数的 new 表达式称为置放 new 表达式

- new 表达式对于非数组类型返回指向创建对象的指针，对于数组类型返回指向数组第一个元素的指针




## new 表达式示例:

```cpp
int* ip1 = new int;
int* ip2 = new int(42);
std::vector<int>* vp1 = new std::vector<int>(100, 42);
int* aip1 = new int[256];
std::string* asp = new std::string[64];
int* aip2 = new (std::nothrow) int[10000];
alignas(std::string) char buf[sizeof(std::string)];
std::string* sp = new (static_cast<void*>(&buf))
std::string("Hello");
```

## 对 new 表达式求值执行以下操作:

- 1. 调用分配函数以获取内存中应放置新对象或对象数组的地址
- 2. 调用构造函数在从分配函数获得的存储中创建对象
- 3. 如果构造函数失败（即抛出异常），任何已成功构造的对象都会被销毁（按构造的逆序），并调用释放函数来释放正在构造对象或数组所在的内存

### new 表达式与分配

- 对于非数组类型，分配函数是单对象 operator new（即 `operator new`）（稍后讨论），可以重载
- 对于数组类型，分配函数是数组 operator new（即 `operator new[]`）（稍后讨论），可以重载
- 分配函数不一定分配内存（因为 new 表达式的定位参数可用于指定放置新对象的地址）
- 如果分配函数具有非抛出异常规范，new 表达式在失败时返回空指针，否则抛出 `std::bad_alloc` 异常
- 对于数组类型，请求的内存大小可能超过实际数组数据的大小（即用于存储数组大小以便在删除时使用的开销）
- 如果 new 表达式以一元 `::` 运算符开头，分配函数的名称在全局作用域中查找；否则，如果适用，则在类作用域中查找，然后再在全局作用域中查找

- 对（单对象和数组）operator new 进行重载决议，使用由以下内容组成的参数列表：
  - 1 请求的空间大小，类型为 `std::size_t`
  - 2 如果类型具有扩展对齐，则为类型的对齐，类型为 `std::align_val_t`
  - 3 如果是定位 new 表达式，则为定位参数
- 如果未找到匹配函数，则从参数列表中删除对齐，并再次执行重载决议
- 表达式 “new T” 导致以下调用之一：
  - `operator new(sizeof(T))`
  - `operator new(sizeof(T), std::align_val_t(alignof(T)))`
- 表达式 “new (42, f) T” 导致以下调用之一：
  - `operator new(sizeof(T), 42, f)`
  - `operator new(sizeof(T), std::align_val_t(alignof(T)), 42, f)`

- 表达式 "new T[7]" 导致以下调用之一：
  - `operator new[](sizeof(T) * 7 + x)`
  - `operator new[](sizeof(T) * 7 + x, std::align_val_t(alignof(T)))`
  其中 x 是表示数组分配开销的非负实现相关常量
- 表达式 "new (42, f) T[7]" 导致以下调用之一：
  - `operator new[](sizeof(T) * 7 + x, 42, f)`
  - `operator new[](sizeof(T) * 7 + x, std::align_val_t(alignof(T)), 42, f)`
  其中 x 是表示数组分配开销的非负实现相关常量

## new 表达式与释放

- 对于非数组类型，释放函数是单对象 operator delete（即 operator delete）（即将讨论）
- 对于数组类型，释放函数是数组 operator delete（即 operator delete[]）（即将讨论）
- 如果 new 表达式以一元 :: 运算符开头，释放函数的名称在全局作用域中查找；否则，在类作用域中查找，然后再在全局作用域中查找

### delete 表达式

- delete 表达式用于销毁由 new 表达式创建的对象或对象数组并释放相关内存
- delete 表达式有以下两种形式之一：
  - `scope_prefix delete expr`
  - `scope_prefix delete [ ] expr`
- scope_prefix：可选的一元 :: 运算符，用于控制释放函数的查找
- expr：先前由 new 表达式创建的对象或数组的指针，或空指针
- 第一种形式（有时称为单对象 delete 表达式）用于处置从 new 表达式获得的单个对象
- 第二种形式（有时称为数组 delete 表达式）用于处置从 new 表达式获得的对象数组
- delete 表达式的类型为 void
- 如果 expr 是空指针，delete 表达式的求值实际上不执行任何操作（即不调用析构函数，也不调用释放函数）

## delete 表达式（续 1）

- 由 new 表达式创建的单个对象必须使用单对象 delete 表达式删除
- 由 new 表达式创建的数组必须使用数组 delete 表达式删除
- delete 表达式示例:
```cpp
int *ip = new int(42);
delete ip;
std::vector<int> *vp = new std::vector<int>;
delete vp;
std::string* asp = new std::string[1024];
delete[] asp;
```

- 错误的 delete 表达式示例:
```cpp
std::string* sp = new std::string;
delete[] sp;
// ERROR: must use single-object delete expression
std::string* asp = new std::string[1024];
delete asp;
// ERROR: must use array delete expression
```

- 对单对象 delete 表达式求值执行以下操作：
  - 1 如果对象为类类型，则调用析构函数
  - 2 调用对象的释放函数
- 对数组 delete 表达式求值执行以下操作：
  - 1 如果数组元素为类类型（具有非平凡析构函数）：
    - 1 确定数组的大小（通常存储在数组元素数据之前或之后）
    - 2 为每个数组元素调用析构函数（按构造的逆序，即逆序）
  - 2 调用数组的释放函数
- 如果 delete 表达式以一元 :: 运算符为前缀，释放函数的名称仅在全局作用域中查找；否则，如果适用，则在类作用域中查找，然后再在全局作用域中查找

- operator new（即 *operator new*）是用于确定放置要创建的新对象的地址的运算符
- 最常通过 new 表达式间接调用，但也可以直接调用
- operator new 可能分配内存，也可能不分配内存
- 运算符可以重载为全局函数或（隐式静态）成员函数
- 运算符的返回类型为 `void*`，并返回应放置要创建的新对象的地址
- 运算符的第一个参数始终为 `std::size_t` 类型，并指定创建新对象所需的存储字节数
- 语言和标准库提供了全局 operator new 的多个重载
- `std::nothrow` 是类型为 `const std::nothrow_t` 的虚拟变量，可用于重载消歧

```cpp
void* operator new(std::size_t size);
```

- 分配 size 字节的存储，该存储适合对齐任何不具有扩展对齐的此类大小的对象
- 失败时抛出 std::bad_alloc 异常

```cpp
void* operator new(std::size_t size,
std::align_val_t align);
```

- 分配 size 字节的存储，保证对齐方式为 align
- 失败时抛出 std::bad_alloc 异常

```cpp
void* operator new(std::size_t size,
const std::nothrow_t& tag);
```

- 分配 size 字节的存储，该存储适合对齐任何不具有扩展对齐的此类大小的对象
- 失败时返回空指针

```cpp
void* operator new(std::size_t size,
std::align_val_t align, const std::nothrow_t& tag);
```

- 分配 size 字节的存储，保证对齐方式为 align
- 失败时返回空指针

```cpp
void* operator new(std::size_t size, void* ptr)
noexcept;
```

- 不分配内存
- 仅返回 ptr，假设 ptr 指向至少为 size 字节且具有适当对齐的存储
- 不会失败
- 直接调用没有用，因为该函数实际上不执行任何操作
- 旨在由不分配内存的定位 new 表达式调用





```cpp
#include <new>
#include <cassert>

void func_1() {
    // allocating operator new
    int* ip = static_cast<int*>(::operator new(sizeof(int)));
    assert(ip);
    // ... (deallocate memory)
}

void func_2() {
    // allocating and non-throwing operator new
    int* ip = static_cast<int*>(::operator new(sizeof(int),
                                 std::nothrow));
    // ip may be null
    // ... (deallocate memory)
}

void func_3() {
    int i;
    // non-allocating operator new
    int* ip = static_cast<int*>(::operator new(sizeof(int),
                                 static_cast<void*>(&i)));
    assert(ip == &i);
}
```

## 数组运算符 new（即 operator new[]）

- 数组运算符 new（即 operator new[]）是用于确定要创建的对象数组放置地址的运算符
- 数组运算符 new 可能分配内存，也可能不分配内存
- 数组运算符 new 可以作为全局函数或（隐式静态）成员函数重载
- 运算符的返回类型为 void*，并返回应放置新创建的对象数组的地址
- 运算符的第一个参数始终为 std::size_t 类型，指定为新创建的对象数组所需的存储字节数
- 语言和标准库提供了全局数组运算符 new 的多个重载
- std::nothrow 是 const std::nothrow_t 类型的虚拟变量，可用于重载消歧

- `void* operator new[](std::size_t size);`
  - 分配 size 字节的存储空间，该存储空间适合对齐此大小且不具有扩展对齐要求的任何对象
  - 失败时抛出 std::bad_alloc 异常

- `void* operator new[](std::size_t size, std::align_val_t align);`
  - 分配具有 align 对齐方式的 size 字节存储空间
  - 失败时抛出 std::bad_alloc 异常

- `void* operator new[](std::size_t size, const std::nothrow_t& tag);`
  - 分配 size 字节的存储空间，适合对齐此大小且不具有扩展对齐要求的任何对象
  - 失败时返回空指针

- `void* operator new[](std::size_t size, std::align_val_t align, const std::nothrow_t& tag);`
  - 分配具有保证对齐方式 align 的 size 字节存储空间
  - 失败时返回空指针

```cpp
void* operator new[](std::size_t size, void* ptr) noexcept;
```

- 非分配
- 仅返回 ptr，假设 ptr 指向至少为 size 字节且具有适当对齐方式的存储空间
- 不会失败
- 直接调用无用，因为该函数实际上不执行任何操作
- 旨在由非分配（数组）定位 new 表达式调用

```cpp
#include <new>
#include <cassert>

void func_1() {
    // allocating operator array new
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int)));
    assert(ip);
    // ... (deallocate)
}

void func_2() {
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int),
        std::nothrow));
    // ip may be null
    // ... (deallocate)
}

void func_3() {
    static int a[1000];
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int),
        static_cast<void*>(a)));
    assert(ip == a);
}
```

- 运算符 delete（即 `operator delete`）是用于释放由 operator new 分配的对象内存的运算符
- 可通过 delete 表达式调用，或在构造函数抛出异常时通过 new 表达式调用
- 返回类型始终为 `void`
- 第一个参数始终为 `void*` 类型的指针
- 如果指针为空，标准库释放函数不执行任何操作
- 可以作为全局函数或（隐式静态）成员函数重载

## 运算符 delete 重载

```cpp
void operator delete(void* ptr) noexcept;
void operator delete(void* ptr, std::size_t size) noexcept;
void operator delete(void* ptr, std::align_val_t align) noexcept;
void operator delete(void* ptr, std::size_t size, std::align_val_t align) noexcept;
```

- 释放地址 ptr 处对象关联的存储空间，该对象由 operator new 分配

```cpp
#include <new>
#include <cassert>

void func_1() {
    // allocating operator new
    int* ip = static_cast<int*>(::operator new(sizeof(int)));
    assert(ip);
    ::operator delete(ip);
}

void func_2() {
    // allocating and non-throwing operator new
    int* ip = static_cast<int*>(::operator new(sizeof(int),
                               std::nothrow));
    // ip may be null
    ::operator delete(ip);
}
```

## 数组运算符 delete（即 operator delete[]）

- 数组运算符 delete（即 `operator delete[]`）是用于释放由数组运算符 new 分配的对象数组内存的运算符
- 可通过 delete 表达式调用，或在构造函数抛出异常时通过 new 表达式调用
- 返回类型始终为 `void`
- 第一个参数始终为 `void*` 类型的指针
- 如果指针为空，标准库释放函数不执行任何操作
- 可以作为全局函数或（隐式静态）成员函数重载

## 数组运算符 delete 重载

```cpp
void operator delete[](void* ptr) noexcept;
void operator delete[](void* ptr, std::size_t size) noexcept;
void operator delete[](void* ptr, std::align_val_t align) noexcept;
void operator delete[](void* ptr, std::size_t size, std::align_val_t align) noexcept;
```

- 释放地址 ptr 处对象数组关联的存储空间，该数组由数组运算符 new 分配

## 数组运算符 delete 示例

```cpp
#include <new>
#include <cassert>

void func_1() {
    // allocating operator array new
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int)));
    assert(ip);
    ::operator delete[](ip);
}

void func_2() {
    int* ip = static_cast<int*>(::operator new[](1000 * sizeof(int),
    std::nothrow));
    // ip may be null
    ::operator delete[](ip);
}
```

## 替换运算符 new 和运算符 delete

- 单对象和数组运算符 new 及运算符 delete 的非分配全局版本可以被替换
- 要替换函数，请在单个翻译单元中定义
- 如果程序中提供了多个替换，或替换使用 inline 说明符定义，则行为未定义

## 替换运算符 new 和运算符 delete 的示例

```cpp
#include <cstdio>
#include <cstdlib>
#include <new>

void* operator new(std::size_t size) {
    auto ptr = std::malloc(size);
    std::printf("operator new(%zu) returning %p\n", size, ptr);
    return ptr;
}

void operator delete(void* ptr) noexcept {
    std::printf("operator delete(%p)\n", ptr);
    std::free(ptr);
}

void* operator new[](std::size_t size) {
    auto ptr = std::malloc(size);
    std::printf("operator new[](%zu) returning %p\n", size, ptr);
    return ptr;
}

void operator delete[](void* ptr, std::size_t size) noexcept {
    std::printf("operator delete[](%p)\n", ptr);
    std::free(ptr);
}

int main() {
    int* ip = new int;
    delete ip;
    int* ap = new int[10];
    delete[] ap;
}
```

```cpp
#include <cstdint>
// heap-allocated array of bounded size
template <class T>
class bvec {
public:
    // create empty vector that can hold max_size elements
    // why is this implementation extremely inefficient?
    bvec(std::size_t max_size) {
        start_ = new T[max_size];
        end_ = start_ + max_size;
        finish_ = start_; // mark array empty
    }
    // why is this implementation extremely inefficient?
    ~bvec() {
        delete[] start_;
    }
    // ...
private:
    T* start_; // start of storage for element data
    T* finish_; // one past end of element data
    T* end_; // end of storage for element data
};
```

- 定位 new 表达式是指定一个或多个（可选）定位参数的 new 表达式

- 通常，定位 new 用于在内存的*特定位置*构造对象

- 这是通过强制使用运算符 new 的非分配重载来实现的（通过 new 表达式的定位参数）

- 示例：

```cpp
alignas(std::string) char buffer[sizeof(std::string)];
std::string* sp =
    new (static_cast<void*>(buffer)) std::string("Hello");
assert(static_cast<void*>(sp) == buffer);
// ... (destroy)
```

- 尽管原则上，定位 new 也可用于数组的 new 表达式，但实际用处不大（因为数组中的对象始终可以使用单对象定位 new 表达式创建）





```cpp
#include <new>
#include <vector>
#include <cassert>
#include <utility>

void func_1() {
    int buffer;
    int* ip = new (static_cast<void*>(&buffer)) int(42);
    assert(ip == &buffer && buffer == 42);
}

void func_2() {
    alignas(int) char buffer[sizeof(int)];
    int* ip = new (static_cast<void*>(buffer)) int(42);
    assert(static_cast<void*>(ip) == buffer && *ip == 42);
}

template <class T, class... Args>
T* construct_at(void* ptr, Args&&... args) {
    return ::new (ptr) T(std::forward<Args>(args)...);
}

void func_3() {
    alignas(std::vector<int>) char buffer[sizeof(std::vector<int>)];
    std::vector<int>* vp = construct_at<std::vector<int>>(buffer, 1000, 42);
    assert(static_cast<void*>(vp) == buffer && vp->size() == 1000 &&
           (*vp)[0] == 42);
    // ... (destroy vector)
}
```

## 直接调用析构函数

- 可以直接调用类对象的析构函数
- 只有在非常特殊的情况下才需要直接调用析构函数
- 用于必须将内存释放与对象销毁分开执行的场景（在这种情况下，不能使用 delete 表达式，因为它会同时执行销毁和释放）
- 典型用例是实现容器类，其中容器中存储对象的销毁与该对象所占内存的释放在不同时间点进行
- 给定指向类型 T 类对象的指针 p，可以通过指针使用以下语法直接调用析构函数：

```
p->~T()
```

- 示例：

```
alignas(std::vector<int>) char buf[
    sizeof(std::vector<int>)];
std::vector<int>* vp = new (static_cast<void*>(buf))
    std::vector<int>(1024);
vp->~vector();
```

## 第 3.1.2 节

## 关于内存管理的更多内容

- 出于内存管理目的，通常需要获取对象的地址
- 如果类重载了取地址运算符，获取对象地址会变得更加困难
- 为方便起见，标准库提供 `std::addressof` 函数模板用于查询对象地址，即使类重载了取地址运算符，它也能返回正确结果
- 声明：

```
template <class T>
constexpr T* addressof(T& arg) noexcept;

template <class T>
const T* addressof(const T&&) = delete;
```

- 任何时候，只要需要获取可能重载了取地址运算符的类的对象地址，都应该使用 addressof 函数
- 示例：

```
template <class T> foo(const T& x) {
const T* p = std::addressof(x);
// ...
}
```

```cpp
#include <iostream>
#include <cassert>
#include <memory>

// class that overloads address-of operator
class Foo {
public:
    Foo(int i) : i_(i) {}
    const Foo* operator&() const {return nullptr;}
    Foo* operator&() {return nullptr;}
    int get() const {return i_;}
    // ...
private:
    int i_;
};

int main() {
    Foo f(42);
    assert(&f == nullptr);
    assert(std::addressof(f) != nullptr &&
    std::addressof(f)->get() == 42);
    std::cout << std::addressof(f) << '\n';
}
```

- 经常需要特定大小和对齐方式的缓冲区
- 为方便起见，标准库提供 `std::aligned_storage` 类模板用于指定此类缓冲区
- 声明：

```
template <std::size_t Size, std::size_t Align = __default_alignment> struct aligned_storage;
```

- Size 是存储缓冲区的大小（以字节为单位）
- Align 是存储缓冲区的对齐方式（其默认值取决于实现）
- 为进一步方便，还提供了 `std::aligned_storage_t` 别名模板
- 声明：

```
template <std::size_t Size, std::size_t Align = __default_alignment> using aligned_storage_t = typename aligned_storage<Size, Align>::type;
```

- 示例：

```
std::aligned_storage_t<sizeof(std::string), alignof(std::string)> buffer;
```

## 可选值示例

- 考虑一个名为 `optval` 的容器类，它可以持有可选值
- 该类以可选值的类型 `T` 为模板参数
- 容器对象处于以下两种状态之一：
    - 持有类型 `T` 的值
    - 不持有任何值
- 可以查询容器是否持有值，如果是，则可以访问持有的值
- 与 `std::optional` 在精神上有些相似
- 想要将类型 `T` 的对象存储在 *optval 对象本身中*
- 不需要内存分配
- 示例演示了使用定位 new（在内存特定位置构造对象）和直接调用析构函数

```cpp
#include <new>
#include <type_traits>

template <class T> class optval {
public:
    optval() : valid_(false) {}
    ~optval() { clear(); }
    optval(const optval&) = delete; // for simplicity
    optval& operator=(const optval&) = delete; // for simplicity
    bool has_value() const noexcept { return valid_; }
    const T& get() const { return reinterpret_cast<const T&>(storage_); }
    void clear() noexcept {
        if (valid_) {
            reinterpret_cast<T*>(&storage_)->~T();
            valid_ = false;
        }
    }
    void set(const T& value) {
        clear();
        ::new (static_cast<void*>(&storage_)) T(value);
        valid_ = true;
    }
private:
    bool valid_; // is value valid?
    std::aligned_storage_t<sizeof(T), alignof(T)> storage_;
    // storage for value
    // or alternatively: alignas(T) char storage_[sizeof(T)];
};
```

```cpp
#include <cassert>
#include <string>
#include <iostream>
#include "optional_l_util.hpp"

int main() {
    optval<std::string> s;
    assert(!s.has_value());
    s.set("Hello, World");
    assert(s.has_value());
    std::cout << s.get() << '\n';
    s.clear();
    assert(!s.has_value());
}
```

## 处理未初始化存储

- 有时可能需要处理未初始化的存储
- 可能希望在未初始化存储中构造对象（通过使用定位 new 调用构造函数），并稍后销毁对象
- 可能希望将对象移动或复制到未初始化存储中（通过使用定位 new 调用移动或复制构造函数）
- 执行上述操作所需的代码并不很长，但必须小心编写，以确保正确处理异常
- 标准库提供执行这些操作的函数以方便使用
- 这些函数对于不使用符合标准的分配器来管理内存的代码很有用

## 对未初始化内存的操作

| 名称 | 描述 |
| --- | --- |
| `uninitialized_copy` | 将对象范围复制到未初始化的内存区域 |
| `uninitialized_copy_n` | 将指定数量的对象复制到未初始化的内存区域 |
| `uninitialized_fill` | 将对象复制到由范围定义的未初始化内存区域 |
| `uninitialized_fill_n` | 将对象复制到由起始位置和计数定义的未初始化内存区域 |
| `uninitialized_move` | 将对象范围移动到未初始化的内存区域 |
| `uninitialized_move_n` | 将指定数量的对象移动到未初始化的内存区域 |
| `uninitialized_default_construct` | 在由范围定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_default_construct_n` | 在由起始位置和计数定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_value_construct` | 在由范围定义的未初始化内存区域中通过值初始化构造对象 |
| `uninitialized_value_construct_n` | 在由起始位置和计数定义的未初始化内存区域中通过值初始化构造对象 |
| `destroy_at` | 销毁给定地址处的对象 |
| `destroy` | 销毁对象范围 |
| `destroy_n` | 销毁范围中指定数量的对象 |

```cpp
template<class InputIter, class ForwardIter>
ForwardIter uninitialized_copy(InputIter first, InputIter last,
                               ForwardIter result) {
    using Value = typename std::iterator_traits<ForwardIter>::value_type;
    ForwardIter current = result;
    try {
        for (; first != last; ++first, (void) ++current) {
            ::new (static_cast<void*>(std::addressof(*current))) Value(*first);
        }
    } catch (...) {
        for (; result != current; ++result) {
            result->~Value();
        }
        throw;
    }
    return current;
}
```

```cpp
template <class ForwardIter>
void destroy(ForwardIter first, ForwardIter last) {
    for (; first != last; ++first) {
        std::destroy_at(std::addressof(*first));
    }
}
```

```cpp
template <class T>
void destroy_at(T* p) { p->~T(); }
```




- 考虑类 `array` 用于有界一维数组，其最大尺寸为编译时常量
- 类模板化于元素类型 T 和数组中元素个数 N
- 数组元素数据存储于 *数组对象本身*
- 无需内存分配
- 仅提供基本容器功能，以保持示例大小适合幻灯片
- 示例演示使用标准库函数处理未初始化内存
- 精神上类似于 `boost::static_vector`

```cpp
// type-aware aligned buffer class
// provides buffer suitably aligned for N elements of type T
template <class T, std::size_t N>
class aligned_buffer {
public:
    const T* start() const noexcept
    {return reinterpret_cast<const T*>(storage_);}
    T* start() noexcept {return reinterpret_cast<T*>(storage_);}
    const T* end() const noexcept {return start() + N;}
    T* end() noexcept {return start() + N;}
private:
    alignas(T) char storage_[N * sizeof(T)]; // aligned buffer
};
```

```cpp
#include <memory>
#include <algorithm>
#include <type_traits>
#include "aligned_buffer.hpp"

template <class T, std::size_t N> class array {
public:
    array() : finish_(buf_.start()) {}
    array(const array& other);
    array(array&& other);
    ~array() { clear(); }
    array& operator=(const array& other);
    array& operator=(array&& other);
    explicit array(std::size_t size);
    array(std::size_t size, const T& value);
    constexpr std::size_t max_size() const noexcept {return N;}
    std::size_t size() const noexcept {return finish_ - buf_.start();}
    T& operator[](std::size_t i) {return buf_.start()[i];}
    const T& operator[](std::size_t i) const {return buf_.start()[i];}
    T& back() {return finish_[-1];}
    const T& back() const {return finish_[-1];}
    void push_back(const T& value);
    void pop_back();
    void clear() noexcept;
private:
    T* finish_; // one past last element in buffer
    aligned_buffer<T, N> buf_; // buffer for array elements
};
```

```cpp
30	template <class T, std::size_t N>
31	array<T, N>::array(const array& other) {
32	    finish_ = std::uninitialized_copy(other.buf_.start(),
33	                                      const_cast<const T*>(other.finish_), buf_.start());
34	}
35
36	template <class T, std::size_t N>
37	array<T, N>::array(array&& other) {
38	    finish_ = std::uninitialized_move(other.buf_.start(), other.finish_,
39	                                      buf_.start());
40	}
41
42	template <class T, std::size_t N>
43	array<T, N>& array<T, N>::operator=(const array& other) {
44	    if (this != &other) {
45	        clear();
46	        finish_ = std::uninitialized_copy(other.buf_.start(),
47	                                          const_cast<const T*>(other.finish_), buf_.start());
48	    }
49
50	    return *this;
51	}
52
53	template <class T, std::size_t N>
54	array<T, N>& array<T, N>::operator=(array&& other) {
55	    if (this != &other) {
56	        clear();
57	        finish_ = std::uninitialized_move(other.buf_.start(), other.finish_,
58	                                          buf_.start());
59	    }
60	    return *this;
```

## 有界数组示例：array.hpp (3)

```cpp
template <class T, std::size_t N>
array<T, N>::array(std::size_t size) {
    if (size > max_size()) {size = max_size();}
    std::uninitialized_default_construct(buf_.start(), buf_.start() + size);
    finish_ = buf_.start() + size;
}

template <class T, std::size_t N>
array<T, N>::array(std::size_t size, const T& value) {
    if (size > max_size()) {size = max_size();}
    finish_ = std::uninitialized_fill_n(buf_.start(), size, value);
}

template <class T, std::size_t N>
void array<T, N>::push_back(const T& value) {
    if (finish_ == buf_.end()) {return;}
    finish_ = std::uninitialized_fill_n(finish_, 1, value);
}

template <class T, std::size_t N>
void array<T, N>::pop_back() {
    --finish_;
    std::destroy_at(finish_);
}
```

```cpp
template <class T, std::size_t N>
void array<T, N>::clear() noexcept {
    std::destroy(buf_.start(), finish_);
    finish_ = buf_.start();
}
```

## 向量示例

- 考虑类 `vec`，它是一个一维动态可调整大小的数组
- 类模板化于数组元素类型 `T`
- 元素数据存储使用 `operator new` 分配
- 精神上类似于 `std::vector` 但大幅简化：
    - 不能指定使用的分配器（即，始终使用 operator new 和 operator delete 进行内存分配）
    - 不提供迭代器

## 向量示例：vec.hpp (1)

```cpp
#include <new>
#include <algorithm>
#include <type_traits>
#include <memory>

template <class T> class vec {
public:
    vec() : start_(nullptr), finish_(nullptr), end_(nullptr) {}
    vec(const vec& other);
    vec(vec&& other) noexcept;
    ~vec();
    vec& operator=(const vec& other);
    vec& operator=(vec&& other) noexcept;
    explicit vec(std::size_t size);
    vec(std::size_t n, const T& value);
    std::size_t capacity() const noexcept {return end_ - start_;}
    std::size_t size() const noexcept {return finish_ - start_;}
    T& operator[](int i) {return start_[i];}
    const T& operator[](int i) const {return start_[i];}
    T& back() {return finish_[-1];}
    const T& back() const {return finish_[-1];}
    void push_back(const T& value);
    void pop_back();
    void clear() noexcept;
private:
    void grow(std::size_t n);
    T* start_; // start of element storage
    T* finish_; // one past last valid element
    T* end_; // end of element storage
};
```

```cpp
template <class T>
vec<T>::vec(const vec& other) {
    start_ = static_cast<T*>(::operator new(other.size() * sizeof(T)));
    end_ = start_ + other.size();
    try {
        finish_ = std::uninitialized_copy(other.start_, other.finish_, start_);
    } catch (...) {
        ::operator delete(start_);
        throw;
    }
}

template <class T>
vec<T>::vec(vec&& other) noexcept {
    start_ = other.start_;
    other.start_ = nullptr;
    end_ = other.end_;
    other.end_ = nullptr;
    finish_ = other.finish_;
    other.finish_ = nullptr;
}

template <class T>
vec<T>::~vec() {
    clear();
    ::operator delete(start_);
}
```

## 向量示例：vec.hpp (3)

```cpp
template <class T>
vec<T>& vec<T>::operator=(const vec& other) {
    if (this != &other) {
        clear();
        if (other.size() > capacity()) {grow(other.size());}
        finish_ = std::uninitialized_copy(other.start_, other.finish_, start_);
    }
    return *this;
}

template <class T>
vec<T>& vec<T>::operator=(vec&& other) noexcept {
    if (this != &other) {
        clear();
        ::operator delete(start_);
        start_ = other.start_;
        other.start_ = nullptr;
        finish_ = other.finish_;
        other.finish_ = nullptr;
        end_ = other.end_;
        other.end_ = nullptr;
    }
    return *this;
}
```

```cpp
109	template <class T>
110	void vec<T>::push_back(const T& value) {
111	    if (finish_ == end_) {
112	        // might want to check for overflow here
113	        grow(2 * capacity());
114	    }
115	    finish_ = std::uninitialized_fill_n(finish_, 1, value);
116	}
117
118	template <class T>
119	void vec<T>::pop_back() {
120	    --finish_;
121	    std::destroy_at(finish_);
122	}
123
124	template <class T>
125	void vec<T>::clear() noexcept {
126	    if (size()) {
127	        std::destroy(start_, finish_);
128	        finish_ = start_;
129	    }
130	}
```




```cpp
template <class T>
void vec<T>::grow(std::size_t n) {
  T* new_start = static_cast<T*>(::operator new(n * sizeof(T)));
  std::size_t old_size = size();
  try {
    std::uninitialized_move(start_, finish_, new_start);
  } catch (...) {
    ::operator delete(new_start);
    throw;
  }
  ::operator delete(start_);
  start_ = new_start;
  finish_ = new_start + old_size;
  end_ = new_start + n;
}
```

### 第 3.1.3 节

## 分配器

### 容器、分配器和默认分配器

- 容器类模板通常将分配器类型作为参数
- 这样允许给定容器类模板使用多种内存分配策略
- 在标准库中，许多容器类模板将分配器类型作为模板参数，包括：
  - vector, list
  - set, multiset, map, multimap
  - unordered_set, unordered_multiset, unordered_map, unordered_multimap

- 标准库中所有将分配器作为参数的容器类模板都使用默认的 std::allocator<T>，其中 T 必须是容器所持元素的类型

- std::allocator 使用 operator new 和 operator delete 进行内存分配

- 在许多场景中，默认分配器已经足够

### 分配器的应用

```cpp
#include <memory>
#include <vector>
#include <map>
#include <cassert>
#include <boost/pool/pool_alloc.hpp>

int main() {
  // use default allocator
  std::vector<int> u;
  u.push_back(42);

  // explicitly specify default allocator
  std::vector<int, std::allocator<int>> v;
  static_assert(std::is_same_v<decltype(u), decltype(v)>);
  assert(u.get_allocator() == v.get_allocator());
  v.push_back(42);

  // specify an allocator type from Boost
  std::vector<int, boost::pool_allocator<int>> w;
  w.push_back(42);

  // explicitly specify default allocator
  std::map<int, long, std::less<int>,
    std::allocator<std::pair<const int, long>>> x;
  x.insert({1, 2});
}
```

### 为什么不总是使用默认分配器？

- 当需要对内存管理方式有更大控制权时，会使用自定义分配器

- 通常需要这种更大控制权的场景包括：
  - 提高效率（例如，更好的局部性和更少的竞争）
  - 调试
  - 性能分析（例如，收集内存分配统计信息）
  - 测试（例如，强制分配失败）
  - 安全（例如，锁定和清除内存）

- 由于存在多种分配策略，没有一种策略在所有情况下都是最佳的

- 一些分配策略包括：
  - 基于栈的分配
  - 每个容器的分配
  - 每个线程的分配（避免同步问题）
  - 池分配
  - 区域分配

- 可能需要处理可重定位数据（例如，共享内存）

- 可能需要使用内存映射文件

### 分配器示例

- 其他（符合标准的）分配器示例包括：
  - std::pmr::polymorphic_allocator（其行为取决于构造时所用内存资源的分配器）
  - boost::interprocess::allocator（共享内存分配器）
  - boost::pool_alloc（池分配器）
  - boost::fast_pool_alloc（池分配器）

## 分配器

- 分配器处理特定类型对象的内存分配（例如，针对 `ints` 的分配器）

- 分配器通常通过名为 `std::allocator_traits` 的特征类接口由容器类型访问

- 容器类通常使用分配器来管理与容器元素数据相关的内存

- 分配器通过特征类提供四种基本操作：
  - 分配内存
  - 释放内存
  - 构造对象
  - 销毁对象

- 如果用每个实例分配的内存可以用另一个实例释放，则两个分配器实例被视为 *相等*

- 分配器对象可能具有状态

## 分配器成员

- 针对（cv-未限定）类型 T 的对象的分配器类型

- 许多成员是可选的，`std::allocator_traits` 类实际上为省略的成员提供默认值

- `value_type`：
  - 分配器管理（即分配和释放）内存的对象类型 T

- `pointer`：
  - 用于引用从分配器获得的存储的指针类型（不一定是 T*）
  - 可选：`allocator_traits` 提供的默认值为 T*

- `const_pointer`：
  - `pointer` 的 const 版本
  - 可选：`allocator_traits` 提供的默认值为 `const T*`

- `pointer allocate(size_type n)`：
  - 分配适合 n 个类型 T 对象的存储

- `void deallocate(pointer ptr, size_type n)`：
  - 释放 `ptr` 指向的存储，其中 `ptr` 必须是之前通过 `allocate` 调用获得的，且 n 必须与该调用中给出的值匹配

- `void construct(value_type* ptr, Args&&... args)`：
  - 使用指定参数 args 在 ptr 指向的存储中构造类型 T 的对象
  - 可选：allocator_traits 提供的默认行为是使用定位 new 表达式

- `void destroy(value_type* ptr)`：
  - 销毁 ptr 指向的存储中的类型 T 对象
  - 可选：allocator_traits 提供的默认行为是直接调用析构函数

- `pointer` 和 `const_pointer` 必须满足随机访问和连续迭代器的要求

- `pointer` 和 `const_pointer` 可以是花哨指针（即智能指针）

- 花哨指针很有用，例如，在共享内存区域中分配存储

### 基于 Malloc 的分配器：分配器代码

```cpp
#include <cstdlib>
#include <new>

template <class T>
struct mallocator {
    using value_type = T;
    mallocator() noexcept {};
    template <class U> mallocator(const mallocator<U>&) noexcept {}
    T* allocate(std::size_t n) const;
    void deallocate(T* p, std::size_t n) const noexcept;
    template <class U> bool operator==(const mallocator<U>&)
        const noexcept {return true;}
    template <class U> bool operator!=(const mallocator<U>&)
        const noexcept {return false;}
};

template <class T>
T* mallocator<T>::allocate(std::size_t n) const {
    if (!n) {return nullptr;}
    if (n > static_cast<std::size_t>(-1) / sizeof(T))
        {throw std::bad_array_new_length();}
    void* p = std::malloc(n * sizeof(T));
    if (!p) {throw std::bad_alloc();}
    return static_cast<T*>(p);
}

template <class T>
void mallocator<T>::deallocate(T* p, std::size_t) const noexcept
    {std::free(p);}
```

```cpp
#include "mallocator.hpp"
#include <cassert>
#include <vector>
#include <type_traits>

int main() {
    std::vector<int, mallocator<int>> v;
    // uses mallocator<int> for memory allocation
    std::vector<int> w;
    // or equivalently, std::vector<int, std::allocator<int>>
    // uses std::allocator<int> for memory allocation
    static_assert(!std::is_same_v<decltype(v)::allocator_type,
                                  decltype(w)::allocator_type>);
    for (int i = 0; i < 128; ++i) {
        v.push_back(42);
        w.push_back(42);
    }
    std::vector<int, mallocator<int>> x;
    assert(v.get_allocator() == x.get_allocator());
}
```

## 分配器传播

- 在某些上下文中，必须考虑是否以及如何在容器对象之间传播分配器

- 横向传播指在复制、移动和交换容器时传播分配器：
  - 当容器复制/移动构造时，新容器接收什么分配器？
  - 当容器复制/移动赋值时，被复制到/移动到的容器接收什么分配器？
  - 当容器交换时，每个容器接收什么分配器？

- 深度传播指从父容器向嵌套容器层次结构中的后代传播分配器：
  - 如果容器包含本身需要分配器的类型，如何使包含的元素知晓容器的分配器，以便使用兼容的分配器？

- 每个分配器都有其自身的横向传播属性，可以通过 `std::allocator_traits` 访问

- 深度分配器传播可以通过 `std::scoped_allocator_adaptor` 控制





## 基于 new 的分配器

```cpp
#include <new>
#include <type_traits>

template <class T>
struct allocator {
    using value_type = T;
    using propagate_on_container_move_assignment = std::true_type;
    using is_always_equal = std::true_type;
    allocator() noexcept {};
    allocator(const allocator&) noexcept {};
    template <class U> allocator(const allocator<U>&) noexcept {}
    ~allocator() {}
    T* allocate(std::size_t n);
    void deallocate(T* p, std::size_t n) const noexcept
    {::operator delete(p);}
};

template <class T>
T* allocator<T>::allocate(std::size_t n) {
    if (n > static_cast<std::size_t>(-1) / sizeof(T))
        throw std::bad_array_new_length();
    return static_cast<T*>(::operator new(n * sizeof(T)));
}

template <class T, class U>
inline bool operator==(const allocator<T>&, const allocator<U>&) noexcept
{return true;}

template <class T, class U>
inline bool operator!=(const allocator<T>&, const allocator<U>&) noexcept
{return false;}
```

- 考虑从固定大小缓冲区分配内存的简单分配器示例
- arena 类（名为 arena）提供从固定大小缓冲区分配内存，并满足某些规定的最小对齐要求
- 分配器类（名为 salloc）提供对特定 arena 实例的接口
- salloc 对象持有 arena 对象的指针（因此分配器是有状态的）
- arena 对象不尝试释放内存（即，deallocate 操作不执行任何操作）
- 分配器可能用于从栈上进行相对较小的分配（此时 arena 对象将是局部变量）
- 分配器在复制、移动和交换时始终传播（即，稍后定义的 POCMA、POCCA 和 POCS 均为 true）
- 两个分配器实例不一定相等

```cpp
#include <memory>
#include <cstddef>
#include <new>
template <std::size_t N, std::size_t Align = alignof(std::max_align_t)>
class arena {
public:
    arena() : ptr_(buf_) {}
    arena(const arena&) = delete;
    arena& operator=(const arena&) = delete;
    ~arena() = default;
    constexpr std::size_t alignment() const {return Align;}
    constexpr std::size_t capacity() const {return N;}
    constexpr std::size_t used() const {return ptr_ - buf_;}
    constexpr std::size_t free() const {return N - used();}
    template <std::size_t ReqAlign> void* allocate(std::size_t n);
    void deallocate(void* ptr, std::size_t n) {}
    void clear() {ptr_ = buf_;}
private:
    template <std::size_t ReqAlign>
    static char* align(char* ptr, std::size_t n, std::size_t max);
    alignas(Align) char buf_[N]; // storage buffer
    char* ptr_; // pointer to first unused byte
};
```

```cpp
template <std::size_t N, std::size_t Align>
template <std::size_t ReqAlign>
char* arena<N, Align>::align(char* ptr, std::size_t n, std::size_t max) {
    void* p = ptr;
    return static_cast<char*>(std::align(ReqAlign, n, p, max));
}

template <std::size_t N, std::size_t Align>
template <std::size_t ReqAlign>
void* arena<N, Align>::allocate(std::size_t n) {
    char* ptr = this->align<std::max(Align, ReqAlign)>(ptr_, n, free());
    if (!ptr) {throw std::bad_alloc();}
    ptr_ = ptr + n;
    return ptr;
}
```

```cpp
template <class T, std::size_t N, std::size_t Align = alignof(T)>
class salloc {
public:
    using value_type = T;
    using propagate_on_container_move_assignment = std::true_type;
    using propagate_on_container_copy_assignment = std::true_type;
    using propagate_on_container_swap = std::true_type;
    using is_always_equal = std::false_type;
    using arena_type = arena<N, Align>;
    salloc select_on_container_copy_construction() const {return *this;}
    template <class U> struct rebind {using other = salloc<U, N, Align>;};
    template <class T2>
    salloc(const salloc<T2, N, Align>& other) : a_(other.a_) {}
    salloc(arena_type& a) : a_(&a) {}
    ~salloc() = default;
    salloc(const salloc&) = default;
    salloc(salloc&& other) = default;
    salloc& operator=(const salloc&) = default;
    salloc& operator=(salloc&& other) = default;
    T* allocate(std::size_t n) {
        if (n > static_cast<std::size_t>(-1) / sizeof(T))
            throw std::bad_alloc();
        return static_cast<T*>(a_->template allocate<alignof(T)>(
            n * sizeof(T)));
    }
    void deallocate(T* p, std::size_t n)
        {return a_->deallocate(p, n * sizeof(T));}

private:
template <class T1, std::size_t N1, std::size_t A1, class T2,
std::size_t N2, std::size_t A2>
friend bool operator==(const salloc<T1, N1, A1>&,
const salloc<T2, N2, A2>&);
template <class, std::size_t, std::size_t> friend class salloc;
arena_type* a_; // arena from which to allocate storage
};

template <class T1, std::size_t N1, std::size_t A1, class T2, std::size_t N2,
std::size_t A2>
inline bool operator==(const salloc<T1, N1, A1>& a,
const salloc<T2, N2, A2>& b)
{return N1 == N2 && A1 == A2 && a.a_ == b.a_;}

template <class T1, std::size_t N1, std::size_t A1, class T2, std::size_t N2,
std::size_t A2>
inline bool operator!=(const salloc<T1, N1, A1>& a,
const salloc<T2, N2, A2>& b)
{return !(a == b);}
```

```cpp
#include <vector>
#include <list>
#include <iostream>
#include "salloc.hpp"

int main() {
    using alloc = salloc<int, 1024, sizeof(int)>;
    alloc::arena_type a;
    std::vector<int, alloc> v{{0, 1, 2, 3}, a};
    std::vector<int, alloc> w{{0, 2, 4, 6}, a};
    std::list<int, alloc> p{{1, 3, 5, 7}, a};
    std::cout << a.free() << '\n';
    v.push_back(42);
    for (auto&& i : v) {std::cout << i << '\n';}
    for (auto&& i : w) {std::cout << i << '\n';}
    for (auto&& i : p) {std::cout << i << '\n';}
    std::cout << a.free() << '\n';

    // std::vector<int, alloc> x(1024);
    // std::list<int, alloc> y;
    // ERROR: allocator cannot be default constructed
}
```

- 使用分配器的容器有时被称为分配器感知容器
- 开发分配器感知容器通常比开发不使用分配器的容器困难得多
- 分配器返回的指针类型不一定与元素类型的指针相同，这有时会使代码有些复杂
- 然而，实现分配器感知容器的大部分复杂性源于分配器传播问题

## std::allocator_traits 类模板

- 分配器旨在通过分配器用户（例如容器）间接通过特征类 std::allocator_traits 使用
- 声明：
  `template <class Alloc> struct allocator_traits;`
- allocator_traits 为容器使用的分配器提供统一接口
- 分配器类型的一些属性是可选的
- 在分配器类型未指定可选属性的情况下，allocator_traits 提供默认值
- `std::allocator_traits` 中的分配器属性用于控制分配器的横向传播
- 容器复制构造函数通过调用 `allocator_traits` 中的 `select_on_container_copy_construction` 获取新容器的分配器
- 容器移动构造函数始终通过移动传播分配器
- 容器复制赋值仅在 `allocator_traits` 中的 `propagate_on_container_copy_assignment` (POCCA) 为 true 时才替换（被复制到的容器中的）分配器
- 容器移动赋值仅在 `allocator_traits` 中的 `propagate_on_container_move_assignment` (POCMA) 为 true 时才替换（被移动到的容器中的）分配器
- 容器交换仅在 `allocator_traits` 中的 `propagate_on_container_swap` (POCS) 为 true 时才交换两个容器的分配器
- 如果 POCS 为 false，交换两个分配器不相等的标准库容器是未定义行为（因为交换不得使迭代器失效，而在这种情况下迭代器将不得不失效）

## Allocator-Traits 查询示例

```cpp
#include <memory>
#include <type_traits>
#include <boost/interprocess/managed_shared_memory.hpp>
#include <boost/interprocess/allocators/allocator.hpp>
#include <iostream>

template <class T> void print(std::ostream& out = std::cout) {
    out << std::is_same_v<typename T::pointer, typename T::value_type*> << ' '
        << std::is_same_v<typename T::const_pointer,
                          const typename T::value_type*> << ' '
        << T::is_always_equal::value << ' '
        << T::propagate_on_container_move_assignment::value << ' '
        << T::propagate_on_container_copy_assignment::value << ' '
        << T::propagate_on_container_swap::value << '\n';
}

int main() {
    namespace bi = boost::interprocess;
    print<std::allocator_traits<std::allocator<int>>>();
    print<std::allocator_traits<bi::allocator<int>,
              bi::managed_shared_memory::segment_manager>>>();
}

/* Output:
1 1 1 1 0 0
0 0 0 0 0 0
*/
```



## 可选值示例

- 考虑名为 `optval` 的容器类模板，它可以持有可选值
- 类模板基于元素类型 `T` 和分配器类型
- 容器对象处于以下两种状态之一：
  - 1 持有类型 `T` 的值
  - 2 不持有任何值
- 可以查询容器是否持有值，如果是，则访问持有的值
- 想要将类型 `T` 的对象存储在从 *分配器* 获得的内存中
- 示例说明在容器类中使用分配器的基本方法

```cpp
#include <memory>
#include <type_traits>
#include <utility>

template <class T, class Alloc = std::allocator<T>>
class optval : private Alloc {
public:
    using value_type = T;
    using allocator_type = Alloc;
private:
    using traits = typename std::allocator_traits<Alloc>;
public:
    using pointer = typename traits::pointer;
    using const_pointer = typename traits::const_pointer;
    optval(std::allocator_arg_t, const allocator_type& alloc) :
        Alloc(alloc), value_(nullptr) {}
    optval() : optval(std::allocator_arg, allocator_type()) {}
    optval(std::allocator_arg_t, const allocator_type& alloc,
        const optval& other);
    optval(const optval& other);
    optval(std::allocator_arg_t, const allocator_type& alloc, optval& other)
        noexcept;
    optval(optval& other) noexcept;
    optval(std::allocator_arg_t, const allocator_type& alloc, const T& value);
    optval(const T& value);
    ~optval();
    optval& operator=(const optval& other);
    optval& operator=(optval&& other)
        noexcept(traits::propagate_on_container_move_assignment::value);
    void swap(optval& other) noexcept;
}
```

## 可选值示例：代码 (2)

```cpp
31      allocator_type get_allocator() const {return alloc_();}
32      bool has_value() const noexcept {return value_;}
33      const T& get() const {return *value_;}
34      void clear() noexcept;
35      void set(const T& value);
36
37   private:
38      pointer copy_(allocator_type a, const value_type& value);
39      allocator_type& alloc_() {return *this;}
40      const allocator_type& alloc_() const {return *this;}
41      pointer value_; // pointer to optional value
42   };
43
44   template <class T, class Alloc>
45   optval<T, Alloc>::optval(const optval& other) : optval(std::allocator_arg,
46      traits::select_on_container_copy_construction(other.alloc_()), other) {}
47
48   template <class T, class Alloc>
49   optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
50      const optval& other) : Alloc(alloc), value_(nullptr) {
51      if (other.value_) value_ = copy_(alloc_(), *other.value_);}
52   }
53
54   template <class T, class Alloc>
55   optval<T, Alloc>::optval(optval& other) noexcept : Alloc(std::move(other)) {
56      value_ = other.value_;
57      other.value_ = nullptr;
58   }
```

## 可选值示例：代码 (3)

```cpp
template <class T, class Alloc>
optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
    optval& other) noexcept : Alloc(alloc) {
    value_ = other.value_;
    other.value_ = nullptr;
}

template <class T, class Alloc>
optval<T, Alloc>::optval(std::allocator_arg_t, const allocator_type& alloc,
    const T& value) : Alloc(alloc), value_(nullptr)
{value_ = copy_(alloc_(), value);}

template <class T, class Alloc>
optval<T, Alloc>::optval(const T& value) : optval(std::allocator_arg,
    allocator_type(), value) {}

template <class T, class Alloc>
optval<T, Alloc>::~optval()
{clear();}
```

```cpp
79 template <class T, class Alloc>
80 auto optval<T, Alloc>::operator=(const optval& other) -> optval& {
81     if (this != &other) {
82         if constexpr(traits::propagate_on_container_copy_assignment::value) {
83             allocator_type a = other.alloc_();
84             pointer p = other.value_ ? copy_(a, *other.value_) : nullptr;
85             clear();
86             alloc_() = other.alloc_();
87             value_ = p;
88         } else {
89             pointer p = other.value_ ? copy_(alloc_(), *other.value_) : nullptr;
90             clear();
91             value_ = p;
92         }
93     }
94     return *this;
95 }
```

## 可选值示例：代码 (5)

```cpp
template <class T, class Alloc>
auto optval<T, Alloc>::operator=(optval&& other)
noexcept(traits::propagate_on_container_move_assignment::value) -> optval& {
    if (this != &other) {
        if constexpr (traits::propagate_on_container_move_assignment::value) {
            clear();
            std::swap(alloc_(), other.alloc_());
            std::swap(value_, other.value_);
        } else if (alloc_() == other.alloc_()) {
            clear();
            std::swap(value_, other.value_);
        } else {
            pointer p = copy_(alloc_(), other.value_);
            std::swap(value_, other.value_);
            other.clear();
            value_ = p;
        }
    }
    return *this;
}

template <class T, class Alloc>
void optval<T, Alloc>::swap(optval& other) noexcept {
    // require POCs to be true or allocators equivalent
    assert(traits::propagate_on_container_swap::value ||
    alloc_() == other.alloc_());
    if constexpr (traits::propagate_on_container_swap::value)
    {std::swap(alloc_(), other.alloc_());}
    std::swap(value_, other.value_);
}
```

```cpp
128\ttemplate <class T, class Alloc>
129\tvoid optval<T, Alloc>::clear() noexcept {
130\t\tif (value_) {
131\t\t\ttraits::destroy(alloc_(), std::addressof(*value_));
132\t\t\ttraits::deallocate(alloc_(), value_, 1);
133\t\t\tvalue_ = nullptr;
134\t\t}
135\t}
136\t
137\ttemplate <class T, class Alloc>
138\tvoid optval<T, Alloc>::set(const T& value) {
139\t\tpointer p = copy_(alloc_(), value);
140\t\tclear();
141\t\tvalue_ = p;
142\t}
143\t
144\ttemplate <class T, class Alloc>
145\tauto optval<T, Alloc>::copy_(allocator_type a, const value_type& value) ->
146\tpointer {
147\t\tpointer p = traits::allocate(alloc_(), 1);
148\t\ttry {traits::construct(a, std::addressof(*p), value);}
149\t\tcatch (...) {
150\t\t\ttraits::deallocate(a, p, 1);
151\t\t\tthrow;
152\t\t}
153\t\treturn p;
154\t}
```

- 在使用带有嵌套容器的有状态分配器时，通常需要确保分配器状态从父容器传播到其后代

- `std::scoped_allocator_adaptor` 可用于解决此类分配器传播问题（即深度分配器传播）

- 声明：
  ```
  template <class OuterAlloc, class... InnerAllocs>
  class scoped_allocator_adaptor : public OuterAlloc;
  ```

- OuterAlloc：嵌套中最外层容器的分配器类型

- InnerAllocs：包含嵌套中每个后续容器分配器类型的参数包

- 如果 InnerAllocs 中的分配器类型数量少于嵌套层数，则最后一个分配器类型会根据需要重复

- 当嵌套中的所有容器都必须使用相同的有状态分配器时，`scoped_allocator_adaptor` 很有用，例如使用共享内存段分配器时的典型情况

```cpp
#include <scoped_allocator>
#include <vector>
#include <list>
#include <iostream>
#include "salloc.hpp"

int main() {
    constexpr std::size_t align = alignof(std::max_align_t);
    using inner_alloc = salloc<int, 1024, align>;
    using inner = inner_alloc::value_type;
    using outer_alloc = salloc<std::list<int, inner_alloc>, 1024,
                               align>;
    using outer = outer_alloc::value_type;
    using alloc = std::scoped_allocator_adaptor<outer_alloc,
                                                inner_alloc>;

    using container = std::vector<outer, alloc>;
    alloc::arena_type a;
    container v(container::allocator_type(a, a));
    v.reserve(4);
    std::list<inner, inner_alloc> p({1, 2, 3}, a);
    v.push_back(p);
    for (auto&& y : v) {
        for (auto&& x : y) {
            std::cout << x << '\n';
        }
    }
}
```

## scoped_allocator_adaptor 示例

```cpp
1 #include <vector>
2 #include <scoped_allocator>
3 #include <boost/interprocess/managed_shared_memory.hpp>
4 #include <boost/interprocess/allocators/adaptive_pool.hpp>
5 
6 namespace bi = boost::interprocess;
7 
8 template <class T>
9 using alloc = typename bi::adaptive_pool<T, typename
10 bi::managed_shared_memory::segment_manager>;
11 
12 int main () {
13 using row = std::vector<int, alloc<int>>;
14 using matrix = std::vector<row,
15 std::scoped_allocator_adaptor<alloc<row>>>;
16 bi::managed_shared_memory s(bi::create_only, "data", 8192);
17 matrix v(s.get_segment_manager());
18 v.resize(4);
19 for (int i = 0; i < 4; ++i) {v[i].push_back(0);}
20 bi::shared_memory_object::remove("data");
21 }
```





### Section 3.1.4
## References

- 1. T. Koppe, C++ 分配器访问者指南, https://rawgit.com/google/cxx-std-draft/allocator-paper/allocator_user_guide.html.

- 1. Alisdair Meredith, 使分配器工作, CppCon, 2014 年 9 月 10 日。可在线观看 http://youtu.be/YkiYOP3d64E 和 http://youtu.be/Q5kyiFevMJQ。（此演讲分两部分。）

- 2. Alisdair Meredith, C++11 中的分配器, C++Now, 美国科罗拉多州阿斯彭, 2013 年 5 月。可在线观看 https://youtu.be/v7B_8IbHjxA。

- 3. Andrei Alexandrescu, std::allocator 与分配的关系，犹如 std::vector 与困扰的关系, CppCon, 美国华盛顿州贝尔维尤, 2015 年 9 月 24 日。可在线观看 https://youtu.be/LIb3L4vKZ7U。

- 4. Alisdair Meredith, 面向 std2 的分配器模型, CppCon, 美国华盛顿州贝尔维尤, 2017 年 9 月 25 日。可在线观看 https://youtu.be/oCi_QZ6K_qk。

本演讲解释了分配器如何从 C++98 演进到 C++17，并简要说明它们在未来 C++ 标准版本中可能的进一步演进。

- 5. Bob Steagall, 如何编写自定义分配器, CppCon, 美国华盛顿州贝尔维尤, 2017 年 9 月 28 日。可在线观看 https://youtu.be/kSWflushlvB8。

本演讲讨论了如何为 C++14/C++17 编写分配器，以及如何在容器中使用此类分配器。

- 6. Bob Steagall, 测试分配器感知能力的极限, C++Now, 美国科罗拉多州阿斯彭, 2017 年 5 月 18 日。可在线观看 https://youtu.be/fmJfKm9ano8。

本演讲简要介绍了分配器，然后描述了分配器的测试套件，并展示了使用此测试套件获得的一些结果。

- 7. Pablo Halpern, 现代分配器：优秀部分, CppCon, 美国华盛顿州贝尔维尤, 2017 年 9 月 29 日。可在线观看 https://youtu.be/v3dz-AKOVL8。

本演讲介绍了多态分配器，并探讨了一个多态分配器及使用多态分配器的容器的简单示例。

- 8. Sergey Zubkov, 从安全到性能再到 GPU 编程：探索现代分配器, CppCon, 美国华盛顿州贝尔维尤, 2017 年 9 月 25 日。可在线观看 https://youtu.be/HdQ4a0ZyuHw。

- 9. Stephan Lavavej, STL 特性与实现技术, CppCon, 美国华盛顿州贝尔维尤, 2014 年。可在线观看 https://youtu.be/dTeKf50ek2c。

本演讲简要讨论了 C++11 中的分配器，时间为 26:26–31:32。

## Section 3.2
### 智能指针

### Section 3.2.1
### 简介

### 内存管理、所有权和原始指针

- 动态分配内存块的所有者有责任在不再需要时释放该内存
- 因此，管理动态分配的内存本质上归结为所有权管理问题
- 原始指针与其所指向的内存不存在任何所有权关系
- 因此，原始指针本身不直接参与内存管理（例如，释放）
- 在存在异常时，原始指针常常会出问题，因为此类指针不知道如何释放其所指向的内存
- 原始指针应仅在无需对被指对象承担所有权责任的情况下使用（例如，仅观察对象而不管理其关联内存）

### 智能指针

- 智能指针是具有与原始指针类似接口的对象（例如，提供间接/解引用和赋值等操作），但提供了一些额外功能
- 智能指针为管理内存资源（即所指向的内存）提供 RAII 机制
- 与原始指针不同，智能指针拥有其所指向的内存
- 因此，智能指针必须提供在不再需要时释放所指向内存的机制
- 有些智能指针类型仅允许独占所有权，而其他类型允许共享所有权
- 智能指针的析构函数会在不再需要时释放指针所指向的内存（即，不再有其他所有者）
- 智能指针在编写异常安全代码中起着关键作用
- 当需要跟踪一块内存的所有权时（例如，以便在不再需要时对其进行释放），应始终使用智能指针（而非原始指针）

## Section 3.2.2
### std::unique_ptr 类模板

- `std::unique_ptr` 是 *智能指针*，通过指针保留对对象的 *独占* 所有权
- 声明：

```
template <class T, class Deleter = std::default_delete<T>>
class unique_ptr;
```

- `T` 是要管理的对象的类型（即，被拥有的对象）
- `Deleter` 是用于删除被拥有对象的可调用实体
- 还通过偏特化正确处理数组类型（例如，`T` 可以是 `char` 数组）
- 当 `unique_ptr` 对象超出作用域时，被拥有的对象会被销毁
- 不能有两个 `unique_ptr` 对象拥有同一个对象
- `unique_ptr` 对象是 *可移动* 的；移动操作转移所有权
- `unique_ptr` 对象 *不可复制*，因为复制会创建额外的所有者
- `std::make_unique` 模板函数常用于创建 `unique_ptr` 对象（出于异常安全考虑）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_703_0.png)

- 合理的实现在以下情况下对删除器状态的内存开销为零：
  - 默认删除器
  - 无状态的函子/闭包类型的删除器
- 如果删除器状态没有内存开销，unique_ptr 的内存开销与原始指针相同

### 构造、析构和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| constructor | 构造新的 `unique_ptr` |
| destructor | 销毁托管对象（如果有） |
| operator= | 赋值 `unique_ptr` |

### 修改器

| 成员名称 | 描述 |
| :--- | :--- |
| release | 返回托管对象的指针并释放所有权 |
| reset | 替换托管对象 |
| swap | 交换托管对象 |

### 观察器

| 成员名称 | 描述 |
| :--- | :--- |
| get | 返回托管对象的指针 |
| get_deleter | 返回用于销毁托管对象的删除器 |
| operator bool | 检查是否存在关联的托管对象 |

### 解引用/下标访问

| 成员名称 | 描述 |
| :--- | :--- |
| `operator*` | 解引用托管对象的指针 |
| `operator->` | 解引用托管对象的指针 |
| `operator[]` | 提供对托管数组的索引访问 |

### std::unique_ptr 示例

```
#include <memory>
#include <cassert>

void func() {
    auto p1(std::make_unique<int>(42));
    assert(*p1 == 42);

    // std::unique_ptr<int> p3(p1); // ERROR: not copyable
    // p3 = p1; // ERROR: not copyable

    std::unique_ptr<int> p2(std::move(p1)); // OK: movable
    // Transfers ownership from p1 to p2, invalidating p1.
    assert(p1.get() == nullptr && *p2 == 42);

    p1 = std::move(p2); // OK: movable
    // Transfers ownership from p2 to p1, invalidating p2.
    assert(p2.get() == nullptr && *p1 == 42);

    p1.reset();
    // Invalidates p1.
    assert(p1.get() == nullptr);
}
```

```cpp
#include <memory>
#include <cassert>

int main() {
    auto p0 = std::make_unique<int>(0);
    assert(*p0 == 0);
    int* r0 = p0.get();
    auto p1 = std::make_unique<int>(1);
    assert(*p1 == 1);
    auto r1 = p1.get();
    p0.swap(p1);
    assert(p0.get() == r1 && p1.get() == r0);
    p1.swap(p0);
    assert(p0.get() == r0 && p1.get() == r1);
    p1.reset();
    assert(p1.get() == nullptr);
    assert(!p1);
    int* ip = p1.release();
    assert(!p1);
    // ... Do not throw exceptions here.
    delete ip;
    p1.reset(new int(42));
    assert(*p1 == 42);
}
```

### 示例：带自定义删除器的 std::unique_ptr

```
#include <memory>
#include <iostream>
#include <cstring>
#include <cstdlib>

using up = std::unique_ptr<char[], void(*)(char*)>;

char *allocate(std::size_t n) {
    return static_cast<char*>(std::malloc(n));
}

void deallocate(char* p) {
    std::cout << "deallocate called\n";
    std::free(p);
}

up string_duplicate(const char *s) {
    std::size_t len = std::strlen(s);
    up result(allocate(len + 1), deallocate);
    std::strcpy(result.get(), s);
    return result;
}

int main() {
    auto p = string_duplicate("Hello, World!");
    std::cout << p.get() << '\n';
}
```





### 第 3.2.3 节

### std::shared_ptr 类模板

### std::shared_ptr 模板类

- std::shared_ptr 是一种智能指针，通过指针保留对对象的共享所有权
- 声明：
  - `template <class T> class shared_ptr;`
- T 是要管理的对象类型（即被拥有对象）
- 多个 `shared_ptr` 对象可以拥有同一个对象
- 当最后一个剩余的拥有 `shared_ptr` 对象被销毁、通过赋值被分配另一个指针，或通过 `reset` 重置时，被拥有对象会被删除
- `shared_ptr` 对象可移动，移动转移所有权
- `shared_ptr` 对象可复制，复制创建额外所有者
- `shared_ptr` 对象本身的线程安全性有保证，但被拥有对象没有
- `std::make_shared`（以及 `std::allocate_shared`）常用于创建 `shared_ptr` 对象（出于效率和异常安全性两方面的考虑）
- `shared_ptr` 的开销大于 `unique_ptr`，因此除非需要共享所有权，否则应优先使用 `unique_ptr`

![](img/da2ec4e77cea642206efbf3f8d9a5caf_711_0.png)

- 每个 `shared_ptr<T>` 对象包含：
  - 指向类型 T 对象的指针（即托管对象或其子对象）
  - 指向控制块的指针
- 控制块包含：
  - 指向托管对象的指针（用于删除）
  - 使用计数：指向该对象的 `shared_ptr` 实例数量
  - 弱计数：稍后讨论
  - 其他数据（即删除器和分配器）
- 当使用计数达到零时，托管对象被删除
- `make_shared` 可以允许控制块和托管对象的内存在单次内存分配中一起分配

```
shared_ptr<T>
Pointer to T Object
Pointer to Control Block

Control Block
Pointer to Managed Object
Use Count (1)
Weak Count (1)
Other Data

Managed Object
::
T Object
::
```

```
shared_ptr<T>

Pointer to T Object
Pointer to Control Block

shared_ptr<T>

Pointer to T Object
Pointer to Control Block

Control Block

Pointer to Managed Object
Use Count (2)
Weak Count (1)
Other Data

Managed Object

...
T Object
...
```

![](img/da2ec4e77cea642206efbf3f8d9a5caf_714_0.png)

### 构造、析构和赋值

| 成员名称 | 描述 |
|---|---|
| constructor | 构造新的 `shared_ptr` |
| destructor | 如果不再有其他引用，则销毁托管对象 |
| operator= | 赋值 `shared_ptr` |

### 修改器

| 成员名称 | 描述 |
|---|---|
| reset | 替换托管对象 |
| swap | 交换托管对象 |

### 观察器

| 成员名称 | 描述 |
|---|---|
| `get` | 返回指向托管对象的指针 |
| `use_count` | 返回引用同一托管对象的 `shared_ptr` 对象数量 |
| `unique` | 检查托管对象是否仅由当前 `shared_ptr` 实例管理 |
| `operator bool` | 检查是否存在关联的托管对象 |
| `owner_before` | 提供基于所有者的共享指针排序 |

### 解引用/下标访问

| 成员名称 | 描述 |
|---|---|
| `operator*` | 解引用指向托管对象的指针 |
| `operator->` | 解引用指向托管对象的指针 |
| `operator[]` | 提供对托管数组的索引访问 |

```cpp
#include <memory>
#include <cassert>

int main() {
    auto p1(std::make_shared<int>(0));
    assert(*p1 == 0 && p1.use_count() == 1 && p1.unique());

    std::shared_ptr<int> p2(p1);
    assert(*p2 == 0 && p2.use_count() == 2 && !p2.unique());

    *p2 = 42;
    assert(*p1 == 42);

    p2.reset();
    assert(!p2);
    assert(*p1 == 42 && p1.use_count() == 1 && p1.unique());

    int* ip = p1.get();
    assert(*ip == 42);

    ip = p2.get();
    assert(ip == nullptr);
}
```

### std::shared_ptr 与 const

```cpp
#include <memory>
#include <iostream>
#include <string>

int main() {
  std::shared_ptr<std::string> s =
    std::make_shared<std::string>("hello");

  std::shared_ptr<const std::string> cs = s;

  *s = "goodbye";

  // *cs = "bonjour"; // ERROR: const

  std::cout << *cs.get() << '\n';
}
```

```cpp
#include <memory>
#include <vector>
#include <cassert>
#include <iostream>

struct Widget {
  Widget(int i_, const std::vector<int>& v_) :
    i(i_), v(v_) {}
  ~Widget() {std::cout << "destructor called\n";}
  int i;
  std::vector<int> v;
};

int main() {
  auto wp(std::make_shared<Widget>(42,
    std::vector<int>{1, 2, 3}));
  assert(wp.use_count() == 1);
  assert(wp->i == 42 && wp->v.size() == 3);
  std::shared_ptr<std::vector<int>> vp(wp, &wp->v);
  assert(wp.use_count() == 2 && vp.use_count() == 2);
  assert(vp->size() == 3);
  wp = nullptr; // equivalently: wp.reset();
  // managed Widget object not destroyed
  assert(wp.use_count() == 1 && vp->size() == 3);
  vp = nullptr; // equivalently: vp.reset();
  // managed Widget object destroyed
  // ...
}
```

### 示例：指向托管对象子对象的共享指针（续 1）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_720_0.png)

### 示例：指向托管对象子对象的共享指针（续 2）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_721_0.png)

- 可能希望类对象能够生成指向自身的额外 `shared_ptr` 实例
- 要求对象能够访问其关联 `shared_ptr` 控制块中的信息
- 通过使用 `std::enable_shared_from_this` 类模板可以获取此类信息的访问权限
- 声明：
  - `template <class T> class enable_shared_from_this;`
- T 是被 `shared_ptr` 管理的对象类型
- 类可以继承自 `enable_shared_from_this` 以继承 `shared_from_this` 成员函数，这些函数可用于获取指向 *this 的 `shared_ptr` 实例
- `shared_from_this` 被重载以提供 const 和非 const 两个版本

```cpp
#include <memory>
#include <cassert>

// Aside: This is an example of the CRTP.
class Widget : public std::enable_shared_from_this<Widget>
{
public:
  std::shared_ptr<Widget> getSharedPtr() {
    return shared_from_this();
  }
  std::shared_ptr<const Widget> getSharedPtr() const {
    return shared_from_this();
  }
  // ...
};

int main() {
  std::shared_ptr<Widget> a(new Widget);
  std::shared_ptr<Widget> b = a->getSharedPtr();
  assert(b == a);
  std::shared_ptr<const Widget> c = a->getSharedPtr();
  assert(c == a);
}
```

```cpp
#include <memory>
#include <array>
#include <string>
#include <iostream>

using namespace std::literals;

int main() {
    std::array<std::shared_ptr<const std::string>, 3> all = {
        std::make_shared<const std::string>("apple"s),
        std::make_shared<const std::string>("orange"s),
        std::make_shared<const std::string>("banana"s)
    };
    std::array<std::shared_ptr<const std::string>, 2> some = {
        all[0], all[1]
    };

    for (auto& x : all) {
        std::cout << *x << ' ' << x.use_count() << '\n';
    }
}

/* output:
apple 2
orange 2
banana 1
*/
```

![](img/da2ec4e77cea642206efbf3f8d9a5caf_725_0.png)

## 第 3.2.4 节

### `std::weak_ptr` 类模板

- `std::shared_ptr` 的引用计数特性在存在循环引用时会导致内存泄漏
- 此类循环应使用 `std::weak_ptr` 打破（稍后讨论）

```cpp
#include <memory>
#include <iostream>
#include <cassert>

struct Node {
    Node(int id_) : id(id_) {}
    ~Node() {std::cout << "destroying node " << id << '\n';}
    std::shared_ptr<Node> parent;
    std::shared_ptr<Node> left;
    std::shared_ptr<Node> right;
    int id;
};

void func() {
    std::shared_ptr<Node> root (std::make_shared<Node>(1));
    assert(root.use_count() == 1);
    root->left = std::make_shared<Node>(2);
    assert(root.use_count() == 1 &&
        root->left.use_count() == 1);
    root->left->parent = root;
    assert(root.use_count() == 2 &&
        root->left.use_count() == 1);
    // When root is destroyed, the reference count for each
    // of the managed Node objects does not reach zero, and
    // no Node object is destroyed.
    // Node::~Node is not called here
}
```



![](img/da2ec4e77cea642206efbf3f8d9a5caf_729_0.png)

创建新节点，由 root 引用

![](img/da2ec4e77cea642206efbf3f8d9a5caf_730_0.png)

- 创建新节点，将其设为根节点的左子节点（未设置父链接）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_731_0.png)

为根节点的左子节点设置父链接

![](img/da2ec4e77cea642206efbf3f8d9a5caf_732_0.png)

销毁 root 后，两个节点均未被销毁

- `std::weak_ptr` 是 *智能指针*，它持有对由 `std::shared_ptr` 管理的对象的 *非拥有*（即，“弱”）引用

- 必须将 `weak_ptr` 转换为 `std::shared_ptr` 才能访问被引用对象

- 声明：
  `template <class T> class weak_ptr;`

- T 是被引用对象的类型

- `weak_ptr` 对象是 *可移动* 和 *可复制* 的

- `std::weak_ptr` 用于与 `std::shared_ptr` 一起打破循环引用

## 构造、销毁和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造新的 `weak_ptr` |
| 析构函数 | 销毁 `weak_ptr` |
| `operator=` | 赋值 `weak_ptr` |

## 修改器

| 成员名称 | 描述 |
| :--- | :--- |
| `reset` | 替换被管理的对象 |
| `swap` | 交换被管理的对象 |

## 观察者

| 成员名称 | 描述 |
|---|---|
| 使用计数 | 返回指向同一被管理对象的 `shared_ptr` 对象数量 |
| 已过期 | 检查被引用对象是否已被删除 |
| 锁定 | 创建管理被引用对象的 `shared_ptr` |
| 所有者前序 | 提供基于所有者的弱指针排序 |

![](img/da2ec4e77cea642206efbf3f8d9a5caf_736_0.png)

- 每个 `shared_ptr<T>` 和 `weak_ptr<T>` 对象包含：
  - 指向类型 T 对象的指针（即，被管理对象或其子对象）
  - 指向控制块的指针

- 控制块包含：
  - 指向被管理对象的指针（用于删除）
  - 使用计数：指向该对象的 `shared_ptr` 实例数量
  - 弱计数：指向该对象的 `weak_ptr` 实例数量，如果使用计数非零则加一
  - 其他数据（即，删除器和分配器）

- 当使用计数达到零时，删除被管理对象

- 当弱计数达到零时，删除控制块（这也意味着使用计数也是零）

shared_ptr 析构函数伪代码:

```
decrement use count and if it reaches zero {
    delete managed object
    decrement weak count and if it reaches zero {
        delete control block
    }
}
```

weak_ptr 析构函数伪代码:

```
decrement weak count and if it reaches zero {
    delete control block
}
```

- 必须是线程安全的

```cpp
#include <memory>
#include <iostream>
#include <cassert>

void func(std::weak_ptr<int> wp) {
    auto sp = wp.lock();
    if (sp) {
        std::cout << *sp << '\n';
    } else {
        std::cout << "expired\n";
    }
}

int main() {
    std::weak_ptr<int> wp;
    {
        auto sp = std::make_shared<int>(42);
        wp = sp;
        assert(wp.use_count() == 1 && wp.expired() == false);
        func(wp);
        // When sp destroyed, wp becomes expired.
    }
    assert(wp.use_count() == 0 && wp.expired() == true);
    func(wp);
}
```

```cpp
#include <memory>
#include <iostream>
#include <cassert>

struct Node {
    Node(int id_) : id(id_) {}
    ~Node() {std::cout << "destroying node " << id << '\n';}
    std::weak_ptr<Node> parent;
    std::shared_ptr<Node> left;
    std::shared_ptr<Node> right;
    int id;
};

void func() {
    std::shared_ptr<Node> root (std::make_shared<Node>(1));
    assert(root.use_count() == 1);
    root->left = std::make_shared<Node>(2);
    assert(root.use_count() == 1 &&
           root->left.use_count() == 1);
    root->left->parent = root;
    assert(root.use_count() == 1 &&
           root->left.use_count() == 1);
    // The reference count for each of the managed Node
    // objects reaches zero, and these objects are
    // destroyed.
    // Node::~Node is called twice here
}
```

![](img/da2ec4e77cea642206efbf3f8d9a5caf_740_0.png)

- 创建了新节点，由 root 引用

## 避免循环引用示例（续 2）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_741_0.png)

创建了新节点，将其设为根节点的左子节点（未设置父链接）

## 避免循环引用示例（续 3）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_742_0.png)

为根节点的左子节点设置父链接（该父链接为 weak_ptr）

## 避免循环引用示例（续 4）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_743_0.png)

- 开始销毁 `root`；递减使用计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_744_0.png)

- 开始销毁根节点；r 已被销毁；即将销毁 1

![](img/da2ec4e77cea642206efbf3f8d9a5caf_745_0.png)

- 开始销毁 1（在根节点中）；递减使用计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_746_0.png)

- 开始销毁左节点

![](img/da2ec4e77cea642206efbf3f8d9a5caf_747_0.png)

- 开始销毁左节点中的 p；递减弱计数（其尚未达到零）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_748_0.png)

- 已销毁左节点中的 p，并完成左节点的销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_749_0.png)

- 左节点已被销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_750_0.png)

- 继续销毁根节点中的 1；递减弱计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_751_0.png)

- 已销毁根节点（先前已销毁）左子节点的控制块

![](img/da2ec4e77cea642206efbf3f8d9a5caf_752_0.png)

- 完成销毁根节点中的 l；已销毁根节点中的 p；并完成根节点的销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_753_0.png)

- 根节点已被销毁

![](img/da2ec4e77cea642206efbf3f8d9a5caf_754_0.png)

- 继续销毁 root；递减弱计数，其达到零

![](img/da2ec4e77cea642206efbf3f8d9a5caf_755_0.png)

- 已销毁控制块

## 避免循环引用示例（续 1）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_756_0.png)

- root 已被销毁

## 第 3.2.5 节

### boost::intrusive_ptr 类模板

- `boost::intrusive_ptr` 提供侵入式共享指针类型

- 除了是侵入式之外，与 `boost::shared_ptr` 类似（而 `boost::shared_ptr` 与 `std::shared_ptr` 类似）

- 声明：
  `template <class T> class intrusive_ptr;`

- T 是被引用对象的类型

- 通过调用用户提供的签名为 `void intrusive_ptr_add_ref(T*)` 的函数来添加新引用

- 通过调用用户提供的签名为 `void intrusive_ptr_release(T*)` 的函数来消除引用

- `intrusive_ptr_release` 负责在引用计数达到零时销毁底层对象

![](img/da2ec4e77cea642206efbf3f8d9a5caf_759_0.png)

- `intrusive_ptr` 本身的内存开销与原始指针相同

- 被管理对象（类型 T）必须提供引用计数手段，该手段通过用户提供的函数 intrusive_ptr_add_ref 和 intrusive_ptr_release 访问

```cpp
#include <boost/intrusive_ptr.hpp>
#include <iostream>
#include <string>
#include <cassert>

class Person {
public:
    Person(const std::string& name) : name_(name),
        refCount_(0) {}
    void hold() {++refCount_;}
    void release() {if (--refCount_ == 0) {delete this;}}
    unsigned refCount() const {return refCount_;}
private:
    ~Person() {std::cout << "dtor called\n";}
    std::string name_;
    unsigned refCount_; // reference count
};

void intrusive_ptr_add_ref(Person* p) {p->hold();}
void intrusive_ptr_release(Person* p) {p->release();}

int main() {
    boost::intrusive_ptr<Person> a(new Person("Bjarne"));
    {
        boost::intrusive_ptr<Person> b = a;
        assert(a->refCount() == 2);
    }
    assert(a->refCount() == 1);
}
```





## 第 3.2.6 节

### 智能指针使用示例

### 临时堆分配对象

- 在函数/块内部为临时用途创建堆分配对象
- 离开函数/块时对象将自动释放

```cpp
#include <memory>

void func() {
    // ...
    int size = /* ... */;
    auto buffer(std::make_unique<char[]>(size));
    // ... (use buffer)
    // when buffer destroyed, pointee automatically
    // freed
}
```

### 解耦的 Has-A 关系

- 与其将对象作为类成员，不如将对象存储在类外部，并将对象指针作为类成员
- 可能希望针对以下对象这样做：
  - 是可选的（例如，并非始终使用或延迟初始化）
  - 具有多个基类/派生类型之一
- 类对象中的指针拥有解耦对象

```cpp
#include <memory>

class Widget {
// ...
private:
// ...
    std::unique_ptr<Type> item_;
// decoupled object has type Type
};
```

- 数组存储在类对象外部，数组大小固定但在运行时确定

- 类对象拥有拥有解耦数组的指针

```cpp
#include <memory>

class Widget {
public:
    using Element = int;
    Widget(std::size_t size) :
        array_(std::make_unique<Element[]>(size),
        size_(size) {}
    // ...
private:
    // ...
    const std::unique_ptr<Element[]> array_;
    std::size_t size_;
};
```

- 接口和实现分布在两个类中：（即，句柄类和实体类）
- 称为指向实现（pimpl）惯用法
- 例如，可用于减少编译时依赖（以便加快编译速度）
- 类对象拥有拥有实现对象的指针

```cpp
#include <memory>

class Widget {
// ...
private:
    class Impl; // defined elsewhere
    const std::unique_ptr<Impl> impl_;
    // incomplete type Impl is allowed
    // ...
};
```

- 树，树拥有根节点，每个节点拥有其子节点
- 递归销毁节点可能导致栈溢出问题，尤其是对于不平衡树（但可以通过从下往上拆解树来避免此类问题）

```cpp
#include <memory>
#include <array>

class Tree {
public:
    class Node {
        // ...
    private:
        std::array<std::unique_ptr<Node>, 2> children_;
        // owning pointers (parent owns children)
        Node* parent_; // non-owning pointer
        // ...
    };
    // ...
private:
    std::unique_ptr<Node> root_;
    // ...
};
```

### 双向链表

- 双向链表，列表拥有第一个列表节点，每个列表节点拥有其后继节点
- 递归销毁节点可能导致栈溢出问题，对于足够大的列表（但通过额外工作可以避免深度递归）

```cpp
#include <memory>

class List {
public:
    class Node {
        // ...
    private:
        std::unique_ptr<Node> next_;
        // owning pointer (node owns successor)
        Node* prev_; // non-owning pointer
    };
    // ...
private:
    // ...
    std::unique_ptr<Node> head_;
};
```

### 提供强引用的树

- 为节点中的数据提供强引用的树
- 树拥有根节点，每个节点拥有其子节点
- 节点数据的访问器返回持有使节点保持存活的指针的对象

```cpp
#include <memory>

#include <array>

class Tree {
public:
    using Data = /* ... */;
    class Node {
        // ...
    private:
        std::array<std::shared_ptr<Node>, 2> children_;
        std::weak_ptr<Node> parent_;
        Data data_;
    };
    std::shared_ptr<Data> find(/* ... */) {
        std::shared_ptr<Node> sp;
        // ...
        return {sp, &(sp->data)};
        // use shared_ptr aliasing constructor
    }
private:
    std::shared_ptr<Node> root_;
};
```

- 封装的有向无环图（DAG），图拥有根节点，每个节点拥有其子节点

- 图对象中的指针拥有根节点

- 每个节点对象中的指针拥有子节点

```cpp
#include <memory>
#include <vector>

class Dag {
public:
    class Node {
    // ...
    private:
        std::vector<std::shared_ptr<Node>> children_;
        // owning pointers
        std::vector<Node*> parents_;
        // non-owning pointers
        // ...
    };

private:
    std::vector<std::shared_ptr<Node>> roots_;
    // owning pointers
};
```

- 在堆上返回对象的工厂函数
- 如果对象不会被共享，工厂函数应使用 `std::unique_ptr`
- 如果对象会被共享，工厂函数应使用 `std::shared_ptr`
- 如果共享和非共享情况都很常见，请分别使用 `std::unique_ptr` 和 `std::shared_ptr` 提供工厂函数

```cpp
#include <memory>

std::unique_ptr<Widget> makeWidget() {
    return std::make_unique<Widget>();
}

std::shared_ptr<Gadget> makeGadget() {
    return std::make_shared<Gadget>();
}
```

### 带缓存的工厂函数

- 堆上的对象缓存
- 缓存中的对象只有在有外部用户时才应继续存活
- 返回给用户的对象是拥有指针
- 缓存条目持有指向相应对象的非拥有指针

```cpp
#include <memory>

std::shared_ptr<Widget> makeWidget(int id) {
    static std::map<int, std::weak_ptr<Widget>> cache;
    static std::mutex mut;
    std::lock_guard<std::mutex> lock(mut);
    auto sp = cache[id].lock();
    if (!sp) {
        sp = std::make_shared<Widget>(id);
        cache[id] = sp;
    }
    return sp;
}
```

## 第 3.2.7 节

## 参考文献

1. Michael VanLoon，闪电演讲：智能指针解剖，CppCon，美国华盛顿州贝尔维尤，2014年9月9日。在线可用 https://youtu.be/bxaj_0o4XAI.

2. Herb Sutter，默认无泄漏的 C++……，CppCon，美国华盛顿州贝尔维尤，2016年9月23日。在线可用 https://youtu.be/JfmTagWcqoE.

## 第 3.3 节

### 第 3.3.1 节

### 简介

- 异常是处理异常（即非正常）情况的语言机制
- 异常情况或许最好被理解为代码无法完成其被要求执行的操作的情况，并且通常（但不总是）对应于错误条件
- 异常常用于错误处理
- 异常将信息从错误检测点传播到错误处理点
- 遇到无法处理的错误的代码抛出异常
- 想要处理错误的代码捕获异常并执行处理错误所需的处理
- 异常提供了一种将错误检测与错误处理分开的便捷方式

## 问题

![](img/da2ec4e77cea642206efbf3f8d9a5caf_777_0.png)

- 在低级代码中检测到错误
- 希望在高级代码中处理错误
- 必须将错误信息沿调用链向上传播

- 如果发生任何错误，终止程序
  - 过于严苛

- 从函数返回错误代码（通过返回值、引用参数或全局对象），并让调用者检查错误代码
  - 默认情况下忽略错误（即需要显式操作来检查错误条件）
  - 调用者可能忘记检查错误代码，导致错误未被发现
  - 代码可能会因大量错误代码检查而变得杂乱，从而不利于代码的可读性和可维护性

- 检测到错误时调用错误处理程序
  - 处理程序可能无法或不切实际地从特定错误中恢复（例如，处理程序可能无法访问恢复错误所需的所有信息）

### 示例：传统错误处理

```
1 #include <iostream>
2
3 bool func3() {
4     bool success = false;
5     // ...
6     // return success;
7 }
8
9 bool func2() {
10     if (!func3()) {return false;}
11     // ...
12     return true;
13 }
14
15 bool func1() {
16     if (!func2()) {return false;}
17     // ...
18     return true;
19 }
20
21 int main() {
22     if (!func1()) {
23         std::cout << "failed\n";
24         return 1;
25     }
26     // ...
27 }
```





- 当检测到错误条件时，通过抛出异常（使用 throw 语句）来发出信号
- 异常是描述错误条件的对象
- 抛出的异常由处理程序捕获（在 try 语句的 catch 子句中），该处理程序采取适当措施处理与异常关联的错误条件
- 处理程序可以位于与抛出异常的不同函数中
- 无错误的代码路径往往相对简单，因为不需要显式检查错误条件
- 错误条件不太可能被遗漏，因为未捕获的异常会终止程序

### 示例：异常

```cpp
#include <iostream>
#include <stdexcept>
void func3() {
    bool success = false;
    // ...
    if (!success) { throw std::runtime_error("Yikes!"); }
}
void func2() {
    func3();
    // ...
}
void func1() {
    func2();
    // ...
}
int main() {
    try { func1(); }
    catch (...) {
    std::cout << "failed\n";
    return 1;
    }
    // ...
}
```

### safe_divide 示例：传统错误处理

```cpp
#include <iostream>
#include <vector>
#include <utility>

std::pair<bool, int> safe_divide(int x, int y) {
    if (!y) {
        return std::make_pair(false, 0);
    }
    return std::make_pair(true, x / y);
}

int main() {
    std::vector<std::pair<int, int>> v = {{10, 2}, {10, 0}};
    for (auto p : v) {
        auto result = safe_divide(p.first, p.second);
        if (result.first) {
            int quotient = result.second;
            std::cout << quotient << '\n';
        } else {
            std::cerr << "division by zero\n";
        }
    }
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

class divide_by_zero {};

int safe_divide(int x, int y) {
    if (!y) {
        throw divide_by_zero();
    }
    return x / y;
}

int main() {
    std::vector<std::pair<int, int>> v = {{10, 2}, {10, 0}};
    for (auto p : v) {
        try {
            std::cout << safe_divide(p.first, p.second) <<
            '\n';
        }
        catch (const divide_by_zero& e) {
            std::cerr << "division by zero\n";
        }
    }
}
```

### 异常的优点：

- 异常允许错误处理代码与检测错误的代码轻松分离
- 异常可以轻松将错误信息向上传递多个调用链层级
- 向上调用链传递错误信息由语言管理（无需显式代码）

### 异常的缺点：

- 编写在存在异常时始终表现正确的代码需要格外小心（我们将会看到）
- 尽管在未抛出异常时可能没有运行时开销，但仍有内存开销（用于存储异常抛出时所需的栈展开信息）

## 第 3.3.2 节

### 异常

- 异常是对象
- 对象类型用于指示错误类型
- 对象值用于提供特定错误发生的详细信息
- 异常对象可以是任何类型（内置类型或类类型）
- 为方便起见，标准库提供了一些基本异常类型
- 标准库中的所有异常类（直接或间接）都派生自 `std::exception` 类
- 异常对象通过抛出和捕获在代码的不同部分之间传播
- 异常处理会中断正常控制流

### 派生自 exception 类的异常类

| 类型 | 描述 |
| --- | --- |
| logic_error | 程序中的逻辑错误 |
| runtime_error | 由程序范围之外的情况引起的错误 |
| bad_typeid | typeid 运算符的无效操作数 |
| bad_cast | dynamic_cast 的无效表达式 |
| bad_weak_ptr | 给定的无效 weak_ptr |
| bad_function_call | 函数没有目标 |
| bad_alloc | 存储分配失败 |
| bad_exception | 在某些上下文中使用无效异常类型 |
| bad_variant_access | 以无效方式访问 variant |

### 派生自 bad_cast 类的异常类

| 类型 | 描述 |
| --- | --- |
| bad_any_cast | any 的无效转换 |

### 派生自 logic_error 类的异常类

| 类型 | 描述 |
| --- | --- |
| domain_error | 域错误（例如，负数的平方根） |
| invalid_argument | 无效参数 |
| length_error | 长度过大（例如，将 vector 调整大小超过 max_size） |
| out_of_range | 超出范围的参数（例如，vector::at 中的下标错误） |
| future_error | future 对象上的无效操作 |
| bad_optional_access | 以无效方式访问 optional |

### 派生自 runtime_error 类的异常类

| 类型 | 描述 |
| --- | --- |
| range_error | 范围错误 |
| overflow_error | 算术溢出错误 |
| underflow_error | 算术下溢错误 |
| regex_error | 正则表达式库中的错误 |
| system_error | 操作系统或其他低级错误 |

### 派生自 runtime_error::system_error 类的异常类

| 类型 | 描述 |
| --- | --- |
| ios_base::failure | I/O 失败 |

## 第 3.3.3 节

### 抛出和捕获异常

### 抛出异常

- 抛出异常通过 **throw** 语句完成
- 抛出异常将控制权转移给处理程序
- 传递对象
- 对象类型决定哪些处理程序可以捕获它
- 处理程序通过 **try** 块的 **catch** 子句指定
- 例如

```cpp
throw "OMG!";
```

可以由 **const char*** 类型的处理程序捕获，如：

```cpp
try {
  // ...
}
catch (const char* p) {
  // 在此处处理字符串异常
}
```

- throw 语句初始化称为异常对象的临时对象
- 异常对象类型由 throw 操作数的静态类型决定（因此可能发生切片）
- 如果抛出的对象是类对象，则复制/移动构造函数和析构函数必须可访问
- 临时对象在被捕获前可能被移动/复制多次
- 建议异常对象的类型为用户定义，以减少代码不同部分以冲突方式使用类型的可能性

### 捕获异常

- 异常可以通过 **try-catch** 块的 **catch** 子句捕获
- 可能抛出异常的代码放在 **try** 块中
- 处理异常的代码放在 **catch** 块中
- **try-catch** 块可以有多个 **catch** 子句
- **catch** 子句按指定顺序检查匹配，且仅使用第一个匹配项
- **catch** (...) 可用于捕获任何异常
- 示例：

```cpp
try {
    // 可能抛出异常的代码
}
catch (const std::logic_error& e) {
    // 处理 logic_error 异常
}
catch (const std::runtime_error& e) {
    // 处理 runtime_error 异常
}
catch (...) {
    // 处理其他异常类型
}
```

按引用捕获异常，以便：

- 避免可能抛出异常的复制
- 允许修改异常对象并重新抛出
- 避免切片

```cpp
1 #include <iostream>
2 #include <stdexcept>
3 
4 class Error {
5 public:
6     Error(int value) : value_(value) {}
7     Error(Error& e) : value_(e.value_) {}
8     Error(const Error&) { throw std::runtime_error("copy"); }
9     int get() const { return value_; }
10 private:
11     int value_; // error code
12 };
13 
14 void func2() { throw Error(42); } // might move
15 
16 void func1() {
17     try { func2(); }
18     // catch by value (copy throws)
19     catch (Error e) {
20         std::cerr << "yikes\n";
21     }
22 }
23 
24 int main() {
25     try { func1(); }
26     catch (...) { std::cerr << "exception\n"; }
27 }
```

```cpp
#include <iostream>

class Base {};
class Derived : public Base {};

void func(Base& x) {
    throw x; // always throws Base
}

int main() {
    Derived d;
    try {func(d);}
    catch (Derived& e) {
        std::cout << "Derived\n";
    }
    catch (...) {
        std::cout << "not Derived\n";
    }
}
```

异常对象类型由 throw 表达式的静态类型决定





## 抛出多态

```cpp
#include <iostream>

class Base {
public:
    virtual void raise() { throw *this; }
};

class Derived : public Base {
public:
    virtual void raise() { throw *this; }
};

void func(Base& x) {
    x.raise();
}

int main() {
    Derived d;
    try { func(d); }
    catch (Derived& e) {
        std::cout << "Derived\n";
    }
    catch (...) {
        std::cout << "not Derived\n";
    }
}
```

- 被捕获的异常可以通过不带操作数的 **throw** 语句重新抛出

- 示例：

```cpp
try {
    // code that may throw exception
}
catch (...) {
    throw; // rethrow caught exception
}
```

## 重新抛出示例：异常分发器惯用法

```cpp
void handle_exception() {
    try {throw;};
    catch (const exception_1& e) {
        log_error("exception_1 occurred");
        // ...
    }
    catch (const exception_2& e) {
        log_error("exception_2 occurred");
        // ...
    }
    // ...
}
// ...
void func() {
    try {operation();};
    catch (...) {handle_exception();};
    // ...
    try {another_operation();};
    catch (...) {handle_exception();};
}
```

- 允许重用异常处理代码

## 从抛出点到处理程序的控制转移

- 当抛出异常时，控制权将转移到具有匹配类型的最近处理程序（在 catch 子句中），其中“最近”指的是线程最近进入且尚未退出的 try 块的处理程序
- 如果未找到匹配的处理程序，将调用 `std::terminate()`
- 当控制权从 throw 表达式传递给处理程序时，将为自进入 try 块以来构造的所有自动对象调用析构函数，自动对象按构造顺序的逆序销毁
- 调用从 try 块到 throw 表达式路径上构造的自动对象的析构函数的过程称为 **栈展开**
- 如果构造函数因异常而退出，则对象不被视为已构造（在这种情况下，不会调用析构函数）
- 不要在析构函数中抛出异常，因为异常处理期间会调用析构函数，而在异常处理期间抛出异常将终止程序

## 栈展开示例

```cpp
1 void func1() {
2   std::string dave("dave");
3   try {
4     std::string bye("bye");
5     func2();
6   }
7   catch (const std::runtime_error& e) { // Handler
8     std::cerr << e.what() << '\n';
9   }
10 }
11 
12 void func2() {
13   std::string world("world");
14   func3(0);
15 }
16 
17 void func3(int x) {
18   std::string hello("hello");
19   if (x == 0) {
20     std::string first("first");
21     std::string second("second");
22     throw std::runtime_error("yikes"); // Throw site
23   }
24 }
```

- 调用 func1 将导致在 func3 中抛出异常

- 在栈展开期间，析构函数按 second、first、hello、world 和 bye 的顺序调用（即构造顺序的逆序）；dave 不受影响

## 函数 try 块

- 函数 try 块允许将整个函数包装在 try 块中

- 当控制流到达 catch 块末尾时，函数返回（非 void 函数需要 return 语句）

- 示例：

```cpp
#include <iostream>
#include <stdexcept>

int main()
try {
    throw std::runtime_error("yikes");
}
catch (const std::runtime_error& e) {
    std::cerr << "runtime error " << e.what() << '\n';
}
```

- 虽然函数 try 块可用于任何函数，但最重要的用例是构造函数和析构函数

- 函数 try 块是捕获在数据成员或基类对象构造期间（在进入构造函数体之前）或数据成员或基类对象销毁期间（在析构函数体退出后）抛出的异常的唯一方法

- 构造顺序：
  1. 按类型定义中从左到右列出的基类对象
  2. 按类型定义中从上到下列出的数据成员
  3. 构造函数体

- 销毁顺序是构造顺序的精确逆序，即：
  1. 析构函数体
  2. 按类型定义中从下到上列出的数据成员
  3. 按类型定义中从右到左列出的基类对象

- 对象的生命周期在构造函数完成时开始

- 构造函数可能在以下情况中抛出：
  - 基类对象的构造函数
  - 数据成员的构造函数
  - 构造函数体

- 需要为构造函数体执行清理操作

- 将假设析构函数不抛出异常（因为在析构函数中抛出异常是非常糟糕的主意）

- 在构造函数或析构函数的函数 try 块中捕获的任何异常都会在 catch 块末尾被隐式重新抛出

```cpp
#include <string>
#include <iostream>

struct Base {
    Base() {}
    ~Base() {};
};

class Widget : public Base {
public:
    Widget() {}
    ~Widget() {}
    // ...

private:
    std::string s_;
    std::string t_;
};

int main() {
    Widget w;
    // ...
}
```

```cpp
#include <iostream>
#include <stdexcept>

class Gadget {
public:
    Gadget() {throw std::runtime_error("ctor");}
    ~Gadget() {}
};

class Widget {
public:
    // constructor uses function try block
    Widget()
    try {std::cerr << "ctor body\n";}
    catch (...) {std::cerr << "exception in ctor\n";}
    ~Widget() {std::cerr << "dtor body\n";}
private:
    Gadget g_;
};

int main()
try {Widget w;}
catch (...) {
    std::cerr << "terminating due to exception\n";
    return 1;
}
```

## 第 3.3.4 节

### 异常规范

## noexcept 说明符

- 函数声明中的 noexcept 说明符指示函数是否可以抛出异常

- 带有布尔常量表达式参数的 noexcept 说明符指示如果表达式为真，则函数不抛出异常（否则，可能会抛出）

- 无参数的 noexcept 等同于 noexcept(true)

- 除了析构函数外，不提供 noexcept 说明符等同于 noexcept(false)

- 如果未为析构函数提供 noexcept 说明符，则说明符与隐式声明的说明符相同（在实践中，通常为 noexcept）

- 示例：

```cpp
void func1(); // may throw anything
void func2() noexcept(false); // may throw anything
void func3() noexcept(true); // does not throw
void func4() noexcept; // does not throw
template <class T>
void func5(T) noexcept(sizeof(T) <= 4);
// does not throw if sizeof(T) <= 4
```

- 函数的异常规范是函数类型的一部分

- 示例：
  ```
  void f() noexcept;
  auto g = f; // g is noexcept
  ```

- 函数的异常规范不是函数签名的一部分

- 因此，不能基于 noexcept 说明符进行重载

- 示例：
  ```
  void f();
  void f() noexcept;
  // ERROR: both functions have same signature
  ```

- 用于 **noexcept** 说明符的非平凡 **bool** 表达式在模板中通常很有用

- 示例（交换函数）：

```cpp
#include <type_traits>
#include <utility>

// swap two values
template <class T>
void exchange(T& a, T& b) noexcept (
  std::is_nothrow_move_constructible<T>::value &&
  std::is_nothrow_move_assignable<T>::value) {
  T tmp (std::move(a)); // move construction
  a = std::move(b); // move assignment
  b = std::move(tmp); // move assignment
}
```

- 如果带有 **noexcept(true)** 说明符的函数抛出异常，将立即调用 std::terminate

- 示例：

```cpp
// This function will terminate the program.
void die_die_die() noexcept {
    throw 0;
}
```

- 除非清楚函数的任何合理用法（在当前或 *任何未来* 版本的代码中）都不会抛出异常，否则不宜使用 **noexcept(true)** 说明符

- 在实践中，通常很难保证函数永远不会抛出异常（尤其是在考虑 *所有未来* 版本的代码时）

## 异常和函数调用

- 对于某些（非引用）类类型 T 和某个布尔常量表达式 expr，请考虑如下代码：

```cpp
T func(T) noexcept(expr);
T x;
T y = func(x); // function call
```

- 函数调用可能因以下原因抛出异常：
  1. 参数传递（如果按值传递）
  2. 函数执行（包括 return 语句）

- 在参数传递中，每个参数的构造和销毁发生在调用函数的上下文中

- 因此，调用 noexcept 函数仍可能因参数传递而抛出异常

- 在按值返回的情况下，用于保存返回值的临时对象（如果未被省略）的构造发生在被调用函数的上下文中

- 因此，如果 noexcept 函数按值返回，必须小心不要违反 noexcept 契约





- 如果因参数传递导致的异常必须避免：
  - 按引用传递；或
  - 根据需要确保 **noexcept** 移动和/或拷贝构造函数；或
  - 确保以保证复制省略的方式调用函数

- 如果因按值返回导致的异常必须避免：
  - 根据需要确保 **noexcept** 移动或拷贝构造函数；或
  - 确保以保证复制省略的方式调用函数

### noexcept 运算符

- noexcept 运算符接受表达式并返回 **bool**，指示该表达式是否可能抛出异常

- 不会实际求值该表达式

- 在确定结果时，仅考虑涉及函数的 **noexcept** 规范

- 示例：

```
#include <cstdlib>
#include <cassert>
#include <utility>

void increment(int&) noexcept;
char* memAlloc(std::size_t);

// does not throw exception, but not declared noexcept
void doesNotThrow() {};

int main() {
    assert(noexcept(1 + 1) == **true**);
    assert(noexcept(memAlloc(0)) == **false**);
    // Note: does not evaluate expression
    assert(noexcept(increment(*((int*)0))) == **true**);
    assert(noexcept(increment(std::declval<int&>())) ==
        **true**);
    // Note: only uses noexcept specifiers
    assert(noexcept(doesNotThrow()) == **false**);
}
```

### noexcept 运算符对模板特别有用

### 示例：

```
#include <iostream>

class Int256 { /* ... */ }; // 256-bit integer
class BigInt { /* ... */ }; // arbitrary-precision integer

// function will not throw exception
Int256 operator+(const Int256& x, const Int256& y)
noexcept;

// function may throw exception
BigInt operator+(const BigInt& x, const BigInt& y);

// whether function may throw exception depends on T
template <class T>
T add(const T& x, const T& y) noexcept(noexcept(x + y) &&
std::is_nothrow_move_constructible<T>::value)
{return x + y;}

int main() {
Int256 i1, i2;
BigInt b1, b2;
std::cout << "int " << noexcept(add(1, 1)) << '\n'
<< "Int256 " << noexcept(add(i1, i2)) << '\n'
<< "BigInt " << noexcept(add(b1, b2)) << '\n';
}
```

- 语言提供另一种称为动态异常规范的异常规范说明机制

- 动态异常规范已弃用，不应使用

- 使用 throw 说明符为函数提供异常规范

- 用于指定可能抛出的所有异常类型列表

- 在实践中，这样的列表更多是阻碍而非帮助

- 如果指定了所有允许的异常列表，则必须检查抛出的异常是否为预期类型，这是不必要的开销

- 就编译器优化而言，最重要的是是否可能抛出任何异常（无论类型如何）

## 第 3.3.5 节

### 存储和检索异常

- 可能希望存储异常，然后稍后检索并重新抛出它

- 异常可以使用 `std::exception_ptr` 类型存储

- 当前异常可以使用 `std::current_exception` 检索

- 使用 `std::rethrow_exception` 重新抛出存储在 `exception_ptr` 对象中的异常

- 提供在线程之间移动异常的机制：
  - 在一个线程上存储异常
  - 然后在另一个线程上检索并重新抛出存储的异常

- 可以使用 `std::make_exception_ptr` 创建 `exception_ptr` 对象

### 示例：存储和检索异常

```
#include <exception>
#include <stdexcept>

void yikes() {
    throw std::runtime_error("Yikes!");
}

std::exception_ptr getException() {
    try {
        yikes();
    }
    catch (...) {
        return std::current_exception();
    }
    return nullptr;
}

int main() {
    std::exception_ptr e = getException();
    std::rethrow_exception(e);
}
```

## 第 3.3.6 节

### 异常安全

### 资源管理

- **资源**：计算机系统中可用性有限的物理或虚拟组件

- 资源示例包括：内存、文件、设备、网络连接、进程、线程和锁

- 必须在不再需要时正确释放已获取的资源

- 当不再需要的资源未被正确释放时，即发生 **资源泄漏**

- 异常对资源管理有重要影响

- 必须小心避免资源泄漏

```
1 void useBuffer(char* buf) { /* ... */ }
2
3 void doWork() {
4   char* buf = new char[1024];
5   useBuffer(buf);
6   delete[] buf;
7 }
```

- 如果 useBuffer 抛出异常，删除 buf 的代码永远不会执行

- 清理操作应始终在析构函数中执行

- 以下代码结构从根本上有缺陷：

```
void func()
{
    initialize();
    do_work();
    cleanup();
}
```

- 具有上述结构的代码不是异常安全的

- 如果 do_work 抛出异常，cleanup 永远不会被调用，清理操作不会执行

- 最好的情况下，不执行清理可能会导致资源泄漏

### 异常安全与异常保证

- 为了使异常机制有用，必须知道在抛出异常时可以对程序状态做出什么假设

- 如果操作因异常终止时使程序处于有效状态，则该操作被认为是异常安全的

- 异常安全有多个级别：基本保证、强保证、不抛异常保证

- 基本保证：保持所有不变式且不泄漏资源

- 在基本保证下，失败操作的部分执行可能会导致副作用

- 强保证：在基本保证基础上，保证失败操作没有副作用（即提交语义）

- 在强保证下，操作仍可能失败并抛出异常

- 不抛异常保证：在基本保证基础上，承诺不抛出异常（即即使在出现异常情况时，操作也保证成功）

### 异常保证

- 假设所有函数都会抛出异常，除非已知否则

- 代码必须始终提供基本保证

- 析构函数应始终提供不抛异常保证

- 尽可能，不抛异常保证应由以下内容提供：

  - 移动操作（即移动构造函数和移动赋值运算符）

  - 交换操作

- 当自然且成本不高于基本保证时，应提供强保证

- 强保证示例：

  - 容器的 push_back，需满足某些与容器相关的条件（例如，对于 `std::vector`，元素类型具有不抛异常移动或可拷贝）

  - `std::list` 上的 insert

- 不抛异常保证示例：

  - 两个容器的交换

  - 容器的 pop_back

### 资源获取即初始化（RAII）

- 资源获取即初始化（RAII）是一种用于避免资源泄漏并提供异常安全的编程惯用法

- 将资源与拥有对象（即 RAII 对象）关联

- 资源被持有的时间段与 RAII 对象的生命周期绑定

- 资源在 RAII 对象创建期间获取

- 资源在 RAII 对象销毁期间释放

- 只要 RAII 对象被正确销毁，就不会发生资源泄漏

### 实现 1（不是异常安全的；有内存泄漏）：

```
1 void useBuffer(char* buf) { /* ... */ }
2
3 void doWork() {
4     char* buf = new char[1024];
5     useBuffer(buf);
6     delete[] buf;
7 }
```

### 实现 2（异常安全）：

```
1 template <class T>
2 class SmartPtr {
3 public:
4     SmartPtr(int size) : ptr_(new T[size]) {}
5     ~SmartPtr() { delete[] ptr_; }
6     operator T*() { return ptr_; }
7     // ...
8 private:
9     T* ptr_;
10 };
11
12 void useBuffer(char* buf) { /* ... */ }
13
14 void doWork() {
15     SmartPtr<char> buf(1024);
16     useBuffer(buf);
17 }
```

## 第 3.3.7 节

### 异常：实现、成本和用法




## 实现异常处理

- 标准未指定如何实现异常处理；仅指定异常处理的行为
- 此处考虑典型实现
- 存储异常对象及栈展开所需信息可能带来显著的内存开销
- 如果未抛出异常，则可能实现零时间开销
- 抛出异常时时间开销显著
- 在栈上创建异常对象不切实际，因为对象通常需要沿调用链向上传播多层
- 异常对象通常较小
- 异常对象可存储在小型固定大小缓冲区中，如果缓冲区不够大则回退到堆

## 实现异常处理（续）

- 抛出异常时维护足够信息以展开栈所需的内存
- 维护栈展开信息的两种常见策略：基于栈的策略和基于表的策略
- 基于栈的策略：
  - 栈展开信息保存在调用栈上，包括要执行的析构函数列表和可能捕获异常的异常处理程序
  - 抛出异常时，遍历栈并执行析构函数，直到找到匹配的 catch
- 基于表的策略：
  - 将辅助栈展开的信息存储在栈外的静态表中
  - 调用栈用于确定哪些作用域已进入但未退出
  - 通过在静态表上进行查找操作来确定抛出的异常将在哪里处理以及执行哪些析构函数
- 基于表的策略在栈上占用空间较少，但可能需要为表分配相当大的存储空间

## 使用异常的适宜性

- 异常的使用并非在所有情况下都合适
- 在实践中，异常有时（取决于 C++ 实现）会对 *内存非常有限* 的系统（例如某些嵌入式系统）造成禁止性的内存成本
- 由于抛出异常有显著的时间开销，仅用于 *不常发生* 的情况（而非常见情况）
- 在可能发生异常的代码中，通常更难以界定代码路径执行所需的时间
- 由于在存在异常时难以预测代码的响应时间，异常通常不能用于实时系统中对 *时间敏感* 的组件（其中操作必须保证在特定最大时间内完成）
- 存在大量 *非异常安全* 的代码，尤其是遗留代码
- 不能以允许异常传播到非异常安全代码的方式使用异常

## 强制执行不变量：异常与断言

- 不变量是否应通过异常或断言强制执行存在一定争议
- 建议仅对可能恢复的错误使用异常
- 如果检测到的错误条件表明存在严重的编程错误，程序状态可能已经足够无效（例如栈被践踏、堆损坏），以至于异常处理无论如何都无法正确工作
- 新手程序员倾向于在异常使用高度可疑或明显不合适的地方使用异常

## 第 3.3.8 节

## 智能指针和其他 RAII 类

```cpp
#include <cstddef>
#include <limits>

class TwoBufs {
public:
    TwoBufs(std::size_t aSize, std::size_t bSize) :
        a_(nullptr), b_(nullptr) {
        a_ = new char[aSize];
        // If new throws, a_ will be leaked.
        b_ = new char[bSize];
    }
    ~TwoBufs() {
        delete[] a_;
        delete[] b_;
    }
    // ...
private:
    char* a_;
    char* b_;
};

void doWork() {
    // This may leak memory.
    TwoBufs x(1000000,
        std::numeric_limits<std::size_t>::max());
    // ...
}
```

```cpp
#include <cstddef>
#include <limits>
#include <memory>
class TwoBufs {
public:
    TwoBufs(std::size_t aSize, std::size_t bSize) :
        a_(std::make_unique<char[]>(aSize)),
        b_(std::make_unique<char[]>(bSize)) {}
    ~TwoBufs() {}
    // ...
private:
    std::unique_ptr<char[]> a_;
    std::unique_ptr<char[]> b_;
};

void doWork() {
    // This will not leak memory.
    TwoBufs x(1000000,
              std::numeric_limits<std::size_t>::max());
}
```

```cpp
#include <iostream>
#include <ios>
#include <boost/io/ios_state.hpp>

// not exception safe
void unsafeOutput(std::ostream& out, unsigned int x) {
    auto flags = out.flags();
    // if exception thrown during output of x, old
    // formatting flags will not be restored
    out << std::hex << std::showbase << x << '\n';
    out.flags(flags);
}

// exception safe
void safeOutput(std::ostream& out, unsigned int x) {
    boost::io::ios_flags_saver ifs(out);
    out << std::hex << std::showbase << x << '\n';
}
```

- RAII 对象可用于保存和恢复状态

## 其他 RAII 示例

- `std::lock_guard`、`std::unique_lock` 和 `std::shared_lock` 可用于管理互斥锁（在析构函数中释放锁）
- `std::ifstream`、`std::ofstream` 和 `std::fstream` 可用于管理文件（在析构函数中关闭文件）
- `std::string` 可用于管理字符串（在析构函数中释放字符串缓冲区）
- `std::vector` 可用于管理动态数组（在析构函数中释放数组数据）

## 第 3.3.9 节

## 异常陷阱

```cpp
#include <memory>
class T1 { /* ... */ };
class T2 { /* ... */ };
void func(std::shared_ptr<T1> p, std::shared_ptr<T2> q)
{ /* ... */ }
void doWork() {
   // potential memory leak
   func(std::shared_ptr<T1>(new T1),
        std::shared_ptr<T2>(new T2));
   // ...
}
```

- 一个有问题的顺序：
  - 1. 为 T1 分配内存
  - 2. 构造 T1
  - 3. 为 T2 分配内存
  - 4. 构造 T2
  - 5. 构造 shared_ptr<T1>
  - 6. 构造 shared_ptr<T2>
  - 7. 调用 func

- 另一个有问题的顺序：
  - 1. 为 T1 分配内存
  - 2. 为 T2 分配内存
  - 3. 构造 T1
  - 4. 构造 T2
  - 5. 构造 shared_ptr<T1>
  - 6. 构造 shared_ptr<T2>
  - 7. 调用 func

如果步骤 3 或 4 抛出异常，则会泄漏内存

```cpp
#include <memory>

class T1 { /* ... */ };
class T2 { /* ... */ };

void func(std::shared_ptr<T1> p, std::shared_ptr<T2> q)
{ /* ... */ }

void doWork() {
    func(std::make_shared<T1>(), std::make_shared<T2>());
    // ...
}
```

- 先前有问题的代码行现在执行以下操作：
  - 按任意顺序执行以下操作：
    - 通过 make_shared<T1> 构造 shared_ptr<T1>
    - 通过 make_shared<T2> 构造 shared_ptr<T2>
  - 调用 func
- T1 和 T2 对象始终由 shared_ptr 管理，因此如果抛出异常，不可能发生内存泄漏
- 在 std::unique_ptr 的上下文中也会出现类似问题，可以通过以类似方式使用 std::make_unique 来解决

基于元素类型 T 参数化的 stack 类模板

```cpp
template <class T>
class Stack
{
public:
// ...
// Pop the top element from the stack.
T pop() {
// If the stack is empty...
if (top_ == start_)
throw "stack is empty";
// Remove the last element and return it.
return *(--top_);
}
private:
T* start_; // start of array of stack elements
T* end_; // one past end of array
T* top_; // one past current top element
};
```

这段代码在异常方面可能存在什么问题？

## 第 3.3.10 节

## 杂项

## safe_add 示例：传统错误处理

```cpp
#include <limits>
#include <vector>
#include <iostream>

std::pair<bool, int> safe_add(int x, int y) {
    return ((y > 0 && x > std::numeric_limits<int>::max() - y)
        || (y < 0 && x < std::numeric_limits<int>::min() - y)) ?
        std::make_pair(false, 0) : std::make_pair(true, x + y);
}

int main() {
    constexpr int int_min = std::numeric_limits<int>::min();
    constexpr int int_max = std::numeric_limits<int>::max();
    std::vector<std::pair<int, int>> v{
        {int_max, int_max}, {1, 2}, {int_min, int_min},
        {int_max, int_min}, {int_min, int_max}
    };

    for (auto x : v) {
        auto result = safe_add(x.first, x.second);
        if (result.first) {
            std::cout << result.second << '\n';
        } else {
            std::cout << "overflow\n";
        }
    }
}


```cpp
#include <limits>
#include <vector>
#include <iostream>
#include <stdexcept>

int safe_add(int x, int y) {
    return ((y > 0 && x > std::numeric_limits<int>::max() - y)
        || (y < 0 && x < std::numeric_limits<int>::min() - y)) ?
            throw std::overflow_error("addition") : x + y;
}

int main() {
    constexpr int int_min = std::numeric_limits<int>::min();
    constexpr int int_max = std::numeric_limits<int>::max();
    std::vector<std::pair<int, int>> v{
        {int_max, int_max}, {1, 2}, {int_min, int_min},
        {int_max, int_min}, {int_min, int_max}
    };
    for (auto x : v) {
        try {
            int result = safe_add(x.first, x.second);
            std::cout << result << '\n';
        }
        catch (const std::overflow_error&) {
            std::cout << "overflow\n";
        }
    }
}
```

## 第 3.3.11 节

## 参考文献

- 1. D. Abrahams. 泛型组件中的异常安全性。载于《计算机科学讲义》，第 1766 卷，第 69–79 页。Springer，2000。由该领域专家撰写的异常安全性优秀教程。

- 2. T. Cargill. 异常处理：虚假的安全感。C++ Report，6(9)，1994 年 11 月。可在线查阅 http://ptgmedia.pearsoncmg.com/images/020163371x/supplements/Exception_Handling_Article.html。最早引起人们关注编写异常安全代码困难的文章之一。

- 3. C++ 中的异常安全编程，http://exceptionsafecode.com，2014。

- 4. V. Kochhar，C++ 编译器如何实现异常处理，http://www.codeproject.com/Articles/2126/How-a-C-compiler-implements-exception-handling，2002。

- 5. C++ 常见问题解答 — 异常和错误处理，https://isocpp.org/wiki/faq/exceptions，2016。

- 1. Jon Kalb. 异常安全代码，CppCon，美国华盛顿州贝尔维尤，2014 年 9 月 7–12 日。可在线查阅 https://youtu.be/W7fIy_54y-w，https://youtu.be/b9xMIKb1jMk，和 https://youtu.be/MiKxfdkMJW8。（此演讲分三部分。）

- 2. Jon Kalb. 异常安全编程，C++Now，美国科罗拉多州阿斯彭，2012 年 5 月 13–18 日。可在线查阅 https://youtu.be/N9bR0ztmmEQ 和 https://youtu.be/UiZf0DgB-Oc。（此演讲分两部分。）

## 第 3.4 节

### 右值引用

### 第 3.4.1 节

### 简介

### 右值引用的动机

- 右值引用在 C++11 中被加入语言，目的是为了支持：
  1. 移动操作；以及
  2. 完美转发。

- 移动操作用于将一个对象的值传播到另一个对象，很像复制操作，但移动操作提供的保证较少，从而在许多情况下能实现更高的效率和灵活性。

- 完美转发是指能够将模板函数的函数参数传递给另一个函数（由模板函数调用），同时保留这些参数的某些属性。

- 包含 const 或 volatile 限定符之一或两者的类型称为 cv-限定类型。

- 不是 cv-限定的类型称为 cv-非限定类型。

- 示例：
  类型 const int 和 volatile char 是 cv-限定类型。
  类型 int 和 char 是 cv-非限定类型。

- 由标识符命名的对象或函数称为有名对象或函数。

- 无法通过名称引用的对象或函数称为无名对象或函数。

- 示例：
  ```cpp
  std::vector<int> v = {1, 2, 3, 4};
  std::vector<int> w;
  w = v; // w and v are named
  w = std::vector<int>(2, 0);
  // w is named
  // std::vector<int>(2, 0) is unnamed
  ```

## 第 3.4.2 节

### 复制和移动

假设我们有两个相同类型的对象，并希望将一个对象（即源对象）的值传播到另一个对象（即目标对象）。

- 这可以通过两种方式之一完成：
  1 复制；或
  2 移动。

复制将源对象的值传播到目标对象，且不修改源对象。

移动将源对象的值传播到目标对象，并允许修改源对象。

移动的效率总是不低于复制，且对于许多类型，移动比复制更高效。

对于某些类型，复制没有意义，而移动有意义（例如 `std::ostream`、`std::istream`）。

### 向量示例：移动与复制

考虑一个表示一维数组的类。

```cpp
template <class T>
class Vector {
public:
    // ...
private:
    T* data_; // pointer to element data
             // (allocated with new)
    unsigned int size_; // number of elements
};
```

从图形上看，该数据结构如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_854_0.png)

复制应如何实现？

移动应如何实现？

- 从源 `src` 复制到目标 `dst` 的代码（不包括自我赋值）：

```cpp
delete [] dst.data_;
dst.data_ = new T[src.size_];
dst.size_ = src.size_;
std::copy_n(src.data_, src.size_, dst.data_);
```

- 复制需要：一次数组删除（销毁、内存释放）、一次数组 new（内存分配、构造）、元素数据复制（复制赋值等），以及更新 `data_` 和 `size_` 数据成员。

- 复制过程如下：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_855_0.png)

- 从源 src 移动到目标 dst 的代码：
  std::swap(src.data_, dst.data_);
  std::swap(src.size_, dst.size_);

- 移动只需更新 `data_` 和 `size_` 数据成员。

- 虽然此处未讨论，但如果希望尽快释放内存，也可以释放与 src 关联的数据数组。

- 移动过程如下：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_856_0.png)

### 移动与复制

- 移动通常比复制更高效，通常高出很大幅度。

- 因此，我们应优先使用移动而非复制。

- 当后续代码不依赖源对象的值时，可以安全地用移动替换复制。

- 如果语言能提供一种机制，在始终保证安全的情况下自动使用移动（而非复制），那将非常方便。

- 出于效率考虑，语言还应提供一种机制，让程序员可以覆盖正常行为，在已知由于对程序行为的某些特殊额外了解而安全时强制执行移动（而非复制）。

- 右值引用提供了上述机制。

## 第 3.4.3 节

### 引用和表达式

- **引用**是已存在对象的别名（即昵称）。

- 该语言有两种引用：
  1. 左值引用
  2. 右值引用

- **左值引用**用 & 表示（通常读作 “ref”）。

```cpp
int i = 5;
int& j = i; // j is lvalue reference to int
const int& k = i; // k is lvalue reference to const int
```

- **右值引用**用 && 表示（通常读作 “ref ref”）。

```cpp
int&& i = 5; // i is rvalue reference to int
const int&& j = 17; // j is rvalue reference to const int
```

- 初始化引用的行为称为 **引用绑定**。

- 左值引用和右值引用仅在以下属性方面有所不同：
  - 引用绑定；以及
  - 重载决议。

### 表达式

- **表达式**是指定计算的一组运算符和操作数。

- 表达式具有一个类型，并且如果类型不是 void，则具有一个值。

- 示例：

```cpp
int x = 0;
int y = 0;
int* p = &x;
double d = 0.0;
// Evaluate some
// expressions here.
```

| 表达式 | 类型 | 值 |
| :--- | :--- | :--- |
| x | int | 0 |
| y = x | int& | 对 y 的引用 |
| x + 1 | int | 1 |
| x * x + 2 * x | int | 0 |
| y = x * x | int& | 对 y 的引用 |
| x == 42 | bool | false |
| *p | int& | 对 x 的引用 |
| p == &x | bool | true |
| x > 2 * y | bool | false |
| std::sin(d) | double | 0.0 |




- 每个表达式都可以归类为以下三类中的恰好一类：
  1. 左值（lvalue）
  2. 纯右值（prvalue，纯粹右值）
  3. 将亡值（xvalue，即将销毁的值）

- 既是左值又是将亡值的表达式称为广义左值（glvalue）。

- 纯右值或将亡值的表达式称为右值。

- 每个表达式要么是左值，要么是右值（不能同时是两者）。

- 移动（而非拷贝）是否安全，取决于涉及的是左值还是右值。

- 左值是指：
  - 指定一个函数或对象；且
  - 具有标识（即，占据内存中某个可识别的位置，因此原则上可以取其地址）。

- 有名对象和有名函数是左值。示例：
```cpp
int getValue();
int i = 0;
const int j = 1;
i = j + 1; // i and j are lvalues
getValue(); // getValue is lvalue [Note: not getValue()]
```

- 解引用指针。如果 e 是指针类型的表达式，则 *e 是左值。示例：
```cpp
char buffer[] = "Hello";
char* s = buffer;
*s = 'a'; // *s is lvalue
*(s + 1) = 'b'; // *(s + 1) is lvalue
```

- 调用返回类型为左值引用类型的函数的结果是左值。示例：
```cpp
std::vector<int> v = {{1, 2, 3}};
// int& std::vector<int>::operator[](int);
int i = v[0]; // v[0] is lvalue
```

- 字符串字面量是左值。示例："Hello World"

- 有名右值引用是左值。示例：
```cpp
int&& i = 1 + 3;
int j = i; // i is lvalue
```

- 对函数的右值引用（无论是有名还是无名）都是左值。

- 当源是左值时，使用移动（而非拷贝）*不能保证是安全的*（因为其他代码可以通过名称或通过指针或引用访问关联对象）。

- 示例：
```
Vector<int> x;
Vector<int> y(x);
// can we construct by moving (instead of copying)?
// source x is lvalue
// not safe to move x to y since value of x
// might be used below
y = x;
// can we assign by moving (instead of copying)?
// source x is lvalue
// not safe to move x to y since value of x
// might be used below
```

## 纯右值

- 纯右值（纯粹右值）是指：
  - 是一个临时对象或其子对象，或与对象不关联的值；且
  - 没有标识。

- 纯右值是一种右值。

- 临时对象是纯右值。示例：
```
std::vector<int> v;
v = std::vector<int>(10, 2);
// std::vector<int>(10, 2) is prvalue
std::complex<double> u;
u = std::complex<double>(1, 2);
// std::complex<double>(1, 2) is prvalue
```

- 返回类型不是引用类型的函数调用是纯右值。示例：
```
int func();
int i = func(); // func() is prvalue
```

- 除字符串字面量外的所有字面量都是纯右值。示例：
```
double pi = 3.1415; // 3.1415 is prvalue
int i = 42; // 42 is prvalue
i = 2 * i + 1; // 2 and 1 are prvalues
char c = 'A'; // 'A' is prvalue
```

- 某些内置运算符（例如 +、-）产生的结果是纯右值。示例：
```
int i, j;
i = 3 + 5; // 3 + 5 is prvalue
j = i * i; // i * i is prvalue
```

- `this` 关键字是一个纯右值表达式。

- 纯右值不需要关联任何存储。

- 不要求纯右值表达式具有存储，这为编译器生成此类表达式的代码提供了更多自由。
```
int i = 2;
// 2 is prvalue and need not ever be stored in memory
```

## 移动与纯右值

- 当源是纯右值时，使用移动（而非拷贝）*始终是安全的*（因为纯右值不能对应于具有标识的对象）。

- 示例（从临时对象移动）：
```
Vector<int> getVector();
Vector<int> x;
Vector<int> y(getVector());
// can we construct by moving (instead of copying)?
// source getVector() is prvalue
// safe to move since temporary object could not be
// used below
x = getVector();
// can we assign by moving (instead of copying)?
// source getVector() is prvalue
// safe to move since temporary object could not be
// used below
```

- 将亡值（即将销毁的值）是指：
  - 引用一个对象（通常在其生命周期接近末尾时）；
  - 具有标识；且
  - 被认为可以安全地用作移动的源。

- 将亡值是一种右值。

- 将亡值是涉及右值引用的某些表达式的结果。

- 调用返回类型为右值引用类型的函数的结果是将亡值。示例：
```cpp
std::string s("Hello");
std::string t = std::move(s); // std::move(s) is xvalue
```

- 在上述示例中，模板函数 std::move 将其参数转换为将亡值（因为它返回右值引用类型）。

- 对对象的无名右值引用是将亡值。
```cpp
std::string s("Hello");
std::string t;
t = static_cast<std::string&&>(s);
// static_cast<std::string&&>(s) is xvalue
```

## 移动与将亡值

- 当源是将亡值时，使用移动（而非拷贝）*被认为是安全的*。

- 示例（强制移动）：
```
Vector<int> v(100, 5);
Vector<int> u(200, -1);
for (auto i : v) std::cout << i << '\n';
for (auto i : u) std::cout << i << '\n';
v = std::move(u);
// std::move(u) is xvalue
// safe to force move since later code does
// not to use value of u
for (auto i : v) std::cout << i << '\n';
// later code known not to use value of u
```

- 函数 `std::move` 仅允许将对象视为可以安全地用作移动源，但不执行移动。

## 移动与左值和右值

- 关于将值从一个对象传播到另一个对象，我们可以将前面的结果总结如下。

- 如果源是*右值*（即纯右值或将亡值），使用移动而非拷贝*始终是安全的*。

- 如果源是*左值*，使用移动而非拷贝*不能保证是安全的*。

- 如果语言能提供一种机制，在右值情况下自动允许使用移动，在其他情况下使用拷贝，那将非常理想。

- 事实上，语言正是如此做的。

- 左值和右值都可以是可修改的或不可修改的。

示例：
```
int i = 0;
const int j = 2;
i = j + 3;
// i is modifiable lvalue
// j is nonmodifiable lvalue
// j + 3 is modifiable rvalue
const std::string getString();
std::string s = getString();
// getString() is nonmodifiable rvalue
```

- 类类型的右值可以具有 cv 限定类型，而非类类型的右值始终具有非 cv 限定类型。

示例：
```
const int getConstInt(); // const is ignored
const std::string getConstString();
int i = getConstInt();
// getConstInt() is modifiable rvalue of type int
// (not const int)
std::string s = getConstString();
// getConstString() is nonmodifiable rvalue
```

## 练习：表达式

```cpp
#include <iostream>
#include <string>
#include <utility>

std::string&& func1(std::string& x) {
    return std::move(x);
    // x? std::move(x)?
}

int main() {
    const std::string hello("Hello");
    std::string a;
    std::string b;

    a = hello + "!";
    // hello? hello + "!"? a = hello + "!"?
    std::cout << a << '\n';
    // std::cout? std::cout << a?

    a = std::string("");
    // std::string("")? a = std::string("")?
    (a += hello) += "!";
    // a += hello += "!"?

    b = func1(a);
    // func1(a)? b = func1(a)?
    std::cout << b << '\n';
}
```

## 内置运算符、右值和左值

- 除下文所述例外情况外，所有内置运算符*要求*操作数是*右值*。

- 以下每个内置运算符的操作数必须是左值：
  - 取地址（即一元 &），
  - 前缀和后缀自增（即 ++），
  - 前缀和后缀自减（即 --）

- 以下每个内置运算符的左操作数必须是左值：
  - 赋值（即 =）
  - 复合赋值（例如 +=、-=、*=、/= 等）

- 除下文所述例外情况外，所有内置运算符*产生*的结果是*右值*。

- 以下运算符产生的结果是左值：
  - 下标（即 [ ]）
  - 解引用（即一元 *）
  - 赋值（即 =）和复合赋值（例如 +=、-= 等）
  - 前缀自增（即 ++）和前缀自减（即 --）
  - 函数调用（即 ( ））调用返回引用类型的函数
  - 强制转换为引用类型


- 无论针对 *类类型* 的运算符要求操作数为左值还是右值，或产生左值还是右值，都由运算符函数的参数类型和返回类型决定。

- 成员选择运算符可能产生左值或右值，具体取决于运算符的使用方式。（该行为相当直观。）

- 三元条件运算符产生的结果的左值/右值属性和类型取决于运算符的使用方式。

提供了从左值到右值的隐式转换，可用于大多数（但并非所有）情况。

示例：

```
int i = 1;
int j = 2;
int k = i + j;
// operands of + must be rvalues
// i and j converted to rvalues
```

## 第 3.4.4 节

## 引用绑定与重载决议

- 左值引用和右值引用可以 *绑定* 的表达式种类不同。

- 对于非引用类型 T（例如 `int` 或 `const int`），下面示例中每个方框内可以合法放置哪些类型的表达式？

```
T& r =       ;
T&& r =      ;
```

- 左值引用和右值引用在 *重载决议* 方面的行为也不同。

- 设 T 为 cv 未限定的非引用类型。下面示例中 `func` 的哪些重载会被调用？

```
T operator+(const T&, const T&);
void func(const T&);
void func(T&&);
T x;
func(x); // calls which version of func?
func(x + x); // calls which version of func?
```

### 引用绑定

绑定到引用时禁用从左值到右值的隐式转换。

只要不会导致任何 cv 限定符的丢失，左值引用就可以绑定到左值。

```cpp
const int i = 0;
int& r1 = i; // ERROR: drops const
const int& r2 = i; // OK
const volatile int& r3 = i; // OK
```

必须避免 cv 限定符的丢失，以确保 const 和 volatile 的正确性。

同样，只要不会导致任何 cv 限定符的丢失，右值引用就可以绑定到右值。

```cpp
const std::string getValue();
std::string& r1 = getValue(); // ERROR: drops const
const std::string& r2 = getValue(); // OK
```

同样，必须避免 cv 限定符的丢失，以确保 const 和 volatile 的正确性。

- 只有在不会导致任何 cv 限定符丢失且左值引用为 const 的情况下，左值引用才能绑定到右值。

```cpp
const std::string getConstValue();
std::string& r1 = getConstValue(); // ERROR: drops const
const std::string& r2 = getValue(); // OK
int& ri1 = 42; // ERROR: not const reference
const int& ri2 = 42; // OK
```

- 要求左值引用为 const 是为了防止临时对象以非常不受控制的方式被修改，这可能导致微妙的 bug。

- 右值引用永远不能绑定到左值。

```cpp
int i = 0;
int&& r1 = i; // ERROR: cannot bind to lvalue
int&& r2 = 42; // OK
```

- 允许右值引用绑定到左值将违反类型安全重载的原则，这可能导致微妙的 bug。

### 为什么右值引用不能绑定到左值

- 实际上，将右值引用引入语言是为了让函数知道其引用参数是否绑定到一个可以安全修改其值而不影响其他代码的对象，即右值（也就是临时对象或 xvalue）。

- 由于右值引用只能绑定到右值，函数的任何右值引用参数都 *保证* 绑定到临时对象或 xvalue。

- 示例：

```cpp
class Thing {
public:
    // Move constructor
    // parameter x known to be safe to use as source for move
    Thing(Thing&& x);
    // Move assignment operator
    // parameter x known to be safe to use as source for move
    Thing& operator=(Thing&& x);
    // ...
};
// parameter x known to be safe to modify
void func(Thing&& x);
```

- 如果右值引用可以绑定到左值，则无法做出上述保证，因为右值引用可能会引用一个其值不能安全更改的对象，即左值。

如果非 const 左值引用可以绑定到右值，临时对象可能会在许多不希望的情况下被修改。

```cpp
void func(int& x) {
    // ...
}

int main() {
    int i = 1;
    int j = 2;
    func(i + j);
    // ERROR: cannot bind non-const lvalue
    // reference to rvalue
    // What would be consequence if allowed?
}
```

### 引用绑定摘要

| | 右值 | | | | 左值 | | | |
|---|---|---|---|---|---|---|---|---|
| | T | const T | volatile T | const volatile T | T | const T | volatile T | const volatile T |
| T&& | ✓ | C | V | C,V | ✗ | ✗ | ✗ | ✗ |
| const T& | ✓ | ✓ | V | V | ✗ | ✗ | ✗ | ✗ |
| volatile T& | ✓ | ✗ | ✓ | C | ✗ | ✗ | ✗ | ✗ |
| const volatile T& | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| T&& | ✗ | ✗ | ✗ | ✗ | ✓ | C | V | C,V |
| const T&& | ✓ | ✓ | V | V | ✓ | ✓ | V | V |
| volatile T&& | ✗ | ✗ | ✗ | ✗ | ✓ | C | ✓ | C |
| const volatile T&& | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✓ | ✓ |

✓: 允许 C: 去除 const V: 去除 volatile ✗: 其他

### 引用绑定示例

```cpp
#include <string>
using std::string;

string value() {
    return string("Hello");
}

const string constValue() {
    return string("World");
}

int main() {
    string i("mutable");
    const string j("const");

    string& r01 = i;
    string& r02 = j; // ERROR: drops const
    string& r03 = value(); // ERROR: non-const lvalue reference from rvalue
    string& r04 = constValue(); // ERROR: non-const lvalue reference from rvalue

    const string& r05 = i;
    const string& r06 = j;
    const string& r07 = value();
    const string& r08 = constValue();

    string&& r09 = i; // ERROR: rvalue reference from lvalue
    string&& r10 = j; // ERROR: rvalue reference from lvalue
    string&& r11 = value();
    string&& r12 = constValue(); // ERROR: drops const

    const string&& r13 = i; // ERROR: rvalue reference from lvalue
    const string&& r14 = j; // ERROR: rvalue reference from lvalue
    const string&& r15 = value();
    const string&& r16 = constValue();
}
```

### 重载决议

- 左值强烈偏好绑定到左值引用。

- 右值强烈偏好绑定到右值引用。

- 可修改的左值和右值弱偏好绑定到非 const 引用。

### 重载决议摘要

| | 右值 | | | | 左值 | | | |
|---|---|---|---|---|---|---|---|---|
| | T | const T | volatile T | const volatile T | T | const T | volatile T | const volatile T |
| T&& | 1 | | | | | | | |
| const T&& | 2 | 1 | | | | | | |
| volatile T&& | 2 | | 1 | | | | | |
| const volatile T&& | 3 | 2 | 2 | 1 | | | | |
| T& | | | | | 1 | | | |
| const T& | 4 | 3 | | | 2 | 1 | | |
| volatile T& | | | | | 2 | | 1 | |
| const volatile T& | | | | | 3 | 2 | 2 | 1 |

### 重载示例 1

```cpp
#include <iostream>
#include <string>

void func(std::string& x) {
    std::cout << "func(std::string&) called\n";
}

void func(const std::string& x) {
    std::cout << "func(const std::string&) called\n";
}

void func(std::string&& x) {
    std::cout << "func(std::string&&) called\n";
}

void func(const std::string&& x) {
    std::cout << "func(const std::string&&) called\n";
}

const std::string&& constValue(const std::string&& x) {
    return static_cast<const std::string&&>(x);
}

int main() {
    const std::string cs("hello");
    std::string s("world");
    func(s);
    func(cs);
    func(cs + s);
    func(constValue(cs + s));
}

/* Output:
func(std::string&) called
func(const std::string&) called
func(std::string&&) called
func(const std::string&&) called
*/
```

### 重载示例 2

```cpp
#include <iostream>
#include <string>

void func(const std::string& x) {
    std::cout << "func(const std::string&) called\n";
}

void func(std::string&& x) {
    std::cout << "func(std::string&&) called\n";
}

const std::string&& constValue(const std::string&& x) {
    return static_cast<const std::string&&>(x);
}

int main() {
    const std::string cs("hello");
    std::string s("world");
    func(s);
    func(cs);
    func(cs + s);
    func(constValue(cs + s));
}

/* Output:
func(const std::string&) called
func(const std::string&) called
func(std::string&&) called
func(const std::string&&) called
*/
```





如果右值引用可以绑定到左值，这将违反类型安全重载的原则。

```
1 #include <iostream>
2 #include <string>
3
4 template <class T>
5 class Container {
6 public:
7 // ...
8 // Forget to provide the following function:
9 // void push_back(const T& value); // Copy semantics
10 void push_back(T&& value); // Move semantics
11 private:
12 // ...
13 };
14
15 int main() {
16 std::string s("Hello");
17 Container<std::string> c;
18 // What would happen here if lvalues
19 // could bind to rvalue references?
20 c.push_back(s);
21 std::cout << s << '\n';
22 }
```

## Section 3.4.5

### Moving

- 如果类 T 的非模板构造函数可以用一个类型为 T&&、const T&&、volatile T&& 或 const volatile T&& 的参数来调用，则它是移动构造函数。

- 示例（假设未进行优化）：

```
struct T {
    T();
    T(const T&); // copy constructor
    T(T&&); // move constructor
};
T func(int);
T a(func(1)); // calls T::T(T&&)
T b = a; // calls T::T(const T&)
```

移动赋值运算符 T::operator= 是类 T 的非静态非模板成员函数，且恰有一个类型为 T&、const T&、volatile T& 或 const volatile T& 的参数。

示例（假设未进行优化）：

```
class T {
public:
    T();
    T(const T&); // copy constructor
    T(T&&); // move constructor
    T& operator=(const T&); // copy assignment operator
    T& operator=(T&&); // move assignment operator
    // ...
};
T func(int);

T a;
T b;
a = func(1); // calls T::operator=(T&&)
b = a; // calls T::operator=(const T&)
```

- 回顾前面表示一维数组的类。

```
template <class T>
class Vector {
public:
    // ...
private:
    T* data_; // pointer to element data
             // (allocated with new)
    unsigned int size_; // number of elements
};
```

- 从图示上看，该数据结构如下：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_892_0.png)

### 无移动构造/赋值的示例

```
#include <algorithm>
#include <complex>

template <class T>
class Vector {
public:
    Vector(unsigned int size, T value = 0) : data_(new T[size]), size_(size)
        {std::fill_n(data_, size, value);}
    Vector(const Vector& a) : data_(new T[a.size_]), size_(a.size_)
        {std::copy_n(a.data_, a.size_, data_);}
    Vector& operator=(const Vector& a) {
        if (this != &a) {
            delete[] data_; size_ = a.size_; data_ = new T[a.size_];
            std::copy_n(a.data_, a.size_, data_);
        }
        return *this;
    }
    ~Vector() { delete[] data_; }
    // ...

private:
    T* data_; // pointer to element data
    unsigned int size_; // number of elements
};

using Vec = Vector<std::complex<double>>;
Vec getVector() {return Vec(1000, {0.0, 1.0});}

int main() {
    Vec v(0);
    Vec w = getVector(); // construct from temporary object
    v = Vec(2000, {1.0, 2.0}); // assign from temporary object
}
```

```
#include <algorithm>
#include <complex>

template <class T>
class Vector {
public:
    Vector(unsigned int size, T value = 0) : data_(new T[size]), size_(size)
        {std::fill_n(data_, size, value);}
    Vector(const Vector& a) : data_(new T[a.size_]), size_(a.size_)
        {std::copy_n(a.data_, a.size_, data_);}
    Vector& operator=(const Vector& a) {
        if (this != &a) {
            delete[] data_;
            size_ = a.size_; data_ = new T[a.size_];
            std::copy_n(a.data_, a.size_, data_);
        }
        return *this;
    }
    // Move constructor
    Vector(Vector&& a) : data_(a.data_), size_(a.size_)
        {a.size_ = 0; a.data_ = nullptr;}
    // Move assignment operator
    Vector& operator=(Vector&& a) {
        std::swap(size_, a.size_); std::swap(data_, a.data_);
        return *this;
    }
    ~Vector() {delete[] data_;}
    // ...
private:
    T* data_; // pointer to element data
    unsigned int size_; // number of elements
};
using Vec = Vector<std::complex<double>>;
Vec getVector() {return Vec(1000, {0.0, 1.0});}

int main() {
    Vec v(0);
    Vec w = getVector(); // construct from temporary object
    v = Vec(2000, {1.0, 2.0}); // assign from temporary object
}
```

如我们所见，绑定到可修改右值的函数引用参数可以安全地被修改（即，函数外部行为无可观察变化）。

有时，我们可能希望在通常不允许的情况下使用移动而非拷贝。

我们可以通过强制转换为非常量右值引用来允许移动。

此强制转换可通过 `std::move` 完成，其声明（在头文件 `utility` 中）如下：

```
template <class T>
constexpr typename std::remove_reference<T>::type&
move(T&&) noexcept;
```

对于类型 `T` 的对象 `x`，`std::move(x)` 类似于 `static_cast<T&&>(x)`，但节省了敲击次数，并且当 `T` 是引用类型时仍能正确工作（这是一个尚未讨论的技术细节）。

### 旧式交换

在 C++11 之前，交换函数（如 `std::swap`）通常如下所示：

```
template <class T>
void swap(T& x, T& y) {
  T tmp(x); // copy x to tmp
  x = y; // copy y to x
  y = tmp; // copy tmp to y
}
```

- 在上述代码中，交换需要三次 *拷贝* 操作（即一次拷贝构造函数调用和两次拷贝赋值运算符调用）。

- 对于许多类型 T，这种拷贝的使用是 *非常低效* 的。

- 此外，上述代码要求 T *必须可拷贝*（即，T 具有拷贝构造函数和拷贝赋值运算符）。

- 在 C++11 中，我们可以编写一个好得多的交换函数。

### 改进的交换

- 从 C++11 开始，交换函数通常如下所示：

```
template <class T>
void swap(T& x, T& y) {
    T tmp(std::move(x)); // move x to tmp
    x = std::move(y); // move y to x
    y = std::move(tmp); // move tmp to y
}
```

- 函数 std::move 将其参数强制转换为右值引用。

- 假设 T 提供移动构造函数和移动赋值运算符，交换需要三次移动操作（即一次移动构造函数调用和两次移动赋值运算符调用），且无拷贝。

- 上述使用 std::move 是避免拷贝所必需的。

```
#include <iostream>
#include <utility>

class Widget {
public:
    Widget() {}
    ~Widget() {}
    Widget(Widget&&) {std::cout << "move construct\n";}
    Widget(const Widget&) {std::cout << "copy construct\n";}
    Widget& operator=(Widget&&)
    {std::cout << "move assign\n"; return *this;}
    Widget& operator=(const Widget&)
    {std::cout << "copy assign\n"; return *this;}
    // ...
};

Widget make_widget_1() {
    return Widget(); // NOTE: Returns temporary.
}

Widget make_widget_2() {
    Widget w;
    return w; // NOTE: Returns named object.
}

int main() {
    Widget a;
    Widget b(a); // copy construct
    Widget c(std::move(b)); // move construct
    Widget d(make_widget_1()); // guaranteed copy/move elision
    Widget e(make_widget_2()); // move construct if no NRVO
    c = a; // copy assign
    b = std::move(c); // move assign
    a = make_widget_1(); // move assign
    b = make_widget_2(); // move construct if no NRVO; move assign
}
```

### 右值引用类型函数参数的含义

- 由于右值引用的特性，右值引用类型的函数参数可被视为绑定到一个对象，调用者不会依赖该对象的值。

- 因此，与右值引用类型函数参数关联的对象始终可以安全地被修改（即，无需担心对调用者造成不利影响）。

- 这一事实常可被利用以获得更高效的代码。

- 考虑具有以下声明的函数的代码：

```
void func(std::vector<double>&& x);
```

- 由于 x 是右值引用类型，我们保证调用者不会依赖 x 所引用对象的值。

- 如果销毁 x 的值能让我们更高效地实现 func，我们可以安全地这样做。

- 例如，我们可以安全地就地修改 x 或从中移动，而无需担心对调用者造成不利影响。





- 每个非静态成员函数都有隐式参数 *this
- 可以为隐式参数提供引用限定符
- 允许根据 *this 的左值/右值性对成员函数进行重载
- 不能在单个重载集中混合引用限定符和非引用限定符
- 提供了一种机制，用于对左值和右值情况进行不同处理
- 有助于促进移动语义或防止不适用于左值或右值的操作

## 引用限定成员函数示例

```cpp
#include <iostream>

class Widget {
public:
    void func() const &
    {std::cout << "const lvalue\n";}
    void func() &
    {std::cout << "non-const lvalue\n";}
    void func() const &&
    {std::cout << "const rvalue\n";}
    void func() &&
    {std::cout << "non-const rvalue\n";}
};

const Widget getConstWidget() {return Widget();}

int main() {
    Widget w;
    const Widget cw;
    w.func(); // non-const lvalue
    cw.func(); // const lvalue
    Widget().func(); // non-const rvalue
    getConstWidget().func(); // const rvalue
}
```

```cpp
class Int {
public:
    Int(int x = 0) : value_(x) {}
    // only allow prefix increment for lvalues
    Int& operator++() & {++value_; return *this;}
    // The following allows prefix increment for rvalues:
    // Int& operator++() {++value_; return *this;}
    ...
private:
    int value_;
};

int one() {return 1;}

int main() {
    int i = 0;
    int j = ++i; // OK
    // int k = ++one(); // ERROR (not lvalue)
    Int x(0);
    Int y = ++x; // OK
    // Int z = ++Int(1); // ERROR (not lvalue)
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

class Buffer {
public:
    Buffer(char value = 0) : data_(1024, value) {}
    void data(std::vector<char>& x) const &
    {
        x = data_;
    }
    void data(std::vector<char>& x) &&
    {
        x = std::move(data_);
    }
    // ...
private:
    std::vector<char> data_;
};

Buffer getBuffer() { return Buffer(42); }

int main() {
    std::vector<char> d;
    Buffer buffer;
    buffer.data(d); // copy into d
    getBuffer().data(d); // move into d
}
```

## 第 3.4.6 节

## 引用折叠和转发引用

## 引用的引用

A reference to a reference is not allowed, since such a construct clearly makes no sense.

```cpp
int i = 0;
int & & j = i; // ILLEGAL: reference to reference
```

Although one cannot directly create a reference to a reference, a reference to a reference can arise indirectly in several contexts.

Typedef name:

```cpp
typedef int& RefToInt;
typedef RefToInt& T; // reference to reference
```

Template function parameters:

```cpp
template <class T> T func(const T& x) {return x;}
int x = 1;
func<int&>(x); // reference to reference
```

Decltype specifier:

```cpp
int i = 1;
decltype((i)) & j = i; // reference to reference
```

- **Auto specifier:**

```cpp
int i = 0;
auto&& j = i; // reference to reference
```

- **Class templates:**

```cpp
template <class T>
struct Thing {
void func(T&&) {} // reference to reference
// if T is reference type
};
Thing<int&> x;
```

If, during type analysis, a reference to a reference type is obtained, the reference to reference is converted to a simple reference via a process called **reference collapsing**.

## 引用折叠规则

Let `TR` denote a type that is a reference to type `T` (where `T` may be cv qualified).

The effect of reference collapsing is summarized below.

| 折叠前 | 折叠后 |
|---|---|
| TR& | T& |
| **const** TR& | T& |
| **volatile** TR& | T& |
| **const volatile** TR& | T& |
| TR&& | TR |
| **const** TR&& | TR |
| **volatile** TR&& | TR |
| **const volatile** TR&& | TR |

In other words:

- 对任何引用的左值引用产生左值引用。
- 对左值引用的右值引用产生左值引用。
- 对右值引用的右值引用产生右值引用。
- 应用于引用类型的任何 cv 限定符都会被丢弃（因为 cv 限定符不能应用于引用）。

## 引用折叠示例

Due to reference collapsing, T&& syntax may not always be an rvalue reference. Example:

```cpp
using IntRef = int&;
int i = 0;
IntRef&& r = i; // r is int& (i.e., lvalue reference)
```

Example:

```cpp
using IntRef = int&;
using IntRefRef = int&&;
using ConstIntRefRef = const int&&;
using ConstIntRef = const int&;
using T1 = const IntRef&; // T1 is int&
using T2 = const IntRefRef&; // T2 is int&
using T3 = IntRefRef&&; // T3 is int&&
using T4 = ConstIntRef&&; // T4 is const int&
using T5 = ConstIntRefRef&&; // T5 is const int&&
```

Example:

```cpp
int i = 0;
int& j = i;
auto&& k = j;
// j cannot be inferred to have type int
// since rvalue reference cannot be bound to lvalue
// j inferred to have type int&
// reference collapsing of int& && yields int&
```

## 转发引用

- A cv-unqualified rvalue reference that appears in a type-deducing context for template parameters is called a forwarding reference.
- Type deduction for template parameters of template functions is defined in such a way as to facilitate perfect forwarding.
- Consider the following template-parameter type-deduction scenario:

```cpp
template<class T>
void f(T&& p);
f(expr); // invoke f
```

- Let E denote the type of the expression expr. The type T is then deduced as follows:
- If expr is an lvalue, T is deduced as E&, in which case the type of p yielded by reference collapsing is E&.
- If expr is an rvalue, T is deduced as E, in which case p will have the type E&&.
- Thus, the type T&& will be an lvalue reference type if expr is an lvalue, and an rvalue reference type if expr is an rvalue.
- Therefore, the lvalue/rvalue-ness of expr can be determined inside f based on whether T&& is an lvalue reference type or rvalue reference type.

```cpp
#include <utility>

template <class T> void f(T&& p);

int main() {
    int i = 42;
    const int ci = i;
    const int& rci = i;
    f(i);
    // i is lvalue with type int
    // T is int&
    // p has type int&
    f(ci);
    // ci is lvalue with type const int
    // T is const int&
    // p has type const int&
    f(rci);
    // rci is lvalue with type const int&
    // T is const int&
    // p has type const int&
    f(2);
    // 2 is rvalue with type int
    // T is int
    // p has type int&&
    f(std::move(i));
    // std::move(i) is rvalue with type int&&
    // T is int
    // p has type int&&
}
```

## 第 3.4.7 节

## 完美转发

- Perfect forwarding is the act of passing a template function's arguments to another function:
- without rejecting any arguments that can be passed to that other function
- without losing any information about the arguments' cv-qualifications or lvalue/rvalue-ness; and
- without requiring overloading.

In C++03, for example, the best approximations of perfect forwarding turn all rvalues into lvalues and require at least two (and often more) overloads.

- Consider a *template* function `wrapper` and another function `func`, each of which takes one argument.
- Suppose that we want to perfectly forward the argument of `wrapper` to `func`.
- The function `wrapper` is to do nothing other than simply call `func`.
- In doing so, `wrapper` must pass its actual argument through to `func`.
- This must be done in such a way that the argument to `wrapper` and argument to `func` have *identical properties* (i.e., match in terms of cv-qualifiers and lvalue/rvalue-ness).
- In other words, the following two function calls must have *identical behavior*, where `expr` denotes an arbitrary expression:
  ```
  wrapper(expr);
  func(expr);
  ```
- The solution to a perfect-forwarding problem, such as this one, turns out to be more difficult than it might first seem.





## 完美转发示例：首次尝试失败

- 在我们的第一次尝试中，我们为（模板）函数 wrapper 提出以下代码：

```cpp
template <class T>
void wrapper(T p) {
    func(p);
}
```

- 如果 func 按引用传递其参数，那么对 wrapper 和 func（使用相同参数）的调用可能会有不同的行为。

- 假设，例如，我们有以下声明：

```cpp
void func(int&); // uses pass by reference
int i;
```

- 那么，以下两个函数调用不等价：

```cpp
wrapper(i);
// T is deduced as int
// copy of i passed to func
// wrapper cannot change i

func(i);
// i passed by reference
// func can change i
```

- 问题：原始参数和转发参数是不同的对象。

- 在我们的第二次尝试中，我们为（模板）函数 wrapper 提出以下代码：
```cpp
template <class T>
void wrapper(T& p) {
    func(p);
}
```

- 如果，例如，函数参数是右值（如非字符串字面量或临时对象），那么对 `wrapper` 和 `func`（使用相同参数）的调用可能会有不同的行为。

- 假设，例如，我们有以下声明：
```cpp
void func(int); // uses pass by value
```

- 那么，以下两个函数调用*不等价*：
```cpp
wrapper(42);
// T is deduced as int
// ERROR: cannot bind rvalue to
// nonconst lvalue reference
   
func(42);
// OK
```

- 问题：原始参数和转发参数在*左值/右值性*上不匹配。

- 在我们的第三次尝试中，我们为（模板）函数 wrapper 提出以下代码：

```cpp
template <class T>
void wrapper(const T& p) {
    func(p);
}
```

- 如果，例如，函数参数是非 const 对象，那么对 wrapper 和 func（使用相同参数）的调用将会有不同的行为。

- 假设，例如，我们有以下声明：

```cpp
void func(int&);
int i;
```

- 那么，以下两个函数调用不等价：

```cpp
wrapper(i);
// ERROR: wrapper cannot call func, as this
// would discard const qualifier

func(i);
// OK
```

- 问题：原始参数和转发参数在 cv-限定符上不匹配。

- 最后，我们为（模板）函数 wrapper 提出以下代码：

```cpp
template <class T>
void wrapper(T&& p) {
    func(static_cast<T&&>(p));
}
```

- 现在，例如，考虑以下场景：

```cpp
int i = 42;
const int ci = i;
int& ri = i;
const int& rci = i;
wrapper(expr); // invoke wrapper
```

- 参数 p 是表达式 expr 所产生对象的别名。

- 参数 expr 和传递给 func 的参数在 cv-限定符和左值/右值性上匹配。

| expr | 类型 | 类别 | T | 类型 (T&&) | 类别 |
|---|---|---|---|---|---|
| i | int | 左值 | int& | int& | 左值 |
| ci | const int | 左值 | const int& | const int& | 左值 |
| ri | int& | 左值 | int& | int& | 左值 |
| rci | const int& | 左值 | const int& | const int& | 左值 |
| 42 | int | 右值 | int | int&& | 右值 |

- 虽然我们在上一张幻灯片中只考虑了一个特定场景，但该解决方案在一般情况下也适用。
- 也就是说，上一张幻灯片中的 `wrapper` 函数将完美转发其单个参数，无论该参数是什么（或涉及 `func` 的哪个重载）。
- 因此，我们在单参数情况下得到了完美转发问题的通用解决方案。
- 该解决方案可以轻松扩展到任意数量的参数。

- 为了在转发参数时避免显式类型转换操作，标准库提供了 `std::forward` 函数专门用于执行此类类型转换。

- 模板函数 `forward` 定义如下：

```cpp
template<class T>
T&& forward(typename std::remove_reference<T>::type& x)
noexcept {
    return static_cast<T&&>(x);
}
```

- `forward` 的典型用法可能如下所示：

```cpp
template <class T1, class T2>
void wrapper(T1&& x1, T2&& x2) {
    func(std::forward<T1>(x1), std::forward<T2>(x2));
}
```

- 表达式 `forward<T>(a)` 如果 T 是左值引用类型则为左值，否则为右值。

- 使用 `std::forward` 而不是显式类型转换可以通过明确程序员的意图来提高代码可读性。

- 我们现在重新审视之前的完美转发示例。

- 在之前的示例中，完美转发由以下函数执行：

```cpp
template <class T>
void wrapper(T&& e) {
    func(static_cast<T&&>(e));
}
```

- 然而，可以通过重写上述代码来使用 std::forward，使其更具可读性，如下所示：

```cpp
template <class T>
void wrapper(T&& e) {
    func(std::forward<T>(e));
}
```

```cpp
#include <iostream>
#include <string>
#include <utility>

void func(std::string& s) {
    std::cout << "func(std::string&) called\n";
}

void func(std::string&& s) {
    std::cout << "func(std::string&&) called\n";
}

template <class T>
void wrapper(T&& x) {
    func(std::forward<T>(x));
}

template <class T>
void buggy_wrapper(T x) {func(x);}

int main() {
    using namespace std::literals;
    std::string s("Hi"s);
    wrapper(s); // which overload of func called?
    buggy_wrapper(s); // which overload of func called?
    wrapper("Hi"s); // which overload of func called?
    buggy_wrapper("Hi"s); // which overload of func called?
}
```

- 包装函数只是用于调用另一个函数的函数，可能伴有一些额外处理。

- 示例：

```cpp
#include <iostream>
#include <utility>
#include <string>

std::string emphasize(const std::string& s)
    {return s + "!";}

std::string emphasize(std::string&& s)
    {return s + "!!!!";}

template <class A>
auto wrapper(A&& arg) {
    std::cout << "Calling with argument " << arg << '\n';
    auto result = emphasize(std::forward<A>(arg));
    std::cout << "Return value " << result << '\n';
    return result;
}

int main() {
    std::string s("Bonjour");
    wrapper(s);
    wrapper(std::string("Hello"));
}
```

## 完美转发用例：工厂函数

- 工厂函数只是用于创建对象的函数。

- 通常，工厂函数使用完美转发将参数传递给构造函数，由构造函数执行实际的对象创建。

- 示例：

```cpp
#include <iostream>
#include <string>
#include <complex>
#include <utility>
#include <memory>

// Make an object of type T.
template<typename T, typename Arg>
std::shared_ptr<T> factory(Arg&& arg) {
    return std::shared_ptr<T>(
        new T(std::forward<Arg>(arg)));
}

int main() {
    using namespace std::literals;
    auto s(factory<std::string>("Hello"s));
    auto z(factory<std::complex<double>>(1.0i));
    std::cout << *s << ' ' << *z << '\n';
}
```

## 完美转发用例：原地构造操作

- 许多容器类提供一种直接在容器内部创建新元素的操作，通常称为原地构造操作。
- 执行原地构造操作的成员函数的某些或所有参数对应于构造函数调用的参数。
- 因此，原地构造操作通常采用完美转发。
- 执行原地构造操作的成员函数将其某些或所有参数转发给负责实际创建新对象的构造函数。

- 标准库中原地构造操作的一些示例包括：
  - `std::list` 类：`emplace`、`emplace_back`、`emplace_front`
  - `std::vector` 类：`emplace`、`emplace_back`
  - `std::set` 类：`emplace`、`emplace_hint`
  - `std::forward_list` 类：`emplace_front`、`emplace_after`





## 其他完美转发示例

- `std::thread` 构造函数使用转发将参数传递给线程函数
- `std::packaged_task` 函数调用运算符使用转发将参数传递给关联函数
- `std::async` 使用转发将参数传递给指定的可调用实体
- `std::make_unique` 将参数转发给 `std::unique_ptr` 构造函数
- `std::make_shared` 将参数转发给 `std::shared_ptr` 构造函数
- `std::make_pair` 将参数转发给 `std::pair` 构造函数
- `std::make_tuple` 将参数转发给 `std::tuple` 构造函数

## Section 3.4.8

### 参考文献

1. S. Meyers. C++11 中的通用引用。
   Overload, 111:8–12, 2012 年 10 月。

2. T. Becker, C++ 右值引用详解, 2013, http://thbecker.net/articles/rvalue_references/section_01.html

3. E. Bendersky, 理解 C 和 C++ 中的左值和右值, 2011,
   http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c

4. E. Bendersky, C++ 中的完美转发和通用引用, 2014,
   http://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c/

5. M. Kilpelainen. 左值和右值。
   Overload, 61:12–13, 2004 年 6 月。

6. H. E. Hinnant, 转发, ISO/IEC JTC1/SC22/WG21/N2951, 2009 年 9 月 27 日, http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2951.html

7. H. Hinnant 和 D. Krugler, 美国 90 的拟议措辞, ISO/IEC JTC1/SC22/WG21/N3143, 2010 年 10 月 15 日, http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3143.html

1. S. Meyers, C++11 中的通用引用, C++ and Beyond, 美国北卡罗来纳州阿什维尔, 2012 年 8 月 5–8 日。可在线观看 https://channel9.msdn.com/Shows/Going+Deep/Cpp-and-Beyond-2012-Scott-Meyers-Universal-References-in-Cpp11。
   此次演讲讨论右值/转发引用。

2. S. Meyers, 完美转发历险记, Facebook C++ 会议, 美国加利福尼亚州门洛帕克, 2012 年 6 月 2 日。可在线观看 https://www.facebook.com/Engineering/videos/10151094464083109。
   此次演讲介绍完美转发，并讨论如何特化转发模板以及如何处理转发与 pimpl 惯用法之间的交互等问题。

3. H. Hinnant, 你想了解关于移动语义的一切, Inside Bloomberg, 2016 年 7 月 25 日。可在线观看 https://youtu.be/vLlnb2fgkHk。
   此次演讲讨论移动语义的各个方面。

## Section 3.5

### 并发

### Section 3.5.1

### 预备知识

![](img/da2ec4e77cea642206efbf3f8d9a5caf_932_0.png)

- **核心** 是独立的处理单元，读取并执行程序指令，由寄存器、算术逻辑单元（ALU）、控制单元和通常的缓存组成。
- **处理器** 是由一个或多个核心、外部总线接口和可能的共享缓存组成的计算元素。
- **线程** 是指令序列（可由核心执行）。
- 在任意给定时间，核心可以执行一个线程，或者，如果核心支持同时多线程（如超线程），则可执行多个线程。
- 在同时多线程的情况下，线程共享核心的资源。
- 具有多个核心的处理器称为**多核**。
- 大多数现代处理器都是多核的。
- 多核处理器可以**同时**执行**多个**线程。

- 如果多核处理器的所有核心都相同，则称为同质的。

- 如果多核处理器具有多种类型的核心，则称为异质的。

- 可能会使用不同类型的核心，以便：
  - 提供不同类型的功能（例如，CPU 和 GPU）
  - 提供不同级别的性能（例如，高性能 CPU 和节能 CPU）

### 内存层次结构

![](img/da2ec4e77cea642206efbf3f8d9a5caf_934_0.png)

- 系统中存储程序指令和数据的组件称为**主内存**。
- **缓存** 是用于存储来自主内存的指令和/或数据副本的快速内存。
- 与处理器核心的速度相比，主内存*非常慢*。
- 由于主内存的延迟，缓存对于良好性能是**必不可少**的。
- 指令缓存和数据缓存可以是*分开*的或**统一**的（即合并的）。
- 缓存可以是单个核心*本地*的，或在两个或多个核心之间**共享**。
- 最低级别（即 L1）缓存通常位于核心上且是核心本地的。
- 高级别（即 L2、L3、...、LL [最后一级]）缓存通常在某些或所有核心之间共享。

- **Intel Core i7-3820QM 处理器 (2012 年 Q2)**
  - 用于 Lenovo W530 笔记本电脑
  - 64 位，2.7 GHz
  - 128/128 KB L1 缓存，1 MB L2 缓存，8 MB L3 缓存
  - 4 个核心
  - 8 个线程（2 线程/核心）

- **Intel Core i7-5960X 极致版处理器 (2014 年 Q3)**
  - 面向台式机/笔记本电脑
  - 64 位，3 GHz
  - 256/256 KB L1 缓存，2 MB L2 缓存，20 MB L3 缓存
  - 8 个核心
  - 16 个线程（2 线程/核心）

- **Intel 至强处理器 E7-8890 v2 (2014 年 Q1)**
  - 面向服务器
  - 64 位，2.8 GHz
  - 480/480 KB L1 缓存，3.5 MB L2 缓存，37.5 MB L3 缓存
  - 15 个核心
  - 30 个线程（2 线程/核心）

- 高通骁龙 805 SoC (2014 年 Q1)
  - 用于 Google Nexus 6
  - 32 位 2.7 GHz 四核高通 Krait 450 (ARMv7-A)
  - 16/16 KB L1 缓存（每个核心），2 MB L2 缓存（共享）
  - 600 MHz 高通 Adreno 420 GPU

- 三星 Exynos 5 八核 5433 SoC
  - 用于三星 Galaxy Note 4
  - 高性能 1.9 GHz 四核 ARM Cortex-A57 与节能 1.3 GHz 四核 ARM Cortex-A53 配对 (big.LITTLE)；两者均为 32 位（支持 64 位但已禁用）(ARMv8-A)
  - Cortex-A57：48/32 KB L1 缓存，512 KB 到 2 MB L2 缓存？
  - 700 MHz Mali-T760MP6 GPU

- Apple A8 SoC (2014)
  - 用于 Apple iPhone 6、Apple iPhone 6 Plus
  - 64 位 1.4 GHz 双核 CPU (ARMv8-A)
  - 64/64 KB L1 缓存（每个核心），1 MB L2 缓存（共享），4 MB L3 缓存
  - PowerVR Series 6XT GX6450 (四核) GPU

- 过去，通过*更高的时钟频率*获得更大的处理能力

- *时钟频率已停止上升*，在约 5 GHz 时达到顶峰（自约 2005 年以来变化不大）

- 功耗与时钟频率呈线性关系，与电压呈平方关系，但更高频率通常需要更高电压；因此，综合考虑频率和电压的影响，功耗大约随频率的*立方*增长

- 更大的功耗转化为*增加的散热量*

- 更高的时钟频率会导致处理器*过热*

- 晶体管数量*仍在增加*（摩尔定律：自 20 世纪 60 年代以来，晶体管数量大约每 18 个月翻一番）

- 与其提高处理器核心的时钟频率来增加处理能力，不如简单地*添加更多处理器核心*

- n 个以频率 f 运行的核心比单个以频率 nf 运行的核心使用显著更少的功率并产生更少的热量

- 采用多核可以在*功耗更低*和*散热更少*的情况下获得*更大的处理能力*

## Section 3.5.2

### 多线程编程

- **线程** 是可由操作系统调度程序独立管理的指令序列。

- **进程** 提供程序执行所需的资源（例如，地址空间、文件和设备）以及至少一个执行线程。

- 进程的所有线程共享*相同*的地址空间。

- **并发** 是指多个线程在时间段内（即从开始执行到结束）执行，这些时间段*重叠*（但不要求任何线程同时运行）。

- **并行** 是指多个线程*同时*执行的情况。

- 并发可以通过以下方式实现：
  1. 多个单线程进程；或
  2. 一个多线程进程。

- 通常更倾向于使用单个多线程进程，因为这种方法通常资源消耗要少得多，并且单个进程中的线程之间通常可以更轻松地共享数据（因为线程具有共同的地址空间）。





## 为什么需要多线程？

- 使所有处理器核心保持繁忙（即，充分利用所有核心）。

- 大多数现代系统都有多个处理器核心，原因是拥有多个处理器或单个多核处理器。

- 单个线程无法充分利用此类系统中可用的计算资源。

- 保持进程响应。

- 在图形应用程序中，在应用程序执行I/O等缓慢操作时保持GUI响应。

- 在网络服务器应用程序中，在处理已建立的连接时保持服务器对新连接的响应。

- 简化协作任务的编码。

- 某些程序由几个逻辑上不同的任务组成。

- 与其让程序管理执行不同任务相关计算的时间，不如将每个任务放在单独的线程中，由操作系统进行调度。

- 对于某些类型的应用程序，多线程可以显著降低程序的概念复杂度。

## 第 3.5.3 节

### 多线程编程模型

- 内存模型（也称为内存一致性模型）是对读写操作对内存系统影响的正式规范，实际上描述了内存对程序的表现形式。

- 内存模型对于使多线程程序的语义明确定义至关重要。

- 内存模型必须解决诸如以下问题：
  - 排序
  - 原子性

- 内存模型影响：
  - 可编程性（即，编程的难易程度）
  - 性能
  - 可移植性

如果多线程程序运行环境中程序的任何执行结果都与所有线程的操作按某个顺序顺序执行的结果相同，并且每个单独线程的操作按程序指定的顺序出现在该序列中，则该环境具有顺序一致性（SC）。

换句话说，在多线程程序的顺序一致执行中，线程的行为就好像它们的操作只是简单地交错执行一样。

请考虑下面所示的多线程程序（包含两个线程），其中x、y、a和b都是整数变量，初始值均为零。

| 线程 1 代码 |
|---|
| x = 1; |
| a = y; |

| 线程 2 代码 |
|---|
| y = 1; |
| b = x; |

该程序的一些顺序一致执行包括：

- x = 1; y = 1; b = x; a = y;
- y = 1; x = 1; a = y; b = x;
- x = 1; a = y; y = 1; b = x;
- y = 1; b = x; x = 1; a = y;

- 由于SC意味着内存必须以特定方式表现，因此SC隐式定义了一个内存模型，称为SC内存模型。

- 特别是，SC意味着每个写操作都是原子的，并且同时对所有线程可见。

- 因此，在SC模型下，所有线程都看到内存上的写操作以相同的顺序原子地发生，从而使所有线程对内存具有一致的视图。

- SC模型排除（或使其极其困难）许多硬件优化，例如：
  - 存储缓冲区
  - 缓存
  - 乱序指令执行

- SC模型还排除许多编译器优化，包括：
  - 加载和存储的重排序

- 虽然SC模型非常直观，但其性能代价非常高。

- 请考虑下面代码的程序，其中x和y是整数变量，初始值均为零。

```
Original Thread 1 Code
x = 1;
y = 1;
// ...
```

- 假设在优化期间，编译器将上述代码转换为下面所示的代码，实际上重新排序了两个存储操作。

```
Optimized Thread 1 Code
y = 1;
x = 1;
// ...
```

- 优化后的代码执行与原始代码的顺序一致执行无法区分。

- 优化后的程序运行起来就像原始程序一样。

- 在单线程程序中，加载和存储可以重新排序而不会使SC模型失效（如果正确考虑数据依赖性）。

## 加载/存储重排序示例：多线程

- 考虑向程序添加第二个线程以产生下面的代码。

```
Original Thread 1 Code
x = 1;
y = 1;
// ...
```

```
Thread 2 Code
if (y == 1) {
    assert(x == 1);
}
```

- 假设编译器对线程1的代码进行与前一张幻灯片相同的优化，产生下面的代码。

```
Optimized Thread 1 Code
y = 1;
x = 1;
// ...
```

```
(Unchanged) Thread 2 Code
if (y == 1) {
    assert(x == 1);
}
```

- 线程2可以观察到x和y以错误的顺序被修改（即，与SC执行不一致的顺序）。

- 原始程序中线程2的断言永远不会失败，但在优化后的程序中有时可能会失败。

- 在多线程程序中，如果要保持SC，必须避免加载和存储的重排序。

请考虑下面的程序，其中x、y、a和b是整数变量，初始值均为零。

```
Thread 1 Code
x = 1;
a = y;
```

```
Thread 2 Code
y = 1;
b = x;
```

该程序的一些可能的顺序一致执行包括：

- x = 1; y = 1; b = x; a = y;（a为1，b为1）
- y = 1; x = 1; a = y; b = x;（a为1，b为1）
- x = 1; a = y; y = 1; b = x;（a为0，b为1）
- y = 1; b = x; x = 1; a = y;（a为1，b为0）

在程序的每个顺序一致执行中，“x = 1;”或“y = 1;”之一必须首先执行。

如果“x = 1;”首先执行，则b不能被赋值为0。

如果“y = 1;”首先执行，则a不能被赋值为0。

没有顺序一致执行会导致a和b都为0。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_948_0.png)

- (1) 将数据从寄存器传输到存储缓冲区
- (2) 将存储缓冲区刷新到内存

## 存储缓冲区示例：带存储缓冲区（非SC）

| Core 1 代码 | Core 1 存储缓冲区 | Core 2 代码 | Core 2 存储缓冲区 | 内存 x | 内存 y |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `x = 1;` | 写入1到x待处理 | | | 0 | 0 |
| | 无变化 | `y = 1;` | 写入1到y待处理 | 0 | 0 |
| `a = y;`<br>`// a = 0;` | 无变化 | | 无变化 | 0 | 0 |
| | 无变化 | `b = x;`<br>`// b = 0;` | 无变化 | 0 | 0 |
| | 写入1到x完成 | | | 无变化 | 1 | 0 |
| | | | | 写入1到y完成 | 1 | 1 |

- 程序的执行导致a和b**都**为0，这*违反了SC*。

- 该程序的行为就好像每个线程中的代码行被*重新排序*（即，反转），产生：a = y; b = x; x = 1; y = 1;。

- 如果要保持SC，必须避免使用存储缓冲区（或缓存）。

## 内存操作的原子性

- SC的一个基本属性是所有内存操作都是*原子的*。

- 原子内存操作需要处理器核心之间的*同步*。

- 这种同步*大大增加了访问内存所需的时间*，因为处理器核心需要时间来通信和协调对内存的访问。

- 因此，要求所有内存操作都是原子的并不可取。

- 然而，允许非原子内存操作将与SC的一个基本属性*不一致*。

- 如果内存操作*并非全部原子*，则存在称为数据竞争的情况的可能性。

- 如果两个内存操作访问*相同*的内存位置并且*至少一个*操作是写操作，则称它们**冲突**。

- 如果两个冲突的内存操作来自不同线程并且可以*同时*执行，则它们构成一个**数据竞争**。

- 具有数据竞争的程序通常具有不可预测的行为（例如，由于撕裂读、撕裂写或更糟的情况）。

- 示例（数据竞争）：
  - 请考虑下面列出的多线程程序，其中x、y和z是（非原子）整数变量，在线程之间共享且初始值均为零。

| 线程 1 代码 | 线程 2 代码 |
|---|---|
| x = 1; | y = 1; |
| a = y + z; | b = x + z; |

  - 该程序在x和y上都有数据竞争。
  - 由于z没有被任何线程修改，z不能参与数据竞争。





- 一个**撕裂读**是读取操作，（由于缺乏原子性）在对同一位置执行另一个（并发）写入操作时，只部分读取了其值。

- 考虑一个两字节无符号（大端序）整数变量`x`，其初始值为1234（十六进制）。

- 假设以下（非原子）内存操作在时间上重叠：
  - 线程1读取`x`；以及
  - 线程2将5678（十六进制）写入`x`。

- 最初，`x`为1234：

| 字节 0 | 字节 1 |
|---|---|
| 12 | 34 |

- 线程1从`x`的第一个字节读取12。

- 线程2将56和78分别写入`x`的第一个字节和第二个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 56 | 78 |

- 线程1读取`x`的第二个字节以获得值78。

- 线程1读取的值（即1278）既不是线程2写入前的`x`的值（即1234），也不是线程2写入后的`x`的值（即5678）。

一个**撕裂写**是写入操作，（由于缺乏原子性）在对同一位置执行另一个（并发）读取或写入操作时，只部分写入了其值。

考虑一个两字节无符号（大端序）整数变量x，其初始值为0。

假设以下（非原子）内存操作在时间上重叠：

- 线程1将1234（十六进制）写入x；以及
- 线程2将5678（十六进制）写入x。

最初，x为0：

| 字节 0 | 字节 1 |
|---|---|
| 00 | 00 |

线程1将12写入x的第一个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 12 | 00 |

线程2将56和78分别写入x的第一个字节和第二个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 56 | 78 |

线程1将34写入x的第二个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 56 | 34 |

x中的结果值（即5634）既不是线程1写入的值（即1234），也不是线程2写入的值（即5678）。

## SC 数据竞争自由（SC-DRF）内存模型

- 从可编程性角度来看，SC非常理想，因为它可以轻松推理多线程程序的行为。

- 不幸的是，如前所述，SC排除了几乎所有有用的编译器优化和硬件优化。

- 事实证明，如果我们取消所有内存操作必须是原子的要求，然后将程序限制为无数据竞争，SC可以在仍允许大多数编译器和硬件优化的同时提供。

- 这一观察是所谓SC-DRF内存模型的动机。

- 面向无数据竞争程序的顺序一致性（SC-DRF）模型仅为无数据竞争的程序提供SC。

- 无数据竞争约束并不过分繁重，因为数据竞争无论如何可能会导致错误。

- 几种编程语言已将SC-DRF用作其内存模型的基础，包括C++、C和Java。

- C++编程语言在其默认内存模型中采用SC-DRF模型。

- 同样，使用SC-DRF模型时，程序的行为就好像其执行是顺序一致的，前提是该程序是无数据竞争的。

- 还支持其他（更宽松）内存模型。

- 对于某些内存访问，如果需要，可以覆盖默认（即SC-DRF）内存模型。

- 执行不是无数据竞争的程序会导致未定义行为。

## Section 3.5.4

## 线程管理

- std::thread类提供创建新执行线程、等待线程完成以及执行其他操作来管理和查询线程状态的手段。

- 线程对象可能与线程（执行线程）相关联，也可能不相关联。

- 与线程关联的线程对象称为可连接的。

- 默认构造函数创建不可连接的线程对象。

- 也可以通过提供可调用实体（例如，函数或仿函数）及参数（如果有）来构造线程对象，从而产生新线程调用可调用实体。

- 线程函数提供参数的副本，因此必须使用引用包装器类（如std::reference_wrapper）来实现引用语义。

- thread类可移动但不可复制。

- 每个线程对象都有ID。

- 可连接线程对象的ID是唯一的。

- 所有不可连接线程对象具有相同的ID，该ID与每个可连接线程对象的ID不同。

## std::thread类（续）

- join操作等待线程对象的线程完成执行，并导致对象变为不可连接。

- detach操作将线程与线程对象分离（允许线程继续独立执行），并导致对象变为不可连接。

- 将线程对象用于移动操作的源会导致对象变为不可连接。

- 如果在调用析构函数时线程对象可连接，则抛出异常。

- hardware_concurrency成员函数返回可以同时运行的硬件线程数量（如果未定义良好则返回零）。

- 线程创建和join操作建立同步与关系（稍后讨论）。

## 成员类型

| 成员名称 | 描述 |
|---|---|
| id | 线程ID类型 |
| native_handle_type | 底层线程实体的系统相关句柄类型 |

## 构造、析构和赋值

| 成员名称 | 描述 |
|---|---|
| constructor | 构造线程（重载） |
| destructor | 销毁线程 |
| operator= | 移动赋值线程 |

## 成员函数

| 成员名称 | 描述 |
| :--- | :--- |
| joinable | 检查线程是否可连接 |
| get_id | 获取线程ID |
| native_handle | 获取线程的原生句柄 |
| hardware_concurrency (static) | 获取硬件支持的并发线程数量 |
| join | 等待线程完成执行 |
| detach | 允许线程独立执行 |
| swap | 交换线程 |

## 示例：使用线程的Hello World

```
1 #include <iostream>
2 #include <thread>
3
4 void hello()
5 {
6     std::cout << "Hello World!\n";
7 }
8
9 int main()
10 {
11     std::thread t(hello);
12     t.join();
13 }
```

```
1 #include <iostream>
2 #include <thread>
3
4 int main()
5 {
6     std::thread t([]() {
7         std::cout << "Hello World!\n";
8     });
9     t.join();
10 }
```

```
#include <iostream>
#include <thread>

void doWork(int i, int j)
{
    std::cout << i << ' ' << j << '\n';
}

int main()
{
    int i = 42;
    std::thread t1(doWork, i, 1);
    t1.join();
}
```

```cpp
#include <iostream>
#include <vector>
#include <functional>
#include <thread>

void doWork(const std::vector<int>& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector v{1, 2, 3, 4};

    // copy semantics
    std::thread t1(doWork, v);
    t1.join();

    // reference semantics
    std::thread t2(doWork, std::ref(v));
    t2.join();
}
```

## 示例：线程函数参数传递（移动语义）

```
1 #include <iostream>
2 #include <vector>
3 #include <utility>
4 #include <thread>
5
6 void doWork(std::vector<int>&& v)
7 {
8     for (auto i : v) {
9         std::cout << i << '\n';
10     }
11 }
12
13 int main()
14 {
15     std::vector v{1, 2, 3, 4};
16

17     // move semantics
18     std::thread t1(doWork, std::move(v));
19     t1.join();
20 }
```

## 示例：移动线程

```
1 #include <thread>
2 #include <iostream>
3 #include <utility>
4
5 // Return a thread that prints a greeting message.
6 std::thread makeThread() {
7     return std::thread([](){
8         std::cout << "Hello World!\n";
9     });
10 }
11
12 // Return the same thread that was passed as an argument.
13 std::thread identity(std::thread t) {
14     return t;
15 }
16
17 int main() {
18     std::thread t1(makeThread());
19     std::thread t2(std::move(t1));
20     t1 = std::move(t2);
21     t1 = identity(std::move(t1));
22     t1.join();
23 }
```



## 示例：生存期错误

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <chrono>
#include <thread>
#include <numeric>

void threadFunc(const std::vector<int>* v) {
    std::cout << std::accumulate(v->begin(), v->end(), 0)
        << '\n';
}

void startThread() {
    std::vector<int> v(1000000, 1);
    std::thread t(threadFunc, &v);
    t.detach();
    // v is destroyed here but detached thread
    // may still be using v
}

int main() {
    startThread();
    // Give the thread started by startThread
    // sufficient time to complete its work.
    std::this_thread::sleep_for(std::chrono::seconds(5));
}
```

## std::this_thread 命名空间

| 名称 | 描述 |
|---|---|
| `get_id` | 获取当前线程的 ID |
| `yield` | 建议重新调度当前线程，以允许其他线程运行 |
| `sleep_for` | 阻塞当前线程执行至少指定的持续时间 |
| `sleep_until` | 阻塞当前线程执行直到达到指定时间 |

## 示例：识别线程

```cpp
#include <thread>
#include <iostream>

// main thread ID
std::thread::id mainThread;

void func() {
    if (std::this_thread::get_id() == mainThread) {
        std::cout << "called by main thread\n";
    } else {
        std::cout << "called by secondary thread\n";
    }
}

int main() {
    mainThread = std::this_thread::get_id();
    std::thread t([]() {
        // call func from secondary thread
        func();
    });
    // call func from main thread
    func();
    t.join();
}
```

- 线程存储持续时间：对象在线程中首次使用前初始化，若已构造，则在线程退出时销毁

- 每个线程都有对象的自己的实例

- 只有声明为 thread_local 的对象才具有这种存储持续时间

- thread_local 对于块作用域变量隐含 static

- thread_local 可以与 static 或 extern 一起出现以调整链接属性

- 示例：

```
thread_local int counter = 0;
static thread_local int x = 0;
thread_local int y;

void func() {
    thread_local int counter = 0;
    // equivalent to:
    // static thread_local int counter = 0;
}
```

## 示例：线程本地存储

```cpp
#include <iostream>
#include <vector>
#include <thread>

thread_local int counter = 0;

void doWork(int id) {
    static const char letters[] = "abcd";
    for (int i = 0; i < 10; ++i) {
        std::cout << letters[id] << counter << '\n';
        ++counter;
    }
}

int main() {
    std::vector<std::thread> workers;
    for (int i = 1; i <= 3; ++i) {
        // invoke doWork in new thread
        workers.emplace_back(doWork, i);
    }
    // invoke doWork in main thread
    doWork(0);
    for (auto& t : workers) {t.join();}
}
```

- 敏锐的读者会注意到，这些幻灯片（无论是前面还是后面）中直接使用 `std::thread` 的大多数代码示例都不是异常安全的。

- 这些示例中的一些异常安全问题可以通过使用 RAII 类来包装 `std::thread` 对象来消除。

- 不幸的是，标准库不提供这样的 RAII 类。

- 在最基本的层面上，可以提供一个线程包装器类，其功能与 `std::thread` 类似，但其析构函数会在销毁时如果底层线程仍可 join 则自动与其 join。（参见下一张幻灯片。）

- 虽然这种方法在某些情况下可行（例如这些幻灯片中许多简单代码示例的情况），但在更复杂的代码中可能导致死锁和其他问题。

- 更通用的解决方案是提供一个类，允许在线程销毁前执行任意代码，以执行适当的（应用程序相关的）“清理”操作。（例如，参见 Boost Threads 库中的 `boost::scoped_thread`。）

## std::thread 类与异常安全（续）

```cpp
#include <thread>

// A minimalist inheritance-based replacement for std::thread
// that joins automatically in the destructor.
// (One must be careful not to use this type polymorphically
// since the destructor is not virtual.)
class scoped_thread : public std::thread {
public:
    using std::thread::thread;
    scoped_thread(scoped_thread&&) = default;
    scoped_thread& operator=(scoped_thread&&) = default;
    scoped_thread(const scoped_thread&) = delete;
    scoped_thread& operator=(const scoped_thread&) = delete;
    ~scoped_thread() {
        if (joinable()) {
            join();
        }
    }
};
```

## 第 3.5.5 节

### 线程间共享数据

## 共享数据

- 在多线程程序中，通常需要在线程之间共享资源。

- 共享资源可能包括变量、内存、文件、设备等。

- 然而，当多个线程同时想要访问同一资源时，资源共享可能导致各种问题。

- 最常共享的资源是变量。

- 当变量在线程之间共享时，存在一种可能性：一个线程可能试图访问一个变量，而另一个线程正在修改同一个变量。

- 对变量的此类冲突访问可能导致数据损坏和其他问题。

- 更一般地说，当任何资源被共享时，问题的潜在可能性就存在。

- 因此，需要机制来确保共享资源可以安全访问。

- **竞态条件**是一种行为，其结果取决于两个或多个线程上操作执行的相对顺序。

- 有时，竞态条件可能是良性的（即，不会引起任何问题）。

- 通常，“竞态条件”一词用于指非良性竞态条件（即，破坏不变量或导致未定义行为）。

- 数据竞争是一种特别恶劣的竞态条件类型。

- **死锁**是一种情况，其中两个或多个线程由于*阻塞*等待彼此持有的资源而无法取得进展。

- **活锁**是一种情况，其中两个或多个线程*未阻塞*，但由于需要彼此持有的资源而无法取得进展。

- 通常，竞态条件可能导致死锁、活锁、崩溃和其他不可预测的行为。

## 临界区

- 临界区是一段访问共享资源（例如数据结构）的代码，该资源不得同时被多个线程访问。

- 在临界区的入口和出口处需要同步机制。

- 该机制需要提供互斥（即，防止多个线程中的临界区同时执行）。

- 示例（FIFO 队列）：

- 一个线程正在向队列添加元素，而另一个线程正在从同一队列中移除元素。

- 由于两个线程同时修改队列，它们可能会损坏队列数据结构。

- 必须采用同步，以便添加和移除元素的代码部分以互斥方式执行（即，不能同时运行）。

## 数据竞争示例

```
Shared (Global) Data

double balance = 100.00; // bank account balance
double credit = 50.00; // amount to deposit
double debit = 10.00; // amount to withdraw
```

```
Thread 1 Code

// double tmp = balance;
// tmp = tmp + credit;
// balance = tmp;
balance += credit;
```

```
Thread 2 Code

// double tmp = balance;
// tmp = tmp - debit;
// balance = tmp;
balance -= debit;
```

上述代码在 balance 对象上存在数据竞争（即，多个线程可能同时访问 balance，且至少有一个线程在写入）

```cpp
#include <iostream>
#include <thread>

unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        ++counter;
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```





## 示例：数据竞争和/或竞态条件（IntSet）

```
#include <thread>
#include <iostream>
#include <set>

class IntSet {
public:
    bool contains(int i) const
    {return s_.find(i) != s_.end();}
    void add(int i)
    {s_.insert(i);}
private:
    std::set<int> s_;
};

IntSet s;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < 1000; ++i) s.add(2 * i);
    });
    std::thread t2([]() {
        for (int i = 0; i < 1000; ++i) s.add(2 * i + 1);
    });
    t1.join(); t2.join();
    std::cout << s.contains(1000) << '\n';
}
```

## 第 3.5.6 节

### 互斥量

- 互斥量是一种锁定机制，通过提供互斥来同步对共享资源的访问。
- 互斥量有两个基本操作：
  - acquire：锁定（即持有）互斥量
  - release：解锁（即释放）互斥量
- 任何给定时间，互斥量只能由一个线程持有。
- 如果线程尝试获取已被另一个线程持有的互斥量，该操作将阻塞直到可以获取互斥量，或者失败并报错。
- 持有（非递归）互斥量的线程不能重新锁定该互斥量。
- 线程在访问共享资源前获取互斥量，在完成资源访问后释放互斥量。
- 由于任何给定时间只能有一个线程持有互斥量，且共享资源仅由持有互斥量的线程访问，因此保证了互斥访问。

- std::mutex 类提供互斥量功能
- 不可移动且不可复制
- lock 成员函数获取互斥量（必要时阻塞）
- unlock 成员函数释放互斥量
- 拥有互斥量的线程不应尝试再次锁定互斥量
- 对给定互斥量的所有先前 unlock 操作与同一互斥量上的 lock 操作同步（synchronizes-with 关系将在后面讨论）

### Member Types

| 名称 | 描述 |
| :--- | :--- |
| `native_handle_type` | 底层互斥量实体的系统相关句柄类型 |

### Construction, Destruction, and Assignment

| 名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造互斥量 |
| 析构函数 | 销毁互斥量 |

### Other Member Functions

| 名称 | 描述 |
| :--- | :--- |
| lock | 获取互斥量，如果不可用则阻塞 |
| try_lock | 尝试在不阻塞的情况下锁定互斥量 |
| unlock | 释放互斥量 |
| native_handle | 获取底层互斥量实体的句柄 |

```
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        m.lock(); // acquire mutex
        ++counter;
        m.unlock(); // release mutex
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```

- std::lock_guard 是用于互斥量的 RAII 类
- 声明：
  - `template <class T> class lock_guard;`
- 模板参数 T 指定互斥量类型（例如 std::mutex、std::recursive_mutex）
- 避免意外忘记释放互斥量的问题（例如由于异常或忘记调用 unlock）
- 构造函数以互斥量作为参数
- 不可移动且不可复制
- 在构造函数中获取互斥量
- 在析构函数中释放互斥量
- 由于语言确保所有对象在生命周期结束时销毁，因此保证释放互斥量（即使由于抛出异常而跳过某些代码）
- 建议使用 lock_guard 而不是显式调用 lock 和 unlock

### Member Types

| 名称 | 描述 |
|---|---|
| `mutex_type` | 底层互斥量类型 |

### Construction, Destruction, and Assignment

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造锁卫士 |
| 析构函数 | 销毁锁卫士 |

## 示例：使用互斥量避免数据竞争（计数器）（lock_guard）

```
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        // lock_guard constructor acquires mutex
        std::lock_guard lock(m);
        ++counter;
        // lock_guard destructor releases mutex
    }
}

int main() {
    std::thread t1(func);
    std::thread t2(func);
    t1.join();
    t2.join();
    std::cout << counter << '\n';
}
```

```cpp
#include <thread>
#include <iostream>
#include <set>
#include <mutex>

class IntSet {
public:
  bool contains(int i) const {
    std::lock_guard lg(m_);
    return s_.find(i) != s_.end();
  }

  void add(int i) {
    std::lock_guard lg(m_);
    s_.insert(i);
  }

private:
  std::set<int> s_;
  mutable std::mutex m_;
};

IntSet s;

int main() {
  std::thread t1([&]() {
    for (int i = 0; i < 1000; ++i) s.add(2 * i);
  });
  std::thread t2([&]() {
    for (int i = 0; i < 1000; ++i) s.add(2 * i + 1);
  });
  t1.join(); t2.join();
  std::cout << s.contains(1000) << '\n';
}
```

## std::scoped_lock 模板类

- `std::scoped_lock` 是用于互斥量的 RAII 类
- 声明：
  - `template <class... Ts> class scoped_lock;`
- 参数包 Ts 指定要锁定的互斥量类型
- 可与任何提供必要锁定接口的互斥量类型一起使用（例如 `std::mutex` 和 `std::recursive_mutex`）
- 构造函数接受一个或多个互斥量作为参数
- 互斥量在构造函数中获取并在析构函数中释放
- `scoped_lock` 对象**不可移动**且**不可复制**
- 使用 `scoped_lock` 避免意外未能释放互斥量的问题（例如由于异常或忘记调用 `unlock`）
- 在多个互斥量的情况下，获取互斥量时采用 `std::lock` 中的死锁避免算法（将在后面讨论）
- 建议使用 `scoped_lock` 而不是显式调用 `lock` 和 `unlock`
- `scoped_lock` 有效地取代（并扩展）`lock_guard`

```cpp
#include <thread>
#include <iostream>
#include <unordered_set>
#include <mutex>

class IntSet {
public:
  bool contains(int i) const {
    std::scoped_lock lock(m_);
    return s_.find(i) != s_.end();
  }

  void add(int i) {
    std::scoped_lock lock(m_);
    s_.insert(i);
  }
private:
  std::unordered_set<int> s_;
  mutable std::mutex m_;
};

IntSet s;

int main() {
  std::thread t1([&]() {
    for (int i = 0; i < 10'000; ++i) s.add(2 * i);
  });
  std::thread t2([&]() {
    for (int i = 0; i < 10'000; ++i) s.add(2 * i + 1);
  });
  t1.join(); t2.join();
  std::cout << s.contains(1000) << '\n';
}
```

## std::unique_lock 模板类

- `std::unique_lock` 是另一个用于互斥量的 RAII 类
- 声明：
  - `template <class T> class unique_lock;`
- 模板参数 T 指定互斥量类型（例如 std::mutex、std::recursive_mutex）
- 与 std::lock_guard 的情况不同，unique_lock 的情况不需要在 RAII 对象的整个生命周期内持有互斥量
- 可以选择在构造时是否获取互斥量
- 还可以在 unique_lock 对象的整个生命周期内多次获取和释放互斥量
- 销毁时，如果持有互斥量，则将其释放
- 由于析构函数始终保证释放互斥量，因此不会忘记释放互斥量
- unique_lock 用于希望能够转移锁所有权（例如从函数返回）或需要用于互斥量的 RAII 对象但不希望在 RAII 对象的整个生命周期内持有互斥量的情况
- *可移动* 但 *不可复制*

### Member Types

| 名称 | 描述 |
|---|---|
| `mutex_type` | 底层互斥量类型 |

### Construction, Destruction, and Assignment

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造独占锁 |
| 析构函数 | 销毁独占锁 |
| `operator=` | 移动赋值 |

### Locking Functions

| 名称 | 描述 |
|---|---|
| `lock` | 获取互斥量，如果不可用则阻塞 |
| `try_lock` | 尝试在不阻塞的情况下锁定互斥量 |
| `try_lock_for` | 尝试在不阻塞的情况下锁定互斥量 |
| `try_lock_until` | 尝试在不阻塞的情况下锁定互斥量 |
| `unlock` | 释放互斥量 |





## 观察者函数

| 名称 | 描述 |
| --- | --- |
| owns_lock | 测试锁是否拥有关联的互斥量 |
| operator bool | 测试锁是否拥有关联的互斥量 |

## 示例：使用互斥量避免数据竞争（计数器）（unique_lock）

```
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
  for (int i = 0; i < 1000000; ++i) {
    // Create a lock object without locking the mutex.
    std::unique_lock lock(m, std::defer_lock);
    // ...
    // Lock the mutex.
    lock.lock();
    ++counter;
    // The unique_lock destructor releases the mutex.
  }
}

int main() {
  std::thread t1(func);
  std::thread t2(func);
  t1.join();
  t2.join();
  std::cout << counter << '\n';
}
```

## std::lock 模板函数

- `std::lock` 可变参数模板函数可以同时获取多个锁而不会有死锁风险（假设涉及的锁仅为传递给 `lock` 的那些锁）
- 声明：

```
template <class T1, class T2, class... TN>
void lock(T1&, T2&, TN&...);
```

- 将一个或多个要获取的锁作为参数

```
#include <thread>
#include <vector>
#include <mutex>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() {return 16 * 1024 * 1024;}
    BigBuf() : data_(size()) {}
    BigBuf(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other)
            return;
        
        // acquiring the two mutexes in this way can result in deadlock
        std::lock_guard lock1(m_);
        std::lock_guard lock2(other.m_);
        std::swap(data_, other.data_);
    }
    // ...

private:
    std::vector<char> data_;
    mutable std::mutex m_;
};

BigBuf a;
BigBuf b;

int main()
{
    std::thread t1([]() {
        for (int i = 0; i < 100000; ++i) a.swap(b);
    });
    std::thread t2([]() {
        for (int i = 0; i < 100000; ++i) b.swap(a);
    });
    t1.join(); t2.join();
}
```

## 示例：为交换获取两个锁 [unique_lock 和 lock]

```
#include <mutex>
#include <thread>
#include <utility>
#include <vector>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() { return 16 * 1024 * 1024; }
    BigBuf() : data_(size()) {}
    BigBuf& operator=(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other) {
            return;
        }
        std::unique_lock lock1(m_, std::defer_lock);
        std::unique_lock lock2(other.m_, std::defer_lock);
        std::lock(lock1, lock2);
        std::swap(data_, other.data_);
    }
    // ...

private:
    std::vector<char> data_;
    mutable std::mutex m_;
};

BigBuf a;
BigBuf b;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < 100000; ++i) a.swap(b);
    });
    std::thread t2([]() {
        for (int i = 0; i < 100000; ++i) b.swap(a);
    });
    t1.join(); t2.join();
}
```

```
#include <mutex>
#include <thread>
#include <utility>
#include <vector>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() { return 16 * 1024 * 1024; }
    BigBuf() : data_(size()) {}
    BigBuf& operator=(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other) {
            return;
        }
        std::scoped_lock sl(m_, other.m_);
        std::swap(data_, other.data_);
    }
    // ...

private:
    std::vector<char> data_;
    mutable std::mutex m_;
};

BigBuf a;
BigBuf b;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < 100000; ++i) a.swap(b);
    });
    std::thread t2([]() {
        for (int i = 0; i < 100000; ++i) b.swap(a);
    });
    t1.join(); t2.join();
}
```

- `std::timed_mutex` 类提供互斥量，在获取互斥量时允许指定超时
- 如果在指定时间内无法获取互斥量，获取操作失败（即不锁定互斥量）并返回错误
- 添加 `try_lock_for` 和 `try_lock_until` 成员函数以尝试在超时前锁定互斥量

```
#include <vector>
#include <iostream>
#include <thread>
#include <mutex>
#include <chrono>

std::timed_mutex m;

void doWork() {
    for (int i = 0; i < 10000; ++i) {
        std::unique_lock lock(m, std::defer_lock);
        int count = 0;
        while (!lock.try_lock_for(
            std::chrono::microseconds(1))) {++count;}
        std::cout << count << '\n';
    }
}

int main() {
    std::vector<std::thread> workers;
    for (int i = 0; i < 16; ++i) {
        workers.emplace_back(doWork);
    }
    for (auto& t : workers) {t.join();}
}
```

- 递归互斥量是一种互斥量，线程可以同时拥有其多个锁。
- 互斥量最初由线程 A 锁定后，线程 A 可以获取该互斥量的额外锁（而无需释放已持有的锁）。
- 直到线程 A 释放其对互斥量的所有锁之前，该互斥量对其他线程不可用。
- 通常在锁定互斥量的代码必须调用其他锁定同一互斥量的代码时使用递归互斥量（以避免死锁）。
- 例如，获取互斥量并递归调用自身（导致互斥量被重新锁定）的函数需要使用递归互斥量。
- 递归互斥量的开销大于非递归互斥量。
- 使用递归互斥量的代码通常更难理解，因此更容易出错。
- 因此，如果可能，应避免使用递归互斥量。

- 由类 `std::recursive_mutex` 和 `std::recursive_timed_mutex` 提供递归互斥量
- `recursive_mutex` 类与 `std::mutex` 类类似，但允许重新锁定
- `recursive_timed_mutex` 类与 `std::timed_mutex` 类类似，但允许重新锁定
- 递归互斥量允许的锁定层级数量由实现定义

## 共享互斥量

- 共享互斥量（也称为多读者/单写者互斥量）是一种允许共享访问和独占访问的互斥量。
- 共享互斥量有两种锁类型：共享锁和独占锁。
- 独占锁：
  - 只有一个线程可以持有互斥量的独占锁。
  - 当线程持有互斥量的独占锁时，其他任何线程都不能持有该互斥量的任何类型的锁。
- 共享锁：
  - 任意数量的线程（在实现限制范围内）可以获取互斥量的共享锁。
  - 当任何线程持有互斥量的共享锁时，任何线程都不能获取该互斥量的独占锁。
- 共享互斥量通常用于保护很少更新但若有任何线程正在读取则无法安全更新的共享数据。
- 线程获取共享锁用于读取，从而允许多个读者。
- 线程获取独占锁用于写入，从而只允许一个写者且没有读者。
- 共享互斥量在授予锁时不必公平（例如，读者可能会导致写者饥饿）。

- `std::shared_mutex` 类提供共享互斥量功能
- *不可移动* 和 *不可复制*
- `lock` 成员函数获取互斥量的独占所有权（必要时阻塞）
- `unlock` 成员函数释放独占所有权
- `lock_shared` 成员函数获取互斥量的共享所有权（必要时阻塞）
- `unlock_shared` 成员函数释放共享所有权

## 构造、析构和赋值

| 名称 | 描述 |
| :--- | :--- |
| constructor | 构造互斥量 |
| destructor | 销毁互斥量 |
| operator= [deleted] | 不可移动或不可复制 |

## 独占锁定函数

| 名称 | 描述 |
| :--- | :--- |
| lock | 获取互斥量的独占所有权，如果不可用则阻塞 |
| try_lock | 尝试在不阻塞的情况下获取互斥量的独占所有权 |
| unlock | 释放互斥量的独占所有权 |





## 共享锁定函数

| 名称 | 描述 |
| :--- | :--- |
| lock_shared | 获取互斥量的共享所有权，如果不可用则阻塞 |
| try_lock_shared | 尝试获取互斥量的共享所有权，不阻塞 |
| unlock_shared | 释放互斥量的共享所有权 |

## 其他函数

| 名称 | 描述 |
| :--- | :--- |
| native_handle | 获取底层互斥量实体的句柄 |

## std::shared_lock 模板类

- std::shared_lock 是用于共享互斥量的 RAII 类

- 声明:

```
template <class T> class shared_lock;
```

- 模板参数 T 指定互斥量的类型（例如，std::shared_mutex 或 std::shared_timed_mutex）

- 接口与 std::unique_lock 类似，但使用共享锁定

- 构造函数可选择性地获取互斥量

- 在对象生命周期内可以多次获取和释放互斥量

- 如果持有互斥量，析构函数会释放它

- 所有操作都映射到共享锁定原语（例如，lock 映射到 lock_shared，unlock 映射到 unlock_shared）

- 对于共享互斥量的独占锁定，可以使用 std::unique_lock 和 std::lock_guard

## 示例: std::shared_mutex

```
1 #include <thread>
2 #include <mutex>
3 #include <iostream>
4 #include <vector>
5 #include <shared_mutex>
6 
7 std::mutex coutMutex;
8 int counter = 0;
9 std::shared_mutex counterMutex;
10 
11 void writer() {
12     for (int i = 0; i < 10; ++i) {
13     {
14         std::lock_guard lock(counterMutex);
15         ++counter;
16     }
17     std::this_thread::sleep_for(std::chrono::milliseconds(100));
18     }
19 }
20 
21 void reader() {
22     for (int i = 0; i < 100; ++i) {
23     int c;
24     {
25         std::shared_lock lock(counterMutex);
26         c = counter;
27     }
28     {
29         std::lock_guard lock(coutMutex);
30         std::cout << std::this_thread::get_id() << ' ' << c << '\n';
31     }
32     std::this_thread::sleep_for(std::chrono::milliseconds(10));
33     }
34 }
35 
36 int main() {
37     std::vector<std::thread> threads;
38     threads.emplace_back(writer);
39     for (int i = 0; i < 16; ++i) threads.emplace_back(reader);
40     for (auto& t : threads) t.join();
41 }
```

## std::shared_timed_mutex 类

- std::shared_timed_mutex 类提供共享互斥量

- shared_timed_mutex 接口与 shared_mutex 类似，但允许获取互斥量时设置超时

- 添加 try_lock_for 和 try_lock_until 成员函数，以尝试在超时前获取互斥量的独占所有权

- 添加 try_lock_shared_for 和 try_lock_shared_until 成员函数，以尝试在超时前获取互斥量的共享所有权

```
#include <thread>
#include <mutex>
#include <iostream>
#include <vector>
#include <shared_mutex>

std::mutex coutMutex;
int counter = 0;
std::shared_timed_mutex counterMutex;

void writer() {
    for (int i = 0; i < 10; ++i) {
        std::lock_guard lock(counterMutex);
        ++counter;
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
}

void reader() {
    for (int i = 0; i < 100; ++i) {
        int c;
        {
            std::shared_lock lock(counterMutex);
            c = counter;
        }
        {
            std::lock_guard lock(coutMutex);
            std::cout << std::this_thread::get_id() << ' ' << c << '\n';
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
}

int main() {
    std::vector<std::thread> threads;
    threads.emplace_back(writer);
    for (int i = 0; i < 16; ++i) threads.emplace_back(reader);
    for (auto& t : threads) t.join();
}
```

- 有时可能希望在多线程执行的代码中仅执行一次某个操作

- 可以通过使用 std::once_flag 类型配合 std::call_once 模板函数来实现

- std::once_flag 类表示用于跟踪操作是否已执行的标志

- std::call_once 的声明:

```
template <class Callable, class... Args>
void call_once(std::once_flag& flag, Callable&& f,
               Args&&... args);
```

- std::call_once 根据标志对象的值仅调用 f 一次

- f 的第一次调用保证在任何线程从 call_once 返回之前完成

- 对于动态生成对象的一次性初始化很有用

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <mutex>

std::once_flag flag;

void worker(int id) {
    std::call_once(flag, [id]() {
       // This code will be invoked only once.
       std::cout << "first: " << id << '\n';
    });
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 16; ++i) {
        threads.emplace_back(worker, i);
    }
    for (auto& t : threads) {
        t.join();
    }
}
```

## 示例: 一次性初始化

```
#include <vector>
#include <thread>
#include <mutex>
#include <cassert>
#include <memory>

std::unique_ptr<int> value;
std::once_flag initFlag;

void initValue() {value = std::make_unique<int>(42);}

const int& getValue() {
    std::call_once(initFlag, initValue);
    return *value.get();
}

void doWork() {
    const int& v = getValue();
    assert(v == 42);
    // ...
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < 4; ++i)
        {threads.emplace_back(doWork);}
    for (auto& t : threads) {t.join();}
}
```

- 静态局部对象的初始化是线程安全的

- 对象在控制首次通过其声明时进行初始化

- 初始化完成后，对象被视为已初始化

- 如果在对象正在初始化时，控制并发进入其声明，则并发执行将等待初始化完成

- 如下代码是线程安全的:

```cpp
const std::string& meaningOfLife() {
    static const std::string x("42");
    return x;
}
```

## 第 3.5.7 节

## 条件变量

- 在并发程序中，线程常常需要 *等待特定事件发生*（例如，I/O 已完成或数据可用）。

- 让线程 *反复检查* 事件是否发生可能 *效率低下*（即，可能浪费处理器资源）。

- 通常更好的做法是让线程阻塞，并在感兴趣的事件发生后才恢复执行。

- *条件变量* 是一种同步原语，允许线程 *通过阻塞等待*，直到特定条件发生。

- 条件变量对应于某个感兴趣的事件。

- 想要等待事件的线程，在条件变量上执行 *等待操作*。

- 想要通知一个或多个等待线程事件的线程，在条件变量上执行 *信号操作*。

- 然而，当被信号的线程恢复时，被信号的条件不一定为真（必须重新检查），因为另一个线程可能导致条件发生变化。

## std::condition_variable 类

- `std::condition_variable` 类提供条件变量

- *不可移动* 且 *不可复制*

- `wait`、`wait_for` 和 `wait_until` 成员函数用于等待条件

- `notify_one` 和 `notify_all` 用于向等待的线程发送条件信号

- 从等待中唤醒时必须重新检查条件，因为：

- 允许虚假唤醒

- 在线程被信号与其唤醒并锁定互斥量之间，另一个线程可能导致条件发生变化

- `notify_one`、`notify_all`、`wait`、`wait_for` 和 `wait_until` 允许并发调用

- `wait`、`wait_for` 和 `wait_until` 各自会原子性地释放互斥量并阻塞

- `notify_one` 和 `notify_all` 是原子性的

## 成员类型

| 名称 | 描述 |
| --- | --- |
| `native_handle_type` | 底层条件变量实体的系统相关句柄类型 |

## 构造、析构和赋值

| 名称 | 描述 |
| --- | --- |
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| `operator= [deleted]` | 不可移动或不可复制 |





## 通知和等待成员函数

| Name | Description |
| :--- | :--- |
| notify_one | 通知一个等待线程 |
| notify_all | 通知所有等待线程 |
| wait | 阻塞当前线程直到被通知 |
| wait_for | 阻塞当前线程直到被通知或指定时长过去 |
| wait_until | 阻塞当前线程直到被通知或指定时间点到达 |

## 原生句柄成员函数

| Name | Description |
| :--- | :--- |
| native_handle | 获取与条件变量关联的原生句柄 |

```cpp
1 #include <iostream>
2 #include <vector>
3 #include <thread>
4 #include <mutex>
5 #include <condition_variable>
6 
7 class IntStack {
8 public:
9 IntStack() {};
10 IntStack(const IntStack&) = delete;
11 IntStack& operator=(const IntStack&) = delete;
12 int pop() {
13 std::unique_lock lock(m_);
14 c_.wait(lock, [this]() { return !v_.empty() });
15 int x = v_.back();
16 v_.pop_back();
17 return x;
18 }
19 void push(int x) {
20 std::lock_guard lock(m_);
21 v_.push_back(x);
22 c_.notify_one();
23 }
24 private:
25 std::vector<int> v_;
26 mutable std::mutex m_;
27 mutable std::condition_variable c_; // not empty
28 };
29 
30 constexpr int numIters = 1000;
31 IntStack s;
32 
33 int main() {
34 std::thread t1([]() {
35 for (int i = 0; i < numIters; ++i) s.push(2 * i + 1);
36 });
37 std::thread t2([]() {
38 for (int i = 0; i < numIters; ++i) std::cout << s.pop() << '\n';
39 });
40 t1.join(); t2.join();
41 }
```

## std::condition_variable_any 类

- 使用 std::condition_variable 类时，等待操作必须使用 std::unique_lock<std::mutex> 类
- std::condition_variable_any 类允许使用任何互斥量类型（满足某些基本要求）
- std::condition_variable_any 类的接口与 std::condition_variable 类相似
- 优先使用 condition_variable 而非 condition_variable_any，因为前者可能更高效

## 第 3.5.8 节

## Promise 和 Future

- promise 和 future 共同构成 *一次性* 通信通道，用于将计算结果（即值或异常）从一个线程传递给同一线程或另一个线程
- **promise**：与待产生的承诺结果（即值或异常）关联的对象
- **future**：通过该对象稍后可获取承诺结果
- **共享状态**：保存承诺结果以供通过 future 对象访问（由 promise 对象和相应的 future 对象共享）
- 结果生产者使用 promise 对象将结果存储在共享状态中
- 结果消费者使用 future 对象（与 promise 对应）从共享状态中检索结果

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1023_0.png)

- promise 和 future 在单线程和多线程程序中都有用
- 在单线程程序中，可能用于将异常传播到程序的另一部分
- 在多线程程序中，常常需要异步执行一些计算，然后在结果就绪时稍后获取结果
- 需要在生产和消费结果的线程之间进行同步
- 消费结果的线程必须等待直到结果可用
- 访问线程间共享的结果时必须避免数据竞争
- 这种同步可以通过 promise 和 future 实现

- `std::promise` 提供对 promise-future 共享状态的访问以写入结果
- 声明：
  ```
  template <class T> class promise;
  ```
- T 是与 promise 关联的结果类型（可以是 `void`）
- 可移动但 *不可复制*
- set_value 成员函数将结果设置为特定值
- set_exception 成员函数将结果设置为异常
- 结果只能设置 *一次*
- get_future 成员函数获取与 promise 关联的 future
- get_future 只能调用 *一次*
- 如果在设置关联结果之前销毁 promise 对象，则尝试从相应的 `future` 对象检索结果时会抛出 `std::future_error` 异常

## 构造、析构和赋值

| Name | Description |
| :--- | :--- |
| constructor | 构造对象 |
| destructor | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| Name | Description |
| :--- | :--- |
| `swap` | 交换两个 promise 对象 |
| `get_future` | 获取与承诺结果关联的 future |
| `set_value` | 将结果设置为指定值 |
| `set_value_at_thread_exit` | 将结果设置为指定值，仅在线程退出时传递通知 |
| `set_exception` | 将结果设置为指定异常 |
| `set_exception_at_thread_exit` | 将结果设置为指定异常，仅在线程退出时传递通知 |

- std::future 提供对 promise-future 共享状态的访问以读取结果
- 声明：
  ```
  template <class T> class future;
  ```
- T 是与 future 关联的结果类型（可以是 void）
- 可移动但不可复制
- get 成员函数检索结果，如果结果尚未可用则阻塞
- get 只能调用一次
- wait 成员函数等待结果可用，而不实际检索结果

## 构造、析构和赋值

| Name | Description |
|---|---|
| constructor | 构造对象 |
| destructor | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| Name | Description |
|---|---|
| share | 将共享状态转移到 shared_future 对象 |
| get | 获取结果 |
| valid | 检查 future 对象是否引用共享状态 |
| wait | 等待结果可用 |
| wait_for | 等待结果可用或时长过期 |
| wait_until | 等待结果可用或时间点到达 |

## 示例：Promise 和 Future（不使用 std::async）

```cpp
#include <future>
#include <thread>
#include <iostream>
#include <utility>

double computeValue() {
    return 42.0;
}

void produce(std::promise<double> p) {
    // write result to promise
    p.set_value(computeValue());
}

int main() {
    std::promise<double> p;
    auto f = p.get_future(); // save future before move
    std::thread producer(produce, std::move(p));
    std::cout << f.get() << '\n';
    producer.join();
}
```

## std::shared_future 模板类

- std::shared_future 与 future 类似，区别在于对象可以被复制
- 可以通过使用 future 类的 share 成员函数将 future 对象的内容转移到 shared_future 对象来获得 shared_future 对象
- shared_future 是可复制的（与 future 不同）
- 允许多个线程等待相同结果（与 shared_future 对象关联）
- get 成员可以被多次调用

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <future>

void consume(std::shared_future<int> f) {
    std::cout << f.get() << '\n';
}

int main() {
    std::promise<int> p;
    std::shared_future f = p.get_future().share();
    std::vector<std::thread> consumers;
    for (int i = 0; i < 16; ++i) {
        consumers.emplace_back(consume, f);
    }

    p.set_value(42);

    for (auto& i : consumers) {
        i.join();
    }
}
```

## std::async 模板函数

- std::async 模板函数用于异步启动可调用实体（例如函数或仿函数）
- 声明（使用默认启动策略）：
  ```
  template <class Func, class... Args>
  future<typename result_of<typename decay<Func>::type(Args...)>::type>
  async(Func& f, Args&... args);
  ```
- 声明（带启动策略参数）：
  ```
  template <class Func, class... Args>
  future<typename result_of<typename decay<Func>::type(Args...)>::type>
  async(launch policy, Func& f, Args&... args);
  ```
- 通过位掩码 std::launch 支持多种启动策略
- 如果设置了 async 位，则在新线程上执行
- 如果设置了 deferred 位，则在需要结果时在调用线程上执行
- 如果设置了多个位，实现可以自由在它们之间选择
- 在异步执行情况下，本质上创建 promise 以保存结果并返回关联的 future；启动线程执行函数/仿函数，并在函数/仿函数返回时设置 promise





- 由 async 函数创建的 future（即 future 和 shared_future）对象的行为与通过其他方式创建的 future 对象略有不同

- 对于由 async 函数创建的 future 对象：如果该 future 对象是引用其共享状态的*最后*一个 future 对象，则 future 对象的析构函数将*阻塞*，直到与 future 对象关联的结果就绪

```cpp
#include <future>
#include <iostream>

double computeValue() {
    return 42.0;
}

int main() {
    // invoke computeValue function asynchronously in
    // separate thread
    auto f = std::async(std::launch::async, computeValue);
    std::cout << f.get() << '\n';
}
```

```cpp
#include <iostream>
#include <vector>
#include <cmath>
#include <future>
#include <stdexcept>

double squareRoot(double x) {
    if (x < 0.0) {
        throw std::domain_error(
            "square root of negative number");
    }

    return std::sqrt(x);
}

int main() {
    std::vector<double> values{1.0, 2.0, -1.0};
    std::vector<std::future<double>> results;
    for (auto x : values) {
        results.push_back(std::async(squareRoot, x));
    }

    for (auto& x : results) {
        try {
            std::cout << x.get() << '\n';
        } catch (const std::domain_error&) {
            std::cout << "error\n";
        }
    }
}
```

std::packaged_task 模板类为可调用实体（例如，函数或仿函数）提供包装器，使其返回值可通过 future 获取

声明：

```
template <class R, class... Args>
class packaged_task<R(Args...)>;
```

模板参数 R 和 Args 指定可调用实体的返回类型和参数

与 std::function 类似，但包装函数的返回值可通过 future 获取

packaged task 常用作线程函数

可移动但*不可复制*

get_future 成员获取与 packaged task 关联的 future

get_future 只能调用*一次*

### 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

### 其他函数

| 名称 | 描述 |
|---|---|
| valid | 检查任务对象当前是否与共享状态关联 |
| swap | 交换两个任务对象 |
| get_future | 获取与承诺结果关联的 future |
| operator() | 调用函数 |
| make_ready_at_thread_exit | 调用函数，确保结果仅在当前线程退出时才就绪 |
| reset | 重置共享状态，放弃任何先前存储的结果 |

```cpp
#include <iostream>
#include <thread>
#include <future>
#include <utility>
#include <chrono>

int getMeaningOfLife() {
    // Let the suspense build before providing the answer.
    std::this_thread::sleep_for(std::chrono::milliseconds(
        1000));
    // Return the answer.
    return 42;
}

int main() {
    std::packaged_task<int()> pt(getMeaningOfLife);
    // Save the future.
    auto f = pt.get_future();
    // Start a thread running the task and detach the thread.
    std::thread t(std::move(pt));
    t.detach();
    // Get the result via the future.
    int result = f.get();
    std::cout << "The meaning of life is " << result << '\n';
}
```

```cpp
#include <iostream>
#include <cmath>
#include <thread>
#include <future>

double power(double x, double y) {
    return std::pow(x, y);
}

int main() {
    // invoke task in main thread
    std::packaged_task<double(double, double)> task(power);
    task(0.5, 2.0);
    std::cout << task.get_future().get() << '\n';
    // reset shared state
    task.reset();
    // invoke task in new thread
    auto f = task.get_future();
    std::thread t(std::move(task), 2.0, 0.5);
    t.detach();
    std::cout << f.get() << '\n';
}
```

## 第 3.5.9 节

### 原子操作

- 为了避免在线程间共享数据时发生数据竞争，通常需要采用*同步*（例如，通过使用互斥量）。

- 原子类型是提供对数据同步访问的另一种机制。

- 不可分割的操作称为*原子*操作（即，任何其他操作的任何部分都不能与原子操作的任何部分交错）。

- 大多数处理器通过特殊机器指令支持原子内存操作。

- 原子内存操作不会导致撕裂读或撕裂写。

- 标准库提供了以下类型以支持原子内存操作：
  - `std::atomic_flag`
  - `std::atomic`

- 这些类型为访问底层硬件的原子内存操作提供了统一接口。

- 原子类型提供以下方面的保证：
  1. 原子性；以及
  2. 顺序。

- 顺序保证指定内存操作对线程可见的方式。

- 原子类型支持多种内存顺序方案。

- 默认内存顺序为顺序一致（`std::memory_order_seq_cst`）。

- 初始时，仅考虑此默认值。

`std::atomic_flag` 提供具有基本原子操作的标志

标志可以处于两种状态之一：设置（即 true）或清除（即 false）

标志的两个操作：

测试并设置：将状态设置为 true 并查询先前状态

清除：将状态设置为 false

默认构造函数将标志初始化为*未指定*状态

*不可移动*且*不可复制*

实现定义的宏 `ATOMIC_FLAG_INIT` 可用于在（静态或自动）初始化中将标志设置为清除状态，语句形式为 "std::atomic_flag f = ATOMIC_FLAG_INIT;"

保证*无锁*

旨在作为更高级别同步原语（例如自旋锁互斥量）的构建块

### 成员函数

| 成员名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| clear | 原子地将标志设置为 false |
| test_and_set | 原子地将标志设置为 true 并获取其先前值 |

### 示例：次优自旋锁互斥量

```cpp
#include <iostream>
#include <thread>
#include <atomic>
#include <mutex>

class SpinLockMutex {
public:
    SpinLockMutex() {f_.clear();}
    void lock() {while (f_.test_and_set()) {}}
    void unlock() {f_.clear();}
private:
    std::atomic_flag f_; // true if thread holds mutex
};

SpinLockMutex m;
unsigned long long counter = 0;

void doWork() {
    for (unsigned long long i = 0; i < 100000ULL; ++i)
        {std::lock_guard lock(m); ++counter;}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

默认内存顺序是次优的（稍后将重新讨论）

### 示例：一次性等待

```cpp
#include <iostream>
#include <atomic>
#include <thread>
#include <chrono>

// notReady flag initially not set
std::atomic_flag notReady = ATOMIC_FLAG_INIT;
int result = 0;

int main() {
    notReady.test_and_set(); // indicate result not ready
    std::thread producer([]() {
        std::this_thread::sleep_for(std::chrono::seconds(1));
        result = -42;
        notReady.clear(); // indicate result ready
    });
    std::thread consumer([]() {
        // loop until result ready
        while (notReady.test_and_set()) {}
        std::cout << result << '\n';
    });
    producer.join();
    consumer.join();
}
```

这*不是* atomic_flag 的特别好的用法。

### std::atomic 模板类

- std::atomic 类为类型提供原子操作

- 声明：

```
template <class T> struct atomic;
```

- 为类型 T 的对象提供原子操作

- 对整型和指针类型有偏特化

- 对所有基本类型有全特化

- 为了将类类型用作 T，T 必须是平凡可复制的且按位可相等比较的

- 不要求无锁

- 在大多数流行平台上，当 T 为内置类型时 atomic 是无锁的

- 不可移动构造且不可复制构造

- 可赋值，但赋值运算符返回值而非引用

- 大多数操作都有内存顺序参数

- 默认内存顺序为 SC（std::memory_order_seq_cst）





## 基本

| 成员名称 | 描述 |
| :--- | :--- |
| constructor | 构造对象 |
| operator= | 将值原子地存储到原子对象中 |
| is_lock_free | 检查原子对象是否无锁 |
| store | 用给定值原子地替换原子对象的值 |
| load | 原子地读取原子对象的值 |
| operator T | 获取 load 的结果 |
| exchange | 用给定值原子地替换原子对象的值并获取先前的值 |
| compare_exchange_weak | 类似于 exchange_strong，但可能会虚假失败 |
| compare_exchange_strong | 原子地将原子对象的值与给定值进行比较，若相等则执行交换，否则执行 load |

## 获取

| 成员名称 | 描述 |
| --- | :--- |
| `fetch_add` | 将给定值原子地加到原子对象中存储的值上，并获取先前持有的值 |
| `fetch_sub` | 从原子对象中存储的值原子地减去给定值，并获取先前持有的值 |
| `fetch_and` | 用原子对象的值与给定值的按位 AND 原子地替换原子对象的值，并获取先前持有的值 |
| `fetch_or` | 用原子对象的值与给定值的按位 OR 原子地替换原子对象的值，并获取先前持有的值 |
| `fetch_xor` | 用原子对象的值与给定值的按位 XOR 原子地替换原子对象的值，并获取先前持有的值 |

## 递增和递减

| 成员名称 | 描述 |
| :--- | :--- |
| `operator++` | 将原子对象的值原子地加 1 并获取递增后的值 |
| `operator++(int)` | 将原子对象的值原子地加 1 并获取递增前的值 |
| `operator--` | 将原子对象的值原子地减 1 并获取递减后的值 |
| `operator--(int)` | 将原子对象的值原子地减 1 并获取递减后的值 |

## 复合赋值

| 成员名称 | 描述 |
| :--- | :--- |
| `operator+=` | 将给定值原子地加到原子对象中存储的值上 |
| `operator-=` | 从原子对象中存储的值原子地减去给定值 |
| `operator&=` | 将给定值与原子对象中存储的值原子地执行按位 AND |
| `operator|=` | 将给定值与原子对象中存储的值原子地执行按位 OR |
| `operator^=` | 将给定值与原子对象中存储的值原子地执行按位 XOR |

## 常量

| 成员名称 | 描述 |
| :--- | :--- |
| `is_always_lock_free` | 指示类型是否始终无锁 |

## 示例：原子计数器

```
#include <iostream>
#include <vector>
#include <thread>
#include <atomic>

class AtomicCounter {
public:
    AtomicCounter() : c_(0) {}
    int operator++() {return ++c_;}
    int get() const {return c_.load();}
private:
    std::atomic<int> c_;
};

AtomicCounter counter;

void doWork() {
    for (int i = 0; i < 10000; ++i) {++counter;}
}

int main() {
    std::vector<std::thread> v;
    for (int i = 0; i < 10; ++i)
        {v.emplace_back(doWork);}
    for (auto& t : v) {t.join();}
    std::cout << counter.get() << '\n';
}
```

## 示例：带比较和交换的原子递增

```
#include <atomic>

template <class T>
void atomicIncrement(std::atomic<T>& x) {
    T curValue = x;
    while (!x.compare_exchange_weak(curValue,
        curValue + 1)) {}
}
```

```cpp
#include <iostream>
#include <vector>
#include <atomic>
#include <thread>

constexpr int numThreads = 10;
std::atomic ready(false);
std::atomic done(false);
std::atomic startCount(0);

void doCounting(int id) {
    ++startCount;
    while (!ready) {}
    for (volatile int i = 0; i < 20000; i++) {}
    bool expected = false;
    if (done.compare_exchange_strong(expected, true))
        {std::cout << "winner: " << id << '\n';}
}

int main() {
    std::vector<std::thread> threads;
    for (int i = 0; i < numThreads; ++i)
        {threads.emplace_back(doCounting, i);}
    while (startCount != numThreads) {}
    ready = true;
    for (auto& t : threads) {t.join();}
}
```

- `volatile` 限定符对多线程编程无用
- `volatile` 限定符*不保证原子性*
- 可以创建 `volatile` 限定类型的对象，其大小足够大，以至于当前处理器无法原子地访问该对象
- 某些平台可能碰巧保证对（适当对齐的）`int` 对象的内存操作是原子的，但在此类情况下，*即使没有 `volatile` 限定符*，这通常也是成立的
- `volatile` 限定符*未充分解决内存一致性问题*
- `volatile` 限定符不意味着使用内存屏障或其他实现内存一致性所需的机制
- 优化器和硬件可能会重排序（非 `volatile` 对象上的）操作，这些操作跨越了对 `volatile` 对象的操作

## 第 3.5.10 节

## 原子操作与内存模型

- 要能够推理程序的行为，我们必须知道：
  - 程序操作执行的*顺序*；以及
  - 每个操作的效果何时对程序中其他操作*可见*，这些操作可能在不同线程中执行。

- 在单线程程序中，操作的顺序以及操作效果何时变得可见相当直观。

- 在多线程程序中，此问题变得*复杂得多*。

- 接下来，我们将更仔细地审查上述问题（这基本上与内存模型相关）。

- 对于在*同一或不同*线程中执行的两个操作 A 和 B，如果 A 的效果在 B 执行之前就对执行 B 的线程*可见*，则称 A **先行发生** B。

- 先行发生关系*不等同于*“在时间上发生得更早”。

- 如果操作 A 在时间上早于操作 B 发生，这并不意味着 A 的效果必须在 B 执行之前对执行 B 的线程*可见*，这是由于缓存、存储缓冲区等的影响，*延迟*了结果的可见性。

- 在时间上发生得更早只是先行发生关系存在的必要条件，但不是充分条件。

- 先行发生关系*不一定具有传递性*。

- 在没有所谓的“依赖顺序先行”关系（将在后面讨论，出现频率相对较低）的情况下，先行发生关系具有*传递性*（即，如果 A 先行发生 B，且 B 先行发生 C，则 A 先行发生 C）。

考虑下面所示的多线程程序（包含两个线程），其中 x 和 y 是整数变量，初始值均为零。

| 线程 1 代码 | 线程 2 代码 |
|---|---|
| x = 1; // A | y = x; // B |

假设运行时平台使得对 x 的内存操作是原子的，因此程序是无数据竞争的。

考虑当程序按下面所示的特定时序执行时会发生什么，其中操作 A 在时间上早于操作 B 发生。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1060_0.png)

操作 B 中读取的 x 的值不一定是 1。

## 排序先于关系

- 给定在同一线程中执行的两个操作 A 和 B，如果 A 在程序顺序（即源代码顺序）中位于 B 之前，则称 A 排序先于 B。

- 排序先于关系具有传递性（即，如果 A 排序先于 B，且 B 排序先于 C，则 A 排序先于 C）。

- 示例：在下面的代码中，语句 A 排序先于语句 B；B 排序先于语句 C；并且，根据传递性，A 排序先于 C。

```
x = 1; // A
y = 2; // B
z = x + 1; // C
```

- 示例：

- 考虑下面这行代码，它按顺序执行以下操作：1) 乘法，2) 加法，3) 赋值。

```
y = a * x + b; // (y = ((a * x) + b);
```

- 乘法排序先于加法。

- 加法排序先于赋值。

- 因此，根据传递性，乘法排序先于赋值。





- 对于同一线程中的两个操作 A 和 B，如果 A 在 B 之前排序，则 A 先行-发生于 B。

- 换句话说，程序顺序为单个线程内的操作建立先行-发生关系。

- sequenced-before 关系本质上是一种线程内先行-发生关系。（注意，“intra”表示“在……内部”。）

- 示例：在下面的代码中，语句 A 在语句 B 之前排序。因此，A 先行-发生于 B。同样，B 先行-发生于语句 C，A 先行-发生于 C。

```
x = 1;   // A
y = 2;   // B
z = x + 1; // C
```

## 线程间先行-发生关系

- 确定不同线程中操作之间是否存在先行-发生关系，比同一线程的情况要复杂一些。

- 线程间先行-发生关系为不同线程中的操作建立先行-发生关系。

- 对于不同线程中的两个操作 A 和 B，如果 A 在线程间先行-发生于 B，则 A 先行-发生于 B。

- 线程间先行-发生关系具有传递性（即，如果 A 在线程间先行-发生于 B 且 B 在线程间先行-发生于 C，则 A 在线程间先行-发生于 C）。

- 建立线程间先行-发生关系需要某种形式的同步。

- 这种同步可能采用的各种形式将在后续幻灯片中介绍。

- 对于同一线程或不同线程中的两个操作 A 和 B，如果满足以下条件，则 A 先行-发生于 B：
  1. A 和 B 在*同一*线程中，且 A 在 B 之前排序（即线程内先行-发生于 B）；或
  2. A 和 B 在*不同*线程中，且 A 在线程间先行-发生于 B。

- 换句话说，如果 A 在线程内先行-发生于 B 或在线程间先行-发生于 B，则 A 先行-发生于 B。

- 线程内先行-发生（即 sequenced-before）关系具有*传递性*。

- 线程间先行-发生关系具有*传递性*。

- 先行-发生关系*大多数情况下具有传递性，但并非总是如此*。

- 先行-发生关系很重要，因为它告诉我们一个操作的结果*是否可以被*执行另一个操作的线程*看到*。

多种关系可以暗示线程间先行-发生关系，其中之一是 synchronizes-with 关系。

对于*不同*线程中的两个操作 A 和 B，如果 A **与 B 同步**，则 A *在线程间先行-发生于* B。

## 示例：

请考虑下面所示的双线程程序，其中共享变量 x 的类型为 **int**，且 x 初始为零。

```
Thread 1 Code
1 x = 1;
2 // A (call of foo)
3 foo();
```

```
Thread 2 Code
1 bar();
2 // B (return from bar)
3 assert(x == 1);
```

假设已知函数 foo 的调用与函数 bar 的返回*同步*，这意味着 A 与 B 同步。

由于 A 与 B 同步，A 必须在线程间先行-发生于 B，这意味着 *A 先行-发生于 B*。

因此，线程 2 中的断言*永远不会失败*。

- **线程创建。** `thread` 对象 $T$ 的构造函数完成与 $T$ 的线程函数调用开始同步。

- **线程连接。** `thread` 对象 $T$ 的线程函数执行完成与对 $T$ 的 `join` 操作（的返回）同步。

- **互斥锁解锁/锁定。** 互斥锁 $M$ 上所有先前的 `unlock` 操作与对 $M$ 的 `lock` 操作（的返回）同步。

- **原子。** 变量 x 上适当标记的原子写操作 $W$ 与读取 $W$ 所存储值的变量 x 上适当标记的原子读操作同步（“适当标记”的含义将在后面讨论）。

## Synchronizes-With 关系：线程创建和连接

```
#include <thread>
#include <cassert>

int x = 0;

void doWork() {
// A1 (start of thread execution)
assert(x == 1); // OK: M1 synchronizes with A1
x = 2;
// A2 (end of thread execution)
}

int main() {
x = 1;
std::thread t(doWork); // M1 (completion of constructor)
t.join(); // M2 (return from join)
assert(x == 2); // OK: A2 synchronizes with M2
}
```

- 由于线程构造（M1）与线程函数执行开始（A1）同步，M1 在 A1 之前发生，这意味着 doWork 中的断言不会失败

- 由于线程函数执行完成（A2）与 join 操作（M2）同步，A2 在 M2 之前发生，这意味着 main 中的断言不会失败

## 共享数据

```
std::mutex m;
int x = 0;
int y = 0;
```

### 线程 1 代码

```
m.lock();
x = 1;
m.unlock ();
```

### 线程 2 代码

```
m.lock ();
y = x;
m.unlock ();
```

### 执行

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1068_0.png)

由于 unlock 与 lock 同步，A 在 B 之前发生；因此，对于所示时序，B 必须看到 x 为 1

## 内存顺序

- 大多数原子类型的操作允许指定内存顺序。

- 示例：

```cpp
std::atomic<int> x = 0;
x.store(42, std::memory_order_seq_cst);
int y = x.load(std::memory_order_seq_cst);
```

- 支持以下内存顺序：
  - 顺序一致 (std::memory_order_seq_cst)
  - 获取-释放 (std::memory_order_acq_rel)
  - 获取 (std::memory_order_acquire)
  - 释放 (std::memory_order_release)
  - 消耗 (std::memory_order_consume)
  - 松弛 (std::memory_order_relaxed)

- 读操作可以使用以下顺序：
  - 顺序一致、获取、消耗和松弛。

- 写操作可以使用以下顺序：
  - 顺序一致、释放和松弛。

- 读-修改-写操作可以使用：
  - 读和写操作允许的所有顺序；以及
  - 获取-释放。

- 虽然可以为原子类型的操作采用多种内存顺序，但这些顺序支持四种基本模型：
  1. 顺序一致，
  2. 获取-释放，
  3. 消耗-释放，以及
  4. 松弛。

- 这些模型在以下方面提供的保证有所不同：
  - 对所有原子对象的所有写入是否同时对所有线程可见（即，对所有原子对象的所有写入的全序）；以及
  - 不同线程中对原子对象的操作是否可以建立同步关系（即 synchronizes-with 或 dependency-ordered-before [稍后讨论] 关系）。

- 从最强（即提供最多保证）到最弱（即提供最少保证）的模型依次为：
  1. 顺序一致，
  2. 获取-释放，
  3. 消耗-释放，以及
  4. 松弛。

- 这些模型是*分层*的，因为每个模型至少提供与其较弱对应物相同的所有保证。

- 当我们从较强模型过渡到较弱模型时，会丢失更多保证。

- 较强模型可能需要硬件进行额外同步，这可能会*降低性能*。

- 较弱模型*可能无法提供*代码正确运行所需的*足够保证*。

- 使用无法为正确代码行为提供足够保证的模型将导致*错误*。

- 此外，随着模型变弱，推理代码行为变得更加困难，导致*难以理解的代码*以及*(通常非常微妙的)错误可能性增加*。

- 对特定原子对象 M（在其生命周期内）的所有写入都发生在某种特定的全序中，称为其修改顺序。

- 每个原子对象都有自己明确定义的修改顺序。

- 对于特定原子对象 M，程序中的所有线程都保证以与其修改顺序一致的方式看到 M 的变化。

- 本质上，此保证确保，一旦给定线程看到原子对象的某个特定值，该线程随后的读取就无法检索该对象的较早值。

- 如果不提供此类保证，内存模型将太弱，无法实际使用。

- 修改顺序主要是一种概念工具，用于描述内存模型行为。

- 在实践中，线程不太可能实际观察到对象修改顺序中的每个变化。





- 对于每个原子对象 M，每个线程在对象的修改顺序中都有自己的当前位置。
- 线程在特定原子对象的修改顺序中的当前位置，对所有线程不必相同。
- 线程 T 对原子对象 M 进行读取，*可选地*将 T 的当前位置移动到 M 修改顺序中的较后位置，然后返回当前位置的值。
- 线程 T 对原子对象 M 进行写入，将要写入的值追加到 M 的修改顺序中，并更新 T 在 M 的修改顺序中的当前位置，使其对应于写入的值。
- 对原子对象 M 执行读-改-写操作 A，读取 M 修改顺序中的*最后*一个值，对读取的值进行适当修改，将结果值追加到 M 的修改顺序中，并更新 T 在 M 的修改顺序中的当前位置，使其对应于写入的值。

- 考虑一个原子对象 *M*，其修改序列为：
  - 0, 1, 2, 3, 4, 5, 6, 7, 8.

- 例如，线程可以合法地看到 *M* 经历以下任意一组更新序列：
  - 0, 4, 8
  - 8
  - 2, 7
  - 0, 1, 2, 5, 7, 8
  - 0, 1, 2, 3, 4, 5, 6, 7, 8

- 例如，线程保证*永远*不会看到 *M* 经历以下任意一组更新序列，因为所有这些序列都与 *M* 的修改顺序*不一致*：
  - 1, 0
  - 1, 2, 1
  - 42
  - 0, 1, 2, 3, 4, 5, 6, 7, 6, 8

## 不同原子对象变更的相对顺序

- 虽然每个原子对象都有其自身明确定义的修改顺序，但不一定能将各个对象的修改顺序组合成一个针对所有原子对象的单一全序。

- 实际上，之所以如此，是因为存储缓冲区、缓存等引入的结果可见性延迟。

- 如果不能保证所有原子对象写入的单一全序，这意味着不同原子对象变更的相对顺序，对不同线程不必呈现相同。

- 确保所有原子对象上存在单一全序，将需要大量额外的处理器同步，这会显著降低性能。

- 因此，并非在所有情况下都需要做出此保证，其理念是：只有在正确代码行为需要时才要求此保证。

### 修改顺序再探讨

- 考虑一个包含两个线程和两个共享整型原子对象 x 和 y 的程序，每个对象的修改顺序均为：0, 1。

- 假设不强制要求保证对*所有*原子对象写入存在单一全序。

- 线程 1 可以以以下方式看到 x 和 y 的变化，这与其声明的修改顺序一致：

| 变量 | 线程看到的值的更新 |
| :--- | :--- |
| x | 0 ......... 1 .................... |
| y | 0 ..................... 1 ......... |

- 线程 2 可以以以下方式看到 x 和 y 的变化，这与其声明的修改顺序一致：

| 变量 | 线程看到的值的更新 |
| :--- | :--- |
| x | 0 ..................... 1 ......... |
| y | 0 ......... 1 .................... |

- 请注意，线程 1 和线程 2 看到 x 和 y 变化的相对顺序并不相同（即，线程 1 看到 x 在 y 之前变化，而线程 2 看到 y 在 x 之前变化）。

### 顺序一致性模型

- 顺序一致性模型简单地对应于语言的默认内存模型，即 SC-DRF。（由于原子对象上不会发生数据竞争，SC-DRF 对于此类对象退化为 SC。）

- 对于顺序一致性模型，所有内存操作（即读取、写入和读-改-写）都必须使用顺序一致性内存顺序（`std::memory_order_seq_cst`）。

- 对*所有*原子对象的所有顺序一致性写入，保证存在*全序*。

- 对原子对象的所有顺序一致性写入，必须对所有线程*同时*变得*可见*。

- 一个线程中对原子对象 M 的顺序一致性写入操作 W，*与另一个线程中读取 W 写入值的对 M 的顺序一致性操作同步*。

- 该模型允许对代码行为进行相对*容易推理*。

## 示例：顺序一致性模型

- **共享数据：** x 和 y 的类型为 `std::atomic<int>`，且初始值均为零

- **线程 1 代码（写入 x）：** `x.store(1, std::memory_order_seq_cst);`

- **线程 2 代码（写入 y）：** `y.store(1, std::memory_order_seq_cst);`

- **线程 3 代码（先读 x 后读 y）：**
  `int x1 = x.load(std::memory_order_seq_cst);`
  `int y1 = y.load(std::memory_order_seq_cst);`

- **线程 4 代码（先读 y 后读 x）：**
  `int y2 = y.load(std::memory_order_seq_cst);`
  `int x2 = x.load(std::memory_order_seq_cst);`

- 内存顺序保证对所有原子对象的所有写入存在全序

- 因此，线程 3 和线程 4 必须就 x 和 y 被修改的顺序达成一致

- 不可能在线程 3 中看到 x1 == 1 且 y1 == 0（暗示 x 在 y 之前被修改），同时在线程 4 中看到 x2 == 0 且 y2 == 1（暗示 y 在 x 之前被修改）

## 示例：顺序一致性模型

```
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<int> x, y, c;

void w_x() { x.store(1, std::memory_order_seq_cst); }
void w_y() { y.store(1, std::memory_order_seq_cst); }

void r_xy() {
    while (!x.load(std::memory_order_seq_cst)) {}
    if (y.load(std::memory_order_seq_cst)) {++c;}
}

void r_yx() {
    while (!y.load(std::memory_order_seq_cst)) {}
    if (x.load(std::memory_order_seq_cst)) {++c;}
}

int main() {
    x = 0; y = 0; c = 0;
    std::thread t1(w_x), t2(w_y), t3(r_xy), t4(r_yx);
    t1.join(); t2.join(); t3.join(); t4.join();
    assert(c != 0); // assertion cannot fail
}
```

断言不会失败：当 r_xy 中的 while 循环终止时，所有线程都必须看到 x 为非零；当 r_yx 中的 while 循环终止时，所有线程都必须看到 y 为非零；至少其中之一必须在 r_xy 和 r_yx 中的 if 语句执行之前发生

## 获取-释放模型

- 对于获取-释放模型，内存顺序的选择如下：
  - 读取操作使用获取顺序（std::memory_order_acquire）
  - 写入操作使用释放顺序（std::memory_order_release）
  - 读-改-写操作使用读取和写入操作允许的顺序之一，或使用获取-释放顺序（std::memory_order_acq_rel），这将导致读取获取和写入释放。

- 不存在对所有原子对象的全序（与顺序一致性模型不同）。

- 因此，线程不一定需要就不同原子对象被修改的相对顺序达成一致。

- 原子对象 M 上的写入-释放操作 W 与读取 W 写入值（或由 W 牵头的释放序列写入的值）的对 M 的读取-获取操作同步。

- 获取-释放模型适用于涉及线程对间同步的情况，例如与互斥锁一起使用。

- 使用获取-释放模型，通常仍然可以在不过多困难的情况下对代码行为进行推理。

- 共享数据：x 和 y 的类型为 `std::atomic<int>`，且初始值均为零

- 线程 1 代码（写入 x）：`x.store(1, std::memory_order_release);`

- 线程 2 代码（写入 y）：`y.store(1, std::memory_order_release);`

- 线程 3 代码（先读 x 后读 y）：
  `int x1 = x.load(std::memory_order_acquire);`
  `int y1 = y.load(std::memory_order_acquire);`

- 线程 4 代码（先读 y 后读 x）：
  `int y2 = y.load(std::memory_order_acquire);`
  `int x2 = x.load(std::memory_order_acquire);`

- x 和 y 的存储操作之间不存在顺序关系

- 因此，线程 3 和线程 4 不需要就 x 和 y 被修改的顺序达成一致

- 可能在线程 3 中看到 `x1 == 1` 和 `y1 == 0`（即，线程 3 看到 x 在 y 之前变化），并在线程 4 中看到 `x2 == 0` 和 `y2 == 1`（即，线程 4 看到 y 在 x 之前变化）





## 示例：获取-释放模型

```cpp
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<int> x, y, c;

void w_x() { x.store(1, std::memory_order_release); }
void w_y() { y.store(1, std::memory_order_release); }

void r_xy() {
    while (!x.load(std::memory_order_acquire)) {}
    if (y.load(std::memory_order_acquire)) {++c;}
}

void r_yx() {
    while (!y.load(std::memory_order_acquire)) {}
    if (x.load(std::memory_order_acquire)) {++c;}
}

int main() {
    x = 0; y = 0; c = 0;
    std::thread t1(w_x), t2(w_y), t3(r_xy), t4(r_yx);
    t1.join(); t2.join(); t3.join(); t4.join();
    assert(c != 0); // assertion can fail
}
```

断言可能失败：一个线程看到 x 或 y 非零，并不意味着另一个线程也看到相同的值

## 示例：使用 std::atomic_flag 的自旋锁互斥量

```cpp
#include <iostream>
#include <thread>
#include <atomic>

class SpinLockMutex {
public:
    SpinLockMutex() {f_.clear();}
    void lock() {
        while (f_.test_and_set(std::memory_order_acquire)) {}
    }
    void unlock() {f_.clear(std::memory_order_release);}
private:
    std::atomic_flag f_; // true if thread holds mutex
};

SpinLockMutex m;
unsigned long long counter = 0;
void doWork() {
    for (unsigned long long i = 0; i < 100000ULL; ++i)
        {m.lock(); ++counter; m.unlock();}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

## 示例：自旋锁互斥量和 std::lock_guard

```cpp
#include <iostream>
#include <thread>
#include <atomic>
#include <mutex>

class SpinLockMutex {
public:
    SpinLockMutex() {f_.clear();}
    void lock() {
        while (f_.test_and_set(std::memory_order_acquire)) {}
    }
    void unlock() {f_.clear(std::memory_order_release);}
private:
    std::atomic_flag f_; // true if thread holds mutex
};

SpinLockMutex m;
unsigned long long counter = 0;

void doWork() {
    for (unsigned long long i = 0; i < 100000ULL; ++i)
        {std::lock_guard lg(m); ++counter;}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

## 传递依赖关系

对于在同一线程中执行的两个操作 A 和 B，如果 A 的结果被用作 B 的操作数（忽略某些特殊情况），则称 A 对 B 传递依赖。

示例：在下面的代码中，语句 A 对语句 B 传递依赖，但不对语句 C 传递依赖。

```
x = 42;     // A
y = x + 1;  // B
z = 0;      // C
```

请注意，“传递依赖”是“在……之前排序”的子集（即，前者意味着后者）。

传递依赖关系具有传递性（即，如果 A 对 B 传递依赖且 B 对 C 传递依赖，则 A 对 C 传递依赖）。

示例：在下面的代码中，语句 A 对语句 B 传递依赖；且语句 B 对语句 C 传递依赖。因此，传递地，A 对 C 传递依赖。

```
x = 42;     // A
y = x + 1;  // B
z = 2 * y;  // C
```

## 依赖有序于关系

- 另一种同步关系称为依赖有序于关系。

- 如果读-消耗操作 B 读取了 A 写入的值（或由 A 牵头的释放序列中的任何副操作），则写-释放操作 A *依赖有序于* 读-消耗操作 B。

- 对于在*不同*线程中执行的两个操作 A 和 B，如果 A 依赖有序于 B，则 A *线程间先行于* B。

- 因此，依赖有序于关系也可以建立先行于关系。

- 线程间先行于关系描述了在之前排序、同步与和依赖有序于关系的*任意串联*，*有两个例外*：
    1. 串联不允许以依赖有序于后跟（一个或多个）在之前排序结束；以及
    2. 串联不允许完全由在之前排序关系组成。

- 第一项限制是必需的，因为依赖有序于关系仅同步*数据依赖*。

- 第二项限制是必需的，因为线程间先行于关系（按定义）必须涉及*不同*线程中的操作。

- 对于消耗-释放模型，内存顺序选择如下：
  - 写操作使用释放顺序（std::memory_order_release）
  - 读操作使用消耗顺序（std::memory_order_consume）

- 消耗-释放模型与获取-释放模型相同，有一个重要区别，即建立的同步关系类型。

- 写-释放操作 W *依赖有序于* （在不同线程中）读取 W 存储的值（或由 W 牵头的释放序列中的任何副操作）的读-消耗操作。

- 换句话说，消耗-释放模型建立*依赖有序于*关系，而获取-释放模型建立*同步与*关系。

- 从这个意义上说，消耗-释放模型比获取-释放模型更弱（即，同步的数据更少）。

```cpp
#include <thread>
#include <atomic>
#include <cassert>

int x = 0;
std::atomic y(0);

void producer() {
    x = 42;
    y.store(1, std::memory_order_release);
}

void consumer() {
    int a;
    while (!(a = y.load(std::memory_order_consume))) {}
    assert(x == 42); // data race
}

int main() {
    std::thread t1(producer);
    std::thread t2(consumer);
    t1.join();
    t2.join();
}
```

- 程序在 x 上存在*数据竞争*；a 不对 x 传递依赖，因此 x = 42 不一定在断言中使用 x 之前发生
- 如果将 consume 改为 acquire，则无数据竞争且断言不会失败

```cpp
#include <thread>
#include <atomic>
#include <cassert>
#include <string>

std::atomic<std::string*> p(nullptr);
int x = 0;

void producer() {
  std::string* s = new std::string("Hello");
  x = 42;
  p.store(s, std::memory_order_release);
}

void consumer() {
  std::string* s;
  while (!(s = p.load(std::memory_order_consume))) {}
  assert(*s == "Hello");
  // assert(x == 42); would result in data race
}

int main() {
  std::thread t1(producer), t2(consumer);
  t1.join(); t2.join();
}
```

- 断言不会失败；对 p 的存储依赖有序于加载，且加载对断言中的 *s 传递依赖

- 对于宽松模型，所有内存操作都使用宽松顺序（`std::memory_order_relaxed`）。
- 与获取-释放模型一样，对*所有*原子对象（集合）的更新不存在*全序*。
- 对同一变量在*单个线程内*的操作满足先行于关系（即，在单个线程内，对单个原子变量的访问必须遵循程序顺序）。
- 与获取-释放模型不同，*不建立线程间同步*关系。
- 对相对于其他线程的顺序没有要求。
- 宽松顺序有时适用于更新计数器（例如，盲事件计数器）。
- 除非常简单的情况外，对使用宽松顺序的代码的含义和/或正确性进行推理可能*极其困难*。

## 宽松模型的行为

- 考虑使用宽松顺序的原子内存操作
- 对于每个单独的原子对象，所有线程对更新的视图都与单个修改序列一致
- 读操作（例如，load）：
  - 如果当前位置未设置，则返回序列中的任意元素，并将当前位置设置为返回元素的位置
  - 否则，要么保持当前位置不变，要么在序列中向后移动并返回当前位置的值
- 写操作（例如，store）：
  - 将值追加到序列末尾
  - 将当前位置设置为对应于追加的值
- 读-修改-写操作（例如，increment、decrement、exchange、compare_exchange）：
  - 从序列中读取最后一个值
  - 根据需要修改读取的值以获取新值
  - 将新值追加到序列末尾
  - 将当前位置设置为对应于追加值的位置
- 读取返回的值具有相当大的灵活性





## 示例：放宽模型

```cpp
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<int> x, y, c;

void w_x() { x.store(1, std::memory_order_relaxed); }

void w_y() { y.store(1, std::memory_order_relaxed); }

void r_xy() {
    while (!x.load(std::memory_order_relaxed)) {}
    if (y.load(std::memory_order_relaxed)) {++c;}
}

void r_yx() {
    while (!y.load(std::memory_order_relaxed)) {}
    if (x.load(std::memory_order_relaxed)) {++c;}
}

int main() {
    x = 0; y = 0; c = 0;
    std::thread t1(w_x), t2(w_y), t3(r_xy), t4(r_yx);
    t1.join(); t2.join(); t3.join(); t4.join();
    assert(c != 0); // assertion can fail
}
```

断言可能失败：一个线程看到 x 或 y 非零并不意味着另一个线程也看到相同的值

## 示例：盲事件计数器

```cpp
#include <vector>
#include <iostream>
#include <thread>
#include <atomic>

std::atomic<unsigned long long> counter(0);

void doWork() {
    for (long i = 0; i < 100'000L; ++i) {
        counter.fetch_add(1, std::memory_order_relaxed);
    }
}

int main() {
    std::vector<std::thread> workers;
    for (int i = 0; i < 10; ++i) {
        workers.emplace_back(doWork);
    }
    for (auto& t : workers) {
        t.join();
    }
    std::cout << "counter " << counter << '\n';
}
```

- fetch_add 可以使用 *放宽* 顺序，因为只是*盲目*地递增计数器（即，不基于计数器的值采取行动）
- 线程 join 操作提供同步，以确保输出时读取计数器的期望值

```cpp
#include <vector>
#include <thread>
#include <atomic>
#include <chrono>

std::atomic<bool> done;

void doWork() {
    while (!done.load(std::memory_order_relaxed)) {
        // do something here
    }
}

int main() {
    std::vector<std::thread> workers;
    done.store(false, std::memory_order_relaxed); // I hope? ;)
    for (int i = 0; i < 16; ++i) {
        workers.emplace_back(doWork);
    }

    std::this_thread::sleep_for(std::chrono::seconds(5));
    done = true; // not relaxed

    for (auto& t : workers) {
        t.join();
    }
}
```

- done.store 可以是放宽的，因为来自线程创建的同步
- done.load 可以是放宽的，因为顺序不重要；不同的顺序就好像其他线程以不同速度运行
- 对 done 的赋值必须是顺序一致的，以防止赋值浮过 join。（由于单线程优化）

- shared_ptr 的拷贝构造函数（递增引用计数）大致如下：

```cpp
// ...
controlBlockPtr = other->controlBlockPtr;
controlBlockPtr->refCount.fetch_add(1,
std::memory_order_relaxed);
// ...
```

- shared_ptr 的析构函数（递减引用计数）大致如下：

```cpp
// ...
if (!controlBlockPtr->refCount.fetch_sub(1,
std::memory_order_acq_rel)) {
    delete controlBlockPtr;
}
// ...
```

- 递增操作可以使用放宽顺序，因为没有基于引用计数值采取任何操作。
- 递减操作需要使用获取-释放顺序，以便递减不能浮动，并且执行删除的线程看到数据的正确视图（所有递减形成同步链）。

## 内存操作的释放语义

- 释放语义是一种只能应用于写入内存的操作的属性（即，读-修改-写操作或普通写入）。
- 具有释放语义的写操作称为写释放。
- 写释放操作 W 不能与程序顺序中位于 W 之前的任何读或写操作重新排序（即，内存操作不能从 W 之前移动到 W 之后）。
- 释放语义一词源自互斥锁。
- 在互斥锁的上下文中，互斥锁释放操作之前的操作（即临界区中的操作）不得移动到互斥锁释放操作之后，因为互斥锁释放操作之后的操作不受互斥锁保护。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1097_0.png)

- 获取语义是一种只能应用于*从内存读取*的操作的属性（即，读-修改-写操作或普通读取）。
- 具有获取语义的读操作称为*读获取*。
- 读获取操作 R 不能与程序顺序中位于 R *之后*的任何读或写操作重新排序（即，内存操作不能从 R 之后移动到 R 之前）。
- 获取语义一词源自互斥锁。
- 在互斥锁的上下文中，互斥锁获取操作之后的操作（即临界区中的操作）不得移动到互斥锁获取操作之前，因为互斥锁获取操作之前的操作不受互斥锁保护。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1098_0.png)

- 对原子对象 M 由释放操作 A 牵头的释放序列是 M 的修改顺序中副作用的最长连续子序列，其中第一个操作是 A，且每个后续操作
  - 由执行 A 的同一线程执行，或
  - 是原子读-修改-写操作。

## 释放序列示例

```cpp
1 #include <thread>
2 #include <atomic>
3 #include <cassert>
4
5 int x = 0;
6 std::atomic<int> y(0);
7
8 int main() {
9   std::thread t1([]() {
10    x = 42;
11    y.store(1, std::memory_order_release); // A
12    y.store(2, std::memory_order_relaxed); // B
13  });
14  std::thread t2([]() {
15    int r;
16    while ((r = y.load(std::memory_order_acquire)) // C
17     < 2) {}
18    assert(x == 42);
19  });
20  t1.join();
21  t2.join();
22 }
```

- A 和 B 中对 y 的存储构成由 A 中的存储牵头的释放序列
- 当 while 循环终止时，C 中的加载将读取由 B 中的存储写入的值（而不是 A 中的存储）
- A 与 C 同步，因为 C 读取由 A 牵头的释放序列中的值
- 断言不会失败，因为 A 在 C 之前发生

## 内存栅栏

- 一个**内存栅栏**（也称为**内存屏障**）是一个操作，它导致处理器和编译器对栅栏操作之前和之后发出的内存操作强制执行*顺序约束*。
- 栅栏之前的某些类型的内存操作保证不会与栅栏之后的某些类型的内存操作重新排序。
- 栅栏在某些情况下还可能引入*同步与*关系。
- 一个**获取栅栏**防止栅栏之后（按程序顺序）的任何*读或写*操作与栅栏之前（按程序顺序）的任何*读*操作重新排序。（也就是说，栅栏后的内存操作不能移动到栅栏前的任何读操作之前。）
- 一个**释放栅栏**防止栅栏之前（按程序顺序）的任何*读或写*操作与栅栏之后（按程序顺序）的任何*写*操作重新排序。（也就是说，栅栏前的内存操作不能移动到栅栏后的任何写操作之后。）
- 栅栏*不是*释放或获取操作，因为它不读取/写入内存。

- 内存栅栏可以通过函数插入
  - std::atomic_thread_fence
- 声明：
  ```cpp
  void atomic_thread_fence(std::memory_order order)
  noexcept;
  ```
- 如果 order 是 std::memory_order_relaxed，则无效
- 如果 order 是 std::memory_order_acquire 或
  std::memory_order_consume，则为获取栅栏
- 如果 order 是 std::memory_order_release，则为释放栅栏
- 如果 order 是
  std::memory_order_acq_rel，则既是获取栅栏也是释放栅栏
- 如果 order 是
  std::memory_order_seq_cst，则为顺序一致的获取和释放栅栏

- **释放栅栏和获取栅栏。** 释放栅栏 A 与获取栅栏 B 同步，如果存在原子操作 X 和 Y，两者都对某个原子对象 M 操作，使得 A 在 X 之前排序，X 修改 M，Y 在 B 之前排序，并且 Y 读取 X 写入的值或 X 如果是释放操作将牵头的假设释放序列中任何副作用写入的值。

- **释放栅栏和获取操作。** 释放栅栏 A 与对原子对象 M 执行获取操作的原子操作 B 同步，如果存在原子操作 X，使得 A 在 X 之前排序，X 修改 M，并且 B 读取 X 写入的值或 X 如果是释放操作将牵头的假设释放序列中任何副作用写入的值。

- **释放操作和获取栅栏。** 对原子对象 M 执行释放操作的原子操作 A 与获取栅栏 B 同步，如果存在 M 上的某个原子操作 X，使得 X 在 B 之前排序并读取 A 写入的值或 A 牵头的释放序列中任何副作用写入的值。





```cpp
#include <thread>
#include <atomic>
#include <iostream>

std::atomic ready(false);
int data = 0;

void produce() {
    data = 42; // write to data can move after store in A
    // release fence needed here
    ready.store(true, std::memory_order_relaxed); // A
}

void consume() {
    while (!ready.load(std::memory_order_relaxed)) {} // B
    // acquire fence needed here
    std::cout << data << '\n';
    // read of data can move before load in B
}

int main() {
    std::thread t1(produce);
    std::thread t2(consume);
    t1.join(); t2.join();
}
```

由于使用了宽松顺序，对 ready 的原子存储与对 ready 的原子加载不同步；导致 data 上的竞争

```cpp
#include <thread>
#include <atomic>
#include <iostream>

std::atomic ready(false);
int data = 0;

void produce() {
    data = 42;
    std::atomic_thread_fence(std::memory_order_release);
    ready.store(true, std::memory_order_relaxed);
}

void consume() {
    while (!ready.load(std::memory_order_relaxed)) {}
    std::atomic_thread_fence(std::memory_order_acquire);
    std::cout << data << '\n';
}

int main() {
    std::thread t1(produce);
    std::thread t2(consume);
    t1.join(); t2.join();
}
```

释放栅栏与获取栅栏同步，因为对 ready 的原子加载读取了对 ready 的原子存储的结果

- 除非有充分理由，否则请使用顺序一致性顺序。
- 在语义规定线程之间存在明确的成对同步的情况下，如果容易看出能产生正确代码，请考虑使用获取-释放顺序。
- 仅在使用更强顺序的性能损失不可接受的情况下才考虑使用宽松顺序。
- 使用宽松顺序时要非常谨慎。即使是 C++ 内存模型的世界级专家也承认这可能很棘手。
- 始终让对内存模型非常了解的人彻底审查任何使用宽松顺序的代码。

## 第 3.5.11 节

## 参考文献

- 1. A. Williams. *C++ 并发实战*. Manning Publications, Shelter Island, NY, USA, 2012.
  这是一本关于 C++ 并发和多线程编程的相当全面的书籍。可以说，这是那些想要学习如何使用 C++ 编写多线程代码的人可获得的最佳书籍。

- 2. M. J. Batty. *C11 和 C++11 并发模型*. PhD 论文, 剑桥大学, 剑桥, 英国, 2014 年 11 月.
  这篇写得非常好的博士论文介绍了 C++11/C11 内存模型，并展示了在数学形式化、完善和验证该模型方面的工作。

- 3. M. Batty. *多核编程：C++0x*. 剑桥大学, 剑桥, 英国, 2010 年 11 月.
  这组幻灯片似乎曾用于剑桥大学多核编程课程的部分内容。

- 4. M. Herlihy and N. Shavit. *多处理器编程艺术*. Morgan Kaufmann, Burlington, MA, USA, 2008. 并发编程的良好参考书。

- 5. S. V. Adve and K. Gharachorloo. *共享内存一致性模型：教程*. IEEE Computer, 29(12):66–76, 1996 年 12 月.

- 6. S. V. Adve and H.-J. Boehm. *内存模型：重新思考并行语言和硬件的理由*. Communications of the ACM, 53(8):90–101, 2010 年 8 月.

- 7. H.-J. Boehm and S. V. Adve. *关于共享变量或内存模型你一无所知*. Communications of the ACM, 55(2):48–54, 2012 年 2 月.

- 8. H.-J. Boehm, 内存模型理由, ISO/IEC JTC1/SC22/WG14/N1479, 2010 年 5 月. http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1479.htm

- 1. Herb Sutter. atomic<> 武器：C++11 内存模型和现代硬件, C++ and Beyond, Asheville, NC, USA, 2012 年 8 月 5–8 日. 可在线观看 https://channel9.msdn.com/Shows/Going+Deep/Cpp-and-Beyond-2012-Herb-Sutter-atomic-Weapons-1-of-2 和 https://channel9.msdn.com/Shows/Going+Deep/Cpp-and-Beyond-2012-Herb-Sutter-atomic-Weapons-2-of-2. (此演讲分两部分.)

- 2. Herb Sutter. C++ 并发, C++ and Beyond, Asheville, NC, USA, 2012 年 8 月 5–8 日. 可在线观看 https://channel9.msdn.com/Shows/Going+Deep/C-and-Beyond-2012-Herb-Sutter-Concurrency-and-Parallelism.

- 3. Herb Sutter. 无锁编程（或者，杂耍剃须刀片）, CppCon, 2014. 可在线观看 https://youtu.be/c1g09aB9nbs 和 https://youtu.be/CmxkPChOcvw. (此演讲分两部分.)

- 4. Hans-J. Boehm. C++11 中的线程和共享变量. Going Native, Redmond, WA, USA, 2012 年 2 月 2–3 日. 可在线观看 https://channel9.msdn.com/Events/GoingNative/GoingNative-2012/Threads-and-Shared-Variables-in-C-11.

- 5. Mike Long. C++ 内存模型简介. 挪威开发者大会, Oslo, 挪威, 2014 年 6 月 15–19 日. 可在线观看 https://vimeo.com/97419179.

- 6. Herb Sutter. 机器架构与你：编程语言从未告诉你的事情. Northwest C++ 用户组, Redmond, WA, USA, 2007 年 9 月 19 日. 可在线观看 http://nwcpp.org/september-2007.html.

- 7. Pablo Halpern. C++ 并行编程概述, CppCon, Bellevue, WA, USA, 2014 年 9 月 8 日. 可在线观看 https://youtu.be/y0GSc5fKt18.

- 8. Valentin Ziegler. C++ 内存模型, Meeting C++, Berlin, 德国, 2014 年 12 月 6 日. 可在线观看 https://youtu.be/gpsz8sc6mNU.

- 9. Jeff Preshing. Ubisoft Montreal 如何开发多核游戏——C++11 之前和之后, CppCon, Bellevue, WA, USA, 2014 年 9 月 11 日. 可在线观看 https://youtu.be/X1T3IQ4N-3g.

# 第 4 部分

## 更多 C++

## 第 4.1 节 未定义行为和其他邪恶东西

### 未定义、未指定和实现定义行为

- **未定义行为**：标准未对其提出任何要求的行为（即，任何事情都可能发生）
- **未指定行为**：对于格式正确的程序结构和正确数据，依赖于实现的行为；实现不需要记录发生哪种行为；可能行为的范围通常在标准中指定
- **实现定义行为**：对于格式正确的程序结构和正确数据，依赖于实现且每个实现都会记录的行为（即，只知道特定实现下会发生什么）
- *始终避免未定义行为，且不要依赖未指定行为*；否则无法保证程序的正确行为
- *尽量避免依赖实现定义行为*；否则无法保证程序在所有语言实现中的正确行为（即，代码将不可移植）

### 未定义行为示例

- 解引用空指针；例如：
  ```cpp
  char* p = nullptr;
  char c = *p; // undefined behavior
  ```

- 尝试修改字符串字面量或任何其他 const 对象（可变数据成员除外）：
  ```cpp
  const int x = 0;
  const_cast<int&>(x) = 42; // undefined behavior
  ```

- 有符号整数溢出

- 计算在数学上未定义的表达式；例如：
  ```cpp
  double z = 0.0;
  double x = 1.0 / z; // undefined behavior
  ```

- 从值返回函数（main 除外）未返回值
  ```cpp
  int& increment(int& x) {
  ++x;
  } // undefined behavior
  ```

- 同一实体的多个定义

- 执行产生结果位于数组开始之前或结束之后（即，最后一个元素之后一个位置）的指针运算；例如：
  ```cpp
  int v[10];
  int* p = &v[0];
  --p; // undefined behavior
  ```

- 使用生存期已结束的对象的指针

- 将值左移负数位；例如：
  ```cpp
  int i = 1;
  i << (-3); // undefined behavior
  ```

- 将值移动的位数大于或等于数字的位数；例如：
  ```cpp
  int i = 1;
  i << 10000; // undefined behavior
  ```

- 使用未初始化值的自动变量；例如：
  ```cpp
  void func() {
      int i; ++i; // undefined behavior
  }
  ```




函数参数求值的顺序；例如：

```cpp
#include <iostream>

int count() {
    static int c = 0;
    return c++;
}

void func(int x, int y) {
    std::cout << x << ' ' << y << '\n';
}

int main() {
    func(count(), count());
    // what values are passed to func?
    // 0, 1; or 1, 0?
}
```

## 实现定义行为示例

- `#pragma` 指令的含义
- `#include` 指令的嵌套限制
- `""` 和 `<>` 头文件的搜索位置
- 搜索头文件的位置顺序
- `char` 的有符号性
- 除 `char`、`signed char`、`unsigned char` 以外的内置类型的 `sizeof`
- `size_t`、`ptrdiff_t` 的类型
- `main` 函数的参数
- 对齐（即，特定类型对象可放置的地址上的限制）
- 负值右移的结果
- C++ 标准库各部分使用的精确类型（例如，`vector<T>::iterator` 所命名的实际类型）
- `asm` 声明的含义
- 有关更多示例，请参见 C++11 标准中的“实现定义行为索引”部分

## 无需友元访问私有成员（合法但邪恶）

```cpp
#include <iostream>

template <typename Tag>
typename Tag::type saved_private_v;

template <typename Tag, typename Tag::type x>
bool save_private_v = (saved_private_v<Tag> = x);

class Widget {
public:
    Widget(int i) : i_(i) {}
private:
    int i_;
    int f() const {return i_;}
};

struct Widget_i_ {using type = int Widget::*;};
struct Widget_f_ {using type = int (Widget::*)() const;};

template bool save_private_v<Widget_i_, &Widget::i_>;
template bool save_private_v<Widget_f_, &Widget::f_>;

int main() {
    Widget w(42);
    std::cout << w.*saved_private_v<Widget_i_> << '\n';
    std::cout << (w.*saved_private_v<Widget_f_>()) << '\n';
}
```

## 第 4.2 节

### 最佳实践、技巧和常见陷阱

- 不要使用 `std::istream::eof` 来判断之前的输入操作是否失败，因为这并不总是有效

- eof 仅返回流的文件结束（EOF）标志

- 流的 EOF 标志可能在 *成功* 的输入操作期间被设置（当输入操作发生在文件结束之前时）

- 使用流提取器（即 `operator>>`）时，字段通常由空白字符分隔

- 要读取由空白字符分隔的字段中的所有数据，必须读取字段 *之后的一个字符* 才能知道字段已结束

- 如果字段后面紧跟 EOF 且中间没有任何空白字符，则读取字段之后的一个字符会导致遇到 EOF 并设置流的 EOF 位

- 不过，在上述情况中，EOF 被设置并不意味着输入操作失败，只是表示读取的字段后流数据立即结束

- eof 的 *错误* 使用示例：

```cpp
#include <iostream>

int main() {
    while (true) {
        int x;
        std::cin >> x;
        // std::cin may not be in a failed state.
        if (std::cin.eof()) {
            // Above input operation may have succeeded.
            std::cout << "EOF encountered\n";
            break;
        }
        std::cout << x << '\n';
    }
}
```

- 代码错误地假设只有在前一个输入操作失败时 eof 才会返回 true

- 如果流中的最后一个字段后面没有至少一个空白字符，则该字段会被错误地忽略；例如，如果输入流由字符序列 '1'、空格、'2' 组成，程序将输出：

```
1
EOF encountered
```

- 要判断输入操作是否失败，只需检查流是否处于失败状态

- 如果已知流处于失败状态，并且需要具体确定失败是否由于遇到 EOF 引起，则使用 eof

- eof 的正确使用示例：

```cpp
#include <iostream>

int main() {
    int x;
    // Loop while std::cin not in a failed state.
    while (std::cin >> x) {
        std::cout << x << '\n';
    }
    // Now std::cin must be in a failed state.
    // Use eof to determine the specific reason
    // for failure.
    if (std::cin.eof()) {
        std::cout << "EOF encountered\n";
    } else {
        std::cout << "input error (excluding EOF)\n";
    }
}
```

- `std::endl` 不是某种字符串常量

- `std::endl` 是流操纵符，声明为
  `std::ostream& std::endl(std::ostream&)`

- 向流中插入 `endl` 始终（无论操作系统如何）等同于输出单个换行字符 `'\n'` 然后刷新流

- 刷新流可能会带来非常大的开销；因此仅在严格必要时才刷新

- 有些操作系统用单个换行符（即 '\n'）终止行，而其他操作系统使用回车换行符对（即 '\r' 加 '\n'）

- endl 的存在与以操作系统无关的方式处理换行无关

- 以文本模式打开流时，换行字符与操作系统用于终止行的字符之间的转换会自动执行（输入和输出均如此）

- 上述转换适用于所有输入和输出的字符，与 endl 无关

## 流提取失败

- 对于内置类型，如果流提取失败，提取目标的值取决于失败原因

- 在以下示例中，如果流提取失败，x 的值是多少：

```cpp
int x;
std::cin >> x;
if (!std::cin) {
    // what is value of x?
}
```

- 在上述示例中，流提取失败时 x 可能未初始化

- 如果失败是由于 I/O 错误或 EOF，提取目标不会被修改

- 如果失败是由于格式错误的数据，提取目标为零

- 如果失败是由于溢出，提取目标为最接近的机器可表示值

- 常见错误：错误地假设提取失败时提取目标总是会被初始化

- 对于类类型，也危险地假设提取失败时总是会写入提取目标

```cpp
#include <iostream>
#include <sstream>
#include <limits>
#include <cassert>

int main() {
    int x;

    std::stringstream s0("");
    x = -1;
    s0 >> x;
    // No data; x is not set by extraction.

    assert(s0.fail() && x == -1);

    std::stringstream s1("A");
    x = -1;
    s1 >> x;
    // Badly formatted data; x is zeroed.
    assert(s1.fail() && x == 0);

    std::stringstream
        s2("99999999999999999999999999999999999999999999999999");
    x = -1;
    s2 >> x;
    // Overflow; x set to closest machine-representable value.
    assert(s2.fail() && x == std::numeric_limits<int>::max());
}
```

- 考虑具有以下源代码清单的程序：

```cpp
#include <iostream>
#include <cstdlib>
int main() {std::cout << abs(-1.5) << '\n';}
```

- C++ 实现被允许（但不是必须）将 C abs 函数放在全局命名空间中。

- 如果实现不这样做，上述程序将无法编译（避免了接下来讨论的更令人担忧的问题）。

- 但是，如果 C++ 实现确实这样做了（在实践中并不罕见），上述程序将成功编译，但运行时行为出乎意料。

- 特别是，程序将输出值 1，而不是程序员可能期望的值 1.5。

- 由于 C abs 函数声明为 int abs(int)，使用此函数会引入从 double 到 int 的转换，从而导致意外结果。

## abs 函数（续）

- 上一张幻灯片的问题可以轻松避免，方法如下。

- 首先，包含头文件 `cmath`，它为各种内置类型（包括 `double`）提供 `std::abs` 的重载。

- 然后，调用函数 `std::abs`（而不是 `::abs`）。

- 例如，以下代码将按预期工作，输出值 1.5：

```cpp
#include <iostream>
#include <cmath>
int main() {std::cout << std::abs(-1.5) << '\n';}
```




- 指定字面量时，要小心使用正确类型的字面量，因为类型通常非常重要。

- 例如，以下代码会打印出什么值，以及（更重要的是）为什么：

```
std::vector<double> values;
values.push_back(0.5);
values.push_back(0.5);
// Compute the sum of the elements in the vector values.
double sum = std::accumulate(values.begin(),
                             values.end(), 0);
std::cout << sum << '\n';
```

- 提示：sum 打印出的值不是 1。

- 为了确定会打印出什么值，请仔细查看 std::accumulate 的定义。

- 答案：sum 打印出的值是 0。

## 测试流的失败状态

- 考虑 `istream` 或 `ostream` 对象 `s`
- `!s` 等价于 `s.fail()`
- `bool(s)` 不等价于 `s.good()`
- `s.good()` 不等同于 `!s.fail()`
- 不要将 `good` 用作 `fail` 的反义词，因为这是错误的

- 数据成员按声明顺序初始化

- 示例：

```
#include <cassert>

class Widget {
public:
    Widget() : y_(42), x_(y_ + 1) {assert(x_ == 43);}
    int x_;
    int y_;
};

int main() {
    Widget w;
}
```

- 以上代码运行时会发生什么？

- 在构造函数中，x_ 在 y_ 之前初始化，这导致在 y_ 初始化之前使用了 y_

- 严格来说，这是未定义行为

- 在实践中，当构造函数体执行时，x_ 很可能只是一个垃圾值，断言将会失败

- 要小心全局对象的初始化顺序

- 示例（包含三个源文件的程序）：

```
int main() {
}

#include <vector>
std::vector<int> v = {1, 2, 3, 4};

#include <vector>
extern std::vector<int> v;
std::vector<int> w = {v[0], v[1]};
```

- 不能保证 v 会在 w 之前构造

- 如果 w 在 v 之前构造，会发生糟糕的事情

- 无法保证翻译单元（即，源文件，广义上讲）之间的初始化顺序

## 通过前置递增/递减实现后置递增/递减

- 通过前置递增/递减实现后置递增/递减

- 确保前置和后置版本始终一致

- 示例：

```
class Counter {
public:
    Counter(int count = 0) : count_(count) {}
    Counter& operator++() {
        ++count_;
        return *this;
    }
    Counter operator++(int) {
        Counter old(*this);
        ++(*this);
        return old;
    }
    // similarly for prefix/postfix decrement
private:
    int count_;
};
```

- 编译器可以（并且确实会）向类/结构体添加填充

- 示例：

```
#include <iostream>

class Widget {
  // ...
private:
  char c;
  int i;
};

int main() {
  // two numbers printed not necessarily the same
  std::cout << sizeof(char) + sizeof(int) << ' ' <<
    sizeof(Widget) << '\n';
  std::cout << alignof(int) << ' ' <<
    alignof(Widget) << '\n';
}
```

- 许多处理器对数据施加对齐限制（例如，大小为 n 的数据类型必须对齐到起始地址是 n 的倍数的地址）

- 其他因素也会增加类/结构体的大小（例如，虚函数表指针）

- 考虑以下类型：

```
struct Widget {
  char c;
  int i;
};
```

- 假设 **sizeof(int)** 是 4 且 **alignof(int)** 是 4

- 编译器会向结构体添加填充，使 **int** 数据成员得到合适的对齐（即，偏移量是 4 的倍数）

- `Widget` 对象的内存布局：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1137_0.png)

对于整型操作数，除法运算符生成代数商并丢弃任何小数部分（即，向零舍入）

如果商 a / b 可以表示在结果类型中，
(a / b) * b + a % b 等于 a

因此，假设 b 不为零且没有溢出，a % b 等于
a - (a / b) * b

取模运算符的结果不一定是非负的

### 示例：

```
#include <cassert>
int main() {
    assert(5 % 3 == 2);
    assert(5 % (-3) == 2);
    assert((-5) % 3 == -2);
    assert((-5) % (-3) == -2);
}
```

- 以下代码有什么问题？

```
void func(const std::string&);
std::string s("one");
const char* p = "two";
func(std::string(s) + std::string(", ") + std::string(p));
func(std::string(p) + std::string(", ") + std::string(s));
```

- 不必要的临时对象！

- 修复：

```
func(s + ", " + p);
func(p + ", " + s);
```

## 以下代码有什么问题？

```
std::vector<std::string> v;
std::string s ("one");
v.push_back (std::string (s));
v.push_back (std::string (s + ", two"));
v.push_back (std::string ("three"));
v.push_back (std::string ());
```

- 同样，不必要的临时对象。

### 修复：

```
v.push_back (s);
v.push_back (s + ", two");
v.emplace_back ("three");
v.emplace_back ();
```

- 以下代码有什么问题？

```
class TwoResources {
public:
    TwoResources() : x_(nullptr), y_(nullptr) {
        x_ = new X;
        y_ = new Y;
    }
    ~TwoResources() {
        delete x_;
        delete y_;
    }
private:
    X* x_;
    Y* y_;
};
```

- 如果在构造函数中抛出异常，则正在构造的对象被视为未开始其生命周期，并且永远不会为该对象调用析构函数。

- 例如，如果 **new** Y 抛出异常，x_ 将会泄漏。

- 修复：

```
class TwoResources {
public:
    TwoResources() : x_(std::make_unique<X>()),
                     y_(std::make_unique<Y>()) {}
private:
    std::unique_ptr<X> x_;
    std::unique_ptr<Y> y_;
};
```

- 以下代码有什么问题？

```
const std::string getMessage() {
    return "Hello";
}
```

- const 返回值将与移动语义交互不佳，因为返回的对象不能作为移动操作的源（因为移动操作的源必须是可修改的）。

- 修复：

```
std::string getMessage() {
    return "Hello";
}
```

- 以下代码有什么问题？

```
std::vector<int> getVector() {
    std::vector<int> v;
    // calculate v
    return std::move(v);
}
```

- 由于使用了 std::move，返回语句中表达式的类型与函数返回类型不匹配（即，std::vector<int> 与 std::vector<int>&）。

- 只有当返回语句中表达式的类型与函数返回类型匹配时，才能应用 RVO/NRVO。

- 因此，在这种情况下无法应用 RVO/NRVO。

- 如果类型本来就不会匹配（例如，一个两元素的 std::tuple 和一个 std::pair），那么使用 std::move 是合理的。

- 将右值引用返回给右值引用参数可能会导致非常微妙的错误。

### 示例：

```
std::string&& join(std::string&& s, const char* p) {
    return std::move(s.append(", ").append(p));
}
```

```
std::string getMessage() { return "Hello"; }
```

```
void func() {
    const std::string& r = join(getMessage(), " World");
    // lifetime of temporary returned by getMessage
    // not extended to lifetime of r since not
    // directly bound to r
    // r now refers to destroyed temporary
}
```

### 修复：

```
std::string join(std::string&& s, const char* p) {
    return std::move(s.append(", ").append(p));
}
```

- 通过右值引用返回可能应该避免，除非在非常特殊的情况下（例如 std::forward 和 std::move）。

## 不要为 std::make_pair 提供显式模板参数

- 永远不要为 std::make_pair 提供显式模板参数。

- 设 x 和 y 分别为类型 X 和 Y 的对象。

- 以下代码有什么问题？

```
std::make_pair<X, Y>(x, y)
```

- make_pair 声明为：

```
template <class T1, class T2>
pair<V1, V2> make_pair(T1&& x, T2&& y);
```

其中 V1 和 V2（除特殊情况外）分别为 std::decay_t<T1> 和 std::decay_t<T2>

- 例如，如果 X 和 Y 为 int，则 make_pair 有两个右值引用参数，无法绑定到左值 x 和 y。

- 使用 make_pair(x, y) 或有时 pair<X, Y>(x, y)。





## 优先使用 std::make_shared

- 创建 `std::shared_ptr` 对象时，优先使用 `std::make_shared`（而不是与 `shared_ptr` 显式使用 **new**）
- 更高效
- 控制块和被拥有对象可以一起分配
- 一次内存分配而不是两次；更好的缓存效率
- 更好的异常安全性（避免资源泄漏）

## 混合使用有符号和无符号类型时需小心

```cpp
#include <cassert>

int main() {
    short ss = -1;
    int si = -1;
    long sl = -1;
    long long sll = -1;
    unsigned short us = 0;
    unsigned int ui = 0;
    unsigned long ul = 0;
    unsigned long long ull = 0;
    // comparison between signed and unsigned types
    assert(ss < ui); // FAILS: ss becomes UINT_MAX
    // comparison between signed and unsigned types
    assert(si < ui); // FAILS: si becomes UINT_MAX
    // comparison between signed and unsigned types
    assert(sl < ul); // FAILS: sl becomes ULONG_MAX
    // comparison between signed and unsigned types
    assert(sll < ull); // FAILS: sll becomes ULONGLONG_MAX
}
```

- 注意涉及整型的提升和转换规则
- 如果不考虑这些规则，代码可能不会按预期方式行为

## Section 4.3

### Idioms

### Proxy Classes

- 代理类为另一个类提供修改后的接口

### Proxy Class Example

```cpp
#include <iostream>
#include <utility>

class BoolVector;

class Proxy {
public:
    Proxy() = default;
    Proxy& operator=(const Proxy&) = default;
    operator bool() const;
    void operator=(bool b);

private:
    friend class BoolVector;
    Proxy(const Proxy&) = default;
    Proxy(BoolVector* v, int i) : v_(v), i_(i) {}
    BoolVector* v_;
    int i_;
};

class BoolVector {
public:
    BoolVector(int n) : n_(n), d_(new unsigned char[(n + 7) / 8]) {
        std::fill_n(d_, (n + 7) / 8, 0);
    }
    ~BoolVector() { delete [] d_; }
    int size() const { return n_; }
    bool operator[](int i) const { return getElem(i); }
    Proxy operator[](int i) { return Proxy(this, i); }

private:
    friend class Proxy;
    bool getElem(int i) const { return (d_[i / 8] >> (i % 8)) & 1; }
    void setElem(int i, bool b) {
        (d_[i / 8] &= ~(1 << (i % 8))) |= (b << (i % 8));
    }

    int n_;
    unsigned char* d_;
};

inline void Proxy::operator=(bool b) { v_->setElem(i_, b); }
inline Proxy::operator bool() const { return v_->getElem(i_); }
```

```cpp
#include "proxy_class_example_1.hpp"

int main() {
  BoolVector v(16);
  for (int i = 0; i < v.size(); ++i) {
    v[i] = (i & 1);
  }

  for (int i = 0; i < v.size(); ++i) {
    std::cout << v[i];
  }
  std::cout << '\n';
  const BoolVector& cv = v;
  for (int i = 0; i < cv.size(); ++i) {
    std::cout << cv[i];
  }
  std::cout << '\n';
}
```

## Section 4.4

### C++ 兼容性

- 在 C++ 从 C++98 演进至今的过程中，C++ 语言和标准库进行了许多更改
- 有些更改导致不同版本的 C++ 标准之间存在不兼容性
- 后续幻灯片列出了一些参考资料，讨论 C++ 标准如何从一个版本变更到下一个版本
- 了解这些更改有助于理解不同版本之间的不兼容性

- 1. Leor Zolman, C++11/14 概览, CppCon, 美国华盛顿州贝尔维尤, 2014 年 9 月 8 日。（此演讲分两部分。）可在线观看 https://youtu.be/Gycxew-hztI 和 https://youtu.be/pBI0tS2yfjw.
- 2. Alisdair Meredith, C++14 快速导览, CppCon, 美国华盛顿州贝尔维尤, 2014 年 9 月 11 日。可在线观看 https://youtu.be/fBU1R7jp_TE.
- 3. Alisdair Meredith, C++17 全面概览, CppCon, 美国华盛顿州贝尔维尤, 2016 年 9 月 19 日。（此演讲分两部分。）可在线观看 https://youtu.be/22jIHfvelZk 和 https://youtu.be/-rIxnNJM4k.
- 4. Nicolai Josuttis, C++17：语言特性, 挪威开发者大会, 英国伦敦, 2017 年 1 月 16–20 日。可在线观看 https://youtu.be/pEzV32yRu4U.
- 5. Nicolai Josuttis, C++17：库特性, 挪威开发者大会, 英国伦敦, 2017 年 1 月 16–20 日。可在线观看 https://youtu.be/ELwTKHiKZS4.
- 6. Bryce Lelbach, C++17 特性, C++Now, 美国科罗拉多州阿斯彭, 2017 年 5 月 16 日。可在线观看 https://youtu.be/LvwXJjRQfHk.

## Section 4.5

### C 兼容性

- 尽管 C++ 尽可能保持与 C 的兼容性，但两种语言之间存在众多不兼容性。
- 不幸的是，随着 C++ 和 C 的不断演进，这两种语言之间的不兼容性数量仍在增加。
- 在实践中，许多 C 程序是有效的 C++ 程序，因此可以使用 C++ 编译器编译。
- 然而，有些 C 程序可能需要进行大量更改才能成为有效的 C++。
- 下文给出了 C++ 和 C 之间不兼容性的几个示例。

## 与新关键字的冲突

```c
#include <stdio.h>
#include <unistd.h>

/* Delete a file. */
int delete(const char* filename) { /* note function name */
    return unlink(filename);
}

int main(int argc, char** argv) {
    if (argc >= 2) {
        if (delete(argv[1])) {
            printf("cannot delete file\n");
            return 1;
        }
    }
    return 0;
}
```

- C++ 引入了许多新关键字。
- 有些 C 程序可能会将其中一些关键字用作标识符（例如，new, delete）。

### 没有参数的函数声明

```c
#include <stdio.h>
int plusOne(); /* no arguments specified */
int main(int argc, char** argv) {
    printf("%d\n", plusOne(0));
    return 0;
}
int plusOne(int i) {
    return i + 1;
}
```

- 在 C 中，没有参数的函数声明意味着参数未指定。
- 在 C++ 中，没有参数的函数声明意味着函数不接受任何参数。

### 隐式返回类型

```c
#include <stdio.h>
myfunc() { /* implicit return type */
    return 3;
}
int main(int argc, char **argv) {
    int i;
    i = myfunc();
    printf("%d\n", i);
    return 0;
}
```

- 在 C 中，如果未指定函数的返回类型，则将其视为 **int**。
- 在 C++ 中，函数的返回类型必须始终显式指定。

```c
1 int main(int argc, char** argv) {
2     int i;
3     int* ip;
4     void* vp;
5     ip = &i;
6     vp = ip;
7     ip = vp; /* problematic */
8     return 0;
9 }
```

- C 提供从 **void*** 到任何指针类型的隐式转换，而 C++ 则不提供。

```c
1 struct outer {
2     struct inner {
3         int i;
4     };
5     int j;
6 };
7
8 struct inner a = {1}; /* inner vs. outer::inner */
9
10 int main(int argc, char** argv) {
11     return 0;
12 }
```

- C 和 C++ 都允许嵌套 **struct** 类型，但作用域规则不同。

# Part 5

### Libraries

## Section 5.1

### Boost Libraries

### Section 5.1.1

### Introduction

- Boost 库是一组免费、同行评审、可移植的 C++ 源代码库集合
- 许可证鼓励商业和非商业用途
- Boost 库通常后来被 C++ 标准采纳
- 网站：http://www.boost.org

| 库 | 描述 |
| :--- | :--- |
| Bimap | 双向映射（即，映射中存储的两种类型都可用作键的关联容器） |
| Container | 标准库容器及其扩展 |
| Heap | 优先队列数据结构 |
| Intrusive | 侵入式容器和算法 |
| Multi-Array | 通用 N 维数组 |
| Multi-Index | 维护一个或多个具有不同排序和访问语义的索引的容器 |

| 库 | 描述 |
| :--- | :--- |
| Iterator | 扩展 C++ 标准迭代器要求的概念以及基于这些概念构建迭代器的组件；包括多个迭代器适配器 |





## 数学与数值计算

| 库 | 描述 |
|---|---|
| Interval | 区间算术 |
| Math | 各种数值类型和数学函数 |
| Multiprecision | 用于浮点数、整数和有理数算术的扩展精度算术类型 |
| Rational | 有理数类 |

## 字符串与文本处理

| 库 | 描述 |
|---|---|
| Lexical Cast | 一般文本转换，例如将 `int` 转换为 `std::string` 或反之 |
| Tokenizer | 将字符串或其他字符序列拆分为一系列标记 |

## 图像与几何处理

| 库 | 描述 |
|---|---|
| Geometry | 几何算法、原语和空间索引 |
| GIL | 通用图像库 |
| Graph | 图类型和算法 |

## 输入/输出

| 库 | 描述 |
| I/O State Savers | 用于保存/恢复与 I/O 流关联的状态的类 |

## 杂项

| 库 | 描述 |
| Program Options | 通过命令行或配置文件处理程序选项 |

## 并发编程

| 库 | 描述 |
| Fiber | 用户态线程库 |
| Compute | 并行/GPU 计算库 |
| Lockfree | 无锁容器（例如，栈和队列） |

### 第 5.1.2 节

## Boost 容器库

- Boost 容器库为众多 *非侵入式* 容器提供支持
- 库提供的容器包括：
  - 标准库中多个容器的增强版本
  - 几个非标准容器

## 标准容器类型

| 类型 | 描述 |
| :--- | :--- |
| `vector` | 类似于 `std::vector` |
| `list` | 类似于 `std::list` |
| `deque` | 类似于 `std::deque` |
| `set` | 类似于 `std::set` |
| `multiset` | 类似于 `std::multiset` |
| `map` | 类似于 `std::map` |
| `multimap` | 类似于 `std::multimap` |

## 非标准容器类型

| 类型 | 描述 |
| :--- | :--- |
| `stable_vector` | 具有非连续元素和稳定元素引用的 vector |
| `flat_set` | 基于排序 vector 的 set |
| `flat_multiset` | 基于排序 vector 的 multiset |
| `flat_map` | 基于排序 vector 的 map |
| `flat_multimap` | 基于排序 vector 的 multimap |
| `slist` | 单链表 |
| `static_vector` | 具有边界大小的 vector，元素存储为连续且静态分配 |
| `small_vector` | 针对包含少量元素的情况优化的类 vector 容器 |

## 第 5.1.3 节

## Boost 侵入式库

- Boost 侵入式库为众多侵入式和半侵入式容器提供支持
- 库提供的容器包括基于以下结构的容器：
  - 链表
  - 树
  - 哈希表

## 侵入式容器类型

| 类型 | 描述 |
| :--- | :--- |
| slist | 单链表 |
| list | 双链表 |
| set | 基于红黑树的 set/map |
| multiset | 基于红黑树的 multiset/multimap |
| rbtree | 红黑树 |
| avl_set | 基于 AVL 树的 set/map |
| avl_multiset | 基于 AVL 树的 multiset/multimap |
| avltree | AVL 树 |
| splay_set | 基于伸展树的 set/map |
| splay_multiset | 基于伸展树的 multiset/multimap |
| splaytree | 伸展树 |
| sg_set | 基于替罪羊树的 set/map |
| sg_multiset | 基于替罪羊树的 multiset/multimap |
| sgtree | 替罪羊树 |

## 半侵入式容器类型

| 类型 | 描述 |
| --- | --- |
| unordered_set | 基于哈希表的无序 set/map |
| unordered_multiset | 基于哈希表的无序 multiset/multimap |

- 钩子是必须添加到用户类中的类对象，以便用户类可以与侵入式容器一起使用
- 钩子用于封装用于管理容器中节点的数据（例如，双链表的后继和前驱链接）
- 钩子有两种类型：
  1. 基础钩子
  2. 成员钩子
- 基础钩子作为基类对象通过公有继承包含在用户类中
- 成员钩子作为公有数据成员包含在用户类中

```cpp
#include <iostream>
#include <vector>
#include <boost/intrusive/slist.hpp>
namespace bi = boost::intrusive;
struct Widget : public bi::slist_base_hook<> {
   Widget(int i_) : i(i_) {}
   int i;
};
using WidgetList = bi::slist<Widget>;
int main() {
   std::vector<Widget> buffer;
   for (int i = 0; i < 10; ++i) {buffer.push_back(Widget(i));}
   WidgetList a;
   for (auto&& i : buffer) {a.push_front(i);}
   for (auto i = a.begin(); i != a.end(); ++i) {
      if (i != a.begin()) {std::cout << ' ';}
      std::cout << i->i;
   }
   std::cout << '\n';
   while (!a.empty()) {a.erase_after(a.before_begin());}
}
```

## 带成员钩子的 slist

```cpp
1 #include <iostream>
2 #include <vector>
3 #include <boost/intrusive/slist.hpp>
4
5 namespace bi = boost::intrusive;
6
7 struct Widget {
8   Widget(int i_) : i(i_) {}
9   int i;
10  bi::slist_member_hook<> hook;
11};
12
13 using WidgetList = bi::slist<Widget, bi::member_hook<Widget,
14   bi::slist_member_hook<>, &Widget::hook>>;
15
16 int main() {
17  std::vector<Widget> buffer;
18  for (int i = 0; i < 10; ++i) {buffer.push_back(Widget(i));}
19  WidgetList a;
20  for (auto& i : buffer) {a.push_front(i);}
21  for (auto i = a.begin(); i != a.end(); ++i) {
22    if (i != a.begin()) {std::cout << ' ';}
23    std::cout << i->i;
24  }
25  std::cout << '\n';
26  while (!a.empty())
27    {a.erase_after(a.before_begin());};
28 }
```

```cpp
#include <iostream>
#include <vector>
#include <boost/intrusive/list.hpp>

namespace bi = boost::intrusive;
struct Widget : public bi::list_base_hook<> {
  Widget(int i_) : i(i_) {}
  int i;
};

using WidgetList = bi::list<Widget>;

int main() {
  std::vector<Widget> buffer;
  for (int i = 0; i < 10; ++i) {buffer.push_back(Widget(i));}
  WidgetList a;
  for (auto&& i : buffer) {a.push_back(i);}
  for (auto i = a.begin(); i != a.end(); ++i) {
    if (i != a.begin()) {std::cout << ' ';}
    std::cout << i->i;
  }
  std::cout << '\n';
  while (!a.empty()) {a.erase(a.begin());}
}
```

```cpp
#include <iostream>
#include <vector>
#include <boost/intrusive/list.hpp>

namespace bi = boost::intrusive;
struct Widget {
   Widget(int i_) : i(i_) {}
   int i;
   bi::list_member_hook<> hook;
};

using WidgetList = bi::list<Widget, bi::member_hook<Widget,
   bi::list_member_hook<>, &Widget::hook>>;

int main() {
   std::vector<Widget> buffer;
   for (int i = 0; i < 10; ++i) {buffer.push_back(Widget(i));}
   WidgetList a;
   for (auto&& i : buffer) {a.push_back(i);}
   for (auto i = a.begin(); i != a.end(); ++i) {
      if (i != a.begin()) {std::cout << ' ';}
      std::cout << i->i;
   }
   std::cout << '\n';
   while (!a.empty()) {a.erase(a.begin());}
}
```

## 带多个基础钩子的 list

```cpp
#include <iostream>
#include <vector>
#include <boost/intrusive/list.hpp>

namespace bi = boost::intrusive;

struct Alpha {};
struct Beta {};
struct Widget : public bi::list_base_hook<bi::tag<Alpha>>,
  public bi::list_base_hook<bi::tag<Beta>> {
  Widget(int i_) : i(i_) {}
  int i;
};

int main() {
  std::vector<Widget> buffer;
  for (int i = 0; i < 10; ++i) {buffer.push_back(Widget(i));}
bi::list<Widget, bi::base_hook<bi::list_base_hook<bi::tag<Alpha>>>> a;
bi::list<Widget, bi::base_hook<bi::list_base_hook<bi::tag<Beta>>>> b;
for (auto& i : buffer)
{a.push_back(i); b.push_front(i);}
for (auto& w : a) {std::cout << w.i << '\n';}
std::cout << '\n';
for (auto& w : b) {std::cout << w.i << '\n';}
while (!a.empty()) {a.erase(a.begin());}
while (!b.empty()) {b.erase(b.begin());}
}
```

```cpp
#include <iostream>
#include <vector>
#include <boost/intrusive/set.hpp>

namespace bi = boost::intrusive;

struct Widget : public bi::set_base_hook<> {
   Widget(int i_) : i(i_) {}
   bool operator<(const Widget& other) const {return i < other.i;}
   int i;
};

int main() {
   int values[] = {1, 3, 5, 7, 9, 0, 2, 4, 6, 8};
   std::vector<Widget> buffer;
   for (auto i : values) {buffer.push_back(Widget (i));}
   bi::set<Widget> a;
   for (auto& i : buffer) {a.insert(a.end(), i);}
   for (auto& w : a) {std::cout << w.i << '\n';}
   if (a.find(7) != a.end()) {std::cout << "7 is in set\n";}
   while (!a.empty())
      {a.erase(a.begin());}
}
```





```cpp
#include <iostream>
#include <vector>
#include <boost/intrusive/set.hpp>
#include <boost/intrusive/list.hpp>

namespace bi = boost::intrusive;

struct Widget : public bi::set_base_hook<>,
               public bi::list_base_hook<> {
   Widget(int i_) : i(i_) {}
   bool operator<(const Widget& other) const {return i < other.i;}
   int i;
};

int main() {
   int values[] = {1, 3, 5, 7, 9, 0, 2, 4, 6, 8};
   std::vector<Widget> buffer;
   for (auto i : values) {buffer.push_back(Widget (i));}
   bi::set<Widget> a;
   bi::list<Widget> b;
   for (auto& i : buffer) {
      a.insert(a.end(), i); b.push_back(i);}
   if (a.find(7) != a.end()) {std::cout << "found 7\n";}
   for (auto& w : a) {std::cout << w.i << '\n';}
   std::cout << '\n';
   for (auto& w : b) {std::cout << w.i << '\n';}
   while (!a.empty()) {a.erase(a.begin());}
   while (!b.empty()) {b.erase(b.begin());}
}
```

## 使用 set 实现 Map 功能

```cpp
1 #include <iostream>
2 #include <vector>
3 #include <boost/intrusive/set.hpp>
4 
5 namespace bi = boost::intrusive;
6 
7 struct Widget : public bi::set_base_hook<> {
8     Widget(int i_, int j_) : i(i_), j(j_) {}
9     int i;
10    int j;
11 };
12 
13 struct Is_key {
14    using type = int;
15    const type& operator() (const Widget& w) const
16    {return w.i;}
17 };
18 
19 int main() {
20    int values[] = {1, 3, 5, 7, 9, 0, 2, 4, 6, 8};
21    std::vector<Widget> buffer;
22    for (auto i : values) {buffer.push_back(Widget(i, -i));}
23    bi::set<Widget, bi::key_of_value<Is_key>> a;
24    for (auto& i : buffer) {a.insert(a.end(), i);}
25    for (auto& w : a) {std::cout << w.i << ' ' << w.j << '\n';}
26    auto i = a.find(5);
27    std::cout << i->j << '\n';
28    while (!a.empty()) {a.erase(a.begin());}
29 }
```

## 带基础钩子的 unordered_set

```cpp
1 #include <iostream>
2 #include <vector>
3 #include <boost/intrusive/unordered_set.hpp>
4 
5 namespace bi = boost::intrusive;
6 
7 class Widget : public bi::unordered_set_base_hook<> {
8 public:
9 Widget(int value = 0) : value_(value) {}
10 int get_value() const {return value_;}
11 private:
12 int value_;
13 };
14 
15 bool operator==(const Widget& a, const Widget& b)
16 {return a.get_value() == b.get_value();}
17 
18 std::size_t hash_value(const Widget& a) {return std::size_t(a.get_value());}
19 
20 int main() {
21 std::vector<Widget> widgets;
22 for (int i = 0; i < 10; ++i) {widgets.push_back(Widget(i));}
23 using bucket_type = bi::unordered_set<Widget>::bucket_type;
24 using bucket_traits = bi::unordered_set<Widget>::bucket_traits;
25 bucket_type buckets[100];
26 bi::unordered_set<Widget> s(bucket_traits)(buckets, 100));
27 for (auto& w : widgets) {s.insert(w);}
28 for (auto& i : s) {std::cout << i.get_value() << ' \n';}
29 if (s.find(7) != s.end()) {std::cout << "found 7\n";}
30 return 0;
31 }
```

## 第 5.1.4 节

## Boost 迭代器库

- Boost 迭代器库由两部分组成：
  - 1 扩展 C++ 标准迭代器要求的概念体系
  - 2 基于这些概念构建迭代器的组件框架
- 编写符合标准的迭代器很棘手
- 使用 Boost 迭代器库，通常可以显著减少实现符合标准的迭代器所需的代码量

## 正向迭代器示例：不使用 Boost 的迭代器类 (1)

```cpp
#include <type_traits>
#include <iterator>
// singly-linked list node base (for intrusive container)
template <class T> struct slist_node_base {
  slist_node_base(T* next_) : next(next_) {}
  T* next; // pointer to next node in list
};

// single-linked list iterator (const and non-const)
template <class T> class slist_iter {
public:
  using iterator_category = std::forward_iterator_tag;
  using value_type = typename std::remove_const_t<T>;
  using reference = T&;
  using pointer = T*;
  slist_iter(T* node = nullptr) : node_(node) {}
  template <class OtherT, class =
    std::enable_if_t<std::is_convertible_v<OtherT*, T*>>
  slist_iter(const slist_iter<OtherT>& other) : node_(other.node_) {}
  reference operator*() { return *node_; }
  pointer operator->() { return node_; }
  slist_iter& operator++() {
    node_ = node_->next;
    return *this;
  }
slist_iter operator++(int) {
    slist_iter old(*this);
    node_ = node_->next;
    return old;
}
template <class OtherT> bool operator==(const slist_iter<OtherT>& other)
const {return node_ == other.node_;}
template <class OtherT> bool operator!=(const slist_iter<OtherT>& other)
const {return !(*this == other);}
private:
template <class> friend class slist_iter;
T* node_; // pointer to list node
};
```

[链接: SFINAE]

## 正向迭代器示例：使用 Boost 的迭代器类

```cpp
#include <type_traits>
#include <boost/iterator/iterator_facade.hpp>

template <class T> struct slist_node_base {
    slist_node_base(T* next_) : next(next_) {}
    T* next; // pointer to next node in list
};

template <class T> class slist_iter : public boost::iterator_facade<
   slist_iter<T>, T, boost::forward_traversal_tag> {
public:
    using base = typename boost::iterator_facade<slist_iter<T>, T,
        boost::forward_traversal_tag>;
    using typename base::reference;
    using typename base::value_type;
    slist_iter(T* node = nullptr) : node_(node) {}
    template <class OtherT, class =
        std::enable_if_t<std::is_convertible_v<OtherT*, T*>>>
    slist_iter(const slist_iter<OtherT>& other) : node_(other.node_) {}
private:
    reference dereference() const {return *node_;}
    template <class OtherT> bool equal(const slist_iter<OtherT>& other) const
    {return node_ == other.node_;}
    void increment() {node_ = node_->next;}
    template <class> friend class slist_iter;
    friend class boost::iterator_core_access;
    T* node_; // pointer to list node
};
```

```cpp
1 #include <iostream>
2 #include <vector>
3 #include "iterator_facade_2.hpp"
4
5 struct Node : public slist_node_base<Node> {
6   Node(Node* next_, int value_) : slist_node_base<Node>(next_),
7     value(value_) {}
8   int value;
9 };
10
11 int main() {
12   constexpr int num_nodes = 10;
13   std::vector<Node> nodes; nodes.reserve(num_nodes);
14   for (int i = 0; i < num_nodes - 1; ++i)
15     nodes.push_back(Node(&nodes[i + 1], i));
16   nodes.push_back(Node(nullptr, num_nodes - 1));
17   slist_iter<Node> begin(&nodes[0]);
18   slist_iter<Node> end;
19   slist_iter<const Node> cbegin(begin);
20   slist_iter<const Node> cend(end);
21   for (auto i = cbegin; i != cend; ++i) {std::cout << i->value << '\n';}
22   slist_iter<Node> i(begin);
23   slist_iter<const Node> ci(cbegin);
24   // slist_iter<Node> j(cbegin); // ERROR
25   i = begin;
26   // i = ci; // ERROR
27   ci = cbegin;
28   ci = i;
29 }
```

## 随机访问迭代器示例：不使用 Boost 的迭代器类 (2)

```cpp
#include <type_traits>
#include <iterator>
// array element iterator
template <class T> class array_iter {
public:
    using iterator_category = typename std::random_access_iterator_tag;
    using value_type = std::remove_const_t<T>;
    using reference = T&;
    using pointer = T*;
    using difference_type = std::ptrdiff_t;
    array_iter(T* ptr = nullptr) : ptr_(ptr) {}
    template <class OtherT, class =
        std::enable_if_t<std::is_convertible_v<OtherT*, T*>>>
    array_iter(const array_iter<OtherT>& other) : ptr_(other.ptr_) {}
    reference operator*() const {return *ptr_;}
    pointer operator->() const {return ptr_;}
    array_iter& operator++() {
        ++ptr_;
        return *this;
    }
    array_iter operator++(int) {
        array_iter old(*this);
        ++ptr_;
        return old;
    }
    array_iter& operator--() {
        --ptr_;
        return *this;
    }
array_iter operator--(int) {
    array_iter old(*this);
    --ptr_;
    return old;
}

array_iter& operator+=(difference_type n) {
    ptr_ += n;
    return *this;
}

array_iter& operator-=(difference_type n) {
    ptr_ -= n;
    return *this;
}

reference& operator[](difference_type n) const {return ptr_[n];}
array_iter operator+(difference_type n) const
{return array_iter(ptr_ + n);}
difference_type operator-(const array_iter& other) const
{return ptr_ - other.ptr_;}
array_iter operator-(difference_type n) const
{return array_iter(ptr_ - n);}
template <class OtherT> bool operator==(const array_iter<OtherT>& other)
const {return ptr_ == other.ptr_;}
template <class OtherT> bool operator!=(const array_iter<OtherT>& other)
const {return ptr_ != other.ptr_;}
template <class OtherT> bool operator<(const array_iter<OtherT>& other)
const {return ptr_ < other.ptr_;}
template <class OtherT> bool operator>(const array_iter<OtherT>& other)
const {return ptr_ > other.ptr_;}
template <class OtherT> bool operator<=(const array_iter<OtherT>& other)
const {return ptr_ <= other.ptr_;}
```


## 随机访问迭代器示例：不使用 Boost 的迭代器类 (3)

```cpp
template <class OtherT> bool operator>=(const array_iter<OtherT>& other) const {return ptr_ >= other.ptr_;}
private:
template <class> friend class array_iter;
T* ptr_; // pointer to array element
};
template <class T>
array_iter<T> operator+(typename array_iter<T>::difference_type n,
const array_iter<T>& iter) {return array_iter<T>(iter) += n;}
```

## 随机访问迭代器示例：使用 Boost 的迭代器类

```cpp
#include <boost/iterator/iterator_facade.hpp>
#include <type_traits>

// array element iterator
template <class T> class array_iter : public boost::iterator_facade<
array_iter<T>, T, boost::random_access_traversal_tag> {
public:
    using typename boost::iterator_facade<array_iter<T>, T,
        boost::random_access_traversal_tag>::reference;
    using typename boost::iterator_facade<array_iter<T>, T,
        boost::random_access_traversal_tag>::difference_type;
    array_iter(T* ptr = nullptr) : ptr_(ptr) {}
    template <class OtherT, class =
        std::enable_if_t<std::is_convertible_v<OtherT*, T*>>>
    array_iter(const array_iter<OtherT>& other) : ptr_(other.ptr_) {}
private:
    reference dereference() const {return *ptr_;}
    template <class OtherT> bool equal(const array_iter<OtherT>& other) const
    {return ptr_ == other.ptr_;}
    void increment() {++ptr_;}
    void decrement() {--ptr_;}
    void advance(difference_type n) {ptr_ += n;}
    difference_type distance_to(const array_iter& other) const
    {return other.ptr_ - ptr_;}
    template <class> friend class array_iter;
    friend class boost::iterator_core_access;
    T* ptr_; // pointer to array element
};
```

```cpp
#include <iostream>
#include <cassert>
#include "iterator_facade_1.hpp"

int main() {
    char buffer[] = "Hello, World!\n";
    std::size_t length = sizeof(buffer) - 1;
    array_iter<char> begin(buffer);
    array_iter<char> end(buffer + length);
    array_iter<const char> cbegin = begin;
    array_iter<const char> cend = end;
    assert(begin + length == end);
    assert(cbegin + length == end);
    for (auto i = cbegin; i != cend; ++i)
        {std::cout << *i << '\n';}
    array_iter<char> i(begin);
    array_iter<const char> ci(cbegin);
    // array_iter<char> j(cbegin); // ERROR
    i = begin;
    // i = ci; // ERROR
    ci = cbegin;
    ci = i;
}
```

## 第 5.1.5 节

### 杂项示例

```cpp
#include <iostream>
#include <limits>
#include <boost/math/constants/constants.hpp>

int main() {
    namespace bmc = boost::math::constants;

    std::cout.precision(std::numeric_limits<
        long double>::max_digits10);

    constexpr auto f_pi = bmc::pi<float>();
    constexpr auto d_pi = bmc::pi<double>();
    constexpr auto ld_pi = bmc::pi<long double>();

    std::cout << f_pi << '\n';
    std::cout << d_pi << '\n';
    std::cout << ld_pi << '\n';

    constexpr auto f_e = bmc::e<float>();
    constexpr auto d_e = bmc::e<double>();
    constexpr auto ld_e = bmc::e<long double>();

    std::cout << f_e << '\n';
    std::cout << d_e << '\n';
    std::cout << ld_e << '\n';
}
```

```cpp
#include <iostream>
#include <boost/math/constants/constants.hpp>

template <class Real>
Real area_of_circle(Real r) {
    namespace bmc = boost::math::constants;
    return bmc::pi<Real>() * r * r;
}

int main() {
    double r;
    while (std::cin >> r) {
        std::cout << area_of_circle(r) << '\n';
    }
}
```

## 任意精度阶乘计算

```cpp
1 #include <cmath>
2 #include <boost/multiprecision/gmp.hpp>
3 #include <iostream>
4
5 using boost::multiprecision::mpz_int;
6
7 mpz_int factorial(const mpz_int& n) {
8   mpz_int result = 1;
9   for (mpz_int i = n; i >= 2; --i) {
10    result *= i;
11  }
12   return result;
13 }
14
15 int main() {
16   std::cout << factorial(200) << '\n';
17 }
18
19 /* Output:
20 788657867364790503552363213932185062295135977687173263294
21 742533244359449963403342920304284011984623904177212138919
22 638830257642790242637105061926624952829931113462857270763
23 317237396988943922445621451664240254033291864131227428294
24 853277524242407573903240321257405579568660226031904170324
25 062351700858796178922227896237038973747200000000000000000
26 0000000000000000000000000000000000000000
27 */
```

## multi_array 示例

```cpp
#include <boost/multi_array.hpp>
#include <iostream>
#include <iomanip>

int main() {
    using Array2 = boost::multi_array<int, 2>;
    int num_rows = 5;
    int num_cols = 7;
    Array2 a(boost::extents[num_rows][num_cols]);
    for (int row = 0; row < num_rows; ++row) {
        for (int col = 0; col < num_cols; ++col) {
            a[row][col] = num_cols * row + col;
        }
    }
    Array2 b(a);
    assert(b.shape()[0] == num_rows && b.shape()[1] == num_cols);
    Array2 c;
    c.resize(boost::extents[b.shape()[0]][b.shape()[1]]);
    c = b;
    for (int row = 0; row < num_rows; ++row) {
        for (int col = 0; col < num_cols; ++col) {
            if (col) {std::cout << ' ';}
            std::cout << std::setw(2) << c[row][col];
        }
        std::cout << '\n';
    }
}
```

## 基于 multi_array 的二维数组类（续）

```cpp
1 #include <boost/multi_array.hpp>
2 #include <iostream>
3 #include <iomanip>
4
5 template <class T>
6 class array2 {
7 public:
8     using value_type = T;
9     array2(int num_rows = 0, int num_cols = 0) :
10         a_(boost::extents[num_rows][num_cols]) {}
11     array2(const array2& other) : a_(other.a_) {}
12     array2& operator=(const array2& other) {
13         if (this != &other) {
14             a_.resize(boost::extents[other.a_.shape()[0]][
15                 other.a_.shape()[1]]);
16             a_ = other.a_;
17         }
18         return *this;
19     }
20     int num_rows() const {return a_.shape()[0];}
21     int num_cols() const {return a_.shape()[1];}
22     const value_type& operator()(int row, int col) const
23         {return a_[row][col];}
24     value_type& operator()(int row, int col) {return a_[row][col];}
25 private:
26     using array = boost::multi_array<T, 2>;
27     array a_;
28 };
29 template <class T>
30 std::ostream& operator<<(std::ostream& out, const array2<T>& a) {
31     auto width = out.width();
32     for (int row = 0; row < a.num_rows(); ++row) {
33         for (int col = 0; col < a.num_cols(); ++col) {
34             if (col) {out << ' ';}
35             out << std::setw(width) << a(row, col);
36         }
37         out << '\n';
38     }
39     return out;
40 }
41
42 int main() {
43     array2<int> a(5, 7);
44     for (int row = 0; row < a.num_rows(); ++row) {
45         for (int col = 0; col < a.num_cols(); ++col) {
46             a(row, col) = a.num_cols() * row + col;
47         }
48     }
49
50     array2<int> b(a);
51     std::cout << "a:\n" << std::setw(2) << a;
52     std::cout << "b:\n" << std::setw(2) << b;
53 }
```

## 程序选项示例

```cpp
#include <iostream>
#include <string>
#include <boost/program_options.hpp>

int main(int argc, char** argv) {
    namespace po = boost::program_options;
    po::options_description desc("Allowed options");
    desc.add_options()
        ("help,h", "Print help information.")
        ("count,c", po::value<int>()->default_value(1), "Specify count.")
        ("file,f", po::value<std::string>(), "Specify file name.");
    po::variables_map vm;
    try {
        po::store(po::parse_command_line(argc, argv, desc), vm);
        po::notify(vm);
    } catch (po::error& e) {
        std::cerr << "usage:\n" << desc << '\n';
        return 1;
    }
    if (vm.count("help")) {std::cout << desc << "\n"; return 1;}
    if (vm.count("file")) {
        std::cout << "file: " << vm["file"].as<std::string>() << '\n';
    }
    if (vm.count("count")) {
        std::cout << "count: " << vm["count"].as<int>() << '\n';
    }
    return 0;
}
```

## 有理数示例

```cpp
#include <iostream>
#include <cassert>
#include <boost/rational.hpp>
#include <exception>

int main() {
    using boost::rational;
    const rational<int> zero;
    rational<int> three(3);
    rational<int> ninth(1, 9);
    rational<int> third(1, 3);
    auto result = three * ninth;
    assert(result == third);
    try {
        std::cout << three / zero << '\n';
    } catch (const boost::bad_rational& e) {
        std::cout << "bad rational " << e.what() << '\n';
    }
    // rational<int> x(1.5); // ERROR: no matching call
    // result = 3.0; // ERROR: no matching call
    result = 42;
    assert(result == rational<int>(42));
    std::cout << result << '\n';
}
```




## 第 5.1.6 节

## 参考文献

- 1. Boost C++ Libraries 网站，http://www.boost.org.
- 2. Boost 库孵化器网站，http://www.blincubator.com.
- 3. B. Schaling，《Boost C++ 库》，http://theboostcplibraries.com. [这是 Schaling 关于 Boost 的书的在线版本。]

- 1. Boris Schaling. Boost 中的容器. C++ Now, 2013. 可在线查阅 https://youtu.be/FM-fUjhoCp0.
- 2. Boris Schaling. Boost.Graph 入门. C++ Now, 2013. 可在线查阅 https://youtu.be/uYvBH7TZlFk.
- 3. Nat Goodspeed. Fiber 库. C++ Now, 2016. 可在线查阅 https://youtu.be/gcNphOwUUb0.
- 4. Kyle Lutz. Boost.Compute: 用于 GPU/并行计算的库. C++ Now, 2015. 可在线查阅 https://youtu.be/q7oCblCtTT8.

## 第 5.2 节

## 计算几何算法库 (CGAL)

- 功能非常强大的开源 C++ 库，用于几何计算
- 许多商业组织使用，例如：英国电信、波音、法国电信、GE Health Care、The MathWorks
- 文档非常完善（详尽手册，超过 4000 页）
- 提供表示各种几何对象的数据类型，例如：
  - 点、线、平面、多边形
  - Voronoi 图
  - 2D、3D 和 dD 三角剖分
  - 多边形网格
  - 动态数据结构
- 提供操作这些数据类型的算法
- 适用于 Microsoft Windows 和 Unix/Linux 平台
- 某些 Linux 发行版已提供 CGAL 软件包（例如，Fedora 软件包：CGAL、CGAL-devel、CGAL-demos-source）
- 网站：http://www.cgal.org
- 在线手册（最新版本）：http://www.cgal.org/Manual/latest

### CGAL（续）

- 提供对多边形网格的支持

- 可以读取/写入各种常见格式的多边形网格数据

- 内置支持多种细分方案

- 通过使用 CGAL，可以大大简化实现使用细分曲面或小波变换处理多边形网格的方法所需的工作量

- 在 CGAL 手册中，最相关的材料涉及：
  - 2D 和 3D 线性几何内核
  - 3D 多面体曲面
  - 3D 曲面细分方法

### 句柄

- 句柄：用于引用存储在某些数据结构中的元素的对象（即，对象可以被解引用以获取对元素的访问）

- 对于存储类型 T 元素的数据结构，句柄类型可能是：
  - 简单指针（即，T*）
  - 智能指针（即，表现得像指针的用户定义类型）

- 句柄类型示例：
  - 用于访问多边形网格的顶点、面、半边的类型

| a | d | g | b | e | h | c | f |
|---|---|---|---|---|---|---|---|

### 线性序列

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1215_0.png)

### 循环序列

- 线性序列：
  - 有明确定义的第一个和最后一个元素
  - 与迭代器模型匹配良好
- 循环序列：
  - 没有明确定义的第一个和最后一个元素
  - 与迭代器模型匹配不佳

迭代器非常有用，但旨在用于元素的线性序列（即，具有明确定义的第一个和最后一个元素的序列）

通常希望为元素的循环序列提供类似迭代器的功能

环游器：允许遍历循环元素序列中元素的对象

环游器类型示例：

允许遍历多边形网格中顶点上所有半边的类型

允许遍历多边形网格中面上所有半边的类型

环游器有 const 和 mutable（即，非 const）形式

mutable 环游器可用于修改引用的元素，而 const 环游器不能

### 第 5.2.1 节

## 几何内核

### 实数类型

- **float**: 单精度浮点类型
- **double**: 双精度浮点类型
- **Interval_nt**: 区间算术类型
- **MP_Float**: 任意精度浮点类型

### MP_Float 类

- MP_Float 是任意精度浮点类型

- 加法、减法和乘法精确计算

- 不提供除法或平方根（通常不成问题，因为除法很少需要，在几何计算中几乎总是避免使用平方根）

- 没有舍入误差

- 除非涉及天文数字大的数字，否则没有溢出错误（任意长度尾数；积分值双指数可能溢出，但极不可能）

- 非常慢，可能需要大量内存（无界）

- 默认构造函数不会初始化为特定值

- MP_Float 的流插入器（即，operator<<）首先将 MP_Float 转换为 double，然后输出结果

- MP_Float 的流提取器（即，operator>>）首先读取 double，然后转换为 MP_Float

```
1 #include <iostream>
2 #include <CGAL/MP_Float.h>
3
4 int main() {
5     CGAL::MP_Float x;
6     CGAL::MP_Float y;
7     if (!(std::cin >> x >> y)) {return 1;}
8     if (x < y) {
9         std::cout << x << " is less than " << y << '\n';
10     }
11     CGAL::MP_Float z = -(x + y) * (x - y) + x;
12     std::cout << z << '\n';
13 }
```

- 声明为：`template <bool M = true> Interval_nt<M>`
- M 指示是否启用安全舍入模式
- 如果启用安全舍入模式，舍入模式始终恢复为向零舍入（C++ 要求）；如果不使用安全舍入模式，必须小心
- 当不使用安全舍入模式时，更快，但需要担心诸如编译器选项 `-frounding-math` 之类的事情
- `using` `Interval_nt_advanced = Interval_nt<false>`;（即，`Interval_nt_advanced` 是禁用安全舍入模式的 `Interval_nt`）
- 区间算术数字类型（内部使用浮点类型）
- 表示区间 [a,b]
- 每个算术操作执行两次，一次向 -∞ 舍入以生成结果 a'，一次向 +∞ 舍入以生成结果 b'
- 真实答案必须位于区间 [a',b'] 上
- 大约是内置浮点类型的两倍时间开销

### 几何内核

- 表示几何对象（例如，点、线、线段、射线、平面、三角形、圆、）
- 2 或 3 维中的点
- 提供对几何对象的操作（例如，交点、组合）
- 允许测试涉及几何对象的某些条件（例如，共线、共面、相等）

### 点表示

- 笛卡尔内核：坐标以笛卡尔形式表示

- 齐次内核：坐标以齐次形式表示

- 以笛卡尔形式表示坐标的几何内核

- 声明：
- `template <class F> Simple_cartesian<F>`

- 声明：
- `template <class F> Cartesian<F>`

- F 字段数字类型（用于表示坐标）

- F 通常选择为 **double**

- Cartesian 是 Simple_cartesian 的引用计数版本，允许更高效地复制对象

- 如果频繁发生复制，可能更倾向于使用 Cartesian

- 以齐次形式表示坐标的几何内核

- 声明：
- `template <class R> Simple_homogeneous<R>`

- 声明：
- `template <class R> Homogeneous<R>`

- R 环数字类型，用于表示有理坐标的分子和分母

- Homogeneous 是 Simple_homogeneous 的引用计数版本，允许更高效地复制对象

- 如果频繁发生复制，可能更倾向于使用 Homogeneous

- 从其他对象生成新的几何对象
- 结果不是少数可枚举值之一
- 结果是数值的（例如，涉及实数）
- 从两个点创建线段
- 从三个点创建三角形
- 从三个（非共面）点创建平面
- 从三个（非共线）点创建圆
- 查找线和平面的交点
- 精确构造：由构造生成的任何新几何对象都被精确表示（即，没有舍入/溢出错误）
- 不精确构造：新创建的几何对象不保证被精确表示（例如，由于舍入错误）
- 非常重要的是要意识到所使用的内核是否提供精确构造；这会影响你编写代码的方式！！！





- 不涉及任何新计算的数值数据
- 结果是非常小的一组值之一，例如布尔类型或枚举类型
- 通常用于做出决策（即，影响控制流）
- 三个点是否共线（真或假）
- 四个点是否共面（真或假）
- 点相对于有向直线的位置（左侧、右侧或在直线上）
- 点相对于有向圆的位置（内部、外部或在圆上）
- 精确谓词：测试结果保证正确（即，结果仿佛由精确计算确定）
- 不精确谓词：测试结果可能不正确（例如，由于舍入/溢出错误）
- 极其重要的是要意识到所使用的内核是否提供精确谓词；这会影响你编写代码的方式!!!

| Member Type | Description |
| :--- | :--- |
| FT | 场数字类型（例如，**double**） |
| RT | 环数字类型（例如，**int**） |
| Boolean | 布尔类型（**bool** 或 Uncertain<**bool**>） |
| Sign | 符号（Sign 或 Uncertain<Sign>） |
| Comparison_result | 比较结果（Comparison_result 或 Uncertain<Comparison_result>） |
| Orientation | 方位（Orientation 或 Uncertain<Orientation>） |
| Oriented_side | 有向侧（Oriented_side 或 Uncertain<Oriented_side>） |
| Bounded_side | 有界侧（Bounded_side 或 Uncertain<Bounded_side>） |
| Angle | 角度（Angle 或 Uncertain<Angle>） |

| Member Type | Description |
|---|---|
| Point_2 | 二维点 |
| Vector_2 | 二维向量 |
| Direction_2 | 二维方向 |
| Line_2 | 二维直线 |
| Ray_2 | 二维射线 |
| Segment_2 | 二维线段 |
| Triangle_2 | 二维三角形 |
| Iso_rectangle_2 | 二维轴对齐矩形 |
| Circle_2 | 二维圆 |

| Member Type | Description |
| --- | --- |
| Point_3 | 三维点 |
| Vector_3 | 三维向量 |
| Direction_3 | 三维方向 |
| Iso_cuboid_3 | 三维轴对齐长方体 |
| Line_3 | 三维直线 |
| Ray_3 | 三维射线 |
| Circle_3 | 三维圆 |
| Sphere_3 | 三维球体 |
| Segment_3 | 三维线段 |
| Plane_3 | 三维平面 |
| Triangle_3 | 三维三角形 |
| Tetrahedron_3 | 三维四面体 |

- 坐标表示
- 精确或不精确构造
- 精确或不精确谓词
- 在实践中，几乎总是需要精确谓词
- 如果代码设计良好，通常可以避免对精确构造的需求
- 对于 T 选为具有舍入/溢出错误的任何数值类型（例如，**float**、**double**、**long double**），以下内核不提供精确构造或精确谓词：
  - `Simple_cartesian<T>`
  - `Cartesian<T>`
  - `Simple_homogeneous<T>`
  - `Homogeneous<T>`

- 用于将具有不精确谓词的内核转换为具有精确谓词的内核的类
- 声明为：
  `template <class K> Filtered_kernel<K>`
- K 是用于创建过滤内核的内核
- K 的谓词被使用数值类型 Interval_nt 的谓词替换
- 如果区间算术可以得出可靠答案，则使用结果
- 否则，抛出异常并由类捕获，并使用 MP_Float 的谓词
- 对于 Simple_cartesian<double> 的精确谓词，请使用：
  `Filtered_kernel<Simple_cartesian<double>>` 或等价地 `Exact_predicates_inexact_constructions_kernel`
- `Exact_predicates_inexact_constructions_kernel` 非常常用

## 编写自定义精确谓词

- 精确谓词在任何点都不能依赖于不精确的计算
- 不使用浮点算术（因为它有舍入误差）
- 不使用可能溢出的整数算术
- 不使用不精确构造
- 不使用不精确谓词
- Filtered_predicate 可能有帮助

用于生成高效精确谓词的谓词函子适配器

声明为：

```
template <class EP, class FP, class CE, class CF>
Filtered_predicate<EP, FP, CE, CF>
```

EP 是精确谓词（通常使用任意精度类型，例如 MP_Float）

FP 是过滤谓词（通常使用区间算术类型，例如 Interval_nt）

CE 和 CF 是用于将未过滤谓词的参数转换为精确谓词和过滤谓词所用类型的函数对象

必须小心未过滤谓词中使用的操作被插入到 Filtered_kernel 中

对于内核环数字类型 RT，可以安全地使用加法、减法和乘法

也可以安全地使用 sign

## 执行过滤谓词

过滤谓词函子的代码执行过程如下：

1. 对数值类型调用未过滤（即原始）谓词函数对象
   CGAL::Interval_nt<**false**>
   如果区间算术类型上的任何操作产生不确定结果（例如，CGAL::sign），则抛出异常，抛出的异常由过滤谓词函数对象捕获

2. 如果未抛出异常（因此未过滤函数对象正常返回），则返回未过滤函数对象的返回值（完成）；否则，继续

3. 对数值类型 CGAL::MP_Float 调用未过滤谓词函数对象

4. 返回未过滤函数对象的返回值

```
1 #include <CGAL/Cartesian.h>
2 #include <CGAL/MP_Float.h>
3 #include <CGAL/Interval_nt.h>
4 #include <CGAL/Filtered_predicate.h>
5 #include <CGAL/Cartesian_converter.h>
6
7 template <class K>
8 struct Test_orientation_2 {
9   using RT = typename K::RT;
10  using Point_2 = typename K::Point_2;
11  using result_type = typename K::Orientation;
12  result_type operator() (const Point_2& p, const Point_2& q,
13   const Point_2& r) const {
14    RT prx = p.x() - r.x();
15    RT pry = p.y() - r.y();
16    RT qrx = q.x() - r.x();
17    RT qry = q.y() - r.y();
18    return CGAL::sign(prx * qry - qrx * pry);
19   }
20 };
21
22 using Kernel = CGAL::Cartesian<double>;
23 using Ia_kernel = CGAL::Cartesian<CGAL::Interval_nt<false>>;
24 using Exact_kernel = CGAL::Cartesian<CGAL::MP_Float>;
25 using Test_orientation = CGAL::Filtered_predicate<
26   Test_orientation_2<Exact_kernel>,
27   Test_orientation_2<Ia_kernel>,
28   CGAL::Cartesian_converter<Kernel, Exact_kernel>,
29   CGAL::Cartesian_converter<Kernel, Ia_kernel>
30 >;
31
32 int main() {
33   double big = 1e50;
34   Kernel::Point_2 p(0.0, 0.0), q(1.0, 1.0), r(2.0 * big, 2.0 * big);
35   Test_orientation orientation;
36   std::cout << orientation(p, q, r) << "\n";
37 }
```

例如，在上一张幻灯片中，过滤谓词函数对象的执行过程如下：

1. 调用
   Test_orientation_2<Cartesian<CGAL::Interval_nt<false>>> 函数对象，点为 ([0,0],[0,0]), ([1,1],[1,1]),
   ([2*10^50, 2*10^50],[2*10^50, 2*10^50])

2. 对 [-1.55414*10^85, 1.55414*10^85] 调用 CGAL::sign，导致抛出异常

3. 异常被过滤谓词代码捕获

4. 调用 Test_orientation_2<Cartesian<CGAL::MP_Float>> 函数对象，点为 (0,0), (1,1), (2*10^50, 2*10^50)

5. 对 0 调用 CGAL::sign，返回值为 0

6. 过滤谓词返回 0

至关重要的是，所有算术操作都使用 RT 而不是 **double**（或 **float**）；否则，将使用错误的数值类型进行算术计算，这将阻止谓词正确（即，精确）

## 第 5.2.2 节

### 多边形网格

## Polyhedron_3 类

- 表示多面体表面（即多边形网格），由顶点、边和面以及它们之间的关联关系组成

- 每条边由一对半边表示

- Polyhedron_3 类的声明：

```
template <class Kernel,
class PolyhedronItems = CGAL::Polyhedron_items_3,
template <class T, class I>
class HalfedgeDS = CGAL::HalfedgeDS_default,
class Alloc = CGAL_ALLOCATOR(int)>
class Polyhedron_3;
```

- Kernel 是几何内核，指定点的表示方式等事项，并提供基本的几何操作/谓词（例如，CGAL::Cartesian<double> 和 CGAL::Filtered_kernel<CGAL::Cartesian<double>>）

- PolyhedronItems 指定表示顶点和面的数据类型（在许多情况下，默认值足够）

- HalfedgeDS 指定表示多边形网格的半边数据结构，Alloc 指定分配器（默认值应足够）





## 基本类型

| 类型 | 描述 |
| --- | --- |
| Vertex | 顶点类型 |
| Halfedge | 半边类型 |
| Facet | 面类型 |
| Point_3 | 点类型（用于顶点） |

## 句柄

| 类型 | 描述 |
| --- | --- |
| Vertex_const_handle | 指向顶点的 const 句柄 |
| Vertex_handle | 指向顶点的句柄 |
| Halfedge_const_handle | 指向半边的 const 句柄 |
| Halfedge_handle | 指向半边的句柄 |
| Facet_const_handle | 指向面的 const 句柄 |
| Facet_handle | 指向面的句柄 |

## 迭代器

| 类型 | 描述 |
| --- | --- |
| `Vertex_const_iterator` | 遍历所有顶点的 const 迭代器 |
| `Vertex_iterator` | 遍历所有顶点的迭代器 |
| `Halfedge_const_iterator` | 遍历所有半边的 const 迭代器 |
| `Halfedge_iterator` | 遍历所有半边的迭代器 |
| `Facet_const_iterator` | 遍历所有面的 const 迭代器 |
| `Facet_iterator` | 遍历所有面的迭代器 |
| `Edge_const_iterator` | 遍历所有边的 const 迭代器（每隔一个半边） |
| `Edge_iterator` | 遍历所有边的迭代器（每隔一个半边） |

## 循环迭代器

| 类型 | 描述 |
| --- | --- |
| Halfedge_around_vertex_const_circulator | 围绕顶点的半边 const 循环迭代器（顺时针） |
| Halfedge_around_vertex_circulator | 围绕顶点的半边循环迭代器（顺时针） |
| Halfedge_around_facet_const_circulator | 围绕面的半边 const 循环迭代器（逆时针） |
| Halfedge_around_facet_circulator | 围绕面的半边循环迭代器（逆时针） |

## 大小

| 名称 | 描述 |
| --- | --- |
| size_of_vertices | 获取顶点数量 |
| size_of_halfedges | 获取半边数量 |
| size_of_facets | 获取面数量 |

## 迭代器

| 名称 | 描述 |
| --- | --- |
| vertices_begin | 网格中第一个顶点的迭代器 |
| vertices_end | 越过末尾的顶点迭代器 |
| halfedges_begin | 网格中第一个半边的迭代器 |
| halfedges_end | 越过末尾的半边迭代器 |
| facets_begin | 网格中第一个面的迭代器 |
| facets_end | 越过末尾的面迭代器 |
| edges_begin | 网格中第一个边的迭代器 |
| edges_end | 越过末尾的边迭代器 |

## 组合谓词

| 名称 | 描述 |
| --- | --- |
| is_closed | 如果没有边界边（无边界），则为 true |
| is_pure_triangle | 如果所有面都是三角形，则为 true |
| is_pure_quad | 如果所有面都是四边形，则为 true |

## 边界半边

| 名称 | 描述 |
| --- | --- |
| normalized_border_is_valid | 如果边界已规范化，则为 true |
| normalize_border | 对半边进行排序，使非边界边在边界边之前（即规范化边界） |
| size_of_border_halfedges | 获取边界半边数量（边界必须已规范化） |
| size_of_border_edges | 获取边界边数量（边界必须已规范化） |
| border_halfedges_begin | 从边界边开始的半边迭代器（边界必须已规范化） |
| border_edges_begin | 从边界边开始的边迭代器（边界必须已规范化） |

## 面

- `Facet` 类型表示多面体表面中的面（即面）
- `Facet` 对应的实际类类型取决于 `Polyhedron_3` 类中 `PolyhedronItems` 模板参数的选择
- 取决于 `Facet` 所指的实际类类型，`Facet` 类提供的功能级别可能不同（例如，可用的函数成员可能不同）
- `Facet` 类可能包含以下可选信息：
  - 平面方程（对应包含面的平面）
  - 与面相关联的半边的句柄
- `Facet` 类中的一些成员函数提供对围绕面的半边循环迭代器的访问
- 围绕面的半边循环迭代器可以是单向或双向的

## 仅在支持面平面时可用的操作

| 名称 | 描述 |
| --- | --- |
| plane | 获取平面方程 |

## 仅在支持面半边时可用的操作

| 名称 | 描述 |
| --- | --- |
| halfedge | 获取与面相关联的半边 |
| facet_begin | 获取围绕面的半边循环迭代器（逆时针） |
| set_halfedge | 设置关联的半边 |
| facet_degree | 获取面的度（即面边界上的边数） |
| is_triangle | 如果面是三角形，则为 true |
| is_quad | 如果面是四边形，则为 true |

## 顶点

- `Vertex` 类型表示多面体表面中的顶点
- `Vertex` 对应的实际类类型取决于 `Polyhedron_3` 类中 `PolyhedronItems` 模板参数的选择
- 取决于 `Vertex` 所指的实际类类型，`Vertex` 类提供的功能级别可能不同（例如，可用的函数成员可能不同）
- `Vertex` 类可能包含以下可选信息：
  - 点（对应顶点位置）
  - 与顶点相关联的半边的句柄
- `Vertex` 类中的一些成员函数提供对围绕顶点的半边循环迭代器的访问
- 围绕顶点的半边循环迭代器可以是单向或双向的

## 仅在支持顶点点时可用的操作

| 名称 | 描述 |
| --- | --- |
| point | 获取与顶点关联的点 |

## 仅在支持顶点半边时可用的操作

| 名称 | 描述 |
| --- | --- |
| halfedge | 获取与顶点相关联的半边 |
| vertex_begin | 围绕顶点的半边循环迭代器（顺时针） |
| set_halfedge | 设置关联的半边 |
| vertex_degree | 获取顶点的价数 |
| is_bivalent | 如果顶点价数为二，则为 true |
| is_trivalent | 如果顶点价数为三，则为 true |

## 半边

- Halfedge 类型表示多面体表面中的半边
- Halfedge 对应的实际类类型取决于 `Polyhedron_3` 类中 `PolyhedronItems` 模板参数的选择
- 取决于 Halfedge 所指的实际类类型，Halfedge 类提供的功能级别可能不同（例如，可用的函数成员可能不同）
- 每个半边直接关联一个顶点和一个面，分别称为关联顶点和关联面
- **关联顶点** 是半边 *末端* 的顶点
- **关联面** 是半边 *左侧* 的面

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1250_0.png)

- 半边包含：
  - 围绕关联面逆时针方向的下一个半边的句柄
  - 对面半边的句柄
- 这两个句柄共同允许高效地遍历：
  - 仅按逆时针方向围绕面的半边；以及
  - 仅按顺时针方向围绕顶点的半边
- 半边可选包含：
  - 围绕关联面逆时针方向的前一个半边的句柄
- 添加此可选句柄允许高效地遍历：
  - 同时按顺时针和逆时针方向围绕面的半边；以及
  - 同时按顺时针和逆时针方向围绕顶点的半边
- 半边还可包含以下可选信息：
  - 关联顶点的句柄
  - 关联面的句柄
- 如果 Halfedge 类提供 `prev` 成员函数，则围绕顶点和围绕面的半边循环迭代器是双向的；否则，它们仅为单向的

## 邻接查询

| 名称 | 描述 |
| --- | --- |
| opposite | 获取对面半边 |
| next | 获取同一面上按逆时针顺序的下一个半边 |
| prev | 获取同一面上按逆时针顺序的前一个半边 |
| next_on_vertex | 获取同一顶点上按顺时针顺序的下一个半边 |
| prev_on_vertex | 获取同一顶点上按顺时针顺序的前一个半边 |

## 循环迭代器

| 名称 | 描述 |
| --- | --- |
| vertex_begin | 获取关联顶点的围绕顶点的半边循环迭代器（顺时针顺序） |
| facet_begin | 获取关联面的围绕面的半边循环迭代器（逆时针顺序） |

## 边界查询

| 名称 | 描述 |
| --- | --- |
| `is_border` | 如果是边界半边，则为 true |
| `is_border_edge` | 如果关联边在边界上，则为 true |

## 顶点价数查询

| 名称 | 描述 |
| --- | --- |
| `vertex_degree` | 获取关联顶点的价数 |
| `is_bivalent` | 如果关联顶点价数为二，则为 true |
| `is_trivalent` | 如果关联顶点价数为三，则为 true |

## 面度查询

| 名称 | 描述 |
| --- | --- |
| `facet_degree` | 获取关联面的度 |
| `is_triangle` | 如果关联面是三角形，则为 true |
| `is_quad` | 如果关联面是四边形，则为 true |





## Operations Available If Halfedge Vertex Supported

| 名称 | 描述 |
| --- | --- |
| vertex | 获取半边关联顶点的句柄 |

## Operations Available If Halfedge Facet Supported

| 名称 | 描述 |
| --- | --- |
| facet | 获取半边关联面的句柄 |

- h->facet()
- h->next_on_vertex()
- h->next()
- h->prev()
- h->opposite() -> vertex()
- h
- h->vertex()
- h->opposite()
- h->prev_on_vertex()
- h->opposite() -> facet()

- operator<< 和 operator>> 已为 I/O 重载
- 以 OFF 格式读取和写入多边形网格数据

- 注意对 `Polyhedron_3` 的操作可能会使句柄、迭代器或环绕器失效
- 围绕顶点的半边环绕器和围绕面的半边环绕器按相反方向迭代（即 CCW 与 CW）
- 注意 const 正确性（例如，const 与可变句柄/迭代器/环绕器）
- 某些 `Polyhedron_3` 操作仅在边界规范化时有效（例如，`size_of_border_halfedges`、`size_of_border_edges`）
- 与边界边关联的两个半边中恰好 *一个* 是边界半边

## Section 5.2.3

### Surface Subdivision Methods

### Subdivision Methods

- 提供多个函数用于对多边形网格（由 Polyhedron_3 表示）进行细分
- 通用细分函数应用特定的拓扑细化规则，但允许任意几何细化规则
- 特定细分函数应用特定的细分方法
- 包含在 CGAL::Subdivision_method_3 命名空间中

## Generic Subdivision Methods

| 函数 | 描述 |
| --- | --- |
| PQQ | 使用任意几何细化规则执行原始四边形四等分 |
| PTQ | 使用任意几何细化规则执行原始三角形四等分 |
| DQQ | 使用任意几何细化规则执行对偶四边形四等分 |
| Sqrt3 | 使用任意几何细化规则执行 $\sqrt{3}$ 拓扑细化 |

## Specific Subdivision Methods

| 函数 | 描述 |
| --- | --- |
| CatmullClark_subdivision | 执行 Catmull-Clark 细分 |
| Loop_subdivision | 执行 Loop 细分 |
| DooSabin_subdivision | 执行 Doo-Sabin 细分 |
| Sqrt3_subdivision | 执行 Kobbelt $\sqrt{3}$ 细分 |

## Section 5.2.4

### Example Programs

- 本程序生成一个对应于四面体的简单三角网格。
- 首先，构建一个对应于四面体的多边形网格。
- 然后，将生成的网格以 Object File Format (OFF) 格式写入标准输出。

- 本程序从多边形网格中提取一些基本信息。
- 首先，以 Object File Format (OFF) 格式从标准输入读取多边形网格。
- 然后，从网格中提取各种信息，包括：
  - 网格类型（例如，三角形、四边形或一般类型）
  - 网格中的顶点数、边数、面数和半边数
  - 网格中顶点的最小、最大和平均价数
  - 网格中非平面面的数量
- 上述信息将打印到标准输出。

## Mesh Subdivision Program: meshSubdivide

- 本程序对多边形网格执行细分操作。
- 首先，以 Object File Format (OFF) 格式从标准输入读取网格。
- 接下来，使用指定细分方法的给定迭代次数对网格进行细化。
- 最后，将细化后的网格以 OFF 格式写入标准输出。
- 支持多种细分方案，包括：Loop、Catmull-Clark、Doo-Sabin 和 Kobbelt \(\sqrt{3}\)。

## Section 5.3

### OpenGL Utility Toolkit (GLUT)

- 面向 OpenGL 的简单窗口 API
- 旨在用于小型到中型 OpenGL 程序
- C 语言绑定
- 与窗口系统无关
- 支持大多数主流操作系统（Microsoft Windows、Linux/Unix）
- 提供窗口管理功能（例如，创建/销毁窗口、显示/调整窗口大小，以及查询/设置窗口属性）
- 允许用户输入（例如，通过键盘、鼠标）
- 用于绘制常见线框/实体 3D 对象的例程，例如球体、环面和著名的茶壶模型
- 注册回调函数以处理各种类型的事件（例如，显示、调整大小、键盘、特殊键盘、鼠标、计时器、空闲），然后循环处理事件
- 名为 Freeglut 的 GLUT 开源实现可从 http://sourceforge.net/projects/freeglut 获取

## Event-Driven Model

- 事件驱动模型：程序流程由事件（例如，鼠标单击、按键）决定
- 使用事件驱动模型的应用程序执行一些初始化，然后在整个执行期间进入事件处理循环
- 事件处理循环的每次迭代执行以下操作：
  1. 等待事件
  2. 处理事件
- 许多用于构建图形用户界面（GUI）的库都采用事件驱动模型
- GLUT 使用事件驱动模型

### Structure of GLUT Application

1. 通过调用 `glutInit` 初始化 GLUT 库
2. 设置显示模式（通过 `glutInitDisplayMode`）
3. 执行任何其他初始化，例如：
   - [ ] 创建窗口（通过 `glutCreateWindow`）
   - [ ] 注册回调函数以处理各种类型的事件（例如，通过 `glutDisplayFunc`、`glutReshapeFunc`、`glutKeyboardFunc`）
   - [ ] 设置初始 OpenGL 状态（例如，深度缓冲、着色、光照、清除颜色）
4. 通过调用 `glutMainLoop` 进入主事件处理循环 [注意 `glutMainLoop` 永不返回。]

- GL（或 GLUT）目录中的 OpenGL 和 GLUT 头文件
- 要使用 GLUT，需要包含 GL（或 GLUT）目录中的 glut.h
- 头文件 glut.h 还包含所有必要的 OpenGL 头文件（例如，gl.h、glu.h、glext.h）

| 事件类型 | 描述 |
| --- | --- |
| display | 窗口内容需要显示 |
| overlay display | 叠加平面内容需要显示 |
| reshape | 窗口已调整大小 |
| keyboard | 按键已按下 |
| mouse | 鼠标按钮已按下或释放 |
| motion | 一个或多个按钮按下时鼠标在窗口内移动 |
| passive motion | 未按下任何按钮时鼠标在窗口内移动 |
| visibility | 窗口可见性已更改（被遮挡与未被遮挡） |
| entry | 鼠标已离开或进入窗口 |
| special keyboard | 特殊键已按下（例如，方向键、功能键） |

| 事件类型 | 描述 |
| --- | --- |
| spaceball motion | 已发生 spaceball 平移 |
| spaceball rotate | 已发生 spaceball 旋转 |
| spaceball button | spaceball 按钮已按下或释放 |
| button box | 已发生按钮盒活动 |
| dials | 已发生拨盘活动 |
| tablet motion | 已发生数位板移动 |
| tablet button | 数位板按钮已按下或释放 |
| menu status | 菜单状态更改 |
| idle | 未发生事件活动 |
| timer | 计时器已过期 |

## Initialization

| 函数 | 描述 |
| --- | --- |
| glutInit | 初始化 GLUT 库 |
| glutInitWindowSize | 为 glutCreateWindow 设置初始窗口大小 |
| glutInitWindowPosition | 为 glutCreateWindow 设置初始窗口位置 |
| glutInitDisplayMode | 设置初始显示模式 |

## Beginning Event Processing

| 函数 | 描述 |
| --- | --- |
| glutMainLoop | 进入 GLUT 事件处理循环 |

## Window Management

| 函数 | 描述 |
| --- | --- |
| glutCreateWindow | 创建顶级窗口 |
| glutCreateSubWindow | 创建子窗口 |
| glutSetWindow | 设置当前窗口 |
| glutGetWindow | 获取当前窗口 |
| glutDestroyWindow | 销毁指定窗口 |
| glutPostRedisplay | 标记当前窗口需要重新显示 |
| glutSwapBuffers | 如果当前窗口双缓冲，则交换其缓冲区（通过 glFlush 刷新图形输出） |
| glutPositionWindow | 请求更改当前窗口的位置 |
| glutReshapeWindow | 请求更改当前窗口的大小 |
| glutFullScreen | 请求将当前窗口设为全屏 |
| glutSetWindowTitle | 设置当前顶级窗口的标题 |
| glutSetIconTitle | 设置当前顶级窗口图标的标题 |
| glutSetCursor | 设置当前窗口的光标图像 |





## 菜单管理

| 函数 | 描述 |
|---|---|
| `glutCreateMenu` | 创建新的弹出菜单 |
| `glutSetMenu` | 设置当前菜单 |
| `glutGetMenu` | 获取当前菜单 |
| `glutDestroyMenu` | 销毁指定菜单 |
| `glutAddMenuEntry` | 在当前菜单底部添加菜单项 |
| `glutAddSubMenu` | 在当前菜单底部添加子菜单触发器 |
| `glutChangeToMenuEntry` | 将当前菜单中的指定菜单项更改为菜单项 |
| `glutChangeToSubMenu` | 将当前菜单中的指定菜单项更改为子菜单触发器 |
| `glutRemoveMenuItem` | 移除指定菜单项 |
| `glutAttachMenu` | 将当前窗口的鼠标按钮附加到当前菜单 |
| `glutDetachMenu` | 从当前窗口分离附加的鼠标按钮 |

## 回调注册

| 函数 | 描述 |
|---|---|
| glutDisplayFunc | 为当前窗口设置显示回调 |
| glutReshapeFunc | 为当前窗口设置重塑回调 |
| glutKeyboardFunc | 为当前窗口设置键盘回调 |
| glutMouseFunc | 为当前窗口设置鼠标回调 |
| glutMotionFunc | 为当前窗口设置运动回调 |
| glutPassiveMotionFunc | 为当前窗口设置被动运动回调 |
| glutVisibilityFunc | 为当前窗口设置可见性回调 |
| glutEntryFunc | 为当前窗口设置鼠标进入/离开回调 |
| glutSpecialFunc | 为当前窗口设置特殊键盘回调 |
| glutIdleFunc | 设置全局空闲回调 |
| glutTimerFunc | 注册在指定毫秒数后触发的定时器回调 |

## 状态获取

| 函数 | 描述 |
|---|---|
| glutGet | 检索简单的 GLUT 状态（例如，当前窗口的大小或位置） |
| glutDeviceGet | 检索 GLUT 设备信息（例如，键盘、鼠标、空间球、数位板） |
| glutGetModifiers | 检索生成某些回调时的修饰键状态（即 shift、control 和 alt 键的状态） |

## 字体渲染

| 函数 | 描述 |
|---|---|
| glutBitmapCharacter | 使用 OpenGL 渲染位图字符 |
| glutBitmapWidth | 获取位图字符的宽度 |
| glutStrokeCharacter | 使用 OpenGL 渲染笔画字符 |
| glutStrokeWidth | 获取笔画字符的宽度 |

## 几何对象渲染

| 函数 | 描述 |
|---|---|
| glutSolidSphere | 渲染实心球体 |
| glutWireSphere | 渲染线框球体 |
| glutSolidCube | 渲染实心立方体 |
| glutWireCube | 渲染线框立方体 |
| glutSolidCone | 渲染实心圆锥体 |
| glutWireCone | 渲染线框圆锥体 |
| glutSolidTorus | 渲染实心环面 |
| glutWireTorus | 渲染线框环面 |
| glutSolidOctahedron | 渲染实心正八面体 |
| glutWireOctahedron | 渲染线框正八面体 |
| glutSolidTetrahedron | 渲染实心正四面体 |
| glutWireTetrahedron | 渲染线框正四面体 |
| glutSolidTeapot | 渲染实心茶壶 |
| glutWireTeapot | 渲染线框茶壶 |

## 极简 GLUT 程序

- 使用 GLUT 的极简程序
- 创建将被清除为特定颜色的窗口

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1278_0.png)

```cpp
// Create a window that is cleared to a particular color
// when drawn.

#include <GL/glut.h>

void display() {
    glClearColor(0.0, 1.0, 1.0, 0.0);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glutSwapBuffers();
}

int main(int argc, char** argv) {
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(512, 512);
    glutCreateWindow(argv[0]);
    glutDisplayFunc(display);
    glutMainLoop();
    return 0;
}
```

- 1. M. J. Kilgard. *OpenGL 实用工具包 (GLUT)：编程接口 (API 版本 3)*，1996 年 11 月。
- 可从 http://www.opengl.org/resources/libraries/glut/glut-3.spec.pdf 获取。

- 2. R. S. Wright, B. Lipchak, 和 N. Haemel. *OpenGL 超级宝典*.
- Addison-Wesley，美国新泽西州上鞍河，第 4 版，2007 年。

- 3. GLUT 主页：
- http://www.opengl.org/resources/libraries/glut

- 4. GLUT 手册 (HTML 格式)：
- http://www.opengl.org/resources/libraries/glut/spec3/spec3.html

## 第 5.4 节

## OpenGL 框架 (GLFW) 库

- 面向 OpenGL、OpenGL ES 和 Vulkan 的轻量级开源窗口 API
- C 语言绑定
- 与窗口系统无关
- 支持大多数主流操作系统（例如，Microsoft Windows、OS X 和 Linux/Unix）
- 提供窗口管理功能（例如，创建/销毁窗口、显示/调整窗口大小，以及查询/设置窗口属性）
- 允许用户输入（例如，通过键盘、鼠标和手柄）
- 允许应用程序注册回调函数以处理各种类型的事件（例如，窗口刷新、窗口大小调整、键盘和鼠标），然后循环处理事件
- 网站：http://www.glfw.org

- GLFW 和现代 GLUT（例如，FreeGLUT）提供大致相似的功能
- GLFW 允许对事件处理循环有更大的控制权
- GLFW 支持剪贴板
- GLFW 支持在窗口中拖放文件/目录
- GLUT 比 GLFW 有更悠久的历史（这使得使用 GLUT 的代码示例和教程相对更容易找到）
- GLUT 内置支持渲染文本和一些基本几何对象
- GLUT 对菜单提供原始支持

- 事件驱动模型：程序流程由事件（例如，鼠标单击和按键）决定
- 使用事件驱动模型的应用程序执行一些初始化，然后在整个执行期间进入事件处理循环
- 事件处理循环的每次迭代执行以下操作：
  1. 等待事件
  2. 处理事件
- 许多用于构建图形用户界面 (GUI) 的库都采用事件驱动模型
- GLFW 使用事件驱动模型

## GLFW 应用程序结构

- 1. 通过调用 `glfwInit` 初始化 GLFW 库
- 2. 执行任何其他初始化，例如：
  - 选择用于随后创建的窗口的 OpenGL（或 OpenGL ES）上下文类型（通过 `glfwWindowHint`）
  - 创建窗口（通过 `glfwCreateWindow`）
  - 注册用于处理各种类型事件的回调函数（例如，通过 `glfwRefreshCallback`、`glfwSetWindowSizeCallback`、`glfwSetCharCallback`）
  - 配置初始 OpenGL 状态（例如，深度缓冲和清除颜色）和着色器
- 3. 进入主事件处理循环，该循环反复调用 `glfwWaitEvents`、`glfwPollEvents` 或其他类似函数
- 4. 通过调用 `glfwTerminate` 清理 GLFW 库

- GLFW 头文件位于 GLFW 目录中
- 要使用 GLFW，需要包含 glfw3.h：
  #include <GLFW/glfw3.h>
- 头文件 glfw3.h 还包含所有必要的 OpenGL 头文件（例如，gl.h、glu.h、glext.h）
- 如果使用 OpenGL 扩展加载库（例如 GLEW），则该库的头文件应在 glfw3.h 之前包含

## 键盘、鼠标和手柄事件

| 事件类型 | 描述 |
| :--- | :--- |
| key | 键已被按下、释放或重复 |
| character | 字符已被输入且无修饰符 |
| character with modifiers | 字符已被输入且带有修饰符 |
| mouse button | 鼠标按钮已被按下或释放 |
| cursor position | 光标已移动 |
| cursor enter | 光标已进入或离开窗口的客户区 |
| scroll | 已使用滚动设备（例如，鼠标滚轮或触摸板滚动区域） |
| joystick | 手柄已连接或断开连接 |
| drop | 文件/目录已拖放到窗口上 |

## 帧缓冲区、窗口和显示器事件

| 事件类型 | 描述 |
| :--- | :--- |
| framebuffer size | 帧缓冲区大小已更改 |
| window close | 窗口已关闭 |
| window refresh | 窗口内容需要重新绘制 |
| window size | 窗口大小已更改 |
| window position | 窗口位置已更改 |
| window iconify | 窗口已图标化或取消图标化 |
| window focus | 窗口焦点已更改（即已获得或丢失） |
| monitor | 显示器已连接或断开连接 |

## 其他事件

| 事件类型 | 描述 |
|---|---|
| error | GLFW 库中已发生错误 |





## 初始化和终止

| 函数 | 描述 |
|---|---|
| glfwInit | 初始化 GLFW 库 |
| glfwTerminate | 清理 GLFW 库 |

## 版本

| 函数 | 描述 |
|---|---|
| glfwGetVersion | 获取 GLFW 库版本 |
| glfwGetVersionString | 获取 GLFW 库版本字符串 |

## 窗口创建和销毁

| 函数 | 描述 |
|---|---|
| glfwCreateWindow | 创建窗口及其关联的 OpenGL 或 OpenGL ES 上下文 |
| glfwDestroyWindow | 销毁窗口及其关联的上下文 |
| glfwDefaultWindowHints | 将所有窗口提示重置为默认值 |
| glfwWindowHint | 为随后创建的窗口设置窗口提示 |

## 设置和查询窗口属性

| 函数 | 描述 |
|---|---|
| glfwWindowShouldClose | 获取指定窗口的关闭标志 |
| glfwSetWindowShouldClose | 设置指定窗口的关闭标志 |
| glfwSetWindowTitle | 设置指定窗口的标题 |
| glfwSetWindowIcon | 设置指定窗口的图标 |
| glfwGetWindowPos | 获取指定窗口客户区的位置 |
| glfwSetWindowPos | 设置指定窗口客户区的位置 |
| glfwGetWindowSize | 获取指定窗口客户区的大小 |
| glfwSetWindowSize | 设置指定窗口客户区的大小 |
| glfwSetWindowSizeLimits | 设置指定窗口客户区的大小限制 |
| glfwSetWindowAspectRatio | 设置指定窗口客户区的所需宽高比 |

## 设置和查询窗口属性（续）

| 函数 | 描述 |
|---|---|
| glfwGetFramebufferSize | 获取指定窗口的帧缓冲区大小 |
| glfwGetWindowFrameSize | 获取窗口边框大小 |
| glfwGetWindowMonitor | 获取指定窗口用于全屏模式的显示器 |
| glfwSetWindowMonitor | 设置指定窗口用于全屏模式的显示器 |
| glfwGetWindowAttrib | 获取指定窗口的属性 |
| glfwGetWindowUserPointer | 获取指定窗口的用户指针 |
| glfwSetWindowUserPointer | 设置指定窗口的用户指针 |

## 窗口管理

| 函数 | 描述 |
|---|---|
| glfwIconifyWindow | 最小化指定窗口 |
| glfwRestoreWindow | 还原（即取消最小化）指定窗口 |
| glfwMaximizeWindow | 最大化指定窗口 |
| glfwShowWindow | 使指定窗口可见 |
| glfwHideWindow | 隐藏指定窗口 |
| glfwFocusWindow | 将指定窗口置于前台并赋予其输入焦点 |
| glfwSwapBuffers | 使用 OpenGL 或 OpenGL ES 渲染时交换指定窗口的前后缓冲区 |
| glfwSwapInterval | 为当前 OpenGL 或 OpenGL ES 上下文设置交换间隔 |

## 回调注册

| 函数 | 描述 |
|---|---|
| glfwSetErrorCallback | 设置错误回调函数 |
| glfwSetWindowPosCallback | 设置指定窗口的窗口位置回调函数 |
| glfwSetWindowSizeCallback | 设置指定窗口的窗口大小回调函数 |
| glfwSetWindowCloseCallback | 设置指定窗口的窗口关闭回调函数 |
| glfwSetWindowRefreshCallback | 设置指定窗口的窗口刷新回调函数 |
| glfwSetWindowFocusCallback | 设置指定窗口的窗口焦点回调函数 |

## 回调注册（续 1）

| 函数 | 描述 |
|---|---|
| glfwSetWindowIconifyCallback | 设置指定窗口的窗口最小化回调函数 |
| glfwSetFramebufferSizeCallback | 设置帧缓冲区大小事件的回调函数 |
| glfwSetKeyCallback | 设置指定窗口的（物理）键回调函数 |
| glfwSetCharCallback | 设置指定窗口的字符回调函数 |
| glfwSetCharModsCallback | 设置指定窗口的带修饰键字符回调函数 |
| glfwSetMouseButtonCallback | 设置指定窗口的鼠标按钮回调函数 |
| glfwGetMonitorCallback | 设置显示器配置回调函数 |

## 回调注册（续 2）

| 函数 | 描述 |
|---|---|
| glfwSetCursorPosCallback | 设置指定窗口的光标位置回调函数 |
| glfwSetCursorEnterCallback | 设置指定窗口的光标边界穿越回调函数 |
| glfwSetScrollCallback | 设置指定窗口的滚轮回调函数 |
| glfwSetDropCallback | 设置指定窗口的文件拖放回调函数 |
| glfwSetJoystickCallback | 设置手柄配置回调函数 |

## 事件处理

| 函数 | 描述 |
|---|---|
| glfwPostEmptyEvent | 将空事件发布到事件队列 |
| glfwPollEvents | 处理所有待处理事件并立即返回 |
| glfwWaitEvents | 等待直到至少有一个事件待处理，然后处理所有待处理事件并返回 |
| glfwWaitEventsTimeout | 等待直到至少有一个事件待处理或超时过期，然后处理待处理事件并返回 |

## 计时

| 函数 | 描述 |
|---|---|
| glfwGetTime | 获取计时器的秒数值 |
| glfwSetTime | 设置计时器的值 |
| glfwGetTimerValue | 获取计时器的时钟滴答数值 |
| glfwGetTimerFrequency | 获取时钟滴答频率 |

## 键盘、鼠标、手柄和光标

| 函数 | 描述 |
|---|---|
| glfwGetInputMode | 获取指定窗口的输入选项值（例如，光标、粘滞键/按钮） |
| glfwSetInputMode | 设置指定窗口的输入选项 |
| glfwGetKeyName | 获取指定可打印键的本地化名称 |
| glfwGetKey | 获取指定窗口键盘键的最后报告状态 |
| glfwGetMouseButton | 获取指定窗口鼠标按钮的最后报告状态 |
| glfwGetCursorPos | 获取光标相对于指定窗口客户区的位置 |
| glfwSetCursorPos | 设置光标相对于指定窗口客户区的位置 |

## 键盘、鼠标、手柄和光标（续）

| 函数 | 描述 |
|---|---|
| glfwCreateCursor | 创建自定义光标 |
| glfwCreateStandardCursor | 创建带有标准形状的光标 |
| glfwDestroyCursor | 销毁光标 |
| glfwSetCursor | 设置用于指定窗口的光标 |
| glfwJoystickPresent | 测试手柄是否存在 |
| glfwGetJoystickAxes | 获取指定手柄所有轴的值 |
| glfwGetJoystickButtons | 获取指定手柄所有按钮的状态 |
| glfwGetJoystickName | 获取指定手柄的名称 |

## 剪贴板

| 函数 | 描述 |
|---|---|
| glfwGetClipboardString | 获取剪贴板内容作为字符串 |
| glfwSetClipboardString | 将剪贴板设置为指定字符串 |

## 显示器管理

| 函数 | 描述 |
|---|---|
| glfwGetMonitors | 获取当前连接的显示器 |
| glfwGetPrimaryMonitor | 获取主显示器 |
| glfwGetMonitorPos | 获取指定显示器在虚拟屏幕上的视口位置 |
| glfwGetMonitorPhysicalSize | 获取指定显示器的物理尺寸 |
| glfwGetMonitorName | 获取指定显示器的名称 |
| glfwGetVideoModes | 获取指定显示器可用的视频模式 |
| glfwGetVideoMode | 获取指定显示器的当前视频模式 |
| glfwSetGamma | 设置指定显示器的伽马值 |
| glfwGetGammaRamp | 获取指定显示器的当前伽马斜坡 |
| glfwSetGammaRamp | 设置指定显示器的当前伽马斜坡 |

## 上下文和扩展

| 函数 | 描述 |
|---|---|
| glfwMakeContextCurrent | 使指定窗口的上下文对调用线程成为当前上下文 |
| glfwGetCurrentContext | 获取调用线程上下文为当前的窗口 |
| glfwExtensionSupported | 测试当前 OpenGL 或 OpenGL ES 上下文是否支持指定的 API 扩展 |
| glfwGetProcAddress | 获取当前上下文中指定 OpenGL 或 OpenGL ES 核心或扩展函数的地址（如果支持） |

## Vulkan

| 函数 | 描述 |
|---|---|
| glfwVulkanSupported | 测试是否已找到 Vulkan 加载器 |
| glfwGetRequiredInstanceExtensions | 获取 GLFW 所需的 Vulkan 实例扩展 |
| glfwGetInstanceProcAddress | 获取指定 Vulkan 实例函数的地址 |
| glfwGetPhysicalDevicePresentationSupport | 测试指定队列族是否可以显示图像 |
| glfwCreateWindowSurface | 为指定窗口创建 Vulkan 表面 |





- 使用 GLFW 的极简程序
- 创建将被清除为特定颜色的窗口

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1302_0.png)

```cpp
#include <cstdlib>
#include <GLFW/glfw3.h>

void display(GLFWwindow* window) {
    glClearColor(0.0, 1.0, 1.0, 0.0);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glfwSwapBuffers(window);
}

int main(int argc, char** argv) {
    if (!glfwInit()) {return EXIT_FAILURE;}
    glfwSwapInterval(1);
    GLFWwindow* window = glfwCreateWindow(512, 512, argv[0],
                                         nullptr, nullptr);
    if (!window) {
        glfwTerminate();
        return EXIT_FAILURE;
    }
    glfwMakeContextCurrent(window);
    glfwSetWindowRefreshCallback(window, display);
    while (!glfwWindowShouldClose(window)) {
        glfwWaitEvents();
    }
    glfwTerminate();
    return EXIT_SUCCESS;
}
```

- GLFW 参考手册，http://www.glfw.org/docs/latest

## 第 5.5 节
## OpenGL Mathematics (GLM) 库

- 基于 OpenGL Shading Language (GLSL) 的面向图形软件的开源数学库
- 旨在与 OpenGL 一起使用
- 使用 C++ 编写
- 由 Christophe Riccio 开发
- 提供与 GLSL 具有类似命名约定和功能的类和函数
- 网站：http://glm.g-truc.net

## GLM 头文件

- 该库包含众多头文件
- 头文件位于 glm 目录下
- 核心 GLM 功能的所有头文件均可通过包含头文件 glm.hpp 来引入
- 对于矩阵变换功能，包含 gtc/matrix_transform.hpp
- 对于字符串转换功能，包含 gtx/string_cast.hpp
- 对于类型值功能，包含 gtc/type_ptr.hpp
- 所有标识符均放置在命名空间 glm 中

## 类型

- 提供与 GLSL 类似的向量和矩阵类型
- 向量类型：
  - vec2, vec3, vec4
  - bvec2, bvec3, bvec4
  - ivec2, ivec3, ivec4
  - uvec2, uvec3, uvec4
  - dvec2, dvec3, dvec4
- 矩阵类型：
  - mat2x2, mat2x3, mat2x4, mat2，
  - mat3x2, mat3x3, mat3x4, mat3，
  - mat4x2, mat4x3, mat4x4, mat4
  - dmat2x2, dmat2x3, dmat2x4, dmat2，
  - dmat3x2, dmat3x3, dmat3x4, dmat3，
  - dmat4x2, dmat4x3, dmat4x4, dmat4

- 提供 GLSL 函数（例如，inverse 和 transpose）
- 提供与传统 OpenGL/GLU 函数功能类似的函数（例如，rotate、scale、translate、frustum、ortho、lookAt、perspective、pickMatrix、project 和 unProject）

```cpp
#include <iostream>
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <glm/gtx/string_cast.hpp>
#include <cmath>

int main() {
    glm::mat4 mv(1.0f);
    mv = mv * glm::lookAt(glm::vec3(0.0f, 0.0f, 0.0f),
                          glm::vec3(1.0f, 0.0f, 0.0f),
                          glm::vec3(0.0f, 0.0f, 1.0f));
    mv = mv * glm::translate(mv, glm::vec3(1.0f, 1.0f, 1.0f));
    mv = mv * glm::rotate(mv, glm::radians(90.0f),
                          glm::vec3(0.0f, 0.0f, 1.0f));
    mv = mv * glm::scale(mv, glm::vec3(1.0f, 1.0f, 2.0f));
    glm::mat4 p = glm::perspective(glm::radians(90.0f), 1.0f,
                                   1.0f, 2.0f);
    glm::mat4 mvp = p * mv;
    glm::vec4 v(1.0f, -1.0f, -1.0f, 1.0f);
    std::cout << glm::to_string(glm::vec3(mv * v)) << '\n';
    std::cout << glm::to_string(glm::vec3(mvp * v)) << '\n';
    std::cout << glm::radians(180.0f) << '\n';
    std::cout << glm::degrees(M_PI) << '\n';
}
```

```cpp
#include <GL/glew.h>
#include <GL/gl.h>
#include <glm/glm.hpp>
#include <glm/gtc/type_ptr.hpp>

void setUniform(GLint loc) {
    glm::mat4 m(1.0f);
    // ...
    glUniform4fv(loc, 4, glm::value_ptr(m));
}
```

## 第 5.6 节
## Open Graphics Library (OpenGL)

- 用于高性能高质量 2-D 和 3-D 图形渲染的应用程序编程接口 (API)
- 业界最广泛采用的 2-D 和 3-D 图形 API
- 众多编程语言的绑定（即，C、Java 和 Fortran）
- 本文仅关注 C 语言绑定
- 与窗口系统和操作系统无关
- 可在所有主流系统上使用（例如，Microsoft Windows、OS X 和 Linux/Unix）
- 厂商中立，由许多组织作为成员的独立联盟控制（包括 Intel、NVIDIA 和 AMD 等公司）
- 官方网站：http://www.opengl.org
- OpenGL 为嵌入式系统（例如，移动电话、游戏机、个人导航设备、个人媒体播放器、汽车系统、机顶盒）提供（简化的）OpenGL API 子集

## OpenGL 功能

- 几何原始图元包括点、线段和三角形
- 在 3-D 空间中排列几何原始图元，并选择所需的观察点来查看组合场景
- 计算对象的颜色（例如，通过显式赋值、光照、纹理映射或其组合）
- 将对象的数学描述转换为屏幕上的像素（即，光栅化）
- 可以消除对象的隐藏部分（通过深度缓冲），执行抗锯齿，等等
- 某些功能依赖于应用程序提供的着色器
- 仅关注渲染
- 未提供创建窗口或获取用户输入（例如，通过鼠标或键盘）的机制
- 必须结合 OpenGL 使用另一个库来管理窗口和处理用户输入

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1315_0.png)

- 应用程序的主要职责是向 GPU 提供图形数据
- 运行在 CPU 上的应用程序将图形数据发送到 GPU
- 运行在 GPU 上的程序称为着色器，用于控制渲染
- GPU 执行所有渲染
- 通过将渲染工作卸载到 GPU 来实现高性能，GPU 高度专用于渲染
- 图像形成并存储在帧缓冲区中
- 着色器使用 OpenGL Shading Language (GLSL) 编写
- 应用程序使用 OpenGL 编译和链接着色器源代码，以生成在 GPU 上运行的可执行着色器程序

- OpenGL 是状态机
- OpenGL 函数可大致分为两类：
  - 原始图元生成
  - 状态管理
- 原始图元生成函数：
  - 如果原始图元可见，则生成图形输出
  - 顶点的处理方式和原始图元的外观由 OpenGL 状态控制
- 状态管理函数：
  - 启用/禁用 OpenGL 功能（例如，深度缓冲）
  - 配置着色器程序
  - 设置/查询着色器变量

## 上下文和配置文件

- 可能在未来版本的 OpenGL 中被移除的功能被视为已弃用
- 配置文件定义面向特定应用领域的 OpenGL 功能子集
- 两个配置文件：core（核心）和 compatibility（兼容）
- core 配置文件提供特定版本的 OpenGL 所要求的功能（不包括已弃用和已移除的功能）
- compatibility 配置文件恢复对已从 OpenGL 中移除的所有功能的支持
- 所有 OpenGL 实现都必须支持 core 配置文件，但不需要支持 compatibility 配置文件
- 对于给定的配置文件，有两种类型的上下文：full（完整）或 forward compatible（前向兼容）
- forward compatible 上下文不支持配置文件中的已弃用功能
- full 上下文支持配置文件中的已弃用功能

- OpenGL 头文件位于 GL（或 OpenGL）目录中
- OpenGL 所需的定义可在头文件 gl.h 中找到
- 上述头文件提供了 OpenGL 的所有常量和数据类型（例如，GLint 和 GLfloat）以及函数声明的定义
- 在某些平台上，为了访问较新的 OpenGL 功能，可能需要在 gl.h 之前包含 glew.h（通常位于 GL 目录中）
- 通常，OpenGL 与 GLFW 或 GLUT 等其他辅助库一起使用
- 其他辅助库也有自己的必须包含的头文件
- 辅助库的头文件通常包含 gl.h





## 类型

| 类型 | 描述 |
| :--- | :--- |
| GBoolean | 布尔值 |
| GLbyte | 8位有符号补码整数 |
| GLubyte | 8位无符号整数 |
| GLchar | 8位字符 |
| GLshort | 16位有符号补码整数 |
| GLushort | 16位无符号整数 |
| GLint | 32位有符号补码整数 |
| GLuint | 32位无符号整数 |
| GLfloat | 单精度浮点值 |
| GLdouble | 双精度浮点值 |

OpenGL 类型不一定与同名的 C 类型对应（例如，GLint 不一定是 int）

## 函数命名约定

- 所有 OpenGL 函数均以 gl 开头
- 某些 OpenGL 命令拥有众多变体，这些变体在参数数量和类型上有所不同
- 此类命令采用以下模式命名：

```
generic_name N T V
```

其中 generic_name 为函数的通用名称，N 为数字（即 2、3、4），表示组件数量，T 为一或两个字母，表示组件的数据类型，V 则为空或字母 v，分别表示组件数据以单个值或向量（即指向数组的指针）形式指定

| 数字 N |
|---|
| 2 | (x,y) |
| 3 | (x,y,z) |
| 4 | (x,y,z,w) |

| 数据类型 T |
|---|
| b | GLbyte | ub | GLubyte |
| s | GLshort | us | GLushort |
| i | GLint | ui | GLuint |
| f | GLfloat | d | GLdouble |

- glUniform3f：通用 glUniform 函数的特定版本，以三个 GLfloat 参数形式获取数据
- glUniform3fv：通用 glUniform 函数的特定版本，以指向三个 GLfloat 值组成的数组的指针形式获取数据

- 几何对象使用顶点表示
- 每个顶点具有多种属性，例如：
  - 位置坐标
  - 颜色
  - 纹理坐标
  - 表面法线
  - 与空间中点关联的任何其他数据
- 位置使用齐次坐标表示
- 顶点数据必须存储在顶点缓冲对象（VBO）中
- VBO 必须与顶点数组对象（VAO）关联
- VAO/VBO 允许应用程序将数据传输到 GPU *一次*，然后通过激活不同的 VAO/VBO 在 GPU 上在不同数据之间选择

## 几何原始图元

v3   v2
•     •

•     •
v0   v1

点

v3---v2

v0---v1

线

v3---v2
|     |
v0---v1

线条带

v3---v2
|     |
v0---v1

线条环

v4   v3
•----•
|   /|
|  / |
• /  •
v5   v2

v2   v3
•----•
|  / |
| /  |
•/   •
v0   v1

三角形

v5---v3---v1
|  / |  / |
| /  | /  |
v4---v2---v0

三角形带

   v3
   •
  /|\ 
 / | \
v4•  •v2
|  •  |
| / | \
v5•v0•v1,v6

三角形扇

所有原始图元均由顶点指定

- 每个原始图元都有挑起顶点
- 可使用两种约定之一来确定挑起顶点：第一个顶点或最后一个顶点
- 例如，采用最后一个顶点约定时，三角形的挑起顶点为三角形的第三个（即最后一个）顶点
- 约定默认为最后一个顶点
- 约定可通过 glProvokingVertex 设置
- 挑起顶点变得重要，例如，在使用平面插值时

## 顶点数组和顶点缓冲对象（VAO 和 VBO）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1324_0.png)

- 顶点缓冲对象（VBO）存储顶点属性（例如，位置、法线、颜色和纹理坐标）
- VBO 的存储位于 GPU 内存中
- 顶点数组对象（VAO）允许将存储在 VBO 中的数据与顶点着色器的顶点属性关联
- VAO 指定 VBO 中数据的布局（例如，偏移量和步长）和格式（例如，类型）
- 渲染原始图元需要 VAO（而 VAO 又与一个或多个 VBO 关联）

### 顶点数组对象（VAO）

- VAO 存储几何对象的数据
- VAO 由名称标识，该名称为 GLuint 类型的整数
- 通过 glGenVertexArrays 生成 VAO 名称来创建一个或多个 VAO
- VAO 初始化如下：
  1. 通过 glBindVertexArray 绑定特定 VAO 以进行初始化
  2. 更新与 VAO 关联的 VBO，并通过 glVertexAttribPointer 指定 VBO 数据的布局和格式及其与渲染顶点属性的对应关系
- VAO 中的数据渲染如下：
  1. 通过 glBindVertexArray 绑定 VAO 以供渲染使用
  2. 通过 glDrawArrays 绘制当前启用的数组内容
- 只有启用的属性才会用于渲染（属性通过 glEnableVertexAttribArray 启用）

### 顶点缓冲对象（VBO）

- 顶点缓冲对象（VBO）提供将数据传输到 GPU 内存的手段
- 顶点数据必须存储在与 VAO 关联的 VBO 中
- 每个 VBO 都关联一个名称，该名称为 GLuint 类型的整数
- 通过 `glGenBuffers` 生成 VBO 名称
- 通过 `glBindBuffer` 绑定特定 VBO 以进行初始化（先绑定关联的 VAO）
- 通过 `glBufferData` 为 VBO 分配底层存储（并可选地将数据加载到 VBO 中）
- 通过 `glBufferSubData` 将数据加载到 VBO 中

## 坐标系统

对象坐标 -> 建模变换 -> 世界坐标 -> 观察变换 -> 视觉坐标 -> 投影变换 -> 裁剪坐标
                                      |
                                      v
裁剪与透视除法 -> 归一化设备坐标 -> 视口变换 -> 窗口坐标

- **对象坐标**：相对于对象局部原点的坐标
- **世界坐标**：正在渲染的三维环境（即世界）的坐标
- **视觉坐标**：相对于正在观察世界的摄像机的坐标
- **裁剪坐标**：归一化后的坐标，使得观察体落在 \([-1, 1] \times [-1, 1] \times [-1, 1]\) 范围内
- **归一化设备坐标**：通过透视除法（即除以 \(w\) 坐标）将裁剪坐标转换为笛卡尔坐标的结果
- **窗口坐标**：相对于图形窗口的坐标

- 渲染场景的外观由摄像机位置、方向和观察体决定
- 摄像机位于原点
- 摄像机朝向负 z 方向，且正 y 轴朝上
- 沿 z 轴方向的正交投影，裁剪平面为 x = -1、x = 1、y = -1、y = 1、z = -1 和 z = 1
- 观察体为 [-1, 1] × [-1, 1] × [-1, 1]（即以原点为中心、边长为 2 的立方体）
- 通过采用变换可以实现不同的摄像机位置、方向和观察体
- 透视投影通过应用将观察体扭曲为锥台的变换来实现

## 变换

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1329_0.png)

- 建模变换和观察变换通常合并为一个称为模型视图变换的单一变换
- \( p_{eye} = M_{mv} p_{obj} \)
- \( p_{clip} = M_p p_{eye} = M_p M_{mv} p_{obj} \)
- 裁剪坐标和归一化设备坐标仍保留深度（即 \( z \)）信息，以便便于深度缓冲

- 视口变换确定窗口内的可绘制区域
- 视口变换通过 `glViewport` 设置

## 深度缓冲

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1331_0.png)

- 在上图中，较深的三角形从摄像机视角看被较浅的三角形部分遮挡
- 在 OpenGL 中，摄像机始终朝向负 z 轴方向
- 因此，可以使用 z 坐标来确定片段距离眼睛的距离，值越小（即越接近 -∞）表示距离越远
- 如果启用了深度缓冲，则当片段的 z 坐标小于先前绘制像素的 z 坐标时，该片段不会被绘制

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1332_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1332_1.png)

- 绕序用于区分三角形的正面和背面
- 哪种绕序对应三角形的正面通过 glFrontFace 指定
- 三角形的哪一面（或哪些面）应被剔除通过 glCullFace 指定
- 如果启用了面剔除，则被剔除面的三角形不会被渲染




glEnable 和 glDisable 用于启用和禁用特定功能

| 值 | 含义 |
| :--- | :--- |
| GL_CULL_FACE | 如果启用，则基于窗口坐标中的绕序剔除多边形（例如，不渲染面的背面） |
| GL_DEPTH_TEST | 如果启用，则执行深度比较并更新深度缓冲区 |
| GL_LINE_SMOOTH | 如果启用，则使用抗锯齿绘制线条 |

| 函数 | 描述 |
| --- | --- |
| glClear | 将缓冲区清除为预设值 |
| glClearColor | 指定颜色缓冲区的清除值 |

## 程序结构

- 程序通常包含以下步骤：
  1. 创建与 OpenGL 上下文关联的窗口
  2. 初始化着色器（例如，编译和链接）和其他 OpenGL 状态（例如，深度缓冲和清除颜色）
  3. 初始化要绘制的数据
  4. 注册回调函数以处理事件
  5. 进入主事件处理循环，该循环反复等待感兴趣的事件，然后通过调用相应的回调函数来处理它

- 感兴趣的事件通常包括以下内容：
  - 重绘窗口请求
  - 窗口大小调整通知
  - 键盘输入
  - 鼠标按钮按下/释放

### 第 5.6.1 节

### 简单的 OpenGL 程序

### OpenGL 应用程序示例

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1337_0.png)

```cpp
#include <cstdlib>
#include <string>
#include <GL/glew.h>
#include <GLFW/glfw3.h>
```

```cpp
GLuint vao = 0;
```

```cpp
void fatalError() {
    glfwTerminate();
    std::exit(EXIT_FAILURE);
}
```

```cpp
int main(int argc, char** argv) {
    if (!glfwInit()) {return EXIT_FAILURE;}
    GLFWwindow* window = makeWindow(512, 512, argv[0]);
    if (!window) {fatalError();}
    glfwMakeContextCurrent(window);
    glewExperimental = GL_TRUE;
    if (glewInit() != GLEW_OK) {fatalError();}
    GLuint program = makeProgram(vShaderSource,
    fShaderSource);
    if (!program) {fatalError();}
    glUseProgram(program);
    glClearColor(0.0, 0.0, 0.0, 0.0);
    GLuint vbo;
    makeVao(program, vao, vbo);
    glfwSetWindowRefreshCallback(window, refresh);
    while (!glfwWindowShouldClose(window))
    {glfwWaitEvents ();}
    glfwTerminate();
    return EXIT_SUCCESS;
}
```

```cpp
GLFWwindow* makeWindow(int width, int height,
const std::string& title) {
glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);
glfwWindowHint(GLFW_OPENGL_PROFILE,
GLFW_OPENGL_CORE_PROFILE);
GLFWwindow* window = glfwCreateWindow(width, height,
title.c_str(), nullptr, nullptr);
return window;
}
```

```cpp
const std::basic_string<GLchar> vShaderSource = R"(
#version 330
in vec3 aPosition;
void main() {
    gl_Position = vec4(aPosition, 1.0);
}
)";

const std::basic_string<GLchar> fShaderSource = R"(
#version 330
out vec4 fColor;
void main() {
    fColor = vec4(0.0, 1.0, 1.0, 1.0);
}
)";
```

```cpp
GLuint compileShader(GLuint type,
const std::basic_string<GLchar>& source) {
GLuint shader = glCreateShader(type);
if (!shader) { return 0; }
const GLchar* cp = &source[0];
GLint len = source.size();
glShaderSource(shader, 1, &cp, &len);
glCompileShader(shader);
GLint status = GL_FALSE;
glGetShaderiv(shader, GL_COMPILE_STATUS, &status);
if (status != GL_TRUE)
{ glDeleteShader(shader); return 0; }
return shader;
}
```

### 链接着色器程序

```cpp
GLuint makeProgram(
    const std::basic_string<GLchar>& vShaderSource,
    const std::basic_string<GLchar>& fShaderSource) {
    GLuint vShader = compileShader(GL_VERTEX_SHADER,
                                    vShaderSource);
    if (!vShader) {return 0;}
    GLuint fShader = compileShader(GL_FRAGMENT_SHADER,
                                    fShaderSource);
    if (!fShader) {glDeleteShader(vShader); return 0;}
    GLuint program = glCreateProgram();
    GLint status = GL_FALSE;
    if (program) {
        glAttachShader(program, vShader);
        glAttachShader(program, fShader);
        glLinkProgram(program);
        glGetProgramiv(program, GL_LINK_STATUS, &status);
    }
    glDeleteShader(vShader);
    glDeleteShader(fShader);
    if (!program) {return 0;}
    if (status != GL_TRUE)
        {glDeleteProgram(program); return 0;}
    return program;
}
```

### 初始化顶点数组对象 (VAO)

```cpp
void makeVao(GLuint program, GLuint& vao,
GLuint& vbo) {
 static const GLfloat vertices[][3] = {
 {-0.50, -0.50, 0.0},
 { 0.50, -0.50, 0.0},
 { 0.00, 0.50, 0.0}
 };
 glGenVertexArrays(1, &vao);
 glGenBuffers(1, &vbo);
 glBindVertexArray(vao);
 glBindBuffer(GL_ARRAY_BUFFER, vbo);
 glBufferData(GL_ARRAY_BUFFER, sizeof(vertices),
 vertices, GL_STATIC_DRAW);
 GLuint aPosition = glGetAttribLocation(program,
 "aPosition");
 glVertexAttribPointer(aPosition, 3, GL_FLOAT, GL_FALSE,
 0, 0);
 glEnableVertexAttribArray(aPosition);
}
```

```cpp
GLuint vao = 0;
```

```cpp
void refresh(GLFWwindow* window) {
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glBindVertexArray(vao);
    glDrawArrays(GL_TRIANGLES, 0, 3);
    glfwSwapBuffers(window);
}
```

### 第 5.6.2 节

### 着色器

### 着色器

- 着色器是运行在 GPU 上的用户定义程序，提供与渲染管线某个特定阶段相关的功能
- 着色器使用 OpenGL 着色语言 (GLSL) 编写
- 从 OpenGL 3.1 开始，应用程序必须提供着色器，因为核心配置文件中不提供默认着色器
- 几种类型的着色器：
  - 顶点着色器
  - 曲面细分控制着色器
  - 曲面细分求值着色器
  - 几何着色器
  - 片元着色器
  - 计算着色器
- 每种类型的着色器在 GPU 上执行特定类型的任务

### 渲染管线和着色器

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1348_0.png)

- 每种类型的着色器在渲染管线中执行不同的任务
- 顶点着色器（与顶点处理器块相关）在顶点被馈送到渲染管线其余部分之前，提供任何最后的几何变换
- 几何着色器（与顶点处理器块相关）基于从前一管线阶段接收到的图元生成要渲染的实际图元
- 片元着色器（与片元处理器块相关）为帧缓冲区中的每个像素提供颜色

- 着色器使用 GLSL 编写
- GLSL 是一种可移植的多平台类 C 语言
- GLSL 大量借鉴了 C 语法
- 提供了 C 语言的简化子集，并进行了众多修改：
  - 添加了新数据类型，例如矩阵和向量类型
  - 添加了重载运算符和构造函数
- 支持 C 和 C++ 风格的注释
- GLSL 关键字不能用作标识符
- 以 "gl_" 前缀开头的名称由 GLSL 保留

### 保留关键字

| attribute | inout | mat4x4 |
| --- | --- | --- |
| const | float | vec2 |
| uniform | int | vec3 |
| varying | void | vec4 |
| layout | bool | ivec2 |
| centroid | true | ivec3 |
| flat | false | ivec4 |
| smooth | invariant | bvec2 |
| noperspective | discard | bvec3 |
| break | return | bvec4 |
| continue | mat2 | uint |
| do | mat3 | uvec2 |
| for | mat4 | uvec3 |
| while | mat2x2 | uvec4 |
| switch | mat2x3 | lowp |
| case | mat2x4 | mediump |
| default | mat3x2 | highp |
| if | mat3x3 | precision |
| else | mat3x4 | sampler1D |
| in | mat4x2 | sampler2D |
| out | mat4x3 | sampler3D |

- samplerCube
- sampler1DShadow
- sampler2DShadow
- samplerCubeShadow
- sampler1DArray
- sampler2DArray
- sampler1DArrayShadow
- sampler2DArrayShadow
- isampler1D
- isampler2D
- isampler3D
- isamplerCube
- isampler1DArray
- isampler2DArray
- usampler1D
- usampler2D
- usampler3D
- usamplerCube
- usampler1DArray
- usampler2DArray
- sampler2DRect
- sampler2DRectShadow
- isampler2DRect
- usampler2DRect
- samplerBuffer
- isamplerBuffer
- usamplerBuffer
- sampler2DMS
- isampler2DMS
- usampler2DMS
- sampler2DMSArray
- isampler2DMSArray
- usampler2DMSArray
- struct

此外，自 OpenGL 3.3 以来还添加了其他关键字


- #version 指令指定应使用哪个版本的 GLSL 来编译/链接着色器

- 如果指定了 #version 指令，它必须是源代码中的第一条语句

- 如果未给出 #version 指令，则假定版本为 1.10

- #version 指令接受两个参数（第二个参数可选）：

- 指定 GLSL 版本的整数（按 100 的因子缩放）

- 配置文件名称，可以是 core 或 compatibility，默认为 core

- 对于 OpenGL 3.3 及以上版本，对应的 GLSL 版本与 OpenGL 版本匹配（例如，OpenGL 4.1 使用 GLSL 4.1）；对于更早的 OpenGL 版本，OpenGL 与 GLSL 版本之间的关系如下：

| OpenGL 版本 | GLSL 版本 |
| --- | --- |
| 2.0 | 1.10 |
| 2.1 | 1.20 |
| 3.0 | 1.30 |
| 3.1 | 1.40 |
| 3.2 | 1.50 |

- 例如，要指定使用带 core 配置文件的 GLSL 3.30：

```
#version 330
```

## 标量和空类型

| 类型 | 描述 |
| --- | --- |
| void | 没有返回值的函数的虚拟类型 |
| bool | 布尔类型 |
| int | 有符号整数类型 |
| uint | 无符号整数类型 |
| float | 单精度浮点类型 |

## float 类型的向量

| 类型 | 描述 |
| --- | --- |
| vec2 | 两分量 float 向量 |
| vec3 | 三分量 float 向量 |
| vec4 | 四分量 float 向量 |

## bool 类型的向量

| 类型 | 描述 |
| --- | --- |
| bvec2 | 两分量 bool 向量 |
| bvec3 | 三分量 bool 向量 |
| bvec4 | 四分量 bool 向量 |

## int 类型的向量

| 类型 | 描述 |
| --- | --- |
| ivec2 | 两分量 int 向量 |
| ivec3 | 三分量 int 向量 |
| ivec4 | 四分量 int 向量 |

## uint 类型的向量

| 类型 | 描述 |
| --- | --- |
| uvec2 | 两分量 uint 向量 |
| uvec3 | 三分量 uint 向量 |
| uvec4 | 四分量 uint 向量 |

## float 类型的矩阵

| 类型 | 描述 |
| --- | --- |
| mat2 | 2 × 2 float 矩阵 |
| mat3 | 3 × 3 float 矩阵 |
| mat4 | 4 × 4 float 矩阵 |
| mat2x2 | 与 mat2 相同 |
| mat2x3 | 2 × 3 float 矩阵 |
| mat2x4 | 2 × 4 float 矩阵 |
| mat3x2 | 3 × 2 float 矩阵 |
| mat3x3 | 与 mat3 相同 |
| mat3x4 | 3 × 4 float 矩阵 |
| mat4x2 | 4 × 2 float 矩阵 |
| mat4x3 | 4 × 3 float 矩阵 |
| mat4x4 | 与 mat4 相同 |

- 众多采样器类型
- 自 OpenGL 3.3 以来添加的众多其他类型
- 矩阵类型按列主序存储
- 无指针类型
- `const` 限定符类似于 C
- `struct` 可用于构造用户定义的类型

- 标准 C/C++ 算术和逻辑运算符
- 为矩阵和向量类型重载的运算符
- 对于两个向量类型的操作数，乘法运算符执行按分量乘法
- 对于两个矩阵类型的操作数，或一个矩阵类型操作数和一个向量类型操作数，乘法运算符执行标准矩阵/向量乘法
- 示例：
```
mat4 a; mat4 b; mat4 c;
vec4 u; vec4 v; vec4 w;
// ...
v = a * u; // 标准矩阵-向量乘法
c = a * b; // 标准矩阵-矩阵乘法
w = u * v; // 按分量乘法
```

- 向量的第一、第二、第三和第四个分量（如果存在）可以通过以下方式选择：
  - 分别使用下标 0、1、2 和 3 的下标运算符；或
  - 分别使用 x、y、z 和 w 的选择运算符；或
  - 分别使用 r、g、b 和 a 的选择运算符；或
  - 分别使用 s、t、p 和 q 的选择运算符

- 示例：
```
vec3 v;
// ...
float x = v.x;
float y = v.y;
float z = v.z;
```

- 矩阵的分量可以通过下标运算符访问

- 对矩阵进行单下标运算会得到矩阵的列

- 对矩阵进行双下标运算会得到矩阵的元素

- 示例：
```
mat2 a;
// ...
vec2 v = a[0];
float f = a[0][0];
```

- 还可以通过从向量中选择多个元素来形成向量（例如，分量重排和涂抹）

- 示例：
```
vec4 v; vec4 u;
vec3 a;
// ...
u = v.wzyx; // vec4 (v.w, v.z, v.y, v.x)
u = v.xxyy; // vec4 (v.x, v.x, v.y, v.y)
a = v.xyz; // vec3 (v.x, v.y, v.z)
u = a.xxxx; // vec4 (a.x, a.x, a.x, a.x)
```

- 选择语句

- if

- if-else

- 三元运算符

- switch

- 循环语句

- for

- while

- do-while

- 还具有 break 和 continue

- 没有 goto 语句

- 仅在片段着色器中：discard 语句

## 函数

- 提供了众多内置函数（例如，abs、sin、cos、sqrt）
- 支持用户定义的函数
- 不允许递归
- 支持函数重载（包括用户定义的函数）
- **return** 语句用于从函数返回

- 构造函数是与类型同名的函数
- 用于创建由函数命名的类型的值
- 矩阵类型的构造函数参数按列主序指定

示例：
```
vec3 v3 = vec3(1.0, 2.0, 3.0);
mat2 m2 = mat2(1.0, 2.0, 3.0, 4.0);
// m2 的第一列是 1.0, 2.0
// m2 的第二列是 3.0, 4.0
mat4 m4 = mat4(1.0); // 单位矩阵
vec4 v4 = vec4(0.0); // 零向量
const int lut[3] = int[3](1, 2, 4);
vec2 va[2] =
    vec2[] (vec2(1.0, 2.0), vec2(3.0, 4.0));
bool b = bool(1);
```

- 允许的隐式转换数量，其中一些如下所述

- 整数类型（例如，int 和 uint）可以隐式转换为 float

- 每个整数向量类型（例如，ivec4）可以隐式转换为相同维度的浮点向量类型（例如，vec4）

- 浮点类型不能隐式转换为整数类型

- 无符号整数类型（例如，uint）不能隐式转换为有符号整数类型（例如，int）

- 示例：
```
int i; uint ui; float f; vec4 v4; ivec4 iv4;
// ...
f = i; // OK
// i = f; // 错误：无隐式转换
i = int(f); // OK
// iv4 = v4; // 错误：无隐式转换
iv4 = ivec4(v4); // OK
// i = 0u; // 错误：无隐式转换
// i = ui; // 错误：无隐式转换
i = int(ui); // OK
```

## 角度和三角函数

| 函数 | 描述 |
| --- | --- |
| radians | 从角度转换为弧度 |
| degrees | 从弧度转换为角度 |
| sin | 正弦函数 |
| cos | 余弦函数 |
| tan | 正切函数 |
| asin | 反正弦函数 |
| acos | 反余弦函数 |
| atan | 反正切函数 |

## 指数函数

| 函数 | 描述 |
| --- | --- |
| pow | 幂函数 |
| exp | 底数为 e 的幂函数 |
| log | 自然对数函数 |
| exp2 | 底数为 2 的幂函数 |
| log2 | 底数为 2 的对数函数 |
| sqrt | 平方根函数 |
| inversesqrt | 平方根的倒数函数 |

## 常用函数

| 函数 | 描述 |
| --- | --- |
| abs | 绝对值函数 |
| sign | 符号函数 |
| floor | 向下取整函数 |
| ceil | 向上取整函数 |
| fract | 小数部分函数 |
| mod | 取模函数 |
| min | 两个值中的最小值 |
| max | 两个值中的最大值 |
| clamp | 将值限制在指定范围内 |
| mix | 两个值的仿射组合 |
| step | 阶跃函数 |
| smoothstep | 平滑阶跃函数 |

## 几何函数

| 函数 | 描述 |
| --- | --- |
| length | 向量长度 |
| distance | 两点之间的距离 |
| dot | 点积 |
| cross | 叉积 |
| normalize | 获取单位长度向量 |
| faceforward | 获取与参考向量同方向的向量 |
| reflect | 获取反射方向的向量 |
| refract | 获取折射方向的向量 |

## 片段处理函数

| 函数 | 描述 |
| --- | --- |
| dFdx | 参数相对于 x 的偏导数 |
| dFdy | 参数相对于 y 的偏导数 |
| fwidth | x 和 y 方向导数绝对值之和 |

## 矩阵函数

| 函数 | 描述 |
| --- | --- |
| matrixCompMult | 按分量相乘矩阵 |

## 纹理查找

| 函数 | 描述 |
| --- | --- |
| texture2D | 执行 2D 纹理查找 |
| textureCube | 执行立方体贴图纹理查找 |





## Vector Relational Functions

| 函数 | 描述 |
| :--- | :--- |
| lessThan | 逐分量小于比较 |
| lessThanEqual | 逐分量小于或等于比较 |
| greaterThan | 逐分量大于比较 |
| greaterThanEqual | 逐分量大于或等于比较 |
| equal | 逐分量相等比较 |
| notEqual | 逐分量不等比较 |
| any | 任一分量为真 |
| all | 所有分量均为真 |
| not | 逐分量逻辑补运算 |

- 着色器参数（即着色器的输入和输出变量）和函数参数可以使用 **in** 和 **out** 限定符进行修饰
- 声明为 **in** 的参数：
  - 函数调用时，传递给参数的值会被复制到参数中
  - 函数随后可以修改参数，但更改不会影响调用者
  - 本质上是按值传递语义
- 声明为 **out** 的参数：
  - 参数的值不会由调用者初始化，因此函数开始时参数的初始值未定义
  - 函数必须修改参数
  - 函数执行完成后，参数的值会被复制到用户在调用函数时指定的变量中
- 默认限定符是 **in**
- 示例：
  ```
  float foo(float x, int i, out int n);
  float calculate(in float x, in float y, in int n);
  ```

## 示例：

```
void calc(float x, int i, out float y, out int j) {
    // at this point, y and j are undefined
    y = ++x;
    j = ++i;
}

void func() {
    float a = 0.0;
    int b = 0;
    float c = 0.0;
    int d = 0;
    calc(a, b, c, d);
    // a and b are unchanged by function call
    // c is 1.0, d is 1
}
```

- 全局变量和接口块可以使用 `uniform` 限定符进行声明
- `uniform` 限定符表示，在渲染单个图元期间（即在 `glDraw*` 调用期间），变量的值在多个着色器调用中不会改变
- uniform 变量在着色器和应用程序之间形成链接
- 用于声明着色器和应用程序之间共享的变量（例如，投影矩阵、光源位置、材质颜色）
- uniform 变量不能在着色器中修改
- uniform 变量只能由应用程序修改
- uniform 变量可以在多个着色器中使用（例如，顶点着色器和片元着色器）
- 如果在多个着色器中使用，每个着色器中必须具有相同的声明

示例：

```
uniform mat4 projectionMatrix;
uniform mat4 modelViewMatrix;
```

## 插值限定符

- 着色器的输出和输入可以使用插值限定符进行修饰
- 插值限定符控制特定变量的值如何进行插值
- 插值限定符：**smooth**、**noperspective**、**flat**
- **smooth** 限定符：执行透视校正插值
- **noperspective** 限定符：执行线性插值
- **flat** 限定符：不执行插值（即，值取自图元的挑衅顶点）
- 默认限定符是 **smooth**
- 示例：
  `flat out vec4 color;`

单个三角形渲染，其顶点具有红色、绿色和蓝色的颜色属性，挑衅顶点为最后一个顶点

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1373_0.png)

不进行插值（即，Flat）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1373_1.png)

进行插值（例如，Smooth）

- 布局限定符用于指定变量的存储如何分配等
- 布局限定符（例如，location）通过使用 **layout** 关键字提供
- location 布局限定符可用于指定与变量关联的位置
- 顶点着色器允许在输入变量声明上使用输入布局限定符
- 示例：以下将建立顶点着色器输入 vPosition，从位置编号 1 复制进来：
  `layout(location = 1) in vec4 vPosition;`
- 示例：以下将建立顶点着色器输入 colors，从位置编号 6、7 和 8 复制进来：
  `layout(location = 6) in vec4 colors[3];`

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1375_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1376_0.png)

## 顶点和片元着色器

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1376_1.png)

## 顶点、几何和片元着色器

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1376_2.png)

## 顶点、曲面细分、几何和片元着色器

## 顶点着色器

- 顶点着色器是渲染管线中可编程的着色器阶段，用于处理单个顶点
- 顶点着色器从绘图命令的 VAO 中获取顶点属性数据（例如，位置、法线、颜色和纹理坐标）
- 对于输入顶点流中的每个顶点，生成一个输出顶点流中的顶点
- 输入顶点和输出顶点之间必须是一对一的对应关系
- 独立处理每个顶点
- 顶点着色器的一些用途包括：
  - 使用模型视图矩阵和投影矩阵进行顶点位置变换
  - 法线变换和（如需要）归一化
  - 纹理坐标生成和变换
  - 每顶点光照
  - 颜色计算

### 内置输入变量：

- int gl_VertexID：当前正在处理的顶点的索引
- int gl_InstanceID：执行某种形式的实例化渲染时当前实例的索引
- 与来自 VAO/VBO 的顶点属性相关的其他输入

### 内置输出变量：

- vec4 gl_Position：当前顶点的裁剪空间输出位置
- float gl_PointSize：正在光栅化的点的像素宽度/高度；仅对点图元有意义
- float gl_ClipDistance[]：顶点到每个用户定义的裁剪半空间的距离
- 顶点着色器必须设置 gl_Position

```
// use version 3.30 of GLSL (core profile)
#version 330

// input attribute variable for vertex position
in vec4 aPosition;

// uniform variable for modelview-projection matrix
uniform mat4 uModelViewProjMatrix;

void main() {
    // set output position for vertex
    gl_Position = uModelViewProjMatrix * aPosition;
}
```

## 片元着色器

- 片元着色器是可编程着色器阶段，将光栅化生成的片元处理为一组颜色和单个深度值
- 对于图元覆盖的每个像素样本，生成一个片元
- 每个片元都有窗口空间位置、一些其他值，以及来自上一个顶点处理阶段的所有插值每顶点输出值
- 以单个片元作为输入并生成单个片元作为输出
- 片元着色器的一些用途包括：
  - 每片元光照
  - 每片元计算颜色和纹理坐标
  - 纹理应用（纹理和凹凸映射）
  - 环境映射
  - 雾效计算

### 内置输入变量：

- vec4 gl_FragCoord：片元在窗口空间中的位置
- bool gl_FrontFacing：指示片元是否由图元的前面生成（只有三角形可以有背面）
- vec2 gl_PointCoord：点图元内部定义片元相对于点侧面位置的位置

其他输入变量对应于上一个着色器阶段的输出

### 内置输出变量：

- float gl_FragDepth：片元的深度，默认为 gl_FragCoord.z

用于片元颜色的 vec4 输出变量

## 片元着色器示例

```
1 // use version 3.30 of GLSL (core profile)
2 #version 330
3 
4 // output variable for color
5 out vec4 fColor;
6 
7 void main() {
8   // set output color to white
9   fColor = vec4(1.0, 1.0, 1.0, 1.0);
10 }
```

- 控制顶点着色器（或可选的曲面细分阶段）与固定功能顶点后处理阶段之间图元的处理
- 使用几何着色器是可选的
- 以单个图元作为输入并输出零个或多个图元
- 几何着色器的一些用途包括：
  - 分层渲染
  - 变换反馈





## Geometry Shader Inputs

- 每次几何着色器调用一个输入图元
- 输入图元类型由布局限定符指定，可为以下之一：
  - points, lines, lines_adjacency, triangles,
  - triangles_adjacency
- 输入顶点数由输入图元类型决定（例如，三角形为三个）
- 数组 gl_in 中元素的成员可用作每顶点输入：
  - vec4 gl_Position：顶点位置
  - float gl_PointSize：正在光栅化的点的像素宽度/高度；仅用于点图元
  - float gl_ClipDistance[]：到裁剪平面的距离
- gl_in 包含 N 个元素（索引从 0 开始），其中 N 为输入图元的顶点数
- 之前流水线阶段生成的每个着色器输入始终是数组，每个顶点一个元素
- 每图元输入：
  - gl_PrimitiveIDIn：当前输入图元的 ID
  - gl_InvocationID：当前实例

## Geometry Shader Outputs

- 生成的输出图元类型由布局限定符指定，可为以下之一：points, line_strip, triangle_strip
- 可生成零个或多个输出图元
- 可生成的最大顶点数由 max_vertices 布局限定符指定
- 每顶点输出：
  - vec4 gl_Position：顶点位置
  - float gl_PointSize：正在光栅化的点的像素宽度/高度；仅用于点图元
  - float gl_ClipDistance[]：到裁剪平面的距离
- 每图元输出：
  - vec4 gl_PrimitiveID：要传递给片元着色器的图元 ID
- 在设置完所有每顶点输出后，调用 EmitVertex 来处理顶点输出
- 调用 EmitVertex 后，输出变量的值未定义
- 调用 EndPrimitive 以标志图元结束，从而开始下一个输出图元
- 在最后一个输出图元后不需要调用 EndPrimitive

```glsl
// use version 3.30 of GLSL (core profile)
#version 330

// input primitives are triangles
layout(triangles) in;

// input variable for color
in vec3 vColor[];

// output primitives are triangle strips
// at most three vertices will be generated
layout(triangle_strip, max_vertices = 3) out;

// output variable for color
out vec3 gColor;

void main() {
    // for each vertex of input triangle...
    for (int i = 0; i < 3; ++i) {
        // set position and color of output vertex
        gl_Position = gl_in[i].gl_Position;
        gColor = vColor[i];
        // mark vertex as finished
        EmitVertex();
    }
    EndPrimitive(); // optional
}
```

## Using Shader Programs

- 着色器需要经过编译和链接才能生成可执行的着色器程序
- OpenGL 提供编译器和链接器
- 通常，程序应包含顶点着色器和片元着色器
- 生成可执行着色器程序：
  1. 通过 `glCreateProgram` 创建程序
  2. 对于程序中的每个着色器：
     1. 通过 `glCreateShader` 创建着色器
     2. 通过 `glShaderSource` 加载着色器源代码
     3. 通过 `glCompileShader` 将着色器源代码编译为目标代码，并通过 `glGetShaderiv` 检查编译状态
     4. 通过 `glAttachShader` 将着色器目标代码附加到程序
  3. 链接程序 `glLinkProgram` 并通过 `glGetProgramiv` 检查链接状态
- 当前使用的着色器程序通过 `glUseProgram` 选择
- 着色器和程序在不再需要时可通过 `glDeleteShader` 和 `glDeleteProgram` 删除

- 应用程序需要一种方式来引用着色器中的属性变量和 uniform 变量（例如，为了将数据与这些变量关联）
- 每个属性变量和 uniform 变量都有一个称为 location 的整数标识符
- location 用作明确命名着色器变量的方式
- GLSL 提供通过 `location` 布局限定符强制变量具有特定 location 的机制
- 可按名称查询变量的 location（在未使用 `location` 布局限定符时最有用）
- 在链接着色器程序之前，可通过 `glBindAttribLocation` 强制属性变量使用特定 location

- 通过 glGetAttribLocation 获取着色器变量的 location

- 示例：查询属性变量 aPosition 的 location：

```
GLuint program; // shader program ID
// ...
GLint loc = glGetAttribLocation(program,
"aPosition");
```

- 通过 glGetUniformLocation 获取 uniform 变量的 location

- 示例：查询 uniform 变量 uModelViewProjMatrix 的 location：

```
GLuint program; // shader program ID
// ...
GLint loc = glGetUniformLocation(program,
"uModelViewProjMatrix");
```

- 应用程序需要能够将着色器属性变量与数据源（即 VAO 中的 VBO 数据）关联

- 要将（VAO 中的）VBO 数据与顶点着色器中的属性变量关联，请在绑定包含属性数据的 VAO/VBO 时调用 `glVertexAttribPointer`

- `glVertexAttribPointer` 调用指定：

- 顶点属性变量的 location

- 每个顶点属性的分量数（例如，1、2、3 或 4）

- 每个分量的类型（例如，`GL_FLOAT` 或 `GL_DOUBLE`）

- 定点值是否应归一化（例如，有符号值归一化到 [-1,1]，无符号值归一化到 [0,1]）

- 数组中连续顶点属性之间的步长（即字节偏移量）

- 数组中第一个顶点属性第一个分量的偏移量

- 要启用与 VAO 关联的属性数据的使用，请在绑定包含属性数据的 VAO 时调用 `glEnableVertexAttribArray`

### Part of Vertex Shader

```
in vec3 aPosition;
```

### Part of Application Program

```
GLuint program; // program ID
GLuint vao; // VAO ID
GLuint vbo; // VBO ID
GLuint offset; // offset of data in VBO
GLsizei stride; // stride of data in VBO
// ...
GLint loc = glGetAttribLocation(program,
    "aPosition");
glBindVertexArray(vao);
glBindBuffer(GL_ARRAY_BUFFER, vbo);
glVertexAttribPointer(loc, 3, GL_FLOAT, GL_FALSE,
    stride, reinterpret_cast<GLvoid*>(offset));
glEnableVertexAttribArray(loc);
```

## Accessing Uniform Variables from Application Program

- 应用程序需要能够访问着色器中的 uniform 变量
- 应用程序只能写入 uniform 变量，因为数据单向流动（即，从应用程序到着色器）
- uniform 变量通过 location 标识
- 要修改 uniform 变量，必须知道其 location
- 通过 glUniform* 修改 uniform 变量（该函数通过 location 标识要更改的变量）
- 示例：

### Part of Shader

```
uniform float uTime;
```

### Part of Application Program

```
GLuint program; // shader program ID
// ...
GLint loc = glGetUniformLocation(program, "uTime");
glUniform1f(loc, 1.5f);
```

### Section 5.6.3

## Shader Examples

- 顶点着色器为每个顶点提供两个属性（位置和颜色）
- 希望在面上实现颜色的平滑插值
- 下面显示了由单个三角形组成的网格的渲染输出

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1394_0.png)

### Vertex Shader

```
#version 330

in vec4 aPosition; // input vertex position attribute
in vec4 aColor; // input vertex color attribute

out vec4 vColor; // output vertex color (interpolated)

// uniform variable for modelview-projection
// matrix product
uniform mat4 uModelViewProjMatrix;

void main() {
    vColor = aColor;
    gl_Position = uModelViewProjMatrix * aPosition;
}
```

### Fragment Shader

```
#version 330

in vec4 vColor; // input color (interpolated)

out vec4 fColor; // output fragment color

void main() {
    fColor = vColor;
}
```

- 使用片元着色器将三角形渲染以覆盖整个绘图区域，并将 Mandelbrot 集贴图到三角形上

- 下面显示了一些渲染结果示例

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1396_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1396_1.png)

- Mandelbrot 集：所有复数 c 的集合，使得序列 \(z_0, z_1, z_2, ...\) 不趋向于无穷大，其中

  \[
  z_n = \begin{cases} 
  z_{n-1}^2 + c & \text{if } n \ge 1 \\
  c & \text{if } n = 0 
  \end{cases}
  \]

- 将复平面中的矩形区域与图形视口关联

- 对于视口中每个像素对应的点，确定上述迭代过程中结果不变得过大（即趋向于无穷大）的步骤数

- 根据获得的迭代次数为每个像素分配颜色




![](img/da2ec4e77cea642206efbf3f8d9a5caf_1398_0.png)

- 应用程序仅渲染两个覆盖视口整个范围的三角形 ($\{v_k\}$ 为位置坐标；$\{t_k\}$ 为纹理坐标)
- 纹理坐标区域 $[-\frac{1}{2}, \frac{1}{2}] \times [-\frac{1}{2}, \frac{1}{2}]$ 对应整个视口
- 复平面中以点 $center$ 为中心、宽高为 $scale$ 的正方形区域映射到纹理坐标中的区域 $[-\frac{1}{2}, \frac{1}{2}] \times [-\frac{1}{2}, \frac{1}{2}]$

```glsl
#version 330

in vec3 aPosition; // position vertex attribute
in vec3 aTexCoord; // texture-coordinate vertex attribute

out vec3 vTexCoord; // texture coordinate (interpolated)

void main() {
    vTexCoord = aTexCoord;
    gl_Position = vec4(aPosition, 1.0);
}
```

```glsl
#version 330

in vec3 vTexCoord; // texture coordinates

out vec4 fColor; // vertex color

uniform vec2 center; // center of viewing region
uniform float scale; // width/height of viewing region
uniform int maxIters; // maximum iteration count

int mandelbrot(vec2 c) {
    vec2 z = vec2(0.0, 0.0);
    int i;
    for (i = 0; i < maxIters; ++i) {
        z = vec2(z.x * z.x - z.y * z.y + c.x, 2.0 * z.x * z.y + c.y);
        if (length(z) > 2.0) {break;}
    }
    return i;
}

float lookup(float x, float c) {return c * mod(x, 1.0 / c);}

void main() {
    int i = mandelbrot(vec2(scale * vTexCoord.x + center.x,
        scale * vTexCoord.y + center.y));
    float t = float(i) / maxIters;
    fColor = vec4(lookup(t, 2.0), lookup(t, 4.0), lookup(t, 8.0), 1.0);
}
```

- 使用几何着色器缩小发送到渲染管线的三角形
- 三角形向其质心收缩，因此原本相接的三角形之间现在有间隙
- 示例渲染结果如下所示

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1401_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1401_1.png)

正常渲染

使用缩小面片渲染

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1402_0.png)

- 每个顶点 $v_k$ 沿质心 $c$ 方向移动到新位置 $v'_k = \frac{1}{2}(v_k + c)$（即 $v_k$ 和 $c$ 的中点）
- 三角形收缩形成的间隙用绘制为黑色的新三角形填充

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1403_0.png)

- 间隙可用顶点为 $v_2, v'_2, v_1, v'_1, v_0, v'_0, v_2, v'_2$ 的三角形条带填充

```glsl
#version 330

in vec3 aPosition; // position vertex attribute
in vec3 aColor; // color vertex attribute

out vec3 vColor; // color (interpolated)

void main() {
    gl_Position = vec4(aPosition, 1.0);
    vColor = aColor;
}
```

```glsl
#version 330

layout(triangles) in; // triangle primitives as input
in vec3 vColor[]; // input vertex colors

layout(triangle_strip, max_vertices=11) out;
// triangle strips as output; at most 11 vertices
out vec3 gColor; // output color (interpolated)

uniform mat4 uModelViewProjMatrix;
// modelview-projection matrix product
```

## ShrinkFace：几何着色器（续）

```glsl
void main() {
    vec3 v[6];
    for (int i = 0; i < 3; ++i) {v[i] = gl_in[i].gl_Position.xyz;}
    // compute centroid of triangle
    vec3 c = (v[0] + v[1] + v[2]) / 3.0;
    // compute vertices of shrunk triangle and generate
    // triangle strip consisting only of shrunk triangle
    for (int i = 0; i < 3; ++i) {
        v[i + 3] = c + 0.5 * (v[i] - c);
        gl_Position = uModelViewProjMatrix * vec4(v[i + 3], 1.0);
        gColor = vColor[i];
        EmitVertex();
    }
    EndPrimitive();
    // generate triangle strip to fill gap between triangles
    // introduced by shrinking
    const int lut[] = int[](2, 5, 1, 4, 0, 3, 2, 5);
    for (int i = 0; i < 8; ++i) {
        gl_Position = uModelViewProjMatrix * vec4(v[lut[i]], 1.0);
        gColor = vec3(0.0, 0.0, 0.0);
        EmitVertex();
    }
}
```

```glsl
#version 330

in vec3 gColor; // input color

out vec4 fColor; // output color

void main() {
    fColor = vec4(gColor, 1.0);
}
```

- 使用几何着色器辅助在渲染表面上叠加线框
- 示例渲染输出如下所示

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1408_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1408_1.png)

未显示边缘

使用着色器显示边缘

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1409_0.png)

- 三角形边缘上的点必须恰好有一个或两个重心坐标等于零，而内部点必须有三个非零坐标
- 如果至少有一个重心坐标很小，则该点必靠近边缘
- 如果靠近边缘，则使用不同颜色

```glsl
#version 330

in vec3 aPosition; // position vertex attribute
in vec3 aColor; // color vertex attribute

out vec3 vColor; // output color (interpolated)

uniform mat4 uModelViewProjMatrix;
// modelview-projection matrix product

void main() {
    gl_Position = uModelViewProjMatrix * vec4(aPosition, 1.0);
    vColor = aColor;
}
```

```glsl
#version 330

layout(triangles) in; // triangles as input
in vec3 vColor[]; // vertex colors

layout(triangle_strip, max_vertices=3) out;
// triangle strips as output; at most 3 vertices
out vec3 gColor; // output color
noperspective out vec3 gBaryCoord;
// output barycentric coordinates (interpolated)

void main() {
    const vec3 lut[3] = vec3[3](
        vec3(1.0, 0.0, 0.0),
        vec3(0.0, 1.0, 0.0),
        vec3(0.0, 0.0, 1.0));
    for (int i = 0; i < 3; ++i) {
        gl_Position = gl_in[i].gl_Position;
        gBaryCoord = lut[i];
        gColor = vColor[i];
        EmitVertex();
    }
}
```

```glsl
#version 330

in vec3 gColor; // input color
noperspective in vec3 gBaryCoord;
// input barycentric coordinates

out vec4 fColor; // output color

void main() {
    const vec3 edgeColor = vec3(0.0, 0.0, 0.0);
    const float edgeWidth = 1.0;
    vec3 d = fwidth(gBaryCoord);
    vec3 a3 = smoothstep(vec3(0.0), d * edgeWidth, gBaryCoord);
    float v = min(min(a3.x, a3.y), a3.z);
    fColor = vec4(mix(edgeColor, gColor, v), 1.0);
}
```

- `smoothstep` 的上阈值相对于近似梯度幅值选定，以使线框中边缘的厚度与三角形大小无关
- 下面所示的用于计算 `a3` 的更简单代码会导致线框中边缘的厚度取决于三角形大小，这在美观性上会差一些：
  `vec3 a3 = smoothstep(vec3(0.0), vec3(0.02), gBaryCoord);`

## 光照属性：

- \(\ell_a\)：光源的环境分量
- \(\ell_d\)：光源的漫反射分量
- \(\ell_s\)：光源的镜面反射分量

## 材质属性：

- \(k_a\)：环境反射常数
- \(k_d\)：漫反射常数
- \(k_s\)：镜面反射常数
- \(\alpha\)：光泽度常数

## 向量：

- \(\ell\)：从表面点指向光源的单位向量
- \(n\)：表面点处的单位法向量
- \(v\)：从表面点指向观察者的单位向量
- \(r\)：从此表面点完全反射光线所采取方向的单位向量（即，\(r = 2(\ell \cdot n)n - \ell\)）

表面点的照度 \(i\) 由以下公式给出：

\(i = k_a \ell_a + \max\{(\ell \cdot n), 0\} k_d \ell_d + \max\{(r \cdot v)^\alpha, 0\} u(\ell \cdot n) k_s \ell_s\)

其中 \(u\) 为单位阶跃函数

## ADS 光照模型：图示

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1414_0.png)

- \(\ell\)：从表面点指向光源的单位向量
- \(n\)：表面点处的单位法向量
- \(v\)：从表面点指向观察者的单位向量
- \(r\)：从此表面点完全反射光线所采取方向的单位向量





## 逐顶点光照：着色器示例

- 使用环境-漫反射-镜面反射（ADS）模型的逐顶点光照
- 下方显示示例渲染结果

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1415_0.png)

### 逐顶点光照：顶点着色器

```glsl
#version 330

in vec3 aPosition; // position vertex attribute
in vec3 aNormal; // normal vertex attribute

out vec3 vColor; // output color (interpolated)

uniform mat4 uModelViewMatrix; // modelview matrix
uniform mat3 uNormalMatrix; // normal transformation matrix
uniform mat4 uModelViewProjMatrix;
// modelview-projection matrix product

struct LightSourceParams {
	vec4 position; // position
	vec3 ambient; // ambient component
	vec3 diffuse; // diffuse component
	vec3 specular; // specular component
};
uniform LightSourceParams uLight; // light parameters

struct MaterialParams {
	vec3 ambient; // ambient reflectance
	vec3 diffuse; // diffuse reflectance
	vec3 specular; // specular reflectance
	float shininess; // specular exponent
};
uniform MaterialParams uMaterial; // material parameters

vec3 ads(vec4 position, vec3 normal) {
    vec3 s = normalize(vec3(uLight.position - position));
    vec3 v = normalize(-position.xyz);
    vec3 r = reflect(-s, normal);
    float sn = dot(s, normal);
    vec3 ambient = uLight.ambient * uMaterial.ambient;
    vec3 diffuse = uLight.diffuse * uMaterial.diffuse *
        max(sn, 0.0);
    diffuse = clamp(diffuse, 0.0, 1.0);
    vec3 specular = (sn > 0.0) ? (uLight.specular *
        uMaterial.specular * pow(max(dot(r, v), 0.0),
        uMaterial.shininess)) : vec3(0.0);
    specular = clamp(specular, 0.0, 1.0);
    return clamp(ambient + diffuse + specular, 0.0, 1.0);
}

void main() {
    vec3 eyeNorm = normalize(uNormalMatrix * aNormal);
    vec4 eyePos = uModelViewMatrix * vec4(aPosition, 1.0);
    vColor = ads(eyePos, eyeNorm);
    gl_Position = uModelViewProjMatrix *
        vec4(aPosition, 1.0);
}
```

```glsl
#version 330

in vec3 vColor; // input color

out vec4 fColor; // output color

void main() {
    fColor = vec4(vColor, 1.0);
}
```

## 逐片元光照

- 使用环境-漫反射-镜面反射（ADS）模型的逐片元光照
- 示例渲染结果与逐顶点光照结果一起显示，以供比较

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1419_0.png)

逐顶点光照

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1419_1.png)

逐片元光照

### 逐片元光照：顶点着色器

```glsl
#version 330

in vec3 aPosition; // position vertex attribute
in vec3 aNormal; // normal vertex attribute

out vec3 vPosition; // output position (interpolated)
out vec3 vNormal; // output normal (interpolated)

uniform mat4 uModelViewMatrix; // modelview matrix
uniform mat3 uNormalMatrix; // normal transformation matrix
uniform mat4 uModelViewProjMatrix;

// modelview-projection matrix product
void main() {
    vNormal = normalize(uNormalMatrix * aNormal);
    vPosition = vec3(uModelViewMatrix * vec4(aPosition, 1.0));
    gl_Position = uModelViewProjMatrix * vec4(aPosition, 1.0);
}
```

### 逐片元光照：片元着色器（续）

```glsl
#version 330

in vec3 vNormal; // input normal
in vec3 vPosition; // input position

out vec4 fColor; // output color

struct LightSourceParams {
    vec4 position; // position
    vec3 ambient; // ambient component
    vec3 diffuse; // diffuse component
    vec3 specular; // specular component
};

uniform LightSourceParams uLight; // light parameters

struct MaterialParams {
    vec3 ambient; // ambient reflectance
    vec3 diffuse; // diffuse reflectance
    vec3 specular; // specular reflectance
    float shininess; // specular exponent
};

uniform MaterialParams uMaterial; // material parameters

vec3 ads(vec4 position, vec3 normal) {
    vec3 s = normalize(vec3(uLight.position - position));
    vec3 v = normalize(-position.xyz);
    vec3 r = reflect(-s, normal);
    float sn = dot(s, normal);
    vec3 ambient = uLight.ambient * uMaterial.ambient;
    vec3 diffuse = uLight.diffuse * uMaterial.diffuse *
        max(sn, 0.0);
    diffuse = clamp(diffuse, 0.0, 1.0);
    vec3 specular = (sn > 0.0) ? uLight.specular *
        uMaterial.specular * pow(max(dot(r, v), 0.0),
        uMaterial.shininess) : vec3(0.0);
    specular = clamp(specular, 0.0, 1.0);
    return clamp(ambient + diffuse + specular, 0.0, 1.0);
}

void main() {
    fColor = vec4(ads(vec4(vPosition, 1.0), vNormal), 1.0);
}
```

### 第 5.6.4 节

### OpenGL 示例程序

- 简单的 2-D 图形
- 绘制点、线、三角形和四边形

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1424_0.png)

- 简单的 3-D 图形
- 绘制并动画化多个简单多面体

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1425_0.png)

- 带光照的 3-D 图形
- 绘制带光照的立方体

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1426_0.png)

- 线框网格查看器
- 允许将多边形网格显示为线框

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1427_0.png)

## 第 5.6.5 节

### 参考文献

- D. Shreiner, G. Sellers, J. Kessenich, 和 B. Licea-Kane. *OpenGL 编程指南*. Addison-Wesley, 美国新泽西州上鞍河市, 第 8 版, 2013.
- R. S. Wright Jr., N. Haemel, G. Sellers, 和 B. Lipchak. *OpenGL 超级宝典*. Addison-Wesley, 美国新泽西州上鞍河市, 第 5 版, 2011.
- E. Angel 和 D. Shreiner. *交互式计算机图形——基于着色器 OpenGL 的自顶向下方法*. Addison-Wesley, 美国波士顿, 第 6 版, 2012.
- M. Bailey 和 S. Cunningham. *图形着色器——理论与实践*. CRC Press, 美国博卡拉顿, 第 2 版, 2012.
- R. J. Rost. *OpenGL 着色语言*. Addison-Wesley, 美国波士顿, 第 2 版, 2006.
- D. Wolff. *OpenGL 4.0 着色语言手册*. Packt Publishing, 英国伯明翰, 2011.
- OpenGL 图形系统：规范（版本 4.4（核心配置文件）），2014 年 3 月.
- OpenGL 着色语言——语言版本 4.40，2014 年 6 月.
- OpenGL 网站，http://www.opengl.org.
- OpenGL 软件开发工具包 (SDK)，https://www.opengl.org/sdk（每个 OpenGL 函数的完整文档可在 http://www.opengl.org/sdk/docs/man 上找到）.
- YouTube 上的 Khronos Group，https://www.youtube.com/user/khronosgroup.
- Ed Angel 和 Dave Shreiner，OpenGL 编程简介，SIGGRAPH 2013，可在线访问 https://youtu.be/6-9XFm7XAT8.

- OpenGL 扩展管理库 (GLEW)
  - http://glew.sourceforge.net
  - http://www.opengl.org/sdk/libs/GLEW
- OpenGL 框架 (GLFW) 库
  - http://www.glfw.org
- OpenGL 实用工具包 (GLUT) 库
  - http://sourceforge.net/projects/freeglut
- OpenGL 数学 (GLM) 库
  - http://glm.g-truc.net
- Qt 库
  - http://www.qt.io
  - http://www.qt.io/developers

## 第 5.7 节

### 其他库

- Eigen
  - 用于线性代数的 C++ 库
  - 网站：http://eigen.tuxfamily.org

- Lapack++
  - 用于高性能线性代数计算的 C++ 库
  - LAPACK 和 BLAS 的 C++ 封装
  - 网站：http://lapackpp.sourceforge.net

- Armadillo
  - 用于线性代数的 C++ 库
  - 网站：http://arma.sourceforge.net

- GNU 科学库
  - 用于数值分析的 C 库
  - 网站：http://www.gnu.org/software/gsl

- GNU 多精度库
  - 用于任意精度算术的 C 库
  - 网站：http://gmplib.org

### Boost.uBLAS

- 用于数值计算的 C++ 库
- 网站：http://www.boost.org/doc/libs/release/libs/numeric/ublas

### Boost.Rational

- C++ 有理数库
- 网站：www.boost.org/doc/libs/release/libs/rational

### Boost.Interval

- C++ 区间算术库
- 网站：www.boost.org/doc/libs/release/libs/numeric/interval/doc/interval.htm

### Boost.Math

- C++ 库
- 提供数学常数、GCD、LCM、四元数等
- 网站：http://www.boost.org/doc/libs/release/libs/math

### 线性代数包 (LAPACK)

- 用于数值计算的 Fortran 库





## 基础线性代数子程序 (BLAS)

- 网站：http://www.netlib.org/lapack
- 发布执行基础线性代数运算库的事实标准 API
- 使用 Fortran 编写
- 网站：http://www.netlib.org/blas

# 第 6 部分

## 编程

## 第 6.1 节

## 良好编程实践

### 格式化、命名与文档化

- 保持源代码*格式化*的一致性（例如，缩进策略、制表符与空格、间距、括号/圆括号）。
- 避免与常见做法相悖的格式化风格。
- 保持标识符（例如，对象、函数、命名空间、类型的名称）和文件所使用的*命名约定*的一致性。
- 避免与常见做法相悖的古怪命名约定。
- *注释*你的代码。如果代码文档完善，应该能够在无需任何先验代码知识的情况下快速确定代码的作用。
- 为标识符（例如，对象、函数、类型等的名称）使用*有意义的名称*。这可以提高代码的可读性。
- 避免*魔法字面量常量*。定义一个常量对象并为其赋予有意义的名称。

```
const int maxTableSize = 100;
std::vector<TableEntry> table(maxTableSize);
```

### 错误处理

- 如果程序要求满足某些*用户输入约束*才能正确运行，不要假设这些约束会被满足。相反，始终检查它们。
- 始终*优雅地*处理错误。
- 提供*有用的*错误消息。
- 始终*检查返回代码*。即使操作/函数理论上不可能失败（在假设无错误代码的前提下），在实践中也可能由于错误而失败。
- 如果执行的操作可能失败，请检查操作的*状态*以确保它没有失败（即使你认为它不应该失败）。例如，检查流上的错误条件。
- 如果函数可能失败，始终检查其*返回值*。

- 不要*不必要地使*代码复杂化。使用能够满足当前问题需求的最简单解决方案。
- 不要施加*虚假的限制*。如果可以在不使代码复杂化的情况下处理更一般的情况，并且处理这种更一般的情况可能有帮助，那么请处理这种情况。
- 不要*不必要地优化*代码。高度优化的代码通常可读性要差得多。此外，高度优化的代码通常更难正确编写（即，没有错误）。不要编写明显会导致性能问题的极其低效的代码，但也不要在避免已知会导致性能问题的极端低效之外再进行优化。

### 代码重复

- 避免代码*重复*。如果在多个地方需要相似的代码，请将代码放入函数中。此外，利用模板来避免代码重复。

- 避免代码重复有许多优点。

- 1. 它简化了代码理解。（理解一次，而不是 n 次。）
- 2. 它简化了测试。（测试一次，而不是 n 次。）
- 3. 它简化了调试。（在一个地方修复错误，而不是 n 个地方。）
- 4. 它简化了代码维护。（在一个地方更改代码，而不是 n 个地方。）

- 善用可用的*库*。不要重复造轮子。如果库提供了所需功能的代码，请使用库中的代码。

- 避免函数中*多个返回路径*（即，多个退出点），当它们用于使（而非简化）代码结构复杂化时。
- 避免使用*全局对象*。例如，使用静态数据成员而不是全局对象。在设计良好的代码中，很少需要全局对象。
- 确保代码是*const 正确*的。
- 如果对象不需要更改，请将其设为 const。这可以提高代码的可读性。这也有助于确保代码的 const 正确性。
- 避免将许多未知标识符引入作用域。例如，避免使用类似：
  `using namespace std;`
  的结构。仅在需要时才将标识符引入作用域。

- 不要依赖*未定义/未指定/实现定义的行为*。不要依赖语言未承诺的任何行为。不要依赖库的未记录功能。也就是说，不要以可能仅在某些计算平台上或满月时才能工作的方式编写代码。

- 启用*编译器警告消息*。注意编译器发出的警告消息。

- 学习如何使用*源级调试器*。有时你会绝对需要它。

- 小心避免使用不引用有效数据的引用、指针、迭代器。始终要清楚哪些操作会使引用、指针和迭代器失效。

- 前置条件：函数调用前必须为真的条件
- 例如，计算 \(x\) 平方根的函数的前置条件：\(x \ge 0\)
- 后置条件：函数调用后必须为真的条件
- 例如，从大小为 \(n\) 的表中移除条目的函数的后置条件：表的新大小 \(n - 1\)
- 只要可行，就检查函数的前置条件和后置条件是否被违反
- 如果前置条件或后置条件被违反，请立即终止程序以帮助定位错误（例如，通过调用 `std::abort` 或 `std::terminate`）

- 编写代码时最重要的一点是它要*正确*地完成其预定的工作。也就是说，不应该有任何错误。

- *测试*你的代码。如果你花在测试代码上的时间不如编写代码的时间多，那么你可能没有进行足够的测试。

- 测试应尽可能多地覆盖代码（即，提供良好的*代码覆盖率*）。

- 设计和构建代码，使其易于测试。换句话说，测试应在*设计期间*考虑。

- 你的代码会有错误。设计代码以帮助你隔离错误。使用*断言*。使用*前置条件*和*后置条件*。

- 设计模块化代码，使其可以分*片段*编写和测试。软件的首次测试绝不应该是对整个软件进行整体测试。

- 通常，为了充分测试代码，必须编写单独的*专用测试代码*。

### 1-D 数组类的下标运算符：

```
template <class T>
const T& Array_1<T>::operator[](int i) const {
    // Precondition: index is in allowable range
    assert(i >= 0 && i < data_.size());
    return data_[i];
}
```

### 接受指针参数的函数：

```
int stringLength(const char* ptr) {
    // Precondition: pointer is not null
    assert(ptr);
    // Code to compute and return string length.
    // ...
}
```

### 修改高度复杂数据结构的函数：

```
void modifyDataStructure(Type& dataStructure) {
    // Precondition: data structure is in valid state
    assert(isDataStructureValid(dataStructure));
    // Complicated code to update data structure.
    // ...
    // Postcondition: data structure is in valid state
    assert(isDataStructureValid(dataStructure));
}
```

## 第 6.2 节

## 算法

- 两个最基本的性能指标，通常也是最受关注的：
  - 1. 时间复杂度
  - 2. 空间复杂度

- **时间复杂度**：执行代码所需的时间量

- **空间复杂度**：代码执行所需的内存量

- 通常必须同时考虑时间和空间复杂度，因为一种复杂度通常可以与另一种进行权衡

- 从实际角度来看，真实世界的时间和内存使用才是最重要的（与某些近似的代码复杂度理论度量相对）

- 需要在设计软件时能提供指导的技术，以便后续实现（设计）更有可能具有可接受的性能

- 许多因素可能会影响性能，包括：
  - CPU 指令数
  - 缓存效率
  - 并行性和并发程度
  - 资源利用率（例如，内存、磁盘和网络）




## 随机存取机（RAM）模型

- 算法可以使用随机存取机（RAM）模型以与机器无关的方式进行度量
- 该模型假设为单处理器
- 指令按顺序执行，不存在并发操作
- 基本类型：整数和浮点数
- 每个基本操作耗时一个时间单位
- 基本操作包括：
  - 对基本类型的算术运算（例如，加法、减法、乘法、除法）
  - 基本类型的加载和存储
  - 分支操作（例如，条件分支、跳转）
  - 子程序调用
- 循环和子程序不被视为基本操作，而是众多基本操作的组合
- 每次内存访问耗时一个时间单位
- 可用内存量无界

- 复杂度表示为输入问题规模的函数
- **最坏情况复杂度**：给出算法对任何给定规模输入的复杂度上界
- **平均复杂度**：若对所有给定规模输入分配概率度量，则给出算法在统计意义上的平均复杂度
- 通常，算法仅在极少数可能输入下才会趋近最坏情况复杂度，在这种情况下，平均复杂度可能比最坏情况复杂度更具实用价值
- 有时算法可能被多次调用，单次调用的开销难以单独确定（例如，`std::vector` 的 `push_back` 成员函数的时间复杂度）
- **摊还复杂度**：对算法一系列调用进行评估时的每次调用复杂度
- 摊还复杂度对算法一系列调用的总开销提供保证，而非单次调用（例如，`std::vector` 的 `push_back` 成员函数具有摊还常数时间）

### 算法的渐近分析

- 渐近分析研究当问题规模变得任意大时算法的行为
- **渐近复杂度**：当问题规模变得任意大时算法的极限复杂度
- 通常关注：
  - 渐近时间复杂度
  - 渐近空间复杂度
- 算法的渐近时间和空间复杂度通常比精确运行时间和内存使用量更容易确定
- 通常（但并非总是！），渐近性能更高效的算法对于除非常小的输入外的所有情况都是最佳选择
- 渐近表示法（将在下文讨论）提供了一种描述函数的方法，对渐近分析非常有用

### Big-Theta（Θ）表示法

- **Big-Theta（Θ）表示法**：对于函数 g，Θ(g) 表示所有函数 f 的集合，使得存在正常数 c₁、c₂ 和 n₀，满足
  
  $$0 \le c_1g(n) \le f(n) \le c_2g(n) \quad \text{对所有 } n \ge n_0 成立$$

- Θ(g) 中的函数在渐近意义上以与 g **相同** 的速率增长（在常数因子范围内）
- 实际上，对于足够大的 n（即 n ≥ n₀），f(n) 被夹在 c₁g(n) 和 c₂g(n) 之间
- 用于对函数提供（渐近）**下界和上界**，各在常数因子范围内（提供渐近紧确界）
- 如果 f ∈ Θ(g)，则对于足够大的 n，f(n) 在常数因子范围内等于 g(n)
- 示例：
  - f(n) = an² + bn + c，其中 a、b、c 为常数且 a > 0；
    f ∈ Θ(n²) 但 f ∉ Θ(n) 且 f ∉ Θ(n³)
  - f(n) = Σᵢ₌₀ᵈ aᵢnⁱ，其中 {aᵢ} 为常数且 a_d > 0；
    f ∈ Θ(n^d) 但 f ∉ Θ(n^(d+1)) 且 f ∉ Θ(n^(d-1))

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1454_0.png)

- $f \in \Theta(g)$
- 对于 $n \ge n_0$，$f(n)$ 由 $c_1g(n)$ 下界且由 $c_2g(n)$ 上界
- 渐近意义上，$f$ 以与 $g$ 相同的速率增长（在常数因子范围内）

### Big-Oh（O）表示法

- Big-Oh（O）表示法：对于函数 g，O(g) 表示所有函数 f 的集合，使得存在正常数 c 和 n0，满足
  0 ≤ f(n) ≤ cg(n) 对所有 n ≥ n0 成立

- O(g) 中的函数在渐近意义上增长速率不超过 g（在常数因子范围内）
- 用于对函数提供（渐近）上界，在常数因子范围内
- 如果 f ∈ O(g)，则对于足够大的 n，f(n) 在常数因子范围内小于或等于 g(n)
- 由于 Θ(g(n)) ⊂ O(g(n))，f(n) ∈ Θ(g(n)) 蕴含 f(n) ∈ O(g(n))
- 常用于对算法最坏情况运行时间进行界定
- 示例：
  - f(n) = 3n^2 + 2n + 1；f ∈ O(n^2) 且 f ∈ O(n^3) 但 f ∉ O(n)
  - f(n) = 5n + 42；f ∈ O(n) 且 f ∈ O(n^2) 但 f ∉ O(1)
  - f(n) = \sum_{i=0}^d a_i n^i，其中 {a_i} 为常数且 a_d > 0；
    f ∈ O(n^d) 且 f ∈ O(n^{d+1}) 但 f ∉ O(n^{d-1})

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1456_0.png)

- \( f \in O(g) \)
- 对于 \( n \ge n_0 \)，$f(n)$ 由 $cg(n)$ 上界
- 渐近意义上，$f$ 的增长速率不超过 $g$（在常数因子范围内）

### Big-Omega（Ω）表示法

- **Big-Omega（Ω）表示法**：对于函数 g，Ω(g) 表示所有函数 f 的集合，使得存在正常数 c 和 n0，满足
  
  $$0 \le cg(n) \le f(n) \quad \text{对所有 } n \ge n_0 成立$$

- Ω(g) 中的函数在渐近意义上增长速率至少为 g（在常数因子范围内）
- 用于对函数提供（渐近）下界，在常数因子范围内
- 如果 f ∈ Ω(g)，则对于足够大的 n，f(n) 在常数因子范围内大于或等于 g(n)
- 由于 Θ(g(n)) ⊂ Ω(g(n))，f(n) ∈ Θ(g(n)) 蕴含 f(n) ∈ Ω(g(n))
- 示例：
  - f(n) = 5n^3 + n；f ∈ Ω(n^3) 且 f ∈ Ω(n^2) 但 f ∉ Ω(n^4)
  - f(n) = an^2 + bn + c，其中 a、b、c 为常数且 a > 0；f ∈ Ω(n^2) 且 f ∈ Ω(n) 但 f ∉ Ω(n^3)
  - f(n) = \sum_{i=0}^d a_i n^i，其中 {a_i} 为常数且 a_d > 0；f ∈ Ω(n^d) 且 f ∈ Ω(n^{d-1}) 但 f ∉ Ω(n^{d+1})

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1458_0.png)

- $f \in \Omega(g)$
- 对于 $n \ge n_0$，$f(n)$ 由 $cg(n)$ 下界
- 渐近意义上，$f$ 的增长速率不小于 $g$（在常数因子范围内）

- 小-o（o）表示法：对于函数 g，o(g) 表示所有函数 f 的集合，使得对于任意正常数 c，存在正常数 n0，满足
  
  0 \le f(n) < cg(n) \quad \text{对所有 } n \ge n_0 成立

- o(g) 中的函数在渐近意义上以严格小于 g 的速率增长（在常数因子范围内）
- 用于对函数提供非渐近紧确的上界
- f \in o(g) 意味着当 n 变得任意大时，f(n) 相对于 g(n) 变得微不足道（即，lim_{n->\infty} \frac{f(n)}{g(n)} = 0）
- 示例：
  - f(n) = 3n^3 + 2n + 1；f \in o(n^5) 且 f \in o(n^4) 但 f \notin o(n^3)
  - f(n) = 2n^2；f \notin o(n^2) 但 f \in O(n^2)
  - f(n) = \sum_{i=0}^d a_i n^i，其中 {a_i} 为常数且 a_d > 0；
    f \in o(n^{d+1}) 且 f \in o(n^{d+2}) 但 f \notin o(n^d) 且 f \notin o(n^{d-1})

- 小-omega（ω）表示法：对于函数 g，ω(g) 表示所有函数 f 的集合，使得对于任意正常数 c，存在正常数 n0，满足
  
  0 ≤ cg(n) < f(n) 对所有 n ≥ n0 成立

- ω(g) 中的函数在渐近意义上以严格大于 g 的速率增长（在常数因子范围内）
- 用于对函数提供非渐近紧确的下界
- f ∈ ω(g) 意味着当 n 变得任意大时，f(n) 相对于 g(n) 变得任意大（即，lim_{n→∞} f(n)/g(n) = ∞）
- 示例：
  - f(n) = 3n^2；f ∈ ω(n) 但 f ∉ ω(n^2)
  - f(n) = an^2 + bn + c，其中 a、b、c 为常数且 a > 0；
    f ∈ ω(n) 且 f ∈ ω(1) 但 f ∉ ω(n^2) 且 f ∉ ω(n^3)
  - f(n) = Σ_{i=0}^d a_i n^i，其中 {a_i} 为常数且 a_d > 0；
    f ∈ ω(n^{d-1}) 但 f ∉ ω(n^d) 且 f ∉ ω(n^{d+1})

- 当渐近表示法单独出现在等式右侧时，等号表示集合成员关系
- 例如：
  - $f(n) = \Theta(g(n))$ 表示 $f(n) \in \Theta(g(n))$
- 更一般地，当渐近表示法出现在公式中时，被解释为某个匿名函数的占位符
- 例如：
  - $3n^2 + 2n + 1 = 3n^2 + \Theta(n)$ 表示 $3n^2 + 2n + 1 = 3n^2 + f(n)$，其中 $f(n)$ 是 $\Theta(n)$ 中的某个函数（即，$f(n) = 2n + 1 \in \Theta(n)$）
- 以这种方式使用渐近表示法有助于减少公式中的冗余




## 函数的和:
- 如果 \( f_1 \in \Theta(g) \) 且 \( f_2 \in \Theta(g) \)，则 \( f_1 + f_2 \in \Theta(g) \)
- 如果 \( f_1 \in O(g) \) 且 \( f_2 \in O(g) \)，则 \( f_1 + f_2 \in O(g) \)
- 如果 \( f_1 \in \Omega(g) \) 且 \( f_2 \in \Omega(g) \)，则 \( f_1 + f_2 \in \Omega(g) \)

## 常数乘法:
- 对于所有正函数 \( f \) 和所有正常数 \( a \)，\( af \in \Theta(f) \)，\( af \in O(f) \)，且 \( af \in \Omega(f) \)

## 函数的乘积:
- 对于所有正函数 \( f_1, f_2, g_1, g_2 \)，如果 \( f_1 \in \Theta(g_1) \) 且 \( f_2 \in \Theta(g_2) \)，则 \( f_1 f_2 \in \Theta(g_1 g_2) \)
- 对于所有正函数 \( f_1, f_2, g_1, g_2 \)，如果 \( f_1 \in O(g_1) \) 且 \( f_2 \in O(g_2) \)，则 \( f_1 f_2 \in O(g_1 g_2) \)
- 对于所有正函数 \( f_1, f_2, g_1, g_2 \)，如果 \( f_1 \in \Omega(g_1) \) 且 \( f_2 \in \Omega(g_2) \)，则 \( f_1 f_2 \in \Omega(g_1 g_2) \)

## 示例:
- 如果 \( f \in \Theta(n) \)，则 \( nf(n) \in \Theta(n^2) \)
- 如果 \( f \) 和 \( g \) 是 \( \Theta(1) \) 中的正函数，则 \( f + g \in \Theta(1) \)
- $\log_2 n \in \Theta(\log_b n)$ 对所有 $b > 1$ 成立（即，对数的底数不影响渐近分析）

## 渐近复杂度说明
- 解释渐近复杂度分析结果时必须小心
- 渐近复杂度仅考虑问题规模变得 *任意大* 时的算法行为
- 例如：对于规模为 $n < 10^{10}$ 的问题，时间复杂度为 $f(n) = (\frac{1}{10^{10}}) n^2$ 的算法 A 将比时间复杂度为 $g(n) = n$ 的算法 B 耗时更少，尽管 $f(n) = \Theta(n^2)$ 且 $g(n) = \Theta(n)$（即，算法 A 的渐近复杂度大于算法 B）
- 渐近复杂度 *隐藏常数因子*
- 例如：对于规模为 $n$ 的问题，时间复杂度为 $f(n) = n$ 的算法 A 明显优于时间复杂度为 $g(n) = 1000n$ 的算法 B，但 $f$ 和 $g$ 都在 $\Theta(n)$ 中（即，两种算法具有相同的渐近复杂度）
- 渐近复杂度可用于指导，但不应盲目遵循

## 一些常见复杂度

| 名称 | 复杂度 |
| :--- | :--- |
| 常数 | \(O(1)\) |
| 对数 | \(O(\log n)\) |
| 分数幂 | \(O(n^c), c \in (0, 1)\) |
| 线性 | \(O(n)\) |
| 线性对数 | \(O(n \log n)\) |
| 平方 | \(O(n^2)\) |
| 立方 | \(O(n^3)\) |
| 指数 | \(O(a^n)\) |
| 阶乘 | \(O(n!)\) |
| 双指数 | \(O(a^{b^n})\) |

- 上述复杂度按（渐近）增长率递增的顺序列出
- 也就是说，对于足够大的 \(n\)，
\(1 < \log n < \sqrt{n} < n < n \log n < n^2 < n^3 < \dots < 2^n < n! < 2^{2^n}\)

- 递推关系是隐式地用其自身定义序列的方程
- 例如，斐波那契数列 f 是递推关系的解：

```
f(n) = \begin{cases} f(n-1) + f(n-2) & n \ge 2 \\ 1 & n \in \{0, 1\} \end{cases}
```

- 当试图确定采用递归的算法的复杂度时，递推关系经常出现
- 例如，考虑递归斐波那契算法的时间复杂度：

```
1 unsigned long long fibonacci(unsigned int n) {
2   if (n <= 2) {
3     return 1;
4   } else {
5     return fibonacci(n - 1) + fibonacci(n - 2);
6   }
7 }
```

- 上述算法的时间复杂度 T 导致递推关系

```
T(n) = c + T(n - 1) + T(n - 2)
```

## 求解递推关系
- 没有已知的求解递推关系的通用技术
- 求解递推关系在某种程度上是一门艺术
- 线性常系数差分方程可以使用 Z 变换求解
- 主定理可用于求解形式为以下的一些递推关系：
- \( f(n) = g(n) + af(n/b) \)
- Akra-Bazzi 定理可用于求解形式为以下的一些递推关系：
- \( f(n) = g(n) + \sum_{i=0}^{L-1} a_i f(b_i n + h_i(n)) \)
- 需要小心递推关系中出现的非整数序列索引，例如：
- \( T(n) = \sum_{i=0}^{L-1} a_i T(n/b_i) + f(n) \)
- 如果 \( n/b_i\) 不是整数，则前面的公式没有意义
- 在许多情况下，如果忽略此问题，仍可获得正确的渐近界，尽管缺乏正确的证明
- 有许多可用于求解递推关系的软件工具，例如 WolframAlpha 和 PURRS

| 递推关系 | 解 |
|---|---|
| $f(n) = \begin{cases} b + f(n-1) & n \ge 2 \\ a & n = 1 \end{cases}$ | $f(n) = b(n-1) + a \in \Theta(n)$ |
| $f(n) = \begin{cases} bn + f(n-1) & n \ge 2 \\ a & n = 1 \end{cases}$ | $f(n) = \frac{1}{2}bn(n+1) + b - a \in \Theta(n^2)$ |
| $f(n) = \begin{cases} b + f(\lfloor n/2 \rfloor) & n \ge 2 \\ a & n = 1 \end{cases}$ | $f(n) \in \Theta(\log n)$ |
| $f(n) = \begin{cases} b + f(\lceil n/2 \rceil) & n \ge 2 \\ a & n = 1 \end{cases}$ | $f(n) \in \Theta(\log n)$ |
| $f(n) = \begin{cases} b + f(\lfloor n/2 \rfloor) + f(\lceil n/2 \rceil) & n \ge 2 \\ a & n = 1 \end{cases}$ | $f(n) \in \Theta(n)$ |
| $f(n) = \begin{cases} bn + f(\lfloor n/2 \rfloor) + f(\lceil n/2 \rceil) & n \ge 2 \\ a & n = 1 \end{cases}$ | $f(n) \in \Theta(n \log n)$ |
| $f(n) = \begin{cases} c + f(n-1) + f(n-2) & n \ge 3 \\ b & n = 2 \\ a & n = 1 \end{cases}$ | $f \in \Theta(2^n)$ |

考虑将 \( m \times n \) 矩阵乘以 \( n \times p \) 矩阵的算法：

```
template <class T, int m, int n, int p>
void multiply(const T (&a)[m][n], const T (&b)[n][p],
              T (&c)[m][p]) {
    for (int i = 0; i < m; ++i) {
        for (int j = 0; j < p; ++j) {
            T sum = T(0);
            for (int k = 0; k < n; ++k) {
                sum += a[i][k] * b[k][j];
            }
            c[i][j] = sum;
        }
    }
}
```

每行的总时间开销（假设 T 上的基本操作为 \( O(1) \)）：

| 行 | 总时间开销 |
| :--- | :--- |
| 4 | \( c_{4,1}m + c_{4,2} \) |
| 5 | \( m(c_{5,1}p + c_{5,2}) \) |
| 6 | \( mp(c_6) \) |
| 7 | \( mp(c_{7,1}n + c_{7,2}) \) |
| 8 | \( mpn(c_8) \) |
| 10 | \( mp(c_{10}) \) |

渐近时间复杂度为 \( a_1mnp + a_2mp + a_3m + a_4 = \Theta(mnp) \)

再次，考虑将 \( m \times n \) 矩阵乘以 \( n \times p \) 矩阵的算法：

```
template <class T, int m, int n, int p>
void multiply(const T (&a)[m][n], const T (&b)[n][p],
          T (&c)[m][p]) {
    for (int i = 0; i < m; ++i) {
        for (int j = 0; j < p; ++j) {
            T sum = T(0);
            for (int k = 0; k < n; ++k) {
                sum += a[i][k] * b[k][j];
            }
            c[i][j] = sum;
        }
    }
}
```

- a、b 和 c 是引用，每个实际上都会产生指针的内存开销
- m、n 和 p 是常量表达式，不需要存储
- 假设类型 T 的对象需要 \( O(1) \) 空间，a、b、c、i、j、k 和 sum 各需要 \( \Theta(1) \) 空间
- 渐近空间复杂度为 \( \Theta(1) \)

## 考虑计算第 n 个斐波那契数的迭代算法：

```
unsigned long long fibonacci(unsigned int n) {
    unsigned long long a[3] = {1, 1, 1};
    for (int i = 3; i <= n; ++i) {
        a[0] = a[1];
        a[1] = a[2];
        a[2] = a[0] + a[1];
    }
    return a[2];
}
```

## 每行的总时间开销：

| 行 | 总时间开销 |
| :--- | :--- |
| 2 | \(c_1\) |
| 3 | \((n-2)c_{3,1} + c_{3,2}\) |
| 4 | \((n-2)c_4\) |
| 5 | \((n-2)c_5\) |
| 6 | \((n-2)c_6\) |
| 8 | \(c_8\) |

渐近时间复杂度为 \(a_1n + a_2 = \Theta(n)\)

再次，考虑计算第 n 个斐波那契数的迭代算法：

```
unsigned long long fibonacci(unsigned int n) {
    unsigned long long a[3] = {1, 1, 1};
    for (int i = 3; i <= n; ++i) {
        a[0] = a[1];
        a[1] = a[2];
        a[2] = a[0] + a[1];
    }
    return a[2];
}
```

| 变量 | 存储开销 |
|---|---|
| n | c1 |
| a | c2 |
| i | c3 |

渐近空间复杂度为 \(c_1 + c_2 + c_3 = \Theta(1)\)





- 考虑用于计算第 n 个斐波那契数的递归算法：

```
unsigned long long fibonacci(unsigned int n) {
 if (n <= 2) {
 return 1;
 } else {
 return fibonacci(n - 1) + fibonacci(n - 2);
 }
}
```

- 时间开销 T(n) 满足递推关系：

$$T(n) = \begin{cases} T(n-1) + T(n-2) + c_1 & n \ge 3 \\ c_2 & n \in \{1, 2\} \end{cases}$$

- 渐近时间复杂度为 $\Theta(2^n)$

同样，考虑用于计算第 n 个斐波那契数的递归算法：

```
unsigned long long fibonacci(unsigned int n) {
  if (n <= 2) {
    return 1;
  } else {
    return fibonacci(n - 1) + fibonacci(n - 2);
  }
}
```

- 递归期间，函数调用嵌套深度最多为 n - 2 = Θ(n)
- 每次函数调用都会为局部变量 n 产生内存开销
- 每次函数调用还会在栈上为返回地址以及可能保存的其他状态产生空间开销
- 渐近空间复杂度 S 为 S(n) = (n - 2)c1 + c0 = a1n + a0 = Θ(n)

- 可能希望确定通过对任务某部分引入加速所能实现的总体加速比

- 整个任务的总体加速比 $s_o$ 由以下公式给出

$s_o = \frac{1}{(1 - f_e) + \frac{f_e}{s_e}}$

其中 $s_e$ 是从增强中受益的任务部分的加速比，$f_e$ 是该部分任务消耗的时间占比

- 前述结果称为 Amdahl 定律

- 总体加速比受增强可被利用的时间占比限制：

$s_o \le \frac{1}{1 - f_e} \quad \text{and} \quad \lim_{s_e \to \infty} s_o = \frac{1}{1 - f_e}$

- 例如，如果 $f_e = 25\%$ 且 $s_e = 2$，则 $s_o = 1.1429$

### Section 6.2.1

## 参考文献

- 1. WolframAlpha 递推关系求解器，https://www.wolframalpha.com/examples/Recurrences.html.
- 2. 帕尔马大学递推关系求解器 (PURRS)，http://www.cs.unipi.it/purrs.
- 3. T. H. Cormen, C. E. Leiserson, R. L. Rivest, 和 C. Stein. 算法导论. MIT Press, Cambridge, MA, USA, 第 3 版, 2009.
- 4. A. Levitin. 算法设计与分析导论. Pearson, Boston, MA, USA, 第 3 版, 2012.
- 5. J. Erickson. 算法, 2015 年 1 月. 可在线获取 http://www.cs.illinois.edu/~jeffe/teaching/algorithms/.
- 6. M. Akra 和 L. Bazzi. 线性递推方程的求解. 计算优化与应用, 10(2):195–210, 1998 年 5 月.
- 7. M. Drmota 和 W. Szpankowski. 离散分治递推的主定理. 在 ACM-SIAM 离散算法研讨会论文集中, 页 342–361, 2011.
- 8. S. Roura. 分治递推的改进主定理. ACM 通讯, 48(2):170–205, 2001 年 3 月.

## Section 6.3

### 数据结构

### 抽象数据类型 (ADTs)

- 抽象数据类型 (ADT) 是数据类型的模型，其行为从类型用户的角度指定（即，隐藏实现细节）
- ADT 指定：
  - 类型所代表实体的一般性质
  - 类型可以承担的允许状态/值的集合
  - 可以对类型执行的操作集合
  - 操作的任何前置条件或后置条件
- 通常，ADT 还提供复杂度保证（例如，各种操作的时间或空间复杂度保证）
- 例如，（泛型）整数类型是 ADT：
  - 可以承担整数值
  - 提供基本算术运算、关系运算等
  - ADT 未指定用于整数的特定表示
- 与 ADT 相反，具体（即，非抽象）数据类型提供了关于类型如何实现的非常具体的细节

- 容器 ADT（也称为集合 ADT）：存储对象集合，以遵循某些特定访问规则的方式组织
- 容器 ADT 的操作通常包括：
  - clear：从容器中删除所有元素
  - is empty：测试容器是否为空（即，不包含任何元素）
  - size：查询容器中的元素数量
  - insert：在容器中插入元素
  - remove：从容器中删除元素
  - find：如果存在，在容器中定位元素
- 通常，容器 ADT 提供遍历容器中元素的方法（例如，通过迭代器 ADT）
- 如果容器中的元素由键值对组成，其中键用于在容器中查找对应的值，则该容器称为关联容器
- 如果容器中的元素具有明确定义的顺序，则该容器称为有序容器；否则，无序容器
- 如果容器中存储的所有元素都是同一类型，则该容器称为同质容器；否则，异质容器

### 容器 ADT 的实现示例：

- std::array, std::vector, std::list, std::forward_list
- std::set, std::multiset, std::map, std::multimap
- std::unordered_set, std::unordered_multiset,
- std::unordered_map, std::unordered_multimap
- boost::intrusive::slist, boost::intrusive::list

### 容器 ADT 在许多方面可能不同：

- 容器可以存储的元素数量（例如，一个 versus 多个）
- 容器存储的值是否必须唯一
- 关联 versus 非关联
- 有序 versus 无序
- 同质 versus 异质
- 侵入式 versus 非侵入式
- 并发属性（例如，非线程安全，线程安全，无锁）

- 迭代器 ADT 是用于遍历元素集合的 ADT，这些元素通常存储在容器中
- 通常，迭代器 ADT 作为容器 ADT 的一部分提供
- 迭代器 ADT 提供的操作可能包括：
  - 解引用：访问迭代器所指的元素
  - next：转到下一个元素
  - previous：转到上一个元素
  - advance：前进 n 个元素（其中 n 可以为负数以表示向后方向）
- 迭代器指定可以访问元素的顺序；例如：
  - 向前，双向（即，向前和向后），随机访问
- 迭代器可能只允许某些类型的元素访问；例如：
  - 只读 (const)，读写 (non-const)，只写 (output)
  - 每个元素一次解引用或每个元素多次解引用
- 迭代器 ADT 的实现示例：
  - 众多 C++ 标准库容器中的 iterator 和 const_iterator 类型，例如 std::vector 和 std::set

### 容器和迭代器注意事项

- 容器中的元素是否在内存中连续存储？
- 容器的固定存储开销是多少（如果有）？
- 容器的每个元素存储开销是多少（如果有）？
- 容器的大小是否受限（例如，基于固定大小数组的容器）？
- 容器是动态的（即，创建后可以更改）还是静态的？
- 元素是否可以在容器的开头、结尾或任意位置以最坏情况或摊销 O(1) 时间插入？
- 元素是否可以在容器的开头、结尾或任意位置以 O(1) 时间删除？
- 元素是否可以在容器的开头、结尾或任意位置以 O(1) 时间访问？
- 元素是否可以在容器中高效定位（例如，O(log n) 时间或更好）？

- 容器是否可以高效遍历（例如，通过迭代器）？
- 迭代器的存储开销是多少（例如，1 个指针）？
- 迭代器可以按什么顺序访问元素（例如，向前，双向，随机访问）？
- 什么情况下会导致元素引用（例如，指针、引用、迭代器）失效？
- 遍历容器中元素的每个元素和摊销时间开销是多少？

### Section 6.3.1

### 列表、栈和队列

- 列表 ADT 是存储可计数数量的有序值的 ADT，其中相同的值可以出现多次
- 列表 ADT 的操作包括：
  - clear：从列表中删除所有元素
  - is empty：测试列表是否为空
  - size：查询列表中的元素数量
  - insert：在列表中插入元素
  - remove：从列表中删除元素
- 遍历列表中元素的操作（通常通过迭代器 ADT 提供）包括：
  - successor：获取列表中的下一个元素
  - predecessor (可选)：获取列表中的上一个元素
- 列表 ADT 的实现示例：
  - std::vector, std::forward_list, 和 std::list
  - boost::intrusive::slist 和 boost::intrusive::list





## 基于数组的列表

- 可以使用数组表示列表
- 代码示例：

```
template <class T> class Iterator {
  // ...
  T* ptr_; // pointer to referenced element
};

template <class T> class List {
  // ...
  T* start_; // pointer to start of element data
  T* finish_; // pointer to end of element data
  T* end_; // pointer to end of allocated storage
};
```

- 数组容量（即已分配大小）为 end_ - start_
- 数组大小（即元素数量）为 finish_ - start_

## 基于数组的列表：图示

列表
start_
finish_
end_

T 的数组
x0
x1
...
x_{n-1}
x_n
x_{n+1}
...
x_{m-1}

迭代器
ptr_

## 关于基于数组的列表的说明

### 优点：

- 元素在内存中连续存储（对缓存友好）
- 无每个元素的存储开销
- 可在列表末尾以摊销 O(1) 时间插入
- 可在列表末尾以 O(1) 时间删除
- 可在 O(1) 时间访问任意位置的元素
- （随机访问）迭代器的存储开销为一个指针

### 缺点：

- 无法在列表开头或任意位置以 O(1) 时间插入或删除
- 如果数组容量超出，则需要重新分配内存和复制
- 如果数组可以重新分配，末尾插入最多只能保证摊销（而非最坏情况）O(1) 时间
- 如果数组被重新分配，元素引用将失效
- 当仅在列表末尾进行插入和删除且不需要稳定的元素引用时很有用

- 单链表是基于节点的列表实现，其中每个节点跟踪其后继节点（但不跟踪前驱节点）
- 空指针用作哨兵值以表示“无此节点”；例如，空指针用于指示：
  - 列表中最后一个节点没有后继节点
  - 空列表没有头（即第一个）节点
- 对于单链表，插入和删除通常定义为在迭代器指定位置的 *之后* 进行
- 要在列表开头指定插入或删除，需要“before-begin”迭代器

```cpp
// list node
template <class T> struct Node {
    Node* next_; // pointer to next node in list
    T elem_; // element data
};

// list
template <class T> class List {
    // ...
    Node<T>* head_; // pointer to first node in list
    std::size_t size_; // number of elements in list
};

// iterator
template <class T> class Iterator {
    // ...
    Node<T>* node_; // pointer to node with referenced element
    Node<T>** head_;
    // if before begin, pointer to list head pointer
    // otherwise, null
};
```

## 单链表：图示

列表
head_ [ ]
size_ 3

节点
next_ [ ]
elem_ [ ]

节点
next_ [ ]
elem_ [ ]

节点
next_ 0
elem_ [ ]

迭代器
node_ [ ]
head_ [ ]

## 关于单链表的说明

### 优点：

- 可在 O(1) 时间在特定位置 *之后*（而非之前）插入元素
- 可在 O(1) 时间删除列表开头的元素
- 没有像数组那样的容量超出问题
- 相对于双链表，内存成本降低，因为节点不跟踪前驱节点
- 元素引用是稳定的
- 可在 O(1) 时间找到列表中的后继节点

### 缺点：

- 元素数据在内存中不连续
- 有每个元素的存储开销（1个指针用于后继节点）
- 无法在 O(1) 时间在特定位置 *之前* 插入元素
- 无法在 O(1) 时间在任意位置删除元素
- 无法高效地反向遍历列表中的元素
- 无法在 O(1) 时间找到列表中的前驱节点
- （前向）迭代器需要两个指针来维护状态（因为需要“before-begin”迭代器）

通常在插入和删除始终在列表开头进行时很有用

- 带头节点的单链表是基于节点的列表实现，其中每个节点跟踪其后继节点（但不跟踪前驱节点）
- 空指针用作哨兵值以表示“无此节点”；例如，空指针用于指示：
  - 列表中最后一个节点没有后继节点
  - 空列表没有头节点
- 头节点用作列表开始前一个位置（即“before-begin”位置）的占位符

```cpp
// list node base class
struct node_base {
    // ...
    node_base* next_;
};

// list node derived class (with list element)
template <class T> struct node : public node_base {
    T elem_;
};

// list iterator class
template <class T> class slist_iter {
    // ...
    node_base* node_;
};

// list class
template <class T> class list {
    // ...
    node_base node_;
    std::size_t size_;
};
```

## 带头节点的单链表：图示

列表
node_ next_
size_ 3

节点
next_
elem_

节点
next_
elem_

节点
next_ 0
elem_

迭代器
node_

## 关于带头节点的单链表的说明

- 优点和缺点大多与经典单链表相似
- 相对于标准单链表，头节点实际上没有内存开销
- 使用头节点有助于实现更高效的迭代器类型
- 在没有头节点的情况下，需要特殊的 before-begin 迭代器表示
- 这会导致前向迭代器的高效实现出现问题
- 使用头节点避免了这个问题
- （前向）迭代器可以用单个指针作为状态来实现
- 通常，带头节点的单链表用于实现 `std::forward_list`

- 双链表：基于节点的列表实现，其中每个节点同时跟踪其后继节点和前驱节点
- 空指针用作哨兵值以表示“无此节点”；例如，空指针用于指示：
  - 列表中最后一个节点没有后继节点
  - 列表中第一个节点没有前驱节点
  - 空列表没有头节点或尾节点

## 双链表：代码

```
// list node class
template <class T> struct Node {
    Node* next_; // pointer to next node in list
    Node* prev_; // pointer to previous node in list
    T elem_; // element
};

// iterator class
template <class T> class Iterator {
    // ...
    Node<T>* node_; // node of referenced element
    Node<T>** tail_; // pointer to tail pointer of list
};

// list class
template <class T> class List {
    // ...
    Node<T>* head_; // pointer to first node in list
    Node<T>* tail_; // pointer to last node in list
    std::size_t size_; // number of elements in list
};
```

## 双链表：图示

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1501_0.png)

### 优点：

- 元素的稳定引用
- 可在 O(1) 时间在任意位置插入或删除
- 没有像数组那样的容量超出问题
- 可在 O(1) 时间找到后继节点和前驱节点
- 可以高效地正向和反向遍历列表中的元素

### 缺点：

- 元素在内存中不连续存储
- 每个元素的存储开销（2个指针）
- 相对于单链表，每个元素的存储开销更大（1个额外指针用于前驱节点）
- 迭代器的存储开销超过单个指针（即2个指针）

最适用于插入和删除可以在列表中任何位置发生的列表

## 带哨兵节点的双链表

- 列表有一个名为哨兵节点的虚拟节点和零个或多个常规（即非哨兵）节点
- 列表对象本身将哨兵节点作为成员
- 每个常规节点与列表元素关联
- 哨兵节点不与任何列表元素关联
- 每个（常规和哨兵）节点都有指向其后继节点和前驱节点的指针
- 如果列表非空，哨兵节点的后继节点是列表中第一个元素对应的节点；否则，后继节点是哨兵节点本身
- 如果列表非空，哨兵节点的前驱节点是列表中最后一个元素对应的节点；否则，前驱节点是哨兵节点本身
- 因此，哨兵节点和常规节点实际上构成了一个循环的增强列表
- 增强列表永远不会为空，因为它始终包含哨兵节点
- 增强列表没有开头或结尾，因为它是循环的
- 使用哨兵节点消除了插入和删除中的许多特殊情况，从而产生更简单、更高效的代码





```
// list node base class (which does not have element data)
struct Node_base {
    Node_base* next_; // pointer to next node in list
    Node_base* prev_; // pointer to previous node in list
};

// list node (which has element data)
template <class T> struct Node : public Node_base {
    T elem_; // element data
};

// list
template <class T> class List {
    // ...
    Node_base node_; // sentinel node
};

// list iterator
template <class T> class Iterator {
    // ...
    Node_base* node_; // pointer to referenced node
};
```

## 列表

node_
next_ [ ]
prev_ [ ]
size_ [ 3 ]

## 节点

next_ [ ]
prev_ [ ]
-------
elem_ [ ]

## 节点

next_ [ ]
prev_ [ ]
-------
elem_ [ ]

## 节点

next_ [ ]
prev_ [ ]
-------
elem_ [ ]

## 迭代器

node_ [ ]

## 关于带哨兵节点的双向链表的说明

- 优缺点大多与经典双向链表相似
- 与标准双向链表相比，哨兵节点实际上没有内存开销
- 哨兵节点使列表实际上变为循环且始终非空
- 哨兵节点消除了由空列表以及在列表开头和结尾插入和删除引起的特殊情况（简化了代码）
- 使用哨兵节点有助于实现更高效的迭代器类型
- 在没有哨兵节点的情况下，需要使用空指针来指示列表末尾
- 这会导致双向迭代器高效实现出现问题（即，考虑指向列表末尾的迭代器的前驱操作）
- 使用哨兵节点避免了此问题
- （双向）迭代器可以用单个指针作为状态来实现
- 通常，带哨兵节点的双向链表用于实现 std::list

- 栈 ADT 是一种容器抽象数据类型，其中元素只能以后进先出（LIFO）顺序插入或删除
- 只能在栈顶插入和删除元素
- 栈 ADT 提供的操作：
  - clear：从栈中移除所有元素
  - is empty：测试栈是否为空
  - top：访问栈顶元素（不移除）
  - push：将元素添加到栈顶
  - pop：移除栈顶元素
- 栈溢出：在可用空间不足以容纳要添加的元素时尝试执行 push 操作
- 栈下溢：在栈为空时尝试执行 pop 操作
- 栈 ADT 的示例实现：
  - std::stack
  - boost::lockfree::stack

## 栈的数组实现

- 栈可以使用数组高效实现
- 代码示例：

```cpp
template <class T> class Stack {
  // ...
  T* start_; // pointer to start of element storage
  T* end_; // pointer to end of element storage
  T* ptr_; // pointer to next free slot on stack
};
```

- 如果 ptr_ 等于 start_，则栈为空
- 如果 ptr_ 等于 end_，则栈已达到容量
- push 操作将元素存储在 *ptr_ 处，然后递增 ptr_
- pop 操作递减 ptr_
- top 操作提供对 ptr_[-1] 的访问
- 由于可能超过数组容量，无法保证每个 push 操作都采用常数时间；只能期望摊销（而非最坏情况）O(1) 时间
- 内存高效：每个元素的存储开销仅为元素数据本身
- 缓存高效：元素数据在内存中是连续的

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1509_0.png)

### 优点：

- 元素在内存中连续存储
- 没有每个元素的存储开销

### 缺点：

- 如果超过数组容量，必须重新分配并复制
- 如果数组扩容，只能保证 push 操作的摊销（而非最坏情况）O(1) 时间
- 如果数组重新分配，元素引用将失效

- 栈可以使用基于节点的单向链表高效实现

代码示例：

```cpp
// stack node
template <class T> struct Node {
    Node* next_; // pointer to next node in stack
    T elem_; // element data
};
// stack
template <class T> class Stack {
    // ...
    Node<T>* top_; // pointer to node at top of stack
};
```

- 只需要列表是单向链接的（而非双向链接的），因为所有插入和删除都在列表开头（即栈顶）执行

## 基于节点的栈实现：图示

| Stack | | Node | | Node | | Node |
|---|---|---|---|---|---|---|
| top_ | --> | next_ | --> | next_ | --> | next_ 0 |
| size_ 3 | | elem_ | | elem_ | | elem_ |

## 关于基于节点的栈实现的说明

### 优点：

- 不会出现数组情况下的容量超限问题
- 可以在最坏情况下以 O(1) 时间执行 push 操作
- 元素引用是稳定的

### 缺点：

- 元素数据在内存中不连续
- 有每个元素的存储开销（即，1 个用于后继的指针）
- 相对于数组实现，需要更多空间

- 队列 ADT 是一种容器，其中元素只能以先进先出（FIFO）顺序插入和删除
- 元素从队列前端（即头部）移除
- 元素插入到队列后端（即尾部）
- 队列 ADT 的操作包括：
  - clear：从队列中移除所有元素
  - is empty：测试队列是否为空
  - front：访问队列前端元素（不移除）
  - enqueue：将元素插入到队列后端
  - dequeue：从队列前端移除元素
- 队列 ADT 的示例实现：
  - std::queue
  - boost::lockfree::queue
- 双端队列 ADT 与队列 ADT 类似，但允许在前端或后端插入或删除元素

- 有界队列的数组实现

代码示例：

```
// bounded queue
template <class T> class Queue {
   // ...
   T* start_; // start of array for queue elements
   T* end_; // end of array for queue elements
   T* head_; // pointer to element at front of queue
   T* tail_; // pointer to back of queue
   std::size_t size_; // number of entries in queue
};
```

- 数组以循环方式使用
- 如果 size_ 为零，则队列为空
- 如果 size_ 等于 max_size，则队列已满
- 如果队列未满，enqueue 操作将元素放置在 tail_ 处，然后带环绕递增 tail_ 并递增 size_
- 如果队列非空，dequeue 操作带环绕递增 head_ 并递减 size_
- front 操作提供对 *head_ 的访问

## 队列

### T 的数组

start_
end_
head_
tail_
size_ n

x0
x1
...
xn-1

- 虽然只考虑有界大小的队列，但可以通过使用动态可调整大小的数组来扩展到无界情况
- 优点：
  - 元素存储在连续缓冲区中，最多占用内存中的两个连续区域（即，中间可能有空洞的连续区域）
  - 可以在 O(1) 时间内插入和删除
  - 可以在 O(1) 时间内访问前端元素
- 缺点：
  - 队列必须是有界大小
  - 放宽有界大小限制会引发其他问题，与容量超限时数组重新分配相关（例如，最坏情况下的 enqueue 时间不是 O(1)，元素引用不稳定）

- 数组的数组可用于实现（无界）队列

代码示例：

```
// how many Ts held in each block?
template <class T> constexpr std::size_t block_size
= sizeof(T) < 512 ? 512 / sizeof(T) : 1;

template <class T> class Iterator {
// ...
T* cur_; // pointer to referenced element
T* first_; // pointer to first element in block
T* last_; // pointer to end element in block
T** node_; // pointer to current block
};

template <class T> class Queue {
// ...
T** map_; // array of block pointers
std::size_t size_; // size of map array
Iterator start_; // iterator for first element in queue
Iterator finish_; // iterator for end element in queue
};
```





## 队列
map_ [ ]
size_ 6
start_
cur_ [ ]
first_ [ ]
last_ [ ]
block_ [ ]
finish_
cur_ [ ]
first_ [ ]
last_ [ ]
block_ [ ]

## 映射
0
0
...
0

## 块
x0
x1

## 块
x2
x3
x4
x5

## 块
x6
x7

- 优点：
  - 元素永不改变其位置，因此指向元素的指针和引用是稳定的
- 缺点：
  - 虽然每个单独存放元素数据的块是连续的，但块之间不连续
  - 虽然元素因插入和删除而永不重定位，但迭代器可能会失效
- 某些 `std::deque` 实现中使用的类似数据结构

- 基于双向链表的队列实现
- 代码示例：

```
// queue node
template <class T> struct Node {
    Node* next_; // pointer to next entry in queue
    Node* prev_; // pointer to previous entry in queue
    T elem_; // element data
};

template <class T> class Queue {
    // ...
    Node<T>* first_; // first entry in queue
    Node<T>* last_; // last entry in queue
    std::size_t size_; // number of queued elements
};
```

- 入队操作使用链表的插入操作在列表末尾插入元素
- 出队操作使用链表的删除操作从列表头部删除元素
- front 操作提供对列表头部元素的访问

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1522_0.png)

## 基于节点的队列实现备注

- 优点：
  - 入队和出队操作可以在 O(1) 时间内完成
  - 稳定的元素引用
- 缺点：
  - 元素在内存中不是连续存储的

### 第 6.3.2 节

## 多路树和二叉树

## 树

- 树是非线性层次数据类型
- 树由零个或多个节点组成
- 除根节点外，每个节点都有父节点
- 每个节点有零个或多个子节点
- 不包含任何节点的树为空树
- 如果节点 n 是节点 q 的子节点，则称节点 q 为节点 n 的父节点
- 根节点：树中没有父节点的节点
- 如果节点 q 和节点 n 有相同的父节点，则称节点 q 为节点 n 的兄弟节点
- 如果每个节点的子节点具有线性顺序，则称该树为有序树

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1525_0.png)

- A 是根节点
- B 是 A 的子节点
- A 是 B 的父节点
- C 和 D 是 B 的兄弟节点

- 树中长度为 k 的路径是 k + 1 个节点 n0,n1,...,nk 的序列，其中 ni 是 ni+1 的父节点
- 如果节点 q 在从根节点到 n 的路径上，则称节点 q 为节点 n 的祖先
- 如果节点 q 在从 n 到叶子节点的路径上，则称节点 q 是节点 n 的后代
- 每个节点既是自身的祖先，也是自身的后代
- 如果节点 q 是 n 的祖先且与 n 不同，则称节点 q 为 n 的真祖先
- 如果节点 q 是 n 的后代且与 n 不同，则称节点 q 是 n 的真后代

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1526_0.png)

- A, B, F 是长度为 2 的路径
- A 和 B 是 E 的真祖先
- E 和 F 是 B 的真后代
- B 是自身的祖先和后代

## 树术语（续 1）

- 以节点 n 为根的子树是由 n 及其所有后代组成的树（例如，根的子树是整棵树）
- 节点的度是其子节点的数量
- 树的度是树中所有节点的最大度
- 内部节点是至少有一个子节点的节点
- 外部节点（也称为叶子节点）是没有任何子节点的节点

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1527_0.png)

- 由节点 B、E 和 F 组成的树是与节点 B 关联的子树
- 节点 B 的度是 2
- 树的度是 3
- A、B 和 D 是内部节点
- C、E、F、G 和 H 是叶子节点

## 树术语（续 2）

- 节点的深度（也称为层级）是从根到节点的路径长度（或等价地，节点的真祖先数量）（例如，根节点的深度为零）

- 树的第 d 层是树中深度为 d 的所有节点

- 节点的高度是从节点到任意叶子节点的最长路径长度（例如，叶子节点的高度为零）

- 树的高度是树中所有节点的最大高度（即根节点的高度），如果树非空；否则定义为 – 1

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1528_0.png)

- 节点 C 和 E 的深度分别为 1 和 2
- 节点 B、C 和 D 在第 1 层
- 节点 D 的高度是 1
- 树的高度是 2

- 节点 n 的权重是 n 所拥有的后代叶子节点的数量

- 树的权重是树中叶子节点的数量（即根节点的权重）

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1529_0.png)

- 节点 B 和 C 的权重分别为 2 和 0

- 树的权重是 5

## 树遍历

- 前序遍历：在访问其后代之前访问节点（即，先父后子）
- 后序遍历：在访问其后代之后访问节点（即，先子后父）
- 前序遍历可用于，例如，打印分层文档，其中节点对应文档中的章节
- 后序遍历可用于，例如，计算目录及其子目录中文件占用的空间

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1530_0.png)

- 前序遍历访问节点的顺序为：A, B, E, F, C, D, G, H
- 后序遍历访问节点的顺序为：E, F, B, C, G, H, D, A

## 树的应用

- 在分层文件系统中表示目录树
  - 每个内部节点对应目录
  - 每个叶子节点对应文件（或空目录）

- 表示算术表达式
  - 每个内部节点对应运算符
  - 每个叶子节点对应操作数

- 表示决策过程
  - 每个内部节点对应具有是/否答案的问题
  - 每个叶子节点对应决策过程的最终结果

- 在集合中搜索元素
  - 节点对应集合中的元素
  - 节点根据元素键定位在树中

- 树 ADT 提供了树数据类型的抽象

- 树 ADT 提供的操作包括：

- clear：从树中删除所有节点

- size：获取树中节点的数量

- is empty：测试树是否为空（即，不包含任何节点）

- root：获取树的根节点

- parent：获取节点的父节点（该节点不是根节点）

- children：获取节点的子节点

- is internal：测试节点是否为内部节点

- is external：测试节点是否为外部节点

- is root：测试节点是否为根节点

- replace：替换节点中的元素

- 可能提供用于遍历树的迭代器 ADT

- 通常，树 ADT 本身并不特别有用

- 相反，树 ADT 通常用于构建其他更特定于任务的 ADT（例如，集合 ADT、多重集 ADT 等）

- 基于节点的树实现
- 每个节点都有指向第一个子节点和下一个兄弟节点的指针
- 后续子节点可以通过从第一个子节点沿着兄弟指针访问
- 允许节点数据结构的大小保持常量（即，与最大子节点数量无关）
- 代码示例：

```
template <class T> struct Node {
    Node* parent_; // pointer to parent
    Node* child_; // pointer to first child
    Node *sibling_; // pointer to next sibling
    T elem_;
};

template <class T> class Tree {
    // ...
    Node<T>* root_; // pointer to root node
    std::size_t size_; // number of nodes in tree
};
```

**树**
root_ [ ]
size_ 6

**节点**
parent_ 0
child_
sibling_ 0
elem_

**节点**
parent_ [ ]
child_ 0
sibling_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
child_
sibling_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
child_ 0
sibling_ 0
elem_ [ ]

**节点**
parent_ [ ]
child_ 0
sibling_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
child_ 0
sibling_ 0
elem_ [ ]



## 二叉树

- 每个内部节点最多有两个子节点
- 每个节点（根节点除外）被标记为左子节点或右子节点
- 左子树是以左子节点为根的树
- 右子树是以右子节点为根的树

### 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1535_0.png)

- 根节点是 A
- A 的左子节点是 B
- A 的右子节点是 C
- A 的左子树是由节点 B、D 和 E 组成的树
- A 的右子树是由节点 C 和 F 组成的树

- 如果每个内部节点恰好有两个子节点（这导致所有叶节点位于同一层），则二叉树被称为完美（或满）二叉树
- 如果二叉树除了可能的最深层级外都是完美的，且最深层级必须从左到右填充，则称为完全二叉树
- 完美二叉树意味着完全二叉树

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1536_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1536_1.png)

- 如果所有叶节点具有相同深度，则二叉树被称为完全平衡
- 如果对于任意两个叶节点，它们深度之差最多为一，则二叉树被称为严格平衡
- 如果每个（内部）节点的左子树和右子树高度之差最多为一，则二叉树被称为高度平衡
- 完全平衡意味着严格平衡（但逆命题不成立）
- 严格平衡意味着高度平衡（但逆命题不成立）

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1537_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1537_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1537_2.png)

## 二叉树遍历

- 前序遍历：访问节点，然后左子树，然后右子树
- 后序遍历：访问左子树，然后右子树，然后节点
- 层序遍历：从上到下，在每一层内从左到右访问节点
- 二叉树的另一种遍历顺序：中序
- 中序遍历：访问左子树，然后节点，然后右子树

- 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1538_0.png)

- 前序遍历顺序：A, B, D, E, C, F
- 后序遍历顺序：D, E, B, F, C, A
- 中序遍历顺序：D, B, E, A, C, F
- 层序遍历顺序：A, B, C, D, E, F

二叉树 ADT 提供了二叉树的抽象

二叉树 ADT 提供的、与通用（即 m-ary）树 ADT 共同的操作包括：

- create：创建空树
- root：获取根节点
- parent：获取节点的父节点
- is internal：测试节点是否为内部节点（即非叶节点）
- is external：测试节点是否为外部节点（即叶节点）
- is root：测试节点是否为树的根节点
- is empty：测试二叉树是否为空（即不包含任何节点）
- size：获取树中节点的数量
- clear：从树中移除所有节点
- replace：替换节点中的元素
- add root：添加根节点（到空树中）

- 二叉树 ADT 提供的其他操作包括：
  - left child：获取节点的左子节点
  - right child：获取节点的右子节点
  - has left child：测试节点是否有左子节点
  - has right child：测试节点是否有右子节点
  - insert left：将节点插入为节点的左子节点（该节点必须是叶节点）
  - insert right：将节点插入为节点的右子节点（该节点必须是叶节点）
  - remove：移除节点（该节点必须是叶节点）

- 可能提供用于遍历树的迭代器 ADT

基于节点的二叉树实现

节点数据结构和树数据结构

空指针用作哨兵，以指示“无此类节点”（例如，叶节点的子节点、根节点的父节点等）

代码示例：

```
template <class T> struct Node {
    Node* parent_; // pointer to parent
    Node* left_; // pointer to left child
    Node* right_; // pointer to right child
    T elem_; // element data
};

template <class T> class Tree {
    // ...
    Node<T>* root_; // pointer to root node
    std::size_t size_; // number of nodes in tree
};
```

对于非完全二叉树，优先采用基于节点的实现

在实际中，当必须提供迭代器功能时，通常优先使用哨兵节点

**树**
root_ [ ]
size_ [ 5 ]

**节点**
parent_ [ 0 ]
left_ [ ]
right_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
left_ [ ]
right_ [ ]
elem_ [ ]

**节点**
parent_ [ ]
left_ [ 0 ]
right_ [ 0 ]
elem_ [ ]

**节点**
parent_ [ ]
left_ [ 0 ]
right_ [ 0 ]
elem_ [ ]

**节点**
parent_ [ ]
left_ [ 0 ]
right_ [ 0 ]
elem_ [ ]

## 关于基于节点的二叉树的说明

- 优点：
  - 可以处理非完全二叉树的情况，而不会造成严重的内存低效
  - 可以提供稳定的元素引用

- 缺点：
  - 每个元素有存储开销（3 个指针：1 个用于父节点，1 个用于第一个子节点，1 个用于第二个子节点或下一个兄弟节点）
  - 元素数据不连续

## 基于数组的二叉树

- 完全二叉树可以使用数组实现
- 数组中的位置决定树中的位置
- 设 index(n) 表示节点 n 的索引
- 设 parent(n)、left(n) 和 right(n) 分别表示节点 n 的父节点、左子节点和右子节点
- 根节点的索引为 0；并且

index(left(n)) = 2index(n) + 1
index(right(n)) = 2index(n) + 2
index(parent(n)) = ⌊(index(n) − 1)/2⌋

- 代码示例：

```
template <class T> class Tree {
  // ...
  T* start_; // start of element data
  T* end_; // end of element data
  std::size_t size_; // allocated size of data
};
```

带有相应数组索引标签的完全二叉树示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1545_0.png)

## 关于基于数组的二叉树的说明

### 优点：

- 内存高效：无每个元素的存储开销（即，无表示树中节点连接性的内存成本）
- 缓存高效：元素数据在内存中连续存储

### 缺点：

- 只能处理完全二叉树
- 虽然可以将此方法推广以处理非完全二叉树，但在内存使用方面会极其低效
- 如果数组容量超出，需要昂贵的重新分配和复制
- 如果发生数组重新分配，无法提供对元素的稳定引用

对于完全二叉树，应优先采用数组实现（除非无法保证稳定元素引用是个问题）

## 二叉搜索树

- 如果对于每个带有键 k 的节点 n，以下条件成立，则二叉树被认为具有二叉搜索树属性：
  - n 左子树中的每个键都小于或等于 k；并且
  - n 右子树中的每个键都大于或等于 k

- 对于高度为 h 的树，可以在 O(h) 时间内查找元素

- 二叉搜索树示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1547_0.png)

- 如果对于树中的每个节点 n，以下条件成立，则树被认为具有堆属性：
  - n 的键大于或等于 n 的每个后代的键

- 堆是满足堆属性的树

- 插入或移除节点可以在 O(logn) 时间内完成而不破坏堆属性（但可能需要重新排列一些节点）

- 堆示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1548_0.png)

### 第 6.3.3 节

## 哈希表

## 哈希表的基本原理

- 与在搜索树中导航并将搜索键与元素键进行比较不同，哈希试图根据键直接在表中引用元素
- 实际上，哈希将键转换为表中的地址
- 哈希表提供的基本操作：
- insert：向哈希表添加元素
- remove：从哈希表移除元素
- find：根据键在哈希表中搜索元素
- 希望上述操作平均耗时 O(1)
- 表中元素的顺序不重要
- 大小为 m 的哈希表由 m 个槽（也称为桶）组成，编号从 0 到 m - 1（包含）
- 存储在哈希表中的每个元素都有键，并可能带有一些关联值
- 每个槽可以为空或包含元素数据
- 存储元素的槽通过对键应用哈希函数来确定
- 负载因子是哈希表中元素数量与哈希表大小的比率
- 当两个不同的键映射到哈希表中的同一索引时，据说发生碰撞
- 通常，将表大小选择为质数有助于确保元素在槽中分布更均匀





- 10位员工编号的集合
- 员工编号为键
- 哈希函数得出员工编号的最后四位数字

| Index | Slot |
| :--- | :--- |
| 0000 | |
| 0001 | 0019910001 |
| 0002 | 5919870002 |
| 0003 | |
| ... | ... |
| 9997 | 1212009997 |
| 9998 | |
| 9999 | 1122339999 |

## 哈希函数

- 哈希函数：将给定类型的键 k 映射到 {0, 1, ..., m - 1} 中的整数
- 哈希函数通常指定为两个函数的复合：
  - 1 哈希码映射
  - 2 压缩映射
- 哈希码映射：将键映射到整数
- 压缩映射：将整数映射到 {0, 1, ..., m - 1} 中的整数
- 先对键 k 应用哈希码映射 h1，再对结果应用压缩映射 h2，从而得到哈希函数 h(k) = h2(h1(k))
- 哈希函数通常是多对一映射（因此可能导致冲突）
- 哈希函数的目标是将键均匀分布到 {0, 1, ..., m - 1} 的元素中，从而降低冲突的可能性
- 哈希函数应计算迅速

### 关于哈希码映射的说明

- 可采用多种策略生成哈希码映射
- 整型转换：
  - 将键的位重新解释为整数
- 分量求和：
  - 将键分割为固定大小的整数
  - 然后，对这些整数求和，忽略溢出
- 多项式累积：
  - 将键的位分割为固定长度的分量序列
    $a_0, a_1, \dots, a_{n-1}$
  - 然后，对某个固定值的 $z$ 计算多项式 $p(z) = \sum_{i=0}^{n-1} a_i z^i$ 的值，忽略溢出

- 可采用多种策略生成压缩映射
- 令 m 表示哈希表的大小
- m 通常选为素数，以便更好地将键分布到哈希值上
- 除法：
  - $h_2(i) = i \mod m$
- 乘、加、除：
  - $h_2(i) = (ai + b) \mod m$，其中 $a$ 和 $b$ 为非负整数且 $a \mod m \neq 0$

- 链地址法，也称为闭址法
- 采用链地址法时，通过允许多个元素放置在同一槽中来处理冲突
- 槽中的元素存储在链表中
- 简单均匀哈希：键等可能地哈希到任何一个槽中
- 对于装填因子 $\alpha$，在简单均匀哈希假设下，成功和不成功的查找平均耗时为 $\Theta(1 + \alpha)$
- 如果不允许插入哈希表中已存在的元素，插入操作的最坏情况耗时为 $O(1)$
- 删除元素的最坏情况耗时为 $O(1)$
- 平均情况下可在 $O(1)$ 时间内支持插入、删除和查找（在简单均匀哈希假设下）
- 哈希表不会填满，因为每个槽可能容纳任意数量的元素

- 采用开放寻址法时，表中每个槽只允许存储一个元素，因此发生冲突时必须为元素选择备用槽
- 插入（或查找）给定键的元素时需按顺序考虑的索引序列称为探测序列
- 在探测序列的每个位置检查表，直到找到元素的槽（例如，插入时的空槽）
- 对于每个可能的键 k，探测序列应为 {0, 1, ..., m - 1} 的排列，以便所有槽都可到达
- 探测序列有多种可能的选择（例如，线性、二次、双哈希和随机哈希）
- 装填因子 α 必须满足 α ≤ 1（因为每个槽只存储一个元素）
- 均匀哈希：每个键的探测序列等可能是 {0, 1, ..., m - 1} 的 m! 个排列中的任意一个
- 在均匀哈希假设下，不成功查找的探测次数最多为 1/(1-α)

## 线性探测

- 采用线性探测时，探测序列从键的哈希值开始，然后按需要顺序进行，到达表尾时绕回表头
- 键 k 的探测序列中第 i 个值由 \( h(k,i) = (h'(k) + i) \mod m \) 给出，其中 \( h' \) 为哈希函数
- 存在一次聚集问题，即冲突元素聚集在一起，导致后续冲突产生更长的探测序列
- 插入或不成功查找的预期探测次数为 \( \frac{1}{2} \left( 1 + \frac{1}{(1-\alpha)^2} \right) \)
- 成功查找的预期探测次数为 \( \frac{1}{2} \left( 1 + \frac{1}{1-\alpha} \right) \)

- 整数键；哈希函数 h(k) = k mod 13
- 按顺序插入 18、15、23、31、44 和 9：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | 18 | | | | | | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | | | | | | | |

| k | h(k) |
|---|---|
| 18 | 5 |
| 15 | 2 |
| 23 | 10 |
| 31 | 5 |
| 44 | 5 |
| 9 | 9 |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | | | | | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | 31 | | | | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | 31 | 44 | | | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | 31 | 44 | | 9 | 23 | | |

## 二次探测

- 采用二次探测时，探测之间的距离由二次多项式决定
- 键 k 的探测序列中第 i 个值由 \(h(k,i) = (h'(k) + c_1i + c_2i^2) \mod m\) 给出，其中 \(h'\) 为哈希函数，\(c_1\) 和 \(c_2\) 为非负整数常数
- 必须仔细选择 \(c_1\)、\(c_2\) 和 \(m\)，以保证插入成功
- 最常见的是 \(c_1 = 0\)、\(c_2 = 1\) 且 \(m\) 为素数
- 必须确保装填因子 \(\alpha \le \frac{1}{2}\)，以保证插入成功
- 消除了一次聚集，但存在二次聚集问题

- 整数键；哈希函数 \( h(k) = k \mod 13 \)；\( c_1 = 0 \) 和 \( c_2 = 1 \)
- 按顺序插入 18、15、23、31、44 和 9：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | 18 | | | | | | | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | 18 | | | | | | | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | 18 | | | | | | 23 | | |

| k | h(k) |
|---|---|
| 18 | 5 |
| 15 | 2 |
| 23 | 10 |
| 31 | 5 |
| 44 | 5 |
| 9 | 9 |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | 18 | 31 | | | | | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | 18 | 31 | | | | 44 | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | | 15 | | 18 | 31 | | | | 44 | 23 | | |

- 采用双哈希时，连续探测之间的距离由次要哈希函数决定
- 键 k 的探测序列中第 i 个值由 h(k,i) = (h1(k) + i h2(k)) mod m 给出，其中 h1 为（主）哈希函数，h2 为次要哈希函数
- h2 永远不能为零
- h2 必须与 m 互质，才能搜索整个哈希表
- 例如，可以令 m 为素数，并使 h2 始终产生小于 m 的严格正整数

### 双哈希示例

整数键；哈希函数 \( h(k) = k \mod 13 \)；次要哈希函数 \( d(k) = 7 - k \mod 7 \)

按顺序插入 18、15、23、31、44 和 9：

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | 18 | | | | | | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | | | | | | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | | | | | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | | | | 31 | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | 15 | | | 18 | | | 44 | 31 | 23 | | |

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 9 | 15 | | | 18 | | | 44 | 31 | 23 | | |

| k | h(k) | d(k) |
|---|---|---|
| 18 | 5 | 3 |
| 15 | 2 | 6 |
| 23 | 10 | 5 |
| 31 | 5 | 4 |
| 44 | 5 | 5 |
| 9 | 9 | 5 |




- 使用随机哈希时，探测序列由以键为种子的伪随机数生成器的输出生成
- 随机数生成代价相对较高
- 在实践中，双重哈希通常效果相当

使用开放寻址时，元素删除可能会出现问题；在之前的线性探测示例中，考虑删除键为 31 的元素，随后搜索键为 44 的元素

最简单的解决方案是区分一直为空的槽和已删除元素的槽

执行搜索：

探测直到：

- 找到查询键的元素；或
- 找到空槽；或
- 所有槽都已无果探测

插入元素（假设表中不存在）：

检查探测序列中的连续槽，直到

- 找到空槽或“已删除”槽
- 如果所有槽都已无果探测，报错
- 将元素存储在找到的槽中

删除元素：

- 删除元素，并用特殊的“已删除”标记标记已占用的槽

## 重哈希

- 如果继续向哈希表添加元素，最终表的大小将需要增加，因为负载因子变得过大（为了良好性能或正确行为）
- **rehashing**：使用不同数量的槽重建哈希表
- rehashing 的负载因子 α 典型阈值：
    - 链式地址为 1
    - 开放寻址为 1/2

## 哈希表的一些应用

- 字典搜索（例如，拼写检查器、自然语言理解）
- 按名称访问树或图节点（例如，地理地图上的城市名称）
- 编译器中的符号表
- 某些游戏中使用的置换表（例如，国际象棋）

### 第 6.3.4 节

### 集合、多重集、映射和多重映射

set ADT 是存储唯一值集合的容器

set 可以是有序的（即，元素具有明确定义的顺序）或无序的

set ADT 提供的操作包括：

- clear：从 set 中删除所有元素
- is empty：测试 set 是否为空
- size：查询 set 的基数（即，set 中元素的数量）
- insert：向 set 插入值
- remove：从 set 删除值
- find：如果存在，在 set 中定位值（即，用于测试 set 成员资格）

multiset ADT 与 set ADT 类似，但允许重复值

set/multiset ADT 的示例实现：

- std::set 和 std::multiset
- std::unordered_set 和 std::unordered_multiset
- boost::intrusive::unordered_set 和 boost::intrusive::unordered_multiset
- boost::intrusive::set 和 boost::intrusive::multiset

### 映射和多重映射 ADT

map（或关联数组）ADT 是存储键值对的容器，每个对包含一个键和一个值，其中键是唯一的

map 中的每个元素由键和值组成

map ADT 提供的操作包括：

- clear：从 map 中删除所有元素
- is empty：测试 map 是否为空
- size：查询 map 中元素的数量
- insert：向 map 插入元素
- remove：从 map 删除元素
- find：如果存在，根据其键在 map 中定位元素

multimap ADT 与 map ADT 类似，但取消了键必须唯一的限制

map/multimap ADT 的示例实现：

- std::map 和 std::multimap
- std::unordered_map 和 std::unordered_multimap
- boost::intrusive::set 和 boost::intrusive::multiset

有序 set、multiset、map 和 multimap 通常使用平衡二叉搜索树实现 [链接：二叉搜索树]

无序 set、multiset、map 和 multimap 通常使用哈希表实现

## 红黑树

- 红黑树最初由 Bayer (1972) 提出
- 红黑树是近似高度平衡的二叉搜索树
- 每个节点需要一个额外字段，即颜色（红色或黑色）
- 具有以下不变性的二叉搜索树：
    - 每个节点要么是红色，要么是黑色
    - 根节点是黑色
    - 如果节点是红色，则其两个子节点都是黑色
    - 从给定节点到其任何后代 nil 节点（即，空指针）的每条路径包含相同数量的黑色节点
- 不变性保证近似高度平衡
- 从根到最远叶子的路径长度不超过从根到最近叶子路径长度的两倍
- 具有 n 个节点的树的高度 h 满足 h ≤ 2 log₂(n + 1)
- 不变性通过旋转和颜色翻转操作维护
- 相对于经典二叉树，内存成本仅为每个节点 1 个额外位（用于颜色）

- 某些 C++ 标准库实现为提供二叉搜索树功能的类型使用红黑树（例如，std::set 和 std::map）
- 红黑树的示例实现：
    - boost::intrusive::rbtree, boost::intrusive::set, 和 boost::intrusive::multiset
- 红黑树示例（红色节点显示为灰色）：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1573_0.png)

- AVL 树最初由 Adelson-Velsky 和 Landis (1962) 提出
- AVL 树是高度平衡的二叉搜索树
- 节点 n 的平衡因子 b 定义为 b = r - ℓ，其中 ℓ 和 r 分别是 n 的左子树和右子树的高度
- AVL 树是二叉搜索树，使得对于每个节点 n，n 的平衡因子 b 满足 b ∈ {-1, 0, 1}（即，树中每个节点的左子树和右子树高度最多相差一）
- 需要在每个节点中存储平衡因子
- AVL 树比红黑树更严格地平衡
- 具有 n 个节点的树的高度 h 满足
  $$
  h \le c \log_2(n + d) + b \approx 1.440 \log_2(n + 1.065) - 0.328,
  $$
  其中 $c = \frac{1}{\log_2 \phi}$，$b = \frac{c}{2} \log_2 5 - 2$，$d = 1 + \frac{1}{\phi^4 \sqrt{5}}$，且 $\phi = \frac{1+\sqrt{5}}{2}$
- 相对于经典二叉树，内存成本为每个节点 2 位（用于平衡因子）
- 通过旋转操作实现重新平衡

- 由于 AVL 树比红黑树更严格地平衡，AVL 树中的搜索操作通常更快
- AVL 树中的插入和删除操作通常比红黑树慢，因为需要更多工作来进行树重新平衡
- AVL 树的示例实现：
    - boost::intrusive::avltree, boost::intrusive::avl_set, 和 boost::intrusive::avl_multiset
- AVL 树示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1575_0.png)

- treap 是二叉搜索树和堆的组合
- 每个节点都有键和优先级
- 节点按键排列形成二叉搜索树
- 节点也按优先级排列形成堆
- 如果优先级随机选择，树将以高概率保持良好平衡
- treap 提供平衡搜索树的优点，但重新平衡（由堆属性驱动）比某些其他类型的平衡搜索树更简单
- treap 的示例实现：
    - boost::intrusive::treap, boost::intrusive::treap_set, 和 boost::intrusive::treap_multiset

- splay 树是自调整二叉搜索树，具有更频繁访问的元素搜索可以更快执行的特性
- splay 树将最近访问的元素保持在更靠近根的位置
- 缓存效果的代价是每次搜索都需要进行树重新平衡
- splay 树的显著缺点是树的高度可能变为元素数量的线性
- 在最坏情况下，插入、删除和搜索操作需要摊还 O(log n) 时间
- splay 树的示例实现：
    - `boost::intrusive::splay_tree`, `boost::intrusive::splay_set`, 和 `boost::intrusive::splay_multiset`

- scapegoat 树是自平衡二叉搜索树
- 提供最坏情况 O(log n) 搜索时间
- 提供摊还 O(log n) 时间的插入和删除
- 与其他提供最坏情况 O(log n) 搜索时间的自平衡二叉搜索树不同，scapegoat 树相比常规二叉搜索树没有*每个节点额外开销*
- 重新平衡可能代价非常高，尽管仅偶尔发生
- 因此，插入和删除操作的最坏情况时间为 O(n)
- scapegoat 树的示例实现：
    - boost::intrusive::sgtree, boost::intrusive::sg_set, 和 boost::intrusive::sg_multiset




### Section 6.3.5

### 优先队列

- 优先队列 ADT 是与队列类似的 ADT，区别在于队列中的每个元素也有对应的优先级
- 队列头部的元素始终是优先级最高的元素
- 优先队列 ADT 提供的操作包括：
  - front：访问队列头部的元素（即优先级最高的元素）
  - insert：将带有指定优先级的元素插入队列
  - remove：从队列头部移除元素（即优先级最高的元素）
  - 更新优先级（可选）：更新队列中元素的优先级

- 如果优先队列具有稳定性属性，则优先级相等的元素将按照 FIFO 顺序移除

- 优先队列 ADT 的实现示例：
  - std::priority_queue，
  - boost::heap::priority_queue 和 boost::heap::fibonacci_heap

### 关于优先队列实现的说明

- 优先队列通常使用堆实现 [链接：堆]
- 堆始终可以构建为完全树
- 因此，可以合理地选择使用基于数组或基于节点的树来实现优先队列
- 在实践中，稳定性通常通过用整数序列号增强优先级来确保，该序列号在每次插入时递增
- 基于数组的实现更节省内存，但不提供稳定的元素引用（如果底层数组可能被重新分配）
- 基于节点的实现可以提供稳定的元素引用

### Section 6.3.6

### 图

- 图是离散数学中的概念
- 节点和边的集合
- 节点可以通过边连接
- 有向图：边是有向的（即，具有方向）
- 无向图：边是无向的
- 图的示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1583_0.png)

### 图的邻接矩阵实现

- n 个节点的邻接（即连通性）可以使用称为邻接矩阵的 n x n 二进制矩阵表示
- 如果图中存在从节点 i 到节点 j 的边，则邻接矩阵的第 (i, j) 个元素为 1，否则为 0
- 如果图是无向图，则邻接矩阵是对称的，只需存储矩阵的下三角部分
- 如果图是有向图，则邻接矩阵不一定是对称的，必须存储整个矩阵
- 可以在 O(1) 时间内测试两个节点的邻接性（这需要检查矩阵中的元素）
- 识别给定节点的所有邻居需要 O(n) 时间
- 遍历所有边很慢
- 邻接矩阵的存储开销是 Θ(n^2)
- 如果图中有大量边，较高的存储开销更容易证明是合理的

### 图的邻接表实现

- v 个节点的邻接（即连通性）可以使用 v 个链表表示
- 第 i 个链表包含节点 j，当且仅当图中存在从节点 i 到节点 j 的边
- 可以在最坏情况下 O(d) 时间内测试两个节点的邻接性（这需要遍历链表），其中 d 是图中节点的最大度
- 识别给定节点的所有邻居非常便宜
- 邻接表的存储开销是 O(v + e)，其中 v 和 e 分别是节点数和边数

### Section 6.3.7

### 侵入式容器

- 如果容器需要其打算存储的元素提供帮助才能存储它们，则该容器被称为侵入式
- 侵入式容器直接将用户的对象放入容器中（而不是用户对象的副本）
- 向容器用户暴露节点指针，这允许某些操作更高效地执行
- 侵入式容器不拥有其存储的元素
- 存储对象的生命周期不由容器绑定或管理（即，存储对象的生命周期由用户管理）
- 可以同时将元素存储在多个侵入式容器中（这与非侵入式容器不可能）
- 容器代码与使用容器的代码之间有更多的耦合

### 非侵入式容器的缺点

- 对象只能属于一个容器
- 非侵入式容器中只存储对象的副本
- 创建值的副本可能成为瓶颈（由于内存分配和复制）
- 不可复制和不可移动的对象不能存储在非侵入式容器中（除非对象可以直接在容器内构造，并且保证随后不会被复制/移动）
- 不能在非侵入式容器中存储派生对象并保留原始类型（即，将派生对象复制到容器中会导致对象切片）

### 侵入式容器的优点

- 同一对象可以同时放置在多个侵入式容器中
- 侵入式容器不会调用内存管理操作，因为它们不拥有存储的元素
- 侵入式容器中插入和移除元素的复杂性更具可预测性，因为不涉及内存分配
- 侵入式容器往往允许更强的复杂性保证（因为不执行内存分配或复制）
- 侵入式容器提供更好的异常安全保证（因为不需要复制元素来放入容器）
- 对于侵入式容器，从元素的指针或引用计算迭代器是 O(1) 时间操作，这对于非侵入式容器通常不成立（例如，对于非侵入式链表，此操作需要 O(n) 时间）

### 侵入式容器的缺点

- 为了将类型与侵入式容器一起使用，必须更改类型的定义
- 存储在侵入式容器中的每种类型都需要额外内存来保存容器的信息
- 侵入式容器不可避免地向用户暴露容器的一些实现细节
- 由于暴露了一些实现细节，更容易破坏容器的不变式；例如：
  - 更改映射中元素的键
  - 损坏用于在容器中链接节点的指针
- 用户必须承担内存管理的责任（因为容器不承担）
- 用户必须独立于容器本身的生命周期管理放入容器中的对象的生命周期，这可能容易出错：
  - 在销毁对象之前销毁容器时，必须小心避免资源泄漏
  - 在容器中销毁对象，可能会造成灾难性后果，因为容器使用对象的一部分来实现容器
- 侵入式容器通常不可复制或移动，因为此类容器不直接执行内存分配
- 分析使用侵入式容器的程序的线程安全性通常更加困难，因为容器内容可以在不经过容器接口的情况下被修改

### 侵入式双向链表

- 基于节点的列表实现，其中每个节点跟踪其后继和前驱
- 值类型（存储用户数据）和节点类型（用于维护列表）是 *相同的*
- 空指针用作哨兵值，以指示“不存在这样的节点”（例如，没有后继/前驱节点或没有头/尾节点）
- 为了使类型 T 的元素可以与容器一起使用，T 必须将特殊类型作为数据成员（该成员封装链表的下一个/前一个指针）
- 使用成员指针来识别保存列表节点状态的成员 [链接：指向成员的指针]





# 侵入式双向链表：代码

```
1 // type encapsulating links for list (i.e., part of list node)
2 template <class T> struct list_hook {
3 // ...
4 T* next_; // pointer to next node in list
5 T* prev_; // pointer to previous node in list
6 };
7
8 // iterator class (C determines if const_iterator)
9 template <class T, list_hook<T> T::* P, bool C> class list_iterator {
10 // ...
11 // node_ptr is either T* or const T* depending on C
12 node_ptr node_; // pointer to node of referenced element
13 node_ptr const* tail_; // pointer to list tail node pointer
14 };
15
16 template <class T, list_hook<T> T::* P> class list {
17 // ...
18 T* head_; // pointer to first node in list
19 T* tail_; // pointer to last node in list
20 std::size_t size_; // number of elements in list
21 };
```

```
// list node with user data
struct Widget {
  // ...
  list_hook<Widget> hook; // public
  // ...
};
// type for list of Widget objects
using Widget_list = list<Widget, &Widget::hook>;
```

### 列表
head_
tail_
size_ 3

### 小部件
hook
next_
prev_ 0

### 小部件
hook
next_
prev_

### 小部件
hook
next_ 0
prev_

### 迭代器
node_
tail_

# 关于侵入式双向链表的说明

- 节点指针和值指针等效（即，指向下一个和前一个节点的指针类型为 T*）

- 迭代器的存储开销为两个指针（但一个指针会更理想）

- 迭代器状态需要指向列表尾指针的指针，以便处理尾迭代器递减的情况（该迭代器具有空节点指针）

- 实现不需要任何不可移植的结构

- 带有哨兵节点的侵入式双向链表是带有作为哨兵的哑节点的循环双向链表（而非使用空指针）

- 值类型（存储用户数据）和节点类型（用于维护列表）是不同的

- 特别是，值类型将节点类型作为数据成员包含

- 实际上，哨兵节点使列表变为循环列表

- 为了使类型 T 的元素可与容器一起使用，T 必须将特殊类型作为数据成员包含（该类型封装了用于链表的 next/previous 指针）

```
1 // list node class
2 struct list_hook {
3 // ...
4 list_hook* next_; // pointer to next node in list
5 list_hook* prev_; // pointer to previous node in list
6 };
7
8 // list traits class (no data members)
9 template <class T, list_hook<T> T::* P> class list_traits {
10 // functions for mapping between object and node pointers
11 };
12
13 // list iterator class (C determines if const_iterator)
14 template <class T, list_hook<T> T::* P, bool C> class list_iterator :
15 list_traits<T, P>{
16 // ...
17 list_hook* node_; // pointer to node of referenced element
18 };
19
20 // list
21 template <class T, list_hook<T> T::* P> class list :
22 list_traits<T, P> {
23 // ...
24 list_hook node_; // sentinel node
25 std::size_t size_; // number of elements in list
26 };
```

```
// list node with user data
struct Widget {
// ...
    list_hook hook; // public
// ...
};

// type of list of Widget objects
using Widget_list = list<Widget, &Widget::hook>;
```

### 列表
node_
next_ [ ]
prev_ [ ]
size_ [3]

### 小部件
...
hook
next_ [ ]
prev_ [ ]
...

### 小部件
...
hook
next_ [ ]
prev_ [ ]
...

### 小部件
...
hook
next_ [ ]
prev_ [ ]
...

### 迭代器
node_ [ ]

# 关于带有哨兵节点的侵入式双向链表的说明

- 循环列表避免了列表类实现中的许多特殊情况（因为循环列表永不为空，且列表没有开头或结尾）

- 节点类型和值类型不同（即，节点指针的类型为 `list_hook`，而非 T）

- 迭代器的存储开销为一个指针

- 实现需要不可移植的结构来从节点指针确定值指针

- 从节点指针确定值指针在所有情况下都无法工作（特别是，如果值类型使用虚拟继承）

- 可放入容器中的类型存在限制

- 另一种这种侵入式列表方法的变体可以通过使用继承将所需的列表状态添加到用户类型（而不是通过数据成员添加）来获得，这有一些优势

# 侵入式容器示例

- 截至 C++17，标准库中的所有容器类都是非侵入式的

- Boost 库提供了良好的侵入式容器选择，其中包括（但不限于）：

- boost::intrusive::slist（侵入式单向链表）

- boost::intrusive::list（侵入式双向链表）

- boost::intrusive::set（侵入式集合/映射）

- boost::intrusive::multiset（侵入式多重集合/多重映射）

- boost::intrusive::unordered_set（侵入式无序集合/无序映射）

- boost::intrusive::unordered_multiset（侵入式无序多重集合/无序多重映射）

- boost::intrusive_ptr（侵入式引用计数智能指针）

### 第 6.3.8 节

# 杂项

- 出于效率或功能（甚至正确性）的原因，通常需要：
  - 将内存分配与构造分离
  - 将内存释放与销毁分离

- operator new 可用于仅执行内存分配（不进行构造）

- placement new 可用于仅执行构造（不进行内存分配）

- operator delete 可用于仅执行内存释放（不进行销毁）

- 直接调用析构函数可用于仅执行销毁（不进行内存释放）

- 分配器类型提供了解耦分配/释放和构造/销毁的接口

- 标准库提供了大量用于处理未初始化存储的便捷函数

### 第 6.3.9 节

# 参考文献

1. T. H. Cormen, C. E. Leiserson, R. L. Rivest, 和 C. Stein。*算法导论*。MIT Press，剑桥，马萨诸塞州，美国，第 3 版，2009 年。

2. N. Dale。*C++ Plus 数据结构*。Jones and Bartlett，萨德伯里，马萨诸塞州，美国，第 3 版，2003 年。

3. M. A. Weiss。*C++ 中的数据结构与算法分析*。Pearson，波士顿，马萨诸塞州，美国，第 4 版，2014 年。

4. F. M. Carrano 和 J. J. Prichard。*使用 C++ 进行数据抽象与问题求解：墙与镜子*。Addison Wesley，第 3 版，2001 年。

5. A. Drozdek。*C++ 中的数据结构与算法*。Brooks/Cole，太平洋谷，加利福尼亚州，美国，第 2 版，2001 年。

6. G. Adelson-Velskii 和 E. M. Landis。关于信息组织的算法。
苏联科学院院刊，146:263–266，1962 年。
俄语。

7. R. Bayer。对称二叉 B 树：数据结构与维护算法。
Acta Informatica，1(4):290–306，1972 年。

8. Boost C++ 库网站，http://www.boost.org。

9. M. Austern，标准图书管理员：定义迭代器和常量迭代器，Dr. Dobb's 期刊，2001 年 1 月，可在线查阅 http://www.drdobbs.com/the-standard-librarian-defining-iterato/184401331。

10. R. Matthethat，在 C++ 中实现伸展树，Dr. Dobb's 期刊，2005 年 9 月，可在线查阅 http://www.drdobbs.com/cpp/implementing-splay-trees-in-c/184402007。

## 第 6.4 节

# 有限精度算术

# 代码示例

执行以下每个函数时会输出什么？

```
void func1() {
  double x = 0.1;
  double y = 0.3;
  double z = 0.4;
  if (x + y == z) {
    std::cout << "true\n";
  } else {
    std::cout << "false\n";
  }
}
```

```
void func2() {
  double x = 1e50;
  double y = -1e50;
  double z = 1.0;
  if (x + y + z == z + y + x) {
    std::cout << "true\n";
  } else {
    std::cout << "false\n";
  }
}
```

```
void func3() {
  for (double x = 0.0; x != 1.0; x += 0.1) {
    std::cout << "hello\n";
  }
}
```

- 注：除非另有明确说明，所有数字均为十进制。

- 1/3 在三进制中的表示是什么？
  1/3 = 0.3̅ = 0.1₃

- 1/10 在二进制中的表示是什么？
  1/10 = 0.1 = 0.00011₂

- 一个数在某个特定进制中可能具有有限个非零数字的表示，而在另一个进制中则没有。

- 因此，当值必须用有限的有效数字表示时，进制很重要（即，影响近似误差）。

- 例如，在二进制中，1/10 无法仅使用有限个有效数字精确表示。
  0.00011₂ = 0.09375
  0.000110011₂ = 0.099609375
  ...



- 有限精度数字表示只能表示少量固定位数的数字
- 由于位数有限，许多值无法精确表示
- 在期望值无法精确表示的情况下，选择最接近的可表示值（即，四舍五入到最接近的可表示值）
- 有限精度表示可能因舍入误差、下溢和上溢而产生错误
- 有限精度表示的两大类：
  1. 定点表示
  2. 浮点表示

- 定点表示：小数点在数字中保持固定位置
- 如果小数点固定在最低有效数字位置的右侧，则得到整数格式

| 整数格式 | $a_{n-1} a_{n-2} \cdots a_1 a_0 \cdot$ |
|---|---|

- 如果小数点固定在最高有效数字位置的左侧，则得到纯小数格式

| 小数格式 | $\cdot a_{n-1} a_{n-2} \cdots a_1 a_0$ |
|---|---|

- 定点表示能表示的值范围相当有限
- 使用定点表示很难轻松表示数量级差异很大的数字
- 解决范围问题的一个方法是让程序员为每个定点数维护缩放因子，但这很笨拙且容易出错

## 浮点数表示

- 浮点表示：小数点不固定在数字中的特定位置；相反，允许小数点移动，并自动维护缩放因子以跟踪小数点的位置
- 一般来说，浮点值表示形式为

  $$x = sr^e,$$
- s 是具有固定位数的有符号整数，称为有效数字
- e 是具有固定位数的有符号整数，称为指数
- r 是满足 r ≥ 2 的整数，称为基数
- 在实践中，r 通常为 2
- 对于固定的 r，如果不对 s 和 e 施加约束，特定 x 的表示不唯一（例如，5 · 10⁰ = 0.5 · 10¹ = 0.05 · 10²）

- 为了最大化有效数字中的有效位数，通常选择 s 和 e，使得有效数字中第一个非零数字位于小数点的左侧（即，1 ≤ |s| < r）；这种形式的数字称为**规格化**；否则称为**非规格化**
- 有时会使用其他规格化/非规格化定义，但上述定义与 IEEE 754 标准一致
- 示例：

```
0.75 = 0.11₂ = 1.1₂ · 2⁻¹
1.25 = 1.01₂ = 1.01₂ · 2⁰
-0.5 = -0.1₂ = -1.0₂ · 2⁻¹
```

- （二进制）浮点运算最广泛使用的标准
- 指定四种浮点格式：单精度、双精度、单精度扩展和双精度扩展
- 单精度和双精度格式称为基本格式
- 基数 2
- 三个整数参数决定给定格式中可表示的值：
- 有效数字位数 p（即精度）
- 最大指数 Emax
- 最小指数 Emin
- 四种格式的参数如下：

| 参数 | 单精度 | 单精度扩展 | 双精度 | 双精度扩展 |
| :--- | :--- | :--- | :--- | :--- |
| p | 24 | ≥ 32 | 53 | ≥ 64 |
| Emax | 127 | > 1023 | 1023 | ≥ 16383 |
| Emin | −126 | ≤ −1022 | −1022 | ≤ −16382 |
| 指数偏移量 | 127 | 未指定 | 1023 | 未指定 |

- 每种格式都可以表示以下形式的数字

  $$(-1)^s 2^E (b_0.b_1 b_2 \cdots b_{p-1})$$

其中 $s \in \{0, 1\}$，$E$ 是满足 $E_{\min} \le E \le E_{\max}$ 的整数，且 $b_i \in \{0, 1\}$

- 此外，还可以表示四个特殊值：$+\infty$、$-\infty$、信号 NaN 和静默 NaN
- NaN 由以下操作产生：
  - 至少有一个 NaN 操作数的操作
  - 产生不定式的操作，例如 0/0、$(\pm\infty)/(\pm\infty)$、$0 \cdot (\pm\infty)$、$(\pm\infty) \cdot 0$、$(+\infty) + (-\infty)$ 和 $(-\infty) + (\infty)$
  - 产生复数结果的实数操作，例如负数的平方根、负数的对数、位于 $[-1, 1]$ 之外的数的反正弦/反余弦

- 尽可能始终以规格化形式表示数字；在这种情况下，b_0 = 1 且 b_0 无需作为有效数字的一部分显式存储
- 使用保留指数值（即位于范围 E_{min} \le E \le E_{max} 之外的指数值）的位模式用于表示 ±0、±∞、非规格化数和 NaN
- 每个（基本）格式由三个字段组成：
  - 符号位 s
  - 移码指数 e = E + bias
  - 小数部分 f = .b_1 b_2 ... b_{p-1}
- 格式之间唯一的区别是移码指数和小数部分字段的大小
- 基本格式数字表示的值与其符号、指数和小数部分字段相关，但由于存在零、无穷大和 NaN，这种关系变得复杂
- 使用“奇怪”的移码和符号-数值格式组合来编码浮点值，使得非负浮点值的排序方式与整数相同，从而允许使用整数比较来比较浮点数

### 单精度格式：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1619_0.png)

### 双精度格式：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1619_1.png)

### 编码摘要：

| 情况 | 指数 | 小数部分 | 值 |
|---|---|---|---|
| 规格化 | \(E_{min} \le E \le E_{max}\) | — | \((-1)^s 2^E (1+f)\) |
| 非规格化 | \(E = E_{min} - 1\) | \(f \ne 0\) | \((-1)^s 2^{E_{min}} f\) |
| 零 | \(E = E_{min} - 1\) | \(f = 0\) | \((-1)^s 0\) |
| 无穷大 | \(E = E_{max} + 1\) | \(f = 0\) | \((-1)^s \infty\) |
| NaN | \(E = E_{max} + 1\) | \(f \ne 0\) | NaN |

- 数字 5.25₁₀ 如何在单精度格式中表示？
- 5.25₁₀ = 101.01₂ · 2⁰ = 1.0101₂ · 2²
- 因此，s = 0，e = 2₁₀ + 127₁₀ = 129₁₀ = 10000001₂，且 f = 0101000···0，得到的字为：

| 0 | 10000001 | 01010000000000000000000 |
|---|---|---|
| s | e | f |

- 数字 –9.125₁₀ 如何在双精度格式中表示？
- –9.125₁₀ = –1001.001₂ · 2⁰ = –1.001001₂ · 2³
- 因此，s = 1，e = 3₁₀ + 1023₁₀ = 1026₁₀ = 10000000010₂，且 f = 001001000···0，得到的字为：

| 1 | 10000000010 | 0010010000000000000000000000000000000000000000000000 |
|---|---|---|
| s | e | f |

- 了解使用有限精度算术的影响。
- 不要对特定定点或浮点类型可表示的值集合做出无效假设。
- 整数算术可能会*上溢*。要小心避免上溢。
- 浮点算术可能会*上溢和下溢*。
- 然而，更重要的是，浮点算术存在*舍入误差*。如果你对舍入误差的存在不深感困扰，你应该感到困扰，因为它在许多情况下可能会导致重大问题。

1. D. Goldberg. 每个计算机科学家都应该了解的浮点算术知识。
   ACM Computing Surveys, 23(1):5–48, 1991 年 3 月
2. IEEE Std. 754-1985 — 二进制浮点算术 IEEE 标准，1985 年
3. IEEE Std. 754-2008 — 浮点算术 IEEE 标准，2008 年

- John Farrier, 浮点数解密，CppCon, Bellevue, WA, USA, 2015 年 9 月 24 日。可在线查阅 https://youtu.be/k12BJGSc2Nc.

## 第 6.5 节

## 区间算术

## 区间算术

- 区间算术是用于对数值计算中的误差设置边界的技术
- 通常，作为数值计算输入的值并不精确已知，而只在某个容差范围内已知
- 不确定性可能源于测量误差或其他因素
- 考虑作为某些数值计算输入的大量测量量
- 由于测量量从不精确已知（因为测量总是引入不确定性），用范围来表示量更自然
- 因此，拥有一种对与范围对应的值进行运算的算术形式将很方便
- 这基本上就是区间算术所做的
- 区间算术将每个值表示为一系列可能性，并定义了一组对这些范围进行算术运算的规则





## 区间算术的应用

- 数值算法中的舍入误差分析
- 过滤的鲁棒几何谓词
- 鲁棒地查找曲线和曲面的交点
- 光线追踪中更鲁棒的根查找
- 在有界误差下计算几何匹配问题的最优解
- 查找隐式曲线的多边形近似
- 计算机辅助数学证明

在实区间算术中，每个值表示为实区间：

\([a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}\)

加法、减法和乘法定义为：

\(A + B = \{a + b \mid a \in A \land b \in B\}\)
\(A - B = \{a - b \mid a \in A \land b \in B\}\)
\(A \cdot B = \{a \cdot b \mid a \in A \land b \in B\}\)

假设不允许除以包含 0 的区间，除法定义为：

\(A / B = \{a / b \mid a \in A \land b \in B\}\)

- 加法:

$$A + B = [a_1, a_2] + [b_1, b_2] = [a_1 + b_1, a_2 + b_2]$$

- 取反:

$$-B = -[b_1, b_2] = [-b_2, -b_1]$$

- 取反公式源于以下事实：
  - $x \ge b_1 \Rightarrow -x \le -b_1$ 且
  - $x \le b_2 \Rightarrow -x \ge -b_2$

- 减法:

$$A - B = [a_1, a_2] - [b_1, b_2] = [a_1 - b_2, a_2 - b_1]$$

- 减法公式源于加法和取反的组合

## 乘法和除法

- 乘法:

$A \cdot B = [a_1, a_2] \cdot [b_1, b_2] = [\min\{a_1 b_1, a_1 b_2, a_2 b_1, a_2 b_2\}, \max\{a_1 b_1, a_1 b_2, a_2 b_1, a_2 b_2\}]$

（例如，若 $0 \le a_1 \le a_2$ 且 $0 \le b_1 \le b_2$，则 $[a_1, a_2] \cdot [b_1, b_2] = [a_1 b_1, a_2 b_2]$）

- 倒数（假设不允许除以包含 0 的区间）:

$1/B = 1/[b_1, b_2] = [1/b_2, 1/b_1]$

- 倒数公式源于以下事实，由于 $0 \notin [b_1, b_2]$，

$x \in [b_1, b_2], b_1, b_2$ 均具有相同符号（意味着 $b_1 x > 0$ 和 $b_2 x > 0$）并因此：

- $x \ge b_1 \Rightarrow \frac{x}{b_1 x} \ge \frac{b_1}{b_1 x} \Rightarrow 1/b_1 \ge 1/x \Rightarrow 1/x \le 1/b_1$

- $x \le b_2 \Rightarrow \frac{x}{b_2 x} \le \frac{b_2}{b_2 x} \Rightarrow 1/b_2 \le 1/x \Rightarrow 1/x \ge 1/b_2$

- 除法（假设不允许除以包含 0 的区间）:

$A/B = [a_1, a_2]/[b_1, b_2] = [\min\{a_1/b_1, a_1/b_2, a_2/b_1, a_2/b_2\}, \max\{a_1/b_1, a_1/b_2, a_2/b_1, a_2/b_2\}]$

- 除法公式源于以下事实：除法仅仅是乘以倒数

- 考虑允许除以包含零的区间的影响

- 倒数，如果 \( 0 \in [b_1, b_2] \):

\( 1/B = 1/[b_1, b_2] = \left\{ \begin{array}{ll} (-\infty, 1/b_1] & b_1 \neq 0, b_2 = 0 \\ [1/b_2, +\infty) & b_1 = 0, b_2 \neq 0 \\ (-\infty, 1/b_1] \cup [1/b_2, +\infty) & b_1 \neq 0, b_2 \neq 0 \\ \emptyset & b_1 = b_2 = 0 \end{array} \right. \)

- 因此，如果允许除以包含 0 的区间，结果不一定总能用形式

\( [a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\} \)

的区间表示

- 特别是，算术运算可能产生对应以下结果：
  - 一端无界的区间
  - 空集
  - 两个分离区间的并集

为了容纳除以包含零的区间，表示以下形式的集合：

$[a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}$
$[a_1, +\infty) = \{x \in \mathbb{R} \mid x \ge a_1\}$
$(-\infty, a_2] = \{x \in \mathbb{R} \mid x \le a_2\}$
$(-\infty, +\infty)$
$\emptyset$

为简单起见，形式 $(-\infty, \beta_1] \cup [\beta_2, +\infty)$（其中 $\beta_1 < \beta_2$）的结果映射到 $(-\infty, +\infty)$

在浮点区间算术中，区间边界是浮点值

即，表示以下形式的区间，其中 F 是机器可表示实数的集合：

\([a_1, a_2] = \{x \in F \mid a_1 \le x \le a_2\}\)

由于浮点值只能表示有限个实数，某些实数无法精确表示

执行算术运算时，结果必须始终舍入为机器可表示的值

处理器通常通过支持多种舍入模式来控制舍入方式，例如：
- 向最近舍入
- 向零舍入
- 向上舍入（即，朝向 \(+\infty\)）
- 向下舍入（即，朝向 \(-\infty\)）

- 必须确保舍入不会导致区间不再包含（精确）实区间算术所得结果
- 需要选择包含（精确）实区间算术所得结果的最短区间
- 结果的下界必须使用向下舍入计算
- 结果的上界必须使用向上舍入计算
- 以这种方式使用舍入可确保生成的区间包含理想化的（精确实）区间

$A + B = [a_1, a_2] + [b_1, b_2] = [a_1 \overset{\triangledown}{+} b_1, a_2 \overset{\triangle}{+} b_2]$

$A - B = [a_1, a_2] - [b_1, b_2] = [a_1 \overset{\triangledown}{-} b_2, a_2 \overset{\triangle}{-} b_1]$

$A \cdot B = [a_1, a_2] \cdot [b_1, b_2]$

| | $b_2 \le 0$ | $b_1 < 0 < b_2$ | $b_1 \ge 0$ |
|---|---|---|---|
| $a_2 \le 0$ | $[a_2 \overset{\triangledown}{\cdot} b_2, a_1 \overset{\triangle}{\cdot} b_1]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_1 \overset{\triangle}{\cdot} b_1]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangle}{\cdot} b_1]$ |
| $a_1 < 0 < a_2$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_1 \overset{\triangle}{\cdot} b_1]$ | $[\min\{a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangledown}{\cdot} b_1\}, \max\{a_1 \overset{\triangle}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2\}]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangle}{\cdot} b_2]$ |
| $a_1 \ge 0$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_1 \overset{\triangle}{\cdot} b_2]$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2]$ | $[a_1 \overset{\triangledown}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2]$ |

$A/B = [a_1, a_2]/[b_1, b_2]$ where $0 \notin [b_1, b_2]$

| | $b_2 < 0$ | $b_1 > 0$ |
|---|---|---|
| $a_2 \le 0$ | $[a_2 \overset{\triangledown}{/} b_1, a_1 \overset{\triangle}{/} b_2]$ | $[a_1 \overset{\triangledown}{/} b_1, a_2 \overset{\triangle}{/} b_2]$ |
| $a_1 < 0 < a_2$ | $[a_2 \overset{\triangledown}{/} b_2, a_1 \overset{\triangle}{/} b_2]$ | $[a_1 \overset{\triangledown}{/} b_1, a_2 \overset{\triangle}{/} b_1]$ |
| $a_1 \ge 0$ | $[a_2 \overset{\triangledown}{/} b_2, a_1 \overset{\triangle}{/} b_1]$ | $[a_1 \overset{\triangledown}{/} b_2, a_2 \overset{\triangle}{/} b_1]$ |

- 为了容纳除以包含零的区间，表示以下形式的区间

[a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}
[a_1, +\infty) = \{x \in \mathbb{R} \mid x \ge a_1\}
(-\infty, a_2] = \{x \in \mathbb{R} \mid x \le a_2\}
(-\infty, +\infty)
\emptyset

- 算术运算定义如后续幻灯片所示

- 如果任何操作数是 \emptyset，则运算结果也是 \emptyset

## A + B

| | \((-\infty, b_2]\) | \([b_1, b_2]\) | \([b_1, +\infty)\) | \((-\infty, +\infty)\) |
|---|---|---|---|---|
| \((-\infty, a_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
| \([a_1, a_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \([a_1 \overset{\triangledown}{+} b_1, a_2 \overset{\triangle}{+} b_2]\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \((-\infty, +\infty)\) |
| \([a_1, +\infty)\) | \((-\infty, +\infty)\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \((-\infty, +\infty)\) |
| \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |

## A - B

| | \((-\infty, b_2]\) | \([b_1, b_2]\) | \([b_1, +\infty)\) | \((-\infty, +\infty)\) |
|---|---|---|---|---|
| \((-\infty, a_2]\) | \((-\infty, +\infty)\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, +\infty)\) |
| \([a_1, a_2]\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, +\infty)\) |
| \([a_1, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
| \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |





## $A \cdot B$

| | \([b_1, b_2] \ b_2 \le 0\) | \([b_1, b_2] \ b_1 < 0 < b_2\) | \([b_1, b_2] \ b_1 \ge 0\) | \([0, 0]\) |
|---|---|---|---|---|
| \([a_1, a_2] \ a_2 \le 0\) | \([a_2 \triangledown b_2, a_1 \triangle b_1]\) | \([a_1 \triangledown b_2, a_1 \triangle b_1]\) | \([a_1 \triangledown b_2, a_2 \triangle b_1]\) | \([0, 0]\) |
| \([a_1, a_2] \ a_1 < 0 < a_2\) | \([a_2 \triangledown b_1, a_1 \triangle b_1]\) | \([\min\{a_1 \triangledown b_2, a_2 \triangledown b_1\}, \max\{a_1 \triangle b_1, a_2 \triangle b_2\}]\) | \([a_1 \triangledown b_2, a_2 \triangle b_2]\) | \([0, 0]\) |
| \([a_1, a_2] \ a_2 \ge 0\) | \([a_2 \triangledown b_1, a_1 \triangle b_2]\) | \([a_2 \triangledown b_1, a_2 \triangle b_2]\) | \([a_1 \triangledown b_1, a_2 \triangle b_2]\) | \([0, 0]\) |
| \([0, 0]\) | \([0, 0]\) | \([0, 0]\) | \([0, 0]\) | \([0, 0]\) |
| \((-\infty, a_2] \ a_2 \le 0\) | \([a_2 \triangledown b_2, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, a_2 \triangle b_1]\) | \([0, 0]\) |
| \((-\infty, a_2] \ a_2 \ge 0\) | \([a_2 \triangledown b_1, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, a_2 \triangle b_2]\) | \([0, 0]\) |
| \([a_1, +\infty) \ a_1 \le 0\) | \((-\infty, a_1 \triangle b_1]\) | \((-\infty, +\infty)\) | \([a_1 \triangledown b_2, +\infty)\) | \([0, 0]\) |
| \([a_1, +\infty) \ a_1 \ge 0\) | \((-\infty, a_1 \triangle b_2]\) | \((-\infty, +\infty)\) | \([a_1 \triangledown b_1, +\infty)\) | \([0, 0]\) |
| \((-\infty, \infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \([0, 0]\) |

## 乘法（续）

## $A \cdot B$

| | $(-\infty, b_2] \ b_2 \le 0$ | $(-\infty, b_2] \ b_2 \ge 0$ | $[b_1, +\infty) \ b_1 \le 0$ | $[b_1, +\infty) \ b_1 \ge 0$ | $(-\infty, +\infty)$ |
|---|---|---|---|---|---|
| $[a_1, a_2] \ a_2 \le 0$ | $[a_2 \triangledown b_2, +\infty)$ | $[a_1 \triangledown b_2, +\infty)$ | $(-\infty, a_1 \triangle b_1]$ | $(-\infty, a_2 \triangle b_1]$ | $(-\infty, +\infty)$ |
| $[a_1, a_2] \ a_1 < 0 < a_2$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |
| $[a_1, a_2] \ a_2 \ge 0$ | $(-\infty, a_1 \triangle b_2]$ | $(-\infty, a_2 \triangle b_2]$ | $[a_2 \triangledown b_1, +\infty)$ | $[a_1 \triangledown b_1, +\infty)$ | $(-\infty, +\infty)$ |
| $[0, 0]$ | $[0, 0]$ | $[0, 0]$ | $[0, 0]$ | $[0, 0]$ | $[0, 0]$ |
| $(-\infty, a_2] \ a_2 \le 0$ | $[a_2 \triangledown b_2, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, a_2 \triangle b_1]$ | $(-\infty, +\infty)$ |
| $(-\infty, a_2] \ a_2 \ge 0$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |
| $[a_1, +\infty) \ a_1 \le 0$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |
| $[a_1, +\infty) \ a_1 \ge 0$ | $(-\infty, a_1 \triangle b_2]$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $[a_1 \triangledown b_1, +\infty)$ | $(-\infty, +\infty)$ |
| $(-\infty, \infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |

## $A/B, 0 \notin B$

| | $[b_1, b_2]\ b_2 < 0$ | $[b_1, b_2]\ b_1 > 0$ | $(-\infty, b_2]\ b_2 < 0$ | $[b_1, +\infty)\ b_1 > 0$ |
|---|---|---|---|---|
| $[a_1, a_2]\ a_2 \le 0$ | $[a_2 \forall b_1, a_1 \exists b_2]$ | $[a_2 \forall b_1, a_2 \exists b_2]$ | $[0, a_1 \exists b_2]$ | $[a_1 \forall b_1, 0]$ |
| $[a_1, a_2]\ a_1 < 0 < a_2$ | $[a_2 \forall b_2, a_1 \exists b_2]$ | $[a_1 \forall b_1, a_2 \exists b_1]$ | $[a_2 \forall b_2, a_1 \exists b_2]$ | $[a_1 \forall b_1, a_2 \exists b_1]$ |
| $[a_1, a_2]\ a_1 \ge 0$ | $[a_2 \forall b_2, a_1 \exists b_1]$ | $[a_1 \forall b_2, a_2 \exists b_1]$ | $[a_2 \forall b_2, 0]$ | $[0, a_2 \exists b_1]$ |
| $[0, 0]$ | $[0, 0]$ | $[0, 0]$ | $[0, 0]$ | $[0, 0]$ |
| $(-\infty, a_2]\ a_2 \le 0$ | $[a_2 \forall b_1, +\infty)$ | $(-\infty, a_2 \exists b_2]$ | $[0, +\infty)$ | $(-\infty, 0]$ |
| $(-\infty, a_2]\ a_2 \ge 0$ | $[a_2 \forall b_2, +\infty)$ | $(-\infty, a_2 \exists b_1]$ | $[a_2 \forall b_2, +\infty)$ | $(-\infty, a_2 \exists b_1]$ |
| $[a_1, +\infty)\ a_1 \le 0$ | $(-\infty, a_1 \exists b_2]$ | $[a_1 \forall b_1, +\infty)$ | $(-\infty, a_1 \exists b_2]$ | $[a_1 \forall b_1, +\infty)$ |
| $[a_1, +\infty)\ a_1 \ge 0$ | $(-\infty, a_1 \exists b_1]$ | $[a_1 \forall b_2, +\infty)$ | $(-\infty, 0]$ | $[0, +\infty)$ |
| $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |

## $A/B, 0 \in B$

| | $[0, 0]$ | $[b_1, b_2] \ b_1 < b_2 = 0$ | $[b_1, b_2] \ 0 = b_1 < b_2$ | $(-\infty, b_2] \ b_2 = 0$ | $[b_1, +\infty) \ b_1 = 0$ | $(-\infty, +\infty)$ |
|---|---|---|---|---|---|---|
| $[a_1, a_2] \ a_2 < 0$ | $\emptyset$ | $[a_2 \triangleright b_1, +\infty)$ | $(-\infty, a_2 \triangleleft b_2]$ | $[0, +\infty)$ | $(-\infty, 0]$ | $(-\infty, +\infty)$ |
| $[a_1, a_2] \ a_1 \le 0 \le a_2$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |
| $[a_1, a_2] \ a_1 > 0$ | $\emptyset$ | $(-\infty, a_1 \triangleleft b_1]$ | $[a_1 \triangleright b_2, +\infty)$ | $(-\infty, 0]$ | $[0, +\infty)$ | $(-\infty, +\infty)$ |
| $(-\infty, a_2] \ a_2 < 0$ | $\emptyset$ | $[a_2 \triangleright b_1, +\infty)$ | $(-\infty, a_2 \triangleleft b_2]$ | $[0, +\infty)$ | $(-\infty, 0]$ | $(-\infty, +\infty)$ |
| $(-\infty, a_2] \ a_2 > 0$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |
| $[a_1, +\infty) \ a_1 < 0$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |
| $(a_1, +\infty) \ a_1 > 0$ | $\emptyset$ | $(-\infty, a_1 \triangleleft b_1]$ | $[a_1 \triangleright b_2, +\infty)$ | $(-\infty, 0]$ | $[0, +\infty)$ | $(-\infty, +\infty)$ |
| $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ | $(-\infty, +\infty)$ |

## 比较

- 比较运算的定义引入了一些复杂性
- 定义比较运算的方式有很多种
- 对于比较运算符 $\circ$（即，等于、不等于、小于、大于、小于等于、大于等于），定义 $[a_1, a_2] \circ [b_1, b_2]$ 的一种可能方式如下：
  - 当对所有 $x \in [a_1, a_2]$ 和所有 $y \in [b_1, b_2]$ 都满足 $x \circ y$ 时，结果为真
  - 当对所有 $x \in [a_1, a_2]$ 和所有 $y \in [b_1, b_2]$ 都违反 $x \circ y$ 时，结果为假
  - 否则结果为不确定（或抛出异常）
- 例如，采用上述定义：
  - $[0, 1] \le [1, 2]$ 结果为真
  - $[0, 1] \le [-2, -1]$ 结果为假
  - $[0, 2] \le [1, 3]$ 结果为不确定
  - $[0, 1] = [0, 0]$ 结果为不确定
- 上述比较运算的定义在数值应用中特别有用

## 设置和查询舍入模式

- 头文件 `cfenv` 包含与浮点环境相关的各种信息
- 为以下舍入模式定义宏（展开为非负整数常量）：
  - `FE_TOWARDZERO`: 向零舍入
  - `FE_TONEAREST`: 舍入到最接近的可表示值
  - `FE_UPWARD`: 向正无穷舍入
  - `FE_DOWNWARD`: 向负无穷舍入
- 当前舍入模式可以使用 `std::fesetround` 设置
- `int fesetround(int round)`
  - 尝试将当前舍入模式设置为 `round`
  - 成功时返回 0，否则返回非零值
- 当前舍入模式可以使用 `std::fegetround` 查询
- `int fegetround()`
  - 返回当前舍入模式的值
- 只有在支持 `#pragma STDC FENV_ACCESS` 并将其设置为 ON 时，对浮点环境的访问和修改才有意义





## 当前舍入模式的影响

- 当前舍入模式影响：
- 常量表达式之外的浮点算术运算结果
- 标准库数学函数的结果（例如，sin、cos、tan、exp、log 和 sqrt）
- 浮点到浮点的隐式转换和强制转换
- 字符串转换（例如，strtod）
- 库舍入函数 nearbyint、rint 和 lrint
- 当前舍入模式不影响：
- 浮点到整数的隐式转换和强制转换（始终向零舍入）
- 常量表达式中浮点算术运算的结果（始终舍入至最近）
- 库函数 round、lround、ceil、floor 和 trunc
- 许多受当前舍入模式影响的事物的行为
- 由于某些算法可能依赖于使用特定的舍入模式，必须始终小心恢复先前的舍入模式

### 舍入模式示例

```
#include <iostream>
#include <cmath>
#include <cfenv>
#include <limits>

#pragma STDC FENV_ACCESS ON

int main() {
    std::cout.precision(std::numeric_limits<double>::max_digits10);
    int old_mode = std::fegetround();
    int modes[] = {FE_TONEAREST, FE_TOWARDZERO, FE_UPWARD, FE_DOWNWARD};
    for (auto mode : modes) {
        if (std::fesetround(mode)) {abort();}
        std::cout << std::sqrt(2.0) << '\n';
    }
    if (std::fesetround(old_mode)) {abort ();};
    std::cout << std::sqrt(2.0) << '\n';
}

/* Example output:
1.4142135623730951
1.4142135623730951
1.4142135623730952
1.4142135623730951
1.4142135623730951
*/
```

### 第 6.5.1 节

## 几何处理中的应用

### 几何谓词

- 间隔算术在几何处理中经常被使用
- 间隔算术的一个应用是高效实现精确几何谓词
- 几何谓词测试涉及点、线和平面等几何对象的少量可能性之一
- 一些基本几何谓词包括测试以下事项：
  - 点位于有向直线的哪一侧（即，二维方向测试）
  - 点位于有向平面的哪一侧（即，三维方向测试）
  - 点位于圆的哪一侧（即，内切圆测试）
  - 点位于球的哪一侧（即，内切球测试）
- 如上述的几何谓词在许多几何算法中至关重要
- 精确谓词是指必须始终产生正确结果的谓词

### 过滤几何谓词

- 确定几何谓词的结果涉及算术计算
- 如果用于计算的算术不精确，谓词可能产生错误结果
- 绝大多数算法无法容忍来自谓词的错误结果
- 不幸的是，使用精确算术成本极高
- 使用间隔算术快速确定感兴趣的数值结果的界限
- 如果从间隔算术获得的界限足以确定谓词结果，则可避免使用精确算术的高成本
- 只有在界限不足时，才使用精确算术重新计算结果
- 在实践中，间隔算术通常足以确定谓词结果，从而大幅提高效率

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1648_0.png)

- 给定 \(\mathbb{R}^2\) 中的三个点 \(a = (a_x, a_y)\)、\(b = (b_x, b_y)\) 和 \(c = (c_x, c_y)\)，确定点 \(c\) 位于通过 \(a\) 和 \(b\) 的有向直线的哪一侧
- 可以通过 \(2 \times 2\) 矩阵行列式的符号来确定
- orient2d(a, b, c) = det \(\begin{bmatrix} a_x - c_x & b_x - c_x \\ a_y - c_y & b_y - c_y \end{bmatrix}\)
- 如果 orient2d(a, b, c) 为正、负或零，则 \(c\) 分别位于通过 \(a\) 和 \(b\) 的有向直线的左侧、右侧或共线上

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1649_0.png)

- 设 a、b 和 c 为按逆时针（CCW）顺序排列的多边形的三个连续顶点
- 当且仅当对于每个 a、b、c 的选择，c 位于通过 ab 的有向直线左侧（即，orient2d(a,b,c) > 0）时，多边形是严格凸的
- 当且仅当对于每个 a、b 和 c，c 位于通过 ab 的有向直线左侧或共线上（即，orient2d(a,b,c) >= 0）时，多边形是凸的

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1650_0.png)

- 给定 \(\mathbb{R}^3\) 中的四个点 \(a = (a_x, a_y, a_z)\)、\(b = (b_x, b_y, b_z)\)、\(c = (c_x, c_y, c_z)\) 和 \(d = (d_x, d_y, d_z)\)，确定点 \(d\) 位于通过 \(a\)、\(b\) 和 \(c\) 的有向平面的哪一侧
- 可以通过 \(3 \times 3\) 矩阵行列式的符号来确定
- orient3d(a, b, c, d) = det \(\begin{bmatrix} a_x - d_x & b_x - d_x & c_x - d_x \\ a_y - d_y & b_y - d_y & c_y - d_y \\ a_z - d_z & b_z - d_z & c_z - d_z \end{bmatrix}\)
- 如果 orient3d(a, b, c, d) 为正、负或零，则 \(d\) 分别位于通过 \(a\)、\(b\) 和 \(c\) 的有向平面下方、上方或共平面上

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1651_0.png)

- 给定 \(\mathbb{R}^2\) 中的四个点 $a = (a_x, a_y)$、$b = (b_x, b_y)$、$c = (c_x, c_y)$ 和 $d = (d_x, d_y)$，确定 $d$ 是在通过 $a$、$b$ 和 $c$ 的圆内、圆外还是在圆上
- 可以通过 \(3 \times 3\) 矩阵行列式的符号来确定
- 将点 $a$、$b$、$c$ 和 $d$ 向上（在第三维度）投影到抛物面 $f(x, y) = x^2 + y^2$ 上以获得四个点（在 \(\mathbb{R}^3\) 中）$a'$、$b'$、$c'$ 和 $d'$；然后对所得四个点执行三维方向测试
- inCircle(a,b,c,d) = orient3d(a',b',c',d')，其中 $a' = (a_x, a_y, a_x^2 + a_y^2)$、$b' = (b_x, b_y, b_x^2 + b_y^2)$、$c' = (c_x, c_y, c_x^2 + c_y^2)$ 和 $d' = (d_x, d_y, d_x^2 + d_y^2)$
- 如果 inCircle(a,b,c,d) 为正、负或零，则 $d$ 分别位于通过 $a$、$b$ 和 $c$ 的圆内、圆外或在圆上

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1652_0.png)

- 给定两条线段 $ab$ 和 $cd$ 以及向量 $v$，确定与 $cd$ 的方向相比，$ab$ 的方向是更接近、较不接近还是同样接近 $v$ 的方向
- 可以通过涉及点积的计算结果来确定
- prefDir(a,b,c,d,v) = |d-c|^2 ((b-a) \cdot v)^2 - |b-a|^2 ((d-c) \cdot v)^2
- 如果 prefDir(a,b,c,d,v) 为正、负或零，则与 $cd$ 的方向相比，$ab$ 的方向分别更接近、较不接近或同样接近 $v$ 的方向

顶点集 V 的三角剖分是三角形集 T，使得：

- T 中所有三角形的顶点的并集是 V；
- T 中任何两个三角形的内部不相交；且
- T 中三角形的并集是 V 的凸包。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1653_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1653_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1653_2.png)

- 如果三角剖分中的每个三角形的外接圆内部不包含任何顶点，则该三角剖分被称为 Delaunay 三角剖分。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1654_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1654_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1654_2.png)

- Delaunay 三角剖分最大化三角剖分中所有三角形的最小内角
- 尽可能避免细长三角形
- 细长三角形通常用于插值时不理想；可能导致较大的离散化误差和较大的导数误差
- 只有在没有四个点共圆时，Delaunay 三角剖分才保证是唯一的
- 当不唯一时，存在从所有可能的 Delaunay 三角剖分集合中做出唯一选择的方案，例如：
  C. Dykken 和 M. S. Floater. 用于解决 Delaunay 三角剖分非唯一性的首选方向。
  计算几何——理论与应用，34:96–101，2006。
- Delaunay 三角剖分的对偶图是 Voronoi 图（外接圆中心变成顶点，原始顶点变成面）





## 边翻转

- 三角剖分中的边 e 被称为可翻转的，如果 e 有两个相关面（即，不在三角剖分边界上）且这两个面的并集是严格凸四边形 q。

- 如果 e 可翻转，则从三角剖分中删除 e 并用四边形 q 的另一条对角线 e' 替换它，即可得到有效的三角剖分。

- 这种变换称为边翻转。

- 边翻转示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1656_0.png)

- n 个顶点的不同三角剖分数量的上界为 \(\binom{n}{2} = \frac{n^2-n}{2}\)，即 \(O(n^2)\)。

- 一组顶点的所有三角剖分都具有相同数量的边。

- 每个三角剖分都可以通过边翻转从任何其他三角剖分到达。

- 给定三角剖分中具有相关面 abc 和 dcb（其并集为严格凸四边形）的可翻转边 e，判断 e 是否为局部 Delaunay。

- 该谓词的结果可以使用内切圆测试来确定。

- 定义：

```
localDelaunay(a,b,c,d)
=
\begin{cases}
1 & \text{inCircle}(a,b,c,d) \ge 0 \\
0 & \text{inCircle}(a,b,c,d) < 0
\end{cases}
```

- 如果 localDelaunay(a,b,c,d) != 0，则边 e 为局部 Delaunay。

- 如果三角剖分中每个可翻转边都是局部 Delaunay，则该三角剖分为 Delaunay 三角剖分。

- 给定三角剖分中具有相关面 abc 和 dcb（其并集为严格凸四边形）的可翻转边 e，判断 e 是否为具有由向量 u 和 v 给出的首选方向的局部 Delaunay（其中 u 和 v 非零且既不平行也不正交）。

- 该谓词的结果可以使用内切圆测试和首选方向测试来确定。

- 定义：

$\alpha(a,b,c,d,u,v) = \begin{cases} 1 & \text{prefDir}(b,c,a,d,u) > 0 \\ 0 & \text{prefDir}(b,c,a,d,u) < 0 \\ 1 & \text{prefDir}(b,c,a,d,u) = 0 \text{ and } \text{prefDir}(b,c,a,d,v) > 0 \\ 0 & \text{otherwise} \end{cases}$

- 定义：

localPrefDirDelaunay(a,b,c,d,u,v) =
\begin{cases}
1 & \text{inCircle}(a,b,c,d) > 0 \\
0 & \text{inCircle}(a,b,c,d) < 0 \\
\alpha(a,b,c,d,u,v) & \text{otherwise}
\end{cases}

- 当且仅当 localPrefDirDelaunay(a,b,c,d,u,v) ≠ 0 时，边 e 为具有首选方向 u 和 v 的局部 Delaunay。

- 如果三角剖分中每个可翻转边都是具有首选方向的局部 Delaunay，则该三角剖分为具有首选方向的 Delaunay 三角剖分。

- Lawson 局部优化过程 (LOP) 通过边翻转找到点集的最优三角剖分。

- 可翻转边被称为最优的，如果：1) 它不可翻转；或 2) 它可翻转并满足某些最优性准则，例如局部 Delaunay 或具有首选方向的局部 Delaunay 条件。

- 如果边的最优性目前不确定，则该边被称为可疑边。

- 最初，所有可翻转边都被标记为可疑。

- 只要还剩下至少一条可疑边，就执行以下操作：

  - 选择可疑边 e

  - 如果边 e 是最优的，则将 e 标记为非可疑；否则，翻转 e 以获得边 e'，将 e' 标记为非可疑，并将任何可能受 e 的翻转影响最优性的边标记为可疑。

- 本质上，LOP 只是不断翻转（可翻转的）非最优边，直到所有边都最优。

## 使用 Lawson LOP 查找 Delaunay 三角剖分

- 给定点集 P 的任意三角剖分，可以使用 Lawson LOP 计算 P 的 Delaunay 三角剖分。

- 选择局部 Delaunay 或具有首选方向的局部 Delaunay 条件作为最优性准则。

- 翻转边时，哪些边的最优性可能受到影响？

- 设 e 为正在翻转的边。

- 设 q 为由 e 的两个相关面的并集形成的四边形。

- 设 e' 为对 e 应用边翻转所得到的边。

- 应标记为可疑的边是属于 q 的所有可翻转边。

- 例如，如果边 e' 是通过翻转边 e 产生的，则需要将所有用较粗线条绘制的边（如下图所示）标记为可疑。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1661_0.png)

### Section 6.5.2

## 参考文献

- 1. U. W. Kulisch. 完整的区间算术及其在计算机上的实现。
  由 A. Cuyt, W. Kramer, W. Luther, 和 P. Markstein 编辑，*当前硬件架构中的数值验证*，第 7–26 页。
  Springer-Verlag，德国柏林，2009年。

- 2. G. Bohlender, U. Kulisch, 和 R. Lohner. 区间算术标准的算术运算和比较关系的定义，2008年11月。

- 3. IEEE Std. 1788-2015 — 区间算术的 IEEE 标准，2015年。

- 4. H. Bronnimann, C. Burnikel, 和 S. Pion. 区间算术为计算几何提供高效的动态滤波器。
  *离散应用数学*，109:25–47, 2001年。

- 5. C. Dykken 和 M. S. Floater. 用于解决 Delaunay 三角剖分非唯一性的首选方向。计算几何——理论与应用，34:96–101, 2006年。

- 6. C. L. Lawson. C^1 表面插值软件。由 J. R. Rice 编辑，Mathematical Software III，第 161–194 页。Academic Press，美国纽约，1977年。

- 7. B. Delaunay. 关于空球。苏联科学院公报，数学与自然科学类，7(6):793–800, 1934年。

- 8. J. R. Shewchuk. 自适应精度浮点算术和快速稳健的几何谓词。离散与计算几何，18:305–363, 1997年。

- 9. S. Fortune 和 C. J. Van Wyk. 计算几何的高效精确算术。
  在计算几何研讨会论文集中，第 163–172 页，
  1993年。

- 10. V. Lefevre. 正确舍入的任意精度浮点求和。
  IEEE 计算机汇刊，2017年。
  即将出版。

## Section 6.6

## 缓存高效代码

- 随着时间推移，处理器的速度不断提升。

- 然而，内存的速度改进未能跟上处理器的步伐。

- 与处理器速度相比，主内存 *非常慢*。

- 因此，算法中的瓶颈通常归因于内存速度。

- 现代处理器中有大量复杂性用于减轻内存延迟的影响。

- 隐藏内存延迟的一个特别重要的特性是缓存。

- 有效利用缓存对于编写高性能代码通常至关重要。

### Section 6.6.1

## 内存层次结构和缓存

## 局部性原理

- **- 引用局部性**：程序不会均匀地访问所有代码或数据。

- 两种基本的局部性类型：

  - 1. 时间性

  - 2. 空间性

- **- 时间局部性**：在相对较短的时间间隔内重复使用同一内存信息的倾向（例如，循环中的代码、栈顶）。

- 示例（其中对 `i` 和 `sum` 的访问具有良好的时间局部性，因为它们在循环中被重复使用）：

```
int func(int);
int sum = 0;
for (int i = 0; i < 10000; ++i) {sum += func(i);}
```

- **- 空间局部性**：一起使用内存中相邻位置存储的信息的倾向（例如，顺序代码、数组中相邻的元素）。

- 示例（其中对 `a` 的相邻元素的访问具有良好的空间局部性）：

```
int a[1024];
// ...
a[42] = a[43] * a[44] + a[45];
```

- 为了利用局部性，采用了内存层次结构。

## 内存层次结构

- 寄存器

- 缓存（例如，L1、L2、L3）

- 内存（例如，DRAM）

- 二级存储（例如，磁盘）

- 三级存储（例如，磁带）

- 延迟增加

- 容量增加

- 每字节成本降低

- 缓存：快速（但相对较小）的内存

- 数据缓存（又称 D 缓存）：仅保存数据的缓存

- 指令缓存（又称 I 缓存）：仅保存指令的缓存

- 统一缓存：同时保存指令和数据的缓存

- 转换后备缓冲区 (TLB)：存储虚拟地址到物理地址最近转换的内存缓存

- 缓存层次结构可能有多个级别

- 一级 (L1) 缓存最接近处理器，而最后一级 (LL) 缓存最远

- 当处理器需要读取或写入位置时，会检查缓存

- 当所需数据在缓存中可用时，称为发生缓存命中

- 当所需数据无法由缓存提供时，称为发生缓存未命中

- 缓存可能局限于单个核心或在多个核心之间共享

- L1 缓存通常位于核心上且局限于核心，而更高级别的缓存通常在某些或所有核心之间共享





| 内存地址 | B 字节 | 块编号 |
|---|---|---|
| 0B | $b_0$ | 0 |
| 1B | | 1 |
| 2B | | 2 |
| 3B | $b_3$ | 3 |
| 4B | | 4 |
| 5B | $b_5$ | 5 |
| 6B | | 6 |
| 7B | | 7 |
| ... | ... | ... |
| $(M-1)B$ | | $M-1$ |

| 块编号 | B 字节 |
|---|---|
| 0 | $b_0$ |
| 1 | $b_5$ |
| 2 | |
| 3 | $b_3$ |
| ... | ... |
| $N-1$ | |

- 内存被分为 B 字节的块（其中 B 通常是 2 的幂）
- 内存由 M 个块组成，总内存大小为 BM 字节
- 缓存可容纳 N 个块，总缓存大小为 BN 字节
- 缓存大小远小于内存大小（即，BN << BM）

- 块放置策略：用于确定块可以放置在缓存何处的策略

- 三种基本块放置策略：
  - 1. 直接映射
  - 2. 组相联
  - 3. 全相联

- 直接映射：每个块在缓存中只有一个可出现的位置

- 通常，内存块 i 映射到缓存块 mod(i,n)，其中 n 是缓存中的块数

- 组相联：块只能放置在缓存中有限数量的位置；块首先映射到缓存中称为组的一组块，然后块可以放置在该组中的任何位置

- 通常，内存块 i 可以放置在组 mod(i,S) 中的任何缓存块，其中 S 是缓存中的组数

- 如果每个组包含 k 个块，则称为 k 路组相联

- 全相联：块可以放置在缓存中的任何位置

- 严格来说，组相联包括直接映射和全相联作为特例

- 直接映射等效于 1 路组相联

- 全相联等效于 N 路组相联，其中 N 是缓存中的块总数

- 块放置策略通常采用 mod(n,m) 形式的表达式，其中 m = 2^k，因为结果仅由 n 的 k 个最低有效位（LSBs）给出

- 例如：
  - mod(10,4) = mod(1010₂, 2²) = 10₂ = 2
  - mod(42,16) = mod(101010₂, 2⁴) = 1010₂ = 10

| 内存 | 缓存 |
| :--- | :--- |
| 块 0 | 块 0 |
| 块 1 | 块 1 |
| 块 2 | 块 2 |
| 块 3 | 块 3 |
| 块 4 | 块 4 |
| 块 5 | 块 5 |
| 块 6 | 块 6 |
| 块 7 | 块 7 |
| 块 8 | |
| 块 9 | |
| 块 10 | |
| 块 11 | |
| ... | |
| M-1 | |

- 内存块 i 只能放置在缓存块 mod(i,N) 中，其中 N 是缓存中的块数

- 例如，如果 N = 8（如上所示），内存块 10 只能放置在缓存块 mod(10, 8) = 2 [回顾：mod(1010_2, 2^3) = 010_2 = 2]

## K 路组相联缓存示例

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1676_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1676_1.png)

- 内存块 i 可以放置在组 mod(i, S) 中的任何 K 个缓存块，其中 S 是组数

- 例如，如果 S = 4 且 K = 2（如上所示），内存块 10 可以放置在组 mod(10, 4) = 2 中的任何缓存块 [回顾：mod(1010₂, 2²) = 10₂ = 2]

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1677_0.png)

- 任何内存块可以放置在任何缓存块

- 例如，内存块 10 可以放置在任何缓存块

- 块识别策略：如果块在缓存中，用于查找块的方法

- 当引用地址时，需要确定相关数据是否在缓存中，如果是，则找到它

- 不失一般性，我们可以考虑 K 路组相联缓存的情况

- 内存块 i 可以映射到组 s = mod(i,S) 中的任何块，其中 S 是缓存中的组数

- 每个缓存条目与缓存中的一个特定组相关联，并包含：
  - 有效位，用于指示缓存条目是否正在使用
  - 标记，用于标识缓存条目中是哪个块（如果块有效）
  - 块的数据（如果块有效）

η_A bits
内存地址

| 块地址 | 块偏移 |
|---|---|
| η_BA bits | log_2 B bits |

| 标记 | 索引 |
|---|---|
| η_T bits | log_2 S bits |

- $B$ 是缓存块大小，$N$ 是缓存中的块数，$K$ 是缓存相联度，$S$ 是组数（其中 $S = N/K$）

- 内存地址分解为块地址和块偏移

- 块地址进一步分解为标记和索引

- 在全相联情况下（即，$S = 1$），不存在索引

- 索引 $s$ 标识块 $i$ 可以放置的组（即，$s = \text{mod}(i, S)$）

## 第 i 组的缓存条目（针对 K 路组相联缓存）

| 有效 | 标记 | 数据 |
| :--- | :--- | :--- |
| $v_{i,0}$ | $t_{i,0}$ | $d_{i,0}$ |
| $v_{i,1}$ | $t_{i,1}$ | $d_{i,1}$ |
| $\vdots$ | $\vdots$ | $\vdots$ |
| $v_{i,K-1}$ | $t_{i,K-1}$ | $d_{i,K-1}$ |

- 需要确定是否有任何条目匹配标记和（如果不是全相联）索引

- 首先确定块可以放置的组：
  - 如果不是全相联，由索引确定
  - 否则，缓存只有一个组

- 然后在此组中查找匹配的标记

- 如果找到匹配项，则缓存命中；否则，缓存未命中

## 块替换

- 块替换策略：在未命中且没有未使用的缓存条目可用时，用于确定应替换哪个块（即，逐出）的策略

- 在直接映射缓存的情况下，只有一个可替换的块选择，因此在替换策略选择上没有自由度

- 在组相联或全相联缓存的情况下，在要替换的块上有一些选择

- 一些常用的替换策略包括：
  - 1. 随机
  - 2. 最近最少使用（LRU）
  - 3. 先进先出（FIFO）
  - 4. 近似 LRU

- 随机：要替换的块是随机选择的（通常使用伪随机数生成器）

- 最近最少使用（LRU）：最长时间未被使用的块被替换

- 先进先出（FIFO）：在缓存中停留时间最长的块被替换

- 写策略：用于处理对内存写入的策略

- 写策略有两个方面：
  - 1. 缓存命中策略（即，如何处理缓存命中）
  - 2. 缓存未命中策略（即，如何处理缓存未命中）

- 两种基本写命中策略：
  - 1. 写直达：信息同时写入缓存中的块和较低级内存中的块
  - 2. 写回：信息仅写入缓存中的块；修改的缓存块仅在被替换时才写入主内存

- 两种基本写未命中策略：
  - 1. 写分配（又称写时获取）：写未命中将块带入缓存，然后执行写命中操作
  - 2. 不写分配（又称写绕过）：写未命中仅更新较低级内存，缓存保持不变

- 通常，写直达与不写分配一起使用，写回与写分配一起使用

- 写直达始终与写缓冲区结合使用，以避免始终要等待较低级内存

## 缓存未命中

- **强制性未命中**（又称冷未命中）：由于地址第一次被访问而导致的未命中（无法避免；即使在无限大小的缓存中也会发生未命中）

- **容量未命中**：由于缓存不够大而导致的未命中（即，程序工作集远大于缓存容量，导致块被逐出缓存并随后再次访问）

- **冲突未命中**：由于相联度有限而导致的未命中（即，如果使用全相联缓存本可避免的未命中）；当太多块映射到同一组，导致内存位置映射到同一缓存条目时发生

- **一致性未命中**：由于在多处理器系统中为保持多个缓存一致（即，连贯）而进行的缓存刷新导致的未命中

- **真共享未命中**：由于多个线程共享缓存块中的相同数据而导致的一致性未命中

- **伪共享未命中**：由于线程访问恰好驻留在同一缓存块中的不同数据而导致的一致性未命中（即，缓存块在线程之间共享，但缓存块内的数据未共享）

## 虚拟内存

- 虚拟内存是一种内存管理技术，它将称为虚拟地址的地址映射到计算机内存中的物理地址

- 允许系统使用的内存量超过物理上可用的内存量

- 允许进程共享内存

- 提供内存保护

- 每个进程都有自己的虚拟地址空间

- 程序使用虚拟地址访问内存

- 内存管理单元（MMU）将虚拟地址翻译为物理地址





## 虚拟地址空间

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1685_0.png)

- 内存被分割为大小为 P 字节的页面（P 通常是 2 的幂）
- 物理地址空间由 M 个页面组成
- 虚拟地址空间由 N 个页面组成
- 虚拟地址空间通常至少与物理地址空间一样大（即，PN ≥ PM）
- 可以将虚拟地址空间中的页面任意映射到物理页面

### 地址转换

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1686_0.png)

- P 是页面大小
- 虚拟地址和物理地址都分解为页号和页偏移
- 地址转换只改变地址的页号部分
- 当虚拟地址转换为物理地址时，页偏移不变

### 转换后备缓冲区 (TLB)

- 地址转换是一个缓慢的过程
- 为了减少转换时间，使用一种称为转换后备缓冲区 (TLB) 的缓存
- TLB 缓存地址转换映射的信息

### 虚拟缓存和物理缓存

- 如果采用虚拟内存，就会出现内存缓存是否应使用虚拟寻址或物理寻址的问题
- 采用物理寻址的缓存称为**物理缓存**（或物理寻址缓存）
- 采用虚拟寻址的缓存称为**虚拟缓存**（或虚拟寻址缓存）
- 使用虚拟缓存和物理缓存的关键区别在于地址转换发生的位置：

```
CPU --(Virtual Address)--> TLB --(Physical Address)--> Physical Cache --(Physical Address)--> Memory
```

```
CPU --(Virtual Address)--> Virtual Cache --(Virtual Address)--> TLB --(Physical Address)--> Memory
```

- 访问物理缓存时，始终需要地址转换
- 访问虚拟缓存时，仅在缓存未命中时才需要地址转换

## 虚拟缓存与物理缓存

- 虚拟缓存的优势在于消除了缓存命中时的地址转换时间
- 虚拟缓存的劣势在于引入了众多复杂问题：
  - 相同的虚拟地址（在不同进程中）可以指向不同的物理地址（通常通过将进程 ID 添加到虚拟地址来解决，而不是在每次上下文切换时刷新缓存）
  - 两个不同的虚拟地址可以指向同一个物理地址，这称为别名（在直接映射缓存的情况下，别名通常通过限制地址映射使别名映射到同一缓存集来解决）

## 虚拟索引物理标记 (VIPT) 缓存

- 缓存访问需要标记和索引
- 在虚拟索引物理标记缓存中，索引源自虚拟地址，标记源自物理地址
- 虚拟索引物理标记缓存试图在接近虚拟缓存速度的同时实现物理缓存的简单性
- 回顾一下，页偏移不受地址转换影响
- 使用虚拟地址的页偏移部分（不受地址转换影响）来确定缓存的索引（即，选择缓存集）
- 这样做允许我们重叠标记读取和地址转换的执行
- 这种方法更快，但对缓存参数施加了一些限制
- 特别是，缓存中的集数不能超过每页的缓存块数（除非引入额外的复杂性）
- L1 缓存通常是虚拟索引且物理标记的

### VIPT 缓存示例

虚拟地址 (48 bits)
虚拟页号 (36 bits) | 虚拟页偏移 (12 bits)
缓存标记 (36 bits) | 缓存索引 (6 bits) | 缓存块偏移 (6 bits)
TLB
物理页号 (24 bit) | 物理页偏移 (12 bits)
缓存
缓存标记
缓存标记比较
缓存结果

- 48 位虚拟地址，36 位物理地址
- 64 字节缓存块
- 4 KB 页面大小
- L1 数据缓存：32 KB，8 路组相联，每组 64 个条目

- 命中率：命中缓存的内存访问占比
- 未命中率：未命中缓存的内存访问占比（1 - 命中率）
- 未命中惩罚：从内存层次结构较低层替换块到缓存所需的时间
- 命中时间：访问缓存内存的时间（包括标记比较）
- 平均内存访问时间 (AMAT)：
- AMAT = 命中时间 + 未命中率 · 未命中惩罚

- 64 位处理器，x86-64 指令集
- 36 位物理地址和 48 位虚拟地址
- 三级缓存层次结构；所有级别都使用 64 字节块大小；二级 TLB
- L1 缓存：
  - I 缓存：32 KB 4 路组相联；D 缓存：32 KB 8 路组相联；每个核心，伪 LRU 替换，虚拟索引且物理标记
- L2 缓存：
  - 256 KB，8 路组相联，每个核心，伪 LRU 替换，物理索引（和标记）
- L3 缓存：
  - 每个核心 2 MB，16 路组相联，伪 LRU 替换（带有有序选择算法），物理索引（和标记）
- 一级 TLB：
  - I TLB：128 个条目，4 路组相联，伪 LRU 替换；D TLB：64 个条目，4 路组相联，伪 LRU 替换
- 二级 TLB：
  - 512 个条目，4 路组相联，伪 LRU 替换，4 KB 页面大小

- 32 位处理器，ARM v7 指令集
- 32 位物理和虚拟地址
- 二级缓存层次结构；两个级别都使用 64 字节块大小
- L1 缓存：
  - 分离的 I 和 D 缓存；16 KB 或 32 KB 4 路组相联，使用路预测和随机替换；虚拟索引且物理标记
- 可选 L2 缓存：
  - 8 路组相联，128 KB 到 1 MB；物理索引且物理标记
- TLB：
  - 一对 TLB（I 和 D），每个都是全相联，具有 32 个条目和可变页面大小（4 KB、16 KB、64 KB、1 MB、16 MB）；替换采用轮询方式
  - TLB 未命中由硬件处理，硬件在内存中遍历页表结构

### 第 6.6.2 节

### 缓存高效算法

- 为了有效利用缓存，需要最大化局部性
- 可以对代码应用各种转换以提高局部性
- 算法可以是缓存感知或缓存无感知的
- 缓存感知：了解内存层次结构，例如缓存参数（如缓存大小、缓存块大小）
- 缓存无感知：不了解内存层次结构的具体细节

### 改善缓存效率的代码转换

- 可以对代码应用大量转换以改善空间和/或时间局部性
- 合并数组：使用聚合类型的数组而不是多个数组来改善空间局部性
- 循环交换：改变循环嵌套以按照内存中存储的顺序访问数据
- 循环融合：合并两个或多个具有相同循环和部分变量重叠的独立循环
- 分块：通过反复访问数据块来改善时间局部性

数组合并前：

```
constexpr int num_points = 32'768;
static double x[num_points]; // x coordinates
static double y[num_points]; // y coordinates
static double z[num_points]; // z coordinates
```

数组合并后：

```
constexpr int num_points = 32'768;
struct Point {
    double x; // x coordinate
    double y; // y coordinate
    double z; // z coordinate
};
static Point p[num_points];
```

- 特定点的 x、y 和 z 坐标很可能会一起被访问
- 使用聚合类型的数组而不是三个独立的数组，以改善空间局部性并减少潜在冲突

循环交换前：

```cpp
constexpr int n = 2'048;
static double a[n][n];
// ...
for (int j = 0; j < n; ++j) {
    for (int i = 0; i < n; ++i) {
        a[i][j] *= 2.0;
    }
}
```

循环交换后：

```cpp
constexpr int n = 2'048;
static double a[n][n];
// ...
for (int i = 0; i < n; ++i) {
    for (int j = 0; j < n; ++j) {
        a[i][j] *= 2.0;
    }
}
```

交换循环，使数组元素被连续访问而不是以大步长访问，以改善局部性并减少潜在冲突





## 循环融合前：

```
constexpr int n = 2'048;
static float a[n][n], b[n][n], c[n][n], d[n][n];
// ...
for (int i = 0; i < n; ++i) {
    for (int j = 0; j < n; ++j)
        {a[i][j] = b[i][j] * c[i][j];}
}
for (int i = 0; i < n; ++i) {
    for (int j = 0; j < n; ++j)
        {d[i][j] = a[i][j] + c[i][j];}
}
```

## 循环融合后：

```
constexpr int n = 2'048;
static float a[n][n], b[n][n], c[n][n], d[n][n];
// ...
for (int i = 0; i < n; ++i) {
    for (int j = 0; j < n; ++j) {
        a[i][j] = b[i][j] * c[i][j];
        d[i][j] = a[i][j] + c[i][j];
    }
}
```

合并循环以改善时间局部性（因为在每个最内层循环迭代中重复使用 a[i][j] 和 c[i][j]）

- 对于方阵 A 和 B，计算矩阵乘积 AB 并将结果加到矩阵 C 中

- 分块前：

```
template <class T, int N>
void naive_multiply(const T (&a)[N][N], const T (&b)[N][N],
                    T (&c)[N][N]) {
  for (int i = 0; i < N; ++i) {
    for (int j = 0; j < N; ++j) {
      double s = 0;
      for (int k = 0; k < N; ++k) {
        s += a[i][k] * b[k][j];
      }
      c[i][j] += s;
    }
  }
}
```

- 希望将计算划分为大小为 B x B 的块，其中 B 的选择使得每个块都能放入缓存
  - 分块后（阻塞因子为 B）：

```
template <int B, class T, int N>
void blocked_multiply(const T (&a)[N][N], const T (&b)[N][N],
    T (&c)[N][N]) {
  for (int kk = 0; kk < N; kk += B) {
    for (int jj = 0; jj < N; jj += B) {
      for (int i = 0; i < N; ++i) {
        for (int j = jj; j < std::min(jj + B, N); ++j) {
          double s = 0;
          for (int k = kk; k < std::min(kk + B, N); ++k) {
            s += a[i][k] * b[k][j];
          }
          c[i][j] += s;
        }
      }
    }
  }
}
```

- 使用分块进行计算可显著改善局部性
- 可能大幅减少缓存未命中
- 不幸的是，使用分块的代码可读性大大降低（即，更难以理解）

## 分块示例（续 2）

- 分块矩阵乘法的图形解释：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1703_0.png)

- 关键思想是将 b 的块载入缓存，充分利用后再丢弃

- 最内层循环对（即 j 和 k 的循环）将 a 的 1 x B 条带与 b 的 B x B 块相乘，并将结果累加到 c 的 1 x B 条带中

- 对 a 的引用具有：良好的空间局部性，因为在 k 的循环中连续访问元素；以及良好的时间局部性，因为在 j 的循环中每个条带连续被访问 B 次

- 对 b 的引用具有良好的时间局部性，因为在 i 的循环中整个块连续被访问 N 次

- 对 c 的引用具有良好的空间局部性，因为在 j 的循环中条带的每个元素依次被写入

## 缓存感知算法与缓存无知算法

- 缓存感知方法需要了解内存层次结构和缓存（例如，每一级缓存的缓存大小和缓存块大小），以便选择关键调优参数

- 通常，这种内存层次结构的知识难以以可靠的方式获得

- 此外，如果多个线程使用缓存（这会降低有效缓存大小），有效缓存大小可能与真实缓存大小有显著差异

- 如果调优参数选择不当，性能可能会非常差

- 相比之下，缓存无知方法：
  - 无需了解内存层次结构和缓存
  - 无需“神奇”的调优参数
  - 可有效自动调优
  - 自动处理多级缓存
  - 很好地适应多道程序环境

### 第 6.6.3 节

### 缓存无知算法

- 理想化缓存模型采用两级内存层次结构（即缓存和主存）

- 缓存大小为 M 字节

- 缓存块大小为 B 字节

- 缓存块数量为 N = M/B

- 如果对于某个足够大的常数 c' >= 1，有 N > c'B，则称缓存为“高缓存”（或者说，缓存块数量超过块大小）

- 理想缓存模型的假设：
  - 全相联
  - 最优替换策略（即，驱逐下一次访问将在最远未来发生的缓存块）
  - 高缓存

- 理想化模型仅是对现实世界缓存的粗略近似

- 现实世界的缓存通常不是全相联的，也从不采用最优替换策略（这需要非因果硬件）

- 然而，现实世界的缓存通常倾向于是高缓存

- 假设缓存大小为 $M$，块大小为 $B$，且有 $N = M/B$ 个条目

- 如果对于某个足够大的常数 $c' \ge 1$，有 $N > c'B$，则称缓存为高缓存；否则称为短缓存

- 本质上，高缓存属性确保 $N$ 超过 $B$ 的幅度足够大，以至于任何（可能不连续的）大小为 $D$ 的数据在 $D \le M$ 时都保证能放入缓存

- 也就是说，如果某些数据的大小不超过缓存大小，那么该数据必须能放入缓存

- 对于短缓存，情况并非如此

- 例如，较大数组中按行主序存储的 $n \times n$ 元素块，即使 $n^2 < M$，也不一定能放入缓存

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1707_0.png)

## 关于最优替换策略假设的评论

- 对理想化缓存模型中最优替换策略假设的有效性提出质疑是合理的

- Sleator 和 Tarjan (1985) 已表明，LRU 替换策略的摊销成本在最优替换策略的常数因子范围内

- 假设某算法在大小为 M 的理想缓存上产生 Q 次缓存未命中

- 那么，在使用 LRU 替换策略的大小为 2M 的全相联缓存上，最多产生 2Q 次缓存未命中

- 因此，在常数因子范围内，LRU 替换与最优替换一样好

- 这意味着，对于渐近分析，可以根据方便假设最优替换或 LRU 替换

- 从这个意义上说，最优替换策略的假设是相当合理的

- 在使用理想化缓存模型分析算法时，通常我们关心：
  - 工作量 W（普通运行时间）
  - 缓存未命中次数 Q

- 缓存无知算法通常基于分治法

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1710_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1710_1.png)

- 缓存块可容纳 $B$ 个数组元素

- 考虑按顺序扫描数组的 $N$ 个元素（例如，计算和或最小值/最大值）

- 需要 $\Theta(N)$ 的工作量（假设每个元素的工作量为 $O(1)$）

- 在内存中连续存储的 $N$ 个元素的扫描会产生 $\lceil N/B \rceil + 1$ 或 $\lceil N/B \rceil$ 次缓存未命中（即 $\Theta(N/B)$ 次缓存未命中）

- 由于任意对齐，可能需要比 $\lceil N/B \rceil$ 多一次缓存未命中

- 缓存无知且最优

## 数组反转

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1711_0.png)

- 缓存块可容纳 \( B \) 个数组元素

- 考虑反转 \( N \) 元素数组 \( a \) 的元素

- 使用两个并行扫描，一个从数组的每一端开始，每一步交换两个对应的元素

- 对于 \( i \) 在 \( 0, 1, \dots, \lfloor N/2 \rfloor - 1 \) 中，交换 \( a[i] \) 和 \( a[N - 1 - i] \)

- 需要 \( \Theta(N) \) 的工作量

- 会产生 \( \lceil N/B \rceil + 1\) 或 \( \lfloor N/B \rfloor \) 次缓存未命中，假设至少有两个块能放入缓存（即 \( \Theta(N/B) \) 次缓存未命中）

- 缓存无知且最优

朴素矩阵转置代码具有以下形式：

```
template <class T, int M, int N>
void transpose(const T (&a)[M][N], T (&b) [N][M]) {
    for (int i = 0; i < M; ++i) {
        for (int j = 0; j < N; ++j) {
            b[j][i] = a[i][j];
        }
    }
}
```

- 数组按行主序存储

- 虽然 a 中的数据被顺序访问，但 b 中的数据以大步长访问

- 如果 b 的行数足够多，访问 b 时会产生许多不必要的缓存未命中



![](img/da2ec4e77cea642206efbf3f8d9a5caf_1713_0.png)

- 需要 $\Theta(mn)$ 次工作（这是最优的）
- 在最内层循环中，对 $b$ 的访问可能使用很大的步长
- 对 $b$ 的步长访问可能导致大量缓存未命中
- 如果无法同时将 $b$ 的整列的所有块保留在缓存中，则每次访问 $b$ 都会未命中
- 在这种情况下，最多有 $\lceil mn/L \rceil + 1 + mn$ 次缓存未命中
- 任何矩阵转置算法都必须访问 $a$ 的所有 $mn$ 个元素和 $b$ 的所有 $mn$ 个元素，这最多会导致 $2(\lceil mn/L \rceil + 1)$ 次缓存未命中
- 朴素矩阵转置比此多出 $mn$ 次缓存未命中

## 缓存无关矩阵转置

- 给定 \( m \times n \) 矩阵 \( A \) 和 \( n \times m \) 矩阵 \( B \)，将 \( A^T \) 放入 \( B \)
- 基于分治策略
- 算法将维度 \( m \) 和 \( n \) 中较大的一半对半划分，并递归
- 如果 \( m = \max\{m, n\} \)（即 \( A \) 中行数最大）：
  \( A = [A_1 \quad A_2], \quad B = \begin{bmatrix} B_1 \\ B_2 \end{bmatrix} \)
- 如果 \( n = \max\{m, n\} \)（即 \( A \) 中列数最大）：
  \( A = \begin{bmatrix} A_1 \\ A_2 \end{bmatrix}, \quad B = [B_1 \quad B_2] \)
- 从概念上讲，递归的基本情况发生在 \( m = n = 1 \) 时
- 在实践中，提前停止递归

## 缓存无关矩阵转置示例

[a11 a12; a21 a22], [b11 b12; b21 b22]

[a11 | a12], [b11 / b21]

[a21 | a22], [b12 / b22]

[a11], [b11]

[a12], [b21]

[a21], [b12]

[a22], [b22]

## 缓存无关矩阵转置：性能

- 令 $L$ 表示每个缓存块中的数组元素数量
- 对于 $m \times n$ 矩阵，缓存无关矩阵转置算法：
  - 需要 $\Theta(mn)$ 次工作
  - 导致 $\Theta(1 + mn/L)$ 次缓存未命中
- 任何矩阵转置算法都必须写入 $mn$ 个不同的元素，这些元素至少占据 $\lceil mn/L \rceil = \Omega(1 + mn/L)$ 条缓存行
- 因此，缓存无关算法在渐进意义上是最优的

## 朴素矩阵乘法

朴素矩阵乘法代码具有以下形式：

```
template <class T, int m, int n, int p>
void multiply(const T (&a) [m][n], const T (&b) [n][p],
              T (&c) [m][p]) {
  for (int i = 0; i < m; ++i) {
    for (int j = 0; j < p; ++j) {
      T sum = T(0);
      for (int k = 0; k < n; ++k) {
        sum += a[i][k] * b[k][j];
      }
      c[i][j] = sum;
    }
  }
}
```

- 数组按行主序存储
- 在最内层循环中，b 的访问可能使用很大的步长，这会带来问题
- 在次内层循环中，a 的某一行被连续访问 p 次，如果该行无法放入缓存，这会带来问题
- 在较大的矩阵情况下，很可能导致许多不必要的缓存未命中

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1718_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1718_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1718_2.png)

- 缓存块存储 B 矩阵的元素
- 最内层循环（k 变化的循环）计算 a 的第 i 行与 b 的第 k 列的点积，得到 c 的第 (i, j) 个元素
- 次内层循环（遍历 j）更改用于与 a 的第 i 行进行点积的 b 的列（重复使用 a 的第 i 行 p 次）
- 需要 Θ(mnp) 次工作，在方阵情况下为 Θ(n³)
- 假设 a 的行和 b 的列无法同时放入缓存，算法会导致 Θ(mnp/B + n²p/B + mp/B) 次缓存未命中，在方阵情况下为 Θ(n³/B)

## 缓存无关矩阵乘法

- 给定 \( m \times n \) 矩阵 \( A \) 和 \( n \times p \) 矩阵 \( B \)，计算 \( AB \)
- 基于分治策略
- 算法将三个维度 \( m, n, p \) 中最大的一半对半划分，并递归
- 如果 \( m = \max\{m, n, p\} \)（即 \( A \) 中行数最大）：
  \( AB = \begin{bmatrix} A_1 \\ A_2 \end{bmatrix} B = \begin{bmatrix} A_1 B \\ A_2 B \end{bmatrix} \)
- 如果 \( n = \max\{m, n, p\} \)（即 \( A \) 的列数和 \( B \) 的行数最大）：
  \( AB = \begin{bmatrix} A_1 & A_2 \end{bmatrix} \begin{bmatrix} B_1 \\ B_2 \end{bmatrix} = A_1 B_1 + A_2 B_2 \)
- 如果 \( p = \max\{m, n, p\} \)（即 \( B \) 中列数最大）：
  \( AB = A \begin{bmatrix} B_1 & B_2 \end{bmatrix} = \begin{bmatrix} AB_1 & AB_2 \end{bmatrix} \)
- 从概念上讲，递归的基本情况发生在 \( m = n = p = 1 \) 时，此时两个元素相乘并加入结果矩阵
- 但在实践中，在更高层级停止递归

## 缓存无关矩阵乘法（示例）

\begin{bmatrix} c_{11} & c_{12} \\ c_{21} & c_{22} \end{bmatrix} = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}

[c_{11} \quad c_{12}] = [a_{11} \quad a_{12}] \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}

[c_{21} \quad c_{22}] = [a_{21} \quad a_{22}] \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}

[c_{11}] = [a_{11} \mid a_{12}] \begin{bmatrix} b_{11} \\ b_{21} \end{bmatrix}
[c_{12}] = [a_{11} \mid a_{12}] \begin{bmatrix} b_{12} \\ b_{22} \end{bmatrix}
[c_{21}] = [a_{21} \mid a_{22}] \begin{bmatrix} b_{11} \\ b_{21} \end{bmatrix}
[c_{22}] = [a_{21} \mid a_{22}] \begin{bmatrix} b_{12} \\ b_{22} \end{bmatrix}

[c_{11}] += [a_{11}][b_{11}]
[c_{11}] += [a_{12}][b_{21}]
[c_{12}] += [a_{11}][b_{12}]
[c_{12}] += [a_{12}][b_{22}]
[c_{21}] += [a_{21}][b_{11}]
[c_{21}] += [a_{22}][b_{21}]
[c_{22}] += [a_{21}][b_{12}]
[c_{22}] += [a_{22}][b_{22}]

- 将 \( m \times n \) 矩阵乘以 \( n \times p \) 矩阵：
  - 需要 \(\Theta(mnp)\) 次工作
  - 导致 \(\Theta \left( m + n + p + \frac{1}{L}(mn + np + mp) + \frac{1}{BM^{1/2}}mnp \right)\) 次缓存未命中
- 将两个方阵相乘（即 \( m = n = p \)）：
  - 需要 \(\Theta(n^3)\) 次工作
  - 导致 \(\Theta \left( \frac{1}{BM^{1/2}}n^3 \right)\) 次缓存未命中
- Hong 和 Kung（1981）已证明这是矩阵乘法缓存未命中的最优界
- 因此，缓存无关算法是最优的

- 给定两个 \( n \times n \) 矩阵 \( A \) 和 \( B \)，其中 \( n \) 是 2 的幂，计算 \( C = AB \)
- 基于分治的方法
- 将 \( A, B \) 和 \( C \) 分区为大小相等的块矩阵：
  \( A = \begin{bmatrix} A_{1,1} & A_{1,2} \\ A_{2,1} & A_{2,2} \end{bmatrix}, \quad B = \begin{bmatrix} B_{1,1} & B_{1,2} \\ B_{2,1} & B_{2,2} \end{bmatrix}, \quad C = \begin{bmatrix} C_{1,1} & C_{1,2} \\ C_{2,1} & C_{2,2} \end{bmatrix} \)
- 定义（仅使用 7 次矩阵乘法，而非 8 次）：
  \( M_1 = (A_{1,1} + A_{2,2})(B_{1,1} + B_{2,2}), \quad M_2 = (A_{2,1} + A_{2,2})B_{1,1}, \)
  \( M_3 = A_{1,1}(B_{1,2} - B_{2,2}), \quad M_4 = A_{2,2}(B_{2,1} - B_{1,1}), \)
  \( M_5 = (A_{1,1} + A_{1,2})B_{2,2}, \quad M_6 = (A_{2,1} - A_{1,1})(B_{1,1} + B_{1,2}), \)
  \( M_7 = (A_{1,2} - A_{2,2})(B_{2,1} + B_{2,2}) \)
- 可按如下方式计算 \( C \)：
  \( C_{1,1} = M_1 + M_4 - M_5 + M_7, \quad C_{1,2} = M_3 + M_5, \)
  \( C_{2,1} = M_2 + M_4, \quad C_{2,2} = M_1 - M_2 + M_3 + M_6 \)
- Strassen 矩阵乘法算法在缓存无关意义上是最优的

## 离散傅里叶变换（DFT）

- n 个复数组成的向量 x 的离散傅里叶变换（DFT）是 n 个复数组成的向量 y，由以下公式给出
  \( y(i) = \sum_{j=0}^{n-1} x(j)\omega_n^{-ij} \quad \text{where } \omega_n = e^{2\pi\sqrt{-1}/n} \)
- 对于 n 的任意分解 n = n_1 n_2，有
  \( y(i_1 + i_2 n_1) = \sum_{j_2=0}^{n_2-1} \left[ \left( \sum_{j_1=0}^{n_1-1} x(j_1 n_2 + j_2) \omega_{n_1}^{-i_1 j_1} \right) \omega_n^{-i_1 j_2} \right] \omega_{n_2}^{-i_2 j_2} \)
- 在上述方程中，内层和外层求和均为 DFT
- 在操作上，上述方程指定的计算可以通过以下步骤执行：
  - 1 计算 n_2 个大小为 n_1 的 DFT（即内层求和）
  - 2 将结果乘以因子 $\omega_n^{-i_1 j_2}$（称为旋转因子）
  - 3 计算 n_1 个大小为 n_2 的 DFT（即外层求和）





- “six-step” 变体的 Cooley-Tukey FFT 算法
- 想要计算 n 个元素的数组 x 的（一维）FFT，其中 n 是合数，且最好是 2 的幂
- FFT 原地计算（即，输出在 x 中）
- 算法包含以下步骤（按顺序）：

1. 将 n 分解为 n = n1n2，其中 n1 尽可能接近 √n
2. 将输入向量 x 视为行主序 n1 × n2 矩阵 A，并使用缓存无感知转置算法将 A 转置到辅助数组 B，然后将 B 复制回 A
3. 内部求和对应于转置矩阵 n2 行的 DFT；递归计算 n2 个大小为 n1 的 DFT
4. 用旋转因子乘以 A
5. 原地转置 A，以便下一阶段的输入位于连续位置
6. 递归计算矩阵行的 n1 个 DFT
7. 原地转置 A 以生成输出数组 x，其中元素按正确顺序排列

- 可通过归纳法证明该算法需要 $O(n \log_2 n)$ 的工作量
- 缓存块容纳数组的 $L$ 个元素
- $Z$ 缓存大小以数组元素大小为单位
- 可证明该算法会产生 $O(1 + (n/L)(1 + \log_Z n))$ 次缓存未命中
- 前述缓存未命中结果对于 Cooley-Tukey 算法是渐近最优的，当 n 为 2 的精确幂时，与 Hong 和 Kung 的下界相匹配

### 第 6.6.4 节

## 参考文献

1. H. Prokop. 缓存无感知算法。硕士论文，麻省理工学院电气工程与计算机科学系，美国马萨诸塞州剑桥市，1999年6月。

2. E. D. Demaine. 缓存无感知算法与数据结构。载于 EEF 大规模数据集暑期学校讲义，BRICS，丹麦奥胡斯大学，2002年6月。

3. M. Frigo, C. E. Leiserson, H. Prokop, and S. Ramachandran. 缓存无感知算法。ACM 算法期刊，8(1):4:1–4:22，2012年1月。

4. J. Hennessy 和 D. A. Patterson. 计算机体系结构——定量方法。Morgan-Kaufmann，美国加利福尼亚州旧金山，第4版，2007年。

[5] D. H. Bailey. 外部或分层内存中的 FFT。超级计算机期刊，4:23–35，1990年。

[6] J. S. Vitter 和 E. A. M. Shriver. 并行内存算法，II：分层多级内存。Algorithmica，12:148–169，1994年。

[7] P. Kumar. 缓存无感知算法。载于内存层次结构算法，第192–212页。Springer Verlag，2003年。

[8] V. Strassen. 高斯消元不是最优的。Numerische Mathematik，13(4):354–356，1969年8月。

[9] D. D. Sleator 和 R. E. Tarjan. 列表更新和分页规则的摊销效率。ACM 通讯，28(2):202–208，1985年2月。

10. J.-W. Hong 和 H. T. Kung. I/O 复杂度：红蓝卵石游戏。载于 ACM 计算理论研讨会论文集，第326–333页，美国威斯康星州密尔沃基，1981年。

11. B. Jacob 和 T. Mudge. 当代微处理器中的虚拟内存。IEEE Micro，18(4):60–75，1998年7月。

12. S. Chatterjee 和 S. Sen. 缓存高效的矩阵转置。载于 IEEE 高性能计算机体系结构国际研讨会论文集，法国图卢兹，2000年。

13. J. W. Cooley 和 J. W. Tukey. 复杂傅里叶级数机器计算算法。计算数学，19:297–301，1965年。

## 第 6.7 节

## 向量化

### 第 6.7.1 节

### 向量处理

- 向量处理器具有可以对称为向量的一维数据数组进行操作的指令集
- 向量处理起源于早期的超级计算机
- 该方法多年来已得到显著改进
- 试图利用数据级并行性
- 大多数现代处理器提供一定程度的向量处理功能

| 两个操作数的标量操作 | | 两个操作数的向量操作 | | | | |
|---|---|---|---|---|---|---|
| a | 第一个操作数 | a0 | a1 | ... | aL-1 | 第一个操作数 |
| op | | op | | | | |
| b | 第二个操作数 | b0 | b1 | ... | bL-1 | 第二个操作数 |
| ↓ | | ↓ | | | | |
| a op b | 结果 | a0 op b0 | a1 op b1 | ... | aL-1 op bL-1 | 结果 |

- 标量指令的每个操作数都是单个值
- 向量指令的每个操作数都是称为向量的 L 个值的集合
- L 称为向量长度
- 相同的操作应用于向量的每个 L 个元素
- 操作可能，例如为：加载/存储、算术操作、逻辑操作、比较、转换操作或混洗操作

- 向量处理的两种基本方法：

  1. 向量-内存架构
  2. 向量-寄存器架构

- 向量-内存架构：

  - 对于所有向量操作，操作数从主内存获取，结果写回主内存
  - 包括 20 世纪 80 年代中期之前的早期向量机器
  - 现代处理器中不再广泛使用（如果有的话）
  - 向量操作的启动时间较长

- 向量-寄存器架构：

  - 对于除加载和存储以外的所有向量操作，操作数从向量寄存器读取并写回向量寄存器
  - 由大多数支持向量操作的现代处理器使用

### 向量-寄存器架构

- 向量寄存器是相同类型的 N 个元素的集合，每个元素的大小为 M 位
- N 称为向量长度
- 向量寄存器大小 NM 通常为 128 到 512
- 向量处理的优势：

  - 可能实现 N 倍的加速比
  - 相对于其他提高性能的方法（例如更宽的超标量或更高的时钟频率），通常更节能
  - 代码大小可能更小，因为单条指令可以执行多个操作

- 现代高性能 CPU 架构具有专用指令，用于利用循环中的并行性
- 通常称为单指令多数据流（SIMD）扩展
- 同时对宽向量寄存器的多个元素进行操作
- 通过向量化因子减少循环的运行时迭代次数
- 需要复杂的分析和启发式方法，以便就向量化的安全性和盈利能力做出良好决策
- 将循环中每个操作从标量类型扩展为向量类型
- 将相同操作并行应用于打包到大寄存器中的多个数据项（例如，64、128、256、512 位）
- 特别适用于具有高度数据级并行性的算法，例如通常在多媒体系统、图形以及图像/视频/音频处理中发现的算法

### Intel x86/x86-64 流式 SIMD 扩展（SSE）

- 流式 SIMD 扩展（SSE）是 Intel x86/x86-64 指令集架构的一组向量扩展（即 SSE、SSE2、SSE3、SSSE3、SSE4.1 和 SSE4.2）

- 总体而言，SSE 家族添加了：

  - 对于 x86：8 个 128 位向量寄存器，称为 XMM0 到 XMM7
  - 对于 x86-64：16 个 128 位向量寄存器，称为 XMM0 到 XMM15

- 每个向量寄存器可用于保存：

  - 16 个 8 位字节
  - 8 个 16 位整数
  - 4 个 32 位整数
  - 2 个 64 位整数
  - 4 个 32 位单精度浮点数
  - 2 个 64 位双精度浮点数

高级向量扩展（AVX）是基于 SSE 的 Intel x86/x86-64 指令集架构的一组向量扩展（即 AVX、AVX2 和 AVX-512）

AVX 将 SSE 的 16 个向量寄存器从 128 位扩展到 256 位

将向量寄存器重命名为 x86 的 YMM0 到 YMM7 以及 x86-64 的 YMM0 到 YMM15

每个 256 位向量寄存器可用于保存：

- 32 个 8 位字节
- 16 个 16 位整数
- 8 个 32 位整数
- 4 个 64 位整数
- 8 个 32 位单精度浮点数
- 4 个 64 位双精度浮点数

AVX-512 将向量寄存器扩展到 512 位





## ARM NEON

- NEON 是 ARM Cortex-A 系列和 Cortex-R52 处理器的向量扩展
- 16 个 128 位向量寄存器
- NEON 指令在向量的所有车道上执行相同的操作
- 向量寄存器可容纳：
  - 16 个 8 位字符
  - 8 个 16 位整数
  - 4 个 32 位整数
  - 2 个 64 位整数
  - 8 个 16 位浮点数（仅限 Armv8.2-A）
  - 4 个 32 位浮点数
  - 2 个 64 位浮点数（仅限 Armv8-A/R）

- 在 Linux 系统上，处理器信息可在 /proc/cpuinfo 中找到
- 处理器对向量操作的支持级别可通过检查此文件中的各种处理器标志/特性来确定
- 在 Intel x86/x86-64 系统上，查找标志/特性：
  - mmx, sse, sse2, sse3, sse4_1, sse4_2, avx, avx2
- 在 ARM 系统上，查找标志/特性：
  - neon

### Section 6.7.2

### 代码向量化

- 考虑函数中的循环：

```
void axpy(float a, float* x, float y, int n) {
    for (int i = 0; i < n; ++i) {
        x[i] = a * x[i] + y;
    }
}
```

- 循环向量化：上述循环体中的标量计算可以分组，以允许使用向量操作

- 考虑基本块中的代码：

```
a = b + c * d;
e = f + g * h;
i = j + k * l;
m = n + o * p;
```

- 基本块向量化：前面代码中的四条语句遵循相似模式，可以分组在一起以允许使用向量操作

- 可以将循环向量化视为循环展开

- 考虑以下循环，为简单起见，假设 n 是 4 的倍数：

```
for (int i = 0; i < n; ++i) {c[i] = a[i] + b[i];}
```

- 可以部分展开循环以获得以下内容，其中新循环的每次迭代对应原循环的 4 次迭代：

```
for (int i = 0; i < n; i += 4) {
    c[i + 0] = a[i + 0] + b[i + 0]; // iteration i
    c[i + 1] = a[i + 1] + b[i + 1]; // iteration i + 1
    c[i + 2] = a[i + 2] + b[i + 2]; // iteration i + 2
    c[i + 3] = a[i + 3] + b[i + 3]; // iteration i + 3
}
```

- 新循环体中的代码可以映射到向量寄存器 v0、v1 和 v2 上的长度为 4 的向量操作：
  - 1. 将 a[i] 到 a[i + 3] 加载到 v0
  - 2. 将 b[i] 到 b[i + 3] 加载到 v1
  - 3. 将 v0 和 v1 相加，将结果写入 v2
  - 4. 将 v2 存储到 c[i] 到 c[i + 3]

- 使用非标准 C++ 语法，向量化循环可以表示为：

```
for (int i = 0; i < n; i += 4)
{c[i : i + 3] = a[i : i + 3] + b[i : i + 3];}
```

- 可以采用多种向量化方法：
  - 1. 自动向量化
    - 当编译器认为既安全又有利时，会自动向量化代码
  - 2. 带编译器提示的自动向量化
    - 向源代码添加注释以指导自动向量化
  - 3. 显式指令
    - 向源代码添加特殊指令以控制向量化（例如，OpenMP、Cilk Plus）
  - 4. 使用向量数据类型进行计算
    - 使用编译器提供的特殊向量类型
  - 5. 编译器内置函数
    - 使用编译器提供的特殊低级函数
  - 6. 内联汇编语言
    - 通过使用汇编语言直接使用 SIMD 指令

- 上述方法按使用难度递增和程序员控制程度递增的顺序列出

## 自动向量化

- 向量化代码的最简单方法是让编译器自动完成
- 称为自动向量化
- 大多数编译器都支持自动向量化
- 自动向量化的优点：
  - 易于使用
  - 不易出错（除非编译器有 bug，否则没有 bug）
  - 有时编译器可能能够更好地判断向量化是否有益
- 但是，编译器在向量化代码时必须非常保守
- 编译器不能以改变代码行为的方式转换代码
- 不幸的是，编译器通常没有足够的代码行为知识来很好地执行向量化（或根本无法执行）

- GCC 支持自动向量化
- GCC 有两个向量化器：
  - 1. 循环向量化器
  - 2. 基本块向量化器
- 当优化级别至少为 3 时（通过 -O 选项指定优化级别），两个向量化器均默认启用
- GCC 从 GCC 6.1 开始完全支持 C/C++ 的 OpenMP 4.5（但不支持 Fortran），并从 GCC 4.9.1 开始完全支持 OpenMP 4.0

- `-ftree-vectorize` 和 `-fno-tree-vectorize`
  分别启用和禁用所有向量化
- `-ftree-loop-vectorize` 和 `-fno-tree-loop-vectorize`
  分别启用和禁用循环向量化器
- `-ftree-slp-vectorize` 和 `-fno-tree-slp-vectorize`
  分别启用和禁用基本块向量化器
- `-fopt-info-vec-optimized`
  启用标识代码中成功应用向量化的位置的备注
- `-fopt-info-vec-missed`
  启用标识代码中无法应用向量化的位置的备注
- `-march=native`
  使用本地 CPU 支持的指令
  要查看 `-march=native` 启用了哪些标志，请使用：
  `g++ -march=native -Q --help=target`

## 与向量化相关的 GCC 编译器选项（续）

- `-fopenmp`
  - 启用 OpenMP 支持（需要 GOMP 库）
- `-fopenmp-simd`
  - 启用 OpenMP SIMD 支持（不需要运行时库）
- `-S`
  - 仅生成汇编语言输出（而不是目标代码）
- `-fverbose-asm`
  - 启用生成更详细的汇编语言输出（例如，编译器版本和命令行选项、与汇编指令关联的源代码行、关于哪些高级表达式对应各种汇编指令操作数的提示）

## Clang 编译器和向量化

- Clang 支持自动向量化
- Clang 有两个向量化器：
  - 1. 循环向量化器
  - 2. 超字级并行（SLP）向量化器
- 循环向量化器扩展循环中的指令以对多个连续迭代进行操作（即执行循环向量化）
- SLP 向量化器将相似的独立标量指令组合为向量指令
- 当优化级别至少为 1 时（通过 -O 选项指定优化级别），循环和 SLP 向量化器均默认启用
- Clang 从 Clang 3.9 开始支持 OpenMP 4.5 的所有非卸载功能

- `-fvectorize` 和 `-fno-vectorize`
  分别启用和禁用循环向量化器
- `-fslp-vectorize` 和 `-fno-slp-vectorize`
  分别启用和禁用 SLP 向量化器
- `-fslp-vectorize-aggressive`
  在 SLP 向量化器中启用更激进的向量化
- `-Rpass=loop-vectorize`
  启用标识成功向量化的循环的备注
- `-Rpass-missed=loop-vectorize`
  启用标识向量化失败的循环并指示是否指定了向量化的备注
- `-Rpass-analysis=loop-vectorize`
  启用标识导致向量化失败的语句的备注
- `-fopenmp`
  启用 OpenMP 支持（需要 OMP 库）
- `-S`
  仅生成汇编语言输出（而不是目标代码）

## 评估向量化代码的质量

- 要评估编译器生成的向量化代码的质量，查看编译器生成的汇编代码通常非常有帮助
- 快速检查汇编代码通常可以清楚地表明特定代码部分的向量化程度如何
- 大多数编译器都提供将汇编源作为编译输出（而不是目标代码）的选项
- 为了帮助定位与特定 C++/C 源代码部分（例如循环）对应的汇编源，可以使用 asm 向汇编代码注入注释

- 示例：

```
float innerprod(float* a, float* b, int n) {
    float result = 0.0f;
    asm volatile ("# loop start");
    for (int i = 0; i < n; ++i) {result += a[i] * b[i];}
    asm volatile ("# loop end");
    return result;
}
```





## 评估向量化代码质量（续）

```
1    .file "inner_product_1.cpp"
2    .text
3    .globl _Z9innerprodPfS_i
4    .type _Z9innerprodPfS_i, @function
5    _Z9innerprodPfS_i:
6    .LFB0:
7    .cfi_startproc
8    #APP
9    # 3 "inner_product_1.cpp" 1
10    # loop start
11    # 0 "" 2
12    #NO_APP
13    xorl %eax, %eax
14    vxorps %xmm0, %xmm0, %xmm0
15    .L3:
16    cmpl %eax, %edx
17    jle .L2
18    vmovss (%rdi,%rax,4), %xmm1
19    vfmadd231ss (%rsi,%rax,4), %xmm1, %xmm0
20    incq %rax
21    jmp .L3
22    .L2:
23    #APP
24    # 5 "inner_product_1.cpp" 1
25    # loop end
26    # 0 "" 2
27    #NO_APP
28    ret
29    .cfi_endproc
```

- 为了让编译器更有效地执行自动向量化，可以向编译器提供提示
- 在代码中放置注释，向编译器提供额外信息以指导向量化
- 注释通常提供编译器无法自行合理推断但对向量化决策至关重要的信息
- 这种方法相对容易使用，因为编译器仍然完成大部分工作
- 但是，必须小心向编译器提供正确信息；否则，编译器可能生成错误代码

## 向量化的障碍

- 向量化存在诸多障碍：
  - 数据依赖
  - 控制流依赖
  - 别名
  - 非连续内存访问
  - 数据未对齐

- 通过消除这些障碍，编译器可以更有效地执行自动向量化

### 数据依赖与向量化

- 与顺序情况相比，向量化改变了计算顺序
- 改变计算顺序可能产生不同结果
- 如果这样做会改变计算结果，则不能用向量化版本替换顺序循环
- 需要考虑展开循环操作的独立性，这取决于向量化因子
- 三种数据依赖类型：
  1. 流依赖（读后写）
  2. 输出依赖（写后写）
  3. 反依赖（写后读）
- 流依赖和输出依赖是向量化最关注的

### 流依赖

- 流依赖（也称为读后写依赖）是一种数据依赖，当变量在循环的一次迭代中被写入，并在后续迭代中被读取时发生
- 依赖距离是变量读取和写入发生的迭代编号之差
- 依赖距离为 1 的流依赖示例：
  `for (int i = 1; i < n; ++i)`
  `{a[i] = a[i - 1] + 1;}`
- 如果依赖距离小于向量化因子，则无法保证向量化循环产生与顺序版本相同的结果

### 流依赖示例

考虑对以下循环进行向量化，向量化因子为 4：
```cpp
for (int i = 1; i < n; ++i)
{a[i] = a[i - 1] + b[i];}
```

该循环在 a[i-1] 上表现出流依赖（即读后写）
（依赖距离 1）

部分展开形式的循环（假设迭代次数是 4 的倍数）：
```cpp
for (int i = 1; i < n; i += 4) {
 a[i + 0] = a[i - 1] + b[i + 0];
 a[i + 1] = a[i + 0] + b[i + 1];
 a[i + 2] = a[i + 1] + b[i + 2];
 a[i + 3] = a[i + 2] + b[i + 3];
}
```

向量化形式的循环（假设迭代次数是 4 的倍数）：
```cpp
for (int i = 1; i < n; i += 4)
{a[i : i + 3] = a[i - 1 : i + 2] + b[i : i + 3];}
```

向量化循环并不总是产生与顺序循环相同的结果
（由于依赖距离为 1 的流依赖）

因此，向量化因子为 4 时，该循环不合法进行向量化

假设：
```cpp
constexpr int n = 5;
int a_data[n] = {-1, -2, -3, -4, -5};
int b_data[n] = {0, 1, 2, 3, 4};
int* a = a_data;
int* b = b_data;
```

顺序循环：
```cpp
for (int i = 1; i < n; ++i) {
    a[i] = a[i - 1] + b[i]
}
```

循环迭代的计算：

| i | a[i - 1] | b[i] | a[i] |
|---|---|---|---|
| 1 | -1 | 1 | 0 |
| 2 | 0 | 2 | 2 |
| 3 | 2 | 3 | 5 |
| 4 | 5 | 4 | 9 |

循环终止后，a 指向的数组包含：
{-1, 0, 2, 5, 9}

再次假设：

```cpp
constexpr int n = 5;
int a_data[n] = {-1, -2, -3, -4, -5};
int b_data[n] = {0, 1, 2, 3, 4};
int* a = a_data;
int* b = b_data;
```

向量化循环：

```cpp
for (int i = 1; i < n; i += 4) {
  a[i : i + 3] = a[i - 1 : i + 2] + b[i : i + 3];
}
```

循环迭代的计算：

| i | a[i - 1 : i + 2] | b[i : i + 3] | a[i : i + 3] |
|---|---|---|---|
| 1 | {-1, -2, -3, -4} | {1, 2, 3, 4} | {0, 0, 0, 0} |

循环终止后，a 指向的数组包含：
{-1, 0, 0, 0, 0}

考虑使用向量化因子 4 对以下循环进行向量化：
```
for (int i = 5; i < n; ++i)
{a[i] = a[i - 5] + b[i];}
```

该循环在 a[i-5] 上表现出流依赖（即读后写）（依赖距离 5）

部分展开形式的循环（假设迭代次数是 4 的倍数）：
```
for (int i = 5; i < n; i += 4) {
    a[i + 0] = a[i - 5] + b[i + 0];
    a[i + 1] = a[i - 4] + b[i + 1];
    a[i + 2] = a[i - 3] + b[i + 2];
    a[i + 3] = a[i - 2] + b[i + 3];
}
```

向量化形式的循环（假设迭代次数是 4 的倍数）：
```
for (int i = 5; i < n; i += 4)
{a[i : i + 3] = a[i - 5 : i - 2] + b[i : i + 3];}
```

向量化循环将始终产生与顺序循环相同的结果，因为在向量化循环的单次迭代中不会发生流依赖

向量化因子为 4 时，该循环合法进行向量化

### 输出依赖

- 输出依赖（也称为写后写依赖）是一种数据依赖，当同一变量在多个迭代中被写入时发生

- 输出依赖示例：

```
for (int i = 0; i < n; ++i)
{a[i % 2] = b[i] + c[i];}
```

- 通常对具有输出依赖的循环进行向量化是不安全的

### 控制流依赖与向量化

- 控制流依赖可能导致向量中不同元素的不同操作

- 考虑以下函数中的循环：

```cpp
void func(float* a, float* b, int n) {
for (int i = 0; i < n; ++i) {
a[i] = (a[i] > 1.0) ? a[i] / b[i] : a[i];
}
}
```

- 代码对 a[i] 具有控制流依赖（代码行为取决于条件 a[i] > 1.0）

- 优秀的编译器可能能够向量化上述函数

- 但是，当控制流依赖变得更加复杂时，向量化极难或不可能执行

- 因此，最好避免控制流依赖

- 当同一内存位置可以通过不同名称访问时，即发生别名

- 别名示例：
  - 代码：

```
float v[64];
float* p = &v[0];
float* q = &v[1];
// p and q can be used to access same memory
// e.g., p[1] and q[0] refer to same object
```

  - 内存布局：

| v[0] | v[1] | v[2] | v[3] | ... | v[63] |
|---|---|---|---|---|---|
| p | q | | | | |

- 别名通常限制编译器执行优化的能力

- 实际上，别名可能引入原本不存在的新数据依赖

- 未考虑别名可能导致非法优化（即改变代码行为的优化）

- 考虑代码：

```
void func(int* a, int* b, int* c) {
    *a = 42;
    *b = 0;
    *c = *a;
}
```

- 乍一看，似乎代码可以优化为：

```
void func(int* a, int* b, int* c) {
    *a = 42;
    *b = 0;
    *c = 42;
}
```

- 上述优化代码是不正确的，因为 a 可能等于 b，在这种情况下，*c 应该被赋值为 0，而不是 42





- 考虑以下代码：

```cpp
void add(float* a, float* b, float* c) {
  for (int i = 0; i < 1024; ++i) {
    a[i] = b[i] + c[i];
  }
}
```

- 如果编译器仅能看到这段代码，则仅对该函数中的循环进行向量化是不合法的
- a 可能与 b 或 c 别名（即，a、b 和 c 所指向的存储可能重叠）
- 在这种情况下，循环的顺序执行和并行执行将产生不同的结果
- 编译器所能做的最佳可能是：
    - 为循环生成两个不同版本的代码，一个用于别名情况（不进行向量化），另一个用于无别名情况（进行向量化）
    - 发出运行时别名检查，以决定执行哪个版本的循环代码
- 此解决方案并非理想，因为它会带来运行时检查的开销并导致代码体积增大

有时，能够向编译器指示不会发生别名是非常有益的（这样编译器就能更好地优化代码）

虽然这不是 C++ 标准的一部分，但一些编译器支持为此目的提供的特殊关键字；例如：

- GCC 和 Clang 支持 __restrict__ 关键字
- MSVC 支持 __restrict 关键字

该关键字可应用于指针或引用

在声明受限指针/引用 p 的块执行期间，如果通过 p（直接或间接）可访问的某个对象以任何方式被修改，则该块中对该对象的所有访问都必须通过 p（直接或间接）进行

只有在确定不会发生别名时才使用 __restrict__ 很重要；否则，代码行为可能不正确

示例：

```cpp
void func(int* __restrict__ p, int* __restrict__ q) {
    // compiler can safely assume that any data modified through p
    // will only be accessed through p; and similarly for q
    // thus, data pointed to by p and q cannot overlap
    // ... (code modifies data pointed to by p and q)
}
```

## 非连续内存访问

- 向量加载/存储操作通常读写连续的内存块（且适当对齐）
- 非连续数据通常需要多条指令才能读写
- 具有非连续内存访问的代码示例：

```
// in loop, array elements accesses with stride 2
for (int i = 0; i < n; i += 2) {
    c[i] = a[i] + b[i];
}
```

- 有时，可以通过在内存中为数据选择不同的布局（例如，结构体数组（array of structs）和 分离数组（struct of arrays））来解决非连续内存访问问题
- 其他时候，可以通过重构代码以不同顺序执行计算来解决该问题

## 数据对齐

- 出于性能考虑，向量加载和存储操作通常对数据对齐施加限制
- 通常，n 字节寄存器的向量加载或存储的目标地址需要按 n 字节边界对齐
- 对于某些架构，这种对齐是严格要求（即，如果数据未对齐，代码将无法工作）
- 对于其他架构，这种对齐并非严格要求，但如果数据未对齐，可能会带来显著的性能惩罚
- 因此，只要可能，就应适当对齐数据很重要
- 此外，为了让编译器以最有效的方式进行向量化，让编译器知道数据何时适当对齐也很重要

- 有时无法或不切实际地避免未对齐的数据
- 在这种情况下，仍然可以进行部分向量化
- 剥离循环中数据未对齐的前几次迭代，并使用标量操作处理数据
- 根据需要剥离循环中数据不足以填充向量寄存器的最后几次迭代，并使用标量操作处理数据
- 对其余迭代使用向量操作
- 与数据大小为向量大小倍数且已正确对齐的情况相比，上述方法可能更慢且代码体积更大
- 或者，可以在数据前和/或后添加填充，以确保填充后的数据适当对齐且为向量长度的倍数，但这种方法通常不切实际

- 对于非堆分配，可以使用 **alignas** 限定符来控制对象的对齐
- 对于堆分配，可以使用 `std::aligned_alloc` 分配特定对齐的内存
- 可以使用 `std::free` 释放由 `std::aligned_alloc` 分配的内存
- 示例：

```cpp
#include <cassert>
#include <cstdlib>
#include <cstdint>

int main() {
    alignas(4096) static char buffer[65536];
    static_assert(alignof(buffer) == 4096);
    float* fp = static_cast<float*>(
        std::aligned_alloc(4096, sizeof(float)));
    if (!fp) {return 1;}
    assert(!(reinterpret_cast<intptr_t>(fp) % 4096));
    std::free(fp);
}
```

## 告知编译器数据对齐

- 为了便于编译器进行更有效的向量化，在代码中指示数据对齐很重要
- 不幸的是，C++ 标准未提供此机制
- 一些编译器（如 GCC 和 Clang）支持名为 `__builtin_assume_aligned` 的内置函数，可用于指示对齐
- `__builtin_assume_aligned` 的声明如下：

    `void* __builtin_assume_aligned(const void *p, size_t align, ...);`

- 该函数仅返回其第一个参数 p，并允许编译器假设返回的指针至少按 `align` 字节对齐（在使用两个参数调用时）
- 示例：

    ```cpp
    void func(float* a, float* b, int n) {
      // *a and *b can be assumed aligned to 64-byte boundary
      a = static_cast<float*>(__builtin_assume_aligned(a, 64));
      b = static_cast<float*>(__builtin_assume_aligned(b, 64));
      for (int i = 0; i < n; ++i) { /* ... */ }
    }
    ```

- 对于不支持 `__builtin_assume_aligned` 的编译器，需要寻找其他方法

- 向量化通常可以提供显著的加速（在某些情况下与向量化因子成线性关系），但需要考虑开销
- 向量循环体可能比其标量形式更大，因为可能需要更复杂的操作，从而增加代码体积
- 向量循环可能具有更高的启动开销，以准备向量化执行
- 如果别名是潜在问题，则需要运行时别名检查的开销
- 向量指令可能需要更多周期

- 源代码：

```cpp
#include <cstddef>

template <std::size_t n, class T>
void add(const T (&a)[n], T (&b)[n]) {
    for (int i = 0; i < n; ++i) {
        b[i] += a[i];
    }
}
```

- 由于 a 和 b 可能被别名，编译器必须生成能够正确处理别名情况（以及非别名情况）的代码
- 通常，会生成在运行时测试别名的代码，并使用结果来决定使用别名情况的代码还是非别名情况的代码
- 由于编译器不知道 a 和 b 的对齐方式，必须生成能够处理任何有效对齐的代码

- 源代码：

```cpp
#include <cstddef>

template <std::size_t n, class T>
void add(const T (&__restrict__ a)[n],
     T (&__restrict__ b)[n]) {
    for (int i = 0; i < n; ++i) {
        b[i] += a[i];
    }
}
```

- 编译器可以假设不存在别名（由于使用了 __restrict__）
- 由于编译器不知道 a 和 b 的对齐方式，必须生成能够处理任何有效对齐的代码

## 向量化示例（版本 3）

### 源代码：

```cpp
#include <cstddef>

template <std::size_t n, std::size_t align, class T>
void add(const T (&__restrict__ a)[n],
         T (&__restrict__ b)[n]) {
    const T* ap = static_cast<const T*>(__builtin_assume_aligned(&a, align));
    T* bp = static_cast<T*>(__builtin_assume_aligned(&b, align));
    for (int i = 0; i < n; ++i) {
        bp[i] += ap[i];
    }
}
```

编译器可以假设不存在别名（由于使用了 __restrict__）和对齐（由于使用了 __builtin_assume_aligned）

针对以下情况生成的向量化循环代码：

add<65536, 16 * alignof(float), float>：

```
12 .L2:
13     vmovaps (%rsi,%rax), %ymm0
14     vaddps (%rdi,%rax), %ymm0, %ymm0
15     vmovaps %ymm0, (%rsi,%rax)
16     addq $32, %rax
17     cmpq $262144, %rax
18     jne .L2
```




使用 add 函数时，必须小心确保不违反关于数据对齐的假设

```cpp
#include <cstddef>
#include <iostream>
#include <algorithm>
#include <numeric>
#include "example4_util.hpp"

int main() {
    constexpr std::size_t n = 65536;
    constexpr std::size_t align = 16 * alignof(float);
    alignas(align) static float a[n];
    alignas(align) static float b[n];
    std::iota(&a[0], &a[n], 1);
    std::fill(&b[0], &b[n], -1);
    add<n, align>(a, b);
    for (auto i : b) {std::cout << i << '\n';}
}
```

如果代码未能确保数据的正确对齐，代码将无法正确工作（并且可能导致崩溃）

- 可计数：循环进入时在运行时已知循环迭代次数（例如，意味着没有条件终止循环）
- 直线代码（即，无控制流）；无 switch 语句；仅当 if 语句可以实现为掩码赋值时才允许
- 如果嵌套，必须是最内层循环
- 无函数调用，除某些基本数学函数（例如 `std::pow`、`std::sqrt` 和 `std::sin`）和某些内联函数外

## OpenMP SIMD 构造

- OpenMP 是并行计算的行业标准 API
- 支持 C++、C 和 Fortran
- OpenMP 4.0 添加了用于表达 SIMD 数据级并行性的构造
- 尽管 OpenMP 提供了大量功能，但我们在此仅关注 SIMD 相关功能
- 使用 pragma 控制向量化
- simd pragma 允许显式控制 for 循环的向量化
- declare simd pragma 指示编译器生成函数的向量化版本（可用于向量化包含函数调用的循环）

可以使用 OpenMP simd pragma 实现向量化循环

语法：
#pragma omp simd [clause...]
/* for statement in canonical form */

simd pragma 后必须紧跟规范形式的 for 循环

可以指定可选子句以影响 pragma 的行为（即 safelen、linear、aligned、private、lastprivate、reduction 和 collapse）

除此之外，for 循环的规范形式意味着：
- 归纳变量具有整数、指针或随机访问迭代器类型
- 归纳变量的有限测试和递增/递减
- 循环执行前已知迭代次数

可以针对内层或外层循环

循环必须适合向量化（例如，没有数据依赖问题）

示例：
#pragma omp simd
for (int i = 0; i < n; ++i) {c[i] = a[i] + b[i];}

- 可以使用 declare simd pragma 生成函数的向量化版本

语法：

```cpp
#pragma omp declare simd [clause...]
/* function declaration/definition */
```

可以指定可选子句以影响 pragma 的行为（即 simdlen、linear、aligned、uniform、inbranch 和 notinbranch）

示例：

```cpp
#pragma omp declare simd
float foo(float a, float b, float c) {
    return a * b + c;
}
```

- **safelen(length)**
  - 将 length 指定为可以安全并发运行的最大迭代次数（即，没有数据依赖问题）

- **collapse(n)**
  - 指定与循环构造关联的（嵌套）循环数量（即，要合并的嵌套循环数量）

- **simdlen(length)**
  - 将 length 指定为使用的向量寄存器的首选长度

- **aligned(argument-list[:alignment])**
  - 将 argument-list 中的项目指定为具有给定对齐（例如，alignment）

- **uniform(argument-list)**
  - 指示 argument-list 中的每个参数在给定循环的迭代之间具有常量值（即，所有 SIMD 通道上的常量值）

- **inbranch**
  - 指定函数始终从 SIMD 循环的条件语句内部调用

- **notinbranch**
  - 指定函数永远不会从 SIMD 循环的条件语句内部调用

- linear(list[:linear-step])
  - 指定对于原始标量循环的每次迭代，list 中的每个变量都按特定步长递增（即，对于向量化循环，变量按步长乘以向量长度递增）

- **private(list)**
  - 声明 list 中的变量为每次迭代私有

- **lastprivate(list)**
  - 声明 list 中的变量为每次迭代私有，并从最后一次迭代实例中复制出最后一个值

- **reduction(operator:list)**
  - 指定 list 中的变量是 operator 运算符的归约变量

```cpp
#include <cstddef>
#include <iostream>
#include <numeric>

template <std::size_t align, std::size_t n, class T>
[[gnu::noinline]]
void multiply(const T (&a)[n], const T (&b)[n], T (&c)[n]) {
#pragma omp simd aligned(a, b, c : align)
for (int i = 0; i < n; ++i) {
    c[i] = a[i] * b[i];
}
}

int main() {
constexpr std::size_t n = 65536;
constexpr std::size_t align = 16 * alignof(float);
alignas(align) static float a[n];
alignas(align) static float b[n];
alignas(align) static float c[n];
std::iota(a, &a[n], 0);
std::iota(b, &b[n], 0);
multiply<align>(a, b, c);
for (auto x : c) {
    std::cout << x << '\n';
}
}
```

## 示例：向量化循环和函数

```cpp
#include <cstddef>
#include <iostream>
#include <numeric>

#pragma omp declare simd notinbranch
float func(float a, float b) {
    return a * a + b * b;
}

int main() {
    constexpr std::size_t n = 65536;
    constexpr std::size_t align = 16 * alignof(float);
    alignas(align) static float a[n];
    alignas(align) static float b[n];
    alignas(align) static float c[n];
    std::iota(a, &a[n], 0);
    std::iota(b, &b[n], 0);
    #pragma omp simd aligned(a, b, c : align)
    for (int i = 0; i < n; ++i) {
        c[i] = func(a[i], b[i]);
    }
    for (auto x : c) {
        std::cout << x << '\n';
    }
}
```

### 第 6.7.3 节

## 参考文献

- 1 Pablo Halpern, 向量并行简介, CppCon, 美国华盛顿州贝尔维尤, 2016 年 9 月 21 日. 在线可用 https://youtu.be/h6Q-5Q2N5ck.
- 2 Georg Zitzlsberger, 使用 Intel Cilk Plus 和 OpenMP 4.0 进行 C++ SIMD 并行, Meeting C++, 德国柏林, 2014 年 12 月 5–6 日. 在线可用 https://youtu.be/6oKRL7jz2LY.

- 1. OpenMP 网站, http://www.openmp.org.
- 2. Clang OpenMP 页面, http://openmp.llvm.org.
- 3. Cilk Plus 网站, http://www.cilkplus.org.
- 4. A. Peleg, S. Wilkie, 和 U. Weiser. 面向多媒体 PC 的 Intel MMX. Communications of the ACM, 40(1):25–38, 1997 年 1 月.

## 第 6.8 节

## 软件开发文档

- 文档在软件开发过程中起着至关重要的作用
- 在开发过程的不同阶段以书面形式正式化软件的各个方面有许多好处
- 考虑两种类型的文档：
- 1 软件需求规格说明
- 2 软件设计描述
- 软件需求规格说明 (SRS)：描述软件应该做什么（从外部视角）
- 软件设计描述 (SDD)：描述软件内部如何工作

## 软件需求规格说明 (SRS)

- 建立消费者和承包商之间关于软件预期做什么以及不预期做什么的协议
- 可以被视为客户和承包商之间的合同
- 功能：软件做什么？（它解决什么问题？）
- 外部接口：软件如何与外部代理（如人类、硬件和软件）交互（例如，命令行界面、图形用户界面、应用程序编程接口）
- 性能：各种功能的速度、可用性、响应时间、恢复时间
- 属性：关于可靠性、可用性、可维护性、可移植性、安全性的考虑
- 施加于实现的设计约束：实现语言、资源限制、操作环境
- 需求所基于的假设

- 区分需求类别：
  - 必需：除非满足需求，否则软件将不可接受
  - 条件性：满足需求将增强软件，但未满足也不至于不可接受
  - 可选：可能或可能不值得的功能类别

- 不应将软件需求的细节留待确定

- 只关注软件需要做什么，而不是如何做（即，不应描述任何设计或实现细节）

- 典型用例

- 施加于软件的约束：
  - 时间约束
  - 内存约束

- 软件限制：
  - 输入数据的限制
  - 方法参数的允许范围
  - 对其他软件的依赖（例如，运行所需的其他程序）




## 外部接口

- external interfaces: 软件如何与外部代理（例如，人类、硬件和软件）进行交互
- command line interface (CLI) (for program)
  - options (e.g., required versus optional, default settings)
  - standard input, output, error
  - exit status
- graphical user interface (GUI) (for program)
  - window layout
  - user interaction (e.g., mouse/keyboard actions)
- application program interface (API) (for library)
  - constants
  - types, classes/methods
  - functions
  - namespaces
- format of all data used by software

- establishes basis for agreement between customer and contractors
- reduces development effort by thoroughly considering all requirements before starting design
- provides basis for estimating costs and schedules
- provides baseline for validation and verification
- facilitates transfer of software product to new users or machines
- serves as basis for enhancement

- single program that performs sorting
- given records as input, program sorts records and outputs records in sorted order
- record data format (for input and output):
  - records delimited by single newline character
  - each record consists of one or more fields, separated by one or more whitespace characters
- restrictions/constraints:
  - may assume sufficient memory to buffer all records
  - software must work without any modification to source code on any platform with C++ compiler compliant with C++11 standard
- records read from standard input
- sorted records written to standard output
- any error/warning messages written to standard error
- sorts records using nth field in record as key
- can sort in ascending or descending order
- sort key may be numeric or string

- command line interface:

```
sort [-r] [-k $n] [-n]
```

| Option | Description |
| :--- | :--- |
| -k $n | Sort using nth field in record; if not specified, n defaults to 1. |
| -n | Treat key as real number (instead of string) for sorting purposes; if not specified, key treated as string. |
| -r | Sort in descending (instead of ascending) order; if not specified, defaults to ascending order. |

- give examples illustrating expected use cases

## 软件设计描述 (SDD)

- high-level design: overview of entire system, identifying all its components at some level of abstraction (i.e., overall software architecture)
- detailed design (a.k.a. low-level design): full details of system and its components (e.g., types, functions, APIs, pseudocode, etc.)
- describes high-level and detailed design of software
- some context regarding functionality provided by software
- how design is recursively structured into constituent parts and role of those parts
- types and interfaces (e.g., classes and public members)
- data structures used to represent information to be processed
- internal interfaces (and external interfaces not described in SRS)
- interaction amongst entities
- algorithms

- describe overall structure of software
- carefully consider choice of data structures used to represent information being processed, as choice will almost always have performance implications
- specify any data formats used internally by software
- provide pseudocode for key parts of software
- state any potentially limiting assumptions made

- encourages better planning by forcing design ideas to be more carefully considered and organized
- allows greater scrutiny of design
- captures important design decisions, such as rationale for particular design choices
- allows newcomers to development team to become acquainted with software more easily
- provides point of reference to be used throughout project
- promotes reuse of code (since well documented code more likely to be reused)
- facilitates better software testing (since certain types of testing benefit from understanding of software design)

## SDD 示例：排序程序

- Key alias for type that represents sort key (alias for `std::string`)
- Compare functor class for comparing `Key` objects
- Dataset class represents collection of all records
- specify all class interfaces (i.e., public members)
- Dataset class provides:
  - constructor that creates dataset by reading all records from input stream
  - function to output all records in sorted order to output stream
- Dataset class to use `std::multimap<Key, std::string, Compare>`
- allows n records to be sorted in O(n log n) time [n insertions, each requiring O(log n) time]
- handling n records requires O(n) memory
- only uses C++ standard library

- document is combination of SRS and SDD with some added information about testing strategies
- briefly introduce problem being addressed by software
- describe each program and library to be developed
- identify parts of any external software (e.g., programs or libraries) that will be used
- describe user interface (e.g., CLI, GUI) for each program
- fully specify all data formats used
- describe overall structure of each program and library
- identify all key data structures and algorithms to be used
- provide pseudocode for key parts of the software
- state any potentially limiting assumptions made by software
- indicate how programs and library code will be tested
- offer any other information that may be helpful (since above list is not exhaustive)
- provide sufficient detail for other people to understand how software is to be structured and how it will be implemented and tested

1. IEEE Std. 1016-2009 — IEEE standard for information technology — systems design — software design descriptions, July 2009.
2. IEEE Std. 830-1998 — IEEE recommended practice for software requirements specifications, Oct. 1998.

# 第 7 部分

## 调试和测试工具

## 第 7.1 节

### 调试器

#### 源级调试器

- unfortunately, software does not always work as intended due to errors in code (i.e., bugs)
- how does one go about fixing bugs in time-efficient manner?
- source-level debugger is essential tool
- single stepping: step through execution of code, one source-code line at a time
- breakpoints: pause execution at particular points in code
- watchpoints: pause execution when the value of variable is changed
- print values of variables

- GNU Debugger (GDB) is powerful source-level debugger
- home page: http://www.gnu.org/software/gdb
- available on most platforms (e.g., Unix, Microsoft Windows)
- most popular source-level debugger on Unix systems
- allows one to see what is happening inside program as it executes or what a program was doing at the moment it crashed
- has all of the standard functionality of a source-level debugger (e.g., breakpoints, watchpoints, single-stepping)
- gdb command

command-line usage:

```
gdb [options] executable
```

`help`

Print help information.

`quit`

Exit debugger.

`run [arglist]`

Start the program (with arglist if specified).

`print expr`

Display the value of the expression expr.

`bt`

Display a stack backtrace.

`list`

Type the source code lines in the vicinity of where the program is currently stopped.

`break function`

Set a breakpoint at the function function.

`watch expr`

Set a watchpoint for the expression expr.

`c`

Continue running the program (e.g., after stopping at a breakpoint).

`next`

Execute the next program line, stepping over any function calls in the line.

`step`

Execute the next program line, stepping into any function calls in the line.

### GNU 数据显示调试器 (DDD)

- graphical front-end to command-line debuggers such as GDB
- has some fancy graphical data display functionality
- all gdb commands available in text window, but can use graphical interface to enter commands as well
- home page: http://www.gnu.org/software/ddd
- ddd command




## 第 7.2 节
## 代码 sanitizer

- 代码 sanitizer：用于自动对代码执行各种运行时检查的工具
- 通常需要编译器对代码进行插桩
- 可能还需要库提供运行时支持
- Clang 和/或 GCC 支持多种代码 sanitizer
  - 地址 sanitizer
  - 线程 sanitizer
  - 内存 sanitizer
  - 未定义行为 sanitizer
  - 泄漏 sanitizer
- sanitizer 易于使用
- 可以轻松捕获许多 bug
- 代码 sanitizer 的开销通常远小于检测类似类型 bug 的其他竞争方法

- 地址 sanitizer (ASan) 可用于检测与内存寻址相关的众多错误，例如：
  - 对堆、栈和全局变量的越界访问
  - 堆 use after free
  - 栈 use after return
  - 栈 use after scope
  - 重复或无效 free
  - 内存泄漏
  - 初始化顺序问题

- 同时受 Clang 和 GCC 支持
- 编译器对所有加载/存储操作进行插桩，并在栈和全局变量周围插入红色区域
- 运行时库提供 malloc 替换（带有红色区域和隔离功能）以及用于错误消息的记录
- 通常会引入大约 2 倍的减速
- 大约 1.5 到 3 倍的内存开销
- 需要在 Clang 和 GCC 的编译和链接时使用 `-fsanitize=address` 选项启用地址 sanitizer
- 环境变量 `ASAN_OPTIONS` 可以设置为以空格分隔的选项列表，以控制运行时的一些 sanitizer 行为
- 一些 sanitizer 选项包括：
  - strip_path_prefix
  - verbosity
  - detect_leaks
  - allocator_may_return_null
  - check_initialization_order
  - detect_stack_use_after_return
  - new_delete_type_mismatch
  - exitcode
- 要启用初始化顺序问题检查，请使用 `ASAN_OPTIONS="check_initialization_order=1"`

## global_buffer_overflow.cpp

```cpp
#include <iostream>
int a[4] = {1, 2, 3, 4};
int main() {
    for (int i = 0; i <= 4; ++i) {
        std::cout << a[i] << '\n';
    }
}
```

### 程序输出（截断）：

```
=================================================================
==3359==ERROR: AddressSanitizer: global-buffer-overflow on address 0x0000006020d0 at pc 0x0000000400d31 bp 0x7ffeb78d2350 sp 0x7ffeb78d2348
READ of size 4 at 0x0000006020d0 thread T0
    #0 0x400d30 in main global_buffer_overflow.cpp:5
    #1 0x7f83da8d4fdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x400bf8 (global_buffer_overflow+0x400bf8)
0x0000006020d0 is located 0 bytes to the right of global variable 'a' defined in 'global_buffer_overflow.cpp:2:5' (0x6020c0) of size 16
SUMMARY: AddressSanitizer: global-buffer-overflow global_buffer_overflow.cpp:5 in main
Shadow bytes around the buggy address:
```

## stack_buffer_overflow.cpp

```cpp
#include <iostream>
int main() {
    int a[4] = {1, 2, 3, 4};
    for (int i = 0; i <= 4; ++i)
        {std::cout << a[i] << '\n';}
}
```

### 程序输出（截断）：

```
=================================================================
==3364==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffc3e811cf0 at pc 0x000000400e53 bp 0x7ffc3e811c70 sp 0x7ffc3e811c68
READ of size 4 at 0x7ffc3e811cf0 thread T0
    #0 0x400e52 in main stack_buffer_overflow.cpp:5
    #1 0x7f10c1c7afdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x400c48 (stack_buffer_overflow+0x400c48)
Address 0x7ffc3e811cf0 is located in stack of thread T0 at offset 112 in frame
    #0 0x400d06 in main stack_buffer_overflow.cpp:2
  This frame has 2 object(s):
    [32, 33) 'c'
    [96, 112) 'a' <= Memory access at offset 112 overflows this variable
HINT: this may be a false positive if your program uses some custom stack unwind
  mechanism or swapcontext
  (longjmp and C++ exceptions *are* supported)
SUMMARY: AddressSanitizer: stack-buffer-overflow stack_buffer_overflow.cpp:5 in main
Shadow bytes around the buggy address:
```

## heap_buffer_overflow.cpp

```cpp
#include <iostream>
#include <cstring>
int main() {
    char* p = new char[5];
    std::strcpy(p, "Hello");
    std::cout << p << '\n';
    delete[] p;
}
```

### 程序输出（截断）：

```
==3360==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000015 at pc 0x7f7497932399 bp 0x7ffd8defc240 sp 0x7ffd8defb9f0
WRITE of size 6 at 0x602000000015 thread T0
    #0 0x7f7497932398 in __interceptor_memcpy .../.../.../src/libsanitizer/asan/asan_interceptors.cc:456
    #1 0x400dd4 in main heap_buffer_overflow.cpp:5
    #2 0x7f7496c7dfdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #3 0x400ca8 (heap_buffer_overflow+0x400ca8)
0x602000000015 is located 0 bytes to the right of 5-byte region [0x602000000010,0x602000000015)
allocated by thread T0 here:
    #0 0x7f7497997170 in operator new[](unsigned long) .../.../.../.../src/libsanitizer/asan/asan_new_delete.cc:82
    #1 0x400dbf in main heap_buffer_overflow.cpp:4
SUMMARY: AddressSanitizer: heap-buffer-overflow .../.../.../src/libsanitizer/asan/asan_interceptors.cc:456 in __interceptor_memcpy
Shadow bytes around the buggy address:
```

## use_after_free.cpp

```cpp
int main() {
    int* p = new int[16];
    delete[] p;
    *p = 42;
}
```

### 程序输出（截断）：

==3366==ERROR: AddressSanitizer: heap-use-after-free on address 0x606000000020 at pc 0x000000400836 bp 0x7ffc752b5c20 sp 0x7ffc752b5c18
WRITE of size 4 at 0x606000000020 thread T0
    #0 0x4f0083d5 in main use_after_free.cpp:4
    #1 0x7f0b6dab5f5d in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x400738 (use_after_free+0x400738)
0x606000000020 is located 0 bytes inside of 64-byte region [0x606000000020,0x606000000060)
freed by thread T0 here:
    #0 0x7f0b6e7cfe70 in operator delete[](void*) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:128
    #1 0x400801 in main use_after_free.cpp:3
previously allocated by thread T0 here:
    #0 0x7f0b6e7cf170 in operator new[](unsigned long) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:82
    #1 0x4007f1 in main use_after_free.cpp:2
SUMMARY: AddressSanitizer: heap-use-after-free use_after_free.cpp:4 in main
Shadow bytes around the buggy address:

## stack_use_after_return.cpp

```cpp
int* g = nullptr;
void foobar() {int i = 42; g = &i;}
int main() {
    foobar();
    return *g;
}
```

### 程序输出（截断）（使用 ASAN_OPTIONS=detect_stack_use_after_return=1）：

==3365==ERROR: AddressSanitizer: stack-use-after-return on address 0x7f74e7500020 at pc 0x000000400a88 bp 0x7ffdbd534e20 sp 0x7ffdbd534e18
READ of size 4 at 0x7f74e7500020 thread T0
    #0 0x400a87 in main stack_use_after_return.cpp:5
    #1 0x7f74eb1dffd4 in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x4008b8 (stack_use_after_return+0x4008b8)
Address 0x7f74e7500020 is located in stack of thread T0 at offset 32 in frame
    #0 0x400976 in foobar() stack_use_after_return.cpp:2
  This frame has 1 object(s):
    [32, 36) 'i' <= Memory access at offset 32 is inside this variable
HINT: this may be a false positive if your program uses some custom stack unwind
  mechanism or swapcontext
  (longjmp and C++ exceptions *are* supported)
SUMMARY: AddressSanitizer: stack-use-after-return stack_use_after_return.cpp:5 in main
Shadow bytes around the buggy address:

## use_after_scope.cpp

```cpp
#include <iostream>
int main() {
    int* p;
    {int x = 0; p = &x;}
    std::cout << *p << '\n';
}
```

### 程序输出（截断）：

==================
==3367==ERROR: AddressSanitizer: stack-use-after-scope on address 0x7ffe1d6a6c40 at pc 0x000000400b6b bp 0x7ffe1d6a6c10 sp 0x7ffe1d6a6c08
READ of size 4 at 0x7ffe1d6a6c40 thread T0
    #0 0x400b6a in main use_after_scope.cpp:5
    #1 0x7fea2e596fdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x400a58 (use_after_scope+0x400a58)
Address 0x7ffe1d6a6c40 is located in stack of thread T0 at offset 32 in frame
    #0 0x400b16 in main use_after_scope.cpp:2
  This frame has 1 object(s):
    [32, 36) 'x' <= Memory access at offset 32 is inside this variable
HINT: this may be a false positive if your program uses some custom stack unwind
  mechanism or swapcontext
  (longjmp and C++ exceptions *are* supported)
SUMMARY: AddressSanitizer: stack-use-after-scope use_after_scope.cpp:5 in main
Shadow bytes around the buggy address:


## double_free.cpp

### double_free.cpp

```cpp
1 int main() {
2   int* p = new int[16];
3   delete[] p;
4   delete[] p;
5 }
```

程序输出（截断）：

```
=================================================================
==3358==ERROR: AddressSanitizer: attempting double-free on 0x606000000020 in
thread T0:
    #0 0x7fdc05ed8e70 in operator delete[](void*) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:128
    #1 0x4007b9 in main double_free.cpp:4
    #2 0x7fdc051befdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #3 0x4006e8 (double_free+0x4006e8)
0x606000000020 is located 0 bytes inside of 64-byte region [0x606000000020,0x606000000060)
freed by thread T0 here:
    #0 0x7fdc05ed8e70 in operator delete[](void*) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:128
    #1 0x4007b1 in main double_free.cpp:3
previously allocated by thread T0 here:
    #0 0x7fdc05ed8170 in operator new[](unsigned long) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:82
    #1 0x4007a1 in main double_free.cpp:2
SUMMARY: AddressSanitizer: double-free .../.../.../src/libsanitizer/asan/asan_new_delete.cc:128 in operator delete[](void*)
```

## 内存泄漏

### memory_leak.cpp

```cpp
#include <iostream>
#include <cstring>
int main() {
    char* p = new char[1024];
    std::strcpy(p, "Hello, World!\n");
    std::cout << p;
}
```

程序输出（截断）：

```
Hello, World!
========================================================================
==3362==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 1024 byte(s) in 1 object(s) allocated from:
    #0 0x7f7413651170 in operator new[](unsigned long) .../.../.../src/libsanitizer/asan/asan_new_delete.cc:82
    #1 0x400b51 in main memory_leak.cpp:4
SUMMARY: AddressSanitizer: 1024 byte(s) leaked in 1 allocation(s).
```

### init_order_main.cpp

```cpp
1 #include <iostream>
2 extern int B;
3 int A = B;
4 int main()
5 {std::cout << A << '\n';}
```

### init_order_other.cpp

```cpp
1 #include <cstdlib>
2 int B = std::atoi("42");
```

### 程序输出（截断）（使用 ASAN_OPTIONS=check_initialization_order=1）：

```
=================================================================
==3361==ERROR: AddressSanitizer: initialization-order-fiasco on address 0x000000602440 at pc 0x0000000400f14 bp 0x7fff92151540 sp 0x7fff92151538
READ of size 4 at 0x000000602440 thread T0
    #0 0x400f13 in __static_initialization_and_destruction_0 init_order_main.cpp:3
    #1 0x400f13 in _GLOBAL__sub_I_A init_order_main.cpp:5
    #2 0x4a103c in __libc_csu_init (init_order+0x40103c)
    #3 0x7f933e2e7f6e in __libc_start_main (/lib64/libc.so.6+0x1ff6e)
    #4 0x400c98 (init_order+0x400c98)
0x000000602440 is located 0 bytes inside of global variable 'B' defined in 'init_order_other.cpp:2:5' (0x602440) of size 4
    registered at:
    #0 0x7f933ef5b7c8 in __asan_register_globals ../../../src/libsanitizer/asan/asan_globals.cc:317
    #1 0x400fe9 in _GLOBAL__sub_I_000999_1_B (init_order+0x400fe9)
SUMMARY: AddressSanitizer: initialization-order-fiasco init_order_main.cpp:3 in __static_initialization_and_destruction_0
Shadow bytes around the buggy address:
```

## 线程检测器（TSan）

- 线程检测器（TSan）检测数据竞争和死锁
- 由 Clang 和 GCC 支持
- 编译器插桩代码以拦截所有加载/存储
- 运行时库提供 malloc 替换，拦截所有同步，并处理加载/存储
- 不插桩预构建库和内联汇编
- 慢约 4 到 10 倍
- 内存占用增加约 5 到 8 倍
- 仅支持 64 位 Linux

- 需要在编译和链接时使用 `-fsanitize=thread` 选项为 Clang 和 GCC 启用检测器
- 环境变量 `TSAN_OPTIONS` 可以设置为空格分隔的选项列表，以在运行时控制某些检测器行为
- 某些检测器选项包括：
  - strip_path_prefix
  - verbosity
  - report_bugs
  - history_size
  - suppressions
  - exitcode
- 例如，要将每线程历史记录大小设置为 7，请使用 `TSAN_OPTIONS="history_size=7"`
- 至少某些版本的 TSan 不会检测实际发生的潜在死锁（虽然可以说，如果发生死锁，可能会被注意到）

## 数据竞争

### data_race.cpp

```cpp
#include <thread>
int x = 0;
int main() {
 std::thread t([&]{x = 42;});
 x = 43;
 t.join();
}
```

程序输出（截断）：

```
=================================================================
WARNING: ThreadSanitizer: data race (pid=10305)
  Write of size 4 at 0x000001553848 by thread T1:
    #0 main::$_0::operator()() const data_race.cpp:4:22 (data_race+0x4bfc81)
    #1 void std::__invoke_main::_S_0 ()>>::operator()<std::_Invokable_t<...>>()
    linux/4.9.2/.../include/c++/4.9.2/functional:1699:18 (data_race+0x4bfbf8)
    #2 std::_Bind_simple_main::$_0 ()>::operator()()
    /usr/lib/gcc/x86_64-redhat-linux/4.9.2/.../include/c++/4.9.2/functional:1688:16 (data_race+0x4bfb98)
    #3 std::thread::_Impl<std::_Bind_simple_main::$_0 ()> >::_M_run()
    /usr/lib/gcc/x86_64-redhat-linux/4.9.2/.../include/c++/4.9.2/thread:115:13 (data_race+0x4bf94c)
    #4 execute_native_thread_routine /gcc-7.1.0/build/x86_64-pc-linux-gnu/libstdc++-v3/src/c++11/.../src/c++11/.../src/libstdc++-v3/src/c++11/thread.cc:110 (libstdc++.so.6+0xba46f)
Previous write of size 4 at 0x000001553848 by main thread:
  #0 main data_race.cpp:5:4 (data_race+0x4be2ce)
  Location is global 'x' of size 4 at 0x000001553848 (data_race+0x000001553848)
  Thread T1 (tid=10310, running) created by main thread at:
    #0 pthread_create /llvm-clang-4.0.0/src/projects/compiler-rt/lib/tsan/rtl/tsan_interceptors.cc:897 (
      data_race+0x44f9b8)
    #1 __gthread_create (gcc-7.1.0/build/x86_64-pc-linux-gnu/libstdc++-v3/include/x86_64-pc-linux-gnu/bits/
      gthr-default.h:662 (libstdc++.so.6+0xba5b2)
    #2 std::thread::_M_start_thread(std::shared_ptr<std::thread::_Impl_base>, void (*)()) /gcc-7.1.0/build/
      x86_64-pc-linux-gnu/libstdc++-v3/src/c++11/.../src/libstdc++-v3/src/c++11/thread.cc:191
      (libstdc++.so.6+0xba5b2)
    #3 main data_race.cpp:4:14 (data_race+0x4be2bd)
SUMMARY: ThreadSanitizer: data race data_race.cpp:4:22 in main::$_0::operator()() const
```

## 死锁

### deadlock.cpp

```cpp
#include <iostream>
#include <thread>
#include <mutex>
std::mutex m0;
std::mutex m1;
void func1(int n) {
    for (auto i = n; i > 0; --i) {
        std::lock_guard<std::mutex> l0(m0);
        std::lock_guard<std::mutex> l1(m1);
        std::cout << "a\n";
    }
}
void func2(int n) {
    for (auto i = n; i > 0; --i) {
        std::lock_guard<std::mutex> l1(m1);
        std::lock_guard<std::mutex> l0(m0);
        std::cout << "b\n";
    }
}
int main() {
    std::thread t1([]{func1(1);});
    std::thread t2([]{func2(1);});
    t1.join(); t2.join();
}
```

## 死锁（续）

### 程序输出（截断）：

```
===================================
WARNING: ThreadSanitizer: lock-order-inversion (potential deadlock) (pid=3207)
Cycle in lock order graph: M9 (0x000000060220) => M10 (0x0000000602a0) => M9
Mutex M10 acquired here while holding mutex M9 in thread T1:
#0 pthread_mutex_lock .../sanitizer_common/sanitizer_common_interceptors.inc
#1 __gthread_mutex_lock /usr/local/sde-2.15.0/packages/gcc-7.1.0/include/c++/7.1.0/x86_64-pc-linux-gnu/
bits/gthr-default.h:748 (deadlock+0x000000401511)
#2 std::mutex::lock() /usr/local/sde-2.15.0/packages/gcc-7.1.0/include/c++/7.1.0/bits/std_mutex.h:103 (
deadlock+0x000000401511)
#3 std::lock_guard<std::mutex>::lock_guard(std::mutex&) /usr/local/sde-2.15.0/packages/gcc-7.1.0/include/
c++/7.1.0/bits/std_mutex.h:162 (deadlock+0x000000401511)
#4 func1(int) deadlock.cpp:9 (deadlock+0x000000401511)
[text deleted]
Hint: use TSAN_OPTIONS=second_deadlock_stack=1 to get more informative warning message
Mutex M9 acquired here while holding mutex M10 in thread T2:
#0 pthread_mutex_lock .../sanitizer_common/sanitizer_common_interceptors.inc
#1 __gthread_mutex_lock /usr/local/sde-2.15.0/packages/gcc-7.1.0/include/c++/7.1.0/x86_64-pc-linux-gnu/
bits/gthr-default.h:748 (deadlock+0x000000401451)
#2 std::mutex::lock() /usr/local/sde-2.15.0/packages/gcc-7.1.0/include/c++/7.1.0/bits/std_mutex.h:103 (
deadlock+0x000000401451)
#3 std::lock_guard<std::mutex>::lock_guard(std::mutex&) /usr/local/sde-2.15.0/packages/gcc-7.1.0/include/
c++/7.1.0/bits/std_mutex.h:162 (deadlock+0x000000401451)
#4 func2(int) deadlock.cpp:16 (deadlock+0x000000401451)
[text deleted]
SUMMARY: ThreadSanitizer: lock-order-inversion (potential deadlock) /usr/local/sde-2.15.0/packages/gcc-7.1.0/
include/c++/7.1.0/x86_64-pc-linux-gnu/bits/gthr-default.h:748 in __gthread_mutex_lock
==================
a
b
ThreadSanitizer: reported 1 warnings
```





## 内存消毒器 (MSan)

- 内存消毒器 (MSan) 检测从未初始化内存的读取
- 相比之下，ASan 无法检测未初始化的读取
- 目前，MSan 仅由 Clang 支持（不支持 GCC）
- 编译器对所有加载/存储进行插桩
- 使用位对位的影子映射
- 如果并非所有代码都经过插桩（因此并非所有存储都被观察到），可能会产生误报
- 约 3 到 6 倍的减速
- 约 2 到 3 倍的内存开销

- 需要在编译和链接时为 Clang 使用 -fsanitize=memory 选项启用消毒器
- 环境变量 MSAN_OPTIONS 可以设置为空格分隔的选项列表，以在运行时控制某些消毒器行为
- 某些消毒器选项包括：
  - strip_path_prefix
  - verbosity
- 例如，要将详细级别设置为 2，请使用 MSAN_OPTIONS="verbosity=2"

uninitialized_1.cpp

```
int main(int argc, char** argv) {
   int x[2];
   x[0] = 1;
   if (x[argc % 2]) {
      return 1;
   }
}
```

程序输出（截断）：

```
==22595==WARNING: MemorySanitizer: use-of-uninitialized-value
    #0 0x4a46c3 in main uninitialized_1.cpp:4:6
    #1 0x7f5d3908ffdf in __libc_start_main (/lib64/libc.so.6+0x1ffdf)
    #2 0x41a77e in _start (uninitialized_1+0x41a77e)
SUMMARY: MemorySanitizer: use-of-uninitialized-value uninitialized_1.cpp:4:6 in main
Exiting
```

## 未定义行为消毒器 (UBSan)

- 未定义行为消毒器 (UBSan) 检测会导致各种未定义行为的代码
- 检测到的一些问题类型包括：
  - 使用未对齐或空指针
  - 有符号整数溢出
  - 转换到、从或在浮点类型之间转换，会导致目标溢出
  - 到达带返回值函数的末尾并带有返回值
  - 可以静态确定数组边界的越界数组索引
- 编译器使用额外检查对代码进行插桩
- 由 Clang 和 GCC 支持
- 减速在 0% 到 50% 之间变化

- 需要在编译和链接时为 Clang 和 GCC 使用 `-fsanitize=undefined` 选项启用消毒器
- 环境变量 `UBSAN_OPTIONS` 可以设置为空格分隔的选项列表，以在运行时控制某些消毒器行为
- 某些消毒器选项包括：
  - suppressions
  - strip_path_prefix
  - verbosity

### 有符号整数溢出

```
signed_integer_overflow.cpp

#include <iostream>
#include <limits>
int main() {
    int x = std::numeric_limits<int>::max();
    int y = x + 1;
    std::cout << y << '\n';
}
```

程序输出：

```
signed_integer_overflow.cpp:5:14: runtime error: signed integer
overflow: 2147483647 + 1 cannot be represented in type 'int'
-2147483648
```

invalid_shift.cpp

```
#include <iostream>
int main() {
    int x = 32678;
    int y = 1 << x;
    std::cout << y << '\n';
}
```

程序输出：

```
invalid_shift.cpp:4:12: runtime error: shift exponent 32678 is too
large for 32-bit type 'int'
0
```

## 内存泄漏消毒器 (LSan)

- 内存泄漏消毒器 (LSan) 检测内存泄漏
- 由 Clang 和 GCC 支持
- 在程序结束前几乎不增加性能开销，在程序结束时执行额外的泄漏检测检查
- 需要在编译和链接时为 Clang 和 GCC 使用 -fsanitize=leak 选项启用消毒器（或通过使用 ASan，ASan 包含 LSan 功能）
- 环境变量 LSAN_OPTIONS 可以设置为空格分隔的选项列表，以在运行时控制某些消毒器行为
- 某些消毒器选项包括：
  - strip_path_prefix
  - verbosity

### 内存泄漏

heap_buffer_overflow.cpp

```
#include <iostream>
#include <cstring>
int main() {
    char* p = new char[1024];
    std::strcpy(p, "Hello, World!\n");
    std::cout << p;
}
```

程序输出：

```
Hello, World!
===================================================================
==10786==ERROR: LeakSanitizer: detected memory leaks
Direct leak of 1024 byte(s) in 1 object(s) allocated from:
    #0 0x7faa5e0a7436 in operator new[](unsigned long) ....../.../src/libsanitizer/lsan/lsan_interceptors.cc:164
    #1 0x400894 in main memory_leak.cpp:4
SUMMARY: LeakSanitizer: 1024 byte(s) leaked in 1 allocation(s).
```

### 第 7.2.1 节

## 参考文献

- 1 Kostya Serebryany. 对您的 C++ 代码进行消毒, CppCon, 2014. 可在线访问 https://youtu.be/V2_80g0e0Mc.
- 2 Kostya Serebryany, 超越消毒器, CppCon, 2015. 可在线访问 https://youtu.be/qTkYDA0En6U.

## 第 7.3 节

## Clang-Tidy

- Clang-Tidy 是 C/C++ 的静态分析工具，是 Clang 的一部分
- 支持许多检查，这些检查考虑诸如：
  - 正确性
  - 效率
  - 可读性
  - 现代风格
- 在许多情况下可以自动修复代码
- 默认情况下，仅启用一小部分检查
- 可能不建议启用所有检查，因为许多无害的警告可能会掩盖指示严重问题的警告
- 网站：https://clang.llvm.org/extra/clang-tidy

### clang-tidy 命令

- 要生成编译命令文件（即 compile_commands.json），请向 cmake 命令添加以下选项：-DCMAKE_EXPORT_COMPILE_COMMANDS=ON
- 命令行形式如下：clang-tidy [options] [$source_file]...
- 某些选项包括：

| 选项 | 描述 |
|---|---|
| -checks=string | 指定要包含/排除的检查 |
| -p build_path | 将构建路径设置为 build_path |
| -version | 打印版本信息并退出 |
| -help | 打印帮助信息并退出 |
| -list-checks | 列出所有启用的检查并退出 |
| -fix | 应用建议的修复 |
| -fix-errors | 即使发现编译错误也应用建议的修复 |
| -warnings-as-errors=string | 将指定的警告视为错误 |

### 某些受支持的检查

- 未初始化的参数
- 解引用空指针
- 除以零
- 逃逸函数的栈内存地址
- 二元运算符的未定义结果
- 未初始化的数组下标
- 赋予未初始化的值
- 未初始化的分支条件
- 捕获未初始化值的块
- 从函数返回的未初始化值
- 不返回值的带返回值函数
- new-delete 不匹配
- 死代码（例如，死存储）
- 使用不安全的函数（例如，getpw, gets, mktemp, strcpy, strcat）
- 使用劣质随机数生成函数（例如，drand48）
- 后续幻灯片中有一些具体示例

### divide_by_zero.cpp

```
int func(int x) {
  if (!x) {
    return 1024 / x;
  } else {
    return x;
  }
}
```

### clang-tidy 输出：

```
divide_by_zero.cpp:3:15: warning: Division by zero [clang-analyzer-core.DivideZero]
            return 1024 / x;
                     ^
divide_by_zero.cpp:2:6: note: Assuming 'x' is 0
    if (!x) {
        ^
divide_by_zero.cpp:2:2: note: Taking true branch
    if (!x) {
        ^
divide_by_zero.cpp:3:15: note: Division by zero
    return 1024 / x;
                 ^
```

### new_delete_mismatch.cpp

```
int main() {
   char* p = new char[1024];
   delete p;
}
```

### clang-tidy 输出：

```
new_delete_mismatch.cpp:3:2: warning: 'delete' applied to a pointer that was allocated with 'new[]'; did you mean 'delete[]'? [clang-diagnostic-mismatched-new-delete]
 delete p;
 ^
new_delete_mismatch.cpp:2:12: note: allocated with 'new[]' here
 char* p = new char[1024];
          ^
new_delete_mismatch.cpp:3:2: warning: Memory allocated by 'new[]' should be deallocated by 'delete[]', not 'delete' [clang-analyzer-unix.MismatchedDeallocator]
 delete p;
 ^
new_delete_mismatch.cpp:2:12: note: Memory is allocated
 char* p = new char[1024];
          ^
new_delete_mismatch.cpp:3:2: note: Memory allocated by 'new[]' should be deallocated by 'delete[]', not 'delete'
 delete p;
 ^
```

### no_return.cpp

```
int func(int x) {
    if (x >= 0) {
        return 1;
    }
}
```

### clang-tidy 输出：

```
no_return.cpp:5:1: warning: control may reach end of non-void function
    [clang-diagnostic-return-type]
}
^
```





### stack_address_escape.cpp

```cpp
int* p;

void test() {
    int x = 42;
    p = &x;
}
```

> stack_address_escape.cpp:6:1: 警告：与局部变量 'x' 关联的栈内存地址在返回给调用者时仍被全局变量 'p' 引用。这将是一个悬空引用 [clang-analyzer-core.StackAddressEscape]
>
> stack_address_escape.cpp:6:1: 注释：与局部变量 'x' 关联的栈内存地址在返回给调用者时仍被全局变量 'p' 引用。这将是一个悬空引用

### undefined_operand.cpp

```cpp
int test() {
    int x;
    return x + 1;
}
```

```
undefined_operand.cpp:3:11: warning: The left operand of '+' is a
        garbage value [clang-analyzer-core.UndefinedBinaryOperatorResult]
    return x + 1;
         ^
undefined_operand.cpp:2:2: note: 'x' declared without an initial value
    int x;
    ^
undefined_operand.cpp:3:11: note: The left operand of '+' is a garbage
        value
    return x + 1;
         ^
```

## Section 7.3.1

### References

Daniel Jasper, 使用 Clang Tidy 保持代码健壮, Meeting C++, 柏林, 德国, 2015年12月4–5日。可在线查阅 https://youtu.be/nzCLcfH3pb0.

## Section 7.4

### Valgrind

- 可以检测许多内存管理和线程错误
- 可以详细分析程序
- 主页：http://www.valgrind.org
- valgrind 命令
- valkyrie 命令（Valgrind 中 Memcheck 和 Helgrind 工具的 GUI）

### Section 7.4.1

### References

- 1. P. Floyd. Valgrind 第1部分 — 简介。Overload, 108:14–15, 2012年4月。
- 2. P. Floyd. Valgrind 第2部分 — 基本 memcheck。Overload, 109:24–28, 2012年6月。
- 3. P. Floyd. Valgrind 第3部分 — 高级 memcheck。Overload, 110:4–7, 2012年8月。
- 4. P. Floyd. Valgrind 第4部分 — cachegrind 和 callgrind。Overload, 111:4–7, 2012年10月。
- 5. P. Floyd. Valgrind 第5部分 — massif。Overload, 112:20–24, 2012年12月。

## Section 7.5

### Gcov and LLVM Cov

### Gcov

- Gcov 是代码覆盖率分析工具
- 可以获取每行代码执行次数的基本统计信息
- 可用作提高代码效率的指南或发现程序中未经测试的部分
- GCov 是 GCC 的一部分
- 可与 GCC 或 Clang 编译器配合使用
- 为了为 GCov 生成数据，运行的程序必须经过适当插桩
- 编译器对代码进行插桩以：统计每行代码执行的次数，并在程序终止时将此信息写入数据文件
- 运行程序时，生成覆盖率数据文件
- 然后可以使用 Gcov 处理和显示覆盖率数据文件
- 网站：https://gcc.gnu.org/onlinedocs/gcc/Gcov.html

- LLVM 提供名为 llvm-cov 的程序，功能与 GCov 类似
- llvm-cov 的 gcov 子命令与 gcov 具有非常相似的接口
- 因此，此处仅详细考虑 Gcov 的情况
- 网站：http://llvm.org/docs/CommandGuide/llvm-cov.html

- 为每个需要代码覆盖率信息的程序构建
- 必须使用 GCC 或 Clang 的 --coverage 选项进行编译和链接
- 编译期间生成的每个目标文件都会生成一个块图描述（.gcno 扩展名）文件，并放置在与相应目标文件相同的目录中
- 为每个需要覆盖率信息的程序运行一次或多次
- 程序退出时，与程序关联的每个目标文件都会生成一个计数（.gcda 扩展名）文件
- 如果输出文件不存在，则创建文件
- 如果输出文件已存在，则将统计信息添加到现有统计信息中
- 即，数据文件中维护的统计信息是累积的

- 运行 gcov 程序以格式化数据以供显示
- gcov 为 sourcefile.cpp 生成 sourcefile.gcov（或此名称的转换版本）
- 优化和内联函数可能导致覆盖率统计中出现奇怪的行为
- 例如，优化可能导致多行代码合并在一起，这将导致受影响行出现异常结果

### example_main.cpp

```cpp
#include <iostream>
#include <cstdlib>
double signum(double x);
int main(int argc, char** argv) {
  if (argc < 2) {
    return 1;
  }
  double x = std::atof(argv[1]);
  std::cout << signum(x) << '\n';
}
```

### example_signum.cpp

```cpp
double signum(double x) {
  if (x > 0) {
    return 1.0;
  } else if (x < 0) {
    return -1.0;
  } else {
    return 0.0;
  }
}
```

### 示例：构建并运行程序并运行 Gcov

使用 GCC 构建示例程序 example，确保编译和链接时都使用 --coverage 选项；例如，使用如下命令序列：

```
g++ -c --coverage example_main.cpp
g++ -c --coverage example_signum.cpp
g++ -o example example_main.o example_signum.o --coverage
```

按如下方式两次运行示例程序 example：

```
example
example 1.0
```

由于示例程序运行了两次，统计信息累积自两次程序运行

运行 Gcov；例如，使用如下命令：

```
gcov example_main.o example_signum.o
```

查看生成的 .gcov 文件

### example_main.cpp.gcov

```
--  0:Source:example_main.cpp
--  0:Programs:2
--  1:#include <iostream>
--  2:#include <cstdlib>
--  3:double signum(double x);
--  2: 4:int main(int argc, char** argv) {
--  2: 5:   if (argc < 2) {
--  1: 6:     return 1;
--  --  7:   }
--  1: 8:   double x = std::atof(argv[1]);
--  1: 9:   std::cout << signum(x) << '\n';
--  7: 10:}
```

### example_signum.cpp.gcov

```
--  0:Source:example_signum.cpp
--  0:Programs:2
--  1:double signum(double x) {
--  1: 2:   if (x > 0) {
--  1: 3:     return 1.0;
#####: 4:   } else if (x < 0) {
#####: 5:     return -1.0;
--  6:   } else {
#####: 7:     return 0.0;
--  8:   }
--  9:}
```

- Lcov 是 Gcov 的图形化前端
- 从多个源文件收集 Gcov 数据并创建包含带有覆盖率信息注释的源代码的 HTML 页面
- 还提供便于导航的概览页面
- Lcov 支持语句、函数和分支覆盖率测量
- 网站：http://ltp.sourceforge.net/coverage/lcov.php

- 使用 GCC 或 Clang 构建项目，并确保编译和链接时使用 `--coverage` 选项，如之前的 Gcov 示例所示
- 运行程序以收集覆盖率数据，如之前的 Gcov 示例所示
- 使用 Lcov 处理覆盖率数据；例如，使用如下命令：
  `lcov --capture --directory . --output-file coverage.info`
- 使用 genhtml 生成 HTML 输出；例如，使用如下命令：
  `genhtml coverage.info --output-directory output`
- 在浏览器中查看；例如，使用如下命令：
  `firefox output/index.html`

### LCOV - 代码覆盖率报告

当前视图：顶级 - gcov - example_main.cpp（源代码 / 函数）
测试：coverage.info
日期：2017-07-30

| | 命中 | 总计 | 覆盖率 |
|---|---|---|---|
| 行: | 6 | 6 | 100.0 % |
| 函数: | 3 | 3 | 100.0 % |

```
: #include <iostream>
: #include <cstdlib>
: double signum(double x);
2 : int main(int argc, char** argv) {
2 :   if (argc < 2) {
1 :     return 1;
:   }
1 :   double x = std::atof(argv[1]);
1 :   std::cout << signum(x) << '\n';
7 : }
```

生成者：LCOV 版本 1.10

### LCOV - 代码覆盖率报告

当前视图：顶级 - gcov - example_signum.cpp（源代码 / 函数）
测试：coverage.info
日期：2017-07-30

| | 命中 | 总计 | 覆盖率 |
|---|---|---|---|
| 行: | 3 | 6 | 50.0 % |
| 函数: | 1 | 1 | 100.0 % |

```
1 : double signum(double x) {
2 :     if (x > 0) {
3 :         return 1.0;
4 :     } else if (x < 0) {
5 :         return -1.0;
6 :     } else {
7 :         return 0.0;
8 :     }
9 : }
```

生成者：LCOV 版本 1.10





### 第 7.5.1 节

### 参考文献

- 1. B. J. Gough, GCC入门, Network Theory Limited, 英国, 2004.
- 2. GNU编译器集合（GCC）, https://gcc.gnu.org.
- 3. LLVM Clang, https://clang.llvm.org.

## 第 7.6 节

### Catch2

- Catch2（最初称为Catch）是C++的多范式测试框架
- Catch2代表“头文件中的C++自动化测试用例”
- 主要作为单头文件库分发
- 开源；根据Boost软件许可证发布
- 由Phil Nash编写
- 官方Git仓库：http://github.com/catchorg/Catch2
- Google群组：http://groups.google.com/group/catch-forum

```cpp
#include <stdexcept>
#include <numeric>

class counter {
public:
    using count_type = std::size_t;
    static constexpr count_type max_count()
    {
        return std::numeric_limits<count_type>::max();
    }
    counter(count_type count = 0) : count_(count) {}
    count_type get_count() const {return count_;}
    void increment() {
        if (count_ == max_count())
        {
            throw std::overflow_error("counter overflow");
        }
        ++count_;
    }

private:
    count_type count_;
};
```

### 计数器类示例：测试代码

```cpp
#define CATCH_CONFIG_MAIN
#include <catch/catch.hpp>
#include "counter.hpp"

TEST_CASE("constructor", "[counter]") {
    counter x;
    CHECK(x.get_count() == 0);
    counter y(1);
    CHECK(y.get_count() == 1);
}

TEST_CASE("maximum count", "[counter]") {
    CHECK(counter::max_count() == std::numeric_limits<
counter::count_type>::max());
}

TEST_CASE("increment (no overflow)", "[counter]") {
    counter x(0);
    REQUIRE(x.get_count() == 0);
    x.increment();
    CHECK(x.get_count() == 1);
}

TEST_CASE("increment (overflow)", "[counter]") {
    counter x(counter::max_count());
    CHECK_THROWS_AS(x.increment(), std::overflow_error);
}
```

```cpp
#define CATCH_CONFIG_MAIN
#include <catch/catch.hpp>

TEST_CASE("addition") {
    float x = 0.0f;
    for (int i = 0; i < 10; ++i) {
        x += 0.1f;
    }
    CHECK(x == 1.0f);
    // may fail due to roundoff error
    CHECK(x == Approx(1.0f));
    // should pass
}
```

### 演讲 I

- 1 Phil Nash, 使用Catch2进行现代C++测试, Meeting C++, 德国柏林, 2017年11月9日. 在线观看 https://youtu.be/3tIE6X5FjDE.
- 2 Phil Nash, 使用Catch2进行现代C++测试, C++爱丁堡, 英国爱丁堡, 2017年8月14日. 在线观看 https://youtu.be/grC0S6ZK59U.
- 3 Phil Nash, 使用Catch进行测试驱动的C++, CppCon, 美国华盛顿州贝尔维尤, 2015年9月22日. 在线观看 https://youtu.be/gdzP3pAC6UI.
- 4 Phil Nash, 使用Catch进行测试驱动的C++, Meeting C++, 德国柏林, 2014年12月5–6日. 在线观看 https://youtu.be/C2LcIp56i-8.

# 第 8 部分

## 性能分析工具

## 第 8.1 节

### Perf

- Linux内核提供Perf Event（即perf_event）接口用于性能监控
- perf_event_open系统调用返回文件描述符，随后可用于收集性能信息
- 性能数据的收集通过ioctl系统调用启动和停止
- 性能数据可通过read或mmap系统调用访问
- Perf Event接口被Linux系统上的众多性能分析工具和库使用（例如，Perf和PAPI）
- 支持许多分析/跟踪功能，包括：
  - CPU性能监控计数器
  - 静态定义的跟踪点
  - 用户和内核动态跟踪点
- 关于Perf Event接口的优质文档稀缺

### Perf

- 开源分析工具
- 可在代码执行期间收集事件的聚合计数
- 可执行基于事件驱动的采样分析
- 使用Linux内核的Perf Event接口
- 非侵入式（即，无需代码插桩）
- 低开销（即，代码运行速度接近原生速度）
- 基于采样的分析除指令指针外还可收集堆栈跟踪
- 不提供函数调用次数
- 网站：https://perf.wiki.kernel.org

- 硬件事件：
  - 可由处理器性能监控单元（PMU）测量的事件
  - 示例：CPU周期（cycles）和缓存未命中（cache-misses）

- 硬件缓存事件：
  - 可由处理器PMU测量的事件
  - 示例：L1数据缓存加载未命中（L1-dcache-load-misses）和数据转换后备缓冲区加载未命中（dTLB-load-misses）

- 软件事件：
  - 基于内核计数器的低级事件
  - 示例：CPU时钟（cpu-clock）和页错误（page-faults）

- 内核跟踪点事件：
  - 内核代码中预定义的静态插桩点，可在此处收集跟踪信息
  - 示例：进入open系统调用（syscalls:sys_enter_open）和上下文切换（sched:sched_switch）

- 探测事件：
  - 动态插入内核的用户定义事件
  - 使用uprobes或kprobes创建

### 一些事件

| 事件 | 描述 |
|---|---|
| `cache-misses` | 缓存未命中 |
| `cache-references` | 缓存访问 |
| `cycles` | CPU周期 |
| `cpu-clock` | CPU墙时钟时间 |
| `instructions` | CPU指令 |
| `cs` | 上下文切换 |
| `faults` | 页错误 |

### 堆栈跟踪

- 堆栈跟踪是堆栈帧列表

### 基于事件的采样

- 使用基于事件的采样时，采样过程由一种或多种类型的事件驱动

- 每发生第n个事件时采取一个样本，其中n可以是：
  - 由用户直接指定；或
  - 由内核动态选择，以（大约）满足用户指定的平均采样率

- 默认采样事件为cycles，其平均采样率取决于Perf版本（通常为1000 Hz至4000 Hz）

- 由于CPU频率缩放，cycles事件与时间不一定具有恒定关系

- 每个样本捕获：
  - 时间戳
  - CPU编号、进程ID（PID）和线程ID（TID）
  - 指令指针
  - 堆栈跟踪（可选）

- 可执行采样：
  - 系统范围、按处理器、按程序或按线程

事件说明符由事件名称组成，可选后跟冒号和一个或多个事件修饰符

事件修饰符列表如下：

| 修饰符 | 描述 |
| :--- | :--- |
| u | 用户空间计数 |
| k | 内核计数 |
| h | 虚拟机监控程序计数 |
| i | 非空闲计数 |
| G | 来宾计数（在KVM来宾中） |
| H | 主机计数（不在KVM来宾中） |
| p | 精确度级别（即，偏移量） |
| S | 读取样本值 |
| D | 将事件固定到PMU |

- 修饰符中p的数量n以如下方式影响事件测量的精确度：

| n | 描述 |
|---|---|
| 0 | 可以有任意偏移量 |
| 1 | 必须具有恒定偏移量 |
| 2 | 请求（但不要求）具有零偏移量 |
| 3 | 必须具有零偏移量 |

- 如果要求零偏移量但不支持，将生成错误

- 事件说明符的一些示例如下：

| 事件说明符 | 含义 |
|---|---|
| `cycles::u` | 用户空间中的时钟周期 |
| `cache-misses::u` | 用户空间中的缓存未命中 |
| `cache-misses::k` | 内核中的缓存未命中 |
| `cache-misses::uppp` | 用户空间中的缓存未命中，具有零偏移量 |

### 硬件事件偏移量

- 涉及硬件计数器的测量通常使用中断
- 当事件的硬件计数器溢出时，会发生中断
- 当发生溢出中断时，CPU需要一些时间来停止处理器并准确确定溢出时哪条指令处于活动状态
- 由于这种延迟，在声称溢出时处于活动状态的指令和实际处于活动状态的指令之间，执行流中往往存在偏移
- 这种偏移称为skid
- 在某些情况下，例如，skid可能导致调用函数的事件被记录在被调用函数中
- 由于skid，在解释分析结果时必须小心





- Perf 软件由 perf 程序提供的功能

- 命令行界面的形式如下：

```
perf [options] command [args]
```

- 一些常用命令包括：

| 命令 | 描述 |
|---|---|
| list | 列出所有符号化事件类型 |
| stat | 运行命令并收集性能计数统计信息 |
| record | 运行命令并将其剖析数据记录到 Perf 数据文件 |
| report | 读取 Perf 数据（由 Perf record 创建）并显示剖析 |
| script | 读取 Perf 数据（由 Perf record 创建）并显示跟踪输出 |
| annotate | 读取 Perf 数据（由 Perf record 创建）并显示带注释的代码 |

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| --help | 打印帮助信息并退出 |
| --version | 打印版本信息并退出 |

- 列出所有符号化事件类型

- 命令行界面的形式如下：

```
perf list [event_type]
```

- 事件类型包括：

| 事件类型 | 描述 |
| --- | --- |
| hw | 硬件 |
| sw | 软件 |
| cache | 缓存 |
| tracepoint | 跟踪点 |
| pmu | PMU |
| glob_expr | 与 glob 表达式 glob_expr 匹配的任何事件 |

- 仅列出调用用户可用的事件类型

- 某些事件仅 root 用户可用

## Perf 列表示例

```
$ perf list
List of pre-defined events (to be used in -e):
branch-instructions OR branches                   [Hardware event]
branch-misses                                     [Hardware event]
bus-cycles                                        [Hardware event]
cache-misses                                      [Hardware event]
cache-references                                  [Hardware event]
cpu-cycles OR cycles                              [Hardware event]
instructions                                      [Hardware event]
ref-cycles                                        [Hardware event]
[text deleted]
alignment-faults                                  [Software event]
context-switches OR cs                            [Software event]
cpu-clock                                         [Software event]
cpu-migrations OR migrations                      [Software event]
[text deleted]
L1-dcache-load-misses                             [Hardware cache event]
L1-dcache-loads                                   [Hardware cache event]
L1-dcache-prefetch-misses                         [Hardware cache event]
L1-dcache-store-misses                            [Hardware cache event]
L1-dcache-stores                                  [Hardware cache event]
L1-icache-load-misses                             [Hardware cache event]
[text deleted]
cache-misses OR cpu/cache-misses/                 [Kernel PMU event]
cache-references OR cpu/cache-references/         [Kernel PMU event]
cpu-cycles OR cpu/cpu-cycles/                     [Kernel PMU event]
instructions OR cpu/instructions/                 [Kernel PMU event]
mem-loads OR cpu/mem-loads/                       [Kernel PMU event]
mem-stores OR cpu/mem-stores/                     [Kernel PMU event]
[text deleted]
```

- 运行命令并收集性能计数统计信息

- 命令行界面的形式如下：

```
perf stat [options] command [args]
```

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| `-e event` | 指定要收集统计信息的事件 |
| `-p pid` | 考虑现有进程 ID 上的事件 |
| `-t tid` | 考虑现有线程 ID 上的事件 |
| `-a` | 考虑所有处理器（即，系统范围） |
| `-r n` | 重复命令 n 次并打印平均值和标准偏差 |
| `-C cpu` | 仅考虑由 `cpu` 指定的 CPU |

```
$ perf stat dd if=/dev/urandom of=/dev/null bs=1K count=32K status=none
Performance counter stats for
'dd if=/dev/urandom of=/dev/null bs=1K count=32K status=none':

        1727.055828      task-clock (msec)         #    0.999 CPUs utilized
                 1      context-switches          #    0.001 K/sec
                13      cpu-migrations            #    0.008 K/sec
                60      page-faults               #    0.035 K/sec
    5,805,261,702      cycles                      #    3.361 GHz
    2,115,865,103      stalled-cycles-frontend     #   36.45% frontend cycles idle
    <not supported>    stalled-cycles-backend
   12,108,757,065      instructions                #    2.09  insns per cycle
                                                 #    0.17  stalled cycles per insn
     254,471,634      branches                    #  147.344 M/sec
        257,282      branch-misses               #    0.10% of all branches

    1.728232622 seconds time elapsed
```

- 运行命令并将其剖析数据记录到 Perf 数据文件

- 命令行界面的形式如下：

```
perf record [options] command [args]
```

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -e event | 指定事件名称 |
| -a | 从所有处理器收集数据 |
| -p pid | 从现有进程 ID pid 收集数据 |
| -t tid | 从现有线程 ID tid 收集数据 |
| -C cpu | 从 CPU cpu 收集数据 |
| -c count | 设置采样之间的事件计数为 count |
| -o file | 将输出文件设置为 file |
| -F freq | 将采样频率设置为大约 freq |
| -g | 启用调用图（即，堆栈跟踪）记录 |

- 输出文件默认为 perf.data

- 默认使用 cycles 事件，采样频率设置为版本相关值（通常，1000 Hz 到 4000 Hz）

## Perf 记录示例

```
$ perf record -g -F 99 -o perf.data dd if=/dev/urandom of=/dev/null \
  bs=1K count=3200K status=none
[ perf record: Woken up 9 times to write data ]
[ perf record: Captured and wrote 2.121 MB perf.data (16246 samples) ]
$ ls
perf.data
```

## Perf 报告命令

读取 Perf 数据（由 Perf record 创建）并显示剖析

命令行界面的形式如下：

perf report [options]

一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `-i file` | 将输入文件设置为 *文件* |
| `-v` | 增加详细程度级别 |
| `-n` | 显示每个符号的样本数 |
| `-C cpu` | 仅显示 CPU *CPU* 的事件 |
| `--pid pid` | 仅显示进程 ID *PID* 的事件 |
| `--tid tid` | 仅显示线程 ID *TID* 的事件 |
| `-d dsos` | 仅考虑 DSO/对象文件 *DSO* 中的符号 |
| `-S syms` | 仅考虑符号 *符号* |
| `-s key` | 按键 *键*（例如 PID）排序数据 |
| `--stdio` | 使用 stdio 接口 |
| `-U` | 仅显示解析为符号的条目 |
| `-D` | 转储原始跟踪数据 |

输入文件默认为 `perf.data`

## Perf 报告示例

```
$ perf record -g -e cycles:u -F 13000 -o perf.data ./array_sum
1
1
$ perf report -i perf.data -d array_sum --stdio
# To display the perf.data header info, please use --header/--header-only options.
#
# dso: array_sum
# Samples: 1K of event 'cycles:u'
# Event count (approx.): 158559166
#
# Children Self Command Symbol
# .......... .......... .......... ...................
#
79.94% 79.94% array_sum [.] naive_sum
|
---naive_sum
main
__libc_start_main
0x48e258d4c544155
7.56% 7.56% array_sum [.] improved_sum
|
---improved_sum
main
__libc_start_main
0x48e258d4c544155
#
# (For a higher level overview, try: perf report --sort comm,dso)
#
```

- 读取 Perf 数据（由 Perf record 创建）并显示跟踪输出

- 命令行界面的形式如下：

```
perf script [options]
```

- 一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `-i file` | 将输入文件设置为 `file` |
| `--pid pid` | 仅显示进程 ID `pid` 的事件 |
| `--tid tid` | 仅显示线程 ID `tid` 的事件 |
| `-C cpu` | 仅显示 CPU `cpu` 的事件 |

- 输入文件默认为 `perf.data`

## Perf 脚本示例

```
$ perf record -g -e cycles:u -F 13000 -o perf.data ./array_sum
1
$ perf script -i perf.data
array_sum 15602 2408817.214222: 1 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214230: 1 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214234: 2 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214237: 7 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214241: 25 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214245: 88 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214248: 308 cycles:u:
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214253: 1081 cycles:u:
    ffffffff8179bef0 page_fault ([kernel.kallsyms]
    cf0 _start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214270: 3147 cycles:u:
    4980 _dl_start (/usr/lib64/ld-2.20.so)

array_sum 15602 2408817.214274: 4536 cycles:u:
    4b8f _dl_start (/usr/lib64/ld-2.20.so)
    cf8 _dl_start_user (/usr/lib64/ld-2.20.so)

[text deleted]
```



- 读取 Perf 数据（由 Perf record 创建）并显示带注释的代码
- 命令行界面的形式如下：

```
perf annotate [options]
```

- 一些常见选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `-i file` | 将输入文件设置为 `file` |
| `-s sym` | 注释符号 `sym` |
| `-d dsos` | 仅考虑 DSO/对象文件 `dsos` 中的符号 |
| `-v` | 提高详细程度级别 |
| `-l` | 打印匹配的源代码行 |
| `-P` | 不缩短显示的路径名 |
| `-k file` | 将 vmlinux 路径名设置为 `file` |
| `--stdio` | 使用 stdio 接口 |
| `--no-source` | 禁用显示源代码 |

- 输入文件默认为 `perf.data`

## Perf Annotate 示例

```
$ perf record -g -e cycles:u -F 13000 -o perf.data ./array_sum
[text deleted]
$ perf annotate -i perf.data -s naive_sum -l --stdio
[text deleted]
```

```
double naive_sum(const double a[][N]) {
    ...
0.00 : 400807: push %rbp
0.00 : 400808: mov %rsp,%rbp
0.00 : 40080b: lea 0x4000(%rdi),%rcx
double sum = 0.0;
0.00 : 400812: pxor %xmm0,%xmm0
0.00 : 400816: lea 0x2000000(%rdi),%rdx
0.00 : 40081d: mov %rdi,%rax
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
sum += a[i][j];
0.00 : 400820: addsd (%rax),%xmm0
array_sum.cpp:11 100.00 : 400824: add $0x4000,%rax
[text deleted]
double naive_sum(const double a[][N]) {
    ...
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
0.00 : 40082a: cmp %rdx,%rax
0.00 : 40082d: jne 400820 <naive_sum(double const (*) [2048])+0x19>
0.00 : 40082f: add $0x8,%rdi
[text deleted]
0.00 : 400833: cmp %rcx,%rdi
0.00 : 400836: jne 400816 <naive_sum(double const (*) [2048])+0xf>
[text deleted]
    ...
    return sum;
    ...
0.00 : 400838: pop %rbp
0.00 : 400839: retq
```

## 示例：源代码

```
#include <iostream>
#include <algorithm>

constexpr int M = 4096;
constexpr int N = 4096;

[[gnu::noinline]]
double naive_sum(const double a[][N]) {
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
        for (int i = 0; i < M; ++i) {
            sum += a[i][j];
        }
    }
    return sum;
}

[[gnu::noinline]]
double improved_sum(const double a[][N]) {
    double sum = 0.0;
    for (int i = 0; i < M; ++i) {
        for (int j = 0; j < N; ++j) {
            sum += a[i][j];
        }
    }
    return sum;
}

29 int main() {
30     for (int i = 0; i < 16; ++i) {
31         static double a[M][N];
32         static double b[M][N];
33         std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
34         std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
35
36         std::cout << naive_sum(a) << ' ';
37         std::cout << improved_sum(b) << '\n';
38     }
```

```
# To display the perf.data header info, please use --header/--header-only options.
#
# dso: array_sum
# Samples: 16K of event 'cycles:u'
# Event count (approx.): 140495339983
#
# Children Self Command Symbol
# ........ ........ ........ ........ ........
#
99.97% 0.00% array_sum [.] __libc_start_main
|
|---__libc_start_main
0x46e258d4c544155
99.97% 10.92% array_sum [.] main
|
|---main
__libc_start_main
0x46e258d4c544155
82.97% 82.97% array_sum [.] naive_sum
|
|---naive_sum
main
__libc_start_main
0x46e258d4c544155
5.90% 5.90% array_sum [.] improved_sum
|
|---improved_sum
main
__libc_start_main
0x46e258d4c544155
[text deleted]
```

## naive_sum 的周期数

```
: 0000000000400807 <naive_sum(double const (*) [4096])>:
    _Z9naive_sumPA4096_Kd():
[text deleted]
    [gnu::noinline]
double naive_sum(const double a[][N]) {
0.00 : 400807: push %rbp
0.00 : 400808: mov %rsp,%rbp
0.00 : 40080b: lea 0x8000(%rdi),%rcx
    double sum = 0.0;
0.00 : 400812: pxor %xmm0,%xmm0
0.00 : 400816: lea 0x8000000(%rdi),%rdx
0.00 : 40081d: mov %rdi,%rax
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
        sum += a[i][j];
0.00 : 400820: addsd (%rax),%xmm0
    400824: add $0x8000,%rax
array_sum.cpp:12 99.93 : 400824:
[text deleted]
    for (int j = 0; j < N; ++j) {
    for (int i = 0; i < M; ++i) {
0.07 : 40082a: cmp %rdx,%rax
0.00 : 40082d: jne 400820 <naive_sum(double const (*) [4096])+0x19>
0.00 : 40082f: add $0x8,%rdi
[text deleted]
    [gnu::noinline]
double naive_sum(const double a[][N]) {
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
0.00 : 400833: cmp %rcx,%rdi
0.00 : 400836: jne 400816 <naive_sum(double const (*) [4096])+0xf>
    for (int i = 0; i < M; ++i) {
        sum += a[i][j];
    }
    }
    return sum;
}
0.00 : 400838: pop %rbp
0.00 : 400839: retq
```

```
: 000000000040083a <improved_sum(double const (*) [4096])>:
: _Z12improved_sumPA4096_Kd():
[text deleted]
: [gnu::noinline]
: double improved_sum(const double a[][N]) {
0.00 : 40083a: push %rbp
0.00 : 40083b: mov %rsp,%rbp
0.00 : 40083e: lea 0x8000000(%rdi),%rdx
: double sum = 0.0;
0.00 : 400845: pxor %xmm0,%xmm0
0.00 : 400849: lea 0x8000(%rdi),%rax
: for (int i = 0; i < M; ++i) {
: for (int j = 0; j < N; ++j) {
: sum += a[i][j];
0.00 : 400850: addsd (%rdi),%xmm0
array_sum.cpp:23 99.70 : 400854: add $0x8,%rdi
[text deleted]
: for (int i = 0; i < M; ++i) {
: for (int j = 0; j < N; ++j) {
0.30 : 400858: cmp %rax,%rdi
0.00 : 40085b: jne 400850 <improved_sum(double const (*) [4096])+0x16>
: }
: [gnu::noinline]
: double improved_sum(const double a[][N]) {
: double sum = 0.0;
: for (int i = 0; i < M; ++i) {
0.00 : 40085d: cmp %rdx,%rdi
0.00 : 400860: jne 400849 <improved_sum(double const (*) [4096])+0xf>
: for (int j = 0; j < N; ++j) {
: sum += a[i][j];
: }
: }
: return sum;
: }
0.00 : 400862: pop %rbp
0.00 : 400863: retq
```

## 缓存未命中分析

```
# To display the perf.data header info, please use --header/--header-only options.
#
# dso: array_sum
# Samples: 25K of event 'cache-misses:u'
# Event count (approx.): 256620000
#
# Children            Self            Command           Symbol
# ........ ........ ........ ........ ........ ........ ........ ........ ........ ........
#
99.99% | 0.00% array_sum [.] __libc_start_main
|
|---__libc_start_main
0x46e258d4c544155
99.99% | 3.67% array_sum [.] main
|
|---main
__libc_start_main
0x46e258d4c544155
93.74% | 93.73% array_sum [.] naive_sum
|
|---naive_sum
main
__libc_start_main
0x46e258d4c544155
2.58% | 2.58% array_sum [.] improved_sum
|
|---improved_sum
main
__libc_start_main
0x46e258d4c544155
[text deleted]
```

```
: 0000000000400807 <naive_sum(double const (*) [4096])>:
:_Z9naive_sumPA4096_Kd():
[text deleted]
:[gnu::noinline]
double naive_sum(const double a[][N]) {
0.00 : 400807: push %rbp
0.00 : 400808: mov %rsp,%rbp
0.00 : 40080b: lea 0x8000(%rdi),%rcx
double sum = 0.0;
0.00 : 400812: pxor %xmm0,%xmm0
0.00 : 400816: lea 0x8000000(%rdi),%rdx
0.00 : 40081d: mov %rdi,%rax
for (int j = 0; j < N; ++j) {
for (int i = 0; i < M; ++i) {
sum += a[i][j];
0.00 : 400820: addsd (%rax),%xmm0
array_sum.cpp:12 99.93 : 400824: add $0x8000,%rax
[text deleted]
for (int j = 0; j < N; ++j) {
for (int i = 0; i < M; ++i) {
0.07 : 40082a: cmp %rdx,%rax
0.00 : 40082d: jne 400820 <naive_sum(double const (*) [4096])+0x19>
0.00 : 40082f: add $0x8,%rdi
[text deleted]
:[gnu::noinline]
double naive_sum(const double a[][N]) {
double sum = 0.0;
for (int j = 0; j < N; ++j) {
0.00 : 400833: cmp %rcx,%rdi
0.00 : 400836: jne 400816 <naive_sum(double const (*) [4096])+0xf>
for (int i = 0; i < M; ++i) {
sum += a[i][j];
}
}
return sum;
0.00 : 400838: pop %rbp
0.00 : 400839: retq
```

```
: 000000000040083a <improved_sum(double const (*) [4096])>:
:_Z12improved_sumPA4096_Kd():
[text deleted]
:[gnu::noinline]
double improved_sum(const double a[][N]) {
0.00 : 40083a: push %rbp
0.00 : 40083b: mov %rsp,%rbp
0.00 : 40083e: lea 0x8000000(%rdi),%rdx
double sum = 0.0;
0.00 : 400845: pxor %xmm0,%xmm0
0.00 : 400849: lea 0x8000(%rdi),%rax
for (int i = 0; i < M; ++i) {
for (int j = 0; j < N; ++j) {
sum += a[i][j];
0.00 : 400850: addsd (%rdi),%xmm0
array_sum.cpp:23 99.70 : 400854: add $0x8,%rdi
[text deleted]
for (int i = 0; i < M; ++i) {
for (int j = 0; j < N; ++j) {
0.30 : 400858: cmp %rax,%rdi
0.00 : 40085b: jne 400850 <improved_sum(double const (*) [4096])+0x16>
}
:[gnu::noinline]
double improved_sum(const double a[][N]) {
double sum = 0.0;
for (int i = 0; i < M; ++i) {
0.00 : 40085d: cmp %rdx,%rdi
0.00 : 400860: jne 400849 <improved_sum(double const (*) [4096])+0xf>
for (int j = 0; j < N; ++j) {
sum += a[i][j];
}
}
return sum;
0.00 : 400862: pop %rbp
0.00 : 400863: retq
```





- 避免与程序表现出的周期性行为同步采样（例如，由超时或循环引起）

- 由于程序员通常将超时（及其他与时序相关）值选为“整”数，例如 0.01 s 的整数倍，因此选择 99 Hz 而非 100 Hz，或 999 Hz 而非 1000 Hz 的采样频率可能有益

- 基于采样的性能分析只有在收集足够数量的样本时才能提供有意义的结果

- 可以使用 `taskset` 命令将进程绑定到特定 CPU

- 可能希望强制单线程程序在固定 CPU 上运行，以免迁移影响测量（例如，由于缓存效应）

## Flame Graphs

- 火焰图提供了一种可视化堆栈跟踪集合的方法

- 对于可视化使用采样（例如 Perf）收集堆栈跟踪的分析器的输出很有用

- 堆栈跟踪表示为一列方框，每个方框对应堆栈跟踪中的一个函数

- 堆栈跟踪时正在执行的函数显示在列的顶部

- 垂直方向对应堆栈深度

- 水平方向跨越堆栈跟踪集合（不表示时间）

- 从左到右的顺序没有特殊含义

- 当相同的函数方框水平相邻时，将其合并

- 每个函数方框的宽度显示该函数在堆栈跟踪祖先的一部分中出现的频率

- 方框更宽的函数在堆栈跟踪中出现的频率高于方框较窄的函数

重置 缩放 火焰图 搜索

- SPL:raster..
- SPL::rasterize::Triangle_scan_line_int, Mesh..
- Mesh_generator::calc_face_se
- Mesh_generator::calc_face_priority_se
- Mesh_generator::calc_triangulation_cost
- Mesh_generator::lawson_optimize
- Mesh_generator::operator
- main_make_mesh
- __libc_start_main
- [unknown]
- make_mesh

## Generating Flame Graphs

- 可以使用从以下网址获取的软件从 Perf 数据生成火焰图：
  https://github.com/brendangregg/FlameGraph

- 需要使用 stackcollapse-perf.pl 和 flamegraph.pl 程序

- 通过 Perf script 命令将 Perf 数据从二进制格式转换为文本格式；例如：
  `perf script -i perf.data > tmp.perf`

- 通过 stackcollapse-perf.pl 命令将堆栈样本折叠为单行；例如：
  `stackcollapse-perf.pl tmp.perf > tmp.folded`

- 通过 flamegraph.pl 命令生成 SVG 格式的火焰图；例如：
  `flamegraph.pl tmp.folded > flamegraph.svg`

### Section 8.1.1

### References

- 1. Brendan Gregg，Netflix 的 Linux 性能分析，南加州 Linux 博览会 (SCaLE)，美国加州洛杉矶，2015 年 2 月 27 日。可在线查阅 https://youtu.be/_Ik8oiQvWgo。

- 2. Mans Rullgard，使用 perf 套件进行性能分析，嵌入式 Linux 会议，2015 年 3 月，美国圣何塞，加州。可在线查阅 https://youtu.be/kWnx6eOGVYo。

- 3. Chandler Carruth，调优 C++：基准测试、CPU 和编译器！天哪！, CppCon，美国华盛顿州贝尔维尤，2015 年 9 月 24 日。可在线查阅 https://youtu.be/nXaxk27zwlk。

- 4. Brendan Gregg，使用火焰图实现卓越性能，大型系统管理员大会 (LISA)，美国华盛顿特区，2013 年 11 月。可在线查阅 https://youtu.be/nZfNehCzGdw。

- B. Gregg，火焰图，ACM Queue，2016 年 3 月，第 1–28 页。

## Section 8.2

### 性能 API (PAPI) 软件

### 动机

- 通常很容易大致确定代码中哪些部分运行缓慢

- 有时更难以准确确定代码运行缓慢的具体原因（即瓶颈的确切原因）

- 通常需要考虑诸如以下因素：
  - 缓存行为
  - 内存和资源竞争
  - 浮点效率
  - 分支行为

- 通常，处理器本身处于提供与上述因素相关信息的最佳位置

- 硬件性能计数器是用于测量处理器性能各个方面的专用寄存器

- 硬件计数器可以深入了解：
  - 时序
  - 缓存行为（例如，缓存未命中和缓存一致性协议事件）
  - 分支行为（例如，错误的分支预测）
  - 流水线行为（例如，停顿）
  - 内存和资源访问模式
  - 浮点效率
  - 每周期指令数

- 可以通过以下方式获取硬件计数器信息：
  - 子程序或基本块粒度
  - 进程或线程归属

- 提供通常难以通过其他方式轻松获得的低级信息

- 对性能分析和调优很有用（例如，识别代码中的瓶颈）

- 使用硬件性能计数器没有或只有很小的开销

### 性能 API (PAPI) 软件

- 性能 API (PAPI) 软件提供可移植且高效的 API，用于访问现代处理器上的硬件性能计数器

- 更一般地，它允许监控各种组件（如 CPU、网络接口卡和电源监视器）的系统信息

- 由库和多个实用程序组成

- 开源

- 使用 C 语言编写

- 支持大多数主流基于 Unix 的操作系统（例如，Linux、OS X 和其他 Unix 变体）；旧版本支持 Microsoft Windows

- 支持大多数现代处理器（例如，Intel 和 AMD 32 位和 64 位 x86、ARM、MIPS、Intel Itanium II、UltraSparc I、II 和 III，以及 IBM Power 4、5、6 和 7）

- 网站：http://icl.utk.edu/papi

- 事件只是可以计数的某个操作

- **原生事件**：以平台相关方式指定并直接对应特定硬件计数器的事件

- 可用的原生事件取决于底层硬件

- **预设事件**：以平台无关方式指定，然后映射到适当原生事件（例如，PAPI_TOT_INS）的事件

- **派生事件**：从多个原生事件派生的预设事件

- 如果硬件不直接支持对特定事件进行计数，有时可以通过原生事件的组合来计算事件计数

- 例如，PAPI_L1_TCM 可能源自 L1 数据未命中加上 L1 指令未命中

- 预设事件通常适用于大多数处理器，而在不存在相应原生事件的情况下使用派生事件

支持哪些事件以及支持的哪些事件组合可以一起使用取决于硬件

硬件通常对可同时监控的事件数量有上限

某些事件通常不能与其他事件一起使用（即使未超过事件数量上限）

可以使用 papi_avail 或 papi_native_avail 实用程序（稍后讨论）来确定可用硬件计数器的数量

可以使用 papi_avail 实用程序（稍后讨论）来确定支持哪些预设事件

可以使用 papi_native_avail 实用程序（稍后讨论）来确定支持哪些原生事件

可以使用 papi_event_chooser 实用程序（稍后讨论）来确定哪些事件可以与哪些其他事件一起使用

- 必须包含头文件 `papi.h`

- 库使用函数 `PAPI_library_init` 初始化

- 取决于使用的函数，可能需要显式初始化库

- 调用低级 API

- 比低级 API 更易于使用

- 通常足以满足更基本的测量需求

- 仅适用于预设事件

- 高级接口函数会在需要时初始化库（因此无需显式调用 `PAPI_library_init`）

| 函数 | 描述 |
|---|---|
| PAPI_accum_counters | 将当前计数添加到数组并重置计数器 |
| PAPI_flips | 获取浮点指令速率以及实时和处理器时间 |
| PAPI_flops | 获取浮点操作速率以及实时和处理器时间 |
| PAPI_ipc | 获取每周期指令数以及实时和处理器时间 |
| PAPI_num_counters | 获取系统上可用的硬件计数器数量 |
| PAPI_read_counters | 将当前计数复制到数组并重置计数器 |
| PAPI_start_counters | 开始计数硬件事件 |
| PAPI_stop_counters | 停止计数器并返回当前计数 |





## 指令组合

| Name | Description |
|---|---|
| PAPI_LD_INS | 加载指令数量 |
| PAPI_SR_INS | 存储指令数量 |
| PAPI_LST_INS | 加载/存储指令数量 |
| PAPI_BR_INS | 分支指令数量 |
| PAPI_INT_INS | 整数指令数量 |
| PAPI_FP_INS | 浮点指令数量 |
| PAPI_VEC_INS | 向量/SIMD 指令数量 |
| PAPI_VEC_SP | 单精度向量/SIMD 指令数量 |
| PAPI_VEC_DP | 双精度向量/SIMD 指令数量 |
| PAPI_TOT_INS | 指令总数 |

## 时钟周期

| Name | Description |
| --- | --- |
| PAPI_TOT_CYC | 时钟周期总数 |

## 浮点运算

| Name | Description |
| --- | --- |
| PAPI_FP_OPS | 浮点运算次数 |
| PAPI_SP_OPS | 已执行的浮点运算次数，已优化为计算缩放单精度向量操作 |
| PAPI_DP_OPS | 已执行的浮点运算次数，已优化为计算缩放双精度向量操作 |

## 转换后备缓冲区 (TLB)

| Name | Description |
| --- | --- |
| PAPI_TLB_DM | 数据 TLB 缺失次数 |
| PAPI_TLB_IM | 指令 TLB 缺失次数 |
| PAPI_TLB_TL | TLB 缺失总数 |

## L1 缓存行为

| Name | Description |
|---|---|
| PAPI_L1_DCA | L1 数据缓存访问次数 |
| PAPI_L1_DCH | L1 数据缓存命中次数 |
| PAPI_L1_DCM | L1 数据缓存缺失次数 |
| PAPI_L1_DCR | L1 数据缓存读取次数 |
| PAPI_L1_DCW | L1 数据缓存写入次数 |
| PAPI_L1_ICA | L1 指令缓存访问次数 |
| PAPI_L1_ICH | L1 指令缓存命中次数 |
| PAPI_L1_ICM | L1 指令缓存缺失次数 |
| PAPI_L1_ICR | L1 指令缓存读取次数 |
| PAPI_L1_ICW | L1 指令缓存写入次数 |
| PAPI_L1_LDM | L1 加载缺失次数 |
| PAPI_L1_STM | L1 存储缺失次数 |
| PAPI_L1_TCA | L1 缓存访问总数 |
| PAPI_L1_TCH | L1 缓存命中总数 |
| PAPI_L1_TCM | L1 缓存缺失总数 |
| PAPI_L1_TCR | L1 缓存读取总数 |
| PAPI_L1_TCW | L1 缓存写入总数 |

## L2 和 L3 缓存行为

| Name | Description |
| :--- | :--- |
| PAPI_L2_LDM | L2 加载缺失次数 |
| PAPI_L2_STM | L2 存储缺失次数 |
| PAPI_L2_TCA | L2 缓存访问总数 |
| PAPI_L2_TCH | L2 缓存命中总数 |
| PAPI_L2_TCM | L2 缓存缺失总数 |
| PAPI_L2_TCR | L2 缓存读取总数 |
| PAPI_L2_TCW | L2 缓存写入总数 |
| PAPI_L3_LDM | L3 加载缺失次数 |
| PAPI_L3_STM | L3 存储缺失次数 |
| PAPI_L3_TCA | L3 缓存访问总数 |
| PAPI_L3_TCH | L3 缓存命中总数 |
| PAPI_L3_TCM | L3 缓存缺失总数 |
| PAPI_L3_TCR | L3 缓存读取总数 |
| PAPI_L3_TCW | L3 缓存写入总数 |

- 最常用的事件通常与缓存行为相关

- 每周期指令数可从以下事件计算得出：
  - PAPI_TOT_CYC 和 PAPI_TOT_INS

- L1 缓存数据缺失率可从以下事件计算得出：
  - PAPI_L1_DCM 和 PAPI_L1_DCA；或
  - PAPI_L1_DCM 和 PAPI_L1_DCH；或
  - PAPI_L1_DCM、PAPI_LD_INS 和 PAPI_SR_INS

- L2 缓存（总）缺失率可从以下事件计算得出：
  - PAPI_L2_TCM 和 PAPI_L2_TCA；或
  - PAPI_L2_TCM 和 PAPI_L2_TCH；或
  - PAPI_L2_TCM、PAPI_LD_INS 和 PAPI_SR_INS

## 使用 PAPI 高级接口的代码示例

```cpp
#include <iostream>
#include <papi.h>

void do_work() {for (volatile auto i = 1'000'000; i > 0; --i) {}}

int main() {
    constexpr int num_events = 2;
    int events[num_events] = {PAPI_TOT_INS, PAPI_TOT_CYC};
    long long values[num_events];
    if (PAPI_start_counters(events, num_events) != PAPI_OK)
    {std::cerr << "cannot start counters\n"; return 1;}
    do_work();
    if (PAPI_stop_counters(values, num_events) != PAPI_OK)
    {std::cerr << "cannot stop counters\n"; return 1;}
    for (auto i : values) {std::cout << i << '\n';}
}
```

- 低级 API 中提供几十个函数
- 提供更高的效率和功能
- 可获取更详细的硬件信息
- 低级接口使用事件集
- 事件集：要监控的事件集合
- 下一张幻灯片列出了一些低级 API 函数
- 低级接口函数不会初始化库（因此必须显式调用 `PAPI_library_init`）

## PAPI 低级接口中的一些函数

| Function | Description |
| :--- | :--- |
| `PAPI_library_init` | 初始化 PAPI 库 |
| `PAPI_shutdown` | 清理 PAPI 库 |
| `PAPI_create_eventset` | 创建事件集 |
| `PAPI_destroy_eventset` | 销毁空事件集 |
| `PAPI_cleanup_eventset` | 从事件集中移除所有事件 |
| `PAPI_add_event` | 向事件集中添加预设或原生硬件事件 |
| `PAPI_add_events` | 向事件集中添加多个预设或原生硬件事件 |
| `PAPI_start` | 开始计数事件集中的硬件事件 |
| `PAPI_read` | 从事件集中读取硬件计数器 |
| `PAPI_reset` | 重置事件集中的硬件事件计数 |
| `PAPI_accum` | 将事件集中的硬件计数器添加到数组元素并重置计数器 |
| `PAPI_stop` | 停止计数事件集中的硬件事件 |

## 使用 PAPI 低级接口的代码示例

```cpp
#include <iostream>
#include <papi.h>

void do_work() {for (volatile auto i = 1'000'000; i > 0; --i) {}}

int main() {
	constexpr int num_events = 2;
	int event_set = PAPI_NULL;
	int events[num_events] = {PAPI_TOT_INS, PAPI_TOT_CYC};
	long long values[num_events];
	if (PAPI_library_init(PAPI_VER_CURRENT) != PAPI_VER_CURRENT)
	{std::cerr << "cannot initialize\n"; return 1;}
	if (PAPI_create_eventset(&event_set) != PAPI_OK)
	{std::cerr << "cannot create event set\n"; return 1;}
	if (PAPI_add_events(event_set, events, num_events) != PAPI_OK)
	{std::cerr << "cannot add events\n"; return 1;}
	if (PAPI_start(event_set) != PAPI_OK)
	{std::cerr << "cannot start\n"; return 1;}
	do_work();
	if (PAPI_stop(event_set, values) != PAPI_OK)
	{std::cerr << "cannot stop\n"; return 1;}
	if (PAPI_cleanup_eventset(event_set) != PAPI_OK)
	{std::cerr << "cannot cleanup event set\n"; return 1;}
	if (PAPI_destroy_eventset(&event_set) != PAPI_OK)
	{std::cerr << "cannot destroy event set\n"; return 1;}
	for (auto i : values) {std::cout << i << '\n';}
}
```

| Name | Description |
| :--- | :--- |
| `papi_avail` | 提供 PAPI 预设事件的可用性和详细信息 |
| `papi_clockres` | 测量并报告 PAPI 计时器的时钟延迟和分辨率 |
| `papi_cost` | 计算基本 PAPI 操作的执行时间开销 |
| `papi_command_line` | 从命令行执行 PAPI 预设或原生事件 |
| `papi_decode` | 提供 PAPI 预设事件的可用性和详细信息 |
| `papi_event_chooser` | 给定命名事件列表，列出可与它们一起计数的其他事件 |
| `papi_mem_info` | 提供当前处理器内存架构信息 |
| `papi_native_avail` | 提供 PAPI 原生事件的详细信息 |
| `papi_version` | 提供 PAPI 版本信息 |

可用事件和硬件信息。

```
PAPI Version            : 5.3.2.0
Vendor string and code  : GenuineIntel (1)
Model string and code   : Intel(R) Core(TM) i7-3820QM CPU @ 2.70GHz (58)
CPU Revision            : 9.000000
CPUID Info              : Family: 6 Model: 58 Stepping: 9
CPU Max Megahertz       : 3700
CPU Min Megahertz       : 1200
Hdw Threads per core    : 2
Cores per Socket        : 4
Sockets                 : 1
NUMA Nodes              : 1
CPUs per Node           : 8
Total CPUs              : 8
Running in a VM         : no
Number Hardware Counters: 11
Max Multiplex Counters  : 64
```

| Name | Code | Avail | Deriv | Description (Note) |
|---|---|---|---|---|
| PAPI_L1_DCM | 0x80000000 | 是 | 否 | L1 数据缓存缺失次数 |
| PAPI_L1_ICM | 0x80000001 | 是 | 否 | L1 指令缓存缺失次数 |
| PAPI_L2_DCM | 0x80000002 | 是 | 是 | L2 数据缓存缺失次数 |
| PAPI_L2_ICM | 0x80000003 | 是 | 否 | L2 指令缓存缺失次数 |
| PAPI_L3_DCM | 0x80000004 | 否 | 否 | L3 数据缓存缺失次数 |
| PAPI_L3_ICM | 0x80000005 | 否 | 否 | L3 指令缓存缺失次数 |
| PAPI_L1_TCM | 0x80000006 | 否 | 是 | L1 缓存缺失次数 |
| PAPI_L2_TCM | 0x80000007 | 是 | 否 | L2 缓存缺失次数 |
| PAPI_L3_TCM | 0x80000008 | 是 | 否 | L3 缓存缺失次数 |
| [99 行已删除] | | | | |

在 108 个可能事件中，43 个可用，其中 14 个为派生事件。

avail.c 已通过





## 内存缓存和 TLB 层次结构信息.

## TLB 信息.

如果支持多种页面大小，每个 TLB 级别可能有多个描述符.

- L1 数据 TLB:
- 页面大小: 4 KB
- 条目数: 64
- 相联度: 4

[其他 TLB 信息已删除]

## 缓存信息.

- L1 数据缓存:
- 总大小: 32 KB
- 行大小: 64 B
- 行数: 512
- 相联度: 8

- L1 指令缓存:
- 总大小: 32 KB
- 行大小: 64 B
- 行数: 512
- 相联度: 8

- L2 统一缓存:
- 总大小: 256 KB
- 行大小: 64 B
- 行数: 4096
- 相联度: 8

[L3 统一缓存的信息已删除]

mem_info.c 已通过

## 可用原生事件和硬件信息.

| 项目 | 值 |
|---|---|
| PAPI 版本 | 5.3.2.0 |
| 厂商字符串和代码 | GenuineIntel (1) |
| 型号字符串和代码 | Intel(R) Core(TM) i7-3820QM CPU @ 2.70GHz (58) |
| CPU 修订版 | 9.000000 |
| CPUID 信息 | Family: 6 Model: 58 Stepping: 9 |
| CPU 最大频率 (MHz) | 3700 |
| CPU 最小频率 (MHz) | 1200 |
| 每核硬件线程数 | 2 |
| 每插槽核心数 | 4 |
| 插槽数 | 1 |
| NUMA 节点数 | 1 |
| 每节点 CPU 数 | 8 |
| CPU 总数 | 8 |
| 在虚拟机中运行 | 否 |
| 硬件计数器数量 | 11 |
| 最大多路复用计数器数 | 64 |

### 组件: perf_event 中的原生事件

[行已删除]

| perf::L1-DCACHE-LOADS |
|---|
| L1 缓存加载访问 |

[行已删除]

### 组件: coretemp 中的原生事件

[行已删除]

| coretemp::hwmon0:temp1_input |
|---|
| 摄氏度，acpitz 模块，标签？ |

[行已删除]
已报告的事件总数: 322 已通过
native_avail.c

### 第 8.2.1 节

## 参考文献

- 1. B. Sprunt. 性能监控硬件基础. IEEE Micro, 22(4):64–71, 2002年7月.
- 2. P. Mucci, 使用 PAPI 进行性能监控. Dr. Dobb's Journal, 2005年6月. 在线可用: http://www.drdobbs.com/tools/performance-monitoring-with-papi/184406109.

## 第 8.3 节

## Gprof

- 用于代码执行分析的开源工具
- 可用于从程序运行中收集统计信息，包括：
  - 每个函数花费的时间
  - 每个函数被调用的次数
  - 每个函数的调用者和被调用者（即调用图信息）
- 基于代码编译器插桩和采样
- 适用于 GCC 和 Clang 编译器
- 添加到代码中的插桩收集函数调用信息，用于生成调用图和函数调用计数
- 代码执行时序通过运行时统计采样完成
- 通过中断程序以固定间隔探测程序计数器
- 典型采样周期为每秒 100 或 1000 个样本

## 对 Gprof 的评论

- 由于采样是统计过程，时序测量不精确（即仅为统计近似）

- 如果 *采样样本过少*（例如，短时间运行的程序），时序测量非常不准确

- 插桩造成的开销可能相当高（约 30% 到 260%）

- *开销会扭曲时序测量*（例如，添加到代码中的插桩会改变代码时序），因此有无分析的代码时序可能潜在差异很大

- 可能无法正确处理多线程应用程序

- 无法分析共享库

- 无法测量内核模式下花费的时间（例如，系统调用）；仅分析用户空间代码

- 对包含非平凡循环（例如，互递归）的调用图存在困难

- 命令行接口形式如下：
  `gprof [options] [executable_file] [profile_file...]`
- `executable_file` 默认为 `a.out`
- `profile_file` 默认为 `gmon.out`
- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -b | 省略输出中所有字段含义的说明 |
| -I dirs | 将目录 dirs 添加到源文件搜索路径 |
| -p | 显示扁平概况 |
| -q | 显示调用图 |
| -h | 打印帮助信息并退出 |
| -s | 汇总分析数据文件中的信息并写入 gmon.sum |

## 使用 Gprof

- 使用 `-pg` 选项编译和链接程序；例如：
  ```
  g++ -c -pg -g -O example_1.cpp
  g++ -c -pg -g -O example_2.cpp
  g++ -pg -g -O -o example example_1.o example_2.o
  ```

- 运行程序将生成分析数据文件 `gmon.out`；例如：
  `example`

- 运行 `gprof` 分析分析数据；例如：
  `gprof example`

- 多个 `gmon` 文件可以通过 `gprof -s` 合并，以累积程序多次运行的数据

- `gprof2dot` 可用于将调用图转换为图形形式

- 输出可以以以下形式生成：
  - 扁平概况
  - 调用图

- 扁平概况报告：
  - 每个函数占总执行时间的比例
  - 每个函数被调用的次数
  - 输出按百分比排序

- 调用图报告：
  - 对于每个函数，哪些函数调用了它，它调用了哪些其他函数，以及调用次数
  - 每个函数子程序花费时间的估计

- 扁平概况有助于识别最耗时的函数

- 调用图有助于识别可以消除函数调用的位置

## 示例：源代码

```cpp
#include <algorithm>

constexpr int M = 1024;
constexpr int N = 1024;
constexpr int P = 1024;

// c += a * b
void naive_matmul(const double a[][N], const double b[][P],
    double c[][P]) {
  for (int i = 0; i < M; ++i) {
    for (int j = 0; j < N; ++j) {
      for (int k = 0; k < P; ++k)
        {c[i][j] += a[i][k] * b[k][j];}
    }
  }
}

// c += a * b
void improved_matmul(const double a[][N], const double b[][P],
    double c[][P]) {
  for (int i = 0; i < M; ++i) {
    for (int k = 0; k < P; ++k) {
      for (int j = 0; j < N; ++j)
        {c[i][j] += a[i][k] * b[k][j];}
    }
  }
}

int main(int argc, char** argv) {
    static double a[M][N];
    static double b[N][P];
    static double c0[M][P];
    static double c1[M][P];
    std::fill_n(&a[0][0], M * N, 1.0);
    std::fill_n(&b[0][0], N * P, 1.0);
    std::fill_n(&c0[0][0], M * P, 0.0);
    naive_matmul(a, b, c0);
    std::fill_n(&a[0][0], M * N, 1.0);
    std::fill_n(&b[0][0], N * P, 1.0);
    std::fill_n(&c1[0][0], M * P, 0.0);
    improved_matmul(a, b, c1);
}
```

- 表格中的每一行对应一个函数

- 表格中的列含义如下：

- % time: 该函数占程序总运行时间的百分比

- cumulative seconds: 该函数及其上方列出的函数所占秒数的累计和

- self seconds: 仅由该函数本身占用的秒数（即不包括子函数）

- calls: 如果对该函数进行了分析，则为其被调用的次数，否则为空

- self ms/call: 如果对该函数进行了分析，则为每次调用在该函数中花费的平均毫秒数（不包括子函数），否则为空

- total ms/call: 如果对该函数进行了分析，则为每次调用在该函数及其子函数中花费的平均毫秒数，否则为空

- name: 函数名

- 表格条目首先按 self seconds 排序，然后按函数名排序





## Flat profile

每个样本计为 0.01 秒。

| % 时间 | 累计秒数 | 自身秒数 | 调用次数 | 自身秒/调用 | 总秒/调用 | 名称 |
|---|---|---|---|---|---|---|
| 89.48 | 7.55 | 7.55 | 1 | 7.55 | 7.55 | naive_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024]) |
| 11.23 | 8.50 | 0.95 | 1 | 0.95 | 0.95 | improved_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024]) |
| 0.12 | 8.51 | 0.01 | | | | |
| 0.00 | 8.51 | 0.00 | 1 | 0.00 | 0.00 | main |
| | | | | | | _GLOBAL__sub_I__Z12naive_matmulPA1024_KdS1_PA1024_d |

## Call graph description

- 表格描述了程序的调用图
- 表格中每个函数占一个多行条目，每个条目包含该函数及其调用者和被调用者的信息
- 左侧带有索引编号的行列出当前函数
- 当前函数上方的行列出其调用者
- 当前函数下方的行列出其被调用者
- 对于当前函数，字段含义如下：
  - index: 此函数的唯一整数索引
  - % time: 此函数及其子函数耗时占总时间的百分比
  - self: 在此函数中花费的总时间
  - children: 由其子函数传播到此函数的总时间
  - called: 此函数非递归调用的次数（可能后跟“+”和递归调用次数）
  - name: 此函数的名称（索引打印在其后）

- 对于当前函数的每个父函数，字段含义如下：
  - self: 从函数直接传播到此父函数的时间量
  - children: 从函数的子函数传播到此父函数的时间量
  - called: 父函数调用此函数的次数，后跟“/”，后跟此函数被调用的总次数
  - name: 此父函数的名称（其索引打印在名称后）

- 如果无法确定当前函数的父函数，则在名称字段中打印“<spontaneous>”

- 对于当前函数的每个子函数，字段含义如下：
  - self: 从子函数直接传播到当前函数的时间量
  - children: 从子函数的子函数传播到当前函数的时间量
  - called: 当前函数调用子函数的次数，后跟“/”，后跟子函数被调用的总次数
  - name: 函数名称（后跟其索引）

## Call graph

粒度：每个样本命中覆盖 2 字节，占 8.51 秒的 0.12%

| 索引 | % 时间 | 自身 | 子函数 | 调用 | 名称 |
|---|---|---|---|---|---|
| [1] | 100.0 | 0.01 | 8.50 | | <spontaneous> |
| | | 7.55 | 0.00 | 1/1 | main [1] |
| | | | | | naive_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024]) [2] |
| | | 0.95 | 0.00 | 1/1 | improved_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024]) [3] |
| | | 7.55 | 0.00 | 1/1 | main [1] |
| [2] | 88.7 | 7.55 | 0.00 | 1 |
| | | | | | naive_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024]) [2] |
| | | 0.95 | 0.00 | 1/1 | main [1] |
| [3] | 11.1 | 0.95 | 0.00 | 1 |
| | | | | | improved_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024]) [3] |
| | | 0.00 | 0.00 | 1/1 | __libc_csu_init [16] |
| [10] | 0.0 | 0.00 | 0.00 | 1 |
| | | | | | _GLOBAL__sub_I__Z12naive_matmulPA1024_KdS1_PA1024_d [10] |

## 按函数名索引

- [10] _GLOBAL__sub_I__Z12naive_matmulPA1024_KdS1_PA1024_d (matmul_array.cpp) [3]
- improved_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024])
- [2] naive_matmul(double const (*) [1024], double const (*) [1024], double (*) [1024])
- [1] main

### 第 8.3.1 节

## 参考文献

- 1. S. L. Graham, P. B. Kessler, 和 M. K. McKusick. gprof：调用图执行分析器。*ACM SIGPLAN Notices*，17(6):120–126，1982 年 6 月.
- 2. S. L. Graham, P. B. Kessler, 和 M. K. McKusick. gprof：调用图执行分析器。*ACM SIGPLAN Notices*，39(4):49–57，2004 年 4 月.

## 第 8.4 节

## Valgrind/Callgrind

## Valgrind

- 基于仿真的调试和分析工具套件
- 开源
- 在软件中模拟 CPU
- 网站：http://valgrind.org

- 收集程序的函数调用图信息，并测量执行的指令数量和缓存行为
- 其本身不测量执行时间；但提供足够信息来估算时钟周期（如 KCachegrind 所做）
- 可用于确定程序范围、按函数和按源代码行的缓存命中/未命中次数及未命中率
- 模拟 L1 指令/数据缓存和 L2 缓存
- 可为每个缓存指定参数（即大小、关联度和行大小），但默认取自机器缓存的值
- 简单的缓存模型仅近似真实缓存
- 处理共享库中的代码
- 通常慢 15 到 100 倍（取决于是否启用缓存和分支模拟）
- 不完全支持 IEEE 754（浮点运算标准）
- 因此，以特定方式使用浮点运算的代码可能无法正确运行

### Valgrind 中对浮点运算的支持

- 不幸的是，Valgrind 不完全支持 IEEE 754 浮点标准（至少在撰写本文时是如此）
- 缺乏对浮点异常的支持
- 缺乏对浮点舍入模式的完整支持（例如，某些指令始终使用四舍五入到最近）
- 因此，依赖对舍入模式控制的代码将无法正确运行（例如，使用区间运算的代码）
- 例如，使用 CGAL 库的代码通常会出问题，因为其大量使用区间运算（需要舍入模式控制）来实现高效的精确几何断言
- 不支持某些架构使用的扩展浮点格式
- 因此，有时从浮点运算中获得的结果不够准确（在极端情况下可能导致数值不稳定）

命令行接口形式如下：

```
valgrind [options] program [program_options]
```

要使用 Callgrind 工具，必须指定 --tool=callgrind 选项

一些与工具无关的选项包括：

| 选项 | 描述 |
|---|---|
| --help | 打印帮助信息并退出 |
| --log-file=file | 将日志信息文件设置为 file |

一些 Callgrind 特定的选项包括：

| 选项 | 描述 |
|---|---|
| --callgrind-out-file=file | 将输出文件设置为 file；默认为 callgrind.out-$pid，其中 $pid 是进程 ID |
| --cache-sim=b | 指定是否应收集缓存使用信息，其中 b 为 yes 或 no |
| --branch-sim=b | 指定是否应收集分支信息，其中 b 为 yes 或 no |

命令行接口形式如下：

```
callgrind_annotate [options] $callgrind_out_file
```

一些选项包括：

| 选项 | 描述 |
|---|---|
| --help | 打印帮助信息并退出 |
| --auto=b | 指定是否应注释所有源文件，其中 b 为 yes 或 no |

- 按照通常方式构建代码（无需编译时插桩）；例如：
  ```
  g++ -g -O -o array_sum array_sum.cpp
  ```

- 使用 valgrind 和 Callgrind 工具运行程序；例如：
  ```
  valgrind --tool=callgrind --cache-sim=yes \
  --log-file=callgrind.log \
  --callgrind-out-file=callgrind.out \
  ./array_sum
  ```

- 使用 callgrind_annotate 显示结果；例如：
  ```
  callgrind_annotate --auto=yes callgrind.out
  ```

- 或者，使用类似 KCachegrind 的工具以图形形式显示结果（后文将讨论）




```
#include <iostream>
#include <algorithm>

constexpr int M = 2048;
constexpr int N = 2048;

double naive_sum(const double a[][N]) {
    double sum = 0.0;
    for (int j = 0; j < N; ++j) {
        for (int i = 0; i < M; ++i)
            {sum += a[i][j];}
    }
    return sum;
}

double improved_sum(const double a[][N]) {
    double sum = 0.0;
    for (int i = 0; i < M; ++i) {
        for (int j = 0; j < N; ++j)
            {sum += a[i][j];}
    }
    return sum;
}

int main() {
    static double a[M][N];
    std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
    std::cout << naive_sum(a) << '\n';
    static double b[M][N];
    std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
    std::cout << improved_sum(b) << '\n';
}
```

```
$ valgrind --tool=callgrind --cache-sim=yes --branch-sim=yes --log-file=callgrind.log --callgrind-out-file=callgrind.out ./array_sum
$ cat callgrind.log
==23469== Callgrind, a call-graph generating cache profiler
==23469== Copyright (C) 2002-2013, and GNU GPL'd, by Josef Weidendorfer et al.
==23469== Using Valgrind-3.10.1 and LibVEX; rerun with -h for copyright info
==23469== Command: ./array_sum
==23469== Parent PID: 23449
==23469==
--23469-- warning: L3 cache found, using its data for the LL simulation.
==23469== For interactive control, run 'callgrind_control -h'.
==23469==
==23469== Events : Ir Dr Dw I1mr D1mr D1mw ILmr DLmr DLmw Bc Bcm Bi Bim
==23469== Collected : 70339139 9142838 8663373 1601 4738282 1051026 1585 4728422 1050172 17247597 30398 4923 423
==23469==
==23469== I refs: 70,339,139
==23469== I1 misses: 1,601
==23469== LLi misses: 1,585
==23469== I1 miss rate: 0.0%
==23469== LLi miss rate: 0.0%
==23469==
==23469== D refs: 17,806,211 ( 9,142,838 rd + 8,663,373 wr)
==23469== D1 misses: 5,789,308 ( 4,738,282 rd + 1,051,026 wr)
==23469== LLd misses: 5,778,594 ( 4,728,422 rd + 1,050,172 wr)
==23469== D1 miss rate: 32.5% ( 51.8% + 12.1% )
==23469== LLd miss rate: 32.4% ( 51.7% + 12.1% )
==23469==
==23469== LL refs: 5,790,909 ( 4,739,883 rd + 1,051,026 wr)
==23469== LL misses: 5,780,179 ( 4,730,007 rd + 1,050,172 wr)
==23469== LL miss rate: 6.5% ( 5.9% + 12.1% )
==23469==
==23469== Branches: 17,252,520 (17,247,597 cond + 4,923 ind)
==23469== Mispredicts: 30,821 ( 30,398 cond + 423 ind)
==23469== Mispred rate: 0.1% ( 0.1% + 8.5% )
```

## 示例：callgrind_annotate

```
$ callgrind_annotate callgrind_out array_sum.cpp

[text deleted]

-- User-annotated source: array_sum.cpp
--------------------------------------------------------------------------------
   Ir   Dr   Dw   D1mr   D1mw   D1mr   D1mr   D1mw    Bc   Bcm   Bi   Bim
   .    .    .    .      .      .      .      .       .    .    .    .
   .    .    .    .      .      .      .      .       .    .    .    .
   .    .    .    .      .      .      .      .       .    .    .    .
   .    .    .    .      .      .      .      .       .    .    .    .
4,097   .    0    0      1      0      0      1       .    .    .    .   #include <iostream>
4,096   .    0    0      0      0      0      0       .    .    .    .   #include <algorithm>
8,390,656   .    0    0      0      0      0      0       .    .    .    .   constexpr int M = 2048;
8,388,608   .    0    0      0      0      0      0       .    .    .    .   constexpr int N = 2048;
   .    .    .    .      .      .      .      .       .    .    .    .   double naive_sum(const double a[][N]) {
   .    .    .    .      .      .      .      .       .    .    .    .     for (int j = 0; j < N; ++j) {
   .    .    .    .      .      .      .      .       .    .    .    .       for (int i = 0; i < M; ++i) {
   .    .    .    .      .      .      .      .       .    .    .    .         sum += a[i][j];
   .    .    .    .      .      .      .      .       .    .    .    .     }
   .    .    .    .      .      .      .      .       .    .    .    .     return sum;
   .    .    .    .      .      .      .      .       .    .    .    .   }
   .    .    .    .      .      .      .      .       .    .    .    .   double improved_sum(const double a[][N]) {
2,049   .    0    0      .      .      .      .       .    .    .    .     double sum = 0.0;
4,096   .    0    0      .      .      .      .       .    .    .    .     for (int i = 0; i < M; ++i) {
8,388,608   .    0    0      0      0      0      0       .    .    .    .       for (int j = 0; j < N; ++j) {
8,388,608 4,194,304   .    0      0   524,288   .    0   524,288   .   2,058   .         sum += a[i][j];
   .    .    .    .      .      .      .      .       .    .    .    .     }
   .    .    .    .      .      .      .      .       .    .    .    .     return sum;
   .    .    .    .      .      .      .      .       .    .    .    .   }
   .    .    .    .      .      .      .      .       .    .    .    .   int main() {
   .    .    .    .      .      .      .      .       .    .    .    .     static double a[M][N];
16,787,459 4,194,305   .    0      1   4,194,305   .    0   1   4,194,305   .   0   4,196,352 2,066   std::fill_n(&a[0][0], M * N, 1.0 / (M * N));
   .    .    .    .      .      .      .      .       .    .    .    .     std::cout << "naive_sum(a) = " << 'n';
   .    .    .    .      .      .      .      .       .    .    .    .     > array_sum.cpp:naive_sum(double const (*) [2048]) (1x)
   .    .    .    .      .      .      .      .       .    .    .    .     static double b[M][N];
   .    .    .    .      .      .      .      .       .    .    .    .     std::fill_n(&b[0][0], M * N, 1.0 / (M * N));
16,783,363   .    4,194,305   .    0      0   524,289   .    0   0   524,289   .   0   4,196,352 2,061   std::cout << "improved_sum(b) = " << 'n';
   .    .    .    .      .      .      .      .       .    .    .    .     > array_sum.cpp:improved_sum(double const (*) [2048]) (1x)
   .    .    .    .      .      .      .      .       .    .    .    .   }
--------------------------------------------------------------------------------
   Ir   Dr   Dw   D1mr   D1mw   D1mr   D1mr   D1mw   Bc   Bcm   Bi   Bim
48 92 0 0 100 0 0 100 0 49 14 0 0 percentage of events annotated
```

## KCachegrind

- 开源的调用图分析数据可视化工具
- K 桌面环境（KDE）的一部分
- 支持 Callgrind 数据
- 允许图形化可视化：
  - 函数之间的调用图关系（例如，调用者和被调用者）
  - 函数开销/计数
  - 带有开销/计数的带注释源代码/汇编
- 相较于 callgrind_annotate，能够更轻松地解读 Callgrind 数据
- 要允许汇编注释，请为 Callgrind 向 valgrind 命令添加 `--dump-instr=yes` 选项
- 使用形式如下的命令：
  `kcachegrind $callgrind_out_file`
- 网站：https://kcachegrind.github.io

## KCachegrind 示例：源代码/汇编注释

### callgrind.out (/array_sum)

| 包含 | 自身 | 调用次数 | 函数 |
| :--- | :--- | :--- | :--- |
| 100.00 | 0.00 | (0) | 0x000000000000... |
| 99.35 | 0.00 | 1 | 0x000000000040... |
| 99.35 | 0.00 | 1 | <below main> |
| 99.31 | 21.07 | 1 | ^ main |
| 67.68 | 67.68 | 1 | ^ naive_sum(double |
| 10.54 | 10.54 | 1 | ^ improved_sum(d |
| 0.62 | 0.00 | 1 | ^ _d1_start |
| 0.62 | 0.00 | 1 | ^ _d1_sysexp_start |
| 0.62 | 0.00 | 1 | ^ _d1_main |
| 0.59 | 0.11 | 7 | ^ _d1_relocate_objec |
| 0.50 | 0.13 | 1808 | ^ _d1_lookup_symb |
| 0.37 | 0.23 | 1808 | ^ do_lookup_x |
| 0.14 | 0.07 | 107324 | ^ check_match_isra |
| 0.07 | 0.03 | 6221 | ^ strcmp |
| 0.04 | 0.04 | 32594 | ^ std::string::_M_rep |
| 0.04 | 0.00 | 92 | ^ _d1_runtime_resc |
| 0.04 | 0.00 | 92 | ^ _d1_fixup |
| 0.03 | 0.00 | 1 | ^ _libc_csu_init |
| 0.03 | 0.00 | 1 | ^ _GLOBAL_sub_I_... |
| 0.03 | 0.00 | 1 | ^ std::ios_base::Init |
| 0.03 | 0.00 | 1 | ^ _d1_init |
| 0.03 | 0.00 | 7 | ^ call_init.part.0 |
| 0.03 | 0.00 | 1 | ^ _GLOBAL_sub_I_... |
| 0.03 | 0.00 | 1 | ^ malloc |
| 0.03 | 0.00 | 1 | ^ malloc_hook_init |
| 0.03 | 0.00 | 1 | ^ ptmalloc_init.par |
| 0.02 | 0.02 | 1 | ^ _d1_addr |
| 0.02 | 0.00 | 22 | ^ std::locale::locale |
| 0.02 | 0.00 | 22 | ^ std::locale::_S_in |
| 0.02 | 0.00 | 1 | ^ std::locale::_S_init |
| 0.02 | 0.00 | 1 | ^ std::locale::imp |
| 0.01 | 0.00 | 2 | ^ std::ostream& std:: |
| 0.01 | 0.00 | 12 | ^ _d1_catch_error |
| 0.01 | 0.00 | 12 | ^ _d1_map_object |

```
```cpp
// return sum;
}
0.00 int main() {
    static double a[M][N];
    std::fill(&a[0][0], M * N, 1.0 / (M * N));
    std::cout << "naive_sum(a) = " << naive_sum(a) << '\n';
}
67.68 1 calls(s) to 'naive_sum(double const (*) [2048])' {array_sum: array_sum.cpp
static double b[M][N];
std::fill(&b[0][0], M * N, 1.0 / (M * N));
std::cout << "improved_sum(b) = " << improved_sum(b) << '\n';
10.54 1 calls(s) to 'improved_sum(double const (*) [2048])' {array_sum: array_sum.cpp
0.00 }
```
```

| # | CEst | Hex | 汇编指令 | 源位置 |
| :--- | :--- | :--- | :--- | :--- |
| 400853 | | 75 f3 | jne | 400848 <improved_sum(dou... |
| 400855 | | 48 39 d7 | cmp | %rdi,%rdx |
| 400858 | | 75 f7 | jne | 400841 <improved_sum(d... |
| 40085A | | f3 c3 | repz | ret |
| 40085C | 0.00 | 48 83 ec 18 | sub | $0x18,%rsp | array_sum.cpp:25 |
| 400860 | 0.00 | b8 80 11 60 02 | mov | $0x2601180,%eax | array_sum.cpp:25 |
| 400865 | 0.00 | f2 0f 10 05 4b 01 00 | movsd | 0x14b(%rip),%xmm0 | ... stl_algobase.h:754 |
| 40086C | | 00 | | |
| 40086D | | 48 8d 90 00 00 00 02 | lea | 0x200000(%rax),%rdx | stl_algobase.h:753 |
| 400874 | 0.77 | 42 8d 04 00 | movsd | %xmm0,(%rax) | stl_algobase.h:754 |
| 400879 | 0.59 | f2 0f 10 08 | add | %xmm0,%rax | stl_algobase.h:753 |
| 40087C | 0.59 | 48 83 c0 08 | add | $0x8,%rax | stl_algobase.h:753 |
| 40087F | 0.59 | 75 f3 | jne | 400874 <main+0x18> | stl_algobase.h:753 |
| 400881 | 0.00 | bf 80 11 60 02 | mov | $0x2601180,%edi | array_sum.cpp:28 |
| 400886 | 0.00 | e8 8d 90 00 00 00 02 | callq | 400807 <naive_sum(dou... | array_sum.cpp:28 |
| | 67.68 | 75 f3 | jne | 400874 <naive_sum(dou... | |
| 40088B | 0.00 | bf 60 10 60 00 | mov | $0x601060,%edi | ostream:221 |

callgrind.out [1] - 总周期估计开销：706574339





## KCachegrind 示例

| Incl. | Self | Called | Function |
| :--- | :--- | :--- | :--- |
| 100.00 | 0.00 | (0) | 0x000000000000 |
| 99.35 | 0.00 | 1 | 0x000000000040... |
| 99.35 | 0.00 | 1 | (below main) |
| 99.31 | 21.07 | 1 | main |
| 67.68 | 67.68 | 1 | naive_sum(double... |
| 10.54 | 10.54 | 1 | improved_sum(d... |
| 0.62 | 0.00 | 1 | _dl_start |
| 0.62 | 0.00 | 1 | __libc_start_main |
| 0.62 | 0.00 | 1 | dl_main |
| 0.59 | 0.11 | 7 | _dl_relocate_object |
| 0.50 | 0.13 | 1808 | _dl_lookup_symbol_x |
| 0.37 | 0.23 | 1808 | do_lookup_x |
| 0.14 | 0.07 | 10732 | _check_match.isra |
| 0.04 | 0.03 | 6221 | strcmp |
| 0.04 | 0.04 | 32994 | strlen |
| 0.04 | 0.00 | 2 | _dl_runtime_resolve |
| 0.04 | 0.00 | 92 | _dl_fixup |
| 0.03 | 0.00 | 1 | __libc_csu_init |
| 0.03 | 0.00 | 1 | _GLOBAL_sub_I_... |
| 0.03 | 0.00 | 1 | std::ios_base::init |
| 0.03 | 0.00 | 1 | _dl_init |
| 0.03 | 0.00 | 7 | call_init.part.0 |
| 0.03 | 0.00 | 1 | _GLOBAL_sub_I_... |
| 0.03 | 0.00 | 1 | malloc |
| 0.03 | 0.00 | 1 | malloc_hook_init |
| 0.03 | 0.00 | 1 | ptmalloc_init.par |
| 0.02 | 0.02 | 1 | _dl_addr |
| 0.02 | 0.00 | 22 | std::locale::locale |
| 0.02 | 0.00 | 22 | std::locale::_S_impl |
| 0.02 | 0.00 | 1 | std::locale::_S_impl |
| 0.02 | 0.00 | 1 | std::locale::_Impl |
| 0.01 | 0.00 | 2 | std::ostream& std::... |
| 0.01 | 0.00 | 12 | _dl_catch_error |
| 0.01 | 0.00 | 12 | _dl_map_object |

| 事件类型 | 包含 | 自己 | 简写 | 公式 |
| :--- | :--- | :--- | :--- | :--- |
| 数据写访问 | 96.87 | 96.83 | Dw | |
| L1 指令获取未命中 | 14.80 | 0.37 | l1mr | |
| L1 数据读未命中 | 99.59 | 0.00 | D1mr | |
| L1 数据写未命中 | 99.77 | 99.77 | D1mw | |
| LL 指令获取未命中 | 14.89 | 0.32 | l1mr | |
| LL 数据读未命中 | 99.80 | 0.00 | DLmr | |
| LL 数据写未命中 | 99.86 | 99.85 | DLmw | |
| 条件分支 | 97.32 | 48.64 | Bc | |
| 错误预测的条件分支 | 15.17 | 0.04 | Bcm | |
| 间接分支 | 1.91 | 0.12 | Bi | |
| 错误预测的间接分支 | 13.48 | 0.95 | Bim | |
| L1 未命中总和 | 99.60 | 18.11 | L1m = l1mr + D1mw + d1mw | |
| 最后一级未命中总和 | 99.79 | 18.14 | LLm = l1mr + DLmr + DLmw | |
| 错误预测分支 | 15.15 | 0.06 | Bm = Bm + Bcm | |
| 周期估算 | 99.31 | 21.07 | CEst = Ir + 10 Bm + 10 L1m + 100 LLm | |

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1964_0.png)

callgrind.out [1] - 总周期估算成本: 706574339

### 第 8.4.1 节

## 参考文献

- P. Floyd. Valgrind 第 4 部分 — cachegrind 和 callgrind.
- Overload, 111:4–7, 2012 年 10 月.

# 第 9 部分

## 构建工具

## 第 9.1 节

### 构建工具

- 构建工具是用于从源代码自动创建可执行程序、库和其他构件的程序。
- 构建工具通常还为构建过程生成的构件提供一些基本的测试和打包设施。
- 构建软件需要仔细跟踪：
  - 需要构建哪些项目，以及
  - 这些项目之间的依赖关系。
- 依赖跟踪是必要的，以便：
  - 确定必须构建项目的顺序，以及
  - 在对代码进行更改时，最大限度地减少需要重新构建的项目数量。
- 对于非常小的项目，手动执行构建过程可能是可行的。
- 但是，对于较大的项目，构建过程过于复杂，无法手动管理，因此需要构建工具。

- 构建工具的一些示例包括：
  - CMake（跨平台工具）
  - GNU 构建系统（也称为 Autotools）（用于 Unix）
  - Make（用于 Unix）
  - MSBuild（用于 Microsoft Windows 下的 Microsoft Visual Studio）
  - Xcodebuild（用于 Apple Xcode）

## 第 9.2 节

### Make

- make 命令
- 控制从程序源文件生成可执行文件和/或其他非源文件
- 用于自动化构建过程的非常流行的工具
- 可在多种平台上使用（例如，Unix、Microsoft Windows、Mac OS X）；在 Unix 系统上广泛使用
- 非常灵活
- 可以处理由数百个源文件组成的多个程序的构建，或仅由一个源文件组成的单个程序的构建
- 可用于构建几乎任何东西（即，不必是程序）
- 例如，本课程的所有材料均使用 LaTeX 进行排版（例如，课程包、幻灯片、讲义、考试），并使用 make 实用程序将 LaTeX 源代码编译为 PDF 文档
- make 最流行的实现之一是 GNU Make
- GNU Make 网站：http://www.gnu.org/software/make

- 目标是可构建的内容，通常（但不一定）是可执行文件或目标文件等文件
- make 命令由名为 makefile 的数据文件驱动
- makefile 通常命名为 Makefile 或 makefile
- 命令行用法：
  make [options] [targets]
- targets：要构建的零个或多个目标
- options：零个或多个选项
- 默认情况下，先查找名为 makefile 的 makefile，然后查找 Makefile
- 如果未指定目标，将构建 makefile 中指定的第一个目标
- 仅构建过期的文件
- 最常见的命令行选项包括：
  - -n 显示将要执行的命令，但不实际执行它们
  - -f makefile 使用 makefile makefile

注释从井号字符（即，“#”）开始，并持续到行末；示例：

```
# This comment continues until the end of the line.
```

支持变量

内置规则使用的一些重要变量：

| Name | Description |
|---|---|
| CXX | C++ 编译器命令 |
| CXXFLAGS | C++ 编译器选项 |
| LDFLAGS | 链接器选项 |

要为变量赋值，请使用等号；示例：

```
CXX = g++
```

要替换变量的值，请使用美元符号后跟括号中的变量名；示例：

```
$(CXX)
```

- makefile 指定构建目标的目标和规则
- makefile 中的每个规则都有以下形式：

```
targets : prerequisites
______commands
______...
```

- 上述缩进必须使用制表符，而不是空格
- targets：一个或多个目标的列表
- prerequisites：目标依赖的文件（即，用于生成目标的文件）
- commands：从先决条件生成目标必须执行的操作

### Makefiles（续 2）

- 通常，每个目标与同名文件关联（构建目标将创建此文件）
- 伪目标：与任何文件不关联的目标
- 要将目标标识为伪目标，请将其设为名为 ".PHONY" 的特殊目标的先决条件；示例（将 `all` 指定为伪目标）：
  .PHONY : all

- 可在规则中使用的一些特殊内置变量：

| Name | Description |
|---|---|
| $@ | 目标 |
| $< | 第一个先决条件的名称 |
| $^ | 所有先决条件的名称，用空格分隔 |

```
1 CXX = g++ # The C++ compiler command.
2 CXXFLAGS = -g -O # The C++ compiler options.
3 LDFLAGS = # The linker options (if any).
4
5 # The all target builds all of the programs handled by
6 # the makefile.
7 # This target has the dependency chain:
8 # all -> hello -> hello.o -> hello.cpp
9 all: hello
10
11 # The clean target removes all of the executable files
12 # and object files produced by the build process.
13 clean:
14     rm -f hello *.o
15
16 # The hello target builds the hello executable.
17 hello: hello.o
18     $(CXX) $(CXXFLAGS) -o $@ $^ $(LDFLAGS)
19
20 # Indicate that the all and clean targets do not
21 # correspond to actual files.
22
23 .PHONY: all clean
24
25 # The following rule is effectively built into make and
26 # therefore need not be explicitly specified:
27 # hello.o: hello.cpp
28 # $(CXX) $(CXXFLAGS) -c $<
```

- `all` target：构建 makefile 处理的所有程序（例如，hello）
- `clean` target：删除构建过程生成的所有可执行文件和目标文件（例如，hello, hello.o）
- 虽然 `all` 和 `clean` 对 make 没有特殊含义，但在所有 makefile 中提供这些特定名称的目标是非常常见的做法
- `hello` target：编译并链接 hello 程序
- `all` 目标的依赖链：
  `all → hello → hello.o → hello.cpp`
- `all` 和 `clean` 是伪目标的示例





### 第 9.2.1 节

## 参考文献

- 1. S. I. Feldman. Make — 用于维护计算机程序的程序。Software: Practice and Experience, 9(4):255–265, 1979 年 4 月。

## 第 9.3 节

### CMake

- CMake 是一组用于构建、测试和打包软件的开源跨平台工具。
- 使用简单的与平台和编译器无关的配置文件来控制软件构建过程（例如，编译和链接）。
- 与原生构建环境配合使用。
- 为所使用的任何构建环境生成适当的文件。
- 支持原生构建环境，例如 Unix Make、Apple Xcode 和 Microsoft Visual Studio。
- 自动为源文件生成依赖项信息。
- 支持并行构建。
- 由 Kitware 创建（http://www.kitware.com）。
- 网站：https://cmake.org

CMake 拥有非常庞大的用户群，并被许多开源和商业项目采用。

CMake 的一些用户包括：

- Blender (https://www.blender.org)
- Clang (http://clang.llvm.org)
- 计算几何算法库 (CGAL) (http://www.cgal.org)
- JasPer 图像处理/编码工具包 (http://www.ece.uvic.ca/~mdadams/jasper)
- K 桌面环境 (KDE) (https://www.kde.org)
- MySQL (https://www.mysql.com)
- Netflix (https://www.netflix.com)
- OpenCV (http://opencv.org)
- Qt (https://www.qt.io)
- Second Life (http://secondlife.com)

### 构建过程

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1984_0.png)

- **CMake 构建文件**：CMake 用于描述软件项目构建过程的文件（即，`CMakeLists.txt` 及其引用的其他构建文件）
- **原生构建工具**：用于为所采用的特定软件开发环境构建代码的程序（例如，Unix 用的 `make`，Microsoft Visual Studio 用的 `MSBuild`，Apple Xcode 用的 `xcodebuild`）
- **原生构建文件**：原生构建工具用于控制构建过程的文件（例如，Unix 的 makefile，Microsoft Visual Studio 的项目/解决方案文件，Apple Xcode 的项目文件）
- **构建过程包含两个步骤：**
  1. 使用 CMake，以 CMake 构建文件作为输入，生成原生构建文件
  2. 调用原生构建工具，使用 CMake 生成的原生构建文件来构建代码
- 严格来说，CMake 本身不构建代码，而是生成可由原生构建工具用于构建代码的构建文件

- **源目录**：要构建的代码源代码树的顶级目录
- **二进制目录**：构建过程生成的所有文件将放置其下的目录
- 源目录必须包含用于描述构建过程的 `CMakeLists.txt` 文件
- **缓存**：CMake 用于存储构建过程配置所用变量值的文件（即，二进制目录中的 `CMakeCache.txt`）
- **构建系统生成器**：CMake 内用于生成原生构建文件的实体（即，针对特定原生构建工具的构建文件）
- CMake 提供众多生成器（例如，针对 Unix Make、Apple Xcode 和 Microsoft Visual Studio 的生成器）
- **构建配置**：使用特定参数集执行的构建的描述（例如，优化版本或调试版本）
- 有些生成器支持使用单个构建进行多个配置
- 对于仅支持单个配置的生成器，需要指定要构建的配置

### 源内构建与源外构建

- 源内构建：当二进制目录被选择为位于源代码树内部时（例如，与源目录相同）
- 源外构建：当二进制目录被选择为位于源代码树外部时
- 使用源外构建时，构建过程不会以任何方式修改源目录的内容
- 相比之下，使用源内构建时，构建过程可以在源目录下生成许多新文件
- 源外构建相对于源内构建具有许多优势；特别是，源外构建：
  - 避免用构建过程生成的许多文件杂乱源代码树，这可能导致许多困难（例如，与版本控制系统交互不佳）
  - 便于轻松删除构建过程生成的所有文件，而不会有意外删除源文件的风险
  - 允许从单个源代码树进行多个构建（例如，调试构建和发布构建）
- 出于上述原因，通常应避免源内构建

### cmake 命令

- 要为原生构建工具生成构建文件，请使用形式如下的命令：
  `cmake [options] [$source_directory]`
- 默认二进制目录为当前目录。
- 源目录 `$source_dir` 默认为当前目录（从而导致源内构建）。
- 一些选项包括：

| 选项 | 描述 |
| --- | --- |
| `-D var=val` | 将 CMake 变量 `var` 设置为值 `val`。 |
| `-G gen` | 将构建系统生成器设置为 `gen`。 |
| `--version` | 打印名称/版本横幅并退出。 |
| `--help` | 打印用法信息并退出。 |
| `--debug-output` | 启用调试输出。 |
| `--trace` | 启用跟踪输出。 |

一些受支持的生成器包括：

| 名称 | 描述 |
| --- | --- |
| Unix Makefiles | Unix Make 的 makefile |
| Xcode | Apple Xcode 的项目文件 |
| Visual Studio 12 2013 | Microsoft Visual Studio 12 的项目文件 |

makefile 生成器生成带有标准目标（例如，all、clean 和 install）以及与项目中每个 CMake 目标对应的目标的顶级 makefile。

cmake 使用的一些环境变量包括：

| 选项 | 描述 |
| --- | --- |
| CC | 用于编译 C 源代码的命令。 |
| CXX | 用于编译 C++ 源代码的命令。 |

虽然未记录（且未正式支持），但可以通过使用选项 "-Hsource_dir" 和 "-Bbinary_dir" 在命令行上同时指定源目录和二进制目录。（选项字母及其对应的参数之间不能有空格。）

要以与平台无关的方式调用二进制目录 $binary_directory 中的构建文件的原生构建工具，请使用形式如下的命令：

```
cmake --build $binary_directory [$options]
```

一些选项包括：

| 选项 | 描述 |
| --- | --- |
| `--target target` | 构建目标 *target* 而非默认目标。 |
| `--config config` | 对于多配置生成器，选择构建配置 *config*。对于单配置生成器，此选项被忽略。 |
| `--clean-first` | 首先构建“clean”目标。 |
| `--` | 将其余选项传递给原生构建工具。 |

### Hello World 示例

- 源目录 $SOURCE_DIR 包含两个文件：CMakeLists.txt 和 hello.cpp
- 使用二进制目录 $BINARY_DIR 构建的命令：cd $BINARY_DIR cmake $SOURCE_DIR cmake --build .

`$SOURCE_DIR/hello.cpp`

```cpp
#include <iostream>
int main() {std::cout << "Hello, World!\n";}
```

`$SOURCE_DIR/CMakeLists.txt`

```cmake
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)

# Specify project and identify languages used.
project(hello LANGUAGES CXX)

# Add program target called hello.
add_executable(hello hello.cpp)
```

### 第 9.3.1 节

### CMakeLists 文件

- 项目：使用 CMake 构建的源代码集合
- 目标：由构建过程构建的内容，例如可执行文件或库
- 目标通常与一个或多个源文件关联
- 目标具有众多属性（例如，编译器标志和链接器标志）
- 目标名称不能包含空白字符
- 默认情况下，支持以下构建配置：

| 名称 | 描述 |
| --- | --- |
| Debug | 启用基本调试代码/信息 |
| Release | 启用基本优化 |
| RelWithDebInfo | 启用调试代码/信息的优化构建 |
| MinSizeRel | 最小（但不一定最快）代码 |





## 注释和命令

- 注释以井号字符（即“#”）开头，并持续到行尾
- 文件由命令序列组成
- 命令由以下部分按顺序组成：
  1. 命令名
  2. 左括号
  3. 由空白字符分隔的参数
  4. 右括号
- 命令示例：
  cmake_minimum_required(VERSION 3.1)
- 命令名不区分大小写
- 双引号内的任何内容都视为单个参数；例如：
  message("Hello World")
- 反斜杠字符可用于转义双引号等字符；例如：
  message("\${X} is not a variable expansion")

## 变量

- 变量名是由一个或多个字母、数字和下划线字符组成的序列，且不以数字开头（例如，`MATH_LIBRARY`、`i`）
- 变量名区分大小写
- 变量的值可以被视为字符串或字符串列表
- 变量 X 的值通过 `${X}` 访问
- 布尔测试不区分大小写
- 以下所有值均被视为假：`OFF`、`0`、`NO`、`FALSE`、`NOTFOUND`、`*-NOTFOUND`、`IGNORE`
- 变量可以是内部变量或缓存变量
- 缓存变量在不同 `cmake` 调用之间持续存在，而内部变量则不持续
- 内部变量优先于缓存变量

## 模块

- 模块是包含可重用 CMakeLists 代码片段的文件
- 通常使用“.cmake”文件名扩展名
- 大多数模块可归类为以下类别之一：
  - 查找
  - 系统内省
  - 实用工具
- 查找模块：
  - 确定头文件和库等软件元素的位置
  - 模块名通常以“Find”前缀开头
  - 示例：FindBoost 和 FindOpenGL
- 系统内省模块：
  - 提供关于目标系统或编译器的信息（例如，各种类型的大小、头文件的可用性、编译器版本）
  - 模块名通常以“Test”或“Check”前缀开头
  - 示例：CheckCXXSourceCompiles 和 CheckIncludeFile
- 实用工具模块：
  - 提供额外的函数/宏以方便使用
  - 示例：ExternalProject
- 模块可通过 `include` 命令访问
- 查找模块通常通过 `find_package` 命令访问（而不是直接使用 `include` 命令）

## 常用变量

### 源代码和二进制目录：

- `CMAKE_BINARY_DIR`。当前 CMake 构建树顶级目录的完整路径。对于原位构建，这与 CMAKE_SOURCE_DIR 相同。
- `CMAKE_SOURCE_DIR`。当前 CMake 源代码树顶级目录的完整路径。对于原位构建，这与 CMAKE_BINARY_DIR 相同。
- `CMAKE_CURRENT_SOURCE_DIR`。cmake 当前正在处理的源代码目录的完整路径。
- `CMAKE_CURRENT_BINARY_DIR`。cmake 当前正在处理的二进制目录的完整路径。

### 构建类型：

- `CMAKE_BUILD_TYPE`。对于单配置生成器，指定构建类型（例如，Release、Debug、RelWithDebInfo、MinSizeRel）。对于多配置生成器，未使用。
- `BUILD_SHARED_LIBS`。指定创建的所有库是否默认为共享库（而非静态库）。
- `BUILD_TESTING`。指定是否启用测试（当使用 CTest 模块时）。

### C++ 编译器：

- `CMAKE_CXX_COMPILER_ID`。正在使用的 C++ 编译器（例如，Clang、GNU、Intel、MSVC）。
- `CMAKE_CXX_STANDARD`。用于初始化所有目标上的 `CXX_STANDARD` 属性，以选择 C++ 标准版本（例如，98、11 和 14）。
- `CMAKE_CXX_STANDARD_REQUIRED`。用于初始化所有目标的 `CXX_STANDARD_REQUIRED` 属性。该属性决定是否需要指定的 C++ 标准版本。
- `CMAKE_CXX_COMPILER`。用于 C++ 源代码的编译器命令。
- `CMAKE_CXX_FLAGS`。用于编译 C++ 源代码的编译器标志。
- `CMAKE_CXX_FLAGS_DEBUG`。用于编译调试构建的 C++ 源代码的编译器标志。
- `CMAKE_CXX_FLAGS_RELEASE`。用于编译发布构建的 C++ 源代码的编译器标志。
- `CMAKE_CXX_FLAGS_RELWITHDEBINFO`。用于编译带调试标志的发布构建的 C++ 源代码的编译器标志。
- `CMAKE_CXX_FLAGS_MINSIZEREL`。用于编译最小代码大小发布构建的 C++ 源代码的编译器标志。

### 链接器：

- `CMAKE_EXE_LINKER_FLAGS`。用于创建可执行文件的链接器标志。该变量还有特定于配置的变体，例如 `CMAKE_EXE_LINKER_FLAGS_RELEASE`。
- `CMAKE_SHARED_LINKER_FLAGS`。用于创建共享库的链接器标志。该变量还有特定于配置的变体，例如 `CMAKE_SHARED_LINKER_FLAGS_RELEASE`。
- `CMAKE_STATIC_LINKER_FLAGS`。用于创建静态库的链接器标志。该变量还有特定于配置的变体，例如 `CMAKE_STATIC_LINKER_FLAGS_RELEASE`。

### 目标操作系统：

- `CMAKE_SYSTEM_NAME`。目标系统操作系统的名称（例如，Linux、Windows、Darwin）。
- `UNIX`。指定目标系统的操作系统是否为 UNIX（或类 UNIX）。
- `APPLE`。指定目标系统的操作系统是否为 Mac OS X。
- `WIN32`。指定目标系统的操作系统是否为 Microsoft Windows（32 位或 64 位）。

### Makefile 构建：

- `CMAKE_VERBOSE_MAKEFILE`。启用 Makefile 构建的详细输出。
- `CMAKE_RULE_MESSAGES`。指定每个 makefile 规则是否应报告进度消息。

### 其他：

- `CMAKE_MODULE_PATH`。用于搜索 CMake 模块的目录列表。（此列表由 include 和 find_package 等命令使用。）
- `CMAKE_PREFIX_PATH`。指定由 find_package、find_program、find_library 和 find_file 命令搜索的安装前缀目录列表。
- `CMAKE_PROJECT_NAME`。当前项目的名称。
- `CMAKE_CURRENT_LIST_DIR`。当前正在处理的列表文件的目录。（`CMAKE_CURRENT_SOURCE_DIR` 和 `CMAKE_CURRENT_LIST_DIR` 的值可能不同，例如，当包含当前源代码目录之外的列表文件时。）

### 初始化：

- `cmake_minimum_required`。设置项目所需的最低 CMake 版本。
- `cmake_policy`。管理 CMake 策略设置。（此命令用于在 CMake 的旧行为和新行为之间进行选择。）
- `project`。为整个项目设置名称、版本并启用语言。（如果未指定语言，默认为 C 和 C++。）
- `option`。提供用户可以（可选）选择的选项。

### 添加目标：

- `add_executable`。添加程序目标。
- `add_library`。添加库目标。
- `add_test`。添加测试目标。（此命令与 CTest 模块配合使用。）
- `add_custom_target`。添加没有输出文件且始终过期的目标。
- `add_custom_command`。向生成的构建系统添加自定义构建规则。

### 为特定目标设置属性：

- `target_compile_definitions`。向目标添加编译定义。
- `target_compile_options`。向目标添加编译选项
- `target_include_directories`。向目标添加包含目录。
- `target_link_libraries`。将库添加到用于链接目标的库列表中。（可针对同一目标多次使用。）
- `set_target_properties`。为目标设置属性。（一些属性包括：OUTPUT_NAME、SOVERSION 和 VERSION。）

### 为所有目标设置属性：

- `add_compile_options`。向当前目录及以下目录的源文件编译添加选项。（此命令应在 `add_executable` 或 `add_library` 命令之前。）
- `add_definitions`。向当前目录及以下目录的源文件编译添加 -D 定义标志。
- `include_directories`。将目录添加到用于编译程序的包含目录列表中。
- `link_libraries`。将库添加到用于链接程序的库列表中。（每次调用此命令时，都会追加到列表中。）
- `link_directories`。指定链接器查找库的目录。

### 处理其他文件或目录：

- `add_subdirectory`。将子目录添加到构建中。
- `include`。从文件或模块加载并运行 CMake 代码。





## 查询外部包和程序：

- `find_package`。加载外部软件包的设置（例如，Doxygen、Threads、Boost、OpenGL、GLEW、GLUT、CGAL、PkgConfig）。
- `find_library`。查找外部库。
- `find_program`。查找外部程序。

## 赋值、控制流、函数和宏：

- `set`。将 CMake、缓存或环境变量设置为给定值。
- `if`、`elseif`、`else` 和 `endif`。条件地执行一组命令。
- `foreach` 和 `endforeach`。为列表中的每个值计算一组命令。
- `while` 和 `endwhile`。在条件为真时计算一组命令。
- `function` 和 `endfunction`。记录一个函数以便以后作为命令调用。
- `macro` 和 `endmacro`。记录一个宏以便以后作为命令调用。

## 字符串和列表处理：

- list。对列表执行操作。
- string。对字符串执行操作。

## 其他：

- message。向用户显示消息。
- configure_file。将文件复制到另一个位置并修改其内容。
- install。指定在安装时运行的规则（例如，安装程序、库和头文件的规则）。
- math。计算数学表达式。
- file。操作文件。
- enable_language。启用一种语言。

- CheckIncludeFiles 模块，它提供：
  - check_include_files。检查指定的文件是否可以被包含。

- CheckCXXSourceCompiles 模块，它提供：
  - check_cxx_source_compiles。检查指定的 C++ 源代码是否编译并链接以生成可执行文件。

- CheckFunctionExists 模块，它提供：
  - check_function_exists。检查指定的 C 函数是否由系统上的库提供。

- CTest 模块：
  - 使用 CTest/CDash 配置项目以进行测试。

- CPack 模块：
  - 配置项目以使用 CPack 构建二进制和源代码包安装程序。

- PkgConfig 模块，它要求 pkg-config 工具可用，并提供：
  - pkg_search_module。通过 pkg-config 查找包。

- **ExternalProject 模块**，它提供：
  - `externalproject_add`。创建自定义目标以在外部目录树中构建项目。

- **GNUInstallDirs 模块**：
  - 定义 GNU 标准安装目录（例如，`CMAKE_INSTALL_INCLUDEDIR`、`CMAKE_INSTALL_LIBDIR` 和 `CMAKE_INSTALL_MANDIR`）。

- **GenerateExportHeader 模块**，它提供：
  - `generate_export_header`。生成一个包含导出宏的头文件，用于共享库。

- **CMakePackageConfigHelpers 模块**，它提供：
  - `configure_package_config_file`。为安装项目或库创建包配置文件。（应使用此命令代替 `configure_file`。）
  - `write_basic_package_version_file`。写入包版本文件。

## 查找和 Pkg-Config 模块示例

### Boost

- https://cmake.org/cmake/help/v3.10/module/FindBoost.html
- 变量：Boost_FOUND, Boost_INCLUDE_DIRS, Boost_LIBRARY_DIRS, Boost_LIBRARIES
- 导入目标：Boost::boost, Boost::component

### CGAL（计算几何算法库）

- 变量：CGAL_INCLUDE_DIRS, CGAL_LIBRARY, GMP_LIBRARIES

### Doxygen

- https://cmake.org/cmake/help/v3.10/module/FindDoxygen.html
- 变量：DOXYGEN_FOUND, DOXYGEN_EXECUTABLE
- 导入目标：Doxygen::doxygen, Doxygen::dot

### GLEW（OpenGL 扩展管理库）

- https://cmake.org/cmake/help/v3.10/module/FindGLEW.html
- 变量：GLEW_FOUND, GLEW_INCLUDE_DIRS, GLEW_LIBRARIES
- 导入目标：GLEW::GLEW

### GLFW（OpenGL 辅助库）[pkg-config 模块]

- 变量：GLFW_FOUND, GLFW_INCLUDE_DIRS, GLFW_LIBRARIES

## 查找和 Pkg-Config 模块示例（续 1）

### GLUT（OpenGL 实用工具包）

- https://cmake.org/cmake/help/v3.10/module/FindGLUT.html
- 变量：GLUT_FOUND, GLUT_INCLUDE_DIR, GLUT_LIBRARIES
- 导入目标：GLUT::GLUT

### OpenGL（开放图形库）

- https://cmake.org/cmake/help/v3.10/module/FindOpenGL.html
- 变量：OPENGL_FOUND, OPENGL_INCLUDE_DIR, OPENGL_LIBRARIES
- 导入目标：OpenGL::GL, OpenGL::GLU, OpenGL::GLX

### SPL（信号/几何处理库）

- 变量：SPL_FOUND, SPL_INCLUDE_DIRS, SPL_LIBRARY_DIRS, SPL_LIBRARIES, SNDFILE_INCLUDE_DIRS, SNDFILE_LIBRARIES

### Threads

- https://cmake.org/cmake/help/v3.10/module/FindThreads.html
- 变量：CMAKE_THREAD_LIBS_INIT
- 导入目标：Threads::Threads

## 使用每目标设置与全局设置

- 可以通过两种方式设置编译器选项、编译器定义、包含目录和链接库：
- 每目标（例如，使用 target_compile_options、target_compile_definitions、target_include_directories 和 target_link_libraries）
- 全局（例如，使用 add_compile_options、add_definitions、include_directories 和 link_libraries）
- 每目标方法允许以比全局方法更细的粒度指定属性
- 通常需要对属性进行更细粒度的控制，尤其是在构建更复杂的项目时
- 如果项目中的可执行目标不都使用同一组库，则全局指定包含目录和链接库可能会引入对某些库的人为依赖
- 每目标指定链接库允许在使用库层次结构时自动传播库依赖（例如，这可能避免多次链接同一库的需要）

### 第 9.3.2 节

## 示例

### hello.cpp

```cpp
#include <iostream>

int main() {std::cout << "Hello, World!\n";}
```

### CMakeLists.txt

```cmake
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)

# Specify project and identify languages used.
project(hello LANGUAGES CXX)

# Print message indicating detected OS.
if (UNIX)
    set(platform "Unix")
elseif (WIN32)
    set(platform "Microsoft Windows")
else()
    set(platform "Unknown")
endif()
message("OS is ${platform}")

# Add program target called hello.
add_executable(hello hello.cpp)
```

- 想要构建和测试 hello-world 程序
- 代码使用 C++ 编写
- 项目中的文件：
  - CMakeLists.txt
  - hello.cpp
  - test_wrapper.in
  - run_test
- 项目包含：
  - [ ] 可执行目标 hello
  - [ ] 测试目标 run_test

### hello.cpp

```cpp
#include <iostream>

int main() {std::cout << "Hello, World!\n";}
```

### test_wrapper.in（已设置执行权限）

```sh
#! /bin/sh
# Initialize the environment for the command being invoked.
export CMAKE_SOURCE_DIR="@CMAKE_SOURCE_DIR@"
export CMAKE_BINARY_DIR="@CMAKE_BINARY_DIR@"
"$@"
```

### run_test

```sh
#! /bin/sh
# Test if the hello program produces the desired output.
($CMAKE_BINARY_DIR/hello | grep "^Hello, World!$") || \
exit 1
```

### CMakeLists.txt

```cmake
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)

# Specify project and identify languages used.
project(hello LANGUAGES CXX)

# Include the CTest module for testing.
include(CTest)

# Find the Bourne shell.
find_program(sh SH_COMMAND)

# Add program target called hello.
add_executable(hello hello.cpp)

# Create a wrapper script that initializes the environment
# for any test scripts.
configure_file(${CMAKE_SOURCE_DIR}/test_wrapper.in
  ${CMAKE_BINARY_DIR}/test_wrapper @ONLY)

# Add a test that invokes run_test via a wrapper script.
add_test(run_test ${SH_COMMAND}
  ${CMAKE_BINARY_DIR}/test_wrapper
  ${CMAKE_SOURCE_DIR}/run_test)
```

## Boost Log 示例

- 想要使用 Boost Log 构建简单程序
- 代码使用 C++ 编写
- 使用 Boost 库的 Log 组件
- 项目中的文件：
  - CMakeLists.txt
  - main.cpp
- 项目包含：
  - 可执行目标 my_app





## main.cpp
```cpp
#include <boost/log/trivial.hpp>
int main() {
BOOST_LOG_TRIVIAL(warning)
<< "A warning severity message";
BOOST_LOG_TRIVIAL(error)
<< "An error severity message";
BOOST_LOG_TRIVIAL(fatal)
<< "A fatal severity message";
}
```

## CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(boost_example LANGUAGES CXX)

# Find the required libraries (i.e., POSIX threads and Boost).
set(Boost_USE_MULTITHREADED ON)
find_package(Threads REQUIRED)
find_package(Boost 1.54.0 REQUIRED COMPONENTS log)

# Define a program target called my_app.
add_executable(my_app main.cpp)

# Set the includes, defines, and libraries for the my_app target.
target_include_directories(my_app PUBLIC ${Boost_INCLUDE_DIRS})
target_compile_definitions(my_app PUBLIC "-DBOOST_LOG_DYN_LINK")
target_link_libraries(my_app ${Boost_LIBRARIES}
 ${CMAKE_THREAD_LIBS_INIT})
```

## CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(boost_example LANGUAGES CXX)

# Find the required libraries (i.e., POSIX threads and Boost).
set(Boost_USE_MULTITHREADED ON)
find_package(Threads REQUIRED)
find_package(Boost 1.54.0 REQUIRED COMPONENTS log)

# Define a program target called my_app.
add_executable(my_app main.cpp)

# Set the defines, includes, and libraries for the my_app target.
target_compile_definitions(my_app PUBLIC "-DBOOST_LOG_DYN_LINK")
target_link_libraries(my_app Boost::log Threads::Threads)
```

- 想要构建简单的 OpenGL/GLFW 应用程序
- 使用 C++ 编写代码
- 使用 OpenGL 和 GLFW 库（以及 GLEW 库）
- 项目中的文件：
  - CMakeLists.txt
  - trivial.cpp
- 项目包含：
  - [ ] 可执行目标 trivial

## trivial.cpp
```cpp
#include <cstdlib>
#include <GLFW/glfw3.h>

void display(GLFWwindow* window) {
    glfwMakeContextCurrent(window);
    glClearColor(0.0, 1.0, 1.0, 0.0);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glfwSwapBuffers(window);
}

int main(int argc, char** argv) {
    if (!glfwInit()) {return EXIT_FAILURE;}
    glfwSwapInterval(1);
    GLFWwindow* window = glfwCreateWindow(512, 512, argv[0],
        nullptr, nullptr);
    if (!window) {
        glfwTerminate();
        return EXIT_FAILURE;
    }
    glfwSetWindowRefreshCallback(window, display);
    while (!glfwWindowShouldClose(window))
        {glfwWaitEvents();}
    glfwTerminate();
    return EXIT_SUCCESS;
}
```

## CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(opengl_example LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)

# Find the required libraries (i.e., OpenGL, GLEW, and GLFW).
find_package(OpenGL REQUIRED)
find_package(GLEW REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_search_module(GLFW REQUIRED glfw3)

# Define a program target called trivial.
add_executable(trivial trivial.cpp)

# Set the includes and libraries for the trivial target.
target_include_directories(trivial PUBLIC ${GLFW_INCLUDE_DIRS}
  ${GLEW_INCLUDE_DIRS} ${OPENGL_INCLUDE_DIR})
target_link_libraries(trivial ${GLFW_LIBRARIES} ${GLEW_LIBRARIES}
  ${OPENGL_LIBRARIES})
```

## CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(opengl_example LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)

# Find the required libraries (i.e., OpenGL, GLEW, and GLFW).
find_package(OpenGL REQUIRED)
find_package(GLEW REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_search_module(GLFW REQUIRED glfw3)

# Define a program target called trivial.
add_executable(trivial trivial.cpp)

# Set the includes and libraries for the trivial target.
target_include_directories(trivial PUBLIC ${GLFW_INCLUDE_DIRS})
target_link_libraries(trivial ${GLFW_LIBRARIES} GLEW::GLEW OpenGL::GL)
```

### OpenGL/GLUT 示例
- 想要构建简单的 OpenGL/GLUT 应用程序
- 使用 C++ 编写代码
- 使用 OpenGL 和 GLUT 库
- 项目中的文件：
  - CMakeLists.txt
  - trivial.cpp
- 项目包含：
  - 可执行目标 trivial

## trivial.cpp
```cpp
#include <GL/glut.h>

void display() {
    glClearColor(0.0, 1.0, 1.0, 0.0);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glutSwapBuffers();
}

int main(int argc, char** argv) {
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(512, 512);
    glutCreateWindow(argv[0]);
    glutDisplayFunc(display);
    glutMainLoop();
}
```

## CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(opengl_example LANGUAGES CXX)

# Find the required libraries (i.e., OpenGL and GLUT).
find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)

# Define a program target called trivial.
add_executable(trivial trivial.cpp)

# Set the includes and libraries for the trivial target.
target_include_directories(trivial PUBLIC ${GLUT_INCLUDE_DIR}
    ${OPENGL_INCLUDE_DIR})
target_link_libraries(trivial ${GLUT_LIBRARIES} ${OPENGL_LIBRARIES})
```

## CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(opengl_example LANGUAGES CXX)

# Find the required libraries (i.e., OpenGL and GLUT).
find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)

# Define a program target called trivial.
add_executable(trivial trivial.cpp)

# Set the includes and libraries for the trivial target.
target_link_libraries(trivial GLUT::GLUT OpenGL::GL)
```

- 想要构建简单的 CGAL 应用程序
- 使用 C++ 编写代码
- 使用 CGAL 库（以及 GMP 库）
- 项目中的文件：
  - CMakeLists.txt
  - orient_test.cpp
- 项目包含：
  - [ ] 可执行目标 orient_test

## orient_test.cpp
```cpp
#include <iostream>
#include <string>
#include <CGAL/Cartesian.h>
#include <CGAL/Filtered_kernel.h>

std::string toString(CGAL::Orientation orient) {
  switch (orient) {
  case CGAL::LEFT_TURN:
    return "left turn";
  case CGAL::RIGHT_TURN:
    return "right turn";
  case CGAL::COLLINEAR:
    return "collinear";
  }
}

int main(int argc, char** argv) {
  using Point = CGAL::Point_2<CGAL::Filtered_kernel<
  CGAL::Cartesian<double>>>;
  Point a, b, q;
  while (std::cin >> a >> b >> q) {
    auto orient = CGAL::orientation(a, b, q);
    std::cout << toString(orient) << '\n';
  }
}
```

## CMakeLists.txt
```cmake
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)

# Specify project and enable the C++ language.
project(cgal_demo LANGUAGES CXX)

# Find the required CGAL package.
find_package(CGAL REQUIRED)

# On some systems, GCC may need the -frounding-math option.
if (CMAKE_CXX_COMPILER_ID MATCHES GNU)
    add_compile_options("-frounding-math")
endif()

# Add a program target called orient_test.
add_executable(orient_test orient_test.cpp)

# Specify the includes and libraries for the orient_test target.
target_include_directories(orient_test PUBLIC ${CGAL_INCLUDE_DIRS})
target_link_libraries(orient_test ${CGAL_LIBRARY} ${GMP_LIBRARIES})
```

### HG2G 示例：概述
- 能够构建和安装 HG2G 库以及使用该库的应用程序
- 使用 C++ 编写代码
- 项目中的文件：
  - CMakeLists.txt
  - app/CMakeLists.txt
  - app/answer.cpp
  - hg2g/CMakeLists.txt
  - hg2g/answer.cpp
  - hg2g/question.cpp
  - hg2g/include/hg2g/answer.hpp
  - hg2g/include/hg2g/config.hpp.in
- 项目包含：
  - 库目标 hg2g
  - 可执行目标 answer
  - 选项 HG2G_ZAPHOD（采用布尔值）

## hg2g/include/hg2g/config.hpp.in
```cpp
#ifndef HG2G_CONFIG_H
#define HG2G_CONFIG_H
#define HG2G_VERSION "@HG2G_VERSION@"
#cmakedefine HG2G_ZAPHOD
#endif
```

## hg2g/include/hg2g/answer.hpp
```cpp
#include <string>
namespace hg2g {
std::string answer_to_ultimate_question();
std::string ultimate_question();
}
```

## hg2g/answer.cpp
```cpp
#include "hg2g/answer.hpp"
namespace hg2g {
std::string answer_to_ultimate_question() {return "42";}
}
```

## hg2g/question.cpp
```cpp
#include "hg2g/answer.hpp"
namespace hg2g {
std::string ultimate_question() {throw 42;}
}
```




### app/answer.cpp

```
#include <iostream>
#include <hg2g/config.hpp>
#include <hg2g/answer.hpp>

int main() {
#ifdef HG2G_ZAPHOD
    std::cout << "HG2G_ZAPHOD is defined\n";
#endif
    std::cout << "According to version " << HG2G_VERSION <<
        " of the HG2G library.\n";
    std::cout <<
        "The answer to the ultimate question is " <<
        hg2g::answer_to_ultimate_question() << ".\n";
}
```

## HG2G 示例：CMakeLists 文件

### CMakeLists.txt

```
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
project(hg2g_example LANGUAGES CXX)
option(HG2G_ZAPHOD "Define HG2G_ZAPHOD" FALSE)
# Set the version number and name.
set(HG2G_VERSION_MAJOR 1)
set(HG2G_VERSION_MINOR 42)
set(HG2G_VERSION_PATCH 0)
string(CONCAT HG2G_VERSION "${HG2G_VERSION_MAJOR}"
       ".${HG2G_VERSION_MINOR}" ".${HG2G_VERSION_PATCH}")
# Process the subdirectories hg2g and app.
add_subdirectory(hg2g)
add_subdirectory(app)
```

### app/CMakeLists.txt

```
# Add a program target called answer.
add_executable(answer answer.cpp)
# Link the answer program against the hg2g library.
target_link_libraries(answer hg2g)
# Install the answer program in the bin directory.
install(TARGETS answer DESTINATION bin)
```

### hg2g/CMakeLists.txt

```
# Place the names of the header and source files into
# variables (for convenience).
set(hg2g_headers include/hg2g/answer.hpp
"${CMAKE_CURRENT_BINARY_DIR}/include/hg2g/config.hpp")
set(hg2g_sources answer.cpp question.cpp)
# Add a library target called hg2g.
add_library(hg2g ${hg2g_sources} ${hg2g_headers})
# Specify the include directories for library.
target_include_directories(hg2g PUBLIC
include
"${CMAKE_CURRENT_BINARY_DIR}/include")
# Create a header file containing the config information.
configure_file(
include/hg2g/config.hpp.in
"${CMAKE_CURRENT_BINARY_DIR}/include/hg2g/config.hpp")
# Install the library in the lib directory.
install(TARGETS hg2g DESTINATION lib)
# Install the header files in the include/hg2g directory.
install(FILES ${hg2g_headers} DESTINATION include/hg2g)
```

hello、hg2g 和 example_100 是包含 CMake 项目的子目录

### CMakeLists.txt

```
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
# Specify the project and do not enable any languages.
project(examples LANGUAGES CXX)
# Include the module for external project functionality.
include(ExternalProject)
# Create a list of the subdirectories containing
# CMake projects to be built.
list(APPEND dirs hello hg2g "example 100")
# Add each project as an external project.
foreach(dir IN LISTS dirs)
    # Set target name to directory name with any
    # spaces changed to underscores.
    string(REPLACE " " "_" target "${dir}")
    # Add external project.
    externalproject_add("${target}"
        SOURCE_DIR "${CMAKE_SOURCE_DIR}/${dir}"
        BINARY_DIR "${CMAKE_BINARY_DIR}/${dir}"
        CMAKE_ARGS
        "-DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}"
        INSTALL_COMMAND "")
endforeach()
```

- 想要构建 LaTeX 文档（即从 LaTeX 源文件生成 PDF 文档）
- 项目中的文件：
  - CMakeLists.txt
  - main.tex
  - bib.bib
  - cmake_modules/UseLATEX.cmake

### main.tex

```
\documentclass{article}
\usepackage{graphicx}
\author{John Doe}
\title{Why I Like C++}
\begin{document}
\maketitle
\section{Why I Like C++}
What can I say?
C++~\cite{TCPL4} is a great language!\newline
\includegraphics[width=1in,height=1in,keepaspectratio]
{cpp.png}
\bibliographystyle{plain}
\bibliography{bib}
\end{document}
```

### bib.bib

```
@book{
TCPL4,
author = "B. Stroustrup",
title = "The {C++} Programming Language",
edition = "4th",
publisher = "Addison Wesley",
year = 2013
}
```

### CMakeLists.txt

```
cmake_minimum_required(VERSION 3.10 FATAL_ERROR)

# Specify the project name and indicate that no languages
# should be enabled.
project(my_doc NONE)

# Add the cmake_modules directory to the module search path.
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH}
${CMAKE_SOURCE_DIR}/cmake_modules)

# Include the UseLATEX module.
include(UseLATEX)

# Specify the properties of the LaTeX document such as its
# constituent source files (e.g., LaTeX, BibTeX, images,
# figures, etc.)
add_latex_document(main.tex IMAGES cpp.png BIBFILES bib.bib)
```

### cmake_modules/UseLATEX.cmake

此文件取自 https://cmake.org/Wiki/images/8/80/UseLATEX.cmake。

### 第 9.3.3 节

## 参考文献

- 1. Ken Martin 和 Bill Hoffman，《掌握 CMake——跨平台构建系统——CMake 3.1》，Kitware，2015 年。ISBN 978-1-930934-31-3。
- 2. CMake 教程（摘自书籍“掌握 CMake”），https://cmake.org/cmake-tutorial。
- 3. CMake 常见问题解答，https://cmake.org/Wiki/CMake_FAQ。
- 4. CMake Wiki，https://cmake.org/Wiki/CMake。
- 5. Kenneth Moreland，“UseLATEX.cmake：轻松构建 LaTeX 文档”，2.4.0 版。可在线查阅 https://cmake.org/Wiki/images/d/d7/UseLATEX.pdf。
- 6. CMakeUserUseLATEX https://cmake.org/Wiki/CMakeUserUseLATEX
- 7. UseLATEX GitHub 站点 https://github.com/kmorel/UseLATEX

## 演讲

- 1. Bill Hoffman，Google 技术演讲——使用 CMake 构建科学，2015 年 10 月 8 日。可在线查阅 https://youtu.be/TqjtN8NGt14。CMake 的非常基础的介绍。
- 2. Daniel Pfeifer，高效 CMake，C++ Now，2017 年 5 月 19 日，美国科罗拉多州阿斯彭。可在线查阅 https://youtu.be/bsXLMQ6WgIk。

# 第 10 部分

## 版本控制系统

## 第 10.1 节

## 版本控制系统

## 版本控制系统

- 版本控制（也称为修订控制）是对程序、文档和其他信息集合的更改进行管理。
- 在实践中，同一软件的多个版本在任何给定时间通常都会同时存在。
- 为了定位和修复错误，能够访问软件的不同版本至关重要，因为只有某些版本的软件可能包含该错误。
- 在同时开发多个软件版本时，有必要能够跟踪哪些信息属于哪个版本。
- 让开发人员手动维护版本信息是不切实际的，因为这非常容易出错。
- 因此，使用版本控制系统（VCS）以系统化的方式管理更改。
- VCS 的一些示例包括：源代码控制系统（SCCS）、修订控制系统（RCS）、并发版本系统（CVS）、Subversion、Mercurial 和 Git。

服务器
仓库
工作副本
用户 1
工作副本
用户 2
工作副本
用户 3

- 仓库仅位于服务器上
- 用户没有自己的仓库本地副本
- 示例：CVS 和 Subversion

服务器
仓库
仓库
工作副本
用户 1
仓库
工作副本
用户 2
仓库
工作副本
用户 3

- 每个用户都有自己的仓库本地副本
- 示例：Git 和 Mercurial

## 分布式版本控制的优缺点

### 分布式（相对于集中式）版本控制的优点：

- 大多数操作（即不与其他仓库同步的操作）都是本地的且极快
- 除与其他仓库同步的操作外，所有操作都可以在没有网络连接的情况下执行
- 更健壮（例如，由于信息在仓库之间复制，数据丢失的可能性较小，对网络/服务器连接的依赖较少）
- 可以在本地提交新的更改集，而无需其他人看到它们
- 在向所有人展示更改之前，更容易只与一两个人共享更改

### 分布式（相对于集中式）版本控制的缺点：

- 由于仓库存储在本地，需要更多的本地磁盘空间
- 如果仓库变得很大，下载它可能需要相当长的时间




## Section 10.2

### Git

- Git 是开源分布式（即，去中心化）版本控制系统
- 由 Linus Torvalds 创建
- 开发始于 2005 年，同年晚些时候发布了第一个版本
- 旨在以速度和效率支持从非常小到非常大的各种规模项目
- 可以高效处理非常大量的文件
- 可以高效处理大量的并行分支
- 文件的修订历史建模为有向无环图（DAG）
- 官方网站：https://git-scm.com

- Git 拥有非常庞大的用户基数，并在工业界广泛使用

- 一些使用 Git 的组织包括：

  - 苹果 (https://github.com/apple)
  - eBay (https://github.com/eBay)
  - Facebook (https://github.com/facebook)
  - Google (https://github.com/google)
  - Intel (https://github.com/intel)
  - 微软 (https://github.com/Microsoft)
  - 英伟达 (https://github.com/NVIDIA)
  - Twitter (https://github.com/twitter)

- 一些使用 Git 的项目包括：

  - Linux 内核 (https://github.com/torvalds/linux)
  - Android (https://android-review.googlesource.com)
  - Qt (http://code.qt.io)
  - Gnome (https://git.gnome.org)
  - Eclipse (https://git.eclipse.org)
  - KDE (https://github.com/KDE)
  - FreeDesktop (https://cgit.freedesktop.org)

- 仓库实际上是一个数据库，记录版本控制下目录树中所有文件所有版本的信息。
- 提交只是仓库中特定版本所包含的所有文件的记录（即，快照）。
- 此记录包括每个文件在目录树中的位置以及文件的内容。
- 对于目录树的每个版本，仓库都有一个对应的提交（即，快照）。

- 修订历史可以表示为有向无环图（DAG）。
- 图中的每个节点对应仓库中的一个提交。
- 图中的每条边指向修订历史中紧邻的前一个提交。
- DAG 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2053_0.png)

C1 基于从 C0 更改的内容；
C2 基于从 C1 更改的内容；
C4 基于从 C2 更改的内容；
C6 基于合并 C4 和 C5 的内容；
...

- 单个（master）分支：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2054_0.png)

- master、开发和主题分支：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2054_1.png)

- master 分支：用于发布（高度稳定，经过充分测试）
- 开发分支：用于开发工作（可能不稳定）
- 主题分支：用于高度实验性的工作

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2055_0.png)

### 三种不同类型的数据：

- 工作树：用户正在处理的文件所在的目录层次结构
- 暂存区（也称为暂存区）：暂时标记为要提交的更改存储的位置
- 仓库：用于存储所有数据版本及其关联元数据的数据库

### 对数据的三种基本本地操作：

- 检出：从仓库中将特定版本的数据填充到工作树
- 暂存：将工作树中的更改应用到暂存区
- 提交：将暂存区中的更改应用到仓库

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2056_0.png)

- 克隆：创建远程仓库的副本作为本地仓库

- 在仓库之间传播更改的三种基本操作：

  - 推送：将更改从本地仓库传播到远程仓库
  - 获取：将更改从远程仓库传播到本地仓库而不合并更改
  - 拉取：将更改从远程仓库传播到本地仓库并合并更改

- HEAD 名称是对仓库中当前使用的分支的引用。
- 通常（即，除了分离 HEAD 的情况外），HEAD 指向当前分支。
- 考虑一个只有一个 master 分支和三个提交 C1、C2 和 C3（其中 C3 是最新的）的仓库，当前分支是 master。这将显示如下：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2057_0.png)

- 考虑一个远程仓库，其提交历史如下所示，只有一个分支 `master`。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2058_0.png)

- 克隆上述仓库将产生一个新的本地仓库，其提交历史如下所示，带有（本地）分支 `master` 和远程跟踪分支 `origin/master`。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2058_1.png)

- 从远程仓库获取的分支称为 **远程跟踪分支**。

- 远程跟踪分支是对远程仓库中提交的引用，用于推送和获取/拉取等操作。

1. 考虑以下只有一个 master 分支的远程仓库：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2059_0.png)

2. 克隆远程仓库会产生一个与远程仓库相同的新本地仓库，但添加了远程跟踪分支 origin/master，如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2059_1.png)

3. 将更改 $A_1$ 提交到本地仓库的 `master` 分支会将本地仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2060_0.png)

4. 将更改 $A_2$ 提交到本地仓库的 `master` 分支会将本地仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2060_1.png)

5. 另一个用户将更改 B1 和 B2 提交到远程仓库会将远程仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2061_0.png)

6. 从远程仓库获取（到本地仓库）会将本地仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2061_1.png)

7. 将 `origin/master` 分支合并到 `master` 分支（在本地仓库中）会将本地仓库转换为如下所示：

8. 推送（从本地仓库）到远程仓库会分别将远程和本地仓库转换为如下所示：

## 提交历史示例：设置远程的命令

```
1   TOP_DIR=`pwd`
2
3   cd $TOP_DIR
4   mkdir remote
5   cd remote
6   git init
7   printf "apple\n" >> fruits.txt
8   git add fruits.txt
9   git commit -m "Added file fruits.txt" # Commit C1
10  printf "banana\n" >> fruits.txt
11  git add fruits.txt
12  git commit -m "Added banana to fruits.txt" # Commit C2
13  git init --bare .git
14  mv .git $TOP_DIR/remote.git
15  cd $TOP_DIR
16  rm -rf remote
```

## 提交历史示例：其余命令

```
1 cd $TOP_DIR
2 git clone remote.git local-1
3
4 cd $TOP_DIR/local-1
5 printf "grape\n" >> fruits.txt
6 git add fruits.txt
7 git commit -m "Added grape to fruits.txt" # Commit A1
8 printf "orange\n" >> fruits.txt
9 git add fruits.txt
10 git commit -m "Added orange to fruits.txt" # Commit A2
11
12 cd $TOP_DIR
13 git clone remote.git local-2
14 cd local-2
15 printf "red\n" >> colors.txt
16 git add colors.txt
17 git commit -m "Added file colors.txt" # Commit B1
18 printf "green\n" >> colors.txt
19 git add colors.txt
20 git commit -m "Added green to colors.txt" # Commit B2
21 git push
22
23 cd $TOP_DIR/local-1
24 git push # ERROR: local repository not up to date
25 git fetch
26 git merge -m "Merged changes." # Commit A3
27 git push
```

- Git 采用三个层级的配置设置，按优先级从高到低依次如下：

1. 本地（即，每个仓库）
2. 全局（即，每个用户）
3. 系统（即，系统范围）

- 配置系统设置可能需要管理员权限。

- 在 Linux 系统上，全局设置通常存储在文件 $HOME/.gitconfig 中。





## Git 一页速览

- **配置用户信息并克隆仓库：**
  
  ```
  git config --global user.name "John Doe"
  git config --global user.email jdoe@gmail.com
  git clone $repository $directory
  ```

- **编辑工作树并根据本地仓库适当暂存更改：**
  
  ```
  git add $path_to_add
  git mv $source_path $destination_path
  git rm $file_to_remove
  git rm -r $directory_to_remove
  ```

- **检查已暂存的更改，然后将这些更改提交到本地仓库：**
  
  ```
  git status
  git commit
  ```

- **将更改从本地仓库推送到远程仓库：**
  
  ```
  git push
  ```

- **根据需要，从远程仓库检索更改并在本地合并（例如，如果推送因过期而失败）：**
  
  ```
  git pull
  ```

### 第 10.2.1 节

### 基本命令

- 要查询 Git 软件的版本，请键入：
  
  `git --version`

- 几个 Git 版本的原始发布日期如下：

| 版本 | 原始发布日期 |
|---|---|
| 1.0 | 2005-12-21 |
| 1.7 | 2010-02-13 |
| 1.8 | 2012-10-21 |
| 1.9 | 2014-02-14 |
| 2.0 | 2014-05-28 |
| 2.3 | 2015-02-05 |
| 2.8 | 2016-03-28 |
| 2.12 | 2017-02-24 |
| 2.16 | 2018-01-17 |

- 要获取 `git` 命令的一般帮助，请使用以下形式的命令：
  
  `git help [options]`

- 要获取 `git` 命令或指南 `$item` 的详细信息，请使用以下形式的命令：
  
  `git help [options] $item`

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -a | 列出所有可获取帮助的命令 |
| -g | 列出所有可用的帮助指南 |
| -w | 使用 Web 浏览器以 HTML 格式显示 |
| -m | 以 man（即手册页）格式显示 |

- 要获取 `commit` 命令的详细帮助，并在 Web 浏览器中以 HTML 格式显示信息，请键入：
  
  `git help -w commit`

- 要列出所有可用的帮助指南，请键入：
  
  `git help -g`

- 要将变量 `$name` 设置为值 `$value`，请使用以下形式的命令：
  
  `git config [options] $name $value`

- 要取消设置变量 `$name`，请使用以下形式的命令：
  
  `git config [options] --unset $name`

- 要列出所有当前变量设置，请使用以下形式的命令：
  
  `git config [options] -l`

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| --system | 仅考虑系统范围的设置 |
| --global | 仅考虑全局（即每用户）设置 |
| --local | 仅考虑本地（即每仓库）设置 |

### 一些常用的 Git 变量

| 变量 | 描述 |
|---|---|
| core.askPass | 用于输入用户名和密码凭据的程序 |
| core.editor | 用于编辑的程序 |
| core.pager | 用于分页输出的程序 |
| credential.helper | 在需要用户名或密码凭据时调用的外部程序 |
| user.name | 用户的全名 |
| user.email | 用户的电子邮件地址 |
| web.browser | 用于浏览 Web 的程序 |

- 要将用户名全局设置为“John Doe”，请键入：
  
  `git config --global user.name "John Doe"`

- 要将电子邮件地址全局设置为“jdoe@gmail.com”，请键入：
  
  `git config --global user.email jdoe@gmail.com`

- 要列出所有系统、全局和本地变量，请键入：
  
  `git config -l`

- 要仅列出全局变量，请键入：
  
  `git config --global -l`

- 要仅列出当前仓库的本地（即每仓库）变量，请键入：
  
  `git config --local -l`

- 要为 1 小时（即 3600 秒）启用用户凭据的全局缓存，请键入：
  
  ```
  git config --global \
  credential.helper 'cache --timeout=3600'
  ```

- 要禁用所有用户凭据缓存（即系统、全局和仓库级别）并清除任何缓存值，请键入：
  
  ```
  git config --unset credential.helper
  git config --global --unset credential.helper
  git config --system --unset credential.helper
  git credential-cache exit
  ```

- 要确保提示输入用户凭据使用标准输入/输出（而不是，例如，弹出窗口），请键入：
  
  ```
  git config --unset core.askPass
  git config --global --unset core.askPass
  git config --system --unset core.askPass
  unset GIT_ASKPASS
  unset SSH_ASKPASS
  ```

## 创建空仓库

- 要创建空仓库，请使用以下形式的命令：
  
  `git init [$directory]`

- 如果未指定 `$directory`，则默认为当前目录。

- 仓库在目录 `$directory` 中创建。

- 如果 `$directory` 已包含仓库，则仓库将被重新初始化（以非破坏性方式）。

- Git 用于在内部维护仓库状态的所有信息都存储在工作树顶级目录中名为 `.git` 的目录中。

- 要在目录 `hello`（当前不存在）中创建新仓库，请键入：
  
  `git init hello`

### 克隆仓库

- 要克隆仓库 `$repository`，请使用以下形式的命令：
  
  `git clone [options] $repository [$directory]`

- 如果未指定 `$directory`，则默认为从 `$repository` 推导出的值。

- 克隆的仓库放置在目录 `$directory` 中。

- 仓库指定符 `$repository` 可以是 URL（用于通过网络服务器访问的仓库）或目录（用于通过本地文件系统访问的仓库）。

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -b $branch | 克隆后，检出分支 `$branch` |

- 要克隆与 URL https://github.com/uvic-aurora/hello-world.git 关联的仓库到目录 hello-world，请键入：
  
  ```
  git clone \
  https://github.com/uvic-aurora/hello-world.git \
  hello-world
  ```

- 要将文件/目录 `$path...` 添加到索引中（即，标记为稍后提交），请使用以下形式的命令：
  
  `git add $path...`

- 运行 `git add` 命令时 `$path...` 的内容会被暂存；随后对这些内容的更改不会自动暂存。

- 当暂存目录时，其下包含的所有目录和文件都会被暂存（即，暂存是递归的）。

- 要防止目录中某些文件/目录被暂存，可以将它们列在该目录中的 `.gitignore` 文件中。

- 要将文件 `README` 和 `LICENSE` 添加到索引中，请键入：
  
  `git add README LICENSE`

- 要将目录 `src`（及其下包含的所有内容）添加到索引中，请键入：
  
  `git add src`

- 要从索引中删除所有更改，请键入：
  
  `git reset`

- 要从索引中删除文件/目录 `$path...`，请使用以下形式的命令：
  
  `git reset $path...`

- 要撤销命令“git add README LICENSE”的效果，请键入：
  
  `git reset README LICENSE`

- 要撤销命令“git add README”的效果，请键入：
  
  `git reset README`

要将文件/目录 `$source` 移动到 `$destination`，请使用以下形式的命令：

```
git mv [options] $source $destination
```

要将多个文件 `$s_1, $s_2, ..., $s_n` 移动到目录 `$destination_directory`，请使用以下形式的命令：

```
git mv [options] $s_1 $s_2 ... $s_n \
$destination_directory
```

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -f | 即使目标存在也强制移动 |

要将文件 README 重命名为 README.old，请键入：

```
git mv README README.old
```

要将文件 hello.cpp 和 goodbye.cpp 移动到目录 src，请键入：

```
git mv hello.cpp goodbye.cpp src
```

要从工作树和索引中删除文件/目录 `$path...`，请使用以下形式的命令：

```
git rm [options] $path...
```

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -f | 覆盖最新检查 |
| -r | 如果给定路径是目录，则递归删除其下的文件 |

要从工作树和索引中删除目录 src 及其下的所有文件和目录，请键入：

```
git rm -r src
```

要从工作树和索引中删除文件 README 和 LICENSE，请键入：

```
git rm README LICENSE
```




要提交所有暂存的更改，请使用如下形式的命令：

`git commit [options]`

一些常用选项包括：

| 选项 | 描述 |
| --- | --- |
| `-a` | 自动暂存已修改或已删除的任何文件 |
| `-m $message` | 将消息设置为 $message |

要使用消息“Fixed overflow bug”提交所有暂存的更改，请键入：

`git commit -m "Fixed overflow bug"`

要使用消息“Fixed overflow bug”提交所有暂存的更改，并自动暂存任何已修改或已删除的文件，请键入：

`git commit -a -m "Fixed overflow bug"`

要显示工作区的状态，请使用如下形式的命令：

```
git [options] status
```

一些常用选项包括：

| 选项 | 描述 |
| --- | --- |
| --long | 以长格式输出（默认） |
| --short | 以短格式输出 |

此命令显示的信息包括：

- 索引与当前 HEAD 提交之间存在差异的路径（即，文件和目录），（即，运行 `git commit` 将提交的内容）
- 工作区与索引之间存在差异的路径以及 Git 未跟踪的路径（即，在 `git commit` 之前运行 `git add` 可能提交的内容）

要以长形式显示工作区的状态，请键入：

```
git status
```

要显示提交历史记录（可将其限制为特定的修订范围 $revision_range 或文件/目录 $path...），请使用如下形式的命令：

```
git log [options] [$revision_range] [[--] $path...]
```

一些常用选项包括：

| 选项 | 描述 |
| --- | --- |
| --since $date | 选择晚于日期 $date 的提交 |
| --until $date | 选择早于日期 $date 的提交 |
| -$n | 选择最后 $n 个提交 |
| -S $pattern | 选择添加/删除与模式 $pattern 匹配的字符串的提交 |
| --graph | 绘制提交历史记录的文本图形 |
| --all | 考虑所有分支/远程仓库/标记 |
| --grep $pattern | 仅选择消息与模式 $pattern 匹配的提交 |

- 要显示自 2016-01-01 以来文件 README 的提交历史记录，请键入：
  
  ```
  git log --since 2016-01-01 README
  ```

- 要显示 2014-01-01 至 2014-12-31 之间所有文件的提交历史记录，请键入：
  
  ```
  git log --since 2014-01-01 --until 2014-12-31
  ```

- 要显示所有分支中所有文件的带文本图形的提交历史记录，请键入：
  
  ```
  git log --all --graph
  ```

- 要显示自 v1.0 以来直至包含 v2.0 的所有提交的提交历史记录（假设 v1.0 和 v2.0 存在），请键入：
  
  ```
  git log v1.0..v2.0
  ```

- 要显示文件/目录 `$path...`（默认为所有文件/目录）之间工作区与索引的更改（即，可暂存但尚未暂存的内容），请使用如下形式的命令：
  
  `git diff [options] [$path...]`

- 要显示文件/目录 `$path...`（默认为所有文件/目录）之间索引与名为提交 `$commit`（默认为 `HEAD`）的更改，请使用如下形式的命令：
  
  `git diff [options] --cached [$commit] -- \
  [$path...]`

- 要显示文件/目录 `$path...`（默认为所有文件/目录）之间工作区与名为提交 `$commit`（默认为 `HEAD`）的更改，请使用如下形式的命令：
  
  `git diff [options] [$commit] -- [$path...]`

- 要显示两个任意提交 `$commit1` 和 `$commit2` 之间文件/目录 `$path...` 的更改，请使用如下形式的命令：
  
  `git diff [options] $commit1 $commit2 -- \
  [$path...]`

一些常用选项包括：

| 选项 | 描述 |
| --- | --- |
| -b | 忽略空白量的变化 |
| -w | 忽略所有空白 |
| --ignore-blank-lines | 忽略空行 |

要显示所有文件/目录之间工作区与索引的所有更改，请键入：

```
git diff
```

要显示文件 README 之间工作区与索引的所有差异，忽略空白量的变化，请键入：

```
git diff -b README
```

## 查找匹配模式的行

要查找工作区中文件 $path...（默认为所有文件）中满足 p_options 指定条件的所有文本行，请使用如下形式的命令：

git grep [options] [p_options] -- [$path...]

### 一些常用选项：

| 选项 | 描述 |
| --- | --- |
| -l | 仅打印匹配的文件名 |
| -i | 忽略大小写 |
| --max-depth $depth | 最多下降 $depth 级目录 |
| -v | 选择不匹配的行 |
| -F | 模式为固定字符串 |
| -E | 模式为扩展 POSIX 正则表达式 |
| -e $pattern | 指定模式 $pattern |
| --and | 逻辑与 |
| --or | 逻辑或 |
| --not | 逻辑非 |
| ( | 用于分组逻辑操作 |
| ) | 用于分组逻辑操作 |
| --cache | 在索引中搜索而不是在工作区中搜索 |

- 要以不区分大小写的方式在工作区中所有文件中搜索文本“hello”，请键入：
  
  git grep -i -e hello

- 要仅打印与前一示例中指定的模式匹配的文件名，请键入：
  
  git grep -i -e hello -l

- 要查找工作区中后缀为“.cpp”或“.hpp”且包含“#include <vector>”或“#include <list>”行的所有文件，请键入：
  
  git grep -e '#include <vector>' --or \
  -e '#include <list>' -- '*.cpp' '*.hpp'

- 要执行与前一示例相同的搜索但在索引中而不是在工作区中，请键入：
  
  git grep --cache -e '#include <vector>' --or \
  -e '#include <list>' -- '*.cpp' '*.hpp'

## 删除未跟踪的文件和目录

- 要删除工作区中所有未跟踪的文件，请使用如下形式的命令：
  `git clean [options]`

- 一些常用选项包括：

| 选项 | 描述 |
| --- | --- |
| -d | 除未跟踪的文件外，还删除未跟踪的目录 |
| -f | 强制删除文件 |
| -i | 启用交互模式 |
| -n | 显示将要执行的操作而不实际执行任何操作 |
| -x | 不使用标准忽略规则（例如 .gitignore 文件中指定的规则） |

- 要删除工作区中所有未跟踪的文件和目录（不包括 Git 忽略的文件），请键入：
  `git clean -d -f`

- 要删除工作区中所有未跟踪的文件和目录（包括 Git 忽略的文件），请键入：
  `git clean -d -f -x`

.gitignore 文件指定哪些文件和目录是有意未跟踪且应被 Git 忽略的。

.gitignore 文件的目的是确保某些未被 Git 跟踪的文件保持未跟踪状态。

.gitignore 文件列出了指定应被 Git 忽略的文件的模式。

“！”前缀会否定一个模式。

前导斜杠匹配包含 .gitignore 文件的目录。例如，/hello.cpp 匹配 hello.cpp 但不匹配 some/subdirectory/hello.cpp。

.gitignore 文件中的模式适用于包含该文件的目录以及工作区中该文件下的所有目录。

树中较高级别的 .gitignore 文件中的模式会被较低级别的 .gitignore 文件中的模式覆盖。

工作区根目录中的 .gitignore 文件可用于为整个树建立忽略默认值。

```
# ignore all object files
*.o
# ignore all library files
*.a
# ignore foobaz only in this directory
/foobaz
# ignore foo only in directory example
/example/foo
```

- .gitattributes 文件用于为文件/目录指定属性。
- 例如，可以通过 .gitattributes 文件控制文件是采用二进制格式还是文本格式。
- .gitattributes 文件的示例如下：
  ```
  # Consider all PNM files to be binary.
  *.pnm binary
  ```
- .gitattributes 文件中的设置适用于包含该文件的目录以及工作区中该文件下的所有目录。
- 树中较高级别的 .gitattributes 文件中的设置会被较低级别的 .gitattributes 文件中的设置覆盖。
- 工作区根目录中的 .gitattributes 文件可用于为整个树建立属性默认值。




## 跟踪空目录

- `git` 的当前实现不允许跟踪空目录。

- 解决此问题的最佳方法是在目录中创建一个 `.gitignore` 文件，该文件忽略除 `.gitignore` 文件本身之外的所有文件。

- 这样的 `.gitignore` 文件可能如下所示：

```
# First, ignore everything in this directory.
*
# Now, override the preceding rule and force
# the .gitignore file not to be ignored.
!.gitignore
```

- 这不是一个完美的解决方案，因为它要求“空”目录包含一个文件（即一个 `.gitignore` 文件），并且该文件被提交到仓库。

## 第 10.2.2 节
### 与远程相关的命令

- 要列出远程，请使用以下形式的命令：

```
git remote [general_options]
```

- 一些常规选项包括：

| 选项 | 描述 |
|---|---|
| -v | 启用详细模式 |

- 要添加带有关联 URL $url 的远程 $remote，请使用以下形式的命令：

```
git remote add $remote $url
```

- 要删除远程 $remote，请使用以下形式的命令：

```
git remote rm $remote
```

- 要将远程从 $old 重命名为 $new，请使用以下形式的命令：

```
git remote rename $old $new
```

- 要显示远程 $remote 的详细信息，请使用以下形式的命令：

```
git remote [general_options] show $remote
```

## 从另一个仓库获取更改

- 要从远程 $remote（通常默认为 origin）获取更改，请使用以下形式的命令：
  `git fetch [$remote]`

- 获取操作会收集目标分支中不存在于当前分支的任何提交，并将其存储在本地仓库中。

- 执行获取操作始终是安全的，因为不会尝试合并，因此不会出现冲突。

- 通过频繁获取，可以保持本地仓库处于最新状态，而无需被迫合并。

- 要将更改推送到远程 $remote（通常默认为 origin）的分支 $branch（通常默认为当前分支），请使用以下形式的命令：

  `git push [options] [$remote [$branch]]`

- 将新的本地分支推送到远程时，应指定 -u 选项。

- 要仅删除远程 $remote 上的分支 $branch，请使用以下形式的命令：

  `git push --delete origin $branch`

- 如果要删除远程上存在但本地仓库中不存在的分支，则前面的命令很有用。

- 要仅删除远程 $remote 上的标签 $tag，请使用以下形式的命令：

  `git push --delete origin $tag`

- 要推送到默认远程和分支，请键入：

  `git push`

- 要从远程 $remote 的分支 $branch 拉取更改，请使用以下形式的命令：
  `git pull [$remote [$branch]]`
- 要从默认远程和分支拉取，请键入：
  `git pull`
- 拉取大致相当于先获取再合并。
- 拉取会自动合并提交，而不允许先进行审查。
- 出于此原因，有些人建议分别使用获取和合并，而不是执行拉取操作。
- 此外，在某些情况下，使用拉取操作可能会导致不必要的合并提交。

## 合并更改

- 要将分支 `$branch`（通常默认为当前分支的上游分支）的更改合并到当前分支，请使用以下形式的命令：

  `git merge [$branch]`

- 要从默认分支合并，请键入：

  `git merge`

- 请注意，合并方向是从分支 `$branch` 到当前分支。

- 建议在运行 `git merge` 之前确保任何未提交的更改都已提交，以便在发生冲突时降低出现重大困难的可能性。

- 如果发生冲突，将不会执行提交，并且需要手动干预来解决冲突。

### 第 10.2.3 节
### 与分支相关的命令

## 列出、创建和删除分支

- 要列出所有分支，请使用以下形式的命令：
  `git branch [options]`

- 要创建分支 $branch，请使用以下形式的命令：
  `git branch [options] $branch`

- 要删除（本地）分支 $branch，请使用以下形式的命令：
  `git branch [options] -d $branch`

- 一些常用选项包括：

| 选项 | 描述 |
|--------|-------------|
| -a | 列出远程和本地分支 |
| -r | 列出或删除远程分支 |
| -v | 为列出启用详细模式（使用两次以获得更详细的模式） |

- 使用 `git branch` 创建新分支时，不会自动检出（即切换到使用）新分支。

- 要检出（即切换到）分支 $branch，请使用以下形式的命令：

```
git checkout $branch
```

- 检出分支会更改工作树的文件/目录以匹配该分支。

- 如果你对一个或多个文件有本地修改，而这些文件在当前分支和要切换到的分支之间有所不同，则该命令会拒绝切换分支，以保持你的修改在上下文中。

### 第 10.2.4 节
### 与标签相关的命令

- 要列出所有标签，请键入：
  `git tag`
- 要使用名称 $name 为提交 $commit（默认为 HEAD）打标签，请使用以下形式的命令：
  `git tag [options] $name [$commit]`
- 要删除名称为 $name... 的（本地）标签，请使用以下形式的命令：
  `git tag -d $name...`

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -a | 创建未签名的带注释标签 |

- 要为 master 分支上最近的提交创建带注释的标签 version-1.0，请键入：
  `git tag -a version-1.0 master`
- 要删除标签 version-1.0，请键入：
  `git tag -d version-1.0`

- 要将标签 $tag 推送到远程 $remote，请使用以下形式的命令：

  `git push $remote $tag`

- 要将标签 v1.0 推送到远程 origin，请键入：

  `git push origin v1.0`

### 第 10.2.5 节
### 杂项

- 可以使用裸克隆和镜像推送操作创建整个 Git 仓库（包括所有标签和本地分支）的精确副本

- 要将仓库 $source_repo 复制到（已存在的）远程仓库 $destination_repo（覆盖仓库内容），请使用命令序列：

```
# Create a bare clone of the repository.
git clone --bare $source_repo $bare_dir
# Mirror push to the destination repository.
git -C $bare_dir push --mirror $destination_repo
# Remove the temporary local bare repository.
rm -rf $bare_dir
```

- 要将仓库 $source_repo 复制到本地仓库目录 $destination_dir，只需使用命令执行裸克隆操作：

```
git clone --bare $source_repo $destination_dir
```

- 如果使用 SSH 访问仓库，通常需要提供 SSH 密码短语

- 为了避免每次需要时都输入 SSH 密码短语，可以使用 SSH Agent 缓存密码短语并在需要时提供

- 要启动 SSH Agent 并为私钥文件 $key_file 提供要缓存的密码短语，请使用命令序列：

```
# Start SSH Agent
eval `ssh-agent`
# Provide passphrase for particular key.
ssh-add $key_file
```

- 在 Unix 系统上，SSH 密钥信息通常存储在目录 $HOME/.ssh 中

## 附加说明

- 如果文件是从一个或多个其他文件生成的，则称为派生文件（例如，目标文件是从其对应的源代码文件生成的，PDF 或 PostScript 文件是从其对应的 LATEX 源文件生成的）。

- 不要将派生文件置于版本控制下，因为此类文件完全冗余，并且通常会导致仓库大小显著增加。

- 不要将大型不变数据集置于版本控制下，因为这将大大增加仓库大小而没有任何实际好处（即，由于数据集不变，将永远不会有多个版本需要管理）。

- 避免将敏感信息（例如，密码）置于版本控制下。

- 请记住，从特定提交中删除文件并不会从仓库中删除该文件，因为该文件仍将存在于其他提交中。





## Git-Related Software

- Gitg. 一个用于查看 Git 仓库的 GNOME GUI 客户端。https://wiki.gnome.org/Apps/Gitg.
- Meld. 一个可视化的差异比较和合并工具。http://meldmerge.org.
- Hub. 一个用于 Git 的命令行封装工具，可更轻松地使用 GitHub。https://hub.github.com.

### 第 10.2.6 节

## 参考文献

- 1 官方 Git 网站。https://git-scm.com，2016 年 8 月。

  该网站有许多与 Git 相关的优秀资源，包括：

- 1 Git 下载：https://git-scm.com/downloads.

  该网页提供适用于各种平台的 Git 软件，包括 Linux、Mac OS X 和 Windows。

- 2 Git 图书：Scott Chacon 和 Ben Straub, Pro Git，http://git-scm.com/book.

  这本在线图书也可以下载为多种格式（包括 PDF）。

- 3 Git 视频：https://git-scm.com/videos.

  该网页有几段关于 Git 各个方面的短视频。

- 2 学习 Git 和 GitHub 的优秀资源，https://help.github.com/articles/good-resources-for-learning-git-and-github 2016 年 8 月。

  该网页列出了许多学习 Git 和 GitHub 的优秀资源。

- 3 TryGit 教程，https://try.github.com，2016 年 8 月。

  这个在线 Git 教程允许用户在网页浏览器中尝试 Git。

- 4 J. Loeliger. 使用 Git 进行版本控制。

  O'Reilly, 塞巴斯托波尔, CA, 美国, 2009.

- 1 Linus Torvalds, Google 技术演讲：Linus Torvalds 论 git —— Git：源代码控制应有的样子！, 2007 年 5 月。可在线观看 https://youtu.be/4XpnKHJAok8.

  Linus Torvalds 分享了他对 Git 的看法，Git 是他创建的源代码管理系统。

- 2 Matthew McCullough, Git 和 GitHub 基础，2013 年 7 月。可在线观看 https://youtu.be/U8GBXvdmHT4.

  这是一个使用 Git 的极佳入门。

- 3 Scott Chacon, 与 GitHub 的 Scott Chacon 介绍 Git，2011 年 6 月。可在线观看 https://youtu.be/ZDR433b0HJY.

  这是另一个流行的使用 Git 入门。

- 4 Matthew McCullough, 进阶 Git：图、哈希和压缩，天哪！, 2012 年 9 月。可在线观看 https://youtu.be/ig5E8CcdM9g.

  这是一个关于 Git 的非常好的更高级演讲。

# 第 11 部分

### 杂项

### foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
bool is_odd(int x) {return (x % 2) != 0;}
bool is_even(int x) {return (x % 2) == 0;}
}
#endif
```

### main.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
    std::cout << foo::is_odd(42) << ' ' <<
        foo::is_even(42) << '\n';
}
```

### other.cpp

```cpp
#include "foo.hpp"
// ...
```

### foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
inline bool is_odd(int x) {return (x % 2) != 0;}
inline bool is_even(int x) {return (x % 2) == 0;}
}
#endif
```

### main.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
    std::cout << foo::is_odd(42) << ' ' <<
        foo::is_even(42) << '\n';
}
```

### other.cpp

```cpp
#include "foo.hpp"
// ...
```

### 这段代码有什么问题？

foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
inline bool is_odd(int x);
inline bool is_even(int x);
}
#endif
```

foo.cpp

```cpp
#include "foo.hpp"
namespace foo {
bool is_odd(int x) {return (x % 2) != 0;}
bool is_even(int x) {return (x % 2) == 0;}
}
```

app.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
  std::cout << foo::is_odd(42) << ' ' <<
  foo::is_even(42) << '\n';
}
```

### foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
inline bool is_odd(int x) {return (x % 2) != 0;}
inline bool is_even(int x) {return (x % 2) == 0;}
}
#endif
```

### app.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
  std::cout << foo::is_odd(42) << ' ' <<
  foo::is_even(42) << '\n';
}
```

### foo.hpp

```
#ifndef foo_hpp
#define foo_hpp
namespace foo {
template <typename T> T abs(const T& x);
}
#endif
```

### foo.cpp

```
#include "foo.hpp"
namespace foo {
template <typename T> T abs(const T& x)
{return (x < 0) ? (-x) : x;}
}
```

### app.cpp

```
#include <iostream>
#include "foo.hpp"
int main() {
std::cout << foo::abs(-42) << ' ' <<
foo::abs(-3.14) << '\n';
}
```

### foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
template <typename T> T abs(const T& x);
}
#endif
```

### foo.cpp

```cpp
#include "foo.hpp"
namespace foo {
template <typename T> T abs(const T& x)
{return (x < 0) ? (-x) : x;}
template int abs<int>(const int&);
template double abs<double>(const double&);
}
```

### app.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
  std::cout << foo::abs(-42) << ' ' <<
    foo::abs(-3.14) << '\n';
}
```

### foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
namespace foo {
template <typename T> T abs(const T& x)
{return (x < 0) ? (-x) : x;}
}
#endif
```

### app.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
    std::cout << foo::abs (-42) << ' ' <<
    foo::abs (-3.14) << '\n';
}
```

### 关于头文件和函数声明的说明

- 每个函数（无论是内联还是非内联，或模板或非模板）都必须在使用前被 *声明*。

- 因此，作为接口一部分的函数通常应在 *头文件* 中声明，以便接口的用户可以通过简单包含头文件来获取接口所需的声明。

- 内联函数应始终在使用前被 *定义*。

- 因此，在头文件中声明的内联函数通常也应在该文件中 *定义*。

- 模板函数必须在使用点 *定义*，以便模板可以被隐式实例化。

- 因此，在头文件中声明的模板函数通常也应在该文件中 *定义*。

- 一个函数不能被定义多次。

- 因此，除非函数是内联函数或模板，否则不应在头文件中定义它，因为如果头文件被多个源文件包含，这将导致多重定义。

### 这段代码有什么问题？

foo.hpp

```
#ifndef foo_hpp
#define foo_hpp
#include <cmath>
namespace foo {
double log(double x, double b);
}
#endif
```

foo.cpp

```
#include <cmath>
#include "foo.hpp"
namespace foo {
double log(double x, double b = 10.0)
{return std::log(x) / std::log(b);}
}
```

app.cpp

```
#include <iostream>
#include "foo.hpp"
int main() {
  std::cout << foo::log(16.0, 2.0) << ' ' <<
  foo::log(10.0) << '\n';
}
```

### foo.hpp

```cpp
#ifndef foo_hpp
#define foo_hpp
#include <cmath>
namespace foo {
double log(double x, double b = 10.0);
}
#endif
```

### foo.cpp

```cpp
#include <cmath>
#include "foo.hpp"
namespace foo {
double log(double x, double b)
{return std::log(x) / std::log(b);}
}
```

### app.cpp

```cpp
#include <iostream>
#include "foo.hpp"
int main() {
    std::cout << foo::log(16.0, 2.0) << ' ' <<
    foo::log(10.0) << '\n';
}
```

# 第 12 部分

### 更多学习资源

### 知识的局限

- 了解自己不知道什么。

- 当你对某事不确定时提出问题，并确保你询问的人足够有知识，能给出 *正确* 的答案。

- 了解哪些信息资源可以 *信任*。

- 学习有效地使用参考资料（例如，库文档、标准）。

后续幻灯片中列出了与 C++ 编程语言、C++ 标准库和其他 C++ 库（如 Boost）相关的各种主题的一些优秀参考资料。

以下个人（受 C++ 社区高度尊重）关于 C++ 的任何信息（例如，书籍、教程、视频、研讨会）均强烈推荐：

- Bjarne Stroustrup（C++ 的创建者）
- Scott Meyers
- Herb Sutter（ISO C++ 标准委员会召集人超过 10 年）
- Andrei Alexandrescu
- Stephan Lavavej





- 1. ISO/IEC 14882:2017 — 信息技术 — 编程语言 — C++, 2017年12月。

  这是 C++ 语言和标准库的权威规范。这是任何高级程序员的必备参考。

- 2. B. Stroustrup. *C++ 程序设计语言*. Addison Wesley, 第4版, 2013年。

  这是关于 C++ 编程语言和标准库的经典著作，由该语言的创建者编写。这是初学 C++ 的最佳参考之一。

- 3. Standard C++ Foundation 网站。<http://www.isocpp.org>, 2014年。

  这是一个非营利组织的网站，其目的是支持 C++ 软件开发社区，并在所有编译器和平台上促进对现代标准 C++ 的理解和使用。这是关于 C++ 的绝佳信息来源。

- 4. B. Stroustrup 和 H. Sutter (编辑), C++ 核心准则, 2016年, http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines。

  本文档提供了编写优秀 C++ 代码的非常详细的准则集。

- 5. S. Meyers. *Effective Modern C++: 改进 C++11 和 C++14 使用的 42 种具体方法*. O'Reilly Media, 美国马萨诸塞州剑桥市, 2015年。

  本书涵盖了 42 个关于如何更好地利用 C++ 语言的主题列表。

- 6. S. Meyers. *Effective C++: 改进程序和设计的 50 种具体方法*. Addison Wesley, 美国加利福尼亚州门洛帕克, 1992年。

  本书涵盖了 50 个关于如何更好地利用 C++ 语言的主题列表。

- 7. S. Meyers. *More Effective C++: 改进程序和设计的 35 种新方法*. Addison Wesley, 美国加利福尼亚州门洛帕克, 1996年。

  本书涵盖了 35 个关于如何更好地利用 C++ 语言的主题列表。它在 Meyers 早期的“Effective C++”一书基础上编写。

- 8. S. Meyers. *Effective STL: 改进标准模板库使用的 50 种具体方法*. Addison Wesley, 2001年。

  本书涵盖了 50 个关于如何更好地利用标准模板库 (STL) 的主题列表，STL 是 C++ 标准库的重要组成部分。

- 9. N. M. Josuttis. *C++ 标准库：教程与参考*. Addison Wesley, 美国新泽西州上鞍河市, 第2版, 2012年。

  这是一本关于 C++ 标准库的非常全面的书籍。这可以说是标准库的最佳参考（C++ 标准本身除外）。

- 10. D. Vandevoorde 和 N. M. Josuttis. *C++ 模板：完整指南*. Addison Wesley, 2002年。

  这是一本关于 C++ 模板编程的非常全面的书籍。这可以说是 C++ 模板方面的最佳书籍之一。

- 11. A. Williams. *C++ 并发编程实战*. Manning Publications, 美国纽约州庇护岛, 2012年。

  这是一本关于 C++ 并发和多线程编程的相当全面的书籍。对于想要学习如何使用 C++ 编写多线程代码的人来说，这可以说是目前可获得的最佳书籍。

- 12. H. Sutter. *Exceptional C++: 47 个工程难题、编程问题与解决方案*. Addison Wesley, 1999年。

  本书涵盖的主题包括（但不限于）：适当的资源管理、异常安全、RAII 和良好的类设计。

- 13. H. Sutter. *More Exceptional C++: 40 个新的工程难题、编程问题与解决方案*. Addison Wesley, 2001年。

  本书涵盖的主题包括（但不限于）：异常安全、有效的面向对象编程以及 STL 的正确使用。

- 14. H. Sutter. *Exceptional C++ 风格：40 个新的工程难题、编程问题与解决方案*. Addison Wesley, 2004年。

  本书涵盖的主题包括（但不限于）：泛型编程、优化、资源管理以及如何编写模块化代码。

- 15. H. Sutter 和 A. Alexandrescu. *C++ 编码标准：101 条规则、准则和最佳实践*. Addison Wesley, 2004年。

  本书介绍了 101 条 C++ 最佳实践、惯用法和常见陷阱，以便读者能够成为更高效的 C++ 程序员。

- 16. A. Langer 和 K. Kreft. *标准 C++ IOStreams 和区域设置*. Addison Wesley, 2000年。

  本书详细介绍了 C++ I/O 流和区域设置。

- 17. V. A. Punathambekar. *如何解释复杂的 C/C++ 声明*. http://www.codeproject.com/Articles/7042/How-to-interpret-complex-C-C-declarations, 2004年。

  这是一份关于如何解释复杂 C/C++ 类型声明的详细教程。
  本教程解释了语言中如何解析类型声明，这对于所有程序员清晰理解至关重要。

## 其他 C++ 参考资料 I

- 1. S. B. Lippman, J. Lajoie 和 B. E. Moo. *C++ Primer*. Addison Wesley, 美国新泽西州上鞍河市, 第4版, 2005年。

- 2. A. Koenig 和 B. E. Moo. *C++ 加速学习：通过示例进行实用编程*. Addison Wesley, 美国新泽西州上鞍河市, 2000年。

- 3. B. Eckel. *C++ 编程思想——第1卷：标准 C++ 简介*. Prentice Hall, 第2版, 2000年。

- 4. B. Eckel 和 C. Allison. *C++ 编程思想——第2卷：实用编程*. Prentice Hall, 第1版, 2003年。

- 5. B. Stroustrup. *使用 C++ 编程：原理与实践*. Addison Wesley, 美国新泽西州上鞍河市, 2009年。由该语言的创建者编写的使用 C++ 进行编程的入门。

## 其他 C++ 参考资料 II

- 6. A. Alexandrescu. *现代 C++ 设计*. Addison Wesley, 美国新泽西州上鞍河市, 2001年。

- 7. D. Abrahams 和 A. Gurtovoy. *C++ 模板元编程：来自 Boost 及更远的概念、工具和技术*. Addison Wesley, 美国马萨诸塞州波士顿, 2004年。

- 8. D. D. Gennaro. *高级 C++ 元编程*. CreateSpace 独立出版平台, 2011年。

- 9. Boost 网站。`http://www.boost.org`, 2014年。Boost C++ 库的网站。

- 10. B. Karlsson. *超越 C++ 标准库：Boost 简介*. Addison Wesley, 美国新泽西州上鞍河市, 2005年。Boost 库（部分内容）简介。

- 11. B. Schaling. *Boost C++ 库*. XML Press, 第2版, 2014年。Boost 库简介。在线版本位于 http://theboostcplibraries.com。

- 12. M. Kilpelainen. *重载决解——选择函数*. *Overload*, 66:22–25, 2005年4月。可在线阅读，网址为 http://accu.org/index.php/journals/268。

- 1. Herb Sutter 的网站：http://herbsutter.com
- 2. Herb Sutter 的“每周大师”：http://www.gotw.ca/gotw/
- 3. Bjarne Stroustrup 的网站：http://www.stroustrup.com
- 4. ISO C++ 工作组网站：http://www.open-std.org/jtc1/sc22/wg21/
- 5. ISO C++ 标准委员会 GitHub 网站：https://github.com/cplusplusplus
- 6. C++ 常见问题解答：http://www.parashift.com/c++-faq/
- 7. 新闻组 comp.lang.c++.moderated：https://groups.google.com/forum/#!forum/comp.lang.c++.moderated
- 8. http://en.cppreference.com
- 9. http://www.cplusplus.com
- 10. Stack Overflow：http://stackoverflow.com
- 11. Cpp Reddit（C++ 讨论、文章和新闻）：https://www.reddit.com/r/cpp
- 12. Cplusplus Reddit（C++ 问题、答案和讨论）：https://www.reddit.com/r/cplusplus
- 13. ACCU Overload 期刊：http://accu.org/index.php/journals/c78/
- 14. C++ 资源：http://www.artima.com/cppsource

- 1. Scott Schurr。constexpr：简介，CppCon，美国华盛顿州贝尔维尤，2015年9月19–25日。可在线观看 https://youtu.be/fZjYCQ8dzTc。
- 2. Scott Schurr。constexpr：应用，CppCon，美国华盛顿州贝尔维尤，2015年9月19–25日。可在线观看 https://youtu.be/q0-9yiA0Qqc。

- 1. Google Code Jam
  https://code.google.com/codejam/

- 2. Topcoder
  https://www.topcoder.com/

- 3. IEEEXtreme 24 小时编程竞赛
  http://www.ieee.org/xtreme

- 4. ACM 国际大学生程序设计竞赛 (ICPC)
  http://icpcnews.com/

- 5. CodeChef
  https://www.codechef.com/

- 尽可能多地利用信息资源，学习尽可能多的 C++ 知识。
- 阅读书籍、文章和其他文档。
- 观看视频。
- 参加讲座和研讨会。
- 参加编程竞赛。

- 但最重要的是：

## 编写代码！

编写大量、大量、大量的代码！

- 真正学好一门编程语言的唯一方法是大量使用它（即，使用该语言编写大量代码）。

