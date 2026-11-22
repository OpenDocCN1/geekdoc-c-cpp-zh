Define a function for each variable in the formula. For example, function calc_h would compute the rate of heat transfer, calc_k would figure the coefficient of thermal conductivity, calc_a would find the cross-sectional area, and so on.

Develop a driver function that interacts with the user in the following way:

```
Respond to the prompts with the data known. For the
unknown quantity, enter a question mark (?).
Rate of heat transfer (watts) >> 755.0
Coefficient of thermal conductivity (W/m-K) >> 0.8
Cross-sectional area of conductor (m^2) >> 0.12
Temperature on one side (K) >> 298
Temperature on other side (K) >> ?
Thickness of conductor (m) >> 0.0003
```

```
H = KA (T2 - T1) / X
```

```
Temperature on the other side is 274 K.
H = 755.0 W T2 = 298 K
K = 0.800 W/m-K T1 = 274 K
A = 0.120 m^2 X = 0.0003 m
```

(Hint: Input of the question mark when looking for a number will cause scanf to return a value of 0. Be sure to check for this, and then scan the question mark into a character variable before proceeding with the remaining prompts.)

+   7. The square root of a number N can be approximated by repeated calculation using the formula

```
NG = 0.5(LG + N/LG)
```

where NG stands for next guess and LG stands for last guess. Write a function that calculates the square root of a number using this method. The initial guess will be the starting value of LG. The program will compute a value for NG using the formula given. The difference between NG and LG is checked to see whether these two guesses are almost identical. If they are, NG is accepted as the square root; otherwise, the next guess (NG) becomes the last guess (LG) and the process is repeated (another value is computed for NG, the difference is checked, and so on). The loop should be repeated until the difference is less than 0.005. Use an initial guess of 1.0. Write a driver function and test your square root function for the numbers 4, 120.55, 88, 361.01, 10000, and 0.25.

+   8. InternetLite Corporation is an Internet service provider that charges customers a flat rate of $7.99 for up to 10 hours of connection time. Additional hours or partial hours are charged at $1.99 each. Write a function charges that computes the total charge for a customer based on the number of hours