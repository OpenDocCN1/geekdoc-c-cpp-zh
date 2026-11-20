
while reading the data, we also count the number of students and ensure that the array indices do not go out of bounds. The following loop reads the data into the parallel arrays studentID and courseGrade:

```
int noOfStudents = 0;
infile >> studentID[noOfStudents] >> courseGrade[noOfStudents];
while (infile && noOfStudents < 50)
{
    noOfStudents++;
    infile >> studentID[noOfStudents]
           >> courseGrade[noOfStudents];
}
```

Note that, in general, when swapping values in one array, the corresponding values in parallel arrays must also be swapped.

## Two- and Multidimensional Arrays

The remainder of this chapter discusses two-dimensional arrays and ways to work with multidimensional arrays.

In the previous section, you learned how to use one-dimensional arrays to manipulate data. If the data is provided in a list form, you can use one-dimensional arrays. However, sometimes data is provided in a table form. For example, suppose that you want to track the number of cars in a particular color that are in stock at a local dealership. The dealership sells six types of cars in five different colors. Figure 8-12 shows sample data.

| inStock | [RED] | [BROWN] | [BLACK] | [WHITE] | [GRAY] |
|---|---|---|---|---|---|
| [GM] | 10 | 7 | 12 | 10 | 4 |
| [FORD] | 18 | 11 | 15 | 17 | 10 |
| [TOYOTA] | 12 | 10 | 9 | 5 | 12 |
| [BMW] | 16 | 6 | 13 | 8 | 3 |
| [NISSAN] | 10 | 7 | 12 | 6 | 4 |
| [VOLVO] | 9 | 4 | 7 | 12 | 11 |

FIGURE 8-12 Table inStock

You can see that the data is in a table format. The table has 30 entries, and every entry is an integer. Because the table entries are all of the same type, you can declare a one-dimensional array of 30 components of type int. The first five components of the one-dimensional array can store the data of the first row of the table, the next five components of the one-dimensional array can store the data of the second row of the table, and so on. In other words, you can simulate the data given in a table format in a one-dimensional array.

If you do so, the algorithms to manipulate the data in the one-dimensional array will be somewhat complicated, because you must know where one row ends and another begins. You must also correctly compute the index of a particular element. C++ simplifies the processing of manipulating data in a table format with the use of two-dimensional arrays. This section first discusses how to declare two-dimensional arrays and then looks at ways to manipulate data in a two-dimensional array.

**Two-dimensional array:** A collection of a fixed number of components arranged in rows and columns (that is, in two dimensions), wherein all components are of the same type.

The syntax for declaring a two-dimensional array is:

```
dataType arrayName[intExp1][intExp2];
```

wherein intExp1 and intExp2 are constant expressions yielding positive integer values. The two expressions, intExp1 and intExp2, specify the number of rows and the number of columns, respectively, in the array.

The statement:

```
double sales[10][5];
```

declares a two-dimensional array sales of 10 rows and 5 columns, in which every component is of type double. As in the case of a one-dimensional array, the rows are numbered 0 ... 9 and the columns are numbered 0 ... 4 (see Figure 8-13).

![](img/aa84ba351d82a9d82a66bc1df372151c_611_0.png)

FIGURE 8-13 Two-dimensional array sales

## Accessing Array Components

To access the components of a two-dimensional array, you need a pair of indices: one for the row position (which occurs first) and one for the column position (which occurs second).

The syntax to access a component of a two-dimensional array is:

```
arrayName[indexExp1][indexExp2]
```

wherein indexExp1 and indexExp2 are expressions yielding nonnegative integer values. indexExp1 specifies the row position; indexExp2 specifies the column position.

The statement:

```
sales[5][3] = 25.75;
```

stores 25.75 into row number 5 and column number 3 (that is, the sixth row and the fourth column) of the array sales (see Figure 8-14).

![](img/aa84ba351d82a9d82a66bc1df372151c_612_0.png)

FIGURE 8-14 sales[5][3]

Suppose that:

```
int i = 5;
int j = 3;
```

Then, the previous statement:

```
sales[5][3] = 25.75;
```

is equivalent to:

```
sales[i][j] = 25.75;
```

So the indices can also be variables.

## Two-Dimensional Array Initialization during Declaration

Like one-dimensional arrays, two-dimensional arrays can be initialized when they are declared. The following example helps illustrate this concept. Consider the following statement:

```
int board[4][3] = {{2, 3, 1},
                   {15, 25, 13},
                   {20, 4, 7},
                   {11, 18, 14}};
```

This statement declares board to be a two-dimensional array of four rows and three columns. The elements of the first row are 2, 3, and 1; the elements of the second row are 15, 25, and 13; the elements of the third row are 20, 4, and 7; and the elements of the fourth row are 11, 18, and 14, respectively. Figure 8-15 shows the array board.

| | [0] | [1] | [2] |
|---|---|---|---|
| [0] | 2 | 3 | 1 |
| [1] | 15 | 25 | 13 |
| [2] | 20 | 4 | 7 |
| [3] | 11 | 18 | 14 |

FIGURE 8-15 Two-dimensional array board

To initialize a two-dimensional array when it is declared:

- 1. The elements of each row are all enclosed within one set of curly braces and separated by commas.
- 2. The set of all rows is enclosed within curly braces.
- 3. For number arrays, if all components of a row are not specified, the unspecified components are initialized to 0. In this case, at least one of the values must be given to initialize all the components of a row.

## Two-Dimensional Arrays and Enumeration Types

> NOTE The section “Enumeration Type” in Chapter 7 is required to understand this section.

You can also use the enumeration type for array indices. Consider the following statements:

```
const int NUMBER_OF_ROWS = 6;
const int NUMBER_OF_COLUMNS = 5;
enum carType {GM, FORD, TOYOTA, BMW, NISSAN, VOLVO};
enum colorType {RED, BROWN, BLACK, WHITE, GRAY};
int inStock[NUMBER_OF_ROWS][NUMBER_OF_COLUMNS];
```

These statements define the carType and colorType enumeration types and define inStock as a two-dimensional array of six rows and five columns. Suppose that each row in inStock corresponds to a car type, and each column in inStock corresponds to a color type. That is, the first row corresponds to the car type GM, the second row corresponds to the car type FORD, and so on. Similarly, the first column corresponds to the color type RED, the second column corresponds to the color type BROWN, and so on. Suppose further that each entry in inStock represents the number of cars of a particular type and color (see Figure 8-16).

![](img/aa84ba351d82a9d82a66bc1df372151c_614_0.png)

FIGURE 8-16 Two-dimensional array inStock

The statement:
inStock[1][3] = 15;
is equivalent to the following statement (see Figure 8-17):
inStock[FORD][WHITE] = 15;

![](img/aa84ba351d82a9d82a66bc1df372151c_614_1.png)

FIGURE 8-17 inStock[FORD][WHITE]

The second statement easily conveys the message—that is, set the number of WHITE FORD cars to 15. This example illustrates that enumeration types can be used effectively to make the program readable and easy to manage.

## PROCESSING TWO-DIMENSIONAL ARRAYS

A two-dimensional array can be processed in three ways:

- 1. Process a single element.
- 2. Process the entire array.

- 3. Process a particular row of the array, called row processing.
- 4. Process a particular column of the array, called column processing.

Processing a single element is like processing a single variable. Initializing and printing the array are examples of processing the entire two-dimensional array. Finding the largest element in a row (column) or finding the sum of a row (column) are examples of row (column) processing. We will use the following declaration for our discussion:

```
const int NUMBER_OF_ROWS = 7; //This can be set to any number.
const int NUMBER_OF_COLUMNS = 6; //This can be set to any number.

int matrix[NUMBER_OF_ROWS][NUMBER_OF_COLUMNS];
int row;
int col;
int sum;
int largest;
int temp;
```

Figure 8-18 shows the array matrix.

![](img/aa84ba351d82a9d82a66bc1df372151c_615_0.png)

FIGURE 8-18 Two-dimensional array matrix

All of the components of a two-dimensional array, whether rows or columns, are identical in type. If a row is looked at by itself, it can be seen to be just a one-dimensional array. A column seen by itself is also a one-dimensional array. Therefore, when processing a particular row or column of a two-dimensional array, we use algorithms similar to those that process one-dimensional arrays. We further explain this concept with the help of the two-dimensional array matrix, as declared previously.

Suppose that we want to process row number 5 of matrix (that is, the sixth row of matrix). The elements of row number 5 of matrix are:

```
matrix[5][0], matrix[5][1], matrix[5][2], matrix[5][3], matrix[5][4], matrix[5][5]
```

We see that in these components, the first index (the row position) is fixed at 5. The second index (the column position) ranges from 0 to 5. Therefore, we can use the following for loop to process row number 5:
