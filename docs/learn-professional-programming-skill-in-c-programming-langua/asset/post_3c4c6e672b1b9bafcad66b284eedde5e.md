

```cpp
{
cout<<matrix[i][j]<<"\t";
}
cout<<"\n";
}
getch();
return 0;
}
```

## Three Dimensional Arrays

The number of dimensions of an array depends upon the number of brackets [] expression. For example if an array is declared with a single pair of brackets [] then it is called a single dimensional array, if an array is declared with the two pairs of brackets [][] then it is called a two dimensional array, and if an array is declared with a three pairs of brackets then the array is called a three dimensional array and so on. A three-dimensional array is actually the extension of two-dimensional arrays and a single three-dimensional array contains one or more two-dimensional arrays. A three-dimensional array stores the elements of one or more two-dimensional arrays under a single name. The following syntax is used to declare a three dimensional array:

```
Datatype_name Array_name [Elements][Row][Column]
```

In the above syntax declaration the value of the Elements indicates the number of two-dimensional arrays present in a three-dimensional array. For example, if the value of the Elements is 1 then it means that the current three-dimensional array contains only one two-dimensional array, if the value of the Elements is 2 then it means that the current three-dimensional array has two two-dimensional arrays, and if the value of the Elements is 3 then it means that the current three-dimensional array has three two-dimensional arrays and so on. The Row value indicates the number of rows, and the Column value indicates the number of columns of two-dimensional arrays inside in a three-dimensional array. For example to declare an integer three dimensional array the following declaration is used:

```
int num[3][2][2];
```

The above declaration of a three-dimensional array declares an integer three-dimensional array that contains three two-dimensional arrays in which each two-dimensional array contains two rows and two columns so the above three-dimensional array will have total 3 * 2 * 2 = 12 elements. In simple words we can say that the above declaration of three-dimensional array declares three 2x2 arrays or matrices. Now consider the following declaration of a three-dimensional array:

```
int num[5][3][3];
```

The above declaration of a three-dimensional array declares a three-dimensional array that contains five 3x3 arrays or matrices. So the above array will have total 5 * 3 * 3 = 45 elements.

## Initialization of Three Dimensional Arrays

A Three-dimensional array can be initialized by using the following different syntaxes:

| Syntax # 1 |
| :--- |
| int num[3][2][2] = {4, 1, 2, 3, 7, 8, 9, 5, 4, 6, 1, 0}; |
| Syntax # 2 |
| int num[3][2][2] = {{4, 1, 2, 3}, {7, 8, 9, 5}, {4, 6, 1, 0}}; |
| Syntax # 3 |
| int num[3][2][2] = {{1,2},{3,4}}, {{5,6}, {7,8}}, {{9,10},{11,12}} }; |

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

The following programming example demonstrates the declaration and initialization of three-dimensional array:

Write a program that reads 18 integer values from the user and stores in a three-dimensional array and displays them on the screen in the form of two 3x3 matrices.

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
}
for(n = 0; n <= 1; n++)         //to count the number of matrix
{
    for(row = 0; row <= 2; row++)   //for row
    {
    for(col = 0; col <= 2; col++)   //for column
    {
    cout<<num[n][row][col]<<" ";
    }
    cout<<"\n";
    }
    cout<<"\n";
    }
    getch();
    return 0;
}
```

## Passing Array elements to a Function

A function is a small program or a small block of codes that is executed to perform a specific task. A function takes arguments or parameters from calling point of the program and sends to the function body. The arguments or parameters of a function are variables that contain data. A function also takes the elements of an array as arguments or parameters and sends to the function body. A function takes the elements of an array as arguments or parameters by the following two ways:

- Passing Array elements by Value
- Passing Array elements by Address (reference)

### Passing Array elements by Value

When we give or assign the actual values of an array to the arguments or parameters of a function is called passing array elements to a function by value. To pass the array elements to a function by value, only the name and size of an array is assigned to the function arguments or parameters. When we pass the elements of a single dimensional array to a function then in this case a function contains at least two arguments or parameters, one argument is an array type variable that holds the name of an array we want to pass its elements and the second argument of a function is an ordinary variable that holds the size of an array while in case of a two-dimensional array a function contains at least three arguments, one argument is an array type variable that holds the name of a two-dimensional array and the remaining two arguments are ordinary variables that hold the number of rows and the number of columns of an array we want to pass its elements to a function. The following programs demonstrate it in details:

### Program # 10

Write a program that passes the elements of a one-dimensional array to a function by value.

#### Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
void display(int [], int); //function prototype
int main()
{
int a[10], i;
for(i = 0; i <= 9; i++) //to read an array
cin>>a[i];
display(a,10); //to pass the array name and its size
getch();
return 0;
}
void display(int x[], int n)
{
int i;
for(i = 0; i <= n-1; i++)
cout<<x[i]<<"\t";
}
```

### Program # 11

Write a program that passes the elements of a two-dimensional array to a function by value.

#### Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
void display(int [][3], int, int); //function prototype
int main()
{
int a[3][3], i, j;
for(i = 0; i <= 2; i++) //to read an array
for(j = 0; j <= 2; j++)
cin>>a[i][j];
display(a, 2, 2); //to pass 3x3 matrix to a function
getch();
return 0;
}
void display(int x[][3], int row, int col)
{
int i, j;
for(i = 0; i <= row; i++)
{
for(j = 0; j <= col; j++)
{
cout<<x[i][j]<<"\t";
}
cout<<"\n";
}
}
```

### Passing Array elements by Address (reference)

When we assign or give the memory addresses of the elements of an array to the arguments or parameters of a function is called passing array elements to a function by address or reference. To pass the array elements to a function by address, we give the memory address of the first element of an array and size of an array to the arguments or parameters of the function. The first element of an array is called the base address of an array. In case of a single-dimensional array a function contains at least two arguments or parameters, one argument is a pointer variable that holds the base address of an array and the second argument is an ordinary variable that holds the size of an array we want to pass its elements to a function while in case of a two-dimensional array a function contains at least three arguments, one argument is a pointer variable that holds the base address (the address of the first element of an array) and the remaining two arguments are ordinary variables that hold the number of rows and the number of columns of a two-dimensional array. The following programs demonstrate it in details:

### Program # 12

Write a program that passes the elements of a one-dimensional array to a function by reference.

#### Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
void display(int *, int); //function prototype
int main()
{
int a[10], i;
for(i = 0; i <= 9; i++) //to read an array
cin>>a[i];
display(&a[0], 10); //to pass array a to a function
getch();
return 0;
}
void display(int *x, int s)
{
int i;
for(i = 0; i < s; i++)
```

