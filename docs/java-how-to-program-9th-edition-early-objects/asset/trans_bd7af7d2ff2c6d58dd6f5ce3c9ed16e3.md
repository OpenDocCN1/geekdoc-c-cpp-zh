

## 创建新项目

首先打开一个新的 NetBeans 项目。选择 File > New Project... 在 New Project 对话框中，从 Categories 列表中选择 Java，从 Projects 列表中选择 Java Application，然后单击 Next >。将项目名称指定为 ColorChooser，并取消选中 Create Main Class 复选框。您也可以在 Project Location 字段中指定项目的位置。单击 Finish 创建项目。

## 向项目中添加 JFrame 的新子类

在 IDE 的 Projects 选项卡中（位于 File 菜单和工具栏下方，如图 1.2 所示），展开 Source Packages 节点。右键单击出现的 <default package> 节点，选择 New > JFrame Form。在 New JFrame Form 对话框中，将类名指定为 ColorChooser，然后单击 Finish。这个 JFrame 的子类将显示应用程序的 GUI 组件。NetBeans 窗口现在应类似于图 1.3，其中 ColorChooser 类显示在 Design 视图中。ColorChooser.java 窗口顶部的 Source 和 Design 按钮允许您在编辑源代码和设计 GUI 之间切换。

![](img/7bdfb16b216e105fe58410de9f72b932_1470_0.png)

图 1.2 向 ColorChooser 项目添加新的 JFrame Form。

Design 视图仅显示 ColorChooser 的客户区（即将出现在窗口边框内的区域）。要可视化构建 GUI，您可以将 GUI 组件从 Palette 窗口拖动到客户区。您可以通过选择组件，然后修改 Properties 窗口中出现的属性值来配置每个组件的属性（图 1.3）。当您选择一个组件时，Properties 窗口显示三个按钮——Properties、Bindings、Events、Code（见图 1.4）——这些按钮使您能够配置组件的各个方面。

Projects 选项卡、在 Design 视图中显示的 ColorChooser.java、客户区、Palette 窗口

![](img/7bdfb16b216e105fe58410de9f72b932_1471_0.png)

Properties 窗口

图 1.3 | 在 NetBeans Design 视图中显示的 ColorChooser 类。

![](img/7bdfb16b216e105fe58410de9f72b932_1471_1.png)

图 1.4 | 具有可用于配置组件各个方面的按钮的 Properties 窗口。

## 构建 GUI

将三个滑块（JSlider 类的对象）从 Palette 拖动到 JFrame（您可能需要滚动 Palette）。当您将组件拖动到客户区边缘附近或其他组件附近时，NetBeans 会显示引导线（图 1.5），指示您正在拖动的组件、客户区边缘和其他组件之间的推荐距离和对齐方式。在按照步骤构建 GUI 时，使用引导线将组件排列为三行三列，如图 1.6 所示。接下来，将默认名为 JSlider1 的三个组件重命名为 redJSlider1、greenJSlider1 和 blueJSlider1。为此，选择第一个 JSlider1，然后单击 Properties 窗口中的 Code 按钮，将 Variable Name 属性更改为 redJSlider。重复此过程重命名其他两个 JSlider。然后，单击 Properties 窗口中的 Properties 按钮，选择每个 JSlider，并将其 maximum 属性更改为 255，以便其生成 0–255 范围内的值，并将其 value 属性更改为 0，以便 JSlider 的拇指最初位于 JSlider 的左侧。

![](img/7bdfb16b216e105fe58410de9f72b932_1472_0.png)

图 1.5 | 定位第一个 JTextField。

![](img/7bdfb16b216e105fe58410de9f72b932_1472_1.png)

图 1.6 | JLabels、JSliders 和 JTextFields 的布局。

将三个标签（JLabel 类的对象）从 Palette 拖动到 JFrame，为每个 JSlider 标记其代表的颜色。分别将 JLabels 命名为 redJLabel、greenJLabel 和 blueJLabel。每个 JLabel 应放置在相应 JSlider 的左侧（图 1.6）。通过双击 JLabel 并键入新文本，或选择 JLabel 并在 Properties 窗口中更改 text 属性，来更改每个 JLabel 的 text 属性。

