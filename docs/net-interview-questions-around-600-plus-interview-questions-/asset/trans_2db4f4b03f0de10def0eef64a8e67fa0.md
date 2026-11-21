

注意：如果你经历过COM编程时期，将VB6应用程序与VC++应用程序进行对接是一件非常痛苦的事情，因为两种语言的数据类型没有共同基础来进行对接，而有了CTS，对接变得顺畅。

## (B) 什么是 CLS（公共语言规范）？

这是 CTS 的一个子集，所有 .NET 语言都预期支持它。将所有不同语言统一在一个伞下一直是 Microsoft 的梦想，而 CLS 是朝着这个目标迈出的一步。Microsoft 定义了 CLS，它只不过是语言应遵循的指导方针，以便能够与其他 .NET 语言无缝通信。

## (B) 什么是托管代码？

托管代码在 CLR 环境中运行，即 .NET 运行时。简而言之，所有 IL 都是托管代码。但是，如果你使用某些第三方软件，例如 VB6 或 VC++ 组件，它们就是非托管代码，因为 .NET 运行时（CLR）无法控制该语言的源代码执行。

## (B) 什么是程序集？

- 程序集是部署单元，如 EXE 或 DLL。
- 程序集由一个或多个文件（dlls、exe's、html 文件等）组成，代表一组资源、类型定义以及这些类型的实现。程序集还可以包含对其他程序集的引用。这些资源、类型和引用在一个称为清单的数据块中描述。清单是程序集的一部分，因此使程序集具有自描述性。
- 程序集完全自描述。程序集包含元数据信息，CLR 使用它进行从类型检查和安全到实际调用组件方法的所有操作。由于所有信息都在程序集本身中，因此它独立于注册表。与将版本存储在注册表中的 COM 相比，这是基本优势。
- 多个版本可以并行部署在不同文件夹中。这些不同版本可以同时执行而互不干扰。程序集可以是私有或共享的。对于私有程序集部署，程序集被复制到引用它的客户端程序所在的同一目录。不需要注册，也不需要花哨的安装程序。当组件被移除时，不需要注册表清理，也不需要卸载程序。只需从硬盘删除它即可。
- 在共享程序集部署中，程序集安装在全局程序集缓存（或 GAC）中。GAC 包含共享程序集，可供机器上所有 .NET 应用程序全局访问。

## (A) 程序集有哪些不同类型？

程序集有两种类型：私有程序集和共享程序集。私有程序集通常由单个应用程序使用，并存储在应用程序目录或其子目录中。共享程序集通常存储在全局程序集缓存中，这是由 .NET 运行时维护的程序集存储库。共享程序集通常是许多应用程序都会发现有用的代码库，例如 Crystal report 类，将被所有应用程序用于报表。

## (B) 什么是命名空间？

命名空间有两个基本功能：

- 命名空间在逻辑上对类型进行分组，例如 System.Web.UI 在逻辑上对我们的 UI 相关功能进行分组。
- 在面向对象世界中，程序员很多时候会使用相同的类名。通过用命名空间限定类名，可以避免这种冲突。

## (B) 命名空间和程序集有什么区别？

以下是命名空间和程序集之间的区别：

- 程序集是逻辑单元的物理分组。命名空间在逻辑上对类进行分组。
- 命名空间可以跨越多个程序集。

## (A) 如果要查看程序集，该如何操作？

变体：什么是 ILDASM？

说到理解或内部机制，没有什么能比得上 ILDASM。ILDASM 基本上将整个 exe 或 dll 转换为 IL 代码。要运行 ILDASM，你需要进入“C:\Program Files\Microsoft Visual Studio .NET 2003\SDK\v1.1\Bin”。请注意，我使用的是 v1.1，你可能需要根据所使用的框架版本进行更改。

![](img/2f7f6d57daf7bad0a388e880ce82d059_36_0.png)

图：1.1 ILDASM

如果从该路径运行 ILDASM.EXE，将弹出如图 ILDASM 所示的 ILDASM 程序。单击“选择”并浏览到要查看其程序集的 DLL 所在的相应目录。选择 DLL 后，将弹出如图 ILDASM 所示的 DLL 树形视图详细信息。双击清单，你将能够查看程序集详细信息、内部 IL 代码等，如图“清单视图”所示。

