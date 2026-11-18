

— resource_unavailable_try_again — 如果 policy 是 launch::async 且系统无法启动新线程。

8 Remarks: 如果 decay<F>::type 是 std::launch，则第一个签名不参与重载决策。

9 [Example:

```
int work1(int value);
int work2(int value);
int work(int value) {
  auto handle = std::async([]{ return work2(value); });
  int tmp = work1(value);
  return tmp + handle.get(); // #1
}
```

[Note: 第 1 行可能不会导致并发，因为 async 调用使用默认策略，该策略可能使用 launch::deferred，在这种情况下，lambda 可能直到 get() 调用时才会被调用；在这种情况下，work1 和 work2 在同一线程上调用且没有并发。—— 结束注] — 结束示例]

## 30.6.9 类模板 packaged_task [futures.task]

1 类模板 packaged_task 定义了一种类型，用于包装函数或可调用对象，以便在调用该函数或可调用对象时，其返回值存储在 future 中。

2 当 packaged_task 对象被调用时，其存储的任务被调用，结果（无论是正常结果还是异常）存储在共享状态中。任何共享该共享状态的 future 随后都将能够访问存储的结果。

```
namespace std {
template<class>
class packaged_task; // undefined

template<class R, class... ArgTypes>
class packaged_task<R(ArgTypes...)> {
public:
  // construction and destruction
  packaged_task() noexcept;
  template<class F>
  explicit packaged_task(F&& f);
  template<class F, class Allocator>
  explicit packaged_task(allocator_arg_t, const Allocator& a, F&& f);
  ~packaged_task();

  // no copy
  packaged_task(packaged_task&) = delete;
  packaged_task& operator=(packaged_task&) = delete;

  // move support
  packaged_task(packaged_task&& rhs) noexcept;
  packaged_task& operator=(packaged_task&& rhs) noexcept;
  void swap(packaged_task& other) noexcept;

  bool valid() const noexcept;

  // result retrieval
  future<R> get_future();
};

// execution
void operator()(ArgTypes... );
void make_ready_at_thread_exit(ArgTypes...);
void reset();
};
template <class R, class... ArgTypes>
void swap(packaged_task<R(ArgTypes...)>& x, packaged_task<R(ArgTypes...)>& y) noexcept;
template <class R, class Alloc>
struct uses_allocator<packaged_task<R>, Alloc>;
}
```

§ 30.6.9

### 30.6.9.1 packaged_task 成员函数

- 1. `packaged_task() noexcept;`
  效果：构造一个没有共享状态且没有存储任务的 packaged_task 对象。

- 2. `template <class F>
   packaged_task(F&& f);
   template <class F, class Allocator>
   explicit packaged_task(allocator_arg_t, const Allocator& a, F&& f);`
  要求：INVOKE(f, t1, t2, ..., tN, R)，其中 t1, t2, ..., tN 是 ArgTypes... 中对应类型的值，应为有效表达式。调用 f 的副本应与调用 f 具有相同的行为。

- 3. 效果：构造一个带有共享状态的新 packaged_task 对象，并使用 std::forward<F>(f) 初始化对象的存储任务。接受 Allocator 参数的构造函数使用它来分配存储内部数据结构所需的内存。

- 4. 抛出：f 的拷贝或移动构造函数抛出的任何异常，或者如果无法为内部数据结构分配内存，则抛出 std::bad_alloc。

- 5. `packaged_task(packaged_task&& rhs) noexcept;`
  效果：构造一个新的 packaged_task 对象，并将 rhs 的共享状态所有权转移给 *this，使 rhs 不再具有共享状态。将存储的任务从 rhs 移动到 *this。

- 6. 后置条件：rhs 没有共享状态。

- 7. `packaged_task& operator=(packaged_task&& rhs) noexcept;`
  效果：— 释放任何共享状态（30.6.4）。— packaged_task(std::move(rhs)).swap(*this)。

- 8. `~packaged_task();`
  效果：放弃任何共享状态。（30.6.4）。

- 9. `void swap(packaged_task other) noexcept;`
  效果：交换 *this 和 other 的共享状态和存储任务。

- 10. 后置条件：*this 具有调用 swap 之前 other 所具有的相同共享状态和存储任务（如果有）。other 具有调用 swap 之前 *this 所具有的相同共享状态和存储任务（如果有）。

§ 30.6.9.1

