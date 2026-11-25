

| 操作 | 描述 |
| :--- | :--- |
| s1 = s2 | 将 s2 赋值给 s1；s2 可以是字符串或 C 风格字符串。 |
| s += x | 在末尾添加 x；x 可以是字符、字符串或 C 风格字符串。 |
| s[i] | 下标访问。 |
| s1+s2 | 连接；结果字符串中的字符将是 s1 中字符的副本，后跟 s2 中字符的副本。 |
| s1==s2 | 比较字符串值；s1 或 s2（但不能同时是）可以是 C 风格字符串。!= 亦同。 |
| s1<s2 | 对字符串值进行字典序比较；s1 或 s2（但不能同时是）可以是 C 风格字符串。>、>= 和 <= 亦同。 |
| s.size() | s 中的字符数。 |
| s.length() | s 中的字符数。 |
| s.c_str() | s 中字符的 C 风格版本。 |
| s.begin() | 指向第一个字符的迭代器。 |
| s.end() | 指向 s 末尾之后一个位置的迭代器。 |
| s.insert(pos,x) | 在 s[pos] 之前插入 x；x 可以是字符串或 C 风格字符串。s 会扩展以容纳来自 x 的字符。 |
| s.append(x) | 在 s 的最后一个字符之后插入 x；x 可以是字符串或 C 风格字符串。s 会扩展以容纳来自 x 的字符。 |
| s.erase(pos) | 从 s[pos] 开始移除 s 的尾部字符；s 的大小变为 pos。 |
| s.erase(pos,n) | 从 s[pos] 开始移除 n 个字符。s 的大小变为 max(pos,size-n)。 |
| pos = s.find(x) | 在 s 中查找 x；x 可以是字符、字符串或 C 风格字符串；pos 是找到的第一个字符的索引，或 string::npos（s 末尾之外的位置）。 |
| in>>s | 从 in 读取一个由空白分隔的单词到 s 中。 |
| getline(in,s) | 从 in 读取一行到 s 中。 |
| out<<s | 将 s 写入 out。 |

I/O 操作在第 10 章和第 11 章中有说明，并在 §23.3 中总结。请注意，向字符串输入的操作会根据需要扩展字符串，因此不会发生溢出。

insert() 和 append() 操作可能会移动字符以腾出空间容纳新字符。erase() 操作会将字符在字符串中“前移”，以确保擦除字符的位置没有留下空隙。

标准库 `string` 实际上是一个名为 `basic_string` 的模板，支持多种字符集，例如 Unicode，提供成千上万个字符（除了“普通字符”之外，还包括 £、Ω、μ、δ、© 和 ¿ 等）。例如，如果你有一个持有 Unicode 字符的类型（如 Unicode），你可以写

```
basic_string<Unicode> a_unicode_string;
```

我们一直使用的标准 `string`，`string`，只是普通 char 的 `basic_string`：

```
using string = basic_string<char>; // string means basic_string<char>
```

我们在此不涉及 Unicode 字符或 Unicode 字符串，但如果你需要它们，可以自行查阅，你会发现它们可以像普通字符和字符串一样被处理（由语言、`string`、`iostream` 和正则表达式处理）。如果你需要使用 Unicode 字符，最好向有经验的人请教；要使代码有用，你的代码不仅要遵循语言规则，还要遵循一些系统约定。

在文本处理的上下文中，重要的是几乎任何东西都可以表示为字符串。例如，在此页面上，数字 12.333 被表示为六个字符的字符串（周围有空白）。如果我们读取这个数字，必须先将这些字符转换为浮点数，然后才能对该数字进行算术运算。这就产生了将值转换为字符串和将字符串转换为值的需求。在 §11.4 中，我们了解了如何使用 `ostringstream` 将整数转换为 `string`。此技术可以推广到任何带有 `<<` 运算符的类型：

```
template<typename T> string to_string(const T& t)
{
    ostringstream os;
    os << t;
    return os.str();
}
```

例如：

```
string s1 = to_string(12.333);
string s2 = to_string(1+4*6-99/7);
```

`s1` 的值现在是 "12.333"，`s2` 的值是 "17"。事实上，`to_string()` 不仅可用于数值，还可用于任何带有 `<<` 运算符的类 `T`。

相反的转换，从字符串到数值，同样容易且同样有用：

