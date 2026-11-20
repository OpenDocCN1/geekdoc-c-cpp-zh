# Program # 29

Write a program that prints the following series:
1 -2 3 -4 5 -6 7 -8 9 -10

```
```cpp
#include<iostream.h>
void main()
{
int i, c;
c = 0;
for(i = 1; i <= 10; i++)
{
if(c == 0)
cout<<i<<" ";
else
cout<<i * (-1)<<" ";
if(c == 0)
c = 1;
else
if(c = 1)
c = 0;
}
getch(0);
}
```
```

# Program # 30

Write a program that prints the following series:
1 2 -3 -4 5 6 -7 -8 9 10

```
```cpp
#include<iostream.h>
void main()
{
int i, c;
c = 0;
for(i = 1; i <= 10; i++)
{
if(c == 0)
cout<<i<<" ";
```
```