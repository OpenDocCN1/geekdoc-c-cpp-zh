

应用程序。此应用程序的屏幕截图显示了在做出选择后的 JComboBox 列表，以说明选择了哪个图像文件名。

第 19–23 行（图 14.21）使用四个新的 ImageIcon 对象声明并初始化数组 icons。字符串数组 names（第 17–18 行）包含存储在与应用程序相同目录中的四个图像文件的名称。

```java
// Fig. 14.21: ComboBoxFrame.java
// JComboBox that displays a list of image names.
import java.awt.FlowLayout;
import java.awt.event.ItemListener;
import java.awt.event.ItemEvent;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.SwingConstants;
import javax.swing.JComboBox;
import javax.swing.Icon;
import javax.swing.ImageIcon;

public class ComboBoxFrame extends JFrame {
   private JComboBox imagesJComboBox; // combobox to hold names of icons
   private JLabel labelJLabel; // label to display selected icon

   private static final String[] names =
      { "bug1.gif", "bug2.gif", "travelbug.gif", "buganim.gif" };

   private Icon[] icons = {
      new ImageIcon( getClass().getResource( names[ 0 ] ) ),
      new ImageIcon( getClass().getResource( names[ 1 ] ) ),
      new ImageIcon( getClass().getResource( names[ 2 ] ) ),
      new ImageIcon( getClass().getResource( names[ 3 ] ) ) };

   // ComboBoxFrame constructor adds JComboBox to JFrame
   public ComboBoxFrame() {
      super( "Testing JComboBox" );
      setLayout( new FlowLayout() ); // set frame layout

      imagesJComboBox = new JComboBox( names ); // set up JComboBox
      imagesJComboBox.setMaximumRowCount( 3 ); // display three rows

      imagesJComboBox.addItemListener(
         new ItemListener() { // anonymous inner class
            // handle JComboBox event
            public void itemStateChanged( ItemEvent event )
            {
               // determine whether item selected
               if ( event.getStateChange() == ItemEvent.SELECTED )
                  labelJLabel.setIcon( icons[
                     imagesJComboBox.getSelectedIndex() ] ); // set image
            } // end method itemStateChanged
         } // end anonymous inner class
      ); // end call to addItemListener

      add( imagesJComboBox ); // add combobox to JFrame

      labelJLabel = new JLabel( icons[ 0 ] ); // display first icon
      add( labelJLabel ); // add label to JFrame
   } // end ComboBoxFrame constructor
} // end class ComboBoxFrame
```

图 14.21 | 显示图像名称列表的 JComboBox。（第 2 部分，共 2 部分。）

```java
1 // Fig. 14.22: ComboBoxTest.java
2 // Testing ComboBoxFrame.
3
4 import javax.swing.JFrame;
5
6 public class ComboBoxTest
7 {
8 public static void main( String[] args )
9 {
10 ComboBoxFrame comboBoxFrame = new ComboBoxFrame();
11 comboBoxFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
12 comboBoxFrame.setSize( 350, 150 ); // set frame size
13 comboBoxFrame.setVisible( true ); // display frame
14 } // end main
15 } // end class ComboBoxTest
```

![](img/7bdfb16b216e105fe58410de9f72b932_619_0.png)

图 14.22 | 测试 ComboBoxFrame。

第 31 行，构造函数使用数组 names 中的字符串作为列表中的元素来初始化 JComboBox 对象。列表中的每个项都有一个索引。第一个项在索引 0 处添加，下一个在索引 1 处，以此类推。添加到 JComboBox 的第一个项在显示 JComboBox 时显示为当前选定的项。其他项通过单击 JComboBox，然后从出现的列表中选择一项来选定。

第 32 行使用 JComboBox 方法 setMaximumRowCount 来设置用户单击 JComboBox 时显示的元素最大数量。如果还有其他项，JComboBox 提供一个滚动条（参见第一个屏幕截图），允许用户滚动查看列表中的所有元素。用户可以单击滚动条顶部和底部的滚动箭头，一次移动一个元素地在列表中上下移动，或者拖动滚动条中间的滚动块上下移动。要拖动滚动块，请将鼠标光标定位在其上，按住鼠标按钮并移动鼠标。在此示例中，下拉列表太短，无法拖动滚动块，因此您可以单击上下箭头或使用鼠标滚轮滚动查看列表中的四个项。

> 外观与行为观察 14.12
> 将 JComboBox 的最大行数设置为一个行数，以防止列表扩展到其所在窗口边界之外。

