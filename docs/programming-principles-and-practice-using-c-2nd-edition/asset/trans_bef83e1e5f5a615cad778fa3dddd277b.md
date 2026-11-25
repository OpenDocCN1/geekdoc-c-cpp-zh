
生成的程序将读取原始温度读取文件，并生成一个新文件，其中数据采用 (hour,temperature) 格式。

```
#include "std_lib_facilities.h"

struct Reading {
    int hour;           // a temperature reading
    double temperature; // hour after midnight [0:23]
                        // in Fahrenheit
};

int main()
{
    cout << "Please enter input file name: ";
    string iname;
    cin >> iname;
    ifstream ist (iname);        // ist reads from the file named iname
    if (!ist) error("can't open input file ",iname);

    string oname;
    cout << "Please enter name of output file: ";
    cin >> oname;
    ofstream ost (oname);        // ost writes to a file named oname
    if (!ost) error("can't open output file ",oname);

    vector<Reading> temps;       // store the readings here
    int hour;
    double temperature;
    while (ist >> hour >> temperature) {
        if (hour < 0 || 23 < hour) error("hour out of range");
        temps.push_back(Reading{hour,temperature});
    }

    for (int i=0; i<temps.size(); ++i)
        ost << '"' << temps[i].hour << ',' << temps[i].temperature << "\n";
}
```

## 10.6 I/O 错误处理

处理输入时，我们必须预期会出现错误并加以处理。什么样的错误？如何处理？错误发生是因为人类会犯错（误解指令、输入错误、让猫走过键盘等），因为文件未能满足规范，因为我们（作为程序员）的预期有误，等等。输入错误的可能性是无限的！然而，istream 将所有情况归结为四种可能，称为 *流状态*：

| 流状态 |
|---|
| good() | 操作成功。 |
| eof() | 到达输入末尾（“文件末尾”）。 |
| fail() | 发生了意外情况（例如，我们寻找数字却发现了 'x'）。 |
| bad() | 发生了意外且严重的情况（例如，磁盘读取错误）。 |

不幸的是，fail() 和 bad() 之间的区别并未精确定义，且在为新类型定义 I/O 操作的程序员之间存在不同看法。然而，基本思想很简单：如果输入操作遇到简单的格式错误，它会让流进入 fail() 状态，假设你（我们输入操作的用户）可能能够恢复。如果另一方面，发生了真正糟糕的事情，例如磁盘读取错误，输入操作会让流进入 bad() 状态；假设除了放弃从该流获取数据的尝试之外，你无能为力。处于 bad() 状态的流也是 fail() 状态。这留给我们以下通用逻辑：

```
int i = 0;
cin >> i;
if (!cin) { // We get here only if an input operation failed
    if (cin.bad()) error("cin is bad"); // stream corrupted: let's get out of here!
    if (cin.eof()) {
        // no more input
        // this is often how we want a sequence of input operations to end
    }
    if (cin.fail()) { // stream encountered something unexpected
        cin.clear(); // make ready for more input
        // somehow recover
    }
}
```

!cin 可以读作 "cin 状态不佳" 或 "cin 出了问题" 或 "cin 的状态不佳"。它是 "操作成功" 的反义。请注意处理 fail() 时的 cin.clear()。当流失败时，我们可能能够恢复。为了尝试恢复，我们显式地将流移出 fail() 状态，以便可以再次从中读取字符；clear() 就起这个作用——在 cin.clear() 之后，cin 的状态为 good()。

以下是我们可能使用流状态的示例。考虑如何将一系列整数读入 vector，该系列可能由字符 * 或“文件末尾”（Windows 上的 Ctrl+Z，Unix 上的 Ctrl+D）终止。例如：

- 1 2 3 4 5 *

可以使用如下函数来完成：

```
void fill_vector(istream& ist, vector<int>& v, char terminator)
// read integers from ist into v until we reach eof() or terminator
{
    for (int i; ist >> i; ) v.push_back(i);
    if (ist.eof()) return; // fine: we found the end of file
    if (ist.bad()) error("ist is bad"); // stream corrupted: let’s get out of here!
    if (ist.fail()) { // clean up the mess as best we can and report the problem
        ist.clear(); // clear stream state,
        // so that we can look for terminator
        char c;
        ist >> c; // read a character, hopefully terminator
        if (c == terminator) { // unexpected character
            ist.unget(); // put that character back
            ist.clear(ios_base::failbit); // set the state to fail()
        }
    }
}
```

请注意，当我们没有找到终止符时，仍然返回了。毕竟，我们可能已经收集了一些数据，而 fill_vector() 的调用者可能能够从 fail() 中恢复。由于我们清除了状态以便能够检查字符，因此必须将流状态重新设置为 fail()。我们通过 ist.clear(ios_base::failbit) 来完成这一点。请注意这种可能令人困惑的 clear() 用法：带参数的 clear() 实际上会设置提到的 iostream 状态标志（位），并且（仅）清除未提到的标志。通过将状态设置为 fail()，我们表示遇到了格式错误，而不是更严重的问题。我们使用 unget() 将字符放回 ist 中；fill_vector() 的调用者可能会用到该字符。unget() 函数是 putback (§6.8.2, §B.7.3) 的简化版本，它依赖于流记住它上次生成的字符，因此你无需提及它。

如果你调用了 fill_vector() 并想知道读取是由什么终止的，可以测试 fail() 和 eof()。你也可以捕获运行时抛出的 runtime_error 异常，但人们普遍认为，从处于 bad() 状态的流中获取更多数据不太可能。大多数调用者不会费心。这意味着，在几乎所有情况下，如果我们遇到 bad()，我们想做的唯一事情就是抛出异常。为了方便，我们可以让 istream 为我们这样做：

```
// make ist throw if it goes bad
ist.exceptions(ist.exceptions()|ios_base::badbit);
```

这种表示法可能看起来奇怪，但其效果仅仅是：从该语句开始，如果 ist 进入 bad() 状态，它将抛出标准库异常 ios_base::failure。我们只需在程序中执行一次该 exceptions() 调用。这样就可以简化 ist 上的所有输入循环，忽略 bad()：

```
void fill_vector(istream& ist, vector<int>& v, char terminator)
// read integers from ist into v until we reach eof() or terminator
{
    for (int i; ist >> i;) v.push_back(i);
    if (ist.eof()) return; // fine: we found the end of file
    // not good() and not bad(), ist must be fail()
    ist.clear(); // clear stream state
    char c;
    ist >> c; // read a character, hopefully terminator
    if (c == terminator) { // ouch: not the terminator, so we must fail
        ist.unget(); // maybe my caller can use that character
        ist.clear(ios_base::failbit); // set the state to fail()
    }
}
```

这里和那里出现的 ios_base 是 iostream 的一部分，它保存了诸如 badbit 这样的常量、诸如 failure 这样的异常以及其他有用内容。你使用 :: 运算符来引用它们，例如，ios_base::badbit (§B.7.2)。我们不打算深入探讨 iostream 库；解释所有 iostream 内容可能需要一整门课程。例如，iostream 可以处理不同的字符集，实现不同的缓冲策略，还包含用各种语言格式化货币金额的设施；我们曾收到过关于乌克兰货币格式化的错误报告。如果需要，你可以查阅你需要知道的任何部分；请参阅 Stroustrup 编写的 The C++ Programming Language 和 Langer 编写的 Standard C++ IOStreams and Locales。

你可以像测试 istream 一样测试 ostream 的完全相同的状态：good()、fail()、eof() 和 bad()。然而，对于我们在此编写的程序类型，输出错误比输入错误少得多，因此我们不经常这样做。对于输出设备更有可能不可用、已满，
