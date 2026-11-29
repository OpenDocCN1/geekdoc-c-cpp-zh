

| Operation | Effect |
| :--- | :--- |
| `shared_ptr<T>() sp` | 默认构造函数；创建一个空的共享指针，使用默认删除器（调用 `delete`） |
| `shared_ptr<T>() sp(ptr)` | 创建一个拥有 `*ptr` 的共享指针，使用默认删除器（调用 `delete`） |
| `shared_ptr<T>() sp(ptr, del)` | 创建一个拥有 `*ptr` 的共享指针，使用 `del` 作为删除器 |
| `shared_ptr<T>() sp(ptr, del, ac)` | 创建一个拥有 `*ptr` 的共享指针，使用 `del` 作为删除器和 `ac` 作为分配器 |
| `shared_ptr<T>() sp(nullptr)` | 创建一个空的共享指针，使用默认删除器（调用 `delete`） |
| `shared_ptr<T>() sp(nullptr, del)` | 创建一个空的共享指针，使用 `del` 作为删除器 |
| `shared_ptr<T>() sp(nullptr, del, ac)` | 创建一个空的共享指针，使用 `del` 作为删除器和 `ac` 作为分配器 |
| `shared_ptr<T>() sp(sp2)` | 创建一个与 `sp2` 共享所有权的共享指针 |
| `shared_ptr<T>() sp(move(sp2))` | 创建一个拥有 `sp2` 之前所拥有指针的共享指针（之后 `sp2` 为空） |
| `shared_ptr<T>() sp(sp2, ptr)` | 别名构造函数；创建一个共享 `sp2` 所有权但引用 `*ptr` 的共享指针 |
| `shared_ptr<T>() sp(wp)` | 从弱指针 `wp` 创建一个共享指针 |
| `shared_ptr<T>() sp(move(up))` | 从 `unique_ptr` `up` 创建一个共享指针 |
| `shared_ptr<T>() sp(move(ap))` | 从 `auto_ptr` `ap` 创建一个共享指针 |
| `~shared_ptr()` | 析构函数；如果 `sp` 拥有一个对象，则调用删除器 |
| `sp = sp2` | 赋值（之后 `sp` 与 `sp2` 共享所有权，放弃之前拥有的对象的所有权） |
| `sp = move(sp2)` | 移动赋值（`sp2` 将所有权转移给 `sp`） |
| `sp = move(up)` | 赋值 `unique_ptr` `up`（`up` 将所有权转移给 `sp`） |
| `sp = move(ap)` | 赋值 `auto_ptr` `ap`（`ap` 将所有权转移给 `sp`） |
| `sp1.swap(sp2)` | 交换 `sp1` 和 `sp2` 的指针和删除器 |
| `swap(sp1, sp2)` | 交换 `sp1` 和 `sp2` 的指针和删除器 |
| `sp.reset()` | 放弃所有权并将共享指针重新初始化为空 |
| `sp.reset(ptr)` | 放弃所有权并重新初始化共享指针，拥有 `*ptr`，使用默认删除器（调用 `delete`） |
| `sp.reset(ptr, del)` | 放弃所有权并重新初始化共享指针，拥有 `*ptr`，使用 `del` 作为删除器 |
| `sp.reset(ptr, del, ac)` | 放弃所有权并重新初始化共享指针，拥有 `*ptr`，使用 `del` 作为删除器和 `ac` 作为分配器 |
| `make_shared(...)` | 为由传入参数初始化的新对象创建一个共享指针 |
| `allocate_shared(ac, ...)` | 为由传入参数初始化的新对象创建一个共享指针，使用分配器 `ac` |
| `sp.get()` | 返回存储的指针（通常是拥有对象的地址，如果没有则为 `nullptr`） |
| `*sp` `sp->...` | 返回拥有的对象（如果没有则为未定义行为）为拥有的对象提供成员访问（如果没有则为未定义行为） |
| `sp.use_count()` | 返回共享所有者的数量（包括 `sp`），如果共享指针为空则返回 0 |
| `sp.unique()` | 返回 `sp` 是否是唯一所有者（等价于 `sp.use_count() == 1` 但可能更快） |
| `if (sp)` | 运算符 `bool()`：产生 `sp` 是否为空 |
| `sp1 == sp2` `sp1 != sp2` `sp1 < sp2` `sp1 <= sp2` `sp1 > sp2` `sp1 >= sp2` | 对存储的指针调用 `==`（可能为 `nullptr`）对存储的指针调用 `!=`（可能为 `nullptr`）对存储的指针调用 `<`（可能为 `nullptr`）对存储的指针调用 `<=`（可能为 `nullptr`）对存储的指针调用 `>`（可能为 `nullptr`）对存储的指针调用 `>=`（可能为 `nullptr`） |
| `static_pointer_cast(sp)` `dynamic_pointer_cast(sp)` `const_pointer_cast(sp)` | `sp` 的 `dynamic_cast<>` 语义 `sp` 的 `dynamic_cast<>` 语义 `sp` 的 `const_cast<>` 语义 |
| `get_deleter(sp)` | 返回删除器的地址（如果有），否则返回 `nullptr` |
| `strm << sp` | 对其原始指针调用输出运算符（等同于 `strm << sp.get()`） |
| `sp.owner_before(sp2)` `sp.owner_before(wp)` | 与另一个共享指针提供严格弱序 与一个弱指针提供严格弱序 |

