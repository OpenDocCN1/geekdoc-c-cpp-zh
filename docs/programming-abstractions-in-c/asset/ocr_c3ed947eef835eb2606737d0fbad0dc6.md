number that has the same digits in the reverse order, as illustrated by this sample run:

![](bbox=[0.392, 0.17, 0.81, 0.25])

9. Every positive integer greater than 1 can be expressed as a product of prime numbers. This factorization is unique and is called the *prime factorization*. For example, the number 60 can be decomposed into the factors 2 x 2 x 3 x 5, each of which is prime. Note that the same prime can appear more than once in the factorization.

Write a program to display the prime factorization of a number _n_, as illustrated by the following sample run:

![](bbox=[0.392, 0.4, 0.81, 0.48])

10. In 1979, Douglas Hofstadter, Professor of Cognitive Science at the University of Indiana, wrote *Gödel, Escher, Bach*, which he described as “a metaphorical fugue on minds and machines in the spirit of Lewis Carroll.” The book won the Pulitzer Prize for Literature and has over the years become one of the classics of computer science. Much of its charm comes from the mathematical oddities and puzzles it contains, many of which can be expressed in the form of computer programs. Of these, one of the most interesting concerns the sequence of numbers formed by repeatedly executing the following rules for some positive integer _n_:

+   - If _n_ is equal to 1, you’ve reached the end of the sequence and can stop.
+   - If _n_ is even, divide it by two.
+   - If _n_ is odd, multiply it by three and add one.

Although it also goes by several other names, this sequence is often called the *hailstone sequence* because the values tend to go up and down before coming back to 1, much as hailstones do in the clouds in which they form.