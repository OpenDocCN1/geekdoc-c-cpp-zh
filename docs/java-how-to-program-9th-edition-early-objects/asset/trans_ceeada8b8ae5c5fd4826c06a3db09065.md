
并被添加到菜单栏或作为子菜单添加到其他菜单中。单击菜单时，它会展开以显示其菜单项列表。

类 JMenuItem（javax.swing.AbstractButton 的子类）包含管理菜单项所需的方法。菜单项是菜单内的 GUI 组件，在被选中时会触发动作事件。菜单项可用于启动动作，也可以是提供更多可供用户选择的菜单项的子菜单。子菜单可用于在菜单中对相关菜单项进行分组。

类 JCheckBoxMenuItem（javax.swing.JMenuItem 的子类）包含管理可切换开启或关闭的菜单项所需的方法。当选中 JCheckBoxMenuItem 时，菜单项左侧会出现一个勾选标记。再次选中 JCheckBoxMenuItem 时，勾选标记会被移除。

类 JRadioButtonMenuItem（javax.swing.JMenuItem 的子类）包含管理可像 JCheckBoxMenuItem 一样切换开启或关闭的菜单项所需的方法。当多个 JRadioButtonMenuItem 作为 ButtonGroup 的一部分被维护时，组中任一时刻只能选择一个项目。当选中 JRadioButtonMenuItem 时，菜单项左侧会出现一个实心圆圈。当选中另一个 JRadioButtonMenuItem 时，先前选中的菜单项的实心圆圈会被移除。

## 在小应用程序中使用菜单

图 25.5–25.6 演示了各种菜单项以及如何指定称为助记符的特殊字符，这些字符可从键盘快速访问菜单或菜单项。助记符可与 javax.swing.AbstractButton 的所有子类一起使用。类 MenuFrame（图 25.5）创建 GUI 并处理菜单项事件。此应用程序中大部分代码出现在类构造函数中（第 34–151 行）。

