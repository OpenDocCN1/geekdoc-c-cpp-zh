

- 常用的可绘制对象和布局类型
- 错误字符串和标准按钮文本
- 系统样式和主题

您可以通过在资源名称前指定 @android 包名，在布局文件等其他资源中引用系统资源。例如，要将背景设置为较深灰色的系统颜色，请将相应的背景颜色属性设置为 @android:color/darker_gray。

您可以通过 android.R 类以编程方式访问系统资源。如果我们回到之前的动画示例，本可以使用系统动画而不是自定义动画。以下是相同的动画示例，只不过它使用系统动画实现淡入效果：

```
ImageView flagImageView =
    (ImageView)findViewById(R.id.ImageView01);
flagImageView.setImageResource(R.drawable.flag);
Animation an = AnimationUtils.
    loadAnimation(this, android.R.anim.fade_in);
flagImageView.startAnimation(an);
```

> **警告**
>
> 虽然引用系统资源可以让您的应用程序界面与特定设备的其余用户界面更加一致（这是用户会欣赏的），但这样做时仍需谨慎。如果某个设备的系统资源差异很大，或者未包含您的应用程序依赖的特定资源，则您的应用程序可能显示不正确或行为不符合预期。名为 RsEnum（https://play.google.com/store/apps/details?id=com.risesoftware.rsenumemulator）的可安装应用程序可用于枚举和显示给定设备上可用的各种系统资源。因此，您可以快速验证目标设备上的系统资源可用性。

## 摘要

Android 应用程序依赖于各种类型的资源，包括字符串、字符串数组、颜色、尺寸、可绘制对象、图形、动画序列、布局等。资源也可以是原始文件。其中许多资源使用 XML 定义，并组织到特别命名的项目目录中。默认资源和备用资源都可以使用此资源层次结构定义。

资源使用 R.java 类文件进行编译和访问，该文件在保存应用程序资源时由 Android Studio 自动生成，允许开发人员以编程方式访问资源：

## 测验问题

- 1. 判断题：所有图形都存储在 res/graphics 目录结构下。
- 2. Android SDK 支持哪些资源类型？
- 3. 您会使用哪个 Resources 方法来检索字符串资源？
- 4. 您会使用哪个 Resources 方法来检索字符串数组资源？
- 5. Android SDK 支持哪些图像格式？
- 6. 引用资源的格式是什么？

## 练习

- 1. 使用 Android 文档，创建不同类型可绘制资源的列表。
- 2. 使用 Android 文档，创建用于数量字符串（<plurals>）的 <item> 元素的 quantity 属性的可用关键字值列表。
- 3. 提供在 XML 中定义的 TypedArray 示例。

## 参考和更多信息

Android API 指南：“应用资源”：
http://d.android.com/guide/topics/resources/index.html
Android API 指南：“资源类型”：
http://d.android.com/guide/topics/resources/available-resources.html

## 探索构建块

大多数 Android 应用程序不可避免地需要某种形式的用户界面。在本章中，我们讨论 Android SDK 中可用的用户界面元素。其中一些元素向用户显示信息，而另一些则是可用于从用户收集信息的输入控件。在本章中，您将学习如何使用各种常见的用户界面控件来构建不同类型的屏幕。

### 介绍 Android 视图和布局

在深入探讨之前，我们需要定义一些术语，以便在全面介绍这些功能之前，让您更好地理解 Android SDK 提供的某些功能。首先，让我们谈谈 View 以及它对 Android SDK 的含义。

### Android 视图

Android SDK 有一个名为 android.view 的 Java 包。该包包含与屏幕绘制相关的多个接口和类。但是，当我们提到 View 对象时，实际上是指该包中的一个类：android.view.View 类。

View 类是 Android 中的基本用户界面构建块。它代表屏幕的一个矩形部分。View 类充当 Android SDK 中几乎所有用户界面控件和布局的基类。

### Android 控件

Android SDK 包含一个名为 android.widget 的 Java 包。当我们提到控件时，通常是指该包中的一个类。Android SDK 包含用于绘制大多数常见对象的类，包括 ImageView、FrameLayout、EditText 和 Button 类。如前所述，所有这些控件都派生自 View 类。

本章主要介绍用于显示和收集用户数据的控件。我们将详细介绍其中许多基本控件。

您的布局资源文件由不同的用户界面控件组成。有些是静态的，您无需以编程方式处理它们。其他控件，您希望能够在 Java 代码中访问和修改。每个您希望能够以编程方式访问的控件都必须使用 android:id 属性指定唯一标识符。您使用此标识符在 Activity 类中通过 findViewById() 方法访问控件。大多数时候，您需要将返回的 View 转换为相应的控件类型。例如，以下代码说明如何使用其唯一标识符访问 TextView 控件：

```
TextView tv = (TextView) findViewById(R.id.textview01);
```

> 不要将 android.widget 包中的用户界面控件与应用小部件混淆。AppWidget（android.appwidget）是应用程序扩展，通常显示在 Android 主屏幕上。

### Android 布局

android.widget 包中一种特殊的控件称为布局。布局控件仍然是 View 对象，但它实际上不会在屏幕上绘制任何特定内容。相反，它是用于组织其他控件（子项）的父容器。布局控件决定子控件在屏幕上的绘制方式和位置。每种布局控件都使用特定规则绘制其子项。例如，LinearLayout 控件将其子控件绘制在单个水平行或单个垂直列中。同样，TableLayout 控件以表格形式显示每个子控件（在特定行和列中的单元格内）。

在第 8 章“使用布局定位”中，我们将各种控件组织在布局和其他容器中。这些特殊的视图控件（派生自 android.view.ViewGroup 类）只有在您了解这些容器可以容纳的各种显示控件后才有用。出于必要，我们在本章中使用一些布局视图对象来说明如何使用先前提到的控件。但是，我们直到第 8 章才会详细介绍 Android SDK 中可用的各种布局类型。

> 本章中提供的许多代码示例均摘自 ViewSamples 应用程序。ViewSamples 应用程序的源代码可在本书网站（http://introductiontoandroid.blogspot.com）上下载。

### 使用 TextView 向用户显示文本

TextView 控件是 Android SDK 中最基本的用户界面元素或控件之一。您使用它在屏幕上绘制文本。您主要使用它来显示固定文本字符串或标签。

通常，TextView 控件是其他屏幕元素和控件中的子控件。与大多数用户界面元素一样，它派生自 View 并位于 android.widget 包中。因为它是 View，因此标准属性（如宽度），

