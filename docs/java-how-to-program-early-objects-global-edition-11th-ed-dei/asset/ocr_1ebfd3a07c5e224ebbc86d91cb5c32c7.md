returns that array. If the LinkedList has more elements than the number of elements in the array passed to toArray, toArray allocates a new array of the same type it receives as an argument, copies the list's elements into the new array and returns the new array.

> **Common Programming Error 16.2**
> Passing an array that contains data as toArray's argument can cause logic errors. If the array's number of elements is smaller than the number of elements in the list on which toArray is called, a new array is allocated to store the list's elements—without preserving the array argument's elements. If the array's number of elements is greater than the number of elements in the list, the array's elements (starting at index zero) are overwritten with the list's elements. The first element of the remainder of the array is set to null to indicate the end of the list.

# 16.7 Collections Methods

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

# 16.7.1 Method sort

Method sort sorts the elements of a List. The elements' type must implement interface Comparable. The order is determined by the natural order of the elements' type as implemented by a compareTo method. For example, the natural order for numeric values is as-