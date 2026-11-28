# Program 6-31 (continued)

```
/**********************************************************************
61  */
62  /* computeWays
63  * Computes and returns the number of different possible sets
64  * of k numbers that can be chosen from a set of n numbers.
65  * The formula for this is n!
66  * ----------------
67  * k!(n-k)!
68  **********************************************************************/
69  // Note that the computation is done in a way that does not require
70  // multiplying two factorials together. This is done to prevent any
71  // intermediate result becoming so large that it causes overflow.
72  long int computeWays(int n, int k)
73  {
74      return ( factorial(n) / factorial(k) / factorial(n-k) );
75  }
76  }
77  /**********************************************************************
78  *
79  * factorial
80  * Computes and returns the factorial of the non-negative integer *
81  * passed to it. n! means n * (n-1) * (n-2) ... * 1
82  * 0! is a special case and is defined to be 1.
83  **********************************************************************/
84  // Notice that if number equals 0, the loop condition will
85  // initially be false and the loop will never be executed.
86  // This will, correctly, leave factTotal = 1.
87  long int factorial(int number)
88  {
89      long int factTotal = 1;
90
91  for (int count = number; count >= 1; count--)
92  {
93      factTotal *= count;
94  }
95  return factTotal;
96 }
```

**Program Output with Example Input Shown in Bold**
This program will tell you your probability of winning "Little Lotto".
How many numbers (1-12) are there to pick from? **10[Enter]**
How many numbers must you pick to play? **3[Enter]**
Your chance of winning the lottery is 1 chance in 120.
This is a probability of 0.0083

# High Adventure Travel Agency Case Study

The following additional case study, which contain applications of material introduced in Chapter 6, can be found on the book's companion website. It demonstrates all the steps needed to develop a modular program that calculates and itemizes charges for the vacation packages offered by the High Adventure Travel Agency.