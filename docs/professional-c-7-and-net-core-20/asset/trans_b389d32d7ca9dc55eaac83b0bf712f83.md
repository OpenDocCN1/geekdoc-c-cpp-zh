

结果证明这是一个巨大的优势，因为它允许进行单元测试和代码复用。由于我以这种方式分离了事物，迁移到另一种技术轻而易举。如今，此网站运行于 ASP.NET Core。

至于 Windows 应用，技术同样变化迅速。多年来，Windows Forms 一直是包装原生 Windows 控件以创建桌面应用程序的首选技术。接下来是 Windows Presentation Foundation (WPF)，其中用户界面使用 eXtensible Application Markup Language (XAML) 定义。Silverlight 为在浏览器中运行的基于 XAML 的应用程序提供了轻量级框架。Microsoft Store 应用随 Windows 8 推出，随后随着 Windows 8.1 变更为通用 Windows 应用，以支持在 PC 和 Windows 手机上运行的应用。随着 Windows 8.1 和 Visual Studio 2013，创建了三个共享代码的项目来同时支持 PC 和手机。随着 Visual Studio 2015、Windows 10 和通用 Windows 平台 (UWP) 的出现，这种情况发生了变化。你可以拥有一个项目，支持 PC、手机、Xbox One、Windows IoT、带 Surface Hub 的大屏幕，甚至 Microsoft HoloLens。

一个支持所有 Windows 10 平台的项目可能不符合你的需求。你能编写仅支持 Windows 10 的程序吗？你的一些客户可能仍在运行 Windows 7。在这种情况下，WPF 是答案，但它不支持 HoloLens 和 Xbox 等其他 Windows 10 设备。支持 Android 和 iOS 呢？你也可以使用 Xamarin 来创建 C# 和 .NET 代码，但情况不同。

目标应当是尽可能多地复用代码，以支持所需的平台，并能轻松在不同技术之间切换。这些目标——在许多组织中，管理与开发合并为 DevOps，以快速向用户交付新功能和错误修复——需要自动化测试。单元测试是必须由应用程序架构支持的必要条件。

> NOTE 单元测试在第 28 章“测试”中介绍。

对于基于 XAML 的应用程序，Model-View-ViewModel (MVVM) 设计模式被青睐用于将视图与功能分离。该设计模式由 Expression Blend 团队的 John Gossman 发明，作为对 Model-View-Controller (MVC) 和 Model-View-Presenter (MVP) 模式的改进，以更好地适配 XAML，因为它使用数据绑定，这是 XAML 的首要特性。

对于基于 XAML 的应用程序，XAML 文件与代码隐藏文件紧密耦合。这使得代码隐藏难以复用，也难以进行单元测试。为解决此问题，MVVM 模式允许代码与用户界面更好地分离。

原则上，MVVM 模式并不难理解。但是，在基于 MVVM 模式创建应用程序时，你需要注意更多问题：多种模式会发挥作用，以使应用程序运行并实现复用，包括用于实现与实现独立以及视图模型之间通信的依赖注入机制。

本章将介绍所有这些内容，有了这些信息，你不仅可以在 Windows 应用和 Windows 桌面应用程序中使用相同的代码，还可以借助 Xamarin 在 iOS 和 Android 上使用它。本章提供了一个示例应用，涵盖了支持不同技术所需的良好分离的所有不同方面和模式。

## 定义 MVVM 模式

首先，让我们来看看 MVC 设计模式，它是 MVVM 模式的起源之一。Model-View-Controller (MVC) 模式将模型、视图和控制器分开（参见图 34-1）。模型定义在视图中显示的数据，以及关于数据如何更改和操作的业务规则。控制器是模型和视图之间的管理器，它更新模型，并将数据发送到视图进行显示。当用户请求到来时，控制器采取行动，使用模型，并更新视图。

![](img/f39ef1cbdb002552be11a83e02969baf_1229_0.png)

图 34-1

> NOTE MVC 模式与 ASP.NET MVC 广泛配合使用，将在第 31 章“ASP.NET Core MVC”中介绍。

使用 Model-View-Presenter (MVP) 模式（参见图 34-2），用户与视图交互。演示器包含视图的所有业务逻辑。演示器可以通过将视图接口作为契约来与视图解耦。这允许为单元测试轻松更改视图实现。在 MVP 中，视图和模型彼此完全屏蔽。

