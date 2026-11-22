| Constructor | Description |
|---|---|
| Frame() | Creates a frame window without a title. |
| Frame(String str) | Creates a frame window with a specified title. |

Table 5 lists the noteworthy methods of the Frame class:

| Method | Description |
|---|---|
| String getTitle() | Returns the title of a frame window. |
| boolean isResizable() | Returns true if a frame window is resizable; otherwise, the method returns false. By default, all frame windows are resizable. |
| void setSize(int w, int h) | Specifies the new size for a frame window according to the parameters passed on it. |
| void remove(MenuComponent m) | Removes the specified menu component from a frame window. |
| void setMenuBar(MenuBar m) | Sets the menu bar for a frame window. |
| void setResizable(boolean resize) | Sets the value to true or false as per the resize parameter. If the parameter is set to true, then the frame window can be resized by the user; otherwise, it cannot. |
| void setTitle(String str) | Sets the title for a frame window. |
| void setVisible(boolean vb) | Sets the value to true or false according to the vb parameter. If the vb parameter is set to true, then the frame window is visible; otherwise, it is not. |

Listing 1 shows the creation of a frame window in the DemoFrame.java file (you can find the DemoFrame.java file on the CD in the codeAppendix A folder):

+   Listing 1: Creating a Frame Window

```
import java.awt.*;
class DemoFrame extends Frame
{
   public static void main (String args[]) {
      DemoFrame f = new DemoFrame();
      f.setSize (300,300);
   }
}
```

In Listing 1, the java.awt package is imported first to use its classes and methods and then the DemoFrame class is created, which extends the Frame class to use its functionality. In the main() method, you create an object of the DemoFrame class and also set the size of the frame window by using the setSize() method. Figure 1 shows the output of Listing 1: