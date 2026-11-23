

```
CREATE XML INDEX idx_examNumbers on [Exams] (Info)
USING XML INDEX idx_examNumbers for PATH
```

如果使用 value() 函数从元素中获取属性，则会使用 PROPERTY 索引。使用 indexName 的 FOR PROPERTY 语句定义了一个 PROPERTY 索引：

```
CREATE XML INDEX idx_examNumbers on [Exams] (Info)
USING XML INDEX idx_examNumbers for PROPERTY
```

如果使用 XPath 的 descendant-or-self 轴表达式在树中搜索元素，使用 VALUE 索引可能会获得最佳性能。XPath 表达式 //Certification 使用 descendant-or-self 轴搜索所有 Certification 元素。表达式 [@Name="MCTS ASP.NET Applications"] 仅返回属性 Name 的值为 MCTS ASP.NET Applications 的元素：

```
SELECT [Info].query('//Exam/title/text()') FROM [Exams]
WHERE [Info].exist('//Certification[@Name="MCTS ASP.NET Applications"]') = 1
```

返回的结果列出了包含所请求认证的考试的标题：

TS: Microsoft .NET Framework 3.5, ASP.NET 应用程序开发

VALUE 索引使用 FOR VALUE 语句创建：

```
CREATE XML INDEX idx_examNumbers on [Exams] (Info)
USING XML INDEX idx_examNumbers for VALUE
```

## 强类型 XML

SQL Server 中的 XML 数据类型也可以使用 XML 架构进行强类型化。使用强类型化 XML 列时，在插入 XML 数据时会验证数据是否符合架构。

可以使用 CREATE XML SCHEMA COLLECTION 语句创建 XML 架构。此处显示的语句创建了一个名为 CourseSchema 的简单 XML 架构。该架构定义了包含 Number 和 Title 序列的类型 CourseElt，两者均为 string 类型，以及一个可以是任何类型的元素 Any。Number 和 Title 只能出现一次。因为 Any 的 minOccurs 属性设置为 0，maxOccurs 属性设置为 unbounded，所以该元素是可选的。这样，您可以在未来版本中向 CourseElt 类型添加任何其他信息，同时架构仍然保持有效。最后，元素名 Course 的类型为 CourseElt：

```
CREATE XML SCHEMA COLLECTION CourseSchema AS
'<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
elementFormDefault="qualified" xmlns="http://thinktecture.com/Courses.xsd"
xmlns:msdata="http://thinktecture.com/Courses.xsd"
xmlns:xs="http://www.w3.org/2001/XMLSchema"
targetNamespace="http://thinktecture.com/Courses.xsd">
<xs:complexType name="CourseElt">
<xs:element name="Number" type="xs:string" maxOccurs="1">
<xs:minOccurs="1" />
</xs:element>
<xs:element name="Title" type="xs:string" maxOccurs="1">
<xs:minOccurs="1" />
</xs:element>
<xs:element name="Any" type="xs:anyType"
maxOccurs="unbounded" minOccurs="0" />
</xs:sequence>
</xs:complexType>
<xs:element name="Course" type="CourseElt">
</xs:element>
</xs:schema>'
```

使用此架构，有效的 XML 如下所示：

```
<Course xmlns="http://thinktecture.com/Courses.xsd">
<Number>2549</Number>
<Title>Advanced Distributed Application Development with Visual Studio 2008</Title>
</Course>
```

使用 Visual Studio 数据库项目类型时，不支持向数据库添加架构。Visual Studio 2010 的 GUI 中不提供此功能，必须手动创建。要使用 Visual Studio 2010 创建 XML 架构，请使用空项目模板创建一个新的 Visual Studio 项目。向项目添加新的 XML 架构。然后将架构的 XML 语法复制到 CREATE XML SCHEMA 语句中。

可以通过使用 XML 数据类型将 XML 架构分配给列：

```
CREATE TABLE [Courses]
(
    [Id] [int] IDENTITY(1,1) NOT NULL,
    [Course] [xml] ([dbo].[CourseSchema]) NOT NULL
)
```

通过使用 Visual Studio 2010 或 SQL Server Management Studio 创建表，可以通过设置属性 XML 架构命名空间将 XML 架构分配给列。

现在，当您向 XML 列添加数据时，会验证架构。如果 XML 不满足架构定义，则会引发带有 XML 验证错误的 SqlException。

## 摘要

本章讨论了与 CLR 功能相关的 SQL Server 新功能。CLR 由 SQL Server 托管，因此可以使用 C# 创建用户定义的类型、聚合、存储过程、函数和触发器。

UDT 在 .NET 类中对字符串转换有一些严格要求。数据在 SQL Server 内部的存储方式取决于类型中定义的格式。用户定义的聚合使得可以使用 .NET 类进行自定义累积。使用存储过程和函数，可以使用 CLR 类进行服务器端代码。

将 CLR 与 SQL Server 一起使用并不意味着 T-SQL 已经过时。您已经看到，如果只执行数据密集型查询，T-SQL 具有优势，因为它需要的代码更少。如果涉及加密等 .NET 功能，CLR 类在数据处理方面可能具有优势。

您还了解了 SQL Server 的 XML 数据类型，以将 XQuery 表达式与 T-SQL 语句结合使用。

