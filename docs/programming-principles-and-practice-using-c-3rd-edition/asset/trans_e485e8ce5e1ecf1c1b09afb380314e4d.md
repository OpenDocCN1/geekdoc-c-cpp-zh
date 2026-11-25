

## 3.6.3 数值示例

让我们看一个更现实的例子。通常，我们有一系列值想要读入程序，以便对它们做些什么。这个“做些什么”可能是绘制值的图表、计算平均值和中位数、找到最大元素、对它们排序、将它们与其他数据合并、搜索“有趣”的值、将它们与其他数据比较，等等。我们对数据可能执行的计算范围没有限制，但首先需要将数据放入计算机内存中。下面是将未知（可能很大）的数据量读入计算机的基本技术。作为具体示例，我们选择读入表示温度的浮点数：

```cpp
int main()
{
    // read some temperatures into a vector
    vector<double> temps;        // temperatures
    for (double temp; cin>>temp;) // read into temp
        temps.push_back(temp);   // put temp into vector
    // ... do something ...
}
```

那么，这里发生了什么？首先，我们声明一个 vector 来保存数据：

```cpp
vector<double> temps; // temperatures
```

这里提到了我们期望的输入类型。我们读取并存储双精度浮点数。

接下来是实际的读取循环：

```cpp
for (double temp; cin>>temp;) // read into temp
    temps.push_back(temp);    // put temp into vector
```

我们定义一个类型为 double 的变量 temp 来读取数据。cin>>temp 读取一个 double，并将该 double 压入 vector（放在末尾）。我们之前见过这些单独的操作。这里新的地方在于，我们将输入操作 cin>>temp 用作 for 语句的条件。基本上，如果 cin>>temp 正确读取了一个值，则为 true，否则为 false，因此该 for 语句会读取我们给它的所有 double，直到我们给它其他内容为止。例如，如果你输入

1.2 3.4 5.6 7.8 9.0 |

那么 temps 将获得五个元素 1.2、3.4、5.6、7.8、9.0（按此顺序，例如 temps[0]==1.2）。我们使用字符 "|" 来终止输入——任何不是 double 的内容都可以。在 §9.4 中，我们讨论如何终止输入以及如何处理输入错误。

为了将输入变量 temp 的作用域限制在循环内，我们使用了 for 语句，而不是 while 语句：

```cpp
double temp;
while (cin>>temp)    // read
    temps.push_back(temp); // put into vector
// ... temp might be used here ...
```

和往常一样，for 循环将情况“前置展示”，使代码更易于理解，且意外错误更难发生。

一旦将数据放入 vector，我们就可以轻松地对其进行操作。例如，让我们计算平均温度和中位数：

```cpp
int main()
{   // compute mean and median temperatures
    vector<double> temps;     // temperatures
    for (double temp; cin>>temp; )  // read into temp
        temps.push_back(temp);  // put temp into vector

    // compute mean temperature:
    double sum = 0;
    for (double x : temps)
        sum += x;
    cout << "Average temperature: " << sum/temps.size() << '\n';

    // compute median temperature:     // sort the temperatures
    sort(temps);                      // sort the temperatures
    cout << "Median temperature: " << temps[temps.size()/2] << '\n';
}
```

我们通过将所有元素加入 sum 来计算平均值（均值），然后将 sum 除以元素个数（即 temps.size()）：

```cpp
// compute average temperature:
double sum = 0;
for (double x : temps) sum += x;
cout << "Average temperature: " << sum/temps.size() << '\n';
```

注意 += 运算符多么方便。

要计算中位数（即一半值较低、另一半值较高的那个值），我们需要对元素进行排序。为此，我们使用标准库 sort 算法的一个变体，即 sort()：

```cpp
// compute median temperature:     // sort the temperatures
sort(temps);                      // sort the temperatures
cout << "Median temperature: " << temps[temps.size()/2] << '\n';
```

我们将在后面（第 21 章）详细解释标准库算法。一旦温度被排序，找到中位数就很容易：我们只需选取中间元素，即索引为 temps.size()/2 的元素。如果你想较真（如果你想，那你就开始像程序员一样思考了），你可能会注意到，根据我们上面给出的定义，我们找到的值可能不是中位数。本章末尾的练习 3 旨在解决这个问题。

