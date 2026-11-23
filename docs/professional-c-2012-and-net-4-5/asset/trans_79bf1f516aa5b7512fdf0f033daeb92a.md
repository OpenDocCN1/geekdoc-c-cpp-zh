

## 创建应用包

Windows 8 应用包是带有 .appx 文件扩展名的文件，实际上只是一个 zip 文件。此文件包含所有 XAML 文件、二进制文件、图片和配置。你可以使用 Visual Studio 或命令行实用程序 MakeAppx.exe 创建包。

可以使用 Visual Studio 应用模板“Split App (XAML)”创建一个已包含一些核心功能的简单 Windows 8 应用，该模板位于 Windows Store 类别中。此模板包含两个可导航的页面。示例应用名为 WinSplitApp。

打包时重要的是 Assets 文件夹中的图片。文件 Logo、SmallLogo 和 StoreLogo 表示应用程序的徽标，应替换为自定义应用程序徽标。文件 Package.appxmanifest 是包含应用包所需所有定义的 XML 文件。打开此文件将调用包编辑器，该编辑器包含四个选项卡：“Application UI”、“Capabilities”、“Declarations”和“Packaging”。图 18-11 显示了“Packaging”对话框。在此处，你可以配置包名称、商店徽标、版本号和证书。默认情况下，仅创建一个用于测试目的的证书。在部署应用程序之前，必须将证书替换为 Windows 信任的证书颁发机构颁发的证书。

![](img/9fdff676649c44eb6299d9627f96c2c3_541_0.png)

图 18-11

“Application UI”选项卡允许配置应用程序名称、应用程序说明以及小型和宽幅徽标。可配置的功能因应用程序使用的系统功能和设备而异，例如“音乐库”或“网络摄像头”等。用户会被告知应用程序正在使用哪些功能。如果应用程序未指定其需要的功能，则在运行时不允许应用程序使用这些功能。使用“Declarations”选项卡，应用程序可以注册更多功能，例如，将其用作共享目标，或指定某些功能是否应在后台运行。

使用 Visual Studio，你可以在“解决方案资源管理器”中单击项目，并选择“商店 -> 创建应用包”上下文菜单来创建包。使用此“创建应用包”向导的第一个选择是指定应用程序是否应上传到 Windows Store。如果不是这种情况，可以使用侧加载来部署包，如稍后所述。如果你尚未将帐户注册到 Windows Store，请选择侧加载选项。在向导的第二个对话框中，为包选择“发布”而不是“调试代码”：你还可以选择应生成包的平台：x86、x64 和 ARM CPU。构建包只需这些。要查看包中包含的内容，可以将 .appx 文件重命名为 .zip 文件扩展名，并找到所有图片、元数据和二进制文件。

## Windows 应用认证工具包

创建应用包后，向导的最后一个对话框会启用 Windows 应用认证工具包。此工具的命令行是 appcertui.exe。你可以使用此命令行并传递包进行测试。

当你将应用程序部署到 Windows Store 时，应用程序需要满足一些要求。你可以事先检查大部分要求。

运行此工具应给应用程序一些时间。测试应用程序并获取结果需要几分钟。在此期间，你不应与该工具或正在运行的应用程序交互。下表显示了对应用程序进行的测试内容：

| 测试 | 说明 |
|---|---|
| 崩溃和挂起测试 | 应用程序不得崩溃或停止响应。长时间运行的任务应异步执行，以防止阻塞应用程序。 |
| 应用清单合规性测试 | 验证应用清单内容是否正确。此外，安装后应用程序可能只有一个磁贴。用户在配置应用程序时可以添加更多磁贴，但开始时只允许一个磁贴。 |
| Windows 安全功能测试 | 验证应用程序不会在未经同意的情况下删除用户数据，也不会成为病毒或恶意软件的入口点。 |
| 支持的 API 测试 | 应用程序只能使用 Windows 8 API（Windows 运行时和 .NET 的子集），并且不能依赖于没有此限制的库。应用程序只能依赖于来自 Windows Store 的软件。 |
| 性能测试 | 应用程序必须在 5 秒或更短时间内启动，并在 2 秒或更短时间内挂起。 |
| 应用清单资源测试 | 应用程序必须包含其支持的所有语言的本地化资源。 |

图 18-12 显示了测试成功运行的部分结果。

![](img/9fdff676649c44eb6299d9627f96c2c3_542_0.png)

图 18-12

## 侧加载

为了覆盖最广泛的客户群，你应该将应用发布到 Windows Store。通过商店，你在许可方面具有灵活性；也就是说，你可以有一个面向个人销售的版本，或者批量许可，通过该许可你可以根据唯一 ID 和设备识别谁在运行该应用。

对于企业场景，当不应将应用放在 Windows Store 中时，可以使用侧加载。

侧加载对参与系统有一些要求：PC 需要加入 Active Directory，并且需要存在允许安装所有受信任应用的组策略。此组策略将注册表项 HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\Appx\AllowAllTrustedApps 添加为值 1。最后的要求是，应用程序必须使用受信任的证书进行签名。这也可以是自定义证书，其中证书服务器被列为受信任的根证书颁发机构。

> 注意 Windows 8 企业版默认启用侧加载。

自定义应用可以预安装到分发到所有客户端系统的初始 Windows 8 映像中，供所有用户使用，或者使用以下 PowerShell cmdlet 安装：

```
add-appxpackage Package.appx
```

## Windows 部署 API

新的 Windows 运行时定义了命名空间 Windows.Management.Deployment，其中包含 PackageManager 类，可用于以编程方式部署 Windows 8 包。AddPackageAsync 方法将包添加到系统，RemovePackageAsync 将其删除。

以下代码片段（代码文件 WinPackageSample/Program.cs）演示了 PackageManager 类的用法。PackageManager 只能从桌面应用程序使用，因此创建了一个 .NET 控制台应用程序：

```
using System;
using System.Collections.Generic;
using System.IO;
using Windows.ApplicationModel;
using Windows.Management.Deployment;

namespace WinPackageSample
{
    class Program
    {
        static void Main()
        {
            var pm = new PackageManager();
            IEnumerable<Package> packages = pm.FindPackages();
            foreach (var package in packages)
            {
                try
                {
                    Console.WriteLine("Architecture: {0}",
                    package.Id.Architecture.ToString());
                    Console.WriteLine("Family: {0}", package.Id.FamilyName);
                    Console.WriteLine("Full name: {0}", package.Id.FullName);
                    Console.WriteLine("Name: {0}", package.Id.Name);
                    Console.WriteLine("Publisher: {0}", package.Id.Publisher);
                    Console.WriteLine("Publisher Id: {0}", package.Id.PublisherId);
                    if (package.InstalledLocation != null)
                    {
                        Console.WriteLine("package.InstalledLocation.Path:");
                        Console.WriteLine();
                    }
                }
                catch (FileNotFoundException ex)
                {
                    Console.WriteLine("{0}, file: {1}", ex.Message, ex.FileName);
                }
            }
        }
    }
}
```

> 注意 要从 .NET 应用程序引用 Windows 运行时，可以使用引用管理器中的“Windows”选项卡添加对 Windows 的引用。可以通过向项目文件添加 <TargetPlatformVersion>8.0</TargetPlatformVersion> 来启用此选项卡。还必须手动将对 System.Runtime 程序集的引用添加到项目文件中：<Reference Include="System.Runtime" />

由于 PackageManager 类需要管理员权限，因此向项目添加了带有 requestedExecutionLevel requireAdministrator 的应用程序清单。这会自动以提升模式启动应用程序：

```
<?xml version="1.0" encoding="utf-8"?>
<asmv1:assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1"
xmlns:asmv1="urn:schemas-microsoft-com:asm.v1" xmlns:asmv2="urn:schemas-microsoft-com:asm.v2"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<assemblyIdentity version="1.0.0.0" name="MyApplication.app" />
<trustInfo xmlns="urn:schemas-microsoft-com:asm.v2">
<security>
<requestedPrivileges xmlns="urn:schemas-microsoft-com:asm.v3">
<requestedExecutionLevel level="requireAdministrator"
uiAccess="false" />
</requestedPrivileges>
</security>
</trustInfo>
</asmv1:assembly>
```

运行应用程序会提供系统上所有已安装包的信息。以下是输出摘录：

```
Architecture: Neutral
Family: windows.immersivecontrolpanel_cw5n1h2txyewy
Full name: windows.immersivecontrolpanel_6.2.0.0_neutral_neutral_cw5n1h2txyewy
Name: windows.immersivecontrolpanel
Publisher: CN=Microsoft Windows, O=Microsoft Corporation, L=Redmond, S=Washington, C=US
Publisher ID: cw5n1h2txyewy
C:\Windows\ImmersiveControlPanel

Architecture: Neutral
Family: WinStore_cw5n1h2txyewy
Full name: WinStore_1.0.0.0_neutral_neutral_cw5n1h2txyewy
Name: WinStore
Publisher: CN=Microsoft Windows, O=Microsoft Corporation, L=Redmond, S=Washington, C=US
Publisher ID: cw5n1h2txyewy
```

