

可从与注册它不同的线程中调用已注册的函数，因此已注册的函数不应依赖于具有线程存储期的对象的标识。在调用已注册的函数后，quick_exit 应调用 _Exit(status)。[注：标准文件缓冲区不会被刷新。——注结束]

另请参见：3.6, 3.6.4, ISO C 7.22.4.

## 18.6 动态内存管理 [support.dynamic]

1 头文件 <new> 定义了若干用于管理程序中动态存储分配的函数。它还定义了用于报告存储管理错误的组件。

### 18.6.1 头文件 <new> 概要 [new.syn]

```
namespace std {
class bad_alloc;
class bad_array_new_length;
enum class align_val_t : size_t {};
struct nothrow_t { explicit nothrow_t() = default; };
extern const nothrow_t nothrow;
using new_handler = void (*);
new_handler get_new_handler() noexcept;
new_handler set_new_handler(new_handler new_p) noexcept;

// 18.6.4, pointer optimization barrier
template <class T> constexpr T* launder(T* p) noexcept;

// 18.6.5, hardware interference size
static constexpr size_t hardware_destructive_interference_size = implementation-defined;
static constexpr size_t hardware_constructive_interference_size = implementation-defined;
}

void* operator new(std::size_t size);
void* operator new(std::size_t size, std::align_val_t alignment);
void* operator new(std::size_t size, const std::nothrow_t&) noexcept;
void* operator new(std::size_t size, std::align_val_t alignment,
const std::nothrow_t&) noexcept;

void operator delete(void*) noexcept;
void operator delete(void* ptr, std::size_t size) noexcept;
void operator delete(void* ptr, std::align_val_t alignment) noexcept;
void operator delete(void* ptr, std::size_t size, std::align_val_t alignment) noexcept;
void operator delete(void* ptr, std::nothrow_t&) noexcept;
void operator delete(void* ptr, std::align_val_t alignment,
const std::nothrow_t&) noexcept;

void* operator new[](std::size_t size);
void* operator new[](std::size_t size, std::align_val_t alignment);
void* operator new[](std::size_t size, const std::nothrow_t&) noexcept;
void* operator new[](std::size_t size, std::align_val_t alignment,
const std::nothrow_t&) noexcept;

void operator delete[](void*) noexcept;
void operator delete[](void* ptr, std::size_t size) noexcept;
void operator delete[](void* ptr, std::align_val_t alignment) noexcept;
void operator delete[](void* ptr, std::size_t size, std::align_val_t alignment) noexcept;
void operator delete[](void* ptr, std::nothrow_t&) noexcept;
void operator delete[](void* ptr, std::align_val_t alignment,
const std::nothrow_t&) noexcept;
```

```
void* operator new(std::size_t size, void* ptr) noexcept;
void* operator new[](std::size_t size, void* ptr) noexcept;
void* operator delete(void* ptr, void*) noexcept;
void* operator delete[](void* ptr, void*) noexcept;
```

另请参见：1.7, 3.7.4, 5.3.4, 5.3.5, 12.5, 20.10.

### 18.6.2 存储分配和释放 [new.delete]

1 除非另有规定，否则 3.7.4 的规定适用于 operator new 和 operator delete 的库版本。如果传递给这些函数中的任何一个的对齐参数的值不是有效的对齐值，则行为未定义。

### 18.6.2.1 单对象形式 [new.delete.single]

```
void* operator new(std::size_t size);
void* operator new(std::size_t size, std::align_val_t alignment);
```

- 1 效果：由 new-表达式（5.3.4）调用以分配 size 字节存储的分配函数（3.7.4.1）。第二种形式用于具有新扩展对齐的类型，并按指定对齐分配存储。否则调用第一种形式，并分配适当对齐的存储以表示该大小的任何对象，前提是该对象的类型不具有新扩展对齐。
- 2 可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。
- 3 要求的行为：返回指向适当对齐存储（3.7.4）的非空指针，否则抛出 bad_alloc 异常。此要求对这些函数的任何替换版本都有约束力。
- 4 默认行为：
  - (4.1) — 执行一个循环：在循环中，函数首先尝试分配请求的存储。该尝试是否涉及调用 C 标准库函数 malloc 或 aligned_alloc 未指定。
  - (4.2) — 如果尝试成功，则返回指向分配存储的指针。否则，如果当前 new_handler（18.6.3.5）是空指针值，则抛出 bad_alloc。
  - (4.3) — 否则，函数调用当前 new_handler 函数（18.6.3.3）。如果被调用的函数返回，则循环重复。
  - (4.4) — 当分配请求存储的尝试成功，或被调用的 new_handler 函数不返回时，循环终止。

```
void* operator new(std::size_t size, const std::nothrow_t&) noexcept;
void* operator new(std::size_t size, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

- 5 效果：与上述相同，只不过当 C++ 程序倾向于将空指针结果作为错误指示，而不是 bad_alloc 异常时，这些函数由 new-表达式的定位版本调用。
- 6 可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。
- 7 要求的行为：返回指向适当对齐存储（3.7.4）的非空指针，否则返回空指针。这些 operator new 的每个 nothrow 版本返回的指针仿佛是从（可能已替换的）相应非定位函数获得的。此要求对这些函数的任何替换版本都有约束力。
- 8 默认行为：分别调用 operator new(size) 或 operator new(size, alignment)。如果调用正常返回，则返回该调用的结果。否则，返回空指针。
- 9 [ 示例：
```
T* p1 = new T; // throws bad_alloc if it fails
T* p2 = new(nothrow) T; // returns nullptr if it fails
```
— 示例结束]

```
void operator delete(void* ptr) noexcept;
void operator delete(void* ptr, std::size_t size) noexcept;
void operator delete(void* ptr, std::align_val_t alignment) noexcept;
void operator delete(void* ptr, std::size_t size, std::align_val_t alignment) noexcept;
```

- 10 效果：由 delete-表达式调用以使 ptr 的值无效的释放函数（3.7.4.2）。
- 11 可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。如果定义了没有 size 参数的函数，程序也应定义带有 size 参数的相应函数。如果定义了带有 size 参数的函数，程序也应定义不带 size 参数的相应版本。[注：下面的默认行为未来可能会更改，这将要求在替换分配函数时同时替换两个释放函数。——注结束]
- 12 要求：ptr 应为空指针，或其值应表示由先前调用的（可能已替换的）operator new(std::size_t) 或 operator new(std::size_t, std::align_val_t) 分配的内存块的地址，且该内存块未被中间调用的 operator delete 使其无效。
- 13 要求：如果实现具有严格指针安全（3.7.4.3），则 ptr 应为安全派生的指针。
- 14 要求：如果没有对齐参数，ptr 应由不带对齐参数的分配函数返回。如果存在，对齐参数应等于返回 ptr 的分配函数所接收的对齐参数。如果存在，size 参数应等于返回 ptr 的分配函数所接收的 size 参数。
- 15 要求的行为：带有 size 参数的 operator delete 调用可以更改为调用不带 size 参数的相应 operator delete，而不影响内存分配。[注：符合要求的实现是 operator delete(void* ptr, std::size_t size) 简单地调用 operator delete(ptr)。——注结束]
- 16 默认行为：带有 size 参数的函数将其其他参数转发到不带 size 参数的相应函数。[注：参见上述可替换段落中的注。——注结束]
- 17 默认行为：如果 ptr 为空，则不执行任何操作。否则，回收之前调用 operator new 分配的存储。
- 18 备注：未指定在什么条件下，此类回收的存储的部分或全部将由后续对 operator new 或 <cstdlib> 中声明的 aligned_alloc、calloc、malloc 或 realloc 的调用分配。

```
void operator delete(void* ptr, const std::nothrow_t&) noexcept;
void operator delete(void* ptr, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

- 19 效果：当 new-表达式的 nothrow 定位版本调用的构造函数抛出异常时，由实现调用以使 ptr 的值无效的释放函数（3.7.4.2）。
- 20 可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。
- 21 要求：ptr 应为空指针，或其值应表示由分配的内存块的地址

