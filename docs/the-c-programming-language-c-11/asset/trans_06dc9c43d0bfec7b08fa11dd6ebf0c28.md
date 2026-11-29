

## 31.4.3 关联容器

关联容器基于键提供查找。它们有两种变体：

- 有序关联容器基于排序条件进行查找，默认为 <（小于）。它们被实现为平衡二叉树，通常是红黑树。
- 无序关联容器基于哈希函数进行查找。它们被实现为带链式溢出的哈希表。

两者都有：

- 映射：{键,值} 对的序列
- 集合：没有值的映射（或者说键也是值）

最后，无论有序还是无序，映射和集合都有两种变体：

- "普通" 集合或映射，每个键只有一个条目
- "多" 集合或映射，每个键可以有多个条目

关联容器的名称表明它在三维空间中的位置：{set|map, plain|unordered, ordered|multiset|multimap}。“普通”从不拼写出来，因此关联容器为：

| set | multiset | unordered_set | unordered_multiset |
|---|---|---|---|
| map | multimap | unordered_map | unordered_multimap |

它们的模板参数在 §31.4 中描述。

在内部，map 和 unordered_map 非常不同。有关图形表示，请参见 §31.2.1。特别是，map 使用其比较准则（通常是 <）在键上搜索平衡树（O(log(n)) 操作），而 unordered_map 对键应用哈希函数以在哈希表中找到一个槽位（对于良好的哈希函数是 O(1) 操作）。

### 31.4.3.1 有序关联容器

以下是 map 的模板参数和成员类型：

```
template<typename Key,
    typename T,
    typename Compare = allocator<pair<const Key, T>>>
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

    class value_compare { // operator()(k1,k2) does a key_compare()(k1,k2)
    };
};
```

除了 §31.3.2 中提到的构造函数外，关联容器还有允许程序员提供比较器的构造函数：

| | map<K,T,C,A> 构造函数 (§iso.23.4.4.2) |
|---|---|
| map m (cmp,a); | 构造 m 以使用比较器 cmp 和分配器 a；explicit |
| map m (cmp); | map m (cmp, A{}); explicit |
| map m (); | map m (C{}); explicit |
| map m (b,e,cmp,a); | 构造 m 以使用比较器 cmp 和分配器 a；用 [b,e) 中的元素初始化 |
| map m (b,e,cmp); | map m (b,e,cmp, A{}); |
| map m (b,e); | map m (b,e,C{}); |
| map m (m2); | 拷贝和移动构造函数 |
| map m (a); | 构造默认 map；使用分配器 a；explicit |
| map m {m2,a}; | 从 m2 拷贝或移动构造 m；使用分配器 a |
| map m {elem,cmp,a}; | 构造 m 以使用比较器 cmp 和分配器 a；用初始化器列表 {elem} 中的元素初始化 |
| map m {elem,cmp}; | map m {elem,cmp,A{}}; |
| map m {elem}; | map m {elem,C{}}; |

例如：

```
map<string,pair<Coordinate,Coordinate>> locations
{
    {"Copenhagen",{"55:40N","12:34E"}},
    {"Rome",{"41:54N","12:30E"}},
    {"New York",{"40:40N","73:56W"}},
};
```

关联容器提供多种插入和查找操作：

| | 关联容器操作 (§iso.23.4.4.1) |
|---|---|
| v=c[k] | v 是键 k 的元素的引用；如果未找到 k，则 (k,mapped_type{}) 被插入 c 中；仅适用于 map 和 unordered_map |
| v=c.at(k) | v 是键 k 的元素的引用；如果未找到 k，则抛出 out_of_range；仅适用于 map 和 unordered_map |

| 操作 | 描述 |
|---|---|
| p=c.find(k) | p 指向第一个键为 k 的元素或 c.end() |
| p=c.lower_bound(k) | p 指向第一个键 >=k 的元素或 c.end(); 仅限有序容器 |
| p=c.upper_bound(k) | p 指向第一个键 >k 的元素或 c.end(); 仅限有序容器 |
| pair(p1,p2)=c.equal_range(k) | p1=c.lower_bound(k); p2=c.upper_bound(k) |
| pair(p,b)=c.insert(x) | x 是 value_type 或可以复制到 value_type 的内容（例如，一个两元素的元组）；如果插入了 x，则 b 为 true，如果已存在具有 x 键的条目，则为 false |
| p2=c.insert(p,x) | p 指向具有 x 键的（可能是新的）元素；x 是 value_type 或可以复制到 value_type 的内容（例如，一个两元素的元组）；p 是开始查找具有 x 键的元素的位置的提示 |
| c.insert(b,e) | 对 {b,e} 中的每个 p 调用 c.insert(p) |
| c.insert({args}) | 插入初始化器列表 args 中的每个元素。元素的类型为 pair<key_type,mapped_type> |
| p=c.emplace(args) | p 指向从 args 构造并插入到 c 中的 c 的 value_type 的对象 |
| p=c.emplace_hint(h,args) | p 指向从 args 构造并插入到 c 中的 c 的 value_type 的对象；h 是 c 中的迭代器，可能用作开始查找新条目位置的提示 |
| r=c.key_comp() | r 是键比较对象的副本；仅限有序容器 |
| r=c.value_comp() | r 是值比较对象的副本；仅限有序容器 |
| n=c.count(k) | n 是键为 k 的元素的数量 |

无序容器特有的操作在 §31.4.3.5 中介绍。

如果下标操作 m[k] 未找到键 k，则插入默认值。例如：

```
map<string,string> dictionary;

dictionary["sea"]="large body of water"; // insert or assign to element

cout << dictionary["sea"]; // read value
```

如果字典中没有 seal，则不打印任何内容：空字符串被作为 seal 的值输入并作为查找结果返回。

如果这不是所需的行为，我们可以直接使用 find() 和 insert()：

```cpp
auto q = dictionary.find("seal"); // lookup; don't insert
if (q==dictionary.end()) {
    cout << "entry not found";
    dictionary.insert(make_pair("seal","eats fish"));
}
else
    cout << q->second;
```

事实上，[] 只不过是 insert() 的便捷表示法。m[k] 的结果等同于 ((m.insert(make_pair(k,V()))).first).second 的结果，其中 V 是映射类型。

insert(make_pair()) 表示法相当冗长。相反，我们可以使用 emplace()：

```cpp
dictionary.emplace("sea cow","extinct");
```

取决于优化器的质量，这也可能更高效。

如果尝试将值插入 map 且已存在具有该键的元素，则 map 保持不变。如果要为单个键拥有多个值，请使用 multimap。

equal_range() 返回的 pair 的第一个迭代器是 lower_bound()，第二个是 upper_bound()。你可以这样打印 multimap<string,int> 中所有键为 "apple" 的元素的值：

```cpp
multimap<string,int> mm {{"apple",2}, {"pear",2}, {"apple",7}, {"orange",2}, {"apple",9}};
const string k {"apple"};
auto pp = mm.equal_range(k);
if (pp.first==pp.second)
    cout << "no element with value " << k << "\n";
else {
    cout << "elements with value " << k << ":\n";
    for (auto p=pp.first; p!=pp.second; ++p)
        cout << p->second << ' ';
}
```

这将打印 2 7 9。

我也可以等价地写成：

```cpp
auto pp = make_pair(mm.lower_bound(),mm.upper_bound());
...
```

然而，这将意味着对 map 的额外遍历。equal_range()、lower_bound() 和 upper_bound() 也为排序序列提供（§32.6）。

我倾向于将集合视为没有单独 value_type 的 map。对于集合，value_type 也是 key_type。考虑：

```cpp
struct Record {
    string label;
    int value;
};
```

