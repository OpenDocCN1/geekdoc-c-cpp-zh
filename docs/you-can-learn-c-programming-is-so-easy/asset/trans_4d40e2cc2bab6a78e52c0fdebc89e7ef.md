

你想输入多少个数字？5 输入数字：75 输入数字：436 输入数字：1067 输入数字：8 输入数字：32 你已输入：75, 436, 1067, 8, 32,

注意，new 语句中方括号内的值是用户输入的变量值（i），而非常量值：

```
p = new (nothrow) int[i];
```

但是用户可能为 i 输入了一个非常大的值，导致我们的系统无法处理。例如，当我尝试将“10亿”作为“你想输入多少个数字？”问题的值时，我的系统无法为程序分配那么多内存，于是收到了我们为此情况准备的文本消息（错误：无法分配内存）。

请记住，如果我们在 new 表达式中尝试分配内存而不指定 nothrow 参数，则会抛出一个异常，如果未处理该异常，将终止程序。

始终检查动态内存块是否成功分配是一种良好的做法。因此，如果你使用 nothrow 方法，应始终检查返回的指针的值。否则，请使用异常方法，即使你不处理该异常。这样，程序将在该点终止，而不会导致继续执行假设某块内存已被分配（但实际上并未分配）的代码所产生的意外结果。

## ANSI-C 中的动态内存

运算符 new 和 delete 是 C++ 独有的。它们在 C 语言中不可用。但是，使用纯 C 语言及其库，也可以通过 malloc、calloc、realloc 和 free 函数使用动态内存，这些函数也可在 C++ 中使用（通过包含 <cstdlib> 头文件，有关更多信息请参见 cstdlib）。

这些函数分配的内存块不一定与 new 返回的内存块兼容，因此每个内存块都应使用其自己的函数或运算符集进行操作。

## C++ 语言教程

### 数据结构

我们已经学习过如何在 C++ 中使用一组顺序数据。但这在某种程度上是受限的，因为在许多情况下，我们想要存储的并非仅仅是所有元素数据类型相同的简单序列，而是具有不同数据类型的不同元素集合。

### 数据结构

数据结构是一组在同一个名称下分组在一起的数据元素。这些数据元素（称为成员）可以具有不同的类型和不同的长度。在 C++ 中，数据结构使用以下语法声明：

```
struct structure_name {
member_type1
member_name1;
member_type2
member_name2;
member_type3
member_name3;
.
.
} object_names;
```

其中，structure_name 是结构类型的名称，object_name 可以是具有该结构类型的对象的一组有效标识符。在花括号 { } 中，有一个数据成员列表，每个成员都指定了一个类型和一个有效标识符作为其名称。

首先需要知道的是，数据结构会创建一个新类型：一旦声明了数据结构，就创建了一个以 structure_name 指定的标识符的新类型，可以在程序的其余部分像使用任何其他类型一样使用它。例如：

```
struct product {
int weight;
float price;
};
product apple;
product banana,
melon;
```

我们首先声明了一个名为 product 的结构类型，包含两个成员：weight 和 price，它们分别属于不同的基本类型。然后，我们使用该结构类型的名称（product）声明了三个该类型的对象：apple、banana 和 melon，就像使用任何基本数据类型一样。

声明后，product 就变成了一个像 int、char 或 short 这样的基本类型一样的新有效类型名称，从那时起，我们就可以声明这种复合新类型的对象（变量），就像我们对 apple、banana 和 melon 所做的那样。

在 struct 声明的末尾、结束分号之前，我们可以使用可选字段 object_name 直接声明结构类型的对象。例如，我们也可以在定义数据结构类型的同时声明结构对象 apple、banana 和 melon，如下所示：

```
struct product {
int weight;
float price;
} apple, banana,
melon;
```

清楚地区分结构类型名称和具有该结构类型的对象（变量）非常重要。我们可以从单个结构类型（product）实例化许多对象（即变量，如 apple、banana 和 melon）。

© Ajay Kumar Tiwari 2015. 保留所有权利

## C++ 语言教程

一旦我们声明了确定结构类型的三个对象（apple、banana 和 melon），就可以直接操作它们的成员。为此，我们在对象名称和成员名称之间插入一个点（.）。例如，我们可以像操作各自类型的标准变量一样操作这些元素中的任何一个：

- apple.weight
- apple.price
- banana.weight
- banana.price
- melon.weight
- melon.price

这些元素中的每一个都具有其所引用成员对应的数据类型：apple.weight、banana.weight 和 melon.weight 为 int 类型，而 apple.price、banana.price 和 melon.price 为 float 类型。

让我们看一个实际示例，了解结构类型如何像基本类型一样使用：

```
// example about structures
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
struct movies_t {
  string title;
  int year;
} mine, yours;
```

```
void printmovie (movies_t movie);
int main ()
{
 string mystr;
 mine.title = "2001 A Space Odyssey";
 mine.year = 1968;
 cout << "Enter title: ";
 getline (cin, yours.title);
 cout << "Enter year: ";
 getline (cin, mystr);
 stringstream(mystr) >> yours.year;
 cout << "My favorite movie is:\n ";
 printmovie (mine);
 cout << "And yours is:\n ";
 printmovie (yours);
 return 0;
}
```

```
void printmovie (movies_t movie)
{
 cout << movie.title;
 cout << " (" << movie.year << ")\n";
}
```

该示例展示了如何将对象的成员作为普通变量使用。例如，成员 yours.year 是一个有效的 int 类型变量，而 mine.title 是一个有效的 string 类型变量。

对象 mine 和 yours 也可以作为 movies_t 类型的有效变量处理，例如，我们将它们传递给函数 printmovie，就像处理普通变量一样。因此，数据结构最重要的优势之一是，我们可以单独引用其成员，也可以仅用一个标识符将整个结构作为一个块来引用。

请输入标题：Alien

请输入年份：1979

我最喜欢的电影是：

2001 A Space Odyssey (1968)

你的是：

Alien (1979)

## C++ 语言教程

数据结构是一种可用于表示数据库的功能，特别是如果我们考虑构建它们的数组的可能性：

```
// array of structures
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
#define N_MOVIES 3
struct movies_t {
  string title;
  int year;
} films[N_MOVIES];
void printmovie (movies_t movie);
int main () {
  string mystr;
  int n;
  for (n=0; n<N_MOVIES; n++) {
    cout << "Enter title: ";
    getline (cin, films[n].title);
    cout << "Enter year: ";
    getline (cin, mystr);
    stringstream(mystr) >> films[n].year;
  }
}

cout << "\nYou have entered these movies:\n";
for (n=0; n<N_MOVIES; n++)
  printmovie (films[n]);
return 0;
}
void printmovie (movies_t movie)
{
  cout << movie.title;
  cout << " (" << movie.year << ")\n";
}
```

你已输入这些电影：
Blade Runner (1982)
Matrix (1999)
Taxi Driver (1976)
Enter
Enter
Enter
Enter
Enter
Enter
标题：Blade Runner
年份：1982
标题：Matrix
年份：1999
标题：Taxi Driver
年份：1976

### 结构指针

像任何其他类型一样，结构可以由其自身类型的指针指向：

```
struct movies_t {
string title;
int year;
};
movies_t amovie;
movies_t *pmovie;
```

在这里，amovie 是结构类型 movies_t 的一个对象，而 pmovie 是一个指向结构类型 movies_t 对象的指针。因此，以下代码也是有效的：

```
pmovie = &amovie;
```

指针 pmovie 的值将被赋为对对象 amovie 的引用（其内存地址）。

