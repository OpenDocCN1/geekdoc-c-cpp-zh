

为了释放由**new**分配的空间，**delete**和**delete[]**必须能够确定所分配对象的大小。这意味着使用标准实现的**new**分配的对象将比静态对象占用稍多的空间。至少需要空间来存储对象的大小。通常，每次分配使用两个或更多字用于空闲存储管理。大多数现代机器使用8字节字。当我们分配许多对象或大型对象时，这种开销并不显著，但如果我们在空闲存储上分配大量小对象（例如，**ints**或**Point**s），它可能会变得重要。

请注意，**vector**（§4.4.1，§31.4）是一个合适的对象，因此可以使用普通的**new**和**delete**进行分配和释放。例如：

```cpp
void f(int n)
{
	vector<int>* p = new vector<int>(n); // individual object
	int* q = new int[n]; // array
	// ... 
	delete p;
	delete[] q;
}
```

**delete[]**运算符仅可应用于由数组的**new**返回的指向数组的指针或空指针（§7.2.2）。对空指针应用**delete[]**没有效果。

但是，请不要使用**new**创建局部对象。例如：

```cpp
void f1()
{
	X* p = new X;
	// ... use *p ... 
	delete p;
}
```

这样写很冗长、低效且容易出错（§13.3）。特别是，在**delete**之前发生的**return**或抛出的异常会导致内存泄漏（除非添加更多代码）。相反，请使用局部变量：

```cpp
void f2()
{
	X x;
	// ... use x ... 
}
```

局部变量**x**在退出**f2**时隐式销毁。

## 11.2.3 获取内存空间

空闲存储运算符**new**、**delete**、**new[]**和**delete[]**是使用`<new>`头文件中呈现的函数实现的：

```cpp
void* operator new(size_t); // allocate space for individual object
void operator delete(void* p); // if (p) deallocate space allocated using operator new()
```

## 11.2.4 重载 new

默认情况下，运算符`new`在空闲存储上创建其对象。如果我们希望将对象分配在其他地方怎么办？考虑一个简单的类：

```cpp
class X {
 public:
  X(int);
  // ...
};
```

我们可以通过提供带有额外参数的分配器函数（§11.2.3），然后在使用new时提供这样的额外参数，将对象放置在任何地方：

```cpp
void* operator new(size_t, void* p) { return p; } // explicit placement operator
void* buf = reinterpret_cast<void*>(0xF00F); // significant address
X* p2 = new(buf) X; // construct an X at buf; // invokes: operator new(sizeof(X),buf)
```

由于这种用法，为运算符new()提供额外参数的 new(buf) X 语法被称为放置语法。请注意，每个运算符 new() 都将其大小作为第一个参数，并且分配的对象大小是隐式提供的（§19.2.5）。new 运算符使用的运算符 new() 是由通常的参数匹配规则（§12.3）选择的；每个运算符 new() 都有一个 size_t 作为其第一个参数。

“放置运算符 new” 是最简单的此类分配器。它定义在标准头文件 <new> 中：

```cpp
void* operator new(size_t sz, void* p) noexcept; // place object of size sz at p
void* operator new[](size_t sz, void* p) noexcept; // place object of size sz at p
void operator delete(void* p, void*) noexcept; // if (p) make p invalid
void operator delete[](void* p, void*) noexcept; // if (p) make p invalid
```

“放置 delete” 运算符除了可能通知垃圾收集器被删除的指针不再安全派生（§34.5）外，什么也不做。

放置 new 结构也可用于从特定区域分配内存：

```cpp
class Arena {
public:
    virtual void* alloc(size_t) = 0;
    virtual void free(void*) = 0;
    // ...
};
```

```cpp
void* operator new(size_t sz, Arena& a)
{
    return a->alloc(sz);
}
```

现在，可以根据需要从不同的区域分配任意类型的对象。例如：

```cpp
extern Arena* Persistent;
extern Arena* Shared;

void g(int i)
{
    X* p = new(Persistent) X(i); // X in persistent storage
    X* q = new(Shared) X(i); // X in shared memory
    // ...
}
```

