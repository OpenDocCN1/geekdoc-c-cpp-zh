
us to start with i at 1 instead of 0) ①. Inside the loop, we compare the value at the current position with highestValue, replacing highestValue if appropriate ②. Note that finding the lowest value, instead of the highest, is just a matter of switching the “greater-than” comparison ① to a “less-than” comparison (and changing the name of the variable so we don’t confuse ourselves). This basic structure can be applied to all sorts of situations in which we want to look at every element in the array to find the value that most exemplifies a particular quality.

## Sort

Sorting means putting data in a specified order. You have probably already encountered sorting algorithms for arrays. This is a classic area for performance analysis because there are so many competing sorting algorithms, each with performance characteristics that vary depending on features of the underlying data. The study of different sorting algorithms could be the subject of an entire book by itself, so we’re not going to explore this area in its full depth. Instead, we’re going to focus on what is practical. For most situations, you can make do with two sorts in your toolbox: a fast, easy-to-use sort and a decent, easy-to-understand sort that you can modify with confidence when the situation arises. For fast and easy, we’ll use the standard library function qsort, and when we need something to tweak, we’ll use an insertion sort.

### Fast-and-Easy Sorting with qsort

The default fast sort for C/C++ programmers is the qsort function in the standard library (the name suggests that the underlying sort employs a quick sort, but the implementer of the library is not required to use that algorithm). To use qsort, we have to write a comparator function. This function will be called by qsort whatever it needs to compare two elements in the array to see which should appear earlier in sorted order. The function is passed two void pointers. We haven’t discussed pointers yet in this book, but all you need to know here is that you should cast those void pointers to pointers to the element type in your array. Then the function should return an int, either positive, negative, or zero, based on whether the first element is larger, smaller, or equal to the second element. The exact value returned doesn’t matter, only whether it is positive, negative, or zero. Let’s clear up this discussion with a quick example of sorting an array of 10 integers using qsort. Our comparator function:

```cpp
int compareFunc( const void * voidA, const void * voidB ) {
  ① int * intA = ( int * )( voidA );
  int * intB = ( int * )( voidB );
  ② return * intA - * intB;
}
```

The parameter list consists of two const void pointers ①. Again, this is always the case for the comparator. The code inside the function begins by declaring two int pointers ② and casting the two void pointers to the int pointer type. We could write the function without the two temporary variables; I’m including them here for clarity. The point is, once we are done with those declarations, `intA` and `intB` will point at two elements in our array, and `*intA` and `*intB` will be two integers that must be compared. Finally, we return the result of subtracting the second element from the first. This produces the result we want. If `intA > intB`, for example, we want to return a positive number, and `intA - intB` will be positive if `intA > intB`. Likewise, `intA - intB` will be negative if `intB > intA` and will be zero when the two integers are equal.

```
const int ARRAY_SIZE = 10;
int intArray[ARRAY_SIZE] = { 87, 28, 100, 78, 84, 98, 75, 70, 81, 68};
qsort(intArray, ARRAY_SIZE, sizeof(int), compareFunction);
```

As you can see, the call to qsort takes four parameters: the array to be sorted; the number of elements in that array; the size of one element in the array, usually determined, as it is here, by the sizeof operator; and finally, the comparator function. If you haven’t had much experience passing functions as parameters to other functions, note the syntax used for the last parameter. We are passing the function itself, not calling the function and passing the result of the call. Therefore, we simply state the name of the function, with no parameter list or parentheses.

### Easy-to-Modify Sorting with Insertion Sort

In some cases, you will need to write your own sorting code. Sometimes the built-in sort just won’t work for your situation. For example, suppose you had an array of data that you wanted to order based on the data in another array. When you have to write your own sort, you will want a straightforward sorting routine that you believe in and can crank out on demand. A reasonable suggestion for a go-to sort is an insertion sort. The insertion sort works the way many people would sort cards when playing bridge: They pick up the cards one at a time and insert them in the appropriate place in their hands to maintain the overall order, moving the other cards down to make room. Here’s a basic implementation for our integer array:

```
int start = 0;
int end = ARRAY_SIZE - 1;
for (int i = start + 1; i < end; i++) {
    for (int j = i; j > start && intArray[j-1] > intArray[j]; j--) {
        int temp = intArray[j-1];
        intArray[j-1] = intArray[j];
        intArray[j] = temp;
    }
}
```

We start by declaring two variables, start and end, indicating the subscript of the first and last elements in the array. This improves the readability of the code and also allows the code to be easily modified to sort just a portion of the array, if desired. The outer loop selects the next “card” to be inserted into our ever-increasing sorted hand ①. Notice that the loop initializes i to start + 1. Remember in the “find the largest value” code, we initialized our highest-value variable to the first element in the array and started our loop with the second element in the array. This is the same idea. If we have only one value (or “card”), then by definition it is “in order” and we can begin considering whether the second value should come before or after the first. The inner loop puts the current value in its correct position by repeatedly swapping the current value with its predecessor until it reaches the correct location. The loop counter j starts at i ②, and the loop decrements j so long as we have not reached the lower end of the array ③ and haven’t yet found the right stopping point for this new value ④. Until then, we use three assignment statements to swap the current value down one position in the array ⑤. In other words, if you had a hand of 13 playing cards and had already sorted the leftmost 4 cards, you could put the 5th card from the left in the correct position by repeatedly moving it down one card until it was no longer of a lower value than the card to its left. That’s what the inner loop does. The outer loop does this for every card starting from the leftmost. So when we’re done, the entire array is sorted.

An insertion sort is not the most efficient sort for most circumstances, and to tell the truth, the previous code is not even the most efficient way to perform an insertion sort. It is reasonably efficient for small to moderately sized arrays, however, and it is simple enough that it can be memorized— think of it as a mental macro. Whatever you choose this sort or another, you should have one decent or better sorting routine that you can code yourself with confidence. It’s not enough to have access to someone else’s sorting code that you don’t fully understand. You don’t want to tinker with the machinery if you’re not sure how everything works.

## Compute Statistics

The final operation is similar to the retrieval operation, in that we need to look at every element in the array before returning a value. It is different from the retrieval operation, in that the value is not simply one of the elements in the array but some statistic computed from all the values in the array. For example, we might compute the average, median, or mode, and we will perform all of these computations later in this chapter. A basic statistic we might compute could be the average of a set of student grades:

```
const int ARRAY_SIZE = 10;
int gradeArray[ARRAY_SIZE] = { 87, 76, 100, 97, 64, 83, 88, 92, 74, 95};
double sum = 0;
for (int i = 0; i < ARRAY_SIZE; i++) {
   sum += gradeArray[i];
}
double average = sum / ARRAY_SIZE;
```

As another simple example, consider data validation. Suppose an array of double values called vendorPayments represents payments to vendors. Only positive values are valid, and therefore negative values indicate data integrity
