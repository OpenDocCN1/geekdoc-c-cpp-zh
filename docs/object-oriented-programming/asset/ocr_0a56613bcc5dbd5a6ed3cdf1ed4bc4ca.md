The return type is not a part of the signature of a function. Therefore, the following occurrences are not valid in a class:
void DisplayData();
char DisplayData();
In other words, the DisplayData() function is not overloaded, as the return types of this function are different.

In function overloading, when you have multiple functions with the same name, the compiler identifies the function based on its parameters. Listing 44 shows how to implement function overloading in a class in the FunctionOverload.cpp file (you can find this example in the FunctionOverload.cpp file on the CD in the code\chapter 2 folder):

# Listing 44: Overloading of a Function in a Class

```
#include<iostream.h>
class Arithmetic
{
public:
    void calc(int x)
    {
        cout<<"The area of the square is:"<<x*x<<endl;
    }
    void calc(int a, int b)
    {
        cout<<"The area of the rectangle is:"<<a*b<<endl;
    }
    void calc(int l, int b, int h)
    {
        cout<<"The volume of the cuboids' is:"<<l*b*h<<endl;
    }
};
int main()
{
    Arithmetic ar;
    ar.calc(10,20,30);
    ar.calc(45);
    ar.calc(50,70);
    return 0;
}
```

# Output:

The volume of the cuboids' is:6000
The area of the square is:2025
The area of the rectangle is:3500

In Listing 44, there are three functions with the same name, calc. In the main function, when the class function is invoked using the ar object, the compiler binds the call to the function depending upon the type and number of parameters. When the function calc(10,20,30) is called, the compiler checks for the function matching the parameter type, and then the calc(int l, int b, int h) function is invoked and output is displayed. Similarly, when the calc(45) and calc(50, 70) functions are called, the compiler invokes the void calc(int x) and void calc(int a, int b) functions, respectively.