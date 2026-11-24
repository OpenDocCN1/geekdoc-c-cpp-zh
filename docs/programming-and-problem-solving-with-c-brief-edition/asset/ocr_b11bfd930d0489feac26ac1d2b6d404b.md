```
11.6.1 for (day = 0; day < 365; day++)
{
    for (hour = 0; hour < 23; hour++)
        cout << allTemps[hour][day];
    cout << endl;
}
```

11.6.2 This process is referred to as random access. 11.6.3 randomly, along rows, along columns, and throughout the entire array.

```
11.6.4 for (day = 0; day < 365; day++) {
    average = 0;
    total = 0;
    for (hour = 0; hour < 24; hour++) {
        total += allTemps[hour][day];
    }
    average = total / 24.0;
    cout << "Day " << day << " average = " << average << endl;
}
```

```
11.6.5 int game[3][4] = ( { 1, 2, 2 }, { 0, 1, 0 }, { 1, 0, 2 } );
```

11.8.1 AccessPoint building[15][10][12];

11.8.2 Arrays have been declared as a collection of data that is ordered by more than two indexes.

11.8.3 flow of control [24][366][10]

11.8.1 Variables created during execution of a program by means of special operators. In C++, these operators are new and delete. 11.10.2 It creates an uninitialized variable (or array) and returns the address of this variable. 11.10.3 free store or heap. 11.10.4 It returns allocated memory to the free store. 11.11.1 The '\0' character. 11.11.2 You must ensure that the string that it is appended to has enough room to accommodate the string being appended. 11.11.3 The ability to assign a string literal to a character array or character pointer. 11.11.4 <cstring>

# Exam Preparation Exercises

+   1. The components of an array can be of different types. True or false?
+   2. Arrays can have any type for their components. True or false?
+   3. Multidimensional arrays are limited to no more than four dimensions. True or false?
+   4. In declaring a one-dimensional array, its size must be specified with an integer. True or false?
+   5. The type of an index expression can be any of the integral types or an enumeration type. True or false?
+   6. What happens if a program tries to access an array using an index of –1?
+   7. Which aggregate operations are allowed on arrays?
+   8. To what does the term “base address of an array” refer, and how is it used in a function call?
+   9. What special type of array can be returned by a value-returning function?
+   10. If you want to use a nested loop to process a two-dimensional array in a row-by-row manner, which dimension’s index (row or column) would you increment in the inner loop, and which would you increment in the outer loop?
+   11. How many elements are there in each of the following arrays?
+       a. int [27];
+       b. const int base = 10;
+       int y[base + 5];
+       c. int z[100][100][100][100];