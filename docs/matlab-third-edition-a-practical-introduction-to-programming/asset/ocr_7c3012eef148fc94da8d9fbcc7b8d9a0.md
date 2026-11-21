scores are 95, 70, and 80, and the exam scores are 85 and 90, the weighted mean would be:

\frac{95 * 1 + 70 * 1 + 80 * 1 + 85 * 2 + 90 * 2}{1 + 1 + 1 + 2 + 2} = \frac{596}{7} = 85

Write the function that will receive two vectors as input arguments: one for the data values and one for the weights, and will return the weighted mean.

# 14. The **coefficient of variation** is useful when comparing data sets that have quite different means. The formula is CV = (standard deviation/mean) * 100%. A history course has two different sections; their final exam scores are stored in two separate rows in a file. For example:

99 100 95 92 98 89 72 95 100 100 83 85 77 62 68 84 91 59 60

Create the data file, read the data into vectors, and then use the CV to compare the two sections of this course.

# 15. Write a function `allparts` that will read in lists of part numbers for parts produced by two factories. These are contained in data files called `xqparts.dat` and `qzparts.dat`. The function will return a vector of all parts produced, in sorted order (with no repeats). For example, if the file `xqparts.dat` contains

123 145 111 333 456 102

and the file `qzparts.dat` contains

876 333 102 456 903 111

calling the function would return the following:

```
>> partslist = allparts partslist = 102 111 123 145 333 456 876 903
```

# 16. The set functions can be used with cell arrays of strings. Create two cell arrays to store (as strings) course numbers taken by two students. For example:

```
s1 = {'EC 101', 'CH 100', 'MA 115'};
s2 = {'CH 100', 'MA 112', 'BI 101'};
```

Use a set function to determine which courses the students have in common.

# 17. A vector v is supposed to store unique random numbers. Use set functions to determine whether or not this is true.

# 18. A function `generatevec` generates a vector of n random integers (where n is a positive integer), each in the range from 1 to 100, but all of the numbers in the vector must be different from each other (no repeats). So, uses **rand** to generate the vector and then uses another function `allidiff` that will return **logical 1** for true if all of the numbers in the vector are different, or **logical 0** for false if not in order to check. The `generatevec` function keeps looping until it does generate a vector with n non-repeating integers. It