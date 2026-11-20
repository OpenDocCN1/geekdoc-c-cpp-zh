
```java
// fill array with random ints in range 10-99
for ( int i = 0; i < size; i++ )
   data[ i ] = 10 + generator.nextInt( 90 );
// end LinearArray constructor

// perform a linear search on the data
public int linearSearch( int searchKey )
{
   // loop through array sequentially
   for ( int index = 0; index < data.length; index++ )
      if ( data[ index ] == searchKey )
         return index; // return index of integer

   return -1; // integer was not found
} // end method linearSearch

// method to output values in array
public String toString()
{
   return Arrays.toString( data );
} // end method toString
} // end class LinearArray
```

Fig. 19.2 | Class that contains an array of random integers and a method that will search that array sequentially. (Part 2 of 2)

Lines 23–31 perform the linear search. The search key is passed to parameter searchKey. Lines 26–28 loop through the elements in the array. Line 27 compares each with searchKey. If the values are equal, line 28 returns the index of the element. If the loop ends without finding the value, line 30 returns -1. Lines 34–37 declare method toString, which uses Arrays static method toString to return a String representation of the array.

Figure 19.3 creates a LinearArray object containing an array of 10 ints (line 16) and allows the user to search the array. Lines 20–22 prompt the user for and store the search key. The array holds ints from 10–99 (line 19 of Fig. 19.2). Line 28 calls method linearSearch to determine whether searchInt is in the array. If it’s not, linearSearch returns -1 and the program notifies the user (lines 31–32). If searchInt is in the array, linearSearch returns the position of the element, which the program outputs in lines 34–35. Lines 38–40 retrieve the next integer from the user.

```
11 int searchInt; // search key
12 int position; // location of search key in array
13 
14 // create array and output it
15 LinearArray searchArray = new LinearArray( 10 );
16 System.out.println( searchArray + "\n" ); // print array
17 
18 // get input from user
19 System.out.print(
20 "Please enter an integer value (-1 to quit): " );
21 searchInt = input.nextInt(); // read first int from user
22 
23 // repeatedly input an integer; -1 terminates the program
24 while ( searchInt != -1 )
25 {
26 // perform linear search
27 position = searchArray.linearSearch( searchInt );
28 
29 if ( position == -1 ) // integer was not found
30 System.out.println( "The integer " + searchInt +
31 " was not found.\n" );
32 else // integer was found
33 System.out.println( "The integer " + searchInt +
34 " was found in position " + position + ".\n" );
35 
36 // get input from user
37 System.out.print(
38 "Please enter an integer value (-1 to quit): " );
39 searchInt = input.nextInt(); // read next int from user
40 } // end while
41 } // end main
42 } // end class LinearSearchTest
```

[59, 97, 34, 90, 79, 56, 24, 51, 30, 69]
Please enter an integer value (-1 to quit): 79
The integer 79 was found in position 4.
Please enter an integer value (-1 to quit): 61
The integer 61 was not found.
Please enter an integer value (-1 to quit): 51
The integer 51 was found in position 7.
Please enter an integer value (-1 to quit): -1

Fig. 19.3 Sequentially searching an array for an item. (Part 2 of 2)

## Efficiency of Linear Search

Searching algorithms all accomplish the same goal—finding an element that matches a given search key, if such an element does, in fact, exist. There are, however, a number of things that differentiate search algorithms from one another. The major difference is the amount of effort they require to complete the search. One way to describe this effort is with Big O notation, which indicates the worst-case run time for an algorithm—that is, how hard an algorithm may have to work to solve a problem. For searching and sorting algorithms, this depends particularly on how many data elements there are.

### O(1) Algorithms

Suppose an algorithm is designed to test whether the first element of an array is equal to the second. If the array has 10 elements, this algorithm requires one comparison. If the array has 1000 elements, it still requires one comparison. In fact, the algorithm is completely independent of the number of elements in the array. This algorithm is said to have a constant run time, which is represented in Big O notation as O(1). An algorithm that is O(1) does not necessarily require only one comparison. O(1) just means that the number of comparisons is constant—it does not grow as the size of the array increases. An algorithm that tests whether the first element of an array is equal to any of the next three elements is still O(1) even though it requires three comparisons.

### O(n) Algorithms

