

{
    if (mHash.numBuckets() <= 0) {
        throw invalid_argument("Number of buckets must be positive");
    }
    mElems = new vector<ListType>(mHash.numBuckets());
}
```

Code snippet from Hashmap/BasicHashmap/hashmap.cpp

该实现至少需要一个桶，因此构造函数强制执行该限制。

## 析构函数、拷贝构造函数、移动构造函数、拷贝赋值运算符和移动赋值运算符

以下是析构函数、拷贝构造函数、移动构造函数、拷贝赋值运算符和移动赋值运算符的实现。其实现非常直接。有关移动赋值运算符工作原理的更多详细信息，请参阅第 9 章。

![](img/54b594caaf7430c479dc1b5dd490a4e6_642_0.png)

```
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>::~hashmap()
{
    delete mElems;
    mSize = 0;
}

// Copy constructor
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>::hashmap(const hashmap<Key, T, Compare, Hash>& src) :
    mSize(src.mSize), mComp(src.mComp), mHash(src.mHash)
{
    // Don't need to bother checking if numBuckets is positive, because
    // we know src checked. Use the vector copy constructor.
    mElems = new vector<ListType>(*src.mElems);
}

// C++11 move constructor
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>::hashmap(hashmap<Key, T, Compare, Hash>&& src)
{
    // move ownership
    mElems = src.mElems;
    src.mElems = nullptr;
    mSize = src.mSize;
    src.mSize = 0;
    mComp = src.mComp;
    mHash = src.mHash;
}

// Assignment operator
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>& hashmap<Key, T, Compare, Hash>::operator=(
    const hashmap<Key, T, Compare, Hash>& rhs)
{
    // Check for self-assignment.
    if (this != &rhs) {
        delete mElems;
        mSize = rhs.mSize;
        mComp = rhs.mComp;
        mHash = rhs.mHash;
        // Don't need to bother checking if numBuckets is positive, because
        // we know rhs checked. Use the vector copy constructor.
        mElems = new vector<ListType>(*rhs.mElems);
    }
    return *this;
}

