It is also possible to create a function that does not return a value after execution using the void keyword. Let's discuss function returning void in the following section.

# Describing Function Returning void

In a program, if you want a function not to return any value, you can use the void keyword as the function return type. A function that does not return any value is called a function returning void. The function terminates without the return statement at the end of function body and the execution of program is transferred to the next statement of calling function. Listing 35 shows defining a function (convert()) by using the void keyword in the Func7.cpp file (you can find the Func7.cpp file on the CD in the code/chapter 2 folder):

# Listing 35: Returning void from a Function

```
#include <iostream.h>
void convert(float cel) // function definition with void
{
 float fahrenheit;
 fahrenheit = (cel*9)/5 + 32 ;
 cout<<"The equivalent temperature in fahrenheit is :"<<fahrenheit;
}

int main()
{
 float celsius;
 cout<<"Enter Celsius : ";
 cin>>celsius;
 cout<<endl;
 convert(celsius); // function call
 return 0;
}
```

Output:
Enter Celsius : 33.56
The equivalent temperature in fahrenheit is :92.408005

In Listing 35, the convert(float cel) function is defined with the return type as void, which implies that when this function is terminated it will not return any value to the caller program. This is the reason; you can see that the return statement is not used at the end of the function.

Now, let's learn about default argument of a function in the next subsection.

# Specifying Default Argument

A default argument is a function argument whose value is supplied at the time of defining the function. It is not necessary to pass value for the default argument at time of calling the function. If you pass the value for the default argument, the function is executed with the specified value; if you call the function without specifying value for the default argument, it takes its default value. The default value is specified at the time of declaring a function. For example, if you declare a function as float convert(float cel=100.0f), the convert() function has a default argument (float cel=100.0f) and cel has a default value 100.0F. Now, if you