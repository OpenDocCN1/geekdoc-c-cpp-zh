EXPLANATION : This program is very much similar to previous one, only the difference is that in this we have declared one more user defined manipulator for putting three spaces in the beginning the desired string “HELLO”. The below shown figure shows the actual implementation of manipulators.

![](bbox=[0.28, 0.21, 0.78, 0.52])

Figure 11.19. Implementation of more than one user-defined manipulator

```
/* PROG 11.34 CREATING YOUR OWN MANIPULATOR VER 3 */
#include <iostream.h>
#include <conio.h>
/* CREATION OF MANIPULATOR */
ostream & Rup(ostream & mycout)
{
    mycout << "Rs ";
    return mycout;
}
void main( )
{
    int money = 8000;
    clrscr( );
    cout << "<-" ---------------------------------------- "->";
    endl(cout);
    cout << "<AMOUNT IS SHOWN HERE";
    endl(cout);
}
```