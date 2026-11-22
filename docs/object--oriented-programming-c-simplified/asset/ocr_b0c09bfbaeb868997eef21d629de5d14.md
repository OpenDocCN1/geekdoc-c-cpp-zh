```
cout << "-" ............................................" << endl;
cout << "THE DEMO OF width IS GIVEN BELOW" << endl;
cout << "-" ............................................" << endl;
cout.width(8);

cout << a << endl;
cout << b << endl;
cout << c << endl;
cout << d << endl;

cout << "-" ............................................" << endl;
getch( );
}
```

# OUTPUT :

```
THE DEMO OF width IS GIVEN BELOW
----------------------------------------
1234
645
28
8
----------------------------------------
```

EXPLANATION : The aim of above program is to demonstrate the basic functionality of width function. When compiler control read the statement `cout.width (8);` it will create a block of `8 cells` and set the value `1234` as right alignment. Other value will be set as usual.

```
/*PROG 11.11 DEMO OF WIDTH FUNCTION VER 2 */
#include <iostream.h>
#include <conio.h>

void main( )
{
    int a= 12345, b= 1234, c= -123, d= 12, e= 1;
    clrscr( );
    cout << "-" ............................................" << endl;
    cout << "\nTHE PATTERN IS GIVEN AS" << endl;
    cout << "-" ............................................" << endl;
    cout.width(8);
```