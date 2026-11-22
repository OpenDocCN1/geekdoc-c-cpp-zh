```
cout<<"nAfter Calling, N = "<<n;
}
```

# 12. Prerequisite program to understand the concepts of call by reference

```
#include <iostream.h> void main()
{
int x = 1;
int &n = x;
cout<<"nX = "<<x; cout<<"nN = "<<n; n = 10;
cout<<"nX = "<<x; cout<<"nN = "<<n;
}
```

# 13. Program to understand the concepts of call by reference

```
#include <iostream.h>
void change(int &x) /* x is dummy or formal argument */ {
x = x + 10; }
void main()
{
int n;
cout<<"nGive N = ";
cin>>n;
cout<<"nBefore Calling, N = "<<n; change(n); /* n is original or actual argument */
cout<<"nAfter Calling, N = "<<n;
}
```

# 14. Program to calculate the sum and average of three numbers using function and call by reference

```
#include <iostream.h>
void sumavg3(int x,int y,int z,int &s,float &a) {
s = x + y + z; a = s / 3.0; }
void main()
{
int a,b,c,sum=0;
float avg=0;
cout<<"nGive A, B and C values\n"; cin>>a>>b>>c;
cout<<"nSum = "<<<<sum;
cout<<"nAverage = "<<<<avg; sumavg3(a,b,c,sum,avg);
cout<<"nSum = "<<sum;
cout<<"nAverage = "<<avg;
}
```

# 15. Program to understand the concepts of passing array as argument

```
#include <iostream.h> void change(int x[],int n) {
int i;
for(i=0;i<n;i++) x[i]+=10;
```