object as a parameter. The easiest way to implement this interface is to use a Lambda expression to simply call a method that contains the code you want to run when the user selects a node.

Here’s an example of such a method; it simply sets the value of a label named showName to the value of the user object of the selected item:

```
public void treeChanged()
{
   Object o = tree1.getLastSelectedPathComponent();
   DefaultMutableTreeNode show;
   show = (DefaultMutableTreeNode) o;
   String title = (String) show.getUserObject();
   showName.setText(title);
}
```

Then you can install an instance of this class to listen for tree selection events with this statement:

```
tree1.addTreeSelectionListener(e -> treeChanged() );
```

The JTree class provides many other methods for retrieving the nodes that are selected. In addition, you can add listeners that listen for tree selection events that are generated when the user selects nodes. These events let you create applications that display data for the selected node immediately when the user selects a node. If you want to use these features, check out the API documentation for the JTree class.

# Looking at a complete program that uses a tree

Whew! That was a lot of information to digest. In this section, I put it all together.

Listing 4-1 shows the complete program that creates the frame shown in Figure 44. This program lets the user select a show from the tree and displays the title of the selected show in a label below the tree.

# Listing 4-1: The Spinoff Program

```
import javax.swing.*;
import java.awt.event.*;
import java.awt.tree.*;
import javax.swing.event.*;

public class SpinOffs extends JFrame
{
   public static void main(String [] args)
   {
      new SpinOffs();
   }
}
```