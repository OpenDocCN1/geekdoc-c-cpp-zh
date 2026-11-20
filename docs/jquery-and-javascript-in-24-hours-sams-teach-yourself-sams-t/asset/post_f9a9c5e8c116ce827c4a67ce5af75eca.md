
The program stores the user's current weight in the variable weight and the user's target in the variable target. Both hold floating-point variables.

The goal array holds four values that will be used to calculate the weight milestones. The four-element array is created (line 5) and values of 0.9, 0.75, 0.5, and 0.25 are assigned to those elements (lines 6–9).

A for loop iterates through the elements of the array. The amount to reach a milestone is stored in the loss variable (line 20). This variable is the total amount of weight to lose multiplied by the percentage.

The loss total is added to target and displayed as a milestone (line 21).

> NOTE
> 
> The fact that arrays count up from 0 rather than 1 is a common cause of bugs in programs written by C++ novices. When you use an array, remember that an array with 10 elements counts from array[0] to array[9].

## Writing Past the End of Arrays

When you assign a value to an array element, the compiler computes where to store the value in memory based on the size of each element and its subscript. If you store a new value in goal[3], the compiler multiplies the offset of 3 by the size of each element, which for long integers is four bytes. The compiler then moves that many bytes, 12, from the beginning of the array and stores the new value at that location.

The goal array in the WeightGoals program only has four elements. If you try to store something in goal[4], the compiler ignores the fact that there is no such element. Instead, it stores it in memory 20 bytes past the beginning of the first element, replacing whatever data is at that location. This can be almost any data, so writing the new out-of-bounds value might have unpredictable results, such as the program crashing or running with strange results.

These errors can be difficult to spot as a program runs, so it's important to pay attention to the size of arrays when they are accessed.

It is so common to write data one element past the end of an array that the bug has its own name: a fence post error. The name refers to the problem of counting how many posts you need for a 10-foot fence if you need one post for every foot. Some people answer 10, but you need 11, as shown in Figure 7.1.

![](img/c6e027e41207f35531fd98ccb36ed4fe_111_0.png)

FIGURE 7.1 Counting fence posts.

This sort of “off by one” mistake can be the bane of any programmer’s life. Over time, however, you’ll get used to the idea that a 25-element array counts only to element 24 and that everything counts from zero.

## Initializing Arrays

You can initialize a simple array of built-in types, such as integers or characters, when you first declare the array. After the array name, put an equal sign and a list of comma-separated values enclosed in braces:

```
int post[10] = { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90 };
```

This declares post to be an array of 10 integers. It assigns post[0] the value 0, post[1] the value 10, and so forth up to post[9] equaling 90.

If you omit the size of the array, an array just big enough to hold the initialization is created. Consider this statement:

```
int post[] = { 10, 20, 30, 40, 50 };
```

An integer array with five elements is created with post[0] equal to 10, post[1] equal to 20, and so on.

The built-in C++ function sizeof() can be used to count the number of elements in an array:

```
const int size = sizeof(post) / sizeof(post[0]);
```

This example obtains the size of the post array by dividing the size of the entire array by the size of an individual element in the array. The result is the number of members in the array.

You cannot initialize more elements than you’ve declared for the array. This statement generates a compiler error:

```
int post[5] = { 10, 20, 30, 40, 50, 60 };
```

The error occurs because a five-element array has been initialized with six values. It is permitted to initialize an array with fewer values than it holds, as in this statement:

```
int long[5] = { 10, 20 };
```

## Multidimensional Arrays

An array can be thought of as a single row of data. A second dimension could be conceptualized as a grid of data consisting of rows and columns. This is a two-dimensional array of data, with one dimension representing each row and the second dimension representing each column.

A three-dimensional array could be a cube, with one dimension representing width, a second dimension representing height, and a third dimension representing depth. You even can have arrays of more than three dimensions, although they are harder to imagine as objects in space.

When you declare arrays, each dimension is represented as a subscript in the array. A two-dimensional array has two subscripts:

