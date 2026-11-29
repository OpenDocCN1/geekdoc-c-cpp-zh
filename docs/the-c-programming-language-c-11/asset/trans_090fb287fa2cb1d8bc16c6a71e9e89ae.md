

函数 `term()` 处理乘法和除法的方式与 `expr()` 处理加法和减法的方式相同：

```cpp
double term(bool get) // multiply and divide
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

除以零的结果是未定义的，通常会导致灾难性后果。因此，我们在除法之前测试 `0`，如果检测到零除数，则调用 `error()`。函数 `error()` 在 §10.2.4 中有描述。

变量 `d` 会在需要的地方引入程序中并立即初始化。在条件中引入的名称的作用域是该条件控制的语句，而结果值是条件的值（§9.4.3）。因此，除法和赋值 `left/=d` 仅在 `d` 非零时执行。

处理 *主表达式* 的函数 `prim()` 与 `expr()` 和 `term()` 非常相似，只不过因为我们在调用层次中更深了一点，需要做一些实际工作，且不需要循环：

```cpp
double prim(bool get) // handle primaries
{
    if (get) ts.get(); // read next token
    switch (ts.current().kind) {
    case Kind::number: // floating-point constant
        {
            double v = ts.current().number_value;
            ts.get();
            return v;
        }
    case Kind::name:
        {
            double& v = table[ts.current().string_value]; // find the corresponding
            if (ts.get().kind == Kind::assign) v = expr(true); // " =" seen: assignment
            return v;
        }
    case Kind::minus:        // unary minus
        return -prim(true);
    case Kind::lp:
        {
        auto e = expr(true);
        if (ts.current().kind != Kind::rp) return error(") expected");
        ts.get();            // eat ')'
        return e;
        }
    default:
        return error("primary expected");
    }
}
```

当遇到一个表示数字（即整数或浮点数字面量）的 Token 时，其值会被放入其 number_value 中。同样，当遇到一个表示名称（无论如何定义；参见 §10.2.2 和 §10.2.3）的 Token 时，其值会被放入其 string_value 中。

请注意，prim() 总是读取比分析其主表达式所需的多一个 Token。原因是，在某些情况下（例如，查看名称是否被赋值）它必须这样做，因此为保持一致性，它在所有情况下都必须这样做。在解析器函数只想移动到下一个 Token 的情况下，它不使用 ts.get() 的返回值。这没关系，因为我们可以从 ts.current() 获得结果。如果忽略 get() 的返回值让我困扰，我要么会添加一个只更新 current() 而不返回值的 read() 函数，要么会显式地“丢弃”结果：void(ts.get())。

在对名称做任何操作之前，计算器必须先向前看，以查看它是被赋值还是仅仅被读取。在这两种情况下，都会查询符号表。符号表是一个 map（§4.4.3, §14.4.3）：

```cpp
map<string,double> table;
```

也就是说，当用字符串对 table 进行索引时，得到的值是与该字符串对应的 double。例如，如果用户输入

```cpp
radius = 6378.388;
// ... expr() calculates the value to be assigned ...
double v = table["radius"];
v = 6378.388;
```

引用 v 用于在 expr() 从输入字符中计算出值 6378.388 时，保留与 radius 关联的 double。

第 14 章和第 15 章讨论了如何将程序组织为一组模块。然而，有一个例外，这个计算器示例的声明可以排序，使得所有内容都只声明一次，并且在使用之前声明。例外是 expr()，它调用 term()，term() 调用 prim()，而 prim() 又调用 expr()。这种调用循环必须以某种方式打破。一个声明

```cpp
double expr(bool);
```

放在 prim() 定义之前就可以了。

## 10.2.2 输入

读取输入通常是程序中最混乱的部分。为了与人沟通，程序必须应对该人的任性、习惯以及看似随机的错误。试图强迫人以更适合机器的方式行为，通常（理所当然地）被认为是冒犯的。低级输入例程的任务是读取字符并从中组合成更高级别的 Token。这些 Token 然后成为更高级例程的输入单位。在这里，低级输入由 ts.get() 完成。编写低级输入例程不必是日常任务。许多系统为此提供标准函数。

首先，我们需要查看 Token_stream 的完整定义：

```cpp
class Token_stream {
public:
    Token_stream(istream& s) : ip(&s), owns(false) { }
    Token_stream(istream* p) : ip(p), owns(true) { }

