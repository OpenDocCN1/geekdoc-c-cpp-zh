

makeTimePoint() 会导致 mktime() 尝试确定指定时间是否处于夏令时。

同样，要让 asString() 使用通用时间 UTC，请使用 asctime(gmtime(...)) 而不是 ctime(...)。对于 mktime()，没有指定的方法可以使用 UTC，因此 makeTimePoint() 始终会考虑当前时区。

第 16.4.3 节，第 884 页，演示了如何使用区域设置来国际化时间数据的读取和写入。

### 5.7.5 使用计时器阻塞

持续时间和时间点可用于阻塞线程或程序（即主线程）。这些阻塞可以是无条件的，也可以在等待锁、条件变量或另一个线程结束时指定最大持续时间（参见第 18 章）：

- sleep_for() 和 sleep_until() 由 this_thread 提供，用于阻塞线程（参见第 18.3.7 节，第 981 页）。
- try_lock_for() 和 try_lock_until() 用于在等待互斥量时指定最大间隔（参见第 18.5.1 节，第 994 页）。
- wait_for() 和 wait_until() 用于在等待条件变量或 future 时指定最大间隔（参见第 18.1.1 节，第 953 页，或第 18.6.4 节，第 1010 页）。

所有以 ..._for() 结尾的阻塞函数都使用持续时间，而所有以 ..._until() 结尾的函数都使用时间点作为参数。例如，

```
this_thread::sleep_for (chrono::seconds (10));
```

阻塞当前线程（可能是主线程）10 秒，而

```
this_thread::sleep_until (chrono::system_clock::now()
+ chrono::seconds (10));
```

阻塞当前线程，直到系统时钟达到比当前时间晚 10 秒的时间点。虽然这些调用看起来相同，但它们并不相同！对于所有 ..._until() 函数，当你传递一个时间点时，时间调整可能会产生影响。如果在调用 sleep_until() 后的 10 秒内系统时钟被调整，时间点将相应调整。例如，如果我们将系统时钟拨回 1 小时，程序将阻塞 60 分钟 10 秒。例如，如果我们将时钟向前调整超过 10 秒，计时器将立即结束。

如果你使用 ..._for() 函数（例如 sleep_for()，传递一个持续时间），或者使用 steady_clock，系统时钟调整通常不会对计时器的持续时间产生影响。但是，在没有稳定时钟可用的硬件上，平台无法独立于可能被调整的系统时间来计算秒数，因此时间调整也可能影响 ..._for() 函数。

所有这些计时器都不保证精确。对于任何计时器，都会存在延迟，因为系统仅定期检查过期的计时器，且计时器和中断的处理需要一些时间。因此，计时器的持续时间将是指定时间加上一个取决于实现质量和当前情况的周期。

## 5.8 头文件 <cstddef>、<cstdlib> 和 <cstring>

以下与 C 兼容的头文件常用于 C++ 程序：`<cstddef>`、`<cstdlib>` 和 `<cstring>`。它们是 C 头文件 `<stddef.h>`、`<stdlib.h>` 和 `<string.h>` 的 C++ 版本，并定义了一些常见的常量、宏、类型和函数。

### 5.8.1 <cstddef> 中的定义

| 标识符 | 含义 |
| :--- | :--- |
| NULL | 用于“未定义”或“无值”的指针值 |
| nullptr_t | nullptr 的类型（自 C++11 起） |
| size_t | 用于大小单位的无符号类型，例如元素个数 |
| ptrdiff_t | 用于指针差值的有符号类型 |
| max_align_t | 在所有上下文中具有最大对齐的类型（自 C++11 起） |
| offsetof(type, mem) | 结构体或联合体类型中成员 mem 的偏移量 |

表 5.26. <cstddef> 中的定义

表 5.26 显示了 `<cstddef>` 头文件的定义。在 C++11 之前，`NULL` 常用于指示指针指向空。自 C++11 起，`nullptr` 被提供用于此语义（参见第 3.1.1 节，第 14 页）。

