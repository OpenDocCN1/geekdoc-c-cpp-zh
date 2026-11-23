

## 版本号

程序集具有四部分版本号，例如 1.1.400.3300。各部分为 <Major>.<Minor>.<Build>.<Revision>。

这些数字的使用方式取决于你的应用程序配置。

> 一个良好的策略是：在与之前版本不兼容的更改中更改主版本号或次版本号，但在兼容更改中仅更改生成号或修订号。这样，可以假设将程序集重定向到仅生成号和修订号发生变化的新版本是安全的。

使用 Visual Studio 2010，你可以在项目设置的程序集信息中定义程序集的版本号。项目设置将程序集属性 [AssemblyVersion] 写入文件 AssemblyInfo.cs：

```
[assembly: AssemblyVersion("1.0.0.0")]
```

与其定义所有四个版本号，不如在第三或第四位放置一个星号：

```
[assembly: AssemblyVersion("1.0.*")]
```

使用此设置时，前两个数字指定主版本号和次版本号，星号 (*) 表示生成号和修订号自动生成。生成号是自 2000 年 1 月 1 日以来的天数，修订号是自午夜以来的秒数除以二。虽然自动版本控制在开发期间可能有所帮助，但在发布前，定义特定版本号是良好的做法。

此版本存储在清单的 .assembly 节中。

在客户端应用程序中引用程序集会将引用程序集的版本存储在客户端应用程序的清单中。

## 以编程方式获取版本

为了能够检查客户端应用程序中使用的程序集的版本，请向先前创建的 SharedDemo 类添加只读属性 FullName，以返回程序集的强名称。为了方便使用 Assembly 类，必须导入 System.Reflection 命名空间：

```
public string FullName
{
    get
    {
        return Assembly.GetExecutingAssembly().FullName;
    }
}
```

Assembly 类的 FullName 属性包含类名、版本、区域性和公钥标记，如在客户端应用程序中调用 FullName 时所见的以下输出所示。

在客户端应用程序中，仅在创建共享组件后在 Main() 方法中添加对 FullName 的调用：

```
static void Main()
{
    var quotes = new SharedDemo("quotes.txt");
    Console.WriteLine(quotes.FullName);
}
```

请务必使用 gacutil 将共享程序集 SharedDemo 的新版本再次注册到 GAC 中。如果找不到引用的版本，你将获得 System.IO.FileLoadException，因为绑定到正确的程序集失败。

运行成功后，你可以看到引用程序集的完整名称：

```
SharedDemo, Version=1.0.0.0, Culture=neutral, PublicKeyToken=f94643f3dae2512d
```

此客户端程序现在可用于测试此共享组件的不同配置。

## 绑定到程序集版本

使用配置文件，你可以指定绑定应发生在共享程序集的不同版本上。假设你创建了共享程序集 SharedDemo 的新版本，其主版本号和次版本号为 1.1。也许你不想重新生成客户端，而只是希望使用现有客户端的新版本程序集。在共享程序集修复了 bug，或者你只是想摆脱旧版本（因为新版本兼容）的情况下，这很有用。

运行 gacutil.exe，你可以看到 SharedDemo 程序集安装了版本 1.0.0.0 和 1.0.3300.0：

```
> gacutil -l SharedDemo

Microsoft (R) .NET Global Assembly Cache Utility. Version 4.0.21006.1
Copyright (c) Microsoft Corporation. All rights reserved.

The Global Assembly Cache contains the following assemblies:
SharedDemo, Version=1.0.0.0, Culture=neutral, PublicKeyToken=f94643f3dae2512d,
processorArchitecture=x86
SharedDemo, Version=1.0.3300.0, Culture=neutral, PublicKeyToken=f94643f3dae2512d, processorArchitecture=x86

Number of items = 2
```

图 18-14 显示了客户端应用程序的清单，其中客户端引用了程序集 SharedDemo 的版本 1.0.0.0。

现在，再次需要一个应用程序配置文件。与之前一样，需要使用 <assemblyIdentity> 元素指定被重定向的应用程序。此元素使用名称、区域性和公钥标记来标识程序集。对于重定向到不同版本，使用 <bindingRedirect> 元素。oldVersion 属性指定应将哪个版本的程序集重定向到新版本。使用 oldVersion 可以指定一个范围，如所示，所有从版本 1.0.0.0 到 1.0.3300.0 的程序集都应重定向。新版本使用 newVersion 属性指定。

![](img/70ec1e507fa16a933b9a183760a019c9_517_0.png)

图 18-14

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <runtime>
        <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
            <dependentAssembly>
                <assemblyIdentity name="SharedDemo" culture="neutral" publicKeyToken="f94643f3dae2512d" />
                <bindingRedirect oldVersion="1.0.0.0-1.0.3300.0" newVersion="1.0.3300.0" />
            </dependentAssembly>
        </assemblyBinding>
    </runtime>
</configuration>
```

## 发布者策略文件

使用从 GAC 共享的程序集允许你使用发布者策略来覆盖版本控制问题。假设你有一个由某些应用程序使用的程序集。如果在共享程序集中发现关键 bug，该怎么办？你已经看到，不需要重新生成所有使用此共享程序集的应用程序，因为你可以使用配置文件重定向到此共享程序集的新版本。也许你不知道所有使用此共享程序集的应用程序，但你希望将 bug 修复推送到所有应用程序。在这种情况下，你可以创建发布者策略文件，将所有应用程序重定向到共享程序集的新版本。

> 发布者策略文件仅适用于安装在 GAC 中的共享程序集。

要设置发布者策略，必须执行以下操作：

- 创建发布者策略文件
- 创建发布者策略程序集
- 将发布者策略程序集添加到 GAC

### 创建发布者策略文件

发布者策略文件是一个 XML 文件，用于将现有版本或版本范围重定向到新版本。此处使用的语法与应用程序配置文件使用的语法相同，因此你可以使用先前创建的文件将旧版本 1.0.0.0 到 1.0.3300.0 重定向到新版本 1.0.3300.0。将先前创建的文件重命名为 mypolicy.config，以将其用作发布者策略文件。

### 创建发布者策略程序集

要将发布者策略文件与共享程序集关联，有必要创建发布者策略程序集并将其放入 GAC。可用于创建此类文件的工具是程序集链接器 al。选项 /linkresource 将发布者策略文件添加到生成的程序集中。生成的程序集名称必须以 policy 开头，后跟应重定向的程序集的主版本号和次版本号，以及共享程序集的文件名。在此情况下，发布者策略程序集必须命名为 policy.1.0.SharedDemo.dll，以重定向主版本号为 1、次版本号为 0 的 SharedDemo 程序集。必须使用选项 /keyfile: 将密钥添加到此发布者密钥中，该密钥与用于对共享程序集 SharedDemo 签名的密钥相同，以保证版本重定向来自同一发布者。

```
al /linkresource:mypolicy.config /out:policy.1.0.SharedDemo.dll
/keyfile:..\MyKey.snk
```

### 将发布者策略程序集添加到 GAC

现在可以使用实用工具 gacutil 将发布者策略程序集添加到 GAC：

```
gacutil -l policy.1.0.SharedDemo.dll
```

如果相同的策略文件已发布，请不要忘记 -f 选项。现在删除放置在客户端应用程序目录中的应用程序配置文件并启动客户端应用程序。尽管客户端程序集引用 1.0.0.0，但由于发布者策略，你使用的是共享程序集的新版本 1.0.3300.0。

