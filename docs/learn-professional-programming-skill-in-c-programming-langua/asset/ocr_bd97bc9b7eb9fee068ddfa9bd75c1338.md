```
int *a;           //Pointer variable
int **b;          //Pointer-to-Pointer variable
int ***c;         //Pointer-to-Pointer-to-Pointer variable
int ****d;        //Pointer-to-Pointer-to-Pointer-to-Pointer variable
int *****e;       //Pointer-to-Pointer-to-Pointer-to-Pointer-to-
                  //Pointer variable
```

In the above declaration we declared five integer pointer variables. The first pointer variable is a simple pointer variable that stores the memory address of a non-pointer integer variable while the remaining four pointer variables store the memory addresses of other pointers variables. We can declare pointer-to-pointer variables for each data type. The following program explains pointer-to-pointer variables in details:

# Program # 3

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
    int x = 2;
    int *y;       //declare pointer variable
    int **z;      //declare pointer-to-pointer variable
    y = &x;       //store the address of x into y
    z = &y;       //store the address of y into z
    cout<<"The value of x = "<<x<<"\n";
    cout<<"The value of x = "<<*y<<"\n";
    cout<<"The value of x = "<<**z<<"\n";
    cout<<"The value of x = "<<***(&z)<<"\n";
    cout<<"The address of x = "<<&x<<"\n";
    cout<<"The address of x = "<<y<<"\n";
    cout<<"The address of x = "<<*(&y)<<"\n";
    cout<<"The address of x = "<<**z<<"\n";
    cout<<"The address of x = "<<*z<<"\n";
    cout<<"The value of y = "<<y<<"\n";
}
```