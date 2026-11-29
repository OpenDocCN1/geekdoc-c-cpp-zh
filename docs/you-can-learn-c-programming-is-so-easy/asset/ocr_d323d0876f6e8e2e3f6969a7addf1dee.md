# The C++
Language
Tutorial

```
class CBase {};
class CDerived: public CBase
{};
CBase b; CBase* pb;
CDerived d; CDerived*
pd;
pb = dynamic_cast<CBase*>
(&d);
pd =
dynamic_cast<CDerived*>
(&b);
// ok: derived-to-base
// wrong; base-to-derived
```

The second conversion in this piece of code would produce a compilation error since base-to-derived conversions
are not allowed with dynamic_cast unless the base class is polymorphic.

When a class is polymorphic, dynamic_cast performs a special checking
during runtime to ensure that the
expression yields a valid complete object of the requested class:

// dynamic_cast

```
#include <iostream>
#include <exception>
using namespace std;
class CBase { virtual void dummy()
{} };
class CDerived: public CBase { int
a; };
int main () {
try {
CBase * pba = new
```