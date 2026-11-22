been discussed earlier i.e., constructor of base class is called first and destructor of derived class calls first even the destructor in the base class is virtual. See the program given below for better understanding point of view.

```
/*PROG 10.32 DEMO OF VIRTUAL DESTRUCTOR VER 1*/

#include <iostream.h>
#include <conio.h>

class first
{
public :
first()
{
cout <<"First con called" < < endl;
}
virtual ~first()
{
cout <<"First des called" < < endl;
}
};

class second : public first
{
char *ptr;
public :
second()
{
ptr=new char[10];
cout <<"Second con called" < < endl;
}
~second()
{
cout <<"Second des called" < < endl;
delete ptr;
}
};

void main()
{
clrscr();
second s;
getch();
}
```