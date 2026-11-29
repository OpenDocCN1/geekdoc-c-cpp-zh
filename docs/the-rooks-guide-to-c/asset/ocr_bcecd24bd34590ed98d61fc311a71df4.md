example, (4)(3), which we might expect to mean "4 times 3" does not mean the same as 4 * 3, the correct syntax. The expression (4)(3) results in a syntax error and will not compile. The compiler returns an error message like this:
'error: '4' cannot be used as a function.'

In C++, there are several methods of shortening and simplifying the code you're creating. The first is the increment operator (++), which is found in the name of the language, C++. This operator increases the value of the variable it's applied to by 1. Conversely, the decrement (--) operator decreases the value by 1.

Keep in mind that order does matter with the increment and decrement operators. They can be used as either prefixes or suffixes, but where you put the operator results in slightly different behavior. Starting with similarities, C++ and ++C both increase value of C by one. The difference lies in when another variable is being set to that incremented value, such as B = C++. B will be set to C before C is incremented. B = ++C will cause B to be set to C+1, in a similar way to B = 1 + C.

```
```cpp
int A;
A = 4;
A++;
//A contains 5
```
```

```
```cpp
int A;
A = 9;
A--;
//A contains 8
```
```

```
```cpp
int A, B;
B = 7;
A = B++;
//A contains 7, B contains 8
```
```

```
```cpp
int A, B;
B = 7;
A = ++B;
//A contains 8, B contains 8
```
```

```
```cpp
int A, B;
B = 3;
A = B--;
//A contains 3, B contains 2
```
```