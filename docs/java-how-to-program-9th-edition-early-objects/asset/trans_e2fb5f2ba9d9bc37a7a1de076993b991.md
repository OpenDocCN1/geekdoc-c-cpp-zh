

请仔细按照您所在平台的说明下载并安装软件。下载可从以下网址获取：

dev.mysql.com/downloads/mysql/

您还需要安装 MySQL Connector/J（J 代表 Java），它允许程序使用 JDBC 与 MySQL 交互。MySQL Connector/J 可从以下网址下载：

dev.mysql.com/downloads/connector/j/

撰写本文时，MySQL Connector/J 的当前公开发布版本为 5.1.14。Connector/J 的文档位于

dev.mysql.com/doc/refman/5.5/en/connector-j.html

要安装 MySQL Connector/J，请仔细按照以下网址的安装说明操作：

dev.mysql.com/doc/refman/5.5/en/connector-j-installing.html

我们不建议修改系统的 CLASSPATH 环境变量，该变量在安装说明中有讨论。相反，我们将向您展示如何在执行应用程序时通过命令行选项指定 MySQL Connector/J。

## Java IDE 资源包

您的讲师可能已通过校园书店订购了随附 Java IDE 资源包的 *Java 程序设计，第 9 版* 值装版。该资源包包含适用于 Windows® 的 Java™ SE 开发工具包 6 (JDK 6) 的 CD 或 DVD 版本、适用于 Windows® 的 Eclipse™ IDE、NetBeans™ IDE、jGRASP™ IDE、DrJava IDE、BlueJ IDE 以及适用于 Windows® 的 TextPad® 文本编辑器。这些 IDE 的免费版本也可从以下网站下载：

- *JDK 6*: www.oracle.com/technetwork/java/javase/downloads/
- *Eclipse IDE*: eclipse.org/downloads/
- *NetBeans IDE*: netbeans.org/downloads/
- *jGRASP IDE*: spider.eng.auburn.edu/user-cgi/grasp/grasp.p1?dl=download_jgrasp.html
- *DrJava IDE*: drjava.org
- *BlueJ IDE*: www.bluej.org/download/download.html
- *TextPad 文本编辑器* (评估版): www.textpad.com/download/

## 获取代码示例

*Java 程序设计，第 9 版* 的示例可从以下网址下载：

www.deitel.com/books/jhtp9/

如果您尚未在我们的网站注册，请访问 www.deitel.com，然后单击页面左上角徽标下方的 **注册** 链接。填写您的信息。注册免费，我们不会与任何人共享您的信息。除非您单独注册我们的免费 *Deitel® Buzz Online* 电子邮件通讯（网址：www.deitel.com/newsletter/subscribe.html），否则我们只会向您发送账户管理电子邮件。在网站注册后，您将收到一封包含验证码的确认电子邮件。单击确认电子邮件中的链接以完成注册。配置您的电子邮件客户端以允许来自 deitel.com 的电子邮件，以确保确认邮件不会被过滤为垃圾邮件。

接下来，访问 www.deitel.com，使用页面左上角徽标下方的 登录 链接登录。访问 www.deitel.com/books/jhtp9/。您将在“下载代码示例和其他注册用户高级内容”标题下找到下载示例的链接。记下您选择保存 ZIP 文件的计算机位置。

我们假设示例位于计算机上的 C:\Examples。使用 WinZip (www.winzip.com) 等工具或操作系统的内置功能提取 Examples.zip 的内容。

## 设置 PATH 环境变量

计算机上的 PATH 环境变量指定计算机在查找应用程序时搜索哪些目录，例如使您能够编译和运行 Java 应用程序的应用程序（分别称为 javac 和 java）。请仔细按照您所在平台的 Java 安装说明操作，以确保正确设置 PATH 环境变量。

如果未正确设置 PATH 变量，在使用 JDK 工具时，您将收到类似以下的消息：

```
'java' is not recognized as an internal or external command,
operable program or batch file.
```

在这种情况下，请返回设置 PATH 的安装说明并重新检查您的步骤。如果您下载了较新版本的 JDK，可能需要更改 PATH 变量中 JDK 安装目录的名称。

## 设置 CLASSPATH 环境变量

如果您尝试运行 Java 程序并收到类似以下的消息：

```
Exception in thread "main" java.lang.NoClassDefFoundError: YourClass
```

则您的系统中存在必须修改的 CLASSPATH 环境变量。要修复上述错误，请按照设置 PATH 环境变量的步骤找到 CLASSPATH 变量，然后编辑变量的值以包含本地目录（通常表示为点 (.)）。在 Windows 上，在 CLASSPATH 值的开头添加

