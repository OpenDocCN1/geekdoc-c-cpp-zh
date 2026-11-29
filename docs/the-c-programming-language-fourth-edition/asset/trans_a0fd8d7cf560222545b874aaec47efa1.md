
## 标准库概述

## 第30章

### 第30.4.3.6节 errc 错误代码：enum class errc 枚举器（§iso.19.5）（续）

- no_message ENODATA
- no_message_available ENODATA
- no_protocol_option ENOPROTOOPT
- no_space_on_device ENOSPC
- no_stream_resources ENOSR
- no_such_device ENODEV
- no_such_device_or_address ENXIO
- no_such_file_or_directory ENOENT
- no_such_process ESRCH
- not_a_directory ENOTDIR
- not_a_socket ENOTSOCK
- not_a_stream ENOSTR
- not_connected ENOTCONN
- not_enough_memory ENOMEM
- not_supported ENOTSUP
- operation_canceled ECANCELED
- operation_in_progress EINPROGRESS
- operation_not_permitted EPERM
- operation_not_supported EOPNOTSUPP
- operation_would_block EWOULDBLOCK
- owner_dead EOWNERDEAD
- permission_denied EACCES
- protocol_error EPROTO
- protocol_not_supported EPROTONOSUPPORT
- read_only_file_system EROFS
- resource_deadlock_would_occur EDEADLK
- resource_unavailable_try_again EAGAIN
- result_out_of_range ERANGE
- state_not_recoverable ENOTRECOVERABLE
- stream_timeout ETIME
- text_file_busy ETXTBSY
- timed_out ETIMEDOUT
- too_many_files_open EMFILE
- too_many_files_open_in_system ENFILE
- too_many_links EMLINK
- too_many_symbolic_link_levels ELOOP
- value_too_large EOVERFLOW
- wrong_protocol_type EPROTOTYPE

这些代码对"system"类别有效：system_category()。对于支持类 POSIX 设施的系统，它们也对"generic"类别有效：generic_category()。

POSIX 宏是整数，而 errc 枚举器是 errc 类型。例如：void problem(errc e)

```
{
if (e==EPIPE) {
// 错误：无法将 errc 转换为 int
// ...
}
if (e==broken_pipe) {
// 错误：broken_pipe 不在作用域内
// ...
}
if (e==errc::broken_pipe) {
// 正常
// ...
}
}
```

### 30.4.3.7 future_errc 错误代码

future_category() 的标准 error_codes 由 enum class future_errc 定义：enum class future_errc 枚举器（§iso.30.6.1）

- broken_promise 1
- future_already_retrieved 2
- promise_already_satisfied 3
- no_state 4

这些代码对"future"类别有效：future_category()。

### 30.4.3.8 io_errc 错误代码

iostream_category() 的标准 error_codes 由 enum class io_errc 定义：enum class io_errc 枚举器（§iso.27.5.1）

- stream 1

此代码对"iostream"类别有效：iostream_category()。

### 30.5 建议

- [1] 使用标准库设施以保持可移植性；§30.1, §30.1.1。
- [2] 使用标准库设施以最小化维护成本；§30.1。
- [3] 将标准库设施作为构建更广泛和更专业化库的基础；§30.1.1。
- [4] 将标准库设施作为灵活、通用性强的软件范例；§30.1.1。
- [5] 标准库设施定义在 namespace std 中，并位于标准库头文件中；§30.2。
- [6] C 标准库头文件 X.h 以 C++ 标准库头文件 <cX> 的形式呈现；§30.2。
- [7] 不要在未 #include 其头文件的情况下尝试使用标准库设施；§30.2。
- [8] 要对内置数组使用范围 for 循环，需 #include <iterator>；§30.3.2。
- [9] 优先采用基于异常的差错处理，而非基于返回码的差错处理；§30.4。
- [10] 始终捕获 (exception&)（用于标准库和语言支持异常）以及 ...（用于意外异常）；§30.4.1。
- [11] 标准库异常层次结构可以用于（但不一定必须用于）用户自定义异常；§30.4.1.1。
- [12] 在遇到严重问题时调用 terminate()；§30.4.1.3。
- [13] 广泛使用 static_assert() 和 assert()；§30.4.2。
- [14] 不要假设 assert() 总是会被求值；§30.4.2。
- [15] 如果你无法使用异常，请考虑使用 <system_error>；§30.4.3。

## 第31章：STL 容器

> 它是崭新的。
> 它是独特的。
> 它是简单的。
> 它必须成功！
> - H. Nelson

- 引言
- 容器概述
  - 容器表示；元素要求
- 操作概述
  - 成员类型；构造函数、析构函数和赋值；大小和容量；迭代器；元素访问；堆栈操作；列表操作；其他操作
- 容器
  - vector；列表；关联容器
- 容器适配器
  - **stack; queue; priority_queue**
- 建议

### 31.1 引言

STL 由标准库的迭代器、容器、算法和函数对象部分组成。STL 的其余部分在第32章和第33章中介绍。

### 31.2 容器概述

容器持有一系列对象。本节总结了容器的类型并简要概述了它们的特性。容器上的操作在 §31.3 中总结。

容器可以分类如下：

- 序列容器提供对元素（半开）序列的访问。
- 关联容器提供基于键的关联查找。

此外，标准库提供了持有元素但不提供序列容器或关联容器全部设施的对象类型：

- 容器适配器提供对底层容器的专业化访问。
- 几乎容器是元素序列，提供容器的大部分（但非全部）设施。

STL 容器（序列和关联容器）都是具有复制和移动操作的资源句柄（§3.3.1）。所有容器操作都提供基本保证（§13.2），以确保它们与基于异常的差错处理正确交互。

### 序列容器

```
vector<T,A>
```

连续分配的 T 序列；默认的容器选择

```
list<T,A>
```

T 的双向链表；在需要插入和删除元素而不移动现有元素时使用

```
forward_list<T,A>
```

T 的单链表；理想用于空和非常短的序列

```
deque<T,A>
```

T 的双端队列；vector 和 list 之间的折中方案；对于大多数用途来说比其中任何一个都慢

模板参数 A 是容器用于获取和释放内存的分配器（§13.6.1, §34.4）。例如：

```
template<typename T, typename A = allocator<T>>
class vector {
// ...
};
```

A 默认为 std::allocator<T>（§34.4.1），当需要获取或释放其元素的内存时，它使用 operator new() 和 operator delete()。

这些容器定义在 <vector>、<list> 和 <deque> 中。序列容器是其 value_type（上述表示法中的 T）的连续分配（例如 vector）或链表（例如 forward_list）。deque（发音为"deck"）是链表和连续分配的混合体。

除非你有充分的理由不这样做，否则请使用 vector。注意，vector 提供了插入和擦除（删除）元素的操作，允许 vector 根据需要增长和缩小。对于小元素序列，vector 可以是要求列表操作的数据结构的极佳表示形式。

在插入和擦除 vector 的元素时，元素可能会移动。相比之下，list 或关联容器中的元素在新元素插入或其他元素擦除时不会移动。

forward_list（单链表）基本上是针对空和非常短列表优化的 list。

一个空的 forward_list 只占用一个字。对于列表有很多用途是意外的，其中大多数是空的（其余的非常短）。

### 有序关联容器（§iso.23.4.2）

C 是比较类型的类型；A 是分配器类型

```
map<K,V,C,A>
```

从 K 到 V 的有序映射；(K, V) 对的序列

```
multimap<K,V,C,A>
```

从 K 到 V 的有序映射；允许重复键

```
set<K,C,A>
```

K 的有序集合

```
multiset<K,C,A>
```

K 的有序集合；允许重复键

这些容器通常实现为平衡二叉树（通常是红黑树）。

键 K 的默认排序准则是 std::less<K>（§33.4）。

与序列容器一样，模板参数 A 是容器用于获取和释放内存的分配器（§13.6.1, §34.4）。对于 map，模板参数 A 默认为 std::allocator<std::pair<const K,T>>（§31.4.3）；对于 set，默认为 std::allocator<K>。

### 无序关联容器（§iso.23.5.2）

H 是哈希函数类型；E 是相等性测试；A 是分配器类型

```
unordered_map<K,V,H,E,A>
```

从 K 到 V 的无序映射

```
unordered_multimap<K,V,H,E,A>
```

从 K 到 V 的无序映射；允许重复键

```
unordered_set<K,H,E,A>
```