    ~Token_stream() { close(); }

    Token get();     // read and return next token
    Token& current(); // most recently read token

    void set_ip(istream& s) { close(); ip = &s; owns = false; }
    void set_ip(istream* p) { close(); ip = p; owns = true; }

private:
    void close() { if (owns) delete ip; }

    istream* ip;     // pointer to an input stream
    bool owns;       // does the Token_stream own the istream?
    Token ct {Kind::end}; // current token
};
```

我们用一个输入流（§4.3.2，第 38 章）初始化 Token_stream，它从中获取字符。Token_stream 实现了这样的约定：它拥有（并最终删除；§3.2.1.2，§11.2）作为指针传递的 istream，但不拥有作为引用传递的 istream。对于这个简单的程序来说，这可能有点复杂，但对于持有指向需要销毁的资源的指针的类来说，这是一种有用且通用的技术。

Token_stream 持有三个值：指向其输入流的指针 (ip)、一个布尔值 (owns)，指示输入流的所有权，以及当前 Token (ct)。

我给 ct 赋予了默认值，因为不这样做似乎很随意。人们不应该在 get() 之前调用 current()，但如果他们这样做，他们会得到一个定义良好的 Token。我选择 Kind::end 作为 ct 的初始值，以便一个遗漏 current() 的程序不会得到一个不在输入流上的值。

我分两个阶段介绍 Token_stream::get()。首先，我提供一个看似简单但给用户带来负担的版本。接下来，我将其修改为一个稍微不那么优雅，但要容易使用得多的版本。get() 的思路是读取一个字符，使用该字符来决定需要组合什么类型的 Token，在需要时读取更多字符，然后返回一个表示所读字符的 Token。

初始语句从 *ip（ip 指向的流）中读取第一个非空白字符到 ch，并检查读取操作是否成功：

```cpp
Token Token_stream::get()
{
    char ch = 0;
    *ip>>ch;

    switch (ch) {
    case 0:
        return ct=Kind::end; // assign and return
```

默认情况下，运算符 >> 会跳过空白字符（即空格、制表符、换行符等），如果输入操作失败，则保持 ch 的值不变。因此，ch=0 表示输入结束。

赋值是一个运算符，赋值的结果是被赋值的变量的值。这使我能够将 Kind::end 的值赋给 ct，并在同一语句中返回它。只有一个语句而不是两个在维护时很有用。如果赋值和返回在代码中分开了，程序员可能会更新其中一个而忘记更新另一个。

还要注意，{} -列表表示法（§3.2.1.3，§11.3）是如何在赋值的右侧使用的。也就是说，它是一个表达式。我本可以将该 return 语句写成：

```
ct = Kind::end; // assign
return ct; // return
```

然而，我认为赋值一个完整的对象（Kind::end）比处理 ct 的各个成员更清晰。（Kind::end）等同于（Kind::end,0,0）。如果我们关心 Token 的最后两个成员，这很好；如果我们担心性能，则不太好。这里两种情况都不是，但一般来说，处理完整对象比单独操作数据成员更清晰、更不容易出错。下面的案例给出了另一种策略的示例。

在考虑完整函数之前，先分别考虑一些情况。表达式终止符 ';'、括号和运算符只需返回其值即可处理：

```
case ';': // end of expression; print
case '(':
case ')':
case '+':
case '-':
case '*':
case '/':
case '%':
case '=':
return ct=static_cast<Kind>(ch);
```

需要 static_cast（§11.5.2），因为 char 到 Kind 没有隐式转换（§8.4.1）；只有某些字符对应 Kind 值，因此我们必须“证明”在这种情况下 ch 确实如此。

数字是这样处理的：

```
case '0': case '1': case '2': case '3': case '4': case '5': case '6': case '7': case '8': case '9':
case '.':
```

