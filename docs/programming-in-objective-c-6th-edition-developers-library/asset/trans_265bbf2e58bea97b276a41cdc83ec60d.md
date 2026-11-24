

@"Programming is fun!"

这里，@ 符号紧跟在一对双引号括起来的字符串之前。统称为常量 NSString 对象。

> **注意**
> 
> 如果你有 C 语言编程经验，可能会对开头的 @ 字符感到困惑。
> 没有那个开头的 @ 字符，你写的是常量 C 风格字符串；有了它，你写的是 NSString 字符串对象。关于此主题的更多内容在第 15 章“数字、字符串和集合”中。

NSLog 例程是一个函数，用于显示或记录其参数（或参数，如你不久将看到的）。不过，在这样做之前，它会显示执行该例程的日期和时间、程序名称以及此处未描述的一些其他数字。在本书余下部分，我们不显示 NSLog 在输出前插入的这段文本。

在 Objective-C 中，必须用分号 (;) 终止所有程序语句。这就是为什么分号会紧跟在 NSLog 调用的右括号之后。

main 中的最后一条程序语句如下所示：

```
return 0;
```

它表示终止 main 的执行，并返回或发回状态值 0。按照惯例，0 表示程序正常结束。任何非零值通常表示发生了某些问题；例如，程序可能找不到它需要的文件。

既然你已经讨论完了第一个程序，现在让我们修改它，以便也显示短语“And programming in Objective-C is even more fun!”。你可以通过简单地再添加一次 NSLog 例程调用来实现，如程序 2.2 所示。请记住，每条 Objective-C 程序语句都必须以分号终止。请注意，我们已删除了所有后续程序示例中的开头注释行。

## 程序 2.2

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Programming is fun!");
        NSLog (@"Programming in Objective-C is even more fun!");
    }
    return 0;
}
```

如果你输入程序 2.2 然后编译并执行它，可以期望以下输出（同样，不显示 NSLog 通常在输出前添加的文本）。

## 程序 2.2 输出

点击此处查看代码图片

```
Programming is fun!
Programming in Objective-C is even more fun!
```

从下一个程序示例中你会看到，不需要为每行输出单独调用一次 NSLog 例程。

首先，让我们讨论一个特殊的两字符序列。反斜杠 (\) 和字母 n 统称为换行符。换行符告诉系统做其名称所暗示的精确操作：换行。换行符之后要打印的任何字符随后会出现在显示器的下一行。事实上，换行符在概念上与打字机上的回车键非常相似（还记得那些吗？）。

研究程序 2.3 中列出的程序，并在查看输出之前尝试预测结果（可别作弊哦！）。

## 程序 2.3

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSLog (@"Testing...\n.1\n..2\n...3");
    }
    return 0;
}
```

## 程序 2.3 输出

```
Testing...
.1
..2
...3
```

## 显示变量的值

不仅可以用 NSLog 显示简单的短语，还可以显示变量的值和计算结果。程序 2.4 使用 NSLog 例程显示两个数字 50 和 25 相加的结果。

