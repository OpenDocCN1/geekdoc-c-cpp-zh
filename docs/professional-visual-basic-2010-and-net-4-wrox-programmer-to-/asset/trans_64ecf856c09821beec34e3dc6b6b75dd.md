

## SharePoint 开发环境

要有效地进行 SharePoint 开发，你需要一个隔离的工作环境——换句话说，就是一台同时安装了 SharePoint 和 Visual Studio 的单机。开发过程需要从文件系统的公共区域添加和删除文件，定期重置 Web 服务器，以及向 SharePoint 站点和站点集添加和删除功能。在团队环境中尝试在共享的 SharePoint Web 应用程序上进行此操作，很容易造成混乱。

在 SharePoint 社区中，使用 Virtual PC、Hyper-V、VMware 或 VirtualBox 等产品在虚拟化环境中工作是一种常见做法。采用此做法的主要原因之一是 SharePoint 只能在 Windows Server 上运行。随着 SharePoint 2010 的出现，这一情况发生了改变，它可以在用于开发目的的 64 位版本的 Windows 7 或 Windows Vista SP1 上运行。这并不意味着开发者将停止运行虚拟化环境，它只是去除了一个推动因素。如果你打算走虚拟化路线，请确保为你的环境分配至少 1GB 内存和 40GB 磁盘空间。

有关为 SharePoint 2010 设置开发环境的更多详细信息，请参阅 [为 SharePoint Server 设置开发环境](http://msdn.microsoft.com/en-us/library/ee554868(office.14).aspx)。

除了 SharePoint 和 Visual Studio，你还希望在开发机上安装 Microsoft SharePoint Designer 2010。这个免费工具主要由高级用户和设计师用来自定义 SharePoint 站点。它功能强大，可以完成设计师使用 Visual Studio 能完成的许多任务。关键区别在于，使用 SharePoint Designer 所做的自定义旨在在实时站点上执行，且不打算可重复使用。SharePoint Designer 的巨大好处是即时结果。由于你在实时站点上工作，保存更改后即可立即看到更改。这使得 SharePoint Designer 成为标记和样式的绝佳原型工具，你最终会将这些标记和样式复制到 Visual Studio 解决方案中。

## 功能和解决方案框架

Visual Studio 2010 包含用于辅助 SharePoint 开发的工具。这些工具会自动生成和管理正确组件化、打包和部署自定义内容所需的文档。这对经验丰富的 SharePoint 开发者来说很棒，因为它减轻了他们的工作量。但对于 SharePoint 开发新手来说则不太理想，因为它隐藏或模糊了正在执行的一些非常重要的任务。以下各部分应帮助你清晰理解功能和解决方案框架的基础主题，如果不了解这些主题，你将无法有效地使用 Visual Studio 中提供的工具和设计器。

## 功能

功能实际上是 SharePoint 中的组件模型。它们使你能够将一组功能定义为元素的逻辑组。这些元素可能包括菜单项、页面、事件处理程序、Web 部件、列表定义等。例如，你可以创建一个功能，用于创建并填充列表、预配显示列表数据的页面，以及在站点的某个位置添加指向该页面的链接。

安装功能后，需要激活它才能使用其中的元素。功能可以在四个不同的范围内激活：站点、站点集、Web 应用程序或场。最终用户仅与范围限定为站点或站点集级别的功能进行交互；另外两个范围是管理员的领域。功能也可以被停用。这通常会删除激活时添加的元素，但并非总是如此。

## 创建站点集

为了探索如何使用功能，我们将创建一个用于测试的站点集。创建站点集有多种方法：使用 SharePoint 2010 管理中心、使用 stsadm.exe 命令行实用程序，或使用新的 PowerShell 管理命令（也称为 cmdlet）。Stsadm 实用程序已存在于多个版本的 SharePoint 中，过去进行过 SharePoint 开发的人会对它很熟悉。但是，PowerShell cmdlet 很快就会成为 SharePoint 命令行管理的标准（就像 PowerShell 正在成为其他 Microsoft 服务器产品的标准管理工具一样）；因此，本章中的示例将优先使用它们，而不是其他选项。

要创建站点集及其根站点，请从“开始”菜单中选择“所有程序” > “Microsoft SharePoint 2010 产品” > “SharePoint 2010 管理外壳”。当命令窗口打开时，输入以下命令，将占位符替换为你的完整用户名（参见图 24-1）：

```
New-SPSite http://localhost/sites/demo -Name "Demo" -OwnerAlias "<Machine Name>\<User Name>" -Template "STS#0"
```

![](img/855329d412afe94041d9d66af91073f1_853_0.png)

图 24-1

有关此或任何其他可用 PowerShell cmdlet 的更多信息，请使用 Get-Help 命令，例如：

```
Get-Help New-SPSite
```

现在你应该能够导航到 http://localhost/sites/demo 并看到类似于图 24-2 所示的页面。

![](img/855329d412afe94041d9d66af91073f1_853_1.png)

图 24-2

## 构建功能

站点和站点集就绪后，你可以继续构建功能。功能的核心是定义功能及其元素的 XML 文档。事实上，简单的功能可以仅使用 XML 文档来创建。

你将创建这样一个功能，它将执行以下操作：创建联系人列表并用一些数据填充它，预配显示列表中联系人的页面，并将指向该页面的链接添加到包含站点。使用 Windows 资源管理器，创建一个名为 SimpleFeature 的文件夹。此文件夹将包含定义功能的文件，以及显示联系人列表的页面。你将创建的第一个文档称为功能清单。使用任何喜欢的文本或 XML 编辑器，创建一个名为 feature.xml 的新文件，并将其保存到先前创建的 SimpleFeature 文件夹中。将以下协作应用程序标记语言添加到文件中：

```
<Feature
    xmlns="http://schemas.microsoft.com/sharepoint/*"
    Id="BEAR3CD0-EFIF-4341-87C4-6B83C59D2162"
    Title="Simple Feature"
    Description="No Visual Studio here"
    Scope="Web"
    Hidden="FALSE">
    <ElementManifests>
    <ElementManifest Location="elements.xml" />
    <ElementFile Location="Contacts.aspx" />
    </ElementManifests>
</Feature>
```

feature.xml 中的代码片段

## 协作应用程序标记语言 (CAML)

协作应用程序标记语言是符合 SharePoint 定义的特定架构的 XML。它用于配置文件和代码中，以定义功能和元素、查询列表中包含的数据、定义数据如何呈现到浏览器，以及更多用途。我们将在本章中探讨 CAML 的几种用途。更多信息可在 [SharePoint Foundation SDK 文章](http://msdn.microsoft.com/en-us/library/ms426449(office.14).aspx) 中找到。

复制类似上面的示例时，被认为是最佳实践的是替换你找到的任何 GUID。在此情况下，使用新生成的 GUID 替换功能的 ID 属性。这消除了在场中拥有多个具有相同唯一标识符的功能的可能性。你可以使用 Windows SDK 中的 guidgen.exe 命令行实用程序生成 GUID（参见图 24-3）。你也可以通过从主菜单选择“工具” > “创建 GUID”从 Visual Studio 访问此实用程序。

功能的几个方面由功能 XML 元素的属性定义。Title 和 Description 是在将激活或停用功能的页面上显示的文本，而 Scope 确定将激活功能的级别。

![](img/855329d412afe94041d9d66af91073f1_854_0.png)

图 24-3

