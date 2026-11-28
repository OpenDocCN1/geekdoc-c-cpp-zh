+   43) A) The statement result = ++(num1 + num2); is invalid.
+   B) The while loop tests the variable again before any values are stored in it.
+   The while loop is missing its opening and closing braces.

+   45) A) The expression tested by the do-while loop should be choice == 1 instead of choice = 1.
+   B) The variable total is not initialized to 0.
+   The while loop does not change the value of count, so it iterates an infinite number of times.

# Chapter 6

+   1. header
+   3. showValue(5);
+   5. arguments
+   7. value
+   9. local
+   11. Global
+   13. local
+   15. return
+   17. last
+   19. reference
+   21. reference
+   23. parameter lists

25. Arguments appear in the parentheses of a function call. They are the actual values passed to a function. Parameters appear in the parentheses of a function heading. They are the variables that receive the arguments.

27. Function overloading means including more than one function in the same program that has the same name. C++ allows this providing the overloaded functions can be distinguished by having different parameter lists.

29. You want the function to change the value of a variable that is defined in the calling function.

31. Yes, but within that function only the local variable can be “seen” and accessed.

```
33. double half(double value)
{
    return value / 2;
}
```

```
35. void timesTen(int num)
{
    cout << num * 10;
}
```