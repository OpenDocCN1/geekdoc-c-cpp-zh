```
cout<<<num<<" ";
return natural_numbers(num + 1, limit);
}
else
return 0;
}
```

# Program # 45

Write a recursive function that adds the natural numbers from 1
to a given limit.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int natural_numbers(int, int, int);
int main( )
{
int limit, num = 1, sum = 0;
cout<<<"Enter limit (Last value) = ";
cin>>limit,
natural_numbers(num, limit, sum);
getch();
return 0;
}
int natural_numbers(int num, int limit, int sum)
{
if(num <= limit)
{
sum = sum + num;
return natural_numbers(num + 1, limit, sum);
}
else
cout<<<sum; //display result
return 0;
}
```