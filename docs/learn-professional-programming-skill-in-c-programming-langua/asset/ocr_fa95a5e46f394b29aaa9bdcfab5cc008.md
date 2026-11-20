# Program # 5

Write a program that converts any decimal number to octal and hexadecimal number.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int number;
cout<<"Enter any decimal number = ";
cin>>number;
cout<<"Octal = "<<oct<<number<<"\n";
cout<<"Hexadecimal = "<<hex<<number;
getch();
return 0;
}
```

# Program # 6

Write a program that displays different values on the left side of the text fields and fill the remaining empty columns of the text fields by “@” symbol.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
cout.fill('@'); //set the fill character @
//Set text on the left side of the text filed
cout.setf(ios::left, ios::adjustfield);
//Set width of the text field 10 for integer value
cout.width(10);
cout<<1234<<"\n";
//Set text on the left side of the text field
cout.setf(ios::left, ios::adjustfield);
```