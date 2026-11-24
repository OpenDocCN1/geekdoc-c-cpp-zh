
++space;
}
}
printf("Vowels: %d", vowels);
printf("\nConsonants: %d", consonant);
printf("\nDigits: %d", digit);
printf("\nWhite spaces: %d", space);
printf("\n");
return 0;
}

### 输出

```
Enter a line of string: An essay is nothing but a piece of content which is written from the
perception of writer or author.
Vowels: 33
Consonants: 75
Digits: 2
White spaces: 23
```

| 实验 13: | 读取两个输入，每个表示欧几里得空间中两点之间的距离，将这些存储在结构体变量中，并相加两个距离值。 |

```c
/*Read two input each representing the distances between two points in the Euclidean
space,store these in structure variables and add the two distance values.*/
#include <stdio.h>
struct point
{
int x;
int y;
};
int main()
{
struct point p1,p2,p3;
printf("Enter the first point(x1,y1):");
scanf("%d%d",&p1.x,&p1.y);
printf("Enter the second point(x2,y2):");
scanf("%d%d",&p2.x,&p2.y);
p3.x=p1.x+p2.x;
p3.y=p1.y+p2.y;
printf("New point after addition(x3,y3) is(%d,%d) :\n", p3.x, p3.y);
return 0;
}
```

### 输出

```
Enter the first point(x1,y1):3 4
Enter the second point(x2,y2):5 6
New point after addition(x3,y3) is:(8,10)
```

| 实验 14: | 使用结构体，读取并打印 n 名员工的数据（姓名、员工 ID 和薪水）。 |

```c
/*Using structure, read and print data of n employees (Name, Employee Id and Salary)*/
#include<stdio.h>
struct employee
{
char name[20];
int employid;
float salary;
};
int main()
{
int i,n;
printf("Enter number of employee whose data needs to be generated: ");
scanf("%d",&n);
struct employee emp[n];
for(i = 0; i < n; i++)
{
printf("\nEnter details of employee %d\n",i+1);
printf("Enter employee name: ");
scanf("%s", emp[i].name);
printf("Enter employee id: ");
scanf("%d", &emp[i].employid);
printf("Enter salary: ");
scanf("%f", &emp[i].salary);
}
printf("\n");
printf("Name\tEmployeeId\tSalary\n");
for(i = 0; i < n; i++ )
{
printf("%s\t%d\t%f\t%5.2f\n",emp[i].name,emp[i].employid,emp[i].salary);
}
return 0;
}
```

### 输出

```
Enter number of employee whose data needs to be generated: 3
Enter details of employee 1
Enter employee name: Raj
Enter employee id: 1020
Enter salary: 10000
Enter details of employee 2
Enter employee name: Sam
Enter employee id: 1030
Enter salary: 15000
Enter details of employee 3
Enter employee name: jack
Enter employee id: 1040
Enter salary: 20000
Name   EmployeeId   Salary
Raj    1020       10000.00
Sam    1030       15000.00
jack   1040       20000.00
```

## 实验 15: 声明一个包含 5 个字符串变量（姓名、房屋名、城市名、州和邮编）的联合体，每个变量长度为 C_SIZE（用户定义的常量）。然后，使用联合体变量读取并显示一个人的地址。

```c
/*Declare a union containing 5 string variables (Name, House Name, City Name, State and Pin code) each with a length of C_SIZE (user defined constant). Then, read and display the address of a person using a variable of the union*/
#include <stdio.h>
#define C_SIZE 20
union Address
{
char name[C_SIZE];
char housename[C_SIZE];
char cityname[C_SIZE];
char state[C_SIZE];
char pin[C_SIZE];
};
int main()
{
union Address Data;
printf("Enter name:");
scanf("%s",Data.name);
printf("Enter house name:");
scanf("%s",Data.housename);
printf("Enter city name:");
scanf("%s",Data.cityname);
printf("Enter state name:");
scanf("%s",Data.state);
printf("Enter pin:");
scanf("%s",Data.pin);
printf("Printing the Data values ....\n");
printf("Name: %s \n", Data.name);
printf("House Name : %s\n", Data.housename);
printf("City Name : %s\n", Data.cityname);
printf("State Name : %s \n", Data.state);
printf("Pin: %s \n\n", Data.pin);
return 0;
}
/* the output is the last value only as union can hold only one value at a time */
```

### 输出

```
Enter name:JACK
Enter house name:LISVilla
Enter city name:Kollam
Enter state name:Kerala
Enter pin:691021
Printing the Data values ....
Name: 691021
House Name : 691021
City Name : 691021
State Name : 691021
Pin: 691021
```

| 实验 16: | 使用递归和非递归函数求给定自然数 n 的阶乘。 |

