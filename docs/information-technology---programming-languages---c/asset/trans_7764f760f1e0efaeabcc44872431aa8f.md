

```
function& operator=(const function&);
function& operator=(function&&);
function& operator=(nullptr_t);
template<class F> function& operator=(F&);
template<class F> function& operator=(reference_wrapper<F>) noexcept;

~function();

// 20.8.11.2.2, function modifiers:
void swap(function&) noexcept;
template<class F, class A> void assign(F&, const A&);

// 20.8.11.2.3, function capacity:
explicit operator bool() const noexcept;

// 20.8.11.2.4, function invocation:
R operator()(ArgTypes...) const;

// 20.8.11.2.5, function target access:
const std::type_info& target_type() const noexcept;
template <typename T> T* target() noexcept;
template <typename T> const T* target() const noexcept;

};

// 20.8.11.2.6, Null pointer comparisons:
template<class R, class... ArgTypes>
bool operator==(const function<R(ArgTypes...)>&, nullptr_t) noexcept;

template <class R, class... ArgTypes>
bool operator==(nullptr_t, const function<R(ArgTypes...)>&) noexcept;

template <class R, class... ArgTypes>
bool operator!=(const function<R(ArgTypes...)>&, nullptr_t) noexcept;

template <class R, class... ArgTypes>
bool operator!=(nullptr_t, const function<R(ArgTypes...)>&) noexcept;

// 20.8.11.2.7, specialized algorithms:
template <class R, class... ArgTypes>
void swap(function<R(ArgTypes...)>&, function<R(ArgTypes...)>&);

template<class R, class... ArgTypes, class Alloc>
struct uses_allocator<function<R(ArgTypes...)>, Alloc>
: true_type { };
}
```

1 function 类模板提供多态包装器，概括了函数指针的概念。包装器可以存储、复制和调用任意可调用对象（20.8.1），给定调用签名（20.8.1），从而使函数成为头等对象。

2 如果类型 F 的可调用对象 f 对于参数类型 ArgTypes 和返回类型 R 是可调用的，当表达式 INVOKE(f, declval<ArgTypes>()..., R) 被视为未求值操作数（第 5 章）且格式正确时（20.8.2），则称其为可调用的。

§ 20.8.11.2

function 类模板是一个调用包装器（20.8.1），其调用签名（20.8.1）为 R(ArgTypes...)。

## 20.8.11.2.1 function 构造/复制/销毁 [func.wrap.func.con]

当任何以 allocator_arg_t 类型作为第一个参数的 function 构造函数被调用时，第二个参数应具有符合 Allocator 要求（表 17.6.3.5）的类型。如有必要，分配器参数的副本用于为构造的 function 对象的内部数据结构分配内存。

```
function() noexcept;
template <class A> function(allocator_arg_t, const A& a) noexcept;
```

后置条件：!*this。

```
function(nullptr_t) noexcept;
template <class A> function(allocator_arg_t, const A& a, nullptr_t) noexcept;
```

后置条件：!*this。

```
function(const function& f);
template <class A> function(allocator_arg_t, const A& a, const function& f);
```

后置条件：如果 !f，则 !*this；否则，*this 指向 f.target() 的副本。

抛出：如果 f 的目标是通过 reference_wrapper 传递的可调用对象或函数指针，则不得抛出异常。否则，可能抛出 bad_alloc 或存储可调用对象的复制构造函数抛出的任何异常。[注：鼓励实现避免为小型可调用对象使用动态分配内存，例如，当 f 的目标是仅持有对象指针或引用以及成员函数指针的对象时。——注结束]

```
function(function&& f);
template <class A> function(allocator_arg_t, const A& a, function&& f);
```

效果：如果 !f，*this 没有目标；否则，将 f 的目标移动构造到 *this 的目标中，使 f 处于具有未指定值的有效状态。

```
template<class F> function(F f);
template <class F, class A> function(allocator_arg_t, const A& a, F f);
```

要求：F 必须是可复构的。f 必须对于参数类型 ArgTypes 和返回类型 R 是可调用的（20.8.11.2）。A 的复制构造函数和析构函数不得抛出异常。

后置条件：如果满足以下任一条件，则 *this：

- f 是 NULL 函数指针。
- f 是 NULL 成员指针。
- F 是 function 类模板的实例，且 !f

