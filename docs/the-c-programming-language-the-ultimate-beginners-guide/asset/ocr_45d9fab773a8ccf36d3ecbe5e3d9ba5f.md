Take a look at the code below:

This code is based on the previous example that we've used in an earlier chapter. We've cleaned it up a bit and we've set up some constants in the code, specifically two `#define` directives to set the numbers of rows and columns in a grid.

```
```c
1      #include <stdio.h>
2      #include <stdlib.h>
3      #include <time.h>
4
5      #define ROWS 10
6      #define COLUMNS 10
7
8      int main()
9      {
10             int row, column;
11
12             srand((unsigned)time(NULL));
13
14             for(row=0;row<10;row++)
15             {
16                 for(column=0;column<10;column++)
17                     printf("%2d\t",rand() % 100);
18                 putchar('\n');
19             }
20
21             return(0);
22     }
23```

```

Now, let's change the value `10`—used as an immediate value in the loops—to reflect the constants.

```
```c
1      #include <stdio.h>
2      #include <stdlib.h>
3      #include <time.h>
4
5      #define ROWS 10
6      #define COLUMNS 10
7
8      int main()
9      {
10             int row, column;
11
12             srand((unsigned)time(NULL));
13```

```