```
#include<iostream.h>
void main()
{
int i, j, clm, s;
clm = 30;
for(i = 1; i <= 11; i = i + 2)
{
for(s = 1; s <= clm; s++)
cout<<" ";
for(j = 1; j <= i; j++)
{
cout<<"*";
}
cout<<"\\n";
clm--;
}
}
```

# Program # 41

Write a program that prints the following output:

* * * * * * * * * *
  * * * * * * * *
    * * * * * *
      * * * * *
        * * *
          *

```
#include<iostream.h>
void main()
{
int i, j, clm, s;
clm = 30;
for(i = 11; i >= 1; i = i - 2)
{
for(s = 1; s <= clm; s++)
cout<<"\\n",
```