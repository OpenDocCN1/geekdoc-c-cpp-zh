```
if(check == 1)
{
cout<<"The element is not found\n";
cout<<"Press any key to exit";
getch();
exit(0);
}
for(i = 0; i <= size - 1; i++)
cout<<a[i]<<" \n";
getch();
return 0;
}
```

# Program # 24

Write a program that inserts an element in an array at a specified position entered from the keyboard and shift the remaining elements after that specified position to the next position and increase the size of array.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int a[11], i, j, index, element, check = 1, temp, temp1;
for(i = 0; i <= 9; i++)
{
cout<<"Enter value for array ["<<i<<"] = ";
cin>>a[i];
}
cout<<"Enter element to insert = ";
cin>>element;
cout<<"Enter index number = ";
cin>>index;
i = 0;
while(check == 1 && i <= 9)
{
if(i == index)
```