```
struct bad_from_string : std::bad_cast { // class for reporting string conversions
    const char* what() const override
    {
        return "bad cast from string";
    }
};
```

```
template<typename T> T from_string(const string& s)
{
    istringstream is (s);
    T t;
    if (!(is >> t)) throw bad_from_string();
    return t;
}
```

例如：

```
double d = from_string<double>("12.333");

void do_something(const string& s)
try
{
    int i = from_string<int>(s);
    // ...
}
catch (bad_from_string e) {
    error("bad input string", s);
}
```

from_string() 相比 to_string() 增加的复杂性在于，字符串可以表示多种类型的值。这意味着我们必须说明要从字符串中提取哪种类型的值。这也意味着我们正在查看的字符串可能不包含我们期望的类型的值的表示。例如：

```
int d = from_string<int>("Mary had a little lamb"); // oops!
```

因此存在出错的可能性，我们已通过异常 bad_from_string 来表示。在 §23.9 中，我们演示了 from_string()（或等效函数）对于严肃的文本处理至关重要，因为我们需要从文本字段中提取数值。在 §16.4.3 中，我们了解了等效函数 get_int() 如何在 GUI 代码中使用。

请注意 to_string() 和 from_string() 在功能上相似。事实上，它们大致互为逆运算；也就是说（忽略空白、舍入等细节），对于每个“合理的类型 T”，我们有

```
s=to_string(from_string<T>(s)) // for all s
```

和

```
t=from_string<T>(to_string(t)) // for all t
```

这里，“合理”意味着 T 应该有默认构造函数、>> 运算符和匹配的 << 运算符定义。

还要注意，to_string() 和 from_string() 的实现都使用字符串流来完成所有繁重工作。这一观察已被用于定义任何两个带有匹配 << 和 >> 运算符的类型之间的通用转换操作：

```
template<typename Target, typename Source>
Target toSource(Source arg)
{
    stringstream interpreter;
    Target result;
    if (!(interpreter << arg)) // write arg into stream
        throw runtime_error("to<> failed");
    else if (!(interpreter >> result)) // read result from stream
        throw runtime_error("to<> failed");
    else if (!(interpreter >> std::ws).eof()) // stuff left in stream!
        throw runtime_error("to<> failed");
    return result;
}
```

这个巧妙的 !(interpreter>>std::ws).eof() 会读取在从字符串流中提取结果后可能留下的任何空白。允许有空白，但输入中不应有更多字符，我们可以通过查看是否处于“文件末尾”来检查这一点。因此，如果我们尝试从字符串读取 int，"123" 和 "123 " 都会成功，但 "123x" 会因最后一次检查而失败。

## 23.3 I/O streams

考虑到字符串与其他类型之间的联系，我们来到了 I/O 流。I/O 流库不仅执行输入和输出，还在字符串格式和内存中的类型之间执行转换。标准库 I/O 流提供读取、写入和格式化字符字符串的设施。iostream 库在第 10 章和第 11 章中有说明，因此这里我们只做总结：

| 流 I/O | |
|---|---|
| `in >> x` | 根据 `x` 的类型，从 `in` 读取到 `x` 中。 |
| `out << x` | 根据 `x` 的类型，将 `x` 写入 `out`。 |
| `in.get(c)` | 从 `in` 读取一个字符到 `c` 中。 |
| `getline(in,s)` | 从 `in` 读取一行到字符串 `s` 中。 |

标准流被组织成一个类层次结构（§14.3）：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_888_0.png)

这些类共同为我们提供了向文件和字符串（以及任何可以看起来像文件或字符串的东西，例如键盘和屏幕；参见第 10 章）进行 I/O 的能力。如第 10 章和第 11 章所述，`iostream`s 提供了完善的格式化设施。这些章节指示继承（参见 §14.3），因此，例如，`stringstream` 可以用作 `istream`、`ostream` 或 `iostream`。

与 `string` 类似，`iostream`s 可以与更大的字符集（如 Unicode）一起使用，就像普通字符一样。请再次注意，如果你需要使用 Unicode I/O，最好向有经验的人请教；要使代码有用，你的代码不仅要遵循语言规则，还要遵循一些系统约定。

## 23.4 Maps

关联数组（映射、哈希表）对于大量文本处理至关重要（双关语）。原因很简单：当我们处理文本时，我们会收集信息，

