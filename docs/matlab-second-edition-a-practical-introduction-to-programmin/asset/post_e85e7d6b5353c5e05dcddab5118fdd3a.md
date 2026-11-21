
```matlab
>> binsearch(svec, 25,1,length(svec))
ans = 7
```

```matlab
>> binsearch(svec, 4,1,length(svec))
ans = 0
```

## SUMMARY

## Common Pitfalls

- Forgetting that `max` and `min` return the index of only the first occurrence of the maximum or minimum value.
- Not realizing that a data set has outliers that can drastically alter the results obtained from the statistical functions.
- When sorting a vector of structures on a field, forgetting that although only the field in question is compared in the sort algorithm, entire structures must be interchanged.
- Forgetting that a data set must be sorted before using a binary search.

## Programming Style Guidelines

- Remove the largest and smallest numbers from a large data set before performing statistical analyses, to handle the problem of outliers.
- Use `sortrows` to sort strings stored in a matrix alphabetically; for cell arrays, `sort` can be used.
- When it is necessary to iterate through a vector of structures in order based on several different fields, it may be more efficient to create index vectors based on these fields rather than sorting the vector of structures multiple times.

| MATLAB Functions and Commands | | |
|---|---|---|
| mean | union | ismember |
| var | intersect | issorted |
| std | unique | sort |
| mode | setdiff | sortrows |
| median | setxor | |

## Exercises

- 1. Experimental data values are stored in a file. Create a file in a matrix form with random values for testing. Write a script that will `load` the data, and then determine the difference between the largest and smallest numbers in the file.

> **Note**
> The function is not receiving a vector; rather, all of the values are separate arguments.

- 2. The *range* of a data set is the difference between the largest value and the smallest. A data file called *tensile.dat* stores the tensile strength of some aluminum samples. Create a test data file; read in the tensile strengths and print the minimum, maximum, and the range.

- 3. Write a function *mymin* that will receive any number of arguments and will return the minimum. For example,

```matlab
>> mymin( 3, 6, 77, 2, 99)
ans =
2
```

- 4. In a marble manufacturing plant, a quality control engineer randomly selects eight marbles from each of the two production lines and measures the diameter of each marble in millimeters. For each data set here, determine the mean, median, mode, and standard deviation using built-in functions.
Prod. line A:15.94 15.98 15.94 16.15 15.86 15.86 15.90 15.88
Prod. line B:15.96 15.94 16.10 16.10 15.92 16.00 15.96 16.02
Suppose that the desired diameter of the marbles is 16 mm. Based on the results you have, which production line is better in terms of meeting the specification? (Hint: Think in terms of the mean and the standard deviation.)

- 5. The chemical balance of a swimming pool is important for the safety of the swimmers. The pH level of a pool has been measured every day and the results are stored in a file. Create a data file to simulate these measurements; the values should be random numbers in the range from 7 to 8. Read the pH values from the file and calculate the mean and standard deviation of the pH values.

- 6. A batch of 500-ohm resistors is being tested by a quality engineer. A file called *testresist.dat* stores the resistance of some resistors that have been measured. The resistances have been stored one per line in the file. Create a data file in this format. Then, load the information and calculate and print the mean, median, mode, and standard deviation of the resistances. Also, calculate how many of the resistors are within 1% of 500 ohms.

- 7. Write a function *calcvals* that will calculate the maximum, minimum, and mean value of a vector based on how many output arguments are used to call the function. The following are examples of function calls:

```matlab
>> vec=[4 9 5 6 2 7 1 0];
>> [mmax, mmin, mmean]= calcvals(vec)
mmax =
16
mmin =
0
mmean =
6
>> [mmax, mmin]= calcvals(vec)
rmax =
16
rmin =
0
>> rmax = calcvals(vec)
rmax =
16
```

