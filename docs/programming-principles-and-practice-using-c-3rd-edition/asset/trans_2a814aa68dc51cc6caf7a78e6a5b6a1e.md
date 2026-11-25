

void set_value(string s, double d)
// set the Variable named s to d
{
    for (Variable& v : var_table)
        if (v.name == s) {
            v.value = d;
            return;
        }
    error("trying to write undefined variable ", s);
}

你注意到最后两个函数中的 & 了吗？它意味着 v 是 var_table 中一个 Variable 的引用，而不是副本。对于 set_value，这一点至关重要，因为给副本（即表中不存在的东西）赋予新值是无用的。引用对许多重要的编程技术都是必不可少的。它们将在 §7.4 和 §16.2 中详细介绍。

我们现在可以读写 var_table 中表示为 Variable 的“变量”了。如何将一个新 Variable 放入 var_table？我们的计算器用户需要写什么来定义一个新变量，并稍后获取其值？我们可以考虑 C++ 的表示法

```
double var = 7.2;
```

这可行，但此计算器中所有变量都存储 double 值，因此说“double”将是多余的。我们能否省略显式的“声明指示符”？例如：

```
var = 7.2;
```

可能可以，但那样我们就无法区分新变量的声明和拼写错误了：

```
var1 = 7.2;    // define a new variable called var1
var1 = 3.2;    // define a new variable called var2
```

哎呀！显然，我们本意是 var2 = 3.2；但我们没有这么说（注释中除外）。我们可以接受这种情况，但我们将遵循 C++ 等语言的传统，区分带初始化的声明和赋值。我们可以使用 double，但对于计算器，我们希望更简短，因此——借鉴另一项古老传统——我们选择关键字 let

```
let var = 7.2;
```

语法将如下

- 计算：
    - 语句
    - 打印
    - 退出
    - 计算语句

- 语句：
    - 声明
    - 表达式

声明：
"let" 名称 "=" 表达式

Calculation 是语法的新顶层产生式规则（规则）。它表达了 calculate() 中的循环，允许我们在计算器程序的一次运行中执行多个计算。它依赖 Statement 产生式来处理表达式和声明。我们可以这样处理一个语句：

```
double statement()
{
    Token t = ts.get();
    switch (t.kind) {
    case let:
        return declaration();
    default:
        ts.putback(t);
        return expression();
    }
}
```

我们现在可以在 calculate() 中使用 statement() 代替 expression()：

```
void calculate()
{
    while (cin)
    try {
        cout << prompt;
        Token t = ts.get();
        while (t.kind == print)    // first discard all "prints"
            t=ts.get();
        if (t.kind == quit)    // quit
            return;
        ts.putback(t);
        cout << result << statement() << '\n';
    }
    catch (exception& e) {
        cerr << e.what() << '\n';    // write error message
        clean_up_mess();
    }
}
```

我们现在必须定义 declaration()。它应该做什么？它应该确保 let 后面跟着的是一个名称，接着是 =，再接着是一个表达式。这就是我们的语法所说的。对于这个名称，我们应该怎么做？我们应该将一个带有该名称字符串和表达式值的 Variable 添加到我们名为 var_table 的 vector<Variable> 中。完成后，我们可以使用 get_value() 检索值，并使用 set_value() 更改它。然而，在编写此代码之前，我们必须决定如果定义了两次同一个变量会发生什么。例如：

```
let v1 = 7;
let v1 = 8;
```

我们选择将这种重新定义视为错误。通常，这只是一个拼写错误。与其写下我们写的内容，我们可能本意是

```
let v1 = 7;
let v2 = 8;
```

在逻辑上，定义一个名为 var、值为 val 的 Variable 有两个部分：

- [1] 检查 var_table 中是否已存在名为 var 的 Variable。
- [2] 将 (var,val) 添加到 var_table。

我们不需要未初始化的变量。我们定义了函数 is_declared() 和 define_name() 来表示这两个在逻辑上分离的操作：

```
bool is_declared(string var)
{
    // is var already in var_table?
    for (const Variable& v : var_table)
        if (v.name == var)
            return true;
    return false;
}
```

```
double define_name(string var, double val)
{
    // add (var,val) to var_table
    if (is_declared(var))
        error("declared twice");
    var_table.push_back(Variable(var,val));
    return val;
}
```

向 vector<Variable> 添加一个新 Variable 很容易：这就是 vector 的 push_back() 成员函数所做的：

```
var_table.push_back(Variable(var,val));
```

