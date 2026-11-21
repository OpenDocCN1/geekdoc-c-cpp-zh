were added to the if statement, and Figure 3-17 shows the output after the inclusion of the parentheses.

![](bbox=[0.05, 0.2, 0.45, 0.33])

# Figure 3-17 Correct results when parentheses are added to MovieDiscount program

> **TIP** You can use parentheses for clarity even when they are not required. For example, the following expressions both evaluate a || b && c first:
> a || b && c
> (a || b) && c
> If the version with parentheses makes your intentions clearer, you should use it.

> **NOTE** In Chapter 2, you controlled arithmetic operator precedence by using parentheses. Appendix A describes the precedence of every C# operator. For example, in Appendix A you can see that the comparison operators < and >= have higher precedence than both && and ||.

# T T F TWO TRUTHS AND A LIE: USING COMPOUND EXPRESSIONS IN IF STATEMENTS

+   1. If a is true and b and c are false, then the value of a || b && c is true.
+   2. If a is true and c and f are false, then the value of c || d && f is true.
+   3. If g is true and h and i are false, then the value of g || h && i is true.

This false statement is #2. If a is true and c and f are false, then the value of c || d && f is false because you evaluate c || d first. c is false, so d is evaluated. d is true, so c || d is true. Then true && f is evaluated and found to be false because f is false.