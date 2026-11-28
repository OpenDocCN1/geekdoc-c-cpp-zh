

## 8.9 容器策略接口

### 8.9.1 非修改策略函数

```
size_type container::capacity() const
```

- 返回容器在不重新分配内存的情况下可以容纳的元素数量。
- 由 vector、string 提供。

```
value_compare container::value_comp() const
```

- 返回用作关联容器整体值比较准则的对象。
- 对于 set 和 multiset，它等价于 key_comp()。
- 对于 map 和 multimap，它是仅比较键值对中键部分的比较准则的辅助类。
- 由 set、multiset、map、multimap 提供。

```
key_compare container::key_comp() const
```

- 返回关联容器的比较准则。
- 由 set、multiset、map、multimap 提供。

```
key_equal container::key_eq() const
```

- 返回无序容器的等价准则。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
hasher container::hash_function() const
```

- 返回无序容器的哈希函数。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
float container::load_factor() const
```

- 返回无序容器当前每个桶的平均元素数量。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
float container::max_load_factor() const
```

- 返回无序容器的最大负载因子。容器会自动重新哈希（根据需要增加桶的数量），以保持其负载因子低于或等于此数字。
- 注意，默认值为 1.0，通常应予以修改（参见第 7.9.2 节，第 362 页）。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

### 8.9.2 修改策略函数

```
void container::reserve(size_type num)
```

- 为至少 num 个元素预留内部内存。

- 对于 vector，此调用只能增加容量。因此，如果 num 小于或等于实际容量，则无效。要缩小 vector 的容量，请参见第 428 页的 shrink_to_fit() 和第 7.3.1 节（第 271 页）中的示例。

- 对于无序容器
  - 此调用等价于 rehash(ceil(num/max_load_factor())（ceil() 返回向上取整值）。
  - 此操作会使迭代器失效，改变元素之间的顺序，并改变元素所在的桶。该操作不会使指向元素的指针或引用失效。

- 对于 string，num 是可选的（默认值：0），如果 num 小于实际容量，则该调用是非绑定的缩小请求。

- 此操作可能会使迭代器以及（对于 vector 和 string）指向元素的引用和指针失效。但是，保证在调用 reserve() 后直到插入会导致大小大于 num 之前的插入操作期间不会发生重新分配。因此，reserve() 可以提高速度并有助于保持引用、指针和迭代器有效（详情请参见第 7.3.1 节，第 271 页）。

- 如果 num > max_size()，则抛出 length_error（参见第 4.3.1 节，第 43 页）；如果内存分配失败，则抛出适当的异常。

- 自 C++11 起可用于无序容器。

- 由 vector、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

```
void container::shrink_to_fit()
```

- 将内部内存缩小以适应确切的元素数量。
- 此调用是非绑定请求，这意味着实现可以忽略此调用以允许特定于实现的优化空间。因此，不能保证之后 capacity() == size() 为 true。
- 此操作可能会使指向元素的引用、指针和迭代器失效。
- 自 C++11 起可用。要在 C++11 之前缩小 vector 的容量，请参见第 7.3.1 节（第 271 页）中的示例。
- 由 vector、deque、string 提供。

```
void container::rehash(size_type bnum)
```

- 将无序容器的桶数更改为至少 bnum。
- 此操作会使迭代器失效，改变元素之间的顺序，并改变元素所在的桶。该操作不会使指向元素的指针或引用失效。
- 如果容器的哈希或比较函数以外抛出异常，则该操作无效。
- 对于 unordered multiset 和 unordered multimap，重新哈希保留等价元素的相对顺序。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
void container::max_load_factor(float loadFactor)
```

- 将无序容器的最大负载因子设置为 loadFactor。
- loadFactor 被视为提示，因此实现可以根据其内部布局理念自由调整此值。
- 此操作可能会导致重新哈希，从而使迭代器失效，改变元素之间的顺序，并改变元素所在的桶。该操作不会使指向元素的指针或引用失效。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

### 8.9.3 无序容器的桶接口

```
size_type container::bucket_count() const
```

- 返回无序容器当前的桶数。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
size_type container::max_bucket_count() const
```

- 返回无序容器可能的最大桶数。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
size_type container::bucket(const key_type key) const
```

- 返回如果存在这样的索引，键等价于 key 的元素将被找到的桶的索引。
- 返回值在范围 [0,bucket_count()) 内。
- 如果 bucket_count() 为零，则返回值未定义。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
size_type container::bucket_size(size_type bucketIdx) const
```

- 返回索引为 bucketIdx 的桶中的元素数量。
- 如果 bucketIdx 不是范围 [0,bucket_count()) 内的有效索引，则效果未定义。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
local_iterator container::begin(size_type bucketIdx)
const_local_iterator container::begin(size_type bucketIdx) const
const_local_iterator container::cbegin(size_type bucketIdx) const
```

- 这三者都返回索引为 `bucketIdx` 的桶中所有元素的开头（第一个元素的位置）的迭代器。
- 如果桶为空，则这些调用分别等价于 `container::end(bucketIdx)` 或 `container::cend(bucketIdx)`。
- 如果 `bucketIdx` 不是范围 `[0, bucket_count())` 内的有效索引，则效果未定义。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
local_iterator container::end(size_type bucketIdx)
const_local_iterator container::end(size_type bucketIdx) const
const_local_iterator container::cend(size_type bucketIdx) const
```

- 这三者都返回索引为 `bucketIdx` 的桶中所有元素的末尾（最后一个元素之后的位置）的迭代器。
- 如果桶为空，则这些调用分别等价于 `container::begin(bucketIdx)` 或 `container::cbegin(bucketIdx)`。
- 如果 `bucketIdx` 不是范围 `[0, bucket_count())` 内的有效索引，则效果未定义。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

## 8.10 分配器支持

所有 STL 容器都可以与由分配器对象定义的特殊内存模型一起使用（详情请参见第 19 章）。本节描述了用于分配器支持的成员。

### 8.10.1 基本分配器成员

```
container::allocator_type
```

- 分配器的类型。
- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

```
allocator_type container::get_allocator() const
```

- 返回容器的内存模型。
- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

### 8.10.2 带可选分配器参数的构造函数

```
explicit container::container(const Alloc& alloc)
```

- 创建一个使用内存模型 `alloc` 的新空容器。

