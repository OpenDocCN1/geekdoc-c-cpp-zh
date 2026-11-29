
## list<T> 的操作（§iso.23.3.5.5）

p 指向 lst 的一个元素或 lst.end()

lst.splice(p,lst2)
    在 p 之前插入 lst2 的元素；lst2 变为空

lst.splice(p,lst2,p2)
    在 p 之前插入 lst2 中 p2 指向的元素；
    p2 指向的元素从 lst2 中移除

lst.splice(p,lst2,b,e)
    在 p 之前插入来自 lst2 的元素 [b,e)；
    元素 [b,e) 从 lst2 中移除

splice() 操作不会复制元素值，也不会使指向元素的迭代器失效。例如：

```cpp
list<int> lst1 {1,2,3};
list<int> lst2 {5,6,7};

auto p = lst1.begin();
++p;                            // p points to 2

auto q = lst2.begin();
++q;                            // q points to 6

lst1.splice(p,lst2);
    // lst1 is now {1,5,6,7,2,3}; lst2 is now {}
// p still points to 2 and q still points to 6
```

forward_list 无法访问迭代器所指向元素之前的元素（它没有前递减链接），因此其 emplace()、insert()、erase() 和 splice() 操作作用于迭代器之后的位置：

## forward_list<T> 的操作（§iso.23.3.4.6）

p2=lst.emplace_after(p,args)
    在 p 之后就地构造由 args 构造的元素；
    p2 指向新元素

p2=lst.insert_after(p,x)
    在 p 之后插入 x；p2 指向新元素

p2=lst.insert_after(p,n,x)
    在 p 之后插入 x 的 n 个副本；
    p2 指向最后一个新元素

p2=lst.insert_after(p,b,e)
    在 p 之后插入 [b,e)；p2 指向最后一个新元素

p2=lst.insert_after(p,ilist)
    在 p 之后插入 {elem}；
    p2 指向最后一个新元素；elem 是 initializer_list

p2=lst.erase_after(p)
    擦除 p 之后的元素；
    p2 指向 p 之后的元素或 lst.end()

p2=lst.erase_after(b,e)
    擦除 [b,e)；p2=e

lst.splice_after(p,lst2)
    在 p 之后拼接 lst2

lst.splice_after(p,b,e)
    在 p 之后拼接 [b,e)

lst.splice_after(p,lst2,p2)
    在 p 之后拼接 p2；从 lst2 中移除 p2

lst.splice_after(p,lst2,b,e)
    在 p 之后拼接 [b,e)；从 lst2 中移除 [b,e)

这些 list 操作都是稳定的；也就是说，它们保持具有等价值的元素的相对顺序。

## 31.4.3 关联容器

关联容器提供基于键的查找。它们有两种变体：

- *有序关联容器* 基于排序准则进行查找，默认使用 <（小于）。它们实现为平衡二叉树，通常是红黑树。
- *无序关联容器* 基于哈希函数进行查找。它们实现为带链接溢出区的哈希表。

两者都表现为

- **map（映射）**：由 {key,value} 对组成的序列
- **set（集合）**：没有值的 map（或者可以说键也是值）

最后，无论有序还是无序，map 和 set 都有两种变体：

- 每个键具有唯一条目的“普通”set 或 map
- 每个键可以存在多个条目的“多重”set 或 map

关联容器的名称表明它在这个三维空间中的位置：{set/map、普通/无序、普通/多重}。“普通”从不拼写出来，因此关联容器为：

关联容器（§23.4.1，§23.5.1）

|  |  |  |  |
|---|---|---|---|
| **set** | **multiset** | **unordered_set** | **unordered_multiset** |
| **map** | **multimap** | **unordered_map** | **unordered_multimap** |

它们的模板实参在 §31.4 中描述。

在内部，**map** 和 **unordered_map** 非常不同。图形表示见 §31.2.1。特别地，**map** 在键上使用其比较准则（通常为 <）来搜索平衡树（一次 $\mathcal{O}$(log(n)) 操作），而 **unordered_map** 对键应用哈希函数，以在哈希表中找到一个槽位（对于好的哈希函数，是一次 $\mathcal{O}$(1) 操作）。

### 31.4.3.1 有序关联容器

以下是 **map** 的模板实参和成员类型：

```cpp
template<typename Key,
         typename T,
         typename Compare = less<Key> ,
         typename Allocator = allocator<pair<const Key, T> > >
class map {
public:
    using key_type = Key;
    using mapped_type = T;
    using value_type = pair<const Key, T>;
    using key_compare = Compare;
    using allocator_type = Allocator;
    using reference = value_type&;
    using const_reference = const value_type&;
    using iterator = /* implementation-defined */;
    using const_iterator = /* implementation-defined */;
    using size_type = /* implementation-defined */;
    using difference_type = /* implementation-defined */;
    using pointer = typename allocator_traits<Allocator>::pointer;
    using const_pointer = typename allocator_traits<Allocator>::const_pointer;
    using reverse_iterator = std::reverse_iterator<iterator>;
    using const_reverse_iterator = std::reverse_iterator<const_iterator>;

class value_compare { /* operator()(k1,k2) does a key_compare()(k1,k2) */ };
// ...
```

