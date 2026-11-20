
11. Suppose that L is a list of 10,000 elements. Find the average number of comparisons made by selection sort and insertion sort to sort L.

12. Suppose that L is a sorted list of 4096 elements. What is the maximum number of comparisons made by a binary search to determine if an item is in L?

13. Suppose that the elements of a list are in descending order and they need to be put in ascending order. Write a Java method that takes as input an array of items in descending order and the number of elements in the array. The method rearranges the element of the array in ascending order. Your method must not incorporate any sorting algorithms, that is, no item comparisons should occur.

## PROGRAMMING EXERCISES

- 1. Write a program to test the method binarySearch. Use either the method insertionSort or selectionSort to sort the list before the search.

- 2. Write a method, remove, that takes three parameters: an array of integers, the length of the array, and an integer, say, removeItem. The method should find and delete the first occurrence of removeItem in the array. If the value does not exist or the array is empty, output an appropriate message. (Note that after deleting the element, the array size is reduced by 1.) You may assume that the array is unsorted.

- 3. Write a method, removeAt, that takes three parameters: an array of integers, the length of the array, and an integer, say, index. The method deletes the array element indicated by index. If index is out of range or the array is empty, output an appropriate message. (Note that after deleting the element, the array size is reduced by 1.) You may assume that the array is unsorted.

- 4. Write a method, removeAll, that takes three parameters: an array of integers, the length of the array, and an integer, say, removeItem. The method should find and delete all occurrences of removeItem from the array. If the value does not exist or the array is empty, output an appropriate message. (Note that after deleting the element, the array size will be reduced.) You may assume that the array is unsorted.

- 5. Redo Programming Exercises 2, 3, and 4 for a sorted array.

- 6. Write a method, insertAt, that takes four parameters: an array of integers; the length of the array; an integer, say, insertItem; and an integer, say, index. The method inserts insertItem in the array at the position specified by index. If index is out of range, output an appropriate message. (Note that index must be between 0 and arraySize, that is, 0 <= index < arraySize.) You may assume that the array is unsorted.

- 7. Write a version of a sequential search that can be used to search a string Vector object. Also, write a program to test your algorithm.

- 8. Write a version of a selection sort that can be used to sort a string Vector object. Also, write a program to test your algorithm.

- 9. Write a program to test the insertion sort algorithm as given in this chapter.

- 10. Write a version of the insertion sort algorithm that can be used to sort a string Vector object. Also, write a program to test your algorithm.

- 11. Write a version of a binary search that can be used to search a string Vector object. Also, write a program to test your algorithm. (Use the selection sort algorithm you developed in Programming Exercise 8 to sort the Vector.)

- 12. Redo the Programming Example Election Results so that the names of the candidates and the total votes are stored in Vector objects.

- 13. Write a program to keep track of a hardware store's inventory. The store sells various items. For each item in the store, the following information is kept: item ID, item name, number of pieces ordered, number of pieces currently in the store, number of pieces sold, manufacturer's price of the item, and the store's selling price. At the end of each week, the store manager would like to see a report in the following form:

# Friendly Hardware Store

```
itemID ItemName pOrdered pInStore pSold manufPrice sellingPrice
4444 Circular Saw 150 150 40 45.00 125.00
3333 Cooking Range 50 50 20 450.00 850.00
.
.
.
Total Inventory: $########.##
Total number of items in the store: _______
```

The total inventory is the total selling value of all the items currently in the store. The total number of items is the sum of the number of pieces of all the items in the store.

Your program must be menu driven, giving the user various choices, such as: check whether an item is in the store, sell an item, and print the report. After inputting the data, sort it according to the items' names. Also, after an item is sold, update the appropriate counts.

Initially, the number of pieces (of an item) in the store is the same as the number of pieces ordered, and the number of pieces of an item sold is zero. Input to the program is a file consisting of data in the following form:

```
itemID
itemName
pOrdered manufPrice sellingPrice
```

Use seven parallel vectors to store the information. The program must contain at least the following methods—a method to input the data into the vectors, a method to display the menu, a method to sell an item, and a method to print the report for the manager. After inputting the data, sort it according to the items' names.

## APPENDIX A JAVA RESERVED WORDS

The following table lists Java reserved words in alphabetical order.

| abstract | else | interface | switch |
| :--- | :--- | :--- | :--- |
| assert | enum | long | synchronized |
| boolean | extends | native | this |
| break | false | new | throw |
| byte | final | null | throws |
| case | finally | package | transient |
| catch | float | private | true |
| char | for | protected | try |
| class | goto | public | void |
| const | if | return | volatile |
| continue | implements | short | while |
| default | import | static | |
| do | instanceof | strictfp | |
| double | int | super | |

The reserved words const and goto are not currently in use.

## APPENDIX B OPERATOR PRECEDENCE

The following table shows the precedence of operators in Java from highest to lowest, and their associativity.

| Operator | Description | Precedence Level | Associativity |
| :--- | :--- | :--- | :--- |
| . | Object member access | 1 | Left to right |
| [ ] | Array subscribing | 1 | Left to right |
| (parameters) | Method call | 1 | Left to right |
| ++ | Postincrement | 1 | Left to right |
| -- | Postdecrement | 1 | Left to right |
| ++ | Preincrement | 2 | Right to left |
| -- | Predecrement | 2 | Right to left |
| + | Unary plus | 2 | Right to left |
| - | Unary minus | 2 | Right to left |
| ! | Logical not | 2 | Right to left |
| ~ | Bitwise not | 2 | Right to left |
| new | Object instantiation | 3 | Right to left |
| (type) | Type conversion | 3 | Right to left |
| * | Multiplication | 4 | Left to right |
| / | Division | 4 | Left to right |
| % | Remainder (modulus) | 4 | Left to right |
| + | Addition | 5 | Left to right |
| - | Subtraction | 5 | Left to right |
| + | String concatenation | 5 | Left to right |
| << | Left shift | 6 | Left to right |
| >> | Right shift with sign extension | 6 | Left to right |
| >>> | Right shift with zero extension | 6 | Left to right |
| < | Less than | 7 | Left to right |
| <= | Less than or equal to | 7 | Left to right |
| > | Greater than | 7 | Left to right |
| >= | Greater than or equal to | 7 | Left to right |
| instanceof | Type comparison | 7 | Left to right |
| == | Equal to | 8 | Left to right |
| != | Not equal to | 8 | Left to right |
| & | Bitwise AND | 9 | Left to right |
| ^ | Bitwise XOR | 10 | Left to right |
| \| | Bitwise OR | 11 | Left to right |
| && | Logical AND | 12 | Left to right |
| \|\| | Logical OR | 13 | Left to right |
| ? : | Conditional operator | 14 | Right to left |
| = | Assignment | 15 | Right to left |
| Compound Operators | | | |
| += | Addition, then assignment | 15 | Right to left |
| += | String concatenation, then assignment | 15 | Right to left |
| -= | Subtraction, then assignment | 15 | Right to left |
| *= | Multiplication, then assignment | 15 | Right to left |
| /= | Division, then assignment | 15 | Right to left |
| %= | Remainder, then assignment | 15 | Right to left |
| <<= | Bitwise left shift, then assignment | 15 | Right to left |
| >>= | Bitwise right shift, then assignment | 15 | Right to left |
| >>>= | Bitwise unsigned-right shift, then assignment | 15 | Right to left |
| &= | Bitwise AND, then assignment | 15 | Right to left |
| |= | Bitwise OR, then assignment | 15 | Right to left |
| ^= | Bitwise XOR, then assignment | 15 | Right to left |
