

该功能用于在字典中查找单词并打印其含义。你可以使用命令行参数，以便在执行程序的同时指定要查找含义的单词，如下面的命令所示：

```
lookup aerie
```

这样就无需程序提示用户输入单词，因为单词是在命令行上输入的。

如果执行了上述命令，系统会自动将指向字符串 "aerie" 的指针传递给 main 函数中的 argv[1]。请记住，argv[0] 包含指向程序名称的指针，在此例中为 "lookup"。

主程序可能如下所示：

点击此处查看代码图像

```
#include <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    struct entry dictionary[100] =
    ( { "aardvark", "a burrowing African mammal" } ,
      { "abyss", "a bottomless pit" } ,
      { "acumen", "mentally sharp; keen" } ,
      { "addle", "to become confused" } ,
      { "aerie", "a high nest" } ,
      { "affix", "to append; attach" } ,
      { "agar", "a jelly made from seaweed" } ,
      { "ahoy", "a nautical call of greeting" } ,
      { "aigrette", "an ornamental cluster of feathers" } ,
      { "ajar", "partially opened" } );

    int entries = 10;
    int entryNumber;
    int lookup (struct entry dictionary [], char search[],
                int entries);

    if ( argc != 2 )
    {
        NSLog (@"No word typed on the command line.");
        return (1);
    }

    entryNumber = lookup (dictionary, argv[1], entries);

    if ( entryNumber != -1 )
        NSLog (@"%s", dictionary[entryNumber].definition);
    else
        NSLog (@"Sorry, %s is not in my dictionary.", argv[1]);

    return (0);
}
```

主程序会测试以确保在执行程序时，程序名称后输入了一个单词。如果没有输入，或者输入了多个单词，argc 的值不等于 2。在这种情况下，程序会向标准错误写入一条错误消息并终止，返回退出状态 1。

如果 argc 等于 2，则会调用 lookup 函数，在字典中查找 argv[1] 指向的单词。如果找到该单词，则显示其定义。

请记住，命令行参数始终以字符串形式存储。因此，使用命令行参数 2 和 16 执行程序 power 时，如下所示：

```
power 2 16
```

会将指向字符串 "2" 的指针存储在 argv[1] 中，并将指向字符串 "16" 的指针存储在 argv[2] 中。如果程序要将参数解释为数字（正如我们推测 power 程序的情况一样），则程序本身必须对其进行转换。程序库中提供了几个用于执行此类转换的例程：sscanf、atoi、atol、strtod 和 strtol。在第二部分中，你将学习如何使用名为 NSProcessInfo 的类，以字符串对象而非 C 字符串的形式访问命令行参数。

## 事物的工作原理

如果在本章结束前不先将一些事物关联起来，那我们就失职了。由于 Objective-C 语言底层是 C 语言，因此值得提及两者之间的一些联系。你可以忽略这些实现细节，或利用它们来更好地理解事物的工作原理，就像了解指针作为内存地址可以帮助你更好地理解指针一样。此处我们不会过于深入；我们只是陈述关于 Objective-C 与 C 关系的四个事实。

### 事实 1：实例变量存储在结构体中

当你定义一个新类及其实例变量时，这些实例变量实际上存储在一个结构体内部。这就是你可以操作对象的方式；它们实际上是成员为你的实例变量的结构体。因此，继承的实例变量加上你在类中添加的实例变量共同构成一个单一结构体。当你使用 alloc 分配新对象时，会预留足够的空间来容纳这样的结构体。

结构体中继承的成员之一（它来自根对象）是一个名为 isa 的受保护成员，用于标识对象所属的类。由于它是结构体的一部分（因此也是对象的一部分），它会随对象一起传递。这样一来，运行时系统可以通过查看其 isa 成员，始终识别对象的类（即使你将其赋值给通用 id 对象变量）。

你可以通过将对象结构体的成员设为 @public 来直接访问它们（参见第 10 章的讨论）。例如，如果你对 Fraction 类的 numerator 和 denominator 成员这样做，则可以编写如下表达式：

```
myFract->numerator
```

在你的程序中，以直接访问 Fraction 对象 myFract 的 numerator 成员。但我们强烈建议不要这样做。如第 10 章所述，这违背了数据封装的原则。

### 事实 2：对象变量实际上是指针

当你定义一个对象变量（例如 Fraction），如下所示：

```
Fraction *myFract;
```

你实际上是在定义一个名为 myFract 的指针变量。该变量被定义为指向类型为 Fraction 的对象，即你的类名。当你分配一个 Fraction 的新实例时，如下所示：

```
myFract = [Fraction alloc];
```

你正在内存中分配空间来存储新的 Fraction 对象（即结构体的空间），然后将返回的指向该结构体的指针存储在指针变量 myFract 中。当你将一个对象变量赋值给另一个对象变量时，如下所示：

```
myFract2 = myFract1;
```

你只是在复制指针。两个变量最终都指向内存中某处存储的同一结构体。因此，通过 myFract2 引用（即指向）的成员所做的任何更改，都会更改 myFract1 引用的同一实例变量（即结构体成员）。

### 事实 3：方法是函数，消息表达式是函数调用

方法实际上就是函数。当你调用一个方法时，你会调用与接收者类关联的函数。传递给该函数的参数是接收者（self）和方法的参数。因此，无论你讨论的是函数还是方法，关于向函数传递参数、返回值以及自动变量和静态变量的所有规则都是相同的。Objective-C 编译器使用类名和方法名的组合为每个函数创建一个唯一名称。

### 事实 4：id 类型是通用指针类型

由于对象是通过指针（即内存地址）引用的，因此你可以在 id 变量之间自由地对它们进行赋值。因此，返回 id 类型的方法实际上只是返回指向内存中某个对象的指针。然后你可以将该值赋给任何对象变量。由于对象无论走到哪里都会携带其 isa 成员，因此始终可以识别其类，即使你将其存储在类型为 id 的通用对象变量中。

### 练习

- 1. 编写一个函数，计算 10 个浮点值数组的平均值并返回结果。

- 2. 你的 Fraction 类中的 reduce 方法查找分子和分母的最大公约数以约分。修改该方法，使其改用 Program 13.5 中的 gcd 函数。你认为应该将函数定义放在哪里？将函数设为 static 有什么好处吗？你认为哪种方法更好：使用 gcd 函数，还是像之前那样将代码直接合并到方法中？为什么？

- 3. 一种称为埃拉托斯特尼筛法的算法可以生成素数。此过程的算法如下所示。编写一个程序来实现该算法。让程序找出 n = 150 以内的所有素数。与文本中用于计算素数的算法相比，你对该算法有什么看法？

步骤 1：定义一个整数数组 P。将所有元素 P[i] 设置为 0，其中 2 <= i <= n。

