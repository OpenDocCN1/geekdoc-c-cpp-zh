
)
允许编译器处理浮点值，而不仅仅是整数。Simpletron 模拟器也必须修改为处理浮点值。

### 21.34（一个简单的解释器）

解释器是一种程序，它读取高级语言程序语句，确定语句要执行的操作并立即执行该操作。高级语言程序不会首先转换为机器语言。解释器的执行速度比编译器慢，因为被解释程序中遇到的每条语句在执行时都必须首先被解码。如果语句包含在循环中，则每次在循环中遇到它们时都会重新解码。BASIC 编程语言的早期版本是作为解释器实现的。

为练习 21.30 中讨论的 Simple 语言编写一个解释器。该程序应使用练习 21.12 中开发的中缀转后缀转换器和练习 21.13 中开发的后缀求值器，来对哨兵语句中的表达式求值。本程序应遵循练习 21.30 中对 Simple 语言施加的相同限制。使用练习 21.30 中编写的 Simple 程序测试解释器。将这些程序在解释器中运行的结果与在练习 7.37 中构建的 Simpletron 模拟器中编译并运行 Simple 程序的结果进行比较。

本页故意留空。

## 22 JavaFX 图形与多媒体

## 目标

在本章中，你将：

- 使用 JavaFX 图形和多媒体功能，让你的应用程序借助图形、动画、音频和视频“活”起来。
- 使用外部层叠样式表来自定义节点的外观，同时保持其功能。
- 自定义字体系列、大小和样式等字体属性。
- 显示 Line、Rectangle、Circle、Ellipse、Arc、Path、Polyline 和 Polygon 类型的二维形状节点。
- 使用纯色、图像和渐变自定义形状的描边和填充。
- 使用变换来重新定位和重新定向节点。
- 使用 Media、MediaPlayer 和 MediaView 显示和控制视频播放。
- 使用 Transition 和 Timeline 动画为节点属性制作动画。
- 使用 AnimationTimer 创建逐帧动画。
- 在 Canvas 节点上绘制图形。
- 显示 3D 形状。

![](img/4280821619cd5e3c795c4b5e26f298e0_952_0.png)

| 22.1 简介 | 22.5 变换 |
| :--- | :--- |
| 22.2 使用层叠样式表 (CSS) 控制字体 | 22.6 使用 Media、MediaPlayer 和 MediaViewer 播放视频 |
| 22.2.1 样式化 GUI 的 CSS 样式 | 22.6.1 VideoPlayer GUI |
| 22.2.2 定义 GUI 的 FXML—XML 标记简介 | 22.6.2 VideoPlayerController 类 |
| 22.2.3 从 FXML 引用 CSS 文件 | 22.7 Transition 动画 |
| 22.2.4 指定 VBox 的样式类 | 22.7.1 TransitionAnimations.fxml |
| 22.2.5 以编程方式加载 CSS | 22.7.2 TransitionAnimationsController 类 |
| 22.3 显示二维形状 | 22.8 Timeline 动画 |
| 22.3.1 使用 FXML 定义二维形状 | 22.9 使用 AnimationTimer 进行逐帧动画 |
| 22.3.2 样式化二维形状的 CSS | 22.10 在 Canvas 上绘图 |
| 22.4 折线、多边形和路径 | 22.11 三维形状 |
| 22.4.1 GUI 和 CSS | 22.12 总结 |
| 22.4.2 PolyShapesController 类 | |
| 小结 | 自测练习 | 自测练习答案 | 练习 |

### 22.1 简介

在本章中，我们继续讨论第 12 章和第 13 章的 JavaFX。在此，我们介绍各种 JavaFX 图形和多媒体功能。你将：

- 使用外部层叠样式表 (CSS) 来自定义 JavaFX 节点的外观。
- 自定义用于显示文本的字体和字体属性。
- 显示二维形状，包括线条、矩形、圆形、椭圆形、弧形、折线、多边形和自定义路径。
- 对节点应用变换，例如围绕特定点旋转节点、缩放、平移（移动）等。
- 显示视频并控制其播放（例如，播放、暂停、停止和跳转到特定时间）。
- 使用 Transition 和 Timeline 动画为 JavaFX 节点制作动画，这些动画会随时间更改节点属性值。如你所见，内置的 Transition 动画会更改特定的 JavaFX 节点属性（例如节点的描边和填充颜色），但 Timeline 动画可用于更改任何可修改的节点属性。
- 使用 AnimationTimer 创建逐帧动画。
- 在 Canvas 节点上绘制二维图形。
- 显示三维形状，包括盒子、圆柱体和球体。

在本章中，我们不会展示每个示例的 Application 子类，因为它执行的任务与我们在第 12 章和第 13 章中演示的相同。此外，一些示例没有控制器类，因为它们只是显示 JavaFX 控件或图形来演示 CSS 功能。

### 项目练习

