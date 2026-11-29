
```cpp
struct my_unpacked_struct
{
  char c;
  int i;
};

struct [[cl::packed]] my_packed_struct
{
  char c;
  int i;
  struct my_unpacked_struct s;
};
```

只能在枚举、类或联合体的定义上指定此属性，而不能在未同时定义枚举类型、结构体或联合体的 typedef 上指定。

## 2.8.2. 可选变量属性

`[[ ]]` 语法允许你指定变量或结构体字段的特殊属性。当前定义了以下属性限定符：

**cl::aligned**

此属性指定变量或类字段的最小对齐方式，以字节为单位。例如，声明：

```cpp
int x [[cl::aligned(16)]] = 0;
```

会使编译器将全局变量 x 分配在 16 字节边界上。指定的对齐值必须是 2 的幂。

你还可以指定结构体字段的对齐方式。例如，要创建双字对齐的 int 对，可以编写：

```cpp
struct foo { int x[2] [[cl::aligned(8)]]; };
```

这是创建带有 double 成员的联合体以强制该联合体双字对齐的替代方法。

与前面的示例一样，你可以显式指定希望编译器为给定变量或结构体字段使用的对齐方式（以字节为单位）。或者，你可以省略对齐因子，只要求编译器将变量或字段对齐到所编译目标机器的最大有用对齐方式。例如，你可以编写：

```cpp
short array[3] [[cl::aligned]];
```

只要在 aligned 属性规范中省略对齐因子，OpenCL 编译器就会自动将所声明变量或字段的对齐方式设置为所编译目标设备上任何数据类型曾经使用过的最大对齐方式。

当用于类或类成员时，aligned 属性只能增加对齐方式；若要减小对齐方式，还必须指定 packed 属性。当用作 typedef 的一部分时，aligned 属性既可以增加也可以减小对齐方式，而指定 packed 属性将生成警告。

请注意，aligned 属性的有效性可能受到 OpenCL 设备和编译器固有限制的限制。对于某些设备，OpenCL 编译器可能只能将变量对齐到某个最大对齐方式。如果 OpenCL 编译器只能将变量对齐到最大 8 字节对齐，那么指定 aligned(16) 仍然只会为你提供 8 字节对齐。有关更多信息，请参阅特定于平台的文档。

### cl::packed

packed 属性指定变量或类字段应具有尽可能小的对齐方式——对于变量为 1 字节，除非你使用 aligned 属性指定更大的值。

下面是一个结构体，其中字段 x 被 packed，因此它紧跟在 a 之后：

```cpp
struct foo
{
    char a;
    int x[2] [[cl::packed]];
};
```

放置在用户定义类型开头的属性列表适用于该类型的变量，而不适用于该类型；而跟在类型体之后的属性适用于该类型。

例如：

```cpp
/* a has alignment of 128 */
[[cl::aligned(128)]] struct A { int i; } a;

/* b has alignment of 16 */
[[cl::aligned(16)]] struct B { double d; } [[cl::aligned(32)]] b;

struct A a1; /* a1 has alignment of 4 */
struct B b1; /* b1 has alignment of 32 */
```

## 2.8.3. 可选内核函数属性

kernel 限定符可以与 `[[ ]]` 属性语法一起使用，以声明有关内核函数的附加信息。内核函数属性必须紧接在受影响的内核函数之前出现。

支持以下属性：

### cl::work_group_size_hint

可选的 `[[cl::work_group_size_hint(X, Y, Z)]]` 是给编译器的提示，旨在指定可能使用的工作组大小，即最可能由 `clEnqueueNDRangeKernel` 的 `local_work_size` 参数指定的值。例如，`[[cl::work_group_size_hint(1, 1, 1)]]` 是向编译器提示该内核最可能以 1 的工作组大小执行。

特化常量（参见*特化常量*一节）可以用作 `cl::work_group_size_hint` 属性的参数。

### cl::required_work_group_size

可选的 `[[cl::required_work_group_size(X, Y, Z)]]` 是必须用作 `clEnqueueNDRangeKernel` 的 `local_work_size` 参数的工作组大小。这允许编译器针对该内核适当地优化生成的代码。

如果 Z 为 1，则 `clEnqueueNDRangeKernel` 的 `work_dim` 参数可以为 2 或 3。如果 Y 和 Z 为 1，则 `clEnqueueNDRangeKernel` 的 `work_dim` 参数可以为 1、2 或 3。

特化常量（参见*特化常量*一节）可以用作 `cl::required_work_group_size(X, Y, Z)` 属性的参数。

### cl::required_num_sub_groups

可选的 `[[cl::required_num_sub_groups(X)]]` 是内核启动必须生成的子组数量。为确保创建此数量，可以使用将子组数量映射到本地大小的查询。这允许编译器基于子组数量优化内核，此外还允许 API 在子组并发是一项要求时向用户强制内核使用的正确性。

特化常量（参见*特化常量*一节）可以用作 `cl::required_num_sub_groups` 属性的参数。

### cl::vec_type_hint

可选的 `[[cl::vec_type_hint(<type>)]]` 是给编译器的提示，旨在表示内核的计算*宽度*，并且当编译器试图自动向量化代码时，应作为计算处理器带宽利用率的基础。在 `[[cl::vec_type_hint(<type>)]]` 限定符中，`<type>` 是*设备内置向量数据类型*表中列出的内置向量类型之一，或其组成标量元素类型。如果未指定 `cl::vec_type_hint(<type>)`，则假定内核具有 `[[cl::vec_type_hint(int)]]` 限定符。

例如，当开发者指定宽度为 `float4` 时，编译器应假定计算通常最多使用 float 向量的 4 个通道，并会决定合并工作项，甚至可能将一个工作项拆分为多个线程，以更好地匹配硬件能力。符合规范的实现不要求自动向量化代码，但应支持该提示。即使没有提供提示，编译器也可以自动向量化。如果实现将 N 个工作项合并到一个线程中，则它负责正确处理任何维度中全局或本地工作项数量对 N 取模不为零的情况。

示例：

```cpp
// autovectorize assuming float4 as the
// basic computation width
[[cl::vec_type_hint(float4)]] kernel
void foo(cl::global_ptr<float4> p) { ... }

// autovectorize assuming double as the
// basic computation width
[[cl::vec_type_hint(double)]] kernel
void foo(cl::global_ptr<float4> p) { ... }

// autovectorize assuming int (default)
// as the basic computation width
kernel void foo(cl::global_ptr<float4> p) { ... }
```

## 2.8.4. 可选内核参数属性

内核参数可以与 `[[ ]]` 属性语法一起使用，以声明传递给内核的参数的附加信息。内核参数属性必须紧接在受影响的内核参数声明之前或之后出现。

支持以下属性：

### cl::max_size

此属性可以与类型为 `constant_ptr<T>`、`constant<T>*`、`constant<T>&`、`local_ptr<T>`、`local<T>*`、`local<T>&` 的内核参数一起提供。该属性的值指定相应内存对象的最大大小（以字节为单位）。此大小不能超过设备支持的限值：

- 常量内存中的内核参数的 `CL_DEVICE_MAX_CONSTANT_BUFFER_SIZE`
- 本地内存中的内核参数的 `CL_DEVICE_LOCAL_MEM_SIZE`

特化常量（参见*特化常量*一节）可以用作 `cl::max_size` 属性的参数。

示例：
