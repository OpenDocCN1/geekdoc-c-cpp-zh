A friend must be previously declared in an enclosing scope or defined in the non-class scope immediately enclosing the class that is declaring it to be a friend. Scopes outside the innermost enclosing namespace scope are not considered for a name first declared as a friend (iso.7.3.1.2). Consider a technical example:

```
class C1 { };
// will become friend of N::C
void f1();
// will become friend of N::C
namespace N {
class C2 { };
// will become friend of C
void f2() {}
// will become friend of C
class C {
int x;
public:
friend class C1;
// OK (previously defined)
friend void f1();
friend class C3;
// OK (defined in enclosing namespace)
```