# # 3.9 More Mathematical Library Functions

**CONCEPT:** The C++ runtime library provides several functions for performing complex mathematical operations.

Earlier in this chapter you learned to use the pow function to raise a number to a power. The C++ library has numerous other functions that perform specialized mathematical operations. These functions are useful in scientific and special-purpose programs. Table 3-13 shows several of these, each of which requires the cmath header file.

| Function | Example | Description |
| :--- | :--- | :--- |
| abs | y = abs(x); | Returns the absolute value of the argument. The argument and the return value are integers. |
| cos | y = cos(x); | Returns the cosine of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |
| exp | y = exp(x); | Computes the exponential function of the argument, which is x. The return type and the argument are doubles. |
| fmod | y = fmod(x, z); | Returns, as a double, the remainder of the first argument divided by the second argument. Works like the modulus operator, but the arguments are doubles. (The modulus operator only works with integers.) Take care not to pass zero as the second argument. Doing so would cause division by zero. |
| log | y = log(x); | Returns the natural logarithm of the argument. The return type and the argument are doubles. |
| log10 | y = log10(x); | Returns the base-10 logarithm of the argument. The return type and the argument are doubles. |
| sin | y = sin(x); | Returns the sine of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |
| sqrt | y = sqrt(x); | Returns the square root of the argument. The return type and the argument are doubles. |
| tan | y = tan(x); | Returns the tangent of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |

Each of these functions is as simple to use as the pow function. The following program segment demonstrates the sqrt function, which returns the square root of a number:

```
cout << "Enter a number: ";
cin >> num;
s = sqrt(num);
cout << "The square root of " << num << " is " << s << endl;
```