

## 布局容器

拥有子节点的节点通常是布局容器，用于在场景中排列其子节点。在本章中，你将使用两个布局容器（VBox 和 GridPane），并在第 12–22 章中学习更多布局容器。布局容器中排列的节点是控件的组合，在更复杂的 GUI 中，可能还包含其他布局容器。

## 事件处理程序和控制器类

当用户与控件交互时，例如单击 Button 或在 TextField 中输入文本，控件会生成一个事件。程序可以响应这些事件——即事件处理——以指定每次用户交互时应发生什么。事件处理程序是响应用户交互的方法。FXML GUI 的事件处理程序定义在所谓的控制器类中（如第 12.5.5 节所示）。

## 12.4 欢迎应用—显示文本和图像

在本节中，无需编写任何代码，你将构建一个在 Label 中显示文本并在 ImageView 中显示图像的 GUI（图 12.2）。你将使用可视化编程技术，将 JavaFX 组件拖放到 Scene Builder 的内容窗格（设计区域）中。接下来，你将使用 Scene Builder 的检查器来配置选项，例如 Label 的文本和字体大小，以及 ImageView 的图像。最后，你将使用 Scene Builder 的“在窗口中显示预览”选项查看完成的 GUI。在第 12.5 节“提示计算器应用”中，我们将讨论加载和显示 FXML GUI 所需的 Java 代码。然后，在练习 12.3 中，你将编写显示本节中构建的欢迎 GUI 的 Java 应用程序。

![](img/4280821619cd5e3c795c4b5e26f298e0_544_0.png)

图 12.2 | Microsoft Windows 10 预览窗口中的最终欢迎 GUI。

### 12.4.1 打开 Scene Builder 并创建文件 Welcome.fxml

打开 Scene Builder，以便你可以创建定义 GUI 的 FXML 文件。窗口最初显示如图 12.3 所示。窗口顶部的“Untitled”表示 Scene Builder 已创建一个你尚未保存的新 FXML 文件。1 选择 File > Save 以显示“另存为”对话框，然后选择存储文件的位置，将文件命名为 Welcome.fxml，并单击 Save 按钮。

- 1. 我们在 Microsoft Windows 10 上显示 Scene Builder 的屏幕截图，但 Scene Builder 在 Windows、macOS 和 Linux 上几乎相同。关键区别在于 macOS 的菜单栏位于屏幕顶部，而 Windows 和 Linux 上的菜单栏是窗口的一部分。

库包含 JavaFX 控件。可拖放到画布上的控件和其他项目

你使用内容面板来设计 GUI

你使用检查器窗口来配置内容面板中当前选定的项目

![](img/4280821619cd5e3c795c4b5e26f298e0_545_0.png)

文档窗口的层次结构部分显示 GUI 的结构，并允许你选择和重新组织控件

图 12.3 | 首次打开 JavaFX Scene Builder 时。

### 12.4.2 将图像添加到包含 Welcome.fxml 的文件夹中

你将用于此应用的图像（bug.png）位于本章示例文件夹的 images 子文件夹中。为了方便你在准备将图像添加到应用时找到它，请在文件系统中找到 images 文件夹，然后将 bug.png 复制到保存 Welcome.fxml 的文件夹中。

### 12.4.3 创建 VBox 布局容器

对于此应用，你将把 Label 和 ImageView 放入 VBox 布局容器（包 javafx.scene.layout）中，它将是场景图的根节点。布局容器可帮助你排列和调整 GUI 组件的大小。VBox 会将其节点从上到下垂直排列。我们在第 12.5 节讨论 GridPane 布局容器，并在第 13 章中讨论其他几个布局容器。要将 VBox 添加到 Scene Builder 的内容面板以便开始设计 GUI，请双击库窗口容器部分中的 VBox。（你也可以从容器部分将 VBox 拖放到 Scene Builder 的内容面板上。）

### 12.4.4 配置 VBox 布局容器

