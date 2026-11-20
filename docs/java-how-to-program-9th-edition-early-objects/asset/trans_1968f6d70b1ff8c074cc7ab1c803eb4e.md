

- Container 方法 add 将 GUI 组件附加到 Container。
- 类 ImageIcon (p. 560) 支持多种图像格式，包括 GIF、PNG 和 JPEG。
- 方法 getClass (p. 560) 获取表示调用该方法的对象的类声明的 Class 对象的引用。
- 类方法 getResource (p. 560) 以 URL 形式返回其参数的位置。方法 getResource 使用 Class 对象的类加载器来确定资源的位置。
- JLabel 的水平和垂直对齐方式可分别使用方法 setHorizontalAlignment (p. 560) 和 setVerticalAlignment (p. 560) 进行设置。
- JLabel 方法 setText (p. 560) 和 getText (p. 560) 设置和获取标签上显示的文本。
- JLabel 方法 setIcon (p. 560) 和 getIcon (p. 560) 设置和获取标签上的 Icon (p. 560)。
- JLabel 方法 setHorizontalTextPosition (p. 560) 和 setVerticalTextPosition (p. 560) 指定标签中的文本位置。
- JFrame 方法 setDefaultCloseOperation (p. 561) 以常量 JFrame.EXIT_ON_CLOSE 作为参数，表示当用户关闭窗口时程序应终止。
- Component 方法 setSize (p. 561) 指定组件的宽度和高度。
- Component 方法 setVisible (p. 561) 在参数为 true 时在屏幕上显示一个 JFrame。

## 第 14.6 节 文本字段和嵌套类事件处理简介

- GUI 是事件驱动的——当用户与 GUI 组件交互时，事件 (p. 561) 驱动程序执行任务。
- 事件处理程序 (p. 561) 响应事件执行任务。
- 类 JTextField (p. 561) 扩展 javax.swing.text 包中的 JTextComponent (p. 561)，后者提供常见的基于文本的组件功能。类 JPasswordField (p. 561) 扩展 JTextField 并添加多个专用于处理密码的方法。
- JPasswordField (p. 561) 在用户输入时显示正在输入的字符，但使用回显字符 (p. 562) 隐藏实际字符。
- 当用户单击组件时，组件将获得焦点 (p. 562)。
- JTextComponent 方法 setEditable (p. 564) 可用于使文本字段不可编辑。
- 要响应特定 GUI 组件的事件，必须创建一个表示事件处理程序并实现适当事件监听器接口 (p. 564) 的类，然后将事件处理类的对象注册为事件处理程序 (p. 564)。
- 非静态嵌套类 (p. 564) 称为内部类，并经常用于事件处理。
- 非静态内部类 (p. 564) 的对象必须由包含该内部类的顶级类 (p. 564) 的对象创建。
- 内部类对象可以直接访问其顶级类的实例变量和方法。
- 静态嵌套类不需要其顶级类的对象，并且不隐式持有对顶级类对象的引用。
- 在 JTextField (p. 561) 或 JPasswordField 中按 Enter 键会生成来自 java.awt.event 包 (p. 567) 的 ActionEvent (p. 565)，该事件可由 ActionListener (p. 565; 包 java.awt.event) 处理。
- JTextField 方法 addActionListener (p. 565) 为文本字段的 ActionEvent 注册事件处理程序。
- 用户与之交互的 GUI 组件是事件源 (p. 566)。
- ActionEvent 对象包含关于刚刚发生的事件的信息，例如事件源和文本字段中的文本。
- ActionEvent 方法 getSource 返回对事件源的引用。ActionEvent 方法 getActionCommand (p. 566) 返回用户在文本字段中键入的文本或 JButton 上的标签。
- JPasswordField 方法 getPassword (p. 566) 返回用户键入的密码。

## 第 14.7 节 常见 GUI 事件类型和监听器接口

每种事件对象类型通常都有一个相应的事件监听器接口，该接口指定了必须在实现该接口的类中声明的一个或多个事件处理方法。

## 第 14.8 节 事件处理的工作原理

- 当事件发生时，用户交互的 GUI 组件会通过调用每个监听器的相应事件处理方法来通知其已注册的监听器。
- 每个 GUI 组件支持多种事件类型。当事件发生时，事件仅会被分发 (p. 570) 给相应类型的事件监听器。

## 第 14.9 节 JButton

- 按钮是用户单击以触发操作的组件。所有按钮类型都是 AbstractButton (p. 571; 包 javax.swing) 的子类。按钮标签 (p. 571) 通常使用书名式大写 (p. 554)。
- 命令按钮 (p. 571) 使用类 JButton 创建。
- JButton 可以显示一个 Icon。JButton 还可以有一个 rollover Icon (p. 571)——当用户将鼠标悬停在按钮上时显示的 Icon。
- 类 AbstractButton 的方法 setRolloverIcon (p. 573) 指定当用户将鼠标悬停在按钮上时按钮上显示的图像。

