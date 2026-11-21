

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_64_0.png)

图 1.15 实体数据模型向导简化了 Code First 和 Model First EF 开发的创建过程。

向导的下一步是定义到数据库的连接字符串。此连接字符串将为你存储在应用程序配置文件中。最后一步是选择你希望向导为其生成 Code First 访问的表。图 1.16 显示了从数据库中选择 Customers 和 Orders 的示例。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_65_0.png)

图 1.16 使用实体数据模型向导选择要用于 Code First 开发的目标表。

Visual Studio 向导随后生成一个数据库上下文类和用于表示每个数据库表的简单类。数据库上下文类（派生自 System.Data.DbContext）定义了你用于处理数据的对象（类型为 DbSet<TEntity>）。DbContext 类知道如何获取到数据库的连接并读取和写入数据。图 1.17 显示了代码编辑器中此类的示例。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_66_0.png)

图 1.17 Code First DbContext 对象以对象形式提供对数据库表的访问。

向导生成的简单 POCO 类包含表示数据库字段的属性。这些类不依赖于 EF。你使用特性来设置数据验证规则，例如必填字段和最大字符串长度。图 1.18 显示了向导生成的 Customer 类。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_67_0.png)

图 1.18 向导可以代你生成 Code First POCO 类。

最后一步是编写代码将数据读入 Code First 模型，使用它，并在需要时将数据写回数据库。Entity Framework 为开发人员使这一过程变得简单。你通过创建 DbContext 的新实例来访问数据。然后，你可以使用 DbContext 和 DbSet 集合创建 LINQ 查询来访问该数据。你还可以向 DbSet 集合添加项，并告诉上下文保存你的更改。图 1.19 显示了在控制台应用程序中查询 Customer 表的示例。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_68_0.png)

图 1.19 使用 DbContext 对象从数据库访问数据。

### 注意

Visual Studio、.NET Framework 甚至 EF 都提供了许多其他处理数据的方式。这包括 EF 模型优先开发、数据同步、数据集等。数据访问和开发在第 13 章“使用数据库”中有详细介绍。

## 编写移动应用

Visual Studio 允许开发人员以多种方式面向移动设备。你可以创建使用 SPA 模板以适应各种设备大小的网站。当然，Visual Studio 支持原生 Windows Phone 和 Windows Store 应用程序。Visual Studio 2015 中的新功能是能够使用 Visual Studio Tools for Apache Cordova 编写原生跨平台应用程序。

### 注意

Apache Cordova (http://cordova.apache.org/) 是一个开源项目，提供应用程序包装器和设备 API，用于在 Mac、Windows 和 Linux 上访问原生功能。

Apache Cordova 工具允许你从单个 Visual Studio 项目构建和调试面向 iOS、Android、Windows 和 Windows Phone 的应用程序。你可以使用 Windows Phone 模拟器、全新的 Visual Studio Emulator for Android 或将设备（例如 iPad）连接到开发计算机来运行和测试应用程序。你从 Visual Studio 的次要安装程序安装 Apache Cordova 工具。这将设置各种模拟器并为你提供构建跨平台移动应用程序所需的 SDK。

你的 Apache Cordova 应用程序是作为包装在原生外壳中的 HTML5、CSS 和 JavaScript 应用程序编写的。这种组合使你能够编写单个代码库来面向所有这些设备。你可以通过给定的原生外壳访问原生设备，用于本地存储、相机功能和条形码扫描等操作。

## 创建 Apache Cordova 应用

Apache Cordova 跨平台应用程序有许多组件。这包括必须安装和配置的九个以上的依赖项。幸运的是，Visual Studio 为开发人员简化了此过程。要开始，你创建一个新项目。Apache Cordova 应用程序模板位于 JavaScript 语言组下，如图 1.20 所示。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_69_0.png)

图 1.20 你可以在 JavaScript 模板下找到 Apache Cordova 项目模板。

该项目模板对 Web 开发人员来说应该很熟悉。它包括核心 Web 文件夹 css、images 和 scripts。你的屏幕是作为 HTML 页面编写的（请参见图 1.21 中的 index.html）。merges 和 res 文件夹是 Cordova 特定的；merges 文件夹用于代码的平台特定替代；res 文件夹用于特定平台的图标和启动屏幕。图 1.21 显示了 Cordova 应用程序的解决方案资源管理器视图。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_70_0.png)

图 1.21 Apache Cordova 项目结构对 Web 开发人员来说应该很熟悉。

你使用标准 HTML、CSS 和 JavaScript 编写 Cordova 屏幕。同样，这对 Web 开发人员来说应该很熟悉。你可以直接从 Visual Studio 运行和预览应用程序。为此，你在工具栏中选择平台（请参见图 1.21 中的 Android），然后选择设备模拟器（请参见图 1.21 中的 Ripple – Nexus (Galaxy)）。从那里，你按下绿色运行（或播放）按钮。这将构建你的应用程序并启动相应的模拟器。它还让你从 Visual Studio 访问 DOM 资源管理器。图 1.22 显示了 Cordova 应用程序在 Ripple 模拟器/调试器中运行且 Visual Studio 控制调试过程的简单示例。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_71_0.png)

图 1.22 示例应用程序正在 Apache Ripple Android 模拟器中调试。

### 注意

移动应用程序在第 VII 部分“创建移动应用”中介绍。这包括 Windows Phone/Store 应用程序和基于 Apache Cordova 构建的跨平台应用程序。

## 摘要

Visual Studio 的新版本对外面所有不同的开发阵营都意义重大。Visual Studio 影响着使用 C++、C#、Visual Basic .NET 和许多其他语言编写代码的开发人员。数百万开发人员每天启动并运行他们最喜欢的工具。他们将大部分工作时间、天、周和月用于使用该工具架构和构建解决方案。我们希望本章让你了解为构建下一个应用程序而可用的众多可能性。

## 第 2 章 Visual Studio IDE

- 安装 Visual Studio
- 管理 IDE 设置
- 入门
- 创建你的第一个项目
- 浏览 IDE
- 管理 IDE 的众多窗口
- 对 Visual Studio 提供反馈

当你进入新领域时，咨询指南通常是明智的。至少，在出发进行新冒险之前，快速查看一下地图是必要的。对于接近 Visual Studio 2015 这样规模和广度的新开发工具，情况也是如此。在错误的起点上开始第一个项目之前，熟悉一下该工具是明智的。

本章是你的快速、直截了当的指南。它旨在你出发前为你定向。我们涵盖安装、配置、启动 IDE 以及了解项目、菜单、工具、编辑器和设计器方面的工具布局的基础知识。我们还指出 2015 年的新增和改进功能。让我们开始吧。

### 安装 Visual Studio

Visual Studio 2015 的安装与早期版本保持相似。该应用程序托管许多工具。取决于你的购买情况，这些项目的一个子集在安装期间可用。（有关 Visual Studio 版本的比较，请参见第 1 章“Visual Studio 2015 快速导览”。）如果你有幸拥有 Visual Studio Enterprise，你将获得安装的完整选项集。然而，对于拥有 Visual Studio Professional 的用户，你可以在打算构建的应用程序类型之间进行选择，例如 Microsoft Office 开发人员工具、Microsoft Web 开发人员工具、跨平台移动开发、通用 Windows 应用开发工具等。图 2.1 显示了 Visual Studio Professional 2015 的设置选项选择页面。

