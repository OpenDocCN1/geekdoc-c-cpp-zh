

可以使用命令行参数，以便在执行程序的同时指定要查找含义的单词，如下面的命令所示：

```
lookup aardvark
```

这样就无需程序提示用户输入单词，因为单词是在命令行上输入的。

如果执行了前面的命令，系统会自动将指向字符串“aardvark”的指针传递给 main 函数的 argv[1]。请记住，argv[0] 包含指向程序名称的指针，在此例中为“lookup”。

main 例程可能如下所示：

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

main 例程会测试以确保在执行程序时在程序名称后输入了一个单词。如果没有，或者输入了多个单词，则 argc 的值不等于 2。在这种情况下，程序会将错误消息写入标准错误并终止，返回退出状态 1。

如果 argc 等于 2，则会调用 lookup 函数来查找 argv[1] 指向的字典中的单词。如果找到该单词，则显示其定义。

请记住，命令行参数始终存储为字符串。因此，使用命令行参数 2 和 16 执行程序 power（如 power 2 16）会将指向字符串 "2" 的指针存储在 argv[1] 中，将指向字符串 "16" 的指针存储在 argv[2] 中。如果程序要将参数解释为数字（如我们怀疑 power 程序的情况一样），则程序本身必须对其进行转换。程序库中提供了几个用于此类转换的例程：scanf、atoi、atol、strtod 和 strtol。在第二部分中，你将学习如何使用名为 NSScanner 的类来以字符串对象而非 C 字符串的形式访问命令行参数。

## 事物的工作原理

如果我们在本章结束前不先将几件事联系起来，那我们就有失职责了。由于 Objective-C 语言底层是 C 语言，因此提及两者之间的一些联系是有价值的。你可以忽略这些实现细节，也可以利用它们来更好地了解事物的工作原理，就像了解指针作为内存地址可以帮助你更好地理解指针一样。我们在这里不会过于详细；我们只是陈述关于 Objective-C 与 C 关系的四个事实。

### 事实 #1：实例变量存储在结构中

当你定义一个新类及其实例变量时，这些实例变量实际上存储在一个结构中。这就是你可以操作对象的方式；它们实际上是结构，其成员是你的实例变量。因此，继承的实例变量加上你在类中添加的变量构成一个单一结构。当你使用 alloc 分配新对象时，会预留足够空间来容纳这样的结构。

结构中的一个继承成员（来自根对象）是一个名为 isa 的受保护成员，用于标识对象所属的类。由于它是结构的一部分（因此也是对象的一部分），它会随对象一起传递。这样一来，运行时系统就可以始终通过查看其 isa 成员来识别对象的类（即使你将其分配给通用 id 对象变量）。

你可以通过将对象结构的成员设为公共来直接访问它们（参见第 10 章“变量与数据类型进阶”的讨论）。例如，如果你对 Fraction 类的 numerator 和 denominator 成员这样做，那么你可以在程序中编写诸如

```
myFrac->numerator
```

的表达式，以直接访问 myFrac 中 Fraction 对象的 numerator 成员。但我们强烈建议不要这样做。如第 10 章中所述，这违背了数据封装的原则。

### 事实 #2：对象变量实际上是指针

当你定义一个对象变量（例如 Fraction）时，如

```
Fraction *myFrac;
```

你实际上是在定义一个名为 myFrac 的指针变量。该变量被定义为指向类型为 Fraction 的内容，即你的类名。当你使用

```
myFrac = [Fraction alloc];
```

分配一个新的 Fraction 实例时，你是在内存中分配空间来存储一个新的 Fraction 对象（即结构的空间），然后将返回的指向该结构的指针存储在指针变量 myFrac 中。

当你将一个对象变量赋值给另一个对象变量时，如

```
myFrac2 = myFrac1;
```

你只是在复制指针。两个变量最终都指向内存中某处存储的同一结构。因此，通过 myFrac2 引用（即指向）的成员所做的任何更改，都会更改 myFrac1 引用的同一实例变量（即结构成员）。

### 事实 #3：方法是函数，消息表达式是函数调用

方法实际上是函数。当你调用一个方法时，你会调用与接收者类相关联的函数。传递给函数的参数是接收者（self）和方法的参数。因此，无论你谈论的是函数还是方法，关于向函数传递参数、返回值以及自动变量和静态变量的所有规则都是相同的。Objective-C 编译器使用类名和方法名的组合为每个函数创建一个唯一名称。

### 事实 #4：id 类型是通用指针类型

由于对象是通过指针引用的，而指针只是内存地址，因此你可以在 id 变量之间自由分配它们。返回 id 类型的方法实际上只是返回指向内存中某个对象的指针。然后你可以将该值赋给任何对象变量。由于对象无论走到哪里都携带其 isa 成员，因此始终可以识别其类，即使你将其存储在类型为 id 的通用对象变量中。

## 练习

- 1. 编写一个函数，计算 10 个浮点数值数组的平均值并返回结果。

- 2. 你的 Fraction 类中的 reduce 方法查找分子和分母的最大公约数来约分分数。修改该方法，使其使用程序 13.5 中的 gcd 函数。你认为应该将函数定义放在哪里？将函数设为 static 有什么好处吗？你认为哪种方法更好：使用 gcd 函数，还是像之前那样将代码直接合并到方法中？为什么？

- 3. 一种称为埃拉托斯特尼筛法的算法可以生成素数。该过程的算法如下所示。编写一个程序来实现该算法。让程序找出 n = 150 以下的所有素数。与文中用于计算素数的算法相比，你对这个算法有什么看法？
  - 步骤 1：定义一个整数数组 P。将所有元素 P[i] 设为 0，2 <= i <= n。
  - 步骤 2：将 i 设为 2。
  - 步骤 3：如果 i > n，算法终止。
  - 步骤 4：如果 P[i] 为 0，则 i 是素数。
  - 步骤 5：对于所有正整数 j，使得 i×j <= n，将 P[i×j] 设为 1。
  - 步骤 6：将 i 加 1 并转到步骤 3。

- 4. 编写一个函数，将传递给它的数组中的所有 Fraction 相加，并将结果作为 Fraction 返回。

- 5. 为名为 Date 的 struct date 编写一个 typedef 定义，以便你可以在程序中进行诸如 Date todaysDate; 的声明。

- 6. 如文中所述，定义日期类而不是日期结构更符合面向对象编程的概念。定义这样一个类，并提供适当的设置器和获取器方法。还添加一个名为 dateUpdate 的方法，返回其参数之后的一天。
  - 你认为将 Date 定义为类而不是结构有什么优势吗？
  - 你认为有什么劣势吗？

