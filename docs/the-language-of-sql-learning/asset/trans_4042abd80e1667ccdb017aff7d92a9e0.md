

## 开始使用 Microsoft SQL Server

以下内容介绍了在 Windows 计算机上安装 Microsoft SQL Server 免费版本的步骤。请注意，由于计算机上已安装软件的不同，具体步骤可能会有所变化。主要步骤分为两步：

- 1. 安装 SQL Server 2016 Express。
- 2. 安装 SQL Server 2016 Management Studio Express。

Microsoft SQL Server 2016 Express 允许你创建数据库。SQL Server 2016 Management Studio Express 是一个图形界面，允许你发出 SQL 命令来与服务器及你创建的数据库进行交互。

### 安装 SQL Server 2016 Express

安装 SQL Server 2016 Express 的步骤如下。

- 1. 访问 microsoft.com/en-us/server-cloud/products/sql-server-editions。
- 2. 在 EXPRESS（精简版）下，选择 DOWNLOAD（下载）。
- 3. 登录你的 Microsoft 账户。如果你没有账户，请创建一个。
- 4. 选择你的语言，然后点击 DOWNLOAD（下载）。
- 5. 下载完成后，运行下载的文件。接受建议的下载位置，然后点击 OK（确定）。
- 6. 选择安装类型 BASIC（基本）。
- 7. 选择 ACCEPT（接受）以接受许可条款。
- 8. 接受安装位置，并点击 NEXT（下一步）。
- 9. 下载完成后，安装将自动开始。
- 10. 安装完成后，选择 CLOSE（关闭）。

完成上述步骤后，你将已安装 SQL Server 2016 安装中心。

### 安装 SQL Server 2016 Management Studio Express

安装 SQL Server 2016 Management Studio Express 的步骤如下：

- 1. 打开随 SQL Server 2016 Express 一起安装的 SQL SERVER 2016 INSTALLATION CENTER（SQL Server 2016 安装中心）应用程序。
- 2. 在左侧窗格中选择 INSTALLATION（安装），然后选择 INSTALL SQL SERVER MANAGEMENT TOOLS（安装 SQL Server 管理工具）。
- 3. 选择 DOWNLOAD SQL SERVER MANAGEMENT STUDIO (SSMS)（下载 SQL Server 管理工作室 (SSMS)）。
- 4. 下载完成后，点击 RUN（运行），然后点击 INSTALL（安装）。
- 5. 安装完成后，点击 CLOSE（关闭）。

完成上述步骤后，你将安装若干新的软件应用程序，包括 SQL Server 2016 Management Studio。

### 使用 SQL Server 2016 Management Studio Express

当你打开 SQL Server 2016 Management Studio 应用程序时，首先会看到一个“连接到服务器”窗口。此窗口允许你建立与已安装的 SQL Server 2016 Express 实例的连接。

服务器名称将显示你安装的 SQLEXPRESS 实例，身份验证将显示 Windows 身份验证。服务器类型为数据库引擎。

点击 CONNECT（连接）按钮。

连接后，你需要创建一个数据库来使用。为此，请找到窗口左侧的对象资源管理器窗格，右键点击 DATABASES（数据库）行，然后选择 NEW DATABASE（新建数据库）。在“新建数据库”窗口中，在数据库名称框中输入一个名称（例如，FirstDatabase）。点击 OK（确定）按钮。现在你可以在 Databases（数据库）下看到你的新数据库。

要执行任何所需的 SQL 代码，请突出显示你的数据库，然后点击 NEW QUERY（新建查询）按钮。将打开一个新的查询窗口。你可以输入任何 SQL 代码，然后点击 EXECUTE（执行）按钮。如果在查询窗口中输入了多条 SQL 语句，你可以突出显示任意数量的单独语句，并仅执行突出显示的部分。查询结果将在查询执行后显示在结果窗格或消息窗格中。如果有数据要显示，它将显示在结果窗格中；否则，状态消息将显示在消息窗格中。

## 开始使用 MySQL

以下内容介绍了在 Windows 或 Mac 计算机上安装 MySQL 免费版本的步骤。请注意，由于计算机上已安装软件的不同，具体步骤可能会有所变化。需要安装的主要软件分为两部分：

- 1. 安装 MySQL Community Server（MySQL 社区服务器）。
- 2. 安装 MySQL Workbench，版本 5.2 或更高版本。

MySQL Community Server 允许你创建数据库。MySQL Workbench 是一个图形界面，允许你发出 SQL 命令来与服务器及你创建的数据库进行交互。在撰写本文时，MySQL Community Server 的版本为 5.7。MySQL Workbench 的版本为 6.3。

### 在 Windows 上安装 MySQL

此过程将在 Windows 计算机上安装 MySQL Community Server 和 MySQL Workbench。

安装步骤如下：

