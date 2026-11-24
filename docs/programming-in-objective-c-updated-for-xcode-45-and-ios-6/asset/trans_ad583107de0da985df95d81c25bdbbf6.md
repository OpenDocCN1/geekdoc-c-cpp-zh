

```c
return (sum);
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int arraySum (int *array, int n);
    int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 };

    NSLog (@"The sum is %i", arraySum (values, 10));
    [pool drain];
    return 0;
}
```

## 程序 13.12 输出

和为 21

在 arraySum 函数中，定义了整型指针 arraySum，并将其指向数组最后一个元素之后的位置。随后设置一个 for 循环来遍历数组的元素；进入循环时，ptr 的值被设置为指向数组的开头。每次循环时，ptr 指向的数组元素会被加到 sum 中。for 循环接着递增 ptr 的值，使其指向数组中的下一个元素。当 ptr 指过数组末尾时，for 循环退出，并将 sum 的值返回给调用者。

## 它是数组，还是指针？

向函数传递数组时，只需指定数组名，就像之前调用 arraySum 函数时所做的那样。但本节也提到，要生成指向数组的指针，只需指定数组名。这意味着在调用 arraySum 函数时，指向数组 values 的指针被传递给了函数。情况正是如此，这也解释了为什么你可以在函数内部修改数组的元素。

但是，如果将指向数组的指针传递给函数，为什么函数内部的形参没有声明为指针呢？换句话说，在 arraySum 函数中对 array 的声明中，为什么不使用如下声明？

```
int *array;
```

难道函数内部对数组的所有引用都应该使用指针变量吗？

要回答这些问题，我们必须首先重申之前关于指针和数组的内容。我们提到，如果 valuesPtr 指向与名为 values 的数组中包含的元素相同类型的元素，那么表达式 *(valuesPtr + 1) 等价于表达式 values[1]，前提是 valuesPtr 已被设置为指向 values 的开头。由此可知，你也可以使用表达式 *(values + i) 来引用数组 values 的第 i 个元素——一般而言，如果 x 是任意类型的数组，表达式 x[i] 在 Objective-C 中始终可以等价地表示为 *(x + i)。由此可见，在 Objective-C 中指针和数组关系密切，这就是为什么你可以在 arraySum 函数中将 array 声明为“int 数组”类型，也可以声明为“指向 int 的指针”类型。上述程序中两种声明都可以正常工作——你可以试一下。如果你打算使用索引号来引用数组的元素，请将相应的形参声明为数组。这更准确地反映了函数对数组的使用。同样，如果你打算将参数用作指向数组的指针，请将其声明为指针类型。

## 指向字符串的指针

使用指向数组的指针最常见的应用之一是作为指向字符串的指针。这样做的原因是记号简洁且高效。为了展示使用指向字符串的指针有多简单，让我们编写一个名为 copyString 的函数，用于将一个字符串复制到另一个字符串中。如果你使用常规的数组索引方法来编写此函数，可能会像下面这样编写：

```
void copyString (char to[], char from[])
{
    int i;

    for ( i = 0; from[i] != '\0'; ++i )
        to[i] = from[i];

    to[i] = '\0';
}
```

for 循环在空字符被复制到 to 数组之前退出，因此解释了函数中最后一条语句的必要性。

如果你使用指针来编写 copyString，就不再需要索引变量 i 了。程序 13.13 展示了指针版本。

## 程序 13.13

```
#import <Foundation/Foundation.h>

void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;

    *to = '\0';
}
```

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    void copyString (char *to, char *from);
    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    NSLog (@"%s", string2);

    copyString (string2, "So is this.");
    NSLog (@"%s", string2);

    [pool drain];
    return 0;
}
```

## 程序 13.13 输出

要复制的字符串。
这也是。

copyString 函数将两个形参 to 和 from 定义为字符指针，而不是字符数组，这与之前版本的 copyString 不同。这反映了函数对这两个变量的使用方式。

随后进入一个 for 循环（没有初始条件），用于将 from 指向的字符串复制到 to 指向的字符串中。每次循环时，from 和 to 指针各自递增 1。这使得 from 指针指向源字符串中下一个要复制的字符，并使 to 指针指向目标字符串中下一个字符要存储的位置。

当 from 指针指向空字符时，for 循环退出。随后函数将空字符放在目标字符串的末尾。

在 main 例程中，copyString 函数被调用了两次——第一次是将 string1 的内容复制到 string2，第二次是将常量字符串 "So is this." 的内容复制到 string2。

请注意程序中字符串 "A string to be copied." 和 "So is this." 的用法。
它们不是字符串对象，而是 C 风格的字符字符串，区别在于字符串前面没有 @ 字符。这两种类型不能互换。如果函数期望 char 数组作为参数，你可以传递 char 类型的数组或 C 风格的字符串字面量，但不能传递字符串对象。

## 常量字符串和指针

之前程序中调用 copyString (string2, "So is this.") 能够正常工作，这意味着当常量字符串作为参数传递给函数时，该字符串实际上是作为指针传递的。这不仅在此情况下成立，还可以概括为：在 Objective-C 中，只要使用常量字符串，就会生成一个指向该字符串的指针。

这一点现在听起来可能有点令人困惑，但如我们在第 4 章中简要提到过，这里提到的常量字符串称为 C 风格字符串。它们不是对象。如你所知，常量字符串对象是通过在字符串前加上 @ 符号创建的，例如 @"This is okay."。你不能互相替换。

因此，如果 textPtr 被声明为字符指针，如下所示：

```
char *textPtr;
```

那么语句

```
textPtr = "A character string.";
```

会将指向常量字符串 "A character string." 的指针赋给 textPtr。请注意在此处区分字符指针和字符数组，因为之前所示的这种赋值在字符数组中是无效的。例如，如果 text 被定义为 char 数组，如下所示：

```
char text[80];
```

你就不能写这样的语句：

```
text = "This is not valid.";
```

Objective-C 允许你对字符数组进行这种类型赋值的唯一情况是在初始化时。

```
char text[80] = "This is okay.";
```

以这种方式初始化 text 数组，并不会将指向字符串 "This is okay." 的指针存储在 text 中。相反，实际字符本身后面跟着一个终止空字符，存储在 text 数组的相应元素中。

如果 text 是字符指针，用语句

```
char *text = "This is okay.";
```

会将指向字符串 "This is okay." 的指针赋给它。

## 再谈自增和自减运算符

到目前为止，每当你使用自增或自减运算符时，它都是表达式中唯一出现的运算符。当你编写表达式 ++x 时，你

