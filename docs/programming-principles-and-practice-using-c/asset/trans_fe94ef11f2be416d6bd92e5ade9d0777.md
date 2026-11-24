

基本上，我们用自己的代码替换了 keep_window_open()。请注意，如果在出错后下一个要读取的字符恰好是 ~，我们仍然会遇到这个问题，但这种情况不太可能发生。

当我们遇到这个问题时，我们编写了一个 keep_window_open() 的版本，它接受一个字符串作为参数，并且只有在提示符后输入该字符串时才关闭窗口，因此更简单的解决方案是：

```
catch (runtime_error& e) {
    cerr << e.what() << '\n';
    keep_window_open("~~");
    return 1;
}
```

下面的示例会导致计算器给出适当的错误消息，然后显示

Please enter ~~ to exit

并且在输入字符串 ~~ 之前不会退出。

计算器从键盘获取输入。这使得测试变得乏味：每次我们做出改进，都必须再次输入大量测试用例，以确保没有弄坏任何东西。如果我们能将测试用例存储在某个地方并用单个命令运行它们，那将好得多。某些操作系统（尤其是 Unix）使得让 cin 从文件读取而无需修改程序变得非常简单，同样可以将 cout 的输出重定向到文件。如果这不方便，我们必须修改程序以使用文件（参见第 10 章）。

现在考虑：

```
1+2; q
```

和

```
1+2 q
```

我们希望两者都打印结果（3）然后退出程序。奇怪的是，

```
1+2 q
```

可以做到，但看起来更整洁的

```
1+2; q
```

却引发 "Primary expected" 错误。我们应该在哪里查找这个错误？当然是在 main() 中，分号和 q 都在那里处理。我们相当匆忙地添加了那些“打印”和“退出”命令，只是为了让计算器工作（§6.6）。现在我们为那种匆忙付出了代价。再考虑一下：

```
double val = 0;
while (cin) {
    cout << " > ";
    Token t = ts.get();
    if (t.kind == 'q') break;
    if (t.kind == ';')
        cout << " = " << val << "\n";
    else
        ts.putback(t);
    val = expression();
}
```

如果我们发现分号，就会立即调用 expression() 而不检查 q。expression 做的第一件事是查找 primary()，而现在它找到了 q。字母 q 不是 primary，因此我们会收到错误消息。所以，我们应该在检查分号后测试 q。顺便，我们觉得有必要稍微简化一下逻辑，因此完整的 main() 如下：

```
int main()
try
{
    while (cin) {
        cout << " > ";
        Token t = ts.get();
        while (t.kind == ';') t = ts.get(); // eat ';'
        if (t.kind == 'q') {
            keep_window_open();
            return 0;
        }
        ts.putback(t);
        cout << " = " << expression() << endl;
    }
    keep_window_open();
    return 0;
}
```

```
catch (exception& e) {
    cerr << e.what() << '\n';
    keep_window_open("~~");
    return 1;
}
catch (...) {
    cerr << "exception \n";
    keep_window_open("~~");
    return 2;
}
```

这提供了相当健壮的错误处理。因此，我们可以开始考虑还可以做些什么来改进计算器。

## 7.4 负数

如果你测试过计算器，你会发现它不能优雅地处理负数。例如，这是一个错误：

```
-1/2
```

我们必须写成

```
(0-1)/2
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_256_0.png)

这不可接受。

在后期调试和测试中发现此类问题很常见。只有现在，我们才有机会看到我们的设计实际上是如何工作的，并获得反馈以完善我们的想法。在规划项目时，明智的做法是尽量保留时间和灵活性，以便从我们在这里学到的教训中受益。所有太多时候，“发布 1.0”在没有必要的完善的情况下就被交付了，因为紧迫的进度或僵化的项目管理策略阻止了对规格的“晚期”更改；“晚期”添加“功能”尤其令人生畏。实际上，当一个程序对其设计者的简单使用已经足够好，但尚未准备好交付时，它在开发序列中并不是“晚期”；而是我们可以从与程序的扎实经验中受益的最早时间。现实的日程安排会考虑到这一点。

在这种情况下，我们基本上需要修改语法以允许一元负号。最简单的更改似乎是在 Primary 中。我们有

- Primary:
- Number
- "(" Expression ")"

我们需要类似的东西：

- Primary:
- Number
- "(" Expression ")"
- "-" Primary
- "+" Primary

我们添加了一元加号，因为 C++ 就是这样做的。当我们有了一元负号，总有人会尝试一元加号，直接实现它比解释它为什么没用更容易。实现 Primary 的代码变为

```
double primary()
{
    Token t = ts.get();
    switch (t.kind) {
    case '(': // handle '( expression )'
    {
        double d = expression();
        t = ts.get();
        if (t.kind != ')') error(") expected");
        return d;
    }
    case '8': // we use '8' to represent a number
        return t.value; // return the number's value
    case '-':
        return - primary();
    case '+':
        return primary();
    default:
        error("primary expected");
    }
}
```

这如此简单，以至于第一次就成功了。

## 7.5 取余：%

当我们最初分析计算器的设计时，我们希望有取余（模运算）运算符：%。但是，它对浮点数未定义，所以我们退让了。现在我们可以再次考虑它。这应该很简单：

- 1. 我们将 % 添加为一个 Token。
- 2. 我们将 double 转换为 int，以便可以在这些 int 上使用 %。

以下是 term() 中添加的代码：

```
case '%':
{
    double d = term();
    int t1 = int(left);
    int t2 = int(d);
    return t1%t2;
}
```

int(d) 是一种显式表示法，用于通过截断（即，丢弃小数点后的所有内容）将 double 转换为 int。不幸的是，它是多余的（参见 §3.9.2），但我们更愿意表明我们知道正在发生转换，也就是说，我们不是不小心且隐式地将 double 转换为 int。这奏效了，因为我们现在对整数操作数得到了正确的结果。例如：

```
> 2%3;
= 0.
> 3%2;
= 1
> 5%3;
= 2
```

我们应该如何处理不是整数的操作数？

```
> 6.7%3.3;
```

的结果应该是什么？

没有真正好的答案，因此我们将禁止对浮点数参数使用 %。我们检查浮点数操作数是否有小数部分，如果有，则给出错误消息。以下是结果 term()：

```
double term()
{
    double left = primary();
    Token t = ts.get();        // get the next token from Token_stream

    while(true) {
        switch (t.kind) {
```

```
case "*":
    left = term();
    t = ts.get();
    break;
case '/':
    {
    double d = term();
    if (d == 0) error("divide by zero");
    left /= d;
    t = ts.get();
    break;
    }
case '%':
    {
    double d = term();
    int i1 = int(left);
    if (i1 != left) error("left-hand operand of % not int");
    int i2 = int(d);
    if (i2 != d) error("right-hand operand of % not int");
    if (i2 == 0) error("%: divide by zero");
    left = i1%i2;
    t = ts.get();
    break;
    }
default:
    ts.putback(t); // put t back into the Token_stream
    return left;
}
}
```

我们在这里使用 != 来检查 double 到 int 的转换是否改变了值。如果没有，一切正常，我们可以使用 %。

确保 % 的 int 操作数的问题是收窄问题（§8.9.2 和 §5.6.4）的一个变体，因此我们可以使用 narrow_cast 来解决它：

```
case '%':
{
    int i1 = narrow_cast<int>(left);
    int i2 = narrow_cast<int>(term());
    if (i2 == 0) error("%: divide by zero");
    left = i1%i2;
    t = ts.get();
    break;
}
```

这当然更短，而且可以说更清晰，但它不能提供同样好的错误消息。

## 7.6 清理代码

我们对代码做了几处更改。我们认为，这些都是改进，但代码开始看起来有点乱了。现在是审查代码的好时机，看看是否可以使其更清晰、更简短，添加和改进注释等。换句话说，在程序达到适合他人接手维护的状态之前，我们就没有完成。除了几乎完全没有注释之外，计算器代码其实并不算糟糕，但让我们做一些清理工作。

### 7.6.1 符号常量

回过头来看，我们发现使用 '8' 来表示包含数值的 Token 很奇怪。用来表示数字 Token 的值是什么其实并不重要，只要该值与表示不同种类 Token 的所有其他值都不同即可。但是，代码看起来有点奇怪，我们不得不在注释中不断提醒自己：

```
case '8':
    return t.value;    // we use '8' to represent a number
case '-':
    return -primary();
```

老实说，我们也犯了一些错误，输入了 '0' 而不是 '8'，因为我们忘记了自己选择使用哪个值。换句话说，在操作 Token 的代码中直接使用 '8' 是粗心的、难以记住的且容易出错的；'8' 是我们在 §4.3.1 中警告过的那些“魔法常量”之一。我们本应该做的是为用来表示数字的常量引入一个符号名称：

```
const char number = '8';    // t.kind==number means that t is a number Token
```

const 修饰符只是告诉编译器，我们正在定义一个不应更改的数字：number='0' 会导致编译器给出错误消息。有了 number 的定义，我们就不必再显式地使用 '8' 了。上面 primary 中的代码片段现在变为：

```
case number:
    return t.value;    // return the number's value
case '-':
    return -primary();
```

