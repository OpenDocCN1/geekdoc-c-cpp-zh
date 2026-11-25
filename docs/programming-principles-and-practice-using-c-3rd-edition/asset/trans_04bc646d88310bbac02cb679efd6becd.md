

你最初写的内容是

- [1] 仍然有效（你写注释后可能已经更改了代码）
- [2] 对读者来说足够（通常并非如此）
- [3] 不会过于冗长以至于分散对代码的注意力

为了强调最后一点顾虑：最适合用代码表达的内容，就应该用代码表达。避免编写那些对懂编程语言的人来说已经再清楚不过的内容的注释。例如：

```
x = b+c; // add b and c and assign the result to x
```

你会在本书中发现这样的注释，但仅限于我们试图解释你可能尚不熟悉的语言特性时。

注释用于代码表达不佳的内容。一个例子是意图：代码说明它做什么，而不是它本意要做什么（§4.7.2）。查看计算器代码。有东西缺失了：函数展示了我们如何处理表达式和标记。但没有指示（除了代码）我们所说的表达式和标记是什么意思。语法是放在注释或计算器某些文档中的一个不错的候选内容。

```
Simple calculator

Revision history:

Revised by Bjarne Stroustrup (bjarne@stroustrup.com) November 2023
Revised by Bjarne Stroustrup November 2013
Revised by Bjarne Stroustrup May 2007
Revised by Bjarne Stroustrup August 2006
Revised by Bjarne Stroustrup August 2004
Originally written by Bjarne Stroustrup (bs@cs.tamu.edu) Spring 2004.

This program implements a basic expression calculator.
Input from cin; output to cout.
The grammar for input is:

Statement:
    Expression
    Print
    Quit

Print:
    ';'

Quit:
    'q'

Expression:
    Term
    Expression "+" Term
    Expression "-" Term
```

```
Term:
  Primary
  Term "++" Primary
  Term "/" Primary
  Term "%" Primary
Primary:
  Number
  "(" Expression ")"
  "-" Primary
  "+" Primary
Number:
  floating-point-literal
```

```
/* Input comes from cin through the Token_stream called ts. */
```

这里我们使用了块注释，它以 /* 开始并持续到 */。在实际程序中，修订历史将包含所做的更正和改进的说明。请注意，注释不是代码。事实上，这个语法简化了一点：将 Statement 的规则与实际发生的情况进行比较（例如，看一下下一节中的代码）。注释未能解释 calculate() 中允许我们在一次程序运行中进行多次计算的循环。我们将在 §6.8.1 中回到这个问题。

## 6.7 从错误中恢复

当我们发现错误时，为什么要退出？当时这似乎简单而明显，但为什么呢？我们难道不能只写一条错误消息然后继续吗？毕竟，我们经常会犯一些小的输入错误，这样的错误并不意味着我们决定不进行计算了。所以让我们尝试从错误中恢复。这基本上意味着我们必须捕获异常，并在清理留下的任何混乱之后继续。

到目前为止，所有错误都表示为异常并由 main() 处理。如果我们想从错误中恢复，calculate() 必须捕获异常，并在尝试求值下一个表达式之前尝试清理混乱：

```
void calculate()
{
    while (cin)
    try {
        cout << prompt;
        Token t = ts.get();
        while (t.kind == print)     // first discard all "prints"
            t=ts.get();
        if (t.kind == quit) return;
        ts.putback(t);
        cout << result << expression() << "\n";
    }
```

```
catch (exception& e) {
    cerr << e.what() << "\n";  // write error message
    clean_up_mess();
}
}
```

我们只是将 while 循环的块变成了一个 try 块，用于写入错误消息并清理混乱。完成后，我们照常继续。

“清理混乱”包括什么？基本上，在处理完错误后准备再次计算，意味着确保所有数据都处于良好且可预测的状态。在计算器中，我们在单个函数之外保留的唯一数据是 Token_stream。所以我们需要做的是确保没有与中止的计算相关的标记留在周围以混淆下一次计算。例如，

1+2+3; 4+5;

会导致错误，在第二个 + 触发异常后，2+3; 4+5 会留在 Token_stream 和 cin 的缓冲区中。我们有两种选择：

- [1] 清除 Token_stream 中的所有标记。
- [2] 清除 Token_stream 中当前计算的所有标记。

第一种选择会丢弃所有内容（包括 4+5），而第二种选择只丢弃 2+3;，留下 4+5 以供求值。两种选择都可能是合理的，也都可能让用户感到惊讶。碰巧的是，两者实现起来难度差不多。我们选择了第二种方案，因为它简化了测试。

所以我们需要读取输入，直到找到分号。这似乎很简单。我们有 get() 来为我们读取，因此可以这样编写 clean_up_mess()：

