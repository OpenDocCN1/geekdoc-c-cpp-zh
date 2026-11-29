
函数 term() 处理乘法和除法的方式，与 expr() 处理加法和减法的方式相同：

```cpp
double term(bool get)      // multiply and divide
{
    double left = prim(get);

    for (;;) {
        switch (ts.current().kind) {
        case Kind::mul:
            left *= prim(true);
            break;
        case Kind::div:
            if (auto d = prim(true)) {
                left /= d;
                break;
            }
            return error("divide by 0");
        default:
            return left;
        }
    }
}
```

除以零的结果是未定义的，而且通常会造成灾难性后果。因此，我们在除法之前测试是否为 0，如果检测到除数为零，就调用 error()。函数 error() 在 §10.2.4 中描述。

变量 d 恰好在它需要的地方被引入程序中，并立即初始化。在条件中引入的名称的作用域是由该条件控制的语句，其生成的值就是该条件的值（§9.4.3）。因此，当且仅当 d 非零时，才会执行除法和赋值 left/=d。

处理基本表达式的函数 prim() 与 expr() 和 term() 非常相似，只是由于我们在调用层次中越来越低，需要做一些实际工作，并且不需要循环：

```cpp
double prim(bool get)      // handle primaries
{
    if (get) ts.get(); // read next token

    switch (ts.current().kind) {
    case Kind::number:      // floating-point constant
    {   double v = ts.current().number_value;
        ts.get();
        return v;
    }
    case Kind::name:
    {   double& v = table[ts.current().string_value];   // find the corresponding
        if (ts.get().kind == Kind::assign) v = expr(true); // '=' seen: assignment
        return v;
    }
    case Kind::minus: // unary minus
        return -prim(true);
    case Kind::lp:
    {
        auto e = expr(true);
        if (ts.current().kind != Kind::rp) return error("'y' expected");
        ts.get(); // eat ')'
        return e;
    }
    default:
        return error("primary expected");
    }
}
```

当遇到一个 **数字** 类型的 Token（即整数或浮点字面量）时，它的值会被放入其 `number_value` 中。类似地，当遇到一个 `name` 类型的 Token（无论其如何定义；参见 §10.2.2 和 §10.2.3）时，它的值会被放入其 `string_value` 中。

注意，`prim()` 总是比它分析其基本表达式所需的多读取一个 Token。原因是它在某些情况下*必须*这样做（例如，查看一个名称是否被赋值），因此为了保持一致，它在所有情况下都必须这样做。在解析器函数只是想前进到下一个 Token 的情况下，它不使用 `ts.get()` 的返回值。这没问题，因为我们可以从 `ts.current()` 获取结果。如果忽略 `get()` 的返回值让我感到困扰，我要么会添加一个只更新 `current()` 而不返回值的 `read()` 函数，要么会显式地“丢弃”结果：`void(ts.get());`。

在对名称做任何操作之前，计算器必须首先向前查看，以确定它是被赋值还是仅仅被读取。在这两种情况下，都会查询符号表。符号表是一个 `map`（§4.4.3，§31.4.3）：

```cpp
map<string,double> table;
```

也就是说，当 `table` 由 `string` 索引时，得到的值是与该 `string` 对应的 `double`。例如，如果用户输入

```cpp
radius = 6378.388;
```

计算器将到达 `case Kind::name` 并执行

```cpp
double& v = table["radius"];
// ... expr() calculates the value to be assigned ...
v = 6378.388;
```

引用 `v` 用于在 `expr()` 从输入字符计算值 `6378.388` 的同时，保持与 `radius` 关联的 `double`。

第14章和第15章讨论如何将程序组织为一组模块。然而，除一个例外，这个计算器示例的声明可以排序，使得所有内容都恰好声明一次，并且在使用之前声明。例外是 `expr()`，它调用 `term()`，而 `term()` 调用 `prim()`，`prim()` 又调用 `expr()`。这个调用循环必须以某种方式打破。一个声明
`double expr(bool);`
放在 `prim()` 的定义之前就很合适。

### 10.2.2 输入

读取输入通常是程序中最混乱的部分。为了与人交流，程序必须应对那个人的奇思妙想、习惯以及看似随机的错误。试图强迫人以更适合机器的方式行事，通常（理所当然地）被认为是冒犯性的。低级输入例程的任务是读取字符，并由它们组成更高级别的标记。这些标记随后成为更高级别例程的输入单元。这里，低级输入由 ts.get() 完成。编写低级输入例程不必是日常任务。许多系统为此提供了标准函数。