```
int grid[5][13];
```

A three-dimensional array has three subscripts:

```
int cube[5][13][8];
```

Arrays can have any number of dimensions, although it is likely that most of the arrays you create will have one or two dimensions.

A good example of a two-dimensional array is a chessboard. One dimension represents the eight rows; the other dimension represents the eight columns. Figure 7.2 illustrates this idea.

![](img/c6e027e41207f35531fd98ccb36ed4fe_112_0.png)

![](img/c6e027e41207f35531fd98ccb36ed4fe_112_1.png)

FIGURE 7.2 A chessboard is a two-dimensional array of squares.

Suppose that you have an array of char values named board that represents the board. Each element could equal 'w' if a white piece occupies the square, 'b' if a block piece does and ' ' (no character) otherwise. The following statement creates the array:

```
int board[8][8];
```

You also could represent the same data with a one-dimensional, 64-square array:

```
int board[64];
```

This doesn't correspond as closely to the real-world object as the two-dimensional array, however. When that game begins, the king is located in the fourth position in the first row. Counting from zero, that position corresponds to board[0][3], assuming that the first subscript corresponds to row and the second to column. The layout of positions for the entire board is illustrated in Figure 7.2.

> CAUTION
> Multidimensional arrays can rapidly grow to exceed available memory, so keep that in mind when creating large arrays with multiple dimensions.

## Initializing Multidimensional Arrays

You can initialize multidimensional arrays with values just like single-dimension arrays. Values are assigned to array elements in order, with the last array subscript changing and each of the former ones holding steady. Here's an example:

```
int box[5][3] = { 8, 6, 7, 5, 3, 0, 9, 2, 1, 7, 8,
    9, 0, 5, 2 };
```

The first value is assigned to box[0][0], the second to box[0][1], and the third to box[0][2]. The next value is assigned to box[1][0], then box[1][1] and box[1][2].

This is demonstrated in the Box program in Listing 7.2.

## LISTING 7.2 The Full Text of Box.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   int box[5][3] = { 8, 6, 7, 5, 3, 0, 9, 2, 1, 7, 8,
6:     9, 0, 5, 2 };
7:
8:   for (int i = 0; i < 5; i++)
9:   {
10:     for (int j = 0; j < 3; j++)
11:     {
12:       std::cout << "box[" << i << "] [" << j << "] = ";
13:       std::cout << "[ " << j << " ] <" << " ";
14:       std::cout << box[i][j] << "\n";
15:     }
16:   }
17: }
```

The program's output displays the contents of each array element, which can be compared to the assignment statement in lines 5-6:

```
box[0] [0] = 8
box[0] [1] = 6
box[0] [2] = 7
box[1] [0] = 5
box[1] [1] = 3
box[1] [2] = 0
box[2] [0] = 9
box[2] [1] = 2
box[2] [2] = 1
box[3] [0] = 7
box[3] [1] = 8
box[3] [2] = 9
box[4] [0] = 0
box[4] [1] = 5
box[4] [2] = 2
```

The box variable holds a two-dimensional array that has five integers in the first dimension and three integers in the second. This creates a 5-by-3 grid of elements.

Two for loops are used to cycle through the array, displaying each array element and its value.

For the sake of clarity, you could group the initializations with braces, organizing each row on its own line:

```
int box[5][3] = {
   {8, 6, 7},
   {5, 3, 0},
   {9, 2, 1},
   {7, 8, 9},
   {0, 5, 2} };
```

The compiler ignores the inner braces. This makes it easier to see how the numbers are distributed.

Each value must be separated by a comma without regard to the braces. The entire initialization set must be within braces, and it must end with a semicolon.

## A Word About Memory

When you declare an array, you tell the compiler exactly how many elements you expect to store in it. The compiler sets aside the proper amount of memory for an array given the size of the data type and the number of elements it contains. Arrays are suitable for data that consists of a known number of elements, such as squares on a chessboard (64) or years in a century (100).
