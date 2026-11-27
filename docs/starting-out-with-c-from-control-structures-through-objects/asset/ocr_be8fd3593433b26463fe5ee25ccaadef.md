# ## The atoi Function

The atoi function converts a string to an integer. It accepts a C-string argument and returns the converted integer value. Here is an example of how to use it:

```
```cpp
int num;
num = atoi("1000");
```
```

In these statements, atoi converts the string “1000” into the integer 1000. Once the variable num is assigned this value, it can be used in mathematical operations or any task requiring a numeric value.

# ## The atol Function

The atol function works just like atoi, except the return value is a long integer. Here is an example:

```
```cpp
long bigNum;
bigNum = atol("500000");
```
```

# ## The atof Function

The atof function accepts a C-string argument and converts it to a double. The numeric double value is returned, as shown here:

```
```cpp
double num;
num = atof("12.67");
```
```

Although the atof function returns a double, you can still use it to convert a C-string to a float. For example, look at the following code.

```
```cpp
float x;
x = atof("3.4");
```
```

The atof function converts the string “3.4” to the double value 3.4. Because 3.4 is within the range of a float, it can be stored in a float variable without the loss of data.

![](bbox=[0.14, 0.66, 0.18, 0.7])

> NOTE: If a string that cannot be converted to a numeric value is passed to any of these functions, the function’s behavior is undefined by C++. Many compilers, however, will perform the conversion process until an invalid character is encountered. For example, atoi(“123x5”) might return the integer 123. It is possible that these functions will return 0 if they cannot successfully convert their argument.

# ## The itoa Function

The itoa function is similar to atoi, but it works in reverse. It converts a numeric integer into a string representation of the integer. The itoa function accepts three arguments: the integer value to be converted, a pointer to the location in memory where the string is to be stored, and a number that represents the base of the converted value. Here is an example:

```
```cpp
const int SIZE = 10;
char numArray[SIZE];
itoa(1200, numArray, SIZE);
cout << numArray << endl;
```
```