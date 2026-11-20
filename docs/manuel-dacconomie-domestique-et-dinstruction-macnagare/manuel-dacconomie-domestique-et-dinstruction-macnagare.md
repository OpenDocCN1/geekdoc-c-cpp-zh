# 家庭经济与家政指导手册


此培训工具包专为信息技术 (IT) 专业人员设计，他们支持或计划支持 Microsoft SQL Server 2012 数据库，并且也计划参加考试 70-462，“管理 Microsoft SQL Server 2012 数据库”。假设在您开始使用此工具包之前，您已对 SQL Server 2012 有扎实的基础级理解，并已在候选版本之一或发布到制造 (RTM) 版本中广泛使用过该产品。虽然本书可帮助您准备 70-462 考试，但您应将其视为考试准备计划的一部分。您需要具有 SQL Server 2012 的有意义的实际经验才能通过此考试。

此培训工具包和考试 70-462 中涵盖的材料与 SQL Server 2012 中的技术相关。此培训工具包中的主题涵盖了您参加考试所需了解的内容，如考试的“技能衡量”选项卡中所述，该选项卡可在 http://www.microsoft.com/learning/en/us/exam.aspx?ID=70-462&locale=en-us#tab2 上查看。

使用此培训工具包，您将学习如何执行以下操作：

- 安装和配置 SQL Server 2012
- 管理 SQL Server 实例和数据库
- 优化和故障排除 SQL Server 2012
- 管理 SQL Server 2012 数据
- 实现实例和数据库安全性
- 实现高可用性

请参阅本书前面的目标映射页面，了解本书中每个考试目标的涵盖位置。

## 系统要求

以下是计算机需要满足的最低系统要求，以完成本书中的练习并运行随附光盘。为最大限度地减少为此培训工具包配置物理计算机所需的时间和费用，建议您使用 Hyper-V，它是 Windows Server 2008、Windows Server 2008 R2、Windows Server 2012 和某些版本的 Windows 8 的一项功能。您可以使用其他虚拟化软件，但说明是假设您使用支持将 64 位操作系统托管为虚拟机的解决方案编写的。

### 硬件要求

本部分介绍了 Hyper-V 的硬件要求、如果您不使用虚拟化软件的硬件要求以及软件要求。

#### 虚拟化硬件要求

如果您选择使用虚拟化软件，则只需一台物理计算机即可执行本书中的练习。该物理主机计算机必须满足以下最低硬件要求：

- x64 处理器，包含硬件辅助虚拟化 (AMD-V 或 Intel VT) 和硬件数据执行保护。(在 AMD 系统中，数据执行保护功能称为不执行或 NX 位。在 Intel 系统中，此功能称为执行禁用或 XD 位)。这些功能还必须在 BIOS 中启用。(注意：您可以在没有 Intel-VT 或 AMD-V 的情况下运行 Windows Virtual PC。)
- 8.0 GB RAM。
- 如果您使用差分虚拟硬盘，则需要 80 GB 可用硬盘空间。
- DVD-ROM 驱动器。
- Internet 连接。

#### 物理硬件要求

如果您选择使用物理计算机而不是虚拟化软件，请使用以下列表来满足本书中练习的最低硬件要求：

- 六台个人计算机，每台配备 1.4-GHz 64 位处理器、最小 2 GB RAM、50 GB 硬盘驱动器、网卡、显卡和 DVD-ROM 驱动器。
- 所有六台计算机必须连接到同一网络。

### 软件要求

完成练习所需的软件如下：

- Windows Server 2008 R2 您可以在 Microsoft 下载中心下载 Windows Server 2008 R2 的评估版 http://www.microsoft.com/downloads/
- SQL Server 2012 您可以在 Microsoft 下载中心下载 SQL Server 2012 的评估版 http://www.microsoft.com/downloads/。
- AdventureWorks2012 和 AdventureWorksDW2012 数据库 这些可以通过本书的随附内容页面获取 http://go.microsoft.com/FWLink/?LinkId=251256。

## 练习设置说明

本部分包含设置域控制器 (DC)、SQL-A、SQL-B、SQL-C、SQL-D 和 SQL-Core 计算机的简略说明，这些计算机用于本培训工具包所有章节中的练习。要执行这些练习，请先使用默认配置安装带有服务包 1 的 Windows Server 2008 R2 Enterprise 版，并将管理员密码设置为 Pa$$w0rd。对于服务器 SQL-Core，请在默认服务器核心配置中安装带有服务包 1 的 Windows Server 2008 R2 Enterprise 版，并将管理员密码设置为 Pa$$w0rd。

> **重要：需要下载所需软件**
> 在开始准备练习计算机之前，您必须拥有带有服务包 1 的 Windows Server 2008 R2 Enterprise 版副本（作为 .iso 文件或 DVD）。

### 准备用作 Windows Server 2008 R2 域控制器的计算机

1. 使用 Administrator 帐户和密码 Pa$$w0rd，登录到已安装带有服务包 1 的 Windows Server 2008 R2 的第一台计算机。

2. 打开提升的命令提示符并发出以下命令：

   Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.10

3. 输入以下命令：

   netdom renamecomputer %computername% /newname:DC

4. 重新启动计算机并再次登录，使用 Administrator 帐户。

5. 单击“开始”。在“搜索程序和文件”文本框中，键入以下内容：

   Dcpromo.

6. 当 Active Directory 域服务安装向导启动时，单击“下一步”两次。

7. 在“选择部署配置”页面上，选择“在新林中创建新域”，然后单击“下一步”。

8. 在“命名林根域”页面上，输入 Contoso.com，然后单击“下一步”。

9. 在“林功能级别”页面上，将林功能级别设置为 Windows Server 2008 R2，然后单击“下一步”。

10. 在“设置域功能级别”页面上，确保已设置 Windows Server 2008 R2，然后单击“下一步”。

11. 在“其他域控制器选项”页面上，确保已选择 DNS 服务器选项，然后单击“下一步”。当出现无法创建 DNS 服务器委派的警告时，当被问及是否要继续时，单击“是”。

12. 接受数据库、日志文件和 SYSVOL 位置的默认设置，然后单击“下一步”。

13. 在“目录服务还原模式管理员密码”对话框中，输入密码 Pa$$w0rd 两次，然后单击“下一步”。

14. 在“摘要”页面上，单击“下一步”以开始在计算机 DC 上安装 Active Directory 域服务 (AD DS)。向导完成后，单击“完成”。出现提示时，单击“立即重新启动”以重新启动计算机 DC。

### 准备 AD DS

1. 使用 Administrator 帐户登录到服务器 DC。

2. 使用 Active Directory 用户和计算机，在 Users 容器中创建名为 Kim_Akers 的用户帐户，并为该帐户分配密码 Pa$$w0rd。将密码配置为永不过期。将此用户帐户添加到 Enterprise Admins、Domain Admins 和 Schema Admins 组。

3. 打开 DNS 控制台，为子网 10.10.10.x 创建主反向查找区。确保该区域存储在 AD 内，并复制到林中域控制器上运行的所有 DNS 服务器。

### 准备成员服务器并将其加入域

1. 确保计算机 DC 已打开并连接到第二台计算机所连接的网络或虚拟网络。

2. 使用 Administrator 帐户和密码 Pa$$w0rd，登录到已安装带有服务包 1 的 Windows Server 2008 R2 的第二台计算机。

3. 打开提升的命令提示符并发出以下命令：

   Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.20
   Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

4. 输入以下命令：

   netdom renamecomputer %computername% /newname:SQL-A

5. 重新启动计算机，然后再次登录，使用 Administrator 帐户。





- 6. 从提升的命令提示符中，发出以下命令：
netdom join SQL-A /domain:contoso.com

- 7. 重新启动计算机。当计算机重新启动时，以 contoso\Administrator 身份登录，然后关闭计算机。

## 准备第二个成员服务器并将其加入域

- 1. 确保计算机 DC 已打开并连接到第二台计算机所连接的网络或虚拟网络。

- 2. 使用 Administrator 帐户和密码 Pa$$w0rd，登录到已安装 Windows Server 2008 R2 Service Pack 1 的第三台计算机。

- 3. 打开提升的命令提示符并发出以下命令：
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.30
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. 输入以下命令：
netdom renamecomputer %computername% /newname:SQL-B

- 5. 重新启动计算机，然后再次使用 Administrator 帐户登录。

- 6. 从提升的命令提示符中，发出以下命令：
netdom join SQL-B /domain:contoso.com

- 7. 重新启动计算机。当计算机重新启动时，以 contoso\Administrator 身份登录。关闭计算机。

## 准备第三个成员服务器并将其加入域

- 1. 确保计算机 DC 已打开并连接到第二台计算机所连接的网络或虚拟网络。

- 2. 使用 Administrator 帐户和密码 Pa$$w0rd，登录到已安装 Windows Server 2008 R2 Service Pack 1 的第三台计算机。

- 3. 打开提升的命令提示符并发出以下命令：
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.40
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. 输入以下命令：
netdom renamecomputer %computername% /newname:SQL-C

- 5. 重新启动计算机，然后再次使用 Administrator 帐户登录。

- 6. 从提升的命令提示符中，发出以下命令：
netdom join SQL-C /domain:contoso.com

- 7. 重新启动计算机。当计算机重新启动时，以 contoso\Administrator 身份登录。关闭计算机。

## 准备第四个成员服务器并将其加入域

- 1. 确保计算机 DC 已打开并连接到第二台计算机所连接的网络或虚拟网络。

- 2. 使用 Administrator 帐户和密码 Pa$$w0rd，登录到已安装 Windows Server 2008 R2 Service Pack 1 的第三台计算机。

- 3. 打开提升的命令提示符并发出以下命令：
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.50
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. 输入以下命令：
netdom renamecomputer %computername% /newname:SQL-D

- 5. 重新启动计算机，然后再次使用 Administrator 帐户登录。

- 6. 从提升的命令提示符中，发出以下命令：
netdom join SQL-D /domain:contoso.com

- 7. 重新启动计算机。当计算机重新启动时，以 contoso\Administrator 身份登录。关闭计算机。

## 准备运行服务器核心安装选项的计算机并将其加入域

- 1. 确保计算机 DC 已打开并连接到第二台计算机所连接的网络或虚拟网络。

- 2. 使用 Administrator 帐户和密码 Pa$$w0rd，登录到已在服务器核心配置中安装 Windows Server 2008 R2 Service Pack 1 的计算机。

- 3. 从 Administrator 命令提示符中，输入以下命令：
Netsh interface ipv4 set address "Local Area Connection" static 10.10.10.40
Netsh interface ipv4 set dnsservers "Local Area Connection" static 10.10.10.10 primary

- 4. 输入以下命令以配置计算机名称：
netdom renamecomputer %computername% /newname=SQL-CORE

- 5. 输入以下命令以重新启动计算机：
Shutdown /r /t 5

- 6. 重新启动计算机并使用 Administrator 帐户重新登录。

- 7. 输入以下命令以将计算机加入域：
netdom join SQL-CORE /domain:contoso.com

- 8. 输入以下命令以重新启动计算机：
Shutdown /r /t 5

- 9. 重新启动计算机。当计算机重新启动时，以 contoso\Administrator 身份登录。
使用以下命令关闭计算机：
Shutdown /s /t 5

## 使用伴随光盘

本培训套件随附一张伴随光盘。伴随光盘包含以下内容：

- 练习测试 你可以通过使用可根据需要自定义的电子练习测试来加强对本培训套件所涵盖主题的理解。你可以使用从 200 道练习考试题目池中创建的测试来为 70-462 认证考试进行练习，这些测试提供了许多模拟考试，帮助你准备认证考试。这些问题并非来自考试；它们仅用于练习和准备。

- 电子书 本书附带电子版（eBook），以便你不想随身携带印刷版书籍时使用。

> 注意 示例 SQL Server 2012 数据库
> 本书中的练习依赖于两个示例数据库：AdventureWorks2012 和 AdventureWorksDW2012。你可以从本书的随附内容页面下载这些数据库供你使用：http://go.microsoft.com/FWLink/?LinkID=251256。

### 如何安装练习测试

若要将练习测试软件从伴随光盘安装到硬盘，请执行以下步骤：

- 1. 将伴随光盘插入 CD 驱动器并接受许可协议。将出现 CD 菜单。

**注意 如果 CD 菜单未出现**
如果 CD 菜单或许可协议未出现，则你的计算机上可能已禁用 AutoRun。请参阅光盘上的 Readme.txt 文件以获取替代安装说明。

- 2. 单击“练习测试”，然后按照屏幕上的说明操作。

### 如何使用练习测试

若要启动练习测试软件，请执行以下步骤：

- 1. 单击“开始”，依次指向“所有程序”，然后选择 Microsoft Press Training Kit Exam Prep。

将出现一个窗口，显示计算机上安装的所有 Microsoft Press 培训套件考试准备套件。

- 2. 双击要使用的练习测试。

启动练习测试时，你可以选择在认证模式、学习模式或自定义模式下参加测试：

- **认证模式** 与参加认证考试的体验非常相似。测试包含固定数量的问题。测试是计时的，你无法暂停和重新启动计时器。

- **学习模式** 创建一个不计时的测试，在回答每个问题后，你可以查看正确答案和解释。

- **自定义模式** 让你完全控制测试选项，以便按喜好自定义。

在所有模式下，参加测试时的用户界面基本相同，但根据模式不同，启用或禁用的选项也不同。

在查看单个练习测试问题的答案时，将提供“参考”部分，列出在培训套件中可以找到与该问题相关的信息的位置，并提供指向其他信息源的链接。单击“测试结果”对整个练习测试进行评分后，你可以单击“学习计划”选项卡，查看每个目标的参考列表。

## 如何卸载练习测试

若要卸载培训套件的练习测试软件，请使用 Windows 控制面板中的“程序和功能”选项。

## 致谢

一本书的制作人员远多于封面上列出的作者姓名。我们谨向以下人员表示感谢，感谢他们为将本书交到你手中所做的所有工作：Karen Szall、bob Taylor、Carol Whitney、Kerin Forsyth 和 Lucie Haskins。

## 勘误与图书支持

我们已竭力确保本书及其随附内容的准确性。自本书出版以来报告的任何错误均列于我们的 Microsoft Press 网站 oreilly.com 上：

http://go.microsoft.com/FWLink/?Linkid=251255

如果你发现未列出的错误，可以通过同一页面向我们报告。

如果你需要其他支持，请发送电子邮件至 Microsoft Press 图书支持 mspinput@microsoft.com。

请注意，上述地址不提供 Microsoft 软件的产品支持。

## 我们希望听取你的意见

在 Microsoft Press，你的满意度是我们的首要任务，你的反馈是我们最宝贵的资产。请在以下网址告诉我们你对本书的看法：

http://www.microsoft.com/learning/booksurvey

调查问卷很简短，我们会阅读你的每一条评论和建议。提前感谢你的反馈！

## 保持联系

让我们继续交流！我们在 Twitter 上：http://twitter.com/MicrosoftPress。





## 准备考试

Microsoft 认证考试是构建简历并让世界了解您专业水平的绝佳方式。认证考试验证您的工作经验和产品知识。虽然没有什么可以替代工作经验，但通过学习和动手实践进行准备可以帮助您备考。我们建议您使用可用的学习材料和课程相结合的方式来完善您的考试准备计划。例如，您可以使用培训套件和另一本学习指南进行“在家”准备，并参加 Microsoft 官方课程以获得课堂体验。选择您认为最适合您的组合。

**注意 通过考试**

花一分钟（好吧，一分零二秒）时间观看“通过 Microsoft 考试”视频 http://www.youtube.com/watch?v=Jp5qg2NhgZ0&feature=youtu.be。这是真的。真的！

## 规划和安装 SQL Server 2012

### 本章考试目标：

- 规划安装。
- 安装 SQL Server 和相关服务。

正确部署 Microsoft SQL Server 2012 可以帮助您避免部署生命周期后期出现大量问题。在某个时间点，大多数组织都曾感到受到限制，因为当时做出的决定看似无害，但从长远来看，限制了 SQL Server 部署继续满足组织需求的能力。在本章中，您将了解如何规划 SQL Server 2012 部署以及准备服务器和基础设施来托管 SQL Server 2012。您还将了解如何在运行传统和 Server Core 操作系统选项的计算机上部署 SQL Server 2012，包括如何部署特定功能，例如 SQL Server Integration Services (SSIS)。

> **重要**
> **您是否已读第 xxvi 页？**
> 它包含有关通过考试所需技能的宝贵信息。

### 本章课程：

- 课程 1：规划您的安装 2
- 课程 2：安装 SQL Server 和相关服务 26

### 开始之前

要完成本章的课程，请确保您已完成本书介绍中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。

本章不需要其他配置。

### 课程 1：规划您的安装

在本课中，您将学习如何评估给定的一组安装要求，确定适当的部署计划，并确定用于运行 SQL Server 2012 的适当硬件。您将学习如何规划在 Windows Server 2008 R2 SP1 的 Server Core 版本上安装 SQL Server 2012，并了解如何执行初始性能基准测试。

### 完成本课后，您将能够：

- 评估安装要求。
- 设计 SQL Server 及其组件的安装。
- 规划容量。
- 确定硬件要求。
- 为新数据库设计存储。
- 为报告目的配置待机数据库。
- 规划 Server Core 模式安装。
- 执行初始性能基准测试。

预计课程时间：60 分钟

### 评估安装要求

在评估安装要求时，您必须根据组织的安装需求以及支持该部署所需的操作系统和硬件配置，确定哪些 SQL Server 2012 功能是必需的。例如，如果您只需要支持八个处理器内核、数据库镜像和 SQL Server 导入和导出向导，SQL Server 2012 标准版可能合适。如果您的组织需要超过 16 个处理器内核，则必须部署 SQL Server 2012 企业版。

### 更多信息 按版本划分的全面功能

在本书讨论每个功能时，都会列出支持该功能的版本。与其重印许多页的功能表，不如在以下文档中查看每个版本 SQL Server 2012 的可用功能综合列表：http://msdn.microsoft.com/en-us/library/cc645993(v=SQL.110).aspx。

### 操作系统要求

您用于部署 SQL Server 2012 的操作系统将取决于您选择安装的 SQL Server 2012 版本。Windows Server 2008 R2 SP1 是一种 x64 位操作系统，支持所有版本的 SQL Server 2012。Windows Vista SP2 x86 是一种 32 位操作系统，仅支持 SQL Server 2012 开发者版和 SQL Server 2012 Express 版的 x86 版本。SQL Server 2012 的不同版本及其可运行的操作系统列于表 1-1 中。

### 表 1-1 操作系统要求

| SQL Server 2012 版本 | 操作系统 |
| :--- | :--- |
| SQL Server 2012 x64 企业版、商业智能版和 Web 版 | Windows Server 2008 R2 SP1 数据中心版、企业版、标准版和 Web 版<br>Windows Server 2008 SP2 数据中心版、企业版、标准版和 Web 版 |
| SQL Server 2012 x86 企业版、商业智能版和 Web 版 | Windows Server 2008 R2 SP1 数据中心版、企业版、标准版和 Web 版<br>Windows Server 2008 (x64 和 x86) SP2 数据中心版、企业版、标准版和 Web 版 |
| SQL Server 2012 x64 标准版 | Windows Server 2008 R2 SP1 数据中心版、企业版、标准版、基础版和 Web 版<br>Windows Server 2008 SP2 数据中心版、企业版、标准版和 Web 版<br>Windows 7 SP1 x64 旗舰版、企业版和专业版<br>Windows Vista SP2 x64 旗舰版、企业版和商业版 |
| SQL Server 2012 x86 标准版 | Windows Server 2008 R2 SP1 数据中心版、企业版、标准版、基础版和 Web 版<br>Windows Server 2008 (x64 和 x86) SP2 数据中心版、企业版、标准版和 Web 版<br>Windows 7 SP1 (x64 和 x86) 旗舰版、企业版和专业版<br>Windows Vista SP2 (x64 和 x86) 旗舰版、企业版和商业版 |
| SQL Server 2012 x64 开发者版、Express 版、Express with Tools 版和 Express with Advanced Services 版 | Windows Server 2008 R2 SP1 数据中心版、企业版、标准版、基础版和 Web 版<br>Windows Server 2008 (x64) SP2 数据中心版、企业版、标准版和 Web 版<br>Windows 7 SP1 (x64) 旗舰版、企业版、专业版、家庭高级版和家庭基础版<br>Windows Vista SP2 (x64) 旗舰版、企业版、商业版、家庭高级版和家庭基础版 |
| SQL Server 2012 x86 开发者版、Express 版、Express with Tools 版和 Express with Advanced Services 版 | Windows Server 2008 R2 SP1 数据中心版、企业版、标准版、基础版和 Web 版<br>Windows Server 2008 (x64 和 x86) SP2 数据中心版、企业版、标准版和 Web 版<br>Windows 7 SP1 (x64 和 x86) 旗舰版、企业版、专业版、家庭高级版和家庭基础版<br>Windows Vista SP2 (x64 和 x86) 旗舰版、企业版、商业版、家庭高级版和家庭基础版 |

2012 年，SQL Server 2012 和 Windows Server 2012 都将发布。SQL Server 2012 将率先发布。在某个时间点，Microsoft 将更新 70-462 考试，以反映产品与这些操作系统的配合使用。请留意本章中引用的 MSDN 页面链接，因为它们将定期更新，以反映服务器和客户端操作系统上 SQL Server 2012 当前支持的操作系统配置。

### 处理器和 RAM 要求

了解处理器和 RAM 要求在为 SQL Server 配置硬件时很有帮助。在为虚拟机配置适当资源级别时也很有用。虽然您可以使用最低处理器和 RAM 部署 SQL Server 2012，但这样做很可能会导致性能问题。SQL Server 2012 64 位版和 32 位版在最低要求方面的主要区别在于各版本支持的处理器。SQL Server 2012 企业版、SQL Server 2012 商业智能版、SQL Server 2012 标准版、SQL Server 2012 开发者版和 SQL Server 2012 Web 版（64 位）都具有以下硬件要求：

- 处理器 需要 AMD Opteron、AMD Athlon 64、支持 Intel EM64T 的 Intel Xeon 或支持 EM64T 的 Intel Pentium IV。
- 最低处理器速度 最低为 1.4 GHz；推荐的处理器速度为 2.0 GHz 或更快。
- 最低 RAM 最低为 1 GB；推荐的 RAM 为 4 GB 或更多。

64 位 SQL Server 2012 Express 版、Express with Tools 版和 Express with Advanced Services 版与其他 64 位版本具有相同的处理器要求，但需要最低 512 MB 的 RAM 和推荐的 1 GB 或更多 RAM。

32 位 SQL Server 2012 企业版、SQL Server 2012 商业智能版、SQL Server 2012 标准版、SQL Server 2012 开发者版和 SQL Server 2012 Web 版具有以下硬件要求：

- 处理器 需要 Pentium III 兼容处理器或更新版本。
- 最低处理器速度 最低为 1.0 GHz；推荐的处理器速度为 2.0 GHz 或更快。
- 最低 RAM 最低为 1 GB；推荐的 RAM 为 4 GB 或更多。

在内存超过 3GB 的 32 位系统上，应使用 /3GB 或 /PAE 启动开关。

32 位 SQL Server 2012 Express 版、Express with Tools 版和 Express with Advanced Services 版与其他 32 位版本具有相同的处理器要求，但需要最低 512 MB 的 RAM 和推荐的 1 GB 或更多 RAM。





## 硬盘要求

SQL Server 2012 程序文件所需的存储空间量取决于您安装的功能。如果完全安装，功能占用的磁盘空间量列于表 1-2 中。

## 表 1-2 功能硬盘要求

| 功能 | 使用的磁盘空间 |
| :--- | :--- |
| Analysis Services and data files | 345 MB |
| Client Components | 1823 MB |
| Database Engine and data files, Replication, Full-Text Search, and Data Quality Services | 811 MB |
| Integration Services | 591 MB |
| Master Data Services | 243 MB |
| Reporting Services and Report Manager | 304 MB |

Windows Installer 在安装过程中使用系统驱动器上的临时文件。即使 SQL Server 功能安装在不同的卷上，安装过程在设置期间也会占用系统驱动器上至少 4 GB 的空间。SQL Server 2012 安装介质不包含 SQL Server Books Online (BOL)，可从 Microsoft 网站下载。下载后，BOL 大约占用 200 MB 的磁盘空间。

您可以在设置过程中配置功能的存储位置。图 1-1 显示了可在其中配置数据库引擎使用的目录和文件位置的对话框。

![](img/59f8a99a90772f125fba7c8bc5614a94_30_0.png)

## 图 1-1 数据库引擎目录配置

## 在域控制器上安装 SQL Server 2012

虽然 Microsoft 不建议在充当域控制器的计算机上安装 SQL Server 2012，但在以下限制条件下，可以部署 SQL 2012：

- 域控制器上的 SQL 服务帐户不能在本地服务帐户下运行。
- 不能将已安装 SQL Server 2012 的成员服务器提升为域控制器。
- 不能将已安装 SQL Server 2012 的域控制器降级为成员服务器。
- SQL Server 设置无法在只读域控制器 (RODC) 上创建安全组或预配 SQL Server 服务帐户。在这种情况下，设置将失败。

## 软件要求

SQL Server 设置安装一些先决软件功能。您必须获取并安装其他功能以部署 SQL Server 2012。SQL Server 2012 具有以下软件要求：

- **.NET 3.5 SP1** 数据库引擎、报表服务、复制、主数据服务、数据质量服务和 SQL Server Management Studio 所必需。SQL Server 设置不会安装它。
- **.NET 4.0** SQL Server 2012 所必需。SQL Server 设置会为除 SQL Server Express 以外的所有版本安装它，SQL Server Express 将尝试从 Microsoft 网站下载安装文件。
- **Windows PowerShell 2.0** SQL Server 2012 所必需。SQL Server 设置不会安装或启用它。
- **Internet Explorer 7 或更高版本** Microsoft 管理控制台 (MMC)、SQL Server Data Tools (SSDT)、报表服务的报表设计器功能以及 HTML 帮助所必需。它包含在 Windows Server 2008、Windows Server 2008 R2、Windows Vista 和 Windows 7 操作系统中。

更多信息：硬件和软件要求 您可以在 http://msdn.microsoft.com/library/ms143506(v=SQL.110).aspx 上了解有关 SQL Server 2012 硬件和软件要求的更多信息。

## 虚拟化要求

当 Hyper-V 运行在以下操作系统上时，Microsoft 完全支持在 Hyper-V 下作为虚拟机运行 SQL Server 2012：

- Windows Server 2008 SP2（标准版、企业版、数据中心版）
- Windows Server 2008 R2 SP1（标准版、企业版、数据中心版）

在传统部署上运行 SQL Server 2012 与在虚拟机中运行它之间的主要区别在于，Microsoft 建议在关闭虚拟机之前先关闭在虚拟机内运行的 SQL 2012 实例。

更多信息：虚拟化最佳实践 您可以在 http://sqlcat.com/sqlcat/b/whitepapers/archive/2008/10/03/running-sql-server-2008-in-a-hyper-v-environment-best-practices-and-performance-recommendations.aspx 上了解有关 SQL Server 虚拟化最佳实践的更多信息。

## 设计安装

在安装 SQL Server 2012 之前，您需要知道为了实现目标应安装哪些组件（称为功能）。安装 SQL Server 2012 时有两种类型的功能可用：实例功能和共享功能。实例功能可以并行运行，并且是 SQL Server 2012 每个实例单独的。SQL Server 2012 Enterprise 版中提供以下实例功能：

- **数据库引擎服务** 提供用于存储、处理和保护数据的核心服务；提供受控访问、快速事务处理和高可用性
- **SQL Server 复制** 允许将数据和数据库对象从一个数据库复制和分发到另一个数据库；支持数据库同步以保持一致性
- **用于搜索的全文和语义提取** 支持用于快速文本搜索的全文提取；支持用于关键短语和相似性搜索的语义提取
- **数据质量服务** 便于使用计算机辅助和交互式方法来管理数据源质量和完整性
- **分析服务** 支持联机分析处理 (OLAP) 和数据挖掘
- **报表服务 – 本机** 便于通过电子邮件和交互式 Web 格式创建、管理和分发报表

共享功能只需安装一次，并且在适当情况下可由单个服务器上的所有实例使用。共享功能如下：

- **报表服务 – SharePoint** 通过 SharePoint 集成报表查看和管理。
- **SharePoint 产品的报表服务外接程序** 提供管理和用户界面，允许 SharePoint 与 SQL Server 报表服务 (SSRS) 之间进行集成。
- **数据质量客户端** 与数据源质量和完整性服务进行交互。
- **SQL Server Data Tools** SQL Server 开发环境，以前称为商业智能开发工作室，是一个 Visual Studio 2010 外壳，可让您创建分析服务、集成服务和报表服务器项目。
- **客户端工具连接** 包括用于服务器和客户端之间通信的其他组件。
- **集成服务** 便于在数据存储之间移动、集成和转换数据。
- **客户端工具向后兼容** 包括 SQL 分布式管理对象、决策支持对象和数据转换服务，所有这些都是已停用或弃用的功能，可能需要用于向后兼容。
- **客户端工具软件开发工具包 (SDK)** 包括开发人员可以使用的资源。
- **文档组件** 安装帮助查看器，该查看器可以连接到在线库。您还可以配置帮助查看器从 Microsoft 网站下载 BOL，但 BOL 不包含在 SQL Server 2012 安装介质中。
- **管理工具 – 基本** 包括用于数据库引擎、SQLCMD、SQL Server PowerShell 和分布式重播管理工具的 SQL Server Management Studio 支持。
- **管理工具 – 完整** 包括用于报表服务、分析服务、集成服务、SQL Server Profiler、数据库优化顾问和 SQL Server 实用工具管理器的 SQL Server Management Studio 支持。
- **分布式重播控制器** 管理分布式重播客户端的操作。
- **分布式重播客户端** 使多个分布式重播客户端能够协同工作，以模拟针对 SQL Server 实例的工作负载。
- **SQL 客户端连接 SDK** 包括用于开发数据库应用程序的 SQL Server Native Client (ODBC/OLE DB) 软件开发工具包 (SDK)。
- **主数据服务** 提供跨组织集成独立系统数据的平台。

更多信息：SQL Server 2012 功能 您可以在 http://msdn.microsoft.com/en-us/library/cc645993(v=SQL.110).aspx 上了解每个版本支持的功能的更多信息。

## 规划纵向扩展与横向扩展基础知识

可扩展性决定了应用程序利用增加的资源来增加容量的程度。例如，一个在双处理器系统上能够轻松处理 10 个并发用户工作负载的应用程序，可能能够处理超过 100 个并发



如果应用程序能够良好扩展，用户可以舒适地在 20 处理器系统上运行。有些应用程序扩展性不佳，在功能越来越强大的平台上运行这些应用程序可能只会带来性能上的微小提升。应用程序是否能够良好扩展，通常取决于其创建方式，在某些情况下，数据库管理员无法通过增加硬件资源来提高容量。运行在 SQL Server 2012 上的应用程序增加容量有两种基本方法——纵向扩展和横向扩展：

- **纵向扩展** 涉及增加当前服务器的系统资源。例如，您可以添加更多且更快的处理器和更多 RAM 作为提高容量的方法。或者，您可以将现有数据库迁移到更新、更强大的服务器。

- **横向扩展** 使您能够通过使用多个 SQL 服务器来增加容量。横向扩展的几种方式包括配置对等复制和带有可读辅助副本的 AlwaysOn。

在确定是否应计划纵向扩展或横向扩展以增加容量时，需要考虑许多因素。在某些情况下，一台非常强大的服务器可能比多台性能较弱的服务器更昂贵。如果纯粹从财务角度考虑，横向扩展可能比升级到非常昂贵的高性能组件更好。横向扩展的缺点包括增加的操作系统和 SQL Server 许可成本。使用多台性能较弱且成本较低的服务器，也可能会在电力成本和托管更多服务器相关的成本上花费更多。

**更多信息 横向扩展 SQL Server**
您可以在 http://msdn.microsoft.com/en-us/library/ms345392.aspx 上了解有关横向扩展 SQL Server 的更多信息。

### 快速检查

- 纵向扩展和横向扩展的主要区别是什么？

### 快速检查答案

- 纵向扩展涉及通过将当前硬件升级到更强大的硬件来增加容量。横向扩展涉及通过部署更多服务器来增加容量。

## 收缩和增长数据库

配置数据库大小时，可以选择创建一个按需增长的小型数据库，也可以创建固定大小的数据库。使用固定数据库大小的优点是可以最大限度地减少文件碎片。使用固定数据库大小的缺点是，如果数据库随时间增长且分配给数据库的空间已满，可能会遇到问题。

您可以在数据库属性对话框的“常规”页上查看数据库的大小和可用空间，如图 1-2 所示。可以使用 sp_spaceused 存储过程来确定数据库大小和数据库上的可用空间，并显示表、索引视图或 Service Broker 队列的行数、保留的磁盘空间和已用磁盘空间。

![](img/59f8a99a90772f125fba7c8bc5614a94_35_0.png)

图 1-2 数据库可用空间

## 增加数据库大小

默认情况下，数据库文件在接近容量时会自动增长。您可以通过编辑数据库属性并配置图 1-3 中所示的自动增长设置来更改此设置。允许数据库自动增长的缺点是，增长可能导致文件碎片。文件碎片可能导致性能下降。配置数据库时，更好的技术是为数据库文件分配更多空间，因为这将最大限度地减少碎片。

您可以在数据库属性的“文件”页上手动增加数据库文件的大小，并使用此页增加数据库的初始大小。还可以使用 ALTER DATABASE 手动增加数据库的大小。例如，要增加 AdventureWorks2012 数据库的大小，请使用以下代码：

```
USE [master]
GO
ALTER DATABASE [AdventureWorks2012] MODIFY FILE
( NAME = N'AdventureWorks2012_Data', SIZE = 256000KB )
GO
```

![](img/59f8a99a90772f125fba7c8bc5614a94_36_0.png)

图 1-3 启用自动增长

## 减少数据库大小

当数据库配置为自动收缩时，数据库引擎会自动收缩具有可用空间的数据库。可以通过使用 ALTER DATABASE 语句或配置数据库选项来配置 AUTO_SHRINK 数据库选项，如图 1-4 所示。自动收缩会导致索引碎片化。如果从数据库中删除了大量数据并希望回收空间，从性能角度来看，手动收缩数据库然后重建索引通常比保持自动收缩开启更好。

![](img/59f8a99a90772f125fba7c8bc5614a94_36_1.png)

图 1-4 在数据库上配置自动收缩

收缩数据文件可以通过将文件末尾的数据页移动到文件前部附近的未使用空间来回收空间。当该过程在文件末尾回收了足够的可用空间时，文件末尾的未分配页可以返回到文件系统。不能使用更改文件大小的操作（例如 DBCC SHRINKFILE）将数据库缩小到小于最初创建时指定的大小或小于上一次指定的大小设置。例如，如果最初创建了一个大小为 500 MB 的数据库，并且它增长到了 1000 MB，那么即使删除数据库中的所有数据，也无法将数据库缩小到小于 500 MB。

要收缩数据库，必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。要使用 SQL Server Management Studio 收缩数据库，请执行以下步骤：

- 1. 展开“数据库”节点，然后右击要收缩的数据库。
- 2. 单击“任务”，单击“收缩”，然后单击“数据库”。这将打开图 1-5 中所示的“收缩数据库”对话框。该对话框显示可用空间和当前分配的空间。

![](img/59f8a99a90772f125fba7c8bc5614a94_37_0.png)

图 1-5 “收缩数据库”对话框

可以使用 DBCC SHRINKDATABASE 收缩数据库。例如，要收缩 AdventureWorks2012 数据库，请使用以下代码：

```
Use [AdventureWorks2012]
GO
DBCC SHRINKDATABASE (N'AdventureWorks2012' )
GO
```

## 为新数据库设计存储

为新数据库设计存储涉及关于硬件和数据库文件放置的决策。在为传统部署的计算机或作为虚拟机托管的计算机上的数据库提供存储硬件时，应考虑采用廉价磁盘冗余阵列（RAID）技术，以确保获得良好的容错性和性能增强组合。许多企业级 SQL 部署使用 RAID 1+0（镜像条带）或 RAID 0+1（条带镜像）。如果 SQL Server 2012 部署是虚拟化的，托管虚拟机的存储结构可能会使用其中一种冗余高性能磁盘技术。Windows Server 2008 和 Windows Server 2008 R2 操作系统支持软件 RAID 0、RAID 1 和 RAID 5，其中只有 RAID 1 和 RAID 5 提供容错功能。只有小型部署倾向于使用 Windows 操作系统内置的软件 RAID 选项。

在决定哪种存储技术将托管数据库文件后，必须决定如何设计数据库文件。SQL Server 2012 数据库使用三种类型的文件：

- **主数据文件** 主数据文件使用 .mdf 扩展名。这些文件包含数据库的启动信息以及指向数据库使用的其他文件的指针；数据和对象可以存储在这些文件中。每个数据库都有一个主数据文件，许多较小的数据库仅使用一个主数据文件和一个事务日志文件。您将在本书中交互的 AdventureWorks 示例数据库使用此配置。

- **辅助数据文件** 可选（或辅助）文件存储用户数据，并将数据分布在多个磁盘上，其中每个文件托管在单独的磁盘驱动器上。从性能角度来看，使用 RAID 1+0 等技术减少了对辅助数据文件的需求。在企业数据库部署中，由于大小限制，将数据库文件分布在多个驱动器上（例如较小的高性能固态磁盘）可能是必要的。可以通过添加更多辅助文件来增加数据库的大小。可以有多个辅助文件。辅助文件通常使用 .ndf 扩展名。

- **事务日志** 每个数据库都需要此日志，它存储可用于恢复数据库的信息。事务日志文件使用 .ldf 扩展名。

可以使用带有 ADD FILE 参数的 ALTER DATABASE 添加辅助文件。

例如，要向 AdventureWorks2012 数据库添加名为 ExtraFile 的文件，请使用以下内容：

```
ALTER DATABASE [AdventureWorks2012] ADD FILE ( NAME = N'ExtraFile', FILENAME = N'C:\AdventureWorks2012\ExtraFile.ndf' , SIZE = 4096KB, FILEGROWTH = 1024KB ) TO FILEGROUP [PRIMARY]
```





## 考试提示

识别需要使用辅助文件的情况。

每个 SQL Server 2012 数据库都有一个主文件组，其中包含主数据文件以及未分配到其他文件组的任何辅助数据文件。使用分区时，可以使用文件组来提高性能。多个文件组还可在执行部分备份时帮助缩短备份时间。您将在第 3 章“配置 SQL Server 2012 组件”中了解有关分区的更多信息。您可以在数据库属性对话框的文件组页面上添加文件组，如图 1-6 所示，或使用 ALTER DATABASE 和 ADD FILEGROUP 添加它们。例如，要将文件组 Additional 添加到数据库 AdventureWorks2012，请使用以下内容：

```
ALTER DATABASE [AdventureWorks2012] ADD FILEGROUP [Additional];
```

![](img/59f8a99a90772f125fba7c8bc5614a94_39_0.png)

## 图 1-6 其他文件组

## 更多信息 文件和文件组

您可以在 http://msdn.microsoft.com/en-us/library/ms189563(v=SQL.110).aspx 上了解有关文件和文件组的更多信息。

## 牢记容量限制

在规划 SQL Server 2012 部署时，应牢记 SQL Server 数据库引擎的容量限制。例如，数据库不能超过 524,272 TB，单个数据文件不能超过 16 TB，并且在单个 SQL Server 实例上最多可托管 32,767 个数据库。容量限制还会影响数据库开发，每个主键限制为 16 列，每个表最多 253 个外键引用，最多 32,767 个用户连接。

## 更多信息 容量

本章未列出 SQL Server 2012 的所有可能容量统计信息，因为其中大部分与 70-462 考试无关。您可以在 http://msdn.microsoft.com/en-us/library/ms134342(v=sql.110).aspx 上了解有关 SQL Server 2012 容量的更多信息。

## 识别用于报告的待机数据库

SQL Server 2012 支持多种类型的待机数据库。您可以使用数据库镜像为相应的生产数据库维护单个待机数据库。这种类型的待机数据库称为镜像数据库。您还可以使用日志传送来维护一个或多个温备数据库。这种类型的待机数据库称为辅助数据库。可用于提供报告查询的可读辅助数据库需要使用 AlwaysOn 可用性组。您将在第 7 章“镜像和复制”中了解有关待机数据库的更多信息，并在第 8 章“群集和 AlwaysOn”中了解有关 AlwaysOn 可用性组的更多信息。

## 更多信息 待机数据库

您可以在 http://msdn.microsoft.com/en-us/library/ms190202(v=sql.110).aspx 上了解有关使用高可用性技术进行待机数据库的更多信息。

## 识别 Windows 级别安全性和服务级别安全性

在安装 SQL Server 2012 期间，系统会提示用户提供服务帐户凭据。建议的默认服务帐户因 SQL Server 2012 是安装在运行 Windows Vista 或 Windows Server 2008 的计算机上，还是安装在运行 Windows 7 或 Windows Server 2008 R2 的计算机上而异。在运行 Windows Vista 或 Windows Server 2008 操作系统的计算机上，使用以下默认服务帐户：

- NETWORK SERVICE 数据库引擎、SQL Server 代理、Analysis Services、Integration Services、Reporting Services、SQL Server 分布式重播控制器、SQL Server 分布式重播客户端

- LOCAL SERVICE SQL Server Browser、FD Launcher（全文搜索）

- LOCAL SYSTEM SQL Server VSS 编写器

在运行 Windows 7 或 Windows Server 2008 R2 操作系统的计算机上，使用以下默认帐户：

- 虚拟帐户或托管服务帐户 数据库引擎、SQL Server 代理、Analysis Services、Integration Services、Replication Services、SQL Server 分布式重播控制器、SQL Server 分布式重播客户端、FD Launcher（全文搜索）

- LOCAL SERVICE SQL Server Browser

- LOCAL SYSTEM SQL Server VSS 编写器

对于 Windows 7 和 Windows Server 2008 R2，您可以使用托管服务帐户 (MSA) 或托管本地帐户。这些帐户类型之间的区别如下：

- 托管服务帐户 (MSA) 这种由域控制器管理的特殊域帐户分配给单个成员计算机，用于运行服务。MSA 密码由域控制器管理。MSA 可以向 Active Directory 注册服务主体名称 (SPN)。MSA 使用 $ 名称后缀；例如，CONTOSO\SQLA-MSA$。如果要将 MSA 与 SQL Server 服务一起使用，必须在运行 SQL Server 安装程序之前创建 MSA。

- 虚拟帐户或托管本地帐户 这些虚拟帐户可以在域环境中访问网络，并在 Windows 7 或 Windows Server 2008 R2 上运行 SQL Server 2012 安装程序时默认用于服务。此类帐户使用 NT SERVICE\<SERVICENAME> 格式。使用虚拟帐户与 SQL Server 2012 时不需要指定密码，因为操作系统会自动处理此事。

> **考试提示**
> 请记住，需要在部署 SQL Server 之前创建 MSA。

应使用最小可能的用户权限运行 SQL Server 服务，并在可能时使用 MSA 或虚拟帐户。如果手动配置服务帐户，请为不同的 SQL Server 服务使用单独的帐户。如果需要更改用于 SQL Server 2012 的服务帐户属性，请使用 SQL Server 工具（例如 SQL Server 配置管理器，如图 1-7 所示）。这可确保更新所有必要的依赖项，而仅使用服务控制台则不会发生这种情况。

虽然可以将域帐户配置为服务帐户，但此策略需要更多精力，因为必须确保定期更改服务帐户密码。还必须管理 SPN，Kerberos 身份验证需要 SPN。

![](img/59f8a99a90772f125fba7c8bc5614a94_42_0.png)

## 图 1-7 SQL Server 配置管理器

## 更多信息 服务帐户和权限

您可以在 http://msdn.microsoft.com/en-us/library/ms143504(v=sql.110).aspx 上了解有关 Windows 服务帐户和权限的更多信息。

## 执行核心模式安装

与以前版本的 SQL Server 不同，只要主服务器运行的是 Service Pack 1 或更高版本，SQL Server 2012 就可以安装在运行 Windows Server 2008 R2 Server Core 版本的计算机上。您可以在 Server Core 配置的 Windows Server Datacenter、Standard、Enterprise 和 Web 操作系统上安装所有版本的 SQL Server 2012。

在 Server Core 上的 SQL Server 2012 具有以下先决条件，这些条件要么包含在运行 Service Pack 1 的 Windows Server 2008 R2 Server Core 中，要么可通过 SQL Server 2012 安装文件获得：

- .NET Framework 2.0 SP1 包含在 Windows Server 2008 R2 Server Core SP1 中：如果未安装此软件，安装程序将启用它。

- .NET Framework 3.5 SP1 包含在 Windows Server 2008 R2 Server Core SP1 中：如果未安装此软件，安装程序将启用它。

- .NET Framework 4 Server Core 配置文件 包含在 SQL Server 2012 安装文件中（SQL Server Express 除外）：在除 Express 之外的所有版本中，安装程序将此软件作为先决条件安装。

- Windows Installer 4.5 存在于 Windows Server 2008 R2 Server Core SP1 中。

- Windows PowerShell 2.0 存在于 Windows Server 2008 R2 Server Core SP1 中。

运行 SP1 的 Windows Server 2008 R2 Server Core 支持以下 SQL Server 2012 功能：

- 数据库引擎服务

- SQL Server 复制

- 全文搜索

- Analysis Services

- 客户端工具连接

- Integration Services 服务器

Microsoft Sync Framework 未包含在 SQL Server 2012 安装文件中，但可以从 Microsoft 网站下载并安装在运行 SP1 的 Windows Server 2008 R2 Server Core 上。您可以使用以下工具远程连接到安装在 Server Core 上的数据库引擎：

- 管理工具 – 基本

- 管理工具 – 完整

- 分布式重播客户端

以下功能不受运行 SP1 的 Windows Server 2008 R2 Server Core 上的 SQL Server 2012 支持：

- Reporting Services

- SQL Server Data Tools (SSDT)

- 客户端工具向后兼容性

- 客户端工具 SDK

- SQL Server 联机丛书

- 分布式重播控制器

- SQL 客户端连接 SDK

- Master Data Services

- Data Quality Services

要在运行带 SP1 的 Windows Server 2008 R2 Core 的计算机上安装 SQL Server 2012，请使用具有本地管理员权限的帐户登录到计算机，并使用带有以下选项的 Setup.exe 命令：

```
Setup.exe /qs /ACTION=Install /FEATURES=SQL,SSRS /INSTANCENAME=MSSQLSERVER /SQLSVCACCOUNT="DomainName\UserName" /SQLSVCPASSWORD="<StrongPassword>" /SQLSYSADMINACCOUNTS="<DomainName\UserName>" /AGTSVCACCOUNT="NT AUTHORITY\Network Service" /TCPENABLED=1 /IACCEPTSQLSERVERLICENSETERMS
```

您可以使用以下选项指定要安装的功能：

- SQLENGINE 数据库引擎

- REPLICATION 复制功能

- FULLTEXT 全文功能

- AS Analysis Services 功能

- IS Integration Services 功能

- CONN 连接功能





例如，要安装数据库引擎、复制、集成服务和连接功能，同时为 MSSQLServer 实例指定 Kim Akers Contoso 域帐户，请使用以下命令：

```
Setup.exe /qs /Action=install /Features=SQLEngine,Replication,IS,Conn /InstanceName=MSSQLSERVER /SQLSYSADMINACCOUNTS="Contoso\kim_akers" /IAcceptSQLServerLicenseTerms
```

> **有关在服务器核心上安装的更多信息**
> 
> 您可以在运行 Windows Server 2008 R2 服务器核心版本的计算机上了解有关安装 SQL Server 2012 的更多信息，网址为 http://msdn.microsoft.com/en-us/library/hh231669(v=sql.110).aspx。

## 服务器基准测试

在部署 SQL Server 2012 之前，您应确定 I/O 子系统的容量。SQLIO 是您可用于确定此容量的工具。SQLIO 的一个优点是，它允许您在部署 SQL Server 2012 之前识别硬件或 I/O 配置问题。SQLIO 允许您在一个或多个测试文件上测量 I/O，以测量每秒 I/O 次数 (IOPS)、吞吐量 (MB/s) 和延迟。SQLIO 通过读取和写入不同大小的文件来实现此目的。您可以增大文件大小以模拟数据库的预计大小。您可以通过逐渐增加负载来确定 I/O 子系统的饱和点。饱和点是 I/O 子系统容量的上限。

> **有关 SQLIO 教学视频的更多信息**
> 
> SQLIO 是一个需要复杂配置的复杂实用程序。您可以在 http://sqlserverpedia.com/blog/sql-server-performance-tuning/sqlio-tutorial/ 处的教学视频中了解有关 SQLIO 的更多信息。

如果在 Windows 7 或 Windows Server 2008 R2 上运行 SQLIO，则应在数据执行防护 (DEP) 中为 SQLIO 创建例外。为此，请转到控制面板中的系统属性，单击“高级”，然后单击“性能选项”，并选择“数据执行保护”选项卡。单击“添加”并指定 SQLIO.EXE 的路径，如图 1-8 所示。

> **有关 SQLIO 故障排除的更多信息**
> 
> 若要了解有关 SQLIO 故障排除的更多信息，请转到 TechNet 文章 http://social.technet.microsoft.com/wiki/contents/articles/1263.aspx。

![](img/59f8a99a90772f125fba7c8bc5614a94_45_0.png)

图 1-8 为 SQLIO 在 DEP 中创建例外

SQLIOSim 实用程序随 SQL Server 2012 产品安装一起提供，您可以在 SQL Server 2012 部署的 BINN 目录中找到它。SQLIOSim 执行类似任务，并取代了早期版本 SQL Server 中可用的 SQLIOStress 实用程序。您可以使用 SQLIOSim 对磁盘子系统执行可读性和完整性测试。它使您能够为 SQL Server 2012 部署模拟读取、写入、检查点、备份、排序和读取提前活动。如果您只想执行基准测试并确定存储系统的 I/O 容量，请使用 SQLIO。SQLIOSim 界面如图 1-9 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_45_1.png)

图 1-9 SQLIOSim

**有关 SQLIOSIM 的更多信息**
若要了解有关使用 SQLIOSim 的更多信息，请参阅 http://support.microsoft.com/kb/231619 处的知识库文章。

使用与您打算部署的数据库大小相似的测试文件。确保测试文件的总大小超过存储阵列中的缓存大小非常重要，使用小型测试文件可能会导致数据不准确，因为小文件的全部内容可能会在阵列中缓存。您还应运行足够长时间的测试以确保其有效性。与运行短时间测试相比，运行长时间测试更有可能检测到配置问题。许多企业存储系统使用自动调整的缓存。运行更长时间的测试有助于实现最佳缓存性能，从而让您更好地了解容量。

**有关 SQL Server 基准测试的更多信息**
若要了解有关 SQL Server 基准测试的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/ee410782.aspx 处的文档。

## 练习：为 SQL Server 2012 安装做准备

在本练习中，您将运行系统配置检查器并准备组策略，以支持启用数据库引擎远程管理的防火墙规则。

## 练习 1 系统配置检查器

在本练习中，请从 SQL Server 2012 安装介质运行系统配置检查器。要完成本练习，请执行以下步骤：

- 1. 使用 Kim Akers 域帐户登录到服务器 SQL-A。
- 2. 使用 Windows 资源管理器导航到托管 SQL Server 2012 安装文件的文件夹并打开 Setup.exe，同意 UAC 提示。
- 3. 在“规划”页上，打开系统配置检查器。
- 4. 安装支持规则后，单击“显示详细信息”以验证未发生任何失败或警告，如图 1-10 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_47_0.png)

图 1-10 系统配置检查器

## 练习 2 配置防火墙规则

在本练习中，请配置防火墙规则和连接安全规则，以启用对本培训套件练习中将使用的 SQL 服务器的远程管理。要完成本练习，请执行以下步骤：

- 1. 使用 Kim Akers 域帐户登录到服务器 DC。
- 2. 使用 Active Directory 用户和计算机创建名为 SQL-Servers 的新组织单位 (OU)。
- 3. 将计算机帐户 SQL-A、SQL-B 和 SQL-CORE 移动到该 OU，如图 1-11 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_47_1.png)

图 1-11 OU 配置

- 4. 使用组策略管理控制台在域中创建名为 SQL-POLICY 的组策略对象 (GPO)，并将其链接到 SQL-Servers OU。
- 5. 编辑 SQL-POLICY GPO。在“计算机配置\策略\Windows 设置\安全设置”节点下的“带高级安全性的 Windows 防火墙”中创建入站规则。此入站规则应具有以下属性：
  - 程序规则
  - 程序路径：C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\Binn\sqlservr.exe
  - 允许连接
  - 域、专用和公用配置文件
  - 名称：SQL-RemoteManagement-Inbound
- 6. 右键单击 SQL-RemoteManagement-Inbound 规则并选择“属性”。在“范围”选项卡上的“远程 IP 地址”部分中，选择“这些 IP 地址”并输入 10.10.10.0/24 子网。验证对话框是否与图 1-12 匹配。

![](img/59f8a99a90772f125fba7c8bc5614a94_48_0.png)

图 1-12 防火墙范围配置

## 课程摘要

- 除 Express 版外，SQL Server 2012 的所有版本的最小 RAM 要求均为 1 GB，Express 版的最小 RAM 要求为 512 MB。
- SQL Server 2012 企业版、商业智能版和 Web 版只能在运行 SQL Server 2012 数据中心版、企业版、标准版和 Web 版的 Windows Server 2008 R2 SP1 和 Windows Server 2008 SP2 操作系统上运行。您可以在 Windows Server 2008 SP2 的 x86 版本上运行这些 SQL Server 2012 版本的 x86 版本，但不能在 x64 版本上运行。
- SQL Server 2012 的 x64 版本需要 AMD Opteron、AMD Athlon 64、支持 Intel EM64T 的 Intel Xeon 或支持 EM64T 的 Intel Pentium IV，最小处理器速度为 1.4 GHz，推荐速度为 2.0 GHz 或更高。SQL Server 2012 的 x86 版本需要 Pentium III 兼容或更新的处理器，最小速度为 1.0 GHz，推荐速度为 2.0 GHz 或更高。
- 纵向扩展涉及添加更好的硬件；横向扩展涉及添加更多 SQL 实例。
- 数据库默认配置为自动增长。您可以配置数据库以自动收缩，但这可能会导致索引碎片。
- 数据库使用主文件 (.mdf)、辅助文件 (.ndf) 和事务日志文件 (.ldf)。
- 当 SQL Server 2012 部署在 Windows Server 2008 R2 上时，默认情况下它使用虚拟帐户（即本地托管帐户）。您可以配置 SQL Server 2012 以使用现有的托管服务帐户。
- SQL Server 2012 可以安装在 Windows Server 2008 R2 SP1 的服务器核心配置中，尽管并非所有功能都受支持。
- 您可以使用 SQLIO 在 SQL Server 2012 部署之前对 I/O 子系统进行基准测试，并可以使用 SQLIOSim 模拟读取、写入、检查点、备份、排序和读取提前活动。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的原因说明。

- 1. SQL Server 2012 企业版的最小推荐 RAM 容量是多少？
  - A. 512 MB
  - B. 1 GB
  - C. 2 GB
  - D. 4 GB
  - E. 8 GB

- 2. 您可以在运行 Windows 7 Professional (x64) 操作系统的计算机上运行以下哪些 SQL Server 2012 版本？（全部选出。）
  - A. SQL Server 2012 (x64) 开发者版
  - B. SQL Server 2012 (x64) Web 版
  - C. SQL Server 2012 (x64) 企业版
  - D. SQL Server 2012 (x64) 标准版





### 第 2 课：安装 SQL Server 和相关服务

本课介绍为部署 SQL Server 2012 准备操作系统磁盘时需考虑的步骤。你还将学习如何安装 SQL Server 数据库引擎和 SQL Server 集成服务，以及如何添加和删除 SQL Server 功能。你将了解为确保其他计算机能够连接到 SQL Server 部署所采取的步骤。

完成本课后，你将能够：

- 配置操作系统磁盘。
- 安装 SQL Server 数据库引擎。
- 安装 SQL Server 集成服务。
- 启用和禁用 SQL Server 功能。
- 验证到 SQL Server 部署的连接。

预计课程时间：60 分钟

### 配置操作系统磁盘

在安装 SQL Server 2012 之前，请确保正确配置托管操作系统的卷。在配置托管操作系统的磁盘时，请考虑以下因素：

- 即使你没有在托管操作系统的卷上安装 SQL Server 2012 程序文件，也必须确保至少有 4 GB 的空闲空间，供 SQL Server 2012 安装期间使用的临时文件使用。
- 对托管操作系统的磁盘进行镜像（RAID 1）。这样可以在磁盘故障时保护操作系统。
- 在安装 SQL Server 2012 之前，应确保操作系统已安装所有必要的服务包和更新。

所有版本的 SQL Server 2012 在安装前都需要安装 .NET Framework 3.5.1。要安装 .NET Framework 3.5.1，可以在 Windows Server 2008 和 Windows Server 2008 R2 上使用服务器管理器控制台的“功能”节点，或者在加载 ServerManager 模块的提升的 Windows PowerShell 会话中运行以下命令：

```
Add-WindowsFeature NET-Framework-Core
```

要在运行客户端操作系统（例如 Windows 7）的计算机上安装 .NET Framework 3.5.1，必须使用控制板中的“程序和功能”，并选择“打开或关闭功能”。

应将 NTFS 用作将托管 SQL Server 2012 的计算机的文件系统。NTFS 使你能够使用目录访问控制列表 (ACL) 和加密文件系统 (EFS)。如果使用 EFS，数据库文件将在 SQL Server 服务帐户的帐户标识下加密（Windows Server 2008 R2 上为 NT Service\MSSQLSERVER）。如果需要更改与 SQL Server 服务关联的帐户，必须先解密任何加密的文件，然后再将其重新加密到新的服务帐户。

虽然 SQL Server 2012 支持加密，但为了获得更高的安全性，你可以配置 BitLocker 全盘加密来加密托管操作系统、数据库程序和数据文件的卷。如果运行 SQL Server 2012 的计算机的物理安全性受到威胁，BitLocker 可确保未经授权的用户难以恢复数据。

### 安装 SQL Server 数据库引擎

SQL Server 数据库引擎是 SQL Server 2012 部署的核心。数据库引擎存储、处理和保护数据。SQL Server 2012 在单台计算机上最多支持 50 个数据库引擎实例。必须使用直接或间接是本地 Administrators 组成员的用户帐户运行安装程序。如果从网络共享运行 Setup.exe，请确保所使用的帐户对该共享具有读取和执行权限。

> **考试提示**
> 记住安装 SQL Server 所需的权限。

如图 1-13 所示，当你选择安装 SQL Server 数据库引擎功能时，不需要在服务器上安装其他功能。根据需求，你可能只需在服务器上安装 SQL Server 数据库引擎。例如，你很可能会使用 SQL Server Management Studio 从桌面计算机远程管理服务器。

![](img/59f8a99a90772f125fba7c8bc5614a94_53_0.png)

FIGURE 1-13 数据库引擎安装

要在计算机上安装 SQL Server 数据库引擎，请执行以下步骤：

- 1. 确保在将安装 SQL Server 2012 的计算机上安装了 .NET Framework 3.5.1 功能。
- 2. 导航到托管 SQL Server 安装文件的卷。双击 Setup.exe。在 UAC 提示符处提供同意。
- 3. 在 SQL Server 安装中心页面上，单击“安装”。
- 4. 在 SQL Server 安装中心的“安装”页面上（如图 1-14 所示），单击“新的 SQL Server 独立安装或向现有安装添加功能”。

![](img/59f8a99a90772f125fba7c8bc5614a94_54_0.png)

FIGURE 1-14 新的 SQL Server 安装

- 5. 安装支持规则将运行。这些规则用于识别可能的问题；例如，如果服务器因安装其他软件（如安全更新）而需要执行重启操作。可以单击“显示详细信息”查看规则的状态。

- 6. 安装程序将通过 Windows Update 服务检查 SQL Server 2012 的任何可用更新。如果安装程序无法联系 Windows Update 服务器，它将提供一条警告消息。可以单击“下一步”跳过此屏幕。

- 7. 接下来，安装程序将安装安装文件并运行安装支持。结果如图 1-15 所示。Windows 防火墙会显示一条警告，提醒你如果要远程连接到数据库引擎和其他已安装的 SQL Server 2012 功能，则需要在安装后配置 Windows 防火墙规则。

![](img/59f8a99a90772f125fba7c8bc5614a94_55_0.png)

FIGURE 1-15 安装支持规则

- 8. 在“产品密钥”页面上，可以输入产品密钥。

> **注意：评估版**
> 如果在此阶段不提供产品密钥，SQL Server 2012 将作为评估版安装。

- 9. 在“许可条款”页面上，必须选择“我接受许可条款”才能继续安装。

- 10. 在“设置角色”页面上，选择“SQL Server 功能安装”。

- 11. 在“功能选择”页面上，选择“数据库引擎服务”并单击“下一步”。可以使用此页面选择安装 SQL Server 共享功能的备用位置。

- 12. 在“安装规则”页面上，你会看到安装规则正在运行并确定是否存在任何阻止问题。如果没有，请单击“下一步”。

- 13. 在“实例配置规则”页面上，选择实例 ID 和实例根目录（如图 1-16 所示）。此页面还列出了计算机上的现有实例。

![](img/59f8a99a90772f125fba7c8bc5614a94_56_0.png)

FIGURE 1-16 实例配置

- 14. 查看“磁盘空间要求”页面并单击“下一步”。

- 15. 在“服务器配置”页面上，可以接受默认服务帐户或配置备用服务帐户。还可以配置排序规则设置。具有美国区域设置的计算机上的默认排序规则为 SQL_Latin1_General_CP1_CI_AS。可以使用此对话框自定义排序规则设置。

- 16. 在“数据库引擎配置”页面上（如图 1-17 所示），单击“添加当前用户”或“添加”，并指定应将 SQL Server 管理员权限委托给哪个用户或组帐户。可以使用此页面在 Windows 身份验证模式和混合模式之间进行选择；还可以选择此页面上的其他选项卡来指定数据目录，以及是否为 Transact-SQL 访问启用 FILESTREAM 支持。





![](img/59f8a99a90772f125fba7c8bc5614a94_57_0.png)

图 1-17 数据库引擎配置页面

- 17. 在“错误报告”页面上，您可以选择是否将 Windows 和 SQL Server 错误报告同时发送到 Microsoft 和您组织的企业报告服务器。

- 18. “安装配置规则”配置将运行，并确定是否存在可能阻止配置安装的阻塞问题。

- 19. 在“准备安装”页面上，您可以查看安装选择的摘要。将保存一个名为 ConfigurationFile.ini 的文本文件。您可以在安装其他数据库引擎实例时使用此文件来复制所选配置。单击“安装”以安装数据库引擎。安装完成后，您可能需要重新启动服务器。

**更多信息** 安装 SQL Server 数据库引擎

您可以在 http://msdn.microsoft.com/en-us/library/ms144269(v=SQL.110).aspx 上找到有关安装 SQL Server 数据库引擎的更多信息。

## 从命令提示符安装 SQL Server 2012

如您在第 1 课中所学，您也可以通过从提升的命令提示符执行 Setup.exe 来从命令提示符安装 SQL Server 2012。您通过命令行选项指定要安装的功能和其他配置设置。您可以在以下情况下使用命令提示符安装：

- 在本地计算机上安装、升级或删除 SQL Server 2012 的实例和共享功能。
- 安装、升级或删除故障转移群集实例。
- 从一个 SQL Server 2012 版本升级到另一个版本。
- 通过使用配置文件中的参数在计算机上安装 SQL Server 2012 实例。这样您可以将相同的配置部署到多台计算机。在故障转移群集的多个节点上安装 SQL Server 2012 时，这也很有用。

您可以在安装 SQL Server 2012 时将表 1-3 中列出的参数与 Setup.exe 一起使用。

| 参数 | 功能 |
|---|---|
| /ACTION | 值: INSTALL, UNINSTALL |
| /IACCEPTSQLSERVERLICENSETERMS | 接受 SQL 许可条件所必需 |
| /CONFIGURATIONFILE | 您可以指定要使用的配置文件。 |
| /FEATURES | 您可以指定要安装的功能。可用功能包括：<br>- SQL 安装 SQL Server 数据库引擎、复制、全文和数据质量服务器<br>- IS 集成服务功能<br>- AS 分析服务功能<br>- RS 报表服务功能<br>- DQC 数据质量客户端 |
| /ROLE | 您可以选择特定的设置角色。可用角色包括：<br>- AllFeaturesWithDefaults 将安装与 SQL Server 当前版本一起提供的所有功能<br>- SPI_AS_Existing 在现有 SharePoint Server 2010 场上将 Analysis Services 安装为 PowerPivot 命名实例<br>- SPI_AS_NewFarm 在新的 SharePoint Server 2010 场上将 Analysis Services 和数据库引擎安装为 PowerPivot 命名实例 |
| /INSTANCENAME | 您可以指定实例名称。 |
| /PID | 您可以指定产品密钥。如果未指定产品密钥，SQL Server 2012 将作为评估版安装。 |
| /QS | 安装以静默模式运行，没有用户界面；用于在 Server Core 操作系统上安装。 |
| /AGTSVCSTARTUPTYPE | SQL Server Agent 启动模式<br>自动<br>已禁用<br>手动 |
| /SQLSYSADMINACCOUNTS | 预配作为 sysadmin 角色成员的登录名 |
| /SQLSVCACCOUNT | SQL Server 服务帐户 |
| /SQLSVCPASSWORD | SQL Server 服务帐户密码 |
| /ISSVCACCOUNT | 集成服务服务帐户 |
| /ISSVCPASSWORD | 集成服务服务帐户密码 |
| /ASSVCACCOUNT | 分析服务服务帐户 |
| /ASSVCPASSWORD | 分析服务服务帐户密码 |
| /ASSYSADMINACCOUNTS | 分析服务的管理员凭据 |
| /RSSVCACCOUNT | 报表服务服务帐户 |
| /RSSVCPASSWORD | 报表服务服务帐户密码 |

例如，要安装 SQL Server 数据库引擎、复制和全文搜索功能，请使用以下语法：

```
Setup.exe /q /ACTION=Install /FEATURES=SQL /INSTANCENAME=MSSQLSERVER
/SQLSVCACCOUNT="<DomainName\UserName>" /SQLSVCPASSWORD="<StrongPassword>"
/SQLSYSADMINACCOUNTS="<DomainName\UserName>" /AGTSVCACCOUNT="NT AUTHORITY\Network Service" /IACCEPTSQLSERVERLICENSETERMS
```

> **更多信息** 从命令提示符安装 SQL Server 2012
> 您可以在 http://msdn.microsoft.com/en-us/library/ms144259(v=SQL.110).aspx#Install 上了解有关命令行安装的更多信息。

## 安装 SQL Server 集成服务

您使用 SQL Server 安装程序作为正常安装过程的一部分来安装 SQL Server 集成服务 (SSIS)，但只能在计算机上安装一个 SSIS 实例。您通过指定目标计算机名称来建立到 SSIS 的远程连接，如图 1-18 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_60_0.png)

图 1-18 到 SSIS 的远程连接

您还可以在以下情况下安装 SSIS：

- 您可以将 SSIS 添加到没有现有 SQL Server 2012 安装的计算机上，只要其满足必要的硬件和软件要求。
- 您可以在托管 SQL Server 2005 或 SQL Server 2008 的 SSIS 现有部署的计算机上安装 SQL Server 2012 的 SSIS。这是关于计算机上只能有一个 SSIS 实例的规则的唯一例外。
- 您可以将 SQL Server 2005 或 SQL Server 2008 的 SSIS 升级到 SQL Server 2012 的 SSIS。您将在第 4 章“迁移、导入和导出”中了解有关从早期版本的 SQL Server 升级的更多信息。

SSIS 的完整安装涉及添加以下共享功能：

- **SQL Server Data Tools** 安装您用于设计包的工具
- **管理工具 – 完整** 安装 SQL Server Management Studio，您使用它来管理包
- **客户端工具 SDK** 使您能够安装用于集成服务编程的托管程序集

当您在运行 64 位操作系统（例如 Windows Server 2008 R2）的计算机上安装 SSIS 时，它将仅安装 64 位运行时和工具，因此如果您需要以 32 位模式运行包，则必须选择安装 32 位运行时和工具。您可以通过在 64 位部署上安装 SQL Server Data Tools 共享功能来实现此目的。

您可以使用 Setup.exe 命令行实用工具，在 SQL Server 2012 的传统部署和 Server Core 部署中将 SSIS 添加到现有安装。例如，要将 SSIS 功能添加到默认 MSSQLSERVER 实例，请运行以下命令：

```
Setup.exe /qs /Action=Install /Features=IS /InstanceName=MSSQLServer /IAcceptSQLServerLicenseTerms
```

如果您的部署计划涉及设立专用于 ETL（提取、转换和加载）流程的服务器，则还应部署数据库引擎的本地实例，因为集成服务将包存储在 msdb 数据库中，并使用 SQL Server Agent 对这些包进行计划。如果您选择不安装数据库引擎的本地实例，SSIS 包将在启动它们的服务器上运行，而不是在专用 ETL 服务器上运行。

更多信息 安装集成服务
您可以在 http://msdn.microsoft.com/en-us/library/ms143731(v=SQL.110).aspx 上找到有关安装 SQL Server 集成服务的更多信息。

## 启用和禁用功能

您可以通过运行 SQL Server 安装中心来向现有 SQL Server 2012 部署添加功能，该中心位于 Microsoft SQL Server 2012 文件夹的配置工具文件夹中。您选择安装部分，然后选择“新 SQL Server 独立安装”或“向现有安装添加功能”。在指定 SQL Server 2012 安装介质的位置后，您将经历一个与安装新实例时使用的过程类似的过程。

运行安装程序以启用新功能时，请确保选择“向 SQL Server 2012 的现有实例添加功能”，如图 1-19 所示，而不是默认的“执行 SQL Server 2012 的新安装”。

![](img/59f8a99a90772f125fba7c8bc5614a94_61_0.png)

图 1-19 向 SQL Server 2012 的现有实例添加功能





你可以使用 Setup.exe 命令行实用工具，在 SQL Server 2012 的传统部署和 Server Core 部署中向现有安装添加功能。例如，要向默认 MSSQLSERVER 实例添加 Integration Services 功能，请运行以下命令：

```
Setup.exe /qs /Action=Install /Features=IS /InstanceName=MSSQLServer
/IAcceptSQLServerLicenseTerms
```

从 SQL Server 2012 删除功能与添加功能不同。不使用 SQL Server 安装中心，而是使用操作系统控制面板中的“程序和功能”。要从现有的 SQL Server 2012 安装中删除功能，请执行以下步骤:

- 1. 从控制面板打开“程序和功能”。
- 2. 右键单击 Microsoft SQL Server 2012，然后单击“卸载/更改”。
- 3. 在 SQL Server 2012 对话框中，选择“删除”。
- 4. 安装设置支持文件后，单击“确定”。
- 5. 在“选择实例”页面上，选择要从中删除功能的实例。
- 6. “选择功能”页面显示计算机上当前安装的所有功能。选择要删除的功能。图 1-20 显示了选定要删除的 Integration Services 和 SQL Server Data Tools 功能。

![](img/59f8a99a90772f125fba7c8bc5614a94_62_0.png)

### 图 1-20 从 SQL Server 2012 安装中删除功能

- 7. 删除规则将运行并确定是否存在任何阻止问题。如果没有阻止问题，则可以继续并删除功能。

你可以使用带有 /Action=Uninstall 选项的 Setup.com 命令行实用工具，从 SQL Server 2012 中删除功能。这适用于传统安装和运行 Server Core 的安装。例如，要从运行传统版或 Server Core 版 Windows Server 2008 R2 的计算机上的默认 MSSQLSERVER 实例中删除 Integration Services 功能，请使用以下命令：

```
Setup.exe /qs /Action=Uninstall /Features=TS /InstanceName=MSSQLSERVER
```

你可以通过运行“已安装的 SQL 功能发现报告”来确定 SQL Server 2012 上安装了哪些功能。可以通过 SQL Server 安装中心的“工具”菜单访问此报告。输出是写入 \Microsoft SQL Server\110\Setup Bootstrap\Log\<last setup session> 文件夹的 HTML 文件。SQL 功能发现报告如图 1-21 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_63_0.png)

### 图 1-21 功能发现报告

> **更多信息 向 SQL Server 2012 实例添加功能**
> 有关向 SQL Server 2012 实例添加功能的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/cc281940(v=SQL.110).aspx。

- 快速检查
  - 当 SQL Server 2012 安装在 Windows Server 2008 R2 的 Server Core 版本上时，你使用哪个命令来删除功能？

**快速检查答案**

- 当 SQL Server 2012 安装在 Windows Server 2008 R2 的 Server Core 版本上时，你使用带有 /Action=Uninstall 选项的 Setup.exe 命令来删除功能。

## 使用配置文件安装 SQL Server 2012

通过从配置文件安装 SQL Server 2012，可以标准化部署并创建启动 Setup.exe 的批处理文件。Configuration.ini 是一个文本文件。当从命令行执行 Setup.exe，或在 SQL Server 安装中心的“高级”部分中单击“基于配置文件安装”时，可以使用配置文件，如图 1-22 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_64_0.png)

### 图 1-22 基于配置文件安装

可以执行以下步骤生成配置文件:

- 1. 启动 Setup.exe。
- 2. 使用安装向导选择所有适当的功能和配置选项。这些设置将写入 Configuration.ini 文件，其路径将在 SQL Server 安装的“准备安装”页面上显示，如图 1-23 所示。此时可以单击“取消”，然后将 Configuration.ini 文件复制到其他位置，而无需执行实际安装。

![](img/59f8a99a90772f125fba7c8bc5614a94_65_0.png)

### 图 1-23 创建 ConfigurationFile.ini

> **更多信息 配置文件**
> 有关使用配置文件安装 SQL Server 2012 的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/dd239405(v=SQL.110).aspx。

## 测试连接

安装 SQL Server 2012 后，必须验证远程客户端是否可以与服务器交互。最简单的方法是使用 SQL Server 2012 客户端工具尝试建立连接。例如，图 1-24 说明了连接到运行在服务器 SQL-CORE 上的远程实例。

安装 SQL Server 2012 不会自动为已安装的相应服务配置防火墙规则；你必须在每个服务器上手动配置防火墙规则，或通过应用组策略来配置它们。可以在每个服务器上使用 advfirewall 防火墙上下文中的 Netsh.exe 命令行实用工具创建防火墙规则。在为 SQL Server 2012 配置防火墙规则时，可以选择两种方法之一。第一种方法是配置程序规则。第二种是配置端口规则。

![](img/59f8a99a90772f125fba7c8bc5614a94_66_0.png)

### 图 1-24 使用 SQL 客户端工具进行远程连接

配置程序规则时，你指定要允许访问的程序。例如，图 1-25 显示了一个针对数据库引擎的防火墙规则，其中包含 Sqlservr.exe 二进制文件的路径。

![](img/59f8a99a90772f125fba7c8bc5614a94_66_1.png)

### 图 1-25 数据库引擎防火墙规则

要为默认实例中默认位置安装的数据库引擎、分析服务、报表服务和集成服务配置程序规则:

- 数据库引擎: C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\Binn\sqlservr.exe
- 分析服务: C:\Program Files\Microsoft SQL Server\MSAS11.MSSQLSERVER\OLAP\bin\msmdsrv.exe
- 集成服务: C:\Program Files\Microsoft SQL Server\110\DTS\Binn\MsDtsSrvr.exe
- 报表服务: C:\Program Files\Microsoft SQL Server\MSRS11.MSSQLSERVER\Reporting Services\ReportServer\bin\ReportingServicesService.exe

默认情况下，SQL Server 2012 名称实例使用动态端口。因为名称实例使用的端口每次启动数据库引擎时都可能更改，因此配置基于端口的规则可能具有挑战性。要解决此情况，你可以创建端口规则，或为实例配置数据库引擎以使用固定端口。

要将数据库引擎配置为使用固定端口，请执行以下步骤:

- 1. 打开 SQL Server 配置管理器。展开“SQL Server 网络配置”。展开要配置的数据库引擎实例的“协议”。双击 TCP/IP。
- 2. 在“IP 地址”选项卡上（如图 1-26 所示），找到要为其配置端口的 IP 地址。删除该 IP 地址的“TCP 动态端口”文本框中的任何值。在“TCP 端口”文本框中指定要使用的 TCP 端口。重启 SQL Server 实例以应用更改。

![](img/59f8a99a90772f125fba7c8bc5614a94_67_0.png)

### 图 1-26 配置数据库引擎端口

> **更多信息** 将数据库引擎配置为使用特定端口
> 有关在特定端口上使用数据库引擎的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/ms174440(v=SQL.110).aspx。

SQL 数据库引擎使用表 1-4 中列出的端口。

| 项目 | 端口 |
| :--- | :--- |
| 默认实例 | TCP 端口 1433。 |
| 默认配置中的名称实例 | 动态端口。可以将名称实例配置为使用固定 TCP 端口。 |
| 专用管理员连接 | TCP 端口 1434。 |
| SQL Server Browser 服务 | UDP 端口 1434。 |
| 通过 HTTP 终结点运行的 SQL Server 实例 | 用于 CLEAR_PORT 流量的 TCP 端口 80。用于 SSL_PORT 流量的 TCP 端口 443。 |
| Service Broker | TCP 端口 4022。 |
| 数据库镜像 | 由管理员选择。要确定端口，请执行以下查询: SELECT name, protocol_desc, port, state_desc FROM sys.tcp_endpoints WHERE type_desc = "DATABASE_MIRRORING"。 |
| 复制 | 默认实例的 TCP 端口 1433。 |
| Transact-SQL 调试器 | TCP 端口 135。 |

**考试提示**
请记住 TCP 端口 1433 和 1434 的用途。

报表服务、分析服务、集成服务和其他 SQL 功能使用的端口列于表 1-5 中。

| 项目 | 端口 |
| :--- | :--- |
| 分析服务 | 默认实例的 TCP 端口 2383 |
| SQL Server Browser 服务 | TCP 端口 2382: 仅用于分析服务名称实例 |
| 报表服务 Web 服务 | TCP 端口 80 |
| 配置为通过 HTTPS 使用的报表服务 | TCP 端口 443 |
| 集成服务: Microsoft 远程过程调用 | TCP 端口 135 |
| 集成服务运行时 | TCP 端口 135 |
| Microsoft 分布式事务协调器 (MS DTC) | TCP 端口 135 |
| SQL Server Management Studio 浏览到浏览器服务的连接 | UDP 端口 1434 |





配置防火墙规则时，请确保限制防火墙规则范围，以便您向网络提供的功能只能由特定网络段上的主机访问。例如，您可以配置防火墙规则，使入站流量仅从您组织的内部网络或仅从您组织内部网络上的特定主机接受。您可以在 Windows 防火墙高级安全中规则属性的“范围”页面上配置防火墙规则范围，或使用 advfirewall 防火墙上下文中的 Netsh.exe 命令。

## 更多信息：配置防火墙以允许 SQL Server 访问

您可以在 http://msdn.microsoft.com/en-us/library/cc646023(v=SQL.110).aspx 上了解有关配置 Windows 防火墙以支持 SQL Server 2012 的更多信息。

连接问题可能比 Windows 防火墙高级安全阻止流量更基本。有时，连接问题是由您组织的网络基础设施发生故障（例如 DNS 服务器、路由器或交换机离线）引起的。如果您怀疑连接问题不在于远程 SQL 服务器，而在于网络基础设施，请执行以下测试以确定问题所在：

- 使用 Ipconfig.exe 命令行实用程序验证 IP 地址配置。您的客户端或目标 SQL Server 可能配置了错误的地址、子网掩码、默认网关或 DNS 服务器。
- 使用 Nslookup.exe 命令查询目标 SQL 服务器名称的 DNS 解析。在尝试此诊断步骤之前，请运行 ipconfig /flushdns 命令刷新 DNS 缓存，以确保查询是针对当前 DNS 区域数据运行的。
- 使用 Ping.exe 命令验证本地主机与服务器 IP 地址之间的网络连接。同时使用 IP 地址和完全限定域名 (FQDN) Ping 服务器。
- 尝试使用 telnet 实用程序连接到端口 1433 以建立连接。
- 使用 Sqlcmd.exe 连接到服务器。例如，要连接到服务器 SQL-B，请发出命令：
  `Sqlcmd.exe -S SQL-B`

## 更多信息：检查远程服务器连接选项

您可以在 http://msdn.microsoft.com/en-us/library/ms179383(v=SQL.110).aspx 上了解有关检查远程服务器连接选项的更多信息。

## 练习：准备并安装 SQL Server 2012

在本练习中，您将为 SQL Server 2012 的安装准备计算机，安装 SQL Server 数据库引擎，在运行 Server Core 安装选项的计算机上安装 SQL Server 2012，向现有 SQL Server 2012 部署添加功能，并验证客户端连接。

## 练习 1 为 SQL Server 2012 安装准备计算机

在本练习中，安装支持 SQL Server 2012 数据库引擎所需的角色和功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-A。
2. 使用服务器管理器控制台安装 .NET Framework 3.5.1 功能。
3. 使用 Kim Akers 域帐户登录到计算机 SQL-B。
4. 从提升的 Windows PowerShell 会话中安装 .NET Framework 3.5.1 功能。

## 练习 2 安装 SQL Server 数据库引擎

在本练习中，在服务器 SQL-A 和 SQL-B 上安装 SQL Server 数据库引擎功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-A 后，使用 Windows 资源管理器导航到托管 SQL Server 2012 安装文件的位置并运行 Setup.exe。当 UAC 提示时，提供同意。
2. 在 SQL Server 安装中心中，选择“安装”。选择“新的 SQL Server 独立安装”或“向现有安装添加功能”。
3. 安装设置支持文件后，在“产品密钥”页面上，将“评估”选为“指定免费版”选项。
4. 接受许可条款。当收到 SQL Server 安装程序无法搜索更新的警告时，单击“下一步”。
5. 在“设置支持规则”页面上，单击“下一步”。选择“SQL Server 功能安装”，如图 1-27 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_71_0.png)

图 1-27 安装角色

6. 在图 1-28 所示的“功能选择”页面上，选择安装以下功能和共享功能：
   - 数据库引擎服务
   - SQL Server 复制
   - 用于搜索的全文和语义提取
   - 数据质量服务
   - SQL Server 数据工具
   - 客户端工具连接
   - 集成服务
   - 管理工具 - 基础
   - 管理工具 - 完整

![](img/59f8a99a90772f125fba7c8bc5614a94_72_0.png)

图 1-28 功能选择

7. 在“实例配置”页面上，选择“默认实例”。
8. 在“服务器配置”页面上，接受默认的服务帐户设置。
9. 在图 1-29 所示的“数据库引擎配置”页面上，单击“添加当前用户”并确保选择了“Windows 身份验证模式”。

![](img/59f8a99a90772f125fba7c8bc5614a94_72_1.png)

图 1-29 默认服务帐户

10. 继续 SQL Server 2012 安装向导并安装 SQL Server 2012。
11. 安装完成后，重启计算机并使用 Kim Akers 域帐户登录。
12. 使用 Kim Akers 域帐户登录到计算机 SQL-B 后，重复本练习的步骤 1 到 5，然后继续下一步。
13. 在图 1-30 所示的“功能选择”页面上，选择安装以下功能和共享功能：
   - 数据库引擎服务
   - 客户端工具连接

![](img/59f8a99a90772f125fba7c8bc5614a94_73_0.png)

图 1-30 SQL-B 上的功能

14. 在“实例配置”页面上，选择“默认实例”。
15. 在“服务器配置”页面上，接受默认的服务帐户设置。
16. 在“数据库引擎配置”页面上，单击“添加当前用户”并确保选择了“Windows 身份验证模式”。
17. 继续 SQL Server 2012 安装向导并安装 SQL Server 2012。
18. 安装完成后，重启计算机并使用 Kim Akers 域帐户登录。

## 练习 3 在运行 Server Core 的计算机上安装 SQL Server 2012

在本练习中，在运行 Windows Server 2008 R2 Server Core SP1 的 Server Core 安装选项的计算机上安装 SQL Server 2012 数据库引擎、集成服务和连接功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-CORE。
2. 确保可以访问 SQL Server 2012 安装介质。
3. 在命令提示符窗口中，切换到托管 SQL Server 2012 安装介质的卷。
4. 在命令提示符窗口中，键入以下命令：
   ```
   Setup.exe /qs /Action:Install /Features:SQLEngine,IS,Conn /InstanceName:MSSQLSERVER /SQLSYSADMINACCOUNTS="contoso\kim_akers" /IAcceptSQLServerLicenseTerms
   ```
5. 安装完成后，从计算机 SQL-CORE 注销。

## 练习 4 向 SQL-B 添加功能

在本练习中，您将向服务器 SQL-A 和 SQL-B 上的现有 SQL Server 2012 实例添加功能。要完成本练习，请执行以下步骤：

1. 使用 Kim Akers 域帐户登录到计算机 SQL-B。
2. 从“开始”菜单的 Microsoft SQL Server 2012 \配置工具文件夹中打开 SQL Server 安装中心。
3. 在“安装”页面上，选择“新的 SQL Server 独立安装”或“向现有安装添加功能”。
4. 指定 SQL Server 2012 安装介质的位置。
5. 设置支持规则运行后，在“产品更新”页面上单击“下一步”。
6. 在如图 1-31 所示的“安装类型”页面上，选择“向 SQL Server 2012 的现有实例添加功能”并选择 MSSQLSERVER 实例。





![](img/59f8a99a90772f125fba7c8bc5614a94_75_0.png)

### 图 1-31 向现有实例添加功能

- 7. 在“功能选择”页面上，添加集成服务功能。
- 8. 查看磁盘空间要求，并接受 SQL Server Integration Services 服务帐户的默认设置。执行安装，然后从服务器 SQL-B 注销。

## 练习 5 验证连接并安装 AdventureWorks

在此练习中，通过从服务器 SQL-A 远程连接到服务器 SQL-B 和 SQL-CORE 上的 SQL Server 2012 实例来验证远程连接，并安装 AdventureWorks 示例数据库。要完成此练习，请执行以下步骤：

- 1. 使用 Kim Akers 域帐户登录到计算机 SQL-A。
- 2. 打开 SQL Server Management Studio，并使用 Windows 身份验证连接到服务器 SQL-A 上的数据库引擎。
- 3. 在对象资源管理器中单击“连接”按钮。选择数据库引擎，然后连接到服务器 SQL-B 上的数据库引擎。
- 4. 在对象资源管理器中单击“连接”按钮。选择数据库引擎，然后连接到服务器 SQL-CORE 上的数据库引擎。
- 5. 验证对象资源管理器是否已连接到所有三台服务器上的数据库引擎，如图 1-32 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_76_0.png)

### 图 1-32 具有与三台服务器连接的对象资源管理器

- 6. 从以下位置将 AdventureWorks 示例数据库文件下载到服务器 SQL-A：http://go.microsoft.com/FWLink/?LinkId=251256。
- 7. 将 AdventureWorks2012_Data.mdf 文件复制到 C:\adventureworks2012 目录。
- 8. 在对象资源管理器中，右键单击“数据库”节点。单击“附加”，并指定 AdventureWorks2012_Data.mdf 的位置。
- 9. 在“附加数据库”页面上，单击日志文件的位置，然后单击“删除”。验证“附加数据库”对话框与图 1-33 相符，然后单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_77_0.png)

### 图 1-33 附加 AdventureWorks 数据库

## 课程总结

- 承载操作系统的卷需要至少 4 GB 的可用空间来承载临时 SQL Server 2012 安装文件。
- 如果不输入产品密钥，SQL Server 2012 将作为评估版安装。
- 可以在单个服务器上安装最多 50 个数据库引擎实例。
- 可以在服务器上安装一个 SSIS 实例。
- 可以使用 Windows 资源管理器、通过命令行使用 Setup.exe 或通过 SQL Server 安装中心调用 SQL Server 安装程序，向现有安装添加功能。
- 可以通过命令行使用 Setup.exe 或使用控制面板中的“程序和功能”，从现有安装中删除功能。
- 必须创建防火墙规则以启用到 SQL Server 2012 功能的远程连接。
- 可以使用 SQL Server Management Studio 或 SQLCMD 验证到远程 SQL Server 2012 功能实例的连接。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

- 1. 你计划部署一台专用于 ETL（提取、转换和加载）进程的服务器。你希望确保 SSIS（SQL Server Integration Services）包将在该专用 ETL 服务器上运行，而不是在启动它们的任何其他服务器上运行。为了实现此目标，除了 SSIS 之外，必须在 ETL 服务器上安装以下哪个功能？
- A. 数据库引擎
- B. SQL Server 报表服务
- C. SQL Server 分析服务
- D. 客户端工具 SDK

- 2. 你已在运行 Windows Server 2008 R2 SP1 的服务器上安装了 SQL Server Integration Services (SSIS) 功能。如果要确保可以以 32 位模式运行包，必须安装以下哪个功能？
- A. 客户端工具 SDK
- B. 数据质量客户端
- C. SQL Server 数据工具
- D. 客户端工具向后兼容性

- 3. 你希望允许运行 Windows 7 的客户端上的 SQL Server Management Studio 访问运行 Windows Server 2008 R2 的服务器上的 SQL Server 分析服务。你已在默认位置安装了 SQL Server 分析服务。使用“带高级安全性的 Windows 防火墙”创建防火墙规则时，应使用以下哪个路径？
- A. C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\Binn\sqlservr.exe
- B. C:\Program Files\Microsoft SQL Server\MSAS11.MSSQLSERVER\OLAP\bin\msmdsrv.exe
- C. C:\Program Files\Microsoft SQL Server\110\DTS\Binn\MsDtsSrvr.exe
- D. C:\Program Files\Microsoft SQL Server\MSRS11.MSSQLSERVER\Reporting Services\ReportServer\bin\ReportingServicesService.exe

- 4. 你想要从运行 Windows Server 2008 R2 操作系统且已安装数据库引擎和 SQL Server 分析服务的服务器中删除 SQL Server Integration Services。可以使用以下哪个工具来实现此目标？
- A. SQL Server Management Studio
- B. SQL Server Configuration Manager
- C. 控制面板中的“添加/删除程序”
- D. SQL Server 安装中心

- 5. 你希望在五台服务器上复制相同的 SQL Server 2012 安装配置。使用 SQL Server 安装程序生成以下哪个文件来实现此目标？
- A. Configuration.xml
- B. Setup.ini
- C. Setup.xml
- D. ConfigurationFile.ini

## 案例场景

在以下案例场景中，你将应用有关规划服务器安装和升级的知识。可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：规划 SQL Server 2012 部署

你的组织计划在多台服务器上部署 SQL Server 2012 Enterprise (x64) 作为生产数据库解决方案。Sam 在你的组织中担任数据库开发人员。作为其职责的一部分，Sam 需要测试生产 SQL Server 2012 实例上将提供的所有功能。Sam 有一台安装了 Windows 7 Enterprise (x64) 的笔记本电脑。

- 1. 可以在哪些操作系统上安装生产数据库？
- 2. 应在 Sam 的计算机上部署哪个版本的 SQL Server 2012？

### 案例场景 2：SQL Server 部署

你在 Contoso 的澳大利亚子公司工作。你需要部署六台 SQL Server 2012 服务器，分别在悉尼、珀斯和阿德莱德各两台，并且必须确保这些服务器的配置相同。

- 1. 在尝试安装 SQL Server 2012 之前，应确保每台服务器的操作系统磁盘上有多少可用空间？
- 2. 如果仅使用 SQL Server 安装介质，可以采取哪些步骤来确保悉尼、珀斯和阿德莱德的 SQL 服务器配置相同？

## 建议的实践

为了帮助你成功掌握本章中介绍的考试目标，请完成以下任务。

### 配置其他防火墙规则并生成功能发现报告

在尝试完成以下实践中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- 实践 1 为 SQL Server Integration Services 配置和测试基于程序的防火墙规则，以便可以从服务器 SQL-A 管理服务器 SQL-CORE 上的 SSIS 实例。
- 实践 2 通过生成 HTML 格式的报告来验证服务器 SQL-A 上安装的功能。

### 在运行 Server Core 操作系统的计算机上向 SQL Server 2012 添加和删除功能以及添加数据库

在尝试完成以下实践中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- 实践 1 从服务器 SQL-CORE 删除然后重新安装 SQL Server Integration Services 功能。
- 实践 2 在服务器 SQL-CORE 上安装 AdventureWorks 数据库。





## 答案

本部分包含本章课程复习问题的答案和案例场景的解决方案。

## 课程 1

- 1. 正确答案：B
  - A. 错误：512 MB 内存是 SQL Server 2012 Express 版所需的最小内存。Enterprise 版需要至少 1 GB 内存。
  - B. 正确：Enterprise 版需要至少 1 GB 内存。
  - C. 错误：Enterprise 版需要至少 1 GB 内存。
  - D. 错误：Enterprise 版需要至少 1 GB 内存。
  - E. 错误：Enterprise 版需要至少 1 GB 内存。

- 2. 正确答案：A 和 D
  - A. 正确：可以在运行 Windows 7 Professional (x64) 操作系统的计算机上安装 SQL Server 2012 (x64) Developer 版。
  - B. 错误：不能在运行 Windows 7 Professional (x64) 操作系统的计算机上安装 SQL Server 2012 (x64) Web 版。
  - C. 错误：不能在运行 Windows 7 Professional (x64) 操作系统的计算机上安装 SQL Server 2012 (x64) Enterprise 版。
  - D. 正确：可以在运行 Windows 7 Professional (x64) 操作系统的计算机上安装 SQL Server 2012 (x64) Standard 版。

- 3. 正确答案：A、B 和 C
  - A. 正确：可以在运行 Windows Server 2008 R2 SP1 Enterprise 版且配置为 Server Core 的计算机上安装数据库引擎服务。
  - B. 正确：可以在运行 Windows Server 2008 R2 SP1 Enterprise 版且配置为 Server Core 的计算机上安装 SQL Server 复制。
  - C. 正确：可以在运行 Windows Server 2008 R2 SP1 Enterprise 版且配置为 Server Core 的计算机上安装分析服务。
  - D. 错误：不能在运行 Windows Server 2008 R2 SP1 Enterprise 版且配置为 Server Core 的计算机上安装报表服务。

- 4. 正确答案：B 和 C
  - A. 错误：不能在 Windows 7 Ultimate (x64) 版上部署 SQL Server 2012 Enterprise 版的 64 位版本。只能在 Windows Server 2008 和 Windows Server 2008 R2 上安装此版本的 SQL Server 2012。
  - B. 正确：可以在 Windows Server 2008 R2 SP1 (x64) Standard 版上部署 SQL Server 2012 Enterprise 版的 64 位版本。
  - C. 正确：可以在 Windows Server 2008 SP2 (x64) Enterprise 版上部署 SQL Server 2012 Enterprise 版的 64 位版本。
  - D. 错误：不能在 Windows Server 2003 R2 (x64) Enterprise 版上部署 SQL Server 2012 Enterprise 版的 64 位版本。

- 5. 正确答案：B
  - A. 错误：SQLIO 用于执行基准测试以确定存储子系统的 I/O 容量。
  - B. 正确：可以使用 SQLIOSim 模拟读取、写入、检查点、备份、排序和读取前置活动。
  - C. 错误：SQLIOStress 是 SQLIOSim 的早期版本，适用于 SQL Server 2000。不能将 SQLIOStress 与 SQL Server 2012 配合使用。
  - D. 错误：Chkdsk 是用于检查磁盘错误的实用工具。不能使用 Chkdsk 模拟 SQL 活动作为一种基准测试形式。

## 课程 2

- 1. 正确答案：A
  - A. 正确：Integration Services 将包存储在数据库引擎实例中，并使用 SQL Server Agent 对这些包进行计划。如果没有本地数据库引擎实例，SSIS 包将在启动它们的服务器上运行。
  - B. 错误：运行已安装 SSIS 的 ETL 服务器上本地 SSIS 包不需要 SSRS。必须安装本地数据库引擎实例才能在本地运行 SSIS 包。
  - C. 错误：运行已安装 SSIS 的 ETL 服务器上本地 SSIS 包不需要 SSAS。必须安装本地数据库引擎实例才能在本地运行 SSIS 包。
  - D. 错误：运行已安装 SSIS 的 ETL 服务器上本地 SSIS 包不需要客户端工具 SDK。必须安装本地数据库引擎实例才能在本地运行 SSIS 包。

- 2. 正确答案：C
  - A. 错误：客户端工具 SDK 包含面向程序员的软件开发工具包。它不允许在运行 64 位操作系统的计算机上以 32 位模式运行 SSIS 包。
  - B. 错误：数据质量客户端允许针对数据质量服务器执行数据质量操作。不能使用此功能在运行 64 位操作系统的计算机上以 32 位模式运行 SSIS 包。
  - C. 正确：安装 SQL Server 数据工具共享功能允许在运行 64 位操作系统的计算机上以 32 位模式运行 SSIS 包。
  - D. 错误：客户端工具向后兼容性可为以前版本的产品中创建的包提供向后兼容性，但不允许在运行 64 位操作系统的计算机上以 32 位模式运行 SSIS 包。

- 3. 正确答案：B
  - A. 错误：此路径由数据库引擎使用，而非分析服务。
  - B. 正确：配置分析服务的基于程序的防火墙规则时使用此路径。
  - C. 错误：此路径由集成服务使用，而非分析服务。
  - D. 错误：此路径由报表服务使用，而非分析服务。

- 4. 正确答案：C
  - A. 错误：不能使用 SQL Server Management Studio 从 SQL Server 2012 部署中删除已安装的功能。
  - B. 错误：不能使用 SQL Server 配置管理器从 SQL Server 2012 部署中删除已安装的功能。
  - C. 正确：使用控制面板中的“添加/删除程序”或 Setup.exe 命令行实用工具删除已安装的功能。
  - D. 错误：不能使用 SQL Server 安装中心从 SQL Server 2012 部署中删除已安装的功能。可以使用 SQL Server 安装中心向现有部署添加新功能。

- 5. 正确答案：D
  - A. 错误：SQL Server 安装程序生成名为 ConfigurationFile.ini 的文件来存储安装设置。安装程序不会生成名为 ConfigurationFile.xml 的文件。
  - B. 错误：SQL Server 安装程序生成名为 ConfigurationFile.ini 的文件来存储安装设置。安装程序不会生成名为 Setup.ini 的文件。
  - C. 错误：SQL Server 安装程序生成名为 ConfigurationFile.ini 的文件来存储安装设置。安装程序不会生成名为 Setup.xml 的文件。
  - D. 正确：SQL Server 安装程序生成名为 ConfigurationFile.ini 的文件来存储安装设置。

## 案例场景 1

- 1. 可以在运行 Windows Server 2008 R2 SP1 和 Windows Server 2008 SP2 (x64) 的计算机上安装 SQL Server 2012 Enterprise (x64) 版。
- 2. 应部署 SQL Server 2012 Developer (x64) 版，因为它与 SQL Server Enterprise (x64) 版具有相同的功能，主要区别在于许可和生产环境中的使用。

## 案例场景 2

- 1. 在尝试安装 SQL Server 2012 之前，应确保操作系统磁盘上有至少 4 GB 的可用空间。
- 2. 可以在安装第一台服务器时生成配置文件，然后使用该配置文件部署其他服务器，从而确保悉尼、珀斯和阿德莱德的 SQL 服务器配置相同。

## 配置和管理 SQL Server 实例

### 本章考试目标：

- 配置 SQL Server 实例。
- 管理 SQL Server 实例。

SQL Server 实例是托管在同一台计算机上的数据库引擎、分析服务和报表服务的独立部署。每个实例可以安装一个数据库引擎、一个分析服务和一个报表服务。每个实例都有自己的程序文件、目录和安全配置。在一个实例中能够创建和删除数据库的用户可能没有权限更改托管在另一个实例上的数据库，即使两个实例都安装在同一台主机上。同一主机上的多个实例使您可以多次部署 SQL Server，而无需多次部署操作系统。在同一台主机上部署多个 SQL Server 实例还有许可权益。SQL Server 2012 允许您在单个主机服务器上部署最多 50 个数据库引擎实例。

### 本章课程：

- 课程 1：配置 SQL Server 实例 62
- 课程 2：管理 SQL Server 实例 80

### 开始之前

要完成本章中的课程，请确保您已：

- 完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 完成第 1 章“规划和安装 SQL Server 2012”中课后练习概述的设置任务。

本章不需要其他配置。




### 第 1 课：配置 SQL Server 实例

实例级选项有时也被称为 SQL Server 选项。本课介绍如何配置 SQL Server 实例级选项，例如内存使用、填充因子、处理器和 I/O 亲和性。你还将了解模型数据库和数据库邮件。

完成本课后，你将能够：

- 配置 SQL 实例仅使用特定 CPU。
- 配置服务器级设置，例如内存分配。
- 配置数据库邮件。
- 配置包含 Microsoft 分布式事务协调器 (MSDTC) 的群集实例。
- 使用模型数据库配置和标准化数据库。

预计课程时间：60 分钟

### 实例级设置

可以互换使用数据库引擎设置、实例设置和服务器设置。提到 SQL Server 服务器设置时，指的是针对实例的设置，而不是适用于主机计算机上每个 SQL Server 实例的设置。在“服务器属性”对话框中配置设置时，这些设置仅适用于正在配置的实例，而不适用于安装在同一主机计算机上的其他数据库引擎实例。你将在第 2 课“管理 SQL Server 实例”中了解有关安装其他实例的更多信息。

可以通过“服务器属性”对话框配置实例级设置，例如填充因子以及最小和最大内存使用量。可以在 SQL Server Management Studio 中右键单击特定实例，然后选择“属性”来访问此对话框。如图 2-1 所示，“服务器属性”对话框包含以下页面：

- -**常规** 查看实例的常规信息，包括主机操作系统、根目录和服务器排序规则。无法修改此页面上的设置。
- -**内存** 配置实例内存选项，包括最小值、最大值、索引创建内存和每个查询的最小内存。
- -**处理器** 配置处理器亲和性和 I/O 亲和性，限制工作线程，提升服务器优先级，并使用 Windows 纤程（轻量级池）。
- -**安全** 配置服务器身份验证、登录审核、服务器代理帐户、通用准则符合性、C2 审计跟踪和跨数据库所有权链。
- 连接 配置最大连接数；查询调控器和默认连接选项，是否允许远程连接，以及服务器之间通信是否需要分布式事务。
- 数据库设置 配置默认索引填充因子、默认备份介质保留期、恢复和数据库默认位置。
- 高级 配置 FILESTREAM 选项；启用包含的数据库；以及触发器触发、两位数年份截止、网络数据包大小、远程登录超时和并行选项。
- 权限 配置实例级权限。

![](img/59f8a99a90772f125fba7c8bc5614a94_88_0.png)

图 2-1 “服务器属性”常规页面

### 配置内存分配

默认情况下，SQL Server 2012 实例会动态使用内存，定期查询主机操作系统以确定可用空闲内存量，并根据需要将内存释放回主机以避免分页。如果实例需要更多内存且内存可用，SQL Server 2012 实例将从主机操作系统请求内存。

可以使用 Min Server Memory 和 Max Server Memory 实例级设置来配置 SQL Server 2012 实例使用的内存量（以兆字节为单位）。最小服务器内存值可确保实例具有最小内存分配。实例在启动时不会使用此量的内存，但当客户端负载达到此量时，如果这会导致低于此值，SQL Server 2012 将不会将内存释放回操作系统。如果实例从未使用指定的最小量，则该量不会由实例保留，内存将释放回操作系统。

> **考试提示**
> 请记住，如果未使用最小保留内存，则最小保留不会生效。

当 SQL Server 2012 在 32 位操作系统上运行时，可分配的最小内存值最低为 64 MB。如果 SQL Server 2012 在 64 位操作系统上运行，可分配的最小内存值最低为 128 MB。最小服务器内存的默认设置为 0，最大服务器内存的默认设置为 2,147,483,647 MB。设置为 0 表示未设置最小服务器内存值。可以在实例属性的“内存”页面上配置这些值，如图 2-2 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_89_0.png)

图 2-2 “服务器属性”内存页面

启用高级选项后，可以使用 sp_configure 配置最大和最小服务器内存。例如，要将实例配置为使用最小 1024 MB 内存和最大 8,096 MB 内存，请使用以下查询：

```
EXEC sys.sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
EXEC sys.sp_configure 'min server memory', 1024;
GO
EXEC sys.sp_configure 'max server memory', 4096;
GO
RECONFIGURE;
GO
```

如果在单个主机服务器上部署了多个数据库引擎实例，可以使用以下策略来管理内存：

- 使用最大服务器内存限制每个实例使用的内存量。根据预期的实例用量分配内存。确保分配的总内存不超过主机系统的总物理内存。此策略的缺点是，当其他实例可能未充分使用其分配量时，会将实例限制在上限。
- 使用最小服务器内存为每个实例建立最小内存设置。确保最小内存总和比主机系统的总物理内存少 1 或 2 GB。此策略的优点是，在可能的情况下允许实例使用超过固定分配量的内存。
- 如果不执行任何操作，主机操作系统将按先到先得的原则分配内存。SQL Server 2012 不会尝试在实例之间平衡内存使用，这意味着在发生争用时，内存可能分配不均。为避免这种情况，Microsoft 建议在托管多个 SQL Server 2012 实例的计算机上使用最大服务器内存或最小服务器内存分配策略。

### 更多信息：内存分配

可以在 http://msdn.microsoft.com/en-us/library/ms178067(v=SQL.110).aspx 上了解有关内存分配的更多信息。

### 配置处理器和 I/O 亲和性

处理器亲和性将特定服务器处理器分配给特定线程。这消除了处理器重新加载，并减少了跨处理器的线程迁移。I/O 亲和性将实例的磁盘 I/O 绑定到特定 CPU 集。在实例“服务器属性”对话框的“处理器”页面上配置处理器和 I/O 亲和性，如图 2-3 所示。每个实例的默认设置是为主机服务器上的所有处理器自动配置处理器亲和性掩码和 I/O 亲和性掩码。

![](img/59f8a99a90772f125fba7c8bc5614a94_91_0.png)

图 2-3 “服务器属性”处理器页面

通过 SQL Server Management Studio 配置亲和性时，不能为同一处理器同时配置处理器亲和性和 I/O 亲和性。可以使用 Transact-SQL 为同一处理器配置处理器亲和性和 I/O 亲和性，但不建议这样做，并且会降低性能。

若根据服务器工作负载将 SQL 工作线程分布到 CPU 2 和 3，请使用以下 Transact-SQL 语句：

```
ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 2, 3
```

若根据服务器工作负载将 SQL 工作线程分布到所有 CPU，请使用以下命令：

```
ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = AUTO
```

> **更多信息：亲和性**
> 
> 可以在 http://technet.microsoft.com/en-us/library/ms186255(SQL.110).aspx 上了解有关处理器亲和性的更多信息。

还可以在 Transact-SQL 中将 sp_configure 与 affinity mask 选项一起用于配置处理器亲和性。affinity mask 选项和 affinity64 mask 选项（用于处理器超过 32 个的情况）将在未来版本的 SQL Server 中删除，应尽可能避免使用，因为它们只能在最多拥有 64 个处理器的服务器上使用。




你不能使用 ALTER SERVER CONFIGURATION 语句配置 I/O 亲和性，而必须改用带有 affinity I/O mask 选项的 sp_configure。Microsoft 建议不要修改 affinity I/O mask 的默认设置。

> **有关 AFFINITY I/O MASK 选项的详细信息**
>
> 可以在 http://msdn.microsoft.com/en-us/library/ms189629(v=SQL.110).aspx 上了解有关 affinity I/O mask 选项的详细信息。

> **考试提示**
>
> 了解处理器亲和性与 I/O 亲和性之间的区别。

## 配置填充因子

填充因子决定在创建或重建索引时，每个叶级页中填充数据的空间百分比。剩余空间用于未来增长。填充因子配置为 1 到 100 之间的百分比值。服务器范围的默认值为 0。可以在单个索引级别和服务器级别配置填充因子。你将在第 10 章“索引和并发”中了解有关配置索引的更多信息。

> **注释 填充因子**
>
> 填充因子值 100 和 0 在功能上相同。

可以在服务器属性的“数据库设置”页面上配置默认索引填充因子，如图 2-4 所示。这会为该实例配置填充因子，但不会为安装在同一台计算机上的其他实例配置。

可以使用 sp_configure 存储过程设置实例范围的填充因子值。只有在高级选项值设置为 1 时，才能按实例范围更改填充因子。例如，要将实例范围的填充因子配置选项设置为 90，请使用以下代码：

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'fill factor', 90;
GO
RECONFIGURE;
GO
```

![](img/59f8a99a90772f125fba7c8bc5614a94_93_0.png)

图 2-4 默认索引填充因子

## 数据库配置和标准化

model 数据库充当在 SQL Server 2012 实例上创建的所有新数据库的模板。这包括 tempdb 数据库，实例在每次启动时都会创建该数据库。创建新数据库涉及对 model 数据库的内容进行完整副本，包括所有数据库选项（例如恢复模型、Auto Close 和 Auto Shrink）。你对 model 数据库所做的任何修改都将应用于将来创建的数据库。

> **考试提示**
>
> 记住每个系统数据库的用途。

model 数据库具有表 2-1 中列出的默认选项。

表 2-1 model 数据库默认设置

| 数据库选项 | 默认值 |
|---|---|
| ALLOW_SNAPSHOT_ISOLATION | OFF |
| ANSI_NULL_DEFAULT | OFF |
| ANSI_NULLS | OFF |
| ANSI_PADDING | OFF |
| ANSI_WARNINGS | OFF |
| ARITHABORT | OFF |
| AUTO_CLOSE | OFF |
| AUTO_CREATE_STATISTICS | ON |
| AUTO_SHRINK | OFF |
| AUTO_UPDATE_STATISTICS | ON |
| AUTO_UPDATE_STATISTICS_ASYNC | OFF |
| CHANGE_TRACKING | OFF |
| CONCAT_NULL_YIELDS_NULL | OFF |
| CURSOR_CLOSE_ON_COMMIT | OFF |
| CURSOR_DEFAULT | GLOBAL |
| Database Availability Options | ONLINE MULTI_USER READ_WRITE |
| DATE_CORRELATION_OPTIMIZATION | OFF |
| DB_CHAINING | OFF |
| ENCRYPTION | OFF |
| NUMERIC_ROUNDABORT | OFF |
| PAGE_VERIFY | CHECKSUM |
| PARAMETERIZATION | SIMPLE |
| QUOTED_IDENTIFIER | OFF |
| READ_COMMITTED_SNAPSHOT | OFF |
| RECOVERY | FULL |
| RECURSIVE_TRIGGERS | OFF |
| Service Broker Options | DISABLE_BROKER |
| TRUSTWORTHY | OFF |

不能通过以下方式更改 model 数据库的属性：

- 添加文件或文件组，或删除主文件组、数据文件或日志文件。
- 修改排序规则。model 数据库使用服务器排序规则。
- 修改数据库所有者。model 数据库由 dbo 拥有。
- 删除数据库。
- 删除来宾用户。
- 启用更改捕获。
- 创建数据库镜像。
- 重命名 model 数据库或主文件组。
- 将 model 数据库设置为 OFFLINE。
- 将数据库或主文件组设置为 READ_ONLY。
- 使用 WITH ENCRYPTION 选项创建过程、视图或触发器。

可以在 SQL Server Management Studio 中 model 数据库的“选项”页面上，为在实例上创建的所有将来数据库配置恢复模型、Auto Close、Auto Shrink 和其他选项，如图 2-5 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_95_0.png)

图 2-5 model 数据库属性

可以使用带有 SET RECOVERY 选项的 ALTER DATABASE 语句来配置 model 数据库的恢复选项。例如，使用以下 Transact-SQL 语句将 model 数据库的恢复模型修改为 FULL：

```
USE [master]
GO
ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
GO
```

还可以将数据库恢复选项配置为 SIMPLE 或 BULK_LOGGED。你将在第 3 章“配置 SQL Server 2012 组件”中了解有关数据库恢复选项的更多信息。

Auto Close 决定在没有数据库连接时是否自动关闭数据库并释放其资源。可以使用带有 SET AUTO_CLOSE 选项的 ALTER DATABASE 语句通过 Transact-SQL 为 model 数据库配置 Auto Close。例如，使用以下 Transact-SQL 语句在 model 数据库上启用 Auto Close：

```
USE [master]
GO
ALTER DATABASE [model] SET AUTO_CLOSE ON WITH NO_WAIT
GO
```

启用 Auto Shrink 时，数据库引擎会自动收缩具有空闲空间的数据库。可以使用带有 SET AUTO_SHRINK 选项的 ALTER DATABASE 语句通过 Transact-SQL 在 model 数据库上配置 Auto Shrink 设置。例如，使用以下 Transact-SQL 语句在 model 数据库上启用 Auto Shrink：

```
USE [master]
GO
ALTER DATABASE [model] SET AUTO_SHRINK ON WITH NO_WAIT
GO
```

**有关 model 数据库的详细信息**

可以在 http://technet.microsoft.com/en-us/library/ms186388(SQL.110).aspx 上了解有关 model 数据库的更多信息。

## 分布式事务协调器

在故障转移群集上部署 SQL Server 2012 之前，需要确定是否要创建 Microsoft 分布式事务协调器 (MSDTC) 群集资源。仅安装数据库引擎组件时不需要 MSDTC 群集资源，但如果要安装数据库引擎的其他组件（例如 Integration Services），或打算使用分布式事务，则可能需要它。分布式事务是指运行于多个服务器上的事务。如果事务运行于同一服务器上托管的多个实例之间，则不需要 MSDTC。对于仅托管 Analysis Services 的实例，不需要 MSDTC。

可以使用故障转移群集管理器配置 MSDTC 以在群集中运行，如图 2-6 所示。未使用高可用性向导配置 MSDTC 不会阻止你在群集上安装 SQL Server 2012，但应用程序功能可能会受到影响。你将在第 8 章“群集和 AlwaysOn”中了解有关配置群集的更多信息。

**有关安装 Microsoft 分布式事务协调器的详细信息**

可以在 http://msdn.microsoft.com/en-us/library/ms189910(v=sql.110).aspx 上了解有关安装 Microsoft 分布式事务协调器的更多信息。

![](img/59f8a99a90772f125fba7c8bc5614a94_97_0.png)

图 2-6 使用故障转移群集管理器配置 MSDTC

> > **快速检查**
> >
> > - 如果要让所有将来的数据库都使用完整恢复模型，必须修改哪个系统数据库？
> >
> > **快速检查答案**
> >
> > - 必须修改 model 数据库，因为在实例上创建的所有新数据库都从 model 数据库继承设置。

## 配置数据库邮件

数据库邮件使 SQL Server 数据库引擎能够发送电子邮件消息。开发人员可以使用数据库邮件创建可以发送电子邮件的数据库应用程序。数据库邮件使用 SMTP 协议，因此任何兼容的 SMTP 服务器都可以接收消息。SQL Server 2012 上的数据库邮件具有以下属性：

- 数据库邮件进程与 SQL Server 数据库引擎隔离。如果数据库邮件进程失败，SQL Server 会将消息排队，直到其可用为止。
- 数据库邮件可以使用多个目标 SMTP 服务器。如果一个 SMTP 服务器不可用，数据库邮件会通过另一台服务器路由邮件。
- 数据库邮件可感知群集，并可以安装在故障转移群集上。
- 可以在 SQL Server 实例内配置多个邮件配置文件。SQL 应用程序开发人员在发送消息时选择适当的配置文件。





数据库邮件存储过程默认处于禁用状态。只能使用数据库邮件传输消息；必须是 msdb 数据库中 DatabaseMailUserRole 数据库角色的成员。

配置数据库邮件的步骤如下：

- 1. 打开 SQL Server Management Studio。
- 2. 在 Management 节点下右键单击 Database Mail，然后单击 Configure Database Mail。这将启动数据库邮件配置向导。单击 Next。
- 3. 在图 2-7 所示的 Select Configuration Task 页面上，选择 Set Up Database Mail By Performing The Following Tasks，然后单击 Next。

![](img/59f8a99a90772f125fba7c8bc5614a94_98_0.png)

### 图 2-7 选择配置任务

- 4. 在 Microsoft SQL Server Management Studio 对话框中（告知数据库邮件功能不可用），单击 Yes。
- 5. 在 New Profile 页面上，提供配置文件名称和说明，然后单击 Add。
- 6. 在 New Database Mail Account 对话框中（如图 2-8 所示），提供电子邮件帐户详细信息并单击 OK。在 New Profile 页面上，单击 Next。

![](img/59f8a99a90772f125fba7c8bc5614a94_99_0.png)

### 图 2-8 新建数据库邮件帐户对话框

- 7. 在 Manage Profile Security 页面上，单击 Next。
- 8. 在 Configure System Parameters 页面上（如图 2-9 所示），为 Account Retry Attempts 和其他设置选择值，然后单击 Next。

![](img/59f8a99a90772f125fba7c8bc5614a94_99_1.png)

### 图 2-9 配置数据库邮件系统参数

- 9. 在 Complete The Wizard 页面上，单击 Finish。

运行 Configure Database Mail 向导时，可以选择启用数据库邮件。还可以使用带有 Database Mail XPs 选项的 sp_configure 存储过程启用数据库邮件。要使用 sp_configure 启用数据库邮件，请使用以下代码：

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'Database Mail XPs', 1;
GO
RECONFIGURE;
GO
```

可以通过将 Database Mail XPs 值更改为 0 来禁用数据库邮件。

## 考试提示

请记住启用数据库邮件所使用的存储过程。

可以使用 sysmail_add_account_sp 存储过程创建数据库邮件帐户。例如，要创建名为 Example 且使用地址 example@contoso.com 和 SMTP 服务器 smtp.contoso.com 的数据库邮件帐户，请使用以下代码：

```
EXECUTE msdb.dbo.sysmail_add_account_sp
@account_name = 'Example',
@email_address = 'example@contoso.com',
@mailserver_name = 'smtp.contoso.com';
```

## 更多信息 SYSMAIL_ADD_ACCOUNT_SP

可以在 http://msdn.microsoft.com/en-us/library/ms182804(v=sql.110).aspx 上了解有关 sysmail_add_account_sp 的更多信息。

可以使用 sysmail_configure_sp 存储过程配置数据库邮件系统参数。使用此存储过程，可以配置帐户重试次数、帐户重试延迟、外部邮件进程保持活动的时间、附件编码、最大附件大小、禁止的附件扩展名以及日志记录级别。例如，要将数据库邮件配置为在认为帐户不可达之前重试 15 次，请使用以下代码：

```
EXECUTE msdb.dbo.sysmail_configure_sp
'AccountRetryAttempts', '15';
```

## 更多信息 SYSMAIL_CONFIGURE_SP

可以在 http://msdn.microsoft.com/en-us/library/ms186321(v=sql.110).aspx 上了解有关 sysmail_configure_sp 的更多信息。

数据库邮件配置文件确定哪些用户可以使用数据库邮件发送消息：

- 公共配置文件可被任何邮件托管数据库的所有用户访问。
- 私有配置文件只能被邮件托管数据库的特定用户访问。要配置私有配置文件，该用户必须是 msdb 数据库用户。

在 Manage Profile Security 页面上配置公共配置文件和私有配置文件设置，该页面可通过数据库邮件配置向导访问，如图 2-10 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_101_0.png)

### 图 2-10 管理配置文件安全页面

## 更多信息 数据库邮件配置

可以在 http://technet.microsoft.com/en-us/library/ms189635(SQL.110).aspx 上了解有关数据库邮件配置的更多信息。

## 练习 配置 SQL Server 2012 实例级设置

在本练习中，应用课程中所学知识执行 SQL Server 配置任务，包括为实例配置内存和填充因子设置、配置数据库邮件以及配置 model 数据库的属性。

## 练习 1 配置最小内存和填充因子

在本练习中，你将为 SQL Server 2012 实例配置最小内存和默认填充因子设置。要完成本练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。
- 2. 打开 SQL Server Management Studio 并连接到 SQL-A 上的默认实例。
- 3. 使用 sp_configure 将实例 SQL-A 使用的服务器最小内存设置为 512 MB。
- 4. 使用 sp_configure 将 SQL-A 实例上的默认填充因子设置为 90%。

## 练习 2 在 SQL-A 上配置数据库邮件

在本练习中，你将在服务器 SQL-A 上配置数据库邮件。要完成本练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。
- 2. 打开 SQL Server Management Studio。
- 3. 使用 sp_configure 启用数据库邮件。
- 4. 启动数据库邮件配置向导并创建名为 DBMail 的新配置文件。
- 5. 使用以下设置创建新的数据库邮件帐户：
  - 帐户名称: sql-a
  - 电子邮件地址: sql-a@contoso.com
  - 服务器名称: smtp.contoso.com
  - SMTP 身份验证: 匿名身份验证
- 6. 将 DBMail 配置为默认公共配置文件。
- 7. 配置以下数据库邮件系统参数：
  - 帐户重试次数: 5
  - 帐户重试延迟 (秒): 120
  - 数据库邮件可执行文件最小生存期 (秒): 800
- 8. 使用 sysmail_configure_sp 将帐户重试次数值更改为 10。

## 练习 3 配置新数据库标准化

在本练习中，你将配置 model 数据库，以确保在实例 SQL-A 上创建的所有未来数据库都将使用简单恢复模型，并启用自动收缩和自动关闭。要完成本练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 编辑 model 数据库的属性，并将数据库配置为使用简单恢复模型。
- 2. 使用 Transact-SQL 在 model 数据库上启用自动收缩和自动关闭。
- 3. 创建名为 Exemplar 的新数据库。验证该数据库是否使用简单恢复模型，并配置为自动收缩和自动关闭。

Microsoft 不建议在数据库（尤其是 model 数据库）上配置自动收缩和自动关闭。除非数据库是只读的，否则自动收缩会导致碎片问题，而自动关闭会在中负载和重负载场景中导致性能问题。

## 课程摘要

- 可以通过服务器属性对话框配置实例级设置，例如填充因子、最小内存使用量、最大内存使用量、处理器和 I/O 亲和性。
- 可以使用 sp_configure 存储过程配置最小服务器内存、最大服务器内存、填充因子和 I/O 亲和性。可以使用 sp_configure 配置处理器亲和性，但 ALTER SERVER CONFIGURATION 是首选方法。
- 处理器亲和性将实例绑定到特定处理器，而不是主机服务器上的所有处理器。
- 最大内存策略为每个实例分配最大内存量。最小内存策略为每个实例分配最小内存量，并允许实例根据需要使用可用的额外空闲内存。
- model 数据库充当所有新数据库的模板。使用 ALTER DATABASE 语句修改 model 数据库。
- 当事务跨多个服务器运行时，需要 MSDTC。应在群集上安装数据库引擎之前将其配置为群集资源。
- 数据库邮件使实例能够发送电子邮件消息。可以使用 sp_configure 存储过程启用数据库邮件。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

- 1. 你最近从运行 Windows Server 2008 R2 操作系统的计算机中删除了一个 SQL 2012 数据库引擎实例。在删除该实例之前，你已配置亲和性，使默认实例使用 CPU 0 和 1，第二个实例使用 CPU 2 和 3。你希望确保默认实例可以使用主机可用的所有处理器。以下哪个命令可用于实现此目标？





A. ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = AUTO
B. ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 2,3
C. ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0,1
D. ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0,4

2. 你已在 SQL Server 2012 默认实例上运行以下命令：
EXEC sys.sp_configure 'show advanced options', 1;
GO

必须运行以下哪个命令才能配置实例，使实例使用的最大内存不超过 4,096 MB？（每个答案都呈现完整解决方案的一部分。选择两个。）
A. RECONFIGURE;
GO
B. EXEC sys.sp_configure 'min server memory', 1024;
GO
C. EXEC sys.sp_configure 'min server memory', 4096;
GO
D. EXEC sys.sp_configure 'max server memory', 4096;
GO

3. 你想确保实例的磁盘输入/输出操作绑定到特定处理器。为了实现此目标，应配置以下哪项？
A. 最小服务器内存
B. 最大服务器内存
C. 处理器亲和性
D. I/O 亲和性

4. 你想确保在 SQL 2012 实例上创建的所有未来数据库都配置为自动收缩。为了实现此目标，应修改以下哪个系统数据库？
A. master
B. model
C. msdb
D. tempdb

5. 应使用哪个存储过程在实例上启用数据库邮件？
A. sp_monitor
B. sp_configure
C. sp_rename
D. sp_depends

### Lesson 2: 管理 SQL Server 实例

本课介绍安装 SQL Server 的其他实例、管理单实例和多实例部署的软件更新、使用资源调控器管理实例内的资源、循环错误日志，以及使用 Windows 系统资源管理器管理实例之间的资源。

## 本课结束后，你将能够：

- 安装其他实例。
- 更新管理。
- 使用资源调控器管理资源使用情况。
- 管理实例交互。
- 配置错误日志循环。

预计课程时间：60 分钟

## 安装其他实例

SQL Server 2012 在单台主机计算机上最多支持 50 个数据库引擎实例，在故障转移群集上最多支持 25 个实例。实例是在同一台主机计算机上功能独立的 SQL Server 2012 功能部署，并具有独立的程序文件和数据目录。对一个实例应用服务包或软件更新不会更新其他实例，除非你指定如此。分配给一个实例的 SQL Server 管理员角色的用户或组可能在任何其他实例上没有该角色，即使服务器托管了那些其他实例。

实例不仅可以托管 SQL Server 数据库引擎的独立副本。你可以在 SQL Server 2012 中单独或一起将以下功能部署为独立实例：

- 数据库引擎服务
  - SQL Server 复制
  - 面向搜索的全文和语义提取
  - 数据质量服务
- 分析服务
- 本机报告服务

虽然可以将命名实例作为主机上的第一个实例进行安装，但在大多数情况下，计算机上安装的第一个实例是默认实例。（默认实例的名称是其安装所在主机的名称。）实例名称具有以下属性和限制：

- 它们不区分大小写。
- 如果将 MSSQLServer 指定为实例名，安装例程将安装默认实例。如果主机上已存在默认实例，安装程序会向你显示错误。
- 不能使用名称 DEFAULT 或任何其他保留关键字，例如 ADD、ALL、EXECUTE、ALTER、PRIMARY 或 RECONFIGURE。可在 http://msdn.microsoft.com/en-us/library/ms143507.aspx 上找到保留关键字的完整列表。
- 实例名称最多可包含 16 个字符。
- 实例名称的第一个字符必须是字母。这可以包括其他字符集（如西里尔字母）中的字符。
- 实例名称中不能使用反斜杠 (\)、逗号 (,)、冒号 (:)、分号 (;)、单引号 (')、和号 (&)、嵌入空格或 at 符号 (@)。

若要使用 GUI 安装其他 SQL Server 数据库引擎实例，请执行以下步骤：

1. 从“开始”菜单的 Microsoft SQL Server 2012 文件夹的“配置工具”文件夹中打开 SQL Server 安装中心。当出现用户帐户控制对话框时，单击“是”。
2. 在 SQL Server 安装中心对话框中，单击“安装”，然后选择“新 SQL Server 独立安装或向现有安装添加功能”。在“浏览文件夹”对话框中，指定 SQL Server 2012 安装文件的位置。
3. 在“安装支持规则”页上，单击“显示详细信息”以验证不存在任何问题，尽管由于你正在安装其他实例，这种情况不太可能发生。单击“确定”。
4. 安装将检查更新。单击“下一步”。在“安装支持规则”页上，验证所有步骤均已通过，然后单击“下一步”。
5. 在“安装类型”页上，选择“执行 SQL Server 2012 的新安装”，如图 2-11 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_107_0.png)

### 图 2-11 安装新实例

6. 在“产品密钥”页上，输入产品密钥或在评估版和 Express 版之间进行选择。单击“下一步”。
7. 在“许可条款”页上，启用“我接受许可条款”，然后单击“下一步”。
8. 在“设置角色”页上，选择“SQL Server 功能安装”，然后单击“下一步”。
9. 在“功能选择”页上，选择“数据库引擎服务”，然后单击“下一步”。
10. 在“安装规则”页上，单击“下一步”。
11. 在“实例配置”页上（如图 2-12 所示），输入备用实例的名称。必须遵守本课前面所述的实例名称规则。如有必要，还可以选择备用实例目录。单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_108_0.png)

### 图 2-12 实例配置页

12. 查看磁盘空间要求，然后单击“下一步”。

13. 查看服务帐户和排序规则设置，然后单击“下一步”。

14. 在“数据库引擎配置”页上，选择身份验证模式以及哪些用户将担任 SQL Server 管理员角色。还可以指定实例数据目录的选项以及是否为实例启用了 FILESTREAM。

15. 单击两次“下一步”，然后单击“安装”。单击“关闭”以关闭安装向导。

若要从命令行安装其他实例（无论是在带有传统 GUI 的受支持主机上，还是在 Windows Server 2008 R2 的兼容 Server Core 安装上），请使用带有 /Action=Install 和 /Features=SQLEngine 选项的 Setup.exe 命令。例如，若要安装名为 Alternate 的其他数据库引擎实例，并将 Contoso\Kim_Akers 用户帐户设置为担任 SQL Server 管理员角色，请使用以下命令：

```
Setup.exe /qs /Action=Install /Features=SQL Engine /InstanceName=Alternate /SQLSYSADMINACCOUNTS="Contoso\Kim_Akers" /IAcceptSQLServerLicenseTerms
```

> **考试提示**
> 
> 虽然可以更改默认排序规则，但此过程需要大量精力，通常更简单的做法是添加具有不同默认排序规则的新实例。你可以使用 CREATE DATABASE 语句的 COLLATE 子句创建具有不同排序规则的数据库，这与默认排序规则无关。

## 快速检查

- 在故障转移群集上可以安装多少个 SQL Server 2012 实例？

## 快速检查答案

- 在故障转移群集上最多可以安装 25 个 SQL Server 2012 实例。

## 部署软件更新和修补程序管理

在部署了单个 SQL Server 2012 实例的计算机上，软件更新部署和修补程序管理非常简单：你可以配置 Windows Update 从 Microsoft Update 或组织的本地 Windows Server Update Services (WSUS) 服务器检索 SQL Server 2012 更新，也可以手动下载和部署更新。在安装了多个 SQL Server 2012 实例的主机计算机上部署更新则更复杂，因为每个实例都有其自身独立的程序文件。部署更新时，请考虑以下事项：

- 必须同时更新与 SQL Server 2012 实例关联的所有功能。例如，如果在某个实例中部署了分析服务和数据库引擎，则必须同时更新两者。
- 共享功能（如管理工具和集成服务）必须更新到最新更新。如果你在同一主机上有两个实例的部署，并且只想更新其中一个，则必须确保更新适用于共享功能。
- 安装实例时，可以将 SQL Server 指向包含更新文件的文件夹，或让安装过程从 Microsoft Update 服务器或本地 WSUS 服务器检索更新。还可以将更新滚集成 SQL Server 2012 安装介质。

在部署更新之前，应执行以下操作：

- 备份 master、msdb 和 model 数据库，以确保在出现问题时可以回滚到之前的配置。
- 备份分析服务数据库、配置文件和存储库。
- 验证系统数据库是否有足够的可用空间（如果未配置自动增长）。每个系统数据库应有 500 KB 或更多可用空间。可以在 master 和 msdb 数据库上运行 sp_spaceused 存储过程来确定可用空间的大小。
- 停止与 SQL Server 2012 建立连接的服务和应用程序，例如 SQL Server Management Studio 和 SQL Server Data Tools。

请记住，服务器上的每个实例都有其自身独立的程序文件。这意味着，如果在同一台主机服务器上部署了多个 SQL Server 2012 实例，你


应用更新和服务包时必须小心。您需要选择是更新所有实例还是仅更新特定实例。您可以使用数据库的图形安装程序来控制要更新的实例。图 2-13 显示了在存在两个数据库引擎实例时，将服务包 1 应用于 SQL Server 2008 R2 部署的情况。SQL Server 2012 很可能会使用相同的界面。

![](img/59f8a99a90772f125fba7c8bc5614a94_110_0.png)

图 2-13 SQL Server 2008 R2 服务包 1

您还可以通过从命令行启动更新来管理要更新的实例。要更新单个 SQL Server 2012 实例和所有共享组件，请使用 InstanceName 参数或 InstanceID 参数。例如，要更新实例 ALTERNATE，请使用：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /InstanceName=ALTERNATE
```

要更新主机计算机上所有 SQL Server 2012 实例和所有共享组件，请使用以下命令：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /AllInstances
```

要仅更新 SQL Server 共享组件而不更新特定数据库实例，请使用以下命令：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch
```

您还可以使用命令行从特定实例和所有共享组件中删除更新。例如，要从实例 ALTERNATE 中删除更新，请使用：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=RemovePatch /InstanceName=ALTERNATE
```

删除更新时，请确保按应用更新的相反顺序删除更新。例如，如果您按 A、B、然后 C 的顺序应用了更新，则需要按 C、B、然后 A 的顺序删除它们。

**更多信息 安装更新**
您可以在 http://msdn.microsoft.com/en-us/library/dd638066.aspx 上了解有关安装更新的更多信息。

## 配置资源调控器

资源调控器是 SQL Server 2012 的一项功能，可让您在 SQL Server 2012 数据库引擎实例内对 CPU 和内存资源的消耗设置限制。资源调控器有以下限制：

- 您只能将其与 SQL Server 数据库引擎一起使用。您不能使用资源调控器来管理 Analysis Services、Integration Services 或 Reporting Services 的系统资源。
- 您不能使用资源调控器在 SQL Server 数据库引擎实例之间执行工作负载监视或工作负载管理。
- 资源调控器仅适用于 SQL Server 2012 数据库引擎管理的 CPU 带宽和内存。
- 联机事务处理 (OLTP) 查询通常很短，且不会使用 CPU 足够长的时间以使资源调控器约束适用。

您可以使用以下方法启用资源调控器：

- 在 SQL Server Management Studio 中，展开管理节点，编辑资源调控器属性，并选择启用资源调控器，如图 2-14 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_111_0.png)

图 2-14 启用资源调控器

- 使用以下 Transact-SQL 语句：

```
ALTER RESOURCE GOVERNOR RECONFIGURE;
GO
```

要使用 SQL Server Management Studio 禁用资源调控器，请编辑资源调控器属性，并在资源调控器属性对话框中清除启用资源调控器复选框。您也可以使用以下 Transact-SQL 语句禁用资源调控器：

```
ALTER RESOURCE GOVERNOR DISABLE;
GO
```

**更多信息 资源调控器**
您可以在 http://msdn.microsoft.com/en-us/library/bb933866(v=SQL.110).aspx 上了解有关资源调控器的更多信息。

## 资源池

资源池表示可用于 SQL Server 2012 数据库引擎实例的物理资源子集。每个资源池可以托管一个或多个工作负载组。当会话开始时，资源调控器分类器将会话分配给工作负载组。会话通过资源池分配给工作负载组的资源运行。SQL Server 有两个内置资源池：内部资源池和默认资源池。您可以根据需要添加其他用户定义的资源池。内部资源池和默认资源池具有以下功能：

- 内部池表示 SQL Server 实例使用的资源。您不能更改内部池，且内部池的资源消耗不受限制。内部池中的工作负载对服务器功能至关重要。资源调控器使内部池能够对其他池施加压力，即使这意味着违反为这些池设置的限制。
- 默认池是第一个预定义用户池。您可以修改默认组以添加更多用户定义的组，但不能删除默认组。

资源池有两个组件。第一个组件是独占的，不与其他池重叠。这允许为每个资源池保留最小资源。第二个组件与其他池共享，用于定义最大资源消耗。您可以通过为处理器和内存资源指定最小值 (MIN) 或最大值 (MAX) 来分配资源。所有资源池中 MIN 值的总和不能超过服务器资源的 100%。MAX 值必须大于 MIN 值，最高可达 100%。如果为任何资源池分配了 MIN 值，则其他池的 MAX 值不能超过 100% 减去所有其他池中 MIN 值之和。例如，如果将默认池和内部池的 MIN 值均设置为 10%，则第三个池的 MAX 值将自动调整为服务器资源的 80%。

要创建资源池，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，使用对象资源管理器，右键单击管理\资源调控器节点，然后选择属性。
- 2. 在资源池网格中，单击带星号 (*) 标记的列。
- 3. 在名称列中，输入资源池名称。选择最小或最大 CPU 值以及最小或最大内存值。单击确定以保存更改。

要使用 Transact-SQL 创建资源池，请使用 CREATE RESOURCE POOL 语句并指定适当的值。然后运行 ALTER RESOURCE GOVERNOR RECONFIGURE 语句以应用这些值。例如，要创建名为 poolAlpha 的资源池并为其分配最小 CPU 分配量 20%，请使用以下语句：

```
CREATE RESOURCE POOL poolAlpha
WITH (MIN_CPU_PERCENT = 20);
GO
ALTER RESOURCE GOVERNOR RECONFIGURE;
```

**更多信息 资源池**
您可以在 http://msdn.microsoft.com/en-us/library/hh510189(v=SQL.110).aspx 上了解有关资源池的更多信息。

## 工作负载组

工作负载组充当共享相似分类条件的会话请求的容器。工作负载组分配给资源池。有两个内置工作负载组：内部组和默认组。也可以创建用户定义的工作负载组。这些组可以从默认资源组移动到用户创建的资源组。请求在以下情况下被分类到默认组：

- 没有用于分类请求的条件。
- 请求被分类到不存在的工作负载组。
- 分类失败。

要使用 SQL Server Management Studio 创建工作负载组，请执行以下步骤：

- 1. 在对象资源管理器中导航到管理\资源调控器节点。
- 2. 右键单击将托管您要创建的工作负载组的资源池下的工作负载组文件夹，然后单击新建工作负载组。
- 3. 在资源池的工作负载组网格中，输入名称，然后配置值。图 2-15 显示名为 groupAlpha 的新工作负载组。单击确定。

![](img/59f8a99a90772f125fba7c8bc5614a94_114_0.png)

图 2-15 新建资源调控器工作组

您可以使用 CREATE WORKLOAD GROUP Transact-SQL 语句创建工作负载组，然后运行 ALTER RESOURCE GOVERNOR RECONFIGURE 语句。例如，使用以下语句创建与 poolAlpha 池关联的 groupBeta 工作负载组名称：

```
CREATE WORKLOAD GROUP groupBeta
USING poolAlpha;
GO
ALTER RESOURCE GOVERNOR RECONFIGURE;
GO
```

**更多信息 工作负载组**
您可以在 http://msdn.microsoft.com/en-us/library/hh510228(v=SQL.110).aspx 上了解有关工作负载组的更多信息。

**考试提示**
请记住资源池和工作负载组之间的区别。

## 资源调控器分类

资源调控器分类根据会话属性将传入会话分配给工作负载组。您可以创建分类器函数作为自定义分类逻辑的一种方式。例如，您可能会创建两个资源池，Night 和 Day。您会创建与这些资源池关联的同名工作负载组。创建这些资源池和工作负载组后，您会创建一个表来定义要使用的时间，以便


你可以将白天运行的会话分配给 Day，将夜间运行的会话分配给 Night。你可以使用以下 Transact-SQL 代码来实现：

```
USE master
GO
CREATE TABLE DayOrNight
(
    GroupName sysname not null,
    StartTime time not null,
    EndTime time not null
)
```

创建表后，你可以插入分类器在将工作负载组分配给特定会话时将使用的值。例如：

```
INSERT into DayOrNight VALUES('Day', '6:00 AM', '8:00 PM')
GO
```

配置完成后，你可以创建一个分类器函数，该函数将使用表中的信息来确定适当的工作负载组。示例函数的代码如下：

```
CREATE FUNCTION DayNightClassifier()
RETURNS sysname
WITH SCHEMABINDING
AS
BEGIN
    DECLARE @nameGroup sysname
    DECLARE @sessionTime time
    SET @sessionTime = CONVERT(time,GETDATE())
    SELECT TOP 1 @nameGroup = GroupName
    FROM dbo.DayOrNight
    WHERE StartTime <= @sessionTime and EndTime >= @sessionTime
    IF (@nameGroup is not null)
    BEGIN
        RETURN @nameGroup
    END
END
-- Use default workload group if no match is found
RETURN N'Default'
GO
```

创建分类器函数后，注册它并更新内存中配置。你可以对前面的示例使用以下 Transact-SQL 代码：

```
ALTER RESOURCE GOVERNOR with (CLASSIFIER_FUNCTION = dbo.DayNightClassifier)
ALTER RESOURCE GOVERNOR RECONFIGURE
GO
```

## 将 WSRM 与多个数据库引擎实例配合使用

Windows 系统资源管理器 (WSRM)（如图 2-16 所示）使你能够将系统资源分配给特定进程，例如不同的数据库引擎实例。这样你就可以将处理器资源分配给不同的实例，而这是使用资源管理器无法实现的，因为资源管理器仅按实例工作。

![](img/59f8a99a90772f125fba7c8bc5614a94_116_0.png)

**图 2-16** Windows 系统资源管理器 (WSRM)

你可以在运行 Windows Server 2008 和 Windows Server 2008 R2 操作系统的计算机上安装 WSRM。WSRM 允许你使用百分比 CPU 目标或处理器亲和性规则来管理处理器资源。Microsoft 建议不要通过 WSRM 使用 CPU 亲和性管理，而是使用数据库引擎处理器亲和性。但是，你可以使用基于百分比的资源管理，这在主机只能访问单个处理器的情况下很有用，例如在虚拟机中部署多个 SQL Server 数据库引擎实例时。

配置百分比 CPU 目标时，你可以使用以下方法之一分配最小 CPU 百分比：

- **按进程平均分配** CPU 带宽在匹配的进程之间均匀划分。此管理规则不允许子分配。

- **按用户平均分配** CPU 带宽在单个用户运行的匹配进程之间均等划分。这种资源分配方法不太适合在数据库引擎实例之间分配 CPU 带宽。

- **按会话平均分配** 此 CPU 带宽分配方案用于远程桌面服务并分配 CPU 带宽。这种资源分配方法不适合在数据库引擎实例之间分配 CPU 带宽。

你应该通过编辑每个实例的属性来配置每个实例的内存限制，而不是配置 WSRM 来为实例配置内存限制。

虽然你可以选择使用按进程平均分配资源策略来平衡所有需要 CPU 资源的进程之间的带宽，但你也可以配置自定义资源分配策略，仅在 SQL Server 实例或其他 SQL 特定服务（例如 Analysis Services）之间平衡 CPU 带宽。

若要配置 WSRM 资源分配策略来管理 SQL Server 实例的 CPU 分配，请执行以下常规步骤：

1. 安装 WSRM 功能。
2. 打开 WSRM 控制台。
3. 选择“进程匹配条件”节点。单击“新建进程匹配条件”，为要让 WSRM 平衡的每个数据库引擎实例或其他 SQL 2012 进程创建新的进程匹配条件。单个进程匹配条件可以包含多个服务和应用程序，如图 2-17 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_117_0.png)

**图 2-17** 新建进程匹配条件

单击“资源分配策略”并选择“新建资源分配策略”。提供策略名称，并为每个 SQL 实例添加进程匹配条件。图 2-18 显示了一个自定义资源分配策略，其中默认实例和备用实例已分配了 45% 的 CPU 带宽。

![](img/59f8a99a90772f125fba7c8bc5614a94_118_0.png)

**图 2-18** 自定义资源分配策略页面

4. 将自定义资源分配策略设置为管理策略。

**详细信息 Windows Server 资源管理器**
你可以在 http://technet.microsoft.com/en-us/library/cc753280(WS.10).aspx 上了解有关 WSRM 的详细信息

## 循环 SQL Server 错误日志

SQL Server 错误日志存储关于已成功完成的进程的信息，例如备份操作、批命令和脚本。它还存储指示问题或故障的系统信息消息。每次启动数据库引擎实例时，当前错误日志都会循环并重命名为 errorlog.1。名为 errorlog.1 的文件变为 errorlog.2，errorlog.2 变为 errorlog.3，依此类推，直到 errorlog.6。SQL Server 2012 默认设置保留当前错误日志和最近的五个错误日志。若要修改存储的错误日志数量，请使用 SQL Server Management Studio 右键单击“管理 \ SQL Server 日志”节点，选择“在循环之前限制错误日志的数量”，并选择最大错误日志数，如图 2-19 所示。你可以保留的最大错误日志数为 99。

![](img/59f8a99a90772f125fba7c8bc5614a94_119_0.png)

**图 2-19** 存储的错误日志

sysadmin 固定服务器角色的成员可以通过运行 sp_cycle_errorlog 存储过程来触发错误日志循环。例如，你可以在不重启数据库引擎实例的情况下，通过运行以下 Transact-SQL 代码来强制错误日志循环：

```
EXEC sp_cycle_errorlog;
GO
```

还存在一个类似的存储过程，可用于循环 SQL Server Agent 错误日志文件。你必须从 msdb 数据库运行 sp_cycle_agent_errorlog 存储过程。你可以使用以下 Transact-SQL 代码来完成此操作：

```
USE msdb;
GO
EXEC dbo.sp_cycle_agent_errorlog;
GO
```

**详细信息 SP_CYCLE_ERRORLOG**
你可以在 http://msdn.microsoft.com/en-us/library/ms188512(v=SQL.110).aspx 上了解有关 sp_cycle_errorlog 的详细信息。

## 实践 部署和配置其他 SQL Server 2012 实例

在此实践中，应用你所学的关于部署实例的知识。

## 练习 1 在计算机 SQL-A、SQL-B 和 SQL-CORE 上部署其他实例

在此练习中，你将在计算机 SQL-A、SQL-B 和 SQL-CORE 上安装其他 SQL Server 数据库引擎实例。若要完成此练习，请执行以下步骤：

1. 使用 Kim_Akers 用户帐户登录到计算机 SQL-A。
2. 使用 SQL Server 安装中心安装名为 ALTERNATE 的新数据库引擎实例，使用默认设置。
3. 使用 Kim_Akers 用户帐户登录到计算机 SQL-B。
4. 从提升的命令提示符处，安装名为 ALTERNATE 的新数据库引擎实例，使用默认设置。
5. 使用 Kim_Akers 用户帐户登录到计算机 SQL-CORE。
6. 从命令提示符处，安装名为 ALTERNATE 的新数据库引擎实例，使用默认设置。
7. 登录到服务器 DC。编辑 SQL-POLICY GPO。在“计算机配置\Windows 设置\安全设置”节点的“带高级安全性的 Windows 防火墙”节点中创建入站规则。此入站规则应具有以下属性：
   - 程序规则
   - 程序路径: C:\Program Files\Microsoft SQL Server\MSSQL11.ALTERNATE\MSSQL\Binn\sqlservr.exe
   - 允许连接
   - 域、专用和公共配置文件
   - 名称: SQL-AlternateManagement-Inbound
8. 右键单击 SQL-AlternateManagement-Inbound 规则。在“范围”选项卡上，在“远程 IP 地址”部分，选择“这些 IP 地址”并输入 10.10.10.0/24 子网。

## 练习 2 资源管理器配置

在此练习中，你将在实例 SQL-A\Alternate 上配置资源管理器。若要完成此练习，请执行以下步骤：

1. 登录到服务器 SQL-A，并使用 SQL Server Management Studio 连接到实例 ALTERNATE。
2. 在实例 ALTERNATE 上启用资源管理器。
3. 使用适当的 Transact-SQL 代码创建名为 poolAlpha 的资源池。将此池的最小 CPU 分配设置为 5%。
4. 使用适当的 Transact-SQL 代码创建与池 poolAlpha 关联的名为 workAlpha 的工作负载组。





## 练习 3 错误日志配置

在本练习中，你将重新配置 SQL Server 错误日志的属性，以便保留最近 20 个错误日志，然后循环日志。要完成本练习，请执行以下步骤：

1. 使用 SQL Server Management Studio 连接到 SQL\A-ALTERNATE 实例。
2. 配置 SQL Server 错误日志，以便在循环前保留 20 个错误日志文件。
3. 使用 Transact-SQL 循环 SQL Server 错误日志。

## 课程摘要

- SQL Server 2012 在单个主机上最多支持 50 个实例，在故障转移群集上最多支持 25 个实例。
- 必须同时更新与 SQL Server 2012 实例关联的所有功能。
- 共享功能必须更新到最新更新。
- 使用 /InstanceName 参数运行软件更新以更新特定实例；使用 /AllInstances 参数运行更新以更新所有实例。
- 资源管理器使你能够管理数据库引擎实例中的处理和内存资源。
- 不能使用资源管理器来管理分析服务、集成服务或报表服务。
- 资源池承载工作负载组。分类器将特定会话分配给工作负载组。
- 通过为处理器和内存资源指定最小值或最大值，将资源分配给资源池。
- Windows 系统资源管理器使你能够跨实例管理和分配处理器和内存资源。
- 可以使用 sp_cycle_errorlog 存储过程循环 SQL Server 错误日志。
- 可以使用 msdb 系统数据库中的 sp_cycle_agent_errorlog 循环 SQL Server 代理错误日志。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的解释。

1. 你想要循环 SQL Server 代理错误日志。要实现此目标，必须从以下哪个系统数据库运行 sp_cycle_agent_errorlog 存储过程？

- A. master
- B. msdb
- C. model
- D. tempdb

2. 应启用和配置哪个功能，以便发送到特定实例的会话请求可以根据会话请求属性分配不同的处理器资源？
- A. 资源管理器
- B. Windows 系统资源管理器
- C. 处理器亲和性
- D. I/O 亲和性

3. 在运行 Windows Server 2008 R2 Enterprise 版的非群集服务器上，可以部署的 SQL Server 2012 Enterprise 版数据库引擎实例的最大数量是多少？
- A. 10
- B. 25
- C. 50
- D. 100

4. 你已使用三个资源池配置了资源管理器。你已将第一个资源池的最小 CPU 和内存值分配为 20%。你已将第二个资源池的最小 CPU 和内存值分配为 30%。你想要向第三个资源池分配最大 CPU 和内存值。可以向此资源池分配的最大 CPU 和内存值是多少？
- A. 30%
- B. 50%
- C. 70%
- D. 100%

5. 一台拥有四个处理器的服务器上安装了三个 SQL Server 2012 数据库引擎实例。应配置哪个功能，以便将主机服务器 60% 的处理器资源分配给第一个实例，20% 分配给第二个实例，15% 分配给第三个实例？
- A. 资源管理器
- B. Windows 系统资源管理器
- C. 处理器亲和性
- D. I/O 亲和性

## 案例场景

在以下案例场景中，应用你所学的关于规划服务器安装和升级的知识。你可以在本章末尾的“答案”部分找到这些问题的答案。

## 案例场景 1：实例配置

你正在准备一台运行 Windows Server 2008 R2 的服务器，上面安装了三个 SQL 2012 数据库引擎实例。这些实例是默认实例、Instance-A 和 Instance-B。主机服务器有 32 GB 内存。主机服务器有八个处理器核心。

你希望确保 Instance-A 按以下方式配置：

- 最小服务器内存：512 MB
- 最大服务器内存：8,192 MB
- CPU 0 和 1 的亲和性
- 默认填充因子为 95%

记住这些信息，回答以下问题：

1. 在 SQL Server Management Studio 中连接到 Instance-A 时，应使用什么 Transact-SQL 代码来配置最小和最大内存设置？
2. 在 SQL Server Management Studio 中连接到 Instance-A 时，应使用什么 Transact-SQL 代码来配置适当的处理器亲和性？
3. 在 SQL Server Management Studio 中连接到 Instance-A 时，应使用什么 Transact-SQL 代码来配置适当的填充因子？

## 案例场景 2：其他实例和错误日志循环

你正在更新一台托管 SQL Server 2012 实例的远程分支办公室计算机。你想要向服务器添加一个新实例并将其命名为 MELBOURNE。你还想要手动循环 SQL Server 错误日志和 SQL Server 代理错误日志。记住这些信息，回答以下问题：

1. 如果你想要将帐户 ADATUM\sam_abdulous 配置为 SQL Server 管理员，将使用哪个命令行命令来添加新实例？
2. 应使用哪个 Transact-SQL 语句来循环 SQL Server 代理错误日志？
3. 应使用哪个 Transact-SQL 语句来循环 SQL Server 错误日志？

## 建议的练习

为了帮助你成功掌握本章中介绍的考试目标，请完成以下任务。

### 配置实例

在完成以下练习中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- **练习 1** 在 SQL-B 上的 ALTERNATE 实例上配置适当的系统数据库，以便该实例上新创建的数据库将使用简单恢复模式。

- **练习 2** 在服务器 SQL-A 和 SQL-B 上配置 ALTERNATE 实例以使用 512 MB 的最小服务器内存。

### 安装和管理多个实例

在完成以下练习中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- **练习 1** 向 SQL-A、SQL-B 和 SQL-CORE 添加名为 **开发** 的其他数据库引擎实例。

- **练习 2** 在 SQL-B 上安装 WSRM。为服务器上安装的每个实例配置三个进程匹配条件。创建但不应用自定义资源分配策略，该策略将 30% 的处理器资源分配给代表数据库引擎实例的每个三个进程匹配条件。

本部分包含本章中课程复习问题的答案和案例场景的解决方案。

## 课程 1

1. 正确答案：A

   A. 正确：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = AUTO 语句将配置实例以使用所有可用处理器。

   B. 错误：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 2,3 语句将配置实例以使用处理器 2 和 3，而不是所有可用处理器。

   C. 错误：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0,1 语句将配置实例以使用处理器 0 和 1，而不是所有可用处理器。

   D. 错误：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0,4 语句将配置实例以使用处理器 0 和 4，而不是所有可用处理器。

2. 正确答案：A 和 D

   A. 正确：你需要执行以下语句：

   ```
   RECONFIGURE;
   GO
   ```

   以重新配置实例以使用新的最大服务器内存设置。

   B. 错误：你不应执行以下语句：

   ```
   EXEC sys.sp_configure 'min server memory', 1024;
   GO
   ```

   此语句配置最小而非最大实例内存。

   C. 错误：你不应执行以下语句：

   ```
   EXEC sys.sp_configure 'min server memory', 4096;
   GO
   ```

   此语句配置最小而非最大实例内存。

   D. 正确：你需要执行以下语句：

   ```
   EXEC sys.sp_configure 'max server memory', 4096;
   GO
   ```

   此语句正确配置最大实例内存。




## 第 2 课

- 3. 正确答案：D
- A. 错误：最小服务器内存使您可以指定分配给实例的最小内存量。
- B. 正确：最大服务器内存使您可以指定分配给实例的最大内存量。
- C. 错误：处理器相关性使您可以将实例 CPU 流量绑定到特定进程，但不能绑定到磁盘 I/O 活动。
- D. 正确：I/O 相关性使您可以将磁盘输入/输出操作绑定到特定处理器。

- 4. 正确答案：B
- A. 错误：master 系统数据库记录所有系统级信息。
- B. 正确：model 系统数据库用作所有新创建数据库的模板。
- C. 错误：msdb 系统数据库由 SQL Server Agent 用于计划警报和作业。
- D. 错误：tempdb 系统数据库保存临时对象和中间结果集。

- 5. 正确答案：A
- A. 正确：您使用 sp_configure 在 SQL 实例上启用数据库邮件。
- B. 错误：使用 sp_rename 存储过程更改当前数据库中用户创建对象的名称。
- C. 错误：使用 sp_monitor 存储过程显示有关 SQL Server 的统计信息。
- D. 错误：使用 sp_depends 存储过程显示有关数据库对象依赖项的信息。

## 第 2 课

- 1. 正确答案：B
- A. 错误：您必须从 msdb 系统数据库而非 master 系统数据库运行 sp_cycle_agent_errorlog 存储过程。
- B. 正确：您必须从 msdb 系统数据库运行 sp_cycle_agent_errorlog 存储过程以循环 SQL Server Agent 错误日志文件。
- C. 错误：您必须从 msdb 系统数据库而非 model 系统数据库运行 sp_cycle_agent_errorlog 存储过程。
- D. 错误：您必须从 msdb 系统数据库而非 tempdb 系统数据库运行 sp_cycle_agent_errorlog 存储过程。

- 2. 正确答案：A
- A. 正确：资源调控器使您可以根据会话请求属性的特征将会话请求分配到不同资源。
- B. 错误：WSRM 使您可以将不同资源分配给不同实例，但不允许根据会话请求分配不同资源。
- C. 错误：处理器相关性使您可以配置实例以使用特定处理器，但不允许根据会话请求属性区分资源。
- D. 错误：I/O 相关性使您可以配置磁盘 I/O 以使用特定处理器发生，但不允许根据会话请求属性区分资源。

- 3. 正确答案：C
- A. 错误：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。10 个实例少于 50 个。
- B. 错误：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。群集主机上部署适用 25 个实例的限制。非群集环境中的 25 个实例少于 50 个。
- C. 正确：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。
- D. 错误：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。100 个实例超出此值。

- 4. 正确答案：B
- A. 错误：分配给第三个资源池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。30% 小于此值。
- B. 正确：分配给第三个资源池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。
- C. 错误：分配给第三个资源池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。您不能向此池分配 70%。
- D. 错误：分配给第三个资源池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。您不能向此池分配 100%。

- 5. 正确答案：B
- A. 错误：您只能使用资源调控器在实例内分配资源。您不能使用它跨实例分配资源。
- B. 正确：您可以使用 WSRM 将处理器资源分配给不同实例。
- C. 错误：虽然您可以使用处理器相关性分配资源，但通过处理器只能以总 CPU 带宽的 25% 为单位将资源分配给实例。这不符合问题要求；因此，您应使用 WSRM。
- D. 错误：I/O 相关性使您可以将专用处理器分配给磁盘 I/O。您不能使用它在实例间分配 CPU 带宽。

## 案例场景 1

- 1. 连接到 SQL Server Management Studio 中的 Instance-A 时，使用以下 Transact-SQL 代码将实例配置为使用最小服务器内存 512 MB 和最大服务器内存 8192 MB。

```
EXEC sys.sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
EXEC sys.sp_configure 'min server memory', 512;
GO
EXEC sys.sp_configure 'max server memory', 8192;
GO
RECONFIGURE;
GO
```

- 2. 连接到 SQL Server Management Studio 中的 Instance-A 时，使用以下 Transact-SQL 代码为 CPU 0 和 1 配置处理器相关性。

```
ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0, 1.
```

- 3. 连接到 SQL Server Management Studio 中的 Instance-A 时，使用以下 Transact-SQL 代码将默认填充因子设置为 95%。

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'fill factor', 95;
GO
RECONFIGURE;
GO
```

## 案例场景 2

- 1. 使用以下命令行命令安装 MELBOURNE 实例，并将帐户 ADATUM\sam_abolrous 设置为 SQL Server 管理员：
Setup.exe /qs /ACTION="Install" /FEATURES=SQL /InstanceName=Melbourne /SQLSYSADMINACCOUNTS="adatum\sam_abolrous" /IAcceptSQLServerLicenseTerms

- 2. 您应使用以下语句（请记住存储过程需要从 msdb 系统数据库执行）来循环代理错误日志：
USE msdb;
GO
EXEC dbo.sp_cycle_agent_errorlog;
GO

- 3. 您应使用以下语句来循环 SQL Server 错误日志：
EXEC sp_cycle_errorlog;
GO

## 配置 SQL Server 2012 组件

### 本章考试目标：

- 配置其他 SQL Server 组件。
- 管理和配置数据库。

Microsoft SQL Server 2012 数据库管理员 (DBA) 必须能够部署不仅包括数据库引擎，还包括以本机或 SharePoint 集成模式运行的 Analysis Services 和 Reporting Services。在本章中，您将了解新的 FileTable 功能以及配置 Integration Services 安全性和对 FILESTREAM 的支持。作为 DBA，您还必须知道如何创建全文索引、设计文件组、分区表和索引，以及如何配置透明数据加密和数据压缩。

### 本章课程：

- 第 1 课：配置其他 SQL Server 组件 106
- 第 2 课：管理和配置数据库 125

### 开始之前

要完成本章中的练习，您必须：

- 已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 已完成第 1 课“规划和安装 SQL Server 2012”和第 2 课“配置和管理 SQL Server 实例”中课后练习概述的设置任务。

本章不需要其他配置。




### 第 1 课：配置其他 SQL Server 组件

SQL Server 2012 不仅仅是数据库引擎。在本课中，你将学习如何部署 SQL Server 2012 Analysis Services、Reporting Services、SharePoint 集成、全文索引和 SQL Server Integration Services，以及如何配置 FILESTREAM 和 FileTable 功能。

### 完成本课后，你将能够：

- 部署并配置 Analysis Services。
- 部署并配置 Reporting Services。
- 部署并配置 SharePoint 集成。
- 管理全文索引。
- 配置 SQL Server Integration Services 安全性。
- 配置 FILESTREAM 和 FileTable。

预计课程时间：60 分钟

## 部署和配置 Analysis Services

![](img/59f8a99a90772f125fba7c8bc5614a94_131_0.png)

安装 Analysis Services 时，可以选择以多维和数据挖掘模式或表格模式进行安装，如图 3-1 所示。模式特定于某个实例，如果要使用多个模式，则需要安装多个 Analysis Services 实例。这些模式之间的区别如下：

- **多维和数据挖掘模式** 默认的 Analysis Services 模式。支持联机分析处理 (OLAP) 数据库和数据挖掘模型。
- **表格模式** 支持新的表格建模功能。使用此模式安装时，Analysis Services 可以托管在表格模型设计器中构建的解决方案。当你需要通过网络访问表格模型数据时，需要使用表格模式的 Analysis Services。

可以使用 /FEATURES=AS 选项从命令行安装 Analysis Services。/ASSERVERMODE 可以设置为 MULTIDIMENSIONAL、TABULAR 或 POWERPIVOT。例如，要创建名为 ASMulti 的实例，以多维和数据挖掘模式安装 Analysis Services，并将 Analysis Services 服务帐户配置为 contoso\asaccount，同时将 contoso\kim_akers 设置为 Analysis Services 管理员帐户，请使用以下命令：

```
Setup.exe /q /IAcceptSQLServerLicenseTerms /Action=install /Features=AS
/ASSERVERMODE=MULTIDIMENSIONAL /INSTANCENAME=ASMulti /ASSVCACCOUNT=NetworkService
/ASSYSADMINACCOUNTS=contoso\kim_akers
```

![](img/59f8a99a90772f125fba7c8bc5614a94_132_0.png)

### 图 3-1 多维和数据挖掘模式或表格模式

要创建名为 ASTabular 的实例，以表格模式安装 Analysis Services，并将 Analysis Services 服务帐户设置为 NetworkService，同时将 contoso\kim_akers 设置为 Analysis Services 管理员帐户，请使用以下命令：

```
Setup.exe /q /IAcceptSQLServerLicenseTerms /Action=Install /Features=AS /ASSERVERMODE=TABULAR /INSTANCENAME=ASTabular /ASSVCACCOUNT=NetworkService /ASSYSADMINACCOUNTS=contoso\kim_akers
```

虽然图 3-1 显示的对话框中没有此选项，但你也可以使用 /ASSERVERMODE=POWERPIVOT 安装选项以 PowerPivot for SharePoint 模式部署 Analysis Services。

> **详细信息 安装 Analysis Services**
> 可以在 http://msdn.microsoft.com/en-us/library/hh231722(SQL.110).aspx 上了解有关安装 Analysis Services 的更多信息。

默认安装时，Analysis Services 使用托管服务帐户。你也可以将 Analysis Services 配置为使用域或本地用户帐户：

- 如果 Analysis Services 将以登录帐户的安全上下文连接到网络资源，请创建特定的域用户帐户供 Analysis Services 使用。也可以使用 NetworkService 帐户。使用此帐户时，该帐户会向远程服务器提供本地计算机的凭据。要授予此帐户访问权限，请使用 Analysis Server 主机的计算机帐户。

如果 Analysis Services 不会连接到外部网络资源，则可以使用本地用户帐户、域用户帐户、虚拟帐户或托管服务帐户运行 Analysis Services。

最佳做法是使用分配了最少可能权限的帐户运行 Analysis Services。应避免在高安全性环境中使用 LocalService 和 NetworkService 帐户，因为 Analysis Services 连接字符串和密码可以被解密，并且 Analysis Services 登录帐户可以访问它们。

可以在 http://msdn.microsoft.com/en-us/library/ms174905(SQL.110).aspx 上了解有关 Analysis Services 帐户的更多信息。

## 部署和配置 Reporting Services

要使用 SQL Server 安装中心安装仅包含报表服务器的 SQL Server Reporting Services (SSRS) 本机模式实例，请执行以下一般步骤：

- 1. 从“配置工具”文件夹打开 SQL Server 安装中心。
- 2. 单击“安装”，然后选择“新 SQL Server 独立安装”或“向现有安装添加功能”。指定 SQL Server 2012 安装文件的位置。
- 3. 运行安装支持规则检查后，单击“确定”。
- 4. 在“产品更新”页上，单击“下一步”。
- 5. 在“安装支持规则”页上，单击“下一步”。
- 6. 在“安装类型”页上，选择“执行 SQL Server 2012 的新安装”。
- 7. 在“产品密钥”页上，输入产品密钥。
- 8. 在“许可条款”页上，选择“我接受许可条款”。
- 9. 在“设置角色”页上，选择“SQL Server 功能安装”。
- 10. 在“功能选择”页上，选择图 3-2 所示的“Reporting Services - 本机和数据库引擎服务”，然后单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_134_0.png)

### 图 3-3 安装 Reporting Services

- 11. 在“安装规则”页上，单击“下一步”。
- 12. 在“实例配置”页上，为 Reporting Services 实例提供名称。
- 13. 在“磁盘空间要求”页上，单击“下一步”。
- 14. 在“服务帐户”页上，查看服务帐户配置，然后单击“下一步”。
- 15. 在“数据库引擎配置”页上，添加将拥有 SQL Server 管理员角色的用户，然后单击“下一步”。
- 16. 在“Reporting Services 配置”页上（如图 3-3 所示），选择“安装并配置”。仅在已安装所需的 Web 服务器组件时才使用此选项。

![](img/59f8a99a90772f125fba7c8bc5614a94_135_0.png)

### 图 3-3 安装并配置 Reporting Services

- 17. 在“错误报告”页上，单击两次“下一步”，然后选择“安装”。单击“关闭”以关闭安装向导。

> > **考试提示**
> > 仅当在尝试安装报表服务器实例之前已安装 Web 服务器角色，并且你也在同一实例上安装数据库引擎时，才能选择“安装并配置”选项。

要从命令提示符使用默认配置以本机模式从命令行安装 Reporting Services，同时为 Reporting Services 服务帐户和 SQL Server 服务帐户都使用 NetworkService 帐户，并向 BUILTIN\ADMINISTRATORS 成员授予 SQL Server 系统管理员访问权限，同时使用名为 RSPSV 的实例，请使用以下命令：

```
setup /q /AcceptSQLServerLicenseTerms /Action=install /FEATURES=SQL,RS,TOOLS /INSTANCENAME=RSPSV /SQLSYSADMINACCOUNTS="BUILTIN\ADMINISTRATORS" /RSSVCACCOUNT="NetworkService" /SQLSVCACCOUNT="NetworkService" /AGTSVCACCOUNT="NetworkService" /RSSVCSTARTUPTYPE="Manual" /RSINSTALLMODE="DefaultNativeMode"
```

> > **详细信息 Reporting Services**
> > 可以在 http://msdn.microsoft.com/en-us/library/ms143711(SQL.110).aspx 上了解有关安装 Reporting Services 的更多信息。

如果使用“安装并配置”选项安装 Reporting Services 配置管理器，则 Reporting Services 已为你配置好。如果使用“仅文件”安装选项安装 Reporting Services，则必须运行 Reporting Services 配置管理器（如图 3-4 所示）来配置 Reporting Services。

![](img/59f8a99a90772f125fba7c8bc5614a94_136_0.png)

### 图 3-4 Reporting Services 配置管理器

使用 Reporting Services 配置管理器（可从“配置”菜单启动），可以执行以下任务：

- 配置 Reporting Services 服务帐户。
- 配置 Web 服务 URL，包括虚拟目录、IP 地址、TCP 端口、SSL 证书和 SSL 端口。
- 配置报表服务器数据库和数据库凭据。
- 配置报表管理器 URL。
- 配置电子邮件设置，包括发件人地址、当前 SMTP 传送方法和 SMTP 服务器。
- 配置执行帐户。这通常是一个权限最小的域帐户，用于检索不需要身份验证的外部报表数据源以及用于无人值守报表处理。
- 配置备份和还原并更新 Reporting Services 加密密钥。
- 配置横向扩展部署。

> **详细信息 Reporting Services 配置**
>
> 可以在 http://msdn.microsoft.com/en-us/library/ms157412(SQL.110).aspx 上了解有关 Reporting Services 配置的更多信息。





## 部署和配置 SharePoint 集成

你可以在 SharePoint 场中将 Analysis Services 和 Reporting Services 部署为共享服务。部署 Analysis Services 和 Reporting Services 可让你使用诸如适用于 Microsoft SharePoint 的 PowerPivot 和 Power View（Reporting Services 交互式报表设计器）等功能。

若要部署 Reporting Services、Power View 和适用于 SharePoint 的 PowerPivot，必须安装以下产品：

- SharePoint Server 2010 Enterprise 版 Service Pack 1
- SQL Server 2012 数据库引擎
- SQL Server 2012 Reporting Services 和 Reporting Services 外接程序
- SQL Server 2012 适用于 SharePoint 的 PowerPivot

主机计算机必须加入域，并且必须为以下服务配置域用户帐户：

- SharePoint Web 服务和管理服务
- Reporting Services
- Analysis Services
- Microsoft Excel Services
- 安全存储服务
- PowerPivot 系统服务

SQL Server 2012 数据库引擎可以使用虚拟服务帐户或托管服务帐户。要配置 SharePoint 2010 和 SQL Server 2012 集成，请执行以下常规步骤：

- 1. 安装 SharePoint Server 2010 SP1 Enterprise 版场。选择稍后配置场（即不运行 SharePoint 2010 产品配置向导）。这样你就可以使用 SQL Server 2012 数据库引擎作为场的数据库服务器。
- 2. 安装 SQL Server 2012 数据库引擎和适用于 SharePoint 的 PowerPivot，如图 3-5 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_138_0.png)

图 3-5 安装适用于 SharePoint 的 SQL Server PowerPivot

- 3. 接受 PowerPivot 的默认实例 ID 并完成 SQL Server 2012 安装向导。

- 4. 使用 PowerPivot 配置工具（可从“配置工具”文件夹获取，如图 3-6 所示）创建场、默认 Web 应用程序和根站点集合。

![](img/59f8a99a90772f125fba7c8bc5614a94_138_1.png)

图 3-6 PowerPivot 配置工具

- 5. 通过导航到“中央管理”验证场是否正在运行。

- 6. 再次运行 SQL Server 2012 安装程序以安装和配置 Reporting Services 和 Reporting Services 外接程序。

- 7. SharePoint 站点管理员可以扩展 SharePoint 文档库以使用商业智能 (BI) 内容类型。可以通过执行以下步骤完成此操作：

  - A. 在“共享文档”或其他文档库中，在“库”选项卡上，单击“库设置”。在“常规设置”下，单击“高级设置”。在“内容类型”中，单击“是”以启用内容类型管理。

  - B. 在“库”选项卡上，单击“库设置”。在“内容类型”下，单击“从现有站点内容类型添加”。找到商业智能内容类型组并添加 BI 语义模型连接文件和报表数据源。

- 8. SharePoint 站点管理员创建数据连接文件以启动 Power View。这涉及创建 BI 语义模型连接 (.bism) 或 Reporting Services 共享数据源 (.rsds) 作为 Power View 的数据源。

> **详细信息** SharePoint 集成
>
> 可以在 http://msdn.microsoft.com/en-us/library/hh231671(SQL.110).aspx 上了解有关 SharePoint 2010 与 SQL Server 2012 集成的详细信息。

> **快速检查**
>
> - 如果要支持 OLAP 数据库，在安装 Analysis Services 时应选择哪种模式？

> **快速检查答案**
>
> - 如果要使用 OLAP 数据库，应以多维和数据挖掘模式安装 Analysis Services。

## 配置 SQL Server Integration Services 安全性

Integration Services 使你能够在 SQL Server Management Studio 中运行和计划 Integration Services 包。即使计算机托管多个实例，也只能在计算机上安装一次 Integration Services。可以在 SQL Server 安装向导中将 Integration Services 安装为共享功能，也可以通过发出以下命令从命令行安装它：

```
Setup.exe /q /iAcceptSQLServerLicenseTerms /Action=Install /Features=IS
```

在早期版本的 SQL Server 中，Users 组中的所有用户都可以访问 Integration Services。在 SQL Server 2012 中，该服务默认安全；并且，默认情况下，只有内置的 Administrators 组可以运行 Integration Services。必须使用 DCOM 配置工具 (dcomcnfg.exe) 授予特定用户访问 SQL Server Integration Services (SSIS) 的权限。为此，请执行以下步骤：

- 1. 从“搜索程序和文件”文本框运行 Dcomcnfg.exe。
- 2. 展开“组件服务”、“计算机”、“我的电脑”和“DCOM 配置”节点。
- 3. 右键单击“Microsoft SQL Server Integration Services 11.0”，然后选择“属性”。
- 4. 在“安全”选项卡上（如图 3-7 所示），在“启动和激活权限”中单击“编辑”。

![](img/59f8a99a90772f125fba7c8bc5614a94_140_0.png)

图 3-7 使用 Dcomcnfg.exe 设置 Integration Services 权限

- 5. 添加用户并分配权限。可以分配以下权限：

  - 本地启动
  - 远程启动
  - 本地激活
  - 远程激活

> **详细信息** Integration Services
> 可以在 http://msdn.microsoft.com/en-us/library/ms143731(SQL.110).aspx 上了解有关 Integration Services 的详细信息。

## 管理全文索引

全文索引存储有关数据库表列中重要单词及其位置的信息。在 SQL Server 2012 中，全文引擎是 SQL Server 进程的一部分，而不是单独的数据库。每个表或索引视图只能创建一个全文索引。全文索引最多可包含 1,024 个列。

若要使用 SQL Server Management Studio 创建全文索引，请执行以下步骤：

- 1. 右键单击要在其上创建新全文索引的表，然后选择“设计”。
- 2. 从“表设计器”菜单中，单击“全文索引”以打开“全文索引”对话框。单击“添加”。按图 3-8 所示配置索引属性。

![](img/59f8a99a90772f125fba7c8bc5614a94_141_0.png)

图 3-8 全文索引

作为使用表设计器的替代方法，可以通过执行以下步骤运行全文索引向导：

- 1. 右键单击要为其配置全文索引的表，选择“全文索引”，然后选择“定义全文索引”。这将启动全文索引向导。
- 2. 在“选择索引”页上，为表选择唯一索引。
- 3. 在“选择表列”页上，选择要有资格进行全文查询的列，如图 3-9 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_142_0.png)

图 3-9 全文索引列

- 4. 在“选择更改跟踪”页上，选择是跟踪发生的更改、手动跟踪更改还是不跟踪更改。

- 5. 在“选择目录、索引文件组和停用词列表”页上，可以选择使用现有全文目录或创建新目录。还可以选择索引文件组和全文停用词列表。图 3-10 显示创建名为 NEWCATALOG 的新目录。

![](img/59f8a99a90772f125fba7c8bc5614a94_142_1.png)

图 3-10 新建全文目录

- 6. 在“定义填充计划”页上，可以为全文目录指定填充计划。

- 7. 在“摘要”页上，单击“完成”以完成新全文索引的创建。

可以使用 CREATE FULLTEXT INDEX 语句在表上创建全文索引。例如，若要在 AdventureWorks2012 数据库的 Production.ProductReview 表上创建 FULLTEXT 索引，并使用现有唯一索引 PK_ProductReview_ProductReviewID 中的 ReviewerName、EmailAddress 和 Comments 列，同时创建名为 production_catalog 的 FULLTEXT 目录，请使用以下语句：

```
USE AdventureWorks2012;
GO
CREATE FULLTEXT CATALOG production_catalog;
GO
CREATE FULLTEXT INDEX ON Production.ProductReview
(
ReviewerName, EmailAddress, Comments
)
KEY INDEX PK_ProductReview_ProductReviewID
ON production_catalog;
GO
```

若要删除全文索引，请右键单击托管全文索引的表，选择“全文索引”，然后选择“删除全文索引”。也可以使用 DROP FULLTEXT INDEX 语句删除全文索引。例如，若要删除前面示例中创建的索引，请使用以下查询：

```
DROP FULLTEXT INDEX ON Production.ProductReview
```

> **详细信息** 全文索引
> 可以在 http://msdn.microsoft.com/en-us/library/cc879306(v=SQL.110).aspx 上了解有关全文索引的详细信息。

## 配置 FILESTREAM

FILESTREAM 使基于 SQL Server 的应用程序能够将非结构化数据（例如图像和文档）存储在主机计算机的文件系统上。若要使用 FILESTREAM，必须创建或修改数据库以托管特殊类型的文件组，然后才能创建或修改表，以便它们可以使用带有 FILESTREAM 属性的 varbinary(max) 列。

应在以下条件下使用 FILESTREAM：

- 要存储的对象大于 1 MB。传统的 varbinary(max) 2 GB 限制不适用于存储在文件系统中的 BLOB（二进制大型对象）。
- 快速读取访问很重要。





对于小于 1 MB 的对象，请使用 varbinary(max) BLOB 数据类型。如果在 64 位操作系统上运行 32 位版本的 SQL Server 2012，则无法启用 FILESTREAM。

若要启用 FILESTREAM，请执行以下步骤：

- 1. 从“配置工具”文件夹打开 SQL Server 配置管理器。
- 2. 编辑要在其上启用 FILESTREAM 的实例的属性。
- 3. 在 FILESTREAM 选项卡上，选择为 Transact-SQL 访问启用 FILESTREAM。你也可以使用此对话框为文件 I/O 流式访问启用 FILESTREAM，并允许远程客户端访问 FILESTREAM 数据，如图 3-11 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_144_0.png)

## 图 3-11 启用 FILESTREAM

- 4. 在 SQL Server Management Studio 中，执行以下查询：

```
EXEC sp_configure filestream_access_level, 2
RECONFIGURE
```

**注意 FILESTREAM_ACCESS_LEVEL**
将 filestream_access_level 设置为 0 将禁用 FILESTREAM 访问。将级别设置为 1 仅允许 Transact-SQL。将级别设置为 2 允许 Transact-SQL 和 Win32 流式传输。

- 5. 使用 SQL Server 配置管理器重新启动与正在启用 FILESTREAM 的实例相关的 SQL Server 服务。

- 6. 为数据库创建 FILESTREAM 文件组。例如，若要为 Litware2012 数据库创建名为 FileStreamFileGroup 的 FILESTREAM 文件组，请使用以下查询：

```
USE master
GO
ALTER DATABASE Litware2012 ADD
FILEGROUP FileStreamFileGroup CONTAINS FILESTREAM;
GO
```

- 7. 通过指定当前不存在的文件夹位置，将 FILESTREAM 文件添加到 FILESTREAM 文件组。例如，若要创建并关联 C:\FSTRM 目录与 Litware2012 数据库的 FileStreamFileGroup FILESTREAM 文件组中的名为 FileStmFile 的 FILESTREAM 文件，请使用以下查询：

```
USE master
GO
ALTER DATABASE Litware2012 ADD FILE (
 NAME = FileStmFile1,
 FILENAME = 'C:\FSTRM'
)
TO FILEGROUP FileStreamFileGroup
```

> 详细信息 FILESTREAM
> 可以在 http://msdn.microsoft.com/en-us/library/gg471497(SQL.110).aspx 上了解有关 FILESTREAM 的更多信息。

## 配置 FileTables

FileTables 是一种特殊类型的表，可让你在 SQL Server 2012 中存储文件和文档。这些文件和文档可从 Windows 应用程序访问，仿佛它们正常存储在文件系统中一样。例如，你可以通过在 Windows 资源管理器中拖放文件和文件夹，将其添加到 FileTable。你可以使用相同的方法从 FileTable 中删除它们。

FileTable 提供以下功能：

- FileTable 提供文件和目录的层次结构。
- FileTable 中的每一行都表示一个文件或目录。
- 每一行包含以下项：
  - 用于流数据的 FILESTREAM 列和 file_id (GUID) 标识符。
  - Path_locator 和 parent_path_locator 列。这些表示文件和目录层次结构。
  - 十个文件属性。这些包括创建日期和修改日期。
  - 支持全文搜索和语义搜索的 Type 列。
- 可以使用普通 Transact-SQL 查询更新 FileTables。

若要启用 FileTables，请执行以下步骤：

- 1. 在实例级别启用 FILESTREAM。可以使用以下查询执行此操作：

```
EXEC sp_configure filestream_access_level, 2
RECONFIGURE
```

- 2. 在数据库级别启用非事务访问。可以在使用 CREATE DATABASE 语句和 FILESTREAM NON_TRANSACTED_ACCESS 选项创建新数据库时执行此操作。例如：

```
CREATE DATABASE database_name
WITH FILESTREAM ( NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = N'dir_name' )
```

也可以对现有数据库使用带有 SET FILESTREAM 选项的 ALTER DATABASE 语句执行此操作。例如：

```
ALTER DATABASE database_name
SET FILESTREAM (NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = N'directory_name')
```

- 3. 如果在配置非事务访问时尚未在数据库级别为 FileTables 指定目录，请立即指定。可以使用带有 SET FILESTREAM 选项的 ALTER DATABASE 语句修改目录名称。你也可以在数据库属性对话框的“选项”页上配置目录名称，如图 3-12 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_146_0.png)

## 图 3-12 为 FileTables 配置目录

若要使用 SQL Server Management Studio 创建 FileTable，请右键单击“表”节点并选择“新建 FileTable”，以打开包含可修改的模板 Transact-SQL 脚本的新脚本窗口。你也可以使用带有 AS FileTable 选项的 CREATE TABLE 语句创建 FileTable。例如，若要创建名为 DocStore 的新 FileTable，请使用以下查询：

```
CREATE TABLE DocStore as FileTable;
GO
```

创建 FileTables 时需满足以下条件：

- 不能将现有表转换为 FileTable。
- 已在数据库级别指定父目录。
- 存在有效的 FILESTREAM 文件组。如果未指定文件组，将使用默认 FILESTREAM 文件组。
- 创建表时不能创建表约束，但可以在表创建后添加约束。
- 不能在 tempdb 数据库中创建 FileTable。

FileTable 表具有预定义且固定的架构，因此无法添加或更改列。可以向 FileTable 添加自定义索引、触发器和约束。删除 FileTable 也会删除其包含的目录和子目录。

**详细信息 FILETABLES**
可以在 http://msdn.microsoft.com/en-us/library/ff929144(SQL.110).aspx 上了解有关 FileTables 的更多信息。

## 练习 安装 Analysis Services 和 Reporting Services

在本练习中，你将以不同配置部署两个 Analysis Services 实例，并部署一个 Reporting Services 实例。

## 练习 1 安装 Analysis Services

在本练习中，你将安装两个 Analysis Services 实例。第一个 Analysis Services 实例将使用多维和数据挖掘模式。第二个 Analysis Services 实例将使用表格模式。若要完成本练习，请执行以下步骤：

- 1. 使用 Contoso\Kim_Akers 用户帐户登录到服务器 SQL-A。
- 2. 使用命令行在服务器 SQL-A 上安装新的 Analysis Services 实例。服务器应具有以下属性：
  - 安装模式：多维和数据挖掘模式
  - 实例名称：ASMult
  - Analysis Services 服务帐户：NetworkService
  - Analysis Services 服务器管理员：contoso\kim_akers
- 3. 使用命令行在服务器 SQL-A 上安装其他新的 Analysis Services 实例。此 Analysis Services 实例应具有以下属性：
  - 安装模式：表格模式
  - 实例名称：ASTabular
  - Analysis Services 服务帐户：NetworkService
  - Analysis Services 服务器管理员：contoso\kim_akers

## 练习 2 安装 Reporting Services

在本练习中，你将使用 Windows PowerShell 安装 Reporting Services 使用的 Web 服务器角色，然后从命令行部署新的 Reporting Services 实例。若要完成本练习，请执行以下步骤：

- 1. 打开提升的 PowerShell 提示符并运行以下命令：

```
Import-module ServerManager
```

- 2. 运行以下命令：

```
Add-WindowsFeature Web-Server -IncludeAllSubFeature
```

- 3. 从命令行安装新的 Reporting Services 实例。使用以下选项，以便无需使用 Reporting Services 配置管理器执行安装后配置。

  - 安装 SQL Server、Reporting Services 和 Tools 功能。
  - 使用 RPTVSR 作为实例名称。
  - 为 Reporting Services、SQL Server 和 SQL Server Agent 服务帐户使用 NetworkService 帐户。
  - 将 Reporting Services 启动类型设置为手动。
  - 使用默认本机模式 Reporting Services 安装模式。
  - 为 SQL sysadmin 帐户配置 BUILTIN\\ADMINISTRATORS 组。

- 4. 安装完成后，打开 Reporting Services 配置管理器，验证 Reporting Services 是否已正确部署且服务已启动。

## 课程摘要

- 多维和数据挖掘模式的 Analysis Services 实例支持 OLAP 数据库。
- 表格模式的 Analysis Services 实例支持新的表格建模功能。
- 如果执行仅文件的 Reporting Services 部署，则必须运行 Reporting Services 配置管理器。
- FILESTREAM 使你能够在文件系统中存储 BLOB 对象。
- FileTables 是特殊类型的表，可让你直接在数据库中存储文件和目录。这些文件和目录可通过 Windows 文件系统访问。
- 可以通过 SharePoint 集成增强 Analysis Services 和 Reporting Services。
- 使用 DCOM 配置工具配置 Integration Services 安全。





## 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的解释。

- 1. 您使用哪个工具来授予用户访问集成服务的权限？
    - A. SQL Server Management Studio
    - B. SQL Server Configuration Manager
    - C. SQL Server Data Tools
    - D. DCOM 配置工具 (Dcomcnfg.exe)

- 2. 您使用哪个工具来更改报表服务执行帐户？
    - A. SQL Server Management Studio
    - B. 报表服务配置管理器
    - C. SQL Server Configuration Manager
    - D. SQL Server 安装中心

- 3. 您可以为分区表配置的全文索引最大数量是多少？
    - A. 1
    - B. 32
    - C. 1,024
    - D. 2,048

- 4. 在同时安装了数据库引擎和分析服务功能的 SQL Server 2012 实例上启用 FILESTREAM 时，必须执行以下哪些步骤？（每个正确答案均为解决方案的一部分。请选择两项。）
    - A. 在 SQL Server Configuration Manager 中编辑 SQL Server 服务的属性。
    - B. 在 SQL Server Configuration Manager 中编辑分析服务服务的属性。
    - C. 运行 sp_configure filestream_access_level, 2。
    - D. 运行 sp_configure filestream_access_level, 0。

### 第 2 课：管理和配置数据库

数据库管理员通常负责配置和管理数据库基础结构，例如数据库文件的位置，以及数据库加密等不直接影响数据库用户的问题。本课涵盖管理和配置数据库属性，包括文件组、数据库标准化、包含的数据库、数据压缩、透明数据加密、分区、日志文件管理和数据库控制台命令。

学完本课后，您将能够：

- 设计和管理文件组。
- 标准化和配置数据库。
- 实现和配置包含的数据库。
- 配置数据压缩。
- 管理透明数据加密。
- 配置表和索引分区。
- 管理日志文件的增长。
- 使用数据库控制台命令。

预计课程时间：60 分钟

### 设计和管理文件组

每个数据库都有一个主文件组。此文件组托管主数据文件以及您未分配到其他文件组的任何辅助文件。系统表托管在主文件组中。您可以创建文件组以将数据文件放在一起，原因包括数据分配、管理和位置。辅助数据文件使用 .ndf 扩展名。您可以将这些辅助文件分配到不同的文件组。托管在不同卷上的辅助数据文件可以分配到同一文件组。

创建表或索引时，可以将其配置为使用特定文件组。当文件组包含多个文件时，数据库引擎将根据每个文件中可用的空闲空间量，按比例跨文件写入数据。

> **更多信息 文件组**
>
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189563(SQL.110).aspx 上了解有关文件组的更多信息。

### 添加新文件组

使用 SQL Server Management Studio 向数据库添加新文件组，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要向其添加文件组的数据库，然后选择“属性”。

- 2. 在“文件组”页上，单击“添加”，然后输入新文件组的名称，如图 3-13 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_151_0.png)

- 3. 您可以在数据库属性对话框的“文件”页上向文件组添加新文件。

您可以使用带有 ADD FILEGROUP 选项的 ALTER DATABASE 语句向数据库添加文件组。例如，要向 AdventureWorks2012 数据库添加名为 Tertiary 的新文件组，请使用以下查询：

```
USE [master]
GO
ALTER DATABASE [AdventureWorks2012] ADD FILEGROUP [Tertiary]
GO
```

### 将索引从一个文件组移动到另一个文件组

在 SQL Server Management Studio 中将索引移动到不同的文件组或分区方案，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要移动到新文件组的索引，然后选择“属性”。

- 2. 在“存储”页上，使用“文件组”下拉列表选择要将索引移动到的文件组，如图 3-14 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_152_0.png)

图 3-14 移动索引

在以下条件下可以移动索引：

- 不能通过 SQL Server Management Studio 移动使用唯一或主键约束创建的索引。可以使用带有 (DROP_EXISTING = ON) 选项的 CREATE INDEX 语句移动这些索引。
- 如果表或索引已分区，则必须选择要将索引移动到的分区方案。
- 可以使用联机处理移动聚集索引，从而在移动期间允许用户访问数据。

要使用 Transact-SQL 移动索引，请使用带有 DROP_EXISTING = ON 选项的 CREATE INDEX 语句并指定目标文件组。

> **更多信息 移动现有索引**
>
> 您可以在 http://msdn.microsoft.com/en-us/library/ms175905(SQL.110).aspx 上了解有关将索引移动到不同文件组的更多信息。

### 配置和标准化数据库

您可以通过在模型系统数据库上配置适当的设置（例如 Auto Close、Auto Shrink 和数据库恢复模型）来标准化数据库的配置。如在第 2 章中所学，模型系统数据库作为在实例上创建的新数据库的模板。您可以通过使用 SQL Server Management Studio（如图 3-15 所示）或使用 ALTER DATABASE 语句来配置模型数据库的属性。

![](img/59f8a99a90772f125fba7c8bc5614a94_153_0.png)

图 3-15 模型数据库属性

> **更多信息 模型数据库**
>
> 您可以在 http://msdn.microsoft.com/en-us/library/ms186388.aspx 上了解有关配置模型数据库的更多信息。

### 了解包含的数据库

包含的数据库包括定义数据库所需的所有设置和元数据。包含的数据库对部署数据库的数据库引擎实例没有配置依赖，因此用户无需在数据库引擎级别进行身份验证即可连接到包含的数据库。包含的数据库的一个优点是，您可以轻松地将它们移动到其他实例或 SQL Server 2012 Azure。将所有数据库配置设置放在数据库内，使数据库所有者能够管理数据库的所有这些设置。

SQL Server 2012 支持包含的数据库和部分包含的数据库 (Partial-CDBs)，它们与数据库引擎实例具有高度隔离，但并非完全包含。部分包含的数据库是向包含的数据库过渡的一个步骤。

SQL Server 2012 对 Partial-CDBs 的实现不允许以下内容：

- 编号的存储过程
- 依赖于具有排序规则更改的内置函数的架构绑定对象
- 由排序规则更改导致的绑定更改，包括对对象、列、符号或类型的引用
- 复制、更改数据捕获和更改跟踪

您可以使用 sys.dm_db_uncontained_entities 和 sys.sql_modules (Transact-SQL) 视图来查找有关非包含对象或功能的信息。通过这些视图，您可以确定应用程序的包含状态，并找出在过渡到完全包含的数据库时必须替换或修改的对象或功能。您还应监视 database_uncontained_usage 事件，以确定数据库中是否使用了非包含功能。

您可以通过在实例属性的“高级”页上将“启用包含的数据库”选项设置为 True，使用 SQL Server Management Studio 启用包含的数据库，如图 3-16 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_154_0.png)

图 3-16 启用包含的数据库





要使用 Transact-SQL 在 SQL Server 2012 实例上启用包含的数据库，请发出以下查询：

```
sp_configure 'contained database authentication', 1;
GO
RECONFIGURE;
GO
```

要使用 SQL Server Management Studio 将数据库转换为部分包含数据库或包含数据库，请编辑数据库属性，并在“选项”页上将“包含类型”选项更改为“部分”或“完全”，如图 3-17 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_155_0.png)

### 图 3-17 数据库包含类型

在数据库实例级别启用包含后，可以使用带有 SET CONTAINMENT 选项的 ALTER DATABASE 语句来配置数据库的包含。例如，要将 AdventureWorks2012 数据库的包含设置为 Partial，请使用以下查询：

```
USE [master]
GO
ALTER DATABASE [AdventureWorks2012] SET CONTAINMENT = PARTIAL
GO
```

> **更多信息：部分包含的数据库**
> 可以在 http://msdn.microsoft.com/en-us/library/ff929071(SQL.110).aspx 上了解有关部分包含数据库的更多信息。

## 使用数据压缩

表和索引的行级和页级压缩可通过减小数据库大小来节省存储空间。数据压缩的缺点是会增加 CPU 使用率，因为在访问数据时必须对其进行压缩和解压缩。不能对系统表使用数据压缩，只有 SQL Server 2012 的 Enterprise 和 Developer 版本支持数据压缩。

可以对以下对象配置数据压缩：

- 群集表
- 堆表（堆是没有群集索引的表）
- 非群集索引
- 索引视图
- 分区表或分区索引的单个分区

可以与 SQL Server 2012 一起使用的三种数据压缩形式为：行级压缩、Unicode 压缩和页级压缩。

> **更多信息 | 堆**
> 可以在 http://msdn.microsoft.com/en-us/library/hh213609(v=SQL.110).aspx 上了解有关堆的更多信息。

### 行级压缩

行级压缩通过为固定长度数据使用更高效的存储格式来工作。行级压缩使用以下策略来节省空间：

- 将固定长度数值数据类型和 CHAR 数据类型存储为可变长度数据类型
- 不存储 NULL 或 0 值
- 减少存储数据所需的元数据

虽然它确实减少了数据使用的空间量，但行级压缩不提供页级压缩的存储改进。行级压缩的优势是其 CPU 使用率低于页级压缩。使用以下语法通过行级压缩来压缩表：

```
ALTER TABLE tableName REBUILD WITH (DATA_COMPRESSION=ROW)
```

例如，要使用行压缩重新生成 AdventureWorks2012 数据库的 Sales.Customer 表的所有分区，请使用以下查询：

```
USE [AdventureWorks2012]
ALTER TABLE [Sales].[Customer] REBUILD PARTITION = ALL
WITH (DATA_COMPRESSION = ROW)
```

使用以下语法为索引配置行级压缩：

```
ALTER INDEX indexName ON tableName REBUILD PARTITION ALL WITH (DATA_COMPRESSION=ROW)
```

> **更多信息：行级压缩**
> 可以在 http://msdn.microsoft.com/en-us/library/cc280576(v=sql.110).aspx 上了解有关行级压缩的更多信息。

### Unicode 压缩

Unicode 压缩使数据库引擎能够压缩存储在页或行压缩对象中的 Unicode 值。可以将 Unicode 压缩与固定长度 nchar(n) 和 nvarchar(n) 数据类型一起使用。启用行和页压缩时，会在适当位置自动使用 Unicode 压缩。

> **更多信息：Unicode 压缩**
> 可以在 http://msdn.microsoft.com/en-us/library/ee240835(SQL.110).aspx 上了解有关 Unicode 压缩的更多信息。

### 页级压缩

页级压缩通过仅存储一次重复值和常见前缀，然后从表中的其他位置对这些值进行引用来压缩数据。当将页压缩应用于表时，也会应用行压缩技术。页级压缩使用以下策略：

- 应用行级压缩以最大化存储在页上的行数。
- 通过用引用替换重复数据模式来应用列前缀压缩。此数据存储在页标题中。
- 字典压缩扫描重复值，然后将此信息存储在页标题中。

页压缩的好处取决于压缩的数据类型。包含许多重复值的数据将比由更多唯一值填充的数据压缩得更多。使用以下一般语法应用页级压缩：

```
ALTER TABLE name REBUILD WITH (DATA_COMPRESSION=PAGE)
```

例如，要使用页压缩重新生成 AdventureWorks2012 数据库的 Sales.Customer 表的所有分区，请使用以下查询：

```
USE [AdventureWorks2012]
ALTER TABLE [Sales].[Customer] REBUILD PARTITION = ALL
WITH
(DATA_COMPRESSION = PAGE)
```

使用以下语法为索引配置页级压缩：

```
ALTER INDEX indexName ON tableName REBUILD PARTITION ALL WITH (DATA_COMPRESSION=PAGE)
```

> **更多信息：页级压缩**
> 可以在 http://msdn.microsoft.com/en-us/library/cc280464(v=sql.110).aspx 上了解有关页级压缩的更多信息。

如果表或索引已分区，可以按分区基础配置压缩。如果使用 ALTER PARTITION 语句拆分分区，则新分区将继承原始分区的数据压缩属性。如果合并两个分区，则生成的分区将具有目标分区的压缩属性。

虽然压缩确实允许在页上存储更多行，但它不会更改表或索引的最大行大小。如果最大行大小和压缩开销超过 8,060 字节，则无法为表启用压缩。

索引的默认压缩设置为 NONE，创建索引时必须为其指定压缩属性。非群集索引不继承表的压缩属性，但在堆上创建的群集索引会继承堆的压缩状态。

数据压缩仅在源上应用，因此从压缩源导出数据时，SQL Server 将以未压缩的行格式输出数据。将未压缩数据导入启用压缩的目标表时，将压缩数据。

> **更多信息：数据压缩**
> 可以在 http://msdn.microsoft.com/en-us/library/cc280449(v=sql.110).aspx 上了解有关数据压缩的更多信息。

可以使用前面的 Transact-SQL 语句，或通过在 SQL Server Management Studio 中对表或索引使用数据压缩向导来配置压缩。可以使用数据压缩向导添加和删除压缩。要使用数据压缩向导更改表和索引的压缩设置，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要压缩的表或索引，选择“存储”，然后选择“管理压缩”。
- 2. 在“欢迎使用数据压缩向导”页上，单击“下一步”。
- 3. 在“选择压缩类型”页上（如图 3-18 所示），可以选择对所有分区使用相同的压缩类型，也可以按分区基础在 Row、Page 和 None 中进行选择。单击“计算”以确定当前空间使用量与压缩后用量之间的差异。

![](img/59f8a99a90772f125fba7c8bc5614a94_159_0.png)

### 图 3-18 数据压缩向导

- 4. 在“选择输出选项”页上，选择是创建脚本、立即执行操作，还是按计划执行该选项。单击“下一步”，然后单击“完成”以完成向导。

> **更多信息：数据压缩向导**
> 可以在 http://msdn.microsoft.com/en-us/library/cc280496(v=SQL.110).aspx 上了解有关数据压缩向导的更多信息。

### 估计压缩

确定对象压缩效益的最佳方法是使用 sp_estimate_data_compression_savings 存储过程。压缩的效益取决于数据唯一性等因素。sp_estimate_data_compression_savings 存储过程仅在 SQL Server 2012 Enterprise 版中可用。

存储过程的语法如下：

```
sp_estimate_data_compression_savings [@schema_name = ] 'schema_name', [ @object_name = ]
'object_name', [@index_id = ] index_id [,@partition_number = ] partition_number,
[@data_compression = ] 'data_compression'
```

例如，要配置 AdventureWorks2012 数据库中 HumanResources.Employee 表上使用行压缩的压缩效益估计，请执行以下 Transact-SQL 语句：

```
USE AdventureWorks2012;
GO
EXEC sp_estimate_data_compression_savings 'HumanResources', 'Employee', NULL, NULL,
'ROW';
GO
```





要配置在同一表上使用页压缩的压缩收益估计，请执行以下 Transact-SQL 语句：

```
USE AdventureWorks2012;
GO
EXEC sp_estimate_data_compression_savings 'HumanResources', 'Employee', NULL, NULL,
'PAGE';
GO
```

**更多信息 SP_ESTIMATE_DATA_COMPRESSION SAVINGS**

你可以在 http://msdn.microsoft.com/en-us/library/cc280574(v=sql.110).aspx 上了解如何估计压缩收益的更多信息。

## 使用透明数据加密加密数据库

透明数据加密 (TDE) 使你能够加密整个数据库。TDE 可保护数据库免遭未经授权的第三方访问存储数据库的硬盘或备份。TDE 使用存储在数据库启动记录中的数据库加密密钥 (DEK) 对数据库进行加密。DEK 反过来由数据库主密钥保护，而数据库主密钥又由服务主密钥保护。你可以使用 BitLocker 驱动器加密（Windows Server 2008 和 Windows Server 2008 R2 支持的全卷加密方法），但这不能确保数据库备份已加密。

**注意 TDE 和 tempdb**

如果实例上的任何数据库使用 TDE，则 tempdb 系统数据库也将被加密。

要使用 TDE 加密数据库，必须执行以下步骤：

- 1. 创建主加密密钥。
- 2. 创建由主密钥保护的证书。
- 3. 创建 DEK 并使用证书对其进行保护。
- 4. 加密数据库。

部署 TDE 的第一步是创建主加密密钥。你可以使用 CREATE MASTER KEY ENCRYPTION BY PASSWORD 语句来完成此操作。例如，可以使用以下查询来实现：

```
USE master;
GO
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<MasterKeyPasswordHere>';
GO
```

创建主加密密钥后，下一步是创建用于加密数据库的证书。你可以使用 CREATE CERTIFICATE 语句来完成此操作。例如，要创建名为 ServerCertificate 且使用主体名称 Server Certificate 的证书，请使用以下查询：

```
CREATE CERTIFICATE ServerCertificate WITH SUBJECT = 'Server Certificate';
GO
```

主密钥和证书就位后，可以为特定数据库创建 DEK。你可以使用 CREATE DATABASE ENCRYPTION KEY 语句来完成此操作。例如，以下查询为 AdventureWorks2012 数据库创建 DEK：

```
USE AdventureWorks2012;
GO
CREATE DATABASE ENCRYPTION KEY
WITH ALGORITHM = AES_128
ENCRYPTION BY SERVER CERTIFICATE ServerCertificate;
GO
```

所有相应的密钥和证书就位后，可以使用 ALTER DATABASE 语句加密数据库。例如，要加密 AdventureWorks2012 数据库，请使用以下查询：

```
ALTER DATABASE AdventureWorks2012
SET ENCRYPTION ON;
GO
```

使用 TDE 时，应在 master 数据库中创建服务器证书的备份。如果未备份此证书而丢失数据库服务器，则无法访问受 TDE 保护的数据库中的数据。你可以使用 BACKUP CERTIFICATE 语句创建证书和私钥的备份（证书恢复所需的两者）。私钥密码不必与数据库主密钥密码相同。例如，以下代码在 master 系统数据库中运行时，会将 ServerCertificate 证书备份到名为 ServerCertExport 的文件和名为 PrivateKeyFile 的私钥：

```
BACKUP CERTIFICATE ServerCertificate
TO FILE = 'ServerCertExport'
WITH PRIVATE KEY
(
    FILE = 'PrivateKeyFile',
    ENCRYPTION BY PASSWORD = '<PrivateKeyPasswordHere>'
);
GO
```

SQL Server 会将这些备份文件写入实例的 \\MSSQL\\DATA 目录中。

**更多信息 透明数据加密**
你可以在 http://msdn.microsoft.com/en-us/library/bb934049(SQL.110).aspx 上了解有关透明数据加密的更多信息。

### 快速检查

- 创建相应的密钥和证书后，使用哪个 Transact-SQL 语句来加密数据库？

### 快速检查答案

- 使用带有 SET ENCRYPTION ON 选项的 ALTER DATABASE。

## 分区索引和表

分区将索引和表数据分布到多个文件组中。数据被分区，以便将行组映射到单个分区。表或索引的所有分区必须位于同一数据库中。只能在 SQL Server 2012 的 Enterprise 和 Developer 版本中使用分区索引和表。SQL Server 2012 的 x64 版本支持最多 15,000 个分区。可以在 SQL Server 2012 的 x86 版本上创建超过 1,000 个分区，但 Microsoft 不支持此操作。

表和索引分区涉及以下概念：

- **分区函数** 根据分区列的值，定义索引或表的行如何映射到特定分区
- **分区方案** 将分区函数的分区映射到文件组集合
- **分区列** 分区函数用于对索引或表进行分区的索引或表的列
- **对齐索引** 使用与其所属表相同的分区方案的索引
- **非对齐索引** 与其所属表独立分区的索引
- **分区消除** 查询优化器仅访问满足查询筛选条件的相应分区的过程

创建分区表或索引时，请遵循以下一般步骤：

- 1. 创建将托管分区的文件组或文件组。
- 2. 创建分区函数，根据特定列的值将表或索引的行分配到分区。
- 3. 创建将分区映射到文件组的分区方案。
- 4. 创建或修改索引或表并指定分区方案。

分区表或索引需要以下权限：

- 若要创建分区表，用户需要数据库中的 CREATE TABLE 权限、正在其中创建表的架构上的 ALTER 权限，以及以下权限之一：
  - ALTER ANY DATASPACE 权限
  - 数据库上的 CONTROL 或 ALTER 权限
  - 实例上的 CONTROL SERVER 或 ALTER ANY DATABASE 权限

- 若要创建分区索引，用户需要托管索引的表或视图上的 ALTER 权限，以及以下权限之一：
  - ALTER ANY DATASPACE 权限
  - 数据库上的 CONTROL 或 ALTER 权限
  - 实例上的 CONTROL SERVER 或 ALTER ANY DATABASE 权限

要创建分区表，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要分区的表，选择“存储”，然后选择“创建分区”。
- 2. 在“创建分区向导”的第一页上，单击“下一步”。
- 3. 在“选择分区列”页（如图 3-19 所示）上，选择要用于分区表的列。还可以启用以下选项：
  - 将此表与所选分区表共置 此选项可提高查询效率。
  - 将非唯一索引和唯一索引与索引分区列存储对齐 此选项使你能够更有效地将分区移入和移出分区表。

![](img/59f8a99a90772f125fba7c8bc5614a94_163_0.png)

图 3-19 选择分区列

- 4. 在“选择分区函数”页上，选择现有分区函数或指定新分区函数的名称。
- 5. 在“选择分区方案”页上，选择现有分区方案或输入新分区方案的名称。
- 6. 在“映射分区”页上，选择“左边界”或“右边界”以确定是否在每个文件组中包含最高或最低边界值。在“边界”列中，指定边界值（如图 3-20 所示）。如果要将日期值与分区列一起使用，也可以选择“设置边界”。这对于根据日期将表数据分离到文件组中很有用，但仅在分区列的类型为 date、datetime、smalldatetime、datetime2 或 datetimeoffset 时可用。

![](img/59f8a99a90772f125fba7c8bc5614a94_164_0.png)

图 3-20 映射分区

- 7. 在“选择输出选项”页上，在“创建脚本”或“立即运行”或按计划运行之间进行选择。
- 8. 在“查看摘要”页上，单击“完成”。

可以使用 CREATE PARTITION FUNCTION 语句创建分区函数。例如，要创建名为 PartFunction 且使用数字 50 将表分为两个分区的函数，请使用以下语句：

```
CREATE PARTITION FUNCTION PartFunction (int)
AS RANGE LEFT FOR VALUES (50);
```

可以使用 CREATE PARTITION SCHEME 语句创建分区方案。例如，要创建名为 PartScheme 且将分区函数 PartFunction 应用于文件组 FgOne 和 FgTwo 的分区方案，请使用以下查询：

```
CREATE PARTITION SCHEME PartScheme
AS PARTITION PartFunction
```



```
GO

T0 (FgOne, FgTwo);
```

您可以通过引用分区方案来创建分区表。例如，要创建名为 Exemplar 且使用 PartScheme 分区方案对 col1 进行分区的表，请使用以下查询：

```
CREATE TABLE Exemplar (col1 int, col2 char(20))
ON PartScheme (col1);
```

```
GO
```

您可以使用 ALTER PARTITION FUNCTION 语句通过将一个分区拆分为两个或将两个分区合并为一个来修改现有的分区函数。您可以使用 ALTER PARTITION SCHEME 语句来修改现有的分区方案。

> 详细信息：分区索引和表
> 您可以在 http://msdn.microsoft.com/en-us/library/ms190787(SQL.110).aspx 上了解有关分区表和索引的更多信息。

## 管理日志文件

事务日志文件使用 .ldf 扩展名。尽管数据库可能有多个日志文件，但 SQL Server 将这些多个日志文件视为单个连续文件虚拟日志文件。如果日志记录从未被删除，日志将增长到占用其所在的卷。日志截断是数据库引擎释放逻辑日志中空间以供事务日志重用的过程。日志截断会在以下情况中自动发生：

- 当数据库使用简单恢复模式时，数据库引擎在检查点后截断事务日志。每当日志记录数达到数据库引擎在恢复间隔服务器配置选项期间确定可以处理的数量时，就会触发自动检查点。在简单恢复模式下，当虚拟日志文件填充 70% 时，数据库引擎会触发自动检查点。您可以使用 CHECKPOINT 语句手动触发检查点。

- 当数据库使用完整恢复模式或大量日志恢复模式时，只要自上次备份以来发生过检查点，数据库引擎就会在日志备份后截断事务日志。您将在第 11 章“备份和还原”中了解有关备份事务日志的更多信息。

您可以使用 DBCC SQLPERF (LOGSPACE) 命令来监视使用的日志空间量。图 3-21 显示了此命令的输出。

![](img/59f8a99a90772f125fba7c8bc5614a94_166_0.png)

**图 3-21 DBCC SQLPERF (LOGSPACE)**

您可以使用带有 ADD LOG FILE 选项的 ALTER DATABASE 语句将日志文件添加到数据库。您可以使用带有 MODIFY FILE 选项的 ALTER DATABASE 语句并指定 SIZE 和 MAXSIZE 值来修改事务日志文件的大小。默认情况下，SQL Server 2012 事务日志文件配置为按 10% 自动增长，最大可达 2,097,152 MB。

> 详细信息：事务日志文件
> 您可以在 http://msdn.microsoft.com/en-us/library/ms190925(SQL.110).aspx 上了解有关事务日志的更多信息。

## 使用数据库控制台命令

数据库控制台命令 (DBCC) 使您能够使用查询而不是使用 SQL Server Management Studio 图形用户界面 (GUI) 来执行 SQL Server 2012 管理任务。DBCC 命令分为以下几类：

- **维护** 对数据库、索引或文件组执行维护任务的命令
- **信息** 显示 SQL Server 信息的命令
- **验证** 使您能够验证对数据库、表、索引、目录或文件组的操作的命令
- **杂项** 使您能够执行诸如启用跟踪标志或修改加载到内存中的动态链接库 (DLL) 等任务的命令

### 维护语句

DBCC 维护语句、其功能以及运行它们所需的权限如下：

- **DBCC CLEANTABLE** 从索引视图或表中的已删除变长列回收空间。用户必须拥有表或索引视图，或是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。

- **DBCC DBREINDEX** 为表重新生成一个或多个索引。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。此语句在此版本的 SQL Server 中已弃用，您应使用 ALTER INDEX 来执行此任务。

- **DBCC DROPCLEANBUFFERS** 从缓冲池中删除所有干净缓冲区。用户必须是 sysadmin 固定服务器角色的成员。

- **DBCC FREEPROCCACHE** 从计划缓存中删除所有元素、计划缓存中的特定计划或与特定资源池相关的所有缓存条目。用户必须在数据库引擎中拥有 ALTER SERVER STATE 权限。

- **DBCC INDEXDEFRAG** 对索引进行碎片整理。此功能将在未来版本的 SQL Server 中删除，您应改用 ALTER INDEX。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。

- **DBCC SHRINKDATABASE** 缩小指定数据库的所有数据文件和日志文件的大小。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC SHRINKFILE** 缩小指定的数据文件或日志文件。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC UPDATEUSAGE** 更新目录视图的页和行计数数据以消除不准确之处。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。此语句提供用于向后兼容。

### 信息语句

DBCC 信息语句、其功能以及运行它们所需的权限如下：

- **DBCC INPUTBUFFER** 显示从客户端到数据库引擎的最后一条语句。用户必须是 sysadmin 固定服务器角色的成员或拥有 VIEW SERVER STATE 权限。

- **DBCC OPENTRAN** 显示关于最早运行的事务、最早运行的分布式事务和最早运行的非分布式事务的信息。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC OUTPUTBUFFER** 以十六进制和 ASCII 格式显示特定 session_id 的当前输出缓冲区。用户必须是 sysadmin 固定服务器角色的成员。

- **DBCC PROCACHE** 提供有关过程缓存的信息。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC SHOW_STATISTICS** 为表或索引视图提供当前查询优化器统计信息。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。

- **DBCC SHOWCONTIG** 为表、视图或索引提供碎片信息。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。此语句已弃用，您应迁移到使用适当的动态管理视图来获取此信息。

- **DBCC SQLPERF** 显示实例托管的所有数据库的事务日志空间使用情况统计信息。访问需要服务器上的 VIEW SERVER STATE 权限。

- **DBCC TRACESTATUS** 提供有关跟踪标志的信息。用户必须是 public 角色的成员。

- **DBCC USEROPTIONS** 提供当前在连接上设置的选项的信息。用户必须是 public 角色的成员。

### 验证语句

DBCC 验证语句、其功能以及运行它们所需的权限如下：

- **DBCC CHECKALLOC** 对磁盘空间分配结构执行一致性检查。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC CHECKCATALOG** 检查联机数据库的目录一致性。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC CHECKCONSTRAINTS** 验证当前数据库中表上的特定约束或所有约束的完整性。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。

- **DBCC CHECKDB** 检查特定数据库中所有对象的物理和逻辑完整性；运行 DBCC CHECKALLOC、DBCC CHECKTABLE 和 DBCC CHECKCATALOG；验证每个索引视图的内容、表元数据、文件系统目录和文件之间的链接级一致性（在使用 FILESTREAM 在文件系统上存储 varbinary(max) 数据时）；并检查 Service Broker 数据。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。





### 有关 DBCC CHECKDB 的详细信息

可以在 http://msdn.microsoft.com/en-us/library/ms176064(SQL.110).aspx 上了解有关 DBCC CHECKDB 的详细信息。

- **DBCC CHECKFILEGROUP** 验证特定文件组中索引视图和表的分配和结构完整性。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。
- **DBCC CHECKIDENT** 验证并（如有必要）更改特定表的标识值。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。
- **DBCC CHECKTABLE** 验证构成表或索引视图的所有页和结构的完整性。用户必须是 sysadmin 固定服务器角色或 db_owner 或 db_ddladmin 固定数据库角色的成员。

> **考试提示**
> 在参加 70-462 考试之前，请熟悉 DBCC CHECKDB 的功能。

## 其他语句

以下是各种 DBCC 语句、其功能以及运行它们所需的权限：

- **DBCC dllname (FREE)** 从内存中卸载特定的扩展存储过程 DLL。用户必须是 sysadmin 固定服务器角色或 db_owner 固定数据库角色的成员。
- **DBCC FREESESSIONCACHE** 刷新分布式查询连接缓存。用户必须是 sysadmin 固定服务器角色的成员。
- **DBCC FREESYSTEMCACHE** 从所有缓存中刷新所有未使用的缓存条目。访问需要 ALTER SERVER STATE 权限。
- **DBCC HELP** 提供有关特定 DBCC 命令的信息。用户必须是 sysadmin 固定服务器角色的成员。
- **DBCC TRACEOFF** 禁用特定的跟踪标志。用户必须是 sysadmin 固定服务器角色的成员。
- **DBCC TRACEON** 启用特定的跟踪标志。用户必须是 sysadmin 固定服务器角色的成员。

### 有关 DBCC 的详细信息

可以在 http://msdn.microsoft.com/en-us/library/ms188796(SQL.110).aspx 上了解有关 DBCC 的详细信息。

在此练习中，你将对表进行分区、配置加密和压缩，并管理 SQL Server 日志文件。

## 练习 1 对表进行分区

在此练习中，向 WingTipToys2012 数据库添加文件组和文件。创建分区函数和分区方案，然后创建使用该分区方案的表。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。
- 2. 使用 SQL Server Management Studio 在实例 SQL-A 上创建名为 WingTipToys2012 的数据库。
- 3. 向数据库 WingTipToys2012 添加文件组 FgOne、FgTwo 和 FgThree。
- 4. 向 FgOne 添加名为 file1 的数据库文件，向 FgTwo 添加名为 file2 的数据库文件，向 FgThree 添加名为 file3 的数据库文件。
- 5. 在 WingTipToys2012 数据库上使用 Transact-SQL 创建名为 WTPartFunction 的分区函数，用于整数数据类型，RANGE LEFT 值为 30 和 60。
- 6. 使用 Transact-SQL 创建名为 WTPartScheme 的分区方案，用于 WTPartFunction，针对 FgOne、FgTwo 和 FgThree。
- 7. 创建名为 Toys 的表，其中列 1 使用整数数据类型，列 2 使用 char(30) 数据类型，并在列 1 上使用 WTPartScheme。

## 练习 2 配置加密和压缩

在此练习中，连接到实例 SQL-A\ALTERNATE，创建新数据库，加密该新数据库，然后创建新表并对其配置压缩。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 连接到实例 SQL-A\Alternate。
- 2. 使用默认设置创建名为 WingTipToys2012 的新数据库。
- 3. 使用适当的 Transact-SQL 查询使用透明数据库加密来加密 WingTipToys2012 数据库。
- 4. 在 WingTipToys2012 数据库中创建名为 Aeroplanes 的表。该表应包含名为 Model 的单个列，并应使用 varchar(max) 数据类型。
- 5. 配置 Aeroplanes 表以使用行级压缩。
- 6. 在 WingTipToys2012 数据库中创建名为 Helicopters 的表。该表应包含名为 Model 的单个列，并应使用 varchar(max) 数据类型。
- 7. 配置 Helicopters 表以使用页级压缩。

## 练习 3 管理事务日志文件

在此练习中，你将管理事务日志文件。要完成此练习，请执行以下步骤：

- 1. 在 SQL-A 上的默认实例中，向 WingTipToys2012 数据库的事务日志添加文件。
- 2. 在 WingTipToys2012 数据库中触发事务日志文件检查点。
- 3. 使用适当的 Transact-SQL 代码确定事务日志中可用的空闲空间大小。

## 课程摘要

- 文件组是数据库文件的集合，可用于实现表和索引的分区。
- 在对实例上的数据库进行标准化时，将 model 系统数据库配置为模板。
- 包含的数据库是不依赖于数据库引擎的数据库。这使得在实例之间以及迁移到基于云的部署（例如 SQL Azure）时能够轻松移动数据库。
- 行级压缩修改数据类型以减少所用存储空间的大小。页级压缩使用字典压缩技术并提供更大的空间节省，但代价是 CPU 使用量。
- 透明数据加密 (TDE) 允许你加密整个数据库。数据库在备份后仍将保持加密状态。
- 事务日志截断取决于配置的恢复模型。你可以使用 CHECKPOINT 语句强制执行检查点。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

- 1. 你将使用哪个语句向现有数据库添加文件组？
  A. ALTER DATABASE
  B. CREATE DATABASE
  C. ALTER TABLE
  D. CREATE TABLE

- 2. STUDENTS 表包含本地大学学生的姓名、地址和联系信息。列包括 Student_Name、DOB、Telephone、Email、Street_Address、Town、State 和 Zip Code。IDX1 是 Student_Name 列上的索引。鉴于此信息，以下哪个语句将最大程度减少存储 STUDENTS 表数据所需的空间？
A. ALTER TABLE STUDENTS REBUILD WITH (DATA_COMPRESSION=ROW)
B. ALTER TABLE STUDENTS REBUILD WITH (DATA_COMPRESSION=PAGE)
C. ALTER INDEX IDX1 ON STUDENTS REBUILD PARTITION ALL WITH (DATA_COMPRESSION=ROW)
D. ALTER INDEX IDX1 ON STUDENTS REBUILD PARTITION ALL WITH (DATA_COMPRESSION=PAGE)

- 3. 在为数据库启用透明数据加密之前，必须执行以下哪些操作？（每个正确答案都呈现完整解决方案的一部分。选择三个。）
A. 创建主加密密钥。
B. 创建证书。
C. 创建数据库加密密钥。
D. 启用页级压缩。

- 4. 如果要检查特定数据库中所有对象的物理和逻辑完整性，将运行哪个命令？
A. DBCC CHECKFILEGROUP
B. DBCC CHECKDB
C. DBCC SQLPERF
D. DBCC SHRINKDATABASE

## 案例场景

在以下案例场景中，应用你所学的有关配置其他 SQL Server 组件以及管理和配置数据库的知识。你可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：配置 FILESTREAM 和 FileTable

你最近在名为 SYDNEY-DB 的服务器上部署了 SQL Server 2012。你想使用此服务器存储大量图像文件，其中大多数文件的大小在 10 MB 到 20 MB 之间。考虑到此目标，你想在 SQL Server-DB 上的默认实例中配置 FILESTREAM 支持。你还想配置 FileTables 以简化将图像文件添加到数据库的过程。请根据此信息回答以下问题：

- 1. 必须采取哪些一般步骤才能在服务器 SYDNEY-DB 的默认实例上启用 FILESTREAM？

- 2. 在服务器 SYDNEY-DB 的默认实例上启用 FILESTREAM 后，必须采取哪些一般步骤来创建 FileTable？





## 案例场景 2：部署透明数据加密

您希望部署透明数据加密 (TDE) 来保护托管在组织某个 SQL Server 2012 数据库引擎实例上的 ContosoCars2012 数据库。请据此回答以下问题：

- 1. 您将使用哪个查询来创建使用密码 P@ssw0rd 的主加密密钥？
- 2. 如果证书名称为 ServerCertA 且主题名称为 Server Certificate A，您将使用哪个查询来创建加密数据库的证书？
- 3. 如果使用 AES_128 加密算法和 ServerCertA，您将使用哪个查询为 ContosoCars2012 数据库创建数据库加密密钥 (DEK)？
- 4. 您将使用哪个查询来加密 ContosoCars2012 数据库？
- 5. 您将使用哪个查询将服务器证书备份到名为 CertExport 的文件，并将私钥备份到使用密码 P@ssw0rd 的名为 PrivateKey 的文件？

## 建议的练习

为帮助您成功掌握本章中介绍的考试目标，请完成以下任务。

## FILESTREAM 和 FileTable

在完成以下练习中的每个任务之前，请列出您将采取的步骤来完成任务。完成任务后，评估您预测所需步骤的准确性。

- ■ 练习 1 在服务器 SQL-A 上托管的 ALTERNATE 实例中启用 FILESTREAM。
- ■ 练习 2 在服务器 SQL-A 的 ALTERNATE 实例上创建一个新的自定义数据库。在此数据库中创建并填充一个 FileTable。

## 透明数据加密和表分区

在完成以下练习中的每个任务之前，请列出您将采取的步骤来完成任务。完成任务后，评估您预测所需步骤的准确性。

- ■ 练习 1 使用 TDE 加密 SQL-A 上 ALTERNATE 实例中的新数据库。
- ■ 练习 2 向新自定义数据库添加第二个文件组和文件。创建一个使用主文件组和第二个文件组的分区表。

本节包含本章课程复习问题的答案和案例场景的解决方案。

## 第 1 课

- 1. 正确答案：D
- A. 错误。您无法使用 SQL Server Management Studio 向用户授予 Integration Services 的访问权限。
- B. 错误。您无法使用 SQL Server 配置管理器向用户授予 Integration Services 的访问权限。
- C. 错误。SQL Server Data Tools 使您能够创建 Analysis Services、Integration Services 和 Report Server 项目，但不能用于向用户授予 Integration Services 的访问权限。
- D. 正确。Dcomcnfg.exe 是您可以用来向非管理员用户授予 Integration Services 访问权限的工具。

- 2. 正确答案：B
- A. 错误。您无法使用 SQL Server Management Studio 更改 Reporting Services 执行帐户。
- B. 正确。您使用 Reporting Services 配置管理器来更改 Reporting Services 执行帐户。
- C. 错误。您无法使用 SQL Server 配置管理器更改 Reporting Services 执行帐户。
- D. 错误。您无法使用 SQL Server 安装中心更改 Reporting Services 执行帐户。

- 3. 正确答案：A
- A. 正确。表的全文索引最大数量为 1。
- B. 错误。表的全文索引最大数量为 1。您不能为分区表拥有 32 个全文索引。
- C. 错误。表的全文索引最大数量为 1。您不能为分区表拥有 1,024 个全文索引。
- D. 错误。表的全文索引最大数量为 1。您不能为分区表拥有 2,048 个全文索引。

- 4. 正确答案：A 和 C
- A. 正确。要启用 FILESTREAM，必须在 SQL Server 配置管理器中编辑 SQL Server 服务的属性。
- B. 错误。您无需在 SQL Server 配置管理器中编辑 Analysis Services 服务的属性来启用 FILESTREAM。
- C. 正确。您必须运行 sp_configure filestream_access_level, X，其中 X 为非零值，以启用 FILESTREAM。
- D. 错误。运行 sp_configure filestream_access_level, 0 会禁用 FILESTREAM。

## 第 2 课

- 1. 正确答案：A
- A. 正确。您可以使用 ALTER DATABASE 语句向现有数据库添加文件组。
- B. 错误。CREATE DATABASE 语句使您能够创建新数据库，但不能修改现有数据库。
- C. 错误。ALTER TABLE 语句使您能够修改表，但不能修改数据库。
- D. 错误。CREATE TABLE 语句使您能够创建表，但不能修改数据库。

- 2. 正确答案：B
- A. 错误。考虑到表的属性，实现页级压缩将比实现行级压缩提供更大的空间使用量减少。
- B. 正确。除非表数据是唯一的，否则页级压缩提供最大的压缩率，但会增加 CPU 使用成本。
- C. 错误。在这种情况下，使用行压缩压缩索引不会提供压缩整个表所带来的节省空间效果。
- D. 错误。在这种情况下，使用页压缩压缩索引不会提供压缩整个表所带来的节省空间效果。

- 3. 正确答案：A、B 和 C
- A. 正确。在数据库上启用 TDE 之前，必须先创建主加密密钥。
- B. 正确。在数据库上启用 TDE 之前，必须先创建证书。
- C. 正确。在数据库上启用 TDE 之前，必须先创建数据库加密密钥。
- D. 错误。在数据库上启用 TDE 之前，不需要启用页级压缩。

- 4. 正确答案：B
- A. 错误。DBCC CHECKFILEGROUP 验证特定文件组的索引视图和表的分配及结构完整性，但不验证整个数据库。
- B. 正确。DBCC CHECKDB 检查特定数据库中所有对象的物理和逻辑完整性。
- C. 错误。DBCC SQLPERF 提供事务日志空间统计信息。
- D. 错误。DBCC SHRINKDATABASE 会缩小指定数据库的所有数据文件和日志文件的大小。

## 案例场景 1

- 1. 要在服务器 SYDNEY-DB 的默认实例上启用 FILESTREAM，必须执行以下一般步骤：
- A. 编辑 SQL Server 服务的属性以启用 FILESTREAM。
- B. 运行 sp_configure filestream_access_level, X 存储过程，其中 X 为 1 或 2。
- C. 重启 SQL Server 服务。
- D. 创建 FILESTREAM 文件组。
- E. 向 FILESTREAM 文件组添加文件。

- 2. 在服务器 SYDNEY-DB 的默认实例上启用 FILESTREAM 后，必须执行以下一般步骤来部署 FileTable：
- A. 在数据库级别启用非事务性访问。
- B. 在数据库级别为 FileTables 指定目录。
- C. 创建作为 FileTable 的表。

## 案例场景 2

- 1. 使用以下查询创建使用密码 P@ssw0rd 的主加密密钥：

```
USE master;
GO
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'P@ssw0rd';
GO
```

- 2. 使用以下查询创建带有主题名称 'Server Certificate A' 的证书 ServerCertA：

```
CREATE CERTIFICATE ServerCertA WITH SUBJECT = 'Server Certificate A';
GO
```

- 3. 使用以下查询使用 AES_128 加密算法和证书 ServerCertA 为数据库 ContosoCars2012 创建 DEK：

```
USE ContosoCars2012;
GO
CREATE DATABASE ENCRYPTION KEY
WITH ALGORITHM = AES_128
ENCRYPTION BY SERVER CERTIFICATE ServerCertA;
GO
```

- 4. 使用以下语句加密 ContosoCars2012 数据库：

```
ALTER DATABASE ContosoCars2012
SET ENCRYPTION ON;
GO
```

- 5. 使用以下语句将服务器证书备份到名为 CertExport 的文件，并使用密码 P@ssw0rd 将私钥备份到名为 PrivateKey 的文件：

```
BACKUP CERTIFICATE ServerCertA
TO FILE = 'CertExport'
WITH PRIVATE KEY
(
 FILE = 'PrivateKeyFile',
 ENCRYPTION BY PASSWORD = 'P@ssw0rd'
);
GO





## 迁移、导入和导出

### 本章考试目标：

- 实施迁移策略。
- 导入和导出数据。

本章将介绍可用于将数据库引擎实例从早期版本的 Microsoft SQL Server 升级到 SQL Server 2012 的方法。在无法或不希望升级数据库引擎的情况下，你将学习如何将现有数据库迁移到新实例（该实例可位于同一主机系统或不同主机系统上）。你还将学习如何将大量数据从一个表或一组表复制到同一实例或不同实例上的其他数据库，以及可用于执行批量导入和导出操作的不同技术。

### 本章课程：

- 课程 1：迁移到 SQL Server 2012  142
- 课程 2：导入和导出数据  162

### 开始之前

要完成本章的课程，请确保你已：

- 完成了简介中概述的设置任务。
- 完成了第 1 章“规划和安装 SQL Server 2012”至第 3 章“配置 SQL Server 2012 组件”的课后练习。

### 课程 1：迁移到 SQL Server 2012

本课程介绍如何从早期版本的 SQL Server（包括其他 SQL Server 2012 实例）迁移到 SQL Server 2012。迁移不仅包括移动或复制数据库，还包括移动 SQL 登录名等安全主体。你还将了解在什么情况下可以将 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 实例升级到 SQL Server 2012。

### 完成本课程后，你将能够：

- 将实例升级到 SQL Server 2012。
- 将数据库从一个实例复制到另一个实例。
- 将 SQL 登录名迁移到 SQL Server 2012。
- 从早期版本迁移到 SQL Server 2012。
- 将数据从其他来源迁移到 SQL Server 2012。

预计课程时间：60 分钟

### 将实例升级到 SQL Server 2012

升级实例是将 SQL Server 程序文件从早期版本的 SQL Server 升级到 SQL Server 2012 的过程。升级过程可以最大限度地降低过渡到 SQL Server 2012 的复杂性，因为在执行升级时，所有数据库和安全设置都会移动到新平台。是否能执行升级取决于以下问题的答案。

- 你正在从哪个版本的 SQL Server 升级？这将限制你可以升级到的 SQL Server 2012 版本。
- 你正在从哪个 SQL 实例处理器架构升级？你只能升级到使用相同处理器架构的 SQL Server 2012 实例。
- 主机操作系统（包括处理器架构 x86 或 x64）将影响所需升级是否可行。

SQL Server 的早期版本支持 Itanium 架构，这是一种特殊的 64 位处理器架构，与 SQL Server 2012 支持的 x64 架构不同。SQL Server 2012 不支持 Itanium 架构，你无法将早期版本 SQL Server 的任何 Itanium 版本升级到 SQL Server 2012。如果你的数据库托管在 Itanium 架构的 SQL Server 2012 实例上，则必须执行迁移而不是升级到 SQL Server 2012。

> **考试提示**
> 
> 无法执行跨架构升级，因此无法将 SQL Server 的 x86 实例升级到 x64 实例，也无法将 x64 实例升级到 x86 实例。

### 从 SQL Server 2005 升级

从 SQL Server 2005 升级到 SQL Server 2012 的关键是确保主机操作系统支持 SQL Server 2012。例如，你无法在 Microsoft Windows Server 2003 或 Windows Server 2003 R2 上部署 SQL Server 2012（这些是 SQL Server 2005 的受支持平台）。同时支持 SQL Server 2005 和 SQL Server 2012 的唯一操作系统是 Windows Server 2008 和 Windows Vista。虽然可以将 Windows Server 2003 主机升级到 Windows Server 2008，然后将 SQL Server 2005 升级到 SQL Server 2012，但将在 Windows Server 2003 上运行的 SQL Server 2005 实例中托管的数据库迁移到运行在不同主机操作系统上的 SQL Server 2012 所需的工作量要小得多。

在执行升级之前，请确保已将 SQL Server 2005 Service Pack 4 应用到 SQL Server 2005 实例。在规划升级时，请记住，你正在从中升级的版本限制了你可以升级到的版本。这些限制如下：

- SQL Server 2005 SP4 Enterprise 可升级到 SQL Server 2012 Enterprise 和 Business Intelligence 版本
- SQL Server 2005 SP4 Developer 可升级到 SQL Server 2012 Developer 版本
- SQL Server 2005 SP4 Standard 可升级到 SQL Server 2012 Enterprise、Business Intelligence 和 Standard 版本
- SQL Server 2005 SP4 Workgroup 可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard 和 Web 版本
- SQL Server 2005 SP4 Express（Express with Tools、Express with Advanced Services）可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard、Web 和 Express 版本

> **考试提示**
> 
> 确保要升级的实例的主机操作系统运行的是 Windows Server 2008 或更高版本，因为 Windows Server 2003 和 Windows Server 2003 R2 不是 SQL Server 2012 的受支持平台。

### 从 SQL Server 2008 升级

可以将 SQL Server 2008 升级到 SQL Server 2012。在升级到 SQL Server 2012 之前，必须先应用 SQL Server 2008 Service Pack 2。可以执行以下升级：

- SQL Server 2008 SP2 Enterprise 可升级到 SQL Server 2012 Enterprise 或 Business Intelligence 版本
- SQL Server 2008 SP2 Developer 可升级到 SQL Server 2012 Developer 版本
- SQL Server 2008 SP2 Standard 可升级到 SQL Server 2012 Enterprise、Business Intelligence 或 Standard 版本
- SQL Server 2008 SP2 Web 可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard 或 Web 版本
- SQL Server 2008 SP2 Workgroup 可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard 或 Web 版本
- SQL Server 2008 SP2 Express（Express with Tools、Express with Advanced Services）可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard、Web 或 Express 版本

### 从 SQL Server 2008 R2 升级

可以将 SQL Server 2008 R2 升级到 SQL Server 2012。在升级到 SQL Server 2012 之前，必须先将 Service Pack 1 应用到 SQL Server 2008 R2。可以执行以下升级：

- SQL Server 2008 R2 SP1 Datacenter 可升级到 SQL Server 2012 Enterprise 和 Business Intelligence 版本
- SQL Server 2008 R2 SP1 Enterprise 可升级到 SQL Server 2012 Enterprise 和 Business Intelligence 版本
- SQL Server 2008 R2 SP1 Developer 可升级到 SQL Server 2012 Developer 版本
- SQL Server 2008 R2 SP1 Standard 可升级到 SQL Server 2012 Enterprise、Business Intelligence 和 Standard 版本
- SQL Server 2008 R2 SP1 Web 可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard 和 Web 版本
- SQL Server 2008 R2 SP1 Workgroup 可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard 和 Web 版本
- SQL Server 2008 R2 SP1 Express（Express with Tools、Express with Advanced Services）可升级到 SQL Server 2012 Enterprise、Business Intelligence、Standard、Web 和 Express 版本

### 同版本升级

还可以执行同版本升级。如果发现部署的版本不具备所需的所有功能，则可能需要执行此操作。同版本升级只能从特定版本执行，且必须在同一处理器架构内进行，无法降级到“较低”版本。

可以执行以下 SQL Server 2012 同版本升级：

- SQL Server 2012 Enterprise 可升级到 Business Intelligence 版本。
- SQL Server 2012 Business Intelligence 版本可升级到 Enterprise 版本。
- SQL Server 2012 Standard 版本可升级到 Enterprise 或 Business Intelligence 版本。
- SQL Server 2012 Developer 版本可升级到 Enterprise、Business Intelligence、Standard 或 Web 版本。
- SQL Server 2012 Web 版本可升级到 Enterprise、Business Intelligence 和 Standard 版本。
- SQL Server 2012 Express 版本可升级到 Enterprise、Business Intelligence、Standard 和 Web 版本。
- SQL Server 2012 Evaluation 版本可升级到 Enterprise、Business Intelligence、Standard 和 Web 版本。

执行升级时，请记住，实例的数据库引擎、分析服务和报表服务功能的版本号必须相同。例如，如果 SQL Server 2008 R2 实例托管了数据库引擎和分析服务功能，则无法仅将数据库引擎升级到 SQL Server 2012。还必须升级实例的分析服务功能。可以在与 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 相同的主机服务器上安装 SQL Server 2012 实例。

> **详细信息 支持的版本和版本升级**
> 
> 可以在 http://msdn.microsoft.com/en-us/library/ms143391(SQL.110).aspx 上了解可升级到 SQL Server 2012 的 SQL Server 版本和版本的详细信息。

### 升级顾问

升级顾问是随 SQL Server 2012 安装媒体提供的工具，可用于识别可能阻止升级的问题。可以针对 SQL Server 2005、SQL Server 2008 和 SQL Server 2008 R2 实例运行升级顾问。升级顾问可用于检查以下 SQL Server 功能：

- 数据库引擎
- 分析服务



- 报表服务
- 集成服务

不能使用升级顾问检查桌面应用程序或加密存储过程的兼容性。只能在支持 SQL Server 2012 的主机操作系统上运行升级顾问。运行升级顾问时，选择要对实例上的哪些 SQL Server 组件进行检查，如图 4-1 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_183_0.png)

图 4-1 升级顾问

要运行升级顾问，请执行以下常规步骤：

1. 确保在要安装升级顾问的服务器上安装了 Microsoft .NET Framework 4.0 和 Transact-SQL ScriptDom。可以从 Microsoft 网站下载这些组件。
2. 从 SQL Server 安装中心的“规划”部分单击“安装升级顾问”来安装 SQL Server 2012 升级顾问。
3. 从“程序”菜单的 Microsoft SQL Server 2012 文件夹中运行 SQL Server 2012 升级顾问。
4. 在“欢迎使用 SQL Server 2012 升级顾问”页面上，单击“启动升级顾问分析向导”。在向导的第一页上，单击“下一步”。
5. 在“SQL Server 组件”页面上，单击“检测”以自动确定本地服务器上安装了哪些组件。
6. 在“连接参数”页面上，选择实例名和身份验证方法。使用下拉菜单选择实例名。MSSQLSERVER 表示默认实例。
7. 在“SQL Server 参数”页面上（如图 4-2 所示），选择要分析的数据库。还可以选择要分析的跟踪文件和 SQL 批处理文件。

![](img/59f8a99a90772f125fba7c8bc5614a94_184_0.png)

图 4-2 为升级顾问选择数据库

8. 在“确认升级顾问设置”页面上，查看所选设置，然后单击“运行”。
9. 分析完成后，单击“启动报表”以查看报表。图 4-3 显示了示例 Microsoft SQL Server 2012 升级顾问报表。

![](img/59f8a99a90772f125fba7c8bc5614a94_184_1.png)

图 4-3 升级顾问报表

**更多信息 升级顾问**
可以在 http://msdn.microsoft.com/en-us/library/ms144256(SQL.110).aspx 上了解有关 Microsoft SQL Server 2012 升级顾问的更多信息。

## 使用分布式重播实用程序进行升级准备

分布式重播实用程序使您能够模拟关键任务工作负载。可以在将测试服务器升级到 SQL Server 2012 之前使用它来确定其运行情况。还可以使用它来确定应用程序与 SQL Server 2012 之间是否可能出现任何不兼容情况。有关分布式重播实用程序的更多信息，请参阅第 9 章“排查 SQL Server 2012 问题”。

**更多信息 分布式重播实用程序**
可以在 http://msdn.microsoft.com/en-us/library/ff878702(SQL.110).aspx 上了解有关分布式重播实用程序的更多信息。

## 执行升级

升级将使用 SQL Server 2012 覆盖现有版本的 SQL Server。如果正在升级 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 的 64 位版本，则在升级数据库引擎之前有必要先升级分析服务。如果使用安装向导升级同时包含这两个组件的实例，此过程将自动发生。

在升级到 SQL Server 2012 之前，应执行以下步骤：

- 通过运行适当的数据库控制台命令 (DBCC) 确保数据库处于一致状态。
- 验证系统数据库已启用自动增长。
- 禁用启动存储过程和复制。
- 确保系统卷和将托管 SQL Server 程序文件的卷上有足够的磁盘空间以执行升级。

可以从 SQL Server 安装中心的“安装”页面单击“从 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 升级”来启动升级。也可以从命令行使用带有 /ACTION=UPGRADE 参数的 setup.exe 进行升级。

**更多信息 升级数据库引擎**
可以在 http://msdn.microsoft.com/en-us/library/bb933942(SQL.110).aspx 上了解有关升级数据库引擎的更多信息。

## 将数据库迁移到 SQL Server 2012 实例

迁移数据库时，数据库不再托管在原始实例上。如果在与 SQL Server 2005、SQL Server 2008 或 SQL Server 2008 R2 实例并行安装了 SQL Server 2012 实例，则可能会使用迁移。如果在以前版本的 SQL Server 上托管了大量数据库，则在同一主机上并行运行不同版本的 SQL Server 可让您有机会逐步将数据库从以前版本的 SQL Server 迁移到 SQL Server 2012。也可以使用此方法从 x86 版本迁移到 x64 版本的 SQL Server。

### 分离数据库

分离数据库会将其从原始 SQL Server 实例中删除，但保留数据库和事务日志文件完整。仅在以下情况下才能分离数据库：

- 数据库未复制和发布。如果要分离已复制的数据库，必须在尝试分离数据库之前取消发布该数据库。有关复制的更多信息，请参阅第 7 章“镜像和复制”。
- 数据库未镜像。如果要分离的数据库正在镜像，必须终止镜像会话。有关镜像数据库的更多信息，请参阅第 7 章。
- 数据库不能有快照。在分离数据库之前，必须删除所有现有的数据库快照。
- 不能分离系统数据库。

仅当所有数据文件都可用时，才可以附加数据库。在将数据库附加到新实例时，可以为文件指定备用位置。不能将在较新版本的 SQL Server 上创建的数据库附加到较早版本。例如，不能从 SQL Server 2012 实例分离数据库，然后将其附加到 SQL Server 2005 实例。

若要使用 SQL Server Management Studio 分离数据库，请右键单击数据库，选择“任务”，然后单击“分离”。这将打开“分离数据库”对话框，如图 4-4 所示。选择是否删除连接和更新统计信息，然后单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_187_0.png)

图 4-4 分离数据库对话框

若要使用 Transact-SQL 分离数据库，请执行 sp_detach_db 存储过程。例如，要分离 Planets 数据库，请执行以下语句：

```
USE master;
GO
EXEC sp_detach_db @dbname = [SpaceElevator];
GO
```

分离数据库后，可以将数据库和日志文件复制到新位置。如果打算将数据库附加到同一服务器上的备用实例，可以保留文件在其原始位置。

### 附加数据库

若要将数据库附加到新实例，请在 SQL Server Management Studio 中右键单击“数据库”节点，然后单击“附加”。这将打开“附加数据库”对话框，如图 4-5 所示。单击“添加”以添加数据库文件。如果日志文件不在同一路径上，可以使用省略号按钮 (...) 指定备用路径。单击“确定”以附加数据库。

![](img/59f8a99a90772f125fba7c8bc5614a94_188_0.png)

图 4-5 附加数据库对话框

可以使用带有 FOR ATTACH 选项的 CREATE DATABASE 语句附加数据库。例如，要附加 SpaceElevator 数据库（其中 mdf 和日志文件位于 C:\SpaceElevator 目录中），请执行以下语句：

```
USE master;
GO
CREATE DATABASE SpaceElevator ON (Filename = 'C:\\SpaceElevator\\SpaceElevator.mdf'),
(FILENAME = 'C:\\SpaceElevator\\SpaceElevator_log.ldf') FOR ATTACH;
GO
```

从以前版本的 SQL Server 附加数据库时，全文索引将根据 upgrade_option 数据库引擎属性被导入、重置或重新生成。SQL Server 2012 数据库引擎实例的默认设置是导入全文目录。可以通过更改“服务器属性”对话框“高级”页上的“全文升级”选项，或使用 sp_fulltext_service 存储过程来更改此设置。

将数据库附加到 SQL Server 2012 数据库引擎实例时，如果升级前数据库兼容级别为 80 或更低，则会将其设置为 90。如果升级前数据库兼容级别设置为 90 或 100，则保持其原始级别。

> **更多信息** 分离和附加数据库
> 
> 可以在 http://msdn.microsoft.com/en-us/library/ms190794(SQL.110).aspx 上了解有关分离和附加数据库的更多信息。





## 快速检查

- 如果要从 SQL Server 2012 数据库引擎实例分离数据库，应该从 Transact-SQL 语句中调用哪个存储过程？

## 快速检查答案

- 当要从 SQL Server 2012 数据库引擎实例分离数据库时，请从 Transact-SQL 语句中调用 sp_detach_db 存储过程。

## 将数据库复制到其他服务器

复制数据库时，原始实例会保留该数据库的副本，同时允许你在目标服务器上部署该实例的副本。复制数据库的优势在于，原始数据库可以保持对客户端可用。你可以将数据库复制到托管在新硬件上的实例，并针对该数据库执行测试，而不会影响现有实例上数据库的客户端。

- 可以使用三种常规方法将数据库复制到其他服务器：
  - 复制数据库向导
  - 备份和还原数据库
  - 使用生成和发布脚本向导发布数据库

### 有关将数据库复制到其他服务器的详细信息

可以在 http://msdn.microsoft.com/en-us/library/ms189624(SQL.110).aspx 上了解有关将数据库复制到其他服务器的更多信息。

## 复制数据库向导

复制数据库向导简化了将数据库从早期版本的 SQL Server 复制到 SQL Server 2012 数据库引擎实例的过程。使用复制数据库向导时，传输完成后，数据库会立即在目标实例上可用，并自动升级。SQL Server 2012 的默认配置已建立全文索引，这些索引在升级过程中将不可用。导入全文索引可能需要大量时间，但重新生成全文索引通常需要更长时间。

- 复制数据库向导可让你：
  - 选择源实例和目标实例。目标实例必须运行 SQL Server 2012。
  - 复制数据库并移动它们。选择“移动”选项会在传输成功后删除源实例上的数据库。
  - 选择目标实例上的数据库文件位置。
  - 将 SQL 登录名迁移到目标实例，如图 4-6 所示。
  - 迁移作业、用户定义的存储过程和自定义错误消息。
  - 安排复制或移动发生的时间。

![](img/59f8a99a90772f125fba7c8bc5614a94_190_0.png)

### 图 4-6 迁移对象，包括登录名

不能使用复制数据库向导将系统数据库复制到新实例。你也不能使用复制数据库向导复制正在复制的数据库或标记为“不可访问”、“加载中”、“脱机”、“正在恢复”、“可疑”或处于“紧急”模式的数据库。使用复制数据库向导时，执行复制或移动的用户必须是源实例和目标实例上 sysadmin 固定服务器角色的成员。要成功使用复制数据库向导，目标实例上必须启动 SQL Server Agent。

使用复制数据库向导时，必须指定传输方法，如图 4-7 所示。这些方法之间的区别如下：

- **分离和附加方法** 此方法更快，但源实例上的数据库将脱机。此方法适用于在实例之间移动大型数据库。执行复制操作时，数据库会重新附加到源实例。
- **SQL 管理对象方法** 此方法较慢，但允许源实例上的数据库保持联机。

![](img/59f8a99a90772f125fba7c8bc5614a94_191_0.png)

### 图 4-7 数据库复制传输方法

若要使用复制数据库向导复制数据库，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 以 sysadmin 固定服务器角色成员的用户帐户连接到源实例和目标实例。
- 2. 确保目标实例上已启动 SQL Server Agent。
- 3. 在源实例上，右键单击要复制的数据库，单击“复制任务”，然后单击“复制数据库”。这将启动复制数据库向导。单击“下一步”。
- 4. 在“源服务器”页上，指定源实例，然后单击“下一步”。
- 5. 在“选择目标服务器”页上，指定目标实例，如图 4-8 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_191_1.png)

### 图 4-8 指定目标服务器

- 6. 选择是使用分离和附加方法还是 SQL 管理对象方法。
- 7. 在“选择数据库”页上，选择要从源实例迁移到目标实例的数据库。你还可以在此页上选择执行移动操作还是复制操作。
- 8. 在“配置目标数据库”页上（如图 4-9 所示），指定目标实例上的数据库名称。你还可以指定数据库和事务日志文件的目标文件位置。

![](img/59f8a99a90772f125fba7c8bc5614a94_192_0.png)

### 图 4-9 目标数据库属性

- 9. 在“选择服务器对象”页上，可以选择要迁移的对象，包括与要迁移的数据库相关的安全主体使用的登录名。
- 10. 如果使用分离和附加方法，在“源数据库文件位置”页上，指定为源数据库文件位置配置的文件共享。
- 11. 为将创建以协助迁移的 Integration Services 包选择一个名称。
- 12. 在“计划”页上，选择是立即执行传输还是在以后的时间点执行。在此处，还必须选择一个 Integration Services 代理帐户，该帐户有权访问源实例和目标实例上的文件系统。

可以通过先在 Security 节点下创建映射到在目标实例上具有相应权限的用户的凭据来创建 Integration Services 代理帐户。第二步要求添加映射到新创建的凭据的 SSIS 包执行代理。

### 有关复制数据库向导的详细信息

可以在 http://msdn.microsoft.com/en-us/library/ms188664(SQL.110).aspx 上了解有关复制数据库向导的更多信息。

### 注意：目标实例上的防火墙配置

如果使用向导执行数据库复制时遇到问题，请在目标实例上设置防火墙，以允许 UDP 端口 137、138（用于对象方法）和 1434（用于分离和附加方法）上的入站流量。

## 使用备份和还原复制数据库

可以在 SQL Server 2012 实例上还原托管在 SQL Server 2005、SQL Server 2008、SQL Server 2008 R2 和 SQL Server 2012 上的数据库的备份。在执行此任务之前，应在目标实例上创建与源实例上使用的相同备份设备。

使用备份和还原方法的一般步骤如下：

- 1. 使用 SQL Server Management Studio 或 Transact-SQL 在源实例上备份要复制的数据库。
- 2. 将备份文件传输到目标实例。
- 3. 在目标实例上还原备份。

### 考试提示

SQL Server 2012 使用的默认路径与 SQL Server 2005、SQL Server 2008 和 SQL Server 2008 R2 不同。还原从早期版本获取的数据库备份时，请记住使用 MOVE 选项。

执行还原操作时，可能需要还原到备用位置，尤其是当目标实例没有与源实例相同的卷配置时。根据目标实例的配置，还可能需要使用不同的名称进行还原。执行还原操作时，执行还原操作的主体将成为还原数据库的所有者。备份数据库不会备份数据库的所有元数据。例如，使用备份和还原方法迁移或复制数据库时，必须从原始服务器实例迁移登录名和作业。有关备份设备、备份和还原的更多信息，请参阅第 11 章“SQL Server Agent、备份和还原”。

### 有关使用备份和还原复制数据库的详细信息

可以在 http://msdn.microsoft.com/en-us/library/ms190436(SQL.110).aspx 上了解有关使用备份和还原复制数据库的更多信息。





## 使用生成和发布脚本向导发布数据库

你可以使用生成和发布脚本向导将数据库发布到 Web 托管提供商。你也可以使用此向导生成一个脚本，以便传输数据库。

若要将数据库发布到 Web 服务，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要发布到 Web 服务的数据库，单击“任务”，然后单击“生成脚本”。这将启动生成和发布脚本向导。
- 2. 在“选择对象”页上，选择“脚本整个数据库和所有数据库对象”，然后单击“下一步”。
- 3. 在“设置脚本选项”页上（如图 4-10 所示），指定提供程序和目标数据库。

![](img/59f8a99a90772f125fba7c8bc5614a94_194_0.png)

**图 4-10** “设置脚本选项”页

- 4. 在“摘要”页上，查看选项。
- 5. 在“保存和发布脚本”页上，验证所有操作是否都已成功完成，然后单击“完成”。

## 迁移 SQL 登录名

SQL 登录名使用户能够连接到数据库引擎实例。SQL 登录名可以使用 Windows 安全帐户、SQL Server、证书或非对称密钥进行身份验证。除包含数据库的情况外，数据库用户映射到登录名。当你将数据库从一个 SQL Server 实例迁移到另一个实例时，必须确保也迁移登录名；否则，你为要迁移的数据库配置的数据库用户将变成孤立用户。孤立用户是指没有相应 SQL 登录名的数据库用户。有关 SQL 登录名和数据库用户的详细信息，请参阅第 5 章“SQL Server 登录名、角色和用户”。

除了之前介绍的复制数据库向导之外，还有两种其他方法可用于将 SQL 登录名从一个实例迁移到另一个实例。第一种方法是使用 SQL Server Management Studio 中的“生成脚本”功能在数据库中重新创建对象。使用脚本是在实例之间传输经过 Windows 身份验证的 SQL 登录名的一种简单方法。你也可以使用此方法迁移其他对象及其关联的权限。若要创建用于在新实例上重新创建 SQL 登录名的脚本，请执行以下常规步骤。

- 1. 在 SSMS 中，展开数据库引擎实例的“安全性\登录名”节点。
- 2. 右键单击要迁移的 SQL 登录名，选择“脚本登录名为”，选择“创建到”，然后选择“新建查询编辑器窗口”（如图 4-11 所示）。这样将创建一个脚本，你可以在目标实例上运行该脚本来重新创建登录名。

![](img/59f8a99a90772f125fba7c8bc5614a94_195_0.png)

**图 4-11** 脚本登录名

你可以使用此方法创建脚本来重新创建多个登录名。在对要迁移的所有登录名执行此操作后，保存脚本，然后在目标实例上运行它。

### 详细信息 管理数据库元数据

有关在执行数据库复制和迁移时管理数据库元数据的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms187580(SQL.110).aspx。

生成脚本的缺点是，尽管它可以轻松传输经过 Windows 身份验证的 SQL 登录名，但此方法会在新实例上创建经过 SQL 身份验证的 SQL 登录名。这些登录名处于禁用状态，并将分配随机密码。你不能使用此方法导出与经过 SQL 身份验证的 SQL 登录名关联的密码。如果使用此方法，则在与登录名关联的主体能够连接之前，必须重置与登录名关联的密码。

在知识库文章 KB818992 中，Microsoft 提供了一个脚本，数据库管理员可以使用该脚本从 SQL Server 2005、SQL Server 2008 和 SQL Server 2008 R2 导出 SQL 登录名。该脚本在 master 数据库中创建两个存储过程，名为 sp_hexadecimal 和 sp_help_revlogin。数据库管理员执行 sp_help_revlogin 存储过程，其输出为一个脚本。然后，数据库管理员在目标实例上执行该脚本。该脚本重新创建从源数据库引擎实例导出的登录名，并迁移与这些登录名关联的密码。如果需要迁移的数据库具有与大量经过 SQL 身份验证的登录名关联的数据库用户，请考虑使用此脚本。

### 详细信息 迁移 SQL 登录名

可在 http://support.microsoft.com/kb/918992 上找到用于在实例之间迁移登录名的脚本。

### 练习 迁移和复制数据库

### 练习 1 使用备份和还原以及复制数据库向导复制数据库

在此练习中，你将使用备份和还原方法将 AdventureWorks2012 数据库从 SQL-A 上的默认实例复制到 SQL-A 的备用实例。若要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到域控制器，并编辑 SQL-POLICY 组策略对象 (GPO)。
- 2. 在“带高级安全性的 Windows 防火墙”节点的“入站规则”节点上，创建一条新的入站规则，允许所有网络配置文件上的 UDP 端口 137、138 和 1434 的流量。
- 3. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。
- 4. 在默认 SQL-A 实例上创建名为 **Neptune** 的数据库。
- 5. 使用备份和还原方法将数据库传输到 SQL-A\ALTERNATE 实例。
- 6. 在 SQL-A\Alternate 实例上创建映射到 contoso\kim_akers 帐户的凭据。创建一个新的 SSIS 包执行代理，映射到新的 contoso\kim_akers 凭据。
- 7. 使用复制数据库向导将 AdventureWorks2012 数据库从 SQL-A 的默认实例复制到 SQL-A\ALTERNATE 实例。

### 练习 2 使用分离和附加迁移数据库

在此练习中，你将使用分离和附加方法将数据库从同一服务器上的一个实例迁移到另一个实例。若要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。
- 2. 在 SQL-A 上，创建 C:\SpaceElevator 目录。
- 3. 在 SQL Server Management Studio 中，连接到 SQL-A 上的默认实例，并创建名为 **SpaceElevator** 的数据库。将数据库文件和事务日志文件存储在 C:\SpaceElevator 目录中。
- 4. 使用 Transact-SQL 从 SQL-A 实例分离 SpaceElevator 数据库。
- 5. 在 SQL Server Management Studio 中，连接到 SQL-A\Alternate 实例。
- 6. 使用 SQL Server Management Studio 将 SpaceElevator 数据库附加到 SQL-A\Alternate 实例。

### 练习 3 迁移登录名

在此练习中，你将创建并迁移一个经过 Windows 身份验证的 SQL 登录名和一个经过 SQL 身份验证的 SQL 登录名，从一个数据库引擎实例迁移到另一个实例。若要完成此练习，请执行以下步骤：

- 1. 在域控制器上，创建名为 **Cassie_Hicks** 的新用户帐户。将密码设置为 Pa$$w0rd，并将其配置为既不过期也无需在下次登录时更改。
- 2. 在 SQL-A 的默认实例上，执行以下 Transact-SQL 语句以创建要迁移的两个 SQL 登录名。

```
CREATE LOGIN "CONTOSO\Cassie_Hicks" FROM WINDOWS;
CREATE LOGIN Ben_Andrews WITH PASSWORD = 'Pa$$w0rd';
```

- 3. 使用 SQL Server Management Studio 中的“脚本登录名为”功能将两个登录名脚本化到新查询窗口。
- 4. 在 SQL-A\ALTERNATE 实例上执行步骤 3 生成的脚本，以将两个登录名迁移到 ALTERNATE 实例。

**注意 密码复杂度**

你可能需要修改脚本为 Ben_Andrews 登录名生成的随机密码，以确保其满足密码复杂度要求。

### 课程摘要

- 如果已应用相应的服务包，且你在同一处理器体系结构内进行升级，并尝试受支持的版本升级路径，则可以从 SQL Server 2005、SQL Server 2008 和 SQL Server 2008 R2 进行升级。
- 你可以使用分离和附加方法将数据库从一个实例迁移到另一个实例。你不能分离正在镜像或复制或具有快照的数据库。
- 你可以使用复制数据库向导或通过备份然后还原数据库的方式将数据库复制到另一个实例。使用复制数据库向导的优点是，它还使你能够将数据库元数据（例如登录名）迁移到新实例。
- 你可以使用 SQL Server Management Studio 中的“生成脚本”功能迁移 SQL 登录名。

### 课程复习

回答以下问题以测试你对本课信息的掌握情况。有关这些问题的答案以及每个答案选项正确或错误的原因说明，请参阅本章末尾的“答案”部分。

- 1. 以下哪些可以升级到 SQL Server 2012 Standard 版而无需应用其他服务包？（每个正确答案均为完整解决方案。全部选出。）

  - A. 安装在带有服务包 2 的 Windows Server 2008 上的 SQL Server 2005 SP4 Standard 版
  - B. 安装在 Windows Server 2003 R2 上的 SQL Server 2008 SP2 Standard 版
  - C. 安装在 Windows Server 2008 R2 SP1 上的 SQL Server 2008 SP2 Enterprise 版
  - D. 安装在 Windows Server 2008 R2 SP1 上的 SQL Server 2008 R2 SP1 Standard 版





- 2. 可以将 SQL Server 2008 R2 Datacenter 版（x64）升级到以下哪些 SQL Server 2012 版本？（每个正确答案都提供完整解决方案。全部选择。）
  - A. SQL Server 2012 Enterprise 版（x86）
  - B. SQL Server 2012 Enterprise 版（x64）
  - C. SQL Server 2012 Business Intelligence 版（x64）
  - D. SQL Server 2012 Standard 版（x64）

- 3. 如果未使用包含的数据库，可以使用以下哪些工具将使用 Windows 身份验证的 SQL 登录名从 SQL Server 2012 的 x86 实例迁移到 SQL Server 2012 的 x64 实例？（每个正确答案都提供完整解决方案。全部选择。）
  - A. 复制数据库向导
  - B. 导入和导出向导
  - C. 备份和还原数据库
  - D. 生成脚本

- 4. 想要将数据库（包括登录名和用户定义的错误消息）从一个 SQL Server 2012 实例迁移到另一个实例。可以使用以下哪种工具来实现此目标？
  - A. 复制数据库向导
  - B. BACKUP DATABASE Transact-SQL 语句
  - C. 导入和导出向导
  - D. sp_detach_db 存储过程

- 5. 想要使用分离和附加方法将数据库迁移到另一个 SQL Server 2012 数据库引擎实例。该数据库当前已发布并复制。在从源实例分离数据库之前，必须执行以下哪些步骤？（每个正确答案都提供完整解决方案的一部分。全部选择。）
  - A. 删除数据库快照。
  - B. 取消发布数据库。
  - C. 创建格式文件。
  - D. 创建数据库快照。

### 第 2 课：导出和导入数据

有时，有必要将大量数据导入数据库或从数据库导出数据。大规模的导入和导出操作称为批量导入和导出操作。在本课中，你将了解可以用于从 SQL Server 2012 实例托管的数据库导入数据和向其导出数据的工具。

完成本课后，你将能够：

- 传输数据。
- 执行批量复制操作。
- 执行批量插入操作。

预计课程时间：60 分钟

## 复制和导出数据

SQL Server 2012 提供了多种工具，可用于执行批量复制和批量导出及导入操作。这些工具如下：

- 使用 `bcp` 命令将数据导出到文件或从文件导入数据。`bcp` 命令是一个命令行实用工具。
- 使用 `BULK INSERT` Transact-SQL 语句从存储在文件系统上的文件导入数据。可以在数据库引擎内部执行此语句。
- 使用 `OPENROWSET(BULK)` 函数从 OLE DB 数据源导入数据。
- 使用 Integration Services 导入和导出向导从 SQL Server 和 OLE DB 提供程序（例如 Microsoft Access 和 Microsoft Excel）迁移数据。
- 使用 `SELECT INTO` 语句创建新表，并根据 `SELECT` 查询的结果填充数据。

在本课的其余部分，你将详细了解每种工具。

> **详细信息：在服务器之间复制数据**
> 可以在 http://msdn.microsoft.com/en-us/library/ms190923(SQL.110).aspx 上了解有关在服务器之间复制数据的更多信息。

### 使用 SQL Server 导入和导出向导

SQL Server 导入和导出向导 (DTSWizard.exe) 是 Integration Services 的一个组件。SQL Server 导入和导出向导可让你从以下数据源迁移数据：

- SQL Server 的 .NET Framework 数据提供程序
- 平面文件源
- Microsoft Access
- Microsoft Excel
- Analysis Services 11.0 的 Microsoft OLE DB 数据提供程序
- Oracle 的 Microsoft OLE DB 数据提供程序
- SQL Server 的 Microsoft OLE DB 数据提供程序
- SQL Server Native Client 11.0

导入和导出向导通过创建 Integration Services 包来工作。Integration Services 使你能够执行超出 70-462 考试范围的复杂数据转换任务。不过，Integration Services 包的优点在于，你可以使用 SQL Server Data Tools 按照定期计划运行它，并根据需要对其进行修改。

使用 SQL Server 导入和导出向导需要以下权限：

- 从源数据库或文件读取的权限。
- 向目标数据库或文件写入数据的权限。
- 若要保存向导创建的 Integration Services 包，安全主体需要对 msdb 数据库具有 INSERT 权限。
- 如果有必要创建新数据库或表来完成向导，则需要在目标数据库实例上拥有相应的权限。

在运行 64 位操作系统的计算机上部署 Integration Services 时，Integration Services 会安装 SQL Server 导入和导出向导的 x64 版本。在某些情况下，连接到使用 32 位提供程序的数据源（例如 32 位版本的 Microsoft Access）时，这可能会导致问题。要解决此问题，请在 SQL Server 安装过程中选择安装客户端工具或 SQL Server Data Tools (SSDT) 共享功能。

若要使用 SQL Server 导入和导出向导从 SQL Server 2012 数据库引擎实例托管的数据库导出数据，请执行以下步骤：

1. 在 SQL Server Management Studio 中，右键单击要从中导出数据的数据库。选择“任务”，然后选择“导出数据”。这将启动 SQL Server 导入和导出向导。
2. 在“选择数据源”页（如图 4-12 所示）中，选择要从中导出数据的数据源。如有必要，请提供备用身份验证凭据。

![](img/59f8a99a90772f125fba7c8bc5614a94_202_0.png)

图 4-12 选择数据源页

3. 在“目标”页中，选择目标类型、服务器名称、身份验证凭据，以及（如果目标类型支持）目标数据库或新数据库。

4. 在“指定表复制或查询”页（如图 4-13 所示）中，选择是要从源数据库中的一个或多个表或视图复制数据，还是要创建自定义查询以使用向导限制要导出的源数据。可以选择源数据库中的所有表和视图。

![](img/59f8a99a90772f125fba7c8bc5614a94_202_1.png)

图 4-13 指定表复制或查询页

5. 可以选择表或视图，并单击“编辑映射”以按列为基础修改目标表的属性，如图 4-14 所示。请注意，不能使用导入和导出向导执行列转换。如果必须在导出数据时执行转换，则应创建 Integration Services 包。

![](img/59f8a99a90772f125fba7c8bc5614a94_203_0.png)

图 4-14 列映射

6. 在“保存并运行包”页中，选择是否立即运行包。还可以将向导生成的 Integration Services 包保存到 SQL Server 实例或文件系统。

> **详细信息：SQL Server 导入和导出向导**
> 可以在 http://msdn.microsoft.com/en-us/library/ms141209(SQL.110).aspx 上了解有关 SQL Server 导入和导出向导的更多信息。

### 使用 BCP 导入和导出数据

`bcp` 实用工具是一个命令行实用工具，可用于将数据从数据库批量导出到文件，或将数据从文件批量导入到数据库中的表。只有在安装了 SQL Server Native Client 功能后，才能将 `bcp` 与 XML 格式文件一起使用。若要使用 `bcp` 执行批量导出操作，使用该实用工具的安全主体必须对源表具有 SELECT 权限。使用 `bcp` 将数据导出到文件时，该实用工具要么使用指定的文件名创建新文件，要么覆盖现有文件的内容。

> **考试提示**
> bcp 实用工具可以将数据导出到文件或从文件导入数据。它不能直接将数据从一个数据库传输到另一个数据库。





SQL Server 2012 使用并行扫描来检索数据，这意味着，除非你采取预防措施，否则导出的数据将不会按照特定顺序写入数据文件。你可以通过使用 queryout 选项和 ORDER BY 子句，确保由 bcp 实用工具创建的文件中的数据按特定顺序排列。例如，要从 AdventureWorks2012 数据库导出按产品名称字母顺序排列的产品和产品编号列表到 products.txt 文件，请使用以下 bcp 命令：

```
bcp "SELECT Name, ProductNumber FROM AdventureWorks2012.Production.Product ORDER BY NAME" queryout products.txt -c -T
```

-T 选项指定受信任的连接。这意味着 bcp 使用当前登录用户的凭据。如果不指定 -T 选项，则必须使用 -U 和 -P 选项指定用户名和密码。-c 选项指定 bcp 正在与字符数据一起使用。

在导入数据之前，请确保目标表中配置的列与你打算导入的数据类型兼容。在尝试导入之前，表必须已存在。要将前一个示例中导出的数据插入名为 ExampleDatabase.dbo.TableBeta 的表中（该表配置了两个使用 nvarchar(max) 数据类型的列），请运行以下命令：

```
bcp ExampleDatabase.dbo.TableBeta in products.txt -T -c
```

你可以通过指定 -f 选项将格式文件与 bcp 实用工具一起使用。你将在本课的后面部分了解格式文件。

> **更多信息：BCP 实用工具**
> 你可以在 http://msdn.microsoft.com/en-us/library/ms162802(SQL.110).aspx 上了解有关 bcp 实用工具的更多信息。

## 使用 BULK INSERT 导入数据

使用 BULK INSERT 语句从文件将数据加载到表中。与从操作系统运行的 bcp 实用工具不同，BULK INSERT 语句在数据库引擎内部运行。使用 BULK INSERT 语句时，请指定要将数据插入到的表以及要从中导入数据的文件位置。与 bcp 实用工具的情况一样，你必须确保要将数据导入到的表已存在，并且具有与你要导入的数据类型兼容的列类型。例如，在 ExampleDatabase 数据库的 dbo 架构中创建名为 TableAlpha 的表，该表包含两个 nvarchar(max) 数据类型的列。要使用 BULK INSERT 语句导入前一个示例中导出的 products.txt 文件中的数据（该文件托管在 \\SQL-A\DATA 共享上），请执行以下语句：

```
BULK INSERT ExampleDatabase.dbo.TableAlpha FROM '\\SQL-A\DATA\products.txt';
GO
```

> **更多信息：BULK INSERT**
>
> 你可以在 http://msdn.microsoft.com/en-us/library/ms188365(SQL.110).aspx 上了解有关 BULK INSERT 语句的更多信息。

## 使用 OPENROWSET(BULK) 导入数据

OPENROWSET(BULK) 使你能够连接到 OLE DB 数据源以检索数据。当将 INSERT 语句与 SELECT...FROM 子句一起使用时，请使用 OPENROWSET(BULK...)。你将连接到数据源的完整详细信息作为参数提供给 OPENROWSET 函数。此函数提供了访问链接服务器上表的替代方法，并且在需要从远程源执行一次性数据导入时非常合适。你在查询的 FROM 子句中引用 OPENROWSET(BULK)，方式与引用表名相同；例如：SELECT * FROM OPENROWSET(BULK...)。

> **更多信息：BULK INSERT 和 OPENROWSET(BULK)**
>
> 你可以在 http://msdn.microsoft.com/en-us/library/ms175915(SQL.110).aspx 上了解有关 BULK INSERT 和 OPENROWSET(BULK) 语句的更多信息。

## 使用格式文件

格式文件将数据文件字段映射到表的列。当从使用固定宽度或字符终止字段的文件导入数据时，你将使用 bcp、BULK INSERT 或 OPENROWSET(BULK...) 配合格式文件。SQL Server 2012 支持两种格式文件类型。SQL Server 的早期版本支持非 XML 格式文件，Microsoft 建议你为新格式文件使用 XML 语法。

你使用 bcp 实用工具创建格式文件。不要指定数据文件路径，而是使用 nul。你使用 -x 选项指定正在使用 XML 格式。你使用 -t 选项指定字段终止符。在以下示例中，正在为 AdventureWorks2012.HumanResources.Employee 表创建格式文件，其中字段终止符将是逗号 (,) 字符。

```
bcp AdventureWorks2012.HumanResources.Employee format nul -c -x -f Employee-c.xml -t, -T
```

> **更多信息：格式文件**
>
> 你可以在 http://msdn.microsoft.com/en-us/library/ms178129(SQL.110).aspx 上了解有关为批量导入操作使用格式文件的更多信息。

## 快速检查

- 如果要通过 OLE DB 提供程序从远程数据文件将数据导入表，将使用哪个语句或函数？

## 快速检查答案

- 你可以使用 OPENROWSET(BULK) 函数通过 OLE DB 提供程序连接到远程数据源，从而将数据导入表中。

## 为批量操作准备数据

准备批量导入操作时，请记住以下事项：

- 批量导入操作所针对的表中的列必须与数据文件中的字段兼容。

- 如果要从具有固定长度或固定宽度字段的数据文件执行批量导入，则必须使用格式文件。

- 虽然不受支持，但逗号分隔值 (CSV) 文件可以用作批量导入的数据文件。如果数据字段中的值没有用引号括起来，且数据字段从不包含字段终止符字符（通常是逗号），则可以使用 CSV 文件。

- 执行批量导入操作的用户需要对表具有 SELECT 和 INSERT 权限。

- 如果用户必须能够禁用约束或使用涉及数据定义语言 (DDL) 操作的其他选项，则他或她需要对目标表具有 ALTER TABLE 权限。

- 执行批量操作的用户需要对文件系统上的文件具有读取访问权限，并对文件具有 ADMINISTER BULK OPERATIONS 权限。

- 不能对分区视图执行批量导入操作。

## 更多信息：为批量操作准备数据

你可以在 http://msdn.microsoft.com/en-us/library/ms188609(SQL.110).aspx 上了解有关为批量导入和导出操作准备数据的更多信息。

你可以通过采用以下一般步骤，使用 bcp 实用工具、BULK INSERT 语句或 OPENROWSET (BULK...) 函数来提高批量导入操作的速度：

- 如果数据库使用完整恢复模型，请更改日志记录模型。如果在配置为使用完整恢复模型的数据库上执行批量插入操作，则所有行插入操作都会完整地写入事务日志。在执行批量插入操作之前，请将数据库切换到使用批量日志恢复模型并执行批量导入操作。批量导入操作完成后，将数据库返回到完整恢复模型。

- 你可以并行执行批量导入操作。bcp 实用工具、BULK INSERT 语句和 OPENROWSET (BULK...) 函数均支持数据的并行导入。如果目标表没有索引，请在执行批量导入操作时指定 TABLOCK 选项。如果未指定 TABLOCK 操作，则数据库引擎不使用批量优化，并且在获取单个行或页上的锁时可能会出现阻塞问题。

- 禁用触发器和约束可以提高批量导入操作的性能。

- 如果目标表具有聚集索引，则可以通过使用与表中相同的顺序从数据文件导入数据来提高批量导入操作性能。

> 更多信息：提高批量导入性能
>
> 你可以在 http://msdn.microsoft.com/en-us/library/ms190421(SQL.110).aspx 上了解有关提高批量导入操作性能的更多信息。

## SELECT INTO

INTO 子句与 SELECT 语句一起使用时，使你能够使用 select 语句的结果创建新表。新创建的表中的列使用与 select 查询输出的列相同的名称、数据类型、可空性和值。假设你拥有相应权限，则可以使用带有 INTO 子句的 SELECT 语句在同一实例上托管的另一个数据库中创建新表。安全主体必须已被分配 CREATE TABLE 权限才能使用带有 INTO 子句的 SELECT 语句。

例如，要在同一实例上创建 AdventureWorks2012 数据库的 HumanResources.Department 表的副本，并将其命名为 ExampleDatabase 数据库 dbo 架构中的 HumanResources.DepartmentCopy，请发出以下查询：

```
SELECT * INTO ExampleDatabase.dbo.HumanResourcesDepartmentCopy FROM AdventureWorks2012.HumanResources.Department;
```

虽然不可能使用带有 INTO 子句的 SELECT 语句在远程服务器上创建新表，但如果存在到远程数据源的现有链接，则可以在 SELECT 语句中包含远程数据源。在指定远程数据源时，还可以在 SELECT 查询的 FROM 子句中使用 OPENQUERY 或 OPENDATASOURCE 函数。

源表上存在的任何索引、触发器和约束都不会转移到新表。你必须在 SELECT...INTO 查询执行后创建索引、触发器和约束。





新建表中的列将继承查询输出列的 IDENTITY 属性，但在以下情况下除外：

- SELECT 语句使用联接、GROUP BY 子句或聚合函数。
- 使用 UNION 子句联接多个 SELECT 语句。
- 标识列来自远程数据源、是表达式的一部分，或被多次使用。

不能将 INTO 子句与 SELECT 语句结合使用来创建分区表。如果要创建分区表，则需要先创建分区表，然后使用 INSERT INTO...SELECT FROM 语句将行插入到表中。

更多信息 SELECT INTO
可以在 http://msdn.microsoft.com/en-us/library/ms188029(SQL.110).aspx 上了解有关将 SELECT 语句与 INTO 子句结合使用的更多信息。

## 实践 批量导出和导入数据

在此实践中，你将使用多个 SQL Server 2012 工具来传输数据、执行批量导出和执行批量导入。

### 练习 1 从 AdventureWorks 导出数据

在此练习中，使用 SQL Server 导入和导出向导将数据传输到另一个实例。你还将使用 SELECT...INTO 语句创建表内容的副本。要完成此练习，请执行以下步骤：

- 1. 在 SQL-CORE 默认实例上创建名为 AdventureExport 的新数据库。
- 2. 使用 SQL Server 导入和导出向导将托管在 SQL-A 默认实例上的 AdventureWorks2012 数据库的所有表和视图中的数据导出到 SQL-CORE 上的 AdventureExport 数据库。
- 3. 使用 SELECT...INTO 语句在 AdventureExport 数据库的 dbo 架构中创建 AdventureWorks2012 HumanResources.Employee 表的副本。

### 练习 2 使用 bcp 传输数据

在此练习中，你将使用 bcp 从一个数据库中的一个表导出数据，然后使用它将数据插入到另一个数据库中的表。要完成此练习，请执行以下步骤：

- 1. 在 SQL-A 的默认实例上，创建名为 AdventureContacts 的数据库。
- 2. 在 AdventureContacts 数据库中创建名为 TableAlpha 和 TableBeta 的两个表。两个表都应包含名为 FirstName 和 LastName 的两个列，并应使用 nvarchar(max) 数据类型。
- 3. 在服务器 SQL-A 上创建 C:\Data 目录。
- 4. 共享此目录。
- 5. 使用 bcp 实用工具将托管在 SQL-A 默认实例上的 AdventureWorks2012 数据库中 Person.Contact 表的数据导出到 C:\Data 目录中名为 contacts.txt 的文件。导出的数据应包含人的名和姓，并应按姓氏然后按名字排序。
- 6. 使用 BULK INSERT 语句将 \\SQL-A\data\contacts.txt 文件中的数据导入到 AdventureContacts 数据库中的 TableAlpha 表。
- 7. 使用 bcp 实用工具将 c:\data\contacts.txt 文件中的数据批量插入到 AdventureContacts 数据库中的 TableBeta 表。

## 课程摘要

- bcp 实用工具是一个命令行实用工具，可用于从数据库导出数据或将数据批量导入到预先存在的表中。
- BULK INSERT Transact-SQL 语句使你能够将数据从文件导入到预先存在的表中。
- 可以使用 OPENROWSET(BULK) 函数从 OLE DB 数据源导入数据。
- 可以使用 Integration Services 导入和导出向导将数据迁移到 OLE DB 提供程序或从 OLE DB 提供程序迁移数据。向导使你能够将导入或导出任务保存为 Integration Services 包，以后可以按计划执行。
- SELECT INTO 语句使你能够根据 SELECT 查询的结果在当前实例上托管的数据库中创建新表。
- 当从使用固定长度或固定宽度字段的文件执行批量导入时，将使用格式文件。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

- 1. 必须根据数据库表创建 XML 格式文件，以便在其他实例上批量导入数据时稍后使用。应使用以下哪个工具来实现此目标？
  - A. bcp 实用工具
  - B. 导入和导出向导
  - C. BULK INSERT 语句
  - D. OPENROWSET 函数

- 2. 可以使用以下哪个工具创建 Integration Services 包，以便重复特定的数据导入或导出操作？
  - A. OPENROWSET 函数
  - B. BULK INSERT 语句
  - C. 导入和导出向导
  - D. bcp 实用工具

- 3. 必须将 Hovercraft 数据库中表的完整内容复制到 Watercraft 数据库中的新表。目标表当前不存在于 Watercraft 数据库中。Watercraft 和 Hovercraft 数据库托管在同一 SQL Server 2012 实例上。可以使用以下哪些工具实现此目标？（每个正确答案都提供完整解决方案。全部选出。）
  - A. bcp 实用工具
  - B. SELECT...INTO Transact-SQL 语句。
  - C. 导入和导出向导
  - D. 复制数据库向导

- 4. 必须连接到远程 OLE DB 数据源并将大量数据导入到本地数据库中托管的表。可以使用以下哪些工具实现此目标？（每个正确答案都提供完整解决方案。全部选出。）
  - A. 导入和导出向导
  - B. 复制数据库向导
  - C. bcp 实用工具
  - D. OPENROWSET(BULK) 函数

- 5. 有一个包含 20,000 条客户记录的表。可以使用以下哪些工具将这些记录导出到文件？（每个正确答案都提供完整解决方案。全部选出。）
  - A. bcp 实用工具
  - B. BULK INSERT Transact-SQL 语句
  - C. 导入和导出向导
  - D. 复制数据库向导

## 案例场景

在以下案例场景中，应用你所学的关于规划服务器安装和升级的知识。可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：Contoso 的整合

Contoso 拥有 20 台运行 SQL Server 2005 和 SQL Server 2008 混合版本的数据库服务器。所有现有数据库服务器都运行 SQL Server 的 x86 版本。Contoso 最近在其私有云中部署了 20 台运行 SQL Server 2012 Enterprise 版 x64 版本的虚拟机。你希望首先将 10 个实例中的数据库部署到用于开发工作的私有云中托管的实例。在项目开发阶段，这些数据库也应保持托管在其原始父实例上。每个数据库实例都有 10 到 100 个 SQL 登录名，且全部使用 Windows 身份验证。

记住这些信息，回答以下问题：

- 1. 在项目开发阶段，应采取哪些步骤来迁移数据库？

- 2. 描述将 SQL 登录名从原始实例迁移到新实例的步骤。

- 3. 在将数据库部署到私有云环境之前迁移数据库时，哪些因素会影响你是执行备份和还原方法还是执行分离和附加方法？

### 案例场景 2：Tailspin Toys 批量数据

Tailspin Toys 在传统硬件上部署了多个 SQL Server 2012 实例。有必要定期从数据库导出大量数据。数据是特定表的完整内容，且必须写入 Excel 格式。此外，还需要偶尔从特制文件中将大量客户数据导入到某个数据库中。

记住这些信息，回答以下问题：

- 1. 你有一个包含客户姓名、电话号码和地址的文件。将使用哪个命令行实用工具将此数据导入到数据库实例上的表中？

- 2. 每周都必须从数据库执行批量数据导出。可以采取哪些步骤来自动化此过程？

- 3. 必须将多个大表的内容复制到同一实例上不同数据库中的新表。可以使用哪种方法实现此目标？





## 建议做法

为了帮助你成功掌握本章所呈现的考试目标，请完成以下任务。

### 实施迁移策略

在完成以下练习中的每个任务之前，列出你将采取的步骤来完成该任务。完成任务后，评估你预测必要步骤的准确性。

- **练习 1** 在 SQL-A 的默认实例上，创建名为 **Neptune** 的数据库。使用备份和还原方法将此数据库复制到 SQL-B 的默认实例。

- **练习 2** 在 SQL-A 的默认实例上，创建三个 SQL 身份验证登录名。使用知识库文章 KB918992 中发布的脚本，将这些登录名从 SQL-A 的默认实例迁移到 SQL-B 的默认实例。

### 导入和导出数据

在完成以下练习中的每个任务之前，列出你将采取的步骤来完成该任务。完成任务后，评估你预测必要步骤的准确性。

- **练习 1** 使用 bcp 实用工具将 AdventureWorks2012 数据库中 Production.Document 表的内容导出到名为 proddocs.txt 的文件。确保文件中的数据按文档标题排序。

- **练习 2** 使用 SQL Server 导入和导出向导将 Person.Address 表导出到 SQL-CORE 默认实例上的新创建数据库中。

## 答案

本节包含本章课程复习问题的答案和案例场景的解决方案。

### 课程 1

- 1. 正确答案：A 和 D
  - A. 正确：如果宿主操作系统运行的是带有 Service Pack 2 的 Windows Server 2008，则可以将 SQL Server 2005 SP4 升级到 SQL Server 2012。
  - B. 错误：无法在运行 Windows Server 2003 R2 操作系统的计算机上安装 SQL Server 2012。
  - C. 错误：无法将带有 Service Pack 2 的 SQL Server 2008 Enterprise 版升级到 SQL Server 2012 Standard 版。可以将其升级到 Enterprise 或 Business Intelligence 版。
  - D. 正确：可以在运行 Windows Server 2008 R2 SP1 的宿主上将 SQL Server 2008 R2 SP1 Standard 版升级到 SQL Server 2012 Standard 版。

- 2. 正确答案：B 和 C
  - A. 错误：无法将 SQL Server 2008 R2 的 x64 版升级到 SQL Server 2012 的 x86 版。
  - B. 正确：如果它们共享相同的处理器体系结构，则可以将 SQL Server 2008 R2 Datacenter 版升级到 SQL Server 2012 Enterprise 版。
  - C. 正确：如果它们共享相同的处理器体系结构，则可以将 SQL Server 2008 R2 Datacenter 版升级到 SQL Server 2012 Business Intelligence 版。
  - D. 错误：无法将 SQL Server 2008 R2 Datacenter 版升级到 SQL Server 2012 Standard 版。

- 3. 正确答案：A 和 D
  - A. 正确：可以使用复制数据库向导将 SQL 登录名从 SQL Server 2012 的 x86 实例迁移到 SQL Server 2012 的 x64 实例；但是，这也会复制整个数据库，而不仅仅是登录名。
  - B. 错误：无法使用导入和导出向导将登录名从一个 SQL Server 实例复制到另一个实例。
  - C. 错误：备份和还原数据库不会复制登录数据，因为这些数据存储在数据库外部。包含的数据库是此规则的例外。
  - D. 正确：可以使用“生成脚本”选项创建脚本，使你能够在另一个实例上重新创建 Windows 身份验证的 SQL 登录名。

- 4. 正确答案：A
  - A. 正确：可以使用复制数据库向导将数据库（包括登录名和用户定义的错误消息）从一个 SQL Server 2012 实例迁移到另一个实例。
  - B. 错误：可以使用此语句备份数据库，但它不会备份登录名和用户定义的错误消息，因为这些数据存储在数据库外部。
  - C. 错误：无法使用导入和导出向导迁移包括登录名和用户定义的错误消息的数据库。
  - D. 错误：使用 sp_detach_db 存储过程分离数据库。无法使用此存储过程迁移登录名和用户定义的错误消息。

- 5. 正确答案：A 和 B
  - A. 正确：在分离数据库之前，必须删除任何数据库快照。
  - B. 正确：在分离数据库之前，必须从复制中取消发布数据库。
  - C. 错误：格式文件用于执行数据的批量导入。在分离数据库之前，不需要创建格式文件。
  - D. 错误：在分离数据库之前，必须删除数据库快照，而不是创建其他快照。

### 课程 2

- 1. 正确答案：A
  - A. 正确：使用 bcp 实用工具创建 XML 格式文件。在导入使用固定宽度字段的文件时，会使用这些文件。
  - B. 错误：无法使用导入和导出向导创建 XML 格式文件。使用 bcp 实用工具创建此类文件。
  - C. 错误：无法使用 BULK INSERT 语句创建 XML 格式文件。使用 bcp 实用工具创建此类文件。
  - D. 错误：无法使用 OPENROWSET 函数创建 XML 格式文件。使用 bcp 实用工具创建此类文件。

- 2. 正确答案：C
  - A. 错误：无法使用 OPENROWSET 函数将导出或导入配置保存为集成服务包以供以后使用。
  - B. 错误：无法使用 BULK INSERT 语句将导出或导入配置保存为集成服务包以供以后使用。
  - C. 正确：使用导入和导出向导导入或导出数据时，可以将导入或导出配置保存为以后可使用的集成服务包。
  - D. 错误：无法使用 bcp 实用工具将导出或导入配置保存为集成服务包以供以后使用。

- 3. 正确答案：B 和 C
  - A. 错误：虽然 bcp 实用工具可以导出整个表的内容，然后将数据插入到另一个表中，但目标表必须已经存在。
  - B. 正确：可以使用 SELECT...INTO Transact-SQL 语句将一个表的内容复制到同一实例上另一个数据库中的另一个表，并在过程中自动创建目标表。
  - C. 正确：可以使用导入和导出向导将一个表的内容复制到同一实例上另一个数据库中的另一个表，并在过程中自动创建目标表。
  - D. 错误：虽然可以使用复制数据库向导复制整个数据库，但无法使用此向导复制单个表。

- 4. 正确答案：A 和 D
  - A. 正确：当需要导入大量数据时，可以使用导入和导出向导连接到远程 OLE DB 数据源。
  - B. 错误：虽然可以使用复制数据库向导复制整个 SQL Server 数据库，但不使用此工具从 OLE DB 数据源导入数据。
  - C. 错误：只能使用 bcp 实用工具从本地 SQL Server 实例导入和导出数据。
  - D. 正确：可以将 OPENROWSET(BULK) 函数作为导入来自远程 OLE DB 数据源的大量数据的语句的一部分来使用。

- 5. 正确答案：A 和 C
  - A. 正确：可以使用 bcp 实用工具从表向文件执行数据的批量导出。
  - B. 错误：只能使用 BULK INSERT Transact-SQL 语句从文件导入数据。无法使用此语句将数据导出到文件。
  - C. 正确：可以使用导入和导出向导将表中托管的所有数据导出到文件。
  - D. 错误：可以使用复制数据库向导将数据库从一个实例复制到另一个实例。无法使用此向导将数据从表导出到文件。

### 案例场景 1

- 1. 应将数据库从生产主机复制到开发私有云中的虚拟机。可以使用备份和还原方法复制数据库，或使用复制数据库向导结合对象模型来



执行复制。关键是您的策略应确保生产服务器上的数据库保持在线。

- 2. 您应使用“以脚本方式登录”方法迁移 SQL 登录名，因为问题说明中指出所有登录名均使用 Windows 身份验证。您也可以考虑使用知识库文章 KB918992 附带的脚本，该脚本可让您自动迁移 SQL Server 身份验证和 Windows 身份验证的 SQL 登录名，但在这种情况下，由于您无需担心迁移密码，因此“以脚本方式登录”方法可能更简单。您也可以使用“复制数据库向导”迁移登录名。

- 3. 分离操作会将数据库从当前实例脱机。虽然您可以复制文件，然后在原始实例和目标实例上重新附加，但使用备份和还原方法复制数据库可确保数据库在迁移期间保持在原始主机上在线。

## 案例场景 2

- 1. 您使用 bcp 实用工具从命令行将数据导入数据库。

- 2. 使用 SQL Server 导入和导出向导创建 Integration Services 包。计划包定期执行。

- 3. 您可以使用 SELECT...INTO 语句将现有表的内容快速复制到新表中，前提是新表与同一实例上托管的不同数据库相关联。

## SQL Server 登录名、角色和用户

## 本章考试目标：

- 管理登录名和服务器角色。
- 管理用户和数据库角色。

了解如何向安全主体分配适当权限对数据库管理员至关重要。许多人发现理解 SQL 登录名、用户和角色之间的区别很困难。这是因为许多人来自服务器管理背景，在该背景下，登录名和用户这两个术语被混用。在本章中，您将了解登录名和用户之间的区别以及数据库角色和服务器角色之间的区别。您还将了解包含的用户（这是 SQL Server 2012 中的新功能）以及为何可能想要实现此新功能。

## 本章课程：

- 课程 1：管理登录名和服务器角色 194
- 课程 2：管理用户和数据库角色 209

## 开始之前

要完成本章中的练习，请确保您已：

- 已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 已完成第 1 章“规划和安装 SQL Server 2012”至第 4 章“迁移、导入和导出”末尾课程练习中概述的设置任务。

本章不需要其他配置。

### 课程 1：管理登录名和服务器角色

本课程涵盖在实例级别管理安全主体。此级别的安全主体允许访问实例，并充当允许访问实例上托管的数据库的安全主体的网关。在本课程中，您将了解可用于支持 SQL Server 登录的不同身份验证类型、如何使用固定服务器角色以及如何创建用户定义的服务器角色（这是 SQL Server 2012 中的新功能）。

- 完成本课程后，您将能够：
- 创建 SQL Server 身份验证的 SQL Server 登录名。
- 管理 Windows 身份验证的 SQL Server 登录名。
- 创建由证书和非对称密钥身份验证的 SQL 登录名。
- 管理固定服务器角色。
- 创建用户定义的服务器角色。
- 授予和拒绝访问数据库引擎实例。
- 预计课程时间：60 分钟

## SQL 登录名

登录名是用于对实例连接进行身份验证的凭据。除配置为支持包含的数据库的实例外，数据库用户必须映射到现有的 SQL Server 登录名。您可以根据使用的身份验证方法类型来区分 SQL Server 登录名。SQL Server 2012 支持以下登录名类型：

- Windows 身份验证登录名
- SQL Server 身份验证登录名
- 证书
- 非对称密钥

安全主体必须拥有 ALTER ANY LOGIN 权限才能创建 SQL 登录名。

> **考试提示**
> 记住登录名和用户之间的区别很重要。

## Windows 身份验证的 SQL Server 登录名

Windows 身份验证的 SQL Server 登录名是由操作系统处理身份验证的实例登录名。您可以将 Windows 身份验证的 SQL Server 登录名映射到本地用户帐户、本地安全组、域用户帐户或域安全组。您使用的身份验证类型取决于组织的需求。使用基于本地计算机或域的组来控制访问可以减少所需的 SQL 登录名数量，但需要授予数据库管理员管理这些组成员资格的能力。密码复杂性和过期策略由本地安全策略或基于域的组策略设置决定。

要使用 SQL Server Management Studio 创建 Windows 身份验证的 SQL Server 登录名，请执行以下步骤：

- 1. 打开 SQL Server Management Studio 并连接到要在其上创建 Windows 身份验证的 SQL Server 登录名的数据库引擎实例。

- 2. 右键单击“安全”节点，单击“新建”，然后单击“登录名”。这将打开“登录名 - 新建”对话框。确保选择了“Windows 身份验证”，然后单击“搜索”。

- 3. “选择用户或组”对话框默认指向本地主机服务器的安全帐户数据库。如果要使用组帐户，必须单击“对象类型”按钮并选择“组”对象，如图 5-1 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_220_0.png)

图 5-1 选择对象类型

- 4. 如果要使用主机计算机本地帐户数据库中的安全主体，请输入用户名或组名，然后单击“确定”。如果要创建使用域安全主体的 Windows 身份验证的 SQL Server 登录名，请单击“位置”，然后选择托管安全主体的域。单击“确定”，输入用户名或组名，然后单击“确定”。

- 5. 在“登录名 - 新建”页上，验证是否选择了相应的安全主体，如图 5-2 所示，然后单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_221_0.png)

## 图 5-2 新域组 SQL 登录名

要创建 Windows 身份验证的 SQL Server 登录名，请使用带有 FROM WINDOWS 选项的 CREATE LOGIN Transact-SQL 语句。例如，要在服务器 SQL-A 上使用本地帐户 Local_One 创建 SQL Server 登录名，请使用 Transact-SQL 语句：

```
CREATE LOGIN "SQL-A\Local_One" FROM WINDOWS;
```

要在服务器 SQL-A 上使用本地安全组 Group_One 创建 SQL Server 登录名，请使用 Transact-SQL 语句：

```
CREATE LOGIN "SQL-A\Group_One" FROM WINDOWS;
```

要使用域 Contoso 中的域帐户 Account_Two 创建 SQL Server 登录名，请使用 Transact-SQL 语句：

```
CREATE LOGIN "CONTOSO\Account_Two" FROM WINDOWS;
```

要使用域 Contoso 中的域安全组 Group_Two 创建 SQL Server 登录名，请使用 Transact-SQL 语句：

```
CREATE LOGIN "CONTOSO\Group_Two" FROM WINDOWS;
```

更多信息：创建登录名
要了解有关创建登录名的详细信息，请参阅以下页面：http://msdn.microsoft.com/en-us/library/aa337562(SQL.110).aspx。

## SQL Server 身份验证的登录名

SQL Server 身份验证的登录名由数据库引擎实例进行身份验证，而不是通过主机操作系统或域控制器。SQL Server 身份验证的登录名密码存储在 master 数据库中。如果 SQL Server 身份验证选项按钮被禁用，则必须配置实例以支持混合模式身份验证。

要使用 SQL Server Management Studio 创建 SQL Server 身份验证的登录名，请执行以下步骤：

- 1. 打开 SQL Server Management Studio，右键单击“安全”节点，单击“新建”，然后单击“登录名”。

- 2. 在“登录名 - 新建”对话框中，输入登录名，确保选择了“SQL Server 身份验证”，然后输入并确认 SQL Server 身份验证登录名的密码。

- 3. 选择是否强制实施密码策略和密码过期，以及用户是否必须在下次登录时更改密码，如图 5-3 所示。单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_222_0.png)

图 5-3 新 SQL Server 身份验证的登录名

您可以使用 CREATE LOGIN 语句和 WITH PASSWORD 选项创建新的 SQL Server 身份验证登录名。例如，要创建名为 sql_user_a、密码为 Pa$$w0rd 的 SQL Server 身份验证登录名，请执行以下语句：

```
CREATE LOGIN sql_user_a WITH PASSWORD = 'Pa$$w0rd';
```



你可以使用 CREATE LOGIN 语句的以下选项创建 SQL Server 身份验证登录名，以使用应用于主机操作系统的密码过期和复杂性策略：

- CHECK_EXPIRATION 使你能够配置 SQL Server 身份验证登录名，以便应用于主机操作系统的密码过期策略应用于该登录名。此选项可设置为 ON 或 OFF，默认值为 OFF。

- CHECK_POLICY 使你能够配置 SQL Server 身份验证登录名，以便应用于主机操作系统的密码复杂性策略应用于该登录名。密码复杂性策略包括最小和最大密码长度，以及密码是否必须包含大写、小写、数字和符号字符的组合。此选项可设置为 ON 或 OFF，默认值为 ON。

更多信息 CREATE LOGIN 有关 CREATE LOGIN Transact-SQL 语句的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms189751(SQL.110).aspx。

## 快速检查

- 使用 Windows 身份验证的 SQL Server 登录名可以使用哪些安全主体？

## 快速检查答案

- 可以使用本地用户帐户、本地安全组、域用户帐户或域安全组作为基于 Windows 身份验证的 SQL Server 登录名的基础。

## 证书身份验证

如果存在数据库主密钥，可以使用 CREATE CERTIFICATE 语句创建要与登录名关联的证书。例如，要创建要与你希望与 丹·培根 的 SQL Server 登录名一起使用的登录名关联且在 2018 年 1 月 1 日到期的证书，请发出以下 Transact-SQL 语句：

```
CREATE CERTIFICATE Dan_Bacon
WITH SUBJECT = 'Dan Bacon certificate in master database',
EXPIRY_DATE = '01/01/2018';
```

证书存在后，可以使用 CREATE LOGIN 语句基于证书创建登录名。例如，要使用前面示例中创建的 Dan_Bacon 证书为 Dan_Bacon 创建登录名，请发出以下 Transact-SQL 语句：

```
CREATE LOGIN Dan_Bacon FROM CERTIFICATE Dan_Bacon;
```

## 非对称密钥身份验证

你还可以使用非对称密钥对 SQL 登录名进行身份验证。与证书不同，非对称密钥同时包含公钥和私钥。如果没有数据库主密钥，则在创建非对称密钥时必须提供密码。你使用 CREATE ASYMMETRIC KEY Transact-SQL 语句创建非对称密钥。例如，要在具有现有主密钥的数据库上使用 RSA 2048 算法创建名为 sql_user_e 的非对称密钥，请发出以下 Transact-SQL 语句：

```
CREATE ASYMMETRIC KEY sql_user_e WITH ALGORITHM = RSA_2048;
```

你可以使用带有 ASYMMETRIC KEY 选项的 CREATE LOGIN 语句创建使用非对称密钥的登录名。例如，要创建使用前面示例中创建的非对称密钥的 SQL Server 登录名，请执行以下语句：

```
CREATE LOGIN sql_user_e FROM ASYMMETRIC KEY sql_user_e;
```

更多信息 CREATE ASYMMETRIC KEY 有关创建非对称密钥的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms174430.aspx。

## 修改现有登录名

可以使用 SQL Server Management Studio 编辑登录名的属性来修改现有登录名。你也可以使用 ALTER LOGIN Transact-SQL 语句修改现有登录名。可以使用 DISABLE 关键字禁用登录名，或使用 ENABLE 关键字启用已禁用的登录名。例如，要禁用 sql_user_a 登录名，请使用此语句：

```
ALTER LOGIN sql_user_a DISABLE;
```

如果登录名使用 SQL Server 身份验证，可以使用此语句的 MUST_CHANGE 或 UNLOCK 选项来配置登录名，以便在下次登录时必须更改密码或解锁已锁定的登录名。

更多信息 ALTER LOGIN 有关 ALTER LOGIN 语句的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms189828(SQL.110).aspx。

## 登录相关的目录视图

可以查询多个目录视图以查看 SQL Server 登录名的属性。可以通过查看 SQL Server Management Studio 中的 Security\Logins 节点或通过查询 sys.server_principals 目录视图来生成 SQL 登录名列表。此目录视图提供有关登录名创建日期、修改日期、登录名是否已禁用以及登录名类型是 SQL_LOGIN、SERVER_ROLE、WINDOWS_LOGIN 还是 CERTIFICATE_MAPPED_LOGIN 的信息。

更多信息 SYS.SERVER_PRINCIPALS 有关 sys.server_principals 目录视图的详细信息，请参阅以下页面：http://msdn.microsoft.com/en-us/library/ms188786(SQL.110).aspx。

可以通过查询 sys.sql_logins 目录视图来生成 SQL Server 身份验证登录名列表。此目录视图仅详细说明 SQL Server 身份验证登录名的信息。它还使你能够确定 SQL Server 身份验证登录名是否配置了密码过期和密码复杂性策略。

更多信息 SYS.SQL_LOGINS 有关 sys.sql_logins 目录视图的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms174355(SQL.110).aspx。

## 删除登录名

可以使用 SQL Server Management Studio 删除登录名，方法是右键单击登录名，然后单击 Delete。你也可以使用 DROP LOGIN Transact-SQL 语句删除登录名。在登录名与数据库实例有活动连接时，无法删除该登录名。无法删除拥有 SQL Server Agent 作业、服务器级对象或可保护对象的登录名。虽然可以删除映射到数据库用户的登录名，但这会创建孤立用户，有关详细信息，请参阅下一课。通常，禁用登录名比删除登录名更为明智，因为如果情况发生变化，重新启用映射到多个数据库用户的登录名比重新创建登录名更简单。

更多信息 DROP LOGIN 有关 DROP LOGIN Transact-SQL 语句的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms188012(SQL.110).aspx。

## 拒绝服务器访问

拒绝连接到数据库的权限可让你阻止特定 Windows 安全主体连接到数据库引擎。可以在登录名属性对话框的“状态”页上配置 Deny 权限，如图 5-4 所示。

若要使用 Transact-SQL 拒绝访问，请从 master 数据库使用 DENY CONNECT 语句。例如，要拒绝 contoso\domain_user_b 登录名访问数据库引擎实例，请使用以下 Transact-SQL 语句：

```
USE [master]
GO
DENY CONNECT SQL "contoso\domain_user_b";
GO
```

![](img/59f8a99a90772f125fba7c8bc5614a94_226_0.png)

图 5-4: 拒绝连接到数据库引擎的权限

## 服务器角色

服务器角色使你能够简化数据库实例级别的权限分配。虽然可以将权限分配给 SQL 登录名，但在除最小环境以外的所有环境中，这都可能难以管理。权限分配给服务器角色，而不是单个 SQL 登录名。要向特定 SQL 登录名授予一组权限，请将登录名添加到服务器角色。SQL Server 2012 随附九个内置服务器角色。这些内置服务器角色是固定的，除了 public 角色以外，无法修改分配给这些角色的权限。在 SQL Server 2012 中，你可以修改分配给名为用户定义服务器角色的新类型服务器角色的权限。你将在本课的后面部分了解用户定义服务器角色。

九个固定服务器级别角色如下：

- **sysadmin** 角色成员可以执行数据库引擎实例上可能的所有活动。在安装数据库引擎功能时，你指定此角色的初始成员身份。

- **serveradmin** 角色成员可以执行实例范围的配置任务。此角色的成员可以关闭实例。

- **securityadmin** 将此角色分配给必须能够管理实例级别权限的登录名。由于此角色可以配置实例级别的权限，因此此角色的成员身份允许将登录名和用户定义服务器角色上的权限提升到与分配给 sysadmin 固定服务器角色的权限等效。

- **processadmin** 角色成员可以终止在数据库引擎实例上运行的进程。

- **setupadmin** 角色成员可以将链接服务器添加到数据库引擎实例并从中删除链接服务器。

- **bulkadmin** 将此角色分配给你希望允许在实例上托管的数据库上使用 BULK INSERT 语句的登录名。

- **diskadmin** 角色成员可以管理与实例相关的文件。

- **dbcreator** 角色成员能够创建、修改、删除和还原托管在数据库引擎实例上的数据库。

- **public** 所有 SQL Server 登录名都是此角色的成员。你可以修改分配给此角色的权限，但不能修改此角色的成员身份。

你可以使用 ALTER SERVER ROLE Transact-SQL 语句修改服务器角色的成员身份。使用 ADD MEMBER 选项添加服务器主体，使用 DROP MEMBER 选项删除服务器主体。例如，要将 contoso\domain_group_b 登录名添加到 serveradmin 固定服务器角色，请执行此语句：

```
ALTER SERVER ROLE serveradmin ADD MEMBER "contoso\domain_group_b";
```

你可以使用以下命令、视图和函数了解特定服务器角色的属性：

- **sp_helpsrvrole** 提供固定服务器角色列表

- **sp_helpsrvrolemember** 提供固定服务器角色成员身份

- **sp_srvrolepermission** 提供固定服务器角色权限

- **IS_SRVROLEMEMBER** 使你能够检查 SQL Server 登录名是否是特定固定或用户定义服务器角色的成员

- **sys.server_role_members** 提供角色成员信息，显示为角色 ID 和成员 ID

> **更多信息** SERVER-LEVEL ROLES 有关服务器级别角色的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms188659(SQL.110).aspx。





## 用户定义的服务器角色

用户定义的服务器角色是 SQL Server 2012 的新功能。当使用现有服务器角色之一不符合您的特定要求时，可以使用用户定义的服务器角色创建自定义服务器角色。创建用户定义的服务器角色涉及执行以下步骤：

- 创建用户定义的服务器角色
- 向角色授予服务器级权限
- 将 SQL Server 登录名添加到角色

可以使用 SQL Server Management Studio 并执行以下步骤来创建用户定义的服务器角色：

- 1. 在 SQL Server Management Studio 中，右键单击 Security\Server Roles 节点，然后单击 New Server Role。
- 2. 在“新建服务器角色”对话框中（如图 5-5 所示），输入服务器角色名称。展开要分配给用户定义的服务器角色的可保护资源，然后选择要分配的权限。

![](img/59f8a99a90772f125fba7c8bc5614a94_228_0.png)

图 5-5 创建用户定义的服务器角色

- 3. 在“成员”页上，单击 Add。在“选择服务器登录名或角色”对话框中，单击 Browse 以浏览可以添加到用户定义的服务器角色的 SQL 登录名。

可以使用 CREATE SERVER ROLE 语句创建用户定义的服务器角色。

例如，要创建名为 Modify_Databases 的新用户定义的服务器角色，请执行此语句：

```
CREATE SERVER ROLE Modify_Databases;
```

当将 AUTHORIZATION 选项与 CREATE SERVER ROLE 语句一起使用时，您会将服务器角色的所有权授予由 AUTHORIZATION 子句指定的主体。如果不使用 AUTHORIZATION 子句，则该角色将由执行 CREATE SERVER ROLE 语句的安全主体拥有。

可以使用 GRANT 语句向用户定义的服务器角色授予权限。

例如，要向 Modify_Databases 角色授予 ALTER ANY DATABASE 权限，请执行以下 Transact-SQL 语句：

```
GRANT ALTER ANY DATABASE TO Modify_Databases;
```

可以使用 DENY 语句向用户定义的服务器角色应用 DENY 权限。可以使用 REVOKE 语句从用户定义的服务器角色中删除 GRANT 或 DENY 权限。

可以使用 ALTER SERVER ROLE 语句修改哪些登录名是服务器角色的成员。可以使用 ADD MEMBER 选项添加服务器主体，并使用 DROP MEMBER 选项删除服务器主体。

## 凭据

凭据存储有助于连接到数据库引擎实例外部资源的身份验证信息。可以将单个凭据映射到多个 SQL 登录名，但只能将单个 SQL 登录名映射到一个凭据。

可以在 SQL Server Management Studio 中通过导航到 Security 节点、右键单击 Credentials 节点并选择 New Credential 来创建凭据。在“新建凭据”对话框中（如图 5-6 所示），输入凭据名称、凭据标识和与凭据关联的密码，并选择是否将凭据与特定加密提供程序关联。

也可以使用 CREATE CREDENTIAL Transact-SQL 语句创建凭据。

例如，要创建名为 RemoteFTP、使用 FTP_Login 标识和密码 Pa$$w0rd 的凭据，请执行以下语句：

```
CREATE CREDENTIAL RemoteFTP with IDENTITY = 'FTP_Login', SECRET = 'Pa$$w0rd';
```

有关凭据的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms161950(SQL.110).aspx。

![](img/59f8a99a90772f125fba7c8bc5614a94_230_0.png)

图 5-6 新建凭据

## 实践 SQL Server 登录名和服务器角色

在此实践中，您将创建同时使用 Windows 身份验证和 SQL Server 身份验证的 SQL Server 登录名，将 SQL 登录名添加到固定服务器角色，并创建用户定义的服务器角色。

## 练习 1 创建 SQL 登录名

在此练习中，您将创建使用各种身份验证方法的不同 SQL 登录名。要完成此练习，请执行以下步骤：

- 1. 使用 SQL-A 上的计算机管理控制台创建名为 local_group_b 的本地安全组。
- 2. 使用计算机管理控制台创建名为 local_account_b 的本地用户帐户，并为该帐户分配密码 Pa$$w0rd。
- 3. 使用域控制器 (DC) 上的 Active Directory 用户和计算机控制台在 Users 容器中创建名为 domain_group_b 的全局安全组。
- 4. 使用域控制器上的 Active Directory 用户和计算机控制台在 Users 容器中创建名为 domain_user_b、密码为 Pa$$w0rd 的用户帐户。
- 5. 使用 SQL Server Management Studio 创建名为 sql_user_b 的 SQL Server 身份验证登录名。
- 6. 使用 SQL Server Management Studio 基于 local_account_b 和 domain_group_b 安全主体创建 Windows 身份验证登录名。
- 7. 使用 Transact-SQL 语句创建名为 sql_user_c 的 SQL Server 身份验证登录名。
- 8. 使用 Transact-SQL 语句基于 local_group_b 本地组和 domain_user_b 域帐户创建 Windows 身份验证登录名。

## 练习 2 服务器角色

在此练习中，您将配置和验证固定服务器角色的成员身份。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 将 sql_user_b 登录名添加到 setupadmin 固定服务器角色。
- 2. 使用 Transact-SQL 将 domain_group_b 登录名添加到 bulkadmin 固定服务器角色。
- 3. 使用适当的存储过程验证您在步骤 1 和 2 中配置的角色成员身份。

## 练习 3 用户定义的服务器角色

在此练习中，您将创建用户定义的服务器角色。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 创建名为 Login_Manager 的用户定义的服务器角色。
- 2. 向 Login_Manager 用户定义的服务器角色授予 Alter Any Login 权限。
- 3. 将 contoso\domain_group_b SQL 登录名添加到此用户定义的服务器角色。
- 4. 使用 Transact-SQL 创建名为 Database_Creator 的用户定义的服务器角色。
- 5. 使用 Transact-SQL 向 Database_Creator 用户定义的服务器角色授予 Create Any Database 权限。
- 6. 使用 Transact-SQL 将与 domain_user_b 关联的登录名添加到 Database_Creator 用户定义的服务器角色。

## 课程摘要

- SQL Server 登录名允许在实例级别进行访问。您可以创建映射到本地或基于域的用户帐户或本地或基于域的安全组的 SQL Server 登录名。您还可以创建由 SQL Server 身份验证或使用证书或非对称密钥进行身份验证的 SQL Server 登录名。
- 九个固定服务器角色与 SQL Server 2012 数据库引擎实例相关联。您不能更改其中八个角色分配的权限，但可以修改这些角色的成员身份。
- 您可以更改分配给 public 固定服务器角色的权限，但不能修改 public 固定服务器角色的成员身份。
- 用户定义的服务器角色是 SQL Server 2012 中的新功能。您可以向用户定义的服务器角色分配自定义权限。
- 您可以基于 SQL Server 登录名授予或拒绝访问。

## 课程复习

回答以下问题以测试您对本课信息的了解。您可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

- 1. 安全主体必须在实例级别拥有以下哪项权限才能创建 SQL 登录名？
  - A. ALTER ANY LOGIN
  - B. ALTER ANY CREDENTIAL
  - C. ALTER ANY ENDPOINT
  - D. ALTER SETTINGS

- 2. 您正在管理安装在名为 SQL-SYD 的服务器上的 SQL Server 2012 实例。您想要创建一个映射到 CONTOSO 域中 Research 安全组的 SQL Server 登录名。以下哪项语句可用于实现此目标？
  - A. CREATE LOGIN [Research] WITH PASSWORD = 'Pa$$w0rd'
  - B. CREATE USER [Research] WITH PASSWORD = 'Pa$$word'
  - C. CREATE LOGIN "CONTOSO\Research" FROM WINDOWS
  - D. CREATE USER "CONTOSO\Research"

- 3. 您想要在服务器 SQL-A 上创建名为 Development 的实例级安全主体。此安全主体应使用密码 Pa$$w0rd 并由 SQL Server 2012 实例进行身份验证。以下哪项 Transact-SQL 语句可用于实现此目标？
  - A. CREATE LOGIN "SQL-A\Development" FROM WINDOWS
  - B. CREATE USER "SQL-A\Development"
  - C. CREATE LOGIN [Development] WITH PASSWORD = 'Pa$$w0rd'
  - D. CREATE USER [Development] WITH PASSWORD = 'Pa$$word'

- 4. 遵循最小权限原则，如果您希望用户能够删除和还原数据库，则会将 SQL Server 登录名添加到以下哪个固定服务器级别角色？
  - A. sysadmin
  - B. securityadmin
  - C. setupadmin
  - D. dbcreator





- 5. 你想要配置 SQL Server，使数据库引擎实例能够自动对远程 FTP 服务器进行身份验证。为了实现此目标，你应该创建以下哪项？
- A. 数据库用户
- B. SQL 登录名
- C. 凭据
- D. 用户定义的服务器角色

### Lesson 2: Managing Users and Database Roles

本课介绍在数据库级别管理安全主体，包括数据库用户帐户以及固定和灵活的数据库角色。你将了解如何配置包含的用户，这是 SQL Server 2012 的一项新功能，可按最小特权原则授予数据库访问权限，以及应用程序角色。

### After this lesson, you will be able to:

- Administer database user accounts.
- 管理数据库用户帐户。
- Manage database roles.
- 管理数据库角色。
- Configure contained users.
- 配置包含的用户。
- Grant database access with least privilege.
- 按最小特权原则授予数据库访问权限。

Estimated lesson time: 60 minutes
预计课程时间：60 分钟

## Database Users

数据库用户表示连接到数据库时 SQL Server 登录名的标识。除包含的数据库这种特殊情况外，每个数据库用户都映射到一个 SQL Server 登录名。你将在本课后面了解有关包含的数据库的更多信息。你可以将数据库用户配置为与登录名使用相同的名称，以简化快速识别数据库用户与 SQL Server 登录名之间关系的过程。你可以将 SQL Server 登录名映射到每个数据库中的仅一个数据库用户。如果遵循“每个 SQL Server 登录名每个数据库一个数据库用户”的规则，你可以将单个登录名映射到不同数据库中的不同用户。你可以直接将数据库级权限分配给数据库用户。最佳做法是将数据库级权限分配给数据库级角色，然后将数据库用户添加到这些角色中。

A security principal requires the ALTER ANY USER permission on the database to be able to create database users. To create a database user by using SQL Server Management Studio when there is an existing SQL Server login, perform the following steps:

安全主体需要在数据库上拥有 ALTER ANY USER 权限才能创建数据库用户。要在存在现有 SQL Server 登录名的情况下使用 SQL Server Management Studio 创建数据库用户，请执行以下步骤：

- 1. In SQL Server Management Studio, expand the Security node under the database in which you want to create the database user.
- 1. 在 SQL Server Management Studio 中，展开要在其中创建数据库用户的数据库下的 Security 节点。
- 2. Right-click the Users node and click New User.
- 2. 右键单击 Users 节点，然后单击 New User。
- 3. On the User Type drop-down menu, ensure that SQL User With Login is selected. Click the ellipsis (...) button next to Login Name and then click Browse. In the Browse For Objects dialog box, select the SQL login that you want to map to the database user and then click OK. Click OK again to close the Select Login dialog box.
- 3. 在 User Type 下拉菜单上，确保选中了 SQL User With Login。单击 Login Name 旁边的省略号 (...) 按钮，然后单击 Browse。在 Browse For Objects 对话框中，选择要映射到数据库用户的 SQL 登录名，然后单击 OK。再次单击 OK 以关闭 Select Login 对话框。
- 4. In the Database User - New dialog box, shown in Figure 5-7, enter a user name and then click OK.
- 4. 在 Database User - New 对话框中（如图 5-7 所示），输入用户名，然后单击 OK。

![](img/59f8a99a90772f125fba7c8bc5614a94_235_0.png)

FIGURE 5-7 New database user for SQL login
图 5-7 为 SQL 登录名创建的新数据库用户

You can create a database user for an existing SQL login by using the CREATE USER Transact-SQL statement with the FOR LOGIN option. For example, to create a database login named contoso\domain_group_a in the AdventureWorks2012 database for the Windows-authenticated SQL login contoso\domain_group_a, execute the following statement:

你可以使用带有 FOR LOGIN 选项的 CREATE USER Transact-SQL 语句为现有 SQL 登录名创建数据库用户。例如，要为经过 Windows 身份验证的 SQL 登录名 contoso\domain_group_a 在 AdventureWorks2012 数据库中创建名为 contoso\domain_group_a 的数据库登录名，请执行以下语句：

```
USE [AdventureWorks2012]
GO
CREATE USER "contoso\domain_group_a" FOR LOGIN "contoso\domain_group_a";
GO
```

> **MORE INFO DATABASE USERS**
> You can learn more about creating database users at http://msdn.microsoft.com/en-us/library/aa337545(SQL.110).aspx.

> **有关数据库用户的详细信息**
> 你可以在 http://msdn.microsoft.com/en-us/library/aa337545(SQL.110).aspx 上了解有关创建数据库用户的更多信息。

You can remove a database user by right-clicking the user in SQL Server Management Studio and clicking Delete. You can use the DROP USER statement to remove a database user account. Dropping a database user account does not remove the SQL login associated with the user.

你可以在 SQL Server Management Studio 中右键单击用户并单击 Delete 来删除数据库用户。你可以使用 DROP USER 语句删除数据库用户帐户。删除数据库用户帐户不会删除与用户关联的 SQL 登录名。

An orphaned user is a database user whose corresponding SQL login has been dropped or the database is restored or attached to a different instance of SQL Server. You can detect orphaned users in a database by using the sp_change_users_login stored procedure with the @Action='Report' option. For example, to check for orphaned users in the AdventureWorks2012 database, execute the following Transact-SQL statement:

孤立用户是指其对应的 SQL 登录名已被删除，或者数据库已还原或附加到不同的 SQL Server 实例的数据库用户。你可以通过使用带有 @Action='Report' 选项的 sp_change_users_login 存储过程来检测数据库中的孤立用户。例如，要检查 AdventureWorks2012 数据库中的孤立用户，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO;
sp_change_users_login @Action='Report';
GO;
```

You can use the sp_change_users_login stored procedure to relink a database user with a SQL login.

你可以使用 sp_change_users_login 存储过程将数据库用户与 SQL 登录名重新关联。

> **MORE INFO ORPHANED USERS**
> You can learn more about orphaned users at http://msdn.microsoft.com/en-us/library/ms175475(SQL.110).aspx.

> **有关孤立用户的详细信息**
> 你可以在 http://msdn.microsoft.com/en-us/library/ms175475(SQL.110).aspx 上了解有关孤立用户的更多信息。

Quick Check
快速检查
What is the maximum number of database users that can exist in a database for a specific SQL Server login?
特定 SQL Server 登录名在数据库中最多可以存在多少个数据库用户？

Quick Check Answer
快速检查答案
You can have only one database user mapped to a SQL Server login in any specific database.
在任何特定数据库中，只能将一个数据库用户映射到 SQL Server 登录名。

## Database Roles

数据库角色使你能够按集体方式向数据库用户分配权限。与其向每个单独的数据库用户分配权限，不如向数据库角色分配权限，然后将数据库用户添加到这些角色中。共有九个固定的数据库级角色。所有数据库都使用这些固定的数据库级角色。你还可以创建自定义数据库级角色，称为灵活的数据库角色。

### Fixed Database-Level Roles

固定的数据库级角色分配有特定权限，这些权限不可更改。固定的数据库角色如下：

- **db_owner** Assign this role to principals who need to perform all database configuration and management tasks. Role members are able to drop the database.
- **db_owner** 将此角色分配给需要执行所有数据库配置和管理任务的主体。角色成员可以删除数据库。
- **db_securityadmin** Members of this role are able to manage the membership of fixed and flexible database-level roles. Principals who are members of this role can elevate their privileges to those functionally equivalent to the db_owner role.
- **db_securityadmin** 此角色的成员可以管理固定和灵活的数据库级角色的成员身份。此角色的成员可以将其权限提升到与 db_owner 角色功能等效的权限。
- **db_accessadmin** Assign this role to security principals who need to manage database access for logins.
- **db_accessadmin** 将此角色分配给需要管理登录名数据库访问权限的安全主体。
- **db_backupoperator** Members of this role can back up the database.
- **db_backupoperator** 此角色的成员可以备份数据库。
- **db_ddladmin** Adding a principal to this role enables him or her to run any Data Definition Language (DDL) command in the database.
- **db_ddladmin** 将主体添加到此角色后，即可在数据库中运行任何数据定义语言 (DDL) 命令。
- **db_datawriter** Assign this role when you want to enable the principal to insert, delete, or modify data in a database's user tables.
- **db_datawriter** 当你希望允许主体在数据库的用户表中插入、删除或修改数据时，分配此角色。
- **db_datareader** Members of this role can read all data from all user tables in a database.
- **db_datareader** 此角色的成员可以读取数据库中所有用户表的所有数据。
- **db_denydatawriter** Assign this role when you want to block a principal from inserting, altering, or deleting data from a database's user tables.
- **db_denydatawriter** 当你希望阻止主体从数据库的用户表中插入、更改或删除数据时，分配此角色。
- **db_denydatareader** Assign this role when you want to block a principal from reading data stored within a database's user tables.
- **db_denydatareader** 当你希望阻止主体读取存储在数据库用户表中的数据时，分配此角色。

To add a database user or role to a fixed database-level role by using SQL Server Management Studio, perform the following steps:

要使用 SQL Server Management Studio 将数据库用户或角色添加到固定的数据库级角色，请执行以下步骤：

- 1. Right-click the role and click Properties.
- 1. 右键单击角色，然后单击 Properties。
- 2. In the Database Role Properties dialog box, on the General page, click Add in the Members Of This Role section.
- 2. 在 Database Role Properties 对话框的 General 页上，在 Members Of This Role 部分中单击 Add。
- 3. In the Select Database User Or Role dialog box, click Browse.
- 3. 在 Select Database User Or Role 对话框中，单击 Browse。
- 4. Select the database user or role you want to add to the fixed database-level role and then click OK. Click OK again to close the Select Database User Or Role dialog box.
- 4. 选择要添加到固定数据库级角色的数据库用户或角色，然后单击 OK。再次单击 OK 以关闭 Select Database User Or Role 对话框。
- 5. In the Database Role Properties dialog box, shown in Figure 5-8, click OK.
- 5. 在 Database Role Properties 对话框中（如图 5-8 所示），单击 OK。

![](img/59f8a99a90772f125fba7c8bc5614a94_237_0.png)

FIGURE 5-8 Add database user to fixed database role
图 5-8 将数据库用户添加到固定数据库角色

You can also use the sp_addrolemember stored procedure to add database users to fixed database roles. For example, to add the contoso\domain_user_b database user to the db_datawriter role in the AdventureWorks2012 database, execute the following Transact-SQL statement.

你还可以使用 sp_addrolemember 存储过程将数据库用户添加到固定的数据库角色。例如，要将 contoso\domain_user_b 数据库用户添加到 AdventureWorks2012 数据库中的 db_datawriter 角色，请执行以下 Transact-SQL 语句。

```
USE [AdventureWorks2012];
GO
EXEC sp_addrolemember 'db_datawriter', 'contoso\domain_user_b';
GO
```

You can remove users from a database role in SQL Server Management Studio by editing the properties of that role, selecting the database user you want to remove, and then clicking Remove. You can also use the sp_droprolemember stored procedure to accomplish the same goal.

你可以在 SQL Server Management Studio 中通过编辑角色的属性、选择要删除的数据库用户，然后单击 Remove 来从数据库角色中删除用户。你也可以使用 sp_droprolemember 存储过程来实现相同的目标。

> **MORE INFO FIXED DATABASE-LEVEL ROLES**
> 
> You can find out more about the permissions assigned to fixed database-level roles at http://msdn.microsoft.com/en-us/library/ms189612(SQL.110).aspx.

> **有关固定数据库级角色的详细信息**
> 
> 你可以在 http://msdn.microsoft.com/en-us/library/ms189612(SQL.110).aspx 上了解有关分配给固定数据库级角色的权限的更多信息。

### Flexible Database-Level Roles

灵活的数据库级角色使你能够创建具有自定义数据库级权限的角色。如果某个固定的数据库级角色不适合你组织的情况，你可以使用它们将权限应用于数据库用户集合。要创建角色，主体需要在数据库上拥有 CREATE ROLE 权限，或者必须是 db_securityadmin 固定数据库角色的成员。

> **EXAM TIP**
> 
> Remember that the CREATE ROLE statement is used to create a flexible database-level role, and the CREATE SERVER ROLE statement is used to create a user-defined server role.

> **考试提示**
> 
> 请记住，CREATE ROLE 语句用于创建灵活的数据库级角色，而 CREATE SERVER ROLE 语句用于创建用户定义的服务器角色。

To create a flexible database role by using SQL Server Management Studio, perform the following steps:

要使用 SQL Server Management Studio 创建灵活的数据库角色，请执行以下步骤：

- 1. Locate the database for which you want to create the flexible database role in SQL Server Management Studio, expand the Security node and the Roles node, and then right-click the Database Roles node. Click New Database Role.
- 1. 在 SQL Server Management Studio 中找到要为其创建灵活数据库角色的数据库，展开 Security 节点和 Roles 节点，然后右键单击 Database Roles 节点。单击 New Database Role。
- 2. In the Database Role - New dialog box, shown in Figure 5-9, enter a name for the role and then click OK.
- 2. 在 Database Role - New 对话框中（如图 5-9 所示），为角色输入名称，然后单击 OK。





![](img/59f8a99a90772f125fba7c8bc5614a94_239_0.png)

**图 5-9 新数据库角色**

当你将 AUTHORIZATION 选项与 CREATE ROLE 语句一起使用时，你会使用 AUTHORIZATION 子句指定的主体授予角色的所有权。如果不使用 AUTHORIZATION 子句，该角色将由执行 CREATE ROLE 语句的安全主体所有。例如，要在 AdventureWorks2012 数据库中创建名为 TableCreator 的灵活数据库角色，并由 contoso\kim_akers 数据库用户拥有，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012];
GO
CREATE ROLE TableCreator AUTHORIZATION "contoso\\kim_akers";
GO
```

若要使用 SQL Server Management Studio 授予角色权限，请编辑角色的属性，在“可保护资源”页上，选择要为其配置权限的特定可保护资源，然后选择要授予的显式权限，如图 5-10 所示。

你可以使用 GRANT 语句向灵活数据库角色授予权限。例如，要向 AdventureWorks2012 数据库中的 TableCreator 角色授予 CREATE TABLE 权限，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012];
GO
GRANT CREATE TABLE TO TableCreator;
GO
```

![](img/59f8a99a90772f125fba7c8bc5614a94_240_0.png)

**图 5-10 授予数据库角色权限**

若要使用 SQL Server Management Studio 将数据库用户分配给灵活数据库角色，请编辑角色属性。在“常规”页上，在“此角色的成员”区域中，单击“添加”。在“选择数据库用户或角色”页上，单击“浏览”。在“浏览对象”对话框中，选择要添加到角色的对象。三次单击“确定”。

你也可以使用 sp_addrolemember 存储过程将主体添加到灵活数据库角色。例如，要将 contoso\domain_user_b 数据库登录名添加到 AdventureWorks2012 数据库中的 TableCreator 角色，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012];
GO
EXEC sp_addrolemember 'TableCreator', 'contoso\domain_user_b';
GO
```

> **考试提示**
> ALTER ROLE 语句仅允许你更改灵活数据库角色的名称。
> 你不能使用 ALTER ROLE 语句添加角色成员。

## msdb 角色

msdb 系统数据库除九个固定数据库级角色外，还有一组特殊的数据库角色。这些角色使你能够分配与 Integration Services、Data Collector、服务器组、数据库镜像和基于策略的管理相关的权限。

- db_ssisadmin、db_ssisoperator 和 db_ssisltduser msdb 数据库角色使你能够为 Integration Services 的主体分配权限。
- dc_admin、dc_operator 和 dc_proxy msdb 数据库角色使你能够为 Data Collector 的主体分配权限。
- ServerGroupAdministratorRole 和 ServerGroupReaderRole msdb 数据库角色使你能够为创建服务器组的主体分配权限。
- 使用 Database Mirroring Monitor 时，使用 dbm_monitor msdb 数据库角色。在将数据库注册到 Database Mirroring Monitor 之前，此角色不存在。
- PolicyAdministratorRole msdb 数据库角色使你能够为管理基于策略的管理策略和条件的主体分配权限。
- SQLAgentOperatorRole、SQLAgentReaderRole 和 SQLAgentUser msdb 数据库角色使你能够为 SQL Server Agent 的主体分配权限。

> **更多信息** 数据库角色
> 你可以在 http://msdn.microsoft.com/en-us/library/ms189121(SQL.110).aspx 上了解有关数据库级角色的更多信息。

## 用户和角色目录视图

你可以使用以下安全目录视图来确定数据库级用户、角色和权限的信息：

- **sys.database_principals** 此目录视图提供有关数据库主体的信息，包括数据库角色、应用程序角色、SQL 用户和 Windows 用户。
- **sys.database_role_members** 此目录视图提供有关角色及其成员的安全主体的信息。
- **sys.database_permissions** 此目录视图提供有关在数据库级分配给安全主体的权限的信息。

## 包含用户

![](img/59f8a99a90772f125fba7c8bc5614a94_241_0.png)

包含数据库没有外部依赖项。包含数据库的主要优点是，你可以将其移动到另一个实例，甚至移动到配置得当的云提供商，而无需额外配置即可让数据库工作。包含数据库不使用 SQL 登录名，而是使用包含用户。*包含用户* 是没有 SQL Server 登录名的数据库用户。包含用户可以通过在连接字符串中指定凭据来连接到包含的数据库。

只有在实例级启用包含数据库身份验证后，才能创建包含用户。你可以通过执行以下 Transact-SQL 语句来实现此操作：

```
sp_configure 'show advanced', 1;
RECONFIGURE WITH OVERRIDE;
GO
sp_configure 'contained database authentication', 1;
RECONFIGURE WITH OVERRIDE;
GO
```

在将实例配置为支持包含数据库身份验证后，你可以创建支持包含的数据库。SQL Server 2012 支持部分数据库包含。你可以使用带有 CONTAINMENT = PARTIAL 选项的 CREATE DATABASE 语句创建部分包含的数据库。例如，要创建名为 partially_contained_db 的部分包含数据库，请执行以下 Transact-SQL 语句：

```
CREATE DATABASE partially_contained_db
CONTAINMENT = PARTIAL;
```

在创建部分包含的数据库后，你可以使用 CREATE USER Transact-SQL 语句而无需指定现有的 SQL Server 登录名。例如，要从部分包含的数据库创建名为 contained_user 且使用 SQL Server 进行身份验证的部分包含数据库用户，请执行该语句：

```
CREATE USER contained_user WITH PASSWORD = 'Pa$$w0rd';
```

你也可以创建使用 Windows 身份验证的部分包含用户。例如，要创建映射到 contoso\contained_user_a 域帐户的部分包含数据库用户，请执行该语句：

```
CREATE USER [contoso\contained_user_a];
```

连接到包含数据库时，必须在“连接到服务器”对话框的连接属性中指定数据库，如图 5-11 所示，或在连接字符串中指定。

![](img/59f8a99a90772f125fba7c8bc5614a94_242_0.png)

**图 5-11 使用包含用户进行连接**

> **更多信息** 部分包含的数据库
> 要了解有关部分包含数据库的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/ff929071(v=SQL.110).aspx 上的文章。

## 最小特权

最小特权原则是信息安全的一项原则，规定仅授予安全主体执行所需任务所必需的权限。当应用于 SQL Server 2012 时，这意味着你不应使用内置的服务器和数据库角色（这些角色被授予了混合权限），而应确定每个安全主体所需的特定权限，仅授予那些权限，而不是通过将主体添加到固定角色来更一般地应用权限。例如，你不应授予数据库用户向特定数据库中的任何表插入数据的能力，而应仅授予对数据库中有限数量的表插入数据的权限。正确应用最小特权原则需要彻底了解每个安全主体必须执行的任务，并在实例级和数据库级定制角色，以仅允许执行那些任务，而不允许执行其他任务。

> **更多信息** 最小特权原则
> 要了解有关最小特权原则的更多信息，请参阅以下文章：http://msdn.microsoft.com/en-us/magazine/cc188938.aspx#57。

## 应用程序角色

应用程序角色使你能够向特定应用程序授予权限。例如，你可能有一个需要与后端 SQL Server 2012 实例上托管的数据库交互的 Web 应用程序。与其让用户使用数据库用户权限访问数据库，不如让用户使用分配给应用程序角色的权限来访问数据。这大致按以下方式发生：

1. 用户使用其凭据与连接到实例的客户端应用程序进行交互。
2. 应用程序执行 sp_setapprole 存储过程，使用配置为由应用程序使用的密码进行身份验证。
3. 身份验证后，应用程序角色被启用，连接使用分配给应用程序角色的权限。

你可以在 SQL Server Management Studio 中通过右键单击数据库的 Security\Roles 节点下的“应用程序角色”节点，然后选择“新建应用程序角色”来创建新的应用程序角色。这将打开“应用程序角色 - 新建”对话框，如图 5-12 所示。





![](img/59f8a99a90772f125fba7c8bc5614a94_244_0.png)

## FIGURE 5-12 新应用程序角色

在“常规”页面上，为应用程序角色提供名称和密码。在“可保护资源”页面上，选择要向应用程序角色授予访问权限的可保护资源和显式权限。

你使用 CREATE APPLICATION ROLE Transact-SQL 语句。使用此语句时，必须为应用程序角色创建密码。应用程序角色使用的密码必须满足主机操作系统上密码适用的复杂性要求。例如，要在 AdventureWorks2012 数据库中创建名为 app_role_alpha 且密码为 Pa$$w0rd 的应用程序角色，请执行以下语句：

```
USE [AdventureWorks2012]
GO
CREATE APPLICATION ROLE app_role_alpha WITH PASSWORD = 'Pa$$w0rd';
GO
```

你可以使用 ALTER APPLICATION ROLE Transact-SQL 语句更改应用于应用程序角色的名称、密码或默认架构。你可以使用 DROP APPLICATION ROLE 语句删除现有的应用程序角色。

> **更多信息** 应用程序角色
> 
> 你可以在 http://msdn.microsoft.com/en-us/library/ms190998(SQL.110).aspx 上了解有关应用程序角色的更多信息。

## 实践 数据库用户和角色

在此实践中，你将创建数据库用户和角色。

### 练习 1 创建数据库用户

在此练习中，你将根据上一课中创建的登录名创建数据库用户。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 在 AdventureWorks2012 数据库中基于 contoso\domain_group_b SQL 登录名创建名为 contoso\domain_group_b 的数据库用户。
- 2. 使用 Transact-SQL 在 AdventureWorks2012 数据库中创建名为 SQL-A\local_account_b 和 sql_user_c 的数据库用户。这些数据库用户应映射到 SQL-A\local_account_b 和 sql_user_c SQL 登录名。

### 练习 2 管理数据库角色

在此练习中，你将数据库用户添加到现有的固定数据库角色，创建灵活的数据库角色，向新数据库角色分配权限，并将数据库用户添加到该角色。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 将 contoso\domain_group_b 用户添加到 AdventureWorks2012 数据库中的 db_datareader 固定数据库角色。
- 2. 使用 Transact-SQL 在 AdventureWorks2012 数据库中创建名为 TableAdmin 的灵活数据库角色。
- 3. 使用 Transact-SQL 向 TableAdmin 灵活数据库角色授予 CREATE TABLE 和 CREATE SCHEMA 权限。
- 4. 使用相应的存储过程将 sql_user_c 用户添加到 TableAdmin 灵活数据库角色。

### 练习 3 创建部分包含的数据库和用户

在此练习中，你将创建部分包含的数据库和用户。要完成此练习，请执行以下步骤：

- 1. 在 CONTOSO 域中创建名为 contained_user_b 的用户帐户。分配密码 Pa$$w0rd。
- 2. 使用 sp_configure 存储过程在 SQL-A\Alternate 实例上启用包含的数据库身份验证。
- 3. 使用 Transact-SQL 创建名为 partial_containment_db 的部分包含数据库。
- 4. 使用 Transact-SQL 创建使用 contoso\contained_user_b 域帐户的包含数据库用户。
- 5. 使用 Transact-SQL 创建使用 SQL 身份验证的包含数据库用户。用户名应为 *contained_user_c*，密码应设置为 *Pa$$w0rd*。

## 课程摘要

- 在非包含数据库中，数据库用户帐户映射到现有的 SQL 登录名。
- 在包含的数据库中，数据库用户帐户无需映射到现有的 SQL 登录名。
- 孤立用户是非包含数据库中没有相应 SQL Server 登录名的用户。
- 有九个固定数据库级角色。你不能更改分配给这些角色的权限。
- 你可以创建灵活的数据库级角色并向这些角色分配自定义权限，以便在权限分配上更加具体，而不是使用更通用的固定数据库级角色。
- 应用程序角色是应用程序用于访问数据库的特殊角色。应用程序角色由密码保护。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的解释。

- 1. 你已创建一个映射到基于域的用户帐户的数据库实例安全主体。为了向数据库实例安全主体授予在数据库中创建和删除表的适当权限，你应该在数据库级别创建以下哪项？
  - A. 登录名
  - B. 服务器角色
  - C. 凭据
  - D. 用户

- 2. 你想要在数据库级别创建安全主体，将现有数据库用户添加到该安全主体，并向其分配权限。为了实现此目标，你将使用以下哪个 Transact-SQL 语句？
  - A. CREATE ROLE
  - B. CREATE SERVER ROLE
  - C. ALTER ROLE
  - D. ALTER SERVER ROLE

- 3. 你使用以下哪个语句或存储过程将数据库用户添加到固定数据库角色？
  - A. ALTER SERVER ROLE
  - B. ALTER ROLE
  - C. sp_addrolemember
  - D. CREATE ROLE

- 4. 如果你想要授予管理登录名的数据库访问权限的能力，而不分配不必要的权限，你应该将数据库用户添加到以下哪个固定数据库角色？
  - A. db_owner
  - B. db_accessadmin
  - C. db_securityadmin
  - D. db_ddladmin

- 5. 在创建允许不映射到 SQL Server 登录名的数据库登录名的数据库之前，你必须执行以下哪个步骤？
  - A. 在实例级别启用包含的数据库身份验证。
  - B. 在实例级别禁用包含的数据库身份验证。创建用户定义的服务器角色。
  - C. 创建灵活的数据库角色。
  - D. 创建用户定义的服务器角色。

## 案例场景

在以下案例场景中，你将应用所学的有关管理登录名、用户、角色和包含数据库的知识。你可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：Contoso 会计人员的实例级权限

你是 Contoso 的数据库管理员，正在部署一个 SQL Server 2012 实例，供会计和财务部门成员使用。会计和财务部门的所有成员都在 Contoso Active Directory 域中拥有帐户。不存在基于会计或财务的域安全组。会计部门有 20 名需要访问 SQL Server 2012 实例的用户。这些用户需要与固定服务器级角色中可用的权限不同的特定权限。在未来几个月中，财务部门成员可能需要类似的访问权限和权限。你希望配置安全性，以尽量减少 SQL 登录名的数量，同时确保会计部门成员不与财务部门成员共享 SQL 登录名。考虑到这一点，请回答以下问题：

- 1. 在向 20 名会计用户授予访问权限时，你应采取哪些步骤来尽量减少 SQL Server 登录名的数量？
- 2. 在数据库引擎实例级别授予自定义权限时，你应采取什么方法？

### 案例场景 2：Fabrikam 的包含数据库

你是 Fabrikam 的 SQL Server 2012 数据库管理员，正在规划一个新数据库。开发此新数据库的目标之一是，你可以根据需要从不同实例附加和分离数据库，而不会创建孤立用户。托管数据库的所有实例都将运行 SQL Server 2012。所有将访问数据库的用户都在 Fabrikam Active Directory 域中拥有帐户。他们应能够在不输入单独密码的情况下连接到数据库。每个用户可能需要数据库上的不同权限。

考虑到这些信息，请回答以下问题：

- 1. 在创建数据库之前，你应采取哪些步骤来准备实例？
- 2. 你应在数据库中配置哪种类型的安全主体？

## 建议的实践

为了帮助你成功掌握本章中介绍的考试目标，请完成以下任务。

### 管理登录名和服务器角色

在完成以下实践中的每个任务之前，请列出你将采取的步骤来完成任务。完成任务后，评估你预测所需步骤的准确性。

- 实践 1 在服务器 SQL-B 的默认实例上，创建使用证书和非对称密钥进行身份验证的 SQL Server 登录名。
- 实践 2 在服务器 SQL-B 的默认实例上，创建一个用户定义的服务器角色，使成员能够创建和管理 SQL Server 登录名。





## 管理用户和数据库角色

在完成以下练习中的每个任务之前，列出您为完成任务所采取的步骤。完成任务后，评估您预测必要步骤的准确性。

- 练习 1 在服务器 SQL-B 的默认实例上创建一个部分包含的数据库。使用同时采用 Windows 身份验证和 SQL Server 身份验证的包含用户填充此实例。

- 练习 2 在您在练习 1 中创建的部分包含的数据库中创建一个灵活的数据库角色。授予该角色创建、管理和删除数据库用户的权限。将您在练习 1 中创建的包含用户添加到此角色。

本部分包含本章课程复习问题的答案和案例场景的解决方案。

## 课程 1

- 1. 正确答案：A
- A. 正确：安全主体必须拥有 ALTER ANY LOGIN 权限才能创建 SQL Server 登录名。
- B. 错误：ALTER ANY CREDENTIAL 权限允许创建凭据而非登录名。
- C. 错误：ALTER ANY ENDPOINT 权限允许创建终结点而非登录名。
- D. 错误：ALTER SETTINGS 权限允许修改数据库引擎设置而非创建 SQL Server 登录名。

- 2. 正确答案：C
- A. 错误：CREATE LOGIN [Research] WITH PASSWORD = 'Pa$$w0rd' 语句创建的是 SQL 身份验证登录名，而不是映射到域安全组的登录名。
- B. 错误：您将使用 CREATE USER [Research] WITH PASSWORD = 'Pa$$w0rd' 语句来创建包含用户，而不是 SQL Server 登录名。
- C. 正确：您使用 CREATE LOGIN "CONTOSO\Research" FROM WINDOWS 语句创建映射到 CONTOSO 域中 Research 安全组的 SQL Server 登录名。
- D. 错误：您将使用 CREATE USER "Contoso\Research" 语句创建使用 Contoso 域中 Research 安全组的包含数据库用户。这不会在数据库实例级别创建使用此安全组的登录名。

- 3. 正确答案：C
- A. 错误：您不应执行 CREATE LOGIN "SQL-A\Development" FROM WINDOWS 语句。此语句将基于名为 Development 的本地帐户创建 Windows 身份验证登录名。
- B. 错误：您不应执行 CREATE USER "SQL-A\Development" 语句。此语句基于名为 Development 的本地帐户创建包含用户。
- C. 正确：您应执行语句 "CREATE LOGIN [Development] WITH PASSWORD = 'Pa$$w0rd'"，因为这将创建名为 Development 且使用密码 Pa$$w0rd 的 SQL Server 身份验证登录名。
- D. 错误：您不应执行 CREATE USER [Development] WITH PASSWORD = 'Pa$$word' 语句，因为它创建名为 Development 且使用 SQL 身份验证的包含数据库用户，而不是使用 SQL 身份验证的 SQL Server 登录名。

- 4. 正确答案：D
- A. 错误：您不会将 SQL 登录名添加到 sysadmin 角色。该角色允许成员执行数据库引擎实例上可能的所有活动。
- B. 错误：您不会将 SQL 登录名添加到 securityadmin 固定服务器角色。该角色允许管理实例级权限。
- C. 错误：您不会将 SQL 登录名添加到 setupadmin 固定服务器角色。该角色允许添加和删除链接服务器。
- D. 正确：您将分配 dbcreator 角色。这允许 SQL Server 登录名执行删除和还原数据库的任务，而无需分配不必要的权限。

- 5. 正确答案：C
- A. 错误：您不应创建数据库用户。数据库用户是用于在数据库级别分配数据库权限的安全主体。
- B. 错误：您不应创建 SQL Server 登录名。SQL Server 登录名允许访问实例。您需要配置一个凭据，以便能够访问远程资源。
- C. 正确：凭据使 SQL Server 2012 数据库引擎实例能够连接到需要身份验证的远程资源，例如 FTP 服务器。
- D. 错误：您不应创建用户定义的服务器角色。用户定义的服务器角色允许您在数据库引擎实例级别应用权限。

## 课程 2

- 1. 正确答案：D
- A. 错误：登录名是数据库引擎实例级安全主体。您需要创建映射到现有登录名的用户才能实现目标。
- B. 错误：服务器角色是数据库引擎级安全主体。您需要创建映射到现有登录名的用户才能实现目标。
- C. 错误：凭据允许数据库引擎访问需要身份验证的外部资源。您需要创建映射到现有登录名的用户才能实现目标。
- D. 正确：当您想要在数据库级别分配权限时，可以创建映射到 SQL 登录名的数据库用户。您还可以创建灵活的数据库角色，将数据库用户添加到该角色，并向该角色分配适当的权限。

- 2. 正确答案：A
- A. 正确：您使用 CREATE ROLE 语句创建灵活的数据库角色。您可以将现有数据库用户添加到灵活的数据库角色，并向该角色分配权限。
- B. 错误：您不应使用 CREATE SERVER ROLE 语句，因为这会在实例级别而非数据库级别创建用户定义的服务器角色。
- C. 错误：您使用 ALTER ROLE 语句重命名现有的灵活服务器角色。
- D. 错误：您使用 ALTER SERVER ROLE 语句修改实例级别而非数据库级别的用户定义服务器角色。

- 3. 正确答案：C
- A. 错误：ALTER SERVER ROLE 语句允许您将实例级安全主体添加到用户定义的服务器角色，而不是灵活的数据库角色。
- B. 正确：ALTER ROLE 语句允许您更改灵活数据库角色的名称，但不允许您更改灵活数据库角色的成员身份。
- C. 正确：您使用 sp_addrolemember 存储过程向灵活的数据库角色添加成员。
- D. 错误：您使用 CREATE ROLE 语句创建灵活的数据库角色。您不能使用此语句修改灵活数据库角色的成员身份。

- 4. 正确答案：B
- A. 错误：您不应将用户添加到 db_owner 角色。该角色被授予数据库级别的所有权限。
- B. 正确：您应将用户添加到 db_accessadmin 角色，因为这将授予管理登录名数据库访问权限的能力，而不会授予不必要的特权。
- C. 错误：您不应将用户添加到 db_securityadmin 角色，因为该角色的成员可以管理其他角色的成员身份，并可以在数据库级别授予自己几乎任何特权。
- D. 错误：您不应将用户添加到 db_ddladmin 角色，因为该角色的成员可以在数据库中运行任何数据定义语言 (DDL) 命令。

- 5. 正确答案：A
- A. 正确：在创建允许不映射到 SQL Server 登录名的数据库登录名的数据库之前，必须在实例级别启用包含的数据库身份验证。
- B. 错误：只有在实例级别启用包含的数据库身份验证时，才能使用不映射到 SQL Server 登录名的数据库登录名。
- C. 错误：灵活数据库角色的存在与否不影响您是否可以创建支持包含用户的数据库。
- D. 错误：用户定义的服务器角色的存在与否不影响您是否可以创建支持包含用户的数据库。

## 案例场景 1

- 1. 创建一个域组，并将会计部门的 20 个用户添加到此组。创建使用 Windows 身份验证类型且映射到此域组的 SQL Server 登录名。

- 2. 创建一个用户定义的服务器角色。向此用户定义的服务器角色授予自定义权限。将映射到持有会计部门用户帐户的组的 SQL Server 登录名添加到此用户定义的服务器角色。将来，您将能够向此角色添加其他登录名，例如与财务用户相关的登录名。

## 案例场景 2

- 1. 您应配置实例以支持包含的数据库身份验证。这使您能够将数据库从不同实例附加和分离，而不会创建孤立用户。

- 2. 您应创建映射到基于域的用户帐户的包含数据库用户。




## 保护 SQL Server 2012

### 本章考试目标：

- 管理数据库权限。
- 排查安全问题。
- 审核 SQL Server 实例。

Microsoft SQL Server 2012 数据库存储着对组织至关重要的信息。数据库可以托管机密客户信息或不宜公开的组织信息。本章介绍如何设置数据库权限，以确保数据库主体拥有适当的权限。你将学习如何排查安全设置以确保可以进行适当的访问，以及如何使用 SQL Server Audit 跟踪实例和数据库级别上发生的特定操作。

### 本章课程：

- 课程 1：管理数据库权限 230
- 课程 2：排查 SQL Server 安全问题 241
- 课程 3：审核 SQL Server 实例 250

### 开始之前

要完成本章中的练习，请确保你已：

- 已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 已完成第 1 章“规划和安装 SQL Server 2012”至第 5 章“SQL Server 登录名、角色和用户”中课后练习概述的设置任务。

本章不需要其他配置。

### 课程 1：管理数据库权限

数据库权限使你能够控制安全主体在数据库级别可以和不可以执行哪些操作。配置数据库权限涉及了解数据库级别有哪些可用权限，以及如何授予、拒绝和撤销这些权限。

学完本课后，你将能够：

- 配置数据库安全性。
- 管理数据库级别权限。
- 保护数据库对象免遭修改。

预计课程时间：60 分钟

### 了解可保护对象

可保护对象是 SQL Server 中可以为其分配权限的项目。可保护对象可以包含在其他可保护对象中；这些嵌套层次结构的术语是范围。SQL Server 2012 在数据库范围内有以下可保护对象：

- 用户
- 数据库角色
- 应用程序角色
- 程序集
- 消息类型
- 路由
- 服务
- 远程服务绑定
- 全文目录
- 证书
- 非对称密钥
- 对称密钥
- 协定
- 架构

架构范围包含以下可保护对象：

- 类型
- XML 架构集合
- 对象

对象类具有以下成员：

- 聚合
- 函数
- 存储过程
- 队列
- 同义词
- 表
- 视图

当你在范围级别应用权限时，该权限会被该范围内的对象继承。

MORE INFO SECURABLES

你可以在 http://msdn.microsoft.com/en-us/library/ms190401.aspx 上了解有关可保护对象的更多信息。

特定关键字标识权限。保护数据库时配置的一些最常见权限包括：

- ALTER 提供修改可保护对象属性的功能；不允许更改可保护对象的所有权；授予更改、创建或删除范围内任何可保护对象的功能
- BACKUP/DUMP 备份或转储可保护对象的权限
- CONTROL 授予可保护对象上所有定义的权限；可以授予可保护对象的权限；授予范围内所有可保护对象上的 CONTROL 权限
- CREATE 创建可保护对象的权限
- DELETE 删除可保护对象的权限
- EXECUTE 执行可保护对象的权限
- IMPERSONATE 模拟可保护对象主体的权限
- INSERT 向可保护对象插入数据的权限
- RECEIVE 从服务代理接收消息的权限
- REFERENCE 引用可保护对象的权限
- RESTORE/LOAD 还原可保护对象的权限
- SELECT 查看可保护对象中数据的权限
- TAKE OWNERSHIP 获取可保护对象所有权的权限
- UPDATE 修改存储在可保护对象中的数据的权限
- VIEW DEFINITION 查看可保护对象定义的权限

**MORE INFO LIST OF DATABASE PERMISSIONS**

你可以在 http://msdn.microsoft.com/en-us/library/ms178569.aspx 上了解有关可在数据库级别授予的权限的更多信息。

### 分配对象权限

你使用 GRANT、DENY 和 REVOKE 语句来管理对象权限：GRANT 用于允许使用权限；DENY 用于阻止使用权限；REVOKE 用于删除现有的 GRANT 或 DENY 权限。

你可以使用 Transact-SQL 语句直接向对象分配权限。例如，要向 AdventureWorks2012 数据库中 Person.Address 表上的 Alpha-Role 角色授予 INSERT 权限，请发出以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO
GRANT INSERT ON [Person].[Address] TO [Alpha-Role]
GO
```

要拒绝向 Alpha-Role 角色授予 Person.Address 表上的 INSERT 权限，请发出以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO
DENY INSERT ON [Person].[Address] TO [Alpha-Role]
GO
```

要撤销 Alpha-Role 角色在 Person.Address 表上的 INSERT 权限，请发出以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO
REVOKE INSERT ON [Person].[Address] TO [Alpha-Role]
GO
```

**MORE INFO GRANTING OBJECT PERMISSIONS**

你可以在 http://msdn.microsoft.com/en-us/library/ms188371.aspx 上了解有关授予对象权限的更多信息。

### 快速检查

- 用于从可保护对象中删除 DENY 权限的 Transact-SQL 语句是什么？
- 使用 REVOKE 权限从可保护对象中删除 DENY 权限。

### 使用数据库角色管理权限

数据库角色简化了权限管理。你无需将可保护对象的权限分配给单个安全主体，而是可以将数据库用户添加到灵活的数据库级别角色，并将可保护对象的权限分配给该角色。SQL Server 2012 还包括分配了一组固定权限的固定数据库角色。你在第 5 章中了解了数据库用户和角色。

### 分配固定数据库角色

固定数据库角色提供了一种向数据库分配常用权限的简单方法。每个固定数据库角色都有一组特定的权限，这些权限不可更改。固定数据库角色如下：

- `db_owner` 角色成员可以在数据库上执行任何配置或维护活动。角色成员还可以删除数据库。
- `db_securityadmin` 角色成员可以修改角色成员身份并管理角色权限。此角色的成员可以提升其权限，因此你应将向此角色添加用户视为在生产环境中向 db_owner 角色添加用户在功能上类似的操作。
- `db_accessadmin` 角色成员可以为 Windows 登录名、Windows 组和 SQL Server 登录名添加或删除数据库访问权限。
- `db_backupoperator` 角色成员可以备份数据库。
- `db_ddladmin` 角色成员可以在数据库上运行任何数据定义语言 (DDL) 命令。
- `db_datawriter` 角色成员可以在所有用户表中添加、删除和更改数据。
- `db_datareader` 角色成员可以读取用户表中存储的所有数据。
- `db_denydatawriter` 角色成员被阻止添加、修改或删除用户表中存储的任何数据。
- `db_denydatareader` 角色成员被阻止读取用户表中存储的任何数据。

除了 Public 数据库角色外，你无法修改分配给固定数据库角色的权限。

你可以使用 sp_addrolemember 存储过程将安全主体（包括另一个角色）添加到数据库角色。例如，要将 Chicken 角色添加到 db_datawriter 固定数据库角色，请执行以下语句：

```
EXEC sp_addrolemember [db_datawriter], [Chicken];
```

你还可以使用 ALTER ROLE 语句实现相同目标。例如，要将 Egg 角色添加到 db_datawriter 固定数据库角色，请从相关数据库执行以下 Transact-SQL 语句：

```
ALTER ROLE [db_datawriter] ADD MEMBER [Egg];
```

你不能将 Public 角色以外的任何固定数据库角色添加到固定或灵活数据库角色中。

MORE INFO DATABASE ROLES

你可以在 http://msdn.microsoft.com/en-us/library/ms189121(SQL.110).aspx 上了解有关数据库角色的更多信息。

### 使用灵活数据库角色

灵活数据库角色使你能够使用具有自定义权限集的角色。你可以以类似于在 Active Directory 中嵌套安全组的方式嵌套灵活数据库角色。要使用 SQL Server Management Studio 创建灵活数据库角色并为该角色授予权限，请执行以下步骤：

- 找到要在其中创建灵活数据库角色的数据库。
- 右键单击 Roles 节点，然后单击 New Database Role。
- 在 Database Role 对话框的 General 页面上，为数据库角色提供名称并指定角色所有者。

角色所有者可以管理该角色。默认角色所有者是创建该角色的安全主体。你还可以选择角色拥有的架构和角色成员的主体。

- 在 Securables 选项卡上，单击 Search 以查找特定的可保护对象。

你可以搜索特定对象、指定对象类型（如图 6-1 所示），或选择特定架构中的所有对象。




![](img/59f8a99a90772f125fba7c8bc5614a94_260_0.png)

图 6-1 选择对象类型页面

- 5. 在“可保护对象”框中，选择一个可保护对象。在“权限”区域，指定要在可保护对象上授予的权限。例如，在图 6-2 中，已在 Person.Address 表上授予 Alter、Insert 和 Select 权限。

![](img/59f8a99a90772f125fba7c8bc5614a94_260_1.png)

图 6-2 角色可保护对象

使用 CREATE ROLE 语句创建灵活角色。例如，要在 AdventureWorks2012 数据库中创建名为 Beta-Role 的角色，请发出以下语句：

```
CREATE ROLE [Beta-Role]
```

### 更多信息 创建角色
可以在 http://msdn.microsoft.com/en-us/library/ms187936.aspx 上了解有关创建角色的更多信息。

## 保护对象免遭修改

保护对象免遭修改涉及配置权限，以便只有授权主体才能进行修改。执行此操作的最基本方法是将安全主体添加到 db_denydatawriter 角色。此方法的缺点是它适用于整个数据库。

可以通过将 DENY 设置与 ALTER、CONTROL、DELETE、INSERT、TAKE OWNERSHIP 和 UPDATE 权限结合使用，来保护特定数据库对象免遭修改。在向可保护对象授予、拒绝或撤销权限时，必须一次执行一个操作。例如，要拒绝 Gamma-Role 角色在 Person.Address 表上的 ALTER、INSERT 和 UPDATE 权限，请发出以下语句：

```
use [AdventureWorks2012]
GO
DENY ALTER ON [Person].[Address] TO [GAMMA-ROLE]
DENY INSERT ON [Person].[Address] TO [GAMMA-ROLE]
DENY UPDATE ON [Person].[Address] TO [GAMMA-ROLE]
GO
```

### 注意 只读文件组
将表等对象放在只读文件组中并不能阻止所有形式的修改。例如，可以删除存储在只读文件组中的表中的列。

## 使用架构

架构通过允许您将可保护对象收集到容器中，简化了权限的应用。对象属于架构，架构属于安全主体。您可以创建一个灵活的数据库角色，然后创建由该角色拥有的架构，根据需要将安全主体添加到该角色，以授予他们对该架构中对象的权限。例如，您希望授予一组主体对数据库用户表执行任何操作的权限，但不允许该组主体修改或删除这些用户表。您希望允许同一组主体创建与应用程序相关的对象，例如视图、存储过程和函数。

要实现此目标，请执行以下步骤：

- 1. 创建一个新角色。将所有您希望授予其在用户表上执行除修改和删除之外的所有操作权限的安全主体添加到此角色。

- 2. 为用户表创建一个新架构。将所有用户表移动到此架构。

- 3. 将步骤 1 中创建的角色在步骤 2 中创建的新架构上授予 SELECT、REFERENCES、INSERT、UPDATE、DELETE 和 VIEW DEFINITION 权限。

- 4. 为视图、存储过程和函数创建第二个新架构。将步骤 1 中创建的角色在第二个架构上授予 CREATE TABLE 权限。

可以使用 CREATE SCHEMA 语句创建新架构。可以通过执行以下步骤在 SQL Server Management Studio 中创建新架构：

- 1. 展开要在其中创建架构的用户数据库下的 Security 节点。

- 2. 右键单击 Schemas 节点，然后单击 New Schema。

- 3. 在 General 页面上，为架构提供名称和架构所有者。

- 4. 在 Permissions 页面上（如图 6-3 所示），为每个角色配置架构上的适当权限。

![](img/59f8a99a90772f125fba7c8bc5614a94_262_0.png)

图 6-3 架构权限

可以使用 ALTER SCHEMA Transact-SQL 语句在同一数据库的架构之间移动可保护对象。例如，要将 Engines 表从 dbo 架构移动到 Lockdown 架构，请执行以下语句：

```
ALTER SCHEMA Lockdown TRANSFER dbo.Engines;
```

### 更多信息 使用架构保护数据库对象
可以在 http://msdn.microsoft.com/en-us/library/dd283095(SQL.100).aspx 上了解有关使用架构保护数据库对象的更多信息。

## 确定有效权限

可以使用 HAS_PERMS_BY_NAME 函数确定特定主体在某个可保护对象上的有效权限。有效权限可以是以下之一：

- 权限直接授予安全主体。
- 权限授予安全主体所属的角色。
- 权限由安全主体持有的更高级别权限隐含。
- 权限未直接或通过角色成员身份间接拒绝给主体。

如果主体在可保护对象上具有有效权限，HAS_PERMS_BY_NAME 函数返回结果 1；如果主体在可保护对象上没有有效权限，则返回 0。如果权限或可保护对象类均无效，则该函数返回 NULL。HAS_PERMS_BY_NAME 函数在当前主体的上下文中运行。要使用 HAS_PERMS_BY_NAME 函数确定另一个安全主体的有效权限，调用者必须对该安全主体具有 IMPERSONATE 权限。

### 更多信息 HAS_PERMS_BY_NAME
可以在 http://msdn.microsoft.com/en-us/library/ms189802.aspx 上了解有关 HAS_PERMS_BY_NAME 函数的更多信息。

## 实践 配置数据库权限

在此实践中，您将配置数据库权限、架构和角色。

## 练习 1 创建架构、角色和权限

在此练习中，您将创建数据库对象，然后为其分配权限。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到默认实例。

- 2. 创建名为 Saturn 的新数据库。

- 3. 创建名为 Moon_Table_Editors 的新角色。

- 4. 在默认位置创建三个表，名为 Mimas、Tethys 和 Hyperion。

- 5. 创建名为 Orbits 的新架构。

- 6. 将 Moon_Table_Editors 角色在 Orbits 架构上授予 SELECT、REFERENCES、INSERT、UPDATE、DELETE 和 VIEW DEFINITION 权限。

## 练习 2 使用 Transact-SQL 修改权限

在此练习中，您将使用 Transact-SQL 在 Orbits 架构上配置其他权限。要完成此练习，请执行以下步骤：

- 1. 使用 Transact-SQL 将 Moon_Table_Editors 角色在 Orbits 架构上配置为仅具有 SELECT 和 REFERENCES 权限。

- 2. 使用 Transact-SQL 创建名为 Moon_Table_Designers 的新角色。

- 3. 使用 Transact-SQL 为 Moon_Table_Designers 分配在 Orbits 架构中创建新表的能力，但确保它们无法在 Saturn 数据库的其他架构中创建表。

## 课程总结

- 可保护对象是可以为其分配权限的项目。可保护对象可以包含在其他可保护对象中。
- 范围是一个容器。在范围级别分配的权限由该范围内的对象继承。
- GRANT、DENY 和 REVOKE 语句用于管理对象上的权限。
- 角色使您能够简化权限管理。将权限分配给角色，然后将主体添加到角色。
- 固定数据库角色具有固定权限。灵活数据库角色使您能够分配自定义权限。
- 架构使您能够收集对象以简化分配权限的过程。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

- 1. 如果要允许数据库用户查看表中的信息，必须在表上分配哪种权限？
     A. REFERENCE
     B. INSERT
     C. UPDATE
     D. SELECT

- 2. 您希望在表上配置权限，以便数据库角色的成员可以将数据插入表中，但不能更改该表中的现有数据。应该分配以下哪种权限？
     A. REFERENCE
     B. INSERT
     C. RECEIVE
     D. UPDATE





- 3. 以下哪个 Transact-SQL 语句从 Person.Address 表中删除 Sydney_Users 角色的 INSERT 权限？
  - A. GRANT INSERT ON [Person].[Address] TO [Sydney_Users]
  - B. GRANT SELECT ON [Person].[Address] TO [Sydney_Users]
  - C. DENY INSERT ON [Person].[Address] TO [Sydney_Users]
  - D. REVOKE INSERT ON [Person].[Address] TO [Sydney_Users]

- 4. 应将安全主体添加到哪个固定数据库角色，以确保他或她无法添加、修改或删除数据库中用户表存储的任何数据？
  - A. db_datawriter
  - B. db_denydatawriter
  - C. db_denydatareader
  - D. db_owner

### 第 2 课：排查 SQL Server 安全问题

排查 SQL Server 安全问题涉及确保为实例或数据库配置的安全设置与该实例或数据库的安全要求相匹配。在本课中，你将学习如何配置身份验证的安全设置，并了解可用于解决 SQL Server 安全问题的目录视图和 Transact-SQL 语句。

完成本课后，你将能够：

- 排查身份验证问题。
- 排查证书和密钥问题。
- 排查终结点问题。

预计课程时间：60 分钟

### 排查身份验证问题

最常见的身份验证问题是安全主体无法访问数据库引擎实例（对于包含的数据库，则是特定数据库），原因是密码被遗忘。必须重置遗忘的密码，这通常由服务台呼叫触发。

启用 SQL Server 身份验证后，组策略控制账户被锁定的时间、触发锁定所需的失败登录次数以及登录必须发生的持续时间以触发锁定。这些因素取决于以下三个组策略项的配置，位于 Computer Configuration\Policies\Windows Settings\Security Settings\Account Policies\Account Lockout Policy 组策略节点中：

- **账户锁定持续时间** 账户被锁定的时间长度
- **账户锁定阈值** 触发锁定所必须发生的失败登录次数
- **重置账户锁定计数器后** 失败登录必须发生的持续时间以触发锁定

Active Directory 的默认配置未定义账户锁定策略。

如果某些连接可以建立而其他连接无法建立，请检查登录属性的“状态”页面（如图 6-4 所示），以验证以下内容：

- 登录是否有权限连接到数据库引擎？
- 登录是否已禁用？
- 如果登录使用 SQL Server 身份验证，登录是否已被锁定？

![](img/59f8a99a90772f125fba7c8bc5614a94_267_0.png)

**图 6-4 检查登录状态**

可以查询 sys.server_principals 目录视图以确定登录是否已禁用。

可以将 ALTER LOGIN Transact-SQL 语句与 MUST_CHANGE 参数结合使用，以强制在下次使用 SQL Server 身份验证登录连接到数据库引擎实例时更改密码。可以将 ALTER LOGIN Transact-SQL 语句与 UNLOCK 参数结合使用，以解锁被锁定的 SQL Server 身份验证登录。

> **更多信息 ALTER LOGIN**
> 可以在 http://msdn.microsoft.com/en-us/library/ms189828.aspx 上了解有关 ALTER LOGIN 语句的更多信息。

### 使用身份验证模式

SQL Server 2012 支持两种身份验证模式：Windows 身份验证模式和混合身份验证模式。启用 Windows 身份验证模式时（如图 6-5 所示），SQL Server 身份验证被禁用且不可用。如果启用混合身份验证模式，则同时使用两种身份验证形式。如果在安装过程中选择启用混合身份验证模式，必须为内置的 SQL Server 系统管理员帐户 sa 提供强密码。如果选择 Windows 身份验证模式，则会创建 sa 帐户但将其禁用。如果选择切换到混合模式并启用 sa 帐户，还必须为该帐户配置强密码。

![](img/59f8a99a90772f125fba7c8bc5614a94_268_0.png)

图 6-5 Windows 身份验证模式

**更多信息 身份验证模式**

可以在 http://msdn.microsoft.com/en-us/library/ms144284.aspx 上了解有关身份验证模式的更多信息。

**快速检查**

- 可以使用哪个 Transact-SQL 语句来解锁被锁定的登录？

**快速检查答案**

- 使用 ALTER LOGIN 语句来解锁被锁定的登录。

### 解决客户端连接问题

在某些情况下，身份验证问题与登录名和密码无关，而是由客户端无法连接到命名实例引起的，原因是 SQL Server Browser 服务已禁用或已停止（如图 6-6 所示）。浏览器服务可帮助客户端连接到未使用固定端口的实例。可以通过确保 SQL Server Browser 服务正在运行来解决此问题。

![](img/59f8a99a90772f125fba7c8bc5614a94_269_0.png)

图 6-6 浏览器服务

### 排查证书和密钥问题

与密钥相关的问题的常见原因是用于密钥生成的证书可能已过期。还必须确保定期备份密钥和证书，因为如果密钥或证书损坏，加密数据将无法恢复。可以使用以下安全目录视图查看实例和数据库级别的证书和密钥信息：

- **sys.asymmetric_keys** 提供有关每个非对称密钥的信息，包括密钥的加密方式、私钥的加密方式、密钥长度以及使用的算法。
- **sys.certificates** 提供数据库中每个证书的信息，包括证书名称、私钥的加密方式、证书序列号、证书登录安全标识符 (SID)、证书过期时间以及上次备份私钥的日期。
- **sys.key_encryptions** 提供在使用带有 ENCRYPTION BY 参数的 CREATE SYMMETRIC KEY 语句时指定的每个对称加密的信息。选项包括通过对称密钥、密码、证书、非对称密钥和主密钥进行加密。
- **sys.symmetric_keys** 提供使用 CREATE SYMMETRIC KEY 语句创建的每个对称密钥的信息，包括拥有该密钥的数据库主体、密钥长度和密钥生成算法。

### 排查终结点问题

排查终结点问题的第一步是了解导致必须解决的问题的终结点的精确配置。可以查询以下目录视图，以了解有关数据库引擎实例上配置的终结点的更多配置信息：

- **sys.database_mirroring_endpoints** 提供用于数据库镜像和 AlwaysOn 可用性组的终结点的信息。可以使用此目录视图确定连接身份验证类型以及用于保护终结点的任何证书的属性。
- **sys.endpoints** 提供实例上创建的每个终结点的信息。包括终结点协议、有效负载类型和终结点状态的信息。
- **sys.http_endpoints** 提供使用 HTTP 协议的每个终结点的信息。使你能够确定是否正在使用安全套接字层 (SSL) 以及为终结点配置的身份验证方法类型。
- **sys.service_broker_endpoints** 提供服务代理终结点的信息，包括身份验证配置、加密算法以及用于身份验证的任何证书的标识符。
- **sys.tcp_endpoints** 提供系统中 TCP 终结点的信息，包括端口号、IP 地址以及端口是否为动态端口。

**更多信息 终结点目录视图**

可以在 http://msdn.microsoft.com/en-us/library/ms180076.aspx 上了解有关终结点目录视图的更多信息。

排查安全终结点时，可能需要更改身份验证或加密设置。终结点也可能处于停止状态。可以使用 ALTER ENDPOINT Transact-SQL 语句配置现有终结点。例如：

- 若要启动已停止的终结点，请使用带有 STATE 参数的 ALTER ENDPOINT 语句。
- 可以使用带有 AUTHENTICATION 参数的 ALTER ENDPOINT 语句更改终结点身份验证。
- 可以使用带有 ENCRYPTION 参数的 ALTER ENDPOINT 语句启用、禁用或要求加密。





> **更多信息 ALTER ENDPOINT**
> 可以在 http://technet.microsoft.com/en-us/library/ms186332.aspx 上了解有关 ALTER ENDPOINT 语句的详细信息。

如果在终结点之间建立连接时出现问题，请使用 GRANT 语句向 LOGIN 授予终结点上的权限。例如，要允许登录名连接到终结点，请在终结点上授予 CONNECT 权限。在配置终结点权限时，必须确保远程实例具有某种方式与本地实例进行身份验证。如果两个实例都是同一域的成员，可以通过使用经过 Windows 身份验证的登录名来实现此目的。还可以使用证书对终结点进行身份验证。

> **注意 证书过期**
> 如果由证书身份验证的终结点突然停止工作，请检查用于对终结点进行身份验证的证书是否已过期。

使用 ALTER AUTHORIZATION Transact-SQL 语句更改终结点的所有权。终结点必须由登录名拥有，并且必须在终结点上拥有 TAKE OWNERSHIP 权限才能更改终结点的所有权。如果将终结点的所有权设置为与用于执行操作的登录名不同的登录名，则需要对要向其分配权限的登录名拥有 IMPERSONATE 权限。

> **更多信息 ALTER AUTHORIZATION**
> 可以在 http://technet.microsoft.com/en-us/library/ms187359.aspx 上了解有关 ALTER AUTHORIZATION 语句的详细信息。

## 使用安全目录视图

可以使用安全目录视图查看服务器和数据库安全性的属性。SQL Server 提供以下目录视图，用于在数据库引擎实例级别查看安全信息。要使用这些视图，安全主体必须拥有 VIEW SERVER STATE 权限：

- sys.server_permissions 提供有关在数据库引擎实例级别配置的权限的信息
- sys.server_principals 提供有关服务器级主体的信息，包括主体类型、主体是否禁用、创建日期和修改日期
- sys.server_role_members 提供有关角色成员身份的信息
- sys.sql_logins 提供有关登录名是否受密码策略约束以及是否配置了过期日期的信息

- sys.system_components_surface_area_configuration 提供有关可通过表面区域配置启用或禁用的每个可执行系统对象的信息

可以使用以下目录视图了解单个数据库级别的安全配置。要使用这些视图，安全主体必须拥有 VIEW DATABASE STATE 权限：

- sys.database_permissions 提供有关数据库级别权限的信息
- sys.database_principals 提供有关主体类型的信息，包括身份验证类型（实例、数据库或 Windows）和创建日期
- sys.database_role_members 提供有关数据库级别角色成员身份的信息
- sys.master_key_passwords 提供有关数据库主密钥密码的信息，包括主密钥密码关联的凭据

> **更多信息 安全目录视图**
> 可以在 http://technet.microsoft.com/en-us/library/ms178542.aspx 上了解有关安全目录视图的详细信息。

## 实践 排查安全性

在此实践中，将查看 AdventureWorks2012 数据库的安全设置。

### 练习 1 查看权限和安全设置

在此练习中，将查看权限和安全设置。要完成此练习，请执行以下步骤：

- 1. 查看分配给 AdventureWorks2012 数据库中 Person、Production 和 Purchasing 架构的权限。
- 2. 查询 sys.database_permissions 目录视图，以确定分配给 AdventureWorks2012 数据库的权限。
- 3. 查询 AdventureWorks2012 数据库的 sys.database_principals 目录视图，以确定此数据库的数据库级别安全主体。

## 课程摘要

- 组策略项确定帐户锁定设置。
- ALTER LOGIN Transact-SQL 语句可以解锁被锁定的 SQL Server 身份验证登录名，并强制更改密码。
- Windows 身份验证模式禁用 SQL Server 身份验证模式。混合身份验证模式同时使用 Windows 身份验证和 SQL Server 身份验证。
- 排查基于证书的安全性时，请验证证书的过期日期。使用 sys.certificates 目录视图查看证书属性。
- 使用 sys.endpoints 目录视图查看终结点信息。
- 使用 sys.server_principals 目录视图确定主体是否已禁用。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的原因说明。

- 1. 您在单个主机服务器上配置了默认、ALPHA、BETA、GAMMA 和 DELTA 实例，以便用户可以使用其 Active Directory 域证书进行连接。今天早上，用户可以连接到默认实例，但报告无法连接到 ALPHA、BETA、GAMMA 和 DELTA 实例。在尝试解决此问题时，应执行以下哪项操作？
  - A. 将默认实例配置为使用混合身份验证。
  - B. 在默认实例上启动 SQL Server Agent 服务。
  - C. 启动 SQL Server Browser 服务。
  - D. 重启默认实例上的 SQL Server 服务。

- 2. 财务部门的一位同事无法连接到数据库引擎，尽管财务部门的其他员工可以连接。您怀疑该用户的登录名已被禁用。可以查询以下哪个目录视图来确定是否是这种情况？
  - A. sys.sql_logins
  - B. sys.server_permissions
  - C. sys.server_principals
  - D. sys.server_role_members

- 3. 您正在确定实例上哪些 SQL Server 身份验证登录名未配置密码过期日期。可以查询以下哪个 SQL 目录视图来做出此确定？
  - A. sys.server_permissions
  - B. sys.sql_logins
  - C. sys.server_role_members
  - D. sys.server_principals

- 4. 您正在解决数据库用户遇到的问题。必须确定使用的是实例、数据库还是 Windows 身份验证。可以查询以下哪个安全目录视图来确定此信息？
  - A. sys.database_principals
  - B. sys.database_permissions
  - C. sys.server_principals
  - D. sys.sql_logins

### 第 3 课：审核 SQL Server 实例

审核使您能够跟踪 SQL Server 实例上的活动。这可以简单到确定哪个安全主体更新了表，或哪个管理员更改了重要权限。

- 完成本课后，您将能够：
  - 配置服务器审核。
  - 跟踪对象修改。
  - 监视提升的权限。
  - 审核未隔离的连接尝试。
  - 创建、维护和监视基于策略的管理。

- 预计课程时间：60 分钟

## 使用 SQL Server 审核

SQL Server 审核使您能够在实例和数据库级别配置复杂的审核。SQL Server 审核将审核结果转发到目标，该目标可以是主机计算机上的平面文件，也可以是 Windows 安全或 Windows 应用程序事件日志。在安全日志和应用程序日志之间进行选择时，请记住，对安全日志的访问仅限于拥有相应权限的用户，这些用户通常是主机计算机上本地管理员组的成员。应用程序日志可以由任何经过身份验证的用户写入和读取，具体存在的安全风险取决于您正在审核的操作类型。只有 SQL Server 2012 Enterprise 版在生产环境中支持数据库级别审核。

如果要将 Windows 安全日志用作目标，必须执行以下步骤：

- 将 SQL Server 服务帐户添加到“生成安全审核”策略。该策略位于“计算机配置\策略\Windows 设置\安全设置\本地策略\用户权限分配”组策略节点。Network Service、Local System 和 Local Service 帐户默认拥有此权限。此策略如图 6-7 所示。
- 为“成功”和“失败”配置“审核对象访问”策略。该策略位于“计算机配置\策略\Windows 设置\安全设置\本地策略\审核策略”组策略节点。





![](img/59f8a99a90772f125fba7c8bc5614a94_276_0.png)

图 6-7 生成安全审计策略

使用文件作为目标时，执行以下步骤：

1. 为 SQL Server 服务帐户配置对文件的读取和写入权限。
2. 分配了审计管理员角色的用户需要对文件具有读取和写入权限。
3. 分配了审计读取者角色的用户必须对文件具有读取权限。

Microsoft 建议将审计数据发送到与正在审计的实例分离的实例，以最大限度地降低被审计实例的管理员篡改结果的可能性。配置目标实例，使只有审计管理员和审计读取者可以访问。审计最重要的功能之一是提供管理员活动的记录。通过使用单独的实例，可以最大限度地降低重要数据库引擎实例的管理员篡改审计数据的可能性。

### 更多信息 SQL SERVER AUDIT
有关使用 SQL Server Audit 的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/cc280386(SQL.110).aspx。

## 创建服务器审计

在可以在实例或数据库级别创建审计规范之前，必须先创建服务器审计，这涉及指定以下项目：

- 审计名称 服务器审计的名称。
- 队列延迟 在必须处理审计操作之前的延迟时间（以毫秒为单位）。默认值为 1,000 毫秒。

### 审计日志失败时
发生审计日志失败时要执行的操作。选项包括：操作继续、关闭数据库引擎实例，或者审计简单失败且不写入任何事件。

### 审计目标
启用指定应用程序日志、安全日志或文件目标。如果指定文件目标，则必须指定文件路径、最大文件数和最大文件大小。

若要创建服务器审计，请执行以下步骤：

1. 在 SQL Server Management Studio 中，右键单击“安全”节点下的“审计”节点，然后选择“新建审计”。这将打开“创建审计”对话框。

2. 在“创建审计”对话框中（如图 6-8 所示），指定审计的设置。

![](img/59f8a99a90772f125fba7c8bc5614a94_277_0.png)

可以使用 CREATE SERVER AUDIT Transact-SQL 语句创建服务器审计。

例如，若要创建名为 BETA-AUDIT、将事件写入应用程序日志、队列延迟为 1,000 毫秒，并在审计失败时关闭数据库引擎实例的服务器审计，请从 MASTER 数据库执行以下 Transact-SQL 语句：

```
CREATE SERVER AUDIT [BETA-AUDIT]
TO APPLICATION_LOG
WITH
( QUEUE_DELAY = 1000
,ON_FAILURE = SHUTDOWN
)
```

可以通过右键单击审计并选择“启用”来启用审计。
如果“审计日志失败”选项设置为“关闭”，审计失败将导致数据库引擎实例关闭。实例关闭后，除非使用 -f 选项从命令行启动，否则数据库引擎实例可能无法启动，该选项允许你替代由审计触发的关闭。你还可以以单用户模式启动由 SQL Server Audit 关闭的实例。这是因为，在单用户模式下，配置了关闭选项的服务器审计的行为就像你设置了“继续”选项一样。以这种方式绕过审计时，数据库引擎会将 MSG_AUDIT_SHUTDOWN_BYPASSED 消息写入错误日志。

### 更多信息 CREATE SERVER AUDIT
有关 CREATE SERVER AUDIT 语句的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/cc280448.aspx。

## SQL Server 审计操作组和操作

创建服务器审计规范（如图 6-9 所示）或数据库审计规范时，需选择操作组和操作，它们决定 SQL Server Audit 记录的操作类型。

![](img/59f8a99a90772f125fba7c8bc5614a94_278_0.png)

图 6-9 服务器级审计操作类型

配置服务器审计规范时，可从以下选项中选择：

- **APPLICATION_ROLE_CHANGE_PASSWORD_GROUP** 审计应用程序角色密码更改。
- **AUDIT_CHANGE_GROUP** 审计审计规范的创建和修改。
- **BACKUP_RESTORE_GROUP** 审计备份和还原操作。
- **BROKER_LOGIN_GROUP** 审计服务代理传输安全操作。
- **DATABASE_CHANGE_GROUP** 审计数据库的创建、修改或删除。
- **DATABASE_LOGOUT_GROUP** 审计包含数据库用户的注销。
- **DATABASE_MIRRORING_LOGIN_GROUP** 审计数据库镜像传输安全。
- **DATABASE_OBJECT_ACCESS_GROUP** 审计数据库访问。此类型可能会导致审计记录很大。
- **DATABASE_OBJECT_CHANGE_GROUP** 审计用于数据库对象的 CREATE、ALTER 或 DROP 语句。
- **DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP** 审计数据库内对象所有权更改。
- **DATABASE_OBJECT_PERMISSION_CHANGE_GROUP** 审计数据库内权限更改。
- **DATABASE_OPERATION_GROUP** 审计数据库检查点和订阅操作。
- **DATABASE_OWNERSHIP_CHANGE_GROUP** 审计使用 ALTER AUTHORIZATION 语句修改数据库所有权。
- **DATABASE_PERMISSION_CHANGE_GROUP** 审计使用 GRANT、REVOKE 或 DENY 语句修改数据库权限。
- **DATABASE_PRINCIPAL_CHANGE_GROUP** 审计数据库安全主体的创建、删除和修改。
- **DATABASE_PRINCIPAL_IMPERSONATION_GROUP** 审计使用 EXECUTE AS 或 SETPRINCIPAL 语句。
- **DATABASE_ROLE_MEMBER_CHANGE_GROUP** 审计数据库角色的修改。
- **DBCC_GROUP** 审计 DBCC 命令的使用。
- **FAILED_DATABASE_AUTHENTICATION_GROUP** 审计包含数据库的身份验证失败。
- **FAILED_LOGIN_GROUP** 审计实例身份验证失败。
- **FULLTEXT_GROUP** 审计全文本事件。
- **LOGIN_CHANGE_PASSWORD_GROUP** 审计登录密码更改。
- **LOGOUT_GROUP** 审计实例级别的注销。
- **SCHEMA_OBJECT_ACCESS_GROUP** 审计架构内对象权限的使用。
- **SCHEMA_OBJECT_CHANGE_GROUP** 审计实例中任何数据库的任何架构上的 CREATE、ALTER 或 DROP 操作。
- **SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP** 审计实例中任何数据库的任何架构上的任何架构对象的所有权更改。
- **SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP** 审计实例中任何数据库的任何架构上的任何架构对象的权限更改。
- **SERVER_OBJECT_CHANGE_GROUP** 审计服务器对象的创建、更改或删除。
- **SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP** 审计任何服务器对象的所有权更改。
- **SERVER_OBJECT_PERMISSION_CHANGE_GROUP** 审计任何服务器对象的权限更改。
- **SERVER_OPERATION_GROUP** 审计服务器级别的设置、资源、外部访问或授权的修改。
- **SERVER_PERMISSION_CHANGE_GROUP** 审计服务器级别的权限分配。
- **SERVER_PRINCIPAL_CHANGE_GROUP** 审计服务器主体的创建、修改或删除。
- **SERVER_PRINCIPAL_IMPERSONATION_GROUP** 审计服务器级别的 EXECUTE AS 语句的使用。
- **SERVER_ROLE_MEMBER_CHANGE_GROUP** 审计固定服务器角色的更改。
- **SERVER_STATE_CHANGE_GROUP** 审计 SQL Server 服务的更改。
- **SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP** 审计成功的包含数据库身份验证。
- **SUCCESSFUL_LOGIN_GROUP** 审计成功的实例登录。
- **TRACE_CHANGE_GROUP** 审计 ALTER TRACE 权限的使用。
- **USER_CHANGE_PASSWORD_GROUP** 审计包含数据库用户的密码更改。
- **USER_DEFINED_AUDIT_GROUP** 审计由 sp_audit_write Transact-SQL 语句生成的事件。

如果使用的是 SQL Server 2012 Enterprise 版，还可以在数据库级别配置审计规范。这样做的优势在于，可以针对特定数据库配置审计，而不是针对所有数据库配置审计。如果在实例级别配置某些审计操作组，SQL Server 会记录对所有数据库（而不仅仅是特定数据库）执行的操作。可以同时将审计操作组和审计操作与数据库



审核规范。在创建数据库级审核规范时，可以使用以下审核操作组：

- **APPLICATION_ROLE_CHANGE_PASSWORD_GROUP** 审核应用程序角色密码的修改。
- **AUDIT_CHANGE_GROUP** 审核数据库审核规范的修改。
- **BACKUP_RESTORE_GROUP** 审核备份和还原操作。
- **DATABASE_CHANGE_GROUP** 审核数据库的创建、更改或删除。
- **DATABASE_LOGOUT_GROUP** 审核包含的数据库用户注销。
- **DATABASE_OBJECT_ACCESS_GROUP** 审核数据库对象访问。
- **DATABASE_OBJECT_CHANGE_GROUP** 审核数据库对象的修改，包括使用 CREATE、ALTER 和 DROP 语句。
- **DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP** 审核数据库对象所有权的修改。
- **DATABASE_OBJECT_PERMISSION_CHANGE_GROUP** 审核数据库对象权限的修改。
- **DATABASE_OPERATION_GROUP** 审核数据库操作，包括检查点和订阅查询。
- **DATABASE_OWNERSHIP_CHANGE_GROUP** 审核数据库所有权的修改。
- **DATABASE_PERMISSION_CHANGE_GROUP** 审核数据库权限的修改。
- **DATABASE_PRINCIPAL_CHANGE_GROUP** 审核数据库主体的修改。
- **DATABASE_PRINCIPAL_IMPERSONATION_GROUP** 审核使用 EXECUTE AS 或 SETUSER 语句。
- **DATABASE_ROLE_MEMBER_CHANGE_GROUP** 审核数据库角色的修改。
- **DBCC_GROUP** 审核使用 DBCC 命令。
- **FAILED_DATABASE_AUTHENTICATION_GROUP** 审核包含的数据库用户登录失败。
- **SCHEMA_OBJECT_ACCESS_GROUP** 审核在架构中使用对象权限时的情况。
- **SCHEMA_OBJECT_CHANGE_GROUP** 审核架构上的 ALTER、CREATE 和 DROP 操作。
- **SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP** 审核架构所有权权限更改。
- **SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP** 审核架构对象权限更改。

- **SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP** 审核包含的数据库用户登录。
- **USER_CHANGE_PASSWORD_GROUP** 审核包含的数据库用户密码更改。
- **USER_DEFINED_AUDIT_GROUP** 审核使用 sp_audit_write Transact-SQL 语句。

还可以使用数据库审核规范直接审核数据库架构和架构对象上的特定操作。例如，可以使用数据库审核规范审核特定表上 UPDATE 语句的使用。创建数据库审核规范时，可以使用以下审核操作：

- **SELECT** 审核特定数据库架构和架构对象上 SELECT 的使用。
- **UPDATE** 审核特定数据库架构和架构对象上 UPDATE 的使用。
- **INSERT** 审核特定数据库架构和架构对象上 INSERT 的使用。
- **DELETE** 审核特定数据库架构和架构对象上 DELETE 的使用。
- **EXECUTE** 审核特定数据库架构和架构对象上 EXECUTE 的使用。
- **RECEIVE** 审核特定数据库架构和架构对象上 RECEIVE 的使用。
- **REFERENCES** 审核特定数据库架构和架构对象上 REFERENCES 的使用。

### 详细信息 审核操作组和操作
可以在 http://msdn.microsoft.com/en-us/library/cc280663.aspx 上了解有关 SQL Server 审核操作组和操作的更多信息。

## 创建服务器审核规范

只有在存在服务器审核后，才能创建服务器审核规范。使用 SQL Server 审核审核实例级别活动的一般过程包括以下步骤：

- 1. 验证是否存在服务器审核。
- 2. 创建映射到审核的服务器审核规范。
- 3. 启用审核规范。

若要在 SQL Server Management Studio 中创建服务器审核规范，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击“安全”节点下的“服务器审核规范”节点，然后选择“新建服务器审核规范”。
- 2. 在“创建服务器审核规范”对话框中（如图 6-10 所示），为服务器审核规范提供名称，并使用下拉列表选择要与规范一起使用的现有服务器审核。

![](img/59f8a99a90772f125fba7c8bc5614a94_283_0.png)

图 6-10 “创建服务器审核规范”对话框

- 3. 使用“审核操作类型”列表指定要审核的服务器级审核操作组。
- 4. 启用规范。

可以使用 CREATE SERVER AUDIT SPECIFICATION Transact-SQL 语句创建服务器审核规范。例如，若要创建名为 BETA-SPECIFICATION、使用 BETA-Audit 服务器审核并审核数据库创建、更改和删除操作的服务器规范，请执行以下语句：

```
CREATE SERVER AUDIT SPECIFICATION [BETA-SPECIFICATION]
FOR SERVER AUDIT [BETA-AUDIT]
ADD (DATABASE_CHANGE_GROUP)
```

如果必须修改现有服务器审核规范，可以使用 SQL Server Management Studio 或使用 ALTER SERVER AUDIT SPECIFICATION 语句编辑规范的属性。例如，若要将 DATABASE_LOGOUT_GROUP 服务器级审核操作组添加到前面示例中创建的 BETA-SPECIFICATION 组，请执行该语句：

```
ALTER SERVER AUDIT SPECIFICATION [BETA-SPECIFICATION]
ADD (DATABASE_LOGOUT_GROUP)
```

若要创建、更改或删除服务器审核或服务器审核规范，安全主体必须被分配 ALTER ANY SERVER AUDIT 或 CONTROL SERVER 权限。

## 快速检查

- 在创建服务器审核规范之前必须创建什么？

## 快速检查答案

- 必须先创建服务器审核，然后才能创建服务器审核规范。

## 创建数据库审核规范

数据库审核规范使您能够对特定数据库和对象进行有针对性的审核，而不是对实例上所有数据库中的特定类型对象进行更通用的审核。在创建数据库审核规范之前，必须存在服务器审核。

使用 SQL Server 审核审核数据库级别活动的一般过程包括执行几个步骤。若要使用 SQL Server Management Studio 创建数据库审核规范，请执行以下步骤：

- 1. 展开要为其创建数据库审核规范的数据库下的“安全”节点。
- 2. 右键单击“数据库审核规范”，然后选择“新建数据库审核规范”。
- 3. 在“创建数据库审核规范”对话框中，提供以下信息：
  - 名称：键入数据库审核规范名称。
  - 服务器审核：为该数据库审核规范选择现有服务器审核。
  - 审核操作：从要审核的审核操作组和审核操作中进行选择。还可以选择要审核的对象和要审核的主体。图 6-11 显示了一个记录特定表上 INSERT 操作的数据库审核规范。

![](img/59f8a99a90772f125fba7c8bc5614a94_285_0.png)

图 6-11 数据库审核规范

创建数据库审核规范的另一种方法是使用 CREATE DATABASE AUDIT SPECIFICATION Transact-SQL 语句。例如，若要创建名为 Audit_Spec_1、使用现有服务器审核 Srv_Audit_1 来审核 Paradigm 表上 Exemplar 角色成员的 INSERT 操作的数据库审核规范，请执行该语句：

```
CREATE DATABASE AUDIT SPECIFICATION [Audit_Spec_1]
FOR SERVER AUDIT [Srv_Audit_1]
ADD (INSERT ON OBJECT::[dbo].[Paradigm] BY [Exemplar])
```

可以通过右键单击数据库审核规范并选择“启用数据库审核规范”来启用它，也可以使用带有 WITH (STATE = ON) 参数的 ALTER DATABASE AUDIT SPECIFICATION 语句。

> **考试提示**
> 若要创建、更改或删除数据库审核规范，安全主体必须拥有连接到数据库的权限，并被分配 ALTER ANY DATABASE AUDIT 权限或数据库上的 ALTER 或 CONTROL 权限。

如果将带有数据库审核规范的数据库附加到具有不同审核规范的另一个实例，SQL Server 审核将不会记录审核事件，因为数据库审核规范将处于孤立状态。例如，您有一个审核规范



在 Hovercraft 数据库上。然后将 Hovercraft 数据库分离并重新附加到不同的实例。Hovercraft 数据库审核规范将处于孤立状态。可以通过以下两种方式之一解决孤立的审核规范：

- 如果实例中有现有的服务器审核，请使用 ALTER DATABASE AUDIT SPECIFICATION 语句将孤立的数据库审核规范连接到现有的服务器审核。

- 如果实例中没有现有的服务器审核，可以使用 CREATE SERVER AUDIT 语句并指定原始主机实例的服务器审核的 GUID。

如果对定义了数据库审核的数据库使用数据库镜像，必须确保以下事项：

- 镜像实例必须具有使用相同 GUID 的审核。这使数据库审核能够在镜像过程中写入审核记录。

- 如果使用基于文件的目标来记录审核事件，必须确保镜像实例上的 SQL Server 服务帐户对用作目标的文件具有读/写权限。

- 如果使用 Windows 事件日志目标，必须配置组策略，以便镜像实例上的 SQL Server 服务帐户有权访问事件日志。

更多信息 数据库审核规范
可以在 http://msdn.microsoft.com/en-us/library/cc280424.aspx 上了解有关创建数据库审核规范的详细信息。

## 查看 SQL Server 审核视图和函数

以下动态视图、目录视图和函数可用于查看审核配置信息：

- sys.dm_audit_actions 存储可与 SQL Server 审核配合使用的每个审核操作和每个审核操作组的信息

- sys.server_audits 使你可以查看实例上配置的每个 SQL Server 审核的信息

- sys.dm_server_audit_status 使你可以查看当前配置的审核的信息

- sys.server_audit_specifications 使你可以查看服务器审核的信息

- sys.server_audit_specifications_details 使你可以查看在服务器级别审核的操作的信息

- sys.database_audit_specifications 使你可以查看当前配置的数据库审核规范的信息

- sys.database_audit_specifications_details 使你可以查看在数据库级别审核的操作的信息

- fn_get_audit_file 使你可以查询基于文件的目标以获取审核信息

## 配置登录审核

可以在服务器属性对话框的安全页面上配置登录审核，如图 6-12 所示。可以配置以下选项：

- 无：禁用登录审核。

- 仅失败的登录：仅将失败的登录写入错误日志。

- 仅成功的登录：仅将成功的登录写入错误日志。

- 失败和成功的登录：将失败和成功的登录都写入错误日志。

![](img/59f8a99a90772f125fba7c8bc5614a94_287_0.png)

图 6-12 登录审核

> **更多信息 登录审核**
> 可以在 http://msdn.microsoft.com/en-us/library/ms175850.aspx 上了解有关登录审核的详细信息。

## 使用 c2 审核模式

c2 审核模式将实例配置为记录 c2 安全标准定义的对语句和对象的成功和失败访问尝试。可以通过服务器属性对话框中的启用 c2 审核跟踪选项配置 c2 审核模式，如图 6-13 所示。也可以使用以下 Transact-SQL 语句启用 c2 审核模式：

```
sp_configure "show advanced options", 1;
GO
RECONFIGURE;
GO
sp_configure "c2 audit mode", 1;
GO
RECONFIGURE;
GO
```

![](img/59f8a99a90772f125fba7c8bc5614a94_288_0.png)

图 6-13 c2 审核跟踪

c2 审核模式数据存储在默认实例数据目录中的文件中。数据库引擎在文件达到 200 MB 后会滚动该文件。数据库引擎将继续创建文件，直到托管数据目录的卷达到容量或禁用 c2 审核模式。c2 审核模式功能将在未来版本的 SQL Server 中删除，并已被通用标准认证取代。如果托管数据库引擎的卷已满且实例停止，则必须在主机卷上释放空间，然后通过使用 -f 或以单用户模式重新启动数据库引擎。

> **更多信息 c2 审核模式**
> 可以在 http://msdn.microsoft.com/en-us/library/ms187634.aspx 上了解有关 c2 审核模式的详细信息。

## 通用标准合规性

通用标准合规性取代了 c2 审核模式，并启用数据库引擎实例上的某些安全选项，包括登录审核信息。可以通过查询 sys.dm_exec_sessions 动态管理视图并在服务器属性对话框的安全页面上启用通用标准合规性来访问此登录信息。也可以通过执行以下 Transact-SQL 语句启用通用标准合规性：

```
sp_configure "show advanced options", 1;
GO
RECONFIGURE;
GO
sp_configure "common criteria compliance enabled", 1;
GO
RECONFIGURE;
GO
```

> **更多信息 通用标准合规性**
> 可以在 http://msdn.microsoft.com/en-us/library/bb326650.aspx 上了解有关通用标准合规性的详细信息。

## 基于策略的管理

基于策略的管理为跨多个服务器管理多个实例提供了一种方法。可以使用基于策略的管理来管理实例、数据库以及备份设备等其他对象。可以使用策略强制实施配置标准，例如阻止任何人在数据库上启用自动收缩和自动关闭。

使用以下对象配置基于策略的管理：

- **Facet** 可配置的属性集合。

- **Condition** 可为属性配置的设置。可用条件取决于 Facet 的属性。

- **Policy** 应强制实施的条件。阻止在数据库上启用自动收缩可以是一项策略；阻止在数据库上启用自动关闭可以是另一项策略。

- **Category** 应一起强制实施的类别集合，例如阻止自动收缩和阻止自动关闭策略。

- **Target** 定义策略应用范围。它可以包括实例、数据库或数据库对象。

可以通过执行以下一般步骤创建策略：

- 1. 在 SQL Server Management Studio 中，在管理节点下，选择包含要配置的属性的基于策略的管理 Facet。在配置阻止自动收缩的策略时，选择数据库 Facet。

- 2. 右键单击 Facet，然后选择新建条件。例如，图 6-14 显示了为自动收缩创建新条件的过程。

![](img/59f8a99a90772f125fba7c8bc5614a94_290_0.png)

图 6-14 创建自动收缩条件

- 3. 通过右键单击策略节点并单击新建策略，定义包含该条件的策略。在创建新策略对话框中（如图 6-15 所示），添加检查条件、一组目标、评估模式和服务器限制。可以按计划按需执行评估。服务器限制使你可以限制策略的范围。

![](img/59f8a99a90772f125fba7c8bc5614a94_291_0.png)

图 6-15 创建新策略对话框

## 考试提示

有一个名为数据库自动收缩的现有策略，可以使用它而不是创建自己的策略。

若要使用基于策略的管理，安全主体必须是 msdb 数据库中 PolicyAdministratorRole 数据库角色的成员。策略信息存储在 msdb 数据库中，在对基于策略的管理配置进行重大更改后，应备份此数据库。

可以使用导入和导出功能在实例之间传输策略。还可以配置中央管理服务器，使一个实例上的策略直接应用于其他实例。可以通过执行以下步骤指定中央管理服务器：

- 1. 在 SQL Server Management Studio 的视图菜单中，单击注册的服务器。

- 2. 右键单击中央管理服务器节点，然后选择注册中央管理服务器。

- 3. 在新建服务器注册对话框中（如图 6-16 所示），指定将充当中央管理服务器的实例的名称。单击测试以验证连接，然后单击保存。





![](img/59f8a99a90772f125fba7c8bc5614a94_292_0.png)

图 6-16 集中管理服务器

要注册从属服务器，请右键单击集中管理服务器，然后单击“新服务器注册”。输入将充当集中管理服务器从属服务器的服务器详细信息。你还可以创建新的服务器组，服务器组是从属服务器的集合。你可以通过右键单击集中管理服务器并选择“新查询”来针对从属服务器执行查询。

你评估策略以确定对象是否符合这些策略。例如，你可以评估与“自动收缩”设置相关的策略，以确定数据库是否配置了“自动收缩”选项。若要评估对象以确定其是否符合特定策略，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中右键单击该项，选择“策略”，然后单击“评估”。
- 2. 在“评估策略”对话框中（如图 6-17 所示），选择要评估的策略，然后单击“评估”。在“评估”页面上，你可以查看评估结果。

![](img/59f8a99a90772f125fba7c8bc5614a94_293_0.png)

图 6-17 “评估策略”对话框

你可以使用以下视图来发现有关基于策略的管理策略、表达式、条件、筛选器和组的信息：

- syspolicy_conditions 为实例上的每个基于策略的管理条件提供一行
- syspolicy_policies 为实例上的每个基于策略的管理策略提供一行
- syspolicy_policy_execution_history 列出执行策略的时间以及这些操作的结果
- syspolicy_policy_execution_history_details 提供策略执行的详细信息，包括目标和结果
- syspolicy_policy_group_subscriptions 为实例上的每个基于策略的管理订阅提供一行
- syspolicy_policy_categories 为实例上的每个基于策略的管理策略提供一行
- syspolicy_system_health_state 为每个基于策略的管理策略和目标查询表达式的组合提供一行

## 实践 配置 SQL Server 审核

在本实践中，你将配置 SQL Server 审核。

### 练习 1 为审核做准备

在本练习中，你将创建服务帐户、配置适当权限，并部署新实例以在其上执行审核任务。要完成本练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到 DC。
- 2. 创建名为 SQL-SVC-A、密码为 Pa$$w0rd 的新服务帐户。
- 3. 编辑 SQL-POLICY GPO 并配置以下设置：
  - 授予 SQL-SVC-A 用户帐户“以服务身份登录”权限。
  - 将 SQL-SVC-A 用户帐户添加到“生成安全审核”策略。
- 4. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A，并在命令提示符下运行 gpupdate /force。
- 5. 使用以下命令在 SQL-A 上安装名为 AUDITING 的新实例：

```
setup.exe /qs /ACTION=Install /FEATURES=SQLEngine /INSTANCENAME=AUDITING
/SQLSVCACCOUNT="CONTOSO\SQL-SVC-A" /SQLSVCPASSWORD="Pa$$w0rd" /
SQLSYSADMINACCOUNTS="Contoso\Kim_Akers" /AGTSVCACCOUNT="CONTOSO\SQL-SVC-A" /
AGTSVCPASSWORD="Pa$$w0rd" /IACCEPTSQLSERVERLICENSETERMS
```

### 练习 2 创建 SQL Server 审核

在本练习中，你将创建将审核事件写入安全日志的 SQL Server 审核。要完成本练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到 SQL-A\AUDITING。
- 2. 创建具有以下属性的审核：
  - 名称：ALPHA-AUDIT
  - 队列延迟：1000 毫秒
  - 审核日志失败时：继续
  - 审核目标：安全日志
- 3. 启用此服务器审核。

### 练习 3 创建服务器审核规范

在本练习中，你将创建服务器审核规范，然后测试审核规范并验证审核规范详细信息。要完成本练习，请执行以下步骤：

- 1. 配置跟踪数据库创建、删除和修改的服务器审核规范。
- 2. 启用此服务器审核规范。
- 3. 在 AUDITING 实例上创建名为 Hovercraft 的新数据库。
- 4. 检查安全日志以验证是否已记录数据库创建事件。
- 5. 查询以下视图以获取有关在练习 2 和 3 中创建的审核和审核规范的信息：
  - sys.server_audits
  - sys.server_audit_specifications
  - sys.server_audit_specification_detail

## 课程摘要

- SQL 审核使你能够跟踪实例或数据库级别上的特定操作。
- SQL 审核可以将审核数据写入 Windows 安全日志或 Windows 应用程序日志。审核数据也可以写入普通文件。
- 可以配置审核，以便在发生审核失败时关闭实例。
- 操作组和操作确定审核哪些活动。
- 只有在配置服务器审核后，才能创建服务器或数据库审核规范。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案，以及每个答案选项正确或错误的原因说明。

- 1. 你正在服务器 SYD-SQL-A 的默认实例上配置 Windows 安全日志作为审核目标。SQL Server 服务使用 contoso\SYD-SQL-SRV 帐户作为其服务帐户。SQL Server Agent 服务使用 contoso\SYD-SQL-AGT 帐户作为其服务帐户。为了实现此目标，你必须配置以下哪些策略？（每个正确答案都呈现完整解决方案的一部分。全部选出。）
  - A. 将 contoso\SYD-SQL-SRV 帐户添加到“生成安全审核”策略。
  - B. 将 contoso\SYD-SQL-AGT 帐户添加到“生成安全审核”策略。
  - C. 在“审核对象访问”策略上启用成功和失败审核。
  - D. 在“审核特权使用”策略上启用成功和失败审核。

- 2. 你必须在生产环境中执行数据库级别审核。以下哪个 SQL Server 版本支持此功能？
  - A. Enterprise
  - B. Business Intelligence
  - C. Standard
  - D. Web

- 3. 审核失败导致数据库引擎关闭。你可以采取哪些步骤来重新启动数据库引擎，以便修改服务器审核并解决问题？（每个正确答案都呈现完整解决方案。全部选出。）
  - A. 重新启动 SQL Server Agent 服务。
  - B. 使用 -f 选项启动 SQL Server。
  - C. 以单用户模式启动 SQL Server。
  - D. 重新启动 SQL Server Browser 服务。

- 4. 数据库引擎实例上未配置 SQL Server 审核。你将使用 SQL Server 审核来跟踪 Hovercraft 数据库中特定表上的插入活动。你不想跟踪实例上托管的任何其他用户数据库上的插入活动。你将使用以下哪些 Transact-SQL 语句来配置 SQL Server 审核以实现此目标？（每个正确答案都呈现完整解决方案。全部选出。）
  - A. CREATE SERVER AUDIT
  - B. CREATE SERVER AUDIT SPECIFICATION
  - C. CREATE DATABASE AUDIT SPECIFICATION
  - D. ALTER DATABASE AUDIT SPECIFICATION

## 案例场景

在以下案例场景中，你将应用所学的有关保护 SQL Server 2012 的知识。你可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：配置数据库权限

你正在为生产数据库开发权限。该数据库有两个架构，分别名为 Accounts 和 Manufacturing。该数据库有三个角色，分别名为 Finance、DataProtection 和 Engineering。

- 1. 你必须确保 Finance 角色中的主体可以添加和更改 Accounts 架构中表上的数据。为了实现此目标，你必须授予哪些权限？
- 2. DataProtection 角色的成员必须能够备份和恢复存储在 Protection 数据库中的数据。你必须为此角色分配哪些权限？
- 3. 如果 Engineering 角色的成员必须能够在架构中创建和删除表，则 Engineering 角色必须在 Manufacturing 架构上拥有哪个权限？

### 案例场景 2：排查安全问题

你正在审核子公司 SQL Server 2012 数据库的安全性。之前的数据库管理员实现了证书和非对称密钥用于数据库身份验证和授权。该数据库管理员已离职，你必须确定证书和密钥的属性，包括证书何时过期、私钥上次备份的时间以及生成非对称密钥时使用的密钥长度。考虑到这些要求，回答以下问题：

- 1. 你将查询哪个安全目录视图来确定数据库证书的过期日期？
- 2. 你将查询哪个安全目录视图来确定特定证书的私钥上次备份的时间？
- 3. 你将查询哪个安全目录视图来确定非对称密钥的密钥长度？

### 案例场景 3：在 Fabrikam 进行审核

你正在为托管在服务器 SYD-SQL-A 默认实例上的多个数据库配置审核。你正在与一位同事共同完成此配置。考虑到此情况，回答以下问题：

- 1. 你需要哪些权限才能创建数据库审核规范？
- 2. 你应该采取哪个步骤来确保 SYD-SQL-A 默认实例上同时记录成功和失败的审核？
- 3. 你想检查同事如何配置审核。你将查询哪个目录视图来确定数据库级别审核哪些操作？





## 建议做法

为帮助你成功掌握本章所介绍的考试目标，请完成以下任务。

## 管理数据库权限

在完成以下练习中的每个任务之前，列出你完成该任务所需的步骤。完成任务后，评估你预测必要步骤的准确性。

- Practice 1 在 SQL-A 默认实例的 Saturn 数据库中创建一个新架构。创建两个新的灵活角色。

- Practice 2 配置权限，使第一个角色的成员仅对新架构中的对象具有读取访问权限。配置权限，使第二个角色的成员可以对架构中的对象执行任何操作，但修改权限、创建新对象或删除现有对象除外。

## 排查安全性

在完成以下练习中的每个任务之前，列出你完成该任务所需的步骤。完成任务后，评估你预测必要步骤的准确性。

- Practice 1 在 SQL-A 的备用实例上创建名为 Pluto 的新数据库。创建一个证书、一个非对称密钥和一个对称密钥。查询相应的目录视图以确定每个对象的密钥属性。

- Practice 2 配置帐户锁定策略，以锁定任何在十分钟内连续三次输入错误密码的用户。

## 审核 SQL Server 实例

在完成以下练习中的每个任务之前，列出你完成该任务所需的步骤。完成任务后，评估你预测必要步骤的准确性。

- Practice 1 为 Hovercraft 数据库配置跟踪对象创建的数据库审核规范。

- Practice 2 在 Hovercraft 数据库中创建一个表，并验证 CREATE TABLE 事件是否已记录在安全性事件日志中。

## 答案

本节包含本章课程复习问题的答案和案例场景的解决方案。

## 第 1 课

- 1. 正确答案：D
  - A. 错误。REFERENCE 权限允许安全主体引用安全对象。
  - B. 正确。INSERT 权限允许安全主体向安全对象添加数据。
  - C. 错误。UPDATE 权限允许安全主体修改存储在可执行文件中的数据。
  - D. 正确。SELECT 权限允许安全主体查看存储在安全对象中的数据。

- 2. 正确答案：B
  - A. 错误。REFERENCE 权限允许安全主体引用安全对象。
  - B. 正确。INSERT 权限允许安全主体向安全对象添加数据。
  - C. 错误。RECEIVE 权限允许安全主体从服务 Broker 接收消息。
  - D. 错误。UPDATE 权限允许安全主体修改存储在可执行文件中的数据。

- 3. 正确答案：D
  - A. 错误。此语句授予 INSERT 权限，而不是撤销它。
  - B. 错误。此语句授予表上的 SELECT 权限。
  - C. 错误。此语句应用 DENY INSERT 权限，而不是撤销 INSERT 权限。
  - D. 正确。此语句撤销表上的 INSERT 权限。

- 4. 正确答案：B
  - A. 错误。此角色允许成员在数据库的用户表中添加、删除和更改数据。
  - B. 正确。此角色阻止成员添加、修改或删除存储在数据库用户表中的任何数据。
  - C. 错误。此角色阻止成员读取存储在数据库用户表中的数据。
  - D. 错误。此角色允许成员对数据库执行任何维护或配置活动。

## 第 2 课

- 1. 正确答案：C
  - A. 错误。客户端必须能够使用 Windows 身份验证成功连接到默认实例，因此无需配置混合身份验证来解决此问题。
  - B. 错误。未描述与默认实例上的 SQL Server Agent 服务相关的问题。启动此服务不会解决此问题。
  - C. 正确。如果 SQL Server Browser 服务未运行，客户端无法连接到不使用固定端口的命名实例。
  - D. 错误。未描述与默认实例上的 SQL Server 服务相关的问题。重启此服务不会解决此问题。

- 2. 正确答案：C
  - A. 错误。你可以使用 sys.sql_logins 目录视图来确定 SQL Server 身份验证登录名是否配置为使用密码策略并具有过期日期。你不能使用此目录视图来确定登录名是否已禁用。
  - B. 错误。sys.server_permissions 目录视图提供服务器级权限的信息。你不能使用此目录视图来确定登录名是否已禁用。
  - C. 正确。你可以查询 sys.server_principals 目录视图来确定登录名是否已禁用。
  - D. 错误。此目录视图提供角色成员资格的信息。你不能使用此目录视图来确定登录名是否已禁用。

- 3. 正确答案：B
  - A. 错误。sys.server_permissions 目录视图提供服务器级权限的信息。你不能使用此目录视图来确定 SQL Server 身份验证登录名是否配置了过期日期。
  - B. 正确。你可以使用 sys.sql_logins 目录视图来确定 SQL Server 身份验证登录名是否配置了过期日期。
  - C. 错误。sys.server_role_members 目录视图提供角色成员资格的信息。你不能使用此目录视图来确定 SQL Server 身份验证登录名是否配置了过期日期。
  - D. 错误。你不能使用 sys.server_principals 目录视图来确定 SQL Server 身份验证登录名是否配置了过期日期。

- 4. 正确答案：A
  - A. 正确。你可以查询 sys.database_principals 目录视图来确定数据库安全主体使用的身份验证类型。
  - B. 错误。你不能使用 sys.database_permissions 目录视图来确定数据库安全主体使用的身份验证类型。
  - C. 错误。你不能使用 sys.server_principals 目录视图来确定数据库安全主体使用的身份验证类型。
  - D. 错误。你不能使用 sys.sql_logins 目录视图来确定数据库安全主体使用的身份验证类型。

## 第 3 课

- 1. 正确答案：A 和 C
  - A. 正确。如果要使用本地安全日志作为目标，必须将 SQL Server 服务帐户添加到生成安全审核策略。
  - B. 错误。必须将 SQL Server 服务帐户，而不是代理帐户，添加到此策略。
  - C. 正确。在使用本地安全日志作为目标时，必须在审核对象访问策略上启用成功和失败审核。
  - D. 错误。在使用安全日志作为目标时，必须为审核对象访问策略启用成功和失败审核，但不包括审核特权使用策略。

- 2. 正确答案：A
  - A. 正确。只有 SQL Server 2012 企业版支持在生产环境中进行数据库级审核。
  - B. 错误。SQL Server 2012 商业智能版不支持在生产环境中进行数据库级审核。
  - C. 错误。SQL Server 2012 标准版不支持在生产环境中进行数据库级审核。
  - D. 错误。SQL Server 2012 Web 版不支持在生产环境中进行数据库级审核。

- 3. 正确答案：B 和 C
  - A. 错误。重启代理服务不会使你能够在审核失败导致关闭时解决服务器审核问题。
  - B. 正确。你可以使用 -f 选项重启数据库引擎，以便在审核失败导致关闭时解决服务器审核问题。
  - C. 正确。你可以以单用户模式重启数据库引擎，以解决审核失败导致关闭时的服务器审核问题。
  - D. 错误。重启浏览器服务不会使你能够在审核失败导致关闭时解决服务器审核问题。





## 4. 正确答案：A 和 C

- A. 正确。在创建数据库审核规范之前，必须先创建 SQL Server 审核。

- B. 错误。您不需要创建 SQL Server 审核规范。只有在数据库引擎实例级别而非特定数据库级别执行审核时，才需要创建 SQL Server 审核规范。

- C. 正确。创建 SQL Server 审核后，您可以创建数据库审核规范来跟踪特定数据库上的插入活动，而无需跟踪实例上托管的其他数据库上的相同活动。

- D. 错误。您仅使用 ALTER DATABASE AUDIT SPECIFICATION 语句来修改现有的数据库审核规范。因为不存在这样的审核规范，因此不应使用此语句。

## 案例场景 1

- 1. 他们需要 SELECT 权限来查看数据，INSERT 权限来添加数据，以及 UPDATE 权限来修改数据。

- 2. 备份权限授予备份可保护资源的权限。还原权限允许从备份恢复可保护资源。

- 3. 必须为他们分配 ALTER 权限，以便在架构中创建和删除表。

## 案例场景 2

- 1. 您可以查询 sys.certificates 目录视图以确定数据库证书的到期日期。

- 2. 您可以查询 sys.certificates 目录视图以确定证书私钥最近一次备份的日期。

- 3. 您可以查询 sys.asymmetric_keys 目录视图以确定非对称密钥的密钥长度。

## 案例场景 3

- 1. 您需要 ALTER ANY DATABASE AUDIT 权限，或者数据库上的 ALTER 或 CONTROL 权限。

- 2. 在实例级别配置登录审核。启用通用标准合规性和 C2 审核跟踪也可实现此目标。

- 3. 您可以查询 sys.database_audit_specifications_details 目录视图以了解数据库级别审核的详细信息。

## 镜像和复制

## 本章考试目标：

- 实现数据库镜像。
- 实现复制。

数据库镜像是提高数据库可用性的一种解决方案，如果主数据库不可用，镜像数据库可以充当替代。丢失的数据量以及主数据库与镜像数据库之间切换的自动化程度取决于镜像会话的配置。复制是在数据库服务器之间传输数据库数据和对象的方法。Microsoft SQL Server 2012 支持四种主要的复制方法，能够确定每种复制方法适用的情况是 70-462 考试的一部分。

## 本章课程：

- 课程 1：镜像数据库 280
- 课程 2：数据库复制 300

## 开始之前

要完成本章中的练习，请确保您已：

- 已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 已完成第 1 章“规划和安装 SQL Server 2012”至第 4 章“迁移、导入和导出”中课后练习概述的设置任务。

本章不需要其他配置。

### 课程 1：镜像数据库

数据库镜像是在另一个 SQL Server 实例上创建和维护数据库始终最新副本的过程。应用于主实例数据库的事务也会应用到镜像实例上的数据库。如果配置了带有见证实例的镜像会话，则在主实例不可用时，可以自动故障转移到镜像实例。

## 完成本课后，您将能够：

- 为镜像准备数据库。
- 镜像数据库。
- 配置高安全性和高性能模式。
- 配置带有见证服务器的自动故障转移。
- 从主实例执行到镜像实例的故障转移。
- 监视镜像数据库。

预计课程时间：60 分钟

## 数据库镜像

数据库镜像是提高数据库可用性的一种策略。数据库镜像是单个数据库的成对副本，托管在不同的 SQL Server 实例上。虽然可以在安装在同一主机上的实例之间使用镜像，但应使用独立主机，以确保在主机操作系统故障时镜像数据库仍然可用。

客户端与托管在主服务器上的数据库进行交互。配置镜像时，针对主数据库执行的每个插入、更新和删除操作都会通过一串活动事务日志在镜像数据库上重做，数据库引擎实例在收到这些日志后立即按顺序应用。

### 注意：镜像的未来

Microsoft 计划在未来版本的 SQL Server 中删除镜像。请计划实现 AlwaysOn 可用性组（您将在第 8 章“群集和 AlwaysOn”中了解），以实现当前通过数据库镜像实现的可用性目标。

根据镜像的配置方式，镜像实例以高安全性或高性能模式运行。

- 高安全性模式允许在不丢失已提交事务数据的情况下进行故障转移。使用高安全性模式时，可实现热备用。在高安全性模式下，事务在同步后在两个合作伙伴上提交。高安全性模式的缺点是事务延迟增加。如果存在见证服务器，可以使用此模式启用自动故障转移。

- 高性能模式允许发生故障转移，但可能会丢失数据。在高性能模式下，主实例不会等待镜像实例确认已接收日志记录。

> **考试提示**
>
> 您可以镜像实例上的部分或所有用户数据库。但是，只能镜像配置为使用完整恢复模型的数据库。数据库镜像仅支持单个主实例和单个镜像实例。

> **更多信息** 数据库镜像
>
> 有关数据库镜像的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms189852(SQL.110).aspx。

## 镜像先决条件

在创建新的镜像会话之前，请确保环境支持镜像。主实例、镜像实例和见证实例必须运行相同版本的 SQL Server。主实例和镜像实例必须运行相同版本，而见证实例只需运行支持见证功能的 SQL Server 版本。SQL Server 2012 中各版本的镜像支持情况如下：

- Enterprise 支持高性能、高安全性和见证模式
- Business Intelligence 支持高安全性和见证模式
- Standard 支持高安全性和见证模式
- Web 仅支持见证模式
- Express（所有版本）仅支持见证模式

SQL Server 2012 上的数据库镜像有以下限制：

- 只能镜像用户数据库。无法镜像 master、msdb、tempdb 或 model 数据库。
- 不能重命名镜像数据库。
- 不能为包含 FILESTREAM 文件组的数据库配置数据库镜像。不能在主服务器上创建 FILESTREAM 文件组。
- 镜像数据库不支持跨数据库和分布式事务。

主实例和镜像实例应托管在能够承受类似工作负载的服务器上。在部署带有自动故障转移的高安全性模式时，主实例和镜像实例的正常负载不应经常超过 50% 的 CPU 使用率，因为无法联系其他合作伙伴可能导致不必要的故障转移。

最佳做法是在主实例和镜像实例上使用相同的路径。如果主实例和镜像实例使用不同的路径，则在向数据库添加文件时可能需要暂停镜像。

> **更多信息** 镜像先决条件
>
> 有关镜像先决条件的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms366349(SQL.110).aspx。

## 完整恢复模型

在镜像数据库之前，必须将数据库配置为使用完整恢复模型。可以在数据库属性对话框的“选项”页上查看数据库的恢复模型，如图 7-1 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_307_0.png)

图 7-1 镜像需要完整恢复模型

可以使用带有 SET RECOVERY 选项的 ALTER DATABASE 语句配置恢复模型。例如，要将 EXEMPLAR 数据库配置为使用 FULL 恢复模型，请执行以下 Transact-SQL 语句：

```
USE MASTER;
ALTER DATABASE Exemplar SET RECOVERY FULL;
```





## 使用 NO RECOVERY 进行恢复

在开始镜像会话之前，必须在镜像实例上使用 NO RECOVERY 选项还原数据库。为此，需要镜像数据库的完整备份。可以使用 SQL Server Management Studio（如图 7-2 所示）创建完整备份，也可以使用 BACKUP DATABASE Transact-SQL 语句。

![](img/59f8a99a90772f125fba7c8bc5614a94_308_0.png)

**图 7-2** 完整数据库备份

例如，要将 AdventureMirror 数据库完整备份到 c:\backup\adventuremirror.bak 位置并覆盖任何现有备份文件，请执行以下语句：

```
BACKUP DATABASE [AdventureMirror] TO DISK = 'c:\backup\adventuremirror.bak' WITH FORMAT ;
```

然后必须在镜像实例上使用 NO RECOVERY 选项还原数据库备份。可以在还原数据库对话框的选项页面上配置此选项。也可以使用带有 WITH NORECOVERY 选项的 RESTORE DATABASE Transact-SQL 语句执行此操作。例如，要使用 WITH NORECOVERY 选项从 c:\backup\adventuremirror.bak 备份文件还原 AdventureMirror 数据库，请执行以下语句：

```
RESTORE DATABASE AdventureMirror FROM DISK = 'c:\backup\adventuremirror.bak' WITH NORECOVERY
GO
```

执行这些步骤后，返回主数据库并执行事务日志备份。可以从 SQL Server Management Studio 执行此操作，也可以使用 BACKUP LOG 语句。例如，要将 AdventureMirror 数据库的事务日志备份到 c:\backup\adventuremirror.trn 位置，请执行以下语句：

```
BACKUP LOG AdventureMirror
TO DISK = 'c:\backup\adventuremirror.trn'
GO
```

然后必须在还原实例上将此事务日志备份应用到使用 WITH NORECOVERY 选项还原的数据库。可以使用 SQL Server Management Studio 执行此操作，也可以使用带有 WITH NORECOVERY 选项的 RESTORE LOG 语句。例如，要使用 WITH NORECOVERY 选项将 c:\backup\adventuremirror.trn 事务日志备份文件还原到 AdventureMirror 数据库，请执行以下语句：

```
RESTORE LOG AdventureMirror
FROM DISK = 'c:\backup\adventuremirror.trn'
WITH FILE=1, NORECOVERY
GO
```

还必须还原在启用镜像之前创建的任何其他事务日志备份。有关备份和恢复的详细信息，请参阅第 11 章，“SQL Server Agent、备份和还原”。

### 详细信息 准备用于镜像的镜像数据库
可以在 http://msdn.microsoft.com/en-us/library/ms189047(SQL.110).aspx 上了解有关准备用于镜像的镜像数据库的更多信息。

## 终结点防火墙规则

配置镜像会话时，必须配置防火墙规则以允许终结点上的流量。例如，要支持图 7-3 所示的镜像配置，有必要允许 TCP 端口 7024 上的流量。

![](img/59f8a99a90772f125fba7c8bc5614a94_310_0.png)

图 7-3 用于终结点的 TCP 端口 7024

### 快速检查
- 在镜像数据库之前，数据库必须设置为使用哪种恢复模型？

### 快速检查答案
- 在镜像数据库之前，数据库必须设置为使用完整恢复模型。

## 使用 Windows 身份验证配置镜像

如果主服务器、镜像服务器和见证服务器上的 SQL Server 服务帐户是同一 Active Directory 域或受信任域的成员，则可以使用基于 Windows 的身份验证配置镜像。可以使用 SQL Server Management Studio 或 Transact-SQL 使用基于 Windows 的身份验证配置镜像。

如果在每个实例上为 SQL Server 服务使用单独的域帐户，则必须在 master 数据库中为与其他实例关联的帐户创建登录名。例如，如果在服务器 SQL-A 上的 SQL Server 服务中使用 SQL-A-SVC 域帐户，并且要将 SQL-B 配置为镜像实例，则必须在实例 SQL-B 上为 SQL-A-SVC 创建登录名。还必须在实例 SQL-A 上为与 SQL-B 的 SQL Server 服务关联的任何域帐户创建登录名。

要使用见证服务器和 Windows 身份验证配置高安全性模式下的镜像，请执行以下步骤：

- 1. 确保已执行先决条件步骤，包括在镜像实例上使用 WITH NORECOVERY 选项还原数据库和事务日志的备份。

- 2. 确保如果为将参与镜像的每个实例上的 SQL Server 服务使用不同的域帐户，则已创建必要的登录名。还必须在见证服务器上执行此步骤。

- 3. 在 SQL Server Management Studio 中，连接到主实例，右键单击要镜像的数据库，选择“任务”，然后选择“镜像”。

- 4. 在数据库属性的镜像页面上，单击“配置安全性”以打开配置数据库镜像安全性向导。单击“下一步”。

- 5. 在包含见证服务器页面上，选择“是”并单击“下一步”。

- 6. 在选择要配置的服务器页面上，选择是否在见证服务器实例上保存安全配置信息。默认情况下，安全配置信息保存在主服务器和镜像服务器实例上。

- 7. 在主服务器实例页面上（如图 7-4 所示），接受默认侦听器端口或配置备用端口。也可以接受默认终结点名称或配置备用终结点名称。

![](img/59f8a99a90772f125fba7c8bc5614a94_311_0.png)

图 7-4 主服务器实例

- 8. 在镜像服务器实例页面上，单击“连接”以打开连接到服务器对话框。必须使用具有 CREATE ENDPOINT 权限或在镜像实例上是 sysadmin 固定服务器角色成员的登录名或帐户连接到镜像实例。如有必要，请记下并更改分配的侦听器端口和终结点名称，然后单击“下一步”。

- 9. 在见证服务器实例页面上（如图 7-5 所示），选择第三个实例作为见证服务器。单击“连接”以打开连接到服务器对话框。与连接到镜像服务器一样，必须使用具有 CREATE ENDPOINT 权限或是见证实例上 sysadmin 固定服务器角色成员的帐户进行连接。

![](img/59f8a99a90772f125fba7c8bc5614a94_312_0.png)

图 7-5 见证设置

- 10. 在服务帐户页面上（如图 7-6 所示），输入每个实例上 SQL Server 服务使用的域服务帐户。单击“下一步”，然后单击“完成”以完成向导。

![](img/59f8a99a90772f125fba7c8bc5614a94_312_1.png)

图 7-6 镜像服务帐户

## 使用证书身份验证配置镜像

在配置实例之间的镜像且未使用基于域的帐户作为 SQL Server 服务帐户时，使用基于证书的身份验证。不能使用 SQL Server Management Studio 为镜像配置基于证书的身份验证；必须使用 Transact-SQL 执行此操作。

在以下示例中，AdventureMirror 数据库被镜像，SQL-A 作为主实例，SQL-B 作为镜像实例。AdventureMirror 数据库已配置为使用完整恢复模型，并且数据库已在 SQL-A 上备份并在 SQL-B 上使用 NO RECOVERY 还原。然后在 SQL-A 实例上创建了事务日志备份，并使用 NO RECOVERY 在 SQL-B 实例上还原了该日志备份。

查询 sys.symmetric_keys 目录视图以确定是否存在数据库主密钥。如果不存在密钥，请使用以下 Transact-SQL 语句在 SQL-A 和 SQL-B 上创建数据库主密钥：

```
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Pa$$w0rd';
GO
```

在每个实例上存在主密钥后，使用它在该实例上为每个实例创建证书。以下 Transact-SQL 语句在 SQL-A 实例上为 SQL-A 实例创建名为 SQL_A_cert 的证书：

```
USE master;
CREATE CERTIFICATE SQL_A_cert
WITH SUBJECT = 'SQL_A certificate';
GO
```

在每个实例上为每个实例创建证书后，在每个实例上创建使用刚刚创建的证书进行身份验证的终结点。可以为镜像选择任何可用的 TCP 端口。以下 Transact-SQL 语句在实例 SQL-A 上执行时，将创建名为 Endpoint_Mirroring 的终结点，该终结点使用端口 7024 和证书 SQL_A_cert 进行身份验证：

```
CREATE ENDPOINT Endpoint_Mirroring
STATE = STARTED
AS TCP
( LISTENER_PORT =7024
)
FOR DATABASE_MIRRORING (
AUTHENTICATION = CERTIFICATE SQL_A_cert
```


```
, ENCRYPTION = REQUIRED ALGORITHM AES
, ROLE = ALL
);
GO
```

在主实例和镜像实例上创建终结点后，需要备份证书，以便随后可将其导入到合作伙伴实例。以下 Transact-SQL 语句将 SQL_A_cert 备份到 c:\backup\SQL_A.cert 文件：

```
BACKUP CERTIFICATE SQL_A_cert TO FILE = 'c:\BACKUP\SQL_A.cert';
GO
```

在每个实例上备份证书后，将它们复制到合作伙伴实例，以便可以基于这些证书创建登录名和用户。例如，要使用 SQL_B_cert 证书在 SQL-A 实例上创建登录名，请先创建登录名，再创建用户，然后基于备份的证书创建证书，方法是执行以下 Transact-SQL 代码：

```
USE master;
CREATE LOGIN SQL_B_Login WITH PASSWORD = 'Pa$$w0rd';
GO
CREATE USER SQL_B_user FOR LOGIN SQL_B_Login;
GO
CREATE CERTIFICATE SQL_B_cert
AUTHORIZATION SQL_B_user
FROM FILE = 'c:\backup\SQL_B_cert.cer'
GO
```

在为合作伙伴实例创建登录名、用户和证书后，在终结点上向登录名授予权限。例如，在 SQL-A 实例上运行以下代码时，会向与 SQL-B 关联的登录名授予终结点权限：

```
GRANT CONNECT ON ENDPOINT::Endpoint_Mirroring TO [SQL_B_Login];
GO
```

在镜像实例上重复此步骤，但在此情况下，向与主实例关联的登录名授予权限。完成这些步骤后，可以在实际数据库上配置镜像。首先配置镜像实例上的数据库。在以下在 SQL-B 实例上运行的 Transact-SQL 语句中，AdventureMirror 数据库的合作伙伴配置为 sql-a.contoso.com：

```
ALTER DATABASE AdventureMirror
SET PARTNER = 'TCP://sql-a.contoso.com:7024';
GO
```

然后在主实例上使用镜像实例终结点的地址重复此过程：

```
ALTER DATABASE AdventureMirror
SET PARTNER = 'TCP://sql-b.contoso.com:7024';
GO
```

成功执行此步骤后，数据库将以高安全模式进行镜像。

更多信息：使用证书进行镜像
有关使用证书配置镜像的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms191140(SQL.110).aspx。

## 更改操作模式

可以在数据库属性的“镜像”页面上更改数据库镜像操作模式。只有在存在见证服务器的情况下，才能更改为带自动故障转移的高安全模式。当镜像实例和见证服务器能够相互通信，但无法联系主实例时，会发生自动故障转移。

可以在 Transact-SQL 中使用带 SAFETY 选项的 ALTER DATABASE 配置操作模式：

- 将 SAFETY 选项设置为 FULL 将把数据库配置为高安全模式。配置数据库镜像时，会话会自动以高安全模式启动。

- 将 SAFETY 选项设置为 OFF 将把数据库配置为高性能模式。

可以通过在见证服务器上创建必要的终结点、为主实例和镜像实例服务帐户创建登录名，以及向该登录名授予终结点上的 CONNECT 权限，将见证服务器添加到现有会话中。还必须在主实例和镜像实例上为用于见证服务器上 SQL Server 服务的域帐户创建登录名。如果使用基于证书的身份验证，则必须配置相应的证书，而不是与域帐户关联的登录名，如前面“基于证书的身份验证”部分中所述。

执行这些步骤后，可以在主实例上镜像数据库属性的“镜像”页面中指定见证服务器。也可以使用带 SET WITNESS 选项的 ALTER DATABASE Transact-SQL 语句。例如，要将服务器 SQL-CORE 配置为 AdventureMirror 数据库的见证服务器（前提是已配置使用 TCP 端口 7024 的终结点），请执行以下语句：

```
ALTER DATABASE AdventureMirror SET WITNESS = 'TCP://SQL-CORE:7024'
```

更多信息：数据库镜像操作模式
有关数据库镜像操作模式的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms190430(SQL.110).aspx。

## 角色切换和故障转移

根据镜像会话配置使用的模式，可用三种角色切换类型：

- 手动故障转移 如果镜像会话配置为高安全模式，则可用手动故障转移（如图 7-7 所示）。当镜像会话处于同步状态时，可以启动手动故障转移。数据库管理员通常在需要应用需要重启的更新或服务包时执行手动故障转移。

- 自动故障转移 如果存在见证服务器且镜像会话配置为高安全模式，当见证服务器和镜像仍然连接，但无法联系主服务器时，可能会发生自动故障转移。

- 强制服务（可能会丢失数据） 在不存在见证服务器的高安全模式或高性能模式下，可以使用强制服务。在此模式下，当原始主实例不可用时，管理员强制镜像成为主实例。

![](img/59f8a99a90772f125fba7c8bc5614a94_316_0.png)

图 7-7：手动故障转移

可以通过在主服务器上镜像数据库属性的“镜像”页面中单击“故障转移”按钮来触发手动故障转移。也可以使用带 SET PARTNER FAILOVER 选项的 ALTER DATABASE 语句触发手动故障转移。例如，要触发 AdventureMirror 数据库的手动故障转移，请在主实例上执行以下语句：

```
USE master;
ALTER DATABASE AdventureMirror SET PARTNER FAILOVER;
```

在以下条件下可能会发生自动故障转移：

- 镜像会话配置为高安全模式且具有见证服务器。

- 镜像处于同步状态。

- 主实例不可用，而镜像和见证实例保持仲裁。如果所有实例都失去通信，则即使见证服务器和镜像重新建立通信，也不会发生自动故障转移。

**考试提示**
可以在 SQL Server Management Studio 中通过在镜像数据库属性的“镜像”页面上将操作模式更改为高性能（异步）或不带自动故障转移的高安全（同步）来禁用自动故障转移。

强制服务切换使您能够从主实例切换到镜像。只有在镜像无法联系主服务器时，才能执行强制服务切换。强制服务切换可能会导致数据丢失。Microsoft 不建议执行强制服务切换，除非有必要恢复服务并且您接受数据丢失的可能性。可以通过针对镜像数据库发出带 SET PARTNER FORCE_SERVICE_ALLOW_DATA_LOSS 选项的 ALTER DATABASE Transact-SQL 语句来执行强制服务故障转移。例如，要在 AdventureMirror 数据库上配置强制服务切换，请连接到镜像实例并执行以下语句：

```
USE master;
ALTER DATABASE AdventureMirror SET PARTNER FORCE_SERVICE_ALLOW_DATA_LOSS;
```

**更多信息：角色切换**
有关角色切换的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms189850(SQL.110).aspx。

## 监视镜像数据库

有多种工具可用于监视镜像数据库。可以通过查询主实例或镜像实例上的 sys.database_mirroring 目录视图来确定镜像会话的操作模式。需要检查的关键列如下：

- mirroring_safety_level_desc 描述镜像安全级别，值为 FULL、OFF、UNKNOWN，如果数据库脱机，则为 NULL。

- mirroring_witness_name 描述见证实例的名称。NULL 值表示未配置见证服务器。

- mirroring_witness_state_desc 描述见证实例的状态。状态包括 CONNECTED、DISCONNECTED、UNKNOWN 和 NULL。

图 7-8 显示了针对配置为使用高安全模式的镜像数据库运行此查询的结果。





![](img/59f8a99a90772f125fba7c8bc5614a94_318_0.png)

图 7-8 sys.database_mirroring 目录视图

## 数据库镜像监视器

如图 7-9 所示，数据库镜像监视器可让你监视镜像会话中主实例与镜像实例之间的数据传输情况。在监视数据库之前，必须先在数据库镜像监视器中注册该数据库。你可以使用此工具确定未发送日志的大小、数据传输速率、最旧的未发送事务、当前还原速率以及镜像提交开销。数据库镜像监视器还可以提供与见证服务器（如果存在）的连接状态、见证服务器地址以及操作模式。

![](img/59f8a99a90772f125fba7c8bc5614a94_318_1.png)

图 7-9 数据库镜像监视器

若要从 SQL Server Management Studio 内启动数据库镜像监视器，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 连接到主服务器实例。
- 2. 右键单击要监视的镜像数据库，选择“任务”，然后选择“启动数据库镜像监视器”。
- 3. 在“数据库镜像监视器”对话框中，单击“注册镜像数据库”。

**更多信息 数据库镜像监视器**
有关数据库镜像监视器的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms365809(SQL.100).aspx。

## 使用存储过程监视镜像

你可以使用以下存储过程（与数据库镜像监视器独立工作）来管理镜像数据库的监视：

- sp_dbmmonitoraddmonitoring 使你能够创建一个作业，用于更新实例上所有镜像数据库的状态信息
- sp_dbmmonitordropmonitoring 删除实例上所有镜像数据库的镜像监视作业
- sp_dbmmonitorchangemonitoring 使你能够修改数据库镜像参数的值
- sp_dbmmonitorresults 使你能够查看受监视数据库的状态

**更多信息 监视镜像**
有关监视数据库镜像的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms365781(SQL.100).aspx。

## 升级镜像数据库

仅在升级现有镜像实例集时，才能在运行不同版本 SQL Server 的实例之间建立镜像会话。例如，如果你正在升级在 SQL Server 2008 实例之间镜像的数据库，则可能有一段时期，主实例和见证实例运行 SQL Server 2008，而镜像实例运行 SQL Server 2012。虽然可以运行混合版本，但你应尽快升级所有实例，使其运行相同版本的 SQL Server。

- 执行升级时，应：
- 1. 如有必要，修改镜像会话安全模式，以使用不带自动故障转移的高安全模式。这涉及从高性能模式切换，或者如果你使用的是带自动故障转移的高安全模式，则删除见证服务器。
- 2. 对主数据库执行完整备份。
- 3. 在新的主服务器上运行 DBCC CHECKDB。
- 4. 将镜像服务器升级到 SQL Server 2012。
- 5. 手动故障转移到运行 SQL Server 2012 的已升级镜像服务器。
- 6. 如果你最初使用的是带自动故障转移的高安全模式，请将见证服务器升级到 SQL Server 2012。
- 7. 恢复数据库镜像。
- 8. 切换回原始安全模式。
- 9. 将新的镜像实例升级到 SQL Server 2012。

> **更多信息** 升级镜像数据库
> 有关升级镜像数据库的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/bb677181(SQL.110).aspx。

## **实践** 镜像数据库

在此实践中，你将配置一个数据库，使其以高安全模式（但不带自动故障转移）进行镜像。

### **练习 1** 为镜像准备数据库

在此练习中，你将复制 AdventureWorks2012 数据库并准备该副本，以便在 SQL-A 和 SQL-B 实例之间的镜像会话中使用。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A，并使用 SQL Server Management Studio 连接到默认的数据库引擎实例。
- 2. 使用数据库复制向导在默认实例上复制 AdventureWorks2012 数据库。将此副本命名为 AdventureMirror。
- 3. 配置 AdventureMirror 以使用完整恢复模型。
- 4. 创建 c:\backup 目录。将 AdventureMirror 数据库备份到 c:\backup\adventuremirror.bak 文件。
- 5. 使用 Kim_Akers 用户帐户登录到 SQL-B 并创建 c:\backup 目录。
- 6. 将 adventuremirror.bak 文件从 SQL-A 复制到 SQL-B 的 c:\backup 目录。
- 7. 在 SQL-A 上，使用 SQL Server Management Studio 连接到 SQL-B。在 SQL-B 上以 NO RECOVERY 模式还原 adventuremirror.bak。
- 8. 在 SQL-A 上对 AdventureMirror 数据库执行事务日志备份，备份到文件 c:\backup\adventuremirror.trn。
- 9. 将 adventuremirror.trn 从 SQL-A 复制到 SQL-B 的 c:\backup 目录。
- 10. 在 SQL-A 上，使用到 SQL-B 的连接以 NO RECOVERY 模式在该实例上还原 adventuremirror.trn。

### **练习 2** 为镜像准备防火墙规则、证书和终结点

在此练习中，你将创建防火墙规则以支持配置的终结点。你还将创建所需的证书以支持终结点身份验证。要完成此练习，请执行以下步骤：

- 1. 在域控制器上，编辑 SQL-POLICY GPO。添加一条允许 TCP 端口 7024 上流量的防火墙规则。
- 2. 在 SQL Server Management Studio 中，使用适当的 Transact-SQL 查询为 SQL-A 和 SQL-B 创建数据库主密钥（如果尚不存在）。
- 3. 在 SQL-A 上，创建名为 SQL_A_cert 的证书。在 SQL-B 上，创建名为 SQL_B_cert 的证书。
- 4. 在 SQL-A 上，创建名为 Endpoint_Mirroring 的终结点，该终结点监听端口 7024 上的所有 IP。配置身份验证以使用 SQL_A_cert。
- 5. 在 SQL-B 上，创建名为 Endpoint_Mirroring 的终结点，该终结点监听端口 7024 上的所有 IP。配置身份验证以使用 SQL_B_cert。
- 6. 在 SQL-A 上，将 SQL_A_cert 证书备份到 c:\backup\SQL_A_cert.cer。
- 7. 在 SQL-B 上，将 SQL_B_cert 证书备份到 c:\backup\SQL_B_cert.cer。

### **练习 3** 配置登录名、用户、终结点权限和数据库镜像

在此练习中，你将为每个实例配置登录名和用户，然后为数据库配置合作伙伴关系以启用镜像。要完成此练习，请执行以下步骤：

- 1. 在 SQL-A 上，创建名为 SQL_B_login 的登录名，密码为 Pa$$w0rd。
- 2. 在 SQL-A 上，为 SQL_B_login 创建名为 SQL_B_user 的用户。
- 3. 在 SQL-A 上，为 SQL_B_user 创建一个证书，该证书使用从实例 SQL-B 导出的已备份证书 SQL_B_cert.cer。
- 4. 在 SQL-B 上，创建名为 SQL_A_login 的登录名，密码为 Pa$$w0rd。
- 5. 在 SQL-B 上，为 SQL_A_login 创建名为 SQL_A_user 的用户。
- 6. 在 SQL-B 上，为 SQL_A_user 创建一个证书，该证书使用从实例 SQL-A 导出的已备份证书 SQL_A_cert.cer。
- 7. 在实例 SQL-A 上，将 Endpoint_Mirroring 终结点的 CONNECT 权限授予 SQL_B_login。
- 8. 在实例 SQL-B 上，将 Endpoint_Mirroring 终结点的 CONNECT 权限授予 SQL_A_login。
- 9. 在实例 SQL-B 上，使用 ALTER DATABASE 语句将合作伙伴设置为 TCP://sql-a.contoso.com:7024。
- 10. 在实例 SQL-A 上，使用 ALTER DATABASE 语句将合作伙伴设置为 TCP://sql-b.contoso.com:7024。

### **练习 4** 执行故障转移并更改操作模式

在此练习中，你将执行故障转移，使实例 SQL-B 成为 AdventureMirror 数据库的主实例。要完成此练习，请执行以下步骤：

- 1. 在 SQL-A 上，打开 SQL Server Management Studio 并编辑 AdventureMirror 数据库的属性。
- 2. 执行故障转移，使实例 SQL-B 成为主实例。
- 3. 查看实例 SQL-B 上 AdventureMirror 数据库的属性。验证它们是否与图 7-10 匹配。

![](img/59f8a99a90772f125fba7c8bc5614a94_322_0.png)

图 7-10 故障转移后的属性

- 4. 使用适当的 Transact-SQL 语句将操作模式从高安全模式切换为高性能模式。
- 5. 使用数据库镜像监视器验证这些更改已生效，并且主实例和镜像实例已同步。





## 课程摘要

- 数据库必须使用完整恢复模型才能进行镜像。
- 一个镜像会话只能有一个主体实例和一个镜像实例参与。
- 高安全模式（也称为同步模式）在事务在双方同步后提交事务。此模式的事务延迟较高。
- 高性能模式（也称为异步模式）的事务延迟较低，因为事务在合作方同步之前即被提交。如果主体失败，此模式可能导致数据丢失。
- 配置新镜像会话时，主体、镜像和见证实例必须运行相同版本的 SQL Server。
- 如果 SQL Server 服务未关联域帐户，而是关联本地帐户或虚拟帐户，则必须配置基于证书的身份验证。
- 只有当镜像会话处于带有见证的高安全模式时，才可能实现自动故障转移。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。有关这些问题的答案以及每个选项正确或错误的原因说明，请参阅本章末尾的“答案”部分。

1. 你正在准备一个将充当镜像服务器的实例。你必须将要镜像的数据库的备份还原到此实例。执行此操作时必须使用以下哪个还原选项？
   A. WITH RECOVERY
   B. WITH NORECOVERY
   C. WITH STANDBY
   D. WITH KEEP_REPLICATION

2. 在以下哪种情况下，配置数据库镜像时必须使用基于证书的身份验证？
   A. SQL Server Agent 服务帐户是 Active Directory 域的成员。
   B. 你正在 Server Core 托管操作系统上配置见证服务器。
   C. SQL Server Agent 服务帐户是托管服务帐户。
   D. SQL Server Agent 服务帐户是虚拟帐户。

3. SQL Server 2012 的以下哪个版本支持数据库镜像的高性能模式？
   A. Web 版
   B. 标准版
   C. 企业版
   D. 商业智能版

4. AdventureWorks 数据库正在参与高安全镜像会话。主体实例托管在服务器 SQL-A 上。镜像实例托管在 SQL-B 上。你必须将托管在服务器 SQL-CORE 上的实例配置为此镜像的见证。每个实例上支持镜像的终结点使用 TCP 端口 7024。你已在每个终结点上配置了相应的权限。应采取以下哪些步骤将 SQL-CORE 实例配置为见证？
   A. 在 SQL-A 上执行以下语句：ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-CORE:7024';
   B. 在 SQL-B 上执行以下语句：ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-CORE:7024';
   C. 在 SQL-CORE 上执行以下语句：ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-A:7024';
   D. 在 SQL-CORE 上执行以下语句：ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-B:7024';

### 课程 2：数据库复制

本课介绍可为 SQL Server 2012 数据库配置的不同类型的复制。你还将了解可用于排查复制问题的工具。

完成本课后，你将能够：

- 实施复制。
- 识别适当的复制策略。
- 排查复制问题。

预计课程时间：60 分钟

### 复制体系结构

SQL Server 2012 复制使用特定术语来描述组件在复制拓扑中的交互方式。重要术语如下：

- **发布服务器** 通过发布使数据可用的实例。
- **项目** 已发布的对象。可以是表、存储过程、视图、索引视图或用户定义函数。新建发布向导的“项目”页如图 7-11 所示。
- **发布** 项目的集合。
- **分发服务器** 管理从发布服务器到订阅服务器传输的实例。与发布服务器位于同一 LAN 上的分发服务器是本地分发服务器。与发布服务器位于远程网络上的分发服务器是远程分发服务器。
- **订阅服务器** 接收发布的实例。
- **代理** 一项服务，使发布服务器、分发服务器或订阅服务器能够执行与复制相关的任务。

![](img/59f8a99a90772f125fba7c8bc5614a94_326_0.png)

图 7-11 项目页

在配置复制之前，必须确保已在配置为发布服务器、分发服务器和订阅服务器角色的实例上安装了 SQL Server 复制功能，如图 7-12 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_326_1.png)

图 7-12 SQL Server 复制功能

### 复制类型

复制使 SQL Server 2012 能够在一个数据库到另一个数据库之间分发和同步数据及数据库对象。如图 7-13 所示，SQL Server 2012 支持以下类型的复制：

- **快照复制** 启用数据的完整刷新，而不是以增量方式更新数据库。
- **事务复制** 适用于要求订阅服务器数据库与发布数据库上的更改保持同步的实例到实例场景。
- **对等复制** 使对等节点能够读取和写入更改，并将这些更改传播到复制拓扑中的其他节点。
- **合并复制** 适用于移动和分布式服务器应用程序，在这种情况下可能发生数据冲突，并且任何节点都可能发出最终在所有节点之间保持一致的数据更改。

![](img/59f8a99a90772f125fba7c8bc5614a94_327_0.png)

图 7-13 复制类型

> **详细信息 复制类型**
> 可以在 http://msdn.microsoft.com/en-us/library/ms152531(SQL.110).aspx 上了解有关复制类型的更多信息。

### 快照复制

配置数据库进行快照复制时，发布服务器通过创建和传输数据库快照与订阅服务器同步。在以下情况下适合使用快照复制：

- 数据更改不频繁。
- 数据库的大部分更改在短时间内发生。
- 只需复制少量数据。

快照复制使用快照文件夹。必须确保配置的复制代理对共享文件夹具有相应权限。发布服务器必须能够将快照写入该位置，订阅服务器必须能够读取该位置的快照。如果未指定网络共享或网络驱动器，则复制不支持在订阅服务器上创建的拉式订阅，因此只能使用推送订阅。

在确定快照复制计划时，必须估计快照代理完成快照所需的时间。快照代理使用 bcp 实用程序生成快照。你在第 4 章中了解过 bcp 实用程序。配置发布时，可以将快照设置为压缩。压缩快照需要额外的时间和处理资源，并且由于用于快照的 CAB 文件格式的限制，无法压缩大于 2 GB 的快照文件。

### 配置快照复制

要使用主机实例作为分发服务器来配置数据库中所有表、存储过程、视图、索引视图和用户定义函数的快照复制，请执行以下步骤：

1. 在托管要配置为发布服务器的数据库的节点上，展开“复制”节点，右键单击“本地发布”，然后选择“新建发布”。这将启动新建发布向导。
2. 在“分发服务器”页上，选择使用本地实例作为分发服务器，然后单击“下一步”。
3. 在“SQL Server Agent 启动”页上，配置 SQL Server Agent 服务以自动启动，然后单击“下一步”。
4. 在“快照文件夹”页上（如图 7-14 所示），指定用于存储快照的网络共享。





![](img/59f8a99a90772f125fba7c8bc5614a94_329_0.png)

### 图 7-14 快照复制快照共享文件夹

- 5. 在“发布数据库”页面上，选择要发布的数据库。
- 6. 在“发布类型”页面上，选择快照发布。
- 7. 在“项目”页面上，选择表、存储过程、视图、索引视图和用户定义的函数。
- 8. 查看“项目问题”页面。
- 9. 在“筛选表行”页面上，单击“下一步”。如果要筛选发布中表的内容，请使用此页面。
- 10. 在“快照代理”页面上（如图 7-15 所示），选择立即创建快照，然后配置快照创建计划。默认计划是每小时创建一个新快照。

![](img/59f8a99a90772f125fba7c8bc5614a94_330_0.png)

### 图 7-15 快照计划

- 11. 在“代理安全”页面上，单击“安全设置”以选择快照代理安全账户。

您可以选择在 Windows 账户或 SQL Server Agent 服务账户下运行，但出于安全原因，这不是推荐的最佳实践。您还可以配置连接到发布服务器实例的账户。默认是模拟进程账户，但也可以指定 SQL Server 登录名的凭据。

- 12. 在“向导操作”页面上，您可以选择创建发布并生成包含创建发布步骤的脚本文件。

- 13. 在“完成向导”页面上，为发布输入名称，然后单击“完成”。

## 配置订阅

要配置快照复制的订阅，请连接到订阅服务器实例并执行以下步骤：

> **注意** 订阅过程
> 您使用类似的过程来订阅不同类型的发布。

- 1. 在将充当订阅服务器的实例上，右键单击“复制/本地订阅”节点，然后单击“新建订阅”。

- 2. 在“新建订阅向导”的第一页上，单击“下一步”。

- 3. 在“发布”页面上，使用下拉列表选择发布服务器。在“连接到服务器”对话框中，选择托管发布服务器的实例，然后单击“连接”。选择数据库和发布，如图 7-16 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_331_0.png)

### 图 7-16 选择数据库和发布

- 4. 在“分发代理位置”页面上，选择在每个订阅服务器上运行每个代理。这将配置拉式订阅。

- 5. 在“订阅服务器”页面上，使用下拉列表选择 <新数据库>，如图 7-17 所示。在“新建数据库”对话框中，提供订阅服务器数据库名称，然后单击“确定”。

![](img/59f8a99a90772f125fba7c8bc5614a94_332_0.png)

### 图 7-17 新建订阅向导

- 6. 在“分发代理安全”页面上，单击省略号 (...)，然后输入分发代理进程将使用的凭据。
- 7. 在“同步计划”页面上，为代理计划选择“持续运行”。
- 8. 在“初始化订阅”页面上，在“初始化时”下选择“立即”。
- 9. 在“向导操作”页面上，选择“创建订阅”。
- 10. 在“完成向导”页面上，单击“完成”。

> **更多信息 快照复制**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms151832(SQL.110).aspx 上了解有关快照复制的更多信息。

## 事务复制

当您希望发布服务器数据库的更改在发生时即时传播到订阅服务器数据库时，事务复制是一个合适的解决方案。事务复制是单向的，即从发布服务器到订阅服务器。对等事务复制是另一种形式的复制。数据库引擎通过创建要复制的数据的快照并将该快照应用到订阅服务器来启动事务复制。事务复制适用于以下场景：

- 订阅服务器必须在发布服务器上应用更改后很快应用数据的增量更改。

- 更新发生在发布服务器上。
- 发布服务器不是 SQL Server 2012 实例。（SQL Server 2012 可以订阅来自 Oracle 数据库的发布。）
- 更改必须在订阅服务器上按照其在发布服务器上发生的相同顺序应用。

要使用事务复制发布所有表、存储过程、视图、索引视图和用户定义的函数，并使用本地实例作为分发服务器，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击“复制\本地发布”节点，然后选择“新建发布”。
- 2. 在“发布数据库”页面上，选择托管要复制的表和对象的数据库。
- 3. 在“发布类型”页面上，选择事务发布。
- 4. 在“项目”页面上，选择表、存储过程、视图、索引视图和用户定义的函数。
- 5. 查看“项目问题”页面。
- 6. 在“筛选表行”页面上（如图 7-18 所示），如果要筛选表行数据，请单击“添加”。

![](img/59f8a99a90772f125fba7c8bc5614a94_333_0.png)

### 图 7-18 筛选表行页面

- 7. 在“快照代理”页面上，选择“立即创建快照并保持快照可用以初始化订阅”。

> **注意 计划的快照**
> 您还可以配置快照代理按照计划运行，以便从更新的快照创建新订阅。

- 8. 在“代理安全”页面上，单击“安全设置”以指定快照代理和日志读取器代理的凭据。

- 9. 在“向导操作”页面上，选择“创建发布”。

> **注意 创建发布的脚本**
> 在“向导操作”页面上，您还可以选择创建一个包含创建发布所需步骤的脚本。

- 10. 在“完成向导”页面上，提供发布名称。

创建快照后，您可以通过要配置为订阅服务器角色的实例上的“本地订阅”节点订阅事务发布。

## 对等事务复制

对等事务复制使订阅服务器执行的事务能够与复制拓扑中的其他节点同步。与实现合并复制时使用冲突检测代理不同，在实现对等事务复制时，您必须通过分区数据来防止冲突，以便同一行不会在不同位置被更新。如果数据未正确分区且发生冲突，复制将失败或更改不会复制。

在以下情况时，应考虑对等事务复制：

- 数据以与拟议的复制拓扑相匹配的方式分区。
- 冲突不太可能发生，例如，当复制拓扑中的特定行仅由单个实例更新时。

对等事务复制有以下要求：

- 参与复制拓扑的所有实例都必须运行 SQL Server 2012 企业版。
- 不能使用行和列筛选。
- 参与复制的所有实例上的发布名称必须相同。
- 每个参与的实例应使用其自己的分发数据库，以确保没有单点故障。
- 不能在同一发布数据库中将表包含在多个对等发布中。

- 不能重新初始化对等订阅。如果必须强制更新数据，必须在节点上还原备份。

- 如果向对等拓扑添加节点并必须执行还原，则只能从新节点参与拓扑时创建的备份还原。

要创建一个复制所有表、存储过程、视图、索引视图和用户定义的函数并使用本地实例作为分发服务器的对等发布，请执行以下步骤：

- 1. 在将充当发布服务器的计算机上，在 SQL Server Management Studio 中，右键单击“复制\本地发布”，然后选择“新建发布”以启动“新建发布向导”。
- 2. 在“分发服务器”页面上，选择本地实例作为分发服务器。
- 3. 在“SQL Server Agent 启动”页面上，配置 SQL Server Agent 服务以自动启动。
- 4. 在“快照文件夹”页面上，提供网络共享的位置，其他参与复制的代理可以访问该位置。
- 5. 在“发布数据库”页面上，选择托管要复制的数据或对象的数据库。
- 6. 在“发布类型”页面上，选择对等发布。
- 7. 在“项目”页面上，选择表、存储过程、视图、索引视图和用户定义的函数。
- 8. 在“项目问题”页面上，查看项目问题。
- 9. 在“代理安全”页面上（如图 7-19 所示），单击“安全设置”，然后指定日志读取器代理的凭据。





![](img/59f8a99a90772f125fba7c8bc5614a94_336_0.png)

图 7-19 日志读取器代理帐户

10. 在“向导操作”页面上，确保选中“创建出版物”。

11. 提供出版物名称，然后创建出版物。

**有关对等事务复制的详细信息**
有关对等事务复制的详细信息，请访问 http://msdn.microsoft.com/en-us/library/ms151196(SQL.110).aspx。

## 合并复制

合并复制使托管在不同位置实例上的数据库可以进行更新，并将这些更改复制到参与复制拓扑的所有其他数据库。配置合并复制时，发布服务器和订阅服务器使用触发器跟踪所做的更改。当订阅服务器与发布服务器同步时，它们会交换自上次同步以来发布服务器和订阅服务器之间更改的所有行。

当满足以下要求时，可以选择实现合并复制：

- 在多个位置更新数据库。这些更改必须传播到参与复制的其他数据库。
- 已启用订阅服务器对数据进行脱机更改，并在下次连接时同步这些更改。
- 能够检测并解决更新冲突。
- 配置支持参与复制的非 SQL Server 节点。
- 应用程序不要求表在事务上保持一致。

合并复制使用 SQL Server 快照代理和合并代理。如果合并代理检测到冲突（例如，不同位置对同一行使用不同值进行更新），冲突解析器将确定接受哪些数据。对等复制不使用冲突代理或提供冲突解析。

在合并复制中配置订阅时，需指定订阅类型和冲突解决优先级，如图 7-20 所示。服务器订阅允许设置冲突解决优先级，该优先级为 0 到 99.99 之间的数值，优先级较高的服务器将覆盖优先级较低的服务器。配置客户端订阅类型时，冲突解决优先级为“先到发布服务器者胜”。默认类型为 Server，默认优先级为 75。可以通过右键单击合并发布并选择“查看冲突”来查看冲突。仅在发生冲突时才能查看冲突。当发布服务器和订阅服务器之间发生冲突时，将保留发布服务器的更改，并丢弃订阅服务器的更改。

![](img/59f8a99a90772f125fba7c8bc5614a94_337_0.png)

图 7-20 冲突解决优先级

> **有关高级合并复制冲突管理的详细信息**
> 有关高级合并复制冲突解决技术（包括基于 COM 的自定义解析器）的详细信息，请访问 http://msdn.microsoft.com/en-us/library/ms151257(SQL.110).aspx。

若要配合并复制发布（包含所有表、存储过程、视图、索引视图和用户定义函数），使用本地实例作为分发服务器，且仅支持运行 SQL Server 2008 或更高版本的订阅服务器，请执行以下步骤：

1. 右键单击“复制/本地出版物”节点，然后选择“新建出版物”以启动“新建出版物向导”。
2. 在“分发服务器”页面上，选择托管数据库以充当其自身分发服务器的实例。
3. 在“快照文件夹”页面上，指定网络位置作为快照文件夹。
4. 在“发布数据库”页面上，指定托管要发布的对象的数据库。
5. 在“发布类型”页面上，选择“合并发布”。
6. 在“订阅服务器类型”页面上（如图 7-21 所示），选择 SQL Server 2008 或更高版本。

![](img/59f8a99a90772f125fba7c8bc5614a94_338_0.png)

图 7-21 订阅服务器类型

7. 在“项目”页面上，选择“表”、“存储过程”、“视图”、“索引视图”和“用户定义函数”。
8. 在“项目问题”页面上，查看显示的项目。
9. 在“筛选表行”页面上，选择不筛选表行。
10. 在“快照代理”页面上，选择立即创建快照，并接受快照代理的默认计划。
11. 在“代理安全”页面上，单击“安全设置”，并提供快照代理将使用的凭据，如图 7-22 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_339_0.png)

图 7-22 快照代理安全帐户

12. 创建并命名发布。

> **有关合并复制的详细信息**
> 有关合并复制的详细信息，请访问 http://msdn.microsoft.com/en-us/library/ms152746(SQL.110).aspx。

> **快速检查**
> - 如果需要允许来自多个站点的更新并进行冲突解决，应配置哪种类型的复制？
> **快速检查答案**
> - 合并复制提供来自多个站点的更新，并具有冲突解决机制。

## 复制监视器

复制监视器（如图 7-23 所示）是 SQL Server Management Studio 中提供的一种工具，可用于监视复制。只有在分发服务器实例上是 sysadmin 固定服务器角色成员，或在分发数据库中被分配了 replmonitor 固定数据库角色成员资格的用户，才能监视复制。

![](img/59f8a99a90772f125fba7c8bc5614a94_340_0.png)

图 7-23 复制监视器

若要向复制监视器添加发布服务器，请右键单击“复制监视器”节点，然后选择“添加发布服务器”以打开如图 7-24 所示的“添加发布服务器”对话框。可以选择添加 SQL Server 发布服务器或 Oracle 发布服务器，或指定分发服务器并添加其发布服务器。最后一个选项可让你查看与特定分发服务器关联的所有发布。

![](img/59f8a99a90772f125fba7c8bc5614a94_340_1.png)

图 7-24 “添加发布服务器”对话框

可以使用复制监视器根据性能基准配置警报。当监视的值超过基准时，复制监视器会在订阅及其同步的发布的“状态”列中显示警报。还可以配置警报以发送电子邮件或运行作业。可以配置图 7-25 所示的警报。

![](img/59f8a99a90772f125fba7c8bc5614a94_341_0.png)

图 7-25 复制警报

复制监视器还为事务复制和合并复制提供性能质量信息。要设置阈值，请选择要监视的发布，单击“警告”选项卡，选择警告，然后设置阈值。

- 对于事务复制性能，质量基于延迟阈值确定，可能值为：优秀（0–34%）、良好（35%–59%）、一般（60–84%）、差（85–99%）和严重（超过延迟阈值）。
- 对于合并复制，复制监视器基于历史性能确定性能质量，可能值为：优秀（历史性能的 151% 以上）、良好（76–150%）、一般（26–75%）和差（0–25%）。

若要为发布配置警报，请在“警告”选项卡上单击“配置警报”。选择要配置的警报，然后单击“配置”。在如图 7-26 所示的“警报属性”对话框中，配置警报的属性。有关配置警报的详细信息，请参见第 11 章。

**有关复制监视器的详细信息**
有关复制监视器的详细信息，请访问 http://msdn.microsoft.com/en-us/library/ms151780(SQL.110).aspx。

![](img/59f8a99a90772f125fba7c8bc5614a94_342_0.png)

图 7-26 警报属性

以下最大大小和数量适用于 SQL Server 2012 复制：

| 项目 | 值 |
|------|-----|
| 合并发布项目 | 256 |
| 快照或事务发布项目 | 32,767 |
| 表中的合并发布列 | 246 |
| 表中的快照或事务发布列 | 1,000 |
| 用于行筛选器的列的合并复制字节数 | 1,024 |
| 用于行筛选器的列的快照或事务发布字节数 | 8,000 |

## 控制约束、列和触发器的复制

NOT FOR REPLICATION 选项允许你配置外键约束、检查约束、标识列和触发器，使其在由复制代理执行插入、更新或删除操作时的行为与正常操作时不同。如果在这些项目上配置了 NOT FOR REPLICATION 选项，并且复制代理对其执行插入、更新或删除操作，则会发生以下情况：

- 该特定操作不会强制执行外键约束。
- 该特定操作不会强制执行检查约束。
- 该特定操作不会递增标识列值。
- 该特定操作不会执行触发器。





更多信息 不用于复制
你可以在 http://msdn.microsoft.com/en-us/library/ms152529.aspx 上了解有关 NOT FOR REPLICATION 选项的详细信息。

## 异构数据

可以使用 SQL Server 2012 复制通过以下方式整合来自 Oracle 和 IBM DB2 数据库的数据：

- Oracle 数据库可以充当发布服务器，将数据复制到托管在 SQL Server 2012 上的数据库。
- SQL Server 2012 可以充当发布服务器或分发服务器，将数据复制到 Oracle 和 IBM DB2 数据库。
- 当 SQL Server 2012 作为 Oracle 数据库的订阅服务器时，这些数据随后可以发布到运行 Oracle、IBM DB2 或 SQL Server 的其他数据库。

虽然 SQL Server 2012 支持事务复制和快照复制，但异构复制有以下限制：

- 不支持合并复制。
- 不支持对等复制。
- SQL Server 2012 不能订阅 IBM DB2 发布。

更多信息 异构数据
可以在 http://msdn.microsoft.com/en-us/library/ms151835(SQL.110).aspx 上了解有关在 SQL Server、Oracle 和 IBM DB2 数据库之间复制数据的详细信息。

## 实践 配置复制

在本实践中，你将为 AdventureWorks 数据库的副本配置快照复制和事务复制。

## 练习 1 准备实现数据库复制

在本练习中，你将为 SQL-A 和 SQL-B 准备数据库复制。要完成本练习，请执行以下步骤：

1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-B。
2. 使用 SQL Server 安装中心将 SQL Server 复制功能添加到 SQL-B 上的默认实例。
3. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。
4. 在 SQL Server Management Studio 中，连接到 SQL-A 和 SQL-B 上的默认实例。在每个实例上，启动 SQL Server Agent。
5. 使用数据库复制向导在 SQL-A 默认实例上创建 AdventureWorks2012 数据库的两个副本。将第一个副本命名为 AdvWrksSnapshotRepl，第二个副本命名为 AdvWrksTransRepl。

## 练习 2 配置快照复制

在本练习中，你将使用快照复制配置 AdvWrksSnapshotRepl 数据库以进行发布。然后，你将配置 SQL-B 的默认实例以订阅此发布。要完成本练习，请执行以下步骤：

1. 使用 SQL Server Management Studio 为 AdvWrksSnapshotRepl 数据库配置使用快照复制的发布。该发布应具有以下属性：

- 使用快照发布。
- 使用 SQL-A 作为分发服务器。
- 发布数据库中的所有表。
- 不筛选表行。
- 立即创建快照，并计划每两小时生成一次快照。
- 对快照代理使用 Contoso\Kim_Akers 用户帐户。

2. 在 SQL-B 默认实例上使用以下属性订阅此发布：

- 在分发服务器上运行所有代理。
- 新订阅数据库。
- 对分发代理安全凭据使用 Contoso\Kim_Akers 帐户。
- 配置同步计划以持续运行。
- 立即初始化订阅。

## 练习 3 配置事务复制

在本练习中，为 AdvWrksTransRepl 数据库配置事务复制。要完成本练习，请执行以下步骤：

1. 使用 SQL Server Management Studio 为 AdvWrksTransRepl 数据库配置使用事务复制的发布。该发布应具有以下属性：

- 使用事务复制。
- 使用 SQL-A 作为分发服务器。
- 发布数据库中的所有表。
- 不筛选表行。
- 立即创建快照，并每两小时创建一次。
- 对分发代理安全凭据使用 Contoso\Kim_Akers 帐户。

2. 在 SQL-B 默认实例上使用以下属性订阅此发布：

- 在分发服务器上运行所有代理。
- 新订阅数据库。
- 对分发代理安全凭据使用 Contoso\Kim_Akers 帐户。
- 将同步计划设置为持续运行。
- 立即初始化订阅。

## 练习 4 监视复制

在本练习中，使用复制监视器查看在练习 2 和 3 中创建的发布和订阅。要完成本练习，请执行以下步骤：

1. 在 SQL-A 上打开复制监视器。
2. 将 SQL-A 添加为发布服务器。
3. 监视练习 2 和 3 中创建的发布的复制。

## 课程摘要

- 快照复制可对所有数据进行完整刷新，而不是增量刷新。当数据更改不频繁且必须复制少量数据时，此方法非常合适。
- 当订阅数据库必须与发布服务器保持同步但无需更新发布服务器时，事务复制非常合适。
- 当分布式服务器应用程序中可能出现冲突时，合并复制非常合适。
- 对等复制是一种事务复制形式，节点可以读取和写入更改，但必须对数据进行分区以避免冲突。不能对对等复制使用筛选。
- 如果分发代理和合并代理在订阅服务器实例而非发布服务器实例上运行，则必须使用共享文件夹来发布快照。
- 复制监视器可让你监视复制并配置复制警报。
- SQL Server 2012 可以订阅 Oracle 发布，并可以充当 Oracle 和 IBM DB2 事务及快照复制的发布服务器。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

1. 你有一个数据库，每天仅在凌晨 1:00 到 1:30 之间更新。更新仅在组织的总部网站发生。此数据库必须在五个分支机构网站上的本地 SQL Server 2012 实例中可用。应使用哪种复制类型来支持此配置？
A. 快照发布
B. 事务发布
C. 对等发布
D. 合并发布

2. 你负责设计一个数据库的复制拓扑，该数据库将在六个城市中托管实例。更新会不断发生，且仅在中央网站托管的数据库上进行处理，但其他城市的数据库必须尽可能保持最新。应使用哪种复制形式来支持此配置？
A. 对等发布
B. 快照发布
C. 事务发布
D. 合并发布

3. 如果需要在澳大利亚和新西兰分布的 10 个 SQL Server 2012 数据库实例上允许发生更新，允许从任何站点更新已发布表中的任何行，并以最少的管理员干预启用冲突解决，则应选择哪种发布类型？
A. 事务发布
B. 快照复制
C. 对等发布
D. 合并发布

4. SQL Server 2012 支持哪些形式的异构复制？
A. 来自 IBM DB2 发布服务器的快照复制
B. 来自 Oracle 发布服务器的合并复制
C. 来自 Oracle 发布服务器的事务复制
D. 来自 IBM DB2 发布服务器的对等复制

## 案例场景

在以下案例场景中，你将应用所学的关于规划服务器安装和升级的知识。可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：Coho Vineyard 的数据库镜像

你是 Coho Vineyard 的数据库管理员。你刚刚将 Winery 数据库从运行 SQL Server 2005 的主机服务器迁移到名为 Sydney-SQL-A 且运行 SQL Server 2012 的新服务器。你的组织购买了两台额外服务器，名为 Sydney-SQL-B 和 Sydney-SQL-C。你在这两台服务器上都安装了 SQL Server 2012，这些服务器将托管各自的数据库，但你也将使用它们以镜像配置支持 Winery 数据库。你希望以以下方式配置镜像会话：

- Sydney-SQL-A 上的默认实例将充当主实例。
- Sydney-SQL-B 上的默认实例将充当镜像实例。
- Sydney-SQL-C 上的默认实例将充当见证实例。

你已按如下方式配置每个实例上的 SQL Server 服务帐户：

- SQL Server 服务使用名为 cohovineyard\syd-sql-a 的域帐户。
- SQL Server 服务使用名为 cohovineyard\syd-sql-b 的域帐户。
- SQL Server 服务使用名为 cohovineyard\syd-sql-c 的域帐户。

考虑到这些信息，请回答以下问题：

1. 必须在实例 Sydney-SQL-B 上创建哪些登录名？
2. 应设置哪种模式以确保当实例 Sydney-SQL-A 不可用时可以发生自动故障转移？
3. 当必须应用需要重新启动服务器 Sydney-SQL-A 的软件更新时，应使用哪个 Transact-SQL 语句将 Sydney-SQL-B 设为主实例？

### 案例场景 2：Tailspin Toys 的数据库复制

Tailspin Toys 在墨尔本、悉尼、珀斯、阿德莱德、布里斯班和霍巴特设有办事处。每个办事处都有自己的 SQL Server 2012 Enterprise 版实例。Tailspin Toys 有三个数据库，必须在每个城市中托管。这些数据库具有以下属性：

- Airplanes 在墨尔本办事处频繁更新。在任何其他办事处均不更新。其他办事处必须跟上墨尔本办事处所做的更改。





- Hovercraft 在每个工作日的下午 6:00 到 7:00 之间在布里斯班办公室更新。不在任何其他办公室更新。其他办公室需要在第二天营业开始前获得更新。

- Multicopters 所有站点都必须能够更新此数据库。如果在不同办公室更新同一行时发生冲突，应用于阿德莱德办公室的更新应优先。

记住这些信息后，回答以下问题：

- 1. 应该为 Airplanes 数据库使用哪种类型的复制？
- 2. 应该为 Hovercraft 数据库使用哪种类型的复制？
- 3. 应该为 Multicopters 数据库使用哪种类型的复制？

## 建议的实践

为了帮助您成功掌握本章中介绍的考试目标，请完成以下任务。

## 实现数据库镜像

在完成以下实践中的每个任务之前，列出您将采取的步骤来完成任务。完成任务后，评估您预测必要步骤的准确性。

- 实践 1 使用适当的存储过程在 SQL-A 和 SQL-B 实例上配置镜像监控。

- 实践 2 将实例 SQL-CORE 配置为 AdventureMirror 数据库镜像会话的见证服务器。

## 实现复制

在完成以下实践中的每个任务之前，列出您将采取的步骤来完成任务。完成任务后，评估您预测必要步骤的准确性。

- 实践 1 在 SQL-A 的默认实例上创建名为 AdvWksMergeRepl 的 AdventureWorks2012 数据库副本。为此数据库创建合并复制发布。在 SQL-B 的默认实例上订阅此发布。

- 实践 2 在 SQL-A 的默认实例上创建名为 AdvWksP2PRepl 的 AdventureWorks2012 数据库副本。为此数据库创建对等复制发布。在 SQL-B 的默认实例上订阅此发布。

## 答案

本部分包含本章课程复习问题的答案和案例场景的解决方案。

## 第 1 课

### 1. 正确答案：B

- A. 错误：不应使用 WITH RECOVERY 选项。在准备镜像实例时还原已备份的数据库时，必须使用 WITH NORECOVERY 选项。

- B. 正确：在准备镜像实例时，必须使用 WITH NORECOVERY 选项还原数据库。

- C. 错误：不应使用 WITH STANDBY 选项。在准备镜像实例时还原已备份的数据库时，必须使用 WITH NORECOVERY 选项。

- D. 错误：不应使用 WITH KEEP_REPLICATION 选项。在准备镜像实例时还原已备份的数据库时，必须使用 WITH NORECOVERY 选项。

### 2. 正确答案：D

- A. 错误：当 SQL Server Agent 帐户不是 Active Directory 域的成员时，必须使用证书身份验证。

- B. 错误：基于域和本地帐户都可以用作 SQL Server Agent 服务帐户，因此使用 Server Core 主机操作系统不足以要求证书身份验证。

- C. 错误：托管服务帐户是域帐户。当 SQL Server Agent 帐户不是 Active Directory 域的成员时，必须使用证书身份验证。

- D. 正确：虚拟帐户是可以与服务帐户一起使用的本地帐户。当 SQL Server Agent 帐户不是 Active Directory 域的成员时，必须使用证书身份验证。

### 3. 正确答案：C

- A. 错误：SQL Server Web 版可以充当见证实例，但此版本不支持高性能模式。

- B. 错误：SQL Server Standard 版支持高安全性和见证模式。此版本不支持高性能模式。

- C. 正确：SQL Server Enterprise 版支持高安全性、高性能和见证模式。

- D. 错误：SQL Server Business Intelligence 版支持高安全性和见证模式，但不支持高性能模式。

### 4. 正确答案：A

- A. 正确：必须在主实例上运行带有 SET WITNESS 选项的 ALTER DATABASE 语句，指定见证服务器上的终结点。

- B. 错误：不应在镜像实例上运行 ALTER DATABASE AdventureWorks2012 SET WITNESS = TCP://SQL-CORE:7024; 语句。必须在主实例上运行带有 SET WITNESS 选项的 ALTER DATABASE 语句，指定见证服务器上的终结点。

- C. 错误：不应在 SQL-CORE 上运行 ALTER DATABASE AdventureWorks2012 SET WITNESS = TCP://SQL-A:7024; 语句。必须在主实例上运行带有 SET WITNESS 选项的 ALTER DATABASE 语句，指定见证服务器上的终结点。

- D. 错误：不应在 SQL-CORE 上运行 ALTER DATABASE AdventureWorks2012 SET WITNESS = TCP://SQL-B:7024; 语句。需要在主实例上运行带有 SET WITNESS 选项的 ALTER DATABASE 语句，指定见证服务器上的终结点。

## 第 2 课

### 1. 正确答案：A

- A. 正确：当要在多个位置提供的数据库的大部分更新在短时间内发生时，快照复制是合适的。

- B. 错误：当订阅者必须跟上发布者上不断发生的更改时，事务发布是合适的。

- C. 错误：当所有订阅者都必须能够执行更新，并且数据已分区以确保不会发生冲突时，对等发布是合适的。

- D. 错误：当订阅者可能脱机但必须能够接受并转发更新到发布者，并且具有强大的冲突解决机制时，合并发布是合适的。

### 2. 正确答案：C

- A. 错误：当所有订阅者都必须能够执行更新，并且数据已分区以确保不会发生冲突时，对等发布是合适的。

- B. 错误：当要在多个位置提供的数据库的大部分更新在短时间内发生时，快照复制是合适的。

- C. 正确：当订阅者必须跟上发布者上不断发生的更改时，事务发布是合适的。

- D. 错误：当订阅者可能脱机但必须能够接受并转发更新到发布者，并且具有强大的冲突解决机制时，合并发布是合适的。

### 3. 正确答案：D

- A. 错误：事务发布是单向的，不支持来自订阅者的更新。

- B. 错误：快照复制是单向的，不支持来自订阅者的更新。

- C. 错误：对等复制不包含冲突解决机制，并要求对数据进行分区，以便订阅者之间不会发生冲突。

- D. 正确：合并发布允许在订阅者处处理更新，并包含冲突解决机制。

### 4. 正确答案：C

- A. 错误：SQL Server 2012 无法从 IBM DB2 发布者复制数据。

- B. 错误：SQL Server 2012 不支持异构合并复制。

- C. 正确：SQL Server 2012 支持充当来自 Oracle 发布者的事务复制的订阅者。

- D. 错误：SQL Server 2012 无法从 IBM DB2 发布者复制数据。SQL Server 2012 不支持异构对等复制。

## 案例场景 1

- 1. 必须为帐户 cohovineyard\yd-sql-a 和 cohovineyard\yd-sql-b 创建登录名，以便可以向主实例和见证实例授予终结点的权限。

- 2. 必须设置带有见证的高安全性模式以启用自动故障转移。

- 3. 使用 ALTER DATABASE Winery SET PARTNER FAILOVER; 语句在应用软件更新时使镜像实例成为主实例。

## 案例场景 2

- 1. 事务复制在这种情况下是合适的，因为更新发生在一个位置，但必须快速传播到其他位置。

- 2. 快照复制在这种情况下是合适的，因为更新在一个位置的短时间内发生，并且在其他分支机构必须更新之前会过去大量时间。

- 3. 合并复制在这种情况下是合适的，因为每个办公室都可以更新数据库，并且需要自动冲突解决。





## 群集和 AlwaysOn

### 本章考试目标：

- 实现 SQL Server 群集实例。
- 实现 AlwaysOn。

故障转移群集和 AlwaysOn 可用性组是使 Microsoft SQL Server 2012 数据库高度可用的两种策略。故障转移群集是一种更传统的方法，用于确保在服务器发生故障时数据库仍然可用。如果您计划部署故障转移群集实例，则必须先部署群集，然后使用与传统安装不同的方法安装 SQL Server 2012。

AlwaysOn 可用性组是 SQL Server 2012 中的新技术，同样依赖于故障转移群集技术。AlwaysOn 可用性组是数据库镜像的替代技术，其优势在于允许客户端对辅助副本进行只读访问。在本章中，您将学习如何部署这两种 SQL Server 2012 高可用性技术。

### 本章课程：

- 课程 1：群集 SQL Server 2012 328
- 课程 2：AlwaysOn 可用性组 346

### 开始之前

要完成本章中的练习，请确保您已：

- 已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 已完成第 1 章“规划和安装 SQL Server 2012”至第 7 章“镜像和复制”中各课末练习概述的设置任务。
- 已在 CONTOSO 域中部署两台名为 SQL-C 和 SQL-D 的新服务器。配置这些服务器的说明概述在本书简介中。

本章不需要其他配置。

### 课程 1：群集 SQL Server 2012

SQL Server 2012 故障转移群集实例是 SQL Server 2012 的一种特殊部署，它将数据库文件存储在共享存储设备上。如果托管一个数据库引擎实例的服务器发生故障，故障转移群集中的另一个数据库引擎实例将接管数据库文件并无缝继续为客户端请求提供服务。

### 学完本课后，您将能够：

- 为安装 SQL Server 2012 故障转移群集实例准备主机操作系统。
- 部署故障转移群集实例。
- 管理群集上的多个实例。
- 部署多子网故障转移群集。
- 故障排除故障转移群集。

预计课程时间：60 分钟

### 满足版本先决条件

您只能在特定版本的主机操作系统和 SQL Server 上部署故障转移群集实例。在规划故障转移群集实例的部署时，请记住：

- SQL Server 2012 Enterprise 版支持最多 16 个群集节点。此版 SQL Server 是您可以在支持多子网故障转移群集的生产环境中部署的唯一版本。
- SQL Server 2012 Business Intelligence 版支持故障转移群集最多两个节点。
- SQL Server 2012 Standard 版支持最多两个节点。
- Windows Server 2008 R2 Enterprise 版和 Datacenter 版支持故障转移群集。这些版本也支持多子网故障转移群集。
- Windows Server 2008 Enterprise 版和 Datacenter 版支持故障转移群集，但不支持多子网故障转移群集。

在将 SQL Server 部署为故障转移群集实例之前，您必须拥有一个功能正常的 Windows Server 故障转移群集。只有在此之后，您才能将 SQL Server 安装为故障转移群集实例。

> **详细信息 使用 SQL Server 2012 的 Windows Server 故障转移群集**
> 您可以在 http://msdn.microsoft.com/en-us/library/hh270278.aspx 上了解有关使用 SQL Server 2012 的 Windows Server 故障转移群集的更多信息。

### 作为共享存储的 Windows Server 2008 R2

除多子网故障转移群集的情况外，SQL Server 故障转移群集实例需要共享存储来托管数据库和日志文件。在生产环境中，您使用专用存储区域网络（SAN）设备来完成此任务。如果使用光纤通道 SAN，则使用供应商软件在 Microsoft Windows Server 2008 或 Windows Server 2008 R2 与 SAN 之间建立连接。如果使用 iSCSI，可以使用供应商提供的软件或服务器操作系统中包含的 iSCSI 发起器。使用 iSCSI 发起器进行连接的内容将在下一节“使用 iSCSI 发起器连接到 SAN”中介绍。

如果无法访问 SAN，可以通过安装 iSCSI 软件目标，使用 Windows Storage Server 2008 R2 作为 iSCSI 目标，该软件可从 Microsoft 网站下载。在 Hyper-V 环境中运行虚拟机时，可以使用此软件模拟来自 SAN 的 iSCSI 存储设备，而无需实际连接到传统部署的 SAN。

> **详细信息 下载 iSCSI 软件目标**
> 您可以在 http://www.microsoft.com/download/en/details.aspx?id=19867 下载 iSCSI 软件目标。

在运行 Windows Server 2008 R2 的计算机上安装 iSCSI 软件目标后，必须执行多个步骤来配置服务器，以便其他计算机可以连接并使用特别配置的虚拟硬盘文件作为 SAN 存储设备。

> **注意 iSCSI 目标**
> 配置 iSCSI 目标不太可能直接在 70-462 考试中涉及，但这是完成本章中群集相关练习的必要步骤。

配置 iSCSI 软件目标的第一步是在安装了 iSCSI 软件目标的计算机上配置带高级安全性的 Windows 防火墙规则。您可以通过从提升的命令提示符运行以下命令来完成此操作：

```
netsh advfirewall firewall add rule name="Microsoft iSCSI Software Target Service-TCP-3260" dir=in action=allow protocol=TCP localport=3260
netsh advfirewall firewall add rule name="Microsoft iSCSI Software Target Service-TCP-135" dir=in action=allow protocol=TCP localport=135
netsh advfirewall firewall add rule name="Microsoft iSCSI Software Target Service-UDP-138" dir=in action=allow protocol=UDP localport=138
netsh advfirewall firewall add rule name="Microsoft iSCSI Software Target Service" dir=in action=allow program="%SystemRoot%\System32\WinTarget.exe" enable=yes
netsh advfirewall firewall add rule name="Microsoft iSCSI Software Target Service Status Proxy" dir=in action=allow program="%SystemRoot%\System32\WfsStatusProxy.exe" enable=yes
```

在为将充当 iSCSI 目标的计算机配置了相应的防火墙规则后，可以通过执行以下步骤来配置 iSCSI 软件目标应用程序：

- 1. 从“管理工具”菜单打开 iSCSI 软件目标应用程序。
- 2. 右键单击图 8-1 中所示的 iSCSI 目标节点，然后选择“创建 iSCSI 目标”。单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_355_0.png)

图 8-1 iSCSI 目标控制台

- 3. 在“iSCSI 目标标识”页上，输入目标名称。
- 4. 在“iSCSI 发起器标识符”页上，单击“高级”。在“高级标识符”页上，单击“添加”。
- 5. 在“添加/编辑标识符”页上，输入将从网络访问 iSCSI 目标的主机的 IP 地址或完全限定域名 (FQDN)。添加多个发起器时，向导会显示警告。图 8-2 显示 sql-c.contoso.com 和 sql-d.contoso.com 已配置为标识符。单击“确定”返回到“iSCSI 发起器标识符”页；单击“下一步”，然后单击“完成”。

![](img/59f8a99a90772f125fba7c8bc5614a94_355_1.png)

图 8-2 高级标识符

要创建 iSCSI 逻辑单元号 (LUN)，请创建虚拟硬盘 (VHD) 并使其可用。请记住，必须提供一个用于存储仲裁信息的 LUN 和一个用于存储数据库文件的 LUN。要使用 iSCSI 软件目标提供 LUN，请执行以下步骤：

- 1. 在 iSCSI 软件目标控制台中，右键单击“设备”，然后选择“创建虚拟磁盘”。
- 2. 在“创建虚拟磁盘向导”的“文件”中，指定将作为 SAN 客户端存储设备的 VHD 文件路径，例如 d:\SAN\disk-one.vhd。
- 3. 在图 8-3 所示的“访问”页上，单击“添加”以添加 iSCSI 目标，允许通过网络连接到虚拟磁盘。单击“下一步”，然后单击“完成”。

![](img/59f8a99a90772f125fba7c8bc5614a94_356_0.png)

图 8-3 访问 iSCSI 目标

> 注意 iSCSI 软件目标
> iSCSI 软件目标包含在 Windows Server 2012 中，不需要单独下载。

### 使用 iSCSI 发起器连接到 SAN

iSCSI 发起器是内置于 Windows Server 2008 R2 和 Windows 7 操作系统中的组件，可用于通过 iSCSI 目标连接到 iSCSI LUN。在准备将充当 SQL Server 2012 故障转移群集群集节点的两台服务器时，可以将每台服务器配置为连接到同一 iSCSI LUN 以用于共享存储。要使用 iSCSI 发起器连接到 iSCSI LUN，请执行以下步骤：

- 1. 从“管理工具”菜单打开 iSCSI 发起器。如果提示配置 iSCSI 服务以自动启动，请单击“是”。





- 2. 在 iSCSI 发起程序属性的“目标”选项卡上，输入 iSCSI 目标的 IP 地址或 FQDN，然后单击“快速连接”。验证发现的目标是否正确，如图 8-4 所示，然后单击“完成”。

![](img/59f8a99a90772f125fba7c8bc5614a94_357_0.png)

图 8-4 已发现的目标

- 3. 在“卷和设备”选项卡上，单击“自动配置”，然后单击“确定”。

- 4. 验证卷在服务器管理器控制台的“磁盘管理”节点中可供联机和格式化。

> **部署故障群集实例前的更多信息**
>
> 可了解在部署 SQL Server 故障群集实例前必须执行的步骤，网址为 http://msdn.microsoft.com/en-us/library/ms189910(SQL.110).aspx。

## 创建 Windows Server 2008 R2 故障群集

创建用于托管 SQL Server 2012 故障群集的 Windows Server 2008 R2 故障群集的第一步是安装故障群集功能。可以通过服务器管理器控制台执行此操作，如图 8-5 所示，或在加载 ServerManager 模块时使用以下 Windows PowerShell 命令：

```
Add-WindowsFeature Failover-Clustering
```

![](img/59f8a99a90772f125fba7c8bc5614a94_358_0.png)

图 8-5 安装故障群集功能

若要配置故障群集，请执行以下步骤：

- 1. 将每个潜在节点连接到共享存储设备并安装故障群集功能后，从“管理工具”菜单打开“故障群集管理器”。

- 2. 在“故障群集管理器”控制台中，单击“操作”菜单中的“创建群集”。

- 3. 在“选择服务器”页上（如图 8-6 所示），输入将参与群集的节点名称。

![](img/59f8a99a90772f125fba7c8bc5614a94_358_1.png)

图 8-6 选择群集节点

- 4. 选择是否执行验证测试。

> **验证测试的更多信息**
>
> 仅当希望 Microsoft 支持群集配置时，验证测试才是必需的，但应使用这些测试来识别任何可能偏离最佳实践的情况。

- 5. 在“用于管理群集的访问点”页上，输入群集的名称和 IP 地址，如图 8-7 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_359_0.png)

图 8-7 群集管理访问点

- 6. 在“确认”页上，验证设置并单击“下一步”以让向导创建群集。

### 快速检查

- SQL Server 2012 的哪些版本支持两节点以上的故障群集？

### 快速检查答案

- 只有 SQL Server 2012 Enterprise 版支持两节点以上的故障群集。

## 安装 SQL Server 故障群集

安装 SQL Server 故障群集涉及从 SQL Server 安装中心执行两个安装步骤。必须先运行高级群集准备向导。完成此向导后，必须再运行高级群集完成向导。在运行第一个和第二个向导之间，可能需要重新启动主机服务器。

如果希望在故障群集实例上支持协议加密，则必须在运行高级群集准备向导之前，在将托管故障群集实例的每个节点上安装使用实例名作为完全限定域名的证书。

若要准备 SQL Server 故障群集，请执行以下步骤：

- 1. 确保已安装 Microsoft .NET Framework 3.5.1 功能。

- 2. 在群集的第一个节点上，从安装介质运行 setup.exe。

- 3. 在 SQL Server 安装中心的“高级”区域中（如图 8-8 所示），单击“高级群集准备”。

![](img/59f8a99a90772f125fba7c8bc5614a94_360_0.png)

图 8-8 高级群集准备

- 4. 在“产品密钥”页上，输入产品密钥或指定使用评估版。在“许可条款”页上，选择“我接受许可条款”，安装任何必要的更新，并查看安装支持规则警告。

- 5. 在“功能选择”页上，选择要在故障群集上安装的 SQL Server 功能。

- 6. 在“实例配置”页上，选择实例的属性。

- 7. 查看磁盘空间要求。

- 8. 在“服务器配置”页上，指定用于服务帐户的特别配置的域帐户。

- 9. 查看错误报告页。

- 10. 在“准备安装”页上（如图 8-9 所示），单击“安装”。

![](img/59f8a99a90772f125fba7c8bc5614a94_361_0.png)

图 8-9 准备故障群集安装

- 11. 进程完成后，可能需要重新启动服务器。
- 12. 在将参与群集的每个节点上重复此过程。

## 完成安装

在将参与故障群集的每个节点上完成高级群集准备过程后，返回拥有共享磁盘的群集节点，并执行以下步骤：

- 1. 在 SQL Server 安装中心的“高级”页上，单击“高级群集完成”。安装支持规则运行后，单击“确定”，然后单击“下一步”。
- 2. 在“群集节点配置”页上（如图 8-10 所示），指定将在网络上标识故障群集的 SQL Server 实例名和 SQL Server 网络名。此网络名必须不同于任何预先存在的群集资源名。单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_362_0.png)

图 8-10 群集节点配置

- 3. 在“群集资源组”页上，为新群集资源组输入新名称。
- 4. 在“群集磁盘选择”页上（如图 8-11 所示），指定将用作数据库默认驱动器的磁盘。

![](img/59f8a99a90772f125fba7c8bc5614a94_362_1.png)

图 8-11 群集磁盘选择

- 5. 在“群集网络配置”页上，为群集资源指定 IP 地址。
- 6. 在“服务器配置”页上，验证是否设置了正确的排序规则，然后单击“下一步”。
- 7. 在“数据库引擎配置”页上，指定身份验证模式和 SQL Server 管理员。
- 8. 在“准备安装”页上（如图 8-12 所示），验证配置设置，然后单击“安装”。

![](img/59f8a99a90772f125fba7c8bc5614a94_363_0.png)

图 8-12 最终群集配置

必须只运行一次高级群集完成向导，因为这将配置使用高级群集准备向导准备的所有节点。

> **SQL Server 故障群集安装的更多信息**
>
> 可了解有关 SQL Server 故障群集实例部署详细信息的更多内容，网址为 http://msdn.microsoft.com/en-us/library/hh231721(SQL.110).aspx。

## 多子网故障群集

多子网故障群集是一种特殊配置，其中故障群集中的每个节点位于不同的 TCP/IP 子网上。多子网故障群集不使用共享存储。在配置多子网故障群集时，必须使用另一种解决方案在不同子网上的实例之间复制数据。

## 注意：伸展群集

*伸展群集是指地理分布式群集的术语。*

多子网故障群集仅在 SQL Server 2012 Enterprise 版和 Windows Server 2008 R2 Enterprise 或 Datacenter 版的生产环境中受支持。如果主机操作系统运行的是 Windows Server 2008，则无法部署多子网故障群集。在配置多子网故障群集时运行“创建新的 SQL Server 故障群集(设置)向导”时，必须确保 IP 地址资源依赖项设置为 OR。

可以在同时托管多子网故障群集实例的服务器上部署独立实例。此配置的挑战之一是确保通信无缝进行，并且多子网故障群集实例与安装在同一主机上的任何独立实例之间不发生冲突。可以通过将独立实例配置为使用非默认固定端口，并让多子网故障群集实例使用端口 1433，来最大限度地降低冲突发生的可能性。

> **多子网故障群集的更多信息**
>
> 可了解有关多子网故障群集的更多内容，网址为 http://msdn.microsoft.com/en-us/library/ff878126.aspx。

## 执行手动故障转移

可以使用“故障群集管理器”将群集资源从一个节点故障转移到另一个节点。例如，若要将 SQLCRG 资源从 SQL-C 故障转移到 SQL-D，请执行以下步骤：

- 1. 从“管理工具”菜单打开“故障群集管理器”。
- 2. 单击 SQLCRG 节点。在“操作”窗格中，单击“将此服务或应用程序移动到另一个节点”，然后单击“移动到节点 SQL-D”。
- 3. 在“请确认操作”对话框中（如图 8-13 所示），单击“将 SQLCRG 移动到 SQL-D”。

![](img/59f8a99a90772f125fba7c8bc5614a94_364_0.png)

图 8-13 移动群集资源





- 4. 验证 SQLCRG 在另一个节点上已联机。

> **考试提示**
> 在安装了 FailoverClusters 模块时，可以使用 Move-ClusterGroup PowerShell cmdlet 将资源从一个节点移动到另一个节点。例如，要将 SQLCRG 资源从节点 SQL-C 移动到节点 SQL-D，请发出以下命令：
> Move-ClusterGroup SQLCRG -SQL-D

## 排查故障转移群集

如果主节点遭受无法修复的硬件故障而发生故障转移，则应执行以下步骤：

- 1. 从故障转移群集实例中驱逐失败的节点。可以在故障转移群集管理器中右键单击失败的节点，选择“移动操作”，然后选择“驱逐节点”。
- 2. 验证失败的节点已成功从故障转移群集中驱逐。
- 3. 更换故障硬件，然后使用故障转移群集管理器控制台将失败的节点重新添加到原始群集。
- 4. 将节点添加到原始群集后，运行 SQL Server 安装程序以将失败的节点重新接纳到故障转移群集实例。

> **更多信息：排查故障转移群集**
> 可以在 http://msdn.microsoft.com/en-us/library/ms189117(SQL.110).aspx 上了解有关排查故障转移群集的详细信息。

仲裁失败是一种更复杂的情况，通常由持续的通信故障或群集节点的问题配置引起。必须手动解决仲裁失败，方法是执行以下步骤：

- 1. 在单个节点上使用强制仲裁启动 Windows Server 故障转移群集。方法是在故障转移群集管理器的“操作”窗格中选择“强制群集启动”。
- 2. 在可以与使用强制仲裁启动的节点通信的其他节点上启动 Windows Server 故障转移群集服务。
- 3. 配置新的仲裁模式和节点投票配置，以反映仲裁拓扑的实际情况。例如，如果由于持续的通信故障导致两个节点经常不可用，请重新配置仲裁模式和投票分配以纠正此问题。

## 实践 构建 SQL Server 2012 故障转移群集

在此实践中，你将创建 Windows Server 故障转移群集，然后部署 SQL Server 故障转移群集实例。部署故障转移群集实例后，将执行故障转移。

### 练习 1 为故障转移群集配置 iSCSI 卷

在此练习中，你将配置 iSCSI 卷，以便它们可以用作 Windows Server 故障转移群集中的共享存储。你还将配置防火墙规则和服务帐户。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 DC。
- 2. 确保 SQL-C 和 SQL-D 计算机帐户已包含在 SQL Server 组织单位 (OU) 中。
- 3. 下载并安装 iSCSI 软件目标。
- 4. 创建名为 C:\SAN 的文件夹。
- 5. 在 DC 上，为 TCP 端口 135 和 3260 以及以下可执行文件配置入站规则：
    - %systemroot%\System32\WinTarget.exe
    - %systemroot%\System32\WTStatusProxy.exe
- 6. 在 DC 上，创建名为 DC-TARGET 的 iSCSI 目标，并将其配置为 sql-c.contoso.com 和 sql-d.contoso.com 可访问。
- 7. 创建名为 c:\SAN\disk-one.vhd 的虚拟磁盘。将大小设置为 2 GB。允许访问 DC-TARGET iSCSI 目标。
- 8. 创建名为 c:\SAN\disk-two.vhd 的虚拟磁盘。将大小设置为 10 GB。允许访问 DC-TARGET iSCSI 目标。
- 9. 在 SQL-C 和 SQL-D 上，使用 iSCSI 启动器连接到域控制器作为目标。
- 10. 在 SQL-C 的服务器管理器控制台中使用“磁盘管理”节点，使两个卷都联机，初始化它们，并创建使用 NTFS 文件系统格式化的新简单卷。
- 11. 使用 DNS 控制台为地址 sql-cluster.contoso.com 创建映射到 IP 地址 10.10.10.111 的 DNS A 记录。
- 12. 使用 Active Directory 用户和计算机创建名为 SQL-Cluster、密码为 Pa$$w0rd 的用户帐户。
- 13. 编辑 SQL-POLICY 组策略对象 (GPO) 中的“计算机配置\Windows 设置\安全设置\本地策略\用户权限分配\作为服务登录”策略，并向 SQL-Cluster 用户帐户授予“作为服务登录”权限。

### 练习 2 配置 Windows Server 2008 R2 故障转移群集

在此练习中，你将使用上一练习中配置的共享存储设备配置 Windows Server 2008 R2 故障转移群集。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录后，在 SQL-C 和 SQL-D 上安装故障转移群集和 .NET Framework 3.5.1 功能。

- 2. 从故障转移群集管理器控制台运行“创建群集向导”。使用以下属性配置故障转移群集：
    - 群集服务器：SQL-C 和 SQL-D
    - 群集名称：SQL-Cluster
    - 群集 IP 地址：10.10.10.111

### 练习 3 SQL Server 故障转移群集高级群集准备

在此练习中，你将在将参与故障转移群集实例的节点上运行高级群集准备过程。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-C 和 SQL-D。

- 2. 从 SQL Server 安装中心，在 SQL-C 和 SQL-D 上使用以下选项运行高级群集准备：
    - 安装数据库引擎服务、SQL Server 复制、管理工具 - 基础和管理工具 - 完整功能。
    - 使用默认实例及其默认设置。
    - 为 SQL Agent 和数据库引擎服务帐户使用 CONTOSO\SQL-Cluster 帐户。

- 3. 可能需要重新启动 SQL-C 和 SQL-D 才能完成高级群集准备。

### 练习 4 SQL Server 故障转移群集高级群集完成

在此练习中，你将完成故障转移群集实例安装过程。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-C。

- 2. 验证 SQL-C 控制将与群集一起使用的两个 SAN 磁盘。

- 3. 在 SQL Server 安装中心的“高级”页上，运行高级群集完成并提供以下设置：
    - SQL Server 网络名称：SQL2012Cluster
    - 群集资源组名称：SQL2012CRG
    - 群集网络配置 IP 地址：10.0.0.120，子网掩码为 255.255.255.0
    - 使用 Windows 身份验证模式；将 CONTOSO\Kim_Akers 设置为 SQL Server 管理员

- 4. 安装完成后，打开故障转移群集管理器，验证 SQLCRG 服务已联机，如图 8-14 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_368_0.png)

图 8-14 验证群集配置

### 练习 5 执行群集故障转移

在此练习中，你将执行故障转移群集实例的故障转移。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-C。
- 2. 使用故障转移群集管理器将 SQLCRG 资源从 SQL-C 移动到 SQL-D。
- 3. 验证 SQLCRG 在另一个节点上已联机，并且当前所有者设置为 SQL-D。
- 4. 使用相应的 PowerShell cmdlet 将 SQLCRG 资源从 SQL-D 移回 SQL-C。

## 课程总结

- 必须在安装故障转移群集实例之前创建 Windows Server 故障转移群集。
- Windows Server 2008 企业版和数据中心版以及 Windows Server 2008 R2 企业版和数据中心版可以充当故障转移群集实例的主机操作系统。
- 若要安装故障转移群集实例，请先在所有节点上运行高级群集准备，然后在控制共享存储设备的节点上运行高级群集完成。
- 多子网故障转移群集的节点位于不同的 TCP/IP 子网上。
- 使用故障转移群集管理器控制台或 Move-ClusterGroup PowerShell cmdlet 执行手动故障转移。
- 发生硬件故障时，将失败的节点从群集中驱逐，然后在修复后重新加入它，再重新安装 SQL Server。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

- 1. 可以使用以下哪种操作系统作为 SQL Server 2012 多子网故障转移群集实例的主机操作系统？
    - A. Windows 7 企业版
    - B. Windows Server 2008 企业版
    - C. Windows Server 2008 R2 企业版
    - D. Windows Vista 旗舰版

- 2. 可以使用以下哪个 Windows PowerShell 命令将 SQL Server 故障转移群集实例从一个节点故障转移到另一个节点？
    - A. Move-ClusterGroup
    - B. Move-ClusterResource
    - C. Move-ClusteredSharedVolume
    - D. Move-ClusterVirtualMachineRole

- 3. 四节点 SQL Server 故障转移群集实例的主节点由于硬件故障而失败。更换硬件将在 48 小时后才到达。应首先采取以下哪个步骤来补救此情况？
    - A. 驱逐失败的节点。
    - B. 驱逐新的主节点。




- C. 在失败节点上重新安装 SQL Server。
- D. 将失败节点加入群集。

4. 已将服务器 SYD-A 和 SYD-B 配置为 Windows Server 故障转移群集的成员。服务器 SYD-B 控制共享磁盘资源。你将在这些服务器上将 SQL Server 2012 部署为故障转移群集实例。为了实现此目标，必须执行以下哪些步骤？（每个正确答案均构成完整解决方案的一部分。全部选出。）

- A. 在 SYD-A 上运行高级群集准备。
- B. 在 SYD-B 上运行高级群集准备。
- C. 在 SYD-A 上运行高级群集完成。
- D. 在 SYD-B 上运行高级群集完成。

### 第 2 课：AlwaysOn 可用性组

本课介绍 AlwaysOn 可用性组，这是 SQL Server 2012 中的新增高可用性功能。在本课中，你将了解实施 AlwaysOn 的基础结构要求以及启用 AlwaysOn 功能所需的步骤。

### 本课结束后，你将能够：

- 配置实例以支持 AlwaysOn 可用性组。
- 创建和配置可用性组。
- 从可用性组中添加和删除数据库。
- 执行可用性组故障转移。

预计课程时间：60 分钟

## 什么是 AlwaysOn 可用性组？

AlwaysOn 可用性组是数据库镜像的替代方案。可用性组是一组用户数据库（称为可用性数据库），这些数据库可以一起故障转移。与仅限于主数据库和镜像数据库的镜像不同，可用性组支持一组读写主数据库和最多四组辅助数据库。可用性组还允许你配置一组或多组辅助数据库，以便它们可用于只读操作。

故障转移按副本级别进行，副本中的所有数据库都会故障转移。数据库故障转移不是由与单个数据库相关的问题（例如数据库文件或事务日志损坏）引起的，而是由实例级别的因素引起的，这与普通故障转移群集的情况相同。可用性组支持自动故障转移。

虽然必须在驻留在故障转移群集上的实例上部署 AlwaysOn 可用性组，但通常不会在故障转移群集实例上部署可用性组。换句话说，即使你使用群集部署 AlwaysOn，也会在使用第 1 章中概述的典型方法部署的实例上安装可用性组，而不是使用本章第 1 课“群集 SQL Server 2012”中概述的高级群集准备和高级群集完成流程。你可以在不包含共享存储资源的 Windows Server 故障转移群集上部署 AlwaysOn 可用性组。

### 详细信息 AlwaysOn 可用性组

你可以在 http://msdn.microsoft.com/en-us/library/hh510230.aspx 上了解有关可用性组的更多信息。

## 满足可用性组先决条件

对于生产环境，只有 SQL Server 2012 Enterprise 版支持 AlwaysOn 可用性组。在规划 AlwaysOn 可用性组的部署时，主机服务器必须满足以下条件：

- 主机服务器不能是域控制器。
- 每个主机服务器必须是 Windows Server 故障转移群集中的参与节点。故障转移群集仅在 Windows Server 2008 Enterprise 和 Datacenter 版以及 Windows Server 2008 R2 上受支持。
- 必须确保已将相应的修补程序应用到主机服务器操作系统。

虽然这不是要求，但最佳实践是确保参与可用性组的所有主机系统都能处理相同的工作负载，并为主机系统提供专用于可用性组流量的独立网络适配器。你还应在托管与可用性组相关的 DNS 记录的区域上配置 60 秒的生存时间 (TTL)。

如果必须为可用性组支持 Kerberos 身份验证，则必须执行以下额外步骤：

- 每个参与实例上的 SQL Server 服务必须使用相同的域帐户。
- 必须使用作为每个实例 SQL Server 服务帐户的域帐户，手动为可用性组侦听器的虚拟网络名称 (VNN) 注册服务主体名称 (SPN)。

如果使用默认的 NTLM 身份验证选项，则不需要执行这些步骤。

### 详细信息 可用性组先决条件

你可以在 http://msdn.microsoft.com/en-us/library/ff878487.aspx 上了解有关可用性组先决条件的更多信息。

## 配置可用性模式

AlwaysOn 可用性组支持与数据库镜像类似的模式。适当的可用性模式类型取决于数据丢失和事务延迟要求。你按每个可用性副本的基础配置可用性模式。AlwaysOn 可用性组支持以下可用性模式：

- **异步提交模式** 当你必须将可用性副本放在地理位置分散的位置时，此模式适用。当你将所有辅助副本配置为使用异步提交模式时，主副本不会等待辅助副本强制写入日志（将日志记录写入磁盘），并将以最小事务延迟运行。如果你将主副本配置为使用异步提交模式，则无论你在每个辅助副本上配置了哪种模式，所有副本的事务都将异步独立提交。

### 同步提交模式

此模式会增加事务延迟，但在发生自动故障转移时最大限度地减少数据丢失的可能性。使用此模式时，每个事务在写入本地日志文件之前会应用到辅助副本。主副本会验证事务是否已应用到辅助副本，然后再进入 SYNCHRONIZED 状态。

你可以在可用性组属性页面上配置可用性模式，如图 8-15 所示。你也可以使用带有 AVAILABILITY_MODE 选项的 ALTER AVAILABILITY GROUP Transact-SQL 语句来更改可用性模式。例如，要将 AG-Alpha 可用性组的 SQL-C\AlwaysOn 副本的可用性模式更改为同步提交，请执行以下语句：

```
ALTER AVAILABILITY GROUP AG-ALPHA MODIFY REPLICA ON 'SQL-C\AlwaysOn' WITH
( AVAILABILITY_MODE = SYNCHRONOUS_COMMIT );
```

![](img/59f8a99a90772f125fba7c8bc5614a94_373_0.png)

图 8-15 同步提交可用性模式

> 详细信息 可用性模式
> 你可以在 http://msdn.microsoft.com/en-us/library/ff877931.aspx 上了解有关可用性模式的更多信息。

## 选择故障转移模式

可用性组在可用性副本级别进行故障转移。故障转移涉及另一个实例成为主副本，而原始主副本被降级为辅助副本。AlwaysOn 可用性组支持三种形式的故障转移：

- **自动故障转移** 这种形式的故障转移在无需管理员干预的情况下发生。自动故障转移期间不会发生数据丢失。仅当当前主副本和至少一个辅助副本配置的故障转移模式设置为 AUTOMATIC，并且至少一个设置为 AUTOMATIC 的辅助副本也已同步时，才支持自动故障转移。自动故障转移仅在主副本和副本处于同步提交模式时才能发生，如图 8-16 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_374_0.png)

图 8-16 带同步提交的自动故障转移

- **计划内手动故障转移** 这种形式的故障转移由管理员触发。计划内手动故障转移期间不会发生数据丢失。当你必须对主机实例执行需要使实例或主机服务器脱机或重新启动的维护操作时，会执行这种类型的故障转移。仅当至少一个辅助副本处于 SYNCHRONIZED 状态时，才能发生计划内手动故障转移。仅当主副本和副本实例处于同步提交模式时，才能执行计划内手动故障转移。

- **强制手动故障转移** 这种形式的故障转移涉及数据丢失的可能性。当没有辅助副本处于 SYNCHRONIZED 状态或主副本不可用时，请使用强制手动故障转移。这种类型的故障转移是唯一受支持的类型


如果在主副本上使用异步提交模式，或者唯一可用的副本使用异步提交模式。

若要使用 SQL Server Management Studio 执行手动故障转移，请执行以下步骤：

- 1. 连接到承载你要设为主副本的可用性组的从副本的服务器实例。
- 2. 右键单击可用性组，然后单击“故障转移”。这将启动“故障转移可用性组”向导。
- 3. 在“选择新主副本”页（如图 8-17 所示）上，选择要执行故障转移的实例，然后单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_375_0.png)

图 8-17 手动故障转移

你可以在要设为主实例的副本实例上使用带有 FAILOVER 选项的 ALTER AVAILABILITY GROUP 语句。例如，要执行 AG-Alpha 可用性组的手动故障转移，请执行以下语句：

```
ALTER AVAILABILITY GROUP AG-Alpha FAILOVER;
```

你可以使用 Switch-SqlAvailabilityGroup PowerShell cmdlet 执行手动故障转移。例如，要将可用性组 AG-Alpha 手动故障转移到 SQL-D\AlwaysOn 实例，请执行以下命令：

```
Switch-SqlAvailabilityGroup -Path SQLSERVER:\SQL\<SQL-D\AlwaysOn\AvailabilityGroups\AG-Alpha
```

若要使用 SQL Server Management Studio 执行强制故障转移，请执行以下步骤：

- 1. 连接到承载你要设为主副本的可用性组的从副本的服务器实例。
- 2. 右键单击可用性组，然后单击“故障转移”。这将启动“故障转移可用性组”向导。
- 3. 在“选择新主副本”页上，选择要执行故障转移的实例。
- 4. 在“确认潜在数据丢失”页（如图 8-18 所示）上，选择“单击此处确认带有潜在数据丢失的故障转移”，然后单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_376_0.png)

图 8-18 确认潜在数据丢失

你可以在要设为主实例的副本实例上使用带有 FORCE_FAILOVER_ALLOW_DATA_LOSS 选项的 ALTER AVAILABILITY GROUP 语句来强制故障转移。例如，要强制 AG-Alpha 可用性组故障转移，请执行以下语句：

```
ALTER AVAILABILITY GROUP AG-Alpha FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

你可以使用带有 AllowDataLoss 选项的 Switch-SqlAvailabilityGroup PowerShell cmdlet 来强制故障转移。例如，要将可用性组 AG-Alpha 强制故障转移到 SQL-D\AlwaysOn 实例，请执行以下命令：

```
Switch-SqlAvailabilityGroup -Path SQLSERVER:\SQL-D\AlwaysOn\AvailabilityGroups\AG-Alpha -AllowDataLoss
```

如果你不希望收到提示（例如在脚本中使用命令时），也可以在上述 PowerShell 命令中使用 Force 选项。

**更多信息 故障转移模式**
你可以在 http://msdn.microsoft.com/en-us/library/hh213151.aspx 上了解有关故障转移模式的更多信息。

## 配置可读的从副本

可读的从副本可以处理数据库访问的只读请求，从而使你能够将只读工作负载从主副本卸载。你可以从“可用性组属性”对话框中将从副本配置为可读，如图 8-19 所示。配置可读的从副本时有三个选项：否、是和仅读取意向。是与读取意向之间的区别在于，当你配置读取意向时，仅允许对从副本上的从数据库建立只读连接。当你配置“是”时，允许所有连接到从副本上的从数据库，但仅限于读取访问。

![](img/59f8a99a90772f125fba7c8bc5614a94_377_0.png)

图 8-19 可读的从副本

你可以使用带有 SECONDARY_ROLE 选项的 ALTER AVAILABILITY GROUP Transact-SQL 语句为副本配置可读的从副本属性。

更多信息 可读的从副本

你可以在 http://msdn.microsoft.com/en-us/library/ff878253.aspx 上了解有关可读的从副本的更多信息。

## 快速检查

- 当副本位于地理位置分散的站点时，哪种可用性模式更合适？

## 快速检查答案

- 异步提交模式更适合分布在地理位置分散拓扑中的可用性副本。

## 部署 AlwaysOn 可用性组

即使你已在 Windows Server 故障转移群集上部署所需的实例，部署 AlwaysOn 可用性组也涉及按顺序执行多项任务。这些任务如下：

- 创建镜像终结点
- 启用 AlwaysOn
- 创建可用性组
- 创建可用性组侦听器
- 添加从副本

## 创建 AlwaysOn 终结点

除非你为每个 SQL Server 服务使用基于域的帐户，否则必须在创建 AlwaysOn 可用性组之前创建镜像终结点。如果你为将参与可用性组的所有 SQL Server 服务使用基于域的帐户，数据库引擎可以在可用性组创建过程中自动创建适当的镜像终结点。

在创建终结点之前，请检查实例上是否已有终结点，因为一个实例上只能有一个镜像终结点。你可以通过查询 sys.database_mirroring_endpoints 目录视图来检查实例上是否存在任何镜像终结点。

**注意 镜像终结点**

如果你使用 SQL Server 服务帐户的域帐户形式，则只能使用采用 Windows 身份验证的镜像终结点。如果你将本地帐户与 SQL Server 服务一起使用，则应配置基于证书的身份验证。你在第 7 章中了解了如何创建镜像终结点。

你可以从 SQL Server PowerShell 模块使用 New-SqlHadrEndpoint cmdlet 创建终结点。例如，要在实例 SQL\A\ALTERNATE 上创建名为 AlwaysOnEndpoint 且使用 TCP 端口 7028 的终结点，请发出以下命令：

```
$endpoint = New-SqlHadrEndpoint AlwaysOnEndpoint -Port 7028 -Path SQLSERVER:\SQL\SQL-A\ALTERNATE
```

创建终结点后，必须启动该终结点。你可以使用 Set-SqlHadrEndpoint cmdlet 执行此操作。例如，要启动前面示例中创建的终结点，请发出以下命令：

```
Set-SqlHadrEndpoint -InputObject $endpoint -State "Started"
```

**更多信息 创建 AlwaysOn 终结点**

你可以在 http://msdn.microsoft.com/en-us/library/hh510204.aspx 上了解有关为 AlwaysOn 创建镜像终结点的更多信息。

## 启用 AlwaysOn 可用性组

在创建 AlwaysOn 可用性组之前，必须在实例级别启用 AlwaysOn 可用性组功能。若要在实例上启用 AlwaysOn 可用性组，请执行以下步骤：

- 1. 在 SQL Server 配置管理器中，导航到 SQL Server 服务节点。
- 2. 右键单击与要在其上启用 AlwaysOn 可用性组的实例相关的 SQL Server 服务。
- 3. 在“AlwaysOn 高可用性”选项卡上，选择“启用 AlwaysOn 可用性组”，如图 8-20 所示。

此选项卡还应显示节点所属的故障转移群集的名称。

![](img/59f8a99a90772f125fba7c8bc5614a94_380_0.png)

图 8-20 启用 AlwaysOn

- 4. 现在必须重新启动 SQL Server 服务才能启用 AlwaysOn。启用 AlwaysOn 可用性组时，应一次只启用一个实例。然后应等待 SQL Server 服务重新启动后，再在将参与可用性组的其他实例上启用 AlwaysOn。

你还可以使用 SQL Server PowerShell 和 Enable-SqlAlwaysOn cmdlet 启用 AlwaysOn。例如，要在服务器 SQL-B 上的 ALTERNATE 实例上启用 AlwaysOn，请发出以下命令：

```
Enable-SqlAlwaysOn -Path SQLSERVER:\SQL\SQL-B\ALTERNATE
```

如果你选择在数据库引擎实例上禁用 AlwaysOn（无论是使用 Disable-SqlAlwaysOn PowerShell cmdlet 还是使用 SQL Server 配置管理器），都必须重新启动关联的 SQL Server 服务。

**更多信息 启用 AlwaysOn**

你可以在 http://msdn.microsoft.com/en-us/library/ff878259.aspx 上了解有关启用 AlwaysOn 的更多信息。

## 创建可用性组

在数据库引擎实例级别启用 AlwaysOn 后，你可以创建可用性组。若要使用 SQL Server Management Studio 创建可用性组，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，在承载主副本的实例上，展开 AlwaysOn 高可用性节点。
- 2. 右键单击可用性组，然后单击新建可用性组向导。





- 3. 在“指定可用性组名称”页面上，为可用性组提供名称。

- 4. 在“为可用性组选择用户数据库”页面（如图 8-21 所示），选择要添加到可用性组的数据库。除非能添加至少一个数据库，否则无法使用此向导创建可用性组。此页面还会告知数据库是否满足可用性组的先决条件，或者在添加之前是否必须进行备份。

![](img/59f8a99a90772f125fba7c8bc5614a94_381_0.png)

图 8-21 将数据库添加到可用性组

- 5. 在“指定副本”页面（如图 8-22 所示），单击“添加副本”。在“连接到服务器”对话框中，指定用于连接的凭据。添加将充当副本的实例。还可以使用此向导页面配置可用性组侦听器。

![](img/59f8a99a90772f125fba7c8bc5614a94_382_0.png)

图 8-22 指定副本

- 6. 在“选择初始数据同步”页面，指定允许所有副本的 SQL Server 服务帐户进行读/写访问的网络共享位置。

- 7. 在“验证”页面，验证除“检查侦听器配置”以外的所有进程是否已成功完成。有关如何创建可用性组侦听器的信息，请参阅本章中的“创建或添加可用性组侦听器”部分。

- 8. 查看摘要并完成向导。

如果数据库已加密或包含数据库加密密钥，则无法使用“新建可用性组向导”或“将数据库添加到可用性组向导”将数据库添加到可用性组。还无法使用“新建可用性组向导”添加为数据库和日志文件使用不同路径的副本。必须手动添加这些副本。有关如何执行此任务的信息，请参阅本章中的“添加辅助副本”部分。

> **更多信息** 新建可用性组向导
> 可在 http://msdn.microsoft.com/en-us/library/hh403415.aspx 上了解有关新建可用性组向导的详细信息。

可以使用 CREATE AVAILABILITY GROUP Transact-SQL 语句创建可用性组。例如，要创建具有以下属性的可用性组：

- - 名称：AG-BETA
- - 数据库：Saturn
- - 副本实例：SQL1.contoso.com\newinstance, SQL2.contoso.com\newinstance
- - 终结点 TCP 端口：7030
- - 故障转移模式：手动
- - 可用性模式：异步

执行以下 Transact-SQL 代码：

```
CREATE AVAILABILITY GROUP AG-BETA
FOR
    DATABASE Saturn
REPLICA ON
    'SQL1\newinstance' WITH
    (
        ENDPOINT_URL = 'TCP://sql1.contoso.com:7030',
        AVAILABILITY_MODE = ASYNCHRONOUS_COMMIT,
        FAILOVER_MODE = MANUAL
    ),
    'SQL2\newinstance' WITH
    (
        ENDPOINT_URL = 'TCP://sql2.contoso.com:7030',
        AVAILABILITY_MODE = ASYNCHRONOUS_COMMIT,
        FAILOVER_MODE = MANUAL
    );
GO
```

## 更多信息 使用 Transact-SQL 创建可用性组

可在 http://msdn.microsoft.com/en-us/library/ff878307.aspx 上了解有关使用 Transact-SQL 创建可用性组的详细信息。

## 创建或添加可用性组侦听器

可用性组侦听器是可用性组的网络连接终结点。客户端连接到侦听器，侦听器再将其连接到可用性组的主实例。可以使用 SQL Server Management Studio 为每个可用性组创建一个侦听器。如果需要为可用性组创建多个侦听器，可以使用 Windows PowerShell 或故障转移群集管理器控制台创建其他侦听器。

要创建可用性组侦听器，必须连接到托管主副本的数据库引擎实例。若要使用 SQL Server Management Studio 为现有可用性组创建侦听器，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，导航到 AlwaysOn 高可用性节点，然后展开可用性组节点。右键单击要为其创建侦听器的可用性组，然后单击“添加侦听器”。

- 2. 在“新建可用性组侦听器”页面（如图 8-23 所示），指定侦听器 DNS 名称和 TCP 端口。在“网络模式”框中，选择 DHCP 或静态 IP。如果使用静态 IP，请指定静态 IP 地址。

![](img/59f8a99a90772f125fba7c8bc5614a94_384_0.png)

图 8-23 可用性组侦听器

可以使用 ALTER AVAILABILITY GROUP Transact-SQL 语句将侦听器添加到现有可用性组。例如，要将名为 Beta-Listener 的侦听器添加到使用 IP 地址 10.0.0.222、子网掩码 255.0.0.0 和端口 7028 的 AG-Alpha 可用性组，请执行以下语句：

```
ALTER AVAILABILITY GROUP [AG-Alpha]
ADD LISTENER 'Beta-Listener' (with IP (('10.0.0.222','255.0.0.0')), PORT=7028);
GO
```

可以使用 New-SqlAvailabilityGroupListener cmdlet 创建可用性组侦听器。例如，要在 SQLC-AlwaysOn 实例上为 AG-Gamma 可用性组创建名为 Gamma-Listener 的新可用性组侦听器（使用 IP 地址 10.0.0.224、子网掩码 255.0.0.0 和端口 7030），请使用以下命令：

```
New-SqlAvailabilityGroupListener -Name Gamma-Listener -StaticIP '10.0.0.224/255.0.0.0' -Port 7030 -Path SQLSERVER:\\SQL\\SQLC-ALWAYSON\\AvailabilityGroups\\AG-Gamma
```

> **更多信息** 可用性组侦听器
> 可在 http://msdn.microsoft.com/en-us/library/hh213080.aspx 上了解有关可用性组侦听器的详细信息。

### 添加辅助副本

在以下条件下，可以将辅助副本添加到现有可用性组：

- - 可用性组的辅助副本少于四个。
- - 可用性组的主副本处于联机状态。
- - 已连接到将托管辅助副本的数据库引擎实例。
- - 将托管辅助副本的数据库引擎实例可以连接到主副本上的镜像终结点。
- - 已在将托管辅助副本的数据库引擎实例上启用 AlwaysOn 可用性组。

若要使用 SQL Server Management Studio 将辅助副本加入到可用性组，请执行以下步骤：

- 1. 在托管辅助副本的数据库引擎实例上，右键单击 AlwaysOn 高可用性\可用性组节点下的辅助副本，然后单击“加入到可用性组”。
- 2. 在“将副本加入到可用性组”对话框中，验证详细信息，然后单击“确定”。

可以使用 ALTER AVAILABILITY GROUP Transact-SQL 语句将辅助副本加入到可用性组。例如，要将 AG-Delta 可用性组加入，请在托管辅助副本的数据库引擎实例上执行以下 Transact-SQL 语句：

```
ALTER AVAILABILITY GROUP AG-Delta JOIN;
```

还可以使用 Join-SqlAvailabilityGroup cmdlet 将辅助副本加入到可用性组。例如，要将 SQL-E\AlwaysOn 实例加入到 AG-Delta 可用性组，请执行以下命令：

```
Join-SqlAvailabilityGroup -Path SERVER:\SQL\SQL-E\AlwaysOn -Name 'AG-Delta'
```

> **更多信息** 辅助副本
> 可在 http://msdn.microsoft.com/en-us/library/ff878473.aspx 上了解有关将辅助副本添加到可用性组的详细信息。

### 在故障转移群集实例上使用可用性组

虽然必须在是 Windows Server 故障转移群集成员的主机服务器上部署可用性组，但部署可用性组的实例通常不是故障转移群集实例。可以将可用性组与 SQL Server 故障转移群集实例配合使用，但无法使用所有可用性组功能。此方案适用以下限制：

- - 只有一个故障转移群集实例合作伙伴可以托管副本。故障转移合作伙伴不能为同一可用性组托管辅助副本。
- - 故障转移群集实例仅支持手动故障转移。无法配置 AlwaysOn 自动故障转移到故障转移群集实例上的副本。
- - 故障转移群集实例不支持使用“新建可用性组向导”、“将数据库添加到可用性组向导”或“将副本添加到可用性组向导”进行初始数据同步。

如果将故障转移群集实例与 AlwaysOn 可用性组配合使用，必须使用其他方法（例如备份和还原）在实例上准备辅助数据库，然后将该辅助数据库加入到可用性组。

> **更多信息** 故障转移群集实例和 AlwaysOn
> 可在 http://msdn.microsoft.com/en-us/library/ff929171.aspx 上了解有关故障转移群集实例和 AlwaysOn 的详细信息。

### 实践 部署 AlwaysOn 可用性组

在本实践中，你将部署 AlwaysOn 可用性组。

### 练习 1 为 AlwaysOn 可用性组做准备

在本练习中，你将为部署 AlwaysOn 可用性组准备服务器。要完成本练习，请执行以下步骤：

- 1. 在域控制器上，编辑 SQL-POLICY GPO。
-   A. 添加一个隔离连接安全规则，该规则要求对入站连接进行身份验证，并对所有配置文件使用计算机 (Kerberos V5) 身份验证请求对出站连接进行身份验证。
-   B. 创建一个基于入站端口的规则，如果连接安全且来自计算机 DC、SQL-A、SQL-B、SQL-C、SQL-D 和 SQL-CORE，则允许所有本地端口上的 TCP 流量（如图 8-24 所示）。在所有配置文件中启用此规则。





![](img/59f8a99a90772f125fba7c8bc5614a94_387_0.png)

图 8-24 隔离规则

- C. 创建一个基于入站端口的规则，如果连接安全且来自计算机 DC、SQL-A、SQL-B、SQL-C、SQL-D 和 SQL-CORE，则允许所有本地端口上的 UDP 流量。在所有配置文件中启用此规则。

- 2. 使用 Kim_Akers 用户帐户登录到服务器 SQL-C 和 SQL-D。

- 3. 从提升的命令提示符运行 gpupdate /force 以将新防火墙规则应用到这些计算机。

- 4. 在 SQL-C 的 C:\Share 目录中创建名为 Share 的新共享文件夹。配置共享，使 Contoso\SQL_CLUSTER 用户具有读/写访问权限。

- 5. 在 SQL-C 和 SQL-D 上安装名为 AlwaysOn 的新数据库引擎实例。将 Contoso\SQL_Cluster 配置为 SQL Server 服务帐户，并通过在每个服务器上从提升的命令提示符运行以下命令，将 Kim_Akers 配置为这些实例上的 SQL 管理员：

```
setup.exe /qs /ACTION=Install /FEATURES=SQLEngine /INSTANCENAME=AlwaysOn /
SQLSVCACCOUNT="CONTOSO\SQL_CLUSTER" /SQLSVCPASSWORD="Pa$$w0rd" /
SQLSYSADMINACCOUNTS="Contoso\Kim_Akers" /AGTSVCACCOUNT="NT AUTHORITY\NETWORK SERVICE" /IACCEPTSQLSERVERLICENSETERMS
```

- 6. 在服务器 SQL-C 上，使用 SQL Server Management Studio 连接到 SQL-C\AlwaysOn 实例。右键单击 SQL-C\ALWAYSON 节点，然后单击“启动 PowerShell”。使用以下命令在此实例上创建镜像终结点：

```
Endpoint = New-SqlHadrEndpoint AlwaysOnEndpoint -Port 7026 -Path
SQLSERVER:\Sql\SQL-C\ALWAYSON
Set-SqlHadrEndpoint -InputObject $endpoint -State "Started"
```

- 7. 在服务器 SQL-D 上，使用 SQL Server Management Studio 连接到 SQL-D\AlwaysOn 实例。右键单击 SQL-C\ALWAYSON 节点，然后选择“启动 PowerShell”。使用以下命令在此实例上创建镜像终结点：

```
$endpoint = New-SqlHadrEndpoint AlwaysOnEndpoint -Port 7026 -Path
SQLSERVER:\SQL\SQL-D\ALWAYSON
Set-SqlHadrEndpoint -InputObject $endpoint -State "Started"
```

- 8. 使用 SQL Server 配置管理器在 SQL-C 和 SQL-D 上的 SQL Server (ALWAYSON) 服务上启用 AlwaysOn 可用性组。

- 9. 使用 SQL Server 配置管理器重新启动 SQL-C 和 SQL-D 上的 SQL Server (ALWAYSON) 服务。

## 练习 2 创建数据库并将其添加到新的可用性组

在本练习中，你将创建一个数据库并将其添加到新创建的可用性组中。要完成本练习，请执行以下步骤：

- 1. 在 SQL-C\ALWAYSON 实例上，使用默认设置创建名为 Jupiter 的新数据库。

- 2. 对数据库 Jupiter 执行完整备份。

- 3. 使用新建可用性组向导创建名为可用性组 Alpha 的新可用性组。

- 4. 将 Jupiter 数据库添加到新的可用性组中。

- 5. 确保 SQL-C\ALWAYSON 和 SQL-D\ALWAYSON 已配置为副本。

- 6. 选择“完整”作为数据同步首选项，并使用 \\SQL-C\Share 作为可访问的网络位置。

## 练习 3 创建可用性组侦听器

在本练习中，你将为在上一个练习中配置的可用性组创建一个可用性组侦听器。要完成本练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 为可用性组 Alpha 可用性组创建一个可用性组侦听器，该侦听器使用以下属性：

  - 侦听器 DNS 名称: Alpha-Listener
  - 端口: 7028
  - 静态 IP: 10.0.0.222

## 练习 4 配置可用性和故障转移模式

在本练习中，你将配置可用性模式和故障转移模式，然后执行手动故障转移。要完成本练习，请执行以下步骤：

- 1. 配置可用性组 Alpha，使：

  - 两个实例都使用同步提交可用性模式。
  - SQL-C\AlwaysOn 使用自动故障转移模式。
  - SQL-D\AlwaysOn 是可读辅助副本。

- 2. 从主实例执行到副本实例的手动故障转移。

## 课程摘要

- AlwaysOn 可用性组功能是数据库镜像的替代方案。
- 可用性组仅在 SQL Server 2012 Enterprise 版中支持用于生产环境。
- 一个 AlwaysOn 可用性组可以有一个主副本和四个辅助副本。
- 必须在可用性组创建过程之前或期间创建镜像终结点。
- 可用性组副本可以包含多个数据库。
- 可以将辅助副本配置为可用于只读查询。
- 故障转移按副本为单位发生。
- 同步提交模式涉及更高的事务延迟，但允许手动和自动故障转移。
- 异步提交模式将事务延迟降至最低，适用于地理分布的群集，但仅支持强制故障转移。
- 可以使用 SQL Server Management Studio、ALTER AVAILABILITY GROUP Transact-SQL 语句或 Switch-SqlAvailabilityGroup PowerShell cmdlet 执行可用性组故障转移。
- 每个可用性组只能有一个侦听器。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

- 1. 可以使用哪个工具在 SQL Server 2012 实例上启用 AlwaysOn 可用性组？
  - A. SQL Server Management Studio
  - B. SQL Server 安装中心
  - C. SQL Server 配置管理器
  - D. SQL Server 数据工具

- 2. 可以使用哪个 Windows PowerShell cmdlet 执行手动可用性组故障转移？
  - A. Switch-SqlAvailabilityGroup
  - B. New-SqlHadrEndpoint
  - C. New-SqlAvailabilityGroupListener
  - D. Enable-SqlAlwaysOn

- 3. 在为部署 AlwaysOn 可用性组准备实例时，可以使用哪个 Windows PowerShell cmdlet 在实例上创建镜像终结点？
  - A. New-SqlAvailabilityGroupListener
  - B. Switch-SqlAvailabilityGroup
  - C. Enable-SqlAlwaysOn
  - D. New-SqlHadrEndpoint

- 4. 你将配置一个 AlwaysOn 可用性组，以支持从主副本到任何可用辅助副本的自动故障转移。应该为该可用性组中的副本配置以下哪些可用性模式？（每个正确答案都是完整解决方案的一部分。全部选出。）
  - A. 将主副本配置为使用异步提交可用性模式。
  - B. 将主副本配置为使用同步提交可用性模式。
  - C. 将辅助副本配置为使用异步提交可用性模式。
  - D. 将辅助副本配置为使用同步提交可用性模式。

## 案例场景

在以下案例场景中，你将应用所学的有关 SQL Server 群集实例和 AlwaysOn 的知识。你可以在本章末尾的“答案”部分找到这些问题的答案。

## 案例场景 1：Contoso 的故障转移群集实例

你正在 Contoso 设计故障转移群集实例解决方案。你将在墨尔本站点部署一个四节点故障转移群集。你还将部署一个在布里斯班、悉尼、阿德莱德和珀斯城市设有节点的故障转移群集实例。这些城市中的每一个都位于不同的 TCP/IP 子网上。

牢记这些事实，回答以下问题：

- 1. 应该部署哪个版本的 SQL Server 2012 以支持墨尔本站点的拟议群集配置？

- 2. 可以使用哪些主机操作系统来支持布里斯班、悉尼、阿德莱德和珀斯站点的拟议群集配置？

- 3. 在执行维护时，可以使用哪些工具执行手动故障转移？

## 案例场景 2：Fabrikam 的 AlwaysOn 可用性组

你正在规划 Fabrikam 的 AlwaysOn 可用性组部署。Fabrikam 想要在悉尼、布里斯班、堪培拉和墨尔本城市部署副本实例。Fabrikam 安全政策规定，必须为每个副本实例的 SQL Server 服务帐户使用本地虚拟帐户，而不是域安全帐户。Fabrikam 的首席信息官 (CIO) 希望你配置 AlwaysOn 可用性组，以便可以进行自动故障转移。

牢记这些事实，回答以下问题：

- 1. 可以使用哪些版本的 Windows Server 2008 R2 来支持拟议的配置？

- 2. 哪些因素会影响镜像终结点身份验证方法的选择？

- 3. 鉴于项目要求，应该在主副本和辅助副本上配置哪种可用性模式？

## 建议的实践

为了帮助你成功掌握本章中介绍的考试目标，请完成以下任务。

## 实现 SQL Server 群集实例

在完成以下实践中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- ■ 实践 1 在 Lesson 1 结束时的练习中创建的故障转移群集实例上创建一个新数据库。

- ■ 实践 2 关闭服务器 SQL-C。验证你在群集上创建的数据库在服务器 SQL-D 上仍然可用。

## 实现 AlwaysOn

在完成以下实践中的每个任务之前，列出你将采取的步骤来完成任务。完成任务后，评估你预测必要步骤的准确性。

- ■ 实践 1 创建一个新数据库并将其添加到可用性组 Alpha。

- ■ 实践 2 删除现有侦听器，并使用 Transact-SQL 为可用性组 Alpha 创建一个新侦听器。





本章包含本章课程复习问题的答案以及案例场景的解决方案。

## 第 1 课

### 1. 正确答案：C

- A. 错误：Windows 7 企业版不能用作多站点故障转移群集实例的主机操作系统。
- B. 正确：Windows Server 2008 企业版支持故障转移群集，但不支持多站点故障转移群集。
- C. 正确：Windows Server 2008 R2 企业版支持多站点故障转移群集。
- D. 错误：Windows Vista 旗舰版不能用作多站点故障转移群集实例的主机操作系统。

### 2. 正确答案：A

- A. 正确：Move-ClusterGroup cmdlet 使你能够将群集服务或应用程序从一个节点移动到故障转移群集中的另一个节点。你可以使用此 cmdlet 在一个节点与另一个节点之间执行 SQL Server 群集实例的手动故障转移。
- B. 错误：Move-ClusterResource cmdlet 使你能够将群集资源从一个群集应用程序移动到另一个群集应用程序，但不能将群集服务或应用程序从一个节点移动到另一个节点。
- C. 正确：Move-ClusterSharedVolume cmdlet 使你能够将群集共享卷的所有权从一个节点移动到另一个节点。你不能使用此 cmdlet 对 SQL Server 群集实例执行故障转移。
- D. 错误：Move-ClusterVirtualMachineRole cmdlet 使你能够将群集虚拟机移动到不同的群集节点。你不能使用此 cmdlet 对 SQL Server 群集实例执行故障转移。

### 3. 正确答案：A

- A. 正确：你应该驱逐失败的节点。完成此操作后，你可以修复服务器，将其重新加入群集，然后重新安装 SQL Server。
- B. 错误：你不应该驱逐新的主节点；你应该从群集中驱逐失败的节点。
- C. 错误：在驱逐节点、修复故障并将节点重新加入群集之前，你不应该在失败的节点上重新安装 SQL Server。
- D. 错误：在驱逐并修复节点之前，你不应该将失败的节点重新加入群集。

### 4. 正确答案：A、B 和 D

- A. 正确：你必须在所有将参与故障转移群集实例的节点上运行高级群集准备。
- B. 正确：你必须在所有将参与故障转移群集实例的节点上运行高级群集准备。
- C. 错误：你只在控制共享磁盘资源的节点上运行高级群集完成。因为 SQL-B 控制此资源，所以你不应该在 SYD-A 上运行此过程。
- D. 正确：你只在控制共享磁盘资源的节点上运行高级群集完成。

## 第 2 课

### 1. 正确答案：C

- A. 错误：你可以使用 SQL Server 配置管理器或 PowerShell 启用 AlwaysOn 可用性组。你不能使用 SQL Server Management Studio 执行此任务。
- B. 错误：你可以使用 SQL Server 配置管理器或 PowerShell 启用 AlwaysOn 可用性组。你不能使用 SQL Server 安装中心执行此任务。
- C. 正确：你可以使用 SQL Server 配置管理器或 PowerShell 启用 AlwaysOn 可用性组。
- D. 错误：你可以使用 SQL Server 配置管理器或 PowerShell 启用 AlwaysOn 可用性组。你不能使用 SQL Server 数据工具执行此任务。

### 2. 正确答案：A

- A. 正确：你使用 Switch-SqlAvailabilityGroup cmdlet 执行可用性组手动故障转移。
- B. 错误：你使用 New-SqlHadrEndpoint cmdlet 为 AlwaysOn 可用性组创建镜像终结点。你使用 Switch-SqlAvailabilityGroup cmdlet 执行可用性组手动故障转移。
- C. 错误：你使用 New-SqlAvailabilityGroupListener cmdlet 创建新的可用性组侦听器。你使用 Switch-SqlAvailabilityGroup cmdlet 执行可用性组手动故障转移。
- D. 错误：你使用 Enable-SqlAlwaysOn cmdlet 启用实例的 AlwaysOn。你使用 Switch-SqlAvailabilityGroup cmdlet 执行可用性组手动故障转移。

### 3. 正确答案：D

- A. 错误：你使用 New-SqlAvailabilityGroupListener cmdlet 创建新的可用性组侦听器。
- B. 错误：你使用 Switch-SqlAvailabilityGroup cmdlet 执行可用性组手动故障转移。
- C. 错误：你使用 Enable-SqlAlwaysOn cmdlet 在实例上启用 AlwaysOn。
- D. 正确：你使用 New-SqlHadrEndpoint cmdlet 为 AlwaysOn 可用性组创建镜像终结点。

### 4. 正确答案：B 和 D

- A. 错误：若要支持对任何可用的辅助副本进行自动故障转移，所有副本都必须使用同步提交模式。如果主副本使用异步提交模式，则无法发生自动故障转移。
- B. 正确：若要支持对任何可用的辅助副本进行自动故障转移，所有副本都必须使用同步提交模式。如果主副本使用异步提交模式，则无法发生自动故障转移。
- C. 错误：若要支持对任何可用的辅助副本进行自动故障转移，所有副本都必须使用同步提交模式。如果主副本使用异步提交模式，则无法发生自动故障转移。
- D. 正确：若要支持对任何可用的辅助副本进行自动故障转移，所有副本都必须使用同步提交模式。如果主副本使用异步提交模式，则无法发生自动故障转移。

### 案例场景 1

1. 必须部署 SQL Server 2012 企业版以支持拟议的群集配置，因为这是唯一支持四个节点的版本。
2. 必须支持多子网故障转移群集，这需要 Windows Server 2008 R2 企业版或数据中心版。Windows Server 2008 不支持多子网故障转移群集。
3. 可以使用故障转移群集管理器或 Move-ClusterGroup PowerShell cmdlet 执行手动故障转移。

### 案例场景 2

1. 可以使用 Windows Server 2008 R2 的企业版或数据中心版来支持拟议的配置。
2. 因为 SQL Server 服务使用本地帐户，所以必须为终结点使用基于证书的身份验证。
3. 鉴于自动故障转移的要求，必须配置同步提交可用性模式。

## 对 SQL Server 2012 进行故障排除

### 本章中的考试目标：

- 收集和分析故障排除数据。

在完美的世界中，你将能够安装 Microsoft SQL Server 而无需再做其他事情。但是，我们并不生活在完美的世界中，并且像任何系统一样，SQL Server 需要持续的管理和维护。在本章中，你将学习如何监视 SQL Server 环境并诊断所识别的问题。

### 本章中的课程：

- 第 1 课：使用性能监视器 372
- 第 2 课：使用 SQL Server 分析器 379
- 第 3 课：监视 SQL Server 389
- 第 4 课：使用数据收集器工具 395
- 第 5 课：识别瓶颈 403

### 开始之前

要完成本章中的课程，请确保你已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。

本章不需要其他配置。

### 第 1 课：使用性能监视器

性能监视器（通常称为 PerfMon）是 Microsoft Windows 实用工具，用于捕获有关硬件环境、操作系统以及公开属性和计数器的任何应用程序的统计信息。它可以以计数器的形式收集和显示实时性能数据，用于服务器资源（例如处理器和内存使用情况）以及许多 SQL Server 特定资源（例如锁和事务）。

在本课中，你将学习如何使用性能监视器将计数器收集到计数器日志中，这些日志可用于排查系统和性能问题。

> **本课结束后，你将能够：**
> 
> - 使用性能监视器。
> - 选择性能计数器。
> 
> **预计课程时间：** 30 分钟

### 开始使用性能监视器

性能监视器可用于收集和查看系统指标，以便管理员可以收集信息来帮助诊断性能问题。它提供运行状况和性能计数器的实时监视。性能监视器还提供按需或按计划从不同数据收集器捕获数据的功能。

Windows Server 2008 引入了性能监视器的数据收集器集概念。数据收集器集提供将数据收集器分组为可重用元素的功能，用于不同的性能监视场景。

以下是 Windows 性能监视器的基本术语：

- 对象是可监视的资源。
- 对象公开一个或多个计数器。
- 如果存在多个该类型资源，计数器可能有多个实例。

例如，名为 Processor 的对象包含多个计数器。Processor 对象提供与服务器上可用处理器相关的指标。Processor 对象最常用的计数器之一是 % Processor Time 计数器，它提供一组表示系统上各个处理器内核的实例。此外，_Total 值表示所有实例的组合。

许多应用程序将应用程序相关的统计数据公开给性能监视器。SQL Server 公开大量对象和计数器。SQL Server 对象具有表 9-1 中所示的命名约定。





## 表 9-1 针对 SQL Server 特定对象的性能监视器对象名称格式

| 对象名称格式 | 用途 |
|---|---|
| SQLServer:<object name> | 用于默认实例 |
| MSSQL$<instance>:<object> | 用于命名实例 |
| SQLAgent$<instance>:<object> | 用于 SQL Server Agent |

性能监视器使用轮询架构来捕获和记录应用程序（包括 SQL Server）公开的数据。应用程序负责更新公开给性能监视器的计数器。管理员选择要捕获以供分析的计数器以及用于收集持续数据的轮询间隔。性能监视器随后使用为计数器和轮询间隔提供的定义，仅在定义的间隔内收集所需的计数器。

> **注意 尽量减少计数器数量**
>
> 由于性能监视器仅允许数值数据，并且在收集数据时不会执行进程来计算值，因此性能监视器的开销非常小。不过，您会希望尽量减少正在捕获的计数器数量，以免数据过多而应接不暇。

性能监视器计数器按三级层次结构组织：对象、计数器和实例。对象是应用程序内的组件、应用程序或子系统。例如，Processor、Network Interface 和 SQLServer:Databases 均为对象。

每个对象至少关联一个计数器。例如，在 SQLServer:Databases 对象中，您拥有用于活动事务、数据文件大小、每秒事务数以及当前正在使用的事务日志空间百分比的计数器。

每个计数器都有一个或多个关联的实例。例如，System 对象具有不带任何实例的处理器队列长度计数器，而捕获 SQLServer:Databases 对象中已用日志空间百分比的计数器则为每个数据库具有一个实例，并具有一个名为 _Total 的累计实例。

在决定要捕获的计数器时，您可以在层次结构的任何级别指定条件。如果决定捕获整个对象，性能监视器将收集对象中每个计数器以及计数器中每个可用实例的数据。如果不想捕获所有内容，可以捕获对象中部分计数器以及计数器中部分实例的数据。

与所有性能监视工具一样，使用性能监视器监视 SQL Server 时，预计会有一些性能开销。任何特定实例的实际开销取决于硬件平台、计数器数量和所选轮询间隔。但是，性能监视器与 SQL Server 的集成旨在最大限度地减少任何性能降低。

## 考试提示

您应熟悉基本的性能对象和计数器，并能够使用该信息来诊断 SQL Server 实例中的问题。SQL Server 通常受以下瓶颈影响：

- CPU
- 内存
- 文件 I/O
- 锁定、阻塞或死锁
- 网络

您可以使用性能监视器来识别这些潜在瓶颈可能如何影响 SQL Server。当 SQL Server 不是服务器上使用资源的唯一进程时，您还可以使用性能计数器来确定该应用程序是否对 SQL Server 实例的性能产生负面影响。您将在本章后面的第 5 课“识别瓶颈”中了解更多有关瓶颈的信息。

## 捕获性能监视器数据

要启动性能监视器，请完成以下步骤：

1. 在“开始”菜单上，指向“运行”，在“运行”对话框中键入 perfmon，然后单击“确定”。性能监视器将打开，如图 9-1 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_399_0.png)

### 图 9-1 性能监视器

2. 性能监视器打开后，在导航窗格中展开“监视工具”，然后单击“性能监视器”。

如图 9-2 所示，在图形界面中查看计数器对于查看系统的即时状态很有用。

![](img/59f8a99a90772f125fba7c8bc5614a94_400_0.png)

### 图 9-2 性能监视器图形界面

虽然您可以捕获数千个计数器和数万个计数器实例，但可以使用一小组常用计数器来排查各种问题。

单个计数器通常与其他计数器以及有关您环境的其他信息结合使用，以诊断问题。单个计数器和计数器组可以将您引导至系统中可能需要进一步调查的区域，但不会直接指示系统上的问题。但是，有三个计数器本身即可指示系统问题：

- 系统处理器队列长度
- 网络接口输出队列长度
- 物理磁盘平均磁盘队列长度

当处理器、网络接口或磁盘因活动而不堪重负时，进程需要等待资源可用。每个必须等待资源的线程都会递增相应的队列长度计数器。例如，处理器队列长度为 8 表示计算机上的处理器容量不足，并且有 8 个请求正在队列中等待处理器核心可用。尽管队列长度可以在非常短的时间内大于零，但如果在常规或长期基础上任何队列长度大于零，则意味着您可能有一个影响应用程序性能的硬件瓶颈。

随操作系统提供或作为应用程序一部分安装的性能计数器可以添加到数据收集器集或性能监视器会话中。您可以在“添加计数器”对话框中访问可用计数器的完整列表。要打开“添加计数器”对话框，可以：

- 创建自定义数据收集器集并选择包含性能计数器。（向导将打开“添加计数器”对话框。）
- 在性能监视器中单击“添加 (+)”按钮，将计数器添加到当前的性能监视器显示。
- 右键单击性能监视器显示，然后选择“添加计数器”。

## 创建数据收集器集

数据收集器集是 Windows 性能监视器中性能监视和报告的基础组件。它将多个数据收集点组织成一个可用于查看或记录性能的单个组件。可以单独创建并记录数据收集器集；将其与其他数据收集器集分组并纳入日志；在性能监视器中查看；配置为在达到阈值时生成警报；或由非 Microsoft 应用程序使用。可以计划数据收集器集在特定时间运行。可以配置 Windows 管理规范 (WMI) 任务，在收集数据收集器集集合时运行。

- 性能计数器
- 事件跟踪数据
- 系统配置信息（注册表项值）

您可以从模板、从性能监视器视图中现有的数据收集器集，或通过选择单个数据收集器并设置数据收集器属性中的每个选项来创建数据收集器集。

## 实践 使用性能监视器

在此实践中，您将从性能监视器创建数据收集器集。

## 练习 1 创建数据收集器

要完成此练习，请执行以下步骤：

1. 启动性能监视器和以下计数器，以创建要保存为数据收集器集的自定义视图：

| 计数器 | 对象 | 描述 |
|---|---|---|
| SQLServer:Locks | 每秒死锁数 (总计) | 导致死锁的每秒锁定请求数 |
| SQLServer:Buffer Manager | 页面生存期 | 页面在没有引用的情况下将在缓冲池中保留的秒数 |
| SQLServer:General Statistics | 用户连接 | 当前连接到 SQL Server 的用户数 |

2. 在性能监视器显示窗格中的任意位置右键单击，指向“新建”，然后单击“数据收集器集”。

将启动“创建新建数据收集器集”向导。创建的数据收集器集将包含当前性能监视器视图中选定的所有数据收集器。

3. 为数据收集器集输入名称，然后单击“下一步”。

4. 根目录将包含数据收集器集收集的数据。如果要将数据收集器集数据存储在默认位置以外的位置，请更改此设置。浏览并选择目录，或键入目录名称。

5. 单击“下一步”以定义数据收集器集运行所用的用户，或单击“完成”以保存当前设置并退出。

6. 单击“下一步”并配置数据收集器集以特定用户身份运行。单击“更改”按钮以输入与默认列出的不同的用户的用户名和密码。

7. 单击“完成”以返回到 Windows 性能监视器。

  - 若要查看数据收集器集的属性或进行其他更改，请右键单击数据收集器集，然后选择“属性”。
  - 若要立即启动数据收集器集（并开始将数据保存到步骤 4 中指定的位置），请右键单击数据收集器集，然后选择“启动”。
  - 若要将数据收集器集另存为模板，请右键单击数据收集器集，然后选择“另存为模板”。

## 课程摘要

- 性能监视器捕获有关硬件和软件组件的数值统计信息。
- 计数器按三级层次结构组织：计数器对象、计数器和计数器实例。
- 计数器对象必须至少具有一个计数器。
- 计数器可以具有零个或多个实例。
- 您使用性能监视器捕获计数器日志以执行分析。
- 使用性能监视器捕获 Windows Server 和 SQL Server 的指标。





## 课程复习

回答以下问题以测试您对本课信息的掌握情况。这些问题的答案以及每个选项正确或错误的解释，可在本章末尾的“答案”部分找到。

- 1. 系统处理器队列长度计数器测量什么？
  - A. 等待处理器的系统请求数量
  - B. 等待处理器的 SQL Server 请求数量
  - C. 正在积极执行工作的处理器数量
  - D. 处理器正在使用的时间量

- 2. 缓冲区管理器性能对象计数器“页面预期生存期”计数器测量什么？
  - A. 所有空闲列表上的页面总数
  - B. 在缓冲池中查找页面的请求数量
  - C. 每秒发出的物理数据库页面读取数量
  - D. 页面在没有引用的情况下将在缓冲池中停留的秒数

- 3. 物理磁盘:平均磁盘队列长度计数器测量什么？
  - A. 平均等待磁盘访问的系统请求数量
  - B. 磁盘忙于读/写活动的时间
  - C. 每秒发出的物理数据库页面读取数量
  - D. 每秒发出的物理数据库页面写入数量

### 第 2 课：使用 SQL Server Profiler

当识别出 SQL Server 性能问题时，通常可以通过调优性能不佳的查询来改进该问题。然而，在持续改进的过程中，您必须能够确定应将性能调优工作集中在哪里。SQL Server Profiler 和扩展事件 Profiler 会捕获针对 SQL Server 的活动，以协助此过程。

完成本课后，您将能够：
- 使用 SQL Server Profiler 和扩展事件 Profiler 捕获活动。

预计课程时间：30 分钟

### 使用 SQL Server Profiler 捕获活动

SQL Server Profiler 和扩展事件 Profiler 均提供跟踪 SQL Server 数据库引擎中正在发生的活动的功能。SQL Server Profiler 还可以跟踪 SQL Server Analysis Services 活动。Profiler 实用程序捕获的跟踪可用于诊断性能问题和重播工作负载。SQL Server Profiler 在事件发生时捕获 SQL Server 事件，如图 9-3 所示。与扩展事件不同，当为 SQL Server Profiler 应用筛选时，事件会被捕获、检查筛选条件，然后根据应用的筛选器被丢弃。此过程会产生额外的开销。

![](img/59f8a99a90772f125fba7c8bc5614a94_404_0.png)

图 9-3 SQL Server Profiler 事件选择

SQL Server Profiler 可以筛选事件；筛选器限制跟踪中收集的事件。如果未设置筛选器，则跟踪输出中将返回所选事件类的所有事件。为跟踪设置筛选器不是强制性的；但是，筛选器可最大限度地减少跟踪期间产生的开销。

SQL Server Profiler 支持使用模板（即预定义的事件集）以及使用事件数据列来简化创建 SQL Profiler 跟踪。该工具提供标准模板，用户可以创建和重用自定义模板。您可以在调优应用程序性能或发生特定性能问题时使用捕获的跟踪。如果您使用跟踪来诊断问题，可以将其与 Windows 性能监视器的数据结合使用，以关联系统资源与查询执行之间的关系。

SQL Server Profiler 是一个图形工具，重要的是要意识到它可能对被跟踪的服务器产生显著的性能影响。SQL Trace 是一组系统存储过程库，可以最大限度地减少此影响。SQL Trace 存储过程将在本章后面的“了解 SQL Trace”部分中详细介绍。

扩展事件也提供跟踪 SQL Server 活动的功能。扩展事件最初在 SQL Server 2008 中提供，在 SQL Server 2012 中，轻量级事件的数量已增加。SQL Profiler 中可用的所有事件和字段现在都可在扩展事件中使用，并提供图形用户界面（如图 9-4 所示），涵盖更多用例并实现新的调试机会。您将在本章后面的“使用扩展事件 Profiler 捕获活动”部分中了解有关扩展事件的更多信息。

![](img/59f8a99a90772f125fba7c8bc5614a94_405_0.png)

图 9-4 SQL Server Profiler 图形用户界面

### 跟踪输出选项

当 SQL Server Profiler 跟踪正在运行时，捕获的事件会加载到 SQL Server Profiler 用户界面中的图形网格中，并且 Profiler 可以将捕获的事件详细信息存储到文件或 SQL Server 数据库中的表中。将 SQL Server Profiler 跟踪捕获到文件是最高效的输出选项。配置文件输出时，请使用跟踪属性，如图 9-5 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_406_0.png)

图 9-6 将跟踪保存到表中

选中“保存到文件”后，请输入以下信息：

- 跟踪名称（即跟踪的文件名）为必填项。跟踪文件的默认文件类型为 .trc。
- 选中“保存到文件”复选框，然后设置跟踪文件的文件大小。默认值为 5 MB。文件大小应基于正在捕获的活动量。选中“启用文件滚动”复选框并达到最大文件大小时，SQL Server Profiler 将创建新的跟踪文件并递增文件编号。

> **注意：跟踪数据的效率**
>
> 创建跟踪文件是使用最少系统资源快速存储跟踪数据的高效方式。您可以将跟踪数据存储到另一台服务器上的跟踪表中，但此过程会大量占用系统资源。

- “服务器处理跟踪数据”说明意味着将由 SQL Server 服务（而非 SQL Server Profiler）写入输出文件。SQL Server Profiler 还可以将跟踪数据捕获到数据库表中。

为避免任何额外的性能开销，建议不要将跟踪数据直接写入正在监视的 SQL Server 系统。

### 跟踪事件

跟踪中存储的信息分为包含事件的类别，每个事件都有由“事件选择”选项卡上的列定义的属性，如图 9-6 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_407_0.png)

图 9-6 跟踪属性中的“事件选择”选项卡

在 SQL Server Profiler 中，_类别_ 是一组相关的事件类。_事件类_ 包含事件可以报告的所有数据列。事件定义为 SQL Server 数据库引擎实例中发生的操作，并由其属性进一步定义，这些属性列在数据列中。表 9-2 描述了一些常见的跟踪事件。

表 9-2 常见跟踪事件

| 事件 | 说明 |
|---|---|
| SQL:BatchComplete | SQL Server 批处理已完成。 |
| SQL:StmtCompleted | T-SQL 语句已完成。 |
| RPC:Completed | 远程过程调用（存储过程）已完成。 |
| Audit Login / Audit Logout | 发生了 SQL Server 登录或注销。 |
| Deadlock Graph | 已捕获死锁的 XML 说明。 |

最常用的事件组包括锁、性能、安全审核、存储过程和 TSQL。存储过程和 TSQL 事件组通常与性能组的事件一起捕获，以建立基准并排查查询性能问题。安全审核事件组可快速定义各种安全事件的审核，尽管新的 SQL 审核规范功能提供了更安全、更灵活的审核功能。锁事件组的事件通常用于排查并发问题。





**考试提示**
你需要知道用于解决各种问题（如死锁、阻塞或存储过程性能）的事件。

## 跟踪列

跟踪列表示在事件发生时可以捕获的数据。数据列包含事件的属性。SQL Server 分析器使用跟踪输出中的数据列来描述运行跟踪时捕获的事件。SQL Server 有许多潜在的列，但并非每个事件都会将值写入所有可能的列。要查看所有可用的事件类，请在“事件选择”选项卡上选择“显示所有事件”复选框（如前面图 9-6 所示）。要查看所有可跟踪的数据列，请选择“显示所有列”复选框。

您应尽量减少事件发生时捕获的列数，以帮助尽量减少捕获的跟踪的总体大小。

## 筛选跟踪

如图 9-7 所示，可以为跟踪中捕获的每个列设置筛选器。重要的是要确保通过使用筛选器限制事件，只捕获感兴趣的事件。有效使用筛选器有助于尽量减少跟踪文件的大小，并通过减少捕获的事件数量来协助分析。

![](img/59f8a99a90772f125fba7c8bc5614a94_408_0.png)

图 9-7 SQL Server 分析器筛选器

## 跟踪模板

跟踪模板是事件类和跟踪列的集合。SQL Server 分析器使您能够创建定义要在跟踪中包含的事件类和数据列的模板。定义模板后，可以运行基于这些事件类的跟踪来捕获数据。

SQL Server 分析器提供许多预定义的模板，这些模板为您预先选择了常见的事件类和事件数据列。可以通过在 SQL Server 分析器中创建跟踪、启动和停止跟踪，然后选择“文件” > “另存为”来生成模板，如图 9-8 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_409_0.png)

图 9-8 创建跟踪模板

## 了解 SQL 跟踪

SQL Server 分析器提供用于捕获活动的图形界面，尽管它可能会对正在分析的系统造成较大负载。它可以创建跟踪，然后将跟踪脚本化以供 SQL Trace 使用。SQL Trace 编程接口使用系统存储过程来管理跟踪，以创建轻量级跟踪。

SQL Trace 是在 SQL Server 数据库引擎内运行的功能，用于创建和运行跟踪，这些跟踪通过系统存储过程进行管理。当 SQL Server 分析器创建跟踪时，它会在 SQL Server 中使用 SQL Trace 设施。跟踪在 SQL Server 数据库引擎的进程中运行，可以使用 SQL Server 管理对象 (SMO) 和 .NET Framework 将事件写入文件或应用程序。

了解 SQL Trace 和 SQL Server 分析器之间的区别以及了解何时应使用每个工具非常重要。

- SQL Trace 必须使用一系列系统存储过程调用来定义，而 SQL Server 分析器提供用于配置跟踪活动的图形界面。
- SQL Trace 直接在数据库引擎内运行，而 SQL Server 分析器在客户端计算机或服务器上运行，并通过 SQL Trace 过程与数据库引擎通信。

如果重新启动 SQL Server 实例，跟踪不会自动重新启动。如果跟踪需要持续运行，则应将跟踪脚本化并从启动过程启动。

SQL Server 运行一个默认的服务器端跟踪，该跟踪在 SQL Server 启动时自动启动。该跟踪称为 _默认跟踪_，跟踪 ID 为 1。默认跟踪是轻量级跟踪，随时保留最多 5 MB 的数据。此跟踪捕获关键的 SQL Server 事件，例如数据库增长以及对象的创建或删除。可以使用 sp_configure 启用或禁用它。默认跟踪无法修改，其默认文件位置无法更改。它通过确保数据库管理员拥有诊断问题首次发生时所需的日志数据，为故障排除提供帮助。此跟踪还由 SQL Server Management Studio 中的配置更改历史记录报告使用。

> 更多信息：默认跟踪
> 您可以在 http://msdn.microsoft.com/en-us/library/ms175513(v=sql.110).aspx 上了解更多有关默认跟踪的信息。

## 查看跟踪输出

写入跟踪文件的跟踪不易直接读取。SQL Server 提供以下两个选项来协助分析跟踪文件中捕获的信息：

- 在 SQL Server 分析器中打开跟踪
- 将跟踪导入 SQL Server 表中

SQL Server 分析器可以打开跟踪文件。在 SQL Server 分析器中，可以对跟踪输出进行筛选和分组以供分析。

跟踪文件也可以使用 fn_trace_gettable 函数导入 SQL Server 表中。导入表后，Transact-SQL 语句可以查询表中的跟踪数据。

## 使用扩展事件分析器捕获活动

如图 9-9 所示，扩展事件分析器是 SQL Server 2012 中引入的一种新工具，它基于扩展事件（在 SQL Server 2008 中引入的轻量级事件监视基础结构）来捕获 SQL Server 数据库引擎的活动。

扩展事件分析器直接集成到 SQL Server Management Studio 中，并可以以类似于使用 SQL Server 分析器的方式捕获数据库引擎活动。

> 注意：提前规划
> 由于能够使用扩展事件捕获活动，已宣布用于数据库引擎跟踪捕获和跟踪重播的 SQL Server 分析器已弃用。该声明表明，这些功能将在下一个版本的 SQL Server 中受支持（具体版本尚未确定），但将在以后的版本中删除。

![](img/59f8a99a90772f125fba7c8bc5614a94_411_0.png)

图 9-9 启动扩展事件分析器会话

## 实践 创建跟踪

在此实践中，您将建立性能基线并将跟踪导入表中。

### 练习 1 建立性能基线

在此练习中，您将配置跟踪以针对存储过程和临时 SQL 执行建立性能基线，并将此跟踪文件导入表中以供进一步分析。

要完成此练习，请执行以下步骤

1. 启动分析器。选择“文件” > “新建跟踪”并连接到您的实例。
2. 指定跟踪名称 70462.trc 和将文件保存到 c:\temp 的选项。
3. 在“事件选择”选项卡上，清除“审计登录”、“审计注销”、“现有连接”和“SQL:BatchStarting”事件复选框。
4. 查看所选列。
5. 单击“列筛选器”并针对 AdventureWorks2012 数据库指定筛选器。
6. 单击“运行”。
7. 针对 AdventureWorks2012 数据库执行多个查询和存储过程，并观察分析器中的输出。

### 练习 2 导入 .trc 文件

在此练习中，您将跟踪文件导入表中以供进一步分析。要完成此练习，请执行以下步骤：

1. 打开查询窗口并执行以下命令：

```
SELECT * INTO #baseline
FROM fn_trace_gettable('c:\temp\70462.trc', default);
GO
```

2. 执行以下查询并检查结果：

```
SELECT * FROM #baseline
ORDER BY Duration DESC
```

## 课程摘要

- 分析器是使您能够以图形方式与 SQL Trace 应用程序编程接口 (API) 交互的实用程序。
- SQL Trace 公开了可捕获的事件，用于审核操作、监视实例、检查基线查询以及排查性能问题。
- 您可以指定要为给定事件捕获的数据列。
- 可以通过应用筛选器来限制跟踪输出。
- 对于大型和长时间运行的跟踪，请使用 SQL Trace。
- 使用 SQL Server 分析器定义跟踪，然后将其脚本化以供 SQL Trace 使用。

## 课程复习

回答以下问题以测试您对本课信息的了解。您可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

1. 您正在排查 SQL Server 实例的性能问题。查询性能每周一早上 9 点到 10 点下降。您可以使用哪些工具来诊断性能问题的原因？（全部适用。）
A. 扩展事件分析器
B. 数据库引擎优化向导
C. 资源调控器
D. SQL Server 分析器

2. 您将使用哪个跟踪事件来确定 T-SQL 语句何时完成？
A. SQL:StmtCompleted
B. SQL:StmtStarting





- C. SQL:BatchComplete

- D. RPC:Completed

3. 哪些 SQL Server Profiler 事件可以识别死锁中涉及的用户？（每个答案都提供完整解决方案。选择两项。）

- A. Lock:Deadlock

- B. Lock:Deadlock Chain

- C. Process:DeadLock

- D. Chain:DeadLock List

### 第 3 课：监视 SQL Server

SQL Server 是一种企业数据库管理系统，可以在管理需求极少的情况下长时间运行。尽管如此，它仍需要一个持续监视 SQL Server 数据库（相对于基准）的过程，以便您在问题出现之前主动识别任何问题。SQL Server 2012 提供了多种监视工具。在本课中，您将熟悉多种工具及其如何用于监视 SQL Server。

完成本课后，您将能够：

- 监视当前活动。

预计课程时间：30 分钟

### 监视活动

有多种工具可用于监视 SQL Server 活动。动态管理视图 (DMV) 和动态管理函数 (DMF) 提供了对当前和历史 SQL Server 活动的洞察。这些视图和函数对于监视 SQL Server 非常有用，熟悉如何使用它们非常重要。

SQL Server Management Studio (SSMS) 提供了一种名为 Activity Monitor 的监视信息图形表示形式（如图 9-10 所示），它使用这些 DMV 和 DMF 中的部分信息。Activity Monitor 可以识别当前问题，例如当前正在运行的进程或进程的最后一个 Transact-SQL 命令批。

![](img/59f8a99a90772f125fba7c8bc5614a94_414_0.png)

图 9-10 Activity Monitor

SQL Server 进程还提供多个可通过系统监视器访问的性能对象和计数器。

### 动态管理视图和函数

动态管理视图和函数返回服务器状态信息，可用于监视服务器实例的运行状况、诊断服务器问题以及调整性能。

动态管理视图和函数有两种类型：

- 服务器范围的动态管理视图和函数。这些需要服务器上的 VIEW SERVER STATE 权限。

- 数据库范围的动态管理视图和函数。这些需要数据库上的 VIEW DATABASE STATE 权限。

表 9-3 列出了一些最常用的动态管理对象类别。

### 表 9-3 常用动态管理对象类别

| 类别 | 说明 |
| :--- | :--- |
| sys.dm_exec.* | 这些对象提供有关连接、会话、请求和查询执行的信息。 |
| sys.dm_os.* | 这些对象提供访问与 SQL Server 操作系统相关的信息。 |
| sys.dm_tran.* | 这些对象提供访问事务管理。 |
| sys.dm_io.* | 这些对象提供有关 I/O 进程的信息。 |
| sys.dm_db.* | 这些对象提供数据库范围的信息。 |

> **更多信息：动态管理对象**
>
> 您可以在 http://msdn.microsoft.com/en-us/library/ms188754(v=sql.110).aspx 上了解其他类别的动态管理对象的更多信息。

### 查询动态管理视图

动态管理视图可以在 Transact-SQL 语句中使用两部分、三部分或四部分名称引用。然而，动态管理函数可以在 Transact-SQL 语句中使用两部分或三部分名称引用。动态管理视图和函数不能在 Transact-SQL 语句中使用一部分名称引用。

所有动态管理视图和函数都存在于 sys 架构中，并遵循命名约定：dm_*。使用动态管理视图或函数时，必须使用 sys 架构作为视图或函数名称的前缀。例如，要查询 dm_os_wait_stats 动态管理视图，请运行以下查询：

```
SELECT wait_type, wait_time_ms
FROM sys.dm_os_wait_stats;
```

DMV 和 DMF 公开的信息不会在数据库中持久化。这些视图和函数公开内存中结构，如果重新启动 SQL Server 实例，这些结构将被清除。

您可以在对象资源管理器中，针对任何数据库的“系统视图”节点查看可用 DMV 的列表。DMF 显示在 master 数据库下的“系统函数”节点下的“表值函数”节点上。

动态管理对象有两种类型：

- 提供实时状态信息的对象

- 提供最近历史信息的对象

大多数 DMV 和 DMF 旨在提供有关系统当前状态的信息。在以下示例中，正在联接两个 DMV。sys.dm_exec_sessions 视图为每个当前用户会话返回一行。sys.dm_os_waiting_tasks 视图为当前正在等待资源的每个任务返回一行。通过联接这两个视图并添加筛选器，您可以找到等待时间超过 2,000 毫秒（2 秒）的用户任务列表。

```
SELECT s.original_login_name, s.program_name, t.wait_type, t.wait_duration_ms
FROM sys.dm_os_waiting_tasks t JOIN sys.dm_exec_sessions s
ON t.session_id = s.session_id
WHERE s.is_user_process = 1
AND t.wait_duration_ms > 2000
```

第二种类型的动态管理对象返回历史信息。例如，您在前面的代码示例中看到，sys.dm_os_waiting_tasks 视图返回了当前正在等待资源的任务详细信息。相比之下，sys.dm_os_wait_stats 视图返回自 SQL Server 实例启动以来，任何任务为特定等待类型等待的频率和时长的信息。

```
SELECT * FROM sys.dm_os_wait_stats
ORDER BY wait_time_ms DESC
```

动态管理对象可大大帮助识别性能问题。导致性能不佳的常见场景是表中缺少索引。可以查询 sys.dm_db_missing_index.* 对象以识别缺少的索引。

### 使用 Activity Monitor

Activity Monitor 是 SSMS 中的图形工具，可提供系统性能概览以及有关进程、等待、I/O 资源和昂贵查询的信息。要打开 Activity Monitor，请右键单击服务器名称，然后单击 Activity Monitor，如图 9-11 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_417_0.png)

图 9-11 打开 Activity Monitor

Activity Monitor 分为五个部分：

- “概述”部分提供有关处理器使用情况、等待任务、数据库 I/O 和每秒批处理请求数的图形信息。

- “进程”部分包含有关进程的信息，包括服务器进程 ID (SPID)、登录名、数据库和命令。“进程”部分还提供有关任何阻塞进程的信息。

- “资源等待”部分显示正在等待资源的进程类别，并显示等待时间。

- “数据文件 I/O”部分提供有关正在使用的物理数据库文件及其性能的信息。

- “最近的昂贵查询”部分显示有关最近最昂贵查询及其消耗资源的信息。可以通过右键单击查询来查看每个查询的查询文本和执行计划。

在此练习中，您将使用动态管理对象来识别性能问题。

### 练习 1 识别缺少的索引

在此练习中，您将查找和评估缺少的索引。要完成此练习，请执行以下步骤：

- 1. 打开新查询窗口并执行以下查询：

```sql
SELECT City, PostalCode, AddressLine1
FROM AdventureWorks2012.Person.Address
WHERE City = 'Seattle'
GO
```

- 2. 执行以下查询以检查动态管理对象建议的缺少索引：

```sql
SELECT *
FROM
(SELECT user_seeks * avg_total_user_cost * (avg_user_impact * 0.01) AS
index_advantage, migs.*
FROM sys.dm_db_missing_index_group_stats (migs) AS migs_adv
JOIN sys.dm_db_missing_index_groups AS mig
ON (migs.group_handle = mig.index_group_handle)
JOIN sys.dm_db_missing_index_details AS mid
ON mig.index_handle = mid.index_handle
ORDER BY migs_adv.index_advantage
```

### 课程摘要

- 使用动态管理对象进行实时监视和故障排除。

- 使用 Activity Monitor 轻松访问性能信息。

- sys.dm_db_* 动态管理视图提供常规空间和索引使用信息。

- sys.dm_exec_* 动态管理视图返回当前正在执行的查询以及仍在查询缓存中的查询的信息。

### 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

- 1. 以下哪些用于定位阻塞进程？

- A. sys.dm_os_wait_stats 视图

- B. sys.dm_exec_sessions 视图

- C. sys.dm_exec_requests 视图

- D. sys.dm_os_waiting_tasks 视图





2. 哪个动态管理对象可用于识别缺少索引的任何表的名称？

- A. sys.dm_db_missing_index_columns
- B. sys.dm_db_missing_index_groups
- C. sys.dm_db_missing_index_group_stats
- D. sys.dm_db_missing_index_details

### 第 4 课：使用数据收集器工具

动态管理视图（DMV）和动态管理函数（DMF）公开了关于系统状态的信息。这些动态管理对象返回的值在实例重启时不会持久化，因为这些值仅在服务器运行时驻留在内存中。使用动态管理对象的一个缺点是，大多数对象返回实时数据，而返回历史数据的对象将数据作为聚合返回。为了有效诊断性能问题，您必须查看随时间变化的高级别聚合趋势，并查看详细信息以识别问题。SQL Server 数据收集器旨在解决这一差距。

完成本课后，您将能够：

- 捕获和管理性能数据。
- 分析收集的性能数据。

预计课程时间：30分钟

### 捕获和管理性能数据

要执行有效的性能调优和监控，您必须能够捕获历史数据，并在调查问题时访问详细数据。数据收集器在 SQL Server 2008 中引入，作为收集此性能数据的机制。它包含多个组件，包括用于存储性能数据的中央仓库、用于收集和将数据加载到仓库的作业，以及用于分析性能信息的多个报表。

### 使用数据收集器

数据收集器是 SQL Server 2012 数据收集平台及 SQL Server 提供的工具的核心组件。数据收集器为跨数据库服务器和应用程序的数据收集提供一个中心点。此收集点可以从各种来源获取数据，不局限于性能数据（与 SQL Trace 不同，SQL Trace 在第 2 课的“了解 SQL Trace”部分中介绍过）。

数据收集器将收集的数据存储在名为管理数据仓库（MDW）的关系数据库中。数据收集可以持续运行，也可以按用户定义的计划运行。您可以调整数据收集的范围以适应测试或生产环境。例如，数据仓库允许您通过为数据设置不同的保留期来管理收集的数据。数据收集器支持数据收集的动态调优，并可通过其 API 进行扩展。

### 定义数据收集集

配置管理数据仓库时，将创建多个系统数据收集集。这些集定义需要收集的数据，包括数据上传到中央存储库的频率以及数据在该存储库中保留的时间。

数据收集器可以从多个位置收集信息：

- 它可以查询 DMV 和 DMF 以检索有关系统操作的详细信息。
- 它可以检索性能计数器，这些计数器提供有关 SQL Server 和整个服务器性能的指标。
- 它可以捕获 SQL Trace 事件。

除了系统数据收集集之外，SQL Server 数据收集器还可以通过创建用户定义的数据收集集进行扩展。添加用户定义的数据收集集的功能使用户能够指定希望收集的数据，并使用 SQL Server 数据收集器提供的基础设施来收集和集中数据。

### 设计数据收集器拓扑

SQL Server 中的数据收集系统由三个组件组成：

- 数据收集器，这是一组在本地服务器上运行的作业，用于从动态管理对象、性能计数器和 SQL Trace 事件收集数据，然后将数据上传到管理数据仓库。
- 管理数据仓库，可以整合来自多个 SQL Server 实例的数据。
- 三个标准报表和一组丰富的子报表，可用于分析管理数据仓库中的数据。您还可以根据系统数据收集集收集的数据编写自己的报表。报表通过 SQL Server Management Studio 访问。有关这些报表的更多信息，请参阅本章后面的“分析收集的性能数据”部分。

创建集中式管理数据仓库有三个目标：

- 您可以访问整合企业中所有服务器实例信息的报表。
- 您可以将保留收集的数据及其报告的需求从生产服务器卸载。
- 您可以使用它来持久化存储在动态管理对象中的数据。

数据收集器具有以下两种方法，用于将捕获的性能数据上传到中央仓库：

- 低容量信息会立即发送到仓库。
- 高容量信息首先在本地缓存，然后使用 SQL Server Integration Services (SSIS) 上传到仓库。

### 配置数据收集器

为 SQL Server 安装数据收集涉及以下两个步骤：

- 配置中央管理数据仓库以存储收集的数据
- 配置每个服务器实例以收集和上传所需数据

SQL Server 提供了一个可用于这两个设置任务的向导。可以在 SQL Server Management Studio 中通过右键单击管理节点下的“数据收集”来启动向导，如图 9-12 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_422_0.png)

图 9-12 配置管理数据仓库

运行向导时的第一步是创建管理数据仓库，它从多个 SQL Server 实例收集数据。

需要足够的磁盘空间来支持管理数据仓库。在典型配置中，每个托管实例每天大约需要 300 MB。

在本地实例上运行的唯一进程是收集并将数据上传到管理数据仓库的作业。某些数据按固定频率收集，并在本地缓存，稍后使用 SSIS 上传。其他数据不常捕获，并立即上传。

系统数据收集集在设置过程中自动创建。根据需要可以启用和禁用它们，并且系统数据收集集和用户定义的数据收集集的收集频率和收集数据的保留期均可自定义。

### 为数据收集器安全性分配角色

SQL Server 数据收集器系统有两个安全方面：

- 谁可以访问管理数据仓库
- 谁可以配置数据收集

数据库角色用于这两个目的，如表 9-4 和表 9-5 所示。

### 表 9-4 管理数据仓库的角色

| 角色 | 说明 |
|---|---|
| mdw_admin | 对管理数据仓库的完全访问权限 |
| mdw_writer | 写入和读取访问权限；数据收集器所需 |
| mdw_reader | 读取访问权限；访问报表的用户所需 |

### 表 9-5 配置数据收集器的角色

| 角色 | 说明 |
|---|---|
| dc_admin | 对配置的完全管理员访问权限 |
| dc_operator | 对配置的读取和更新访问权限 |
| dc_proxy | 对配置的读取访问权限 |

> **考试提示**
> 用户必须是 mdw_reader 角色的成员才能访问报表和收集的数据并上传数据。此外，收集数据的作业需要访问其正在收集的数据所需的任何权限。

### 监视数据收集器

数据收集器的配置和日志信息写入 msdb 数据库，并由存储过程和 SSIS 日志功能实现。日志保留期基于收集集保留期。可以使用 Transact-SQL 或 SQL Server 日志文件查看器查看数据收集器的日志信息。

与其他 SQL Server Agent 作业一样，SQL Server 数据收集器用于捕获和上传性能数据的作业的历史记录保存在作业历史记录表中，可以使用标准 SQL Server Agent 作业历史记录查看器查看。





记录到 msdb 数据库中的数据与其相关的数据收集集保留相同的保留期设置。返回的信息可以通过日志文件查看器查看，或通过查询以下对象查看：

- fn_syscollector_get_execution_details()
- fn_syscollector_get_execution_stats()
- syscollector_execution_log
- syscollector_execution_log_full
- syscollector_execution_stats

提供三种日志记录级别，可通过调用 sp_syscollector_update_collection_set 系统存储过程进行设置。最低级别的日志记录收集器活动的启动和停止。下一级别的日志记录添加执行统计信息和进度报告。最高级别的日志记录添加详细的 SSIS 包日志记录。

## 分析收集的性能数据

在从多个服务器实例收集性能数据并将其整合到管理数据仓库后，即可分析数据。可以使用 SQL Server Reporting Services 或预生成的报表编写自定义报表。

数据收集器提供关于历史数据的多个交叉链接报表。其报表（如表 9-6 所示）可从 SQL Server Management Studio 获得。

### 表 9-6 数据收集器报表

| 报表 | 说明 |
| :--- | :--- |
| 服务器活动历史记录 | CPU、内存、磁盘和网络 I/O，SQL Server 等待和 SQL Server 活动 |
| 磁盘使用情况摘要 | 磁盘和文件使用情况的趋势和详细信息 |
| 查询统计信息历史记录 | 按 CPU、持续时间、读取和写入排名的最昂贵查询 |

SQL Server 数据收集器报表可通过在 SQL Server Management Studio 中右键单击管理数据仓库数据库访问，或者，也可以右键单击 Management 节点下的 Data Collector 并选择 Reports，如图 9-13 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_424_0.png)

### 图 9-13 打开 SQL Server 数据收集器报表

### 服务器活动报表

服务器活动报表基于服务器活动系统数据收集集，由 DMV 快照和性能计数器收集器类型组成。收集器每 60 秒运行一次，数据每 15 分钟上传一次，默认保留 14 天。

服务器活动系统数据收集集从多个与 SQL Server 相关的统计信息中收集信息，例如来自 DMV 的等待、锁、闩锁和内存统计信息。此外，该收集集还收集 Windows Server 和 SQL Server 性能计数器，以从系统及系统上运行的进程中检索 CPU 和内存使用情况等信息。

### 磁盘使用情况报表

磁盘使用情况报表基于磁盘使用情况系统数据收集集。默认情况下，该收集集每六小时收集一次磁盘使用情况数据，并保留数据两年。

默认情况下，磁盘使用情况系统数据收集集保留数据的时间比其他系统数据收集集更长。磁盘使用情况系统数据收集集收集的数据量很小，较长的保留期使得可以随时间跟踪文件空间使用情况，以便进行容量规划。

### 查询统计信息报表

查询统计信息报表基于查询统计信息系统数据收集集。该收集集每 10 秒运行一次，数据每 15 分钟上传一次，默认保留两周。该收集集是最耗资源的。为避免上传该收集集收集的数据所带来的持续开销，数据会缓存在本地文件系统中，并由 SSIS 每 15 分钟上传一次。

SQL Server 根据以下因素确定在查询统计信息报表中显示的最昂贵查询：

- 已用时间
- 工作者时间
- 逻辑读取
- 逻辑写入
- 物理读取
- 执行次数

## 实践：配置管理数据仓库

在本实践中，你将配置性能数据仓库，设置内置的收集集，并分析数据收集结果。

### 练习 1 配置管理数据仓库

在本练习中，你将配置管理数据仓库，并为新创建的管理数据仓库配置数据收集。你还将探索查看收集的结果。要完成本练习，请执行以下步骤：

- 1. 启动 SQL Server Management Studio，连接到你的实例，展开 Management 节点，右键单击 Data Collection，并选择 Configure Management Data Warehouse。
- 2. 单击 Next，并选择 Create Or Upgrade A Management Data Warehouse。
- 3. 使用所有默认设置创建名为 PerfData 的新数据库。单击 Next。
- 4. 选择与你的 SQL Server 服务帐户对应的登录名和 mdw_admin 角色。
- 5. 单击 Finish 创建管理数据仓库。
- 6. 查看在 PerfData 数据库中创建的对象。
- 7. 右键单击 Data Collection 节点，选择 Configure Management Data Warehouse，并单击 Next。
- 8. 选择 Set Up Data Collection，并单击 Next。
- 9. 为你的管理数据仓库选择 PerfData 数据库，并单击 Next。
- 10. 单击 Finish。
- 11. 右键单击 Data Collection 节点，选择 Reports、Management Data Warehouse 和 Disk Usage Summary。
- 12. 查看结果。

### 课程摘要

- 数据收集器可以查询 DMV 和 DMF 以检索有关系统操作的详细信息。
- 数据收集器可以检索提供 SQL Server 和服务器性能指标的性能计数器。
- 数据收集器可以捕获已发生的 SQL Trace 事件。
- 使用中央管理数据仓库来捕获历史性能信息。
- 使用数据收集来收集 SQL Server 实例的性能数据。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

- 1. 你必须集中管理 SQL Server 容量管理任务，并通过实施成本最低、配置和维护所需精力最少的解决方案，根据已知基线评估性能。你应该实施哪种解决方案？
- A. 安装 SQL Server 2012 实例并从动态管理对象收集数据。
- B. 安装 SQL Server 2012 实例并实施管理数据仓库。
- C. 配置 Windows 性能监视器。
- D. 实施 Microsoft System Center Operations Manager。

- 2. 你需要授予用户访问管理数据仓库报表的权限。应该将用户添加到哪个角色？
- A. mdw_admin
- B. mdw_reader
- C. dc_operator
- D. dc_proxy

- 3. 服务器活动报表包括哪些内容？（每个答案都提供一个完整的解决方案。选择两个。）
- A. CPU、内存、磁盘和网络 I/O
- B. 磁盘和文件使用情况的趋势和详细信息
- C. 按 CPU、持续时间、读取和写入排名的最昂贵查询
- D. SQL Server 等待和 SQL Server 活动

### 第 5 课：识别瓶颈

当识别出 SQL Server 性能问题时，该问题通常可归因于资源瓶颈。在本课中，你将学习如何识别常见瓶颈及其对 SQL Server 性能可能产生的影响。

- 本课结束后，你将能够：
- 识别 I/O 瓶颈。
- 识别内存瓶颈。
- 识别 CPU 瓶颈。
- 预计课程时间：30 分钟

### 监视磁盘使用情况

SQL Server 使用 Microsoft Windows 操作系统 I/O 服务在磁盘上执行读写操作。尽管由 SQL Server 发出 I/O 请求，但操作系统协调实际的磁盘 I/O。I/O 子系统包括系统总线、磁盘控制器卡、磁盘和其他 I/O 设备。磁盘 I/O 经常是系统中瓶颈的原因。

监视磁盘活动涉及以下两个关注领域：

- 监视磁盘 I/O 并检测过度分页
- 隔离 SQL Server 创建的磁盘活动

### 监视磁盘 I/O 并检测过度分页

可用于确定磁盘活动的两个计数器是：

- PhysicalDisk: % Disk Time
- PhysicalDisk: Avg. Disk Queue Length

在系统监视器中，PhysicalDisk: % Disk Time 计数器监视磁盘忙于读写活动的时间百分比。如果 PhysicalDisk: % Disk Time 计数器较高（超过 90%），请检查 PhysicalDisk: Current Disk Queue Length 计数器，以查看有多少个请求正在等待磁盘访问。等待的 I/O 请求数应保持在不超过构成物理磁盘的主轴数量的 1.5 到 2 倍。大多数磁盘只有一个主轴，尽管冗余独立磁盘阵列（RAID）设备通常有多个主轴。硬件 RAID 设备在系统监视器中显示为一个物理磁盘。





使用 Current Disk Queue Length 和 % Disk Time 计数器的值来检测磁盘子系统中的瓶颈。如果 Current Disk Queue Length 和 % Disk Time 计数器值持续偏高，请考虑执行以下操作之一：

- 使用更快的磁盘驱动器。
- 将一些文件移动到其他磁盘或服务器
- 如果正在使用 RAID 阵列，请向其中添加磁盘

如果正在使用 RAID 设备，% Disk Time 计数器可能会指示大于 100% 的值。如果是，请使用 PhysicalDisk: Avg. Disk Queue Length 计数器来确定平均有多少个系统请求正在等待磁盘访问。

I/O 受限的应用程序和系统可能会使磁盘保持持续活动状态。

监视 Memory: Page Faults/sec 计数器，以确保磁盘活动不是由分页引起的。对于 SQL Server 实例，分页通常不是磁盘 I/O 瓶颈的原因；但是，操作系统级别的分页可能会影响磁盘子系统的性能。在基于 Windows 的操作系统中，分页是由以下原因引起的：

- 配置为使用过多内存的进程。
- 文件系统活动。

如果同一硬盘上有多个逻辑分区，请使用逻辑磁盘计数器，而不是物理磁盘计数器。查看逻辑磁盘计数器，以帮助确定哪些文件被频繁访问。在找到读/写活动级别较高的磁盘后，请查看读取特定和写入特定的计数器，以了解导致每个逻辑卷上负载的磁盘活动类型，例如 Logical Disk: Disk Write Bytes/sec。

## 隔离由 SQL Server 创建的磁盘活动

可监视以下两个计数器，以确定 SQL Server 组件生成的 I/O 量：

- SQL Server: Buffer Manager: Page reads/sec.
- SQL Server: Buffer Manager: Page writes/sec.

在系统监视器中，这些计数器通过检查以下性能领域来监视 SQL Server 组件生成的 I/O 量：

- 将页写入磁盘
- 从磁盘读取页

如果这些计数器的值接近硬件 I/O 子系统的容量限制，请尝试通过优化应用程序或数据库来减少 I/O 操作（例如索引覆盖、更好的索引或规范化、提高硬件的 I/O 容量或添加内存），从而降低这些值。例如，可以使用数据库引擎优化顾问分析典型的 SQL Server 工作负载，并生成有关索引、索引视图和分区的建议，以提高服务器性能。

**更多信息** DATABASE ENGINE TUNING ADVISOR
可以在 http://msdn.microsoft.com/en-us/library/ms191531.aspx 上了解有关数据库引擎优化顾问的详细信息。

## 监视内存使用情况

定期监视 SQL Server 实例，以确认内存使用量在典型范围内。要监视低内存状况，请使用以下对象计数器：

- Memory: Available Bytes
- Memory: Pages/sec

Available Bytes 计数器指示当前可供进程使用的内存字节数。Pages/sec 计数器指示由于硬页错误而从磁盘检索的页数，或由于页错误而写入磁盘以释放工作集中空间的页数。

Available Bytes 计数器值低可能表明计算机上总体内存不足，或表明某个应用程序未释放内存。Pages/sec 计数器速率高可能表明分页过多。监视 Memory: Page Faults/sec 计数器，以确保磁盘活动不是由分页引起的。

即使计算机有大量可用内存，分页（因此是页错误）的低速率也是典型的。Microsoft Windows 虚拟内存管理器 (VMM) 在修剪这些进程的工作集大小时，会从 SQL Server 和其他进程中获取页。此 VMM 活动往往会导致页错误。要确定是 SQL Server 还是其他进程导致了过多的分页，请监视 SQL Server 进程实例的 Process: Page Faults/sec 计数器。

## 隔离 SQL Server 使用的内存

默认情况下，SQL Server 会根据可用系统资源动态更改其内存要求。如果 SQL Server 需要更多内存，它会查询操作系统以确定是否有可用的空闲物理内存并使用可用内存。如果 SQL Server 不需要当前分配给它的内存，则在请求时会将内存释放给操作系统。但是，可以通过使用 min server memory 和 max server memory 服务器配置选项来覆盖使用动态内存的选项。

**更多信息** SERVER MEMORY OPTIONS
可以在 http://msdn.microsoft.com/en-us/library/ms178607(v=sql.110).aspx 上了解有关服务器内存选项的详细信息。

要监视 SQL Server 使用的内存量，请检查以下性能计数器：

- Process: Working Set
- SQL Server: Buffer Manager: Buffer Cache Hit Ratio
- SQL Server: Buffer Manager: Total Pages
- SQL Server: Memory Manager: Total Server Memory (KB)

Working Set 计数器显示进程使用的内存量。如果此数字始终低于 min server memory 和 max server memory 服务器选项设置的内存量，则 SQL Server 配置为使用过多内存。

Buffer Cache Hit Ratio 计数器特定于某个应用程序。但是，90% 或更高的速率是可取的。添加更多内存，直到该值始终大于 90%。大于 90% 的值表示超过 90% 的所有数据请求都从数据缓存中得到了满足。

如果与计算机中的物理内存量相比，Total Server Memory (KB) 计数器始终偏高，则可能表明需要更多内存。

## 监视 CPU 使用情况

定期监视 Microsoft SQL Server 实例，以确定 CPU 使用率是否在正常范围内。CPU 使用率持续偏高可能表明需要升级 CPU 或添加多个处理器。CPU 使用率高也可能表明应用程序调校或设计不佳。优化应用程序可以降低 CPU 使用率。

确定 CPU 使用率的有效方法是在系统监视器中使用 Processor: % Processor Time 计数器。此计数器监视 CPU 在执行非空闲线程上花费的时间。持续处于 80% 到 90% 的状态可能表明需要升级 CPU 或添加更多处理器。对于多处理器系统，请为每个处理器监视此计数器的单独实例。此值表示特定处理器上的处理器时间总和。要确定所有处理器的平均值，请改用 System: % Total Processor Time 计数器。

还可以监视以下计数器来监视处理器使用情况：

- Processor: % Privileged Time 对应处理器在执行 Microsoft Windows 内核命令（例如处理 SQL Server I/O 请求）上花费的时间百分比。如果此计数器在 Physical Disk 计数器也高时始终偏高，请考虑安装更快或更高效的磁盘子系统。
- Processor: % User Time 对应处理器在执行用户进程（例如 SQL Server）上花费的时间百分比。
- System: Processor Queue Length 对应等待处理器时间的线程数量。当进程的线程所需的处理器周期多于可用周期时，就会出现处理器瓶颈。如果多个进程尝试使用处理器时间，您可能需要安装更快的处理器。或者，如果您有多处理器系统，可以添加一个处理器。

在检查处理器使用情况时，请考虑 SQL Server 实例执行的工作类型。如果 SQL Server 执行大量计算（例如涉及聚合的查询或不需要磁盘 I/O 的内存受限查询），则可以使用 100% 的处理器时间。如果这导致其他应用程序的性能下降，请尝试更改工作负载。例如，将计算机专门用于运行 SQL Server 实例。

在处理许多客户端请求时，使用率接近 100% 可能表明进程正在排队等待处理器时间，从而造成瓶颈。通过添加更快的处理器来解决此问题。

## 实践：使用 SQL Server Management Studio 配置内存选项

在此实践中，您将使用 SQL Server Management Studio 配置 SQL Server 的内存选项。

## 练习 1：配置固定内存量

在此练习中，您将设置内存选项以使用固定内存量。要完成此练习，请执行以下步骤：

- 1. 启动 SQL Server Management Studio 并连接到您的实例。
- 2. 在对象资源管理器中，右键单击服务器并选择“属性”。
- 3. 单击“内存”节点。
- 4. 在“服务器内存选项”下，输入所需的最小服务器内存和最大服务器内存量。

## 课程摘要

- 定期监视 SQL Server 实例，以确认内存使用量在典型范围内。
- 磁盘 I/O 经常是系统中瓶颈的原因。
- 定期监视 Microsoft SQL Server 实例，以确定 CPU 使用率是否在正常范围内。CPU 使用率持续偏高可能表明需要升级 CPU 或添加多个处理器。CPU 使用率高也可能表明应用程序调校或设计不佳。优化应用程序可以降低 CPU 使用率。





## 课程复习

回答以下问题以测试您对本课信息的了解。您可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的解释。

- 1. 您将使用哪些计数器来确定 SQL Server 的 CPU 使用率是否在正常范围内？（每个正确答案均为完整解决方案。全部选出。）

- A. Processor: % Privileged Time

- B. Processor: % User Time

- C. SQL Server: Buffer Manager: Page reads/sec

- D. SQL Server: Buffer Manager: Page writes/sec

- 2. PhysicalDisk: % Disk Time 测量什么？

- A. 磁盘忙于读/写活动的时间百分比

- B. 发出的物理数据库页写入数

- C. 用于存储已编译查询的页数

- D. 磁盘系统未处理请求且未排队工作的时间百分比

- 3. 通过使用 Windows 性能监视器，您已识别出大量线程正在等待处理器时间。您应该怎么做来解决性能问题？

- A. 添加 RAM。

- B. 向存储子系统添加磁头。

- C. 禁用超线程。

- D. 安装更快的处理器。

## 案例场景

在以下案例场景中，应用您所学的关于故障排除 SQL Server 2012 的知识。您可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：识别查询性能不佳

您最近将 SQL Server 2012 Enterprise 版部署到配备 128 GB 内存的新服务器上。销售应用程序也作为此部署的一部分进行了升级。销售团队发现，升级后月末报表的性能不再令人满意。请记住此信息，回答以下问题：

- 1. 您将使用哪个工具来识别此报表使用的查询？

- 2. 您将如何识别性能不佳是否是由缺少索引引起的？

### 案例场景 2：部署审核

您已将薪资数据库的 SQL Server 从 SQL Server 2008 升级到 SQL Server 2012。由于新的法规要求，您需要审核数据库中 Employee 表的任何更新。法规规定，审核信息必须存储在应用程序事件日志中，并且必须审核所有事件。请记住此信息，回答以下问题：

- 1. 您将使用哪个查询来创建服务器审核？

- 2. 您将如何启用服务器审核？

- 3. 您将使用哪个查询来审核 Employee 表？

## 建议做法

为了帮助您成功掌握本章中提出的考试目标，请完成以下任务。

### 使用 SQL Server Profiler 创建跟踪

在完成以下练习中的每个任务之前，列出您将采取的步骤来完成任务。完成任务后，评估您对必要步骤的预测有多准确。

- 练习 1 创建跟踪以捕获死锁图，并将跟踪设置为在 SQL Server 启动时自动启动。

- 练习 2 创建跟踪以捕获可用作实例性能基线的查询性能统计信息。

### 使用性能监视器捕获性能基线

在完成以下练习中的每个任务之前，列出您将采取的步骤来完成任务。完成任务后，评估您对必要步骤的预测有多准确。

- 练习 1 创建数据收集集，以捕获操作系统和 SQL Server 计数器以生成性能基线。

## 答案

### 第 1 课

- 1. 正确答案：A

- A. 正确：System: Processor Queue Length 指示计算机级别上等待分配处理器的进程数。

- B. 错误：System: Processor Queue Length 包括所有等待分配处理器资源的 SQL Server 请求。该计数器还包括任何其他应用程序和操作系统中等待处理器资源的请求。

- C. 错误：您可以使用带有所有关联实例的 Processor: % Processor Time 计数器来推导正在积极执行工作的处理器数量。

- D. 错误：给定处理器的使用时间是从 Processor: % Processor Time 计数器的实例中检索的。

- 2. 正确答案：D

- A. 错误：Free pages 是所有空闲列表上的页总数。

- B. 错误：Page lookups/sec 是查找缓冲池中页的请求数。

- C. 错误：Page reads/sec 是每秒发出的物理数据库页读取数。

- D. 正确：Page Life Expectancy 是页面在没有引用的情况下将在缓冲池中停留的秒数。

- 3. 正确答案：A

- A. 正确：Physical Disk: Avg. Disk Queue Length 计数器确定平均等待磁盘访问的系统请求数量。

- B. 错误：PhysicalDisk: % Disk Time 计数器监视磁盘忙于读/写活动的时间百分比。

- C. 错误：SQL Server: Buffer Manager: Page reads/sec 是每秒发出的物理数据库页读取数。

- D. 正确：SQL Server: Buffer Manager: Page writes/sec 是每秒发出的物理数据库页写入数。

### 第 2 课

- 1. 正确答案：A 和 D

- A. 正确：扩展事件具有高度可扩展且高度可配置的架构，使用户能够收集故障排除或识别性能问题所需的尽可能多或尽可能少的信息。

- B. 错误：数据库引擎优化向导建议可以优化查询性能的索引和分区。

- C. 错误：资源管理器允许您限制一个或多个连接可用的资源。

- D. 正确：分析器使您能够捕获实例上的查询活动，然后使用系统监视器捕获的性能计数器将查询与性能计数器相关联。

- 2. 正确答案：C 和 D

- A. 错误：SQL:BatchComplete 指示 SQL Server 批处理已完成。

- B. 错误：SQL:StmtStarting 指示 Transact-SQL 语句已启动。

- C. 正确：SQL:StmtCompleted 指示 T-SQL 语句已完成。

- D. 正确：RPC:Completed 指示远程过程调用（存储过程）已完成。

- 3. 正确答案：A 和 B

- A. 正确：Lock:Deadlock Chain 事件类为死锁中的每个参与者生成。

- B. 正确：Lock:Deadlock 事件类在尝试获取锁被取消时生成，因为该尝试是死锁的一部分并被选为死锁受害者。

- C. 错误：SQL Server Profiler 中没有进程事件。

- D. 错误：SQL Server Profiler 中没有链事件。

### 第 3 课

- 1. 正确答案：C

- A. 错误：该视图返回执行线程遇到的所有等待的信息。您可以使用此聚合视图来诊断 SQL Server 以及特定查询和批处理的性能问题。

- B. 错误：sys.dm_exec_sessions 视图提供有关实例中每个连接的信息，但不包含有关任何正在运行的请求的信息。

- C. 正确：blocking_session_id 列列出正在阻止连接的 SPID。

- D. 错误：虽然 sys.dm_os_waiting_tasks 视图列出正在等待资源可用的进程，但您无法使用此视图定位被阻止的进程。

- 2. 正确答案：D

- A. 错误：sys.dm_db_missing_index_columns 返回有关缺少索引的数据库表列的信息。

- B. 错误：sys.dm_db_missing_index_groups 返回特定缺少索引组中包含哪些缺少索引的信息。

- C. 错误：sys.dm_db_missing_index_group_stats 返回缺少索引组的摘要信息。

- D. 正确：sys.dm_db_missing_index_details 返回有关缺少索引的详细信息，包括表名。

### 第 4 课

- 1. 正确答案：B

- A. 错误：基于策略的管理功能用于检查实例的规则，而不是用于收集空间和性能信息。

- B. 正确：SQL Server 2012 中的性能数据仓库使您能够快速针对 SQL Server 实例配置数据收集，以整合所有容量管理和性能基线分析。

- C. 错误：虽然您可以使用 SSIS 包重写所有代码，但这比使用性能数据仓库的内置功能需要更多精力。

- D. 错误：System Center Operations Manager 2007 无法捕获性能数据以与基线进行评估。

- 2. 正确答案：B

- A. 错误：mdw_admindim 角色提供对管理数据仓库的完全访问权限。

- B. 正确：mdw_reader 角色提供读取访问权限，这是访问报表的用户所需的。

- C. 错误：dc_operator 数据收集器角色提供对配置的读取和更新访问权限。

- D. 错误：dc_proxy 数据收集器角色提供对配置的读取访问权限。

- 3. 正确答案：A 和 D

- A. 正确：服务器活动历史记录报告包括 CPU、内存、磁盘和网络 I/O。





- B. 错误：磁盘使用情况摘要报告包括磁盘和文件使用情况的趋势和详细信息。
- C. 错误：查询统计信息历史记录报告包括按 CPU、持续时间、读取和写入排名的最昂贵查询。
- D. 正确：服务器活动历史记录报告包括 SQL Server 等待和 SQL Server 活动。

## Lesson 5

- 1. 正确答案：A 和 B
  - A. 正确：处理器：特权时间百分比对应处理器用于执行 Microsoft Windows 内核命令（例如处理 SQL Server I/O 请求）的时间百分比。如果此计数器在物理磁盘计数器较高时持续偏高，请考虑安装更快或更高效的磁盘子系统。
  - B. 正确：处理器：用户时间百分比对应处理器用于执行用户进程（例如 SQL Server）的时间百分比。
  - C. 错误：缓冲区管理器对象提供用于监视 SQL Server 如何使用缓冲池的计数器。每秒页面读取数衡量每秒发出的物理数据库页面读取数。
  - D. 错误：缓冲区管理器对象提供用于监视 SQL Server 如何使用缓冲池的计数器。每秒页面写入数衡量每秒发出的物理数据库页面写入数。

- 2. 正确答案：A
  - A. 正确：物理磁盘：磁盘时间百分比计数器监视磁盘忙于读/写活动的时间百分比。
  - B. 错误：每秒页面写入数指示每秒发出的物理数据库页面写入数。
  - C. 错误：过程缓存页面：用于存储已编译查询的页面数。
  - D. 错误：逻辑磁盘|物理磁盘空闲时间百分比报告磁盘系统未处理请求且未排队工作的时间百分比。

### 3. 正确答案：D

- A. 错误：增加内存通常无法帮助减少等待处理器时间的线程数。
- B. 错误：提高 IOPS 或存储吞吐量通常无法帮助减少等待处理器时间的线程数。
- C. 错误：禁用超线程通常无法帮助减少等待处理器时间的线程数。
- D. 正确：处理器队列长度对应等待处理器时间的线程数。当进程的线程所需处理器周期多于可用周期时，就会出现处理器瓶颈。如果多个进程尝试使用处理器时间，您可能需要安装更快的处理器。或者，如果您拥有多处理器系统，可以添加处理器。

## Case Scenario 1

- 1. 可以使用 SQL Server Profiler 帮助识别报告执行的慢查询或查询。

- 2. 当 SQL Server 处理查询时，优化器会保留其尝试用于满足查询的索引记录。如果找不到这些索引，SQL Server 会创建缺失索引的记录。可以使用 sys.dm_db_missing_index_details DMV 查看此信息。

## Case Scenario 2

- 1. 使用以下语句创建服务器审核：

```sql
CREATE SERVER AUDIT PayrollAudit
TO APPLICATION_LOG
WITH (QUEUE_DELAY = 0, ON_FAILURE = SHUTDOWN);
GO
```

- 2. 使用以下语句启动服务器审核：

```sql
ALTER SERVER AUDIT PayrollAudit
WITH
(
STATE = ON
)
GO
```

- 3. 使用以下命令审核对 employees 表的任何更新：

```sql
CREATE DATABASE AUDIT SPECIFICATION EmployeeUpdateAudit
FOR SERVER AUDIT PayrollAudit
ADD
(
UPDATE
ON HumanResources.Employees
)           BY PUBLIC
WITH
(           STATE = ON
)
GO
```

## Indexes and Concurrency

### Exam objectives in this chapter:

- 实现和维护索引。
- 识别和解决并发问题。

作为数据库管理员，您日常工作的大部分内容涉及确保数据库运行良好并能容纳所需数量的并发用户。在本章中，您将探讨索引的概念及其如何帮助解决性能问题。您还将探讨影响并发的因素。

### Lessons in this chapter:

- 第 1 课：实现和维护索引 418
- 第 2 课：识别和解决并发问题 442

### Before You Begin

要完成本章中的练习，您必须具备：

- 已安装 Microsoft SQL Server 2012 Enterprise 版。
- 实例中已安装 AdventureWorks2012 数据库。
- 实例中已安装 AdventureWorksDW2012 数据库。

### Lesson 1: Implementing and Maintaining Indexes

本课将向您介绍各种索引类型、其特征及建议用法。通过选择合适的索引，您可以对数据库性能产生显著影响。尽管索引不是解决性能问题的唯一方法，但通常是数据库管理员考虑的首要方法之一。

本课结束后，您将能够：

- 了解不同的索引类型和索引结构。
- 设计用于高效数据检索的索引。
- 了解包括统计信息在内的索引内部原理。
- 创建和修改索引。
- 确定适当的消除碎片策略。
- 为索引和统计信息创建维护计划。

预计课程时间：90 分钟

### Understanding the Anatomy of a Balanced Tree (B-Tree)

在讨论各种索引类型的详细信息之前，您必须了解平衡树数据结构的概念。树的起始部分称为根节点。根节点下方是 1..n 个中间级页面。每个中间级页面可以有其他中间级页面。最后一级由叶级页面组成。您可以在图 10-1 中看到此结构。

![](img/59f8a99a90772f125fba7c8bc5614a94_444_0.png)

图 10-1. 平衡树（B 树）

如果树不平衡，存储引擎可能需要访问六个级别才能到达一条数据，但只需三个级别即可到达另一条数据。但是，由于 B 树的结构，查询优化器最多知道到达叶页面所需的页面访问次数。当页面已满时，必须拆分它以保持此平衡条件。

堆是无序的数据集合。在数据呈现用于存储时，它会被追加到最后一个数据页，如图 10-2 所示。由于缺乏组织，堆在数据检索方面性能较差，因为必须扫描每个叶页面来查找满足查询谓词的行。但是，堆对于批量加载数据非常高效。通常在加载包含数百万行数据的表时，会先删除所有索引，以最大速度加载数据，然后重新应用索引。

![](img/59f8a99a90772f125fba7c8bc5614a94_445_0.png)

聚集索引和非聚集索引都可以分区以提供更好的性能。例如，如果您的数据库中按销售年份组织了销售数据，则可以按销售年份对索引进行分区。对于每个分区，都有一个单独的 B 树，因此如果您只关注 2010 年的数据，则需要浏览的 B 树将比 15 年的数据全部在一个 B 树中时小得多。

### Understanding Index Types and Structures

本节将逐一介绍不同的索引类型，并讨论其主要特征、用途和限制。以下是 SQL Server 2012 中可用的索引类型：

- 聚集索引
- 非聚集索引
- 覆盖索引
- 筛选索引
- 主 XML 索引
- 次 XML 索引（路径、属性、值）
- 空间索引
- 全文索引
- 列存储索引

### Clustered Indexes

聚集索引是一种结构，实际表数据位于索引的叶级页面中。数据按聚集键的顺序进行物理排序。要读取某行的数据，存储引擎会浏览树结构直到到达相应的叶级页面，然后即可检索请求的数据。

聚集索引键 (CIK) 是表数据的行标识符。此键也会添加到在表上创建的任何非聚集索引中。因此，为降低开销，首选并建议具有以下特征的键：

- 唯一：自然唯一，或通过为重复项添加唯一化标识符实现
- 窄：字节数越少越好
- 静态：不更新 CIK；更新聚集索引和非聚集索引，因为 CIK 是其非聚集索引结构的一部分

> **重要：唯一化标识符**
>
> 此术语描述基于键列值具有重复行的聚集索引。聚集索引必须是唯一的。为使这些行唯一，SQL Server 会向任何重复值添加一个 4 字节的内部整数。

### Non-Clustered Indexes

非聚集索引仅包含键，不包含实际数据。（您将在本章稍后的*覆盖索引*部分中了解此内容的变体。）除了键列之外，SQL Server 还会在表中存储该行的聚集键。这使存储引擎能够使用非聚集索引来减少返回的行数，然后使用聚集键转到聚集索引以检索请求的数据。

> **注意：索引限制**
>
> 索引键（聚集和非聚集）的定义最多可包含 16 个键列，总长度最多为 900 字节。

非聚集索引可以应用于堆或聚集表。唯一的区别在于行的标识方式。对于基于聚集表的非聚集索引，非聚集索引包含聚集索引键以定位基表中的行。对于堆，非聚集索引使用行标识符 (RID) 来代替聚集索引键。

### Covering Indexes

包含满足查询所需所有信息的非聚集索引称为覆盖索引。覆盖索引是提高查询性能的关键策略。SQL Server 2005 引入了包含列的概念。它们使数据库管理员能够将信息添加到非聚集索引数据页，并避免



要在聚集索引中查找行。与任何优化一样，你必须决定包含列是否值得在修改表中的数据时发生的额外维护工作。

## 筛选索引

筛选索引在 SQL Server 2008 中引入，可用于减小 B-Tree 的大小。假设你有一个状态表。在任何时候，少于 5% 的状态为挂起。要处理挂起请求，你通常只想选择状态为挂起的那些行。通过添加筛选索引（本质上是带有 WHERE 子句的索引），你可以再次限制 B-Tree 中的数据量。无需扫描数百万行来查找挂起状态，只需浏览筛选索引即可找到那些行。

筛选索引与另一项功能（称为稀疏列）结合使用时也很有用。在稀疏列的情况下，你可能有一个包含 1,500 列的表，但对于每一行，只有 5% 的列包含数据。通过创建筛选索引并指定 WHERE 列 IS NOT NULL，你可以创建一个仅包含含有数据的行的 B-Tree。

## 主 XML 索引和辅助 XML 索引

XML 数据类型在 SQL Server 2005 中引入，可用于在表列中存储 XML 文档或片段。为了在查询 XML 数据时提供合理的性能，你必须创建一个或多个 XML 索引。如果未创建 XML 索引，则必须将整个 XML 文档加载到 XML 文档对象模型（DOM）中并进行搜索。通过正确应用 XML 索引，可以避免为检查的每一行创建 XML DOM 的开销。本课稍后将讨论四种 XML 索引类型及其支持的数据访问模式。

## 空间索引

GEOGRAPHY 数据类型和 GEOMETRY 数据类型在 SQL Server 2005 中引入，表示坐标类型数据。一种称为空间索引的专用索引类型对于查询空间数据时获得良好性能非常重要。本课稍后将介绍创建空间索引的过程。

## 全文索引

全文索引能够高效搜索文本数据，通常通过使用文本中彼此相近的单词、指定模糊搜索条件，甚至请求从另一个单词变形生成的单词来实现。例如，如果你搜索“drive”，将返回“drives”、“drove”、“driving”和“driven”。

## 列存储索引

SQL Server 2012 中添加的一种新索引类型是列存储索引。此索引不使用 B-Tree 结构，而是使用面向列的存储，对于数据仓库操作非常高效。

## 快速检查

- 哪种索引类型在叶级数据页中存储实际表数据？

## 快速检查答案

- 聚集索引在叶级数据页中存储实际数据。

## 设计用于高效检索的索引

在设计索引时，还有改进性能的其他注意事项。这些注意事项适用于聚集索引和非聚集索引。

构建多列索引时，始终先列出等值列，再列出不等值列。等值列是在 WHERE 子句中使用等号（=）列出的列。不等值列可能列为大于（>）或 BETWEEN。

选择等值列的顺序时，始终先列出最具选择性的列。列出所有等值列后，继续列出不等值列，同样先列出最具选择性的列。

如果要连接到另一个表，应该为用于连接到另一个表的列建立索引。这能提供非常高效的过滤。

## 聚集索引

在以下三种情况下，聚集索引是检索数据最高效的索引：

- 返回表中大百分比列的查询
- 基于聚集索引键返回单行的查询
- 返回基于范围数据的查询

插入数据时，如果聚集索引键是按顺序递增的值，则插入操作会追加到最后一个数据页。这减少了页分割。页分割是一项资源密集型操作，可能会降低性能。

## 非聚集索引

在以下两种情况下，非聚集索引是检索数据最高效的索引：

- 返回少量行的查询
- 可由索引覆盖的查询

### 注意：覆盖索引和效率

虽然每个聚集索引都是覆盖索引（即，仅通过访问索引即可满足查询），但聚集索引通常不是最高效的索引。聚集索引按定义必须返回整行数据。覆盖非聚集索引可能只需要表中的部分列即可满足查询。因为非聚集索引每页的行数比聚集索引多，所以满足查询所需的磁盘 I/O 更少。

## 覆盖索引

要创建高效的覆盖索引，请考虑对 SELECT 列表中尚未属于键列的列使用 INCLUDE 列。

## 筛选索引

在以下两种情况下，筛选索引是检索数据最高效的索引：

- 与稀疏列结合使用以定位特定非空行时
- 经常选择的查询仅为行的小子集时

## 主 XML 索引和辅助 XML 索引

当 XML 数据存储在具有 XML 数据类型的列中时，访问 XML 文档中的单个节点可能会很慢。XML 数据类型列不能使用非聚集索引类型进行索引。XML 索引专门用于对这种复杂数据类型进行索引。

第一个 XML 索引必须是主 XML 索引类型。主 XML 索引会构建一个节点表。XML 文档中的每个元素在节点表中都会有一行。因此，如果你有许多行，每行都包含带有许多节点的 XML 文档，则 XML 索引的大小可能会非常大。表 10-1 所示的 XML 索引定义中可以看到这一点。

### 表 10-1 主 XML 索引节点表

| 列名 | 列描述 | 数据类型 |
|---|---|---|
| Id | ordpath 格式中的节点标识符 | varbinary(900) |
| Nid | 节点名称（标记化） | int |
| Tagname | 标记名称 | nvarchar(4000) |
| Taguri | 标记 URI | nvarchar(4000) |
| Tid | 节点数据类型（标记化） | int |
| value | 节点值的第一部分 | sql_variant |
| Lvalue | 长节点值（指针） | nvarchar(max) |
| Hid | 路径（标记化） | varchar(900) |
| Xsinil | 是否为 NULL (xsinil) | Bit |
| xsi:type | 是否使用 xsi:type | Bit |
| pk1 | 基表的主键 | int |

除了主 XML 索引外，还有三种辅助 XML 索引类型：

- PATH 辅助 XML 索引由 hid 和 value 列上的常规非聚集索引组成。此索引支持诸如 XML 数据类型的 .exist() 方法等操作。
- PROPERTY 辅助 XML 索引由 pk1、hid 和 value 列上的常规非聚集索引组成。此索引对于搜索具有特定值的节点很有用。
- VALUE 辅助 XML 索引由 value 和 hid 列上的常规非聚集索引组成。这本质上是 PATH 索引的逆向，如果你要为给定 PATH 搜索后代节点，则它最有用。

## 全文索引和语义搜索

SQL Server 提供在 char、varchar、nchar、nvarchar、text、ntext、image、xml、varbinary 和 varbinary(max) 数据类型上创建特殊索引的功能。这些不是 B-Tree 样式的索引，而是基于令牌的功能索引，用于存储关于重要单词的信息，即它们在数据库中的列或表内的文本中所处的位置。

每个表只允许有一个全文索引，它包含该表中所有已编入索引列的所有令牌。这使你能够高效地搜索一个列中与其他列中重要单词相关的单词。全文搜索还允许你执行变形搜索。搜索单词“Runtime”还将返回包含“run-time”、“run-time's”、“run-times”等的行。这可能是一个非常强大的功能，而使用传统 T-SQL 构造无法实现。

全文索引使用 IFilters 执行内部单词拆分、词干提取和其他语法工作。已安装一些默认 IFilters（XML、HTML 和 Office 2007），还可以手动安装其他 IFilters，例如 Office 2010 和 Adobe 产品的 IFilters。

> **更多信息** 全文搜索与语义搜索
>
> 可以在 http://msdn.microsoft.com/en-us/library/gg492075.aspx 上了解有关语义搜索的更多信息。全文搜索和语义搜索的系统目录视图可在 http://msdn.microsoft.com/en-us/library/cc280702.aspx 上找到。





## 列存储索引

SQL Server 2012 引入了一种非 B 树类型的索引：列存储。列存储索引基于 PowerPivot 使用的 VertiPaq 引擎技术。添加列存储索引是为了针对典型的数据仓库类型查询提供性能改进，这些查询会对大型数据集执行聚合操作。使用传统索引处理这些查询通常需要数分钟或数小时。联机事务处理 (OLAP) 立方体常被用来提供业务所需的性能水平。

数据仓库类型查询通常在每个查询中只使用表中的少数几列。在这些场景中，通过使用基于列的索引结构而不是基于行的索引，可以提升性能。

由于列存储索引按列而非按行组织数据，SQL Server 可以通过压缩重复的数据值来优化存储。这种更高级别的压缩（大约是 PAGE 压缩压缩率的两倍）使这种索引类型成为非常有效的索引工具。

以下 T-SQL 示例是数据仓库查询的典型示例，该查询可以从在其事实表上添加列存储索引中受益。通常，这些数据仓库查询包含多个聚合（AVG 和 SUM）、多个列的 GROUP BY 以及使用 ORDER BY 子句进行排序。

```
T-SQL
USE [AdventureWorksDW2012]
GO
SET STATISTICS TIME ON
SELECT Dp.EnglishProductName, Dd.WeekNumberOfYear, Dd.CalendarYear,
AVG(fpi.UnitCost), SUM(fpi.UnitsOut)
FROM dbo.FactProductInventory as fpi
INNER JOIN dbo.DimProduct as Dp ON fpi.ProductKey = dp.ProductKey
INNER JOIN dbo.DimDate as Dd ON fpi.DateKey = Dd.DateKey
WHERE Dd.CalendarYear >= 2000
GROUP BY Dp.EnglishProductName, Dd.WeekNumberOfYear, Dd.CalendarYear
ORDER BY Dp.EnglishProductName, Dd.CalendarYear, Dd.WeekNumberOfYear
SET STATISTICS TIME OFF
```

请注意耗时（消息选项卡），结果大致如下：

(93744 row(s) affected)
SQL Server Execution Times:
CPU time = 5870 ms, elapsed time = 4525 ms.

以下脚本向示例数据库 AdventureWorksDW2012 添加了以下列存储索引。这进一步演示了列存储索引可以提供的性能优势：

```
T-SQL
USE [AdventureWorksDW2012]
GO
CREATE NONCLUSTERED COLUMNSTORE INDEX [IX_CS_FactProductInventory]
ON dbo.FactProductInventory
(ProductKey, DateKey, UnitCost, UnitsIn, UnitsOut, UnitsBalance)
GO
```

添加列存储索引并重新运行相同查询后，执行统计信息显著加快：

```
(93744 row(s) affected)
SQL Server Execution Times:
CPU time = 1015 ms, elapsed time = 1730 ms.
```

通过检查图 10-3 中显示的查询计划，可以看到它使用了批处理模式下的列存储索引扫描。它也可以在行模式下运行；但是，这更慢，并会削弱列存储索引带来的许多性能优势。

![](img/59f8a99a90772f125fba7c8bc5614a94_452_0.png)

图 10-3 批处理模式下的列存储索引扫描

虽然这显示为并行操作，但此示例仅使用一个线程来执行 2,050 个批处理。针对更大数据集的类似查询将使用多个线程。列存储索引被分段为大约 100 万行，内部元数据存在以跟踪各段的最小值和最大值，并且在必要时也会使用段消除。

> **列存储索引限制**
>
> 列存储索引存在限制。许多初始限制可能会在后续版本中删除。目前：
>
> - 列存储索引中不允许使用以下数据类型：text, ntext, image, varchar(max), nvarchar(max), rowversion, binary, varbinary, sql_variant, uniqueidentifier, spatial, xml, timestamp, hierarchyid, datetimeoffset (scale > 2), decimal (precision > 18), numeric (precision > 18)
> - 存在列存储索引时，不允许更新基表
> - 如果必须将数据加载到带有列存储索引的表中，则必须设计适当的数据加载策略。有三种策略可供考虑，但随着列存储索引的使用越来越广泛，可能会出现更新的策略：
> - 禁用列存储索引、在基表中执行数据加载，然后重新生成列存储索引，是当今最常用的策略之一。
> - 将新数据加载到表中，然后使用分区切换将新数据引入基表，这种方法可能有效。
> - 如果大多数数据是静态的，一种有趣的策略是使用 UNION ALL 语句编写查询，以将静态的列存储索引数据与活动数据集合并。虽然不如完整的列存储索引理想，但当活动数据仅占总数据的一小部分时，这可能很有用。然后，在维护窗口期间，可以删除并重新创建整个数据集的列存储索引。

## 了解统计信息

统计信息是数据库中的对象，包含关于列中值分布的统计信息。查询优化器使用这些统计信息来确定行的基数。基数是指给定值存在的行数。

例如，在包含销售订单头信息的表中，销售订单号的基数将为 1。这告诉优化器该列具有高度选择性，并将限制查询返回的行数。因此，查询优化器将选择索引搜索算子而不是索引扫描算子。创建索引时，SQL Server 会创建索引主列中值分布的直方图。当索引中主列和第二列的组合使该列非常选择性时，手动创建多列统计信息可能很有用。但是，最佳实践是允许 SQL Server 自动创建和自动更新这些统计对象。只有在极少数情况下，才应考虑关闭此功能并手动更新统计信息。

以下是每个数据库可以打开或关闭的自动选项：

- **AUTO_UPDATE_STATISTICS** 启用此设置后，过时的现有统计信息会在查询优化需要时自动更新。这可能导致获取编译锁并发生执行计划重新编译。
- **AUTO_UPDATE_STATISTICS_ASYNC** 查询执行不会因统计信息的更新而被阻塞。统计信息将由后台线程更新，并在优化器下次需要时可用。
- **AUTO_CREATE_STATISTICS** 启用此设置后，在查询优化阶段所需的缺失统计信息将根据需要自动创建。要确定 SQL Server 是否正在自动为你创建统计信息，请运行以下查询：

```
T-SQL
-- Note set the context to your database as each database
-- Maintains its own sys.stats system table
USE [AdventureWorksDW2012]
GO

SELECT OBJECT_NAME(object_id),name, auto_created
FROM sys.stats
WHERE auto_created = 1
```

> **一个有趣的事实**
>
> 一个有趣的历史旁注：运行前面的查询时，你会注意到所有自动创建的统计信息都以 _WA_Sys_ 前缀开头。这是一种命名约定，可追溯到最初从 Sybase 移植的代码库。与普遍看法相反，WA 并不指华盛顿（SQL Server 的所在地），而是指加拿大滑铁卢，Sybase 产品在那里开发。

统计信息可以是行的采样，也可以是完整的（即所有行），具体取决于它们的创建或更新方式以及表中的行数。当达到以下任何阈值时，会发生自动统计信息更新：

- 行数为零的表中添加了一行或多行。
- 行数少于 500 行的表中添加了超过 500 行。
- 行数超过 500 行的表中添加了超过 500 行，并且累积的行修改超过表中总行数的 20%。

这对于在 tempdb 中创建的临时表可能会带来问题。从定义上讲，这些表始终为空，并且可能导致多个语句重新编译，因为它们有行被添加、更新和删除。

SQL Server 2012 现在允许通过在辅助服务器的 tempdb 中放置临时统计对象，在快照和可读辅助服务器上刷新或更新统计信息。

## 使用索引内部机制

有几个特定的动态管理视图 (DMV) 可用于检索有关索引的信息。其中一个 DMV 是 sys.dm_db_index_physical_stats。

可用的信息类型包括：

- 记录和页计数。
- 三种分配单元类型的明细：IN_ROW_DATA、ROW_OVERFLOW_DATA 和 LOB_DATA。





- 每个分配单元的碎片级别、索引深度和级别。
- 可用空闲空间。
- 压缩级别。
- 转发的记录。

可以向 sys.dm_db_index_physical_stats 提供不同的参数（'SAMPLED'；'LIMITED'；和 'DETAILED'）。'SAMPLED' 参数检查 1% 的数据页。如果索引或堆的页数少于 10,000 页，SQL Server 会自动将 'SAMPLED' 参数转换为 'DETAILED' 选项。'LIMITED' 参数是最快的模式，因为它仅扫描非叶级页。'DETAILED' 参数扫描所有页和所有统计信息，这可能是一项资源密集型操作。

以下示例查询索引统计信息并返回索引结构的详细信息。

### T-SQL

```
DECLARE @db_id SMALLINT, @object_id INT;
SET @db_id = DB_ID(N'AdventureWorks2012');
SET @object_id = OBJECT_ID(N'AdventureWorks2012.Person.Person');
SELECT index_id, index_type_desc, alloc_unit_type_desc,
       index_level, index_depth,
       record_count, forwarded_record_count,
       page_count, compressed_page_count,
       avg_page_space_used_in_percent, avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats
(@db_id, @object_id, NULL, NULL, 'DETAILED');
```

## 移动行溢出数据

可变长度数据的最大限制为 8,060 字节。如果超过此限制，则必须将一些数据移出行。数据引擎会识别宽度最大的列，将该列移动到 ROW_OVERFLOW_DATA 分配单元中，然后在数据移出的原始页上放置一个 24 字节的指针。这是一个动态过程，数据在更新时可以移出行并移回行。

## 创建和修改索引

在 SQL Server Management Studio (SSMS) 中，可以使用以下过程创建或修改索引：

- 1. 打开对象资源管理器窗格。
- 2. 展开数据库节点。
- 3. 选择数据库。
- 4. 选择表。
- 5. 展开并右键单击索引文件夹以打开新建索引菜单（参见图 10-4），然后选择要创建的索引类型。

![](img/59f8a99a90772f125fba7c8bc5614a94_456_0.png)

图 10-4 索引菜单（对象资源管理器）

索引向导将打开。菜单选项取决于所选对象和现有要求的可用内容；例如，在存在主 XML 索引之前，辅助 XML 索引不可用。

或者，通过右键单击所需表并选择设计，表设计器将显示用于创建和修改索引的菜单选项，如图 10-5 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_456_1.png)

图 10-5 表设计器菜单

还可以通过编写 T-SQL 语句来创建和修改索引。T-SQL 提供了一组更丰富的选项，其中一些选项无法通过 GUI 版本指定。以下 T-SQL 示例中的多个示例提供了 CREATE INDEX 语句的一般语法：

### T-SQL

```
T-SQL

USE AdventureWorks2012
GO
CREATE NONCLUSTERED INDEX IX_SalesPerson_SalesQuota_SalesYTD
    ON Sales.SalesPerson (SalesQuota, SalesYTD);
GO
CREATE CLUSTERED INDEX IX_PartTab2Col1
    ON PartitionTable1 (Col1)
    WITH (DATA_COMPRESSION = PAGE ON PARTITIONS(1),
    DATA_COMPRESSION = ROW ON PARTITIONS (2 TO 4));
GO
```

**注意 仅语法示例**

AdventureWorks2012 数据库不包含任何分区表。此创建分区索引的示例仅用于语法目的。它在 AdventureWorks2012 数据库的上下文中无法正确执行。

**更多信息 CREATE INDEX 语句**

可以在 http://msdn.microsoft.com/en-us/library/ms188783.aspx 上了解有关创建索引完整语法的更多信息。

## 选择填充因子

创建索引时，CREATE 语句的可选子句之一是 FILLFACTOR。它决定叶数据页上将留出多少空闲空间。默认情况下，SQL Server 会完全填充索引的叶页。（这对应于默认 FILLFACTOR 为 0。）

在考虑非默认填充因子时，数据库管理员必须了解给定表的数据访问模式。例如，如果聚集索引键是 IDENTITY 列（即始终递增），则使用非默认填充因子会在索引的叶级页上留出未使用的空间，因为新条目始终写入最后一页。但是，如果聚集索引键是随机值，则选择非默认填充因子可能有助于限制页分割（这会影响性能）。新行插入的频率进一步加剧了这一情况。当您选择了非默认填充因子且 INSERT 频率较低时，部分填充页（需要更多磁盘 I/O）的开销可能比不频繁的页分割产生更不利的影响。

要使用指定的填充因子重新生成索引，请使用带有参数 FILLFACTOR = <Value> 的 ALTER INDEX REBUILD 语句，如以下示例所示：

### T-SQL

```
T-SQL
USE [AdventureWorks2012]
GO

ALTER INDEX ALL ON [Production].[Product] REBUILD
WITH (FILLFACTOR = 80);
GO
```

## 确定碎片化

碎片化被定义为基于键值的逻辑顺序与数据文件中的物理顺序不匹配的索引页。首次创建索引时，它没有碎片化。随着时间的推移，随着数据的修改，索引可能会变得碎片化。

确定哪些索引存在碎片化相对容易。此信息在 sys.dm_db_index_physical_stats DMV 中可用，该 DMV 跟踪索引的当前碎片化级别。然后，您可以采取适当措施，通过重新组织或重新生成符合组织碎片化标准的索引来减少碎片化。

以下脚本提供数据库中存在的碎片化级别的详细信息。维护操作的决策通常基于结果。图 10-6 显示了带有碎片化级别的典型结果页。

### T-SQL

```
USE [AdventureWorks2012]
GO
SELECT SCHEMA_NAME(sso.schema_id) AS [SchemaName],
 OBJECT_NAME(ix.OBJECT_ID) AS [TableName],
 ix.name AS [IndexName],
 ixstats.index_type_desc AS [Index_Type_Desc],
 CAST(ixstats.avg_fragmentation_in_percent AS decimal(5,2)) AS [Frag_Pct],
 ixstats.fragment_count,
 ixstats.page_count,
 ixstats.fill_factor
FROM sys.dm_db_index_physical_stats (DB_ID(), NULL, NULL, NULL, 'DETAILED') ixstats
INNER JOIN sys.indexes ix ON ix.OBJECT_ID = ixstats.OBJECT_ID AND ix.index_id = ixstats.index_id
INNER JOIN sys.objects so ON so.object_id = ixstats.object_id
WHERE ixstats.avg_fragmentation_in_percent > 20
ORDER BY ixstats.avg_fragmentation_in_percent DESC
```

| 架构名 | 表名 | 索引名 | 索引类型描述 | 碎片百分比 |
| :--- | :--- | :--- | :--- | :--- |
| Production | TransactionHistory | PK_TransactionHistory_TransactionID | 聚集索引 | 99.70 |
| Production | TransactionHistoryArchive | PK_TransactionHistoryArchive_TransactionID | 聚集索引 | 99.70 |
| Sales | SalesOrderDetail | PK_SalesOrderDetail_SalesOrderID_SalesOrderDetailID | 聚集索引 | 87.11 |
| Sales | SalesOrderHeader | PK_SalesOrderHeader_SalesOrderID | 聚集索引 | 76.01 |
| Production | Product | PK_Product_ProductID | 非聚集索引 | 70.00 |
| Production | ProductCostHistory | PK_ProductCostHistory_ProductID_StartDate | 聚集索引 | 68.42 |
| Production | ProductInventory | PK_ProductInventory_ProductID_Shelf_Bin | 聚集索引 | 66.07 |
| Production | ProductListPriceHistory | PK_ProductListPriceHistory_ProductID_StartDate | 聚集索引 | 66.07 |
| Production | TransactionHistory | IX_TransactionHistory_ReferenceOrderID_ReferenceOrderLineID | 非聚集索引 | 66.07 |
| Sales | SalesOrderHeader | AK_SalesOrderHeader_SalesOrderNumber | 非聚集索引 | 66.07 |
| Production | TransactionHistoryArchive | IX_TransactionHistoryArchive_ReferenceOrderID_ReferenceOrderLineID | 非聚集索引 | 66.07 |
| Purchasing | ProductVendor | PK_ProductVendor_ProductID_BusinessEntityID | 聚集索引 | 66.07 |
| HumanResources | Employee | AK_Employee_LoginID | 非聚集索引 | 66.07 |
| Production | ProductReview | PK_ProductReview_ProductReviewID | 非聚集索引 | 66.07 |
| Person | BusinessEntityContact | PK_BusinessEntityContact_BusinessEntityID_ContactType_PersonID | 非聚集索引 | 66.07 |
| Production | ProductPhoto | PK_ProductPhoto_ProductPhotoID | 非聚集索引 | 66.07 |
| Production | ProductReview | IX_ProductReview_ProductID_Name | 非聚集索引 | 66.07 |
| Person | Person | PK_Person_BusinessEntityID | 聚集索引 | 57.14 |
| Person | Person | IX_Person_LastName_FirstName_MiddleName | 非聚集索引 | 57.14 |

### 图 10-6 碎片化级别

一些行业指南表明，当碎片化级别超过 30% 时应重新生成索引。对于 10% 到 30% 之间的级别，指南建议运行较不密集的重新组织过程。对于低于 10% 的级别，您可以忽略。





索引直到超过 10% 的碎片级别。这类建议是通用的，应纯粹视其所是：准则。为您的环境和数据使用模式建立合适的阈值。

页数较少的小型索引可能会因页数较少而轻易返回高碎片值。这些索引通常足够小，不会受到可能存在的碎片的不利影响，在索引维护例程中通常可以忽略，直到它们变大。

## 删除索引碎片

通过执行重建或重新组织操作可以减少索引碎片。这些操作均为 ALTER INDEX 语句的选项。在决定使用 REBUILD 还是 REORGANIZE 时，请考虑以下因素：

- **碎片级别**
  - 使用前一节“确定碎片”中显示的 T-SQL 脚本，确定对象中的碎片级别。参考 sys.dm_db_index_physical_stats DMV 输出中的 avg_fragmentation_in_percent 列。
  - REORGANIZE 适用于处理轻度到中度的碎片级别；这些级别通常低于 20% 到 30%。但是，此阈值必须基于您的数据访问模式，并且只有在确定碎片正在降低性能后才应执行此操作。在某些情况下，不对索引进行碎片整理是合适的。REORGANIZE 不会更新对象的统计信息直方图。此操作可中断，如果中断，可以重新启动该过程。
  - 当存在较重的碎片级别，或您已确定乱序区区段正在限制预读操作时，更有可能使用 REBUILD。重建索引时，会计算采样统计信息。REBUILD 是完全事务性操作，如果取消 REBUILD，则必须回滚事务。

- **联机 | 脱机**
  - REORGANIZE 始终是联机的，不会持有任何阻塞锁。
  - REBUILD 通常需要长期锁。这可能会影响并发级别并在过程中造成阻塞，除非作为联机重建执行。下一课将详细讨论并发。

- **可用空间**
  - REORGANIZE 要求数据库中有 8 KB 的可用空间。
  - REBUILD 会构建索引的第二个副本，因此需要空间来保存此副本。这可能导致数据库文件增长。如果是联机重建，则此要求适用于 tempdb。

- CPU 使用率
  - REORGANIZE 仅为单线程。
  - REBUILD 可以使用并行操作。

安装 SQL Server Enterprise 版时，可以执行联机索引重建操作。如果数据库始终由客户端使用，并且需要重建索引，这很有用。在 SQL Server 2012 之前，如果索引包含 image、text、ntext、varchar(max)、nvarchar(max) 和 varbinary(max) 等大型对象二进制 (LOB) 数据类型，则不允许执行联机索引操作。在 SQL Server 2012 中，禁止用于联机索引重建操作的仅有两种数据类型是 XML 和空间数据类型。

> **注意** 并行索引重建选项
> 并行索引重建操作仅适用于 SQL Server Enterprise、Developer 和 Evaluation 版。

## 更新统计信息

如果您决定不让 SQL Server 自动为您更新统计信息，或者对特定表或索引有特殊要求，可以手动更新统计信息。可以使用维护计划或执行 T-SQL 脚本来安排这些统计信息更新操作。

要添加维护计划，请完成以下步骤：

1. 在 SSMS 中，展开“实例”节点，然后展开“维护”节点。
2. 右键单击“维护计划”文件夹，选择“新建维护计划”或（如果希望在过程中获得指导）“维护计划向导”。
3. 选择“新建维护计划”，然后选择“更新统计信息任务”，如图 10-7 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_460_0.png)

图 10-7 更新统计信息

4. 选择“数据库”、“对象”，并选择以下某个“更新”选项，如图 10-8 所示：

- 所有现有统计信息
- 仅列统计信息
- 仅索引统计信息

![](img/59f8a99a90772f125fba7c8bc5614a94_461_0.png)

图 10-8 维护计划统计信息任务对话框

5. 选择“扫描类型”选项：完全扫描或按采样。如果选择“按采样”，请输入百分比数量或行数。

> **注意 查看 T-SQL**
> 单击“查看 T-SQL”按钮（请参见图 10-8）以快速生成 T-SQL 命令。可以编辑这些命令以满足特定要求。

也可以使用相关 T-SQL 命令运行这些操作，如以下示例所示。T-SQL 允许更精细地控制操作以满足特定要求。

## T-SQL

```
T-SQL
/* Examples of the different options to run UPDATE STATISTICS with */
UPDATE STATISTICS schemaname.tablename WITH FULLSCAN
UPDATE STATISTICS schemaname.tablename WITH FULLSCAN, INDEX
UPDATE STATISTICS schemaname.tablename WITH FULLSCAN, COLUMNS
UPDATE STATISTICS schemaname.tablename WITH SAMPLE 10000 ROWS
UPDATE STATISTICS schemaname.tablename WITH SAMPLE 80 PERCENT
```

## 跟踪缺失的索引

每次查询优化器编译 T-SQL 语句时，SQL Server 2012 都会跟踪优化器本可以用来更高效地满足查询（如果存在）的 500 个最新索引。此智能信息位于三个 DMV 和一个动态管理函数 (DMF) 中。由于 DMV 的性质（即，它们是内存结构且未持久化到磁盘），它们仅在上次重启 SQL Server 服务时准确。

- **sys.dm_db_missing_index_columns** DMF (index_handle) 列出将构成缺失索引的列，可用于生成 CREATE INDEX 语句。
- **sys.dm_db_missing_index_details** 列出用于等效、不等效和包含列的列的详细信息。
- **sys.dm_db_missing_index_groups** sys.dm_db_missing_index_details 和 sys.dm_db_missing_group_stats 表的中间联接表（多对多关系）。
- **sys.dm_db_missing_index_group_stats** 提供一组缺失索引的指标。

以下示例生成缺失索引列表，这些索引可能对自上次重启 SQL Server 服务以来提交给查询优化器的 T-SQL 批处理有所帮助：

```
T-SQL
SELECT
    user_seeks
    * avg_total_user_cost
    * (avg_user_impact * 0.01) AS [Index_Useful]
, last_user_seek
, id.equality_columns AS [Statement]
, id.inequality_columns
, id.included_columns
, igs.unique_compiles
, igs.user_seeks
, igs.avg_total_user_cost
, igs.avg_user_impact
FROM
    sys.dm_db_missing_index_group_stats AS igs
INNER JOIN
    sys.dm_db_missing_index_groups AS ig
ON igs.group_handle = ig.index_group_handle
INNER JOIN
    sys.dm_db_missing_index_details AS id
ON ig.index_handle = id.index_handle
ORDER BY [Index_Useful] DESC;
```

## 审查未使用的索引

表上的索引仅在用于加快数据访问时才有益。定义在表上的索引可能永远不会用于满足数据请求。每次插入、更新或删除数据时，都必须维护该表的所有索引以反映这些更改。查询优化器不会选择的过多索引可能导致性能问题，这些问题将在插入、更新和删除操作期间显现。定期审查索引以查找未使用的索引可以提高性能。

> **注意 删除与禁用索引**

根据此技术盲目删除索引时要小心。因为 DMV 仅存储自上次重启 SQL Server 服务以来的信息，使用这些 DMV 可能会得到假阳性。与其删除索引，不如考虑禁用它们。禁用索引时，其定义仍包含在系统表中，但索引本身不再维护。这样，如果您后来确定需要该索引，可以通过简单地重建该索引来轻松重新引入禁用的索引。

可以查询特定于索引的 DMV 以查找当前未使用或与其开销相比使用率很低的索引。

以下脚本提供索引上发生的操作数量摘要，指示索引与索引开销相比的有用程度：

```
T-SQL
SELECT
    OBJECT_SCHEMA_NAME(i.OBJECT_ID) AS [SchemaName],
    OBJECT_NAME(i.OBJECT_ID) AS [ObjectName],
    i.name AS [IndexName],
    i.type_desc AS [IndexType],
    ius.user_updates AS [UserUpdates],
    ius.last_user_update AS [LastUserUpdate]
FROM sys.indexes i
INNER JOIN sys.dm_db_index_usage_stats ius
    ON ius.OBJECT_ID = i.OBJECT_ID AND ius.index_id = i.index_id
WHERE OBJECTPROPERTY(i.OBJECT_ID, 'IsUserTable') = 1 -- User Indexes
    AND NOT (user_seeks > 0 OR user_scans > 0 OR user_lookups > 0)
    AND i.is_primary_key = 0
    AND i.is_unique = 0
ORDER BY ius.user_updates DESC, SchemaName, ObjectName, IndexName
```

## 快速检查

- 如果索引包含 text 或 ntext 数据类型的列，可以执行联机索引重建吗？

## 快速检查答案

- 是的。在 SQL Server 2012 中，仅 XML 和空间数据类型被排除在联机索引重建操作之外。





在此练习中，你将创建非聚集索引，这些索引有助于提高查询性能。

## 练习 1 创建筛选的非聚集索引

在此练习中，执行以下代码，在 AdventureWorks2012 数据库中创建带有包含列的新筛选非聚集索引，以创建覆盖索引。

```
T-SQL
USE [AdventureWorks2012]
GO
SET ANSI_PADDING ON
GO
CREATE NONCLUSTERED INDEX [NC_Person_Address_City_spi_pc]
ON [Person].[Address] ([City] ASC)
INCLUDE ([StateProvinceID], [PostalCode])
WHERE [City] = 'Seattle'
ON [PRIMARY]
GO
```

## 练习 2 检查索引碎片

在此练习中，执行以下 T-SQL 代码，检查报告的碎片情况，并对显示 100% 碎片的索引进行碎片整理。

```
T-SQL
USE [AdventureWorks2012]
GO
SELECT SCHEMA_NAME(so.schema_id) AS [SchemaName],
OBJECT_NAME(ix.OBJECT_ID) AS [TableName],
ix.name AS [IndexName],
idxstats.index_type_desc AS [Index_Type_Desc],
CAST(idxstats.avg_fragmentation_in_percent AS decimal(5,2)) AS [Frag_Pct],
idxstats.fragment_count,
idxstats.page_count,
idxstats.forwarded_record_count
FROM sys.dm_db_index_physical_stats (DB_ID(), NULL, NULL, NULL, 'DETAILED') idxstats
INNER JOIN sys.indexes ix ON idxstats.OBJECT_ID = ix.OBJECT_ID AND idxstats.index_id = ix.index_id
INNER JOIN sys.objects so ON so.object_id = ix.object_id
WHERE idxstats.avg_fragmentation_in_percent > 20
ORDER BY idxstats.avg_fragmentation_in_percent DESC
```

## 练习 3 更新统计信息

在此练习中，更新 Person.Address 表的统计信息并对所有行进行采样。

## 课程总结

- 大多数 SQL Server 索引都是平衡树（B-Tree）结构，主 XML 索引和列存储索引除外。
- 聚集索引按聚集键的逻辑顺序组织表中的数据。
- 覆盖索引可以通过包含满足查询所需的所有数据来提高性能，而无需进行额外的数据访问。虽然聚集索引始终是覆盖索引，但它们通常不是最高效的。
- 查询优化器需要索引和统计信息来创建最佳执行计划。
- SQL Server 会自动为你维护统计信息；但是，有时手动创建或更新的统计信息可能有益。
- 虽然索引可以提高 SELECT 性能，但维护过多索引会导致 INSERT、UPDATE 和 DELETE 语句的性能下降。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

1. 哪种索引类型按键的逻辑顺序组织表中的数据？
   A. XML 索引
   B. 空间索引
   C. 聚集索引
   D. 非聚集索引

2. 非聚集索引的限制是什么？
   A. 一个索引键和 900 字节
   B. 249 个索引键和 8,060 字节
   C. 16 个索引键和 900 字节
   D. 键列数量没有最大值和 900 字节

3. 在什么情况下应该考虑向表中添加筛选索引？（选择两项）
   A. 当你想要支持稀疏列时
   B. 当列中包含许多重复值时
   C. 当你经常根据列中的值查询一小部分行时
   D. 当你想要支持 XML 查询时

4. 应检查哪个 DMV 来确定是否存在索引碎片？
   A. sys.dm_db_index_physical_stats
   B. sys.dm_db_index_operational_stats
   C. sys.dm_db_missing_index_details
   D. sys.dm_db_index_usage_stats

5. 当你检查查询执行计划时，发现对于某个给定运算符，实际行数和估计行数差异很大。你应该怎么做？
   A. 执行 sp_updatestats 系统存储过程，并将 @resample 参数的值指定为 20。
   B. 在相关表上执行 UPDATE STATISTICS 命令，并指定 WITH SAMPLE 20 PERCENT 选项。
   C. 在相关表上执行 UPDATE STATISTICS 命令，并指定 WITH FULLSCAN 选项。
   D. 在相关表上执行 UPDATE STATISTICS 命令，并指定 WITH NORECOMPUTE 选项。

### 第 2 课：识别并解决并发问题

作为数据库管理员，你的任务之一是确保数据库可供所需数量的并发用户访问。许多因素都可能影响数据库应用程序的并发性。在本课中，你将检查这些因素，并学习如何在数据库中提供更高级别的并发性。

完成本课后，你将能够：
- 了解事务和事务范围。
- 了解 SQL Server 如何管理锁。
- 了解事务隔离级别。
- 诊断死锁和阻塞资源。
- 确定等待的原因并执行其他活动监视。
预计课程时间：90 分钟

### 定义事务和事务范围

事务是一种对数据源的一系列更新进行分组或批处理的方式，以便要么所有更新都成功并一次性提交，要么（如果其中任何一个失败）都不提交并回滚整个事务。为保持批处理更新中涉及的数据的一致性，SQL Server 会对正在更新的行保持锁。这些锁被保持的时间长度称为事务范围。提高数据库应用程序并发性的一种方法是确保事务范围尽可能短，从而让 SQL Server 释放其持有的锁，并允许其他用户访问你正在修改的行。事务是确保数据库原子性、一致性、隔离性和持久性（ACID）属性的一种方式。

**更多信息** 原子性、一致性、隔离性、持久性（ACID）
你可以在 http://msdn.microsoft.com/en-us/library/ms378149(v=sql.110).aspx 上了解有关原子性、一致性、隔离性和持久性（ACID）的更多信息。

### 了解 SQL Server 锁管理

SQL Server 使用动态、协作的锁定机制来保护数据库中数据的一致性。SQL Server 可以锁定的许多对象列于表 10-2 中。

### 表 10-2 SQL Server 可以锁定的对象

| 锁 | 正在锁定的内容 |
| :--- | :--- |
| RID | 堆中的行标识符 |
| KEY | 索引中的键或键范围 |
| PAGE | 完整的 8-KB 页 |
| EXTENT | 由八页组成的区 |
| HoBT | 堆或 B-Tree。可以是整个索引，或者如果是堆，则是所有数据页 |
| TABLE | 整个表，包括所有数据和索引 |
| FILE | 数据库文件 |
| APPLICATION | 通过 sp_getapplock 由应用程序定义 |
| METADATA | 任何系统元数据 |
| ALLOCATION UNIT | 用于数据存储的内部单元 |
| DATABASE | 整个数据库，通常只是共享锁 |

SQL Server 会锁定完成其目标所需的最少资源；这称为多粒度锁定。由于这种方案，SQL Server 不仅必须获取其所需的锁（例如对某个页中某一行的锁），还必须向更高级别宣布其意图。一个示例应该能使这一点变得清晰。两个事务 T1 和 T2 各自正在尝试修改不同的行。要修改一行，SQL Server 必须对其打算修改的行获取独占锁。（锁模式将在本课后面讨论。）如果 SQL Server 仅为 T1 在 R1 上获取独占锁，然后 T2 请求对 R2 的锁，SQL Server 将不得不检查树结构以确定该锁是否可以被锁定。这将非常昂贵，因此 SQL Server 通过在行上放置意图锁并向上导航到树根，在树的更高级别宣布其意图。如图 10-9 所示，通过检查意图锁，SQL Server 可以快速确定表上存在意图独占锁，但 T1 的行位于树的另一部分，因此 SQL Server 现在可以获取 T2 所需的锁。





![](img/59f8a99a90772f125fba7c8bc5614a94_469_0.png)

### 图 10-9 意向锁

- 排他锁 (X)
- 意向排他锁 (IX)

## 锁模式

为了在加锁时提高效率，SQL Server 支持不同的锁模式。锁模式列于表 10-3 中。

### 表 10-3 锁模式

| 锁模式 | 描述 |
| :--- | :--- |
| 共享 (S) | 用于不更改或更新数据的读取操作，例如 SELECT 语句。 |
| 更新 (U) | 用于可能被更新的资源。 |
| 排他 (X) | 用于数据修改操作，例如 INSERT、UPDATE 或 DELETE。确保同一时间不能对同一资源进行多个更新。 |
| 意向 | 用于建立锁层次结构。意向锁的类型包括意向共享 (IS)、意向排他 (IX) 和带意向排他的共享 (SIX)。 |
| 架构 | 用于执行依赖于表架构的操作时。架构锁的类型包括架构修改 (Sch-M) 和架构稳定性 (Sch-S)。 |
| 批量更新 (BU) | 用于向表中批量复制数据且指定了 TABLOCK 提示时。 |
| 键范围 | 在使用可串行化事务隔离级别时，保护查询读取的行范围。确保其他事务无法插入如果重新运行查询将符合可串行化事务查询条件的行。 |

意向锁可以被视为其他锁模式的修饰符，因此读取行时会在行上放置共享锁 (S)，而在导航到 B 树根节点的路径上会放置意向共享锁 (IS)。

## 解释锁兼容性

虽然某些锁类型会阻止其他事务在同一资源上获取锁，但许多锁彼此兼容。表 10-4 显示了简化的锁兼容性图表。阅读此图表可能会令人困惑，因此示例将有所帮助。事务 T1 当前在某行上持有更新锁 (U)。事务 T2 在该行上获取共享锁。通过检查矩阵，您可以看到 T2 将获准共享锁。根据前面关于排他锁的讨论，您可能会好奇，为什么当前已授予的 IX 锁与另一个 IX 锁的请求兼容。这是因为意向锁从不在实际资源级别（例如行）上持有；它们至少在树中高一级。

| 请求模式 | IS | S | U | IX | SIX | X |
|---|---|---|---|---|---|---|
| 意向共享 (IS) | 是 | 是 | 是 | 是 | 是 | 否 |
| 共享 (S) | 是 | 是 | 是 | 否 | 否 | 否 |
| 更新 (U) | 是 | 是 | 否 | 否 | 否 | 否 |
| 意向排他 (IX) | 是 | 否 | 否 | 是 | 否 | 否 |
| 带意向排他的共享 (SIX) | 是 | 否 | 否 | 否 | 否 | 否 |
| 排他 (X) | 否 | 否 | 否 | 否 | 否 | 否 |

> **有关锁兼容性矩阵的详细信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms186396(v=sql.110).aspx 上了解有关锁兼容性矩阵的更多信息。

## 了解动态锁管理

SQL Server 使用动态锁管理来提高数据库的并发性。例如，如果事务修改表中的一行，SQL Server 将在修改期间持有行锁。但是，在需要大量行锁的大表中，SQL Server 将改为获取页锁或表锁。这取决于对表获取锁的所有事务。如果查询优化器决定将影响大量行，则可以在事务开始时获取更高级别的锁。

但是，SQL Server 还可以在执行期间动态升级锁类型。如果 100 个用户查询获取的行锁总数超过阈值，SQL Server 将获取表锁，然后释放所有读取锁。这简化了锁管理，但会导致并发性降低。

> **注意 调整提示**
> 
> Microsoft 最佳实践规定，所有表都应创建聚集索引，因为针对堆的查询通常会导致表锁（因为必须扫描所有叶页以查找与查询谓词匹配的结果）并降低并发性。

## 了解事务隔离级别

美国国家标准学会 (ANSI) 规定了四种事务隔离级别，每种级别都有非常具体的特征。隔离级别的特征如下：

- **脏读** 当允许事务读取由另一个尚未提交的运行事务修改的行中的数据时，就会发生脏读。

- **不可重复读** 在事务过程中，如果同一行被读取两次且两次读取的值不同，则发生不可重复读。

- **幻影读** 在事务过程中，如果执行两个相同的查询，且第二个查询返回的行集与第一个查询不同，则发生幻影读。

表 10-5 列出了这些特征与各隔离级别的对应关系。

### 表 10-5 隔离级别和并发副作用

| 隔离级别 | 脏读 | 不可重复读 | 幻影读 |
| :--- | :--- | :--- | :--- |
| 可串行化 | 否 | 否 | 否 |
| 可重复读 | 否 | 否 | 是 |
| 已提交读 (默认) | 否 | 是 | 是 |
| 未提交读 | 是 | 是 | 是 |

> **有关隔离级别的详细信息**
> 
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189122(sql.110).aspx 上了解有关 SQL 隔离级别的更多信息。

> **考试提示**
> 
> 已提交读隔离级别是 SQL Server 中的默认隔离级别。

除了 ANSI 标准隔离级别之外，SQL Server 还提供了一种非标准隔离级别，该级别可以提高并发性，并与可串行化隔离级别具有相同的特征。该隔离级别规定，事务中任何语句读取的数据都将是事务开始时存在的数据的事务一致版本。

事务只能识别在事务开始之前提交的数据修改。当前事务开始后由其他事务所做的数据修改对当前事务中运行的语句不可见。其效果是，事务中的语句会获取事务开始时存在的已提交数据的快照。

要使用此隔离级别，必须更改数据库选项，因为该隔离级别会在 tempdb 中引入其他资源。此外，在事务开始时，必须在 T-SQL 代码中指定快照隔离级别。SQL Server 使用此功能需要这两个步骤。

## T-SQL

```
USE [AdventureWorks2012]
GO
ALTER DATABASE AdventureWorks2012 SET ALLOW_SNAPSHOT_ISOLATION ON
GO
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
GO
BEGIN TRANSACTION;
GO
SELECT *
FROM HumanResources.EmployeePayHistory;
GO
SELECT *
FROM HumanResources.Department;
GO
COMMIT TRANSACTION;
GO
```

**注意 快照隔离级别数据库选项**

如果尝试将事务隔离级别设置为快照，但未为此事务隔离级别启用数据库选项，则会收到以下错误消息：

Msg 3952, 级别 16, 状态 1, 第 1 行

快照隔离事务在访问数据库 ‘AdventureWorks2012’ 时失败，因为此数据库不允许使用快照隔离。使用 ALTER DATABASE 允许快照隔离。

可以使用 DBCC USEROPTIONS 来确定当前连接的隔离级别：

```
T-SQL
USE [AdventureWorks2012] ;
GO
DBCC USEROPTIONS ;
GO
```

## 选择已提交读快照隔离数据库选项

已提交读快照隔离 (RCSI) 数据库选项与快照隔离级别类似，因为它使读取者能够在不被写入者获取的锁阻塞的情况下读取数据。但是，与快照隔离级别不同，它不要求用户通过声明特殊隔离级别来显式请求它。只要事务处于已提交读隔离级别（即默认事务隔离级别），就会自动应用它。

## 基于事务隔离级别的锁持续时间

三个因素影响锁的持续时间。第一个因素是锁所有者，可以是事务级别；第二个是服务器端游标；第三个是会话。基于隔离级别的每种锁类型的持续时间如表 10-6 所示。

### 表 10-6 基于事务隔离级别的锁持续时间

| 模式 | 已提交读 | 可重复读 | 快照 | 可串行化 |
|---|---|---|---|---|
| 共享 | 保留直到数据读取并处理完毕 | 保留直到事务结束 | 不适用 | 保留直到事务结束 |
| 更新 | 保留直到数据读取并处理完毕，除非升级为排他锁 | 保留直到数据读取并处理完毕，除非升级为排他锁 | 保留直到数据读取并处理完毕，除非升级为排他锁 | 保留直到事务结束，除非升级为排他锁 |
| 排他 | 保留直到事务结束 | 保留直到事务结束 | 保留直到事务结束 | 保留直到事务结束 |

## 监视锁

您现在将查看提供当前生效的锁和事务信息的动态管理视图。sys.dm_tran_locks DMV 可以显示当前由打开的事务持有的锁的视图。sys.dm_tran_database_transactions DMV 显示数据库级别的打开事务，而 sys.dm_tran_session_transactions 可用于获取关联会话和事务的相关信息。





## 识别阻塞

当一个事务正在持有资源上的锁时，其他等待该资源的事务必须排队，直到第一个事务释放其锁。如果锁被长时间持有，你会看到所谓的 *阻塞链*。能够确定阻塞正在发生并识别阻塞链头部的事务是一项重要技能。你可以检查 sys.dm_tran_locks DMV 的 request_status 列是否为 Wait 值。或者，如果 sys.dm_waiting_tasks 或 sys.dm_exec_requests 的 blocking_session_id 列的值大于零，这表示存在阻塞，并指示哪个会话正在阻塞。

除了由锁引起的阻塞之外，编译或重新编译查询执行计划也可能导致阻塞。你可以通过检查 sys.dm_exec_requests DMV 的 wait_resource 列是否为 COMPILE 值，或通过检查 sys.dm_tran_locks DMV 的 resource_subtype 列是否为 COMPILE 值来识别此类阻塞。如果你正在运行 SQL Server 跟踪，你会看到 SP:Recompile 事件。

## 避免阻塞

请注意，设计模式可能导致阻塞。有助于避免阻塞的技术包括：

- 尽可能缩短事务范围，并在同一批处理中。
- 不允许在事务期间进行用户交互。不要向用户显示数据并等待用户执行操作后再完成事务；用户可能刚去吃午饭了！
- 采用适当的索引，以帮助限制获取的锁并减少阻塞的可能性。
- 仅出于充分理由才将事务隔离级别提升到默认级别之上。
- 检查 T-SQL 代码，看开发人员是否添加了锁定提示、索引提示或联接提示。

## 使用 AlwaysOn 副本提高并发性

在许多情况下，用于支持报表的查询可能会降低在线事务处理 (OLTP) 系统的并发性。报表通常需要读取大量数据并对结果执行聚合操作。当这种情况发生在 OLTP 系统中时，尝试插入、更新或删除数据的用户通常会被阻塞，等待报表进程完成。在 SQL Server 2012 中，现在可以将此报表负载卸载到只读副本。这是通过在报表应用程序的连接字符串中添加新子句来实现的，指示 ApplicationIntent=ReadOnly。AlwaysOn 可用性组副本在第 8 章“群集和 AlwaysOn”中有详细讨论。

### 详细信息 可读辅助副本
你可以在 http://msdn.microsoft.com/en-us/library/ff878253.aspx 上了解有关可读辅助副本的更多信息。

### 详细信息 在可用性副本上配置只读访问
你可以在 http://msdn.microsoft.com/en-us/library/hh213002.aspx 上了解有关只读路由的更多信息。

## 检测和纠正死锁

当两个或多个任务相互永久阻塞时，就会发生死锁，因为每个任务都持有其他任务正在尝试锁定的资源上的锁。每个用户会话可能有一个或多个任务代表它运行，每个任务可能获取或等待获取各种资源。以下类型的资源可能导致可能产生死锁的阻塞：

- 锁
- 工作线程
- 内存
- 并行查询执行相关资源
- 多个活动结果集 (MARS) 资源

最常见的死锁类型是转换、写入器-写入器、读取器-写入器和级联。转换死锁发生在两个连接都在资源上拥有共享锁（兼容）并且都尝试将其锁转换为独占锁时。写入器-写入器死锁是由资源顺序引起的，因此确保所有代码以相同的顺序访问资源将消除该特定类型的死锁。读取器-写入器死锁最为常见。这些死锁发生在两个连接在不同资源上持有独占锁，并且每个连接都尝试请求另一个连接资源上的共享锁时。

较难处理的死锁类型之一是级联死锁。这些死锁发生在涉及两个以上连接时。即使 SQL Server 选择了死锁受害者，另一个死锁仍然存在。SQL Server 会尝试选择死锁受害者，直到链中的所有死锁都得到解决。

SQL Server 有一个专门用于查找死锁的线程。默认情况下，此线程每五秒执行一次。如果 SQL Server 遇到死锁，死锁监视器线程会更频繁地执行，在死锁严重的系统中，它可能每 100 毫秒执行一次。当不再检测到死锁时，将使用默认的五秒间隔。

死锁会引发 1205 错误。当遇到死锁时，死锁监视器会选择一个进程终止并回滚。所选进程称为 _死锁受害者_。死锁受害者通常是生成的事务日志记录最少的进程。你可以通过在涉及的连接上设置 DEADLOCK_PRIORITY 来覆盖此默认行为。

## 捕获死锁信息

当你收到死锁正在发生的通知（无论是来自应用程序用户还是应用程序开发人员）时，可以采取多种步骤来捕获诊断信息，以帮助排查死锁状况。你可以启用两个跟踪标志。

- 跟踪标志 1204 存在是为了向后兼容性，并以文本格式将死锁信息写入 SQL Server 活动日志。
- 跟踪标志 1222 是信息捕获的较新版本；它是基于 XML 的输出，通常更易于阅读。

如果你需要关于正在发生的死锁的更详细信息，可以配置 SQL 跟踪来捕获 Lock:Deadlock Chain、Deadlock Graph 事件和 Lock:Deadlock 事件。在 SQL Server 2012 中，SQL 跟踪已标记为弃用；你现在可以使用称为扩展事件的功能来捕获死锁信息，这是一种更低开销的方法。始终运行的标准扩展事件会话之一是 system_health 会话。此会话具有 xml_deadlock_report 事件，你可以在 SSMS 的扩展事件查看器中查看该事件。要查看此会话信息：

1. 打开 SSMS，在对象资源管理器中展开管理节点。
2. 展开扩展事件节点和会话节点。
3. 右键单击 system_health 会话并选择属性以查看会话捕获的事件。此对话框的示例见图 10-10。

![](img/59f8a99a90772f125fba7c8bc5614a94_476_0.png)

图 10-10 默认 system_health 扩展事件中的 xml_deadlock_report

## 使用活动监视器

你的日常职责之一是监视 SQL Server 的运行状况。通过主动监视，你通常可以在问题导致数据库中断之前纠正它们。活动监视器（见图 10-11）是 SSMS 中用于执行此监视的工具。要显示活动监视器，请在对象资源管理器中选择实例，然后从工具栏中选择活动监视器，或右键单击实例并从上下文菜单中选择活动监视器。

> 注意 活动监视器所需权限
> 使用活动监视器需要 VIEW SERVER STATE 权限。

![](img/59f8a99a90772f125fba7c8bc5614a94_477_0.png)

图 10-11 活动监视器 – 资源等待类别

活动监视器有四个图形视图，用于实时显示以下关键指标：%处理器时间、等待任务、数据库 I/O 和每秒批处理请求数。

在图形视图下方有四个可展开的窗格：

- 进程 此窗格显示所有当前会话。选择服务器进程 ID (SPID)，右键单击“详细信息”以查看活动连接的上一个 T-SQL 命令批，如图 10-12 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_477_1.png)

图 10-12 上一个 T-SQL 命令批的详细信息





- **等待任务** 此图将等待资源分组为11个等待类别，其中包括等待统计信息。
- **数据文件 I/O** 此图列出文件及其活动级别（MB/秒 读取 | 写入）。
- **最近高开销查询** 展开此窗格将显示过去30秒内资源使用率高的查询。信息从sys.dm_exec_requests和sys.dm_exec_query_stats DMV收集。

## 诊断瓶颈

如果你有幸在单个SQL Server实例上只有一个数据库，确定瓶颈所在可能并不困难。然而，在当今的整合环境中，许多SQL Server服务器托管多个实例，每个实例又托管许多数据库。如果不使用故障排除方法论，诊断瓶颈的原因可能会很具挑战性。Microsoft建议使用等待和队列方法论来排查瓶颈。

> **更多信息 等待和队列故障排除方法论** 要下载完整白皮书，请参阅 http://technet.microsoft.com/library/Cc966413。

诊断瓶颈的第一步是确定是哪个资源导致了瓶颈。通过检查sys.dm_os_wait_stats DMV，你可以查看SQL Server中每种可能等待类型的累积等待时间。像许多其他DMV一样，此DMV仅报告自上次SQL Server服务重启以来的总计。

> **注意 检查当前等待统计信息** 如果你需要检查当前等待统计信息，而不是自上次SQL Server服务重启以来的累积总计，可以执行以下命令：
> `DBCC SQLPERF ('sys.dm_os_wait_stats', CLEAR);`

请注意，在检查系统上的等待类型时，可能有多个等待类型都反映同一资源上的瓶颈。例如，PAGEIOLATCH_SH、PAGEIOLATCH_UP、PAGEIOLATCH_EX和ASYNCH_IO_COMPLETION都是I/O子系统瓶颈的反映。

> **更多信息 常见等待类型** 有关最常见等待类型及其含义的列表，请参阅 http://msdn.microsoft.com/en-us/library/ms179984.aspx。

SQL Server中的任务是由SQL Server调度执行的工作单元。SQL Server中的任务只能处于以下三种状态之一：运行、可运行和挂起。

- **当任务正在运行时，** 它正在执行实际工作。
- 当任务处于可运行状态时，它拥有所需资源，并正在等待调度程序执行它。
- 处于*挂起*状态的任务正在等待资源，例如I/O、锁等。

你可以通过查看sys.dm_os_waiting_tasks DMV的输出来监视活动任务的状态。检查wait_duration_ms列的高值。wait_type列将告诉你该会话的等待类型是什么。以下T-SQL脚本列出每个等待的会话、等待类型、状态以及是否有另一个会话阻止此会话：

```T-SQL
SELECT wt.session_id, wt.wait_duration_ms, wait_type, blocking_session_id, status
FROM sys.dm_os_waiting_tasks AS wt
GO
JOIN sys.dm_exec_sessions AS s ON wt.session_id = s.session_id
GO
```

### 使用报表进行性能分析

SQL Server的性能分析是一个广泛的主题，远超本章范围；不过，这里可以介绍一种常见方法。这种方法是使用SSMS中的标准和自定义报表功能来收集数据库性能的报告信息。

### 使用标准报表

SQL Server 2012具有一组标准报表，可用于有效了解数据库服务器资源的使用模式。这些报表可以识别高成本查询、通过锁定和阻塞识别事务、记录数据库运行状况、列出已发生的架构和配置更改，并生成其他性能报表。请注意，这些报表使用本章中描述的许多DMV，并提供该信息的易于使用的图形表示。

图10-13显示了“报表”菜单，该菜单可快速访问23个标准报表和自定义报表链接。要访问此菜单，在对象资源管理器中，右键单击实例并选择“报表”。

![](img/59f8a99a90772f125fba7c8bc5614a94_480_0.png)

### 图10-13 “报表”菜单

## 使用自定义报表

自定义报表可以下载、安装，并从“自定义报表”菜单轻松访问。SQL Server 2012性能仪表板报表页面提供了一种快速简单的方法来查看数据库的当前和历史报表。它包含许多指向其他报表的链接以获取更多信息。

> 更多信息 | SQL Server 2012 性能仪表板报表
> 你可以从 Microsoft 下载中心下载性能仪表板自定义报表安装程序，网址为 http://www.microsoft.com/download/en/details.aspx?id=29063。

安装自定义报表后，在对象资源管理器中右键单击实例，选择“报表”，然后选择“自定义报表”即可访问它们。第一次执行此操作时，系统会提示你输入报表定义语言文件(.rdl)的位置。性能仪表板文件的默认位置是 C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Performance Dashboard。要创建此文件位置，请选择 performance_dashboard_main.rdl 文件。随后再次选择“报表”时，会出现名为 performance_dashboard_main 的新菜单项。选择它以显示报表。

请确保使用提升的权限运行安装程序。如果不这样做，并且运行自定义报表时提示未安装存储过程，请使用提升的权限执行 Install 目录中的 setup.sql 文件。

## 执行 KILL 进程

有时，尽管你进行了主动监控、性能调优和瓶颈分析，但仍会有会话无响应，或者是长阻塞链中的头部阻塞者。要将数据库恢复到功能状态，必须结束该会话的执行。你可以通过执行以下步骤来结束会话：

1. 打开“活动监视器”。
2. 找到要停止的会话所在的行，右键单击该行，并从上下文菜单中选择“终止进程”，如图10-14所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_481_0.png)

### 图10-14 活动监视器 - 终止进程

有时服务器响应不足以使用“活动监视器”终止进程。在这种情况下，可以使用以下三个 T-SQL KILL 命令之一来结束会话：

- KILL (session id | UOW) [WITH STATUSONLY]
- KILL STATS JOB
- KILL QUERY NOTIFICATION

如图10-14所示执行 KILL 用户进程需要 ALTER ANY CONNECTION 权限。KILL Stats Job 需要 VIEW SERVER STATE 权限。以下 T-SQL 代码演示了如何终止 SPID 为 57 的进程：

```T-SQL
/* KILL { session ID | UOW } [ WITH STATUSONLY ] */
KILL 57;
-- Determine the progress status of the KILL operation
KILL 57 WITH STATUSONLY;
-- This is the progress report.
spid 57: Transaction rollback in progress.
Estimated rollback completion: 70% Estimated time left: 20 seconds.
```

当 SQL Server 终止进程时，必须保持事务一致性，并可能需要回滚其事务。这可能是一个漫长的过程，因此向 KILL 语句添加 WITH STATUSONLY 子句会定期向控制台生成报告，指示还需要回滚多少工作。

### 注意 KILL 命令的限制

你不能使用 KILL 命令来终止自己的用户进程会话。

### 快速检查

- 快照隔离级别使用哪个功能？

### 快速检查答案

- 快照隔离级别在 tempdb 中使用行版本控制，以在写入发生时为读取提供一致的行。

## 检查动态管理视图

在此练习中，你将练习使用本课介绍的动态管理视图来定位瓶颈。

### 练习 1 查找资源等待

在此练习中，你将查询 sys.dm_os_wait_stats 并检查 wait_time_ms 列，以确定哪些等待类型是 SQL Server 实例上的瓶颈。

### 练习 2 查找阻塞链

在此练习中，你将检查 sys.dm_exec_requests 的 blocking_session_id 列和 sys.dm_os_waiting_tasks 的 status 列，以确定系统中是否存在阻塞。

### 课程总结

- 事务决定 SQL Server 将保持锁的时间；这会影响并发性。
- SQL Server 使用动态锁管理来改善并发性。
- Read Committed 是默认的事务隔离级别。
- Read Committed Snapshot Isolation 数据库选项可以限制读取器/写入器阻塞。
- SQL Server 提供许多工具来帮助识别和解决阻塞和死锁。





## 课程复习

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. What is the default transaction isolation level in SQL Server 2012?
  - A. Serializable
  - B. Read committed
  - C. Repeatable read
  - D. Snapshot

- 2. What is the dynamic management view that records the total time that tasks are waiting for resource types?
  - A. sys.dm_tran_session_transactions
  - B. sys.dm_tran_locks
  - C. sys.dm_os_waiting_tasks
  - D. sys.dm_os_wait_stats

- 3. You suspect that blocking is occurring. What can you examine to determine where the blocking is occurring?
  - A. Examine the blocking_session_id of sys.dm_os_waiting_tasks.
  - B. Examine the blocking_session_id of sys.dm_exec_requests.
  - C. Examine the Processes pane of Activity Monitor.
  - D. Examine the blocked_process column of the system_health Extended Event Session.

- 4. You have determined that blocking is occurring due to an index rebuild operation. The server process id is SPID 57. You need to remove the blocking and must be able to give an estimate of the time remaining until the blocking is resolved. Which command should you execute?
  - A. KILL 57 WITH STATUSONLY;
  - B. KILL 57;
  - C. ROLLBACK TRANSACTION
  - D. KILL 'D5499C66-E398-45CA-BF7B-CD9CD104B48FD'

## 案例场景

In the following case scenarios, apply what you have learned about indexes and concurrency. You can find answers to these questions in the “Answers” section at the end of this chapter.

### Case Scenario 1: Fabrikam Year-Query Performance

You are a database administrator for Fabrikam. You are testing a query that will be used for the year-end report. This report performs many aggregate operations such as min, max, avg, sum, and standard deviation. The performance of this query is unacceptable. You will be deploying this query on SQL Server 2012. The table that is involved with the aggregate operations contains 3.5 million rows. It has a clustered index on its primary key column.

There are several queries for which you have captured execution plans due to poor performance. When you examine those plans, you notice that one large table is often causing a table scan, which is the cause of the poor performance. You also determine that a particular query, which is being supported by a non-clustered index, is not very selective. You know that the WHERE clause contains two columns, one of which is the leading column of the non-clustered index. That column by itself is not very selective, but is very selective when combined with the second column. You cannot create an index at this time. A long-term reporting solution is required that will limit the impact on the OLTP system.

- 1. Without rewriting the query, which has been tested to ensure that the proper calculations are being made, how could you improve performance of the query?
- 2. Which indexes could be added to improve performance?
- 3. How can you improve the multicolumn query performance?
- 4. How can you design a long-term reporting solution?

### Case Scenario 2: Analyzing Concurrency at Tailspin Toys

You are a database administrator for Tailspin Toys. Users of your application are reporting that they are waiting significant amounts of time after they submit their order for it to process. During this time, you see that the Marketing team has been running its latest sales promotion reports. You examine sys.dm_os_waiting_tasks and sys.dm_exec_sessions and notice long blocking chains. Users are also reporting Error 1205 messages.

You cannot make source code changes at this time. What steps should you take to improve concurrency in Tailspin Toys database?

- 1. The server is under heavy load, and you cannot run a SQL Profiler trace because of this. How can you capture the necessary information to diagnose and correct the deadlocks?
- 2. A maintenance job runs four times per day. Whenever this job runs, every process that needs access to the Status table is blocked until the maintenance job is complete. When the maintenance job is not executing, there are no issues. The maintenance job is reading data and copying it to a history table.

## 建议做法

To help you successfully master the exam objectives presented in this chapter, complete the following tasks.

### Implement and Maintain Indexes and Statistics

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Examine the detailed statistical information for the indexes defined on the Person.Person table in the AdventureWorks2012 database.

- Practice 2 Examine the missing index DMVs to locate indexes that might be useful to support the queries you have missed.

### Identify and Resolve Concurrency Problems

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 While monitoring the AdventureWorks2012 database, you notice that there are many instances of reader/writer blocking. Change the AdventureWorks2012 database option to reduce the reader/writer blocking.

- Practice 2 Application developers have reported receiving Error 1205 messages. You need to investigate the source of the deadlocks. First, enable the appropriate trace flags to capture the deadlock information in the SQL Server activity log and then start a Profiler Trace with the appropriate events to diagnose deadlocking.

## 答案

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

### 课程 1

- 1. Correct Answer: C
  - A. Incorrect: An XML index is a specialized index that has one row for each node in the XML data.
  - B. Incorrect: A spatial index is a geometric index that uses grids to improve spatial searching.
  - C. Correct: A clustered index logically stores the rows in the table in the order of the key.
  - D. Incorrect: A non-clustered index stores only keys and not the data from the table.

- 2. Correct Answer: C
  - A. Incorrect: The maximum is not one index key and 900 bytes.
  - B. Incorrect: The maximum is not 249 index keys and 8,060 bytes.
  - C. Correct: The maximum is up to 16 index keys and/or 900 bytes.
  - D. Incorrect: The maximum is not an unlimited number of keys and 900 bytes.

- 3. Correct Answers: A and C
  - A. Correct: Filtered indexes were introduced to support sparse columns.
  - B. Incorrect: Filtered indexes do not provide any benefit with a column with many duplicate values.
  - C. Correct: When querying for a small subset of values in a column, filtered indexes can provide better performance.
  - D. Incorrect: Filtered indexes will not support XML queries.

- 4. Correct Answer: A
  - A. Correct: The sys.dm_db_index_physical_stats DMV will provide information about index fragmentation.
  - B. Incorrect: The sys.dm_db_index_operational_stats will provide information about how SQL Server is using the indexes but will not provide information about index fragmentation.
  - C. Incorrect: The sys.dm_db_missing_index_details will provide information about indexes that optimizer would like to have present but will not provide information about index fragmentation.
  - D. Incorrect: The sys.dm_db_index_usage_stats will give high-level usage of indexes but will not provide information about index fragmentation.

- 5. Correct Answer: C
  - A. Incorrect: Executing the sp_updatestats with the @resample parameter set to 20 will update the statistics of all tables and indexes at the default sampling rate.
  - B. Incorrect: Executing the UPDATE STATISTICS command on the table specifying the WITH SAMPLE 20 PERCENT option will not fix the out-of-date statistics.
  - C. Correct: Executing the UPDATE STATISTICS command on the table specifying the WITH FULLSCAN option will completely recalculate all statistics.
  - D. Incorrect: Executing the UPDATE STATISTICS command on the table specifying the WITH NORECOMPUTE option will turn off automatic statistics updating and will not solve the problem.

### 课程 2

- 1. Correct Answer: B
  - A. Incorrect: The default transaction isolation level is not serializable.
  - B. Correct: The default transaction isolation level is read committed.
  - C. Incorrect: The default transaction isolation level is not repeatable read.
  - D. Incorrect: The default transaction isolation level is not snapshot.

- 2. Correct Answer: D
  - A. Incorrect: sys.dm_tran_session_transactions displays the current executing transactions by session.
  - B. Incorrect: sys.dm_tran_locks displays all locks currently held by transactions.
  - C. Incorrect: sys.dm_os_waiting_tasks displays the tasks that are waiting and the time that session has been waiting.
  - D. Correct: sys.dm_os_wait_stats displays the cumulative wait times for each SQL Server wait type.

- 3. Correct Answers: A, B, C, and D
  - A. Correct: The blocking_session_id column of sys.dm_os_waiting_tasks enables you to determine where blocking is occurring.
  - B. Correct: The blocking_session_id column of sys.dm_exec_requests enables you to determine where blocking is occurring.
  - C. Correct: The Processes Pane of Activity Monitor enables you to determine where blocking is occurring.
  - D. Correct: The blocked_process column of the system_health Extended Events Session enables you to determine where blocking is occurring.





4. 正确答案：A

- A. 正确：WITH STATUSONLY 子句提供进度报告。
- B. 错误：KILL 57; 命令会终止进程，但不提供进度消息。
- C. 错误：ROLLBACK TRANSACTION 命令既不终止进程，也不提供进度消息。
- D. 错误：KILL 'D5499C66-E398-45CA-BF7B-CD9CD1048BFD' 用于终止工作单元，而非特定 SPID，且不返回进度消息。

## 案例场景 1

由于您的应用程序将部署在 SQL Server 2012 上，且要执行许多聚合操作，表中包含大量行，因此可以在表上创建列存储索引以提高聚合操作的查询性能。

- 1. 检查缺失索引 DMV，查看是否存在合适的索引，以便从执行计划中移除表扫描。
- 2. 在两个列上手动创建统计信息。这将使优化器能够确定两个列的组合具有高度选择性，并选择更优的查询计划。
- 3. 实现可读次要副本，并让报告应用程序将其连接字符串设置为包含 ApplicationIntent=ReadOnly 子句。

## 案例场景 2

由于您正在经历读写阻塞，可以设置读取已提交快照隔离数据库选项以提高并发性。

- 1. 您可以通过执行 DBCC TRACEON(1222,-1) 命令将死锁信息捕获到 SQL Server 活动日志中。这在不产生 SQL Server Profiler 跟踪开销的情况下捕获信息，且不需要像将此跟踪标志作为启动参数那样重启服务。
- 2. 维护作业的事务可能设置为 SERIALIZABLE，这实际上会阻止对 Status 表的所有访问。由于只需要读取访问，您可以删除 TRANSACTION ISOLATION LEVEL SERIALIZABLE 语句。这样在执行维护作业期间，所有连接都可以访问该表。此外，如果正确，您可以向维护作业添加 WITH NOLOCK 提示以提高并发性，前提是您知道可能会出现脏读。

## SQL Server Agent、备份和还原

### 本章考试目标：

- 管理 SQL Server Agent。
- 配置和维护备份策略。
- 还原数据库。

任何您必须执行多次的任务都是可以自动化的任务。自动化任务可最大限度地减少执行重复工作所花费的时间，并确保重复任务以一致的方式执行。SQL Server Agent 是自动化 Microsoft SQL Server 管理任务的关键。

作为数据库管理员，您有责任确保您负责管理的数据库得到正确备份。在制定数据保护策略时，您必须了解 SQL Server 2012 提供的所有备份选项、如何使用每个选项以及用于还原数据的方法。

### 本章课程：

- 课程 1：管理 SQL Server Agent 466
- 课程 2：配置和维护备份策略 487
- 课程 3：还原 SQL Server 数据库 504

### 开始之前

要完成本章中的练习，请确保您已：

- 完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 完成第 1 章“规划和安装 SQL Server 2012”到第 10 章“索引和并发”中课后练习概述的设置任务。

本章不需要其他配置。

### 课程 1：管理 SQL Server Agent

SQL Server Agent 使您能够执行计划或事件驱动的管理作业，自动化许多否则需要手动执行的过程。每个数据库引擎实例都有一个单独的 SQL Server Agent。在本课中，您将学习如何创建 SQL Server Agent 作业、监视作业执行、管理警报，以及在多个数据库和实例之间自动化 SQL Server Agent 作业。

完成本课后，您将能够：

- 创建、维护和监视作业。
- 管理作业和警报。
- 在多个实例之间自动化设置、维护和监视。
- 管理操作员和通知方法。

预计课程时间：60 分钟

#### 使用 SQL Server Agent 执行作业

SQL Server Agent 使您能够自动执行作业。SQL Server Agent 作业是称为作业步骤的任务集合。一个步骤可能是诸如备份事务日志或将数据从一个位置复制到另一个位置之类的活动。您可以使用 SQL Server Agent 配置作业以按计划运行。您还可以配置 SQL Server Agent，以便特定事件触发作业的执行。

SQL Server Agent 服务在 SQL Server 2012 数据库引擎实例上默认处于禁用状态。您可以在 SQL Server Management Studio 中右键单击 SQL Server Agent 并选择“启动”来启动 SQL Server Agent。系统会通过用户帐户控制对话框提示您确认此操作。然后会出现另一个对话框，询问您是否要在此特定实例上启动 SQL Server Agent。

通过在 SQL Server Management Studio 中编辑 SQL Server Agent 的属性（如图 11-1 所示），您可以配置在 SQL Server 服务失败或 SQL Server Agent 服务失败时的重启行为。您使用 SQL Server 配置管理器配置 SQL Server Agent 服务启动类型，而不是故障时重启设置。

> **更多信息 SQL Server Agent**
>
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189237(SQL.110).aspx 上了解有关 SQL Server Agent 的更多信息。

![](img/59f8a99a90772f125fba7c8bc5614a94_492_0.png)

图 11-1 SQL Server Agent 故障时重启设置

#### 配置 SQL Server Agent 帐户

您在安装期间或通过 SQL Server 配置管理器配置 SQL Server Agent 服务使用的帐户。虽然可以为 SQL Server Agent 使用本地系统或本地虚拟帐户，但这限制了帐户与主机服务器外部资源的交互方式。SQL Server Agent 服务帐户不应是主机计算机上本地 Administrators 组的成员。

在选择使用基于域的安全帐户时，请确保该帐户具有以下权限：

- 作为服务登录权限。您使用组策略分配此权限。
- 域级别 Pre-Windows 2000 兼容访问安全组的成员身份。如果不将用于 SQL Server Agent 服务的基于域的安全帐户添加到此组，则任何由域用户拥有且这些用户不是主机计算机上本地 Administrators 组成员的作业都将失败。

如果要支持 SQL Server Agent 代理，则必须为 SQL Server Agent 服务帐户分配其他权限。如果未分配这些权限，则只有 sysadmin 固定服务器角色的成员才能创建作业。您可以使用组策略对象中计算机配置\策略\Windows 设置\安全设置\本地策略\用户权限分配节点下的以下策略分配这些权限：

- 绕过遍历检查
- 替换进程级别令牌
- 调整进程的内存配额
- 作为批处理作业登录

用于 SQL Server Agent 服务的帐户必须是 sysadmin 固定服务器角色的成员。安装期间为 SQL Server Agent 服务分配的帐户会在安装期间自动添加到 sysadmin 固定服务器角色。如果您稍后修改 SQL Server Agent 服务使用的帐户，SQL Server 配置管理器不会自动将帐户添加到此角色。

如果需要支持多服务器作业处理，则必须将用于 SQL Server Agent 服务的帐户添加到主服务器的 msdb 数据库中的 TargetServersRole。

要配置 SQL Server Agent 服务使用的帐户，请执行以下步骤：

- 1. 打开 SQL Server 配置管理器。
- 2. 展开 SQL Server Services 节点。
- 3. 右键单击要配置的实例的 SQL Server Agent 服务，然后选择“属性”。
- 4. 在“登录”选项卡上，提供帐户详细信息，如图 11-2 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_493_0.png)

图 11-2 SQL Server Agent 服务帐户

- 5. 您可以通过配置 SQL Server Agent 服务帐户属性的“服务”选项卡上的“启动模式”项目来配置代理的启动模式。选项为手动、自动和禁用。
- 6. 重启 SQL Server Agent 服务以应用更改。





> **有关 SQL Server Agent 服务帐户权限的详细信息**
> 可以在 http://msdn.microsoft.com/en-us/library/ms191543.aspx 上了解 SQL Server Agent 服务帐户所需权限的详细信息。

## 配置 SQL Server Agent 安全

如果用户不是 sysadmin 固定服务器角色的成员，则必须是 msdb 数据库中以下一个或多个固定数据库角色的成员，才能使用 SQL Server Agent：

- **SQLAgentUserRole** 这是权限最低的 SQL Server Agent 角色。角色成员仅对其拥有的本地作业和作业计划拥有权限。此角色不允许使用多服务器作业。
- **SQLAgentReaderRole** 此角色包括分配给 SQLAgentUserRole 的所有权限。此外，此角色的成员可以查看所有可用作业和作业计划的属性和历史记录，包括多服务器作业。
- **SQLAgentOperatorRole** 此角色包括分配给 SQLAgentReaderRole 的所有权限。此外，此角色的成员可以执行、停止或启动所有本地作业，并删除任何本地作业的作业历史记录。成员还可以启用和禁用所有本地作业和计划。

> **有关 SQL Server Agent 安全的详细信息**
> 可以在 http://msdn.microsoft.com/en-us/library/ms190926.aspx 上了解 SQL Server Agent 安全的详细信息。

**快速检查**
SQL Server Agent 服务帐户必须是哪个固定服务器角色的成员？

**快速检查答案**
SQL Server Agent 服务帐户必须是 sysadmin 固定服务器角色的成员。

**考试提示**
请记住，如果主体需要能够停止、启动或执行任何本地作业，则应将主体添加到哪个固定数据库角色。

## 配置 SQL Server Agent 邮件配置文件

SQL Server Agent 使用数据库邮件将警报作为电子邮件消息传输。您已在第 2 章“配置和管理 SQL Server 实例”中了解了配置数据库邮件的方法。若要在存在现有邮件配置文件时配置 SQL Server Agent 使用数据库邮件，请执行以下步骤：

1. 在 SQL Server Management Studio 中，右键单击 SQL Server Agent，然后选择“属性”。
2. 在“选择页面”下的左侧窗格中，单击“警报系统”。
3. 在“警报系统”页面（如图 11-3 所示）上，选择“启用邮件配置文件”复选框。在“邮件系统”下拉列表中，选择“数据库邮件”，然后选择现有的“邮件代理配置文件”。

![](img/59f8a99a90772f125fba7c8bc5614a94_495_0.png)

**图 11-3** SQL Server Agent 邮件

4. 单击“确定”，然后重启 SQL Server Agent 服务。

> **将数据库邮件与 SQL Server Agent 配合使用的详细信息**
> 可以在 http://msdn.microsoft.com/en-us/library/ms186358(v=SQL.110).aspx 上了解配置数据库邮件和 SQL Server Agent 的详细信息。

## 设置 SQL Server Agent 错误日志

SQL Server Agent 错误日志存储来自 SQL Server Agent 的警告和错误消息，如图 11-4 所示。您还可以通过在错误日志属性的“代理日志级别”类别中选择“信息”，将 SQL Server Agent 错误日志配置为存储信息性事件。最多维护九个错误日志。您可以通过右键单击 SQL Server Agent 下的“错误日志”节点，然后选择“循环”来循环错误日志。如果在存在九个日志时循环错误日志，则最旧的日志将被删除。

![](img/59f8a99a90772f125fba7c8bc5614a94_496_0.png)

**图 11-4** SQL Server Agent 错误日志属性

> **有关 SQL Server Agent 错误日志的详细信息**
> 可以在 http://msdn.microsoft.com/en-us/library/ms175488.aspx 上了解 SQL Server Agent 错误日志的详细信息。

## 管理警报

警报可以由事件日志事件、WMI 事件或性能条件触发。您可以配置 SQL Server Agent 以查找特定事件或性能条件；当 SQL Server Agent 检测到该事件或性能条件时，它会触发警报。配置复制时，会自动创建一系列与复制相关的警报，以告知您进程的进度。

您可以通过在 SQL Server Management Studio 中右键单击 SQL Server Agent 下的“警报”节点并选择“新建警报”来创建警报。您也可以通过从 msdb 数据库执行 sp_add_alert 存储过程来创建警报。创建警报涉及以下步骤：

1. 创建警报名称。
2. 指定警报触发器。
3. 指定警报操作。

例如，要创建在 AdventureWorks2012 数据库上的每秒事务数超过 10 时触发并运行现有作业的警报，请执行以下步骤：

1. 在 SQL Server Management Studio 中，右键单击 SQL Server Agent 下的“警报”节点，然后选择“新建警报”。
2. 在“新建警报”对话框的“常规”页面（如图 11-5 所示）上，提供以下详细信息：
   - 名称：AdventureWorks-TransactionAlert
   - 类型：SQL Server 性能条件警报
   - 对象：数据库
   - 计数器：Transactions/sec
   - 实例：AdventureWorks2012
   - 如果计数器：高于
   - 值：10

![](img/59f8a99a90772f125fba7c8bc5614a94_497_0.png)

**图 11-5** 警报属性，“常规”页面

3. 在“响应”页面上，选择“执行作业”。
您可以选择现有作业或创建新作业。您也可以从此页面选择通知操作员。

4. 在“选项”页面上，您可以选择将警报文本包含在电子邮件、寻呼机或 net send 消息中。

如果要基于 SQL Server 事件创建警报（如图 11-6 所示），则必须选择基于以下内容生成警报：

- 特定错误号 您可以通过查询 master 数据库中的 sys.messages 视图查看所有可能的错误号。
- 特定错误严重性 您可以从 25 个错误严重性中进行选择。
- 消息文本 在选择错误号或严重性时，您还可以配置仅当事件消息包含特定文本字符串时才引发警报。

![](img/59f8a99a90772f125fba7c8bc5614a94_498_0.png)

**图 11-6** 由特定错误消息生成的警报

> **有关警报的详细信息**
> 可以在 http://msdn.microsoft.com/en-us/library/ms180982.aspx 上了解警报的详细信息。

## 管理作业

数据库管理员使用 _作业_ 来自动执行索引维护或数据库备份等常规任务。作业可以涉及单个 Transact-SQL 语句或大量任务。配置作业时，您将构建作业步骤集合，添加计划，并选择适当的警报和通知。

每个作业步骤可以包含以下一种执行类型：

- 操作系统命令
- PowerShell 命令或脚本
- Integration Services 包
- Transact-SQL 语句
- 复制分发服务器、合并、队列读取器、快照或事务日志读取器
- Analysis Services 命令或查询
- ActiveX 脚本

在作业步骤中只能使用单一执行类型，但每个作业步骤可以使用不同的执行类型。例如，第一个作业步骤可能运行 Microsoft Windows PowerShell 脚本，第二个运行 Transact-SQL 语句（如图 11-7 所示），第三个运行 Integration Services 包。

![](img/59f8a99a90772f125fba7c8bc5614a94_499_0.png)

**图 11-7** Transact-SQL 作业步骤

配置作业步骤时，您将定义步骤成功完成时的情况和步骤失败时的情况。您在“作业步骤属性”对话框的“高级”页面上执行此操作（如图 11-8 所示）。您可以为“成功时的操作”和“失败时的操作”配置以下选项：

- 转到下一步
- 退出作业并报告成功
- 退出作业并报告失败

您还可以配置步骤的重试次数以及重试之间的间隔（以分钟为单位）。

![](img/59f8a99a90772f125fba7c8bc5614a94_500_0.png)

**图 11-8** 配置作业步骤在成功和失败时的操作

计划使您能够配置作业的执行时间。您在作业属性的“计划”页面上配置作业的计划。您可以创建新计划或选择现有计划。创建新计划时，您可以配置作业按经常性频率发生（如图 11-9 所示）；配置作业仅执行一次；配置作业在 SQL Server Agent 启动时自动启动；或配置作业在 CPU 低于空闲阈值时启动。

> **有关作业的详细信息**
> 可以在 http://msdn.microsoft.com/en-us/library/ms187880.aspx 上了解作业的详细信息。





![](img/59f8a99a90772f125fba7c8bc5614a94_501_0.png)

### 图 11-9 示例计划

## 创建作业

若要在 SQL Server Management Studio 中创建作业，请执行以下常规步骤：

- 1. 使用具有相应权限的帐户，在 SQL Server Management Studio 中展开 SQL Server Agent，右键单击“作业”文件夹，然后选择“新建作业”。
- 2. 在“常规”页上，提供以下信息：
  - **作业名称** 这是作业的一个有意义的名称，用于向其他人指示其功能。
  - **作业所有者** 默认情况下，这是作业创建者。所有者可以执行作业。如果必须更改作业的所有者安全主体，请更改此设置。
  - **类别** 这是作业的类型。这使你可以将作业组织到文件夹中。你可以使用“管理作业类别”对话框创建新类别和删除现有类别。
  - **说明** 这是提供有关作业功能的信息的说明。
  - **已启用** 这指示作业是否已启用。
- 3. 在“步骤”页上，单击“新建”以添加步骤。
  可以使用此页添加、删除和调整步骤顺序。
- 4. 在“计划”页上，创建新计划或为作业选择现有执行计划。
- 5. 在“警报”页上，指定与作业关联的警报。
- 6. 在“通知”页上（如图 11-10 所示），选择作业完成时要执行的操作。操作包括发送通知、向 Windows 应用程序事件日志写入事件以及自动删除作业。

![](img/59f8a99a90772f125fba7c8bc5614a94_502_0.png)

### 图 11-10 通知选项

- 7. 在“目标”页上，指定作业的目标数据库实例。远程实例必须已配置为目标服务器。

可以从 msdb 数据库执行以下存储过程来创建作业：

- **sp_add_job** 使你能够创建作业
- **sp_add_jobstep** 将作业步骤添加到现有作业
- **sp_add_schedule** 创建任何作业都可以使用的计划
- **sp_attach_schedule** 将现有计划附加到现有作业
- **sp_add_jobserver** 将作业添加到服务器

### 有关创建作业的详细信息
可以在 http://msdn.microsoft.com/en-us/library/ms190268(SQL.110).aspx 上了解有关创建作业的详细信息。

## 监视作业

可以使用作业活动监视器（如图 11-11 所示）来启动和停止作业、查看作业属性以及查看特定作业的历史记录。可以使用作业活动监视器来确定哪些作业计划在将来运行以及作业的上次执行是否成功。

![](img/59f8a99a90772f125fba7c8bc5614a94_503_0.png)

### 图 11-11 作业活动监视器

### 有关监视作业的详细信息
可以在 http://msdn.microsoft.com/en-us/library/ms188272(SQL.110).aspx 上了解有关监视作业的详细信息。

## 管理操作员

操作员表示可以接收 SQL Server Agent 通知的组或个人。例如，SQL Server Agent 可以通过包含管理员电子邮件地址的操作员通知管理员作业已执行完毕。

可以使用以下方法向操作员传输通知：

- **电子邮件** 通过数据库邮件发送电子邮件消息。
- **寻呼机通知** 使用特殊的电子邮件到寻呼机网关向寻呼机发送消息。寻呼机网关由寻呼机提供商提供，通常存在于外部网络中。将在未来版本的 SQL Server 中删除对寻呼机通知的支持。
- **Net send** 使用 Microsoft Windows 信使服务中的 net send 命令，该服务不同于 Windows Live Messenger 即时通讯客户端。将在未来版本的 SQL Server 中删除使用 net send 进行通知的支持。

故障安全操作员是指在指定的操作员不可用时接收通知的操作员。可以在 SQL Server Agent 属性对话框的“警报系统”页上配置故障安全操作员，如图 11-12 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_504_0.png)

### 图 11-12 故障安全操作员

可以通过从 msdb 数据库执行 sp_add_operator 存储过程来创建操作员。若要使用 SQL Server Management Studio 创建操作员，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，展开 SQL Server Agent 节点。右键单击“操作员”节点，然后单击“新建操作员”。
- 2. 在“新建操作员”对话框中（如图 11-13 所示），指定新操作员的名称和地址详细信息。

![](img/59f8a99a90772f125fba7c8bc5614a94_505_0.png)

### 图 11-13 “新建操作员”对话框

可以使用操作员属性对话框的“通知”页（如图 11-14 所示）查看配置为向特定操作员发送通知的所有警报和作业。还可以使用此页更改向特定操作员发送通知的方式。

![](img/59f8a99a90772f125fba7c8bc5614a94_505_1.png)

### 图 11-14 操作员通知

## 监视多服务器环境

配置正确后，可以使用 SQL Server Agent 管理多个服务器上的作业。多服务器环境使用主服务器和目标服务器。目标服务器向主服务器报告，且目标服务器只能向单个主服务器报告。为多服务器环境选择 SQL Server Agent 服务帐户时，应使用基于域的帐户。仅当所有实例都托管在同一台计算机上时，才可以在多服务器配置中为 SQL Server Agent 服务使用本地帐户。

若要将实例配置为主服务器，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击 SQL Server Agent，选择“多服务器管理”，然后选择“将此设置为主服务器”。
- 2. 在“主服务器操作员”页上，提供多服务器操作员的电子邮件地址以及（如有必要）寻呼机和 net send 地址。
- 3. 在“目标服务器”页上（如图 11-15 所示），单击“添加连接”。使用“连接到服务器”对话框指定要用作目标服务器的服务器。仅当启用了 Agent XPs 且 SQL Server Agent 服务正在运行时，才可以将服务器配置为用作目标服务器。如果未使用安全套接字层 (SSL) 证书，可以通过为目标实例配置 MsxEncryptChannelOptions 注册表项来禁用加密。可以在以下路径中找到此项：\\HKEY_LOCAL_MACHINE\\SOFTWARE\\Microsoft\\Microsoft SQL Server\\<instance_name>\\SQLServerAgent\\。

![](img/59f8a99a90772f125fba7c8bc5614a94_507_0.png)

### 图 11-15 “目标服务器”页

- 4. 在“主服务器登录凭据”页上，确保选中了“如有必要创建新登录名并将其分配到 MSX 的权限”。

> > **注意：SQL Server Agent 服务帐户**
> >
> > 如果在 SQL Server Agent 服务帐户不是目标服务器上本地 Administrators 组成员的情况下将目标服务器列入主服务器，则会收到一条错误消息，指出“列入操作失败”。可以通过重新启动 SQL Server 和 SQL Server Agent 服务来解决此错误。Microsoft 不建议将 SQL Server Agent 服务帐户添加到主机服务上的本地 Administrators 组。

可以在目标服务器上使用 sp_msx_enlist 存储过程将目标服务器列入主服务器。如果必须为特定目标服务器切换主服务器，则必须先从原始主服务器脱离，然后才能列入新主服务器。如果必须更改目标服务器的名称，则必须在执行名称更改之前脱离。更改名称后，可以重新列入目标服务器。如果必须删除现有多服务器配置，则必须先使所有目标服务器脱离。要使服务器脱离，可以右键单击 SQL Server Agent，选择“多服务器管理”，然后单击“脱离”，或者可以在目标服务器上使用 sp_msx_defect 存储过程。

> > **有关配置多服务器环境的详细信息**
> >
> > 可以在 http://msdn.microsoft.com/en-us/library/ms191305(SQL.110).aspx 上了解有关配置多服务器环境的详细信息。





在此实践中，你将配置 SQL Server Agent 并创建作业、操作员和警报。

## 练习 1 配置 SQL Server Agent

在此练习中，你将准备一个用于 SQL-A 上 SQL Server Agent 服务的帐户。你还将配置 SQL Server Agent 服务。要完成此练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到 DC。
- 2. 创建名为 SQL-A-AGNT 的特殊域帐户，密码为 Pa$$w0rd。
- 3. 将此帐户添加到相应的域组，以确保不是本地管理员组成员的用户可以运行作业。
- 4. 配置 SQL-POLICY GPO，以便 SQL-A-AGNT 帐户可以以服务身份登录。
- 5. 使用 Kim_Akers 用户帐户登录到 SQL-A。
- 6. 在 SQL-A 上运行 gpupdate /force。
- 7. 配置 SQL Server Agent 以使用 SQL-A-AGNT 帐户。
- 8. 配置 SQL Server Agent 以自动启动。
- 9. 配置 SQL Server Agent，以便在代理服务失败且 SQL Server 服务失败时自动重新启动。
- 10. 在 SQL-A 上启动 SQL Server Agent。

## 练习 2 创建作业

在此练习中，你将创建一个每周运行多个存储过程的作业。要完成此练习，请执行以下步骤：

- 1. 创建具有以下属性的作业：
  - 名称：Job_Alpha
  - 所有者：Contoso\Kim_Akers
  - 类别：[未分类 (本地)]
  - 作业步骤 1：执行以下存储过程：
    exec sp_clean_db_free_space @dbname = [AdventureWorks2012];
  - 作业步骤 2：执行以下存储过程：
    exec sp_server_diagnostics;
  - 计划：重复，每周日一次，凌晨 1:00:00。无结束日期。
  - 写入 Windows 应用程序事件日志：作业完成时
  - 目标：本地服务器
- 2. 运行作业。检查应用程序事件日志以验证作业是否已成功完成。

## 练习 3 创建操作员

在此练习中，你将为 SQL Server Agent 创建一个操作员，并将此操作员指定为容错操作员。要完成此练习，请执行以下步骤：

- 1. 创建具有以下属性的操作员：
  - 名称：Hazem Abolrous
  - 电子邮件名称：hazem.abolrous@contoso.com
- 2. 将 Hazem Abolrous 配置为容错操作员。

## 练习 4 创建警报

在此练习中，你将创建一个性能条件警报，当达到特定性能基准时通知操作员。要完成此练习，请执行以下步骤：

- 1. 创建具有以下属性的警报：
  - 名称：事务警报
  - 类型：SQL Server 性能条件警报
  - 对象：数据库
  - 计数器：Transactions/sec
  - 实例：AdventureWorks2012
  - 如果计数器：高于
  - 值：10
  - 响应：通过电子邮件通知操作员 Hazem Abolrous。

## 课程摘要

- SQL Server Agent 默认处于禁用状态。
- 每个数据库引擎实例都有单独的 SQL Server Agent 服务。
- 用于 SQL Server Agent 服务的帐户必须是 sysadmin 固定服务器角色的成员。
- SQLAgentUserRole 使成员拥有其拥有的作业的权限；SQLAgentReaderRole 使成员可以查看作业的属性和历史记录；SQLAgentOperatorRole 使成员可以执行和修改所有本地作业的计划。
- 可以通过电子邮件、net send 或寻呼机通知操作员；如果无法联系到配置的操作员，则会联系容错操作员。
- 作业是作业步骤的集合，作业步骤是独立任务，可以包括命令行命令、Transact-SQL 语句和 Windows PowerShell 脚本。
- 可以为作业配置计划。
- 作业可以由性能条件触发。
- 可以使用作业活动监视器监视作业状态和历史记录。
- 多服务器环境使你可以在多个服务器上运行作业。
- 在多服务器环境中，目标服务器向主服务器报告。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的原因说明。

- 1. 由不是服务器 SYD-SQL-A 上本地管理员组成员的用户拥有的计划作业失败。这些用户可以创建作业。由是该组成员的管理员拥有的作业正常运行。SQL-A 上的 SQL Server 服务使用名为 syd-sql-a-agent 的域帐户。应将 syd-sql-a-agent 帐户添加到以下哪个域组，以确保由不是服务器 SYD-SQL-A 上本地管理员组成员的用户拥有的作业不会失败？
  A. 备份操作员
  B. 加密操作员
  C. 性能监视器用户
  D. Pre-Windows 2000 兼容访问

- 2. Rooslan 需要能够创建 SQL Server Agent 作业并管理他创建的作业的计划。Rooslan 不应拥有其他用户作业的任何权限，并且不能创建或使用多服务器作业。应将 Rooslan 的帐户添加到以下哪个角色？
  A. SQLAgentUserRole
  B. SQLAgentReaderRole
  C. SQLAgentOperatorRole
  D. sysadmin

- 3. 你希望当特定数据库上的每秒事务数超过 20 时运行特定作业。你已创建该作业。为实现此目标，还必须创建以下哪项？
  A. 警报
  B. 操作员
  C. 维护计划
  D. 代理

- 4. 必须自动化运行 Windows PowerShell 脚本，然后运行 Integration Services 包，再运行系统存储过程的过程。这些项目应每天凌晨 2 点运行。为实现此目标，应配置以下哪项？
  A. 操作员
  B. 警报
  C. 作业
  D. 代理

### 课程 2：配置和维护备份策略

本课讨论备份 SQL Server 2012 数据库。可以使用多种方法实现此目标，选择哪种方法通常取决于具体情况。

完成本课后，你将能够：
- 管理不同的备份模型。
- 了解何时使用完整、差异、事务日志和复制备份。
- 启用备份压缩。
- 备份大型数据库。
- 查看备份历史记录。

预计课程时间：60 分钟

## 了解备份类型

SQL Server 2012 支持多种备份类型，每种类型都适用于特定情况。多种备份类型可以相互配合使用，作为数据库备份策略的一部分。SQL Server 2012 支持以下备份类型：

- **完整数据库备份** 完整数据库备份包括所有数据库对象、系统表和数据。备份期间发生的事务也会被记录。完整数据库备份允许你执行数据库的完整还原，还原到执行备份操作时的状态。

- **差异备份** 差异备份备份自上次完整备份以来更改的数据。差异备份所需时间少于完整数据库备份。差异备份记录差异备份过程期间发生的事务。你将差异备份与上次完整备份结合使用。

> 考试提示
> 不要将差异备份与增量备份混淆。增量备份备份自上次完整或增量备份以来更改的数据。差异备份备份自上次完整备份以来更改的数据，即使之后有后续的差异备份也是如此。

- **事务日志备份** 事务日志备份记录自上次事务日志备份以来发生的更改，然后截断事务日志。截断会从日志中删除已提交到数据库或已取消的事务。事务日志备份表示事务的状态



备份启动时而非备份完成时记录日志。事务日志备份以增量方式而非差异方式运行。还原事务日志备份时，必须按顺序还原。有关还原事务日志的详细信息，请参阅下一课。

- **文件和文件组备份** 文件和文件组备份备份单个数据库文件和文件组，而不是执行完整数据库备份。此方法用于备份非常大的数据库。执行文件和文件组备份时，必须备份事务日志。如果启用了“在检查点时截断日志”选项，则不能使用此方法。

- **仅复制备份** 仅复制备份在功能上与完整数据库备份或事务日志备份相同，但不影响备份序列。例如，如果你先执行了完整备份，然后执行了仅复制备份，接着执行了事务日志备份，那么自完整备份以来的所有事务日志都将被备份，而仅复制备份的存在将被忽略。仅复制备份不能用作差异备份或事务日志备份的基础。

备份策略中可以使用多种备份类型。例如，你可以每天执行完整备份，每隔几小时执行差异备份，并每隔十分钟执行事务日志备份，以保护一个或多个用户数据库。要确定最适合你情况的备份组合，还必须考虑用于还原数据的方法。有关还原数据的详细信息，请参阅第 3 课“还原 SQL Server 数据库”。

SQL Server 2012 备份有以下限制：

- 无法备份脱机数据，因此如果在执行完整备份时数据库的某个文件组处于脱机状态，备份将失败。如果执行文件和文件组备份且目标文件之一处于脱机状态，备份也将失败。

- 在备份期间启动的文件管理操作（例如使用带有 ADD FILE 或 REMOVE FILE 选项的 ALTER DATABASE 语句）仅在备份完成后执行。数据库收缩操作也是如此。

**更多信息：备份概述** 有关 SQL Server 备份的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms175477.aspx。

**考试提示** 请记住，差异备份备份自上次完整备份以来的数据，即使期间有过差异备份也是如此。

## 使用备份压缩

备份压缩以压缩过程中的 CPU 负载增加为代价，减少存储备份所需的空间。你可以使用资源调节器来限制 CPU 使用率，并且可以在特殊会话中运行压缩备份，以最大限度地减少 CPU 使用对主机服务器上其他进程的影响。

**更多信息：资源调节器和备份压缩**

有关使用资源调节器来减少 CPU 使用对备份压缩影响的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/cc280384.aspx。

备份压缩节省的空间取决于正在备份和压缩的数据库的内容。执行备份后，可以通过查询 backupset 历史记录表的 backup_size 和 compressed_backup_size 列来计算压缩备份的压缩比。

备份压缩默认处于禁用状态。你可以在服务器属性对话框的数据库设置页面上选择“压缩备份”选项，在实例级别配置备份压缩，如图 11-16 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_514_0.png)

图 11-16 实例压缩设置

可以使用以下 Transact-SQL 语句在实例上启用备份压缩：

```
EXEC sys.sp_configure [backup compression default], 1
GO
RECONFIGURE WITH OVERRIDE
GO
```

使用 BACKUP Transact-SQL 语句时，可以使用 WITH NO_COMPRESSION 或 WITH COMPRESSION 选项来替代实例级压缩设置。此外，使用 SQL Server Management Studio 执行备份时，也可以选择替代实例级设置。

不能在介质集中存储压缩备份和未压缩备份。

更多信息：备份压缩
有关备份压缩的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/bb964719.aspx。

## 了解恢复模型

数据库恢复模型确定如何备份数据库以及实施满足恢复点目标 (RPO) 的策略。RPO 使你能够衡量发生故障时可能丢失的数据量。例如，如果你的组织或部门受服务级别协议 (SLA) 约束，该协议规定数据库丢失的数据不得超过一小时的数据，则 RPO 为一小时。恢复时间目标 (RTO) 是 SLA 中用于指定将数据还原到 RPO 所需最长时间的单独度量。

SQL Server 2012 数据库支持以下恢复模型：

- **简单** 不执行事务日志备份。只能恢复到最近的数据库备份；不允许按时间点恢复。
- **完整** 完整恢复要求你执行事务日志备份和完整备份。根据故障类型，可以恢复到上次完整备份点或上次事务日志备份点。如果活动事务日志仍然可用，可能能够恢复到最近的已提交事务。完整恢复支持按时间点恢复。
- **大量日志** 大量日志恢复是一种特殊的恢复模型，可最大限度地减少大量操作期间的事务日志活动。无法使用此模型执行按时间点恢复。

可以在数据库属性对话框的选项页面上为数据库配置恢复模型，如图 11-17 所示。可以使用带有 SET RECOVERY 选项的 ALTER DATABASE 语句更改数据库恢复模型。例如，要将 AdventureWorks2012 数据库配置为使用完整恢复模型，请执行以下语句：

```
ALTER DATABASE [AdventureWorks2012] SET RECOVERY FULL;
```

![](img/59f8a99a90772f125fba7c8bc5614a94_516_0.png)

图 11-17 数据库恢复模型

## 更多信息：恢复模型

有关恢复模型的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms189275.aspx。

## 快速检查

- 哪些恢复模型允许你执行事务日志备份？

## 快速检查答案

- 完整和大量日志恢复模型允许你执行事务日志备份。

## 备份系统数据库

虽然应定期备份相应的系统数据库，但通常不需要像备份用户数据库那样频繁地备份这些数据库。所有系统数据库默认都使用简单恢复模型。这意味着，除非你进行更改，否则不需要执行事务日志备份。

系统数据库的备份要求如下：

- **master** 此数据库托管系统级信息。应定期备份此数据库。
- **model** 仅在对模板数据库进行修改后才需要备份它。由于模板数据库的更改通常不频繁，因此不需要定期备份此数据库。
- **msdb** 此数据库托管警报和作业的计划数据以及操作员信息。它还存储备份和还原历史记录表。每当对作业和警报进行更改时，都应该备份此数据库。
- **tempdb** 每次启动数据库引擎时都会重新创建此数据库。无法备份 tempdb 数据库。
- **Resource (RDB)** 此只读数据库保存所有系统对象的副本。无法使用 SQL Server 2012 中可用的工具备份此数据库，但可以使用 Windows Server 备份或 System Center Data Protection Manager 等备份解决方案执行文件级备份。在向 SQL Server 2012 应用更新和服务包后，应备份名为 mssqlsystemresource.mdf 的此数据库。
- **配置分发** 仅当实例在复制拓扑中持有分发者角色时才存在此系统数据库。此数据库存储与复制相关的历史记录信息和元数据。它还存储事务复制的事务。此数据库的备份频率应与发布数据库和订阅数据库相同。

**更多信息：备份系统数据库**
有关备份系统数据库的详细信息，请参阅 http://msdn.microsoft.com/en-us/library/ms190190.aspx。

## 备份复制的数据库

备份复制的数据库时，还必须备份复制过程使用的系统数据库。备份策略中应包括以下内容：

- 发布服务器实例上的 master、msdb 和发布数据库
- 分发服务器实例上的 master、msdb 和分发数据库
- 订阅服务器实例上的 master、msdb 和订阅数据库

备份使用快照和事务复制的数据库时，应在发布数据库和分发数据库上设置“与备份同步”选项。这可确保发布数据库事务日志中的事务在分发数据库上备份之前不会被截断。





> **关于备份复制数据库的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms151152.aspx 上了解有关备份复制数据库的更多信息。

## 备份镜像数据库

创建镜像会话时，只能备份主数据库。不能在镜像会话中备份镜像数据库。在备份主数据库时，不能使用 BACKUP LOG WITH NORECOVERY 选项。

> **关于备份镜像数据库的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms191235.aspx 上了解有关备份镜像数据库的更多信息。

## 备份 AlwaysOn 副本

在 AlwaysOn 可用性组中备份副本的方式取决于在可用性组级别应用的自动备份首选项设置。配置可用性组备份首选项时，可以从以下选项中进行选择，如图 11-18 所示：

- **优先辅助副本** 这是默认设置。备份应仅在辅助副本上发生，这样如果主副本是唯一在线的副本，则可以在主副本上进行备份。
- **仅辅助副本** 所有自动备份都在辅助副本上发生。如果主副本是唯一在线的副本，则不应进行备份。
- **主副本** 备份应始终在主副本上进行。这样允许进行差异备份。
- **任意副本** 备份可以在可用性组中的任何副本上发生。自动备份在选择副本作为备份目标时，使用首选项中应用的备份优先级设置。

![](img/59f8a99a90772f125fba7c8bc5614a94_519_0.png)

### 图 11-18 AlwaysOn 备份首选项

可以通过将 AUTOMATED_BACKUP_PREFERENCE 选项与 ALTER AVAILABILITY GROUP 语句结合使用来更改备份首选项。例如，要将 AG_ALPHA 可用性组配置为仅在辅助副本上进行备份，请执行以下语句：

```
ALTER AVAILABILITY GROUP [AG_ALPHA] SET (
    AUTOMATED_BACKUP_PREFERENCE = SECONDARY_ONLY
);
```

在辅助副本上，仅完全支持 BACKUP LOG 操作。您还可以对数据库、文件或文件组执行仅复制完整备份。不能对活动的 AlwaysOn 辅助副本执行差异备份。只有在辅助副本能够与主副本通信且处于 SYNCHRONIZED 或 SYNCHRONIZING 状态时，才能在辅助副本上执行备份。

> **关于备份 AlwaysOn 辅助副本的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/hh245119.aspx 上了解有关备份 AlwaysOn 辅助副本的更多信息。

## 使用数据库检查点

数据库检查点将内存中所有修改的页写入磁盘，然后将该信息记录在事务日志中。数据库引擎会自动管理检查点；通常，每分钟发生一次检查点。

可以通过配置恢复间隔设置在实例级别更改数据库检查点的频率，如图 11-19 所示。还可以使用 sp_configure 存储过程和 recovery interval (min) 选项配置恢复间隔。可以通过将 SET TARGET_RECOVERY_TIME 参数与 ALTER DATABASE 语句结合使用来更改数据库级别的检查点频率。

![](img/59f8a99a90772f125fba7c8bc5614a94_520_0.png)

### 图 11-19 恢复间隔

> **关于数据库检查点的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189573.aspx 上了解有关数据库检查点的更多信息。

## 使用备份设备

SQL Server 支持将备份写入本地卷、网络共享和兼容的磁带驱动器。可以通过执行以下步骤创建备份设备：

- 1. 在 SQL Server Management Studio 中，展开 Server Objects 文件夹。
- 2. 右键单击 Backup Devices 节点，然后选择 New Backup Device。
- 3. 在 Backup Device 页（如图 11-20 所示）上，提供设备名称。如果备份到文件位置，请提供文件名和路径。

![](img/59f8a99a90772f125fba7c8bc5614a94_521_0.png)

### 图 11-20 备份设备示例

> **注意 磁带驱动器**
> 仅在连接了磁带驱动器时，磁带驱动器选项才可用。

可以通过使用 sp_addumpdevice 存储过程从 Transact-SQL 创建备份设备。例如，要创建名为 Alpha-Backup 且使用文件 c:\backup\alpha-backup.bak 位置的新备份设备，请执行以下语句：

```
EXEC sp_addumpdevice 'disk', 'Alpha-Backup', 'c:\backup\alpha-backup.bak'
```

创建备份设备后，可以直接备份到该设备。例如，要将 AdventureWorks2012 数据库备份到前面代码示例中创建的备份设备，请执行以下语句：

```
BACKUP Database AdventureWorks2012 to [Alpha-Backup];
```

> **关于备份设备的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms179313.aspx 上了解有关备份设备的更多信息。

## 备份媒体集

媒体集可以包含单个文件、多个文件、一盘磁带或多盘磁带。单个媒体集最多可包含 32 个备份设备。通过将备份设备添加为目标来创建媒体集。媒体集不能是磁带和文件的组合。

镜像备份媒体集使您可以拥有媒体集的多个副本。镜像媒体集包含两到四个镜像。每个镜像中的相应卷存储相同的内容。镜像媒体集为备份提供冗余。如果一个备份设备失败，仍可以从镜像备份设备之一还原数据。

> **关于镜像备份媒体集的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms175053.aspx 上了解有关镜像备份媒体集的更多信息。

## 执行备份

可以使用 SQL Server Management Studio 执行一次性备份，或配置按计划运行的备份作业。

## 完整备份和差异备份

要使用 SQL Server Management Studio 执行数据库的一次性完整备份，请执行以下步骤：

- 1. 右键单击要备份的数据库，选择 Tasks，然后选择 Back Up。
- 2. 在 Back Up Database 对话框（如图 11-21 所示）中，验证 Backup Type 是否设置为 Full。为 Backup Set 指定名称。通过使用现有备份设备或创建新备份设备来指定目标。配置备份过期可使 SQL Server 备份在备份过期后覆盖备份。

![](img/59f8a99a90772f125fba7c8bc5614a94_523_0.png)

### 图 11-21 完整备份

- 3. 在 Options 页（如图 11-22 所示）上，选择是将备份追加到现有媒体集还是覆盖现有备份集。可以选择备份到新媒体集，擦除所有现有集。还可以选择验证备份，或在数据写入备份之前对数据执行校验和测试，以及在发生错误时是否继续备份操作。还可以在此处设置备份压缩设置。

![](img/59f8a99a90772f125fba7c8bc5614a94_524_0.png)

### 图 11-22 完整备份选项

可以使用 BACKUP DATABASE 语句执行完整备份和差异备份。例如，要将 AdventureWorks2012 数据库完整备份到 Alpha-Backup 备份设备，请执行以下语句：

```
BACKUP DATABASE [AdventureWorks2012] TO [Alpha-Backup];
```

默认选项是不覆盖现有媒体并保留现有备份集。要将 AdventureWorks2012 数据库差异备份到 Alpha-Backup 备份设备，请执行以下语句：

```
BACKUP DATABASE [AdventureWorks2012] TO [Alpha-Backup] WITH DIFFERENTIAL;
```

> **注意 企业备份**
>
> 在实际环境中，当管理大量实例时，您可能会使用企业备份解决方案（例如 System Center Data Protection Manager 或第三方产品），而不是 SQL Server 原生备份功能。企业产品提供更好的通知和报告功能。它们还提供用于执行备份和还原操作的优化接口。





## 执行事务日志备份

要使用 SQL Server Management Studio 执行事务日志备份，请执行以下步骤：

- 1. 右键单击要备份的数据库，选择“任务”，然后选择“备份”。
- 2. 在“备份数据库”对话框中（如图 11-23 所示），验证备份类型是否设置为“事务日志”。您可以选择备份到托管现有完整、差异和事务日志备份的备份设备，也可以选择备份到单独的备份设备。
- 3. 如果备份到与完整备份相同的备份设备，在“选项”页上，选择“追加到现有备份集”。您可以选择在执行事务日志备份后截断事务日志，或者执行尾部日志备份，使数据库处于还原状态。

![](img/59f8a99a90772f125fba7c8bc5614a94_525_0.png)

图 11-23 事务日志备份

在执行数据库还原之前，您会执行尾部日志备份。默认选项是截断事务日志。您可以使用 BACKUP LOG Transact-SQL 语句执行事务日志备份。例如，要将 AdventureWorks2012 数据库的事务日志备份到 Alpha-Backup 备份设备，请执行以下语句：

```
BACKUP LOG [AdventureWorks2012] TO [Alpha-Backup]
```

## 查看备份历史记录

备份事件从备份源写入到 SQL Server 日志。这些事件也写入到主机计算机上的应用程序事件日志。您可以使用日志文件查看器查看备份事件，如图 11-24 所示。要仅查看与备份相关的事件，请使用“筛选器”选项仅查看与备份相关的事件。

![](img/59f8a99a90772f125fba7c8bc5614a94_526_0.png)

图 11-24 备份作业历史记录

您可以通过查询 msdb 数据库中的 backupset 表来确定备份是否成功。例如，要获取备份名称、备份完成时间和备份大小，请执行以下 Transact-SQL 语句：

```
SELECT database_name, backup_finish_date, backup_size, type FROM msdb.dbo.backupset;
```

> 更多信息 备份历史记录
> 您可以在 http://msdn.microsoft.com/en-us/library/ms188653.aspx 上了解有关备份历史记录的更多信息。

## 备份 AdventureWorks2012 数据库

在此练习中，您将对 AdventureWorks2012 数据库执行备份操作。

### 练习 1 创建备份设备并准备 AdventureWorks2012

在此练习中，您将为备份操作准备 AdventureWorks2012 数据库。要完成此练习，请执行以下步骤：

- 1. 使用 Kim Akers 用户帐户登录到服务器 SQL-A。
- 2. 打开 SQL Server Management Studio 并连接到默认实例。
- 3. 验证 AdventureWorks2012 是否使用完整恢复模型。如果不是，请更改数据库使其使用完整恢复模型。
- 4. 创建名为 adv2012back 的备份设备，该设备使用 c:\backup\adv2012back.bak 文件。

### 练习 2 备份 AdventureWorks2012

在此练习中，您将对 AdventureWorks2012 数据库执行完整备份、差异备份和两个事务日志备份。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 将 AdventureWorks2012 数据库的完整备份创建到 adv2012back 备份设备。
- 2. 使用 Transact-SQL 将 AdventureWorks2012 数据库的差异备份执行到 adv2012back 备份设备。
- 3. 使用“备份数据库”对话框创建 AdventureWorks2012 数据库的事务日志备份。将此备份写入到 adv2012back 备份设备。
- 4. 使用 Transact-SQL 创建 AdventureWorks2012 数据库的第二个事务日志备份。将此备份写入到 adv2012back 备份设备。
- 5. 使用日志文件查看器仅查看有关备份的信息。
- 6. 使用 Transact-SQL 语句查询 msdb.dbo.backupset 表，获取有关数据库名称、备份完成时间、备份大小和备份类型的信息。

### 课程摘要

- 完整数据库备份备份所有数据库对象、系统表和数据。
- 差异备份备份自上次完整备份以来更改的所有数据。
- 事务日志备份自上次事务日志备份以来生成的所有事务日志数据。
- 文件和文件组备份使您能够备份大型数据库。
- 复制备份使您能够在不影响现有备份序列的情况下执行备份。
- 系统数据库默认使用简单恢复模型。
- 您应定期备份 master 和 msdb 数据库。对 model 数据库进行更改时，应对其进行备份。
- 您可以使用日志文件查看器或通过查询 msdb.dbo.backupset 查看备份历史记录。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的解释。

- 1. 您每天凌晨 1 点对数据库执行完整备份，并每半小时执行一次事务日志备份。您想在下午 1 点对数据库执行完整备份，且不影响现有还原序列。为实现此目标，应执行以下哪种备份类型？

- A. 完整备份
- B. 事务日志备份
- C. 差异备份
- D. 复制备份

- 2. 您每天凌晨 1 点执行完整备份。您每 30 分钟执行一次事务日志备份。您想备份自上次完整备份以来更改的所有数据。应执行以下哪种备份？

- A. 完整备份
- B. 事务日志备份
- C. 差异备份
- D. 复制备份

- 3. 以下哪个系统数据库不需要备份，因为它在每次数据库引擎重启时都会重新生成？

- A. master
- B. msdb
- C. tempdb
- D. model

- 4. 如果您希望备份发生在次要副本上，但如果该副本是唯一在线的副本，则允许备份发生在主要副本上，应为 AlwaysOn 可用性组设置哪个备份首选项？

- A. 优先次要
- B. 仅次要
- C. 主要
- D. 任意副本

### 第 3 课：还原 SQL Server 数据库

本课介绍可用于还原用户数据库和系统数据库的技术，可以完全还原，也可以还原到特定时间点。

完成本课后，您将能够：
- 还原数据库。
- 执行页面还原。
- 还原系统数据库。
- 执行文件还原。
- 还原受透明数据加密保护的数据库。

预计课程时间：60 分钟

## 还原数据库

还原选项取决于现有的备份。如果您只执行了完整数据库备份，那么您的选项将与执行了带事务日志备份的完整备份时不同。以下常规规则适用于给定现有备份的数据库还原：

- **仅完整备份** 您可以使用最后一个完整备份将数据库还原到备份操作完成时的时间点。
- **完整和差异备份** 您可以将数据库还原到最近一次差异备份操作完成时的时间点。为此，请先使用 NORECOVERY 选项还原最近一次完整备份，然后使用 RECOVERY 选项还原最近一次差异备份。
- **完整和事务日志备份** 取决于数据库的状态，您可能能够还原到最近的事务。如果可能，请先使用 NO_TRUNCATE 选项备份当前事务日志。然后使用 NORECOVERY 选项恢复最近一次完整备份。接着按顺序还原事务日志，从最近一次完整备份之后最早的事务日志开始，使用 NORECOVERY 选项，直到到达最近一次事务日志，使用 RECOVERY 选项还原该日志。您将在本课后面了解时间点恢复。
- **完整、差异和事务日志备份** 取决于数据库的状态，您可能能够还原到最近的事务。如果可能，请先使用 NO_TRUNCATE 选项备份当前事务日志。然后使用 NORECOVERY 选项还原最近一次完整备份。完成此操作后，使用 NORECOVERY 选项恢复最近一次差异备份。





然后按从旧到新的顺序还原事务日志，这些日志是在最近的差异备份之后使用 NORECOVERY 选项备份的，一直还原到最新的事务日志，该日志使用 RECOVERY 选项进行还原。你将在本课后面部分了解时间点恢复。

恢复数据库时适用以下限制：

- 可以使用 SQL Server 2012 恢复在 SQL Server 2000、SQL Server 2005、SQL Server 2008 和 SQL Server 2008 R2 上备份的数据库。
- 不能恢复使用 SQL Server 2012 备份在早期版本的 SQL Server 上备份的数据库。
- 不能在 SQL Server 2012 上还原在早期版本的 SQL Server 上备份的系统数据库。

## 更多信息：规划还原序列

你可以在 http://msdn.microsoft.com/en-us/library/ms189627.aspx 上了解有关规划还原序列的更多信息。

若要使用 SQL Server Management Studio 还原使用完整恢复模式且存在现有事务日志备份集的数据库，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，确定数据库是否仍在运行。如果是，请对当前事务日志执行尾部日志备份，如图 11-25 所示。

![](img/59f8a99a90772f125fba7c8bc5614a94_530_0.png)

**图 11-25** 尾部日志备份

- 2. 在 SQL Server Management Studio 中，右键单击要还原的数据库，选择“任务”，选择“还原”，然后选择“数据库”。

如果你已使用 SQL Server Management Studio 执行所有备份或操作，则如图 11-26 所示的“还原数据库”对话框将列出与还原介质相关的所有已执行的完整、差异和事务日志备份。该对话框显示存储最新备份链的设备。你可以使用“设备”选项选择不同的备份设备和要从中还原的数据库。你可以使用“目标”部分中的“数据库”下拉列表指定要还原到的备用数据库。默认是还原到原始数据库。

![](img/59f8a99a90772f125fba7c8bc5614a94_531_0.png)

**图 11-26** 还原数据库

- 3. 如果不想还原到最后一个时间点，可以单击“时间轴”按钮打开如图 11-27 所示的“备份时间轴”对话框，该对话框可让你执行到特定时间点的还原。

![](img/59f8a99a90772f125fba7c8bc5614a94_532_0.png)

**图 11-27** 还原时间轴

- 4. 在如图 11-28 所示的“选项”页上，你可以选择是否覆盖现有数据库、是否保留复制设置，以及是否将还原的数据库设置为 RESTRICTED_USER 模式。你可以使用“恢复状态”下拉菜单从以下选项中进行选择：

  - **使用 NORECOVERY 还原** 这将使数据库恢复到正常操作。
  - **使用 RECOVERY 还原** 数据库已恢复但无法访问。此模式用于在镜像集中将数据库放置在镜像上。当你选择使用 NORECOVERY 选项时，可以将进一步的事务日志备份应用到数据库。
  - **使用 STANDBY 还原** 数据库已恢复但保持只读模式。可以应用其他事务日志备份，但具有适当权限的用户可以查询数据库以验证数据的完整性。

如果尚未对数据库进行尾部日志备份，此选项也将可用。你还可以选择关闭到数据库的现有连接，因为如果存在活动连接，则无法对数据库执行还原操作。

![](img/59f8a99a90772f125fba7c8bc5614a94_533_0.png)

**图 11-28** 还原选项

## 快速检查

- 如果当前正在运行使用完整恢复模式的数据库，在尝试还原操作之前应采取什么步骤？

## 快速检查答案

- 应在尝试还原操作之前执行尾部日志备份。

## 执行文件还原

如果数据库包含多个文件或文件组且使用完整或大量日志恢复模式，则可以执行文件还原而不是完整还原。如果托管特定文件的卷发生故障或文件损坏，但数据库使用的其他文件没有任何问题，则可能会执行文件还原。SQL Server 2012 的所有版本都支持脱机文件还原。脱机文件还原是在数据库联机时执行的。

SQL Server 2012 Enterprise 版支持联机文件还原。联机文件还原允许你还原辅助文件组中的文件，前提是主文件组处于联机状态。

### 注意：脱机和联机文件还原

在执行脱机文件还原之前，必须先进行尾部日志备份。对于联机文件还原，必须在执行文件还原后进行日志备份，因为这使得已恢复的文件能够与数据库的其余部分保持一致状态。

可以通过执行以下步骤来执行文件还原：

- 1. 如果可能，请对要执行文件还原的数据库进行尾部日志备份。如果无法进行尾部日志备份，则需要执行完整数据库还原。
- 2. 从包含该文件的最新备份还原损坏的文件。无论是否执行过完整备份或文件备份，都可以独立执行文件还原。
- 3. 还原针对该文件执行的任何差异备份。
- 4. 按顺序还原自该文件最近的差异、完整或文件备份以来的所有事务日志。

### 更多信息：文件还原

你可以在 http://msdn.microsoft.com/en-us/library/ms190710.aspx 上了解有关文件还原的更多信息。

## 执行页还原

可以使用页还原来修复运行正常的数据库中少量损坏的页。与执行其他类型的还原相比，执行页级恢复可能更快。如果数据库文件不断出现页损坏，则托管该文件的卷可能存在故障。

在以下条件下可以执行页还原：

- 仅可在使用完整或大量日志恢复模式的数据库上执行页还原。
- 只能在读/写文件组上执行页还原。
- 只能还原数据库页。不能还原事务日志、全文目录、数据库启动页或文件启动页中的页。
- SQL Server 2012 Enterprise 版支持联机页还原。SQL Server 2012 的所有版本都支持脱机页还原。

若要使用 SQL Server Management Studio 还原页，请执行以下步骤：

- 1. 右键单击要对其执行页还原的数据库。单击“任务”，单击“还原”，然后单击“页”。
- 2. 在如图 11-29 所示的“还原页”对话框中，单击“检查数据库页”以定位所选数据库中的所有损坏页。单击“确定”以还原检测为损坏的页。

![](img/59f8a99a90772f125fba7c8bc5614a94_535_0.png)

**图 11-29** 还原损坏的页

如果你拥有托管页的文件的文件 ID 和要还原的页的页 ID，可以使用 RESTORE DATABASE 语句执行页还原操作。例如，HOVERCRAFT 数据库中文件 beta_file 的页 42、81 和 1023 损坏。beta_file 的 ID 为 2，并且你已对名为 beta_file_backup 的 beta_file 进行了备份。要恢复所需页，请发出以下语句：

```
RESTORE DATABASE HOVERCRAFT PAGE = '2:42, 2:81, 2:1023' FROM beta_file_backup WITH NORECOVERY;
```

执行此步骤后，使用 NORECOVERY 选项还原文件备份后所取的任何事务日志。然后执行新的日志备份。通过使用 RECOVERY 选项还原新创建的日志备份来完成操作。

### 更多信息：还原页

你可以在 http://msdn.microsoft.com/en-us/library/ms175168.aspx 上了解有关还原页的更多信息。




AlwaysOn 可用性组和数据库镜像支持自动页面修复。在 AlwaysOn 可用性组中，如果错误发生在主数据库上，主数据库会向所有辅助数据库广播请求，并从最先响应的辅助数据库中检索页面。您可以通过以下方式验证自动页面修复的状态：

- AlwaysOn 可用性组 查询 sys.dm_hadr_auto_page_repair 动态管理视图。
- 数据库镜像 查询 sys.dm_db_mirroring_auto_page_repair 动态管理视图。

更多信息 自动页面修复 您可以在 http://msdn.microsoft.com/en-us/library/bb677167.aspx 上了解有关自动页面修复的更多信息。

## 还原受透明数据加密保护的数据库

只要您有权访问证书和私钥，就可以还原使用透明数据加密 (TDE) 的数据库。在规划受 TDE 保护的数据库的备份时，请将用于创建数据库加密密钥 (DEK) 的证书和数据库加密密钥纳入您的备份方案。

在执行还原之前，如果用于创建 DEK 的证书不存在，则必须使用原始证书的备份重新创建此证书。您可以通过使用带有 FROM FILE 选项的 CREATE CERTIFICATE 语句来完成此操作。证书出现在服务器上后，您可以还原加密数据库。

更多信息 还原受 TDE 保护的数据库 您可以在 http://msdn.microsoft.com/en-us/library/bb934049.aspx 上了解有关还原受 TDE 保护的数据库的更多信息。

## 还原系统数据库

您可以使用还原用户数据库时所用的相同过程来还原 model 和 msdb 数据库。由于这些数据库默认不使用完整恢复模型，因此您无需担心使用这些数据库还原事务日志备份。由于 tempdb 系统数据库在每次启动数据库引擎时都会重新创建，因此无需还原此系统数据库。

master 数据库更为复杂，因为损坏的 master 数据库可能会阻止数据库引擎启动。如果您可以以单用户模式启动数据库引擎，则可以使用以下语句从备份还原 master 数据库：

```
RESTORE DATABASE master from <backup_device> WITH REPLACE
```

**更多信息 还原系统数据库**
您可以在 http://msdn.microsoft.com/en-us/library/ms191909.aspx 上了解有关还原系统数据库的更多信息。

如果数据库引擎无法启动，您可以使用设置重新生成 master 数据库和其他系统数据库。由于重新生成操作也会重新生成 msdb 和 model 数据库，因此在数据库引擎成功启动后，可能需要还原这些数据库的更近期备份版本。

要重新生成系统数据库，请运行以下命令，最好从 setup.exe 可执行文件夹运行，该文件夹默认存储在以下位置：c:\\Program Files\\Microsoft SQL Server\\110\\Setup Bootstrap\\SQLServer2012\\setup.exe：

```
setup /q /ACTION=REBUILDDATABASE /INSTANCENAME=MSSQLSERVER
```

**更多信息 重新生成系统数据库**
您可以在 http://msdn.microsoft.com/en-us/library/dd207003.aspx 上了解有关重新生成系统数据库的更多信息。

## 还原复制的数据库

当您还原发布、分发或订阅数据库时，还必须在实例上还原 master 和 msdb 数据库。这可确保所有三个数据库在复制配置和设置方面保持一致。

**更多信息 备份复制的数据库**
您可以在 http://msdn.microsoft.com/en-us/library/ms151152.aspx 上了解有关备份复制的数据库的更多信息。

## 检查数据库状态

是否执行还原操作取决于数据库的当前状态。您可以使用以下语句检查数据库的状态：

```
SELECT databasepropertyex ( 'databasename' , 'Status' );
```

此语句的输出如下：

- ONLINE 数据库正常运行。
- OFFLINE 数据库已脱机。
- RESTORING 数据库正在还原过程中。
- RECOVERING 数据库正在恢复过程中，但不会响应查询。
- SUSPECT 恢复操作失败，数据库可能已损坏。
- EMERGENCY 数据库处于只读状态，仅 sysadmin 角色的成员可访问。

您可以使用以下语句检查哪些用户可以访问数据库：

```
SELECT databasepropertyex ( 'databasename', 'UserAccess' );
```

此语句的输出会告知您访问权限是否设置为：

- SINGLE_USER 仅 db_owner、dbcreator 或 sysadmin 角色的单个用户可以访问数据库。
- RESTRICTED_USER 仅 db_owner、dbcreator 和 sysadmin 角色的成员可以访问数据库。
- MULTI_USER 数据库可供多个用户访问。

您可以通过执行以下语句检查数据库是读/写还是只读：

```
SELECT databasepropertyex ( 'databasename', 'Updateability' );
```

> **更多信息 DATABASEPROPERTYEX**
> 
> 您可以在 http://msdn.microsoft.com/en-us/library/ms186823.aspx 上了解有关 DATABASEPROPERTYEX 函数的更多信息。

> **考试提示**
> 
> 使用完整恢复模式时，在尝试还原操作之前，请记住执行日尾备份。

## 实践 还原 AdventureWorks2012 数据库

在此实践中，您将对在 Lesson 2，“配置和维护备份策略”的实践中备份的 AdventureWorks2012 数据库执行还原操作。

### 练习 1 准备 AdventureWorks2012 数据库

在此练习中，您将通过删除没有依赖项的表来为还原操作准备 AdventureWorks2012 数据库。要完成此练习，请执行以下步骤：

1. 使用 Kim_Akers 用户帐户登录到 SQL-A 并打开 SQL Server Management Studio。
2. 记下系统时间。
3. 一分钟后，从 AdventureWorks2012 数据库中删除 Sales.ShoppingCartItem 表。

### 练习 2 还原 AdventureWorks2012 数据库

在此练习中，您将从 Lesson 2 结束时创建的备份还原数据，以还原 Sales.ShoppingCartItem 表。要完成此练习，请执行以下步骤：

1. 将 AdventureWorks2012 数据库还原到您在练习 1 的步骤 2 中记下的时间点。确保还原操作涉及自动执行的日尾备份。还要确保选择关闭目标数据库的现有连接。
2. 还原完成后，验证您在练习 1 的步骤 2 中删除的 Sales.ShoppingCartItem 表现在是否存在于数据库中。

## 课程摘要

- 仅完整备份策略使您只能还原到执行完整备份的时间点。
- 完整和差异备份策略使您可以还原到上次差异备份的时间点。
- 完整和事务日志策略，或完整、差异和事务日志策略使您可以还原到特定事务或时间点。
- 如果可能，在尝试还原操作之前，应对当前数据库执行日尾备份。
- RESTORE WITH RECOVERY 选项将数据库返回到正常操作。
- RESTORE WITH NORECOVERY 选项恢复数据库，但数据库无法访问。
- RESTORE WITH STANDBY 选项使数据库处于只读模式。
- 只有 SQL Server 2012 Enterprise 版支持联机文件和页面还原。
- 执行联机文件还原时，必须在执行文件还原和事务日志还原后执行备份，以确保数据库保持一致。
- 您可以使用 setup.exe 重新生成 master、msdb 和 model 数据库。




## 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案，以及每个答案选项正确或错误的解释。

- 1. 数据库已损坏。您将还原数据库，但在允许客户端查询和更新之前想要先检查它。您应该使用以下哪个还原选项？
- A. RESTORE WITH RECOVERY
- B. RESTORE WITH NORECOVERY
- C. RESTORE WITH STANDBY
- D. RESTORE WITH KEEP_REPLICATION

- 2. 您正在执行联机文件还原。此过程的最后一步是什么？
- A. 备份事务日志。
- B. 使用 STANDBY 还原最新的事务日志。
- C. 使用 RECOVERY 还原最新的事务日志。
- D. 使用 NORECOVERY 还原最新的事务日志。

- 3. 您每天上午 6 点执行完整数据库备份。差异备份在上午 10 点和下午 3 点执行。事务日志备份每半小时执行一次，但在执行完整或差异备份时除外。数据库文件和事务日志文件存储在同一卷上。托管数据库文件的卷在上午 10:15 失败。您更换了磁盘。执行还原操作时，您将使用以下哪些备份？（每个正确答案均为完整解决方案的一部分。全部选出。）
- A. 上午 6 点的完整备份
- B. 上午 10 点的差异备份
- C. 上午 9:30 的事务日志备份
- D. 上午 10:30 的事务日志备份

- 4. 您可以使用 setup.exe 命令重建以下哪些系统数据库？（每个正确答案均为完整解决方案。全部选出。）
- A. msdb
- B. model
- C. tempdb
- D. master

## 案例场景

在以下案例场景中，您将应用所学的有关 SQL Server Agent 和备份还原选项的知识。您可以在本章末尾的“答案”部分找到这些问题的答案。

### 案例场景 1：Contoso 的 SQL Server Agent

您正在 Contoso 配置自动化。在接下来的一周中，一名开发人员将对 Hovercraft 数据库执行维护。您配置了许多警报，这些警报会触发特定作业，并且不希望在对数据库执行维护期间运行这些作业。您还一直在调查定期运行 Windows PowerShell 脚本以执行系统维护任务。只有在 Transact-SQL 查询结果成功时，才应运行此 Windows PowerShell 脚本。最后，您希望在其他操作员不可用时联系您的同事 Kim。请记住这些事实，回答以下问题：

- 1. 如何确保 Windows PowerShell 脚本仅在 Transact-SQL 语句成功执行后运行？

- 2. 如何确保在接下来的一周内不触发警报，但在维护完成后可以触发？

- 3. 如何确保在其他操作员不可用时联系 Kim？

### 案例场景 2：Fabrikam 备份策略

您正在 Fabrikam 开发备份策略，该公司使用 AlwaysOn Availability Groups 作为高可用性解决方案。大量用户数据库托管在不是可用性组成员的服务器上。您有以下要求：

- 仅应针对 Victoria 可用性组的辅助实例执行备份。
- 您希望在每台服务器上创建名为 file_backup 的备份设备，该设备使用本地文件 e:\store\file_backup.bak。
- 您应能够对 Fabrikam 的任何用户数据库执行时间点恢复。

请记住这些事实，回答以下问题：

- 1. 您应发出哪个命令来配置 Victoria 可用性组，以便仅在适当的副本上执行备份？

- 2. 您应发出哪个命令来在每台服务器上创建适当的备份设备？

- 3. Fabrikam 的所有数据库应使用哪种恢复模型？

### 案例场景 3：Adatum 的恢复

您正在对多个 SQL Server 2012 服务器执行恢复，这些服务器遭受了严重的恶意软件感染，导致数据库损坏。您目前正在处理以下问题：

- SQL-SYD-A 服务器上的 master 数据库已损坏，您无法启动数据库引擎实例。
- 您想要确定 SYD-SQL-D 服务器上的 HOVERCRAFT 数据库是否处于紧急状态。
- NEPTUNE 数据库使用的四个文件中有一个已损坏。

请记住这些事实，回答以下问题：

- 1. 您将使用哪个命令来重建 SYD-SQL-A 上的系统数据库？
- 2. 您可以使用哪个 Transact-SQL 语句来检查 HOVERCRAFT 数据库的状态？
- 3. 在什么条件下，您可以对 NEPTUNE 数据库的损坏文件执行联机文件还原？

## 建议做法

为了帮助您成功掌握本章中介绍的考试目标，请完成以下任务。

### 管理 SQL Server Agent

在完成以下练习中的每个任务之前，请列出您将采取的步骤来完成任务。完成任务后，评估您预测必要步骤的准确性。

- **练习 1** 将 SQL-A 配置为主服务器，并将 SQL-A\ALTERNATE 配置为多服务器管理的目标。
- **练习 2** 配置 SQL Server Agent 错误日志，使其仅记录错误事件。错误日志不应记录警告或信息事件。

### 配置和维护备份策略

在完成以下练习中的每个任务之前，请列出您将采取的步骤来完成任务。完成任务后，评估您预测必要步骤的准确性。

- **练习 1** 在 c:\backups 文件夹中创建名为 `Backup_TDE` 的新备份设备。
- **练习 2** 在 SQL-A 的 ALTERNATE 实例上，创建名为 `HEXAGON` 的数据库，该数据库使用透明数据加密。将此数据库的完整备份执行到 Backup_TDE 设备。此外，备份与此数据库相关的证书和密钥。

### 还原数据库

在完成以下练习中的每个任务之前，请列出您将采取的步骤来完成任务。完成任务后，评估您预测必要步骤的准确性。

- **练习 1** 在 SQL-A 的默认实例上，使用您为支持 HEXAGON 数据库上的透明数据加密而创建的证书备份创建新证书。在 SQL-A 的默认实例上还原 HEXAGON 数据库。

- **练习 2** 使用 setup.exe 还原服务器 SQL-A 上 ALTERNATE 实例的系统数据库。

## 答案

本部分包含本章中课程复习问题的答案和案例场景的解决方案。

### 课程 1

- 1. 正确答案：D
- A. 错误：备份操作员可以备份和还原文件。此组成员身份无法解决所述问题。
- B. 错误：加密操作员可以执行特殊的加密操作。此组成员身份无法解决所述问题。
- C. 错误：此组的成员可以运行性能监视器。此组成员身份无法解决所述问题。
- D. 正确：必须将代理帐户添加到 Pre-Windows 2000 Compatible Access 组，以确保非本地管理员组成员的用户运行的作业能够正确运行。

- 2. 正确答案：A
- A. 正确：此角色为 Rooslan 提供适当的权限，而不提供对其他用户作业的权限。
- B. 错误：此角色使持有者能够查看其他用户作业的信息。
- C. 错误：此角色使持有者能够运行其他用户的作业。
- D. 错误：此角色使持有者能够执行任何 SQL Server Agent 作业相关任务。

- 3. 正确答案：A
- A. 正确：基于性能条件的警报可以确保触发作业。
- B. 错误：操作员是联系点。
- C. 错误：维护计划是一组预定义的维护任务。您可以计划维护计划，但它们不会直接由性能条件触发。
- D. 错误：代理是用于运行 SQL Server Agent 作业的一组凭据。

- 4. 正确答案：C
- A. 错误：操作员是联系点。
- B. 错误：警报可以触发作业，但不能在触发作业、通知操作员或将事件写入日志之外执行独立操作。





- C. 正确：你可以配置作业，根据计划执行一组独立的可执行任务。
- D. 错误：代理是用于运行 SQL Server Agent 作业的一组凭据。

## 第 2 课

- 1. 正确答案：D
- A. 错误：完整备份将捕获所需数据，但也会影响现有的还原序列。
- B. 错误：事务日志备份不会捕获所有所需数据，只捕获上次事务日志备份以来的事务日志数据。
- C. 错误：差异备份只捕获上次备份以来更改的数据。
- D. 正确：仅复制备份将捕获所有所需数据，而不会影响现有的还原序列。

- 2. 正确答案：C
- A. 错误：当你只想捕获上次完整备份以来更改的数据时，完整备份会捕获所有数据。
- B. 错误：事务日志备份只捕获上次事务日志备份以来更改的事务日志数据。
- C. 正确：差异备份捕获上次完整备份以来更改的所有数据。
- D. 错误：仅复制备份可以是事务日志或完整备份。它捕获数据库的完整副本或事务日志，而不会影响现有的备份序列。

- 3. 正确答案：C
- A. 错误：每次重新启动数据库引擎时，master 数据库都不会重新生成。你应该定期备份 master 数据库。
- B. 错误：每次重新启动数据库引擎时，msdb 数据库都不会重新生成。你应该定期备份 msdb 数据库。
- C. 正确：每次重新启动数据库引擎时，tempdb 数据库都会重新创建。
- D. 错误：每次重新启动数据库引擎时，model 数据库都不会重新生成。每当对其进行更改时，你都应该备份此数据库。

- 4. 正确答案：A
- A. 正确：备份在次要副本上进行，但如果主副本是唯一可用副本，也可以在主副本上进行。
- B. 错误：备份仅在次要副本上进行。
- C. 错误：备份仅在主副本上进行。
- D. 错误：任何副本首选项允许在任何副本上进行备份。

## 第 3 课

- 1. 正确答案：C
- A. 错误：RECOVERY 选项将数据库重新投入运行。
- B. 错误：使用 NORECOVERY 选项时，数据库将被还原但不可访问。
- C. 正确：RESTORE WITH STANDBY 将数据库置于只读状态，使 sysadmin 角色的成员能够检查数据的完整性。
- D. 错误：KEEP_REPLICATION 设置确保保留复制设置。这不能确保数据库仅对 sysadmin 角色的成员可访问。

- 2. 正确答案：A
- A. 正确：你必须进行事务日志备份才能完成联机文件还原，使数据库处于一致状态。
- B. 错误：你不需要使用 WITH STANDBY 选项还原最新的事务日志。执行联机文件恢复的最后一步是进行事务日志备份，使数据库处于一致状态。
- C. 错误：你不需要使用 WITH RECOVERY 选项还原最新的事务日志。执行联机文件恢复的最后一步是进行事务日志备份，使数据库处于一致状态。
- D. 错误：你不需要使用 WITH NORECOVERY 选项还原最新的事务日志。执行联机文件恢复的最后一步是进行事务日志备份，使数据库处于一致状态。

- 3. 正确答案：A 和 B
- A. 正确：你将在还原序列中使用上午 6 点的完整备份和上午 10 点的差异备份。
- B. 正确：你将在还原序列中使用上午 6 点的完整备份和上午 10 点的差异备份。
- C. 错误：你不会在还原序列中使用上午 9:30 的事务日志备份。上午 10 点差异备份的存在意味着不需要上午 9:30 的事务日志文件。
- D. 错误：你不会在还原序列中使用上午 10:30 的事务日志备份。承载数据库文件的卷在上午 10:15 失败，这意味着此日志备份不可用。

- 4. 正确答案：A、B 和 D
- A. 正确：你可以使用 setup.exe 重新生成 msdb 数据库。
- B. 正确：你可以使用 setup.exe 重新生成 model 数据库。
- C. 错误：tempdb 数据库在数据库引擎实例启动时创建。你不能使用 setup.exe 重新生成此数据库。
- D. 正确：你可以使用 setup.exe 重新生成 master 数据库。

## 案例场景 1

- 1. 你可以配置作业步骤，使下一步仅在第一步成功完成时才发生。
- 2. 禁用警报。必要时可以重新启用它们。在禁用期间，作业不会被触发。
- 3. 将 Kim 配置为故障安全操作员。

## 案例场景 2

- 1. 发出 ALTER AVAILABILITY GROUP [Victoria] SET (AUTOMATED_BACKUP_PREFERENCE = SECONDARY_ONLY); 命令。
- 2. 执行 EXEC sp_addumpdevice 'disk', 'file_backup', 'e:\\store\\file_backup.bak' 命令以创建相应的备份设备。
- 3. 所有数据库都需要使用完整恢复模型，以确保可以进行时间点恢复。

## 案例场景 3

- 1. 使用以下命令重新生成 SYD-SQL-A 默认实例上的系统数据库：
  setup /q /ACTION=REBUILDDATABASE /INSTANCENAME=MSSQLSERVER
- 2. 使用以下命令检查 HOVERCRAFT 数据库的当前状态：
  SELECT databasepropertyex ( 'HOVERCRAFT', 'Status');
- 3. 如果可以执行尾日志备份，主机实例正在运行 SQL Server 2012 Enterprise 版，且主文件组处于联机状态，则可以对 NEPTUNE 数据库中的损坏文件执行联机文件还原。

## 代码案例研究

你的现实世界经验让你有机会审查和维护代码。考试可能还会测试你在这方面的技能。为了帮助你准备，本章以代码案例研究的形式呈现多个场景。审查每个案例研究并回答问题。

## 案例研究 1

你正在开发配置 Litware2012 数据库所需的代码。该数据库将托管在 SQL Server 2012 实例上。目前，该实例的配置方式如下：

- 当前未启用 FILESTREAM。
- 不存在数据库主密钥。

```
01 USE [master]
02 GO
03 CREATE DATABASE [Litware2012]
04 GO
05 ALTER DATABASE [Litware2012] ADD FILEGROUP [Tertiary]
06 GO
07 ALTER DATABASE [Litware2012] ADD FILEGROUP [Quaternary]
08 GO
09 EXEC sp_configure filestream_access_level, 2
10 GO
11 RECONFIGURE
12 GO
13 ALTER DATABASE Litware2012 ADD FILEGROUP FileStreamFileGroup CONTAINS FILESTREAM;
14 GO
15 ALTER DATABASE Litware2012 ADD FILE (
16 NAME = FileStreamFile,
17 FILENAME = 'C:\FS\FTM')
18 TO FILEGROUP FileStreamFileGroup;
19 ALTER DATABASE Litware2012
20 SET FILESTREAM (NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = 'FTBLE');
21 USE [Litware2012]
22 CREATE TABLE DocStore as FileTable;
23 GO
24 sp_configure 'contained database authentication', 1;
25 GO
26 RECONFIGURE;
27 GO
28 USE [master]
29 ALTER DATABASE [Litware2012] SET CONTAINMENT = PARTIAL
30 GO
31 CREATE USER contained user WITH PASSWORD = 'Pa$$w0rd';
32 USE master;
33 GO
34 CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Pa$$w0rd';
35 GO
36 CREATE CERTIFICATE ServerCertificate WITH SUBJECT = 'Server Certificate';
37 GO
38 USE [LitWare2012];
39 GO
40 CREATE DATABASE ENCRYPTION KEY
41 WITH ALGORITHM = AES_128
42 ENCRYPTION BY SERVER CERTIFICATE ServerCertificate;
43 GO
44 ALTER DATABASE Litware2012
45 SET ENCRYPTION ON;
46 GO
```

## 问题

回答以下问题以测试你对本案例研究中信息的了解。根据需要参考代码示例。你可以在本章末尾的“答案”部分找到这些问题的答案，以及每个答案选项正确或错误的解释。

## 问题 1

在哪一行代码之前需要重新配置并重新启动 Microsoft SQL Server 服务？

- A. 01
- B. 03
- C. 13
- D. 09

## 问题 2

你将使用哪个工具在 SQL Server 服务上启用 FILESTREAM？

- A. SQL Server Management Studio
- B. SQL Server Installation Center
- C. SQL Server Configuration Manager
- D. SQL Server Profiler





### 问题 3

哪一行配置了实例，使其支持由没有相应实例登录名的数据库用户使用？

- A. 30
- B. 24
- C. 20
- D. 32

### 问题 4

你将使用哪个 Transact-SQL 语句来备份在第 35 行创建的数据库加密密钥？

- A. BACKUP MASTER KEY
- B. ALTER MASTER KEY
- C. DROP MASTER KEY
- D. CREATE MASTER KEY

### 问题 5

如果要将数据库加密密钥长度增加到 256 位，你将修改哪一行代码？

- A. 35
- B. 37
- C. 42
- D. 46

### 问题 6

在第 42 行进行以下哪项替换可为你提供最强的数据库加密密钥？

- A. WITH ALGORITHM = AES_128
- B. WITH ALGORITHM = AES_192
- C. WITH ALGORITHM = AES_256
- D. WITH ALGORITHM = TRIPLE_DES_3KEY

### 问题 7

此代码创建一个映射到文件系统上目录的表。你可以通过将文件复制到文件系统上的此目录来将文件添加到数据库。此表的名称是什么？

- A. FILESTREAM
- B. FTBLE
- C. FSTRM
- D. DocStore

### 问题 8

如果要为 Litware2012 数据库中的文件表选择不同的目录进行关联，你将修改哪一行代码？

- A. 20
- B. 22
- C. 30
- D. 17

### 问题 9

在执行哪一行代码后，你可以在 Litware2012 数据库中创建包含的用户？

- A. 24
- B. 09
- C. 30
- D. 35

### 问题 10

在案例研究中的所有代码执行完毕后，你可以使用以下哪个语句在 Litware2012 数据库中创建映射到 contoso\contained_user_b 用户的包含用户？

- A. CREATE USER contained_user_b WITH PASSWORD 'P@ssw0rd';
- B. CREATE LOGIN [contoso\contained_user_b];
- C. CREATE USER [contoso\contained_user_b] FOR LOGIN [contoso\contained_user_b];
- D. CREATE USER [contoso\contained_user_b];

### 问题 11

执行此语句后，以下哪些文件组与 Litware2012 数据库关联？（全部选出。）

- A. Tertiary
- B. Secondary
- C. DocStore
- D. FileStreamFileGroup

### 问题 12

你将使用以下哪个 Transact-SQL 语句来删除 Tertiary 文件组？

- A. ALTER DATABASE
- B. ALTER SCHEMA
- C. DROP DATABASE
- D. DROP SCHEMA

### 问题 13

在执行哪一行代码后，你可以创建使用包含身份验证的数据库？

- A. 24
- B. 09
- C. 30
- D. 35

### 问题 14

在执行案例研究中的代码后，你创建了一个名为 TailspinToys 的数据库。
必须执行以下哪些语句才能对该新数据库应用透明数据加密？（全部选出。）

- A. CREATE MASTER KEY
- B. CREATE CERTIFICATE
- C. CREATE DATABASE ENCRYPTION KEY
- D. ALTER DATABASE

### 问题 15

你将使用以下哪个 Transact-SQL 语句将名为 newfile.ndf 的文件添加到 c:\DBFILES 中的 Tertiary 文件组？

- A. ALTER DATABASE
- B. ALTER ENDPOINT
- C. ALTER SCHEMA
- D. ALTER TABLE

### 问题 16

在可以配置托管在实例上的数据库以使用 FILESTREAM 之前，必须执行哪个语句？

- A. 24
- B. 09
- C. 30
- D. 35

### 问题 17

如果要更改托管 FILESTREAM 文件的文件夹，你将修改哪一行代码？

- A. 22
- B. 30
- C. 17
- D. 20

### 问题 18

你将使用以下哪个语句将 Tertiary 文件组设置为只读？

- A. ALTER DATABASE
- B. ALTER ENDPOINT
- C. ALTER SCHEMA
- D. ALTER TABLE

### 问题 19

你已执行案例场景中提供的代码，但想要更改数据库主密钥密码。你将使用以下哪个语句来实现此目标？

- A. OPEN MASTER KEY
- B. ALTER MASTER KEY
- C. DROP MASTER KEY
- D. CLOSE MASTER KEY

### 问题 20

在针对实例执行哪一行代码后，可以创建服务器证书？

- A. 24
- B. 09
- C. 30
- D. 35

## 案例研究 2

你正在创建用户、登录名和角色以保护 AdventureWorks2012 数据库。考虑到这一点，你已开发出以下代码：

```
01 USE [master]
02 GO
03 CREATE LOGIN "CONTOSO\Account_Two" FROM WINDOWS;
04 CREATE LOGIN "CONTOSO\Group_Two" FROM WINDOWS;
05 CREATE LOGIN sql_user_a WITH PASSWORD = 'Pa$$w0rd';
06 CREATE CERTIFICATE Dan_Bacon
07 WITH SUBJECT = 'Dan Bacon certificate in master database',
08 EXPIRY_DATE = '01/01/2018';
09 CREATE LOGIN Dan_Bacon FROM CERTIFICATE Dan_Bacon;
10 CREATE ASYMMETRIC KEY sql_user_e WITH ALGORITHM = RSA_2048;
11 CREATE LOGIN sql_user_e FROM ASYMMETRIC KEY sql_user_e;
12 ALTER LOGIN sql_user_a DISABLE;
13 DENY CONNECT SQL TO [contoso\Account_Two];
14 ALTER SERVER ROLE serveradmin ADD MEMBER "contoso\Group_Two";
15 CREATE SERVER ROLE ModifyDatabases;
16 GRANT ALTER ANY DATABASE TO ModifyDatabases;
17 CREATE CREDENTIAL RemoteFTP WITH IDENTITY = 'FTP_Login', SECRET = 'Pa$$w0rd';
18 USE [AdventureWorks2012];
19 GO
20 CREATE USER "contoso\Group_Two" FOR LOGIN "contoso\Group_Two";
21 CREATE ROLE TableCreator AUTHORIZATION "contoso\administrator";
22 CREATE ROLE [Alpha-Role] AUTHORIZATION "contoso\administrator";
23 CREATE ROLE [Beta-Role] AUTHORIZATION "contoso\administrator";
24 GRANT CREATE TABLE TO TableCreator;
25 EXEC sp_addrolemember 'TableCreator', "contoso\Account_Two";
26 EXEC sp_addrolemember 'Alpha-Role', [Dan.Bacon]
27 GRANT INSERT ON [Person].[Address] TO [Alpha-Role]
28 DENY INSERT ON [Person].[Address] TO [Beta-Role]
```

### 问题

回答以下问题以测试你对本案例研究中信息的了解。根据需要参考代码示例。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个选项正确或错误的原因说明。

### 问题 1

在创建 Dan Bacon 帐户之前，必须执行哪个步骤？

- A. 启用包含的数据库身份验证。
- B. 执行 CREATE MASTER KEY 语句。
- C. 执行 CREATE CERTIFICATE 语句。
- D. 执行 CREATE DATABASE ENCRYPTION KEY 语句。

### 问题 2

在执行 CREATE ROLE TableCreator AUTHORIZATION "contoso\administrator" 语句之前，你必须做什么？（全部选出）

- A. 必须使用 CREATE USER "contoso\administrator" for LOGIN "contoso\administrator" 语句创建 "contoso\administrator" 用户。
- B. 必须使用 CREATE LOGIN "contoso\administrator" FROM WINDOWS 语句创建 "contoso\administrator" 登录名。
- C. 必须使用 CREATE LOGIN [Administrator] WITH PASSWORD 'P@ssw0rd' 语句创建 Administrator 登录名。
- D. 必须使用 CREATE USER [Administrator] for LOGIN [Administrator] 语句创建 Administrator 用户。

### 问题 3

在第 26 行将 Dan Bacon 添加到 Alpha-Role 角色之前，必须执行哪个步骤？

- A. 在 AdventureWorks2012 数据库中为 Dan Bacon 创建用户。
- B. 在 msdb 数据库中为 Dan Bacon 创建用户。
- C. 在 msdb 数据库中为 Dan Bacon 创建登录名。
- D. 在 AdventureWorks2012 数据库中为 Dan Bacon 创建登录名。

### 问题 4

你将使用哪个语句来启用 sql_user_a 登录名？

- A. ALTER LOGIN
- B. DROP LOGIN
- C. ALTER USER
- D. DROP USER

### 问题 5

如果要确保 Dan Bacon 在 2017 年 1 月 1 日之后无法进行身份验证，你将更改哪一行代码？

- A. 09
- B. 10
- C. 08
- D. 11

### 问题 6

哪个登录名使用非对称密钥进行身份验证？

- A. contoso\Account_Two
- B. sql_user_a
- C. sql_user_e
- D. Dan_Bacon

### 问题 7

执行案例研究代码后，以下哪些登录名是 TableCreator 角色的成员？

- A. contoso\Account_Two
- B. contoso\Group_Two
- C. sql_user_a
- D. Dan_Bacon

### 问题 8

执行案例研究代码后，以下哪个登录名被禁用？

- A. contoso\Account_Two
- B. sql_user_a
- C. sql_user_e
- D. Dan_Bacon

### 问题 9

执行代码后，你发现一个登录名被意外添加到了 serveradmin 角色。你将执行以下哪个 Transact-SQL 语句来纠正这种情况？

- A. sp_addrolemember
- B. DROP ROLE
- C. ALTER ROLE
- D. ALTER SERVER ROLE

### 问题 10

以下哪个登录名未被禁用，但被拒绝连接到实例的权限？

- A. contoso\Account_Two
- B. sql_user_a
- C. Dan_Bacon
- D. sql_user_e

### 问题 11

你发现分配给 FTP 凭据的密码不正确。你将修改案例研究代码中的哪一行来纠正此错误？

- A. 12
- B. 21
- C. 17
- D. 28

### 问题 12

运行案例研究代码后，你可以将 Active Directory 用户帐户添加到以下哪个 Active Directory 组以授予对实例的访问权限？

- A. Dan_Bacon
- B. Alpha-Role
- C. contoso\Group_Two
- D. Beta-Role





## 案例研究 3

你正在规划服务器级和数据库级审计的配置。考虑到这一点，你已准备好以下代码：

```
01 CREATE SERVER AUDIT [INSTANCE_AUDIT]
02 TO APPLICATION_LOG
03 WITH
04 ( QUEUE_DELAY = 1000
05 ,ON_FAILURE = SHUTDOWN
06 )
07 CREATE SERVER AUDIT SPECIFICATION [INSTANCE_SPEC]
08 FOR SERVER AUDIT [INSTANCE_AUDIT]
09 ADD (DATABASE_CHANGE_GROUP)
10 ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC]
11 ADD (DATABASE_LOGOUT_GROUP)
12 CREATE DATABASE AUDIT SPECIFICATION [DATABASE_SPEC]
13 FOR SERVER AUDIT [INSTANCE_AUDIT]
14 ADD (USER_CHANGE_PASSWORD_GROUP)
15 ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC]
16 ADD (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)
```

## 问题

回答以下问题以测试你对本案例研究中信息的了解。根据需要参考代码示例。你可以在本章末尾的“答案”部分找到这些问题的答案以及每个答案选项正确或错误的原因说明。

### 问题 13

执行案例研究代码后，你想将两个用户添加到 Beta-Role 角色中。以下哪些语句或存储过程可用于实现此目标？（全部适用。）

- A. ALTER ROLE
- B. sp_addrolemember
- C. CREATE ROLE
- D. ALTER SERVER ROLE

### 问题 14

你将使用哪个语句来修改 Modify_Databases 角色的成员资格？

- A. CREATE ROLE
- B. ALTER ROLE
- C. ALTER SERVER ROLE
- D. CREATE SERVER ROLE

### 问题 15

以下哪些安全主体可以添加到 Beta-Role 角色中？（全部适用。）

- A. TableCreator
- B. ModifyDatabases
- C. contoso\Account_Two
- D. sql_user_a

### 问题 16

以下哪些安全主体可以添加到 Modify_Databases 角色中？（全部适用。）

- A. sql_user_a
- B. TableCreator
- C. sql_user_e
- D. Beta-Role

### 问题 17

你将使用以下哪个语句将 ALTER ANY LOGIN 语句分配给 Modify_Databases 角色？

- A. ALTER SERVER ROLE
- B. GRANT
- C. DENY
- D. REVOKE

### 问题 18

你想删除分配给 Beta-Role 角色在第 28 行上的 DENY INSERT ON 权限。你将使用哪个语句来实现此目标？

- A. ALTER ROLE
- B. GRANT
- C. DENY
- D. REVOKE

### 问题 19

你已使用 CREATE SERVER ROLE 语句创建了一个名为 Role_Beta 的新角色。该角色的成员应能够解锁被锁定的 SQL Server 登录名。你将使用以下哪个语句来分配适当的权限？

- A. GRANT ALTER ANY CREDENTIAL TO Role_Beta
- B. GRANT ALTER ANY LOGIN TO Role_Beta
- C. DENY ALTER ANY CREDENTIAL TO Role_Beta
- D. REVOKE ALTER ANY CREDENTIAL TO Role_Beta

### 问题 20

你想创建一个数据库角色，使用户能够查看表中的数据，但不能修改该数据、删除该数据或插入新数据。你应该将以下哪个数据库级权限分配给该数据库角色在表上？

- A. ALTER
- B. SELECT
- C. INSERT
- D. DELETE

### 问题 1

如果你希望事件写入安全日志，你将更改哪一行代码？

- A. 04
- B. 02
- C. 05
- D. 01

### 问题 2

如果你为 SQL Server 服务帐户使用域帐户，则在配置审计事件以写入安全日志之前，必须确保以下哪些内容？（全部适用。）

- A. 将服务帐户添加到“生成安全审计”策略中。
- B. 为成功和失败配置“审计权限使用”策略。
- C. 为成功和失败配置“审计对象访问”策略。
- D. 将服务帐户添加到“管理审计和安全日志”策略中。

### 问题 3

执行案例研究代码后，你确定要在实例级别审计备份和还原操作。你将执行以下哪个语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### 问题 4

你执行了案例研究代码中的语句。然后你确定不想审计包含数据库上的密码更改事件。你应该执行以下哪个 Transact-SQL 语句来修改相应的审计规范，以便不再审计这些事件？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### 问题 5

如果你想增加审计操作必须处理之前经过的时间量，你将修改哪一行代码？

- A. 04
- B. 02
- C. 05
- D. 01

### 问题 6

你启动 SQL Server Management Studio，连接到一个实例，并运行案例研究代码。数据库审计规范是在哪个数据库中创建的？

- A. master
- B. model
- C. msdb
- D. tempdb

### 问题 7

执行案例研究代码中的语句后，你想在数据库级别配置其他审计。具体来说，你想审计对审计设置的更改。你将执行以下哪个语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### 问题 8

你想审计特定数据库上 DBCC 命令的使用。你应该将以下哪个审计操作组添加到数据库审计规范中？

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

### 问题 9

你运行了案例研究代码中的语句。查看审计日志后，你确定不再想审计包含数据库用户的注销事件。你应该执行以下哪个语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### 问题 10

数据库引擎实例配置为在审计失败时关闭。恢复涉及以特殊模式启动数据库引擎实例。你希望在审计失败时允许数据库引擎实例继续运行。你将更改案例研究代码中的哪一行代码来实现此目标？

- A. 04
- B. 02
- C. 05
- D. 01

### 问题 11

你想审计特定数据库的数据库所有权更改。你应该将以下哪个审计操作组添加到数据库审计规范中？

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

### 问题 12

你配置服务器审计规范以包含 DATABASE_PRINCIPAL_CHANGE_GROUP 审计操作组。由于在数据库审计规范中包含此审计操作组，将记录以下哪些事件？（全部适用。）

- A. 使用 CREATE LOGIN 语句
- B. 使用 CREATE USER 语句
- C. 使用 CREATE SERVER ROLE 语句
- D. 使用 CREATE ROLE 语句

### 问题 13

你执行案例研究代码。查看审计日志后，你确定不再想审计数据库创建、修改或删除事件。你将执行以下哪个语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### 问题 14

执行案例研究代码中的语句后，你想在实例级别配置其他审计。你想跟踪对审计设置所做的更改。你将执行以下哪个语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)





- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### 问题 15

您已在数据库上启用了包含的身份验证。您想跟踪数据库用户的失败登录。为了实现此目标，应将以下哪个审计操作组添加到现有的数据库审计规范中？

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

### 问题 16

您想跟踪固定服务器角色成员身份的更改。作为服务器审计规范的一部分，应配置以下哪个审计操作组？

- A. DATABASE_ROLE_MEMBER_CHANGE_GROUP
- B. SERVER_ROLE_MEMBER_CHANGE_GROUP
- C. SERVER_PRINCIPAL_CHANGE_GROUP
- D. DATABASE_PRINCIPAL_CHANGE_GROUP

### 问题 17

您将服务器审计规范配置为包含 SERVER_PRINCIPAL_CHANGE_GROUP 审计操作组。由于在服务器审计规范中包含了此审计操作组，将记录以下哪些事件？（全部适用的。）

- A. 使用 CREATE LOGIN 语句
- B. 使用 CREATE USER 语句
- C. 使用 CREATE SERVER ROLE 语句
- D. 使用 CREATE ROLE 语句

### 问题 18

您执行了案例研究代码。在审查审计日志后，您确定不再想要审计成功的包含数据库用户身份验证。应执行以下哪个语句来修改 SQL Server 审计，以便不再审计这些事件？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### 问题 19

您在托管 200 个数据库的实例上执行案例研究代码中的语句。您想要审计其中一些（但不是全部）数据库的备份和还原操作。应执行以下哪个 Transact-SQL 语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### 问题 20

您想要确保记录数据库对象所有权的更改。应将以下哪个审计操作组添加到数据库审计规范中以实现此目标？

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

## 案例研究 4

您正在配置将为组织新部署的数据库实例配置选项的 Transact-SQL 代码。代码如下：

```sql
01 EXEC sys.sp_configure 'show advanced options', 1;
02 GO
03 RECONFIGURE;
04 GO
05 EXEC sys.sp_configure 'min server memory', 1024;
06 GO
07 EXEC sys.sp_configure 'max server memory', 4096;
08 GO
09 sp_configure 'fill factor', 90;
10 GO
11 RECONFIGURE;
12 GO
13 USE [master]
14 GO
15 ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
16 GO
17 sp_configure 'Database Mail XPs', 1;
18 GO
19 RECONFIGURE;
20 GO
21 EXECUTE msdb.dbo.sysmail_add_account_sp
22 @account_name = 'Litware2012 Administrator',
23 @email_address = 'litware2012@contoso.com',
24 @mailserver_name = 'smtp.contoso.com' ;
25 EXECUTE msdb.dbo.sysmail_add_profile_sp
26 @profile_name = 'Litware2012 Mail Profile',
27 @description = 'Profile used for administrative mail.' ;
28 EXECUTE msdb.dbo.sysmail_add_accountprofile_sp
29 @profile_name = 'Litware2012 Mail Profile',
30 @account_name = 'Litware2012 Administrator',
31 @sequence_number = 1 ;
32 EXECUTE msdb.dbo.sysmail_add_principalprofile_sp
33 @profile_name = 'Litware2012 Mail Profile',
34 @principal_id = 0,
35 @is_default = 1;
36 EXECUTE msdb.dbo.sp_set_sqlagent_properties @email_save_in_sent_folder=1,
37 @databasemail_profile='Litware2012 Mail Profile',
38 @use_database_mail=1;
```

### 问题

回答以下问题以测试您对本案例研究中信息的了解。根据需要参考代码示例。这些问题的答案以及每个选项正确或错误的原因解释，可在本章末尾的“答案”部分中找到。

### 问题 1

如果要增加可用于实例的最大内存量，应更改哪一行代码？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 2

在执行案例研究代码的第 36 至 38 行之前，必须执行以下哪个步骤？

- A. 启动 SQL Server Browser 服务。
- B. 停止 SQL Server Agent 服务。
- C. 启动 SQL Server Agent 服务。
- D. 停止 SQL Server Browser 服务。

### 问题 3

您想要修改 Litware2012 Administrator 数据库邮件帐户使用的 SMTP 邮件服务器地址。应修改以下哪一行代码来实现此目标？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 4

如果要更改分配给实例的最小内存量，应修改哪一行代码？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 5

将与 sp_configure 存储过程一起使用的以下哪个配置选项，用于设置数据库引擎实例用于处理任务的处理器内核？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 6

如果要更改实例上将来创建的所有数据库的默认恢复模型，应修改哪一行代码？

- A. 15
- B. 17
- C. 09
- D. 38

### 问题 7

应修改哪一行代码以将主数据库邮件配置文件从公共更改为专用？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 8

如果要更改实例上索引使用的默认填充因子，应修改哪一行代码？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 9

将与 sp_configure 存储过程一起使用的以下哪个配置选项，用于设置实例级别自动检查点之间的最大时间？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 10

您想要确保特定标准选项存在于每个新创建的数据库中。应配置以下哪个系统数据库来实现此目标？

- A. master
- B. model
- C. msdb
- D. tempdb

### 问题 11

哪一行代码启用了数据库邮件？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 12

应修改哪一行代码以更改与 Litware2012 Administrator 数据库邮件帐户关联的电子邮件地址？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 13

您想要在通过案例研究代码配置的实例上默认禁用备份压缩。以下哪个与 sp_configure 存储过程一起使用的配置选项将使您能够实现此目标？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 14

您正在创建大量作业和警报。必须备份以下哪个系统数据库，以确保这些作业和警报的设置也得到备份？

- A. master
- B. msdb
- C. tempdb
- D. model

### 问题 15

之前的 DBA 配置了一个实例，使所有新数据库都配置为自动收缩以回收空间。您想要更改此选项。应将以下哪个选项与应用于 model 系统数据库的 ALTER DATABASE 语句一起配置？

- A. ALLOW_SNAPSHOT_ISOLATION
- B. ENCRYPTION
- C. AUTO_SHRINK
- D. AUTO_CLOSE

### 问题 16

您已创建大量登录名。应立即备份以下哪个系统数据库，以确保这些登录名也得到备份？

- A. master
- B. model





- C. msdb
- D. tempdb

## 问题 17

要更改 SQL Server Agent 使用的数据库邮件配置文件，应修改哪一行代码？

- A. 34
- B. 23
- C. 24
- D. 37

## 问题 18

你想要配置特定处理器核心来处理磁盘输入/输出（I/O）操作。为了实现此目标，应设置 sp_configure 存储过程的以下哪个配置选项？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

## 问题 19

你正在配置一个将托管安全数据库的实例。你已经在多个数据库上启用了透明数据加密，并希望确保所有未来的数据库都启用此选项。为了实现此目标，应发出以下哪个语句？

- A. ALTER DATABASE [tempdb] SET ENCRYPTION ON
- B. ALTER DATABASE [master] SET ENCRYPTION ON
- C. ALTER DATABASE [msdb] SET ENCRYPTION ON
- D. ALTER DATABASE [model] SET ENCRYPTION ON

## 问题 20

之前的数据库管理员配置了实例上的数据库，以便在最后一位用户关闭其连接时干净地关闭。这导致新用户连接时出现性能问题。为了确保即使当前没有用户连接，数据库也保持联机状态，应将以下哪个选项与 ALTER DATABASE 语句一起使用？

- A. ALLOW_SNAPSHOT_ISOLATION
- B. ENCRYPTION
- C. AUTO_SHRINK
- D. AUTO_CLOSE

本节包含本章中每个代码案例研究的问题答案。

## 案例研究 1

### 问题 1 正确答案：C

- **A.** 错误。在第 01 行之前无需重新配置并重启 SQL Server 服务。第一个无法在不重新配置并重启 SQL Server 服务的情况下执行的行是第 13 行。
- **B.** 错误。在发出 CREATE DATABASE 语句之前无需重新配置并重启 SQL Server 服务。
- **C.** 正确。FILESTREAM 必须在服务上启用，并且在第 13 行之前必须重启服务。
- **D.** 错误。在配置 FILESTREAM 访问级别之前无需重新配置并重启服务。

### 问题 2 正确答案：C

- **A.** 错误。无法使用 SQL Server Management Studio 在 SQL Server 服务上启用 FILESTREAM。可以使用 SQL Server Management Studio 配置实例上的 FILESTREAM，如在第 09 行所做，但还必须使用 SQL Server Configuration Manager 修改服务。
- **B.** 错误。无法使用 SQL Server Installation Center 在 SQL Server 服务上启用 FILESTREAM。
- **C.** 正确。使用 SQL Server Configuration Manager 在 SQL Server 服务上启用 FILESTREAM。
- **D.** 错误。无法使用 SQL Server Profiler 在 SQL Server 服务上启用 FILESTREAM。

### 问题 3 正确答案：B

- **A.** 错误。此行代码将数据库配置为使用包含身份验证，但未在实例级别启用包含身份验证。
- **B.** 正确。sp_configure 'contained database authentication', 1; 语句允许实例支持使用包含身份验证的数据库。
- **C.** 错误。第 20 行允许在 Litware2012 数据库中使用文件表。
- **D.** 错误。第 32 行创建使用包含身份验证的用户，但未在实例级别启用此功能。

### 问题 4 正确答案：A

- **A.** 正确。使用 BACKUP MASTER KEY 语句备份数据库主密钥。
- **B.** 错误。使用 ALTER MASTER KEY 语句修改数据库主密钥。不能使用此语句备份数据库主密钥。
- **C.** 错误。使用 DROP MASTER KEY 语句删除现有数据库主密钥。不能使用此语句备份数据库主密钥。
- **D.** 错误。使用 CREATE MASTER KEY 语句创建数据库主密钥。不能使用此语句备份数据库主密钥。

### 问题 5 正确答案：C

- **A.** 错误。第 35 行涉及数据库主密钥，而非数据库加密密钥。
- **B.** 错误。第 37 行涉及证书，而非数据库加密密钥。
- **C.** 正确。应修改第 42 行，通过将算法从 AES_128 更改为 AES_256 来增加数据库加密密钥长度。
- **D.** 错误。第 46 行在数据库上启用加密，但不允许配置数据库密钥长度。

### 问题 6 正确答案：C

- **A.** 错误。128 位 AES 密钥的加密强度不如 256 位 AES 密钥。
- **B.** 错误。192 位 AES 密钥的加密强度不如 256 位 AES 密钥。
- **C.** 正确。256 位 AES 密钥将提供最强的数据库加密密钥。
- **D.** 错误。由 TRIPLE_DES_3KEY 算法生成的密钥的加密强度不如由 AES_256 生成的密钥。

### 问题 7 正确答案：D

- **A.** 错误。使用文件表必须启用 FILESTREAM。
- **B.** 错误。第 20 行配置目录 FTBLE 以用于文件表操作。
- **C.** 错误。第 17 行配置 FILESTREAM 文件使用 FSTRM 目录。
- **D.** 正确。第 22 行创建名为 DocStore 的文件表。

### 问题 8 正确答案：A

- **A.** 正确。更改此行代码以选择与文件表关联的不同目录。
- **B.** 错误。此行创建名为 DocStore 的新文件表。
- **C.** 错误。此行将数据库配置为部分包含。
- **D.** 错误。此行配置用于 FILESTREAM 的目录，而非与文件表关联的目录。

### 问题 9 正确答案：C

- **A.** 错误。第 24 行允许数据库使用包含数据库身份验证，但直到第 30 行才将 Litware2012 数据库配置为支持包含身份验证。
- **B.** 错误。此行在实例级别启用 FILESTREAM；它不启用包含身份验证。
- **C.** 正确。第 30 行将 Litware2012 数据库配置为支持包含身份验证。
- **D.** 错误。第 35 行创建数据库加密密钥；它不将数据库配置为支持包含身份验证。

### 问题 10 正确答案：D

- **A.** 错误。此语句创建使用 SQL Server 身份验证而非数据库身份验证的包含用户。
- **B.** 错误。此语句创建登录名而非用户。
- **C.** 错误。此语句创建映射到登录名的普通非包含数据库用户。
- **D.** 正确。此语句创建映射到 contoso\contained_user_b Active Directory 帐户的包含用户。

### 问题 11 正确答案：A 和 D

- **A.** 正确。Tertiary 文件组在案例研究代码的第 5 行创建。
- **B.** 错误。案例研究代码中未创建名为 Secondary 的文件组。
- **C.** 错误。DocStore 是代码创建的表的名称，而非代码创建的文件组。
- **D.** 正确。FileStreamFileGroup 文件组在案例研究代码的第 13 行创建。

### 问题 12 正确答案：A

- **A.** 正确。使用带有 REMOVE FILE 选项的 ALTER DATABASE 语句删除文件组中的任何文件，然后使用 REMOVE FILEGROUP 选项删除文件组。
- **B.** 错误。不能使用 ALTER SCHEMA 语句删除文件组。
- **C.** 错误。不能使用 DROP DATABASE 语句删除文件组。
- **D.** 错误。不能使用 DROP SCHEMA 语句删除文件组。

### 问题 13 正确答案：A

- **A.** 正确。第 24 行允许创建使用包含身份验证的数据库。
- **B.** 错误。第 09 行配置实例以支持 FILESTREAM。
- **C.** 错误。第 30 行将 Litware2012 数据库配置为支持包含身份验证。第 24 行在实例级别启用此功能。
- **D.** 错误。第 35 行创建数据库加密密钥，这对于包含身份验证不是必需的。

### 问题 14 正确答案：C 和 D

- **A.** 错误。无需创建新的数据库主密钥，因为实例上已存在一个。
- **B.** 错误。无需创建新的服务器证书，因为在执行案例研究代码后已存在一个。
- **C.** 正确。在为 Tails pinToys 数据库启用透明数据加密之前，必须先为其创建数据库加密密钥。
- **D.** 正确。必须使用 ALTER DATABASE ... SET ENCRYPTION ON 语句为 Tails pinToys 数据库启用透明数据加密。

### 问题 15 正确答案：A

- **A.** 正确。使用 ALTER DATABASE [Litware2012] ADD FILE (NAME=[newfile.ndf], FILENAME=[c:\DBFILES\newfile.ndf]) TO FILEGROUP [Tertiary] 语句将文件添加到文件组。
- **B.** 错误。ALTER ENDPOINT 语句允许修改终结点的属性。不能使用此语句将文件添加到文件组。
- **C.** 错误。ALTER SCHEMA 语句允许更改架构的属性。不能使用此语句将文件添加到文件组。
- **D.** 错误。ALTER TABLE 语句允许更改表的属性。不能使用此语句将文件添加到文件组。

### 问题 16 正确答案：B

- **A.** 错误。此语句与包含数据库身份验证相关，与 FILESTREAM 无关。
- **B.** 正确。在配置单个数据库以使用 FILESTREAM 之前，必须在实例级别和 SQL Server 服务级别启用 FILESTREAM 访问。
- **C.** 错误。此语句将特定数据库配置为包含身份验证，与 FILESTREAM 无关。
- **D.** 错误。此语句创建数据库加密密钥，与 FILESTREAM 无关。




### 问题 17 正确答案：C

- A. 错误。此行创建名为 DocStore 的新文件表。
- B. 错误。此行将数据库配置为部分包含。
- C. 正确。此行指定托管 FILESTREAM 文件的文件夹。
- D. 错误。此行配置用于文件表的目录，而非 FILESTREAM。

### 问题 18 正确答案：A

- A. 正确。使用带有 MODIFY FILEGROUP 参数的 ALTER DATABASE 语句可将文件组设置为只读。
- B. 错误。ALTER ENDPOINT 语句可用于修改终结点的属性。不能使用此语句将文件组设置为只读。
- C. 错误。ALTER SCHEMA 语句可用于修改架构的属性。不能使用此语句将文件组设置为只读。
- D. 错误。ALTER TABLE 语句可用于修改表的属性。不能使用此语句将文件组设置为只读。

### 问题 19 正确答案：B

- A. 错误。在将加密数据库附加到新实例时使用此语句，但不能用于更改主密钥密码。
- B. 正确。使用 ALTER MASTER KEY 语句更改数据库主密钥的密码。
- C. 错误。此语句可用于删除数据库主密钥，但不能用于更改主密钥密码。
- D. 错误。此语句可用于在会话中关闭主密钥，但不能用于更改主密钥密码。

### 问题 20 正确答案：D

- A. 错误。第 24 行启用数据库身份验证；它不创建数据库主密钥。
- B. 错误。第 09 行在实例级别启用 FILESTREAM；它不创建数据库主密钥。
- C. 错误。第 30 行将 Litware2012 数据库配置为使用部分包含；它不创建数据库主密钥。
- D. 正确。只有在创建数据库主密钥后，才能创建证书。

## 案例研究 2

### 问题 1 正确答案：B

- A. 错误。包含的数据库身份验证允许没有登录名的用户帐户。必须创建或打开数据库主密钥。
- B. 正确。除非已存在主密钥，否则无法为用户身份验证创建证书。
- C. 错误。除非已存在主密钥，否则无法为用户身份验证创建证书。
- D. 错误。除非已存在主密钥，否则无法为用户身份验证创建证书。

### 问题 2 正确答案：A 和 B

- A. 正确。未为 contoso\administrator 创建登录名和数据库用户。必须先创建这些安全主体，才能执行 CREATE ROLE TableCreator AUTHORIZATION "contoso\administrator" 语句。
- B. 正确。未为 contoso\administrator 创建登录名和数据库用户。必须先创建这些安全主体，才能执行 CREATE ROLE TableCreator AUTHORIZATION "contoso\administrator" 语句。
- C. 错误。此语句创建 SQL 身份验证登录名，而非基于 Windows 帐户的登录名。
- D. 错误。此语句创建的数据库用户不使用语句中标识的安全主体的名称。

### 问题 3 正确答案：A

- A. 正确。在将该用户添加到数据库角色之前，必须先在 AdventureWorks2012 数据库中为 Dan_Bacon 登录名创建用户。
- B. 错误。必须在 AdventureWorks2012 数据库中为 Dan_Bacon 登录名创建用户。
- C. 错误。登录名在实例级别创建。必须在存在角色的 AdventureWorks2012 数据库中创建用户。
- D. 错误。登录名在实例级别创建。必须在存在角色的 AdventureWorks2012 数据库中创建用户。

### 问题 4 正确答案：A

- A. 正确。使用 ALTER LOGIN 语句锁定、解锁、启用或禁用登录名。
- B. 错误。DROP LOGIN 语句可用于删除登录名。不能使用此语句启用已禁用的登录名。
- C. 错误。ALTER USER 语句可用于修改用户，但不能修改登录名。不能使用此语句启用已禁用的登录名。
- D. 错误。DROP USER 语句可用于删除用户。不能使用此语句启用已禁用的登录名。

### 问题 5 正确答案：C

- A. 错误。Dan_Bacon 登录名的过期时间由第 08 行配置的证书的过期日期决定。
- B. 错误。第 10 行创建的非对称密钥与 Dan_Bacon 登录名的过期无关。
- C. 正确。修改第 08 行可更改与 Dan_Bacon 登录名关联的证书的过期日期。
- D. 错误。第 11 行创建的登录名与 Dan_Bacon 登录名的过期无关。

### 问题 6 正确答案：C

- A. 错误。此帐户使用 Active Directory 用户帐户进行身份验证。
- B. 错误。此帐户使用 SQL Server 身份验证进行身份验证。
- C. 正确。此帐户使用非对称密钥进行身份验证。
- D. 错误。此帐户使用证书进行身份验证。

### 问题 7 正确答案：A

- A. 正确。contoso\Account_Two 登录名在第 25 行被添加到 TableCreator 角色。
- B. 错误。执行案例研究代码后，contoso\Group_Two 登录名不是 TableCreator 角色的成员。
- C. 错误。执行案例研究代码后，sql_user_a 登录名不是 TableCreator 角色的成员。
- D. 错误。执行案例研究代码后，Dan_Bacon 登录名不是 TableCreator 角色的成员。

### 问题 8 正确答案：B

- A. 错误。案例研究代码未禁用登录名 contoso\Account_Two。
- B. 正确。第 12 行禁用登录名 sql_user_a。
- C. 错误。案例研究代码未禁用登录名 sql_user_e。
- D. 错误。案例研究代码未禁用登录名 Dan_Bacon。

### 问题 9 正确答案：B

- A. 错误。sp_addrolemember 存储过程可用于将用户添加到角色。不能使用此存储过程从角色中删除登录名。
- B. 错误。DROP ROLE 语句可用于删除灵活的数据库角色。不能使用此语句从角色中删除登录名。
- C. 错误。ALTER ROLE 语句可用于修改数据库角色的成员身份，但不允许从服务器角色中删除登录名。
- D. 正确。可以使用带有 DROP 选项的 ALTER ROLE 语句从角色中删除登录名。

### 问题 10 正确答案：A

- A. 正确。第 13 行将 DENY CONNECT 权限应用于 contoso\Account_Two 登录名。
- B. 错误。尽管第 12 行禁用了 sql_user_a 帐户，但问题询问的是哪个登录名未被禁用但被拒绝连接到实例的权限。
- C. 错误。Dan_Bacon 登录名未被拒绝连接到实例的权限。
- D. 错误。sql_user_e 登录名未被拒绝连接到实例的权限。

### 问题 11 正确答案：C

- A. 错误。第 12 行禁用 sql_user_a 登录名。修改此行无法更改案例研究代码中分配给 FTP_LOGIN 凭据的密码。
- B. 错误。第 21 行创建 TableCreator 角色。修改此行无法更改案例研究代码中分配给 FTP_LOGIN 凭据的密码。
- C. 正确。应修改案例研究代码中的第 17 行，以更改分配给 FTP_LOGIN 凭据的密码。
- D. 错误。第 28 行在 Person.Address 表上应用 DENY INSERT 权限。修改此行无法更改案例研究代码中分配给 FTP_LOGIN 凭据的密码。

### 问题 12 正确答案：C

- A. 错误。Dan_Bacon 登录名使用证书进行身份验证。不能向此登录名添加 Active Directory 用户帐户。
- B. 错误。不能直接将 Active Directory 用户帐户添加到数据库角色。
- C. 正确。在案例研究代码第 04 行为 contoso\Group_Two 创建登录名后，可以通过将这些帐户添加到 Group_Two 安全组，通过此登录名向其他 Active Directory 用户帐户授予访问权限。
- D. 错误。不能直接将 Active Directory 用户帐户添加到数据库角色。

### 问题 13 正确答案：A 和 B

- A. 正确。可以使用 ALTER ROLE 语句将用户添加到数据库角色。
- B. 正确。可以使用 sp_addrolemember 存储过程将用户添加到数据库角色。
- C. 错误。CREATE ROLE 语句可用于创建数据库角色。不能使用此语句修改数据库级角色的成员身份。



D. 错误。ALTER SERVER ROLE 语句允许你修改服务器角色的成员身份。你不能使用此语句修改数据库级角色的成员身份。

### QUESTION 14 正确答案：C

- A. 错误。你使用 CREATE ROLE 语句创建新的数据库角色。你不能使用此语句修改现有服务器级角色的成员身份。
- B. 错误。你使用 ALTER SERVER ROLE 语句修改数据库角色的成员身份。你不能使用此语句修改现有服务器级角色的成员身份。
- C. 正确。你使用 ALTER SERVER ROLE 语句修改现有服务器级角色的成员身份。
- D. 错误。你使用 CREATE SERVER ROLE 语句创建新的服务器级角色。你不能使用此语句修改现有服务器级角色的成员身份。

### QUESTION 15 正确答案：A 和 B

- A. 正确。你可以将灵活数据库角色添加到另一个灵活数据库角色。
- B. 正确。你可以将灵活数据库角色添加到另一个灵活数据库角色。
- C. 错误。AdventureWorks2012 数据库中没有映射到 contoso\Account_Two 登录名的用户。
- D. 错误。AdventureWorks2012 数据库中没有映射到 sql_user_a 登录名的用户。

### QUESTION 16 正确答案：A 和 C

- A. 正确。你可以将服务器登录名添加到数据库级角色。
- B. 错误。你不能将数据库级角色添加到服务器级角色。
- C. 正确。你可以将服务器登录名添加到数据库级角色。
- D. 错误。你不能将数据库级角色添加到服务器级角色。

### QUESTION 17 正确答案：B

- A. 错误。使用 ALTER SERVER ROLE 语句修改服务器角色的成员身份。
- B. 正确。使用 GRANT ALTER ANY LOGIN TO Modify_Databases 语句将此权限授予此服务器级角色。
- C. 错误。DENY 语句阻止使用特定权限。你必须使用 GRANT 语句。
- D. 错误。REVOKE 语句撤销现有权限。你必须使用 GRANT 语句。

### QUESTION 18 正确答案：D

- A. 错误。你使用 ALTER ROLE 语句修改角色的成员身份。你不能使用此语句撤销已分配的权限。
- B. 错误。你不能使用 GRANT 权限来撤销已分配的权限。
- C. 错误。你不能使用 DENY 语句来撤销已分配的权限。
- D. 正确。你使用 REVOKE 语句撤销已分配的权限。

### QUESTION 19 正确答案：B

- A. 错误。执行 GRANT ALTER ANY CREDENTIAL 语句允许你修改凭据而非登录名。
- B. 正确。执行 GRANT ALTER ANY LOGIN 语句允许此角色的成员解锁被锁定的 SQL Server 登录名。
- C. 错误。执行 GRANT ALTER ANY LOGIN TO Role_Beta 语句允许该角色的成员解锁被锁定的 SQL Server 登录名。DENY ALTER ANY CREDENTIAL 语句阻止修改凭据。
- D. 错误。执行 GRANT ALTER ANY LOGIN TO Role_Beta 语句允许该角色的成员解锁被锁定的 SQL Server 登录名。REVOKE ALTER ANY CREDENTIAL 语句撤销修改凭据的能力。

### QUESTION 20 正确答案：B

- A. 错误。ALTER 权限允许在可保护对象中修改数据。
- B. 正确。SELECT 权限允许读取可保护对象（在此例中为表）上的数据，但不允许修改，该权限应用于该对象。
- C. 错误。INSERT 权限允许将数据插入可保护对象。
- D. 错误。DELETE 权限允许删除可保护对象。

## 案例研究 3

### QUESTION 1 正确答案：B

- A. 错误。第 04 行配置队列延迟。这是在必须处理审核操作之前可以经过的最大时间（以毫秒为单位）。
- B. 正确。第 02 行指定写入审核事件的位置。如果你希望将事件写入安全日志，则会修改此行。
- C. 错误。第 05 行确定如果无法写入审核事件时数据库引擎实例的处理方式。
- D. 错误。第 01 行指定服务器审核的名称。

### QUESTION 2 正确答案：A 和 C

- A. 正确。如果将安全日志用作 SQL Server 审核事件的目标，则必须将服务帐户添加到生成安全审核策略。
- B. 错误。使用 SQL Server 审核时，无需配置审核特权使用策略。
- C. 正确。配置 SQL Server 审核时，必须配置此策略。
- D. 错误。服务帐户不需要管理此日志；它只需要能够向此日志写入事件。你无需将服务帐户添加到此策略。

### QUESTION 3 正确答案：B

- A. 错误。ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] 语句配置实例级别审核更改的审核。
- B. 正确。ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] 语句配置实例级别备份和还原操作的审核。
- C. 错误。ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] 语句配置实例级别备份和还原操作的审核。
- D. 错误。ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] 语句配置数据库级别审核更改的审核。

### QUESTION 4 正确答案：B

- A. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库更改组审核操作类型。此审核操作组记录数据库的创建、修改和删除。
- B. 正确。此语句从 DATABASE_SPEC 审核规范中删除用户更改密码组审核操作类型。此审核操作组记录包含数据库上的密码更改事件。
- C. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库注销组审核操作类型。此审核操作组记录包含数据库用户的注销。
- D. 错误。此语句从 DATABASE_SPEC 审核规范中删除成功数据库身份验证组审核操作类型。此审核操作组记录包含数据库用户的成功登录。

### QUESTION 5 正确答案：A

- A. 正确。第 04 行配置队列延迟。这是在必须处理审核操作之前可以经过的最大时间（以毫秒为单位）。修改此行以实现你的目标。
- B. 错误。第 02 行指定写入审核事件的位置。如果你希望将事件写入安全日志，则会修改此行。
- C. 错误。第 05 行确定如果无法写入审核事件时数据库引擎实例的处理方式。
- D. 错误。第 01 行指定服务器审核的名称。

### QUESTION 6 正确答案：A

- A. 正确。案例研究代码未指定用于创建数据库审核规范的数据库。这意味着数据库审核规范将在 master 数据库中创建。
- B. 错误。因为未指定数据库，数据库审核规范在 master 数据库中创建。此数据库审核规范不会在 model 数据库中创建。
- C. 错误。因为未指定数据库，数据库审核规范在 master 数据库中创建。此数据库审核规范不会在 msdb 数据库中创建。
- D. 错误。因为未指定数据库，数据库审核规范在 master 数据库中创建。此数据库审核规范不会在 tempdb 数据库中创建。

### QUESTION 7 正确答案：D

- A. 错误。此语句配置实例级别审核更改的审核。
- B. 错误。此语句配置实例级别备份和还原操作的审核。
- C. 错误。此语句配置数据库级别备份和还原操作的审核。
- D. 正确。此语句配置数据库级别审核更改的审核。

### QUESTION 8 正确答案：C

- A. 错误。审核 FAILED_DATABASE_AUTHENTICATION_GROUP 操作组意味着记录失败的包含数据库用户登录。
- B. 错误。审核 DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库对象所有权的更改。
- C. 正确。审核 DBCC_GROUP 操作组意味着记录 DBCC 命令的使用。
- D. 错误。审核 DATABASE_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库所有权的更改。

### QUESTION 9 正确答案：C

- A. 错误。此语句从 INSTANCE_SPECIFIC 服务器审核规范中删除数据库更改组审核操作类型。此审核操作组记录数据库的创建、修改和删除。
- B. 错误。此语句从 DATABASE_SPEC 审核规范中删除用户更改密码组审核操作类型。此审核操作组记录包含数据库上的密码更改事件。



- C. 正确。此语句从 INSTANCE_SPECIFIC 服务器审核规范中删除数据库注销组审核操作类型。此审核操作组记录包含数据库用户的注销。
- D. 错误。此语句从 DATABASE_SPECIFIC 审核规范中删除成功数据库身份验证组审核操作类型。此审核操作组记录包含数据库用户的成功登录。

## QUESTION 10 正确答案：C

- A. 错误。第 04 行配置队列延迟。这是在必须处理审核操作之前可以经过的最长时间（以毫秒为单位）。
- B. 错误。第 02 行指定写入审核事件的时间。如果希望将事件写入安全日志或文件，则会修改此行。
- C. 正确。第 05 行确定如果无法写入审核事件，数据库引擎实例会发生什么情况。修改此行以确保在审核失败时数据库引擎实例不会关闭。
- D. 错误。第 01 行指定服务器审核的名称。

## QUESTION 11 正确答案：D

- A. 错误。审核 FAILED_DATABASE_AUTHENTICATION_GROUP 操作组意味着记录失败的包含数据库用户登录。
- B. 错误。审核 DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库对象所有权更改。
- C. 错误。审核 DBCC_GROUP 操作组意味着记录 DBCC 命令的使用。
- D. 正确。审核 DATABASE_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库所有权更改。

## QUESTION 12 正确答案：B 和 D

- A. 错误。CREATE LOGIN 语句创建登录名。登录名是服务器主体。
- B. 正确。CREATE USER 语句创建数据库用户，它是数据库主体。在数据库审核规范中包含 DATABASE_PRINCIPAL_CHANGE_GROUP 审核操作组可跟踪数据库角色的创建。
- C. 错误。CREATE SERVER ROLE 语句创建服务器角色。服务器角色是服务器主体。
- D. 正确。CREATE ROLE 语句创建数据库角色，它是数据库主体。在数据库审核规范中包含 DATABASE_PRINCIPAL_CHANGE_GROUP 审核操作组可跟踪数据库角色的创建。

## QUESTION 13 正确答案：A

- A. 正确。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库更改组审核操作类型。此审核操作组记录数据库的创建、修改和删除。
- B. 错误。此语句从 DATABASE_SPEC 审核规范中删除用户更改密码组审核操作类型。此审核操作组记录包含数据库上的密码更改事件。
- C. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库注销组审核操作类型。此审核操作组记录包含数据库用户的注销。
- D. 错误。此语句从 DATABASE_SPEC 审核规范中删除成功数据库身份验证组审核操作类型。此审核操作组记录包含数据库用户的成功登录。

## QUESTION 14 正确答案：A

- A. 正确。此语句配置实例级别审核更改的审核。
- B. 错误。此语句配置实例级别备份和还原操作的审核。
- C. 错误。此语句配置数据库级别备份和还原操作的审核。
- D. 错误。此语句配置数据库级别审核更改的审核。

## QUESTION 15 正确答案：A

- A. 正确。审核 FAILED_DATABASE_AUTHENTICATION_GROUP 操作组意味着记录失败的包含数据库用户登录。
- B. 错误。审核 DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库对象所有权更改。
- C. 错误。审核 DBCC_GROUP 操作组意味着记录 DBCC 命令的使用。
- D. 错误。审核 DATABASE_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库所有权更改。

## QUESTION 16 正确答案：B

- A. 错误。DATABASE_ROLE_MEMBER_CHANGE_GROUP 审核操作组可用于跟踪数据库角色的更改。
- B. 正确。SERVER_ROLE_MEMBER_CHANGE_GROUP 审核操作组可用于跟踪固定服务器角色的更改。
- C. 错误。SERVER_PRINCIPAL_CHANGE_GROUP 审核操作组可用于跟踪服务器主体的创建、修改和删除。
- D. 错误。DATABASE_PRINCIPAL_CHANGE_GROUP 审核操作组可用于跟踪数据库主体的创建、删除和修改。

## QUESTION 17 正确答案：A 和 C

- A. 正确。CREATE LOGIN 语句创建登录名。登录名是服务器主体，并在服务器审核规范中包含 SERVER_PRINCIPAL_CHANGE_GROUP 审核操作组来跟踪。
- B. 错误。CREATE ROLE 语句创建数据库用户，它是数据库主体而非服务器主体。
- C. 正确。CREATE SERVER ROLE 语句创建服务器角色。服务器角色是服务器主体，并在服务器审核规范中包含 SERVER_PRINCIPAL_CHANGE_GROUP 审核操作组来跟踪。
- D. 错误。CREATE ROLE 语句创建数据库角色，它是数据库主体而非服务器主体。

## QUESTION 18 正确答案：D

- A. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库更改组审核操作类型。此审核操作组记录数据库的创建、修改和删除。
- B. 错误。此语句从 DATABASE_SPEC 审核规范中删除用户更改密码组审核操作类型。此审核操作组记录包含数据库上的密码更改事件。
- C. 错误。此语句从 INSTANCE_SPEC 服务器审核规范中删除数据库注销组审核操作类型。此审核操作组记录包含数据库用户的注销。
- D. 正确。此语句从 DATABASE_SPEC 审核规范中删除成功数据库身份验证组审核操作类型。此审核操作组记录包含数据库用户的成功登录。

## QUESTION 19 正确答案：B

- A. 错误。此语句配置实例级别审核更改的审核。
- B. 正确。此语句配置数据库级别备份和还原操作的审核。
- C. 错误。此语句配置实例级别备份和还原操作的审核。
- D. 错误。此语句配置数据库级别审核更改的审核。

## QUESTION 20 正确答案：B

- A. 错误。审核 FAILED_DATABASE_AUTHENTICATION_GROUP 操作组意味着记录失败的包含数据库用户登录。
- B. 正确。审核 DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库对象所有权更改。
- C. 错误。审核 DBCC_GROUP 操作组意味着记录 DBCC 命令的使用。
- D. 错误。审核 DATABASE_OWNERSHIP_CHANGE_GROUP 操作组意味着记录数据库所有权更改。

## 案例研究 4

### QUESTION 1 正确答案：C

- A. 错误。此语句配置默认索引填充因子。不使用此选项来设置最大内存限制。
- B. 错误。此语句配置最小服务器内存。不使用此选项来设置最大内存限制。
- C. 正确。使用 'max server memory' 选项执行 sys.sp_configure 存储过程，以在实例上设置最大内存限制。
- D. 错误。此语句启用数据库邮件。不使用此选项来设置最大内存限制。

### QUESTION 2 正确答案：C

- A. 错误。执行这些代码行不需要 SQL Server Browser 服务正在运行。必须让 SQL Server Agent 服务正在运行才能执行第 36 到 38 行。
- B. 错误。必须让 SQL Server Agent 服务正在运行才能执行第 36 到 38 行，因此停止 SQL Server Agent 无法完成此任务。
- C. 正确。必须让 SQL Server Agent 服务正在运行才能执行第 36 到 38 行。
- D. 错误。执行这些代码行不需要 SQL Server Browser 服务已停止。必须让 SQL Server Agent 服务正在运行才能执行第 36 到 38 行。

### QUESTION 3 正确答案：C

- A. 错误。修改第 34 行以将主体配置文件配置为公共或私有。
- B. 错误。修改第 23 行以更改 Litware2012 Administrator 数据库邮件帐户的电子邮件地址。





- C. 正确。你修改第 24 行以更改 Litware2012 Administrator 数据库邮件帐户使用的 SMTP 邮件服务器地址。

- D. 错误。你修改第 37 行以更改 SQL Server Agent 使用的数据库邮件配置文件。

## QUESTION 4 正确答案：B

- A. 错误。该语句配置索引填充因子。

- B. 正确。该语句配置最小实例内存。

- C. 错误。该语句配置最大实例内存。

- D. 错误。该语句启用数据库邮件。

## QUESTION 5 正确答案：C

- A. 错误。使用备份压缩默认参数可以在实例上启用或禁用默认备份压缩。

- B. 错误。设置亲和性 I/O 掩码选项可让你配置数据库引擎实例用于输入/输出操作的处理器内核。

- C. 正确。设置亲和性掩码可让你配置数据库引擎实例用于处理任务的处理器内核。

- D. 错误。使用 sp_configure 存储过程设置恢复间隔参数可让你指定自动检查点创建之间的最大时间值。

## QUESTION 6 正确答案：A

- A. 正确。你将更改第 15 行以更改 model 数据库的默认恢复模型，该数据库用作所有新创建数据库的模板数据库。

- B. 错误。第 17 行启用数据库邮件；它不配置默认恢复模型。

- C. 错误。第 09 行配置默认索引填充因子；它不配置默认恢复模型。

- D. 错误。第 38 行配置 SQL Server Agent 使用数据库邮件发送通知；它不配置默认恢复模型。

## QUESTION 7 正确答案：A

- A. 正确。你修改第 34 行以将主配置文件配置为公共或私有。

- B. 错误。你修改第 23 行以更改 Litware2012 Administrator 数据库邮件帐户的电子邮件地址。

- C. 错误。你修改第 24 行以更改 Litware2012 Administrator 数据库邮件帐户使用的 SMTP 邮件服务器地址。

- D. 错误。你修改第 37 行以更改 SQL Server Agent 使用的数据库邮件配置文件。

## QUESTION 8 正确答案：A

- A. 正确。该语句配置默认索引填充因子。

- B. 错误。该语句配置最小实例内存。

- C. 错误。该语句配置最大实例内存。

- D. 错误。该语句启用数据库邮件。

## QUESTION 9 正确答案：D

- A. 错误。备份压缩默认参数可让你在实例上启用或禁用默认备份压缩。

- B. 错误。设置亲和性 I/O 掩码选项可让你配置数据库引擎实例用于输入/输出操作的处理器内核。

- C. 错误。设置亲和性掩码可让你配置数据库引擎实例用于处理任务的处理器内核。

- D. 正确。使用 sp_configure 存储过程设置恢复间隔参数可让你指定自动检查点创建之间的最大时间值。

## QUESTION 10 正确答案：B

- A. 错误。master 数据库存储实例的所有系统级信息。

- B. 正确。model 数据库用作所有新数据库的模板数据库。

- C. 错误。SQL Server Agent 使用 msdb 系统数据库来计划作业和警报。

- D. 错误。tempdb 系统数据库存储临时对象；在数据库引擎重新启动时会重新生成它。

## QUESTION 11 正确答案：D

- A. 错误。该语句配置默认索引填充因子。

- B. 错误。该语句配置可用于实例的最小内存量。

- C. 错误。该语句配置可用于实例的最大内存量。

- D. 正确。EXEC sys.sp_configure 'Database Mail XPs', 1; 语句启用数据库邮件，尽管第 21 至 35 行使用帐户和主配置文件配置数据库邮件。

## QUESTION 12 正确答案：B

- A. 错误。你修改第 34 行以将主配置文件配置为公共或私有。

- B. 正确。你修改第 23 行以更改 Litware2012 Administrator 数据库邮件帐户的电子邮件地址。

- C. 错误。你修改第 24 行以更改 Litware2012 Administrator 数据库邮件帐户使用的 SMTP 邮件服务器地址。

- D. 错误。你修改第 37 行以更改 SQL Server Agent 使用的数据库邮件配置文件。

## QUESTION 13 正确答案：A

- A. 正确。你使用备份压缩默认参数在实例上启用或禁用默认备份压缩。

- B. 错误。设置亲和性 I/O 掩码选项可让你配置数据库引擎实例用于输入/输出操作的处理器内核。

- C. 错误。设置亲和性掩码可让你配置数据库引擎实例用于处理任务的处理器内核。

- D. 错误。使用 sp_configure 存储过程设置恢复间隔参数可让你指定自动检查点创建之间的最大时间值。

## QUESTION 14 正确答案：B

- A. 错误。master 数据库存储实例的所有系统级信息。

- B. 正确。此系统数据库由 SQL Server Agent 用于计划作业和警报。

- C. 错误。此系统数据库存储临时对象，并在数据库引擎重新启动时重新生成。

- D. 错误。此系统数据库用作所有新数据库的模板数据库。

## QUESTION 15 正确答案：C

- A. 错误。ALLOW_SNAPSHOT_ISOLATION 选项确定语句是否看到事务开始时存在的数据快照。

- B. 错误。ENCRYPTION 选项确定是否在启用透明数据加密的情况下创建新数据库。

- C. 正确。AUTO_SHRINK 选项确定是否在启用自动收缩选项的情况下创建新数据库。你将禁用此选项以实现你的目标。

- D. 错误。AUTO_CLOSE 选项确定当最后一个用户退出时数据库是否干净关闭。

## QUESTION 16 正确答案：A

- A. 正确。此系统数据库存储实例的所有系统级信息，包括登录信息。

- B. 错误。此系统数据库用作所有新数据库的模板。

- C. 错误。此系统数据库由 SQL Server Agent 用于计划作业和警报。

- D. 错误。此系统数据库存储临时对象。

## QUESTION 17 正确答案：D

- A. 错误。你修改第 34 行以将主配置文件配置为公共或私有。

- B. 错误。你修改第 23 行以更改 Litware2012 Administrator 数据库邮件帐户的电子邮件地址。

- C. 错误。你修改第 24 行以更改 Litware2012 Administrator 数据库邮件帐户使用的 SMTP 邮件服务器地址。

- D. 正确。你修改第 37 行以更改 SQL Server Agent 使用的数据库邮件配置文件。

## QUESTION 18 正确答案：B

- A. 错误。你使用备份压缩默认参数在实例上启用或禁用默认备份压缩。

- B. 正确。设置亲和性 I/O 掩码选项可让你配置数据库引擎实例用于输入/输出操作的处理器内核。

- C. 错误。设置亲和性掩码可让你配置数据库引擎实例用于处理任务的处理器内核。

- D. 错误。使用 sp_configure 存储过程设置恢复间隔参数可让你指定自动检查点创建之间的最大时间值。

## QUESTION 19 正确答案：D

- A. 错误。当你希望实例上的所有新数据库使用透明数据加密时，你会配置 model 而不是 tempdb 数据库。

- B. 错误。当你希望实例上的所有新数据库使用透明数据加密时，你会配置 model 而不是 master 数据库。

- C. 错误。当你希望实例上的所有新数据库使用透明数据加密时，你会配置 model 而不是 msdb 数据库。

- D. 正确。你使用 SET ENCRYPTION ON 选项配置 model 数据库，以使实例上的所有新数据库使用透明数据加密。




## 问题 20  正确答案：D

A. 不正确。ALLOW_SNAPSHOT_ISOLATION 选项确定语句是否查看事务启动时存在的数据快照。配置此选项无法帮助您实现目标。

B. 不正确。ENCRYPTION 选项确定数据库是否启用了透明数据加密。

C. 不正确。AUTO_SHRINK 选项确定数据库是否尝试自动收缩以回收空间。

D. 正确。AUTO_CLOSE 选项确定当最后一名用户退出时数据库是否干净关闭。您可以在每个数据库上配置此选项以实现目标。

## 索引

### 数字和符号

- % Disk Time 计数器，403–404
- % Privileged Time 计数器，406
- % Processor Time 计数器，372, 406, 452
- % Total Processor Time 计数器，406
- % User Time 计数器，406
- 32-bit time 计数器，406
- 64 位处理器规划安装，4
- Itanium 架构和，154
- 规划安装，4
- SQL Server 导入和导出向导，176
- 1205 错误，450
- 1204 跟踪标志，451
- 1222 跟踪标志，451

### A

- 访问控制列表 (ACLs)，27
- 帐户锁定持续时间设置 (组策略)，241
- 帐户锁定阈值设置 (组策略)，241
- ACID 属性 (数据库)，442
- ACLs (访问控制列表)，27
- 活动日志，451
- 活动监视器，389, 392, 452–453
- 添加计数器对话框，376
- 将数据库添加到可用性组向导，357, 361
- 添加发布服务器对话框，315
- 将副本添加到可用性组向导，361
- Add-RoleGroup cmdlet，332
- 调整进程内存配额策略，468
- ADMINISTER BULK OPERATIONS 权限，181
- Administrators 组
- Analysis Services 和，106–107
- SharePoint 和，114
- SQL Server Agent 帐户和，467, 482
- SQL Server 审核和，250
- SSRS 和，114
- SSRS 和，110

- 高级群集完成向导
- 群集磁盘选择页，337
- 群集网络配置页，338
- 群集节点配置页，336–337
- 群集角色配置页，337
- 数据库引擎配置页，338
- 准备安装页，338
- 服务器配置页，338
- 高级群集准备向导
- 关于，334–335
- 错误报告页，335
- 功能选择页，335
- 实例配置页，335
- 安装规则页，335
- 产品密钥页，335
- 准备安装页，335–336
- 服务器配置页，335
- 高级标识符对话框，330
- 代理，定义，300
- 警报属性对话框，316–317
- 警报
- 关于，471
- 其他信息，473
- 管理，471–473
- 练习，484
- 对齐索引，137
- ALLOCATION_UNIT 对象，443
- ALLOW_SNAPSHOT_ISOLATION 数据库选项，68
- ALTER ANY CONNECTION 权限，456
- ALTER ANY DATABASE 权限
- 数据库审核规范，260
- 分区表和索引，138
- 架构和，204
- ALTER ANY DATABASE 权限，138
- ALTER ANY LOGIN 权限，194
- ALTER ANY SERVER AUDIT 权限，258
- ALTER ANY USER 权限，209
- ALTER APPLICATION ROLE 语句，219
- ALTER AUTHORIZATION 语句，246
- ALTER AVAILABILITY GROUP 语句
- ADD LISTENER 选项，539
- AUTOMATED_BACKUP_PREFERENCE 选项，494
- AVAILABILITY_MODE 选项，348
- FAILOVER 选项，350
- FORCE_FAILOVER_ALLOW_DATA_LOSS 选项，351
- UPDATES 选项，349
- SECONDARY_ROLE 选项，352
- ALTER DATABASE 语句
- ADD FILE 选项，13, 488
- ADD FILEGROUP 选项，14, 126
- ADD LOG FILE 选项，141
- 配置数据库属性，128
- 减小文件大小，11
- 加密数据库，136
- 增大文件大小，10
- MODIFY FILE 选项，11, 141
- REMOVE FILE 选项，148
- SAFETY 选项，350
- SET AUTO_CLOSE 选项，70
- SET AUTO_SHRINK 选项，71
- SET CONTAINMENT 选项，130
- SET FILESTREAM 选项，121
- SET PARTNER FAILOVER 选项，291
- SET PARTNER FORCE_SERVICE_ALLOW_DATA_LOSS 选项，292
- SET PARTNER 选项，289
- SET RECOVERY 选项，70, 282, 490
- SET TARGET_RECOVERY_TIME 选项，495
- SET WITNESS 选项，290
- ALTER DATABASE AUDIT SPECIFICATION 语句，260-261
- ALTER ENDPOINT 语句
- 其他信息，246
- AUTHENTICATION 选项，245
- ENCRYPTION 选项，245
- STATE 选项，245
- ALTER INDEX 语句
- REBUILD 选项，432, 434-435
- REORGANIZE 选项，434-435
- ALTER LOGIN 语句
- 其他信息，242
- DISABLE 关键字，199
- ENABLE 关键字，199
- MUST_CHANGE 选项，199, 242
- UNLOCK 选项，199, 242
- ALTER PARTITION FUNCTION 语句，133
- ALTER PARTITION SCHEME 语句，140
- ALTER PERMISSION
- 关于，231
- 数据库审核规范，260
- 分区表和索引，138
- 保护对象免遭修改，236

- ALTER RESOURCE GOVERNOR RECONFIGURE 语句，88-89
- ALTER ROLE 语句，234
- ALTER SCHEMA 语句，237
- ALTER SCHEMA AUTHORIZATION 语句，258
- ALTER SERVER ROLE 语句
- ADD MEMBER 选项，202, 204
- DROP MEMBER 选项，202, 204
- ALTER TABLE 权限，181
- AlwaysOn 可用性组
- 关于，327, 346
- 自动页面修复，511
- 备份副本，493-494
- 案例场景，366
- 并发和，449-450
- 配置可用性模式，347-348
- 配置可读辅助副本，352-353
- 创建，355-358
- 部署，353-360
- 启用，354-355
- 故障转移群集实例和，360-361
- 课程总结和复习，364-365
- 满足先决条件，347
- 练习，361-364
- 选择故障转移模式，349-352
- 设置，346-348
- 美国国家标准学会 (ANSI)，446
- Analysis Services
- 关于，7
- 其他信息，107
- /ASSERVERMODE 选项，106
- 配置端口规则，42
- 配置程序规则，41
- 部署和配置，106-108
- 描述，84
- /FEATURES=AS 选项，106
- 硬盘要求，5
- MSDTC 和，71
- 练习，122
- SQL Server 实例和，61
- 分析收集的性能数据，399-400
- ANSI (美国国家标准学会)，446
- ANSI_NULL_DEFAULT 数据库选项，68
- ANSI_NULLS 数据库选项，68
- ANSI_PADDING 数据库选项，68
- ANSI_WARNINGS 数据库选项，69
- 应用程序事件日志，477, 501
- 应用程序日志，250
- APPLICATION 对象，443
- 应用程序角色 - 新建对话框，218-219
- 应用程序角色，218-219
- APPLICATION_ROLE_CHANGE_PASSWORD_GROUP 审核操作组，254, 256
- ARITHABORT 数据库选项，69
- 文章，定义，300
- 非对称密钥身份验证，199
- ASYNCH_IO_COMPLETION 等待类型，453
- 异步提交模式 (AlwaysOn 可用性组)，347–348
- 附加数据库对话框，162–163
- 附加数据库，162–163
- 审核管理员角色，251
- 审核对象访问策略，250
- 审核读取者角色，251
- AUDIT_CHANGE_GROUP 审核操作组，254, 256
- 审核和审核
- 关于，250
- C2 审核模式，263–264
- 案例场景，272, 409
- 合规性标准合规性，264
- 配置登录审核，262
- 课程总结和复习，270–271
- 基于策略的管理，264–269
- 练习，269–270
- SQL Server 审核，250–262
- 身份验证
- 证书，198, 246, 288–290
- 包含用户和，216–217
- 凭据和，204
- Kerberos，16, 347
- 混合模式，242–243
- 解决客户端连接问题，243–244
- SQL 登录名，194–201
- 故障排除，241–244
- 故障排除终结点，245
- Windows 模式，195–196, 242–243, 246, 285–287
- 自动关闭策略条件，264
- 自动关闭设置，264–267
- AUTO_CLOSE 数据库选项，68–71, 78
- AUTO_CREATE_STATISTICS 数据库选项，69, 429
- 自动增长，数据库大小，10, 84
- 自动故障转移，291–292, 394
- 自动页面修复，511
- AUTO_SHRINK 数据库选项，11, 68–69, 71, 78
- AUTO_UPDATE_STATISTICS 数据库选项，69, 428
- AUTO_UPDATE_STATISTICS_ASYNC 数据库选项，69, 428
- 可用性数据库，346
- 可用性组侦听器，358–359
- 可用性组属性对话框，348, 352, 493–494
- 可用性组
- 关于，327, 346
- 配置可用性模式，347–348
- 配置可读辅助副本，352–353
- 创建，355–358
- 部署，353–360
- 启用，354-355
- 故障转移群集实例和，360–361
- 课程总结和复习，364-365
- 满足先决条件，347
- 练习，361–364
- 先决条件，349–352
- 待机数据库和，15
- 可用性模式 (AlwaysOn 可用性组)，347–348
- 可用字节计数器，405
- 平均磁盘队列长度计数器，375, 403–404

### B

- B-Tree (平衡树)
- 关于，418–420
- 非群集索引和，423, 426–428
- 备份数据库对话框，497–500, 505
- BACKUP DATABASE 语句
- WITH COMPRESSION 选项，490
- WITH NO_COMPRESSION 选项，490
- BACKUP CERTIFICATE 语句，136
- 备份压缩，489–490, 498
- BACKUP DATABASE 语句，283, 499
- 备份设备对话框，495–496
- 备份设备，495–496, 502
- BACKUP/DUMP 权限，231
- BACKUP LOG 语句
- TO DISK 选项，284
- WITH NORECOVERY 选项，493
- 辅助副本和，494
- 事务日志备份，500
- 备份时间线对话框，506–507
- BACKUP_RESTORE_GROUP 审核操作组，254, 256
- 备份
- 其他信息，488
- AlwaysOn 副本，493–494
- 备份设备，495–496
- 案例场景，516
- 证书和私钥的备份，136
- 复制数据库和，168
- 数据库检查点，494–495
- 课程总结和复习，502–503
- 媒体集，497
- 镜像数据库，493
- 执行，497–500
- 练习，502
- 还原数据库，492–493
- 软件更新和，84
- 系统数据库，491–492





backupset history table
- transaction logs and, 140, 487–488
- types of, 487–491
- viewing history, 501

backupset history table, 489, 501

balanced tree data structure
- about, 418–420
- Batch Restore Indexes and, 423, 426–428

Batch Requests per second metric, 452

bcp utility
- about, 175, 178–179
- -c option, 179
- -f option, 179
- format files, 180
- ORDER BY clause, 179
- -F option, 179
- practice exercises, 183–184
- restoring option, 179
- Snapshot Agent and, 303
- -t option, 180
- -T option, 179
- -U option, 179
- -x option, 180

benchmarking servers, 19–21

binary data type, 427

binary extension, 114

Binary Encryption, 27, 135

blocking
- avoiding, 449
- identifying, 449

blocking chains, 449

BOL (Books Online), 5

Books Online (BOL), 5

bottlenecks
- about, 374
- clustering, 453–454
- identifying, 403–408
- lesson summary and review, 407–408
- monitoring CPU usage, 406–407
- monitoring disk usage, 403–405
- monitoring memory usage, 405–406
- practice exercises, 407

BROKER_LOGIN_GROUP audit action group, 254

Browse For Folder dialog box, 81

Browse for Objects dialog box, 209

browse option, 243–244

Buffer Cache Hit Ratio counter, 406

BULK INSERT statement, 175, 179–182

bulk-logged recovery model (database), 490

bulk operations, preparing data for, 181–183

bulk update lock mode, 444

bulkadmin fixed server role, 202

Bypass Traverse Checking policy, 467

### C

c2 audit mode, 263–264

CAB file format, 303

capacity constraints, 15

cardinality, defined, 428

cascading deadlocks, 450

cascade option
- AlwaysOn Availability Groups, 366
- auditing instances, 272
- backups, 516
- concurrency problems, 459
- configuring database permissions, 272
- configuring FILESTREAM and FileTable, 147
- contained databases, 223
- database replication, 320–321
- deploying database, 409
- database TDE, 148
- failover cluster instances, 365
- identifying poor query performance, 408–409
- instance configuration, 98
- instance-level permissions, 222–223
- mirrored databases, 320
- planning deployment, 54
- restoring databases, 517
- SQL Server Agent, 516
- troubleshooting security, 272

case studies (codes)
- configuring audits, 533–539, 554–560
- configuring databases, 523–528, 545–549
- configuring instance options, 539–544, 560–565
- creating users, logins, roles, 528–533, 550–554

catalog views. See also specific views
- audit configuration information, 261–262
- for authentication, 242, 288
- for certificates and keys, 244–245
- database mirroring-related, 216
- for endpoints, 245, 353
- login-related, 199–200
- for mirrored databases, 292–293
- for policy-based management, 268
- for role members, 202
- for security information, 246–247
- for unencrypted objects or features, 129

Category object, 264

category-based authentication
- about, 198
- for endpoints, 246
- mirrored databases, 288–290

certificates
- expiration dates, 246
- practice exercises, 296
- restoring databases and, 511
- troubleshooting, 244–245

CHANGE_TRACKING database option, 69

char data type, 425

character data, 317

CHECK constraints, 143

CHECKALLOCCMD command (DBCC), 143

CHECKCATALOG command (DBCC), 143

CHECKCONSTRAINTS command (DBCC), 143

CHECKDB command (DBCC), 143–144

CHECKFILEGROUP command (DBCC), 144

CHECKIDENT command (DBCC), 144

CHECKPOINT statement, 140

checksust tests, 498

CHECKTABLE command (DBCC), 144

CJK (clustered index key), 421

class functions, 89–90

CLEANTABLE command (DBCC), 142

CLOSE
- about, 8
- SSIS and, 35, 176

clustered index key (CIK), 421

clustered indexes
- about, 420–421
- designing for efficient retrieval, 423–424
- lock management and, 446

code case scenarios

compliance audits, 533–539, 554–560

configuring databases, 523–528, 545–549

configuring instance options, 539–544, 560–565

creating users, logins, roles, 528–533, 550–554

COLLATE clause, CREATE DATABASE statement, 83

columnstore indexes
- about, 420, 423
- designing for efficient retrieval, 426–428
- limitations, 427–428

comma separated values (CSV) files, 181

command prompt, installing SQL Server 2012 from, 33–34

common criteria compliance, 264

components. See features

compression
- about, 131
- backup, 489–490, 498
- estimating, 134–135
- page level, 132–134, 426
- row level, 131–132
- snapshot, 303
- unicode, 132

CONCAT_NULL_YIELDS_NULL database option, 69

concurrency problems
- about, 442
- Activity Monitor, 452–453
- AlwaysOn Availability Groups, 449–450
- AlwaysOn replicas and, 449–450
- case scenarios, 459
- deadlocks, 450–451
- diagnosing bottlenecks, 453–454
- lesson summary and review, 457–458
- lock management, 442–449
- practice exercises, 457
- reviewing case analysis, 454–457
- transactions and transaction analysis, 422

Condition object, 264

Configuration Changes History report, 385

configuration files, installing SQL Server using, 39–40

Configuration.ini file, 39–40

Configuration Database Mirroring Security Wizard
- accessing, 286
- Choose Servers to Configure page, 286
- Introduction page, 286
- Mirror Server Instance page, 286
- Principal Server Instance page, 286
- Server Accounts page, 287
- Witness Server Instance page, 286–287

Configuration Distribution database, 492

Configure Replication Alerts dialog box, 316

Configure SQL Server Agent Error Logs dialog box, 471

Configure SQL Server Error Logs dialog box, 94

configuration settings
- Analysis Services, 41–42, 106–108
- audits, 262, 533–539, 554–560
- availability modes, 347–348
- data collection platform, 397–398
- Database Mail, 72–76
- database permissions, 272
- databases, 68–71, 125–147, 523–528, 545–549
- endpoints, 286, 288–289
- FILESTREAM, 118–124, 147
- Firewall, 202–203, 204
- firewall rules, 22–23, 40, 44
- instance options, 539–544, 560–565
- jobs, 474
- mirrored databases, 285–290
- operating system disks, 26–27
- port rules, 40–42
- program rules, 41–43
- readable secondary replicas, 352–353
- Reporting Services, 108–111
- Resource Governor, 86–91
- server audit specifications, 254–257
- SharePoint integration, 112–113
- snapshot replication, 303–307
- SQL Server Agent account, 467–469
- SQL Server Agent account, 470
- SQL Server instances, 62–79
- SSIS security, 114–115
- subscribers and subscriptions, 305–307

conflict resolution, 311–312, 339

CONNECT permission, 246, 290

Connect To Server dialog box
- about, 217
- Configure Database Mirroring Security Wizard, 286
- Mirror Server Wizard, 481
- New Availability Group Wizard, 356
- New Subscription Wizard, 306

connectivity
- testing, 40–44
- troubleshooting, 243–244

contained databases
- about, 128–130
- case scenarios, 223
- contained users and, 216–217
- containment users, 216–217

CONTROL permission
- about, 231
- database audit specifications, 260
- partitioned tables and indexes, 138
- protected objects from modification, 236

CONTROL SERVER permission, 138, 258

conversion deadlocks, 450

Copy Database Wizard
- about, 164–166
- Configure Distribution Database page, 167
- Location Of Source Database Files page, 167
- Schedule page, 167
- Select A Destination Server page, 166
- Select Server Objects page, 167
- Source Server page, 166

copy-only backups, 488

copying databases to other servers
- with backup and restore, 168
- Copy Database Wizard, 164–168

copying data, 175

Generate and Publish Scripts Wizard, 169–170

practice exercises, 171–172

counters
- about, 372–373
- hierarchical organization of, 373
- instances and, 373
- minimizing number of, 373
- monitoring CPU usage, 406–407
- monitoring disk usage, 403–405
- monitoring memory usage, 405–406
- objects and, 373

covering indexes, 420–422, 424

Create A New SQL Server Failover Cluster (Setup) Wizard, 399

CREATE APPLICATION ROLE statement, 219

CREATE ASYMMETRIC KEY statement, 199

Create Audit dialog box, 252

CREATE AVAILABILITY GROUP statement, 358

CREATE CERTIFICATE statement
- FROM FILE option, 511
- WITH SUBJECT option, 136, 198

CREATE CLUSTER Wizard
- Access Point for Administering The Cluster page, 334
- Cluster Name page, 334
- Select Servers page, 333

CREATE CREDENTIAL statement, 204

CREATE Database Audit Specification dialog box, 259–260

CREATE DATABASE AUDIT SPECIFICATION statement, 260

CREATE DATABASE ENCRYPTION KEY statement, 136

CREATE DATABASE statement
- FOR ATTACH option, 163
- COLLATE clause, 83
- CONTAINMENT = PARTIAL option, 217

CREATE ENDPOINT permission, 286

CREATE FULLTEXT INDEX statement, 118

CREATE INDEX statement
- about, 431–432
- DROP_EXISTING=ON option, 127

CREATE LOGIN statement
- ASYMMETRIC KEY option, 199
- CHECK_EXPIRATION option, 198
- CHECK_POLICY option, 198
- WITH PASSWORD option, 197
- FROM WINDOWS option, 196

CREATE MASTER KEY ENCRYPTION BY PASSWORD statement, 135, 288

Create New Condition dialog box, 265

Create New Policy dialog box, 265–266

CREATE PARTITION FUNCTION statement, 139

CREATE PARTITION SCHEME statement, 139

Create Policy Wizard
- accessing, 138
- Map Partitions page, 139
- Select A Partition Function page, 139
- Select A Partition Scheme page, 139
- Select A Partitioning Column page, 138
- Select An Output Option page, 139

CREATE PERMISSION, 231

CREATE RESOURCE POOL statement, 88

CREATE ROLE permission, 213

CREATE ROLE statement
- about, 213
- AUTHORIZATION statement, 214
- creating flexible roles, 235

CREATE SCHEMA statement, 237

Create Server Audit Specification dialog box, 257–258

Create Server Audit SPECIFICATION statement, 258

CREATE SERVER AUDIT statement, 252–253, 260





- CREATE SERVER ROLE 语句
  - 关于, 213
  - AUTHORIZATION 选项, 204
- CREATE TABLE 语句
  - 灵活的数据库角色和, 214, 237
  - 权限, 214
  - SELECT INTO 语句和, 138
  - SETUSER 语句, 182
- CREATE TABLE 语句, 121
- CREATE USER 语句
  - FOR LOGIN 选项, 210
  - WITH PASSWORD 选项, 217
- 创建虚拟磁盘向导, 331
- CREATE WORKLOAD GROUP 语句, 89
- 凭据, 204
- CSV (逗号分隔值) 文件, 181
- 当前磁盘队列长度计数器, 404
- CURSOR_CLOSE_ON_COMMIT 数据库选项, 69
- CURSOR_DEFAULT 数据库选项, 69
- 循环错误日志, 93–94, 96, 98

- 杂项类别, 141, 144
- 验证密钥, 141, 144–145
- 数据库加密密钥 (DEK), 355, 571
- 数据库引擎信息, 32
  - 添加
  - BULK INSERT 语句, 175, 179–182
  - 批约束, 15
  - 配置程序规则, 41–43
  - 包含的数据库和, 128
  - 数据库检查点和, 494
  - 数据库邮件支持, 72
  - 文件组和, 125
  - 硬盘要求, 5
  - 安装, 27–32
  - 管理日志文件, 140
  - 网络和
  - 远程和, 86
  - 还原 master 数据库和, 511–512
  - Server Core 支持, 18
  - SQL Server 实例和, 61, 80
  - SQL Server Profiler 和, 379
  - SQL Trace 和, 384
  - WSRM 支持, 91–93
- 数据库引擎优化向导, 404–405
- 数据库 I/O 指标, 452

### D

- 数据收集平台
  - 分配角色, 398
  - 配置, 397–398
  - 数据收集器和, 395–396
  - 定义数据收集集, 396
  - 设计拓扑, 396–397
  - 管理, 398–399
- 数据收集器, 372, 376–377
- 数据收集工具
  - 关于, 395
  - 分析收集的性能数据, 399–400
  - 捕获和管理性能数据, 395–399
  - 数据角色和, 215–216
  - 练习总结和复习, 400–401
  - 练习, 400
- 数据压缩
  - 数据压缩向导, 133–134
- 数据执行防护 (DEP), 19
- 数据挖掘模式 (Analysis Services), 106
- 数据质量服务, 5, 7
- 数据库审核规范, 259–261
- 数据库自动收缩策略, 266
- 数据库检查点, 494–495
- 数据库控制台命令 (DBCC)
  - 其他信息, 140
  - 信息类别, 141–143
  - 维护类别, 141–142

- 配置, 72–76
- 管理操作员, 478
- SQL Server Agent, 470
- XP 选项, 75
- 数据库邮件配置向导
  - 关于, 75
  - 访问
  - 完成, 73
  - 配置系统参数页, 74
  - 管理配置文件安全页, 74, 76
  - 新建配置文件页, 73
  - 选择配置任务页, 73
- 数据库镜像监视器, 293–294
- DATABASE 对象, 443
- 数据库权限
  - 关于, 230
  - 其他信息, 232
  - 分配给对象, 232–233
  - 控制, 272
  - 确定有效权限, 238
  - 课程总结和复习, 239–240
  - 使用数据库角色管理, 233–236
  - 练习, 238–239
  - 保护对象免受修改, 236
  - 架构和, 236–237
  - 可保护资源和, 230–232

- 数据库属性对话框
  - 更改操作模式, 290
  - 文件组页, 14, 126
  - 文件页, 10
  - FileTables, 121
  - 全文搜索模型, 282
  - 常规页, 10
  - 选项页, 490-491
- 数据库复制。另见复制的数据库
- 数据库副本 - 新建对话框, 213-214, 234-235
- 数据库角色
  - 关于, 211
  - 其他信息, 216, 234, 236
  - 固定, 211-213, 233-244, 469
  - 灵活, 213-214, 236-239
  - 课程总结和复习, 221-222
  - 使用角色管理权限, 211-216, 233-236
  - msdb 数据库和, 215-216
  - 练习, 220-221
  - SQL Server Agent, 469

- 数据库角色属性对话框, 212, 215
- 数据库范围的 DMV 和 DMF, 390
- 数据库快照, 161
- 数据库用户 - 新建对话框, 209

- 数据库用户
  - 添加, 209-211
  - 包含的用户, 216-217
  - 数据库角色和, 211-216
  - 课程总结和复习, 221-222
  - 练习, 220-221

- DATABASE_CHANGE_GROUP 审核操作组, 254, 256
- DATABASE_LOGIN_USER_ROLE 角色, 73
- DATABASE_MIRRORING_LOGIN_GROUP 审核操作组, 254
- DATABASE_OBJECT_ACCESS_GROUP 审核操作组, 254, 256
- DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP 审核操作组, 254, 256
- DATABASE_OBJECT_PERMISSION_CHANGE_GROUP 审核操作组, 254, 256
- DATABASE_PERMISSION_CHANGE_GROUP 审核操作组, 254, 256
- DATABASE_PRINCIPAL_CHANGE_GROUP 审核操作组, 254, 256

- DATABASE_PRINCIPAL_IMPERSONATION_GROUP 审核操作组, 254, 256
- DATABASEPROPERTYEX 函数, 512-513
- DATABASE_ROLE_MEMBER_CHANGE_GROUP 审核操作组, 254, 256

- 数据库
  - ACID 属性, 442
  - 附加, 162-163
  - 自动关闭选项, 68-71, 78
  - 自动增长选项, 10, 84
  - 自动收缩选项, 11, 68-69, 71, 78
  - 可用性, 346
  - 备份, 49-143
  - 案例场景, 141-148
  - 配置, 68-71, 128
  - 包含的数据库, 128-129
  - 包含的, 128-130, 216-217, 223
  - 复制到其他服务器, 164-170
  - 数据压缩, 131-135
  - 数据库控制台命令, 141-144
  - 减小大小, 11-13
  - 拒绝服务器访问, 200-201
  - 设计和管理文件组, 125-127
  - 分离, 163-166
  - 加密, 135-137
  - 已加密, 318
  - 文件组, 162-163, 318
  - 标识用于报告的待机服务器, 15
  - 增大大小, 10-11
  - 课程总结和复习, 146-147
  - 管理日志文件, 140-141
  - 迁移元数据, 171
  - 迁移到实例, 161-164
  - 部分包含, 129-130, 217
  - 分区索引和表, 137-140
  - 文件放置, 130-140
  - 练习, 144-146
  - 恢复模型, 282, 490-491
  - 还原, 283-284, 504-515
  - 标准化, 68-71, 128
  - 统计选项, 428-429
  - 模板, 68, 128

- datetimeoffset 数据类型, 428
- DATE_CORRELATION_OPTIMIZATION 数据库选项, 65

- DB2 数据库, 318
- db_accessadmin 固定数据库角色, 211, 233
- db_backupoperator 固定数据库角色, 211, 233
- DBCC CHECKALLOC 命令, 143
- DBCC CHECKCATALOG 命令, 143
- DBCC CHECKCONSTRAINTS 命令, 143
- DBCC CHECKDB 命令, 143-144, 295
- DBCC CHECKFILEGROUP 命令, 144
- DBCC CHECKIDENT 命令, 144

- DBCC CHECKTABLE 命令, 144
- DBCC CLEANTABLE 命令, 142
- DBCC (数据库控制台命令)
  - 其他信息, 144
  - 信息类别, 141–143
  - 维护类别, 141–142
  - 杂项类别, 141, 144
  - 验证类别, 141, 143–144
- DBCC DBREINDEX 命令, 142
- DBCC DROPCLEANBUFFERS 命令, 142
- DBCC FREEPROCCACHE 命令, 142
- DBCC FREESYSTEMCACHE 命令, 144
- DBCC FREESESSIONCACHE 命令, 144
- DBCC HELP 命令, 144
- DBCC INDEXDEFRAG 命令, 142
- DBCC INPUTBUFFER 命令, 142
- DBCC OPENTRAN 命令, 142
- DBCC OUTPUTBUFFER 命令, 143
- DBCC PROCCACHE 命令, 143
- DBCC SHOWCONTIG 命令, 143
- DBCC SHOW_STATISTICS 命令, 143
- DBCC SHRINKDATABASE 命令, 12, 142
- DBCC SHRINKFILE 命令, 12, 142
- DBCC SQLPERF (LOGSPACE) 命令, 140, 143
- DBCC TRACEOFF 命令, 144
- DBCC TRACEON 命令, 144
- DBCC TRACESTATUS 命令, 143
- DBCC UPDATEUSAGE 命令, 142
- DBCC USEROPTIONS 命令, 143, 448
- DBCC_GROUP 审核操作组, 254, 256
- DB_CHANGING 数据库选项, 69
- dbcreator 固定服务器角色, 202
- db_datareader 固定数据库角色, 212, 233
- db_datawriter 固定数据库角色, 212, 233–234
- db_ddladmin 固定数据库角色, 212, 233
- db_denydatareader 固定数据库角色, 212, 233
- db_denydatawriter 固定数据库角色, 212, 233, 236
- dbm_monitor 数据库角色, 216
- db_owner 固定数据库角色, 211, 233
- DBREINDEX 命令 (DBCC), 142
- db_securityadmin 固定数据库角色, 211, 213, 233
- db_ssisadmin 数据库角色, 216
- db_ssisltduser 数据库角色, 216
- db_ssisoperator 数据库角色, 216
- dbm_monitor 数据库角色, 216
- DC_Configuration 工具, 114–115
- dc_operator 数据库角色, 216
- dc_proxy 数据库角色, 216
- 死锁受害者, 450–451
- 死锁
  - 关于, 450–451
  - 捕获信息, 451
  - 类型, 450

- decimal 数据类型, 428
- 默认实例, 80–81
- 默认资源池, 87
- 默认跟踪, 384–385
- 默认工作负载组, 88
- DEK (数据库加密密钥), 135, 357, 511
- DELETE 授权, 297
- DELETE 权限
  - 关于, 231
  - 数据库角色和, 237
  - 保护对象免受修改, 236
- DENY 语句, 204, 232
- DENY CONNECT 语句, 200–201
- DENY 权限, 204, 232
- DEP (数据执行防护), 19
- 拒绝权限
  - AlwaysOn 可用性组, 353–364
  - Analysis Services, 106–108
  - 补丁管理, 84–86
  - Reporting Services, 108–111
  - SharePoint 集成, 112–113
  - 软件更新, 84–86
- 设计注意事项
  - 数据库存储, 13–14
  - 文件组, 125–127
  - 安装, 7–8
- 设计文件组, 125–127
- 分离和附加方法, 165, 167, 172
- 分离数据库对话框, 161–162
- 分离数据库, 161–162
- 差异备份, 487–488, 504
- 脏读, 446
- Disable-SqlAlwaysOn cmdlet, 355
- % 磁盘时间计数器, 400–404
- 磁盘读取计数器报告, 399–400
- 磁盘使用情况系统数据收集集, 400
- 磁盘写入字节/秒计数器, 404
- diskadmin 固定服务器角色, 202
- 分布式重播客户端, 8
- 分布式重播控制器, 8
- 分布式重播实用工具, 160
- 分布式事务协调器, 71–72
- 分发器, 定义, 300
- DMF (动态管理函数)
  - 关于, 389–390
  - 其他信息, 390
  - 练习, 393
  - 跟踪缺失索引, 437
  - 类型, 390
- DMV (动态管理视图)
  - 关于, 389–390
  - 其他信息, 390
  - 诊断瓶颈, 453





### Document Object Model (DOM)

- 索引信息和，429–430，433
- 监视锁，448
- 练习，393，457
- 查询，390–391
- 跟踪缺失的索引，437
- 类型，390–391
- DOM（文档对象模型），422
- DOM（文档对象模型），422
- 域帐户
  - Analysis Services 和，107–108
  - SQL 登录名和，198
  - SQL Server Agent，467
- 域控制器
  - 在域控制器上安装 SQL Server 2012，6
  - 管理 MSA 密码，16
- 域本地组
- DROP APPLICATION ROLE 语句，219
- DROP FULLTEXT INDEX 语句，118
- DROP LOGIN 语句，200
- DROP USER 语句，210
- DROPCLEANBUFFERS 命令 (DBCC)，142
- DTSWizard.exe (SQL Server 导入和导出向导)
  - 关于，175–176
  - 其他信息，178
  - 选择数据源页，176–177
  - 连接页，178
  - 保存并运行包页，178
  - 指定表复制或查询页，177
- 动态锁管理，445–446
- 动态管理函数 (DMFs)
  - 关于，389–390
  - 其他信息，390
  - 练习，393
  - 跟踪缺失的索引，437
  - 类型，389–390
- 动态端口，42

### E

- EFS (加密文件系统)，27
- Enable-SqlAlwaysOn cmdlet，355
- 加密文件系统 (EFS)，27

- 加密
  - BITLOCKER，27，135
  - 数据库加密密钥，135，357，511
  - 数据库加密密钥，27
  - 加密文件系统，27
  - 透明数据加密，135–137，148，511
  - 故障排除选项，264
- ENCRYPTION 数据库选项，69
- 终结点
  - 可用性组侦听器，358–359
  - 配置使用证书身份验证的镜像，288–289
  - 配置使用 Windows 身份验证的镜像，286
  - 创建
    - AlwaysOn，284–285，353–354
    - 防火墙规则，284–285
    - 练习，296
    - 故障排除，245–246
- 企业备份解决方案，499
- 按进程平均分配方法 (WSRM)，91
- 按会话平均分配方法 (WSRM)，92
- 按用户平均分配方法 (WSRM)，92
- 错误日志
  - 关于，93–94，96，98
  - 数据库，450–451
  - MSG_AUDIT_SHUTDOWN_BYPASSED 消息，253
  - SQL Server Agent，471
- 估计数据压缩，134–135
- 评估策略对话框，267–268
- 评估安装要求
  - 关于，2
  - 硬盘要求，5
  - 在域控制器上安装，6
  - 操作系统要求，3–4
  - 处理器要求，4
  - RAM 要求，4
  - 软件要求，6
  - 虚拟化要求，6–7
- 事件类，382
- 事件
  - 关于，382
  - 备份，501
  - 跟踪，381–383
  - xml_deadlock_report 事件，451
- 执行模式，444，448，450
- EXECUTE 权限，257
- EXECUTE 权限，27，231
- 导出数据
  - bcp 实用工具，175，178–179
  - 格式文件，180–181
  - 课程摘要和复习，184–185
  - 练习，183–184
  - 为批量操作准备数据，181–182
  - SELECT INTO 语句，175，182–183
- SQL Server 导入和导出向导，175–178
- 扩展事件分析器
  - 关于，379
  - 使用它捕获活动，385–386
  - 捕获死锁信息，451
- EXTENT 对象，443

### F

- Facet 对象，264
- 故障转移群集功能，332–334
- 故障转移可用性组向导
  - 确认潜在数据丢失页，351
  - 选择新主副本页，350–351
- FAILED_DATABASE_AUTHENTICATION_GROUP 审核操作组，254，256
- FAILED_LOGIN_GROUP 审核操作组，254
- 故障转移
  - 故障转移群集管理器，71–72
  - 镜像数据库和，291–292
  - 练习，297
- 故障转移群集管理器
  - 配置 MSDTC，71–72
  - 创建故障转移群集，333–334
  - 执行手动故障转移，339–340
  - 故障排除支持，340
- 故障转移群集
  - 关于，327–328
  - 案例研究，365
  - 为 Windows Server 2008 R2 配置，332–334
  - 故障转移群集管理器，71–72
  - 故障转移版本先决条件，328–332
  - 安装，334–338
  - 课程摘要和复习，344–345
  - 手动，339–340
  - 多子网，338–339
  - 练习，341–343
  - 故障排除，340–341
- 故障转移模式 (AlwaysOn 可用性组)，349–350
- 功能
  - 配置其他功能，106–124
  - 设计安装，7
  - 启用和禁用，36–39
  - 实例，7
  - 课程摘要和复习，123–124
  - 共享，7–8
- FILE 对象，443
- 文件和文件组
  - 添加，14，125
  - 添加，14，126
  - 备份，488，505，507
  - 设计，125–127
- FILESTREAM，119–120
  - 管理，125–127
  - 在 FILESTREAM 之间移动索引，127
  - 分区表和索引，137
  - 主，124
  - 恢复，125
  - 模式，236
  - 还原，508–509
- FILESTREAM
  - 关于，118
  - 案例方案，147
  - 配置，118–120
  - 镜像数据库和，281
- Filetable 功能，120–122，147
- 填充因子 (索引)，432
- 筛选的
  - 关于，420，422
  - 为高效检索设计，424
  - 练习，439
- 筛选跟踪，383
- 防火墙规则
  - 配置，22–23，40，44
  - 数据库副本和，168
  - 用于终结点，284–285
  - 练习，296
- 文件流
  - 关于，211–213
  - 分配，233–234
  - SQL Server Agent 和，469
- 固定服务器角色，94，165，201–202
- 灵活数据库角色，213–215，234–236
- fn_get_audit_file 函数，262
- fn_trace_gettable 函数，385
- 强制手动故障转移，349–351
- 外键约束
  - 外键约束，317
- 格式文件，180–181
- FQDN (完全限定域名)，44，330
- 碎片化
  - 数据库增长和，10
  - 索引和，432–435，439
- FREEProccache 命令 (DBCC)，142
- FREESYSTEMCACHE 命令 (DBCC)，144
- FREESYSTEMCACHE ('all') 命令 (DBCC)，144
- 完整备份，487，504
- 完整恢复模型数据库，282，490
- 全文搜索引擎，116
- 全文索引对话框，116
- 全文索引
  - 关于，420，422
  - 管理，116–118
  - 语义搜索和，425
- 全文索引编制向导
  - 访问，116
  - 定义填充计划页，118
  - 选择索引页，116
  - 选择目录、索引文件组和停用词列表页，117
  - 选择更改跟踪页，117
  - 选择表列页，116–117
  - 摘要页，118
- 全文搜索，5，7
- FULLTEXT_GROUP 审核操作组，254
- 完全限定域名 (FQDN)，44，330

### G

- 生成脚本函数，170
- 生成和发布脚本向导，169–170
- 生成安全审核策略，250–251
- GEOGRAPHY 数据类型，422
- GEOMETRY 数据类型，422
- GRANT 权限
  - 分配对象权限，232
  - 授予服务器角色和，204
- GRANT 语句
  - 分配对象权限，232
  - 灵活数据库角色和，214
  - 终结点故障排除，246
  - 用户定义的服务器角色和，204
- 组策略
  - 身份验证和，241
  - 配置防火墙规则，40
  - 安全日志和，250–251
  - SQL Server Agent 帐户，467

### H

- 硬盘
  - 安装要求，5
  - 监视使用情况，403–405
- 硬件要求，规划安装，3–6
- HAS_PERMS_BY_NAME 函数，238
- 堆
  - 关于，419–420
  - 锁管理和，446
  - 非聚集索引和，421
- HELP 命令 (DBCC)，144
- 异构数据，318
- hierarchyid 数据类型，428
- 高可用性向导，71–72
- 高性能模式 (镜像)，281
- 高安全性模式 (镜像)，281，285，289–290
- 直方图，428
- HoBT 对象，443
- Hyper-V 环境
  - iSCSI 设备和，329
  - 规划安装，6

### I

- 标识列，317，432
- 筛选器，425
- image 数据类型，425，427，435
- IMPERSONATE 权限
  - 关于，231
  - 确定有效权限，238
  - 用于终结点，246
- 导入数据
  - bcp 实用工具，175–179
  - BULK INSERT 语句，175，179–182
  - 格式文件，180–181
  - 课程摘要和复习，184–185
  - OPENROWSET (BULK) 语句，175，180–182
  - 练习，183–184
  - 为批量操作准备数据，181–182
  - SELECT INTO 语句，175，182–183
  - SQL Server 导入和导出向导，175–178
- 包含的列，421–422
- 增量备份，487
- 索引键，421
- 索引属性对话框，127
- 索引扫描运算符，428
- 索引查找运算符，428
- 索引向导，431
- INDEXDEFRAG 命令 (DBCC)，142
- 索引
  - 平衡树数据结构，418–420
  - 选择填充因子，432
  - 聚集索引，420–421，423–424，446
  - 列存储索引，420，423，426–428
  - 覆盖索引，420–422，424
  - 数据压缩和，430–436
  - 数据压缩，131–135
  - 删除与禁用，438
  - 为高效检索设计，423–428
  - 文件组和，125，127
  - 筛选的，420，422，424，439
  - 碎片化，423–435
  - 全文索引，116–118，420，425，425
  - 课程摘要和复习，440–441
  - 非聚集索引，420–421，423–424，439
  - 分区，137–140
  - 练习，393，439
  - 审查未使用的，437–438
  - 空间索引，420，422





- 统计和, 428–430
- 跟踪缺失, 437
- XML
  - 内部验证, 425
- INPUTBUFFER 命令 (DBCC), 142
- IN_ROW_DATA 分配单元类型, 429
- INSERT 语句, 237, 260
- INSERT 权限
  - 关于, 231
  - 向对象分配权限, 232
  - 数据库角色和, 237
  - 为批量操作准备数据, 181
  - 保护对象免遭修改, 236
  - SQL Server 导入和导出向导, 176
- INSERT 语句, 180
- 安装 SQL Server, 49
- 已安装的 SQL Server 功能发现报告, 38
- 安装 SQL Server
  - 关于, 25
  - 用例场景, 54
  - 从命令提示符, 33–34
  - 配置操作系统磁盘, 26–27
  - 启用和禁用功能, 36–39
  - 安装其他实例, 80–84
  - 安装数据库引擎, 27–34
  - 安装集成服务, 34–36
  - 课程摘要和复习, 52–54
  - 练习, 45–52
  - 测试连接, 40–44
  - 使用配置文件, 39–40
- 实例名, 81
- 实例 (SQL Server)
  - 关于, 7, 80–89
  - 审核, 250–269
  - 用例场景, 98
  - 配置数据库邮件, 72–76
  - 配置资源调控器, 86–91
  - 计数器和, 373
  - 循环错误日志, 93–94, 96, 98
  - 数据库配置和标准化, 68–71
  - 默认, 80–81
  - 部署修补程序管理, 84–86
  - 部署软件更新, 84–86
  - 示例
    - 其他实例, 80–84
    - 实例级设置, 62–68
    - 实例摘要和复习, 78–79, 96–97
    - 将数据库迁移到, 161–164
    - 镜像数据库和, 281
    - MSDTC 和, 71–72
    - 练习, 76–78, 94–96
    - 属性对话框, 119
    - 升级到 SQL Server 2012, 154–160
- 与多个实例一起的 WSRM, 91–93
- 集成服务。另请参阅 SSIS (SQL Server 集成服务)
- 意向独占锁模式, 444–445
- 意向锁模式, 443–445
- 内部资源池, 87
- Internet 查找组, 88
- Internet Explorer 软件要求, 6
- 版内升级, 157
- ipconfig.exe 命令, 44
- iSCSI 发起程序, 331–332
- iSCSI 软件目标, 329–331
- iSCSI 目标控制台
  - 添加/编辑 iSCSI 目标页, 330
  - 配置虚拟磁盘向导, 331
  - iSCSI 虚拟磁盘标识符页, 330
  - iSCSI 目标标识页, 330
- 隔离级别 (事务), 446–448, 457
- IS_SRVROLEMEMBER 函数, 202
- Itanium 架构, 154

### J

- 作业活动监视器, 478
- 作业计划属性对话框, 476
- 作业步骤属性对话框, 474–475
- 作业
  - 关于, 474
  - 其他信息, 475
  - 配置, 474
  - 创建, 476–477
  - 使用 SQL Server 代理执行, 466–471
  - 管理, 474–481
  - 管理操作员, 478–481
  - 监视, 478
  - 练习, 483–484
  - 排期, 475–476
- 将副本加入可用性组对话框, 360

### K

- Kerberos 身份验证, 16, 347
- KEY 对象, 443
- 键范围锁模式, 444
- 键
  - 非群集索引, 421
  - 故障排除, 244–245
- 保留字, 81
- KILL 语句, 456–457

### L

- 大型二进制对象 (LOB), 429, 435
- 叶节点 (B 树), 418–419, 423, 446
- 最小特权原则, 218
- LOB (大型二进制对象), 429, 435
- LOB_DATA 分配单元类型, 429
- 本地安全组, 198
- 键升级
  - 分析服务和, 107–108
  - SQL 登录名和, 198
- 键管理
  - 关于, 442–444
  - 避免阻塞, 449
  - 死锁和, 450–451
  - 动态, 445–446
  - 标识, 445–449
  - 内存, 443–445
  - 键兼容性, 445
  - 隔离级别上的锁持续时间, 448
  - 锁模式, 444–445
  - 监视锁, 448
  - 多粒度锁定, 443
  - 事务隔离级别, 446–448
- 锁事件组, 382
- 日志文件
  - 活动日志, 451
  - 应用程序事件日志, 477, 501
  - 应用程序日志, 250
  - 循环错误日志, 93–94, 96, 98
  - 管理, 140–141
  - 安全日志, 250–251
  - 事务日志, 13
- 作为批处理作业登录策略, 468
- 逻辑磁盘: 磁盘写入字节/秒计数器, 404
- 逻辑名, 331
- 逻辑单元号 (LUN), 195, 197
- LOGIN_NEW_PASSWORD_LOGIN_GROUP 审核操作组, 254
- 组, 254
- 登录名。另请参阅 SQL 登录名
- LOGOUT_GROUP 审核操作组, 255
- LUN (逻辑单元号), 331

### M

- 维护计划向导, 435–436
- 维护计划, 435–436
- 托管服务帐户。另请参阅 MSA (托管服务帐户)
- 管理数据仓库 (MDW)
  - 关于, 395–396
  - 创建集中式, 396–397
  - 练习, 401
- Management Studio。另请参阅 SQL Server Management Studio
- 管理工具
  - 关于, 8
  - 部署更新, 84
  - SSIS 支持, 35
- 管理
  - 警报, 471–473
  - 数据库元数据, 171
  - 数据库权限, 230–240
  - 数据库角色, 211–216
  - 数据库, 125–147
  - 文件组, 125–127
  - 文件, 118–120
  - 索引, 430–436
  - 作业, 474–481
  - 日志文件, 140–141
  - 登录名, 140–141
  - 登录名, 194–201
  - MSA 密码, 16
  - 性能数据, 395–399
  - 服务器角色, 201–208
  - SQL Server 代理, 466–486
  - SQL Server 日志, 80–97
  - SSIS, 209–219
- 手动故障转移, 291
- MARS (多个活动结果集), 450
- 主数据服务
  - 关于, 8
  - 硬盘要求, 5
- master 数据库
  - 备份, 84, 492
  - 损坏, 511–512
  - 还原, 511–512
  - 系统数据库节点, 391
- 主序列向导
  - 另请参阅服务器向导
- 主服务器登录凭据页, 482
- 主服务器操作员页, 481
- 目标服务器页, 481–482
- 主服务器, 481–482
- .mdf 扩展名, 13
- MDW (管理数据仓库)
  - 关于, 395–396
  - 创建集中式, 396–397
  - 练习, 401
- 媒体集, 备份, 497
- 内存
  - 数据库检查点和, 494
  - 死锁和, 450
  - 安装要求, 4
  - 监视使用情况, 405–406
  - 练习, 407
- 内存: 可用字节计数器, 405
- 内存: 页面错误/秒计数器, 404–405
- 内存: 页面/秒计数器, 405
- 合并代理, 312
- 合并复制
  - 关于, 302, 311–314
  - 冲突查看器和, 316
- 数据库中的元数据清理, 171
- METADATA 对象, 443
- Microsoft 分布式事务协调器 (MSDTC), 71–72
- Microsoft 管理控制台 (MMC), 6
- Microsoft SQL Server Integration Services 对话框, 115
- Microsoft 同步框架, 18
- Microsoft Update, 84
- Microsoft Windows 信使服务, 479
- 迁移到 SQL Server 2012
  - 将数据库复制到其他服务器, 164–170
  - 格式文件, 和 180–181
  - 导入和导出数据, 175–185
  - 课程摘要和复习, 173–174
  - 将数据库迁移到实例, 161–164
  - 迁移 SQL 登录名, 170–171
  - 练习, 171–173
  - 升级实例, 154–160
- 镜像
  - 关于, 15, 280–281
  - 自动页面修复, 511
  - 备份, 493
  - 用例场景, 320
  - 更改操作模式, 290
  - 使用证书身份验证配置, 288–290
  - 使用 Windows 身份验证配置, 285–287
  - 数据库角色和, 215–216
  - 分离, 191
  - 故障转移和复习, 298–299
  - 监视, 292–294
  - NO RECOVERY 选项, 283–284
  - 练习, 295–297
  - 先决条件, 281–285
  - 限制, 281
  - 角色切换和故障转移, 291–292
  - 升级, 294–295
- 镜像媒体集, 497
- 缺失索引, 437
- 混合身份验证模式, 242–243
- MMC (Microsoft 管理控制台), 6
- model 数据库
  - 关于, 68–71, 128
  - 其他信息, 71
  - 备份, 84, 492
  - 默认设置, 68–69
  - 还原, 511–512
- 监视
  - 活动监视器, 389, 392, 452–453
  - CPU 使用率, 406–407, 435
  - 数据收集器, 398–399
  - 数据文件, 403–405
  - 作业, 478
  - 锁, 448
  - 内存使用率, 405–406
  - 镜像数据库, 292–294
  - 多服务器环境, 481–482
  - 分页, 403–404
  - 复制监视器, 315–317, 320
  - SQL Server, 389–394
- Move-ClusterGroup cmdlet, 340
- MSA (托管服务帐户)
  - 创建, 16
  - 分析服务和, 107–108
  - 数据库引擎支持, 112
- msdb 数据库
  - 备份, 84, 492
  - 循环错误日志, 94
  - 数据库角色和, 73, 215–216, 266
  - 管理操作员, 479
  - 私有信息和, 76
  - 还原, 511–512
  - SQL Server 代理帐户, 468
  - 查看备份历史记录, 501
- MSDTC (Microsoft 分布式事务协调器), 71–72
- MSG_AUDIT_SHUTDOWN_BYPASSED 消息, 253
- MssEncryptChannelOptions 注册表项, 481
- 多粒度锁定, 443
- 多服务器环境, 监视, 481–482
- 多子网故障转移群集, 338–339
- 多维模式 (分析服务), 106
- 多个活动结果集 (MARS), 420

### N

- 对象命名约定, 372–373
- 本机客户端功能, 178
- nchar 数据类型, 425
- .ndf 扩展名, 125
- .NET Framework
  - Server Core 先决条件, 17
  - 软件要求和, 26
  - SQL Server 导入和导出向导支持, 176
- net send 命令, 479
- NetLib, 44
- 网络接口输出队列长度计数器, 375
- NetworkService 帐户, 15, 107, 110





新建警报对话框
- 常规页，472
- 选项页，473
- 响应页，473

新建可用性组侦听器向导，358–359

新建可用性组向导
- 关于，361
- 访问，355
- 选择初始数据同步页，357
- 为可用性组选择用户数据库页，356
- 指定可用性组名称页，356
- 指定副本页，356–357
- 验证页，357

新建凭据对话框，304
新建数据库对话框，306
新建数据库邮件帐户对话框，73–74
新建作业对话框
- 警报页，476
- 常规页，476
- 通知页，477
- 计划页，476
- 步骤页，476
- 目标页，477

新建作业步骤对话框，474
新建登录名对话框，479–480
新建进程匹配条件对话框，92
新建发布向导
- 代理安全页，305, 309–310, 314
- 文章问题页，304, 308, 310, 313
- 文章页，301, 304, 308, 310, 313
- 完成向导页，305, 309
- 分发服务器页，303, 310, 313
- 筛选表行页，304, 313
- 发布类型页，303, 304, 308, 310, 313
- 发布类型页，304, 308, 310, 313
- 快照代理页，304–305, 308, 313
- 快照文件夹页，303–304, 310, 313
- SQL Server Agent 启动页，303, 310
- 订阅者类型页，313
- 向导操作页，305, 309, 311

新建资源分配策略对话框，93
新建服务器注册对话框，266–267
新建服务器角色对话框，203
新建订阅属性对话框，359
New-SqlHadrEndpoint cmdlet，354
新建订阅向导
- 完成向导页，307
- 分发代理位置页，306
- 分发代理安全页，307
- 初始化订阅页，307
- 启动，305
- 发布页，306
- 订阅者页，306–307
- 同步计划页，307
- 向导操作页，307

非群集索引
- 关于，420–421
- 为高效检索设计，423–424
- 性能，419

不可重复读，446
非对齐索引，137
nslookup.exe 命令，44
ntext 数据类型，425, 427, 435
NTFS（文件系统），27
numeric 数据类型，428
NUMERIC_ROUNDABORT 数据库选项，69
nvarchar 数据类型，425, 427, 435

### O

对象类，231
对象类型对话框，195
对象
- 关于，372–373
- 分配权限，232–233
- 计数器和，373
- 锁定，442–443
- 命名约定，372–373
- 防止修改，236
- 架构和，236
- 使用...保护，237
- 更新，129

OLAP（联机分析处理），106, 426
OLTP（联机事务处理），86, 449
联机分析处理 (OLAP)，106, 426
联机事务处理 (OLTP)，86, 449
联机文件还原，508–509
OPENDATASOURCE 函数，182
OPENQUERY 函数，182
OPENROWSET(BULK) 语句，175, 180–182
OPENTRANSACTION 命令 (DBCC)，142
操作员
- 配置磁盘，26–27
- Hyper-V 支持，6
- I/O 子系统，403
- 规划安装，3–4

操作员
- 关于，478
- 其他信息，481
- 管理，478–480
- 通知，484

Oracle 数据库，318
孤立用户，210–211
OUTPUTBUFFER 命令 (DBCC)，143

### P

页面错误/秒计数器，404–405
页级压缩，132–134, 246
页对象，443
页读取/秒计数器，404
页还原，509–511
页写入/秒计数器，404
PAGEIOLATCH_EX 等待类型，453
PAGEIOLATCH_SH 等待类型，453
PAGEIOLATCH_UP 等待类型，453
寻呼机通知，478
页/秒计数器，405
PAGE_VERIFY 数据库选项，69
分页，监视，403–404
PARAMETERIZATION 数据库选项，69
部分包含的数据库，129–130, 217
分区函数，137, 139
分区方案，137
分区列，137
分区索引和表，137–140
密码。另请参阅 SQL 登录名
路径管理，部署，84–86
PATH 次要 XML 索引，425
对等复制，302, 309–311
性能分析报告，454–457
性能仪表板安装报告安装程序，455
性能事件组，382
性能监视器
- 关于，372–374
- 捕获数据，374–376
- 创建数据收集器集，376
- 课程摘要和复习，376–378
- 练习，376–377
- 启动，374–375

性能
- 其他信息，17
- 应用程序角色和，218–219
- 案例场景，222–223
- 创建 SQL 登录名，194
- 数据库，230–240
- 数据库引擎和，27
- 数据库角色和，211–216, 233–236
- 数据库用户和，209
- 设计课程，200–201
- 终结点和，289
- 用于 KILL 命令，456
- 分区表和索引，138
- 最小特权原则，218
- SQL Server 代理，467, 469
- SQL Server 导入和导出向导，176
- 幻影读，446

物理磁盘：平均磁盘队列长度计数器，375, 403–404
物理磁盘：磁盘时间百分比计数器，403
Ping.exe 命令，44
计划的手动故障转移，349
计划
- 关于，2
- 服务器基准测试，19–23
- 容量约束，15
- 案例场景，54
- 核心模式安装，17–19
- 设计安装，7–8
- 为数据库设计存储，13–14
- 评估安装要求，2–7
- 为报告识别待用数据库，15
- 课程摘要和复习，23–25
- 练习，21–23
- 可伸缩性注意事项，8–9
- 安全注意事项，15–17
- 收缩和增长数据库，9–13

请确认操作对话框，339
基于策略的管理，215–216, 264–269
策略对象，264
PolicyAdministratorRole 数据库角色，216, 266
端口规则
- 终结点防火墙规则，284–285

Power View 报表设计器，112
PowerPivot 功能，112–114, 426
PowerShell。另请参阅 Windows PowerShell
主数据文件，13
主数据库，346, 493, 511
主文件组，14, 125
主副本，360
主 XML 索引，360
优先级
- 关于，420, 422
- 为高效检索设计，424–425
- 次要 XML 索引和，431

最小特权原则，218
专用配置文件，76
特权时间百分比计数器，406
PROCACHE 计数器 (DBCC)，143
进程：页面文件/秒计数器，405
进程：工作集计数器，406
进程
- 处理器时间百分比计数器，202
- 处理器：特权时间百分比计数器，406
- 处理器：处理器时间百分比计数器，372, 406, 452
- 处理器：用户时间百分比计数器，406
- 处理器对象，372
- 处理器队列长度计数器，373, 375, 406–407
- 处理器时间百分比计数器，372, 406, 452

处理器
- 捕获性能数据，374–376
- 识别瓶颈，454
- 安装要求，4
- 监视使用情况，406-407, 435

配置程序规则，41
PROPERTY 次要 XML 索引，425
过程
- SQL Server 代理，467
- SSIS，167

公共数据库角色，233-234
公共固定服务器角色，202
公共配置文件，76
发布服务器和发布
- 关于，300
- 备份数据库，492
- 发布数据库，169-170
- 还原数据库，312

### Q

查询和查询
- 死锁和，450
- 动态管理视图，390-391
- 索引，421-423, 426-427
- 查询优化器，419, 428, 436, 438
- 查询统计历史记录报告，399-400
- 查询统计系统数据收集器集，400
- 线程和，427

查询优化器
- 平衡树和，419
- 统计信息
  - 创建缺失索引，428
  - 跟踪缺失索引，437
  - 未使用的索引和，438
- 查询统计历史记录报告，399-400
- 查询统计系统数据收集器集，400

队列长度计数器，373, 375
队列长度，373, 375
仲裁失败，340

QUOTED_IDENTIFIER 数据库选项，69

### R

RAID 技术
- 为数据库设计存储，13
- 监视磁盘使用情况，404

RCSI（已提交读快照隔离）数据库选项，448

RDB（资源）数据库，492

已提交读隔离级别，446, 448

已提交读快照隔离 (RCSI) 数据库选项，448

只读文件组，236
READ 权限
- 数据库引擎和，27
- 服务帐户和，251

可恢复的辅助隔离级别，446
可读的辅助副本，352-353, 429, 450
READ_COMMITTED_SNAPSHOT 数据库选项，69
读取器-写入器死锁，450
RECEIVE 审核操作，257
RECEIVE 权限，231
RECOVERY 数据库选项，69
恢复间隔设置，495
恢复模型 (数据库)，282, 490-491
恢复点目标 (RPO)，490
恢复时间目标 (RTO)，490
RECURSIVE_TRIGGERS 数据库选项，69
REFERENCES 审核操作，257
REFERENCES 权限，231, 237
可重复读隔离级别，446, 448
替换进程级别令牌策略，467
复制的数据库
- 关于，7
- 备份，492-494
- 案例场景，320-321
- 控制，317-318
- 损坏风险要求，5
- 异构数据和，318
- 课程摘要和复习，320-321
- 合并复制，302, 311-314, 316
- 不用于复制选项，317-318
- 对等复制，302, 309-311
- 练习，318-320
- 主副本，360
- 复制体系结构，300-301
- 复制监视器，315-317
- 复制，512
- 辅助副本，352-353, 360, 429, 450, 494
- 快照复制，302-307
- 事务复制，302, 307-311, 316

复制监视器，315-317
报表服务。另请参阅 SSRS (SQL Server Reporting Services)
报表服务配置管理器，111
报告
- 配置更改历史记录报告，385
- 数据收集系统，396
- 磁盘使用情况摘要报告，399-400
- 已安装的 SQL 功能发现报告，38
- 性能分析，454-457
- 查询统计历史记录报告，399-400
- 服务器活动历史记录报告，399-400
- 升级顾问，159

保留关键字，81




- 重置账户锁定计数器（组策略）后，241
- 资源调控器
  - 关于，86–87
  - 分类注意事项，89–91
  - 禁用，87
  - 监视，95
  - 资源池，87–88
- 资源调控器属性对话框，87
- 资源池
  - 关于，87–88
  - 工作负荷组和，88–89
- 资源(RDB)数据库，492
- 还原数据库对话框，506, 508
- 还原数据库语句
  - WITH MOVE选项，283–284, 510
  - WITH RECOVERY选项，510
  - WITH REPLACE选项，512
- RESTORE/LOAD权限，231
- RESTORE LOG WITH NORECOVERY语句，284
- 还原页面对话框，510
- 还原数据库
  - 关于，283–284, 504–508
  - 案例场景，517
  - 检查数据库状态，512–513
  - 文件组还原，508–509
  - 课程摘要与复习，514–515
  - 页面还原，509–511
  - 规划还原序列，505
  - 练习，513–514
  - 复制数据库，512
  - 系统数据库，511–512
  - 使用TDE，511
- 受限用户模式，507
- REVERT语句，232–233
- REVOKE语句，204, 232
- RID对象，443
- 角色切换，291–292
- 根节点(B树)，418–419
- 行级压缩，131–132
- ROW_OVERFLOW_DATA分配单元类型，429–430
- rowversion数据类型，427
- RPO(恢复点目标)，490
- RTO扩展，114
- RTO(恢复时间目标)，490
- 运行对话框，374

### S

- SAN(存储区域网络)
  - 关于，329
  - 使用iSCSI发起程序连接，331–332
- 可伸缩性，规划安装，8–9
- 横向扩展方法，9
- 纵向扩展方法，9
- 排程作业，475–476
- 架构 - 新建对话框，237
- 架构模式，446
- SCHEMA_OBJECT_ACCESS_GROUP审核操作组，255–256
- SCHEMA_OBJECT_CHANGE_GROUP审核操作组，255–256
- SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP审核操作组，255–256
- SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP审核操作组，255–256
- 架构，236–237
- 脚本，使用脚本迁移SQL登录名，170–171
- 搜索
  - 全文，5, 7
  - 变格，425
  - 语义，7, 425
- 次要数据文件，13, 125
- 次要数据库，15, 346
- 次要副本
  - 备份，494
  - 配置，352–353
  - 只读，352–353, 429, 450
  - 用于的SQL Server Management Studio，360
  - 用于的Transact-SQL，352, 360
- 次要XML索引
  - 关于，420, 422
  - 设计用于高效检索，424–425
  - 主要XML索引和，431
- 可保护资源
  - 关于，230–233
  - 其他信息，231
  - 确定有效权限，238
  - 在架构之间移动，237
- 安全套接层(SSL)，481
- 安全审核事件组，382
- 安全目录视图，246–247
- 安全注意事项
  - 通用准则符合性，264
  - 拒绝服务器访问，200–201
  - 课程摘要与复习，247–249
  - 监视数据访问权限，230–240
  - 练习，247
  - 最小权限原则，218
  - SQL登录名和，194–201
  - SQL Server代理，469
  - SSIS和，114–115
  - 安全疑难解答，241–247, 272
- 安全日志，250–251
- 安全主体
  - 身份验证问题，241

- 安全管理员固定服务器角色
- 数据库角色，209–221, 233–236
- 数据库用户，209–222
- 确定有效权限，238
- 架构和，236–237
- 服务器审核规范，258
- 服务器角色，258
- 服务器，94, 165, 101–208
- SQL登录名，170–173, 194–201, 205–206
- 安全管理员固定服务器角色，202
- SELECT审核操作，257
- 选择数据库用户或角色对话框，212
- 选择登录名对话框，209
- 选择对象类型对话框，235
- SELECT权限
  - 关于，231
  - 拒绝，238
  - 数据库角色和，237
  - 为批量操作准备数据，181
- 选择服务器登录名或角色对话框，203
- SELECT语句
  - 检查数据库状态，512–513
  - INTO子句，175, 182–183
  - GROUP BY子句，183
  - UNION子句，183
- 选择用户或组对话框，195
- 序列化，425
- 可串列化隔离级别，446–448
- 服务器活动历史记录报表，399–400
- 服务器活动系统数据收集集，400
- 服务器审核规范
  - 关于，253
  - 配置，254–257
  - 创建，257–259
  - 练习，270
- 服务器审核，创建，251–253, 269
- ServerGroupAdministratorRole数据库角色，216

- ServerGroupReaderRole数据库角色，216
- SERVER_OBJECT_CHANGE_GROUP审核操作组，255
- SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP审核操作组，255
- SERVER_OBJECT_PERMISSION_CHANGE_GROUP审核操作组，255
- SERVER_OPERATION_GROUP审核操作组，255
- SERVER_PERMISSION_CHANGE_GROUP审核操作组，255
- SERVER_PRINCIPAL_CHANGE_GROUP审核操作组，255
- SERVER_PRINCIPAL_IMPERSONATION_GROUP审核操作组，255
- SERVER_ROLE_MEMBER_CHANGE_GROUP审核操作组，255
- 服务器
  - 基准测试，19–21
  - 主服务器，481–482
  - 目标服务器，481–482
- SERVER_STATE_CHANGE_GROUP审核操作组，255
- 服务帐户
  - 其他信息，17
  - Analysis Services和，107–108
  - 默认，15–16
  - 生成安全审核策略和，250–251
  - SQL Server代理，467–469
- 服务级别协议(SLA)，490
- 服务主体名称(SPN)，16, 347
- 会话属性对话框，451
- Set-SqlHadrEndpoint cmdlet，354
- SET STATISTICS语句，426
- 安装管理员固定服务器角色，202
- 设置统计信息命令。另请参阅SQL Server 2012安装对话框
  - /ACTION选项，33, 160
  - 添加和删除功能，37–38
  - /AGTSVCSTARTUPTYPE选项，34
  - /ASSVCACCOUNT选项，34
  - /ASSVCPASSWORD选项，34
  - /ASSYSDADMINACCOUNTS选项，34
  - /ASSYSMONITOR选项，33
  - /FEATURES选项，33
  - /IACCEPTSQLSERVERLICENSETERMS选项，33
  - /INSTANCENAME选项，33
  - /ISSVCACCOUNT选项，34
  - /ISSVCPASSWORD选项，34
  - 通过批处理文件启动，39
  - 网络共享权限，27
  - /PID选项，33
  - /QS选项，33
  - 重建系统数据库，512

- /ROLE选项，33
- /RSSVCACCOUNT选项，34
- /RSSVCPASSWORD选项，34
- 服务器核心示例，18
- /SQLSVCACCOUNT选项，34
- /SQLSVCSPASSWORD选项，34
- /SQLSYSADMINACCOUNTS选项，34
- 共享功能
  - 关于，7
  - 部署，84
  - 示例，7–8
  - 安装，114
- 共享锁模式，444–445, 448
- SharePoint
  - 部署和配置共享服务，112–113
  - Reporting Services外接程序，7
  - 备份要求，112
- SHOWCONFIG命令(DBCC)，143
- SHOW_STATISTICS命令(DBCC)，143
- 收缩数据库对话框，12
- SHRINKDATABASE命令(DBCC)，12, 142
- SHRINKFILE命令(DBCC)，12, 142
- 收缩数据库大小，11–13, 68–69, 71, 78
- 信号等待时间，454
- 简单恢复模式(数据库)，490
- 64位
  - Itanium架构和，154
  - 规划安装，4
- SQL Server导入和导出向导，176
- 服务级别协议(SLA)，490
- SMO(服务器管理对象)，384
- SMTP协议，72
- 快照代理，303, 312
- 快照隔离级别，447–448, 457
- 快照
  - 关于，302–303
  - 配置，303–305
  - 配置订阅，305–307
  - 练习，319
  - 压缩，303
  - 生成，303
  - 迁移数据库和，161
  - 统计信息和，429
- 源
  - 其他信息，6
  - 规划安装，6
  - SharePoint，112
- 软件更新
  - 应用到实例，80
  - 部署，84–86
  - 删除，85–86
- sp_add_alert存储过程，472
- sp_addumpdevice存储过程，496
- sp_add_job存储过程，477
- sp_add_jobobserver存储过程，477
- sp_add_jobstep存储过程，477
- sp_add_operator存储过程，479
- sp_addschedule存储过程，213, 234
- sp_add_subscription存储过程，213, 234
- sp_addtype存储过程，477
- sp_attach_db存储过程，477
- sp_attach_single_file_db存储过程，477
- sp_autostats存储过程，477
- sp_configure存储过程，75, 263–264, 495
- sp_cycle_errorlog存储过程，94
- sp_dbcmmonitoraddmonitoring存储过程，294
- sp_dbmonitorchangemonitoring存储过程，294
- sp_dbmonitoringresults存储过程，294
- sp_detach_db存储过程，162, 164
- sp_estimate_data_compression_savings存储过程，134
- sp_help_revlogin存储过程，171
- sp_helpsrvrole存储过程，202
- sp_helpsrvrolemember存储过程，202
- sp_helpuser存储过程，171
- sp_spaceused存储过程，482
- SPN(服务主体名称)，16, 347
- SQL登录名
  - 关于，194
  - 其他信息，196
  - 修改现有密钥身份验证，199
  - 非对称密钥身份验证，199
  - 证书身份验证，198
  - 数据库用户和，209
  - 拒绝服务器访问，200–201
  - 课程摘要与复习，206–208
  - 登录相关目录视图，199–200
  - 管理，194–201
  - 迁移，170–173
  - 练习，205–206
  - 删除，200
  - SQL Server 2008，197–198, 200
  - Windows身份验证，195–196, 246
- SQL可管理性对象方法，165, 167
- SQL Server 2012
  - 按版本划分的功能，2
  - 安装，26–54
  - 迁移到，154–174
  - 监视，389–394
  - 规划安装，2–25




- SQL Server: 缓冲区管理器: 缓存命中率计数器, 406
- SQL Server: 缓冲区管理器: 每秒页面读取数计数器, 404
- SQL Server: 缓冲区管理器: 每秒页面写入数计数器, 404
- SQL Server: 缓冲区管理器: 总页面数计数器, 406
- SQL Server: 缓冲区管理器: 服务器总内存 (KB) 计数器, 406
- SQL Server 2005, 从该版本升级, 155
- SQL Server 2008, 从该版本升级, 156

### SQL Server Agent
- 关于, 466
- 其他信息, 466
- 大小写敏感, 516
- 创建代理帐户, 467-469
- 复制数据库向导, 165
- 错误日志, 471
- 执行作业, 466-471
- 课程总结与复习, 484-486
- 管理警报, 471-473
- 管理作业, 474-481
- 监视多服务器环境, 481-482
- 实践练习, 483-484
- 安全, 469
- SQL Server Agent 属性对话框, 468, 470, 479

### SQL Server Auditing
- 关于, 250-251
- 操作组和操作, 253-257
- 其他信息, 251
- 审核规范, 257-259
- 创建服务器审核, 251-253
- 数据库审核规范, 259-261
- 课程总结, 270-271
- 实践练习, 269-270
- 查看审核视图和函数, 261-262

- SQL Server 身份验证的登录名, 197-198
- SQL Server 联机丛书 (BOL), 5
- SQL Server 浏览器服务, 243-244
- SQL Server 配置管理器, 119, 354-355, 467-468

### SQL Server Data Tools (SSDT)
- 关于, 8
- 软件要求, 6
- SSIS 支持, 35

- SQL Server 数据库引擎。另请参阅数据库引擎

### SQL Server Import and Export Wizard (DTSWizard.exe)
- 关于, 175-176
- 其他信息, 178
- 选择数据源页, 176-177
- 列映射页, 178
- 保存并运行包页, 178
- 指定表复制或查询页, 177

### SQL Server Installation Center
- 访问, 36, 81
- 高级部分, 39
- 安装部分, 28-29, 81
- 安装组件, 334-338
- 工具部分, 38

- SQL Server 实例。另请参阅实例 (SQL Server)
- SQL Server Integration Services。另请参阅 SSIS (SQL Server Integration Services)

### SQL Server Management Studio (SSMS)
- 活动监视器, 389, 392, 452-453
- 将文件组添加到数据库, 126
- 应用程序角色和, 218
- 备份设备和, 495-496
- 配置分发向导报告, 385
- 配置数据收集, 397
- 配置主服务器, 481
- 配置使用 Windows 身份验证的镜像, 285-287
- 配置 SQL Server Agent, 470
- 包含的数据库和, 129-130
- 创建警报, 471-473
- 创建和修改索引, 430-431
- 创建可用性组侦听器, 358-359
- 创建凭据, 235-237
- 创建作业, 476-477
- 创建策略, 265
- 创建架构, 237
- 创建服务器审核规范, 257-258
- 创建服务器审核, 252-253
- 凭据和, 204
- 循环错误日志, 93-94
- 数据压缩和, 133
- 数据库配置和, 259
- 数据库邮件和, 73
- 数据库选项和, 70
- 数据库属性和, 128
- 数据库角色和, 212-213, 215, 234-235
- 数据库用户和, 209, 212-213, 215
- 禁用自动故障转移, 292
- 扩展事件查看器, 451
- 文件表和, 121
- 全文索引和, 116
- 转到脚本函数, 170
- 生成数据库镜像监视器, 294
- 管理操作员, 479-480
- 操作数据库, 12, 161-162, 168
- 在文件组之间移动索引, 127
- 页面还原, 509-510
- 分区表和, 138-139
- 执行备份, 497-500
- 执行强制故障转移, 351
- 执行手动故障转移, 350
- 基于策略的管理和, 265
- 复制监视器和, 315–317
- 资源调控器和, 86–87
- 资源池和, 88
- 还原数据库, 283–284, 505–508
- 安全和, 283, 360
- 服务器角色和, 203
- SQL 登录名和, 195, 197, 199–200
- SQL Server 导入和导出向导和, 176
- 事务日志备份和, 500
- 事务复制和, 308–309
- 更新维护计划, 435–436
- 工作负载组和, 88–89

### SQL Server Agent
- 关于, 379
- 使用 SQL Server Agent 捕获活动, 379–384
- 课程总结与复习, 387–388
- 实践练习, 386–387
- SQL 跟踪和, 384–385

- SQL Server Reporting Services。另请参阅 SSRS (SQL Server Reporting Services)

### SQL Server 2012 Setup dialog box
- 分析服务配置页, 107
- 数据库引擎配置页, 5, 31–32, 83
- 默认实例页, 31
- 错误报告页, 32
- 功能选择页, 28, 30, 82, 109, 301
- 安装配置规则页, 32
- 安装规则页, 30
- 安装类型页, 36, 81–82
- 实例配置页, 30–31, 82–83
- 许可条款页, 30
- 实践练习, 45–52
- 先决条件页, 30
- 准备安装页, 32, 40
- 报表服务配置页, 109–110
- 选择功能页, 37
- 服务器配置页, 31
- 安装程序角色页, 30, 113
- 安装程序支持规则页, 30, 81

- SQL 跟踪编程接口, 384–385, 451
- SQLAgentOperatorRole 数据库角色, 216, 469
- SQLAgentReaderRole 数据库角色, 216, 469
- SQLAgentUserRole 数据库角色, 216
- SQLCmd.exe 命令, 44
- SQLIO 工具, 19
- SQLIOsim 实用程序, 20–21
- SQLIOstress 实用程序, 20
- sql_variant 数据类型, 427

### SSDT (SQL Server Data Tools)
- 关于, 8
- 软件要求, 6
- SSIS 支持, 35

### SSIS (SQL Server Integration Services)
- 配置数据收集, 397
- 配置端口规则, 42
- 配置程序规则, 41–42
- 配置程序规则, 114–115
- 部署更新, 84–115
- 支持的功能, 35
- 硬盘要求, 5
- 安装, 34–36
- msdb 角色和, 215–216
- MSDTC 和, 71
- 属性对话框, 115
- 预配帐户, 167
- SQL Server 导入和导出向导支持, 176

- SSL (安全套接字层), 481
- SSMS。另请参阅 SQL Server Management Studio (SSMS)

### SSRS (SQL Server Reporting Services)
- 关于, 7
- 其他信息, 110
- 配置端口规则, 42
- 配置程序规则, 42
- 部署和配置, 108–111
- 硬盘要求, 5
- 先决条件, 123
- 报表设计器功能, 6
- SharePoint 外接程序, 7
- SQL Server 实例和, 61
- 编写自定义报表, 399

- 标准化数据库, 68–71, 128
- 待机数据库, 15

### statistics
- 关于, 428–429
- 自动选项, 428–429
- 索引内部和, 429–430
- 移动行溢出数据, 430
- 实践练习, 440
- 更新, 435–436

- 等待和队列方法, 453

### storage area networks (SANs)
- 关于, 329
- 使用 iSCSI 发起程序连接, 331–332

### storage considerations
- 合并索引, 426
- 数据压缩, 131–135
- 对于新数据库, 13–14
- Windows Server 2008 R2, 329–331

- 存储过程事件组, 382
- 存储过程。另请参阅特定存储过程
- 伸展群集, 339

### subscribers and subscriptions
- 关于, 300
- 配置, 305–307
- 还原数据库, 512

### SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP
- 审核操作组, 255, 257

- SUCCESSFUL_LOGIN_GROUP 审核操作组, 255
- suspect_pages, 454
- Switch-SqlAvailabilityGroup cmdlet, 350–351
- 同步提交模式 (AlwaysOn 可用性组), 348
- sysadmin 固定服务器角色, 94, 165, 201
- sys.symmetric_keys 目录视图, 244
- sys.certificates 目录视图, 244
- sys.database_audit_specifications 目录视图, 261
- sys.database_audit_specifications_details 目录视图, 262
- sys.database_mirroring 目录视图, 292–293
- sys.database_mirroring_endpoints 目录视图, 245, 353
- sys.database_permissions 目录视图, 216, 247
- sys.database_principals 目录视图, 216, 247
- sys.database_role_members 目录视图, 216, 247
- sys.dm_db_index_actions 动态管理视图, 261
- sys.dm_db_index_physical_stats 动态管理视图, 429–430, 433
- sys.dm_db_missing_index_group_stats 动态管理视图, 511
- sys.dm_db_missing_index_details 动态管理视图, 431
- sys.dm_db_missing_index_columns 动态管理函数, 437
- sys.dm_db_missing_index_details 动态管理视图, 437
- sys.dm_db_missing_index_groups 动态管理视图, 437
- sys.dm_db_missing_index_group_stats 动态管理视图, 437
- sys.dm_db_uncontained_entities 动态管理视图, 129
- sys.dm_exec_requests 动态管理视图, 449
- sys.dm_exec_sessions 动态管理视图, 264, 391
- sys.dm_hadr_auto_page_repair 动态管理视图, 511
- sys.dm_os_waiting_tasks 动态管理视图, 391, 454
- sys.dm_os_wait_stats 动态管理视图, 391, 453
- sys.dm_server_audit_status 动态管理视图, 261
- sys.dm_tran_database_transactions 动态管理视图, 448
- sys.dm_tran_locks 动态管理视图, 448–449
- sys.dm_tran_session_transactions 动态管理视图, 448
- sys.dm_waiting_tasks 动态管理视图, 449
- sys.endpoints 目录视图, 245
- sys.http_endpoints 目录视图, 245
- sys.key_encryptions 目录视图, 244
- sysmail_add_account_sp 存储过程, 75
- sysmail_configuration_sp 存储过程, 75
- sysmail_delete_account_sp 存储过程, 247
- syspolicy_conditions 视图, 268
- syspolicy_policies 视图, 268
- syspolicy_policy_categories 视图, 268
- syspolicy_policy_execution_history 视图, 268
- syspolicy_policy_execution_history_details 视图, 268
- syspolicy_policy_group_subscriptions 视图, 268
- syspolicy_system_health_state 视图, 268
- sys.server_audits 目录视图, 261
- sys.server_audit_specifications 目录视图, 261
- sys.server_audit_specification_details 目录视图, 261
- sys.server_permissions 目录视图, 246
- sys.server_principals 目录视图, 200, 242, 246
- sys.server_role_members 目录视图, 202, 246
- sys.service_broker_endpoints 目录视图, 245
- sys.sql_logins 目录视图, 200, 246
- sys.sql_modules 目录视图, 129
- sys.symmetric_keys 目录视图, 244, 288
- sys.system_components_surface_area_configuration 视图, 247
- sys.tcp_endpoints 目录视图, 245
- 系统: 处理器队列长度计数器, 373, 375, 406–407
- 系统: 总处理器时间百分比计数器, 406
- System Center Data Protection Manager, 499
- 系统配置检查器, 21–22

### system databases
- 备份, 491–492
- 还原, 511–512

- 系统监视器, 390
- 系统对象, 373
- 系统对象, 373
- system_health 会话, 451

### T

- 表设计器, 116, 431
- TABLE 对象, 443

### tables
- 聚集索引键和, 421
- 列存储索引和, 428
- 数据压缩, 131–135
- 文件组和, 125
- 索引和, 144, 343, 446
- 分区, 137–140

- 表设计器, 116, 431





- 临时, 429
- 未使用的索引, 437–438
- XML 索引和, 424–425
- 表格模式 (Analysis Services), 106
- 尾部日志备份, 505, 507, 509
- TAKE OWNERSHIP 权限
  - 关于, 231
  - 用于终结点, 246
  - 保护对象免受修改, 236
- 磁带驱动器, 496
- 目标对象, 265
- 目标服务器, 481–482
- TargetServersRole, 468
- TDE (透明数据加密), 135–137, 148, 511
- telnet 实用工具, 44
- tempdb 数据库
  - 关于, 68
  - 备份, 492
  - FileTables 和, 122
  - 还原, 511
  - TDE 和, 135
  - 临时表和, 429
- 模板
  - 数据收集器集, 376
  - 数据库, 68, 128
  - SQL Server Profiler 支持, 380
  - 跟踪, 383–384
- 临时表, 429
- 测试
  - 校验和, 498
  - 连接, 40–44
- text 数据类型, 425, 427, 435
- 32 位处理器, 安装规划, 4
- 线程
  - 死锁和, 450
  - 查询和, 427
- 生存时间 (TTL), 347
- timestamp 数据类型, 428
- 总页数计数器, 406
- 总处理器时间百分比计数器, 406
- 服务器总内存 (KB) 计数器, 406
- 跟踪列, 383
- TRACEOFF 对话框, 379–381
- TRACE_CHANGE_GROUP 审计操作组, 255
- TRACEOFF_GROUP (DBCC), 144
- TRACECON 命令 (DBCC), 144
- 跟踪和跟踪活动
  - 阻塞, 449
  - 死锁, 450–451
  - 扩展事件探查器, 385–386
  - 筛选, 383
  - 课程总结和复习, 387–388
  - 实践练习, 386–387
  - 查看输出, 385
  - 使用 SQL Server Profiler, 379–384
  - 使用 SQL Trace, 384–385
  - 跟踪模板, 383–384
- TRACESTATUS 命令 (DBCC), 143
- 跟踪 SQL Server 索引, 437
- Transact-SQL
  - 活动监视器支持, 389
  - 用于应用程序角色, 219
  - 向对象分配权限, 232
  - 用于 autoclose 选项, 71
  - 用于可用性组侦听器, 359
  - 用于可用性组, 358
  - 用于备份压缩, 490
  - 用于 C2 审计模式, 263
  - 用于更改操作模式, 290
  - 用于分类, 90
  - 用于通用标准合规性, 264
  - 用于配置可用性模式, 348
  - 使用证书身份验证配置镜像, 288–289
  - 使用 Windows 身份验证配置镜像, 285
  - 用于包含的数据库, 130
  - 用于包含的用户, 216–217
  - 复制和导出数据, 175
  - 创建和修改索引, 431
  - 创建备份设备, 496
  - 用于凭据, 204
  - 循环错误日志, 94
  - 用于数据压缩, 133–135
  - 用于数据库审计规范, 260–261
  - 用于数据库角色, 214
  - 用于数据库用户, 220
  - 用于数据库, 152, 168
  - 拒绝服务, 200–201
  - 用于动态管理函数, 390–391
  - 用于动态管理视图, 390–391
  - 用于终结点, 245–246
  - 用于 FILESTREAM, 119, 121
  - 用于 FileTables, 120–121
  - 强制服务切换, 292
  - 用于完整恢复模式, 282
  - 生成死锁图, 436
  - GROUP BY 子句, 426
  - 识别瓶颈, 454
  - 用于索引, 425–427, 430, 434, 437
  - KILL 命令, 456–457
  - 管理作业, 474
  - 修改权限, 238–239
  - 在文件组之间移动索引, 127
  - 在架构之间移动可保护资源, 237
  - ORDER BY 子句, 426

### 事务日志备份
  - 用于资源调控器, 87
  - 用于资源池, 88
  - 用于还原数据库, 283–284
  - 查看跟踪输出, 385
  - 用于辅助副本, 352, 360
  - 用于服务器审核, 250, 258
  - 用于服务器审核, 252
  - 用于服务器角色, 202, 204
  - 用于 SQL 登录名, 196, 198–200
  - 事务日志备份, 500
  - 身份验证故障排除, 242
  - 用于非包含对象, 129
  - 更新统计信息, 435
  - 查看备份历史记录, 501
  - 用于工作负载组, 89
- 事务日志备份, 487–488, 504, 511
- 事务
  - 关于, 13
  - 备份, 140, 487–488
  - 数据库检查点和, 494
  - 事务范围, 442
- 事务复制
  - 关于, 302, 307–309
  - 对等, 302, 309–311
  - 实践练习, 313–320
  - 事务监视器和, 316
- 事务
  - 关于, 442
  - 阻塞和, 449
  - 死锁和, 450–451
  - 隔离级别, 446–448
  - 锁定和, 443, 445
- 传输方法 (复制数据库向导), 165
- 透明数据加密 (TDE), 135–137, 148, 511
- 故障排除
  - 关于, 241–244
  - 案例方案, 408–409
  - 证书, 244–245
  - 并发问题, 442–458
  - 使用数据收集器工具, 395–402
  - 终结点, 245–246
  - 故障转移群集, 340–341
  - 识别瓶颈, 403–408
  - 密钥, 244–245
  - 缺失的索引, 389–394
  - 使用性能监视器, 372–378
  - 安全, 241–249, 272
  - 使用 SQL Server Profiler, 379–388
  - 使用 SQLIO 工具, 19
- TRUSTWORTHY 数据库选项, 69
- TSQL 事件组, 382
- TTL (生存时间), 347

### U
- 非包含对象, 129
- Unicode 压缩, 132
- UNION ALL 语句, 428
- uniqueidentifier 数据类型, 427
- 唯一化符 (聚集索引), 421
- 未使用的空间, 437–438
- UPDATE 审计操作, 257
- 更新锁模式, 444–445, 448
- UPDATE 权限
  - 关于, 231
  - 数据库角色和, 237
  - 保护对象免受修改, 236
- 更新统计信息任务对话框, 436
- UPDATEUSAGE 命令 (DBCC), 142
- 升级顾问
  - 关于, 157–158
  - 确认升级顾问设置页, 159
  - 连接参数页, 158
  - 示例报告, 159
  - SQL Server 组件页, 158
  - SQL Server 参数页, 158–159
  - 欢迎使用 SQL Server 2012 升级顾问页, 158
  - 升级顾问分析向导, 158–159
- 升级镜像数据库, 294–295
- 升级到 SQL Server 2012。另请参阅 迁移到 SQL Server 2012
- 用户帐户控制对话框, 81
- 用户定义的服务器角色, 203–204, 206
- 用户时间百分比计数器, 406
- USER_CHANGE_PASSWORD_GROUP 审计操作组, 255, 257
- USER_DEFINED_AUDIT_GROUP 审计操作组, 255, 257
- USEROPTIONS 命令 (DBCC), 143
- Users 组, 114

### V
- VALUE 次要 XML 索引, 425
- varbinary 数据类型, 425, 427, 435
- varchar 数据类型, 425, 427, 435
- VertiPaq 引擎技术, 426
- VHD (虚拟硬盘), 331
- VIEW DATABASE STATE 权限, 390
- VIEW DEFINITION 权限, 231, 237
- VIEW SERVER STATE 权限, 390, 452, 456
- 视图。另请参阅 目录视图
- 虚拟帐户, 16, 112
- 虚拟硬盘 (VHD), 331
- 虚拟内存管理器 (VMM), 405
- 虚拟网络名称 (VNN), 347
- 虚拟化要求, 安装规划, 6–7
- VMM (虚拟内存管理器), 405
- VNN (虚拟网络名称), 347

### W
- 等待类型, 453
- 等待任务指标, 452
- 等待和队列方法, 453–454
- Windows 身份验证
  - 关于, 242–243
  - 镜像数据库和, 285–287
  - 镜像终结点和, 354
  - 用于 SQL 登录名, 195–196, 246
- 带高级安全的 Windows 防火墙, 44, 329
- Windows Server 故障转移群集
  - 硬盘要求, 5
  - 硬链接先决条件, 17
- Windows Live Messenger 即时通讯客户端, 479
- Windows 管理接口 (WMI), 376
- Windows Messenger 服务, 479
- Windows PowerShell
  - 添加辅助副本, 360
  - 可用性组侦听器和, 359
  - 可用性组, 355
  - 创建, 354
  - 故障转移群集和, 332, 340, 350–351
  - Server Core 先决条件, 17
  - ServerManager 模块, 26
  - 软件要求, 6
- Windows Server 2008 R2
  - 创建故障转移群集, 332–334
  - iSCSI 发起程序和, 331–332
  - 多子网故障转移群集, 339
  - 先决条件, 342
  - 仲裁作为存储, 329–331
- Windows Server 更新服务 (WSUS), 84
- Windows 系统资源管理器 (WSRM), 91–93
- Windows 更新, 84
- WMI (Windows 管理接口), 376
- 工作集计数器, 406
- 工作负载组, 87–89
- WRITE 权限, 251
- 写入者-写入者死锁, 450
- WSRM (Windows 系统资源管理器), 91–93
- WSUS (Windows Server 更新服务), 84

### X
- xml 数据类型
  - 关于, 422
  - 列存储索引和, 427
  - 联机索引重生成操作和, 435, 438
  - XML 索引和, 424–425
- XMLA
  - 关于, 420, 422
  - 可用性, 431
  - 设计用于高效检索, 424–425
- xml_deadlock_report 事件, 451

## 关于作者

![](img/59f8a99a90772f125fba7c8bc5614a94_620_0.png)

ORIN THOMAS，MCITP、MCT、MVP，是一位作者、培训师和经常性公开演讲者，为 Microsoft Press 撰写了十余本书。除了拥有 MCITP 服务器管理员和企业管理员认证外，Orin 还是 Microsoft vTSP，以及墨尔本安全与基础设施小组的召集人。他最近的著作涉及 Windows 7 和 Exchange Server 2010。您可以在 Twitter 上关注 Orin @orinthomas。

![](img/59f8a99a90772f125fba7c8bc5614a94_620_1.png)

PETER WARD 是 WARDY IT Solutions 的首席技术架构师，该公司由他于 2005 年创立。WARDY IT Solutions 自 2009 年起每年均荣获 Microsoft Data Platform 年度合作伙伴奖，并自 2012 年起成为 Deloitte Technology Fast 500 成员。Peter 是 SQL Server 事件上备受推崇的演讲者，是备受追捧的 SQL Server 顾问，也是一位为澳大利亚一些最大的 SQL Server 站点提供解决方案的培训师。自 2006 年起，他因技术卓越和对 SQL Server 社区的承诺而被认可为 Microsoft 最有价值专家。

![](img/59f8a99a90772f125fba7c8bc5614a94_620_2.png)

BOB TAYLOR 是 Microsoft MCA/MCM 计划的首席项目经理。他拥有多项行业认证，包括 Microsoft Certified Architect (2005/2008)、Microsoft Certified Master (2005/2008)、MCITP、MCSD.NET、MCT 和 MCSE。bob 的 IT 职业生涯开始于 39 多年前，当时他在穿孔卡上编写 FORTRAN 程序（他还在基于鼓的计算机上编写过汇编语言程序）。得益于作为业务线程序员、经理、软件工程副总裁和数据库技术总监的经验，他了解整个开发生命周期。bob 于 20 世纪 90 年代初开始使用 SQL Server 4.21a 版本，并参与开发了 10 多项 Microsoft Certified Professional 认证考试。您可以在 http://blogs.msdn.com/bobTaylor 上找到 bob 的博客。

bob 名字的独特拼写源于他既是魔术师 (http://www.majikbybob.com) 也是心灵术师 (http://www.classicclairvoyant.com)——这是他从事时间比软件开发更长的两件事。




## 贡献者

![](img/59f8a99a90772f125fba7c8bc5614a94_621_0.png)

尼尔·汉布利（NEIL HAMBLY）是一名数据库架构师和 SQL 专业人士，拥有超过 13 年的 SQL Server 经验，从 6.5 版一直到最新的 2012 版本。尼尔曾在主要机构（BBC、ABN AMRO、ACCENTURE）和市场领先的中小型公司担任过多种数据库职务。他拥有 DBA、开发人员和架构师角色的经验。尼尔目前也是 SQL 会议、网络广播和本地用户组的常客演讲者。作为英国 SQL Server London PASS 分会领导，尼尔经常在英国及国际活动中进行演示。他热爱学习和教授 SQL。

## 练习。练习。练习。通过。

![](img/59f8a99a90772f125fba7c8bc5614a94_622_0.png)

## 使用 MeasureUp® 获取更多练习，轻松通过考试！

你已经练习过——但练习得足够吗？本书随附的光盘包含出版商提供的数十道高质量题目，助你入门。MeasureUp 在 MeasureUp.com 提供包含 100 多道全新不同题目的额外练习测试。使用我们的练习测试，你一定能通过考试——保证。

- 基于性能的模拟题目——类似于 Microsoft 考试中的题目——可在线获取或下载。
- 学习模式可帮助你通过详细答案和参考资料复习材料，找出需要进一步学习的领域。
- 认证模式模拟限时考试环境。

立即获取认证！在 www.measureup.com 购买完整的练习测试。

有关安装培训工具包中 CD 软件的提示，请访问 MeasureUp.com 的常见问题解答部分。有关 CD 物理状况内容的信息，请访问 microsoft.com/learning/end of training/format-books-support.aspx。

## 购买 MeasureUp 练习测试立减 20%！

使用 MeasureUp 练习测试备考 IT 专业人员、开发人员或 Office 认证考试，我们保证你准备好通过考试。结账时使用此优惠码，购买 MeasureUp 练习测试立减 20%：

优惠码：MSP020112

www.measureup.com

![](img/59f8a99a90772f125fba7c8bc5614a94_622_1.png)

![](img/59f8a99a90772f125fba7c8bc5614a94_622_2.png)

## 你觉得这本书怎么样？

我们想听听你的意见！

要参与简短的在线调查，请访问：

microsoft.com/learning/booksurvey

告诉我们这本书在多大程度上满足了你的需求——哪些方面效果良好，我们还可以改进什么。你的反馈将帮助我们不断改进我们的书籍和学习资源，供你使用。

提前感谢你的反馈！

![](img/59f8a99a90772f125fba7c8bc5614a94_623_0.png)
