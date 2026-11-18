

并且仅当 FD 或任何类型 TDi 的相应构造函数抛出异常时。

4 抛出：除非构造 fd 或 tdi 的某个值时抛出异常，否则不抛出。

5 备注：返回类型应满足 MoveConstructible 的要求。如果 FD 和 TDi 均满足 CopyConstructible 的要求，则返回类型应满足 CopyConstructible 的要求。[ 注意：这意味着 FD 和 TDi 均为 MoveConstructible。—— 结束注意 ]

```
template<class R, class F, class... BoundArgs>
unspecified bind(F&& f, BoundArgs&&... boundArgs);
```

6 要求：is_constructible_v<FD, FP> 应为 true。对于 BoundArgs 中的每个 Ti，is_constructible_v<TDi, Ti> 应为 true。INVOKE(fd, w1, w2, ..., wN) 对于某些值 w1, w2, ..., wN 应为有效表达式，其中 N 的值为 sizeof...(boundArgs)。如下指定的调用包装器 g 的 cv 限定符 cv 不应为 volatile 或 const volatile。

7 返回：一个转发调用包装器 g（23.14.3）。g(u1, u2, ..., uM) 的效果应为 INVOKE(fd, std::forward<V1>(v1), std::forward<V2>(v2), ..., std::forward<VN>(vN))，其中绑定参数 v1, v2, ..., vN 的值和类型按如下指定确定。转发调用包装器的拷贝构造函数和移动构造函数应当当且仅当 FD 或任何类型 TDi 的相应构造函数抛出异常时抛出异常。

8 抛出：除非构造 fd 或 tdi 的某个值时抛出异常，否则不抛出。

9 备注：返回类型应满足 MoveConstructible 的要求。如果 FD 和 TDi 均满足 CopyConstructible 的要求，则返回类型应满足 CopyConstructible 的要求。[ 注意：这意味着 FD 和 TDi 均为 MoveConstructible。—— 结束注意 ]

10 绑定参数 v1, v2, ..., vN 的值及其对应的类型 V1, V2, ..., VN 取决于来自 bind 调用的类型 TDi 以及调用包装器 g 的 cv 限定符 cv，具体如下：

- (10.1) — 如果 TDi 是 reference_wrapper<T>，则参数为 tdi.get()，其类型 Vi 为 T&；
- (10.2) — 如果 is_bind_expression_v<TDi> 的值为 true，则参数为 tdi(std::forward<Uj>(uj)...)，其类型 Vi 为 invoke_result_t<TDi, cv &, Uj...>&&；
- (10.3) — 如果 is_placeholder_v<TDi> 的值 j 不为零，则参数为 std::forward<Uj>(uj)，其类型 Vi 为 Uj&&；
- (10.4) — 否则，值为 tdi，其类型 Vi 为 TDi cv &。

## 23.14.11.4 占位符 [func.bind.place]

```
namespace std {
namespace placeholders {
// M is the implementation-defined number of placeholders
see below _1;
see below _2;
.
.
.
see below _M;
}
```

1 所有占位符类型应为 DefaultConstructible 和 CopyConstructible，且其默认构造函数和拷贝/移动构造函数不应抛出异常。占位符类型是否为 CopyAssignable 由实现定义。可拷贝赋值的占位符的拷贝赋值运算符不应抛出异常。

占位符应定义为：

```
inline constexpr unspecified _T{};
```

如果不是，则应声明为：

```
extern unspecified _1;
```

## 23.14.12 函数模板 mem_fn

```
template<class R, class T> unspecified mem_fn(R T::* pm) noexcept;
```

- 1 返回：一个简单调用包装器（23.14.2）fn，使得表达式 fn(t, a2, ..., aN) 等效于 INVOKE(pm, t, a2, ..., aN)（23.14.3）。

## 23.14.13 多态函数包装器

- 1 本小节描述一个封装任意可调用对象的多态包装器类。

### 23.14.13.1 类 bad_function_call

- 1 当函数包装器对象没有目标时，function::operator()（23.14.13.2.4）会抛出类型为 bad_function_call 的异常。

```
namespace std {
class bad_function_call : public exception {
public:
// 23.14.13.1.1, constructor
bad_function_call() noexcept;
};
}
```

### 23.14.13.1.1 bad_function_call 构造函数

```
bad_function_call() noexcept;
```

- 1 效果：构造一个 bad_function_call 对象。

- 2 后条件：what() 返回一个实现定义的 NTBS。

### 23.14.13.2 类模板 function

