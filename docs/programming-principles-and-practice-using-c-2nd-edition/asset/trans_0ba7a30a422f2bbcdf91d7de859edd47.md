

## 10.7 读取单个值

所以，我们知道如何读取一系列以文件结束或终止符结尾的值。我们会在后续展示更多示例，但先来看看一个非常流行的想法：反复要求输入一个值，直到输入一个可接受的值为止。这个示例将使我们能够审视几种常见的设计选择。我们将通过一系列针对“如何从用户那里获取一个可接受值”这一简单问题的替代方案来讨论这些替代方案。我们从一个令人不快的混乱的明显“第一次尝试”开始，并经过一系列改进版本。我们的基本假设是，我们正在处理交互式输入，即人类正在输入内容并读取程序的消息。让我们要求输入 1 到 10（包含）范围内的整数：

```cpp
cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
int n = 0;
while (cin >> n) {        // read
    if (1 <= n && n <= 10) break;   // check range
    cout << "Sorry\n";
    cout << "n is not in the [1:10] range; please try again\n";
}
// ... use n here
```

这相当丑陋，但它“勉强能工作”。如果你不喜欢使用 break（§A.6），你可以将读取和范围检查合并：

```cpp
cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
int n = 0;
while (cin >> n && !(1 <= n && n <= 10))   // read and check range
    cout << "Sorry\n";
    cout << "n is not in the [1:10] range; please try again\n";
// ... use n here
```

然而，这只是表面的修改。为什么它只“勉强能工作”？如果用户仔细输入整数，它就能工作。如果用户打字不熟练，按了 t 而不是 6（在大多数键盘上，t 就在 6 下方），程序将在不改变 n 值的情况下退出循环，因此 n 将有一个超出范围的值。我们不会称之为高质量的代码。一个爱开玩笑的人（或一个勤奋的测试人员）也可能从键盘发送一个“文件结束”（Windows 机器上的 Ctrl+Z 和 Unix 机器上的 Ctrl+D）。同样，我们将在 n 超出范围的情况下退出循环。换句话说，为了获得健壮的读取，我们必须处理三个问题：

- 1. 用户输入超出范围的值
- 2. 没有获取到值（文件结束）
- 3. 用户输入了错误类型的内容（这里，不是整数）

在这三种情况下，我们想做什么？这通常是编写程序时的问题：我们到底想要什么？在这里，对于这三种错误，我们各有三种替代方案：

- 1. 在执行读取的代码中处理问题。
- 2. 抛出异常，让其他人处理问题（可能会终止程序）。
- 3. 忽略问题。

碰巧的是，这三种是处理错误条件的非常常见的替代方案。因此，这是我们必须对错误进行思考的一个好例子。

很诱人地说第三种替代方案（忽略问题）总是不可接受的，但那会显得居高临下。如果我正在为自己编写一个简单的程序，我可以随心所欲，包括忽略错误检查，可能会导致糟糕的后果。然而，对于我编写后可能想要使用超过几个小时的程序，留下这样的错误可能很愚蠢，如果我想与任何人共享该程序，我就不应该在代码的错误检查中留下这样的漏洞。请注意，我们在这里故意使用第一人称单数；“我们”会产生误导。即使只有两个人参与，我们也不认为替代方案 3 是可接受的。

在替代方案 1 和 2 之间的选择是真实的；也就是说，在给定的程序中，选择任何一方都可能有充分的理由。首先我们注意到，在大多数程序中，没有本地且优雅的方法来处理键盘前用户没有输入的情况：输入流关闭后，要求用户输入数字也没什么意义。我们可以重新打开 cin（使用 cin.clear()），但用户不太可能意外关闭了该流（你怎么会意外按下 Ctrl+Z 呢？）。如果程序想要一个整数却发现“文件结束”，那么试图读取整数的程序部分通常必须放弃，并希望程序的其他部分能够处理；也就是说，我们请求用户输入的代码必须抛出异常。这意味着，选择不在于抛出异常和本地处理问题之间，而在于我们应该本地处理哪些问题（如果有的话）。

### 10.7.1 将问题分解为可管理的部分

让我们尝试在本地处理超出范围的输入和错误类型的输入：

```cpp
cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
int n = 0;
while (true) {
    cin >> n;
    if (cin) { // we got an integer; now check it
        if (1 <= n && n <= 10) break;
        cout << "Sorry " << n << " is not in the [1:10] range; please try again\n";
    }
    else if (cin.fail()) { // we found something that wasn't an integer
        cin.clear(); // set the state back to good()
        // we want to look at the characters
        cout << "Sorry, that was not a number; please try again\n";
        for (char ch; cin >> ch && !isdigit(ch); ) { // throw away non-digits
            /* nothing */ ;
        }
        if (!cin) error("no input"); // we didn't find a digit: give up
        cin.unget(); // put the digit back, so that we can read the number
    }
    else {
        error("no input"); // eof or bad: give up
    }
}
// if we get here n is in [1:10]
```

这很混乱，而且相当啰嗦。事实上，它混乱到我们无法推荐人们每次需要从用户那里获取整数时都编写这样的代码。另一方面，我们确实需要处理潜在的错误，因为人们确实会犯错，那么我们能做什么呢？代码之所以混乱，是因为处理多个不同关注点的代码全都混在一起了：

- 读取值
- 提示用户输入
- 写入错误消息
- 跳过“坏”的输入字符
- 将输入与范围进行测试

使代码更清晰的方法通常是将逻辑上不同的关注点分离到单独的函数中。例如，我们可以分离出在看到“坏”（即意外）字符后恢复的代码：

```cpp
void skip_to_int()
{
    if (cin.fail()) { // we found something that wasn't an integer
        cin.clear(); // we'd like to look at the characters
        for (char ch; cin >> ch; ) { // throw away non-digits
            if (isdigit(ch) || ch == '-') {
                cin.unget(); // put the digit back,
                return; // so that we can read the number
            }
        }
    }
    error("no input"); // eof or bad: give up
}
```

有了 skip_to_int()“实用函数”，我们可以编写

```cpp
cout << "Please enter an integer in the range 1 to 10 (inclusive):\n";
int n = 0;
while (true) {
    if (cin >> n) { // we got an integer; now check it
        if (1 <= n && n <= 10) break;
        cout << "Sorry " << n
             << " is not in the [1:10] range; please try again\n";
    } else {
        cout << "Sorry, that was not a number; please try again\n";
        skip_to_int();
    }
}
// if we get here n is in [1:10]
```

这段代码更好，但在程序中多次使用时仍然太长、太混乱。除非经过（过多的）测试，否则我们永远无法始终如一地正确编写它。

我们真正想要什么操作？一个合理的答案是“一个读取 int（任何 int）的函数，以及另一个读取给定范围内 int 的函数”：

```cpp
int get_int(); // read an int from cin
int get_int(int low, int high); // read an int in [low:high] from cin
```

如果我们有这些函数，至少可以简单且正确地使用它们。它们并不难编写：

```cpp
int get_int()
{
    int n = 0;
    while (true) {
        if (cin >> n) return n;
        cout << "Sorry, that was not a number; please try again\n";
        skip_to_int();
    }
}
```

基本上，get_int() 固执地继续读取，直到找到可以解释为整数的数字。如果我们想退出 get_int()，必须提供一个整数或文件结束（文件结束会导致 get_int() 抛出异常）。

使用这个通用的 get_int()，我们可以编写带范围检查的 get_int()：

```cpp
int get_int(int low, int high)
{
    cout << "Please enter an integer in the range "
         << low << " to " << high << " (inclusive):\n";

    while (true) {
        int n = get_int();
        if (low <= n && n <= high) return n;
        cout << "Sorry "
             << n << " is not in the [" << low << ':' << high
             << "] range; please try again\n";
    }
}
```

这个 get_int() 和另一个一样固执。它不断从非范围的 get_int() 获取 int，直到获取的 int 在预期范围内。

我们现在可以像这样可靠地读取整数：

```cpp
int n = get_int(1, 10);
cout << "n: " << n << "\n";

int m = get_int(2, 300);
cout << "m: " << m << "\n";
```

不过，如果你想在 get_int() 真的无法为我们读取数字的（可能很少见）情况下获得不错的错误消息，请不要忘记在某个地方捕获异常。

### 10.7.2 将对话与函数分离

get_int() 函数仍然将读取与向用户写入消息混在一起。这对于简单的程序可能已经足够，但在大型程序中，我们可能希望更改写给用户的消息。我们可能希望这样调用 get_int()：

