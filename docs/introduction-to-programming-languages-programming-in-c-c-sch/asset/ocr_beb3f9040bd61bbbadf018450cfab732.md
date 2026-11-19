| (6, 9) | 3 | 3 |
| --- | --- | --- |
| (10, 5) | 5 | 5 |
| (0, 4) | 4 | 4 |
| (5, 7) | 1 | 1 |
| (8, 29) | 1 | 1 |

We find that the actual output equals the expected output in all these test cases. Now the question is, is this program correct?

As we know, testing can never prove the correctness of a program unless all possible test cases have been used to test the program. However, a set of test cases that can cover different parts of the program can certainly increase the confidence of the correctness of the program.

Now we apply structural testing to generate systematically a better set of test cases. We assume that we aim at covering all the branches in the gcd function. To make sure we cover all branches, we first draw the function's flowchart, as shown in Figure 1.10. A flowchart is an abstraction of a program that outlines the control flows of the program in a graphic form. In the flowchart in Figure 1.10, each branch is marked with a circled number.

![](bbox=[0.245, 0.415, 0.735, 0.635])

# Figure 1.10. Flowchart of gcd function.

To obtain a good coverage of the branches, we need to analyze the features of the input domain of the program. For the given program, the input domain has the following features:

+   - The program takes two nonnegative integers as input. The boundary value is 0.
+   - The branches of the program are controlled by the relative values of a pair of integers. We should consider choosing equal and unequal pairs of numbers.
+   - The great common divisors are related to the divisibility of integers, or the prime and nonprime numbers. We should choose some prime numbers and some nonprime numbers.

On the basis of the analysis, we can choose, for example, these values for both i and j: boundary value 0, two prime numbers 2 and 3, and two nonprime numbers 9 and 10.

The combination of the two inputs generates the following input cases: