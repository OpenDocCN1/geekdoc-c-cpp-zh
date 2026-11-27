
using difference_type = ptrdiff_t;
using iterator = implementation-defined; // see 23.2
using const_iterator = implementation-defined; // see 23.2
using reverse_iterator = std::reverse_iterator<iterator>;
using const_reverse_iterator = std::reverse_iterator<const_iterator>;

// no explicit construct/copy/destroy for aggregate type

```
void fill(const T& u);
void swap(array&) noexcept(is_nothrow_swappable_v<T>);

// iterators:
constexpr iterator begin() noexcept;
constexpr const_iterator begin() const noexcept;
constexpr iterator end() noexcept;
constexpr const_iterator end() const noexcept;

constexpr reverse_iterator rbegin() noexcept;
constexpr const_reverse_iterator rbegin() const noexcept;
constexpr reverse_iterator rend() noexcept;
constexpr const_reverse_iterator rend() const noexcept;

constexpr const_iterator cbegin() const noexcept;
constexpr const_iterator cend() const noexcept;
constexpr const_reverse_iterator crbegin() const noexcept;
constexpr const_reverse_iterator crend() const noexcept;

// capacity:
constexpr bool empty() const noexcept;
constexpr size_type size() const noexcept;
constexpr size_type max_size() const noexcept;

// element access:
constexpr reference operator[](size_type n);
constexpr const_reference operator[](size_type n) const;
constexpr reference at(size_type n);
constexpr const_reference at(size_type n) const;
constexpr reference front();
constexpr const_reference front() const;
constexpr reference back();
constexpr const_reference back() const;

constexpr T* data() noexcept;
constexpr const T* data() const noexcept;
};
```

## 23.3.7.2 array 构造函数、复制和赋值 [array.cons]

1 聚合体（8.6.1）应满足相应条件。类 array 依赖于隐式声明的特殊成员函数（12.1、12.4 和 12.8）来符合 23.2 中的容器要求表。除了容器要求表中规定的要求之外，array 的隐式移动构造函数和移动赋值运算符分别要求 T 为 MoveConstructible 或 MoveAssignable。

## 23.3.7.3 array 专用算法 [array.special]

```
template <class T, size_t N>
void swap(array<T, N>& x, array<T, N>& y) noexcept(noexcept(x.swap(y)));
```

- 1. 备注：除非 N == 0 或 is_swappable_v<T> 为 true，否则此函数不参与重载决议。
- 2. 作用：等效于 x.swap(y)。
- 3. 复杂度：与 N 成线性关系。

## 23.3.7.4 array::size

```
template <class T, size_t N> constexpr size_type array<T, N>::size() const noexcept;
```

- 1. 返回：N。

## 23.3.7.5 array::data

```
constexpr T* data() noexcept;
constexpr const T* data() const noexcept;
```

- 1. 返回：一个指针，使得 data() == addressof(front())，且 [data(), data() + size()) 是一个有效范围。

## 23.3.7.6 array::fill

```
void fill(const T& u);
```

- 1. 作用：等效于 fill_n(begin(), N, u)。

## 23.3.7.7 array::swap

```
void swap(array& y) noexcept(is_nothrow_swappable_v<T>);
```

- 1. 作用：等价于 swap_ranges(begin(), end(), y.begin())。
- 2. [注意：与其他容器的 swap 函数不同，array::swap 耗时线性，可能通过异常退出，并且不会导致迭代器与另一个容器关联。—— 结束注意]

## 23.3.7.8 大小为零的数组

- 1. array 应支持 N == 0 的特殊情况。
- 2. 在 N == 0 的情况下，begin() == end() == 唯一值。data() 的返回值未指定。
- 3. 对大小为零的数组调用 front() 或 back() 的行为未定义。
- 4. 成员函数 swap() 应具有不抛异常的异常规范。

## 23.3.7.9 类模板 array 的元组接口

```
template <class T, size_t N>
struct tuple_size<array<T, N>> : integral_constant<size_t, N> {};
```

```
tuple_element<I, array<T, N>>::type
```

- 1. 要求：I < N。如果 I 越界，程序格式错误。
- 2. 值：类型 T。

```
template <size_t I, class T, size_t N>
constexpr T& get(array<T, N>& a) noexcept;
template <size_t I, class T, size_t N>
constexpr T&& get(array<T, N>&& a) noexcept;
template <size_t I, class T, size_t N>
constexpr const T& get(const array<T, N>& a) noexcept;
```

