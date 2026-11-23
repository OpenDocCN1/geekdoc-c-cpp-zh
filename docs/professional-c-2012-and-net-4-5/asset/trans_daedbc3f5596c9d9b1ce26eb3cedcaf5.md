
你之前创建的用于将旧版本 1.0.0.0 到 1.0.3300.0 重定向到新版本 1.0.3300.0 的文件。将之前创建的文件重命名为 mypolicy.config，以将其用作发布者策略文件。

## 创建发布者策略程序集

要将发布者策略文件与共享程序集关联，有必要创建一个发布者策略程序集并将其放置在 GAC 中。可用于创建此类文件的工具是程序集链接器 al。/linkresource 将发布者策略文件添加到生成的程序集中。生成的程序集名称必须以 policy 开头，后跟应重定向的程序集的主版本号和次版本号，以及共享程序集的文件名。在此示例中，发布者策略程序集必须命名为 policy.1.0.SharedDemo.dll，以重定向主版本为 1、次版本为 0 的程序集 SharedDemo。必须使用 /keyfile 选项将此发布者密钥添加到该密钥中，该密钥与用于对共享程序集 SharedDemo 进行签名的密钥相同，以保证版本重定向来自同一发布者：

```
al /linkresource:myPolicy.config /out:policy.1.0.SharedDemo.dll
/keyfile:..\myKey.snk
```

## 将发布者策略程序集添加到 GAC

现在可以使用实用工具 gacutil 将发布者策略程序集添加到 GAC 中：
gacutil -i policy.1.0.SharedDemo.dll

如果相同的策略文件已发布，请不要忘记 -f 选项。然后删除放置在客户端应用程序目录中的应用程序配置文件并启动客户端应用程序。尽管客户端程序集引用版本 1.0.0.0，但由于发布者策略，您使用的是共享程序集的新版本 1.0.3300.0。

## 重写发布者策略

使用发布者策略时，共享程序集的发布者保证程序集的新版本与旧版本兼容。如您从传统 DLL 的更改中所知，此类保证并不总是成立。也许除了一个应用程序外，所有应用程序都使用新的共享程序集正常工作。要修复与新版本存在问题的那个应用程序，可以使用应用程序配置文件来重写发布者策略。

可以通过添加带有属性 apply="no" 的 XML 元素 <publisherPolicy> 来禁用发布者策略（配置文件 Client/App.config）：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <runtime>
        <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
            <dependentAssembly>
                <assemblyIdentity name="SharedDemo" culture="neutral"
                    publicKeyToken="194643f3fae2512d" />
                <publisherPolicy apply="no" />
            </dependentAssembly>
        </assemblyBinding>
    </runtime>
</configuration>
```

通过禁用发布者策略，您可以在应用程序配置文件中配置不同的版本重定向。

## 运行时版本

安装和使用多个版本不仅适用于程序集，也适用于 .NET 运行时 (CLR)。CLR 的 1.0、1.1、2.0 和 4.0（及更高版本）可以在同一操作系统上并行安装。Visual Studio 2012 针对在 CLR 2.0 与 .NET 2.0、3.0 和 3.5 上运行的应用程序，以及 CLR 4.0 与 .NET 4 和 4.5 上运行的应用程序。

如果应用程序是使用 CLR 2.0 生成的，它可能在仅安装了 CLR 4.0 版本的系统上无需更改即可运行。反之则不然：如果应用程序是使用 CLR 4.0 生成的，它无法在仅安装了 CLR 2.0 的系统上运行。

在应用程序配置文件中，您不仅可以重定向引用程序集的版本，还可以定义所需的运行时版本。您可以在应用程序配置文件中指定应用程序所需的版本。元素 `<supportedRuntime>` 标记应用程序支持的运行时版本。如果系统上有多个运行时版本可用，`<supportedRuntime>` 元素的顺序定义了优先级。以下配置优先使用 .NET 4 运行时并支持 2.0。请记住，要使此功能成为可能，应用程序必须使用目标框架 .NET 2.0、3.0 或 3.5 生成。

```
<?xml version="1.0"?>
<configuration>
  <startup>
    <supportedRuntime version="v4.0" />
    <supportedRuntime version="v2.0.50727" />
  </startup>
</configuration>
```

可选地，可以使用 sku 属性定义 SKU。SKU 定义 .NET Framework 版本，例如带有 SP1 的 4.0，或客户端配置文件。以下代码片段要求 .NET 4.5 的完整版本：

```
<supportedRuntime version="v4.0" sku=".NET Framework,Version=4.5" />
```

要指定带有 SP2 的 .NET 4.0 客户端配置文件，请指定以下字符串：

```
.NET Framework,Version=4.0.2,Profile=Client
```

所有可能的 SKU 都可以在注册表项 HKLM\SOFTWARE\Microsoft\.NETFramework\v4.0.30319\SKUs 中找到。

## 在不同技术之间共享程序集

共享程序集不仅限于不同的 .NET 应用程序；您还可以在不同技术之间共享代码或程序集——例如，在 .NET 和 Windows 8 Metro 应用程序之间。本节描述了可用的不同选项，包括其优点和缺点。您的要求将决定哪个选项最适合您的环境。

## 共享源代码

第一个选项并非真正的共享程序集的变体；而是共享源代码。要在不同技术之间共享源代码，可以使用 C# 预处理器指令并定义条件编译符号，如以下代码片段所示。在此示例中，方法 PlatformString() 返回一个字符串，该字符串根据是否定义了符号 SILVERLIGHT 或 NETFX_CORE 或两者均未定义而有所不同：

```
public string PlatformString()
{
#if SILVERLIGHT
    return "Silverlight";
#elif NETFX_CORE
    return "Windows 8 Metro";
#else
    return "Default";
#endif
}
```

您可以在常规 .NET 库中定义带有这些平台依赖项的代码。对于其他库，例如 Windows Metro 样式类库或 Silverlight 5 类库，符号的定义如图 19-15 所示，在此示例中使用的是 Windows Metro 样式类库。

![](img/9fdff676649c44eb6299d9627f96c2c3_577_0.png)

对于其他项目，可以使用“添加为链接”选项从解决方案资源管理器添加现有项。这样，源代码只存在一份，并可以从添加了链接的所有项目中进行编辑。根据打开文件进行编辑的项目，Visual Studio 编辑器会突出显示当前活动 .cs 块中的代码部分。在图 19-16 中，三个不同的项目链接了同一文件 Demo.cs。链接在解决方案资源管理器中具有不同的符号。

在共享源代码时，每种项目类型都可以充分利用其所有功能。但是，有必要定义不同的代码段来处理差异。为此，可以使用预处理器指令来处理不同的方法实现、不同的方法，甚至完整类型的不同实现。

## 可移植类库

使用可移植类库可以共享二进制程序集而不是源代码。Visual Studio 2012 提供了用于创建可移植类库的新模板。使用此库，您可以配置多个目标框架，如图 19-17 所示。在此示例中，选择了目标框架 .NET 4.5 和 .NET for Metro-style apps。这使得所有引用的类和方法都可以与所有选定的框架一起使用。

当然，如果选择了所有框架，则可用的类非常有限。可用的类和类成员在对象浏览器中显示，如图 19-18 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_577_1.png)

![](img/9fdff676649c44eb6299d9627f96c2c3_577_2.png)
