

(e) 编写一个程序，统计一行文本中任意两个连续元音字母出现的次数。例如，在下列句子中：“Please read this application and give me gratuity” 这样的出现有 ea、ea、ui。

(f) 编写一个程序，接收一个整数（长度不超过九位数字），并将该数字以单词形式打印出来。例如，如果输入的数字是 12342，则输出应为 Twelve Thousand Three Hundred Forty Two。

![](img/b89c7894022dcee44acd869c71d258b6_302_0.png)

- 处理多个相关字符串的 2 种方法：
  - 1) 使用字符串的二维数组
  - 2) 使用指向字符串的指针数组

- 使用字符串二维数组的优缺点：
  优点：
  - 使用 2 个 for 循环和表达式 str[i][j] 易于处理
  缺点：
  - 导致宝贵内存空间的浪费
  - 导致数组元素处理繁琐

- 使用指向字符串的指针数组的优缺点：
  优点：
  - 易于处理
  - 节省空间
  缺点：
  - 无法更改字符串。它们在数组中的相对位置可以更改
  - 无法轻松从键盘接收字符串。可以通过为每个字符串使用 malloc() 分配空间，然后将 malloc() 返回的地址赋给数组元素来实现

## 17 结构体

![](img/b89c7894022dcee44acd869c71d258b6_303_0.png)

> "应对异构世界 ..."

想象一个铁路预订系统。其中的姓名、年龄、性别、地址、行程距离、出发站和目的站等数据各不相同。如何将这些不同类型的数据保存在一起？嗯，本章有答案...

### 目录

- 为何使用结构体
- 结构体数组
- 结构体的复杂之处
  - 结构体声明
  - 结构体元素的存储
  - 结构体元素的复制
  - 嵌套结构体
  - 传递结构体元素 / 结构体变量
  - 结构体元素的对齐
- 结构体的用途
- 程序
- 练习
- KanNotes

语言提供数组和字符串来让我们处理相似数据。但现实世界的数据通常各不相同。例如，一本书是标题、作者、出版社、页数、出版日期等项目的集合。为了处理此类数据，C 提供了一种称为“结构体”的数据类型，这是本章的主题。

### 为何使用结构体？

假设我们希望在内存中存储 3 本书的姓名（字符串）、价格（浮点数）和页数（整数）。为此，我们可以采用以下方法：

- (a) 构建 3 个数组，分别存储姓名、价格和页数。
- (b) 使用结构体变量。

让我们逐一考察这两种方法。为了编程方便，假设书名的长度为单个字符。以下是使用数组的程序。

```c
# include <stdio.h>
int main( )
{
    char name[ 3 ] ;
    float price[ 3 ] ;
    int pages[ 3 ], i ;
    printf( "Enter names, prices and no. of pages of 3 books\n" );
    for ( i = 0 ; i <= 2 ; ++i )
        scanf( "%c %f %d", &name[ i ], &price[ i ], &pages[ i ] ) ;
    printf( "And this is what you entered\n" );
    for ( i = 0 ; i <= 2 ; ++i )
        printf( "%c %f %d\n", name[ i ], price[ i ], pages[ i ] ) ;
    return 0 ;
}
```

以下是示例运行...

```
Enter names, prices and no. of pages of 3 books
A 100.00 354
C 256.50 682
F 233.70 512
And this is what you entered
A 100.000000 354
C 256.500000 682
```

虽然这种方法可行，但有以下局限性：

- (a) 它掩盖了我们正在处理与单个实体（即书）相关的特征这一事实。
- (b) 如果我们希望存储与书更多相关的项目（出版社、出版日期等），则需要创建更多数组。

可以通过采用第二种方法——使用一种称为结构体的特殊数据类型——来克服这些局限性。它允许我们将许多相似/不同的数据类型组合在一起。以下示例说明了这种数据类型的用法：

