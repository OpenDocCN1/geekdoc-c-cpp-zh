For example, if you write the following statement, your final grade results will most likely be inaccurate:

```
determineFinalGrade(94.5, 35, 'A');
```

> >> In C++, a value you pass to a function will be cast to the correct type (if possible). For example, you can pass an int to a function whose parameter is a double because C++ automatically promotes int to double. However, if you send a variable to a function and that variable cannot be automatically cast to the expected type (as indicated in the parameter list), data may be lost, incorrect results may be produced, or the program may refuse to run.

# PITFALL: ASSUMING THAT AN UNUSED RETURN VALUE HAS AN EFFECT

You are never required to use the value returned from a function. Intending to use the value but failing to do so is a logical error. When you call a function, do not assume that any actions within the function have an effect in main(). If a function returns a value and you want to use that value in the calling function, then you must explicitly do so.

![](bbox=[0.18, 0.46, 0.35, 0.5])

# TWO TRUTHS AND A LIE: AVOIDING COMMON ERRORS WHEN USING FUNCTIONS

+   1. A function's declaration must agree with the function header in terms of return type, identifier, and data types in the parameter list.
+   2. When you call a function, you must include the argument type.
+   3. A function header and declaration both include the return type, but the call does not.

The false statement is #2. When you call a function, you must include the argument list—not the argument type.

# USING OBJECTS AS PARAMETERS TO, AND AS RETURN TYPES OF, FUNCTIONS

A function can contain a variety of combinations of actions. Some functions contain local variables declared within the function body. Some functions return and receive nothing. Others return values, receive values, or both. Functions may receive any number of variables as parameters but may return, at most, only one value; therefore they can return only one type.

Any action you can perform with a simple, scalar variable within a function—such as declaring the variable locally, using it as a parameter, or returning it—you can also perform with an object. The program shown in Figure 6-21 shows a Customer structure containing two public fields, custID and custName. A main() function declares a Customer object and two functions. One function takes no parameters but gets data for a Customer, returning a filled Customer object to the main() function, and one function takes a Customer parameter and