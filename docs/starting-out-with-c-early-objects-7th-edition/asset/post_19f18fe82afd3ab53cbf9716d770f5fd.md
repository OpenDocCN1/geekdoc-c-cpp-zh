
Another point to notice is that whereas the function prototype and function header must list the data type of each parameter, the function call must list only the variables or values. Each argument in the function call must be a value or something that can be evaluated to produce a value. If value1, value2, and value3 hold the values 4, 8, and 7 respectively, as they did in the sample run for Program 6-8, the following three function calls would all be legal and would cause the same function to display the same thing.

```
showvalue( value1, value2, value3 ); // Legal: The sum
// of value1, value2, and value3
showvalue( x, y, z ); // Legal: The sum
// of x, y, and z
showvalue( 14, 72, 3 ); // Legal: The sum
// of 14, 72, and 3
```

But the following function call would cause an error.

```
showvalue( list1, list2, list3 ); // Error!
```

## Figure 6-7

![](img/c9f24889fd2f47832bbfd58a740f2229_544_0.png)

The following function call will cause 4 to be passed into the num1 parameter, 8 to be passed into num2, and 7 to be passed into num3:

```
scanf("%d, %d, %d", &num1, &num2, &num3);
```

However, the following function call will cause 7 to be passed into the num1 parameter, 8 to be passed into num2, and 4 to be passed into num3:

```
scanf("%d, %d, %d", &num2, &num1, &num3);
```

![](img/c9f24889fd2f47832bbfd58a740f2229_545_0.png)

> NOTE: Like all variables, parameters have a scope. The scope of a parameter is limited to the body of the function which uses it.

## 6.5 Passing Data by Value

CONCEPT: When an argument is passed into a parameter by value, only a copy of the argument's value is passed. Changes to the parameter do not affect the original argument.

As you have seen in this chapter, parameters are special-purpose variables that are defined inside the parentheses of a function definition. Their purpose is to hold the information passed to them by the argument which is listed inside the parentheses of a function call. When the information is passed to a function it is passed by value. This means the parameter receives a copy of the value that is passed to it. If a parameter's value is changed inside a function, it has no effect on the original argument. Program 6-9 demonstrates this concept.

It also illustrates that when a function prototype lists variable names along with data types, the names it uses are just dummy names. That is, they are not actually used by the compiler and do not have to agree with the names used in the function header. If you compare the changeRate function prototype in line 7 with the changeRate function header in line 29, you will notice they both specify that the function has one int parameter. However, the name used for it in the prototype does not match the name used for it in the function header.

## Program 6-9

```
// This program demonstrates that changes to a function
// parameter have no effect on the original argument.
#include <iostream>
using namespace std;

// Function Prototype
void changeMe(int);

int main()
{
   int number = 12;

   // Display the value in number.
   cout << "The main value is " << number << endl;

   // Call changeMe, passing the value in number as an
   // argument.
   changeMe(number);

   // Display the value in number again.
   cout << "Now back in main again, the value is " << number << endl;
   return 0;
}

//**************************************************************
// Definition of function changeMe. *
// This function changes the value *
// stored in its parameter myValue. *
//**************************************************************
void changeMe(int myValue)
{
   // Change the value of myValue to 0.
   myValue = 0;

   // Display the value in myValue.
   cout << "Now the value has been changed to "
        << myValue << endl;
}
```

### Program Output

In main, the value is 12
In changeMe, the value has been changed to 0
Back in main again, the value is 12

Even though the parameter variable myValue is changed in the changeMe function, the argument variable is not modified. This occurs because the myValue variable contains only a copy of the argument variable. Just this copy is changed, not the original. The changeMe function does not have access to the original argument.

Figure 6-8 illustrates that a parameter variable's storage location in memory is separate from that of the original argument.

## Figure 6-8

![](img/c9f24889fd2f47832bbfd58a740f2229_548_0.png)

> NOTE: Later in this chapter you will learn ways to give a function access to its original arguments.

