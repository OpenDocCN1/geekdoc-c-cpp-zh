
## 《C++ 之旅：容器与算法》

## 第 4 章

### 精选标准库头文件（续）

- §35.2 §iso.20.11.2
- `<cmath>` sqrt(), pow()
- §40.3 §iso.26.8
- `<complex>` complex, sqrt(), pow()
- §40.4 §iso.26.8
- `<fstream>` fstream, ifstream, ofstream
- §38.2.1 §iso.27.9.1
- `<future>` future, promise
- §5.3.5 §iso.30.6
- `<iostream>` istream, ostream, cin, cout
- §38.1 §iso.27.4
- `<map>` map, multimap
- §31.4.3 §iso.23.4.4
- `<memory>` unique_ptr, shared_ptr, allocator
- §5.2.1 §iso.20.6
- `<random>` default_random_engine, normal_distribution
- §40.7 §iso.26.5
- `<regex>` regex, smatch
- 第 37 章
- §iso.28.8
- `<string>` string, basic_string
- 第 36 章
- §iso.21.3
- `<set>` set, multiset
- §31.4.3 §iso.23.4.6
- `<sstream>` istringstream, ostringstream
- §38.2.2 §iso.27.8
- `<thread>` thread
- §5.3.1 §iso.30.3
- `<unordered_map>` unordered_map, unordered_multimap
- §31.4.3.2 §iso.23.5.4
- `<utility>` move(), swap(), pair
- §35.5 §iso.20.1
- `<vector>` vector
- §31.4 §iso.23.3.6

此列表远非完整；更多信息请参见 §30.2。

### 4.2 字符串

标准库提供了一种字符串类型来补充字符串字面量。string 类型提供了各种有用的字符串操作，例如拼接。例如：string compose(const string& name, const string& domain)

```
{
return name + '@' + domain;
}
```

```
auto addr = compose("dmr","bell-labs.com");
```

这里，addr 被初始化为字符序列 dmr@bell-labs.com。字符串的“加法”意味着拼接。你可以将字符串、字符串字面量、C 风格字符串或字符拼接到字符串上。标准 string 具有移动构造函数，因此即使按值返回长字符串也是高效的（§3.3.2）。

在许多应用中，最常见的拼接形式是在字符串末尾添加内容。这由 += 操作直接支持。例如：void m2(string& s1, string& s2)

```
{
s1 = s1 + '\n'; // append newline
s2 += '\n';
// append newline
}
```

向 **字符串** 末尾添加内容的两种方式在语义上等价，但我更喜欢后者，因为它更明确地表明其作用，更简洁，并且可能更高效。

**字符串** 是可变的。除了 = 和 += 之外，还支持下标（使用 []）和子串操作。标准库 **字符串** 在第 36 章中有描述。除其他有用特性外，它还提供了操作子串的能力。例如：

```
string name = "Niels Stroustrup";
void m3()
{
    string s = name.substr(6,10);
    // s = "Stroustrup"
    name.replace(0,5,"nicholas"); // name becomes "nicholas Stroustrup"
    name[0] = toupper(name[0]);
    // name becomes "Nicholas Stroustrup"
}
```

substr() 操作返回一个字符串，它是其参数所指示子串的副本。

第一个参数是字符串中的索引（位置），第二个参数是所需子串的长度。由于索引从 0 开始，s 得到值 Stroustrup。

replace() 操作用一个值替换子串。在此例中，从 0 开始、长度为 5 的子串是 Niels；它被替换为 nicholas。最后，我将首字母替换为其大写形式。因此，name 的最终值是 Nicholas Stroustrup。注意，替换字符串不必与其所替换的子串大小相同。

自然，字符串可以彼此比较，也可以与字符串字面量比较。例如：string incantation;

```
void respond(const string& answer)
{
    if (answer == incantation) {
        // perform magic
    }
    else if (answer == "yes") {
        // ...
    }
    // ...
}
```

字符串库在第 36 章中有描述。实现 string 的最常用技术见 String 示例（§19.3）。

### 4.3 流 I/O

标准库通过 iostream 库提供格式化的字符输入和输出。

输入操作是有类型的，并且可扩展以处理用户定义类型。本节是对 iostream 用法的非常简短介绍；第 38 章对 iostream 库设施进行了相当完整的描述。

其他形式的用户交互，例如图形 I/O，由不属于 ISO 标准因此此处不予描述的库处理。

### 4.3.1 输出

I/O 流库为每种内置类型定义了输出。此外，定义用户定义类型的输出很容易（§4.3.3）。运算符 <<（“写入”）用作 ostream 类型对象的输出运算符；cout 是标准输出流，cerr 是用于报告错误的标准流。

默认情况下，写入 cout 的值会被转换为字符序列。例如，要输出十进制数 10，我们可以写：

```
void f()
{
    cout << 10;
}
```

这会在标准输出流上放置字符 1，后跟字符 0。

等价地，我们可以写：

```
void g()
{
    int i {10};
    cout << i;
}
```

不同类型的输出可以以显而易见的方式组合：

```
void h(int i)
{
    cout << "the value of i is ";
    cout << i;
    cout << '\n';
}
```

对于 h(10)，输出将是：

**i 的值是 10**

当输出若干相关项时，人们很快会厌倦重复输出流的名称。

幸运的是，输出表达式的结果本身可用于进一步输出。例如：void h2(int i)

```
{
    cout << "the value of i is " << i << '\n';
}
```

这个 h2() 产生的输出与 h() 相同。

字符常量是用单引号括起来的字符。注意，字符是作为字符而不是作为数值输出的。例如：

```
void k()
{
    int b = 'b'; // note: char implicitly converted to int
    char c = 'c';
    cout << 'a' << b << c;
}
```

字符 'b' 的整数值是 98（在我使用的 C++ 实现所用的 ASCII 编码中），因此这将输出 a98c。

### 4.3.2 输入

标准库提供 istream 用于输入。与 ostream 一样，istream 处理内置类型的字符字符串表示，并且可以轻松扩展以处理用户定义类型。

运算符 >>（“读取”）用作输入运算符；cin 是标准输入流。>> 的右操作数类型决定接受什么输入以及输入操作的目标是什么。例如：

```
void f()
{
    int i;
    cin >> i; // read an integer into i
    double d;
    cin >> d; // read a double-precision floating-point number into d
}
```

这从标准输入读取一个数字（例如 1234）到整数变量 i，并读取一个浮点数（例如 12.34e5）到双精度浮点变量 d。

通常，我们想读取一个字符序列。一种方便的方法是读入一个字符串。例如：

```
void hello()
{
    cout << "Please enter your name\n";
    string str;
    cin >> str;
    cout << "Hello, " << str << "!\n";
}
```

如果你输入 Eric，响应是：

Hello, Eric!

默认情况下，空白字符（§7.3.2），例如空格，会终止读取，因此如果你输入 Eric Bloodaxe 并假装自己是约克那位不幸的国王，响应仍然是：Hello, Eric!

你可以使用 getline() 函数读取一整行（包括终止换行符）。

例如：

```
void hello_line()
{
    cout << "Please enter your name\n";
    string str;
    getline(cin,str);
    cout << "Hello, " << str << "!\n";
}
```

使用此程序，输入 Eric Bloodaxe 会产生所需的输出：

Hello, Eric Bloodaxe!

终止该行的换行符被丢弃，因此 cin 已准备好接收下一输入行。

标准字符串有一个很好的特性，即会扩展以容纳你放入的内容；你不必预先计算最大大小。因此，如果你输入几兆字节的分号，程序会回显给你成页的分号。

### 4.3.3 用户定义类型的 I/O

除了内置类型和标准字符串的 I/O 之外，iostream 库还允许程序员为自己的类型定义 I/O。例如，考虑一个简单的类型 Entry，我们可能用它来表示电话簿中的条目：

```
struct Entry {
    string name;
    int number;
};
```

我们可以定义一个简单的输出运算符，以 `{"name",number}` 格式写入 Entry，该格式类似于我们在代码中用于初始化的格式：

```
ostream& operator<<(ostream& os, const Entry& e)
{
    return os << "{\"" << e.name << "\", \"" << e.number << "\"}";
}
```

用户定义输出运算符将其输出流（按引用）作为第一个参数，并将其作为结果返回。详情见 §38.4.2。
