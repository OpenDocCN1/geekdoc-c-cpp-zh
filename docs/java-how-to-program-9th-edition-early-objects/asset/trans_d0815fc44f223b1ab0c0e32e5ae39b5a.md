

```
31 super( "Look and Feel Demo" );
32
33 // get installed look-and-feel information
34 looks = UIManager.getInstalledLookAndFeels();
35 lookNames = new String[ looks.length ];
36
37 // get names of installed look-and-feels
38 for ( int i = 0; i < looks.length; i++ )
39 lookNames[ i ] = looks[ i ].getName();
40
41 JPanel northPanel = new JPanel(); // create north panel
42 northPanel.setLayout( new GridLayout( 3, 1, 0, 5 ) );
43
44 label = new JLabel( "This is a " + lookNames[ 0 ] + " look-and-feel",
45 SwingConstants.CENTER ); // create label
46 northPanel.add( label ); // add label to panel
47
48 button = new JButton( "JButton" ); // create button
49 northPanel.add( button ); // add button to panel
50
51 comboBox = new JComboBox( lookNames ); // create combobox
52 northPanel.add( comboBox ); // add combobox to panel
53
54 // create array for radio buttons
55 radio = new JRadioButton[ looks.length ];
56
57 JPanel southPanel = new JPanel(); // create south panel
58
59 // use a GridLayout with 3 buttons in each row
60 int rows = (int) Math.ceil( radio.length / 3.0 );
61 southPanel.setLayout( new GridLayout( rows, 3 ) );
62
63 group = new ButtonGroup(); // button group for looks-and-feels
64 ItemHandler handler = new ItemHandler(); // look-and-feel handler
65
66 for ( int count = 0; count < radio.length; count++ )
67 {
68 radio[ count ] = new JRadioButton( lookNames[ count ] );
69 radio[ count ].addItemListener( handler ); // add handler
70 group.add( radio[ count ] ); // add radio button to group
71 southPanel.add( radio[ count ] ); // add radio button to panel
72 } // end for
73
74 add( northPanel, BorderLayout.NORTH ); // add north panel
75 add( southPanel, BorderLayout.SOUTH ); // add south panel
76
77 radio[ 0 ].setSelected( true ); // set default selection
78 } // end LookAndFeelFrame constructor
79
80 // use UIManager to change look-and-feel of GUI
81 private void changeTheLookAndFeel( int value )
82 {
try // change look-and-feel
{
   // set look-and-feel for this application
   UIManager.setLookAndFeel( looks[ value ].getClassName() );

   // update components in this application
   SwingUtilities.updateComponentTreeUI( this );
} // end try
catch ( Exception exception )
{
   exception.printStackTrace();
} // end catch
} // end method changeTheLookAndFeel

// private inner class to handle radio button events
private class ItemHandler implements ItemListener
{
   // process user's look-and-feel selection
   public void itemStateChanged( ItemEvent event )
   {
      for ( int count = 0; count < radio.length; count++ )
      {
         if ( radio[ count ].isSelected() )
         {
            label.setText( String.format(
               "This is a %s look-and-feel.", lookNames[ count ] ) );
            comboBox.setSelectedIndex( count ); // set combobox index
            changeTheLookAndFeel( count ); // change look-and-feel
         } // end if
      } // end for
   } // end method itemStateChanged
} // end private inner class ItemHandler
} // end class LookAndFeelFrame
```

图 25.9 | 基于 Swing 的 GUI 的外观与风格。（第 3 部分，共 3 部分）。

```
// Fig. 25.10: LookAndFeelDemo.java
// Changing the look-and-feel.

import javax.swing.JFrame;

public class LookAndFeelDemo
{
   public static void main( String[] args )
   {
      LookAndFeelFrame LookAndFeelFrame = new LookAndFeelFrame();
      LookAndFeelFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      LookAndFeelFrame.setSize( 400, 220 ); // set frame size
      LookAndFeelFrame.setVisible( true ); // display frame
   } // end class LookAndFeelDemo
```

图 25.10 | LookAndFeelFrame 的测试类。（第 1 部分，共 2 部分）。

![](img/7bdfb16b216e105fe58410de9f72b932_1058_0.png)

图 25.10 | LookAndFeelFrame 的测试类。（第 2 部分，共 2 部分）。

我们在前面的示例中已介绍 GUI 组件和事件处理概念，因此此处侧重介绍更改外观与风格的机制。类 UIManager（包 javax.swing）包含嵌套类 LookAndFeelInfo（一个公共静态类），用于维护有关外观与风格的信息。第 20 行声明一个 UIManager.LookAndFeelInfo 类型的数组（注意用于标识静态内部类 LookAndFeelInfo 的语法）。第 34 行使用 UIManager 静态方法 getInstalledLookAndFeels 获取 UIManager.LookAndFeelInfo 对象数组，这些对象描述系统中可用的每个外观与风格。

