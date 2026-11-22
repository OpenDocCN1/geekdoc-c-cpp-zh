```
demo (int)
{
constructor body;
}
```

In the main we can write demo d=10. When compiler we this statement it come to know that both types demo and int are not compatible so it look for a conversion routine which can convert an int into demo class type. When it finds there is a constructor which takes int as argument, it calls that constructor, pass the int value 10 and construct the object and assign to d.

Now, I illustrate it more details by some example :

```
/*PROG 8.27 DEMO OF TYPE CONVERSION INT TO CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class demo
{
int data;
public :
demo(int x)
{
data=x;
show();
}
void show( )
{
cout<<"data="<<data<<endl;
}
};
void main( )
{
int num;
clrscr( );
cout<<"Enter the num"<<endl;
cin>>num;
demo d=num;
getch( );
}
OUTPUT :
Enter the num
```