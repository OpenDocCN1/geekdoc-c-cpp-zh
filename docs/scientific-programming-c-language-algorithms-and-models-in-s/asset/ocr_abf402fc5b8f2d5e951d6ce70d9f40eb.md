# Exercise 15.5 - Verify the solution of (15.3)

Verify whether the expression (15.4) for T(N) indeed resolves the equation (15.3) if the coefficient c equals 2c2 + c3/3. Suggestion: compare the coefficients of the terms of N and N log(N) on both sides of the equation.

# Exercise 15.6 - Quicksort of sorted sequences

Suppose we pass an already sorted sequence of N data in increasing order to the quicksort function. How much time does it take the function to sort it again, or better to understand it was already sorted? Does any special case have to be considered in this analysis?

# Exercise 15.7 - Quicksort with fixed division

Imagine to have programmed the Quicksort algorithm in a recursive function, such that the two subvectors that are generated of an input of size N are always of size xN and (1 - x)N, i.e., x is fixed. Using equation (15.2) verify that the computation time still grows like T(N) \(\simeq\) c N log(N), but with a coefficient equal to

\(c = \frac{c_2 + c_3 x(1 - x)}{-x \log(x) - (1 - x) \log(1 - x)}\)

Is x = 1/2 still the optimal choice? What happens for c2 = 1 and increasing c3?

Suppose we use a quicksort function, like the one of Listing 15.4, which takes a lot more time when applied to an already sorted sequence (Exercise 15.6) with respect to random sequences. In this case, it would be desirable to pass to the function mostly random sequences and avoid, even partially, ordered sequences. As the execution times of sorted sequences are very long for large N, it is easy to make mistakes when estimating the total elaboration time (Section 15.2.3) if we are not able to avoid such worst case sequences.

It would be extremely useful to make sure that the typical case coincides with the best case, i.e., that all sequences that are passed to the function are sorted in a time O(N log(N)). The easiest way to obtain this is by