# (3) Functionality

Given input a = 3 and n = 6, the program outputs the value of the following expression: 3 * 33 + 333 + 3333 + 333333 There are two errors on lines 10 and 11.

```
01 #include <stdio.h>
02 int main(void)
03 {
04     int i,a,n;
05     long t=0,s=0;
06     scanf("%d%d",&a,&n);
07     t=a;
08     for (i=1; i<=n; i++)
09     {
10         t=t*10+i;
11         s=s+t;
12     }
13     printf("%ld\n",s);
14     return 0;
15 }
```

# (4) Functionality

Given input n, the program outputs all prime factors of it (e.g., if n = 13860, the program outputs 2, 2, 3, 3, 5, 7, 11) There is an error on line 7 and one on line 15.

```
01 #include <stdio.h>
02 int main(void)
03 {
04     int n, i;
05     scanf("%d", &n);
06     i=1;
07     while (n>1)
08     if (n%i==0)
09     {
10         printf("%d\t",i);
11         n/=i;
12 }
```