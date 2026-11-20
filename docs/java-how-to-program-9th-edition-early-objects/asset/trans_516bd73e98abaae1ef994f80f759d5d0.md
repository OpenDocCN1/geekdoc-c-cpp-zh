

- JSlider 方法 setMajorTickSpacing() 设置 JSlider 上刻度标记的间距。带有 true 参数的方法 setPaintTicks (p. 1005) 表示应显示刻度标记。

- 当用户与 JSlider 交互时，JSliders 会生成 ChangeEvents。ChangeListener (p. 1005) 声明了可响应 ChangeEvents 的方法 stateChanged (p. 1005)。

## 第 25.3 节 Windows：附加说明

- 窗口 (p. 1005) 的事件可由 WindowListener (p. 1006) 处理，该监听器提供七个窗口事件处理方法——windowActivated、windowClosed、windowClosing、windowDeactivated、windowDeiconified、windowIconified 和 windowOpened。

## 第 25.4 节 在框架中使用菜单

菜单在 GUI 中整齐地组织命令。在 Swing GUI 中，菜单只能附加到具有方法 setJMenuBar (p. 1006) 的类的对象上。

- JMenuBar (p. 1006) 是菜单的容器。JMenuItem 出现在菜单中。JMenu (p. 1006) 包含菜单项 (p. 1007)，并可以添加到 JMenuBar 或作为子菜单添加到其他 JMenu 中。

- 单击菜单时，它会展开以显示其菜单项列表。

- 选中 JCheckBoxMenuItem (p. 1007) 时，会在菜单项左侧出现一个勾选标记。再次选中 JCheckBoxMenuItem 时，勾选标记会被移除。

- 在 ButtonGroup 中，一次只能选中一个 JRadioButtonMenuItem (p. 1007)。

- AbstractButton 方法 setMnemonic (p. 1012) 指定按钮的助记符 (p. 1007)。助记符字符通常带有下划线显示。

- 模态对话框 (p. 1012) 在对话框被关闭之前不允许访问应用程序中的任何其他窗口。类 JOptionPane 提供的对话框是模态对话框。类 JDialog (p. 1013) 可用于创建您自己的模态或非模态对话框。

## 第 25.5 节 JPopupMenu

- 上下文相关的弹出菜单 (p. 1014) 使用类 JPopupMenu (p. 1014) 创建。弹出触发事件 (p. 1014) 通常在用户按下并释放右键鼠标时发生。如果发生了弹出触发事件，MouseEvent 方法 isPopupTrigger (p. 1017) 返回 true。

- JPopupMenu 方法 show (p. 1017) 显示一个 JPopupMenu。第一个参数指定源组件 (p. 1017)，这有助于确定 JPopupMenu 将出现的位置。最后两个参数是相对于源组件左上角的坐标，JPopupMenu 将出现在该位置。

## 第 25.6 节 可插拔外观

- 类 UIManager.LookAndFeelInfo (p. 1021) 维护有关外观的信息。

- UIManager (p. 1021) 静态方法 getInstalledLookAndFeels (p. 1021) 返回一个 UIManager.LookAndFeelInfo 对象数组，用于描述可用的外观。

- UIManager 静态方法 setLookAndFeel (p. 1021) 更改外观。SwingUtilities (p. 1022) 静态方法 updateComponentTreeUI (p. 1022) 将其组件参数附加的每个组件的外观更改为新的外观。

## 第 25.7 节 JDesktopPane 和 JInternalFrame

- 当今许多应用程序使用多文档界面 (MDI; p. 1022) 来管理正在并行处理的多个打开的文档。Swing 的 JDesktopPane (p. 1022) 和 JInternalFrame (p. 1022) 类为创建多文档界面提供支持。

## 第 25.8 节 JTabbedPane

- JTabbedPane (p. 1026) 将 GUI 组件排列为图层，一次只有一个图层可见。用户通过单击其选项卡来访问每个图层。

## 第 25.9 节 布局管理器：BoxLayout 和 GridBagLayout

- BoxLayout 在容器中从左到右或从上到下排列 GUI 组件。

- 类 Box 表示一个以 BoxLayout 为默认布局管理器的容器，并提供静态方法来创建具有水平或垂直 BoxLayout 的 Box。

- GridBagLayout (p. 1031) 类似于 GridLayout，但每个组件的大小可以不同。

- GridBagConstraints 对象 (p. 1031) 指定组件在 GridBagLayout 中的放置方式。

## 自测练习

### 25.1 在下列每个语句中填空：

- a) _____ 类用于创建菜单对象。

- b) 类 JMenu 的 _____ 方法在菜单中放置分隔条。

- c) JSlider 事件由接口 _____ 的 _____ 方法处理。

- d) GridBagConstraints 实例变量 _____ 默认设置为 CENTER。

### 25.2 判断下列每项是否正确。如果错误，请说明原因。

