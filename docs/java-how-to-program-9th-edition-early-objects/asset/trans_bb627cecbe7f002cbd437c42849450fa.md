

## 14.5 在窗口中显示文本和图像

我们的下一个示例介绍了构建 GUI 应用程序的框架。该框架中的几个概念将出现在我们许多 GUI 应用程序中。这是我们第一个在应用程序自己的窗口中显示的示例。你创建的大多数可以包含 Swing GUI 组件的窗口都是类 JFrame 或其子类的实例。JFrame 是类 java.awt.Window 的间接子类，提供了窗口的基本属性和行为——顶部的标题栏、用于最小化、最大化和关闭窗口的按钮。由于应用程序的 GUI 通常特定于该应用程序，我们的大多数示例将由两个类组成——一个有助于我们演示新 GUI 概念的 JFrame 子类，以及一个 main 方法中创建并显示应用程序主窗口的应用程序类。

### 标记 GUI 组件

典型的 GUI 由许多组件组成。GUI 设计师通常会提供说明每个组件用途的文本。这种文本称为标签，并使用 JLabel（JComponent 的子类）创建。JLabel 显示只读文本、图像，或文本和图像的组合。应用程序在创建标签后很少更改其内容。

> 外观与行为观察 14.6
> JLabel 中的文本通常使用句子样式的大小写。

图 14.6–14.7 的应用程序演示了多个 JLabel 特性，并介绍了我们在大多数 GUI 示例中使用的框架。我们没有在此示例中突出显示代码，因为其中大部分都是新内容。[注：每个 GUI 组件的功能远多于我们示例中所能涵盖的内容。要了解每个 GUI 组件的完整详细信息，请访问在线文档中的其页面。对于类 JLabel，请访问 download.oracle.com/javase/6/docs/api/javax/swing/JLabel.html。]

```
1 // Fig. 14.6: LabelFrame.java.
2 // Demonstrating the JLabel class.
3 import java.awt.FlowLayout; // specifies how components are arranged
4 import javax.swing.JFrame; // provides basic window features
5 import javax.swing.JLabel; // displays text and images
6 import javax.swing.SwingConstants; // common constants used with Swing
7 import javax.swing.Icon; // interface used to manipulate images
8 import javax.swing.ImageIcon; // loads images
9
10 public class LabelFrame extends JFrame
11 {
12 private JLabel label1; // JLabel with just text
13 private JLabel label2; // JLabel constructed with text and icon
14 private JLabel label3; // JLabel with added text and icon
15
16 // LabelFrame constructor adds JLabels to JFrame
17 public LabelFrame()
18 {
```

Fig. 14.6 | 带有文本和图标的 JLabels。（第 1 部分，共 2 部分）

```
19 super( "Testing JLabel" );
20 setLayout( new FlowLayout() ); // set frame layout
21
22 // JLabel constructor with a string argument
23 label1 = new JLabel( "Label with text" );
24 label1.setToolTipText( "This is label1" );
25 add( label1 ); // add label1 to JFrame
26
27 // JLabel constructor with string, Icon and alignment arguments
28 Icon bug = new ImageIcon( getClass().getResource( "bug1.png" ) );
29 label2 = new JLabel( "Label with text and icon", bug,
30    SwingConstants.LEFT );
31 label2.setToolTipText( "This is label2" );
32 add( label2 ); // add label2 to JFrame
33
34 label3 = new JLabel(); // JLabel constructor no arguments
35 label3.setText( "Label with icon and text at bottom" );
36 label3.setIcon( bug ); // add icon to JLabel
37 label3.setHorizontalTextPosition( SwingConstants.CENTER );
38 label3.setVerticalTextPosition( SwingConstants.BOTTOM );
39 label3.setToolTipText( "This is label3" );
40 add( label3 ); // add label3 to JFrame
41 } // end LabelFrame constructor
42 } // end class LabelFrame
```

Fig. 14.6 | 带有文本和图标的 JLabels。（第 2 部分，共 2 部分）

```
1 // Fig. 14.7: LabelTest.java
2 // Testing LabelFrame.
3 import javax.swing.JFrame;
4
5 public class LabelTest
6 {
7    public static void main( String[] args )
8    {
9       LabelFrame labelFrame = new LabelFrame(); // create LabelFrame
10      labelFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
11      labelFrame.setSize( 260, 180 ); // set frame size
12      labelFrame.setVisible( true ); // display frame
13    } // end main
14 } // end class LabelTest
```

![](img/7bdfb16b216e105fe58410de9f72b932_595_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_595_1.png)

Fig. 14.7 | LabelFrame 的测试类。

类 LabelFrame（图 14.6）是 JFrame 的子类。我们将使用类 LabelFrame 的实例来显示包含三个 JLabel 的窗口。第 3–8 行导入类 LabelFrame 中使用的类。该类扩展 JFrame 以继承窗口的功能。第 12–14 行声明在 LabelFrame 构造函数（第 17–41 行）中实例化的三个 JLabel 实例变量。通常，JFrame 子类的构造函数构建在应用程序执行时在窗口中显示的 GUI。第 19 行使用参数“Testing JLabel”调用超类 JFrame 的构造函数。JFrame 的构造函数将此字符串用作窗口标题栏中的文本。

### 指定布局

