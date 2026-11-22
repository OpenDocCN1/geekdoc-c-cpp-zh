EXPLANATION : The declaration void copy(demo); tells the compiler that copy is a function which takes an object of class demo type and returns nothing. The function is defined outside the class but you can define inside the class too. In the main d calls the function copy and pass the object d2 as argument. This object d2 is passed through call by mechanism and is copied to formal argument d inside the function copy. Copying an object to another object involves copying all data members. Here d.num inside function copy represents num of object d1 in the main and num alone is num for object who called the function here it is d2. So num of d1 is assigned to num of d2. In the end both num are displayed by a call to show.

```
/* PROG 6.30 DEMO PASSING OBJECT AS ARGUMENT VER 2 */
#include <iostream.h>
#include <conio.h>
#include <string.h>

class employee
{
float sal;
char name[10];

public :

void input(float s, char n[ ])
{
sal=s;
strcpy(name,n);
}

void comp_sal(employee temp);
};

void employee : comp_sal(employee temp) // object as argument
{
if(temp.sal>sal)
cout<<temp.name<<"'s salary is higher "
<<" than "<<name<<"'s salary"<<endl;
else
cout<<name<<"'s salary is higher "
<<" than "<<temp.name<<"'s salary\n";
}

void main( )
{
```