第 48 行将 JComboBox 附加到 ComboBoxFrame 的 FlowLayout（在第 29 行设置）。第 49 行创建显示 ImageIcon 的 JLabel，并使用数组 icons 中的第一个 ImageIcon 对其进行初始化。第 50 行将 JLabel 附加到 ComboBoxFrame 的 FlowLayout。

## 使用匿名内部类进行事件处理

第 34–46 行是一条语句，用于声明事件监听器的类，创建该类的对象，并将其注册为 imagesJComboBox 的 ItemEvents 的监听器。此事件监听器对象是匿名内部类的实例——匿名内部类是未命名声明的内部类，通常出现在方法声明内部。与其他内部类一样，匿名内部类可以访问其顶级类成员。但是，匿名内部类对其声明所在方法的局部变量的访问受到限制。由于匿名内部类没有名称，必须在声明类的位置（从第 35 行开始）创建该类的一个对象。

> 软件工程观察 14.3
> 在方法中声明的匿名内部类可以访问声明它的顶级类对象的实例变量和方法，以及该方法的 final 局部变量，但不能访问该方法的非 final 局部变量。

第 34–46 行是对 imagesJComboBox 的 addItemListener 方法的调用。此方法的参数必须是一个 ItemListener 对象（即，任何实现 ItemListener 的类的对象）。第 35–45 行是一个类实例创建表达式，用于声明匿名内部类并创建该类的一个对象。然后将该对象的引用作为参数传递给 addItemListener。new 后面的语法 ItemListener() 开始声明实现接口 ItemListener 的匿名内部类。这类似于以以下内容开始类声明：

```
public class MyHandler implements ItemListener
```

第 36 行的左大括号和第 45 行的右大括号界定了匿名内部类的主体。第 38–44 行声明了 ItemListener 的 itemStateChanged 方法。当用户从 imagesJComboBox 中做出选择时，此方法设置 JLabel 的 Icon。Icon 通过使用第 43 行的方法 getSelectedIndex 确定 JComboBox 中所选项的索引，从数组 icons 中选择。每次从 JComboBox 中选择一项时，会先取消选择另一项——因此选择一项时会发生两个 ItemEvents。我们希望仅显示用户刚刚选择的项的图标。出于此原因，第 41 行确定 ItemEvent 方法 getStateChange 是否返回 ItemEvent.SELECTED。如果是，第 42–43 行设置 labelJLabel 的图标。

**软件工程观察 14.4**
与任何其他类一样，当匿名内部类实现接口时，该类必须实现接口中的每个方法。

第 35–45 行中用于使用匿名内部类创建事件处理程序的语法，与 Java 集成开发环境（IDE）生成的代码类似。通常，IDE 允许您以可视方式设计 GUI，然后生成实现 GUI 的代码。您只需在事件处理方法中插入语句，声明如何处理每个事件。

## 14.12 JList

列表显示一系列项，用户可以从中选择一项或多项（参见图 14.24 的输出）。列表使用类 JList 创建，该类直接扩展类 JComponent。类 JList 支持单选列表（一次只允许选择一项）和多选列表（允许选择任意数量的项）。在本节中，我们讨论单选列表。

图 14.23–14.24 的应用程序创建一个包含 13 个颜色名称的 JList。当在 JList 中单击颜色名称时，会发生 ListSelectionEvent，并且应用程序将应用程序窗口的背景颜色更改为所选颜色。类 ListTest（图 14.24）包含执行此应用程序的 main 方法。

```java
1 // Fig. 14.23: ListFrame.java
2 // JList that displays a list of colors.
3 import java.awt.FlowLayout;
4 import java.awt.Color;
5 import javax.swing.JFrame;
6 import javax.swing.JList;
7 import javax.swing.JScrollPane;
8 import javax.swing.event.ListSelectionListener;
9 import javax.swing.event.ListSelectionEvent;
10 import javax.swing.ListSelectionModel;
11
12 public class ListFrame extends JFrame
13 {
14 private JList colorList; // list to display colors
15 private static final String[] colorNames = { "Black", "Cyan",
16 "Dark Gray", "Gray", "Green", "Light Gray", "Magenta",
17 "Orange", "Pink", "Red", "White", "Yellow" };
18 private static final Color[] colors = { Color.BLACK, Color.BLUE,
19 Color.CYAN, Color.DARK_GRAY, Color.GRAY, Color.GREEN,
20 Color.LIGHT_GRAY, Color.MAGENTA, Color.ORANGE, Color.PINK,
21 Color.RED, Color.WHITE, Color.YELLOW };
22 }
```

