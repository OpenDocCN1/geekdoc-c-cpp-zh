
## RAII Definition

```cpp
struct Resource
{
    // Resource Acquisition Is Initialization
    Resource()
    {
        // acquire resource, e.g., new
        // initialize resource, e.g., set memory values to 0
    }

    // Includes resource release
    ~Resource()
    {
        // release resource, e.g., delete
    }
};
```

An RAII structure encapsulates simultaneous “atomic” resource acquisition and initialization in its constructors and includes resource release logic in its destructor.

The code example:

```cpp
struct Resource
{
    Resource()
    {
        // acquire resource, e.g., new
        // initialize resource, e.g., set memory values to 0
    }

    ~Resource()
    {
        // release resource, e.g., delete
    }
};
```

![](img/59e32c1da541051aee481c0c7a058a67_236_0.png)

There are several advantages to using the RAII idiom. When going out of scope, it automatically releases a resource due to a called destructor:

```cpp
void foo() { Resource r; }
```

In the presence of exceptions, the destructor releases the acquired resource automatically. All these contribute to the predictable resource life cycle.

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

## Handle RAII

```cpp
struct RAII_HANDLE : Handle
{
    RAII_HANDLE(HANDLE h) : Handle(gh, hDeleter), h(h) {}
    void operator=(HANDLE h) { Handle::reset(); h = h; }
    operator HANDLE() const { return h; }
private:
    HANDLE h;
};

int foo()
{
    RAII_HANDLE hFile = ::CreateFile(...);
    if (hFile == INVALID_HANDLE_VALUE)
        return -1;
    // ...
    return 0;
}
```

The code example of encapsulating Windows handles using the RAII idiom. We reuse the Handle type from the previous Handles as Unique Pointers slide:

```cpp
struct RAII_HANDLE : Handle
{
    RAII_HANDLE(HANDLE h) : Handle(gh, hDeleter), h(h) {};
    void operator=(HANDLE h) { Handle::reset(); h = h; }
    operator HANDLE() const { return h; }
private:
    HANDLE h;
};

int foo()
{
    RAII_HANDLE hFile = ::CreateFile(...);
    if (hFile == INVALID_HANDLE_VALUE)
        return -1;
    // ...
    return 0;
}
```

![](img/59e32c1da541051aee481c0c7a058a67_238_0.png)

Our final section in this edition is about threads and synchronization in C++.

![](img/59e32c1da541051aee481c0c7a058a67_239_0.png)

Traditional C/C++ threading using raw Windows API is limited. Passing any parameter type and casting it is error-prone.

The code example:

```cpp
// typedef DWORD WINAPI (WINAPI *PTHREAD_START_ROUTINE)(
//     LPVOID lpThreadParameter
// );
// typedef PTHREAD_START_ROUTINE LPTHREAD_START_ROUTINE;

DWORD WINAPI threadProc(void *param)
{
    Sleep((int)param * 1000);
    return 0;
}

void foo()
{
    CreateThread(NULL, 0, threadProc, (void *)5, 0, NULL);
}
```

![](img/59e32c1da541051aee481c0c7a058a67_240_0.png)

The proper C++ standard library thread allows the utilization of the power of modern C++ abstractions. Please also note the existence of jthread that combines both thread creation and join:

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

## Synchronization Problems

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

In the code example, the output from << operators from different threads is mixed and looks like garbage:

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

## Synchronization Solution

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

The following code example solves the data race problem by guarding access via scoped_lock that is implemented using mutex:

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

## Resources

![](img/59e32c1da541051aee481c0c7a058a67_243_0.png)

Now, I have a few slides about references and resources for further reading.

## C and C++

- My Road to Modern C++
- A Tour of C++, Third Edition
- Embracing Modern C++ Safely
- cppreference

My reading list up to C++17:

- **My Road to Modern C++**
  https://www.linkedin.com/pulse/my-road-modern-c-dmitry-vostokov/
- **cppreference**
  https://en.cppreference.com/w/

Two recent books are also recommended:

- A Tour of C++, Third Edition
- Embracing Modern C++ Safely

## Reading Windows-based Code

Legacy Windows code and C language

- Part 1
- Part 2
- Part 3
- Part 4
- Part 5
- Part 6

In 2004, I developed training sessions for reading Windows-based code. It combines Windows-specific types with required C language knowledge to follow basic SDK samples.

- Part 1
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart1.pdf
- Part 2
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart2.pdf
- Part 3
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart3.pdf
- Part 4
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart4.pdf
- Part 5
  https://patterndiagnostics.com/Training/Reading-Windows-based-CodePart5.pdf

## Part 6

https://patterndiagnostics.com/Training/Reading-Windows-based-Code-Part6.pdf

## Windows (C and C++)

- Programming Windows, 5th Edition
- ATL Internals
- Windows Graphics Programming: Win32 GDI and DirectDraw
- Introduction to 3D Game Programming with DirectX 12
- Windows via C/C++
- Introducing Windows 7 for Developers
- Mastering Windows 8 C++ for App Development
- Windows System Programming, 4th Edition
- Windows 10 System Programming
- Windows Kernel Programming, 2nd Edition
- Concurrent Programming on Windows
- The Old New Thing
- Fundamentals of Audio & Video Programming for Games
- Software Application Development: A Visual C++, MFC, and STL Tutorial
- Dump2Picture

## The Old New Thing

https://devblogs.microsoft.com/oldnewthing/

The following project illustrates idioms like RAII in the context of Windows API:

## Dump2Picture

https://bitbucket.org/softwarediagnostics/dump2picture

The following Windows C and C++ books are recommended:

- Programming Windows, 5th Edition
- ATL Internals
- Windows Graphics Programming: Win32 GDI and DirectDraw
- Introduction to 3D Game Programming with DirectX 12
- Windows via C/C++
- Introducing Windows 7 for Developers
- Mastering Windows 8 C++ App Development
- Windows System Programming, 4th Edition
- Windows 10 System Programming
- Windows Kernel Programming, 2nd Edition
- Concurrent Programming on Windows
- Fundamentals of Audio & Video Programming for Games
- Software Application Development: A Visual C++, MFC, and STL Tutorial