## 程序 2.4

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char *argv[])
{
    @autoreleasepool {
        int sum;

        sum = 50 + 25;
        NSLog (@"The sum of 50 and 25 is %i", sum);
    }

    return 0;
}
```

## 程序 2.4 输出

```
The sum of 50 and 25 is 75
```

在设置好自动释放池后，main 内的第一条程序语句定义了类型为整数的变量 sum。在程序中使用所有程序变量之前，必须先定义它们。变量的定义向 Objective-C 编译器说明程序应如何使用它。编译器需要这些信息来生成正确的指令，以将值存入和读出变量。定义为 int 类型的变量只能用于存储整数值——即没有小数位的值。整数值的示例包括 3、5、–20 和 0。带有小数位的数字，例如 2.14、2.455 和 27.0，称为浮点数，是实数。

整数变量 sum 存储两个整数 50 和 25 相加的结果。我们在定义该变量后故意留空一行，以便在视觉上将例程的变量声明与程序语句分开；这纯粹是一种风格问题。有时在程序中添加一个空行可以使程序更易读。

该程序语句的读法与大多数其他编程语言中的读法相同：

```
sum = 50 + 25;
```

数字 50 被加（由加号指示）到数字 25，结果被存储（由赋值运算符即等号指示）在变量 sum 中。

程序 2.4 中的 NSLog 例程调用现在括号内有两个参数。这些参数由逗号分隔。传递给 NSLog 例程的第一个参数始终是要显示的字符串。不过，除了显示字符串外，你通常还希望显示某些程序变量的值。在这种情况下，你希望在显示这些字符后显示变量 sum 的值：

```
The sum of 50 and 25 is
```

第一个参数内的百分号是 NSLog 函数识别的特殊字符。百分号后紧跟的字符指定在该点要显示的值的类型。在前一个程序中，NSLog 例程将字母 i 识别为表示要显示整数值。

每当 NSLog 例程在字符串中找到 %i 字符时，它会自动显示传递给该例程的下一个参数的值。因为 sum 是传递给 NSLog 的下一个参数，所以它的值会自动显示在“The sum of 50 and 25 is”之后。

现在尝试预测程序 2.5 的输出。

## 程序 2.5

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

int main (int argc, const char *argv[])
{
    @autoreleasepool {
        int value1, value2, sum;

        value1 = 50;
        value2 = 25;
        sum = value1 + value2;

        NSLog (@"The sum of %i and %i is %i", value1, value2, sum);
    }

    return 0;
}
```

## 程序 2.5 输出

```
The sum of 50 and 25 is 75
```

main 内的第二条程序语句定义了名为 value1、value2 和 sum 的三个变量，类型均为 int。该语句也可以等价地用三条独立语句表示，如下所示：

```
int value1;
int value2;
int sum;
```

定义这三个变量后，程序将值 50 赋给变量 value1，然后将值 25 赋给 value2。然后计算这两个变量的和，并将结果赋给变量 sum。

传递给 NSLog 例程的调用现在包含四个参数。再次，第一个参数（通常称为格式字符串）向系统描述如何显示其余参数。value1 的值会紧跟在短语“The sum of”之后显示。同样，value2 和 sum 的值将在格式字符串中 %i 字符出现的下两个位置打印。

## 摘要

阅读本关于 Objective-C 程序开发的入门章节后，你应该对编写 Objective-C 程序所涉及的内容有良好的了解——并且应该能够独立开发一个小程序。在下一章中，你将开始探讨这种强大而灵活的编程语言的一些复杂之处。但首先，尝试一下接下来的练习，以确保你理解本章介绍的概念。

## 练习

- 1. 输入并运行本章介绍的五个程序。将每个程序产生的输出与每个程序后展示的输出进行比较。

- 2. 编写一个程序，显示以下文本：

![](img/5c938370611bc26a999128688b854a97_45_0.png)

在 Objective-C 中，小写字母有区别。
main 是程序执行开始的地方。
开括号和闭括号括住例程中的程序语句。
所有程序语句都必须以分号终止。

- 3. 你预期以下程序的输出是什么？

![](img/5c938370611bc26a999128688b854a97_45_1.png)

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
 @autoreleasepool {
 int i;
 i = 1;
 NSLog (@"Testing...");
 NSLog (@"%i", i);
 NSLog (@"%i", i + 1);
 NSLog (@"%i", i + 2);
 }
 return 0;
}
```

- 4. 编写一个程序，用 87 减去 15 并显示结果，以及一条适当的消息。

- 5. 找出以下程序中的语法错误。然后输入并运行修正后的程序，以确保你已找出所有错误：

![](img/5c938370611bc26a999128688b854a97_45_2.png)

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[]);
{
 @autoreleasepool {
 INT sum;
 /* COMPUTE RESULT //
 sum = 25 + 37 - 19
 /* DISPLAY RESULTS /
 NSLog (@"The answer is %i' sum);
 }
 return 0;
}
```

