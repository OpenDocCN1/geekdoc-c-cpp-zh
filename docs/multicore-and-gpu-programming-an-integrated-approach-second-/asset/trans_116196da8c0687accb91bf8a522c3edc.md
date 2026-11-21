

进入目标区域时递增，退出时递减。当计数归零时，设备端副本将被删除。

引用计数对全局/静态数据无关紧要，因为在这种情况下它等同于无限大。

在清单 8.34 的示例中，当程序计数器到达第 8 行且并行区域完成时，a、b 和 c 数组的引用计数将递减至零，其设备内存副本将被删除。

如果我们希望重用计算结果，这可能是一种不希望的行为。因此，如果能够手动控制设备端的分配和释放，将是有益的。

这就是 target enter data 和 target exit data 指令对的目标。它们旨在围绕任何 target 构造，分别提供分配和释放控制。应当注意的是，这些指令不像代码块的花括号那样工作：它们不需要成对出现，并且可以有多个实例，具体取决于需要放入或移出设备数据环境的内容。

最后，第三个名为 target update 的指令可以在 target data 或 target enter data 和 target exit data 对构造内部使用，以在用户选择的执行点同步设备端数据到主机端数据。它伴有 to 和/或 from 子句，用于控制更新的方向。

例如，以下代码在清单 8.34 的基础上实现了 \(\vec{a} \cdot \left(\vec{a} + \vec{b}\right)\) 向量运算：

## 清单 8.35：涉及向量的多阶段设备计算。

```cpp
// File : vectorAdd2.cpp
int a[N], b[N], c[N], d[N];
d[0] = 0;

#pragma omp target enter data map(to:a,b,d) map(alloc:c)

#pragma omp target teams distribute parallel for
for (int i = 0; i < N; i++)
    c[i] = a[i] + b[i];

#pragma omp target update from(c)

#pragma omp target exit data map(delete:b)

#pragma omp target teams
{
#pragma omp distribute parallel for reduction(+:d[0])
    for (int i = 0; i < N; ++i)
        d[0] += a[i] * c[i];
}

#pragma omp target exit data map(from:d) map(release:a,c)
...
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_779_0.png)

## 图 8.13

清单 8.35 的逐步跟踪，以及 OpenMP 指令在处理两个向量 a = b = (1, 2, 3) 时如何影响数据环境。仅显示向量的第一个元素。

上述代码的一个显著特点是，计算的标量结果被定义为一个元素的数组（第 2 行的 d）。这允许主机在第 22 行使用 target exit data 指令检索结果。15

在第 5 行，target enter data 指令在设备上分配 a、b、c 和 d 数组，并复制主机上 a、b 和 d 值的内容。当 teams 指令从第 7 行开始执行时，N 的值会被复制过去。

第 11 行将 c 的更新值复制回主机，然后在第 13 行将 b 从设备上释放。

d[0] 中的最终结果由第 22 行检索，该行还会递减 a 和 c 的引用计数。如果这些计数达到 0，设备数据将被删除。

图 8.13 显示了这些 pragma 在处理一组小向量时对主机和设备数据环境的影响。

上述列出的 map 类型不能随意与任何 target data 指令一起使用。表 8.2 总结了合法的配对。

## 表 8.2 target+ 指令及其 map 子句中允许的 map 类型。

| 映射类型 | target | target data | target enter data | target exit data |
| :--- | :--- | :--- | :--- | :--- |
| to | X | X | X | |
| from | X | X | | X |
| tofrom | X | X | | |
| alloc | X | X | X | |
| release | | X | | X |
| delete | | | | X |

map 子句中的列表可以包含数组和结构体字段。如果变量是一个结构体，则将其视为所有成员都是列表的一部分。然而，这可能不够，如下例所示：

```cpp
struct Measure
{
    int N;
    float *data;
};

Measure inData, outData;

#pragma omp target data map(to:inData) map(to:outData)
#pragma omp target teams distribute parallel for
for (int i = 0; i < inData.N; ++i)
    outData.data[i] = inData.data[i] + 2;

