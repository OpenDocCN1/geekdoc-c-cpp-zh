

- 13. 效果：等效于 this->construct(p, piecewise_construct, forward_as_tuple(std::forward<U>(x)), forward_as_tuple(std::forward<V>(y))).

template <class T1, class T2, class U, class V>
void construct(pair<T1&, T2&>* p, const pair<U, V&>& x);

- 14. 效果：等效于 this->construct(p, piecewise_construct, forward_as_tuple(x.first),
forward_as_tuple(x.second)).

template <class T1, class T2, class U, class V>
void construct(pair<T1&, T2&>* p, pair<U, V&>& x);

- 15. 效果：等效于 this->construct(p, piecewise_construct, forward_as_tuple(std::forward<U>(x.first)),
forward_as_tuple(std::forward<V>(x.second))).

template <class T>
void destroy(T* p);

- 16. 效果：调用 OUTERMOST_ALLOC_TRAITS(*this)::destroy(OUTERMOST(*this), p).

scoped_allocator_adaptor select_on_container_copy_construction() const;

- 17. 返回：一个新的 scoped_allocator_adaptor 对象，其中适配器内的每个分配器 A 都通过对 *this 中对应分配器调用 allocator_traits<A>::select_on_container_copy_construction() 的结果进行初始化。

## 20.12.5 作用域分配器运算符 [scoped.adaptor.operators]

```
template <class OuterA1, class OuterA2, class... InnerAllocs>
bool operator==(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
```

- 1. 返回：如果 sizeof...(InnerAllocs) 为零，则 a.outer_allocator() == b.outer_allocator()；否则，a.outer_allocator() == b.outer_allocator() && a.inner_allocator() == b.inner_allocator().

```
template <class OuterA1, class OuterA2, class... InnerAllocs>
bool operator!=(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
```

- 2. 返回：!(a == b).

## 20.13 类 type_index [type.index]

## 20.13.1 头文件 <typeindex> 概要 [type.index.synopsis]

```
namespace std {
class type_index;
template <class T> struct hash;
template <> struct hash<type_index>;
}
```

## 20.13.2 type_index 概览 [type.index.overview]

```
namespace std {
class type_index {
public:
type_index(const type_info& rhs) noexcept;
bool operator==(const type_index& rhs) const noexcept;
bool operator!=(const type_index& rhs) const noexcept;
bool operator<(const type_index& rhs) const noexcept;
bool operator>(const type_index& rhs) const noexcept;
bool operator<=(const type_index& rhs) const noexcept;
bool operator>=(const type_index& rhs) const noexcept;
size_t hash_code() const;
const char* name() const;
private:
const type_info* target; // exposition only
// Note that the use of a pointer here, rather than a reference,
// means that the default copy/move constructor and assignment
// operators will be provided and work as expected.
};
```

1 类 type_index 为 type_info 提供了一个简单的封装，可用作关联容器（23.4）和无序关联容器（23.5）中的索引类型。

## 20.13.3 type_index 成员

```
type_index(const type_info& rhs) noexcept;
```

- 1 效果：构造一个 type_index 对象，等效于 target = &rhs.

bool operator==(const type_index& rhs) const noexcept;
- 2 返回：*target == *rhs.target

bool operator!=(const type_index& rhs) const noexcept;
- 3 返回：*target != *rhs.target

bool operator<(const type_index& rhs) const noexcept;
- 4 返回：target->before(*rhs.target)

bool operator>(const type_index& rhs) const noexcept;
- 5 返回：rhs.target->before(*target)

bool operator>=(const type_index& rhs) const noexcept;
- 6 返回：rhs.target->before(*target)

bool operator<=(const type_index& rhs) const noexcept;
- 7 返回：!target->before(*rhs.target)

size_t hash_code() const;
- 8 返回：target->hash_code()

const char* name() const;
- 9 返回：target->name()

## 20.13.4 哈希支持

§ 20.13.4

```
template <> struct hash<type_index>;
```

要求：该模板特化应满足类模板 hash（20.8.12）的要求。对于类型 type_index 的对象 index，hash<type_index>()(index) 应计算出与 index.hash_code() 相同的结果。

## 21 字符串库 [strings]

### 21.1 概览 [strings.general]

1 本章描述用于操作任何非数组 POD（3.9）类型序列的组件。在本章中，此类类型称为 _字符类型_ ，char-like 类型的对象称为 _字符对象_ 或简称为 _字符_。

2 以下小节描述了字符特性类、字符串类和以空字符结尾的序列实用程序，如表 61 所总结。

