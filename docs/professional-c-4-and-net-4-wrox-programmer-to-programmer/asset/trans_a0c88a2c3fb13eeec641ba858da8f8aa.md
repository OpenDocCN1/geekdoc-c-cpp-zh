

如果你只是使用 .NET 类进行文件 I/O，则不需要自己请求 FileIOPermission，因为执行文件 I/O 的 .NET 类会自行请求。但是，如果你封装了本机 API 调用（例如 CreateFileTransacted()），则需要自己进行请求。此外，你可以使用此机制向调用方请求自定义权限。

## 使用沙盒 API 托管非特权代码

默认情况下，桌面应用程序具有完全信任。使用沙盒 API，你可以创建一个不具有完全信任的应用程序域。

要查看沙盒 API 的实际效果，首先创建一个名为 RequireFileIOPermissionsDemo 的 C# 库项目。此库包含带有 RequireFileIOPermissions() 方法的 RequirePermissionsDemo 类。该方法根据代码是否具有文件权限返回 true 或 false。通过此代码的实现，File 类会创建一个文件，其路径通过参数变量 path 传递。如果写入文件失败，将抛出类型为 SecurityException 的异常。File 类会检查 FileIOPermission，就像你之前在 DemandPermissionDemo 示例中看到的那样。如果安全检查失败，FileIOSecurity 类的 Demand() 方法会抛出 SecurityException。在这里，SecurityException 被捕获，以便从 RequireFileIOPermissions() 方法返回 false。

```
using System;
using System.IO;
using System.Security;

[assembly: AllowPartiallyTrustedCallers()]

namespace Wrox.ProCSharp.Security
{
    [SecuritySafeCritical]
    public class RequirePermissionsDemo : MarshalByRefObject
    {
        public bool RequireFileIOPermissions(string path)
        {
            bool accessAllowed = true;

            try
            {
                StreamWriter writer = File.CreateText(path);
                writer.WriteLine("written successfully");
                writer.Close();
            }
            catch (SecurityException)
            {
                accessAllowed = false;
            }

            return accessAllowed;
        }
    }
}
```

代码片段 RequireFileIOPermissionsDemo/RequirePermissionsDemo.cs

使用沙盒 API 的托管应用程序是名为 AppDomainHost 的简单 C# 控制台应用程序项目。沙盒 API 是 AppDomain.CreateDomain() 方法的一个重载，用于在沙盒中创建新的应用程序域。此方法需要四个参数，包括应用程序域的名称、从当前应用程序域获取的证据、AppDomainSetup 信息以及权限集。创建的权限集仅包含带有 SecurityPermissionFlag.Execution 标志的 SecurityPermission，以便允许代码执行——仅此而已。在新的沙盒应用程序域中，会实例化 DemandPermission 程序集中类型为 demandPermissions 的对象。

跨应用程序域调用需要 .NET Remoting。这就是为什么 RequirePermissionsDemo 类需要从基类 MarshalByRefObject 派生的原因。解包返回的 ObjectHandle 会返回指向其他应用程序域中对象的透明代理，以便调用 RequireFilePermissions() 方法。

你可以在线阅读第 54 章了解 .NET Remoting 的相关内容。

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
         PermissionSet permSet = new PermissionSet(PermissionState.None);
         permSet.AddPermission(new SecurityPermission(
            SecurityPermissionFlag.Execution));

         AppDomainSetup setup = AppDomain.CurrentDomain.SetupInformation;
         AppDomain newDomain = AppDomain.CreateDomain(
            "Sandboxed domain", AppDomain.CurrentDomain.Evidence, setup, permSet);
         ObjectHandle oh = newDomain.CreateInstance("Wrox.ProCSharp.Security.RequireFilePermissionsDemo",
            "Wrox.ProCSharp.Security.RequirePermissionsDemo");
         object o = oh.Unwrap();
         var io = o as RequirePermissionsDemo;
         string path = @"C:\temp\file.txt";
         Console.WriteLine("has {0}permissions to write to {1}",
            io.RequireFilePermissions(path) ? null : "no ",
            path)
      }
   }
}
```

代码片段 AppDomainHost/Program.cs

运行应用程序后，你可以看到被调用的程序集没有创建文件的权限。如果按照以下代码更改将 FileIOPermissionSet 添加到创建的应用程序域的权限集中，则写入文件将成功。

```
PermissionSet permSet = new PermissionSet(PermissionState.None);
permSet.AddPermission(new SecurityPermission(
   SecurityPermissionFlag.Execution));
permSet.AddPermission(new FileIOPermission(
   FileIOPermissionAccess.AllAccess, @"c:/temp/*") );
```

## 隐式权限

授予权限时，通常存在一种隐式声明，即你也被授予了其他权限。例如，如果你为 C:\ 分配 FileIOPermission，则隐式假设也可以访问其子目录。

要检查授予的权限是否隐式地将另一项权限作为子集带入，可以执行以下操作：

```
class Program
{
   static void Main()
   {
    CodeAccessPermission permissionA =
        new FileIOPermission(FileIOPermissionAccess.AllAccess, @"C:\");
    CodeAccessPermission permissionB =
        new FileIOPermission(FileIOPermissionAccess.Read, @"C:\temp\");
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

你可以使用数字证书对程序集进行签名，以便软件的使用者可以验证软件发布者的身份。根据应用程序的使用位置，可能需要证书。例如，使用 ClickOnce 时，安装应用程序的用户可以验证证书以信任发布者。使用 Windows 错误报告时，Microsoft 使用证书来确定将错误报告映射到哪个供应商。

> 第 17 章“部署”中介绍了 ClickOnce，附录 A“Windows 7 和 Windows Server 2008 R2 指南”中讨论了 Windows 错误报告。

在商业环境中，你会从 Verisign 或 Thawte 等公司获取证书。从供应商处购买证书而非自行创建的优势在于，它提供了对证书真实性的高度信任；供应商充当受信任的第三方。但是，出于测试目的，.NET 包含一个命令行实用程序，你可以使用它来创建测试证书。获取证书并将其用于发布软件的过程很复杂，但本节将通过一个简单示例进行演示。

示例代码针对一家名为 ABC Corporation 的虚构公司。该公司的软件产品（simple.exe）应受到信任。首先，键入以下命令创建测试证书：

```
makecert -sv abcKey.pvk -r -n "CN=ABC Corporation" abcCorpTest.cer
```

该命令会创建名为 ABC Corporation 的测试证书，并将其保存到名为 abcCorpTest.cer 的文件中。-sv abcKey.pvk 参数会创建用于存储私钥的密钥文件。创建密钥文件时，系统会要求你输入一个应记住的密码。

创建证书后，可以使用软件发布者证书测试工具 (Cert2spc.exe) 创建软件发布者测试证书：

```
cert2spc abcCorpTest.cer abcCorpTest.spc
```

使用存储在 spc 文件中的证书和存储在 pvk 文件中的密钥文件，可以使用 pvk2pfx 实用程序创建包含两者的 pfx 文件：

```
pvk2pfx -pvk abcKey.pvk -spc abcCorpTest.spc -pfx abcCorpTest.pfx
```

现在可以使用 signtool.exe 实用程序对程序集进行签名。sign 选项用于签名，-f 指定 pfx 文件中的证书，-v 用于详细输出：

```
signtool sign -f abcCorpTest.pfx -v simple.exe

