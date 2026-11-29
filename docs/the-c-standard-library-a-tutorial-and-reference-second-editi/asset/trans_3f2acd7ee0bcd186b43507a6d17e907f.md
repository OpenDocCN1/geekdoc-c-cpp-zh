

- 这三个函数都返回索引为 bucketIdx 的桶中所有元素的起始迭代器（即第一个元素的位置）。
- 如果桶为空，则这些调用分别等价于 container::begin(bucketIdx) 或 container::cbegin(bucketIdx)。
- 如果 bucketIdx 不在范围 [0,bucket_count()) 中是有效索引，则效果未定义。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
local_iterator container::begin(size_type bucketIdx)
const_local_iterator container::begin(size_type bucketIdx) const
const_local_iterator container::begin(size_type bucketIdx) const
```

- 这三个函数都返回索引为 bucketIdx 的桶中所有元素的结束迭代器（即最后一个元素之后的位置）。
- 如果桶为空，则这些调用分别等价于 container::end(bucketIdx) 或 container::cend(bucketIdx)。
- 如果 bucketIdx 不在范围 [0,bucket_count()) 中是有效索引，则效果未定义。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

```
local_iterator container::end(size_type bucketIdx)
const_local_iterator container::end(size_type bucketIdx) const
const_local_iterator container::cend(size_type bucketIdx) const
```

## 8.10 分配器支持

所有 STL 容器都可以使用由分配器对象定义的特殊内存模型（详情见第 19 章）。本节描述用于分配器支持的成员。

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
explicit container::container (const Allocator& alloc)
```

- 创建一个新的空容器，使用内存模型 alloc。
- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

### container::container (const CompFunc& cmpPred, const Allocator& alloc)

- 创建一个新的空容器，使用 cmpPred 作为排序标准，alloc 作为内存模型。
- 排序标准必须定义严格弱序（见第 7.7 节，第 314 页）。
- 由 set、multiset、map、multimap 提供。

### container::container (size_type bnum, const Hasher& hasher, const KeyEqual& eqPred, const Allocator& alloc)

- 创建一个新的空容器，至少包含 bnum 个桶，使用 hasher 作为哈希函数，eqPred 用于识别相等值的标准，alloc 作为内存模型。
- 由 unordered_set、unordered multiset、unordered map、unordered multimap 提供。

### container::container (initializer_list, const Allocator& alloc)

- 创建一个新容器，使用内存模型 alloc，并由 initializer_list 的元素初始化。
- 自 C++11 起可用。
- 由 vector、deque、list、forward list、string 提供。

### container::container (initializer_list, const CompFunc& cmpPred, const Allocator& alloc)

- 创建一个具有排序标准 cmpPred、使用内存模型 alloc 并由 initializer_list 的元素初始化的容器。
- 排序标准必须定义严格弱序（见第 7.7 节，第 314 页）。
- 自 C++11 起可用。
- 由 set、multiset、map、multimap 提供。

### container::container (initializer_list, size_type bnum, const Hasher& hasher, const KeyEqual& eqPred, const Allocator& alloc)

- 创建一个至少包含 bnum 个桶的容器，使用 hasher 作为哈希函数，eqPred 用于识别相等值的标准，alloc 作为内存模型，并由 initializer_list 的元素初始化。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

### container::container (const container& c, const Allocator& alloc)
### container::container (container& c, const Allocator& alloc)

- 创建一个新容器，使用内存模型 alloc，并用现有容器 c 的复制/移动元素进行初始化。
- 对 c 中的每个元素调用复制/移动构造函数。
- 对于第二种形式，此调用后，c 仍然有效但具有未指定的值。
- 自 C++11 起可用。
- 由 vector、deque、list、forward list、set、multiset、map、multimap、unordered set、unordered multiset、unordered map、unordered multimap、string 提供。

### container::container (size_type num, const T& value, const Allocator& alloc)

- 创建一个包含 num 个元素并使用内存模型 alloc 的容器。
- 元素是作为 value 的副本创建的。
- T 是容器元素的类型。注意，对于字符串，value 是按值传递的。
- 由 vector、deque、list、forward list、string 提供。

### container::container (InputIterator beg, InputIterator end, const Allocator& alloc)

- 创建一个由范围 [beg,end) 中的所有元素初始化并使用内存模型 alloc 的容器。
- 此函数是一个成员模板（见第 3.2 节，第 34 页）。因此，源范围的元素可以是任何可转换为容器元素类型的类型。
- 由 vector、deque、list、forward list、string 提供。

### container::container (InputIterator beg, InputIterator end, const CompFunc& cmpPred, const Allocator& alloc)

- 创建一个具有排序标准 cmpPred、由范围 [beg,end) 中的所有元素初始化并使用内存模型 alloc 的容器。
- 此函数是一个成员模板（见第 3.2 节，第 34 页）。因此，源范围的元素可以是任何可转换为容器元素类型的类型。
- 排序标准必须定义严格弱序（见第 7.7 节，第 314 页）。
- 由 set、multiset、map、multimap 提供。

### container::container (InputIterator beg, InputIterator end, size_type bnum, const Hasher& hasher, const KeyEqual& eqPred, const Allocator& alloc)

- 创建一个至少包含 bnum 个桶的容器，使用 hasher 作为哈希函数，eqPred 用于识别相等值的标准，alloc 作为内存模型，并由范围 [beg,end) 中的所有元素初始化。
- 由 unordered set、unordered multiset、unordered map、unordered multimap 提供。

## 第 9 章

### STL 迭代器

本章详细介绍迭代器。内容包括迭代器类别、迭代器特定操作、迭代器适配器和用户定义的迭代器。

### 9.1 迭代器的头文件

所有容器都定义自己的迭代器类型，因此使用容器迭代器不需要特殊的头文件。但是，<iterator> 头文件引入了若干特殊迭代器（例如反向迭代器）的定义以及一些辅助迭代器函数。某些实现会为任何容器包含此头文件以定义其反向迭代器类型。然而，这不可移植。因此，当您需要超出普通容器迭代器及其类型的内容时，应包含此头文件。

### 9.2 迭代器类别

迭代器是可以通过从普通指针改编的通用接口遍历序列元素的对象（见第 6.3 节，第 188 页）。迭代器遵循纯抽象的概念：表现得像迭代器的任何东西都是迭代器。然而，迭代器具有不同的能力。这些能力很重要，因为某些算法需要特殊的迭代器能力。例如，排序算法需要能够执行随机访问的迭代器，否则运行时间会很差。出于这个原因，迭代器具有不同的能力（图 9.1）。这些类别的能力列于表 9.1 并在以下小节中讨论。既可读又可写的迭代器称为可变迭代器（例如，可变前向迭代器）。

### 9.2.1 输出迭代器

输出迭代器只能带写访问向前移动。因此，您只能逐个元素分配新值。您不能使用输出迭代器对同一范围进行两次遍历。事实上，它

