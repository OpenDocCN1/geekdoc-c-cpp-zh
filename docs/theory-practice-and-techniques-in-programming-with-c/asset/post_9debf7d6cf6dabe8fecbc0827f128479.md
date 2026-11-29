
follows:

```cpp
type variable_name = value;
```

Some examples are:

```cpp
extern int d = 3, f = 5; // declaration of d and f.
```

```cpp
int d = 3, f = 5; // definition and initializing d and f.
```

```cpp
char x = 'A'; // the variable x has the value A.
```

For definition without an initializer: variables with static storage duration are implicitly initialized with NULL (all bytes have the value 0); the initial value of all other variables is undefined.

## Variable Declaration in C++

A variable declaration provides assurance to the compiler that there is one variable existing with the given type and name so that compiler proceed for further compilation without needing complete detail about the variable. A variable declaration has its meaning at the time of compilation only, compiler needs actual variable definition at the time of linking of the program.

A variable declaration is useful when you are using multiple files and you define your variable in one of the files which will be available at the time of linking of the program. You will use **extern** keyword to declare a variable at any place. Though you can declare a variable multiple times in your C++ program, but it can be defined only once in a file, a function or a block of code.

## Example

Try the following example where a variable has been declared at the top, but it has been defined inside the main function:

```cpp
#include <iostream>
using namespace std;

// Variable declaration:
extern int a, b;
extern int c;
extern float f;

int main () {
// Variable definition:
int a, b;
int c;
float f;

// actual initialization
a = 10;
b = 20;
c = a + b;

cout << c << endl;

f = 70.0/3.0;
cout << f << endl;

return 0;
}
```

When the above code is compiled and executed, it produces the following result –

30

23.3333

Same concept applies on function declaration where you provide a function name at the time of its declaration and its actual definition can be given anywhere else. For example –

```cpp
// function declaration
int func();

int main() {
  // function call
  int i = func();
}

// function definition

int func() {
  return 0;
}
```

## Lvalues and Rvalues

There are two kinds of expressions in C++ –

- **lvalue** – Expressions that refer to a memory location is called “lvalue” expression. An lvalue may appear as either the left-hand or right-hand side of an assignment.
- **rvalue** – The term rvalue refers to a data value that is stored at some address in memory. An rvalue is an expression that cannot have a value assigned to it which means an rvalue may appear on the right- but not left-hand side of an assignment.

Variables are lvalues and so may appear on the left-hand side of an assignment. Numeric literals are rvalues and so may not be assigned and can not appear on the left-hand side. Following is a valid statement –

```cpp
int g = 20;
```

But following is not a valid statement and would generate compile-time error –

```cpp
10 = 20;
```

## Constants

Constants refer to fixed values that the program may not alter and they are called **literals**.

Constants can be of any of the basic data types and can be divided into Integer Numerals, Floating-Point Numerals, Characters, Strings and Boolean Values.

Again, constants are treated just like regular variables except that their values cannot be modified after their definition.

## Integer literals

An integer literal can be a decimal, octal, or hexadecimal constant. A prefix specifies the base or radix: 0x or 0X for hexadecimal, 0 for octal, and nothing for decimal.

An integer literal can also have a suffix that is a combination of U and L, for unsigned and long, respectively. The suffix can be uppercase or lowercase and can be in any order.

Here are some examples of integer literals:

```cpp
212    // Legal
215u   // Legal
0xFeeL // Legal
078    // Illegal: 8 is not an octal digit
032UU  // Illegal: cannot repeat a suffix
```

Following are other examples of various types of Integer literals:

```cpp
85    // decimal
0213  // octal
0x4b  // hexadecimal
30    // int
30u   // unsigned int
30l   // long
30ul  // unsigned long
```

## Floating-point literals

A floating-point literal has an integer part, a decimal point, a fractional part, and an exponent part. You can represent floating point literals either in decimal form or exponential form.

28 Theory, Practice and Techniques in Programming with C++

While representing using decimal form, you must include the decimal point, the exponent, or both and while representing using exponential form, you must include the integer part, the fractional part, or both. The signed exponent is introduced by e or E.

Here are some examples of floating-point literals:

```cpp
3.14159     // Legal

314159E-5L  // Legal

510E        // Illegal: incomplete exponent

210f        // Illegal: no decimal or exponent

.e55        // Illegal: missing integer or fraction
```

## Boolean literals

There are two Boolean literals and they are part of standard C++ keywords:

- A value of **true** representing true.
- A value of **false** representing false.

You should not consider the value of true equal to 1 and value of false equal to 0.

## Character literals

Character literals are enclosed in single quotes. If the literal begins with L (uppercase only), it is a wide character literal (e.g., L'A') and should be stored in **wchar_t** type of variable. Otherwise, it is a narrow character literal (e.g., 'A') and can be stored in a simple variable of **char** type.

A character literal can be a plain character (e.g., 'A'), an escape sequence (e.g., '\n'), or a universal character (e.g., '\u0000').

There are certain characters in C++ when they are preceded by a backslash they will have special meaning and they are used to represent like newline (\n) or tab (\t). Here, you have a list of some of such escape sequence codes:

| Escape sequence | Meaning |
| --- | --- |
| \\\\ | \ character |
| \\t | tab character |
| \\" | " character |
| \\? | ? character |
| \\a | Alert or bell |
| \\b | Backspace |
| \\f | Form feed |
| \\n | Newline |
| \\r | Carriage return |
| \\t | Horizontal tab |
| \\v | Vertical tab |
| \\ooo | Octal number of one to three digits |
| \\xhh... | Hexadecimal number of one or more digits |

Following is the example to show few escape sequence characters:

```cpp
#include <iostream>
using namespace std;

int main() {
  cout << "Hello\tWorld\n\n";
  return 0;
}
```

When the above code is compiled and executed, it produces the following result:

Hello  World

## String literals

String literals are enclosed in double quotes. A string contains characters that are similar to character literals: plain characters, escape sequences, and universal characters.

You can break a long line into multiple lines using string literals and separate them using whitespaces.

Here are some examples of string literals. All the three forms are identical strings.

```cpp
"hello, dear"
"hello, \
dear"
"hello, " "d" "ear"
```

## Defining Constants

There are two simple ways in C++ to define constants:

- Using **#define** preprocessor.
- Using **const** keyword.

## The #define Preprocessor

Following is the form to use #define preprocessor to define a constant:

```cpp
#define identifier value
```

Following example explains it in detail:

```cpp
#include <iostream>
using namespace std;

#define LENGTH 10
#define WIDTH  5
#define NEWLINE '\n'
int main() {
  int area;

  area = LENGTH * WIDTH;
  cout << area;
  cout << NEWLINE;
  return 0;
}
```

When the above code is compiled and executed, it produces the following result:

50

## The const Keyword

You can use **const** prefix to declare constants with a specific type as follows:

```cpp
const type variable = value;
```

Following example explains it in detail:

```cpp
#include <iostream>
using namespace std;

int main() {
    const int LENGTH = 10;
    const int WIDTH = 5;
    const char NEWLINE = '\n';
    int area;

    area = LENGTH * WIDTH;
    cout << area;
    cout << NEWLINE;
    return 0;
}
```

When the above code is compiled and executed, it produces the following result:

50

Note that it is a good programming practice to define **constants** in CAPITALS.

**Constants** refer to fixed values that the program may not alter and they are called literals. Constants can be of any of the basic data types and can be divided into Integer Numerals, Floating-Point Numerals, Characters, Strings, and Boolean Values.
