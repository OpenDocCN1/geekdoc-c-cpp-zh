```
#include<iostream>
#include<conio.h>
using namespace std;
void per_ave(int, int, int, float *, float *);
int main()
{
int java, vb, cpp;
float ave, per;
cout<<"Enter marks of java = ";
cin>>java;
cout<<"Enter marks of vb = ";
cin>>vb;
cout<<"Enter marks of cpp = ";
cin>>cpp;
per_ave(java, vb, cpp, &ave, &per);
cout<<"Average of student marks = "<<ave<<"\n";
cout<<"Percentage of student marks = "<<per;
getch();
return 0;
}
void per_ave(int java, int vb, int cpp, float *ave, float *per)
{
*ave = (float) (java + vb + cpp)/3; //to find the average
*per = ( (float) (java + vb + cpp)/300) * 100; //to find percentage
}
```

# Returning Pointers from Functions

A function that return a pointer variable is called pointer function. A normal function or a non-pointer function cannot return any value. A pointer function is a function that returns the memory address of a variable. The return type of a pointer function is always a pointer variable. To declare a pointer function, the name of the function must start with an asterisk or an asterisk is used with the function name as a prefix. The following program demonstrates it in details: