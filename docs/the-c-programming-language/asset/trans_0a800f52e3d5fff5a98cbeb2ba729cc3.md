

![](img/5a770be110e10d07c9c365ae98349a20_117_0.png)

在这个例子中，sort() 对由迭代器对 vec.begin() 和 vec.end() 所定义的序列进行排序——而这恰好就是向量的全部元素。对于写入（输出），你只需指定要写入的第一个元素。如果写入的元素多于一个，那么紧随该初始元素之后的元素将被覆盖。因此，为避免出错，list 的元素个数必须至少与 vec 中唯一值的个数一样多。

如果我们想把唯一元素放到一个新的容器中，可以这样写：

```cpp
list<Entry> f(vector<Entry>& vec)
{
    list<Entry> res;
    sort(vec.begin(),vec.end());
    unique_copy(vec.begin(),vec.end(),back_inserter(res)); // append to res
    return res;
}
```

back_inserter() 在容器的末尾添加元素，扩展容器以腾出空间容纳它们（§3.2.2）。因此，标准容器加上 back_inserter() 就免除了使用容易出错的、显式的 C 风格内存管理（使用 realloc()）的需要（§31.5.1）。标准库的 list 有一个移动构造函数（§3.3.2、§17.5.2），使得按值返回 res 是高效的（即使对于包含数千个元素的列表也是如此）。

如果你觉得 sort(vec.begin(),vec.end()) 这种迭代器对的代码风格很繁琐，你可以定义算法的容器版本，然后写成 sort(vec)（§4.5.6）。

### 4.5.1 迭代器的使用

当你第一次接触一个容器时，可以获得几个指向有用元素的迭代器；begin() 和 end() 就是最好的例子。此外，许多算法会返回迭代器。例如，标准算法 find 在序列中查找某个值，并返回指向所找到元素的迭代器。

```cpp
bool has_c(const string& s, char c) // does s contain the character c?
{
    auto p = find(s.begin(),s.end(),c);
    if (p!=s.end())
        return true;
    else
        return false;
}
```

与许多标准库搜索算法一样，find 返回 end() 表示“未找到”。has_c() 有一个等价的、更简短的定义：

```cpp
bool has_c(const string& s, char c)  // does s contain the character c?
{
    return find(s.begin(),s.end(),c)!=s.end();
}
```

一个更有趣的练习是找出某个字符在字符串中所有出现的位置。我们可以把出现位置的集合作为 string 迭代器的 vector 返回。返回一个 vector 是高效的，因为 vector 提供了移动语义（§3.3.1）。假设我们希望修改所找到的位置，我们传入一个非 const 的 string：

```cpp
vector<string::iterator> find_all(string& s, char c)  // find all occurrences of c in s
{
    vector<string::iterator> res;
    for (auto p = s.begin(); p!=s.end(); ++p)
        if (*p==c)
            res.push_back(p);
    return res;
}
```

我们使用常规的循环遍历字符串，用 ++ 每次将迭代器 p 向前移动一个元素，并用解引用运算符 * 查看元素。我们可以这样测试 find_all()：

```cpp
void test()
{
    string m ("Mary had a little lamb");
    for (auto p : find_all(m,'a'))
        if (*p=='a')
            cerr << "a bug!\n";
}
```

那次对 find_all() 的调用可以图示如下：

![](img/5a770be110e10d07c9c365ae98349a20_118_0.png)

只要使用得有意义，迭代器和标准算法在每个标准容器上都能同样地工作。因此，我们可以把 find_all() 一般化：

```cpp
template<typename C, typename V>
vector<C::iterator> find_all(C& c, V v)  // find all occurrences of v in c
{
    vector<C::iterator> res;
    for (auto p = c.begin(); p!=c.end(); ++p)
        if (*p==v)
            res.push_back(p);
    return res;
}
```

这里需要 typename 是为了告诉编译器，C 的 iterator 应当是一个类型，而不是某个类型的值，比如说整数 7。我们可以通过为 Iterator 引入一个类型别名（§3.4.5）来隐藏这个实现细节：

```cpp
template<typename T>
using Iterator = typename T::iterator;

template<typename C, typename V>
vector<Iterator<C>> find_all(C& c, V v)   // find all occurrences of v in c
{
    vector<Iterator<C>> res;
    for (auto p = c.begin(); p!=c.end(); ++p)
        if (*p==v)
            res.push_back(p);
    return res;
}
```

现在我们可以这样写：

```cpp
void test()
{
    string m {"Mary had a little lamb"};
    for (auto p : find_all(m,'a'))    // p is a string::iterator
        if (*p!='a')
            cerr << "string bug\n";

    list<double> ld = {1.1, 2.2, 3.3, 1.1};
    for (auto p : find_all(ld,1.1))
        if (*p!=1.1)
            cerr << "list bug\n";

    vector<string> vs = {"red","blue","green","green","orange","green"};
    for (auto p : find_all(vs,"green"))
        if (*p!="green")
            cerr << "vector bug\n";

    for (auto p : find_all(vs,"green"))
        *p = "vert";
}
```

迭代器用于将算法与容器分离。算法通过迭代器操作其数据，而对存储元素的容器一无所知。反之，容器对其元素上操作的算法也一无所知；它所做的只是在被请求时提供迭代器（例如 begin() 和 end()）。这种数据存储与算法相分离的模型带来了非常通用且灵活的软件。

### 4.5.2 迭代器类型

迭代器究竟是什么？任何一个特定的迭代器都是某个类型的对象。然而，迭代器类型有很多种，因为迭代器需要保存为特定容器类型完成其工作所必需的信息。这些迭代器类型可以像它们所服务的容器和专门需求那样各不相同。例如，vector 的迭代器可以是一个普通指针，因为指针是引用 vector 元素的一种相当合理的方式：

![](img/5a770be110e10d07c9c365ae98349a20_120_0.png)

或者，vector 迭代器也可以实现为指向该 vector 的指针加上一个索引：

![](img/5a770be110e10d07c9c365ae98349a20_120_1.png)

使用这样的迭代器就可以进行范围检查。

list 迭代器必须比指向元素的简单指针更复杂，因为一般来说，list 的元素并不知道该 list 的下一个元素在哪里。因此，list 迭代器可能是指向一个链接（link）的指针：

![](img/5a770be110e10d07c9c365ae98349a20_120_2.png)

所有迭代器的共同之处在于它们的语义以及其操作的命名。例如，对任何迭代器应用 ++ 会得到一个指向下一个元素的迭代器。同样，* 得到迭代器所指向的元素。事实上，任何遵守这样几条简单规则的对象都是迭代器（§33.1.4）。此外，用户确实需要知道某个特定迭代器的类型；每个容器都“知道”自己的迭代器类型，并以惯用的名字 iterator 和 const_iterator 提供它们。例如，list<Entry>::iterator 是 list<Entry> 的通用迭代器类型。我们很少需要担心该类型是如何定义的细节。

### 4.5.3 流迭代器

迭代器是处理容器中元素序列的一个通用而又有用的概念。然而，容器并不是我们找到元素序列的唯一地方。例如，输入流产生一个值序列，而我们向输出流写入一个值序列。因此，迭代器的概念可以有益地应用于输入和输出。

要创建一个 ostream 迭代器，我们需要指定将使用哪个流以及写入其中的对象类型。例如：

```cpp
ostream_iterator<string> oo (cout); // write strings to cout
```

对 *oo 赋值的效果是将所赋的值写入 cout。例如：

```cpp
int main()
{
    *oo = "Hello, "; // meaning cout<<"Hello, "
    *++oo;
    *oo = "world\n"; // meaning cout<<"world\n"
}
```

这是向标准输出写入惯用消息的又一种方式。++oo 是为了模仿通过指针写入数组。

类似地，istream_iterator 让我们能够把输入流当作只读容器来对待。同样，我们必须指定要使用的流以及期望的值的类型：

```cpp
istream_iterator<string> ii (cin);
```

输入迭代器成对使用来表示一个序列，所以我们必须提供一个 istream_iterator 来指示输入结束。这就是默认的 istream_iterator：

```cpp
istream_iterator<string> eos ();
```

通常，istream_iterator 和 ostream_iterator 并不直接使用。相反，它们作为算法的参数提供。例如，我们可以写一个简单的程序来读取一个文件，对读到的单词排序，去除重复项，并把结果写入另一个文件：

```cpp
int main()
{
    string from, to;
    cin >> from >> to; // get source and target file names
    ifstream is (from); // input stream for file "from"
    istream_iterator<string> ii (is); // input iterator for stream
    istream_iterator<string> eos (); // input sentinel
    ofstream os (to); // output stream for file "to"
    ostream_iterator<string> oo (os,"\n"); // output iterator for stream
    vector<string> b (ii,eos); // b is a vector initialized from input [ii:eos)
    sort(b.begin(),b.end()); // sort the buffer
    unique_copy(b.begin(),b.end(),oo); // copy buffer to output, discard replicated values
    return !is.eof() || !os; // return error state (§2.2.1, §38.3)
}
```

ifstream 是可以附加到文件上的 istream，ofstream 是可以附加到文件上的 ostream。ostream_iterator 的第二个参数用于分隔输出值。

实际上，这个程序比它需要的要长。我们把字符串读入一个 vector，然后对它们 sort()，再把它们写出，同时去除重复项。一个更优雅的方案是不去

