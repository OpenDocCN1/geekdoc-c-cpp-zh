

# 将URL前缀为"rewritten.aspx/"，以便ASP.NET处理它们
RewriteRule (.*/) /rewritten.aspx/$1 [I]

在第2行，我们排除所有不希望由ASP.NET处理的文件。
我们已列出CSS、图像文件和ZIP文件。对于其他所有请求，我们
希望在第5行追加.aspx。

在请求被处理之前，我们将一些逻辑添加到Global.asax.cs中的Application_BeginRequest()，以从URL中剥离.aspx。

```
protected void Application_BeginRequest(Object sender, EventArgs e)
{
    if (app != null)
    {
        AppRelativeCurrentExecutionFilePath == "~/rewritten.aspx"
        app.Context.RewritePath(
            app.Request.Url.PathAndQuery.Replace("/rewritten.aspx", "")
        );
    }
}
```

该代码检查Request.AppRelativeCurrentExecutionFilePath中的rewritten.aspx文件，并使用String.Replace()将其删除。
现在，IIS 6.0可以在没有性能限制的情况下与ASP.NET MVC一起工作了。

## Windows Server 2008 R2、Windows 7和Vista上的IIS 7.0或7.5

这是所有配置中最简单的一个。运行“打开或关闭Windows功能”程序，并确保已选择ASP.NET、ISAPI扩展和ISAPI筛选器。你只需要确保网站的应用程序池选项设置为集成模式，然后就完成了！

在完成所有本地部署步骤后，我们可以利用所有这些自动化并开始生产部署。

## 12.3 部署到生产环境

将代码部署到生产环境涉及几个步骤。首先，我们需要通过FTP上传网站，然后将网站部署到IIS。有多种方法可以做到这一点（参见上一页的侧边栏），但我们将设置自动化部署。通过自动化这些步骤，我们将避免为每次部署手动执行此操作。这将使部署变得更加愉快。

## 使用FTP上传网站

远程文件上传可以通过Tigris社区任务中的FTP任务完成。为了更轻松地上传整个解决方案，我们还将文件压缩成zip文件。

```
Download BuildAndDeploy.Build.msbuild

<Target Name="Ftp" DependsOnTargets="Compile">

<ItemGroup>
<WebFiles Include="GetOrganized\*.*.*" />
</ItemGroup>

<Zip Files="@(WebFiles)" ZipFileName="GetOrganized.zip" />
<FtpUpload LocalFile="GetOrganized.zip"
RemoteUri="ftp://localhost/" RemoteFiles="GetOrganized.zip" />
</Target>
```

Zip任务接受要压缩的文件列表或匹配文件的模式。它还指定ZipFileName作为要创建的存档名称。创建存档后，我们使用FtpUpload任务上传它。它使用LocalFile属性上传单个文件。要连接的FTP站点使用RemoteUri属性指定。此示例连接到不安全的站点，因为未提供凭据。

要连接到安全站点，可以添加UserName和Password属性。

运行此任务将把网站上传到远程计算机。如果远程服务器上未安装MVC，则需要对Web项目文件完成额外步骤（参见下一页的侧边栏）。

上传网站后，我们需要远程执行一些MSBuild任务以完成部署。为此，我们将使用Microsoft提供的一个方便的命令行实用程序。

## 在命令行中执行远程管理

我们将使用一个名为PSTools的包，其中包含可执行文件psexec.exe，这是Microsoft TechNet提供的免费实用程序。5 此命令行实用程序允许你执行远程命令。

5. http://technet.microsoft.com/en-us/sysinternals/bb897553.aspx

## 在不安装MVC的情况下使用MVC

可以在未安装MVC的计算机上运行MVC应用程序。如果你在托管环境中运行，可能就是这种情况。在这些情况下，你需要采取一些额外步骤。将所有MVC库——System.Web.Mvc.dll、System.Web.Routing.dll和System.Web.Abstractions.dll——添加到lib目录。接下来，使用MSBuild或Visual Studio的解决方案资源管理器将这些文件复制到bin目录。这将确保你的应用程序运行不需要安装MVC。

psexec.exe利用远程计算机的$Admin共享，消除了手动安装服务器端程序的需要。

首先，尝试连接到本地计算机以确保一切正常，然后再连接到远程计算机。因此，在下面的示例中，只需指定计算机的IP地址即可开始。

