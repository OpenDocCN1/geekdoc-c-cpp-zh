![](bbox=[0.125, 0.105, 0.875, 0.165])

FIGURE 10.12 Using the MAXLOC function on the spreadsheet.

Prior to the Function statement, you see Option Base 1. This is called a declaration statement. Although not mandatory, it is typically placed at the beginning of a macro and, as was the case for comments, it is non-executable. It indicates that the index or subscript of all arrays starts at one, not zero, which is the default. Most mathematical descriptions use 1-based subscripting, whereas computer languages such as C/C++ and Python use 0-based. Other packages/languages, such as MATLAB® and Fortran, use 1-based indexing. With the Option Base 1 declaration, VBA gives you the choice.

The function first checks the number of items in each array argument and returns an error message if they are not equal. This is accomplished using the Count property and a two-way If structure. The El part of the If structure handles the normal case. First, the maximum element in the data1 array is found by borrowing the Max function from the spreadsheet environment. Then, via a For loop, the item matching the maximum and its location, maxi, are determined. Finally, using the max1 location, that element from the data2 array is assigned to the function name, MAXLOC. One note: If there is more than one maximum (equal values) in data1, the function will proceed with the location of the first one.

Figure 10.12 illustrates the implementation of the MAXLOC function. Notice the M2 formula in the Formula Bar. If instead one of the argument ranges is reduced by one cell, the error message shows up in cell M2. Also, with multiple rows of data, the formula can be copied down to provide the correct result for each row. This is illustrated in Figure 10.13.

The point of Figure 10.13 is that, if we were only going to carry out the calculation once, we could do so by inspection and a simple pointer formula. The value of the function comes through multiple applications. Imagine, for example, if we had a block of several hundred or thousand rows of data like those presented in the figure. Using the MAXLOC function, with one double-click of the fill handle in cell M2, all the 100 or 1,000 values would be calculated and displayed immediately. That is a big payoff!

![](bbox=[0.125, 0.795, 0.875, 0.885])

FIGURE 10.13 Multiple use of the MAXLOC function by copying down.