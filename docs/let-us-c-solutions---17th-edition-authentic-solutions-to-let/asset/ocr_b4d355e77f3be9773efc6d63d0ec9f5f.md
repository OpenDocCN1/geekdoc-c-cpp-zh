```
{
int x = 4, y = 3, z;
z = x-- - y;
printf("%d %d %d\n", x, y, z);
return 0;
}
```

Output:
3 3 1

```
(d) #include <stdio.h>
int main()
{
while ('a' < 'b')
printf("malayalam is a palindrome\n");
return 0;
}
```

Output:
'malayalam is a palindrome' will be printed indefinitely

```
(e) #include <stdio.h>
int main()
{
int i;
while (i = 10)
{
printf ("%d\n", i);
i = i + 1;
}
```