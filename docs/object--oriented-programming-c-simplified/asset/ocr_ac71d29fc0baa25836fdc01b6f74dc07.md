```
clrscr ();
first *ptr;
first f;
second s;
ptr = &f;
ptr ->show ();
ptr = &s;
ptr ->show ();
getch ();
}
```

OUTPUT :
Hello from show of first class
Hello from show of second class

EXPLANATION : In the class first function show is virtual . When virtual keyword precedes the function definition and the same function is overridden in the derived class let us see what happens when we call them as we did in the earlier program. Initially ptr contains the address of object f which is of type class first . When ptr-> show() executes run time system does not check the type of pointer instead it checks what type of object's address the pointer contains. Here pointer ptr is storing the address of object f which is of first class so function call ptr->show() calls the show function of first class . In the second case we have ptr storing the address of object of class second . Again the C++ run time system checks the contents of ptr and at this time ptr contains the address of object of class second the function call ptr->show() calls the show function of class second .

The concept to build here is that when virtual keyword is present, function is called by checking the contents of pointer of the base class and not by checking the type of pointer.

```
/*PROG 10.12 DEMO OF VIRTUAL FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout <<"Hello from show of first class"< <endl;
}
void display( )
{
cout <<"Hello from display of first class"< <endl;
```