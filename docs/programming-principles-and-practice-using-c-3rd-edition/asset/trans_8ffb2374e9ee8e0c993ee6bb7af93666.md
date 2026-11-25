

```cpp
int main()
{
    cout << "Please enter input file name: ";
    string iname;
    cin >> iname;
    ifstream ist {iname};    // ist reads from the file named iname
    if (!ist) error("can't open input file ",iname);

    string oname;
    cout << "Please enter name of output file: ";
    cin >> oname;
    ofstream ost {oname};    // ost writes to a file named oname
    if (!ost) error("can't open output file ",oname);

    vector<Reading> temps;    // store the readings here
    int hour = -1;
    double temperature = -700;
    while (ist >> hour >> temperature) {
        if (hour < 0 || 23 < hour)
            error("hour out of range");
        temps.push_back(Reading{hour,temperature});
    }

    for (int x : temps)
        ost << "< " << x.hour << ", " << x.temperature << ">\n";
}
```

## 9.4 I/O 错误处理

处理输入时，我们必须预料到错误并妥善处理。什么样的错误？如何处理？错误之所以发生，是因为人会犯错（误解指令、输入错误、让猫走过键盘等），是因为文件未能符合规格，是因为我们（作为程序员）的预期有误，等等。输入错误的可能性是无限的！然而，istream 将所有情况归结为四种可能，称为流状态：

| 流状态 | 含义 |
|---|---|
| good() | 操作成功。 |
| eof() | 遇到输入末尾（“文件结束”，即“eof”）。 |
| fail() | 发生了意外情况（例如，我们在查找数字时却发现了 'x'）。 |
| bad() | 发生了意外且严重的情况（例如，磁盘读取错误）。 |

遗憾的是，fail() 和 bad() 之间的区别并未精确定义，为定义新类型 I/O 操作的程序员们所争议。然而，基本思想很简单：如果输入操作遇到简单的格式错误，它会让流进入 fail() 状态，假设你（我们输入操作的使用者）可能能够恢复。如果，另一方面，发生了真正糟糕的事情，例如磁盘读取错误，输入操作会让流进入 bad() 状态，假设除了放弃从该流获取数据之外，你无能为力。处于 bad() 状态的流也是 fail() 状态。这留给我们以下通用逻辑：

```cpp
int i = 0;
cin >> i;
if (cin) // if cin.bad()
    // we get here only if an input operation failed
    if (cin.bad()) // stream corrupted
        error("cin is bad"); // let's get out of here!
if (cin.eof()) {
    // ... this is often when we want a sequence of input operations to end ...
}
if (cin.fail()) { // stream encountered something unexpected
    cin.clear(); // make ready for more input
    // ... somehow recover ...
}
```

!cin 可以理解为“cin 不是 good 状态”或“cin 出了问题”或“cin 的状态不是 good()”。它是“操作成功”的反义词。请注意处理 fail() 时的 cin.clear()。当流失败时，我们可能能够恢复。为了尝试恢复，我们显式地将流移出 fail() 状态，以便能够再次从中读取字符；clear() 正是这样做的——在 cin.clear() 之后，cin 的状态为 good()。

以下是使用流状态的示例。考虑如何将一系列整数读入 vector，该系列可能由字符 * 或“文件结束”（Windows 上的 Ctrl+Z，Linux 上的 Ctrl+D）终止。例如：

- 1 2 3 4 5 *

这可以使用如下函数来完成：

```cpp
void fill_vector(istream& ist, vector<int>& v, char terminator)
// read integers from ist into v until we reach eof() or terminator
{
    for (int x; ist>>x; ) {
        v.push_back(x);
        if (ist.eof()) // fine: we found the end of file
            return;
        if (ist.bad()) // stream corrupted:
            error("ist is bad"); // let's get out of here!
        if (ist.fail()) { // clear up the mess as best we can and report the problem
            ist.clear(); // clear stream state, so that we can look for terminator
            char c = 0;
            ist >> c; // read a character, hopefully terminator
            if (c != terminator) { // unexpected character
                ist.unget(); // put that character back
                ist.clear(ios::failbit); // set the state to fail()
            }
        }
    }
}
```

请注意，即使未找到终止符，我们仍然返回了。毕竟，我们可能已经收集了一些数据，而 fill_vector() 的调用者可能能够从 fail() 中恢复。由于我们清除了状态以便检查字符，因此必须将流状态重新设置为 fail()。我们通过 ist.clear(ios::failbit) 来实现这一点。这里和那里出现的 ios 是 iostream 的一部分，用于保存 failbit 等常量以及其他用于控制流行为的有用内容。你使用 :: 运算符来引用它们，例如 ios::badbit。带参数使用 clear() 可能会令人困惑：clear() 会设置提到的 iostream 状态标志（位），并清除未提到的标志。

通过将状态设置为 fail()，我们表示遇到了格式错误，而非更严重的问题。我们使用 unget() 将字符放回 ist；fill_vector() 的调用者可能会用到该字符。unget() 函数是 putback()（§5.8）的简化版本，它依赖于流记住最后生成的字符，因此你无需指定该字符。

如果你调用了 fill_vector() 并想知道读取是由什么终止的，可以测试 fail() 和 eof()。你也可以捕获 error() 抛出的 runtime_error 异常，但通常认为从处于 bad() 状态的 istream 获取更多数据不太可能。大多数调用者不会费心。这意味着，在几乎所有情况下，如果我们遇到 bad()，想要做的唯一事情就是抛出异常。为了方便，我们可以让 istream 替我们完成此操作：

```cpp
ist.exceptions(ist.exceptions()|ios::badbit); // make ist throw if it goes bad
```

这种写法可能看起来奇怪，但其效果仅是：从该语句起，如果 ist 进入 bad() 状态，它就会抛出标准库异常 exception::failure。在程序中只需为 istream 执行一次该 exceptions() 调用。这将允许我们通过忽略 bad() 来简化 ist 上的所有输入循环：

```cpp
void fill_vector(istream& ist, vector<int>& v, char terminator)
    // read integers from ist into v until we reach eof() or terminator
{
    for (int x; ist>>x; ) {
        v.push_back(x);
        if (ist.eof()) // fine: we found the end of file
            return;

        // if we get here ist is not good(), bad(), nor eof(), so ist must be fail()
        ist.clear(); // clear stream state
        char c = 0;
        ist >> c; // read a character, hopefully terminator
        if (c != terminator) { // ouch: not the terminator, so we must fail
            ist.unget(); // maybe the caller can use that character
            ist.clear(ios::failbit); // set the state to fail()
        }
    }
}
```

有时，我们不想在本地尝试从格式错误中恢复。那么，我们可以要求流在 fail() 时也抛出异常：

```cpp
ist.exceptions(ist.exceptions()|ios::badbit|ios::failbit); // throw on any failure
```

如果想要一个非常简洁的 fill_vector()，还可以省略对终止符的检查，得到简单而明显的循环：

```cpp
void fill_vector(istream& ist, vector<int>& v)
// read integers from ist into v until we reach eof()
{
    for (int x; ist>>x; )
        v.push_back(x);
}
```

对于输出设备很可能不可用、已满或损坏的程序，我们可以在每次输出操作后进行测试，就像在每次输入操作后测试一样。`ostream` 具有与 `istream` 完全相同的状态：`good()`、`fail()`、`eof()` 和 `bad()`。然而，对于输出，我们通常可以通过让 `bad()` 和 `fail()` 抛出异常来简化代码。

## 9.5 读取单个值

因此，我们知道如何读取以文件结束或终止符结尾的一系列值。我们会在后续展示更多示例，但先来看看一个广受欢迎的想法：反复询问一个值，直到输入一个可接受的值为止。这个示例将让我们审视几种常见的设计选择。我们将通过一系列针对“如何从用户那里获取可接受值”这一简单问题的替代方案来讨论这些替代方案。我们从一个令人不快的混乱的明显“初步尝试”开始，经过一系列改进版本。我们的基本假设是，我们正在处理交互式输入，即人类正在输入内容并阅读程序的消息。让我们要求输入一个 1 到 10（包含）之间的整数：

```cpp
int get10()
{
    cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
    int n = 0;
    while (cin>>n) { // read
        if (1<=n && n<=10) // check range
            return n;
        cout << "Sorry " << n << " is not in the [1:10] range; please try again\n";
    }
}
```

这很丑陋，但它“勉强能用”。为什么它只能“勉强能用”？如果用户仔细输入整数，它就能工作。如果用户打字不佳，按了 `r` 而不是 `6`（在许多键盘上，`t` 就在 `6` 下方），程序会在不改变 `n` 值的情况下退出循环，因此 `n` 将具有超出范围的值。我们不会称之为高质量代码。一个爱开玩笑的人（或一个勤奋的测试人员）也可能从键盘发送文件结束。同样，我们会在 `n` 超出范围的情况下退出循环。换句话说，为了获得健壮的读取，我们必须处理三个问题：

- [1] 用户输入超出范围的值
- [2] 未获取任何值（文件结束）
- [3] 用户输入了错误类型的内容（这里，不是整数）

在这三种情况下，我们想要做什么？这往往是编写程序时的问题：我们到底想要什么？在这里，针对这三种错误，我们各有三种替代方案：

