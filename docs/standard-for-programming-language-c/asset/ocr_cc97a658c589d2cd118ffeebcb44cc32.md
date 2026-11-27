```
bool operator==(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
bool operator!=(const array<T, N>& x, const array<T, N>& y);
template <class T, size_t N>
void swap(array<T, N>& x, array<T, N>& y) noexcept(noexcept(x.swap(y)));

template <class T> class tuple_size;
template <size_t I, class T> class tuple_element;
template <class T, size_t N>
struct tuple_size<array<T, N>>;
template <size_t I, class T, size_t N>
struct tuple_element<I, array<T, N>>;
template <size_t I, class T, size_t N>
constexpr T& get(array<T, N>& t) noexcept;
template <size_t I, class T, size_t N>
constexpr T&& get(array<T, N>&& t) noexcept;
template <size_t I, class T, size_t N>
constexpr const T& get(const array<T, N>& t) noexcept;
template <size_t I, class T, size_t N>
constexpr const T&& get(const array<T, N>&& t) noexcept;
```

# 23.3.3 Header <deque> synopsis [deque.syn]

```
#include <initializer_list>

namespace std {
  // 23.3.8, class template deque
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

  namespace pmr {
    template <class T>
      using deque = std::deque<T, polymorphic_allocator<T>>;
  }
}
```

# 23.3.4 Header <forward_list> synopsis [forward_list.syn]

```
#include <initializer_list>

namespace std { template forward_list
  // 23.3.9, class template forward_list
```