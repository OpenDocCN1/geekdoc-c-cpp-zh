

| 键 | 操作 | 计算 | 键 | 操作 | 计算 |
|---|---|---|---|---|---|
| add | + | 加法 | sub | - | 减法 |
| or | | 按位包含或 | xor | ^ | 按位异或 |
| and | & | 按位与 | | | |

返回：原子地，此处在效果生效前立即指向的值。

备注：对于有符号整数类型，算术运算定义为使用补码表示。没有未定义结果。

```
T operator op=(T operand) volatile noexcept;
T operator op=(T operand) noexcept;
```

效果：等效于：return fetch_key(operand) op operand;

## 32.6.3 针对指针的偏特化 [atomics.types.pointer]

```
namespace std {
	template <class T> struct atomic<T*> {
		using value_type = T*;
		using difference_type = ptrdiff_t;
		static constexpr bool is_always_lock_free = implementation-defined;
		bool is_lock_free() const volatile noexcept;
		bool is_lock_free() const noexcept;
		void store(T*, memory_order = memory_order_seq_cst) volatile noexcept;
		void store(T*, memory_order = memory_order_seq_cst) noexcept;
		T* load(memory_order = memory_order_seq_cst) const volatile noexcept;
		T* load(memory_order = memory_order_seq_cst) const noexcept;
		operator T*() const volatile noexcept;
		operator T*() const noexcept;
		T* exchange(T*, memory_order = memory_order_seq_cst) volatile noexcept;
		T* exchange(T*, memory_order = memory_order_seq_cst) noexcept;
		bool compare_exchange_weak(T*&, T*, memory_order, memory_order) volatile noexcept;
		bool compare_exchange_weak(T*&, T*, memory_order, memory_order) noexcept;
		bool compare_exchange_strong(T*&, T*, memory_order, memory_order) volatile noexcept;
		bool compare_exchange_strong(T*&, T*, memory_order, memory_order) noexcept;
		bool compare_exchange_weak(T*&, T*, memory_order = memory_order_seq_cst) volatile noexcept;
		bool compare_exchange_weak(T*&, T*, memory_order = memory_order_seq_cst) noexcept;
		bool compare_exchange_strong(T*&, T*, memory_order = memory_order_seq_cst) volatile noexcept;
		bool compare_exchange_strong(T*&, T*, memory_order = memory_order_seq_cst) noexcept;
		T* fetch_add(ptrdiff_t, memory_order = memory_order_seq_cst) volatile noexcept;
		T* fetch_add(ptrdiff_t, memory_order = memory_order_seq_cst) noexcept;
		T* fetch_sub(ptrdiff_t, memory_order = memory_order_seq_cst) volatile noexcept;
		T* fetch_sub(ptrdiff_t, memory_order = memory_order_seq_cst) noexcept;
	};

	atomic() noexcept = default;
	constexpr atomic(T*) noexcept;
	atomic(const atomic&) = delete;
	atomic& operator=(const atomic&) = delete;
	atomic& operator=(const atomic&) volatile = delete;
	T* operator=(T*) volatile noexcept;
	T* operator=(T*) noexcept;
	T* operator++(int) volatile noexcept;
	T* operator++(int) noexcept;
	T* operator--(int) volatile noexcept;
	T* operator--(int) noexcept;
	T* operator+=(int) volatile noexcept;
	T* operator-=(int) volatile noexcept;
	T* operator++() volatile noexcept;
	T* operator--() volatile noexcept;
	T* operator+=(ptrdiff_t) volatile noexcept;
	T* operator-=(ptrdiff_t) volatile noexcept;
	T* operator+=(ptrdiff_t) noexcept;
	T* operator-=(ptrdiff_t) noexcept;
};
```

- 针对指针的 atomic 类模板存在偏特化。此偏特化的特化都是标准布局结构体。它们各自都有一个平凡默认构造函数和平凡析构函数。

