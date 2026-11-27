
4 返回：*this。

```cpp
bool failed() const noexcept;
```

5 如果在任何先前使用成员 operator= 时，对 sbuf_->sputc() 的调用返回了 traits::eof()，则返回 true；否则返回 false。

## 24.7 范围访问 [iterator.range]

1 除了通过包含 <iterator> 头文件可用之外，24.7 中的函数模板在包含以下任一头文件时也可用：<array>、<deque>、<forward_list>、<list>、<map>、<regex>、<set>、<string>、<string_view>、<unordered_map>、<unordered_set> 和 <vector>。

```cpp
template <class C> constexpr auto begin(C& c) -> decltype(c.begin());
template <class C> constexpr auto begin(const C& c) -> decltype(c.begin());
```

2 返回：c.begin()。

```cpp
template <class C> constexpr auto end(C& c) -> decltype(c.end());
template <class C> constexpr auto end(const C& c) -> decltype(c.end());
```

3 返回：c.end()。

```cpp
template <class T, size_t N> constexpr T* begin(T (&array)[N]) noexcept;
template <class T, size_t N> constexpr T* end(T (&array)[N]) noexcept;
```

4 返回：array。

5 返回：array + N。

```cpp
template <class C> constexpr auto cbegin(const C& c) noexcept(noexcept(std::begin(c)))
-> decltype(std::begin(c));
```

6 返回：std::begin(c)。

```cpp
template <class C> constexpr auto cend(const C& c) noexcept(noexcept(std::end(c)))
-> decltype(std::end(c));
```

7 返回：std::end(c)。

```cpp
template <class C> constexpr auto rbegin(C& c) -> decltype(c.rbegin());
template <class C> constexpr auto rbegin(const C& c) -> decltype(c.rbegin());
```

8 返回：c.rbegin()。

```cpp
template <class C> constexpr auto rend(C& c) -> decltype(c.rend());
template <class C> constexpr auto rend(const C& c) -> decltype(c.rend());
```

9 返回：c.rend()。

```cpp
template <class T, size_t N> constexpr reverse_iterator<T*> begin(T (&array)[N]);
```

10 返回：reverse_iterator<T*>(array + N)。

```cpp
template <class T, size_t N> constexpr reverse_iterator<T*> end(T (&array)[N]);
```

11 返回：reverse_iterator<T*>(array)。

```cpp
template <class E> constexpr reverse_iterator<const E*> rbegin(initializer_list<E> il);
```

12 返回：reverse_iterator<const E*>(il.end())。

返回：reverse_iterator<const E*>(il.begin())。

```cpp
template <class C> constexpr auto crbegin(const C& c) -> decltype(std::rbegin(c));
```

返回：std::rend(c)。

## 24.8 容器访问 [iterator.container]

除了通过包含 <iterator> 头文件可用之外，24.8 中的函数模板在包含以下任一头文件时也可用：<array>、<deque>、<forward_list>、<list>、<map>、<regex>、<set>、<string>、<unordered_map>、<unordered_set> 和 <vector>。

```cpp
template <class C> constexpr auto size(const C& c) -> decltype(c.size());
```

返回：c.size()。

```cpp
template <class T, size_t N> constexpr size_t size(const T (&array)[N]) noexcept;
```

返回：N。

```cpp
template <class C> constexpr auto empty(const C& c) -> decltype(c.empty());
```

返回：c.empty()。

```cpp
template <class T, size_t N> constexpr bool empty(const T (&array)[N]) noexcept;
```

返回：false。

```cpp
template <class E> constexpr bool empty(initializer_list<E> il) noexcept;
```

返回：il.size() == 0。

```cpp
template <class C> constexpr auto data(C& c) -> decltype(c.data());
template <class C> constexpr auto data(const C& c) -> decltype(c.data());
```

返回：c.data()。

```cpp
template <class T, size_t N> constexpr T* data(T (&array)[N]) noexcept;
```

返回：array。

```cpp
template <class E> constexpr const E* data(initializer_list<E> il) noexcept;
```

返回：il.begin()。

