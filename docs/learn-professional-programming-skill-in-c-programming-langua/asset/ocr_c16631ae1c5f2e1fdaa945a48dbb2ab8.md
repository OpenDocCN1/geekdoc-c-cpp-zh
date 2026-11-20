# Program # 18

Write a program that demonstrates the using of static_cast operator.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x = 90;
float f = static_cast <float> (x);
char ch = static_cast <char> (x);
cout<<"The value of f = "<<f<<"\n";
cout<<"The value of ch = "<<ch;
getch();
return 0;
}
```

Following would be the output of this program:
The value of f = 90
The value of ch = Z

In the above program we declared a variable x and it is initialized with a value 90. The value of variable x is assigned to a float variable f and also assigned to a character variable ch using the static_cast operator. The above conversion also can be done using the automatic typecasting. The following program performs the above conversion using the automatic typecasting process: