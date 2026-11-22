# Q20. What will be the output of the following program?

```
#include<iostream.h>
void display(int var)
{
 int x=10;
 cout<<"/n value of var variable= "<var;
 cout<<"/n value of x variable= "<x;
}
void main()
{
 int num=5;
 display(num);
}
```

Ans. The program will generate compilation error because the opening curly brace of the display() function is missing.

# Q21. What will be the output of the following program?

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
 cout<<"/The minimum of three numbers= "<minm;
}
void main()
{
 cout<<"/n Enter three numbers: ";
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

# Q22. What will be the output of the following program?

```
#include<iostream.h>
inline int area(int a, int b)
{
 return(a*b);
}
```