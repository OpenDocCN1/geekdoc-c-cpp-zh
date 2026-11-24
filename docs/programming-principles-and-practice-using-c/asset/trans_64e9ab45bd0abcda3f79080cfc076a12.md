

## 19.5.4 auto_ptr

所以，make_vec() 是一种有用的函数，它遵循在异常存在下良好资源管理的基本规则。它提供基本保证——就像所有良好函数在我们希望从异常抛出中恢复时所做的那样。除非在“用数据填充向量”部分对非局部数据做了什么糟糕的事情，否则它甚至提供强保证。然而，那个 try ... catch 代码仍然很丑陋。解决方案显而易见：我们必须以某种方式使用 RAII；也就是说，我们需要提供一个对象来持有那个 vector<int>，以便在发生异常时它可以删除该向量。在 <memory> 中，标准库为此提供了 auto_ptr：

```cpp
vector<int>* make_vec() // make a filled vector
{
    auto_ptr< vector<int> > p(new vector<int>); // allocate on free store
    // fill the vector with data; this may throw an exception
    return p.release(); // return the pointer held by p
}
```

auto_ptr 只是一个在函数内为你持有指针的对象。我们立即用从 new 获得的对象来初始化它。你可以对 auto_ptr 使用 -> 和 *，就像对指针一样（例如，p->at(2) 或 (*p).at(2)），所以我们把 auto_ptr 视为一种指针。然而，在先阅读 auto_ptr 文档之前，不要复制 auto_ptr；auto_ptr 的语义与你见过的其他所有类型都不同。release() 操作告诉 auto_ptr 将我们的普通指针返还给我们，以便我们可以返回该指针，并且 auto_ptr 在我们返回时不会销毁所指向的对象。如果你想用 auto_ptr 做更有趣的事情（例如，复制一个），请抵制这种诱惑。在作用域结束时保持指针以保证删除，才是 auto_ptr 的用途，而其他用途需要你掌握更专业的技能。这个 auto_ptr 是一种非常专业的设施，用于简单高效地处理像 make_vec() 最后这个版本这样的示例。特别是，auto_ptr 允许我们重复我们的建议：对显式 try 块保持怀疑；大多数可以被某种“资源获取即初始化”技术所取代。

## 19.5.5 vector 的 RAII

即使使用智能指针，例如 auto_ptr，也可能显得有点临时拼凑。我们如何确保已经发现了所有需要保护的指针？我们如何确保已经释放了所有不应在作用域结束时销毁的对象的指针？考虑 §19.3.5 中的 reserve()：

```cpp
template<class T, class A>
void vector<T,A>::reserve(int newalloc)
{
    if (newalloc <= space) return;    // never decrease allocation
    T* p = alloc.allocate(newalloc); // allocate new space
    for (int i = 0; i < sz; ++i) alloc.construct(&p[i], elem[i]); // copy
    for (int i = 0; i < sz; ++i) alloc.destroy(&elem[i]); // destroy
    alloc.deallocate(elem, space);    // deallocate old space
    elem = p;
    space = newalloc;
}
```

请注意，旧元素的复制操作 alloc.construct(&p[i], elem[i]) 可能会抛出异常。所以，p 是我们在 §19.5.1 中警告过的问题的一个例子。哎呀！我们可以应用 auto_ptr 方案。更好的解决方案是后退一步，意识到“向量的内存”是一种资源；也就是说，我们可以定义一个类 vector_base 来表示我们一直在使用的基本概念，即由三个元素定义向量内存使用的图景：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_708_0.png)

在代码中，那是（在添加分配器以完整性之后）

```cpp
template<class T, class A>
struct vector_base {
    A alloc;    // allocator
    T* elem;    // start of allocation
    int sz;     // number of elements
    int space;  // amount of allocated space

    vector_base(const A& a, int n)
        : alloc(a), elem(a.allocate(n)), sz(n), space(n) { }
    ~vector_base() { alloc.deallocate(elem, space); }
};
```

请注意，vector_base 处理的是内存而不是（类型化的）对象。我们的 vector 实现可以使用它来持有所需元素类型的对象。基本上，vector 只是 vector_base 的一个方便接口：

```cpp
template<class T, class A = allocator<T> >
class vector : private vector_base<T,A> {
public:
    // ...
};
```

然后我们可以将 reserve() 重写为更简单、更正确的东西：

```cpp
template<class T, class A>
void vector<T,A>::reserve(int newalloc)
{
    if (newalloc <= space) return; // never decrease allocation
    vector_base<T,A> b(alloc, newalloc); // allocate new space
    for (int i = 0; i < sz; ++i) alloc.construct(&b.elem[i], elem[i]); // copy
    for (int i = 0; i < sz; ++i) alloc.destroy(&elem[i]); // destroy old
    swap(vector_base<T,A>(*this), b); // swap representations
}
```

