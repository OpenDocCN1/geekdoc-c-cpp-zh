
```cpp
size_t operator()(const Record& r) const
{
    size_t h = 0;
    for (auto x : r.name) {
        h <<= 8;
        h ^= toupper(x);
    }

    return h;
};
```

```cpp
struct Nocase_equal {
    bool operator()(const Record& r, const Record& r2) const
    {
        if (r.name.size()!=r2.name.size()) return false;
        for (int i = 0; i<r.name.size(); ++i)
            if (toupper(r.name[i])!=toupper(r2.name[i]))
                return false;
        return true;
    }
};
```

既然如此，我可以定义并使用一个 `Records` 的 `unordered_set`：

```cpp
unordered_set<Record,Nocase_hash,Nocase_equal> m {
    { {"andy",7}, {"al",9}, {"bill",-3}, {"barbara",12} },
    Nocase_hash{2},
    Nocase_equal{}
};
```

```cpp
for (auto r : m)
    cout << '{' << r.name << ',' << r.val << "}\n";
```

如果（这是最常见的情况）我想为我的哈希函数和相等性函数使用默认值，我只需在构造函数参数中不提及它们即可。默认情况下，`unordered_set` 使用默认版本：

```cpp
unordered_set<Record,Nocase_hash,Nocase_equal> m {
    { {"andy",7}, {"al",9}, {"bill",-3}, {"barbara",12} }
    // use Nocase_hash and Nocase_equal
};
```

通常，编写哈希函数最简单的方法是使用标准库哈希函数，它们作为 `hash` 的特化提供（§31.4.3.2）。例如：

```cpp
size_t hf(const Record& r) { return hash<string>{}(r.name)^hash<int>{}(r.val); }

bool eq (const Record& r, const Record& r2) { return r.name==r2.name && r.val==r2.val; }
```

使用异或（`^`）组合哈希值可以保持它们在 `size_t` 类型值集合上的分布（§3.4.5，§10.3.1）。

给定这个哈希函数和相等性函数，我们可以定义一个 unordered_set：

```cpp
unordered_set<Record,decltype(&hf),decltype(&eq)> m {
    {"andy", 7}, {"al", 9}, {"bill",-3}, {"barbara",12},
    hf,
    eq
};

for (auto r : m)
    cout << "{" << r.name << ',' << r.val << "}\n";
```

我使用 decltype 来避免显式重复 hf 和 eq 的类型。
如果我们手头没有初始化列表，可以改为给出一个初始大小：

```cpp
unordered_set<Record,decltype(&hf),decltype(&eq)> m (10,hf,eq);
```

这也会使专注于哈希和相等性操作稍微容易一些。
如果我们想避免将 hf 和 eq 的定义与它们的使用点分开，可以尝试 lambda：

```cpp
unordered_set<Record,
    function<size_t(const Record&)>,        // value type
    function<bool(const Record&,const Record&)> // hash type
> m { 10,
    [](const Record& r) { return hash<string>{}(r.name)^hash<int>{}(r.val); }, // equality type
    [](const Record& r, const Record& r2) { return r.name==r2.name && r.val==r2.val; }
};
```

使用（具名或匿名）lambda 而不是函数的好处在于，它们可以在函数中局部定义，紧挨着使用处。

然而，在这里，函数可能会带来开销，如果 `unordered_set` 被大量使用，我更愿意避免这种开销。此外，我认为那个版本很凌乱，更倾向于给 lambda 命名：

```cpp
auto hf = [](const Record& r) { return hash<string>{}(r.name)^hash<int>{}(r.val); };
auto eq = [](const Record& r, const Record& r2) { return r.name==r2.name && r.val==r2.val; };
```

```cpp
unordered_set<Record,decltype(hf),decltype(eq)> m (10,hf,eq);
```

最后，我们可能更倾向于通过特化 unordered_map 所使用的标准库 hash 和 equal_to 模板，为所有 Record 的无序容器一次性定义哈希和相等性的含义：

```cpp
namespace std {
    template<>
    struct hash<Record> {
        size_t operator()(const Record& r) const
        {
            return hash<string>{}(r.name)^hash<int>{}(r.val);
        }
    };
}

template<>
struct equal_to<Record> {
    bool operator()(const Record& r, const Record& r2) const
    {
        return r.name==r2.name && r.val==r2.val;
    }
};
```

