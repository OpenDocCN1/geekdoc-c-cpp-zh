

```
assembly="System.WorkflowModel"
xmlns:wma="clr-namespace:System.WorkflowModel.Activities"
xmlns:b="clr-namespace:BasicService;assembly=BasicService"
xmlns:sc="clr-namespace:System;assembly=mscorlib"
xmlns:x="http://schemas.microsoft.com/WinFx/2006/xaml"
xmlns:ns="clr-namespace:System.ServiceModel"
xmlns:ss="clr-namespace:System.ServiceModel.Security;assembly=System.ServiceModel"
xmlns:ss="clr-namespace:System.Xml;assembly=System.Runtime.Serialization"
xmlns:p="http://schemas.microsoft.com/netfx/2008/"
xml:schema="schemas.microsoft.com/WinFx/2006/xaml"
xmlns:xs="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:con="http://schemas.microsoft.com/winfx/2006/xaml"
<Service.KnownProjections>
<SoapContractProjection x:Name="IWCFServiceSoapProjection">
<ServiceContract x:Name="IWCFServiceContract">
<OperationContract Name="GetMessage" x:Name="GetMessage">
<OperationArgument Name="customerID" Type="p:String" />
<OperationArgument Direction="Out" Name="Result" Type="p:String" />
</OperationContract>
</ServiceContract>
</SoapContractProjection>
</Service.KnownProjections>
<Service.Implementation>
<WorkflowServiceImplementation Name="WCFService" xmlns:clr="System.WorkflowServiceModel" x:Class="System.WorkflowServiceModel.WorkflowServiceImplementation.Body">
<WorkflowServiceImplementation.Body>
<ServiceOperation OperationContract="{x:Reference IWCFService.GetMessage}" CanCreateInstance="true" xmlns="clr-namespace:System.WorkflowServiceModel.Activities" assembly=System.WorkflowServiceModel>
<ServiceOperation.Body>
<DynamicActivity x:Class="System.WorkflowModel.DynamicActivity" xmlns:x="http://schemas.microsoft.com/WinFx/2006/xaml" assembly=System.WorkflowModel>
<DynamicActivity.InVariables>
<Variable x:Name="customerID" x:TypeArguments="p:String" />
</DynamicActivity.InVariables>
<DynamicActivity.OutVariables>
<Variable x:Name="Result" Type="p:String" />
</DynamicActivity.OutVariables>
<DynamicActivity.Implementation>
<wma:Assign x:TypeArguments="p:String" To="out [Result]" Value="Result" />
<DynamicActivity.Implementation>
</ServiceOperation.Body>
</ServiceOperation>
</WorkflowServiceImplementation.Body>
</WorkflowServiceImplementation>
</Service.Implementation>
<Service.Endpoints>
<Endpoint Uri="http://localhost:8080/GetMessage">
<Endpoint.Binding>
<ss:BasicHttpBinding />
</Endpoint.Binding>
<Endpoint.Contract>
<ServiceContractProjection>
<SoapContractProjection>
<SoapContract Contract>
<ServiceContract x:Name="IWCFService">
<OperationContract Name="GetMessage">
<x:Name="IWCFService.GetMessage">
<OperationArgument Name="customerID" Type="p:String" />
<OperationArgument Name="Result">
<TypeMapping Direction="Out" />
</OperationArgument>
</OperationContract>
</ServiceContract>
</SoapContract>
</SoapContractProjection>
</ServiceContractProjection>
</Endpoint.Contract>
</Endpoint>
</Service.Endpoints>
</Service>
```

## 摘要

Windows Communication Foundation (WCF) 是微软提供的一个框架，用于简化设计和实现可相互通信的应用程序。它在单一伞下无缝集成了多种企业技术。本章介绍了 WCF 的基础知识，以及如何实现 WCF 服务并对其进行消费。

第 10 章侧重于 .NET 核心框架的增强功能，这些功能大多仅包含在 System 命名空间中。

### .NET 核心框架的增强功能

新 .NET Framework 版本的发布可能会影响核心运行时引擎（包括公共语言运行时和公共类型系统）、基类库 (BCL)、框架服务（如 ASP.NET、WPF、WCF 等）以及连接的工具和实用程序。

虽然 .NET 3.0、3.5 和 3.5 SP1 的变化主要针对框架服务部分和 BCL，但 .NET 4 版本显著触及了公共语言运行时 (CLR)，并添加了全新服务（及相关 BCL 类型）以转向新的编程范式。本章及后续章节（直至第 21 章）详细介绍了 .NET 4 中所有新的技术、范式、服务和工具。

本章介绍了核心 .NET Framework 的基本增强和改进。无论您使用的是 Windows Forms、ASP.NET、Windows Presentation Foundation (WPF)、Windows Workflow Foundation (WF)、Windows Communication Foundation (WCF)、Silverlight、Azure、SQL Server、SharePoint 还是与 .NET 一起使用的任何其他技术，都可以在托管应用程序中独立使用它们。

本章您将发现以下内容：