将对象放置在一个不由标准空闲存储管理器（直接）控制的区域意味着在销毁对象时需要一些谨慎。其基本机制是显式调用析构函数：

```cpp
void destroy(X* p, Arena* a)
{
    p->~X();    // call destructor
    a->free(p);    // free memory
}
```

请注意，应避免显式调用析构函数，除非在资源管理类实现中。甚至大多数资源句柄也可以使用**new**和**delete**编写。然而，如果不使用显式析构函数调用，将很难实现沿标准库**vector**（§4.1，§31.3.3）路线的高效通用容器。初学者在显式调用析构函数前应该三思，并且在这样做之前也应该询问更有经验的同事。

参见 §13.6.1 了解放置**new**如何与异常处理交互的示例。

数组放置没有特殊语法。也不需要，因为任意类型都可以通过放置**new**分配。但是，可以为数组定义**operator delete()**（§11.2.3）。

### 11.2.4.1 noexcept new

在必须避免异常的（§13.1.5）程序中，我们可以使用**new**和**delete**的**nothrow**版本。例如：

```cpp
void f(int n)
{
    int* p = new(nothrow) int[n];    // allocate n ints on the free store
    if (p == nullptr) {// no memory available
        // ... handle allocation error ...
    }
    // ...
    operator delete(p, nothrow);    // deallocate "p"
}
```

**nothrow**是标准库类型**nothrow_t**的一个对象的名称，用于消除歧义；**nothrow**和**nothrow_t**在`<new>`中声明。

实现此功能的函数在`<new>`中：

```cpp
void* operator new(size_t sz, const nothrow_t&) noexcept;    // allocate sz bytes;
                                                              // return nullptr if allocation failed
void operator delete(void* p, const nothrow_t&) noexcept;    // deallocate space allocated by new
void* operator new[](size_t sz, const nothrow_t&) noexcept;  // allocate sz bytes;
                                                              // return nullptr if allocation failed
void operator delete[](void* p, const nothrow_t&) noexcept;  // deallocate space allocated by new
```

如果内存不足以分配，这些**operator new**函数返回**nullptr**，而不是抛出**bad_alloc**。

## 11.3 列表

除了用于初始化命名变量（§6.3.5.2）之外，{}列表还可以在许多（但不是所有）位置作为表达式使用。它们可以表现为两种形式：

- 由类型限定，T{...}，意味着“创建一个类型为 T 的对象，并由 T{...} 初始化”（§11.3.2）；
- 无资格的 {...}，其类型必须根据使用上下文确定（§11.3.3）。

例如：

```cpp
struct S { int a, b; };
struct SS { double a, b; };

void f(S);       // f() takes an S

void g(S);
void g(SS);      // g() is overloaded

void h()
{
    f({1,2});    // OK: call f(S(1,2))

    g({1,2});    // error: ambiguous
    g(S{1,2});   // OK: call g(S)
    g(SS{1,2});  // OK: call g(SS)
}
```

与初始化命名变量的用法（§6.3.5）一样，列表可以有零个、一个或多个元素。由于 {}-列表用于构造某个类型的对象，因此元素的数量及其类型必须是构造该类型对象所需的。

### 11.3.1 实现模型

{}-列表的实现模型分为三部分：

- 如果 {}-列表用作构造函数参数，实现就好像你使用了 {}-列表一样。列表元素不会复制，除非作为按值构造函数参数。
- 如果 {}-列表用于初始化聚合体的元素（数组或没有构造函数的类），每个列表元素初始化聚合体的一个元素。列表元素不会复制，除非作为聚合体元素构造函数的按值参数。
- 如果 {}-列表用于构造 initializer_list 对象，每个列表元素用于初始化 initializer_list 的底层数组的元素。元素通常从 initializer_list 复制到我们要使用的地方。

请注意，这是我们可以用来理解 {}-列表语义的一般模型；只要保留含义，编译器可以应用巧妙的优化。

考虑：

```cpp
vector<double> v = {1, 2, 3.14};
```

标准库 vector 有一个初始值列表构造函数（§17.3.4），所以初始值列表

