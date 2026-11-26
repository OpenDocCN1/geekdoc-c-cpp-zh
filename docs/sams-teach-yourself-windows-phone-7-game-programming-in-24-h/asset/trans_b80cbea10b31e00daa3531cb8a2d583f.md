

![](img/d41fcfb94f02022f7416ccf67661ae3f_29_0.png)

图 1.3 Pocket Air Hockey，一款联网多人游戏。

最初的 Pocket PC 2000 设备没有统一的处理器标准，但后来使用了三种：Hitachi SH-3、NEC VR MIPS 和 StrongARM。ARM 处理器后来成为 Pocket PC 2002 的单一标准。与过去相比，近年来之所以会有如此多的版本发布，而核心操作系统（Windows CE）却没有重大更新，是因为需要跟上激进的手机市场对变化的需求，即使这种变化并非完全必要。当一家公司在其手机中推出某个微不足道的新功能时，所有竞争对手都必须想出一个令人信服的理由，让客户选择*他们的*手机而不是其他手机。运营商网络（主要是 T-Mobile、AT&T 和 Verizon）也大力推动新设备和新套餐，以维持客户并吸引新客户。因此，Windows Mobile 6 在 2007 年至 2009 年之间可能甚至无法辨认，但这些变化主要是外观上的，也涉及用户输入和应用程序支持。可以说，这个市场一片混乱！表 1.1 是该平台的历史发布列表。

## 表 1.1 Windows Mobile 历史

| 年份 | 核心 | 产品名称 |
|------|------|----------|
| 1994 | CE 1.0 | Windows CE 1.0 |
| 1997 | CE 2.0 | Windows CE 2.0 |
| 2000 | CE 3.1 | Pocket PC 2000 |
| 2002 | CE 3.2 | Pocket PC 2002 |
| 2003 | CE 4.2 | Windows Mobile 2003 |
| 2004 | CE 4.2 | Windows Mobile 2003 SE |
| 2005 | CE 5.0 | Windows Mobile 5 |
| 2007 | CE 5.2 | Windows Mobile 6 |
| 2008 | CE 5.2 | Windows Mobile 6.1 |
| 2009 | CE 5.2 | Windows Mobile 6.5 |
| 2010 | CE 6.0 | Windows Phone 7 |

> Windows Phone 7 原计划于 2009 年发布，核心基于 Windows CE 5.0——该核心可追溯至 2005 年。该核心太旧了，导致开发失败。那时，发布了一个过渡产品（Windows Phone 6.5），而 Windows Phone 7 则重新回到绘图板上。Windows Mobile 团队最终围绕新的 Windows CE 6.0 核心从头重建了新平台，并于次年（2010 年）发布。

## 硬件规格

我们今天在 WP7 中拥有的，是一个完全围绕 Windows CE 6.0 核心从零开始构建的全新操作系统，是一种现代触控架构，与 Windows 桌面计算机操作系统毫无相似之处。花了很多年，但微软终于完善了该平台！移动用户不再需要用触控笔点击。三星制造并连接到 AT&T 网络的示例手机如图 1.4 所示。WP7 目前直接与行业中的另外两款智能手机竞争：Apple iPhone 和 Google Android。Apple 是封闭架构，意味着只有 Apple 制造 iPhone 设备。而 WP7 和 Android 则与其说是移动设备，不如说是操作系统。这就是为什么 Android 和 WP7 格式有许多设备可用，但只有一款 iPhone。从开发者的角度来看，这种开放性使生活更加困难。例如，Android 可能过于开放，有许多不同的屏幕尺寸和硬件规格。为 iPhone 开发游戏？就规格而言，这小菜一碟，因为只有一款（当然，由于 iPad 屏幕分辨率更大，仍需要对设置进行调整）。

表 1.2 显示了撰写本文时大多数可用型号中的常见硬件规格。规格中最值得注意的是，它们现在在所有制造商中都遵循一个基本标准。Apple 已证明，极端的开放性和灵活性并不总是移动硬件可取的特性。Android 开发者今天面临的困难之一，是需要在单个代码库中支持许多不同的硬件设备。Windows Mobile 开发者在 Windows Phone 6.4 及更早版本中不得不处理类似的问题，但如您所见，WP7 有一个简单得多的硬件规格子集。这对开发者来说是一件好事，大大简化了代码，使开发者能够专注于游戏设计和游戏玩法，而不是不同品牌和型号之间的硬件特性。

