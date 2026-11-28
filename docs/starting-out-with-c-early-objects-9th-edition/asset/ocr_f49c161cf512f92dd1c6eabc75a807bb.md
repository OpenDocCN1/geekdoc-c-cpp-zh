Because some instructors prefer that you list only the data type for each parameter in a function prototype, while others prefer that you list both the data type and name, we use both versions throughout this book. Your instructor will tell you which version to use.

> NOTE: Your instructor will also tell you what to call the function parameters. In this text, the values that are passed into a function are called arguments, and the variables that receive those values are called parameters. However, there are several variations of these terms in use. Some call the arguments actual parameters and the parameters formal parameters. Others use the terms actual arguments and formal arguments. Regardless of which set of terms you use, it is important to be consistent.

In Program 6-6 the displayValue function is called in line 11 of main with the argument 5 inside the parentheses. The number 5 is passed into num, which is displayValue's parameter. This is illustrated in Figure 6-6.

![](bbox=[0.12, 0.34, 0.88, 0.51])

Any argument listed inside the parentheses of a function call is copied into the function's parameter variable. In essence, parameter variables are initialized to the value of the corresponding arguments passed to them when the function is called. Program 6-7 shows the function displayValue being called several times with a different argument passed each time.

```
Program 6-7

1 // This program demonstrates a function with a parameter.
2 #include <iostream>
3 using namespace std;
4
5 // Function prototype
6 void displayValue(int num);
7
8 int main()
9 {
10    cout << "I am passing several values to displayValue.\n";
11    displayValue(5);   // Call displayValue with argument 5
12    displayValue(10);  // Call displayValue with argument 10
13    displayValue(2);   // Call displayValue with argument 2
14    displayValue(16);  // Call displayValue with argument 16
15    cout << "Now I am back in main.\n";
16    return 0;
17 }
```