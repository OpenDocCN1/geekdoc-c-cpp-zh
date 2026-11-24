
我们系统地将这种测试用于 STL 算法。
因为标准库提供了一个 list，我们不会在此深入探讨其实现。相反，我们将简要了解 list 的用途（如果你对 list 的实现细节感兴趣，请参见练习 12–14）。

## 20.5 再次概括 vector

显然，从 §20.3–4 的示例可以看出，标准库 vector 具有 iterator 成员类型以及 begin() 和 end() 成员函数（与 std::list 类似）。然而，我们在第 19 章中并未为我们的 vector 提供这些。要使不同容器在 §20.3 所介绍的 STL 泛型编程风格中或多或少可以互换，究竟需要什么？首先，我们将概述解决方案（为简化起见忽略分配器），然后加以说明：

```
template<class T> class vector {
public:
    typedef unsigned long size_type;
    typedef T value_type;
    typedef T* iterator;
    typedef const T* const_iterator;

    // ...

    iterator begin();
    const_iterator begin() const;
    iterator end();
    const_iterator end() const;

    size_type size();

    // ...
};
```

typedef 为类型创建别名；也就是说，对于我们的 vector，iterator 是我们选择用作迭代器的类型（即 T*）的同义词、另一个名称。现在，对于名为 v 的 vector，我们可以写

```
vector<int>::iterator p = find(v.begin(), v.end(),32);
```

和

```
for (vector<int>::size_type i = 0; i<v.size(); ++i) cout << v[i] << '\n';
```

关键是，编写这段代码时，我们实际上不需要知道 `iterator` 和 `size_type` 分别指代什么类型。特别是，上述代码之所以能运行，是因为它是用 `iterator` 和 `size_type` 来表达的，因此它适用于那些 `size_type` 不是 `unsigned long`（在许多嵌入式系统处理器上并非如此）且 `iterator` 不是普通指针而是一个类（在大多数流行的 C++ 实现中也是如此）的 vector。

标准以类似方式定义了 `list` 和其他标准容器。例如：

```
template<class Elem> class list {
    public:
        class Link;
        typedef unsigned long size_type;
        typedef Elem value_type;
        class iterator; // see §20.4.2
        class const_iterator; // like iterator,
                            // but not allowing writes to elements

    // ...

    iterator begin();
    const_iterator begin() const;
    iterator end();
    const_iterator end() const;

    size_type size();

    // ...
};

```

这样一来，我们就可以编写不关心使用的是 `list` 还是 `vector` 的代码。所有标准库算法都是根据这些成员类型名称（例如 `iterator` 和 `size_type`）来定义的，因此它们不会不必要地依赖于容器的实现，或依赖于它们操作的确切容器类型（参见第 21 章）。

## 20.6 示例：一个简单的文本编辑器

list 的基本特征是，你可以添加和删除元素，而无需移动 list 中的其他元素。让我们尝试一个简单的示例来说明这一点。考虑如何在简单的文本编辑器中表示文本文档的字符。该表示应使文档上的操作简单且相当高效。

哪些操作？假设文档能够装入计算机的主内存。这样一来，我们就可以选择任何适合我们的表示方式，并在想要将其存储到文件时将其简单地转换为字节流。同样，我们可以从文件读取字节流并将其转换为内存中的表示。决定了这一点，我们就可以专注于选择一个方便的内存表示方式。基本上，我们的表示必须很好地支持五件事：

- 从输入的字节流构建它
- 插入一个或多个字符
- 删除一个或多个字符
- 搜索字符串
- 生成用于输出到文件或屏幕的字节流

最简单的表示方式是 vector<char>。然而，要添加或删除一个字符，我们将不得不移动文档中每个后续字符。请考虑：

> **这是一个非常长文档的开头。**
> **那里有很多……**

我们可以添加所需的 t 以得到

> **这是一个非常长文档的开头。**
> **那里有很多……**

然而，如果这些字符存储在一个 vector<char> 中，我们将不得不将从 h 开始的每个字符向右移动一个位置。这可能涉及大量复制。事实上，对于一个 70,000 字符长的文档（如本章，计算空格），我们平均需要移动 35,000 个字符来插入或删除一个字符。由此产生的实时延迟可能会让用户注意到并感到烦恼。因此，我们将表示“分解”为“块”，以便我们可以更改文档的一部分而无需移动大量字符。我们将文档表示为“行”的 list，即 list<Line>，其中 Line 是 vector<char>。例如：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_734_0.png)

现在，当我们插入那个 t 时，我们只需移动该行上其余的字符。此外，在需要时，我们可以添加新行而无需移动任何字符。例如，我们可以在 “document.” 之后插入 “This is a new line.” 以得到

```
This is the start of a very long document.
This is a new line.
There are lots of . . .
```

我们所需要做的就是在中间插入一条新的“行”：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_735_0.png)

在列表中能够插入新链接而无需移动现有链接之所以在逻辑上很重要，是因为我们可能有指向这些链接的迭代器，或者指向这些链接中对象的指针（和引用）。此类迭代器和指针不受行的插入或删除的影响。例如，文字处理器可能会保留一个 `vector<list<line>::iterator>`，其中包含指向当前文档中每个标题和副标题开头的迭代器：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_735_1.png)

我们可以向 “paragraph 20.2” 添加行，而不会使指向 “paragraph 20.3” 的迭代器失效。

总之，出于逻辑和性能原因，我们使用行的 list，而不是行的 `vector` 或所有字符的 `vector`。请注意，这些原因适用的情况相当罕见，因此 “默认情况下，使用 `vector`” 的经验法则仍然成立。你需要一个特定的理由来偏爱 `list` 而非 `vector`——即使你认为自己的数据是元素列表！（参见 §20.7。）list 是一个逻辑概念，你可以在程序中将其表示为（链表）list 或 vector。与我们日常的 list 概念（例如待办事项列表、购物清单或日程表）最接近的 STL 类比是序列，而大多数序列最好表示为 vector。

### 20.6.1 行

我们如何决定文档中什么是 “行”？有三个明显的选择：

- 1. 依赖用户输入中的换行符指示符（例如，`"\n"`）。
- 2. 以某种方式解析文档并使用某种 “自然” 标点符号（例如，.-）。
- 3. 将任何超过给定长度（例如，50 个字符）的行拆分为两行。

无疑还有一些不太明显的选择。为简单起见，我们在此使用方案 1。

我们将在编辑器中将文档表示为 Document 类的一个对象。剔除所有改进后，我们的文档类型如下所示：

```
typedef vector<char> Line; // a line is a vector of characters

struct Document {
    list<Line> line; // a document is a list of lines
    // line[i] is the ith line
    Document() { line.push_back(Line()); }
};
```

每个 Document 最初都有一个空行：Document 的构造函数创建一个空行并将其推入行列表中。

读取并拆分为行可以这样完成：

```
istream& operator>>(istream& is, Document& d)
{
    char ch;
    while (is>>ch) {
        d.line.back().push_back(ch); // add the character
        if (ch=='\n')
            d.line.push_back(Line()); // add another line
    }
    return is;
}
```
