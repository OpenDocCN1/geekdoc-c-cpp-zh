```
MOBILE 3 DETAILS
Company :- Sony Ericsson
Set Id :- z550i
Price :- 9000
```

EXPLANATION : The class mobile contains 3 data members for mobile viz cname, setid and price. The object m1 is dynamically initialized by taking values in 3 local variables and passing to 3 argument constructor of mobile class. The default argument value is overridden. The object m3 gets copy of object m1 by calling copy constructor when statement mobile m3 = m1 executes. Note for mobile object m2 only the price and setid is taken from the user and default value of cname i.e., “Nokia” is assumed.

# 7.6 DYNAMIC CONSTRUCTOR

When in a constructor we create memory dynamically using dynamic memory allocator operator new, then constructor is known as dynamic constructor.
See the given program for better understanding stand point.

```
/* PROG 7.18 DYNAMIC CONSTRUCTOR, CONSTRUCTING 1-D ARRAY DYNAMICALLY */
#include <iostream.h>
#include <conio.h>
class Dyn_arr
{
    int *ptr;
    int size;
public :
    Dyn_arr(int s)
    {
        ptr = new int [size = s];
    }
    void input( );
    void sort( );
    void show( );
};
void Dyn_arr :: input( )
{

```