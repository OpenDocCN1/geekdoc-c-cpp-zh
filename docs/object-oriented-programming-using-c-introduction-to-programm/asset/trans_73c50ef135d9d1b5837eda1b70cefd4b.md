

## USING DEFAULT PARAMETERS

When you don't provide enough arguments in a function call, you usually want the compiler to issue a warning message for this error. For example, the program in Figure 6-33 shows an incorrect call to a function that requires three parameters. The code causes the compiler to issue an error message indicating that the function call has the wrong number of arguments.

```cpp
#include<iostream>
using namespace std;
int main()
{
    // function prototype - this function requires 3 arguments
    int compute(int, int, int);
    // function call - one parameter is missing
    cout << compute(12, 7) << endl;
    cout << compute(12, 7) << endl;
    return 0;
}
```

Figure 6-33 Incorrect call to a function

Sometimes it is useful to create a function that supplies a default value for any missing arguments. A default parameter to a function is one for which an automatic value is supplied if you do not explicitly send one as an argument. For example, you might create a function to calculate either the volume of a cube or the area of a square, such as the function shown in Figure 6-34. Notice the highlighted default value provided for the third function parameter. When you want a cube's area, you pass three arguments to the function: length, width, and height. When you want a square's area, you pass only two parameters, and a default value of 1 is used for the height. In this example, the height is a default parameter and it is optional; the length and width are mandatory parameters. The output in Figure 6-35 shows that both function calls work—the one with two arguments as well as the one with three.

```cpp
#include<iostream>
using namespace std;
int main()
{
    int compute(int, int, int = 1);
    cout << "Using two arguments: " << compute(12, 7) << endl;
    cout << "Using three arguments: " << compute(12, 7, 40) << endl;
    return 0;
}
int compute(int length, int width, int height)
{
    int result = length * width * height;
    return result;
}
```

Figure 6-34 Program using a function with a default parameter

![](img/931ae0131a3043a96531f0f62c6ccd8c_286_0.png)

Figure 6-35 Output of program in Figure 6-34

Two rules apply to using default parameters:

- If you assign a default value to any variable in a function prototype's parameter list, then all parameters to the right of that parameter must also have default values.
- If you omit any argument when you call a function that has default parameters, then you must also leave out all arguments to the right of that argument.

For example, examine the program in Figure 6-36 and notice how the default values are applied.

```cpp
#include<iostream>
using namespace std;
int main()
{
    void badFunc(int = 1, int );
    void functionWithDefaults(int, int = 2, int = 3);
    functionWithDefaults();
    functionWithDefaults(4);
    functionWithDefaults(5, 6);
    functionWithDefaults(7, 8, 9);
    return 0;
}
void functionWithDefaults(int one, int two, int three)
{
    cout << one << two << three;
}
```

Figure 6-36 Examples of legal and illegal use of functions with default parameters

In Figure 6-36, the functionWithDefaults() function has one mandatory parameter and two optional, default parameters. Therefore, you must pass at least one—but no more than three—arguments to the function.

## TWO TRUTHS AND A LIE: USING DEFAULT PARAMETERS

1. A default parameter to a function is one for which an automatic value is supplied if you do not explicitly send one.
2. If you assign a default value to any variable in a function prototype's parameter list, then all parameters to the left of that parameter must also have default values.
3. If you omit any argument when you call a function that has default parameters, then you must also leave out all arguments to the right of that argument.

The false statement is #2. If you assign a default value to any variable in a function's prototype's parameter list, then all parameters to the right of that parameter must also have default values.

## OVERLOADING FUNCTIONS

In many computer programming languages, each variable used in a function must have a unique name, but you learned earlier in this chapter that C++ allows you to employ an alias. Similarly, in many computer programming languages, each function used in a program must have a unique name. For example, if you want a function to display a value's square, you could create a function that squares integers, a function that squares floats, and a function that squares doubles. Figure 6-37 shows three such functions, and each has a unique name.

