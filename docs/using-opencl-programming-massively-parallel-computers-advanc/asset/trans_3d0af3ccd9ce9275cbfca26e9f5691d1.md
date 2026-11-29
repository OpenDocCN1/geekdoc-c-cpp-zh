

| OpenCL C | API 类型 |
| --- | --- |
| charn | cl_charn |
| ucharn | cl_ucharn |
| shortn | cl_shortn |
| ushortn | cl_ushortn |
| intn | cl_intn |
| uintn | cl_uintn |
| longn | cl_longn |
| ulongn | cl_ulongn |
| floatn | cl_floatn |

表 2.2: OpenCL C 中可用的矢量数据类型及其在 C/C++ API 中的对应项列表

部分内容在第 3.1 节中。

## 2.11.5. 矢量数据类型和常用函数

OpenCL 定义了多种矢量数据类型。矢量数据类型允许以自然的方式表示各种计算问题中使用的数据。这些类型的存在还允许硬件供应商创建加速矢量运算的设备。每个在 API 中都有对应项的基本数据类型都有其伴随的矢量类型。

矢量数据类型列于表 2.2。$n$ 可以是 2、3、4、8、16，表示矢量的大小。请注意，矢量按 2 的幂次字节对齐，因此三维矢量实际上是四维矢量，`cl_int3` 等名称实际上指的是 `cl_int4`。为了从内核中正确访问打包的矢量，可以使用函数 `vloadn` 和 `vstore3`。

`vloadn` 和 `vstore3` 的示例用法在示例内核函数 `normalization` 中，可以在清单 2.62 中看到。该内核对给定数组中的每个矢量进行归一化。输入和输出的矢量数组采用打包格式，因此数据未对齐。它只是按 $v_1.x, v_1.y, v_1.z, v_2.x, v_2.y, \dots, v_n.x, v_n.y, v_n.z$ 存储在内存中。函数 `vload3` 将未对齐的矢量转换为对齐的矢量，以便可以将其复制到 `float3`。下一步使用内置函数 `normalize`，它对给定的矢量进行归一化。最后的操作使用 `vstore3` 将结果存储回打包的矢量数组。

```
gentypen vloadn(size_t offset, const mempool gentype *p);
Read vectors from a pointer to memory. The mempool can be `constant`, `local`, `global` or `private`.
```

矢量数据类型允许在 OpenCL 程序中进行非常方便的矢量操作。所有基本矢量操作都已实现。使用矢量数据类型的示例内核可以在清单 2.63 中看到。请注意，该内核实现了许多模拟程序的片段——将速度乘以某个时间差后添加到位置。

```
vstoren
void vstoren(gentypen data, size_t offset, mempool gentype *p);
Write sizeof(gentypen) bytes to memory. The mempool can be constant,
local, global or private.
```

```
kernel void normalization(global float2 *v) {
    const size_t i = get_global_id(0);
    float3 vp = vload3(i, v);
    vp = normalize(vp);
    vstore3(vp, i, v);
}
```

清单 2.62: 使用内置矢量函数 vload 和 vstore 的示例内核

```
normalize
floatn normalize(floatn p);
Normal vector length 1.
```

```
kernel void simulation(global float2 *positions, global float2 *velocities,
                       float dt) {
    const size_t i = get_global_id(0);
    positions[i] = positions[i] + velocities[i] * dt;
}
```

清单 2.63: 使用 float2 的内核

```
cl_float2 positions[4];
cl_float2 velocities[4];
size_t array_size = sizeof(cl_float2) * 4;
cl_float dt = 0.1;
```

清单 2.64: 矢量数组的定义

主机可以按清单 2.64 所示的方式声明矢量数组。这适用于 C 和 C++。矢量元素可以使用坐标名称访问，如清单 2.65 所示，也可以使用坐标索引访问，如清单 2.66 所示。

OpenCL 标准定义了一组内置函数。其中大多数函数与标准数学库中的相同，因此无需在此处描述。用于向内核公开 NDRange 信息的函数已在第 2.9.1 节中介绍。与 C 的一个重大区别是，OpenCL 为矢量函数扩展了标准 C API。矢量方面的重大区别已列于表 2.3 并简要描述。

