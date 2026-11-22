```
cout<< "<*x=" <<<x <<< "*t=" <<<*y <<< "<y=" <<<y << endl;
}
void swap(int &rx, int &ry)
{
int t;
t=rx;
rx=ry;
ry=t;
}
OUTPUT :
Enter the two numbers
23
45
Before calling swap
x=23 y=45
After calling swap
x=45 y=23
```

EXPLANATION : When function show is called as show (a, b) to the compiler it appears as : int & rx = x and int & ry = y. Now any changes done is rx and ry will reflect back to x and y. In the function we are swapping the value of x and y with the help of third variable t. In the main after the function call swapped values of x and y will be displayed.

```
/*PROG 5.9 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 2*/
#include < iostream.h>
#include < conio.h>
void main( )
{
void swap(int &, int &);
int x,y;
clrscr( );
cout<< "<Enter the two numbers \n";
cin>>x>>y;
cout<< "<Before calling swap\n";
cout<< "<*x=" <<<x <<< "*t=" <<<*y <<< "<y=" <<<y << endl;
```