在本章末尾，我们提供了数十个你会觉得具有挑战性并且希望有趣的项目练习。这些练习将巩固你所学的技术，并鼓励你在 Oracle 的在线 JavaFX 文档中探索更多 JavaFX 图形和多媒体功能。Block Breaker、SpotOn、Horse Race、Cannon 及其他练习将让你掌握游戏编程基础。

### 22.2 使用层叠样式表 (CSS) 控制字体

在第 12–13 章中，你使用 Scene Builder 构建了 JavaFX GUI。你通过在 Scene Builder 中选择对象，然后在 Properties 检查器中设置其属性值来指定特定 JavaFX 对象的外观。使用这种方法，如果要更改 GUI 的外观，必须编辑每个对象。如果你有一个大型 GUI，想要对多个对象进行相同的更改，这可能既耗时又容易出错。

在本章中，我们使用一种称为层叠样式表 (CSS) 的技术来格式化 JavaFX 对象，该技术通常用于样式化网页中的元素。CSS 允许你将 *presentation*（例如，字体、间距、大小、颜色、定位）与 GUI 的 *structure* 和 *content*（布局容器、形状、文本、GUI 组件等）分开指定。如果 JavaFX GUI 的 presentation 完全由 CSS 规则决定，你可以简单地替换一个新样式表来更改 GUI 的外观。

在本节中，你将使用 CSS 来指定多个 Label 的字体属性，以及包含这些 Label 的 VBox 布局的间距和填充属性。你将指定字体属性、间距和填充的 CSS 规则放在以 .css 文件扩展名结尾的单独文件中，然后从 FXML 引用该文件。如你所见，

- 在从 FXML 引用 CSS 文件之前，Scene Builder 显示没有样式的 GUI；以及
- 在从 FXML 引用 CSS 文件之后，Scene Builder 将 CSS 规则应用于相应对象来呈现 GUI。

如需查看完整参考，该参考显示

- 所有 JavaFX CSS 属性，
- 可以应用这些属性的 JavaFX 节点类型，以及
- 每个属性的允许值

访问：

```
https://docs.oracle.com/javase/8/javafx/api/javafx/scene/doc-files/cssref.html
```

### 22.2.1 样式化 GUI 的 CSS

图 22.1 展示了此应用程序的 CSS 规则，用于指定 VBox 和每个 Label 的样式。此文件位于示例其余文件所在的同一文件夹中。

### .vbox CSS 规则—样式类选择器

第 4–7 行定义了将应用于此应用程序 VBox 对象的 .vbox CSS 规则（图 22.2 的第 8–18 行）。每条 CSS 规则都以 CSS 选择器开头，该选择器指定将根据规则进行样式设置的 JavaFX 对象。在 .vbox CSS 规则中，.vbox 是一个样式

```
/* Fig. 22.1: FontsCSS.css */
/* CSS rules that style the VBox and Labels */

.vbox {
   -fx-spacing: 10;
   -fx-padding: 10;
}

#label1 {
   -fx-font: bold 14pt Arial;
}

#label2 {
   -fx-font: 16pt "Times New Roman";
}

#label3 {
   -fx-font: bold italic 16pt "Courier New";
}

#label4 {
   -fx-font-size: 14pt;
   -fx-underline: true;
}

#label5 {
   -fx-font-size: 14pt;
}

#label5 .text {
   -fx-strikethrough: true;
}
```

**图 22.1 | CSS 规则样式化 VBox 和 Label。**

类选择器。此规则中的 CSS 属性应用于任何具有值为 “vbox” 的 styleClass 属性的 JavaFX 对象。在 CSS 中，样式类选择器以点号 (.) 开头，后跟其类名（不要与 Java 类混淆）。按照惯例，选择器名称通常全部采用小写字母，多词名称用短划线 (–) 将每个词与下一个词分开。

每条 CSS 规则的主体由一组必需的大括号 ({}) 分隔，其中包含应用于与 CSS 选择器匹配的对象的 CSS 属性。每个 JavaFX CSS 属性名称以 -fx- 开头，后跟相应 JavaFX 对象属性的全小写名称。因此，图 22.1 第 5 行中的 -fx-spacing 定义了 JavaFX 对象 spacing 属性的值，第 6 行中的 -fx-padding 定义了 JavaFX 对象 padding 属性的值。每个属性的值在必需的冒号 (:) 右侧指定。在此示例中，我们将 -fx-spacing 设置为 10，以放置 10 像素的垂直

1. 根据 https://docs.oracle.com/javafx/8/javafx/api/javafx/scene/doc-files/cssref.html 的 JavaFX CSS 参考指南，JavaFX CSS 属性名称的设计目的是在可能还包含 HTML CSS 的样式表中进行处理。出于此原因，JavaFX 的 CSS 属性名称带有 “-fx-” 前缀，以确保它们与 HTML CSS 对应物具有不同的名称。
