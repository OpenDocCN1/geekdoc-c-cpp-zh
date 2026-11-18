```
```cpp
int i;
using namespace M;
}
void f() {
    using namespace N;
    i = 7; // error: both M::i and N::i are visible
}
```
```

For another example,

```
```cpp
namespace A {
    int i;
}
namespace B {
    int i;
    int j;
    namespace C {
        namespace D {
            using namespace A;
            int j;
            int k;
            int a = 1; // B::i hides A::i
        }
        using namespace D;
        int k = 89; // no problem yet
        int l = k; // ambiguous: C::k or D::k
        int m = i; // B::i hides A::i
        int n = j; // D::j hides B::j
    }
}
```
```

— end example]

+   5 If a namespace is extended by an extension-namespace-definition after a using-directive for that namespace is given, the additional members of the extended namespace and the members of namespaces nominated by using-directives in the extension-namespace-definition can be used after the extension-namespace-definition.

+   6 If name lookup finds a declaration for a name in two different namespaces, and the declarations do not declare the same entity and do not declare functions, the use of the name is ill-formed. [Note: In particular, the name of a variable, function or enumerator does not hide the name of a class or enumeration declared in a different namespace. For example,

```
```cpp
namespace A {
    class X { };
    extern "C" int g(O);
    extern "C++" int h(O);
}
namespace B {
    void X(int);
    extern "C" int g(O);
    extern "C++" int h(int);
}
using namespace A;
using namespace B;
```
```

# § 7.3.4