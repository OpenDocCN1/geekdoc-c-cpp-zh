FIGURE 6.1 Referencing a Variable Through a Pointer

![](bbox=[0.38, 0.11, 0.76, 0.18])

unary address-of operator & to variable m to get its address, which is then stored in itemp.

```
itemp = &m; /* Store address of m in pointer itemp */
```

This is the same & operator that we have applied to variables in the input list of a scanf statement.

Figure 6.1 is a diagram of the situation that results after the above assignment assuming that variable m is associated with memory cell 1024. Because it makes no difference to a program which memory cell is used, we represent the address in a pointer by drawing an arrow from the pointer (itemp) to the variable (m) that it points to.

> indirect reference accessing the contents of a memory cell through a pointer variable that stores its address

# Indirect Reference

The label below the arrow in Fig. 6.1 shows that we can use *itemp to reference the cell selected by pointer itemp. When the unary indirection operator * is applied to a pointer variable, it has the effect of following the pointer referenced by its operand. This provides an indirect reference to the cell that is selected by the pointer variable. Table 6.1 shows the values of some pointer references for Fig. 6.1.

# EXAMPLE 6.2

For the declarations shown earlier, the statement

```
*itemp = 35;
```

stores 35 in the variable m that is pointed to by itemp. The statement

```
printf("%d", *itemp);
```

displays the new value of m (35). The statement

```
*itemp = 2 * (*itemp);
```

doubles the value currently stored in m, the variable pointed to by itemp. Note that the parentheses are inserted for clarity but are not needed.

| Reference | Cell Referenced | Cell Type (Value) |
|---|---|---|
| itemp | gray shaded cell | pointer (1024) |
| *itemp | cell in color | int (25) |