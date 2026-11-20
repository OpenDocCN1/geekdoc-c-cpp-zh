then it generates an error and the program execution becomes fail. For example, consider the following C++ programming example:

```
#include<iostream>
using namespace std;
int message()
{
cout<<"Welcome to C++ Programming";
return 0;
}
```

According to C++ programming language the above programming example has no syntactical errors but when we run the above program then it generates a run time error that “undefined function “main” in module” or “unresolved external symbol _main referenced in function” and the program execution becomes fail.

# Division by Zero

When in a mathematical application program or any other program that performs some arithmetic calculations and during the calculation when a division by zero is occurred in a program then it generates the division by zero error. When the division by zero occurs in a program then the program execution is terminated abnormally. The following program generates the division by zero error:

# Program # 1

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x, y, Result;
x = 3;
y = 0;
Result = x / y;
cout<<"The value of the division is = "<<Result;
getch();
return 0;
}
```