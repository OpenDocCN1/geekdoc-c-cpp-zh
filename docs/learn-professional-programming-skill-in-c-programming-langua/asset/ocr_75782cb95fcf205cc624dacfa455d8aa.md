the remaining conditions. If condition-2 is false then compiler checks the third condition. And so on. The if-else statement is more better than the if statement because in case of if statement, if we have two or more nested if statements without else statements then the compiler first checks all the conditions then executes body of the true condition while in case of if-else statements, if we have two or more nested if-else statements then compiler checks the first condition. If the first condition is true then compiler executes body of the first condition and ignores the remaining conditions. If the second condition is true then compiler executes body of the second condition and ignores the remaining conditions and so on. Therefore, the if-else statement saves the compiler time of processing. Following are the programming examples of the decision statements:

# Program # 1

Write a program that checks whether a given integer number is positive or negative.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int n;
cout<<"Enter any number =";
cin>>n;
if(n > 0)
cout<<"The number is positive";
if(n < 0)
cout<<"The number is negative";
getch();
return 0;
}
```

The above program can also be written as follows: