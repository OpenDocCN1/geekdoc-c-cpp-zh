
# 使用 MonoTouch 和 .NET/C# 进行专业 iPhone 编程

序言：Miguel de Icaza，Novell 开发者平台副总裁

Wallace B. McClure, Martin Bowling, Craig Dunn, Chris Hardy, Rory Blyth

# 使用 MonoTouch 和 .NET/C# 进行专业 iPhone 编程

| 章节 | 页码 |
|---------|------|
| 前言 | xxi |
| 简介 | xxiii |
| 第 1 章 面向 C# 开发者的 MonoTouch iPhone 开发简介 | 1 |
| 第 2 章 MonoTouch 简介 | 11 |
| 第 3 章 规划应用界面：探索屏幕控件 | 35 |
| 第 4 章 数据控件 | 49 |
| 第 5 章 在 iPhone 上处理数据 | 87 |
| 第 6 章 使用表格显示数据 | 107 |
| 第 7 章 映射 | 141 |
| 第 8 章 应用程序设置 | 173 |
| 第 9 章 使用设备硬件进行编程 | 191 |
| 第 10 章 使用多媒体进行编程 | 203 |
| 第 11 章 与其他应用程序通信 | 233 |
| 第 12 章 面向国际受众的本地化 | 259 |
| 第 13 章 编程 iPad | 277 |
| 第 14 章 刚好足够的 Objective-C | 303 |
| 第 15 章 App Store：提交和营销您的应用程序 | 321 |
| 索引 | 339 |

# 使用 MonoTouch 和 .NET/C# 进行专业 iPhone® 编程

- Wallace B. McClure
- Martin Bowling
- Craig Dunn
- Chris Hardy
- Rory Blyth

# 使用 MonoTouch 和 .NET/C# 进行专业 iPhone® 编程

出版：
Wiley Publishing, Inc.
10475 Crosspoint Boulevard
Indianapolis, IN 46256
www.wiley.com

版权 © 2010 Wallace B. McClure, Martin Bowling, Craig Dunn, Chris Hardy, 和 Rory Blyth

由 Wiley Publishing, Inc. 出版，印第安纳州印第安纳波利斯
同时在加拿大出版

ISBN: 978-0-470-63782-1
ISBN: 978-0-470-90808-2 (ebk)
ISBN: 978-0-470-90859-4 (ebk)
ISBN: 978-0-470-90860-0 (ebk)

在美国制造

10 9 8 7 6 5 4 3 2 1

未经出版商事先书面许可，或通过向版权清算中心（Copyright Clearance Center，222 Rosewood Drive, Danvers, MA 01923，(978) 750-8400，传真 (978) 646-8600）支付相应的每册费用获得授权外，任何人不得以任何形式或手段（包括电子、机械、影印、录制、扫描或其他方式）复制、存储在检索系统中或传播本出版物，但 1976 年美国版权法第 107 节或第 108 节允许的情况除外。向出版商申请许可的请求应寄送至 John Wiley & Sons, Inc., 111 River Street, Hoboken, NJ 07030, (201) 748-6011, 传真 (201) 748-6008 的权限部门，或在线访问 http://www.wiley.com/go/permissions。

责任限制/保证免责声明：出版商和作者对本作品内容的准确性或完整性不做任何陈述或担保，并特此明确否认所有担保，包括但不限于对特定用途适销性的担保。销售或推广材料不得创建或延伸任何担保。此处包含的建议和策略可能不适合每种情况。出售本作品时，默认出版商不提供法律、会计或其他专业服务。如需专业协助，应寻求合格专业人士的服务。出版商和作者均不应对由此产生的损害负责。本作品中将某个组织或网站作为引用和/或潜在的进一步信息来源进行提及，并不意味着作者或出版商认可该组织或网站可能提供的信息或可能提出的建议。此外，读者应注意，本书中列出的互联网网站在本书撰写时和阅读时之间可能已更改或消失。

