```
```cpp
int num[3][2][2];
num[0][0][0] = 1;
num[0][0][1] = 2;
num[0][1][0] = 3;
num[0][1][1] = 4;
num[1][0][0] = 5;
num[1][0][1] = 6;
num[1][1][0] = 7;
num[1][1][1] = 8;
num[2][0][0] = 9;
num[2][0][1] = 10;
num[2][1][0] = 11;
num[2][1][1] = 12;
```
```

The following programming example demonstrates the declaration and initialization of three-dimensional array:

Write a program that reads 18 integer values from the user and stores in a three-dimensional array and displays them on the screen in the form of two 3x3 matrices.

```
```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int num[2][3][3], row, col, n;
for(n = 0; n <= 1; n++)
for(row = 0; row <= 2; row++)
for(col = 0; col <= 2; col++)
{
cout<<"Enter value for ["<<n<<"]["<<row<<"]["<<col<<"] = ",
cin>>num[n][row][col];
}
```
```