- 8. Write a script that will do the following. Create two vectors with 20 random integers in each; in one, the integers should range from 1 to 5, and in the other, from 1 to 500. For each vector, would you expect the mean and median to be approximately the same? Would you expect the standard deviation of the two vectors to be approximately the same? Answer these questions, and then use the built-in functions to find the minimum, maximum, mean, median, standard deviation, and mode of each. Do a histogram for each in a subplot. Run the script a few times to see the variations.

- 9. Write a function that will return the mean of the values in a vector, not including the minimum and maximum values. Assume that the values in the vector are unique. It is okay to use the built-in mean function. To test this, create a vector of 10 random integers, each in the range from 0 to 50, and pass this vector to the function.

- 10. A moving average of a data set x = [x1, x2, x3, x4, ..., xn] is defined as a set of averages of subsets of the original data set. For example, a moving average of every two terms would be 1/2 * (x1 + x2, x2 + x3, x3 + x4, ..., xn-1 + xn). Write a function that will receive a vector as an input argument, and will calculate and return the moving average of every two elements.

- 11. Write a function mymedian that will receive a vector as an input argument, and will sort the vector and return the median. Any built-in functions may be used, except the median function. Loops may not be used.

- 12. In statistical analyses, quartiles are points that divide an ordered data set into four groups. The second quartile, Q2, is the median of the data set. It cuts the data set in half. The first quartile, Q1, cuts the lower half of the data set in half. Q3 cuts the upper half of the data set in half. The interquartile range is defined as Q3 – Q1. Write a function that will receive a data set as a vector and will return the interquartile range.

*Eliminating or reducing noise is an important aspect of any signal processing. For example, in image processing noise can blur an image. One method of handling this is called median filtering.*

- 13. A median filter on a vector has a size; for example, a size of 3 means calculating the median of every three values in the vector. The first and last elements are left alone. Starting from the second element to the next-to-last element, every element of a vector vec(i) is replaced by the median of [vec(i – 1) vec(i) vec(i + 1)]. For example, if the signal vector is

```matlab
signal = [5 11 4 2 6 8 5 9]
```

the median filter with a size of 3 is

```matlab
medianFilter3 = [5 5 4 4 6 6 8 9]
```

Write a function to receive the original signal vector and return the median filtered vector.

- 14. Modify the function from Exercise 13 so that the size of the filter is also passed as an input argument.

- 15. What is the difference between the mean and the median of a data set if there are only two values in it?

- 16. A student missed one of four exams in a course and the professor decided to use the “average” of the other three grades for the missed exam grade. Which would be better for the student: the mean or the median if the three recorded grades were 99, 88, and 95? What if the grades were 99, 70, and 77?

- 17. A weighted mean is used when there are varying weights for the data values. For a data set given by X = { X1, X2, X3, X4, ..., Xn } and corresponding weights for each Xi, w = { W1, W2, W3, W4, ..., Wn }, the weighted mean is

```math
\frac{\sum_{i=1}^{n} X_i w_i}{\sum_{i=1}^{n} w_i}
```

For example, assume that in an economics course there are three quizzes and two exams, and the exams are weighted twice as much as the quizzes. If the quiz scores are 95, 70, and 80 and the exam scores are 85 and 90, the weighted mean would be:

```math
\frac{95 * 1 + 70 * 1 + 80 * 1 + 85 * 2 + 90 * 2}{1 + 1 + 1 + 2 + 2} = \frac{595}{7} = 85
```

Write a function that will receive two vectors as input arguments: one for the data values and one for the weights, and will return the weighted mean.

- 18. A production facility is producing some nails that are supposed to have a diameter of 0.15 inch. At five different times, 10 sample nails were measured; their diameters were stored in a file that has five lines and 10 numbers in each. First, create a data file to simulate these data. Then, write a script to print the mean and standard deviation for each of the five sets of sample nails.

- 19. The coefficient of variation is useful when comparing data sets that have quite different means. The formula is CV = (standard deviation/mean) * 100%. A history course has two different sections; their final exam scores are stored in two separate rows in a file. For example,

```text
99 100 95 92 98 89 72 95 100 100
83 85 77 62 68 84 91 59 60
```
