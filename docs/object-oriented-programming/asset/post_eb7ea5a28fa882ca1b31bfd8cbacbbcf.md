
Ans. The output of the preceding program is as follows:

value of variable j is 5
Value of variable i is 6

### Q15. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
int i;
i = 180;
cout<<"The value of i is: "<<i<<endl;
i = i >> 5;
cout<<"The value of right shifted 5 times i variable is: "<<i<<endl;
return 0;
}
```

Ans. The output of the preceding program is as follows:

The value of i is: 180
The value of right shifted 5 times i variable is: 5

### Q16. What will be the output of the following program?

```
#include <iostream.h>
#define PI 3.14
#define circumference(a) (2*PI*a)
int main()
{
double p= PI;
double result;
cout << " Value of p is " << p << endl;
result = circumference(4);
cout << " value of function macro is " << result << endl;
return 0;
}
```

Ans. The output of the preceding program is as follows:

Value of p is 3.14
Value of function macro is 25.12

### Q17. What will be the output of the following program?

```
#include <iostream.h>
int main()
{
double value1, value2;
value1= 12 + 24 / 6;
value2= 24 * 3 / 6;
cout << "The value of value1 is = " << value1 << endl;
cout << "The value of value2 is = " << value2 << endl;
return 0;
}
```

Ans. The output of the preceding program is as follows:
The value of value1 is = 16
The value of value2 is = 12

### Q18. What will be the output of the following program?

```
#include<iostream.h>
int calculate(int x, int y)
{
 int z;
 z=x+y;
 return (z);
}
void main()
{
 int a,b,result;
 cout<<"\nEnter two numbers: ";
 cin>>a;
 cin>>b;
 result=calculate(a,b);
 cout<<"\n The sum of numbers is: "<<result;
}
```

Ans. The output of the preceding program is as follows:
Enter two numbers: 2 3
The sum of numbers is: 5

### Q19. What will be the output of the following program?

```
#include<iostream.h>
void method(int x)
{
 x=10;
 cout<<"\n value of variable in function= "<<x;
}
void main()
{
 int num=5;
 cout<<"\n value of variable before function call= "<<num;
 method(num);
 cout<<"\n value of variable after function call= "<<num;
}
```

Ans. The output of the preceding program is shown as follows:
The value of variable before function call= 5
The value of variable in function= 10
The value of variable after function call= 5

### Q20. What will be the output of the following program?

```
#include<iostream.h>
void display(int var)
{
 int x=10;
 cout<<"\n value of var variable= "<<var;
 cout<<"\n value of x variable= "<<x;
}
void main()
{
 int num=5;
 display(num);
}
```

Ans. The program will generate compilation error because the opening curly brace of the display() function is missing.

### Q21. What will be the output of the following program?

```
#include<iostream.h>
int i,j,k;
void minimum()
{
 int minm;
 minm=i;
 if(minm>j)
 minm=j;
 if(minm>k)
 minm=k;
 cout<<"\nThe minimum of three numbers= "<<minm;
}
void main()
{
 cout<<"\n Enter three numbers: ";
 cin>>i;
 cin>>j;
 cin>>k;
 minimum();
}
```

Ans. The output of the preceding program is shown as follows:

```
Enter three numbers: 2 3 6
The minimum of three numbers= 2
```

### Q22. What will be the output of the following program?

```
#include<iostream.h>
inline int area(int a, int b)
{
 return(a*b);
}
void main()
{
int l,b;
cout<<"\n Enter length and breadth: ";
cin>>l;
cin>>b;
cout<<"\n Area = "<<area(l,b);
}
```

Ans. The output of the preceding program is shown as follows:
Enter Length and breadth: 12 6
Area= 72

### Q23. What will happen when you compile and execute the following program?

```
#include<iostream.h>
void main()
{
int arr[]={1,2,3,4,5};
cout<<"Array = "<<arr;
}
```

Ans. When you compile and execute the preceding program, you get the address of the arr[] array shown as follows:
Array= 0x9032fcbc

### Q24. What will be the output of the following program?

```
#include<iostream.h>
void main()
{
int arr[][2]={{1,2},{3,4},{5,6}};
for(int i=0;i<3;i++)
{
for(int j=0;j<2;j++)
cout<<arr[i][j];
cout<<endl;
}
}
```

Ans. The output of the preceding program is shown as follows:
12
34
56

### Q25. What will happen when you compile the following program?

```
#include <iostream.h>
void main()
{
const int i=5;
cout<<"Value of i = "<<i;
i=10;
cout<<"Value of i = "<<i;
}
```

Ans. When you compile the preceding program, a compile-time error is generated shown as follows:

Cannot modify a const object

### Q26. What will be the output of the following program?

```
#include <iostream.h>
int method();
void main()
{
int i=0;
do
{
cout<<method()<<", ";
i++;
}while(i<10);
}
int method()
{
static int sint=0; //static
sint++;
return sint;
}
```

Ans. The output of the preceding program is shown as follows:

1, 2, 3, 4, 5, 6, 7, 8, 9, 10

### Q27. What will be the output of the following program?

```
#include <iostream.h>
void main()
{
register int var1, var2, result=1;
cout<<"Enter a value :";
cin>>var1;
for(var2=1; var2<=var1; var2++)
{
result *= var2;
}
cout<<"Product of first "<<var1<<" numbers is : "<<result;
}
```

Ans. The output of the preceding program is shown as follows:

Enter a value :5
Product of first five numbers is : 120

### Q28. What is the output of the following program?

```
#include <iostream.h>
class BaseSample1
{
int a;
public:
BaseSample1(int x)
{
a = x;
}
int geta()
{
return a;
}
};
class BaseSample2
{
int b;
public:
BaseSample2(int x)
{
b = x;
}
int getb()
{
return b;
}
};
class DerivedNewSample : public BaseSample1, public BaseSample2
{
int c;
public:
DerivedNewSample(int x, int y, int z) : BaseSample1(z), BaseSample2(y){
c = x;
}
void show()
{
cout << geta() << ' ' << getb() << ' ';
cout << c;
}
};
int main()
{
DerivedNewSample object(7,17,77);
object.show();
return 0;
}
```

Ans. The output of the preceding program is as follows:

77 17 7

### Q29. What is the output of the following program?

```
#include <iostream.h>
class BClass
{
int i;
public:
BClass(int n) {
cout << "Constructor of base class" << endl;
i = n;
}
~BClass() {
cout << "destructor of base class"<< endl;
}
void showi() {
cout << i << endl;
}
}
class DCclass : public BClass {
int j;
public:
DCclass(int x, int y) : BClass(x) {
cout << "constructor of derived class\n";
j = y;
}
~DCclass() {
cout << "Destructor of derived class\n";
}
void showj() {
cout << j << endl;
}
};
int main()
{
DCclass o(10, 20);
o.showi();
o.showj();
return 0;
}
```

Ans. The output of the preceding program is as follows:

```
Constructor of base class
Constructor of derived class
10
20
Destructor of derived class
Destructor of base class
```

## Programs

### Q1. Write a program in which you create a structure displaying the marks of a student.

Ans.

```
#include <iostream.h>
int main()
{
struct marks
{
int cpp;
int Java;
int DBMS;
};
marks total;
total.cpp = 50;
total.Java = 55;
total.DBMS = 53;
cout << "Marks in CPP are" << total.cpp << " " << endl;
cout << "Marks in Java are" << total.Java << " " << endl;
cout << "Marks in DBMS are" << total.DBMS << " " << endl;
return 0;
}
```

### Q2. Write a C++ program in which you create a union showing that all the members of a union point to the same memory location.

Ans.

```
#include <iostream.h>
int main()
{
union check
{
int x;
int y;
};
check value;
value.x = 5;
cout << " Value.x = " << value.x << endl;
cout << " Value.y = " << value.y << endl;
return 0;
}
```

### Q3. Write a program to implement the concept of enumeration.

Ans.

```
#include <iostream.h>
int main()
{
enum month {
Jan,
Feb,
Mar,
Apr,
May,
Jun,
Jul,
Aug,
Sep,
Oct,
Nov,
Dec
};
enum summer = Jun;
if (summer == May || summer == Jun || summer == Jul)
{
cout << " It is summer " << endl;
}
return 0;
}
```

### Q4. Write a program to implement the Prefix and Postfix increment operators.

```
#include <iostream.h>
int main ( )
{
int num=2;
cout << " Value of num is " << num << endl;
num++;
cout << " Value of num after applying post increment is " << num << endl;
cout << " Value of num after applying pre increment is " << ++num << endl;
cout << " Final value of num is " << num << endl;
return 0;
}
```

### Q5. Write a program to implement the addition operator.

```
#include <iostream.h>
// Using the addition operator.
int main()
{
int s;
s = 2 + 4;
cout << "Addition of 2 + 4 is " << s << endl;
return 0;
}
```

### Q6. Write a program to implement all the arithmetic operators.

```
#include <iostream.h>
int main ( )
{
int num1, num2=5;
cout << " Addition of 2 + 5 is " << num2 + num1 << endl;
cout << " Subtraction of 5 - 2 is " << num1-num2 << endl;
cout << " Division of 5 / 2 is " << num1/num2<< endl;
cout << " Modulus of 5%2 is " << num1%num2 << endl;
cout << " Multiplication of 5 * 2 is " << num2*num1<< endl;
return 0;
}
```