```
namespace std {
template<class> class function; // not defined
template<class R, class... ArgTypes>
class function<R(ArgTypes...)> {
public:
using result_type = R;
// 23.14.13.2.1, construct/copy/destroy:
function() noexcept;
function(nullptr_t) noexcept;
function(const function&);
function(function&&);
template<class F> function(F);
function& operator=(const function&);
function& operator=(function&&);
function& operator=(nullptr_t) noexcept;
template<class F> function& operator=(F&);
template<class F> function& operator=(reference_wrapper<F>) noexcept;
~function();

// 23.14.13.2.2, function modifiers
void swap(function&) noexcept;

// 23.14.13.2.3, function capacity
explicit operator bool() const noexcept;

// 23.14.13.2.4, function invocation
R operator()(ArgTypes...) const;

// 23.14.13.2.5, function target access
const type_info& target_type() const noexcept;
template<class T> T* target() noexcept;
template<class T> const T* target() const noexcept;
};

template<class R, class... ArgTypes>
function(R(*)(ArgTypes...)) -> function<R(ArgTypes...)>;

template<class F> function(F) -> function<see below>;

// 23.14.13.2.6, Null pointer comparisons
template<class R, class... ArgTypes>
bool operator==(const function<R(ArgTypes...)>&, nullptr_t) noexcept;

template <class R, class... ArgTypes>
bool operator==(nullptr_t, const function<R(ArgTypes...)>&) noexcept;

template <class R, class... ArgTypes>
bool operator!=(const function<R(ArgTypes...)>&, nullptr_t) noexcept;

template <class R, class... ArgTypes>
bool operator!=(nullptr_t, const function<R(ArgTypes...)>&) noexcept;

// 23.14.13.2.7, specialized algorithms
template<class R, class... ArgTypes>
void swap(function<R(ArgTypes...)>&, function<R(ArgTypes...)>&) noexcept;
}
```

1 function 类模板提供多态包装器，概括了函数指针的概念。包装器可以存储、拷贝和调用任意可调用对象（23.14.2），给定一个调用签名（23.14.2），从而允许函数作为一等公民对象。

2 可调用类型（23.14.2）F 对于参数类型 ArgTypes 和返回类型 R 是 Lvalue-Callable 的，当且仅当表达式 INVOKE<decltype<declval<F>&>(), declval<ArgTypes>()...>（作为未求值操作数，见第 8 章）格式正确（23.14.3）。

3 function 类模板是一个调用包装器（23.14.2），其调用签名（23.14.2）为 R(ArgTypes...)。

4 [注意：function 的推导指南推导出的类型可能在本国际标准的未来版本中更改。—— 结束注意]

### 23.14.13.2.1 function 构造/拷贝/销毁 [func.wrap.func.con]

```
function() noexcept;
```

1 后条件：!*this。

```
function(nullptr_t) noexcept;
```

后条件：!*this。

```
function(const function& f);
```

后条件：如果 !f，则 !*this；否则，*this 以 f.target() 的副本作为目标。

抛出：如果 f 的目标是 reference_wrapper 的特化或函数指针，则不应抛出异常。否则，可能抛出 bad_alloc 或存储可调用对象的拷贝构造函数抛出的任何异常。[注意：实现应避免为小型可调用对象使用动态分配的内存，例如，当 f 的目标是仅持有对象或成员函数指针的指针或引用的对象时。—— 结束注意]

```
function(function&& f);
```

后条件：如果 !f，*this 没有目标；否则，*this 的目标等效于构造前 f 的目标，且 f 处于具有未指定值的有效状态。

抛出：如果 f 的目标是 reference_wrapper 的特化或函数指针，则不应抛出异常。否则，可能抛出 bad_alloc 或存储可调用对象的拷贝或移动构造函数抛出的任何异常。[注意：实现应避免为小型可调用对象使用动态分配的内存，例如，当 f 的目标是仅持有对象的指针或引用以及成员函数指针的对象时。—— 结束注意]

```
template<class F> function(F f);
```

要求：F 应为 CopyConstructible。

备注：除非 F 对于参数类型 ArgTypes... 和返回类型 R 是 Lvalue-Callable（23.14.13.2），否则此构造函数模板不应参与重载决议。

后条件：如果以下任一情况成立，则 !*this：

- — f 是空指针值。
- — f 是空成员指针值。
- — F 是 function 类模板的实例，且 !f。

否则，*this 以使用 std::move(f) 初始化的 f 的副本作为目标。[注意：实现应避免为小型可调用对象使用动态分配的内存，例如，当 f 是仅持有对象的指针或引用以及成员函数指针的对象时。—— 结束注意]

抛出：当 f 是函数指针或某个 T 的 reference_wrapper<T> 时，不应抛出异常。否则，可能抛出 bad_alloc 或 F 的拷贝或移动构造函数抛出的任何异常。

```
template<class F> function(F) -> function<see below>;
```

备注：此推导指南仅在 &F::operator() 作为未求值操作数时格式正确时才参与重载决策。在这种情况下，如果 decltype(&F::operator()) 为类类型 G 的形式 R(G::*)(A ...) cv & noexcept_opt，则推导出的类型为 function<R(A...)>。

[示例：{
void f() {
int i(5);
function g = [&](double) { return i; }; // 推导 function<int(double)>
}
— 结束示例]

