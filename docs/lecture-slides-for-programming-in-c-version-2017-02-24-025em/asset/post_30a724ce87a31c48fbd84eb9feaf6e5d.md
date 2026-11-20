
- `return` statement used to exit function, passing specified return value (if any) back to caller
- code in function executes until `return` statement is reached or execution falls off end of function
- if function return type is not `void`, `return` statement takes single parameter indicating value to be returned
- if function return type is `void`, function does not return any value and `return` statement takes no parameter
- falling off end of function equivalent to executing `return` statement with no value
- example:

```
double unit_step(double x) {
    if (x >= 0.0) {
        return 1.0; // exit with return value 1.0
    }
    return 0.0; // exit with return value 0.0
}
```

## Automatic Return-Type Deduction

- with both leading and trailing return-type syntax, can specify return type as auto

- in this case, return type of function will be automatically deduced

- if function definition has no return statement, return type deduced to be void

- otherwise, return type deduced to match type in expression of return statement or, if return statement has no expression, as void

- if multiple return statements, must use same type for all return expressions

- when return-type deduction used, function definition must be visible in order to call function (since return type cannot be determined otherwise)

- example:

```
auto square(double x) {
    return x * x;
    // x * x has type double
    // deduced return type is double
}
```

## The main Function

- entry point to program is always function called `main`
- has return type of `int`
- can be declared to take either no arguments or two arguments as follows (although other possibilities may also be supported by implementation):
  ```
  int main();
  int main(int argc, char* argv[]);
  ```
- two-argument variant allows arbitrary number of C-style strings to be passed to program from environment in which program run
- `argc`: number of C-style strings provided to program
- `argv`: array of pointers to C-style strings
- `argv[0]` is name by which program invoked
- `argv[argc]` is guaranteed to be 0 (i.e., null pointer)
- `argv[1]`, `argv[2]`, ..., `argv[argc - 1]` typically correspond to command line options

- suppose that following command line given to shell:
    program one two three

- main function would be invoked as follows:
  ```
  int argc = 4;
  char* argv[] = {
      "program", "one", "two", "three", 0
  };
  main(argc, argv);
  ```

- return value of main typically passed back to operating system

- can also use function void exit(int) to terminate program, passing integer return value back to operating system

- return statement in main is optional

- if control reaches end of main without encountering return statement, effect is that of executing "return 0;"

- lifetime of object is period of time in which object exists (e.g., block, function, global)

```
int x;

void wasteTime()
{
    int j = 10000;
    while (j > 0) {
        --j;
    }

    for (int i = 0; i < 10000; ++i) {
    }
}
```

- in above example: x global scope and lifetime; j function scope and lifetime; i block scope and lifetime

## Parameter Passing

- function parameter can be passed by value or by reference
- pass by value: function given copy of object from caller
- pass by reference: function given reference to object from caller
- to pass parameter by reference, use reference type for parameter
- example:

```
void increment(int& x)
// x is passed by reference
{
    ++x;
}
```

```
double square(double x)
// x is passed by value
{
    return x * x;
}
```

- if object being passed to function is *expensive to copy* (e.g., a very large data type), always faster to pass by reference

- if function needs to *change value of object in caller*, must pass by reference

- example:

```
void increment0(int x) {
    ++x; // Increment x by one.
}
```

```
void increment(int& x) {
    ++x; // Increment x by one.
}
```

```
void func() {
    int i = 0;
    increment0(i); // i is passed by value
    // i still equals 0 (i was not incremented)
    increment(i); // i is passed by reference
    // i equals 1 (i was incremented)
}
```

```
void func() {
    int i = 0;
    increment(i); // i unchanged
}

void increment(int x) {
    ++x;
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_154_0.png)

## Pass By Reference

```
void func() {
    int i = 0;
    increment(i); // i is incremented
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_155_0.png)

```
void increment(int& x) {
    ++x;
}
```

```
void func() {
    double a;
    RealVector v = getVector();
    a = average(v);
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_156_0.png)

```
double average(RealVector& x) {
    double a;
    //initialize a here
    return a;
}
```

- above code is incorrect

```
void func() {
    double a;
    const RealVector v = getVector();
    a = average(v);
}
```

![](img/c86dde5803a22b036ed54d757bc4f205_157_0.png)

```
double average(RealVector& x) {
    double a;
    // initialize a here
    return a;
}
```

- code will not compile

```
```cpp
// ERROR: parameter type should be const char*
int string_length(char* s) {
    int n = 0;
    while (*s++ != '\0') {++n;}
    return n;
}

int main() {
    char buf[] = "Goodbye";
    const char* const m1 = "Hello";
    char* const m2 = &buf[0];
    int n1 = string_length(m1);
    // must copy argument m1 to parameter s:
    // char* s = m1;
    // convert from const char* const to char*
    // ERROR: must discard const from pointee

    int n2 = string_length(m2);
    // must copy argument m2 to parameter s:
    // char* s = m2;
    // convert from char* const to char*
    // OK: constness of pointee unchanged
}
```
```

## String Length Example: Const Correct

```
1 // OK: pointee is const
2 int string_length(const char* s) {
3     int n = 0;
4     while (*s++ != '\0') {++n;}
5     return n;
6 }
7
8 int main() {
9     char buf[] = "Goodbye";
10    const char* const m1 = "Hello";
11    char* const m2 = &buf[0];
12    int n1 = string_length(m1);
13    // must copy argument m1 to parameter s:
14        // const char* s = m1;
15    // convert from const char* const to const char*
16    // OK: constness of pointee unchanged
17    int n2 = string_length(m2);
18    // must copy argument m2 to parameter s:
19        // const char* s = m2;
20    // convert from char* const to const char*
21    // OK: can add const to pointee
22 }
```

```
```cpp
#include <complex>

using Complex = std::complex<long double>;

// ERROR: parameter type should be reference to const
Complex square(Complex& z) {
    return z * z;
}

int main() {
    const Complex c1(1.0, 2.0);
    Complex c2(1.0, 2.0);
    Complex r1 = square(c1);
    // must bind parameter z to argument c1
    // Complex& z = c1;
    // convert from const Complex to Complex&
    // ERROR: must discard const from referent
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    // Complex& z = c2;
    // convert from Complex to Complex&
    // OK: constness of referent unchanged
}
```
```

## Square Example: Const Correct

```
#include <complex>
using Complex = std::complex<long double>;
// OK: parameter type is reference to const
Complex square(const Complex& z) {
    return z * z;
}

int main() {
    const Complex c1(1.0, 2.0);
    Complex c2(1.0, 2.0);
    Complex r1 = square(c1);
    // must bind parameter z to argument c1
    //   const Complex& z = c1;
    // convert from const Complex to const Complex&
    // OK: constness of referent not discarded
    Complex r2 = square(c2);
    // must bind parameter z to argument c2
    //   const Complex& z = c2;
    // convert from Complex to const Complex&
    // OK: can add const to referent
}
```
