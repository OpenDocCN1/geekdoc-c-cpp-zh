```
OUTPUT :
ENTER THE NUMBER
5678
reverse of 5678 is 8765
```

EXPLANATION : The class Reverse computes reverse of the number. Input is passed through input function. The function getrev calculates the reverse of the number and returns it. The save variable is used as at the end of while loop save becomes zero and num remains safe. The logic is explained below in the step by step manner.

| Step | Logic |
| :--- | :--- |
| S1 | save = 3456 r = 3456 % 10 = 6 rev = 0*10 + 6 = 6 save = 3456/10 =345 |
| S2 | save = 345 r = 345 % 10 = 5 rev = 6*10 + 5 = 65 save = 345/10 = 34 |
| S3 | save = 34 r = 34 % 10 = 4 rev = 65*10 + 4 = 654 save = 34 / 10 = 3 |
| S4 | save = 3 r = 3 % 10 = 3 rev = 654*10 + 3 = 6543 save = 3/10 = 0 |

As save is 0 so conditions inside the while loop is false and control comes out of the loop. The reverse number in variable rev which is returned to the main and is printed.

```
/* PROG 6.7 CHECKING NUMBER IS PALINDROME */
#include <iostream.h>
#include <conio.h>
class Palin
{
int num;
public :
void input(int x)
{
num = x;
}
int getnum( )
{
return num;
}
int checkpalin( );
};
int Palin :checkpalin( )
{
int save = num, r, rev = 0;
whilesave!=0)
```