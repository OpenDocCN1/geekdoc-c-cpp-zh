
## There Are Some Things Even a Macro Won't Do

There are valid reasons to use macros (for details, turn to Item 34), but there are limits. This brings us to the final question.

## 2. What can a preprocessor macro not create? Why not?

In the standard, clause 2.1 defines the phases of translation. Preprocessing directives and macro expansions take place in phase 4. Thus, on a compliant compiler, it is not possible for a macro to create any of the following:

- a trigraph (trigraphs are replaced in phase 1);
- a universal character name (\uXXXX, replaced in phase 1);
- an end-of-line line-splicing backslash (replaced in phase 2);
- a comment (replaced in phase 3);
- another macro or preprocessing directive (expanded and executed in phase 4); or
- changes to a character literal (for example, 'x') or string literal (for example, "hello, world") via macro names inside the strings.

For this last point, as noted in 16.3/8 footnote 7:

> Since, by macro-replacement time, all character literals and string literals are preprocessing tokens, not sequences possibly containing identifier-like subsequences (see 2.1.1.2, translation phases), they are never scanned for macro names or parameters.

A published article once claimed that it's possible for a macro to create a comment as follows:

```
#define COMMENT SLASH(/)
#define SLASH(s) /##s
```

This is nonstandard and not portable, but it's an understandable mistake because it actually works on some popular compilers. Why does it work? Because those compilers don't implement the phases of translation correctly.

## Miscellaneous Topics

Some topics are important but don't lend themselves to easy pigeonholing. Our final five Items focus on four language features: initialization; forward declarations; typedef; and a concluding pair on namespaces. Items 39 and 40, in particular, finish off with answers to what is one of the most frequently asked questions about modern C++: When and how should you use namespaces, anyway? Enjoy.

## Item 36: Initialization

> What's the difference between direct initialization and copy initialization, and when are they used?

- 1. What is the difference between direct initialization and copy initialization?
- 2. Which of the following cases uses direct initialization, and which uses copy initialization?

```
class T : public S
{
public:
    T() : S(1),
          x(2) {}        // base initialization
                         // member initialization
    X x;
};

T f(T t )
{
    return t;            // passing a function argument
                         // returning a value
}

S s;
T t;
S& r = t;
reinterpret_cast<S&>(t); // performing a reinterpret_cast
static_cast<S&>(t); // performing a static_cast
dynamic_cast<T&>(r); // performing a dynamic cast
const_cast<const T&>(t); // performing a const_cast

try
{
    throw T(); // throwing an exception
}
catch( T t ) // handling an exception
{
}

f( T(s) ); // functional-notation type conversion
S a[3] = { 1, 2, 3 }; // brace-enclosed initializers
S* p = new S(4); // new expression
```

## SOLUTION

## 1. What is the difference between direct initialization and copy initialization?

Direct initialization means the object is initialized using a single (possibly conversion) constructor, and is equivalent to the form "T t(u);":

```
U u;
T t(u); // calls T::T( U& ) or similar
```

Copy initialization means the object is initialized using the copy constructor, after first calling a user-defined conversion if necessary, and is equivalent to the form "T t = u;":

```
T t2 = t1; // same type: calls T::T( T& ) or similar
T t3 = u; // different type: calls T::T( T(u) )
// or T::T( T::operator T() ) or similar
```

Aside: The reason for the "or similar" equivocation is that the copy and conversion constructors could take something slightly different from a plain reference (the reference could be const or volatile, or both), and the user-defined conversion constructor or operator could, in addition, take or return an object rather than a reference. Also, the copy and conversion constructors could have additional default arguments.

Note that in the last case ("T t3 = u;") the compiler could call both the user-defined conversion (to create a temporary object) and the T copy constructor (to construct t3 from the temporary), or it could choose to elide the temporary and construct t3 directly from u (which would end up being equivalent to "T t3(u);"). Either way, the unoptimized code must still be legal. In particular, the copy constructor must still be accessible, even if the call to it is optimized away.

