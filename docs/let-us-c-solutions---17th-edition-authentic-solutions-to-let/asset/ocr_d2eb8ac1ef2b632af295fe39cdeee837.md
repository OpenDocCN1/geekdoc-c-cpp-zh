```
(b) #include <stdio.h>
int main()
{
static int count = 5;
printf("count = %d\n", count--);
if (count != 0)
main();
return 0;
}
```

Output:
count = 5
count = 4
count = 3
count = 2
count = 1

```
(c) #include <stdio.h>
void func();
int main()
{
func();
func();
return 0;
}
void func()
{
auto int i = 0;
```