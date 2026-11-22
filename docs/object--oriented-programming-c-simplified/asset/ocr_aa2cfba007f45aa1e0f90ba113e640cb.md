```
void main( )
{
    int n;
    clrscr ( );
    Fact obj;
    cout << "ENTER THE NUMBER :-";
    cin >> n;
    obj.input(n);
    obj.getfact( );
    getch( );
}
```

OUTPUT :
(FIRST RUN)
ENTER THE NUMBER :-8
Factorial of8 is 40320

(SECOND RUN)
ENTER THE NUMBER :-6
Factorial of6 is 720

EXPLANATION : The factorial of number say 5 is calculated by multiplying 5*4*3*2*1 or by multiplying 1*2*3*4*5 which will be 120. The class Fact uses function getfact to find factorial of a number which is assigned to data member num through input function. The function getfact works as follows:

Initially f is 1. We run the loop from 1 to num, it may be from num to 1 also. In each iteration value of f is multiplied by i and stored back in f which is used in the next iteration. For better understanding lets take num = 4.

| | S1 | i = 1 | f = 1 * 1 | -> 1 |
| | S2 | i = 2 | f = 1 * 2 | -> 2 |
| | S3 | i = 3 | f = 2 * 3 | -> 6 |
| | S4 | i = 4 | f = 6 * 4 | -> 24 |

```
/* PROG 6.6 FINDING THE REVERSE OF A NUMBER */

#include <iostream.h>
#include <conio.h>

class Revnum
{

```