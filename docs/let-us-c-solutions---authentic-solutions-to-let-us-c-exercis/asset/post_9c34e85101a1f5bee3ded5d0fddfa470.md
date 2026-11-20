
```
}
unsigned char countones(unsigned char n)
{
int ones = 0;
int i;
unsigned char j, k, andmask;
for (i = 7; i >= 0; i--)
{
j = i;
andmask = _BV(j);
k = n & andmask;
if (k == andmask)
ones++;
}
return (ones);
}
```

```
unsigned char countzeros(unsigned char n)
{
int zeros = 0;
int i;
unsigned char j, k, andmask;
for (i = 7; i >= 0; i--)
{
j = i;
andmask = _BV(j);
k = n & andmask;
if (k == andmask)
zeros++;
}
return (zeros);
}
```

- (5) Write a program to find maximum out of three given numbers in a single statement. What are the pros and cons of using this statement?

```
#include <stdio.h>
int main()
{
int a, b, c, largest;
printf("Enter three numbers: ");
scanf("%d %d %d", &a, &b, &c);
largest = a > b ? (a > c ? a : c) : (b > c ? b : c);
printf("%d is the largest number.", largest);
return 0;
}
```

- Pro - The program becomes compact
- Con - Nested conditional operators are difficult to understand and debug.
