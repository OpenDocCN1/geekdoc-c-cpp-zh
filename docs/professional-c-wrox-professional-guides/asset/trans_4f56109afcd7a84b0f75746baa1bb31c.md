

在条件上下文中，如果流可用于进一步读取，则结果为 true。遇到错误或到达文件末尾都会导致流评估为 false。实现此功能所需的转换操作的底层细节在第 18 章中解释。同一函数的以下版本更加简洁：

![](img/54b594caaf7430c479dc1b5dd490a4e6_586_0.png)

```cpp
string readName(istream& inStream)
{
    string name;
    char next;
    while(inStream.get(next)) {
        name += next;
    }
    return name;
}
```

代码片段来自 GetGet.cpp

## unget()

对于大多数用途，将输入流视为单向滑道是正确的思考方式。数据沿着滑道落入变量中。unget() 方法以一种方式打破了此模型，允许你将数据推回滑道上方。

调用 unget() 会导致流回退一个位置，本质上是将先前读取的字符放回流中。你可以使用 fail() 方法查看 unget() 是否成功。例如，如果当前位置位于流的开头，unget() 可能会失败。

本章前面看到的 getReservationData() 函数不允许输入包含空白字符的姓名。以下代码使用 unget() 来允许姓名中包含空白字符。该代码逐字符读取并检查字符是否为数字。如果字符不是数字，则将其添加到 guestName。如果是数字，则使用 unget() 将字符放回流中，停止循环，并使用 >> 运算符输入一个整数 partySize。noskipws 的含义将在“输入操纵符”一节中稍后讨论。

![](img/54b594caaf7430c479dc1b5dd490a4e6_586_1.png)

```cpp
void getReservationData()
{
    string guestName;
    int partySize = 0;
    // Read letters until we find a non-letter
    char ch;
    cin >> noskipws;
    while (cin >> ch) {
        if (isdigit(ch)) {
            cin.unget();
            if (cin.fail())
                cout << "unget() failed" << endl;
            break;
        }
        guestName += ch;
    }
    // Read partySize
    cin >> partySize;
    cout << "Thank you " << guestName
         << " 's party of " << partySize << endl;
    if (partySize > 10) {
        cout << "An extra gratuity will apply." << endl;
    }
}
```

代码片段来自 Unget\Unget.cpp

## putback()

putback() 与 unget() 类似，允许你在输入流中向后移动一个字符。区别在于 putback() 方法将要放回流中的字符作为参数：

```cpp
char ch1;
cin >> ch1;
cin.putback(ch1);
// ch1 will be the next character read off the stream.
```

## peek()

peek() 方法允许你预览如果调用 get() *将会* 返回的下一个值。也许有点过分地延续滑道比喻，你可以将其视为向上查看滑道，而无需值真正落下。

peek() 非常适合任何需要在读取值之前先查看的情况。例如，以下代码实现了允许姓名中包含空白字符的 getReservationData() 函数，但使用 peek() 而不是 unget()：

![](img/54b594caaf7430c479dc1b5dd490a4e6_587_0.png)

```cpp
void getReservationData() {
    string guestName;
    int partySize = 0;
    // Read letters until we find a non-letter
    char ch;
    cin >> noskipws;
    while (true) {
        // peek at next character
        ch = cin.peek();
        if (!cin.good()) {
            break;
        }
        if (isdigit(ch)) {
            // next character will be a digit, so stop the loop
            break;
        }
        // next character will be a non-digit, so read it
        cin >> ch;
        guestName += ch;
    }
    // Read partySize
    cin >> partySize;
    cout << "Thank you " << guestName
         << ", party of " << partySize << endl;
    if (partySize > 10) {
        cout << "An extra gratuity will apply." << endl;
    }
}
```

代码片段来自 PeekPeek.cpp

## getline()

从输入流中获取单行数据非常常见，因此存在一个方法来为你完成此操作。`getline()` 方法将一行数据填充到字符缓冲区中，最多达到指定大小。指定大小包括 `\0` 字符。因此，以下代码将从 `cin` 读取最多 `kBufferSize-1` 个字符，或直到读取到换行序列：

```cpp
char buffer[kBufferSize];
cin.getline(buffer, kBufferSize);
```

代码片段来自 Getline\Getline.cpp

调用 `getline()` 时，它会从输入流中读取一行，包括换行序列。但是，换行字符或字符不会出现在字符串中。请注意，换行序列取决于平台。例如，它可以是 `\r\n`、`\n` 或 `\n\r`。

`get()` 有一种形式执行与 `getline()` 相同的操作，但它将换行序列留在输入流中。

还有一个名为 `getline()` 的函数可用于 C++ 字符串。它定义在 `<string>` 头文件中，位于 `std` 命名空间。它将流引用、`string` 引用和可选分隔符作为参数：

```cpp
string myString;
std::getline(cin, myString);
```

代码片段来自 Getline\Getline.cpp

## 处理输入错误

输入流具有多种方法来检测异常情况。与输入流相关的大多数错误条件发生在没有可读取数据时。例如，可能已到达流的末尾（即使对于非文件流，也称为 _文件末尾_）。查询输入流状态的最常见方式是在条件中访问它。例如，只要 `cin` 保持良好状态，以下循环将继续循环：

```cpp
while (cin) { ... }
```

你可以同时输入数据：

```cpp
while (cin >> ch) { ... }
```

你还可以调用 `good()` 方法，就像在输出流上一样。还有一个 `eof()` 方法，如果流已到达末尾，则返回 `true`。

你还应该养成在读取数据后检查流状态的习惯，以便从错误输入中恢复。

以下程序展示了从流中读取数据并处理错误的常见模式。该程序从标准输入读取数字，并在到达文件末尾时显示它们的和。请注意，在命令行环境中，文件末尾由用户输入特定字符指示。在 Unix 和 Linux 中，它是 Control+D；在 Windows 中，它是 Control+Z。确切字符取决于操作系统，因此你需要知道你的操作系统要求什么：

![](img/54b594caaf7430c479dc1b5dd490a4e6_589_0.png)

```cpp
cout << "Enter numbers on separate lines to add. *"
     << "Use Control+D to finish (Control+Z in Windows)." << endl;
int sum = 0;
if (!(cin.good())) {
    cerr << "Standard input is in a bad state!" << endl;
    return 1;
}
int number;
while (true) {
    cin >> number;
    if (cin.good()) {
        sum += number;
    } else if (cin.eof()) {
        break; // Reached end of file
    } else {
        // Error!
        cin.clear(); // Clear the error state.
        string badToken; // Consume the bad input.
        cin >> badToken;
        cerr << "WARNING: Bad input encountered: " << badToken << endl;
    }
}
cout << "The sum is " << sum << endl;
```

代码片段来自 ErrorCheck\ErrorCheck.cpp

## 输入操纵符

以下列表中描述的内置输入操纵符可以发送到输入流，以自定义读取数据的方式。

- **boolalpha** 和 **noboolalpha**。如果使用 `boolalpha`，字符串 `false` 将被解释为布尔值 `false`；任何其他内容都将被视为布尔值 `true`。如果设置了 `noboolalpha`，0 将被解释为 `false`，任何其他内容均视为 `true`。默认值为 `noboolalpha`。
- **hex**、 **oct** 和 **dec**。分别以十六进制、八进制和十进制读取数字。
- **skipws** 和 **noskipws**。告诉流在标记化时是跳过空白字符，还是将空白字符读取为其自身标记。

