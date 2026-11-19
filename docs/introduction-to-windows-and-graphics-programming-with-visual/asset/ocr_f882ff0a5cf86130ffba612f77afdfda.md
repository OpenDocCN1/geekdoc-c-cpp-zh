```
The initial set of values in aMatrix
1.00 1.00 1.00 1.00
2.00 2.00 2.00 2.00
3.00 3.00 3.00 3.00
4.00 4.00 4.00 4.00
These are the values for aVector
1.00
2.00
3.00
4.00
These are the multiplication results in bVector
10.00
20.00
30.00
40.00
```

# Figure 2.7 Output Window for Multiply

vectors. The results of the multiplication are loaded into bVector by MatrixMult during the calculations. This can be seen in the prototype of MatrixMult shown in lines 37–49. In line 37, MPtr is declared as the matrix pointer, and aVecPtr and bVecPtr are declared as the vector pointers for use in the function. The double precision variable RunSum is set to zero in line 42 and serves as a running summation variable while the nested for loops of lines 41–48 carry out the multiplication. Line 45 is critical and creates the running sum for each row using pointers to the entries in the matrix and vector. Line 47 then uses the pointer to the bVector to store each result value from RunSum. Before another running sum is made, RunSum is reset to zero in line 42. After MatrixMult has executed and a keystroke is received, main() outputs the resulting product in bVector using the for loop of lines 30–33. The final display window after the matrix multiplication is shown in Figure 2.7.