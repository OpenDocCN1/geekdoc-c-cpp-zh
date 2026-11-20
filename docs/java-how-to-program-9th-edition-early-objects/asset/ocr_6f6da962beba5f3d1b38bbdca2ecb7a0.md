```
78 return remainingElements(0, data.length - 1);
79 } // end method toString
80 } // end class BinaryArray
```

# Fig. 19.4 | Class that contains an array of random integers and a method that uses binary search to find an integer. (Part 3 of 3).

Lines 25–56 declare method binarySearch. The search key is passed into parameter searchElement (line 25). Lines 27–29 calculate the low end index, high end index and middle index of the portion that the program is currently searching. At the beginning of the method, the low end is 0, the high end is the length of the array minus 1 and the middle is the average of these two values. Line 30 initializes the location of the element to -1—the value that will be returned if the element is not found. Lines 32–53 loop until low is greater than high (this occurs when the element is not found) or Location does not equal -1 (indicating that the search key was found). Line 43 tests whether the value in the middle element is equal to searchElement. If this is true, line 44 assigns middle to location. Then the loop terminates and location is returned to the caller. Each iteration of the loop tests a single value (line 43) and eliminates half of the remaining values in the array (line 48 or 50).

Figure 19.5 performs a binary search using the search key the user enters to determine whether it matches an element in the array. The first line of output from this program is the array of ints, in increasing order. When the user instructs the program to search for 23, the program first tests the middle element, which is 42 (as indicated by *). The search key is less than 42, so the program eliminates the second half of the array and tests the middle element from the first half. The search key is smaller than 34, so the program eliminates the second half of the array, leaving only three elements. Finally, the program checks 23 (which matches the search key) and returns the index 1.

```
1 // Fig. 19.5: BinarySearchTest.java
2 // Use binary search to locate an item in an array.
3
4 import java.util.Scanner;
5
6 public class BinarySearchTest
7 {
8 public static void main( String[] args )
9 {
10 // create Scanner object to input data
11 Scanner input = new Scanner( System.in );
12
13 int searchInt; // search key
14 int position; // location of search key in array
15
16 // create array and output it
17 BinaryArray searchArray = new BinaryArray( 15 );
18 System.out.println( searchArray );
```

# Fig. 19.5 | Use binary search to locate an item in an array (* in the output marks the middle element). (Part 1 of 3).