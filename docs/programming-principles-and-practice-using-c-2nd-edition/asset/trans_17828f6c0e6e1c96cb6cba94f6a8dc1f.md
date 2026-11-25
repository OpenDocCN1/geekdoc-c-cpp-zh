

同样，Token_stream::get() 中识别数字的代码变为

```cpp
case '1':
case '2': case '3': case '4':
case '5': case '6': case '7': case '8': case '9':
    { cin.putback(ch);     // put digit back into the input stream
        double val;
        cin >> val;        // read a floating-point number
        return Token(number,val);
    }
```

我们可以考虑为所有标记使用符号名称，但这似乎有些大材小用。毕竟，'(' 和 '+' 作为 ( 和 + 的表示法，已经是再直观不过的了。浏览所有标记，只有分号 ';' 用于 "print"（或“终止表达式”）以及 'q' 用于 "quit" 似乎是任意的。为什么不用 'p' 和 'e' 呢？在较大的程序中，这种晦涩且任意的表示法迟早会成为问题的根源，因此我们引入

```cpp
const char quit = 'q';     // t.kind==quit means that t is a quit Token
const char print = ';';    // t.kind==print means that t is a print Token
```

现在我们可以这样写 main() 的循环：

```cpp
while (cin) {
    try {
    Token t = ts.get();
    while (t.kind == print) t=ts.get();
    if (t.kind == quit) {
        keep_window_open();
        return 0;
    }
    ts.putback(t);
    cout << "= " << expression() << '\n';
}
```

为 "print" 和 "quit" 引入符号名称使代码更易读。此外，这也不会鼓励阅读 main() 的人对 "print" 和 "quit" 在输入中的表示做出假设。例如，如果我们决定将 "quit" 的表示改为 'e'（代表 "exit"），也不足为奇。这样现在 main() 无需任何更改。

现在字符串 "q" 和 "=" 显得格外突出。为什么代码中会有这些“神奇”的字面量？新程序员阅读 main() 时又如何能猜到它们的用途？我们也许应该加个注释？加注释可能是个好主意，但引入符号名称更有效：

```cpp
const string prompt = "> ";
const string result = "= ";   // It used to indicate that what follows is a result
```

如果我们想更改提示符或结果指示符，只需修改这些 const 即可。循环现在变为

```cpp
while (cin) {
    cout << prompt;
    Token t = ts.get();
    while ((t.kind == print) t=ts.get());
    if (t.kind == quit) {
        keep_window_open();
        return 0;
    }
    ts.putback(t);
    cout << result << expression() << '\n';
}
```

## 7.6.2 函数的使用

函数应反映程序的结构，函数名称应标识代码中逻辑上分离的部分。基本上，到目前为止，我们的程序在这方面做得相当好：expression()、term() 和 primary() 直接反映了我们对表达式语法的理解，而 get() 处理输入和标记识别。不过，查看 main() 时，我们会发现它做了两件逻辑上分离的事情：

- 1. main() 提供通用的“脚手架”：启动程序、结束程序，并处理“致命”错误。
- 2. main() 处理计算循环。

理想情况下，一个函数应执行单一的逻辑动作（§4.5.1）。让 main() 同时执行这两个动作会模糊程序的结构。显而易见的解决方案是将计算循环封装为一个独立的函数 calculate()：

```cpp
void calculate()   // It expression evaluation loop
{
    while (cin) {
        cout << prompt;
        Token t = ts.get();
        while ((t.kind == print) t=ts.get());   // It first discard all "prints"
        if (t.kind == quit) return;
        ts.putback(t);
        cout << result << expression() << "\n";
    }
}
```

```cpp
int main()
try {
    calculate();
    keep_window_open(); // cope with Windows console mode
    return 0;
}
catch (runtime_error& e) {
    cerr << e.what() << "\n";
    keep_window_open("~~");
    return 1;
}
catch (...) {
    cerr << "exception\n";
    keep_window_open("~~");
    return 2;
}
```

这更直接地反映了结构，因此也更易于理解。

## 7.6.3 代码布局

浏览代码以寻找丑陋的代码，我们发现

```cpp
switch (ch) {
case 'q': case ';': case '%': case '(': case ')': case '+': case '-': case '*': case '/':
    return Token(ch); // let each character represent itself
}
```

在添加 'q'、';' 和 '%' 之前，这还不算太糟，但现在它开始变得晦涩难懂。难以阅读的代码是 bug 更容易藏匿的地方。没错，这里潜伏着一个潜在的 bug！为每个 case 使用一行并添加几条注释会有所帮助。因此，Token_stream::get() 变为

```cpp
Token Token_stream::get()
{ // read characters from cin and compose a Token
    if (full) { // check if we already have a Token ready
        full = false;
        return buffer;
    }

    char ch;
    cin >> ch; // note that >> skips whitespace (space, newline, tab, etc.)

    switch (ch) {
    case quit:
    case print:
    case '(':
    case ')':
    case '+':
    case '-':
    case '*':
    case '/':
    case '%':
    case '=':
        return Token(ch); // let each character represent itself
    case '.': // a floating-point-literal can start with a dot
    case '0': case '1': case '2': case '3': case '4':
    case '5': case '6': case '7': case '8': case '9': // numeric literal
    { cin.putback(ch); // put digit back into the input stream
        double val;
        cin >> val; // read a floating-point number
        return Token(number,val);
    }
    default:
        error("Bad token");
    }
}
```

当然，我们也可以为每个数字 case 单独一行，但这似乎并没有带来任何清晰度。此外，这样做会妨碍 get() 在屏幕上一次性完整显示。我们的理想是每个函数都能在屏幕上完整显示；bug 一个明显的藏匿之处就在于那些由于水平或垂直方向超出屏幕范围而看不见的代码。代码布局很重要。

还要注意，我们将普通的 'q' 改为了符号名称 quit。这不仅提高了可读性，而且如果为 quit 选择的值与另一个标记名称冲突，还能保证在编译时报错。

清理代码时，我们可能会意外地引入错误。清理后务必重新测试程序。更好的做法是，在每组小改进后进行一些测试，这样如果出了问题，你仍能准确回忆起自己做了什么。请记住：早期且频繁地测试。

## 7.6.4 注释

我们在编写过程中添加了一些注释。良好的注释是编写代码的重要组成部分。我们在编程的热情中往往会忘记注释。当你回头清理代码时，这是检查程序各个部分、查看最初编写的注释是否

- 1. 仍然有效（你可能在写注释之后修改了代码）
- 2. 对读者来说足够充分（通常并不充分）
- 3. 不会过于冗长以至于分散对代码的注意力

为了强调最后一点：最好用代码表达的内容就应该用代码表达。避免编写那些对懂编程语言的人来说已经非常清楚的内容的注释。例如：

```cpp
x = b+c; // Add b and c and assign the result to x
```

你会在本书中找到这样的注释，但仅当我们试图解释你可能尚不熟悉的语言特性时才会这样做。

注释用于代码表达不佳的地方。一个例子是意图：代码说明它做什么，而不是说明它原本打算做什么（§5.9.1）。查看计算器代码。这里缺少了一些东西：函数展示了我们如何处理表达式和标记，但除了代码之外，没有任何指示表明我们原本希望表达式和标记是什么。语法是一个很好的候选内容，可以放在注释或计算器的某些文档中。

```
/*
   Simple calculator

   Revision history:

   Revised by Bjarne Stroustrup November 2013
   Revised by Bjarne Stroustrup May 2007
   Revised by Bjarne Stroustrup August 2006
   Revised by Bjarne Stroustrup August 2004
   Originally written by Bjarne Stroustrup
   (bs@cs.tamu.edu) Spring 2004.

   This program implements a basic expression calculator.
   Input from cin; output to cout.
   The grammar for input is:
```