在每个 JSlider 旁边添加一个文本字段（JTextField 类的对象）以显示滑块的值。分别将 JTextFields 命名为 redTextField、greenTextField 和 blueTextField。使用与处理 JLabels 相同的技术，将每个 JTextField 的 text 属性更改为 0。将每个 JTextField 的 columns 属性更改为 4。为了整齐对齐每个标签、滑块和文本字段，您可以通过鼠标拖动选中所有三个组件，并使用 Design 窗口顶部的对齐按钮。

接下来，在此组件组的右侧添加一个名为 colorPanel 的 Panel。使用图 1.7 中所示的引导线放置 JPanel。将此 JPanel 的背景颜色更改为黑色（最初选定的颜色，RGB 颜色）。最后，将客户区的右下边框向 Design 区域的左上方拖动，直到看到显示推荐客户区尺寸（基于客户区中的组件）的吸附线，如图 1.8 所示。

![](img/7bdfb16b216e105fe58410de9f72b932_1473_0.png)

图 1.7 | 定位 JPanel。

![](img/7bdfb16b216e105fe58410de9f72b932_1473_1.png)

图 1.8 | 设置客户区的高度。

## 编辑源代码和添加事件处理程序

IDE 自动生成了 GUI 代码，包括用于初始化组件和使用 GroupLayout 布局管理器对齐它们的方法。我们必须将所需功能添加到组件的事件处理程序中。要为组件添加事件处理程序，请右键单击它，并将鼠标悬停在弹出菜单的 Events 选项上。然后，您可以选择要处理的事件类别以及该类别中的特定事件。例如，要为此示例添加 JSlider 事件处理程序，请右键单击每个 JSlider，然后选择 Events > Change > stateChanged。执行此操作后，NetBeans 会向 JSliders 添加一个 ChangeListener，并从 Design 视图切换到 Source 视图，您可以在其中将代码放入事件处理程序。使用 Design 按钮返回 Design 视图，并重复上述步骤为其他两个 JSlider 添加事件处理程序。要完成事件处理程序，首先在类的构造函数之后按照图 1.9 添加方法。在每个 JSlider 事件处理程序中，将相应的 JTextField 设置为 JSlider 的新值，然后调用 changeColor 方法。图 1.10 显示了在 NetBeans 中生成的已完成的 ColorChooser 类。我们没有重新设置代码样式以匹配您在本书中看到的编码约定。您现在可以运行程序来查看其运行情况。拖动每个滑块，观察 colorPanel 的背景颜色变化。

方法 initComponents（第 39–162 行）完全由 NetBeans 根据您与 GUI 设计器的交互生成。此方法包含创建和格式化 GUI 的代码。第 41–93 行构建和初始化 GUI 组件。第 95–161 行使用 GroupLayout 指定这些组件的布局。第 108–136 行指定水平组，第 137–159 行指定垂直组。请注意代码有多么复杂。越来越多的软件开发是使用生成此类复杂代码的工具完成的，为您节省了亲自完成的时间和精力。

我们在第 25–30 行手动添加了 changeColor 方法。当用户移动其中一个 JSlider 上的拇指时，JSlider 的事件处理程序会将其对应的 JTextField 中的文本设置为 JSlider 的新值（第 166、172 和 178 行），然后调用 changeColor 方法（第 167、173 和 179 行）来更新 colorJPanel 的背景颜色。changeColor 方法获取每个 JSlider 的当前值（第 28–29 行），并将这些值作为 Color 构造函数的参数来创建一个新的 Color。

```
// changes the colorJPanel's background color based on the current
// values of the JSliders
public void changeColor()
{
   colorJPanel.setBackground( new java.awt.Color(
      redJSlider.getValue(), greenJSlider.getValue(),
      blueJSlider.getValue() ) );
} // end method changeColor
```

图 1.9 | 根据三个 JSliders 的值更改 colorJPanel 背景颜色的方法。

```
/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
/*
 * ColorChooser.java
 *
 * Created on Feb 8, 2011, 9:20:27 AM
 */
/**
 *
 * @author Paul Deitel
 */
public class ColorChooser extends javax.swing.JFrame {

   /** Creates new form ColorChooser */
   public ColorChooser() {
      initComponents();
   }

   // changes the colorJPanel's background color based on the current
   // values of the JSliders
   public void changeColor() {
   {
```

图 1.10 | 使用 GroupLayout 进行 GUI 布局的 ColorChooser 类。（第 1 部分，共 6 部分。）

