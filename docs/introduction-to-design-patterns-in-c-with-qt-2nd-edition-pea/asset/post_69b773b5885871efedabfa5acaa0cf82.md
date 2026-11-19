
Programmers often exploit this system with statements like

```
if ( x != 0 && y/x < z ) {
// do something ...
}
else {
// do something else ...
}
```

If x were equal to 0, evaluating the second expression would produce a runtime error. Fortunately, that cannot happen.

Logical expressions often use both && and ||. It is important to remember that && has higher precedence than ||. In other words,

```
expr1 || expr2 && expr3,
means
expr1 || (expr2 && expr3),
not
(expr1 || expr2) && expr3,
```

## 19.4 Enumerations

In Chapter 2, “Top of the class,” we discussed at some length how you can add new types to the C++ language by defining classes. Another way to add new types to C++ deserves some more discussion.

The keyword enum is used for assigning integral values to C++ identifiers. For example, when designing data structures that perform bitwise operations, it is convenient to give names to the various bitmasks. Qt frequently uses enums for this. A good example can be seen in QFileDialog::Option. The main purpose for an enum is to make the code more readable and, hence, easier to maintain. For example:

```
enum { UNKNOWN, JAN, FEB, MAR };
```

defines three constant identifiers, numbered in ascending order, starting at 0. It is equivalent to

```
enum { UNKNOWN=0, JAN=1, FEB=2, MAR=3 };
```

The identifiers JAN, FEB, and MAR are called **enumerators**. They can be defined and initialized to arbitrary integer values. Because enumerators are `const` items, their names are frequently spelled with uppercase letters. (Qt does not follow this convention, however.)

```
enum Ages {MANNY = 10, MOE, JACK = 23,
    SCOOTER = JACK + 10};
```

If the first enumerator, MANNY, had not been initialized, it would automatically get the value 0. Because MANNY has been initialized to 10 and MOE was not assigned a value, the value of MOE is 11. The values of enumerators need not be distinct.

Assigning a name to an enum defines a new type. For example:

```
enum Winter {JAN=1, FEB, MAR, MARCH = MAR };
```

The name Winter is called a **tag name**. Now it is possible to declare variables of type Winter.

```
Winter m = JAN;
int i = JAN; // OK - enum can be implicitly converted to int.
m = i; // error - explicit cast is required.
m = static_cast<Winter>(i); // OK
i = m; // OK
m = 4; // error
```

The tag name and the enumerators must be distinct identifiers within their scope.

Enumerator values can be implicitly converted to ordinary integer types, but the reverse is not possible without an explicit cast. Example 19.3 demonstrates the use of enum and shows how enumerators look when they are printed out.

### EXAMPLE 19.3 src/enums/enumts.cpp

```
#include <iostream>
using namespace std;
int main(int, char** ) {
    enum Signal { off, on } sig;
    sig = on;
    enum Answer { no, yes, maybe = -1 };
    Answer ans = no;
    // enum Neg {no,false} c;
    enum { lazy, hazy, crazy } why;
    int i, j = on;
    sig = off;
    i = ans;
// ans = s
ans = static_cast<Answer>(sig);
ans = (sig ? no : yes);
sig = static_cast<Signal>(9);
Signal sig2(sig);
why = hazy;
cout << "sig2, ans, i, j, why "
<< sig2 << ans << i << j << why << endl;
return 0;
}
```

### Output:

```
src/enums> ./enums
sig2, ans, i, j, why 91011
src/enums>
```

- 1 A new type, two new `enum` identifiers, and a variable definition all in one line.
- 2 Just the type/`enum` definitions.
- 3 An instance of an `enum`.
- 4 Illegal redefinitions of identifiers.
- 5 An unnamed `enum` variable.
- 6 An `enum` can always convert to `int`.
- 7 Conversions between `enum` types cannot be done implicitly.
- 8 Conversion is okay with a `cast`.
- 9 Bad news!
- 10 Have we added an unnamed enumerator?

## 19.5 Signed and Unsigned Integral Types

This section explains the differences between signed and unsigned integral types.

The underlying binary representation of an object x of any integral type looks like this (assuming n-bit storage):

```
d<sub>n-1</sub>d<sub>n-2</sub> · · · d<sub>1</sub>d<sub>0</sub>
```

where each d<sub>i</sub> is either 0 or 1. The computation of the decimal equivalent value of x depends on whether x is an unsigned or signed type. If x is unsigned, the decimal equivalent value is

```
d<sub>n-1</sub>∗2<sup>n-1</sup> + d<sub>n-2</sub>∗2<sup>n-2</sup> + ... + d<sub>2</sub>∗2<sup>2</sup> + d<sub>1</sub>∗2<sup>1</sup> + d<sub>0</sub>∗2<sup>0</sup>
```

