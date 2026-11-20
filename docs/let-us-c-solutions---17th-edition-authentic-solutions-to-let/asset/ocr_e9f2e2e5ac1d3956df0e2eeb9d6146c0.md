```
char c[2] = "A";

printf("%c\n", c[0]);

printf("%s\n", c);

return 0;
}
```

Output:
A
A

```
(b) #include <stdio.h>
int main()
{
char s[] = "Get organised! learn C!!";
printf("%s\n", &s[2]);
printf("%s\n", s);
printf("%s\n", &s);
printf("%s\n", s[2]);
return 0;
}
```

Output:
t organised ! learn C !!
Get organised ! learn C !!
Get organised ! learn C !!
t

```
(c) #include <stdio.h>
int main()
{
```