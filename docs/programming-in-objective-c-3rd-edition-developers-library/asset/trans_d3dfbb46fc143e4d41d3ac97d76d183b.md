

## 逗号运算符

可以说，在优先级图腾柱的最底端是逗号运算符。在第 5 章“程序循环”中，我们指出，在 for 语句中，可以通过用逗号分隔每个表达式，在任何字段中包含多个表达式。例如，以下 for 语句开头

```
for ( i = 0, j = 100; i != 10; ++i, j -= 10 ) ...
```

在循环开始前，它将 i 的值初始化为 0，j 的值初始化为 100；在循环体执行后，它将 i 的值加 1，并从 j 的值中减去 10。

因为 Objective-C 中的所有运算符都会产生一个值，所以逗号运算符的值是最右侧表达式的值。

## sizeof 运算符

虽然你绝不应该对程序中数据类型的大小做出假设，但有时你需要知道这些信息。这可能发生在使用诸如 malloc 之类的库例程进行动态内存分配时，或者在将数据写入或存档到文件时。Objective-C 提供了一个名为 sizeof 的运算符，你可以使用它来确定数据类型或对象的大小。sizeof 运算符以字节为单位返回指定项目的大小。sizeof 运算符的参数可以是变量、数组名、基本数据类型名、对象、派生数据类型名或表达式。例如，编写

```
sizeof (int);
```

将给出存储一个整数所需的字节数。在我的 MacBook Air 上，这将产生 4（即 32 位）的结果。如果 x 被声明为包含 100 个 int 的数组，则表达式

```
sizeof (x);
```

将给出存储 x 的 100 个整数所需的存储量。

鉴于 myFract 是一个包含两个 int 实例变量（分子和分母）的 Fraction 对象，表达式

```
sizeof (myFract)
```

在任何使用 4 字节表示指针的系统上，都将产生值 4。事实上，这是 sizeof 对任何对象产生的值，因为在这里你询问的是指向对象数据的指针的大小。要获取存储 Fraction 对象实例的实际数据结构的大小，你应该改为编写以下内容：

```
sizeof (*myFract)
```

在我的 MacBook Air 上，这将给我一个值 12。这分别为分子和分母各 4 字节，再加上本章末尾“事物的工作原理”部分中提到的继承的 isa 成员的另外 4 字节。

表达式
`sizeof (struct data_entry)`
的值为存储一个 `data_entry` 结构所需的存储量。如果 `data` 被定义为 `struct data_entry` 元素的数组，则表达式
`sizeof (data) / sizeof (struct data_entry)`
将给出 `data` 中包含的元素数量（data 必须是先前定义的数组，而非形式参数或外部引用的数组）。表达式
`sizeof (data) / sizeof (data[0])`
产生相同的结果。尽可能使用 `sizeof` 运算符，以避免在程序中计算并硬编码大小。

## 命令行参数

通常会开发出需要用户在终端输入少量信息的程序。这些信息可能包含一个数字，表示你想要计算的三角数，或者一个你想要在字典中查找的单词。

与其让程序向用户请求此类信息，不如在程序执行时向程序提供信息。命令行参数提供了此功能。

我们已经指出，函数 `main` 的唯一区别特征是它的名称是特殊的；它指定程序执行开始的位置。事实上，运行时系统在程序执行开始时实际上会调用函数 `main`，就像你从自己的程序中调用函数一样。当 `main` 完成执行时，控制权返回给运行时系统，它随后知道你的程序已完成。

当运行时系统调用 `main` 时，会向函数传递两个参数。第一个参数，按惯例称为 `argc`（即 **参数计数**），是一个整数值，指定在命令行上键入的参数数量。传递给 `main` 的第二个参数是一个字符指针数组，按惯例称为 `argv`（即 **参数向量**）。此外，该数组中包含 `argc + 1` 个字符指针。该数组的第一个条目要么是指向正在执行的程序名称的指针，要么是指向空字符串的指针（如果系统上不可用程序名称）。数组中的后续条目指向与启动程序执行的命令在同一行上指定的值。`argv` 数组中的最后一个指针，`argv[argc]`，被定义为 null。

