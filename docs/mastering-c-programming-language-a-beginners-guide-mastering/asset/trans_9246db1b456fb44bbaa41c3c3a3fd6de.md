

```cpp
std::suspend_always yield_value(unsigned value) {
    value_ = value;
    return {};
}
void return_void() {}
};
```

```cpp
std::coroutine_handle<promise_type>
h_;
};
```

```cpp
ReturnObject6
Counter6()
{
    for (unsigned c = 0; c < 3; ++c)
        co_yield c;
    // falling off end of function =>
    promise.return_void();
    // co_return value => promise.return_value(val);
}
```

```cpp
void
main6()
{
    auto a = counter6().a_;
    auto &promise = a.promise();
    while (!a.done())
        std::cout << "counter6: " << promise.value_ << std::endl;
    a();
    a.destroy();
}
```

关于 co_return 有几点需要牢记。在之前的示例中，我们的 promise 对象上没有 return_void() 函数。只要我们没有使用 co_return，这没问题。如果我们使用 co_return 但没有适当的 return_void 或 return_value 方法，将会发生关于缺失函数的编译错误。好消息是，情况正是如此。坏消息是，如果我们从函数末尾“掉出”且 promise 类型没有 return_void 方法，我们将会遇到未定义行为。我们将在后文中详细讨论这一点，但可以肯定地说，未定义行为非常糟糕——就像 use-after-free 或 array-bounds-overflow 一样糟糕。所以要小心，不要从没有 return_void 函数的 promise 对象的协程末尾“掉出”！

关于 co_return 还需要注意的一点是，promise_type::return_void() 和 promise_type::return_value(v) 的返回类型为 void，它们不返回可等待对象。这很可能是出于标准化返回值和异常处理的考虑。尽管如此，协程末尾该做什么的困境依然存在。

编译器是否应该对协程状态做最后一次更改并暂停协程，以至于 main 函数中的代码即使在求值 co_return 之后仍能访问 promise 对象并合理地使用 coroutine_handle？从协程返回（这种对 coroutine_handle::destroy() 的隐式调用）难道不应该删除协程状态吗？

promise 类型上的 final_suspend 函数回答了这个问题。根据 C++ 规范，

```cpp
{
    promise_type promise(constructor_args);
    try
    {
        co_await promise.initial_suspend();
        function-body
    }
    catch (...)
    {
        if (!initial_await_resume_called)
            throw;
        promise.unhandled_exception();
        final_suspend:
        co_await promise.final_suspend();
    }
}
```

当协程返回时，我们会隐式地 co_await promise.final_suspend() 的结果。如果 final_suspend 确实暂停了协程，协程状态将最后一次发生变化。它将保持有效，协程外部的代码将负责通过在协程句柄上执行 destroy() 函数来释放协程对象。如果 final_suspend 未能暂停协程，协程状态将被自动删除。

如果我们永远不会再触碰协程状态（也许是因为协程在 co_return 之前只是更新了一个全局变量和/或释放了一个信号量，而这正是我们关心的全部），那么就没有理由为最后一次状态保存付费，并担心手动释放协程状态，以便 final_suspend() 返回 std::suspend_never。如果我们需要在协程返回后访问协程句柄或 promise 对象，我们需要使用 final_suspend()，它返回 std::suspend_always。

## 生成器是什么？

### 泛型生成器

如果我们想要开发一个泛型生成器返回对象类型以使他人能够编写协程，处理异常最有帮助的方式是在调用生成器的主例程中重新抛出它们。Unhandled_exception() 可以通过使用 std::current_exception 获取 std::exception_ptr 来实现这一点，然后将其放入 promise 对象中。当这个异常指针非 NULL 时，生成器利用 std::rethrow_exception 在主函数中传播异常。

另一个关键问题是，到目前为止，我们的协程在被调用时就会立即计算初始值（0），这发生在第一个 co_await 之前，因此也发生在返回对象构建之前。我们可能希望等到第一次协程暂停之后再计算第一个值，原因有二。首先，当计算值耗时较长时，如果协程永远不会重新启动（也许是因为另一个协程出错），最好是存储工作。其次，因为协程句柄必须显式销毁，如果协程在第一次被暂停之前抛出异常，事情可能会变得复杂。

### 示例：

```cpp
void
g()
{
    std::vector<std::coroutine_handle<>>
    coros =
    {
        mkCoroutineA(), mkCoroutineB()
    };
    try {
        for (int c = 0; c < 3; ++c)
            for (auto &coro : coros)
                if (!coro.done())
                    coro();
    }
    catch (...) {
        for (auto &coro : coros)
            coro.destroy();
        throw;
    }
    for (auto &coro : coros)
        coro.destroy();
}
```

假设 mkCoroutineA() 提供一个协程句柄，而 mkCoroutineB() 在其第一个 co_await 之前抛出一个错误，如上述示例所示。在这种情况下，由 mkCoroutineA() 生成的协程将永远不会被删除。我们可以重新排列代码，将 mkCoroutineB 封装在其自己的 try-catch 块中，但当生成许多协程时，这会迅速变得复杂。

为了解决这些问题，函数 promise_type::initial_suspend() 可以返回 std::suspend_always，导致 mkCoroutineB 在进入时立即停止，在协程中的任何代码运行之前。在

下面的示例生成器中，我们使用这种方法。这意味着在从我们的生成器返回第一个值之前，必须重新启动协程。

那么，这里是我们的通用生成器。生成类型 D 的生成器必须返回一个 Generator<D>。主函数检查 Generator 是否还有输出值，然后使用 operator() 获取下一个值。

### 示例：

```cpp
template<typename D>
struct Generator {
struct promise_type;
using handle_type =
    std::coroutine_handle<promise_type>;

struct promise_type {
    D value;
    std::exception_ptr exception_;

    Generator get_return_object() {
        return Generator(handle_type::from_promise(*this));
    }
    std::suspend_always initial_suspend() { return {}; }
    std::suspend_always final_suspend()
    noexcept { return {}; }
    void unhandled_exception() {
        exception_ = std::current_exception();
    }
    template<std::convertible_to<D> From>
    std::suspend_always yield_value(From &&from) {
        value = std::forward<From>(from);
        return {};
    }
    void return_void() {}
};

handle_type a_;
Generator(handle_type a) : a_(a) {}
~Generator() { a_.destroy(); }
explicit operator bool() {
    fill();
    return !a_.done();
}
D operator()() {
    fill();
    full_ = false;
    return std::move(a_.promise().value_);
};

private:
bool full_ = false;

void fill() {
    if (!full_) {
        a_();
        if (a_.promise().exception_)
            std::rethrow_exception(a_.promise().exception_);
        full_ = true;
    }
}
};
```

Generator<unsigned>
counter7()
{
    for (unsigned c = 0; c < 4;)
        co_yield c++;
}

void
main7()
{
    auto gen = counter7();
    while (gen)
        std::cout << "counter7: " << gen()
            << std::endl;
}

最后需要注意的是，我们现在在 Generator 析构函数中移除了 coroutine_handle，因为我们知道一旦生成器消失，协程句柄就不再需要了。

## 贪婪生成器

接下来的软件尽可能简单。函数 getNumbers 返回从 start 到 finish 之间所有被 inc 递增的整数。起始值必须小于结束值，且增量必须为正。

### 示例：

```cpp
#include <iostream>
#include <vector>

std::vector<int> getNumbers(int begin,
                            int end, int inc = 2) {
```

