```
```c
c=a+b; b=b=c;
return c;
}
main()
{
int count=0;
printf("First five terms of Fibonacci series are.\n");
for(n=0;n<=5;++n)
printf("%d ",fib_term());
}
```
```

```
```c
60. fib_term()
{
static int a=0,b=1;
int c;
c=a+b; a=b; b=c;
return c;
}
main()
{
int count=0;
printf("First five terms of Fibonacci series are.\n");
for(n=0;n<=5;++n)
printf("%d ",fib_term());
}
```
```

```
```c
61. main()
{
int i=5;
printf("The value of i is %d\n",i--);
if(i)
main();
}
```
```

```
```c
62. main()
{
static int i=5;
printf("The value of i is %d\n",i--);
if(i)
main();
}
```
```

```
```c
63. main()
{
int i;
for(i=0; i<3; i++)
{
int x = 0;
static int y = 0;
printf("x=%d y=%d\n",x++, y++);
}
}
```
```