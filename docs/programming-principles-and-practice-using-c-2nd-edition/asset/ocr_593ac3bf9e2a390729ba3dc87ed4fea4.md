# A.15 Namespaces

A namespace groups related declarations together and is used to prevent name clashes:

```
int a;

namespace Foo {
    int a;
    void f(int i)
    {
        a+= i; // that's Foo's a (Foo::a)
    }
}

void f(int);

int main()
{
    a = 7; // that's the global a (::a)
    f(2); // that's the global f (::f)
    Foo::f(3); // that's Foo's f
    ::f(4); // that's the global f (::f)
}
```

Names can be explicitly qualified by their namespace name (e.g., Foo::f(3)) or by :: (e.g., ::f(2)), indicating the global scope.

All names from a namespace (here, the standard library namespace, std) can be made accessible by a single namespace directive:

```
using namespace std;
```

Be restrained in the use of using directives. The notational convenience offered by a using directive is achieved at the cost of potential name clashes. In particular, avoid using directives in header files. A single name from a namespace can be made available by a namespace declaration:

```
using Foo::g;
g(2); // that's Foo's g (Foo::g)
```

For more information about namespaces, see §8.7.