你现在将指定 VBox 的对齐方式、初始大小和填充。

### 指定 VBox 的对齐方式

VBox 的对齐方式决定 VBox 子节点的布局位置。在此应用中，我们希望每个子节点（Label 和 ImageView）在场景中水平居中，并且希望两个子节点都垂直居中，以便 Label 上方和 ImageView 下方有相等的空间。要实现此目的：

- 1. 通过单击在 Scene Builder 的内容面板中选择 VBox。Scene Builder 在 Scene Builder 检查器的属性部分显示许多 VBox 属性。
- 2. 单击 Alignment 属性的下拉列表，注意可用的各种对齐值。单击 CENTER 以设置 Alignment。

你为 JavaFX 对象指定的每个属性值都用于在 JavaFX 运行时创建对象时设置该对象的一个实例变量。

### 指定 VBox 的首选大小

场景图根节点的首选大小（宽度和高度）由场景用于在应用开始执行时确定其窗口大小。要设置首选大小：

- 1. 选择 VBox。
- 2. 单击 Layout 旁边的右箭头（▶）展开检查器的 Layout 部分。该部分将展开，右箭头变为下箭头。再次单击箭头将折叠该部分。
- 3. 单击 Pref Width 属性的文本字段，键入 450 并按 Enter 以更改首选宽度。
- 4. 单击 Pref Height 属性的文本字段，键入 300 并按 Enter 以更改首选高度。

### 12.4.5 添加和配置 Label

接下来，你将创建显示 "Welcome to JavaFX!" 的 Label。

### 将 Label 添加到 VBox

单击 Controls 旁边的右箭头（▶）展开 Scene Builder 库窗口的 Controls 部分，然后将 Controls 部分中的 Label 拖放到 Scene Builder 内容面板中的 VBox 上。（你也可以双击容器部分中的 Label 来添加 Label。）Scene Builder 根据 VBox 的 Alignment 属性，自动将 Label 对象在 VBox 中水平和垂直居中。

### 更改 Label 的文本

你可以通过双击 Label 并键入新文本来设置其文本，也可以选择 Label 并在检查器的属性部分设置其 Text 属性。将 Label 的文本设置为 "Welcome to JavaFX!"。

### 更改 Label 的字体

对于此应用，我们将 Label 设置为使用大号粗体字体显示。为此，请选择 Label，然后在检查器的属性部分，单击 Font 属性右侧的值。在出现的窗口中，将 Style 属性设置为 Bold，将 Size 属性设置为 30。设计现在应如图 12.4 所示。

![](img/4280821619cd5e3c795c4b5e26f298e0_547_0.png)

图 12.4 | 添加和配置 Label 后的欢迎 GUI 设计。

### 12.4.6 添加和配置 ImageView

最后，你将添加显示 bug.png 的 ImageView。

### 将 ImageView 添加到 VBox

将 ImageView 从库窗口的 Controls 部分拖放到 Label 正下方，如图 12.5 所示。你也可以双击库窗口中的 ImageView，在这种情况下 Scene Builder 会自动将新的 ImageView 对象放置在 Label 下方。你可以通过在 VBox 或文档窗口的层次结构（图 12.3）中拖动控件来记录 VBox 的控件。Scene Builder 自动将 ImageView 在 VBox 中水平居中。还要注意，Label 和 ImageView 垂直居中，使得 Label 上方和 ImageView 下方有相同的空间。

### 设置 ImageView 的图像

接下来，你将设置要显示的图像：

- 1. 选择 ImageView，然后在检查器的属性部分单击 Image 属性右侧的省略号（...）按钮。默认情况下，Scene Builder 会打开一个对话框，显示保存 FXML 文件的文件夹。这就是你在第 12.4.2 节中放置图像文件 bug.png 的位置。
- 2. 选择图像文件，然后单击 Open。Scene Builder 会显示图像，并调整 ImageView 的大小以匹配图像的宽高比，即图像宽度与高度的比率。

