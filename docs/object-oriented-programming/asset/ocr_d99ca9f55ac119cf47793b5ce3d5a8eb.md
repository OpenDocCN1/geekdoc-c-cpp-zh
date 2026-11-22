# Returning a Value from a Function

Returning a value from a function means that a function must return a value. The returning value can be int, float, char or an array. It means that when a function is called, the body of function is executed and after completing execution, the function returns a value. The following is the syntax for returning a value from a function:

```
<return_type> <function-name>(argument)
{
return <variable_name> or value;
}
```

In the preceding syntax, return_type is any datatype, such as char, int, and an array. The return statement must be specified at the end of the function body before the closing brace of defining a function. When a function returns a value, its datatype must be same as in function prototype. Listing 34 shows the Func6.cpp file in which a user-defined function sub() is defined that returns a value (you can find the Func6.cpp file on the CD in the code/chapter 2 folder):

+   Listing 34: Returning a Value from a Function

```
#include <iostream.h>
int sub(int num1, int num2)
{
int num3;
num3 = num1 - num2;
return num3; // function returns a value
}
int main()
{
int value1, value2, value3;
cout<<"Enter value1 :";
cin>>value1;
cout<<"Enter value2 :";
cin>>value2;
cout<<endl;
value3 = sub(value1, value2); // function call
cout<<"The subtraction of two number is :"<<value3;
return 0;
}
```

Output:
Enter value1 :7
Enter value2 :2
The subtraction of two number is :5

In Listing 34, the sub() function is defined that takes two integer variables as argument and returns the difference between them. In the main() function, the integer values are accepted from the user (value1 and value2) and passed as arguments to the sub() function. The value returned by the sub() function is stored in the value3 variable and displayed to the user.