

| shared_ptr<T> 辅助功能（续）（§iso.20.7.2.2.6, §iso.20.7.2.2.7） |
| --- |
| sp==sp2 | sp.cp==sp2.cp; sp 或 sp2 可能是 nullptr |
| sp<=sp2 | less<T>()<sp.cp,sp2.cp; sp 或 sp2 可能是 nullptr |
| sp!=sp2 | !(sp==sp2) |
| sp>=sp2 | sp2<=sp |
| sp>sp2 | !(sp<=sp2) |
| sp<sp2 | !(sp>=sp2) |
| swap(sp,sp2) | sp.swap(sp2) |
| sp2=static_pointer_cast(sp) | 共享指针的 static_cast： |
| | sp2=shared_ptr<T>(static_cast<T*>(sp.cp)); noexcept |
| sp2=dynamic_pointer_cast(sp) | 共享指针的 dynamic_cast： |
| | sp2=shared_ptr<T>(dynamic_cast<T*>(sp.cp)); noexcept |
| sp2=const_pointer_cast(sp) | 共享指针的 const_cast： |
| | sp2=shared_ptr<T>(const_cast<T*>(sp.cp)); noexcept |
| dp=get_deleter<D>(sp) | 如果 sp 具有类型 D 的删除器，*dp 是 sp 的删除器； |
| | 否则，dp=nullptr; noexcept |
| os<<sp | 将 sp 写入 ostream os |

例如：

```
struct S {
    int i;
    string s;
    double d;
    ...
};
```

```
auto p = make_shared<S>(1,"Ankh Morpork",4.65);
```

现在，p 是一个指向在自由存储上分配的类型 S 对象的 shared_ptr<S>，包含 {1,"Ankh Morpork",4.65}。

请注意，与 unique_ptr::get_deleter() 不同，shared_ptr 的删除器不是成员函数。

## 34.3.3 weak_ptr

weak_ptr 指向由 shared_ptr 管理的对象。要访问该对象，weak_ptr 可以使用成员函数 lock() 转换为 shared_ptr。weak_ptr 允许访问由他人拥有的对象，该对象

- 仅在存在时才需要访问
- 可能随时（由他人）被删除
- 最后使用后必须调用其析构函数（通常用于删除非内存资源）

特别是，我们使用弱指针来打破由 shared_ptrs 管理的数据结构中的循环。

可以将 weak_ptr 视为包含两个指针的结构：一个指向（可能共享的）对象，另一个指向该对象的 shared_ptrs 的引用计数结构：

![](img/998771956065977f4779cce408a47b13_1008_0.png)

需要“弱引用计数”来保持引用计数结构存活，因为在对象（及其对象）的最后一个 shared_ptr 销毁后，可能仍存在 weak_ptrs。

```
template<typename T>
class weak_ptr {
public:
    using element_type = T;
    // ...
};
```

weak_ptr 必须转换为 shared_ptr 才能访问“其”对象，因此它提供的操作相对较少：

| weak_ptr<T> => ([iso.20.7.2.3]) |
|---|
| cp 是包含的指针；wuc 是弱引用计数 |
| weak_ptr wp (); | 默认构造函数：cp=nullptr; constexpr; noexcept |
| weak_ptr wp (pp); | 拷贝构造函数：cp=pp.pp; ++wuc; |
| wp.~weak_ptr() | 析构函数：对 cp 无影响；--wuc |
| wp=pp | 拷贝：减少 wuc 并将 wp 设置为 pp；weak_ptr(pp).swap(wp); |
| | pp 是 weak_ptr 或 shared_ptr；noexcept |
| wp.swap(wp2) | 交换 wp 和 wp2 的值；noexcept |
| wp.reset() | 减少 wuc 并将 wp 设置为 nullptr； |
| | weak_ptr<T>::swap(wp2); noexcept |
| n=wp.use_count() | n 是指向 cp 的 shared_ptr 的数量；noexcept |
| wp.expired() | 是否有指向 cp 的 shared_ptr？noexcept |
| sp=wp.lock() | 为 cp 创建一个新的 shared_ptr；noexcept |
| x=wp.owner_before(pp) | x 是一个排序函数（严格弱序；§31.2.2.1）； |
| | pp 是 shared_ptr 或 weak_ptr |
| swap(wp, wp2) | wp.swap(wp2); noexcept |

考虑旧“小行星游戏”的一个实现。所有小行星都由“游戏”拥有，但每个小行星都必须跟踪邻近的小行星并处理碰撞。碰撞通常会导致一个或多个小行星被销毁。每个小行星必须保存其邻域中其他小行星的列表。请注意，处于此类邻居列表不应使小行星“保持存活”（因此 shared_ptr 不合适）。另一方面，当另一个小行星正在查看它时（例如，计算碰撞效果），不应销毁小行星。显然，必须调用小行星析构函数以释放资源（例如与图形系统的连接）。我们需要的是一份可能仍然完好的小行星列表，以及一种“暂时抓住其中一个”的方法。weak_ptr 正好满足这一需求：

