
searching for elements, sorting elements and more. Before choosing a collection, review the online documentation for the collection category you’re considering (Set, List, Map, Queue, etc.), then choose the implementation that best meets your application’s needs. Chapter 19, Searching, Sorting and Big O, discusses a means for describing how hard an algorithm works to perform its task—based on the number of data items to be processed. After reading Chapter 19, you’ll better understand each collection’s performance characteristics as described in the online documentation.

## 16.3 Type-Wrapper Classes

Each primitive type (listed in Appendix D) has a corresponding type-wrapper class (in package java.lang). These classes are called Boolean, Byte, Character, Double, Float, Integer, Long and Short. These enable you to manipulate primitive-type values as objects. This is important, because the data structures that we reuse or develop in Chapters 16–21 manipulate and share objects—they cannot manipulate variables of primitive types. However, they can manipulate objects of the type-wrapper classes, because every class ultimately derives from Object.

Each of the numeric type-wrapper classes—Byte, Short, Integer, Long, Float and Double—extends class Number. Also, the type-wrapper classes are final classes, so you cannot extend them. Primitive types do not have methods, so the methods related to a primitive type are located in the corresponding type-wrapper class (e.g., method parseInt, which converts a String to an int value, is located in class Integer).

## 16.4 Autoboxing and Auto-Unboxing

Java provides boxing and unboxing conversions that automatically convert between primitive-type values and type-wrapper objects. A boxing conversion converts a value of a primitive type to an object of the corresponding type-wrapper class. An unboxing conversion converts an object of a type-wrapper class to a value of the corresponding primitive type. These conversions—called autoboxing and auto-unboxing—are performed automatically. Consider the following statements:

```
Integer[] integerArray = new Integer[5]; // create IntegerArray
integerArray[0] = 10; // assign Integer 10 to integerArray[0]
int value = integerArray[0]; // get int value of Integer
```

In this case, autoboxing occurs when assigning an int value (10) to IntegerArray[0], because IntegerArray stores references to Integer objects, not int values. Auto-unboxing occurs when assigning IntegerArray[0] to int variable value, because variable value stores an int value, not a reference to an Integer object. Boxing conversions also occur in conditions, which can evaluate to primitive boolean values or Boolean objects. Many of the examples in Chapters 16–21 use these conversions to store primitive values in and retrieve them from data structures.

## 16.5 Interface Collection and Class Collections

Interface Collection contains bulk operations (i.e., operations performed on an entire collection) for operations such as adding, clearing and comparing objects (or elements) in a collection. A Collection can also be converted to an array. In addition, interface Collection provides a method that returns an Iterator object, which allows a program to walk through the collection and remove elements from it during the iteration. We discuss class Iterator in Section 16.6.1. Other methods of interface Collection enable a program to determine a collection’s size and whether a collection is empty.

**Software Engineering Observation 16.1** Collection is used commonly as a parameter type in methods to allow polymorphic processing of all objects that implement interface Collection.

**Software Engineering Observation 16.2** Most collection implementations provide a constructor that takes a Collection argument, thereby allowing a new collection to be constructed containing the elements of the specified collection.

Class Collections provides static convenience methods that search, sort and perform other operations on collections. Section 16.7 discusses Collections methods in detail. We also cover Collections’ wrapper methods that enable you to treat a collection as a synchronized collection (Section 16.11) or an unmodifiable collection (Section 16.12). Synchronized collections are for use with multithreading (discussed in Chapter 23), which enables programs to perform operations in parallel. When two or more threads of a program share a collection, problems might occur. As an analogy, consider a traffic intersection. If all cars were allowed to access the intersection at the same time, collisions might occur. For this reason, traffic lights are provided to control access to the intersection. Similarly, we can synchronize access to a collection to ensure that only one thread manipulates the collection at a time. The synchronization wrapper methods of class Collections return synchronized versions of collections that can be shared among threads in a program. Chapter 23 also discusses some classes from the java.util.concurrent package, which provides more robust collections for use in multithreaded applications. Unmodifiable collections are useful when collections of a class need to view a collection’s elements, but they should not be allowed to modify the collection by adding and removing elements.

## 16.6 Lists

A List (sometimes called a sequence) is a Collection of elements in sequence that can contain duplicate elements. Like array indices, List indices are zero based (i.e., the first element’s index is zero). In addition to the methods inherited from Collection, List provides methods for manipulating elements via their indices, manipulating a specified range of elements, searching for elements and obtaining a ListIterator to access the elements.

Interface List is implemented by several classes, including ArrayList and LinkedList. Autoboxing occurs when you add primitive-type values to objects of these classes, because they store only references to objects. Class ArrayList is a resizable-array implementation of List. Inserting an element between existing elements of an ArrayList is an inefficient operation—all elements after the new one must be moved out of the way, which could be an expensive operation in a collection with a large number of elements. A LinkedList enables efficient insertion (or removal) of elements in the middle of a collection, but is much less efficient than an ArrayList for jumping to a specific element in the collection. We discuss the architecture of linked lists in Chapter 21.

The following two subsections demonstrate the List and Collection capabilities. Section 16.6.1 removes elements from an ArrayList with an Iterator. Section 16.6.2 uses ListIterator and several List- and LinkedList-specific methods.

### 16.6.1 ArrayList and Iterator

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
System.out.println("ArrayList :");

for (int count = 0; count < list.size(); count++) {
System.out.printf("%s ", list.get(count));
}

// remove from list the colors contained in removeList
removeColors(list, removeList);

// output list contents
System.out.printf("%s\nArrayList after calling removeColors:%s\n");

for (String color : list) {
System.out.printf("%s ", color);
}
}
}
```
