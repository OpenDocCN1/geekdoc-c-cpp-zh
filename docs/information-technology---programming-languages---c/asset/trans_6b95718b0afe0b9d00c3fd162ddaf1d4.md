

14 当用于匹配字符序列时，内部有限状态机表示的行为如ECMA-262中所述。该行为根据在正则表达式算法28.11中使用正则表达式对象时指定的任何match_flag_type标志（28.5.2）进行修改。该行为还通过与traits类模板参数的交互进行本地化，如下所示：

- 在将正则表达式有限状态机与字符序列进行匹配时，两个字符c和d按照以下规则进行比较：
  - 1. 如果(flags() & regex_constants::icase)，当traits_inst.translate_nocase(c) == traits_inst.translate_nocase(d)时，两个字符相等；
  - 2. 否则，如果flags() & regex_constants::collate，当traits_inst.translate(c) == traits_inst.translate(d)时，两个字符相等；
  - 3. 否则，当c == d时，两个字符相等。
- 在将正则表达式有限状态机与字符序列进行匹配时，将排序元素范围c1-c2与字符c进行比较的方式如下：如果flags() & regex_constants::collate为false，则当c1 <= c && c <= c2时匹配字符c，否则按照以下算法匹配c：

```
string_type str1 = string_type(1,
flags() & icase ?
traits_inst.translate_nocase(c1) : traits_inst.translate(c1);
string_type str2 = string_type(1,
flags() & icase ?
traits_inst.translate_nocase(c2) : traits_inst.translate(c2);
string_type str = string_type(1,
flags() & icase ?
traits_inst.translate_nocase(c) : traits_inst.translate(c);
return traits_inst.transform(str1.begin(), str1.end())
<= traits_inst.transform(str.begin(), str.end())
&& traits_inst.transform(str.begin(), str.end())
<= traits_inst.transform(str2.begin(), str2.end());
```

- 在将正则表达式有限状态机与字符序列进行匹配时，测试排序元素是否属于主等价类的方式是：首先使用traits::transform_primary将排序元素和等价类转换为排序键，然后比较排序键是否相等。
- 在将正则表达式有限状态机与字符序列进行匹配时，如果traits_inst.isctype(c, traits_inst.lookup_classname(first, last, flags() & icase))为true，则字符c是由迭代器范围[first,last)指定的字符类的成员。

## 29 原子操作库 [atomics]

### 29.1 总则 [atomics.general]

1 本章描述用于细粒度原子访问的组件。此访问通过对原子对象的操作提供。

2 以下小节描述了类型和操作的原子要求和组件，如下表所示。

| 小节 | 头文件 |
|---|---|
| 29.3 顺序和一致性 | |
| 29.4 无锁属性 | |
| 29.5 原子类型 | <atomic> |
| 29.6 原子类型上的操作 | |
| 29.7 标志类型和操作 | |
| 29.8 栅栏 | |

### 29.2 头文件<atomic>概要 [atomics.syn]

