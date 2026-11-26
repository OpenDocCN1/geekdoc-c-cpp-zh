```
{
enum Square
(
    Empty = 0,
    Pawn,
    Rook,
    Knight,
    Bishop,
    King,
    Queen
);

Square chessBoard[8][8]; // 8 rows x 8 columns

// // Initialize the squares containing rooks
chessBoard[0][0] = chessBoard[0][7] = Rook;
chessBoard[7][0] = chessBoard[7][7] = Rook;

return 0;
}
```

+   2. To set the fifth element of an array, you need to access the element at index 4 (that is, myNums[4]) because arrays use a zero-based index.

# Answers for Lesson 5

# Quiz

+   1. Integer types cannot contain decimal values that are possibly relevant for the user who wants to divide two numbers. So, you would use float.
+   2. As the compiler interprets them to be an integer, it is 4.
+   3. As the numerator is 32.0 and not 32, the compiler interprets this to be a floating-point operation and creates a result in a float that is akin to 4.571.
+   4. No. sizeof is an operator.
+   5. It does not work as intended because the addition operator has priority over shift, resulting in a shift of 1 + 5 = 6 bits instead of just 1 bit.
+   6. The result of XOR is false, as also indicated in Table 5.5.

# Exercises

+   1. Here is a correct solution:

```
int result = ((number << 1) + 5) << 1;
```