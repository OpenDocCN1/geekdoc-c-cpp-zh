

看起来不错。它几乎只是语法的平凡转录。其实很简单：先读取一个表达式，然后看它后面是否跟着 + 或 -，如果是，就读取一个项。

不幸的是，这说不通。我们怎么知道表达式在哪里结束，以便查找 + 或 - 呢？事实上，我们的程序是从左到右读取的，无法向前窥视来查看是否有 + 即将出现。事实上，这个 expression() 永远无法越过其第一行：expression() 开始时调用 expression()，而 expression() 开始时又调用 expression()，如此“永远”下去。这被称为无限递归，实际上在计算机内存耗尽、无法保存“永无止境”的 expression() 调用序列后不久就会终止。递归一词用于描述函数调用自身时发生的情况。并非所有递归都是无限的，递归是一种非常有用的编程技术（参见 §7.4.8）。

## 5.5.2.2 表达式：第二次尝试

那我们该怎么办？每个项都是表达式，但并非每个表达式都是项；也就是说，我们可以先查找一个项，只有在找到 + 或 - 时才去查找一个完整的表达式。例如：

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token();   // get the next token
    switch (t.kind) {        // see which kind of token that is
    case '+':
        return left + expression();  // read and evaluate an Expression, then do an add
    case '-':
        return left - expression();  // read and evaluate an Expression, then do a subtraction
    default:
        return left;             // return the value of the Term
    }
}
```

这实际上——多少有点——可行。我们在完成的程序中尝试过，它能解析我们给它的每一个正确表达式（而非非法表达式）。它甚至能正确求值大多数表达式。例如，1+2 被读作一个项（值为 1），后跟 +，再后跟一个值为 2 的表达式，结果为 3。同样，1+2+3 结果为 6。

我们可以花很长时间讨论什么有效，但长话短说：1-2-3 呢？这个表达式会将 1 读作一个项，然后继续将 2-3 读作一个表达式（由项 2 后跟表达式 3 组成）。然后它将用 1 减去 2-3 的值。换句话说，它将求值 1-(2-3)。(2-3) 的值为 -1，因此 1-(2-3) 的值为 0。然而，我们从小学（甚至更早）就学过，1-2-3 表示 (1-2)-3，因此其值为 -4（负四）。

于是我们得到了一个非常漂亮的程序，但它就是做不对事。这很危险。尤其危险的是，它在许多情况下都能给出正确答案。例如，1+2+3 给出了正确答案（6），因为 1+(2+3) 等于 (1+2)+3。

从编程角度来看，我们根本上做错了什么？每当发现错误时，我们都应该问自己这个问题。这样我们或许就能避免一遍又一遍地犯同样的错误。

根本上，我们只是看了看代码然后猜测。这很少够好！我们必须理解代码在做什么，并且能够解释为什么它做对了。

分析我们的错误通常也是找到正确解决方案的最佳方式。我们在这里所做的是定义 expression() 先查找一个项，然后，如果该项后面跟着 + 或 -，就去查找一个表达式。我们的代码实际上实现了略有不同的语法：

```
Expression:
Term
Term "+" Expression    // addition
Term "-" Expression    // subtraction
```

与我们期望的语法的区别正好在于，我们希望 1-2-3 是表达式 1-2 后跟 - 再后跟项 3，但这里得到的是项 1 后跟 - 再后跟表达式 2-3。也就是说，我们希望 1-2-3 表示 (1-2)-3，但我们得到了 1-(2-3)。

是的，调试可能枯燥、棘手且耗时，但在此例中，我们实际上是在梳理你在小学学过并学会轻松应用的规则。问题在于，我们必须将规则教给计算机——而计算机的学习速度远不如你。

我们本可以定义 1-2-3 表示 1-(2-3) 而非 (1-2)-3，从而完全避免这次讨论。通常，最棘手的编程问题出现在我们必须匹配那些在我们开始使用计算机很久之前就由人类为人类建立的惯例规则时。

## 5.5.2.3 表达式：第三次幸运

那么，现在怎么办？再看一遍语法（§5.5.2 中的正确语法）：任何表达式都以一个项开始，而这样的项后面可以跟着 + 或 -。因此，我们必须查找一个项，看它后面是否跟着 + 或 -，并不断这样做，直到不再有加号或减号。例如：

```
double expression() {
    double left = term();        // read and evaluate a Term
    Token t = get_token();       // get the next token
    while (t.kind=='+' || t.kind=='-') {    // look for a + or a -
        if (t.kind == '+')        // evaluate Term and add
            left += term();
        else
            left -= term();       // evaluate Term and subtract
        t = get_token();
    }
    return left;                 // finally: no more + or -; return the answer
}
```

这有点杂乱：我们不得不引入一个循环来不断查找加号和减号。我们也变得有点重复；我们对 + 和 – 进行了两次测试，并两次调用 get_token()。因为这掩盖了代码的逻辑，让我们就去掉对 + 和 - 测试的重复部分。

```
double expression()
{
    double left = term();     // read and evaluate a Term
    Token t = get_token();    // get the next token
    while (true) {
        switch (t.kind) {
        case '+':
            left += term();   // evaluate Term and add
            t = get_token();
            break;
        case '-':
            left -= term();   // evaluate Term and subtract
            t = get_token();
            break;
        default:
            return left;      // finally: no more + or -; return the answer
        }
    }
}
```

请注意——除了循环之外——这实际上与我们的第一次尝试（§5.6）非常相似。我们所做的是移除 expression() 中对 expression() 的引用，并用一个循环替代它。换句话说，我们将表达式语法规则中的 Expression 翻译成了一个循环，用于查找后跟 + 或 - 的项。

## 5.5.3 项

项的语法规则与表达式规则非常相似：

- 项：
- 主表达式
- 项 "*" 主表达式
- 项 "/" 主表达式
- 项 "%" 主表达式

因此，代码也应该非常相似。这是第一次尝试：

```
double term()
{
    double left = primary();
    Token t = get_token();
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = get_token();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = get_token();
            break;
            }
        default:
            return left;
        }
    }
}
```

不幸的是，这无法编译：取余运算（%）未针对浮点数定义。编译器友好地告诉了我们这一点。当我们在第 §5.4 中自信地回答“可以！”以应对问题 5——“我们是否也应允许浮点输入？”时，我们实际上并未想透这个问题，成了 _功能蔓延_ 的受害者。这总是会发生！那我们该怎么办？我们可以在运行时检查 % 的两个操作数是否为整数，如果不是则报错。或者，我们可以干脆从计算器中去掉 %。现在先采用最简单的做法。我们随时可以稍后再添加 %（§6.5）。

在消除 % 情况后，该函数可正常工作；项被正确解析和求值。然而，有经验的程序员会注意到一个不希望的细节，这使得 `term()` 不可接受。如果你输入 2/0 会怎样？你不能除以零。如果尝试，计算机硬件会检测到这一点，并用一条不太有帮助的错误消息终止你的程序。缺乏经验的程序员会以痛苦的方式发现这一点。因此，我们最好进行检查并给出一条合适的错误消息：

```
double term()
{
    double left = primary();
    Token t = get_token();
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = get_token();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = get_token();
            break;
            }
    }
}

