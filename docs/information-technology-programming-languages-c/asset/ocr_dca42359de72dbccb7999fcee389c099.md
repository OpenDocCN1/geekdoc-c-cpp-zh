```
extern X anotherX; // declares anotherX
using N::d; // declares d
— end example ]
```

3 [Note: In some circumstances, C++ implementations implicitly define the default constructor (15.1), copy constructor (15.8), move constructor (15.8), copy assignment operator (15.8), move assignment operator (15.8), or destructor (15.4) member functions. — end note ] [Example: Given

```
#include <string>

struct C {
  std::string s; // std::string is the standard library class (Clause 24)
};

int main() {
  C a;
  C b = a;
  b = a;
}
```

the implementation will implicitly define functions to make the definition of C equivalent to

```
struct C {
  std::string s;
  std::string s;
  C() : s() { }
  C(const C& x) : s(x.s) { }
  C(C&& x) : s(static_cast<std::string&&>(x.s)) { }
  // : s(std::move(x.s)) { }
  C& operator=(const C& x) { s = x.s; return *this; }
  C& operator=(C&& x) { s = static_cast<std::string&&>(x.s); return *this; }
  // { s = std::move(x.s); return *this; }
  ~C() { }
};
— end example ]
```

4 [Note: A class name can also be implicitly declared by an elaborated-type-specifier (10.1.7.3). — end note]

5 A program is ill-formed if the definition of any object gives the object an incomplete type (6.9).

# 6.2 One-definition rule [basic.def.odr]

+   1 No translation unit shall contain more than one definition of any variable, function, class type, enumeration type, or template.

+   2 An expression is potentially evaluated unless it is an unevaluated operand (Clause 8) or a subexpression thereof. The set of potential results of an expression e is defined as follows:

+   (2.1) — If e is an id-expression (8.1.4), the set contains only e.

+   (2.2) — If e is a subscripting operation (8.2.1) with an array operand, the set contains the potential results of that operand.

+   (2.3) — If e is a class member access expression (8.2.5), the set contains the potential results of the object expression.

+   (2.4) — If e is a pointer-to-member expression (8.5) whose second operand is a constant expression, the set contains the potential results of the object expression.

+   (2.5) — If e has the form (e1), the set contains the potential results of e1.

+   (2.6) — If e is a glvalue conditional expression (8.16), the set is the union of the sets of potential results of the