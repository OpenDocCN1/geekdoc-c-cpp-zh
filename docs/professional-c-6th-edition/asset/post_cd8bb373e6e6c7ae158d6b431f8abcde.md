
| OPERATOR | NAME OR CATEGORY | MEMBER FUNCTION OR GLOBAL FUNCTION | WHEN TO OVERLOAD | SAMPLE PROTOTYPES |
|---|---|---|---|---|
| `operator<<` `operator>>` | I/O stream operators (insertion and extraction) | Global function required | Whenever you want to provide these operations | `ostream& operator<<(ostream&, const T&);` `istream& operator>>(istream&, T&);` |
| `operator!` | Boolean negation operator | Member function recommended | Rarely, use bool or void* conversion instead | `bool operator!() const;` |
| `operator&&` `operator||` | Binary Boolean operators | Global function recommended | Rarely, if ever, because you lose short-circuiting; it's better to overload & and \| instead, as these never short-circuit | `bool operator&&(const T&, const T&);` |
| `operator[]` | Subscripting (array index) operator | Member function required | When you want to support subscripting | `T& operator[] (size_t);` `const T& operator[] (size_t) const;` |
| `operator()` | Function call operator | Member function required | When you want objects to behave like function pointers | Return type and parameters can vary; see later examples in this chapter |
| `operator type()` | Conversion, or cast, operators (separate operator for each type) | Member function required | When you want to provide conversions from your class to other types | `operator double() const;` |
| `operator ""_x` | User-defined literal operator | Global function required | When you want to support user-defined literals | `T operator""_x(long double d);` |
| operator new<br>operator new[] | Memory allocation routines | Member function recommended | When you want to control memory allocation for your classes (rarely) | void* operator new(size_t size);<br>void* operator new[](size_t size); |
| operator delete<br>operator delete[] | Memory deallocation routines | Member function recommended | Whenever you overload the memory allocation routines (rarely) | void operator delete(void* ptr) noexcept;<br>void operator delete[](void* ptr) noexcept; |
| operator*<br>operator-> | Dereferencing operators | Member function recommended for operator*<br>Member function required for operator-> | Useful for smart pointers | E& operator*() const;<br>E* operator->() const; |
| operator& | Address-of operator | N/A | Never | N/A |
| operator->* | Dereference pointer-to-member | N/A | Never | N/A |
| operator, | Comma operator | N/A | Never | N/A |

## Rvalue References

Chapter 9 discusses move semantics and rvalue references. It demonstrates these by defining move assignment operators, which are used by the compiler in cases where the source object is a temporary object that will be destroyed after the assignment, or an object that is explicitly moved from using std::move(). The normal assignment operator from the preceding table has the following prototype:

```
T& operator=(const T&);
```

The move assignment operator has almost the same prototype, but uses an rvalue reference. It modifies the argument so it cannot be passed as const. See Chapter 9 for details.

```
T& operator=(T&&) noexcept;
```

## Precedence and Associativity

In statements containing multiple operators, the *precedence* of the operators is used to decide which operators need to be executed before other operators. For example, `*` and `/` are always executed before `+` and `-`.

The *associativity* can be either left-to-right or right-to-left and specifies in which order operators of the same precedence are executed.

The following table lists the precedence and associativity of all available C++ operators, including those that you cannot overload and operators you haven't seen mentioned in this book yet. Operators with a lower precedence number are executed before operators with a higher precedence number. In the table, `T` represents a type, while `x`, `y`, and `z` represent objects:

| PRECEDENCE | OPERATOR | ASSOCIATIVITY |
| :--- | :--- | :--- |
| 1 | :: | Left-to-right |
| 2 | x++ x-- x() x[] T() T{} . ->* | Left-to-right |
| 3 | ++x --x +x -x ! ~ *x &x (T) sizeof co_await new delete new[] delete[] | Right-to-left |
| 4 | .* ->* | Left-to-right |
| 5 | x*y x/y x%y | Left-to-right |
| 6 | x+y x-y | Left-to-right |
| 7 | << >> | Left-to-right |
| 8 | <=> | Left-to-right |
| 9 | < <= > >= | Left-to-right |
| 10 | == != | Left-to-right |
| 11 | x&y | Left-to-right |
| 12 | ^ | Left-to-right |
| 13 | \| | Left-to-right |
| 14 | && | Left-to-right |
| 15 | \|\| | Left-to-right |
| 16 | x?y:z throw co_yield = += -= *= /= %= <<= >>= &= ^= \|= | Right-to-left |
| 17 | , | Left-to-right |

## Relational Operators

The following set of function templates for relational operators are defined in <utility> in the std::rel_ops namespace:

```
template<class T> bool operator!=(const T& a, const T& b); // Needs operator==
template<class T> bool operator>(const T& a, const T& b); // Needs operator<
template<class T> bool operator<=(const T& a, const T& b); // Needs operator<
template<class T> bool operator>=(const T& a, const T& b); // Needs operator<
```

These function templates define the operators !=, >, <=, and >= in terms of the == and < operators for any class. So, if you implement operator== and < for your class, you get the other relational operators for free with these templates.

However, there are a lot of problems with this technique. A first problem is that those operators might be created for all classes that you use in relational operations, not only for your own class.

A second problem with this technique is that utility templates such as std::greater<T> (discussed in Chapter 19, “Function Pointers, Function Objects, and Lambda Expressions”) do not work with those automatically generated relational operators.

Yet another problem with these is that implicit conversions won’t work.

Finally, with C++20's three-way comparison operator and the fact that C++20 has deprecated the std::rel_ops namespace, there is no longer any reason to still use rel_ops.

WARNING Never use std::rel_ops; it has been deprecated since C++20! Instead, to add support for all six comparison operators to a class, just explicitly default or implement operator<=> and possibly operator== for the class. See Chapter 9 for details.

## Alternative Notation

C++ supports the following alternative notations for a selection of operators. These were mainly used in the old days when using character sets that didn't include certain characters such as \, |, and ^.

| OPERATOR | ALTERNATIVE NOTATION | OPERATOR | ALTERNATIVE NOTATION |
| :--- | :--- | :--- | :--- |
| && | and | ! | not_eq |
| &= | and_eq | \|\| | or |
| & | bitand | \|= | or_eq |
| \| | bitor | ^ | xor |
| ~ | compl | ^= | xor_eq |
| ! | not | | |

## OVERLOADING THE ARITHMETIC OPERATORS

Chapter 9 shows how to write the binary arithmetic operators and the shorthand arithmetic assignment operators, but it does not cover how to overload the other arithmetic operators.

## Overloading Unary Minus and Unary Plus

C++ has several unary arithmetic operators. Two of these are unary minus and unary plus. Here is an example of these operators using ints:

```
```cpp
int i, j { 4 };
i = -j;   // Unary minus
i = +i;   // Unary plus
j = +(-i); // Apply unary plus to the result of applying unary minus to i.
j = -(-i); // Apply unary minus to the result of applying unary minus to i.
```
```

Unary minus negates the operand, while unary plus returns the operand directly. Note that you can apply unary plus or unary minus to the result of unary plus or unary minus. These operators don't change the object on which they are called so you should make them const.
