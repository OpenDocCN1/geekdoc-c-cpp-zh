
- \D 与 [[:digit:]]
- \s 与 [[:space:]]
- \S 与 [[:space:]]
- \w 与 [[:alnum:]]
- \W 与 [[:alnum:]]

- 8 当在 ClassAtomCollatingElement 产生式中使用 ClassName 产生式时，如果 traits_inst.lookup_collatename 对该名称返回的值为空字符串，则无效。

- 9 对 traits_inst.lookup_classname 的多次调用结果可以按位或在一起，随后传递给 traits_inst.ictype。

- 10 当在 ClassAtomEquivalence 产生式中使用 ClassName 产生式时，如果 traits_inst.lookup_collatename 对该名称返回的值为空字符串，或者 traits_inst.transform_primary 对 traits_inst.lookup_collatename 调用结果返回的值为空字符串，则无效。

- 11 当正在转换为有限状态机的字符序列包含无效的类名时，转换器应抛出类型为 regex_error 的异常对象。

- 12 如果 UnicodeEscapeSequence 的 CV 大于类型为 char 的对象所能容纳的最大值，转换器应抛出类型为 regex_error 的异常对象。[注：这意味着形式为 "uxxxx" 且无法放入字符中的值是无效的。—— 结束注]

- 13 当正则表达式语法要求将字符序列转换为整数值时，这是通过调用 traits_inst.value 来完成的。

- 14 用于匹配字符序列的内部有限状态机表示的行为如 ECMA-262 中所述。该行为根据在使用正则表达式对象的正则表达式算法（31.11）之一时指定的任何 match_flag_type 标志（31.5.2）进行修改。该行为还通过与 traits 类模板参数的交互进行本地化，如下所示：

  - (14.1) — 在将正则表达式有限状态机与字符序列进行匹配期间，使用以下规则比较两个字符 c 和 d：

    - (14.1.1) — 如果 (flags() & regex_constants::icase)，当且仅当 traits_inst.translate_nocase(c) == traits_inst.translate_nocase(d) 时，两个字符相等；

    - (14.1.2) — 否则，如果 (flags() & regex_constants::collate)，当且仅当 traits_inst.translate(c) == traits_inst.translate(d) 时，两个字符相等；

    - (14.1.3) — 否则，当且仅当 c == d 时，两个字符相等。

  - (14.2) — 在将正则表达式有限状态机与字符序列进行匹配期间，将排序元素范围 c1-c2 与字符 c 进行比较的方式如下：如果 flags() & regex_constants::collate 为 false，则当 c1 <= c && c <= c2 时匹配字符 c；否则，根据以下算法匹配 c：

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
< traits_inst.transform(str2.begin(), str2.end())
&& traits_inst.transform(str1.begin(), str1.end())
< traits_inst.transform(str2.begin(), str2.end());
```

  - (14.3) — 在将正则表达式有限状态机与字符序列进行匹配期间，测试排序元素是否为主等价类的成员，方法是首先使用 traits::transform_primary 将排序元素和等价类转换为排序键，然后比较排序键是否相等。

  - (14.4) — 在将正则表达式有限状态机与字符序列进行匹配期间，如果 traits_inst.istype(c, traits_inst.lookup_classname(first, last, flags() & icase)) 为 true，则字符 c 是由迭代器范围 [first, last) 指定的字符类的成员。

## 32 原子操作库 [atomics]

### 32.1 总则 [atomics.general]

本章描述用于细粒度原子访问的组件。此访问通过对原子对象的操作提供。

以下小节描述了原子要求以及类型和操作的组件，如下表所示。

| 小节 | 头文件 |
|---|---|
| 32.4 顺序和一致性 | |
| 32.5 无锁属性 | |
| 32.6 原子类型 | <atomic> |
| 32.6.1 对原子类型的操作 | |
| 32.8 标志类型和操作 | |
| 32.9 栅栏 | |

### 32.2 头文件 <atomic> 概要 [atomics.syn]

```
namespace std {
// 32.4, order and consistency
enum memory_order;
template <class T>
T kill_dependency(T y) noexcept;

// 32.5, lock-free property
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

// 32.6, atomic
template<class T> struct atomic;
// 32.6.5, partial specialization for pointers
template<class T> struct atomic<T*>;

// 32.7, non-member functions
template <class T>
bool atomic_is_lock_free(const volatile atomic<T>*) noexcept;
template <class T>
bool atomic_is_lock_free(const atomic<T>*) noexcept;
template<class T>
void atomic_init(volatile atomic<T>*, typename atomic<T>::value_type) noexcept;
template<class T>
void atomic_init(atomic<T>*, typename atomic<T>::value_type) noexcept;
template<class T>
void atomic_store(volatile atomic<T>*, typename atomic<T>::value_type) noexcept;
template<class T>
void atomic_store(atomic<T>*, typename atomic<T>::value_type) noexcept;
template<class T>
void atomic_store_explicit(volatile atomic<T>*, typename atomic<T>::value_type,
	memory_order) noexcept;
template<class T>
void atomic_store_explicit(atomic<T>*, typename atomic<T>::value_type,
	memory_order) noexcept;
template<class T>
T atomic_load(const volatile atomic<T>*) noexcept;
template<class T>
T atomic_load(const atomic<T>*) noexcept;
template<class T>
T atomic_load_explicit(const volatile atomic<T>*, memory_order) noexcept;
template<class T>
T atomic_load_explicit(const atomic<T>*, memory_order) noexcept;
template<class T>
T atomic_exchange(volatile atomic<T>*, T) noexcept;
template<class T>
T atomic_exchange(atomic<T>*, typename atomic<T>::value_type) noexcept;
template<class T>
T atomic_exchange_explicit(volatile atomic<T>*, typename atomic<T>::value_type,
	memory_order) noexcept;
template<class T>
T atomic_exchange_explicit(atomic<T>*, typename atomic<T>::value_type,
	memory_order) noexcept;
template<class T>
bool atomic_compare_exchange_weak(volatile atomic<T>*,
	typename atomic<T>::value_type*,
	typename atomic<T>::value_type) noexcept;
template<class T>
bool atomic_compare_exchange_weak(atomic<T>*,
	typename atomic<T>::value_type*,
	typename atomic<T>::value_type) noexcept;
template<class T>
bool atomic_compare_exchange_strong(volatile atomic<T>*,
	typename atomic<T>::value_type*,
	typename atomic<T>::value_type) noexcept;
template<class T>
bool atomic_compare_exchange_strong(atomic<T>*,
	typename atomic<T>::value_type*,
	typename atomic<T>::value_type) noexcept;
template<class T>
bool atomic_compare_exchange_weak_explicit(volatile atomic<T>*,
	typename atomic<T>::value_type*,
	typename atomic<T>::value_type*,
	memory_order, memory_order) noexcept;
template<class T>
bool atomic_compare_exchange_weak_explicit(atomic<T>*,
    typename atomic<T>::value_type*,
    typename atomic<T>::value_type,
    memory_order, memory_order) noexcept;

template<class T>
bool atomic_compare_exchange_strong_explicit(volatile atomic<T>*,
    typename atomic<T>::value_type*,
    typename atomic<T>::value_type,
    memory_order, memory_order) noexcept;

template<class T>
bool atomic_compare_exchange_strong_explicit(atomic<T>*,
    typename atomic<T>::value_type*,
    typename atomic<T>::value_type,
    memory_order, memory_order) noexcept;

template <class T>
T atomic_fetch_add(volatile atomic<T>*, typename atomic<T>::difference_type) noexcept;
template <class T>
T atomic_fetch_add(atomic<T>*, typename atomic<T>::difference_type) noexcept;
template <class T>
T atomic_fetch_add_explicit(volatile atomic<T>*, typename atomic<T>::difference_type,
    memory_order) noexcept;

template <class T>
T atomic_fetch_add_explicit(atomic<T>*, typename atomic<T>::difference_type,
    memory_order) noexcept;

template <class T>
T atomic_fetch_sub(volatile atomic<T>*, typename atomic<T>::difference_type) noexcept;
template <class T>
T atomic_fetch_sub(atomic<T>*, typename atomic<T>::difference_type) noexcept;
template <class T>
T atomic_fetch_sub_explicit(volatile atomic<T>*, typename atomic<T>::difference_type,
    memory_order) noexcept;

template <class T>
T atomic_fetch_sub_explicit(atomic<T>*, typename atomic<T>::difference_type,
    memory_order) noexcept;

template <class T>
T atomic_fetch_and(volatile atomic<T>*, typename atomic<T>::value_type) noexcept;
template <class T>
T atomic_fetch_and(atomic<T>*, typename atomic<T>::value_type) noexcept;
template <class T>
T atomic_fetch_and_explicit(volatile atomic<T>*, typename atomic<T>::value_type,
    memory_order) noexcept;

template <class T>
T atomic_fetch_and_explicit(atomic<T>*, typename atomic<T>::value_type,
    memory_order) noexcept;

template <class T>
T atomic_fetch_or(volatile atomic<T>*, typename atomic<T>::value_type) noexcept;
template <class T>
T atomic_fetch_or(atomic<T>*, typename atomic<T>::value_type) noexcept;
template <class T>
T atomic_fetch_or_explicit(volatile atomic<T>*, typename atomic<T>::value_type,
    memory_order) noexcept;
```