## 表 5.4. shared_ptr 的操作，第 2 部分

get_deleter() 返回定义为删除器的函数的指针（如果有），否则返回 nullptr。只要有共享指针拥有该删除器，该指针就是有效的。但是，要获取删除器，必须将其类型作为模板参数传递。例如：

```
auto del = [] (int* p) {
    delete p;
};
std::shared_ptr<int> p(new int, del);
decltype(del)* pd = std::get_deleter<decltype(del)>(p);
```

请注意，共享指针不提供 release() 操作来放弃所有权并将对象的控制权返回给调用者。原因是其他共享指针可能仍然拥有该对象。

## 更高级的 shared_ptr 操作

提供了一些可能不明显的操作。其中大部分是与 [N2351:SharedPtr] 一起提出和引入的。

接受另一个共享指针和一个额外原始指针的构造函数是所谓的别名构造函数，它允许你捕获一个对象拥有另一个对象的事实。例如：

```
struct X
{
    int a;
};

shared_ptr<X> px(new X);
shared_ptr<int> pi(px, &px->a);
```

类型为 X 的对象"拥有"其成员 a，因此要创建指向 a 的共享指针，需要通过别名构造函数将其附加到引用计数来保持周围对象存活。还有其他更复杂的示例，例如引用容器元素或共享库符号。10

请注意，作为后果，程序员必须确保两个对象的生命周期匹配。否则，可能会出现悬空指针或资源泄漏。例如：

```
shared_ptr<X> sp1(new X);
shared_ptr<X> sp2(sp1,new X); // ERROR: delete for this X will never be called

sp1.reset(); // deletes first X; makes sp1 empty
shared_ptr<X> sp3(sp1,new X); // use_count()==0, but get()!=nullptr
```

make_shared() 和 allocate_shared() 均提供用于优化共享对象及其关联控制块（例如，维护使用计数）的创建。请注意

```
shared_ptr<X>(new X(...))
```

执行两次分配：一次用于 X，一次用于控制块（例如，由共享指针用于管理其使用计数）。使用

```
make_shared<X>(...)
```

代替要快得多，只执行一次分配，而且更安全，因为 X 的分配成功但控制块分配失败的情况不可能发生。allocate_shared() 允许在此处将你自己的分配器作为第一个参数传递。

转换运算符允许将指针转换为不同的类型。语义与相应的运算相同，结果是另一个不同类型的共享指针。请注意，使用普通转换运算符是不可能的，因为这会导致未定义行为：

```
shared_ptr<void> sp(new int); // shared pointer holds a void* internally
...
shared_ptr<int>(static_cast<int*>(sp.get())) // ERROR: undefined behavior
static_pointer_cast<int*>(sp) // OK
```

## 类 `weak_ptr` 详解

如在第 5.2.2 节（第 84 页）中介绍，类 `weak_ptr` 是类 `shared_ptr` 的一个辅助类，用于在不拥有对象的情况下共享对象。其 use_count() 返回对象的 `shared_ptr` 所有者数量，共享该对象的 `weak_ptr` 不计入。此外，`weak_ptr` 可以为空，即如果它不是由 `shared_ptr` 初始化，或者相应对象的最后一个所有者已被删除。类 `weak_ptr`<> 也针对初始指针引用的对象类型进行模板化：

```
namespace std {
    template <typename T>
    class weak_ptr
    {
        public:
            typedef T element_type;
            ...
    };
}
```

表 5.5 列出了为弱指针提供的所有操作。

默认构造函数创建一个空的弱指针，这意味着 expired() 返回 true。因为 lock() 返回一个共享指针，所以对象的使用计数在共享指针的生命周期内递增。这是处理弱指针共享的对象的唯一方式。

## 线程安全的共享指针接口

一般来说，共享指针不是线程安全的。因此，为了避免由于数据竞争（参见第 18.4.1 节，第 982 页）导致的未定义行为，当共享指针在多个线程中引用同一对象时，必须使用互斥量或锁等技术。但是，在另一个线程修改使用计数时读取它不会引入数据竞争，尽管该值可能不是最新的。事实上，一个线程可能检查使用计数，而另一个线程可能操纵它。有关详细信息，请参见第 18 章。

与普通指针的原子 C 风格接口相对应（参见第 18.7.3 节，第 1019 页），为共享指针提供了重载版本，允许并发处理共享指针。请注意，指的是对指针的并发访问，而不是对它们引用的值的并发访问。例如：11

```
std::shared_ptr<X> global; // initially nullptr

void foo()
{
    std::shared_ptr<X> local{new X};
    ...
    std::atomic_store(&global,local);
}
```

> 11 感谢 Anthony Williams 提供此示例。

