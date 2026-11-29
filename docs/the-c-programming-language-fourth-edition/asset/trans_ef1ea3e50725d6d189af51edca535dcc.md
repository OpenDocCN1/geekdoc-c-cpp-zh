
这样的函数对象被广泛用作算法的参数。例如，我们可以统计谓词返回 true 的值的出现次数：

```cpp
template<typename C, typename P>
int count(const C& c, P pred)
{
    int cnt = 0;
    for (const auto& x : c)
        if (pred(x))
            ++cnt;
    return cnt;
}
```

一个*谓词*是我们可以调用以返回 true 或 false 的东西。例如：

```cpp
void f(const Vector<int>& vec, const list<string>& lst, int x, const string& s)
{
    cout << "number of values less than " << x
         << ": " << count(vec,Less_than<int>{x})
         << "\n";
    cout << "number of values less than " << s
         << ": " << count(lst,Less_than<string>{s})
         << '\n';
}
```

这里，`Less_than<int>{x}` 构造一个对象，其调用运算符与名为 x 的 int 进行比较；`Less_than<string>{s}` 构造一个与名为 s 的 string 进行比较的对象。这些函数对象的妙处在于它们随身携带要比较的值。我们不必为每个值（以及每种类型）编写单独的函数，也不必引入讨厌的全局变量来保存值。此外，对于像 Less_than 这样简单的函数对象，内联很简单，因此 Less_than 的调用比间接函数调用效率高得多。携带数据的能力加上它们的效率，使函数对象作为算法的参数特别有用。

用于指定通用算法关键操作含义的函数对象（例如用于 `count()` 的 **Less_than**）通常被称为*策略对象*。

我们必须将 Less_than 的定义与其使用分开。这可能被视为不方便。因此，有一种用于隐式生成函数对象的表示法：

```cpp
void f(const Vector<int>& vec, const list<string>& lst,
       int x, const string& s)
{
    cout << "number of values less than " << x
         << ": " << count(vec,[&](int a){ return a<x; })
         << '\n';
    cout << "number of values less than " << s
         << ": " << count(lst,[&](const string& a){ return a<s; })
         << '\n';
}
```

表示法 `[&](int a){ return a<x; }` 称为*lambda 表达式*（§11.4）。它生成的函数对象完全类似于 *`Less_than<int>{x}`*。[&] 是一个*捕获列表*，指定所使用的局部名称（例如 x）将按引用传递。如果我们只想“捕获” x，我们可以这样写：[&x]。如果我们想给生成的对象一个 x 的副本，我们可以这样写：[=x]。不捕获任何内容用 []，按引用捕获所有使用的局部名称用 [&]，按值捕获所有使用的局部名称用 [=]。

使用 lambda 可能很方便且简洁，但也可能晦涩难懂。对于非平凡的操作（比如比简单表达式更复杂的操作），我更喜欢为操作命名，以便更清楚地陈述其目的，并使其可在程序中的多个地方使用。

在 §3.2.4 中，我们注意到必须编写许多函数来对指针的*vector*和*unique_ptr*的元素执行操作（例如*draw_all()*和*rotate_all()*）的烦恼。函数对象（特别是 lambda）可以帮助我们，将容器的遍历与对每个元素执行的操作规范分离开来。

首先，我们需要一个函数，它将一个操作应用于指针容器元素所指向的每个对象：

```cpp
template<class C, class Oper>
void for_all(C& c, Oper op)
// assume that C is a container of pointers
{
    for (auto& x : c)
        op(*x); // pass op() a reference to each element pointed to
}
```

现在，我们可以编写 §3.2.4 中 user() 的一个版本，而无需编写一组 _all 函数：

```cpp
void user()
{
    vector<unique_ptr<Shape>> v;
    while (cin)
        v.push_back(read_shape(cin));
    for_all(v,[] (Shape& s) { s.draw(); }); // draw_all()
    for_all(v,[] (Shape& s) { s.rotate(45); }); // rotate_all(45)
}
```

