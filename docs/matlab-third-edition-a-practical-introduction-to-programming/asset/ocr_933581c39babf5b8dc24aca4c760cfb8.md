approximately the same? Would you expect the standard deviation of the two vectors to be approximately the same? Answer these questions and then use the built-in functions to find the minimum, maximum, mean, median, standard deviation, and mode of each. Do a histogram for each in a subplot. Run the script a few times to see the variations.

+   7. Write a function that will return the mean of the values in a vector, not including the minimum and maximum values. Assume that the values in the vector are unique. It is okay to use the built-in **mean** function. To test this, create a vector of 10 random integers, each in the range from 0 to 50, and pass this vector to the function.

+   8. A moving average of a data set x = [x1, x2, x3, x4, ..., xn] is defined as a set of averages of subsets of the original data set. For example, a moving average of every two terms would be 1/2 * [x1 + x2, x2 + x3, x3 + x4, ..., xn-1 + xn]. Write a function that will receive a vector as an input argument, and will calculate and return the moving average of every two elements.

Eliminating or reducing noise is an important aspect of any signal processing. For example, in image processing noise can blur an image. One method of handling this is called median filtering.

+   9. A median filter on a vector has size; for example, a size of 3 means calculating the median of every three values in the vector. The first and last elements are left alone. Starting from the second element to the next-to-last element, every element of a vector vec(i) is replaced by the median of [vec(i-1) vec(i) vec(i+1)]. For example, if the signal vector is
+   ```
+   signal = [5 11 4 2 6 8 5 9]
+   ```
+   the median filter with a size of 3 is
+   ```
+   medianfilter3 = [5 5 4 6 6 8 9]
+   ```
+   Write a function to receive the original signal vector and return the median filtered vector.

+   10. Modify the *medianfilter3* function so that the size of the filter is also passed as an input argument.

+   11. What is the difference between the mean and the median of a data set if there are only two values in it?

+   12. A student missed one of four exams in a course and the professor decided to use the “average” of the other three grades for the missed exam grade. Which would be better for the student: the mean or the median if the three recorded grades were 99, 88, and 95? What if the grades were 99, 70, and 777?

+   13. A **weighted mean** is used when there are varying weights for the data values. For a data set given by x = [x1, x2, x3, ..., xn] and corresponding weights for each x_i, w = [w1, w2, w3, ..., wn], the weighted mean is \(\frac{\sum_{i=1}^{n} x_i w_i}{\sum_{i=1}^{n} w_i}\)

For example, assume that in an economics course there are three quizzes and two exams, and the exams are weighted twice as much as the quizzes. If the quiz