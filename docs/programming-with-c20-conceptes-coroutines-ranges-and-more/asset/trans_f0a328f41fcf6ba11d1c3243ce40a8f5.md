

你会看到；除了 yield 前的 co_await 和特殊的返回类型外，语法看起来与其他语言中的一样。

协程是可以自行挂起并由使用函数恢复的函数。每当协程到达 co_yield 时，协程就会挂起自身并产出一个值。在挂起期间，整个状态都会被保留，并在恢复时再次使用。这与我们所知的常规函数定义不同。

## 2.3 C++ 中协程的元素

在准备好在 C++ 中编写和理解协程之前，我们需要了解协程包含的元素及一些术语。在此过程中，我们将探讨 C++ 中协程的实现策略。

### 2.3.1 C++ 中的无栈协程

协程有两种形式：有栈协程和无栈协程。C++20 为我们带来了无栈协程。这意味着：协程可以被视为将协程函数转换为有限状态机（FSM）。FSM 维护内部状态，即协程先前返回时所处的位置，以及创建协程时传递给协程的值。FSM 的这些内部状态，以及传递给协程的值，都需要存储在某个位置。这个存储部分称为协程帧（coroutine-frame）。

C++20 采用的方法是以无栈方式存储协程帧，即帧在堆上分配。如我们稍后将看到，每次创建协程时，编译器都会自动完成堆分配。

### 2.3.2 新来的三人组：co_await、co_return 和 co_yield

在我们之前的协程示例中，我们看到了一个新关键字 co_yield。除此之外，还有另外两个：co_return 和 co_await。只要在函数中使用其中任何一个关键字，该函数就会自动成为协程。在 C++ 中，这三个关键字是协程的语法标记。

这三个关键字的区别总结在第 70 页的表 2.1 中。

| 关键字 | 操作 | 类型 | 状态 |
| :--- | :--- | :--- | :--- |
| co_yield | 输出 | promise | 挂起 |
| co_return | 输出 | promise | 结束 |
| co_await | 输入 | awaitable | 挂起 |

### 2.3.3 生成器

当我们查看最初的协程示例时，可以看到其中有一个类型 `IntGenerator`。其背后隐藏着协程所需的一种特殊类型。在 C++ 中，我们不能拥有 `int` 或 `std::string` 这样的普通返回类型。我们需要将类型包装到所谓的生成器中。原因是 C++ 中的协程是对 FSM 的一种非常小的抽象。生成器为我们提供了实现自由度，以及我们喜欢用来建模协程的选择。要使类或结构体成为生成器类型，该类需要满足使 FSM 工作所需的应用程序编程接口（API）。计数器示例中有一个新关键字 `co_yield`，它挂起协程并向调用者返回一个值。然而，在挂起期间，协程的状态需要存储在某个位置，此外，我们还需要一种机制来从协程外部获取产出的值。生成器管理这项工作。下面是计数器的生成器。

```
template<typename T>
struct generator {
    using promise_type =
        promise_type_base<T, generator>;
    using PromiseTypeHandle = std::coroutine_handle<promise_type>;

    using iterator = coro_iterator::iterator<promise_type>;
    iterator begin() { return {mCoroHdl}; }
    iterator end() { return {}; }

    generator(generator const&) = delete;

    generator(generator&& rhs)
        : mCoroHdl(std::exchange(rhs.mCoroHdl, nullptr))
    {}

    ~generator()
    {
        if(mCoroHdl) { mCoroHdl.destroy(); }
    }

private:
    friend promise_type;  // As the default ctor is private
    promise_type needs to be a friend

    explicit generator(promise_type* p)
        : mCoroHdl(PromiseTypeHandle::from_promise(*p))
    {}

    PromiseTypeHandle mCoroHdl;  // The coroutine handle
};
```

在最顶部，我们看到使用 `promise_type`。这是编译器查找的一个名称。promise 类型与我们已知的 `std::future` 的 `std::promise` 部分略有可比性。不过，更好的视角可能是将 `promise_type` 视为协程的状态控制器。因此，其 `promise_type` 不一定只给我们一个值。我们将在生成器之后查看 `promise_type`。