当我们退出 reserve() 时，旧分配会自动由 vector_base 的析构函数释放——即使退出是由复制操作抛出异常引起的。swap() 函数是标准库算法（来自 <algorithm>），用于交换两个对象的值。我们使用 swap<vector_base<T,A> >(*this, b) 而不是更简单的 swap(*this, b)，因为 *this 和 b 是不同的类型（分别是 vector 和 vector_base），所以我们必须明确我们想要哪个 swap 专门化。

## 试试看

修改 reserve 以使用 auto_ptr。记住在返回前 release。将该方案与 vector_base 方案进行比较。考虑哪个更容易编写，哪个更容易正确。

## 钻研

- 1. 定义 template<class T> struct S { T val; };。
- 2. 添加一个构造函数，以便你可以用一个 T 进行初始化。
- 3. 定义 S<int>、S<char>、S<double>、S<string> 和 S<vector<int>> 类型的变量；用你选择的值初始化它们。
- 4. 读取这些值并打印它们。
- 5. 添加一个函数模板 get()，它返回对 val 的引用。
- 6. 将 get() 的定义放在类之外。
- 7. 将 val 设为私有。
- 8. 使用 get() 再次执行 4。
- 9. 添加一个 set() 函数模板，以便你可以更改 val。
- 10. 用 operator[] 替换 get() 和 set()。
- 11. 提供 operator[] 的 const 和非 const 版本。
- 12. 定义一个函数模板<class T> read_val(T& v)，它从 cin 读取到 v。
- 13. 使用 read_val() 读取到 3 中的每个变量，除了 S<vector<int>> 变量。
- 14. 奖励：定义 template<class T> ostream& operator<<(ostream&, vector<T>&)，以便 read_val() 也能处理 S< vector<int> > 变量。

记住在每个步骤后进行测试。

## 复习

- 1. 我们为什么想要更改 vector 的大小？
- 2. 我们为什么想要为不同的 vector 拥有不同的元素类型？
- 3. 我们为什么不总是定义一个足够大的 vector 来应对所有情况？
- 4. 为新 vector 分配多少备用空间？
- 5. 我们必须在什么时候将 vector 元素复制到新位置？
- 6. 哪些 vector 操作可以在构造后更改 vector 的大小？
- 7. 复制后 vector 的值是什么？
- 8. 哪两个操作定义了 vector 的复制？
- 9. 类对象的默认复制含义是什么？
- 10. 什么是模板？
- 11. 两种最有用的模板参数类型是什么？
- 12. 什么是泛型编程？
- 13. 泛型编程与面向对象编程有何不同？
- 14. array 与 vector 有何不同？
- 15. array 与内置数组有何不同？
- 16. resize() 与 reserve() 有何不同？
- 17. 什么是资源？定义并举例。
- 18. 什么是资源泄漏？
- 19. 什么是 RAII？它解决什么问题？
- 20. auto_ptr 用于什么？

## 术语

- #define 宏 专门化
- at() push_back() 强保证
- auto_ptr RAII 模板
- 基本保证 resize() 模板参数
- 异常 资源 this
- 保证 重新抛出 throw;
- 实例化 自赋值

## 练习

对于每个练习，创建并测试（带输出）定义类的几个对象，以证明你的设计和实现确实按你所想的那样工作。涉及异常时，这可能需要仔细考虑错误可能发生的位置。

- 1. 编写一个模板函数，将一个 vector 的元素添加到任何可以添加元素的对象类型中。
- 2. 编写一个模板函数，它接受 vector<T> vt 和 vector<U> vu 作为参数，并返回所有 vt[i]*vu[i] 的总和。
- 3. 编写一个模板类 Pair，它可以保存任意类型的一对值。使用它来实现一个简单的符号表，就像我们在计算器（§7.8）中使用的那样。
- 4. 将 §17.9.3 中的类 Link 修改为以值的类型作为模板参数的模板。然后用 Link<God> 重新做第 17 章的练习 13。
- 5. 定义一个类 Int，它只有一个 int 类型的成员。为它定义构造函数、赋值以及 +、-、*、/ 运算符。测试它，并根据需要改进其设计（例如，定义 << 和 >> 运算符以方便 I/O）。
- 6. 重复上一个练习，但使用一个类 Number<T>，其中 T 可以是任何数值类型。尝试向 Number 添加 %，并看看当你尝试对 Numbers<double> 和 Number<int> 使用 % 时会发生什么。
- 7. 用你对练习 2 的解决方案尝试一些 Numbers。

