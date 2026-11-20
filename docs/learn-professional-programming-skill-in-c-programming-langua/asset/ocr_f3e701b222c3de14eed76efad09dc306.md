# Program # 32

Write a program that determines the series of squares of any number e.g.
The series of squares of 2 is 4, 8, 16, 32, 64, ______
The series of squares of 3 is 9, 27, 81, ______

```
#include<iostream.h>
void main()
{
int n, i, L, fl, power;
cout<<"Enter any number =";
cin>>n;
cout<<"Enter limit =";
cin>>L;
fl = 1;
for(i = 1; i <= L; i++)
{
power = fl * n;
cout<<power<<" ";
fl = power;
}
getch();
}
```

# Program # 33

Write a program that prints the series of Natural Numbers and
their Factorials from 1 to 10. For example, 1 1 2 2 3 6 4 24
5 120______

```
#include<iostream.h>
void main()
{
int i, s = 0, f1 = 1, f2 = 1, j;
long int f = 1;
for(i = 2; i <= 21; i++)
{
if(s == 0)
cout<<i - f1<<" ";
```