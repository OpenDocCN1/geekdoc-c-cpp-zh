The following two subsections demonstrate the List and Collection capabilities. Section 16.6.1 removes elements from an ArrayList with an Iterator. Section 16.6.2 uses ListIterator and several List- and LinkedList-specific methods.

# 16.6.1 ArrayList and Iterator

Figure 16.2 uses an ArrayList (introduced in Section 7.16) to demonstrate several capabilities of interface Collection. The program places two Color arrays in ArrayLists and uses an Iterator to remove elements in the second ArrayList collection from the first.

```
// Fig. 16.2: CollectionTest.java
// Collection interface demonstrated via an ArrayList object.
import java.util.List;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Iterator;

public class CollectionTest {
public static void main(String[] args) {
// add elements in colors array to list
String[] colors = {"MAGENTA", "RED", "WHITE", "BLUE", "CYAN"};
List<String> list = new ArrayList<String>();

for (String color : colors) {
list.add(color); // adds color to end of list
}

// add elements in removeColors array to removeList
String[] removeColors = {"RED", "WHITE", "BLUE"};
List<String> removeList = new ArrayList<String>();

for (String color : removeColors) {
removeList.add(color);
}

// output list contents
System.out.printIn("ArrayList :");

for (int count = 0; count < list.size(); count++) {
System.out.printf("%s ", list.get(count));
}

// remove from list the colors contained in removeList
removeColors(list, removeList);

// output list contents
System.out.printF("%s\nArrayList after calling removeColors:%s\n");

for (String color : list) {
System.out.printf("%s ", color);
}
}
}
```