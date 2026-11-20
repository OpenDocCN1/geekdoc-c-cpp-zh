```
47 add( imagesJComboBox ); // add combobox to JFrame
48
49 label = new JLabel( icons[ 0 ] ); // display first icon
50 add( label ); // add label to JFrame
51 } // end ComboBoxFrame constructor
52 } // end class ComboBoxFrame
```

Fig. 14.21 | JComboBox that displays a list of image names. (Part 2 of 2).

```
1 // Fig. 14.22: ComboBoxTest.java
2 // Testing ComboBoxFrame.
3
4 import javax.swing.JFrame;
5
6 public class ComboBoxTest
7 {
8 public static void main( String[] args )
9 {
10 ComboBoxFrame comboBoxFrame = new ComboBoxFrame();
11 comboBoxFrame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
12 comboBoxFrame.setSize( 350, 150 ); // set frame size
13 comboBoxFrame.setVisible( true ); // display frame
14 } // end main
15 } // end class ComboBoxTest
```

![](bbox=[0.15, 0.5, 0.85, 0.78])

Fig. 14.22 | Testing ComboBoxFrame.

At line 31, the constructor initializes a JComboBox object with the Strings in array names as the elements in the list. Each item in the list has an index. The first item is added at index 0, the next at index 1 and so forth. The first item added to a JComboBox appears as the currently selected item when the JComboBox is displayed. Other items are selected by clicking the JComboBox, then selecting an item from the list that appears.