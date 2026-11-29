
### 我们如何为**键**提供比较准则？

- 我们无法将比较准则硬编码到容器中，因为容器通常不能把自己的需求强加给元素类型。例如，默认情况下，**map** 使用 < 进行比较，但并非所有**键**都有我们想使用的 <。
- 我们无法将排序准则硬编码到**键**类型中，因为通常存在许多基于键对元素排序的不同方式。例如，最常见的**键**类型之一是**字符串**，而**字符串**可以基于多种准则排序（例如，区分大小写和不区分大小写）。

因此，排序准则并没有内建到容器类型或元素类型中。原则上，**map** 的排序准则概念可以表示为：

- [1] 一个模板值实参（指向比较函数的**指针**）
- [2] 一个传给 **map** 模板的模板类型实参，用于确定比较对象的类型

乍看之下，第一种解决方案（传递特定类型的比较对象）似乎更简单。例如：

```cpp
template<typename Key, typename V, bool(*)(const Key&, const Key&)>
class map {
public:
    map();
    // ...
};
```

这个 **map** 要求用户以函数形式提供比较：

```cpp
bool insensitive(const string& x, const string& y)
{
    // compare case insensitively (e.g., "hello" equals "Hello")
}

map<string,int,insensitive> m;    // compare using insensitive()
```

然而，这并不十分灵活。特别是，**map** 的设计者必须决定是使用指向函数的指针，还是使用某种特定类型的函数对象来比较（未知的）**键**类型。此外，由于比较运算符的实参类型必须依赖于**键**类型，因此很难提供默认比较准则。

因此，第二种方案（将比较的类型作为模板类型参数传递）更常见，也是标准库中采用的方案。例如：

```cpp
template<typename Key, typename V, typename Compare = std::less<Key>>
class map {
public:
    map() { /* ... */ }                        // use the default comparison
    map(Compare c) :cmp(c) { /* ... */ }       // override the default
    // ...
    Compare cmp {};                            // default comparison
};
```

最常见的情况是使用小于进行比较，这也是默认方式。如果我们想要不同的比较准则，可以将其作为函数对象提供（§3.4.3）：

```cpp
map<string,int> m1;                    // use the default comparison (less<string>)
map<string,int,std::greater<string>> m2; // compare using greater<string>()
```

函数对象可以携带状态。例如：

```cpp
Complex_compare f3 {"French"};          // make a comparison object (§25.2.5)
map<string,int,Complex_compare> m3 {f3}; // compare using f3()
```

我们也可以使用指向函数的指针，包括可以转换为指向函数指针的 lambda（§11.4.5）。例如：

```cpp
using Cmp = bool(*)(const string&,const string&);
map<string,int,Cmp> m4 {insensitive};        // compare using a pointer to function

map<string,int,Cmp> m4 {[](const string& a, const string& b) { return a>b; }};
```

与传递指向函数的指针相比，将比较操作作为函数对象传递具有显著优势：

- 在类内定义的简单类成员函数很容易内联，而通过指向函数的指针进行调用并内联则需要编译器格外注意。
- 没有数据成员的函数对象可以在没有运行时开销的情况下传递。
- 多个操作可以作为单个对象传递，而不会带来额外的运行时开销。

`map` 的比较准则只是一个例子。然而，用于传递它的技术是通用的，并且非常广泛地用于以“策略”参数化类和函数。例子包括算法的动作（§4.5.4、§32.4）、容器的分配器（§31.4、§34.4），以及 `unique_ptr` 的删除器（§34.3.1）。当我们需要为函数模板（例如 `sort()`）指定实参时，也有同样的设计选择，而标准库在这些情况下也选择方案 [2]（例如，参见 §32.4）。

如果我们的程序中只有一处使用比较准则，那么用 lambda 更简洁地表达函数对象版本可能是有意义的：

```cpp
map<string,int,Cmp> c3 {[](const string& x, const string& y) { return x<y; }}; // error
```

不幸的是，这行不通，因为 lambda 不会转换为函数对象类型。我们可以给 lambda 命名，然后使用该名称：

