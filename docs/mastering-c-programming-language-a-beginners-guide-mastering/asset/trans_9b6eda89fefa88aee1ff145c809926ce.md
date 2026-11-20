

## co_await expr

- 首先，expr 以如下方式转换为 awaitable：

- 如果 expr 是由初始挂起点、最终挂起点或 yield 表达式创建的，则 awaitable 即为 expr（仿佛如此）。

- 否则，如果当前协程的 Promise 类型包含成员函数 await_transform，则 awaitable 为 promise.await_transform。

- 否则，awaitable 即为原样的 expr。

- 然后以如下方式获取 awaiter 对象：如果 operator co_await 重载解析产生单个最佳重载，则 awaiter 来自该调用（awaitable）。

- 对于成员重载，使用 co_await()；对于非成员重载，使用 co_await(static_cast<Awaitable&&>(awaitable))。

- 否则，awaiter 即为 awaitable（仿佛重载解析未找到 operator co_await）。

- 否则，如果重载解析不明确，则程序格式错误。

如果上述表达式是 prvalue，则 awaiter 对象是从该表达式中实体化的临时对象。如果上述表达式是 glvalue，则它所引用的对象即为 awaiter 对象。

然后调用 awaiter.await_ready()（这是一种捷径，用于避免在结果已知就绪或可同步完成时挂起的开销）。如果上下文转换为 bool 时结果为 false，则：

协程已被暂停（其协程状态填充了局部变量和当前挂起点）。

当前协程的句柄称为 Handle，并调用 awaiter.await_suspend(handle)。挂起的协程状态通过该句柄在该函数内可见，由该函数负责将其安排在某个执行器上重新启动或销毁（返回 false 视为调度）。

- 否则，如果 await_suspend 返回 void，控制权会立即交还给当前协程的调用者/恢复者（此协程保持挂起）。

- 如果 await_suspend 返回 bool，则值 true 将控制权恢复给当前协程的调用者/恢复者，而值 false 则恢复它。

- 如果 await_suspend 为另一个协程提供了协程句柄，则该协程将被恢复（通过调用 handle.resume()）。

最后，调用 awaiter.await_resume()，其结果即为 co_await expr 表达式的结果。

如果协程在 co_await 表达式中被挂起并随后恢复，则恢复点位于调用 awaiter.await_resume() 之前。

## 示例：

```
#include <coroutine>
#include <iostream>
#include <stdexcept>
#include <thread>

auto switch_to_new_thread(std::jthread& out) {
struct await {
std::jthread* a_out;
bool await_ready() { return false; }
void await_suspend(std::coroutine_handle<> h) {
std::jthread& out = *a_out;
if (out.joinable())
throw std::runtime_error("Output thread not empty");
out = std::jthread([h] {
h.resume(); });
std::cout << "New thread: " <<
out.get_id() << '\n';
}
void await_resume() {}
};
return await{&out};
}

struct task {
struct promise_type {
task get_return_object() { return {}; }
std::suspend_never initial_suspend() { return {}; }
std::suspend_never final_suspend() noexcept { return {}; }
void return_void() {}
void unhandled_exception() {}
};
};

task resuming_on_new_thread(std::jthread& out) {
 std::cout << "Coroutine started: "
 << std::this_thread::get_id() << '\n';
 co_await switch_to_new_thread(out);
 // awaiter destroyed
 std::cout << "Coroutine resumed: "
 << std::this_thread::get_id() << '\n';
}

int main() {
 std::jthread out;
 resuming_on_new_thread(out);
}
```

## 协程返回对象如下

在前面的示例中，counter 的返回类型被忽略了。不过，语言确实限制了可以返回的协程类型。协程的返回类型（称其为 R）必须是带有嵌套类型 R::promise_type 的对象类型。2 R::promise_type 必须包含一个方法 R get_return_object()，用于返回外部类型 R 的实例，等等。协程函数的返回值（在此例中为 counter）由 get_return_object() 返回。许多关于协程的解释将返回类型 R 称为 future，但为了清晰起见，我们将其称为返回对象类型。

