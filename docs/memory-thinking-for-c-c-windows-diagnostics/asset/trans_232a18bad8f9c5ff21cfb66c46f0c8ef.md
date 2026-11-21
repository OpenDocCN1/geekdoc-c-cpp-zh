

## RAII 优势

- 资源安全
- 资源生命周期可预测性
- 异常安全

```cpp
void foo { Resource r; }
```

```cpp
try
{
    Resource r;
    throw -1;
}
catch (...)
{
}
```

使用 RAII 惯用法有多个优势。当离开作用域时，由于调用析构函数，它会自动释放资源：

```cpp
void foo { Resource r; }
```

在存在异常的情况下，析构函数会自动释放已获取的资源。所有这些都有助于实现可预测的资源生命周期。

```cpp
try
{
    Resource r;
    throw -1;
}
catch (...)
{
}
```

## RAII 句柄

```cpp
struct RAII_HANDLE : Handle
{
    RAII_HANDLE(HANDLE h) : Handle(gh, hDeleter), h(h) {}
    void operator= (HANDLE h) { Handle::reset(); h = h;
        Handle::reset(ah); }
    operator HANDLE() const { return h; }

private:
    HANDLE h;
};

int foo ()
{
    RAII_HANDLE hFile = ::CreateFile(...);
    if (hFile == INVALID_HANDLE_VALUE)
        return -1;
    // ...
    return 0;
}
```

使用 RAII 惯用法封装 Windows 句柄的代码示例。
我们复用了之前“作为唯一指针的句柄”幻灯片中的 Handle 类型：

```cpp
struct RAII_HANDLE : Handle
{
    RAII_HANDLE(HANDLE h) : Handle(gh, hDeleter), h(h) {};
    void operator= (HANDLE h) { Handle::reset(); h = h;
        Handle::reset(ah); }
    operator HANDLE() const { return h; }

private:
    HANDLE h;
};

int foo ()
{
    RAII_HANDLE hFile = ::CreateFile(...);
    if (hFile == INVALID_HANDLE_VALUE)
        return -1;
    // ...
    return 0;
}
```

![](img/3e403d4843226f5247dd4390b24d8e91_238_0.png)

本期最后一部分是关于 C++ 中的线程和同步。

## C/C++ 中的线程

```cpp
// typedef DWORD (WINAPI *PTHREAD_START_ROUTINE)(
//     LPVOID lpThreadParameter
// );
// typedef PTHREAD_START_ROUTINE LPTHREAD_START_ROUTINE;

DWORD WINAPI threadProc (void *param)
{
    Sleep((int)param * 1000);
    return 0;
}

void foo()
{
    CreateThread(NULL, 0, threadProc, (void *)5, 0, NULL);
}
```

使用原始 Windows API 进行传统 C/C++ 线程编程有局限性。传递任意参数类型并进行强制转换容易出错。

代码示例：

```cpp
// typedef DWORD (WINAPI *PTHREAD_START_ROUTINE)(
//     LPVOID lpThreadParameter
// );
// typedef PTHREAD_START_ROUTINE LPTHREAD_START_ROUTINE;

DWORD WINAPI threadProc (void *param)
{
    Sleep((int)param * 1000);
    return 0;
}

void foo()
{
    CreateThread(NULL, 0, threadProc, (void *)5, 0, NULL);
}
```

## C++ 标准库中的线程

```cpp
// functions, function objects, lambdas
void threadProcCpp(int param, std::wstring msg)
{
    ::Sleep(param * 1000);
    ::MessageBox(NULL,
        (L"New Thread Created! " + msg).c_str(),
        L"Thread Check", MB_OK | MB_SETFOREGROUND);
}

void foo()
{
    std::thread threadCpp(threadProcCpp, 6, L"Hello");
    // ...
    threadCpp.join();
    // std::jthread threadCpp(threadProcCpp, 6, L"Hello");
}
```

标准 C++ 库线程允许利用现代 C++ 抽象的强大功能。请还注意 jthread 的存在，它结合了线程创建和 join：

```cpp
// functions, function objects, lambdas
void threadProcCpp(int param, std::wstring msg)
{
    ::Sleep(param * 1000);
    ::MessageBox(NULL,
        (L"New Thread Created! " + msg).c_str(),
        L"Thread Check", MB_OK | MB_SETFOREGROUND);
}

void foo()
{
    std::thread threadCpp(threadProcCpp, 6, L"Hello");
    // ...
    threadCpp.join();
    // std::jthread threadCpp(threadProcCpp, 6, L"Hello");
}
```

### 同步问题

```cpp
long long counter{0};
void threadProcCpp(std::wstring msg)
{
  while (true)
  {
    std::wcout << msg << L": " << ++counter << std::endl;
  }
}
void foo()
{
  std::jthread thread1(threadProcCpp, L"Hello1");
  std::jthread thread2(threadProcCpp, L"Hello2");
}
// Hello2: 1694
// : 1695
```

