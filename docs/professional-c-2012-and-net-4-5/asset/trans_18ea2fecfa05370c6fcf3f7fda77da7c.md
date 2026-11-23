

```
writer.Close();
}
catch (SecurityException)
{
    accessAllowed = false;
}
return accessAllowed;
}
}
```

托管应用程序在项目 AppDomainHost 中使用了 Sandbox API，这是一个简单的 C# 控制台应用程序。Sandbox API 是 AppDomain.CreateDomain 方法的一个重载，用于在沙箱中创建新的应用程序域。该方法需要四个参数，包括新应用程序域的名称、从当前应用程序域获取的证据、AppDomainSetup 信息以及权限集。创建的权限集仅包含带有 SecurityPermissionFlag.Execution 标志的 SecurityPermission，以便允许代码执行——仅此而已。在新的沙箱应用程序域中，将实例化程序集 DemandPermission 中类型为 DemandPermissions 的对象。

跨应用程序域调用需要 .NET Remoting。这就是为什么类 RequirePermissionsDemo 需要从基类 MarshalByRefObject 派生。解包返回的 ObjectHandle 将返回指向其他应用程序域中对象的透明代理，以调用方法 RequireFilePermissions（代码文件 AppDomainHost/Program.cs）：

```
using System;
using System.Runtime.Remoting;
using System.Security;
using System.Security.Permissions;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main()
        {
            var permSet = new PermissionSet(PermissionState.None);
            permSet.AddPermission(new SecurityPermission(
                SecurityPermissionFlag.Execution));

            AppDomainSetup setup = AppDomain.CurrentDomain.SetupInformation;
            AppDomain newDomain = AppDomain.CreateDomain("Sandboxed domain",
                AppDomain.CurrentDomain.Evidence, setup, permSet);
            ObjectHandle oh = newDomain.CreateInstance(
                "RequireFilePermissionsDemo",
                "Wrox.ProCSharp.Security.RequirePermissionsDemo");
            object obj = oh.Unwrap();

            var io = obj as RequirePermissionsDemo;
            string path = @"c:\temp\file.txt";
            Console.WriteLine("has {0}permissions to write to {1}",
                io.RequireFilePermissions(path) ? null : "not ", path);
        }
    }
}
```

运行应用程序后，从结果中可以看到，被调用的程序集没有创建文件所需的权限。如果按照以下代码更改将 FileIOPermissionSet 添加到创建的应用程序域的权限集中，则写入文件将成功：

```
var permSet = new PermissionSet(PermissionState.None);
permSet.AddPermission(new FileIOPermission(
    FileIOPermissionAccess.PathDiscovery, @"c:\temp"));
permSet.AddPermission(new FileIOPermission(
    FileIOPermissionAccess.AllAccess, @"c:\temp"));
```

## 隐式权限

授予权限时，通常存在一种隐式理解，即也授予其他权限。例如，如果为 C:\ 分配 FileIOPermission，则隐式假设允许访问其子目录。

要检查授予的权限是否隐式允许另一个权限作为子集，可以执行以下操作（代码文件 ImplicitPermissions/Program.cs）：

```
class Program
{
    static void Main()
    {
        CodeAccessPermission permissionA =
            new FileIOPermission(FileIOPermissionAccess.AllAccess, @"C:\*");
        CodeAccessPermission permissionB =
            new FileIOPermission(FileIOPermissionAccess.Read, @"C:\Temp");
        if (permissionB.IsSubsetOf(permissionA))
        {
            Console.WriteLine("PermissionB is a subset of PermissionA");
        }
    }
}
```

输出如下：

PermissionB is a subset of PermissionA

## 使用证书分发代码

可以使用数字证书对程序集进行签名，以便软件的使用者可以验证软件发布者的身份。根据应用程序的使用位置，可能需要证书。例如，使用 ClickOnce 时，安装应用程序的用户可以验证证书以信任发布者。使用 Windows 错误报告时，Microsoft 使用证书来确定将错误报告映射到哪个供应商。

> 注意 ClickOnce 在第 18 章“部署”中进行了说明。

在商业环境中，您可以从 Verisign 或 Thawte 等公司获取证书。从供应商处购买证书而不是自行创建的优势在于，它提供了对证书真实性的高度信任；供应商充当受信任的第三方。但是，出于测试目的，.NET 包含一个命令行实用程序，您可以使用它来创建测试证书。创建证书并将其用于发布软件的过程很复杂，但本节将介绍一个简单的示例。

示例代码针对一家名为 ABC Corporation 的虚构公司。该公司的软件产品（simple.exe）应受到信任。首先，键入以下命令来创建测试证书：

```
>makecert -sv abckey.pvk -r -n "CN=ABC Corporation" abccertest.cer
```

该命令创建名为 ABC Corporation 的测试证书，并将其保存到名为 abccertest.cer 的文件中。-sv abckey.pvk 参数创建一个密钥文件来存储私钥。创建密钥文件时，系统会要求您输入应牢记的密码。

创建证书后，可以使用软件发布者证书测试工具 (Cert2spc.exe) 创建软件发布者测试证书：

```
>cert2spc abccertest.cer abccertest.spc
```

使用存储在 spc 文件中的证书和存储在 pvk 文件中的密钥文件，可以使用 pvk2pfx 实用程序创建包含两者的 pfx 文件：

```
>pvk2pfx -pvk abckey.pvk -spc abccertest.spc -pfx abccertest.pfx
```

现在可以使用 signtool.exe 实用程序对程序集进行签名。sign 选项用于签名，-f 指定 pfx 文件中的证书，-v 用于详细输出：

```
>signtool sign -f abccertest.pfx -v simple.exe
```

要为证书建立信任，请使用证书管理器 (certmgr) 或 MMC 管理单元“证书”将其安装到“受信任的根证书颁发机构”和“受信任的发布者”中。然后可以使用 signtool 验证签名是否成功：

```
>signtool verify -v -a simple.exe
```

## 摘要

本章介绍了 .NET 应用程序安全性的几个方面。基于角色的安全性的身份验证和授权使您可以以编程方式确定哪些用户可以访问应用程序功能。用户由标识和主体表示，这些类实现了 IIdentity 和 IPrincipal 接口。角色验证可以在代码中完成，也可以以简单的方式使用特性来完成。

密码学的简要概述演示了数据签名和加密如何以安全的方式实现密钥交换。.NET 提供对称和非对称加密算法。

使用访问控制列表可以读取和修改对文件等操作系统资源的访问权限。编程 ACL 与编程安全管道、注册表项、Active Directory 条目以及许多其他操作系统资源的方式类似。

如果您的应用程序在不同地区和不同语言中使用，在下一章中可以阅读关于与本机代码互操作的内容。

## 互操作

## 本章内容

- COM 和 .NET 技术
- 从 .NET 应用程序中使用 COM 对象
- 从 COM 客户端中使用 .NET 组件
- 用于调用本机方法的平台调用

## 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118314425 的“下载代码”选项卡中。本章的代码分为以下主要示例：

- COMServer
- DotnetServer
- PlnvokeSample

## .NET 和 COM

如果您有在 .NET 出现之前编写的 Windows 程序，那么您可能没有时间和资源为 .NET 重写所有内容。有时重写代码对于重构或重新思考应用程序架构很有用。重写还可以从长远来看帮助提高生产力，因为使用新技术添加新功能更容易。但是，仅仅因为有新技术可用，就没有理由重写旧代码。您可能有成千上万行现有的、正在运行的代码，仅仅为了将其移入托管环境就重写它需要付出太多精力。

Microsoft 的情况也是如此。使用 System.DirectoryServices 命名空间时，Microsoft 没有重写访问层次结构数据存储的 COM 对象；该命名空间中的类是访问 ADSI COM 对象的包装器。System.Data.OleDb 也是如此，其中该命名空间的类使用的 OLE DB 提供程序具有相当复杂的 COM 接口。

