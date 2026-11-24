

#define NO 0

定义名称 NO，并使其在程序中后续使用等同于指定值 0。因此，语句

```
gameOver = NO;
```

将 NO 的值赋给 gameOver，而语句

```
if ( gameOver == NO ) ...
```

将 gameOver 的值与定义的 NO 值进行比较。几乎唯一不能使用定义名称的地方是在字符串内部；因此，语句

```
char *charPtr = "YES";
```

将 charPtr 指向字符串 "YES" 而不是字符串 "1"。

定义名称不是变量。因此，你不能给它赋值，除非替换定义值的结果本身是一个变量。每当在程序中使用定义名称时，#define 语句中定义名称右侧出现的内容都会被预处理器自动替换到程序中。这类似于使用文本编辑器进行查找和替换；在此例中，预处理器将所有定义名称的出现替换为其关联文本。

请注意，#define 语句有特殊语法：没有使用等号来将值 1 赋给 YES。此外，语句末尾没有分号。很快你就会明白这种特殊语法存在的原因。但首先，请看一个使用之前所述 YES 和 NO 定义的小程序。函数 isEven 在程序 12.1 中，如果其参数是偶数则返回 YES，如果是奇数则返回 NO。

## 程序 12.1 #define 语句介绍

单击此处查看代码图像

```
#include <stdio.h>
#define YES 1
#define NO 0
// Function to determine if an integer is even
int isEven (int number)
{
    int answer;
    if ( number % 2 == 0 )
        answer = YES;
    else
        answer = NO;

    return answer;
}

int main (void)
{
    int isEven (int number);

    if ( isEven (17) == YES )
        printf ( "yes " );
    else
        printf ( "no " );

    if ( isEven (20) == YES )
        printf ( "yes\n" );
    else
        printf ( "no\n" );

    return 0;
}
```

## 程序 12.1 输出

no yes

#define 语句首先出现在程序中。这不是必需的；它们可以出现在 _任何位置_ 的程序中。要求是在程序引用名称之前定义该名称。定义名称的行为不像变量：不存在局部定义。在程序中定义名称后，无论是在函数内部还是外部，随后都可以在程序的 _任何位置_ 使用它。大多数程序员将 #define 语句放在程序开头（或放在 _包含_ 文件¹中），以便可以快速引用并由多个源文件共享。

1. 继续阅读以了解如何在可包含在程序中的特殊文件内设置定义。

定义名称 NULL 经常被程序员用来表示空指针。²

2. NULL 已经在名为 <stdio.h> 的文件中在你的系统上定义。包含文件将在稍后更详细地讨论。

通过包含诸如

```
#define NULL 0
```

这样的定义，你可以编写更易读的语句，例如

```
while ( listPtr != NULL )
...
```

来设置一个 while 循环，只要 listPtr 的值不等于空指针，该循环就会执行。

作为使用定义名称的另一个示例，假设你想编写三个函数来计算给定半径的圆面积、圆周长和球体体积。因为所有这些函数都需要使用常数 π，而这个常数不太容易记住，所以在程序开始时定义一次该常数的值，然后在每个函数中需要时使用该值是有意义的。³

> 3. 标识符 M_PI 已在头文件 <math.h> 中为你定义。在程序中包含该文件后，你可以直接在程序中使用它。

## 程序 12.2 使用定义的更多内容

单击此处查看代码图像

```
/* Function to calculate the area and circumference of a
circle, and the volume of a sphere of a given radius */

#include <stdio.h>

#define PI 3.141592654

double area (double r)
{
    return PI * r * r;
}

double circumference (double r)
{
    return 2.0 * PI * r;
}

double volume (double r)
{
    return 4.0 / 3.0 * PI * r * r * r;
}

int main (void)
{
    double area (double r), circumference (double r),
    volume (double r);
    printf ("radius = 1: %.4f %.4f %.4f\n",
    area(1.0), circumference(1.0), volume(1.0));
    printf ("radius = 4.98: %.4f %.4f %.4f\n",
    area(4.98), circumference(4.98), volume(4.98));
    return 0;
}
```

## 程序 12.2 输出

单击此处查看代码图像

```
radius = 1: 3.1416 6.2832 4.1888
radius = 4.98: 77.9128 31.2903 517.3403
```

符号名称 PI 在程序开头定义为值 3.141592654。在 area()、circumference() 和 volume() 函数中后续使用名称 PI，会导致其定义值在适当位置自动替换。

将常数赋给符号名称，使你无需在每次想在程序中使用它时都记住特定的常数值。此外，如果你需要更改常数的值（例如，你发现自己使用了错误的值），你只需在程序的一个位置更改该值：在 #define 语句中。如果不采用这种方法，你将不得不在整个程序中搜索，并在每次使用常数时显式更改其值。

你可能已经意识到，到目前为止看到的所有 #define 语句（YES、NO、NULL 和 PI）都采用大写字母编写。这样做的原因是为了在视觉上区分定义值和变量。一些程序员采用所有定义名称都大写的约定，以便轻松确定名称何时表示变量、何时表示定义名称。另一种常见约定是将定义值以字母 k 开头。在这种情况下，名称的后续字符不大写。kMaximumValues 和 kSignificantDigits 是遵循此约定的定义名称示例。

## 程序可扩展性

为常数值使用定义名称有助于使程序更易于扩展。例如，当你定义数组时，必须指定数组中的元素数量——要么显式指定，要么隐式指定（通过指定初始化器列表）。后续程序语句可能会使用数组中包含的元素数量的知识。例如，如果数组 dataValues 在程序中定义如下：

```
float dataValues[1000];
```

那么很有可能你会看到程序中使用 dataValues 包含 1,000 个元素这一事实的语句。例如，在 for 循环中

```
for ( i = 0; i < 1000; ++i )
```

... 你将使用值 1000 作为遍历数组元素的上界。诸如

```
if ( index > 999 )
```

... 这样的语句也可能在程序中用于测试索引值是否超过数组的最大大小。

现在假设你必须将 dataValues 数组的大小从 1,000 个元素增加到 2,000 个元素。这将需要更改所有使用 dataValues 包含 1,000 个元素这一事实的语句。

处理数组边界的更好方法是使程序更易于扩展，即为数组上界定义一个名称。因此，如果你使用适当的 #define 语句定义一个名为 MAXIMUM_DATAVALUES 的名称：

单击此处查看代码图像

```
#define MAXIMUM_DATAVALUES 1000
```

你随后可以使用以下程序行定义 dataValues 数组包含 MAXIMUM_DATAVALUES 个元素：

单击此处查看代码图像

```
float dataValues[MAXIMUM_DATAVALUES];
```

使用数组上界的语句也可以使用此定义名称。例如，要遍历 dataValues 中的元素，for 语句

单击此处查看代码图像

```
for ( i = 0; i < MAXIMUM_DATAVALUES; ++i )
```

... 可以使用。要测试索引值是否大于数组的上界，你可以编写

单击此处查看代码图像

