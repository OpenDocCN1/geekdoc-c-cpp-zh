

if (previous == current) // check if the word is the same as last
cout << "repeated word: " << current << '\n';

然后我们需要为下一个单词做好再次执行此操作的准备。我们通过将当前单词复制到 previous 来实现这一点：

```
previous = current;
```

只要我们能开始，这就能处理所有情况。对于第一个单词（没有可比较的 previous 单词）我们该怎么办？这个问题通过 previous 的定义来解决：

```
string previous; // previous word; initialized to ""
```

空字符串不是单词。因此，第一次执行 while 语句时，测试

```
if (previous == current)
```

失败（正如我们所期望的那样）。

理解程序流程的一种方法是“扮演计算机”，即逐行跟踪程序，执行其指定的操作。只需在一张纸上画出方框，并将它们的值写入其中。按照程序指定的方式更改存储的值。

**尝试一下**
亲自使用一张纸执行此程序。使用输入 The cat cat jumped。即使是经验丰富的程序员也会使用这种技术来可视化小段代码的操作，这些代码以某种方式似乎并不完全明显。

**尝试一下**
让“重复单词检测程序”运行起来。用句子 She she laughed “he he he!” because what he did did not look very very good good 来测试它。有多少个重复单词？为什么？这里使用的单词定义是什么？重复单词的定义是什么？（例如，She she 算重复吗？）

## 2.5.2 复合赋值运算符

递增变量（即向其加 1）在程序中非常常见，因此 C++ 为其提供了特殊语法。例如：

```
++counter
```

表示

```
counter = counter + 1
```

基于变量当前值更改其值的其他常见方式有很多。例如，我们可能希望向其加 7、减去 9，或将其乘以 2。C++ 也直接支持此类操作。例如：

```
a += 7; // means a = a+7
b -= 9; // means b = b-9
c *= 2; // means c = c*2
```

一般来说，对于任何二元运算符 oper，a oper= b 表示 a = a oper b。作为开端，该规则为我们提供了运算符 +=、-=、*=、/= 和 %=。这提供了一种令人愉悦的紧凑表示法，直接反映了我们的想法。例如，在许多应用领域中，== 和 /= 被称为“缩放”。

## 2.5.3 示例：查找重复单词

考虑上面检测重复相邻单词的示例。我们可以通过给出重复单词在序列中的位置来改进它。该想法的一个简单变体只是计算单词并输出重复单词的计数：

```
int main()
{
    int number_of_words = 0;
    string previous;     // previous word; initialized to ""
    string current;
    while (cin>>current) {
        ++number_of_words;     // increase word count
        if (previous == current)
            cout << "word number " << number_of_words << " repeated: " << current << '\n';
        previous = current;
    }
}
```

我们将单词计数器从 0 开始。每次看到一个单词，我们就递增该计数器：

```
++number_of_words;
```

这样，第一个单词变为编号 1，下一个变为编号 2，依此类推。我们也可以通过以下方式完成同样的事情：

```
number_of_words += 1;
```

甚至

```
number_of_words = number_of_words+1;
```

但 ++number_of_words 更短，并直接表达了递增的概念。

注意此程序与 §2.5.1 中的程序有多么相似。显然，我们只是取了 §2.5.1 中的程序并稍作修改以服务于我们的新目的。这是一种非常常见的技术：当我们需要解决问题时，我们会寻找类似的问题，并对该问题的解决方案进行适当修改来使用。除非真的不得已，否则不要从头开始。使用程序的先前版本作为修改基础通常可以节省大量时间，并且我们可以从原始程序中投入的大量努力中受益。

## 2.6 名称

我们为变量命名，以便记住它们并从程序的其他部分引用它们。在 C++ 中，什么可以是名称？在 C++ 程序中，名称以字母开头，且仅包含字母、数字和下划线。例如：

- x
- number_of_elements
- Fourier_transform
- z2
- Polygon

以下不是名称：

```
2x          // a name must start with a letter
time@to@market  // @ is not a letter, digit, or underscore
Start menu     // space is not a letter, digit, or underscore
```

