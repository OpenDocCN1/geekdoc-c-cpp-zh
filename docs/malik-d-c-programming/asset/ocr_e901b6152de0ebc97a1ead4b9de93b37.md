# **Sample Run:** In this sample run, the user input is shaded.

```
Line 12: Is T a lowercase letter? 0
Line 13: Uppercase a is A
Line 14: 4.5 to the power 6.0 = 8303.77
Line 15: Enter two decimal numbers: 24.7 3.8
Line 18: 24.70 to the power of 3.80 = 195996.55
Line 19: 5.0 to the power of 4 = 625.00
Line 21: firstNum = 8290.60
Line 23: Absolute value of -32 = 32
Line 24: Square root of 28.00 = 5.29
```

This program works as follows. The statements in Lines 1 to 4 include the header files that are necessary to use the functions used in the program. The statements in Lines 8 to 10 declare the variables used in the program. The statement in Line 11 sets the output of decimal numbers in fixed decimal format with two decimal places. The statement in Line 12 uses the function `islower` to determine and output whether ch is a lowercase letter. The statement in Line 13 uses the function `toupper` to output the uppercase letter that corresponds to 'a', which is `A`. Note that the function `toupper` returns an `int` value. Therefore, the value of the expression `toupper('a')` is 65, which is the ASCII value of 'A'. To print the character `A` rather than the value 65, you need to apply the cast operator as shown in the statement in Line 13. The statement in Line 14 uses the function `pow` to output 4.5^6.0. In C++ terminology, it is said that the function `pow` is called with the parameters 4.5 and 6.0. The statements in Lines 15 to 17 prompt the user to enter two decimal numbers and store the numbers entered by the user in the variables `firstNum` and `secondNum`. In the statement in Line 18, the function `pow` is used to output `firstNum^secondNum`. In this case, the function `pow` is called with the parameters `firstNum` and `secondNum` and the values of `firstNum` and `secondNum` are passed to the function `pow`. The other statements have similar meanings. Once again, note that the program includes the header files `cctype` and `cmath`, because it uses the functions `islower`, `toupper`, `pow`, `abs`, and `sqrt` from these header files.

# # User-Defined Functions

As Example 6-1 illustrates, using functions in a program greatly enhances the program's readability because it reduces the complexity of the function `main`. Also, once you write and properly debug a function, you can use it in the program (or different programs) again and again without having to rewrite the same code repeatedly. For instance, in Example 6-1, the function `pow` is used more than once.

Because C++ does not provide every function that you will ever need and designers cannot possibly know a user's specific needs, you must learn to write your own functions.