首先，我们需要查看 Token_stream 的完整定义：

```cpp
class Token_stream {
public:
    Token_stream(istream& s) : ip{&s}, owns{false} { }
    Token_stream(istream* p) : ip{p}, owns{true} { }

    Token_stream() { close(); }

    Token get();            // read and return next token
    Token& current();       // most recently read token

    void set_input(istream& s) { close(); ip = &s; owns = false; }
    void set_input(istream* p) { close(); ip = p; owns = true; }

private:
    void close() { if (owns) delete ip; }

    istream* ip;            // pointer to an input stream
    bool owns;              // does the Token_stream own the istream?
    Token ct {Kind::end};   // current token
};
```

我们使用一个输入流（§4.3.2，第38章）初始化 Token_stream，它从该输入流获取字符。Token_stream 实现了这样一个约定：它拥有（并最终删除；§3.2.1.2，§11.2）以指针形式传递的 istream，但不拥有以引用形式传递的 istream。对于这个简单的程序来说，这可能有点繁琐，但对于持有指向需要销毁资源的指针的类来说，这是一个有用且通用的技术。

Token_stream 保存三个值：指向其输入流的指针（ip）、一个布尔值（owns），表示对输入流的所有权，以及当前标记（ct）。

我给 ct 一个默认值，因为不这样做似乎很草率。人们不应在 get() 之前调用 current()，但如果他们这样做了，他们会得到一个定义明确的 Token。我选择 Kind::end 作为 ct 的初始值，这样错误调用 current() 的程序就不会得到一个不在输入流上的值。

我分两个阶段介绍 Token_stream::get()。首先，我提供一个看似简单、实则给用户带来负担的版本。接下来，我将其修改为稍微不那么优雅、但使用起来容易得多的版本。get() 的思路是读取一个字符，使用该字符决定需要组成哪种类型的标记，在需要时读取更多字符，然后返回一个表示所读取字符的 Token。

初始语句从 `ip`（`ip` 指向的流）读取第一个非空白字符到 `ch`，并检查读取操作是否成功：

```cpp
Token Token_stream::get()
{
    char ch = 0;
    *ip>>ch;

    switch (ch) {
    case 0:
        return ct={Kind::end};    // assign and return
```

默认情况下，运算符 `>>` 会跳过空白（即空格、制表符、换行符等），如果输入操作失败，则保持 `ch` 的值不变。因此，`ch==0` 表示输入结束。

赋值是一个运算符，赋值的结果是被赋值变量的值。这使我能够在同一个语句中将值 `Kind::end` 赋给 `ct` 并返回它。使用单个语句而不是两个语句在维护中很有用。如果赋值和 `return` 在代码中分开了，程序员可能会更新其中一个而忘记更新另一个。

还要注意 `{}`-列表表示法（§3.2.1.3，§11.3）是如何用于赋值右侧的。也就是说，它是一个表达式。我本可以将那个 `return` 语句写成：

```cpp
ct.kind = Kind::end;    // assign
return ct;              // return
```

然而，我认为赋值一个完整的对象 `{Kind::end}` 比处理 `ct` 的各个成员更清晰。`{Kind::end}` 等价于 `{Kind::end,0}`。如果我们关心 `Token` 的最后两个成员，这很好；如果我们担心性能，就不那么好。这里两种情况都不是，但一般来说，处理完整对象比单独操作数据成员更清晰、更不容易出错。下面的情况给出了另一种策略的示例。

在考虑完整函数之前，先分别考虑一些情况。表达式终止符 `';'`、括号和运算符只需返回它们的值即可处理：

```cpp
case ';':    // end of expression; print
case '+':
case '-':
case '*':
case '/':
case '(':
case ')':
case '=':
    return ct={static_cast<Kind>(ch)};
```

需要 `static_cast`（§11.5.2），因为从 `char` 到 `Kind` 没有隐式转换（§8.4.1）；只有一些字符对应于 `Kind` 值，所以我们必须“证明”在这种情况下 `ch` 确实如此。

数字的处理方式如下：

```cpp
case '0': case '1': case '2': case '3': case '4': case '5': case '6': case '7': case '8': case '9':
case '.':
```
