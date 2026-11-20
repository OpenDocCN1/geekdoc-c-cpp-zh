Following are the programming examples of the do-while loop in C++ programming language:

# Program # 16

Write a program that prints the first 10 natural numbers on the screen using the do-while loop.

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x;
x = 1;
do
{
cout<<x<<"n";
x = x + 1;
}
while (x <= 10);
getch();
return 0;
}
```

# Program # 17

Write a program that executes body of the do-while loop at least one time if the loop condition is false at the first iteration.

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x;
x = 11;
do
```