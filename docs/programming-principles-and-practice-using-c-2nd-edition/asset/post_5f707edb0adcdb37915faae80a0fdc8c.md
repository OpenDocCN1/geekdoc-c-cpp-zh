
development environments insist, so please use this convention for your source code.

In principle, #include "file.h" simply copies the declarations from file.h into your file at the point of the #include. For example, we could write a header f.h:

```
f.h:
int f(int);
```

and include it in our file user.cpp:

```
// user.cpp
#include "f.h"
int g(int i)
{
    return f(i);
}
```

When compiling user.cpp the compiler would do the #include and compile

```
int f(int);
int g(int i)
{
    return f(i);
}
```

Since #includes logically happen before anything else a compiler does, handling #includes is part of what is called preprocessing (§A.17).

For consistency checking, we #include a header both in source files that use its declarations and in source files that provide definitions for those declarations. That way, the compiler catches errors as soon as possible. For example, imagine that the implementer of Token_stream::putback() made mistakes:

```
Token Token_stream::putback(Token t)
{
    buffer.push_back(t);
    return t;
}
```

This looks innocent enough. Fortunately, the compiler catches the mistakes because it sees the (mangled) declaration of Token_stream::putback(). Comparing that declaration with our definition, the compiler finds that putback() should not return a Token and that buffer is a Token, rather than a vector<Token>, so we can't use push_back(). Such mistakes occur when we work on our code to improve it, but don't quite get a change consistent throughout a program.

Similarly, consider these mistakes:

```cpp
Token t = ts.gett();    // error: no member gett
// ...
ts.putback();           // error: argument missing
```

The compiler would immediately give errors; the header token.h gives it all the information it needs for checking.

Our std_lib_facilities.h header contains declarations for the standard library facilities we use, such as cout, vector, and sqrt(), together with a couple of simple utility functions, such as error(), that are not part of the standard library. In §12.8 we show how to use the standard library headers directly.

A header will typically be included in many source files. That means that a header should only contain declarations that can be duplicated in several files (such as function declarations, class definitions, and definitions of numeric constants).

## 8.4 Scope

A scope is a region of program text. A name is declared in a scope and is valid (is “in scope”) from the point of its declaration until the end of the scope in which it was declared. For example:

```cpp
void f()
{
    g();                // error: g() isn't (yet) in scope
}

void g()
{
    f();                // OK: f() is in scope
}

void h()
{
    int x = y;          // error: y isn't (yet) in scope
    int y = x;        // OK: x is in scope
    g();              // OK: g() is in scope
}
```

Names in a scope can be seen from within scopes nested within it. For example, the call of f() is within the scope of g() which is “nested” in the global scope. The global scope is the scope that’s not nested in any other. The rule that a name must be declared before it can be used still holds, so f() cannot call g().

There are several kinds of scopes that we use to control where our names can be used:

- The global scope: the area of text outside any other scope
- A namespace scope: a named scope nested in the global scope or in another namespace; see §8.7
- A class scope: the area of text within a class; see §9.2
- A local scope: between { ... } braces of a block or in a function argument list
- A statement scope: e.g., in a for-statement

The main purpose of a scope is to keep names local, so that they won’t interfere with names declared elsewhere. For example:

```
void f(int x)     // f is global; x is local to f
{
    int z = x+7;      // z is local
}

int g(int x)      // g is global; x is local to g
{
    int f = x+2;      // f is local
    return 2*f;
}
```

Or graphically:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_300_0.png)

Here f()’s x is different from g()’s x. They don’t “clash” because they are not in the same scope: f()’s x is local to f and g()’s x is local to g. Two incompatible declarations in the same scope are often referred to as a clash. Similarly, the f defined and used within g() is (obviously) not the function f().

Here is a logically equivalent but more realistic example of the use of local scope:

```
int max(int a, int b) // max is global; a and b are local
{
    return (a>=b) ? a : b;
}

int abs(int a) // not max's a
{
    return (a<0) ? -a : a;
}
```

You find max() and abs() in the standard library, so you don't have to write them yourself. The ?: construct is called an arithmetic if or a conditional expression. The value of (a>=b)?a:b is a if a>=b and b otherwise. A conditional expression saves us from writing long-winded code like this:

```
int max(int a, int b) // max is global; a and b are local
{
    int m; // m is local
    if (a>=b)
        m = a;
    else
        m = b;
    return m;
}
```

So, with the notable exception of the global scope, a scope keeps names local. For most purposes, locality is good, so keep names as local as possible. When I declare my variables, functions, etc. within functions, classes, namespaces, etc., they won't interfere with yours. Remember: Real programs have many thousands of named entities. To keep such programs manageable, most names have to be local.

Here is a larger technical example illustrating how names go out of scope at the end of statements and blocks (including function bodies):

```
if (x) { // ...
    class My_vector { // ...
        vector<int> v; // v is in class scope
public:
int largest()
{
  int r = 0;          // r is local (smallest nonnegative int)
  for (int i = 0; i<v.size(); ++i)   // i is in the for's statement scope
    r = max(r,abs(v[i]));   // i is in the for's statement scope
  // no i here
  return r;
}
// no r here
};
// no v here
```

```
int x;          // global variable — avoid those where you can
int y;
```

```
int f()
{
  int x;          // local variable, hides the global x
  x = 7;          // the local x
  {
    int x = y;    // local x initialized by global y, hides the previous local x
    ++x;          // the x from the previous line
  }
  ++x;            // the x from the first line of f()
  return x;
}
```

Whenever you can, avoid such complicated nesting and hiding. Remember: "Keep it simple!"

The larger the scope of a name is, the longer and more descriptive its name should be: x, y, and f are horrible as global names. The main reason that you don't want global variables in your program is that it is hard to know which functions modify them. In large programs, it is basically impossible to know which functions modify a global variable. Imagine that you are trying to debug a program and you find that a global variable has an unexpected value. Who gave it that value? Why? What functions write to that value? How would you know? The function that wrote a bad value to that variable may be in a source file you have never seen! A good program will have only very few (say, one or two), if any, global variables. For example, the calculator in Chapters 6 and 7 had two global variables: the token stream, ts, and the symbol table, names.

Note that most C++ constructs that define scopes nest:

- Functions within classes: member functions (see §9.4.2)

```
class C {
public:
    void f();     // a member function can be defined within its class
    void g()
    {
        // ...
    }
};

void C::f()       // a member definition can be outside its class
{
    // ...
}
```

This is the most common and useful case.

- Classes within classes: member classes (also called nested classes)

```
class C {
public:
    class M {     // ...
        // ...
    };
};
```

This tends to be useful only in complicated classes; remember that the ideal is to keep classes small and simple.

- Classes within functions: local classes

```
void f()
{
    class L {     // ...
        // ...
    };
    // ...
}
```

Avoid this; if you feel the need for a local class, your function is probably far too long.
