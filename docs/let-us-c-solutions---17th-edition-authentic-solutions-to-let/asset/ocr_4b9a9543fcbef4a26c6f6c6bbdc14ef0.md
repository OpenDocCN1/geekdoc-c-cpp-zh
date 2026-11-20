```
if (flag == 0)
{
small = big = no;
flag = 1;
}
else
{
if (no > big)
big = no;
if (no < small)
small = no;
}
n--;
}
printf("Range: %d", big - small);
return 0;
}
```

(4) If three integers are entered through the keyboard, write a program to determine whether they form a Pythagorean triplet or not.

```
**include<stdio.h>**
int main()
{
int i, j, k;
printf ("Enter three integers: \n");
scanf ("%d%d%d", &i, &j, &k);
if ((i * i + j * j == k * k) || (j * j + k * k == i * i) || (k * k + i * i == j * j))
```