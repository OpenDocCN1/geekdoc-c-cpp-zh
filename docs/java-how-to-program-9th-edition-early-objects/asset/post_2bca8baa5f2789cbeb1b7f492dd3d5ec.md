
// return image dimensions
public Dimension getPreferredSize()
{
   return new Dimension( picture.getIconWidth(),
      picture.getIconHeight() );
} // end method getPreferredSize
} // end class MyJPanel

Fig. 25.11 | Multiple-document interface. (Part 3 of 3).

Lines 27–33 create a JMenuBar, a JMenu and a JMenuItem, add the JMenuItem to the JMenu, add the JMenu to the JMenuBar and set the JMenuBar for the application window. When the user selects the JMenuItem newFrame, the application creates and displays a new JInternalFrame object containing an image.

Line 35 assigns JDesktopPane (package javax.swing) variable theDesktop a new JDesktopPane object that will be used to manage the JInternalFrame child windows. Line 36 adds the JDesktopPane to the JFrame. By default, the JDesktopPane is added to the center of the content pane’s BorderLayout, so the JDesktopPane expands to fill the entire application window.

Lines 39–58 register an ActionListener to handle the event when the user selects the newFrame menu item. When the event occurs, method actionPerformed (lines 44–56) creates a JInternalFrame object in lines 47–48. The JInternalFrame constructor used here takes five arguments—a String for the title bar of the internal window, a boolean indicating whether the internal frame can be resized by the user, a boolean indicating whether the internal frame can be closed by the user, a boolean indicating whether the internal frame can be maximized by the user and a boolean indicating whether the internal frame can be minimized by the user. For each of the boolean arguments, a true value indicates that the operation should be allowed (as is the case here).

As with JFrames and JApplets, a JInternalFrame has a content pane to which GUI components can be attached. Line 50 (Fig. 25.11) creates an instance of our class MyJPanel (declared at lines 63–91) that is added to the JInternalFrame at line 51.

```
// Fig. 25.12: DesktopTest.java
// Demonstrating JDesktopPane.
import javax.swing.*;

public class DesktopTest
{
   public static void main( String[] args )
   {
      DesktopFrame desktopFrame = new DesktopFrame();
      desktopFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      desktopFrame.setSize( 600, 480 ); // set frame size
      desktopFrame.setVisible( true ); // display frame
   } // end main
} // end class DesktopTest
```

Fig. 25.12 | Test class for DesktopFrame. (Part 1 of 2).

![](img/7bdfb16b216e105fe58410de9f72b932_1062_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1062_1.png)

Fig. 25.12 | Test class for DesktopFrame. (Part 2 of 2).

Line 52 uses JInternalFrame method pack to set the size of the child window. Method pack uses the preferred sizes of the components to determine the window’s size. Class MyPanel declares method getPreferredSize (lines 86–90) to specify the panel’s preferred size for use by the pack method. Line 54 adds the JInternalFrame to the JDesktopPane, and line 55 displays the JInternalFrame.

Classes JInternalFrame and JDesktopPane provide many methods for managing child windows. See the JInternalFrame and JDesktopPane online API documentation for complete lists of these methods:

## 25.8 JTabbedPane

A JTabbedPane arranges GUI components into layers, of which only one is visible at a time. Users access each layer via a tab—similar to folders in a file cabinet. When the user clicks a tab, the appropriate layer is displayed. The tabs appear at the top by default but also can be positioned at the left, right or bottom of the JTabbedPane. Any component can be placed on a tab. If the component is a container, such as a panel, it can use any layout manager to lay out several components on the tab. Class JTabbedPane is a subclass of JComponent. The application in Figs. 25.13–25.14 creates one tabbed pane with three tabs. Each tab displays one of the JPanels—panel1, panel2 or panel3.

```
// Fig. 25.13: JTabbedPaneFrame.java
// Demonstrating JTabbedPane.
import java.awt.BorderLayout;
import java.awt.Color;
import javax.swing.JFrame;
import javax.swing.JTabbedPane;
import javax.swing.JLabel;
import javax.swing.JPanel;
import javax.swing.JButton;
import javax.swing.SwingConstants;

public class JTabbedPaneFrame extends JFrame
{
   // set up GUI
   public JTabbedPaneFrame()
   {
      super( "JTabbedPane Demo" );

      JTabbedPane tabbedPane = new JTabbedPane(); // create JTabbedPane

      // set up panel1 and add it to JTabbedPane
      JLabel label1 = new JLabel( "Panel one", SwingConstants.CENTER );
      JPanel panel1 = new JPanel(); // create first panel
      panel1.add( label1 ); // add label to panel
      tabbedPane.addTab( "Tab One", null, panel1, "First Panel" );

      // set up panel2 and add it to JTabbedPane
      JLabel label2 = new JLabel( "Panel two", SwingConstants.CENTER );
      JPanel panel2 = new JPanel(); // create second panel
      panel2.setBackground( Color.YELLOW ); // set background
      panel2.add( label2 ); // add label to panel
      tabbedPane.addTab( "Tab Two", null, panel2, "Second Panel" );

      // set up panel3 and add it to JTabbedPane
      JLabel label3 = new JLabel( "Panel three" );
      JPanel panel3 = new JPanel(); // create third panel
      panel3.setLayout( new BorderLayout() ); // use borderlayout
      panel3.add( new JButton( "North" ), BorderLayout.NORTH );
      panel3.add( new JButton( "West" ), BorderLayout.WEST );
      panel3.add( new JButton( "East" ), BorderLayout.EAST );
   }
}
```