- CLR 的变化 — 此 .NET 框架版本拥有许多出色增强功能的新 CLR。现在，本机进程可以并行托管多个 CLR 版本。作为对组件对象模型 (COM) 互操作性和版本复原能力的重要改进，CLR 可以处理类型等效性。此版本的编程语言变化主要涉及基于名为动态语言运行时 (DLR) 的新组件的动态功能。

- 并行计算 — 使用任务并行库 (TPL) 和并行语言集成查询 (PLINQ)，您可以将顺序算法转换为并发算法，而无需为线程基础设施编写大量样板代码。当您可以将算法拆分为可并行运行的任务时，TPL 承担并发执行它们的挑战，同时完全向您隐藏低级构造（如线程、信号量、锁等）。

- 代码契约 — 契约允许您在代码中表达前置条件、后置条件和对象不变量，以用于运行时检查、静态分析和文档。

- 托管扩展性框架 (MEF) — .NET 4 包含一种新技术，允许您将静态编译的应用程序转换为动态组合的应用程序。使用 MEF，您拥有一个灵活的插件系统，其组合基于声明性语法，几乎无需任何样板代码。

### 公共语言运行时的变化

毫无疑问，CLR 是 .NET Framework 的灵魂。在 .NET 历史初期，.NET 1.0、.NET 1.1 和 .NET 2.0 各自拥有自己的 CLR。.NET 3.0、.NET 3.5 和 .NET 3.5 SP1 框架版本使用 CLR 2.0，因为这些版本旨在扩展 BCL 并向框架添加体系结构服务（如 WF、WCF、WPF 和 CardSpace）。

近五年后，.NET 4 随附一个版本号始终为 4.0 的新 CLR。在本节中，您将了解 CLR 4.0 的以下重要核心功能：

- 现在，本机进程可以并行托管多个 CLR 版本。
- DLR 是 .NET Framework 的有机组成部分。
- CLR 中实现的类型等效性功能有助于部署访问 COM 对象的应用程序，而无需部署主互操作程序集 (PIAs)。

本节包含使用 C# 4.0 语法的示例代码，主要是名为动态绑定的功能，但也包括命名参数和可选参数。您可能不熟悉这些语法元素。第 25 章将附带许多有用的代码片段，对它们进行详细概述。您可以在不了解这些构造的情况下继续阅读本章，因为它们足够直观。如果您在源代码中发现怀疑是语法错误或拼写错误的内容，请注意，那可能不是错误，而是 C# 4.0 语法的使用。

#### 进程内并行执行

微软的 CLR 开发团队投入了大量资源，以在 CLR 之间提供兼容性，使每个新版本都与旧版本高度兼容。理论上，每个新版本的 .NET Framework 都可以开发为与旧版本完全兼容，具体的 CLR 可以运行使用任何先前版本开发的应用程序。这样一来，旧版 .NET Framework 可以无缝更新到较新版本，使计算机上只安装一个（最新）版本，同时仍能运行最初针对旧版框架开发的应用程序。

#### 了解并行执行

这种方法存在严重限制。追求完全兼容意味着任何设计问题、命名错误或范式决策都应永久保留在框架中。这根本行不通，因为这对未来创新是非常严格的限制！_完全兼容_ 不仅意味着所有源代码都能与所有新框架版本一起编译，还意味着所有记录和未记录的行为都保持不变。例如，即使您的机器上有多个 CPU 内核，任何现有框架实现也不能隐式利用此功能，因为存在向后兼容性问题，因为 .NET Framework 1.0 BCL 是针对单个 CPU 内核设计的。

CLR 团队避免了“单一 CLR 统治”的场景，并从第一个版本开始就为 .NET Framework 设计了在同一台计算机上并行运行独立版本的功能。从防止“创新瓶颈”的角度来看，这是一种好的方法。然而，并行场景引发了一个重要问题：应用程序或组件应使用计算机上安装的哪个 CLR 版本。

#### CLR 4.0 之前的问题

.NET Framework 旨在使用构建应用程序时所用的 CLR 来运行应用程序。嗯，这个想法对于托管应用程序效果很好。CLR 加载到应用程序的进程空间中，这简单地就能工作。但是，当原始 CLR 不存在时，应用程序必须与计算机上自动安装的最新版本的另一个 CLR 版本一起运行。

本机应用程序（如 Word、Excel、Outlook 或其他期望 COM 扩展的应用程序）使用托管 COM 组件时存在问题。如果本机应用程序尝试加载两个带有独立 CLR 的托管 COM 组件，则根本无法实现。只能将一个 CLR 版本加载到操作系统进程中，而这总是计算机上安装的最新版本。

#### .NET 4 中 CLR 托管的变化

CLR 4.0 提供了一种新的并行托管方法。安装新的 .NET Framework 对现有应用程序没有影响。托管应用程序及其加载的加载项针对其构建和测试所用的 .NET Framework 版本运行。与先前版本不同，应用程序不会自动使用计算机上安装的最新 .NET Framework，除非明确指示如此。

本机应用程序现在可以托管使用独立 CLR 构建和测试的托管 COM 组件。进程可以并行托管多个 CLR 版本，因此每个 COM 组件都可以与其注册所用的 CLR 版本一起运行。

