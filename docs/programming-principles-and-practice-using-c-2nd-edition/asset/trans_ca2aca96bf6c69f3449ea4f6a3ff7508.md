
## 3.3 输入与类型

输入操作 >>（“从中获取”）对类型敏感：也就是说，它根据你读入的变量的类型进行读取。例如：

```cpp
// read name and age
int main()
{
    cout << "Please enter your first name and age\n";
    string first_name; // string variable
    int age; // integer variable
    cin >> first_name; // read a string
    cin >> age; // read an integer
    cout << "Hello, " << first_name << " (age " << age << ")\n";
}
```

因此，如果你输入 Carlos 22，>> 运算符会将 Carlos 读入 first_name，将 22 读入 age，并产生以下输出：

Hello, Carlos (age 22)

为什么它不会将（全部）Carlos 22 读入 first_name？因为，按照惯例，字符串的读取由所谓的空白字符终止，即空格、换行和制表符。否则，>> 默认会忽略空白字符。例如，在要读取的数字前可以添加任意多个空格；>> 会跳过它们并读取数字。

如果你输入 22 Carlos，你会看到一些在你思考之前可能令人惊讶的事情。22 会被读入 first_name，毕竟 22 是一串字符。另一方面，Carlos 不是整数，因此不会被读取。输出将是 22，后跟 (age 后跟 0（pre-2011 ISO C++ 标准实现可能会给出随机数，例如 -96739）。为什么？你没有给 age 赋初始值，也没有成功将值读入它。因此，你得到的是值输入运算符 >> 提供的任何值。在 §10.6 中，我们将探讨处理“输入格式错误”的方法。目前，让我们只是初始化 age，以便在输入失败时获得可预测的值：

```cpp
// read name and age (2nd version)
int main()
{
    cout << "Please enter your first name and age\n";
    string first_name = "???";    // string variable
    int age = 0;              // ????? means "don't know the name")
    cin >> first_name >> age; // read a string followed by an integer
    cout << "Hello, " << first_name << " (age " << age << ")\n";
}
```

现在输入 22 Carlos 将输出

```cpp
Hello, 22 (age 0)
```

请注意，我们可以在单个输入语句中读取多个值，就像可以在单个输出语句中写入多个值一样。还请注意，<< 对类型也敏感，就像 >> 一样，因此我们可以输出 int 变量 age，以及字符串变量 first_name 和字符串字面量 "Hello、"、" (age " 和 ")"。

使用 >> 读取字符串时，（默认）由空白字符终止；也就是说，它读取一个单词。但有时，我们想读取多个单词。当然，有很多方法可以做到这一点。例如，我们可以这样读取由两个单词组成的姓名：

```cpp
int main()
{
    cout << "Please enter your first and second names\n";
    string first;
    string second;
    cin >> first >> second;    // read two strings
    cout << "Hello, " << first << " " << second << '\n';
}
```

我们只是使用了两次 >>，每个名字一次。当我们想将名字写入输出时，必须在它们之间插入一个空格。

### 试试看

运行“姓名和年龄”示例。然后，修改它以以月为单位输出年龄：以年读取输入，并乘以 12（使用 * 运算符）。将年龄读入 double，以允许那些为自己五岁半而不是仅仅五岁而感到非常自豪的儿童。

## 3.4 操作与运算符

除了指定可以存储在变量中的值之外，变量的类型还决定了我们可以对其应用哪些操作以及它们的含义。例如：

```cpp
int count;
cin >> count; // >> reads an integer into count
string name;
cin >> name; // >> reads a string into name
int c2 = count+2; // + adds integers
string s2 = name + " Jr."; // + appends characters
int c3 = count-2; // – subtracts integers
string s3 = name - " Jr."; // error – isn’t defined for strings
```

所谓“错误”，是指编译器会拒绝尝试对字符串进行减法的程序。编译器确切知道哪些操作可以应用于每个变量，因此可以防止许多错误。但是，编译器不知道哪些操作对你来说对哪些值有意义，因此它会欣然接受合法操作，即使其结果在你看来可能很荒谬。例如：

```cpp
int age = -100;
```

对你来说，年龄不能为负数（为什么？）可能显而易见，但没有人告诉编译器，因此它会为该定义生成代码。

下面是一些常见且有用类型的有用运算符表格：

| | 布尔型 | 字符型 | 整型 | 双精度浮点型 | 字符串 |
|---|---|---|---|---|---|
| 赋值 | = | = | = | = | = |
| 加法 | | | + | + | |
| 连接 | | | | | + |
| 减法 | | | - | - | |
| 乘法 | | | * | * | |
| 除法 | | | / | / | |
| 取余（模） | | | % | | |
| 自增 1 | | | ++ | ++ | |
| 自减 1 | | | -- | -- | |
| 增加 n | | | += n | += n | |
| 追加到末尾 | | | | | += |
| 减少 n | | | -= n | -= n | |
| 乘并赋值 | | | *= | *= | |
| 除并赋值 | | | /= | /= | |
| 取余并赋值 | | | %= | | |
| 从 s 读入 x | s >> x | s >> x | s >> x | s >> x | s >> x |
| 将 x 写入 s | s << x | s << x | s << x | s << x | s << x |
| 相等 | == | == | == | == | == |
| 不相等 | != | != | != | != | != |
| 大于 | > | > | > | > | > |
| 大于等于 | >= | >= | >= | >= | >= |
| 小于 | < | < | < | < | < |
| 小于等于 | <= | <= | <= | <= | <= |

空白方格表示该操作对某个类型不可直接用（尽管可能有间接使用该操作的方法；参见 §3.9.1）。我们将在后面解释这些操作及更多内容。这里的关键点是，有很多有用的运算符，并且它们的含义对于相似类型往往是相同的。

让我们尝试一个涉及浮点数的示例：

```cpp
// simple program to exercise operators
int main()
{
    cout << "Please enter a floating-point value: ";
    double n;
    cin >> n;
    cout << "n == " << n
    << "\nn+1 == " << n+1
    << "three times n == " << 3*n
    << "twice n == " << n+n
    << "n squared == " << n*n
    << "half of n == " << n/2
    << "square root of n == " << sqrt(n)
    << "\n"; // name for newline ('end of line') in output
}
```

显然，常见的算术运算具有我们从小学就熟知的常规记法和含义。当然，我们可能想对浮点数做的并非所有事情，例如求平方根，都可以作为运算符使用。许多操作以命名函数的形式表示。在此，我们使用标准库中的 `sqrt()` 来获取 `n` 的平方根：`sqrt(n)`。这种记法在数学中很常见。我们将在后面使用函数，并在 §4.5 和 §8.5 中详细讨论它们。

### 试试看

运行这个小程序。然后，修改它以读取 `int` 而不是 `double`。请注意，`sqrt()` 未为 `int` 定义，因此将 `n` 赋值给 `double` 并对其取 `sqrt()`。此外，还要“练习”其他一些操作。请注意，对于 int，`/` 是整数除法，% 是取余（模），因此 5/2 是 2（而不是 2.5 或 3），5%2 是 1。整数 `*`、`/` 和 % 的定义保证，对于两个正整数 a 和 b，有 `a/b * b + a%b == a`。

字符串的运算符较少，但如我们在第 23 章中将看到的，它们有大量命名操作。然而，它们拥有的运算符可以按惯例使用。例如：

```cpp
// read first and second name
int main()
{
    cout << "Please enter your first and second names\n";
    string first;
    string second;
    cin >> first >> second;        // read two strings
    string name = first + ' ' + second;  // concatenate strings
    cout << "Hello, " << name << '\n';
}
```

对于字符串，+ 表示连接；也就是说，当 s1 和 s2 为字符串时，s1+s2 是一个字符串，其中 s1 的字符后跟 s2 的字符。例如，如果 s1 的值为 "Hello"，s2 的值为 "World"，则 s1+s2 的值为 "HelloWorld"。字符串比较特别有用：

```cpp
// read and compare names .
int main()
{
    cout << "Please enter two names\n";
    string first;
    string second;
```