这些函数中的每一个都有带 _f3_ 前缀的版本。快速函数可能比标准函数更快，但它们不保证相同的精度级别。

```
for (i = 0; i < 4; i++) {
    positions[i].x = 0.5 * i;
    positions[i].y = 0.5 * i;
    velocities[i].x = 0.5 * std::sin(i);
    velocities[i].y = 0.5 * std::cos(i);
}
```

清单 2.65: 按坐标名称使用矢量类型 – 主机代码

```
for (i = 0; i < 4; i++) {
    positions[i].s[0] = 0.5 * i;
    positions[i].s[1] = 0.5 * i;
    velocities[i].s[0] = 0.5 * sin(i);
    velocities[i].s[1] = 0.5 * cos(i);
}
```

清单 2.66: 按元素索引使用矢量类型 – 主机代码

| OpenCL C 函数 | 简要描述 |
| --- | --- |
| cross | 计算两个 3 维或 4 维矢量的叉积。 |
| dot | 计算因子的点积 |
| distance | 返回 n 维空间中两点之间的欧几里得距离 |
| length | 返回矢量的长度 |
| normalize | 返回归一化的矢量，即方向与原始矢量相同但长度为 1 的矢量。 |

表 2.3: 一些 OpenCL C 矢量函数列表。

| OpenCL C 函数 | 简要描述 |
| --- | --- |
| isnan | 检查参数是否为 NaN |
| isinf | 检查参数是否为无穷大（正或负） |
| isfinite | 检查参数是否为有限值 |
| vloadn | 从打包缓冲区加载对齐的 n 分量矢量值 |
| vstore | 将对齐的 n 分量矢量存储到打包缓冲区 |
| degrees | 将弧度转换为角度 |
| radians | 将角度转换为弧度 |

表 2.4: 针对 float 的其他 OpenCL C 函数列表。

其他有用函数列于表 2.4。

## 2.11.6. 同步函数

OpenCL 允许内核实例（工作项）在工作组内同步。只有一个同步函数：barrier。该函数必须在组内的所有工作项上执行。它会阻塞操作，直到每个工作项都到达它。它还确保全局或本地内存上的内存一致性。该函数将标志作为参数，用于选择必须刷新哪些内存。该参数可以是 CLK_LOCAL_MEM_FENCE、CLK_GLOBAL_MEM_FENCE 中的一个或多个值。

```
barrier

void barrier(cl_mem_fence_flags flags);

All work-items in a work-group executing the kernel on a processor must execute this function before any are allowed to continue execution beyond the barrier.
```

```
mem_fence

void mem_fence(cl_mem_fence_flags flags);

Orders loads and stores of a work-item executing a kernel.
```

```
read_mem_fence

void read_mem_fence(cl_mem_fence_flags flags);

Read memory barrier that orders only loads.
```

```
write_mem_fence

void write_mem_fence(cl_mem_fence_flags flags);

Write memory barrier that orders only stores.
```

"barrier" 函数在其他并行标准中也很常见，因此经验丰富的程序员使用起来很直观。该函数的示例用法在第 2.11.7 节中显示，因此此处不再显示其他示例。

OpenCL 还允许在程序中显式使用内存栅栏函数。这些函数允许在运行时对内存操作进行排序。barrier 和 fence 之间的区别在于，barrier 同步工作组中的每个工作项，而内存栅栏仅同步指定的内存操作。有三个内存栅栏操作可同步本地 (CLK_LOCAL_MEM_FENCE) 或全局 (CLK_GLOBAL_MEM_FENCE) 内存 – mem_fence、read_mem_fence 和 write_mem_fence。

mem_fence 函数等待所有内存操作完成 – 即，读取和写入指定内存池的操作。另外两个函数仅等待写入或读取操作完成。

barrier 和 fence 函数的存在允许高效的工作项同步。barrier 在每种情况下都有效，但在许多情况下，栅栏函数可以提供更好的效率。

