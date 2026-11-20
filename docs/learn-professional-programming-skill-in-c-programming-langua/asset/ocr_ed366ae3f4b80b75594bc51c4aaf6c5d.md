```
while(n >= 1)
{
  q = n / 10;
  r = n % 10;
  digits[index] = r * r * r;
  n = q;
  index++;
} //end of while
for(j = 0; j <index; j++)
  sum = sum + digits[j];
if(sum == i)
  cout<<<sum<<" ";
sum = 0; //to refresh sum for new addition
index = 0;
} //end of external for loop
getch(0);
}
```

# Program # 35

Write a program that displays the series of composite numbers up to a specified step. When a number is divisible by more than two digits then it is called a composite number. For example 4, 6, 8, 10, 12, -----

```
#include<iostream.h>
void main()
{
int i, j, n, count;
cout<<"Enter Limit/last digit = ";
cin>>n;
for(i = 1; i <= n; i++)
{
count = 0;
for(j = 1; j <= i; j++)
{
if(i % j == 0)
count++;
```