

class ostream_iterator;

template<class charT, class traits = char_traits<charT>>
class istreambuf_iterator;
template <class charT, class traits>
bool operator==(const istreambuf_iterator<charT,traits>& a,
                 const istreambuf_iterator<charT,traits>& b);

template <class charT, class traits = char_traits<charT>>
class ostream_iterator;
```

```
// 27.7, range access
template <class C> constexpr auto begin(C& c) -> decltype(c.begin());
template <class C> constexpr auto begin(const C& c) -> decltype(c.begin());
template <class C> constexpr auto end(C& c) -> decltype(c.end());
template <class C> constexpr auto end(const C& c) -> decltype(c.end());
template <class T, size_t N> constexpr T* begin(T (&array)[N]) noexcept;
template <class T, size_t N> constexpr T* end(T (&array)[N]) noexcept;
template <class C> constexpr auto cbegin(const C& c) noexcept(noexcept(std::begin(c)))
    -> decltype(std::begin(c));
template <class C> constexpr auto cend(const C& c) noexcept(noexcept(std::end(c)))
    -> decltype(std::end(c));
template <class C> constexpr auto rbegin(C& c) -> decltype(c.rbegin());
template <class C> constexpr auto rbegin(const C& c) -> decltype(c.rbegin());
template <class C> constexpr auto rend(C& c) -> decltype(c.rend());
template <class C> constexpr auto rend(const C& c) -> decltype(c.rend());
template <class T, size_t N> constexpr reverse_iterator<T*> rbegin(T (&array)[N]);
template <class T, size_t N> constexpr reverse_iterator<T*> rend(T (&array)[N]);
template <class E> constexpr reverse_iterator<const E*> rbegin(initializer_list<E> il);
template <class E> constexpr reverse_iterator<const E*> rend(initializer_list<E> il);
template <class C> constexpr auto crbegin(const C& c) -> decltype(std::rbegin(c));
template <class C> constexpr auto crend(const C& c) -> decltype(std::rend(c));
```

```
// 27.8, container access
template <class C> constexpr auto size(const C& c) -> decltype(c.size());
template <class T, size_t N> constexpr size_t size(const T (&array)[N]) noexcept;
template <class C> constexpr auto empty(const C& c) -> decltype(c.empty());
template <class T, size_t N> constexpr bool empty(const T (&array)[N]) noexcept;
template <class E> constexpr auto data(initializer_list<E> il) noexcept;
template <class C> constexpr auto data(C& c) -> decltype(c.data());
template <class C> constexpr auto data(const C& c) -> decltype(c.data());
template <class T, size_t N> constexpr T* data(T (&array)[N]) noexcept;
template <class E> constexpr E* data(initializer_list<E> il) noexcept;
}
```

## 27.4 迭代器原语 [iterator.primitives]

1 为简化定义迭代器的任务，库提供了多个类和函数：

### 27.4.1 迭代器特征 [iterator.traits]

1 要仅根据迭代器实现算法，通常需要确定与特定迭代器类型对应的值类型和差值类型。因此，要求如果 Iterator 是迭代器的类型，则类型

```
iterator_traits<Iterator>::difference_type
iterator_traits<Iterator>::value_type
iterator_traits<Iterator>::iterator_category
```

分别定义为迭代器的差值类型、值类型和迭代器类别。此外，类型

```
iterator_traits<Iterator>::reference
iterator_traits<Iterator>::pointer
```

应定义为迭代器的引用类型和指针类型，即对于迭代器对象 a，分别与 *a 和 a-> 的类型相同。对于输出迭代器，类型

```
iterator_traits<Iterator>::difference_type
iterator_traits<Iterator>::value_type
iterator_traits<Iterator>::reference
iterator_traits<Iterator>::pointer
```

可以定义为 void。

- 2. 如果 Iterator 具有有效（17.8.2）的成员类型 difference_type、value_type、pointer、reference 和 iterator_category，则 iterator_traits<Iterator> 应具有以下公共可访问成员：
```
using difference_type = typename Iterator::difference_type;
using value_type = typename Iterator::value_type;
using pointer = typename Iterator::pointer;
using reference = typename Iterator::reference;
using iterator_category = typename Iterator::iterator_category;
```
否则，iterator_traits<Iterator> 不应具有上述任何名称的成员。

- 3. 它针对指针特化为
```
namespace std {
template<class T> struct iterator_traits<T*> {
using difference_type = ptrdiff_t;
using value_type = T;
using pointer = T*;
using reference = T&;
using iterator_category = random_access_iterator_tag;
};
}
```
以及针对指向 const 的指针特化为
```
namespace std {
template<class T> struct iterator_traits<const T*> {
using difference_type = ptrdiff_t;
using value_type = T;
using pointer = const T*;
using reference = const T&;
using iterator_category = random_access_iterator_tag;
};
}
```

- 4. [示例：要实现通用 reverse 函数，C++ 程序可以执行以下操作：
```
template <class BidirectionalIterator>
void reverse(BidirectionalIterator first, BidirectionalIterator last) {
typename iterator_traits<BidirectionalIterator>::difference_type n =
distance(first, last);
while(n > 0) {
    typename iterator_traits<BidirectionalIterator>::value_type
    tmp = *first;
    *first++ = *--last;
    *last = tmp;
    n -= 2;
}
-- end example]
```

### 27.4.2 标准迭代器标签 [std.iterator.tags]

1 对于函数模板特化，通常希望找出其迭代器参数的最具体类别，以便函数可以在编译时选择最高效的算法。为便于此操作，库引入了用作算法选择编译时标签的类别标签类。它们是：input_iterator_tag、output_iterator_tag、forward_iterator_tag、bidirectional_iterator_tag 和 random_access_iterator_tag。对于每个类型为 Iterator 的迭代器，iterator_traits<Iterator>::iterator_category 应定义为描述迭代器行为的最具体类别标签。

```
namespace std {
struct input_iterator_tag {};
struct output_iterator_tag {};
struct forward_iterator_tag : public input_iterator_tag {};
struct bidirectional_iterator_tag: public forward_iterator_tag {};
struct random_access_iterator_tag: public bidirectional_iterator_tag {};
}
```

- 2. [示例：对于程序定义的迭代器 BinaryTreeIterator，可以通过特化 iterator_traits 模板将其归入双向迭代器类别：
```
template<class T> struct iterator_traits<BinaryTreeIterator<T>> {
    using iterator_category = bidirectional_iterator_tag;
    using difference_type   = ptrdiff_t;
    using value_type        = T;
    using pointer           = T*;
    using reference         = T&;
};
-- end example]
```

- 3. [示例：如果 evolve() 对双向迭代器定义良好，但可以针对随机访问迭代器更高效地实现，则实现如下：
```
template <class BidirectionalIterator>
inline void
evolve(BidirectionalIterator first, BidirectionalIterator last) {
    evolve(first, last,
    typename iterator_traits<BidirectionalIterator>::iterator_category());
}

template <class BidirectionalIterator>
void evolve(BidirectionalIterator first, BidirectionalIterator last,
            bidirectional_iterator_tag) {
    // more generic; but less efficient algorithm
}

template <class RandomAccessIterator>
void evolve(RandomAccessIterator first, RandomAccessIterator last,
random_access_iterator_tag) {
// more efficient, but less generic algorithm
}
-- end example]
```

### 27.4.3 迭代器操作

- 1. 由于只有随机访问迭代器提供 + 和 - 运算符，库提供了两个函数模板 advance 和 distance。这些函数模板对随机访问迭代器使用 + 和 -（因此对它们是常数时间）；对于输入、前向和双向迭代器，它们使用 ++ 来提供线性时间实现。

```
template <class InputIterator, class Distance>
constexpr void advance(InputIterator& i, Distance n);
```

- 2. 要求：n 仅对双向和随机访问迭代器可以为负。

- 3. 效果：将迭代器引用 i 增加（或对于负 n 减少）n。

```
template <class InputIterator>
constexpr ptrdiff_t iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

- 4. 效果：如果 InputIterator 满足随机访问迭代器的要求，则返回 (last - first)；否则，返回从 first 到 last 所需的增量次数。

- 5. 要求：如果 InputIterator 满足随机访问迭代器的要求，则 last 应可从 first 到达或 first 应可从 last 到达；否则，last 应可从 first 到达。

```
template <class InputIterator>
constexpr InputIterator next(InputIterator x,
typename iterator_traits<InputIterator>::difference_type n = 1);
```

- 6. 效果：等效于：advance(x, n); return x;

```
template <class BidirectionalIterator>
constexpr BidirectionalIterator prev(BidirectionalIterator x,
typename iterator_traits<BidirectionalIterator>::difference_type n = 1);
```

- 7. 效果：等效于：advance(x, -n); return x;

## 27.5 迭代器适配器

### 27.5.1 反向迭代器

- 1. 类模板 reverse_iterator 是一个迭代器适配器，它从底层迭代器定义的序列末尾迭代到该序列开头。反向迭代器与其对应的迭代器 i 之间的基本关系由恒等式 &*(reverse_iterator(i)) == &*(i - 1) 建立。

#### 27.5.1.1 类模板 reverse_iterator

```
namespace std {
template <class Iterator>
class reverse_iterator {
public:
using iterator_type = Iterator;
using iterator_category = typename iterator_traits<Iterator>::iterator_category;
```

