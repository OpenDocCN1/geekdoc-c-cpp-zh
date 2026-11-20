```
while(Test_Expression)
{
Block of Codes;
}
```

The argument Test_Expression is the condition of while loop. It checks the condition either true or false. If the condition is true, the while loop executes or iterates body of the loop as long as the condition is true. If the condition becomes false, the while loop terminates iteration and transfers control from body of the loop to the next step or next line of the program. In C++ programming language the Test_Expression is always enclosed within small braces ( ). Following is the programming example of while loop used as uncounted loop:

# Program # 14

```
Write a program that reads characters from the keyboard continuously until we entered zero 0.

#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
char ch;
cout<<"Enter any character =";
cin>>ch;
while(ch != 48)
{
cout<<"You entered = ", ch<<'\n';
cout<<"Enter any character=";
cin>>ch;
}
getch();
return 0;
}
```