## 第 14.10 节 保持状态的按钮

- 有三种 Swing 状态按钮类型——JToggleButton (p. 574)、JCheckBox (p. 574) 和 JRadioButton (p. 574)。
- 类 JCheckBox 和 JRadioButton 是 JToggleButton 的子类。
- Component 方法 setFont (p. 576) 将组件的字体设置为新的 Font 对象 (p. 576; 包 java.awt)。
- 单击 JCheckBox 会引发一个 ItemEvent (p. 576)，该事件可由 ItemListener (p. 576) 处理，后者定义方法 itemStateChanged (p. 576)。方法 addItemListener 为 JCheckBox 或 JRadioButton 对象的 ItemEvent 注册监听器。
- JCheckBox 方法 isSelected 确定 JCheckBox 是否被选中。
- JRadioButton 有两种状态——选中和未选中。单选按钮 (p. 571) 通常以组 (p. 577) 的形式出现，同一时间只能选择一个按钮。
- JRadioButton 用于表示互斥选项 (p. 577)。
- JRadioButton 之间的逻辑关系由 ButtonGroup 对象 (p. 577) 维护。
- ButtonGroup 方法 add (p. 580) 将每个 JRadioButton 与 ButtonGroup 关联。如果向组中添加了多个选中的 JRadioButton 对象，则在显示 GUI 时，先添加的那个选中项将保持选中状态。
- 单击 JRadioButton 时会生成 ItemEvent。

## 第 14.11 节 JComboBox 和使用匿名内部类进行事件处理

- JComboBox (p. 580) 提供一个项目列表，用户可以从中进行单选。JComboBox 会生成 ItemEvent。
- JComboBox 中的每个项目都有一个索引 (p. 582)。JComboBox 显示时，首先添加的项目会显示为当前选中的项目。
- JComboBox 方法 setMaximumRowCount (p. 583) 设置用户单击 JComboBox 时显示的元素最大数量。
- 匿名内部类 (p. 583) 是一个没有名称的内部类，通常出现在方法声明内部。声明类时必须创建匿名内部类的一个对象。
- JComboBox 方法 getSelectedIndex (p. 583) 返回选中项目的索引。

## 第 14.12 节 JList

- JList 显示一系列项目，用户可以从中选择一个或多个项目。类 JList 支持单选列表 (p. 584) 和多选列表。
- 当用户单击 JList 中的项目时，会发生 ListSelectionEvent (p. 584)。JList 方法 addListSelectionListener (p. 586) 为 JList 的选择事件注册 ListSelectionListener (p. 586)。javax.swing.event 包 (p. 567) 的 ListSelectionListener 必须实现方法 valueChanged。
- JList 方法 setVisibleRowCount (p. 586) 指定列表中可见项目的数量。
- JList 方法 setSelectionMode (p. 586) 指定列表的选择模式 (p. 586)。
- JList 可以附加到 JScrollPane (p. 586) 以为 JList 提供滚动条 (p. 583)。
- JFrame 方法 getContentPane (p. 586) 返回对 JFrame 内容窗格的引用，GUI 组件在其中显示。
- JList 方法 getSelectedIndex (p. 586) 返回选中项目的索引。

## 第 14.13 节 多选列表

- 多选列表 (p. 584) 允许用户从 JList 中选择多个项目。
- JList 方法 setFixedCellWidth (p. 588) 设置 JList 的宽度。方法 setFixedCellHeight (p. 588) 设置 JList 中每个项目的高度。
- 通常，由另一个 GUI 组件（例如 JButton）生成的外部事件 (p. 588) 指定何时应处理 JList 中的多选内容。
- JList 方法 setListData (p. 589) 设置 JList 中显示的项目。JList 方法 getSelectedValues (p. 589) 返回表示 JList 中选中项目的对象数组。

## 第 14.14 节 鼠标事件处理

- MouseListener (p. 570) 和 MouseMotionListener (p. 589) 事件监听器接口用于处理鼠标事件 (p. 570)。可以为任何扩展 Component 的 GUI 组件捕获鼠标事件。
- javax.swing.event 包 (p. 589) 的接口 MouseInputListener 扩展了接口 MouseListener 和 MouseMotionListener，以创建一个包含所有其方法的单一接口。
- 每个鼠标事件处理方法都接收一个 MouseEvent 对象 (p. 570)，该对象包含关于事件的信息，包括事件发生处的 x 坐标和 y 坐标。坐标从发生事件的 GUI 组件的左上角开始计算。
- 类 InputEvent (p. 589; MouseEvent 的超类) 的方法和常量使应用程序能够确定用户单击了哪个鼠标按钮。
- 接口 MouseWheelListener (p. 590) 使应用程序能够响应鼠标滚轮的旋转。

