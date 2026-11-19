C++ uses three types for integers: short, int, and long. Each integer type comes in two flavors: signed and unsigned. Half of the numbers represented by a signed int are negative and the other half are non-negative. All the numbers represented by an unsigned int are non-negative. Because you have the same storage size for both, the largest unsigned you can store in an unsigned int is twice as big as the largest positive number you can store in a signed int. If you know the value stored in a variable is always nonnegative, declare it as unsigned int.

Note short int is synonymous with short unsigned short int is synonymous with unsigned short int is synonymous with unsigned int long int is synonymous with long unsigned long int is synonymous with unsigned long. For example.

```
short int i = 2;
```

is the same as

```
short i = 2;
```

C++ uses three types for floating-point numbers: float, double, and long double. The double type is usually twice as big as float. So, the double is known as double precision, while float is single precision. The long double is even bigger than double. For most applications, using the double type is desirable.

For convenience, C++ defines constants INT_MIN, INT_MAX, LONG_MIN, LONG_MAX, FLT_MIN, FLT_MAX, DBL_MIN, and DBL_MAX in the <climits> header file. These constants are useful in programming. Run the following code in Listing 2.5 and see what constant values are defined by your compiler.

# LISTING 2.5 LimitsDemo.cpp

```
#include <iostream>
#include <climits>
using namespace std;

int main()
{
    cout << "INT_MIN is " << INT_MIN << endl;
    cout << "INT_MAX is " << INT_MAX << endl;
    cout << "LONG_MIN is " << LONG_MIN << endl;
    cout << "LONG_MAX is " << LONG_MAX << endl;
    cout << "FLT_MIN is " << FLT_MIN << endl;
    cout << "FLT_MAX is " << FLT_MAX << endl;
    cout << "DBL_MIN is " << DBL_MIN << endl;
    cout << "DBL_MAX is " << DBL_MAX << endl;

    return 0;
}
```

```
INT_MIN is -2147483648
INT_MAX is 2147483647
LONG_MIN is -2147483648
LONG_MAX is 2147483647
FLT_MIN is 1.17549e-038
FLT_MAX is 3.40282e+038
DBL_MIN is 2.22507e-308
DBL_MAX is 1.79769e+308
```

![](bbox=[0.75, 0.81, 0.8, 0.85])