- 仅为与主模板不同的成员提供描述。

- 以下操作执行指针算术运算。键、运算符和计算的对应关系如下：

表 139 — 原子指针计算

| 键 | 操作 | 计算 | 键 | 操作 | 计算 |
|---|---|---|---|---|---|
| add | + | 加法 | sub | - | 减法 |

```
T* fetch_key(ptrdiff_t operand, memory_order order = memory_order_seq_cst) volatile noexcept;
T* fetch_key(ptrdiff_t operand, memory_order order = memory_order_seq_cst) noexcept;
```

- 要求：T 必须是对象类型，否则程序格式错误。[注：对 void* 或函数指针进行指针算术运算是格式错误的。——注结束]

- 效果：原子地将此处指向的值替换为对此处指向的值和给定操作数应用计算后的结果。内存根据 order 的值受到影响。这些操作是原子读-改-写操作（4.7）。

- 返回：原子地，此处在效果生效前立即指向的值。

- 备注：结果可能是未定义地址，但这些操作否则没有未定义行为。

```
T* operator op(ptrdiff_t operand) volatile noexcept;
T* operator op(ptrdiff_t operand) noexcept;
```

- 效果：等效于：return fetch_key(operand) op operand;

## 32.6.4 整数与对象指针共有的成员运算符 [atomics.types.memop]

```
T operator++(int) volatile noexcept;
T operator++(int) noexcept;
```

效果：等效于：return fetch_add(1);

```
T operator--(int) volatile noexcept;
T operator--(int) noexcept;
```

效果：等效于：return fetch_sub(1);

T operator++() volatile noexcept;
T operator++() noexcept;
- 效果：等效于：return fetch_add(1) + 1;

T operator--() volatile noexcept;
T operator--() noexcept;
- 效果：等效于：return fetch_sub(1) - 1;

## 32.7 非成员函数 [atomics.nonmembers]

- 名称与模式 atomic_f 或模式 atomic_f_explicit 匹配的非成员函数模板会调用成员函数 f，将第一个参数的值作为对象表达式，并按顺序将其余参数（如果有）的值作为成员函数调用的参数。对于类型为 atomic<T>::value_type* 的参数，其参数在传递给成员函数调用时会被解引用。如果不存在这样的成员函数，则程序格式错误。

```
template<class T>
void atomic_init(volatile atomic<T>* object, typename atomic<T>::value_type desired) noexcept;
template<class T>
void atomic_init(atomic<T>* object, typename atomic<T>::value_type desired) noexcept;
```

- 效果：非原子地用值 desired 初始化 *object。此函数仅应用于已默认构造的对象，且仅应用一次。[注：这些语义确保与 C 兼容。——注结束] [注：来自另一个线程的并发访问，即使通过原子操作，也构成数据竞争。——注结束]

- [注：非成员函数使程序员能够编写可作为 C 或 C++ 编译的代码，例如在共享头文件中。——注结束]

## 32.8 标志类型和操作 [atomics.flag]

```
namespace std {
struct atomic_flag {
bool test_and_set(memory_order = memory_order_seq_cst) volatile noexcept;
bool test_and_set(memory_order = memory_order_seq_cst) noexcept;
void clear(memory_order = memory_order_seq_cst) volatile noexcept;
void clear(memory_order = memory_order_seq_cst) noexcept;
};
atomic_flag() noexcept = default;
atomic_flag(const atomic_flag&) = delete;
atomic_flag& operator=(const atomic_flag&) = delete;
atomic_flag& operator=(const atomic_flag&) volatile = delete;
};
bool atomic_flag_test_and_set(volatile atomic_flag*) noexcept;
bool atomic_flag_test_and_set(atomic_flag*) noexcept;
bool atomic_flag_test_and_set_explicit(volatile atomic_flag*, memory_order) noexcept;
bool atomic_flag_test_and_set_explicit(atomic_flag*, memory_order) noexcept;
void atomic_flag_clear(volatile atomic_flag*) noexcept;
void atomic_flag_clear(atomic_flag*) noexcept;
void atomic_flag_clear_explicit(volatile atomic_flag*, memory_order) noexcept;
void atomic_flag_clear_explicit(atomic_flag*, memory_order) noexcept;
#define ATOMIC_FLAG_INIT see below
}
```

