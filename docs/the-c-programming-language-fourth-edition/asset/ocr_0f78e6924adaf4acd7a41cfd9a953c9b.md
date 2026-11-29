Operators, such as +, ! , and [], can be defined for a class.

+   •

A class is a namespace containing its members.

+   •

The public members provide the class's interface and the private members provide implementation details.

+   •

A struct is a class where members are by default public.

For example:

```
class X {
private: // the representation (implementation) is private
int m;
public: // the user interface is public
X(int i=0) :m(i) { }
// a constr uctor (initialize the data member m)
int mf(int i)
// a member function
{
int old = m;
m = i;
// set a new value
```