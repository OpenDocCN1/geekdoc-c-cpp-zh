```
```java
58         System.out.print( data[ index ] + " " ); // indicate swap
59
60         // finish outputting array
61         for ( int i = index + 1; i < data.length; i++ )
62             System.out.print( data[ i ] + " " );
63
64         System.out.print( "\n" ); // for alignment
65
66         // indicate amount of array that is sorted
67         for ( int j = 0; j < pass; j++ )
68             System.out.print( "-- " );
69         System.out.print( "\n" ); // add endline
70
71     } // end method printPass
72
73     // method to output values in array
74     public String toString()
75     {
76         return Arrays.toString( data );
77     } // end method toString
78 } // end class SelectionSort
```
```

**Fig. 19.6** | Class that creates an array filled with random integers. Provides a method to sort the array with selection sort. (Part 3 of 3.)

Lines 23–40 declare the sort method. Line 25 declares the variable smallest, which will store the index of the smallest element in the remaining array. Lines 28–39 loop data.length - 1 times. Line 30 initializes the index of the smallest element to the current item. Lines 33–35 loop over the remaining elements in the array. For each of these elements, line 34 compares its value to the value of the smallest element. If the current element is smaller than the smallest element, line 35 assigns the current element’s index to smallest. When this loop finishes, smallest will contain the index of the smallest element in the remaining array. Line 36 calls method swap (lines 43–48) to place the smallest remaining element in the next ordered spot in the array.

Line 9 of Fig. 19.7 creates a SelectionSort object with 10 elements. Line 12 outputs the unsorted object. Line 14 calls method sort (lines 22–39 of Fig. 19.6), which sorts the elements using selection sort. Then lines 16–17 output the sorted object. The output uses dashes (lines 67–68) to indicate the portion of the array that is sorted after each pass. An asterisk is placed next to the position of the element that was swapped with the smallest element on that pass. On each pass, the element next to the asterisk (specified at line 58) and the element above the rightmost set of dashes were swapped.

```
```java
1 // Fig. 19.7: SelectionSortTest.java
2 // Testing the selection sort class.
3
4 public class SelectionSortTest
5 {
```
```

**Fig. 19.7** | Testing the selection sort class. (Part 1 of 2.)