| 小节 | 头文件 |
|---|---|
| 21.2 字符特性 | <string> |
| 21.3 字符串类 | <string> |
| | <cctype> |
| | <cwctype> |
| 21.7 以空字符结尾的序列实用程序 | <string> |
| | <cstring> |
| | <cwchar> |
| | <cstdlib> |
| | <cuchar> |

### 21.2 字符特性 [char.traits]

1 本小节定义了表示 _字符特性_ 的类的要求，并定义了类模板 `char_traits<charT>`，以及四个特化版本 `char_traits<char>`、`char_traits<char16_t>`、`char_traits<char32_t>` 和 `char_traits<wchar_t>`，它们满足这些要求。

2 第 21.3 节和第 27 节中指定的大多数类都需要一组相关类型和函数来完成其语义的定义。这些类型和函数作为每个此类模板所使用的模板参数 'traits' 中的一组成员 typedef 和函数提供。本小节定义了这些成员保证的语义。

3 要特化这些模板以生成处理特定字符容器类型 `CharT` 的字符串或 iostream 类，需将该类型及其相关字符类 `Traits` 作为一对参数传递给字符串或 iostream 模板，形式参数分别为 `charT` 和 `traits`。`Traits::char_type` 应与 `CharT` 相同。

4 本小节指定了一个结构模板 `char_traits<charT>` 及其四个显式特化版本 `char_traits<char>`、`char_traits<char16_t>`、`char_traits<char32_t>` 和 `char_traits<wchar_t>`，它们均出现在头文件 `<string>` 中并满足以下要求。

### 21.2.1 字符特性要求 [char.traits.require]

1 在表 62 中，X 表示为字符容器类型 CharT 定义类型和函数的 Traits 类；c 和 d 表示类型 CharT 的值；p 和 q 表示类型 `const CharT*` 的值；s 表示类型 `CharT*` 的值；n、i 和 j 表示类型 `std::size_t` 的值；e 和 f 表示类型 `X::int_type` 的值；

pos 表示类型 X::pos_type 的值；state 表示类型 X::state_type 的值；r 表示类型 charT 的左值。对 Traits 的操作不得抛出异常。

表 62 — 字符特性要求

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| X::char_type | charT | (描述于 21.2.2) | 编译时 |
| X::int_type | | (描述于 21.2.2) | 编译时 |
| X::off_type | | (描述于 21.2.2) | 编译时 |
| X::pos_type | | (描述于 21.2.2) | 编译时 |
| X::state_type | | (描述于 21.2.2) | 编译时 |
| X::eq(c,d) | bool | 结果：c 是否被视为等于 d。 | 常数 |
| X::lt(c,d) | bool | 结果：c 是否被视为小于 d。 | 常数 |
| X::compare(p,q,n) | int | 结果：如果 [0,n) 中的每个 i 都有 X::eq(p[i],q[i]) 为 true，则为 0；否则，如果 [0,n) 中存在某个 j 使得 X::lt(p[j],q[j]) 为 true 且 [0,j) 中的每个 i 都有 X::eq(p[i],q[i]) 为 true，则为负值；否则为正值。 | 线性 |
| X::length(p) | std::size_t | 结果：使得 X::eq(p[i],charT()) 为 true 的最小 i。 | 线性 |
| X::find(p,n,c) | const X::char_type* | 结果：[p,p+n) 中使得 X::eq(*q,c) 为 true 的最小 q，否则为零。 | 线性 |
| X::move(s,p,n) | X::char_type* | 对于 [0,n) 中的每个 i，执行 X::assign(s[i],p[i])。即使范围 [p,p+n) 和 [s,s+n) 重叠，也能正确复制。结果：s。 | 线性 |
| X::copy(s,p,n) | X::char_type* | 前置：p 不在 [s,s+n) 中。结果：s。对于 [0,n) 中的每个 i，执行 X::assign(s[i],p[i])。 | 线性 |
| X::assign(r,d) | (未使用) | 执行 r=d。 | 常数 |
| X::assign(s,n,c) | X::char_type* | 对于 [0,n) 中的每个 i，执行 X::assign(s[i],c)。结果：s。 | 线性 |
| X::not_eof(e) | int_type | 结果：如果 X::eq_int_type(e,X::eof()) 为 false，则为 e；否则为一个值 f，使得 X::eq_int_type(f,X::eof()) 为 false | 常数 |
| X::to_char_type(e) | X::char_type | 结果：如果对于某个 c，X::eq_int_type(e,X::to_int_type(c)) 为 true，则为 c；否则为某个未指定值。 | 常数 |

§ 21.2.1

