# How to create a jagged array

# The syntax for creating a jagged array

```
array<array<type>^>^ arrayName = gcnew array<array<type>^>(rowCount);
```

# Code that creates a jagged array with three rows of different lengths

```
array<array<int>^>^ numbers = gcnew array<array<int>^>(3); // three rows
numbers[0] = gcnew array<int>(3); // the number of columns for row 0
numbers[1] = gcnew array<int>(4); // the number of columns for row 1
numbers[2] = gcnew array<int>(2); // the number of columns for row 2
```

# How to refer to the elements of a jagged array

# The syntax for referring to an element of a jagged array

```
arrayName[rowIndex][columnIndex]
```

# The index array for the elements of a jagged array

```
0,0 0.1 0,2
1,0 1.1 1,2 1,3
2,0 2,1
```

# Code that assigns values to the numbers array

```
numbers[0][0] = 1;
numbers[0][1] = 2;
numbers[0][2] = 3;
numbers[1][0] = 4;
numbers[1][1] = 5;
numbers[1][2] = 6;
numbers[1][3] = 7;
numbers[2][0] = 8;
numbers[2][1] = 9;
```

# Code that creates the numbers array with one statement

```
array<array<int>^>^ numbers = { gcnew int { 1, 2, 3},
                                gcnew int { 4, 5, 6, 7},
                                gcnew int { 8, 9 } };
```

# Code that creates a jagged array of strings

```
array<array<String^>^>^ titles = {
gcnew array<String^> { "War and Peace", "Wuthering Heights", "1984"},
gcnew array<String^> {"Catch-22", "Bullitt", "Star Wars", "Birdy"},
gcnew array<String^> {"Blue Suede Shoes", "Yellow Submarine"} };
```

# Description

+   • You can use a jagged array to store data in a table that has rows of unequal lengths. Each row in a jagged array is stored as a separate array. Because of that, a jagged array is also known as an array of arrays.

+   • If you don't assign values to the elements of a jagged array when you declare the array, the declaration statement must specify the number of rows in the array. Then, you must declare the number of columns in each row before you assign values to the elements in that row.

+   • To assign values to the elements of a jagged array when you declare the array, you create a list of arrays that defines one array for each row. Then, the jagged array is created with one row for each array in that list.