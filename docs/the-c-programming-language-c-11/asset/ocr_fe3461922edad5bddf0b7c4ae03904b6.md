```
```cpp
void X::g()
{
 f(); // error: no f() in X
 Y::f(); // OK
}
```
```

```
```cpp
void h()
{
 f(); // error: no global f()
 Y::f(); // error: no global Y
 X::f(); // error: no f() in X
 X::Y::f(); // OK
}
```
```

For examples of nested namespaces in the standard library, see chrono (§35.2) and rel_ops (§35.5.3).

# 14.4.8 Unnamed Namespaces

It is sometimes useful to wrap a set of declarations in a namespace simply to protect against the possibility of name clashes. That is, the aim is to preserve locality of code rather than to present an interface to users. For example:

```
```cpp
#include "header.h"
namespace Mine {
 int a;
 void f() { /* ... */ }
 int g() { /* ... */ }
}
```
```

Since we don't want the name Mine to be known outside a local context, it simply becomes a bother to invent a redundant global name that might accidentally clash with someone else's names. In that case, we can simply leave the namespace without a name:

```
```cpp
#include "header.h"
namespace {
 int a;
 void f() { /* ... */ }
 int g() { /* ... */ }
}
```
```

Clearly, there has to be some way of accessing members of an unnamed namespace from outside the unnamed namespace. Consequently, an unnamed namespace has an implied using-directive. The previous declaration is equivalent to

```
```cpp
namespace $$$ {
 int a;
 void f() { /* ... */ }
 int g() { /* ... */ }
}
using namespace $$$;
```
```