我们故意在那段代码中留下了一个潜在的更严重问题。你发现了吗？如果我们不输入任何温度值，会发生什么？在这种情况下，一切正常，直到你尝试输出中位数温度。那时，我们试图读取 temps[temps.size()/2]，但 temps.size() 为零，因此没有元素可读！幸运的是，如果你使用执行范围检查的 vector 实现，错误会被捕获并报告。如果你使用我们的 PPP 支持，情况就是如此。在迭代时忘记考虑无元素的情况是一个常见问题；请始终考虑这种可能性。

## 3.6.4 文本示例

我们介绍温度示例并非因为我们特别对温度感兴趣。许多人——例如气象学家、农学家和海洋学家——对温度数据及其基础上的值（如平均值和中位数）非常感兴趣。然而，我们不是。从程序员的角度来看，这个示例有趣的地方在于其通用性：vector 及其上的简单操作可以用于大量应用。可以公平地说，无论你对什么感兴趣，如果你需要分析数据，你就会使用 vector（或类似的数据结构；参见第 15 章）。作为示例，让我们构建一个简单的字典：

```cpp
int main()
{
    // simple dictionary: list of sorted words
    {
    vector<string> words;
    for(string temp; cin>>temp; ) // read whitespace-separated words
        words.push_back(temp); // put into vector
    cout << "Number of words: " << words.size() << "\n";
    ranges::sort(words); // sort the words
    for (int i = 0; i<words.size(); ++i)
        if (i==0 || words[i-1]!=words[i]) // is this a new word?
            cout << words[i] << "\n";
    }
}
```

如果我们向该程序输入一些单词，它会按顺序输出它们，且不重复单词。例如，给定

```
a man a plan a canal panama
it will write
a
a
canal
man
panama
plan
```

我们如何停止读取字符串输入？换句话说，如何终止输入循环？

```cpp
for (string temp; cin>>temp; ) // read
    words.push_back(temp); // put into vector
```

当我们读取数字时（在 §3.6.2 中），我们只需输入一个不是数字的字符。在这里我们不能这样做，因为每个（普通）字符都可以读入字符串。幸运的是，存在“非普通”字符。如在 §2.5.1 中所述，Ctrl+Z 在 Windows 下终止输入流，Ctrl+D 在 Linux 下执行此操作。

该程序的大部分与我们为温度所做的工作非常相似。事实上，我们是通过从“温度程序”剪切粘贴来编写“字典程序”的。唯一新的地方是这个测试

```cpp
if (i==0 || words[i-1]==words[i]) // is this a new word?
```

如果你删除了那个测试，输出将是

```
a
a
a
canal
man
panama
plan
```

我们不喜欢重复，因此使用该测试消除了它。这个测试做什么？它检查我们之前打印的单词是否与即将打印的单词不同（words[i-1]==words[i]），如果是，我们打印该单词；否则，不打印。显然，在即将打印第一个单词时（i==0），我们无法谈论之前的单词，因此我们先测试这一点，并使用 ||（或）运算符将这两个测试组合起来：

```cpp
if (i==0 || words[i-1]==words[i]) // is this a new word?
```

请注意，我们可以比较字符串。这里我们使用 ==（等于）：==（等于）、<（小于）、<=（小于或等于）、>（大于）和 >=（大于或等于）也适用于字符串。<、> 等运算符使用通常的字典序，因此 "Ape" 排在 "Apple" 之前，"Chimpanzees" 也一样。

> 试试看
>
> 编写一个程序，将你不喜欢的单词“哔”掉；也就是说，使用 cin 读取单词，然后在 cout 上再次打印它们。如果一个单词在你定义的几个单词中，则输出 BLEEP 而不是该单词。先从一个“不喜欢的单词”开始，例如
>
> string disliked = "Broccoli";
>
> 当它工作正常后，再添加更多。

## 3.7 语言特性

温度程序和字典程序使用了本章介绍的大部分基本语言特性：迭代（for 语句和 while 语句）、选择（if 语句）、简单算术（++ 和 += 运算符）、比较和逻辑运算符（==、!= 和 || 运算符）、变量以及函数（例如 main()、sort() 和 size()）。此外，我们还使用了标准库设施，例如 vector（元素容器）、cout（输出流）和 sort()（算法）。

如果你数一数，会发现我们用相当少的特性实际上完成了大量工作。这就是理想状态！每种编程语言特性都存在以表达一个基本概念，我们可以以巨大的（真的，无限的）方式组合它们来编写有用的程序。这是一个关键概念：计算机不是具有固定功能的小工具。相反，它是一台我们可以编程来执行任何我们能想到的计算的机器，而且鉴于我们可以将计算机连接到与外部世界交互的小工具上，原则上我们可以让它做任何事情。

