![](bbox=[0.146, 0.103, 0.856, 0.303])

# Fig. 18.16 | “Lo fractal” at level 2, with dashed lines from level 1 provided.

![](bbox=[0.146, 0.37, 0.856, 0.58])

# Fig. 18.17 | “Lo fractal” at level 2.

The application in Fig. 18.18 defines the user interface for drawing this fractal (shown at the end of Fig. 18.19). The interface consists of three buttons—one for the user to change the color of the fractal, one to increase the level of recursion and one to decrease the level of recursion. A JLabel keeps track of the current level of recursion, which is modified by calling method setLevel, to be discussed shortly. Lines 15–16 specify constants WIDTH and HEIGHT to be 400 and 480, respectively, for the size of the JFrame. The user triggers an ActionEvent by clicking the Color button. The event handler for this button is registered in lines 37–53. The method actionPerformed displays a JColorChooser. This dialog returns the selected Color object or blue (if the user presses Cancel or closes the dialog without pressing OK). Line 50 calls the setColor method in class FractalJPanel to update the color.

```
// Fig. 18.18: Fractal.java
// Fractal user interface.
import java.awt.Color;
import java.awt.FlowLayout;
import java.awt.event.ActionEvent;
```

# Fig. 18.18 | Fractal user interface. (Part 1 of 4.)