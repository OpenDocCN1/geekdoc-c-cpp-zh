

```c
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
17 void cheers(void)
18 {
19     int x;
20
21     for(x=0; x<3; x++)
22         printf("Huzzah! ");
23     putchar('\n');
24 }
```

保存更改并构建。你甚至不必费心去运行它，因为你根本运行不了。编译器基本上是在说：“x 到底是什么鬼？”现在，试着在 main 函数内部定义 x 并为其赋值。

```c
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
18 }
19
20 void cheers(void)
21 {
22     int x;
23
24     for(x=0; x<3; x++)
25         printf("Huzzah! ");
26     putchar('\n');
27 }
28
29
```

现在保存、构建并运行代码。main 函数中 $x$ 的值不受 *cheers* 函数中 x 变量的影响。它们被视为两个不同的变量。这里还有一件事要记住：当函数的最后一条语句执行完毕后，函数便结束了运行。在 *cheers* 函数中，那就是第 26 行的 *putchar*。

你可以使用 *return* 关键字提前退出函数。在第 26 行输入 *return;*。

```c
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
18 }
19
20 void cheers(void)
21 {
22     int x;
23
24     for(x=0; x<3; x++)
25         printf("Huzzah! ");
26     return;
27     putchar('\n');
28 }
29
30
```

这里不需要指定值，因为 *cheers* 函数是一个 *void* 函数——它不返回任何内容。在 *main* 函数中，*return* 必须像第 17 行那样指定一个值，因为 *main* 是一个 *int* 函数。保存更改，然后构建并运行代码。

输出看起来很凌乱，因为 *putchar* 语句被跳过了。由于紧挨着它上方的 *return* 语句，那段代码永远不会被执行。更常见的情况是，你会看到函数根据某个条件提前返回，这通常涉及 *if* 语句或循环。否则，只要出现 *return* 的地方，就标志着函数退出的位置，控制权会返回给调用它的函数。或者，对于 *main* 函数而言，控制权会返回给操作系统。

函数总得 *funkt*（干活）；这又是那个 I/O 的问题。当然，void 函数是必要的，而且显然也是有效的，但大多数函数都会“吃”进一个输入，并根据该输入做些事情。

在本节中，我们将讨论函数如何处理传递给它的参数或值。你会看到如何声明这样的函数、它如何处理值，以及如何向函数传递不止一个值。下面的代码包含一个 *repeat* 函数，它接受一个参数——一个整数。

```c
1  #include <stdio.h>
2
3  void repeat(int count);
4
5  int main()
6  {
7      puts("At first the raven was like:");
8      repeat(1);
9      puts("But then he was all:");
10     repeat(5);
11
12     return(0);
13 }
14
15 void repeat(int count)
16 {
17     int x;
18
19     for(x=0; x<count; x++)
20         puts("Nevermore!");
21 }
22
23
```

在函数内部，这个整数变量被命名为 $count$。该函数在第 8 行和第 10 行被调用，每次传入的参数都不同。在函数内部，声明了一个局部变量 $x$。它与 $count$ 变量一起用在 $for$ 语句中。构建并运行代码。

函数也可以接受整数变量作为参数。对代码做如下修改：

-   在 main 函数中，声明整数变量 $a$ 和 $b$。
-   将值 1 赋给 $a$，将 5 赋给 $b$。
-   在两个 repeat 函数中使用 a 和 b。

```c
1  #include <stdio.h>
2
3  void repeat(int count);
4
5  int main()
6  {
7      int a, b;
8
9      a = 1;
10     b = 5;
11
12     puts("At first the raven was like:");
13     repeat(a);
14     puts("But then he was all:");
15     repeat(b);
16
17     return(0);
18 }
19
20 void repeat(int count)
21 {
22     int x;
23
24     for(x=0; x<count; x++)
25         puts("Nevermore!");
26 }
27
28
```

保存更改，然后构建并运行代码。如你所见，输出是一样的。看看下面的代码：

```c
1  #include <stdio.h>
2
3  void product(float a, float b, float c);
4
5  int main()
6  {
7      float x,y,z;
8
9      printf("Type three numbers, separated by spaces: ");
10     scanf("%f %f %f",&x,&y,&z);
11     product(x,y,z);
12
13     return(0);
14 }
15
16 void product(float a, float b, float c)
17 {
18     float p;
19
20     p = a * b * c;
21     printf("%f * %f * %f = %f\n",a,b,c,p);
22 }
23
```

在这段代码中，你会看到一个接受三个参数的函数。这里，是三个浮点值。第 10 行的 `scanf` 函数读入这三个值。只要你把输入格式化成与格式字符串相匹配的形式，这就是可行的。在 `product` 函数中，计算并显示这三个值的乘积。构建并运行代码。

函数可以接受的参数数量没有限制。不过参数越多，格式出错的可能性就越大。函数也不一定非要“吃”进相同类型的参数。看看下面的代码：

```c
1  #include <stdio.h>
2
3  void bar(char c, int count);
4
5  int main()
6  {
7      int x;
8
9      for(x=1; x<11; x++)
10         bar('*',x*2);
11
12     return(0);
13 }
14
15 void bar(char c, int count)
16 {
17     int x;
18
19     for(x=0; x<count; x++)
20         putchar(c);
21     putchar('\n');
22 }
23
24
```

*bar* 函数接受两个参数：一个字符和一个整数值。构建并运行代码。*bar* 函数使用它的两个参数，在屏幕上输出一条由特定字符组成的横条。

C 库中的大多数函数都会返回一个值。即使这个值没有被使用，它也是可用的。返回一个值使函数能够产生输出。大多数时候，该输出是基于传给函数的输入或参数。在本节中，我们将解释函数如何返回值。它们可以简单地生成信息，也可以对参数进行操作以产生特定的输出。

我们还会介绍一些关于 C 语言中函数的规则和约定。下面的代码包含一个名为 '*gimmeAnA*' 的函数。它是一个返回 *char* 值的字符函数。根据第 3 行的原型，该函数没有输入。

```c
1  #include <stdio.h>
2
3  char gimmeAnA(void);
4
5  int main()
6  {
7      char grade;
8
9      grade = gimmeAnA();
10     printf("On this test you received an %c.\n",grade);
11
12     return(0);
13 }
14
15 char gimmeAnA(void)
16 {
17     return('A');
18 }
19
20
```

该函数在第 9 行被调用，其返回值被赋给 grade 变量。第 15 行的函数本身只是返回单个字符 'A'。构建并运行这段代码。

当函数返回一个值时，该值可以立即被使用。你可以编辑代码，去掉 grade 变量。首先，删除赋值语句，然后把 printf 中的变量替换为 gimmeAnA 函数。

```c
1  #include <stdio.h>
2  char gimmeAnA(void);
3  int main()
4  {
5      printf("On this test you received a %c.\n",gimmeAnA());
6      return(0);
7  }
8
9  char gimmeAnA(void)
10 {
11     return('A');
12 }
```

保存更改，然后构建并运行代码。如你所见，你仍然会得到 'A' 的输出。看看下面的代码：

```c
1  #include <stdio.h>
2  float product(float a, float b, float c);
3  int main()
4  {
5      float a,x,y,z;
6      printf("Type three numbers, separated by spaces: ");
7      scanf("%f %f %f",&x,&y,&z);
8      a = product(x,y,z);
9      printf("%f * %f * %f = %f\n",x,y,z,a);
10
11     return(0);
12 }
13
14 float product(float a, float b, float c)
```

