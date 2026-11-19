
## EXAMPLE 5.16 src/const/overload/constoverload.h

```cpp
#ifndef CONSTOVERLOAD_H
#define CONSTOVERLOAD_H

#include <iostream>

class Point3 {
public:
    friend std::ostream& operator<<(std::ostream& out, const Point3& v);
    Point3(double x = 0, double y = 0, double z = 0);
    double& operator[] (int index);
    const double& operator[] (int index) const;
    Point3 operator+(const Point3& v) const;
    Point3 operator-(const Point3& v) const;
    Point3 operator*(double s) const;

private:
    static const int cm_Dim = 3;
    double m_Coord[cm_Dim];
};

#endif
```

- 1. 3-dimension point (of double).
- 2. Overloaded on const-ness.
- 3. Scalar multiplication.

The operator function definitions are shown in Example 5.17.

### EXAMPLE 5.17 src/const/overload/constoverload.cpp

```cpp
[ ... ]

const double& Point3::operator[] (int index) const {
    if ((index >= 0) && (index < cm_Dim))
        return m_Coord[index];
    else
        return zero(index);
}

double& Point3::operator[] (int index) {
    if ((index >= 0) && (index < cm_Dim))
        return m_Coord[index];
    else
        return zero(index);
}
[ . . . . ]
```

The fact that the two function bodies are identical is worth pondering. If index is in range, each function returns m_Coord[index]. So what is the difference between them? It is important to understand that the non-const version of this operator behaves very much like the function maxi() in Example 5.15.

## 5.9.1 Exercises: Overloading on const

- 1. In Example 5.18, the compiler can tell the difference between calls to the const and to the non-const versions of operator[] based on the const-ness of the object.

### EXAMPLE 5.18 src/const/overload/constoverload-client.cpp

```cpp
#include "constoverload.h"
#include <iostream>

int main() {
    using namespace std;
    Point3 pt1(1.2, 3.4, 5.6);
    const Point3 pt2(7.8, 9.1, 6.4);
    double d;

    d = pt2[2];              1
    cout << d << endl;
    d = pt1[0];              2
    cout << d << endl;
    d = pt1[3];              3
    cout << d << endl;
    pt1[2] = 8.7;            4
    cout << pt1 << endl;
    // pt2[2] = 'd';
    cout << pt2 << endl;

    return 0;
}
```

1 ________

2 ________

3 ______

4 ______

Which operator is called for each of the notes?

- 2. Why is the last assignment commented out?

## 5.10 inline Functions

To avoid the overhead associated with a function call (i.e., creation of a stack frame containing copies of arguments or addresses of reference parameters and the return address), C++ permits you to declare functions to be inline. Such a declaration is a request to the compiler that it replace each call to the function with the fully expanded code of the function. For example:

```cpp
inline int max(int a, int b) {
 return a > b ? a : b;
}
```

```cpp
int main(){
 int temp = max(3,5);
 etc....
}
```

The compiler could substitute the expanded code for max as shown here.

```cpp
int main() {
 int temp;
 {
 int a = 3;
 int b = 5;
 temp = a > b ? a : b;
 }
 etc......
 }
```

The inlining of a function can give a significant boost in performance if it is called repeatedly (e.g., inside a large loop). The penalty for inlining a function is that it might make the compiled code larger, which will cause the code to occupy more memory while it is running. For small functions that get called many times, that memory effect will be small whereas the potential performance gain might be large.

There are no simple answers to the question of whether inlining will improve the performance of your program. A lot depends on the optimization settings of the compiler. A lot depends on the nature of the program. Does it make heavy use of the processor? Does it make heavy use of system memory? Does it spend a lot of its time interacting with slow devices (e.g., input and output)? The answers to these questions affect the answer to the question of whether to inline, and we leave that to a more advanced treatment of the subject. For an overview of the complexity of this issue, visit Marshall Cline's FAQ Lite site.2

An inline function is similar to a #define macro with one important difference: The substitution process for a #define macro is handled by the preprocessor, which is essentially a text editor. The substitution process for an inline function is handled by the compiler, which will perform the operation much more intelligently with proper type checking. We discuss this in more detail in the next section.

### Some Rules About inline Functions

- An inline function must be defined before it is called. (A declaration is not enough.)
- An inline definition can only occur once in any source code module.
- If a class member function's definition appears inside the class definition, the function is implicitly inline.

If a function is too complex, or the compiler options are switched, the compiler may ignore the inline directive. Most compilers refuse to inline functions that contain one or more of the following:

- while, for, do ... while statements
- switch statements
- More than a certain number of lines of code

If the compiler does refuse to inline a function, it treats it as a normal function and generates regular function calls.

2 http://www.parashift.com/c++-faq-lite/inline-functions.html

## 5.10.1 Inlining Versus Macro Expansion

Macro expansion is a mechanism for placing code inline by means of a preprocessor directive:

```cpp
#define MACRO_ID expr
```

This is different from an `inline` function.

Macro expansion provides no type-checking for arguments. It is essentially an editing operation: Each occurrence of `MACRO_ID` is replaced by `expr`. Careful use of parentheses in macros is necessary to avoid precedence errors, but parentheses won't solve all the problems associated with macros, as you can see in Example 5.19. Errors caused by macros can lead to strange (and unclear) compiler errors or, more dangerously, to invalid results. Example 5.19 demonstrates the latter situation.

### EXAMPLE 5.19 src/functions/inline.cpp

```cpp
// Inline functions vs macros

#include <iostream>
#define BADABS(X) ( (X) < 0 ? -(X) : X )
#define BADSQR(X) (X * X)
#define BADCUBE(X) (X * (X) * (X)

using namespace std;

inline double square(double x) {
    return x * x ;
}

inline double cube(double x) {
    return x * x * x ;
}

inline int absval(int n) {
    return (n >= 0) ? n : -n;
}

int main() {
    cout << "Comparing inline and #define\n" ;
    double t = 30.0;
    int i = 8, j = 8, k = 8, n = 8;
    cout << "\nBADSQR(t + 8) = " << BADSQR(t + 8)
<< "\nsquare(t + 8) = " << square(t + 8)
<< "\nBADCUBE(++i) = " << BADCUBE(++i)
<< "\ni = " << i
<< "\ncube(++j) = " << cube(++j)
<< "\nj = " << j
<< "\nBADABS(++k) = " << BADABS(++k)
<< "\nk = " << k
<< "\nabsval(++n) = " << absval(++n)
<< "\nn = " << n << endl;
}
```

Here is its output.

```
Comparing inline and #define

BADSQR(t + 8) = 278
square(t + 8) = 1444
BADCUBE(++i) = 1100
i = 11
cube(++j) = 729
j = 9
BADABS(++k) = 10
k = 10
absval(++n) = 9
n = 9
```

BADSQR(t+8) gives the wrong results because

```
= BADSQR(t + 8)
= (t + 8 * t + 8)        (preprocessor)
= (30.0 + 8 * 30.0 + 8)  (compiler)
= (30 + 240 + 8)         (runtime)
= 278
```

More troubling, however, are the errors produced by BADCUBE and BADABS, which both have sufficient parentheses to prevent the kind of error that occurred with BADSQR.

Here is what happened with BADCUBE(++i).

```
= BADCUBE(++i)
= ((++i) * (++i) * (++i) // left associativity
= ((10) * (10)) * (11)
= 1100
```

In general, code substitution macros should be avoided. They are regarded as evil by most serious C++ programmers. Preprocessor macros are used mostly for the following:

- 1. #ifdef/#define/#endif wrapping around header files to avoid multiple inclusion
- 2. #ifdef/#else/#endif to conditionally compile some parts of code but not others
- 3. __FILE__ and __LINE__ macros for debugging and profiling

As a rule, inline functions should be used instead of macros for code substitutions. The exception to this rule is the use of Qt macros that insert code into programs that use certain Qt classes. It is easy to see why some C++ experts look suspiciously at Qt's use of macros.

## 5.11 Functions with Variable-Length Argument Lists

In C and in C++, it is possible to define functions that have parameter lists ending with the ellipsis (...). The ellipsis enables the caller to specify the number of parameters and their types. The usual of such a function is from <stdio.h>:

```cpp
int printf(char* formatStr, ...)
```

This flexible mechanism permits calls such as

```cpp
printf("Eschew Obfuscation!\n");
printf("%d days hath %s\n", 30, "September");
```

To define a function that uses the ellipsis, you need to include the cstdarg library, which adds a set of macros for accessing the items in the argument list to the std namespace. There must be at least one parameter other than the ellipsis in the parameter list. A variable, usually named ap (argument pointer), of type va_list, is used to traverse the list of unnamed arguments. The macro

```
va_start(ap, p)
```

where p is the last-named parameter in the list, initializes ap so that it points to the first of the unnamed arguments. The macro

```
va_arg(ap, typename)
```
