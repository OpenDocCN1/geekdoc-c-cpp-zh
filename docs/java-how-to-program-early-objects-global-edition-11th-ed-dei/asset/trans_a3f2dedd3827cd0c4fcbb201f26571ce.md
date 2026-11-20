

表示 Slider 的值。DoubleProperty 是一个 ObservableValue<Number>，当值发生变化时可以通知监听器。每个实现接口 ObservableValue 的类都提供方法 addListener（在第 63 行调用）来注册实现接口 ChangeListener 的事件处理程序。对于 Slider 的值，addListener 的参数是一个实现 ChangeListener<Number> 的对象，因为 Slider 的值是一个数值。

如果事件处理程序不会被重复使用，你通常将其定义为匿名内部类的一个实例——一个没有名称且通常出现在方法内部的类。addListener 方法的参数在第 64–72 行指定为一条语句，该语句

- 声明事件监听器的类，
- 创建该类的一个对象，以及
- 将其注册为 tipPercentageSlider 值更改的监听器。

由于匿名内部类没有名称，你必须在声明类的位置创建该类的一个对象（因此第 64 行有关键字 new）。然后将该对象的引用传递给 addListener。在关键字 new 之后，语法

```
ChangeListener<Number>()
```

在第 64 行开始声明一个实现接口 ChangeListener<Number> 的匿名内部类。这类似于以如下内容开始类声明：

```
public class MyHandler implements ChangeListener<Number>
```

第 64 行的左大括号和第 72 行的右大括号界定了匿名内部类的主体。第 65–71 行声明了接口的 changed 方法，该方法接收一个引用，指向发生变化的 ObservableValue，一个包含事件发生前 Slider 旧值的 Number，以及一个包含 Slider 新值的 Number。当用户移动 Slider 的滑块时，第 68–69 行存储新的小费百分比，第 70 行更新 tipPercentageLabel。（第 66 行的符号 ? extends Number 表示 ObservableValue 的类型参数是 Number 或 Number 的子类。我们将在第 20.7 节中更详细地解释此符号。）

### 匿名内部类注释

匿名内部类可以访问其顶级类的实例变量、静态变量和方法——在此示例中，匿名内部类使用实例变量 tipPercentage 和 tipPercentageLabel，以及静态变量 percent。但是，匿名内部类对其声明所在方法的局部变量的访问受到限制——它只能访问封闭方法主体中声明的 final 或 effectively final（Java SE 8）局部变量。

![](img/4280821619cd5e3c795c4b5e26f298e0_566_0.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_566_1.png)

### Java SE 8：使用 Lambda 实现 ChangeListener

回顾第 10.10 节，在 Java SE 8 中，包含一个方法的接口（例如图 12.23 中的 ChangeListener）是函数式接口。我们将在第 17 章展示如何使用 Lambda 实现此类接口。

## 12.6 其他 JavaFX 章节中涵盖的功能

JavaFX 是一种强大的 GUI、图形和多媒体技术。在第 13 章和第 22 章中，你将：

- 了解其他 JavaFX 布局和控件。
- 处理其他事件类型（例如 MouseEvents）。
- 将变换（例如移动、旋转、缩放和倾斜）和效果（例如阴影、模糊、反射和光照）应用到场景图的节点上。
- 使用 CSS 指定控件的外观和感觉。
- 使用 JavaFX 属性和数据绑定，以便在相应数据更改时自动更新控件。
- 使用 JavaFX 图形功能。
- 执行 JavaFX 动画。
- 使用 JavaFX 多媒体功能播放音频和视频。

此外，我们的 JavaFX 资源中心 http://www.deitel.com/JavaFX 包含指向在线资源的链接，你可以在其中了解更多有关 JavaFX 功能的信息。

## 12.7 总结

在本章中，我们介绍了 JavaFX。我们介绍了 JavaFX 舞台（应用程序窗口）的结构。你了解到舞台显示一个场景图，场景图由节点组成，而节点由布局和控件组成。

