

### 18.5 建议

- [1] 主要模仿常规用法来定义运算符；§18.1。
- [2] 如果默认行为不适用于某类型，则重新定义或禁止拷贝；§18.2.2。
- [3] 对于大型操作数，使用 `const` 引用参数类型；§18.2.4。
- [4] 对于大型结果，使用移动构造函数；§18.2.4。
- [5] 对于需要访问表示形式的操作，优先使用成员函数而非非成员函数；§18.3.1。
- [6] 对于不需要访问表示形式的操作，优先使用非成员函数而非成员函数；§18.3.2。
- [7] 使用命名空间将辅助函数与“其”类关联起来；§18.2.5。
- [8] 对称运算符使用非成员函数；§18.3.2。
- [9] 使用成员函数表达需要左值作为左操作数的运算符；§18.3.3.1。
- [10] 使用用户定义的字面量来模仿常规记法；§18.3.4。
- [11] 仅当类的基本语义需要时，才为数据成员提供“set() 和 get() 函数”；§18.3.5。
- [12] 引入隐式转换时要谨慎；§18.4。
- [13] 避免值破坏性（“narrowing”）转换；§18.4.1。
- [14] 不要将同一种转换既定义为构造函数又定义为转换运算符；§18.4.3。

## 19

## 特殊运算符

> 我们都是特例。
> – 阿尔贝·加缪

- 引言
- 特殊运算符
  - 下标；函数调用；解引用；增量与减量；分配与释放；用户定义的字面量
- 一个字符串类
  - 基本操作；访问字符；表示形式；成员函数；辅助函数；使用我们的 String
- 友元
  - 寻找友元；友元与成员
- 建议

### 19.1 引言

重载不仅仅用于算术和逻辑运算。事实上，运算符在容器（例如 **vector** 和 **map**；§4.4）、“智能指针”（例如 **unique_ptr** 和 **shared_ptr**；§5.2.1）、迭代器（§4.5）以及其他与资源管理相关的类的设计中至关重要。

### 19.2 特殊运算符

运算符

```text
[] () -> ++ -- new delete
```

之所以特殊，仅在于它们在代码中的使用到程序员定义的映射方式与常规的一元和二元运算符（如 +、< 和 *；§18.2.3）略有不同。`[]`（下标）和 `()`（调用）运算符是最有用的用户定义运算符之一。

### 19.2.1 下标

**operator[]** 函数可用于为类对象赋予下标含义。**operator[]** 函数的第二个参数（下标）可以是任意类型。这使得定义 **vectors**、关联数组等成为可能。

例如，我们可以这样定义一个简单的关联数组类型：

```cpp
struct Assoc {
    vector<pair<string,int>> vec;    // 由 {name,value} 对组成的 vector

    const int& operator[](const string&) const;
    int& operator[](const string&);
};
```

一个 **Assoc** 保存一个 **std::pairs** 的 vector。其实现使用了与 §7.7 中相同的简单且效率低下的搜索方法：

```cpp
int& Assoc::operator[](const string& s)
    // 搜索 s；如果找到则返回其值的引用；
    // 否则，创建一个新的 pair {s,0} 并返回其值的引用
{
    for (auto x : vec)
        if (s == x.first) return x.second;

    vec.push_back({s,0});        // 初始值：0

    return vec.back().second;    // 返回最后一个元素 (§31.2.2)
}
```

我们可以这样使用 **Assoc**：

```cpp
int main()        // 统计输入中每个单词出现的次数
{
    Assoc values;
    string buf;
    while (cin>>buf) ++values[buf];
    for (auto x : values.vec)
        cout << '{' << x.first << ',' << x.second << "}\n";
}
```

标准库中的 **map** 和 **unordered_map** 是关联数组概念的进一步发展（§4.4.3, §31.4.3），拥有不那么天真（即更优化）的实现。

**operator[]** 必须是一个**非静态**成员函数。

### 19.2.2 函数调用

