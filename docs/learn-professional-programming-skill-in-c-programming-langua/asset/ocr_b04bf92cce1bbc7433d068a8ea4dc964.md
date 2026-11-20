```
char ch;
int count = 1;
r.open("test.txt", ios::app); //open a file in append mode
while(count <= 10)
{
cin.get(ch); //read a character from the keyboard
r<<ch; //write character into the file
count++; //increment the count variable
}
r.close(); //close a file
getch();
return 0;
}
```

# Program # 28

Write a program that reads data from a disk file and use the good() function for checking the end of the file.

# Program

```
#include<iostream>
#include<fstream>
#include<conio.h>
using namespace std;
int main()
{
ifstream r; //create an object of class ifstream
char ch;
r.open("test.txt", ios::in); //open a file in read mode
//Read data untill either eofbit, failbit, or badbit occurs
while(r.good())
{
//Call get function to read data from the file character wise
r.get(ch);
cout<<ch;
}
r.close(); //close a file
getch();
return 0;
}
```