

```
int strength = get_int(1,10, "enter strength", "Not in range, try again");
cout << "strength: " << strength << '\n';
int altitude = get_int(0,50000,
    "Please enter altitude in feet",
    "Not in range, please try again");
cout << "altitude: " << altitude << " above sea level\n";
```

我们可以这样实现：

```
int get_int(int low, int high, const string& greeting, const string& sorry)
{
    cout << greeting << ": [" << low << ',' << high << "]\n";
    while (true) {
        int n = get_int();
        if (low <= n && n<=high) return n;
        cout << sorry << ": [" << low << ',' << high << "]\n";
    }
}
```

很难组合任意消息，因此我们对消息进行了“样式化”。这通常是可以接受的，而组合真正灵活的消息（例如支持许多自然语言所需的消息，如阿拉伯语、孟加拉语、中文、丹麦语、英语和法语），并非新手的任务。

请注意，我们的解决方案仍然不完整：不带范围的 get_int() 仍然会“喋喋不休”。这里更深层的观点是，我们在程序多个部分使用的“实用函数”不应将消息“硬编码”在其中。此外，旨在在许多程序中使用的库函数根本不应该向用户写入内容——毕竟，库编写者可能甚至不知道运行该库的程序是在有人观看的机器上使用的。这就是我们的 error() 函数不只是写入错误消息（§5.6.3）的原因之一；通常，我们不知道写到哪里。

## 10.8 用户定义的输出运算符

为给定类型定义输出运算符 << 通常很简单。主要的设计问题是，不同的人可能偏好不同的输出格式，因此很难就单一格式达成一致。然而，即使没有一种输出格式适用于所有场景，为用户定义的类型定义 << 通常也是个好主意。这样，我们至少可以在调试和早期开发中轻松地输出该类型的对象。之后，我们可以提供一个更复杂的 <<，允许用户提供格式信息。此外，如果我们希望输出与 << 提供的不同，可以直接绕过 <<，按我们在应用程序中喜欢的方式输出用户定义类型的各个部分。

下面是来自 §9.8 的 Date 的一个简单输出运算符，它只需在括号中以逗号分隔打印年、月、日：

```
ostream& operator<<(ostream& os, const Date& d)
{
    return os << '(' << d.year()
            << ',' << int(d.month())
            << ',' << d.day() << ')';
}
```

这将把 2004 年 8 月 30 日打印为 (2004,8,30)。这种简单的元素列表表示法是我们通常用于只有少数成员的类型的方式，除非我们有更好的想法或更具体的需求。

在 §9.6 中，我们提到用户定义的运算符是通过调用其函数来处理的。这里可以看到一个示例，说明如何做到这一点。给定 Date 的 << 定义，

```
cout << d1;
```

其中 d1 是 Date 类型，其含义是调用

```
operator<<(cout,d1);
```

请注意，operator<<() 将 ostream& 作为其第一个参数，并将其作为返回值再次返回。输出流正是以这种方式传递，以便你可以“链式”输出操作。例如，我们可以这样输出两个日期：

```
cout << d1 << d2;
```

这将通过先解析第一个 <<，然后解析第二个 << 来处理：

```
cout << d1 << d2;   // means operator<<(cout,d1) << d2;
             // means operator<<(operator<<(cout,d1),d2);
```

也就是说，先将 d1 输出到 cout，然后将 d2 输出到第一个输出操作产生的输出流。事实上，我们可以使用这三种变体中的任何一种来输出 d1 和 d2。不过，我们知道哪一种更易读。

## 10.9 用户定义的输入运算符

为给定类型和输入格式定义输入运算符 >> 基本上是一个错误处理练习。因此，这可能相当棘手。

下面是来自 §9.8 的 Date 的一个简单输入运算符，它将读取由上面定义的 operator << 写入的日期：

```
istream& operator>>(istream& is, Date& dd)
{
    int y, m, d;
    char ch1, ch2, ch3, ch4;
    is >> ch1 >> y >> ch2 >> m >> ch3 >> d >> ch4;
    if (!is) return is;
    if (ch1!='(' || ch2!=',' || ch3!=',' || ch4!=')') { // oops: format error
        is.clear(ios_base::failbit);
        return is;
    }
    dd = Date(y,Month(m),d); // update dd
    return is;
}
```

