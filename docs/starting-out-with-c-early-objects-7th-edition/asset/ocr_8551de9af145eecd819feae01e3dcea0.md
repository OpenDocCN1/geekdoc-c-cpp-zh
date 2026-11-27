NOTE: Although some programmers make main the last function in the program, many prefer it to be first because it is the program's starting point.

# 6.4 Sending Data into a Function

CONCEPT: When a function is called, the program may send values into the function.

Values that are sent into a function are called arguments. You're already familiar with how to use arguments in a function call. In the following statement, the pow function is being called with two arguments, 2.0 and 4.0 passed to it.

```
result = pow(2.0, 4.0);
```

![](bbox=[0.05, 0.48, 0.15, 0.55])

VideoNote

# Using Function Arguments

A parameter is a special variable that holds a value being passed as an argument into a function. By using parameters, you can design your own functions that accept data this way. Here is the definition of a function that uses a parameter:

```
void displayValue(int num)
{
    cout << "The value is " << num << endl;
}
```

Notice the integer variable definition inside the parentheses (int num). The variable num is a parameter. This enables the function displayValue to accept an integer value as an argument. Program 6-8 is a complete program that uses this