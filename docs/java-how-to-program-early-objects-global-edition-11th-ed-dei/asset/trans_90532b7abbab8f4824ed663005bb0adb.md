

### 更改 ImageView 的大小

我们希望以原始大小显示图像。如果您重置 ImageView 的默认 Fit Width 和 Fit Height 属性值（Scene Builder 在您将 ImageView 添加到设计时设置了这些值），Scene Builder 会将 ImageView 调整为图像的精确尺寸。要重置这些属性：

- 1. 展开 Inspector 的 Layout 部分。
- 2. 将鼠标悬停在 Fit Width 属性的值上。这将显示属性值右侧的按钮。单击该按钮并选择“重置为默认值”（Reset to Default）来重置该值。此技术可用于任何属性值以重置其默认值。
- 3. 重复步骤 2 以重置 Fit Height 属性的值。

您现在已完成 GUI。Scene Builder 的内容面板现在应如图 12.6 所示。通过选择“文件 > 保存”保存 FXML 文件。

![](img/4280821619cd5e3c795c4b5e26f298e0_548_1.png)

图 12.6 | Scene Builder 内容面板中的已完成 Welcome GUI。

## 12.4.7 预览 Welcome GUI

您可以预览设计在运行应用程序的窗口中将呈现的效果。为此，请选择“预览 > 在窗口中显示预览”，这将显示图 12.7 中的窗口。

![](img/4280821619cd5e3c795c4b5e26f298e0_549_0.png)

图 12.7 | 在 Microsoft Windows 10 上预览 Welcome GUI——仅窗口边框在 Linux、macOS 和早期 Windows 版本上会有所不同。

## 12.5 小费计算器应用——事件处理简介

小费计算器应用（图 12.8(a)）计算并显示餐厅账单的小费和总额。默认情况下，该应用按 15% 的小费计算总额。您可以通过移动 Slider 的拇指来指定 0% 到 30% 之间的小费百分比——这将更新小费百分比（图 12.8(b) 和 (c)）。在本节中，您将使用多个 JavaFX 组件构建一个小费计算器应用，并学习如何响应 GUI 中的用户交互。

![](img/4280821619cd5e3c795c4b5e26f298e0_549_1.png)

图 12.8 | 输入账单金额并计算小费。（第 1 部分，共 2 部分。）

b) 输入金额 34.56 并单击 Calculate 按钮后的 GUI

![](img/4280821619cd5e3c795c4b5e26f298e0_550_0.png)

单击 Calculate 按钮以显示小费和总额

c) 用户移动 Slider 的拇指将小费百分比更改为 20%，然后单击 Calculate 按钮后的 GUI

![](img/4280821619cd5e3c795c4b5e26f298e0_550_1.png)

用户移动 Slider 的拇指后更新的小费百分比

图 12.8 | 输入账单金额并计算小费。（第 2 部分，共 2 部分）

您将先试用该应用，使用它来计算 15% 和 20% 的小费。然后我们将概述您将用于创建该应用的技术。您将使用 Scene Builder 构建该应用的 GUI。最后，我们将展示该应用的完整 Java 代码并进行详细的代码演练。

### 12.5.1 试用小费计算器应用

编译并运行本章示例中 TipCalculator 文件夹下的应用。包含 main 方法的类名为 TipCalculator。

### 输入账单总额

使用键盘输入 34.56，然后按 Calculate 按钮。Tip 和 Total 文本字段显示 15% 小费的小费金额和总账单（图 12.8(b)）。

### 选择自定义小费百分比

使用 Slider 指定自定义小费百分比。拖动 Slider 的拇指，直到百分比显示为 20%（图 12.8(c)），然后按 Calculate 按钮以显示更新后的小费和总额。拖动拇指时，Slider 左侧 Label 中的小费百分比会连续更新。默认情况下，Slider 允许您选择 0.0 到 100.0 之间的值，但在此应用中，我们将限制 Slider 仅选择 0 到 30 之间的整数。

### 12.5.2 技术概览

本节介绍您将用于构建小费计算器应用的技术。

### 类 Application

负责启动 JavaFX 应用程序的类是 Application（包 javafx.application）的子类。当调用子类的 main 方法时：

- 1. main 方法调用 Application 类的静态 launch 方法以开始执行应用程序。
- 2. launch 方法反过来导致 JavaFX 运行时创建 Application 子类的对象并调用其 start 方法。
- 3. Application 子类的 start 方法创建 GUI，将其附加到 Scene，并将其放置在 start 作为参数接收的 Stage 上。

### 使用 GridPane 排列 JavaFX 组件

请回顾，布局容器在 Scene 中排列 JavaFX 组件。GridPane（包 javafx.scene.layout）将 JavaFX 组件排列为矩形网格中的列和行。

此应用使用 GridPane（图 12.9）将视图排列为两列五行。GridPane 中的每个单元格可以为空，也可以容含一个或多个 JavaFX 组件，包括排列其他控件的布局容器。GridPane 中的每个组件可以跨越多列或多行，尽管我们在此 GUI 中未使用该功能。当您将 GridPane 拖动到 Scene Builder 的内容面板时，Scene Builder 默认创建具有两列三行的 GridPane。您可以根据需要添加和删除列和行。在介绍 GUI 构建步骤时，我们将讨论其他 GridPane 功能。要了解有关 GridPane 类的更多信息，请访问：

> https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html

![](img/4280821619cd5e3c795c4b5e26f298e0_551_0.png)

图 12.9 | 小费计算器 GUI 的 GridPane，按其行和列标记。

### 使用 Scene Builder 创建和自定义 GUI

您将通过将 Labels、TextFields、Slider 和 Button 拖动到 Scene Builder 的内容面板来创建它们，然后使用 Inspector 窗口对其进行自定义。

- TextField（包 javafx.scene.control）可以接受用户的文本输入或显示文本。您将使用一个可编辑的 TextField 来输入用户的账单金额，并使用两个不可编辑的 TextField 来显示小费和总金额。
- Slider（包 javafx.scene.control）默认表示 0.0–100.0 范围内的值，并允许用户通过移动 Slider 的拇指来选择该范围内的数字。您将自定义 Slider，以便用户只能从更有限的整数范围 0 到 30 中选择自定义小费百分比。
- Button（包 javafx.scene.control）允许用户启动一个操作——在此应用中，按 Calculate 按钮会计算并显示小费和总金额。

### 将数字格式化为区域特定的货币和百分比字符串

您将使用 NumberFormat 类（包 java.text）来创建区域特定的货币和百分比字符串——这是国际化的重要组成部分。2

### 事件处理

通常，用户与应用程序的 GUI 交互以指示应用程序应执行的任务。例如，当您撰写电子邮件时，单击电子邮件应用程序的 Send 按钮会告诉应用程序将电子邮件发送到指定的电子邮件地址。

GUI 是事件驱动的。当用户与 GUI 组件交互时，该交互（称为事件）会驱动程序执行任务。导致应用程序执行任务的一些常见用户交互包括单击按钮、在文本字段中键入、从菜单中选择项目、关闭窗口和移动鼠标。响应事件执行任务的代码称为事件处理程序，响应事件的过程称为事件处理。

在应用程序可以响应特定控件的事件之前，您必须：

- 1. 定义实现适当接口的事件处理程序——称为事件监听器接口。
- 2. 指示该类的对象应在事件发生时收到通知——称为注册事件处理程序。

在此应用中，您将响应两个事件——当用户移动 Slider 的拇指时，应用程序将更新显示当前小费百分比的 Label，当用户单击 Calculate 按钮时，应用程序将计算并显示小费和总账单金额。

您将看到，对于某些事件——例如用户单击按钮时——您可以通过使用 Scene Builder 的 Inspector 窗口中的 Code 部分将控件链接到其事件处理方法。在此情况下，事件监听器接口已为您实现，以调用您指定的方法。对于当控件的属性值...