...
```

上述 for 循环在执行时可能导致非法设备内存访问错误。16 问题是，通过指针访问的数据的大小（上述的 inData.data 和 outData.data）不是变量定义的一部分，并且可能直到运行时才知道。因此，必须以某种方式声明要映射的数组的大小：这就是数组节发挥作用的地方。

数组节是数组的一个子集，从任意非负偏移量开始，甚至可能涉及非连续元素。数组节超越了仅处理指针访问数据的范畴，允许在映射过程中传输数组的任何部分到设备（及返回）。map 子句可以接受数组名称以及起始索引/偏移量、要映射的节的长度和步长作为参数，使用以下语法替代方案：

```
array[start_offset : length : stride] or
array[start_offset : length : ] or
array[start_offset : length ] or
array [ start_offset : : stride ] or
array [ start_offset : ] or
array [ start_offset : : ] or
array [ : length : stride ] or
array [ : length : ] or
array [ : : stride ] or
array [ : length ] or
array [ : stride ]
array [ : ]
array [ : ]
```

上述内容可以扩展到多维数组，为每个维度指定偏移量、长度和步长。

在缺少 start_offset 和/或 stride 的替代方案中，它们分别被假定为零和一。如果省略 length，则默认为表达式 [length-start/offset] stride

例如，子句

```
int data[N];
#pragma omp ... map(data[ : N/2 : 2] )
```

将把数组 data 的一半元素映射到设备上，即 data[0]、data[2]、data[4] 等。在撰写本文时，GNU 编译器尚不支持该语法的 stride 组件，这是 OpenMP 5.0 新增的功能。

应当强调，使用数组节不会改变数组在设备上的访问方式（关于所使用的偏移量和限制）。如果移除 pragma 并让代码在主机上顺序运行，语句和表达式应保持有效，这符合 OpenMP 的设计理念。

这一特性掩盖了这样一个事实：OpenMP 可以根据映射规范微调设备内存分配，从而消除了在设备上拥有与主机大小匹配的数组的需求。这对于通常内存受限的设备来说可能至关重要，尤其是与主机相比时。

下面扩展了清单 8.34 的向量加法示例，以展示如何使用数组节来控制设备内存占用：

## 清单 8.36：使用数组节的分段设备向量加法。

```cpp
1 // File : vectorAdd3.cpp
2
3 const int N=100;
4 const int chunk=10;
5
6 for(int off=0; off<N; off+=chunk)
7 #pragma omp target teams distribute parallel for map(to:a[off:chunk] -> [b:off:chunk]) map(from:c[off:chunk])
8 for(int i=0;i<chunk;i++)
9 c[off+i] = a[off+i]+b[off+i];
10 ...
```

上述代码中的外层循环控制了由第 7 行指令映射到设备的数组节的偏移量。尽管在第 9 行的语句中达到了索引 N-1，但分配在设备上的数组仅长度为 chunk 个元素。

最后，我们可以通过依赖统一内存机制来变得“懒惰”（或聪明）。通过加入以下指令：

```
#pragma omp requires unified_shared_memory
```

我们正在强制编译器使用托管内存（参见第 6.7.4.2 节了解这是什么），使所有传输都隐式且按需进行。唯一的缺点是，我们放弃了显式映射对内存传输提供的部分精细控制，而这种控制可能有助于获得更好的性能。

requires 指令必须出现在文件作用域中，位于任何 target 指令之前，并且出现在项目的所有编译单元中。所有变量（无论作用域如何）都成为一个统一虚拟内存空间的一部分，因此即使是全局/静态变量也可以在 target 构造中访问，而无需使用 declare target 指令。

## 8.9.3 CUDA 互操作性

使用像 CUDA 这样的设备特定开发平台可以为程序员提供大量加速库函数，例如 CUBLAS、nvGRAPH、CUFFT 等。能够在 CUDA 和 OpenMP 之间切换，将使人能够同时利用 OpenMP 指令的便利性和 CUDA 库函数的性能。

如果使用前一节提到的 requires unified_shared_memory 指令，这是一个容易解决的问题。在这里，我们将探讨手动处理 CUDA 和 OpenMP 分配数据的替代方案。

这样做需要使用两个子句：

- is_device_ptr( list_of_pointers ): 可用作 target 指令的一部分，以建立对 CUDA 分配数据的 OpenMP 访问。例如：

## 清单 8.37：使用 OpenMP 在由显式 CUDA 调用管理的设备上添加两个向量。

```cpp
// File : vectorAdd_cuda.cu
...
// unique_ptr<float[]> ha, hb, hc;
float *da, *db, *dc; // host (h*) and device (d*) pointers
...
// host memory allocation
ha = make_unique<float[]>(N);
hb = make_unique<float[]>(N);
hc = make_unique<float[]>(N);
...
// device memory allocation
cudaMalloc( (void **)&da, sizeof( float ) * 8 );
cudaMalloc( (void **)&db, sizeof( float ) * 8 );
```

