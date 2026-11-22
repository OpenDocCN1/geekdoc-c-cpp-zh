![](bbox=[0.34, 0.15, 0.72, 0.25])

# Figure 1: Executing the DemoFrame Class

Figure 1 shows that the program is compiled and runs successfully, which means that the frame window is created successfully. However, the question is, if the window has been successfully created, then why are you not able to view it? The answer is provided in the next section.

# Hiding and Showing the Frame Window

In the previous section, you created a frame window, but did not view it. The reason for this is that you did not use the method required to display the frame window. You have to use the setVisible() method to display or hide a frame window. If the setVisible() method is set to true, then the frame window is visible; otherwise, it is hidden. Listing 2 shows use of the setVisible() method to display the frame window (you can find the DemoFrame1.java file on the CD in the code\\Appendix A folder):

+   Listing 2: Program to Display a Frame Window

```
import java.awt.*;
class DemoFrame1 extends Frame
{
    public static void main (String args [])
    {
        DemoFrame1 f = new DemoFrame1();
        f.setSize (300,300);
        f.setVisible (true); // making the window visible
    }
}
```

Listing 2 is similar to Listing 1, except for the class, which has been changed from DemoFrame to DemoFrame1 and includes the setVisible() method to display the frame window. When you compile and execute the DemoFrame1 class, the output appears, as shown in Figure 2:

![](bbox=[0.44, 0.69, 0.62, 0.83])

# Figure 2: Displaying a Blank Frame Window