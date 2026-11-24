```
return c;
}
```

Please execute this program and observe the result.

Function calls can span several levels within a program; function A can call function B, which can call function C and so on.

# **Program 5.2: Program to check whether a given integer is a perfect square or not.**

```
#include<stdio.h>
main()
{
int psquare(int);
int num;
printf(" Enter the number:");
scanf("%d", &num);

if(psquare(num)) /* main() calls the function psquare() */ {
printf("%d is a perfect square\\n");
else
printf("%d is not a perfect square\\n");
}
}
```

```
int psquare(int x)
{
```