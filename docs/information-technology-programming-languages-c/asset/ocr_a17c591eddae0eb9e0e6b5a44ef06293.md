# Table 99 — Random access iterator requirements (in addition to bidirectional iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
| :--- | :--- | :--- | :--- |
| r += n | X& | { difference_type m = n; if (m >= 0) while (m--) ++r; else while (m++) --r; return r; } | |
| a + n\nn + a | X | { X tmp = a; return tmp += n; } | a + n == n + a. |
| r -= n | X& | return r += -n; | Requires: the absolute value of n is in the range of representable values of difference_type. |
| a - n | X | { X tmp = a; return tmp -= n; } | |
| b - a | difference_type | return n | Requires: there exists a value n of type difference_type such that a + n == b. b == a + (b - a). |
| a[n] | convertible to reference | *(a + n) | |
| a < b | contextually convertible to bool | b - a > 0 | < is a total ordering relation |
| a > b | contextually convertible to bool | b < a | > is a total ordering relation opposite to <. |
| a >= b | contextually convertible to bool | !(a < b) | |
| a <= b | contextually convertible to bool | !(a > b) | |

# 27.3 Header <iterator> synopsis

```
namespace std {
// 27.4, primitives
template<class Iterator> struct iterator_traits;
template<class T> struct iterator_traits<T*>;
template<class T> struct iterator_traits<const T*>;

struct input_iterator_tag {};
struct output_iterator_tag {};
struct forward_iterator_tag: public input_iterator_tag {};
struct bidirectional_iterator_tag: public forward_iterator_tag {};
```