## 25 算法库 [algorithms]

### 25.1 一般 [algorithms.general]

1 本章描述了 C++ 程序可用于对容器（第 23 章）和其他序列执行算法操作的组件。

2 以下小节描述了用于非修改序列操作、修改序列操作、排序及相关操作以及 ISO C 库算法的组件，如表 100 所总结。

| 小节 | 头文件 |
| --- | --- |
| 25.5 非修改序列操作 | <algorithm> |
| 25.6 修改序列操作 | <algorithm> |
| 25.7 排序及相关操作 | <algorithm> |
| 25.8 C 库算法 | <cstdlib> |

### 25.2 头文件 <algorithm> 概要 [algorithm.syn]

```cpp
#include <initializer_list>
namespace std {
// 25.5, non-modifying sequence operations
template <class InputIterator, class Predicate>
bool all_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class InputIterator, class Predicate>
bool all_of(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Predicate pred);
template <class InputIterator, class Predicate>
bool any_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class InputIterator, class Predicate>
bool any_of(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Predicate pred);
template <class InputIterator, class Predicate>
bool none_of(InputIterator first, InputIterator last, Predicate pred);
template <class ExecutionPolicy, class InputIterator, class Predicate>
bool none_of(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Predicate pred);
template<class InputIterator, class Function>
Function for_each(InputIterator first, InputIterator last, Function f);
template<class ExecutionPolicy, class InputIterator, class Function>
void for_each(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, InputIterator last, Function f);
template<class InputIterator, class Size, class Function>
InputIterator for_each_n(InputIterator first, Size n, Function f);
template<class ExecutionPolicy, class InputIterator, class Size, class Function>
InputIterator for_each_n(ExecutionPolicy&& exec, // see 25.4.5
InputIterator first, Size n, Function f);
```

```cpp
template<class InputIterator, class T>
InputIterator find(InputIterator first, InputIterator last,
                   const T& value);

template<class ExecutionPolicy, class InputIterator, class T>
InputIterator find(ExecutionPolicy&& exec, // see 25.4.5
                   InputIterator first, InputIterator last,
                   const T& value);

template<class InputIterator, class Predicate>
InputIterator find_if(InputIterator first, InputIterator last,
                      Predicate pred);

template<class ExecutionPolicy, class InputIterator, class Predicate>
InputIterator find_if(ExecutionPolicy&& exec, // see 25.4.5
                      InputIterator first, InputIterator last,
                      Predicate pred);

template<class InputIterator, class Predicate>
InputIterator find_if_not(InputIterator first, InputIterator last,
                          Predicate pred);

template<class ExecutionPolicy, class InputIterator, class Predicate>
InputIterator find_if_not(ExecutionPolicy&& exec, // see 25.4.5
                          InputIterator first, InputIterator last,
                          Predicate pred);

template<class ForwardIterator1, class ForwardIterator2>
ForwardIterator1
find_end(ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2);

template<class ForwardIterator1, class ForwardIterator2, class BinaryPredicate>
ForwardIterator1
find_end(ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2,
         BinaryPredicate pred);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2>
ForwardIterator1
find_end(ExecutionPolicy&& exec, // see 25.4.5
         ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2);

template<class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2,
         class BinaryPredicate>
ForwardIterator1
find_end(ExecutionPolicy&& exec, // see 25.4.5
         ForwardIterator1 first1, ForwardIterator1 last1,
         ForwardIterator2 first2, ForwardIterator2 last2,
         BinaryPredicate pred);

template<class InputIterator, class ForwardIterator>
InputIterator
find_first_of(InputIterator first1, InputIterator last1,
              ForwardIterator first2, ForwardIterator last2);

template<class InputIterator, class ForwardIterator, class BinaryPredicate>
InputIterator
find_first_of(InputIterator first1, InputIterator last1,
              ForwardIterator first2, ForwardIterator last2,
              BinaryPredicate pred);

template<class ExecutionPolicy, class InputIterator, class ForwardIterator>
InputIterator
find_first_of(ExecutionPolicy&& exec, // see 25.4.5

