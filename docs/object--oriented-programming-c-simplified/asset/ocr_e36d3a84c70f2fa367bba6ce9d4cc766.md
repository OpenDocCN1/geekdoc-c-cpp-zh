```
return_type func_name () const
{
Body of the function;
}
```

If declared in class defined outside the class, it will look like as :

```
return_type func_name () const; //declaration
return_type class_name () : func_name () const
{
function definition;
}
```

We present below few examples to make your concepts better.

```
/*PROG 6.53 DEMO OF CONSTANT MEMBER FUNCTION VER 1*/
#include <iostream.h>
class demo
{
int num;
public :
void input (int x)
{
num=x;
}
void change ()const
{
num=num*10;
}
};
void main ()
{
demo d;
d.input(20);
d.change();
}
OUTPUT :
Error : cannot modify a const object
```