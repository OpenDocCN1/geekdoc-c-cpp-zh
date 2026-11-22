

## 面向对象与经典软件工程

第八版

斯蒂芬·R·沙赫

## 面向对象与经典软件工程

第八版

斯蒂芬·R·沙赫

范德比尔特大学

![](img/9419ba816871e73387125a555808e12e_1_0.png)

![](img/9419ba816871e73387125a555808e12e_2_0.png)

## 面向对象与经典软件工程，第八版

由 McGraw-Hill 出版，McGraw-Hill Companies, Inc. 的一个业务单位，地址：美国纽约市第六大道 1221 号，纽约，NY 10020。版权所有 © 2011 The McGraw-Hill Companies, Inc. 保留所有权利。以前版本 © 2007、2005 和 2002。未经 The McGraw-Hill Companies, Inc. 事先书面同意，本出版物的任何部分不得以任何形式或任何方式复制或分发，或存储在数据库或检索系统中，包括但不限于任何网络或其他电子存储或传输，或用于远程学习广播。

某些辅助材料（包括电子和印刷组件）可能不提供给美国境外的客户。

本书采用无酸纸印刷。

1 2 3 4 5 6 7 8 9 0 DOC/DOC 10 9 8 7 6 5 4 3 2 1 0

ISBN 978-0-07-337618-9
MHID 0-07-337618-3

- 副总裁兼总编辑：Marty Lange
- 副总裁：Raghothaman Srinivasan
- 副总裁 EDT 与中央出版服务：Kimberly Meriwether David
- 开发编辑：Lora Neyens
- 高级市场经理：Curt Reynolds
- 项目经理：Melissa M. Leick
- 采购员：Kara Kudronowicz
- 设计协调员：Brenda A. Rolwes
- 封面设计：Studio Montage，密苏里州圣路易斯
- 封面图像：Photodisc/Getty Images
- 排版：Ghyll International
- 字体：10/12 Times Roman
- 印刷商：R. R. Donnelley

书中或书末出现的所有致谢均被视为版权页的延续。

## 国会图书馆出版前编目数据

Schach, Stephen R.
面向对象与经典软件工程 / Stephen R. Schach. --- 第 8 版。
p. cm.
ISBN 978-0-07-337618-9（无酸纸）
ISBN 10: 0-07-337618-3（无酸纸）
1. 软件工程。2. 面向对象编程（计算机科学）3. UML（计算机科学）4. C++（计算机程序设计语言）I. 书名。
QA76.758.S318 2010
005.1'17--dc22

## 致 Jackson 和 Mikaela

## 以下为注册商标：

- ADF
- Analyst/Designer
- Ant
- Apache
- Apple
- AS/400
- AT&T
- Batchman Product Set
- Bell Laboratories
- Borland
- Bugzilla
- Capability Maturity Model
- Chrome
- ClearCase
- ClearQuest
- CMM
- Cocoa
- Coca-Cola
- CORBA
- CppUnit
- CVS
- DB2
- Eclipse
- e-Components
- Emeraude
- Enterprise JavaBeans
- eServer
- Excel
- Firefox
- Focus
- Ford
- Foundation Class Library
- FoxBASE
- GCC
- Hewlett-Packard
- IBM
- IMS/360

- Jackpot Source Code Metrics
- Java
- JBuilder
- JUnit
- Linux
- Lotus 1-2-3
- Lucent Technologies
- MacApp
- Macintosh
- Macintosh Toolbox
- MacProject
- Microsoft
- Motif
- MS-DOS
- MVS/360
- Natural
- Netscape
- New York Times
- Object C
- Objective-C
- ObjectWindows Library
- 1-800-flowers.com
- Oracle
- Oracle Developer Suite
- OS/360
- OS/370
- OS/VS2
- Palm Pilot
- Parasoft
- Post-It Note
- PowerBuilder
- PREfix
- PREfast
- Project
- PureCoverage
- PVCS
- QARun

- Rational
- Requisite Pro
- Rhapsody
- Rose
- SBC Communications
- SilkTest
- SLAM
- Software through Pictures
- Solaris
- SourceSafe
- SPARCstation
- Sun
- Sun Enterprise
- Sun Microsystems
- Sun ONE Studio
- System Architect
- Together
- UNIX
- VAX
- Visual Component Library
- Visual C++
- Visual J++
- VM/370
- VMS
- Wall Street Journal
- WebSphere
- Win32
- Windows 95
- Windows 2000
- Windows NT
- Word
- X11
- Xrunner
- XUnit
- Zip disk
- ZIP Code
- z10

## 目录

- 前言 xiii

## 第 1 章 软件工程的范围 1