```
.;
```

（这些字符前后不得有空格）。在其他平台上，将分号替换为相应的路径分隔符字符——通常是冒号 (:)。

## Java 的 Nimbus 外观

Java 捆绑了一个名为 Nimbus 的优雅跨平台外观。对于带有图形用户界面的程序，我们已将系统配置为使用 Nimbus 作为默认外观。

要将 Nimbus 设置为所有 Java 应用程序的默认值，您必须在 JDK 安装文件夹和 JRE 安装文件夹的 lib 文件夹中创建一个名为 swing.properties 的文本文件。在文件中放置以下代码行：

```
swing.defaultlaf=com.sun.java.swing.plaf.nimbus.NimbusLookAndFeel
```

有关查找这些安装文件夹的更多信息，请访问 java.sun.com/javase/6/webnotes/install/index.html。[注意：除了独立的 JRE 之外，JDK 安装文件夹中还有一个嵌套的 JRE。如果您使用依赖于 JDK 的 IDE（例如 NetBeans），您可能还需要将 swing.properties 文件放在嵌套 jre 文件夹的 lib 文件夹中。]

您现在已准备好开始使用 *Java 程序设计，第 9 版* 学习 Java。希望您喜欢这本书！

## 计算机和 Java 简介

![](img/7bdfb16b216e105fe58410de9f72b932_38_0.png)

> > 人仍然是所有计算机中最非凡的。
> > ——约翰·F·肯尼迪

> > 好的设计就是好的商业。
> > ——托马斯·J·沃森，IBM 创始人

> > 多么美好啊，无人需要等待片刻就能开始改善世界。
> > ——安妮·弗兰克

### 目标

- 计算机领域令人兴奋的最新进展。
- 计算机硬件、软件和网络基础知识。
- 数据层次结构。
- 不同类型的编程语言。
- 基本对象技术概念。
- 互联网和 Web 的重要性。
- 典型的 Java 编程开发环境。
- 测试驱动 Java 应用程序。
- 一些关键的最新软件技术。
- 计算机如何帮助您产生影响。

- 1.1 简介
- 1.2 计算机：硬件和软件
- 1.3 数据层次结构
- 1.4 计算机组成
- 1.5 机器语言、汇编语言和高级语言
- 1.6 对象技术简介
- 1.7 操作系统
- 1.8 编程语言
- 1.9 Java 和典型的 Java 开发环境
- 1.10 测试驱动 Java 应用程序
- 1.11 Web 2.0：走向社交
- 1.12 软件技术
- 1.13 跟上信息技术的步伐
- 1.14 总结
- 自测练习 | 自测练习答案 | 练习 | 产生影响 | 产生影响资源

### 1.1 简介

欢迎使用 Java——世界上使用最广泛的计算机编程语言。您已经熟悉计算机执行的强大任务。使用本教材，您将编写指令来命令计算机执行此类任务。软件（即您编写的指令）控制硬件（即计算机）。您将学习面向对象编程——当今的关键编程方法。您将在本教材中创建并使用许多软件对象。Java 是满足许多组织企业编程需求的首选语言。Java 也已成为实现基于互联网的应用程序以及通过网络通信的设备软件的首选语言。目前正在使用的通用计算机超过十亿台，此外还有数十亿台 Java 支持的手机、智能手机和手持设备（如平板电脑）。根据 eMarketer 的一项研究，移动互联网用户数量将在 2013 年达到约 1.34 亿。其他研究预测，智能手机销量将在 2011 年超过个人电脑销量，平板电脑销量将在 2015 年占所有个人电脑销量的 20% 以上。到 2014 年，智能手机应用市场预计将超过 400 亿美元，这为移动应用编程创造了重大机遇。

### Java 版本：SE、EE 和 ME

Java 发展如此之快，以至于《Java 程序设计》第九版——基于 Java 标准版 6 (Java SE 6) 并包含 Java SE 7 新功能的可选模块——在第一版出版仅 14 年后就发布了。Java 用于如此广泛的应用领域，因此还有另外两个版本。Java 企业版 (Java EE) 面向开发大规模、分布式操作应用程序和基于 Web 的应用程序。在过去，大多数计算机应用程序运行在“独立”计算机上（comput

- 1. www.circled.com/posts/mobile_internet_users_to_reach_134_million_by_2013/
- 2. www.pcworld.com/article/1713880/more_smartphones_than_desktop_pcs_by_2011.html.
- 3. www.forrester.com/ER/Press/Release/0,1769,1340,00.html.
- 4. Inc., 2010 年 12 月/2011 年 1 月，第 116–123 页。

