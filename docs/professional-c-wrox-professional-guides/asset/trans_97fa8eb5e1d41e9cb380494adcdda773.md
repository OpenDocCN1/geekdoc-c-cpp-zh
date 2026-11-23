

![](img/54b594caaf7430c479dc1b5dd490a4e6_0_0.png)

## Professional C++
第二版

Marc Gregoire
Nicholas A. Solter
Scott J. Kleper

## Professional C++, 第二版

由
John Wiley & Sons, Inc. 出版
10475 Crosspoint Boulevard
Indianapolis, IN 46256
www.wiley.com

版权所有 © 2011 John Wiley & Sons, Inc., Indianapolis, Indiana

同时在加拿大出版

ISBN: 978-0-470-93244-5
ISBN: 978-1-118-16954-7 (ebk)
ISBN: 978-1-118-16994-0 (ebk)
ISBN: 978-1-118-16993-3 (ebk)

在美国制造

10 9 8 7 6 5 4 3 2 1

未经出版商事先书面许可，或通过向版权清算中心（Copyright Clearance Center, 222 Rosewood Drive, Danvers, MA 01923, (978) 750-8400, 传真 (978) 646-8600）支付相应的每册复制费获得授权外，任何人不得以任何形式或之任何手段（包括电子、机械、影印、录制、扫描或其他方式）复制、存储于检索系统中或传播本出版物的任何部分，除非根据 1976 年美国版权法第 107 节或第 108 节的规定允许。向出版商申请许可，应寄送至 Permissions Department, John Wiley & Sons, Inc., 111 River Street, Hoboken, NJ 07030, (201) 748-6011, 传真 (201) 748-6008，或在线访问 http://www.wiley.com/go/permissions。

责任限制/免责声明：出版商和作者不对本作品内容的准确性或完整性做出任何陈述或担保，并特此明确否认所有担保，包括但不限于对特定目的适用性的暗示担保。销售或推广材料不得创建或延伸任何担保。此处包含的建议和策略可能不适合每种情况。本作品的销售基于这样的理解：出版商不提供法律、会计或其他专业服务。如果需要专业协助，应寻求合格专业人士的服务。出版商和作者均不对由此产生的损害承担责任。本作品中作为引用和/或进一步信息的潜在来源而提及的组织或网站，并不意味着作者或出版商认可该组织或网站可能提供的信息或其可能提出的建议。此外，读者应注意，本作品中列出的互联网网站可能在本作品撰写时和阅读时之间已发生变更或消失。

如需了解我们其他产品和服务的一般信息，请在美国境内致电我们的客户关怀部 (877) 622-2974，在美国境外致电 (317) 572-3993，或传真 (317) 572-4002。

Wiley 还以多种电子格式和按需印刷方式出版其图书。本书标准印刷版中可用的部分内容可能不会出现在或包装在所有图书格式中。如果您购买的本书版本未包含标准印刷版所引用或附带的媒体，您可以访问 http://booksupport.wiley.com 请求该媒体。如需了解 Wiley 产品的更多信息，请访问 www.wiley.com。

国会图书馆控制号：2011932278

商标：Wiley、Wiley 标志、Wrox、Wrox 标志、Programmer to Programmer 及相关商业外观是 John Wiley & Sons, Inc. 及/或其附属公司在美国和其他国家的商标或注册商标，未经书面许可不得使用。所有其他商标均为其各自所有者的财产。John Wiley & Sons, Inc. 与本书中提及的任何产品或供应商均无关联。

献给我的父母，他们始终在我身边。

—MARC GREGOIRE

献给 Sonja，感谢她无条件的爱与支持；以及我的儿子 Kai，他频繁的打断提醒我生活中什么才是重要的。

—NICHOLAS A. SOLTER

献给 Fletch，他那不可预测的可爱让我想起某人……

—SCOTT J. KLEPER

## CREDITS

**执行编辑**
Robert Elliott

**副总裁兼执行出版人**
Neil Edde

**高级项目编辑**
Adaobi Obi Tulton

**副出版人**
Jim Minatel

**技术编辑**
Joseph M. Newcomer

**封面项目协调员**
Katie Crocker

**制作编辑**
Kathleen Wisor

**校对**
Nancy Carrasco

**文案编辑**
Mike La Bonne

**索引编辑**
Johnna VanHoose Dinse

**编辑经理**
Mary Beth Wakefield

**封面设计师**
Ryan Sneed

**自由职业编辑经理**
Rosemarie Graham

**封面图像**
© slobo

**市场营销副总监**
David Mayhew

