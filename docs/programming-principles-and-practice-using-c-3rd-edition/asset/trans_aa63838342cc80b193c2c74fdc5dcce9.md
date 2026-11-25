
对于 istream，缓冲区对用户来说可能非常明显。当你使用一个附加到键盘上的 istream 时，你输入的内容会留在缓冲区中，直到你按下 Enter（回车/换行）键，并且你可以使用擦除（Backspace）键“改变主意”（直到你按下 Enter）。

输出的主要用途之一是生成供人类阅读的数据。想想电子邮件、学术文章、网页、账单记录、商业报告、联系人列表、目录、设备状态读出等。因此，ostreams 提供了许多用于格式化文本以适应各种偏好的功能。同样，大量输入是由人类编写的，或者被格式化以便于人类阅读。因此，istreams 提供了用于读取 ostreams 产生的那种输出的功能。我们将在 §9.10 中讨论格式化。与输入相关的大部分复杂性都与如何处理错误有关。为了能够提供更现实的示例，我们将首先讨论 iostream 错误模型如何与数据文件相关联。

## 9.3 文件

我们通常拥有的数据远多于计算机主内存所能容纳的量，因此我们将大部分数据存储在磁盘或其他大容量存储设备上。此类设备还具有理想的特性，即断电后数据不会消失——数据是持久的。在最基本的层面上，一个文件只是从 0 开始编号的字节序列：

![](img/6af7720f6819df1efc73b9c641320024_266_0.png)

文件具有一种格式；也就是说，它有一组规则来确定字节的含义。例如，如果我们有一个文本文件，前 4 个字节将是前四个字符。另一方面，如果我们有一个使用整数二进制表示的文件，那些完全相同的前 4 个字节将被视为第一个整数的（二进制）表示。格式对磁盘上的文件所起的作用，与类型对主内存中的对象所起的作用相同。只有（且仅当）我们知道文件的格式时，才能理解文件中的位。

对于文件，ostream 将主内存中的对象转换为字节流并将其写入磁盘。istream 则正好相反；也就是说，它从磁盘获取字节流并从中组合对象：

![](img/6af7720f6819df1efc73b9c641320024_266_1.png)

大多数时候，我们假设这些“磁盘上的字节”实际上是我们常用字符集中的字符。情况并非总是如此，但凭借这一假设我们可以走得很远，其他表示形式也不难处理。我们也谈论仿佛所有文件都位于某种永久存储上（即旋转磁存储或固态存储）。同样，情况并非总是如此（想想远程存储的文件），但在这种编程层面上，实际存储并无区别。这是文件和流抽象的优点之一。

要读取文件，我们必须
- 知道其名称
- 打开它（用于读取）
- 读取字符
- 关闭它（虽然这通常是隐式完成的）

要写入文件，我们必须
- 为其命名
- 打开它（用于写入）或创建一个同名的新文件
- 写出我们的对象
- 关闭它（虽然这通常是隐式完成的）

我们已经了解读写的基础知识，因为附加到文件上的 `ostream` 与我们迄今所做的 `cout` 表现完全相同，而附加到文件上的 `istream` 与我们迄今所做的 `cin` 表现完全相同。我们将在 PPP2.§11.3.3 中介绍仅适用于文件的操作，但目前我们只需了解如何打开文件，然后专注于适用于所有 `istream` 和所有 `iostream` 的操作和技术。

### 9.3.1 打开文件

如果要从文件读取或写入文件，必须专门为该文件打开一个流。`ifstream` 是用于从文件读取的 `istream`，`ofstream` 是用于写入文件的 `ostream`，而 `fstream` 是可同时用于读取和写入的 `iostream`。在使用文件流之前，必须将其附加到文件。例如：

```
cout << "Please enter input file name: ";
string iname;
cin >> iname;
ifstream ist (iname);    // ist is an input stream for the file named name
if (!ist) error("can't open input file ",iname);
```

使用名称字符串定义 `istream` 会以读取方式打开同名文件。对 `ist` 的测试会检查文件是否已正确打开。之后，我们可以像从任何其他 `istream` 读取一样从文件中读取。例如，假设输入运算符 `>>` 已为类型 `Point` 定义，我们可以编写

```
vector<Point> points;
for (Point p; ist>>p; )
    points.push_back(p);
```