```cpp
unordered_set<Record> m1;
unordered_set<Record> m2;
```

默认哈希以及通过异或从它得到的哈希通常相当不错。不要在没有实验的情况下急于使用自制哈希函数。

## 31.4.3.5 负载与桶

无序容器实现的重要部分对程序员是可见的。哈希值相同的键被称为“在同一个桶中”（见 §31.2.1）。程序员可以检查并设置哈希表的大小（也称为“桶的数量”）：

| 哈希策略（§iso.23.2.5） | |
|---|---|
| h.hash_function() | h 是 c 的哈希函数 |
| eq==key_eq() | eq 是 c 的相等性测试 |
| c.load_factor() | d 是元素数量除以桶数量：double(size())/d.bucket_count(); noexcept |
| c.max_load_factor() | d 是 c 的最大负载因子；noexcept |
| c.max_load_factor(d) | 将 c 的最大负载因子设置为 d；如果 c 的负载因子接近其最大负载因子，c 将调整哈希表大小（增加桶的数量） |
| c.rehash(n) | 使 c 的桶数量 >= n |
| c.reserve(n) | 为 n 个条目腾出空间（考虑负载因子）：c.rehash(ceil(n/c.max_load_factor())) |

无序关联容器的 load_factor 就是已使用容量所占的比例。例如，如果 capacity() 是 100 个元素，而 size() 是 30，那么 load_factor() 就是 0.3。

注意，设置 max_load_factor()、调用 rehash() 或调用 reserve() 可能是代价很高的操作（最坏情况 O(n·n)），因为它们会——而且在现实场景中通常确实会——导致对所有元素重新哈希。这些函数用于确保在程序执行过程中的相对方便的时刻进行重塑。例如：

```cpp
unordered_set<Record,[] (const Record& r) { return hash(name); }> people;
// ...
constexpr int expected = 1000000; // expected maximum number of elements
people.max_load_factor(0.7); // at most 70% full
people.reserve(expected); // about 1,430,000 buckets
```

你需要通过实验来为给定元素集合和特定哈希函数找到合适的负载因子，但 70%（0.7）通常是一个不错的选择。

| 桶接口（§iso.23.2.5） | |
|---|---|
| n=c.bucket_count() | n 是 c 中桶的数量（哈希表的大小）；noexcept |
| n=c.max_bucket_count() | n 是一个桶中元素的最大可能数量；noexcept |
| m=c.bucket_size(n) | m 是第 n 个桶中的元素数量 |
| i=c.bucket(k) | 键为 k 的元素会在第 i 个桶中 |
| p=c.begin(n) | p 指向桶 n 中的第一个元素 |
| p=c.end(n) | p 指向桶 n 中最后一个元素之后的位置 |
| p=c.cbegin(n) | p 指向桶 n 中的第一个元素；p 是 const 迭代器 |
| p=c.cend(n) | p 指向桶 n 中最后一个元素之后的位置；p 是 const 迭代器 |

将满足 c.max_bucket_count() <= n 的 n 用作桶的索引是未定义的（而且很可能是灾难性的）。

桶接口的一个用途是允许对哈希函数进行实验：糟糕的哈希函数会导致某些键值出现较大的 bucket_count()。也就是说，它会导致许多键被映射到相同的哈希值。

## 31.5 容器适配器

容器适配器为容器提供另一种（通常是受限的）接口。容器适配器旨在仅通过其专用接口使用。特别地，STL 容器适配器不提供对其底层容器的直接访问。它们不提供迭代器或下标访问。

从容器创建容器适配器所用的技术，通常对于以非侵入方式调整类的接口以适应用户需求也很有用。

### 31.5.1 stack

`stack` 容器适配器定义在 `<stack>` 中。它可以用一个部分实现来描述：

```cpp
template<typename T, typename C = deque<T>>
class stack {    // §iso.23.6.5.2
public:
    using value_type = typename C::value_type;
    using reference = typename C::reference;
    using const_reference = typename C::const_reference;
    using size_type = typename C::size_type;
    using container_type = C;
```
