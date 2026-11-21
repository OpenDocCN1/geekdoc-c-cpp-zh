

## 如何创建和查看安装程序的安装文件

当你完成 InstallShield 项目的配置后，构建它以生成用于安装应用程序的文件。默认情况下，会生成一个名为 setup.exe 的单一文件。然后，你可以将该文件存储在中央位置（例如服务器上），并可以从任何计算机运行它以在该计算机上进行安装。

不过，在执行此操作之前，你需要知道生成时 setup.exe 文件的存储位置。要查找该位置，可以单击 InstallShield 工具栏上的“Open Release Folder”按钮（即带有文件夹图标的按钮）。例如，在图 25-11 中，你可以看到 Future Value 应用程序的安装文件存储在 FutureValueSetup 项目的项目目录下的 FutureValueSetup\Express\SingleImage\DiskImages\DISK1 子目录中。

如果你想从 CD 或 DVD 部署应用程序，也可以这样做。在这种情况下，需要从“Solution Configurations”组合框中选择 CD_ROM 或 DVD-5 选项。（InstallShield 项目的默认选项是 SingleImage。）然后，在构建项目时，编译器将生成你需要的所有文件，包括 setup.exe 文件，你可以将这些文件刻录到 CD 或 DVD。

### Future Value 应用程序的安装文件

![](img/02fb839fef7d0d6dbcc9389ed7c298da_800_0.png)

## 描述

- 若要创建安装程序的安装文件，请在“Solution Explorer”中选择 InstallShield 项目，并选择 Build▶Build ProjectName 命令。
- 默认情况下，构建 InstallShield 项目时会生成一个名为 setup.exe 的单一文件（如上所示）。然后，你可以执行该文件来安装应用程序。
- 如果要从 CD 或 DVD 安装应用程序，可以在“Standard”工具栏的“Solution Configurations”组合框中选择 CD_ROM 或 DVD-5 选项。然后，可以将生成的文件刻录到 CD 或 DVD。
- 若要查看 InstallShield 项目生成的安装文件，请单击 InstallShield 工具栏上的“Open Release Folder”按钮。

图 25-11 如何创建和查看安装程序的安装文件

## 如何使用安装程序安装应用程序

当用户双击安装程序的 exe 文件时，将显示类似于图 25-12 所示的 InstallShield 向导。如果你之前安装过 Windows 应用程序，应该已经熟悉这种类型的向导。此图显示了默认显示的 InstallShield 向导的两个步骤。第一步显示默认的版权警告，第二步显示安装设置摘要。根据你在配置 InstallShield 项目时选择的选项，这两个步骤之间可能会显示其他步骤。例如，你可以包含一个带有许可协议的对话框，以及一个允许用户输入其姓名和公司名称的对话框。

当用户单击“Install”按钮时，安装将开始并显示安装进度。最后，当应用程序成功安装后，将显示完成消息。然后，你可以单击“Finish”按钮结束 InstallShield 向导。

### InstallShield 向导的“Welcome”步骤

![](img/02fb839fef7d0d6dbcc9389ed7c298da_802_0.png)

### InstallShield 向导的“Ready to Install”步骤

![](img/02fb839fef7d0d6dbcc9389ed7c298da_802_1.png)

## 描述

- 若要启动安装，用户可以运行 Setup.exe 文件。这将显示一个标准设置向导，与大多数 Windows 应用程序的设置向导类似。

## 如何部署数据库应用程序

如果要部署的应用程序使用数据库，你需要确保每个用户都能访问该数据库。执行此操作的技术取决于数据库的存储位置以及你使用的部署技术。在接下来的两个主题中，你将学习如何在网络服务器和本地系统上部署使用数据库的应用程序。你还将学习如何同时使用 ClickOnce 部署和安装程序来执行此操作。

### 使用 ClickOnce 部署

如果你为一组通过局域网连接的用户开发了应用程序，则希望将数据库存储在网络服务器上。然后，你需要在应用程序中设置连接字符串，使其指向该服务器。图 25-13 中显示的第一个连接字符串对此进行了说明。该连接字符串指的是名为 MMABooks 的数据库，该数据库运行在名为 DBSERVER 的网络服务器上的 SQL Server Express 数据库服务器上。

除了设置连接字符串之外，你还需要确保所有用户都有足够的权限来访问数据库。如果你需要在这方面获得帮助，应该联系网络管理员。

如果你开发的是专为单个用户设计的应用程序，则希望将数据库存储在用户的计算机上。为此，你需要将数据库文件添加到项目中。最佳时机是在开发项目时（参见第 18 章中的图 18-2）。然后，当你从此数据库创建数据源时，Visual Studio 将生成类似于此图中显示的第二个连接字符串。否则，如果你为存储在项目外部的数据库创建数据源，Visual Studio 将生成类似于此图中第一个连接字符串的连接字符串。在这种情况下，在部署应用程序之前，你需要将数据库添加到项目中，然后将连接字符串更改为类似于第二个连接字符串的形式。

此连接字符串将 DataDirectory 指定的目录中的数据库文件附加到在本地计算机上运行的 SQL Server Express LocalDB 实例。默认情况下，DataDirectory 指向包含项目输出文件的目录，通常是项目文件夹中的 bin\Debug 文件夹。你可能记得，从第 18 章可知，运行应用程序时 Visual Studio 会将数据库文件复制到此文件夹。但是，在部署应用程序时，DataDirectory 指向专门创建用于存放数据库文件的目录。

如果将数据库文件添加到项目中，该文件将自动包含在将要发布的文件列表中。例如，在此图的顶部，你可以看到包含 MMABooks 数据库的 Customer Maintenance 应用程序版本的“Application Files”对话框。此对话框包括数据库的 mdf 文件以及包含数据库日志信息的 ldf 文件。因为这两个文件的发布状态已设置

### 包含数据库文件的项目的“Application Files”对话框

![](img/02fb839fef7d0d6dbcc9389ed7c298da_804_0.png)

### 网络服务器上数据库的连接字符串

```
Data Source=DBSERVER\SqlExpress;Initial Catalog=MMABooks;Integrated Security=True
```

### 包含在项目中的数据库的连接字符串

```
Data Source=(LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\MMABooks.mdf;Integrated Security=True;Connect Timeout=30
```

## 描述

- 若要使用通过局域网可用的数据库，你需要确保连接字符串设置正确，并且所有用户都有适当的权限来访问数据库。为此，你可能需要将应用程序设为完全信任应用程序。
- 若要将数据库连同应用程序的其他文件一起部署到客户端，请将数据库文件添加到项目中。然后，该文件及任何相关文件都会列在“Application Files”对话框中，并且默认情况下会发布这些文件。
- 当你将数据库文件添加到项目中时，连接字符串将按上述第二个示例设置。然后，在部署应用程序时，该字符串中的 DataDirectory 将指向专门创建用于存放数据库文件的目录。
- 当你将数据库文件添加到项目中时，将启动“Data Source Configuration Wizard”。如果你已经为应用程序创建了数据源，则需要退出此向导，然后更改连接字符串，使其看起来像上述第二个连接字符串。

