
-   **begin()** 和 **end()** 分别给出指向第一个元素和尾后（最后一个元素之后）位置的迭代器。

-   **push_back()** 可用于（高效地）向 **vector**、**forward_list**、**list** 及其他容器的末尾添加元素。

-   **size()** 返回元素个数。

这种记法与语义上的一致性使程序员能够提供新的容器类型，其使用方式与标准容器非常相似。带范围检查的 vector，即 **Vector**（§2.3.2、§2.4.3.1），就是一个例子。容器接口的一致性也使我们能够独立于具体的容器类型来指定算法。然而，每种容器各有所长，也各有所短。例如，对 **vector** 进行下标访问和遍历既廉价又容易。另一方面，当我们插入或删除元素时，**vector** 的元素会被移动；而 **list** 恰好具有相反的特性。请注意，对于由小元素组成的短序列，**vector** 通常比 **list** 更高效（即使对于 **insert()** 和 **erase()** 也是如此）。我建议将标准库中的 **vector** 作为元素序列的默认类型：你需要有理由才会选择其他类型。

## 4.5 算法

数据结构（如 list 或 vector）本身并不是非常有用。要使用它，我们需要用于基本访问的操作，例如添加和删除元素（**list** 和 **vector** 已提供这些操作）。

此外，我们很少只是把对象存放到容器中。我们会排序、打印、提取子集、删除元素、查找对象等等。因此，标准库在提供最常见的容器类型之外，还提供了针对容器的最常见算法。例如，下面的代码对一个 **vector** 排序，并把每个不重复的 **vector** 元素的一份副本放到一个 list 中：

```
bool operator<(const Entry& x, const Entry& y)
// less than
{
    return x.name<y.name;
    // order Entrys by their names
}

void f(vector<Entry>& vec, list<Entry>& lst)
{
    sort(vec.begin(),vec.end()); // use < for order
    unique_copy(vec.begin(),vec.end(),lst.begin()); // don't copy adjacent equal elements
}
```

标准算法在第 32 章中介绍。它们以元素序列的方式来表达。*序列* 由一对迭代器表示，这对迭代器指定第一个元素和尾后（最后一个元素之后）的位置：

第 4.5 节 算法

迭代器：begin() end()

元素：

在这个例子中，sort() 对由迭代器对 vec.begin() 和 vec.end() 所定义的序列进行排序——而这恰好就是一个 vector 的所有元素。对于写出（输出），你只需指定要写入的第一个元素。如果写入的元素多于一个，紧随该初始元素之后的元素将被覆盖。因此，为避免错误，lst 的元素个数必须至少与 vec 中不重复值的个数一样多。

如果我们想把不重复的元素放到一个新容器中，可以这样写：

```
list<Entry> f(vector<Entry>& vec)
{
    list<Entry> res;
    sort(vec.begin(),vec.end());
    unique_copy(vec.begin(),vec.end(),back_inserter(res)); // append to res
    return res;
}
```

back_inserter() 在容器的末尾添加元素，并扩展容器以为它们腾出空间（§33.2.2）。因此，标准容器加上 back_inserter 就消除了使用容易出错的、显式的 C 风格内存管理（使用 realloc()，§31.5.1）的必要。标准库的 list 有一个移动构造函数（§3.3.2、§17.5.2），使得按值返回 res 是高效的（即使对于包含数千个元素的 list 也是如此）。

如果你觉得诸如 sort(vec.begin(),vec.end()) 这种迭代器对的代码风格很繁琐，你可以定义算法的容器版本，然后写成 sort(vec)（§4.5.6）。

### 4.5.1 迭代器的使用

当你初次接触一个容器时，可以获得几个指向有用元素的迭代器；begin() 和 end() 就是这方面最好的例子。此外，许多算法会返回迭代器。例如，标准算法 find 在序列中查找某个值，并返回指向所找到元素的迭代器：

```
bool has_c(const string& s, char c)
// does s contain the character c?
{
    auto p = find(s.begin(),s.end(),c);
    if (p!=s.end())
        return true;
    else
        return false;
}
```