当我们说“不是名称”时，我们的意思是 C++ 编译器不会将其作为名称接受。如果你阅读系统代码或机器生成的代码，可能会看到以下划线开头的名称，例如 __foo。永远不要自己编写这些名称；此类名称保留给实现和系统实体。通过避免以下划线开头，你永远不会发现你的名称与实现生成的某个名称冲突。

名称区分大小写；即，大写和小写字母是不同的，因此 x 和 X 是不同的名称。

这个小程序至少有四个错误：

```
import std;
int Main() {
    STRING s = "Goodbye, cruel world!";
    cOut << S << '\n';
}
```

通常定义仅在字符大小写上不同的名称不是个好主意，例如 one 和 One；这不会让编译器困惑，但很容易让程序员困惑。

> **尝试一下**
> 编译“Goodbye, cruel world!”程序并检查错误消息。编译器找到了所有错误吗？它指出了什么问题？编译器是否困惑并诊断出超过四个错误？逐个删除错误，从词法上第一个开始，看看错误消息如何变化（并改进）。

C++ 语言将许多名称保留为关键字，例如 if、else、class、int 和 module。你可以在网上找到完整列表（例如，cppreference.com）。你不能使用这些名称来命名变量、类型、函数等。例如：

```
int if = 7;    // error: if is a keyword
```

你可以使用标准库中的设施名称，例如 string，作为你自己的变量，但你不应该。如果你将来想使用标准库，重用如此常见的名称会造成麻烦：

```
int string = 7;    // this will lead to trouble
```

为变量、函数、类型等选择名称时，请选择有意义的名称；即，选择有助于人们理解你程序的名称。即使是你自己，如果在程序中到处都是像 x1、x2、s3 和 p7 这样“易于输入”的名称，也会难以理解程序应该做什么。缩写和首字母缩略词可能会让人困惑，因此请谨慎使用。这些首字母缩略词在我们编写时显而易见，但我们预计你至少会对其中一个感到困惑：

```
mtbf TLA myw NBV
```

我们预计几个月后，我们也会对至少一个感到困惑。

短名称，例如 x 和 i，在按惯例使用时是有意义的；即，x 应该是局部变量或参数（参见 §3.5 和 §7.4），而 i 应该是循环索引（§3.4.2.3）。

不要使用过长的名称；它们难以输入，会使行太长而无法在屏幕上显示，并且难以快速阅读。这些可能没问题：

```
partial_sum element_count stable_partition
```

这些可能太长了：

```
the_number_of_elements remaining_free_slots_in_symbol_table
```

我们的“内部风格”是使用下划线分隔标识符中的单词，例如 element_count，而不是诸如 elementCount 和 ElementCount 之类的替代方案。我们从不使用全大写字母的名称，例如 ALL_CAPITAL_LETTERS，因为这通常保留给宏（PPP2,§27.8），我们避免使用宏。我们为定义的类型使用首字母大写，例如 Square 和 Graph。C++ 语言和标准库不使用首字母大写风格，因此是 int 而不是 Int，string 而不是 String。因此，我们的约定有助于最大限度地减少我们的类型与标准类型之间的混淆。

避免使用容易误输入、误读或混淆的名称。例如：

```
Name names namesName foo 100 fl f1 fl fi
```

字符 0（零）、o（小写 O）、O（大写 o）、1（一）、I（大写 i）和 l（小写 L）特别容易引起麻烦。

## 2.7 类型和对象

类型概念是 C++ 和大多数其他编程语言的核心。让我们更仔细、更技术性地看一下类型：

- 类型定义一组可能的值和一组操作（针对对象）。
- 对象是保存给定类型值的一些内存。
- 值是根据类型解释的内存中的一组位。
- 变量是命名对象。
- 声明是为对象赋予名称和类型的语句。
- 定义是为对象分配内存的声明。

非正式地，我们将对象视为一个可以放入给定类型值的盒子。int 盒子可以容纳整数，例如 7、42 和 –399。string 盒子可以容纳字符串值，例如

