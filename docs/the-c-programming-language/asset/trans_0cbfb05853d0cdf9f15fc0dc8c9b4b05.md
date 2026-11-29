

迭代器标签是用于根据迭代器的类型在算法中进行选择的类型。例如，随机访问迭代器可以直接跳转到某个元素：

```cpp
template<typename Iter>
void advance_helper(Iter p, int n, random_access_iterator_tag)
{
    p+=n;
}
```

另一方面，前向迭代器必须通过每次移动一步（例如，沿着链表中的链接）才能到达第 n 个元素：

```cpp
template<typename Iter>
void advance_helper(Iter p, int n, forward_iterator_tag)
{
    if (0<n)
        while (n--) ++p;
    else if (n<0)
        while (n++) --p;
}
```

给定这些辅助函数，advance() 可以一致地使用最优算法：

```cpp
template<typename Iter>
void advance(Iter p, int n)    // use the optimal algorithm
{
    advance_helper(p,n,typename iterator_traits<Iter>::iterator_category());
}
```

通常，advance() 和/或 advance_helper() 会被内联，以确保这种标签分发技术不会引入任何运行时开销。这种技术的变体在 STL 中无处不在。

迭代器的关键特性由 iterator_traits 中的别名描述：

```cpp
template<typename Iter>
struct iterator_traits {
    using value_type = typename Iter::value_type;
    using difference_type = typename Iter::difference_type;
    using pointer = typename Iter::pointer;            // pointer type
    using reference = typename Iter::reference;        // reference type
    using iterator_category = typename Iter::iterator_category; // (tag)
};
```

对于没有这些成员类型的迭代器（例如 int*），我们提供 iterator_traits 的特化版本：

```cpp
template<typename T>
struct iterator_traits<T*> {                // specialization for pointers
    using difference_type = ptrdiff_t;
    using value_type = T;
    using pointer = T*;
    using reference = T&;
    using iterator_category = random_access_iterator_tag;
};
```

我们通常不能这样写：

```cpp
template<typename Iter>
typename Iter::value_type read(Iter p, int n)        // not general
{
    // ... do some checking ...
    return p[n];
}
```

这是一个潜伏的错误。使用指针参数调用这个 `read()` 将会出错。编译器会捕获到这一点，但错误信息可能会大量且晦涩。相反，我们可以写：

```cpp
template<typename Iter>
typename iterator_traits<Iter>::value_type read(Iter p, int n)        // more general
{
    // ... do some checking ...
    return p[n];
}
```

想法是找到迭代器的一个属性，你要查看它的 `iterator_traits`（§28.2.4），而不是查看迭代器本身。为了避免直接引用 `iterator_traits`（毕竟它只是一个实现细节），我们可以定义一个别名。例如：

```cpp
template<typename Iter>
using Category<Iter> = typename std::iterator_traits<Iter>::iterator_category;

template<typename Iter>
using Difference_type<Iter> = typename std::iterator_traits<Iter>::difference_type;
```

因此，如果我们想知道两个迭代器（指向同一个序列）之间的差的类型，我们有几种选择：

```cpp
template<typename Iter>
void f(Iter p, Iter q)
{
    Iter::difference_type d1 = distance(p,q);        // syntax error: "typename" missing

    typename Iter::difference_type d2 = distance(p,q);  // doesn't work for pointers, etc.

    typename iterator_traits<Iter>::difference_type d3 = distance(p,q);        // OK, but ugly
    Difference_type<Iter> d4 = distance(p,q);        // OK, much better

    auto d5 = distance(p,q);        // OK, if you don't need to mention the type explicitly
    // ...
}
```

我推荐最后两种替代方案。

`iterator` 模板仅仅是将迭代器的关键特性打包到一个 `struct` 中，以便于迭代器的实现者使用，并提供了一些默认值：

```cpp
template<typename Cat, typename T, typename Dist = ptrdiff_t, typename Ptr = T*, typename Ref = T&>
struct iterator {
    using value_type = T;
    using difference_type = Dist; // type used by distance()
    using pointer = Ptr;
    using reference = Ref;
    using iterator_category = Cat; // category tag
};
```

## 33.1.4 迭代器操作

根据其类别（§33.1.2），迭代器提供以下操作的一部分或全部：

