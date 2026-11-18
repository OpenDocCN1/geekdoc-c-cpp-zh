

不带 size 参数。[注：下面的默认行为将来可能会更改，这将在替换分配函数时要求替换两个释放函数。——注结束]

要求：ptr 应为空指针，或其值应表示由先前调用 operator new(std::size_t) 或 operator new(std::size_t, std::align_val_t)（可能已被替换）分配且未被中间调用 operator delete 使其失效的内存块地址。

要求：如果实现具有严格指针安全性（6.7.4.3），则 ptr 应为安全派生指针。

要求：如果未提供 alignment 参数，ptr 应由未提供 alignment 参数的分配函数返回。如果提供，alignment 实参应等于返回 ptr 的分配函数所接收的 alignment 实参。如果提供，size 实参应等于返回 ptr 的分配函数所接收的 size 实参。

必需行为：带 size 参数的 operator delete 调用可以更改为调用相应的不带 size 参数的 operator delete，而不影响内存分配。[注：符合要求的实现是让 operator delete(void* ptr, std::size_t size) 简单地调用 operator delete(ptr)。——注结束]

默认行为：带有 size 参数的函数将它们的其他参数转发到相应的不带 size 参数的函数。[注：参见上述 Replaceable: 段落中的注。——注结束]

默认行为：如果 ptr 为空，则不执行任何操作。否则，回收先前调用 operator new 分配的存储。

备注：未指定在什么条件下，此类回收的存储的部分或全部将由后续调用 operator new 或 <cstdlib> 中声明的 aligned_alloc、calloc、malloc 或 realloc 分配。

```cpp
void operator delete(void* ptr, const std::nothrow_t&) noexcept;
void operator delete(void* ptr, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

效果：当来自 new-expression 的 nothrow 定位版本调用的构造函数抛出异常时，实现调用的释放函数（6.7.4.2），用于使 ptr 的值无效。

可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。

要求：ptr 应为空指针，或其值应表示由先前调用 operator new(std::size_t) 或 operator new(std::size_t, std::align_val_t)（可能已被替换）分配且未被中间调用 operator delete 使其失效的内存块地址。

要求：如果实现具有严格指针安全性（6.7.4.3），则 ptr 应为安全派生指针。

要求：如果未提供 alignment 参数，ptr 应由未提供 alignment 参数的分配函数返回。如果提供，alignment 实参应等于返回 ptr 的分配函数所接收的 alignment 实参。

默认行为：分别调用 operator delete(ptr) 或 operator delete(ptr, alignment)。

## 21.6.2.2 数组形式

```cpp
void operator new[](std::size_t size);
void operator new[](std::size_t size, std::align_val_t alignment);
```

效果：new-expression（8.3.4）的数组形式调用的分配函数（6.7.4.1），用于分配 size 字节的存储。第二种形式用于具有 new-扩展对齐的类型，并按指定对齐分配存储。否则调用第一种形式，并分配适当对齐的存储以表示该大小或更小的任何数组对象，前提是该对象的类型不具有 new-扩展对齐。218)

可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。

必需行为：与相应的单对象形式相同。此要求对这些函数的任何替换版本都有约束力。

默认行为：分别返回 operator new(size) 或 operator new(size, alignment)。

```cpp
void operator new[](std::size_t size, const std::nothrow_t&) noexcept;
void operator new[](std::size_t size, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

效果：与上述相同，但这些由 new-expression 的定位版本调用，当 C++ 程序偏好将空指针结果作为错误指示，而不是 bad_alloc 异常时。

可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。

必需行为：返回指向适当对齐存储（6.7.4）的非空指针，否则返回空指针。这些 operator new[] 的每个 nothrow 版本返回的指针，仿佛是从（可能已被替换）相应的非定位函数获取的。此要求对这些函数的任何替换版本都有约束力。

默认行为：分别调用 operator new[](size) 或 operator new[](size, alignment)。如果调用正常返回，则返回该调用的结果。否则，返回空指针。

```cpp
void operator delete[](void* ptr) noexcept;
void operator delete[](void* ptr, std::size_t size) noexcept;
void operator delete[](void* ptr, std::size_t size, std::align_val_t alignment) noexcept;
```

效果：delete-expression 的数组形式调用的释放函数（6.7.4.2），用于使 ptr 的值无效。

可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。如果定义了不带 size 参数的函数，程序也应定义相应的带 size 参数的函数。如果定义了带 size 参数的函数，程序也应定义相应的不带 size 参数的版本。[注：下面的默认行为将来可能会更改，这将在替换分配函数时要求替换两个释放函数。——注结束]

要求：ptr 应为空指针，或其值应表示由先前调用 operator new[](std::size_t) 或 operator new[](std::size_t, std::align_val_t)（可能已被替换）分配且未被中间调用 operator delete[] 使其失效的内存块地址。

要求：如果实现具有严格指针安全性（6.7.4.3），则 ptr 应为安全派生指针。

要求：如果未提供 alignment 参数，ptr 应由未提供 alignment 参数的分配函数返回。如果提供，alignment 实参应等于返回 ptr 的分配函数所接收的 alignment 实参。如果提供，size 实参应等于返回 ptr 的分配函数所接收的 size 实参。

必需行为：带 size 参数的 operator delete[] 调用可以更改为调用相应的不带 size 参数的 operator delete[]，而不影响内存分配。[注：符合要求的实现是让 operator delete[](void* ptr, std::size_t size) 简单地调用 operator delete[](ptr)。——注结束]

默认行为：带有 size 参数的函数将它们的其他参数转发到相应的不带 size 参数的函数。不带 size 参数的函数将它们的参数转发到相应的 operator delete（单对象）函数。

```cpp
void operator delete[](void* ptr, const std::nothrow_t&) noexcept;
void operator delete[](void* ptr, std::align_val_t alignment, const std::nothrow_t&) noexcept;
```

效果：当来自数组 new-expression 的 nothrow 定位版本调用的构造函数抛出异常时，实现调用的释放函数（6.7.4.2），用于使 ptr 的值无效。

可替换：C++ 程序可以定义具有任一函数签名的函数，从而取代 C++ 标准库定义的默认版本。

要求：ptr 应为空指针，或其值应表示由先前调用 operator new[](std::size_t) 或 operator new[](std::size_t, std::align_val_t)（可能已被替换）分配且未被中间调用 operator delete[] 使其失效的内存块地址。

要求：如果实现具有严格指针安全性（6.7.4.3），则 ptr 应为安全派生指针。

要求：如果未提供 alignment 参数，ptr 应由未提供 alignment 参数的分配函数返回。如果提供，alignment 实参应等于返回 ptr 的分配函数所接收的 alignment 实参。

默认行为：分别调用 operator delete[](ptr) 或 operator delete[](ptr, alignment)。

## 21.6.2.3 非分配形式 [new.delete.placement]

这些函数是保留的；C++ 程序不得定义取代 C++ 标准库（20.5.4）中版本的函数。6.7.4 的规定不适用于这些保留的定位形式的 operator new 和 operator delete。

```cpp
void* operator new(std::size_t size, void* ptr) noexcept;
```

返回：ptr。备注：故意不执行其他操作。

[示例：这可用于在已知地址构造对象：void* place = operator new(sizeof(Something)); Something* p = new (place) Something(); —示例结束]

```cpp
void* operator new[](std::size_t size, void* ptr) noexcept;
```

返回：ptr。备注：故意不执行其他操作。

```cpp
void operator delete(void* ptr, void*) noexcept;
```

效果：故意不执行任何操作。要求：如果实现具有严格指针安全性（6.7.4.3），则 ptr 应为安全派生

