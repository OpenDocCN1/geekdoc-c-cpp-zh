

![](img/9fdff676649c44eb6299d9627f96c2c3_537_0.png)

图 18-6

接下来，您将看到如图 18-7 所示的对话框，该对话框也出现在 Windows 7 及更旧的系统上。证书存在相同的问题，发布者未知。单击“更多信息”链接，用户可以获取有关证书的更多信息，并查看应用程序需要完全信任访问权限。如果用户信任该应用程序，他或她可以单击“安装”按钮来安装该应用程序。

![](img/9fdff676649c44eb6299d9627f96c2c3_537_1.png)

安装后，您可以在“开始”菜单中找到该应用程序，它也会列在控制面板的“程序和功能”中。

图 18-7

## ClickOnce 部署 API

使用 ClickOnce 设置，您可以配置应用程序以自动检查更新，如前面所述，但通常这样做并不实际。也许某些高级用户应该更早获得应用程序的新版本。如果他们对新版本满意，其他用户也应该有权接收更新。在这种情况下，您可以使用自己的用户管理信息数据库，并以编程方式更新应用程序。

对于以编程方式更新，可以使用 System.Deployment 程序集和 System.Deployment 命名空间中的类来检查应用程序版本信息并执行更新。以下代码片段（代码文件 MainWindow.xaml.cs）包含应用程序中“更新”按钮的点击处理程序。它首先通过检查 ApplicationDeployment 类的 IsNetworkDeployed 属性来确定应用程序是否为 ClickOnce 部署的应用程序。使用 CheckForUpdateAsync 方法，它确定服务器上（ClickOnce 设置指定的更新目录中）是否有较新版本可用。在接收到更新信息后，将触发 CheckForUpdateCompleted 事件。使用此事件处理程序，第二个参数（类型 CheckForUpdateCompletedEventArgs）包含有关更新、版本号以及是否为强制更新的信息。如果有可用更新，则通过调用 UpdateAsync 方法自动安装：

```
private void OnUpdate(object sender, RoutedEventArgs e)
{
    if (ApplicationDeployment.IsNetworkDeployed)
    {
        ApplicationDeployment.CurrentDeployment.CheckForUpdateCompleted +=
            (sender1, e1) =>
            {
                if (e1.UpdateAvailable)
                {
                    ApplicationDeployment.CurrentDeployment.UpdateCompleted +=
                        (sender2, e2) =>
                        {
                            MessageBox.Show("Update completed");
                        };
                    ApplicationDeployment.CurrentDeployment.UpdateAsync();
                }
                else
                {
                    MessageBox.Show("No update available");
                }
            };
        ApplicationDeployment.CurrentDeployment.CheckForUpdateAsync();
    }
}
```

使用部署 API 代码，您可以直接从应用程序手动测试更新。

## Web 部署

对于 Web 应用程序，控制器（MVC）或代码隐藏（Web Forms）的二进制文件，以及 HTML、JavaScript 文件、样式表和配置文件都需要部署。

部署 Web 应用程序最简单的方法是使用 Web Deploy。此功能既可用于本地 IIS，也可用于 Windows Azure 网站。使用 Web Deploy，会创建一个可以直接上传到 IIS 的包。此包是一个 zip 文件，包含 Web 应用程序所需的所有内容，包括数据库文件。

### Web 应用程序

为了演示 Web Deploy，创建了一个使用“Internet 应用程序”模板的新 ASP.NET MVC 4 项目。这会自动创建一个带有主页和关于页面的应用程序，包括登录和注册，如图 18-8 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_538_0.png)

图 18-8

### 配置文件

Web 应用程序的重要组成部分之一是配置文件。就部署而言，您需要考虑此文件的不同版本。例如，如果您为在本地系统上运行的 Web 应用程序使用不同的数据库，那么暂存服务器有一个特殊的测试数据库，当然生产服务器有一个实时数据库。这些服务器的连接字符串不同，就像调试配置不同一样。