## Checkpoint

6.5 Indicate which of the following is the function prototype, the function header, and the function call:

```
void showDouble(double
val); // function prototype
showDouble(45.7); // function call
```

6.6 Write a function named timesTen. The function should have an integer parameter named number. When timesTen is called, it should display the product of number times 10. (Note: Just write the function. Do not write a complete program.)

## 6.7 Write a function prototype for the timesTen function you wrote in question 6.6.

## 6.8 What is the output of the following program?

```
#include <iostream>
using namespace std;
void showTwice(int val); // Function prototype
int main()
{
   int num;
   for (num = 0; num < 10; num++)
      showTwice(num);
   return 0;
}
// Definition of function showTwice
void showTwice(int val)
{
   cout << val * 2 << " " << val * 2 << endl;
}
```

## 6.9 What is the output of the following program?

```
#include <iostream>
using namespace std;
void findArea(int, int); // Function prototype
int main()
{
   int x = 0,
       y = 0;
   cout << "Enter two integers: ";
   cin >> x >> y;
   findArea(x, y);
   return 0;
}
void findArea(int a, int b)
{
   cout << "a = " << a << " b = " << b << endl;
   cout << "a * b = " << a * b << endl;
}
```

## 6.10 The following program skeleton asks for the number of hours you've worked and your hourly pay rate. It then calculates and displays your pay. The function should be, which you are to write, formats the output of the wages.

```c
#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
void wages(void);
void main(void)
{
    wages();
}
void wages()
{
    char name[20];
    float hours, rate, wages;
    printf("Enter your name: ");
    scanf("%s", name);
    printf("Enter hours worked: ");
    scanf("%f", &hours);
    printf("Enter hourly rate: ");
    scanf("%f", &rate);
    wages = hours * rate;
    printf("\n%s, your wages are: %.2f", name, wages);
}
```

// You must write the definition of the function
// wages.
// It should take one parameter of the type
// float. The parameter will be the number of
// hours worked. The function should display the message "Your
// wages are:" followed by the value of the parameter. It
// should then display a newline. The output should
// be with 2 places of precision after the decimal
// point. In addition, the decimal point should always
// display.

## 6.6 The return Statement

CONCEPT: The return statement causes a function to end immediately.

When the last statement in a function has finished executing, the function terminates. The program returns to the module that called it and continues executing from the point immediately following the function call. It is possible, however, to force a function to return to where it was called before the last statement in the function has been executed. This can be done with the return statement, as illustrated in Program 6-10. In this program, the function divide shows the quotient of arg1 divided by arg2. If arg2 is set to zero, however, the function returns without performing the division.

## Program 6-10

```
// This program uses a function to perform division.
#include <stdio.h>
#include <stdlib.h>
using namespace std;
// Function prototype
void divide(double arg1, double arg2);
int main()
{
   double num1, num2;
   cout << "Enter two numbers and I will divide the first\n";
   cout << "by the second number: ";
   cin >> num1 >> num2;
   divide(num1, num2);
   return 0;
}
//**************************************************************
// Definition of function divide. *
// This function uses two arguments, arg1 and arg2. *
// If arg2 is zero, the function displays the *
// message "Sorry, I cannot divide by zero." *
// and returns. Otherwise it returns without *
// performing the division. *
//**************************************************************
void divide(double arg1, double arg2)
{
   if (arg2 == 0.0)
   {
      cout << "Sorry, I cannot divide by zero.\n";
      return;
   }
   cout << "The quotient is " << (arg1 / arg2) << endl;
}
```

### Program Output with Example Input Shown in Bold

Enter two numbers and I will divide the first number by the second number: 10 2[Enter] 5 Enter two numbers and I will divide the first number by the second number: 12 0[Enter] Sorry, I cannot divide by zero.

In the example running of the program, the user entered 12 and 0 as input. These were stored as double values in variables num1 and num2. In line 16 the division function was called, passing 12.0
