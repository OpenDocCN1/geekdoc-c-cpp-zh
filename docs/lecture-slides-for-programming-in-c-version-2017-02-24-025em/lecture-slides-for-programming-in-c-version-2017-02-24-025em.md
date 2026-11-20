# C++ 编程课件 (2017-02-24 版) C++14 标准版





- 1. M. D. Adams, *多分辨率信号与几何处理：滤波器组、小波和细分* (版本 2013-09-26), 维多利亚大学, 维多利亚, 不列颠哥伦比亚省, 加拿大, 2013年9月, xxxviii + 538页, ISBN 978-1-55058-507-0 (印刷版), ISBN 978-1-55058-508-7 (PDF). 可从 谷歌图书, 谷歌Play图书, 维多利亚大学书店, 和作者网站 http://www.ece.uvic.ca/~mdadams/waveletbook 获取。

- 2. M. D. Adams, *多分辨率信号与几何处理讲义* (版本 2015-02-03), 维多利亚大学, 维多利亚, 不列颠哥伦比亚省, 加拿大, 2015年2月, xi + 587页幻灯片, ISBN 978-1-55058-535-3 (印刷版), ISBN 978-1-55058-536-0 (PDF). 可从 谷歌图书, 谷歌Play图书, 维多利亚大学书店, 和作者网站 http://www.ece.uvic.ca/~mdadams/waveletbook 获取。

- 3. M. D. Adams, *连续时间信号与系统* (*版本 2013-09-11*), 维多利亚大学, 维多利亚, 不列颠哥伦比亚省, 加拿大, 2013年9月, xxx + 308页, ISBN 978-1-55058-495-0 (印刷版), ISBN 978-1-55058-506-3 (PDF). 可从 谷歌图书, 谷歌Play图书, 维多利亚大学书店, 和作者网站 http://www.ece.uvic.ca/~mdadams/sigsysbook 获取。

- 4. M. D. Adams, *连续时间信号与系统讲义* (*版本 2013-09-11*), 维多利亚大学, 维多利亚, 不列颠哥伦比亚省, 加拿大, 2013年12月, 286页幻灯片, ISBN 978-1-55058-517-9 (印刷版), ISBN 978-1-55058-518-6 (PDF). 可从 谷歌图书, 谷歌Play图书, 维多利亚大学书店, 和作者网站 http://www.ece.uvic.ca/~mdadams/sigsysbook 获取。

- 5. M. D. Adams, 信号与系统讲义 (版本 2016-01-25), 维多利亚大学, 维多利亚, 不列颠哥伦比亚省, 加拿大, 2016年1月, xvi + 481页幻灯片, ISBN 978-1-55058-584-1 (印刷版), ISBN 978-1-55058-585-8 (PDF). 可从 谷歌图书, 谷歌Play图书, 维多利亚大学书店, 和作者网站 http://www.ece.uvic.ca/~mdadams/sigsysbook 获取。

# 第0部分

## 前言

- 本文档构成了一套关于C++编程语言的详细讲义，并与C++14标准保持同步。
- 涵盖了C++语言从入门到高级的许多方面。
- 还介绍了C++标准库的某些方面。
- 此外，还考虑了各种一般性编程相关主题。

## 致谢

作者谨感谢Robert Leahy审阅了这些讲义的多个草稿，并提供了许多有用的意见，使这些材料的质量得到了显著提高。

# 第1部分

## 软件

### 为什么软件很重要？

- 几乎所有电子设备都运行某些软件
- 汽车发动机控制系统、可植入式医疗设备、遥控器、办公设备（例如，复印机）、家电（例如，电视机、冰箱、洗衣机/烘干机、洗碗机、空调）、电动工具、玩具、手机、媒体播放器、计算机、打印机、复印机、磁盘驱动器、扫描仪、网络摄像头、MRI机器

### 为什么选择基于软件的解决方案？

- 在软件中实现功能比在硬件中实现更具成本效益
- 软件错误易于修复，向客户提供新的软件升级
- 硬件错误修复成本极高，客户寄回旧设备，制造商寄送替换设备
- 系统日益复杂，错误不可避免
- 允许稍后添加新功能
- 在硬件中仅实现绝对最小功能，其余部分在软件中实现

### 软件相关工作

- 软件工作远多于硬件工作
- 相对较小的硬件设计师团队生产类似iPhone的平台
- 成千上万的公司为平台开发应用程序
- 仅在绝对必要时（例如，出于性能原因）直接在硬件中实现

### 应该学习哪种语言？

- C, C++, Fortran, Java, MATLAB, C#, Objective C

- 编程语言流行度

- http://www.tiobe.com/ TIOBE软件编程社区指数 2011年1月 前四名：Java, C, C++, MATLAB（第23名）Fortran（第27名）

- 编程语言流行度归一化比较 http://www.langpop.com/ 前三种语言：C, Java, C++

- 国际标准

- 厂商中立

- 由Dennis Ritchie于20世纪70年代在AT&T贝尔实验室创建
- 国际标准 ISO/IEC 9899:2011（非正式地称为“C11”）
- 可在广泛的平台上使用，从微控制器到超级计算机；几乎没有没有C编译器的平台
- 过程式，提供能高效映射到机器指令的语言结构
- 不直接支持面向对象或泛型编程
- 应用领域：系统软件、设备驱动程序、嵌入式应用程序、应用软件
- 对C++的发展产生了重大影响
- 当某样东西在计算机行业中存在超过40年（比其创造者寿命更长）时，它一定是好的

- 由Bjarne Stroustrup在贝尔实验室创建
- 最初名为带类的C，1983年更名为C++
- 该语言的最新规范为ISO/IEC 14882:2014（非正式地称为“C++14”）
- 过程式
- 广义上说是C的超集
- 直接支持面向对象和泛型编程
- 保持C的效率
- 应用领域：系统软件、应用软件、设备驱动程序、嵌入式软件、高性能服务器和客户端应用程序、视频游戏等娱乐软件、Android应用程序的原生代码
- 对C#和Java的发展产生了重大影响

- 由James Gosling在20世纪90年代于Sun Microsystems（后被Oracle公司收购）开发
- 事实上的标准，但不是国际标准
- 通常比C和C++效率低
- 简化的内存管理（带垃圾回收）
- 直接支持面向对象编程
- 应用领域：Web应用程序、Android应用程序





- 专有语言，由 The MathWorks 开发
- 非通用编程语言
- 应用领域：数值计算
- 用于设计和模拟系统
- 不用于实现现实世界系统

- 由 John Backus 在 IBM 于 20 世纪 50 年代设计
- 国际标准 ISO/IEC 1539-1:2010（非正式称为“Fortran 2008”）
- 应用领域：科学和工程应用，以及天气和气候建模、有限元分析、计算流体力学、计算物理、计算化学等密集型超级计算任务

- 由 Microsoft 开发，团队由 Anders Hejlsberg 领导
- ECMA-334 和 ISO/IEC 23270:2006
- 最新的语言规范未由 ECMA 或 ISO/IEC 标准化
- 关于 Microsoft 专利的知识产权问题
- 面向对象

## Objective C

- 由 Stepstone 的 Tom Love 和 Brad Cox 开发（Stepstone 后来被 NeXT 收购，随后又被 Apple 收购）
- 主要用于 Apple Mac OS X 和 iOS
- C 的严格超集
- 没有描述 Objective C 的官方标准
- Apple 提供了关于 Objective-C 2.0 的权威手册

## Why Learn C++?

- 厂商中立
- 国际标准
- 通用目的
- 功能强大且高效
- 广义上讲，它将 C 作为子集包含在内；因此可以用一种语言的价格学习两种语言（C++ 和 C）
- 从 C++ 转到其他语言比较容易，但反向通常并非如此
- 许多其他流行语言受 C++ 启发

# Part 2

## C++

### Section 2.1

### History of C++

### Motivation

- 由 Bjarne Stroustrup 于 1979 年起在美国新泽西州默里希尔的贝尔实验室计算机科学研究中心开发
- 在英国剑桥大学剑桥计算机实验室进行的博士研究工作
- 研究分布式系统系统软件组织的替代方案
- 需要开发一个相对大型且详细的模拟器
- 论文：
  B. Stroustrup. *分布式计算机系统中的通信与控制*。
  剑桥大学，剑桥，英国，1979 年博士论文。
- 1979 年，完成博士学位后加入贝尔实验室
- 工作最初尝试分析 UNIX 内核，以确定它在多大程度上可以分布到由局域网连接的计算机网络上
- 需要一种方法来建模系统的模块结构以及模块之间的通信模式
- 没有合适的工具可用

### Objectives

- 在博士研究期间编写模拟器时经历了不愉快的经历；最初使用 Simula 编写模拟器；后来被迫为提高速度而用 BCPL 重写；比 C 更低级；BCPL 使用起来非常糟糕
- 这些经历促使人们形成了对优秀工具应具备属性的概念
- 适用于模拟器、操作系统和其他系统编程任务等项目的合适工具应当：
  - 支持有效的程序组织（如 Simula 中那样）（即，类、某种形式的类层次结构、某种形式的并发支持、基于类的类型系统强检查）
  - 生成运行速度快的程序（如使用 BCPL 时那样）
  - 能够轻松将单独可编译的单元组合成程序（如使用 BCPL 时那样）
  - 具有简单的链接约定，这对于将用 C、Algol68、Fortran、BCPL、汇编语言等编写的单元组合成单个程序至关重要
  - 允许高度可移植的实现（仅与操作系统有非常有限的关联）

- 1979 年 5 月，开始开发带类的 C
- 1979 年 10 月，Cpre 的初始版本，这是一种向 C 添加类 Simula 类的预处理器；预处理器接受的语言后来开始被称为带类的 C
- 1980 年 3 月，Cpre 支持一个实际项目和多个实验（在大约 16 个系统上使用）
- 1980 年 4 月，第一篇关于带类的 C 的内部贝尔实验室论文发表（后来于 1982 年 1 月在 ACM SIGPLAN Notices 上发表）

B. Stroustrup. 类：C 语言的抽象数据类型设施。
贝尔实验室计算机科学技术报告 CSTr-84，1980 年 4 月。

### 1980 年初始实现具有以下特性：

- 类
- 派生类
- 公共/私有访问控制
- 构造函数和析构函数
- 调用和返回函数（调用函数在每个成员函数每次调用前隐式调用；返回函数在每个成员函数每次返回后隐式调用；可用于同步）
- 友元类
- 函数参数的类型检查和转换

### 1981 年，添加了：

- 内联函数
- 默认参数
- 赋值运算符重载

### 1982 年 1 月，第一篇关于带类的 C 的外部论文发表

B. Stroustrup. 类：C 语言的抽象数据类型设施。
ACM SIGPLAN Notices, 17(1):42–51, 1982 年 1 月。

1983 年 2 月，发表了更详细的关于带类的 C 的论文

B. Stroustrup. 向 C 语言添加类：语言演进的一个练习。
软件：实践与经验，13(2):139–161, 1983 年 2 月。

- 带类的 C 证明非常成功；引起了相当大的兴趣
- 带类的 C 的第一个实际应用是网络模拟器

- 开始着手开发带类的 C 的清理和扩展后继版本，最初称为 C84，后来重命名为 C++
- 1982 年春季，开始为 C84 开发 Cfront 编译器前端；最初用带类的 C 编写，然后转录为 C84；传统的编译器前端对语言的语法和语义进行完整检查，构建输入的内部表示，分析和重新排列表示，最后为某些代码生成器生成输出；生成 C 代码作为输出；在没有 C84 编译器的机器上难以自举；Cfront 软件包含由编译 Cfront 得到的 C 代码的特殊“半处理”版本，该版本可以用本地 C 编译器编译，生成的可执行文件随后用于编译 Cfront

1983 年 12 月，C84（带类的 C）重命名为 C++；该名称在 1983 年 12 月准备的以下论文中使用

B. Stroustrup. C 中的数据抽象。*贝尔实验室技术期刊*，63(8):1701–1732, 1984 年 10 月。（C++ 名称由 Rick Mascitti 提出）

1983 年，添加了虚函数

注意：从带类的 C 到 C84 增加了：虚函数、函数名和运算符重载、引用、常量（`const`）、用户控制的自由存储内存控制、改进的类型检查

1984 年 1 月，第一本 C++ 手册

B. Stroustrup. C++ 参考手册。AT&T 贝尔实验室计算机科学技术报告第 108 号，1984 年 1 月。

1984 年 9 月，描述运算符重载的论文发表

B. Stroustrup. C++ 中的运算符重载。载于 IFIP WG2.4 系统实现语言：经验与评估会议论文集，1984 年 9 月。

- 1984 年，流 I/O 库首次实现，后来在以下文献中介绍：

B. Stroustrup. C++ 的可扩展 I/O 设施。载于 1985 年夏季 USENIX 会议论文集，第 57–70 页，1985 年 6 月。

- 1985 年 2 月，Cfront 发行版 E（首个外部发行版）；“E”代表“教育用”；面向大学提供
- 1985 年 10 月，Cfront 发行版 1.0（首个商业发行版）
- 1985 年 10 月，C++PL 第一版编写完成

B. Stroustrup. C++ 程序设计语言。Addison Wesley，1986 年。

（Cfront 发行版 1.0 对应本书中定义的语言）

- 1985 年 10 月，关于 C++ 的教程论文

B. Stroustrup. C++ 教程。载于 ACM 年度会议论文集：计算机领域的 80 年代中期视角，第 56–64 页，1985 年 10 月。

- 1986 年 6 月，Cfront 发行版 1.1；主要是错误修复版本
- 1986 年 8 月，首次阐述 C++ 旨在支持的一组技术（而非已实现和使用的功能）

B. Stroustrup. 什么是面向对象编程？载于第 14 届 Simula 用户协会会议论文集，瑞典斯德哥尔摩，1986 年 8 月。

- **1986 年 9 月** 第一届面向对象编程、系统、语言与应用（OOPSLA）会议（以 Smalltalk 为中心的面向对象热潮开始）
- **1986 年 11 月** 首个商业 Cfront PC 移植版（Cfront 1.1，Glockenspiel [位于爱尔兰]）
- **1987 年 2 月** Cfront 发行版 1.2；主要是错误修复，但也添加了：
  - 成员指针
  - 受保护成员
- **1987 年 11 月** 首个专门针对 C++ 的会议：
  USENIX C++ 会议（美国新墨西哥州圣达菲）
- **1987 年 12 月** 首个 GNU C++ 发行版（1.13）
- **1988 年 1 月** 首个 Oregon Software（又称 TauMetric）C++ 发行版
- **1988 年 6 月** 首个 Zortech C++ 发行版
- **1988 年 10 月** 首次在 USENIX C++ 会议（美国科罗拉多州丹佛）的论文中介绍了模板：



B. Stroustrup. C++ 参数化类型。载于 USENIX C++ 会议论文集，第 1–18 页，丹佛，科罗拉多州，美国，1988 年 10 月。

- 1988 年 10 月 首届 USENIX C++ 实现者研讨会（埃斯特斯公园，科罗拉多州，美国）

- 1989 年 1 月 首本 C++ 期刊“The C++ Report”（由 SIGS 出版社出版）开始发行

- 1989 年 6 月 Cfront 2.0 版主要清理；新增特性包括：
  - 多重继承
  - 类型安全链接
  - 更好的重载函数解析
  - 赋值和初始化的递归定义
  - 更好的用户自定义内存管理设施
  - 抽象类
  - 静态成员函数
  - const 成员函数
  - protected 成员函数（1.2 版首次提供）
  - 运算符 -> 的重载
  - 成员指针（1.2 版首次提供）

- 1989 年 Cfront 2.0 主要特性总结于
  B. Stroustrup. *C++ 的演变：1985–1989*。*USENIX 计算机系统*，2(3)，1989 年夏。

- 首次发表于
  B. Stroustrup. *C++ 的演变：1985–1987*。载于 *USENIX C++ 会议论文集*，第 1–22 页，圣达菲，新墨西哥州，美国，1987 年 11 月。

- 1989 年 11 月 关于异常的论文发表
  A. Koenig 和 B. Stroustrup. *C++ 异常处理*。载于 “C++ at Work” 会议论文集，1989 年 11 月。

- 随后由
  A. Koenig 和 B. Stroustrup. C++ 异常处理。载于 USENIX C++ 会议论文集，1990 年 4 月。

- 1989 年 12 月 ANSI X3J16 组织会议（华盛顿特区，美国）

- 1990 年 3 月 第一次 ANSI X3J16 技术会议（萨默塞特，新泽西州，美国）

- 1990 年 4 月 Cfront 2.1 版；错误修复版本，使 Cfront 大体与 ARM 保持一致

- 1990 年 5 月 带注释的参考手册（ARM）出版
  M. A. Ellis 和 B. Stroustrup. 带注释的 C++ 参考手册。Addison Wesley，1990 年 5 月。（构成 ANSI 标准化的基础）

- 1990 年 5 月 第一版 Borland C++ 发布

- 1990 年 7 月 模板被接受（西雅图，华盛顿州，美国）

- 1990 年 11 月 异常被接受（帕洛阿尔托，加利福尼亚州，美国）

- 1991 年 6 月 C++PL 第二版出版
  B. Stroustrup. *C++ 程序设计语言*。
  Addison Wesley，第二版，1991 年 6 月。

- 1991 年 6 月 第一次 ISO WG21 会议（隆德，瑞典）

- 1991 年 9 月 Cfront 3.0 版；添加了模板（如 ARM 中规定）

- 1991 年 10 月 预计 C++ 用户数 400,000

- 1992 年 2 月 第一版 DEC C++ 发布（包括模板和异常）

- 1992 年 3 月 运行时类型识别（RTTI）在以下文献中描述
  B. Stroustrup 和 D. Lenkov. *C++ 运行时类型识别*。
  *C++ 报告*，1992 年 3 月。
  （C++ 中的 RTTI 基于本文）

- 1992 年 3 月 第一版 Microsoft C++ 发布（不支持模板或异常）

- 1992 年 5 月 第一版 IBM C++ 发布（包括模板和异常）

- 1993 年 3 月 RTTI 被接受（波特兰，俄勒冈州，美国）

- 1993 年 7 月 命名空间被接受（慕尼黑，德国）

- 1993 年 在尝试添加异常支持失败后，放弃了对 Cfront 4.0 版的进一步工作

- 1994 年 8 月 ANSI/ISO 委员会草案登记

- 1994 年 8 月 标准模板库（STL）被接受（滑铁卢，安大略省，加拿大）；在以下文献中描述
  A. Stepanov 和 M. Lee. 标准模板库。技术报告 HPL-94-34 (R.1)，惠普实验室，1994 年 8 月。

- 1996 年 8 月 export 被接受（斯德哥尔摩，瑞典）

- 1997 年 C++PL 第三版出版
  B. Stroustrup. C++ 程序设计语言。Addison Wesley Longman，雷丁，马萨诸塞州，美国，第三版，1997 年。

- 1997 年 11 月 对完整标准的最终委员会投票（莫里斯敦，新泽西州，美国）

- 1998 年 7 月 Microsoft 发布 VC++ 6.0，这是第一个提供近乎完整 ISO C++ 集合的 Microsoft 编译器

- 1998 年 9 月 ISO/IEC 14882:1998（非正式称为 C++98）出版 ISO/IEC 14882:1998 — 编程语言 — C++，1998 年 9 月。

- 1998 年 Beman Dawes 启动 Boost（提供经过同行评审的可移植 C++ 源代码库）

- 2000 年 2 月 C++PL 特别版出版
  B. Stroustrup. *C++ 程序设计语言*。Addison Wesley，雷丁，马萨诸塞州，美国，特别版，2000 年 2 月。

- 2001 年 4 月 通过动议，请求新工作项：关于库的技术报告（哥本哈根，丹麦）；后来成为 ISO/IEC TR 19768:2007

- 2003 年 10 月 ISO/IEC 14882:2003（非正式称为 C++03）出版；本质上是错误修复版本；从程序员角度看，语言没有变化

> ISO/IEC 14882:2003 — 编程语言 — C++，2003 年 10 月。

- 2003 年 C++0x（现称为 C++11）工作开始

- 2004 年 10 月 预计 C++ 用户数 3,270,000

- 2005 年 4 月 对 C++0x 特性的首次投票（利勒哈默尔，挪威）

- 2005 年 auto、static_assert 和右值引用原则上被接受

- 2006 年 4 月 对 C++0x 特性的首次全体委员会（正式）投票（柏林，德国）

- 2006 年 9 月 性能技术报告（TR 18015）出版：
  ISO/IEC TR 18015:2006 — 信息技术 —
  编程语言、其环境和系统
  软件接口 — C++ 性能
  技术报告，2006 年 9 月。

  该工作源于早先关于为嵌入式系统标准化 C++ 子集的提案，该子集称为 Embedded C++（或简称 EC++）；EC++ 出于性能考虑而产生

- 2006 年 4 月 决定将特殊数学函数移至单独的 ISO 标准（柏林，德国）；被认为对大多数程序员来说过于专业

- 2007 年 11 月 ISO/IEC TR 19768:2007（非正式称为 C++TR1）出版；
  ISO/IEC TR 19768:2007 — 信息技术 —
  编程语言 — C++ 库扩展
  技术报告，2007 年 11 月。规定了一系列库扩展，供日后在 C++ 中采纳时考虑

- 2009 年 另一本特别值得注意的 C++ 图书出版
  B. Stroustrup. *使用 C++ 进行编程：原理与实践*。Addison Wesley，上鞍河，新泽西州，美国，2009 年。

- 2011 年 8 月 ISO/IEC 14882:2011（非正式称为 C++11）批准
  ISO/IEC 14882:2011 — 信息技术 — 编程语言 — C++，2011 年 9 月。

- 2013 年 C++PL 第四版出版
  B. Stroustrup. *C++ 程序设计语言*。Addison Wesley，第四版，2013 年。

- 2014 年 ISO/IEC 14882:2014（非正式称为 C++14）批准
  ISO/IEC 14882:2014 — 信息技术 — 编程语言 — C++，2014 年。

- 使用 C 作为起点的原因：
  - 灵活性（可用于大多数应用领域）
  - 效率
  - 可用性（大多数平台均有 C 编译器可用）
  - 可移植性（源代码在不同平台之间相对可移植）

- C++（除 C 之外）的主要思想来源是 Simula、Algol68、BCPL、Ada、Clu、ML；特别是：
  - Simula 提供了类
  - Algol68 提供了运算符重载、引用以及在块中任意位置声明变量的能力
  - BCPL 提供了 // 注释
  - 异常受 ML 影响
  - 模板受 Ada 中的泛型和 Clu 中的参数化模块影响

## C++ 用户人口

| 时间 | 预计用户数 |
| :--- | :--- |
| 1979 年 10 月 | 1 |
| 1980 年 10 月 | 16 |
| 1981 年 10 月 | 38 |
| 1982 年 10 月 | 85 |
| 1983 年 10 月 | ??+2（无 Cpre 计数） |
| 1984 年 10 月 | ??+50（无 Cpre 计数） |
| 1985 年 10 月 | 500 |
| 1986 年 10 月 | 2,000 |
| 1987 年 10 月 | 4,000 |
| 1988 年 10 月 | 15,000 |
| 1989 年 10 月 | 50,000 |
| 1990 年 10 月 | 150,000 |
| 1991 年 10 月 | 400,000 |
| 2004 年 10 月 | 超过 3,270,000 |

- 上述数字为保守估计
- 1979 年至 1991 年：C++ 用户数量大约每 7.5 个月翻一番
- 此后保持稳定增长

- C++ 是一种非常成功的编程语言
- 并非运气，也不仅仅是因为基于 C
- 高效，提供对硬件的低级访问，同时也支持抽象
- 非专有：1989 年，语言的所有权从 AT&T 转移给标准机构（首先是 ANSI，后来是 ISO）
- 多范式语言，支持过程式、面向对象、泛型和函数式（例如 lambda 函数）编程
- 不强制特定的编程风格
- 相当可移植
- 持续演进，融合新思想（例如模板、异常、STL）
- 稳定：与早期语言版本高度兼容
- 非常倾向于提供通用设施，而非更多面向特定应用的设施





## 应用领域

- 银行和金融（资金转账、金融建模、柜员机）
- 经典系统编程（编译器、操作系统、设备驱动程序、网络层、编辑器、数据库系统）
- 小型企业应用（库存系统）
- 桌面出版（文档查看器/编辑器、图像编辑）
- 嵌入式系统（相机、手机、飞机、医疗系统、家电）
- 娱乐（游戏）
- GUI
- 硬件设计与验证
- 科学与数值计算（物理学、工程学、仿真、数据分析、几何处理）
- 服务器（Web 服务器、计费系统）
- 电信系统（电话、网络、监控、计费、运营系统）

#### 第 2.1.1 节

## 参考文献

- B. Stroustrup. *C++ 的历史：1979–1991*.
  在 *ACM 编程语言历史会议论文集* 中，第 271–298 页，1993 年 3 月

- B. Stroustrup. *C++ 的设计与演化*.
  Addison Wesley, 1994 年 3 月.

- B. Stroustrup. *在现实世界中及为现实世界演进语言：C++ 1991–2006*.
  在 *ACM SIGPLAN 编程语言历史会议论文集* 中，第 4–1–4–59 页，2007 年.

- Cfront 软件可从计算机历史博物馆的软件保护小组获得 http://www.softwarepreservation.org.
  （参见 http://www.softwarepreservation.org/projects/c_plus_plus/cfront）.

- ISO JTC1/SC22/WG21 网站. http://www.open-std.org/jtc1/sc22/wg21/.

- ISO/IEC 14882:1998 — 编程语言 — C++, 1998 年 9 月.
- ISO/IEC 14882:2003 — 编程语言 — C++, 2003 年 10 月.
- ISO/IEC TR 18015:2006 — 信息技术 — 编程语言、其环境和系统软件接口 — C++ 性能技术报告, 2006 年 9 月.
- ISO/IEC TR 19768:2007 — 信息技术 — 编程语言 — C++ 库扩展技术报告, 2007 年 11 月.
- ISO/IEC 14882:2011 — 信息技术 — 编程语言 — C++, 2011 年 9 月.
- ISO/IEC 14882:2014 — 信息技术 — 编程语言 — C++, 2014 年.
- ISO JTC1/SC22/WG21 网站. http://www.open-std.org/jtc1/sc22/wg21/.

### 第 2.2 节

## 入门

```
#include <iostream>

int main()
{
    std::cout << "Hello, world!\n";
}
```

- 程序打印消息“Hello, world!”然后退出
- C++ 程序执行的起点是名为 main 的函数；每个 C++ 程序都必须定义名为 main 的函数
- #include 预处理指令用于包含文件的完整内容
- iostream 标准头文件定义了与 I/O 相关的各种类型和变量
- std::cout 是标准输出流（默认为用户的终端）
- 运算符 << 用于输出

## 软件构建过程

![](img/c86dde5803a22b036ed54d757bc4f205_61_0.png)

- 从 C++ 源代码文件（.cpp, .hpp）开始
- 编译：将源代码转换为目标代码
- 目标代码存储在目标文件（.o）中
- 链接：合并一个或多个目标文件（以及可能的一些库）的内容以生成可执行程序
- 然后可以直接运行可执行程序

- g++ 命令同时提供编译和链接功能
- 命令行用法：
  g++ [options] input_file ...
- 支持许多命令行选项
- 下一张幻灯片列出了一些特别有用的命令行选项
- 将 C++ 源文件 file.cpp 编译为目标代码文件 file.o：
  g++ -c file.cpp
- 将目标文件 file_1.o, file_2.o, ... 链接以生成可执行文件 executable：
  g++ -o executable file_1.o file_2.o ...
- 网站：
  http://www.gnu.org/software/gcc
- GCC 中的 C++ 标准支持：
  https://gcc.gnu.org/projects/cxx-status.html

| 选项 | 描述 |
| :--- | :--- |
| `-c` | 仅编译（即，不链接） |
| `-o file` | 使用文件 *file* 作为输出 |
| `-g` | 包含调试信息 |
| `-On` | 将优化级别设置为 *n*（0 几乎无；3 完全） |
| `-std=c++14` | 符合 C++14 标准 |
| `-pthread` | 启用并发支持（通过 pthreads 库） |
| `-Idir` | 指定额外目录 *dir* 以搜索包含文件 |
| `-Ldir` | 指定额外目录 *dir* 以搜索库 |
| `-llib` | 与库 *lib* 链接 |
| `-pedantic-errors` | 严格强制执行标准合规性 |
| `-Wall` | 启用大多数警告消息 |
| `-Wextra` | 启用 `-Wall` 未启用的一些额外警告消息 |
| `-Wpedantic` | 警告偏离严格标准合规性的情况 |
| `-Werror` | 将所有警告视为错误 |

- clang++ 命令同时提供编译和链接功能
- 命令行用法：
  clang++ [options] input_file ...
- 支持许多命令行选项
- 命令行界面与 GCC g++ 命令的界面在很大程度上兼容
- 网站：
  http://clang.llvm.org
- Clang 中的 C++ 标准支持：
  http://clang.llvm.org/cxx_status.html

## 手动构建 hello 程序

- 构建 `hello` 程序有多种方式
- 分别编译每个源文件通常有利
- 可以按如下方式编译和链接：
  1. 将源代码文件 `hello.cpp` 编译为目标文件 `hello.o`：
     `g++ -c hello.cpp`
  2. 将目标文件 `hello.o` 链接为可执行程序 `hello`：
     `g++ -o hello hello.o`
- 一般来说，手动构建程序非常繁琐，尤其是当程序由多个源文件组成且需要指定其他编译器选项时
- 在实践中，我们使用工具来自动化构建过程（例如，CMake 和 Make）

### 第 2.3 节

## C++ 基础

## C++ 编程语言

- 由贝尔实验室的 Bjarne Stroustrup 创建
- 最初称为带类的 C；1983 年更名为 C++
- 语言的最新规范为 ISO/IEC 14882:2014（非正式称为“C++14”）
- 下一版标准预计于 2017 年发布
- 过程式
- 广义上说是 C 的超集
- 直接支持面向对象和泛型编程
- 保持 C 的效率
- 应用领域：系统软件、应用软件、设备驱动程序、嵌入式软件、高性能服务器和客户端应用程序、视频游戏等娱乐软件、Android 应用程序的原生代码
- 大大影响了 C# 和 Java 的发展

- 提供两种注释样式
- 注释以 // 开头并持续到行尾
- 注释以 /* 开头并持续到第一个 */

```
// This is an example of a comment.
/* This is another example of a comment. */
/* This is an example of a comment that spans
multiple lines. */
```

- /*...*/ 样式的注释 *不允许嵌套*

```
/*
/* This sentence is part of a comment. */
This sentence is **not** part of any comment **and**
will probably cause a compile error.
*/
```

## 标识符

- 标识符用于命名实体，例如：类型、对象（即变量）和函数

- 有效标识符是由一个或多个字母、数字和下划线字符组成的序列，且不以数字开头

- 以下划线开头（在许多情况下）或包含双下划线的标识符保留供 C++ 实现使用，应避免使用

- 有效标识符示例：

- event_counter
- eventCounter
- sqrt_2
- f_o_o_b_a_r_4_2

- 标识符区分大小写（例如，counter 和 cOuNtEr 是不同的标识符）
- 标识符不能是任何保留关键字（参见下一张幻灯片）
- 标识符的作用域是标识符有效的上下文（例如，块、函数、全局）

## 保留关键字

| alignas | default | noexcept | this |
| :--- | :--- | :--- | :--- |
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
| decltype | new | | template |

*注意：上下文相关*





#### 第 2.3.1 节
## 对象、类型和值

## 基本类型

- 布尔类型：**bool**
- 字符类型：
  - **char**（可能是有符号或无符号）
  - **signed char**
  - **unsigned char**
  - **char16_t**
  - **char32_t**
  - **wchar_t**
- **char** 是与 **signed char** 和 **unsigned char** 不同的类型
- 标准有符号整数类型：
  - **signed char**
  - **signed short int**
  - **signed int**
  - **signed long int**
  - **signed long long int**
- 标准无符号整数类型：
  - **unsigned char**
  - **unsigned short int**
  - **unsigned int**
  - **unsigned long int**
  - **unsigned long long int**
- 在（非字符）整数类型名称中，可省略 "int"（例如，"unsigned" 等价于 "unsigned int"，"signed" 等价于 "signed int"）
- 在有符号整数类型名称中，可省略 "signed"（signed char 除外）（例如，"int" 等价于 "signed int"）
- 布尔类型、字符类型以及（有符号和无符号）整数类型统称为整型类型
- 整型类型必须使用二进制位值表示法；允许使用补码、反码和原码表示法
- 浮点类型：
  - float
  - double
  - long double
- void（即不完整/无值）类型：void
- 空指针类型：std::nullptr_t（定义在头文件 cstddef 中）

## 字面量

- 字面量（又称字面常量）是按其预期解释方式原样写出的值
- 字面量示例：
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
- 字符字面量由可选前缀后跟单引号括起来的一个或多个字符组成
- 字符字面量的类型由前缀（或无前缀）确定，如下所示：

| 前缀 | 字面量 | 类型 |
|---|---|---|
| 无 | 普通 | 通常为 `char`（特殊情况下为 `int`） |
| u8 [自 C++17 起] | UTF-8 | `char` |
| u | UCS-2 | `char16_t` |
| U | UCS-4 | `char32_t` |
| L | 宽字符 | `wchar_t` |

- 特殊字符可通过转义序列表示：

| 字符 | 转义序列 |
|---|---|
| 换行 (LF) | `\n` |
| 水平制表符 (HT) | `\t` |
| 垂直制表符 (VT) | `\v` |
| 退格 (BS) | `\b` |
| 回车 (CR) | `\r` |
| 换页 (FF) | `\f` |
| 警报 (BEL) | `\a` |
| 反斜杠 (\) | `\` |
| 问号 (?) | `\?` |
| 单引号 (') | `\'` |
| 双引号 (") | `"` |
| 八进制数 ooo | `\ooo` |
| 十六进制数 hhh | `\xhhh` |

- 字符字面量示例：

```
'a' '1' '!' '\n' u'a' U'a' L'a' u8'a'
```

- 十进制数字字符在值上保证是连续的（例如，'1' 必须等于 '0' + 1）
- 对于普通字符字面量，字母字符在值上*不*保证是连续的（例如，'b' 不一定等于 'a' + 1）

- 字符串字面量由可选前缀后跟双引号括起来的零个或多个字符组成
- 字符串字面量具有字符数组类型
- 字符串字面量的类型由前缀（或无前缀）确定，如下所示：

| 前缀 | 字面量 | 类型 |
|---|---|---|
| 无 | 窄字符 | `const char[]` |
| u8 | UTF-8 | `const char[]` |
| u | UTF-16 | `const char16_t[]` |
| U | UTF-32 | `const char32_t[]` |
| L | 宽字符 | `const wchar_t[]` |

- 字符串字面量示例：
  - "Hello, World!\n"
  - "123"
  - "ABCDEFG"
- 相邻字符串字面量会被连接（例如，"Hel" "lo" 等价于 "Hello"）
- 字符串字面量隐式以空字符终止（即 '\0'）
- 例如，"Hi" 表示 'H' 后跟 'i' 后跟 '\0'

- 可以用十进制、二进制、十六进制和八进制指定
- 进制由前缀（或无前缀）指示，如下所示：

| 前缀 | 进制 |
|---|---|
| 无 | 十进制 |
| 以 0 开头 | 八进制 |
| 0b 或 0B | 二进制 |
| 0x 或 0X | 十六进制 |

- 可以指定各种后缀来控制字面量的类型：
  - u 或 U
  - l 或 L
  - u 或 U 与 l 或 L 同时使用
  - ll 或 LL
  - u 或 U 与 ll 或 LL 同时使用
- 可以使用单引号作为数字分隔符（例如，1'000'000）
- 整数字面量示例：

```
42
1'000'000'000'000ULL
0xdeadU
```

- 整数字面量始终为非负数；例如，-1 是对整数字面量 1 应用取负运算的结果

## 整数字面量（续）

| 后缀 | 十进制字面量 | 非十进制字面量 |
|---|---|---|
| 无 | int<br>long int<br>long long int | int<br>unsigned int<br>long int<br>unsigned long int<br>long long int<br>unsigned long long int |
| u 或 U | unsigned int<br>unsigned long int<br>unsigned long long int | unsigned int<br>unsigned long int<br>unsigned long long int |
| l 或 L | long int<br>long long int | long int<br>unsigned long int<br>long long int<br>unsigned long long int |
| u 或 U<br>和 l 或 L 同时使用 | unsigned long int<br>unsigned long long int | unsigned long int<br>unsigned long long int |
| ll 或 LL | long long int | long long int<br>unsigned long long int |
| u 或 U<br>和 ll 或 LL 同时使用 | unsigned long long int | unsigned long long int |

- 字面量的类型由后缀（或无后缀）指示，如下所示：

| 后缀 | 类型 |
| :--- | :--- |
| 无 | double |
| f 或 F | float |
| l 或 L | long double |

- double 字面量示例：
  - 1.414
  - 1.25e-8

- float 字面量示例：
  - 1.414f
  - 1.25e-8f

- long double 字面量示例：
  - 1.5L
  - 1.25e-20L

- 浮点字面量始终为非负数；例如，-1.0 是对字面量 1.0 应用取负运算符的结果

- 布尔字面量：

true

false

- 指针字面量：

nullptr

## 声明和定义

- 声明为类型、对象（即变量）或函数引入标识符（不一定提供有关标识符的完整信息）
- 对于对象，指定对象的类型
- 对于函数，指定参数的数量、每个参数的类型以及返回值的类型（如果未自动推断）
- 每个标识符在使用（即引用）之前必须先声明
- 定义提供有关标识符的完整信息，并导致与标识符关联的实体（如果有）被创建
- 对于类型，提供类型的完整详细信息
- 对于对象，导致为对象分配存储并创建对象
- 对于函数，提供函数体的代码
- 对于对象，在大多数（但不是全部）上下文中，声明对象也会定义它
- 可以多次声明标识符，但只能定义一次
- 上述术语经常被滥用，“声明”和“定义”常被混用

## 声明和定义示例

```cpp
int count; // declare and define count
extern double alpha; // (only) declare alpha
```

```cpp
void func() { // declare and define func
    int n; // declare and define n
    double x = 1.0; // declare and define x
    // ...
}
```

```cpp
bool isOdd(int); // declare isOdd
bool isOdd(int x); // declare isOdd (x ignored)
```

```cpp
bool isOdd(int x) { // declare and define isOdd
    return x % 2;
}
```

```cpp
struct Thing; // declare Thing
```

```cpp
struct Vector2 { // declare and define Vector2
    double x;
    double y;
};
```

- 变量声明（又称对象声明）引入命名对象的标识符并指定对象的类型
- 变量定义（又称对象定义）提供变量声明中包含的所有信息，并导致对象被创建（例如，为对象分配存储）
- 示例：

```cpp
int count;
// declare and define count
double alpha;
// declare and define alpha
extern double gamma;
// declare (but do not define) gamma
```





数组是一种或多个相同类型对象的集合，这些对象在内存中连续存储

数组中的每个元素由（唯一）整数索引标识，索引从零开始

数组用 [] 表示

示例：

```cpp
double x[10]; // array of 10 doubles
int data[512][512]; // 512 by 512 array of ints
```

数组元素通过下标运算符 [] 访问

示例：

```cpp
int x[10];
// elements of arrays are x[0], x[1], ..., x[9]
```

在 C++ 中很少需要使用数组

请改用 std::array 或 std::vector 类型（因为与数组相比，它们有许多实际优势）

稍后将重新介绍 std::array 和 std::vector 类型

## 数组示例

- 代码：

```cpp
int a[4] = {1, 2, 3, 4};
```

- 假设（针对某个完全虚构的 C++ 语言实现）：

  - sizeof(int) 为 4

  - 数组 a 从地址 1000 开始

- 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 1 | a[0] |
| 1004 | 2 | a[1] |
| 1008 | 3 | a[2] |
| 1012 | 4 | a[3] |

- 指针是一种对象，其值是存储另一个对象的内存地址

- 指向类型 T 对象的指针表示为 T*

- 空指针是特殊的指针值，不指向任何有效内存位置

- 空指针值由 nullptr 关键字提供

- 访问指针所指向的对象称为解引用

- 解引用指针通过间接运算符（即“*”）执行

- 如果 p 是指针，则 *p 是指针所指向的对象

- 如果 x 是类型 T 的对象，则 &x 是对象的地址（其类型为 T*）

- 示例：

```cpp
char c;
char* cp = nullptr; // cp is pointer to char
char* cp2 = &c; // cp2 is pointer to char
```

- 代码：

```cpp
int i = 42;
int* p = &i;
assert (*p == 42);
```

- 假设（针对某个完全虚构的 C++ 语言实现）：

  - sizeof(int) 为 4

  - sizeof(int*) 为 4

  - &i 是 ((int*) 1000)

  - &p 是 ((int*) 1004)

- 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 42 | i |
| 1004 | 1000 | p |

- 引用是已存在对象的别名（即昵称）

- 两种引用：

  - 左值引用

  - 右值引用

- 指向类型 T 对象的左值引用表示为 T&

- 指向类型 T 对象的右值引用表示为 T&&

- 初始化引用称为引用绑定

- 左值引用和右值引用在绑定属性上有所不同（即引用可以绑定到什么样的对象）

- 在大多数情况下，通常需要左值引用

- 右值引用用于移动构造函数和移动赋值运算符的上下文中（稍后讨论）

- 示例：

```cpp
int x;
int& y = x; // y is lvalue reference to int
int&& tmp = 3; // tmp is rvalue reference to int
```

- 代码：

```cpp
int i = 42;
int& j = i;
assert(j == 42);
```

- 假设（针对某个完全虚构的 C++ 语言实现）：

  - sizeof(int) 为 4

  - &i 是 ((int*)1000)

- 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 42 | i, j |

假设：sizeof(int) 为 4，sizeof(int*) 为 4

```cpp
int i = 0;
int j = 1;
int k = 2;
```

| 地址 | 值 | 符号 |
|---|---|---|
| 100 | 0 | i |
| 104 | 1 | j |
| 108 | 2 | k |

i = 3; 与 j = 3; 有何不同？

```cpp
int i = 0;
int& j = i;
int k = 1;
```

| 地址 | 值 | 符号 |
|---|---|---|
| 100 | 0 | i, j |
| 104 | 1 | k |

i = 3; 与 j = 3; 有何不同？

```cpp
int i = 0;
int* j = &i;
```

| 地址 | 值 | 符号 |
|---|---|---|
| 100 | 0 | i |
| 104 | 100 | j |

i = 3; 与 *j = 3; 有何不同？

## 引用与指针的对比

- 引用和指针相似之处在于两者都可用于引用其他实体（例如对象或函数）

- 引用与指针之间的两个关键区别：

  - 引用必须指向某个对象，而指针可以具有空值（`nullptr`）

  - 引用不能重新绑定，而指针可以更改为指向不同的实体

- 引用的语法比指针更简洁，因为指针在每次使用时都必须解引用（解引用操作往往会使代码变得杂乱）

- 使用指针通常意味着需要进行内存管理（即内存分配、释放等），如果处理不当，内存管理可能会引入多种错误

- 在编写代码时，常常需要决定使用指针还是引用

- 通常建议优先使用引用而非指针，除非有充分理由不这样做，例如：

  - 必须能够处理引用空对象的情况

  - 必须能够更改所引用的实体

- 枚举类型提供了一种描述值范围的方法，这些值由名为枚举常量的命名常量表示

- 枚举类型的对象可以取任何一个枚举常量作为其值

- 枚举常量的值由某种整型表示

- 枚举常量可以被赋予特定值（该值可能为负数）

- 如果未为枚举常量赋予特定值，则如果它是枚举中的第一个枚举常量，其值默认为零；否则其值为前一个枚举常量的值加一

- 示例：

```cpp
enum Suit {
  Clubs, Diamonds, Hearts, Spades
};
    
Suit suit = Clubs;
```

- 示例：

```cpp
enum Suit {
  Clubs = 1, Diamonds = 2, Hearts = 4, Spades = 8
};
```

## 作用域枚举

- 作用域枚举与非作用域枚举类似，但有以下区别：

  - 所有枚举常量都放在枚举本身的作用域中

  - 用于存储枚举常量值的整型可以显式指定

  - 涉及作用域枚举的转换更严格（即更类型安全）

- 在 enum 关键字后添加 class 或 struct 可使枚举成为作用域枚举

- 作用域解析运算符（即“::”）用于访问枚举常量

- 可能应该优先使用作用域枚举而非非作用域枚举

- 示例：

```cpp
enum struct Season {
    spring, summer, fall, winter
};

enum struct Suit : unsigned char {
    clubs, diamonds, hearts, spades
};

Season season = Season::summer;
Suit suit = Suit::spades;
```

- typedef 关键字用于为现有类型创建别名

- 示例：

```cpp
typedef long long BigInt;
BigInt i; // i has type long long
typedef char* CharPtr;
CharPtr p; // p has type char*
```

## 使用 using 语句的类型别名

- using 语句可用于为现有类型创建别名

- 可能更倾向于使用 using 语句而非 typedef

- 示例：

```cpp
using BigInt = long long;
BigInt i; // i has type long long

using CharPtr = char*;
CharPtr p; // p has type char*
```

- 翻译单元：C++ 中的基本编译单位（即单个源代码文件及其直接和间接包含的所有头文件）

- extern 关键字用于在单独的翻译单元中声明对象/函数

- 示例：

```cpp
extern int evil_global_variable;
// declaration only
// actual definition in another file
```

const 限定符指定对象的值是常量（即不能更改）

应用于对象本身的限定符称为顶层限定符

以下定义了值为 42 且不可修改的 int 类型 x：
`const int x = 42;`

示例：

```cpp
const int x = 42;
x = 13; // ERROR: x is const
const int& x1 = x; // OK
const int* p1 = &x; // OK
int& x2 = x; // ERROR: x const, x2 not const
int* p2 = &x; // ERROR: x const, *p2 not const
```

示例：

```cpp
int x = 0;
const int& y = x;
x = 42; // OK
// y also changed to 42 since y refers to x
// y cannot be used to change x, however
// i.e., the following would cause compile error:
// y = 24; // ERROR: y is const
```

## 示例：const 限定符与非指针/非引用类型

```
with types that are not pointer or reference types, const
  can only be applied to object itself (i.e., top level)
object itself may be const or non-const

int i = 0; // non-const int object
const int ci = 0; // const int object

i = 42; // OK: can modify non-const object
ci = 42; // ERROR: cannot modify const object

i = ci; // OK: can modify non-const object
ci = i; // ERROR: cannot modify const object
```



- 每个指针都与两个对象相关联：指针本身和被指对象（即指针所指向的对象）
- const 限定符可以应用于指针（即顶层限定符）和被指对象中的每一个

```cpp
int i = 42; // pointee
// p is pointer to int i
// for example:
// int* p = &i;
// const int* p = &i;
// int* const p = &i;
// const int* const p = &i;
```

![](img/c86dde5803a22b036ed54d757bc4f205_100_0.png)

```cpp
// with pointer types, const can be applied to each of:
//   pointer and pointee
//   pointer itself may be const or non-const (top-level)
//   pointee may be const or non-const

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

- 引用是指代对象（即被引用对象）的名称
- 原则上，**const** 限定符可以应用于引用本身（即顶层限定符）或被引用对象
- 由于引用不能重新绑定，引用本身实际上始终是常量
- 出于这个原因，为引用类型显式应用顶层 **const** 限定符没有意义，且语言不允许这样做
- **const** 限定符只能应用于被引用对象

## 示例：const 限定符与引用类型

```cpp
// with reference types, const can only be applied to referee
// reference itself cannot be rebound (i.e., is constant)
// referee may be const or non-const

int i = 0; const int ci = 0;
int i1 = 0; const int ci1 = 0;

// reference to non-const int
int& ri = i;
ri = ci; // OK: can modify non-const referee
int& ri = i1; // ERROR: cannot redefine/rebind reference

// reference to const int
const int& rci = ci;
rci = i; // ERROR: cannot modify const referee
const int& rci = ci1;
   // ERROR: cannot redefine/rebind reference

// ERROR: reference itself cannot be const qualified
int& const cri = i; // ERROR: invalid const qualifier

// ERROR: reference itself cannot be const qualified
const int& const crci = ci; // ERROR: invalid const qualifier
// also: int const& const crci = ci; // ERROR

const int& r1 = ci; // OK: adds const to referee
int& r2 = ci; // ERROR: discards const from referee
```

- volatile 限定符用于指示对象可能会由于程序*外部*的代理（例如，内存映射设备、信号处理程序）而发生变化

- 编译器无法优化掉对 **volatile** 对象的读写操作（例如，在没有中间写入的情况下重复读取无法被优化掉）

- **volatile** 限定符通常在对象以下情况时使用：

- 对应内存映射设备的寄存器

- 可能会被信号处理程序修改（即类型为 **volatile** `std::sig_atomic_t` 的对象）

- 示例：

```cpp
volatile int x;
volatile unsigned char* deviceStatus;
```

## auto 关键字

- 在各种上下文中，auto 关键字可用作类型的占位符

- 在此类上下文中，意味着编译器必须推导类型

- 示例：

```cpp
auto i = 3; // i has type int
auto j = i; // j has type int
auto& k = i; // k has type int&
const auto& n = i; // n has type const int&
auto x = 3.14; // x has type double
```

- 在泛型编程（后面将介绍）中非常有用，当时机类型不总是容易确定

- 可能节省输入长类型名称的麻烦

- 可以使代码更易读（如果使用得当）

- 如果过度使用，可能导致错误（有时非常微妙）和难以阅读的代码

#### 第 2.3.2 节

### 运算符与表达式

### 算术运算符

| 运算符名称 | 语法 |
| --- | --- |
| 加法 | a + b |
| 减法 | a - b |
| 一元加 | +a |
| 一元减 | -a |
| 乘法 | a * b |
| 除法 | a / b |
| 取模（即余数） | a % b |
| 前递增 | ++a |
| 后递增 | a++ |
| 前递减 | --a |
| 后递减 | a-- |

### 位运算符

| 运算符名称 | 语法 |
| --- | --- |
| 按位非 | ~a |
| 按位与 | a & b |
| 按位或 | `a | b` |
| 按位异或 | a ^ b |
| 算术左移 | a << b |
| 算术右移 | a >> b |

### 赋值运算符与复合赋值运算符

| 运算符名称 | 语法 |
| --- | --- |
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
| 等于 | a == b |
| 不等于 | a != b |
| 大于 | a > b |
| 小于 | a < b |
| 大于或等于 | a >= b |
| 小于或等于 | a <= b |
| 逻辑非 | !a |
| 逻辑与 | a && b |
| 逻辑或 | a || b |

### 成员与指针运算符

| 运算符名称 | 语法 |
| --- | --- |
| 数组下标 | a [b] |
| 间接寻址 | *a |
| 取地址 | &a |
| 成员选择 | a . b |
| 成员选择 | a -> b |
| 成员选择 | a . * b |
| 成员选择 | a -> * b |

### 其他运算符

| 运算符名称 | 语法 |
| --- | --- |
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
| --- | --- |
| 类型 ID | `typeid(a)` |
| 类型转换 | `(T) a` |
| const 转换 | `const_cast<T>(a)` |
| static 转换 | `static_cast<T>(a)` |
| dynamic 转换 | `dynamic_cast<T>(a)` |
| reinterpret 转换 | `reinterpret_cast<T>(a)` |
| 抛出 | `throw a` |
| noexcept | `noexcept(e)` |

### 运算符优先级

| 优先级 | 运算符 | 名称 | 结合性 |
| --- | --- | --- | --- |
| 1 | :: | 作用域解析 | 无 |
| 2 | . | 成员选择（对象） | 从左到右 |
| | -> | 成员选择（指针） | |
| | [] | 下标 | |
| | () | 函数调用 | |
| | ++ | 后置递增 | |
| | -- | 后置递减 | |
| 3 | sizeof | 对象/类型大小 | 从右到左 |
| | ++ | 前置递增 | |
| | -- | 前置递减 | |
| | ~ | 按位非 | |
| | ! | 逻辑非 | |
| | - | 一元减 | |
| | + | 一元加 | |
| | & | 取地址 | |
| | * | 间接寻址 | |
| | new | 分配存储 | |
| | new[] | 分配存储（数组） | |
| | delete | 释放存储 | |
| | delete[] | 释放存储（数组） | |
| | ( ) | 强制转换 | |
| 4 | .*<br>->* | 成员选择（对象）<br>成员选择（指针） | 从左到右 |
| 5 | *<br>/<br>% | 乘法<br>除法<br>取模 | 从左到右 |
| 6 | +<br>- | 加法<br>减法 | 从左到右 |
| 7 | <<<br>> | 左移<br>右移 | 从左到右 |
| 8 | <<br><=<br>><br>>= | 小于<br>小于或等于<br>大于<br>大于或等于 | 从左到右 |
| 9 | ==<br>!= | 相等<br>不相等 | 从左到右 |





| 优先级 | 运算符 | 名称 | 结合性 |
| :--- | :--- | :--- | :--- |
| 10 | & | 按位与 | 从左到右 |
| 11 | ^ | 按位异或 | 从左到右 |
| 12 | \| | 按位或 | 从左到右 |
| 13 | && | 逻辑与 | 从左到右 |
| 14 | \|\| | 逻辑或 | 从左到右 |
| 15 | ? : | 三元条件 | 从右到左 |
| 16 | = | 赋值 | 从右到左 |
| | *= | 乘法赋值 | |
| | /= | 除法赋值 | |
| | %= | 取模赋值 | |
| | += | 加法赋值 | |
| | -= | 减法赋值 | |
| | <<= | 左移赋值 | |
| | >>= | 右移赋值 | |
| | &= | 按位与赋值 | |
| | \|= | 按位或赋值 | |
| | ^= | 按位异或赋值 | |
| 17 | throw | 抛出异常 | 从右到左 |
| 18 | , | 逗号 | 从左到右 |

| 替代表记 | 主运算符 |
|---|---|
| and | && |
| bitor | \| |
| or | \|\| |
| xor | ^ |
| compl | ~ |
| bitand | & |
| and_eq | &= |
| or_eq | \|= |
| xor_eq | ^= |
| not | ! |
| not_eq | != |

上述替代表记最好避免使用，因为它们会导致代码更加冗长。

- **表达式**是指定计算的运算符和操作数序列。
- 表达式具有一个类型，并且如果类型不是 **void**，则具有一个值。
- **常量表达式**是可以在编译时求值的表达式（例如，1 + 1）。
- 示例：

```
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
| y = x | int& | y 的引用 |
| x + 1 | int | 1 |
| x * x + 2 * x | int | 0 |
| y = x * x | int& | y 的引用 |
| x == 42 | bool | 假 |
| *p | int& | x 的引用 |
| p == &x | bool | 真 |
| x > 2 * y | bool | 假 |
| std::sin(d) | double | 0.0 |

| 表达式 | 完全加括号的表达式 |
| :--- | :--- |
| `a + b + c` | `((a + b) + c)` |
| `a = b = c` | `(a = (b = c))` |
| `c = a + b` | `(c = (a + b))` |
| `d = a && !b || c` | `(d = ((a && (!b)) || c))` |
| `++*p++` | `(++(*(p++)))` |
| `a | ~b & c ^ d` | `(a | (((~b) & c) ^ d))` |
| `a[0]++ + a[1]++` | `(((a[0])++) + ((a[1])++))` |
| `a + b * c / d % - g` | `(a + (((b * c) / d) % (-g)))` |
| `++p[i]` | `(++(p[i]))` |
| `--*++p` | `(--(*(++p)))` |
| `a += b += c += d` | `(a += (b += (c += d)))` |
| `z = a == b ? ++c : --d` | `(z = ((a == b) ? (++c) : (--d)))` |

## 逻辑与运算符（即 &&）：

- 从左到右结合
- 如果两个操作数都为真，则结果为真，否则为假
- 如果第一个操作数为假，则 *不求值* 第二个操作数（针对内置逻辑与运算符）

## 逻辑或运算符（即 ||）：

- 从左到右结合
- 如果任一操作数为真，则结果为真，否则为假
- 如果第一个操作数为真，则 *不求值* 第二个操作数（针对内置逻辑或运算符）

## 示例：

```
int x = 0;
bool b = (x == 0 || ++x == 1);
// b equals true; x equals 0
b = (x != 0 && ++x == 1);
// b equals false; x equals 0
```

- 上述行为称为短路求值

- **sizeof** 运算符用于查询对象或对象类型的大小（即所需存储量）
- 对于对象类型 T，**sizeof(T)** 返回 T 的字节大小（例如，**sizeof(int)**、**sizeof(int[10])**）
- 对于表达式 e，**sizeof e** 返回存储 e 的结果所需对象的字节大小（例如，**sizeof(&x)**，其中 x 是某个对象）
- **sizeof(char)**、**sizeof(signed char)** 和 **sizeof(unsigned char)** 保证为 1
- 字节至少为 8 位（通常正好为 8 位，除非在更异域的平台上）

## alignof 运算符

- 对象类型可以对该类型对象的起始地址有限制，称为对齐要求
- 对于给定的对象类型 T，类型 T 对象的起始地址必须是 N 字节的整数倍，其中整数 N 称为类型的对齐
- 对齐为 1 对应无对齐限制（因为对象的起始地址可以是内存中的任何地址）
- 对齐为 2 将对象的起始地址限制为偶数（即 2 的整数倍）
- 出于效率考虑以及受硬件限制，特定类型的对齐可能大于 1
- alignof 运算符用于查询类型的对齐
- 对于对象类型 T，alignof(T) 返回用于此类型对象的对齐
- alignof(char)、alignof(signed char) 和 alignof(unsigned char) 保证为 1
- 大小大于 1 的基本类型通常具有大于 1 的对齐

- constexpr 限定符表示对象具有常量表达式的值（即可以在编译时求值）
- constexpr 意味着 const（但反之不一定成立）
- 以下定义 x 为类型为 const int、值为 42 的常量表达式：

```
constexpr int x = 42;
```

- 示例：

```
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

- `static_assert` 允许在编译时测试布尔条件
- 用于测试代码的合理性或测试代码所做假设的有效性
- `static_assert` 有两个参数：
  - 1. 布尔常量表达式（要测试的条件）
  - 2. 字符串字面量，用于在布尔表达式不为真时打印的错误消息
- 自 C++17 起，第二个参数是可选的
- 静态断言失败会导致编译错误
- 示例：

```
static_assert(sizeof(int) >= 4, "int is too small");
static_assert(1 + 1 == 2, "compiler is buggy");
```

#### 第 2.3.3 节

### 控制流结构：选择与循环

- 允许条件地执行代码
- 语法形式如下：

```
if (expression)
statement1
else
statement2
```

- 如果表达式为真，则执行语句1；否则，执行语句2
- 可以省略 else 子句，从而得到更简单的形式：

```
if (expression)
statement1
```

- 可以使用类似下面的结构来基于多个条件进行条件执行：

```
if (expression1)
statement1
else if (expression2)
statement2
...
else
statementn
```

要在 if 分支中包含多条语句，必须使用花括号将语句分组为单个语句

```
if ( expression ) {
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

即使不需要，也建议始终包含花括号，因为这可以避免以后向 if 分支添加更多语句时忘记添加括号而导致的潜在错误

- 带有 else 子句的示例：

```
int x = someValue;
if (x % 2 == 0) {
    std::cout << "x is even\n";
} else {
    std::cout << "x is odd\n";
}
```

- 不带 else 子句的示例：

```
int x = someValue;
if (x % 2 == 0) {
    std::cout << "x is divisible by 2\n";
}
```

- 测试多个条件的示例：

```
int x = someValue;
if (x > 0) {
    std::cout << "x is positive\n";
} else if (x < 0) {
    std::cout << "x is negative\n";
} else {
    std::cout << "x is zero\n";
}
```

- 允许基于整数表达式的值条件地执行代码
- 语法形式如下：

```
switch (expression) {
case const_expr1 :
    statements1
case const_expr2 :
    statements2
...
case const_exprn :
    statementsn
default :
    statements
}
```

- 表达式是整数表达式；常量表达式 i 是常量整数表达式（例如，2、5+3、3*5-11）
- 如果表达式等于常量表达式 i，则跳转到语句块 i 的开头；
- 如果表达式不等于任何 i 的常量表达式 i，则跳转到语句块的开头；
- 然后，继续执行语句，直到遇到 **break** 语句



```cpp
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

## while 语句

- 循环结构
- 语法形式如下：

```cpp
while (expression)
    statement
```

- 如果 expression 为真，则执行 statement；此过程重复，直到 expression 变为假
- 为了允许在循环体中执行多条语句，必须使用花括号将多条语句分组为一条语句

```cpp
while (expression) {
    statement1
    statement2
    statement3
    ...
}
```

- 建议始终使用花括号，即使循环体只包含一条语句

## while 语句：示例

```cpp
// print hello 10 times
int n = 10;
while (n > 0) {
    std::cout << "hello\n";
    --n;
}
```

```cpp
// loop forever, printing hello
while (true) {
    std::cout << "hello\n";
}
```

- 循环结构
- 具有以下语法：

```cpp
for (statement1 ; expression ; statement2)
    statement3
```

- 首先执行 statement1；然后，当 expression 为真时，执行 statement3 后跟 statement2
- statement1 和 statement2 可以省略；如果省略 expression，则视为真
- 要在循环体中包含多条语句，必须使用花括号将多条语句分组为一条语句；建议始终使用花括号，即使循环体只包含一条语句：

```cpp
for (statement1 ; expression ; statement2) {
    statement3,1
    statement3,2
    ...
}
```

- 在 statement1 中声明的任何对象在 for 循环结束后立即超出作用域

- 考虑 for 循环：
  ```cpp
  for (statement1; expression; statement2)
      statement3
  ```

- 上述 for 循环可以用 while 循环等价地表示如下（continue 语句的行为除外，将在后面讨论）：
  ```cpp
  {
      statement1;
      while (expression) {
          statement3
          statement2;
      }
  }
  ```

- 循环体中包含单条语句的示例：
  ```cpp
  // Print the integers from 0 to 9 inclusive.
  for (int i = 0; i < 10; ++i)
      std::cout << i << '\n';
  ```

- 循环体中包含多条语句的示例：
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

- 关于作用域规则假设错误的示例：
  ```cpp
  for (int i = 0; i < 10; ++i) {
      std::cout << i << '\n';
  }
  ++i; // ERROR: i no longer exists
  ```

## 基于范围的 for 语句

- for 循环的变体，用于遍历范围中的元素

- 示例：

```cpp
int array[4] = {1, 2, 3, 4};
// Triple the value of each element in the array.
for (int& x : array) {
    x *= 3;
}
```

- 基于范围的 for 循环很好，因为它清楚地表达了程序员的意图（即，遍历集合中的每个元素）

- 循环结构
- 具有以下一般语法：

```cpp
do
    statement
while (expression) ;
```

- 执行 statement；
- 然后，求值 expression；
- 如果 expression 为真，则整个过程从头开始重复

- 要在循环体中执行多条语句，必须使用花括号将多条语句分组为一条语句

```cpp
do {
    statement1
    statement2
    ...
} while (expression) ;
```

- 建议始终*使用花括号*，即使循环体只包含一条语句

- 循环体中包含单条语句的示例：

```cpp
// delay by looping 10000 times
int n = 0;
do
    ++n;
while (n < 10000);
```

- 循环体中包含多条语句的示例：

```cpp
// print integers from 0 to 9 inclusive
int n = 0;
do {
    std::cout << n << '\n';
    ++n;
} while (n < 10);
```

- break 语句会立即终止封闭的循环或 switch

- 示例：

```cpp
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

- continue 语句会立即开始封闭循环的下一次迭代

- 示例：

```cpp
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
- 通常应尽量避免使用 goto 语句
- 编写良好的代码很少有合理使用 goto 语句的情况

- 示例：

```cpp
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

- goto 的使用有一些限制（例如，不能跳过与 goto 在同一块中的初始化）

```cpp
goto skip; // ERROR
int i = 0;
skip:
++i;
```

#### 第 2.3.4 节

## 函数

## 函数参数、实参和返回值

- **实参**（又称**实际参数**）：实参是调用者提供给函数的值；出现在函数调用运算符的括号中
- **形参**（又称**形式参数**）：形参是作为函数一部分声明的对象/引用，在进入函数时获取值；出现在函数定义/声明中
- 尽管术语被滥用，但形参和实参经常混用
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

## 函数声明和定义

- 函数声明引入命名函数的标识符，并指定函数的以下属性：
  - 参数个数
  - 每个参数的类型
  - 返回值类型（如果未自动推断）

- 示例：

```cpp
bool isOdd(int); // declare isOdd
bool isOdd(int x); // declare isOdd (x ignored)
```

- 函数定义提供函数声明中包含的所有信息以及函数体的代码

- 示例：

```cpp
bool isOdd(int x) { // declare and define isOdd
    return x % 2;
}
```

- 函数声明和定义最基本的语法将返回类型放在开头（即，前置返回类型语法）

- 函数声明的基本语法：

```cpp
return_type function_name(parameter_declarations);
```

- 函数声明示例：

```cpp
int min(int, int);
double square(double);
```

- 函数定义的基本语法：

```cpp
return_type function_name(parameter_declarations)
{
    statements
}
```

- 函数定义示例：

```cpp
int min(int x, int y) { return x < y ? x : y; }
double square(double x) { return x * x; }
```

## 后置返回类型语法

- 使用后置返回类型语法时，返回类型出现在参数声明之后，**auto** 用作通常放置返回类型的位置的占位符

- 函数声明的后置返回类型语法：

```cpp
auto function_name(parameter_declarations) -> return_type;
```

- 函数声明示例：

```cpp
auto min(int, int) -> int;
auto square(double) -> double;
```

- 函数定义的后置返回类型语法：

```cpp
auto function_name(parameter_declarations) -> return_type
{
    statements
}
```

- 函数定义示例：

```cpp
auto min(int x, int y) -> int
{ return x < y ? x : y; }
auto square(double x) -> double { return x * x; }
```





- `return` 语句用于退出函数，将指定的返回值（如果有）传回给调用者
- 函数中的代码执行直到到达 `return` 语句或执行掉出函数末尾
- 如果函数返回类型不是 `void`，`return` 语句带有一个参数，指示要返回的值
- 如果函数返回类型是 `void`，函数不返回任何值，`return` 语句不带参数
- 掉出函数末尾等同于执行不带值的 `return` 语句
- 示例：

```
double unit_step(double x) {
    if (x >= 0.0) {
        return 1.0; // exit with return value 1.0
    }
    return 0.0; // exit with return value 0.0
}
```

## 自动返回类型推断

- 使用前置和后置返回类型语法时，可以将返回类型指定为 auto

- 在这种情况下，函数的返回类型将自动推断

- 如果函数定义没有 return 语句，返回类型推断为 void

- 否则，返回类型推断为与 return 语句表达式中的类型匹配，或者，如果 return 语句没有表达式，则为 void

- 如果有多个 return 语句，所有 return 表达式必须使用相同的类型

- 当使用返回类型推断时，调用函数必须可见函数定义（因为否则无法确定返回类型）

- 示例：

```
auto square(double x) {
    return x * x;
    // x * x has type double
    // deduced return type is double
}
```

## main 函数

- 程序的入口始终是名为 `main` 的函数
- 返回类型为 `int`
- 可以声明为不带参数或带两个参数，如下所示（尽管实现也可能支持其他可能性）：
  ```
  int main();
  int main(int argc, char* argv[]);
  ```
- 带两个参数的变体允许从程序运行的环境中向程序传递任意数量的 C 风格字符串
- `argc`：提供给程序的 C 风格字符串数量
- `argv`：指向 C 风格字符串的指针数组
- `argv[0]` 是调用程序的名称
- `argv[argc]` 保证为 0（即空指针）
- `argv[1]`、`argv[2]`、...、`argv[argc - 1]` 通常对应命令行选项

- 假设给 shell 以下命令行：
    program one two three

- main 函数将按以下方式调用：
  ```
  int argc = 4;
  char* argv[] = {
      "program", "one", "two", "three", 0
  };
  main(argc, argv);
  ```

- main 的返回值通常传回给操作系统

- 也可以使用函数 `void exit(int)` 终止程序，将整数返回值传回给操作系统

- main 中的 return 语句是可选的

- 如果控制到达 main 末尾而未遇到 return 语句，效果等同于执行 `return 0;`

- 对象的生存期是对象存在的一段时间（例如，块、函数、全局）

```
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

## 参数传递

- 函数参数可以按值传递或按引用传递
- 按值传递：函数获得调用者对象的副本
- 按引用传递：函数获得调用者对象的引用
- 要按引用传递参数，请为参数使用引用类型
- 示例：

```
void increment(int& x)
// x is passed by reference
{
    ++x;
}
```

```
double square(double x)
// x is passed by value
{
    return x * x;
}
```

- 如果传递给函数的对象 *复制开销大*（例如，非常大的数据类型），按引用传递始终更快

- 如果函数需要 *更改调用者中对象的值*，必须按引用传递

- 示例：

```
void increment0(int x) {
    ++x; // Increment x by one.
}
```

```
void increment(int& x) {
    ++x; // Increment x by one.
}
```

```
void func() {
    int i = 0;
    increment0(i); // i is passed by value
    // i still equals 0 (i was not incremented)
    increment(i); // i is passed by reference
    // i equals 1 (i was incremented)
}
```

```
void func() {
    int i = 0;
    increment(i); // i unchanged
}

void increment(int x) {
    ++x;
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_154_0.png)

## 按引用传递

```
void func() {
    int i = 0;
    increment(i); // i is incremented
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_155_0.png)

```
void increment(int& x) {
    ++x;
}
```

```
void func() {
    double a;
    RealVector v = getVector();
    a = average(v);
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_156_0.png)

```
double average(RealVector& x) {
    double a;
    //initialize a here
    return a;
}
```

- 上述代码不正确

```
void func() {
    double a;
    const RealVector v = getVector();
    a = average(v);
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_157_0.png)

```
double average(RealVector& x) {
    double a;
    // initialize a here
    return a;
}
```

- 代码无法编译

```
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
    // char* s = m1;
    // convert from const char* const to char*
    // ERROR: must discard const from pointee

    int n2 = string_length(m2);
    // must copy argument m2 to parameter s:
    // char* s = m2;
    // convert from char* const to char*
    // OK: constness of pointee unchanged
}
```
```

## 字符串长度示例：const 正确性

```
1 // OK: pointee is const
2 int string_length(const char* s) {
3     int n = 0;
4     while (*s++ != '\0') {++n;}
5     return n;
6 }
7
8 int main() {
9     char buf[] = "Goodbye";
10    const char* const m1 = "Hello";
11    char* const m2 = &buf[0];
12    int n1 = string_length(m1);
13    // must copy argument m1 to parameter s:
14        // const char* s = m1;
15    // convert from const char* const to const char*
16    // OK: constness of pointee unchanged
17    int n2 = string_length(m2);
18    // must copy argument m2 to parameter s:
19        // const char* s = m2;
20    // convert from char* const to const char*
21    // OK: can add const to pointee
22 }
```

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
    // ERROR: must discard const from referent
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    // Complex& z = c2;
    // convert from Complex to Complex&
    // OK: constness of referent unchanged
}
```
```

## 平方示例：const 正确性

```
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
    // convert from const Complex to const Complex&
    // OK: constness of referent not discarded
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    //   const Complex& z = c2;
    // convert from Complex to const Complex&
    // OK: can add const to referent
}
```



```
// top-level qualifiers of parameter types are
// not part of function type and should be omitted
// from function declaration
// BAD: const not part of function type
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

- 内联函数：编译器将函数定义中的代码直接复制到调用函数的代码中，而不是在内存中创建单独的指令集的函数
- 由于代码直接复制到调用函数中，无需将控制权转移到单独的代码段再返回给调用者，从而消除了函数调用的性能开销
- 可以通过在函数返回类型中包含 inline 限定符来请求将函数设为内联
- inline 通常用于非常短的函数（调用函数的开销相对于执行函数内部代码的成本较大时）
- 内联函数定义必须在使用点可见
- 示例：
```cpp
inline bool isEven(int x) {
    return x % 2 == 0;
}
```

## 函数的内联

- 对 `isEven` 函数的内联将代码片段 1 转换为代码片段 2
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

## 函数的 constexpr 限定符

- constexpr 限定符表示函数的返回值是常量表达式（即，可以在编译时求值），前提是函数的所有参数都是常量表达式
- 如果所有参数都是常量表达式且返回值用于常量表达式，则 constexpr 函数必须在编译时求值
- constexpr 函数隐式为内联
- constexpr 函数在能做什么方面受到很大限制（例如，无外部状态，只能调用 constexpr 函数，变量必须初始化）
- 示例：
```cpp
constexpr int factorial(int n) {
    return n >= 2 ? (n * factorial(n - 1)) : 1;
}

int u[factorial(5)];
// OK: factorial(5) is constant expression

int x = 5;
int v[factorial(x)];
// ERROR: factorial(x) is not constant
// expression
```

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

## Constexpr 函数示例：power_int（递归）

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
    if (! (std::cin >> x)) {return 1;}
    const double c = power_int(x, 2);
    // must be computed at run time

    std::cout << a << ' ' << b << ' ' << c << '\n';
}
```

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

- constexpr 变量和 constexpr 函数提供了将计算从运行时移至编译时的机制
- 编译时计算的好处包括：
  1. 运行时无执行时间开销
  2. 可以促进编译器优化（例如，如果条件始终为真/假，则消除条件分支）
  3. 可以减少代码大小，因为仅用于编译时计算的代码不需要包含在可执行文件中
  4. 可以在编译时和链接时发现错误，而不是在运行时
  5. 无需担心初始化顺序（const 对象不一定如此）
  6. 无需同步顾虑（例如，多个线程尝试初始化对象）
- 当涉及浮点数时，由于以下方面的差异，编译时计算和运行时计算可能产生不同的结果：
  - 生效的舍入模式
  - 用于计算的处理器架构（在交叉编译时）

## 函数重载

- 函数重载：多个函数可以具有相同的名称，只要它们的参数数量/类型不同即可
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

// Declaration of logarithm with a default argument.
double logarithm(double, double = 10.0);

void demo() {
    double x =
        logarithm(100.0); // calls logarithm(100.0, 10.0)
    double y =
        logarithm(4.0, 2.0); // calls logarithm(4.0, 2.0)
}
```

## 参数匹配

- 给定函数名的调用选择与实际参数最匹配的函数
- 考虑作用域中所有存在一组转换（使得函数可能被调用）的函数
- 最佳匹配是每个参数上最匹配的函数集合的交集
- 匹配尝试按以下顺序进行：
  1. 带有零个或多个平凡转换的精确匹配（例如，T 到 T&，T& 到 T，添加 const 和/或 volatile）；在这些匹配中，不向指针/引用添加 const 和/或 volatile 的优于添加的
  2. 带有提升的匹配（例如，int 到 long，float 到 double）
  3. 带有标准转换的匹配（例如，float 到 int，double 到 int）
  4. 带有用户定义转换的匹配
  5. 带有省略号的匹配
- 如果最佳匹配集包含恰好一个元素，则选择该元素作为要调用的函数
- 如果最佳匹配集为空或包含多个元素，则函数调用无效（因为要么未找到匹配，要么找到了多个同样好的匹配）

```cpp
int max(int, int);
double max(double, double);

int i, j, k;
double a, b, c;

// ...
k = max(i, j);
// best match on first argument: max(int, int)
// best match on second argument: max(int, int)
// best match: max(int, int)
// OK: calls max(int, int)

c = max(a, b);
// best match on first argument: max(double, double)
// best match on second argument: max(double, double)
// best match: max(double, double)
// OK: calls max(double, double)

c = max(i, b);
// best match on first argument: max(int, int)
// best match on second argument: max(double, double)
// best match: empty set
// ERROR: ambiguous function call
```



## assert 宏

- assert 宏允许在运行时测试布尔条件
- 通常用于测试代码的合理性（例如，测试前置条件、后置条件或其他不变量），或测试代码所做假设的有效性
- 定义在头文件 cassert 中
- 宏接受单个参数：布尔表达式
- 如果断言失败，程序通过调用 std::abort 终止
- 如果在包含 cassert 头文件时已定义 NDEBUG 预处理符号，则所有断言均被禁用（即不进行检查）
- 示例：

```cpp
#include <cassert>
double sqrt(double x) {
    assert(x >= 0);
    // ...
}
```

#### 第 2.3.5 节

### 输入/输出 (I/O)

- 相关声明等位于头文件 iostream 中
- std::istream：可从中读取字符/数据的流（即输入流）
- std::ostream：可向其中写入字符/数据的流（即输出流）
- std::istream std::cin 标准输入流
- std::ostream std::cout 标准输出流
- std::ostream std::cerr 标准错误流
- 在大多数环境中，上述三个流默认指向用户的终端
- 输出运算符（插入符）<<
- 输入运算符（提取符）>>
- 流可用作布尔表达式；如果流未遇到任何错误则转换为 true，否则转换为 false（例如，读取无效数据或发生 I/O 错误时）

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

- 操纵符提供了一种方式来控制写入流的数据值的格式化，以及从流读取的数据值的解析
- 与操纵符相关的声明信息可在以下头文件中找到：ios、iomanip、istream 和 ostream
- 大多数操纵符用于控制输出格式化
- 此处重点介绍与输出相关的操纵符
- 操纵符可能立即生效（例如 endl），仅影响下一个输出的数据值（例如 setw），或影响所有随后输出的数据值（例如 setprecision）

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
3.1415927 123456789.0000000
3.14 3.14 123456789.00
xxx3.14 xxxxxxxx123456789.00
*/
```

#### 第 2.3.6 节

### 杂项

### 命名空间

- 命名空间为其中声明的标识符提供作用域的区域
- 命名空间提供了一种机制，用于降低命名冲突的可能性
- 命名空间的语法一般形式为：
  ```
  namespace name {
    body
  }
  ```
- name：命名空间的名称标识符
- body：命名空间的主体（即代码）
- 在主体中声明的所有标识符（例如，变量、函数和类型的名称）都归属于与命名空间名称关联的作用域
- 相同的标识符可以在不同的命名空间中重复使用，因为每个命名空间都是独立的作用域
- 作用域解析运算符（即 ::）可用于显式指定特定标识符所属的命名空间
- using 语句可用于将其他命名空间中的标识符带入当前作用域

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

```cpp
#include <iostream>

namespace foobar {
    namespace miscellany {
        namespace experimental {
            int get_meaning_of_life() { return 42; }
            void greet() { std::cout << "hello\n"; }
        }
    }
}

int main() {
    namespace n = foobar::miscellany::experimental;
    n::greet();
    std::cout << n::get_meaning_of_life() << '\n';
}
```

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

### 内存分配：new 和 delete

- 要分配内存，请使用 **new** 语句
- 要释放使用 **new** 语句分配的内存，请使用 **delete** 语句
- 类似于 C 中的 malloc 和 free
- 有两种分配形式：1）单个对象（即非数组情况）和 2）对象数组
- 数组版本的 new/delete 由 [] 区分
- 示例：

```cpp
char* buffer = new char[64]; // allocate
// array of 64 chars
delete [] buffer; // deallocate array
double* x = new double; // allocate single double
delete x; // deallocate single object
```

- 重要的是要匹配非数组和数组版本的 new 和 delete：

```cpp
char* buffer = new char[64]; // allocate
delete buffer; // ERROR: nonarray delete to
// delete array
// may compile fine, but crash
```

```cpp
1 #include <iostream>
2 #include <complex>
3
4 std::complex<long double> operator "" _i(long double d) {
5     return std::complex<long double>(0.0, d);
6 }
7
8 int main() {
9     auto z = 3.14_i;
10     std::cout << z << '\n';
11 }
12
13 // Program output:
14 // (0,3.14)
```

#### 第 2.3.7 节

### 参考文献

### 参考文献 I

1. D. Saks. 在声明中放置 const. *嵌入式系统编程*，第 19–20 页，1998 年 6 月.
2. D. Saks. const 究竟意味着什么. *嵌入式系统编程*，第 11–14 页，1998 年 8 月.
3. D. Saks. const T 与 T const. *嵌入式系统编程*，第 13–16 页，1999 年 2 月.
4. D. Saks. 函数参数中的顶层 cv 限定符. *嵌入式系统编程*，第 63–65 页，2000 年 2 月.





### 第 2.4 节

### 类

- 由于语言提供的基本类型相当有限，语言提供了定义新类型（即用户定义类型）的机制
- 类是用户定义类型
- 类指定：
    1. 类对象的表示方式
    2. 可对类对象执行的操作
- 类的不是所有部分都对所有代码直接可访问
- 接口是类中对其用户直接可访问的部分
- 实现是类中其用户仅通过接口间接访问的部分

#### 第 2.4.1 节

### 成员和访问说明符

- 类由 *零个或多个成员* 组成

- 三种基本成员种类（枚举项除外）：

    1. 数据成员
    2. 函数成员
    3. 类型成员

- *数据成员* 定义类对象的表示

- *函数成员*（也称为成员函数）提供对这些对象的操作

- *类型成员* 指定与类关联的任何类型

### 访问说明符

- 可控制类用户对其成员的访问级别

- 三种访问级别：

    1. public
    2. protected
    3. private

- public：成员可被任何代码访问

- private：成员只能被类的其他成员和类的友元访问（稍后讨论）

- protected：与继承相关（讨论推迟到以后）

- public 成员构成类接口

- private 成员构成类实现

- 类通常采用如下形式：

```cpp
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

- struct 是成员默认为 public 的类

- 下面两个代码示例完全等价：

```cpp
struct Widget {
    // ...
};
```

```cpp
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

- 上面的类具有数据成员 x 和 y

- 成员通过成员选择运算符（即“.”）访问

- 类示例：

```cpp
class Vector_2 { // Two-dimensional vector class.
public:
    void initialize(double newX, double newY);
    double x; // The x component of the vector.
    double y; // The y component of the vector.
};
```

```cpp
void Vector_2::initialize(double newX, double newY) {
    x = newX; // "x" means "this->x"
    y = newY; // "y" means "this->y"
}
```

```cpp
void func() {
    Vector_2 v; // Create Vector_2 called v.
    v.initialize(1.0, 2.0); // Initialize v to (1.0, 2.0).
}
```

- 上面的类具有成员函数 initialize

- 在类体外引用类成员时必须使用作用域解析运算符（即 ::）

- 例如，对于 initialize 函数，我们使用 Vector_2::initialize

- 成员函数始终具有指向类对象的隐式参数

### this 关键字

- 成员函数始终具有指向类对象的 *隐式参数*

- 隐式参数可通过 **this** 关键字在成员函数内部访问

- **this** 是指正在调用成员函数的对象的指针

- 数据成员可通过 **this** 指针访问

- 由于数据成员也可以直接通过其名称引用，因此通常不需要且通常避免显式使用 **this**

- 示例：

```cpp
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

- 成员函数将类对象作为隐式参数（即由 `this` 指向的对象）的引用

- 需要一种方式来指示成员函数是否可以更改对象的值

- `const` 成员函数不能更改对象的值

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

- 在类体中提供定义的成员函数自动为 **inline**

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

### 类型成员

- 示例：

```cpp
class Point_2 { // Two-dimensional point class.
public:
    typedef double Coordinate; // Coordinate type.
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

- 上面的类具有类型成员 Coordinate

- 在类体外引用类型成员时，必须使用作用域解析运算符（即 ::）

### 友元

- 通常，只有类可以访问其私有成员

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

```cpp
1 class Widget {
2 public:
3     int setValue(int newValue) { // member function
4         int oldValue = value; // save old value
5         value = newValue; // change value to new value
6         return oldValue; // return old value
7     }
8 private:
9     friend void wasteTime();
10     void doNothing() {}
11     int value; // data member
12 };
13
14 void wasteTime() {
15     Widget x;
16     x.doNothing(); // OK: friend
17     x.value = 5; // OK: friend
18 }
19
20 void func() {
21     Widget x; // x is object of type Widget
22     x.setValue(5); // call Widget's setValue member
23     // sets x.value to 5
24     x.value = 5; // ERROR: value is private
25     x.doNothing(); // ERROR: doNothing is private
26 }
```

#### 第 2.4.2 节

### 构造函数和析构函数

- 假设我们有两个相同类型的对象，并希望将一个对象（即源对象）的值传播到另一个对象（即目标对象）。

- 这可以通过两种方式之一完成：1) 复制或 2) 移动。

- 复制将源对象的值传播到目标对象，而不修改源对象。

- 移动将源对象的值传播到目标对象，并且允许修改源对象。

- 移动的效率始终不低于复制，并且对于许多类型，移动比复制更高效。

- 对于某些类型，复制没有意义，而移动有意义（例如，std::ostream, std::istream）。





- **复制操作。** 通过复制，将源对象 *source* 的值传播到目标对象 *destination*。

![](img/c86dde5803a22b036ed54d757bc4f205_208_0.png)

- 复制操作**不会修改**源对象的值。

- **移动操作。** 通过移动，将源对象 *source* 的值传播到目标对象 *destination*。

![](img/c86dde5803a22b036ed54d757bc4f205_208_1.png)

- 移动操作**不保证保留**源对象的值。移动操作后，源对象的值**未知**。

## 构造函数

- 创建新对象时，通常希望立即将其初始化为某个已知状态。
- 防止对象在初始化前被意外使用。
- 构造函数是成员函数，在创建对象时自动调用，以初始化其值。
- 构造函数与类同名（即，类 T 的构造函数是函数 T::T）。
- 构造函数没有返回类型（甚至不是 void）。
- 构造函数不能直接调用（尽管 placement new 在极少需要时提供了实现类似效果的机制）。
- 构造函数可以重载。
- 在进入构造函数体之前，首先构造所有类类型的数据成员。
- 在某些情况下，可能会自动提供构造函数。
- 有时，自动提供的构造函数行为不正确。

可不带参数调用的构造函数称为默认构造函数。

若未指定构造函数，则会自动提供默认构造函数，它会为每个类类型的数据成员调用默认构造函数（对于内置类型的数据成员不执行任何操作）。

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
Vector x (); // declares function x that returns Vector
```

- 对于类 T，以 T 的左值引用作为第一个参数且可用一个参数调用的构造函数称为拷贝构造函数。
- 用于通过复制已存在的对象来创建对象。
- 类 T 的拷贝构造函数通常形式为 T(const T&)。
- 如果未指定拷贝构造函数（且未指定移动构造函数或移动赋值运算符），则会自动提供拷贝构造函数，它会复制每个数据成员（对类使用拷贝构造函数，对内置类型使用按位复制）。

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

- 对于类 T，以 T 的右值引用作为第一个参数且可用一个参数调用的构造函数称为**移动构造函数**。
- 用于通过*移动*已存在的对象来*创建*对象。
- 类 T 的移动构造函数通常形式为 T(T&&)。
- 如果未指定*移动构造函数*（且未指定析构函数、拷贝构造函数或拷贝/移动赋值运算符），则会*自动提供*移动构造函数，它会移动每个数据成员（对类使用移动，对内置类型使用按位复制）。

```cpp
class Vector { // Two-dimensional vector class.
public:
// ...
Vector(Vector&& v) // Move constructor.
{ x_ = v.x_; y_ = v.y_; }
// ...
private:
double x_; // The x component of the vector.
double y_; // The y component of the vector.
};
```

```cpp
Vector f(); // declares function f that returns Vector
Vector v = f();
// calls Vector::Vector(Vector&) if move not elided
```

## 构造函数示例

```cpp
class Vector { // Two-dimensional vector class.
public:
    Vector() // Default constructor.
    {x_ = 0.0; y_ = 0.0;}
    Vector(const Vector& v) // Copy constructor.
    {x_ = v.x_; y_ = v.y_;}
    Vector(Vector& v) // Move constructor.
    {x_ = v.x_; y_ = v.y_;}
    Vector(double x, double y) // Another constructor.
    {x_ = x; y_ = y;}
    // ...
private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};

Vector u; // calls Vector::Vector(); u set to (0,0)
Vector v(1.0, 2.0); // calls Vector::Vector(double, double)
Vector w(v); // calls Vector::Vector(const Vector&)
Vector z = u; // calls Vector::Vector(const Vector&)
Vector f(); // declares function f that returns Vector
Vector y = f();
// calls Vector::Vector(Vector&) if move not elided
```

- 提供了四个构造函数。

## 初始化列表

- 在类的构造函数中，我们通常希望控制用于初始化每个数据成员的构造函数。
- 由于在进入构造函数体之前就已经构造了所有数据成员，因此无法在构造函数体内部控制这一点。
- 为了允许控制用于初始化各个数据成员的构造函数，提供了一种称为初始化列表的机制。
- 初始化列表强制在进入构造函数体之前，使用特定的构造函数来初始化各个数据成员。
- 数据成员始终按声明顺序初始化，与初始化列表中的顺序无关。

```cpp
class ArrayDouble { // array of doubles class
public:
    ArrayDouble(); // create empty array
    ArrayDouble(int size); // create array of specified size
    // ...
private:
    // ...
};
```

```cpp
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

- 当对象达到生命周期末尾时，通常在对象消亡前需要进行一些清理工作。
- 析构函数是成员函数，当对象达到生命周期末尾时自动调用，以执行任何必要的清理工作。
- 对象通常可能拥有相关联的已分配资源（例如，内存、文件、设备、网络连接、进程/线程）。
- 销毁对象时，必须确保释放与对象关联的任何资源。
- 析构函数通常用于释放与对象关联的资源。
- 类 T 的析构函数始终命名为 T::~T。
- 析构函数没有返回类型（甚至不是 void）。
- 析构函数不能重载。
- 析构函数始终不接受参数。
- 如果未指定析构函数，则会自动提供析构函数，它会为每个类类型的数据成员调用析构函数。
- 有时，自动提供的析构函数行为不正确。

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

- 如果没有显式提供的析构函数（即，由编译器自动提供的析构函数），与 `bufferPtr_` 关联的内存将不会被释放。

#### 第 2.4.3 节

## 运算符重载

### 运算符重载

- 可以通过称为运算符重载的过程，指定一个或多个用户定义类型作为操作数的运算符的含义。

- 可重载的运算符：

| 类别 | 运算符 |
| :--- | :--- |
| 算术 | + - * / % |
| 按位 | ^ & ~ << >> |
| 逻辑 | ! && || |
| 关系 | < > <= >= == != |
| 赋值 | = |
| 复合赋值 | += -= *= /= %= ^= &= |= <<= >>= |
| 自增/自减 | ++ -- |
| 下标 | [] |
| 函数调用 | () |
| 地址、间接 | & * |
| 其他 | ->* , -> new delete |

- 不能更改运算符的优先级/结合性或语法。
- 运算符的含义由特殊命名的函数指定。




## 运算符重载（续 1）

- 通过名为 operator@ 的特殊函数重载运算符 @
- 除某些例外情况外，运算符可以重载为成员函数或非成员函数
- 如果运算符重载为成员函数，则第一个操作数作为 *this 提供，其余操作数（如果有）作为函数参数提供
- 如果运算符重载为非成员函数，则所有操作数均作为函数参数提供
- 后置一元（递增/递减）运算符需要额外的类型为 `int` 的虚拟参数，以便与前置情况区分
- 涉及重载运算符的表达式解释如下：

| 类型 | 表达式 | 作为成员函数的解释 | 作为非成员函数的解释 |
| :--- | :--- | :--- | :--- |
| 二元 | a@b | a.operator@(b) | operator@(a, b) |
| 前置一元 | @a | a.operator@() | operator@(a) |
| 后置一元 | a@ | a.operator@(i) | operator@(a, i) |

i 是类型为 `int` 的虚拟参数

- 赋值、函数调用、下标和成员选择运算符必须重载为成员函数
- 如果同时定义了成员函数和非成员函数，则参数匹配规则决定调用哪一个
- 如果重载运算符的第一个操作数不是类类型的对象，则必须使用非成员函数
- 在大多数情况下，运算符可以为用户定义的类型进行相当任意的定义
- 例如，不要求“++x”、“x += 1”和“x = x + 1”等价
- 当然，可能不宜以非常反直觉的方式定义运算符，因为这不可避免地会导致代码中出现错误

表达式如何转换为函数调用的一些示例如下：

| 表达式 | 成员函数 | 非成员函数 |
| :--- | :--- | :--- |
| y = x | y.operator=(x) | — |
| y += x | y.operator+=(x) | operator+=(y, x) |
| x + y | x.operator+(y) | operator+(x, y) |
| ++x | x.operator++() | operator++(x) |
| x++ | x.operator++(int) | operator++(x, int) |
| x == y | x.operator==(y) | operator==(x, y) |
| x < y | x.operator<(y) | operator<(x, y) |

## 运算符重载示例：Vector

```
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

```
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

```
class Complex { // Complex number type.
public:
Complex(double x, double y) : x_(x), y_(y) {}
double real() const {return x_;}
double imag() const {return y_;}

// Alternatively, overload as a member function.
// Complex operator+(double b) const
// {return Complex(real() + b, imag());};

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

- 对于类 T，T::operator= 如果恰好有一个参数且该参数是 T 的左值引用，则称为复制赋值运算符
- 用于通过复制将另一个对象的值赋给已存在的对象
- 如果未指定复制赋值运算符（且未指定移动构造函数或移动赋值运算符），则会自动提供复制赋值运算符，它会对每个数据成员执行复制赋值（对于类类型使用数据成员的复制赋值运算符，对于内置类型使用按位复制）
- 类 T 的复制赋值运算符通常形式为 T& operator=(const T&)（返回对 *this 的引用）
- 复制赋值运算符返回（非常量）引用，以便允许以下语句有效（其中 x、y 和 z 为类型 T，且 T::modify 是非 const 成员函数）：

```
x = y = z; // x.operator=(y.operator=(z))
(x = y) = z; // (x.operator=(y)).operator=(z)
(x = y).modify(); // (x.operator=(y)).modify()
```

- 要注意正确考虑自赋值的情况

- 在实践中，当涉及引用（或指针）时，通常会发生自赋值

- 示例：

```
void doSomething(SomeType& x, SomeType& y) {
    x = y; // self assignment if &x == &y
    // ...
}
```

```
void myFunc() {
    SomeType z;
    // ...
    doSomething(z, z); // results in self assignment
    // ...
}
```

- 对于类 T，T::**operator=** 如果恰好有一个参数且该参数是 T 的右值引用，则称为**移动赋值运算符**
- 用于通过**移动**将另一个对象的值赋给已存在的对象
- 如果未指定移动赋值运算符（且未指定析构函数、复制/移动构造函数或复制赋值运算符），则会**自动提供**移动赋值运算符，它会对每个数据成员执行移动赋值（对于类类型使用移动，对于内置类型使用按位复制）
- 类 T 的移动赋值运算符通常形式为 T& **operator=** (T&&)（返回对 **\*this** 的引用）
- 移动赋值运算符返回（非常量）引用，原因与复制赋值运算符的情况相同
- 在移动情况下，自赋值可能不应发生（但最好通过断言来防范“疯狂”的代码）（库实际上禁止移动情况下的自赋值）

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

```
1	class Buffer { // Character buffer class.
2	public:
3		Buffer(int bufferSize) { // Constructor.
4			bufSize_ = bufferSize;
5			bufPtr_ = new char[bufferSize];
6		}
7		Buffer(const Buffer& buffer) { // Copy constructor.
8			bufSize_ = buffer.bufSize_;
9			bufPtr_ = new char[bufSize_];
10			for (int i = 0; i < bufSize_; ++i)
11				bufPtr_[i] = buffer.bufPtr_[i];
12		}
13		~Buffer() { // Destructor.
14			delete [] bufPtr_;
15		}
16		Buffer& operator=(const Buffer& buffer) { // Copy assignment operator.
17			if (this != &buffer) {
18				delete [] bufPtr_;
19				bufSize_ = buffer.bufSize_;
20				bufPtr_ = new char[bufSize_];
21				for (int i = 0; i < bufSize_; ++i)
22					bufPtr_[i] = buffer.bufPtr_[i];
23			}
24			return *this;
25		}
26		// ...
27	private:
28		int bufSize_; // buffer size
29		char* bufPtr_; // pointer to start of buffer
30	};
```

- 如果没有显式提供的赋值运算符（即，由编译器自动提供的赋值运算符），将导致内存泄漏和内存损坏




#### 第 2.4.4 节
## 杂项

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

- 可用单个参数调用的构造函数可用于隐式转换（例如，在函数调用时尝试为函数参数获取匹配类型）
- 通常，希望防止构造函数用于隐式转换
- 为了实现此目的，可以将构造函数标记为 explicit
- *显式构造函数* 是不能用于执行隐式转换的构造函数
- 在构造函数声明前加上 **explicit** 关键字可使构造函数成为显式构造函数
- 示例：

```cpp
class Widget {
public:
    explicit Widget(int); // explicit constructor
    // ...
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

## 带有显式构造函数的示例

```cpp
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
```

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
- 与其在两个构造函数中重复通用代码，不如让一个构造函数使用其初始化列表调用另一个构造函数（初始化列表中只能有一个）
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

## 静态数据成员

- 有时希望有一个由类的所有对象共享的对象
- 由类的所有对象共享的数据成员称为静态数据成员
- 要使数据成员成为静态，请使用 static 限定符进行声明
- 静态数据成员必须（在大多数情况下）在类体之外定义
- 示例：

```cpp
class Widget {
public:
    Widget () {++count_;}
    Widget (const Widget&) {++count_;}
    Widget (Widget&&) {++count_;}
    ~Widget () {--count_;}

    // ...

private:
    static int count_; // total number of Widget
                       // objects in existence
};

// Define (and initialize) count member.
int Widget::count_ = 0;
```

- 有时希望有一个不作用于类对象的成员函数
- 类中不作用于类对象（即没有 this 变量）的成员函数称为静态成员函数
- 要使成员函数成为静态，请使用 static 限定符进行声明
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

- 与非成员函数一样，成员函数也可以用 **constexpr** 限定，以指示在函数的所有参数均为常量表达式时，函数可在 *编译时* 计算
- 相对于非成员函数情况，constexpr 成员函数有一些额外限制（例如，不能是虚函数）
- constexpr 成员函数 *隐式内联*
- constexpr 成员函数 *不隐式 const*（自 C++14 起）

- 构造函数也可以用 **constexpr** 限定，以指示在构造函数的所有参数均为常量表达式时，对象构造可在 *编译时* 执行
- constexpr 构造函数 *隐式内联*

```cpp
// Two-dimensional vector class.
class Vector {
public:
    constexpr Vector() : x_(0), y_(0) {}
    constexpr Vector(double x, double y) : x_(x), y_(y) {}
    constexpr Vector(const Vector& v) : x_(v.x_), y_(v.y_) {}
    constexpr Vector(Vector& v) : x_(v.x_), y_(v.y_) {}
    Vector& operator=(const Vector& v) {
        if (this != &v) {
            x_ = v.x_; y_ = v.y_;
        }
        return *this;
    }

    constexpr double x() const {return x_;}
    constexpr double y() const {return y_;}
    constexpr double squaredLength() const {
        return x_ * x_ + y_ * y_;
    }

    // ...

private:
    double x_; // The x component of the vector.
    double y_; // The y component of the vector.
};
```

- 数据成员的类型可以用 **mutable** 限定，意味着该成员不影响类的外部可见状态
- 可变数据成员可以在 const 成员函数中修改
- **mutable** 限定符常用于互斥量、条件变量、缓存值、用于性能分析或调试的统计信息

## 示例：用于统计信息的 mutable 限定符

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

流插入符将数据写入输出流

重载 **operator<<**

一般形式为

std::ostream& **operator<<**(std::ostream&, T) 其中类型 T 通常是 const 左值引用类型

示例：

```cpp
std::ostream& **operator<<**(std::ostream& outStream,
                         **const** Complex& a)
{
    outStream << a.real() << ' ' << a.imag();
    **return** outStream;
}
```

插入符和提取符应使用 *兼容格式*（即，插入符写入的内容应能被提取符读取）





## 流提取器

- 流提取器从输入流读取数据
- 重载运算符>>
- 具有一般形式

```cpp
std::istream& operator>>(std::istream&, T) where type T is
typically non-const lvalue reference type
```

- 示例：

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

#### 第 2.4.5 节

### 临时对象

- 临时对象是编译器引入的无名对象。
- 临时对象在以下情况中使用：
  - 表达式求值
  - 参数传递
  - 函数返回（按值返回）
  - 引用初始化
- 了解何时可以引入临时对象很重要，因为临时对象的引入会影响性能。
- 表达式求值：

```cpp
std::string s1("Hello ");
std::string s2("World");
std::string s;
s = s1 + s2; // must create temporary
// std::string _tmp(s1 + s2);
// s = _tmp;
```

- 参数传递：

```cpp
double func(const double& x);
func(3); // must create temporary
// double _tmp = 3;
// func(_tmp);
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

- 在大多数（但不是全部）情况下，临时对象在包含创建临时对象的点的完整表达式求值的最后一步被销毁。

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
    Complex b(a + a);
    b = a + b;
}
```

### 原始代码：

```cpp
int main() {
    Complex a(1.0, 2.0);
    Complex b(a + a);
    b = a + b;
}
```

### 显示临时对象的代码（假设无优化）：

```cpp
int main() {
    Complex a(1.0, 2.0);
    Complex __tmp1(a + a);
    Complex b(__tmp1);
    Complex __tmp2(a + b);
    b = __tmp2;
}
```

### 原始代码：

```cpp
Complex operator+(const Complex& a, const Complex& b) {
    return Complex(a.real() + b.real(), a.imag() + b.imag());
}
```

### 显示临时对象的代码：

```cpp
Complex operator+(const Complex& a, const Complex& b) {
    Complex __tmp(a.real() + b.real(), a.imag() + b.imag());
    return __tmp;
}
```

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

### 复合赋值与分离赋值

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

- 通常，临时对象在包含创建临时对象的点的完整表达式求值的最后一步被销毁。
- 第一个例外：当带有一个或多个默认参数的默认构造函数用于初始化数组元素时。
- 第二个例外：当引用绑定到临时对象（或临时对象的子对象）时，临时对象的生存期被延长以匹配引用的生存期，有以下例外情况：
  - 在构造函数初始化列表中绑定到引用成员的临时对象将持续到构造函数退出。
  - 在函数调用中绑定到引用参数的临时对象将持续到包含该调用的完整表达式完成。
  - 在返回语句中绑定到函数返回值的临时对象不会被延长，并在返回语句的完整表达式末尾被销毁。
  - 在new表达式中使用的初始化器中绑定到引用的临时对象将持续到包含该new表达式的完整表达式末尾。

- 示例：

```cpp
void func() {
    std::string s1("Hello");
    std::string s2(" ");
    std::string s3("World!\n");
    const std::string& s = s1 + s2 + s3;
    std::cout << s; // OK?
}
```

- 示例：

```cpp
const std::string& getString() {
    return std::string("Hello");
}
void func() {
    std::cout << getString(); // OK?
}
```

## 返回值优化（RVO）

- 返回值优化（RVO）是编译器优化技术，消除从函数局部对象到调用者对象的返回值拷贝
- 示例：

```cpp
SomeType function() {
    return SomeType(); // returns temporary object
}

void caller() {
    SomeType x = function(); // copy construction
}
```

- 无RVO：函数的返回值（局部于函数）被拷贝到新的临时对象（因此函数返回时返回值不会丢失）；然后，新临时对象的值被拷贝到将保存返回值的对象
- 有RVO：函数的返回值直接放置在将保存返回值的对象（在调用者中）中
- 通过避免需要临时对象来保存返回值，消除一次拷贝构造函数和析构函数调用
- 任何优秀的编译器都应支持RVO，尽管RVO并非在所有情况下都可应用

- 命名返回值优化（NRVO）是RVO的变体，其中返回值是命名对象（即，不是临时对象）
- 示例：

```cpp
SomeType function() {
    SomeType result;
    // ...
    return result; // returns named object
}

void caller() {
    SomeType x = function(); // copy construction
}
```

- 编译器优化掉函数中的result，返回值直接在x中构造
- 实际上，result成为x的引用
- 带有NRVO的代码更高效（即，消除了移动/拷贝构造函数和析构函数调用）

#### 第 2.4.6 节

### 函数对象

- 函数对象（也称为仿函数）是可以像普通函数一样被调用或呼叫的对象
- 提供重载operator()成员函数的类称为仿函数类，该类的对象称为仿函数
- 仿函数比函数更灵活，因为仿函数是对象，因此可以携带任意状态信息
- 仿函数非常有用，尤其是在泛型编程中
- 如我们稍后将看到，标准库大量使用仿函数

### 仿函数示例：小于

```cpp
struct LessThan { // Functor class
    bool operator()(double x, double y) {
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

### 第 2.5 节 模板

- **泛型编程**：以待指定类型为基础编写的算法（即，算法在适用于满足仅一些非常基本约束的任何类型这一意义上是泛型的）
- 模板有助于泛型编程
- 极其重要的语言特性
- 避免代码重复
- 可生成高度高效且可定制的代码
- 促进代码复用
- C++ 标准库大量使用模板（实际上，标准库的大部分由模板组成）
- 许多其他库也大量使用模板（例如，CGAL、Boost）

#### 第 2.5.1 节 函数模板

- 考虑以下函数：

```cpp
int max(int x, int y)
{return x > y ? x : y;}

double max(double x, double y)
{return x > y ? x : y;}

// more similar-looking max functions...
```

- 上述每个函数都具有相同的一般形式；即，对于某个类型 T，我们有：

```cpp
T max(T x, T y)
{return x > y ? x : y;}
```

- 最好是不必反复输入、调试、测试和维护几乎相同的代码
- 实际上，希望代码能够对类型 T 进行参数化

- 函数模板是由一个或多个参数参数化的函数系列
- 每个模板参数可以是：非类型（例如，整型常量）、类型、模板或参数包（在可变参数模板的情况下）
- 模板函数的语法一般形式为：
  `template <parameter_list> function_declaration`
- parameter_list：模板函数所依赖的参数
- function_declaration：函数声明或定义
- 类型参数由 `class` 或 `typename` 关键字指定
- 模板参数由 `template` 关键字指定
- 模板模板参数必须使用 `class` 关键字
- 非类型参数由其类型指定（例如，`bool`、`int`）
- 示例：

```cpp
// declaration of function template
template <class T> T max(T x, T y);
// definition of function template
template <class T> T max(T x, T y)
{return x > y ? x : y;}
```

### 函数模板（续）

- 要显式标识模板的特定实例，请使用语法：function<parameters>
- 示例：
- 对于函数模板声明：
- template <class T> T max(T x, T y);
- max<int> 指的是 int max(int, int)
- max<double> 指的是 double max(double, double)

- 编译器仅在实例化（即使用）函数模板时才为其生成代码
- 因此，函数模板的定义必须在其实例化处可见
- 因此，函数模板定义通常出现在头文件中
- 模板代码只需通过基本语法检查，除非实际实例化

```cpp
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

- 重载解析按以下顺序进行：
- 1. 在（非模板）函数中查找带有零个或多个平凡转换的精确匹配；如果找到，则调用它
- 2. 查找函数模板，从中可以生成可用零个或多个平凡转换进行精确匹配调用的函数；如果找到，则调用它
- 3. 对函数尝试普通重载解析；如果找到函数，则调用它；否则，调用出错

- 在每个步骤中，如果找到多个匹配，则调用存在歧义并出错
- 仅在精确匹配的情况下才使用模板函数，除非显式强制
- 示例：

```cpp
template <class T>
T max(T x, T y) {return x > y ? x : y;}

void func(int i, int j, double x, double y) {
    double z = max(x, y); // calls max<double>
    int k = max(i, j); // calls max<int>
    z = max(i, x); // ERROR: no match
    z = max<double>(i, x); // calls max<double>
}
```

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

- 在上述示例中，名称 std::cout 和 std::endl 是限定的，而 main、argc、argv 和 i 不是限定的

- 依赖名称是依赖于模板参数的名称
- 示例：

```cpp
template <class T>
void func(const T& x) {
    int i = T::magicValue;
    // ...
}
```

- 名称 T::magicValue 是依赖名称

- 为避免任何潜在歧义，除非使用 **typename** 关键字，否则编译器将自动假设限定依赖名称不指定类型
- 必须在指定类型的限定依赖名称之前使用 **typename**
- 在以下示例中，请注意 **typename** 关键字的用法：

```cpp
1 #include <vector>
2
3 template <class T>
4 void func(const T& x) {
5     std::vector<T> v(42, x);
6     // std::vector<T>::const_iterator is
7     // qualified dependent name
8     for (typename std::vector<T>::const_iterator i =
9         v.begin(); i != v.end(); ++i) {
10        // std::vector<T>::value_type is
11        // qualified dependent name
12        typename std::vector<T>::value_type x = *i;
13        // ...
14    }
15    // ...
16 }
```

### 为何需要 typename

```cpp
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

```cpp
1 // templates_1_0.cpp
2
3 #include <iostream>
4 #include <complex>
5 #include "templates_1_1.hpp"
6
7 int main() {
8     std::complex<double> a(0.0, 1.0);
9     auto b = square(a);
10    std::cout << b << '\n';
11
12 }
```

```cpp
1 // templates_1_1.hpp
2
3 template <class T>
4 T square(const T&);
```

```cpp
1 // templates_1_1.cpp
2
3 #include "templates_1_1.hpp"
4
5 template <class T>
6 T square(const T& x) {
7     return x * x;
8 }
```

#### 第 2.5.2 节 类模板

- 考虑几乎相同的复数类：

```cpp
class ComplexDouble {
public:
    ComplexDouble(double x = 0.0, double y = 0.0) : x_(x), y_(y) {}
    double real() const { return x_; }
    double imag() const { return y_; }
    // ...
private:
    double x_, y_; // real and imaginary parts
};
```

```cpp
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

- 上述两个类都是对类型 T 参数化的以下类的特例：

```cpp
template <class T>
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





## Class Templates

- 类模板是对一个或多个参数进行参数化的一组类
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 语法的一般形式为：
- `template <parameter_list> class_declaration`
- parameter_list：类的参数列表
- class_declaration：类/结构体声明或定义
- 示例：

```cpp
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

- 编译器仅在实例化（即使用）类模板时才生成代码
- 由于编译器仅在实例化类模板时才生成代码，因此模板定义在实例化点必须可见
- 因此，类模板代码通常放在头文件中
- 模板代码只需通过基本语法检查，除非实际实例化
- 与类模板相关的编译错误通常非常长且难以解析（尤其是当模板类具有参数为模板类的情况，而这些模板类又具有参数为模板类，依此类推）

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

- 类模板参数可以有 *默认值*
- 示例：

```cpp
template <class T = int, unsigned int size = 2>
struct MyArray {
    T data[size];
};

MyArray<> a; // MyArray<int, 2>
MyArray<double> b; // MyArray<double, 2>
MyArray<double, 10> b; // MyArray<double, 10>
```

## Qualified Dependent Names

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

template <template <class, class> class Container,
typename Value>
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

#### Section 2.5.3

### Variable Templates

- 变量模板是对一个或多个参数进行参数化的一组变量
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 虽然不如函数模板和类模板常用，但变量模板在某些情况下非常有用
- 语法的一般形式为：
- `template <parameter_list> variable_declaration`
- parameter_list：变量模板的参数列表
- variable_declaration：变量声明或定义
- 示例：

```cpp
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
    std::cout
        << pi<int> << '\n'
        << pi<float> << '\n'
        << pi<double> << '\n'
        << pi<long double> << '\n'
        << pi<std::complex<float>> << '\n'
        << pi<std::complex<double>> << '\n'
        << pi<std::complex<long double>> << '\n';
}
```

#### Section 2.5.4

### Alias Templates

- 别名模板是对一个或多个参数进行参数化的一组类型
- 每个模板参数可以是：非类型（例如，积分常量）、类型、模板或参数包（在可变模板的情况下）
- 语法的一般形式为：
- `template <parameter_list> alias_declaration`
- parameter_list：别名模板的参数列表
- alias_declaration：别名声明（即使用 **using**）
- 示例：

```cpp
template <class Value,
class Alloc = std::allocator<Value>>
using GreaterMultiSet =
std::multiset<Value, std::greater<Value>, Alloc>;

GreaterMultiSet<int> x{4, 1, 3, 2};
```

```cpp
#include <iostream>
#include <set>

// alias template for set that employs std::greater for
// comparison
template <typename Value,
typename Alloc = std::allocator<Value>>
using GreaterSet = std::set<Value,
std::greater<Value>, Alloc>;

int main() {
	std::set<int> x{1, 4, 3, 2};
	GreaterSet<int> y{1, 4, 3, 2};
	for (auto i : x) {
		std::cout << i << '\n';
	}
	std::cout << '\n';
	for (auto i : y) {
		std::cout << i << '\n';
	}
}
```

#### Section 2.5.5

### Variadic Templates

- 语言提供指定可接受可变数量参数的模板的能力
- 可接受可变数量参数的模板称为可变模板
- 别名模板、类模板、函数模板和变量模板都可以是可变的
- 可变数量的参数通过使用所谓的参数包来指定
- 参数包是接受（即作为占位符）零个或多个参数（同一种类）的参数
- 参数包用于模板的参数列表中，以允许可变数量的模板参数
- 省略号（即“...”）在与参数包相关的各种上下文中使用
- 模板参数列表中，模板参数类型指示符后的省略号将该参数指定为参数包
- 参数包参数后的省略号以上下文相关的方式展开参数包

### Parameter Packs

- 名为 Args 且包含类型为 type（例如，bool、int、unsigned int）的元素的非类型模板参数包的语法：

```
type... Args
```

- 示例：

```cpp
template <int... Is> /* ... */
```

`Is` 是（非类型）模板参数包，对应于零个或多个类型为 `int` 的（编译时常量）值

- 名为 Args 的类型模板参数包的语法：

```
typename... Args
```

或等价地

```
class... Args
```

- 示例：

```cpp
template <typename... Ts> /* ... */
```

```cpp
template <class... Ts> /* ... */
```

`Ts` 是（类型）模板参数包，对应于零个或多个类型

- 名为 `Args` 的模板模板参数包的语法：
  - `template <parameter_list> typename... Args`（C++17）
  - 或等价地
  - `template <parameter_list> class... Args`

- 示例：
  - `template <template <class T> class... Ts>`
  - `/* ... */`
- `Ts` 是（模板）模板参数包，对应于零个或多个模板

- 名为 `args` 且其元素类型与类型模板参数包 `Args` 的元素对应的函数参数包的语法：
  - `Args... args`

- 示例：
  - `template <class... Ts> void func(Ts... args);`
- `args` 是（函数）参数包，对应于零个或多个函数参数，其类型与类型参数包 `Ts` 的元素对应





## 参数包（续 2）

- 在模板参数**无法推导**的上下文中（例如，主类模板），*仅最后一个*模板参数可以是参数包

- 在模板参数**可以推导**的上下文中（例如，函数模板和类模板偏特化），模板参数包*不必是最后一个*模板参数

- 示例：

```cpp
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

- **参数包展开**：将包展开为其组成元素

- 表达式 *模式* 的参数包展开语法，其中必须包含参数包：
  - *模式*...

```cpp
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

## 可变参数模板示例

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

## 参数包展开

- 参数包展开允许在以下上下文中使用：
  - 函数调用运算符的括号内
  - 模板实参列表中
  - 函数参数列表中
  - 模板参数列表中
  - 类声明中的基类说明符
  - 成员初始化列表
  - 花括号初始化列表
  - lambda 捕获列表
  - 折叠表达式（C++17）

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
}
/* Output:
The answer is 42.
*/
```

## 可变参数函数模板：maximum

```cpp
#include <type_traits>
#include <string>
#include <cassert>

using namespace std::string_literals;

template <typename T>
T maximum(const T& a) {return a;}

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

## 带模板模板参数的可变参数函数模板：print_container

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <set>

template <template <class, class...>
class ContainerType, class ValueType, class... Args>
bool print_container(const ContainerType<ValueType, Args...>&
c) {
    for (auto i = c.begin(); i != c.end();) {
        std::cout << *i;
        if (++i != c.end()) {std::cout << ' ';}
    }
    std::cout << '\n';
    return bool(std::cout);
}

int main() {
    std::vector<int> vi{1, 2, 3, 4, 5};
    std::set<int> si{5, 4, 3, 2, 1};
    std::set<std::string> ss{"world", "hello"};
    print_container(vi);
    print_container(si);
    print_container(ss);
}
```

```cpp
#include <iostream>
#include <cstdlib>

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
    for (auto i : int_array<1, 2, 4, 8>) {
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

## 折叠表达式（C++17）

- 可能希望对参数包中的所有元素应用二元运算符（如 +）

- 折叠表达式通过二元运算符将参数包归约（即折叠）

- op：二元运算符

- E：包含未展开参数包的表达式

- I：不包含未展开参数包的表达式

| 折叠 | 语法 | 展开 |
| :--- | :--- | :--- |
| 一元左 | (... op E) | ((E1 op E2) op ...) op EN |
| 一元右 | (E op ...) | E1 op (... op (EN-1 op EN)) |
| 二元左 | (I op ... op E) | (((I op E1) op E2) op ...) op EN |
| 二元右 | (E op ... op I) | E1 op (... op (EN-1 op (EN op I))) |

- 空参数包的一元折叠：

| 运算符 | 空参数包的值 |
| :--- | :--- |
| && | true |
| || | false |
| , | void() |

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
}

/* Output:
The answer is 42.
*/
```

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

template <class... Args>
auto sum(Args... args) {
    return (... + args);
}

int main() {
    auto x = sum(42.5, -1.0, 0.5f);
    auto y = sum("The "s, "answer "s, "is "s);
    std::cout << y << x << ".\n";
}

/* Output:
The answer is 42.
*/
```



## 不使用折叠表达式的打印示例

```cpp
#include <iostream>
#include <string>

using namespace std::string_literals;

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
}

/* Output:
The answer is 42.
*/
```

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
}

/* Output:
The answer is 42.
*/
```

## 折叠表达式示例：All/Any/One/Even

```cpp
#include <cassert>

template <class... Args>
bool all(Args... args)
{ return (... && args); }

template <class... Args>
bool any(Args... args)
{ return (... || args); }

template <class... Args>
bool one(Args... args)
{ return (0 + ... + args) == 1; }

template <class... Args>
bool even(Args... args)
{ return (1 + ... + args) % 2; }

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

#### 第 2.5.6 节

## 模板特化

- 有时为特定模板参数选择提供模板的定制版本是可取的
- 模板的定制版本可以通过称为**模板特化**的语言特性来指定
- 两种特化：显式和偏特化
- **显式特化**（较非正式地称为全特化）：所有模板参数都固定的模板的定制版本
- **偏特化**：仅部分模板参数固定的模板的定制版本
- 类模板、函数模板和变量模板都可以特化
- 别名模板不能特化
- 类模板和变量模板可以偏特化或显式特化
- 函数模板只能显式特化（不能偏特化）

## 显式特化

- 显式特化的语法：
  `template <> declaration`

- _declaration_：模板实体（例如，函数、类、变量）的声明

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

- 类模板偏特化的语法：
  ```
  template <parameter_list> class_key
  class_name <argument_list> declaration
  ```

- 变量模板偏特化的语法：
  ```
  template <parameter_list> type_name
  variable_name <argument_list> declaration
  ```

- class_key：class 或 struct 关键字（用于类模板）

- class_name：正在被特化的类（用于类模板）

- type_name：变量的类型（用于变量模板）

- variable_name：正在被特化的变量（用于变量模板）

- argument_list：模板实参列表

- declaration：模板实体（例如，类、变量）的声明

- 示例：
  ```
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
std::ostream& printPointee(
    std::ostream& out, const T* p)
{return out << *p << '\n';}

// specialization
template <>
std::ostream& printPointee<void>(
   std::ostream& out, const void* p)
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

## 偏特化的类模板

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

## 偏特化的类模板：std::vector

- std::vector 类使用特化
- 考虑类型为 T 的元素的 vector
- 存储元素最自然的方式是作为 T 的数组
- 如果 T 是 bool，这种方法内存利用率非常低，因为每个 bool 对象需要一个字节的存储空间
- 如果 T 是 bool，使用 unsigned char 数组并将多个 bool 对象打包到每个字节中会内存高效得多
- std::vector 通过为 T 为 bool 的情况提供（偏）特化来实现这一点
- std::vector 的基础模板声明及其当 T 为 bool 时的偏特化如下：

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
constexpr bool is_void_v = false;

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

## 偏特化的变量模板：quotient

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





#### Section 2.5.7 杂项

### 重载解析与替换失败

- 在为重载解析创建候选集（函数集）时，该集合中的部分或全部候选项可能是使用模板参数替换相应模板形参后实例化的模板的结果
- 将模板参数替换为相应模板形参的过程可能导致无效代码，称为替换失败
- 替换失败不被视为错误
- 相反，替换失败仅导致重载从候选集中移除
- 此行为通常被称为“替换失败不是错误（SFINAE）”
- 如果替换失败被视为错误，这将给程序员带来沉重负担，以避免在使用函数模板时出现编译错误
- SFINAE行为常被用于模板元编程

### 替换失败的几种类型

- 尝试实例化包含长度不同的多个参数包的展开包
- 尝试创建元素类型为 **void**、函数类型、引用类型或抽象类类型的数组
- 尝试创建大小为零或负数的数组
- 尝试在限定名称中使用不是类或枚举类型的类型
- 尝试在限定ID的嵌套名称说明符中使用类型，当类型不包含指定成员时，或
  - 指定成员在需要类型的地方不是类型
  - 指定成员在需要模板的地方不是模板
  - 指定成员在需要非类型的地方不是非类型
- 尝试创建指向引用类型的指针
- 尝试创建指向 **void** 的引用
- 尝试创建指向T的成员指针，当T不是类类型时
- 尝试为非类型模板参数提供无效类型
- 尝试在模板参数表达式或函数声明中使用的表达式中执行无效转换
- 尝试创建参数类型为 **void** 或返回类型为函数类型或数组类型的函数类型
- 尝试创建参数类型或返回类型为抽象类的函数类型

- 为了更方便地利用SFINAE，提供了类模板 `std::enable_if` 和别名模板 `std::enable_if_t`

- 类模板 enable_if 的声明：
  ```
  template <bool B, class T = void>
  struct enable_if;
  ```

- 如果 B 为 true，类具有定义为 T 的成员类型 type；否则，类没有 type 成员

- enable_if 的可能实现：
  ```
  1 template <bool B, class T = void>
  2 struct enable_if {};
  3
  4 template <class T>
  5 struct enable_if<true, T> {
  6     typedef T type;
  7 };
  ```

- 别名模板 enable_if_t 的声明：
  ```
  template <bool B, class T = void>
  using enable_if_t = typename enable_if<B, T>::type;
  ```

- 如果 enable_if_t 的第一个参数为 false，将导致替换失败

```cpp
#include <iostream>
#include <type_traits>
#include <cmath>

// integral version (uses left shift)
template <class T>
std::enable_if_t<std::is_integral<T>::value, T>
mult_by_pow_2(T x, unsigned int n) {
    std::cerr << "integral version\n";
    return x << n;
}

// floating-point version (uses pow)
template <class T>
std::enable_if_t<std::is_floating_point<T>::value, T>
mult_by_pow_2(T x, unsigned int n) {
    std::cerr << "floating-point version\n";
    return x * std::pow(2.0, n);
}

int main() {
    std::cout << mult_by_pow_2(2, 2) << '\n';
    // will call integral version
    std::cout << mult_by_pow_2(0.5, 4) << '\n';
    // will call floating-point version
}
```

#### Section 2.5.8 参考文献

- 1. D. Vandevoorde 和 N. M. Josuttis. *C++ 模板：完全指南*. Addison Wesley, 2002.
- 2. P. Sommerlad. *可变参数和变量模板*. *Overload*, 126:14–17, 2015年4月. 可在线查阅 http://accu.org/index.php/journals/2087.
- 3. A. Sutton. *概念介绍*. *Overload*, 129:4–8, 2015年10月. 可在线查阅 http://accu.org/index.php/journals/2157.
- 4. A. Sutton. *定义概念*. *Overload*, 131:4–8, 2016年2月. 可在线查阅 http://accu.org/index.php/journals/2198.
- 1. Peter Sommerlad. C++11/C++14 中的可变参数模板：简介，CppCon, Bellevue, WA, USA, 2015年9月19–25日. https://youtu.be/R1G3P5SRXCw.
- 2. Arthur O'Dwyer. 模板正常编程. CppCon, Bellevue, WA, USA, 2016年9月18–23日. https://youtu.be/vwrXHznaYLA 和 https://youtu.be/VIz6xBvwYd8. [此演讲分为两部分.]

### Section 2.6 Lambda 表达式

### Lambda 表达式的动机

- 函子类非常有用，尤其是在泛型编程中
- 编写函子类定义有些繁琐，尤其是当有许多此类类时
- 函子类都具有相同的一般结构（即，构造函数、函数调用运算符、零个或多个数据成员）
- 如果能在不需要显式编写函子类定义的情况下创建函子，那将很好
- Lambda 表达式为创建函子提供了紧凑的表示法
- 便利功能（Lambda 表达式并非根本性新事物，没有它们也能完成的事情，使用它们也无法从根本上做出新东西）

- Lambda 表达式包含：
  1. 引入符：方括号中的捕获列表
  2. 声明符：括号中的参数列表，后跟使用后置返回类型语法的返回类型
  3. 花括号中的复合语句
- 捕获列表指定要作为数据成员捕获的对象
- 声明符指定函数调用运算符的参数列表和返回类型
- 复合语句指定函数调用运算符的函数体
- 如果未指定声明符，默认为 ()
- 如果未指定返回类型，默认为 return 语句中表达式的类型，如果没有 return 语句则为 void
- 求值时，Lambda 表达式产生称为闭包的对象（本质上是一个函子）
- 示例：

```
[] (double x) ->int{return floor(x);}
[] (int x, int y){return x < y;}
[] {std::cout << "Hello, World!\n";}
```

- 闭包对象是无名的（临时对象）
- 闭包类型是无名的
- **operator**() 始终是内联的
- **operator**() 是 const 成员函数，除非使用了 **mutable** 关键字
- 如果没有捕获，闭包类型提供转换为函数指针的转换函数，该函数具有与闭包类型的函数调用运算符相同的参数和返回类型；返回的值是函数的地址，调用该函数与调用闭包类型的函数调用运算符效果相同（函数指针不与闭包对象的生命周期绑定）
- 尽管闭包中的 **operator**() 与普通函子的情况非常相似，但并非所有方面都相同（例如，闭包类型中的 **operator**() 成员无法访问闭包类型的 **this** 指针）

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

### 比较函子示例

```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

int main() {
    std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
    std::sort(v.begin(), v.end(),
              [](int x, int y) {return abs(x) < abs(y);});
    for (auto x : v) std::cout << x << '\n';
}
```

```cpp
#include <iostream>
#include <algorithm>
#include <cstdlib>
#include <vector>

struct abs_less {
    bool operator()(int x, int y) const
    {return abs(x) < abs(y);}
};

int main() {
    std::vector<int> v{-3, 3, 4, 0, -2, -1, 2, 1, -4};
    std::sort(v.begin(), v.end(), abs_less());
    for (auto x : v) std::cout << x << '\n';
}
```



## 捕获对象

- 局部变量仅在被捕获时可用；非局部变量始终可用
- 可以按值或按引用捕获
- 不同的局部变量可以以不同方式捕获
- 可以指定默认捕获模式
- 可以显式列出要捕获或不捕获的对象
- 显式列出所有要捕获的对象（在可行时）可能是明智的，以避免意外捕获对象（例如，由于拼写错误）
- 在成员函数中捕获类成员时，捕获 **this**
- **this** 的捕获必须按值进行

- std::transform 的一元版本将给定的一元运算符应用于由一对迭代器指定的范围中的每个元素，并将结果写入由另一个迭代器指定的位置
- std::transform 的定义通常类似于：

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
                   [m](int x){return x % m;});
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
    int operator()(int x) const {return x % m;}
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
    int operator()(int x) const {return x % m;}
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

- 生成仿函数大约需要 8.5 行代码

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
- 生成仿函数大约需要 0.5 行代码

- std::for_each 将给定的函数/仿函数应用于由一对迭代器指定的范围中的每个元素
- std::for_each 的定义通常类似于：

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

## 产品示例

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

- 生成仿函数大约需要 8.5 行代码

## 产品示例：使用 Lambda 表达式

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> v{2, 3, 4};
    int prod = 1;
    std::for_each(v.begin(), v.end(),
        [&prod](int x)->void{prod *= x;});
    std::cout << prod << '\n';
}
```

- prod 按引用捕获
- 生成仿函数大约需要 1 行代码

## 捕获的更多变体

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

## 泛化 Lambda 捕获

- 可以在闭包类型中为捕获对象指定名称
- 可以捕获表达式的结果（例如，为了执行移动而不是复制，或向闭包类型添加任意新状态）

```cpp
int a = 1;
auto f = [x = a]() {return x;};
```

```cpp
std::vector<int> v(1000, 1);
auto f = [v = std::move(v)]() ->
const std::vector<int>& {return v;};
```

```cpp
#include <iostream>

int main() {
    int x = 0;
    int y = 1;
    auto f = [&count = x, inc = y + 1]() {
        return count += inc;
    };
    std::cout << f() << ',';
    std::cout << f() << '\n';
}

// output: 2 4
```

## 泛型 Lambda 表达式

- 可以允许编译器推断 Lambda 函数参数的类型
- 生成带有模板函数调用运算符的闭包类型
- Lambda 表达式参数声明子句中每个 **auto** 出现对应一个模板类型参数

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
    auto operator()(T x, U y) {return x + y;};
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
    [](auto i, auto j) {return i > j;});
  std::for_each(v.begin(), v.end(),
    [](auto i) {std::cout << i << '\n';});
}
```

- 闭包类型未命名的事实在需要引用闭包类型时会造成复杂性
- 有用的语言特性：**auto, decltype**
- 有用的库特性：`std::function`
- 可以使用 **auto** 或 `std::function` 存储闭包
- 不捕获的闭包可以通过赋值给函数指针来“存储”

```cpp
#include <iostream>
#include <functional>
std::function<double(double)> linear(double a, double b) {
    return [](double x){return a * x + b;};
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
            ' ' << h(x) << ' ' << (*u)(x) << '\n';
    }
}
```

- 对 f 应用函数调用运算符比对 g 和 h 慢得多
- 使用 std::function 时，被调用函数可能无法内联
- 直接使用仿函数（通过函数调用运算符）时，内联的可能性很大
- 存储闭包时优先使用 auto 而非 std::function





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

- operator() 被声明为 const 成员函数，除非使用了 mutable 关键字
- const 成员函数不能修改（非静态）数据成员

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

- 注意 s 不是默认构造的
- 由于闭包类型不可默认构造，以下代码将失败：
  std::set<int*, decltype(cmp)> s;
- 注意使用 decltype 来指定函子的类型

```cpp
#include <iostream>
#include <vector>
#include <functional>

std::vector<int> vec{2000, 4000, 6000, 8000, 10000};
std::function<int(int)> func;

void do_stuff()
{
    int modulus = 10000;
    func = [](int x){return x % modulus;};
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

- 上述代码存在非常严重的错误；错误是什么？

### 悬空引用

- 如果某些对象按引用捕获，闭包可能持有悬空引用
- 程序员有责任避免此类问题
- 如果不会导致性能问题，可能建议按值捕获（以避免悬空引用问题）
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

- 在 SPLEL 软件中，三角形扫描转换由 scan_triangle 模板函数执行
- 声明：

```cpp
template <class T, class F>
void scan_triangle(T a_x, T a_y, T b_x, T b_y,
                   T c_x, T c_y, unsigned mask, F scan_line);
```

- scan_line 是用于处理三角形内单个水平扫描线的函子
- scan_line 的签名为：

```cpp
void scan_line(T y, T x_min, T x_max,
               unsigned left_mask, unsigned right_mask,
               unsigned mid_mask);
```

## 第 2.6.1 节

### 参考文献

Herb Sutter. 无处不在的 Lambda，专业开发者大会 (PDC)，美国华盛顿州雷德蒙德，2010 年 10 月 27–29 日。

Herb Sutter. C++0x Lambda 函数，西北 C++ 用户组 (NWCPP)，美国华盛顿州雷德蒙德，2011 年 5 月 18 日。https://vimeo.com/23975522。

### 第 2.7 节

### 类和继承

#### 第 2.7.1 节

### 派生类和类层次结构

- 有时，希望表达类之间的共性
- 希望通过添加新成员或替换（即隐藏/重写）现有成员，从现有类创建新类
- 可以通过称为继承的语言特性实现
- 生成带有已存在类所有成员的新类，但特殊成员函数（即构造函数、赋值运算符和析构函数）除外
- 新类称为派生类，原始类称为基类
- 派生类被认为从基类继承
- 可以向派生类添加新成员（基类中不存在的成员）
- 可以用新版本隐藏或重写基类中的成员函数
- 指定派生类的语法：
  `class derived_class : base_class_specifiers`
- derived_class 是派生类的名称；base_class_specifiers 提供基类信息

### 派生类（续）

- 可以通过明确标识类之间的关系来更清晰地表达意图
- 可以通过利用现有代码来促进代码复用
- 接口继承：允许通过公共基类提供的接口，使不同的派生类可以互换使用
- 实现继承：通过共享基类提供的功能来节省实现工作

```cpp
1 #include <string>
2
3 class Person {
4 public:
5     Person(const std::string& family_name,
6            const std::string& given_name) :
7        family_name_(family_name), given_name_(given_name) {}
8     std::string family_name() const {return family_name_;}
9     std::string given_name() const {return given_name_;}
10    std::string full_name() const
11    {return family_name_ + ", " + given_name_;}
12    // ...
13 private:
14    std::string family_name_;
15    std::string given_name_;
16 };
```

```cpp
#include <string>

class Student {
public:
    Student(const std::string& family_name,
        const std::string& given_name) :
        family_name_(family_name), given_name_(given_name) {
        // NEW
    }
    std::string family_name() const {return family_name_;}
    std::string given_name() const {return family_name_;}
    std::string full_name() const
    {return family_name_ + ", " + given_name_;}
    std::string student_id() {return student_id_;} // NEW
private:
    std::string family_name_;
    std::string given_name_;
    std::string student_id_; // NEW
};
```

```cpp
// include definition of Person class here

class Student : public Person {
public:
    Student(const std::string& family_name,
            const std::string& given_name,
            const std::string& student_id) :
        Person(family_name, given_name),
        student_id(student_id) {}
    std::string student_id() {return student_id;}
private:
    std::string student_id;
};
```

### 完整继承示例

```cpp
1 #include <string>
2
3 class Person {
4 public:
5     Person(const std::string& family_name,
6            const std::string& given_name) :
7        family_name_(family_name), given_name_(given_name) {}
8     std::string family_name() const {return family_name_;}
9     std::string given_name() const {return given_name_;}
10    std::string full_name() const
11    {return family_name_ + ", " + given_name_;}
12
13    // ... (including virtual destructor)
14 private:
15    std::string family_name_;
16    std::string given_name_;
17 };
18
19 class Student : public Person {
20 public:
21    Student(const std::string& family_name,
22            const std::string& given_name,
23            const std::string& student_id) :
24    Person(family_name, given_name),
25    student_id_(student_id) {}
26    std::string student_id() {return student_id;}
27 private:
28    std::string student_id_;
29 };
```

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

![](img/c86dde5803a22b036ed54d757bc4f205_368_0.png)

- 类定义：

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

- 继承图：

![](img/c86dde5803a22b036ed54d757bc4f205_369_0.png)

Employee、Student 和 Alumnus 中的每一个都是 Person；Faculty 和 Staff 中的每一个都是 Employee；Undergrad 和 Grad 中的每一个都是 Student。





## 成员访问说明符：protected

- 此前，已为类成员引入了 **公共** 和 **私有** 访问说明符

- 在继承的上下文中，另一个访问说明符变得相关，即 **受保护**

- 类中受保护部分声明的成员只能由以下内容访问：
  - 该类的成员函数和友元；以及
  - 由 *派生类* 的成员函数和友元访问

- 受保护成员用于为派生类的开发者提供访问基类某些内部工作机制的权限，而无需将这些内部机制暴露给所有人

- 通常，为数据成员使用受保护访问是个坏主意（原因与为数据成员使用公共访问通常是个坏主意类似）

- 受保护访问通常用于函数成员

## 继承类型

- 就访问保护而言，有三种继承类型：公共、受保护和私有

- 这三种继承类型在从基类继承的成员在派生类中的可访问性方面有所不同

- 基类的私有部分在派生类中始终不可访问，无论使用公共、受保护还是私有继承

- 如果不是这样，所有访问保护都可以简单地通过使用继承来绕过

- 派生类中可访问成员的访问说明符选择如下：

| 基类中的访问说明符 | Public 继承 | Protected 继承 | Private 继承 |
| :--- | :--- | :--- | :--- |
| public | public | protected | private |
| protected | protected | protected | private |
| private | inaccessible | inaccessible | inaccessible |

- 对于 struct，默认为公共继承

- 对于 class，默认为私有继承

- 公共继承和受保护/私有继承有不同的用例，稍后将会看到

## 继承与成员访问示例

```cpp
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

```cpp
class Base {
public:
    void func_1();
protected:
    void func_2();
private:
    int x_;
};

class Derived : public Base {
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
    Derived d;
    d.func_1(); // OK
    d.func_2(); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

```cpp
class Base {
public:
    void func_1 ();
protected:
    void func_2 ();
private:
    int x_;
};

class Derived : protected Base {
public:
    void func_3 () {
        func_1 (); // OK
        func_2 (); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4 () { func_2 (); } // OK
};

int main () {
    Derived d; // OK: defaulted constructor is public
    d.func_1 (); // ERROR: inaccessible
    d.func_2 (); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

```cpp
class Base {
public:
    void func_1 ();
protected:
    void func_2 ();
private:
    int x_;
};

class Derived : private Base {
public:
    void func_3 () {
        func_1 (); // OK
        func_2 (); // OK
        x_ = 0; // ERROR: inaccessible
    }
};

struct Widget : public Derived {
    void func_4 () { func_2 (); } // ERROR: inaccessible
};

int main () {
    Derived d; // OK: defaulted constructor is public
    d.func_1 (); // ERROR: inaccessible
    d.func_2 (); // ERROR: inaccessible
    d.x_ = 0; // ERROR: inaccessible
}
```

## Public 继承

- 公共继承是传统面向对象编程意义上的继承

- 公共继承建模 is-a 关系（即，派生类对象是基类对象）

- 最常见的继承形式

- 继承关系对所有代码可见

```cpp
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
    Person(family_name, given_name), student_id_(student_id);
    std::string student_id() const
    {return student_id_;}

private:
    std::string student_id_;
};
```

## Protected 和 Private 继承

- 受保护和私有继承不是传统面向对象编程意义上的继承（即，没有 is-a 关系）

- 实现继承的一种形式

- *以...实现* 关系（即，派生类对象以基类对象的方式实现）

- 在受保护继承的情况下，继承关系仅对派生类及其友元以及类本身及其友元可见

- 在私有继承的情况下，继承关系仅对类本身及其友元可见（不包括派生类及其友元）

- 除特殊情况外，通常不建议使用继承来实现组合

- 私有/受保护继承的一个良好用例是基于策略的设计，它利用空基类优化（EBO）

## 基于策略的设计示例：内存使用效率低下

```cpp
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

```cpp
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

## 继承与构造函数

- 默认情况下，构造函数不被继承

- 通常，派生类会引入基类中没有的新数据成员

- 由于基类构造函数无法初始化派生类数据成员，因此默认从基类继承构造函数是个坏主意（例如，可能导致数据成员未初始化）

- 但是，在某些情况下，基类构造函数可能足以初始化派生类对象

- 在这种情况下，可以使用 *using* 语句继承所有非特殊基类构造函数

- 特殊构造函数（即，默认、拷贝和移动构造函数）不能被继承

- 要通过 *using* 语句继承的构造函数仍可能被派生类中的构造函数隐藏

## 继承构造函数示例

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





```cpp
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

- 默认情况下，不继承赋值运算符（原因与构造函数情况类似）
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

- 对象构造期间，先构造其所有基类对象
- 构造顺序：
  - 1. 按类型定义中从左到右列出的基类对象
  - 2. 按类型定义中从上到下列出的数据成员
  - 3. 构造函数体
- 析构顺序是构造顺序的精确逆序，即：
  - 1. 析构函数体
  - 2. 按类型定义中从下到上列出的数据成员
  - 3. 按类型定义中从右到左列出的基类对象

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

## 在派生类中隐藏基类成员函数

可以在派生类中提供成员函数的新版本，以隐藏基类中的原始函数

```cpp
#include <iostream>
class Fruit {
public:
    void print() const {std::cout << "fruit\n";}
};
class Apple : public Fruit {
public:
    void print() const {std::cout << "apple\n";}
};
class Banana : public Fruit {
public:
    void print() const {std::cout << "banana\n";}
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

- 派生类对象始终包含基类子对象
- 给定派生类对象的引用或指针，可能希望找到对应基类对象的引用或指针
- 上行转换：将派生类指针或引用转换为基类指针或引用
- 上行转换允许我们将派生类对象视为基类对象
- 上行转换始终是安全的，因为不会导致类型不正确（因为每个派生类对象也是基类对象）
- 在公有继承情况下，可以不使用显式类型转换运算符进行上行转换
- 在保护继承或私有继承情况下，不能进行上行转换，除非使用 C 风格强制转换（这也可以绕过访问保护）
- 示例：

```cpp
class Base { /* ... */ };
class Derived : public Base { /* ... */ };
void func() {
    Derived d;
    Base* bp = &d;
}
```

## 下行转换

- 下行转换：将基类指针或引用转换为派生类指针或引用
- 下行转换允许我们强制将基类对象视为派生类对象
- 下行转换并不总是安全的（因为并非每个基类对象必然也是派生类对象）
- 只有在已知对象实际具有派生类型时才能进行下行转换（dynamic_cast 情况除外）
- 下行转换始终需要显式强制转换（非多态情况使用 static_cast，多态情况使用 dynamic_cast，任一情况可使用 C 风格强制转换）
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

## 上行转换示例

```cpp
class Base { /* ... */ };

class Derived : public Base { /* ... */ };

void func_1(Base& b) { /* ... */ }

void func_2(Base* b) { /* ... */ }

int main() {
    Base b;
    Derived d;
    func_1(b);
    func_1(d); // OK: Derived& upcast to Base&
    func_2(&b);
    func_2(&d); // OK: Derived* upcast to Base*
}
```

```cpp
#include <iostream>
#include <string>

class Person {
public:
    Person(const std::string& family, const std::string& given) :
        family_(family), given_(given) {}
    void print() const { std::cout << "person: " << family_ << ',' << given_ << '\n'; }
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

- 最好能让 `processPerson` 调用与函数参数 `p` 所引用对象的 *实际* 类型对应的 `print` 版本

- 对象切割（slicing）：将派生类对象复制或移动到基类对象（例如，在构造或赋值期间），在此过程中会丢失部分信息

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

- 函数不跨作用域重载
- 可以使用 *using* 语句将基类成员引入作用域以进行重载





```cpp
#include <iostream>

class Base {
public:
    double f(double d) const {return d;}
    // ...
};

class Derived : public Base {
public:
    int f(int i) const {return i;}
    // ...
};

int main()
{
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
    double f(double d) const {return d;}
    // ...
};

class Derived : public Base {
public:
    using Base::f; // bring Base::f into scope
    int f(int i) const {return i;}
    // ...
};

int main()
{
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
  - 在模板定义时
  - 在模板实例化时
- 在模板定义时，编译器解析模板并查找任何 *非依赖* 名称
- 非依赖名称查找的结果在模板的所有实例化中必须 *相同*（因为，按定义，非依赖名称不依赖于模板参数）
- 在模板实例化时，编译器查找任何 *依赖* 名称
- 依赖名称查找的结果在不同的模板实例化之间可能不同（因为，按定义，依赖名称依赖于模板参数）
- 两阶段名称查找可能与继承以有时会导致代码中出现意外问题的方式交互
- 可能需要添加 “this->” 或使用 *using* 语句来使名称成为依赖名称（否则它将是非依赖名称）

## 名称查找示例（错误代码）

```cpp
1 #include <iostream>
2
3 template <class T>
4 struct Base {
5     using Real = T;
6     Base(Real x_ = Real()) : x(x_) {}
7     void f() {std::cout << x << "\n";}
8     Real x;
9 };
10
11 template <class T>
12 struct Derived : Base<T> {
13     Derived(Real y_ = Real()) : y(y_) {}
14     // ERROR: Real (which is nondependent and looked up at
15     // template definition time) is assumed to be defined
16     // outside class
17     void g() {
18         x = y;
19         // ERROR: x assumed to be object outside class
20         f();
21         // ERROR: f assumed to be function outside class
22     }
23     Real y;
24 };
25
26 int main() {
27     Derived<double> w(0.0);
28     w.g();
29 }
```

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

#### 第 2.7.2 节

### 虚函数与运行时多态

### 运行时多态

- **多态** 是指在不同语境下为同一事物赋予不同含义的特性
- 发生在运行时的多态称为 **运行时多态**（也称为 **动态多态**）
- 在继承语境下，运行时多态的关键类型是多态函数调用（也称为动态分派）
- 当两个类之间存在继承关系时，对象引用或指针的类型可能与引用或指针所引用对象的实际动态（即运行时）类型不符
- 也就是说，类型 T 的引用或指针实际上可能引用类型 D 的对象，其中 D 是 T 的直接或间接派生类
- 通过指针或引用调用成员函数时，可能希望实际调用的函数由指针或引用所引用对象的 *动态* 类型决定
- 具有此属性的函数调用称为 **多态**

### 虚函数

- 在类层次结构语境下，多态函数调用通过使用虚函数实现
- 虚函数是具有多态行为的成员函数
- 当通过引用或指针调用虚函数时，实际调用的函数将由被引用对象的动态类型决定
- 要使成员函数成为虚函数，在函数声明中添加关键字 **virtual**
- 示例：

```cpp
class Base {
public:
    virtual void func(); // virtual function
    // ...
};
```

### 虚函数（续）

- 一旦函数被声明为虚函数，它将在所有派生类中 *自动* 成为虚函数，无论派生类中是否使用 **virtual** 关键字
- 因此，在派生类中无需重复 **virtual** 限定符（或许最好不要这样做）
- 虚函数必须在首次声明它的类中定义，除非是纯虚函数（稍后讨论）
- 派生类从其基类继承每个虚函数的定义，但可以用新定义覆盖每个虚函数
- 派生类中与基类虚函数具有相同名称和相同参数类型集的函数将覆盖基类的虚函数版本

### 虚函数示例

```cpp
#include <iostream>
#include <string>

class Person {
public:
    Person(const std::string& family, const std::string& given) :
        family_(family), given_(given) {}
    virtual void print() const {
        std::cout << "person: " << family_ << ',' << given_ << '\n';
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
        std::cout << "student: " << family_ << ',' << given_ << ',' << id_ << '\n';
    }
private:
    std::string id_; // student ID
};

void processPerson(const Person& p) {
    p.print(); // polymorphic function call
}

int main() {
    Person p("Ritchie", "Dennis");
    Student s("Doe", "John", "12345678");
    processPerson(p); // invokes Person::print
    processPerson(s); // invokes Student::print
}
```

- 查看派生类代码时，通常无法确定成员函数是否旨在覆盖基类（或其某个基类）中的虚函数
- 有时会导致错误：程序员期望成员函数覆盖虚函数，但该函数并非虚函数
- **override** 限定符用于指示成员函数预期覆盖父类中的虚函数；必须放在函数声明的末尾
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

### 覆盖控制：final 限定符

- 有时，可能希望防止在后续派生类中进一步覆盖虚函数
- 在虚函数声明中添加 **final** 限定符可防止该函数在任何后续派生类中被覆盖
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

## 构造函数、析构函数和虚函数

- 除极少数情况外，类层次结构中的析构函数需要是虚函数
- 否则，通过基类指针/引用调用析构函数只会销毁对象的基类部分，而派生类对象的其余部分将保持不变
- 通常，在构造函数或析构函数内部调用虚函数不是个好主意
- 对象的动态类型在构造过程中会发生变化，在销毁过程中又会发生变化
- 虚函数的最终覆盖函数将取决于在层次结构中的哪个位置进行虚函数调用
- 当构造函数/析构函数正在执行时，对象的类型正是该类型，永远不是从它派生的类型
- 虽然构造和销毁期间虚函数调用的语义有明确定义，但很容易编写出实际覆盖函数不是预期那样的代码（甚至可能是纯虚函数）

## 带有非虚析构函数的有问题代码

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
class Base {
public:
    Base() {}
    virtual ~Base() {} // virtual destructor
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
    delete bp; // invokes destructor polymorphically
}

int main() {
    process(new Base);
    process(new Derived);
}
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
- 可能希望防止从析构函数不是虚函数的类派生
- 防止派生有时还可以促进更好的编译器优化（例如，通过去虚拟化）
- 可能希望防止派生，以便对象可以安全地复制，而无需担心对象切割

- 在某些特殊情况下，语言允许放宽覆盖函数 f 的类型必须与其覆盖的虚函数 f 的类型相同的规则
- 特别是，放宽了返回类型必须相同的要求
- 允许派生类函数的返回类型是基类函数返回类型的派生类型（直接或间接）
- 这种返回类型的放宽更正式地称为协变返回类型
- 指针返回类型的情况：如果原始返回类型为 B*，覆盖函数的返回类型可以是 D*，前提是 B 是 D 的公共基类（即，可以返回更派生类型的指针）
- 引用返回类型的情况：如果原始返回类型为 B&（或 B&&），覆盖函数的返回类型可以是 D&（或 D&&），前提是 B 是 D 的公共基类（即，可以返回更派生类型的引用）
- 协变返回类型有时可以被利用以避免类型转换的需要

## 协变返回类型示例：克隆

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

- 有时希望要求派生类覆盖虚函数
- 纯虚函数：必须在每个派生类中覆盖的虚函数
- 要将虚函数声明为纯虚函数，在声明末尾添加 "= 0"
- 示例：

```cpp
class Widget {
public:
    virtual void doStuff() = 0; // pure virtual
    // ...
};
```

- 纯虚函数仍然可以定义，尽管可能仅在虚析构函数的情况下有用

## 抽象类

- 具有一个或多个纯虚函数的类称为抽象类
- 不能直接实例化抽象类的对象（只能将它们用作基类对象）
- 从抽象类派生的类不需要覆盖其所有纯虚方法
- 不覆盖抽象基类所有纯虚方法的类也将是抽象类
- 最常见的是，抽象类没有状态（即数据成员），并用于提供接口，这些接口可以被其他类继承
- 如果类没有纯虚函数但希望它是抽象类，可以将析构函数设为纯虚函数（但必须提供析构函数的定义，因为派生类会调用它）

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
    bool isPolygon() const override { return true; }
    float area() const override { return w_ * h_; }
private:
    float w_; // width of rectangle
    float h_; // height of rectangle
};

class Circle : public Shape {
public:
    Circle(float r) : r_(r) {}
    float area() const override { return M_PI * r_ * r_; }
    bool isPolygon() const override { return false; }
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
- **dynamic_cast** 可用于安全地对类的指针和引用执行类型转换
- 语法：**dynamic_cast**<T>(expr)
- 涉及的类型必须是 *多态* 的（即，至少有一个虚函数）
- 检查关于类型的运行时信息，以确定是否可以安全地执行转换
- 如果转换有效（即，expr 可以有效地转换为 T），则将 expr 转换为类型 T 并返回结果
- 如果转换无效，转换失败
- 如果 expr 是指针类型，失败时将返回 **nullptr**
- 如果 expr 是引用类型，失败时将抛出 `std::bad_cast` 异常（异常将在后面讨论）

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

- 通常，运行时多态在时间和内存方面都会带来运行时开销
- 在某些场景下，开销可能非常显著
- 通常，虚函数通过虚函数表实现
- 每个多态类都有一个虚函数表，包含指向该类所有虚函数的指针
- 每个多态类对象都有一个指向虚函数表的指针
- 存储虚函数表以及每个多态对象中指向该表的指针会产生内存开销
- 在大多数情况下，编译器无法内联虚函数调用，因为被调用的函数直到运行时才能确定
- 每次虚函数调用都通过指针进行，这会增加额外开销

- 当派生类型在编译时已知时，可能希望获得类似虚函数的行为，但又不希望产生运行时开销（通过在编译时而非运行时执行绑定）
- 可以通过一种称为奇异递归模板模式（CRTP）的技术实现
- 类 Derived 从使用 Derived 本身作为模板参数的类模板实例化派生而来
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
    enum Kind {RED, BLACK}; // kinds of nodes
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
    void process_red_node(TreeNode* node) { /* ... */ };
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

int main() {
    SpecialVisitor v;
}
```

```cpp
#include <cassert>

template<class Derived>
struct Comparisons {
    friend bool operator==(const Comparisons<Derived>& x,
                    const Comparisons<Derived>& y) {
        const Derived& xr = static_cast<const Derived&>(x);
        const Derived& yr = static_cast<const Derived&>(y);
        return !(xr < yr) && !(yr < xr);
    }
    // operator!= and others
};

class Widget : public Comparisons<Widget> {
public:
    Widget(bool b, int i) : b_(b), i_(i) {}
    friend bool operator<(const Widget& x, const Widget& y)
    {return x.i_ < y.i_;}
private:
    bool b_;
    int i_;
};

int main() {
    Widget w1(true, 1);
    Widget w2(false, 1);
    assert(w1 == w2);
}
```

```cpp
#include <iostream>
#include <cstdint>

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

#### 第 2.7.3 节

### 多重继承与虚拟继承

### 多重继承

- 语言允许派生类从多个基类继承
- 多重继承（MI）：从多个基类派生
- 虽然多重继承并非大多数问题的最佳解决方案，但确实有一些令人信服的用例
- 一个令人信服的用例是通过从没有数据成员的抽象基类派生来继承接口
- 当被滥用时，多重继承可能导致非常晦涩难懂的代码
- 在多重继承场景中，可能会出现命名歧义
- 例如，如果类 `Derived` 从类 `Base1` 和 `Base2` 继承，而这两个类都有一个名为 `x` 的成员，那么在某些上下文中名称 `x` 可能会产生歧义
- 可以使用作用域解析运算符来解决歧义名称

### 歧义解决示例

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

- 使用多重继承可能会导致所谓的“可怕的菱形”场景
- 可怕的菱形继承模式具有以下形式：

![](img/c86dde5803a22b036ed54d757bc4f205_432_0.png)

- 类 D 将有 *两个* 类 A 的子对象，因为类 D（间接地）从类 A 继承了两次
- 如上述情况可能并不理想，并且通常是设计不佳的迹象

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

- 使用多重继承时，可能希望确保基类对象只有一个实例出现在派生类对象中
- 虚拟基类：即使从多个路径派生，在派生类中也只被包含一次的基类
- 虚拟继承：当派生类从虚拟基类继承时
- 虚拟继承可以用于避免类似可怕的菱形模式的情况
- 构造顺序：虚拟基类首先按深度优先从左到右遍历基类图进行构造，其中从左到右指的是基类名称出现的顺序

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



#### 第 2.7.4 节

## 参考文献

1. N. Meyers. C++ 空基类优化。Dr. Dobb's Journal, 1997 年 8 月。可在线查阅 http://www.cantrip.org/emptyopt.html。

2. J. O. Coplien. 奇异递归模板模式。C++ Report，第 24–27 页，1995 年 2 月。

3. S. Meyers. 在 C++ 中计数对象。C++ User's Journal, 1998 年 4 月。可在线查阅 http://www.drdobbs.com/cpp/counting-objects-in-c/184403484。

4. A. Nasonov. 奇异递归模板模式的更好封装。Overload，70:11–13，2005 年 12 月。

### 第 2.8 节

## C++ 标准库

- C++ 标准库提供了大量功能（比 C 标准库多几个数量级）
- 使用 std 命名空间（以避免命名冲突）
- 值得花精力熟悉库中的所有功能，以避免不必要地编写代码

- 功能可以分为以下子库：
  1. 语言支持库（例如，异常、内存管理）
  2. 诊断库（例如，断言、异常、错误代码）
  3. 通用实用程序库（例如，函数对象、日期/时间）
  4. 字符串库（例如，C++ 和 C 风格字符串）
  5. 本地化库（例如，日期/时间格式化和解析、字符分类）
  6. 容器库（例如，序列容器和关联容器）
  7. 迭代器库（例如，流迭代器）
  8. 算法库（例如，搜索、排序、合并、集合操作、堆操作、最小值/最大值）
  9. 数值库（例如，复数、数学函数）
  10. 输入/输出（I/O）库（例如，流）
  11. 正则表达式库（例如，正则表达式匹配）
  12. 原子操作库（例如，原子类型、内存栅栏）
  13. 线程支持库（例如，线程、互斥量、条件变量、future）

## 语言支持库

| 头文件 | 描述 |
| :--- | :--- |
| cstdlib | 运行时支持，类似于 C 中的 stdlib.h（例如，exit） |
| limits | 基本类型的属性（例如，numeric_limits） |
| exception | 异常处理支持（例如，set_terminate, current_exception） |
| initializer_list | initializer_list 类模板 |

## 诊断库

| 头文件 | 描述 |
| :--- | :--- |
| cassert | 断言（例如，assert） |
| stdexcept | 预定义异常类型（例如，invalid_argument, domain_error, out_of_range） |

## 通用实用程序库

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

## 常用头文件（续 2）

## 容器、迭代器和算法库

| 头文件 | 描述 |
| :--- | :--- |
| array | array 类 |
| vector | vector 类 |
| deque | deque 类 |
| list | list 类 |
| set | set 类（即 set, multiset） |
| map | map 类（即 map, multimap） |
| unordered_set | unordered set 类（即 unordered_set, unordered_multiset） |
| unordered_map | unordered map 类（即 unordered_map, unordered_multimap） |
| iterator | 迭代器（例如，reverse_iterator, back_inserter） |
| algorithm | 算法（例如，min, max, sort） |

## 数值库

| 头文件 | 描述 |
| :--- | :--- |
| `cmath` | C 数学库，类似于 C 中的 `math.h`（例如，sin, cos） |
| `complex` | 复数（例如，complex） |
| `random` | 随机数生成（例如，uniform_int_distribution, uniform_real_distribution, normal_distribution） |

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
| atomic | 原子类型（例如，atomic） |
| thread | 线程（例如，thread） |
| mutex | 互斥量（例如，mutex, recursive_mutex, timed_mutex） |
| condition_variable | 条件变量（例如，condition_variable） |
| future | future（例如，future, shared_future, promise） |

#### 第 2.8.1 节

## 容器、迭代器和算法

- C++ 标准库的很大一部分是称为标准模板库（STL）的类/函数模板集合
- STL 由三个基本构建块组成：
  1. 容器
  2. 迭代器
  3. 算法
- 容器存储要处理的元素（例如，vector）
- 迭代器允许访问要处理的元素（这些元素通常，但不一定，在容器中）
- 算法执行实际处理（例如，搜索、排序）

## 容器

- 容器：表示元素集合/序列的类
- 通常容器类是模板类
- 序列容器：每个元素都有特定位置的集合，该位置取决于插入的时间和位置
- 序列容器示例包括：
  - array（固定大小数组）
  - vector（动态大小数组）
  - list（双向链表）
- 有序/无序关联容器：元素位置取决于其值或关联键以及某些预定义的排序/哈希标准的集合
- 关联容器示例包括：
  - set（按键排序的唯一键集合）
  - map（按键排序的键值对集合，键唯一）

## 序列容器和容器适配器

### 序列容器

| 名称 | 描述 |
| :--- | :--- |
| array | 固定大小数组 |
| vector | 动态大小数组 |
| deque | 双端队列 |
| forward_list | 单向链表 |
| list | 双向链表 |

### 容器适配器

| 名称 | 描述 |
| :--- | :--- |
| stack | 栈 |
| queue | FIFO 队列 |
| priority_queue | 优先级队列 |

## 关联容器

### 有序关联容器

| 名称 | 描述 |
| :--- | :--- |
| set | 按键排序的唯一键集合 |
| map | 按键排序的键值对集合，键唯一 |
| multiset | 按键排序的键集合，允许重复键 |
| multimap | 按键排序的键值对集合，允许重复键 |

### 无序关联容器

| 名称 | 描述 |
| :--- | :--- |
| unordered_set | 按键哈希的唯一键集合 |
| unordered_map | 按键哈希的键值对集合，键唯一 |
| unordered_multiset | 按键哈希的键集合，允许重复键 |
| unordered_multimap | 按键哈希的键值对集合，允许重复键 |

序列容器类通常提供的部分成员函数如下所示（其中 T 表示容器类名称）

| 函数 | 描述 |
| :--- | :--- |
| `T ()` | 创建空容器（默认构造函数） |
| `T (const T&)` | 复制容器（拷贝构造函数） |
| `T (T&&)` | 移动容器（移动构造函数） |
| `~T` | 销毁容器（包括其元素） |
| `empty` | 测试容器是否为空 |
| `size` | 获取容器中的元素数量 |
| `push_back` | 在容器末尾插入元素 |
| `clear` | 从容器中删除所有元素 |
| `operator=` | 将一个容器的所有元素赋值给另一个容器 |
| `operator[]` | 访问容器中的元素 |





```cpp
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

- 不同容器在内存中以不同方式组织（容器中的）元素
- 希望以统一的方式访问任意容器中的元素
- array/vector 容器中元素的组织方式：

![](img/c86dde5803a22b036ed54d757bc4f205_454_0.png)

- 双向链表容器中元素的组织方式：

![](img/c86dde5803a22b036ed54d757bc4f205_454_1.png)

- 考虑带有 **整数** 元素的 array/vector 容器：

![](img/c86dde5803a22b036ed54d757bc4f205_455_0.png)

- 假设我们要将容器中所有元素设为零
- 我们可以使用如下代码：

```cpp
// int* begin; int* end;
for (int* iter = begin; iter != end; ++iter)
    *iter = 0;
```

- 我们能否让类似外观的代码也适用于更复杂的组织方式，例如双向链表？
- 可以，创建用户定义类型，提供上述使用的所有指针操作（例如，解引用、递增、比较、赋值）
- 这引出了迭代器的概念

- 迭代器：允许遍历元素集合的对象，其中元素通常（但不一定）位于容器中
- 迭代器支持与指针相同的许多操作
- 在某些情况下，迭代器实际上可能是指针；更常见的是，迭代器是用户定义类型
- 五种不同类别的迭代器：1) 输入，2) 输出，3) 向前，4) 双向，5) 随机访问
- 迭代器具有特定的功能级别，取决于类别
- 访问顺序有三种可能之一：
  1. 向前（即，仅一个方向）
  2. 向前和向后
  3. 任意顺序（即，随机访问）
- 读/写访问有三种可能之一：
  1. 只能读取引用的元素（一次或多次）
  2. 只能写入引用的元素（一次或多次）
  3. 可以读取和写入引用的元素（一次或多次）
- const 和 mutable（即，非 const）变体（即，分别为只读或读/写访问）

| 类别 | 能力 | 提供者 |
| :--- | :--- | :--- |
| 输入 | 仅向前读取（一次） | istream (istream_iterator) |
| 输出 | 仅向前写入（一次） | ostream (ostream_iterator), inserter_iterator |
| 向前 | 向前读取和写入 | forward_list, unordered_set, unordered_multiset, unordered_map, unordered_multimap |
| 双向 | 向前和向后读取和写入 | list, set, multiset, map, multimap |
| 随机访问 | 随机访问读取和写入 | (内置) array, array, vector, deque, string |

| 表达式 | 效果 |
| :--- | :--- |
| T(a) | 复制迭代器（拷贝构造函数） |
| *a | 作为右值解引用（即，只读）；不能在旧位置解引用 |
| a->m | 在旧位置解引用 |
| ++a | 向前步进（返回新位置） |
| a++ | 向前步进 |
| a == b | 测试相等 |
| a != b | 测试不等 |

- 不可赋值（即，没有赋值运算符）

## 输出迭代器

| 表达式 | 效果 |
| :--- | :--- |
| T(a) | 复制迭代器（拷贝构造函数） |
| *a, a->m | 作为左值解引用（即，只写）；只能解引用一次；不能在旧位置解引用 |
| ++a | 向前步进（返回新位置） |
| a++ | 向前步进（返回旧位置） |

- 不可赋值（即，没有赋值运算符）
- 没有比较运算符（即，operator==, operator!=）

## 向前迭代器

| 表达式 | 效果 |
| :--- | :--- |
| T() | 默认构造函数 |
| T(a) | 拷贝构造函数 |
| a = b | 赋值 |
| *a, a->m | 解引用 |
| ++a | 向前步进（返回新位置） |
| a++ | 向前步进（返回旧位置） |
| a == b | 测试相等 |
| a != b | 测试不等 |

- 必须确保在解引用迭代器之前该迭代器是有效的

- 双向迭代器是向前迭代器，提供额外功能，能够向后遍历元素
- 双向迭代器具有向前迭代器的所有功能，以及下表中列出的功能

| 表达式 | 效果 |
| :--- | :--- |
| --a | 向后步进（返回新位置） |
| a-- | 向后步进（返回旧位置） |

## 随机访问迭代器

- 随机访问迭代器提供双向迭代器的所有功能，以及对元素的随机访问
- 随机访问迭代器提供双向迭代器的所有功能，以及下表中列出的功能

| 表达式 | 效果 |
| :--- | :--- |
| `a[n]` | 解引用索引 n 处的元素（n 可以为负数） |
| `a += n` | 向前步进 n 个元素（n 可以为负数） |
| `a -= n` | 向后步进 n 个元素（n 可以为负数） |
| `a + n` | 第 n 个下一个元素的迭代器 |
| `n + a` | 第 n 个下一个元素的迭代器 |
| `a - n` | 第 n 个前一个元素的迭代器 |
| `a - b` | 从 a 到 b 的距离 |
| `a < b` | 测试 a 是否在 b 之前 |
| `a > b` | 测试 a 是否在 b 之后 |
| `a <= b` | 测试 a 不在 b 之后 |
| `a >= b` | 测试 a 不在 b 之前 |

- 指针（内置于语言中）是随机访问迭代器的示例

## 迭代器示例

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

- 除非已知迭代器有效地引用某个对象，否则不要解引用迭代器
- 容器上的某些操作可能会使引用容器中元素的某些或所有迭代器失效
- 至关重要的是要知道哪些操作会使迭代器失效，以避免使用已失效的迭代器
- 将迭代器递增超过容器末尾或将迭代器递减到容器开头之前会导致未定义行为
- 输入和输出迭代器在每个位置只能解引用一次

- 算法：应用于某种泛型类型的一系列计算
- 算法使用迭代器访问参与计算的元素
- 通常使用一对迭代器来指定要执行某些计算的元素范围
- 以下仅对算法进行简要总结
- 有关算法的更多详细信息，请参见：
  - http://www.cplusplus.com/reference/algorithm
  - http://en.cppreference.com/w/cpp/algorithm

## 非修改序列操作

| 名称 | 描述 |
| :--- | :--- |
| all_of | 测试范围中所有元素是否都满足条件 |
| any_of | 测试范围中是否有任何元素满足条件 |
| none_of | 测试范围中是否没有元素满足条件 |
| for_each | 将函数应用于范围 |
| find | 在范围中查找值 |
| find_if | 在范围中查找元素 |
| find_if_not | 在范围中查找元素（否定） |
| find_end | 在范围中查找最后一个子序列 |
| find_first_of | 在范围中查找集合中的元素 |
| adjacent_find | 在范围中查找相邻的相等元素 |
| count | 计算范围中值的出现次数 |
| count_if | 计算范围中满足条件的元素数量 |
| mismatch | 获取两个范围不同的第一个位置 |
| equal | 测试两个范围中的元素是否不同 |
| search | 在范围中查找子序列 |
| search_n | 在范围中查找一系列相等值 |





## 修改序列操作

| 名称 | 描述 |
| :--- | :--- |
| copy | 复制元素范围 |
| copy_if | 复制范围中特定元素 |
| copy_n | 复制 n 个元素 |
| copy_backward | 向后复制元素范围 |
| move | 移动元素范围 |
| move_backward | 向后移动元素范围 |
| swap | 交换两个对象的值（在 utility 头文件中） |
| swap_ranges | 交换两个范围的值 |
| iter_swap | 交换由两个迭代器引用的对象的值 |
| transform | 对范围应用函数 |
| replace | 替换范围中的值 |
| replace_if | 替换范围中的值（按条件） |
| replace_copy | 复制范围并替换值 |
| replace_copy_if | 复制范围并替换值 |

## 修改序列操作（续）

| 名称 | 描述 |
| :--- | :--- |
| fill | 用值填充范围 |
| fill_n | 用值填充序列 |
| generate | 使用函数为范围生成值 |
| generate_n | 使用函数为序列生成值 |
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
| shuffle | 随机重排范围中的元素 |

## 函数（续 3）

### 分区操作

| 名称 | 描述 |
| :--- | :--- |
| is_partitioned | 测试范围是否由谓词分区 |
| partition | 将范围分为两部分 |
| partition_copy | 将范围分区并复制为两部分 |
| stable_partition | 将范围分为两部分（稳定顺序） |
| partition_point | 获取分区点 |

### 排序

| 名称 | 描述 |
| :--- | :--- |
| is_sorted | 测试范围是否已排序 |
| is_sorted_until | 查找范围中第一个未排序的元素 |
| sort | 对范围中的元素排序 |
| stable_sort | 对范围中的元素排序，保留等价元素的顺序 |
| partial_sort | 部分排序范围中的元素 |
| partial_sort_copy | 复制并部分排序范围 |
| nth_element | 对范围中的元素排序 |

## 二分查找（作用于已排序范围）

| 名称 | 描述 |
| :--- | :--- |
| lower_bound | 获取指向下界的迭代器 |
| upper_bound | 获取指向上界的迭代器 |
| equal_range | 获取相等元素的子范围 |
| binary_search | 测试值是否存在于已排序范围中 |

## 集合操作（作用于已排序范围）

| 名称 | 描述 |
| :--- | :--- |
| merge | 合并已排序范围 |
| inplace_merge | 合并连续的已排序范围 |
| includes | 测试已排序范围是否包含另一个已排序范围 |
| set_union | 两个已排序范围的并集 |
| set_intersection | 两个已排序范围的交集 |
| set_difference | 两个已排序范围的差集 |
| set_symmetric_difference | 两个已排序范围的对称差集 |

## 堆操作

| 名称 | 描述 |
| :--- | :--- |
| is_heap | 测试范围是否为堆 |
| is_heap_until | 第一个不符合堆顺序的元素 |
| push_heap | 将元素压入堆范围 |
| pop_heap | 从堆范围中弹出元素 |
| make_heap | 从范围构建堆 |
| sort_heap | 对堆中的元素排序 |

## 最小值/最大值

| 名称 | 描述 |
| :--- | :--- |
| min | 获取给定值中的最小值 |
| max | 获取给定值中的最大值 |
| minmax | 获取给定值中的最小值和最大值 |
| min_element | 获取范围中的最小元素 |
| max_element | 获取范围中的最大元素 |
| minmax_element | 获取范围中的最小元素和最大元素 |
| lexicographic_compare | 字典序小于比较 |
| is_permutation | 测试范围是否为另一个范围的排列 |
| next_permutation | 将范围转换为下一个排列 |
| prev_permutation | 将范围转换为上一个排列 |

## 数值操作

| 名称 | 描述 |
| :--- | :--- |
| iota | 用连续值填充范围 |
| accumulate | 累积范围中的值 |
| adjacent_difference | 计算范围的相邻差 |
| inner_product | 计算范围的内积 |
| partial_sum | 计算范围的部分和 |

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <random>

int main() {
    std::vector<int> values;

    int x;
    while (std::cin >> x) {values.push_back(x);}

    std::cout << "zero count: " << std::count (
        values.begin(), values.end(), 0) << '\n';

    std::default_random_engine engine;
    std::shuffle(values.begin(), values.end(), engine);
    std::cout << "random order:";
    for (auto i : values) {std::cout << ' ' << i;}
    std::cout << '\n';

    std::sort(values.begin(), values.end());
    std::cout << "sorted order:";
    for (auto i : values) {std::cout << ' ' << i;}
    std::cout << '\n';
}
```

- 考虑 std::transform 函数模板：

```
template <class InputIterator, class OutputIterator,
class UnaryOperator>
OutputIterator transform(InputIterator first,
InputIterator last, OutputIterator result,
UnaryOperator op);
```

- 将 op 应用于范围 [first,last) 中的每个元素，并将每个返回值存储在从 result 开始的范围中

- std::transform 可能写作：

```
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

- op 是可以使用函数调用语法的实体（即函数或仿函数）

## 仿函数示例

```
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
    std::vector<double> v{1.0, 2.0, 3.0};
    // v contains 1 2 3
    std::transform(v.begin(), v.end(), v.begin(), mb);
    // v contains 2 4 6
    for (auto i : v) {std::cout << i << '\n';}
}
```

#### 第 2.8.2 节

### *vector* 类模板

- 动态大小的一维数组类型，其中数组元素类型和存储分配器由模板参数指定

- vector 声明为：

```
template <class T, class Allocator = allocator<T>>
class vector;
```

- T：vector 中元素的类型

- Allocator：用于处理存储分配的对象类型（除非需要自定义存储分配器，否则使用默认 allocator<T>）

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
| const_iterator | 常量随机访问迭代器类型 |
| reverse_iterator | 反向迭代器类型（reverse_iterator<iterator>） |
| const_reverse_iterator | 常量反向迭代器类型（reverse_iterator<const_iterator>） |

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
| cbegin | 返回指向开头的常量迭代器 |
| cend | 返回指向结尾的常量迭代器 |
| rbegin | 返回指向开头的反向迭代器 |
| rend | 返回指向结尾的反向迭代器 |
| crbegin | 返回指向开头的常量反向迭代器 |
| crend | 返回指向结尾的常量反向迭代器 |





### Capacity

| 成员名称 | 描述 |
| --- | --- |
| empty | 测试 vector 是否为空 |
| size | 返回大小 |
| max_size | 返回最大大小 |
| capacity | 返回已分配存储容量 |
| reserve | 请求更改容量 |
| shrink_to_fit | 收缩以适应 |

### Element Access

| 成员名称 | 描述 |
| --- | --- |
| operator[] | 访问元素（无边界检查） |
| at | 访问元素（带边界检查） |
| front | 访问第一个元素 |
| back | 访问最后一个元素 |
| data | 返回指向元素数据起始位置的指针 |

### Modifiers

| 成员名称 | 描述 |
|---|---|
| clear | 清除内容 |
| assign | 分配 vector 内容 |
| insert | 插入元素 |
| emplace | 插入元素，原地构造 |
| push_back | 在末尾添加元素 |
| emplace_back | 在末尾插入元素，原地构造 |
| erase | 擦除元素 |
| pop_back | 删除最后一个元素 |
| resize | 更改大小 |
| swap | 交换两个 vector 的内容 |

### Allocator

| 成员名称 | 描述 |
|---|---|
| get_allocator | 获取 vector 使用的分配器 |

### Invalidation of References, Iterators, and Pointers

- *capacity*: vector 在无需重新分配内存的情况下可容纳的元素总数
- 任何导致重新分配用于存储 vector 元素的内存的操作都会使指向 vector 中元素的 *所有* 迭代器、引用和指针失效
- 任何更改 vector 容量的操作都会导致内存重新分配
- 任何添加或删除元素的操作都可能使引用、迭代器和指针失效
- 可能使指向 vector 中元素的引用、迭代器和指针失效的操作包括：
  - insert, erase, push_back, pop_back, emplace, emplace_back,
  - resize, reserve, **operator=**, assign, clear, shrink_to_fit, swap
  - (仅限尾后迭代器)

### Iterator Invalidation Example

- `start` 表示指向存储 vector 元素的数组中第一个元素的指针
- `i` 是 `vector` 的迭代器（例如，`vector<T>::const_iterator, vector<T>::iterator`）
- 初始拥有三个元素且容量为三的 vector：

![](img/c86dde5803a22b036ed54d757bc4f205_484_0.png)

- push_back(d) 会导致分配新的更大数组，将旧数组内容复制到新数组，然后添加新元素：

![](img/c86dde5803a22b036ed54d757bc4f205_484_1.png)

![](img/c86dde5803a22b036ed54d757bc4f205_484_2.png)

- 旧数组被释放，迭代器 i 现在已失效：

![](img/c86dde5803a22b036ed54d757bc4f205_484_3.png)

![](img/c86dde5803a22b036ed54d757bc4f205_484_4.png)

```cpp
std::vector<double> v0;
// empty vector

std::vector<double> v1(10);
// vector with 10 elements, default constructed
// (which for double means uninitialized)

std::vector<double> v2(10, 5.0);
// vector with 10 elements, each initialized to 5.0

std::vector<int> v3{1, 2, 3};
// vector with 3 elements: 1, 2, 3
// std::initializer_list (note brace brackets)
```

```cpp
#include <iostream>
#include <vector>
int main() {
    std::vector<int> v{0, 1, 2, 3};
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

- 程序输出：

```
1 2 3
4 5 6
0 0 0 0 0 0 0 0 0 0
```

#### 第 2.8.3 节 basic_string 类模板

- 字符串类型，按字符类型、字符特性和存储分配器参数化
- basic_string 声明为：

```
template <class CharT,
class Traits = char_traits<CharT>,
class Allocator = allocator<CharT>>
class basic_string;
```

- CharT：字符串中字符的类型
- Traits：描述 CharT 某些属性的类（通常，使用默认值）
- Allocator：用于处理存储分配的对象类型（除非需要自定义存储分配器，否则使用默认值）
- string 只是 basic_string<char> 的缩写
- 以下内容仅旨在提供 basic_string 模板类（及 string 类）的概述
- 有关 basic_string 的更多详细信息，请参见：
  - http://www.cplusplus.com/reference/string/basic_string
  - http://en.cppreference.com/w/cpp/string/basic_string

| 成员类型 | 描述 |
| :--- | :--- |
| `traits_type` | Traits（即，字符特性） |
| `value_type` | Traits::char_type（即，字符类型） |
| `allocator_type` | 分配器 |
| `size_type` | allocator_traits<Allocator>::size_type |
| `difference_type` | allocator_traits<Allocator>::difference_type |
| `reference` | value_type& |
| `const_reference` | const value_type& |
| `pointer` | allocator_traits<Allocator>::pointer |
| `const_pointer` | allocator_traits<Allocator>::const_pointer |
| `iterator` | 随机访问迭代器类型 |
| `const_iterator` | const 随机访问迭代器类型 |
| `reverse_iterator` | 反向迭代器类型（reverse_iterator<iterator>） |
| `const_reverse_iterator` | const 反向迭代器类型（reverse_iterator<const_iterator>） |

### Construction, Destruction, and Assignment

| 成员名称 | 描述 |
|---|---|
| constructor | 构造 |
| destructor | 销毁 |
| operator= | 赋值 |

### Iterators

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

### Capacity

| 成员名称 | 描述 |
| :--- | :--- |
| empty | 测试字符串是否为空 |
| size | 获取字符串长度 |
| length | 与 size 相同 |
| max_size | 获取字符串的最大大小 |
| capacity | 获取已分配存储的大小 |
| reserve | 更改容量 |
| shrink_to_fit | 收缩以适应 |

### Element Access

| 成员名称 | 描述 |
| :--- | :--- |
| operator[] | 访问字符串中的字符（无边界检查） |
| at | 访问字符串中的字符（带边界检查） |
| front | 访问字符串中的第一个字符 |
| back | 访问字符串中的最后一个字符 |

### Operations

| 成员名称 | 描述 |
|---|---|
| clear | 清除字符串 |
| assign | 将内容分配给字符串 |
| insert | 插入到字符串 |
| push_back | 向字符串追加字符 |
| operator+= | 向字符串追加 |
| append | 向字符串追加 |
| erase | 从字符串擦除字符 |
| pop_back | 从字符串删除最后一个字符 |
| replace | 替换字符串的一部分 |
| resize | 调整字符串大小 |
| swap | 与另一个字符串交换内容 |





### Operations (Continued)

| 成员名称 | 描述 |
|---|---|
| c_str | 获取不可修改的 C 字符串等价物 |
| data | 获取指向字符串首字符的指针 |
| copy | 从字符串复制字符序列 |
| substr | 生成子字符串 |
| compare | 比较字符串 |

### Search

| 成员名称 | 描述 |
|---|---|
| find | 查找字符串中内容的首次出现 |
| rfind | 查找字符串中内容的最后一次出现 |
| find_first_of | 查找字符串中字符的首次出现 |
| find_first_not_of | 查找字符串中字符的首次缺失 |
| find_last_of | 查找字符串中字符的最后一次出现 |
| find_last_not_of | 查找字符串中字符的最后一次缺失 |

### Allocator

| 成员名称 | 描述 |
|---|---|
| get_allocator | 获取分配器 |

### Numeric Conversions

| 名称 | 描述 |
| --- | --- |
| stoi | 将字符串转换为 int |
| stol | 将字符串转换为 long |
| stoll | 将字符串转换为 long long |
| stoul | 将字符串转换为 unsigned long |
| stoull | 将字符串转换为 unsigned long long |
| stof | 将字符串转换为 float |
| stod | 将字符串转换为 double |
| stold | 将字符串转换为 long double |
| to_string | 将整型或浮点型值转换为字符串 |
| to_wstring | 将整型或浮点型值转换为 wstring |

```cpp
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

#### Section 2.8.4

### Time Measurement

- 标准库通用实用工具库部分提供的时间测量功能
- 头文件 `chrono`
- 命名空间 `std::chrono` 中的标识符
- **时间点**：相对于纪元的特定时间点
- **持续时间**：时间间隔
- **时钟**：以时间点为单位测量时间
- 提供多种用于测量时间的时钟
- 以下内容仅旨在提供库中 chrono 部分的概述
- 有关库中 chrono 部分的更多信息，请参见：
  - http://www.cplusplus.com/reference/chrono
  - http://en.cppreference.com/w/cpp/chrono

### Time Points and Intervals

| 名称 | 描述 |
| :--- | :--- |
| duration | 时间间隔 |
| time_point | 时间点 |

### Clocks

| 名称 | 描述 |
| :--- | :--- |
| system_clock | 系统时钟（可能会被调整） |
| steady_clock | 以恒定速率滴答的单调时钟 |
| high_resolution_clock | 可用最短滴答周期的时钟 |

### std::chrono 示例：测量经过时间

```cpp
1 #include <iostream>
2 #include <chrono>
3 #include <cmath>
4
5 double get_result() {
6     double sum = 0.0;
7     for (long i = 0L; i < 1000000L; ++i) {
8         sum += std::sin(i) * std::cos(i);
9     }
10     return sum;
11 }
12
13 int main() {
14     // Get the start time.
15     auto start_time =
16         std::chrono::high_resolution_clock::now();
17     // Do some computation.
18     double result = get_result();
19     // Get the end time.
20     auto end_time = std::chrono::high_resolution_clock::now();
21     // Compute elapsed time in seconds.
22     double elapsed_time = std::chrono::duration<double>(
23         end_time - start_time).count();
24     // Print result and elapsed time.
25     std::cout << "result " << result << '\n';
26     std::cout << "time (in seconds) " << elapsed_time << '\n';
27 }
```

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
```

#### Section 2.8.5

### Miscellany

```cpp
#include <array>
#include <iostream>
#include <algorithm>

int main() {
  // Fixed-size array with 4 elements.
  std::array<int, 4> a = {{2, 4, 3, 1}};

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

### Section 2.9

### Miscellany

- 由于 C++ 名称查找规则相当复杂，此处仅对其进行简化（因此不完全正确）的描述。
- **限定查找。** 如果名称 `A` 之前有作用域解析运算符，如 `::A` 或 `X::A`，则使用限定名称查找。
  - 在第一种情况下，在全局命名空间中查找 `A`。在第二种情况下，查找 `X`，然后在其中查找 `A`。
  - 如果 `X` 是类且 `A` 不是直接成员，则查找 `X` 的所有直接基类（然后是它们各自的基类）。如果 `A` 在多个基类中找到，则失败。
- **参数相关查找。** 否则，如果名称用作函数调用，如 `A(X)`，则使用参数相关查找。
  - 在声明 `X` 类型的命名空间中查找 `A`，在 `X` 的友元中查找，如果 `X` 是模板实例化，则同样对每个涉及的参数进行查找。
- **非限定查找。** 如果参数相关查找不适用，则从非限定查找开始。
  - 从当前作用域开始，向外查找直到找到名称。

### Argument-Dependent Lookup (ADL)

- 参数相关查找（ADL）适用于非限定函数名称的查找
- 在 ADL 期间，可能会搜索正常查找期间未考虑的其他命名空间
- 特别是，声明每个函数参数类型的命名空间包含在搜索中
- ADL 也通常称为 Koenig 查找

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

```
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

- 考虑两个类类型 T 的对象 x 和 y，其值需要交换。
- 如果类 T 出于效率原因提供了自己的 swap 函数，通常希望使用它。
- 在没有此类函数的情况下，通常希望回退到使用 std::swap。
- 上述行为可以通过如下代码实现：

```
using std::swap;
swap(x, y);
```

- 如果类型 T 提供了自己的 swap 函数，swap 的名称查找将通过 ADL 得到此函数。
- 否则，名称查找将找到 std::swap。
- 因此，如上述代码将在可用时使用更高效的 swap 函数，并以 std::swap 函数作为回退。

# 第 3 部分

## 更多 C++

## 第 3.1 节

## 智能指针

### 第 3.1.1 节

## 简介

### 内存管理、所有权和原始指针

- 动态分配内存块的所有者有责任在不再需要时释放该内存
- 因此，管理动态分配的内存本质上归结为所有权管理问题
- 原始指针与其所指向的内存不存在任何所有权关系
- 因此，原始指针本身不直接参与内存管理（例如，释放）
- 原始指针在存在异常时往往会出问题，因为此类指针不知道如何释放其所指向的内存
- 原始指针仅应在不需要对被指向对象承担所有权责任的情况下使用（例如，仅观察对象而不管理其关联内存）

### 智能指针

- 智能指针是具有类似原始指针接口的对象（例如，提供间接/解引用和赋值等操作），但提供一些额外功能
- 智能指针为管理内存资源（即被指向的内存）提供 RAII 机制
- 与原始指针不同，智能指针拥有其所指向的内存
- 因此，智能指针必须提供在不再需要时释放所指向内存的机制
- 有些智能指针类型仅允许独占所有权，而其他类型允许共享所有权
- 智能指针的析构函数在不再需要时释放指针所指向的内存（即，不再有其他所有者）
- 智能指针在编写异常安全代码中起着关键作用
- 当需要跟踪一块内存的所有权时（例如，以便在不再需要时可以释放它），应始终使用智能指针（而不是原始指针）

### 第 3.1.2 节

## `std::unique_ptr` 类模板

- `std::unique_ptr` 是通过指针保留对象独占所有权的智能指针
- 声明：

```
template <class T, class Deleter = std::default_delete<T>>
class unique_ptr;
```

- T 是要管理的对象的类型（即被拥有的对象）
- Deleter 是用于删除被拥有对象的可调用实体
- 也通过部分特例化正确处理数组类型（例如，T 可以是 char 数组）
- 当 unique_ptr 对象超出作用域时，被拥有的对象被销毁
- 不能有两个 unique_ptr 对象拥有同一个对象
- unique_ptr 对象是可移动的；移动操作转移所有权
- unique_ptr 对象不可复制，因为复制会创建额外的所有者
- `std::make_unique` 模板函数常用于创建 unique_ptr 对象（出于异常安全原因）

### `std::unique_ptr` 模板类（续）

![](img/c86dde5803a22b036ed54d757bc4f205_521_0.png)

- 合理的实现在以下情况下对删除器状态的内存开销为零：
  - 默认删除器
  - 无状态的函子/闭包类型的删除器
- 如果删除器状态没有内存开销，`unique_ptr` 的内存开销与原始指针相同

### 构造、析构和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造新的 `unique_ptr` |
| 析构函数 | 销毁被管理的对象（如果有） |
| operator= | 赋值 `unique_ptr` |

### 修改器

| 成员名称 | 描述 |
| :--- | :--- |
| release | 返回被管理对象的指针并释放所有权 |
| reset | 替换被管理的对象 |
| swap | 交换被管理的对象 |

### 观察器

| 成员名称 | 描述 |
| :--- | :--- |
| get | 返回被管理对象的指针 |
| get_deleter | 返回用于销毁被管理对象的删除器 |
| operator bool | 检查是否存在关联的被管理对象 |

### 解引用/下标访问

| 成员名称 | 描述 |
| --- | --- |
| `operator*` | 解引用指向被管理对象的指针 |
| `operator->` | 解引用指向被管理对象的指针 |
| `operator[]` | 提供对被管理数组的索引访问 |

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

### 第 3.1.3 节

## `std::shared_ptr` 类模板

- `std::shared_ptr` 是 *智能指针*，通过指针保留对象的 *共享* 所有权
- 声明：
  `template <class T> class shared_ptr;`
- T 是要管理的对象的类型（即被拥有的对象）
- 多个 `shared_ptr` 对象可以拥有同一个对象
- 当最后一个剩余的拥有 `shared_ptr` 对象被销毁、通过赋值被赋予另一个指针，或通过 `reset` 重置时，被拥有的对象被删除
- `shared_ptr` 对象是 *可移动的*，其中移动转移所有权
- `shared_ptr` 对象是 *可复制的*，其中复制创建额外的所有者
- `shared_ptr` 对象本身的线程安全性得到保证，但被拥有的对象不保证
- `std::make_shared`（和 `std::allocate_shared`）常用于创建 `shared_ptr` 对象（出于效率和异常安全原因）
- `shared_ptr` 的开销比 `unique_ptr` 大，因此除非需要共享所有权，否则应优先使用 `unique_ptr`

## `std::shared_ptr` 模板类（续）

![](img/c86dde5803a22b036ed54d757bc4f205_527_0.png)

- 每个 `shared_ptr<T>` 对象包含：
  - 类型 T 对象的指针（即被管理的对象或其子对象）
  - 指向控制块的指针
- 控制块包含：
  - 指向被管理对象的指针（用于删除）
  - 使用计数：指向对象的 `shared_ptr` 实例数量
  - 弱计数：稍后讨论
  - 其他数据（即删除器和分配器）
- 当使用计数达到零时，被管理的对象被删除

shared_ptr<T>
指向 T 对象的指针
指向控制块的指针

控制块
指向被管理对象的指针
使用计数 (1)
弱计数 (1)
其他数据

被管理对象
...
T 对象
...

shared_ptr<T>

指向 T 对象的指针
指向控制块的指针

shared_ptr<T>

指向 T 对象的指针
指向控制块的指针

控制块

指向被管理对象的指针
使用计数 (2)
弱计数 (1)
其他数据

被管理对象

:
T 对象
:



![](img/c86dde5803a22b036ed54d757bc4f205_530_0.png)

## 构造、析构和赋值

| 成员名称 | 描述 |
| --- | --- |
| constructor | 构造新的 `shared_ptr` |
| destructor | 如果没有其他引用指向该对象，则销毁被管理的对象 |
| operator= | 赋值 `shared_ptr` |

## 修改器

| 成员名称 | 描述 |
| --- | --- |
| reset | 替换被管理的对象 |
| swap | 交换被管理的对象 |

## 观察者

| 成员名称 | 描述 |
| --- | --- |
| `get` | 返回指向被管理对象的指针 |
| `use_count` | 返回引用同一被管理对象的 `shared_ptr` 对象数量 |
| `unique` | 检查被管理对象是否仅由当前 `shared_ptr` 实例管理 |
| `operator bool` | 检查是否存在关联的被管理对象 |
| `owner_before` | 提供基于所有者的共享指针排序 |

## 解引用/下标访问

| 成员名称 | 描述 |
| --- | --- |
| `operator*` | 解引用指向被管理对象的指针 |
| `operator->` | 解引用指向被管理对象的指针 |
| `operator[]` | 提供对被管理数组的索引访问 |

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
    assert(vp.use_count() == 1 && vp->size() == 3);
    vp = nullptr; // equivalently: vp.reset();
    // managed Widget object destroyed
    // ...
}
```

```
1 #include <memory>
2 #include <array>
3 #include <string>
4 #include <iostream>
5 
6 using namespace std::literals;
7 
8 int main() {
9     std::array<std::shared_ptr<const std::string>, 3> all = {
10         std::make_shared<const std::string>("apple"s),
11         std::make_shared<const std::string>("orange"s),
12         std::make_shared<const std::string>("banana"s)
13     };
14     std::array<std::shared_ptr<const std::string>, 2> some = {
15     {all[0], all[1]};
16 
17     for (auto& x : all) {
18         std::cout << *x << ' ' << x.use_count() << '\n';
19     }
20 }
21 
22 /* output:
23 apple 2
24 orange 2
25 banana 1
26 */
```

![](img/c86dde5803a22b036ed54d757bc4f205_537_0.png)

### 第 3.1.4 节

### `std::weak_ptr` 类模板

- `std::shared_ptr` 的引用计数特性会导致在循环引用时发生内存泄漏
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
    std::shared_ptr<Node> root(std::make_shared<Node>(1));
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

- `std::weak_ptr` 是 *智能指针*，它持有对由 `std::shared_ptr` 管理的对象的 *非拥有*（即“弱”）引用
- `weak_ptr` 必须转换为 `std::shared_ptr` 才能访问被引用的对象
- 声明：`template <class T> class weak_ptr;`
- `T` 是被引用对象的类型
- `weak_ptr` 对象是 *可移动* 和 *可复制* 的
- `std::weak_ptr` 用于打破与 `std::shared_ptr` 的循环引用

## 构造、析构和赋值

| 成员名称 | 描述 |
| --- | --- |
| `constructor` | 构造新的 `weak_ptr` |
| `destructor` | 销毁 `weak_ptr` |
| `operator=` | 赋值 `weak_ptr` |

## 修改器

| 成员名称 | 描述 |
| --- | --- |
| `reset` | 替换被管理的对象 |
| `swap` | 交换被管理的对象 |

## 观察者

| 成员名称 | 描述 |
| --- | --- |
| `use_count` | 返回引用同一被管理对象的 `shared_ptr` 对象数量 |
| `expired` | 检查被引用对象是否已被删除 |
| `lock` | 创建管理被引用对象的 `shared_ptr` |
| `owner_before` | 提供基于所有者的弱指针排序 |

`shared_ptr<T>` 或 `weak_ptr<T>`

![](img/c86dde5803a22b036ed54d757bc4f205_544_0.png)

- 每个 `shared_ptr<T>` 和 `weak_ptr<T>` 对象包含：
  - 指向类型 `T` 对象的指针（即被管理对象或其子对象）
  - 指向控制块的指针
- 控制块包含：
  - 指向被管理对象的指针（用于删除）
  - 使用计数：指向该对象的 `shared_ptr` 实例数量
  - 弱计数：指向该对象的 `weak_ptr` 实例数量，如果使用计数非零则加一
  - 其他数据（即删除器和分配器）
- 当使用计数达到零时，被管理对象被删除
- 当弱计数达到零时，控制块被删除（这意味着使用计数也为零）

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

### 第 3.1.5 节

### `boost::intrusive_ptr` 类模板

- `boost::intrusive_ptr` 提供侵入式共享指针类型
- 除了是侵入式之外，与 boost::shared_ptr 相似（而 boost::shared_ptr 与 std::shared_ptr 相似）
- 声明：`template <class T> class intrusive_ptr;`
- `T` 是被引用对象的类型
- 通过调用用户提供的签名为 `void intrusive_ptr_add_ref (T*)` 的函数来添加新引用
- 通过调用用户提供的签名为 `void intrusive_ptr_release (T*)` 的函数来消除引用
- `intrusive_ptr_release` 负责在引用计数达到零时销毁底层对象





![](img/c86dde5803a22b036ed54d757bc4f205_549_0.png)

- intrusive_ptr 本身与原始指针具有相同的内存开销
- 托管对象（类型为 T）必须提供引用计数机制，该机制通过用户提供的函数 intrusive_ptr_add_ref 和 intrusive_ptr_release 访问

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

### 第 3.1.6 节

### 智能指针使用示例

- 在函数/块内部为临时使用创建堆分配对象
- 离开函数/块时，对象将自动释放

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

- 与其将对象作为类成员，不如将对象存储在类之外，并将指向对象的指针作为类成员
- 可能希望针对以下对象这样做：
  - 可选对象（例如，并非始终使用或延迟初始化）
  - 具有多种基类/派生类型之一的对象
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

### 解耦的固定但动态大小数组

- 数组存储在类对象之外，数组大小固定但在运行时确定
- 类对象拥有拥有解耦数组的指针

```cpp
#include <memory>

class Widget {
public:
    using Element = int;
    Widget(std::size_t size) :
        array_(std::make_unique<Element []>(size),
        size_(size) {}
    // ...
private:
    // ...
    const std::unique_ptr<Element []> array_;
    std::size_t size_;
};
```

### Pimpl 惯用法

- 接口和实现分割为两个类：（即，句柄类和实体类）
- 称为指向实现的指针（pimpl）惯用法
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

### 树

- 树，其中树拥有根节点，每个节点拥有其子节点
- 节点的递归销毁可能导致栈溢出问题，尤其是对于非平衡树（但可以通过从下往上拆解树来避免此类问题）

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

- 双向链表，其中列表拥有第一个列表节点，每个列表节点拥有其后继节点
- 节点的递归销毁可能导致栈溢出问题，对于足够大的列表（但通过额外工作可以避免深层递归）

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

- 提供对节点中数据的强引用的树
- 树拥有根节点，每个节点拥有其子节点
- 节点数据的访问器返回持有使节点保持活动状态的指针的对象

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
    }
    // use shared_ptr aliasing constructor
}
private:
    std::shared_ptr<Node> root_;
};
```

### 有向无环图

- 封装的有向无环图（DAG），其中图拥有根节点，每个节点拥有其子节点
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

### 工厂函数

- 返回堆上对象的工厂函数
- 如果对象不会被共享，工厂函数应使用 `std::unique_ptr`
- 如果对象会被共享，工厂函数应使用 `std::shared_ptr`
- 如果共享和非共享情况都常见，请分别使用 `std::unique_ptr` 和 `std::shared_ptr` 提供工厂函数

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

- 堆上对象的缓存
- 缓存中的对象只有在有外部用户时才应继续存活
- 返回给用户的对象是拥有所有权的指针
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

### 第 3.1.7 节

### 参考文献

Michael VanLoon, 闪电演讲：智能指针解剖, CppCon, Bellevue, WA, USA, 2014年9月9日. https://youtu.be/bxaj_0o4XAI

Herb Sutter, 默认无泄漏的 C++, CppCon, Bellevue, WA, USA, 2016年9月23日. https://youtu.be/JfmTagWcqoE

## 第 3.2 节

### 异常

### 第 3.2.1 节

### 简介

### 异常

- 异常是用于处理异常（即非正常）情况的语言机制
- 异常情况或许最好被理解为代码无法完成其被要求执行的操作的情况，并且通常（但不总是）对应于错误条件
- 异常常用于错误处理
- 异常将信息从错误检测点传播到错误处理点
- 遇到无法处理的错误的代码抛出异常
- 想要处理错误的代码捕获异常并执行处理错误所需的处理
- 异常提供了一种将错误检测与错误处理分离的便捷方式

![](img/c86dde5803a22b036ed54d757bc4f205_567_0.png)

- 错误在低级代码中被检测到
- 希望在高级代码中处理错误
- 必须将错误信息沿调用链向上传播




- 如果发生任何错误，终止程序
- 过于严苛
- 从函数返回错误代码（通过返回值、引用参数或全局对象），并让调用者检查错误代码
- 默认情况下忽略错误（即，需要显式操作来检查错误条件）
- 调用者可能忘记检查错误代码，导致错误未被发现
- 代码可能因大量错误代码检查而变得杂乱，从而不利于代码的可读性和可维护性
- 如果检测到错误，调用错误处理程序
- 处理程序可能无法或不切实际地从特定错误中恢复（例如，处理程序可能无法访问恢复错误所需的所有信息）

```cpp
#include <iostream>

bool func3() {
    bool success = false;
    // ...
    return success;
}

bool func2() {
    if (!func3()) {return false;}
    // ...
    return true;
}

bool func1() {
    if (!func2()) {return false;}
    // ...
    return true;
}

int main() {
    if (!func1()) {
        std::cout << "failed\n";
        return 1;
    }
    // ...
}
```

- 当检测到错误条件时，通过抛出异常（使用 *throw* 语句）来发出信号
- 异常是描述错误条件的对象
- 抛出的异常由处理程序捕获（**try** 语句的 **catch** 子句中），该处理程序采取适当措施处理与异常相关的错误条件
- 处理程序可以位于与抛出异常的函数不同的函数中
- 无错误代码路径通常相对简单，因为不需要显式检查错误条件
- 错误条件不太可能未被发现，因为未捕获的异常会终止程序

## 示例：异常

```cpp
#include <iostream>
#include <stdexcept>

void func3() {
    bool success = false;
    // ...
    if (!success) { throw std::runtime_error("Yikes!" ); }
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
        catch(const divide_by_zero& e) {
            std::cerr << "division by zero\n";
        }
    }
}
```

## 异常与传统错误处理的对比

- 异常的优点：
  - 异常允许将错误处理代码与检测错误的代码轻松分离
  - 异常可以轻松将错误信息向上传递多个调用层级
  - 向上传递错误信息由语言管理（无需显式代码）

- 异常的缺点：
  - 编写在存在异常时始终表现正确的代码需要格外小心（我们将会看到）
  - 尽管在未抛出异常时可能没有执行时间开销，但仍有内存开销（用于存储异常抛出时所需的栈展开信息）

### 第 3.2.2 节

### 异常

- 异常是对象
- 对象类型用于指示错误类型
- 对象值用于提供特定错误发生的详细信息
- 异常对象可以是任何类型（内置类型或类类型）
- 为方便起见，标准库提供了一些基本异常类型
- 标准库中的所有异常类都直接或间接派生自 `std::exception` 类
- 异常对象通过抛出和捕获从代码的一个部分传播到另一部分
- 异常处理会中断正常的控制流

## 派生自 exception 类的异常类

| 类型 | 描述 |
| :--- | :--- |
| logic_error | 程序中的逻辑错误 |
| runtime_error | 由程序范围之外的情况引起的错误 |
| bad_typeid | typeid 运算符的无效操作数 |
| bad_cast | dynamic_cast 的无效表达式 |
| bad_weak_ptr | 提供了错误的 weak_ptr |
| bad_function_call | 函数没有目标 |
| bad_alloc | 存储分配失败 |
| bad_exception | 在某些上下文中使用了无效的异常类型 |

## 派生自 logic_error 类的异常类

| 类型 | 描述 |
| :--- | :--- |
| `domain_error` | 域错误（例如，负数的平方根） |
| `invalid_argument` | 无效参数 |
| `length_error` | 长度过大（例如，将 `vector` 调整超过 `max_size`） |
| `out_of_range` | 超出范围的参数（例如，`vector::at` 中的下标错误） |
| `future_error` | 对 `future` 对象的无效操作 |

## 派生自 runtime_error 类的异常类

| 类型 | 描述 |
| :--- | :--- |
| `range_error` | 范围错误 |
| `overflow_error` | 算术溢出错误 |
| `underflow_error` | 算术下溢错误 |
| `regex_error` | 正则表达式库中的错误 |
| `system_error` | 操作系统或其他低级错误 |

### 第 3.2.3 节

### 抛出和捕获异常

### 抛出异常

- 抛出异常通过 **throw** 语句完成
- 抛出异常将控制权转移给处理程序
- 传递对象
- 对象的类型决定哪些处理程序可以捕获它
- 处理程序通过 **try** 块的 **catch** 子句指定
- 例如

```cpp
throw "OMG !";
```

可以由 **const char*** 类型的处理程序捕获，如：

```cpp
try { // ... }
catch (const char* p) {
// handle character string exceptions here
}
```

### 抛出异常（续）

- **throw** 语句初始化一个称为异常对象的临时对象
- 异常对象的类型由 throw 操作数的静态类型确定（因此可能发生对象切割）
- 如果抛出的对象是类对象，则拷贝/移动构造函数和析构函数必须可访问
- 临时对象在被捕获前可能被移动/拷贝多次
- 建议异常对象的类型为用户定义，以减少代码不同部分以冲突方式使用该类型的可能性

### 捕获异常

- 异常可以由 try-catch 块的 catch 子句捕获
- 可能抛出异常的代码放在 try 块中
- 处理异常的代码放在 catch 块中
- try-catch 块可以有多个 catch 子句
- 按指定顺序检查 catch 子句是否匹配，仅使用第一个匹配项
- 可以使用 catch (...) 捕获任何异常
- 示例：

```cpp
try {
    // code that might throw exception
}
catch (const std::logic_error& e) {
    // handle logic_error exception
}
catch (const std::runtime_error& e) {
    // handle runtime_error exception
}
catch (...) {
    // handle other exception types
}
```

- 按引用捕获异常，以便：
  - 避免可能抛出异常的拷贝
  - 允许修改异常对象并重新抛出
  - 避免对象切割

### 异常期间的异常：按值捕获

```cpp
#include <iostream>
#include <stdexcept>

class Error {
public:
    Error(int value) : value_(value) {}
    Error(Error& e) : value_(e.value_) {}
    Error(const Error&) {throw std::runtime_error("copy");}
    int get() const {return value_;}
private:
    int value_; // error code
};

void func2() {throw Error(42);} // might move

void func1() {
    try {func2();}
    // catch by value (copy throws)
    catch (Error e) {
        std::cerr << "yikes\n";
    }
}

int main() {
    try {func1();}
    catch (...) {std::cerr << "exception\n";}
}
```





## 抛出多态：失败尝试

```cpp
#include <iostream>

class Base {};
class Derived : public Base {};

void func(Base& x) {
    throw x; // always throws Base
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

- 异常对象的类型由抛出表达式的 *静态* 类型决定

## 抛出多态

```cpp
#include <iostream>

class Base {
public:
    virtual void raise() {throw *this;}
};

class Derived : public Base {
public:
    virtual void raise() {throw *this;}
};

void func(Base& x) {
    x.raise();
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

- 捕获的异常可通过不带操作数的 **抛出** 语句重新抛出

- 示例：

```cpp
try {
    // code that may throw exception
}
catch (...) {
    throw; // rethrow caught exception
}
```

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

void func() {
    try {operation();}
    catch (...) {handle_exception();};
    // ...
    try {another_operation();}
    catch (...) {handle_exception();}
}
```

- 允许复用异常处理代码

- 当抛出异常时，控制权将转移到与匹配类型的最近处理程序（在 catch 子句中），其中“最近”是指（由线程）最近进入且尚未退出的 try 块的处理程序
- 如果未找到匹配的处理程序，则调用 `std::terminate()`
- 当控制权从抛出表达式传递给处理程序时，将为自进入 try 块以来构造的所有自动对象调用析构函数，其中自动对象按构造顺序的逆序销毁
- 为从 try 块到抛出表达式路径上构造的自动对象调用析构函数的过程称为 **栈展开**
- 如果构造函数因异常而退出，则对象不被视为已构造（在这种情况下，不会调用析构函数）
- 不要在析构函数中抛出异常，因为在异常处理期间会调用析构函数，而在异常处理期间抛出异常将终止程序

## 栈展开示例

```cpp
1 void func1() {
2     std::string dave("dave");
3     try {
4         std::string bye("bye");
5         func2();
6     }
7     catch (const std::runtime_error& e) { // Handler
8         std::cerr << e.what() << '\n';
9     }
10 }
11 
12 void func2() {
13     std::string world("world");
14     func3(0);
15 }
16 
17 void func3(int x) {
18     std::string hello("hello");
19     if (x == 0) {
20         std::string first("first");
21         std::string second("second");
22         throw std::runtime_error("yikes"); // Throw site
23     }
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

- 函数 try 块是捕获在数据成员或基类对象构造期间（在进入构造函数体之前）或在数据成员或基类对象析构期间（在析构函数体退出之后）抛出的异常的唯一方式

## 异常与构造/析构

- 构造顺序：

  - 1. 按类型定义从左到右列出的基类对象

  - 2. 按类型定义从上到下列出的数据成员

  - 3. 构造函数体

- 析构顺序是构造顺序的精确逆序，即：

  - 1. 析构函数体

  - 2. 按类型定义从下到上列出的数据成员

  - 3. 按类型定义从右到左列出的基类对象

- 对象的生命周期在构造函数完成时开始

- 构造函数可能在以下情况中抛出异常：

  - 基类对象的构造函数

  - 数据成员的构造函数

  - 构造函数体

- 需要为构造函数体执行清理操作

- 假设析构函数不抛出异常（在析构函数中抛出异常是个非常糟糕的主意）

- 在构造函数或析构函数的函数 try 块中捕获的任何异常都会在 catch 块末尾隐式重新抛出

## 构造/析构示例

```cpp
1 #include <string>
2 #include <iostream>
3
4 struct Base {
5     Base() {}
6     ~Base() {};
7 };
8
9 class Widget : public Base {
10 public:
11     Widget() {}
12     ~Widget() {}
13     // ...
14 private:
15     std::string s_;
16     std::string t_;
17 };
18
19 int main() {
20     Widget w;
21     // ...
22 }
```

## 函数 try 块示例

```cpp
1 #include <iostream>
2 #include <stdexcept>
3
4 class Gadget {
5 public:
6     Gadget() {throw std::runtime_error("ctor");}
7     ~Gadget() {}
8 };
9
10 class Widget {
11 public:
12     // 构造函数使用函数 try 块
13     Widget()
14     try {std::cerr << "ctor body\n";}
15     catch (...) {std::cerr << "exception in ctor\n";}
16     ~Widget() {std::cerr << "dtor body\n";}
17 private:
18     Gadget g_;
19 };
20
21 int main()
22 try {Widget w;}
23 catch (...) {
24     std::cerr << "terminating due to exception\n";
25     return 1;
26 }
```

### 第 3.2.4 节

## 异常规范

- 函数声明中的 **无异常** 说明符指示函数是否可以抛出异常

- 带有 **布尔** 常量表达式参数的 **无异常** 说明符指示如果表达式为 **真**，则函数不抛出异常（否则，可能抛出）

- 不带参数的 **无异常** 等效于 **无异常(true)**

- 除了析构函数外，不提供 **无异常** 说明符等效于 **无异常(false)**

- 如果未为析构函数提供 **无异常** 说明符，则说明符与隐式声明的说明符相同（在实践中，通常为 **无异常**）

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

- 对 **无异常** 说明符的非平凡 **布尔** 表达式在模板中通常很有用

- 示例（交换函数）：

```cpp
#include <type_traits>
#include <utility>
// swap two values
template <class T>
void exchange(T& a, T& b) noexcept(
    std::is_nothrow_move_constructible<T>::value &&
    std::is_nothrow_move_assignable<T>::value) {
    T tmp (std::move(a)); // move construction
    a = std::move(b);     // move assignment
    b = std::move(tmp);   // move assignment
}
```

- 如果带有 noexcept(true) 说明符的函数抛出异常，则会立即调用 std::terminate

- 示例：

```cpp
// This function will terminate the program.
void die_die_die() noexcept {
    throw 0;
}
```

- 除非清楚函数的任何合理用法（在当前或任何未来版本的代码中）都不会抛出异常，否则不宜使用 noexcept(true) 说明符

- 在实践中，通常很难保证函数永远不会抛出异常（尤其是考虑到所有未来版本的代码时）





对于某些（非引用）类类型 T 和某个常量布尔表达式 expr，请考虑如下代码：

```
T func(T) noexcept(expr);
T x;
T y = func(x); // function call
```

函数调用可能因以下原因抛出异常：

1. 参数传递（如果按值传递）
2. 函数执行（包括 return 语句）

在参数传递中，每个参数的构造和析构发生在调用函数的上下文中

因此，调用 noexcept 函数仍可能因参数传递而导致抛出异常

在按值返回的情况下，用于保存返回值的临时对象（如果未被省略）的构造发生在被调用函数的上下文中

如果必须避免因参数传递导致的异常，请按引用传递或根据需要确保 noexcept 移动和/或拷贝构造函数

如果必须避免因按值返回导致的异常，请根据需要确保 noexcept 移动或拷贝构造函数

`noexcept` 操作符接受表达式并返回布尔值，指示该表达式是否可能抛出异常

不实际求值表达式

在确定结果时，仅考虑涉及函数的 `noexcept` 规范

示例：

```
#include <cstdlib>
#include <cassert>
#include <utility>

void increment(int&) noexcept;
char* memAlloc(std::size_t);

// does not throw exception, but not declared noexcept
void doesNotThrow() {};

int main() {
    assert(noexcept(1 + 1) == true);
    assert(noexcept(memAlloc(0)) == false);
    // Note: does not evaluate expression
    assert(noexcept(increment(*((int*)0))) == true);
    assert(noexcept(increment(std::declval<int&>())) == true);
    // Note: only uses noexcept specifiers
    assert(noexcept(doesNotThrow()) == false);
}
```

noexcept 操作符对模板特别有用

示例：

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

### 第 3.2.5 节

### 存储和获取异常

- 可能需要存储异常，然后稍后获取并重新抛出它
- 异常可以使用 std::exception_ptr 类型进行存储
- 当前异常可以使用 std::current_exception 获取
- 可以使用 std::rethrow_exception 重新抛出存储在 exception_ptr 对象中的异常
- 提供在线程之间移动异常的机制：
  - 在一个线程上存储异常
  - 然后在另一个线程上获取并重新抛出存储的异常
- 可以使用 std::make_exception_ptr 创建 exception_ptr 对象

## 示例：存储和获取异常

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

### 第 3.2.6 节

### 异常安全

- 资源：计算机系统中可用性有限的物理或虚拟组件
- 资源示例包括：内存、文件、设备、网络连接、进程、线程和锁
- 必须在不再需要时正确释放已获取的资源
- 当不再需要的资源未被正确释放时，即发生资源泄漏
- 异常对资源管理有重要影响
- 必须小心避免资源泄漏

```
void useBuffer(char* buf) { /* ... */ }
void doWork() {
    char* buf = new char[1024];
    useBuffer(buf);
    delete[] buf;
}
```

如果 useBuffer 抛出异常，删除 buf 的代码将永远不会执行

清理操作应始终在析构函数中执行

以下代码结构在根本上是有缺陷的：

```
void func ()
{
    initialize ();
    do_work ();
    cleanup ();
}
```

具有上述结构的代码不是异常安全的

如果 do_work 抛出异常，cleanup 永远不会被调用，清理操作不会执行

最好的情况是，不执行清理可能会导致资源泄漏

- 为了使异常机制有用，必须知道在抛出异常时可以对程序状态做出什么假设
- 如果操作在被异常终止时使程序处于有效状态，则该操作被认为是异常安全的
- 异常安全有几个级别：基本级、强级、不抛异常级
- 基本保证：保留所有不变式且不泄漏资源
- 在基本保证下，失败操作的部分执行可能会导致副作用
- 强保证：在基本保证的基础上，保证失败操作没有副作用（即提交语义）
- 在强保证下，操作仍可能失败并导致抛出异常
- 不抛异常保证：在基本保证的基础上，承诺不抛出异常（即即使在存在异常情况的情况下，操作也保证成功）

- 除非已知否则，应假设所有函数都会抛出异常
- 代码必须始终提供基本保证
- 不抛异常保证应由以下内容提供：
  - 析构函数
  - 移动操作（即移动构造函数和移动赋值运算符）
  - 交换操作
- 当自然且成本不高于基本保证时，应提供强保证
- 强保证示例：
  - 容器的 push_back，前提是满足某些容器相关条件（例如，对于 std::vector，元素类型具有不抛异常的移动或可拷贝）
  - std::list 上的 insert
- 不抛异常保证示例：
  - 两个容器的交换
  - 容器的 pop_back

- 资源获取即初始化（RAII）是一种用于避免资源泄漏并提供异常安全的编程惯用法
- 将资源与拥有对象（即 RAII 对象）关联
- 资源被持有的时间段与 RAII 对象的生命周期相关联
- 资源在 RAII 对象创建期间获取
- 资源在 RAII 对象销毁期间释放
- 只要 RAII 对象被正确销毁，就不会发生资源泄漏

### 实现 1（不是异常安全的；存在内存泄漏）：

```
void useBuffer(char* buf) { /* ... */ }
void doWork() {
    char* buf = new char[1024];
    useBuffer(buf);
    delete[] buf;
}
```

### 实现 2（异常安全）：

```
template <class T>
class SmartPtr {
public:
    SmartPtr(int size) : ptr_(new T[size]) {}
    ~SmartPtr() { delete[] ptr_; }
    operator T*() { return ptr_; }
    // ...
private:
    T* ptr_;
};
void useBuffer(char* buf) { /* ... */ }
void doWork() {
    SmartPtr<char> buf(1024);
    useBuffer(buf);
}
```





### 第 3.2.7 节

### 异常：实现、成本和用法

### 异常处理的实现

- 标准未指定异常处理的实现方式；仅指定异常处理的行为
- 此处考虑典型实现
- 存储异常对象及栈展开所需信息可能带来显著的内存开销
- 如果未抛出异常，可能实现零时间开销
- 抛出异常时时间开销显著
- 在栈上创建异常对象不切实际，因为对象通常需要沿调用链向上传播多层
- 异常对象通常较小
- 异常对象可存储在小型固定大小缓冲区中，如果缓冲区不够大则回退到堆

### 异常处理的实现（续）

- 抛出异常时，维护足够信息以展开栈所需的内存
- 维护栈展开信息的两种常见策略：基于栈的策略和基于表的策略
- 基于栈的策略：
  - 栈展开信息保存在调用栈上，包括要执行的析构函数列表和可能捕获异常的异常处理程序
  - 抛出异常时，遍历栈并执行析构函数，直到找到匹配的 catch
- 基于表的策略：
  - 将辅助栈展开的信息存储在栈外的静态表中
  - 使用调用栈确定已进入但未退出的作用域
  - 通过对静态表进行查找操作来确定抛出的异常将在哪里处理以及要执行哪些析构函数
- 基于表的策略在栈上占用空间较少，但可能需要为表分配相当大的存储空间

- 异常的使用并非在所有情况下都合适
- 在实践中，异常有时（取决于 C++ 实现）会对内存非常有限的系统（例如某些嵌入式系统）造成难以承受的内存成本
- 由于抛出异常有显著的时间开销，仅在*不常发生*的情况下使用（非常见情况）
- 在可能发生异常的代码中，通常更难以界定代码路径的执行时间
- 由于在存在异常时难以预测代码的响应时间，异常通常不能用于实时系统中*时间关键*的组件（其中操作必须保证在特定最大时间内完成）
- 现有大量代码*不是异常安全*的，尤其是遗留代码
- 不能以允许异常传播到非异常安全代码的方式使用异常

- 是否应使用异常或断言来强制执行不变式，这一点颇具争议
- 建议仅在可能恢复的错误中使用异常
- 如果检测到的错误条件表明存在严重的编程错误，程序状态可能已经足够无效（例如，栈被践踏、堆已损坏），以至于异常处理无论如何都无法正确工作
- 新手程序员倾向于在使用异常要么高度可疑要么明显不合适的地方使用异常

### 第 3.2.8 节

### 智能指针和其他 RAII 类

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

### 使用 unique_ptr 修正的 TwoBufs 示例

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

RAII 对象可用于保存和恢复状态

### 其他 RAII 示例

- `std::lock_guard`、`std::unique_lock` 和 `std::shared_lock` 可用于管理互斥锁（锁在析构函数中释放）
- `std::ifstream`、`std::ofstream` 和 `std::fstream` 可用于管理文件（文件在析构函数中关闭）
- `std::string` 可用于管理字符串（字符串缓冲区在析构函数中释放）
- `std::vector` 可用于管理动态数组（数组数据在析构函数中释放）

### 第 3.2.9 节

### 异常陷阱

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
  1. 为 T1 分配内存
  2. 构造 T1
  3. 为 T2 分配内存
  4. 构造 T2
  5. 构造 shared_ptr<T1>
  6. 构造 shared_ptr<T2>
  7. 调用 func

- 另一个有问题的顺序：
  1. 为 T1 分配内存
  2. 为 T2 分配内存
  3. 构造 T1
  4. 构造 T2
  5. 构造 shared_ptr<T1>
  6. 构造 shared_ptr<T2>
  7. 调用 func

如果步骤 3 或 4 抛出异常，内存泄漏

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

- 之前有问题的代码行现在执行以下操作：
  1. 以任意顺序执行以下操作：
     - 通过 make_shared<T1> 构造 shared_ptr<T1>
     - 通过 make_shared<T2> 构造 shared_ptr<T2>
  2. 调用 func

- T1 和 T2 对象始终由 shared_ptr 管理，因此如果抛出异常也不会发生内存泄漏

- 在 std::unique_ptr 的上下文中也会出现类似问题，可以通过以类似方式使用 std::make_unique 来解决

- 针对元素类型 T 参数化的栈类模板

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

- 这段代码在异常方面可能存在什么问题？

### 第 3.2.10 节

### 杂项

### safe_add 示例：传统错误处理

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
```





## safe_add 示例：异常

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

### 第 3.2.11 节
### 参考文献

- 1. D. Abrahams. 通用组件中的异常安全性。
  在《计算机科学讲义》中，第 1766 卷，第 69–79 页。
  Springer，2000 年。

  该主题专家撰写的关于异常安全性的优秀教程。

- 2. T. Cargill. 异常处理：一种虚假的安全感。
  C++ Report，6(9)，1994 年 11 月。
  在线可用 http://ptgmedia.pearsoncmg.com/images/
  020163371x/supplements/Exception_Handling_Article.html。

  一篇早期论文，首次引起人们对编写异常安全代码所面临的一些困难的关注。

- 3. C++ 中的异常安全编码，http://exceptionsafecode.com，
  2014 年。

- 4. V. Kochhar，C++ 编译器如何实现异常处理，
  http://www.codeproject.com/Articles/2126/How-a-C-
  compiler-implements-exception-handling，2002 年。

- 5. C++ 常见问题解答 — 异常和错误处理，https://isocpp.org/wiki/faq/exceptions，2016 年。

- Jon Kalb. 异常安全代码，CppCon，美国华盛顿州贝尔维尤，2014 年 9 月 7–12 日。https://youtu.be/W7fIy_54y-w，https://youtu.be/b9xMIKb1jMk，和 https://youtu.be/MiKxfdkMJW8。（此演讲分为三部分。）

- Jon Kalb. C++Now 中的异常安全编码，美国科罗拉多州阿斯彭，2012 年 5 月 13–18 日。（此演讲分为两部分。）

## 第 3.3 节
### 右值引用

### 第 3.3.1 节
### 简介
### 右值引用的动机

- 右值引用在 C++11 中被添加到语言中，以便提供对以下内容的支持：
  - 1. 移动操作；和
  - 2. 完美转发。

- 移动操作用于将一个对象的值传播到另一个对象，与复制操作类似，但移动操作提供的保证较少，从而在许多情况下允许更高的效率和灵活性。

- 完美转发涉及能够将函数参数从模板函数传递到另一个函数（由模板函数调用），同时保留这些参数的某些属性。

- 包含限定符 **const** 和 **volatile** 中一个或两个的类型称为 **cv-限定类型**。

- 不是 cv-限定的类型称为 **cv-非限定类型**。

- 示例：
  类型 `const int` 和 `volatile char` 是 cv-限定的。
  类型 `int` 和 `char` 是 cv-非限定的。

- 由标识符命名的对象或函数称为 **命名的**。

- 无法通过名称引用的对象或函数称为 **未命名的**。

- 示例：
  ```
  std::vector<int> v = {1, 2, 3, 4};
  std::vector<int> w;
  w = v; // w 和 v 是命名的
  w = std::vector<int>(2, 0);
  // w 是命名的
  // std::vector<int>(2, 0) 是未命名的
  ```

### 第 3.3.2 节
### 复制和移动

- 假设我们有两个相同类型的对象，并且希望将一个对象（即源）的值传播到另一个对象（即目标）。
- 这可以通过两种方式之一完成：
  - 1. 复制；或
  - 2. 移动。
- **复制**将源对象的值传播到目标对象，*不修改源对象*。
- **移动**将源对象的值传播到目标对象，并且*允许修改源对象*。
- 移动始终至少与复制一样高效，对于许多类型，移动比复制*更高效*。
- 对于某些类型，*复制没有意义*，而移动有意义（例如，`std::ostream`、`std::istream`）。

- 考虑一个表示一维数组的类。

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

- 从图形上看，数据结构如下所示：

![](img/c86dde5803a22b036ed54d757bc4f205_641_0.png)

- 复制如何实现？

- 移动如何实现？

- 从源 `src` 复制到目标 `dst` 的代码（不包括自我赋值）：

```cpp
delete [] dst.data_;
dst.data_ = new T[src.size_];
dst.size_ = src.size_;
std::copy_n(src.data_, src.size_, dst.data_);
```

- 复制需要：一次数组删除（销毁，内存释放），一次数组 new（内存分配，构造），元素数据复制（复制赋值等），以及更新 `data_` 和 `size_` 数据成员

- 复制过程如下：

![](img/c86dde5803a22b036ed54d757bc4f205_642_0.png)

- 从源 src 移动到目标 dst 的代码：

```cpp
std::swap(src.data_, dst.data_);
std::swap(src.size_, dst.size_);
```

- 移动只需要更新 data_ 和 size_ 数据成员

- 虽然此处未考虑，但如果希望尽快释放内存，也可以释放与 src 关联的数据数组

- 移动过程如下：

![](img/c86dde5803a22b036ed54d757bc4f205_643_0.png)

### 移动与复制

- 移动通常比复制更高效，通常高出很大幅度。

- 因此，我们应该优先使用移动而非复制。

- 当后续代码不依赖于源对象的值时，可以安全地用移动替换复制。

- 如果语言能提供一种机制，在始终保证安全的情况下自动使用移动（而不是复制），那将很方便。

- 出于效率原因，语言最好也能提供一种机制，让程序员可以覆盖正常行为，在已知由于对程序行为的某些特殊额外了解而使该转换安全的情况下强制执行移动（而不是复制）。

- 右值引用提供了上述机制。

### 第 3.3.3 节
### 引用和表达式

- 引用是已存在对象的别名（即昵称）。

- 语言有两种引用：
  - 左值引用
  - 右值引用

- 左值引用用 & 表示（通常读作“ref”）。

```cpp
int i = 5;
int& j = i; // j 是 int 的左值引用
const int& k = i; // k 是 const int 的左值引用
```

- 右值引用用 && 表示（通常读作“ref ref”）。

```cpp
int&& i = 5; // i 是 int 的右值引用
const int&& j = 17; // j 是 const int 的右值引用
```

- 初始化引用的行为称为引用绑定。

- 左值引用和右值引用仅在以下属性方面有所不同：
  - 引用绑定；和
  - 重载决议。

- 表达式是指定计算的一系列运算符和操作数。

- 表达式有一个类型，如果类型不是 void，则有一个值。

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





![](img/c86dde5803a22b036ed54d757bc4f205_648_0.png)

每个表达式都可以归类为以下三类中的*恰好一类*：

- 1. 左值（lvalue）
- 2. 纯右值（prvalue，pure rvalue）
- 3. 将亡值（xvalue，expiring value）

如果一个表达式是左值或将亡值，则称为*广义左值*（glvalue，generalized lvalue）。

如果一个表达式是纯右值或将亡值，则称为*右值*。

每个表达式要么是左值，要么是右值（不能同时是两者）。

移动（而非拷贝）是否安全，取决于涉及的是左值还是右值。

- 左值是一个满足以下条件的表达式：
  - 指定一个函数或对象；且
  - 具有标识（即，占据内存中某个可识别的位置，因此原则上可以取其地址）。

- 命名对象和命名函数是左值。示例：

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

- 字符串字面量是左值。示例: "Hello World"

- 命名的右值引用是左值。示例：

```cpp
int&& i = 1 + 3;
int j = i; // i is lvalue
```

- 指向函数的右值引用（无论是命名还是未命名）是左值。

当源是左值时，使用移动（而非拷贝）*不保证安全*（因为其他代码可以通过名称或通过指针或引用访问关联对象）。

示例：

```cpp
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

- 纯右值（pure rvalue）是一个满足以下条件的表达式：
  - 是临时对象或其子对象，或与对象不关联的值；且
  - 没有标识。

- 纯右值是右值的一种。

- 临时对象是纯右值。示例：

```cpp
std::vector<int> v;
v = std::vector<int>(10, 2);
// std::vector<int>(10, 2) is prvalue
std::complex<double> u;
u = std::complex<double>(1, 2);
// std::complex<double>(1, 2) is prvalue
```

- 返回类型不是引用类型的函数调用是纯右值。示例：

```cpp
int func();
int i = func(); // func() is prvalue
```

- 除字符串字面量外的所有字面量都是纯右值。示例：

```cpp
double pi = 3.1415; // 3.1415 is prvalue
int i = 42; // 42 is prvalue
i = 2 * i + 1; // 2 and 1 are prvalues
char c = 'A'; // 'A' is prvalue
```

- 某些内置运算符（例如 +、-）产生的结果是纯右值。示例：

```cpp
int i, j;
i = 3 + 5; // 3 + 5 is prvalue
j = i * i; // i * i is prvalue
```

- this 关键字是一个纯右值表达式。

- 纯右值不需要关联任何存储。

- 不要求纯右值表达式具有存储，这使编译器在为这些表达式生成代码时拥有更多自由。

```cpp
int i = 2;
// 2 is prvalue and need not ever be stored in memory
```

- 当源是纯右值时，使用移动（而非拷贝）*始终安全*（因为纯右值不能对应于具有标识的对象）。

- 示例（从临时对象移动）：

```cpp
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

## 将亡值

- 将亡值（expiring value）是一个满足以下条件的表达式：
  - 引用一个对象（通常在其生命周期接近结束时）；
  - 具有标识；且
  - 被认为可以安全地用作移动的源。

- 将亡值是右值的一种。

- 将亡值是涉及右值引用的某些表达式的结果。

- 调用返回类型为右值引用类型的函数的结果是将亡值。示例：

```cpp
std::string s("Hello");
std::string t = std::move(s); // std::move(s) is xvalue
```

- 在上述示例中，模板函数 std::move 将其参数转换为将亡值（因为它返回右值引用类型）。

- 指向对象的未命名右值引用是将亡值。

```cpp
std::string s("Hello");
std::string t;
t = static_cast<std::string&&>(s);
// static_cast<std::string&&>(s) is xvalue
```

## 移动与将亡值

- 当源是将亡值时，使用移动（而非拷贝）被认为是安全的。

- 示例（强制移动）：

```cpp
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

- 函数 std::move 仅允许将对象视为可以安全地用作移动源，但不执行移动。

## 移动与左值和右值

关于将值从一个对象传播到另一个对象，我们可以将前述结果总结如下。

如果源是*右值*（即纯右值或将亡值），使用移动而非拷贝是*始终安全*的。

如果源是*左值*，使用移动而非拷贝*不保证安全*。

如果语言能提供一种机制，在右值情况下自动允许使用移动，在其他情况下使用拷贝，那将是非常理想的。

事实上，语言正是如此做的。

左值和右值都可以是可修改的或不可修改的。

示例：

```cpp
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

类类型的右值可以具有 cv 限定类型，而非类类型的右值始终具有非 cv 限定类型。

示例：

```cpp
const int getConstInt(); // const is ignored
const std::string getConstString();
int i = getConstInt();
// getConstInt() is modifiable rvalue of type int
// (not const int)
std::string s = getConstString();
// getConstString() is nonmodifiable rvalue
```

```cpp
#include <iostream>
#include <string>
#include <utility>

std::string& func1(std::string& x) {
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
    // a += hello?

    b = func1(a);
    // func1(a)? b = func1(a)?
    std::cout << b << '\n';
}
```

## 内置运算符、右值和左值

- 除下文所述例外情况外，所有内置运算符都要求操作数是右值。

- 以下每个内置运算符的操作数必须是左值：
  - 取地址（即一元 &），
  - 前缀和后缀自增（即 ++），
  - 前缀和后缀自减（即 --）

- 以下内置运算符的左操作数必须是左值：
  - 赋值（即 =）
  - 复合赋值（例如 +=、-=、*=、/= 等）

- 除下文所述例外情况外，所有内置运算符产生的结果都是右值。

- 以下运算符产生的结果是左值：
  - 下标（即 []）
  - 解引用（即一元 *）
  - 赋值（即 =）和复合赋值（例如 +=、-= 等）
  - 前缀自增（即 ++）和前缀自减（即 --）
  - 调用返回引用类型的函数的函数调用（即 ()）
  - 强制转换为引用类型





### 第 3.3.4 节

## 引用绑定与重载决议

- 对于*类类型*的运算符，其操作数是否要求为左值或右值，或其结果是否产生左值或右值，由运算符函数的参数类型和返回类型决定。

- 成员选择运算符可能产生左值或右值，具体取决于运算符的使用方式。（该行为相当直观。）

- 三元条件运算符产生的结果的左值/右值属性和类型，取决于运算符的使用方式。

- 提供了从左值到右值的隐式转换，可用于大多数（但不是全部）情况。

- 示例：

```cpp
int i = 1;
int j = 2;
int k = i + j;
// operands of + must be rvalues
// i and j converted to rvalues
```

- 左值引用和右值引用可以绑定的表达式种类不同。

- 对于非引用类型 T（如 `int` 或 `const int`），下面示例中的每个方框可以合法放置哪些类型的表达式？

```cpp
T& r = [ ];
T&& r = [ ];
```

- 左值引用和右值引用在重载决议方面的行为也不同。

- 设 T 为未加 cv 限定的非引用类型。下面示例中将调用 `func` 的哪个重载？

```cpp
T operator+(const T&, const T&);
void func(const T&);
void func(T&&);
T x;
func(x); // calls which version of func?
func(x + x); // calls which version of func?
```

- 绑定到引用时，禁用从左值到右值的隐式转换。

- 左值引用可以绑定到左值，只要这样做不会导致任何 cv 限定符的丢失。

```cpp
const int i = 0;
int& r1 = i; // ERROR: drops const
const int& r2 = i; // OK
const volatile int& r3 = i; // OK
```

- 为保证 const 和 volatile 正确性，必须避免 cv 限定符的丢失。

- 同样，右值引用可以绑定到右值，只要这样做不会导致任何 cv 限定符的丢失。

```cpp
const std::string getValue();
std::string& r1 = getValue(); // ERROR: drops const
const std::string& r2 = getValue(); // OK
```

- 同样，为保证 const 和 volatile 正确性，必须避免 cv 限定符的丢失。

- 左值引用只能绑定到右值，条件是这样做不会导致任何 cv 限定符的丢失，且该左值引用为 const。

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

- 允许右值引用绑定到左值将违反类型安全重载原则，这可能导致微妙的 bug。

## 为什么右值引用不能绑定到左值

实际上，将右值引用引入语言是为了让函数知道其引用参数是否绑定到一个可以安全修改其值而不影响其他代码的对象，即右值（也就是临时对象或 xvalue）。

由于右值引用只能绑定到右值，因此函数的任何右值引用参数都*保证*绑定到临时对象或 xvalue。

示例：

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

如果右值引用可以绑定到左值，则上述保证将无法成立，因为右值引用可能会引用一个其值不能安全更改的对象，即左值。

- 如果非 const 左值引用可以绑定到右值，临时对象可能会在许多不希望的情况下被修改。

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

## 引用绑定摘要

| | T | const T | volatile T | const volatile T | T | const T | volatile T | const volatile T |
|---|---|---|---|---|---|---|---|---|
| T& | ✓ | C | V | C,V | ✗ | ✗ | ✗ | ✗ |
| const T& | ✓ | ✓ | V | V | ✗ | ✗ | ✗ | ✗ |
| volatile T& | ✓ | ✗ | ✓ | C | ✗ | ✗ | ✗ | ✗ |
| const volatile T& | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| T& | ✗ | ✗ | ✗ | ✗ | ✓ | C | V | C,V |
| const T& | ✓ | ✓ | V | V | ✓ | ✓ | V | V |
| volatile T& | ✗ | ✗ | ✗ | ✗ | ✓ | C | ✓ | C |
| const volatile T& | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✓ | ✓ |

✓: 允许 C: 去除 const V: 去除 volatile ✗: 其他

## 引用绑定示例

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

## 重载决议

- 左值强烈偏好绑定到左值引用。

- 右值强烈偏好绑定到右值引用。

- 可修改的左值和右值弱偏好绑定到非 const 引用。

## 重载决议摘要

| | T | const T | volatile T | const volatile T | T | const T | volatile T | const volatile T |
|---|---|---|---|---|---|---|---|---|
| T&& | 1 | | | | | | | |
| const T&& | 2 | 1 | | | | | | |
| volatile T&& | 2 | | 1 | | | | | |
| const volatile T&& | 3 | 2 | 2 | 1 | | | | |
| T& | | | | | 1 | | | |
| const T& | 4 | 3 | | | 2 | 1 | | |
| volatile T& | | | | | 2 | | 1 | |
| const volatile T& | | | | | 3 | 2 | 2 | 1 |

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

## 重载示例 2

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
func(const std::string&) called
*/
```




## 为什么右值引用不能绑定到左值（再探）

如果右值引用能够绑定到左值，这将违反类型安全重载的原则。

```cpp
#include <iostream>
#include <string>
template <class T>
class Container {
public:
// ...
// Forget to provide the following function:
// void push_back(const T& value); // Copy semantics
void push_back(T&& value); // Move semantics
private:
// ...
};
int main() {
std::string s("Hello");
Container<std::string> c;
// What would happen here if lvalues
// could bind to rvalue references?
c.push_back(s);
std::cout << s << '\n';
}
```

### 第 3.3.5 节

### 移动

- 如果类 T 的非模板构造函数可以用一个类型为 T&&、const T&&、volatile T&& 或 const volatile T&& 的参数来调用，则它是移动构造函数。

- 示例（假设未进行优化）：

```cpp
struct T {
  T();
  T(const T&); // copy constructor
  T(T&&); // move constructor
};
T func(int);
T a(func(1)); // calls T::T(T&&)
T b = a; // calls T::T(const T&)
```

- 移动赋值运算符 T::operator= 是类 T 的非静态非模板成员函数，且恰有一个类型为 T&&、const T&&、volatile T&& 或 const volatile T&& 的参数。

- 示例（假设未进行优化）：

```cpp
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

- 从图示上看，该数据结构如下：

![](img/c86dde5803a22b036ed54d757bc4f205_679_0.png)

## 未使用移动构造/赋值的示例

```cpp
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
    ~Vector() {delete[] data_;}
// ...
private:
    T* data_; // pointer to element data
    unsigned int size_; // number of elements
};
typedef Vector<std::complex<double>> Vec;
Vec getVector() {return Vec(1000, {0.0, 1.0});}

int main() {
    Vec v(0);
    Vec w = getVector(); // construct from temporary object
    v = Vec(2000, {1.0, 2.0}); // assign from temporary object
}
```

## 使用移动构造/赋值的示例

```cpp
#include <algorithm>
#include <complex>

template <class T>
class Vector {
public:
Vector(unsigned int size, T value = 0) : data_(new T[size]), size_(size)
{ std::fill_n(data_, size, value); }
Vector(const Vector& a) : data_(new T[a.size_]), size_(a.size_)
{ std::copy_n(a.data_, a.size_, data_); }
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
{ a.size_ = 0; a.data_ = nullptr; }
// Move assignment operator
Vector& operator=(Vector&& a) {
std::swap(size_, a.size_); std::swap(data_, a.data_);
return *this;
}
~Vector() { delete[] data_; }
// ...
private:
T* data_; // pointer to element data
unsigned int size_; // number of elements
};
typedef Vector<std::complex<double>> Vec;
Vec getVector() { return Vec(1000, {0.0, 1.0}); }

int main() {
Vec v(0);
Vec w = getVector(); // construct from temporary object
v = Vec(2000, {1.0, 2.0}); // assign from temporary object
}
```

- 如前所述，绑定到可修改右值的函数引用参数可以安全地被修改（即，函数外部无可观察的行为变化）。

- 有时，即使通常不允许，也可能希望允许使用移动而非复制。

- 我们可以通过强制转换为非 const 右值引用来允许移动。

- 这种强制转换可以通过 std::move 完成，它在头文件 utility 中声明为：

```cpp
template <class T>
constexpr typename std::remove_reference<T>::type&&
move (T&&) noexcept;
```

- 对于类型 T 的对象 x，std::move (x) 类似于 static_cast<T&&> (x) 但节省了输入，并且当 T 是引用类型时仍能正确工作（这是一个尚未讨论的技术细节）。

- 在 C++11 之前，交换函数（如 `std::swap`）通常如下所示：

```cpp
template <class T>
void swap(T& x, T& y) {
   T tmp(x); // copy x to tmp
   x = y; // copy y to a
   y = tmp; // copy tmp to y
}
```

- 在上述代码中，交换需要三次复制操作（即一次复制构造函数调用和两次复制赋值运算符调用）。

- 对于许多类型 T，这种复制的使用效率非常低。

- 此外，上述代码要求 T 必须可复制（即 T 具有复制构造函数和复制赋值运算符）。

- 在 C++11 中，我们可以编写一个更好的交换函数。

- 自 C++11 起，交换函数通常如下所示：

```cpp
template <class T>
void swap(T& x, T& y) {
    T tmp(std::move(x)); // move x to tmp
    x = std::move(y);    // move y to x
    y = std::move(tmp);  // move tmp to y
}
```

- 函数 `std::move` 将其参数强制转换为右值引用。

- 假设 `T` 提供移动构造函数和移动赋值运算符，交换需要三次 `move` 操作（即一次移动构造函数调用和两次移动赋值运算符调用）和 `no copying`。

- 上述使用 `std::move` 是避免复制所必需的。

- 通过区分左值和右值，我们可以编写更高效的代码。

- 场景 1：

```cpp
void doSomething(std::complex<double>& z) {
    // can the caller detect a change in z?
}
std::complex<double> z(1.0, 0.0);
doSomething(z);
```

- 场景 2：

```cpp
void doSomething(std::complex<double>&& z) {
    // can the caller detect a change in z?
}
doSomething(std::complex<double>(1.0, 2.0));
```

- 绑定到可修改右值的函数参数可以在不产生函数外部任何可观察效果的情况下被更改。

- 这使我们在处理其值变化无法被观察到的对象时拥有更大的自由度。

- 例如，这种自由度可以用来用移动替代某些复制。

## 带引用限定符的成员函数

- 每个非静态成员函数都有隐式参数 *this*

- 可以为隐式参数提供引用限定符

- 允许根据 *this* 的左值/右值性质重载成员函数

- 不能在单个重载集中混合引用限定符和非引用限定符

- 提供了对左值和右值情况进行不同处理的机制

- 有助于促进移动语义或防止不适用于左值或右值的操作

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

int main(){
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
    // ...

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

## 移动语义和 *this 参数

```cpp
#include <iostream>
#include <vector>
#include <utility>

class Buffer {
public:
    Buffer(char value = 0) : data_(1024, value) {}
    void data(std::vector<char>& x) const &
    { x = data_; }
    void data(std::vector<char>& x) &&
    { x = std::move(data_); }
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

### 第 3.3.6 节

### 引用折叠和转发引用

### 对引用的引用

- 不允许对引用的引用，因为这种结构显然没有意义。

```cpp
int i = 0;
int& & j = i; // ILLEGAL: reference to reference
```

- 虽然不能直接创建对引用的引用，但在多种上下文中可以间接产生对引用的引用。

- typedef 名称：

```cpp
typedef int& RefToInt;
typedef RefToInt& T; // reference to reference
```

- 模板函数参数：

```cpp
template <class T> T func(const T& x) {return x;}
int x = 1;
func<int&>(x); // reference to reference
```

- decltype 说明符：

```cpp
int i = 1;
decltype((i))& j = i; // reference to reference
```

- **auto 说明符：**
  - `int i = 0;`
  - `auto&& j = i; // reference to reference`

- **类模板：**
  - `template <class T>`
  - `struct Thing {`
  - `    void func(T&&) {} // reference to reference`
  - `    // if T is reference type`
  - `};`
  - `Thing<int&> x;`

- 如果在类型分析过程中得到对引用类型的引用，则通过称为**引用折叠**的过程将对引用的引用转换为简单引用。

- 令 `TR` 表示对类型 `T` 的引用（其中 `T` 可能带有 cv 限定）。

- 引用折叠的效果总结如下。

| 折叠前 | 折叠后 |
|---|---|
| TR& | T& |
| const TR& | T& |
| volatile TR& | T& |
| const volatile TR& | T& |
| TR&& | TR |
| const TR&& | TR |
| volatile TR&& | TR |
| const volatile TR&& | TR |

- 换句话说：

- 对任何引用的左值引用产生左值引用。

- 对左值引用的右值引用产生左值引用。

- 对右值引用的右值引用产生右值引用。

- 应用于引用类型的任何 cv 限定符都会被丢弃（因为 cv 限定符不能应用于引用）。

- 由于引用折叠，T&& 语法不一定总是右值引用。示例：

```cpp
typedef int& IntRef;
int i = 0;
IntRef&& r = i; // r is int& (i.e., lvalue reference)
```

- 示例：

```cpp
typedef int& IntRef;
typedef int&& IntRefRef;
typedef const int&& ConstIntRefRef;
typedef const int& ConstIntRef;
typedef const IntRef T1; // T1 is int&
typedef const IntRefRef T2; // T2 is int&
typedef IntRefRef&& T3; // T3 is int&
typedef ConstIntRef& T4; // T4 is const int&
typedef ConstIntRefRef&& T5; // T5 is const int&
```

- 示例：

```cpp
int i = 0;
int& j = i;
auto&& k = j;
// j cannot be inferred to have type int
// since rvalue reference cannot be bound to lvalue
// j inferred to have type int&
// reference collapsing of int& && yields int&
```

### 转发引用

- 在模板参数的类型推导上下文中出现的未 cv 限定的右值引用称为转发引用。

- 模板函数模板参数的类型推导定义旨在促进完美转发。

- 考虑以下模板参数类型推导场景：

```cpp
template<class T>
void f(T&& p);
f(expr); // invoke f
```

- 令 E 表示表达式 expr 的类型。然后类型 T 推导如下：

- 如果 expr 是左值，则 T 推导为 E&，在这种情况下引用折叠产生的 p 的类型为 E&。

- 如果 expr 是右值，则 T 推导为 E，在这种情况下 p 的类型为 E&&。

- 因此，如果 expr 是左值，则类型 T&& 为左值引用类型；如果 expr 是右值，则为右值引用类型。

- 因此，可以在 f 内部根据 T&& 是左值引用类型还是右值引用类型来确定 expr 的左值/右值属性。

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
    // p has type int&
    f(std::move(i));
    // std::move(i) is rvalue with type int&
    // T is int
    // p has type int&
}
```

### 第 3.3.7 节

### 完美转发

- 完美转发是将模板函数的参数传递给另一个函数的行为：
  - 不拒绝任何可以传递给该其他函数的参数
  - 不丢失关于参数的 cv 限定或左值/右值属性的任何信息；并且
  - 而不需要重载。

- 例如，在 C++03 中，完美转发的最佳近似会将所有右值转换为左值，并至少需要两个（通常更多）重载。

- 考虑一个 *模板* 函数 `wrapper` 和另一个函数 `func`，它们各接受一个参数。

- 假设我们希望将 `wrapper` 的参数完美转发给 `func`。

- 函数 `wrapper` 除了简单地调用 `func` 之外不做其他事情。

- 在此过程中，`wrapper` 必须将其实际参数传递给 `func`。

- 此过程必须这样进行，使得 `wrapper` 的参数和 `func` 的参数具有*相同属性*（即在 cv 限定符和左值/右值属性方面匹配）。

- 换句话说，以下两个函数调用必须具有*相同行为*，其中 `expr` 表示任意表达式：

```
wrapper(expr);
func(expr);
```

- 此类完美转发问题的解决方案证明比最初看起来更加困难。

### 完美转发示例：首次尝试失败

- 对于我们的第一次尝试，我们为（模板）函数 wrapper 提出了以下代码：

```cpp
template <class T>
void wrapper(T p) {
    func(p);
}
```

- 如果 func 按引用传递其参数，那么 wrapper 和 func（使用相同参数）的调用可能具有不同的行为。

- 例如，假设我们有以下声明：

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

- 问题：原始参数和转发参数是*不同的对象*。

- 对于我们的第二次尝试，我们为（模板）函数 wrapper 提出了以下代码：

```cpp
template <class T>
void wrapper(T& p) {
    func(p);
}
```

- 例如，如果函数参数是右值（如非字符串字面量或临时对象），那么 wrapper 和 func（使用相同参数）的调用可能具有不同的行为。

- 例如，假设我们有以下声明：
  `void func(int); // uses pass by value`

- 那么，以下两个函数调用*不等价*：

```
wrapper(42);
// T is deduced as int
// ERROR: cannot bind rvalue to
// nonconst lvalue reference

func(42);
// OK
```

- 问题：原始参数和转发参数在*左值/右值属性*方面不匹配。





- 对于我们的第三次尝试，我们为（模板）函数包装器提出以下代码：
  ```cpp
  template <class T>
  void wrapper(const T& p) {
      func(p);
  }
  ```

- 例如，如果函数参数是一个非 const 对象，对 wrapper 和 func（使用相同参数）的调用将具有不同的行为。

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

- 问题：原始参数和转发参数在 cv-限定符方面不匹配。

- 最后，我们为（模板）函数包装器提出以下代码：
  ```cpp
  template <class T>
  void wrapper(T&& p) {
      func(static_cast<T&&>(p));
  }
  ```

- 现在考虑，例如，以下场景：
  ```cpp
  int i = 42;
  const int ci = i;
  int& ri = i;
  const int& rci = i;
  wrapper(expr); // invoke wrapper
  ```

- 参数 p 是表达式 expr 所产出对象的别名。

- 参数 expr 和传递给 func 的参数在 cv-限定符和左值/右值性方面匹配。

| expr | 类型 | 类别 | T | 类型 (T&&) | 类别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| i | int | 左值 | int& | int& | 左值 |
| ci | const int | 左值 | const int& | const int& | 左值 |
| ri | int& | 左值 | int& | int& | 左值 |
| rci | const int& | 左值 | const int& | const int& | 左值 |
| 42 | int | 右值 | int | int&& | 右值 |

- 虽然我们在上一张幻灯片中只考虑了一个特定场景，但该解决方案普遍适用。

- 也就是说，上一张幻灯片中的 `wrapper` 函数将完美转发其单个参数，无论该参数是什么（或涉及 `func` 的哪个重载）。

- 因此，我们在单参数情况下得到了完美转发问题的通用解决方案。

- 该解决方案易于扩展到任意数量的参数。

## std::forward 模板函数

- 为了避免在转发参数时需要显式类型转换操作，标准库提供了专门用于执行此类类型转换的 `std::forward` 函数。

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

- 如果 T 是左值引用类型，则表达式 `forward<T>(a)` 是左值，否则是右值。

- 使用 `std::forward` 而不是显式类型转换可以提高代码可读性，因为它明确了程序员的意图。

- 我们现在重新审视之前的完美转发示例。

- 在之前的示例中，完美转发由以下函数执行：
  ```cpp
  template <class T>
  void wrapper(T&& e) {
      func(static_cast<T&&>(e));
  }
  ```

- 然而，上述代码可以通过重写以使用 `std::forward` 来提高可读性，如下所示：
  ```cpp
  template <class T>
  void wrapper(T&& e) {
      func(std::forward<T>(e));
  }
  ```

## 转发示例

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

- 包装器函数只是用于调用另一个函数的函数，可能伴有一些额外处理。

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

- 通常，工厂函数使用完美转发来将参数传递给执行实际对象创建的构造函数。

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

- 许多容器类提供一种直接在容器内创建新元素的操作，通常称为 emplace 操作。

- 执行 emplace 操作的成员函数的某些或所有参数对应于构造函数调用的参数。

- 因此，emplace 操作通常采用完美转发。

- 执行 emplace 操作的成员函数将其某些或所有参数转发给负责实际创建新对象的构造函数。

- 标准库中 emplace 操作的一些示例包括：
  - std::list 类：emplace, emplace_back, emplace_front
  - std::vector 类：emplace, emplace_back
  - std::set 类：emplace, emplace_hint
  - std::forward_list 类：emplace_front, emplace_after

## 其他完美转发示例

- `std::thread` 构造函数使用转发将参数传递给线程函数

- `std::packaged_task` 函数调用运算符使用转发将参数传递给关联函数

- `std::async` 使用转发将参数传递给指定的可调用实体

- `std::make_unique` 将参数转发给 `std::unique_ptr` 构造函数

- `std::make_shared` 将参数转发给 `std::shared_ptr` 构造函数

- `std::make_pair` 将参数转发给 `std::pair` 构造函数

- `std::make_tuple` 将参数转发给 `std::tuple` 构造函数

### 第 3.3.8 节

## 参考文献

1. S. Meyers. C++11 中的通用引用. Overload, 111:8–12, 2012 年 10 月.
2. T. Becker. C++ 右值引用解释, 2013, http://thbecker.net/articles/rvalue_references/section_01.html
3. E. Bendersky. 理解 C 和 C++ 中的左值和右值, 2011, http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c
4. E. Bendersky. C++ 中的完美转发和通用引用, 2014, http://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c/
5. M. Kilpelainen. 左值和右值. Overload, 61:12–13, 2004 年 6 月.

6. H. E. Hinnant. 转发, ISO/IEC JTC1/SC22/WG21/N2951, 2009 年 9 月 27 日, http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2951.html
7. H. Hinnant 和 D. Krugler. US 90 号提案的拟议措辞, ISO/IEC JTC1/SC22/WG21/N3143, 2010 年 10 月 15 日, http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3143.html




- S. Meyers, C++11 中的通用引用，C++ and Beyond，美国北卡罗来纳州阿什维尔，2012 年 8 月 5–8 日。https://channel9.msdn.com/Shows/Going+Deep/Cpp-and-Beyond-2012-Scott-Meyers-Universal-References-in-Cpp11。
  此演讲讨论了右值/转发引用。

- S. Meyers, 完美转发探险，Facebook C++ 会议，美国加利福尼亚州门洛帕克，2012 年 6 月 2 日。https://www.facebook.com/Engineering/videos/10151094464083109。
  此演讲介绍了完美转发，并讨论了诸如如何特化转发模板以及如何处理转发与 pimpl 惯用法之间的交互等问题。

## 第 3.4 节

### 并发

### 第 3.4.1 节

### 预备知识

![](img/c86dde5803a22b036ed54d757bc4f205_718_0.png)

- 核心是独立的处理单元，用于读取和执行程序指令，由寄存器、算术逻辑单元（ALU）、控制单元和通常的缓存组成。
- 处理器是由一个或多个核心、外部总线接口以及可能的共享缓存组成的计算元素。
- 线程是一组指令（可由核心执行）。
- 在任何给定时间，核心可以执行一个线程，或者，如果核心支持同时多线程（如超线程），则可以执行多个线程。
- 在同时多线程的情况下，线程共享核心的资源。
- 拥有一个以上核心的处理器称为多核处理器。
- 大多数现代处理器都是多核的。
- 多核处理器可以同时执行多个线程。

- 如果多核处理器的所有核心都相同，则称其为同构。
- 如果多核处理器具有多种类型的核心，则称其为异构。
- 可能会使用不同类型的核心，以便：
  - 提供不同类型的功能（例如，CPU 和 GPU）
  - 提供不同级别的性能（例如，高性能 CPU 和节能 CPU）

### 内存层次结构

![](img/c86dde5803a22b036ed54d757bc4f205_720_0.png)

- 系统中存储程序指令和数据的组件称为主内存。
- 缓存是用于存储来自主内存的指令和/或数据副本的快速内存。
- 与处理器核心的速度相比，主内存非常慢。
- 由于主内存的延迟，缓存对于良好的性能至关重要。
- 指令缓存和数据缓存可以是分离的，也可以是统一的（即合并的）。
- 缓存可以局限于单个核心，也可以在两个或多个核心之间共享。
- 最低级别（即 L1）缓存通常位于核心上且局限于该核心。
- 高级别（即 L2、L3、...、LL [最后一级]）缓存通常在某些或所有核心之间共享。

- Intel Core i7-3820QM 处理器（2012 年 Q2）
  - 用于 Lenovo W530 笔记本电脑
  - 64 位，2.7 GHz
  - 128/128 KB L1 缓存，1 MB L2 缓存，8 MB L3 缓存
  - 4 个核心
  - 8 个线程（每个核心 2 个线程）

- Intel Core i7-5960X 极致版处理器（2014 年 Q3）
  - 面向台式机/笔记本电脑
  - 64 位，3 GHz
  - 256/256 KB L1 缓存，2 MB L2 缓存，20 MB L3 缓存
  - 8 个核心
  - 16 个线程（每个核心 2 个线程）

- Intel Xeon 处理器 E7-8890 v2（2014 年 Q1）
  - 面向服务器
  - 64 位，2.8 GHz
  - 480/480 KB L1 缓存，3.5 MB L2 缓存，37.5 MB L3 缓存
  - 15 个核心
  - 30 个线程（每个核心 2 个线程）

- Qualcomm Snapdragon 805 SoC（2014 年 Q1）
  - 用于 Google Nexus 6
  - 32 位 2.7 GHz 四核 Qualcomm Krait 450（ARMv7-A）
  - 16/16 KB L1 缓存（每个核心），2 MB L2 缓存（共享）
  - 600 MHz Qualcomm Adreno 420 GPU

- Samsung Exynos 5 Octa 5433 SoC
  - 用于 Samsung Galaxy Note 4
  - 高性能 1.9 GHz 四核 ARM Cortex-A57 与节能 1.3 GHz 四核 ARM Cortex-A53 配对（big.LITTLE）；均为 32 位（支持 64 位但已禁用）（ARMv8-A）
  - Cortex-A57：48/32 KB L1 缓存，512 KB 至 2 MB L2 缓存
  - 700 MHz Mali-T760MP6 GPU

- Apple A8 SoC（2014 年）
  - 用于 Apple iPhone 6、Apple iPhone 6 Plus
  - 64 位 1.4 GHz 双核 CPU（ARMv8-A）
  - 64/64 KB L1 缓存（每个核心），1 MB L2 缓存（共享），4 MB L3 缓存
  - PowerVR Series 6XT GX6450（四核）GPU

### 为什么需要多核处理器？

- 在过去，通过*更高的时钟频率*获得更大的处理能力
- *时钟频率已停止上升*，最高约为 5 GHz（自 2005 年左右以来变化不大）
- 功耗与时钟频率成线性关系，与电压成平方关系，但更高的频率通常需要更高的电压；因此，考虑频率和电压的共同影响，功耗大约随频率的*立方*增长
- 功耗增加意味着*散热量增加*
- 更高的时钟频率会导致处理器*过热*
- 晶体管数量*仍在增加*（摩尔定律：自 20 世纪 60 年代以来，晶体管数量大约每 18 个月翻一番）
- 与其提高处理器核心的时钟频率来增加处理能力，不如简单地*增加更多处理器核心*
- 在时钟频率为 f 的 n 个核心运行时，其功耗显著低于时钟频率为 nf 的单个核心，且产生的热量更少
- 采用多核可以在*功耗更低*和*散热量更少*的情况下获得*更大的处理能力*

### 第 3.4.2 节

### 多线程编程

- **线程**是一组指令，可由操作系统调度器独立管理。
- **进程**提供程序执行所需的资源（例如，地址空间、文件和设备）以及至少一个执行线程。
- 进程的所有线程共享**相同**的地址空间。
- **并发**是指多个线程在时间段内（即从执行开始到结束）执行，这些时间段*重叠*（但不要求任何线程同时运行）。
- **并行**是指多个线程*同时*执行的情况。
- 并发可以通过以下方式实现：
  1. 多个单线程进程；或
  2. 一个多线程进程。
- 通常更倾向于使用单个多线程进程，因为在单个进程中，线程之间可以更轻松地共享数据，原因是线程具有共同的地址空间。

### 为什么使用多线程？

- 使所有处理器核心保持忙碌（即*充分利用*所有核心）。
  - 大多数现代系统都有多个处理器核心，原因是拥有多个处理器或一个多核处理器。
  - 单个线程无法充分利用此类系统中可用的计算资源。
- 使进程保持*响应*。
  - 在图形应用程序中，在应用程序执行 I/O 等慢速操作时，保持 GUI 响应。
  - 在网络服务器应用程序中，在处理已建立的连接的同时，保持服务器对新连接的响应。
- *简化*协作任务的编码。
  - 某些程序由几个逻辑上不同的任务组成。
  - 与其让程序管理执行不同任务相关计算的时间，不如将每个任务放在单独的线程中，由操作系统进行调度。
  - 对于某些类型的应用程序，多线程可以显著降低程序的概念复杂性。

### 第 3.4.3 节

### 多线程编程模型

- 内存模型（也称为内存一致性模型）是对读写操作对内存系统影响的正式规范，实际上描述了内存对程序的表现形式。
- 内存模型对于多线程程序的语义得到良好定义至关重要。
- 内存模型必须解决诸如以下问题：
  - 排序
  - 原子性
- 内存模型影响：
  - 可编程性（即编程的难易程度）
  - 性能
  - 可移植性




如果多线程程序的运行环境满足以下条件，则称其具有顺序一致性（SC）：程序的任何执行结果都与所有线程的操作按某个顺序串行执行的结果相同，并且每个单独线程的操作在此序列中按照程序指定的顺序出现。

换句话说，在多线程程序的顺序一致性执行中，线程的行为就好像它们的操作只是简单地交错执行一样。

考虑下面所示的多线程程序（包含两个线程），其中 x、y、a 和 b 均为整型变量，且初始值均为零。

```
Thread 1 Code
x = 1;
a = y;

Thread 2 Code
y = 1;
b = x;
```

该程序的一些顺序一致性执行包括：

- x = 1; y = 1; b = x; a = y;
- y = 1; x = 1; a = y; b = x;
- x = 1; a = y; y = 1; b = x;
- y = 1; b = x; x = 1; a = y;

## 顺序一致性（SC）内存模型

- 由于 SC 意味着内存必须以特定方式行为，SC 隐式地定义了一个内存模型，即 SC 内存模型。
- 特别是，SC 意味着每个写操作都是原子的，并且对所有线程同时可见。
- 因此，在 SC 模型下，所有线程都看到内存上的写操作以相同的顺序原子地发生，从而使所有线程对内存具有一致的视图。
- SC 模型排除（或使极其困难）许多硬件优化，例如：
  - 存储缓冲区
  - 缓存
  - 指令乱序执行
- SC 模型还排除许多编译器优化，包括：
  - 加载和存储的重排序
- 虽然 SC 模型非常直观，但在性能方面代价非常高。

- 考虑下面代码所示的程序，其中 x 和 y 为整型变量，且初始值均为零。

```
Original Thread 1 Code
x = 1;
y = 1;
// ...
```

- 假设在优化期间，编译器将上述代码转换为下面所示的代码，实际上重排序了两个存储操作。

```
Optimized Thread 1 Code
y = 1;
x = 1;
// ...
```

- 优化后代码的执行与原始代码的顺序一致性执行无法区分。
- 优化后的程序运行起来就像是原始程序一样。
- 在单线程程序中，加载和存储可以重排序而不会使 SC 模型失效（前提是正确考虑了数据依赖关系）。

## 加载/存储重排序示例：多线程

- 考虑向程序中添加第二个线程，得到下面的代码。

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

- 假设编译器对线程 1 的代码进行了与上一张幻灯片相同的优化，得到下面的代码。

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

- 线程 2 可以观察到 x 和 y 被以错误的顺序修改（即与 SC 执行不一致的顺序）。
- 线程 2 中的断言在原始程序中永远不会失败，但在优化后的程序中有时会失败。
- 在多线程程序中，如果要维持 SC，必须避免加载和存储的重排序。

- 考虑下面的程序，其中 x、y、a 和 b 为整型变量，且初始值均为零。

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

该程序的一些可能的顺序一致性执行包括：

- x = 1; y = 1; b = x; a = y;（a 为 1，b 为 1）
- y = 1; x = 1; a = y; b = x;（a 为 1，b 为 1）
- x = 1; a = y; y = 1; b = x;（a 为 0，b 为 1）
- y = 1; b = x; x = 1; a = y;（a 为 1，b 为 0）

- 在程序的每个顺序一致性执行中，“x = 1;”或“y = 1;”之一必须首先执行。
- 如果“x = 1;”首先执行，则 b 不能被赋值为 0。
- 如果“y = 1;”首先执行，则 a 不能被赋值为 0。
- 没有顺序一致性执行会导致 a 和 b 都为 0。

## 处理器

## 内存

寄存器
(1)
存储缓冲区
写入 r 到 x

x

(1) 将数据从寄存器传输到存储缓冲区
(2) 将存储缓冲区刷新到内存

| 核心 1 | | 核心 2 | | 内存 | |
| :--- | :--- | :--- | :--- | :---: | :---: |
| 代码 | 存储缓冲区 | 代码 | 存储缓冲区 | x | y |
| `x = 1;` | 写入 1 到 x 待处理 | | | 0 | 0 |
| | 无变化 | `y = 1;` | 写入 1 到 y 待处理 | 0 | 0 |
| `a = y;`<br>`//a = 0;` | 无变化 | | 无变化 | 0 | 0 |
| | 无变化 | `b = x;`<br>`//b = 0;` | 无变化 | 0 | 0 |
| | 写入 1 到 x 已完成 | | 无变化 | 1 | 0 |
| | | | 写入 1 到 y 已完成 | 1 | 1 |

- 该程序的执行导致 a 和 b **都**为 0，这 *违反 SC*。
- 该程序的行为就好像每个线程中的代码行被 *重排序*（即反转），产生：`a = y; b = x; x = 1; y = 1;`。
- 如果要维持 SC，必须避免使用存储缓冲区（或缓存）。

- SC 的一个基本属性是所有内存操作都是原子的。
- 原子内存操作需要处理器核心之间的同步。
- 这种同步大大增加了访问内存所需的时间，因为处理器核心需要时间来通信并协调对内存的访问。
- 因此，要求所有内存操作都是原子的并不可取。
- 然而，允许非原子内存操作将与 SC 的一个基本属性不一致。

## 数据竞争

- 如果内存操作 *并非全部原子*，则存在称为数据竞争的情况的可能性。
- 如果两个内存操作访问 *相同* 的内存位置，并且 *至少一个* 操作是写操作，则称这两个内存操作 **冲突**。
- 如果两个冲突的内存操作来自不同线程并且可以 *同时* 执行，则它们构成一个 **数据竞争**。
- 存在数据竞争的程序通常具有不可预测的行为（例如，由于撕裂读、撕裂写或更糟的情况）。

- 示例（数据竞争）：

- 考虑下面列出的多线程程序，其中 x、y 和 z 是（非原子）整型变量，在线程之间共享且初始值均为零。

| 线程 1 代码 | 线程 2 代码 |
|---|---|
| `x = 1;`<br>`a = y + z;` | `y = 1;`<br>`b = x + z;` |

- 该程序在 x 和 y 上都存在数据竞争。
- 由于 z 没有被任何线程修改，z 不能参与数据竞争。

## 撕裂读

- **撕裂读** 是一种读操作，（由于缺乏原子性）在对同一位置执行另一个（并发）写操作时，它只部分读取了其值。

- 考虑一个两字节无符号（大端序）整型变量 x，其初始值为 1234（十六进制）。

- 假设以下（非原子）内存操作在时间上重叠：
  - 线程 1 读取 x；以及
  - 线程 2 将 5678（十六进制）写入 x。

- 最初，x 是 1234：

| 字节 0 | 字节 1 |
|---|---|
| 12 | 34 |

- 线程 1 从 x 的第一个字节读取 12。

- 线程 2 分别将 56 和 78 写入 x 的第一个和第二个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 56 | 78 |

- 线程 1 读取 x 的第二个字节以获得值 78。

- 线程 1 读取的值（即 1278）既不是线程 2 写入前 x 的值（即 1234），也不是线程 2 写入后 x 的值（即 5678）。

- **撕裂写** 是一种写操作，（由于缺乏原子性）在对同一位置执行另一个（并发）读或写操作时，它只部分写入了其值。

- 考虑一个两字节无符号（大端序）整型变量 x，其初始值为 0。

- 假设以下（非原子）内存操作在时间上重叠：
  - 线程 1 将 1234（十六进制）写入 x；以及
  - 线程 2 将 5678（十六进制）写入 x。

- 最初，x 是 0：

| 字节 0 | 字节 1 |
|---|---|
| 00 | 00 |

- 线程 1 将 12 写入 x 的第一个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 12 | 00 |

- 线程 2 分别将 56 和 78 写入 x 的第一个和第二个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 56 | 78 |

- 线程 1 将 34 写入 x 的第二个字节，得到：

| 字节 0 | 字节 1 |
|---|---|
| 56 | 34 |

- x 中的结果值（即 5634）既不是线程 1 写入的值（即 1234），也不是线程 2 写入的值（即 5678）。





- 从可编程性角度来看，SC极其理想，因为它允许人们轻松推理多线程程序的行为。
- 不幸的是，如前所述，SC排除了几乎所有有用的编译器优化和硬件优化。
- 事实证明，如果我们取消所有内存操作必须是原子的要求，并将程序限制为无数据竞争，则可以提供SC，同时仍允许大多数编译器和硬件优化。
- 这一观察是所谓SC-DRF内存模型的动机。
- 针对无数据竞争程序的顺序一致性（SC-DRF）模型仅为无数据竞争的程序提供SC。
- 无数据竞争约束并不过分沉重，因为数据竞争无论如何可能会导致错误。
- 几种编程语言已将SC-DRF作为其内存模型的基础，包括C++、C和Java。

- C++编程语言在其默认内存模型中采用*SC-DRF*模型。
- 同样，使用SC-DRF模型时，程序的行为就像其执行是顺序一致的，前提是程序是无数据竞争的。
- 还支持其他（更宽松的）内存模型。
- 对于某些内存访问，如果需要，可以覆盖默认（即SC-DRF）内存模型。
- 执行不是无数据竞争的程序会导致*未定义行为*。

### 第 3.4.4 节

### 线程管理

- `std::thread` 类提供创建新执行线程、等待线程完成以及执行其他操作来管理和查询线程状态的手段
- 线程对象可能与执行线程相关联，也可能不相关联
- 与线程相关联的线程对象称为可连接的
- 默认构造函数创建不可连接的线程对象
- 也可以通过提供可调用实体（例如函数或仿函数）及参数（如果有）来构造线程对象，从而导致新线程调用可调用实体
- 线程函数提供参数的副本，因此必须使用像 `std::reference_wrapper` 这样的引用包装器类来实现引用语义
- 线程类可移动但不可复制
- 每个线程对象都有ID
- 可连接线程对象的ID是唯一的
- 所有不可连接线程对象都有相同的ID，与每个可连接线程对象的ID不同

- join操作等待线程对象的线程完成执行，并导致对象变为不可连接
- detach操作将线程与线程对象分离（允许线程继续独立执行），并导致对象变为不可连接
- 将线程对象用于移动操作的源会导致对象变为不可连接
- 如果在调用析构函数时线程对象可连接，则抛出异常
- hardware_concurrency成员函数返回可以同时运行的硬件线程数量（如果未定义良好则返回零）
- 线程创建和join操作建立synchronizes-with关系（稍后讨论）

### 成员类型

| 成员名称 | 描述 |
|---|---|
| id | 线程ID类型 |
| native_handle_type | 底层线程实体的系统相关句柄类型 |

### 构造、析构和赋值

| 成员名称 | 描述 |
|---|---|
| constructor | 构造线程（重载） |
| destructor | 销毁线程 |
| operator= | 移动赋值线程 |

### 成员函数

| 成员名称 | 描述 |
|---|---|
| joinable | 检查线程是否可连接 |
| get_id | 获取线程ID |
| native_handle | 获取线程的原生句柄 |
| hardware_concurrency (static) | 获取硬件支持的并发线程数量 |
| join | 等待线程执行完毕 |
| detach | 允许线程独立执行 |
| swap | 交换线程 |

```cpp
#include <iostream>
#include <thread>

void hello()
{
    std::cout << "Hello World!\n";
}

int main()
{
    std::thread t(hello);
    t.join();
}
```

```cpp
#include <iostream>
#include <thread>

int main()
{
    std::thread t([](){
        std::cout << "Hello World!\n";
    });
    t.join();
}
```

```cpp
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

### 示例：线程函数参数传递（引用语义）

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
    std::vector<int> v{1, 2, 3, 4};

    // copy semantics
    std::thread t1(doWork, v);
    t1.join();

    // reference semantics
    std::thread t2(doWork, std::ref(v));
    t2.join();
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>
#include <thread>

void doWork(std::vector<int>&& v)
{
    for (auto i : v) {
        std::cout << i << '\n';
    }
}

int main()
{
    std::vector<int> v{1, 2, 3, 4};

    // move semantics
    std::thread t1(doWork, std::move(v));
    t1.join();
}
```

```cpp
#include <thread>
#include <iostream>
#include <utility>

// Return a thread that prints a greeting message.
std::thread makeThread() {
    return std::thread([](){
        std::cout << "Hello World!\n";
    });
}

// Return the same thread that was passed as an argument.
std::thread identity(std::thread t) {
    return t;
}

int main() {
    std::thread t1(makeThread());
    std::thread t2(std::move(t1));
    t1 = std::move(t2);
    t1 = identity(std::move(t1));
    t1.join();
}
```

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

| 名称 | 描述 |
| :--- | :--- |
| `get_id` | 获取当前线程的ID |
| `yield` | 建议重新调度当前线程以允许其他线程运行 |
| `sleep_for` | 阻塞当前线程执行至少指定的持续时间 |
| `sleep_until` | 阻塞当前线程执行直到达到指定时间 |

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
    std::thread t([](){
        // call func from secondary thread
        func();
    });
    // call func from main thread
    func();
    t.join();
}
```

### 线程本地存储

- 线程存储持续时间：对象在线程中首次使用前初始化，如果构造，则在线程退出时销毁
- 每个线程都有对象的自己的实例
- 只有声明为thread_local的对象才具有这种存储持续时间
- thread_local对块作用域变量隐含static
- thread_local可以与static或extern一起出现以调整链接
- 示例：

```cpp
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

## std::thread 类与异常安全

- 敏锐的读者会注意到，这些幻灯片（无论是前面还是后面）中直接使用 `std::thread` 的大多数代码示例都不是异常安全的。
- 这些示例中的一些异常安全问题可以通过使用 RAII 类封装 `std::thread` 对象来消除。
- 不幸的是，标准库不提供这样的 RAII 类。
- 在最基本的层面上，可以提供一个线程包装器类，其功能与 `std::thread` 类似，只不过其析构函数会在销毁时如果底层线程仍然可 join 则自动与其 join。（参见下一张幻灯片。）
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

### 第 3.4.5 节

### 在线程间共享数据

- 在多线程程序中，线程间*共享资源*通常是必要的。
- 共享资源可能包括变量、内存、文件、设备等。
- 然而，当多个线程同时想要访问同一资源时，资源共享可能导致各种问题。
- 最常共享的资源是*变量*。
- 当变量在线程间共享时，存在一种可能性：一个线程试图访问变量，而另一个线程正在修改同一变量。
- 对变量的这种*冲突访问*可能导致数据损坏和其他问题。
- 更一般地说，当任何资源被共享时，问题的潜在可能性就存在。
- 因此，需要机制来确保共享资源可以安全访问。

## 竞态条件

- **竞态条件**是一种行为，其结果取决于两个或多个线程上操作执行的相对顺序。

- 有时，竞态条件可能是良性的（即，不会引起任何问题）。

- 通常，“竞态条件”一词用于指代非良性的竞态条件（即，破坏不变量或导致未定义行为）。

- 数据竞争是一种特别恶劣的竞态条件类型。

- **死锁**是一种情况，其中两个或多个线程因*阻塞*等待彼此持有的资源而无法取得进展。

- **活锁**是一种情况，其中两个或多个线程*未被阻塞*，但因需要彼此持有的资源而无法取得进展。

- 通常，竞态条件可能导致死锁、活锁、崩溃和其他不可预测的行为。

- 临界区是访问共享资源（例如数据结构）的一段代码，该资源不得同时被多个线程访问。

- 在临界区的入口和出口处需要同步机制。

- 该机制需要提供*互斥*（即，防止多个线程中的临界区同时执行）。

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

- 上述代码在 balance 对象上存在数据竞争（即，多个线程可能同时访问 balance，且至少有一个线程在写入）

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

```cpp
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
    std::thread t1([](){
        for (int i = 0; i < 1000; ++i) s.add(2 * i);
    });
    std::thread t2([](){
        for (int i = 0; i < 1000; ++i) s.add(2 * i + 1);
    });
    t1.join(); t2.join();
    std::cout << s.contains(1000) << '\n';
}
```

### 第 3.4.6 节

### 互斥量

## 互斥量

- **互斥量**是一种锁定机制，通过提供*互斥*来同步对共享资源的访问。
- 互斥量有两个基本操作：
  - **获取**：锁定（即，持有）互斥量
  - **释放**：解锁（即，放弃）互斥量
- 互斥量在任何给定时间只能由*一个线程*持有。
- 如果一个线程试图获取已被另一个线程持有的互斥量，该操作要么阻塞直到可以获取互斥量，要么失败并报错。
- 持有（非递归）互斥量的线程*不能重新锁定*该互斥量。
- 线程在访问共享资源前获取互斥量，并在完成资源访问后释放互斥量。
- 由于任何给定时间只有一个线程可以持有互斥量，且共享资源仅由持有互斥量的线程访问，因此保证了互斥访问。

- std::mutex 类提供互斥量功能
- 不可移动且不可复制
- lock 成员函数获取互斥量（必要时阻塞）
- unlock 成员函数释放互斥量
- 拥有互斥量的线程不应尝试再次锁定互斥量
- 对给定互斥量的所有先前 unlock 操作与同一互斥量上的 lock 操作同步（稍后将讨论 synchronizes-with 关系）

## 成员类型

| 名称 | 描述 |
|---|---|
| native_handle_type | 底层互斥量实体的系统相关句柄类型 |

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| constructor | 构造互斥量 |
| destructor | 销毁互斥量 |

## 其他成员函数

| 名称 | 描述 |
|---|---|
| lock | 获取互斥量，如果不可用则阻塞 |
| try_lock | 尝试不阻塞地锁定互斥量 |
| unlock | 释放互斥量 |
| native_handle | 获取底层互斥量实体的句柄 |





```cpp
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
```
template <class T> class lock_guard;
```
- 模板参数 T 指定互斥量类型（例如 std::mutex、std::recursive_mutex）
- 避免意外忘记释放互斥量的问题（例如，由于异常或忘记调用 unlock）
- 构造函数将互斥量作为参数
- *不可移动且不可复制*
- 在构造函数中获取互斥量
- 在析构函数中释放互斥量
- 由于语言确保所有对象在生命周期结束时被销毁，因此释放互斥量有保证（即使由于抛出异常而跳过某些代码）
- 建议使用 lock_guard 而不是显式调用 lock 和 unlock

### 成员类型

| 名称 | 描述 |
| --- | --- |
| `mutex_type` | 底层互斥量类型 |

### 构造、析构和赋值

| 名称 | 描述 |
| --- | --- |
| 构造函数 | 构造锁守卫 |
| 析构函数 | 销毁锁守卫 |

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        // lock_guard constructor acquires mutex
        std::lock_guard<std::mutex> lock(m);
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
        std::lock_guard<std::mutex> lg(m_);
        return s_.find(i) != s_.end();
    }

    void add(int i) {
        std::lock_guard<std::mutex> lg(m_);
        s_.insert(i);
    }

private:
    std::set<int> s_;
    mutable std::mutex m_;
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

## std::unique_lock 模板类

- std::unique_lock 是另一种用于互斥量的 RAII 类
- 声明：
```
template <class T> class unique_lock;
```
- 模板参数 T 指定互斥量类型（例如 std::mutex、std::recursive_mutex）
- 与 std::lock_guard 不同，unique_lock 不需要在 RAII 对象的整个生命周期内持有互斥量
- 可以选择在构造时是否获取互斥量
- 还可以在 unique_lock 对象的整个生命周期内多次获取和释放互斥量
- 销毁时，如果持有互斥量，则将其释放
- 由于析构函数始终保证释放互斥量，因此不会忘记释放互斥量
- unique_lock 用于需要能够转移锁所有权（例如从函数返回）或需要用于互斥量的 RAII 对象，但又不想在 RAII 对象的整个生命周期内持有互斥量的情况
- 可移动但不可复制

### 成员类型

| 名称 | 描述 |
| :--- | :--- |
| `mutex_type` | 底层互斥量类型 |

### 构造、析构和赋值

| 名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造 unique_lock |
| 析构函数 | 销毁 unique_lock |
| `operator=` | 移动赋值 |

### 锁定函数

| 名称 | 描述 |
| :--- | :--- |
| `lock` | 获取互斥量，如果不可用则阻塞 |
| `try_lock` | 尝试在不阻塞的情况下锁定互斥量 |
| `try_lock_for` | 尝试在不阻塞的情况下锁定互斥量 |
| `try_lock_until` | 尝试在不阻塞的情况下锁定互斥量 |
| `unlock` | 释放互斥量 |

### 观察函数

| 名称 | 描述 |
| --- | --- |
| owns_lock | 测试锁是否拥有关联的互斥量 |
| **operator bool** | 测试锁是否拥有关联的互斥量 |

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m;
unsigned long long counter = 0;

void func() {
    for (int i = 0; i < 1000000; ++i) {
        // Create a lock object without locking the mutex.
        std::unique_lock<std::mutex> lock(m, std::defer_lock);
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

- std::lock 是可接受多个模板参数的函数，可以同时获取多个锁且不会发生死锁（假设涉及的锁仅为传递给 lock 的那些锁）
- 声明：
```
template <class T1, class T2, class... TN>
void lock(T1&, T2&, TN& ...);
```
- 将一个或多个要获取的锁作为参数

## 示例：获取两个锁用于交换（不正确）

```cpp
#include <thread>
#include <vector>
#include <mutex>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() { return 16 * 1024 * 1024; }
    BigBuf() : data_(size()) {}
    BigBuf& operator=(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other)
            return;
        // acquiring the two mutexes in this way can result in deadlock
        std::lock_guard<std::mutex> lock1(m_);
        std::lock_guard<std::mutex> lock2(other.m_);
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

## 示例：获取两个锁用于交换

```cpp
#include <thread>
#include <vector>
#include <mutex>

class BigBuf // A Big Buffer
{
public:
    static constexpr int size() { return 16 * 1024 * 1024; }
    BigBuf() : data_(size()) {}
    BigBuf& operator=(const BigBuf&) = delete;
    BigBuf& operator=(BigBuf&&) = delete;
    void swap(BigBuf& other) {
        if (this == &other)
            return;
        std::unique_lock<std::mutex> lock1(m_, std::defer_lock);
        std::unique_lock<std::mutex> lock2(other.m_, std::defer_lock);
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

- std::timed_mutex 类提供了一种互斥量，在获取互斥量时可以指定超时
- 如果在指定时间内无法获取互斥量，则获取操作失败（即不锁定互斥量）并返回错误
- 添加了 try_lock_for 和 try_lock_until 成员函数，用于在带超时的情况下尝试锁定互斥量

```cpp
#include <vector>
#include <iostream>
#include <thread>
#include <mutex>
#include <chrono>

std::timed_mutex m;

void doWork() {
    for (int i = 0; i < 10000; ++i) {
        std::unique_lock<std::timed_mutex> lock(m,
            std::defer_lock);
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





## 递归互斥量

- 递归互斥量是一种互斥量，允许同一线程同时拥有多个锁。

- 互斥量被线程 A 首次锁定后，线程 A 可以在该互斥量上获取额外的锁（无需释放已持有的锁）。

- 在线程 A 释放其对该互斥量的所有锁之前，该互斥量对其他线程不可用。

- 当锁定互斥量的代码必须调用其他锁定同一互斥量的代码时（为了避免死锁），通常会使用递归互斥量。

- 例如，获取互斥量并递归调用自身（导致互斥量被重新锁定）的函数需要使用递归互斥量。

- 递归互斥量的开销大于非递归互斥量。

- 使用递归互斥量的代码通常更难以理解，因此更容易出错。

- 因此，如果可能，应避免使用递归互斥量。

- 由类 `std::recursive_mutex` 和 `std::recursive_timed_mutex` 提供的递归互斥量

- `recursive_mutex` 类与 `std::mutex` 类类似，但允许重新锁定

- `recursive_timed_mutex` 类与 `std::timed_mutex` 类类似，但允许重新锁定

- 递归互斥量允许的锁定层级数的实现定义限制

- 共享互斥量（也称为多读者/单写者互斥量）是一种既允许共享访问又允许独占访问的互斥量。

- 共享互斥量有两种锁类型：共享锁和独占锁。

- 独占锁：
  - 只有一个线程可以持有互斥量的独占锁。
  - 当线程持有互斥量的独占锁时，没有其他线程可以持有该互斥量的任何类型的锁。

- 共享锁：
  - 任意数量的线程（在实现限制范围内）可以获取互斥量的共享锁。
  - 当任何线程持有互斥量的共享锁时，没有线程可以获取该互斥量的独占锁。

- 共享互斥量通常用于保护那些很少更新但若有任何线程正在读取则不能安全更新的共享数据。

- 线程获取共享锁用于读取，从而允许多个读者。

- 线程获取独占锁用于写入，从而只允许一个写者且没有读者。

- 共享互斥量在授予锁时不必公平（例如，读者可能导致写者饥饿）。

## std::shared_timed_mutex 类

- std::shared_timed_mutex 类提供共享互斥量

- shared_timed_mutex 还允许获取互斥量时设置超时

## 构造、析构和赋值

| 名称 | 描述 |
| --- | --- |
| 构造函数 | 构造互斥量 |
| 析构函数 | 销毁互斥量 |
| operator= [deleted] | 不可移动或复制 |

## 独占锁定函数

| 名称 | 描述 |
| --- | --- |
| lock | 获取互斥量的独占所有权，如果不可用则阻塞 |
| try_lock | 尝试在不阻塞的情况下获取互斥量的独占所有权 |
| try_lock_for | 尝试在不阻塞的情况下获取互斥量的独占所有权 |
| try_lock_until | 尝试在不阻塞的情况下获取互斥量的独占所有权 |
| unlock | 释放互斥量的独占所有权 |

## 共享锁定函数

| 名称 | 描述 |
| --- | --- |
| lock_shared | 获取互斥量的共享所有权，如果不可用则阻塞 |
| try_lock_shared | 尝试在不阻塞的情况下获取互斥量的共享所有权 |
| try_lock_shared_for | 尝试在不阻塞的情况下获取互斥量的共享所有权 |
| try_lock_shared_until | 尝试在不阻塞的情况下获取互斥量的共享所有权 |
| unlock_shared | 释放互斥量的共享所有权 |

## std::shared_lock 模板类

- std::shared_lock 是用于共享互斥量的 RAII 类

- 声明：
  template <class T> class shared_lock;

- 模板参数 T 指定互斥量的类型（例如，std::shared_timed_mutex）

- 与 std::unique_lock 具有相似的接口，但使用共享锁定

- 构造函数可以可选地获取互斥量

- 在对象生命周期内可以多次获取和释放互斥量

- 析构函数在持有互斥量时释放它

- 所有操作都映射到共享锁定原语（例如，lock 映射到 lock_shared，unlock 映射到 unlock_shared）

- 对于共享互斥量的独占锁定，可以使用 std::unique_lock 和 std::lock_guard

## 示例：std::shared_timed_mutex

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
        {
            std::lock_guard<std::shared_timed_mutex> lock(counterMutex);
            ++counter;
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
}

void reader() {
    for (int i = 0; i < 100; ++i) {
        int c;
        {
            std::shared_lock<std::shared_timed_mutex> lock(counterMutex);
            c = counter;
        }
        {
            std::lock_guard<std::mutex> lock(coutMutex);
            std::cout << std::this_thread::get_id() << " : " << c << '\n';
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
}

int main() {
    std::vector<std::thread> threads;
    threads.emplace_back(writer);
    for (int i = 0; i < 16; ++i) threads.emplace_back(reader);
    for (auto& t : threads) t.join();
```

## std::once_flag 和 std::call_once

- 有时可能希望在多线程执行的代码中只执行一次操作

- 可以通过使用 std::once_flag 类型配合 std::call_once 模板函数来实现

- std::once_flag 类表示用于跟踪操作是否已执行的标志

- std::call_once 的声明：

```
template <class Callable, class... Args>
void call_once(std::once_flag& flag, Callable&& f,
Args&&... args);
```

- std::call_once 根据标志对象的值仅调用 f 一次

- f 的第一次调用保证在任何线程从 call_once 返回之前完成

- 对于动态生成对象的一次性初始化很有用

```
1 #include <iostream>
2 #include <vector>
3 #include <thread>
4 #include <mutex>
5 
6 std::once_flag flag;
7 
8 void worker(int id) {
9     std::call_once(flag, [id](){
10        // This code will be invoked only once.
11        std::cout << "first: " << id << '\n';
12     });
13 }
14 
15 int main() {
16     std::vector<std::thread> threads;
17     for (int i = 0; i < 16; ++i) {
18         threads.emplace_back(worker, i);
19     }
20     for (auto& t : threads) {
21         t.join();
22     }
23 }
```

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
    for (auto& t : threads) {t.join(); }
}
```

## 静态局部变量初始化与线程安全

- 静态局部对象的初始化是线程安全的

- 对象在控制首次通过其声明时初始化

- 初始化完成后，对象被视为已初始化

- 如果在对象初始化期间控制并发进入声明，并发执行将等待初始化完成

- 如下代码是线程安全的：

```
const std::string& meaningOfLife() {
    static const std::string x("42");
    return x;
}
```

### 第 3.4.7 节

## 条件变量

- 在并发程序中，线程经常需要 *等待特定事件发生*（例如，I/O 已完成或数据可用）。

- 让线程 *反复检查* 事件的发生可能 *效率低下*（即，可能浪费处理器资源）。

- 通常更好的做法是让线程阻塞，并在感兴趣的事件发生后才恢复执行。

- *条件变量* 是一种同步原语，允许线程 *通过阻塞等待* 直到特定条件发生。

- 条件变量对应于某个感兴趣的事件。

- 想要等待事件的线程在条件变量上执行 *等待操作*。

- 想要通知一个或多个等待线程事件的线程在条件变量上执行 *信号操作*。

- 然而，当被信号的线程恢复时，被信号的条件不一定为真（必须重新检查），因为另一个线程可能导致条件发生了变化。





## `std::condition_variable` 类

- `std::condition_variable` 类提供条件变量
- *不可移动* 和 *不可复制*
- `wait`、`wait_for` 和 `wait_until` 成员函数用于等待条件
- `notify_one` 和 `notify_all` 用于通知等待中的线程的条件
- 从 `wait` 唤醒时必须重新检查条件，因为：
  - 允许虚假唤醒
  - 在线程被通知到它唤醒并锁定 `mutex` 之间，另一个线程可能导致条件发生变化
- `notify_one`、`notify_all`、`wait`、`wait_for` 和 `wait_until` 允许并发调用
- `wait`、`wait_for` 和 `wait_until` 各自原子性地释放 `mutex` 并阻塞
- `notify_one` 和 `notify_all` 是原子的

## 成员类型

| 名称 | 描述 |
|---|---|
| `native_handle_type` | 底层条件变量实体的系统相关句柄类型 |

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| `operator= [deleted]` | 不可移动或复制 |

## 通知和等待成员函数

| 名称 | 描述 |
|---|---|
| notify_one | 通知一个等待线程 |
| notify_all | 通知所有等待线程 |
| wait | 阻塞当前线程直到被通知 |
| wait_for | 阻塞当前线程直到被通知或指定时长过去 |
| wait_until | 阻塞当前线程直到被通知或指定时间点到达 |

## 原生句柄成员函数

| 名称 | 描述 |
|---|---|
| native_handle | 获取与条件变量关联的原生句柄 |

## 示例：条件变量（IntStack）

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <mutex>
#include <condition_variable>

class IntStack {
public:
    IntStack() {};
    IntStack(const IntStack&) = delete;
    IntStack operator=(const IntStack&) = delete;
    int pop() {
        std::unique_lock<std::mutex> lock(m_);
        c_.wait(lock, [this]() { return !v_.empty(); });
        int x = v_.back();
        v_.pop_back();
        return x;
    }

    void push(int x) {
        std::lock_guard<std::mutex> lock(m_);
        v_.push_back(x);
        c_.notify_one();
    }

private:
    std::vector<int> v_;
    mutable std::mutex m_;
    mutable std::condition_variable c_; // not empty
};

constexpr int numIters = 1000;
IntStack s;

int main() {
    std::thread t1([]() {
        for (int i = 0; i < numIters; ++i) s.push(2 * i + 1);
    });
    std::thread t2([]() {
        for (int i = 0; i < numIters; ++i) std::cout << s.pop() << '\n';
    });
    t1.join(); t2.join();
}
```

- 使用 `std::condition_variable` 类时，等待操作必须使用 `std::unique_lock<std::mutex>` 类
- `std::condition_variable_any` 类允许使用任何互斥量类型（满足某些基本要求）
- `std::condition_variable_any` 类的接口与 `std::condition_variable` 类的接口相似
- 优先使用 `condition_variable` 而非 `condition_variable_any`，因为前者可能更高效

### 第 3.4.8 节

## Promise 和 Future

## Promise 和 Future

- promise 和 future 共同形成 *一次性* 通信通道，用于将计算结果（即值或异常）从一个线程传递到同一线程或另一个线程
- **承诺**：与将要产生的结果（即值或异常）关联的对象
- **未来**：通过该对象稍后可获取承诺结果
- **共享状态**：保存承诺结果以供通过未来对象访问（由承诺对象和相应的未来对象共享）
- 结果的生产者使用承诺对象将结果存储在共享状态中
- 消费者使用未来对象（对应承诺）从共享状态中检索结果

![](img/c86dde5803a22b036ed54d757bc4f205_804_0.png)

- promise 和 future 在单线程和多线程程序中都很有用
- 在单线程程序中，可能用于将异常传播到程序的另一部分
- 在多线程程序中，经常需要异步执行一些计算，然后在结果准备好时稍后获取结果
- 需要生产和消费结果的线程之间进行同步
- 消费结果的线程必须等待直到结果可用
- 访问线程间共享的结果时必须避免数据竞争
- 这种同步可以通过 promise 和 future 实现

## `std::promise` 模板类

- `std::promise` 提供对 promise-future 共享状态的访问，用于写入结果
- 声明：
  - `template <class T> class promise;`
- T 是与 promise 关联的结果类型（可以是 void）
- 可移动但 *不可复制*
- `set_value` 成员函数将结果设置为特定值
- `set_exception` 成员函数将结果设置为异常
- 结果只能设置 *一次*
- `get_future` 成员函数检索与 promise 关联的 future
- `get_future` 只能调用 *一次*
- 如果在设置关联结果之前销毁 promise 对象，则尝试从相应的 `future` 对象检索结果时会抛出 `std::future_error` 异常

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| 名称 | 描述 |
|---|---|
| swap | 交换两个 promise 对象 |
| get_future | 获取与承诺结果关联的 future |
| set_value | 将结果设置为指定值 |
| set_value_at_thread_exit | 将结果设置为指定值，但仅在线程退出时传递通知 |
| set_exception | 将结果设置为指定异常 |
| set_exception_at_thread_exit | 将结果设置为指定异常，但仅在线程退出时传递通知 |

- `std::future` 提供对 promise-future 共享状态的访问，用于读取结果
- 声明：
  ```
  template <class T> class future;
  ```
- T 是与 future 关联的结果类型（可以是 `void`）
- 可移动但 *不可复制*
- `get` 成员函数检索结果，如果结果尚未可用则阻塞
- `get` 只能调用 *一次*
- `wait` 成员函数等待结果可用，但不实际检索结果

## 构造、析构和赋值

| 名称 | 描述 |
|---|---|
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| 名称 | 描述 |
|---|---|
| share | 将共享状态转移到 shared_future 对象 |
| get | 获取结果 |
| valid | 检查 future 对象是否引用共享状态 |
| wait | 等待结果可用 |
| wait_for | 等待结果可用或时长过期 |
| wait_until | 等待结果可用或时间点到达 |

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

- `std::shared_future` 与 future 类似，但对象可以复制
- 可以通过使用 future 类的 share 成员函数将 future 对象的内容转移到 shared_future 对象来获取 shared_future 对象
- shared_future 是 *可复制* 的（与 future 不同）
- 允许多个线程等待相同的结果（与 shared_future 对象关联）
- get 成员可以调用多次




## 示例：std::shared_future

```
1 #include <iostream>
2 #include <vector>
3 #include <thread>
4 #include <future>
5
6 void consume(std::shared_future<int> f) {
7     std::cout << f.get() << '\n';
8 }
9
10 int main() {
11     std::promise<int> p;
12     std::shared_future<int> f = p.get_future().share();
13     std::vector<std::thread> consumers;
14     for (int i = 0; i < 16; ++i) {
15         consumers.emplace_back(consume, f);
16     }
17     p.set_value(42);
18     for (auto& i : consumers) {
19         i.join();
20     }
21 }
```

- std::async 模板函数用于异步启动可调用实体（例如，函数或仿函数）

- 声明（使用默认启动策略）：

```
template <class Func, class... Args>
future<typename result_of<typename decay<Func>::type(
    typename decay<Args>::type...)>::type>
async(Func&& f, Args&&... args);
```

- 声明（带启动策略参数）：

```
template <class Func, class... Args>
future<typename result_of<typename decay<Func>::type(
    typename decay<Args>::type...)>::type>
async(launch policy, Func&& f, Args&&... args);
```

- 通过位掩码 std::launch 支持众多启动策略

- 如果设置了 async 位，则在新线程上执行

- 如果设置了 deferred 位，则在需要结果时在调用线程上执行

- 如果设置了多个位，实现可以在它们之间自由选择

- 在异步执行情况下，本质上创建 promise 以保存结果并返回关联的 future；启动线程以执行函数/仿函数，并在函数/仿函数返回时设置 promise

- 由 `async` 函数创建的 future 对象（即 `future` 和 `shared_future`）的行为与以其他方式创建的 future 对象略有不同

- 对于由 `async` 函数创建的 future 对象：如果 future 对象是引用其共享状态的*最后一个* future 对象，则 future 对象的析构函数将*阻塞*，直到与 future 对象关联的结果就绪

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

## 示例：Futures 和异常

```
1 #include <iostream>
2 #include <vector>
3 #include <cmath>
4 #include <future>
5 #include <stdexcept>
6
7 double squareRoot(double x) {
8     if (x < 0.0) {
9         throw std::domain_error(
10            "square root of negative number");
11     }
12     return std::sqrt(x);
13 }
14
15 int main() {
16     std::vector<double> values{1.0, 2.0, -1.0};
17     std::vector<std::future<double>> results;
18     for (auto x : values) {
19         results.push_back(std::async(squareRoot, x));
20     }
21     for (auto& x : results) {
22         try {
23             std::cout << x.get() << '\n';
24         } catch (const std::domain_error&) {
25             std::cout << "error\n";
26         }
27     }
28 }
```

- std::packaged_task 模板类为可调用实体（例如，函数或仿函数）提供包装器，使其返回值可通过 future 获取

- 声明：

```
template <class R, class... Args>
class packaged_task<R(Args...)>;
```

- 模板参数 R 和 Args 指定可调用实体的返回类型和参数

- 与 std::function 类似，但包装函数的返回值可通过 future 获取

- packaged task 常用作线程函数

- 可移动但*不可复制*

- get_future 成员获取与 packaged task 关联的 future

- get_future 只能调用*一次*

## 构造、析构和赋值

| 名称 | 描述 |
| --- | --- |
| 构造函数 | 构造对象 |
| 析构函数 | 销毁对象 |
| operator= | 移动赋值 |

## 其他函数

| 名称 | 描述 |
| --- | --- |
| valid | 检查任务对象当前是否与共享状态关联 |
| swap | 交换两个任务对象 |
| get_future | 获取与承诺结果关联的 future |
| operator() | 调用函数 |
| make_ready_at_thread_exit | 调用函数，确保结果仅在当前线程退出后才就绪 |
| reset | 重置共享状态，放弃之前存储的任何结果 |

## 示例：packaged_task

```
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

```
1 #include <iostream>
2 #include <cmath>
3 #include <thread>
4 #include <future>
5
6 double power(double x, double y) {
7     return std::pow(x, y);
8 }
9
10 int main() {
11     // invoke task in main thread
12     std::packaged_task<double(double, double)> task(power);
13     task(0.5, 2.0);
14     std::cout << task.get_future().get() << '\n';
15     // reset shared state
16     task.reset();
17     // invoke task in new thread
18     auto f = task.get_future();
19     std::thread t(std::move(task), 2.0, 0.5);
20     t.detach();
21     std::cout << f.get() << '\n';
22 }
```

### 第 3.4.9 节

## 原子操作

- 为了避免在线程间共享数据时发生数据竞争，通常需要采用同步机制（例如，使用互斥量）。

- 原子类型是提供对数据同步访问的另一种机制。

- 一个不可分割的操作被称为原子操作（即，任何其他操作的任何部分都不能与原子操作的任何部分交错）。

- 大多数处理器通过特殊机器指令支持原子内存操作。

- 原子内存操作不会导致撕裂读或撕裂写。

- 标准库提供以下类型以支持原子内存操作：
  - std::atomic_flag
  - std::atomic

- 这些类型为访问底层硬件的原子内存操作提供统一接口。

- 原子类型提供以下方面的保证：
  - 1 原子性；以及
  - 2 排序。

- 排序保证指定内存操作对线程可见的方式。

- 原子类型支持多种内存排序方案。

- 默认内存顺序为顺序一致性（std::memory_order_seq_cst）。

- 最初，仅考虑此默认值。

## std::atomic_flag 类

- `std::atomic_flag` 提供具有基本原子操作的标志

- 标志可以处于两种状态之一：设置（即 true）或清除（即 false）

- 标志的两个操作：
  - test and set：将状态设置为 true 并查询之前的状态
  - clear：将状态设置为 false

- 默认构造函数将标志初始化为未指定状态

- 不可移动且不可复制

- 实现定义的宏 `ATOMIC_FLAG_INIT` 可用于在（静态或自动）初始化中将标志设置为清除状态，使用形式为 "std::atomic_flag f = ATOMIC_FLAG_INIT;" 的语句

- 保证无锁

- 旨在用作更高级同步原语（例如自旋锁互斥量）的构建块

## 成员函数

| 成员名称 | 描述 |
| --- | --- |
| 构造函数 | 构造对象 |
| clear | 原子地将标志设置为 false |
| test_and_set | 原子地将标志设置为 true 并获取其先前的值 |

## 示例：次优自旋锁互斥量

```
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
        {std::lock_guard<SpinLockMutex> lock(m); ++counter;}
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
    std::thread producer([](){
        std::this_thread::sleep_for(std::chrono::seconds(1));
        result = -42;
        notReady.clear(); // indicate result ready
    });
    std::thread consumer([](){
        // loop until result ready
        while (notReady.test_and_set()) {}
        std::cout << result << '\n';
    });
    producer.join();
    consumer.join();
}
```

这 *并非* 使用 `atomic_flag` 的特别好的用法。

## std::atomic 模板类

- std::atomic 类提供具有原子操作的类型
- 声明：
  ```cpp
  template <class T> struct atomic;
  ```
- 提供具有原子操作的类型 T 的对象
- 对整型和指针类型有偏特化
- 对所有基本类型有全特化
- 要使用类类型作为 T，T 必须是平凡可复制的且按位可相等比较的
- 不要求无锁
- 在大多数流行平台上，当 T 为内置类型时 atomic 是无锁的
- 不可移动构造且不可复制构造
- 可赋值，但赋值运算符返回值而非引用
- 大多数操作都有内存顺序参数
- 默认内存顺序为 SC (std::memory_order_seq_cst)

| 成员名称 | 描述 |
| :--- | :--- |
| 构造函数 | 构造对象 |
| **赋值运算符** | 将值原子地存储到原子对象中 |
| is_lock_free | 检查原子对象是否无锁 |
| store | 用给定值原子地替换原子对象的值 |
| load | 原子地读取原子对象的值 |
| `operator T` | 获得 `load` 的结果 |
| exchange | 原子地用给定值替换原子对象的值并获得先前的值 |
| compare_exchange_weak | 类似于 *强比较交换* 但可能会偶然失败 |
| compare_exchange_strong | 原子地将原子对象的值与给定值比较，如果相等则执行 *交换*，否则执行 *读取* |

### 原子获取操作

| 成员名称 | 描述 |
| :--- | :--- |
| fetch_add | 原子地将给定值添加到原子对象中存储的值，并获得先前持有的值 |
| fetch_sub | 原子地从原子对象中存储的值减去给定值，并获得先前持有的值 |
| fetch_and | 原子地将原子对象的值替换为原子对象的值与给定值的按位 AND，并获得先前持有的值 |
| fetch_or | 原子地将原子对象的值替换为原子对象的值与给定值的按位 OR，并获得先前持有的值 |
| fetch_xor | 原子地将原子对象的值替换为原子对象的值与给定值的按位 XOR，并获得先前持有的值 |

### 递增和递减

| 成员名称 | 描述 |
|---|---|
| `operator++` | 原子地将原子对象的值加一并获得递增后的值 |
| `operator++ (int)` | 原子地将原子对象的值加一并获得递增前的值 |
| `operator--` | 原子地将原子对象的值减一并获得递减后的值 |
| `operator-- (int)` | 原子地将原子对象的值减一并获得递减前的值 |

### 复合赋值

| 成员名称 | 描述 |
| :--- | :--- |
| `operator+=` | 原子地将给定值添加到原子对象中存储的值 |
| `operator-=` | 原子地从原子对象中存储的值减去给定值 |
| `operator&=` | 原子地对给定值与原子对象中存储的值执行按位 AND |
| `operator|=` | 原子地对给定值与原子对象中存储的值执行按位 OR |
| `operator^=` | 原子地对给定值与原子对象中存储的值执行按位 XOR |

```cpp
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

### 示例：使用比较和交换的原子递增

```cpp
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
std::atomic<bool> ready(false);
std::atomic<bool> done(false);
std::atomic<int> startCount(0);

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

### 关于 volatile 的必要说明

- `volatile` 限定符对多线程编程无用
- `volatile` 限定符 *不保证原子性*
- 可以创建 `volatile` 限定类型的对象，其大小足够大，以至于当前处理器无法原子地访问该对象
- 某些平台可能碰巧保证对（适当对齐的）`int` 对象的内存操作是原子的，但在此类情况下，即使 *没有 volatile 限定符* 这通常也成立
- `volatile` 限定符 *没有充分解决内存一致性问题*
- `volatile` 限定符不意味着使用内存屏障或其他实现内存一致性所需的机制
- 优化器和硬件可能会重排对 `volatile` 对象的操作之间的（非 `volatile` 对象的）操作

### 第 3.4.10 节

### 原子操作与内存模型

- 要能够推理程序的行为，我们必须知道：
  - 程序操作执行的 *顺序；以及
  - 每个操作的效果何时对程序中其他操作（可能在不同线程中执行）变得 *可见*。
- 在单线程程序中，操作的顺序以及操作效果何时变得可见相当直观。
- 在多线程程序中，此问题变得 *复杂得多*。
- 在以下内容中，我们将更仔细地审查上述问题（这基本上涉及内存模型）。

## 先行发生关系

- 对于在 *同一或不同* 线程中执行的两个操作 A 和 B，如果 A 的效果在 B 执行之前对执行 B 的线程变得 *可见*，则说 A **先行发生** B。
- 先行发生关系 *不等同于* “在时间上发生得更早”。
- 如果操作 A 在时间上早于操作 B 发生，这并不意味着 A 的效果必须在 B 执行之前对执行 B 的线程 *可见*，这是由于缓存、存储缓冲区等效果 *延迟* 了结果的可见性。
- 在时间上发生得更早只是先行发生关系存在的必要但不充分条件。
- 先行发生关系 *不总是传递的*。
- 在没有所谓的依赖顺序前关系（稍后讨论，出现频率相对较低）的情况下，先行发生关系是 *传递的*（即，如果 A 先行发生 B 且 B 先行发生 C，则 A 先行发生 C）。





- 考虑下面所示的多线程程序（包含两个线程），其中 x 和 y 是整型变量，初始值均为零。

```
Thread 1 Code
x = 1; // A
```

```
Thread 2 Code
y = x; // B
```

- 假设运行时平台使得对 x 的内存操作是原子的，因此该程序是无数据竞争的。

- 考虑程序按下面所示的特定时序执行时会发生什么，其中操作 A 在时间上早于操作 B。

| | 线程 1（在核心 1 上） | 线程 2（在核心 2 上） |
|---|---|---|
| 时间 ↓ | x = 1; //A | |
| | | y = x; //B |

- 操作 B 中读取的 x 的值不一定是 1。

## Sequenced-Before 关系

- 对于在*同一*线程中执行的两个操作 A 和 B，如果 A 在程序顺序（即源代码顺序）中位于 B 之前，则操作 A **先行于** B。

- Sequenced-before 关系具有*传递性*（即，如果 A 先行于 B，且 B 先行于 C，则 A 先行于 C）。

- 示例：在下面的代码中，语句 A **先行于** 语句 B；B **先行于** 语句 C；并且，通过传递性，A **先行于** C。

```
x = 1;    // A
y = 2;    // B
z = x + 1; // C
```

- 示例：

- 考虑下面的代码行，它按顺序执行以下操作：1）乘法，2）加法，3）赋值。

```
y = a * x + b; // (y = ((a * x) + b);
```

- 乘法 **先行于** 加法。

- 加法 **先行于** 赋值。

- 因此，通过传递性，乘法 **先行于** 赋值。

- 对于同一线程中的两个操作 A 和 B，如果 A 先行于 B，则 A 先于 B 发生。

- 换句话说，程序顺序为单个线程内的操作建立了先行-发生关系。

- Sequenced-before 关系本质上是一种线程内先行-发生关系。（注意，“intra”表示“在内部”。）

- 示例：在下面的代码中，语句 A 先行于语句 B。因此，A 先于 B 发生。同样，B 先于语句 C 发生，A 先于 C 发生。

```
x = 1;    // A
y = 2;    // B
z = x + 1; // C
```

## 线程间先行-发生关系

- 确定不同线程中操作之间是否存在先行-发生关系，比同一线程的情况要复杂一些。

- 线程间先行-发生关系为*不同*线程中的操作建立先行-发生关系。

- 对于*不同*线程中的两个操作 A 和 B，如果 A 线程间先行于 B，则 A 先于 B 发生。

- 线程间先行-发生关系具有*传递性*（即，如果 A 线程间先行于 B，且 B 线程间先行于 C，则 A 线程间先行于 C）。

- 建立线程间先行-发生关系需要某种形式的*同步*。

- 这种同步可能采用的各种形式将在后续幻灯片中介绍。

## 先行-发生关系总结

- 对于同一线程或不同线程中的两个操作 A 和 B，如果满足以下条件，则 A 先于 B 发生：

  - A 和 B 在同一线程中，且 A 先行于（即线程内先行于）B；或

  - A 和 B 在不同线程中，且 A 线程间先行于 B。

- 换句话说，如果 A 线程内先行于 B 或 A 线程间先行于 B，则 A 先于 B 发生。

- 线程内先行-发生（即先行于）关系具有传递性。

- 线程间先行-发生关系具有传递性。

- 先行-发生关系大多数时候具有传递性，但并非总是如此。

- 先行-发生关系很重要，因为它告诉我们一个操作的结果是否可以被执行另一个操作的线程所看到。

## 同步与关系

- 多种关系可以暗示线程间先行-发生关系，其中一种是同步与关系。

- 对于*不同*线程中的两个操作 A 和 B，如果 A **与 B 同步**，则 A *线程间先行于* B。

- 示例：

  - 考虑下面所示的两线程程序，共享变量 x 的类型为 **int**，且 x 初始为零。

| 线程 1 代码 | 线程 2 代码 |
|---|---|
| 1 x = 1;<br>2 // A (call of foo)<br>3 foo (); | 1 bar ();<br>2 // B (return from bar)<br>3 assert(x == 1); |

  - 假设已知函数 foo 的调用**与**函数 bar 的返回**同步**，这意味着 A 与 B 同步。

  - 由于 A 与 B 同步，A 必须线程间先行于 B，这意味着 A *先于 B 发生*。

  - 因此，线程 2 中的断言*永远不会失败*。

- **线程创建。** `thread` 对象 T 的构造函数完成与 T 的线程函数调用开始**同步**。

- **线程 join。** `thread` 对象 T 的线程函数执行完成与对 T 的 `join` 操作（的返回）**同步**。

- **Mutex 解锁/锁定。** 互斥量 M 上所有先前的 `unlock` 操作与对 M 的 `lock` 操作（的返回）**同步**。

- **原子。** 对变量 x 的适当标记的原子写操作 W 与读取 W 所存储值的对 x 的适当标记的原子读操作**同步**（“适当标记”的含义将在后面讨论）。

```cpp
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

- 由于线程构造（M1）与线程函数执行开始（A1）同步，M1 先于 A1 发生，这意味着 doWork 中的断言不会失败。

- 由于线程函数执行完成（A2）与 join 操作（M2）同步，A2 先于 M2 发生，这意味着 main 中的断言不会失败。

### 同步与关系：Mutex 锁定/解锁

### 共享数据

```
std::mutex m;
int x = 0;
int y = 0;
```

### 线程 1 代码

```
m.lock();
x = 1;
m.unlock();
```

### 线程 2 代码

```
m.lock();
y = x;
m.unlock();
```

### 线程 1 执行

![](img/c86dde5803a22b036ed54d757bc4f205_849_0.png)

### 线程 2 执行

![](img/c86dde5803a22b036ed54d757bc4f205_849_1.png)

同步与

由于解锁与锁定同步，A 先于 B 发生

## 内存顺序

- 大多数原子类型上的操作允许指定内存顺序。

- 示例：

```
std::atomic<int> x = 0;
x.store(42, std::memory_order_seq_cst);
int y = x.load(std::memory_order_seq_cst);
```

- 支持以下内存顺序：

- 顺序一致性 (std::memory_order_seq_cst)

- 获取-释放 (std::memory_order_acq_rel)

- 获取 (std::memory_order_acquire)

- 释放 (std::memory_order_release)

- 消耗 (std::memory_order_consume)

- 松弛 (std::memory_order_relaxed)

- 读操作可以使用以下顺序：

- 顺序一致性、获取、消耗和松弛。

- 写操作可以使用以下顺序：

- 顺序一致性、释放和松弛。

- 读-修改-写操作可以使用：

- 读和写操作允许的所有顺序；以及

- 获取-释放。

- 虽然可以为原子类型上的操作采用多种内存顺序，但这些顺序支持四种基本模型：

- 顺序一致性，

- 获取-释放，

- 消耗-释放，以及

- 松弛。

- 这些模型在其提供的保证方面有所不同，涉及：

- 对所有原子对象的所有写入是否同时对所有线程可见（即，对所有原子对象的所有写入的全序）；以及

- 不同线程中对原子对象的操作是否可以建立同步关系（即，同步与或依赖顺序先行 [稍后讨论] 关系）。

- 从最强（即，提供最多保证）到最弱（即，提供最少保证）的模型列表如下：

- 顺序一致性，

- 获取-释放，

- 消耗-释放，以及

- 松弛。





- 这些模型是 *分层* 的，因为每个模型至少提供与其较弱对应物相同的所有保证。
- 从较强模型过渡到较弱模型时，会丢失更多保证。
- 较强模型可能需要硬件进行额外同步，这可能会 *降低性能*。
- 较弱模型 *可能无法提供足够的保证* 以确保代码正确运行。
- 使用无法为正确代码行为提供足够保证的模型会导致 *bug*。
- 此外，随着模型变弱，推理代码行为变得更加困难，导致 *难以理解的代码* 和 *bug 可能性增加（通常非常微妙）*。

- 对特定原子对象 M（在其生命周期内）的所有写入都发生在某个特定的总顺序中，称为其修改顺序。
- 每个原子对象都有自己明确定义的修改顺序。
- 对于特定的原子对象 M，程序中的所有线程都保证以与其修改顺序一致的方式看到 M 的变化。
- 基本上，此保证确保，一旦给定线程看到了原子对象的某个特定值，该线程随后的读取无法检索对象的较早值。
- 如果不做此保证，内存模型将太弱，无法实际使用。
- 修改顺序主要是一种概念工具，用于描述内存模型行为。
- 在实践中，线程不太可能实际观察到对象修改顺序中的每个变化。

## 修改顺序（续）

- 对于每个原子对象 M，每个线程在对象的修改顺序中都有自己的当前位置。
- 线程在特定原子对象的修改顺序中的当前位置对所有线程不必相同。
- 线程 T 对原子对象 M 的读取可以 *可选地* 将 T 的当前位置移动到 M 修改顺序中的较后位置，然后返回当前位置的值。
- 线程 T 对原子对象 M 的写入将要写入的值追加到 M 的修改顺序中，并将 T 在 M 的修改顺序中的当前位置更新为对应于写入的值。
- 原子对象 M 上的读-改-写操作 A 读取 M 修改顺序中的 *最后* 值，适当修改读取的值，将结果值追加到 M 的修改顺序中，并将 T 在 M 的修改顺序中的当前位置更新为对应于写入的值。

## 修改顺序示例

- 考虑修改序列为以下内容的原子对象 M：
- 0, 1, 2, 3, 4, 5, 6, 7, 8。
- 线程例如可以合法地看到 M 经历以下任何更新序列：
- 0, 4, 8
- 8
- 2, 7
- 0, 1, 2, 5, 7, 8
- 0, 1, 2, 3, 4, 5, 6, 7, 8
- 线程例如保证永远不会看到 M 经历以下任何更新序列，因为所有这些序列都与 M 的修改顺序不一致：
- 1, 0
- 1, 2, 1
- 42
- 0, 1, 2, 3, 4, 5, 6, 7, 6, 8

## 不同原子对象变化的相对顺序

- 虽然每个原子对象都有自己明确定义的修改顺序，但不一定可以将各个对象的修改顺序合并为 *所有* 原子对象上的单一总顺序。
- 从实际角度讲，原因是存储缓冲区、缓存等引入的结果可见性延迟。
- 如果不保证对所有原子对象的写入存在单一总顺序，这意味着对 *不同* 原子对象的变化的相对顺序对不同线程不必显示相同。
- 确保所有原子对象上存在单一总顺序需要大量额外的处理器同步，这会显著降低性能。
- 因此，不需要在所有情况下都做出此保证，其理念是只有在需要保证正确代码行为时才要求此保证。

考虑一个包含两个线程和两个共享整数原子对象 x 和 y 的程序，每个对象的修改顺序均为：0, 1。

假设不强制要求保证对 *所有* 原子对象的写入存在单一总顺序。

线程 1 可以以以下方式看到 x 和 y 的变化，与其声明的修改顺序一致：

| 变量 | 线程看到的值的更新 |
|---|---|
| x | 0 ........ 1 ........................ |
| y | 0 .................... 1 .......... |

线程 2 可以以以下方式看到 x 和 y 的变化，与其声明的修改顺序一致：

| 变量 | 线程看到的值的更新 |
|---|---|
| x | 0 .................... 1 .......... |
| y | 0 ........ 1 ........................ |

请注意，线程 1 和线程 2 看到 x 和 y 变化的相对顺序不同（即，线程 1 先看到 x 变化再看到 y 变化，而线程 2 先看到 y 变化再看到 x 变化）。

## 顺序一致性模型

- 顺序一致性模型简单对应于语言的默认内存模型，即 SC-DRF。（由于原子对象上不会发生数据竞争，SC-DRF 对于此类对象退化为 SC。）
- 对于顺序一致性模型，所有内存操作（即读取、写入和读-改-写）都必须使用顺序一致性内存顺序（std::memory_order_seq_cst）。
- 保证对所有原子对象的所有顺序一致性写入存在总顺序。
- 对原子对象的所有顺序一致性写入必须同时对所有线程可见。
- 一个线程中原子对象 M 上的顺序一致性写入操作 W 与另一个线程中读取 W 写入值的 M 上的顺序一致性操作同步。
- 该模型允许相对容易地推理代码行为。

### 示例：顺序一致性模型

- 共享数据：
  - x 和 y 的类型为 `std::atomic<int>`，且初始值均为零
- 线程 1 代码（写入 x）：
  - `x.store(1, std::memory_order_seq_cst);`
- 线程 2 代码（写入 y）：
  - `y.store(1, std::memory_order_seq_cst);`
- 线程 3 代码（先读取 x 后读取 y）：
  - `int x1 = x.load(std::memory_order_seq_cst);`
  - `int y1 = y.load(std::memory_order_seq_cst);`
- 线程 4 代码（先读取 y 后读取 x）：
  - `int y2 = y.load(std::memory_order_seq_cst);`
  - `int x2 = x.load(std::memory_order_seq_cst);`
- 内存顺序保证对所有原子对象的所有写入存在总顺序
- 因此，线程 3 和线程 4 必须就 x 和 y 被修改的顺序达成一致
- 在线程 3 中不可能看到 `x1 == 1` 和 `y1 == 0`（暗示 x 在 y 之前被修改），同时在线程 4 中看到 `x2 == 0` 和 `y2 == 1`（暗示 y 在 x 之前被修改）

```
1 #include <atomic>
2 #include <thread>
3 #include <cassert>
4
5 std::atomic<int> x, y, c;
6
7 void w_x() {x.store(1, std::memory_order_seq_cst);}
8
9 void w_y() {y.store(1, std::memory_order_seq_cst);}
10
11 void r_xy() {
12     while (!x.load(std::memory_order_seq_cst)) {}
13     if (y.load(std::memory_order_seq_cst)) {++c;}
14 }
15
16 void r_yx() {
17     while (!y.load(std::memory_order_seq_cst)) {}
18     if (x.load(std::memory_order_seq_cst)) {++c;}
19 }
20
21 int main() {
22     x = 0; y = 0; c = 0;
23     std::thread t1(w_x), t2(w_y), t3(r_xy), t4(r_yx);
24     t1.join(); t2.join(); t3.join(); t4.join();
25     assert(c != 0); // assertion cannot fail
26 }
```

断言不会失败：当 r_xy 中的 while 循环终止时，所有线程都必须看到 x 为非零；当 r_yx 中的 while 循环终止时，所有线程都必须看到 y 为非零；至少其中一个必须在 r_xy 和 r_yx 中的 if 语句执行之前发生

## 获取-释放模型

- 对于获取-释放模型，内存顺序的选择如下：
  - 读取操作使用获取顺序（`std::memory_order_acquire`）
  - 写入操作使用释放顺序（`std::memory_order_release`）
  - 读-改-写操作使用读取和写入操作允许的顺序之一，或获取-释放顺序（`std::memory_order_acq_rel`），这会导致读取获取和写入释放。
- **- **不存在总顺序** 对 **所有** 原子对象的所有写入（与顺序一致性模型不同）。**
- 因此，线程不必就不同原子对象被修改的 **相对顺序** 达成一致。
- 原子对象 M 上的写入释放操作 $W$ **与** 读取 $W$ 写入值（或由 $W$ 牵头的释放序列写入的值）的 M 上的读取获取操作 **同步**。
- 获取-释放模型适用于涉及线程 **成对同步** 的情况，例如与互斥锁一起使用。
- 使用获取-释放模型，通常仍然可以在不过多困难的情况下推理代码行为。





## 示例：获取-释放模型

- 共享数据：
- x 和 y 的类型均为 std::atomic<int>，且初始值均为零

- 线程 1 代码（写入 x）：
- x.store(1, std::memory_order_release);

- 线程 2 代码（写入 y）：
- y.store(1, std::memory_order_release);

- 线程 3 代码（先读取 x 再读取 y）：
- int x1 = x.load(std::memory_order_acquire);
- int y1 = y.load(std::memory_order_acquire);

- 线程 4 代码（先读取 y 再读取 x）：
- int y2 = y.load(std::memory_order_acquire);
- int x2 = x.load(std::memory_order_acquire);

- 对 x 和 y 的存储操作之间不存在排序关系

- 因此，线程 3 和线程 4 不需要就 x 和 y 被修改的顺序达成一致

- 线程 3 中可能出现 x1 == 1 且 y1 == 0（即，线程 3 先看到 x 变化再看到 y 变化），线程 4 中可能出现 x2 == 0 且 y2 == 1（即，线程 4 先看到 y 变化再看到 x 变化）

```cpp
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<int> x, y, c;

void w_x() {x.store(1, std::memory_order_release);}
void w_y() {y.store(1, std::memory_order_release);}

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

- 断言可能失败：一个线程看到 x 或 y 非零并不意味着另一个线程也看到相同的情况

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

使用获取-释放模型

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
        {std::lock_guard<SpinLockMutex> lg(m); ++counter;}
}

int main() {
    std::thread t1(doWork), t2(doWork);
    t1.join(); t2.join();
    std::cout << counter << '\n';
}
```

## 传递依赖关系

- 对于在同一线程中执行的两个操作 A 和 B，如果 A 的结果被用作 B 的操作数（忽略某些特殊情况），则称 A 向 B 传递依赖。

- 示例：在下面的代码中，语句 A 向语句 B 传递依赖，但不向语句 C 传递依赖。

```
x = 42;    // A
y = x + 1; // B
z = 0;     // C
```

- 注意，“向……传递依赖”是“在……之前排序”的子集（即，前者蕴含后者）。

- 传递依赖关系具有传递性（即，如果 A 向 B 传递依赖且 B 向 C 传递依赖，则 A 向 C 传递依赖）。

- 示例：在下面的代码中，语句 A 向语句 B 传递依赖；且语句 B 向语句 C 传递依赖。因此，传递地，A 向 C 传递依赖。

```
x = 42;    // A
y = x + 1; // B
z = 2 * y; // C
```

- 另一种同步关系称为依赖有序之前关系。
- 如果读-消耗操作 B 读取了写-释放操作 A 写入的值（或 A 所领导的释放序列中的任何副作用），则写-释放操作 A 是 *依赖有序之前* 读-消耗操作 B 的。
- 对于在 *不同* 线程中执行的两个操作 A 和 B，如果 A 是依赖有序之前 B 的，则 A *线程间先行于* B。
- 因此，依赖有序之前关系也可以建立先行于关系。

- 线程间先行于关系描述了在先于、同步与和依赖有序之前关系之间的任意串联，有两个例外：
  1. 串联不允许以依赖有序之前后跟（一个或多个）在先于结束；且
  2. 串联不允许完全由在先于关系组成。

- 第一种限制是必需的，因为依赖有序之前关系仅同步数据依赖。

- 第二种限制是必需的，因为线程间先行于关系（按定义）必须涉及不同线程中的操作。

- 对于消耗-释放模型，内存顺序的选择如下：
  - 写入操作使用释放顺序（std::memory_order_release）
  - 读取操作使用消耗顺序（std::memory_order_consume）

- 消耗-释放模型与获取-释放模型相同，有一个重要区别，即所建立的同步关系类型。

- 写-释放操作 W 是依赖有序之前（在不同线程中）读取 W 所存储值（或 W 所领导的释放序列中的任何副作用）的读-消耗操作的。

- 换句话说，消耗-释放模型建立依赖有序之前关系，而获取-释放模型建立同步与关系。

- 从这个意义上说，消耗-释放模型比获取-释放模型更弱（即，同步的数据更少）。

```cpp
#include <thread>
#include <atomic>
#include <cassert>

int x = 0;
std::atomic<int> y(0);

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

- 程序在 x 上存在数据竞争；a 不向 x 传递依赖，因此 x = 42 不一定在断言中使用 x 之前发生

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

断言不会失败；对 p 的存储是依赖有序之前加载的，且加载向断言中的 *s 传递依赖

## 松弛模型

- 对于松弛模型，所有内存操作均使用松弛顺序（`std::memory_order_relaxed`）。

- 与获取-释放模型类似，对 *所有* 原子对象的更新不存在 *总顺序*（集体上）。

- *同一线程内* 对同一变量的操作满足先行于关系（即，在单个线程内，对单个原子变量的访问必须遵循程序顺序）。

- 与获取-释放模型不同，*不建立线程间同步* 关系。

- 不存在相对于其他线程的排序要求。

- 松弛顺序有时适用于更新计数器（例如，盲事件计数器）。

- 除非常简单的情况外，对使用松弛顺序的代码的含义和/或正确性进行推理可能 *极其困难*。





## 宽松模型的行为

- 考虑使用宽松顺序的原子内存操作
- 对于每个单独的原子对象，所有线程对更新的视图都与单个修改序列一致
- 读取操作（例如 `load`）：
  - 如果当前位置未设置，返回序列中的任意元素，并将当前位置设置为返回元素的位置
  - 否则，要么保持当前位置不变，要么在序列中向后移动并返回当前位置的值
- 写入操作（例如 `store`）：
  - 将值追加到序列末尾
  - 将当前位置设置为对应追加的值
- 读-改-写操作（例如递增、递减、交换、`compare_exchange`）：
  - 从序列中读取最后一个值
  - 按需要修改读取的值以获得新值
  - 将新值追加到序列末尾
  - 将当前位置设置为对应追加值的位置
- 读取返回的值有相当大的灵活性

```cpp
#include <atomic>
#include <thread>
#include <cassert>

std::atomic<int> x, y, c;

void w_x() {x.store(1, std::memory_order_relaxed);}

void w_y() {y.store(1, std::memory_order_relaxed);}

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

- 断言可能失败：一个线程看到 x 或 y 非零，并不意味着另一个线程也会看到相同的情况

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

- fetch_add 可以使用宽松顺序，因为只是盲目递增计数器（即，不基于计数器的值采取行动）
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

- done.store 可以使用宽松顺序，因为线程创建提供了同步
- done.load 可以使用宽松顺序，因为顺序不重要；不同的顺序就像其他线程以不同速度运行一样
- 对 done 的赋值必须是顺序一致的，以防止赋值越过 join 漂移（由于单线程优化）

- `shared_ptr` 的拷贝构造函数（它递增引用计数）大致如下：

```cpp
// ...
controlBlockPtr = other->controlBlockPtr;
controlBlockPtr->refCount.fetch_add (1,
    std::memory_order_relaxed);
// ...
```

- `shared_ptr` 的析构函数（它递减引用计数）大致如下：

```cpp
// ...
if (!controlBlockPtr->refCount.fetch_sub (1,
    std::memory_order_acq_rel)) {
    delete controlBlockPtr;
}
// ...
```

- 递增操作可以使用 *宽松顺序*，因为基于引用计数值 *未采取任何操作*。
- 递减操作需要使用 *获取-释放顺序*，以便递减不能漂移，并且执行删除的线程能看到数据的正确视图（所有递减形成一个 *同步链*）。

## 内存操作的释放语义

- 释放语义是一种只能应用于 *写入内存* 的操作的属性（即，读-改-写操作或普通写入）。
- 具有释放语义的写入操作称为 *写入释放*。
- 写入释放操作 W 不能与在程序顺序中 *位于 W 之前* 的任何读取或写入操作重新排序（即，内存操作不能从 W 之前移动到 W 之后）。
- 释放语义一词源自互斥锁。
- 在互斥锁的上下文中，互斥锁释放操作之前的操作（对应于临界区中的操作）不得移动到互斥锁释放操作之后，因为互斥锁释放操作之后的操作不受互斥锁保护。

![](img/c86dde5803a22b036ed54d757bc4f205_878_0.png)

获取语义是一种只能应用于 *从内存读取* 的操作的属性（即，读-改-写操作或普通读取）。

具有获取语义的读取操作称为 *读取获取*。

读取获取操作 R 不能与在程序顺序中 *位于 R 之后* 的任何读取或写入操作重新排序（即，内存操作不能从 R 之后移动到 R 之前）。

获取语义一词源自互斥锁。

在互斥锁的上下文中，互斥锁获取操作之后的操作（对应于临界区中的操作）不得移动到互斥锁获取操作之前，因为互斥锁获取操作之前的操作不受互斥锁保护。

![](img/c86dde5803a22b036ed54d757bc4f205_879_0.png)

- 对原子对象 *M* 上由释放操作 *A* 牵头的 *释放序列* 是 *M* 的修改顺序中副作用的最长连续子序列，其中第一个操作是 *A*，且每个后续操作
  - 由执行 *A* 的同一线程执行，或
  - 是原子读-改-写操作。

## 释放序列示例

```cpp
#include <thread>
#include <atomic>
#include <cassert>

int x = 0;
std::atomic<int> y(0);

int main() {
    std::thread t1([]() {
        x = 42;
        y.store(1, std::memory_order_release); // A
        y.store(2, std::memory_order_relaxed); // B
    });
    std::thread t2([]() {
        int r;
        while ((r = y.load(std::memory_order_acquire)) // C
            < 2) {}
        assert(x == 42);
    });
    t1.join();
    t2.join();
}
```

- A 和 B 中对 y 的存储构成由 A 中的存储牵头的释放序列
- 当 while 循环终止时，C 中的加载将读取由 B 中的存储写入的值（而不是 A 中的存储）
- A 与 C 同步，因为 C 读取了由 A 牵头的释放序列中的值
- 断言不会失败，因为 A 在 C 之前发生

内存栅栏（也称为内存屏障）是一种操作，它导致处理器和编译器对栅栏操作之前和之后发出的内存操作强制执行顺序约束。

栅栏之前的某些类型的内存操作保证不会与栅栏之后的某些类型的内存操作重新排序。

栅栏在某些情况下还可能引入 synchronizes-with 关系。

获取栅栏防止栅栏之后（按程序顺序）的任何读取或写入操作与栅栏之前（按程序顺序）的任何读取操作重新排序。（即，栅栏后的内存操作不能移动到栅栏前的任何读取操作之前。）

释放栅栏防止栅栏之前（按程序顺序）的任何读取或写入操作与栅栏之后（按程序顺序）的任何写入操作重新排序。（即，栅栏前的内存操作不能移动到栅栏后的任何写入操作之后。）

栅栏不是释放或获取操作，因为它不读取/写入内存。





- 可通过函数 `std::atomic_thread_fence` 插入内存栅栏

- 声明：
  ```cpp
  void atomic_thread_fence (std::memory_order order)
  noexcept;
  ```

- 如果 order 为 `std::memory_order_relaxed`，则无效

- 如果 order 为 `std::memory_order_acquire` 或 `std::memory_order_consume`，则为获取栅栏

- 如果 order 为 `std::memory_order_release`，则为释放栅栏

- 如果 order 为 `std::memory_order_acq_rel`，则为获取和释放栅栏

- 如果 order 为 `std::memory_order_seq_cst`，则为顺序一致的获取和释放栅栏

- **释放栅栏和获取栅栏。** 释放栅栏 A 与获取栅栏 B 同步，如果存在原子操作 X 和 Y，两者都对某个原子对象 M 进行操作，且 A 在 X 之前排序，X 修改 M，Y 在 B 之前排序，并且 Y 读取 X 写入的值或 X 如果是释放操作所将带头的假设释放序列中任何副作用写入的值。

- **释放栅栏和获取操作。** 释放栅栏 A 与对原子对象 M 执行获取操作的原子操作 B 同步，如果存在原子操作 X，使得 A 在 X 之前排序，X 修改 M，并且 B 读取 X 写入的值或 X 如果是释放操作所将带头的假设释放序列中任何副作用写入的值。

- **释放操作和获取栅栏。** 对原子对象 M 执行释放操作的原子操作 A 与获取栅栏 B 同步，如果存在 M 上的某个原子操作 X，使得 X 在 B 之前排序，并且读取 A 写入的值或 A 带头的释放序列中任何副作用写入的值。

## 示例：没有栅栏的错误代码

```cpp
#include <thread>
#include <atomic>
#include <iostream>

std::atomic<bool> ready(false);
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

对 ready 的原子存储与对 ready 的原子加载不同步，因为使用了宽松顺序；导致 data 上出现数据竞争

## 示例：带有栅栏的正确代码

```cpp
#include <thread>
#include <atomic>
#include <iostream>
std::atomic<bool> ready(false);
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

- 释放栅栏与获取栅栏同步，因为对 ready 的原子加载读取了对 ready 的原子存储的结果

- 除非有充分理由不这样做，否则请使用顺序一致顺序。

- 在语义规定线程之间有明确的成对同步的情况下，如果容易看出可以产生正确代码，请考虑使用获取-释放顺序。

- 仅在使用更强顺序的性能损失无法接受的情况下才考虑宽松顺序。

- 使用宽松顺序时要非常谨慎。即使是 C++ 内存模型的世界级专家也承认这可能很棘手。

- 始终让对内存模型非常了解的人彻底审查任何使用宽松顺序的代码。

### 第 3.4.11 节

## 参考文献

- 1. A. Williams. *C++ 并发实战*. Manning Publications, Shelter Island, NY, USA, 2012.
  这是一本关于 C++ 并发和多线程编程的相当全面的书。可以说，这是那些想学习如何使用 C++ 编写多线程代码的人可获得的最佳书籍。极好

- 2. M. J. Batty. *C11 和 C++11 并发模型*. 博士论文，剑桥大学，英国剑桥，2014 年 11 月。
  这篇写得非常好的博士论文介绍了 C++11/C11 内存模型，并提出了在数学上形式化、完善和验证该模型的工作。极好

- 3. M. Batty. *多核编程：C++0x*. 剑桥大学，英国剑桥，2010 年 11 月。
  这组幻灯片似乎曾用于剑桥大学多核编程课程的部分内容。

- 4. M. Herlihy 和 N. Shavit. *多处理器编程艺术*. Morgan Kaufmann, Burlington, MA, USA, 2008. 并发编程的良好参考。

- 5. S. V. Adve 和 K. Gharachorloo. *共享内存一致性模型：教程*. *IEEE Computer*, 29(12):66–76, 1996 年 12 月。

- 6. S. V. Adve 和 H.-J. Boehm. *内存模型：重新思考并行语言和硬件的理由*. *Communications of the ACM*, 53(8):90–101, 2010 年 8 月。

- 7. H.-J. Boehm 和 S. V. Adve. *你对共享变量或内存模型一无所知*. *Communications of the ACM*, 55(2):48–54, 2012 年 2 月。

- 8. H.-J. Boehm, 内存模型理由, ISO/IEC JTC1/SC22/WG14/N1479, 2010 年 5 月. http://www.open-std.org/jtc1/sc22/wg14/www/docs/n1479.htm

- 1. Herb Sutter. atomic<> 武器：C++11 内存模型和现代硬件，C++ and Beyond，美国北卡罗来纳州阿什维尔，2012 年 8 月 5–8 日。https://channel9.msdn.com/Shows/Going+Deep/Cpp-and-Beyond-2012-Herb-Sutter-atomic-Weapons-1-of-2 and https://channel9.msdn.com/Shows/Going+Deep/Cpp-and-Beyond-2012-Herb-Sutter-atomic-Weapons-2-of-2.（此演讲分两部分。）

- 2. Herb Sutter. C++ 并发，C++ and Beyond，美国北卡罗来纳州阿什维尔，2012 年 8 月 5–8 日。https://channel9.msdn.com/Shows/Going+Deep/C-and-Beyond-2012-Herb-Sutter-Concurrency-and-Parallelism.

- 3. Herb Sutter. 无锁编程（或者，抛接剃须刀片），CppCon，2014。https://youtu.be/c1g09aB9nbs and https://youtu.be/CmxkPChOcvw.（此演讲分两部分。）

- 4. Hans-J. Boehm. C++11 中的线程和共享变量。Going Native，美国华盛顿州雷德蒙，2012 年 2 月 2–3 日。https://channel9.msdn.com/Events/GoingNative/GoingNative-2012/Threads-and-Shared-Variables-in-C-11.

- 5. Mike Long. C++ 内存模型简介。挪威开发者大会，挪威奥斯陆，2014 年 6 月 15–19 日。https://vimeo.com/97419179.

- 6. Herb Sutter. 机器架构与你：编程语言从未告诉过你的事情。西北 C++ 用户组，美国华盛顿州雷德蒙，2007 年 9 月 19 日。http://nwcpp.org/september-2007.html.

- 7. Pablo Halpern. C++ 并行编程概述。CppCon，美国华盛顿州贝尔维尤，2014 年 9 月 8 日。https://youtu.be/y0GSc5fKt18.

- 8. Valentin Ziegler. C++ 内存模型。Meeting C++，德国柏林，2014 年 12 月 6 日。https://youtu.be/gpsz8sc6mNU.

# 第 4 部分

### 更多 C++

## 第 4.1 节

### 未定义行为和其他邪恶事物

### 未定义行为、未指定行为和实现定义行为

- **未定义行为**：标准未对其提出任何要求的行为（即，任何事情都可能发生）
- **未指定行为**：对于格式正确的程序结构和正确数据，取决于实现的行为；实现无需记录发生哪种行为；可能行为的范围通常在标准中指定
- **实现定义行为**：对于格式正确的程序结构和正确数据，取决于实现且每个实现都会记录的行为（即，只知道特定实现会发生什么）
- **始终避免未定义行为** 并且 **不要依赖未指定行为**；否则无法保证程序的正确行为
- **尽量避免依赖实现定义行为**；否则无法保证程序在所有语言实现中的正确行为（即，代码不可移植）





## 未定义行为示例

- 解引用空指针；例如：
  ```
  char* p = nullptr;
  char c = *p; // undefined behavior
  ```
- 尝试修改字符串字面量或任何其他 const 对象（不包括可变数据成员）：
  ```
  const int x = 0;
  const_cast<int&>(x) = 42; // undefined behavior
  ```
- 有符号整数溢出
- 求值一个在数学上未定义的表达式；例如：
  ```
  double z = 0.0;
  double x = 1.0 / z; // undefined behavior
  ```
- 从返回值函数（main 除外）未返回值
  ```
  int& increment(int& x) {
  ++x;
  } // undefined behavior
  ```
- 同一实体的多重定义
- 对指针进行算术运算，其结果位于数组开始之前或结束之后（即最后一个元素之后一个位置）；例如：
  ```c
  int v[10];
  int* p = &v[0];
  --p; // undefined behavior
  ```

- 使用指向生命周期已结束的对象的指针

- 向左移动负数位；例如：
  ```c
  int i = 1;
  i << (-3); // undefined behavior
  ```

- 将值移动的位数大于或等于数值的位数；例如：
  ```c
  int i = 1;
  i << 10000; // undefined behavior
  ```

- 使用未初始化的自动变量；例如：
  ```c
  void func() {
      int i; ++i; // undefined behavior
  }
  ```

- 函数参数求值的顺序；例如：

  ```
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

- #pragma 指令的含义
- #include 指令的嵌套限制
- "" 和 <> 头文件的搜索位置
- 搜索头文件的位置顺序
- char 的有符号性
- 除 char、signed char、unsigned char 之外的内置类型的 sizeof
- size_t、ptrdiff_t 的类型
- main 函数的参数
- 对齐（即，特定类型对象可被放置的地址限制）
- 负值右移的结果
- C++ 标准库各部分使用的精确类型（例如，vector<T>::iterator 所命名的实际类型）
- asm 声明的含义
- 有关更多示例，请参见 C++11 标准中的“实现定义行为索引”部分

## 无友元访问私有成员（合法但邪恶）

```
1 #include <iostream>
2
3 template <typename Tag>
4 typedef Tag::type saved_private_v;
5
6 template <typename Tag, typename Tag::type x>
7 bool save_private_v = (saved_private_v<Tag> = x);
8
9 class Widget {
10 public:
11     Widget(int i) : i_(i) {}
12 private:
13     int i_;
14
15     int f() const {return i_;}
16 };
17
18 struct Widget_i_ {using type = int Widget::*;};
19 struct Widget_f_ {using type = int (Widget::*)() const;};
20
21 template bool save_private_v<Widget_i_, &Widget::i_>;
22 template bool save_private_v<Widget_f_, &Widget::f_>;
23
24 int main() {
25     Widget w(42);
26     std::cout << w.*saved_private_v<Widget_i_> << '\n';
27     std::cout << (w.*saved_private_v<Widget_f_>)() << '\n';
28 }
```

## 第 4.2 节

## 最佳实践、技巧和常见陷阱

- 不要使用 `std::istream::eof` 来判断之前的输入操作是否失败，因为这并不总是有效
- `eof` 仅返回流的文件结束（EOF）标志
- 流的 EOF 标志可能在 *成功* 的输入操作期间被设置（当输入操作发生在文件结束前刚好时）
- 使用流提取器（即 `operator>>`）时，字段通常由空白符分隔
- 要读取空白符分隔字段中的所有数据，必须读取字段 *之后的一个字符* 才能知道字段结束
- 如果字段后紧跟 EOF 且中间没有任何空白字符，读取字段之后的一个字符将导致遇到 EOF 并设置流的 EOF 位
- 然而，在上述情况中，EOF 被设置并不意味着输入操作失败，仅表示读取的字段后流数据立即结束

- eof 的错误用法示例：

  ```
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

- 代码错误地假设 eof 仅在前一个输入操作失败时才返回 true

- 如果流中的最后一个字段后面没有至少一个空白字符，则该字段将被错误地忽略；例如，如果输入流由字符序列 '1'、空格、'2' 组成，程序将输出：

  ```
  1
  EOF encountered
  ```

- 要判断输入操作是否失败，只需检查流是否处于失败状态

- 如果已知流处于失败状态，并且需要具体确定失败是否由于遇到 EOF 导致，则使用 eof

- eof 的正确用法示例：

  ```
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

- std::endl 不是某种字符串常量
- std::endl 是流操纵符，声明为
  std::ostream& std::endl (std::ostream&)
- 向流插入 endl 始终（无论操作系统如何）
  等同于输出单个换行字符 '\n' 然后刷新流
  流
- 流的刷新可能会带来非常大的开销；因此仅在
  严格必要时才刷新

- 某些操作系统用单个换行符（即 `'\n'`）终止行，而其他操作系统使用回车换行对（即 `'\r'` 加上 `'\n'`）
- `endl` 的存在与以操作系统无关的方式处理换行无关
- 当流以文本模式打开时，换行字符与操作系统用于终止行的任何字符之间的转换会自动执行（输入和输出均如此）
- 上述转换适用于所有输入和输出的字符，与 `endl` 无关

## 流提取失败

- 对于内置类型，如果流提取失败，流提取目标的值取决于失败原因

- 在以下示例中，如果流提取失败，x 的值是多少：

  ```
  int x;
  std::cin >> x;
  if (!std::cin) {
      // what is value of x?
  }
  ```

- 在上述示例中，流提取失败时 x 可能未初始化

- 如果失败是由于 I/O 错误或 EOF 导致，提取目标不会被修改

- 如果失败是由于格式错误的数据导致，提取目标为零

- 如果失败是由于溢出导致，提取目标为最接近的机器可表示值

- 常见错误：错误地假设提取失败时提取目标总是会被初始化

- 对于类类型，也危险地假设提取失败时总是会写入提取目标

## 流提取失败（续）

```
1 #include <iostream>
2 #include <sstream>
3 #include <limits>
4 #include <cassert>
5
6 int main() {
7     int x;
8
9     std::stringstream s0("");
10    x = -1;
11    s0 >> x;
12    // No data; x is not set by extraction.
13    assert(s0.fail() && x == -1);
14
15    std::stringstream s1("A");
16    x = -1;
17    s1 >> x;
18    // Badly formatted data; x is zeroed.
19    assert(s1.fail() && x == 0);
20
21    std::stringstream
22    s2("9999999999999999999999999999999999999999999999");
23    x = -1;
24    s2 >> x;
25    // Overflow; x set to closest machine-representable value.
26    assert(s2.fail() && x == std::numeric_limits<int>::max());
27 }
```





## abs 函数

考虑一个带有以下源代码清单的程序：

```
#include <iostream>
#include <cstdlib>
int main() {std::cout << abs(-1.5) << '\n';}
```

C++ 实现被允许（但不要求）将 C abs 函数放置在全局命名空间中。

如果实现不这样做，上述程序将无法编译（避免了接下来讨论的更令人担忧的问题）。

但是，如果 C++ 实现确实这样做（在实践中并不罕见），上述程序将成功编译，但运行时行为出乎意料。

特别是，程序将输出值 1，而不是程序员可能期望的值 1.5。

由于 C abs 函数声明为 int abs(int)，使用此函数将引入从 double 到 int 的转换，导致意外结果。

- 上一张幻灯片中的问题可以轻松避免，方法如下。
- 首先，包含头文件 `cmath`，它为各种内置类型（包括 `double`）提供了 `std::abs` 的重载。
- 然后，调用函数 `std::abs`（而不是 `::abs`）。
- 例如，以下代码将按预期行为，输出值 1.5：

```
#include <iostream>
#include <cmath>
int main() {std::cout << std::abs(-1.5) << '\n';}
```

## 字面量的类型

- 指定字面量时，请注意使用正确类型的字面量，因为类型通常非常重要。
- 例如，以下代码将打印什么值，以及（更重要的是）为什么：

```
std::vector<double> values;
values.push_back(0.5);
values.push_back(0.5);
// Compute the sum of the elements in the vector values.
double sum = std::accumulate(values.begin(),
values.end(), 0);
std::cout << sum << '\n';
```

- 提示：sum 的打印值不是 1。
- 为了确定将打印什么值，请仔细查看 std::accumulate 的定义。
- 答案：sum 的打印值是 0。
- 考虑 *istream* 或 *ostream* 对象 *s*
- !*s* 等价于 *s*.fail()
- **bool**(*s*) 不等价于 *s*.good()
- *s*.good() 与 !*s*.fail() 不相同
- 不要将 *good* 用作 *fail* 的反义，因为这是错误的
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

- 上述代码运行时会做什么？
- 在构造函数中，x_ 在 y_ 之前初始化，导致在 y_ 初始化之前使用 y_
- 严格来说，这是未定义行为
- 在实践中，当构造函数体执行时，x_ 很可能只是一个垃圾值，断言将失败
- 要小心全局对象的初始化顺序
- 示例（带有三个源文件的程序）：

```
int main() {
}
```

```
#include <vector>
std::vector<int> v = {1, 2, 3, 4};
```

```
#include <vector>
extern std::vector<int> v;
std::vector<int> w = {v[0], v[1]};
```

- 不保证 v 会在 w 之前构造
- 如果 w 在 v 之前构造，将发生不好的事情
- 翻译单元（即源文件，大致来说）之间的初始化顺序没有保证

## 通过前置递增/递减实现后置递增/递减

- 使用前置递增/递减实现后置递增/递减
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

## 类大小与成员大小之和

- 编译器可以（并且确实会）向类/结构体添加填充
- 示例：

```
1 #include <iostream>
2
3 class Widget {
4 // ...
5 private:
6 char c;
7 int i;
8 };
9
10 int main() {
11 // two numbers printed not necessarily the same
12 std::cout << sizeof(char) + sizeof(int) << ' ' <<
13 sizeof(Widget) << '\n';
14 std::cout << alignof(int) << ' ' <<
15 alignof(Widget) << '\n';
16 }
```

- 许多处理器对数据放置对齐限制（例如，大小为 n 的数据类型必须对齐到起始地址为 n 的倍数）
- 其他因素也会增加类/结构体的大小（例如，虚函数表指针）

![](img/c86dde5803a22b036ed54d757bc4f205_917_0.png)

- `struct Thing { char c; int i; };`
- 假设 `sizeof(int)` 是 4，`alignof(int)` 是 4
- 实现向结构体添加填充，使 `int` 数据成员适当对齐（即，偏移量是 4 的倍数）

- 对于整型操作数，除法运算符产生代数商，丢弃任何小数部分（即，向零舍入）
- 如果商 a / b 可在结果类型中表示，
  (a / b) * b + a % b 等于 a
- 所以，假设 b 不为零且没有溢出，a % b 等于
  a - (a / b) * b
- 取模运算符的结果不一定非负
- 示例：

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
func(std::string(s) + std::string("", "") + std::string(p));
func(std::string(p) + std::string("", "") + std::string(s));
```

- 不必要的临时对象！
- 修复：

```
func(s + "", "" + p);
func(p + "", "" + s);
```

- 以下代码有什么问题？

```
std::vector<std::string> v;
std::string s("one");
v.push_back(std::string(s));
v.push_back(std::string(s + ", two"));
v.push_back(std::string("three"));
v.push_back(std::string());
```

- 同样，不必要的临时对象。
- 修复：

```
v.push_back(s);
v.push_back(s + ", two");
v.emplace_back("three");
v.emplace_back();
```

- 此代码有什么问题？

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
- 例如，如果 new Y 抛出异常，x_ 将泄漏。
- 修复：

```
class TwoResources {
public:
    TwoResources() : x_(make_unique<X>()),
                     y_(make_unique<Y>()) {}
private:
    unique_ptr<X> x_;
    unique_ptr<Y> y_;
};
```

- 以下代码有什么问题？

```
const std::string getMessage() {
    return "Hello";
}
```

- const 返回值将与移动语义交互不佳，因为返回的对象不能用作移动操作的源（因为移动操作的源必须是可修改的）。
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

- 由于使用了 std::move，返回语句中表达式的类型与函数返回类型不匹配（即，std::vector<int> 与 std::vector<int>&&）。
- 只有当返回语句中表达式的类型与函数返回类型匹配时，才能应用 RVO/NRVO。
- 因此，在这种情况下无法应用 RVO/NRVO。
- 如果类型本来就不匹配（例如，两个元素的 std::tuple 和 std::pair），那么使用 std::move 是合理的。





- 将右值引用返回给右值引用参数可能会导致非常微妙的错误。

- 示例：

```cpp
std::string&& join(std::string&& s, const char* p) {
    return std::move(s.append("", "").append(p));
}

std::string getMessage() { return "Hello"; }

void func() {
    const std::string& r = join(getMessage(), " World");
    // lifetime of temporary returned by getMessage
    // not extended to lifetime of r since not
    // directly bound to r
    // r now refers to destroyed temporary
}
```

- 修复：

```cpp
std::string join(std::string&& s, const char* p) {
    return std::move(s.append("", "").append(p));
}
```

- 返回右值引用应尽可能避免，除非在非常特殊的情况下（例如 `std::forward` 和 `std::move`）。

- 永远不要为 `std::make_pair` 提供显式模板实参。

- 设 `x` 和 `y` 分别为类型 `X` 和 `Y` 的对象。

- 以下代码有什么问题？
  `std::make_pair<X, Y>(x, y)`

- `make_pair` 的声明如下：

  ```cpp
  template <class T1, class T2>
  pair<V1, V2> make_pair(T1&& x, T2&& y);
  ```

  其中 `V1` 和 `V2`（除特殊情况外）分别为 `std::decay_t<T1>` 和 `std::decay_t<T2>`。

- 例如，如果 `X` 和 `Y` 为 `int`，则 `make_pair` 具有两个右值引用参数，它们无法绑定到左值 `x` 和 `y`。

- 使用 `make_pair(x, y)` 或有时使用 `pair<X, Y>(x, y)`。

- 创建 `std::shared_ptr` 对象时，优先使用 `std::make_shared`（而非显式使用 `new` 配合 `shared_ptr`）
- 更高效
- 控制块和被拥有对象可以一起分配
- 一次内存分配而非两次；缓存效率更好
- 异常安全性更好（避免资源泄漏）

## 谨慎混用有符号和无符号类型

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

- 要注意涉及整型的提升和转换规则
- 如果不考虑这些规则，代码可能不会按预期行为

## 第 4.3 节

### 惯用法

### 代理类

- 代理类为另一个类提供修改后的接口

### 代理类示例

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

## 第 4.4 节

### C 兼容性

- 虽然 C++ 尽可能保持与 C 的兼容性，但两种语言之间存在许多不兼容之处。
- 不幸的是，随着 C++ 和 C 的不断发展，这两种语言之间的不兼容之处继续增加。
- 在实践中，许多 C 程序是有效的 C++ 程序，因此可以用 C++ 编译器编译。
- 然而，一些 C 程序可能需要大量修改才能成为有效的 C++。
- 下面给出了 C++ 和 C 之间不兼容的几个示例。

```cpp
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
- 一些 C 程序可能会将其中一些关键字用作标识符（例如 `new`、`delete`）。

```cpp
1 #include <stdio.h>
2
3 int plusOne(); /* no arguments specified */
4
5 int main(int argc, char** argv) {
6     printf("%d\n", plusOne(0));
7     return 0;
8 }
9
10 int plusOne(int i) {
11     return i + 1;
12 }
```

- 在 C 中，无参数的函数声明意味着参数未指定。
- 在 C++ 中，无参数的函数声明意味着函数不接受任何参数。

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

```cpp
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

C 从 **void*** 到任何指针类型提供隐式转换，而 C++ 则不提供。

```cpp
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

- C 和 C++ 都允许嵌套结构体类型，但作用域规则不同。

# 第 5 部分

## 库

## 第 5.1 节

### Boost 库

### 第 5.1.1 节

### 简介

- Boost 库是一组免费、经过同行评审的可移植 C++ 源代码库的集合
- 许可证鼓励商业和非商业用途
- Boost 库通常后来被 C++ 标准采纳
- 网站：http://www.boost.org

### 容器和数据结构

| 库 | 描述 |
|---|---|
| Bimap | 双向映射（即，映射中存储的两种类型都可用作键的关联容器） |
| Container | 标准库容器及其扩展 |
| Heap | 优先队列数据结构 |
| Intrusive | 侵入式容器和算法 |
| Multi-Array | 通用 N 维数组 |
| Multi-Index | 维护一个或多个具有不同排序和访问语义的索引的容器 |

### 迭代器

| 库 | 描述 |
|---|---|
| Iterator | 扩展 C++ 标准迭代器要求的概念以及基于这些概念构建迭代器的组件；包括多个迭代器适配器 |

### 数学与数值计算

| 库 | 描述 |
|---|---|
| Interval | 区间算术 |
| Math | 各种数值类型和数学函数 |
| Multiprecision | 用于浮点数、整数和有理数运算的扩展精度算术类型 |
| Rational | 有理数类 |

### 字符串和文本处理

| 库 | 描述 |
|---|---|
| Lexical Cast | 一般文本转换，例如将 `int` 转换为 `std::string` 或反之 |
| Tokenizer | 将字符串或其他字符序列拆分为一系列标记 |





## Image and Geometry Processing

| Library | Description |
|---|---|
| Geometry | 几何算法、原语和空间索引 |
| GIL | 通用图像库 |
| Graph | 图类型和算法 |

## Input/Output

| Library | Description |
|---|---|
| I/O State Savers | 用于保存/恢复与I/O流关联的状态的类 |

## Miscellaneous

| Library | Description |
|---|---|
| Program Options | 通过命令行或配置文件处理程序选项 |

## Concurrent Programming

| Library | Description |
|---|---|
| Fiber | 用户态线程库 |
| Compute | 并行/GPU计算库 |

### Section 5.1.2

### Examples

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

```cpp
#include <cmath>
#include <boost/multiprecision/gmp.hpp>
#include <iostream>

using boost::multiprecision::mpz_int;

mpz_int factorial(const mpz_int& n) {
    mpz_int result = 1;
    for (mpz_int i = n; i >= 2; --i) {
        result *= i;
    }
    return result;
}

int main() {
    std::cout << factorial(200) << '\n';
}

/* Output:
788657867364790503552363213932185062295135977687173263294
742533244359449963403342920304284011984623904177212138919
638830257642790242637105061926624952829931113462857270763
317237396988943922445621451664240254033291864131227428294
853277524242407573903240321257405579568660226031904170324
062351700858796178922222789623703897374720000000000000000
000000000000000000000000000000000000000000000000000000000
*/
```

```cpp
#include <iostream>
#include <cmath>
#include <boost/multiprecision/gmp.hpp>

using boost::multiprecision::mpf_float;

mpf_float pi(const mpf_float& tolerance) {
    static const mpf_float one(1), two(2), four(4);
    mpf_float result(four);
    mpf_float i(1);
    bool minus(true);
    mpf_float term;
    do {
        term = four / (two * i + one);
        if (minus) {
            result -= term;
        } else {
            result += term;
        }
        minus = !minus;
        ++i;
    } while (abs(term) > tolerance);
    return result;
}

int main() {
    std::cout << std::setprecision(16) << pi(1e-7) << '\n';
}
```

### Section 5.1.3

### References

- 1. Boris Schaling. Boost中的容器. C++ Now, 2013. https://youtu.be/FM-fUjhoCp0.
- 2. Boris Schaling. 面向初学者的Boost.Graph. C++ Now, 2013. https://youtu.be/uYvBH7TZlFk.
- 3. Nat Goodspeed. Fiber库. C++ Now, 2016. https://youtu.be/gcNph0WuUb0.
- 4. Kyle Lutz. Boost.Compute：用于GPU/并行计算的库. C++ Now, 2015. https://youtu.be/q7oCblCtTT8.

## Section 5.2

### 计算几何算法库（CGAL）

- 有关CGAL库的信息，请参阅以下网站提供的教材和讲义幻灯片：
  - http://www.ece.uvic.ca/~mdadams/waveletbook

## Section 5.3

### 开放图形库（OpenGL）

- 有关OpenGL库的信息，请参阅以下网站提供的教材和讲义幻灯片：
  - http://www.ece.uvic.ca/~mdadams/waveletbook

# 第 6 部分 编程

## Section 6.1

### 良好的编程实践

- 保持源代码*格式*的一致性（例如，缩进策略，制表符与空格，间距，括号/圆括号）。
- 避免与常见做法相悖的格式风格。
- 保持标识符（例如，对象、函数、命名空间、类型的名称）和文件所使用的*命名约定*的一致性。
- 避免与常见做法相悖的古怪命名约定。
- 对代码进行*注释*。如果代码文档完善，应该能够在没有任何先验代码知识的情况下快速确定代码的作用。
- 为标识符（例如，对象、函数、类型等的名称）使用*有意义的名称*。这可以提高代码的可读性。
- 避免*魔法字面常量*。定义一个常量对象并为其赋予有意义的名称。

```cpp
const int maxTableSize = 100;
std::vector<TableEntry> table(maxTableSize);
```

- 如果程序要求某些*用户输入约束*必须满足才能正确工作，不要假设这些约束会被满足。相反，始终检查它们。
- 始终*优雅地*处理错误。
- 提供*有用*的错误消息。
- 始终*检查返回代码*。即使操作/函数理论上不可能失败（在假设无错误代码的前提下），在实践中也可能由于错误而失败。
- 如果执行的操作可能失败，请检查操作的*状态*以确保其没有失败（即使您认为它不应该失败）。例如，检查流上的错误条件。
- 如果函数可能失败，始终检查其*返回值*。

### 简单性

- 不要*不必要地复杂化*代码。使用能够满足当前问题需求的最简单解决方案。

- 不要施加*虚假的限制*。如果可以在不复杂化代码的情况下处理更一般的情况，并且处理这种更一般的情况可能很有帮助，那么请处理这种情况。

- 不要*不必要地优化*代码。高度优化的代码通常可读性要差得多。此外，高度优化的代码通常更难正确编写（即，没有错误）。不要编写明显会导致性能问题的极其低效的代码，但也不要在避免已知会导致性能问题的极端低效之外再进行优化。

### 代码重复

- 避免*代码重复*。如果在多个地方需要相似的代码，请将代码放入函数中。此外，利用模板来避免代码重复。

- 避免代码重复有许多优点。
  - 它简化了代码理解。（理解一次，而不是n次。）
  - 它简化了测试。（测试一次，而不是n次。）
  - 它简化了调试。（在一个地方修复错误，而不是n个地方。）
  - 它简化了代码维护。（在一个地方更改代码，而不是n个地方。）

- 充分利用可用的*库*。不要重复造轮子。如果库提供了所需功能的代码，请使用库中的代码。

- 避免函数中出现**多个返回路径**（即，多个退出点），当它们用于使代码结构复杂化（而非简化）时。

- 避免使用**全局对象**。例如，使用静态数据成员而不是全局对象。在设计良好的代码中，很少需要全局对象。

- 确保代码是**const正确**的。

- 如果对象不需要更改，请将其设为const。这可以提高代码的可读性。这也有助于确保代码的const正确性。

- 避免将许多未知标识符带入作用域。例如，避免使用如下结构：

```cpp
using namespace std;
```

仅在需要时才将标识符带入作用域。

- 不要依赖*未定义/未指定/实现定义的行为*。不要依赖语言未承诺的任何行为。不要依赖库的未记录功能。也就是说，不要以一种可能仅在某些计算平台上或月圆之夜才能工作的方式编写代码。
- 启用*编译器警告消息*。注意编译器发出的警告消息。
- 学习如何使用*源级调试器*。有时您将绝对需要它。
- 小心避免使用不引用有效数据的引用、指针、迭代器。始终要清楚哪些操作会使引用、指针和迭代器失效。




## 测试：前置条件和后置条件

- 前置条件：函数被调用前必须为真的条件
- 例如，计算 \(x\) 平方根的函数的前置条件：\(x \ge 0\)
- 后置条件：函数被调用后必须为真的条件
- 例如，从大小为 \(n\) 的表中移除条目的函数的后置条件：表的新大小 \(n - 1\)
- 只要可行，就检查函数的前置条件和后置条件是否被违反
- 如果前置条件或后置条件被违反，立即终止程序，以帮助定位错误（例如，通过调用 `std::abort` 或 `std::terminate`）

- 编写代码时最重要的一点是它能够*正确*地完成其预定任务。也就是说，不应该有任何错误。

- *测试*你的代码。如果你花在测试代码上的时间不如编写代码的时间多，那么你可能没有做足够的测试。

- 测试应尽可能覆盖大部分代码（即，提供良好的*代码覆盖率*）。

- 设计并组织你的代码，使其易于测试。换句话说，测试应在*设计阶段*予以考虑。

- 你的代码会有错误。设计你的代码，使其能帮助你隔离错误。使用*断言*。使用*前置条件*和*后置条件*。

- 设计你的代码，使其模块化并能*分块*编写和测试。软件的首次测试绝不应该是对整个软件进行整体测试。

- 通常，为了充分测试代码，必须编写独立的*专用测试代码*。

## 代码示例

- 一维数组类的下标运算符：

```
template <class T>
const T& Array_1<T>::operator[](int i) const {
  // Precondition: index is in allowable range
  assert(i >= 0 && i < data_.size());
  return data_[i];
}
```

- 接受指针参数的函数：

```
int stringLength(const char* ptr) {
  // Precondition: pointer is not null
  assert(ptr != 0);
  // Code to compute and return string length.
  // ...
}
```

- 修改高度复杂数据结构的函数：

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

## 有限精度算术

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

- 注意：除非另有明确说明，所有数字均为十进制。
- 1/3 在三进制中的表示是什么？
  - 1/3 = 0.3̅ = 0.1₃
- 1/10 在二进制中的表示是什么？
  - 1/10 = 0.1 = 0.00011₂
- 一个数在某个特定进制中可能具有有限个非零数字的表示，而在另一个进制中则没有。
- 因此，当一个值必须用有限个有效数字表示时，进制很重要（即，影响近似误差）。
- 例如，在二进制中，1/10 无法仅用有限个有效数字精确表示。
  - 0.00011₂ = 0.09375
  - 0.000110011₂ = 0.099609375
  - ...

- 有限精度数字表示只能表示少量固定数量的数字
- 由于数字数量有限，许多值无法精确表示
- 当所需值无法精确表示时，选择最近的可表示值（即，四舍五入到最近的可表示值）
- 有限精度表示可能会因舍入、下溢和上溢而产生误差
- 有限精度表示的两大类：
  - 1. 定点表示
  - 2. 浮点表示

- 定点表示：小数点在数字中保持固定位置

- 如果小数点固定在最低有效数字位右侧，则得到整数格式

| 格式 | 表示法 |
|------|--------|
| 整数格式 | $a_{n-1} a_{n-2} \cdots a_1 a_0 \cdot$ |
| 分数格式 | $\cdot a_{n-1} a_{n-2} \cdots a_1 a_0$ |

- 如果小数点固定在最高有效数字位左侧，则得到纯分数格式

- 定点表示所能表示的值范围*相当有限*

- 量级差异很大的数字不易用定点表示轻松表示

- 解决范围问题的一个方法是让程序员为每个定点数维护缩放因子，但这很笨拙且容易出错

- 浮点表示：小数点不固定在数字中的特定位置；相反，允许小数点移动，并自动维护缩放因子以跟踪小数点的位置

- 一般来说，浮点值表示形式为 \( x = sr^e \) 的数字 x

  \( x = sr^e \),

- s 是带符号整数，具有固定数量的数字，称为有效数字

- e 是带符号整数，具有固定数量的数字，称为指数

- r 是满足 \( r \ge 2 \) 的整数，称为基数

- 在实践中，r 通常为 2

- 对于固定的 r，如果不对 s 和 e 施加约束，特定 x 的表示不唯一（例如，\( 5 \cdot 10^0 = 0.5 \cdot 10^1 = 0.05 \cdot 10^2 \)）

- 为了最大化有效数字中的有效数字数量，通常选择 s 和 e，使得有效数字中的第一个非零数字位于小数点左侧（即，1 ≤ |s| < r）；这种形式的数字称为规格化；否则称为非规格化

- 有时会使用其他规格化/非规格化定义，但上述定义与 IEEE 754 标准一致

- 示例：

```
0.75 = 0.11₂ = 1.1₂ · 2⁻¹
1.25 = 1.01₂ = 1.01₂ · 2⁰
-0.5 = -0.1₂ = -1.0₂ · 2⁻¹
```

- （二进制）浮点运算最广泛使用的标准
- 规定四种浮点格式：单精度、双精度、单精度扩展和双精度扩展
- 单精度和双精度格式称为基本格式
- 基数 2
- 三个整数参数决定给定格式中可表示的值：
  - 有效数字位数 p（即精度）
  - 最大指数 Emax
  - 最小指数 Emin
- 四种格式的参数如下：

| 参数 | 单精度 | 单精度扩展 | 双精度 | 双精度扩展 |
|------|--------|------------|--------|------------|
| p | 24 | ≥ 32 | 53 | ≥ 64 |
| Emax | 127 | > 1023 | 1023 | ≥ 16383 |
| Emin | -126 | ≤ -1022 | -1022 | ≤ -16382 |
| 指数偏置 | 127 | 未指定 | 1023 | 未指定 |

- 对于每种格式，可以表示以下形式的数字

  $(-1)^s 2^E (b_0.b_1 b_2 \cdots b_{p-1})$

  其中 $s \in \{0, 1\}$，$E$ 是满足 $E_{\min} \le E \le E_{\max}$ 的整数，且 $b_i \in \{0, 1\}$

- 此外，可以表示四个特殊值：$+\infty, -\infty$，信号 NaN 和静默 NaN

- NaN 由以下情况产生：
  - 至少有一个 NaN 操作数的运算
  - 产生不定式的运算，例如 0/0、$(\pm\infty)/(\pm\infty)$、$0 \cdot (\pm\infty)$、$(\pm\infty) \cdot 0$、$(+\infty) + (-\infty)$ 和 $(-\infty) + (+\infty)$
  - 产生复数结果的实运算，例如负数的平方根、负数的对数、超出 $[-1, 1]$ 范围的数的反正弦/反余弦

- 只要可能，始终以规格化形式表示数字；在这种情况下，$b_0 = 1$ 且 $b_0$ 无需作为有效数字的一部分显式存储

- 使用保留指数值（即不在 $E_{min} \le E \le E_{max}$ 范围内的指数值）的位模式来表示 $\pm 0, \pm \infty$，非规格化数和 NaNs

- 每个（基本）格式由三个字段组成：
  - 一个符号位 s
  - 一个偏置指数，$e = E + \text{bias}$
  - 一个尾数，$f = .b_1 b_2 \cdots b_{p-1}$

- 格式之间的唯一区别是偏置指数和尾数字段的大小

- 基本格式数字表示的值与其符号、指数和尾数字段相关，但由于存在零、无穷大和 NaNs，这种关系变得复杂

- 采用“偏置”和“符号-数值”格式的“奇怪”组合来编码浮点值，其选择使得非负浮点值的排序方式与整数相同，从而允许使用整数比较来比较浮点数




## 单精度格式:

![](img/c86dde5803a22b036ed54d757bc4f205_978_0.png)

## 双精度格式:

![](img/c86dde5803a22b036ed54d757bc4f205_978_1.png)

## 编码摘要:

| 情况 | 指数 | 尾数 | 值 |
|---|---|---|---|
| 规格化 | \(E_{min} \le E \le E_{max}\) | — | \((-1)^s 2^E (1 + f)\) |
| 非规格化 | \(E = E_{min} - 1\) | \(f \ne 0\) | \((-1)^s 2^{E_{min}} f\) |
| 零 | \(E = E_{min} - 1\) | \(f = 0\) | \((-1)^s 0\) |
| 无穷大 | \(E = E_{max} + 1\) | \(f = 0\) | \((-1)^s \infty\) |
| NaN | \(E = E_{max} + 1\) | \(f \ne 0\) | NaN |

- 十进制数 5.25₁₀ 在单精度格式中如何表示？
- 5.25₁₀ = 101.01₂ · 2⁰ = 1.0101₂ · 2²
- 因此，s = 0，e = 2₁₀ + 127₁₀ = 129₁₀ = 10000001₂，f = 0101000···0，得到的字为：

| 0 | 10000001 | 01010000000000000000000 |
|---|---|---|
| s | e | f |

- 十进制数 -9.125₁₀ 在双精度格式中如何表示？
- -9.125₁₀ = -1001.001₂ · 2⁰ = -1.001001₂ · 2³
- 因此，s = 1，e = 3₁₀ + 1023₁₀ = 1026₁₀ = 10000000010₂，f = 001001000···0，得到的字为：

| 1 | 10000000010 | 0010010000000000000000000000000000000000000000000000 |
|---|---|---|
| s | e | f |

- 理解使用有限精度算术的影响。
- 不要对特定定点或浮点类型可表示的值集做出无效假设。
- 整数算术可能会*溢出*。请小心避免溢出。
- 浮点算术可能会*溢出和下溢*。
- 然而，更重要的是，浮点算术存在*舍入误差*。如果你对舍入误差的存在并不深感困扰，那你应该感到困扰，因为它在许多情况下可能会引起重大问题。

- D. Goldberg. 《每位计算机科学家都应了解的浮点算术知识》. ACM 计算机调查, 23(1):5–48, 1991年3月
- IEEE Std. 754-1985 — IEEE 二进制浮点算术标准，1985年
- IEEE Std. 754-2008 — IEEE 浮点算术标准，2008年

- John Farrier, 《揭秘浮点数》, CppCon, 美国华盛顿州贝尔维尤, 2015年9月24日. https://youtu.be/k12BJGSc2Nc.

## 第 6.3 节

## 软件开发文档

- 文档在软件开发过程中起着至关重要的作用
- 在开发过程的不同阶段，将软件的各个方面以书面形式形式化有很多好处
- 考虑两种类型的文档：
  - 1. 软件需求规格说明书
  - 2. 软件设计描述
- 软件需求规格说明书 (SRS)：描述软件应该做什么（从外部视角）
- 软件设计描述 (SDD)：描述软件内部如何工作

- 建立消费者和承包商之间关于软件预期功能以及非预期功能的协议
- 可以看作是客户和承包商之间的合同
- 功能：软件做什么？（解决什么问题？）
- 外部接口：软件如何与外部代理（如人类、硬件和软件）交互（例如，命令行界面、图形用户界面、应用程序接口）
- 性能：各种功能的速度、可用性、响应时间、恢复时间
- 属性：关于可靠性、可用性、可维护性、可移植性、安全性的考虑
- 施加在实现上的设计约束：实现语言、资源限制、运行环境
- 需求所基于的假设

- 区分需求类别：
  - 必需：除非满足需求，否则软件将不可接受
  - 条件性：满足需求会增强软件，但未满足也不会使其不可接受
  - 可选：可能有价值也可能没有价值的功能类别
- 不应将软件需求的细节留待确定
- 只关注软件需要做什么，而不是如何做（即，不应描述任何设计或实现细节）
- 典型用例
- 施加在软件上的约束：
  - 时间约束
  - 内存约束
- 软件限制：
  - 输入数据的限制
  - 方法参数的允许范围
  - 对其他软件的依赖（例如，运行所需的其他程序）

- 外部接口：软件如何与外部代理（如人类、硬件和软件）交互
- 命令行界面 (CLI) (针对程序)
  - 选项（例如，必需与可选、默认设置）
  - 标准输入、输出、错误
  - 退出状态
- 图形用户界面 (GUI) (针对程序)
  - 窗口布局
  - 用户交互（例如，鼠标/键盘操作）
- 应用程序接口 (API) (针对库)
  - 常量
  - 类型、类/方法
  - 函数
  - 命名空间
- 软件使用的所有数据的格式

## SRS 的优势

- 为客户和承包商之间的协议奠定基础
- 在开始设计之前彻底考虑所有需求，从而减少开发工作量
- 为成本和进度估算提供基础
- 为验证和确认提供基准
- 便于将软件产品转移到新用户或新机器上
- 作为增强的基础

## SRS 示例：排序程序

- 执行排序的单个程序
- 给定记录作为输入，程序对记录进行排序并按排序顺序输出记录
- 记录数据格式（用于输入和输出）：
  - 记录由单个换行符分隔
  - 每条记录由一个或多个字段组成，字段之间由一个或多个空白字符分隔
- 限制/约束：
  - 可以假设有足够的内存来缓冲所有记录
  - 软件必须在任何带有符合 C++11 标准的 C++ 编译器的平台上，无需修改源代码即可工作
- 从标准输入读取记录
- 排序后的记录写入标准输出
- 任何错误/警告消息写入标准错误
- 使用记录中的第 n 个字段作为键对记录进行排序
- 可以按升序或降序排序
- 排序键可以是数值或字符串

- 命令行界面：

```
sort [-r] [-k $n] [-n]
```

| 选项 | 描述 |
| :--- | :--- |
| -k $n | 使用记录中的第 n 个字段进行排序；如果未指定，n 默认为 1。 |
| -n | 将键视为实数（而非字符串）用于排序；如果未指定，键视为字符串。 |
| -r | 按降序（而非升序）排序；如果未指定，默认为升序。 |

- 给出说明预期用例的示例

## 软件设计描述 (SDD)

- 高层次设计：整个系统的概述，在某个抽象级别上识别其所有组件（即，整体软件架构）
- 详细设计（又称低层次设计）：系统及其组件的完整细节（例如，类型、函数、API、伪代码等）
- 描述软件的高层次和详细设计
- 关于软件提供的功能的一些背景
- 设计如何递归地结构化为组成部分及其作用
- 类型和接口（例如，类和公共成员）
- 用于表示待处理信息的数据结构
- 内部接口（以及 SRS 中未描述的外部接口）
- 实体之间的交互
- 算法

- 描述软件的整体结构
- 仔细考虑用于表示待处理信息的数据结构的选择，因为选择几乎总会有性能影响
- 指定软件内部使用的任何数据格式
- 为软件的关键部分提供伪代码
- 说明所做的任何可能具有限制性的假设





## SDD 的优势

- 鼓励更好的规划，迫使设计理念得到更仔细的考虑和组织
- 允许对设计进行更严格的审查
- 捕获重要的设计决策，例如特定设计选择的理由
- 让开发团队的新成员更容易熟悉软件
- 在整个项目中提供参考点
- 促进代码重用（因为文档完善的代码更有可能被重用）
- 促进更好的软件测试（因为某些类型的测试受益于对软件设计的理解）

- 表示排序键的类型的键别名（`std::string` 的别名）
- 用于比较 `Key` 对象的比较仿函数类
- Dataset 类表示所有记录的集合
- 指定所有类接口（即，公共成员）
- Dataset 类提供：
  - 通过从输入流读取所有记录来创建数据集的构造函数
  - 以排序顺序向输出流输出所有记录的函数
- Dataset 类使用 `std::multimap<Key, std::string, Compare>`
- 允许在 O(n log n) 时间内对 n 条记录进行排序 [n 次插入，每次需要 O(log n) 时间]
- 处理 n 条记录需要 O(n) 内存
- 仅使用 C++ 标准库

- 文档是 SRS 和 SDD 的组合，并附加了一些关于测试策略的信息
- 简要介绍软件要解决的问题
- 描述要开发的每个程序和库
- 识别将要使用的任何外部软件（例如，程序或库）的部分
- 描述每个程序的用户界面（例如，CLI、GUI）
- 完全指定所使用的所有数据格式
- 描述每个程序和库的总体结构
- 识别将要使用的所有关键数据结构和算法
- 为软件的关键部分提供伪代码
- 说明软件做出的任何可能具有限制性的假设
- 指示程序和库代码将如何进行测试
- 提供任何其他可能有帮助的信息（因为上述列表并不详尽）
- 提供足够的细节，让其他人了解软件将如何结构化以及如何实现和测试

## 参考文献

- IEEE Std. 1016-2009 — 信息技术 — 系统设计 — 软件设计描述的 IEEE 标准，2009 年 7 月。
- IEEE Std. 830-1998 — 软件需求规格说明的 IEEE 推荐做法，1998 年 10 月。

# 第 7 部分

### 调试工具

## 第 7.1 节

### 调试工具

- 遗憾的是，由于代码中的错误（即 bug），软件并不总是按预期工作
- 如何以时间高效的方式修复 bug？
- 源代码级调试器是必不可少的工具
- 单步执行：一次一行源代码地逐行执行代码
- 断点：在代码的特定点暂停执行
- 监视点：当变量的值发生变化时暂停执行
- 打印变量的值

- GNU 调试器 (GDB) 是强大的源代码级调试器
- 主页：http://www.gnu.org/software/gdb
- 在大多数平台上可用（例如，Unix、Microsoft Windows）
- Unix 系统上最流行的源代码级调试器
- 允许查看程序执行时内部发生的情况，或程序在崩溃时正在做什么
- 具有源代码级调试器的所有标准功能（例如，断点、监视点、单步执行）
- gdb 命令
- 命令行用法：

```
gdb [options] executable
```

### gdb 命令

- **帮助**
- 打印帮助信息。

- **退出**
- 退出调试器。

- **运行 [arglist]**
- 启动程序（如果指定了 arglist）。

- **打印 expr**
- 显示表达式 expr 的值。

- **bt**
- 显示堆栈回溯。

- **列表**
- 输出程序当前停止位置附近的源代码行。

- break function
  在函数 *函数* 处设置断点。

- watch expr
  为表达式 *表达式* 设置监视点。

- c
  继续运行程序（例如，在断点处停止后）。

- next
  执行下一行程序代码，跳过该行中的任何函数调用。

- step
  执行下一行程序代码，进入该行中的任何函数调用。

- 命令行调试器（如 GDB）的图形前端
- 具有一些花哨的图形数据显示功能
- 所有 gdb 命令在文本窗口中可用，但也可以使用图形界面输入命令
- 主页：http://www.gnu.org/software/ddd
- ddd 命令

- 可以检测许多内存管理和线程错误
- 可以详细分析程序性能
- 主页：http://www.valgrind.org
- valgrind 命令
- valkyrie 命令（Valgrind 中 Memcheck 和 Helgrind 工具的 GUI）

### 第 7.1.1 节

### 参考文献

- 1. P. Floyd. Valgrind part 1 — introduction. Overload, 108:14–15, Apr. 2012.
- 2. P. Floyd. Valgrind part 2 — basic memcheck. Overload, 109:24–28, June 2012.
- 3. P. Floyd. Valgrind part 3 — advanced memcheck. Overload, 110:4–7, Aug. 2012.
- 4. P. Floyd. Valgrind part 4 — cachegrind and callgrind. Overload, 111:4–7, Oct. 2012.
- 5. P. Floyd. Valgrind part 5 — massif. Overload, 112:20–24, Dec. 2012.

- Kostya Serebryany. Sanitize Your C++ Code, CppCon, 2014. https://youtu.be/V2_80g0e0Mc.

# 第 8 部分

### 构建工具

## 第 8.1 节

### 构建工具

- 构建工具是用于从源代码自动创建可执行程序、库和其他构件的程序。
- 构建工具通常还提供一些基本设施，用于测试和打包构建过程生成的构件。
- 构建软件需要仔细跟踪：
  - 需要构建哪些项目，以及
  - 这些项目之间的依赖关系。
- 依赖跟踪是必要的，以便：
  - 确定必须构建项目的顺序，以及
  - 在对代码进行更改时，尽量减少需要重新构建的项目数量。
- 对于非常小的项目，手动执行构建过程可能是可行的。
- 但是，对于较大的项目，构建过程过于复杂，无法手动管理，因此需要构建工具。

### 构建工具示例

- 构建工具的一些示例包括：
  - CMake（跨平台工具）
  - GNU 构建系统（也称为 Autotools）（用于 Unix）
  - Make（用于 Unix）
  - MSBuild（用于 Microsoft Windows 下的 Microsoft Visual Studio）
  - Xcodebuild（用于 Apple Xcode）

## 第 8.2 节

### Make

- `make` 命令
- 控制从程序源文件生成可执行文件和/或其他非源文件
- 自动化构建过程的极受欢迎的工具
- 在许多平台上可用（例如，Unix、Microsoft Windows、Mac OS X）；在 Unix 系统上广泛使用
- 非常灵活
- 可以处理由数百个源文件组成的多个程序的构建，或仅由一个源文件组成的单个程序的构建
- 可用于构建几乎任何东西（即，不一定是程序）
- 例如，本课程的所有材料都使用 LaTeX 进行排版（例如，课件、幻灯片、讲义、考试），并使用 make 实用程序将 LaTeX 源代码编译为 PDF 文档
- make 最流行的实现之一是 GNU Make
- GNU Make 网站：http://www.gnu.org/software/make

- 目标是可以构建的东西，通常（但不一定）是可执行文件或目标文件等文件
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
  -n 显示将要执行的命令，但不实际执行它们
  -f makefile 使用 makefile <makefile>





- 注释从井号字符（即，“#”）开始，并持续到行末；示例：
    # This comment continues until the end of the line.

- 支持变量

- 内置规则使用的一些重要变量：

| 名称 | 描述 |
| --- | --- |
| CXX | C++ 编译器命令 |
| CXXFLAGS | C++ 编译器选项 |
| LDFLAGS | 链接器选项 |

- 要为变量赋值，请使用等号；示例：
    CXX = g++

- 要替换变量的值，请使用美元符号后跟括号内的变量名；示例：
    $(CXX)

- makefile 指定构建目标的目标和规则

- makefile 中的每条规则都有以下形式：
    targets : prerequisites
    commands
    ...

- 上述缩进必须使用制表符，而不能使用空格

- targets：一个或多个目标的列表

- prerequisites：目标所依赖的文件（即，用于生成目标的文件）

- commands：从前提条件生成目标必须执行的操作

- 通常，每个目标都与同名文件关联（构建目标将创建此文件）

- 伪目标：与任何文件都不关联的目标

- 要将目标标识为伪目标，请将其作为名为“.PHONY”的特殊目标的前提条件；示例（将 all 指定为伪目标）：
    .PHONY : all

- 可在规则中使用的一些特殊内置变量：

| 名称 | 描述 |
| --- | --- |
| $@ | 目标 |
| $< | 第一个前提条件的名称 |
| $^ | 所有前提条件的名称，以空格分隔 |

```makefile
CXX = g++             # The C++ compiler command.
CXXFLAGS = -g -O      # The C++ compiler options.
LDFLAGS =             # The linker options (if any).

# The all target builds all of the programs handled by
# the makefile.
# This target has the dependency chain:
#     all -> hello -> hello.o -> hello.cpp
all: hello

# The clean target removes all of the executable files
# and object files produced by the build process.
clean:
    rm -f hello *.o

# The hello target builds the hello executable.
hello: hello.o
    $(CXX) $(CXXFLAGS) -o $@ $^ $(LDFLAGS)

# Indicate that the all and clean targets do not
# correspond to actual files.
.PHONY: all clean

# The following rule is effectively built into make and
# therefore need not be explicitly specified:
# hello.o: hello.cpp
#     $(CXX) $(CXXFLAGS) -c $<
```

- `all` 目标：构建 makefile 处理的所有程序（例如，hello）

- `clean` 目标：删除构建过程生成的所有可执行文件和目标文件（例如，hello, hello.o）

- 虽然 `all` 和 `clean` 对 make 没有特殊含义，但在所有 makefile 中提供这些特定名称的目标是非常常见的做法

- `hello` 目标：编译并链接 hello 程序

- `all` 目标的依赖链：
  - `all -> hello -> hello.o -> hello.cpp`

- `all` 和 `clean` 是伪目标的示例

## 第 8.3 节

## CMake

- CMake 是一组开源跨平台工具，旨在构建、测试和打包软件

- 使用简单的与平台和编译器无关的配置文件来控制软件构建过程（例如，编译和链接）

- 与原生构建环境配合使用

- 为所使用的任何构建环境生成适当的文件

- 支持 Unix Make、Apple Xcode 和 Microsoft Visual Studio 等原生构建环境

- 自动为源文件生成依赖信息

- 支持并行构建

- 由 Kitware 创建（http://www.kitware.com）

- 网站：https://cmake.org

- CMake 拥有庞大的用户群，并被许多开源和商业项目采用

- CMake 的一些用户包括：

- Blender (https://www.blender.org)
- Clang (http://clang.llvm.org)
- Computational Geometry Algorithms Library (CGAL) (http://www.cgal.org)
- JasPer Image Processing/Coding Tool Kit (http://www.ece.uvic.ca/~mdadams/jasper)
- K 桌面环境 (KDE) (https://www.kde.org)
- MySQL (https://www.mysql.com)
- Netflix (https://www.netflix.com)
- OpenCV (http://opencv.org)
- Qt (https://www.qt.io)
- Second Life (http://secondlife.com)

![](img/c86dde5803a22b036ed54d757bc4f205_1023_0.png)

- **CMake 构建文件**：CMake 用于描述软件项目构建过程的文件（即，`CMakeLists.txt` 及其引用的其他构建文件）

- **原生构建工具**：用于为所使用的特定软件开发环境构建代码的程序（例如，Unix 的 `make`、Microsoft Visual Studio 的 `MSBuild` 和 Apple Xcode 的 `xcodebuild`）

- **原生构建文件**：原生构建工具用于控制构建过程的文件（例如，Unix 的 makefile、Microsoft Visual Studio 的项目/解决方案文件以及 Apple Xcode 的项目文件）

- 构建过程包含两个步骤：
  1. 使用 CMake，以 CMake 构建文件作为输入，生成原生构建文件
  2. 调用原生构建工具，使用 CMake 生成的原生构建文件来构建代码

- 严格来说，CMake 本身不构建代码，而是生成可由原生构建工具用于构建代码的构建文件

## CMake 基础

- 源目录：要构建的代码的源代码树的顶级目录

- 二进制目录：构建过程生成的所有文件将放置其下的目录

- 源目录必须包含用于描述构建过程的 CMakeLists.txt 文件

- 缓存：CMake 存储用于配置构建过程的变量值的文件（即，二进制目录中的 CMakeCache.txt）

- 构建系统生成器：CMake 中生成原生构建文件的实体（即，针对特定原生构建工具的构建文件）

- CMake 提供了许多生成器（例如，针对 Unix Make、Apple Xcode 和 Microsoft Visual Studio 的生成器）

- 构建配置：要使用特定参数集执行的构建的描述（例如，优化版本或调试版本）

- 某些生成器支持使用单个构建进行多个配置

- 对于仅支持单个配置的生成器，需要指定要构建的配置

- 内源构建：当二进制目录选择为源代码树内部时（例如，与源目录相同）

- 外源构建：当二进制目录选择为源代码树外部时

- 使用外源构建时，构建过程不会以任何方式修改源目录的内容

- 相比之下，使用内源构建时，构建过程可以在源目录下生成许多新文件

- 外源构建相对于内源构建具有许多优势；特别是，外源构建：
  - 避免用构建过程生成的许多文件杂乱源代码树，这可能导致许多困难（例如，与版本控制系统交互不佳）
  - 便于轻松删除构建过程生成的所有文件，而不会意外删除源文件的风险
  - 允许从单个源代码树进行多个构建（例如，调试和发布构建）

- 出于上述原因，通常应避免内源构建

## cmake 命令

- 要为原生构建工具生成构建文件，请使用以下形式的命令：
  `cmake [options] [$source_directory]`

- 默认二进制目录为当前目录。

- 源目录 $source_dir 默认为当前目录（导致内源构建）。

- 一些选项包括：

| 选项 | 描述 |
| --- | --- |
| -D var=val | 将 CMake 变量 var 设置为值 val。 |
| -G gen | 将构建系统生成器设置为 gen。 |
| --version | 打印名称/版本横幅并退出。 |
| --help | 打印用法信息并退出。 |
| --debug-output | 启用调试输出。 |
| --trace | 启用跟踪输出。 |




- 一些受支持的生成器包括：

| 名称 | 描述 |
| --- | --- |
| Unix_Makefiles | 适用于 Unix Make 的 makefile |
| Xcode | 适用于 Apple Xcode 的项目文件 |
| Visual_Studio_12_2013 | 适用于 Microsoft Visual Studio 12 的项目文件 |

- makefile 生成器会生成一个顶级 makefile，包含标准目标（例如 all、clean 和 install）以及与项目中每个 CMake 目标对应的目标。

- cmake 使用的一些环境变量包括：

| 选项 | 描述 |
| --- | --- |
| CC | 用于编译 C 源文件的命令。 |
| CXX | 用于编译 C++ 源文件的命令。 |

- 虽然未记录（且 *不受官方支持*），但源目录和二进制目录都可以通过在命令行中使用选项“-Hsource_dir”和“-Bbinary_dir”来指定。（选项字母与其对应的参数之间不能有空格。）

- 要以平台无关的方式调用二进制目录 $binary_directory 中构建文件的原生构建工具，请使用以下形式的命令：

```
cmake --build $binary_directory [$options]
```

- 一些选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `--target target` | 构建目标 *target* 而不是默认目标。 |
| `--config config` | 对于多配置生成器，选择构建配置 *config*。对于单配置生成器，此选项将被忽略。 |
| `--clean-first` | 首先构建“clean”目标。 |
| `--` | 将其余选项传递给原生构建工具。 |

## Hello World 示例

- 源目录 $SOURCE_DIR 包含两个文件：
  - CMakeLists.txt 和 hello.cpp
- 使用二进制目录 $BINARY_DIR 构建的命令：
  - cd $BINARY_DIR
  - cmake $SOURCE_DIR
  - cmake --build .

$SOURCE_DIR/hello.cpp

```
#include <iostream>
int main() {std::cout << "Hello, World!\n";}
```

$SOURCE_DIR/CMakeLists.txt

```
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

# Specify project and identify languages used.
project(hello LANGUAGES CXX)

# Add program target called hello.
add_executable(hello hello.cpp)
```

### 第 8.3.1 节

### CMakeLists 文件

- project：使用 CMake 构建的源代码集合
- target：由构建过程构建的内容，例如可执行文件或库
- target 通常与一个或多个源文件相关联
- target 具有众多属性（例如编译器标志和链接器标志）
- target 名称不能包含空白字符
- 默认情况下，支持以下构建配置：

| 名称 | 描述 |
|---|---|
| Debug | 启用基本调试代码/信息 |
| Release | 启用基本优化 |
| RelWithDebInfo | 启用调试代码/信息的优化构建 |
| MinSizeRel | 最小（但不一定最快）的代码 |

- 注释以井号字符（即“#”）开头，并持续到行尾
- 文件由命令序列组成
- 命令由以下内容组成（按顺序）：
  - 命令名
  - 左括号
  - 由空白分隔的参数
  - 右括号
- 命令示例：

```
cmake_minimum_required(VERSION 3.1)
```

- 命令名不区分大小写
- 双引号内的任何内容都视为单个参数；例如：

```
message("Hello World")
```

- 反斜杠字符可用于转义双引号等字符；例如：

```
message("\${X} is not a variable expansion")
```

## 变量

- 变量名是由一个或多个字母、数字和下划线字符组成的序列，且不能以数字开头（例如 MATH_LIBRARY、i）
- 变量名区分大小写
- 变量的值可以视为字符串或字符串列表
- 变量 X 的值通过 ${X} 访问
- 布尔测试不区分大小写
- 以下全部视为 false：OFF、0、NO、FALSE、NOTFOUND、*-NOTFOUND、IGNORE
- 变量可以是内部变量或缓存变量
- 缓存变量在多次 cmake 调用之间持续存在，而内部变量则不持续
- 内部变量优先于缓存变量

## 模块

- 模块是包含可重用 CMakeLists 代码片段的文件
- 通常使用“.cmake”文件名扩展名
- 大多数模块可分为以下类别之一：
  - 查找
  - 系统内省
  - 实用工具
- 查找模块：
  - 确定头文件和库等软件元素的位置
  - 模块名通常以前缀“Find”开头
  - 示例：FindBoost 和 FindOpenGL
- 系统内省模块：
  - 提供有关目标系统或编译器的信息（例如各种类型的大小、头文件的可用性、编译器版本）
  - 模块名通常以前缀“Test”或“Check”开头
  - 示例：CheckCXXSourceCompiles 和 CheckIncludeFile
- 实用工具模块：
  - 提供附加函数/宏以方便使用
  - 示例：ExternalProject

- 模块可通过 `include` 命令访问
- 查找模块通常通过 `find_package` 命令访问（而不是直接使用 `include` 命令）

## 常用变量

- 源目录和二进制目录：
  - `CMAKE_BINARY_DIR`。当前 CMake 构建树顶级目录的完整路径。对于原位构建，这与 `CMAKE_SOURCE_DIR` 相同。
  - `CMAKE_SOURCE_DIR`。当前 CMake 源树顶级目录的完整路径。对于原位构建，这与 `CMAKE_BINARY_DIR` 相同。
  - `CMAKE_CURRENT_SOURCE_DIR`。cmake 当前正在处理的源目录的完整路径。
  - `CMAKE_CURRENT_BINARY_DIR`。cmake 当前正在处理的二进制目录的完整路径。
- 构建类型：
  - `CMAKE_BUILD_TYPE`。对于单配置生成器，指定构建类型（例如 Release、Debug、RelWithDebInfo、MinSizeRel）。对于多配置生成器，未使用。
  - `BUILD_SHARED_LIBS`。指定创建的所有库是否应默认为共享库（而不是静态库）。
  - `BUILD_TESTING`。指定是否启用测试（当使用 CTest 模块时）。
- C++ 编译器：
  - CMAKE_CXX_COMPILER_ID。正在使用的 C++ 编译器（例如 Clang、GNU、Intel、MSVC）。
  - CMAKE_CXX_STANDARD。用于初始化所有目标上的 CXX_STANDARD 属性，以选择 C++ 标准版本（例如 98、11 和 14）。
  - CMAKE_CXX_STANDARD_REQUIRED。用于初始化所有目标的 CXX_STANDARD_REQUIRED 属性。该属性决定是否需要指定的 C++ 标准版本。
  - CMAKE_CXX_COMPILER。用于 C++ 源代码的编译器命令。
  - CMAKE_CXX_FLAGS。编译 C++ 源代码的编译器标志。
  - CMAKE_CXX_FLAGS_DEBUG。用于调试构建的 C++ 源代码编译器标志。
  - CMAKE_CXX_FLAGS_RELEASE。用于发布构建的 C++ 源代码编译器标志。
  - CMAKE_CXX_FLAGS_RELWITHDEBINFO。用于带调试标志的发布构建的 C++ 源代码编译器标志。
  - CMAKE_CXX_FLAGS_MINSIZEREL。用于最小代码大小发布构建的 C++ 源代码编译器标志。

### 链接器：

- CMAKE_EXE_LINKER_FLAGS。用于创建可执行文件的链接器标志。该变量还具有特定于配置的变体，例如 CMAKE_EXE_LINKER_FLAGS_RELEASE。
- CMAKE_SHARED_LINKER_FLAGS。用于创建共享库的链接器标志。该变量还具有特定于配置的变体，例如 CMAKE_SHARED_LINKER_FLAGS_RELEASE。
- CMAKE_STATIC_LINKER_FLAGS。用于创建静态库的链接器标志。该变量还具有特定于配置的变体，例如 CMAKE_STATIC_LINKER_FLAGS_RELEASE。

### 目标操作系统：

- CMAKE_SYSTEM_NAME。目标系统的操作系统名称（例如 Linux、Windows、Darwin）。
- UNIX。指定目标系统的操作系统是否为 UNIX（或类 UNIX）。
- APPLE。指定目标系统的操作系统是否为 Mac OS X。
- WIN32。指定目标系统的操作系统是否为 Microsoft Windows（32 位或 64 位）。




## Makefile 构建：

- `CMAKE_VERBOSE_MAKEFILE`。启用 Makefile 构建的详细输出。
- `CMAKE_RULE_MESSAGES`。指定每个 makefile 规则是否应报告进度消息。

## 其他：

- `CMAKE_MODULE_PATH`。搜索 CMake 模块的目录列表。（此内容由 `include` 和 `find_package` 等命令使用。）
- `CMAKE_PREFIX_PATH`。指定 `find_package`、`find_program`、`find_library` 和 `find_file` 命令将搜索的安装前缀目录列表。
- `CMAKE_PROJECT_NAME`。当前项目的名称。
- `CMAKE_CURRENT_LIST_DIR`。当前正在处理的列表文件所在的目录。（`CMAKE_CURRENT_SOURCE_DIR` 和 `CMAKE_CURRENT_LIST_DIR` 的值可能不同，例如，当包含当前源目录之外的列表文件时。）

## 初始化：

- cmake_minimum_required。设置项目所需的 CMake 最低版本。
- cmake_policy。管理 CMake 策略设置。（此内容用于在 CMake 中选择旧行为和新行为。）
- project。为整个项目设置名称、版本并启用语言。（如果未指定语言，则默认为 C 和 C++。）
- option。提供用户可以（可选）选择的选项。

## 添加目标：

- add_executable。添加程序目标。
- add_library。添加库目标。
- add_test。添加测试目标。（此内容与 CTest 模块配合使用。）
- add_custom_target。添加一个没有输出文件且始终过期的目标。
- add_custom_command。向生成的构建系统添加自定义构建规则。
- 为特定目标设置属性：
  - target_compile_definitions。向目标添加编译定义。
  - target_compile_options。向目标添加编译选项。
  - target_include_directories。向目标添加包含目录。
  - target_link_libraries。向用于链接目标的库列表添加库。（可针对同一目标多次使用。）
  - set_target_properties。为目标设置属性。（某些属性包括：OUTPUT_NAME、SOVERSION 和 VERSION。）

## 为所有目标设置属性：

- add_compile_options。向当前目录及以下目录中的源文件编译添加选项。（此命令应在 add_executable 或 add_library 命令之前。）
- add_definitions。向当前目录及以下目录中的源文件编译添加 -D 定义标志。
- include_directories。向用于编译程序的包含目录列表添加目录。
- link_libraries。向用于链接程序的库列表添加库。（每次调用此命令时，都会追加到列表中。）
- link_directories。指定链接器查找库的目录。

## 处理其他文件或目录：

- add_subdirectory。向构建添加子目录。
- include。从文件或模块加载并运行 CMake 代码。

## 查询外部包和程序：

- `find_package`。加载外部软件包的设置（例如，Doxygen、Threads、Boost、OpenGL、GLEW、GLUT、CGAL、PkgConfig）。
- `find_library`。查找外部库。
- `find_program`。查找外部程序。

## 赋值、控制流、函数和宏：

- `set`。将 CMake、缓存或环境变量设置为给定值。
- `if`、`elseif`、`else` 和 `endif`。有条件地执行一组命令。
- `foreach` 和 `endforeach`。对列表中的每个值计算一组命令。
- `while` 和 `endwhile`。在条件为真时计算一组命令。
- `function` 和 `endfunction`。记录一个函数以便稍后作为命令调用。
- `macro` 和 `endmacro`。记录一个宏以便稍后作为命令调用。
- 字符串和列表处理：
  - list。对列表执行操作。
  - string。对字符串执行操作。
- 其他：
  - message。向用户显示消息。
  - configure_file。将文件复制到另一个位置并修改其内容。
  - install。指定在安装时运行的规则（例如，安装程序、库和头文件的规则）。
  - math。计算数学表达式。
  - file。操作文件。
  - enable_language。启用一种语言。

## 常用模块：

- CheckIncludeFiles 模块，提供：
  - check_include_files。检查指定文件是否可以包含。
- CheckCXXSourceCompiles 模块，提供：
  - check_cxx_source_compiles。检查指定的 C++ 源代码是否编译并链接以生成可执行文件。
- CheckFunctionExists 模块，提供：
  - check_function_exists。检查系统上的库是否提供了指定的 C 函数。
- CTest 模块：
  - 使用 CTest/CDash 配置项目以进行测试。
- CPack 模块：
  - 配置项目以使用 CPack 构建二进制和源代码包安装程序。
- PkgConfig 模块，要求 pkg-config 工具可用，并提供：
  - pkg_search_module。通过 pkg-config 查找包。
- ExternalProject 模块，提供：
  - `externalproject_add`。创建自定义目标以构建外部树中的项目。
- GNUInstallDirs 模块：
  - 定义 GNU 标准安装目录（例如，`CMAKE_INSTALL_INCLUDEDIR`、`CMAKE_INSTALL_LIBDIR` 和 `CMAKE_INSTALL_MANDIR`）。
- GenerateExportHeader 模块，提供：
  - `generate_export_header`。生成包含用于共享库的导出宏的头文件。
- CMakePackageConfigHelpers 模块，提供：
  - `configure_package_config_file`。为安装项目或库创建包配置文件。（此内容应替代 `configure_file`。）
  - `write_basic_package_version_file`。写入包版本文件。
- Boost
  - https://cmake.org/cmake/help/v3.7/module/FindBoost.html
  - Boost_FOUND, Boost_INCLUDE_DIRS, Boost_LIBRARY_DIRS, Boost_LIBRARIES
- CGAL (计算几何算法库)
  - CGAL_INCLUDE_DIRS, CGAL_LIBRARY, GMP_LIBRARIES
- Doxygen
  - https://cmake.org/cmake/help/v3.7/module/FindDoxygen.html
  - DOXYGEN_FOUND, DOXYGEN_EXECUTABLE
- GLEW (OpenGL 扩展管理库)
  - https://cmake.org/cmake/help/v3.7/module/FindGLEW.html
  - GLEW_FOUND, GLEW_INCLUDE_DIRS, GLEW_LIBRARIES
- GLFW (OpenGL 辅助库) [pkg-config 模块]
  - GLFW_FOUND, GLFW_INCLUDE_DIRS, GLFW_LIBRARIES

## 查找和 Pkg-Config 模块（续 1）：

- GLUT (OpenGL 实用工具包)
  - https://cmake.org/cmake/help/v3.7/module/FindGLUT.html
  - GLUT_FOUND, GLUT_INCLUDE_DIR, GLUT_LIBRARIES
- OpenGL (开放图形库)
  - https://cmake.org/cmake/help/v3.7/module/FindOpenGL.html
  - OPENGL_FOUND, OPENGL_INCLUDE_DIR, OPENGL_LIBRARIES
- SPL (信号/几何处理库)
  - SPL_FOUND, SPL_INCLUDE_DIRS, SPL_LIBRARY_DIRS, SPL_LIBRARIES
- Threads
  - https://cmake.org/cmake/help/v3.7/module/FindThreads.html
  - CMAKE_THREAD_LIBS_INIT

### 第 8.3.2 节

## 示例

## hello.cpp

```cpp
#include <iostream>
int main() {std::cout << "Hello, World!\n";}
```

## CMakeLists.txt

```cmake
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

# Specify project and identify languages used.
project(hello LANGUAGES CXX)

# Print message indicating detected OS.
if (UNIX)
    set(platform "Unix")
elseif (WIN32)
    set(platform "Microsoft Windows")
else ()
    set(platform "Unknown")
endif ()
message("OS is ${platform}")

# Add program target called hello.
add_executable(hello hello.cpp)
```

## hello.cpp

```cpp
#include <iostream>
int main() {std::cout << "Hello, World!\n";}
```

## test_wrapper.in (已设置执行权限)

```sh
#! /bin/sh
# Initialize the environment for the command being invoked.
export CMAKE_SOURCE_DIR="@CMAKE_SOURCE_DIR@"
export CMAKE_BINARY_DIR="@CMAKE_BINARY_DIR@"
"$@"
```

## run_test

```sh
#! /bin/sh
# Test if the hello program produces the desired output.
($CMAKE_BINARY_DIR/hello | grep "^Hello, World!$") || \
exit 1
```


## CMakeLists.txt

```
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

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

## main.cpp

```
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

```
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
project(boost_example LANGUAGES CXX C)
# Find the required libraries (i.e., POSIX threads and
# Boost).
set(Boost_USE_MULTITHREADED ON)
find_package(Threads REQUIRED)
find_package(Boost 1.54.0 REQUIRED COMPONENTS log)
# Set the includes, defines, and libraries.
include_directories(${Boost_INCLUDE_DIRS})
add_definitions("-DBOOST_LOG_DYN_LINK")
link_libraries(${Boost_LIBRARIES} ${CMAKE_THREAD_LIBS_INIT})
# Define program target.
add_executable(my_app main.cpp)
```

注意：为所有程序指定包含目录、宏定义和库。

```
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
project(boost_example LANGUAGES CXX C)

# Find the required libraries (i.e., POSIX threads and
# Boost).
set(Boost_USE_MULTITHREADED ON)
find_package(Threads REQUIRED)
find_package(Boost 1.54.0 REQUIRED COMPONENTS log)

# Define program target.
add_executable(my_app main.cpp)

# Set the includes, defines, and libraries for the
# my_app target.
target_include_directories(my_app PUBLIC
  ${Boost_INCLUDE_DIRS})
target_compile_definitions(my_app PUBLIC
  "-DBOOST_LOG_DYN_LINK")
target_link_libraries(my_app ${Boost_LIBRARIES})
target_link_libraries(my_app ${CMAKE_THREAD_LIBS_INIT})
```

注意：为特定程序指定包含目录、宏定义和库。

## trivial.cpp

```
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
    while (!glfwWindowShouldClose(window)) {
        glfwWaitEvents();
    }
    glfwTerminate();
    return EXIT_SUCCESS;
}
```

## CMakeLists.txt

```
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
project(opengl_example LANGUAGES CXX C)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)

# Find the required libraries (i.e., OpenGL, GLEW, and
# GLFW).
find_package(OpenGL REQUIRED)
find_package(GLEW REQUIRED)
find_package(PkgConfig REQUIRED)
pkg_search_module(GLFW REQUIRED glfw3)

# Set include directories and libraries.
include_directories(${GLFW_INCLUDE_DIRS}
${GLEW_INCLUDE_DIRS} ${OPENGL_INCLUDE_DIR})
link_libraries(${GLFW_LIBRARIES} ${GLEW_LIBRARIES}
${OPENGL_LIBRARIES})

# Define program target.
add_executable(trivial trivial.cpp)
```

## trivial.cpp

```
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

```
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
project(opengl_example LANGUAGES CXX C)

# Find the required libraries (i.e., OpenGL and GLUT).
find_package(OpenGL REQUIRED)
find_package(GLUT REQUIRED)

# Hack needed for some systems.
if (NOT GLUT_Xmu_LIBRARY OR NOT GLUT_Xmu_LIBRARY)
    if (NOT GLUT_Xmu_LIBRARY)
        set(GLUT_Xmu_LIBRARY "")
    endif()
    if (NOT GLUT_Xmu_LIBRARY)
        set(GLUT_Xmu_LIBRARY "")
    endif()
    set(GLUT_LIBRARIES "${GLUT_glut_LIBRARY}")
endif()

# Set include directories and libraries.
include_directories(${GLUT_INCLUDE_DIR}
${OPENGL_INCLUDE_DIR})
link_libraries(${GLUT_LIBRARIES} ${OPENGL_LIBRARIES})

# Define program target.
add_executable(trivial trivial.cpp)
```

## orient_test.cpp

```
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
  using Point = CGAL::Point_2<CGAL::Filtered_kernel <
    CGAL::Cartesian<double>>>;
  Point a, b, q;
  while (std::cin >> a >> b >> q) {
    auto orient = CGAL::orientation(a, b, q);
    std::cout << toString(orient) << '\n';
  }
}
```

## CMakeLists.txt

```
# Specify minimum required version of CMake.
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

# Specify project and enable the C++ language.
project(cgal_demo LANGUAGES CXX)

# Find the required CGAL package.
find_package(CGAL REQUIRED)

# Specify directories for header files.
include_directories(${CGAL_INCLUDE_DIRS})

# Specify libraries for linking.
link_libraries(${CGAL_LIBRARY} ${GMP_LIBRARIES})

# Add a program target called orient_test.
add_executable(orient_test orient_test.cpp)
```

- 希望能够构建和安装 HG2G 库以及使用该库的应用程序
- 项目包含：
  - 一个名为 hg2g 的库目标
  - 一个名为 answer 的可执行文件目标
  - 一个名为 HG2G_ZAPHOD 的选项（接受布尔值）
- 项目中的文件：
  - CMakeLists.txt
  - app/CMakeLists.txt
  - app/answer.cpp
  - hg2g/CMakeLists.txt
  - hg2g/answer.cpp
  - hg2g/question.cpp
  - hg2g/include/hg2g/answer.hpp
  - hg2g/include/hg2g/config.hpp.in

## hg2g/include/hg2g/config.hpp.in

```
#ifndef HG2G_CONFIG_H
#define HG2G_CONFIG_H
#define HG2G_VERSION "@HG2G_VERSION@"
#cmakedefine HG2G_ZAPHOD
#endif
```

## hg2g/include/hg2g/answer.hpp

```
#include <string>
namespace hg2g {
std::string answer_to_ultimate_question ();
std::string ultimate_question ();
}
```

## hg2g/answer.cpp

```
#include "hg2g/answer.hpp"
namespace hg2g {
std::string answer_to_ultimate_question () {return "42";}
}
```

## hg2g/question.cpp

```
#include "hg2g/answer.hpp"
namespace hg2g {
std::string ultimate_question () {throw 42;}
}
```

## app/answer.cpp

```
#include <iostream>
#include <hg2g/config.hpp>
#include <hg2g/answer.hpp>

int main() {
#ifdef HG2G_ZAPHOD
    std::cout << "HG2G_ZAPHOD is defined\n";
#endif
    std::cout << "According to version " << HG2G_VERSION <<
        " of the HG2G library:\n";
    std::cout <<
        "The answer to the ultimate question is " <<
        hg2g::answer_to_ultimate_question() << ".\n";
}
```

## CMakeLists.txt

```
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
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

## app/CMakeLists.txt

```
# Add a program target called answer.
add_executable(answer answer.cpp)
# Link the program against hg2g library.
target_link_libraries(answer hg2g)
# Install the program in bin directory.
install(TARGETS answer DESTINATION bin)





### hg2g/CMakeLists.txt

```cmake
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

hello、hg2g 和 example 100 是包含 CMake 项目的子目录

### CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)
# Specify the project and do not enable any languages.
project(examples NONE)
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

### main.tex

```latex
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

```bibtex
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

```cmake
cmake_minimum_required(VERSION 3.1 FATAL_ERROR)

# Specify the project name and indicate that no languages
# should be enabled.
project(my_doc NONE)

# Add the cmake_modules directory to the module
# search path.
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH}
    ${CMAKE_SOURCE_DIR}/cmake_modules)

# Include the UseLATEX module.
include(UseLATEX)

# Specify the properties of the LaTeX document
# such as its constituent source files
# (e.g., LaTeX, BibTeX, images, figures, etc.)
add_latex_document(main.tex
    IMAGES cpp.png BIBFILES bib.bib)
```

### cmake_modules/UseLATEX.cmake

此文件取自 https://cmake.org/Wiki/images/8/80/UseLATEX.cmake。

### 第 8.3.3 节

### 参考文献

- 1. Ken Martin 和 Bill Hoffman，《掌握 CMake——跨平台构建系统——CMake 3.1》，Kitware，2015 年。ISBN 978-1-930934-31-3。
- 2. CMake 教程（摘自图书“掌握 CMake”），https://cmake.org/cmake-tutorial。
- 3. CMake 常见问题解答，https://cmake.org/Wiki/CMake_FAQ。
- 4. CMake Wiki，https://cmake.org/Wiki/CMake。
- 5. Kenneth Moreland，“UseLATEX.cmake：轻松构建 LATEX 文档”，版本 2.4.0。可在线查阅 https://cmake.org/Wiki/images/d/d7/UseLATEX.pdf。
- 6. CMakeUserUseLATEX https://cmake.org/Wiki/CMakeUserUseLATEX
- 7. UseLATEX GitHub 站点 https://github.com/kmorel/UseLATEX

- Bill Hoffman，Google 技术演讲——使用 CMake 构建科学，2015 年 10 月 8 日。可在线查阅 https://youtu.be/TqjtN8NGt14。
- CMake 的非常基础的介绍。

# 第 9 部分

### 版本控制系统

## 第 9.1 节

### 版本控制系统

- 版本控制（也称为修订控制）是对程序、文档及其他信息集合的更改进行管理。

- 在实践中，同一软件的多个版本通常会在任一时刻同时存在。

- 为了定位和修复 bug，能够访问软件的不同版本至关重要，因为只有特定版本的软件可能包含该 bug。

- 在并行开发多个软件版本时，有必要能够跟踪哪些信息属于哪个版本。

- 让开发人员手动维护版本信息是不切实际的，因为这非常容易出错。

- 因此，使用版本控制系统（VCS）以系统化的方式管理更改。

- VCS 的一些示例包括：源代码控制系统（SCCS）、修订控制系统（RCS）、并发版本系统（CVS）、Subversion、Mercurial 和 Git。

### 集中式版本控制

![](img/c86dde5803a22b036ed54d757bc4f205_1076_0.png)

- 仓库仅位于服务器上
- 用户没有自己的仓库本地副本
- 示例：CVS 和 Subversion

![](img/c86dde5803a22b036ed54d757bc4f205_1077_0.png)

- 每个用户都有自己的仓库本地副本
- 示例：Git 和 Mercurial

### 分布式版本控制的优缺点

- 分布式（相对于集中式）版本控制的优点：
  - 大多数操作（即不与其他仓库同步的操作）都是本地的且极快
  - 除与其他仓库同步的操作外，所有操作都可以在没有网络连接的情况下执行
  - 更健壮（例如，由于信息在多个仓库之间复制，数据丢失的可能性较小，对网络/服务器连接的依赖较少）
  - 提交新的变更集可以在本地完成，无需其他人看到
  - 在向所有人展示更改之前，更容易先与仅一两个人共享更改

- 分布式（相对于集中式）版本控制的缺点：
  - 由于仓库存储在本地，需要更多的本地磁盘空间
  - 如果仓库变得很大，下载它可能需要相当长的时间

## 第 9.2 节

### Git

- Git 是开源的分布式（即去中心化）版本控制系统
- 由 Linus Torvalds 创建
- 开发始于 2005 年，首个版本同年晚些时候发布
- 旨在以速度和效率支持从非常小到非常大的各种规模项目
- 可以高效处理非常多数量的文件
- 可以高效处理大量并行分支
- 文件的修订历史建模为有向无环图（DAG）
- 官方网站：https://git-scm.com

### Git 用户

- Git 拥有庞大的用户群，并在工业界广泛使用

- 一些使用 Git 的组织包括：
  - Apple (https://github.com/apple)
  - eBay (https://github.com/eBay)
  - Facebook (https://github.com/facebook)
  - Google (https://github.com/google)
  - Intel (https://github.com/intel)
  - Microsoft (https://github.com/Microsoft)
  - NVIDIA (https://github.com/NVIDIA)
  - Twitter (https://github.com/twitter)

- 一些使用 Git 的项目包括：
  - Linux 内核 (https://github.com/torvalds/linux)
  - Android (https://android-review.googlesource.com)
  - Qt (http://code.qt.io)
  - Gnome (https://git.gnome.org)
  - Eclipse (https://git.eclipse.org)
  - KDE (https://github.com/KDE)
  - FreeDesktop (https://cgit.freedesktop.org)

- 修订历史可以视为有向无环图（DAG）。
- 图中的每个节点对应受版本控制的目录树的一个快照。
- 每条边指向紧邻的前一个快照。
- DAG 示例：

![](img/c86dde5803a22b036ed54d757bc4f205_1082_0.png)

C1 基于从 C0 更改的内容；
C2 基于从 C1 更改的内容；
C6 基于从 C4 和 C5 *合并* 的内容；
...


- 单（master）分支：
  ![](img/c86dde5803a22b036ed54d757bc4f205_1083_0.png)

- master、development 和 topic 分支：
  ![](img/c86dde5803a22b036ed54d757bc4f205_1083_1.png)

- master 分支：用于发布（高度稳定，经过充分测试）
- development 分支：用于开发工作（可能不稳定）
- topic 分支：用于高度实验性的工作

![](img/c86dde5803a22b036ed54d757bc4f205_1084_0.png)

- 三种不同类型的数据：
  - 工作树：包含用户正在处理的文件的目录层次结构
  - 索引（也称为暂存区）：暂时标记为待提交的更改存储的位置
  - 仓库：用于存储所有数据版本及其相关元数据的数据库

- 对数据的三种基本本地操作：
  - 检出：从仓库中将特定版本的数据填充到工作树
  - 暂存：将工作树中的更改应用到索引
  - 提交：将索引中的更改应用到仓库

## 本地和远程图片

获取/拉取
本地仓库
远程仓库
推送

- 克隆：创建远程仓库的副本作为本地仓库

- 在仓库之间传播更改的三种基本操作：
  - 推送：将更改从本地仓库传播到远程仓库
  - 获取：将更改从远程仓库传播到本地仓库，而不合并更改
  - 拉取：将更改从远程仓库传播到本地仓库并合并更改

- HEAD 名称是对仓库中当前使用的分支的引用。
- 通常（即，除了分离 HEAD 的情况外），HEAD 指向当前分支。
- 考虑一个只有一个 master 分支和三个提交 C1、C2 和 C3（其中 C3 是最新的）的仓库，当前分支为 master。这将显示为如下形式：

![](img/c86dde5803a22b036ed54d757bc4f205_1086_0.png)

- 考虑一个远程仓库，其提交历史如下所示，只有一个分支 `master`。

![](img/c86dde5803a22b036ed54d757bc4f205_1087_0.png)

- 克隆上述仓库将产生一个新的本地仓库，其提交历史如下所示，带有（本地）分支 `master` 和远程跟踪分支 `origin/master`。

![](img/c86dde5803a22b036ed54d757bc4f205_1087_1.png)

- 从远程仓库获取的分支称为远程跟踪分支。
- 远程跟踪分支是对远程仓库中提交的引用，用于推送和获取/拉取等操作。

考虑带有单个分支 `master` 的以下远程仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1088_0.png)

克隆远程仓库将产生一个与远程仓库相同但添加了远程跟踪分支 `origin/master` 的新本地仓库，如下所示：

![](img/c86dde5803a22b036ed54d757bc4f205_1088_1.png)

向本地仓库的 `master` 分支提交更改 $A_1$ 将以如下方式转换本地仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1089_0.png)

向本地仓库的 `master` 分支提交更改 $A_2$ 将以如下方式转换本地仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1089_1.png)

- 6. 另一名用户向远程仓库提交更改 $B_1$ 和 $B_2$ 将以如下方式转换远程仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1090_0.png)

- 6. 从远程仓库获取（到本地仓库）将以如下方式转换本地仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1090_1.png)

- 7 将 `origin/master` 分支合并到 `master` 分支（在本地仓库中）将以如下方式转换本地仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1091_0.png)

- 8 推送（从本地仓库）到远程仓库将分别以如下方式转换远程仓库和本地仓库：

![](img/c86dde5803a22b036ed54d757bc4f205_1091_1.png)

```
1   TOP_DIR=`pwd`
2   cd $TOP_DIR
3   mkdir remote
4   cd remote
5   git init
6   printf "apple\n" >> fruits.txt
7   git add fruits.txt
8   git commit -m "Added file fruits.txt" # Commit C1
9   printf "banana\n" >> fruits.txt
10  git add fruits.txt
11  git commit -m "Added banana to fruits.txt" # Commit C2
12  git init --bare .git
13  mv .git $TOP_DIR/remote.git
14  cd $TOP_DIR
15  rm -rf remote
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

- Git 采用三个级别的配置设置，按优先级从高到低依次如下：
  1. 本地（即，每个仓库）
  2. 全局（即，每个用户）
  3. 系统（即，系统范围）

- 配置系统设置可能需要管理员权限。
- 在 Linux 系统上，全局设置通常存储在文件 `$HOME/.gitconfig` 中。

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

- **检查哪些更改已暂存，然后将这些更改提交到本地仓库：**
  ```
  git status
  git commit
  ```

- **将更改从本地仓库推送到远程仓库：**
  ```
  git push
  ```

- **根据需要，从远程仓库检索更改并本地合并（例如，如果推送因过期而失败）：**
  ```
  git pull
  ```

### 第 9.2.1 节

## 基本命令

- 要查询 Git 软件的版本，请键入：
  `git --version`

- 截至 2016-08-12，Git 的最新版本为 2.9.3。

- 要获取 `git` 命令的一般帮助，请使用形式如下的命令：
  `git help [options]`

- 要获取 `git` 命令或指南 `$item` 的详细信息，请使用形式如下的命令：
  `git help [options] $item`

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -a | 列出所有可用帮助的命令 |
| -g | 列出所有可用的帮助指南 |
| -w | 使用网络浏览器以 HTML 格式显示 |
| -m | 以 man（即手册页）格式显示 |

- 要获取 `commit` 命令的详细帮助，并以 HTML 格式在网络浏览器中显示信息，请键入：
  `git help -w commit`

- 要列出所有可用的帮助指南，请键入：
  `git help -g`

## 配置 Git

- 要将变量 $name 设置为值 $value，请使用形式如下的命令：

```
git config [options] $name $value
```

- 要取消设置变量 $name，请使用形式如下的命令：

```
git config [options] --unset $name
```

- 要列出所有当前变量设置，请使用形式如下的命令：

```
git config [options] -l
```

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| --system | 仅考虑系统范围设置 |
| --global | 仅考虑全局（即每用户）设置 |
| --local | 仅考虑本地（即每仓库）设置 |




| 变量 | 描述 |
| --- | --- |
| `core.askPass` | 用于输入用户名和密码凭据的程序 |
| `core.editor` | 用于编辑的程序 |
| `core.pager` | 用于分页输出的程序 |
| `credential.helper` | 当需要用户名或密码凭据时要调用的外部程序 |
| `user.name` | 用户的全名 |
| `user.email` | 用户的电子邮件地址 |
| `web.browser` | 用于浏览网页的程序 |

## 配置用户信息

要全局设置用户名为“John Doe”，请键入：
`git config --global user.name "John Doe"`

要全局设置电子邮件地址为“jdoe@gmail.com”，请键入：
`git config --global user.email jdoe@gmail.com`

要列出所有系统、全局和局部变量，请键入：
`git config -l`

要仅列出全局变量，请键入：
`git config --global -l`

要仅列出当前仓库的局部（即每个仓库）变量，请键入：
`git config --local -l`

## 配置用户凭据相关信息

- 要启用用户凭据的全局缓存 1 小时（即 3600 秒），请键入：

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

- 要创建空仓库，请使用形式如下的命令：
  `git init [$directory]`

- 如果未指定 `$directory`，则默认为当前目录。

- 仓库在目录 `$directory` 中创建。

- 如果 `$directory` 已经包含一个仓库，则该仓库将被重新初始化（以非破坏性方式）。

- Git 用于在内部维护仓库状态的所有信息都存储在工作树顶级目录中名为 `.git` 的目录中。

- 要在目录 `hello`（当前不存在）中创建新仓库，请键入：
  `git init hello`

要克隆仓库 `$repository`，请使用形式如下的命令：
`git clone [options] $repository [$directory]`

如果未指定 `$directory`，则默认为从 `$repository` 派生的值。

克隆的仓库放置在目录 `$directory` 中。

仓库指定符 `$repository` 可以是 URL（用于通过网络服务器访问的仓库）或目录（用于通过本地文件系统访问的仓库）。

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| `-b $branch` | 克隆后，检出分支 `$branch` |

要将与 URL `https://github.com/uvic-aurora/hello-world.git` 关联的仓库克隆到目录 `hello-world`，请键入：
`git clone \
https://github.com/uvic-aurora/hello-world.git \
hello-world`

- 要将文件/目录 `$path`... 添加到索引中（即，标记为稍后提交），请使用形式如下的命令：
  `git add $path...`

- 运行 `git add` 命令时 `$path`... 的内容会被暂存；对这些内容的后续更改不会自动暂存。

- 当暂存目录时，其下包含的所有目录和文件都会被暂存（即，暂存是递归的）。

- 要防止目录中的某些文件/目录被暂存，可以将其列在该目录中的 `.gitignore` 文件中。

- 要将文件 `README` 和 `LICENSE` 添加到索引中，请键入：
  `git add README LICENSE`

- 要将目录 `src`（及其下的所有内容）添加到索引中，请键入：
  `git add src`

- 要从索引中删除所有更改，请键入：
  `git reset`

- 要从索引中删除文件/目录 $path...，请使用形式如下的命令：
  `git reset $path...`

- 要撤销命令“git add README LICENSE”的效果，请键入：
  `git reset README LICENSE`

- 要撤销命令“git add README”的效果，请键入：
  `git reset README`

## 重命名文件

- 要将文件/目录 $source 移动到 $destination，请使用形式如下的命令：
  `git mv [options] $source $destination`

- 要将多个文件 $s_1, $s_2, ..., $s_n 移动到目录 $destination_directory，请使用形式如下的命令：
  `git mv [options] $s_1 $s_2 ... $s_n \
  $destination_directory`

- 一些常用选项包括：

| 选项 | 描述 |
|--------|-------------|
| -f | 即使目标存在也强制移动 |

- 要将文件 README 重命名为 README.old，请键入：
  `git mv README README.old`

- 要将文件 hello.cpp 和 goodbye.cpp 移动到目录 src，请键入：
  `git mv hello.cpp goodbye.cpp src`

## 删除文件

要从工作树和索引中删除文件/目录 $path...，请使用形式如下的命令：

```
git rm [options] $path...
```

一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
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

- 要提交所有暂存的更改，请使用形式如下的命令：

```
git commit [options]
```

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -a | 自动暂存任何已修改或已删除的文件 |
| -m $message | 将消息设置为 $message |

- 要使用消息“Fixed overflow bug”提交所有暂存的更改，请键入：

```
git commit -m "Fixed overflow bug"
```

- 要使用消息“Fixed overflow bug”提交所有暂存的更改，并自动暂存任何已修改或已删除的文件，请键入：

```
git commit -a -m "Fixed overflow bug"
```

- 要显示工作树的状态，请使用形式如下的命令：
  `git [options] status`

- 一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| --long | 以长格式输出（默认） |
| --short | 以短格式输出 |

- 此命令显示的信息包括：

  - 索引与当前 HEAD 提交之间有差异的路径（即，文件和目录）（即，运行 `git commit` 时会提交的内容）
  - 工作树与索引之间有差异的路径以及 Git 未跟踪的路径（即，在 `git commit` 之前运行 `git add` 时可能提交的内容）

- 要以长形式显示工作树的状态，请键入：
  `git status`

- 要显示文件/目录 `$path...` 的提交历史，请使用形式如下的命令：
  `git log [options] [$path...]`

- 如果未指定 `$path...`，则默认为所有文件和目录。

- 一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `--since $date` | 选择晚于日期 $date 的提交 |
| `--until $date` | 选择早于日期 $date 的提交 |
| `-$n` | 选择最后 $n$ 个提交 |
| `-S $pattern` | 选择添加/删除与模式 $pattern 匹配的字符串的提交 |
| `--graph` | 绘制提交历史的文本图 |
| `--all` | 考虑所有分支/远程仓库/标签 |
| `--grep $pattern` | 仅选择消息与 $pattern 匹配的提交 |

- 要显示自 2016-01-01 以来文件 `README` 的提交历史，请键入：
  `git log --since 2016-01-01 README`

- 要显示 2014-01-01 至 2014-12-31 之间所有文件的提交历史，请键入：
  `git log --since 2014-01-01 --until 2014-12-31`

- 要以文本图显示所有分支中所有文件的提交历史，请键入：
  `git log --all --graph`





- 要显示工作树与索引之间的更改（即，可以暂存但尚未暂存的内容）针对文件/目录 `$path...`（默认为所有文件/目录），请使用以下形式的命令：

  `git diff [options] [$path...]`

- 要显示索引与指定提交 `$commit`（默认为 `HEAD`）之间的更改，针对文件/目录 `$path...`（默认为所有文件/目录），请使用以下形式的命令：

  `git diff [options] --cached [$commit] -- \
  [$path...]`

- 要显示工作树与指定提交 `$commit`（默认为 `HEAD`）之间的更改，针对文件/目录 `$path...`（默认为所有文件/目录），请使用以下形式的命令：

  `git diff [options] [$commit] -- [$path...]`

- 要显示两个任意提交 `$commit1` 和 `$commit2` 之间的更改，针对文件/目录 `$path...`，请使用以下形式的命令：

  `git diff [options] $commit1 $commit2 -- \
  [$path...]`

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -b | 忽略空白量的变化 |
| -w | 忽略所有空白 |
| --ignore-blank-lines | 忽略空行 |

- 要显示所有文件/目录之间工作树与索引的所有更改，请键入：

  ```
  git diff
  ```

- 要显示文件 README 的工作树与索引之间的所有差异，忽略空白量的变化，请键入：

  ```
  git diff -b README
  ```

## 查找匹配模式的行

要查找工作树中文件 $path...（默认为所有文件）中满足 p_options 指定条件的所有文本行，请使用以下形式的命令：
`git grep [options] [p_options] -- [$path...]`

一些常用选项包括：

| 选项 | 描述 |
|---|---|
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
| --cache | 在索引中搜索，而不是在工作树中 |

- 要以不区分大小写的方式在工作树的所有文件中搜索文本“hello”，请键入：

  ```
  git grep -i -e hello
  ```

- 要仅打印与前一示例中指定模式匹配的文件名，请键入：

  ```
  git grep -i -e hello -l
  ```

- 要查找工作树中所有后缀为“.cpp”或“.hpp”且包含“#include <vector>”或“#include <list>”行的文件，请键入：

  ```
  git grep -e '#include <vector>' --or \
  -e '#include <list>' -- '*.cpp' '*.hpp'
  ```

- 要在索引中而不是在工作树中执行与前一示例相同的搜索，请键入：

  ```
  git grep --cache -e '#include <vector>' --or \
  -e '#include <list>' -- '*.cpp' '*.hpp'
  ```

要删除工作树中的所有未跟踪文件，请使用以下形式的命令：

```
git clean [options]
```

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -d | 除未跟踪文件外，还删除未跟踪目录 |
| -f | 强制删除文件 |
| -i | 启用交互模式 |
| -n | 显示将要执行的操作，但不实际执行任何操作 |
| -x | 不使用标准忽略规则（例如 .gitignore 文件中指定的规则） |

要删除工作树中所有未跟踪的文件和目录，但不包括 Git 忽略的文件，请键入：

```
git clean -d -f
```

要删除工作树中所有未跟踪的文件和目录，包括 Git 忽略的文件，请键入：

```
git clean -d -f -x
```

- .gitignore 文件指定哪些文件和目录是有意未跟踪且应被 Git 忽略的。
- .gitignore 文件的目的是确保某些未被 Git 跟踪的文件保持未跟踪状态。
- .gitignore 文件列出了指定应被 Git 忽略的文件的模式。
- “！”前缀会否定一个模式。
- 斜杠开头匹配包含 .gitignore 文件的目录。例如，/hello.cpp 匹配 hello.cpp 但不匹配 some/subdirectory/hello.cpp。
- .gitignore 文件中的模式适用于包含该文件的目录以及工作树中该文件下方的所有目录。
- 树中较高级别的 .gitignore 文件中的模式会被较低级别的 .gitignore 文件中的模式覆盖。
- 工作树根目录中的 .gitignore 文件可用于为整个树建立忽略默认值。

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

## .gitattributes 文件

- .gitattributes 文件用于为文件/目录指定属性。
- 例如，可以通过 .gitattributes 文件控制文件是采用二进制格式还是文本格式。
- .gitattributes 文件的示例如下：

  ```
  # Consider all PNM files to be binary.
  *.pnm binary
  ```

- .gitattributes 文件中的设置适用于包含该文件的目录以及工作树中该文件下方的所有目录。
- 树中较高级别的 .gitattributes 文件中的设置会被较低级别的 .gitattributes 文件中的设置覆盖。
- 工作树根目录中的 .gitattributes 文件可用于为整个树建立属性默认值。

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

- 这不是一个完美的解决方案，因为它要求“空”目录包含一个文件（即一个 `.gitignore` 文件），并且该文件必须提交到仓库中。

## 第 9.2.2 节

## 与远程相关的命令

- 要列出远程，请使用以下形式的命令：

  `git remote [general_options]`

一些常规选项包括：

| 选项 | 描述 |
|---|---|
| -v | 启用详细模式 |

- 要添加关联 URL $url 的远程 $remote，请使用以下形式的命令：

  `git remote add $remote $url`

- 要删除远程 $remote，请使用以下形式的命令：

  `git remote rm $remote`

- 要将远程从 $old 重命名为 $new，请使用以下形式的命令：

  `git remote rename $old $new`

- 要显示远程 $remote 的详细信息，请使用以下形式的命令：

  `git remote [general_options] show $remote`

- 要从远程 $remote（通常默认为 origin）获取更改，请使用以下形式的命令：

  `git fetch [$remote]`
- 获取操作会收集目标分支中不存在于当前分支的任何提交，并将其存储在本地仓库中。
- 执行获取操作始终是安全的，因为不会尝试合并，因此不会出现冲突。
- 通过频繁获取，可以保持本地仓库是最新的，而无需被迫合并。

## 将更改推送到另一个仓库

- 要将更改推送到远程 `$remote`（通常默认为 `origin`）的分支 `$branch`（通常默认为当前分支），请使用以下形式的命令：

  `git push [options] [$remote [$branch]]`

- 将新的本地分支推送到远程时，应指定 `-u` 选项。

- 要仅删除远程 `$remote` 上的分支 `$branch`，请使用以下形式的命令：

  `git push origin --delete $branch`

- 如果要删除存在于远程但不存在于本地仓库的分支，则前一命令很有用。

- 要仅删除远程 `$remote` 上的标记 `$tag`，请使用以下形式的命令：

  `git push origin --delete $tag`

- 要推送到默认远程和分支，请键入：

  `git push`





## 从另一个仓库拉取更改

- 要从远程 $remote 的分支 $branch 拉取更改，请使用以下形式的命令：
  `git pull [$remote [$branch]]`

- 要从默认远程和分支拉取，请键入：
  `git pull`

- 拉取操作大致相当于先获取再合并。

- 拉取操作会自动合并提交，而无需事先审查。

- 出于此原因，有些人建议分别使用获取和合并，而不是执行拉取操作。

- 此外，在某些情况下，使用拉取操作可能会产生不必要的合并提交。

## 合并更改

- 要将分支 `$branch`（通常默认为当前分支的上游分支）的更改合并到当前分支，请使用以下形式的命令：
  `git merge [$branch]`

- 要从默认分支合并，请键入：
  `git merge`

- 请注意，合并方向是从分支 `$branch` 到当前分支。

- 建议在运行 `git merge` 之前确保任何未提交的更改均已提交，以便在发生冲突时降低出现重大困难的可能性。

- 如果发生冲突，将不会执行提交，并且需要手动干预来解决冲突。

### 第 9.2.3 节

### 分支相关命令

- 要列出所有分支，请使用以下形式的命令：
  `git branch [options]`

- 要创建分支 $branch，请使用以下形式的命令：
  `git branch [options] $branch`

- 要删除（本地）分支 $branch，请使用以下形式的命令：
  `git branch [options] -d $branch`

- 一些常用选项包括：

| 选项 | 说明 |
|------|------|
| -a | 列出远程和本地分支 |
| -r | 列出或删除远程分支 |
| -v | 为列表启用详细模式（使用两次以获取更详细的输出） |

- 使用 `git branch` 创建新分支时，不会自动检出（即切换到使用）该新分支。

## 检出分支

- 要检出（即切换到）分支 $branch，请使用以下形式的命令：
  `git checkout $branch`

- 检出分支会更改工作树的文件/目录以匹配该分支。

- 如果你对一个或多个文件有本地修改，而这些文件在当前分支和要切换到的分支之间有所不同，则该命令会拒绝切换分支，以保持你的修改在上下文中。

### 第 9.2.4 节

### 标签相关命令

### 列出、创建和删除标签

- 要列出所有标签，请键入：
  `git tag`

- 要使用名称 $name 为提交 $commit（默认为 HEAD）打标签，请使用以下形式的命令：
  `git tag [options] $name [$commit]`

- 要删除名为 $name... 的标签，请使用以下形式的命令：
  `git tag -d $name...`

- 一些常用选项包括：

| 选项 | 说明 |
|---|---|
| -a | 创建未签名的注解标签 |

- 要为 master 分支上最新的提交创建注解标签 version-1.0，请键入：
  `git tag -a version-1.0 master`

- 要删除标签 version-1.0，请键入：
  `git tag -d version-1.0`

- 要将标签 $tag 推送到远程 $remote，请使用以下形式的命令：
  `git push $remote $tag`

- 要将标签 v1.0 推送到远程 origin，请键入：
  `git push origin v1.0`

### 第 9.2.5 节

### 杂项

- 如果一个文件是由一个或多个其他文件生成的，则称其为派生文件（例如，目标文件由其对应的源代码文件生成，PDF 或 PostScript 文件由其对应的 LaTeX 源文件生成）。

- 不要将派生文件置于版本控制之下，因为此类文件完全冗余，并且通常会导致仓库大小显著增加。

- 不要将大型不变数据集置于版本控制之下，因为这将大大增加仓库大小，却没有任何实际好处（即，由于数据集不变，将永远不会有多个版本需要管理）。

- 避免将敏感信息（例如，密码）置于版本控制之下。

- 请记住，在特定提交中删除文件并不会从仓库中删除该文件，因为该文件仍将存在于其他提交中。

### Git 相关软件

- Gitg。一个用于查看 Git 仓库的 GNOME GUI 客户端。https://wiki.gnome.org/Apps/Gitg.

- Meld。一个可视化的差异比较和合并工具。http://meldmerge.org.

- Hub。一个 Git 的命令行封装工具，可更轻松地使用 GitHub。https://hub.github.com.

### 第 9.2.6 节

### 参考资料

### 资源

1. 官方 Git 网站。https://git-scm.com，2016 年 8 月。
   该网站有许多与 Git 相关的优秀资源，包括：
   1. Git 下载：https://git-scm.com/downloads。
      此网页提供适用于各种平台的 Git 软件，包括 Linux、Mac OS X 和 Windows。
   2. Git 图书：Scott Chacon 和 Ben Straub，Pro Git，http://git-scm.com/book。
      此在线图书也可以下载为多种格式（包括 PDF）。
   3. Git 视频：https://git-scm.com/videos。
      此网页有几个关于 Git 各个方面的短视频。

2. 学习 Git 和 GitHub 的优秀资源，https://help.github.com/articles/good-resources-for-learning-git-and-github，2016 年 8 月。
   此网页列出了许多学习 Git 和 GitHub 的优秀资源。

3. TryGit 教程，https://try.github.com，2016 年 8 月。
   此在线 Git 教程允许用户在其 Web 浏览器中试用 Git。

1. Linus Torvalds，Google Tech Talk：Linus Torvalds 论 git —— Git：源代码控制本应有的样子！，2007 年 5 月。可在线观看 https://youtu.be/4XpnKHJAok8。
   Linus Torvalds 分享了他对 Git 的看法，Git 是他创建的源代码管理系统。

2. Matthew McCullough，Git 和 GitHub 基础，2013 年 7 月。可在线观看 https://youtu.be/U8GBXvdmHT4。
   这是使用 Git 的绝佳入门。

3. Scott Chacon，与 GitHub 的 Scott Chacon 介绍 Git，2011 年 6 月。可在线观看 https://youtu.be/ZDR433b0HJY。
   这是另一个流行的使用 Git 入门。

4. Matthew McCullough，高级 Git：图、哈希和压缩，天哪！，2012 年 9 月。可在线观看 https://youtu.be/ig5E8CcdM9g。
   这是一个非常好的关于 Git 的更高级演讲。

# 第 10 部分

### 附加学习资源

- 了解你不知道什么。

- 当你对某事不确定时提出问题，并确保你询问的人足够知识渊博，能够给出 *正确* 的答案。

- 了解哪些信息资源可以 *信任*。

- 学习有效地使用参考资料（例如，库文档、标准）。

- 关于 C++ 编程语言、C++ 标准库和其他 C++ 库（例如 Boost）的各种主题的一些优秀参考资料列于随后的幻灯片中。

- 来自以下个人（受到 C++ 社区高度尊敬）的任何 C++ 信息（例如，书籍、教程、视频、研讨会）均强烈推荐：
  - Bjarne Stroustrup（C++ 的创建者）
  - Scott Meyers
  - Herb Sutter（ISO C++ 标准委员会召集人超过 10 年）
  - Andrei Alexandrescu
  - Stephan Lavavej

1. ISO/IEC 14882:2011 — 信息技术 — 编程语言 — C++，2011 年 9 月。
   这是 C++ 语言和标准库的权威规范。这是任何高级程序员必备的参考资料。

2. B. Stroustrup。*C++ 程序设计语言*。Addison Wesley，第 4 版，2013 年。
   这是关于 C++ 编程语言和标准库的经典书籍，由该语言的创建者撰写。这是初学 C++ 的最佳参考资料之一。

3. 标准 C++ 基金会网站。http://www.isocpp.org，2014 年。
   这是一个非营利组织的网站，其目的是支持 C++ 软件开发社区，并促进在所有编译器和平台上理解和使用现代标准 C++。这是关于 C++ 的绝佳信息来源。





- 4. B. Stroustrup 和 H. Sutter（编辑），C++ 核心指南，2016 年，http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines。
  本文档提供了编写优秀 C++ 代码的非常详细的指南。

- 5. S. Meyers。*现代 C++ 高效编程：改善使用 C++11 和 C++14 的 42 个具体方法*。
  O'Reilly Media，剑桥，马萨诸塞州，美国，2015 年。
  本书介绍了 42 个关于如何更好地利用 C++ 语言的主题。

- 6. S. Meyers。*C++ 高效编程：改善程序和设计的 50 个具体方法*。
  Addison Wesley，加利福尼亚州门洛帕克，1992 年。
  本书介绍了 50 个关于如何更好地利用 C++ 语言的主题。

- 7. S. Meyers。*更多 C++ 高效编程：改善程序和设计的 35 种新方法*。
  Addison Wesley，加利福尼亚州门洛帕克，1996 年。
  本书介绍了 35 个关于如何更好地利用 C++ 语言的主题。它是在 Meyers 早期的“C++ 高效编程”一书的基础上编写的。

- 8. S. Meyers。*高效 STL：改善使用标准模板库的 50 个具体方法*。
  Addison Wesley，2001 年。
  本书介绍了 50 个关于如何更好地利用标准模板库（STL）的主题，STL 是 C++ 标准库的重要组成部分。

- 9. N. M. Josuttis。*C++ 标准库：教程与参考*。
  Addison Wesley，新泽西州上鞍河，美国，第 2 版，2012 年。
  这是一本关于 C++ 标准库的非常全面的书。这可以说是关于标准库的最佳参考书（C++ 标准本身除外）。

- 10. D. Vandevoorde 和 N. M. Josuttis。*C++ 模板：完整指南*。Addison Wesley，2002 年。
  这是一本关于 C++ 模板编程的非常全面的书。这可以说是关于 C++ 模板的最佳书籍之一。

- 11. A. Williams。*C++ 并发编程实战*。Manning Publications，纽约州庇护岛，美国，2012 年。
  这是一本关于 C++ 并发和多线程编程的相当全面的书。这可以说是那些想要学习如何使用 C++ 编写多线程代码的人可获得的最佳书籍。

- 12. H. Sutter。*卓越 C++：47 个工程难题、编程问题与解决方案*。Addison Wesley，1999 年。
  本书涵盖的主题包括（但不限于）：适当的资源管理、异常安全、RAII 和良好的类设计。

- 13. H. Sutter。*更多卓越 C++：40 个新的工程难题、编程问题与解决方案.* Addison Wesley，2001 年。本书涵盖的主题包括（但不限于）：异常安全、有效的面向对象编程以及 STL 的正确使用。

- 14. H. Sutter。*卓越 C++ 风格：40 个新的工程难题、编程问题与解决方案.* Addison Wesley，2004 年。本书涵盖的主题包括（但不限于）：泛型编程、优化、资源管理以及如何编写模块化代码。

- 15. H. Sutter 和 A. Alexandrescu。*C++ 编码标准：101 条规则、准则和最佳实践.* Addison Wesley，2004 年。本书介绍了 101 条 C++ 最佳实践、惯用法和常见陷阱，以帮助读者成为更高效的 C++ 程序员。

- 16. A. Langer 和 K. Kreft。*标准 C++ IOStreams 和区域设置*。Addison Wesley，2000 年。
  本书对 C++ I/O 流和区域设置进行了非常详细的介绍。

- 17. V. A. Punathambekar。*如何解读复杂的 C/C++ 声明*。
  http://www.codeproject.com/Articles/7042/How-to-interpret-complex-C-C-declarations，2004 年。
  这是一份关于如何解读复杂 C/C++ 类型声明的详细教程。本教程解释了语言中如何解析类型声明，这对所有程序员来说都至关重要。

- 1. S. B. Lippman、J. Lajoie 和 B. E. Moo。*C++ Primer*。Addison Wesley，新泽西州上鞍河，美国，第 4 版，2005 年。

- 2. A. Koenig 和 B. E. Moo。*加速 C++：通过示例进行实用编程*。Addison Wesley，新泽西州上鞍河，美国，2000 年。

- 3. B. Eckel。*C++ 编程思想——第 1 卷：标准 C++ 入门*。Prentice Hall，第 2 版，2000 年。

- 4. B. Eckel 和 C. Allison。*C++ 编程思想——第 2 卷：实用编程*。Prentice Hall，第 1 版，2003 年。

- 5. B. Stroustrup。*使用 C++ 编程：原理与实践*。Addison Wesley，新泽西州上鞍河，美国，2009 年。由语言创建者编写的使用 C++ 进行编程的入门书。

- 6. A. Alexandrescu。*现代 C++ 设计*。Addison Wesley，新泽西州上鞍河，美国，2001 年。

- 7. D. Abrahams 和 A. Gurtovoy。*C++ 模板元编程：来自 Boost 及更远的概念、工具和技术*。Addison Wesley，波士顿，马萨诸塞州，美国，2004 年。

- 8. D. D. Gennaro。*高级 C++ 元编程*。CreateSpace Independent Publishing Platform，2011 年。

- 9. Boost 网站。http://www.boost.org，2014 年。Boost C++ 库的网站。

- 10. B. Karlsson。*超越 C++ 标准库：Boost 简介*。Addison Wesley，新泽西州上鞍河，美国，2005 年。Boost 库（部分内容）简介。

- 11. B. Schaling。*Boost C++ 库*。XML Press，第 2 版，2014 年。
  Boost 库简介。在线版本位于 http://theboostcplibraries.com。

- 12. M. Kilpelainen。*重载决解——选择函数*。
  *Overload*，66:22–25，2005 年 4 月。
  可在线查阅 http://accu.org/index.php/journals/268。

## 更多 C++ 参考资料 I

- 1. Herb Sutter 的网站：http://herbsutter.com

- 2. Herb Sutter 的“每周一 Guru”：http://www.gotw.ca/gotw/

- 3. Bjarne Stroustrup 的网站：http://www.stroustrup.com

- 4. ISO C++ 工作组网站：http://www.open-std.org/jtc1/sc22/wg21/

- 5. C++ 常见问题解答：http://www.parashift.com/c++-faq/

- 6. 新闻组 comp.lang.c++.moderated：https://groups.google.com/forum/#!forum/comp.lang.c++.moderated

- 7. http://en.cppreference.com

- 8. http://www.cplusplus.com

- 9. Stack Overflow：http://stackoverflow.com

- 10. Cpp Reddit（C++ 讨论、文章和新闻）：https://www.reddit.com/r/cpp

- 11. Cplusplus Reddit（C++ 问题、答案和讨论）：https://www.reddit.com/r/cplusplus

- 12. ACCU Overload 期刊：http://accu.org/index.php/journals/c78/

- 13. C++ 资源：http://www.artima.com/cppsource

- 1. Scott Schurr。constexpr：简介，CppCon，美国华盛顿州贝尔维尤，2015 年 9 月 19–25 日。https://youtu.be/fZjYCQ8dzTc。

- 2. Scott Schurr。constexpr：应用，CppCon，美国华盛顿州贝尔维尤，2015 年 9 月 19–25 日。https://youtu.be/q0-9yiA0Qqc。

- 1. Google Code Jam https://code.google.com/codejam/

- 2. Topcoder https://www.topcoder.com/

- 3. IEEE Xtreme 24 小时编程竞赛 http://www.ieee.org/xtreme

- 4. ACM 国际大学生程序设计竞赛 (ICPC) http://icpcnews.com/

- 5. CodeChef https://www.codechef.com/

- 利用尽可能多的信息资源，了解尽可能多的 C++ 知识。
- 阅读书籍、文章和其他文档。
- 观看视频。
- 参加讲座和研讨会。
- 参与编程竞赛。

- 但最重要的是：

## 编写代码！
编写大量、大量、大量的代码！

- 真正学好一门编程语言的唯一方法是大量使用它（即，使用该语言编写大量代码）。

