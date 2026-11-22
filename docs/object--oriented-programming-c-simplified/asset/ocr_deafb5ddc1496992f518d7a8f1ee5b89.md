EXPLANATION : The program demonstrate third way of doing converting an object of one class to another class type. In the destination class second operator = function is written which accepts one argument to type first. When the statement s = f executes it is internally interpreted as s.operator = (f) . Rest is self-explanatory.

```
/* PROG 8.38 TYPE CONVERSION CONVERTING HOUR TO MINUTES AND SECOND */
#include <iostream.h>
#include <conio.h>
class Hour
{
unsigned int hr;
public :
Hour(unsigned int x)
{
hr=x;
}
int gethr( )
{
return hr;
}
void showh( )
{
cout<< "Hour=" << hr<< endl;
}
};
class secmin
{
unsigned int sec, min;
public :
secmin( )
secmin(Hour obj)
{
min=obj.gethr( )*60;
sec=min*60;
}
void showm( )
```