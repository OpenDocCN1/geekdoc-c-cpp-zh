

我们为什么使用冗长的名称 putback() 而不是逻辑上足够的 put()？我们想强调 get() 和 putback() 之间的不对称性；这是一个输入流，而不是你也可以用于一般输出的东西。此外，istream 有一个 putback() 函数：命名的一致性是系统的一个有用属性。它帮助人们记住，并帮助人们避免错误。

```
Token_stream ts;    // a Token_stream called ts
Token t = ts.get(); // get next Token from ts
// ...
ts.putback(t);    // put the Token t back into ts
```

这就是编写计算器其余部分所需的全部内容。

## 6.8.1 实现 Token_stream

现在，我们需要实现这两个 Token_stream 函数。我们如何表示一个 Token_stream？也就是说，我们需要在 Token_stream 中存储什么数据才能让它完成工作？我们需要为任何放回到 Token_stream 中的 Token 预留空间。为了简化，假设我们一次最多可以放回一个 token。这恰好对我们的程序（以及许多、许多类似的程序）来说是足够的。这样一来，我们只需要为一个 Token 预留空间，并有一个指示该空间是满还是空的标志：

```
class Token_stream {
public:
    Token get();    // get a Token (get() is defined in §6.8.2)
    void putback(Token t); // put a Token back

private:
    bool full = false; // is there a Token in the buffer?
    Token buffer;    // here is where we keep a Token put back using putback()
};
```

现在我们可以定义（“编写”）这两个成员函数。putback() 很简单；因此我们先定义它。putback() 成员函数将其参数放回到 Token_stream 的缓冲区中：

```
void Token_stream::putback(Token t)
{
    buffer = t;    // copy t to buffer
    full = true;    // buffer is now full
}
```

关键字 void（意为“无”）用于指示 putback() 不返回值。

当我们在类定义本身之外定义类的成员时，必须说明该成员属于哪个类。我们使用表示法

```
class_name::member_name
```

为此。在此例中，我们定义 Token_stream 的成员 putback。

我们为什么要在类之外定义成员？主要答案是清晰性：类定义（主要）说明类能做什么。成员函数定义是指定如何做事的实现。我们更喜欢将它们放在“不会分散注意力的其他地方”。我们的理想是程序中的每个逻辑实体都能放在一屏幕上。如果成员函数定义放在其他地方，类定义通常可以做到这一点，但如果放在类定义内部（“类内”），则不能。

如果我们想确保不会在两次使用 putback() 之间没有读取我们放回的内容（使用 get()）的情况下尝试使用 putback() 两次，我们可以添加一个测试：

```
void Token_stream::putback(Token t)
{
    if (full) error("putback() into a full buffer");
    buffer = t; // copy t to buffer
    full = true; // buffer is now full
}
```

对 full 的测试检查前置条件“缓冲区中没有 Token。”

显然，Token_stream 应该一开始是空的。也就是说，full 应该为 false，直到第一次调用 get() 之后。我们通过在 Token_stream 的定义中直接初始化成员 full 来实现这一点。

## 6.8.2 读取 token

所有的实际工作都由 get() 完成。如果 Token_stream::buffer 中还没有 Token，get() 必须从 cin 读取字符并将它们组合成 Token：

```
Token Token_stream::get()
{
    if (full) { // do we already have a Token ready?
        full = false; // remove Token from buffer
        return buffer;
    }

    char ch;
    cin >> ch; // note that >> skips whitespace (space, newline, tab, etc.)

    switch (ch) {
    case ';': // for "print"
    case 'q': // for "quit"
    case '(': case ')': case '+': case '-': case '*': case '/': case '%':
        return Token(ch); // let each character represent itself

    case '0': case '1': case '2': case '3': case '4':
    case '5': case '6': case '7': case '8': case '9': {
        cin.putback(ch); // put digit back into the input stream
        double val;
        cin >> val; // read a floating-point number
        return Token('8',val); // let '8' represent "a number"
    }

    default:
        error("Bad token");
    }
}
```

让我们详细检查 get()。首先，我们检查缓冲区中是否已经有一个 Token。如果是，我们可以直接返回它：

```
if (full) { // do we already have a Token ready?
    full = false; // remove Token from buffer
    return buffer;
}
```

只有当 full 为 false（即缓冲区中没有 token）时，我们才需要处理字符。在这种情况下，我们读取一个字符并适当处理它。我们查找括号、运算符和数字。任何其他字符都会导致调用 error() 从而终止程序：

```
default:
    error("Bad token");
```

error() 函数在 §5.6.3 中有描述，我们在 std_lib_facilities.h 中使其可用。

我们必须决定如何表示不同种类的 Token；也就是说，我们必须为成员 kind 选择值。为了简单和易于调试，我们决定让 Token 的 kind 就是括号和运算符本身。这导致对括号和运算符进行极其简单的处理：

```
case '(': case ')': case '+': case '-': case '*': case '/':
    return Token(ch);          // let each character represent itself
```

老实说，在我们的第一个版本中，我们忘记了用于“打印”的 ';' 和用于“退出”的 'q'。直到我们在第二个解决方案中需要它们时才添加它们。

## 6.8.3 读取数字

现在我们只需要处理数字。这实际上并不那么容易。我们如何真正找到 123 的值？嗯，那是 100+20+3，但 12.44 呢，我们应该接受科学计数法吗，例如 12.34e5？我们可以花几小时或几天来把这做对，但幸运的是，我们不必这样做。输入流知道 C++ 字面量长什么样，以及如何将它们转换为 double 类型的值。我们所要做的就是想办法在 get() 内部告诉 cin 为我们做这件事：

```
case '.':
case '0': case '1': case '2': case '3': case '4':
case '5': case '6': case '7': case '8': case '9':
    {
        cin.putback(ch);         // put digit back into the input stream
        double val;
        cin >> val;              // read a floating-point number
        return Token('8',val);   // let '8' represent "a number"
    }
```

我们——有些武断地——选择了 '8' 来在 Token 中表示“一个数字”。

我们如何知道一个数字即将到来？嗯，如果我们根据经验猜测或查阅 C++ 参考（例如，附录 A），我们会发现数值字面量必须以数字或 .（小数点）开头。因此，我们对此进行测试。接下来，我们想让 cin 读取数字，但我们已经读取了第一个字符（一个数字或点），所以只是让 cin 处理其余部分会给出错误的结果。我们可以尝试将第一个字符的值与 cin 读取的“其余部分”的值结合起来；例如，如果有人输入了 123，我们会得到 1，cin 会读取 23，我们必须将 100 加到 23 上。真糟糕！而这只是一个简单的情况。幸运的是（并非偶然），cin 的工作方式很像 Token_stream，因为你可以将一个字符放回到它中。因此，与其进行任何复杂的算术运算，不如我们只需将初始字符放回到 cin 中，然后让 cin 读取整个数字。

请注意，我们一次又一次地避免进行复杂的工作，而是寻找更简单的解决方案——通常依赖于库设施。这就是编程的本质；不断寻求简单。有时这——有些戏谑地——被表述为“好程序员是懒惰的。”就这个意义上说（并且仅就这个意义上说），我们应该“懒惰”；如果我们能找到编写更少代码的方法，为什么要写大量代码呢？

## 6.9 程序结构

有时，谚语说，看不见森林只见树木。同样，当查看程序的所有函数、类等时，很容易忽略整个程序。因此，让我们看看省略了细节的程序：

```
#include "std_lib_facilities.h"

class Token { /* ... */ };
class Token_stream { /* ... */ };

void Token_stream::putback(Token t) { /* ... */ }
Token Token_stream::get() { /* ... */ }

Token_stream ts; // provides get() and putback()
double expression() // declaration so that primary() can call expression()

double primary() { /* ... */ } // deal with numbers and parentheses
double term() { /* ... */ } // deal with * and /
double expression() { /* ... */ } // deal with + and –

int main() { /* ... */ } // main loop and deal with errors
```

声明的顺序很重要。你不能在声明名称之前使用它，因此 ts 必须在 ts.get() 使用它之前声明，error() 必须在解析器函数之前声明，因为它们都使用它。调用图中有一个有趣的循环：expression() 调用 term()，term() 调用 primary()，primary() 调用 expression()。

