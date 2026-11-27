
## 6.4 Sending Data into a Function

CONCEPT: When a function is called, the program may send values into the function.

Values that are sent into a function are called arguments. You're already familiar with how to use arguments in a function call. In the following statement, the pow function is being called with two arguments, 2.0 and 4.0 passed to it.

```
result = pow(2.0, 4.0);
```

![](img/c9f24889fd2f47832bbfd58a740f2229_537_0.png)

### Using Function Arguments

A parameter is a special variable that holds a value being passed as an argument into a function. By using parameters, you can design your own functions that accept data this way. Here is the definition of a function that uses a parameter:

```
void displayValue(int num)
{
    cout << "The value is " << num << endl;
}
```

Notice the integer variable definition inside the parentheses (int num). The variable num is a parameter. This enables the function displayValue to accept an integer value as an argument. Program 6-8 is a complete program that uses this function.

NOTE: In this text, the values that are passed into a function are called arguments, and the variables that receive those values are called parameters. There are several variations of these terms in use. Some call the arguments actual parameters, and call the parameters formal parameters. Others use the terms actual arguments and formal arguments. Regardless of which set of terms you use, it is important to be consistent.

### Program 6-6

```
// This program demonstrates a function with a parameter.
#include <iostream>
using namespace std;

// Function prototype
void displayValue(int num);

int main()
{
    cout << "I am passing 5 to displayValue.\n";
    displayValue(5); // Call displayValue with argument 5
    cout << "Now I am back in main.\n";
    return 0;
}

//************************************************************
// Definition of function displayValue. *
// This function displays its integer *
// parameter. *
//************************************************************
void displayValue(int num)
{
    cout << "The value is " << num << endl;
}
```

```
Program Output

I am passing 5 to displayValue.
The value is 5
Now I am back in main.
```

Notice the function prototype for displayValue in line 6:

```
void displayValue(int num); // Function prototype
```

It lists both the data type and the name of the function's parameter variable. However, it is not actually necessary to list the name of the parameter variable inside the parentheses. Only the data type of the variable is required. The function prototype could have been written like this:

```
void displayValue(int); // Function prototype
```

Because some instructors prefer that you list only the data type for each parameter in a function prototype, while others prefer that you list both the data type and name, we use both versions throughout this book. Your instructor will tell you which version to use.

In Program 6-6 the displayValue function is called in line 11 of main with the argument 5 inside the parentheses. The number 5 is passed into num, which is displayValue's parameter. This is illustrated in Figure 6-6.

### Figure 6-6

![](img/c9f24889fd2f47832bbfd58a740f2229_540_0.png)

Any argument listed inside the parentheses of a function call is copied into the function's parameter variable. In essence, the value of the argument is assigned to the parameter variable. Initializing parameters with the value of the arguments passed to them when the function is called. Program 6-7 shows the function displayValue being called several times with a different argument passed each time.

### Program 6-7

```
// This program demonstrates a function with a parameter.
#include <iostream>
using namespace std;

// Function prototype
void displayValue(int num);

int main()
{
   cout << "I am passing several values to displayValue.\n";
   displayValue(5);     // Call displayValue with argument 5
   displayValue(10);    // Call displayValue with argument 10
   displayValue(20);    // Call displayValue with argument 20
   displayValue(50);    // Call displayValue with argument 50
   cout << "Now I am back in main.\n";
   return 0;
}
//***********************************************************
// Definition of function displayValue. *
// This function accepts an integer argument *
// whose value is displayed. *
//***********************************************************
void displayValue(int num)
{
   cout << "The value is " << num << endl;
}
```

Program Output
I am passing several values to displayValue.
The value is 5
The value is 10
The value is 20
The value is 50
Now I am back in main.

In lines 11-14 of Program 6-7, the displayValue function is called four times, and each time num takes on a different value. Any expression whose value could normally be assigned to num may be used as an argument. For example, the following function call would pass the value 8 into num:
displayValue(4 * 2);

When a function is called, it is best if each argument passed to it has the same data type as the parameter receiving it. However, it is possible to send an argument with a different data type. In this case, the argument will be promoted or demoted to match the data type of the parameter receiving it. Be very careful if you do this, as you may introduce a hard-to-find bug. For example, the displayValue function in Program 6-7 has an integer parameter, which means it expects to receive an integer value. If the function is called as shown here,

The argument will be truncated and the integer 4 will be stored in the parameter num.

Often it is useful to pass several arguments into a function. Program 6-8 includes a function that has three parameters. Look closely at the function header in line 27, as well as in the function prototype in line 6. In this case the prototype lists variable names along with the data types of the function's parameters. This makes the prototype look like the function header except that the prototype must end with a semicolon and the function header must not end with a semicolon.

```
// Prototype
void showbox(int, int, int);

// Function header
void showbox(int, int, int)
```

Notice also that the call to the function, in line 18 of the program, now must send three arguments to the function.

```
showbox(value1, value2, value3);
```

### Program 6-8

```
// This program demonstrates a function with three parameters.
#include <iostream>
using namespace std;

// Function prototype
void showSum(int num1, int num2, int num3);

int main()
{
    int value1, value2, value3;

    // Get three integers.
    cout << "Enter three integers and I will display their sum: ";
    cin >> value1 >> value2 >> value3;

    // Call showSum, passing three arguments.
    showSum(value1, value2, value3);

    return 0;
}

//**************************************************
// Definition of function showSum. *
// This function accepts three integer arguments. *
// The parameter variables are local variables. *
// The function displays the sum of *
// its arguments. *
//**************************************************
void showSum(int val1, int val2, int val3)
{
    int sum;

    sum = val1 + val2 + val3;
    cout << "The sum is " << sum << endl;
}
```

Program Output with Example Input Shown in Bold
Enter three integers and I will display their sum: 4 6 7 [Enter]
The sum is 19

One important point to mention about Program 6-8 is how the formal parameter variables are defined in its function header:

```
void showSum(int num1, int num2, int num3)
```

As you might expect they are each preceded by their data type and they are separated by commas. However, unlike regular variable declarations, you cannot combine them into one definition even if they all have the same data type.

That is, even though all three parameter variables are integers, they cannot be defined like this:

```
void showSum(int num1, num2, num3) // Error!
```
