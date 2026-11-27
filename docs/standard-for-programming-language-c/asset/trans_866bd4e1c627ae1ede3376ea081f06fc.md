

```
namespace std {
// 20.19.3, execution policy type trait
	template<class T> struct is_execution_policy;
	template<class T> constexpr bool is_execution_policy_v = is_execution_policy<T>::value;
}
```

```
namespace std::execution {
// 20.19.4, sequenced execution policy
	class sequenced_policy;

// 20.19.5, parallel execution policy
	class parallel_policy;

// 20.19.6, parallel and unsequenced execution policy
	class parallel_unsequenced_policy;

// 20.19.7, execution policy objects
	constexpr sequenced_policy seq{ unspecified };
	constexpr parallel_policy par{ unspecified };
	constexpr parallel_unsequenced_policy par_unseq{ unspecified };
}
```

## 20.19.3 执行策略类型特征

```
template<class T> struct is_execution_policy { see below };
```

- 1 is_execution_policy 可用于检测执行策略，以便将函数签名从原本会产生歧义的重载决策参与中排除。
- 2 若 T 是标准或实现定义的执行策略类型，则 is_execution_policy<T> 应为具有基础特征 true_type 的一元类型特征，否则为 false_type。
- [注：此规定将创建非标准执行策略的特权保留给库实现。——结束注]
- 3 为 is_execution_policy 添加特化的程序行为未定义。

## 20.19.4 序列执行策略

```
class execution::sequenced_policy { unspecified };
```

- 1 类 execution::sequenced_policy 是一种执行策略类型，用作唯一类型以消除并行算法重载的歧义，并要求并行算法的执行不可并行化。
- 2 在使用 execution::sequenced_policy 策略执行并行算法期间，如果元素访问函数的调用通过未捕获异常退出，则应调用 terminate()。

## 20.19.5 并行执行策略

```
class execution::parallel_policy { unspecified };
```

- 1 类 execution::parallel_policy 是一种执行策略类型，用作唯一类型以消除并行算法重载的歧义，并指示并行算法的执行可并行化。
- 2 在使用 execution::parallel_policy 策略执行并行算法期间，如果元素访问函数的调用通过未捕获异常退出，则应调用 terminate()。

## 20.19.6 并行且非序列化执行策略

```
class execution::parallel_unsequenced_policy { unspecified };
```

- 1 类 execution::parallel_unsequenced_policy 是一种执行策略类型，用作唯一类型以消除并行算法重载的歧义，并指示并行算法的执行可并行化和向量化。
- 2 在使用 execution::parallel_unsequenced_policy 执行并行算法期间，如果元素访问函数的调用通过未捕获异常退出，则应调用 terminate()。

## 20.19.7 执行策略对象 [execpol.objects]

```
constexpr execution::sequenced_policy execution::seq{ unspecified };
constexpr execution::parallel_policy execution::par{ unspecified };
constexpr execution::parallel_unsequenced_policy execution::par_unseq{ unspecified };
```

- 1 头文件 <execution> 声明了与每种执行策略类型关联的全局对象。

## 21 字符串库

### 21.1 概述

- 1 本章描述用于操作任何非数组 POD（3.9）类型序列的组件。此类类型称为 *字符类似类型*，字符类似类型的对象称为 *字符类似对象* 或简称 *字符*。

- 2 以下小节描述字符特性类、字符串类和以空字符结尾的序列实用程序，如表 53 所总结。

表 53 — 字符串库摘要

| 小节 | 头文件 |
| :--- | :--- |
| 21.2 字符特性 | `<string>` |
| 21.3 字符串类 | `<string>` |
| 21.4 字符串视图类 | `<string_view>` |
| 21.5 以空字符结尾的序列实用程序 | `<cctype>`<br>`<cwctype>`<br>`<cstring>`<br>`<cwchar>`<br>`<cstdlib>`<br>`<cuchar>` |

### 21.2 字符特性

- 1 本小节定义表示 *字符特性* 的类的要求，并定义类模板 `char_traits<charT>`，以及四个特化 `char_traits<char>`、`char_traits<char16_t>`、`char_traits<char32_t>` 和 `char_traits<wchar_t>`，它们满足这些要求。

- 2 第 21.3 章和第 27 章中指定的大多数类需要一组相关类型和函数来完成其语义的定义。这些类型和函数作为每个此类模板所用的模板参数 *traits* 中的一组成员 *typedef 名称* 和函数提供。本小节定义这些成员的语义。

- 3 要特化这些模板以生成处理特定字符容器类型 CharT 的字符串或 iostream 类，需将该类型及其相关字符类 Traits 作为一对参数传递给字符串或 iostream 模板，参数分别为 `charT` 和 `traits`。Traits::`char_type` 应与 CharT 相同。

- 4 本小节指定类模板 `char_traits<charT>` 及其四个显式特化 `char_traits<char>`、`char_traits<char16_t>`、`char_traits<char32_t>` 和 `char_traits<wchar_t>`，它们均出现在头文件 `<string>` 中并满足以下要求。