- atomic_flag 类型提供经典的测试并设置功能。它有两种状态：设置和清除。

对类型为 atomic_flag 的对象的操作应当是无锁的。[注：因此这些操作也应当是无地址的。——注结束]

atomic_flag 类型是标准布局结构体。它有一个平凡默认构造函数和平凡析构函数。

宏 ATOMIC_FLAG_INIT 应当以这样的方式定义：它可用于将类型为 atomic_flag 的对象初始化为清除状态。该宏可用于以下形式：

```
atomic_flag guard = ATOMIC_FLAG_INIT;
```

未指定该宏是否可用于其他初始化上下文。对于完整静态存储期对象，该初始化应为静态初始化。除非使用 ATOMIC_FLAG_INIT 进行初始化，否则未指定 atomic_flag 对象的初始状态是设置还是清除。

```
bool atomic_flag_test_and_set(volatile atomic_flag* object) noexcept;
bool atomic_flag_test_and_set(atomic_flag* object) noexcept;
bool atomic_flag_test_and_set_explicit(volatile atomic_flag* object, memory_order order) noexcept;
bool atomic_flag_test_and_set_explicit(atomic_flag* object, memory_order order) noexcept;
bool atomic_flag_test_and_set(memory_order order = memory_order_seq_cst) volatile noexcept;
bool atomic_flag_test_and_set(memory_order order = memory_order_seq_cst) noexcept;
```

效果：原子地将 object 或 this 指向的值设置为 true。内存根据 order 的值受到影响。这些操作是原子读-改-写操作（4.7）。

返回：原子地，效果生效前对象的值。

```
void atomic_flag_clear(volatile atomic_flag* object) noexcept;
void atomic_flag_clear(atomic_flag* object) noexcept;
void atomic_flag_clear_explicit(volatile atomic_flag* object, memory_order order) noexcept;
void atomic_flag_clear_explicit(atomic_flag* object, memory_order order) noexcept;
void atomic_flag_clear(memory_order order = memory_order_seq_cst) volatile noexcept;
void atomic_flag_clear(memory_order order = memory_order_seq_cst) noexcept;
```

要求：order 参数不得为 memory_order_consume、memory_order_acquire 或 memory_order_acq_rel。

效果：原子地将 object 或 this 指向的值设置为 false。内存根据 order 的值受到影响。

## 32.9 栅栏 [atomics.fences]

本节介绍一种称为栅栏的同步原语。栅栏可以具有获取语义、释放语义或两者兼具。具有获取语义的栅栏称为获取栅栏。具有释放语义的栅栏称为释放栅栏。

释放栅栏 A 与获取栅栏 B 同步，当且仅当存在原子操作 X 和 Y，两者都对某个原子对象 M 进行操作，且 A 在 X 之前排序，X 修改 M，Y 在 B 之前排序，并且 B 读取 X 写入的值或 X 如果是释放操作所应当领导的假设性释放序列中任何副作用写入的值。

释放栅栏 A 与对原子对象 M 执行获取操作的原子操作 B 同步，当且仅当存在原子操作 X，使得 A 在 X 之前排序，X 修改 M，并且 B 读取 X 写入的值或 X 如果是释放操作所应当领导的假设性释放序列中任何副作用写入的值。

对原子对象 M 执行释放操作的原子操作 A 与获取栅栏 B 同步，当且仅当存在 M 上的某个原子操作 X，使得 X 在 B 之前排序，并且读取 A 写入的值或由 A 领导的释放序列中任何副作用写入的值。