我将 Shape 的引用传递给 lambda，这样 lambda 就不必知道对象在容器中是如何存储的。特别是，如果我将 v 改为 `vector<Shape*>`，那些 for_all() 调用仍然有效。

### 3.4.4 可变参数模板

可以定义一个模板来接受任意数量、任意类型的参数。这样的模板称为可变参数模板。例如：

```cpp
template<typename T, typename ... Tail>
void f(T head, Tail... tail)
{
    g(head); // do something to head
    f(tail...); // try again with tail
}

void f() { }
// do nothing
```

实现可变参数模板的关键是要注意，当你向它传递一个参数列表时，你可以将第一个参数与其余参数分开。这里，我们对第一个参数（head）做一些事情，然后用其余参数（tail）递归调用 f()。省略号 ... 用于表示列表的“其余部分”。当然，最终 tail 会变为空，我们需要一个单独的函数来处理这种情况。

我们可以这样调用这个 f()：

```cpp
int main()
{
    cout << "first: ";
    f(1,2.2,"hello");
    cout << "\nsecond: ";
    f(0.2,'c',"yuck!",0,1,2);
    cout << "\n";
}
```

这将调用 f(1,2.2,"hello")，它会调用 f(2.2,"hello")，后者会调用 f("hello")，再调用 f()。调用 g(head) 可能做什么？显然，在真实程序中，它会对每个参数执行我们想要的操作。例如，我们可以让它将其参数（这里是 head）写入输出：

```cpp
template<typename T>
void g(T x)
{
    cout << x << " ";
}
```

这样，输出将是：

first: 1 2.2 hello
second: 0.2 c yuck! 0 1 2

看起来 f() 是 printf() 的一个简单变体，可打印任意列表或值——仅用三行代码加上它们周围的声明实现。

可变参数模板（有时简称为 variadics）的优点是它们可以接受你随意给出的任何参数。缺点是接口的类型检查可能是一个精心设计的模板程序。详情见 §28.6。示例见 §34.2.4.2（N 元组）和第 29 章（N 维矩阵）。

### 3.4.5 别名

令人惊讶的是，为类型或模板引入同义词往往很有用（§6.5）。例如，标准头文件 `<cstddef>` 包含别名 size_t 的定义，可能是：

```cpp
using size_t = unsigned int;
```

名为 size_t 的实际类型取决于实现，因此在另一种实现中 size_t 可能是 unsigned long。拥有别名 size_t 使程序员能够编写可移植代码。

参数化类型为其模板参数相关的类型提供别名是非常常见的。例如：

```cpp
template<typename T>
class Vector {
public:
    using value_type = T;
    // ...
};
```

事实上，每个标准库容器都提供 value_type 作为其值类型的名称（§31.3.1）。

这使我们能够编写适用于遵循此约定的每个容器的代码。例如：

```cpp
template<typename C>
using Element_type = typename C::value_type;
template<typename Container>
void algo(Container& c)
{
    Vector<Element_type<Container>> vec; // keep results here
    // ...
}
```

别名机制可用于通过绑定部分或全部模板参数来定义新模板。例如：

```cpp
template<typename Key, typename Value>
class Map {
    // ...
};

template<typename Value>
using String_map = Map<string, Value>;

String_map<int> m; // m is a Map<string,int>
```

见 §23.6。

### 3.5 建议

- [1] 直接在代码中表达思想；§3.2.
- [2] 定义类以在代码中直接表示应用概念；§3.2.
- [3] 使用具体类表示简单概念和性能关键组件；§3.2.1.
- [4] 避免“裸” new 和 delete 操作；§3.2.1.2.
- [5] 使用资源句柄和 RAII 管理资源；§3.2.1.2.
- [6] 当需要接口与实现完全分离时，使用抽象类作为接口；§3.2.2.
- [7] 使用类层次表示具有固有层次结构的概念；§3.2.4.
- [8] 设计类层次时，区分实现继承和接口继承；§3.2.4.
- [9]
