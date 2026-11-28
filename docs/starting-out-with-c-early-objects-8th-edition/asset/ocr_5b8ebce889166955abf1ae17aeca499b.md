Here is the statement in line 17, which calls the sum function, passing value1 and value2 as arguments.

```
total = sum(value1, value2);
```

This statement assigns the value returned by the sum function to the total variable. In this case, the function will return 60. Figure 6-11 shows how the arguments are passed into the function and how a value is passed back from the function.

# Figure 6-11

![](bbox=[0.24, 0.26, 0.72, 0.4])

When you call a value-returning function, you usually want to do something meaningful with the value it returns. Program 6-11 shows a function's return value being assigned to a variable. This is commonly how return values are used, but you can do many other things with them as well. For example, the following code shows a math expression that uses a call to the sum function:

```
int x = 10, y = 15;
double average;
average = sum(x, y) / 2.0;
```

In the last statement, the sum function is called with x and y as its arguments. The function's return value, which is 25, is divided by 2.0. The result, 12.5, is assigned to average. Here is another example:

```
int x = 10, y = 15;
cout << "The sum is " << sum(x, y) << endl;
```

This code sends the sum function's return value to cout so it can be displayed on the screen. The message “The sum is 25” will be displayed.

Remember, a value-returning function returns a value of a specific data type. You can use the function’s return value anywhere that you can use a regular value of the same data type. This means that anywhere an int value can be used, a call to an int value-returning function can be used. Likewise, anywhere a double value can be used, a call to a double value-returning function can be used. The same is true for all other data types.

Let’s look at another example. Program 6-12, which calculates the area of a circle, has two functions in addition to main. One of the functions is named square, and it returns the square of any number passed to it as an argument. The square function is called in a mathematical statement. The program also has a function named getRadius, which prompts the user to enter the circle’s radius. The value entered by the user is returned from the function.