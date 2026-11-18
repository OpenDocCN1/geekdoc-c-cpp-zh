
```cpp
list(InputIterator first, InputIterator last, const Allocator& = Allocator());
list(const list& x);
list(list&& x);
list(const list&, const Allocator&);
list(list&&, const Allocator&);
list(initializer_list<T>, const Allocator& = Allocator());
~list();
list& operator=(const list& x);
list& operator=(list&& x)
  noexcept(allocator_traits<Allocator>::is_always_equal::value);
list& operator=(initializer_list<T>);
template <class InputIterator>
void assign(InputIterator first, InputIterator last);
void assign(size_type n, const T& t);
void assign(initializer_list<T>);
allocator_type get_allocator() const noexcept;
```

```cpp
// iterators:
iterator begin() noexcept;
const_iterator begin() const noexcept;
iterator end() noexcept;
const_iterator end() const noexcept;
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
```

```cpp
const_iterator cbegin() const noexcept;
const_iterator cend() const noexcept;
const_reverse_iterator crbegin() const noexcept;
const_reverse_iterator crend() const noexcept;
```

```cpp
// 26.3.10.3, capacity
bool empty() const noexcept;
size_type size() const noexcept;
size_type max_size() const noexcept;
void resize(size_type sz);
void resize(size_type sz, const T& c);
```

```cpp
// element access:
reference front();
const_reference front() const;
reference back();
const_reference back() const;
```

```cpp
// 26.3.10.4, modifiers
template <class... Args> reference emplace_front(Args&&... args);
template <class... Args> reference emplace_back(Args&&... args);
void push_front(const T& x);
void push_front(T&& x);
void pop_front();
void push_back(const T& x);
void push_back(T&& x);
void pop_back();
```

```cpp
template <class... Args> iterator emplace(const_iterator position, Args&&... args);
iterator insert(const_iterator position, const T& x);
iterator insert(const_iterator position, T&& x);
iterator insert(const_iterator position, size_type n, const T& x);
template <class InputIterator>
  iterator insert(const_iterator position, InputIterator first,
                  InputIterator last);
iterator insert(const_iterator position, initializer_list<T> il);

iterator erase(const_iterator position);
iterator erase(const_iterator position, const_iterator last);
void swap(list&)
  noexcept(allocator_traits<Allocator>::is_always_equal::value);
void clear() noexcept;
```

```cpp
// 26.3.10.5, list operations:

void splice(const_iterator position, list& x);
void splice(const_iterator position, list&& x);
void splice(const_iterator position, list& x, const_iterator i);
void splice(const_iterator position, list&& x, const_iterator i);
void splice(const_iterator position, list& x,
            const_iterator first, const_iterator last);
void splice(const_iterator position, list&& x,
            const_iterator first, const_iterator last);

void remove(const T& value);
template <class Predicate> void remove_if(Predicate pred);

void unique();
template <class BinaryPredicate>
  void unique(BinaryPredicate binary_pred);

void merge(list& x);
void merge(list&& x);
template <class Compare> void merge(list& x, Compare comp);
template <class Compare> void merge(list&& x, Compare comp);

void sort();
template <class Compare> void sort(Compare comp);

void reverse() noexcept;
```

```cpp
};

template<class InputIterator,
         class Allocator = allocator<typename iterator_traits<InputIterator>::value_type>>
  list(InputIterator, InputIterator, Allocator = Allocator())
    -> list<typename iterator_traits<InputIterator>::value_type, Allocator>;

template <class T, class Allocator>
  bool operator==(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
  bool operator!=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
  bool operator<(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
  bool operator<=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
  bool operator>(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
  bool operator>=(const list<T, Allocator>& x, const list<T, Allocator>& y);
// 26.3.10.6, specialized algorithms
template <class T, class Allocator>
void swap(list<T, Allocator>& x, list<T, Allocator>& y)
  noexcept(noexcept(x.swap(y)));
}
```

3 An incomplete type T may be used when instantiating list if the allocator satisfies the allocator completeness requirements (20.5.3.5.1). T shall be complete before any member of the resulting specialization of list is referenced.

## 26.3.10.2 list constructors, copy, and assignment

- 1. `explicit list(const Allocator&);`
  Effects: Constructs an empty list, using the specified allocator.
  Complexity: Constant.

- 3. `explicit list(size_type n, const Allocator& = Allocator());`
  Effects: Constructs a list with n default-inserted elements using the specified allocator.
  Requires: T shall be DefaultInsertable into *this.
  Complexity: Linear in n.

- 6. `list(size_type n, const T& value, const Allocator& = Allocator());`
  Effects: Constructs a list with n copies of value, using the specified allocator.
  Requires: T shall be CopyInsertable into *this.
  Complexity: Linear in n.

- 9. `template <class InputIterator> list(InputIterator first, InputIterator last, const Allocator& = Allocator());`
  Effects: Constructs a list equal to the range [first, last).
  Complexity: Linear in distance(first, last).

## 26.3.10.3 list capacity

- 1. `void resize(size_type sz);`
  Effects: If size() < sz, appends sz - size() default-inserted elements to the sequence. If sz <= size(), equivalent to:
  ```
  list<T>::iterator it = begin();
  advance(it, sz);
  erase(it, end());
  ```
  Requires: T shall be DefaultInsertable into *this.

- 2. `void resize(size_type sz, const T& c);`
  Effects: As if by:
  ```
  if (sz > size())
    insert(end(), sz-size(), c);
  else if (sz < size()) {
    iterator i = begin();
    advance(i, sz);
    erase(i, end());
  }
  else
    ; // do nothing
  ```
  Requires: T shall be CopyInsertable into *this.

## 26.3.10.4 list modifiers

```cpp
iterator insert(const_iterator position, const T& x);
iterator insert(const_iterator position, T&& x);
iterator insert(const_iterator position, size_type n, const T& x);
template <class InputIterator>
    iterator insert(const_iterator position, InputIterator first,
                    InputIterator last);
iterator insert(const_iterator position, initializer_list<T>);
template <class... Args> reference emplace_front(Args&&... args);
template <class... Args> reference emplace_back(Args&&... args);
template <class... Args> iterator emplace(const_iterator position, Args&&... args);
void push_front(const T& x);
void push_front(T&& x);
void push_back(const T& x);
void push_back(T&& x);
```

1 Remarks: Does not affect the validity of iterators and references. If an exception is thrown there are no effects.

2 Complexity: Insertion of a single element into a list takes constant time and exactly one call to a constructor of T. Insertion of multiple elements into a list is linear in the number of elements inserted, and the number of calls to the copy constructor or move constructor of T is exactly equal to the number of elements inserted.

```cpp
iterator erase(const_iterator position);
iterator erase(const_iterator first, const_iterator last);
void pop_front();
void pop_back();
void clear() noexcept;
```

3 Effects: Invalidates only the iterators and references to the erased elements.

4 Throws: Nothing.

5 Complexity: Erasing a single element is a constant time operation with a single call to the destructor of T. Erasing a range in a list is linear time in the size of the range and the number of calls to the destructor of type T is exactly equal to the size of the range.

## 26.3.10.5 list operations

1 Since lists allow fast insertion and erasing from the middle of a list, certain operations are provided specifically for them.

259) As specified in 20.5.3.5, the requirements in this Clause apply only to lists whose allocators compare equal.
