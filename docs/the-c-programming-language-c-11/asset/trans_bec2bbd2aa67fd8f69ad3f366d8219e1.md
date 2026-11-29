

### 4.3.2 输入

标准库提供用于输入的 **istreams**。与 **ostreams** 类似，**istreams** 处理内置类型的字符串表示，并且可以轻松扩展以处理用户定义的类型。

运算符 `>>`（“从中获取”）用作输入运算符；`cin` 是标准输入流。`>>` 右操作数的类型决定接受什么输入以及输入操作的目标是什么。例如：

```cpp
void f()
{
    int i;
    cin >> i;           // read an integer into i

    double d;
    cin >> d;           // read a double-precision floating-point number into d
}
```

这将从标准输入读取一个数字（例如 1234）到整数变量 i，并将一个浮点数（例如 12.34e5）读入双精度浮点变量 d。

通常，我们想要读取一系列字符。一种方便的方法是读入字符串。例如：

```cpp
void hello()
{
    cout << "Please enter your name\n";
    string str;
    cin >> str;
    cout << "Hello, " << str << "\n";
}
```

如果你输入 Eric，响应是：

Hello, Eric!

默认情况下，空白字符（§7.3.2），例如空格，会终止读取，因此如果你输入 Eric Bloodaxe 假装成约克的不幸国王，响应仍然是：

Hello, Eric!

你可以使用 getline() 函数读取整行（包括终止换行符）。例如：

```cpp
void hello_line()
{
    cout << "Please enter your name\n";
    string str;
    getline(cin, str);
    cout << "Hello, " << str << "\n";
}
```

使用此程序，输入 Eric Bloodaxe 会产生所需的输出：

Hello, Eric Bloodaxe!

终止该行的换行符被丢弃，因此 **cin** 已准备好读取下一行输入。

标准字符串具有随内容扩展的良好特性；你不需要预先计算最大尺寸。因此，如果你输入几兆字节的分号，程序会回显几页分号给你。

### 4.3.3 *用户定义类型的 I/O*

除了内置类型和标准 **strings** 的 I/O 之外，**iostream** 库还允许程序员为自己的类型定义 I/O。例如，考虑一个简单的类型 **Entry**，我们可以使用它来表示电话簿中的条目：

```cpp
struct Entry {
    string name;
    int number;
};
```

我们可以定义一个简单的输出运算符，使用 `("name",number)` 格式来写入 **Entry**，该格式类似于我们在代码中用于初始化的格式：

```cpp
ostream& operator<<(ostream& os, const Entry& e)
{
    return os << "[" << e.name << "," << e.number << "]";
}
```

用户定义的输出运算符将其输出流（按引用）作为第一个参数，**Entry** 作为第二个参数。详情请参见 §38.4.2。

相应的输入运算符更复杂，因为它需要检查正确的格式并处理错误：

```cpp
istream& operator>>(istream& is, Entry& e)
{
    // read { "name", number } pair. Note: formatted with { ",", and }
    char c, c2;
    if (is >> c && c == '{' && is >> c2 && c2 == '"') { // start with a "
        string name;
        while (is.get(c) && c != '"') // The default value of a string is the empty string: ""
            name += c; // anything before a " is part of the name

        if (is >> c && c == ',') {
            int number = 0;
            if (is >> number >> c && c == '}') { // read the number and a }
                e = {name, number}; // assign to the entry
                return is;
            }
        }
    }
    is.setf(ios_base::failbit); // Register the failure in the stream
    return is;
}
```

输入操作返回其 **istream** 的引用，可用于测试操作是否成功。例如，当用作条件时，`is >>` 意味着“我们是否成功地从 is 读取到 `c` 中”？

("John Marwood Cleese", 123456)
("Michael Edmund Palin", 987654)

我们可以这样从输入中读取这样的值对到 `Entry` 中：

```cpp
for (Entry ee; cin >> ee; ) // read from cin into ee
    cout << ee << "\n"; // write ee to cout
```

输出是：

```cpp
("John Marwood Cleese", 123456)
("Michael Edmund Palin", 987654)
```

有关为用户定义类型编写输入运算符的更多技术细节和技术，请参见 §38.4.1。有关在字符流中识别模式（正则表达式匹配）的更系统技术，请参见 §5.5 和第 37 章。

## 4.4 容器

大多数计算涉及创建值的集合，然后操作这些集合。将字符读入 `string` 并打印出 `string` 是一个简单的示例。主要用于保存对象的类通常称为 _容器_。为给定任务提供合适的容器，并用有用的基本操作支持它们，是构建任何程序的重要步骤。

为了说明标准库容器，考虑一个用于保存姓名和电话号码的简单程序。对于不同背景的人来说，不同的方法看起来“简单而明显”。§4.3.3 中的 `Entry` 类可用于保存简单的电话簿条目。在这里，我们故意忽略了许多现实世界的复杂性，例如许多电话号码没有简单的 32 位 `int` 表示这一事实。