In the C++ standard, the compiler's latitude to elide temporary objects has been restricted compared with the latitude compilers enjoyed in pre-standard times. Elision is still allowed, however, for this optimization and for the return value optimization. For more details, see Exceptional C++ [Sutter00] Item 42 about the basics, and Exceptional C++ Item 46 covering the change in the final standard.

Guideline

Prefer using the form “T t(u)” over “T t = u” for variable initialization.

## 2. Which of the following cases uses direct initialization, and which uses copy initialization?

In the standard, the thrilling section 8.5 covers most of these. There were also three tricks that don't involve initialization at all. Did you catch them?

```
class T : public S
{
public:
T() : S(1),      // base initialization
    X(x) {}      // member initialization
X x;
};
```

Base and member initialization both use direct initialization.

```
T f( T t )      // passing a function argument
{
    return t;   // returning a value
}
```

Passing and returning values both use copy initialization.

```
S s;
T t;
S& r = t;
```

```
reinterpret_cast<S&>(t);  // performing a reinterpret_cast
dynamic_cast<T&>(r);      // performing a dynamic_cast
const_cast<const T&>(t);  // performing a const_cast
```

Trick: No initialization of a new object is involved in these cases. Only references are created.

```
static_cast<S>(t);   // performing a static_cast
```

A static_cast uses direct initialization.

```
try
{
    throw T();     // throwing an exception
}
catch( T t )     // handling an exception
{
}
```

Throwing and catching an exception object both use copy initialization.
Note that in this particular code, there are two copies, for a total of three T objects.
A copy of the thrown object is made at the throw site. And in this case, a second copy is made because the handler catches the thrown object by value.
In general, though, prefer to catch exceptions by reference, not by value, to avoid making extra copies and to eliminate potential object slicing.¹

```
f(T(s));     // functional-notation type conversion
```

This function-style cast uses direct initialization.

```
S a[3] = { 1, 2, 3 };     // brace-enclosed initializers
```

Brace-enclosed initializers use copy initialization.

```
S* p = new S(4);     // new expression
```

Finally, new expressions use direct initialization.

## Item 37: Forward Declarations DIFFICULTY: 3

> Forward declarations are a great way to eliminate needless compile-time dependencies. But
> here's an example of a forward-declaration snare. How would you avoid it?

- 1. Forward declarations are very useful tools. In this case, they don't work as the programmer expected. Why are the marked lines errors?

```
// file f.h
//
class ostream;     // error
class string;     // error
string f( const ostream& );
```

- 2. Without including any other files, write the correct forward declarations for ostream and string above.

## SOLUTION

- 1. Forward declarations are very useful tools. In this case, they don't work as the programmer expected. Why are the marked lines errors?

```
// file f.h
//
class ostream; // error
class string; // error
string f(const ostream&);
```

Alas, you cannot forward-declare ostream and string this way because they are not classes. Both are typedefs of templates.

(True, you used to be able to forward-declare ostream and string this way in pre-standard C++, but that was many years ago. It is no longer possible in the standard language.)

- 2. Without including any other files, write the correct forward declarations for ostream and string above.

Short answer: This is not possible. In fact, it turns out there exists no standard and portable way to forward-declare ostream without including another file, and there is no standard and portable way to forward-declare string at all.

The reason we can't just forward-declare either of themselves is that the standard is explicit that we cannot write our own declarations to namespace std, which is where ostream and string live:

> It is undefined for a C++ program to add declarations or definitions to namespace std or namespaces within namespace std unless otherwise specified.

Among other things, this rule is intended to let vendors provide implementations of the standard library that have more template parameters for library templates than the standard requires (suitably defaulted, of course, to remain compatible). Even if we were allowed to forward-declare standard library templates and classes, we couldn't do it portably, because vendors are allowed to extend those declarations differently from implementation to implementation.

The best you can do (which is not a solution to the problem “without including any other files”) is the following:

```
#include <iosfwd>
#include <string>
```