函数调用，即*表达式*(*表达式列表*)这种记法，可以被解释为一个二元操作，其中*表达式*作为左操作数，*表达式列表*作为右操作数。调用运算符 **()** 可以像其他运算符一样被重载。例如：

```cpp
struct Action {
    int operator() (int);
    pair<int,int> operator() (int,int);
    double operator() (double);
    // ...
};

void f(Action act)
{
    int x = act(2);
    auto y = act(3,4);
    double z = act(2.3);
    // ...
};
```

*operator*() 的实参列表会根据常规的实参传递规则进行评估和检查。重载函数调用运算符似乎主要对定义只有一种操作或某一种操作占主导地位的类型有用。*调用运算符*也被称为*应用运算符*。

*()* 运算符最明显也是最重要的用途是为那些在某种程度上表现得像函数的对象提供常规的函数调用语法。表现得像函数的对象通常被称为*类函数对象*或简称为*函数对象*（§3.4.3）。这些函数对象允许我们编写将非平凡操作作为参数的代码。在许多情况下，函数对象能够保持执行其操作所需的数据是必不可少的。例如，我们可以定义一个具有 *operator*() 的类，该操作将存储的值加到其实参上：

```cpp
class Add {
    complex val;
public:
    Add(complex c) :val{c} {}                  // 保存一个值
    Add(double r, double i) :val({r,i}) {}

    void operator()(complex& c) const { c += val; }   // 将值加到实参上
};
```

*Add* 类的对象由一个复数初始化，当使用 *() 调用时，它将把该数加到实参上。例如：

```cpp
void h(vector<complex>& vec, list<complex>& lst, complex z)
{
    for_each(vec.begin(),vec.end(),Add(2,3));
    for_each(lst.begin(),lst.end(),Add(z));
}
```

这将把 *complex*(2,3) 加到 *vector* 的每个元素上，并把 *z* 加到 *list* 的每个元素上。注意，*Add*(z) 构造了一个被 *for_each* 重复使用的对象；*Add*(z) 的 *operator*() 会被序列中的每个元素调用。

这一切能够运作是因为 *for_each* 是一个模板，它对其第三个实参应用 *()* 而不关心该实参究竟是什么：

```cpp
template<typename Iter, typename Fct>
Fct for_each(Iter b, Iter e, Fct f)
{
    while (b != e) f(*b++);
    return f;
}
```

乍一看，这种技术可能显得深奥，但它简单、高效且极其有用（§3.4.3, §33.4）。

注意，lambda 表达式（§3.4.3, §11.4）本质上是一种定义函数对象的语法。例如，我们可以写成：

```cpp
void h(vector<complex>& vec, list<complex>& lst, complex z)
{
    for_each(vec.begin(),vec.end(),[](complex& a){ a+=z; });
    for_each(lst.begin(),lst.end(),[](complex& a){ a+=z; });
}
```

在这种情况下，每个 lambda 表达式都生成了等同于函数对象 Add 的东西。

operator() 的其他流行用途包括作为下标运算符和多维数组的下标运算符（§29.2.2, §40.5.2）。

operator() 必须是非静态成员函数。函数调用运算符经常是模板（§29.2.2, §33.5.3）。

### 19.2.3 解引用

解引用运算符 ->（也称为箭头运算符）可以定义为一元后置运算符。例如：

```cpp
class Ptr {
    // ...
    X* operator->();
};
```

*Ptr* 类的对象可以以一种非常类似于指针使用方式访问 *X* 类的成员。例如：

```cpp
void f(Ptr p)
{
    p->m = 7;       // (p.operator->())->m = 7
}
```

将对象 p 转换为指针 p.operator->() 并不依赖于所指向的成员 m。这就是 operator->() 是一元后置运算符的意义所在。然而，并没有引入新的语法，因此 -> 之后仍然需要一个成员名称。例如：

```cpp
void g(Ptr p)
{
    X* q1 = p->;        // 语法错误
    X* q2 = p.operator->(); // 正确
}
```