// C++11 move assignment operator
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>& hashmap<Key, T, Compare, Hash>::operator=(
 hashmap<Key, T, Compare, Hash>&& rhs)
{
    // check for self-assignment
    if (this != &rhs) {
        delete mElems;

        // move ownership
        mElems = rhs.mElems;
        rhs.mElems = nullptr;
        mSize = rhs.mSize;
        rhs.mSize = 0;
        mComp = rhs.mComp;
        mHash = rhs.mHash;
    }
    return *this;
}
```

Code snippet from Hashmap/BasicHashmap/hashmap.cpp

请注意，拷贝构造函数和赋值运算符都使用源哈希映射中的向量作为源，通过其拷贝构造函数构造新向量。

## 元素查找

三个主要操作（查找、插入和删除）中的每一个都需要代码来查找具有给定键的元素。因此，提供一个受保护的辅助方法来执行该任务会很有帮助。findElement() 首先使用哈希对象将键哈希到特定的桶中。然后，它在该桶中查找与给定键匹配的元素。存储的元素是键/值对，因此实际比较必须在元素的第一个字段上进行。构造函数中指定的比较函数对象用于执行比较。列表需要线性搜索来查找匹配的元素，但你可以使用 find() 算法而不是显式的 for 循环。

```
template <typename Key, typename T, typename Compare, typename Hash>
typename list<pair<const Key, T>>::iterator
hashmap<Key, T, Compare, Hash>::findElement(const key_type& x,
 size_t bucket) const
{
    // Hash the key to get the bucket.
    bucket = mHash.hash(x);

    // Look for the key in the bucket.
    for (auto it = (*mElems)[bucket].begin();
        it != (*mElems)[bucket].end(); ++it) {
        if (mComp(it->first, x)) {
            return it;
        }
    }
    return (*mElems)[bucket].end();
}
```

Code snippet from Hashmap/BasicHashmap/Hashmap.cpp

请注意，findElement() 返回一个迭代器，该迭代器指向键哈希到的桶所代表的列表中的元素。如果找到该元素，则迭代器指向该元素；否则，它是该列表的尾迭代器。桶通过 bucket 参数按引用返回。

此方法中的语法有些令人困惑，特别是 typename 关键字的使用。每当使用依赖于模板参数的类型时，都必须使用 typename 关键字。具体来说，类型 list<pair<const Key, T>>::iterator 同时依赖于 Key 和 T 模板参数。

关于语法的另一点说明：mElems 是一个指针，因此在对其应用 operator[] 以获取特定元素之前，必须对其进行解引用。因此有点难看：(*mElems)[bucket]。

你可以将 find() 方法实现为 findElement() 的简单包装器：

```
template <typename Key, typename T, typename Compare, typename Hash>
hashmap<Key, T, Compare, Hash>::value_type*
hashmap<Key, T, Compare, Hash>::find(const key_type& x)
{
    size_t bucket;
    // Use the findElement() helper.
    auto it = findElement(x, bucket);
    if (it == (*mElems)[bucket].end()) {
        // We didn't find the element--return nullptr.
        return nullptr;
    }
    // We found the element. Return a pointer to it.
    return &(*it);
}
```

Code snippet from Hashmap/BasicHashmap/Hashmap.cpp

operator[] 方法使用 find() 方法，如果找不到元素，则插入它：

```
template <typename Key, typename T, typename Compare, typename Hash>
T& hashmap<Key, T, Compare, Hash>::operator[] (const key_type& x)
{
    // Try to find the element. If it doesn't exist, add a new element.
    value_type* found = find(x);
    if (found == nullptr) {
        insert(make_pair(x, T()));
        found = find(x);
    }
    return found->second;
}
```

Code snippet from Hashmap\BasicHashmap\hashmap.cpp

此方法有些低效，因为在最坏情况下它会调用 `find()` 两次和 `insert()` 一次。但是，这些操作中的每一个都以哈希映射中的元素数量为常数时间运行，因此开销不太显著。

## 元素插入

insert() 首先必须检查带有该键的元素是否已在哈希映射中。如果没有，它可以将元素添加到相应桶中的列表。请注意，`findElement()` 按引用返回键哈希到的桶，即使未找到带有该键的元素：

![](img/54b594caaf7430c479dc1b5dd490a4e6_645_0.png)

```
template <typename Key, typename T, typename Compare, typename Hash>
void hashmap<Key, T, Compare, Hash>::insert(const value_type& x)
{
    size_t bucket;
    // Try to find the element.
    auto it = findElement(x.first, bucket);
    if (it == (*mElems)[bucket].end()) {
        // The element already exists.
        return;
    }
    else {
        // We didn't find the element, so insert a new one.
        mSize++;
        (*mElems)[bucket].insert((*mElems)[bucket].end(), x);
    }
}
```

Code snippet from Hashmap\BasicHashmap\hashmap.cpp

## 元素删除

erase() 遵循与 insert() 相同的模式：它首先通过调用 findElement() 尝试查找元素。如果元素存在，则从相应桶中的列表中删除它。否则，它不执行任何操作。

![](img/54b594caaf7430c479dc1b5dd490a4e6_645_1.png)

```
template <typename Key, typename T, typename Compare, typename Hash>
void hashmap<Key, T, Compare, Hash>::erase(const key_type& x)
{
    size_t bucket;
    // First, try to find the element.
    auto it = findElement(x, bucket);
    if (it == (*mElems)[bucket].end()) {
        // The element exists--erase it.
        (*mElems)[bucket].erase(it);
        mSize--;
    }
}
```

Code snippet from Hashmap\BasicHashmap\Hashmap.cpp

## 使用基本哈希映射

以下是一个小型测试程序，演示基本哈希映射类模板：

![](img/54b594caaf7430c479dc1b5dd490a4e6_646_0.png)

```
hashmap<int, int> myHash;
myHash.insert(make_pair(4, 40));
myHash.insert(make_pair(6, 60));
// x will have type hashmap<int, int>::value_type*
auto x = myHash.find(4);
if (x != myHash.end())
{
    cout << "4 maps to " << x->second << endl;
}
else {
    cout << "cannot find 4 in map" << endl;
}
myHash.erase(4);
auto x2 = myHash.find(4);
if (x2 != nullptr)
{
    cout << "4 maps to " << x2->second << endl;
}
else {
    cout << "cannot find 4 in map" << endl;
}
myHash[4] = 35;
myHash[4] = 60;
auto x3 = myHash.find(4);
if (x3 != nullptr)
{
    cout << "4 maps to " << x3->second << endl;
}
else
    cout << "cannot find 4 in map" << endl;
}
```

Code snippet from Hashmap\BasicHashmap\TestHashmap.cpp

输出如下：

```
4 maps to 40
cannot find 4 in map
4 maps to 60
```

> 使用 Microsoft Visual C++ 编译器（至少通过 Visual Studio 2010），您可能会看到警告“warning C4290: C++ exception specification ignored except to indicate a function is not __declspec(nothrow)”，因为它不支持异常抛出列表。对于此示例，您可以忽略这些警告。

