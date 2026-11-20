

JButton button3 接下来被添加（第 57–59 行）。weightx 值和 weighty 值均设置为 0，fill 的值为 BOTH。如果调整窗口大小，JButton button3 会随之增大——它受 button2 的 weight 值影响。button2 的 weightx 值远大于 button3。当发生调整大小操作时，button2 将占据新空间的更大百分比。该按钮位于第 1 行，第 2 列。占据一行一列。

JTextField textField（第 62 行）和 JTextArea textArea2（第 65 行）的 weightx 值和 weighty 值均为 0。fill 的值为 BOTH。JTextField 位于第 3 行，第 0 列，JTextArea 位于第 3 行，第 2 列。JTextField 占据一行两列，JTextArea 占据一行一列。

方法 addComponent 的参数是一个 Component 引用 component 和整数 row、column、width 和 height。第 72–73 行设置 GridBagConstraints 变量 gridx 和 gridy。gridx 值被分配给 Component 将放置的列，gridy 值被分配给 Component 将放置的行。第 74–75 行设置 GridBagConstraints 变量 gridwidth 和 gridheight。gridwidth 变量指定 Component 在网格中将跨越的列数，gridheight 变量指定 Component 在网格中将跨越的行数。第 76 行为 GridBagLayout 中的组件设置 GridBagConstraints。类 GridBagLayout 的方法 setConstraints 接受一个 Component 参数和一个 GridBagConstraints 参数。第 77 行将组件添加到 JFrame。

执行此应用程序时，尝试调整窗口大小，以查看每个 GUI 组件的约束如何影响其在窗口中的位置和大小。

## GridBagConstraints 常量 RELATIVE 和 REMAINDER

与使用 gridx 和 gridy 不同，GridBagLayout 的一种变体使用 GridBagConstraints 常量 RELATIVE 和 REMAINDER。RELATIVE 指定特定行中倒数第二个组件应放置在该行前一个组件的右侧。REMAINDER 指定组件是行中的最后一个组件。行中不是倒数第二个或最后一个组件的任何组件都必须为 GridBagConstraints 变量 gridwidth 和 gridheight 指定值。图 25.23–25.24 中的应用程序使用这些常量在 GridBagLayout 中排列组件。

```
// Fig. 25.23: GridBagFrame2.java
// Demonstrating GridBagLayout constants.
import java.awt.GridBagLayout;
import java.awt.GridBagConstraints;
import java.awt.Container;
import javax.swing.JFrame;
import javax.swing.JComboBox;
import javax.swing.JTextField;
import javax.swing.JList;
import javax.swing.JButton;

public class GridBagFrame2 extends JFrame
{
   private GridBagLayout layout; // layout of this frame
   private GridBagConstraints constraints; // constraints of this layout

   // set up GUI
   public GridBagFrame2()
   {
      super( "GridBagLayout" );

      layout = new GridBagLayout();
      setLayout( layout ); // set frame layout
      constraints = new GridBagConstraints(); // instantiate constraints

      // create GUI components
      String[] metals = { "Copper", "Aluminum", "Silver" };
      JComboBox comboBox = new JComboBox( metals );

      JTextField textField = new JTextField( "TextField" );

      String[] fonts = { "Serif", "Monospaced" };
      JList list = new JList( fonts );

      String[] names = { "zero", "one", "two", "three", "four" };
      JButton[] buttons = new JButton[ names.length ];

      for ( int count = 0; count < buttons.length; count++ )
         buttons[ count ] = new JButton( names[ count ] );

      // define GUI component constraints for textField
      constraints.weightx = 1;
      constraints.weighty = 1;
      constraints.fill = GridBagConstraints.BOTH;
      constraints.gridwidth = GridBagConstraints.REMAINDER;
      addComponent( textField );

      // buttons[ 0 ] -- weightx and weighty are 1: fill is BOTH
      constraints.gridwidth = 1;
      addComponent( buttons[ 0 ] );

      // buttons[ 1 ] -- weightx and weighty are 1: fill is BOTH
      constraints.gridwidth = GridBagConstraints.RELATIVE;
      addComponent( buttons[ 1 ] );

      // buttons[ 2 ] -- weightx and weighty are 1: fill is BOTH
      constraints.gridwidth = GridBagConstraints.REMAINDER;
      addComponent( buttons[ 2 ] );

      // comboBox -- weightx is 1: fill is BOTH
      constraints.weightx = 0;
      constraints.gridwidth = GridBagConstraints.REMAINDER;
      addComponent( comboBox );

      // buttons[ 3 ] -- weightx is 1: fill is BOTH
      constraints.weighty = 1;
      constraints.gridwidth = GridBagConstraints.REMAINDER;
      addComponent( buttons[ 3 ] );

      // buttons[4] -- weightx and weighty are 1: fill is BOTH
      constraints.gridwidth = GridBagConstraints.RELATIVE;
      addComponent( buttons[ 4 ] );

      // last -- weightx and weighty are 1: fill is BOTH
      constraints.gridwidth = GridBagConstraints.REMAINDER;
      addComponent( list );

   } // end GridBagFrame2 constructor

   // add a component to the container
   private void addComponent( Component component )
   {
      layout.setConstraints( component, constraints );
      add( component ); // add component
   } // end method addComponent
} // end class GridBagFrame2
```

### 图 25.23 | GridBagConstraints 常量 RELATIVE 和 REMAINDER。（第 3 部分，共 3 部分）

```
// Fig. 25.24: GridBagDemo2.java
// Demonstrating GridBagLayout constants.

import javax.swing.JFrame;

public class GridBagDemo2
{
   public static void main( String[] args )
   {
      GridBagFrame2 gridBagFrame = new GridBagFrame2();
      gridBagFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      gridBagFrame.setSize( 300, 200 ); // set frame size
      gridBagFrame.setVisible( true ); // display frame
   } // end main
} // end class GridBagDemo2
```

![](img/7bdfb16b216e105fe58410de9f72b932_1076_0.png)

### 图 25.24 | GridBagDemo2 的测试类。

第 21–22 行创建一个 GridBagLayout 并使用它来设置 JFrame 的布局管理器。放置在 GridBagLayout 中的组件在第 27–38 行创建——它们是一个 JComboBox、一个 JTextField、一个 JList 和五个 JButton。JTextField 首先被添加（第 41–45 行）。weightx 和 weighty 值设置为 1。fill 变量设置为 BOTH。第 44 行指定 JTextField 是行中的最后一个组件。通过调用我们的实用方法 addComponent（在第 79–83 行声明）将 JTextField 添加到内容窗格。方法 addComponent 接受一个 Component 参数，并使用 GridBagLayout 方法 setConstraints 为 Component 设置约束。方法 add 将组件附加到内容窗格。

JButton buttons[0]（第 48–49 行）的 weightx 和 weighty 值为 1。fill 变量为 BOTH。因为 buttons[0] 不是行中最后两个组件之一，所以它被赋予 gridwidth 值为 1，因此将占据一列。通过调用实用方法 addComponent 将 JButton 添加到内容窗格。

JButton buttons[1]（第 52–53 行）的 weightx 和 weighty 值为 1。fill 变量为 BOTH。第 52 行指定 JButton 将相对于前一个组件放置。通过调用 addComponent 将 JButton 添加到 JFrame。

JButton buttons[2]（第 56–57 行）的 weightx 和 weighty 值为 1。fill 变量为 BOTH。此 JButton 是行中的最后一个组件，因此使用 REMAINDER。通过调用 addComponent 将 JButton 添加到内容窗格。

JComboBox（第 60–62 行）的 weightx 为 1，weighty 为 0。JComboBox 不会垂直增长。JComboBox 是行中唯一的组件，因此使用 REMAINDER。通过调用 addComponent 将 JComboBox 添加到内容窗格。

JButton buttons[3]（第 65–67 行）的 weightx 和 weighty 值为 1。fill 变量为 BOTH。此 JButton 是行中唯一的组件，因此使用 REMAINDER。通过调用 addComponent 将 JButton 添加到内容窗格。

JButton buttons[4]（第 70–71 行）的 weightx 和 weighty 值为 1。fill 变量为 BOTH。此 JButton 是行中倒数第二个组件，因此使用 RELATIVE。通过调用 addComponent 将 JButton 添加到内容窗格。

JList（第 74–75 行）的 weightx 和 weighty 值为 1。fill 变量为 BOTH。通过调用 addComponent 将 JList 添加到内容窗格。

## 25.10 总结

本章完成了我们对 GUI 的介绍。在本章中，我们讨论了其他 GUI 主题，例如菜单、滑块、弹出式菜单、多文档界面、选项卡窗格以及 Java 的可插拔外观和风格。所有这些组件都可以添加到现有应用程序中，以使其更易于使用和理解。我们还介绍了用于组织和调整 GUI 组件大小的其他布局管理器。在下一章中，您将学习多线程，它允许您指定应用程序应同时执行多个任务。

## 摘要

## 第 25.1 节 JSlider

- JSlider 使您可以从一系列整数值中进行选择。它们可以显示主刻度和次刻度，以及刻度的标签（第 1001 页）。它们还支持吸附到刻度（第 1001 页）——将拇指（第 1001 页）定位在两个刻度之间会导致吸附到最近的刻度。

- JSlider（第 1001 页）具有水平或垂直方向。对于水平 JSlider，最小值位于最左侧，最大值位于最右侧。对于垂直 JSlider，最小值位于最底部，最大值位于最顶部。拇指的位置指示 JSlider 的当前值。类 JSlider 的方法 getValue（第 1005 页）返回拇指的当前位置。

