

![](img/931f28a06e14c31e8292242490ebd567_316_0.png)

图 11.4 应用了主题和样式的 GreenBrandActivity 布局。

为了打造更有趣、更轻松的主题（例如儿童应用或游戏），我们将 casual 字体应用到各种样式的 android:fontFamily 中：

```
`<style name="HeadingOrange">
<item name="android:fontFamily">casual</item>
</style>

<style name="PrimaryTextViewOrange">
<item name="android:fontFamily">casual</item>
</style>

<style name="SecondaryTextViewOrange">
<item name="android:fontFamily">casual</item>
</style>

<style name="EditTextOrange">
<item name="android:fontFamily">casual</item>
</style>`
```

![](img/931f28a06e14c31e8292242490ebd567_317_0.png)

图 11.5 将 casual 字体应用到 OrangeBrandActivity 布局中。

图 11.5 展示了 casual 字体为应用程序带来更随意的感觉。

## 摘要

在本章中，您了解了主题和样式的强大功能，以及它们如何让即使是外观最乏味的应用程序也成为视觉上的惊艳之作。您了解了如何将主题和样式应用于应用程序的活动和视图。您了解了样式继承、合并和包含布局，以及如何通过使用颜色并将这些颜色应用于特定属性来创建应用程序品牌。现在，您应该能够将自己的主题和样式应用到应用程序中。

## 测验问题

- 1. 判断题：Theme.AppCompat 应该用于为您的应用程序提供向后兼容的主题。
- 2. colorPrimary 用于为哪个系统属性着色？
- 3. 哪些属性用于为状态栏着色？
- 4. 判断题：<merge> 标签用于将一个布局包含在另一个布局内。
- 5. 哪个视图小部件适用于创建底部栏？

## 练习

- 1. 在 Android API 指南“样式和主题”中，阅读“样式属性”部分，以了解有关视图样式属性的更多信息：http://developer.android.com/guide/topics/ui/themes.html#Properties。

- 2. 修改 StylesAndThemes 应用程序以包含按钮；要对这些按钮进行样式设置，请按照 Android API 指南“设置按钮样式”中的说明操作：http://d.android.com/guide/topics/ui/controls/button.html#Style。

- 3. 修改 StylesAndThemes 应用程序，以在单击 TextView 时触发显示的 Dialog。使用提供的颜色相应地对 Dialog 进行样式设置。

## 参考资料和更多信息

- Android 培训：“保持兼容性”：“定义替代样式”：http://d.android.com/training/material/compatibility.html#Theme

- Android 培训：“设置操作栏样式”：http://developer.android.com/training/appbar/index.html

- Android 培训：支持不同平台版本：“使用平台样式和主题”：http://d.android.com/training/basics/supporting-devices/platforms.html#style-themes

- Android 培训：“使用 Material 主题”：“自定义颜色调色板”：http://d.android.com/training/material/theme.html#ColorPalette

- Android 培训：“使用 <include/> 重用布局”：http://d.android.com/training/improving-layouts/reusing-layouts.html

- Google 设计规范：“样式”：“颜色”：http://www.google.com/design/spec/style/color.html

- Google 设计规范：“样式”：“图像”：http://www.google.com/design/spec/style/imagery.html

- Google 设计规范：“样式”：“排版”：http://www.google.com/design/spec/style/typography.html

- Android API 指南：“按钮”：“设置按钮样式”：http://d.android.com/guide/topics/ui/controls/button.html#Style

- Android API 指南：“菜单”：http://d.android.com/guide/topics/ui/menus.html

- Android API 指南：“样式和主题”：http://d.android.com/guide/topics/ui/themes.html

- Android API 指南：“样式资源”：http://d.android.com/guide/topics/resources/style-resource.html

- 关于应用程序 R.style 类的 Android SDK 参考：http://d.android.com/reference/android/R.style.html

- 关于应用程序 android.text.style 包的 Android SDK 参考：http://d.android.com/reference/android/text/style/package-summary.html

- 关于应用程序 Resources.Theme 类的 Android SDK 参考：http://d.android.com/reference/android/content/res/Resources.Theme.html

## 拥抱 Material Design

Android 5.0 API 级别 21 引入了名为 Material Design 的概念。Material Design 是 Google 为应用程序设计和开发（而不仅限于 Android）制定标准的一次尝试。Material Design 是一项规范——一套应在不同平台上保持标准的规则。Material Design 被宣传为一种视觉语言，旨在指导设计师和开发人员使用视觉、交互和动态设计的最佳实践。使用 Material Design 概念进行开发是特定于平台的，这意味着您为 Android 应用程序编写的原生 Android Material 代码无法用于使用 HTML 和 JavaScript 编写的 Web 应用程序。在本章中，我们将介绍 Material Design 的 Android 开发方面，以及如何让您的应用程序使用提供的 Material 主题和 API。到本章结束时，您应该能够熟练实现 Android 应用程序开发中最常见的 Material Design 任务。

## 理解 Material

Material Design 标准是一项可跨平台应用的规范。尽管它是一项规范，但这并不意味着您必须遵守其所有规则——其中一些规则可能会过时或被更好的规则取代。它旨在作为指导原则，而不是规定您应如何设计应用程序的硬性标准。话虽如此，Material 规范提供了许多 Google 发现的最佳实践建议。Material Design 的开发是特定于平台的，对于 Android，有特定的 API 可帮助您在应用程序中添加和实现 Material Design。在本章中，您将学习以下 Material 开发概念：

- Material 主题（`@android:style/Theme.Material` 和 `@style/Theme.AppCompat`）
- 列表和卡片（`RecyclerView` 和 `CardView`）
- 视图阴影（`android:elevation`）
- 动画（圆形揭示和 `Activity` 过渡）

**提示**
本节提供的代码示例摘自 SampleMaterial 应用程序。该应用程序的源代码可在本书网站上下载：http://introtoandroid.blogspot.com。

## 默认 Material 主题

要开始在 Android 应用程序中使用 Material Design，您首先需要确保 Material 主题已应用于 res/values/styles/ 目录中的 styles.xml 文件。我们在第 11 章“以风格取胜”中介绍了样式和主题。当面向 Android API 级别 21 及更高版本时，项目创建期间应用于 Android 应用程序的默认样式应如下所示：

```
<style name="AppTheme" parent="@android:style/Theme.Material"/>
```

## SampleMaterial 应用程序

SampleMaterial 应用程序演示了如何将名称列表填充到新的 RecyclerView 中。RecyclerView 是 ListView 控件的推荐替代品。RecyclerView 允许您添加非常大量的项目，同时仍能高效滚动而不会降低用户界面速度。该应用程序还使用了新的 CardView，它允许您为卡片添加圆角和阴影，卡片中可能包含一个或多个视图。

RecyclerView 用于列表，CardView 用于将 View 小部件分组在一起——每张卡片代表一个名称，名称可以在各自的卡片中从列表中添加、更新和删除。当您滚动列表时，每张卡片都将使用新的圆形揭示动画动画显示在屏幕上。此外，您可以通过单击 FloatingActionButton 添加新卡片，它使用新的 Material 过渡效果，通过平滑动画将 FloatingActionButton 过渡到下一个 Activity。图 12-1 显示了 SampleMaterial 应用程序启动后的外观。

## 实现 SampleMaterial 应用程序

本节将深入解释如何实现 SampleMaterial 应用程序中各种 Material 概念。您将从执行简单配置、提供所需数据、实现相应视图和编码功能开始。让我们开始吧！

## 依赖项

对于 SampleMaterial 应用程序，您将使用支持库提供的 Material 主题。此外，您还将使用各种其他支持库，这些库

