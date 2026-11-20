```
// indicate when mouse pointer exits applet area
public void mouseExited( MouseEvent event )
{
   showStatus( "Pointer outside applet" );
   } // end method mouseExited
} // end inner class
} // end class to addMouseListener

addMouseMotionListener(
   new MouseMotionAdapter() // anonymous inner class
   {
      // determine icon over which mouse appears
      public void mouseMoved( MouseEvent event )
      {
         showStatus( translateLocation(
            event.getX(), event.getY() ) );
         } // end method mouseMoved
      } // end anonymous inner class
   ); // end call to addMouseMotionListener

mapImage = new ImageIcon( "icons.png" ); // get image
} // end method init

// display mapImage
public void paint( Graphics g )
{
   super.paint( g );
   mapImage.paintIcon( this, g, 0, 0 );
} // end method paint

// return tip caption based on mouse coordinates
public String translateLocation( int x, int y )
{
   // if coordinates outside image, return immediately
   if ( x >= mapImage.getIconWidth() || y >= mapImage.getIconHeight() )
      return "";

   // determine icon number (0 - 6)
   double iconWidth = ( double ) mapImage.getIconWidth() / 7.0;
   int iconNumber = ( int ) ( ( double ) x / iconWidth );

   return captions[ iconNumber ]; // return appropriate icon caption
} // end method translateLocation
} // end class ImageMap
```

![](bbox=[0.25, 0.8, 0.75, 0.91])

Fig. 24.7 | Image map. (Part 2 of 3.)