- 3. 要求：I < N。如果 I 越界，程序格式错误。
- 4. 返回：对 a 的第 I 个元素的引用，索引从零开始。

## 23.3.8 类模板 deque

### 23.3.8.1 类模板 deque 概述

1 deque 是一种序列容器，支持随机访问迭代器（24.2.7）。此外，它支持在开头或结尾处以常数时间进行插入和删除操作；中间的插入和删除操作耗时线性。也就是说，deque 特别针对在开头和结尾处推入和弹出元素进行了优化。存储管理由系统自动处理。

2 deque 满足容器、可逆容器（见 23.2 中的表格）、序列容器（包括可选的序列容器要求（23.2.3））以及分配器感知容器（表 86）的所有要求。此处仅对 deque 中未在这些表格中描述的操作，或具有额外语义信息的操作进行说明。

```
namespace std {
template <class T, class Allocator = allocator<T>>
class deque {
public:
  // types:
  using value_type        = T;
  using allocator_type    = Allocator;
  using pointer           = typename allocator_traits<Allocator>::pointer;
  using const_pointer     = typename allocator_traits<Allocator>::const_pointer;
  using reference         = value_type&;
  using const_reference   = const value_type&;
  using size_type         = implementation-defined; // see 23.2
  using difference_type   = implementation-defined; // see 23.2
  using iterator          = implementation-defined; // see 23.2
  using const_iterator    = implementation-defined; // see 23.2
  using reverse_iterator  = std::reverse_iterator<iterator>;
  using const_reverse_iterator = std::reverse_iterator<const_iterator>;

  // 23.3.8.2, construct/copy/destroy:
  deque() : deque(Allocator()) {}
  explicit deque(const Allocator&);
  explicit deque(size_type n, const Allocator& = Allocator());
  deque(size_type n, const T& value, const Allocator& = Allocator());
  template <class InputIterator>
    deque(InputIterator first, InputIterator last, const Allocator& = Allocator());
  deque(const deque&);
  deque(deque&&) noexcept;
  deque(const deque&, const Allocator&);
  deque(deque&&, const Allocator&);
  deque(initializer_list<T>, const Allocator& = Allocator());

  ~deque();
  deque& operator=(const deque& x);
  deque& operator=(deque&& x)
    noexcept(allocator_traits<Allocator>::is_always_equal::value);
  deque& operator=(initializer_list<T>);
template <class InputIterator>
void assign(InputIterator first, InputIterator last);
void assign(size_type n, const T& t);
void assign(initializer_list<T>);
allocator_type get_allocator() const noexcept;

// iterators:
const_iterator       begin() noexcept;
iterator             begin() noexcept;
const_iterator       end() const noexcept;
const_iterator       cbegin() const noexcept;
reverse_iterator     rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
reverse_iterator     rend() noexcept;
const_reverse_iterator rend() const noexcept;

const_iterator       cbegin() const noexcept;
const_iterator       cend() const noexcept;
const_reverse_iterator crbegin() const noexcept;
const_reverse_iterator crend() const noexcept;

// 23.3.8.3, capacity
bool      empty() const noexcept;
size_type size() const noexcept;
size_type max_size() const noexcept;
void      resize(size_type sz);
void      resize(size_type sz, const T& c);
void      shrink_to_fit();

// element access:
reference       operator[](size_type n);
const_reference operator[](size_type n) const;
reference       at(size_type n);
const_reference at(size_type n) const;
reference       front();
const_reference front() const;
reference       back();
const_reference back() const;

// 23.3.8.4, modifiers
template <class... Args> reference emplace_front(Args&&... args);
template <class... Args> reference emplace_back(Args&&... args);
template <class... Args> iterator emplace(const_iterator position, Args&&... args);

void push_front(const T& x);
void push_front(T&& x);
void push_back(const T& x);
void push_back(T&& x);

iterator insert(const_iterator position, const T& x);
iterator insert(const_iterator position, T&& x);
template <class InputIterator>
iterator insert(const_iterator position, size_type n, const T& x);
template <class InputIterator>
iterator insert(const_iterator position, InputIterator first, InputIterator last);
iterator insert(const_iterator position, initializer_list<T>);
```
