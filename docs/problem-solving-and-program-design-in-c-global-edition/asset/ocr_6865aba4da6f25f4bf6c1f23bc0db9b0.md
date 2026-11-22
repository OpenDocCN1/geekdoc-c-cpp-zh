pass pointers of appropriate types. Now we need to study how the function manipulates these pointers in order to send back multiple results. The statements in function separate that cause the return of results follow.

```
*signp = '-';
*signp = ' ';
*signp = '+';
*wholep = floor(magnitude);
*fracp = magnitude - *wholep;
```

In each case, the name of the formal parameter is preceded by the indirection operator *. Recall that when the unary * operator is applied to a reference that is of some pointer type, it has the effect of following the pointer referenced by its operand.

For the data pictured in Fig. 6.6, the statement

```
*signp = '+';
```

follows the pointer in signp to the cell that function main calls sn and stores in it the character '+'. The statement

```
*wholep = floor(magnitude);
```

follows the pointer in wholep to the cell called wh1 by main and stores the integer 35 there. Similarly, the statement

```
*fracp = magnitude - *wholep;
```

uses two indirect references: One accesses the value in main's local variable wh1 through the pointer wholep, and another accesses fr of main through the pointer fracp to give the final output argument the value 0.817.

# Meanings of * Symbol

We have now seen three distinct meanings of the symbol *. In Chapter 2, we studied its use as the binary operator meaning multiplication. Function separate introduces two additional meanings. The * in the declarations of the function's formal parameters are part of the names of the parameters' data types. These *s should be read as “pointer to.” Thus the declaration

```
char *signp;
```

tells the compiler that the type of parameter signp is “pointer to char.”

The * has a completely different meaning when it is used as the unary indirection operator in the function body. Here it means “follow the pointer.” Thus, when used in a reference, *signp means follow the pointer in signp. Notice that when the data type of the reference *signp is char, the data type of *wholep is int, and the data type of *fracp is double.