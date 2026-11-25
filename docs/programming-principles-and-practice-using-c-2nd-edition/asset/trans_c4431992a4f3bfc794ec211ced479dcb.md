

为了将输入变量 temp 的作用域限制在循环内，我们使用了 for 语句，而不是 while 语句：

```cpp
double temp;
while (cin>>temp)     // read
    temps.push_back(temp);  // put into vector
// ... temp might be used here
```

和往常一样，for 循环在"前面"就展示了正在发生的事情，因此代码更易于理解，意外错误也更难发生。

一旦将数据放入 vector，我们就可以轻松地对其进行操作。例如，让我们计算平均温度和中位数温度：

```cpp
// compute mean and median temperatures
int main()
{
    vector<double> temps;     // temperatures
    for (double temp; cin>>temp; )  // read into temp
        temps.push_back(temp);  // put temp into vector

    // compute mean temperature:
    double sum = 0;
    for (double x : temps) sum += x;
    cout << "Average temperature: " << sum/temps.size() << '\n';

    // compute median temperature:
    sort(temps);    // sort temperatures
    cout << "Median temperature: " << temps[temps.size()/2] << '\n';
}
```

我们通过将所有元素加到 sum 中，然后用 sum 除以元素个数（即 temps.size()）来计算平均值（均值）：

```cpp
// compute average temperature:
double sum = 0;
for (double x : temps) sum += x;
cout << "Average temperature: " << sum/temps.size() << '\n';
```

注意 += 运算符多么方便。

要计算中位数（即一半数值较低、另一半数值较高的那个值），我们需要对元素进行排序。为此，我们使用标准库 sort 算法的一个变体，即 sort()：

```cpp
// compute median temperature:
sort(temps);    // sort temperatures
cout << "Median temperature: " << temps[temps.size()/2] << "\n";
```

我们将在后面（第 20 章）详细介绍标准库算法。一旦温度被排序，找到中位数就很容易：我们只需选取中间元素，即索引为 temps.size()/2 的元素。如果你想较真（如果你想，那你就开始像程序员一样思考了），你可能会注意到，根据我们上面给出的定义，我们找到的值可能不是中位数。本章末尾的练习 2 旨在解决这个小问题。

## 4.6.4 一个文本示例

我们介绍温度示例并非因为我们对温度特别感兴趣。许多人——例如气象学家、农学家和海洋学家——对温度数据及其基础上的数值（如平均值和中位数）非常感兴趣。然而，我们并不感兴趣。从程序员的角度来看，这个示例有趣之处在于其通用性：vector 及其上的简单操作可以应用于大量场景。可以公平地说，无论你对什么感兴趣，如果需要分析数据，你都会使用 vector（或类似的数据结构；参见第 21 章）。例如，让我们构建一个简单的字典：

```cpp
// simple dictionary: list of sorted words
int main()
{
    vector<string> words;
    for(string temp; cin>>temp; )     // read whitespace-separated words
        words.push_back(temp);        // put into vector
    cout << "Number of words: " << words.size() << "\n";
    sort(words);                      // sort the words
    for (int i = 0; i<words.size(); ++i)
        if (i==0 || words[i-1]!=words[i]) // is this a new word
            cout << words[i] << "\n";
}
```

如果向该程序输入一些单词，它会按顺序输出这些单词且不重复。例如，给定

a man a plan a canal panama

它将输出

a
canal
man
panama
plan

我们如何停止读取字符串输入？换句话说，如何终止输入循环？

```cpp
for (string temp; cin>>temp; ) // read
words.push_back(temp); // put into vector
```

当我们读取数字时（在 §4.6.2 中），我们只需输入一个不是数字的字符。这里不能这样做，因为每个（普通）字符都可以读入字符串。幸运的是，存在一些"非普通"字符。如 §3.5.1 所述，Ctrl+Z 在 Windows 下终止输入流，Ctrl+D 在 Unix 下也是如此。

这个程序的大部分与我们为温度所做的工作非常相似。事实上，我们是通过从"温度程序"复制粘贴来编写"字典程序"的。唯一新的内容是这个测试：

```cpp
if (i==0 || words[i-1]!=words[i]) // is this a new word?
```

