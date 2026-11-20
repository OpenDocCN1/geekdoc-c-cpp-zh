The last time when fun() calls then it prints 2 on the screen and the static variable c then increments to 3.

# Function Overloading

When we use two or more functions of the same name and different arguments or parameters list in a program is called function overloading. We can use the same name functions in a program but they must take different types or different numbers of arguments or parameters list. In function overloading no two functions can have the same identical arguments or parameters list. If two or more functions have the same numbers of arguments then all the arguments must be of different data types. The following program demonstrates function overloading:

# Program # 20

```
#include<iostream>
#include<conio.h>
using namespace std;
void abc(void);
void abc(int, char);
int abc(int);
int main()
{
int n = 10;
char ch = '*';
abc();
abc(n, ch);
abc(n);
getch();
return 0;
}
void abc(void)
{
for(int i = 1; i <= 10; i++)
cout<<"*";
cout<<"\n";
}
```