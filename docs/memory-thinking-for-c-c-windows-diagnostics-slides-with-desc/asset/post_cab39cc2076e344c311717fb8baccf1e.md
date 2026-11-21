
![](img/59e32c1da541051aee481c0c7a058a67_108_0.png)

Static structure field values are shared between the different objects of the same structure type. They occupy uniquely separate memory cells from the objects' memory.

The code example corresponding to the WinDbg output:

```cpp
struct MyStruct
{
    int field;
    static unsigned shared_field;
} myStruct1, myStruct2;

unsigned MyStruct::shared_field = 123;

myStruct1.field = 0;
myStruct1.shared_field = 123;
myStruct2.field = 1;
```

![](img/59e32c1da541051aee481c0c7a058a67_109_0.png)

Throughout C++ history, there were several ways to initialize variables. Finally, there is some uniform way to do it consistently.

## Old Initialization Ways

```cpp
OuterStruct *pMyStruct;
OuterStruct *pMyStruct = NULL;
OuterStruct *pMyStruct(NULL);
OuterStruct *pMyStruct = nullptr;
```

When we omit an initialization value, a variable is considered uninitialized if its memory belongs to certain memory classes, such as stack. For static memory, it may be default-initialized with zero memory values.

The code example:

```cpp
OuterStruct *pMyStruct;
OuterStruct *pMyStruct = NULL;
OuterStruct *pMyStruct(NULL);
OuterStruct *pMyStruct = nullptr;
```

![](img/59e32c1da541051aee481c0c7a058a67_111_0.png)

When we use the new way of initialization in modern C++, we can use empty {} to signal default initialization even for stack memory.

The code example:

```cpp
OuterStruct *pMyStruct{};
OuterStruct *pMyStruct{NULL};
OuterStruct *pMyStruct{nullptr};
OuterStruct *pMyStruct{&myStruct};
```

## Uniform Structure Initialization

```cpp
struct OuterStructA
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStructA {1, {2, 3}, {4}};
```

```cpp
struct OuterStructB
{
    int field1{1};
    struct InnerStruct1
    {
        int field1{2};
        int field2{3};
    } field2;
    struct InnerStruct2
    {
        int field{4};
    } field3;
} myStructB;
```

It is possible to uniformly initialize the structure outside or provide default field initializers in the structure definition.

The code example:

```cpp
struct OuterStructA
{
    int field1;
    struct InnerStruct1
    {
        int field1;
        int field2;
    } field2;
    struct InnerStruct2
    {
        int field;
    } field3;
} myStructA {1, {2, 3}, {4}};
```

```cpp
struct OuterStructB
{
    int field1{1};
    struct InnerStruct1
    {
        int field1{2};
        int field2{3};
    } field2;
    struct InnerStruct2
    {
        int field{4};
    } field3;
} myStructB;
```

## Static Field Initialization

```cpp
struct MyStruct
{
    int field;
    inline static unsigned shared_field{123};
} myStruct1, myStruct2;

// unsigned MyStruct::shared_field = 123;

myStruct1.field = 0;
myStruct1.shared_field = 123;
myStruct2.field = 1;
```

The latest C++ standards allow static field initialization inside the structure definition instead of the classic C++ ways of outside initialization (shown in comments).

The code example:

```cpp
struct MyStruct
{
    int field;
    inline static unsigned shared_field{123};
} myStruct1, myStruct2;

// unsigned MyStruct::shared_field = 123;

myStruct1.field = 0;
myStruct1.shared_field = 123;
myStruct2.field = 1;
```

![](img/59e32c1da541051aee481c0c7a058a67_114_0.png)

Type names may be long or inconvenient. There are some ways to construct easier type names.

![](img/59e32c1da541051aee481c0c7a058a67_115_0.png)

The code example:

```cpp
#define TRUE 1
#define BYTE unsigned char
#define PBYTE unsigned char *
#define PMyStruct struct MyStruct *
```

## Old Way