An algorithm that tests whether the first array element is equal to any of the other array elements will require at most n - 1 comparisons, where n is the number of array elements. If the array has 10 elements, this algorithm requires up to nine comparisons. If the array has 1000 elements, it requires up to 999 comparisons. As n grows larger, the n part of the expression "dominates," and subtracting one becomes inconsequential. Big O is designed to highlight these dominant terms and ignore terms that become unimportant as n grows. For this reason, an algorithm that requires a total of n - 1 comparisons (such as the one we described earlier) is said to be O(n). An O(n) algorithm is referred to as having a linear run time. O(n) is often pronounced "on the order of n" or simply "order n."

### O(n²) Algorithms

Now suppose you have an algorithm that tests whether any element of an array is duplicated elsewhere in the array. The first element must be compared with every other element in the array. The second element must be compared with every other element except the first (it was already compared to the first). The third element must be compared with every other element except the first two. In the end, this algorithm will end up making (n - 1) + (n - 2) + ... + 2 + 1 or n²/2 - n/2 comparisons. As n increases, the n² term dominates and the n term becomes inconsequential. Again, Big O notation highlights the n² term, leaving n²/2. But, as we'll soon see, constant factors are omitted in Big O notation.

Big O is concerned with how an algorithm's run time grows in relation to the number of items processed. Suppose an algorithm requires n² comparisons. With four elements, the algorithm requires 16 comparisons, with eight elements, 64 comparisons. With this algorithm, doubling the number of elements quadruples the number of comparisons. Consider a similar algorithm requiring n²/2 comparisons. With four elements, the algorithm requires eight comparisons, with eight elements, 32 comparisons. Again, doubling the number of elements quadruples the number of comparisons. Both of these algorithms grow as the square of n, so Big O ignores the constant and both algorithms are considered to be O(n²), which is referred to as quadratic run time and pronounced "on the order of n-squared" or more simply "order n-squared."

When n is small, O(n²) algorithms (running on today's computers) will not noticeably affect performance. But as n grows, you'll start to notice the performance degradation. An O(n²) algorithm running on a million-element array would require a trillion "operations" (where each could actually require several machine instructions to execute). This could take several hours. A billion-element array would require a quintillion operations, a number so large that the algorithm could take decades! O(n²) algorithms, unfortunately, are easy to write, as you'll see in this chapter. You'll also see algorithms with more favorable Big O measures. These efficient algorithms often take a bit more cleverness and work to create, but their superior performance can be well worth the extra effort, especially as n gets large and as algorithms are combined into larger programs.

### Big O of the Linear Search

The linear search algorithm runs in O(n) time. The worst case in this algorithm is that every element must be checked to determine whether the search item exists in the array. If the size of the array is doubled, the number of comparisons that the algorithm must perform is also doubled. Linear search can provide outstanding performance if the element matching the search key happens to be at or near the front of the array. But we seek algorithms that perform well, on average, across all searches, including those where the element matching the search key is near the end of the array. Linear search is easy to program, but it can be slow compared to other search algorithms. If a program needs to perform many searches on large arrays, it's better to implement a more efficient algorithm, such as the binary search, which we present next.

![](img/7bdfb16b216e105fe58410de9f72b932_841_0.png)

## 19.2.2 Binary Search

The binary search algorithm is more efficient than linear search, but it requires that the array be sorted. The first iteration of this algorithm tests the middle element in the array. If this matches the search key, the algorithm ends. Assuming the array is sorted in ascending order, then if the search key is less than the middle element, it cannot match any element in the second half of the array and the algorithm continues with only the first half of the array (i.e., the first element up to, but not including, the middle element). If the search key is greater than the middle element, it cannot match any element in the first half of the array and the algorithm continues with only the second half (i.e., the element after the middle element through the last element). Each iteration tests the middle value of the remaining portion of the array. If the search key does not match the element, the algorithm eliminates half of the remaining elements. The algorithm ends by either finding an element that matches the search key or reducing the subarray to zero size.

As an example consider the sorted 15-element array

| 2 | 3 | 5 | 7 | 10 | 27 | 30 | 34 | 51 | 56 | 65 | 77 | 81 | 82 | 93 | 99 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

and a search key of 65. A program implementing the binary search algorithm would first check whether 51 is the search key (because 51 is the middle element of the array). The search key (65) is larger than 51, so 51 is ignored along with the first half of the array (all elements smaller than 51), leaving

| 56 | 65 | 77 | 81 | 82 | 93 | 99 |
|---|---|---|---|---|---|---|
