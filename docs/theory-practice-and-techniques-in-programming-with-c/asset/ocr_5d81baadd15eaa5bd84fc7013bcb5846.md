```
int arr[5][2];
```

# Initialize Two Dimensional Array in C++

Here is the general form to initialize values to two dimensional array in C++.

```
data_type array_name[row_size][column_size] = { {comma_separated_value_list} };
```

Here is an example, declaring and initializing values to two dimensional array named arr of type int, containing 5 row and 2 column i.e., dimension of this array is 5*2

```
int arr[5][2]= { {1, 2}, {3, 4}, {5, 6}, {7, 8}, {9, 10} };
```

# C++ Two Dimensional Array Example

Here are some C++ programs, demonstrating two dimensional array in C++

```
/* C++ Two Dimensional Array */

#include<iostream>
#include<conio.h>

void main()
{

clrscr();
int arr[5][2]= { {1, 2}, {1, 3}, {1, 4}, {1, 5}, {1, 6} };
int i, j;
for(i=0; i<5; i++)
{

for(j=0; j<2; j++)
{
cout<<"arr["<<i<<"]["<<j<<"] = "<<arr[i][j]<<"\n";
}
}
getch();
```