在这里，我们看到一个迭代器。这是因为我们的基于范围的 for 循环需要 begin 和 end。迭代器的实现并无特殊之处，如我们在 `promise_type` 之后将看到的那样。

接下来，我们来看它们，因为它们属于同一类。然后我们看到协程句柄。这个句柄是我们访问协程机器的密钥。这个类型 `std::coroutine_handle<T>` 来自新头文件 `<coroutine>`，可以被视为指向协程帧的指针的包装器。关于协程帧的一个特殊之处是：每当创建协程（以及随之而来的生成器和 `promise_type`）时，编译器都会为我们调用 new。这块内存就是协程帧。编译器知道协程何时启动。然而，编译器至少不容易知道协程何时结束或不再需要。这就是为什么我们必须自己释放协程帧的内存。最简单的方法是让生成器在其析构函数中释放协程帧，正如我们所见。内存资源也是生成器仅支持移动的原因。

迄今为止，我们已省略了生成器的构造函数和友元声明。如果你仔细观察，会发现生成器的构造函数是私有的。这是因为生成器是 promise_type 的一部分，或者更准确地说是 promise_type_base，正如你所见。在分配协程帧期间，会创建 promise_type。让我们来看看 promise_type_base。

### 2.3.4 promise_type

生成器实现中使用的 promise_type 是编译器的一个钩子。一旦编译器在类中看到 promise_type，它就会使用 using 别名来查找其背后的类型，检查该类型是否满足 promise-type 接口。首先，这里是 promise_type_base 的一个实现：

```
template<typename T, typename G>

struct promise_type_base {
    T mValue;  // The value yielded or returned from a coroutine

    auto yield_value(T value)  // Invoked by co_yield or co_return
    {   // Store the yielded value for access outside the coroutine
        mValue = std::move(value);
        return std::suspend_always();  // Suspend the coroutine here
    }

    G get_return_object() { return G(this); };  // Return generator

    std::suspend_always initial_suspend() { return {}; }
    std::suspend_always final_suspend() noexcept { return {}; }
    void return_void() {}
    void unhandled_exception()
    { std::terminate(); }

    static auto get_return_object_on_allocation_failure()
    {
        return G(nullptr);
    }
};
```

我们首先可以看到 promise_type_base 存储一个值。这是我们可以从协程体中通过 co_yield 或 co_return 向调用者产出的值。在接下来的内容中，作为 promise-type API 的一部分，我们看到了函数 yield_value。每次调用 co_yield 或 co_return 时，都会使用与 co_yield 或 co_return 一起使用的值调用此函数 yield_value。在 promise_type_base 中，我们使用这个钩子将值存储在 mValue 中，因为此时我们仍在协程和协程帧内。这确保了在从 yield_value 返回后，协程会被挂起。

我们可以在第 72 页的清单 2.6 中看到许多其他 promise-type API 方法。目前，重要的是 get_return_object。这里我们可以看到 promise-type 如何与生成器交互。函数 get_return_object 在创建协程时被调用。这就是我们存储为 IntGenerator 的内容。你可以将 IntGenerator 视为进入协程 FSM 的通信通道。此处创建通道的方式是 promise_type_base 将其 this 指针传递给生成器的构造函数。有一种方法可以通过 std::coroutine_handle<>::from_promise 从 promise-type 获得 std::coroutine_handle，这正是生成器在构造函数中所做的。如你所见，在这种实现中，将生成器的构造函数设为公开没有意义。

协程各部分之间的所有这些交互都在第 74 页的图 2.2 中描绘，以计数器示例为基础。

### 2.3.5 生成器的迭代器

迄今为止我们尚未查看的最后一部分是迭代器的实现，那么现在就来看看。

```
namespace coro_iterator {

template<typename PT>

struct iterator {
    std::coroutine_handle<PT> mCoroHdl{nullptr};
}
```

