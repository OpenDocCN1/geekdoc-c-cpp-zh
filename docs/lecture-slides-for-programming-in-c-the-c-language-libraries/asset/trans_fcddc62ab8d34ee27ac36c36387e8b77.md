

- 考虑以下代码：

```cpp
void add(float* a, float* b, float* c) {
  for (int i = 0; i < 1024; ++i) {
    a[i] = b[i] + c[i];
  }
}
```

- 如果编译器仅能看到这段代码，则仅对该函数中的循环进行向量化是不合法的
- a 可能与 b 或 c 别名（即，a、b 和 c 所指向的存储可能重叠）
- 在这种情况下，循环的顺序执行和并行执行将产生不同的结果
- 编译器所能做的最佳可能是：
    - 为循环生成两个不同版本的代码，一个用于别名情况（不进行向量化），另一个用于无别名情况（进行向量化）
    - 发出运行时别名检查，以决定执行哪个版本的循环代码
- 此解决方案并非理想，因为它会带来运行时检查的开销并导致代码体积增大

有时，能够向编译器指示不会发生别名是非常有益的（这样编译器就能更好地优化代码）

虽然这不是 C++ 标准的一部分，但一些编译器支持为此目的提供的特殊关键字；例如：

- GCC 和 Clang 支持 __restrict__ 关键字
- MSVC 支持 __restrict 关键字

该关键字可应用于指针或引用

在声明受限指针/引用 p 的块执行期间，如果通过 p（直接或间接）可访问的某个对象以任何方式被修改，则该块中对该对象的所有访问都必须通过 p（直接或间接）进行

只有在确定不会发生别名时才使用 __restrict__ 很重要；否则，代码行为可能不正确

示例：

```cpp
void func(int* __restrict__ p, int* __restrict__ q) {
    // compiler can safely assume that any data modified through p
    // will only be accessed through p; and similarly for q
    // thus, data pointed to by p and q cannot overlap
    // ... (code modifies data pointed to by p and q)
}
```

## 非连续内存访问

- 向量加载/存储操作通常读写连续的内存块（且适当对齐）
- 非连续数据通常需要多条指令才能读写
- 具有非连续内存访问的代码示例：

```
// in loop, array elements accesses with stride 2
for (int i = 0; i < n; i += 2) {
    c[i] = a[i] + b[i];
}
```

- 有时，可以通过在内存中为数据选择不同的布局（例如，结构体数组（array of structs）和 分离数组（struct of arrays））来解决非连续内存访问问题
- 其他时候，可以通过重构代码以不同顺序执行计算来解决该问题

## 数据对齐

- 出于性能考虑，向量加载和存储操作通常对数据对齐施加限制
- 通常，n 字节寄存器的向量加载或存储的目标地址需要按 n 字节边界对齐
- 对于某些架构，这种对齐是严格要求（即，如果数据未对齐，代码将无法工作）
- 对于其他架构，这种对齐并非严格要求，但如果数据未对齐，可能会带来显著的性能惩罚
- 因此，只要可能，就应适当对齐数据很重要
- 此外，为了让编译器以最有效的方式进行向量化，让编译器知道数据何时适当对齐也很重要

- 有时无法或不切实际地避免未对齐的数据
- 在这种情况下，仍然可以进行部分向量化
- 剥离循环中数据未对齐的前几次迭代，并使用标量操作处理数据
- 根据需要剥离循环中数据不足以填充向量寄存器的最后几次迭代，并使用标量操作处理数据
- 对其余迭代使用向量操作
- 与数据大小为向量大小倍数且已正确对齐的情况相比，上述方法可能更慢且代码体积更大
- 或者，可以在数据前和/或后添加填充，以确保填充后的数据适当对齐且为向量长度的倍数，但这种方法通常不切实际

- 对于非堆分配，可以使用 **alignas** 限定符来控制对象的对齐
- 对于堆分配，可以使用 `std::aligned_alloc` 分配特定对齐的内存
- 可以使用 `std::free` 释放由 `std::aligned_alloc` 分配的内存
- 示例：