本章结束了第四部分“数据”。第五部分“表示”详细介绍了如何定义应用程序的用户界面。使用用户界面，您可以使用 WPF、Silverlight、Windows Forms 和 ASP.NET。

## 第五部分

## 表示

- 第 35 章：WPF 核心
- 第 36 章：使用 WPF 的业务应用程序
- 第 37 章：使用 WPF 创建文档
- 第 38 章：Silverlight
- 第 39 章：Windows Forms
- 第 40 章：ASP.NET 核心
- 第 41 章：ASP.NET 功能
- 第 42 章：ASP.NET 动态数据和 MVC

## WPF 核心

### 本章内容

- 作为基础绘图元素的形状和几何
- 使用转换进行缩放、旋转和倾斜
- 用于填充背景的画笔
- WPF 控件及其功能
- 使用 WPF 面板定义布局
- 样式、模板和资源
- 触发器和可视化状态管理器
- 动画
- 3-D

Windows Presentation Foundation (WPF) 是一个用于创建智能客户端应用程序 UI 的库。本章提供了有关 WPF 重要概念的广泛信息。您可以阅读大量不同控件及其类别的信息，了解如何使用面板排列控件，如何使用样式、资源和模板自定义外观，如何使用触发器和动画添加一些动态行为，以及了解 WPF 中的 3-D 入门知识。

### 概述

WPF 的一大特点是设计人员和开发人员的工作可以轻松分离。设计人员的工作成果可以直接由开发人员使用。要实现这一点，您需要了解可扩展应用程序标记语言，即 XAML。您应该阅读第 27 章“XAML 核心”以获取有关此 XAML 语法的信息。

本章的第一个主题为您概述了与 WPF 一起使用的类层次结构和类别，包括了解 XAML 原理所需的其他信息。WPF 由包含数千个类的多个程序集组成。为了让您能够在庞大的类数量中导航并找到所需内容，概述解释了 WPF 中的类层次结构和命名空间。

## 命名空间

Windows Forms 和 WPF 的类很容易混淆。Windows Forms 类位于 System.Windows.Forms 命名空间中，而 WPF 类位于 System.Windows 命名空间及其子命名空间中（System.Windows.Forms 除外）。Windows Forms 的 Button 类的全名为 System.Windows.Forms.Button，WPF 的 Button 类的全名为 System.Windows.Controls.Button。Windows Forms 在第 39 章中介绍。

下表描述了命名空间及其与 WPF 的功能。

| 命名空间 | 描述 |
| :--- | :--- |
| System.Windows | 这是 WPF 的核心命名空间。在此处可以找到 WPF 的核心类，例如 Application 类、用于依赖项对象的类（DependencyObject 和依赖项属性）以及所有 WPF 元素的基类 FrameworkElement。 |
| System.Windows.Annotations | 此命名空间中的类用于用户创建的注释和应用程序数据的备注，这些注释和备注与文档分开存储。命名空间 System.Windows.Annotations.Storage 包含用于存储注释的类。 |
| System.Windows.Automation | 此命名空间可用于 WPF 应用程序的自动化。有多个子命名空间可用。System.Windows.Automation.Peers 将 WPF 元素公开给自动化——例如，ButtonAutomationPeer 和 CheckBoxAutomationPeer。如果您创建自定义自动化提供程序，则需要命名空间 System.Windows.Automation.Provider。 |
| System.Windows.Baml2006 | 此命名空间是 .NET 4 中的新命名空间，包含 Baml2006Reader 类，该类用于读取二进制标记语言并生成 XAML。 |
| System.Windows.Controls | 这是可以找到所有 WPF 控件的命名空间，例如 Button、Border、Canvas、ComboBox、Expander、Slider、ToolTip、TreeView 等。在命名空间 System.Windows.Controls.Primitives 中，可以找到用于控件内的类。例如，Popup、ScrollBar、StatusBar、TabPanel 等。 |
| System.Windows.Converters | 此命名空间包含用于数据转换的类。不要指望在此命名空间中找到所有转换器类；核心转换器类在命名空间 System.Windows 中定义。 |
| System.Windows.Data | 此命名空间由 WPF 数据绑定使用。此命名空间中的一个重要类是 Binding 类，用于定义 WPF 目标元素与 CLR 源之间的绑定。数据绑定在第 36 章“使用 WPF 的业务应用程序”中介绍。 |
| System.Windows.Documents | 使用文档时，可以在此命名空间中找到许多有用的类。FixedDocument 和 FlowDocument 是可以包含此命名空间中其他元素的内容元素。使用命名空间 System.Windows.Documents.Serialization 中的类，可以将文档写入磁盘。命名空间 System.Windows.Documents.XpsPackaging 中的类用于创建 XPS 文档。 |
| System.Windows.Ink | Windows 平板电脑和 UMPC 设备的使用越来越多。使用这些 PC（尤其是 UMPC）时，用户输入。命名空间 System.Windows.Ink 包含用于处理墨迹输入的类。 |
| System.Windows.Input | 此命名空间包含用于命令处理、键盘输入、使用触控笔等的多个类。 |
| System.Windows.Interop | 为了与 Win32 和 WPF 进行集成，可以在此命名空间中找到类。 |

