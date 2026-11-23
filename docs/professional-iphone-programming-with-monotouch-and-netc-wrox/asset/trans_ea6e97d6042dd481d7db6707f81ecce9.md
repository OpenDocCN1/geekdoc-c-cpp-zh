

使用 .NET 时，可执行文件体积相当小。每个应用程序都共享 .NET Framework，因此应用程序不带有框架的自己的副本。MonoTouch 未内置于 iPhone，其应用程序必须自带框架副本；MonoTouch 会被编译到你的应用程序中。结果是，MonoTouch 应用程序在磁盘上占用的空间比可比拟的 Objective-C 应用程序更大。

虽然 MonoTouch 是商业授权产品，但它仍是一个持续开发中的产品，MonoTouch 可能不支持特定的命名空间或程序集。针对这种情况，你有两种选择：

- 等待 MonoTouch 产品实现该程序集。
- 将必要的代码或程序集拉入你的项目。如果应用程序需要使用 System.Web.* 命名空间中的代码，这种情况相当常见。

除了为 iPhone 构建应用程序的技术问题外，开发者还应了解的一些设计问题包括：

- 不要为桌面环境设计应用程序，并认为它可以缩小到 iPhone 或任何移动设备上运行。iPhone 不具备桌面计算机的显示屏、硬件或存储空间。iPhone 和移动设备应用程序非常适合小型、特定用途的功能，但不应该执行桌面应用程序的所有操作。

- iPhone 模拟器是一个很好的工具，但不要将测试局限于 iPhone 模拟器。模拟器终究只是模拟器。iPhone 模拟器配有键盘和鼠标。要真正测试复杂的设计，应用程序必须在实体 iPhone 上进行测试。

## APPLE IPHONE SDK 工具

iPhone 最初发布时，你无法在设备上直接运行第三方原生应用程序——直到 2008 年 3 月 6 日，Apple 发布了 SDK 的第一个测试版。iPhone SDK 允许第三方编写应用程序并在设备上原生运行。从那时起，iPhone SDK 的更新测试版和正式版源源不断。最初，iPhone SDK 同时支持 iPhone 和 iPod Touch。随着 iPhone SDK 3.2 版测试版的发布，Apple 增加了对 iPad 平板设备的支持。

## 工具

Apple SDK 包含一系列对 MonoTouch 开发者很重要的工具。这些工具包括：

- Xcode：用于在 Apple 环境中进行开发的一套工具，主要工具是 IDE。虽然 MonoTouch 不直接使用 Xcode IDE，但它可以帮助你创建要部署到设备上的简单应用程序。你也可以使用它来验证关联设备上的证书和配置信息是否正常工作。

- Interface Builder：Interface Builder (IB) 允许以图形方式创建用户界面。MonoDevelop IDE 与 IB 集成，并将 IB 中创建的界面转换为可由 MonoTouch 调用的用户界面。

- 模拟器：允许模拟 iPhone、iPod Touch 和 iPad。请注意，模拟器不运行 ARM 代码。它运行 x86 代码。

- 针对设备所需的库：这包括 Cocoa Touch、音频、视频、网络、SQLite、线程、电源管理以及通用 OS X 内核的库。

## 许可

SDK 是免费下载的。不幸的是，要为 iPhone 发布软件，开发者必须加入 iPhone 开发者计划。撰写本文时，加入费用为每年 99 美元。加入费用因国家而异。将应用程序分发到设备的能力取决于是否拥有必要的开发证书。开发者加入 iPhone 开发者计划后，即可通过 Apple 开发者网站获取这些证书。

## 摘要

本章介绍了市场上的以下项目：

- iPhone、其许可及其操作系统
- .NET Framework 和 Mono
- MonoTouch，允许 .NET 开发者面向 iPhone 进行开发
- MonoDevelop，允许开发者拥有一个良好的构建 IDE 来使用 MonoTouch 编写代码