**垂直网站项目经理**
Laura Moss-Hollister

**市场营销经理**
Ashley Zurcher

**垂直网站助理项目经理**
Jenny Swisher

**业务经理**
Amy Knies

**垂直网站副制片人**
- Josh Frank
- Shawn Patrick
- Doug Kuhn
- Marilyn Hummel

**制作经理**
Tim Tate

**副总裁兼执行集团出版人**
Richard Swadley

## 关于作者

![](img/54b594caaf7430c479dc1b5dd490a4e6_6_0.png)

**MARC GREGOIRE** 是比利时的一名软件工程师。他毕业于比利时鲁汶天主教大学，获得“Burgerlijk ingenieur in de computer wetenschappen”学位（相当于计算机科学工程硕士）。第二年，他在同一大学获得了人工智能方向的优等硕士学位。学业结束后，Marc 开始在一家名为 Ordina Belgium 的大型软件咨询公司工作。作为顾问，他为西门子的大型电信运营商工作。这要求他跨越南美洲、美国、EMEA 和亚洲的国际团队工作。现在，Marc 为尼康计量（Nikon Metrology）的 3D 扫描软件工作。他的主要专长是 C/C++，特别是 Microsoft VC++ 和 MFC 框架。除了 C/C++，Marc 还喜欢 C#，并使用 PHP 创建网页。除了对 Windows 开发的主要兴趣外，他还拥有在 Linux 平台上开发 24x7 运行的 C++ 程序的经验；例如，EIB 家居自动化控制和监控软件。自 2007 年 4 月以来，他因其 Visual C++ 专长每年获得 Microsoft MVP（最有价值专家）奖。Marc 是 CodeGuru 论坛的活跃成员（作为 Marc G），并为 CodeGuru 撰写了一些文章和 FAQ 条目。他还创建通过其网站 www.nuonsoft.com 分发的免费软件和共享软件，并维护 www.nuonsoft.com/blog/ 上的博客。

![](img/54b594caaf7430c479dc1b5dd490a4e6_6_1.png)

**NICHOLAS A. SOLTER** 是一名计算机程序员，有开发包括系统软件、游戏、Web 服务等在内的各种软件的经验。他在 Sun Microsystems 从事高可用性集群的工作，获得了三项专利并在国际并行与分布处理研讨会上发表论文。在 Sun 期间，他有幸参与 OpenSolaris，并担任 OpenSolaris Bible（Wiley, 2009）的主要作者。现在重返 Web 开发领域，Nick 很高兴能再次与 Scott 在 Context Optional 合作。

Nick 在斯坦福大学学习计算机科学，获得学士和理学硕士学位，专注于系统。除了行业经验外，他还在 Fullerton Community College 教了一年 C++。

Nick 与妻子和两个孩子住在美丽的科罗拉多州，他在那里喜欢玩雪（在南加州长大时未能体验冬季）。

![](img/54b594caaf7430c479dc1b5dd490a4e6_7_0.png)

**SCOTT J. KLEPER** 在小学就开始了他的编程生涯，为 Tandy TRS-80 编写 BASIC 冒险游戏。作为高中里的 Mac 极客，Scott 转向更高级的语言，并发布了多个获奖的共享软件应用。

Scott 就读于斯坦福大学，获得计算机科学学士和理学硕士学位，专注于人机交互。在大学期间，Scott 担任涉及入门编程、面向对象设计、数据结构、GUI 框架、小组项目和互联网编程的课程助教。他后来将“专业 C++”改编为斯坦福大学的一门课程。

毕业后，Scott 担任多家公司创始团队的首席工程师。2006 年，Scott 共同创立了 Context Optional, Inc.，这是一家领先的社交营销技术提供商。

工作之余，Scott 是一名强迫性网购者、热心读者和糟糕的吉他手。

## 关于技术编辑

**JOSEPH M. NEWCOMER** 获得卡内基梅隆大学（CMU）计算机科学博士学位。此后，他一直在 CMU 担任教职，创办过一家高科技编译器初创公司，是 CMU 软件工程研究院的创始科学家之一，也是一名独立软件开发人员。他 16 年来一直是 C/C++/MFC 领域的 Microsoft MVP。他是两本关于 Microsoft Windows 编程书籍的合著者，*Win32 编程*（与 Brent Rector 合著，Addison-Wesley, 1997）和 *开发 Windows NT 设备驱动程序*（与 Ed Dekker 合著，Addison-Wesley, 1999）。他是桌面出版和从数据库发布技术的先驱之一，时间在 20 世纪 70 年代初。

