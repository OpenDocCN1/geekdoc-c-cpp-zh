
## Fig. 16.6 | Standard Library search and sort algorithms. (Part 3 of 3.)

```
// determine whether any of the elements of a are greater than 10
if ( any_of( a.cbegin(), a.cend(), greater10 ) )
   cout << "\n\nSome of the elements in a are greater than 10";
else
   cout << "\n\nNone of the elements in a are greater than 10";

// determine whether none of the elements of a are greater than 10
if ( none_of( a.cbegin(), a.cend(), greater10 ) )
   cout << "\n\nNone of the elements in a are greater than 10";
else
   cout << "\n\nSome of the elements in a are greater than 10";

// locate first occurrence of value that's not greater than 10 in a
location = find_if_not( a.cbegin(), a.cend(), greater10 );

if ( location == a.cend() ) // found a value less than or equal to 10
   cout << "\n\nThe first value not greater than 10 is " << *location
      << " found at location " << location - a.cbegin();
else // no values less than or equal to 10 were found
   cout << "\n\nOnly values greater than 10 were found";

cout << endl;

// end main

// determine whether argument is greater than 10
bool greater10( int value )
{
   return value > 10;
} // end function greater10
```

```
array a contains: 10 2 17 5 16 8 13 11 20 7
Found 16 at Location 4
100 not found

The first value greater than 10 is 17
found at location 2

array a after sort: 2 5 7 8 10 11 13 16 17 20

13 was found in a
100 was not found in a

Some elements in a are not greater than 10

Some of the elements in a are greater than 10

Some of the elements in a are greater than 10

The first value not greater than 10 is 2
found at location 0
```

find Algorithm Line 21 uses the find algorithm to locate the value 16 in the range from `a.cbegin()` up to, but not including, `a.cend()`. The algorithm requires its two iterator arguments to be at least input iterators and returns an input iterator that either is positioned at the first element containing the value or indicates the end of the sequence (as is the case in line 29).

### find_if Algorithm

Line 37 uses the find_if algorithm (a linear search) to locate the first value in the range from `a.cbegin()` up to, but not including, `a.cend()` for which the unary predicate function `greater10` returns true. Function `greater10` (defined in lines 93–96) takes an integer and returns a bool value indicating whether the integer argument is greater than 10. Algorithm `find_if` requires its two iterator arguments to be at least input iterators. The algorithm returns an input iterator that either is positioned at the first element containing a value for which the predicate function returns true or indicates the end of the sequence.

### sort Algorithm

Line 46 uses sort algorithm to arrange the elements in the range from `a.begin()` up to, but not including, `a.end()` in ascending order. The algorithm requires its two iterator arguments to be random-access iterators. A second version of this algorithm takes a third argument that's a binary predicate function taking two arguments that are values in the sequence and returning a bool indicating the sorting order—if the return value is true, the two elements being compared are in sorted order.

### binary_search Algorithm

Line 51 uses the binary_search algorithm to determine whether the value 13 is in the range from `a.cbegin()` up to, but not including, `a.cend()`. The values must be sorted in ascending order. Algorithm `binary_search` requires its two iterator arguments to be at least forward iterators. The algorithm returns a bool indicating whether the value was found in the sequence. Line 57 demonstrates a call to binary_search in which the value is not found. A second version of this algorithm takes a fourth argument that's a binary predicate function taking two arguments that are values in the sequence and returning a bool. The predicate function returns true if the two elements being compared are in sorted order. To obtain the location of the search key in the container, use the lower_bound or find algorithms.

### C++11: all_of Algorithm

Line 63 uses the all_of algorithm to determine whether the unary predicate function `greater10` returns true for all of the elements in the range from `a.cbegin()` up to, but not including, `a.cend()`. Algorithm `all_of` requires its two iterator arguments to be at least input iterators.

![](img/0310f3cd20c160f0738f75124d000f05_744_0.png)

### C++11: any_of Algorithm

Line 69 uses the any_of algorithm to determine whether the unary predicate function `greater10` returns true for at least one of the elements in the range from `a.cbegin()` up to, but not including, `a.cend()`. Algorithm `any_of` requires its two iterator arguments to be at least input iterators.

![](img/0310f3cd20c160f0738f75124d000f05_744_1.png)

### C++11: none_of Algorithm