```
namespace std {
    // 29.3, order and consistency
    enum memory_order;
    template<class T>
    T kill_dependency(T y) noexcept;

    // 29.4, lock-free property
    #define ATOMIC_BOOL_LOCK_FREE unspecified
    #define ATOMIC_CHAR_LOCK_FREE unspecified
    #define ATOMIC_CHAR16_T_LOCK_FREE unspecified
    #define ATOMIC_CHAR32_T_LOCK_FREE unspecified
    #define ATOMIC_WCHAR_T_LOCK_FREE unspecified
    #define ATOMIC_SHORT_LOCK_FREE unspecified
    #define ATOMIC_INT_LOCK_FREE unspecified
    #define ATOMIC_LONG_LOCK_FREE unspecified
    #define ATOMIC_LLONG_LOCK_FREE unspecified
    #define ATOMIC_POINTER_LOCK_FREE unspecified

    // 29.5, generic types
    template<class T> struct atomic;
    template<> struct atomic<integral>;
    template<class T> struct atomic<T*>;

    // 29.6.1, generic operations on atomic types
    // In the following declarations, atomic-type is either
    // atomic<T> or a named base class for T from
    // Table 145 or inferred from Table 146 or from bool.
    // If it is atomic<T*>, then the declaration is a template
    // declaration prefixed with template <class T>.
    bool atomic_is_lock_free(const volatile atomic-type*) noexcept;
    bool atomic_is_lock_free(const volatile atomic-type*) noexcept;
    void atomic_init(volatile atomic-type*, T) noexcept;
    void atomic_init(atomic-type*, T) noexcept;
    void atomic_store(volatile atomic-type*, T) noexcept;
    void atomic_store(atomic-type*, T, memory_order) noexcept;
    void atomic_store_explicit(volatile atomic-type*, T, memory_order) noexcept;
    void atomic_store_explicit(atomic-type*, T, memory_order) noexcept;
    T atomic_load(const volatile atomic-type*) noexcept;
    T atomic_load(atomic-type*, memory_order) noexcept;
    T atomic_load_explicit(const volatile atomic-type*, memory_order) noexcept;
    T atomic_load_explicit(atomic-type*, memory_order) noexcept;
    T atomic_exchange(volatile atomic-type*, T) noexcept;
    T atomic_exchange(atomic-type*, T, memory_order) noexcept;
    T atomic_exchange_explicit(volatile atomic-type*, T, memory_order) noexcept;
    T atomic_exchange_explicit(atomic-type*, T, memory_order) noexcept;
    bool atomic_compare_exchange_weak(atomic-type*, T*, T) noexcept;
    bool atomic_compare_exchange_weak(volatile atomic-type*, T*, T) noexcept;
    bool atomic_compare_exchange_strong(atomic-type*, T*, T) noexcept;
    bool atomic_compare_exchange_strong(volatile atomic-type*, T*, T) noexcept;
    bool atomic_compare_exchange_weak_explicit(volatile atomic-type*, T*, T, memory_order, memory_order) noexcept;
    bool atomic_compare_exchange_weak_explicit(atomic-type*, T*, T, memory_order, memory_order) noexcept;
    bool atomic_compare_exchange_strong_explicit(volatile atomic-type*, T*, T, memory_order, memory_order) noexcept;
    bool atomic_compare_exchange_strong_explicit(atomic-type*, T*, T, memory_order, memory_order) noexcept;
```

```
// 29.6.2, templated operations on atomic types
template <class T>
T atomic_fetch_add(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_add(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_add_explicit(volatile atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_add_explicit(atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_sub(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_sub(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_sub_explicit(volatile atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_sub_explicit(atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_and(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_and(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_and_explicit(volatile atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_and_explicit(atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_or(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_or(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_or_explicit(volatile atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_or_explicit(atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_xor(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_xor(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_xor_explicit(volatile atomic<T>*, T, memory_order) noexcept;
template <class T>
T atomic_fetch_xor_explicit(atomic<T>*, T, memory_order) noexcept;
```

```
// 29.6.3. arithmetic operations on atomic types
// In the following declarations, atomic-integral is either
// atomic<T> or a named base class for T from
// Table 145 or inferred from Table 146.
// If it is atomic<T>, then the declaration is a template
// specialization declaration prefixed with template <>.

integral atomic_fetch_add(volatile atomic-integral*, integral) noexcept;
integral atomic_fetch_add(atomic-integral*, integral) noexcept;
integral atomic_fetch_add_explicit(volatile atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_add_explicit(atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_sub(volatile atomic-integral*, integral) noexcept;
integral atomic_fetch_sub(atomic-integral*, integral) noexcept;
integral atomic_fetch_sub_explicit(volatile atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_sub_explicit(atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_and(volatile atomic-integral*, integral) noexcept;
integral atomic_fetch_and(atomic-integral*, integral) noexcept;
integral atomic_fetch_and_explicit(volatile atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_and_explicit(atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_or(volatile atomic-integral*, integral) noexcept;
integral atomic_fetch_or(atomic-integral*, integral) noexcept;
integral atomic_fetch_or_explicit(volatile atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_or_explicit(atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_xor(volatile atomic-integral*, integral) noexcept;
integral atomic_fetch_xor(atomic-integral*, integral) noexcept;
integral atomic_fetch_xor_explicit(volatile atomic-integral*, integral, memory_order) noexcept;
integral atomic_fetch_xor_explicit(atomic-integral*, integral, memory_order) noexcept;
```

```
// 29.6.4. partial specializations for pointers

template <class T>
T* atomic_fetch_add(volatile atomic<T>*, ptrdiff_t) noexcept;

template <class T>
T* atomic_fetch_add(atomic<T>*, ptrdiff_t) noexcept;

template <class T>
T* atomic_fetch_add_explicit(volatile atomic<T>*, ptrdiff_t, memory_order) noexcept;
```

