# Program 6-7 (continued)

# Program Output

```
I am passing several values to displayValue.
The value is 5
The value is 10
The value is 2
The value is 16
Now I'm back in main.
```

In lines 11–14 of Program 6-7 the displayValue function is called four times, and each time num takes on a different value. Any expression whose value could normally be assigned to num may be used as an argument. For example, the following function call would pass the value 8 to num:

```
displayValue(3 + 5);
```

When a function is called, it is best if each argument passed to it has the same data type as the parameter receiving it. However, it is possible to send an argument with a different data type. In this case, the argument will be promoted or demoted to match the data type of the parameter receiving it. Be very careful if you do this, as you may introduce a hard to find bug. For example, the displayValue function in Program 6-7 has an integer parameter, which means it expects to receive an integer value. If the function is called as shown here,

```
displayValue(4.7);
```

the argument will be truncated and the integer 4 will be stored in the parameter num.

Often it is useful to pass several arguments into a function. Program 6-8 includes a function that has three parameters. Look carefully at how these parameters are defined in the function header in line 27, as well as in the function prototype in line 6. In this case the prototype lists variable names along with the data types of the function's parameters. This makes the prototype look exactly like the function header except that the prototype *must* end with a semicolon and the function header *must not* end with a semicolon.

```
// Prototype
void showSum(int num1, int num2, int num3); // Ends with ;

// Function header
void showSum(int num1, int num2, int num3) // NO ;
```

Notice also that the call to the function in line 18 must now send three arguments to the function.

```
showSum(value1, value2, value3);
```