构建 GUI 时，必须将每个 GUI 组件附加到容器（例如使用 JFrame 创建的窗口）。此外，通常还必须决定每个 GUI 组件的位置——即指定布局。Java 提供了多个布局管理器，可帮助你定位组件，你将在本章末尾和第 25 章中了解这些内容。许多 IDE 提供 GUI 设计工具，你可以使用鼠标以可视化方式指定组件的确切大小和位置；然后 IDE 会为你生成 GUI 代码。此类 IDE 可以大大简化 GUI 创建。

为确保我们的 GUI 可与任何 IDE 一起使用，我们没有使用 IDE 来创建 GUI 代码。我们使用 Java 的布局管理器来调整组件的大小和位置。使用 FlowLayout 布局管理器时，组件按添加顺序从左到右放置在容器上。当当前行无法再容纳更多组件时，它们将继续在下一行从左到右显示。如果调整容器大小，FlowLayout 会重新流式布局组件，可能会根据新的容器宽度减少或增加行数。每个容器都有一个默认布局，我们将 LabelFrame 的布局更改为 FlowLayout（第 20 行）。方法 setLayout 间接从类 Container 继承到类 LabelFrame。该方法的参数必须是实现 LayoutManager 接口的类的对象（例如，FlowLayout）。第 20 行创建一个新的 FlowLayout 对象，并将其引用作为参数传递给 setLayout。

### 创建和附加 JLabel1

现在我们已指定窗口的布局，可以开始在窗口中创建和附加 GUI 组件。第 23 行创建一个 JLabel 对象，并将“Label1 with text”传递给构造函数。JLabel 将此文本作为应用程序 GUI 的一部分显示在屏幕上。第 24 行使用方法 setToolTipText（JLabel 从 JComponent 继承）来指定当用户将鼠标光标定位在 GUI 中的 JLabel 上方时显示的工具提示。你可以在图 14.7 的第二个屏幕截图中看到一个工具提示示例。执行此应用程序时，尝试将鼠标移到每个 JLabel 上方以查看其工具提示。第 25 行通过将 Label1 传递给 add 方法（间接从类 Container 继承）将 Label1 附加到 LabelFrame。

> 常见编程错误 14.1
> 如果未显式将 GUI 组件添加到容器，则当容器出现在屏幕上时，GUI 组件将不会显示。

> 外观与行为观察 14.7
> 使用工具提示为 GUI 组件添加描述性文本。此文本帮助用户确定 GUI 组件在用户界面中的用途。

### Icon 接口和类 ImageIcon

图标是增强应用程序外观与行为的流行方式，也常用于指示功能。例如，相同的图标用于在 DVD 播放器和 MP3 播放器等设备上播放当今大多数媒体。多个 Swing 组件可以显示图像。图标通常使用 Icon 参数指定给构造函数或组件的 setIcon 方法。Icon 是实现 Icon 接口（包 javax.swing）的任何类的对象。类 ImageIcon 支持多种图像格式，包括图形交换格式（GIF）、可移植网络图形（PNG）和联合照片专家组（JPEG）。第 28 行声明一个 ImageIcon 对象。文件 bug1.png 包含要加载并存储在 ImageIcon 对象中的图像。此图像包含在此示例的目录中。ImageIcon 对象被赋给 Icon 引用 bug。

### 加载图像资源

在第 28 行中，表达式 getClass().getResource("bug1.png") 调用方法 getClass（间接从类 Object 继承）以获取表示 LabelFrame 类声明的 Class 对象的引用。然后使用该引用调用 Class 方法 getResource，该方法将图像位置作为 URL 返回。ImageIcon 构造函数使用 URL 定位图像，然后将其加载到内存中。正如我们在第 11 章中讨论的，JVM 使用类加载器将类声明加载到内存中。类加载器知道它加载的每个类在磁盘上的位置。方法 getResource 使用 Class 对象的类加载器来确定资源（例如图像文件）的位置。在此示例中，图像文件存储在与 LabelFrame.class 文件相同的位置。此处描述的技术使应用程序能够从相对于类文件位置的位置加载图像文件。

### 创建和附加 JLabel2

第 29–30 行使用另一个 JLabel 构造函数来创建显示文本 "Label with text and icon" 和在第 28 行创建的 Icon bug 的 JLabel。最后一个构造函数参数指示标签的内容左对齐（即，图标和文本位于屏幕上标签区域的左侧）。接口 SwingConstants（包 javax.swing）声明了一组常用整数常量（例如 SwingConstants.LEFT），这些常量用于许多 Swing 组件。默认情况下，当标签同时包含文本和图像时，文本出现在图像的右侧。JLabel 的水平和垂直对齐方式可以分别使用方法 setHorizontalAlignment 和 setVerticalAlignment 设置。第 31 行指定 label2 的工具提示文本，第 32 行将 label2 添加到 JFrame。

### 创建和附加 JLabel3

类 JLabel 提供方法，可在实例化后更改标签的外观。第 34 行使用无参数构造函数创建一个空的 JLabel。第 35 行使用 JLabel 方法 setText 设置标签上显示的文本。方法 getText 可用于检索标签上当前显示的文本。第 36 行使用 JLabel 方法 setIcon 指定要在标签上显示的 Icon。方法 getIcon 可用于检索标签上当前显示的 Icon。第 37–38 行使用 JLabel 方法 setHorizontalTextPosition 和 setVerticalTextPosition 指定标签中的文本位置。在此示例中，文本将水平居中，并出现在标签底部。因此，Icon

