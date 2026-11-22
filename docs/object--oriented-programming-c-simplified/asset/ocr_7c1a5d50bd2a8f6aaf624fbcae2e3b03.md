EXPLANATION : As explained earlier this pointer stores the address of current object in context. In the main when object t1 is created by a call to constructor, this pointer is storing the address of object t1. Inside the constructor you can note that names of formal parameters and data members are same, then how could we assign say value of formal parameter icode to data member’s icode ? We can’t write icode =icode. Here the use of this pointer come into picture. We know that this pointer is in the function representing object t1 so writing this -> icode represent data members of class for object t1 and icode refers to formal parameter. As this is a pointer we will have to use pointer to member operator -> with data members or we can use dot operator with (*this) . Note writing this is totally optional in the above program but just to give you feel how this pointer can be used we have written this program.

```
/*PROG 10.7 DEMO Of this POINTER VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
demo()
{
cout<<"Default constructor is called"<<endl;
cout<<"Address of current object="<<this<<endl;
}
};
void main()
{
clrscr();
demo d1;
cout<<"Address of object d1 in main="<<&d1<<endl;
demo d2;
cout<<"Address of object d2 in main="<<&d2<<endl;
getch();
}
```

OUTPUT :
Default constructor is called
Address of current object =0x8fd5ff4
Address of object d1 in main=0x8fd5ff4
Default constructor is called
Address of current object =0x8fd5ff2
Address of object d2 in main=0x8fd5ff2