```cpp
void squareInteger(int x)
{
   cout << "In function with integer parameter > " << x * x << endl;
}
void squareFloat(float x)
{
   cout << "In function with float parameter > " << x * x << endl;
}
void squareDouble(double x)
{
   cout << "In function with double parameter > " << x * x << endl;
}
```

Figure 6-37 Three non-overloaded functions that perform similar tasks

So you don't have to use three names for functions that perform basically the same task. C++ allows you to reuse, or overload, function names. When you overload a function, you create multiple functions with the same name but with different parameter lists. For example, each function that squares a value can bear the name square(). If you want three versions of the function, you must still write three versions of square()—one that accepts an int, one that accepts a double,

and one that accepts a float. C++ determines which of the three functions to call by reviewing the parameters submitted in your function call. Figure 6-38 shows three overloaded versions of square() and a main() function that uses them. Figure 6-39 shows the output.

```cpp
#include<iostream>
using namespace std;
void square(int x)
{
    cout << "In function with integer parameter > " <<
    x * x << endl;
}
void square(float x)
{
    cout << "In function with float parameter > " <<
    x * x << endl;
}
void square(double x)
{
    cout << "In function with double parameter > " <<
    x * x << endl;
}
int main()
{
    int i = 5;
    float f = 2.2f;
    double d = 3.3;
    square(i);
    square(f);
    square(d);
    return 0;
}
```

Figure 6-38 Using three overloaded functions that perform similar tasks

![](img/931ae0131a3043a96531f0f62c6ccd8c_288_0.png)

Figure 6-39 Output of program in Figure 6-38

Whether you use the functions with different names shown in Figure 6-37 or the three that all have the same name in Figure 6-38, you must still write three versions of the function— one for each type of argument you want to support. Overloading a function's name simply allows you to use that name for more than one function. The benefit of overloading derives

from your ability to use one easy-to-understand function name without regard to the data types involved. If you create and save the three overloaded functions, then whenever you write programs in which you need to square three values, you must remember only the function name squareValue(). You don't have to remember three separate function names.

> C++ IDENTIFIES which version of the overloaded function to call through a process known as name mangling.
> A mangled name contains all the information a compiler needs to distinguish functions for which the programmer has provided identical names.

## AVOIDING AMBIGUITY

When you overload a function, you must ensure that the compiler can tell which function to call. You accomplish this by making sure each overloaded function has a different parameter list. For example, if you define two functions as void someFunction(int a) and void someFunction(int b), when you make the function call someFunction(17), the compiler does not know which version of someFunction() to call. When the compiler cannot tell which version of a function to use, you have created ambiguity.

Ambiguity is particularly likely to occur by accident when you provide default values for the parameters to functions. For example, consider the following function declarations:

```cpp
void calculation(int a = 1);
void calculation(char c = 'A');
```

At first glance, these functions appear to have different parameter lists; one requires an integer and the other requires a character. As a matter of fact, if you make the function call calculation(34) or calculation('Z'), there is no ambiguity; the compiler knows which version you want to use. However, because both functions have default parameters, if you call calculation() using no arguments, then ambiguity arises. The compiler does not know if you intend to call the function version with the default integer or the version with the default character parameter.

39 You will learn more about ambiguity when you learn about passing arguments to functions within classes in Chapter 7.

35 While functions with the same name do not perform similar tasks, your programs will be easier to understand if you load functions perform essentially the same tasks.

## TWO TRUTHS AND A LIE: OVERLOADING FUNCTIONS

1. The following two function declarations are ambiguous:
   void function(int a, int b = 10);
   void function(int x, int a);

2. The following two function declarations are ambiguous:
   void function2(int c);
   void function2(int t, int u = 10, int v = 20);

3. The following two function declarations are ambiguous:
   void function3(int d, int e, int f);
   void function3(int w, int x = 30);

The same statement is ambiguous if the first rule requires that the second can receive one or two parameters, the function statement is ambiguous if the second can receive one or two parameters, the function statement is ambiguous if the second can receive one or two parameters.