| **迭代器操作**（§iso.24.2.2） | |
|---|---|
| `++p` | 前置递增（前进一个元素）：使 **p** 指向下一个元素或最后一个元素之后的位置；结果值为递增后的值 |
| `p++` | 后置递增（前进一个元素）：使 **p** 指向下一个元素或最后一个元素之后的位置；结果值为 **p** 递增前的值 |
| `*p` | 访问（解引用）：`*p` 指向 **p** 所指向的元素 |
| `--p` | 前置递减（后退一个元素）：使 **p** 指向前一个元素；结果值为递减后的值 |
| `p--` | 后置递减（后退一个元素）：使 **p** 指向前一个元素；结果值为 **p** 递减前的值 |
| `p[n]` | 访问（下标）：`p[n]` 指向 **p**+n 所指向的元素；等价于 `*(p+n)` |
| `p->m` | 访问（成员访问）：等价于 `(*p).m` |
| `p==q` | 相等性：**p** 和 **q** 是否指向同一个元素，或者是否都指向最后一个元素之后的位置？ |
| `p!=q` | 不等性：`! (p==q)` |
| `p<q` | **p** 是否指向 **q** 所指向元素之前的元素？ |
| `p<=q` | `p<q` \|\| `p==q` |
| `p>q` | **p** 是否指向 **q** 所指向元素之后的元素？ |
| `p>=q` | `p>q` \|\| `p==q` |
| `p+=n` | 前进 n：使 **p** 指向其当前指向元素之后的第 n 个元素 |
| `p-=n` | 后退 n：使 **p** 指向其当前指向元素之前的第 n 个元素 |
| `q=p+n` | **q** 指向 **p** 所指向元素之后的第 n 个元素 |
| `q=p-n` | **q** 指向 **p** 所指向元素之前的第 n 个元素 |

**++p** 返回 **p** 的引用，而 **p++** 必须返回持有旧值的 **p** 的副本。因此，对于更复杂的迭代器，**++p** 可能比 **p++** 更高效。

以下操作对于每个可实现它们的迭代器都有效，但它们可能在随机访问迭代器上运行得更高效（见 §33.1.2）：

| 迭代器操作（§iso.24.4.4） | |
|---|---|
| `advance(p,n)` | 类似于 `p+=n`；`p` 至少必须是输入迭代器 |
| `distance(p,q)` | 类似于 `q-p`；`p` 至少必须是输入迭代器 |
| `q=next(p,n)` | 类似于 `q=p+n`；`p` 至少必须是前向迭代器 |
| `q=next(p)` | `q=next(p,1)` |
| `q=prev(p,n)` | 类似于 `q=p-n`；`p` 至少必须是双向迭代器 |
| `q=prev(p)` | `q=prev(p,1)` |

在每种情况下，如果 `p` 不是随机访问迭代器，算法将执行 `n` 步。

## 33.2 迭代器适配器

在 `<iterator>` 中，标准库提供了适配器，用于从给定的迭代器类型生成有用的相关迭代器类型：

| 迭代器适配器 | | |
|---|---|---|
| `reverse_iterator` | 反向迭代器 | §33.2.1 |
| `back_insert_iterator` | 在末尾插入 | §33.2.2 |
| `front_insert_iterator` | 在开头插入 | §33.2.2 |
| `insert_iterator` | 在任意位置插入 | §33.2.2 |
| `move_iterator` | 移动而非复制 | §33.2.3 |
| `raw_storage_iterator` | 写入未初始化的存储区 | §34.6.2 |

用于 `istream` 的迭代器在 §38.5 中描述。

### 33.2.1 反向迭代器

使用迭代器，我们可以从 `b` 遍历序列 `[b:e)` 到 `e`。如果序列允许双向访问，我们也可以反向遍历该序列，从 `e` 到 `b`。执行此操作的迭代器称为 `reverse_iterator`。`reverse_iterator` 从由其底层迭代器定义的序列末尾遍历到该序列的开头。为了获得一个半开区间，我们必须将 `b-1` 视为末尾之后的位置，将 `e-1` 视为序列的开头：`[e-1:b-1)`。因此，反向迭代器及其对应迭代器之间的基本关系是 `&*(reverse_iterator(p))==&(p-1)`。特别地，如果 `v` 是一个 `vector`，`v.rbegin()` 指向其最后一个元素，即 `v[v.size()-1]`。考虑：

![](img/5a770be110e10d07c9c365ae98349a20_974_0.png)

使用 `reverse_iterator` 时，这个序列可以看作如下：

