```
1  #include <stdio.h>
2
3  void cheers(void);
4
5  int main()
6  {
7      puts("Everyone gets free dinner!");
8      cheers();
9      puts("Everyone gets free dessert!");
10     cheers();
11     printf("%d\n", x);
12     puts("Everyone pays higher taxes!");
13
14     return(0);
15 }
16
17     void cheers(void);
18     {
19         int x;
20
21         for(x=0,x<3;x++)
22             printf("Huzzzah! ");
23     putchar('\n');
24     }
```

Save the change and build. Don't even bother trying to run it because you won't be able to. The compiler is basically saying, “What the heck is x?” Now, try to define x and set its value inside the main function.

```
1  #include <stdio.h>
2
3  void cheers(void);
4
5  int main()
6  {
7      int x;
8
9      x=21;
10     puts("Everyone gets free dinner!");
11     cheers();
12     puts("Everyone gets free dessert!");
13     cheers();
14     printf("%d\n", x);
15     puts("Everyone pays higher taxes!");
16
17     return(0);
```