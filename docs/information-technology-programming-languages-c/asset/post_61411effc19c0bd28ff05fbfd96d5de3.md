
## 26.3.2 Header <array> synopsis [array.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.7, class template array
template <class T, size_t N> struct array;
template <class T, size_t N> struct tuple_size<array<T, N>>;
template <size_t I, class T, size_t N> struct tuple_element<I, array<T, N>>;

template <class T, size_t N>
  constexpr bool operator==(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator!=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator<(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator>(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator<=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
  constexpr bool operator>=(const array<T, N>& x, const array<T, N>& y);

template <class T, size_t N>
  void swap(array<T, N>& x, array<T, N>& y) noexcept(noexcept(x.swap(y)));

template <class T, size_t N>
  constexpr T& get(array<T, N>&) noexcept;
template <class T, size_t N>
  constexpr T&& get(array<T, N>&&) noexcept;
template <class T, size_t N>
  constexpr const T& get(const array<T, N>&) noexcept;
template <class T, size_t N>
  constexpr const T&& get(const array<T, N>&&) noexcept;
}
```

## 26.3.3 Header <deque> synopsis [deque.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.8, class template deque
template <class T, class Allocator = allocator<T>> class deque;
template <class T, class Allocator>
  bool operator==(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
  bool operator!=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
  bool operator<(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
  bool operator>(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
  bool operator<=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
  bool operator>=(const deque<T, Allocator>& x, const deque<T, Allocator>& y);
template <class T, class Allocator>
  void swap(deque<T, Allocator>& x, deque<T, Allocator>& y)
  noexcept(noexcept(x.swap(y)));
}

namespace pmr {
template <class T>
using deque = std::deque<T, polymorphic_allocator<T>>;
}
```

## 26.3.4 Header <forward_list> synopsis [forward_list.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.9, class template forward_list
template <class T, class Allocator = allocator<T>> class forward_list;
template <class T, class Allocator>
bool operator==(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const forward_list<T, Allocator>& x, const forward_list<T, Allocator>& y);
template <class T, class Allocator>
void swap(forward_list<T, Allocator>& x, forward_list<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));
}

namespace pmr {
template <class T>
using forward_list = std::forward_list<T, polymorphic_allocator<T>>;
}
```

## 26.3.5 Header <list> synopsis [list.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.10, class template list
template <class T, class Allocator = allocator<T>> class list;
template <class T, class Allocator>
bool operator==(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const list<T, Allocator>& x, const list<T, Allocator>& y);
template <class T, class Allocator>
void swap(list<T, Allocator>& x, list<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));
}

namespace pmr {
  template <class T>
  using list = std::list<T, polymorphic_allocator<T>>;
}
```

## 26.3.6 Header <vector> synopsis [vector.syn]

```cpp
#include <initializer_list>

namespace std {
// 26.3.11, class template vector
template <class T, class Allocator = allocator<T>> class vector;
template <class T, class Allocator>
bool operator==(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
bool operator!=(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
bool operator<(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
bool operator>(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
bool operator<=(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
bool operator>=(const vector<T, Allocator>& x, const vector<T, Allocator>& y);
template <class T, class Allocator>
void swap(vector<T, Allocator>& x, vector<T, Allocator>& y)
noexcept(noexcept(x.swap(y)));

// 26.3.12, class vector<bool>
template <class Allocator> class vector<bool, Allocator>;

// hash support
template <class T> struct hash;
template <class Allocator> struct hash<vector<bool, Allocator>>;

namespace pmr {
template <class T>
using vector = std::vector<T, polymorphic_allocator<T>>;
}
```

## 26.3.7 Class template array [array]

## 26.3.7.1 Class template array overview [array.overview]

- 1 The header <array> defines a class template for storing fixed-size sequences of objects. An array is a contiguous container (26.2.1). An instance of array<T, N> stores N elements of type T, so that size() == N is an invariant.

- 2 An array is an aggregate (11.6.1) that can be list-initialized with up to N elements whose types are convertible to T.

- 3 An array satisfies all of the requirements of a container and of a reversible container (26.2), except that a default constructed array object is not empty and that swap does not have constant complexity. An array satisfies some of the requirements of a sequence container (26.2.3). Descriptions are provided here only for operations on array that are not described in one of these tables and for operations where there is additional semantic information.

```cpp
namespace std {
template <class T, size_t N>
struct array {
  // types:
  using value_type        = T;
  using pointer           = T*;
  using const_pointer     = const T*;
  using reference         = T&;
  using const_reference   = const T&;
  using size_type         = size_t;
  using difference_type   = ptrdiff_t;
  using iterator          = implementation-defined; // see 26.2
  using const_iterator    = implementation-defined; // see 26.2
  using reverse_iterator  = std::reverse_iterator<iterator>;
  using const_reverse_iterator = std::reverse_iterator<const_iterator>;

  // no explicit construct/copy/destroy for aggregate type
  void fill(const T& u);
  void swap(array&) noexcept(is_nothrow_swappable_v<T>);

  // iterators:
  constexpr iterator        begin() noexcept;
  constexpr const_iterator  begin() const noexcept;
  constexpr iterator        end() noexcept;
  constexpr const_iterator  end() const noexcept;
  constexpr reverse_iterator        rbegin() noexcept;
  constexpr const_reverse_iterator  rbegin() const noexcept;
  constexpr reverse_iterator        rend() noexcept;
  constexpr const_reverse_iterator  rend() const noexcept;
  constexpr const_iterator        cbegin() const noexcept;
  constexpr const_iterator        cend() const noexcept;
  constexpr const_reverse_iterator  crbegin() const noexcept;
  constexpr const_reverse_iterator  crend() const noexcept;

  // capacity:
  constexpr bool      empty() const noexcept;
  constexpr size_type size() const noexcept;
  constexpr size_type max_size() const noexcept;

  // element access:
  constexpr reference       operator[](size_type n);
  constexpr const_reference operator[](size_type n) const;
  constexpr reference       at(size_type n);
  constexpr const_reference at(size_type n) const;
  constexpr reference       front();
  constexpr const_reference front() const;
  constexpr reference       back();
  constexpr const_reference back() const;
};
}
```