下载zip文件后，将psexec.exe可执行文件放在Lib文件夹中。

首先，重要的是要测试本地计算机和远程服务器之间的连接是否正常。为此，我们将使用Windows net命令。以下是连接到远程文件共享的示例：

```
C:\Development\GetOrganized\Lib>
net use Z: \\192.168.0.100\$Admin /user:Administrator password
...
Drive Mounted Successfully.
```

在这里，我们使用net命令挂载IP地址为192.168.0.100的远程计算机上的$Admin文件共享。要传递凭据，我们指定用户名Administrator和密码password。驱动器成功挂载，因此我们可以使用psexec.exe。

有时会因为防火墙限制而出现问题。在这种情况下，请确保文件共享端口已打开，并且没有中间防火墙阻止文件共享发生。通常，如果你在同一域或网络上，这样效果最好，但也可以通过Internet完成。

接下来，我们可以调用psexec.exe来运行hostname之类的简单命令，它将输出计算机的友好名称。

```
C:\Development\GetOrganized\Lib> psexec \\192.168.0.100 -u Administrator -p password hostname ... hostname production_server_A
```

我们指示psexec连接到192.168.0.100并传递适当的凭据。最后一个参数是我们要在远程计算机上指定的命令。输出是我们发送的命令的回显以及远程计算机的主机名输出，即production_server_A。

现在让我们进入实际操作，开始远程执行MSBuild。我们将让远程服务器针对上一节中上传的FTP文件夹执行MSBuild：

```
C:\Development\GetOrganized\Lib> psexec \\192.168.0.100 -u Administrator -p password C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe ... C:\ftp\upload\Build.msbuild /t:Compile ... Error: C:\ftp\upload\Build.msbuild file not found
```

此示例使用psexec.exe在远程服务器上执行MSBuild目标Compile。与执行hostname的方式类似，这里我们执行MSBuild.exe，并同时传递构建文件Build.msbuild和目标Compile。

虽然MSBuild执行了，但它找不到我们的构建文件。这是因为它仍在zip文件中。要解压缩它，我们将分别上传构建文件，这是我们将在下一节中做的一部分。我们现在有远程调用MSBuild，但不得不手动执行命令。接下来，我们将使此命令与我们自己的MSBuild自定义任务一起工作。

## 构建用于远程执行的自定义MSBuild任务

为所需的任何自动化任务创建自定义MSBuild任务都很容易。在此示例中，我们将使用一个来封装psexec.exe，并允许我们在构建文件中包含其用法。

用于封装MSBuild任务的接口是Microsoft.Build.Framework.ITask。为了从日志记录角度简化工作，Microsoft还提供了一个名为Microsoft.Build.Utilities.Task的具体类。

要使用它们，需要将Microsoft.Build.Framework.dll和Microsoft.Build.Utilities.dll的引用添加到项目中。

只有一个方法需要**重写**，即Execute()。让我们来编写自定义任务：

```
public class RemoteTask : Task
{
    public string ExecutableLocation {get;set;}
    public string RemoteIP {get;set;}
    public string UserName {get;set;}
    public string Password {get;set;}
    public string WorkingDirectory {get;set;}
    public string RemoteCommand {get;set;}
    public string Parameters {get;set;}

    public override bool Execute()
    {
        string psExecCommand = ExecutableLocation + "\\\""
            + "psexec.exe";

        string psExecArguments = "\\\\" + RemoteIP
            + " -u " + UserName + " -p " + Password;

        string remoteCommand = "-w " + WorkingDirectory +
            "\\" + RemoteCommand + "\\" + Parameters;
        try
        {
            Process p = Process.Start(
                psExecCommand, psExecArguments + " " + remoteCommand);
            p.WaitForExit();
            return true;
        }
        catch (Exception e)
        {
            Log.LogError(e.Message);
            return false;
        }
    }
}
```

在类中设为公共的任何属性都可以通过XML标记访问。例如，RemoteIP的设置如下：

```
<RemoteTask RemoteIP="192.168.0.100" />
```

我们在RemoteTask中设置了六个属性，以对应所有会变化的内容，例如凭据、要执行的程序的位置及其参数。

在构建远程命令时，我们需要指定远程计算机上的工作目录是什么。我们使用开关 -w 用于