### 4.4.1 vector

最有用的标准库容器是 `vector`。`vector` 是给定类型元素的序列。元素在内存中连续存储：

![](img/998771956065977f4779cce408a47b13_109_0.png)

§3.2.2 和 §3.4 中的 `vector` 示例让人对 `vector` 的实现有所了解，§13.6 和 §31.4 提供了详尽的讨论。

我们可以用一组元素类型的值来初始化 vector：

```cpp
vector<Entry> phone_book = {
    {"David Hume", 123456},
    {"Karl Popper", 234567},
    {"Bertrand Arthur William Russell", 345678}
};
```

元素可以通过下标访问：

```cpp
void print_book(const vector<Entry>& book)
{
    for (int i = 0; i < book.size(); ++i)
        cout << book[i] << '\n';
}
```

与往常一样，索引从 0 开始，因此 book[0] 保存 David Hume 的条目。vector 成员函数 size() 给出元素的数量。

vector 的元素构成一个范围，因此我们可以使用范围-for 循环（§2.2.5）：

```cpp
void print_book(const vector<Entry>& book)
{
    for (const auto& x : book)     // for "auto" see §2.2.2
        cout << x << '\n';
}
```

当我们定义 vector 时，我们给它一个初始大小（初始元素数量）：

```cpp
vector<int> v1 = {1, 2, 3, 4};    // size is 4
vector<string> v2;                // size is 0
vector<Shape*> v3(23);            // size is 23; initial element value: nullptr
vector<double> v4(32, 9.9);        // size is 32; initial element value: 9.9
```

显式大小用普通括号括起来，例如 (23)，默认情况下元素被初始化为元素类型的默认值（例如，指针为 nullptr，数字为 0）。如果你不想要默认值，可以将其作为第二个参数指定（例如，v4 的 32 个元素为 9.9）。

初始大小可以更改。vector 上最有用的操作之一是 push_back()，它在 vector 末尾添加一个新元素，使其大小增加 1。例如：

```cpp
void input()
{
    for (Entry e; cin >> e;)
        phone_book.push_back(e);
}
```

这将从标准输入读取 Entry 到 phone_book，直到到达输入结束（例如，文件末尾）或输入操作遇到格式错误。标准库 vector 的实现使得通过重复 push_back() 增长 vector 非常高效。

vector 可以在赋值和初始化中复制。例如：

```cpp
vector<Entry> book2 = phone_book;
```

**vectors** 的复制和移动由构造函数和赋值运算符实现，如 §3.3 所述。赋值 **vector** 涉及复制其元素。因此，在初始化 book2 和 phone_book 后，它们分别保存电话簿中每个 **Entry** 的独立副本。当 **vector** 保存许多元素时，这种看似无害的赋值和初始化可能代价高昂。在不希望复制的地方，应使用引用或指针（§7.2、§7.7）或移动操作（§3.3.2、§17.5.2）。

#### 4.4.1.1 元素

像所有标准库容器一样，**vector** 是某种类型 **T** 的元素容器，即 **vector<T>**。几乎任何类型都可以作为元素类型；内置数值类型（如 **char**、**int** 和 **double**）、用户定义类型（如 **string**、**Entry**、**list<int>** 和 **Matrix<double,2>**）以及指针（如 **const char\***、**Shape\*** 和 **double\***）。当你插入新元素时，其值会被复制到容器中。例如，当你将值为 **7** 的整数放入容器时，生成的元素确实具有值 **7**。该元素不是指向包含 **7** 的某个对象的引用或指针。这使得容器紧凑且访问速度快。对于关心内存大小和运行时性能的人来说，这至关重要。

#### 4.4.1.2 范围检查

标准库 **vector** 不保证范围检查（§31.2.2）。例如：

```cpp
void silly(vector<Entry>& book)
{
    int i = book[book.size()];    // book.size() is out of range
    // ...
}
```

该初始化可能会将某个随机值放入 **i** 而不是报错。这是不可取的，越界错误是常见问题。因此，我经常使用 **vector** 的一个简单范围检查改编版：

```cpp
template<typename T>
class Vec : public std::vector<T> {
public:
    using vector<T>::vector; // use the constructors from vector (under the name Vec); see §20.3.5.1

    T& operator[](int i)                 // range check
        { return vector<T>::at(i); }

    const T& operator[](int i) const     // range check const objects; §3.2.1.1
        { return vector<T>::at(i); }
};
```

**Vec** 从 **vector** 继承所有内容，除了它重新定义以执行范围检查的下标操作。**at()** 操作是 **vector** 的下标操作，如果其参数超出 **vector** 的范围，则会抛出类型为 **out_of_range** 的异常（§2.4.3.1、§31.2.2）。