```
void clean_up_mess() {    // naive
    while (true) {        // skip until we find a print
        Token t = ts.get();
        if (t.kind == print) return;
    }
}
```

不幸的是，这并不怎么奏效。为什么呢？考虑这个输入：

1@z; 1+3;

@ 将我们带入 while 循环的 catch 子句。然后，我们调用 clean_up_mess() 来查找下一个分号。然后，clean_up_mess() 调用 get() 并读取 z。这会导致另一个错误（因为 z 不是一个标记），我们发现自己处于 main() 的 catch(..) 处理程序中，程序退出。哎呀！我们没有机会求值 1+3。回到原点！

我们可以尝试更复杂的 try 和 catch，但基本上我们正在陷入更大的混乱。许多 try 块是设计不佳的迹象；我们有更好的技术（§18.4.1，§18.4.2）。错误很难处理，而错误处理过程中的错误比其他错误更糟糕。所以，让我们尝试设计一种从 Token_stream 中刷出字符的方法，这种方法绝不可能抛出异常。将输入放入计算器的唯一方式是 get()，而它——正如我们刚才痛苦地发现的那样——可能会抛出异常。所以我们需要一个新操作。放置它的明显位置是在 Token_stream 中：

```
class Token_stream {
public:
    Token get();        // get a Token
    void putback(Token t);  // put a Token back
    void ignore(char c);    // discard characters up to and including a c
private:
    bool full = false;  // is there a Token in the buffer?
    Token buffer = 0;   // putback() saves its token here
};
```

这个 ignore() 函数需要是 Token_stream 的成员，因为它需要查看 Token_stream 的缓冲区。我们选择将“要查找的东西”作为 ignore() 的参数——毕竟，Token_stream 不需要知道计算器认为哪个字符适合用于错误恢复。我们决定该参数应该是一个字符，因为我们不想冒组合 Token 的风险——我们看到了尝试那样做时发生了什么。所以我们得到

```
void Token_stream::ignore(char c)
// c represents the kind of Token
{
    if (full && c==buffer.kind) {    // first look in buffer
        full = false;
        return;
    }
    full = false;

    // now search input:
    char ch = 0;
    while (cin>>ch)
        if (ch==c) return;
}
```

这段代码首先查看缓冲区。如果那里有一个 c，丢弃该 c 后我们就完成了；否则，我们需要从 cin 读取字符，直到找到 c。

我们现在可以相当简单地编写 clean_up_mess()：

```
void clean_up_mess()
{
    ts.ignore(print);
}
```

处理错误总是棘手的。它需要大量的实验和测试，因为很难想象可能发生的所有错误。试图使程序万无一失始终是一项非常技术性的活动；业余爱好者通常不在意。高质量的错误处理是专业人士的标志之一。

## 6.8 变量

在处理完样式和错误处理后，我们可以回到寻找计算器功能的改进。我们现在有一个运行良好的程序；我们如何改进它？计算器的第一个愿望清单中包含了变量。拥有变量为我们提供了更好的方式来表达更长的计算。同样，对于科学计算，我们希望有内置的命名值，例如 pi 和 e，就像科学计算器上一样。

添加变量和常量是对计算器的重大扩展。它将涉及代码的大部分。这是我们在没有充分理由和足够时间的情况下不应轻率着手的那种扩展。在这里，我们添加变量和常量，因为这给了我们一个机会再次审视代码并尝试一些更多的编程技巧。

### 6.8.1 变量和定义

显然，变量和内置常量的关键在于计算器程序保留（名称，值）对，以便我们可以根据名称访问值。我们可以这样定义 Variable：

```
class Variable {
public:
    string name;
    double value;
};
```

我们将使用 name 成员来标识 Variable，并使用 value 成员来存储与该名称对应的值。

我们如何存储 Variable，以便可以搜索具有给定名称字符串的 Variable 来查找其值或为其赋予新值？回顾我们迄今遇到的编程工具，我们只找到一个好答案：Variable 的 vector：

```
vector<Variable> var_table;
```

我们可以将任意数量的 Variable 放入 vector var_table 中，并通过逐个查看 vector 元素来搜索给定名称。我们可以编写一个 get_value() 函数，它查找给定名称字符串并返回其对应的值：

```
double get_value(string s)
// return the value of the Variable named s
{
    for (const Variable& v : var_table)
        if (v.name == s) return v.value;
    error("trying to read undefined variable ", s);
}
```

代码其实很简单：遍历 var_table 中的每个 Variable（从第一个元素开始，一直到最后一个），看看它的名称是否与参数字符串 s 匹配。如果是，返回它的值。

同样，我们可以定义一个 set_value() 函数来为 Variable 赋予新值：

