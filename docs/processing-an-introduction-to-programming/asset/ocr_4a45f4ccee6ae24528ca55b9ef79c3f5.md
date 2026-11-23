| Addition | + |
| Subtraction | - |

The numbers that we use with these operators are known as operands. Thus, when we add 3 and 2,

```
3 + 2
```

the operation is addition, the operator is the + sign, and the operands are 3 and 2.

# int Arithmetic

Open Processing and start a new sketch by selecting File > New. Save this new sketch as Arithmetic.

![](bbox=[0.42, 0.33, 0.57, 0.38])

Processing is similar to many other programming languages in the way it performs arithmetic with integers—that is, with int values. The important principle to bear in mind regarding integer arithmetic in Processing is this:

> If—and only if—both of the operands in an arithmetic operation are of int type, then the result will also be an int value.

This is a fairly straightforward principle for multiplication, addition, and subtraction with integers. Examples:

+   - 5 * 7 result: 35 (not 35.0)
+   - 4 + 6 result: 10 (not 10.0)
+   - 8 - 3 result: 5 (not 5.0)

Processing's println() function displays a line of information in the console and then advances to the next line in the console. (We will learn more about this function later in this chapter.) We can nicely test the results of operations with calls to the println() function. For example, enter the following statement into the Text Editor area of the Processing window:

```
println( 5 * 7 );
```

When we run this program, Processing performs the multiplication operation 5 * 7 and displays the result in the console:

35

Likewise, if we enter the following statements,