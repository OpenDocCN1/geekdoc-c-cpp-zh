d2=d1. We can also use copy constructor for the same and in this section we are also overloading = operator. Than what is the difference between all three ? Understanding this concept is an important one that's why we have devoted a separate part of this chapter. Consider the program given below :

```
/*PROG 8.8 OVERLOADING = OPERATOR*/
#include <iostream.h>
#include <conio.h>
class demo
{
int num;
public :
demo(int n)
{
num =n;
}
demo() {}
void operator -(demo temp)
{
num=temp.num;
cout << "hello from -" < <endl;
}
void show ( )
{
cout << "num=" << num << endl;
}
};
void main ()
{
clrscr ();
demo d1(20);
demo d2 =d1;
d1.show ();
d2.show ();
getch ();
}
OUTPUT :
num = -20
num = -20
```