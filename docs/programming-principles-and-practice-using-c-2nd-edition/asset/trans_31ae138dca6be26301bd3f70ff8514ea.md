

我们可以像这样表示映射示例（§21.6.2）中使用的水果集合：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_821_0.png)

集合有什么用？碰巧的是，有很多问题要求我们记住是否见过某个值。跟踪哪些水果可用（与价格无关）是一个例子；构建字典是另一个。略有不同的用法是拥有一组“记录”；也就是说，元素是可能包含“大量”信息的对象——我们只需使用一个成员作为键。例如：

```
struct Fruit {
    string name;
    int count;
    double unit_price;
    Date last_sale_date;
    // ...
};
```

```
struct Fruit_order {
    bool operator()(const Fruit& a, const Fruit& b) const
    {
        return a.name<b.name;
    }
};
```

```
set<Fruit, Fruit_order> inventory; // use Fruit_order(x,y) to compare Fruits
```

再次，我们看到使用函数对象可以显著增加STL组件有用的问题范围。

由于set没有值类型，它也不支持下标运算（operator[]()。我们必须使用“列表操作”，例如insert()和erase()）。不幸的是，map和set也不支持push_back()——原因显而易见：决定新值插入位置的是set，而不是程序员。请改用insert()。例如：

```
inventory.insert(Fruit("quince", 5));
inventory.insert(Fruit("apple", 200, 0.37));
```

set相对于map的一个优势是，你可以直接使用迭代器获得的值。由于没有像map那样的（键，值）对（§21.6.3），解引用运算符给出元素类型的值：

```
for (auto p = inventory.begin(); p != inventory.end(); ++p)
    cout << *p << '\n';
```

当然，假设你已经为Fruit定义了<<。或者我们可以等价地写

```
for (const auto& x : inventory)
    cout << x << '\n';
```

## 21.7 复制

在§21.2中，我们认为find()是“最简单的有用算法”。当然，这一点可以争论。许多简单的算法都很有用——甚至有些编写起来微不足道。何必费心编写新代码，而可以使用别人为你编写和调试过的代码，无论多么简单？说到简单和实用，copy()可以与find()一较高下。STL提供了三种copy版本：

| 复制操作 |
|---|
| copy(b,e,b2) | 将[b:e)复制到[b2:b2+(e-b))。 |
| unique_copy(b,e,b2) | 将[b:e)复制到[b2:b2+(e-b))；抑制相邻副本。 |
| copy_if(b,e,b2,p) | 将[b:e)复制到[b2:b2+(e-b))，但仅复制满足谓词p的元素。 |

### 21.7.1 复制

基本的copy算法定义如下：

```cpp
template<typename In, typename Out>
    // requires Input_iterator<In>() && Output_iterator<Out>()
Out copy(In first, In last, Out res)
{
    while (first!=last) {
        *res = *first; // copy element
        ++res;
        ++first;
    }
    return res;
}
```

给定一对迭代器，copy()将一个序列复制到由指向其首元素的迭代器指定的另一个序列中。例如：

```cpp
void f(vector<double>& vd, list<int>& li)
// copy the elements of a list of ints into a vector of doubles
{
    if (vd.size() < li.size()) error("target container too small");
    copy(li.begin(), li.end(), vd.begin());
    // ...
}
```

请注意，copy()的输入序列类型可以与输出序列类型不同。这是STL算法的一种有用的通用性：它们适用于各种序列，而不会对其实现做出不必要的假设。我们记得检查输出序列中是否有足够的空间来容纳我们放入的元素。检查此类大小是程序员的工作。STL算法是为最大通用性和最佳性能而编程的；它们默认不进行范围检查或其他可能代价高昂的测试来保护用户。有时，你会希望它们这样做，但当你需要检查时，可以像我们上面那样添加它。

### 21.7.2 流迭代器

你可能听过“复制到输出”和“从输入复制”这样的短语。这是思考某些I/O形式的一种不错且有用的方式，我们实际上可以使用copy()来做到这一点。

请记住，序列是一种具有以下特征的东西：

- 具有开始和结束
- 可以使用++访问下一个元素
- 可以使用*获取当前元素的值

我们可以轻松地以这种方式表示输入和输出流。例如：

```
ostream_iterator<string> oo(cout); // assigning to *oo is to write to cout
*oo = "Hello, "; // meaning cout << "Hello, "
++oo; // 'get ready for next output operation'
*oo = "World!\n"; // meaning cout << "World!\n"
```

你可以想象这如何实现。标准库提供了一种这样的ostream迭代器类型：ostream_iterator<T>是一个你可以用来写入类型T值的迭代器。

同样，标准库提供了istream_iterator<T>类型用于读取类型T的值：

```
istream_iterator<string> ii(cin); // reading "*ii" is to read a string from cin
string s1 = *ii; // meaning cin>>s1
++ii; // 'get ready for the next input operation'
string s2 = *ii; // meaning cin>>s2
```

使用ostream迭代器和istream迭代器，我们可以使用copy()进行I/O。例如，我们可以像这样制作一个“快速而粗糙”的字典：

```cpp
int main()
{
    string from, to;
    cin >> from >> to; // get source and target file names
    ifstream is (from); // open input stream
    ofstream os (to); // open output stream
    istream_iterator<string> ii (is); // make input iterator for stream
    istream_iterator<string> eos; // input sentinel
    ostream_iterator<string> oo (os,"\n"); // make output iterator for stream
    vector<string> b (ii,eos); // b is a vector initialized from input
    sort(b.begin(), b.end()); // sort the buffer
    copy(b.begin(), b.end(), oo); // copy buffer to output
}
```

迭代器eos是流迭代器对“输入结束”的表示。当istream到达输入结束（通常称为eof）时，其istream_iterator将等于默认的istream_iterator（这里称为eos）。

请注意，我们使用一对迭代器初始化了向量。作为容器的初始化器，一对迭代器(a,b)意味着“将序列[a,b)读入容器”。我们使用的那对迭代器自然是(ii,eos)——输入的开始和结束。这使我们免于显式使用>>和push_back()。我们强烈建议不要采用替代方案。

```
vector<string> b (max_size); // don't guess about the amount of input!
copy(ii,eos,b.begin());
```

试图猜测输入最大大小的人通常会发现他们低估了，并且由此产生的缓冲区溢出会给他们或其用户带来严重问题。此类溢出也是安全问题的根源。

### 试试这个

首先让按原样编写的程序运行起来，并用一个包含几百个单词的小文件进行测试。然后尝试那个明确不推荐的、猜测输入大小的版本，看看当输入缓冲区b溢出时会发生什么。请注意，最坏的情况是溢出在你的特定示例中没有导致任何不良后果，因此你可能会诱使将其交付给用户。

在我们的小程序中，我们读入单词然后对它们进行排序。当时这似乎是一种显而易见的做法，但为什么我们要把单词放在“错误的位置”，以至于后来不得不排序？更糟糕的是，我们发现存储一个单词并按其在输入中出现的次数打印它。

我们可以通过使用unique_copy()而不是copy()来解决后一个问题。unique_copy()只是不复制重复的相同值。例如，使用普通copy()，程序将读取

the man bit the dog

并生成

- bit
- dog
- man
- the
- the

如果我们使用unique_copy()，程序将写入

```
bit
dog
man
the
```

这些换行符从哪里来？带分隔符的输出非常常见，以至于ostream_iterator的构造函数允许你（可选地）指定一个在每个值后打印的字符串：

```
ostream_iterator<string> oo (os,"\n"); // make output iterator for stream
```

显然，换行符是面向人类阅读的输出的常见选择，但也许我们更喜欢空格作为分隔符？我们可以写

```
ostream_iterator<string> oo (os, " "); // make output iterator for stream
```

这将给我们如下输出

```
bit dog man the
```

### 21.7.3 使用set保持顺序

获得该输出的更简单方法是使用set而不是vector；

```cpp
int main()
{
    string from, to;
    cin >> from >> to; // get source and target file names

    ifstream is (from); // make input stream
    ofstream os (to); // make output stream

    set<string> b (istream_iterator<string>(is), istream_iterator<string>());
    copy(b.begin(), b.end(), ostream_iterator<string>(os, " ")); // copy buffer
    // to output
}
```

当我们将值插入set时，重复项会被忽略。此外，set的元素保持有序，因此不需要排序。有了合适的工具，大多数任务都很容易。

