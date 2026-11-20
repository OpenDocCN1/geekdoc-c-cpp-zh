# #include <stdio.h>

# #include <math.h>

```
int main()
{
int pop, n;
float p, r;
r = 10;
p = 100000;
for (n = 1; n <= 10; n++)
{
pop = p / pow ((1 + r / 100), n);
printf ("Population %d years ago = %d\n", n, pop);
}
return 0;
}
```

(g) Ramanujan number is the smallest number that can be expressed as sum of two cubes in two different ways. Write a program to print all such numbers up to a reasonable limit.

Program:

```
/* Generate Ramanujan numbers */
```

# #include <stdio.h>

```
int main()
{
int i, j, k, l;
for (i = 1; i <= 30; i++)
{
```