![](img/d41fcfb94f02022f7416ccf67661ae3f_31_0.png)

图 1.4 由三星制造的 Windows Phone 7 设备。

## 表 1.2 Windows Phone 7 硬件规格

| 组件 | 规格 |
|---|---|
| CPU | 1GHz Qualcomm |
| 屏幕尺寸 | 3.50-4.50 |
| 分辨率 | 480x800 |
| 内存 | 8–16GB |
| Wi-Fi | 802.11g |
| 网络 | 3G |
| 加速度计 | 是 |
| GPS | 是 |
| FM 收音机 | 是 |
| 摄像头 | 5+ MP 720p |

## 摘要

WP7 是多种技术的出色集成，这些技术多年来不断发展，从早期的 Windows CE 和 Pocket PC 设备，到今天具有先进 3D 渲染功能的现代强大智能手机，真正将前沿游戏带到您手中。我们将在下一个小时开始为该平台编写一些代码。

## 问答

问：鑒于 Windows Mobile 的历史，Windows Phone 和其他智能手机设备的可能未来是什么？

答：这个答案是主观的，但可以通过观察 Windows Mobile、XNA Game Studio 以及 Xbox Live 和 iTunes 等服务的历史，推断出一种趋势，从而对未来得出合理的结论。智能手机和类似 iPad 的触控平板电脑已经能够完成我们需要它们做的大部分事情，在很大程度上取代了桌面 PC。10 年前的 Pocket PC 用户可能对进展感到惊喜，但不会惊叹不已，因为这项技术正在以可预测的速度发展。它们将变得更便宜、功能更强大，但 10 年后仍应可以辨认。

问：除了目前针对 Windows Phone、iPhone 和 Android 的工具之外，智能手机开发工具还可以做哪些改进？

答：开发者为 iPhone 只有一种选择，即 Xcode/Objective-C。对于 Android，主要是基于 Java 的环境，但也提供 C++ SDK。对于 Windows Phone，我们有同样功能齐全且免费的 Visual C# for Windows Phone 环境，可以使用 C# 构建基于 Silverlight 和 XNA 的项目。

## 研讨会

## 测验

- 1. Windows Phone 7 设备的标准屏幕分辨率是多少？
- 2. Windows Phone 7 的核心操作系统是什么？
- 3. 我们可以使用哪两种开发工具为 Windows Phone 7 构建应用和游戏？

## 答案

- 1. 480x800
- 2. Windows CE
- 3. Silverlight 和 XNA

## 练习

访问 App Hub 网站，查看适用于 Windows Phone 7 平台的应用和游戏，这将让您了解希望在 App Hub 商店中发布的游戏类型。该网站是 [App Hub 网站](http://www.microsoft.com/windowsphone/en-us/apps/default.aspx)。

本页故意留空

## 第 2 小时

## 使用 Visual C# 2010 开始 Windows Phone 开发

### 本小时将学习：

- 使用 Visual C# 2010 Express
- 创建 Silverlight 项目和使用 Expression Blend
- 创建 XNA Game Studio 项目

在本小时中，我们将探讨用于为 Windows Phone 7 平台编写代码的开发环境（这个词涵盖了所有运行移动操作系统的设备）。如果您是经验丰富的开发者，本小时中的一些信息可能显得多余或太基础。目标是为可能已经了解另一种语言但对 Visual C# 2010 和/或 XNA Game Studio 还不熟悉的开发者，提供特定于 Windows Phone 开发的信息。我们早期会从容不迫，以便涵盖所有基础知识，并在后续小时中无需重复关键步骤，例如如何创建新项目。每小时在所呈现的信息方面仍然独立，不需要按顺序逐小时学习。本小时将全部关于创建项目和使用 Visual C#。我们将探讨适用于 Windows Phone 的所有项目类型。

## Visual C# 2010 Express

在撰写本文时，Windows Phone 7 开发工具的当前版本是 Visual Studio 2010。为了让 Windows Mobile 平台的新手更简单地进行开发，微软设置了一个包，它将安装您在模拟器或实体 Windows Phone 设备上开发、编译和运行代码所需的一切——免费。此时的下载 URL 是 http://www.microsoft.com/express/Phone。如果您使用的是 Visual Studio 2010 的授权副本，例如