Fig. 25.13 JTabbedPane used to organize GUI components. (Part 1 of 2).

```
41 panel3.add( new JButton( "South" ), BorderLayout.SOUTH );
42 panel3.add( label3, BorderLayout.CENTER );
43
44 tabbedPane.addTab( "Tab Three", null, panel3, "Third Pane" );
45
46 add( tabbedPane ); // add JTabbedPane to frame
47 } // end class JTabbedPaneFrame
```

Fig. 25.13 | JTabbedPane used to organize GUI components. (Part 2 of 2).

```
// Fig. 25.14: JTabbedPaneDemo.java
// Demonstrating JTabbedPane.

1 import javax.swing.JFrame;
2
3 public class JTabbedPaneDemo
4 {
5   public static void main( String[] args )
6   {
7     JTabbedPaneFrame tabbedPaneFrame = new JTabbedPaneFrame();
8     tabbedPaneFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
9     tabbedPaneFrame.setSize( 250, 200 ); // set frame size
10    tabbedPaneFrame.setVisible( true ); // display frame
11   } // end main
```

![](img/7bdfb16b216e105fe58410de9f72b932_1064_0.png)

Fig. 25.14 | Test class for JTabbedPaneFrame.

The constructor (lines 15–46) builds the GUI. Line 19 creates an empty JTabbedPane with default settings—that is, tabs across the top. If the tabs do not fit on one line, they’ll wrap to form additional lines of tabs. Next the constructor creates the JPanels panel1, panel2 and panel3 and their GUI components. As we set up each panel, we add it to tabbedPane using JTabbedPane method addTab with four arguments. The first argument is a String that specifies the title of the tab. The second argument is an Icon reference that specifies an icon to display on the tab. If the Icon is a null reference, no image is displayed. The third argument is a Component reference that represents the GUI component to display when the user clicks the tab. The last argument is a String that specifies the tool tip for the tab. For example, line 25 adds JPanel panel1 to tabbedPane with title “Tab One” and the tool tip “First Pane”. JPanels panel2 and panel3 are added to tabbedPane at lines 32 and 43. To view a tab, click it with the mouse or use the arrow keys to cycle through the tabs.

## 25.9 Layout Managers: BoxLayout and GridBagLayout

In Chapter 14, we introduced three layout managers—FlowLayout, BorderLayout and GridLayout. This section presents two additional layout managers (summarized in Fig. 25.15). We discuss them in the examples that follow. We also discuss the extremely flexible GroupLayout in Appendix I.

| Layout manager | Description |
| :--- | :--- |
| BoxLayout | A layout manager that allows GUI components to be arranged left-to-right or top-to-bottom in a container. Class Box declares a container with BoxLayout as its default layout manager and provides static methods to create a Box with a horizontal or vertical BoxLayout. |
| GridBagLayout | A layout manager similar to GridLayout, but the components can vary in size and can be added in any order. |

Fig. 25.15 | Additional layout managers.

### BoxLayout Layout Manager

The BoxLayout layout manager (in package javax.swing) arranges GUI components horizontally along a container's x-axis or vertically along its y-axis. The application in Figs. 25.16–25.17 demonstrates BoxLayout and the container class Box that uses BoxLayout as its default layout manager.

```
// Fig. 25.16: BoxLayoutFrame.java
// Demonstrating BoxLayout.
import java.awt.Dimension;
import javax.swing.JFrame;
import javax.swing.SwingUtilities;
import java.awt.Container;
import javax.swing.JButton;
import javax.swing.BoxLayout;
import javax.swing.JPanel;
import javax.swing.JTabbedPane;

public class BoxLayoutFrame extends JFrame
{
   // set up GUI
   public BoxLayoutFrame()
   {
      super( "Demonstrating BoxLayout" );

      // create Box containers with BoxLayout
      Box horizontal1 = Box.createHorizontalBox();
      Box vertical1 = Box.createVerticalBox();
      Box horizontal2 = Box.createHorizontalBox();
      Box vertical2 = Box.createVerticalBox();

      final int SIZE = 3; // number of buttons on each Box
```