与许多标准库搜索算法一样，find 返回 end() 表示“未找到”。has_c() 有一个等价的、更简短的定义：

```
bool has_c(const string& s, char c)
// does s contain the character c?
{
    return find(s.begin(),s.end(),c)!=s.end();
}
```

一个更有趣的练习是找出某个字符在字符串中所有出现的位置。我们可以把出现位置的集合作为 **string** 迭代器的 **vector** 返回。返回一个 **vector** 是高效的，因为 **vector** 提供了移动语义（§3.3.1）。假设我们希望修改所找到的位置，我们传入一个非 const 的 string：

```
vector<string::iterator> find_all(string& s, char c)
// find all occurrences of c in s
{
    vector<string::iterator> res;
    for (auto p = s.begin(); p!=s.end(); ++p)
        if (*p==c)
            res.push_back(p);
    return res;
}
```

我们使用常规的循环遍历字符串，用 ++ 每次将迭代器 p 向前移动一个元素，并用解引用运算符 * 查看元素。我们可以这样测试 find_all()：

```
void test()
{
    string m {"Mary had a little lamb"};
    for (auto p : find_all(m,'a'))
        if (*p!='a')
            cerr << "a bug!\n";
}
```

那次 find_all() 调用可以图示如下：

find_all(m,'a')：

-   m: M a
-   r
-   y
-   h
-   a
-   d
-   a
-   l
-   i
-   t
-   t
-   l
-   e
-   l
-   a m b

迭代器和标准算法在任何使用它们有意义的标准容器上都能等效地工作。因此，我们可以把 find_all() 一般化：

```
template<typename C, typename V>
vector<typename C::iterator> find_all(C& c, V v)
// find all occurrences of v in c
{
    vector<typename C::iterator> res;
    for (auto p = c.begin(); p!=c.end(); ++p)
        if (*p==v)
            res.push_back(p);
    return res;
}
```

需要 typename 是为了告诉编译器，C 的 iterator 应当是一个类型，而不是某个类型的值，比如说整数 7。我们可以通过为 Iterator 引入类型别名（§3.4.5）来隐藏这个实现细节：

```
template<typename T>
using Iterator<T> = typename T::iterator;

template<typename C, typename V>
vector<Iterator<C>> find_all(C& c, V v)
// find all occurrences of v in c
{
    vector<Iterator<C>> res;
    for (auto p = c.begin(); p!=c.end(); ++p)
        if (*p==v)
            res.push_back(p);
    return res;
}
```

现在我们可以这样写：

```
void test()
{
    string m {"Mary had a little lamb"};
    for (auto p : find_all(m,'a'))
        // p is a string::iterator
        if (*p!='a')
            cerr << "string bug!\n";
    list<double> ld {1.1, 2.2, 3.3, 1.1};
    for (auto p : find_all(ld,1.1))
        if (*p!=1.1)
            cerr << "list bug!\n";
    vector<string> vs { "red", "blue", "green", "green", "orange",
                        "green" };
    for (auto p : find_all(vs,"green"))
        if (*p=="green")
            cerr << "vector bug!\n";
    for (auto p : find_all(vs,"green"))
        *p = "vert";
}
```

迭代器用于将算法与容器分离。算法通过迭代器操作其数据，而对存储元素的容器一无所知。反之，容器对其元素上操作的算法也一无所知；它所做的只是在被请求时提供迭代器（例如 begin() 和 end()）。这种数据存储与算法相分离的模式带来了非常通用且灵活的软件。

### 4.5.2 迭代器类型

迭代器究竟是什么？任何一个特定的迭代器都是某个类型的对象。然而，迭代器有许多不同的类型，因为迭代器需要持有为特定容器类型完成其工作所必需的信息。这些迭代器类型可以像它们所服务的容器和专门需求那样各不相同。例如，**vector** 的迭代器可以是一个普通指针，因为指针是引用 **vector** 元素的一种相当合理的方式：

迭代器：

-   p
-   vector:
-   P
-   i
-   e
-   t
-   H
-   e
-   i
-   n

或者，**vector** 迭代器也可以实现为指向 **vector** 的指针加上一个索引：迭代器：
