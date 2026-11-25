


if (p!=v.end()) {
 // ...we found x ...
 }
 } // ...
```

这里，find() 使用的迭代操作是 vector<int>::iterator 的操作；也就是说，++（在 ++first 中）只是将指针移动到内存中的下一个位置（向量的下一个元素存储在那里），而 *（在 *first 中）解引用这样的指针。迭代器比较（在 first!=last 中）是指针比较，值比较（在 *first==val 中）只是比较两个整数。

让我们尝试用 list：

```
void f(list<string>& v, string x) // works for list of string
 {
 list<string>::iterator p = find(v.begin(),v.end(),x);
 if (p!=v.end()) {
 // ... we found x ...
 }
 } // ...
```

这里，find() 使用的迭代操作是 list<string>::iterator 的操作。这些运算符具有所需的含义，因此逻辑与上面的 vector<int> 相同。不过，实现非常不同；也就是说，++（在 ++first 中）只是沿着元素 Link 部分中的指针，找到存储列表下一个元素的位置，而 *（在 *first 中）找到 Link 的值部分。迭代器比较（在 first!=last 中）是 Link::s 的指针比较，值比较（在 *first==val 中）使用 string 的 == 运算符比较字符串。

因此，find() 非常灵活：只要我们遵守迭代器的简单规则，就可以使用 find() 查找我们能想到的任何序列以及我们关心定义的任何容器中的元素。例如，我们可以使用 find() 在 §19.5 中定义的 Document 中查找字符：

```
void f(Document& v, char x) // works for Document of char
 {
 Text_iterator p = find(v.begin(),v.end(),x);
 if (p!=v.end()) {
 // ... we found x ...
 }
 } // ...
