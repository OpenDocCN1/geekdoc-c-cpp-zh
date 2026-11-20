In the above declaration we declared the two syntaxes of the cout Object. The first syntax is a single line syntax that is used to receive data from multiple variables or to display multiple user defined messages on the screen using a single cout Object while the second syntax is used to receive data from multiple variables or to display multiple user defined messages using multiple cout Objects. If we want to display a user-defined message on the screen using the cout Object then we enclosed the message within double quotes and if we want to display data or values of the variables then we do not enclose the variables within double quotes. When we write the name of a variable without using the double quotes then the cout stream Object displays the contents of that variable. Following are the programming examples of the cin and cout stream classes Objects:

# Program # 1

Write a C++ program that reads two integer values from the keyboard and displays them on the screen.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x, y;
cout<<"Enter the values for x and y ="; //Displays a Meaasage
cin>>x>>y, //Reads data from the keyboard for two variables
cout<<"Your values are =";
cout<<x<<y; //Displays the contents of the variables on the screen
getch(); //Reads a character from the keyboard
return 0;
}
```

To use the multiple cin Objects the above program can be written as: