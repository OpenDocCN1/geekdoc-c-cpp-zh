

default:
    return left;
} } }

我们为什么要将处理 / 的语句放入一个块中？（§3.4.2.2，花括号 "{ }" 之间）。编译器坚持要求这样做。如果你想在 switch 语句的一个 case 中定义和初始化变量，必须将它们放在一个块内。

## 5.5.4 原始表达式

原始表达式的语法规则也很简单：

```
Primary:
Number
"(" Expression ")"
```

实现它的代码有点混乱，因为语法错误的机会更多：

```
double primary()
{
    Token t = get_token();
    switch (t.kind) {
    case '(': // handle "( expression )"
    {
    double d = expression();
    t = get_token();
    if (t.kind != ')')
    error("')' expected");
    return d;
    }
    case '8': // we use '8' to represent a number
    return t.value; // return the number's value
    default:
    error("primary expected");
    }
    }
```

与 expression() 和 term() 相比，基本没有什么新内容。我们使用相同的语言原语、相同的处理 Token 的方式以及相同的编程技术。

## 5.6 尝试第一个版本

要运行这些计算器函数，我们需要实现 get_token() 并提供一个 main()。main() 非常简单：我们只需不断调用 expression() 并打印其结果：

```
int main()
try {
    while (cin)
        cout << expression() << '\n';
}
catch (exception& e) {
    cerr << e.what() << '\n';
    return 1;
}
catch (...) {
    cerr << "exception\n";
    return 2;
}
```

错误处理是常见的“样板代码”（§4.6.3）。我们将 get_token() 实现的描述推迟到 §5.8，先测试这个计算器的第一个版本。

### 试试看

这个计算器程序的第一个版本（包括 get_token()）可作为文件 calculator00.cpp 获得。让它运行起来并试用一下。

毫不奇怪，这个计算器的第一个版本并不完全像我们预期的那样工作。于是我们耸耸肩，问：“为什么不是？”或者更确切地说：“那么，它为什么是这样工作的？”以及：“它做了什么？”输入一个 2 并回车。无响应。再试一个回车，看看它是否在睡觉。仍然无响应。输入一个 3 并回车。无响应！输入一个 4 并回车。它回答 2！现在屏幕看起来像这样：

```
+   2
+   3
+   4
+   2
```

我们继续输入 5+6。程序响应一个 5，因此屏幕看起来像这样：

```
+   2
+   3
+   4
+   2
+   5+6
+   5
```

除非你以前编程过，否则你很可能非常困惑！事实上，即使是经验丰富的程序员也可能会困惑。这里发生了什么？此时，你试图退出程序。怎么做呢？我们“忘记”编写退出命令，但错误会导致程序退出，所以你输入一个 x，程序打印 Bad token 并退出。终于，有东西按计划工作了！

然而，我们忘记区分屏幕上的输入和输出。在尝试解决主要谜题之前，让我们先修复输出，以便更好地看到我们在做什么。暂时添加一个 = 来指示输出即可：

```
while (cin)
cout << "=" << expression() << "\n"; // version 2: '=' added
```

现在，输入与之前完全相同的字符序列，我们得到

```
2
3
4
=2
5+6
=5
x
Bad token
```

奇怪！试着弄清楚程序做了什么。我们试了另外几个例子，但让我们只看这个。这是一个谜题：

- 程序在第一个 2 和 3 以及回车后为什么没有响应？
- 我们输入 4 后，程序为什么没有响应 2，而是响应了 4？
- 5+6 之后，程序为什么回答 5，而不是 11？

从这样神秘的结果出发，有许多可能的处理方式。我们将在下一章中检查其中一些，但在这里，让我们先思考一下。程序可能在做错误的算术吗？这不太可能；计算机擅长算术。考虑当我们输入时会发生什么：

```
1 2 3 4 5+6 7+8 9 10 11 12
```

并回车。我们得到

```
1 2 3 4 5+6 7+8 9 10 11 12
=1
=4
=6
=8
=10
```

呃？没有 2 或 3。为什么是 4 而不是 9（即 4+5）？为什么是 6 而不是 13（即 6+7）？仔细看：程序输出每第三个标记！也许程序在不求值的情况下“吃掉”了我们的一些输入？确实如此。考虑 expression()：

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token(); // get the next token
    while (true) {
        switch (t.kind) {
        case '+': // evaluate Term and add
            left += term();
            t = get_token();
            break;
        case '-':
            left -= term();    // evaluate Term and subtract
            t = get_token();
            break;
        default:
            return left;       // finally: no more + or -: return the answer
        }
    }
}
```

当 get_token() 返回的 Token 不是 + 或 – 时，我们就返回。我们不使用那个 Token，也不将其存储在任何地方供其他函数稍后使用。这不聪明。在甚至不确定输入是什么的情况下就丢弃输入，不可能是个好主意。快速查看显示 term() 有完全相同的问题。这解释了为什么我们的计算器每使用一个标记就吃掉两个标记。

让我们修改 expression()，使其不再“吃掉”标记。当程序不需要下一个标记 (t) 时，我们应该把它放在哪里？我们可以想出许多复杂的方案，但让我们直接得出显而易见的答案（一旦你看到它，就显而易见）：那个标记将由某个正在从输入读取标记的其他函数使用，所以让我们把标记放回输入流，以便其他函数可以再次读取它！实际上，你可以将字符放回 istream，但那不是我们真正想要的。我们想要处理标记，而不是操纵字符。我们想要一个处理标记的输入流，并且你可以将已经读取的标记放回其中。

所以，假设我们有一个标记流——一个名为 ts 的 Token_stream。再假设 Token_stream 有一个名为 get() 的成员函数，用于返回下一个标记，还有一个名为 putback(t) 的成员函数，用于将标记放回流中。我们将在了解如何使用它之后，在 §5.8 中实现这个 Token_stream。有了 Token_stream，我们可以重写 expression()，使其将不使用的标记放回 Token_stream：

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = ts.get();      // get the next Token from the Token stream
    while (true) {
        switch (t.kind) {
        case '+':
            left += term();    // evaluate Term and add
            t = ts.get();
            break;
        case '-':
            left -= term();    // evaluate Term and subtract
            t = ts.get();
            break;
        default:
            ts.putback(t); // put t back into the token stream
            return left; // finally: no more + or -; return the answer
        }
    }
}
```

此外，我们必须对 term() 做出相同的更改：

```
double term()
{
    double left = primary();
    Token t = ts.get(); // get the next Token from the Token stream
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = ts.get();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = ts.get();
            break;
            }
        default:
            ts.putback(t); // put t back into the Token stream
            return left;
        }
    }
}
```

对于我们的最后一个解析器函数 primary()，我们只需将 get_token() 改为 ts.get()；primary() 使用它读取的每个标记。

这里使用的解析器风格称为递归下降，在工业规模上非常流行，因为它能产生简洁的代码并提供良好的错误消息。

## 5.7 尝试第二个版本

那么，我们准备好测试第二个版本了。这个计算器程序的第二个版本（包括 Token_stream）可作为文件 calculator01.cpp 获得。让它运行起来并试用一下。输入一个 2 并回车。无响应。再试一个回车，看看它是否在睡觉。仍然无响应。输入一个 3 并回车，它回答 2。尝试 2+2 并回车，它回答 3。现在你的屏幕看起来像这样：

