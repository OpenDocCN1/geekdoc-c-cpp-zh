# 2.1.1 Mathematical functions

A number of standard mathematical functions are declared in the header file <cmath>. Typically, these functions are overloaded to accept float, double or long double arguments, and return float, double or long double results, respectively. They include: sqrt(), returning the square root of its argument, which must be non-negative; exp(), returning e^x for an argument x; log(), returning the natural (base e) logarithm of its argument; abs(), returning the absolute value of its argument; and pow(), which takes two arguments (say pow(x,y)) and returns x^y. The latter function is further overloaded to provide versions in which the second argument is an int. In good library implementations, these versions execute substantially faster than the versions for non-integer powers, thus where possible one should ensure that y is declared as int when calling pow(x,y).

# 2.1.2 Complex numbers

A class template representing complex numbers is declared in the header file <complex>. Template specialisations are provided for complex<float>, complex<double> and complex<long double>. The constructor takes two arguments; the first for the real part and the second for the imaginary part of the complex number. For an existing instance of complex, these parts can be accessed, respectively, via the member functions real() and imag(). An assignment constructor is provided and all arithmetic operators are appropriately defined, including the arithmetic assignment operators such as +=, as well as all comparison operators. A subset of the mathematical functions, which are well-defined for complex arguments, are also provided via the header file <complex>, including sqrt(), exp(), log(), abs() and pow().

# 2.1.3 Strings

A common aggregate data type often found in other programming languages (such as BASIC) is a string, which is essentially an array of characters. C++ is fully backwards compatible with C, so it supports C-style strings such as

```
char cstring1[] = "Hello world!"; (2.1)
```

which, for example, can be written to cout with

```
std::cout << cstring1 << std::endl; (2.2)
```

As in C, the Standard Library function atoi() converts a valid character representation of an integer into an int, e.g.

```
char cstring2[] = "123";
int i = std::atoi(cstring2); (2.3)
```

`std::cout << i+1 << std::endl;` will print 124. Similarly, atof() converts a string to a floating point number.

In C++, the Standard Template Library provides the string class, defined in the header <string>. An STL string can be constructed from a C-style string, e.g.