有关我们其他产品和服务的一般信息，请在美国境内联系我们的客户关怀部，电话 (877) 762-2974，美国境外电话 (317) 572-3993，或传真 (317) 572-4002。

Wiley 还以多种电子格式出版其图书。印刷版中出现的一些内容可能在电子书中不可用。

国会图书馆控制号：2010926847

商标：Wiley、Wiley 标志、Wrox、Wrox 标志、Wrox Programmer to Programmer 及相关商业外观是 John Wiley & Sons, Inc. 及/或其附属公司在美国和其他国家/地区的商标或注册商标，未经书面许可不得使用。iPhone 是 Apple, Inc. 的注册商标。所有其他商标均为其各自所有者的财产。Wiley Publishing, Inc. 与本书中提及的任何产品或供应商均无关联。

## 关于作者

![](img/8b5a616556444d23bb432b7d662a9d57_8_0.png)

**WALLACE B. (WALLY) MCCLURE** 于 1990 年从乔治亚理工学院（Georgia Tech）获得电气工程理学学士学位。他继续在那里深造，于 1991 年获得同一领域的硕士学位。从那时起，他曾为 The 和 Lucent Technologies 等公司进行咨询和开发。产品和服务包括使用 ASP、ADO、XML 和 SQL Server 以及 Microsoft .NET Framework 中的众多应用程序。Wally 撰写过关于架构、ADO.NET 和 SQL Server、AJAX 以及使用 Mono/MonoTouch 进行 iPhone 编程的书籍。Wally 专注于构建拥有大量用户和大量数据的应用程序。他是 Microsoft MVP 和 ASPInsider，也是 Scalable Development, Inc. 的合伙人。您可以在 www.morewally.com 阅读 Wally 的博客。Wally 已婚并有两个孩子。不编写软件时，他打高尔夫球、锻炼身体并与家人共度时光。

![](img/8b5a616556444d23bb432b7d662a9d57_8_1.png)

**MARTIN BOWLING** 是 27 Creative 的创始人/总裁，该公司位于西弗吉尼亚州查尔斯顿，是一家互联网营销和移动开发咨询公司。Martin 因其互联网营销才华而受到认可，为许多财富 500 强公司和美国一些顶尖教育机构提供咨询。Martin 作为演讲者、研讨会领导者和顾问备受追捧，涉及的主题从社交媒体营销到应用程序开发不等。他目前专注于几个项目，将他众多的热情结合起来，与领先的社交媒体营销和 SEO 公司 Search & Social 合作，构建一个平台，为中小型企业提供可扩展的 SEO 和社交媒体营销。他的项目 Tweetaching.com 将移动开发、社交媒体和户外活动结合在一起，让地理缓存爱好者在外出时可以轻松地与朋友和家人分享他们的发现。Martin 继续寻找新的方法，将社交媒体与移动开发相结合，为用户提供丰富的体验，并为他合作的公司带来最大的投资回报率。他与妻子住在西弗吉尼亚州查尔斯顿。他的黑色拉布拉多犬 Brewski 在他编程时陪伴着他。Martin 喜欢美食和精酿啤酒。可以通过 www.martinbowling.com 联系他，他偶尔会在那里写博客。如需更近距离地了解 Martin，请在 Twitter 上关注他 http://twitter.com/MartinBowling。

![](img/8b5a616556444d23bb432b7d662a9d57_8_2.png)

**CRAIG DUNN** 自 2001 年起一直在澳大利亚和加拿大使用 .NET Framework 进行开发，项目涵盖从互联网银行到仓库自动化系统（包括构建多语言网站的一段时间）。他自 2009 年 8 月 MonoTouch 早期测试版起就参与其中，在 http://conceptdev.blogspot.com 上发布教程，并制作了 MIX10 iPhone 会议日程应用程序（与 Chris Hardy 合作），用于微软在拉斯维加斯举办的 2010 年 MIX 会议。Craig 也是排队购买 iPad 的第 15 个人。
