# Creating a ClickMe Program

To see how all these elements work together in a complete program, Figure 2-1 shows three incarnations of a frame created by a program called ClickMe. This program displays a frame with a single button that initially says Click Me! When the user clicks the button, the button text changes to I’ve been clicked! (as shown in the second frame). Then, if the user clicks the button again, the text changes to I’ve been clicked 2 times! (as shown in the third frame). Thereafter, the count increases each time the button is clicked. Listing 2-1 shows the complete code for this program.

![](bbox=[0.23, 0.33, 0.57, 0.63])

Figure 2-1: The ClickMe program in action.

# Listing 2-1: The ClickMe Program

```
import java.swing.*;
import java.awt.event.*;

public class ClickMe
extends JFrame implements ActionListener
{
    public static void main(String [] args)
    {
        new ClickMe();
    }

    private JButton button1;

    public ClickMe()
    {
        this.setSize(300,150);
```