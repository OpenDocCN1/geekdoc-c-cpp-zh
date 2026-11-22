```
ENTER ar[1][0]ELEMENT := 17
ENTER ar[1][1]ELEMENT := 19
ENTER ar[1][2]ELEMENT := 10
ENTER ar[1][3]ELEMENT := 26
ARRAY ELEMENTS ARE
ROW 1-> 12 45 89 11
ROW 2-> 17 19 10 26
SORTED ARRAY ELEMENTS ARE
ARRAY ELEMENTS ARE
ROW 1-> 11 12 45 89
ROW 2-> 10 17 19 26
```

EXPLANATION : The logic of sorting a 1-D array was presented earlier. Now assuming each row of a 2-D array as a 1-D array sorting has been done. The second and third loop together performs the sorting and the outer loop does this for all the rows.

```
/* PROG 6.22 SUM OF DIAGONAL ELEMENTS OF A SQUARE MATRIX */
#include <iostream.h>
#include <conio.h>
#define R 3
#define C 3
class sqr_mat
{
int arr[R][C];
public :
void input ( );
int diag_sum( );
void display( );
};
void sqr_mat : input( )
```