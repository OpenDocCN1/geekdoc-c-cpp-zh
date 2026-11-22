```
/*PROG 4.16 ALLOCATING MEMORY FOR STRING*/
#include<iostream.h>
#include<conio.h>
void main( )
{
int n;
clrscr( );
cout<<<"Enter the length of your name'n";
cin>>n;
char *str=new char[n+1];
cout<<<"Enter you name'n";
cin>>str;
cout<<<"Hello "<<str<<endl;
delete str;
getch( );
}
```

OUTPUT :
Enter the length of your name
8
Enter you name
MADHURI
Hello MADHURI

EXPLANATION : In the program 3.16, we are first taking the length of the name from user in variable unknowing this will allow us to determine how much memory to allocate dynamically. The statement char *str= new char[n+1]; allocates memory dynamically from heap of size n + 1 bytes (1 for null character) and returns address of the first byte of allocated memory which is assigned to char type pointer str. Next string is taken from the user and displaying. In the end memory is freed using delete.

```
/*PROG 4.17 ALLOCATING & DE-ALLOCATING MEMORY DYNAMICALLY FOR ARRAY USING NEW AND DELETE OPERATOR*/
#include<iostream.h>
#include<conio.h>
#include<stdlib.h> //for exit ( )
void main( )
{
int i,n;
clrscr( );
```