The largest (positive) value that can be expressed by an unsigned integer is therefore,

```
2<sup>n</sup> - 1 = 1∗2<sup>n-1</sup> + 1∗2<sup>n-2</sup> + ... + 1∗2<sup>2</sup> + 1∗2<sup>1</sup> + 1∗2<sup>0</sup>
```

If x is signed, the decimal equivalent value is

```
d<sub>n-1</sub>∗ -(2<sup>n-1</sup>) + d<sub>n-2</sub>∗2<sup>n-2</sup> + ... + d<sub>2</sub>∗2<sup>2</sup> + d<sub>1</sub>∗2<sup>1</sup> + d<sub>0</sub>∗2<sup>0</sup>
```

The largest (positive) value that can be expressed by a signed integer is

```
2<sup>n-1</sup> - 1 = 0∗ -(2<sup>n-1</sup>) + 1∗2<sup>n-2</sup> + ... + 1∗2<sup>2</sup> + 1∗2<sup>1</sup> + 1∗2<sup>0</sup>
```

This is called **two's complement** representation. To determine the representation of the negative of a signed integer,

- 1. Compute the **one's complement** of the number (i.e., replace each bit with its complement).
- 2. Add 1 to the one's complement produced in the first step.

### 8-Bit Integer Example

Suppose that you have a tiny system that uses only 8 bits to represent a number. On this system, the largest unsigned integer would be

```
11111111 = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
```

But that same number, interpreted as a signed integer, would be

```
11111111 = -128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = -1
```

### 19.5.1 Exercises: Signed and Unsigned Integral Types

You be the computer.
For Example 19.4, Example 19.5, and Example 19.6, simulate the action of the computer as it executes the given code and specify what you think the output will be. Then compile and run the code yourself to see if your output is correct. If you disagree with the computer, try to explain why.

- 1. EXAMPLE 19.4 src/types/test1.cpp

```
#include <iostream>
using namespace std;
int main() {
    unsigned n1 = 10;
    unsigned n2 = 9;
    char *cp;
    cp = new char[n2 - n1];
    if (cp == 0)
        cout << "That's all!" << endl;
    cout << "bye bye!" << endl;
}
```

- 2. EXAMPLE 19.5 src/types/test2.cpp

```
#include <iostream>
using namespace std;
int main() {
    int x(7), y = 11;
    char ch = 'B';
    double z(1.34);
    ch += x;
    cout << ch << endl;
    cout << y + z << endl;
    cout << x + y * z << endl;
    cout << x / y * z << endl;
}
```

- 3. EXAMPLE 19.6 src/types/testct3.cpp

```
#include <iostream>
using namespace std;
bool test(int x, int y)
{
    return x / y;
}
int main()
{
    int m = 17, n = 18;
    cout << test(m,n) << endl;
    cout << test(n,m) << endl;
    m += n;
    n /= 5;
    cout << test(m,n) << endl;
}
```

- 4. It is generally a bad idea to mix signed and unsigned numbers in any computation or comparison. Predict the output of running Example 19.7.

### EXAMPLE 19.7 src/types/unsigned.cpp

```
#include <iostream>
using namespace std;
int main()
{
    unsigned u(500);
    int i(-2);
    if (u > i)
        cout << "- u = " << i - u << endl;
    else
        cout << "u <= i" << endl;
    cout << "- u = " << i - u << endl;
    cout << "i + u = " << i + u << endl;
    cout << "u / i = " << u / i << endl;
    cout << "i + u = " << i + u << endl;
}
```

## 19.6 Standard Expression Conversions

This section discusses expression conversions, including implicit type conversions through promotion or demotion, and explicit casting through a variety of casting mechanisms.

Suppose x and y are numeric variables. An expression of the form x op y has both a value and a type. When this expression is evaluated, temporary copies of x and y are used. If x and y have different types, the one with the shorter type may need to be converted (widened) before the operation can be performed.

An implicit conversion of a number that preserves its value is called a promotion.

### Automatic Expression Conversion Rules for x op y

- 1. Any bool, char, signed char, unsigned char, enum, short int, or unsigned short int is promoted to int. This is called an integral promotion.

- 2. If, after the first step, the expression is of mixed type, then the operand of the smaller type is promoted to that of the larger type, and the value of the expression has that type.

- 3. The hierarchy of types is indicated by the arrows in Figure 19.1.

![](img/12fdd2321a174fc4308428425c32fe0d_601_0.png)

### FIGURE 19.1 Hierarchy of Basic Types

The relationship between unsigned and long depends on the implementation. For example, on a system that implements int with the same number of bytes as long, it would not be possible to promote unsigned to long, so the promotion process would bypass long and promote unsigned to unsigned long. Now assume that you have the following declarations:

```
double d;
int i;
```
