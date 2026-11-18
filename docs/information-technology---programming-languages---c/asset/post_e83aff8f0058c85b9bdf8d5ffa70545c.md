
## 23.3.2.7 array::swap

```cpp
void swap(array& y) noexcept(noexcept(swap(declval<T&>(), declval<T&>())));
```

- 1 Effects: swap_ranges(begin(), end(), y.begin())
- 2 Throws: Nothing unless one of the element-wise swap calls throws an exception.
- 3 Note: Unlike the swap function for other containers, array::swap takes linear time, may exit via an exception, and does not cause iterators to become associated with the other container.

## 23.3.2.8 Zero sized arrays

- 1 array shall provide support for the special case N == 0.
- 2 In the case that N == 0, begin() == end() == unique value. The return value of data() is unspecified.
- 3 The effect of calling front() or back() for a zero-sized array is undefined.
- 4 Member function swap() shall have a noexcept-specification which is equivalent to noexcept(true).

## 23.3.2.9 Tuple interface to class template array

```cpp
tuple_size<array<T, N>>::value
```

- 1 Return type: integral constant expression.
- 2 Value: N

```cpp
tuple_element<I, array<T, N>>::type
```

- 3 Requires: I < N. The program is ill-formed if I is out of bounds.
- 4 Value: The type T.

```cpp
template <size_t I, class T, size_t N> T& get(array<T, N>& a) noexcept;
```

- 5 Requires: I < N. The program is ill-formed if I is out of bounds.
- 6 Returns: A reference to the Ith element of a, where indexing is zero-based.

```cpp
template <size_t I, class T, size_t N> T&& get(array<T, N>&& a) noexcept;
```

- 7 Effects: Equivalent to return std::move(get<I>(a));

```cpp
template <size_t I, class T, size_t N> const T& get(const array<T, N>& a) noexcept;
```

- 8 Requires: I < N. The program is ill-formed if I is out of bounds.
- 9 Returns: A const reference to the Ith element of a, where indexing is zero-based.

## 23.3.3 Class template deque

### 23.3.3.1 Class template deque overview

A deque is a sequence container that, like a vector (23.3.6), supports random access iterators. In addition, it supports constant time insert and erase operations at the beginning or the end; insert and erase in the middle take linear time. That is, a deque is especially optimized for pushing and popping elements at the beginning and end. As with vectors, storage management is handled automatically.

A deque satisfies all of the requirements of a container, of a reversible container (given in tables in 23.2), of a sequence container, including the optional sequence container requirements (23.2.3), and of an allocator-aware container (Table 99). Descriptions are provided here only for operations on deque that are not described in one of these tables or for operations where there is additional semantic information.

