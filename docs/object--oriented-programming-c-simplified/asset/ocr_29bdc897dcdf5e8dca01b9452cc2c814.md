The number of terms for the series is taken as input. In the function gen_ser we first display the two terms using 'a' and 'b'. In the 'for' loop we calculate c = a + b and put value of 'b' into 'a' and transfer new value computed in 'c' to 'b' for next iteration. We then display 'c'. This continues till t<= term - 2.

```
/*PROG 6.11 USE OF ENUM AS CLASS MEMBER */
#include <iostream.h>
#include <conio.h>
class demo
{
public :
enum
{
RED,
GREEN,
BLUE,
YELLOW,
WHITE
};
};
void main( )
{
clrscr( );
cout<<<demo : RED<<<endl;
cout<<<demo : GREEN<<<endl;
cout<<<demo : BLUE<<<endl;
cout<<<demo : YELLOW<<<endl;
cout<<<demo : WHITE<<<endl;
getch( );
}
OUTPUT :
0
1
2
3
4
```

EXPLANATION : Similar to other data members of basic data type int, float, char etc, we can have enumerators as our class members. The enumeration constant can directly be accessed (if public) in the main using class name with scope resolution operator.