对文件的输出由 `ofstream` 以类似方式处理。例如：

```
cout << "Please enter name of output file: ";
string oname;
cin >> oname;
ofstream ost (oname);    // ost is an output stream for a file named oname
if (!ost) error("can't open output file ",oname);
```

使用名称字符串定义 `ofstream` 会以写入方式打开同名文件。对 ost 的测试会检查文件是否已正确打开。之后，我们可以像向任何其他 ostream 写入一样向文件写入。例如：

```
for (Point p: points)
    ost << "(" << p.x << "," << p.y << ")\n";
```

当文件流离开作用域时，其关联的文件会被关闭。当文件关闭时，其关联的缓冲区会被“刷新”；也就是说，缓冲区中的字符会被写入文件。

通常最好在程序早期打开文件，在进行任何严肃计算之前。毕竟，做大量工作却发现无法完成，因为没有地方写入结果，那是一种浪费。

将文件打开作为 ostream 或 istream 创建的一部分是隐式的，这很理想，文件流在作用域退出时会隐式关闭其文件；参见 §15.5。例如：

```
void fill_from_file(vector<Point>& points, string& name)
{
    ifstream ist (name);        // open file for reading
    if (!ist) error("can't open input file ",name);
    // ... use ist
    // the file is implicitly closed when we leave the function
}
```

打开流后别忘了对其进行测试。

你也可以使用显式的 open() 和 close() 操作。例如：

```
ifstream ifs;
ifs.open(name,ios::in);    // open file named name for reading
...
ifs.close();               // close file
```

然而，这很冗长。此外，依赖作用域来控制文件何时打开，可以最大限度地减少有人在文件打开之前或关闭之后尝试使用它的可能性。

你为什么要显式使用 open() 或 close() 呢？偶尔，与文件的连接的生命周期无法方便地由作用域限制，所以你不得不这样做。但这种情况足够罕见，我们在这里无需担心。更关键的是，你会在由那些使用不具备 iostream（以及 C++ 标准库的其余部分，§18.4.2）所使用的作用域惯例的语言和库风格的人编写的代码中发现这种用法。

### 9.3.2 读取和写入文件

考虑一下如何从文件中读取一组测量结果并在内存中表示它们。这些可能是气象站的温度读数：

```
0 60.7
1 60.6
2 60.3
3 59.22
...
```

此数据文件包含一系列 (hour,temperature) 对。小时编号为 0 到 23，温度以华氏度为单位。不假设任何进一步的格式；也就是说，文件不包含任何特殊标题信息（例如读数位置）、值的单位、标点符号（例如每对值周围的括号）或终止指示符。这是最简单的情况。

我们可以使用 Reading 类型来表示温度读数：

```
struct Reading { // a temperature reading
    int hour; // hour after midnight [0:23]
    double temperature; // in Fahrenheit
};
```

鉴于此，我们可以这样读取：

```
vector<Reading> temps; // store the readings here
int hour;
double temperature;
while (ist >> hour >> temperature) {
    if (hour < 0 || 23 < hour)
        error("hour out of range");
    temps.push_back(Reading{hour,temperature});
}
```

这是一个典型的输入循环。名为 ist 的 istream 可以是前一节所示的输入流（ifstream）、标准输入流（cin）的别名，或任何其他类型的 istream。对于这样的代码，istream 从何处获取数据并不重要。我们的程序关心的只是 ist 是一个 istream 并且数据具有预期的格式。下一节将探讨如何检测输入数据中的错误以及在检测到格式错误后可以采取什么措施这一有趣的问题。

写入文件通常比从文件读取更简单。同样，一旦流被初始化，我们就不需要知道它确切是什么类型的流。特别是，我们可以像使用任何其他 ostream 一样使用上一节中的输出文件流（ost）。例如，我们可能希望将读数输出为每对值都带有括号的形式：

```
for (Reading x : temps)
    ost << "(" << x.hour << "," << x.temperature << ")\n";
```

生成的程序将读取原始温度读数文件，并生成一个以 (hour,temperature) 格式存储数据的新文件。

由于文件流在离开作用域时会自动关闭其文件，完整的程序变为

```
struct Reading { // a temperature reading
    int hour; // hour after midnight [0:23]
    double temperature; // in Fahrenheit
};
```
