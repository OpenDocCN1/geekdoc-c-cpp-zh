```
return 0;
}
// user-defined function
int primechecker(int n)
{
int j, flag = 0;
for (j = 2; j <= n/2; j++)
{
if (n % j == 0)
{
flag = 1;
break;
}
}
return flag;
}
```

OUTPUT

```
Enter a positive integer: 46
46 Can be expressed as a sum of 3 and 43
46 Can be expressed as a sum of 5 and 41
46 Can be expressed as a sum of 17 and 29
46 Can be expressed as a sum of 23 and 23
```

# Program 4: Reverse a sentence using recursion

```
#include <stdio.h>
void reverseSentence();
int main() {
printf("Enter a sentence: ");
reverseSentence();
printf("\n");
return 0;
}
//user defined function
```