你使用 JavaFX Scene Builder 中的可视化编程技术设计了 GUI，这使你能够在不编写任何 Java 代码的情况下创建 GUI。你使用 VBox 和 GridPane 布局容器排列了 Label、ImageView、TextField、Slider 和 Button 控件。你了解到类 FXMLLoader 如何使用在 Scene Builder 中创建的 FXML 来创建 GUI。

你实现了一个控制器类，以响应用户与 Button 和 Slider 控件的交互。我们展示了某些事件处理程序可以直接在 Scene Builder 的 FXML 中指定，但针对控件属性值更改的事件处理程序必须直接在控制器的代码中实现。你还了解到 FXMLLoader 会创建并初始化应用程序控制器类的一个实例，初始化使用 @FXML 注解声明的控制器实例变量，并为 FXML 中指定的任何事件创建和注册事件处理程序。

在下一章中，你将使用其他 JavaFX 控件和布局，并使用 CSS 为 GUI 设置样式。你还将了解更多有关 JavaFX 属性的信息，以及如何使用一种称为数据绑定的技术，以使用新数据自动更新 GUI 中的元素。

## 摘要

### 第 12.2.1 节 简介

- 图形用户界面（GUI）为与应用程序交互提供了一种用户友好的机制。
- GUI（发音为“GOO-ee”）为应用程序提供了独特的“外观和感觉”。
- GUI 由 GUI 组件构建——有时称为控件或小部件。
- 为不同的应用程序提供一致且直观的用户界面组件，使用户对新应用程序有一种熟悉感，从而可以更快地学习并更高效地使用它。
- Java 未来的 GUI、图形和多媒体 API 是 JavaFX。

### 第 12.2.2 节 JavaFX Scene Builder

- Scene Builder 工具是一个独立的 JavaFX GUI 可视化布局工具，也可以与各种 IDE 一起使用。
- JavaFX Scene Builder 使你能够通过将 GUI 组件从 Scene Builder 的库拖放到设计区域，然后修改和设置 GUI 样式来创建 GUI——所有这些都无需编写任何代码。
- JavaFX Scene Builder 的实时编辑和预览功能允许你在创建和修改 GUI 时查看它，而无需编译和运行应用程序。
- 你可以使用层叠样式表（CSS）来更改 GUI 的整体外观和感觉——这一概念有时称为皮肤化。
- 在创建和修改 GUI 时，JavaFX Scene Builder 生成 FXML（FX 标记语言）——一种 XML 词汇，用于在不编写任何 Java 代码的情况下定义和排列 JavaFX GUI 控件。
- XML（可扩展标记语言）是一种广泛使用的描述事物的语言——它既可由计算机读取，也可由人类读取。
- FXML 简洁地描述 GUI、图形和多媒体元素。
- FXML 代码与在 Java 源代码中定义的程序逻辑是分开的。
- 将界面（GUI）与实现（Java 代码）分离，使调试、修改和维护 JavaFX GUI 应用程序变得更加容易。

### 第 12.2.3 节 JavaFX 应用程序窗口结构

- 显示 JavaFX 应用程序 GUI 的窗口称为舞台，是类 Stage（包 javafx.stage）的一个实例。
- 舞台包含一个场景，该场景将 GUI 定义为场景图——应用程序可视元素（例如 GUI 控件、形状、图像、视频、文本等）的树形结构。场景是类 Scene（包 javafx.scene）的一个实例。
- 场景图中的每个可视元素都是一个节点——Node 类（包 javafx.scene）的一个子类的实例，它为场景图中的所有节点定义了通用属性和行为。
- 场景图中的第一个节点称为根节点。
- 具有子节点的节点通常是布局容器，用于在场景中排列其子节点。
- 在布局容器中排列的节点是控件和可能的其他布局容器的组合。
- 当用户与控件交互时，它会生成一个事件。程序可以使用事件处理来指定每次用户交互时应发生什么。
- 事件处理程序是响应用户交互的方法。FXML GUI 的事件处理程序在控制器类中定义。

