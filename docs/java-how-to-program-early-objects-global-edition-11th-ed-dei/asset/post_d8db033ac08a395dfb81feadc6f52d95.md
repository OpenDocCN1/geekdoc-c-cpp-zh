
ward). `ListIterator` is also a generic class. In this example, the `ListIterator` references `String` objects, because method `listIterator` is called on a `List` of `String`s. Line 55 calls method `hasNext` to determine whether the `List` contains another element. Line 56 gets the next `String` in the `List`. Line 57 calls `String` method `toUpperCase` to get an uppercase version of the `String` and calls `ListIterator` method `set` to replace the current `String` to which `iterator` refers with the `String` returned by method `toUpperCase`. Like method `toUpperCase`, `String` method `toLowerCase` returns a lowercase version of the `String`.

### Method removeItems

Method `removeItems` (lines 62–65) removes a range of items from the list. Line 64 calls `List` method `subList` to obtain a portion of the `List` (called a sublist). This is called a range-view method, which enables the program to view a portion of the list. The sublist is simply a view into the list on which sublist is called. Method subList takes as arguments the beginning and ending index for the sublist. The ending index is *not* part of the range of the sublist. In this example, line 35 passes 4 for the beginning index and 7 for the ending index to subList. The sublist returned is the set of elements with indices 4 through 6. Next, the program calls `List` method `clear` on the sublist to remove the elements of the sublist from the `List`. Any changes made to a sublist are also made to the original `List`.

### Method printReversedList

Method `printReversedList` (lines 68–77) prints the list backward. Line 69 calls `List` method `listIterator` with the starting position as an argument (in our case, the last element in the list) to get a *bidirectional iterator* for the list. `List` method `size` returns the number of items in the `List`. The while condition (line 74) calls `ListIterator`'s `hasPrevious` method to determine whether there are more elements while traversing the list backward. Line 75 calls `ListIterator`'s `previous` method to get the previous element from the list and outputs it to the standard output stream.

### View into Collections and Arrays Method asList

View into Collections and Arrays Method asList. Class `Arrays` provides static method `asList` to *view* an array (sometimes called the backing array) as a `List` collection. A `List` view allows you to manipulate the array as if it were a list. This is useful for adding the elements in an array to a collection and for sorting array elements. The next example demonstrates how to create a `LinkedList` with a `List` view of an array, because we cannot pass the array to a `LinkedList` constructor. Sorting array elements with a `List` view is demonstrated in Fig. 16.7. Any modifications made through the `List` view change the array, and any modifications made to the array change the `List` view. The only operation permitted on the view returned by `asList` is `set`, which changes the value of the view and the backing array. Any other attempts to change the view (such as adding or removing elements) result in an `UnsupportedOperationException`.

### Viewing Arrays as Lists and Converting Lists to Arrays

Figure 16.24 uses `Arrays` method `asList` to view an array as a `List` and uses `List` method `toArray` to get an array from a `LinkedList` collection. The program calls method `asList` to create a `List` view of an array, which is used to initialize a `LinkedList` object, then adds a series of `String`s to the `LinkedList` and calls method `toArray` to obtain an array containing references to the `String`s.

```
// Fig. 16.4: UsingToArray.java
// Viewing arrays as Lists and converting Lists to arrays.
import java.util.LinkedList;
import java.util.Arrays;

public class UsingToArray {
   public static void main(String[] args) {
      String[] colors = { "black", "blue", "yellow" };
      LinkedList<String> links = new LinkedList<>(Arrays.asList(colors));

      links.addLast("red"); // add to last item
      links.add("pink"); // add to the end
      links.add(3, "green"); // add at 3rd index
      links.addFirst("cyan"); // add as first item

      // get LinkedList elements as an array
      colors = links.toArray(new String[links.size()]);

      System.out.println("colors: ");

      for (String color : colors) {
         System.out.println(color);
      }
   }
}

```

```
colors:
cyan
black
blue
yellow
green
red
pink
```

Fig. 16.4 | Viewing arrays as Lists and converting Lists to arrays.

Line 9 constructs a LinkedList of Strings containing the elements of array colors. Arrays method asList returns a List view of the array, then uses that to initialize the LinkedList with its constructor that receives a Collection as an argument (a List is a Collection). Line 11 calls LinkedList method addLast to add "red" to the end of links. Lines 12–13 call LinkedList method add to add "pink" as the last element and "green" as the element at index 3 (i.e., the fourth element). Method addLast works identically to the single-argument add method. Line 14 calls LinkedList method addFirst to add "cyan" as the new first item in the LinkedList. The add operations are permitted because they operate on the LinkedList object, not the view returned by asList. [Note: When "cyan" is added as the first element, "green" becomes the fifth element in the LinkedList.]

Line 17 calls interface List's toArray method to get a String array from links. The array is a copy of the list's elements—modifying the array's contents does not modify the list. The array passed to method toArray is of the type that you'd like method toArray to return. If the number of elements in that array is greater than or equal to the number of elements in the LinkedList, toArray copies the list's elements into its array argument and returns that array. If the LinkedList has more elements than the number of elements in the array passed to toArray, toArray allocates a new array of the same type it receives as an argument, copies the list's elements into the new array and returns the new array.

> **Common Programming Error 16.2**
> Passing an array that contains data as toArray's argument can cause logic errors. If the array's number of elements is smaller than the number of elements in the list on which toArray is called, a new array is allocated to store the list's elements—without preserving the array argument's elements. If the array's number of elements is greater than the number of elements in the list, the array's elements (starting at index zero) are overwritten with the list's elements. The first element of the remainder of the array is set to null to indicate the end of the list.

## 16.7 Collections Methods

Class Collections provides several high-performance algorithms for manipulating collection elements. The algorithms (Fig. 16.5) are implemented as static methods. The methods sort, binarySearch, reverse, shuffle, fill and copy operate on Lists. Methods min, max, addAll, frequency and disjoint operate on Collections.

> **Software Engineering Observation 16.4**
> The collections framework methods are polymorphic. That is, each can operate on objects that implement specific interfaces, regardless of the underlying implementations.

| Method | Description |
| :--- | :--- |
| sort | Sorts the elements of a List. |
| binarySearch | Locates an object in a List, using the efficient binary search algorithm which we introduced in Section 7.15 and discuss in detail in Section 19.4. |
| reverse | Reverses the elements of a List. |
| shuffle | Randomly orders a List's elements. |
| fill | Sets every List element to refer to a specified object. |
| copy | Copies references from one List into another. |
| min | Returns the smallest element in a Collection. |
| max | Returns the largest element in a Collection. |
| addAll | Appends all elements in an array to a Collection. |
| frequency | Calculates how many collection elements are equal to the specified element. |
| disjoint | Determines whether two collections have no elements in common. |

Fig. 16.5 | Some Collections methods.

### 16.7.1 Method sort

Method sort sorts the elements of a List. The elements' type must implement interface Comparable. The order is determined by the natural order of the elements' type as implemented by a compareTo method. For example, the natural order for numeric values is as-
