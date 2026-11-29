
```cpp
template<typename Ran>
void sort_helper(Ran beg, Ran end, random_access_iterator_tag) // for random-access iterators
{                                                             // we can subscript into [beg:end)
    sort(beg,end);      // just sort it
}
```

针对前向迭代器的版本几乎同样简单：只需把列表复制到一个 vector 中，排序，然后再复制回去：

```cpp
template<typename For>
void sort_helper(For beg, For end, forward_iterator_tag) // for forward iterators
{                                                       // we can traverse [beg:end)
    vector<decltype(*beg)> v (beg,end);   // initialize a vector from [beg:end)
    sort(v.begin(),v.end());
    copy(v.begin(),v.end(),beg);          // copy the elements back
}
```

`decltype()` 是一个内置的类型函数，它返回其参数的声明类型（§6.3.6.3）。因此，`v` 是一个 `vector<X>`，其中 `X` 是输入序列的元素类型。

真正的“类型魔法”在于辅助函数的选择：

```cpp
template<typename C>
void sort(C& c)
{
    using Iter = Iterator_type<C>;
    sort_helper(c.begin(),c.end(),Iterator_category<Iter>());
}
```

这里我使用了两个类型函数：`Iterator_type<C>` 返回 `C` 的迭代器类型（即 `C::iterator`），然后 `iterator_category<Iter>()` 构造一个“标签”值，用来指示所提供的迭代器种类：

-   如果 `C` 的迭代器支持随机访问，则为 `std::random_access_iterator_tag`。
-   如果 `C` 的迭代器支持前向遍历，则为 `std::forward_iterator_tag`。

有了这些，我们就能在编译时在两种排序算法之间做出选择。这种技术称为*标签分派*（tag dispatch），是标准库以及其他地方用来提高灵活性和性能的若干技术之一。

标准库对使用迭代器的技术（例如标签分派）的支持，以 `<iterator>` 中一个简单的类模板 `iterator_traits` 的形式提供（§33.1.3）。这使得 `sort()` 中所用的类型函数可以很简单地定义：

```cpp
template<typename C>
using Iterator_type = typename C::iterator; // C's iterator type
```

```cpp
template<typename Iter>
using Iterator_category = typename std::iterator_traits<Iter>::iterator_category; // Iter's category
```

如果你不想知道为了提供标准库特性而使用了什么样的“编译期类型魔法”，你完全可以忽略 `iterator_traits` 之类的设施。但那样的话，你也就无法利用它们所支持的技术来改进你自己的代码。

### 5.4.2.2 类型谓词

标准库的类型谓词是一个简单的类型函数，用来回答关于类型的一个基本问题。例如：

```cpp
bool b1 = is_arithmetic<int>(); // yes, int is an arithmetic type
bool b2 = is_arithmetic<string>(); // no, std::string is not an arithmetic type
```

这些谓词位于 <type_traits> 中，并在 §35.4.1 中有描述。其他例子还有 is_class、is_pod、is_literal_type、has_virtual_destructor 和 is_base_of。它们在编写模板时最为有用。例如：

```cpp
template<typename Scalar>
class complex {
    class complexity;
    Scalar re, im;
public:
    static_assert(is_arithmetic<Scalar>(), "Sorry, I only support complex of arithmetic types");
    // ...
};
```

与使用标准库相比，为了提高可读性，我定义了一个类型函数：

```cpp
template<typename T>
constexpr bool is_arithmetic()
{
    return std::is_arithmetic<T>::value;
}
```

较早的程序直接使用 ::value 而不是 ()，但我认为那样相当丑陋，而且会暴露实现细节。

### 5.4.3 pair 与 tuple

我们常常需要一些纯粹的数据；也就是说，一组值的集合，而不是一个具有明确语义和值不变式的类的对象（§2.4.3.2、§13.4）。在这种情况下，我们可以定义一个简单的 struct，其中包含一组命名恰当的成员。或者，我们也可以让标准库替我们写出这个定义。例如，标准库算法 equal_range（§32.6.1）返回一对迭代器，它们指定了满足某个谓词的子序列：

```cpp
template<typename Forward_iterator, typename T, typename Compare>
pair<Forward_iterator,Forward_iterator>
equal_range(Forward_iterator first, Forward_iterator last, const T& val, Compare cmp);
```

给定一个已排序的序列 [first,last)，equal_range() 将返回表示与谓词 cmp 匹配的子序列的那一对迭代器。我们可以用它在一个已排序的 Record 序列中查找：

```cpp
auto rec_eq = [](const Record& r1, const Record& r2) { return r1.name<r2.name; }; // compare names
```

```cpp
void f(const vector<Record>& v)
{
    // assume that v is sorted on its "name" field
    auto er = equal_range(v.begin(),v.end(),Record("Reg"),rec_eq);
    for (auto p = er.first; p != er.second; ++p)    // print all equal records
        cout << *p;    // assume that << is defined for Record
}
```

