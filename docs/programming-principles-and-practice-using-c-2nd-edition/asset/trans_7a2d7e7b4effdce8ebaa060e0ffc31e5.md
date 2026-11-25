
ostream 将类型化对象转换为字符流（字节）：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1202_0.png)

istream 将字符流（字节）转换为类型化对象：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1202_1.png)

iostream 是既可以充当 istream 又可以充当 ostream 的流。图中的缓冲区是“流缓冲区”（streambufs）。如果您需要定义从 iostream 到新设备、文件或内存的映射，请在专家级教程中查找它们。

有三个标准流：

| 标准 I/O 流 | |
|---|---|
| cout | 标准字符输出（通常默认为屏幕） |
| cin | 标准字符输入（通常默认为键盘） |
| cerr | 标准字符错误输出（无缓冲） |

## B.7.1 I/O 流层次结构

istream 可以连接到输入设备（例如键盘）、文件或字符串。同样，ostream 可以连接到输出设备（例如文本窗口）、文件或字符串。I/O 流设施组织在一个类层次结构中：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1203_0.png)

流可以通过构造函数或 open() 调用打开：

| 流类型 | |
|---|---|
| stringstream(m) | 使用模式 m 创建一个空字符串流。 |
| stringstream(s,m) | 创建一个包含字符串 s 的字符串流，使用模式 m。 |
| fstream() | 创建一个用于后续打开的文件流。 |
| fstream(s,m) | 使用模式 m 打开名为 s 的文件，并创建一个引用它的文件流。 |
| fs.open(s,m) | 使用模式 m 打开名为 s 的文件，并使 fs 引用它。 |
| fs.is_open() | fs 是否打开？ |

对于文件流，文件名是 C 风格字符串。您可以以多种模式之一打开文件：

| 流模式 | |
|---|---|
| ios_base::app | 追加（即，添加到文件末尾） |
| ios_base::ate | “在末尾”（打开并定位到末尾） |
| ios_base::binary | 二进制模式 — 注意系统特定的行为 |
| ios_base::in | 用于读取 |
| ios_base::out | 用于写入 |
| ios_base::trunc | 将文件截断为 0 长度 |

在每种情况下，打开文件的确切效果可能取决于操作系统，如果操作系统无法满足以某种方式打开文件的请求，结果将是一个不处于 good() 状态的流。

示例：

```
void my_code(ostream& os); // my code can use any ostream
ostrstream os; // o for "output"
ofstream of("my_file");
if (!of) error("couldn't open 'my_file' for writing");
my_code(os); // use a string
my_code(of); // use a file
```

参见 §11.3。

## B.7.2 错误处理

iostream 可以处于四种状态之一：

| 流状态 | |
|---|---|
| good() | 操作成功。 |
| eof() | 遇到输入末尾（“文件末尾”）。 |
| fail() | 发生了意外情况（例如，我们查找数字却发现了 'x'）。 |
| bad() | 发生了意外且严重的情况（例如，磁盘读取错误）。 |

通过使用 s.exceptions()，程序员可以请求 iostream 在从 good() 转换为另一种状态时抛出异常（参见 §10.6）。

对不处于 good() 状态的流尝试的任何操作都无效；它是一个“空操作”。

iostream 可以用作条件。在这种情况下，如果 iostream 的状态为 good()，则条件为真（成功）。这是读取值流的常见惯例的基础：

```
for (X buf; cin>>buf; ) { // buf is an “input buffer” for holding one value of type X
// ... do something with buf ...
}
// we get here when >> couldn't read another X from cin
```

## B.7.3 输入操作

输入操作位于 <istream> 中，除了读入字符串的操作：那些位于 <string> 中：

| 格式化输入 | |
|---|---|
| in >> x | 根据 x 的类型从 in 读入 x。 |
| getline(in,s) | 从 in 读取一行到字符串 s。 |

除非另有说明，istream 操作返回对其 istream 的引用，以便我们可以“链式”操作，例如 cin >> x >> y;。

