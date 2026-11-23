

![](img/4b094f2fedf2a850ca45ab75a3c83389_1013_0.png)

## FIGURE 36-1

最初，你有几个可用选项。在云中，你可以发布到 Microsoft Azure App Service 或 Microsoft Azure 虚拟机。你可以导入之前创建的发布设置（以 .publishsettings 文件形式）。或者，你可以发布到 IIS、FTP 站点或文件夹。
为了跟随本章内容，请选择 IIS、FTP 等目标。然后你将进入发布对话框中的“连接”选项卡（如图 36-2 所示）。

![](img/4b094f2fedf2a850ca45ab75a3c83389_1014_0.png)

## FIGURE 36-2

此向导中的“连接”选项卡使你能够定义到部署目标的连接。发布方法的几个选项决定了你在对话框窗口下半部分看到的内容：Web Deploy、Web Deploy 包、FTP 和文件系统。文件系统选项使你能够输入要发布的 Web 应用程序的目标位置（文件系统中的一个目录）。FTP 选项提供相同的功能，但还允许你输入 FTP 凭据。Web Deploy 选项使你能够指定服务 URL 和目标 URL，以及作为发布目标的站点/应用程序组合。如果需要，可以提供凭据。Web Deploy 包选项将通常通过 Web Deploy 部署的内容打包为 Zip 文件。因此，你不需要识别目标系统，只需指定将要创建的文件的路径即可。

“设置”选项卡使你能够为部署配置一些其他设置。同样，发布方法将此步骤的内容分为两类。两类都使你能够指定将要部署的配置（默认为 Debug 和 Release）。此外，还有复选框可以删除目标中未部署的所有文件、预编译应用程序，并排除 App_Data 文件夹中的任何文件。并非所有选项都适用于所有发布方法。最后，Web Deploy 和 Web Deploy 包包含一个部分，用于启用与 Web 应用程序一起部署数据库（图 36-3）。

![](img/4b094f2fedf2a850ca45ab75a3c83389_1015_0.png)

## FIGURE 36-3

当你部署数据库时，发布向导会检查你的开发环境，并识别可能属于应用程序的任何数据库。这些将成为你在下拉列表中可以选择的选项。或者，你可以手动指定数据库连接。此外，还有复选框可让你使用新的连接信息更新 web.config 文件，并使用部署的数据库更新现有数据库的架构。如果你使用 Web Deploy 包选项，它会将所有必要文件以及安装和配置应用程序包所需的所有元数据打包到一个 Zip 文件中。然后，可以通过 IIS 7.0/8.0 管理界面、命令行、PowerShell cmdlet 或直接从 Visual Studio 安装此 Zip 文件。此过程的最后一步是单击“保存”按钮。这实际上执行两个操作。首先，它将发布配置文件保存在你的项目中。其次，它执行发布。根据发布类型，你可能需要以管理员权限登录到 Visual Studio。执行 Web Deploy 时即属此情况。

## 发布到 Azure

Visual Studio 2017 具有许多功能，可让你更轻松地将开发与 Microsoft Azure 集成。发布过程是其中一个领域，大量以前手动的步骤已合并为一个无缝过程。要将 Web 应用程序发布到 Azure，首先选择 Microsoft Azure App Service 作为发布目标。你还需要指定是要创建新的 App Service 还是部署到现有的 App Service。这是通过图 36-4 中可见的单选按钮完成的。

![](img/4b094f2fedf2a850ca45ab75a3c83389_1017_0.png)

## FIGURE 36-4

无论你选择创建新服务还是使用现有服务，都需要指示你的 Azure 帐户。在图 36-5 和 36-6 的右上角，有一个包含 Visual Studio 所知晓的 Microsoft 帐户的下拉列表。你可以选择与要使用的 Azure 订阅关联的帐户并提供凭据（由图 36-5 中的“重新输入凭据”链接指示）。

![](img/4b094f2fedf2a850ca45ab75a3c83389_1018_0.png)

## FIGURE 36-5

![](img/4b094f2fedf2a850ca45ab75a3c83389_1019_0.png)

## FIGURE 36-6