这个 >> 将读取类似 (2004,8,20) 的项，并尝试从这三个整数构造一个 Date。一如既往，输入比输出更难处理。输入可能出错的地方——而且经常确实会出错——比输出多得多。

如果这个 >> 没有找到 ( integer , integer , integer ) 格式的内容，它会将流留在不良状态（fail、eof 或 bad），并保持目标 Date 不变。clear() 成员函数用于设置 istream 的状态。显然，ios_base::failbit 将流置于 fail() 状态。读取失败时保持目标 Date 不变是理想的做法；这往往能产生更整洁的代码。理想情况下，operator>>() 不应消耗（丢弃）任何未使用的字符，但在这种情况下这太困难了：在我们发现格式错误之前，可能已经读取了大量字符。例如，考虑 (2004, 8, 30)。只有当我们看到最后的 ) 时，才知道我们遇到了格式错误，而且通常不能依赖于回退许多字符。一个字符的 unget() 是普遍保证的全部内容。如果这个 operator>>() 读取了一个无效的 Date，例如 (2004,8,32)，Date 的构造函数将抛出异常，这将使我们退出这个 operator>>()。

## 10.10 标准输入循环

在 §10.5 中，我们了解了如何读写文件。然而，那是在我们更仔细地研究错误（§10.6）之前，因此输入循环简单地假设我们可以从文件开头读取到文件末尾。这可以是一个合理的假设，因为我们通常会应用单独的检查来确保文件有效。然而，我们通常希望在读取过程中检查读取操作。下面是一种通用策略，假设 ist 是一个 istream：

```
for (My_type var; ist>>var; ) {   // read until end of file
    // maybe check that var is valid
    // do something with var
}

// we can rarely recover from bad; don't try unless you really have to:
if (ist.bad()) error("bad input stream");
if (ist.fail()) {   // was it an acceptable terminator?
}
// carry on: we found end of file
```

也就是说，我们将一系列值读入变量，当无法再读取任何值时，我们检查流状态以了解原因。与 §10.6 中一样，我们可以通过让 istream 在出错时抛出 failure 类型的异常来稍微改进这一点。这样就省去了不断检查的麻烦：

```
// somewhere: make ist throw an exception if it goes bad:
ist.exceptions(ist.exceptions()|ios_base::badbit);
```

我们也可以决定将一个字符指定为终止符：

```
for (My_type var; ist>>var; ) {   // read until end of file
    // maybe check that var is valid
    // do something with var
}

if (ist.fail()) {   // use "|" as terminator and/or separator
    ist.clear();
    char ch;
    if ((ist>>ch && ch=='|')) error("bad termination of input");
}
// carry on: we found end of file or a terminator
```

如果我们不想接受终止符——也就是说，只接受文件末尾作为结束——我们只需删除 error() 调用前的测试。然而，当读取带有嵌套结构的文件时，终止符非常有用，例如包含每日读数的月度读数文件，其中又包含每小时读数，等等，因此我们将继续考虑终止字符的可能性。

不幸的是，那段代码仍然有点混乱。特别是，如果我们读取很多文件，重复终止符测试会很乏味。我们可以编写一个函数来处理这个问题：

```
// somewhere: make ist throw if it goes bad:
ist.exceptions(ist.exceptions()|ios_base::badbit);

void end_of_loop(istream& ist, char term, const string& message)
{
    if (ist.fail()) {       // use term as terminator and/or separator
        ist.clear();
        char ch;
        if (ist>>ch && ch==term) return;    // all is fine
        error(message);
    }
}
```

这将输入循环简化为

```
for (My_Type var; is>>var; ) {      // read until end of file
    // maybe check that var is valid
    // ... do something with var ...
}
end_of_loop(ist,"bad termination of file");   // test if we can continue
// carry on: we found end of file or a terminator
```

end_of_loop() 只有在流处于 fail() 状态时才会执行操作。我们认为这对于许多目的来说已经足够简单且足够通用。

## 10.11 读取结构化文件

让我们尝试用这个“标准循环”来举一个具体的例子。一如既往，我们将使用示例来说明广泛适用的设计和编程技术。假设你有一个温度读数文件，其结构如下：

- 文件保存年份（包含月份读数）。
- 年份以 { 开头，后跟一个表示年份的整数，例如 1900，并以 } 结尾。

