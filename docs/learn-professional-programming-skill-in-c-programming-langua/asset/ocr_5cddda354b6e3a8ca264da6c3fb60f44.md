```
cout<<"The value of x = "<<x<<"\n";
cout<<"The value of y = "<<y;
}
};

int main()
{
A Obj1; //Declare an object Obj1 that invokes a constructor A
getch();
return 0;
}
```

In the above program we declared two private integer variables x, and y and one constructor A() and in the main function of the program we declared an object Obj1 of the class A. When we run the above program then the object Obj1 automatically invokes the constructor A() that reads two integer values from the keyboard and stores them in variables x and y and then displays them on the screen.

# Program # 4

```
Write a program that reads two integer values from the keyboard
using a member function of the class and displays these values
on the screen using another member function of the class.
#include <conio.h>
#include <iostream>
using namespace std;
class A
{
private:
int x, y,       //Declared two integer variables x, and y
public:
void input()
{
cout<<"Enter two integer values"<<"\n";
cin>>x>>y;
}
```