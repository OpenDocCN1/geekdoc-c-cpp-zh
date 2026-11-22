```
class sub:public super
{
};
void main( )
{
    clrscr( );
    sub obj;
    obj.show( );
    getch( );
}
```

# OUTPUT :

ERROR :'show' cannot access protected member declared in class 'super'

![](bbox=[0.222, 0.384, 0.782, 0.678])

Figure 9.5. Showing error message

EXPLANATION : In public inheritance protected members of base are inherited in derived class and remains protected. Protection members cannot be used outside the class similar to private members. So, the error.

```
/* PROG 9.10 DEMO OF SINGLE LEVEL PRIVATE INHERITANCE VER 1*/
#include <iostream.h>
#include <conio.h>
class super
{

```