

请注意，集合方法 `lower_bound()`、`upper_bound()` 和 `equal_range()` 仅在有序容器上有意义。因此，`hashmap` 类不需要提供它们。

以下是 `hashmap` 类的完整定义。请注意，`insert()`、`erase()` 和 `find()` 的原型需要与之前显示的版本略有更改，因为那些初始版本不具有关联容器所需的正确返回类型：

![](img/54b594caaf7430c479dc1b5dd490a4e6_663_0.png)

```cpp
template <typename Key, typename T, typename Compare = std::equal_to<Key>,
          typename Hash = DefaultHash<Key>>
class hashmap
{
  public:
    typedef Key key_type;
    typedef T mapped_type;
    typedef pair<const Key, T> value_type;
    typedef Compare key_compare;
    typedef pair<key_compare, T>& reference;
    typedef const pair<const Key, T>& const_reference;
    typedef HashIterator<Key, T, Compare, Hash> iterator;
    typedef HashIterator<Key, T, Compare, Hash> const_iterator;
    typedef size_t size_type;
    typedef ptrdiff_t difference_type;
    // Required class definition for associative containers
    class value_compare {
      public:
        friend class hashmap<Key, T, Compare, Hash>;
      public:
        bool operator()(const value_type& x, const value_type& y) const
        {
          return comp(x.first, y.first);
        }
      protected:
        Compare comp;
        value_compare(Compare c) : comp(c) {}
    };
    // The iterator class needs access to protected members of hashmap
    friend class HashIterator<Key, T, Compare, Hash>;
    // Constructors
    explicit hashmap(const Compare& comp = Compare(),
                     const Hash& hash = Hash());
    template <class InputIterator>
    hashmap(InputIterator first, InputIterator last,
            const Compare& comp = Compare(), const Hash& hash = Hash())
        throw(invalid_argument);
    // destructor, copy constructor, move constructor,
    // copy assignment operator and move assignment operator
    ~hashmap();
    hashmap(const hashmap<Key, T, Compare, Hash>& src); // C++11
    hashmap<Key, T, Compare, Hash>& operator=(const hashmap<Key, T, Compare, Hash>& rhs);
// C++11
// Iterator methods
iterator begin();
iterator end();
const_iterator begin() const;
const_iterator end() const;
const_iterator cbegin() const;   // For C++11
const_iterator cend() const;     // For C++11
// Size methods
bool empty() const;
size_type size() const;
size_type max_size() const;
// Element insert methods
pair<iterator, bool> insert(const value_type& x);
pair<iterator, bool> insert(const value_type& x);
iterator insert(iterator position, const value_type& x);
template <class InputIterator>
void insert(InputIterator first, InputIterator last);
void insert(initializer_list<value_type> il);   // C++11
// C++11 emplace methods
pair<iterator, bool> emplace(value_type& x);
template <class... Args>
pair<iterator, bool> emplace_hint(iterator hint, value_type& x);
// Element erase methods
void erase(iterator position);
size_type erase(const key_type& x);
void erase(iterator first, iterator last);
// Other modifying utilities
void swap(hashmap<Key, T, Compare, Hash>& hashin);
void clear();
// Access methods for STL conformance
key_compare key_comp() const;
value_compare value_comp() const;
// Lookup methods
iterator find(const key_type& x);
const_iterator find(const key_type& x) const;
size_type count(const key_type& x) const;
size_type count(const key_type& x) const;
protected:
List<value_type>::iterator findElement(
    const key_type& x, size_t& bucket) const;
vector<ListType>* mElems;
size_type mSize;
Compare mComp;
Hash mHash;
};
```

## hashmap 构造函数

默认构造函数的实现之前已显示。第二个构造函数是一个方法模板，因此它可以接受来自任何容器（而不仅仅是其他 `hashmap`）的迭代器范围。如果它不是方法模板，则需要显式指定 `InputIterator` 类型为 `HashIterator`，这将限制其只能来自 `hash map` 的迭代器。尽管语法看起来复杂，但实现并不复杂：它初始化所有数据成员，然后调用 `insert()` 来实际插入指定范围内的所有元素：

```cpp
template <typename Key, typename T, typename Compare, typename Hash>
template <class InputIterator>
hashmap<Key, T, Compare, Hash>::hashmap(
    InputIterator first, InputIterator last, const Compare& comp,
    const Hash& hash) throw(invalid_argument) : mSize(0), mComp(comp), mHash(hash)
{
    if (mHash.numBuckets() <= 0)
        throw invalid_argument("Number of buckets must be positive");
    mElems = new vector<ListType>(mHash.numBuckets());
    insert(first, last);
}
```

代码片段来自 HashMap/FinalHashmap/hashmap.cpp

C++11

## hashmap 初始化列表构造函数

C++11 支持初始化列表，第 9 章将对其进行讨论。以下是接受初始化列表的 `hashmap` 构造函数的实现，它与接受迭代器范围的构造函数的实现非常相似：

```cpp
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>::hashmap(initializer_list<value_type> il,
    const Compare& comp, const Hash& hash) throw(invalid_argument)
    : mSize(0), mComp(comp), mHash(hash)
{
    if (mHash.numBuckets() <= 0)
        throw invalid_argument("Number of buckets must be positive");
    mElems = new vector<ListType>(mHash.numBuckets());
    insert(il.begin(), il.end());
}
```

代码片段来自 HashMap/FinalHashmap/hashmap.cpp

有了这个初始化列表构造函数，`hashmap` 可以按以下方式构造：

```cpp
hashmap<string, int> myHash = (
    {"KeyOne", 100},
    {"KeyTwo", 200},
    {"KeyThree", 300});
```

这比使用 `insert()` 和 `make_pair()` 调用要好得多：

```cpp
myHash.insert(make_pair("KeyOne", 100));
myHash.insert(make_pair("KeyTwo", 200));
myHash.insert(make_pair("KeyThree", 300));
```

## hashmap 初始化列表赋值运算符

在 C++11 中，赋值运算符也可以接受右侧的初始化列表。以下是 `hashmap` 的初始化列表赋值运算符的实现。它删除 `hashmap` 中的所有元素，然后将工作委托给接受迭代器范围的 `insert()` 方法：

```cpp
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>& hashmap<Key, T, Compare, Hash>::operator=(
    initializer_list<value_type> il)
{
    clear();
    insert(il.begin(), il.end());
    return *this;
}
```

代码片段来自 Hashmap/FinalHashmap/hashmap.cpp

有了这个赋值运算符，您可以按以下方式编写代码：

```cpp
myHash = {
    {"KeyOne", 100},
    {"KeyTwo", 200},
    {"KeyThree", 300}
};
```

## hashmap 插入操作

在本章前面的基本 `hashmap` 部分中，给出了一个简单的 `insert()` 方法。在此版本中，提供了四个带有额外功能的 `insert()` 版本：

- 简单的 `insert()` 操作返回 `pair<iterator, bool>`，它同时指示插入位置以及该项是否为新创建。
- 接受位置的 `insert()` 版本对 `hashmap` 来说无用，但为了与其他类型的集合保持对称性而提供。该位置被忽略，它仅调用第一个版本。
- 第三种 `insert()` 形式是一个方法模板，因此可以用于处理任意容器的算法。
- 最后一种 `insert()` 形式接受 `initializer_list<value_type>`。

