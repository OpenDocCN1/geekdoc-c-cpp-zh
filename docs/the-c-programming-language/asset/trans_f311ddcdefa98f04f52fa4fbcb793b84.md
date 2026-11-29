
```cpp
Enode* expr(bool get)
{
    Enode* left = term(get);

    for (;;) {
        switch (ts.current().kind) {
        case Kind::plus:
        case Kind::minus:
            left = new Enode (ts.current().kind,left,term(true));
            break;
        default:
            return left;                 // return node
        }
    }
}
```

在 `Kind::plus` 和 `Kind::minus` 的情况下，一个新的 `Enode` 会在自由存储区上创建，并通过值 `(ts.current().kind,left,term(true))` 进行初始化。得到的指针被赋值给 `left`，并最终从 `expr()` 返回。

我使用了 {}-列表表示法来指定参数。或者，我也可以使用旧式的 ()-列表表示法来指定初始化器。但是，尝试使用 = 表示法来初始化使用 new 创建的对象会导致错误：

```cpp
int* p = new int = 7; // error
```

如果某个类型拥有默认构造函数，我们可以省略初始化器，但内置类型默认是未初始化的。例如：

```cpp
auto pc = new complex<double>;    // the complex is initialized to (0,0)
auto pi = new int;                // the int is uninitialized
```

这可能令人困惑。为了确保获得默认初始化，请使用 {}。例如：

```cpp
auto pc = new complex<double>{};  // the complex is initialized to (0,0)
auto pi = new int{};              // the int is initialized to 0
```

代码生成器可以使用 `expr()` 创建的 `Enode` 并删除它们：

```cpp
void generate(Enode* n)
{
    switch (n->opar) {
    case Kind::plus:
        // use n
        delete n; // delete an Enode from the free store
    }
}
```

通过 `new` 创建的对象会一直存在，直到被 `delete` 显式销毁。此时，它所占用的空间可以被 `new` 重新利用。C++ 实现并不保证存在一个寻找未被引用对象并使其可供 `new` 重新使用的“垃圾收集器”。因此，我将假设通过 `new` 创建的对象是使用 `delete` 手动释放的。

`delete` 运算符只能应用于由 `new` 返回的指针或 `nullptr`。对 `nullptr` 应用 `delete` 没有任何效果。

如果被删除的对象是具有析构函数的类（§3.2.1.2, §17.2）的实例，那么该析构函数将在 `delete` 释放对象的内存以供重新使用之前被调用。

## 11.2.1 内存管理

自由存储区的主要问题是：

- `泄漏的对象`：人们使用 `new` 然后忘记 `delete` 分配的对象。
- `过早删除`：人们 `delete` 了一个对象，而他们持有指向该对象的其他指针，并且后来使用那个其他指针。
- `双重删除`：一个对象被删除两次，导致其析构函数（如果有的话）被调用两次。

对象泄漏是一个潜在的大问题，因为它可能导致程序耗尽空间。过早删除几乎总是一个棘手的问题，因为指向“已删除对象”的指针不再指向有效的对象（因此读取它可能会得到错误的结果），并且实际上可能指向已被重新用于另一个对象的内存（因此写入它可能会破坏一个不相关的对象）。考虑这个非常糟糕的代码示例：

```cpp
int* p1 = new int[99];
int* p2 = p1;              // potential trouble
delete p1;                 // now p2 doesn't point to a valid object
p1 = nullptr;              // gives a false sense of safety
char* p3 = new char['x'];  // p3 may now point to the memory pointed to by p2
*p2 = 999;                 // this may cause trouble
cout << *p3 << '\n';       // may not print x
```

双重删除是一个问题，因为资源管理器通常无法跟踪代码拥有某个资源。考虑：

```cpp
void sloppy()   // very bad code
{
    int* p = new int[1000];   // acquire memory
    // ... use p ...
    delete[] p;               // release memory

    // ... wait a while ...

    delete[] p;               // but sloppy() does not own 'p'
}
```

到第二个 `delete[]` 时，`p` 指向的内存可能已被重新分配用于其他用途，分配器可能会损坏。将该示例中的 `int` 替换为 `string`，我们将看到 `string` 的析构函数试图读取已被重新分配并可能被其他代码覆盖的内存，并使用它读取的内容来尝试 `delete` 内存。一般来说，双重删除是未定义行为，结果是不可预测的，通常是一场灾难。

人们犯这些错误的原因通常不是恶意，甚至也不是简单的疏忽：在大型程序中一致地释放所有已分配的对象（并且恰好是在计算的正确点释放一次）确实很难。首先，对程序局部部分的分析无法检测到这些问题，因为错误通常涉及多个独立的部分。

作为使用“裸”的 **news** 和 **deletes** 的替代方案，我推荐两种避免此类问题的通用资源管理方法：

- [1] 如果你不必须将对象放在自由存储区上，就不要这样做；优先使用作用域变量。
- [2] 当你在自由存储区上构造对象时，将其指针放入一个具有析构函数的管理对象（有时称为句柄）中，该析构函数将销毁该对象。示例包括 `string`、`vector` 以及其他所有标准库容器、`unique_ptr`（§5.2.1, §34.3.1）和 `shared_ptr`（§5.2.1, §34.3.2）。尽可能让该管理对象是一个作用域变量。使用移动语义（§3.3, §17.5.2）从函数中返回表示为管理对象的大型对象，可以消除许多自由存储区的传统用法。

规则 [2] 通常被称为 RAII（“资源获取即初始化”；§5.2, §13.3），它是避免资源泄漏并使使用异常的异常处理变得简单和安全的基本技术。

标准库的 `vector` 是这些技术的一个示例：

```cpp
void f(const string& s)
{
    vector<char> v;
    for (auto c : s)
        v.push_back(c);
    // ...
}
```

`vector` 将其元素保持在自由存储区上，但它自己处理所有的分配和释放。在这个示例中，`push_back()` 执行 **news** 以获取其元素的空间，并执行 **deletes** 以释放不再需要的空间。然而，`vector` 的用户不需要了解这些实现细节，只需依赖 `vector` 不会泄漏即可。

计算器示例中的 `Token_stream` 是一个更简单的示例（§10.2.2）。在那里，用户可以使用 `new` 并将结果指针交给 `Token_stream` 来管理：

```cpp
Token_stream ts{new istringstream{some_string}};
```

我们不需要仅为了从函数中获取大型对象而使用自由存储区。例如：

```cpp
string reverse(const string& s)
{
    string ss;
    for (int i=s.size()-1; 0<=i; --i)
        ss.push_back(s[i]);
    return ss;
}
```

与 `vector` 类似，`string` 实际上是其元素的句柄。因此，我们将 `ss` 移出 `reverse()` 而不是复制任何元素（§3.3.2）。

资源管理的“智能指针”（例如，`unique_ptr` 和 `shared_ptr`）是这些想法的进一步示例（§5.2.1, §34.3.1）。例如：

```cpp
void f(int n)
{
    int* p1 = new int[n];        // potential trouble
    unique_ptr<int> p2 {new int[n]};
}
```

```cpp
    //
    if (r%2) throw runtime_error("odd");
    delete[] p;            // we may never get here
}
```

对于 f(3)，p1 指向的内存被泄漏了，但 p2 指向的内存被正确且隐式地释放了。

我对使用 new 和 delete 的经验法则是“没有裸 news”；也就是说，new 属于构造函数和类似的操作，delete 属于析构函数，它们共同提供了一种连贯的内存管理策略。此外，new 通常用于资源句柄的参数中。

如果其他方法都失效了（例如，如果有人有很多旧代码，其中包含大量无纪律的 new 使用），C++ 提供了对垃圾收集器的标准接口（§34.5）。

## 11.2.2 数组

对象数组也可以使用 new 创建。例如：

```cpp
char* save_string(const char* p)
{
    char* s = new char[strlen(p)+1];
    strcpy(s,p);        // copy from p to s
    return s;
}
```

```cpp
int main(int argc, char* argv[])
{
    if (argc < 2) exit(1);
    char* p = save_string(argv[1]);
    // ...
    delete[] p;
}
```

“普通”的 delete 运算符用于删除单个对象；delete[] 用于删除数组。

除非你确实必须直接使用 char*，否则标准库的 string 可以用来简化 save_string()：

```cpp
string save_string(const char* p)
{
    return string(p);
}
```

```cpp
int main(int argc, char* argv[])
{
    if (argc < 2) exit(1);
    string s = save_string(argv[1]);
    // ...
}
```

特别是，new[] 和 delete[] 消失了。