### 性能提示 25.2

每个外观与风格由一个 Java 类表示。UIManager 方法 getInstalledLookAndFeels 不会加载每个类。相反，它提供可用外观与风格类的名称，以便进行选择（大概在程序启动时进行一次）。这样减少了加载所有外观与风格类的开销，即使程序不会使用其中一些类。

我们的实用方法 changeTheLookAndFeel（第 81–95 行）由用户界面底部 JRadioButton 的事件处理程序调用。该事件处理程序（在私有内部类 ItemHandler 中声明，第 98–114 行）传递一个整数，表示数组 looks 中应用于更改外观与风格的元素。第 86 行调用 UIManager 的静态方法 setLookAndFeel 来更改外观与风格。类 UIManager.LookAndFeelInfo 的方法 getClassName 确定与 UIManager.LookAndFeelInfo 对象对应的外观与风格类的名称。如果外观与风格类尚未加载，则会在调用 setLookAndFeel 作为一部分时加载。第 89 行调用类 SwingUtilities（包 javax.swing）的静态方法 updateComponentTreeUI，将附加到其参数（我们应用程序类 LookAndFeelFrame 的此实例）上的每个 GUI 组件的外观与风格更改为新的外观与风格。

## 25.7 JDesktopPane 和 JInternalFrame

当今许多应用程序使用多文档界面（MDI）——即一个主窗口（称为父窗口）包含其他窗口（称为子窗口），以管理正在并行处理的多个打开的文档。例如，许多电子邮件程序允许您同时打开多个窗口，以便您可以同时撰写或阅读多封电子邮件。同样，许多字处理程序允许用户在主窗口内的独立窗口中打开多个文档，从而可以在它们之间切换，而无需关闭一个以打开另一个。图 25.11–25.12 中的应用程序演示了 Swing 的 JDesktopPane 和 JInternalFrame 类，用于实现多文档界面。

```
1 // Fig. 25.11: DesktopPane.java
2 // Demonstrating JDesktopPane.
3
4 import java.awt.BorderLayout;
5 import java.awt.Component;
6 import java.awt.Desktop;
7 import java.awt.event.ActionEvent;
8 import java.awt.event.ActionListener;
9 import java.util.Random;
10
11 import javax.swing.JDesktopPane;
12 import javax.swing.JFrame;
13 import javax.swing.JMenu;
14 import javax.swing.JMenuBar;
15 import javax.swing.JMenuItem;
16 import javax.swing.JInternalFrame;
17 import javax.swing.JPanel;
18 import javax.swing.ImageIcon;
19
20 public class DesktopPane extends JFrame
21 {
22    private JDesktopPane theDesktop;
23
24    // set up GUI
25    public DesktopPane()
26    {
27       super( "Using a JDesktopPane" );
28
29       JMenuBar bar = new JMenuBar(); // create menu bar
30       JMenu addMenu = new JMenu( "Add" ); // create Add menu
31       JMenuItem newFrame = new JMenuItem( "Internal Frame" );
32
33       addMenu.add( newFrame ); // add new frame item to Add menu
34       bar.add( addMenu ); // Add Add menu to menu bar
setJMenuBar( bar ); // set menu bar for this application

theDesktop = new JDesktopPane(); // create desktop pane
add( theDesktop ); // add desktop pane to frame

// set up listener for newFrame menu item
newFrame.addActionListener(
   new ActionListener() // anonymous inner class
   {
      // display new internal window
      public void actionPerformed( ActionEvent event )
      {
         // create internal frame
         JInternalFrame frame = new JInternalFrame(
            "Internal Frame", true, true, true, true );
         MyPanel panel = new MyPanel(); // create new panel
         frame.add( panel, BorderLayout.CENTER ); // add panel
         frame.pack(); // set internal frame to size of contents

         theDesktop.add( frame ); // attach internal frame
         frame.setVisible( true ); // show internal frame
      } // end method actionPerformed
   } // end anonymous inner class
); // end call to addActionListener
} // end DesktopFrame constructor

// class to display an ImageIcon on a panel
class MyPanel extends JPanel
{
   private static Random generator = new Random();
   private ImageIcon picture; // image to be displayed
   private final static String[] images = { "yellowflowers.png",
      "purpleflowers.png", "redflowers.png", "redflowers2.png",
      "lavenderflowers.png" };

   // load image
   public MyPanel()
   {
      int randomNumber = generator.nextInt( images.length );
      picture = new ImageIcon( images[ randomNumber ] ); // set icon
   } // end MyPanel constructor

   // display imageIcon on panel
   public void paintComponent( Graphics g )
   {
      super.paintComponent( g );
      picture.paintIcon( this, g, 0, 0 ); // display icon
   } // end method paintComponent
}
```