pair 的第一个成员称为 first，第二个成员称为 second。这种命名并没有什么创意，初看可能有点古怪，但当我们要编写泛型代码时，这样一致的命名是一大福音。

标准库的 pair（来自 <utility>）在标准库以及其他地方都被相当频繁地使用。如果 pair 的元素支持，那么 pair 也提供诸如 ==、!= 和 < 这样的运算符。make_pair() 函数使得在创建 pair 时无需显式提及其类型（§34.2.4.1）。例如：

```cpp
void f(vector<string>& v)
{
    auto pp = make_pair(v.begin(),2);    // pp is a pair<vector<string>::iterator,int>
    ...
}
```

如果你需要多于两个（或少于两个）元素，可以使用 tuple（来自 <utility>；§34.2.4.2）。tuple 是一个元素类型可以不同的序列；例如：

```cpp
tuple<string,int,double> t2("Sild",123,3.14);    // if the type is explicitly specified
auto t = make_tuple("Herring",10,1.23);    // the type is deduced
                                            // t is a tuple<string,int,double>

string s = get<0>(t);    // get first element of tuple
int x = get<1>(t);
double d = get<2>(t);
```

tuple 的元素是编号的（从零开始），而不是像 pair 的元素那样被命名（first 和 second）。为了在编译期选择元素，我不得不使用丑陋的 get<1>(t)，而不是 get(1) 或 t1（§28.5.2）。

与 pair 一样，如果 tuple 的元素可以赋值和比较，那么 tuple 也可以赋值和比较。

pair 在接口中很常见，因为我们常常想返回多个值，比如一个结果以及该结果质量的指示。需要三个或更多部分来表示一个结果的情况则较少见，因此 tuple 更常出现在泛型算法的实现中。

## 5.5 正则表达式

正则表达式是文本处理的强大工具。它们提供了一种简洁而精炼的方式来描述文本中的模式（例如美国的邮政编码，如 TX 77845，或 ISO 风格的日期，如 2009-06-07），并能高效地在文本中查找这类模式。在 <regex> 中，标准库以 std::regex 类及其辅助函数的形式提供了对正则表达式的支持。为了让你感受一下 regex 库的风格，我们来定义并打印一个模式：

```cpp
regex pat(R"(\w{2}\s\d{5}(-\d{4})?)");    // ZIP code pattern: XXdddd-dddd and variants
cout << "pattern: " << pat << '\n';
```

几乎在任何语言中使用过正则表达式的人都会对 \w{2}\s\d{5}(-\d{4})? 感到熟悉。它指定了一个模式：以两个字符 \w{2} 开头，后面可选地跟一些空白 \s*，再跟五个数字 \d{5}，并且可选地后跟一个短横线加四个数字 -\d{4}。如果你不熟悉正则表达式，现在或许是学习它们的好时机（[Stroustrup,2009]、[Maddock,2009]、[Friedl,1997]）。正则表达式在 §37.11 中有总结。

为了表示这个模式，我使用了一个原始字符串字面量（§7.3.2.1），它以 R"(" 开始，以 ")" 结束。这样就能在字符串中直接使用反斜杠和引号。

使用模式最简单的方式是在流中搜索它：

```cpp
int lineno = 0;
for (string line; getline(cin,line); ) { // read into line buffer
    ++lineno;
    smatch matches; // matched strings go here
    if (regex_search(line,matches,pat)) // search for pat in line
        cout << lineno << ": " << matches[0] << '\n';
}
```

regex_search(line,matches,pat) 在该行中搜索任何与 pat 中存储的正则表达式匹配的内容，如果找到匹配，就把它们存入 matches。如果没有找到匹配，regex_search(line,matches,pat) 返回 false。matches 变量的类型是 smatch。其中的 “s” 代表 “string”，一个 smatch 就是一个子匹配的 vector。第一个元素，这里是 matches[0]，是完整的匹配。

更完整的说明请参见第 37 章。

## 5.6 数学

C++ 在设计时并没有把数值计算作为主要目标。然而，C++ 在数值计算中被大量使用，标准库也反映了这一点。

### 5.6.1 数学函数与算法

在 <cmath> 中，我们可以找到“常用的数学函数”，例如针对 float、double 和 long double 类型参数的 sqrt()、log() 和 sin()（§40.3）。这些函数的复数版本位于 <complex> 中（§40.4）。

在 <numeric> 中，我们可以找到一小组通用数值算法，例如 accumulate()。例如

```cpp
void f()
{
    list<double> lst = {1, 2, 3, 4, 5, 9999.99999};
    auto s = accumulate(lst.begin(),lst.end(),0.0); // calculate the sum
    cout << s << '\n'; // print 10014.9999
}
```

这些算法适用于每一种标准库序列，并且可以把操作作为参数提供（§40.6）。
