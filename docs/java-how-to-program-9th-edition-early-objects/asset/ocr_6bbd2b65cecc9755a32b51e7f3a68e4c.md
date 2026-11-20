```
```java
51   checkForTriggerEvent( event ); // check for trigger
52   } // end method mousePressed
53
54   // handle mouse release event
55   public void mouseReleased( MouseEvent event )
56   {
57     checkForTriggerEvent( event ); // check for trigger
58     } // end method mouseReleased
59
60   // determine whether event should trigger pop-up menu
61   private void checkForTriggerEvent( MouseEvent event )
62   {
63     if ( event.isPopupTrigger() )
64     {
65       popupMenu.show( event.getComponent(), event.getX(), event.getY() );
66     } // end method checkForTriggerEvent
67
68   } // end anonymous inner class
69   } // end PopupMenu constructor
70
71   // private inner class to handle menu item events
72   private class ItemHandler implements ActionListener
73   {
74     // process menu item selections
75     public void actionPerformed( ActionEvent event )
76     {
77       // determine which menu item was selected
78       for ( int i = 0; i < items.length; i++ )
79       {
80         if ( event.getSource() == items[ i ] )
81         {
82           getContentPane().setBackground( colorValues[ i ] );
83           return;
84         } // end if
85       } // end for
86     } // end method actionPerformed
87
88   } // end private inner class ItemHandler
```
```

Fig. 25.7 | JPopupMenu for selecting colors. (Part 2 of 2).

```
```java
1   // Fig. 25.8: PopupTest.java
2   // Testing PopupFrame.
3   import javax.swing.JFrame;
4
5   public class PopupTest
6   {
7     public static void main( String[] args )
8     {
9       PopupFrame popupFrame = new PopupFrame(); // create PopupFrame
10      popupFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
```
```

Fig. 25.8 | Test class for PopupFrame. (Part 1 of 2).