### 21.2.1 字符特性要求

- 1 在表 54 中，X 表示为字符容器类型 CharT 定义类型和函数的 Traits 类；c 和 d 表示类型 CharT 的值；p 和 q 表示类型 `const CharT*` 的值；s 表示类型 `CharT*` 的值；n、i 和 j 表示类型 `size_t` 的值；e 和 f 表示类型 `X::int_type` 的值；pos 表示类型 `X::pos_type` 的值；state 表示类型 `X::state_type` 的值；r 表示类型 CharT 的左值。对 Traits 的操作不得抛出异常。

表 54 — 字符特性要求

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- |
| X::char_type | charT | (在 21.2.2 中描述) | 编译时 |
| X::int_type | | (在 21.2.2 中描述) | 编译时 |
| X::off_type | | (在 21.2.2 中描述) | 编译时 |
| X::pos_type | | (在 21.2.2 中描述) | 编译时 |
| X::state_type | | (在 21.2.2 中描述) | 编译时 |
| X::eq(c,d) | bool | 返回：c 是否应被视为等于 d。 | 常数 |
| X::lt(c,d) | bool | 返回：c 是否应被视为小于 d。 | 常数 |
| X::compare(p,q,n) | int | 返回：如果对于 [0,n) 中的每个 i，X::eq(p[i],q[i]) 为 true，则为 0；否则，如果对于 [0,n) 中的某个 j，X::lt(p[j],q[j]) 为 true 且对于 [0,j) 中的每个 i，X::eq(p[i],q[i]) 为 true，则为负值；否则为正值。 | 线性 |
| X::length(p) | size_t | 返回：使 X::eq(p[i],charT()) 为 true 的最小 i。 | 线性 |
| X::find(p,n,c) | const X::char_type* | 返回：[p,p+n) 中使 X::eq(*q,c) 为 true 的最小 q，否则为零。 | 线性 |
| X::move(s,p,n) | X::char_type* | 对于 [0,n) 中的每个 i，执行 X::assign(s[i],p[i])。即使范围 [p,p+n) 和 [s,s+n) 重叠，也能正确复制。返回：s。 | 线性 |
| X::copy(s,p,n) | X::char_type* | 要求：p 不在 [s,s+n) 中。返回：s。对于 [0,n) 中的每个 i，执行 X::assign(s[i],p[i])。 | 线性 |
| X::assign(r,d) | (未使用) | 赋值 r=d。 | 常数 |
| X::assign(s,n,c) | X::char_type* | 对于 [0,n) 中的每个 i，执行 X::assign(s[i],c)。返回：s。 | 线性 |
| X::not_eof(e) | int_type | 返回：如果 X::eq_int_type(e,X::eof()) 为 false，则为 e；否则为使 X::eq_int_type(f,X::eof()) 为 false 的某个值 f。 | 常数 |
| X::to_char_type(e) | X::char_type | 返回：如果存在某个 c 使得 X::eq_int_type(e,X::to_int_type(c)) 为 true，则为 c；否则为某个未指定值。 | 常数 |
| X::to_int_type(c) | X::int_type | 返回：某个值 e，受 to_char_type 和 eq_int_type 定义的约束。 | 常数 |
| X::eq_int_type(e,f) | bool | 返回：对于所有 c 和 d，X::eq(c,d) 等于 X::eq_int_type(X::to_int_type(c), X::to_int_type(d))；否则，如果 e 和 f 都是 X::eof() 的副本，则为 true；否则，如果 e 和 f 中有一个是 X::eof() 的副本而另一个不是，则为 false；否则值未指定。 | 常数 |
| X::eof() | X::int_type | 返回：某个值 e，使得对于所有值 c，X::eq_int_type(e, X::to_int_type(c)) 为 false。 | 常数 |

- 2 类模板

template<class charT> struct char_traits;

应在头文件 `<string>` 中提供，作为显式特化的基础。

### 21.2.2 Traits 别名 [char.traits.typedefs]

```
using char_type = CHAR_T;
```

- 1 类型 char_type 用于引用在第 21.3 章和第 27 章中定义的库类实现中的字符容器类型。

```
using int_type = INT_T;
```

- 2 要求：对于某个字符容器类型 char_type，相关容器类型 INT_T 应为能够表示从相应 char_type 值转换的所有有效字符以及文件结束值 eof() 的类型或类。类型 int_type 表示一种可容纳文件结束的字符容器类型，用作 iostream 类成员函数的返回类型。224

```
using off_type = implementation-defined;
using pos_type = implementation-defined;
```

- 3 要求：off_type 和 pos_type 的要求分别在 27.2.2 和 27.3 中描述。

```
using state_type = STATE_T;
```

- 4 要求：state_type 应满足 CopyAssignable（表 26）、CopyConstructible（表 24）和 DefaultConstructible（表 22）类型的要求。

### 21.2.3 char_traits 特化 [char.traits.specializations]

224 如果 eof() 可以存储在 char_type 中，则某些 iostreams 操作可能会产生令人惊讶的结果。

