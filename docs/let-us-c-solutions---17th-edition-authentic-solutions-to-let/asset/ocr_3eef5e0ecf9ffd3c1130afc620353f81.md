```
char s[] = "No two viruses work similarly";

int i = 0;

while (s[i] != 0)
{
printf("%c %c\n", s[i], *(s + i));
printf("%c %c\n", s[i], *(i + s));
i++;
}
return 0;
}
```

Output:
N N
N N
o o
o o
t t
t t
......
......
y y
y y

```
(d) #include <stdio.h>
int main()
{
char str1[] = {'H', 'e', 'l', 'l', 'o', 0};
char str2[] = "Hello";
```