```cpp
#include <cassert>
#include <cstdlib>
#include <cstdint>

int main() {
    alignas(4096) static char buffer[65536];
    static_assert(alignof(buffer) == 4096);
    float* fp = static_cast<float*>(
        std::aligned_alloc(4096, sizeof(float)));
    if (!fp) {return 1;}
    assert(!(reinterpret_cast<intptr_t>(fp) % 4096));
    std::free(fp);
}
```

## 告知编译器数据对齐

- 为了便于编译器进行更有效的向量化，在代码中指示数据对齐很重要
- 不幸的是，C++ 标准未提供此机制
- 一些编译器（如 GCC 和 Clang）支持名为 `__builtin_assume_aligned` 的内置函数，可用于指示对齐
- `__builtin_assume_aligned` 的声明如下：

    `void* __builtin_assume_aligned(const void *p, size_t align, ...);`

- 该函数仅返回其第一个参数 p，并允许编译器假设返回的指针至少按 `align` 字节对齐（在使用两个参数调用时）
- 示例：

    ```cpp
    void func(float* a, float* b, int n) {
      // *a and *b can be assumed aligned to 64-byte boundary
      a = static_cast<float*>(__builtin_assume_aligned(a, 64));
      b = static_cast<float*>(__builtin_assume_aligned(b, 64));
      for (int i = 0; i < n; ++i) { /* ... */ }
    }
    ```

- 对于不支持 `__builtin_assume_aligned` 的编译器，需要寻找其他方法

- 向量化通常可以提供显著的加速（在某些情况下与向量化因子成线性关系），但需要考虑开销
- 向量循环体可能比其标量形式更大，因为可能需要更复杂的操作，从而增加代码体积
- 向量循环可能具有更高的启动开销，以准备向量化执行
- 如果别名是潜在问题，则需要运行时别名检查的开销
- 向量指令可能需要更多周期

- 源代码：

```cpp
#include <cstddef>

template <std::size_t n, class T>
void add(const T (&a)[n], T (&b)[n]) {
    for (int i = 0; i < n; ++i) {
        b[i] += a[i];
    }
}
```

- 由于 a 和 b 可能被别名，编译器必须生成能够正确处理别名情况（以及非别名情况）的代码
- 通常，会生成在运行时测试别名的代码，并使用结果来决定使用别名情况的代码还是非别名情况的代码
- 由于编译器不知道 a 和 b 的对齐方式，必须生成能够处理任何有效对齐的代码

- 源代码：

```cpp
#include <cstddef>

template <std::size_t n, class T>
void add(const T (&__restrict__ a)[n],
     T (&__restrict__ b)[n]) {
    for (int i = 0; i < n; ++i) {
        b[i] += a[i];
    }
}
```

- 编译器可以假设不存在别名（由于使用了 __restrict__）
- 由于编译器不知道 a 和 b 的对齐方式，必须生成能够处理任何有效对齐的代码

## 向量化示例（版本 3）

### 源代码：

```cpp
#include <cstddef>

template <std::size_t n, std::size_t align, class T>
void add(const T (&__restrict__ a)[n],
         T (&__restrict__ b)[n]) {
    const T* ap = static_cast<const T*>(__builtin_assume_aligned(&a, align));
    T* bp = static_cast<T*>(__builtin_assume_aligned(&b, align));
    for (int i = 0; i < n; ++i) {
        bp[i] += ap[i];
    }
}
```

编译器可以假设不存在别名（由于使用了 __restrict__）和对齐（由于使用了 __builtin_assume_aligned）

针对以下情况生成的向量化循环代码：

add<65536, 16 * alignof(float), float>：

```
12 .L2:
13     vmovaps (%rsi,%rax), %ymm0
14     vaddps (%rdi,%rax), %ymm0, %ymm0
15     vmovaps %ymm0, (%rsi,%rax)
16     addq $32, %rax
17     cmpq $262144, %rax
18     jne .L2
```

