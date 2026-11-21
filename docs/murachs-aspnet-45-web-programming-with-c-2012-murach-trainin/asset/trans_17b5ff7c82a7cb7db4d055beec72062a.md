

## 如何设置文件和数据库选项

"Publish Web"对话框的"Settings"选项卡（如图21-5所示）可让你设置与已发布文件和应用程序使用的数据库相关的选项。此外，如果你已为应用程序定义了自定义配置，可以从"Configuration"下拉列表中选择它。

第一个文件发布选项"Remove Additional Files at Destination"可让你从服务器中删除先前部署但不再包含在项目中的文件。第二个选项"Precompile During Publishing"会导致应用程序在部署前进行编译。如果选择此选项，"Configure"链接将变为可用。如果单击此链接，将显示一个对话框，可让你设置与预编译部署相关的其他选项。你最可能使用的选项是"Allow Precompiled Site to be Updatable"，它决定部署的文件是否可以更新。此选项默认处于选中状态。

最后一个文件发布选项"Exclude Files from the App_Data Folder"决定是否将App_Data文件夹中的文件部署到服务器。在此示例中，我选择了此选项，因为App_Data文件夹包含Halloween数据库的文件，我不想部署这些文件。

如果应用程序使用数据库，并且在部署应用程序时连接该数据库的信息会发生更改，可以在提供的组合框中输入新的连接字符串。或者，可以单击省略号按钮，然后使用显示的对话框创建连接字符串。这与你在第13章中看到的"Add Connection"对话框的工作方式类似。完成后，请确保选中"Use This Connection String at Runtime"选项。

你还可以将应用程序使用的数据库部署到指定服务器。为此，请选择"Update Database"选项。这将部署数据库架构。要部署数据，需要编写SQL脚本，然后在单击"Configure Database Updates"链接时将该脚本添加到显示的对话框中。

## 如何预览要部署的文件

"Publish Web"对话框的"Preview"选项卡可让你显示将要部署的文件列表。为此，请在此选项卡中单击"Start Preview"按钮。然后，当列表显示时，可以取消选中不想部署的任何文件的复选框。

## 如何发布网站

此时，可以单击"Publish"按钮来发布网站并将部署选项保存到配置文件中。或者，可以单击"Close"按钮在不发布网站的情况下保存配置文件。然后，准备好部署时，可以从"Web One Click Publish"工具栏的"Publish"下拉列表中选择该配置文件，然后单击"Publish Web"按钮。

## "Publish Web"对话框的"Settings"选项卡

![](img/5851b0288f4f8850a77a096ee3768af3_710_0.png)

## 说明

- 若要删除先前部署且不再包含在项目中的文件，请选择"Remove Additional Files at Destination"选项。
- 若要在部署应用程序之前对其进行编译，请选择"Precompile During Publishing"选项。还可以单击"Configure"链接来设置一个选项，该选项决定部署的文件是否可更新。
- 如果不想部署App_Data文件夹中的文件（例如用于测试的数据库），请选择"Exclude Files from the App_Data folder"选项。
- 如果web.config文件定义了一个或多个连接字符串，这些字符串的名称将显示在"Settings"选项卡的"Databases"部分中。然后，如果应用程序在部署时将使用不同的连接字符串，可以输入该字符串，或单击带有省略号的按钮以显示可用于创建该字符串的对话框。
- 如果输入或创建新的连接字符串，请确保选中"Use This Connection String at Runtime"选项，以便更新web.config文件中的连接字符串。
- 若要从应用程序使用的数据库创建数据库架构，请选择"Update Database"选项。若要向数据库添加数据，请创建自定义SQL脚本，单击"Configure Database Updates"链接，并将脚本添加到显示的对话框中。

## 如何创建和使用安装程序

部署Web应用程序的另一种方法是开发一个设置项目，该项目创建一个标准的Windows安装程序，可用于在IIS服务器上安装Web应用程序。为了说明安装程序的使用，以下主题使用了随Visual Studio附带的名为InstallShield Limited Edition的免费产品。

## 如何使用InstallShield创建设置项目

若要为Web应用程序创建InstallShield项目，首先打开包含要部署的Web项目的解决方案。然后，如图21-6所述，将InstallShield项目添加到解决方案中。在此示例中，可以看到名为Ch14ProductListSetup的InstallShield项目已添加到Ch14ProductList应用程序的解决方案中。

在继续之前，你应该意识到InstallShield不会随Visual Studio自动安装。因此，你需要单独下载并安装它。为此，请在"Add New Project"对话框中选择显示的"Enable InstallShield Limited Edition"选项（它替代了InstallShield项目模板），然后单击"OK"按钮。接着，按照显示的网站上的说明进行操作。

使用InstallShield配置设置项目的最简单方法是使用此图中显示的"Project Assistant"。该助手由表中总结的七个页面组成。要显示这些页面，可以单击窗口底部的链接，也可以单击右箭头和左箭头按钮以移动到下一页和上一页。

"Application Information"页面可让你指定公司、应用程序名称和应用程序版本等常规信息。"Installation Requirements"页面可让你指定要安装应用程序的操作系统以及应用程序正常工作所需的任何软件。例如，如果应用程序使用.NET Framework 4.5的功能，可以将其选为先决条件。但是，请注意，目前可以作为先决条件包含的唯一SQL Server版本是SQL Server 2008 Express SP1。这是因为SQL Server 2008 Express R2和SQL Server 2012 Express无法从安装程序中安装。

"Application Files"页面可让你指定要部署的文件。你将在片刻后了解如何使用此页面。"Application Shortcuts"页面可让你为应用程序创建快捷方式，"Application Registry"页面可让你指定要添加到Windows注册表的条目。不过，对于Web应用程序，你不太可能使用这些页面。

最后，"Installation Interview"页面可让你指定安装应用程序时显示哪些对话框。例如，可以显示带有许可协议的对话框，也可以显示允许用户输入姓名和公司的对话框。还可以设置一个选项，使安装完成时启动应用程序。

## InstallShield项目助手

![](img/5851b0288f4f8850a77a096ee3768af3_712_0.png)

## 项目助手的七个页面

| 页面 | 说明 |
| :--- | :--- |
| Application Information | 可让你指定有关应用程序的常规信息。 |
| Installation Requirements | 可让你指定所需的软件和操作系统。 |
| Installation Architecture | InstallShield LE中不可用。 |
| Application Files | 可让你指定要安装的应用程序文件。 |
| Application Shortcuts | 可让你为应用程序创建快捷方式。 |
| Application Registry | 可让你指定应添加到Windows注册表的条目。 |
| Installation Interview | 可让你指定安装期间显示的对话框。 |

## 说明

- 若要创建设置项目，请打开包含要部署的应用程序的解决方案，并选择"FILE→Add→New Project"命令以显示"Add New Project"对话框。然后，展开"Other Project Types"组，选择"Setup and Deployment"，选择"InstallShield Limited Edition Project"模板，输入项目名称，然后单击"OK"。
- 首次创建InstallShield项目时，将显示"Project Assistant"。可以使用此助手的页面按上述方式配置项目。还可以使用解决方案资源管理器中编号节点下的子节点来设置"Project Assistant"中不可用的配置选项。

