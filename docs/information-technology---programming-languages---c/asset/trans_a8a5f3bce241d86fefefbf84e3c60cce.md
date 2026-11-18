

```cpp
typename iterator_traits<BidirectionalIterator>::value_type
 tmp = *first;
 *first++ = *--last;
 *last = tmp;
 n -= 2;
 }
```

— 示例结束

## 24.4.2 基本迭代器 [iterator.basic]

1 迭代器模板可用作基类，以便为新迭代器定义所需的类型。

```cpp
namespace std {
 template<class Category, class T, class Distance = ptrdiff_t,
 class Pointer = T*, class Reference = T&>
 struct iterator {
 typedef T value_type;
 typedef Distance difference_type;
 typedef Pointer pointer;
 typedef Reference reference;
 typedef Category iterator_category;
 };
}
```

## 24.4.3 标准迭代器标记 [std.iterator.tags]

1 对于函数模板特例化，通常需要找出其迭代器参数的最具体类别，以便函数可以在编译时选择最高效的算法。为便于此操作，库引入了用作算法选择编译时标记的 category_tag 类。它们是：input_iterator_tag、output_iterator_tag、forward_iterator_tag、bidirectional_iterator_tag 和 random_access_iterator_tag。对于每种类型为 Iterator 的迭代器，iterator_traits<Iterator>::iterator_category 应被定义为描述迭代器行为的最具体类别标记。

```cpp
namespace std {
 struct input_iterator_tag {};
 struct output_iterator_tag {};
 struct forward_iterator_tag: public input_iterator_tag {};
 struct bidirectional_iterator_tag: public forward_iterator_tag {};
 struct random_access_iterator_tag: public bidirectional_iterator_tag {};
 }
```

2 [示例：对于程序定义的迭代器 BinaryTreeIterator，可以通过特例化 iterator_traits 模板将其归入双向迭代器类别：

```cpp
template<class T> struct iterator_traits<BinaryTreeIterator<T>> {
 typedef ptrdiff_t difference_type;
 typedef T value_type;
 typedef T* pointer;
 typedef T& reference;
 typedef bidirectional_iterator_tag iterator_category;
};
```

不过，通常从 iterator<bidirectional_iterator_tag,T,ptrdiff_t,T*,T&> 派生 BinaryTreeIterator<T> 会更容易。— 示例结束]

3 [示例：如果 evolve() 对双向迭代器定义良好，但可以针对随机访问迭代器实现得更高效，则实现如下：

```cpp
template <class BidirectionalIterator>
inline void
evolve(BidirectionalIterator first, BidirectionalIterator last) {
    evolve(first, last,
    typename iterator_traits<BidirectionalIterator>::iterator_category()));
}
```

```cpp
template <class BidirectionalIterator>
void evolve(BidirectionalIterator first, BidirectionalIterator last,
bidirectional_iterator_tag) {
// more generic, but less efficient algorithm
}
```

```cpp
template <class RandomAccessIterator>
void evolve(RandomAccessIterator first, RandomAccessIterator last,
random_access_iterator_tag) {
// more efficient, but less generic algorithm
}
```

— 示例结束]

4 [示例：如果 C++ 程序想要为包含 double 的某些数据结构定义双向迭代器，并且该迭代器要在实现的大内存模型下工作，则可以这样做：

```cpp
class MyIterator :
public iterator<bidirectional_iterator_tag, double, long, double*, double&> {
// code implementing ++, etc.
};
```

5 然后无需特例化 iterator_traits 模板。— 示例结束]

## 24.4.4 迭代器操作 [iterator.operations]

1 由于只有随机访问迭代器提供 + 和 - 运算符，库提供了两个函数模板 advance 和 distance。这些函数模板对随机访问迭代器使用 + 和 -（因此对它们是常数时间）；对于输入、前向和双向迭代器，它们使用 ++ 来提供线性时间实现。

```cpp
template <class InputIterator, class Distance>
void advance(InputIterator& i, Distance n);
```

- 2 要求：n 仅对双向迭代器和随机访问迭代器可以为负数。

- 3 效果：按 n 增加（或对负 n 减少）迭代器引用 i。

```cpp
template <class InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

- 4 效果：如果 InputIterator 满足随机访问迭代器的要求，则返回 (last - first)；否则，返回从 first 到 last 所需的增量次数。

要求：如果 InputIterator 满足随机访问迭代器的要求，则 last 应可从 first 到达或 first 应可从 last 到达；否则，last 应可从 first 到达。

```cpp
template <class ForwardIterator>
ForwardIterator next(ForwardIterator x,
typename std::iterator_traits<ForwardIterator>::difference_type n = 1);
```

效果：等效于 advance(x, n); return x;

```cpp
template <class BidirectionalIterator>
BidirectionalIterator prev(BidirectionalIterator x,
typename std::iterator_traits<BidirectionalIterator>::difference_type n = 1);
```

效果：等效于 advance(x, -n); return x;

## 24.5 迭代器适配器

### 24.5.1 反向迭代器

类模板 reverse_iterator 是一个迭代器适配器，它从底层迭代器定义的序列的末尾迭代到该序列的开头。反向迭代器与其对应的迭代器 i 之间的基本关系由以下等式建立：&*(reverse_iterator(i)) == &*(i - 1)。

### 24.5.1.1 类模板 reverse_iterator

```cpp
namespace std {
 template <class Iterator>
 class reverse_iterator : public
 iterator<typename Iterator::iterator_category,
 typename iterator_traits<Iterator>::value_type,
 typename iterator_traits<Iterator>::difference_type,
 typename iterator_traits<Iterator>::pointer,
 typename iterator_traits<Iterator>::reference> {
 public:
 typedef Iterator
 iterator_type;
 typedef typename iterator_traits<Iterator>::difference_type difference_type;
 typedef typename iterator_traits<Iterator>::reference reference;
 typedef typename iterator_traits<Iterator>::pointer pointer;

 reverse_iterator();
 explicit reverse_iterator(Iterator x);
 template <class U> reverse_iterator(const reverse_iterator<U>& u);
 template <class U> reverse_iterator& operator=(const reverse_iterator<U>& u);

 Iterator base() const; // explicit
 reference operator*() const;
 pointer operator->() const;

 reverse_iterator& operator++();
 reverse_iterator operator++(int);
 reverse_iterator& operator--();
 reverse_iterator operator--(int);

 reverse_iterator operator+ (difference_type n) const;
 reverse_iterator& operator+=(difference_type n);
 reverse_iterator operator- (difference_type n) const;
 reverse_iterator& operator-=(difference_type n);
 unspecified operator [](difference_type n) const;
 protected:
 Iterator current;
 private:
 Iterator deref_tmp; // exposition only
 };
 template <class Iterator1, class Iterator2>
 bool operator==(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator!=(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator<(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator<=(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator>(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator>=(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 auto operator-(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y) -> decltype(y.current - x.current);
 template <class Iterator>
 reverse_iterator<Iterator> operator+(
 typename reverse_iterator<Iterator>::difference_type n,
 const reverse_iterator<Iterator>& x);
 }
```

### 24.5.1.2 reverse_iterator 要求

- 1 模板参数 Iterator 应满足双向迭代器（24.2.6）的所有要求。

- 2 此外，如果成员 operator+ (24.5.1.3.8)、operator- (24.5.1.3.10)、operator+= (24.5.1.3.9)、operator-= (24.5.1.3.11)、operator[] (24.5.1.3.12)，或全局运算符 operator< (24.5.1.3.14)、operator> (24.5.1.3.16)、operator<= (24.5.1.3.18)、operator>= (24.5.1.3.17)、operator- (24.5.1.3.19) 或 operator+ (24.5.1.3.20) 中的任意一个存在，则 Iterator 还应满足随机访问迭代器 (24.2.7) 的要求。