在代码示例中，不同线程的 << 运算符输出混杂在一起，看起来像乱码：

```cpp
long long counter{0};
void threadProcCpp(std::wstring msg)
{
  while (true)
  {
    std::wcout << msg << L": " << ++counter << std::endl;
  }
}
void foo()
{
  std::jthread thread1(threadProcCpp, L"Hello1");
  std::jthread thread2(threadProcCpp, L"Hello2");
}
// Hello2: 1694
// : 1695
```

![](img/3e403d4843226f5247dd4390b24d8e91_242_0.png)

以下代码示例通过使用互斥锁实现的 scoped_lock 来保护访问，从而解决数据竞争问题：

```cpp
std::atomic<long> counter{0};
std::mutex m;

void threadProcCpp(std::wstring msg)
{
    while (true)
    {
        std::scoped_lock lock {m};
        std::wcout << msg << L": " << ++counter << std::endl;
    }
}

void foo()
{
    std::jthread thread1(threadProcCpp, L"Hello1");
    std::jthread thread2(threadProcCpp, L"Hello2");
}
```

## 资源

![](img/3e403d4843226f5247dd4390b24d8e91_243_0.png)

现在，我有几张关于参考资料和进一步阅读资源的幻灯片。

![](img/3e403d4843226f5247dd4390b24d8e91_244_0.png)

我截至 C++17 的阅读清单：

## 我通往现代 C++ 的道路

https://www.linkedin.com/pulse/my-road-modern-c-dmitry-vostokov/

## cppreference

https://en.cppreference.com/w/

还推荐两本近期图书：

《C++ 之旅》第三版

《安全拥抱现代 C++》

## 阅读基于 Windows 的代码

© 旧版 Windows 代码和 C 语言

- 第 1 部分
- 第 2 部分
- 第 3 部分
- 第 4 部分
- 第 5 部分
- 第 6 部分

2004 年，我开发了阅读基于 Windows 的代码的培训课程。它结合了 Windows 特定类型和所需的 C 语言知识，以跟随基本 SDK 示例。

- 第 1 部分 https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart1.pdf
- 第 2 部分 https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart2.pdf
- 第 3 部分 https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart3.pdf
- 第 4 部分 https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart4.pdf
- 第 5 部分 https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart5.pdf

## 第 6 部分

https://patterndiagnostics.com/Training/Reading-Windows-based-Code-Part6.pdf

## Windows (C 和 C++)

- 《Windows 编程》第 5 版
- 《ATL 内幕》
- 《Windows 图形编程：Win32 GDI 和 DirectDraw》
- 《使用 DirectX 12 的 3D 游戏编程入门》
- 《通过 C/C++ 学习 Windows》
- 《面向开发人员的 Windows 7 介绍》
- 《掌握 Windows 8 C++ 应用开发》
- 《掌握 Windows 8 C++ 应用开发》
- 《Windows 系统编程》第 4 版
- 《Windows 10 系统编程》
- 《Windows 内核编程》第 2 版
- 《Windows 上的并发编程》
- 《旧事新说》
- 《游戏音频与视频编程基础》
- 《软件应用开发：Visual C++、MFC 和 STL 教程》
- Dump2Picture

### 《旧事新说》

https://devblogs.microsoft.com/oldnewthing/

以下项目说明了在 Windows API 上下文中类似 RAII 的惯用法：

### Dump2Picture

https://bitbucket.org/softwarediagnostics/dump2picture

推荐以下 Windows C 和 C++ 图书：

- 《Windows 编程》第 5 版
- 《ATL 内幕》
- 《Windows 图形编程：Win32 GDI 和 DirectDraw》
- 《使用 DirectX 12 的 3D 游戏编程入门》
- 《通过 C/C++ 学习 Windows》
- 《面向开发人员的 Windows 7 介绍》
- 《掌握 Windows 8 C++ 应用开发》
- 《Windows 系统编程》第 4 版
- 《Windows 10 系统编程》
- 《Windows 内核编程》第 2 版
- 《Windows 上的并发编程》
- 《游戏音频与视频编程基础》
- 《软件应用开发：Visual C++、MFC 和 STL 教程》

## 培训 (Windows C 和 C++)

- 《Windows 调试、反汇编和逆向实用基础》第 2 版
- 《加速 Windows 内存转储分析》第 6 版
- 《加速 Windows 调试》第 3 版
- 《加速反汇编、重构和逆向》第 3 版
- 《加速用于软件诊断的 Windows API》

使用 Windows C 和 C++ 的其他培训课程：

- **《Windows 调试、反汇编和逆向实用基础》第 2 版**
  https://www.patterndiagnostics.com/practical-foundations-windows-debugging-disassembling-reversing
- **《加速 Windows 内存转储分析》第 6 版**
  https://www.patterndiagnostics.com/accelerated-windows-memory-dump-analysis-book
- **《加速 Windows 调试》第 3 版**
  https://www.patterndiagnostics.com/accelerated-windows-debugging-book