- 1. 访问 dev.mysql.com/downloads。
- 2. 在 MySQL Community Server 标题下，点击 DOWNLOAD（下载）。
- 3. 选择 MICROSOFT WINDOWS（微软 Windows）平台，点击 WINDOWS (x86, 64-bit) MSI INSTALLER（Windows (x86, 64位) MSI 安装程序）旁边的 DOWNLOAD（下载）按钮，然后再次点击 DOWNLOAD（下载）。
- 4. 如有需要，登录 Oracle 网页账户，或创建一个新账户。否则，点击 JUST START MY DOWNLOAD（直接开始我的下载）。下载完成后，选择 RUN（运行）按钮。安装设置向导将开始。
- 5. 在许可协议窗格中，接受条款并点击 NEXT（下一步）。
- 6. 在选择安装类型窗格中，选择 DEVELOPER DEFAULT（开发人员默认）选项，然后点击 NEXT（下一步）。这将同时安装 MySQL Server 和 MySQL Workbench。点击 NEXT（下一步）。
- 7. 如果显示检查要求窗格，可能会注明满足要求所需的额外安装。点击 EXECUTE（执行）以安装缺少的软件。当缺少软件的安装完成后，点击 NEXT（下一步）。
- 8. 在安装窗格中，点击 EXECUTE（执行）。当所有软件安装完成后，点击 NEXT（下一步）。
- 9. 在产品配置窗格中，点击 NEXT（下一步）。
- 10. 在类型和网络窗格中，接受所有默认值并点击 NEXT（下一步）。
- 11. 在账户和角色窗格中，输入密码，然后点击 NEXT（下一步）。
- 12. 在 Windows 服务窗格中，接受所有默认值并点击 NEXT（下一步）。
- 13. 在插件和扩展窗格中，接受所有默认值并点击 NEXT（下一步）。
- 14. 在应用服务器配置窗格中，点击 EXECUTE（执行），完成后点击 FINISH（完成）。
- 15. 在产品配置窗格中，点击 NEXT（下一步）。
- 16. 在连接到服务器窗格中，点击 CHECK（检查）以验证 root 用户密码，然后点击 NEXT（下一步）。
- 17. 在应用服务器配置窗格中，点击 EXECUTE（执行）。配置完成后，点击 FINISH（完成）。
- 18. 在产品配置窗格中，点击 NEXT（下一步）。
- 19. 在安装完成窗格中，点击 FINISH（完成）。

完成上述步骤后，你将已安装 MySQL Community Server 和 MySQL Workbench。

### 在 Mac 上安装 MySQL

此过程将在 Mac 计算机上安装 MySQL Community Server 和 MySQL Workbench。

- 1. 访问 dev.mysql.com/downloads。
- 2. 在 MySQL Community Server 标题下，点击 DOWNLOAD（下载）。
- 3. 选择 MAC OS X 平台，然后点击 DMG ARCHIVE（DMG 存档）文件旁边的 DOWNLOAD（下载）按钮。
- 4. 如有需要，登录 Oracle 网页账户，或创建一个新账户。否则，点击 JUST START MY DOWNLOAD（直接开始我的下载）。下载完成后，打开下载的 DMG 文件，然后打开其创建的 PKG 文件。MySQL Community Server 的安装设置向导将开始。在介绍窗格中，点击 CONTINUE（继续）。
- 5. 在许可窗格中，点击 CONTINUE（继续），然后点击 AGREE（同意）。
- 6. 在安装类型窗格中，点击 INSTALL（安装）。请注意你获得的任何临时密码。
- 7. 在摘要窗格中，你将看到一条安装完成的 messages。MySQL Community Server 现已安装。点击 Close（关闭）。如有需要，可以通过选择 Mac 系统偏好设置应用程序中的 MySQL 图标随时停止或重启此服务。
- 8. 返回 dev.mysql.com/downloads。
- 9. 在 MySQL Workbench 标题下，点击 DOWNLOAD（下载）。
- 10. 选择 MAC OS X 平台，然后点击 DMG ARCHIVE（DMG 存档）文件旁边的 DOWNLOAD（下载）按钮。再次点击以开始下载。下载完成后，打开下载的 DMG 文件。在弹出的窗口中，将 MySQLWorkbench.app 图标拖放到应用程序文件夹。等待复制完成。
- 11. 打开 Mac 系统偏好设置应用程序并点击 MySQL 图标。如果 MySQL 服务器尚未运行，请点击按钮启动 MySQL 服务器。

### 使用 MySQL Workbench

在首次安装后第一次打开 MySQL Workbench 时，你需要建立与已安装的 MySQL Server 实例的连接。

要创建连接，请在 Database（数据库）菜单下选择 Connect to Database（连接数据库）。在存储连接下拉列表中，选择你安装的实例，然后输入你之前为用户创建的密码。

创建连接后，你需要创建一个数据库来使用。为此，请点击菜单栏下标有 CREATE A NEW SCHEMA IN THE CONNECTED SERVER（在连接的服务器中创建新架构）的图标。输入所需的数据库名称，然后点击 APPLY（应用）。这将生成一个创建新架构的脚本。点击 APPLY（应用）以运行脚本。然后，你将看到新数据库位于导航窗格中的架构列表下。然后你应该返回到 Database（数据库）菜单下的 Manage Connections（管理连接），并将你刚刚创建的数据库输入为默认架构。然后你可以突出显示该数据库，并创建一个新的查询以针对该数据库运行任何所需的 SQL。

在查询窗格中输入 SQL 语句后，点击 EXECUTE（执行）按钮，该按钮看起来像一个闪电符号。如果你在窗口中输入了多条语句，你可以突出显示单条语句，并仅执行突出显示的部分。

查询结果将在查询执行后显示在输出或结果窗格下。如果有数据要显示，它将显示在结果窗格中；否则，状态消息将显示在输出窗格下。

