+   - 3.2.5 What is the smallest and largest integral types in terms of values? (p. 93)
+   - 3.2.6 What is the result if your program tries to compute a value larger than your machine's maximum value? (p. 94)
+   - 3.2.7 What type is used to represent real numbers? (p. 94)
+   - 3.2.8 What are the floating-point types? (p. 94)
+   - 3.2.9 How do we write the real number 3.504 x 10^12 as a C++ literal value? (p. 94)

# 3.3 Declarations for Numeric Types

Just as with the types char and string, we can declare named constants and variables of type int and float. Such declarations use the same syntax as before, except that the literals and the names of the data types are different.

# Named Constant Declarations

In the case of named constant declarations, the literal values in the declarations are numeric instead of being characters in single or double quotes. Here are some example constant declarations that define values of type int and float. For comparison, declarations of char and string values are included.

```
const float PI = 3.14159;
const float E = 2.71828;
const int MAX_SCORE = 100;
const int MIN_SCORE = -100;
const char LETTER = 'W';
const string NAME = "Elizabeth";
```

Although character and string literals are put in quotes, literal integers and floating-point numbers are not, because there is no chance of confusing them with identifiers. Why? Because identifiers must start with a letter or underscore, and numbers must start with a digit or sign.

# SOFTWARE ENGINEERING TIP Using Named Constants

# Instead of Literals

It's a good idea to use named constants instead of literals. In addition to making your program more readable, named constants can make your program easier to modify. Suppose you wrote a program last year to compute taxes. In several places you used the literal 0.05, which was the sales tax rate at the time. Now the rate has gone up to 0.06. To change your program, you must locate every literal 0.05 and change it to 0.06. If 0.05 is used for some other reason—to compute deductions, for example—you also need to look at each place where it is used, figure out what it is used for, and then decide whether to change it. The process is much simpler if you use a named constant. Instead of using a literal constant, suppose you had declared a named constant, TAX_RATE, with a value of 0.05. To change your program, you would simply change the declaration, setting TAX_RATE equal to 0.06. This one modification automatically changes all of the tax rate computations without affecting the other places

![](bbox=[0.58, 0.61, 0.82, 0.78])