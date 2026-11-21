```
rmax=
16
rmin=
0
>> rmax = calcvals(vec)
rmax=
16
```

+   8. Write a script that will do the following. Create two vectors with 20 random integers in each; in one, the integers should range from 1 to 5, and in the other, from 1 to 500. For each vector, would you expect the mean and median to be approximately the same? Would you expect the standard deviation of the two vectors to be approximately the same? Answer these questions, and then use the built-in functions to find the minimum, maximum, mean, median, standard deviation, and mode of each. Do a histogram for each in a subplot. Run the script a few times to see the variations.

+   9. Write a function that will return the mean of the values in a vector, not including the minimum and maximum values. Assume that the values in the vector are unique. It is okay to use the built-in mean function. To test this, create a vector of 10 random integers, each in the range from 0 to 50, and pass this vector to the function.

+   10. A moving average of a data set x = (x1, x2, x3, x4, ..., xn) is defined as a set of averages of subsets of the original data set. For example, a moving average of every two terms would be 1/2 * (x1 + x2, x2 + x3, x3 + x4, x4 + x5, ..., xn-1 + xn). Write a function that will receive a vector as an input argument, and will calculate and return the moving average of every two elements.

+   11. Write a function mymedian that will receive a vector as an input argument, and will sort the vector and return the median. Any built-in functions may be used, except the median function. Loops may not be used.

+   12. In statistical analyses, quartiles are points that divide an ordered data set into four groups. The second quartile, Q2, is the median of the data set. It cuts the data set in half. The first quartile, Q1, cuts the lower half of the data set in half. Q3 cuts the upper half of the data set in half. The interquartile range is defined as Q3 – Q1. Write a function that will receive a data set as a vector and will return the interquartile range.

Eliminating or reducing noise is an important aspect of any signal processing. For example, in image processing noise can blur an image. One method of handling this is called median filtering.

+   13. A median filter on a vector has a size; for example, a size of 3 means calculating the median of every three values in the vector. The first and last elements are left alone. Starting from the second element to the next-to-last element, every element of a vector vec(i) is replaced by the median of [vec(i – 1) vec(i) vec(i + 1)]. For example, if the signal vector is

```
signal = [5 11 4 2 6 8 5 9]
```