| 非格式化输入 | |
|---|---|
| x=in.get() | 从 in 读取一个字符并返回其整数值。 |
| in.get(c) | 从 in 读取一个字符到 c。 |
| in.get(p,n) | 从 in 最多读取 n 个字符到从 p 开始的数组。 |
| in.get(p,n,t) | 从 in 最多读取 n 个字符到从 p 开始的数组；将 t 视为终止符。 |
| in.getline(p,n) | 从 in 最多读取 n 个字符到从 p 开始的数组；从 in 中移除终止符。 |
| in.getline(p,n,t) | 从 in 最多读取 n 个字符到从 p 开始的数组；将 t 视为终止符；从 in 中移除终止符。 |
| in.read(p,n) | 从 in 最多读取 n 个字符到从 p 开始的数组。 |
| x=in.gcount() | x 是 in 上最近一次非格式化输入操作读取的字符数。 |
| in.unget() | 回退流，以便下一个读取的字符与之前读取的相同。 |
| in.putback(x) | 将 x “放回”流中，以便它将是下一个读取的字符。 |

get() 和 getline() 函数在写入 p[0] ... 的字符（如果有）末尾放置 \0。getline() 会在找到终止符（t）时将其从输入中移除，而 get() 不会。read(p,n) 在读取的字符后不会向数组写入 \0。显然，格式化输入运算符比非格式化输入运算符更简单且更不易出错。

## B.7.4 输出操作

输出操作位于 <ostream> 中，除了写出字符串的操作：那些位于 <string> 中：

| 输出操作 | |
|---|---|
| out << x | 根据 x 的类型将 x 写入 out。 |
| out.put(c) | 将字符 c 写入 out。 |
| out.write(p,n) | 将字符 p[0]、p[n-1] 写入 out。 |

除非另有说明，ostream 操作返回对其 ostream 的引用，以便我们可以“链式”操作，例如 cout << x << y；。

## B.7.5 格式化

流 I/O 的格式由对象类型、流状态、区域设置信息（参见 <locale>）和显式操作的组合控制。第 10 章和第 11 章解释了其中的大部分内容。这里，我们只是列出标准操纵符（修改流状态的操作），因为它们提供了修改格式化的最直接方法。

区域设置超出了本书的范围。

## B.7.6 标准操纵符

标准库提供与各种格式状态和状态更改对应的操纵符。标准操纵符定义在 <ios>、<iostream>、<ostream>、<sstream> 和 <iomanip> 中（用于带参数的操纵符）：

| 操纵符 | 描述 |
|---|---|
| s<<boolalpha | 使用 true 和 false 的符号表示形式（输入和输出）。 |
| s<<noboolalpha | s.unsetf(ios_base::boolalpha)。 |
| s<<showbase | 在输出时，八进制前加 0，十六进制前加 0x。 |
| s<<noshowbase | s.unsetf(ios_base::showbase)。 |
| s<<showpoint | 始终显示小数点。 |
| s<<noshowpoint | s.unsetf(ios_base::showpoint)。 |
| s<<showpos | 对正数显示 +。 |
| s<<noshowpos | s.unsetf(ios_base::showpos)。 |
| s>>skipws | 跳过空白字符。 |
| s>>noskipws | s.unsetf(ios_base::skipws)。 |
| s<<uppercase | 在数值输出中使用大写，例如 1.2E10 和 0X1A2，而不是 1.2e10 和 0x1a2。 |
| s<<nouppercase | 使用 x 和 e，而不是 X 和 E。 |
| s<<internal | 在格式化模式中标记的位置填充。 |
| s<<left | 在值之后填充。 |
| s<<right | 在值之前填充。 |
| s<<dec | 整数基数为 10。 |
| s<<hex | 整数基数为 16。 |
| s<<oct | 整数基数为 8。 |
| s<<fixed | 浮点格式 dddd.dd。 |
| s<<scientific | 科学格式 d.ddddEdd。 |
| s<<defaultfloat | 无论哪种格式能提供最精确的浮点输出。 |
| s<<endl | 放入 '\n' 并刷新。 |
| s<<ends | 放入 '\0'。 |
| s<<flush | 刷新流。 |
| s>>ws | 吃掉空白字符。 |
| s<<resetiosflags(f) | 清除标志 f。 |
| s<<setiosflags(f) | 设置标志 f。 |
| s<<setbase(b) | 以基数 b 输出整数。 |
| s<<setfill(c) | 使 c 成为填充字符。 |
| s<<setprecision(n) | 精度为 n 位数字。 |
| s<<setw(n) | 下一个字段宽度为 n 个字符。 |

这些操作中的每一个都返回其第一个（流）操作数 s 的引用。例如：

```
cout << 1234 << 'l' << hex << 1234 << 'l' << oct << 1234 << endl;
```

产生

1234,4d2,2322