最好是直接从 counter 返回句柄，而不是将 coroutine_handle<> 传入 counter()。如果我们将协程句柄放在返回对象中，就可以做到这一点。我们只需要 promise_type::get_return_object 将协程句柄附加到返回对象，因为该函数会计算它。如何从 get_return_object 内部获取协程句柄？因为协程句柄引用的协程状态在给定偏移处包含 promise_type 实例，我们可以使用 std::coroutine_handle 从 promise 对象计算协程句柄。

## co_yield

获取协程的 promise 对象非常困难，因为 C++ 作者心中只有一个特定用例，并为此进行了规划，而不是考虑更广泛的情况。另一方面，从协程返回值是一个有价值的用例。为此，语言引入了 co_yield 运算符。

yield 表达式向调用者提供一个值并停止当前协程：它是可恢复生成器函数的基本组成部分：

### 语法：

```
co_yield expr
co_yield braced-init-lists
```

### 等效于：

```
co_await promise.yield_value(expression)
```

如果 p 是当前协程的 promise 对象，则“co yield”短语与求值“co await p.yield_value(e)”相同。我们可以通过在返回对象的 promise 类型中添加 yield value 函数，使用 co_yield 来简化前面的示例。我们不再需要费周折来获取 promise 对象，因为 yield value 是 promise_type 上的方法。更新后的代码如下：

## 示例：

```
struct ReturnObject5 {
    struct promise_type {
        unsigned value_;

        ReturnObject5 get_return_object() {
            return {
                .a_ =
                std::coroutine_handle<promise_type>::from_promise(*this)
            };
        }
        std::suspend_never initial_suspend() { return {}; }
        std::suspend_never final_suspend() noexcept { return {}; }
        void unhandled_exception() {}
        std::suspend_always yield_value(unsigned value) {
            value_ = value;
            return {};
        }
    };

    std::coroutine_handle<promise_type> h_;
};

ReturnObject5 Counter5() {
    for (unsigned c = 0; ++c)
        co_yield c;
}
```

```
void main5() {
    auto h = Counter5().a_;
    auto &promise = h.promise();
    for (int c = 0; c < 3; ++c) {
        std::cout << "counter5: " <<
        promise.value_ << std::endl;
        h();
    }
    h.destroy();
}
```

## co_return 运算符

在读取前三个整数后，我们的 main 函数只是删除了协程状态，导致整数无休止地输出。如果我们的协程只希望生成一定数量的值，然后指示协程结束，该怎么办？

C++ 引入了新的 co_return 运算符来标记协程的结束。协程可以通过三种方式之一表明它已完成：

- 协程可以使用“co return e;”返回最终值 e。

- 协程可以使用不带值（或 void 表达式）的“co_return;”在没有最终值的情况下完成。

- 与前面的情况类似，协程可以允许执行在函数结束时中断。

在情况 1 中，编译器会在 promise 对象 p 上添加对 p.return_value(e) 的调用。在情况 2–3 中，编译器会调用 p.return_void。我们可以通过在协程句柄 h 上调用 h.done() 来检查协程是否完成。（不应将 coroutine_handle::done() 与 coroutine_handle::operator bool() 混淆。）后者验证协程句柄是否具有指向协程内存的非空指针，而不是执行是否完成。）

下面是 counter 的新版本，其中 counter 函数选择只打印三个值，而 main 函数只是打印数据，直到协程完成。我们还需要对 promise_type::final_suspend() 做一个修改，但首先，让我们看看新代码，然后再讨论 promise 对象。

## 示例：

```
struct ReturnObject6 {
    struct promise_type {
        unsigned value_;
        ~promise_type() {
            std::cout << "promise_type destroyed" << std::endl;
        }
        ReturnObject6 get_return_object() {
            return {
                .a_ =
                std::coroutine_handle<promise_type>::from_promise(*this)
            };
        }
        std::suspend_never initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void unhandled_exception() {}
    };
};
```

