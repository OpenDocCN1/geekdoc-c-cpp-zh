
## 34.3.3 weak_ptr

```
double d;
// ...
};
auto p = make_shared<S>(1, "Ankh Morpork", 4.65);
```

现在，p 是一个 shared_ptr<S>，指向在自由存储区上分配的 S 类型对象，该对象包含

```
{1, string("Ankh Morpork"), 4.65}
```

注意，与 unique_ptr::get_deleter() 不同，shared_ptr 的删除器不是成员函数。

weak_ptr 引用一个由 shared_ptr 管理的对象。要访问该对象，可以使用成员函数 lock() 将 weak_ptr 转换为 shared_ptr。weak_ptr 允许访问一个由其他人拥有的对象，该对象

- 你（仅）在它存在时需要访问
- 可能随时被（其他人）删除
- 在其最后一次使用之后必须调用其析构函数（通常用于删除非内存资源）

特别地，我们使用弱指针来打破使用 shared_ptr 管理的数据结构中的循环。

可以把 weak_ptr 看作一个具有两个指针的结构：一个指向（可能被共享的）对象，另一个指向该对象的 shared_ptr 的使用计数结构：

- wp:
- sp1:
- sp2:
- 对象
- 使用计数
- 删除器
- 弱使用计数

“弱使用计数”是必需的，用于保持使用计数结构存活，因为在对象的最后一个 shared_ptr（以及对象）被销毁之后，可能仍有 weak_ptr 存在。

```
template<typename T>
class weak_ptr {
public:
    using element_type = T;
    // ...
};
```

weak_ptr 必须转换为 shared_ptr 才能访问“它的”对象，因此它提供的操作相对较少：

### weak_ptr<T> (§iso.20.7.2.3)

cp 是所含指针；wuc 是弱使用计数

```
weak_ptr wp {};
```

默认构造函数：cp=nullptr；constexpr；noexcept

```
weak_ptr wp {pp};
```

复制构造函数：cp=pp.cp；++wuc；

pp 是 weak_ptr 或 shared_ptr；noexcept

```
wp.~weak_ptr()
```

析构函数：对 *cp 无影响；--wuc

```
wp=pp
```

复制：减少 wuc 并将 wp 设为 pp：weak_ptr(pp).swap(wp)；pp 是 weak_ptr 或 shared_ptr；noexcept

```
wp.swap(wp2)
```

交换 wp 和 wp2 的值；noexcept

```
wp.reset()
```

减少 wuc 并将 wp 设为 nullptr：

```
weak_ptr{}.swap(wp); noexcept
```

```
n=wp.use_count()
```

n 是指向 *cp 的 shared_ptr 的数量；noexcept

```
wp.expired()
```

是否存在指向 *cp 的 shared_ptr？noexcept

```
sp=wp.lock()
```

为 *cp 创建一个新的 shared_ptr；noexcept

```
x=wp.owner_before(pp)
```

x 是一个排序函数（严格弱序；§31.2.2.1）；pp 是 shared_ptr 或 weak_ptr

```
swap(wp,wp2)
```

wp.swap(wp2)；noexcept

考虑旧“小行星游戏”的一种实现。所有小行星都由“游戏”拥有，但每个小行星必须跟踪其邻近的小行星并处理碰撞。碰撞通常会导致一个或多个小行星被销毁。每个小行星必须保留其邻域内其他小行星的列表。注意，出现在这样的邻居列表中不应使小行星保持“存活”（因此 shared_ptr 不合适）。另一方面，当另一个小行星正在查看它时（例如，为了计算碰撞的影响），该小行星不能被销毁。显然，必须调用小行星的析构函数以释放资源（例如与图形系统的连接）。我们需要的是一个可能仍然完整的小行星列表，以及一种暂时“抓住其中一个”的方式。weak_ptr 正好做到了这一点：

```
void owner()
```