```c
# include <stdio.h>
int main( )
{
    struct book
    {
        char name ; float price ; int pages ;
    };
    struct book b1, b2, b3 ;
    printf( "Enter names, prices & no. of pages of 3 books\n" ) ;
    scanf( "%c %f %d", &b1.name, &b1.price, &b1.pages ) ;
    scanf( "%c %f %d", &b2.name, &b2.price, &b2.pages ) ;
    scanf( "%c %f %d", &b3.name, &b3.price, &b3.pages ) ;
    printf( "And this is what you entered\n" ) ;
    printf( "%c %f %d\n", b1.name, b1.price, b1.pages ) ;
    printf( "%c %f %d\n", b2.name, b2.price, b2.pages ) ;
    printf( "%c %f %d\n", b3.name, b3.price, b3.pages ) ;
    return 0 ;
}
```

以下是输出...

```
Enter names, prices and no. of pages of 3 books
A 100.00 354
C 256.50 682
F 233.70 512
And this is what you entered
A 100.000000 354
C 256.500000 682
F 233.700000 512
```

程序以声明一个名为 struct book 的用户定义数据类型开始，包含 3 个结构体元素——姓名、价格和页数。然后我们定义了 3 个类型为 struct book 的结构体变量 b1、b2、b3。这些变量中的每一个都包含一个名为 name 的字符变量、一个名为 price 的浮点变量和一个名为 pages 的整数变量。

然后我们使用 scanf() 向这些变量接收值，并使用 printf() 将其打印出来。请注意，要访问结构体变量的每个元素，我们使用了点（.）运算符，如 b1.name、b1.price 和 b1.pages。

你会同意，与之前使用数组的方法相比，这种第二种方法更好，因为它将书的不同但相关的特征（姓名、价格、页数）保持在一起。

### 结构体数组

在上面使用的第二种方法中，如果书的数量增加，我们不应该创建更多像 b4、b5、b6 等变量，而应该创建一个结构体数组，如以下程序所示：

```c
/* Usage of an array of structures */
#include <stdio.h>
void linkfloat( );
main( )
{
    struct book
    {
        char name ; float price ; int pages
    };
    struct book b[10] ;
    int i ;
    for ( i = 0 ; i < 10 ; i ++ )
    {
        printf( "Enter name, price and pages\n" ) ;
        scanf( "%c %f %d", &b[ i ].name, &b[ i ].price, &b[ i ].pages ) ;
        while ( getchar() != '\n' )
        ;
    }
    for ( i = 0 ; i < 10 ; i ++ )
    printf( "%c %f %d\n", b[ i ].name, b[ i ].price, b[ i ].pages ) ;
    return 0 ;
}

void linkfloat( );
...
```

请注意结构体数组的声明方式...

```
struct book b[10];
```

这个数组在内存中为 10 个类型为 struct book 的结构体提供空间。因此，通过使用一个数组，我们可以处理许多书，每本书都有许多数据项。

要引用第零本书的价格，我们使用 b[ 0 ].price，要引用第一本书的价格，我们使用 b[ 1 ].price，以此类推。

当我们向 enter() 提供第一条记录时，输入的值被分配给不同的结构体元素，但我们敲击的回车键仍留在键盘缓冲区中。如果我们不处理它，下一次对 scanf() 的调用就会获取这个回车并继续。为了防止这种情况发生，我们必须清空键盘缓冲区。这就是 scanf() 后面的 while 循环所实现的。有些教材可能使用 fflush ( stdin ) 代替 while 循环来达到相同的效果。但这不是清除输入缓冲区的可移植方式，可能无法与所有编译器一起使用。

如果我们不定义 linkfloat() 函数，某些 C 编译器可能会出现错误 "Floating-Point Formats Not Linked"。我们如何强制链接格式？这就是 linkfloat() 函数的用武之地。它强制将浮点仿真器链接到应用程序中。不需要调用此函数；我们只需要在程序中定义它即可。

### 结构体的复杂之处

我们现在知道如何声明结构体、如何创建结构体变量、如何创建结构体数组以及如何访问结构体元素。是时候探索结构体的复杂之处了。

#### 结构体声明

声明结构体不会在内存中保留任何空间。它所做的只是定义结构体的“形式”。

