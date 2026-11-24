The final statement looks confusing mathematically, but makes perfect sense in C. It's known as an increment statement. At the current point in time, age is 20, so the expression

age + 1 is the same as 20 + 1, which evaluates to 21. Then, we simply change the value of the variable on the left (age) to 21. Our final picture is:

![](bbox=[0.22, 0.21, 0.48, 0.26])

Note that the value 20 is no longer stored anywhere.

# 6.3 Printing the values of variables and expressions

# Percent Codes for Types

In our first program, we only printed the characters we typed in directly. For example, if we wanted to print out the value of the variable age in the last example, the following:

```
int age;
age = 20;
age = age + 1;
printf("age");
```

would literally print out the word “age” instead of printing out the number 21.

In order to print out the value of a variable in C, we just utilize the format code that corresponds to the type of the variable. %d is the format code for the type int. Here is a table with the most common format codes:

| Type | Format Code |
| :--- | :--- |
| int | %d |
| char | %c |
| float | %f |
| double | %lf (for printf, %f also works) |

# Printing Out the Value of One Variable

To utilize these codes, we create our printf as we normally do, but in the location where we want the value of a variable to print out, we put its corresponding percent