如果删除了那个测试，输出将是

a
a
a
canal
man
panama
plan

我们不喜欢重复，因此使用那个测试消除了它。这个测试做什么？它检查我们之前打印的单词是否与即将打印的单词不同（words[i-1]!=words[i]），如果不同，则打印该单词；否则不打印。显然，在即将打印第一个单词时，我们无法谈论之前的单词（i==0），因此我们先测试这一点，并使用 ||（或）运算符将这两个测试组合起来：

```cpp
if (i==0 || words[i-1]!=words[i]) // Is this a new word?
```

请注意，我们可以比较字符串。这里我们使用 !=（不等于）；==（等于）、<（小于）、<=（小于等于）、>（大于）和 >=（大于等于）也适用于字符串。<、> 等运算符使用通常的字典序，因此 "Ape" 排在 "Apple" 之前，而 "Chimpanzee" 排在后面。

## 试试看

编写一个程序，将你不喜欢的单词"哔"掉；也就是说，使用 cin 读取单词，然后在 cout 上再次打印它们。如果一个单词在你定义的几个单词中，则输出 BLEEP 而不是该单词。先从一个"不喜欢的单词"开始，例如

```cpp
string disliked = "Broccoli";
```

当它工作正常后，再添加几个。

## 4.7 语言特性

温度程序和字典程序使用了本章介绍的大部分基本语言特性：迭代（for 语句和 while 语句）、选择（if 语句）、简单算术（++ 和 += 运算符）、比较和逻辑运算符（==、!= 和 || 运算符）、变量以及函数（例如 main()、sort() 和 size()）。此外，我们还使用了标准库设施，例如 vector（元素容器）、cout（输出流）和 sort()（算法）。

如果你数一数，就会发现我们用相当少的特性实际上实现了很多功能。这就是理想状态：每种编程语言特性都存在以表达一个基本概念，我们可以以数量巨大（实际上是无限）的方式组合它们来编写有用的程序。这是一个关键概念：计算机不是具有固定功能的小工具。相反，它是一台我们可以编程来执行任何我们能想到的计算的机器，并且鉴于我们可以将计算机连接到与计算机外部世界交互的小工具上，原则上我们可以让它做任何事情。

## 练习

请逐步完成此练习。不要试图通过跳过步骤来加快速度。每个步骤都要通过输入至少三组值来测试——更多值会更好。

1. 编写一个由 while 循环组成的程序，每次循环读取两个 int 然后打印它们。当输入终止符 '|' 时退出程序。
2. 修改程序，输出较小值是：后跟数字中较小的一个，以及较大值是：后跟较大的一个。
3. 扩展程序，使其仅在两数相等时输出一行“the numbers are equal”。
4. 修改程序，使其使用 doubles 而不是 ints。
5. 修改程序，如果两个数字相差小于 1.0/100，则在输出哪个较大和哪个较小之后，输出“the numbers are almost equal”。
6. 现在修改循环体，使其每次只读取一个 double。定义两个变量来跟踪目前为止看到的最小值和最大值。每次循环时输出输入的值。如果它是目前为止的最小值，则在数字后输出目前为止的最小值。如果它是目前为止的最大值，则在数字后输出目前为止的最大值。
7. 为每个输入的 double 添加一个单位；也就是说，输入诸如 10cm、2.5in、5ft 或 3.33m 之类的值。接受四个单位：cm、m、in、ft。假设换算系数 1m == 100cm、1in == 2.54cm、1ft == 12in。将单位指示符读入字符串。你可以将 12 m（数字和单位之间有空格）视为等同于 12m（没有空格）。
8. 拒绝没有单位或带有"非法"单位表示的值，例如 y、yard、meter、km 和 gallons。
9. 跟踪输入值的总和（以及最小值和最大值）和输入值的数量。当循环结束时，打印最小值、最大值、值的数量和值的总和。请注意，为了保持总和，你必须决定用于该总和的单位；使用米。
10. 将所有输入值（转换为米）保存在 vector 中。最后，输出这些值。
11. 在输出 vector 中的值之前，先对它们进行排序（这样它们就会按递增顺序输出）。