请注意，C++ 中的 `NULL` 保证只是值 0（作为 `int` 或 `long`）。在 C 中，`NULL` 通常定义为 `(void*)0`。然而，这在 C++ 中是不正确的，C++ 要求 `NULL` 的类型必须是整数类型。否则，你无法将 `NULL` 赋值给指针。这是因为在 C++ 中，`void*` 到任何其他类型没有自动转换。自 C++11 起，你应该改用 `nullptr`（参见第 3.1.1 节，第 14 页）。31 还请注意，`NULL` 也在头文件 `<cstdio>`、`<cstdlib>`、`<cstring>`、`<ctime>`、`<cwchar>` 和 `<clocale>` 中定义。

31 由于 `NULL` 类型的混乱，许多人和风格指南建议不要在 C++ 中使用 `NULL`。相反，0 或特殊的用户定义常量（例如 NIL）可能效果更好。幸运的是，这个问题通过 `nullptr` 得到了解决。

### 5.8.2 <cstdlib> 中的定义

表 5.27 显示了 `<cstdlib>` 头文件中最重要的定义。两个常量 EXIT_SUCCESS 和 EXIT_FAILURE 被定义为 exit() 的参数，也可以用作 main() 的返回值。

| 定义 | 含义 |
| :--- | :--- |
| EXIT_SUCCESS | 表示程序正常结束 |
| EXIT_FAILURE | 表示程序异常结束 |
| exit (int status) | 退出程序（清理静态对象） |
| quick_exit (int status) | 按照 at_quick_exit() 进行清理后退出程序（自 C++11 起） |
| _Exit (int status) | 退出程序且不进行清理（自 C++11 起） |
| abort() | 中止程序（在某些系统上可能导致崩溃） |
| atexit (void (*func)()) | 退出时调用 func |
| at_quick_exit (void (*func)()) | 在 quick_exit() 时调用 func（自 C++11 起） |

表 5.27. <cstdlib> 中的定义

由 atexit() 注册的函数在程序正常终止时按注册的逆序调用。程序是由于调用 exit() 还是 main() 结束而退出无关紧要。不传递任何参数。

exit() 和 abort() 函数用于在任何函数中终止程序而无需返回 main()：

- exit() 销毁所有静态对象，刷新所有缓冲区，关闭所有 I/O 通道，并终止程序，包括调用 atexit() 函数。如果传递给 atexit() 的函数抛出异常，则会调用 terminate()。
- abort() 立即终止程序且不进行清理。
- 这两个函数都不会销毁局部对象，因为不会发生栈展开。为了确保所有局部对象的析构函数被调用，你应该使用异常或普通返回机制返回并退出 main()。

自 C++11 起，提供的 quick_exit() 语义不销毁对象，而是按注册的逆序调用由 at_quick_exit() 注册的函数，并调用 _Exit()，然后终止程序而不进行任何销毁或清理。22 这意味着 quick_exit() 和 _Exit() 不会刷新标准文件缓冲区（标准输出和错误输出）。

C++ 中中止程序的常用方式（与指示错误的预期结束相反，这是意外结束）是调用 std::terminate()，默认情况下它会调用 abort()。例如，如果析构函数或声明为 noexcept（参见第 3.1.7 节，第 24 页）的函数抛出异常，就会发生这种情况。

32 引入此功能是为了避免分离线程访问全局/静态对象的风险（参见第 18.2.1 节，第 967 页）。

### 5.8.3 `<cstring>` 中的定义

表 5.28 显示了 `<cstring>` 头文件中最重要的定义：用于设置、复制和移动内存的低级函数。这些函数的一个应用是字符特性（参见第 16.1.4 节，第 855 页）。

| 定义 | 含义 |
| :--- | :--- |
| `memchr` (const void* `ptr`, int `c`, size_t `len`) | 在 `ptr` 的前 `len` 个字节中查找字符 `c` |
| `memcmp` (const void* `ptr1`, const void* `ptr2`, size_t `len`) | 比较 `ptr1` 和 `ptr2` 的 `len` 个字节 |
| `memcpy` (void* `toPtr`, const void* `fromPtr`, size_t `len`) | 将 `fromPtr` 的 `len` 个字节复制到 `toPtr` |
| `memmove` (void* `toPtr`, const void* `fromPtr`, size_t `len`) | 将 `fromPtr` 的 `len` 个字节复制到 `toPtr`（区域可能重叠） |
| `memset` (void* `ptr`, int `c`, size_t `len`) | 将字符 `c` 赋值给 `ptr` 的前 `len` 个字节 |

表 5.28. `<cstring>` 中的定义