```

这种灵活性是 STL 算法的标志，使它们比大多数人初次接触时所想象的更有用。

像 find() 这样的算法最常见的用法是查看完整的容器。在这种情况下，编译器可以为我们找到相关的 begin() 和 end()，我们可以编写

```
template<class T>
 void use(vector<T>& v, T& x)
 {
 auto p = ranges::find(v,x);
 if (p!=v.end()) {
     // ... we found x ...
 }
 // ...
}
```

不得不编写那个 ranges:: 非常不幸。原因与同时拥有旧式无约束算法版本（出于兼容性原因）和正确约束（类型检查）版本相关的问题有关。

### 21.1.3 泛化搜索：find_if()

我们实际上并不经常查找特定值。更常见的是，我们有兴趣查找满足某些条件的值。然后，当我们可以自己定义搜索条件时，就可以获得更有用的查找操作。也许我们想查找大于 42 的值。也许我们想比较字符串，而不考虑大小写（大写 vs. 小写）。也许我们想查找第一个奇数值。也许我们想查找地址字段为“17 Cherry Tree Lane”的记录。

基于用户提供的条件进行搜索的标准算法是 find_if()：

```
template<class InputIterator, predicate<class::value_type> Pred>
In find_if(In first, In last, Pred pred)
{
    while (first!=last && !pred(*first))
        ++first;
    return first;
}
```

显然（当你比较源代码时），它与 find() 很像，只是它使用 pred(*first) 而不是 *first==val；也就是说，它在谓词 pred() 成功时停止搜索，而不是在元素等于某个值时停止。

谓词是返回 true 或 false 的函数。显然，find_if() 需要一个接受一个参数的谓词，这样它就可以说 pred(first)。我们可以轻松编写一个检查值某些属性的谓词，例如“字符串是否包含字母 x？”、“值是否大于 42？”、“数字是否为奇数？”例如，我们可以这样在 int 向量中查找第一个奇数值：

```
bool odd(int x) { return x%2; } // % is the modulo operator
```

```
void f(vector<int>& v)
{
    auto p = find_if(v.begin(), v.end(), odd);
    if (p!=v.end()) {
        // ... we found an odd number ...
    }
    // ...
}
```

对于该 find_if() 调用，find_if() 会为每个元素调用 odd()，直到找到第一个奇数值。请注意，当你将函数作为参数传递时，不要在其名称后添加 ()，因为这样做会调用它。

同样，我们可以这样查找列表中第一个值大于 42 的元素：

```
bool larger_than_42(double x) { return x>42; }
```

```
void find(list<double>& v)
{
    auto p = find_if(v.begin(), v.end(), larger_than_42);
    if (p!=v.end()) {
        // ... we found a value > 42 ...
    }
    // ...
}
```

不过，这个最后的例子不太令人满意。如果我们接下来想查找大于 41 的元素怎么办？我们将不得不编写一个新函数。查找大于 19 的元素？再编写一个函数。必须有更好的方法！

如果我们想与任意值 v 进行比较，我们需要以某种方式将 v 作为 find_if() 谓词的隐式参数。我们可以尝试（选择 v_val 作为不太可能与其他名称冲突的名称）

```
double v_val; // The value to which larger_than_v() compares its argument
bool larger_than_v(double x) { return x>v_val; }
```

```
void find(list<double>& v, int x)
{
    v_val = 31; // set v_val to 31 for the next call of larger_than_v
    auto p = find_if(v.begin(), v.end(), larger_than_v);
    if (p!=v.end()) {
        // ... we found a value > 31 ...
    }

    v_val = x; // set v_val to x for the next call of larger_than_v
    auto q = find_if(v.begin(), v.end(), larger_than_v);
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    // ...
}
```

真糟糕！我们确信编写这种代码的人最终会自食其果，但我们同情他们的用户以及任何不得不维护他们代码的人。再说一遍：必须有更好的方法！而且，当然，有。

> 试试看
> 我们为什么对 v 的这种用法如此反感？举出至少三种这可能导致晦涩错误的方式。列出三种你特别不希望发现这种代码的应用。

## 21.2 函数对象

因此，我们想将一个谓词传递给 find_if()，并且我们希望该谓词将元素与我们作为某种参数指定的值进行比较。特别是，我们想编写类似这样的内容：

```
void f(list<double>& v, int x)
{
    auto p = find_if(v.begin(), v.end(), Larger_than(31));
    if (p!=v.end()) {
        // ... we found a value > 31 ..
    }

    auto q = find_if(v.begin(), v.end(), Larger_than(x));
    if (q!=v.end()) {
        // ... we found a value > x ...
    }
    // ...
}
```

显然，Larger_than 必须是某种可以：

- 作为谓词调用，例如 pred(first)
- 保存一个值，例如 31 或 x，以便在调用时使用

的东西。

为此，我们需要一个“函数对象”；也就是说，一个可以表现得像函数的对象。我们需要一个对象，因为对象可以存储数据，例如用于比较的值。例如：

```
class Larger_than {
    int v;
public:
    Larger_than(int vv) : v{vv} { }    // store the argument
    bool operator()(int x) const { return x>v; }    // compare
};
```

有趣的是，这个定义使上面的示例按指定方式工作。现在我们只需要弄清楚它为什么有效。当我们说 Larger_than(31) 时，我们（显然）创建了一个 Larger_than 类的对象，将 31 保存在其数据成员 v 中。例如：

```
find_if(v.begin(),v.end(),Larger_than(31))
```

在这里，我们将该对象作为名为 pred 的参数传递给 find_if()。对于 v 的每个元素，find_if() 都会进行一次调用

```
pred(first)
```

这会使用参数 *first 为我们的函数对象调用调用运算符，即 operator()。结果是将元素的值 first 与 31 进行比较。

我们在这里看到，函数调用可以被视为一个运算符，即“()”运算符，就像任何其他运算符一样。“()”运算符也称为函数调用运算符和应用运算符。因此，pred(first) 中的 () 由 Larger_than::operator() 赋予含义，就像 v[i] 中的下标由 vector::operator[] 赋予含义一样。