```cpp
namespace std {
    template <class T, class Allocator = allocator<T> >
    class deque {
    public:
        // types:
        typedef value_type& reference;
        typedef const value_type& const_reference; // See 23.2
        typedef implementation-defined iterator; // See 23.2
        typedef implementation-defined const_iterator; // See 23.2
        typedef implementation-defined size_type; // See 23.2
        typedef implementation-defined difference_type; // See 23.2
        typedef T value_type;
        typedef Allocator allocator_type;
        typedef typename allocator_traits<Allocator>::pointer pointer;
        typedef typename allocator_traits<Allocator>::const_pointer const_pointer;
        typedef std::reverse_iterator<iterator> reverse_iterator;
        typedef std::reverse_iterator<const_iterator> const_reverse_iterator;
        // 23.3.3.2 construct/copy/destroy:
        explicit deque(const Allocator& = Allocator());
        explicit deque(size_type n);
        deque(size_type n, const T& value, const Allocator& = Allocator());
        template <class InputIterator>
        deque(InputIterator first, InputIterator last, const Allocator& = Allocator());
        deque(const deque<T,Allocator>& x);
        deque(deque&&);
        deque(const deque&, const Allocator&);
        deque(deque&&, const Allocator&);
        deque(initializer_list<T>, const Allocator& = Allocator());
        ~deque();
        deque<T,Allocator>& operator=(const deque<T,Allocator>& x);
        deque<T,Allocator>& operator=(deque<T,Allocator>&& x);
        deque& operator=(initializer_list<T>);
        template <class InputIterator>
        void assign(InputIterator first, InputIterator last);
        void assign(size_type n, const T& t);
        void assign(initializer_list<T>);
        allocator_type get_allocator() const noexcept;
        // iterators:
        iterator begin() noexcept;
        const_iterator begin() const noexcept;
        iterator end() noexcept;
        const_iterator end() const noexcept;
        reverse_iterator rbegin() noexcept;
        const_reverse_iterator rbegin() const noexcept;
        reverse_iterator rend() noexcept;
        const_reverse_iterator rend() const noexcept;
        const_iterator cbegin() const noexcept;
        const_iterator cend() const noexcept;
        const_reverse_iterator crbegin() const noexcept;
        const_reverse_iterator crend() const noexcept;
        // 23.3.3.3, capacity:
        size_type size() const noexcept;
        size_type max_size() const noexcept;
        void resize(size_type sz);
        void resize(size_type sz, const T& c);
        void shrink_to_fit();
        bool empty() const noexcept;
        // element access:
        reference operator[](size_type n);
        const_reference operator[](size_type n) const;
        reference at(size_type n);
        const_reference at(size_type n) const;
        reference front();
        const_reference front() const;
        reference back();
        const_reference back() const;
        // 23.3.3.4, modifiers:
        template <class... Args> void emplace_front(Args&&... args);
        template <class... Args> void emplace_back(Args&&... args);
        template <class... Args> iterator emplace(const_iterator position, Args&&... args);
        void push_front(const T& x);
        void push_front(T&& x);
        void push_back(const T& x);
        void push_back(T&& x);
        iterator insert(const_iterator position, const T& x);
        iterator insert(const_iterator position, T&& x);
        iterator insert(const_iterator position, size_type n, const T& x);
        template <class InputIterator>
        iterator insert(const_iterator position, InputIterator first, InputIterator last);
        iterator insert(const_iterator position, initializer_list<T>);
        void pop_front();
        void pop_back();
        iterator erase(const_iterator position);
        iterator erase(const_iterator first, const_iterator last);
        void swap(deque<T,Allocator>&);
        void clear() noexcept;
    };
}
```

```cpp
template <class T, class Allocator>
bool operator==(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator!=(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator<(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator>(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator>=(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator<=(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
```

```cpp
template <class T, class Allocator>
void swap(deque<T,Allocator>& x, deque<T,Allocator>& y);
```

### 23.3.3.2 deque constructors, copy, and assignment [deque.cons]

- 1 `explicit deque(const Allocator& = Allocator());`
  Effects: Constructs an empty deque, using the specified allocator.
  Complexity: Constant.

- 3 `explicit deque(size_type n);`
  Effects: Constructs a deque with n value-initialized elements.
  Requires: T shall be DefaultConstructible.
  Complexity: Linear in n.

- `deque(size_type n, const T& value, const Allocator& = Allocator());`
  6 Effects: Constructs a deque with n copies of value, using the specified allocator.
  Requires: T shall be CopyInsertable into *this.
  Complexity: Linear in n.

- `template <class InputIterator>`
  `deque(InputIterator first, InputIterator last, const Allocator& = Allocator());`
  9 Effects: Constructs a deque equal to the range [first,last), using the specified allocator.
  Complexity: distance(first, last).

- `template <class InputIterator>`
  `void assign(InputIterator first, InputIterator last);`
  11 Effects:
    erase(begin(), end());
    insert(begin(), first, last);

- `void assign(size_type n, const T& t);`
  12 Effects:
    erase(begin(), end());
    insert(begin(), n, t);
