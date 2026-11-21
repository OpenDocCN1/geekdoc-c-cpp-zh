
This suspends the coroutine until the awaited operation is complete, then resumes it.

This suspends the coroutine and returns a value to the caller, which can be used to produce a series of values.

This terminates the coroutine and optionally returns a final value.

A coroutine requires a "promise type," a return type that defines how the coroutine behaves when it is suspended and resumed. In many cases, this can be a bit more specialized types can be created depending on the use case.

## Sample Program: Asynchronous I/O with Coroutines

We will dive into a practical example where we use coroutines to perform asynchronous file reading. The program will read from a file asynchronously without blocking the main thread, allowing other tasks to proceed while waiting for I/O to complete.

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

In the above example, when the async_read_file coroutine encounters co_await, it suspends its execution until the file contents are fully read. The rest of the program continues to run, and when the read operation completes, the coroutine resumes and returns the result. The perform_async_io() function uses co_await to asynchronously wait for the file read to complete. Meanwhile, the main thread is free to perform other work without blocking.

## Summary

In conclusion, this chapter covered intermediate and advanced input/output (I/O) techniques, with an emphasis on buffering, asynchronous operations, and transferring data directly. The chapter started with deep buffering mechanics, showing how different buffering strategies can be optimized for I/O operations. Real-world examples showed how buffer sizes and methods like full, line, and no buffering affect data handling efficiency.

Asynchronous I/O operations were then introduced, demonstrating how non-blocking I/O can be used to handle multiple I/O tasks at the same time without blocking the main execution thread. The chapter demonstrated how asynchronous I/O, using mechanisms such as select() and non-blocking file descriptors, can significantly improve application responsiveness, especially in real-time and high-performance environments.

Furthermore, the chapter discussed the use of Direct I/O to bypass traditional I/O layers, resulting in faster, more efficient data transfer. At last, the chapter covered how to use coroutines to execute asynchronous I/O without causing the main thread to crash. These methods provided insights into developing highly responsive, efficient systems capable of handling complex I/O workloads.

## Chapter 5: Outperforming Memory Management

## Overview

This chapter shifts to advanced memory management techniques, along with tools to optimize how memory is allocated, managed, and accessed in modern applications. The goal is to help you outperform typical memory handling methods by diving into critical memory optimization strategies and understanding the powerful features available in C++ for managing memory effectively. We will begin by exploring how to hack the memory layout to gain better control over data storage, improving both speed and memory usage efficiency. This involves understanding data alignment, padding, and how to arrange data structures in ways that reduce overhead and increase performance.

Next, we will explore the capabilities of std::string and focusing on how they differ in terms of memory usage and efficiency. This section will walkthrough when to use each type for different scenarios to improve your application's performance. And then finally, we will dive into smart and how they help manage memory automatically, prevent memory leaks, and enable safe sharing of memory resources.

## Hack the Memory Layout

In C++, how data is laid out in memory affects not only memory usage but also performance, particularly when dealing with CPU caches. Optimizing memory layout involves aligning data structures in memory to eliminate padding, improve access speed, and ensure that data is efficiently stored and retrieved. This process is essential for optimizing programs that handle large volumes of data or require fast computations, like gaming engines, high-performance computing, or real-time systems.

Also, memory layout optimization focuses on three main concepts: padding and cache-line optimization. These techniques can help reduce memory access time, eliminate wasted memory, and make better use of the CPU cache, leading to faster execution and more efficient memory usage.

## Memory_Alignment

Memory alignment refers to the process of ensuring that data structures are stored in memory at addresses that are multiples of their size. This is important because most modern processors fetch data from memory in chunks (typically 4, 8, or 16 bytes at a time), and unaligned memory accesses can lead to additional overhead as the processor has to perform multiple memory fetches to access misaligned data.

For example, on a 64-bit system, a 64-bit integer should ideally be aligned to an address that is a multiple of 8 bytes. If this integer is misaligned, the processor may need to perform two memory accesses, one for each misaligned part of the integer, which can degrade performance.

## Padding Elimination

When data structures are not aligned correctly, the compiler often inserts padding bytes between members to ensure proper alignment. Padding ensures that each member is placed at an address that satisfies its alignment requirement, but it also results in wasted memory. Padding elimination involves arranging the members of a structure in such a way that minimal padding is required, thus reducing memory usage.

For example, if you have a structure with a char (1 byte) followed by an int (4 bytes), the compiler may insert 3 padding bytes between the char and int to ensure the int is aligned to a 4-byte boundary. By reordering the members so that the int comes before the char you can eliminate the padding.

## Cache-Line Optimization

Modern processors use caches to speed up memory access. Data is loaded into the CPU's cache in chunks called cache lines, which are typically 64 bytes in size. Cache-line optimization involves organizing data in memory such that frequently accessed data is stored within the same cache line. This reduces cache misses and improves overall performance, as the CPU can fetch data more efficiently from the cache.

If data that is frequently accessed together is spread across multiple cache lines, the processor will need to perform additional memory fetches, which increases latency. By keeping related data within the same cache