```java
1 // Fig. 25.5: MenuFrame.java
2 // Demonstrating menus.
3 import java.awt.Color;
4 import java.awt.Font;
5 import java.awt.BorderLayout;
6 import java.awt.event.ActionListener;
7 import java.awt.event.ActionEvent;
8 import java.awt.event.ItemListener;
9 import java.awt.event.ItemEvent;
10 import javax.swing.JFrame;
11 import javax.swing.JRadioButtonMenuItem;
12 import javax.swing.JCheckBoxMenuItem;
13 import javax.swing.JOptionPane;
14 import javax.swing.JLabel;
15 import javax.swing.SwingConstants;
16 import javax.swing.ButtonGroup;
17 import javax.swing.JMenu;
18 import javax.swing.JMenuItem;
19 import javax.swing.JMenuBar;
20 
21 public class MenuFrame extends JFrame
22 {
private final Color[] colorValues =
{ Color.BLACK, Color.BLUE, Color.RED, Color.GREEN };
private JRadioButtonMenuItem[] colorItems; // color menu items
private JRadioButtonMenuItem[] fonts; // font menu items
private JCheckBoxMenuItem[] styleItems; // font style menu items
private JLabel displayLabel; // displays sample text
private ButtonGroup fontButtonGroup; // manages font menu items
private ButtonGroup colorButtonGroup; // manages color menu items
private int style; // used to create style for font

// no-argument constructor set up GUI
public MenuFrame()
{
super( "Using JMenus" );

JMenu fileMenu = new JMenu( "File" ); // create file menu
fileMenu.setMnemonic( 'F' ); // set mnemonic to F

// create About... menu item
JMenuItem aboutItem = new JMenuItem( "About..." );
aboutItem.setMnemonic( 'A' ); // set mnemonic to A
fileMenu.add( aboutItem ); // add about item to file menu
aboutItem.addActionListener(

new ActionListener() // anonymous inner class
{
// display message dialog when user selects About...
public void actionPerformed( ActionEvent event )
{
JOptionPane.showMessageDialog( MenuFrame.this,
"This is an example\\n of using menus.",
"About", JOptionPane.PLAIN_MESSAGE );
} // end method actionPerformed
} // end anonymous inner class
); // end call to addActionListener

JMenuItem exitItem = new JMenuItem( "Exit" ); // create exit item
exitItem.setMnemonic( 'x' ); // set mnemonic to x
fileMenu.add( exitItem ); // add exit item to file menu
exitItem.addActionListener(

new ActionListener() // anonymous inner class
{
// terminate application when user clicks exitItem
public void actionPerformed( ActionEvent event )
{
System.exit( 0 ); // exit application
} // end method actionPerformed
} // end anonymous inner class
); // end call to addActionListener

JMenuBar bar = new JMenuBar(); // create menu bar
setJMenuBar( bar ); // add menu bar to application

bar.add( fileMenu ); // add file menu to menu bar

JMenu formatMenu = new JMenu( "Format" ); // create format menu
formatMenu.setMnemonic( 'r' ); // set mnemonic to r

// array listing string colors
String[] colors = { "Black", "Blue", "Red", "Green" };

JMenu colorMenu = new JMenu( "Color" ); // create color menu
colorMenu.setMnemonic( 'C' ); // set mnemonic to C

// create radio button menu items for colors
colorItems = new JRadioButtonMenuItem[ colors.length ];
colorButtonGroup = new ButtonGroup(); // manages colors
ItemHandler itemHandler = new ItemHandler(); // handler for colors

// create color radio button menu items
for ( int count = 0; count < colors.length; count++ )
{
   colorItems[ count ] =
   new JRadioButtonMenuItem( colors[ count ] ); // create item
   colorMenu.add( colorItems[ count ] ); // add item to color menu
   colorButtonGroup.add( colorItems[ count ] ); // add to group
   colorItems[ count ].addActionListener( itemHandler );
} // end for

colorItems[ 0 ].setSelected( true ); // select first Color item

formatMenu.add( colorMenu ); // add color menu to format menu
formatMenu.addSeparator(); // add separator in menu

// array listing font names
String[] fontNames = { "Serif", "Monospaced", "SansSerif" };

JMenu fontMenu = new JMenu( "Font" ); // create font menu
fontMenu.setMnemonic( 'n' ); // set mnemonic to n

// create radio button menu items for font names
fonts = new JRadioButtonMenuItem[ fontNames.length ];
fontButtonGroup = new ButtonGroup(); // manages font names

// create Font menu button menu items
for ( int count = 0; count < fonts.length; count++ )
{
   fonts[ count ] = new JRadioButtonMenuItem( fontNames[ count ] );
   fontMenu.add( fonts[ count ] ); // add font to font menu
   fontButtonGroup.add( fonts[ count ] ); // add to button group
   fonts[ count ].addActionListener( itemHandler ); // add handler
} // end for

fonts[ 0 ].setSelected( true ); // select first Font menu item
fontMenu.addSeparator(); // add separator bar to font menu

String[] styleNames = { "Bold", "Italic" }; // names of styles
129 styleItems = new JCheckBoxMenuItem[ styleNames.length ];
130 StyleHandler styleHandler = new StyleHandler(); // style handler
131
132 // create style checkbox menu items
133 for ( int count = 0; count < styleNames.length; count++ )
134 {
135 styleItems[ count ] =
136 new JCheckBoxMenuItem( styleNames[ count ] ); // for style
137 fontMenu.add( styleItems[ count ] ); // add to font menu
138 styleItems[ count ].addItemListener( styleHandler ); // handler
139 } // end for
140
141 formatMenu.add( fontMenu ); // add Font menu to Format menu
142 bar.add( formatMenu ); // add Format menu to menu bar
143
144 // set up label to display text
145 displayLabel = new JLabel( "Sample Text", SwingConstants.CENTER );
146 displayLabel.setForeground( colorValues[ 0 ] );
147 displayLabel.setFont( new Font( "Serif", Font.PLAIN, 72 ) );
148
149 getContentPane().setBackground( Color.CYAN ); // set background
150 add( displayLabel, BorderLayout.CENTER ); // add displayLabel
151 } // end MenuFrame constructor
152
153 // inner class to handle action events from menu items
154 private class ItemHandler implements ActionListener
155 {
156 // process color and font selections
157 public void actionPerformed( ActionEvent event )
158 {
159 // process color selection
160 for ( int count = 0; count < colorItems.length; count++ )
161 {
162 if ( colorItems[ count ].isSelected() )
163 {
164 displayLabel.setForeground( colorValues[ count ] );
165 break;
166 } // end if
167 } // end for
168
169 // process font selection
170 for ( int count = 0; count < fonts.length; count++ )
171 {
172 if ( event.getSource() == fonts[ count ] )
173 {
174 displayLabel.setFont(
175 new Font( fonts[ count ].getText(), style, 72 ) );
176 } // end if
177 } // end for
178
179 repaint(); // redraw application
180 } // end method actionPerformed
181 } // end class ItemHandler
```