要访问命令行参数，main 函数必须适当地声明为接受两个参数。我们在本书所有程序中使用的常规声明就足够了：

```
#include <Foundation/Foundation.h>
int main (int argc, char *argv[])
{
    struct entry dictionary[100] =
    {
        { "aardvark", "a burrowing African mammal" },
        { "abyss", "a bottomless pit" },
        { "acumen", "mentally sharp; keen" },
        { "addle", "to become confused" },
        { "aerie", "a high nest" },
        { "affix", "to append; attach" },
        { "agar", "a jelly made from seaweed" },
        { "ahoy", "a nautical call of greeting" },
        { "aigrette", "an ornamental cluster of feathers" },
        { "ajar", "partially opened" }
    };
    int entries = 10;
    int entryNumber;
    int lookup (struct entry dictionary [], char search[]);
    if ( argc != 2 )
    {
        NSLog (@"No word typed on the command line.");
        return (1);
    }
    entryNumber = lookup (dictionary, argv[1], entries);
    if ( entryNumber == -1 )
    NSLog (@"%s", dictionary[entryNumber].definition);
    else
    NSLog (@"Sorry, %s is not in my dictionary.", argv[1]);
    return (0);
}
```

请记住，argv 的声明定义了一个包含“指向 char 的指针”类型元素的数组。作为命令行参数的实际用途，假设你开发了一个程序，用于在字典中查找单词并打印其含义。你可以使用命令行参数，以便在执行程序的同时指定要查找含义的单词，如以下命令所示：

lookup aerie

这消除了程序提示用户输入单词的需要，因为它是在命令行上键入的。

如果执行了上述命令，系统会自动将指向字符串 "aerie" 的指针传递给 main 函数中的 argv[1]。请记住，argv[0] 将包含指向程序名称的指针，在此例中，它将是 "lookup"。

main 例程会测试以确保在执行程序时，在程序名称后输入了一个单词。如果没有，或者输入了多个单词，则 argc 的值不等于 2。在这种情况下，程序将错误消息写入标准错误并终止，返回退出状态 1。

如果 argc 等于 2，则会调用 lookup 函数，在字典中查找 argv[1] 指向的单词。如果找到单词，将显示其定义。

请记住，命令行参数始终作为字符串存储。因此，使用命令行参数 2 和 16 执行程序 power，如下所示：

power 2 16

将指向字符串 "2" 的指针存储在 argv[1] 中，将指向字符串 "16" 的指针存储在 argv[2] 中。如果程序要将参数解释为数字（正如我们怀疑 power 程序的情况那样），程序本身必须将它们转换。程序库中提供了几个例程来执行此类转换：scanf、atof、atoi、strtod 和 strtol。在第二部分，你将学习如何使用名为 NSProcessInfo 的类，以字符串对象而不是 C 字符串的形式访问命令行参数。

## 事物的工作原理

如果我们在结束本章之前不先将一些事情联系起来，那将是有失职责的。因为 Objective-C 语言底层是 C 语言，所以提及两者之间的一些联系是值得的。你可以忽略这些实现细节，或者使用它们来更好地理解事物的工作原理，就像了解指针作为内存地址可以帮助你更好地理解指针一样。这里我们不会过于详细；我们只是陈述关于 Objective-C 和 C 之间关系的四个事实。

### 事实 #1：实例变量存储在结构中

当你定义一个新类及其实例变量时，这些实例变量实际上存储在一个结构中。这就是你可以操作对象的方式；它们实际上是结构，其成员是你的实例变量。因此，继承的实例变量加上你在类中添加的变量组成一个单一结构。当你使用 alloc 分配一个新对象时，会预留足够的空间来容纳其中一个结构。

