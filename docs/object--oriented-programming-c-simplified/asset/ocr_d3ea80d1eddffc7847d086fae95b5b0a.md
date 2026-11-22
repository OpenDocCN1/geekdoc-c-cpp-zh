```
cout<< "<cref=" << <cref << endl;
getch( );
}
OUTPUT :
Error message
Cannot modify a constant object
```

EXPLANATION : The statement const int &cref= x; creates a constant reference to x. The constant reference cannot be changed by any means. As we write x=20; x changes; no error is generated and value in cref will be 20. But when you try to change value of cref you will get compilation error as you cannot modify constant reference.

```
/*PROG 4.11 TAKING REFERENCE OF A CONSTANT */
#include<iostream.h>
#include<conio.h>
void main( )
{
 const int x =10;
 int & ref =x;
 clrscr( );
 ref =20;
 cout<< "<ref=" << <ref << "<y" << <*x=" << <x << endl;
 getch( );
}
Output :
ref=20 x=10
```

EXPLANATION : In the program we are taking reference of an int constant into ref. Through ref we are trying to change value of x. This won't be allowed in visual studio c++ compiler but will work in Turbo C++.

```
/* PROG 4.12 TAKING REFERENCE OF AN ARRAY*/
#include<iostream.h>
#include<conio.h>
void main( )
{
 int arr[ ]={10,20,30,40,50};
 int (&ptr)[5] =arr;
 int i;
 clrscr( );
 for(i=0; i<5; i++ )
```