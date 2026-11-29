This code compiles and runs, but the compiler produces the following warning:
warning: converting to 'int' from 'double'
The compiler has a good reason for this warning: not all possible values that can be represented in a double can be represented in an int. We refer to this as a narrowing conversion. If we change the code slightly, we can see where problems can occur:

```
```cpp
int x;
double y = 2.9;
x = y; // Type conversion: the double 2.9 is converted
       // to the int 2
cout << "x = " << x << endl; // This prints x = 2
```
```

Because integers cannot represent the numbers after the decimal point, they are simply dropped. This might seem counterintuitive, as we might expect the values to be rounded up from 2.9 to 3. Fortunately, C++11 provides a round() function in the <cmath> library that returns the integer closest to the passed parameter:

```
```cpp
int x;
double y = 2.9;
x = round(y);
// round(y) returns the double 3.0 (the closest integer
// to the passed parameter) This double is then
// converted to the int 3
cout << "x = " << x << endl; // This prints x = 3
```
```

# ## 9.4 Coercion & Casting

The examples in the previous section relied on the compiler to perform the conversions from int to double and double to int. This implicit, automatic conversion is often referred to as **coercion**, and can be found in the following example:

```
```cpp
int z = 3.3 + 4.8; // z is set to the integer 8
                   // (coerced from the double 8.1)
```
```

The compiler still warns us that it is converting the double to an int. In this case, we know that we want an integer value, so we can tell the compiler to explicitly convert the doubles to ints using *explicit casts*, as follows:

```
```cpp
int z = (int)3.3 + (int)4.8; // z is set to 7
```
```

We enclose the “target” type in parentheses (in this case, int) and place it