Conversion function in source class: The conversion function in the source class B should overload the typecasting operator A and the statements within the function should obtain the members of A type by means of the members of B. An object of A type constructed within the function should then be returned. The function appears as follows:

```
operator A()
{
 Statements to obtain the members of A type by means of the members of B
 return A(members of A delimited by commas);
}
```

We will now write some programs, which involve conversion from one derived type to another derived type.

# Program 15.15 To Convert from One Derived Type to Another Derived Type

```
#include <iostream.h>

class item1
{
private:
 int itemcode;
 int noi;
 float unitprice;
public:
 item1(int i, int n, int u)
 {
 itemcode = i;
 noi = n;
 unitprice = u;
 }

 int get_itemcode()
 {
 return itemcode;
 }

 int get_noi()
 {
 return noi;
 }

 float get_unitprice()
 {
 return unitprice;
 }

 void display()
```