Variable(var,val) 会创建适当的 Variable 并调用 push_back()，然后将该 Variable 添加到 var_table 的末尾。基于此，并假设我们可以处理 let 和 name 标记，declaration() 很容易编写：

```
double declaration()
{
    // assume we have seen "let"
    // handle: name = expression
    // declare a variable called "name" with the initial value "expression"
    Token t = ts.get();
    if (t.kind != name)
        error("name expected in declaration");
    Token t2 = ts.get();
    if (t2.kind != "=")
        error("= missing in declaration of ", t.name);
    double d = expression;
    define_name(name,d);
    return d;
}
```

请注意，我们返回了新变量中存储的值。当初始化表达式并不平凡时，这很有用。例如：

```
let v = d/(2-t1);
```

此声明将定义 v 并打印其值。此外，打印已声明变量的值简化了 calculate() 中的代码，因为每个 statement() 都返回一个值。一般规则倾向于保持代码简单，而特殊情况倾向于导致复杂性。

这种跟踪 Variable 的机制通常称为符号表，可以使用标准库 map 来大幅简化；参见 PP2.§21.6.1。

## 6.8.2 引入名称

这一切都很好，但不幸的是，它并不完全可行。到现在，这不应该令人惊讶。我们的初版从不——好吧，几乎从不——可行。在这里，我们甚至还没完成程序——它还不能编译。我们没有 '=' 标记，但这很容易通过在 Token_stream::get() 中添加一个 case 来处理（§6.6.3）。但是，我们如何将 let 和 name 表示为标记？显然，我们需要修改 get() 来识别这些标记。怎么做？这里有一种方法：

```
const char name = 'a'; // name token
const char let = 'L'; // declaration token
const string declkey = "let"; // declaration keyword

Token Token_stream::get()
{
  if (full) {
    full = false;
    return buffer;
  }

  char ch;
  cin >> ch;
  switch (ch) {
    // ... as before ...
  default:
    if (isalpha(ch)) {
      cin.putback(ch);
      string s;
      cin >> s;
      if (s == declkey)
        return Token(let); // declaration keyword
      return Token(name,s);
    }
    error("Bad token");
  }
}
```

首先要注意对 isalpha(ch) 的调用。这个调用回答了问题“ch 是字母吗？”；isalpha() 是标准库的一部分。有关更多字符分类函数，参见 §9.10.4。识别名称的逻辑与识别数字的逻辑相同：找到第一个合适类型的字符（这里是字母），然后使用 putback() 将其放回，并使用 >> 读取整个名称。

不幸的是，这无法编译；我们没有能够存储字符串的 Token，因此编译器拒绝 Token(name)。为处理此问题，我们必须修改 Token 的定义，使其能够存储字符串或 double，并处理三种形式的初始化，例如

- 仅一个种类；例如，Token(' ')
- 一个种类和一个数字；例如，Token(number,4.321)
- 一个种类和一个名称；例如，Token(name,"pi")

我们通过引入三个初始化函数来处理此问题，这些函数被称为构造函数，因为它们构造对象：

```
class Token {
public:
    char kind;
    double value;
    string name;
    Token():kind(0) {}             // default constructor
    Token(char ch, double val) :kind(ch), value(val) {} // initialize kind with ch
    Token(char ch, double val) :kind(ch), value(val) {} // initialize kind and value
    Token(char ch, string n) :kind(ch), name(n) {} // initialize kind and name
};
```

构造函数为初始化增加了重要的控制程度和灵活性。我们将在 §8.4.2 和 §8.7 中详细探讨构造函数。

我们选择“L”作为 let 标记的表示，并将字符串 let 作为我们的关键字。显然，通过更改我们将 s 与之比较的字符串 declkey，将该关键字更改为 double、var、# 或其他任何内容都是微不足道的。

现在我们再次尝试该程序。如果你输入以下内容，你会看到一切正常：

```
let x = 3.4;
let y = 2;
x + y - 2;
```

然而，这行不通：

```
let x = 3.4;
let y = 2;
x+y-2;
```

这两个示例有什么区别？看看发生了什么。

问题在于，我们对 Name 的定义过于随意。我们甚至“忘记”在语法中定义 Name 产生式（§6.8.1）。哪些字符可以作为名称的一部分？字母？当然。数字？当然，只要它们不是起始字符。下划线？呃？+ 字符？嗯？呃？再看一遍代码。在首字母之后，我们使用 >> 读入一个字符串。它会接受每个字符，直到遇到空白字符。例如，x+y-2; 是一个单一的名称——甚至尾随的分号也被读作名称的一部分。这不是本意，也是不可接受的。