> 注意：版本号在清单本身中，该清单与 DLL 或 EXE 定义在一起，因此与将信息存储在注册表中的 COM 相比，部署要容易得多。请注意图“清单视图”中的版本信息。

你可以展开树以获取有关 DLL 的详细信息，例如方法等。

```
<assembly extern mscorlib
{
    .publickeytoken = (B7 7A 5C 56 19 34 E0 89 )        // .z\V4..
    .ver 1:0:5000:0
}
```

```
.assembly CustomerSalesClassProject
{
    .custom instance void [mscorlib]System.Reflection.AssemblyTrademarkAttribute::ctor(str
    // ----- The following custom attribute is added automatically, do not uncomment -----
    // .custom instance void [mscorlib]System.Diagnostics.DebuggableAttribute::ctor(boo
    // ...
    .custom instance void [mscorlib]System.Reflection.AssemblyKeyNameAttribute::ctor(str
    .custom instance void [mscorlib]System.Reflection.AssemblyKeyFileAttribute::ctor(str
    .custom instance void [mscorlib]System.Reflection.AssemblyDelaySignAttribute::ctor(t
    .custom instance void [mscorlib]System.Reflection.AssemblyCopyrightAttribute::ctor(str
    .custom instance void [mscorlib]System.Reflection.AssemblyProductAttribute::ctor(str
    .custom instance void [mscorlib]System.Reflection.AssemblyCompanyAttribute::ctor(str
    .custom instance void [mscorlib]System.Reflection.AssemblyDescriptionAttribute::ctor
    .custom instance void [mscorlib]System.Reflection.AssemblyTitleAttribute::ctor(strin
    .hash algorithm 0x00000800
    .ver 1:0:180A4:34855
}
```

图：1.2 清单视图

## (A) 什么是清单？

程序集元数据存储在清单中。清单包含执行以下操作所需的所有元数据（有关更多详细信息，请参见图“清单视图”）：

- 程序集版本
- 安全标识
- 程序集范围
- 解析对资源和类的引用。
- 程序集清单可以存储在包含 Microsoft 中间语言 (MSIL) 代码的 PE 文件（.exe 或 .dll）中，也可以存储在仅包含程序集清单信息的独立 PE 文件中。

## (B) 程序集的版本信息存储在哪里？

版本信息存储在程序集的清单中。

## (I) 版本控制是否适用于私有程序集？

版本控制概念仅适用于全局程序集缓存 (GAC)，因为私有程序集位于各自的文件夹中。

## (B) 什么是 GAC？

变体：在什么情况下将 .NET 程序集注册到 GAC 中？

GAC（全局程序集缓存）用于存放共享 .NET 程序集。在以下情况下使用 GAC：

- 如果应用程序需要在多个应用程序之间共享。
- 如果程序集有一些特殊的安全要求，例如只有管理员可以删除程序集。如果程序集是私有的，那么简单删除程序集文件就会移除程序集。

注意：在 GAC 中注册 .NET 程序集可能会导致 DLL 地狱的旧问题，其中 COM 版本存储在中央注册表中。只有在绝对必要时才应使用 GAC。

## (I) 什么是强名称的概念？

变体：我们如何生成强名称？

变体：SN.EXE 的用途是什么？

变体：我们如何将强名称应用到程序集？

变体：如何对程序集进行签名？

强名称类似于 COM 组件中的 GUID（它应该在空间和时间上是唯一的）。只有在需要将程序集部署到 GAC 时才需要强名称。强名称帮助 GAC 区分两个版本。强名称使用公钥加密 (PKC) 来确保没有人可以伪造它。它使用公钥和私钥概念。

以下是生成强名称并对程序集进行签名的步骤：

- 转到“Visual Studio 命令提示符”。请参见下图“Visual Studio 命令提示符”。注意：示例是在 2005 中编译的，但 2008 用户不必担心。2003 中也会看到相同类型的命令提示符。

![](img/2f7f6d57daf7bad0a388e880ce82d059_38_0.png)

图：1.3 Visual Studio 命令提示符

