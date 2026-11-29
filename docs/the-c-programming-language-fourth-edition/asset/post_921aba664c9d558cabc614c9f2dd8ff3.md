
The repeated qualification std is tedious and distracting. In particular, we repeat std::string four times in this small example. To alleviate that we can use a using-declaration to say that in this code string means std::string:

```cpp
using std::string;

// use “string” to mean “std::string”
std::vector<string> split(const string& s)
// split s into its whitespace-separated substrings
{
    std::vector<string> res;
    std::istringstream iss(s);
    for (string buf; iss>>buf;)
        res.push_back(buf);
    return res;
}
```

A using-declaration introduces a synonym into a scope. It is usually a good idea to keep local synonyms as local as possible to avoid confusion.

When used for an overloaded name, a using-declaration applies to all the overloaded versions.

For example:

```cpp
namespace N {
    void f(int);
    void f(string);
};

void g()
{
    using N::f;
    f(789); // N::f(int)
    f("Bruce"); // N::f(string)
}
```

For the use of using-declarations within class hierarchies, see §20.3.5.

## 14.2.3 using-Directives

In the split() example (§14.2.2), we still had three uses of std:: left after introducing a synonym for std::string. Often, we like to use every name from a namespace without qualification. That can be achieved by providing a using-declaration for each name from the namespace, but that’s tedious and requires extra work each time a new name is added to or removed from the namespace. Alternatively, we can use a using-directive to request that every name from a namespace be accessible in our scope without qualification. For example:

```cpp
// make every name from std accessible
using namespace std;

vector<string> split(const string& s)
// split s into its whitespace-separated substrings
{
    vector<string> res;
    istringstream iss(s);
    for (string buf; iss>>buf;)
        res.push_back(buf);
    return res;
}
```

A using-directive makes names from a namespace available almost as if they had been declared outside their namespace (see also §14.4). Using a using-directive to make names from a frequently used and well-known library available without qualification is a popular technique for simplifying code. This is the technique used to access standard-library facilities throughout this book. The standard-library facilities are defined in namespace std.

Within a function, a using-directive can be safely used as a notational convenience, but care should be taken with global using-directives because overuse can lead to exactly the name clashes that namespaces were introduced to avoid. For example:

```cpp
namespace Graph_lib {
    class Shape { /* ... */ };
    class Line : Shape { /* ... */ };
    class Poly_line : Shape { /* ... */ };
    // connected sequence of lines
    class Text : Shape { /* ... */ };
    // text label
    Shape operator+(const Shape&, const Shape&);
    // compose
    Graph_reader open(const char*); // open file of Shapes
}

namespace Text_lib {
    class Glyph { /* ... */ };
    class Word { /* ... */ };
    // sequence of Glyphs
    class Line { /* ... */ };
    // sequence of Words
    class Text { /* ... */ };
    // sequence of Lines
    File* open(const char*); // open text file
    Word operator+(const Line&, const Line&);
    // concatenate
}

using namespace Graph_lib;
using namespace Text_lib;

Glyph g1; // Text_lib::Glyph
vector<Shape*> vs; // Graph_lib::Shape
```

So far, so good. In particular, we can use names that do not clash, such as Glyph and Shape. However, name clashes now occur as soon as we use one of the names that clash – exactly as if we had not used namespaces. For example:

```cpp
Text txt;
// error: ambiguous
```

```cpp
File* fp = open("my_precious_data");
// error: ambiguous
```

Consequently, we must be careful with using-directives in the global scope. In particular, don’t place a using-directive in the global scope in a header file except in very specialized circumstances (e.g., to aid transition) because you never know where a header might be #included.

## 14.2.4 Argument-Dependent Lookup

A function taking an argument of user-defined type X is more often than not defined in the same namespace as X. Consequently, if a function isn't found in the context of its use, we look in the namespaces of its arguments. For example:

```cpp
namespace Chrono {
    class Date { /* ... */ };

    bool operator==(const Date&, const std::string&);

    std::string format(const Date&);
    // make string representation

    // ...
}

void f(Chrono::Date d, int i)
{
    std::string s = format(d);
    // Chrono::format()

    std::string t = format(i);
    // error: no format() in scope
}
```

This lookup rule (called argument-dependent lookup or simply ADL) saves the programmer a lot of typing compared to using explicit qualification, yet it doesn't pollute the namespace the way a using-directive (§14.2.3) can. It is especially useful for operator operands (§18.2.5) and template arguments (§26.3.5), where explicit qualification can be quite cumbersome.

Note that the namespace itself needs to be in scope and the function must be declared before it can be found and used.

Naturally, a function can take arguments from more than one namespace. For example:

```cpp
void f(Chrono::Date d, std::string s)
{
    if (d == s) {
        // ...
    }
    else if (d == "August 4, 1914") {
        // ...
    }
}
```

In such cases, we look for the function in the scope of the call (as ever) and in the namespaces of every argument (including each argument's class and base classes) and do the usual overload resolution (§12.3) of all functions we find. In particular, for the call d==s, we look for operator== in the scope surrounding f(), in the std namespace (where == is defined for string), and in the Chrono namespace. There is a std::operator==(), but it doesn't take a Date argument, so we use Chrono::operator==(), which does. See also §18.2.5.

When a class member invokes a named function, other members of the same class and its base classes are preferred over functions potentially found based on the argument types (operators follow a different rule; §18.2.1, §18.2.5). For example:

```cpp
namespace N {
    struct S { int i; };
    void f(S);
    void g(S);
    void h(int);
}
```

```cpp
struct Base {
    void f(N::S);
};

struct D : Base {
    void mf();
    void g(N::S x)
    {
        f(x); // call Base::f()
        mf(x); // call D::mf()
        h(1); // error: no h(int) available
    }
};
```

In the standard, the rules for argument-dependent lookup are phrased in terms of *associated namespaces* (§iso.3.4.2). Basically:

- If an argument is a class member, the associated namespaces are the class itself (including its base classes) and the class's enclosing namespaces.
- If an argument is a member of a namespace, the associated namespaces are the enclosing namespaces.
- If an argument is a built-in type, there are no associated namespaces.

Argument-dependent lookup can save a lot of tedious and distracting typing, but occasionally it can give surprising results. For example, the search for a declaration of a function f() does not have a preference for functions in a namespace in which f() is called (the way it does for functions in a class in which f() is called):

```cpp
namespace N {
    template<class T>
    void f(T, int); // N::f()
    class X {};
}

namespace N2 {
    N::X x;
    void f(N::X, unsigned);
    void g()
    {
        f(x,1); // calls N::f(X,int)
    }
}
```

It may seem obvious to choose N2::f(), but that is not done. Overload resolution is applied and the best match is found: N::f() is the best match for f(x,1) because 1 is an int rather than an unsigned.

Conversely, examples have been seen where a function in the caller's namespace is chosen but the programmer expected a better function from a known namespace to be used (e.g., a standard-library function from std). This can be most confusing. See also §26.3.6.

## 14.2.5 Namespaces Are Open

A namespace is open; that is, you can add names to it from several separate namespace declarations. For example:
