```
OUTPUT :
Hello from show of first class
Hello from show of first class
```

EXPLANATION : In the program there are two classes first and second. The first class is the base class and second class is the derived class whose parent is the first class. The signature of function show is same in both the class. In the main we create a pointer ptr of type first. Initially we assign address of object f of class first and call show function. As pointer is of first class and address of object first class is stored in the ptr, function of class first is called. Later in the same pointer ptr we assign the address of object of class second and call function. As class second is the derived class for class first and class first is the base class for class second; in a pointer of base class first type we can assign the address of an object of derived class second. Again the base class show i.e. show of class first is called.

The concept to build here is that in the absence of virtual keyword (discusses later) if we have pointer of base class then regardless of address of object of what type is stored in the pointer, base class version of function is called.

```
/*PROG 10.10 DEMO OF POINTER TO DERIVED CLASS OBJECTS VER 2*/

#include <iostream.h>
#include <conio.h>
class first
{
public :
void show()
{
cout<<"Hello from show of first class"<<endl;
}
};
class second :public first
{
public :
void show()
{
cout<<"Hello from show of second class "<<endl;
}
};
void main()
{
clrscr() ;
first *ptr;
first f;
second s;
```