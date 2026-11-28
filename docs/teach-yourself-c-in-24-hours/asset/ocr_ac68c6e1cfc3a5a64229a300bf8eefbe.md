Suppose that you have an array of char values named board that represents the board. Each element could equal 'w' if a white piece occupies the square, 'b' if a black piece does and "." otherwise. The following statement creates the array:

```
int board[8][8];
```

You also could represent the same data with a one-dimensional, 64-square array:

```
int board[64];
```

This doesn't correspond as closely to the real-world object as the two-dimensional array, however. When the game begins, the king is located in the fourth position in the first row. Counting from zero, that position corresponds to board[0][3], assuming that the first subscript corresponds to row and the second to column. The layout of positions for the entire board is illustrated in Figure 7.2.

> Multidimensional arrays can rapidly grow to exceed available memory, so keep that in mind when creating large arrays with multiple dimensions.

# Initializing Multidimensional Arrays

You can initialize multidimensional arrays with values just like single-dimension arrays. Values are assigned to array elements in order, with the last array subscript changing and each of the former ones holding steady like a car's mileage odometer.

Here's an example:

```
int box[5][3] = { 8, 6, 7, 5, 3, 0, 9, 2, 1, 7, 8,
9, 0, 5, 2 };
```

The first value is assigned to box[0][0], the second to box[0][1], and the third to box [0][2]. The next value is assigned to box[1][0], then box[1][1] and box[1][2].

This is demonstrated in the Box program in Listing 7.2.

# LISTING 7.2 The Full Text of Box.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5: int box[5][3] = { 8, 6, 7, 5, 3, 0, 9, 2, 1, 7, 8,
6: 9, 0, 5, 2 };
7: for (int i = 0; i < 5; i++)
8: {
9: for (int j = 0; j < 3; j++)
10: {
11: std::cout << "box[ " << i << " ]";
12: std::cout << "[" << j << "] = ";
```