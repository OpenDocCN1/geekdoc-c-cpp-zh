

double get_value(string s)
// return the value of the Variable named s
{
    for (int i = 0; i<var_table.size(); ++i)
        if (var_table[i].name == s) return var_table[i].value;
    error("get: undefined variable ", s);
}

这段代码其实非常简单：遍历 var_table 中的每个 Variable（从第一个元素开始，一直到最后一个），检查它的名称是否与参数字符串 s 匹配。如果是，则返回它的值。
同样，我们可以定义一个 set_value() 函数来给 Variable 赋予新值：

```
void set_value(string s, double d)
// set the Variable named s to d
{
    for (int i = 0; i<var_table.size(); ++i)
        if (var_table[i].name == s) {
            var_table[i].value = d;
            return;
        }
    error("set: undefined variable ", s);
}
```

现在我们可以读写 var_table 中表示为 Variable 的“变量”了。如何将一个新 Variable 加入 var_table？我们的计算器用户需要写什么来定义一个新变量，并稍后获取它的值？我们可以考虑 C++ 的写法：

```
double var = 7.2;
```

这可行，但此计算器中所有变量都保存 double 值，因此说“double”就是多余的。我们能否只写：

```
var = 7.2;
```

也许可以，但那样我们就无法区分新变量的声明和拼写错误：

```
var1 = 7.2; // define a new variable called var1
var1 = 3.2; // define a new variable called var2
```

哎呀！显然我们本意是 var2 = 3.2；但我们没有这么说（注释中除外）。我们可以将就着用，但我们将遵循 C++ 等语言的传统，区分带初始化的声明和赋值。我们可以使用 double，但对于计算器我们希望更简短，因此——借鉴另一个古老的传统——我们选择关键字 let：

```
let var = 7.2;
```

语法将是：

```
Calculation:
    Statement
    Print
    Quit
    Calculation Statement

Statement:
    Declaration
    Expression

Declaration:
    "let" Name "=" Expression
```

Calculation 是语法的新顶层产生式（规则）。它表达了 calculate() 中的循环，允许我们在一次计算器程序运行中执行多个计算。它依赖 Statement 产生式来处理表达式和声明。我们可以这样处理一个语句：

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

现在我们可以在 calculate() 中使用 statement() 代替 expression()：

```
void calculate()
{
 while (cin)
 try {
 cout << prompt;
 Token t = ts.get();
 while (t.kind == print) t=ts.get(); // first discard all "prints"
 if (t.kind == quit) return; // quit
 ts.putback(t);
 cout << result << statement() << endl;
 }
 catch (exception& e) {
 cerr << e.what() << endl; // write error message
 clean_up_mess();
 }
}
```

现在我们必须编写 declaration()。它应该做什么？它应该确保 let 后面跟着的是一个 Name，然后是 =，接着是一个 Expression。这就是我们的语法所说的。对于这个名称，我们应该怎么做？我们应该将一个带有该名称字符串和表达式值的 Variable 添加到名为 var_table 的 vector<Variable> 中。完成后，我们可以使用 get_value() 检索值，并使用 set_value() 修改它。然而，在编写之前，我们必须决定如果定义了两次同一个变量会发生什么。例如：

```
let v1 = 7;
let v1 = 8;
```

我们选择将这种重新定义视为错误。通常，这只是一个拼写错误。与其写下的内容，我们本意可能是：

```
let v1 = 7;
let v2 = 8;
```

定义一个名为 var、值为 val 的 Variable 在逻辑上包含两个部分：

- 1. 检查 var_table 中是否已存在名为 var 的 Variable。
- 2. 将 (var,val) 添加到 var_table。

我们不需要未初始化的变量。我们定义了 is_declared() 和 define_name() 函数来表示这两个在逻辑上分离的操作：

## 7.8 变量

```
bool is_declared(string var)
// is var already in var_table?
{
    for (int i = 0; i<var_table.size(); ++i)
        if (var_table[i].name == var) return true;
    return false;
}
```

```
double define_name(string var, double val)
// add (var,val) to var_table
{
    if (is_declared(var)) error(var," declared twice");
    var_table.push_back(Variable(var,val));
    return val;
}
```

