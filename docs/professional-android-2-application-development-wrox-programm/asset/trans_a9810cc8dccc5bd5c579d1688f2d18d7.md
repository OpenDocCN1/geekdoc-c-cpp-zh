

## 清单 4-23：级别列表可绘制资源

```xml
<level-list xmlns:android="http://schemas.android.com/apk/res/android">
  <item android:maxLevel="0" android:drawable="@drawable/earthquake_0"/>
  <item android:maxLevel="1" android:drawable="@drawable/earthquake_1"/>
  <item android:maxLevel="2" android:drawable="@drawable/earthquake_2"/>
  <item android:maxLevel="3" android:drawable="@drawable/earthquake_3"/>
  <item android:maxLevel="4" android:drawable="@drawable/earthquake_4"/>
  <item android:maxLevel="5" android:drawable="@drawable/earthquake_5"/>
  <item android:maxLevel="6" android:drawable="@drawable/earthquake_6"/>
  <item android:maxLevel="7" android:drawable="@drawable/earthquake_7"/>
  <item android:maxLevel="8" android:drawable="@drawable/earthquake_8"/>
  <item android:maxLevel="10" android:drawable="@drawable/earthquake_10"/>
</level-list>
```

在代码中选择要显示的图像，请在显示级别列表可绘制资源的 View 上调用 setImageLevel，并传入您希望显示的 Drawable 的索引。

```
imageView.setImageLevel(5);
```

View 将显示与指定值相等或更大的索引对应的图像。在创建 Widget 布局时，级别列表可绘制资源特别有用。

## NinePatch 可绘制资源

NinePatch（或可拉伸）图像是标记图像中可拉伸部分的 PNG 文件。NinePatch 图像必须是以 .9.png 结尾的正确定义的 PNG 文件。NinePatch 的资源标识符是不带尾部 .9.png 的文件名。

NinePatch 是 PNG 图像的一种变体，它使用一像素边框来定义图像放大时可拉伸的区域。要创建 NinePatch，请在图像的左边和上边沿绘制代表可拉伸区域的单像素黑线。未标记的部分不会调整大小，并且每个标记部分的相对大小将随图像大小变化而保持不变。

> NinePatch 是为可能具有可变大小的 View 或 Activity 背景创建图像的强大工具。例如，Android 使用 NinePatch 来创建按钮边框。

## 分辨率和密度独立性

前四款 Android 手机都配备 3.2 英寸 HVGA 屏幕，开发者在设计用户界面时容易变得自满。在第一款 Android 手机发布后的近一年里，只有一种屏幕尺寸和像素密度需要设计。

2009 年底和 2010 年初，运行 Android 的设备数量激增，随着手机种类增多，屏幕尺寸和像素密度也出现了差异。

在创建 UI 时，必须意识到您的应用将运行在多种屏幕分辨率上（包括 HVGA、QVGA 和两种 WVGA——800x480 和 854x480）。同样，物理屏幕尺寸也开始超出 3.2 英寸，包括 3.7 英寸的 Nexus One 和 Motorola Droid，以及 4 英寸的 Sony Ericsson Xperia X10。

现在闸门已打开，您应预期您的应用将运行在更多种硬件上，可能包括平板电脑、上网本和消费电子产品。

以下部分将首先描述您需要考虑的屏幕范围以及如何支持它们，然后总结一些确保应用分辨率和密度独立性的最佳实践。最后，您将学习如何在不花大钱购买手机的情况下，针对多种屏幕硬件测试您的应用。

## 资源框架与分辨率独立性

Android 框架提供了多种技术，可帮助您针对各种屏幕尺寸和像素密度优化 UI。

本节将介绍可用于为不同屏幕配置存储备用资源和布局的资源目录限定符，以及可用于限制应用支持的屏幕尺寸的清单元素。

## 屏幕尺寸和像素密度的资源限定符

在第 3 章中，您了解了 Android 资源框架。使用此框架，您可以创建平行目录结构来存储不同主机硬件配置的外部资源。

本节总结了可用于包含不同屏幕尺寸、像素密度和宽高比的备用资源的文件夹名称限定符。

- 屏幕尺寸：屏幕相对于“标准”智能手机（例如 G1 或 Droid）的尺寸。
  - small: 小于标准 3.2 英寸的屏幕
  - medium: 典型的智能手机屏幕尺寸
  - large: 明显大于典型智能手机屏幕的屏幕，例如平板电脑或上网本的屏幕
- 像素密度：指显示屏上的像素密度。通常以每英寸点数（dpi）衡量，这是根据物理屏幕尺寸和分辨率计算得出的。
  - ldpi: 用于像素密度在 100 到 140dpi 范围内的屏幕的低密度资源
  - mdpi: 用于像素密度为 140 到 180dpi 的中密度屏幕
  - hdpi: 用于像素密度为 190 到 250dpi 的高密度屏幕
  - nodpi: 用于无论主机屏幕密度如何都不得缩放的资源
- 宽高比：屏幕的宽高比是其高度与宽度的比率。
  - long: 用于横向模式下明显宽于标准智能手机（例如 G1）的屏幕
  - notlong: 用于具有典型智能手机宽高比的屏幕

这些限定符各自独立，可以独立使用，也可以相互组合使用，如清单 4-24 所示。

请注意，这些限定符也可以与第 3 章中描述的其他资源文件夹限定符一起使用。

## 清单 4-24：基于屏幕的资源目录限定符示例

```
res/layout-small-long // Layouts for small, long screens.
res/layout-large/ // Layouts for large screens.
res/drawable-hdpi/ // Drawables for high density screens.
```

## 指定支持的屏幕尺寸

对于某些应用，可能无法优化 UI 以支持所有可能的屏幕尺寸。您可以使用 `<supports-screens>` 清单元素来指定应用可以运行在哪些屏幕上，如清单 4-25 所示。

```xml
<supports-screens
    android:smallScreens="false"
    android:normalScreens="true"
    android:largeScreens="true"
    android:anyDensity="true"
/>
```

在此上下文中，小屏幕是指分辨率小于 HVGA 的任何显示屏。大屏幕明显大于智能手机（例如平板电脑），而普通屏幕涵盖大多数智能手机。

anyDensity 属性控制应用在不同像素密度的设备上显示时的缩放方式。如果您在 UI 中已考虑不同像素密度（您应该已考虑），请将此设置为 true。

false 值将强制 Android 使用兼容性缩放来尝试正确缩放应用 UI。这通常会导致 UI 中图像资源劣化并显示缩放伪影。

使用 API 级别 4 或更高级别的 SDK 构建的应用将把所有这些值默认设置为 true。

## 分辨率独立性的最佳实践

可用的多样化 Android 硬件为应用开发者提供了既令人兴奋的机会又潜在的风险。

本节总结了一些在任何屏幕平台上都能有效运行的应用最常见的技术。

最重要的是，永远不要对应用将运行的屏幕做出假设。为屏幕类别（小、普通和大尺寸，以及低、中和高密度）创建布局和资源，而不是针对特定的屏幕尺寸或分辨率。通过假设您的应用在每台设备上都需要稍微缩放，您可以确保缩放时 UI 不会受损。

> Android 开发者网站包含一些支持多种屏幕类型的出色技巧。“旧版应用策略”部分对于希望支持新屏幕尺寸和分辨率的现有应用开发者特别有用。您可以在此处找到该文档：http://developer.android.com/guide/practices/screens_support.html#Strategies

## 相对布局与密度独立像素

尽可能避免使用硬编码的像素值。这适用于布局、可绘制对象和字体大小。

特别是，您应避免使用 Absolute Layout 类，该类依赖于为每个子 View 指定基于像素的坐标。相反，请使用替代布局管理器，该管理器描述子 View 相互之间或相对于屏幕边缘的位置。对于大多数复杂 UI，相对布局可能是最佳解决方案。

在布局中，您还应避免使用像素值指定 View、可绘制对象和字体大小。相反，应在适当的地方使用 wrap_content 或 fill_parent 定义 View 的高度和宽度，并根据需要为 View 和字体大小分别使用密度独立像素 (dp) 或缩放独立像素 (sp)。

> 密度独立像素和缩放独立像素是指定屏幕尺寸的一种方式，可确保在使用不同像素密度的硬件上显示效果一致。一个密度独立像素 (dp) 等同于 160dpi 屏幕上的一个像素。指定为 2dp 宽的线条在 240dpi 显示屏上将显示为 3 像素。

## 使用可缩放图形资源

本章前面向您介绍了多种可绘制资源，其中大多数可以在 XML 中定义，并且所有资源都可以由运行时平滑缩放，无论屏幕尺寸或像素密度如何。

尽可能，请使用以下可绘制资源，而不是固定位图资源：

- NinePatches
- Shape 可绘制对象
- 渐变可绘制对象

