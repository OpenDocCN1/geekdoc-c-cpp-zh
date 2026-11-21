```
using A::X;
using A::Y; // only function A::Y(), not class A::Y
using A::f; // only A::f(double), not A::f(int)

namespace A
{
    class Y {};
    int f( int );
}

int main()
{
    X x; // OK, X is a synonym for A::X

    Y y; // error, A::Y not visible because the
         // using-declaration preceded the
         // actual declaration that's wanted

    f( 1 ); // oops: this uses a silent implicit
            // conversion and calls A::f(double),
            // NOT A::f(int), because only the
            // first A::f() declaration had been
            // seen at the point of the using-
            // declaration for the name A::f
}
```

This feature makes using-declarations order-dependent, particularly when using names from a namespace split across a group of header files. The order of header inclusion, specifically which headers are included before and after the using-declaration, affects which names the using-declaration brings into scope. Of course, namespace std just happens to fit the description “a namespace split across a group of header files.” More on this in the next Item.

# Using-Directives

A using-directive allows all names in another namespace to be used in the scope of the using-directive. Unlike a using-declaration, a using-directive brings in names declared both before _and_ after the using-directive. Of course, the name’s declaration still has to be seen before the name can be used. For example:

```
// Example 39-1(c)
//
namespace A
{
    class X {};
    int f( double );
}
```