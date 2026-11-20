```
```java
// handle change in slider value
public void stateChanged( ChangeEvent e )
{
   myPanel.setDiameter( diameterSlider.getValue() );
} // end method stateChanged

} // end anonymous inner class
); // end call to addChangeListener

add( diameterSlider, BorderLayout.SOUTH ); // add slider to frame
add( myPanel, BorderLayout.CENTER ); // add panel to frame
} // end SliderFrame constructor
} // end class SliderFrame
```
```

Fig. 25.3 | JSlider value used to determine the diameter of a circle. (Part 2 of 2).

```
```java
// Fig. 25.4: SliderDemo.java
// Testing SliderDemo.

import javax.swing.JFrame;

public class SliderDemo
{
   public static void main( String[] args )
   {
      SliderFrame sliderFrame = new SliderFrame();
      sliderFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      sliderFrame.setSize( 220, 270 ); // set frame size
      sliderFrame.setVisible( true ); // display frame
   } // end main
} // end class SliderDemo
```
```

![](bbox=[0.26, 0.585, 0.735, 0.77])

Fig. 25.4 | Test class for SliderFrame.

Class OvalPanel (Fig. 25.2) contains a paintComponent method (lines 12–17) that draws a filled oval (a circle in this example), a setDiameter method (lines 20–25) that changes the circle’s diameter and repaints the OvalPanel, a getPreferredSize method (lines 28–31) that returns the preferred width and height of an OvalPanel and a getMinimumSize method (lines 34–37) that returns an OvalPanel’s minimum width and height. Section 24.3 introduced getPreferredSize and getMinimumSize, which are used by some layout managers to determine the size of a component.