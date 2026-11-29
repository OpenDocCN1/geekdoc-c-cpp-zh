if a is an int, ++a means a+=1, which in turn means a=a+1. Such relations do not hold for user-defined operators unless the user defines them to. For example, a compiler will not generate a definition of Z::operator+=( ) from the definitions of Z::operator+( ) and Z::operator=( ).

The operators = (assignment), & (address-of), and , (sequencing; §10.3.2) have predefined meanings when applied to class objects. These predefined meanings can be eliminated (“deleted”; §17.6.4):

```
class X {
public:
ptg10564057
// ...
void operator=(const X&) = delete;
void operator&() = delete;
void operator,(const X&) = delete;
// ...
};
```

```
void f(X a, X b)
{
a = b;
// error : no operator=()
&a; // error : no operator&()
```