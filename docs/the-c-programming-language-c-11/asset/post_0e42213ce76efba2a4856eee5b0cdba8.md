
Where NAME is encountered as a token, it is replaced by rest of line. For example:

```
named = NAME
```

will expand into

```
named = rest of line
```

A macro can also be defined to take arguments. For example:

```
#define MAC(x,y) argument1: x argument2: y
```

When MAC is used, two argument strings must be presented. They will replace x and y when MAC() is expanded. For example:

```
expanded = MAC(foo bar, yuk yuk)
```

will be expanded into

```
expanded = argument1: foo bar argument2: yuk yuk
```

Macro names cannot be overloaded, and the macro preprocessor cannot handle recursive calls:

```
#define PRINT(a,b) cout<<(a)<<(b)
```

```
#define PRINT(a,b,c) cout<<(a)<<(b)<<(c) /* trouble?: redefines, does not overload */
```

```
#define FAC(n) (n)>1?n*FAC(n-1):1 /* trouble: recursive macro */
```

Macros manipulate character strings and know little about C++ syntax and nothing about C++ types or scope rules. Only the expanded form of a macro is seen by the compiler, so an error in a macro will be reported when the macro is expanded, not when it is defined. This leads to very obscure error messages.

Here are some plausible macros:

```
#define CASE break;case
```

```
#define FOREVER for(;;)
```

Here are some cleverly unnecessary macros:

```
#define PI 3.141593
```

```
#define BEGIN {
```

```
#define END }
```

Here are some dangerous macros:

```
#define SQUARE(a) a*a
```

```
#define INCR(xx) (xx)++
```

To see why they are dangerous, try expanding this:

```
int xx = 0; // global counter

void f(int xx)
{
    int y = SQUARE(xx+2); // y=xx+2*xx+2, that is, y=xx+(2*xx)+2

    INCR(xx); // increments argument xx (not the global xx)
}
```

If you must use a macro, use the scope resolution operator, ::, when referring to global names (§6.3.4) and enclose occurrences of a macro argument name in parentheses whenever possible. For example:

```
#define MIN(a,b) (((a)<(b))?(a):(b))
```

This handles the simpler syntax problems (which are often caught by compilers), but not the problems with side effects. For example:

```
int x = 1;
int y = 10;
int z = MIN(x++ , ++y); // x becomes 3; y becomes 11
```

If you must write macros complicated enough to require comments, it is wise to use /* -style comments because old C preprocessors that do not know about // comments are sometimes used as part of C++ tools. For example:

```
#define M2(a) something(a) /* thoughtful comment */
```

Using macros, you can design your own private language. Even if you prefer this “enhanced language” to plain C++, it will be incomprehensible to most C++ programmers. Furthermore, the preprocessor is a very simple-minded macro processor. When you try to do something nontrivial, you are likely to find it either impossible or unnecessarily hard to do. The auto, constexpr, const, decltype, enum, inline, lambda expressions, namespace, and template mechanisms can be used as better-behaved alternatives to many traditional uses of preprocessor constructs. For example:

```
const int answer = 42;

template<class T>
inline const T& min(const T& a, const T& b)
{
    return (a<b)?a:b;
}
```

When writing a macro, it is not unusual to need a new name for something. A string can be created by concatenating two strings using the ## macro operator. For example:

```
#define NAME2(a,b) a##b
```

```
int NAME2(hack,cah)();
```

will produce

```
int hackcah();
```

A single # before a parameter name in a replacement string means a string containing the macro argument. For example:

```
#define printx(x) cout << #x << " = " << x << '\n';
```

```
int a = 7;
string str = "asdf";
void f()
{
    printx(a); // cout << #a << " = " << a << '\n';
    printx(str); // cout << #str << " = " << str << '\n';
}
```

Writing f# == " rather than f# << " = " is obscure "clever code" rather than an error. Adjacent string literals are concatenated (§7.3.2).

### The directive

`#undef X`

ensures that no macro called X is defined – whether or not one was before the directive. This affords some protection against undesired macros. However, it is not always easy to know what the effects of X on a piece of code were supposed to be.

The argument list ("replacement list") of a macro can be empty:

```
#define EMPTY() std::cout << "empty\n"
EMPTY(); // print "empty\n"
EMPTY(); // error: macro replacement list missing
```

I have a hard time thinking of uses of an empty macro argument list that are not error-prone or malicious.

Macros can even be variadic. For example:

```
#define err_print(...) fprintf(stderr, "error: %s %d\n", __VA_ARGS__)
err_print("The answer", 54);
```

The ellipsis (...) means that __VA_ARGS__ represents the arguments actually passed as a string, so the output is:

```
error: The answer 54
```

## 12.6.1 Conditional Compilation

