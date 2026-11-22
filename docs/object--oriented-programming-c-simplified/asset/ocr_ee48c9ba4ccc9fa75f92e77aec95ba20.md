# OUTPUT :

num is 20

EXPLANATION : In the program we have a class demo which has a `private` data member num. In the main when we call the function fun by an object d of class demo, the num is initialized to 20. In order to access this value of num outside the class we have written a public member function getnum() which returns the value of num. As the type of num is int we have kept the written type of function getnum as int. In the main when this function is called as d.getnum(), num is returned from the function getnum. Thus, we have accessed private data member outside the class.

```
/* PROG 6.15 ACCESSING PRIVATE DATA OUTSIDE THE CLASS VER 2*/

#include <iostream.h>
#include <conio.h>
#include <string.h>

class Person
{
 char name[15];
 char sex;
 float sal;

public :

void input(char n[], char s, float f)
{
 strcpy(name, n);
 sex = s;
 sal = f;
}

char * getname( )
{
 return name;
}

char getsex( )
{
 return sex;
}
}
```