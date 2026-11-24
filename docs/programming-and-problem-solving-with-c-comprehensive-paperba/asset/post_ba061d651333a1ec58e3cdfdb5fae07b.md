
for (level = 0; level < 4; level++)
{
    for (rockGroup = 0; rockGroup < 10; rockGroup++)
        cout << setw(4) << votes[rockGroup][level];
    cout << endl;
}

If you look closely at the highlighted part of the code, you will see that the output statement specifies the array indexes in the wrong order. The loops march through the array with the first index ranging from 0 through 9 (instead of 0 through 3) and the second index ranging from 0 through 3 (instead of 0 through 9). The effect of executing this code may vary from system to system. The program may output the wrong array components and continue executing, or it may crash with a memory access error.

An example of the second kind of error—an incorrect index range in an otherwise correct loop—can be seen in this code:

```
for (level = 0; level < 10; level++)
{
    for (rockGroup = 0; rockGroup < 4; rockGroup++)
        cout << setw(4) << votes[level][rockGroup];
    cout << endl;
}
```

Here the output statement correctly uses level for the first index and rockGroup for the second index. However, as the highlighting points out, the for statements use the opposite upper limits for the index variables—there are supposed to be four levels and ten groups. As with the preceding example, the effect of executing this code is undefined but is certainly wrong. A valuable way to prevent this kind of error is to use named constants instead of the literals 10 and 4. In the case study, we used NUM_LEVELS and NUM_ROCK_GROUPS. You are much more likely to spot an error (or to avoid making an error in the first place) if you write something like:

```
for (level = 0; level < NUM_LEVELS; level++)
```

than if you use a literal constant as the upper limit for the index variable.

## Testing and Debugging Hints

- 1. When an individual component of a one-dimensional array is accessed, the index must be within the range 0 through the array size minus 1. Attempting to use an index value outside this range will cause the program to access memory locations outside the array.

- 2. The individual components of an array are themselves variables of the component type. When values are stored into an array, they should either be of the component type or be explicitly converted to the component type; otherwise, implicit type coercion occurs.

- 3. C++ does not allow aggregate operations on arrays; that is, it does not support aggregate assignment, aggregate comparison, aggregate I/O, or aggregate arithmetic. You must write code to do all of these operations, one array element at a time.

- 4. Omitting the size of a one-dimensional array in its declaration is permitted only in two cases: (1) when an array is declared as a parameter in a function heading and (2) when an array is initialized in its declaration. In all other declarations, you must specify the size of the array with a constant integer expression.

- 5. If an array parameter is incoming only, declare the parameter as const to prevent the function from accidentally modifying the caller’s argument.

- 6. Don't pass an individual array component as an argument when the function expects to receive the base address of an entire array.

- 7. The size of an array is fixed at compile time, but the number of values actually stored there is determined at run time. Therefore, an array must be declared to be as large as it could ever be for the particular problem. Subarray processing is used to process only those components that contain data.

- 8. When functions perform subarray processing on a one-dimensional array, you must pass both the array and the number of items actually used or combine the array name and the number of items in a record.

- 9. With multidimensional arrays, you must use the proper number of indexes when referencing an array component. You should also make sure the indexes are in the correct order.

- 10. In loops that process multidimensional arrays, double-check the upper and lower bounds on each index variable to be sure they are correct for that dimension of the array.

- 11. When declaring a multidimensional array as a parameter, you must state the sizes of all but the first dimension. Also, these sizes must agree exactly with the sizes of the caller's argument.

- 12. To eliminate the chance of a size mismatch (see item 11), use a Typedef statement to define a multidimensional array type.

- 13. If subarray processing is being used, combine the multidimensional array type and the number of actual values stored in each dimension into a record. Pass the record as a parameter.

- 14. In an expression, an array name without any index brackets is a pointer expression; its value is the base address of the array. The array name is considered a constant expression, so no assignment to it is possible. The following code shows correct and incorrect assignments.