One use of macros is almost impossible to avoid. The directive

```
#ifdef IDENTIFIER
```

does nothing if IDENTIFIER is defined, but if it is not, the directive causes all input to be ignored until a #endif directive is seen. For example:

```
int t(int a
#ifdef arg_two
,int b
#endif
);
```

Unless a macro called arg_two has been #defined, this produces:

```
int t(int a
);
```

This example confuses tools that assume sane behavior from the programmer.

Most uses of #ifdef are less bizarre, and when used with restraint, #ifdef and its complement #ifndef do little harm. See also §15.3.3.

Names of the macros used to control #ifdef should be chosen carefully so that they don't clash with ordinary identifiers. For example:

```
struct Call_info {
    Node *arg_one;
    Node *arg_two;
    ...
};
```

This innocent-looking source text will cause some confusion should someone write:

```
#define arg_two x
```

Unfortunately, common and unavoidable headers contain many dangerous and unnecessary macros.

## 12.6.2 Predefined Macros

A few macros are predefined by the compiler (§iso.16.8, §iso.8.4.1):

- `__cplusplus`: defined in a C++ compilation (and not in a C compilation). Its value is 201103L in a C++11 program; previous C++ standards have lower values.
- `__DATE__`: date in "yyyy:mm:dd" format.
- `__TIME__`: time in "hh:mm:ss" format.
- `__FILE__`: name of current source file.
- `__LINE__`: source line number within the current source file.
- `__FUNC__`: an implementation-defined C-style string naming the current function.
- `__STDC_HOSTED__`: 1 if the implementation is hosted (§6.1.1); otherwise 0.

In addition, a few macros are conditionally defined by the implementation:

- `__STDC__`: defined in a C compilation (and not in a C++ compilation)
- `__STDC_MB_MIGHT_NEQ_WC__`: 1 if, in the encoding for `wchar_t`, a member of the basic character set (§6.1) might have a code value that differs from its value as an ordinary character literal
- `__STDCPP_STRICT_POINTER_SAFETY__`: 1 if the implementation has strict pointer safety (§34.5); otherwise undefined.
- `__STDCPP_THREADS__`: 1 if a program can have more than one thread of execution; otherwise undefined.

For example:

```
cout << "__FUNC__" << "() in file " << __FILE__ << " on line " << __LINE__ << "\n";
```

In addition, most C++ implementations allow a user to define arbitrary macros on the command line or in some other form of compile-time environment. For example, NDEBUG is defined unless the compilation is done in (some implementation-specific) "debug mode" and is used by the assert() macro (§13.4). This can be useful, but it does imply that you can't be sure of the meaning of a program just by reading its source text.

## 12.6.3 Pragmas

Implementations often provide facilities that differ from or go beyond what the standard offers. Obviously, the standard cannot specify how such facilities are provided, but one standard syntax is a line of tokens prefixed with the preprocessor directive #pragma. For example:

```
#pragma foo bar 666 foobar
```

If possible, #pragmas are best avoided.

## 12.7 Advice

- [1] “Package” meaningful operations as carefully named functions; §12.1.
- [2] A function should perform a single logical operation; §12.1.
- [3] Keep functions short; §12.1.
- [4] Don’t return pointers or references to local variables; §12.1.4.
- [5] If a function may have to be evaluated at compile time, declare it constexpr; §12.1.6.
- [6] If a function cannot return, mark it [[noreturn]]; §12.1.7.
- [7] Use pass-by-value for small objects; §12.2.1.
- [8] Use pass-by-const-reference to pass large values that you don’t need to modify; §12.2.1.
- [9] Return a result as a return value rather than modifying an object through an argument; §12.2.1.
- [10] Use rvalue references to implement move and forwarding; §12.2.1.
- [11] Pass a pointer if “no object” is a valid alternative (and represent “no object” by nullptr); §12.2.1.
- [12] Use pass-by-non-const-reference only if you have to; §12.2.1.
- [13] Use const extensively and consistently; §12.2.1.
- [14] Assume that a char* or a const char* argument points to a C-style string; §12.2.2.
- [15] Avoid passing arrays as pointers; §12.2.2.
- [16] Pass a homogeneous list of unknown length as an initializer_list<T> (or as some other container); §12.2.3.
- [17] Avoid unspecified numbers of arguments (...); §12.2.4.
- [18] Use overloading when functions perform conceptually the same task on different types; §12.3.
- [19] When overloading on integers, provide functions to eliminate common ambiguities; §12.3.5.
- [20] Specify preconditions and postconditions for your functions; §12.4.
- [21] Prefer function objects (including lambdas) and virtual functions to pointers to functions; §12.5.
- [22] Avoid macros; §12.6.
- [23] If you must use macros, use ugly names with lots of capital letters; §12.6.