如果您为这些场景创建单独的 Web.config 文件，然后向本地 Web.config 文件添加新的配置值，很容易忽略更改其他配置文件。

Visual Studio 提供了一种特殊功能来处理此问题。您可以创建一个配置文件，并定义该文件应如何转换到暂存和部署服务器。默认情况下，对于 ASP.NET Web 项目，在解决方案资源管理器中，您可以看到 Web.config 文件与 Web.debug.config 和 Web.release.config 并列。这两个后续文件仅包含转换。您也可以添加其他配置文件，例如，用于暂存服务器。这可以通过在解决方案资源管理器中选择解决方案，打开配置管理器，并添加新配置（例如，暂存配置）来完成。一旦有新配置可用，您就可以选择 Web.config 文件，并从上下文菜单中选择“添加配置转换”选项。这将添加一个以配置命名的配置转换文件，例如 Web.Staging.config。

转换配置文件的内容只是定义从原始配置文件的转换，例如，system.web 下的 compilation 元素被更改为移除 debug 特性，如下所示：

```
<system.web>
  <compilation xdt:Transform="RemoveAttributes(debug)" />
```

### 创建 Web Deploy 包

要定义 Web 应用程序的部署，项目属性提供“包/发布 Web”设置（见图 18-9）。使用配置，您可以选择仅发布运行应用程序所需的文件。这排除了所有 C# 源代码文件。其他选项是发布项目中的所有文件，或项目文件夹中的所有文件。

使用要部署的项目，您可以指定将与包一起包含的数据库，这些数据库在单独的“包/发布 SQL”选项卡中定义。在那里，您可以从配置文件导入数据库，并创建 SQL 脚本以创建架构并加载数据。这些脚本可以包含在包中，以便在目标系统上创建数据库。

“包/发布 Web”的其他配置选项是 zip 文件的名称和 IIS 应用程序的名称。将包部署到 IIS 时，包中定义的名称是默认名称，除非部署 Web 应用程序的管理员使用不同的名称将其覆盖。

![](img/9fdff676649c44eb6299d9627f96c2c3_539_0.png)

图 18-9

配置包后，可以选择解决方案资源管理器上下文菜单中的“发布”菜单来创建包。第一个对话框用于创建或选择配置文件。配置文件可用于将包部署到不同的服务器，例如，您可以定义一个配置文件用于部署到暂存服务器，另一个配置文件用于生产服务器。如果您的网站运行在 Windows Azure 网站上，可以从 Windows Azure 下载一个配置文件，并使用“发布 Web”工具将其导入。此配置文件包含服务器的 URL 以及用户名和密码。此向导的第二个对话框用于指定发布方法。有效选项包括创建 Web Deploy 包（即您现在所做的）、直接向服务器执行 Web Deploy，或使用 FTP、文件系统或 FrontPage 服务器扩展。图 18-10 显示了选定的“发布 Web”对话框，在此之后定义包位置和网站名称。“Web Deploy”对话框允许您指定应部署到包的配置。如果您之前创建了暂存配置，现在可用 Debug、Release 和 暂存 配置。

![](img/9fdff676649c44eb6299d9627f96c2c3_540_0.png)

图 18-10

完成向导并单击“发布”按钮后，将创建 Web Deploy 包。您可以打开它以查看包中的文件。如果 IIS 正在运行，您可以打开 IIS 管理器来部署 zip 文件并创建新的 Web 应用程序。

## Windows 8 应用

安装 Windows 8 应用完全是另一回事。对于常规 .NET 应用程序，如前面所示的 xcopy 部署，复制可执行文件和 DLL 是一种方法。这不适用于 Windows 8 应用。未打包的应用只能在具有开发者许可证的系统上使用。Windows 8 应用需要打包。这使得应用在 Windows Store 中可广泛提供。还有一种不同的选项可以在不将应用添加到 Windows Store 的环境中部署 Windows 8 应用。这称为侧载。鉴于所有这些选项，有必要创建应用包，所以让我们从这一点开始。

