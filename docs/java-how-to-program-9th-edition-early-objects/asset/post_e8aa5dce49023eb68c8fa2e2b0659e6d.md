
MenuItem at a time and registers its ActionListener (line 38). Line 41 sets the initial background to white by invoking method setBackground.

```java
// Fig. 25.7: PopupFrame.java
// Demonstrating JPopupMenu.
import java.awt.Color;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import javax.swing.JFrame;
import javax.swing.JRadioButtonMenuItem;
import javax.swing.JPopupMenu;
import javax.swing.ButtonGroup;

public class PopupFrame extends JFrame
{
   private JRadioButtonMenuItem[] items; // holds items for colors
   private final Color[] colorValues = // colors to be used
      { Color.BLUE, Color.YELLOW, Color.RED }; // colors to be used
   private JPopupMenu popupMenu; // allows user to select color

   // no-argument constructor sets up GUI
   public PopupFrame()
   {
      super( "Using JPopupMenus" );

      ItemHandler handler = new ItemHandler(); // handler for menu items
      String[] colors = { "Blue", "Yellow", "Red" }; // array of colors

      ButtonGroup colorGroup = new ButtonGroup(); // manages color items
      popupMenu = new JPopupMenu(); // create pop-up menu
      items = new JRadioButtonMenuItem[ colors.length ]; // color items

      // construct menu item, add to pop-up menu, enable event handling
      for ( int count = 0; count < items.length; count++ )
      {
         items[ count ] = new JRadioButtonMenuItem( colors[ count ] );
         popupMenu.add( items[ count ] ); // add item to pop-up menu
         colorGroup.add( items[ count ] ); // add item to button group
         items[ count ].addActionListener( handler ); // add handler
      } // end for

      setBackground( Color.WHITE ); // set background to white

      // declare a MouseListener for the window to display pop-up menu
      addMouseListener(
         new MouseAdapter() // anonymous inner class
         {
            // handle mouse press event
            public void mousePressed( MouseEvent event )
            {
               checkForTriggerEvent( event ); // check for trigger
            } // end method mousePressed

            // handle mouse release event
            public void mouseReleased( MouseEvent event )
            {
               checkForTriggerEvent( event ); // check for trigger
            } // end method mouseReleased

            // determine whether event should trigger pop-up menu
            private void checkForTriggerEvent( MouseEvent event )
            {
               if ( event.isPopupTrigger() )
               {
                  popupMenu.show( event.getComponent(), event.getX(), event.getY() );
               } // end method checkForTriggerEvent

            } // end anonymous inner class
         } // end PopupMenu constructor
   }

   // private inner class to handle menu item events
   private class ItemHandler implements ActionListener
   {
      // process menu item selections
      public void actionPerformed( ActionEvent event )
      {
         // determine which menu item was selected
         for ( int i = 0; i < items.length; i++ )
         {
            if ( event.getSource() == items[ i ] )
            {
               getContentPane().setBackground( colorValues[ i ] );
               return;
            } // end if
         } // end for
      } // end method actionPerformed

   } // end private inner class ItemHandler
}
```

### Fig. 25.7 | JPopupMenu for selecting colors. (Part 2 of 2).

```java
// Fig. 25.8: PopupTest.java
// Testing PopupFrame.
import javax.swing.JFrame;

public class PopupTest
{
   public static void main( String[] args )
   {
      PopupFrame popupFrame = new PopupFrame(); // create PopupFrame
      popupFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      popupFrame.setSize( 300, 200 ); // set frame size
      popupFrame.setVisible( true ); // display frame
   } // end main
} // end class PopupTest
```

![](img/7bdfb16b216e105fe58410de9f72b932_1054_0.png)

## Fig. 25.8 Test class for PopupFrame. (Part 2 of 2.)

Lines 44–68 register a MouseListener to handle the mouse events of the application window. Methods mousePressed (lines 49–52) and mouseReleased (lines 55–58) check for the pop-up trigger event. Each method calls private utility method checkForTriggerEvent (lines 61–66) to determine whether the pop-up trigger event occurred. If it did, MouseEvent method isPopupTrigger returns true, and JPopupMenu method show displays the JPopupMenu. The first argument to method show specifies the origin component, whose position helps determine where the JPopupMenu will appear on the screen. The last two arguments are the x-y coordinates (measured from the origin component’s upper-left corner) at which the JPopupMenu is to appear.

> **Look-and-Feel Observation 25.9**
> Displaying a JPopupMenu for the pop-up trigger event of multiple GUI components requires registering mouse-event handlers for each of those GUI components.

## 25.6 Pluggable Look-and-Feel

A program that uses Java's AWT GUI components (package java.awt) takes on the look-and-feel of the platform on which the program executes. A Java application running on a Mac OS X looks like other Mac OS X applications. One running on Microsoft Windows looks like other Windows applications. One running on a Linux platform looks like other applications on that Linux platform. This is sometimes desirable, because it allows users of the application on each platform to use GUI components with which they're already familiar. However, it also introduces interesting portability issues.

> **Portability Tip 25.1**
> GUI components look different on different platforms and may require different amounts of space to display. This could change their layout and alignment.

> **Portability Tip 25.2**
> GUI components on different platforms have different default functionality (e.g., some platforms allow a button with the focus to be “pressed” with the space bar, and some don’t).

Swing's lightweight GUI components eliminate many of these issues by providing uniform functionality across platforms and by defining a uniform cross-platform look-and-feel. Recent versions of Java SE 6 and the upcoming Java SE 7 include the Nimbus look-and-feel that we discussed in Section 14.2. Earlier versions of Java used the metal look-and-feel, which is still the default. Swing also provides the flexibility to customize the look-and-feel to appear as a Microsoft Windows-style look-and-feel (only on Windows systems), a Motif-style (UNIX look-and-feel across all platforms) or a Macintosh look-and-feel (only on Mac systems).

Figures 25.9–25.10 demonstrate a way to change the look-and-feel of a Swing GUI. It creates several GUI components, so you can see the change in their look-and-feel at the same time. The output windows show the Metal, Nimbus, CDE/Motif, Windows and Windows Classic look-and-feels that are available on Windows systems. The installed look-and-feels will vary by platform.

```java
// Fig. 25.9: LookAndFeelFrame.java
// Changing the look-and-feel.

import java.awt.GridLayout;
import java.awt.BorderLayout;
import java.awt.event.ItemListener;
import java.awt.event.ItemEvent;
import javax.swing.JFrame;
import javax.swing.UIManager;
import javax.swing.JRadioButton;
import javax.swing.ButtonGroup;
import javax.swing.JLabel;
import javax.swing.JButton;
import javax.swing.JComboBox;
import javax.swing.JPanel;
import javax.swing.SwingConstants;
import javax.swing.SwingUtilities;

public class LookAndFeelFrame extends JFrame
{
   private UIManager.LookAndFeelInfo[] looks; // look and feels
   private String[] lookNames; // names of look and feels
   private JRadioButton[] radio; // radio buttons to select look-and-feel
   private ButtonGroup group; // group for radio buttons
   private JButton button; // displays look of button
   private JLabel label; // displays look of label
   private JComboBox comboBox; // displays look of combo box

   // set up GUI
   public LookAndFeelFrame()
   {
```

### Fig. 25.9 | Look-and-feel of a Swing-based GUI. (Part 1 of 3.)