```
{
    // ...
    vector<shared_ptr<Asteroid>> va(100);
    for (int i=0; i<va.size(); ++i) {
        // ... calculate neighbors for new asteroid ...
        va[i].reset(new Asteroid(weak_ptr<Asteroid>(va[neighbor])));
        launch(i);
    }
    // ...
}
```

显然，我大幅简化了“所有者”，并只给每个新的 Asteroid 一个邻居。关键在于，我们给 Asteroid 一个指向该邻居的 weak_ptr。所有者保留一个 shared_ptr 来表示所有权，该所有权在 Asteroid 查看时共享（否则不共享）。Asteroid 的碰撞计算大致如下所示：

```
void collision(weak_ptr<Asteroid> p)
{
    if (auto q = p.lock()) {
        // p.lock returns a shared_ptr to p’s object
        // ... that Asteroid still existed: calculate ...
    }
    else {
        // Oops: that Asteroid has already been destroyed
        p.reset();
    }
}
```

注意，即使用户决定关闭游戏并删除所有 Asteroid（通过销毁表示所有权的 shared_ptr），每个正在计算碰撞的 Asteroid 仍然会正确完成：在 p.lock() 之后，它持有一个不会失效的 shared_ptr。

## 34.4 分配器

STL 容器（§31.4）和 string（第 36 章）是资源句柄，用于获取和释放保存其元素的内存。为此，它们使用分配器。分配器的基本目的是为给定类型提供内存来源，并在不再需要该内存时提供归还它的位置。因此，基本的分配器函数是：

```
p=a.allocate(n); // acquire space for n objects of type T
a.deallocate(p,n); // release space for n objects of type T pointed to by p
```

例如：

```
template<typename T>
struct Simple_alloc {
    // use new[] and delete[] to allocate and deallocate bytes
    using value_type = T;

    Simple_alloc() {}

    T* allocate(size_t n)
    { return reinterpret_cast<T*>(new char[n*sizeof(T)]); }

    void deallocate(T* p, size_t n)
    { delete[] reinterpret_cast<char*>(p); }

    // ...
};
```

Simple_alloc 恰好是最简单的符合标准的分配器。注意与 char* 之间的强制转换：allocate() 不调用构造函数，deallocate() 不调用析构函数；它们处理的是内存，而不是类型化对象。

我可以构建自己的分配器，从任意内存区域进行分配：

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
struct My_alloc {
    // use an Arena to allocate and deallocate bytes
    Arena& a;
    My_alloc(Arena& aa) : a(aa) { }
    My_alloc() {}
    // usual allocator stuff
};
```

一旦创建了 Arena，就可以在分配的内存中构造对象：

```
constexpr int sz {100000};
```

```
Arena my_arena1{new char[sz], sz};
```

```
Arena my_arena2{new char[10*sz], 10*sz};
```

```
vector<int> v0; // allocate using default allocator
```

```
vector<int,My_alloc<int>> v1 {My_alloc<int>{my_arena1}}; // construct in my_arena1
```

```
vector<int,My_alloc<int>> v2 {My_alloc<int>{my_arena2}}; // construct in my_arena2
```

```
vector<int,Simple_alloc<int>> v3;
```

```
// construct on free store
```

通常，通过使用别名可以缓解这种冗长。例如：

```
template<typename T>
using Arena_vec = std::vector<T,My_alloc<T>>;
template<typename T>
using Simple_vec = std::vector<T,Simple_alloc<T>>;
My_alloc<int> Alloc2 {my_arena2}; // named allocator object
Arena_vec<complex<double>> vcd {{1,2}, {3,4}}, Alloc2; // explicit allocator
Simple_vec<string> vs {"Sam Vimes", "Fred Colon", "Nobby Nobbs"}; // default allocator
```

只有当分配器对象实际上具有状态时（如 My_alloc），它才会在容器中带来空间开销。这通常通过依赖空基类优化（§28.5）来实现。

### 34.4.1 默认分配器

所有标准库容器（默认）都使用一个使用 new 分配、使用 delete 释放的默认分配器。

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
};
```