除了 §31.3.2 中提到的构造函数外，关联容器还有允许程序员提供比较器的构造函数：

| map<K,T,C,A> 构造函数（§iso.23.4.4.2） |  |
|---|---|
| `map m {cmp,a};` | 构造 m 以使用比较器 cmp 和分配器 a；显式 |
| `map m {cmp};` | `map m {C()};` 显式 |
| `map m {};` | 构造 m 以使用比较器 cmp 和分配器 a；使用来自 b:e 的元素初始化 |
| `map m {b,e,cmp,a};` | `map m {b,e,cmp,A()};` |
| `map m {b,e,cmp};` | `map m {b,e,C()};` |
| `map m {b,e};` | 复制和移动构造函数 |
| `map m {m2};` | 构造默认 map；使用分配器 a；显式 |
| `map m {a};` | 从 m2 复制或移动构造 m；使用分配器 a |
| `map m {m2,a};` | 构造 m 以使用比较器 cmp 和分配器 a；使用来自 initializer_list {elem} 的元素初始化 |
| `map m {{elem},cmp,a};` | `map m {{elem},cmp,A()};` |
| `map m {{elem},cmp};` | `map m {{elem},C()};` |
| `map m {{elem}};` | `map m {{elem},C()};` |

例如：

```cpp
map<string,pair<Coordinate,Coordinate>> locations
{
    {"Copenhagen",{"55.40N","12.34E"}},
    {"Rome",{"41.54N","12.30E"}},
    {"New York",{"40.40N","73.56W"}}
};
```

关联容器提供了多种插入和查找操作：

**关联容器操作（§iso.23.4.4.1）（续）**

| 操作 | 描述 |
|---|---|
| `v=c[k]` | `v` 是对键为 `k` 的元素的引用；如果未找到 `k`，则向 `c` 中插入 `(k,mapped_type())`；仅用于 `map` 和 `unordered_map` |
| `v=c.at(k)` | `v` 是对键为 `k` 的元素的引用；如果未找到 `k`，则抛出 `out_of_range`；仅用于 `map` 和 `unordered_map` |
| `p=c.find(k)` | `p` 指向键为 `k` 的第一个元素或 `c.end()` |
| `p=c.lower_bound(k)` | `p` 指向键 `>=k` 的第一个元素或 `c.end()`；仅有序容器 |
| `p=c.upper_bound(k)` | `p` 指向键 `>k` 的第一个元素或 `c.end()`；仅有序容器 |
| `pair(p1,p2)=c.equal_range(k)` | `p1=c.lower_bound(k); p2=c.upper_bound(k)` |
| `pair(p,b)=c.insert(x)` | `x` 是 `value_type` 或可复制为 `value_type` 的某种东西（例如，一个双元素 `tuple`）；<br>如果插入了 `x`，则 `b` 为 true，如果已存在具有 `x` 的键的条目，则 `b` 为 false；<br>`p` 指向具有 `x` 的键的（可能新增的）元素 |
| `p2=c.insert(p,x)` | `x` 是 `value_type` 或可复制为 `value_type` 的某种东西（例如，一个双元素 `tuple`）；<br>`p` 是开始查找具有 `x` 的键的元素的提示位置；<br>`p2` 指向具有 `x` 的键的（可能新增的）元素 |
| `c.insert(b,e)`<br>`c.insert(args)` | 对 `[b:e)` 中的每个 `p` 执行 `c.insert(p)`<br>插入 `initializer_list` `args` 的每个元素；<br>元素类型为 `pair<key_type,mapped_type>` |
| `p=c.emplace(args)` | `p` 指向一个由 `args` 构造并插入到 `c` 中的 `c` 的 `value_type` 对象 |
| `p=c.emplace_hint(h,args)` | `p` 指向一个由 `args` 构造并插入到 `c` 中的 `c` 的 `value_type` 对象；<br>`h` 是指向 `c` 的迭代器，可能用作开始搜索新条目位置的提示 |
| `r=c.key_comp()` | `r` 是键比较对象的副本；<br>仅有序容器 |
| `r=c.value_comp()` | `r` 是值比较对象的副本；<br>仅有序容器 |
| `n=c.count(k)` | `n` 是键为 `k` 的元素数量 |

特定于无序容器的操作在 §31.4.3.5 中介绍。

如果下标操作 `m[k]` 未找到键 `k`，则会插入一个默认值。例如：

```cpp
map<string,string> dictionary;

dictionary["seal"]="large body of water";    // insert or assign to element

cout << dictionary["seal"];                  // read value
```

如果 `seal` 不在字典中，则不会打印任何内容：空字符串被作为 `seal` 的值输入，并作为查找结果返回。
