

## 4 C++ 编程语言简述

and definition are identical, and we will use the two roughly synonymously in the sequel.<sup>4</sup>

The following fundamental data types are available in C++:

- Integers, declared as `int`.
- Floating point numbers, declared as `float` or `double` (these days, most programs use `double`).
- Booleans (variables which can hold the value `true` or `false`), declared as `bool`.
- Characters, declared as `char`.

Integers can also be declared using the additional modifiers `unsigned` (for non-negative integer variables) and `long` or `short`. Variables declared as `long` or `short` may represent a greater or smaller range of possible integers, but the actual implementation is machine and/or compiler dependent (See Stroustrup (1997)).

Within a given scope, all variables used in a C++ program must be declared exactly once. Variables may be declared anywhere within a program, but the scope of a declaration is limited by the brackets `{ }`. The outermost scope is given by a source file itself — variables declared outside any `{ }` block are called `global`. Variables are assigned values using the operator `=`. Listing 1.2 gives examples of variable declarations.

C++ also allows the declaration of pointers and references to variables. A pointer is the machine memory address holding a variable of a particular type, and a `reference` refers to contents of a particular block of machine memory. The statement

```cpp
double& x;
```

declares `x` to be a reference to a variable of type `double`. Thus the following statements

```cpp
double y = 0.0;
double& x = y;
x = 1.0;
cout << y << endl;
```

will print 1, whereas omitting the ampersand `&` in the declaration of `x` would result in 0 being displayed.

The statement

```cpp
double* p;
```

declares `p` to be a pointer variable to hold the address of a `double`. The ampersand operator can be used to determine the pointer to an existing variable. Conversely, a pointer is `de-referenced` (i.e. the contents of the memory to which it points is accessed) using the operator *. Thus

```cpp
double y = 0.0;
double* x = &y;
*x = 1.0;
cout << y << endl;
```

will again print 1.

Arrays of any data type can be created using square brackets. Thus

```cpp
int integer_array[5];
```

creates an array of five integers. Array elements can be accessed using the operator [ ], e.g.

```cpp
integer_array[2] = 213;
```

Note that the base index of such arrays is zero, i.e. the first element of the above array is accessed by integer_array[0]. The variable integer_array itself is a pointer to the first element in the array, thus

```cpp
int integer_array[5];
int* p = integer_array;
p[0] = 105;
cout << integer_array[0] << endl;
```

will display 105. Note also that the size of the array must be a constant known at compile time. Arrays, the size of which is only known at run time, must be dynamically allocated using the new operator (see Section 1.2.5). However, the object-oriented features of C++ allow such dynamic memory allocation to be encapsulated in utility classes, e.g. for vectors and matrices, obviating the need to worry about these issues when writing higher level programs.

Constants can be declared using the qualifier const, e.g.

```cpp
const int one = 1;
```

They must be initialised (assigned a value) at the time of declaration and cannot be modified. Additionally, sets of constant integer values can be defined as so-called enumerations using enum, e.g.

```cpp
enum currency {USD, EUR, JPY, AUD};
```

defines a new type currency, which may take the values USD, EUR, JPY or AUD (defined by default to be represented as integers 0, 1, 2, 3). We can then declare a variable domestic to be of type currency and initialise it to the value USD with the statement

```cpp
currency domestic = USD;
```

| Operator | Description | Usage |
| :--- | :--- | :--- |
| + | addition | expr + expr |
| + | unary plus | + expr |
| - | subtraction | expr - expr |
| - | unary minus | - expr |
| * | multiplication | expr * expr |
| / | division | expr / expr |
| % | modulo division (remainder) | expr % expr |

Table 1.1 Arithmetic operators in C++

### 1.2.2 Statements, expressions and operators

Each operation in a program is expressed by a statement. A statement may be a declaration, as in the previous section, a function call (see Section 1.2.4), or, in the most common case, an assignment of the form