```
bool valid() const noexcept;
```

返回：仅当 *this 具有共享状态时为 true。

```
future<R> get_future();
```

返回：一个与 *this 共享相同共享状态的 future 对象。

抛出：如果发生错误，则抛出 future_error 对象。

# 错误条件：

- future_already_retrieved 如果在与 *this 具有相同共享状态的 packaged_task 对象上已经调用过 get_future。

- no_state 如果 *this 没有共享状态。

```
void operator()(ArgTypes... args);
```

效果：INVOKE(f, t1, t2, ..., tN, R)，其中 f 是 *this 的存储任务，t1, t2, ..., tN 是 args.... 中的值。如果任务正常返回，则返回值作为异步结果存储在 *this 的共享状态中，否则存储任务抛出的异常。*this 的共享状态变为就绪，任何在等待 *this 的共享状态变为就绪的函数中阻塞的线程都将被取消阻塞。

抛出：如果没有共享状态或存储任务已被调用，则抛出 future_error 异常对象。

# 错误条件：

- promise_already_satisfied 如果存储任务已被调用。

- no_state 如果 *this 没有共享状态。

同步：对 operator() 的成功调用与（1.10）对共享 *this 的共享状态的 future 或 shared_future 对象的任何成员函数的调用同步。存储任务的调用完成以及将结果（无论是正常还是异常）存储到共享状态中，与（1.10）检测到状态设置为就绪的任何成员函数的成功返回同步。[注：operator() 通过共享状态与其他函数同步和串行化。—— 结束注]

```
void make_ready_at_thread_exit(ArgTypes... args);
```

效果：INVOKE(f, t1, t2, ..., tN, R)，其中 f 是存储任务，t1, t2, ..., tN 是 args.... 中的值。如果任务正常返回，则返回值作为异步结果存储在 *this 的共享状态中，否则存储任务抛出的异常。在任一情况下，这都应在不立即使该状态就绪（30.6.4）的情况下完成。安排在当前线程退出时使共享状态就绪，此时与当前线程关联的所有线程存储期对象都已被销毁。

抛出：如果发生错误条件，则抛出 future_error。

# 错误条件：

- promise_already_satisfied 如果存储任务已被调用。

- no_state 如果 *this 没有共享状态。

```
void reset();
```

效果：仿佛执行 *this = packaged_task(std::move(f))，其中 f 是 *this 中存储的任务。[注：这为 *this 构造一个新的共享状态。旧状态被放弃（30.6.4）。—— 结束注]

抛出：

- bad_alloc 如果无法为新的共享状态分配内存。
- 共享状态中存储的任务的移动构造函数抛出的任何异常。
- future_error 如果 *this 没有共享状态，则带有 no_state 错误条件。

### 30.6.9.2 packaged_task 全局函数

```
template <class R, class... ArgTypes>
void swap(packaged_task<R(ArgTypes...)>& x, packaged_task<R(ArgTypes...)>& y) noexcept;
```

效果：x.swap(y)

```
template <class R, class Alloc>
struct uses_allocator<packaged_task<R>, Alloc>
    : true_type { };
```

要求：Alloc 应为一个 Allocator（17.6.3.5）。

## 附录 A（信息性）语法摘要 [gram]

1 此 C++ 语法摘要旨在帮助理解。它不是对语言的精确说明。特别是，此处描述的语法接受有效 C++ 构造的超集。必须应用消歧规则（6.8、7.1、10.2）来区分表达式和声明。此外，必须使用访问控制、歧义和类型规则来剔除语法上有效但无意义的构造。

### A.1 关键字 [gram.key]

1 新的上下文相关关键字通过 typedef（7.1.3）、namespace（7.3.1）、class（第 9 章）、enumeration（7.2）和 template（第 14 章）声明引入程序中。

- typedef-name:
  identifier
- namespace-name:
  - original-namespace-name
  - namespace-alias
- original-namespace-name:
  identifier
- namespace-alias:
  identifier
- class-name:
  identifier
  simple-template-id
- enum-name:
  identifier
- template-name:
  identifier

请注意，命名类的 typedef-name 也是 class-name（9.1）。

### A.2 词法约定 [gram.lex]

- hex-quad:
  hexadecimal-digit hexadecimal-digit hexadecimal-digit hexadecimal-digit
- universal-character-name:
  \u hex-quad
  \U hex-quad hex-quad

