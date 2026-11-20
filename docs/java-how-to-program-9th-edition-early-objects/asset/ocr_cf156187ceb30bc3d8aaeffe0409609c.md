```
61 // handle event when mouse enters area
62 public void mouseEntered( MouseEvent event )
63 {
64 statusBar.setText( String.format( "Mouse entered at [%d, %d]",
65 event.getX(), event.getY() ) );
66
67 mousePanel.setBackground( Color.GREEN );
68 } // end method mouseEntered
69
70 // handle event when mouse exits area
71 public void mouseExited( MouseEvent event )
72 {
73 statusBar.setText( "Mouse outside JPanel" );
74 mousePanel.setBackground( Color.WHITE );
75 } // end method mouseExited
76
77 // MouseMotionListener event handlers
78 // handle event when user drags mouse with button pressed
79 public void mouseDragged( MouseEvent event )
80 {
81 statusBar.setText( String.format( "Dragged at [%d, %d]",
82 event.getX(), event.getY() ) );
83
84 } // end method mouseDragged
85
86 // handle event when user moves mouse
87 public void mouseMoved( MouseEvent event )
88 {
89 statusBar.setText( String.format( "Moved at [%d, %d]",
90 event.getX(), event.getY() ) );
91 } // end method mouseMoved
92 } // end class MouseTrackerFrame
```

# Fig. 14.28 | Mouse event handling. (Part 3 of 3.)

Line 23 in Fig. 14.28 creates JPanel mousePanel. This JPanel’s mouse events will be tracked by the application. Line 24 sets mousePanel’s background color to white. When the user moves the mouse into the mousePanel, the application will change mousePanel’s background color to green. When the user moves the mouse out of the mousePanel, the application will change the background color back to white. Line 25 attaches mousePanel to the JFrame. As you learned in Section 14.5, you typically must specify the layout of the GUI components in a JFrame. In that section, we introduced the layout manager FlowLayout. Here we use the default layout of a JFrame’s content pane—BorderLayout. This layout manager arranges components into five regions: NORTH, SOUTH, EAST, WEST and CENTER. NORTH corresponds to the top of the container. This example uses the CENTER and SOUTH regions. Line 25 uses a two-argument version of method add to place mousePanel in the CENTER region. The BorderLayout automatically sizes the component in the CENTER to use all the space in the JFrame that is not occupied by components in the other regions. Section 14.18.2 discusses BorderLayout in more detail.

Lines 27–28 in the constructor declare JLabel statusBar and attach it to the JFrame’s SOUTH region. This JLabel occupies the width of the JFrame. The region’s height is determined by the JLabel.