```cpp
typedef unsigned char BYTE;
typedef unsigned char *PBYTE;
typedef unsigned char BYTE, *PBYTE;
typedef struct {} MyStruct, *MyStruct;
```

The code example:

```cpp
typedef unsigned char BYTE;
typedef unsigned char *PBYTE;
typedef unsigned char BYTE, *PBYTE;
typedef struct {} MyStruct, *MyStruct;
```

## New Way

- using BYTE = unsigned char;
- using PBYTE = unsigned char *;
- using MyStruct = struct {};

The code example:

```cpp
using BYTE = unsigned char;
using PBYTE = unsigned char *;
using MyStruct = struct {};
```

![](img/59e32c1da541051aee481c0c7a058a67_118_0.png)

What memory storage is used to store values ultimately influences program behavior and possible defects.

## Overview

- Global (link)
- TU static (file)
- Function static
- Local (stack)
- Dynamic (heap)
- Local-dynamic (stack → heap)
- In-place (allocator)
- Polymorphic (allocator)

Here, we show the list of different storage types and talk about them in detail later. We cover the polymorphic allocators in the next edition.

![](img/59e32c1da541051aee481c0c7a058a67_120_0.png)

When a function is called, a stack frame is allocated in the thread stack memory region to hold local variables' values.

![](img/59e32c1da541051aee481c0c7a058a67_121_0.png)

Since the stack frame memory values can be overwritten after the return from the function by subsequent function calls, local variable values have definite values only during the function call where they were initialized.

The code examples corresponding to the memory diagrams.

Before calling the `foo` function, the memory values below the current stack frame are undefined:

```cpp
int *p = foo();
int i = *p;
bar();
int j = *p;
```

When we enter the `foo` function, the corresponding stack frame is created. The function code also initializes the local variable `a` with 0 value. The function also returns the stack address of that local variable:

```c
int *foo()
{
    int a = 0;
    return &a;
}
```

In the caller, we save that value at that address in the `i` variable. Then we call the `bar` function:

```cpp
int *p = foo();
int i = *p;
bar();
int j = *p;
```

When we enter the `bar` function, the corresponding stack frame is created. The function code also initializes the local variable `a` with 1. Coincidentally, the variable `a` occupies the same stack memory location as the local variable `a` in the previous `foo` function call:

```c
void bar()
{
    int a = 1;
}
```

Upon the return from the `bar` function, we dereference the same `p` address but get a different value:

```cpp
int *p = foo();
int i = *p;
bar();
int j = *p;
assert(i == j);
```

![](img/59e32c1da541051aee481c0c7a058a67_123_0.png)

Please don't forget that stack frame memory for all function local variables is allocated at the entrance of the function, but individual variables may be initialized at a later time.

The code example corresponding to the memory diagram:

```cpp
foo(1);
```

When we enter the foo function, the allocated stack frame includes the local variable c, which is initially uninitialized:

```cpp
void foo(int i)
{
    ...
    ...
}
```

If the value of the i function parameter is positive, the initialization of the local variable c is skipped, and the assertion is failed:

```cpp
void foo(int i)
{
    int a = 0;
    {
        int b = 0;
    }
    if (i)
        goto end;
    int c = 0x78563412;
end:
}
assert(c == 0x78563412);
}
```

![](img/59e32c1da541051aee481c0c7a058a67_125_0.png)

It is possible to explicitly allocate memory on the thread stack, for example, for some variable-length array storage. However, be aware of the possible stack overflow.

- Microsoft-specific _malloca / _freea
  https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/malloca
- deprecated _alloca
  https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/alloca

## Dynamic Allocation (C-style)

- Persistent across function calls
- (m|c|re)alloc
- free
- Can be replaced

There are some advantages to a dynamic memory allocation compared to a local stack allocation. The allocated memory and its values persist across function calls. Since allocations are implemented by library calls, they can be replaced with other libraries and custom code that provides debugging capabilities for tracking memory allocations and deallocations, as well as other checks.