- 1.1 学习目标 1
- 1.2 历史方面 2
- 1.3 经济方面 5
- 1.3 维护方面 6
- 1.3.1 维护的经典观点与现代观点 9
- 1.3.2 交付后维护的重要性 10
- 1.4 需求分析与设计方面 12
- 1.5 团队开发方面 15
- 1.6 为何没有规划阶段 16
- 1.7 为何没有测试阶段 16
- 1.8 为何没有文档阶段 17
- 1.9 面向对象范式 18
- 1.10 面向对象范式透视 22
- 1.11 术语 23
- 1.12 伦理问题 26
- 建议进一步阅读 27
- 关键术语 28
- 习题 29
- 参考文献 30

## 部分 A 软件工程概念 35

## 第 2 章 软件生命周期模型 37

- 2.1 学习目标 37
- 2.2 理论中的软件开发 37
- 2.3 Winburg 小型案例研究 38
- 2.3 Winburg 小型案例研究的教训 42
- 2.4 Teal Tractors 小型案例研究 42
- 2.5 迭代与增量 43
- 2.6 再探 Winburg 小型案例研究 47
- 2.7 迭代与增量的风险及其他方面 48
- 2.8 管理迭代与增量 51
- 2.9 其他生命周期模型 52
- 2.9.1 编码-修复生命周期模型 52
- 2.9.2 瀑布生命周期模型 53
- 2.9.3 快速原型生命周期模型 55
- 2.9.4 开源生命周期模型 56
- 2.9.5 敏捷过程 59
- 2.9.6 同步-稳定生命周期模型 62
- 2.9.7 螺旋生命周期模型 62
- 2.10 生命周期模型比较 66
- 章节复习 67
- 建议进一步阅读 68
- 关键术语 69
- 习题 69
- 参考文献 70

## 第 3 章 软件过程 74

- 3.1 学习目标 74
- 3.2 统一过程 76
- 3.2 面向对象范式内的迭代与增量 76
- 3.3 需求工作流 78
- 3.4 分析工作流 80
- 3.5 设计工作流 82
- 3.6 实现工作流 83
- 3.7 测试工作流 84
- 3.7.1 需求工件 84
- 3.7.2 分析工件 84
- 3.7.3 设计工件 85
- 3.7.4 实现工件 85
- 3.8 交付后维护 87
- 3.9 退役 88
- 3.10 统一过程的阶段 88
- 3.10.1 启动阶段 89
- 3.10.2 细化阶段 91
- 3.10.3 构建阶段 92
- 3.10.4 过渡阶段 92
- 3.11 一维与二维生命周期模型 92
- 3.12 改进软件过程 94
- 3.13 能力成熟度模型 95
- 3.14 其他软件过程改进举措 98
- 3.15 软件过程改进的成本与收益 99
- 章节复习 101
- 建议进一步阅读 102
- 关键术语 102
- 习题 103
- 参考文献 104

## 第 4 章 团队 107

- 学习目标 107
- 4.1 团队组织 107
- 4.2 民主式团队方法 109
- 4.2.1 民主式团队方法分析 110
- 4.3 经典首席程序员团队方法 110
- 4.3.1 纽约时报项目 112
- 4.3.2 经典首席程序员团队方法的不切实际性 113
- 4.4 超越首席程序员和民主式团队 113
- 4.5 同步-稳定团队 117
- 4.6 敏捷过程团队 118
- 4.7 开源编程团队 118
- 4.8 人员能力成熟度模型 119
- 4.9 选择合适的团队组织 120
- 章节复习 121
- 建议进一步阅读 121
- 关键术语 122
- 习题 122
- 参考文献 122

## 第 5 章 行业工具 124

- 学习目标 124
- 5.1 逐步求精 124
- 5.1.1 逐步求精小型案例研究 125
- 5.2 成本效益分析 130
- 5.3 分而治之 132
- 5.4 关注点分离 132
- 5.5 软件度量 133
- 5.6 CASE 134
- 5.7 CASE 分类学 135
- 5.8 CASE 范围 137
- 5.9 软件版本 141
- 5.9.1 修订 141
- 5.9.2 变体 142
- 5.10 配置控制 143
- 5.10.1 交付后维护期间的配置控制 145
- 5.10.2 基线 145
- 5.10.3 开发期间的配置控制 146
- 5.11 构建工具 146
- 5.12 CASE 技术带来的生产率提升 147
- 章节复习 149
- 建议进一步阅读 149
- 关键术语 150
- 习题 150
- 参考文献 151

## 第 6 章 测试 154

- 学习目标 154
- 6.1 质量问题 155
- 6.1.1 软件质量保证 156
- 6.1.2 管理独立性 156
- 6.2 非执行式测试 157
- 6.2.1 走查 158
- 6.2.2 管理走查 158
- 6.2.3 检查 159
- 6.2.4 检查与走查的比较 161