Line 75 uses the none_of algorithm to determine whether the unary predicate function `greater10` returns false for all of the elements in the range from `a.cbegin()` up to, but not including, `a.cend()`. Algorithm `none_of` requires its two iterator arguments to be at least input iterators.

![](img/0310f3cd20c160f0738f75124d000f05_744_2.png)

### C++11: find_if_not Algorithm

Line 81 uses the `find_if_not` algorithm to locate the first value in the range from `a.cbegin()` up to, but not including, `a.cend()` for which the unary predicate function `greater10` returns false. Algorithm `find_if_not` requires its two arguments to be at least input iterators. The algorithm returns an input iterator that either is positioned at the first element containing a value for which the predicate function returns false or indicates the end of the sequence.

## 16.3.7 swap, iter_swap and swap_ranges

Figure 16.7 demonstrates algorithms `swap`, `iter_swap` and `swap_ranges` for swapping elements.

```
// Fig. 16.7: fig16_07.cpp
// Algorithms iter_swap, swap and swap_ranges.
#include <iostream>
#include <array>
#include <algorithm> // algorithm definitions
#include <iterator>
using namespace std;

int main()
{
   const size_t SIZE = 10;
   array< int, SIZE > a = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
   ostream_iterator< int > output( cout, " " );

   cout << "Array a contains:\n";
   copy( a.cbegin(), a.cend(), output ); // display array a

   swap( a[ 0 ], a[ 1 ] ); // swap elements at locations 0 and 1 of a
   cout << "\nArray a after swapping a[0] and a[1] using swap:\n ";
   copy( a.cbegin(), a.cend(), output ); // display array a

   // use iterators to swap elements at locations 0 and 1 of array a
   iter_swap( a.begin(), a.begin() + 1 ); // swap with iterators
   cout << "\nArray a after swapping a[0] and a[1] using iter_swap:\n ";
   copy( a.cbegin(), a.cend(), output );

   // swap elements in first five elements of array a with
   // elements in last five elements of array a
   swap_ranges( a.begin(), a.begin() + 5, a.begin() + 5 );

   cout << "\nArray a after swapping the first five elements\n"
      << "with the last five elements:\n ";
   copy( a.cbegin(), a.cend(), output );
   cout << endl;
} // end main
```

```
Array a contains:
1 2 3 4 5 6 7 8 9 10
Array a after swapping a[0] and a[1] using swap:
2 1 3 4 5 6 7 8 9 10
Array a after swapping a[0] and a[1] using iter_swap:
1 2 3 4 5 6 7 8 9 10
Array a after swapping the first five elements
with the last five elements:
6 7 8 9 10 1 2 3 4 5
```

![](img/0310f3cd20c160f0738f75124d000f05_746_0.png)

### swap Algorithm

Line 18 uses the swap algorithm to exchange two values. In this example, the first and second elements of array a are exchanged. The function takes as arguments references to the two values being exchanged.

### iter_swap Algorithm

Line 24 uses function iter_swap to exchange the two elements. The function takes two forward iterator arguments (in this case, iterators to elements of an array) and exchanges the values in the elements to which the iterators refer.

### swap_ranges Algorithm

Line 30 uses function swap_ranges to exchange the elements from `a.begin()` up to, but not including, `a.begin() + 5` with the elements beginning at `a.begin() + 5`. The function requires three forward_iterator arguments. The first two arguments specify the range of elements in the first sequence that will be exchanged with the elements in the second sequence starting from the iterator in the third argument. In this example, the two sequences of values are in the same array, but the sequences can be from different arrays or containers. The sequences must not overlap. The destination sequence must be large enough to contain all the elements of the ranges being swapped.

## 16.3.8 copy_backward, merge, unique and reverse

Figure 16.8 demonstrates algorithms copy_backward, merge, unique and reverse.

```
// Fig. 16.8: fig16_08.cpp
// Algorithms copy_backward, merge, unique and reverse.
#include <iostream>
#include <algorithm> // algorithm definitions
#include <array> // array class-template definition
#include <iterator> // ostream_iterator
using namespace std;
int main()
{
const size_t SIZE = 5;
array< int, SIZE > a1 = { 1, 3, 5, 7, 9 };
```

![](img/0310f3cd20c160f0738f75124d000f05_746_1.png)