![](img/f39ef1cbdb002552be11a83e02969baf_1229_1.png)

![](img/f39ef1cbdb002552be11a83e02969baf_1229_2.png)

图 34-2

用于基于 XAML 的应用程序的主要模式是 Model-View-ViewModel 模式 (MVVM)（参见图 34-3）。该模式利用了 XAML 的数据绑定功能。在 MVVM 中，用户与视图交互。视图使用数据绑定从视图模型访问信息，并调用视图模型中在视图中绑定的命令。视图模型没有直接依赖于视图。视图模型本身使用模型来访问数据，并从模型获取更改信息。

在本章的以下部分中，你将看到如何使用此架构与应用程序一起创建视图、视图模型、模型以及其他所需的模式。

图 34-3

### 共享代码

在创建示例解决方案并开始创建模型之前，我们需要退后一步，了解在不同平台之间共享代码的不同选项。本节介绍了不同选项，以应对你需要支持的不同平台和你需要的 API。

### 将 API 契约与通用 Windows 平台配合使用

通用 Windows 平台定义了适用于所有 Windows 10 设备的 API。但是，此 API 随版本而变化。通过项目属性中的应用程序设置（参见图 34-4），你可以定义应用程序的目标版本（即你要构建的版本）以及系统所需的最低版本。你选择的所有软件开发工具包 (SDK) 的版本都需要安装在你的系统上，以便你可以验证哪些 API 可用。对于使用目标版本中不可用于最低版本的功能，你需要在使用该 API 之前以编程方式检查设备是否支持你需要的特定功能。

![](img/f39ef1cbdb002552be11a83e02969baf_1230_0.png)

图 34-4

使用 UWP，你可以支持不同的设备系列。UWP 定义了多个设备系列：通用、桌面 (PC)、移动、IoT (Raspberry Pi)、Surface Hub、全息 (HoloLens) 和 Xbox。随着时间的推移，将会有更多设备系列。这些设备系列中的每一个都提供仅适用于该系列设备的 API。设备系列的 API 通过 API 契约指定。每个设备系列可以提供多个 API 契约。

你可以使用特定于设备系列的功能，但仍然可以创建一个在所有设备上运行的二进制映像。通常，你的应用程序不会支持所有设备系列，但可能支持其中几个。要支持特定设备系列并使用该系列的 API，你可以从解决方案资源管理器添加扩展 SDK；选择引用 -> 添加引用，然后选择通用 Windows -> 扩展（参见图 34-5）。在那里，你可以查看已安装的 SDK 并选择所需的 SDK。

![](img/f39ef1cbdb002552be11a83e02969baf_1231_0.png)

图 34-5

选择扩展 SDK 后，你可以在验证 API 契约是否可用后从代码中使用该 API。ApiInformation 类（命名空间 Windows.Foundation.Metadata）定义了 IsApiContractPresent 方法，你可以使用该方法检查具有特定主版本和次版本的特定 API 契约是否可用。以下代码片段请求 Windows.Phone.PhoneContract，主版本 1。如果此契约可用，则可以使用 VibrationDevice：

```
if (ApiInformation.IsApiContractPresent("Windows.Phone.PhoneContract", 1))
{
    VibrationDevice vibration = VibrationDevice.GetDefault();
    vibration.Vibrate(TimeSpan.FromSeconds(1));
}
```

> NOTE 你也可以使用 XAML 代码检查可用的 API 契约。有关条件 XAML 的信息，请阅读第 33 章“Windows 应用”。

你可能担心会得到到处都在检查 API 契约的复杂代码。如果你只针对单个设备系列，则不需要检查 API 是否存在。在前面的示例中，如果应用程序仅针对手机，则不需要 API 检查。如果你针对多个设备平台，则只需检查你正在调用的设备特定 API。你可以仅通过使用通用 API 编写跨多个设备系列的有用应用程序。如果你支持多个设备系列并有大量设备特定的 API 调用，我建议你避免使用 ApiInformation，而是使用依赖注入。

> NOTE 有关依赖注入 (DI) 和使用 DI 容器的更多信息，请阅读第 20 章“依赖注入”。