```cpp
lvalue = expression;
```

An lvalue is a variable that can be assigned a value (i.e. not a constant), while expressions can be formed using the various C++ operators, e.g.

```cpp
x + y
```

is an expression.

C++ provides a variety of operators to produce the expressions, which make up the program statements. The assignment operator =, the "address of" operator &, the de-referencing operator * and the subscripting operator [ ] were already introduced in the previous section. The purpose of this section is to review the commonly used operators on built-in data types. Note that it is important to distinguish between unary operators (those that take one argument) and binary operators (those that take two, one on each side). For example, the unary operator * (de-referencing) has a quite different meaning than the binary operator * (multiplication).

Table 1.1 summarises the arithmetic operators available in C++.7 We can override operator precedence using parentheses, i.e.

```cpp
a + b*c
```

means

```cpp
a + (b*c)
```

7 Note that C++ does not provide an exponentiation operator. The operator ^ commonly used for this purpose is defined as bitwise exclusive OR in C++. Bit-level operators are not needed for our purposes, and thus not discussed here.

| Operator | Description | Usage |
| :--- | :--- | :--- |
| += | add and assign | lvalue += expr |
| -= | subtract and assign | lvalue -= expr |
| *= | multiply and assign | lvalue *= expr |
| /= | divide and assign | lvalue /= expr |
| %= | modulo division and assign | lvalue %= expr |

Table 1.2 Arithmetic assignment operators in C++

(no parentheses required). Thus parentheses are needed for

```cpp
(a + b)*c
```

The arithmetic operator symbols can also be combined with assignment operator symbol = to form operators such as

```cpp
x += 2; (add and assign)
```

This is equivalent to

```cpp
x = x + 2;
```

See Table 1.2 for a list of operators of this type. Furthermore, there are special unary operators to increment or decrement a value by 1. The statements

```cpp
x = x + 1;
x += 1; (add and assign)
x++; (post-increment)
++x; (pre-increment)
```

all have the same effect on x, and similarly

```cpp
y = y - 1;
y -= 1; (subtract and assign)
y--; (post-decrement)
--y; (pre-decrement)
```

all have the same effect on y.

Expressions typically result in a value, while assignments result in a reference. Thus

```cpp
a = b = 2;
```

which is interpreted as

```cpp
a = (b = 2); (1.2)
```

first assigns the value 2 to b. (b = 2) results in a reference to b, thus in this

| Operator | Description |
| :--- | :--- |
| == | equal |
| != | not equal |
| < | less than |
| <= | less than or equal |
| > | greater than |
| >= | greater than or equal |

Table 1.3 Comparison operators in C++

example the value of both a and b will be 2. This is what distinguishes the post-increment x++ from the pre-increment ++x, i.e.

```cpp
x = 3;
y = ++x;
```

will set both x and y to 4.

The comparison operators available in C++ are summarised in Table 1.3. These operators return Boolean values, i.e. true or false. Note the difference between the assignment operator = and the equality comparison operator ==, i.e.

```cpp
(x = 2)
```

will set x to the value 2 and the expression returns a reference to x (as in the example 1.2, above), which evaluates to true as x has value 2 and any non-zero value converts to a Boolean value of true. On the other hand,

```cpp
(x == 2)
```

does not modify x and returns true only if x has the value 2. The operators required to form Boolean expressions are summarised in Table 1.4. Using Boolean expressions, we can also create conditional expressions of the form

```cpp
expr1 ? expr2 : expr3
```

which returns the value of the expression expr2 if expr1 evaluates to true; otherwise it returns the value of expr3. Thus

```cpp
mx = (x>y) ? x : y;
```

will set mx to the greater of x and y.

### 1.2.3 Control flow

Control flow statements, i.e. conditional execution and loops, are the key elements of a programming language, which allow us to express algorithms as computer code. Simple conditional execution is controlled using if/else blocks, i.e.

