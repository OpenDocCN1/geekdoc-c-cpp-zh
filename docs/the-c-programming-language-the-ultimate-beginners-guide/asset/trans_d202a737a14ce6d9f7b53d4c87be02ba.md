

```
18          {
19              float p;
20  
21              p = a * b * c;
22              return(p);
23          }
24  
25
```

在这段代码中，product 函数得到了升级，现在它会返回所传入值的乘积，这样更合理。构建并运行代码。输入三个值，然后按 Enter 键查看它们的乘积。

这段代码还可以稍微清理一下。例如，*product* 函数中的变量 $p$ 其实并不需要。你可以去掉它，直接返回乘积。

```
1               #include <stdio.h>
2  
3           float product(float a, float b, float c);
4  
5           int main()
6           {
7               float a,x,y,z;
8  
9               printf("Type three numbers, separated by spaces: ");
10              scanf("%f %f %f",&x,&y,&z);
11              a = product(x,y,z);
12              printf("%f * %f * %f = %f\n",x,y,z,a);
13  
14              return(0);
15          }
16  
17          float product(float a, float b, float c)
18          {
19              return(a * b * c);
20          }
21  
22
```

保存这些更改，然后构建并运行代码。如你所见，结果是一样的。下面代码中展示了一个更贴近实际的例子：

```
1           #include <stdio.h>
2  
3           int max(int x, int y);
4           void isLarger(int big);
5
6      int main()
7      {
8          int a,b,larger;
9          
10         printf("Type two integers separated by a space: ");
11         scanf("%d %d",&a,&b);
12         larger = max(a,b);
13         if(a == larger)
14             isLarger(a);
15         else
16             isLarger(b);
17         
18         return(0);
19     }
20     
21     int max(int x, int y)
22     {
23         if(x > y)
24             return(x);
25         return(y);
26     }
27     
28     void isLarger(int big)
29     {
30         printf("Value %d is larger:\n",big);
31     }
32     
```

Max 可以说是学习 C 语言时的中流砥柱。它接收两个值，并返回其中较大的那个。我们还添加了 *isLarger* 函数，它不返回任何值，但我们想借此展示如何在代码中声明多个函数。构建并运行代码。

输入两个不同的值，用空格分隔。如你所见，代码会显示两个值中较大的那个。现在，让我们来谈谈它的局限性。

在 C 语言中，一个函数只能返回一个值。你不能返回多个值，我们也想不出有什么理由需要这样做。你可以从函数返回一个数组或结构体变量。这些变量类型将在后面的章节中介绍。但它们仍然是单个变量。我们想来解释一下 *main* 函数。

如你在前面的源代码中所见，main 是一个整型函数。return 语句是必需的，并且必须指定一个整型值。main 函数的括号是空的。这是一种捷径——一种取巧。编译器知道 main 函数的参数。它有两个参数，但如果用不到，你就不必指定它们。*main* 函数中的括号保持为空。然而，对于你声明和使用的其他函数，你可不能这么取巧。

## 字符操作函数

关于字符的操作如此之多，以至于 C 库提供了一系列字符操作函数。本节将介绍其中几个函数，并展示如何在代码中使用它们。作为额外内容，我们还会介绍逻辑表达式，它在处理字符时也会派上用场。

在你的 C 代码中，字符要么单独出现，要么排着队出现在一个称为 *string*（字符串）的数组中。你可以一次操作一个字符，或者更常见地，在 *string* 中操作。下面的代码包含了 *ctype.h* 头文件，它为字符测试和操作函数提供了原型声明：

```
1    #include <stdio.h>
2    #include <ctype.h>
3
4    int main()
5    {
6        int ch = 'a';
7
8        printf("Big %c\n",toupper(ch));
9        printf("Little %c\n",tolower(ch));
10       printf("What begins with %c?\n",ch);
11
12       return(0);
13   }
```

在第 8 行和第 9 行，你会看到 *toupper* 和 *tolower* 函数。*toupper* 函数生成字母的大写形式。*tolower* 函数生成字母的小写形式。结果会立即在 *printf* 函数中使用。注意，这些函数需要的是整型值，而不是字符。即使它们是整型变量，你也可以在 *printf* 函数中使用 `%c` 来显示结果。构建并运行代码。

从第 10 行最后一个 *printf* 语句的输出可以看出，*toupper* 和 *tolower* 函数并没有影响变量 *ch*。它们只是生成大写或小写的等价形式。你也可以对 *string* 使用这些函数。为此，你必须在循环中对 *string* 进行拆分处理。看看下面的代码：

```
1    #include <stdio.h>
2    #include <ctype.h>
3
4    int main()
5    {
6        int c;
7
8        do
9        {
10           c = getchar();
11           c = toupper(c);
12           putchar(c);
13        }
14       while(c != '\n');
15
```

同样，*toupper* 函数中使用的是一个整型变量。输入在第 11 行被处理并转换为大写，然后输出。在按下 Enter 键之前你不会看到输出，因为 C 语言是面向流的。构建并运行代码。

尽管输入一些文本吧。按下 Enter 键。输出全是大写，但请注意标点符号和空格不受 *toupper* 函数的影响。ctype.h 头文件中定义的大多数函数都是测试函数。它们用于判断字符的类型，例如它是字母、数字、空格，还是大写或小写。这些函数返回 true 和 false 值，你可以在代码中使用它们来查看输入了什么。

作为示例，下面的代码使用 *isalpha* 函数来判断一个字符是字母表中的字母，还是其他字符。

```
1   #include <stdio.h>
2   #include <ctype.h>
3
4   int main()
5   {
6       int acter;
7
8       do
9       {
10          acter = getchar();
11          if(isalpha(acter))
12              putchar(acter);
13      }
14      while( acter != '\n');
15
```

如果是字母，该函数返回 'true'，否则返回 'false'。在 do/while 循环中，接收输入并进行检查。第 11 行的 *if* 语句在字符是字母表中的字母时返回 true。如果是，就显示它。构建并运行代码。输入一堆包含符号和数字的文本。按下 Enter 键，只有字母字符——大写和小写——会被显示出来。

你可以修改源代码来试用许多字符操作函数。例如，把第 11 行的 *isalpha* 改成 *isupper*。现在，只显示大写字母。保存、构建并运行来测试这一更改。

ctype.h 头文件中定义的其他函数包括：

-   *islower* —— 只检测小写字母
-   *isnumber* —— 对于 0 到 9 的任意数字字符返回 true
-   *isblank* —— 检测空白字符——空格、制表符或换行

你也可以自己编写字符操作函数，但了解 C 的逻辑运算符会很有帮助。

## 逻辑运算符

C 语言的逻辑运算符用于比较两个或多个表达式。这些运算符决定结果是 true 还是 false。有三个运算符可供使用：

-   && 逻辑与（AND）
-   || 逻辑或（OR）
-   ! 逻辑非（NOT）

它们通常全大写书写，以免与普通单词混淆。要使 AND 运算为 true，两个条件都必须为 true——这个 AND 那个。对于 OR 运算符，任一条件必须为 true——这个 OR 那个。而对于 NOT 运算符，条件必须为 false，这看起来是反的，但 NOT 就是这样工作的——NOT 这个。

作为示例，AND 运算符对下面两个条件进行求值：

```
a = 7;
if( a > 0 && a < 10 )

TRUE && TRUE == TRUE
```

这里两个条件都为 true。因此，*if* 语句会被执行。在下面的例子中，其中一个条件为 false。因此，*if* 语句被跳过。

```
a = 7;
if( a > 0 && a < 5 )

TRUE && FALSE == FALSE
```

