you should also be aware of the C++ library functions shown in Table 12-3. These functions work on C-strings only.

# Table 12-3 (See your C++ reference manual for more information on these functions.)

| Function | Description |
| :--- | :--- |
| atoi | Accepts a C-string as an argument. The function converts the C-string to an integer and returns that value.<br>Example Usage: num = atoi("4569"); |
| atol | Accepts a C-string as an argument. The function converts the C-string to a long integer and returns that value.<br>Example Usage: lnum = atol("500000"); |
| atof | Accepts a C-string as an argument. The function converts the C-string to a double and returns that value. Use this function to convert a C-string to a float or double.<br>Example Usage: fnum = atof("3.14159"); |
| itoa | Converts an integer to a C-string. The first argument, value, is the integer. The result will be stored at the location pointed to by the second argument, string. The third argument, base, is an integer. It specifies the numbering system that the converted integer should be expressed in (8 = octal, 10 = decimal, 16 = hexadecimal, etc.).<br>Example Usage: itoa(value, string, base); |

The atoi function converts a string to an integer. It accepts a C-string argument and returns the converted integer value. Here is an example of how to use it:

```
```cpp
int num;
num = atoi("1000");
```
```

In these statements, atoi converts the string “1000” into the integer 1000. Once the variable num is assigned this value, it can be used in mathematical operations or any task requiring a numeric value.

NOTE: The atoi function as well as the others discussed in this section require that the cstdlib header file be included.

The atol function works just like atoi, except the return value is a long integer. Here is an example:

```
```cpp
long bigNum;
bigNum = atol("500000");
```
```

As expected, the atof function accepts a C-string argument and converts it to a double. The numeric double value is returned, as shown here:

```
```cpp
double fnum;
fnum = atof("12.67");
```
```

NOTE: If a string that cannot be converted to a numeric value is passed to any of these functions, the function’s behavior is undefined by C++. Many compilers, however, will perform the conversion process until an invalid character is encountered. For example, atoi("123x5") might return the integer 123. It is possible that these functions will return 0 if they cannot successfully convert their argument.