```cpp
auto cmp = [](const string& x, const string& y) { return x<y; };
map<string,int,decltype(cmp)> c4 {cmp};
```

从设计和维护的角度来看，我发现给操作命名很有用。此外，任何在非局部命名并声明的内容都可能找到其他用途。

### 25.2.4 模板作为实参

有时，将模板——而不是类或值——作为模板实参传递是很有用的。例如：

```cpp
template<typename T, template<typename> class C>
class Xrefd {
    C<T> mems;
    C<T> refs;
    // ...
};
```

```cpp
template<typename T>
using My_vec = vector<T>;          // Use default allocator
```

```cpp
Xrefd<Entry,My_vec> x1;            // store cross references for Entries in a vector
```

```cpp
template<typename T>
class My_container {
    // ...
};
```

```cpp
Xrefd<Record,My_container> x2;     // store cross references for Records in a My_container
```

要将模板声明为模板参数，我们必须指定其所需实参。例如，我们指定 Xrefd 的模板参数 C 是一个接受单个类型实参的模板类。如果不这样做，我们就无法使用 C 的特化。将模板用作模板参数的重点通常是，我们希望用多种实参类型（例如前一个例子中的 T 和 T*）来实例化它。也就是说，我们希望用另一个模板来表达某个模板的成员声明，但又希望那个模板是一个参数，以便用户可以指定它。

只有类模板才能作为模板实参。

当模板只需要一两个容器时，常见情况通常通过传递容器类型来处理更好（§31.5.1）。例如：

```cpp
template<typename C, typename C2>
class Xrefd2 {
    C mems;
    C2 refs;
    // ...
};
```

```cpp
Xrefd2<vector<Entry>,set<Entry>> x;
```

这里，C 和 C2 的值类型可以通过一个简单的类型函数（§28.2）获得，该函数用于获取容器元素的类型，例如 Value_type<C>。这就是标准库容器适配器（例如 queue，§31.5.2）所使用的技术。

### 25.2.5 默认模板实参

为每次使用 map 都显式指定比较准则是乏味的——尤其是因为 less<Key> 通常是最佳选择。我们可以将 less<Key> 指定为 Compare 模板实参的默认类型，这样只有不常见的比较准则才需要显式指定：

```cpp
template<typename Key, typename V, typename Compare = std::less<Key>>
class map {
 public:
  explicit map(const Compare& comp = {});
  // ...
};
```

```cpp
map<string,int> m1; // Will use less<string> for comparisons
map<string,int,less<string>> m2; // Same type as m1
```

```cpp
struct No_case {
 // define operator() to do case-insensitive string comparison
};

map<string,int,No_case> m3; // m3 is of a different type from m1 and m2
```

注意默认 `map` 构造函数如何创建一个默认比较对象 **Compare()**。这是常见情况。如果我们想要更复杂的构造，就必须显式这样做。例如：

```cpp
map<string,int,Complex_compare> m (Complex_compare("French",3));
```

只有在默认实参实际被使用时，才会对模板参数的默认实参进行语义检查。特别是，只要我们避免使用默认模板实参 **less<Key>**，就可以对类型 **X** 的值使用 **compare()**，即使 **less<X>** 无法编译。这一点对于标准容器（例如 **std::map**）的设计至关重要，因为它们依赖模板实参来指定默认值（§31.4）。

正如默认函数实参（§12.2.5）一样，默认模板实参只能为尾部实参指定和提供：

```cpp
void f1(int x = 0, int y); // error: default argument not trailing
void f2(int x = 0, int y = 1); // OK
```

```cpp
f2(2,2); // syntax error
f2(2); // call f2(2,1);
```

```cpp
template<typename T1 = int, typename T2>
class X1 { // error: default argument not trailing
 // ...
};
```

```cpp
template<typename T1 = int, typename T2 = double>
class X2 { // OK
 // ...
};

X2<float> v1; // syntax error
X2<float> v2; // v2 is an X2<float,double>
```

不允许用“空”实参表示“使用默认值”，这是在灵活性与出现晦涩错误的机会之间有意做出的权衡。
