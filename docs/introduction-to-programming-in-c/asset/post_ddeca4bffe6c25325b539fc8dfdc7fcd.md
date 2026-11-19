
given as X+j, which refers to the jth element following the beginning of the array, and the second address is given as X+j+1. (In addition, the address of an array can be passed through multiple levels of function calls, although this example does not illustrate this point.)

```
#include <iostream>
using namespace std;

double AddArray (int, const double[]);
void SortArray (int, double[]);
void swap (double*, double *);
```

```
int main () {
 double AR [5] = {1.609, 0.301, 3.142, 2.718, 0.693};
 cout << "Sum of array elements is " << AddArray (5, AR) << endl;
 SortArray (5, AR);
 cout << "Array elements in ascending order are ";
 for (int i = 0; i < 5; ++i)
 cout << AR [i] << " ";
 cout << endl;
 return 0;
}
```

```
double AddArray (int nr, const double X[]) {
 double sum = 0;
 for (int i = 0; i < nr; sum += X[i++]);
 return sum;
}
```

```
void SortArray (int nr, double X[]) {
 for (int i = 0; i < nr - 1; ++i)
 for (int j = 0; j < nr - 1 - i; ++j)
 if (X[j] > X[j+1])
 swap (X+j, X+j+1);
}
```

```
void swap (double* x, double* y) {
 double temp;
 temp = *x;
 *x = *y;
 *y = temp;
}
```

When this program is executed, it produces the following display output.

```
Sum of array elements is 8.463
Array elements in ascending order are 0.301 0.693 1.609 2.718 3.142
```

## 9.3.4 Function Overloading

As stated in Section 9.1 above, the combination of return-type, function-name, and parameter list is known as the signature of the function. The concept of function signature in C++ is much more specific than in many other programming languages, where the signature is generally provided solely by the name of the function. In C++, the specific nature of the function signature allows multiple functions to have the same name and return-type as well as similar parameter lists. Also, functions with the same name may have dissimilar return-types and parameter lists. As an example of two functions that have dissimilar return-types, consider the following two functions, which add two double-precision parameters. One function returns an integer value that is the greatest integer in the sum, and the other returns a double-precision value that is the sum of the two parameters. When two or more functions have the same function name but different signatures, the functions are said to be “overloaded.” The compiler will select the first function whose parameter list matches that of the call.

```
int addTwoNumbers (int a, int b)
{ return (a + b); }
double addTwoNumbers (double a, double b)
{ return (a + b); }
```

If both functions are made available in a C++ program, the compiler must select which of these two functions to call. This selection is done by examining the parameter types and counts of the function, which is illustrated in the following code fragment of a calling program.

```
int main ()
{
    int a; double b, c, d;
    a = addTwoNumbers ((int)b, (int)c); // select function with return
    // type int
    d = addTwoNumbers (b, c); // select function with return-type
    //double
    cout << "a = " << a << " and d = " << d << endl;
    return 0;
}
```

The following example illustrates two functions of the same name, which also have the same return-type, but with different counts of parameters. The first function below accepts an int parameter, adds 1 to it, and returns the sum as an int value. The second function accepts two int parameters, adds them, and returns the sum as an int value.

```
int addANumber (int a)
{ return ++a; }
int addANumber (int a, int b)
{ return a+b; }
```

You will notice that the return statement in the first function above performs a pre-increment on its target, the variable a. If a post-increment operator occurred in that position, the result of the addition would not be returned to caller because the post-increment specifies that the increment be done following any other involved operation. Consequently, the result of doing a post-increment in such a position would be abandoned at the point of executing the return statement.

The following fragment of code from a calling program illustrates the selection of the function to be called based on the count of parameters in the actual call.

```
#include <iostream>
int main ( )
{
    int a, b, c;
    a = addANumber (b);        // select function with one parameter
    c = addANumber (a, b);     // select function with two parameters
    cout << a << " " << c << endl;
    return 0;
}
```

## 9.3.5 Functions with Optional Parameters

If a function has more than one parameter, default values may be provided for any parameters after the first in its full formal parameter list. In calls to the function, these default values allow less than the full complement of actual parameters to be specified. Of course, an actual parameter must be specified for the first formal parameter, but the succeeding actual parameters can be omitted if the specific call can utilize the default values that are given for the formal parameters. Providing default parameter values can help us to consolidate the definitions of functions in many cases.

The following example is reworked from the examples of the addANumber functions in the previous section. In those examples, two functions are defined with the same signature, except that there is one formal parameter in the first functions and there are two in the second. If we take the second definition of the function and provide a default parameter value of 1 for the second parameter, we can consolidate the two functions into one, as follows.

```
int addAnInteger (int a, int b = 1)
{ return a+b; }
```

The same code fragment can be used for the calling function, and it will provide results which are identical to those in the previous example, as shown below.

```
int main ()
{ int a, b, c;
a = addAnInteger(b); // select function with one parameter
c = addAnInteger (a, b); // select function with two parameters
return 0;
}
```

If we use the structured programming organization, using the prototype function definition in the top position, the entire program would be written as follows.

```
int addAnInteger (int, int = 1);
main ()
{ int a, b, c;
a = addAnInteger(b); // select function with one parameter
c = addAnInteger (a, b); // select function with two parameters
}
int addAnInteger (int a, int b)
{ return a+b; }
```

In the programmed example above, you will notice that the function prototype contains the default value for the second parameter without a variable name specified. However, the full function definition does not contain the specification of the default value.

There is a fine point regarding default values for parameters, and it imposes a limitation on the feature. It is that only the rightmost parameters in the actual parameter list can be defaulted. This is more restrictive than some other languages in which the defaulted actual parameters are represented by immediately successive comma-separated operators in the list. This construct is not allowed in C++. This difficulty is best represented by an example.

In the following example, the function addIntegers has three parameters. In the prototype declaration, the second and third parameters have default values as shown. Actual parameter lists are provided for the four calls to the function. The first call defaults to parameter values, providing all three actual parameters. The second and third calls provide actual parameters for the first and second, but it defaults the third parameter. The fourth call defaults both the second and third parameters. Observe that in the C++ language, we cannot default only the second parameter while providing an actual parameter for the third.

```
#include <iostream>
using namespace std;

int addIntegers (int, int = 2, int = 6);
int main ( ) {
   int a = 13, b = 17, c = 19;
   cout << addIntegers (a, b, c) << endl;
   cout << addIntegers (a, b) << endl;
   cout << addIntegers (a, c) << endl;
   cout << addIntegers (a) << endl;
   return 0;
}
int addIntegers (int x, int y, int z) {
   return x + y + z;
}
```

The outputs from the program execution are as follows:

- 49
- 36
- 38
- 21