你现在应该熟悉使用 .NET/C# 为 iPhone 构建原生应用程序所需的工具。下一章将探讨使用 MonoDevelop 构建 MonoTouch 应用程序的具体内容。第 3 章和第 4 章描述了如何使用用户控件进行用户输入以及以标准外形向用户展示数据。本书的其他章节将探讨 iPhone 的特定部分，例如地图、加速度计和 iPad。

## MonoTouch 简介

## 本章内容

- MonoTouch 入门
- 将 MonoDevelop 与 MonoTouch 配合使用
- MonoTouch 与 Interface Builder
- 调试和部署

什么是 MonoTouch？如果你购买了这本书，你可能至少有一些基本概念，但本章旨在为你提供这个问题的要点，以便你有一个坚实的基础来尝试并将你的开发技能应用于 iPhone 应用程序开发。

简单来说，MonoTouch 是一组工具，允许开发者在 Mac 上利用现有的 .NET Framework 知识构建 iPhone 和 iPod Touch 应用程序。MonoTouch 应用程序编程接口 (API) 提供了核心 .NET 3.5 Framework 功能与 iPhone SDK 提供的核心 API 的组合。为了实现这一点，.NET Framework 被编译为 ARM 代码，以便在 iPhone 设备上运行；而 iPhone 原生 API（使用 Objective-C 和 C 编写的 API）则通过 C# 与原生 API 本身之间的互操作性公开。这使开发者能够以熟悉的方式、以及基于其 C# 知识感到舒适的方式来针对这些外部 API 进行编码。

## 开发前

我要先做一个假设，即你拥有一台 Intel Mac。原因在于 Apple iPhone SDK 仅支持这类机器进行开发。由于 MonoTouch 使用 iPhone SDK，你也需要遵守 Apple 施加的开发限制。要让你的第一个 MonoTouch 应用程序运行起来，你需要做几件事：

- 1. 确保你的 Intel Mac 运行的版本至少为 10.5.7。
- 2. 下载并安装 Mono 框架：www.go-mono.com/mono-downloads/download.html。
- 3. 下载并安装 MonoTouch：http://monotouch.net/。
- 4. 下载并安装 MonoDevelop：http://monodevelop.com/Download。
- 5. 下载并安装 iPhone SDK：www.apple.com/downloads/macosx/development_tools/iphonesdk.html。

> 安装顺序很重要，因为 MonoTouch 和 MonoDevelop 依赖于 Mono 框架。请确保按上述编号列表中所述的顺序安装这些项目。

现在你已经安装了所有组件，可以深入了解 MonoTouch 了。首先，我们希望你了解 MonoTouch 包含的内容。

## MonoTouch 的组件

MonoTouch 的四个组件如下：

- monotouch.dll，这是一个 C# 程序集，提供了通往 iPhone 原生 API 的绑定 API。（可绑定 API 的完整列表可在本章后面的表 2-2 中找到。）

- mtouch，这是一个命令行 SDK，会将代码编译为 C# 和公共中间语言 (CIL) 代码。然后，这些编译后的代码可以在模拟器或实际 iPhone 上运行。

- 一个用于 iPhone 开发的 MonoDevelop 插件，允许 MonoDevelop 使用命令行工具 mtouch，并支持与 Interface Builder 和 iPhone 模拟器集成。它还支持部署到设备，并构建用于分发到 App Store 和临时发布。

- Mono 运行时的商业许可，允许将 Mono 运行时与开发的代码进行静态链接，以便在 App Store 中销售。

## 什么是 Mono？

MonoTouch 的核心是 Mono。Mono（西班牙语意为“猴子”）是 .NET Framework 的开源实现。它由 Novell 创建，旨在实现跨平台版本的 .NET Framework。这意味着该框架可以在许多不同的平台上运行，例如 Apple OS X、Linux、Nintendo 的 Wii、Sony PlayStation 3 以及许多其他平台，包括

