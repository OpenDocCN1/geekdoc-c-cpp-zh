# Explanation

Notice that the series of random numbers for Y in this example is different each time the program runs. This demonstrates one advantage of using random number CALL routines instead of random number functions: you can have complete control over the seed values. If you look closely at the values for X in the following listing, you will notice that the three values of X in the first three observations corresponding to the first three random numbers produced in Program 9.1 (X in observation 1; Y in observation 1; X in observation 2).

```
Listing of data set RAN_CALL - First run

Seed1      Seed2      n    x        y

523580480  911504187  1    0.24381  0.42445
192146343  1784774646 2    0.08948  0.83110
822902235  166306989  3    0.38319  0.07744

Listing of Data Set RAN_CALL - Second Run

Seed1      Seed2      n    x        y

523580480  911504187  1    0.24381  0.42445
192146343  1784774646 2    0.08948  0.83110
822902235  166306989  3    0.38319  0.07744
```

# Functions That Generate Uniform Random Numbers

# Function: RANUNI

Purpose: To generate a random number where each value is equally likely. The function generates uniform random numbers between 0 to 1 (note that the values 0 and 1 will never occur). By appropriate scaling, you can produce random numbers in any range you choose.

Note: UNIFORM is another name for this function.

Syntax: RANUNI ( seed )

seed is a number less than 2,147,483,647 (2^31 - 1). Every random number function needs to start with a seed, which is used to generate the first random number, and a new seed for the next time the function is executed. If the seed is less than or equal to 0, you will obtain a different series of