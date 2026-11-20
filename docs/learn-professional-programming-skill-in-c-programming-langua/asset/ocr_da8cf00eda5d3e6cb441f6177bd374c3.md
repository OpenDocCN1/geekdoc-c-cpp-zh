# Program # 16

Write a program that checks whether a given integer number is a perfect square number or not.

# Program

```
```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
long int num, i = 2;
int roots[20], index = 0, check = 0;
cout<<"Enter Number = ";
cin>>num;
while(num > 1)
{
if(num % i == 0)
{
num = num / i;
roots[index] = i;
index++;
i = 2;
} //end of if
else
i++;
} //end of while
for(int j = 0; j < index; j++)
if(roots[j] == roots[j+1])
check++;
if(check == index - 1)
cout<<"The number is a perfect square";
else
cout<<"The number is not a perfect square";
getch();
return 0;
} //end of main()
```
```