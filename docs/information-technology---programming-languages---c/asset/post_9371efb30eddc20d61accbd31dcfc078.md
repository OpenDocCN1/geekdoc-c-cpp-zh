
template <class T, size_t N>
struct tuple_size<array<T, N>>;
template <size_t I, class T, size_t N>
struct tuple_element<T, array<T, N>>;
template <size_t I, class T, size_t N>
T& get(array<T, N>&) noexcept;
template <size_t I, class T, size_t N>
T&& get(array<T, N>&&) noexcept;
template <size_t I, class T, size_t N>
const T& get(const array<T, N>&) noexcept;
}

## Header <deque> synopsis

```
namespace std {
#include <initializer_list>
template <class T, class Allocator = allocator<T>> class deque;
template <class T, class Allocator>
bool operator==(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator<(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator!=(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator>(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator>=(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
bool operator<=(const deque<T,Allocator>& x, const deque<T,Allocator>& y);
template <class T, class Allocator>
void swap(deque<T, Allocator>& x, deque<T,Allocator>& y);
}
```

## Header <forward_list> synopsis

```
namespace std {
#include <initializer_list>
template <class T, class Allocator = allocator<T>> class forward_list;
template <class T, class Allocator>
bool operator==(const forward_list<T,Allocator>& x, const forward_list<T,Allocator>& y);
template <class T, class Allocator>
bool operator!=(const forward_list<T,Allocator>& x, const forward_list<T,Allocator>& y);
template <class T, class Allocator>
bool operator<(const forward_list<T,Allocator>& x, const forward_list<T,Allocator>& y);
template <class T, class Allocator>
bool operator>(const forward_list<T,Allocator>& x, const forward_list<T,Allocator>& y);
template <class T, class Allocator>
bool operator>=(const forward_list<T,Allocator>& x, const forward_list<T,Allocator>& y);
template <class T, class Allocator>
bool operator<=(const forward_list<T,Allocator>& x, const forward_list<T,Allocator>& y);
template <class T, class Allocator>
void swap(forward_list<T,Allocator>& x, forward_list<T,Allocator>& y);
}
```

## § 23.3.1

## Header <list> synopsis

```
namespace std {
#include <initializer_list>

template <class T, class Allocator = allocator<T> > class list;

template <class T, class Allocator>
  bool operator==(const list<T,Allocator>& x, const list<T,Allocator>& y);
template <class T, class Allocator>
  bool operator!=(const list<T,Allocator>& x, const list<T,Allocator>& y);
template <class T, class Allocator>
  bool operator<(const list<T,Allocator>& x, const list<T,Allocator>& y);
template <class T, class Allocator>
  bool operator<=(const list<T,Allocator>& x, const list<T,Allocator>& y);
template <class T, class Allocator>
  bool operator>(const list<T,Allocator>& x, const list<T,Allocator>& y);
template <class T, class Allocator>
  bool operator>=(const list<T,Allocator>& x, const list<T,Allocator>& y);
template <class T, class Allocator>
  void swap(list<T,Allocator>& x, list<T,Allocator>& y);
}
```

## Header <vector> synopsis

```
#include <initializer_list>

namespace std {

template <class T, class Allocator = allocator<T> > class vector;

template <class T, class Allocator>
  bool operator==(const vector<T,Allocator>& x, const vector<T,Allocator>& y);
template <class T, class Allocator>
  bool operator!=(const vector<T,Allocator>& x, const vector<T,Allocator>& y);
template <class T, class Allocator>
  bool operator<(const vector<T,Allocator>& x, const vector<T,Allocator>& y);
template <class T, class Allocator>
  bool operator<=(const vector<T,Allocator>& x, const vector<T,Allocator>& y);
template <class T, class Allocator>
  bool operator>(const vector<T,Allocator>& x, const vector<T,Allocator>& y);
template <class T, class Allocator>
  bool operator>=(const vector<T,Allocator>& x, const vector<T,Allocator>& y);
template <class T, class Allocator>
  void swap(vector<T,Allocator>& x, vector<T,Allocator>& y);

template <class Allocator> class vector<bool,Allocator>;

// hash support
template <class T> struct hash;
template <class Allocator> struct hash<vector<bool, Allocator>>;
}
```

## 23.3.2 Class template array [array]

### 23.3.2.1 Class template array overview [array.overview]

1 The header <array> defines a class template for storing fixed-size sequences of objects. An array supports random access iterators. An instance of array<T, N> stores N elements of type T, so that size() == N is an invariant. The elements of an array are stored contiguously, meaning that if a is an array<T, N> then it obeys the identity &a[n] == &a[0] + n for all 0 <= n < N.

- 2 An array is an aggregate (8.5.1) that can be initialized with the syntax array<T, N> a = { initializer-list };

where initializer-list is a comma-separated list of up to N elements whose types are convertible to T.

- 3 An array satisfies all of the requirements of a container and of a reversible container (23.2), except that a default constructed array object is not empty and that swap does not have constant complexity. An array satisfies some of the requirements of a sequence container (23.2.3). Descriptions are provided here only for operations on array that are not described in one of these tables and for operations where there is additional semantic information.

```
namespace std {
 template <class T, size_t N >
 struct array {
 // types:
 typedef T& reference;
 typedef const T& const_reference;
 typedef T* iterator;
 typedef const T* const_iterator;
 typedef size_t size_type;
 typedef ptrdiff_t difference_type;
 typedef T value_type;
 typedef T* pointer;
 typedef const T* const_pointer;
 typedef reverse_iterator<iterator> reverse_iterator;
 typedef reverse_iterator<const_iterator> const_reverse_iterator;
 T elems[N]; // exposition only
 // no explicit construct/copy/destroy for aggregate type
 void fill(const T& u);
 void swap(array<T, N>&) noexcept(noexcept(swap(declval<T&>(), declval<T&>())));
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
 // capacity:
 constexpr size_type size() noexcept;
 constexpr size_type max_size() noexcept;
 constexpr bool empty() noexcept;
 // element access:
 reference operator[](size_type n);
 const_reference operator[](size_type n) const;
 const_reference at(size_type n) const;
 reference at(size_type n);
 reference front();
 const_reference front() const;
 reference back();
 const_reference back() const;
 T * data() noexcept;
 const T * data() const noexcept;
 };
}
```

[ Note: The member variable elems is shown for exposition only, to emphasize that array is a class aggregate. The name elems is not part of array's interface. — end note ]

### 23.3.2.2 array constructors, copy, and assignment [array.cons]

1 The conditions for an aggregate (8.5.1) shall be met. Class array relies on the implicitly-declared special member functions (12.1, 12.4, and 12.8) to conform to the container requirements table in 23.2. In addition to the requirements specified in the container requirements table, the implicit move constructor and move assignment operator for array require that T be MoveConstructible or MoveAssignable, respectively.

### 23.3.2.3 array specialized algorithms [array.special]

```
template <class T, size_t N> void swap(array<T,N>& x, array<T,N>& y) noexcept(noexcept(x.swap(y)));
```

- 1 Effects:
  x.swap(y);

- 2 Complexity: linear in N.

### 23.3.2.4 array::size [array.size]

```
template <class T, size_t N> constexpr size_type array<T,N>::size() noexcept;
```

- 1 Returns: N

### 23.3.2.5 array::data [array.data]

```
T *data() noexcept;
const T *data() const noexcept;
```

- 1 Returns: elems.

### 23.3.2.6 array::fill [array.fill]

```
void fill(const T& u);
```

- 1 Effects: fill_n(begin(), N, u)
