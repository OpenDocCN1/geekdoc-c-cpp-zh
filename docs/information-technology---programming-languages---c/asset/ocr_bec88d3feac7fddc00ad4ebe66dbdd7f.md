```
typedef int c;
enum { i = 1 };
class X {
    char v[1]; // error: i refers to :i
    // but when reevaluated is X::i
    int f() { return sizeof(c); } // OK: X::c
    char c;
    enum { i = 2 };
};
typedef char* T;
struct Y {
    T a; // error: T refers to :T
    // but when reevaluated is Y::T
    typedef long T;
    T b;
};
typedef int I;
class D {
    typedef I I; // error, even though no reordering involved
};

```

— end example]

+   2 The name of a class member shall only be used as follows:
+   — in the scope of its class (as described above) or a class derived (Clause 10) from its class,
+   — after the . operator applied to an expression of the type of its class (5.2.5) or a class derived from its class,
+   — after the -> operator applied to a pointer to an object of its class (5.2.5) or a class derived from its class,
+   — after the :: scope resolution operator (5.1) applied to the name of its class or a class derived from its class.

# 3.3.8 Enumeration scope [basic.scope.enum]

1 The name of a scoped enumerator (7.2) has enumeration scope. Its potential scope begins at its point of declaration and terminates at the end of the enum-specifier.

# 3.3.9 Template parameter scope [basic.scope.temp]

1 The declarative region of the name of a template parameter of a template template-parameter is the smallest template-parameter-list in which the name was introduced.

2 The declarative region of the name of a template parameter of a template is the smallest template-declaration in which the name was introduced. Only template parameter names belong to this declarative region; any other kind of name introduced by the declaration of a template-declaration is instead introduced into the same declarative region where it would be introduced as a result of a non-template declaration of the same name. [Example:

```
namespace N {
template<class T> struct A { }; // #1

```

§ 3.3.9