```c
/*Find the factorial of a given Natural Number n using recursive and non-recursive
functions*/
#include <stdio.h>
//FACTORIAL implementation using non-recursive function
long int factnonrec(int n)
{
 int i;long int x=1;
 for(i=1;i<=n;i++)
 x=x*i;
 return x;
}
//FACTORIAL implementation using recursive function
long int factrec(int n)
{
if (n >= 1)
{
return (n*factrec(n-1));
}
else
{
return 1;
}
}
// main program--------
int main()
{
int n;
printf("Enter the number ");
scanf("%d",&n);
if (n<=0)
{
printf("Error! Factorial of a negative number doesn't exist.\n");
}
else
{
printf("Factorial using non-recursive function %d!=%ld\n",n,factnonrec(n));
printf("Factorial using recursive function %d!=%ld\n",n,factrec(n));
}
return 0;
}
```

### 输出

```
Enter the number:4
Factorial using non-recursive function 4!=24
Factorial using recursive function 4!=24
```

## 实验 17: 读取一个字符串（单词），将其存储在数组中，并使用用户定义的函数获取其逆序。

```c
/*Read a string (word), store it in an array and obtain its reverse by using a user defined function*/
#include <stdio.h>
#include <string.h>
void revstringI(char Str[]);
int main()
{
 char str[100];
 printf("Enter the string: ");
 fgets(str,100,stdin);
 revstringI(str);
 return 0;
}
void revstringI(char Str[])
{
 char revstr[100];
 int i,j,length;
 j = 0;
 length = strlen(Str);
 for (i = length - 1; i >= 0; i--)
 {
 revstr[j] = Str[i];
 j++;
 revstr[j] = '\0';
 }
 printf("Reversed String is : %s\n", revstr);
}
```

### 输出

```
Enter the string: Hai everyone welcome to SBCE
Reversed String is :
ECBS ot emoclew enoyreve iaH
```

## 实验 18: 编写一个菜单驱动程序，用于执行矩阵加法、乘法和求转置。
使用函数：
- (i) 读取矩阵。
- (ii) 求两个矩阵的和。
- (iii) 求两个矩阵的积。
- (iv) 求矩阵的转置。
- (v) 显示矩阵。

```c
/* Write a menu driven program for performing matrix addition, multiplication and finding
the transpose. */
#include <stdio.h>
void readmatrix(int x[10][10],int row,int col);
void displaymatrix(int y[10][10],int row,int col);
void addmatrix(int x[10][10],int y[10][10],int row,int col) ;
void multiplymatrix(int x[10][10],int y[10][10],int row,int col,int val) ;
void transposematrix(int any[10][10],int row,int col);
int main()
{
int a[10][10],b[10][10],row,col,val;
printf ( "Enter the number of rows:");
scanf("%d",&row);
printf ("Enter the number of Columns:");
scanf("%d",&col);
printf("Enter the number of Columns in first matrix:");
scanf("%d",&val);
//reading A matrix
printf("\nReading the A matrix. ....\n");
readmatrix(a,row,col);
//reading B matrix
printf("\nReading the B matrix. ....\n");
readmatrix(b,row,col);
//Display A matrix
printf("\nDisplaying A matrix.... \n");
displaymatrix(a,row,col);
//Display B matrix
printf("\nDisplaying B matrix....\n");
displaymatrix(b,row,col);
//Displaying sum of two matrices
printf("\nDisplaying the sum of A and B matrices ....\n");
addmatrix(a,b,row,col);
//Displaying product of two matrices
printf("\nDisplaying the product of A and B matrices ....\n");
multiplymatrix(a,b,row,col,val) ;
//Displaying transpose of A matrix
printf("\nDisplaying transpose of A matrix. ....\n");
transposematrix(a,row,col);
//Displaying transpose of B matrix
printf("\nDisplaying transpose of B matrix.....\n");
transposematrix(b,row,col);
printf("\n");
return 0;
}
//Function to read the matrix value
void readmatrix(int read[10][10],int row,int col)
{
int i,j;
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
scanf("%d",&read[i][j]);
}
}
}
//Function to display the matrix value
void displaymatrix(int disp[10][10],int row,int col)
{
int i,j;
for(i=0;i<row;i++)
{
printf("\n");
for(j=0;j<col;j++)
{
printf("%5d",disp[i][j]);
}
}
}
// Function to sum two matrices
void addmatrix(int x[10][10],int y[10][10],int row,int col)
{
int i,j,sum[10][10];
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
sum[i][j]=x[i][j]+y[i][j];
}
}
displaymatrix(sum,row,col);
}
//Function to Multiply A and B matrix to get C matrix
void multiplymatrix(int x[10][10],int y[10][10],int row,int col,int val)
{
int i,j,k,mul[10][10];
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
mul[i][j] = 0;
for (k = 0; k < val; k++)
{
```
