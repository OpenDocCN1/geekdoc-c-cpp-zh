zero. Then the statement at line 11 needs to be changed as well. The value of x should be decremented each time the loop spins.

```
1    #include <stdio.h>
2
3    int main()
4    {
5        int x;
6
7        x = 10;
8        while(x > 0)
9        {
10           printf("%d\n",x);
11           x --;
12       }
13
14           return(0);
15   }
16
17
```

Save, build and run the code. There, the loop counts from 10 to 1. Take a look at the code below:

```
1    #include <stdio.h>
2    #include <stdlib.h>
3    #include <time.h>
4
5    int main()
6    {
7        int x, r;
8
9        srand((unsigned)time(NULL));                     /*Seed randomizer */
10
11       x = 10;
12       while(x > 0)
13       {
14           r = rand();
15           printf("%d\n", r);
16           x--;
17       }
18
19       return(0);
20
21   }
22
23
```