

由 bin 和 util 目录。这两个目录都是应用程序基目录的子目录。无法引用应用程序基目录或其子目录之外的私有程序集。应用程序基目录之外的程序集必须具有共享名称，并可以使用 <codeBase> 元素引用，如前所示。

## 版本控制

对于私有程序集，版本控制并不重要，因为引用的程序集会随客户端一起复制。客户端使用其私有目录中已有的程序集。然而，共享程序集的情况不同。本节探讨共享时可能出现的传统问题。

使用共享组件时，不止一个客户端应用程序可以使用同一组件。在使用较新版本更新共享组件时，新版本可能会破坏现有客户端。你无法停止发布新版本，因为新功能会被请求，并随现有组件的新版本一起引入。你可以尝试小心编程以实现向后兼容，但这并不总是可行。

解决这一两难局面的一个方案可能是一种架构，它允许安装不同版本的共享组件，而客户端使用构建过程中引用的版本。这解决了很多问题，但并非全部。如果你在客户端引用的组件中检测到一个 bug，会发生什么？你希望更新此组件，并确保客户端使用新版本，而不是构建过程中引用的版本。

因此，根据新版本修复的类型，你有时希望使用较新版本，同时也希望使用较旧的引用版本。.NET 架构支持这两种场景。在 .NET 中，默认使用原始引用的程序集。你可以通过配置文件将引用重定向到不同版本。版本控制在绑定架构中起着关键作用——即客户端如何获取组件所在的正确程序集。

## 版本号

程序集具有四部分版本号——例如，1.1.400.3300。各部分为 <Major>、<Minor>、<Build>、<Revision>。这些数字的使用方式取决于你的应用程序配置。

> 注意 更改与先前版本不兼容的更改时，更改主版本号或次版本号是一个好的策略；而对于兼容更改，仅更改生成号或修订号。这样，可以假设将程序集重定向到仅更改了生成号和修订号的新版本是安全的。

使用 Visual Studio 2012，你可以在项目设置的程序集信息中定义程序集的版本号。项目设置将程序集特性 [AssemblyVersion] 写入文件 AssemblyInfo.cs：

```
[assembly: AssemblyVersion("1.0.0.0")]
```

与其定义所有四个版本号，不如在第三或第四位放置一个星号：

```
[assembly: AssemblyVersion("1.0.*")]
```

使用此设置时，前两个数字指定主版本号和次版本号，星号 (*) 表示生成号和修订号是自动生成的。生成号是自 2000 年 1 月 1 日以来的天数，修订号是自午夜以来的秒数除以二。尽管自动版本控制在开发期间可能有所帮助，但在发布之前，定义特定版本号是一种良好做法。

此版本存储在清单的 .assembly 节中。

在客户端应用程序中引用程序集会将引用程序集的版本存储在客户端应用程序的清单中。

## 以编程方式获取版本

为启用检查客户端应用程序中使用的程序集的版本，请向先前创建的 SharedDemo 类添加只读属性 FullName，以返回程序集的强名称。为方便使用 Assembly 类，必须导入 System.Reflection 命名空间（代码文件 SharedDemo/SharedDemo.cs）：

```
public string FullName
{
    get
    {
        return Assembly.GetExecutingAssembly().FullName;
    }
}
```

Assembly 类的 FullName 属性包含类名、版本、区域性和公钥令牌，如在客户端应用程序中调用 FullName 时所示的以下输出。

在客户端应用程序中，仅需在创建共享组件后在 Main() 方法中添加对 FullName 的调用（代码文件 Client/Program.cs）：

```
static void Main()
{
    var quotes = new SharedDemo("Quotes.txt*");
    Console.WriteLine(quotes.FullName);
}
```

请务必使用 gacutil 将共享程序集 SharedDemo 的新版本再次注册到 GAC 中。如果找不到引用的版本，你将获得 System.IO.FileLoadException，因为绑定到正确的程序集失败了。

运行成功后，可以看到引用程序集的完整名称：

```
SharedDemo, Version=1.0.0.0, Culture=neutral, PublicKeyToken=f946433fdae2512d
```

此客户端程序现在可用于测试此共享组件的不同配置。

## 绑定到程序集版本

使用配置文件，可以指定绑定应发生在共享程序集的不同版本上。假设你创建了共享程序集 SharedDemo 的新版本，其主版本号和次版本号为 1.1。也许你不想重新生成客户端，而只是希望使用现有客户端的新版本程序集。在共享程序集修复了 bug，或者你只是想摆脱旧版本（因为新版本兼容）的情况下，这很有用。

运行 gacutil.exe，可以看到 SharedDemo 程序集安装了版本 1.0.0.0 和 1.0.3300.0：

```
> gacutil -l SharedDemo
Microsoft (R) .NET Global Assembly Cache Utility. Version 4.0.30319.17626
Copyright (C) Microsoft Corporation. All rights reserved.
The Global Assembly Cache contains the following assemblies:
SharedDemo, Version=1.0.0.0, Culture=neutral,
PublicKeyToken=f946433fdae2512d, processorArchitecture=x86
SharedDemo, Version=1.0.3300.0, Culture=neutral,
PublicKeyToken=9f46da331dae2512d, processorArchitecture=x86
Number of items = 2
```

图 19-14 显示了客户端应用程序的清单，客户端引用了程序集 SharedDemo 的版本 1.0.0.0。

![](img/9fdff676649c44eb6299d9627f96c2c3_574_0.png)

图 19-14

现在，再次需要应用程序配置文件。与以前一样，需要重定向的应用程序需使用 <assemblyIdentity> 元素指定。该元素使用名称、区域性和公钥令牌标识程序集。对于重定向到不同版本，使用 <bindingRedirect> 元素。oldVersion 特性指定应将程序集的哪个版本重定向到新版本。使用 oldVersion 可以指定一个范围，如所示，将版本 1.0.0.0 到 1.0.3300.0 的所有程序集重定向。新版本通过 newVersion 特性指定（配置文件 Client/App.config）：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <runtime>
        <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
            <dependentAssembly>
                <assemblyIdentity name="SharedDemo" culture="neutral"
                    publicKeyToken="f9646334dae2512d" />
                <bindingRedirect oldVersion="1.0.0.0-1.0.3300.0"
                    newVersion="1.0.3300.0" />
            </dependentAssembly>
        </assemblyBinding>
    </runtime>
</configuration>
```

## 发布者策略文件

使用从 GAC 共享的程序集可以让你使用发布者策略来覆盖版本问题。假设你有一个由某些应用程序使用的程序集。如果在共享程序集中发现关键 bug，该怎么办？你已经看到，不需要重新生成所有使用此共享程序集的应用程序，因为你可以使用配置文件重定向到此共享程序集的新版本。现在你没有所有使用此共享程序集的应用程序，但你希望将 bug 修复推送到所有应用程序。在这种情况下，你可以创建发布者策略文件，将所有应用程序重定向到共享程序集的新版本。

> 注意 发布者策略文件仅适用于安装在 GAC 中的共享程序集。

要设置发布者策略，必须执行以下操作：

- 创建发布者策略文件。
- 创建发布者策略程序集。
- 将发布者策略程序集添加到 GAC。

## 创建发布者策略文件

发布者策略文件是一个 XML 文件，用于将现有版本或版本范围重定向到新版本。此处使用的语法与应用程序配置文件使用的语法相同，因此你可以使用该文件