- a) 当程序员创建 JFrame 时，必须至少创建一个菜单并将其添加到 JFrame。

- b) 变量 fill 属于 GridBagLayout 类。

- c) 在 GUI 组件上绘图是相对于组件的 (0, 0) 左上角坐标进行的。

- d) Box 的默认布局是 BoxLayout。

### 25.3 找出下列每项中的错误，并说明如何纠正这些错误。

- a) JMenuBar b;

- b) mySlider = JSlider( 1000, 222, 100, 450 );

- c) gbc.fill = GridBagConstraints.NORTHWEST; // 设置 fill

- d) 
```java
// 重写以在自定义 Swing 组件上绘制
public void paintComponent( Graphics g )
{
    g.drawString( "HELLO", 50, 50 );
} // 结束方法 paintComponent
```

- e) 
```java
// 创建 JFrame 并显示它
JFrame f = new JFrame( "A Window" );
f.setVisible( true );
```

## 自测练习答案

25.1 a) JMenu。b) addSeparator。c) stateChanged, ChangeListener。d) anchor。

25.2 a) 错误。JFrame 不需要任何菜单。
b) 错误。变量 fill 属于 GridBagConstraints 类。
c) 正确。
d) 正确。

25.3 a) JMenuBar 应为 JMenuBar。
b) 构造函数的第一个参数应为 SwingConstants.HORIZONTAL 或 SwingConstants.VERTICAL，并且在 = 运算符后必须使用关键字 new。此外，最小值应小于最大值，初始值应在范围内。

- c) 常量应为 BOTH、HORIZONTAL、VERTICAL 或 NONE。
- d) paintComponent 应为 paintComponent，并且该方法应将 super.paintComponent( g ) 作为其第一条语句调用。
- e) 还必须调用 JFrame 的 setSize 方法以确定窗口的大小。

## 练习

### 25.4 (填空) 在下列每个语句中填空：

- a) 一个是 JMenu 的 JMenuItem 称为 __________。

- b) 方法 __________ 将 JMenuBar 附加到 JFrame。

- c) 容器类 __________ 具有默认 BoxLayout。

- d) __________ 管理使用类 JInternalFrame 声明的一组子窗口。

### 25.5 (判断正误) 判断下列每项是否正确。如果错误，请说明原因。

- a) 菜单需要一个 JMenuBar 对象，以便可以将其附加到 JFrame。

- b) BoxLayout 是 JFrame 的默认布局管理器。

- c) JApplet 可以包含菜单。

### 25.6 (查找代码错误) 找出下列每项中的错误。说明如何纠正这些错误。

- a) x.add( new JMenuItem( "Submenu Color" ) ); // 创建子菜单

- b) container.setLayout( new GridBagLayout() );

25.7 (显示圆及其属性) 编写一个程序，显示随机大小的圆，并计算并显示面积、半径、直径和周长。使用以下公式：直径 = 2 × 半径，面积 = π × 半径²，周长 = 2 × π × 半径。使用常量 Math.PI 表示 π (38)。所有绘图都应在 JPanel 的子类上进行，计算结果应显示在只读 JTextArea 中。

25.8 (使用 JSlider) 通过允许用户使用 JSlider 更改半径来增强练习 25.7 中的程序。该程序应适用于 100 到 200 范围内的所有半径。随着半径的变化，直径、面积和周长应更新并显示。初始半径应为 150。使用练习 25.7 中的公式。所有绘图都应在 JPanel 的子类上进行，计算结果应显示在只读 JTextArea 中。

25.9 (变化 weightx 和 weighty) 探索图 25.21 中程序的 weightx 和 weighty 值变化的影响。当一个组件具有非零权重但不允许填充整个区域（即 fill 值不是 BOTH）时会发生什么？

25.10 (同步 JSlider 和 JTextField) 编写一个程序，使用 paintComponent 方法在 JPanel 的子类上绘制 JSlider 的当前值。此外，提供一个可输入特定值的 JTextField。JTextField 应始终显示 JSlider 的当前值。更改 JTextField 中的值也应更新 JSlider。应使用 JLabel 来标识 JTextField。应使用 JSlider 方法 setValue 和 getValue。[注意：setValue 方法是一个 public int 方法，不返回值，并接受一个整数参数（JSlider 值），该值决定滑块的位置。]

25.11 (创建颜色选择器) 声明一个名为 MyColorChooser 的 JPanel 子类，该类提供三个 JSlider 对象和三个 JTextField 对象。每个 JSlider 表示颜色的红、绿、蓝部分的 0 到 255 的值。使用这些值作为 Color 构造函数的参数来创建新的 Color 对象。在相应的 JTextField 中显示每个 JSlider 的当前值。当用户更改 JSlider 的值时，JTextField 应相应更改。将您的新 GUI 组件作为应用程序的一部分，通过绘制填充矩形来显示当前的 Color 值。