向 vector<Variable> 添加一个新 Variable 很容易；这就是 vector 的 push_back() 成员函数所做的：

```
var_table.push_back(Variable(var,val));
```

Variable(var,val) 创建合适的 Variable，然后 push_back() 将该 Variable 添加到 var_table 的末尾。基于此，并假设我们可以处理 let 和 name 标记，declaration() 很容易编写：

```
double declaration()
// assume we have seen "let"
// handle: name = expression
// declare a variable called "name" with the initial value "expression"
{
    Token t = ts.get();
    if (t.kind != name) error("name expected in declaration");
    string var_name = t.name;

    Token t2 = ts.get();
    if (t2.kind != '=') error("= missing in declaration of ", var_name);

    double d = expression();
    define_name(var_name,d);
    return d;
}
```

请注意，我们返回了新变量中存储的值。当初始化表达式不平凡时，这很有用。例如：

```
let v = d/(t2-t1);
```

此声明将定义 v 并打印其值。此外，打印已声明变量的值简化了 calculate() 中的代码，因为每个 statement() 都返回一个值。一般规则倾向于保持代码简单，而特殊情况往往会导致复杂性。

这种跟踪 Variables 的机制通常称为符号表，使用标准库 map 可以将其大幅简化；参见 §21.6.1。

### 7.8.2 引入名称

这一切都很好，但不幸的是，它并不完全可行。到现在，这不应该令人惊讶。我们的第一版从不——好吧，几乎从不——可行。在这里，我们甚至还没完成程序——它还不能编译。我们没有 '=' 标记，但通过在 Token_stream::get() 中添加一个 case 可以轻松处理（§7.6.3）。但是，我们如何将 let 和 name 表示为标记？显然，我们需要修改 get() 来识别这些标记。怎么做呢？这里有一种方法：

```
const char name = 'a';        // name token
const char let = 'l';         // declaration token
const string deckey = "let";  // declaration keyword
```

```
Token Token_stream::get()
{
    if (full) { full=false; return buffer; }
    char ch;
    cin >> ch;
    switch (ch) {
    // as before
    default:
        if (isalpha(ch)) {
            cin.putback(ch);
            string s;
            cin >> s;
            if (s == deckey) return Token(let); // declaration keyword
            return Token(name,s);
        }
        error("Bad token");
    }
}
```

首先要注意 isalpha(ch) 的调用。这个调用回答了问题“ch 是字母吗？”；isalpha() 是我们从 std_lib_facilities.h 获得的标准库的一部分。更多字符分类函数，参见 §11.6。识别名称的逻辑与识别数字的逻辑相同：找到合适类型的第一个字符（这里是字母），然后使用 putback() 将其放回，并使用 >> 读取整个名称。

不幸的是，这无法编译；我们没有能保存字符串的 Token，因此编译器拒绝 Token(name,s)。幸运的是，通过在 Token 的定义中添加这种可能性可以轻松修复：

```
struct Token {
    char kind;
    double value;
    string name;
    Token(char ch):kind(ch), value(0) { }
    Token(char ch, double val):kind(ch), value(val) { }
    Token(char ch, string n):kind(ch), name(n) { }
};
```

我们选择 ‘l’ 作为 let 标记的表示，字符串 let 作为我们的关键字。显然，通过更改我们与 s 比较的字符串 deckey，将该关键字更改为 double、var、# 或其他任何内容都是微不足道的。

现在我们再次尝试程序。如果你输入这个，你会看到一切都能正常工作：

```
let x = 3.4;
let y = 2;
x + y * 2;
```

然而，这个不起作用：

```
let x = 3.4;
let y = 2;
x + y * 2;
```

这两个示例有什么区别？看看发生了什么。

问题在于我们对 Name 的定义过于随意。我们甚至“忘记”在语法中定义 Name 产生式（§7.8.2）。名称中可以包含哪些字符？字母？当然。数字？当然，只要它们不是起始字符。下划线？呃？+ 字符？嗯？呃？再看一遍代码。在首字母之后，我们使用 >> 读入一个字符串。这会接受直到遇到空白字符之前的每个字符。因此，例如，x+y*2; 是一个单一的名称——甚至尾随的分号也被读作名称的一部分。这不是本意，也是不可接受的。

