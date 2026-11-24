

这些基类（如果有的话）。得益于可变参数模板，这个参数包也可以为空，我们的代码可以编译。这是升级后的版本：

```cpp
template<typename T, typename G,
    typename... Bases> // Allow multiple bases for awaiter
struct promise_type_base : public Bases... {
    T mValue;

    auto yield_value(T value)
    {
        mValue = value;
        return std::suspend_always{};
    }

    G get_return_object() { return G(this); };

    std::suspend_always initial_suspend() { return {}; }
    std::suspend_always final_suspend() noexcept { return {}; }
    void return_void() {}
    void unhandled_exception()
    { std::terminate(); }
};
```

如你所见，我们只需更改 promise_type_base 的前两行，如上所述，就完成了。这比重复代码好得多。

## 2.5.4 用于 FSM 的另一个生成器

迄今为止，我们研究了一个在某个时刻产生值的简单生成器。这就是生成器之前的实现所做的。查看 Parse 可以发现，这次我们需要更多的功能。Parse 不仅在每个帧完成时产生一个值。Parse 还使用 co_await 来挂起并等待下一个可用字节。为了实现这一点，这次的生成器需要满足另一个接口，即 awaiter。

```cpp
using FSM = async_generator<std::string, byte>;
```

## 2.5.5 模拟网络字节流

为了让字节流解析器工作，我们再次需要某种模拟器。这次，我们不再只是使用 std::vector，而是引入另一个协程发送器，如下所示。

```cpp
generator<byte> sender(std::vector<byte> fakeBytes)
{
    for(const auto& b : fakeBytes) { co_yield b; }
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_89_0.png)

它返回现在众所周知的生成器类型，这里为 std::byte 类型。作为参数，sender 接受我们之前的 std::vector。在协程内部，使用基于范围的 for 循环遍历 vector 的元素并产生每个元素。这类似于一个持续运行直到连接终止的网络数据流。

查看这几行代码时，有一点非常重要需要注意。如你所见，sender 将 fakeBytes（即我们的 std::vector 参数）作为副本接受。这不是疏忽。这是故意的！为什么不是按 const & 传递？原因是传递给协程的数据不一定会被复制到协程中。例如，如果传递给协程的数据的生命周期长于协程，你可以按 const & 传递数据，协程帧中只会包含对该数据的引用。你可能知道，如果协程的生命周期长于该引用所指向的数据，那么我们就会遇到未定义行为（UB）。对于泛型协程来说，最安全的方式是按值接受参数，并在调用端使用移动语义以提高效率。除非你完全确定自己在做什么，并且你未来的自己和所有同事都永远确定，否则请按 const & 传递数据。

## 2.5.6 将各部分组装在一起

此时，我们拥有创建程序完整图景所需的所有部分。请记住，第 80 页的图 2.5 显示了我们想要模拟的数据。我们将它们放入两个 std::vector 中，使用我们之前的 sender 和 Parse 实现，基本上就完成了。下面是一个遍历字节流并将其馈送到 Parse 的函数。

```cpp
void ProcessStream(generator<byte>& stream, FSM& parse)
{
    for(const auto& b : stream) {
        A Send the new byte to the waiting Parse coroutine
        parse.SendSignal(b);
    }

    B Check whether we have a complete frame
    if(const auto& res = parse(); res.length()) {
        HandleFrame(res);
    }
}
```

在 A 中，我们看到每个字节都被馈送到 Parse。之后，我们通过调用调用运算符接收 p 的结果来检查帧是否已完成。我们知道结果是一个 std::string。有了这个知识，我们可以简单地检查返回值的长度是否大于零。一旦帧完成，在 B 中会调用 HandleFrame。有了这个函数，我们现在可以处理两个不同的数据流。

```cpp
std::vector<byte> fakeBytes1{
    0x70_B, ESC, SOF, ESC,
    'H'_B, 'e'_B, 'l'_B, 'l'_B, 'o'_B, ESC, SOF,
    0x7_B, ESC, SOF);

A Simulate the first
network stream
auto stream1 = sender(std::move(fakeBytes1));

B Create the Parse coroutine and store the handle in p
auto p = Parse();

ProcessStream(stream1, p); C Process the bytes

D Simulate the reopening of the network stream
std::vector<byte> fakeBytes2{
    'W'_B, 'o'_B, 'r'_B, 'l'_B, 'd'_B, ESC, SOF, 0x99_B);

// Simulate a second network stream
auto stream2 = sender(std::move(fakeBytes2));

// We still use the former p and feed it with new bytes
ProcessStream(stream2, p);
```

通过 4，我们创建发送器并将第一批字节作为 std::vector 传递给它。这创建了第一个协程，我们将其存储在 stream1 中。接下来，在 5 中，我们创建 Parse 协程并将 Parse 生成器的句柄保存在 p 中。我们将 stream1 和 p 传递给 ProcessStream 进行处理。这是网络字节流第一部分的模拟。假设此时连接被终止。

在 6 中，我们通过将第二部分字节传递给 sender 来重新打开流，并像 7 所示将协程存储在 stream2 中。现在有趣的部分是 8。我们可以重用 p，即我们的 Parse 协程。协程仍然保留了之前的状态，并能够在模拟流中断之前协程停止的地方继续。如果你仔细看，你会发现中断实际上发生在 p 已经看到 ESC + SOF 并且因此处于帧中的点。

## 2.6 Parse 生成器的不同策略

虽然我迄今展示的一切都很好且可行，但请记住，我们在谈论 C++？我让你在 generator 和 promise_type_base 中实现协程接口所承担的负担的一个原因是实现自由。如果我只向你展示一种实现我们字节流解析器示例的方法，那岂不是很遗憾吗？是的，会很遗憾！所以让我们看看实现 Parse 生成器的一种略有不同的方法。

一个可能看起来奇怪的地方是 Parse 中的 co_await byte 行。我们现在知道这些行有效，但乍一看很难说出 co_await 从哪里获取数据。如果我们有类似 co_await stream 的东西怎么样？请看下面 Parse 的替代实现：

```cpp
FSM Parse(DataStreamReader& stream)  ➊ Pass the stream a parameter
{
  while(true) {
    byte b = co_await stream;  ➋ Await on the stream
    if(ESC != b) { continue; }

    b = co_await stream;
    ➌ not looking at a end or start sequence
    if(SOF != b) { continue; }

    std::string frame;
    ➍ capture the full frame
    while(true) {
      b = co_await stream;

      if(ESC == b) {
        ➎ Skip this byte and look at the next one
        b = co_await stream;

        if(SOF == b) {
          co_yield frame;
          break;
        } else if(ESC != b) {
          break; ➏ Out of sync
        }
      }

      frame += static_cast<char>(b);
    }
  }
}
```

如在 ➊ 中所见，此实现中的 Parse 接受一个参数 DataStreamReader& stream。这次是按引用传递，这意味着我们必须确保 stream 的生命周期长于 Parse。在 ➋ 中，我们可以看到 co_await 的变体。我们现在等待流。这使得代码更清楚数据来自哪里，即 DataStreamReader。为了使这段代码工作，我们还需要更改什么？

让我们从 Parse FSM 的返回类型开始。返回类型现在使用 generator 而不是 async_generator。

```cpp
using FSM = generator<std::string, false>;
```

这移除了传递 Awaiter 类型，但还有一个参数 false。因此，generator 又稍微改变了一下。这是修改后的 generator：

```cpp
template<typename T,
         bool InitialSuspend = true>
struct generator {
    using promise_type = promise_type_base<
        T,
        generator,
        InitialSuspend>;
    InitialSuspend;
};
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
T operator()()