要使用现有的 App Service，你需要提供图 36-5 中显示的信息。
- 选择现有应用服务所在的订阅。
- 之前定义的应用服务列表出现在底部的框中。
- 选择所需的应用服务，然后单击“确定”。
创建新的应用服务时，需要其他信息。
图 36-6 说明了你必须提供的信息类型。
作为创建过程的一部分，你需要为网站选择一个唯一的名称。它会被输入到“Web 应用名称”字段中，并立即检查其有效性。对话框中的其他选项包括创建 Web 应用所在的订阅（如果你的帐户关联了多个订阅）、将创建 Web 应用的区域以及应用服务计划。应用服务计划值用于指定你想要创建的应用服务的大小。在此情况下，“大小”标识核心数量、可用 RAM 以及一些其他功能（例如过渡区域的数量以及是否支持自动缩放）。最佳选项取决于你预期的流量量、该流量的模式（稳定 vs 突发）以及你需要的管理功能。单击“新建”按钮将打开一个对话框（图 36-7），让你指定大小。

![](img/4b094f2fedf2a850ca45ab75a3c83389_1020_0.png)

## FIGURE 36-7

创建应用服务计划对话框包括“服务”选项卡，其内容如图 36-8 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_1021_0.png)

## FIGURE 36-8

此选项卡用于定义属于你的应用程序和应用服务的其他服务。最初，你在图 36-6 中指定的应用服务计划会出现在图 36-8 的下方列表中。对于此示例，你只需包含它。但是，如果你的应用程序需要，可以向部署添加更多 Azure 资源。图 36-8 的上方列表将 SQL Database 显示为一个选项。如果单击该条目右侧的加号，系统将提示你输入 Azure 创建 SQL Database 资源所需的信息。然后，该资源将与你的部署关联。单击“创建”按钮会在 Azure 中创建 Web 应用。完成后，你将返回到本章“发布 Web 应用程序”部分中描述的“连接”选项卡。不同之处在于，与你的新 Web 应用相关的所有详细信息都已填写，你已准备好转到“设置”选项卡。一旦提供了发布的其余详细信息，单击“发布”按钮将把你的 Web 应用程序项目的输出提升到 Azure，并使你的 Web 应用准备好接受请求。

## Web 项目安装程序

除了使用发布向导工具外，你还可以创建标准 Windows Installer 包来管理 Web 应用程序或网站部署。你可以使用第 35 章“打包和部署”中介绍的同一 Windows Installer 工具包 (WiX) 组件来完成此操作。但是，对于 Web 项目来说，仅将文件移动到目标机器是不够的。安装还需要创建虚拟目录。幸运的是，WiX 支持此功能。请考虑此处显示的 .wxs 文件：

```
<?xml version="1.0" encoding="UTF-8"?>
<Wix xmlns="http://schemas.microsoft.com/wix/2006/wi"
xmlns:iis="http://schemas.microsoft.com/wix/IIsExtension">
<Product Id="381ED4A8-90AA-49F5-9F63-CD128B33895C"
Name="Sample Web App"
Language="1033" Version="1.0.0.0"
Manufacturer="Professional Visual Studio 2017"
UpgradeCode="A8E5F094-C6B0-46E5-91A1-CC5A8C65079D">
<Package InstallerVersion="200" Compressed="yes"/>
<Media Id="1" Cabinet="SampleWebApp.cab"
EmbedCab="yes"/>
<Directory Id="TARGETDIR" Name="SourceDir">
<Directory Id="ProgramFilesFolder">
<Directory Id="WebApplicationFolder"
Name="MyWebApp">
<Component Id="ProductComponent"
Guid="80b0ee2a-a102-46ec-a456-33a23eb0588e">
<File Id="Default.aspx" Name="Default.aspx"
Source="..\SampleWebApp\Default.aspx"
DiskId="1"/>
<File Id="Default.aspx.cs"
Name="Default.aspx.cs"
Source="..\SampleApp\Default.aspx.cs"
DiskId="1"/>
<iis:WebVirtualDir Id="SampleWebApp"
Alias="SampleWebApp"
```
