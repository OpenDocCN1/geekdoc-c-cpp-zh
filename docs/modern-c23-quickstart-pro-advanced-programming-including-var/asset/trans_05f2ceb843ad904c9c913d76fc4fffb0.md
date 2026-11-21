

这将挂起协程，直到被等待的操作完成，然后恢复执行。

这将挂起协程并向调用者返回一个值，该值可用于生成一系列值。

这将终止协程，并可选地返回一个最终值。

协程需要一个“承诺类型”，这是一种返回类型，定义了协程在挂起和恢复时的行为。在许多情况下，可以根据用例创建更专业的类型。

## 示例程序：使用协程进行异步 I/O

我们将深入一个实际示例，其中使用协程执行异步文件读取。该程序将异步读取文件而不阻塞主线程，从而在等待 I/O 完成时允许其他任务继续进行。

```
#include
#include
#include
#include
#include

#include

#include

// A custom coroutine return type

struct AsyncRead {

struct promise_type;

using handle_type = std::coroutine_handle;

handle_type coro_handle;

AsyncRead(handle_type h) : coro_handle(h) {}

~AsyncRead() {

if (coro_handle) coro_handle.destroy();

}

std::string get() {

return coro_handle.promise().result;

}

struct promise_type {

std::string result;

auto get_return_object() {

    return AsyncRead{handle_type::from_promise(*this)};

}

std::suspend_always initial_suspend() { return {}; }

std::suspend_always final_suspend() noexcept { return {}; }

void return_value(std::string value) {

    result = std::move(value);

}

void unhandled_exception() {

    std::exit(1);

}

}

};

// Simulates an asynchronous file read operation using a coroutine

AsyncRead async_read_file(const std::string& filename) {
    std::ifstream file(filename);

    if (!file.is_open()) {
        co_return "Error: Could not open file";
    }

    std::string content((std::istreambuf_iterator<char>(file)),
                         std::istreambuf_iterator<char>());

    co_return content;
}

// Coroutine-aware function that waits for asynchronous I/O without blocking

std::future perform_async_io(const std::string& filename) {

    std::cout << "Starting asynchronous file read..." << std::endl;

    AsyncRead read_result = co_await std::async(std::launch::async,
        async_read_file, filename);

    // Simulate doing other work while file reading is happening

    std::cout << "Doing other tasks while waiting for file read..." <<
        std::endl;

    std::this_thread::sleep_for(std::chrono::seconds(2));

    std::cout << "File content read asynchronously: \n" << read_result.get()
        << std::endl;

}

int main() {

    // Start the asynchronous I/O task

    std::future io_task = perform_async_io("test_file.txt");

    // Simulate doing other work in the main thread

    for (int i = 0; i < 5; ++i) {

    std::cout << "Main thread doing work: " << i << std::endl;
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    }

    // Wait for the async task to complete

    io_task.get();

    return 0;

}
```

在上述示例中，当 async_read_file 协程遇到 co_await 时，它将挂起执行，直到文件内容完全读取完毕。程序的其余部分继续运行，当读取操作完成时，协程恢复并返回结果。perform_async_io() 函数使用 co_await 异步等待文件读取完成。与此同时，主线程可以自由执行其他工作而无需阻塞。

## 总结

总之，本章介绍了中级和高级输入/输出（I/O）技术，重点介绍了缓冲、异步操作和直接数据传输。本章首先深入探讨了缓冲机制，展示了如何针对 I/O 操作优化不同的缓冲策略。实际示例表明，缓冲区大小以及完全缓冲、行缓冲和无缓冲等方法如何影响数据处理效率。

接着介绍了异步 I/O 操作，演示了如何使用非阻塞 I/O 在不阻塞主执行线程的同时处理多个 I/O 任务。本章展示了如何使用 select() 和非阻塞文件描述符等机制的异步 I/O，可以显著提高应用程序的响应能力，尤其是在实时和高性能环境中。

此外，本章还讨论了使用直接 I/O 绕过传统 I/O 层，从而实现更快、更高效的数据传输。最后，本章介绍了如何使用协程执行异步 I/O，而不会导致主线程崩溃。这些方法为开发能够处理复杂 I/O 工作负载的高度响应、高效系统提供了见解。

## 第 5 章：优于内存管理

## 概述

本章转向高级内存管理技术，以及用于优化现代应用程序中内存分配、管理和访问方式的工具。目标是通过深入探讨关键的内存优化策略，并了解 C++ 中用于有效管理内存的强大功能，帮助你超越典型的内存处理方法。我们将首先探讨如何操纵内存布局，以便更好地控制数据存储，提高速度和内存使用效率。这涉及理解数据对齐、填充以及以减少开销并提高性能的方式安排数据结构。

接下来，我们将探索 std::string 的功能，并重点介绍它们在内存使用和效率方面的差异。本节将指导你在不同场景下何时使用每种类型，以提高应用程序的性能。最后，我们将深入探讨智能指针及其如何帮助自动管理内存、防止内存泄漏，并实现内存资源的安全共享。

## 操纵内存布局

在 C++ 中，数据在内存中的布局不仅影响内存使用，还影响性能，尤其是在处理 CPU 缓存时。优化内存布局涉及在内存中对齐数据结构，以消除填充、提高访问速度，并确保数据被高效存储和检索。此过程对于优化处理大量数据或需要快速计算的程序（如游戏引擎、高性能计算或实时系统）至关重要。

另外，内存布局优化主要关注三个概念：填充和缓存行优化。这些技术可以帮助减少内存访问时间、消除浪费的内存，并更好地利用 CPU 缓存，从而实现更快的执行和更高效的内存使用。

## 内存对齐

内存对齐是指确保数据结构存储在内存地址为其大小倍数的位置的过程。这一点很重要，因为大多数现代处理器以块（通常一次 4、8 或 16 字节）从内存获取数据，未对齐的内存访问可能会导致额外开销，因为处理器必须执行多次内存获取才能访问未对齐的数据。

例如，在 64 位系统上，64 位整数理想情况下应对齐到 8 字节的倍数地址。如果该整数未对齐，处理器可能需要执行两次内存访问，一次访问整数的每个未对齐部分，这会降低性能。

## 消除填充

当数据结构未正确对齐时，编译器通常会在成员之间插入填充字节以确保正确对齐。填充确保每个成员都放置在满足其对齐要求的地址上，但也会导致内存浪费。消除填充涉及以一种方式安排结构的成员，使所需的填充最少，从而减少内存使用。

例如，如果你有一个结构体，其中 char（1 字节）后跟 int（4 字节），编译器可能会在 char 和 int 之间插入 3 个填充字节，以确保 int 对齐到 4 字节边界。通过重新排序成员，使 int 在 char 之前，可以消除填充。

## 缓存行优化

现代处理器使用缓存来加速内存访问。数据以称为缓存行的块加载到 CPU 缓存中，缓存行通常为 64 字节大小。缓存行优化涉及在内存中组织数据，使频繁访问的数据存储在同一缓存行中。这减少了缓存未命中并提高了整体性能，因为 CPU 可以更高效地从缓存获取数据。

如果经常一起访问的数据分布在多个缓存行中，处理器将需要执行额外的内存获取，这会增加延迟。通过将相关数据保留在同一缓存