```
void owner()
{
    // ...
    vector<shared_ptr<Asteroid>> va(100);
    for (int i=0; i<va.size(); ++i) {
        // ... calculate neighbors for new asteroid ...
        va[i].reset(new Asteroid(weak_ptr<Asteroid>(va[neighbor])));
        launch();
    }
    // ...
}
```

显然，我大大简化了“所有者”，并为每个新的 Asteroid 只给了一个邻居。关键是我们给 Asteroid 一个指向该邻居的 weak_ptr。所有者保留一个 shared_ptr 来表示当 Asteroid 正在查看时（但不是其他时候）共享的所有权。Asteroid 的碰撞计算大致如下：

```
void collision(weak_ptr<Asteroid>& p)
{
    if (auto q = p.lock()) { // p.lock returns a shared_ptr to p’s object
        // ... that Asteroid still exists: calculate ...
    } else { // Oops: that Asteroid has already been destroyed
        p.reset();
    }
}
```

请注意，即使用户决定关闭游戏并删除所有 Asteroids（通过销毁表示所有权的 shared_ptrs），任何正在计算碰撞的 Asteroid 仍能正确完成：在 p.lock() 之后，它持有一个不会失效的 shared_ptr。

## 34.4 分配器

STL 容器（§31.4）和 string（第 36 章）是资源句柄，用于获取和释放内存以保存其元素。为此，它们使用分配器。分配器的基本目的是为给定类型提供内存来源，并在不再需要时提供归还内存的位置。因此，基本的分配器函数是：

- p=a.allocate(n); // 为 n 个类型 T 的对象获取空间
- a.deallocate(p,n); // 释放 p 指向的 n 个类型 T 对象的空间

例如：

```
template<typename T>
struct Simple_alloc {
    using value_type = T;    // use new[] and delete[] to allocate and deallocate bytes
    Simple_alloc() {}
    T* allocate(size_t n)
    {
        return reinterpret_cast<T*>(new char[n*sizeof(T)]);
    }
    void deallocate(T* p, size_t n)
    {
        delete[] reinterpret_cast<char*>(p);
    }
    // ...
};
```

Simple_alloc 碰巧是最简单的符合标准的分配器。注意 char* 之间的强制转换：allocate() 不调用构造函数，deallocate() 不调用析构函数；它们处理的是内存，而不是类型化对象。

我可以构建自己的分配器，从任意内存区域分配：

```
class Arena {
    void* p;
    int s;
    public:
    Arena(void* pp, int ss); // allocate from p[0..ss-1]
};
```

```
template<typename T>
struct My_alloc : Arena {
    using value_type = T;
    My_alloc(Arena& aa) : a(aa) {}
    My_alloc() {    // usual allocator stuff
    }
};
```

一旦创建了 arena，就可以在分配的内存中构造对象：

```
constexpr int sz{100000};
Arena my_arena1{new char[sz],sz};
Arena my_arena2{new char[10*sz],10*sz};
vector<int> v0;// allocate using default allocator
vector<int,My_alloc<int>> v1 {My_alloc<int>{my_arena1}}; // construct in my_arena1
vector<int,My_alloc<int>> v2 {My_alloc<int>{my_arena2}}; // construct in my_arena2
vector<int,Simple_alloc<int>> v3;    // construct on free store
```

通常，可以通过使用别名来减轻冗长。例如：

```
template<typename T>
using Arena_vec = std::vector<T, My_alloc<T>>;
template<typename T>
using Simple_vec = std::vector<T, Simple_alloc<T>>;
using Simple_vec = std::vector<T, Simple_alloc<T>>;

My_alloc<int> Alloc2 (my_arena2); // named allocator object

Arena_vec<complex<double>> vcd ({11.2}, {3.4}), Alloc2); // explicit allocator
Simple_vec<string> vs ("Sam Vimes", "Fred Colon", "Nobby Nobbs"); // default allocator
```

只有当分配器的对象实际具有状态（如 My_alloc）时，它才会在容器中引入作用域开销。这通常通过依赖空基类优化（§28.5）来实现。

### 34.4.1 默认分配器

所有标准库容器（默认情况下）都使用一个默认分配器，该分配器使用 new 分配内存并使用 delete 释放内存。

```
template<typename T>
class allocator {
public:
    using size_type = size_t;
    using difference_type = ptrdiff_t;
    using pointer = T*;
    using const_pointer = const T*;
    using reference = T&;
    using const_reference = const T&;
    using value_type = T;

template<typename U>
struct rebind { using other = allocator<U>; };

allocator() noexcept;
allocator(const allocator&) noexcept;
template<typename U>
allocator(const allocator<U>&) noexcept;
~allocator();

pointer address(reference x) const noexcept;
const_pointer address(const_reference x) const noexcept;

pointer allocate(size_type n, allocator<void>::const_pointer hint = 0); // allocate n bytes
void deallocate(pointer p, size_type n); // deallocate n bytes

size_type max_size() const noexcept;

template<typename U, typename... Args>
void construct(U* p, Args&&... args); // new(p) U(args)
```