否则，*this 指向使用 std::move(f) 初始化的 f 的副本。[注：鼓励实现避免为小型可调用对象使用动态分配内存，例如，当 f 的目标是仅持有对象指针或引用以及成员函数指针的对象时。——注结束]

抛出：当 f 是函数指针或某个 T 的 reference_wrapper<T> 时，不得抛出异常。否则，可能抛出 bad_alloc 或 F 的复制或移动构造函数抛出的任何异常。

```
function& operator=(const function& f);
```

效果：function(f).swap(*this)；
返回：*this

```
function& operator=(function&& f);
```

效果：用 f 的目标替换 *this 的目标。
返回：*this

```
function& operator=(nullptr_t);
```

效果：如果 *this != NULL，销毁 this 的目标。
后置条件：!(*this)。
返回：*this

```
template<class F> function& operator=(F&& f);
```

效果：function(std::forward<F>(f)).swap(*this)；
返回：*this

```
template<class F> function& operator=(reference_wrapper<F> f) noexcept;
```

效果：function(f).swap(*this)；
返回：*this

## 20.8.11.2.2 function 修改器 [func.wrap.func.mod]

```
void swap(function& other) noexcept;
```

效果：交换 *this 和 other 的目标。

```
template<class F, class A>
void assign(F& f, const A& a);
```

效果：function(allocator_arg, a, std::forward<F>(f)).swap(*this)

## 20.8.11.2.3 function 容量 [func.wrap.func.cap]

```
explicit operator bool() const noexcept;
```

返回：如果 *this 有目标，则为 true；否则为 false。

## 20.8.11.2.4 function 调用 [func.wrap.func.inv]

```
R operator()(ArgTypes... args) const
```

效果：INVOKE(f, std::forward<ArgTypes>(args)..., R)（20.8.2），其中 f 是 *this 的目标对象（20.8.1）。

返回：如果 R 为 void，则无返回值；否则返回 INVOKE(f, std::forward<ArgTypes>(args)..., R) 的返回值。

§ 20.8.11.2.4

3 抛出：如果 !*this，则抛出 bad_function_call；否则，抛出包装可调用对象抛出的任何异常。

## 20.8.11.2.5 function 目标访问 [func.wrap.func.targ]

```
const std::type_info& target_type() const noexcept;
```

1 返回：如果 *this 具有类型 T 的目标，则为 typeid(T)；否则为 typeid(void)。

```
template<typename T> T* target() noexcept;
template<typename T> const T* target() const noexcept;
```

2 要求：T 必须是对于参数类型 ArgTypes 和返回类型 R 可调用的类型（20.8.11.2）。

3 返回：如果 target_type() == typeid(T)，则指向存储的 function 目标的指针；否则为空指针。

## 20.8.11.2.6 空指针比较运算符 [func.wrap.func.nullptr]

```
template <class R, class... ArgTypes> bool operator==(const function<R(ArgTypes...)>& f, nullptr_t) noexcept;
template <class R, class... ArgTypes> bool operator==(nullptr_t, const function<R(ArgTypes...)>& f) noexcept;
```

1 返回：!f。

```
template <class R, class... ArgTypes> bool operator!=(const function<R(ArgTypes...)>& f, nullptr_t) noexcept;
template <class R, class... ArgTypes> bool operator!=(nullptr_t, const function<R(ArgTypes...)>& f) noexcept;
```

2 返回：(bool) f。

## 20.8.11.2.7 专用算法 [func.wrap.func.alg]

```
template<class R, class... ArgTypes> void swap(function<R(ArgTypes...)>& f1, function<R(ArgTypes...)>& f2);
```

1 效果：f1.swap(f2)；

## 20.8.12 类模板 hash [unord.hash]

1 第 23.5 节定义的无序关联容器使用类模板 hash 的特化作为默认哈希函数。对于所有存在 hash<Key> 特化的对象类型 Key，实例化 hash<Key> 应：

- 满足 Hash 要求（17.6.3.4），Key 作为函数调用参数类型，DefaultConstructible 要求（表 19），CopyAssignable 要求（表 23）。
- 对于左值可交换（17.6.3.2），
- 提供两个嵌套类型 result_type 和 argument_type，它们分别是 size_t 和 Key 的同义词，
- 满足如果 k1 == k2 为真，则 h(k1) == h(k2) 也为真的要求，其中 h 是 hash<Key> 类型的对象，k1 和 k2 是 Key 类型的对象；

§ 20.8.12

