the correct function for printing is deduced automatically. The mechanism is not limited to standard types. Thus, the user has only one mechanism, and it works for all types.

Operator << can also be used to print multiple objects in one statement. By convention, the output operators return their first argument. Thus, the result of an output operator is the output stream. This allows you to chain calls to output operators as follows:

```
std::cout << x << " times " << y << " is " << x * y << std::endl;
```

Operator << is evaluated from left to right. Thus,

```
std::cout << x
```

is executed first. Note that the evaluative order of the operator does not imply any specific order in which the arguments are evaluated; only the order in which the operators are executed is defined. This expression returns its first operand, std::cout. So,

```
std::cout << " times "
```

is executed next. The object y, the string literal " is ", and the result of x * y are printed accordingly. Note that the multiplication operator has a higher priority than operator <<, so you need no parentheses around x * y. However, there are operators that have lower priority, such as all logical operators. In this example, if x and y are floating-point numbers with the values 2.4 and 5.1, the following is printed:

2.4 times 5.1 is 12.24

Note that since C++11, concurrent output using the same stream object is possible but might result in interleaved characters (see Section 15.2.2, page 752).

# 15.3.2 Input Operator >>

The class basic_istream — and thus also the classes istream and wistream — defines >> as an input operator. Similar to basic_ostream, this operator is overloaded for almost all fundamental types, excluding void and nullptr_t, as well as for char* and void*. The input operators for streams are defined to store the value read in their second argument. As with operator <<, the data is sent in the direction of the arrow:

```
int i;
std::cin >> i; // reads an int from standard input and stores it in i
```

```
float f;
std::cin >> f; // reads a float from standard input and stores it in f
```

Note that the second argument is modified. To make this possible, the second argument is passed by nonconstant reference.

As with output operator <<, it is also possible to overload the input operator for arbitrary data types and to chain the calls:

```
float f;
std::complex<double> c;
std::cin >> f >> c;
```