```
int arrA[5] = {10, 20, 30, 40, 50};
int arrB[5] = {60, 70, 80, 90, 100};
int* ptr;

ptr = arrB; // OK-you can assign to a variable
arrA = arrB; // Wrong-you cannot assign to a constant
```

## Summary

The one-dimensional array is a homogeneous data structure that gives a name to a sequential group of like components. Each component is accessed by its relative position within the group (rather than by name, as in a struct), and each component is a variable of the component type. To access a particular component, we give the name of the array and an index that specifies which component of the group we want. The index can be an expression of any integral type, as long as it evaluates to an integer from 0 through the array size minus 1. Array components can be accessed in random order directly, or they can be accessed sequentially by stepping through the index values one at a time.

Two-dimensional arrays are useful for processing information that is represented naturally in tabular form. Processing data in two-dimensional arrays usually takes one of two forms: processing by row or processing by column. An array of arrays, which is useful if rows of the array must be passed as arguments, is an alternative way of defining a two-dimensional array.

A multidimensional array is a collection of like components that are ordered on more than one dimension. Each component is accessed by a set of indexes, one for each dimension, that represents the component's position on the various dimensions. Each index may be thought of as describing a feature of a given array component.

If subarray processing is used, the array and the actual values stored in each dimension should be bound together into a record. This record should be passed as a parameter to functions.

## Quick Check Answers

- 11.1.1 Because its elements are all of the same type. 11.1.2 An array.
- 11.1.3 `float temps[24];`
- 11.1.4 `for (int count = 0; count < 23; count++) temps[count] = 32.0;`
- 11.1.5 By its position. 11.1.6 The at operation checks the bounds of the array whereas the [ ] operator does not.
- 11.1.11 `mailList[12].street.at(2)`
- 11.2.2 `struct Cord { int x; int y; }; Cord elements[1000];`
- 11.3.1 count represents the hour during which the reading was taken, based on a 24-hour clock.
- 11.3.2
```
count = 0;
cin >> inTemp;
while ((inData && count < 24))
{
    temps[count] = inTemp;
    cin >> inTemp;
    count++;
}
```
- 11.3.3 At compile time. 11.3.4 We need to keep track of how many entries are actually filled. 11.4.1 It is declared and accessed with two index values of one. 11.4.2 `float allTemps[24][366];` 11.4.3 A table.
- 11.4.4 `char board[25][25]; if (board[X][Y] == '#') cout << "HIT" << endl;`
- 11.5.1 `void Quick(float table[], int numElements)`
- 11.5.2 Nothing, it ignores it. 11.5.3 Because C++ stores a two-dimensional array in row order. Thus, you can omit the number of rows, but not the number of columns. 11.5.4 The base address.
- 11.6.1
```
for (day = 0; day < 365; day++)
{
    for (hour = 0; hour < 23; hour++)
        cout << allTemps[hour][day];
    cout << endl;
}
```
- 11.6.2 This process is referred to as random access. 11.6.3 randomly, along rows, along columns, and throughout the entire array.
- 11.6.4
```
for (day = 0; day < 365; day++)
{
    average = 0;
    total = 0;
    for (hour = 0; hour < 24; hour++)
    {
        total += allTemps[hour][day];
    }
    average = total / 24.0;
    cout << "Day " << day << " average = " << average << endl;
}
```
- 11.6.5 `int game[3][4] = { { 1, 2, 2 }, { 0, 1, 0 }, { 1, 0, 2 } };`
- 11.8.1 `struct AccessPoint { int state; string month; };`
- 11.8.2 `AccessPoint building[15][10][12];`
- 11.8.3 If the problem has a homogeneous collection of data that is ordered by more than two indexes.
- `float decadeTemps[24][366][10];`

## Exam Preparation Exercises

- 1. The components of an array can be of different types. True or false?
- 2. Arrays can have any type for their components. True or false?
- 3. Multidimensional arrays are limited to no more than four dimensions. True or false?
- 4. When you are declaring a one-dimensional array, its size must be specified with an integer. True or false?
