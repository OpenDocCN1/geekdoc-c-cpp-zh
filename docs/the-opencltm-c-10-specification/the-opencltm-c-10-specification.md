# OpenCL™ C++ 1.0 规范

## 第 1 章. 泛型类型名称表示法

当某个实体具有多个仅参数不同的重载时，会使用泛型类型名称。它们可以映射到一个或多个内置数据类型。下面的表格详细描述了这些映射。

假设 gentype 映射到内置类型：float、int 和 uint，当遇到定义：

```
gentype function(gentype x);
```

读者应理解，这样的函数实际上有三个重载：

```
float function(float x);
int function(int x);
uint function(uint x);
```

注意，如果函数签名中多次使用 gentype，它们都应映射到同一类型。遵循此规则，以下重载无效：

```
float function(int x);
uint function(float x);
// etc.
```

如果函数需要具有这样的重载，其签名中相应的 gentype 应添加数字后缀，以表示它们代表不同的类型。如下声明：

```
cl::common_type_t<gentype1, gentype2> greater(gentype1 x, gentype2 y);
```

将匹配以下重载：

```
cl::common_type_t<float, float> greater(float x, float y);
cl::common_type_t<float, int> greater(float x, int y);
cl::common_type_t<float, uint> greater(float x, uint y);
cl::common_type_t<int, float> greater(int x, float y);
// etc.
```

*表 1. 泛型类型*

| 泛型类型 | 对应的内置类型 |
|---|---|
| typen | 标量以及该类型的所有向量类型<br><br>示例：<br><br>`floatn matches: float, float2, float3, float4, float8 and float16`<br>`floatn doesn't match: half, int2` |
| gentype | 在全局上下文中未指定，应在使用时定义 |
| sgentype | 由 gentype 匹配的类型中的标量类型子集 |
| ugentype | 由 gentype 匹配的类型中的无符号整数类型子集 |
| gentypeh | half、half2、half3、half4、half8 或 half16 |
| gentypef | float、float2、float3、float4、float8 或 float16 |
| gentyped | double、double2、double3、double4、double8 或 double16 |

## 第 2 章. OpenCL C++ 编程语言

本节描述用于创建在 OpenCL 设备上执行的内核的 OpenCL C++ 编程语言。OpenCL C++ 编程语言基于 ISO/IEC JTC1 SC22 WG21 N 3690 语言规范（即 C++14 规范），并带有特定限制（参见 *OpenCL C++ 限制* 一节）。有关该语言语法的详细描述，请参阅此规范。本节描述 OpenCL C++ 中支持的 C++14 规范限制。

### 2.1. 支持的内置数据类型

支持以下数据类型。

#### 2.1.1. 内置标量数据类型

*表 2. 设备内置标量数据类型*

| 类型 | 描述 |
| --- | --- |
| `bool` | 一种取值为 `true` 或 `false` 的数据类型。（参见 *C++14 规范的 2.14.6 节 lex.bool 和 3.9.1 节 basic.fundamental*。） |
| `char`, `signed char` | 有符号的二进制补码 8 位整数。 |
| `unsigned char` | 无符号 8 位整数。 |
| `short` | 有符号的二进制补码 16 位整数。 |
| `unsigned short` | 无符号 16 位整数。 |
| `int` | 有符号的二进制补码 32 位整数。 |
| `unsigned int` | 无符号 32 位整数。 |
| `long` | 有符号的二进制补码 64 位整数。 |
| `unsigned long` | 无符号 64 位整数。 |
| `float` | 32 位浮点数。float 数据类型必须符合 IEEE 754 单精度存储格式。 |
| `double` [2] | 64 位浮点数。double 数据类型必须符合 IEEE 754 双精度存储格式。 |
| `half` | 16 位浮点数。half 数据类型必须符合 IEEE 754-2008 半精度存储格式。 |
| `void` | `void` 类型包含空值集；它是一种无法补全的不完整类型。 |

大多数内置标量数据类型也在 OpenCL API 中声明为适当的类型（并且

头文件），可供应用程序使用。下表描述了 OpenCL C++ 编程语言中的内置标量数据类型以及应用程序可用的相应数据类型：

*表 3. 主机标量内置数据类型*

| OpenCL 语言中的类型 | 应用程序的 API 类型 |
|---|---|
| `bool` | 不适用，即没有对应的 `cl_bool` 类型。 |
| `char` | `cl_char` |
| `unsigned char, uchar` | `cl_uchar` |
| `short` | `cl_short` |
| `unsigned short, ushort` | `cl_ushort` |
| `int` | `cl_int` |
| `unsigned int, uint` | `cl_uint` |
| `long` | `cl_long` |
| `unsigned long, ulong` | `cl_ulong` |
| `float` | `cl_float` |
| `double` | `cl_double` |
| `half` | `cl_half` |
| `void` | `void` |

#### 内置 half 数据类型

`half` 数据类型必须符合 IEEE 754-2008 标准。`half` 数有 1 个符号位、5 个指数位和 10 个尾数位。符号、指数和尾数的解释类似于 IEEE 754 浮点数。

指数偏置为 15。`half` 数据类型必须能表示有限正规数、非正规数、无穷大和 NaN。对于 `half` 数据类型，使用 `vstore_half` 将 `float` 转换为 `half` 以及使用 `vload_half` 将 `half` 转换为 `float` 时可能生成的非正规数，不得被冲刷为零。

从 `float` 到 `half` 的转换会正确地将尾数舍入到 11 位精度。

从 `half` 到 `float` 的转换是无损的；所有 `half` 数都可以精确表示为 `float` 值。

如果不支持 `cl_khr_fp16` 扩展，`half` 数据类型只能用于声明指向包含 `half` 值的缓冲区的指针。所有其他操作均不允许。

下面给出几个有效示例：

```
#include <opencl_def>
#include <opencl_memory>
#include <opencl_vector_load_store>

float bar(half *a) {
    return cl::vload_half< 1 >(0, a);
}

kernel void foo(cl::global_ptr<half> pg) { //ok: a global pointer
                                      // passed from the host
    int offset = 1;

    half *ptr = pg.get() + offset; //ok: half pointer arithmetic
    float b = bar(ptr);

    if(b < *ptr) { //not allowed: it is only supported if cl_khr_fp16
                   // extension is enabled
        //...
    }
}
```

必须支持将 `half` 标量数据类型作为数据存储格式。必须支持向量数据加载和存储函数（在*向量数据加载和存储函数*一节中描述）。

#### cl_khr_fp16 扩展

此扩展增加了对 `half` 标量和向量类型的支持，使其成为可用于算术运算、转换等的内置类型。想要使用 `half` 和 `halfN` 类型的应用程序需要指定 `-cl-fp16-enable` 编译器选项（参见*双精度和半精度浮点选项*一节）。

OpenCL 编译器接受浮点字面量上的 `h` 和 `H` 后缀，表示该字面量的类型为 `half`。

几个有效示例：

```
#include <opencl_def>
#include <opencl_memory>

half bar(half a) {
    half b = a;
    b += 10.0h; //ok: cl_khr_fp16 extension is enabled. All arithmetic
                 // operations on half built-in type are available

    return b;
}

kernel void foo(cl::global_ptr<half> pg) {
    int offset = 1;

    half *ptr = pg.get() + offset;
    half b = bar(*ptr);

    if(b < *ptr) { //ok: cl_khr_fp16 extension is enabled.
                   // All comparison operations are available
    //...
    }
}
```

#### 十六进制浮点字面量

OpenCL C++ 支持十六进制浮点字面量。

```
float f = 0x1.ffffep127f;
double d = 0x1.ffffffffffffp1023;
half h = 0x1.ffcp15h;
```

## 2.1.2. 内置向量数据类型

### 支持的向量数据类型

支持 `bool, char, unsigned char, short, unsigned short, int, unsigned int, long, unsigned long, half, float` 和 `double` 向量数据类型。向量数据类型由类型名称定义，即 `bool, char, uchar, short, ushort, int, uint, long, ulong, half, float` 或 `double`，后跟一个字面值 *n*，该值定义向量中的元素数量。对于所有向量数据类型，*n* 的受支持值为 2、3、4、8 和 16。

*表 4. 设备内置向量数据类型*

| 类型 | 描述 |
|---|---|
| `bool^n` | 由 *n* 个布尔值组成的向量。 |
| `char^n` | 由 *n* 个 8 位有符号二进制补码整数值组成的向量。 |
| `uchar^n` | 由 *n* 个 8 位无符号整数值组成的向量。 |
| `short^n` | 由 *n* 个 16 位有符号二进制补码整数值组成的向量。 |
| `ushort^n` | 由 *n* 个 16 位无符号整数值组成的向量。 |
| `int^n` | 由 *n* 个 32 位有符号二进制补码整数值组成的向量。 |
| `uint^n` | 由 *n* 个 32 位无符号整数值组成的向量。 |
| `long^n` | 由 *n* 个 64 位有符号二进制补码整数值组成的向量。 |
| `ulong^n` | 由 *n* 个 64 位无符号整数值组成的向量。 |
| `half^n` | 由 *n* 个 16 位浮点值组成的向量。 |
| `float^n` | 由 *n* 个 32 位浮点值组成的向量。 |
| `double^n` | 由 *n* 个 64 位浮点值组成的向量。 |

内置向量数据类型还会在 OpenCL API（和头文件）中声明为适当的类型，可供应用程序使用。下表描述了 OpenCL C++ 编程语言中的内置向量数据类型以及应用程序可用的相应数据类型：

*表 5. 主机内置向量数据类型*

| OpenCL 语言中的类型 | 应用程序的 API 类型 |
|---|---|
| `bool^n` | 不适用，即没有对应的 `cl_bool^n` 类型。 |
| `char^n` | `cl_char^n` |
| `uchar^n` | `cl_uchar^n` |
| `short^n` | `cl_short^n` |
| `ushort^n` | `cl_ushort^n` |
| `int^n` | `cl_int^n` |
| `uint^n` | `cl_uint^n` |
| `long^n` | `cl_long^n` |
| `ulong^n` | `cl_ulong^n` |
| `half^n` | `cl_half^n` |
| `float^n` | `cl_float^n` |
| `double^n` | `cl_double^n` |

必须支持将 `half^n` 向量数据类型作为数据存储格式。必须支持向量数据加载和存储函数（在*向量数据加载和存储函数*一节中描述）。

对 `double^n` 向量数据类型的支持是可选的。

#### 对 C++14 标准的向量变更

- 1. 向量类型被归类为基本类型（*ISO/IEC 14882:2014: basic, fundamental, ch. 3.9.1*）和字面量类型

  ![](img/58e15be74d9c174808180b4b3ad6637d_11_0.png)

  向量类型的行为类似于一个可平凡析构的类，其所有数据成员均为字面量类型，且其所有构造函数均定义为 constexpr 构造函数

- 2. 将向量类型缩写为 Tn，其中 T 称为向量的分量类型。数值 n 指定向量中的分量数量。**设备内置向量数据类型表**指定了支持的向量类型。

  分量类型为*整型*的向量类型称为*整型向量类型*。分量为*浮点类型*的向量类型称为*浮点向量类型*。

  ```
  float8 a; // component type: float, number of components: 8
  uint16 b; // component type: uint, number of components: 16
  ```

- 3. *整型向量类型*可以用作非类型模板参数的值的类型。该变更由 C++ 规范中的以下变更引入：

  - *[[ISO/IEC 14882:2014: temp.param, ch. 14.1 (4, 4.1)]]* 模板参数：非类型模板参数应具有以下（可选 cv 限定）类型之一：

    - 整型、整型向量或枚举类型，
    - 整型、整型向量或枚举类型，
    - [...]

  - *[[ISO/IEC 14882:2014: temp.param, ch. 14.1 (7)]]* 模板参数：非类型模板参数不得声明为具有浮点、浮点向量、类或 void 类型。

  - *[[ISO/IEC 14882:2014: temp.type, ch. 14.4 (1, 1.3)]]* 类型等价性：如果满足以下条件，两个 *template-ids* 将引用同一个类、函数或变量：

    - [...]
    - 它们相应的整型、整型向量或枚举类型的非类型模板实参具有相同的值，并且
    - [...]

  - *[[ISO/IEC 14882:2014: temp.res, ch. 14.6 (8, 8.3, 8.3.1)]]* 名称解析：[...] 如果在假设实例化中此类构造的解释与相应构造的解释不同

    - 在模板的任何实际实例化中为整型、整型向量或枚举类型，则该程序非良构；不需要诊断。这种情况可能出现在以下情形中：
    - [...]
    - 模板实例化内的常量表达式求值（5.20）使用
      - 整型、整型向量或非限定作用域枚举类型的 const 对象的值


或

- [ ... ]
- [ ... ]

#### 向量分量访问

- 1. 可以使用 swizzle 表达式访问向量类型的分量。swizzle 表达式的语法与类成员访问表达式中使用的语法类似 *ISO/IEC 14882:2014: expr.ref, ch. 5.2.5*：swizzle 表达式是一个后缀表达式，由一个后缀表达式后接点号 . 或箭头 ->，然后再接一个 *vector-swizzle-selector*（向量 swizzle 选择符）构成。点号或箭头之前的后缀表达式会被求值。该求值结果连同 *vector-swizzle-selector* 一起决定整个后缀表达式的结果。

```c
float4 v1 = float4(1.0f, 2.0f, 3.0f, 4.0f);
float4 *pv1 = &v1;

float2 v2 = v1.xz; // v1.xz is a swizzle expression
float3 v3 = pv1->s321; // pv1->s321 is a swizzle expression
                       // equivalent to (*pv1).s321
(*pv1).rgb = float3(0.0f, 0.5f, 1.0f); // (*pv1).rgb is a swizzle expression
pv1->lo.hi = 0.0f; // pv1->lo and pv1->lo.hi are swizzle
                   // expressions
```

- 2. 对于第一种选项（点号），第一个表达式应具有向量类型，或者是一个结果为向量类型的向量 swizzle 的 swizzle 表达式。对于第二种选项（箭头），第一个表达式应为指向向量类型的指针。表达式 E1->E2 被转换为等价形式 (*E1).E2；*Vector Component Access*（向量分量访问）的其余部分将只讨论第一种选项（点号）。

> (*E1) 是左值。无论哪种情况，*vector-swizzle-selector* 都必须命名一个 swizzle 的向量分量选择。

```c
uint8 v1 = uint8(10, 11, 12, 13, 14, 15, 16, 17);

uint4 v2 = v1.s7301; // correct
uint3 v3 = (&v1)->s246; // correct
uint4 v4 = v1->s0123; // ill-formed: v1 is not a pointer to
                      //             vector type

uint8 *pv1 = &v1;

uint2 v5 = pv1->s13; // correct
uint2 v6 = (*pv1).s0745.even; // correct
uint4 v7 = pv1.odd; // ill-formed: pv1 is not vector or
                    // vector-swizzle
```

- 3. 将 *postfix-expression.vector-swizzle-selector* 缩写为 `E1.E2`，`E1` 称为向量表达式。`E1.E2` 的类型和值类别按下述方式确定。在 **Vector Component Access** 的其余部分中，`cq` 表示 `const` 或没有 `const`，`vq` 表示 `volatile` 或没有 `volatile`。`cv` 表示任意一组 cv 限定符，如 [ISO/IEC 14882:2014: basic.type.qualifier, ch. 3.9.3] 中所定义。

- 4. `vector-swizzle-selector` 是 `identifier` 的子集，语法如下：

  - `vector-swizzle-selector`:
    - `vector-swizzle-xyzw-selector`:
      - `vector-swizzle-xyzw-selector-value`
      - `vector-swizzle-xyzw-selector` `vector-swizzle-xyzw-selector-value`
    - `vector-swizzle-rgba-selector`:
      - `vector-swizzle-rgba-selector-value`
      - `vector-swizzle-rgba-selector` `vector-swizzle-rgba-selector-value`
    - `vector-swizzle-special-selector`:
      - `hi`
      - `lo`
      - `even`
      - `odd`
    - `vector-swizzle-num-selector`:
      - `s` `vector-swizzle-num-selector-values`
      - `S` `vector-swizzle-num-selector-values`

  - `vector-swizzle-num-selector-values`:
    - `vector-swizzle-num-selector-value`
    - `vector-swizzle-num-selector-values` `vector-swizzle-num-selector-value`

```
vector-swizzle-xyzw-selector-value: one of x y z w

vector-swizzle-rgba-selector-value: one of r g b a

vector-swizzle-num-selector-value: one of 0 1 2 3 4 5 6 7 8 9 a b c d e f A B C D E F
```

  - 具有以下限制：
    - 以 `vector-swizzle-special-selector` 形式出现的 `vector-swizzle-selector` 只能用于至少具有 2 个分量的向量表达式。
    - `vector-swizzle-selector` 不得选择向量表达式中不可用的分量。
    - *vector-swizzle-selector* 的 swizzle 大小必须为 1、2、3、4、8 或 16。

> ℹ️ swizzle 表中的选择符值及其对应分量描述了选择符值与分量之间的关系。

swizzle 表达式的结果必须是标量或有效的向量类型。

如果 *vector-swizzle-selector* 不满足要求，则该 swizzle 表达式格式不良（ill-formed）。

```cpp
int2 v2;
int3 v3;
int4 v4;
int8 v8;
int16 v16;

v4.xyz = int3(1, 2, 3); // correct: xyz selector
v4.baS01 = v8.lo; // ill-formed: baS01 is mix of rgba
                  // and numerical selectors
v3.rx = int2(20, 7); // ill-formed: mix of rgba and
                     // xyzw selectors

int v2c1 = v2.z; // correct: xyzw selector
int v3c1 = v3.b; // correct: rgba selector
int2 v4c1 = v4.ww; // correct: xyzw selector
int3 v8c1 = v8.xyz; // ill-formed: xyzw and rgba selectors
                    // are not allowed on vector expressions
                    // with more than 4 components
int2 v8c2 = v8.hi.xyz; // correct: xyzw selector on vector
                       // expression v8.hi (vector-swizzle
                       // of int4 type)

int2 v3c2 = v3.odd; // correct: special selector
int2 v3c2 = v3.x.even; // ill-formed: #1 vector expression
                       // is invalid (vector swizzle of
                       // scalar type)
                       // #2 special selector cannot be
                       // used with less than 2 components

v3.x = 1; // correct: xyzw selector
v3.w = 2; // ill-formed: there is no "w" component in int3
v2.gb = v4.hi; // ill-formed: there is no "b" component in int2
v8.S7890 = v4; // ill-formed: int8 allows numerical selector
               // in range 0-7

auto v16c1 = v16.s012; // correct: numerical selector
auto v16c2 = v16.s467899; // ill-formed: swizzle expression
                          // has not allowed size
                          // (there is no int6 type)

int16 vv1 = int16(v16.S98aabb01, v2, v2.gr, v3.xxxx); // correct
int16 vv2 = int16(v16.S98aabb0123, v2.gr, v3.xxxx);
                          // ill-formed:
                          // although it sums up to 16
                          // components the
                          // S98aabb0123 selector has invalid
                          // swizzle size (there is no int10)
```

- 5. 形式为 vector-swizzle-xyzw-selector、vector-swizzle-rgba-selector 或 vector-swizzle-num-selector 的 vector-swizzle-selector 可以指定多个值。每个值选择一个分量。选择符中的值可以重复，也可以按任意顺序指定。选择符中值的数量（包括重复的值）称为 swizzle 大小。

#### 表 6. 选择符值及其在 swizzle 中对应的分量

| 选择符 | 选择符值 | 所选分量 | 向量表达式中所需的分量数 |
| :--- | :--- | :--- | :--- |
| `vector-swizzle-xyzw-selector` | x | $1^{\text{st}}$ | 2, 3 或 4 |
| `vector-swizzle-xyzw-selector` | y | $2^{\text{nd}}$ | 2, 3 或 4 |
| `vector-swizzle-xyzw-selector` | z | $3^{\text{rd}}$ | 3 或 4 |
| `vector-swizzle-xyzw-selector` | w | $4^{\text{th}}$ | 4 |
| `vector-swizzle-rgba-selector` | r | $1^{\text{st}}$ | 2, 3 或 4 |
| `vector-swizzle-rgba-selector` | g | $2^{\text{nd}}$ | 2, 3 或 4 |
| `vector-swizzle-rgba-selector` | b | $3^{\text{rd}}$ | 3 或 4 |
| `vector-swizzle-rgba-selector` | a | $4^{\text{th}}$ | 4 |
| `vector-swizzle-num-selector` | 0 | $1^{\text{st}}$ | 2, 3, 4, 8 或 16 |
| `vector-swizzle-num-selector` | 1 | $2^{\text{nd}}$ | 2, 3, 4, 8 或 16 |
| `vector-swizzle-num-selector` | 2 | $3^{\text{rd}}$ | 3, 4, 8 或 16 |
| `vector-swizzle-num-selector` | 3 | $4^{\text{th}}$ | 4, 8 或 16 |
| `vector-swizzle-num-selector` | 4 | $5^{\text{th}}$ | 8 或 16 |
| `vector-swizzle-num-selector` | 5 | $6^{\text{th}}$ | 8 或 16 |
| `vector-swizzle-num-selector` | 6 | $7^{\text{th}}$ | 8 或 16 |
| `vector-swizzle-num-selector` | 7 | $8^{\text{th}}$ | 8 或 16 |
| `vector-swizzle-num-selector` | 8 | $9^{\text{th}}$ | 16 |
| `vector-swizzle-num-selector` | 9 | $10^{\text{th}}$ | 16 |
| `vector-swizzle-num-selector` | a 或 A | 11th | 16 |
| `vector-swizzle-num-selector` | b 或 B | 12th | 16 |
| `vector-swizzle-num-selector` | c 或 C | 13th | 16 |
| `vector-swizzle-num-selector` | d 或 D | 14th | 16 |
| `vector-swizzle-num-selector` | e 或 E | 15th | 16 |
| `vector-swizzle-num-selector` | f 或 F | 16th | 16 |

- 6. 以 `vector-swizzle-special-selector` 形式出现的 `vector-swizzle-selector` 应选择：
  - 如果向量表达式中的分量数为 3，则所选择的分量与向量表达式分量数为 4 且第 4 个分量未定义时相同。
    > **i** 如果读取第 4 个分量，返回值是未定义的；对第 4 个分量的所有写入都应被丢弃。
  - 否则，选择 `vector expression` 的一半分量：
    - `hi` - 按升序排列的最高数值选择符值（向量的高半部分）
    - `lo` - 按升序排列的最低数值选择符值（向量的低半部分）
    - `even` - 按升序排列的偶数数值选择符值
    - `odd` - 按升序排列的奇数数值选择符值

下面的 **Special selector values**（特殊选择符值）表描述了特殊选择符值及其数值等价形式。

#### 表 7. 特殊选择符值

| 向量表达式中的分量数 | 选择符值 | 等价的数值选择符 | 结果向量 swizzle 中的分量数（swizzle 大小） |
| :--- | :--- | :--- | :--- |
| 2 | `hi` | `s1` | 1 |
| 3 | `hi` | `s2?` [3] | 2 |
| 4 | `hi` | `s23` | 2 |
| 8 | `hi` | `s4567` | 4 |
| 16 | `hi` | `s89abcdef` | 8 |
| 2 | `lo` | `s0` | 1 |





| 向量表达式中的分量数 | 选择器值 | 等价数值选择器 | 结果向量 swizzle 中的分量数（swizzle 大小） |
|---|---|---|---|
| 3 | lo | s01 | 2 |
| 4 | lo | s01 | 2 |
| 8 | lo | s0123 | 4 |
| 16 | lo | s01234567 | 8 |
| 2 | even | s0 | 1 |
| 3 | even | s02 | 2 |
| 4 | even | s02 | 2 |
| 8 | even | s0246 | 4 |
| 16 | even | s02468ace | 8 |
| 2 | odd | s1 | 1 |
| 3 | odd | s1? [3] | 2 |
| 4 | odd | s13 | 2 |
| 8 | odd | s1357 | 4 |
| 16 | odd | s13579bdf | 8 |

```cpp
float8 v = float8(1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f, 7.0f, 8.0f);

auto vv1 = v.hi;   // vv1 = float4(5, 6, 7, 8)
auto vv2 = v.lo;   // vv2 = float4(1, 2, 3, 4)
auto vv3 = v.even; // equivalent of v.s0246; vv3 = float4(1, 3, 5, 7)
auto vv4 = v.odd;  // equivalent of v.s1357; vv4 = float4(2, 4, 6, 8)

auto vv5 = v.odd.even; // vv5 = float2(2, 6)

int3 sv = int3(10, 20, 30);

// ? means undefined value
auto svv1 = sv.hi;  // svv1 = int2(30, ?)
auto svv2 = sv.odd; // svv2 = int2(20, ?)

sv.hi = int2(-123, 456); // write to 4th channel in sv is discarded;
                         // equivalent of sv.s2 = int2(-123, 456).s0
```

- 7. swizzle 表达式 E1.E2 的值是 *向量 swizzle*。该表达式指定由表达式 E1 所指定对象的一组分量。选择器 E2 指定指定哪些分量、指定多少次以及按什么顺序。

假设向量表达式 E1 的类型为 cv Tn，其中 T 表示分量的类型，n 表示向量类型中的分量数，则结果 *向量 swizzle* 应当具有：

  - 如果它是 swizzle 大小为 1 的 swizzle 表达式的结果，则标量类型为 cv `T`；或
  - 如果它是 swizzle 大小为 2 或更大的 swizzle 表达式的结果，则向量类型为 cv `Tm`。

`m` 是 swizzle 大小。

如果 `E1` 是左值，则 `E1.E2` 是左值；如果 `E1` 是 xvalue，则 `E1.E2` 是 xvalue；否则，它是 prvalue。

```cpp
long2 v;
const long2 pv = &v;

auto vc1 = pv->x; // pv->x is lvalue vector-swizzle of
                  // scalar type: const long
auto vc2 = pv->rg; // pv->rg is lvalue vector-swizzle of
                  // vector type: const long2

auto vc3 = uchar4(1).xxy; // uchar4(1).xxy is prvalue
                          // vector-swizzle
                          // of vector type: uchar3

v.x = long2(1, 2); // ill-formed: cannot assign prvalue of long2
                   // to lvalue vector-swizzle of
                   // scalar type: long - types do not
                   // match
```

- 8. 具有向量类型 `T` 的 *向量 swizzle* 的分量数应当与 `T` 的分量数相同。假设 `E1.E2` 是用于创建该 *向量 swizzle* 的 swizzle 表达式，则 *向量 swizzle* 的每个分量都引用 `E1` 中由选择器 `E2` 中指定的相应值所指定的分量。

第一个分量引用由选择器 `E2` 中第一个值从 `E1` 中选出的分量，第二个分量引用由第二个值选出的分量，依此类推。

假设 `E1.E2` 是用于创建该 *向量 swizzle* 的 swizzle 表达式，则具有标量类型 `T` 的 *向量 swizzle* 应当表现为 `T` 的值，并引用 `E1` 中由 `E2` 的值所指定的分量。

这类似于绑定到 `E1` 中所选分量值的引用。

- 9. *向量 swizzle* 应当具有标量类型或向量类型。不得将取地址运算符 `&` 应用于 *向量 swizzle*，因此不存在指向 *向量 swizzle* 的指针。不得将非 const 引用绑定到 *向量 swizzle*。

如果类型为 `const T&` 的引用的初始化器是引用 *向量 swizzle* 的左值，则该引用绑定到一个临时对象，该临时对象被初始化为保存 *向量 swizzle* 的值；该引用不直接绑定到 *向量 swizzle*。

不存在用于 *向量 swizzle* 的声明符。

任何变量、成员或类型声明都不得涉及 *向量 swizzle*；*向量 swizzle* 不能被存储。

不得将 *对齐说明符* 应用于 *向量 swizzle*。

```cpp
float4 v;

auto pv1 = &v; // correct: pv1 points to v
auto pv2 = &v.xy; // ill-formed: address-of operator & is not
                  // allowed on vector-swizzle

const auto &rv1 = v.xx; // correct: refers to temporary value of
                        // float2 type initialized with
                        // value of vector-swizzle
float2 &rv2 = v.xy; // ill-formed: binding to non-const reference
                    // is not allowed
```

- 10. 来自 swizzle 表达式 `E1.E2` 的结果 *向量 swizzle* 在以下情况下是可修改的：

  - 向量表达式 `E1` 是可修改的左值，并且
  - 由 *向量 swizzle 选择器* `E2` 选出的每个分量最多被选一次。

修改不可修改的 *向量 swizzle* 的表达式是非良构的。

对可修改的 *向量 swizzle* 所做的更改会应用于该 *向量 swizzle* 或其分量所引用的 `E1` 的分量。

```cpp
char4 v;
const char4 cv;

v.yx = char2(33, 45); // correct
v.zzwx = cv; // ill-formed: v.zzwx is not modifiable
             // (repeated components)
cv.zxy = char3(1); // ill-formed: cv.zxy is not modifiable
                   // (cv is const)
```

- 11. 类型为 `T` 的 *向量 swizzle* 的 *prvalue* 可以转换为类型为 `T` 的 *prvalue*。

此转换称为 *swizzle 到向量的转换*。在所有允许左值到右值转换的上下文中，如有必要，应应用 *swizzle 到向量的转换*。

*swizzle 到向量的转换* 应在左值到右值转换之后、任何算术转换之前应用。

- 12. 具有标量类型或向量类型 `T` 的 *glvalue* *向量 swizzle* 可用于所有可以使用类型 `T` 的 *glvalue* 的表达式中，但不满足 *向量 swizzle* 的要求和限制的除外。

![](img/58e15be74d9c174808180b4b3ad6637d_21_0.png)

例如，取地址运算符 & 和绑定到非 const 引用就是其中之一。

- 13. 如果 swizzle 表达式 E1.E2 中的 E2 按数值选择器值的顺序选择向量表达式 E1 的所有分量，则称为恒等 swizzle。

![](img/58e15be74d9c174808180b4b3ad6637d_21_1.png)

E2 中选出的分量不重复。

- 14. 对 C++ 规范的附加更改：

  - [ISO/IEC 14882:2014: expr.static.cast, 第 5.2.9 节 (3)] static_cast：如果值不是位域或向量 swizzle，[...] 如果值是向量 swizzle，则对该向量 swizzle 应用左值到右值的转换和 swizzle 到向量的转换，并将结果 prvalue 用作本节其余部分中 static_cast 的表达式；否则，[...]

  - [ISO/IEC 14882:2014: expr.unary.op, 第 5.3.1 节 (5)] 一元运算符：[...] & 的操作数不得是位域或向量 swizzle。

  - [ISO/IEC 14882:2014: expr.pre.incr, 第 5.3.2 节 (1)] 递增和递减：结果是更新后的操作数；它是左值，并且如果操作数分别是位域或向量 swizzle，则它是位域或向量 swizzle。

  - [ISO/IEC 14882:2014: expr.sizeof, 第 5.3.3 节 (2)] sizeof：[...] 当应用于类型为 T 的向量 swizzle 时，结果与 sizeof(T) 的结果相同。

  - [ISO/IEC 14882:2014: expr.cond, 第 5.16 节 (2.1)] 条件运算符：- [...] 如果该操作数分别是位域或向量 swizzle，则条件表达式是位域或向量 swizzle。

  - [ISO/IEC 14882:2014: expr.cond, 第 5.16 节 (4)] 条件运算符：如果第二个和第三个操作数是同一值类别且具有相同类型的 glvalue，则结果具有该类型和值类别，并且如果第二个或第三个操作数是位域，或者两者都是位域，则结果是位域。如果第二个或第三个操作数是向量 swizzle，或者两者都是向量 swizzle，则结果也是向量 swizzle。

![](img/58e15be74d9c174808180b4b3ad6637d_21_2.png)

如果需要，通过对操作数应用恒等 swizzle 表达式，将操作数转换为向量 swizzle。

  - [ISO/IEC 14882:2014: expr.ass, 第 5.18 节 (1)] 赋值和复合赋值运算符：在所有情况下，如果左操作数分别是位域或向量 swizzle，则结果是位域或向量 swizzle。

  - [ISO/IEC 14882:2014: expr.comma, 第 5.19 节 (1)] 逗号运算符：结果的类型和值是右操作数的类型和值；结果与右操作数具有相同的值类别，并且如果右操作数是 glvalue 且是位域，则结果是位域，如果右操作数是 glvalue 且是向量 swizzle，则结果是向量 swizzle。

  - [ISO/IEC 14882:2014: decl.type.simple, 第 7.1.6.2 节 (4, 4.1)] 简单类型说明符：对于表达式 e，decltype(e) 所表示的类型定义如下：

  - 如果 e 是无括号的 id-expression、无括号的类成员访问 (5.2.5) 或无括号的 swizzle 表达式，则 decltype(e) 是 e 所命名的实体的类型。如果不存在这样的实体，或者如果 e 命名了一组重载函数，则


#### 向量构造函数

向量构造函数用于从标量或向量的列表初始化向量数据类型。可用的构造函数形式是：所有参数都与结果向量具有相同元素类型，且元素总数等于结果向量中元素数量的所有可能参数列表的集合。此外，还提供与向量元素类型相同的单个标量形式。

例如，以下形式可用于 float4：

```cpp
float4( float, float, float, float )
float4( float2, float, float )
float4( float, float2, float )
float4( float, float, float2 )
float4( float2, float2 )
float4( float3, float )
float4( float, float3 )
float4( float )

float4{ float, float, float, float }
float4{ float2, float, float }
float4{ float, float2, float }
float4{ float, float, float2 }
float4{ float2, float2 }
float4{ float3, float }
float4{ float, float3 }
float4{ float }
```

操作数按照函数求值的标准规则求值，但不得发生隐式标量到向量转换。操作数的求值顺序未定义。操作数按照其在内存中出现的顺序被分配到结果向量中的相应位置。也就是说，第一个操作数的第一个元素被赋给 result.x，第一个操作数的第二个元素（如果第一个操作数是标量，则为第二个操作数的第一个元素）被赋给 result.y，依此类推。对于具有单个标量操作数的形式，该操作数会复制到向量的所有通道。

示例：

```cpp
float4 f = float4(1.0f, 2.0f, 3.0f, 4.0f);

uint4  u = uint4(1); // u will be (1, 1, 1, 1).

float4 f = float4(float2(1.0f, 2.0f),
                  float2(3.0f, 4.0f));

float4 f = float4(1.0f, float2(2.0f, 3.0f), 4.0f);

float4 f = float4(1.0f, 2.0f); // error

int4 i = (int4)(1, 2, 3, 4); // warning, vector literals (from OpenCL C) are
                             // not part of OpenCL C++,
                             // this expression will be evaluated to (int4)4,
                             // and i will be (4, 4, 4, 4)
```

#### 向量类型与常用算术转换

许多期望算术类型操作数的运算符会以类似的方式引发转换并产生结果类型。其目的是为操作数和结果确定一个公共实数类型。对于指定的操作数，每个操作数都会在不改变类型域的情况下转换为一个类型，该类型对应的实数类型是公共实数类型。为此，所有向量类型应被视为具有比标量更高的转换级别。除非另有明确说明，公共实数类型也是结果的对应实数类型；如果操作数的类型域相同，则结果的类型域为操作数的类型域，否则为复数域。这种模式称为常用算术转换。如果操作数涉及多个向量类型，则会发生错误。根据*隐式类型转换*一节，不允许向量类型之间的隐式转换。

否则，如果只有一个向量类型，且所有其他操作数都是标量类型，则标量类型会转换为向量元素的类型，然后通过在新向量的宽度上复制标量值，将其扩展为一个包含与该向量相同元素数量的新向量。

### 2.1.3. 类型的对齐

在内存中声明为数据类型的数据项始终按该数据类型以字节计的大小对齐。例如，`float4` 变量将按 16 字节边界对齐，`char2` 变量将按 2 字节边界对齐。

对于三分量向量数据类型，数据类型的大小为 `4 * sizeof(component)`。这意味着三分量向量数据类型将按 `4 * sizeof(component)` 边界对齐。`vload3` 和 `vstore3` 内置函数分别可用于从打包标量数据类型的数组中读取和写入三分量向量数据类型。

大小不是 2 的幂字节的内置数据类型必须对齐到下一个更大的 2 的幂。此规则仅适用于内置类型，不适用于结构体或联合体。

OpenCL C++ 编译器负责将数据项对齐到数据类型所要求的适当对齐。对于声明为指向数据类型指针的内核函数参数，OpenCL 编译器可以假定被指向对象始终按数据类型要求适当对齐。非对齐加载或存储的行为是未定义的，*向量数据加载和存储函数*一节中定义的 `vloadn`、`vload_halfn`、`vstoren` 和 `vstore_halfn` 函数除外。向量加载函数可以从按向量元素类型对齐的地址读取向量。向量存储函数可以将向量写入按向量元素类型对齐的地址。

## 2.2. 关键字

以下名称保留用作 OpenCL C++ 中的关键字，不得用于其他用途。

- 由 C++14 保留用作关键字的名称。
- 在“设备内置标量数据类型”和“设备内置向量数据类型”表中定义的 OpenCL C++ 数据类型。
- 函数限定符：`__kernel` 和 `kernel`。
- 访问限定符：`__read_only`、`read_only`、`__write_only`、`write_only`、`__read_write` 和 `read_write`。

## 2.3. 隐式类型转换

支持在*设备内置标量数据类型*表中定义的内置标量类型之间的隐式转换（`void` 除外）。执行隐式转换时，它不仅仅是对表达式值的重新解释，而是将该值转换为新类型中的等效值。例如，整数值 5 将转换为浮点值 5.0。

允许从标量类型到向量类型的隐式转换。在这种情况下，标量可能会进行常用算术转换，转换为向量所使用的元素类型。然后标量类型会扩展到向量。如果从标量类型到向量所使用的元素类型的转换导致截断或精度损失，则程序格式不良，但以下情况除外：

- 如果标量值是字面量类型的纯右值，且该值可以用元素类型表示，则转换应无错误地发生（在这种情况下可能会生成警告）。

不允许内置向量数据类型之间的隐式转换。必须使用*转换库*一节中描述的显式转换。

指针类型的隐式转换遵循 C++14 规范中描述的规则。

## 2.4. 表达式

所有表达式的行为如 *[ISO/IEC 14882:2014: expr, ch. 5]* 所述，并受*OpenCL C++ 限制*一节中描述的限制以及以下更改的约束：

1. 所有内置运算符都有对应的向量版本。
2. 除条件运算符外，所有内置向量操作都按分量执行。

   - 条件运算符的逻辑或表达式不能为向量类型。

3. 接受两个向量的内置运算符要求向量具有相同数量的分量，否则表达式格式不良。
4. 向量 swizzle 操作满足*向量分量访问*一节中描述的额外要求和限制。
5. 向量类型之间的隐式和显式强制转换不合法。向量类型之间的转换只能使用*转换库*一节中的 `convert_cast` 完成。

示例：

```cpp
int4  i;
uint4 u = (uint4) i; // not allowed

float4 f;
int4  i = static_cast<int4>(f); // not allowed

float4 f;
int8  i = (int8) f; // not allowed
```

6. 支持从标量类型到向量类型的隐式和显式强制转换。
7. 在操作数类型转换之后，所有内置算术运算符返回与操作数类型相同的内置类型（整数或浮点）的结果。转换后，以下情况是有效的：
    - a. 两个操作数都是标量。在这种情况下，执行操作，结果为标量。
    - b. 一个操作数是标量，另一个是向量。在这种情况下，标量可能会进行常用算术转换，转换为向量操作数所使用的元素类型。然后标量类型会扩展为一个具有与向量操作数相同分量数量的向量。操作按分量执行，结果为相同大小的向量。
    - c. 两个操作数是相同类型的向量。在这种情况下，操作按分量执行，结果为相同大小的向量。
8. 内置关系和相等运算符等于 (==)、不等于 (!=)、大于 (>)、大于等于 (>=)、小于 (<) 和小于等于 (<=) 对标量类型和向量类型进行操作。所有关系和相等运算符的结果都是布尔（标量或向量）类型。操作数类型转换后，以下情况是有效的：
    - a. 两个操作数都是标量。在这种情况下，执行操作，结果为布尔标量。
    - b. 一个操作数是标量，另一个是向量。在这种情况下，标量可能会进行常用算术转换，转换为向量操作数所使用的元素类型。然后标量类型会扩展为一个具有与向量操作数相同分量数量的向量。操作按分量执行，结果为相同大小的布尔向量。
    - c. 两个操作数是相同类型的向量。在这种情况下，操作按分量执行，结果为相同大小的布尔向量。




- 9. 内置按位运算符与 `(&&)`、或 `(||)`、异或 `(^)`、非 `(~)` 作用于除内置标量和向量浮点类型之外的所有标量和向量内置类型。对于向量内置类型，运算符逐分量应用。如果一个操作数是标量而另一个是向量，则该标量可能经过通常的算术转换转换为向量操作数所使用的元素类型。随后标量类型被扩展为与向量操作数具有相同分量数的向量。该操作逐分量进行，结果为相同大小的向量。

- 10. 内置逻辑运算符与 `(&&)`、或 `(||)` 作用于所有标量和向量内置类型。对于标量内置类型，逻辑运算符与 `(&&)` 仅当左操作数与 `false` 比较不相等时才求值右操作数。对于标量内置类型，逻辑运算符或 `(||)` 仅当左操作数与 `false` 比较相等时才求值右操作数。
    对于向量内置类型，两个操作数都会被求值，并且运算符逐分量应用。如果一个操作数是标量而另一个是向量，则该标量可能经过通常的算术转换转换为向量操作数所使用的元素类型。随后标量类型被扩展为与向量操作数具有相同分量数的向量。该操作逐分量进行，结果为相同大小的向量。
    结果是标量或向量布尔值。

- 11. 内置逻辑一元运算符非 `(!)` 作用于所有标量和向量内置类型。对于向量内置类型，运算符逐分量应用。
    结果是标量或向量布尔值。

- 12. 在 [ISO/IEC 14882:2014: expr, ch. 5.2] 中描述的内置条件运算符 `(:)` 作用于三个表达式 `(expr1 ? expr2 : expr3)`。该运算符对第一个表达式 `expr1` 求值，它必须是标量布尔结果。如果结果为 `true`，则选择对第二个表达式求值，否则选择对第三个表达式求值。第二个和第三个表达式可以是任何类型，只要它们的类型匹配，或者隐式类型转换一节中有可应用于其中一个表达式的转换以使它们的类型匹配，或者一个是向量而另一个是标量，且该标量可能经过通常的算术转换转换为向量操作数所使用的元素类型，并扩展为与向量类型相同的类型。
    这个最终匹配类型就是整个表达式的类型。

- 13. 内置移位运算符支持用于内置向量类型，但内置标量和向量浮点类型除外。对于内置向量类型，运算符逐分量应用。对于右移 `>>`、左移 `<<` 运算符，如果第一个操作数是标量，则最右操作数必须是标量；如果第一个操作数是向量，则最右操作数可以是向量或标量。`E1 << E2` 的结果是将 E1 左移 `log2(N)` 个最低有效位，其中 E2 被视为无符号整数值；这里 `N` 是：如果 E1 是标量，则为 E1 在整数提升后用于表示其数据类型的位数；如果 E1 是向量，则为用于表示 E1 元素类型的位数。空出的位用零填充。`E1 >> E2` 的结果是将 E1 右移 `log2(N)` 个最低有效位，其中 E2 被视为无符号整数值；这里 `N` 是：如果 E1 是标量，则为 E1 在整数提升后用于表示其数据类型的位数；如果 E1 是向量，则为用于表示 E1 元素类型的位数。
    如果 `E1` 具有无符号类型，或者 `E1` 具有有符号类型且值非负，则空出的位用零填充。如果 `E1` 具有有符号类型且值为负，则空出的位用一填充。

## 2.5. 地址空间

OpenCL C++ 内核语言不引入任何显式命名地址空间，但它们作为 *地址空间库* 一节中描述的标准库的一部分实现。所有 OpenCL 设备都支持 4 种内存：全局、本地、私有和常量。开发者应了解它们并知道其限制。

### 2.5.1. 隐式存储类

OpenCL C++ 编译器可以根据声明对象的作用域推断地址空间：

- 如果变量在程序作用域中声明，带有 `static` 或 `extern` 说明符，并且未使用标准库存储类（参见 *地址空间库* 一节），则该变量分配在设备全局内存中。
- 如果变量在函数作用域中声明，不带 `static` 说明符，并且未使用标准库存储类（参见 *地址空间库* 一节），则该变量分配在设备私有内存中。

### 2.5.2. 内存池

**全局**

如果变量满足 *隐式存储类* 一节中针对隐式全局存储类描述的条件，或者使用标准库中的显式全局存储类声明（参见 *global 类* 一节），则变量从全局内存池分配。

全局内存对象可以是：

- 由主机通过指针或引用传递给内核。在这种情况下，主机管理它们的可见性、生命周期和分配类型。
- 在程序源代码中声明（`static`、`extern` 和程序作用域全局变量）。在这种情况下，它们是：
    - 粗粒度 SVM 分配，可被同一设备上的多个内核安全使用
    - 不跨设备共享
    - 主机不可访问
    - 其生命周期与程序相同

支持非平凡构造函数和析构函数，但受 *内存初始化* 一节中描述的限制。

全局内存中对象的构造函数在程序中首次内核执行之前执行。析构函数在程序释放时执行。

如果使用显式全局存储类，可能适用额外限制。详情请参阅 *限制* 一节。

#### 本地

局部变量只能在使用标准库中的显式 local 存储类的程序中进行分配（参见 *local 类* 一节）。这种类型的内存为每个执行程序的工作组分配，并且仅在执行程序的工作组的生命周期内存在。

支持非平凡构造函数和析构函数，但受 *内存初始化* 一节中描述的限制。

本地内存中对象的构造函数由某个工作项在内核体执行之前执行。析构函数由某个工作项在内核体执行之后执行。

局部变量的初始化可能导致性能下降。

如果使用显式 local 存储类，可能适用额外限制。详情请参阅 *限制* 一节。

#### 私有

如果变量满足 *隐式存储类* 中针对隐式私有存储类描述的条件，或者使用标准库中的显式私有存储类声明（参见 *priv 类* 一节），则变量从私有内存池分配。

支持非平凡构造函数和析构函数。

如果使用显式 priv 存储类，可能适用额外限制。详情请参阅 *限制* 一节。

#### 常量

常量变量只能在使用标准库中的显式常量存储类的程序中进行分配（参见 *constant 类* 一节）。使用 `constant<>` 类声明的变量指向从全局内存池分配的内存对象，这些对象在内核中作为只读变量访问。这些只读变量可在内核执行期间被内核的所有（全局）工作项访问。

常量对象必须可在编译时构造；它们不能有任何用户定义的构造函数、析构函数、方法和运算符。否则行为未定义。

如果使用显式常量存储类，可能适用额外限制。详情请参阅 *限制* 一节。

### 2.5.3. 指针和引用

如果不使用显式地址空间指针类，所有 C++ 指针和引用都指向未命名/通用地址空间中的对象。显式地址空间指针类作为标准库的一部分实现，并在 *显式地址空间* 中描述





### 2.5.4. 内存初始化

表 8. 支持的内存初始化器

| 存储内存（地址空间） | 作用域类型 | 未初始化（无构造函数或平凡默认构造函数）且平凡析构函数 | 由常量表达式初始化且平凡析构函数 | 自定义初始化器或自定义析构函数 |
| :--- | :--- | :--- | :--- | :--- |
| local | program | 支持（非零预初始化） | 不支持 | 不支持 |
| | kernel | 支持<br>变量不会零预初始化。<br>可使用开关进行可选的零预初始化：-cl-zero-init-local-mem-vars | 支持<br>变量不会零预初始化。<br>不支持实体化临时表达式。<br>可使用开关进行可选的零预初始化：-cl-zero-init-local-mem-vars | 支持<br>变量不会零预初始化。<br>不支持实体化临时表达式。<br>可使用开关进行可选的零预初始化：-cl-zero-init-local-mem-vars |
| | local（非 kernel） | 不支持 | 不支持 | 不支持 |
| | class（静态数据成员） | 支持<br>变量不会零预初始化。 | 不支持 | 不支持 |
| global | program | 支持<br>变量会零预初始化。 | 支持<br>变量会零预初始化或 constexpr 预初始化。 | 支持 |
| | kernel / local | 支持<br>变量会零预初始化。 | 支持<br>变量会零预初始化或 constexpr 预初始化。 | 不支持 |
| | class（静态数据成员） | 支持<br>变量会零预初始化。 | 支持<br>变量会零预初始化或 constexpr 预初始化。 | 不支持 |
| constant | （任意） | 支持<br>变量会零预初始化。 | 支持<br>变量会零预初始化或 constexpr 预初始化。 | 不支持 |
| private | （任意） | 支持 | 支持 | 支持 |

## 2.6. 内核函数

### 2.6.1. 函数限定符

`kernel`（或 `__kernel`）限定符将函数声明为内核，该内核可由应用程序在 OpenCL 设备上一个或多个设备上执行。以下规则适用于用此限定符声明的函数：

- 只能在设备上执行。
- 可由主机或设备入队。

`kernel` 和 `__kernel` 名称保留用作函数限定符，不得用于其他用途。

### 2.6.2. 限制

### 内核函数限制

- 内核函数隐式声明为 `extern "C"`。
- 内核函数不能被重载。
- 内核函数不能是模板函数。
- 内核函数不能被其他内核函数调用。
- 内核函数不能有指定默认值的参数。
- 内核函数的返回类型必须为 *void*。
- 内核函数不能命名为 *main*。

### 内核参数限制

OpenCL 主机编译器和 OpenCL C++ 内核语言设备编译器对于类型大小、数据打包和对齐等可能有不同的要求，因此内核参数必须满足以下要求：

- *通过指针或引用传递的类型必须是标准布局类型。*
- *按值传递的类型必须是 POD 类型。*
- *不能使用内置的* *bool* *标量类型、向量类型或包含* *bool* *标量或向量类型字段的类来声明类型。*
- *类型不能是具有位域成员的结构或类。*
- *标记类型必须按值传递（参见* *标记类型* *一节）。*
- *global、constant 和 local 存储类只能按引用或指针传递。更多细节参见* *显式地址空间存储类* *一节。*
- 指针和引用必须指向以下地址空间之一：global、local 或 constant。

## 2.7. 预处理指令和宏

支持由 *C++14* *规范* *（* *第* *16* *节）* *定义的预处理指令。*

*#pragma* *指令* *描述如下：*

```
#pragma pp-tokens opt new-line
```

在指令中，若预处理记号 *OPENCL*（用于替代 *STD*）*未* *紧随* *pragma* *之后（在任何宏替换之前），则* *#pragma* *指令* *会使实现以实现定义的方式运行。该行为可能导致翻译失败，或导致翻译器或生成的程序以不符合规范的方式运行。任何实现无法识别的此类* *pragma* *都会被忽略。如果预处理记号* *OPENCL* *确实紧随指令中的* *pragma* *之后（在任何宏替换之前），则不会对该指令执行宏替换，且该指令必须具有以下形式之一，其含义在别处描述：*

```
#pragma OPENCL FP_CONTRACT on-off-switch // on-off-switch: one of ON OFF DEFAULT

#pragma OPENCL EXTENSION extensionname : behavior

#pragma OPENCL EXTENSION all : behavior
```

以下预定义宏名称可用。

`__FILE__` 当前源文件的假定名称（一个字符字符串字面量）。

`__LINE__` 当前源行（在当前源文件内）的假定行号（一个整数常量）。

`__OPENCL_CPP_VERSION__` 替换为一个整数，反映编译 OpenCL C++ 程序时指定的 OpenCL C++ 版本。本文档中描述的 OpenCL C++ 版本将使 `__OPENCL_CPP_VERSION__` 替换为整数 `100`。

由 C++14 规范在 *第 16 节* 中定义但 OpenCL 目前不支持的宏名称保留供将来使用。

预定义标识符 `__func__` 可用。

## 2.8. 属性限定符

`[[ ]]` 属性限定符语法允许将附加属性附加到类型、变量、内核函数、内核参数或循环上。

某些属性会改变程序的语义，是程序正确性所必需的。其他属性是可选提示，可以忽略而不影响程序正确性。尽管如此，编译到中间表示的前端编译器必须忠实地将可选属性提示随中间表示一起传递给设备编译器以进行进一步处理。

### 2.8.1. 可选类型属性

在定义枚举、类和联合类型时，可以使用 `[[ ]]` 属性语法来指定这些类型的特殊属性。目前为类型定义了两个属性：`aligned` 和 `packed`。

你可以在枚举、类或联合类型的声明或定义中指定类型属性，或者在 typedef 声明中为其他类型指定类型属性。

对于枚举、类或联合类型，你可以将属性指定在 enum、class 或 union 标记与类型名称之间，或者紧跟在定义的右花括号之后。推荐使用前者语法。

### cl::aligned（对齐）

此属性为指定类型的变量指定最小对齐（以字节为单位）。例如，以下声明：

```
struct S { short f[3]; } [[cl::aligned(8)]];
typedef int more_aligned_int [[cl::aligned(8)]];
```

强制编译器（在其能力范围内）确保每个类型为 struct S 或 `more_aligned_int` 的变量都将被分配并*至少*按 8 字节边界对齐。

请注意，C++ 标准要求任何给定结构或联合类型的对齐至少是相关结构或联合类型所有成员对齐的最小公倍数的一个整数倍，并且必须是 2 的幂。这意味着你*可以*通过将 aligned 属性附加到此类类型的任一成员上来有效调整类或联合类型的对齐，但上面示例中所示的记法是一种更明显、直观且可读的方式来请求编译器调整整个类或联合类型的对齐。

与前面的示例一样，你可以显式指定希望编译器为给定类或联合类型使用的对齐（以字节为单位）。或者，你可以省略对齐因子，只需请求编译器将类型对齐到所编译目标机器的最大有用对齐。例如，你可以写：

```cpp
struct S { short f[3]; } [[cl::aligned]];
```

每当你在 aligned 属性规范中省略对齐因子时，编译器会自动将该类型的对齐设置为所编译目标机器上任何数据类型 ever 使用的最大对齐。在上面的示例中，每个 short 的大小为 2 字节，因此整个 struct S 类型的大小为 6 字节。大于或等于该值的最小 2 的幂是 8，因此编译器将整个 struct S 类型的对齐设置为 8 字节。

请注意，aligned 属性的有效性可能受到 OpenCL 设备和编译器固有限制的限制。对于某些设备，OpenCL 编译器可能只能将变量对齐到某个最大对齐。如果 OpenCL 编译器只能将变量对齐到最多 8 字节对齐，那么指定 `aligned(16)` 仍然只会为你提供 8 字节对齐。有关更多信息，请参阅特定于平台的文档。

aligned 属性只能增加对齐；但你也可以通过指定 packed 来减小它。见下文。

### cl::packed

此属性附加到类或联合类型定义时，指定结构或联合的每个成员都被放置以最小化所需内存。附加到枚举定义时，它表示应使用最小的整型。

为类和联合类型指定此属性等同于为结构或联合的每个成员指定 packed 属性。

在以下示例中，struct my_packed_struct 的成员紧密打包在一起，但其 s 成员的内部布局并未打包。要做到这一点，struct my_unpacked_struct 也需要被打包。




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


```cpp
#include <opencl_memory>

kernel void foo([[cl::max_size(65536)]] cl::constant_ptr<int> arg) {
  //...
}
```

## 2.8.5. 可选循环属性

### cl::unroll_hint

`[[cl::unroll_hint(n)]]` 属性限定符可用于指定循环（`for`、`while` 和 `do` 循环）可以被展开。该属性限定符可用于指定完全展开或按指定数量进行部分展开。这是一个编译器提示，编译器可以忽略此指令。

`n` 是循环展开因子，必须是正整数编译时常量表达式。展开因子为 1 会禁用展开。如果未指定 `n`，编译器将确定该循环的展开因子。

> `[[cl::unroll_hint(n)]]` 属性限定符必须紧接在要受影响的循环之前出现。

示例：

```cpp
[[cl::unroll_hint(2)]]
while (*s != 0)
    *p++ = *s++;
```

这告诉编译器将上述 while 循环展开 2 倍。

```cpp
[[cl::unroll_hint]]
for (int i=0; i<2; i++) {
    //...
}
```

在上面的示例中，编译器将确定循环展开多少。

```cpp
[[cl::unroll_hint(1)]]
for (int i=0; i<32; i++) {
    //...
}
```

上面是一个不应展开循环的示例。

以下是一些无效使用 `[[cl::unroll_hint(n)]]` 的示例。

```cpp
[[cl::unroll_hint(-1)]]
while (/* ... */) {
  //...
}
```

上面的示例是循环展开因子的无效用法，因为循环展开因子为负数。

```cpp
[[cl::unroll_hint]]
if(/* ... */) {
  //...
}
```

上面的示例无效，因为 unroll_hint 属性限定符被用于非循环构造。

```cpp
kernel void my_kernel(/* ... */)
{
  int x;
  [[cl::unroll_hint(x)]]
  for (int i=0; i<x; i++)
  {
    //...
  }
}
```

上面的示例无效，因为循环展开因子不是编译时常量表达式。

### cl::ivdep

`[[cl::ivdep]]`（忽略向量依赖）属性限定符是给编译器的提示，可以出现在循环中，用于指示编译器可以假设循环迭代之间没有内存依赖，以便自动向量化循环的连续迭代。该属性限定符可以采用以下形式之一：

```cpp
[[cl::ivdep]]
[[cl::ivdep(len)]]
```

如果指定了参数 len，则用于指定没有循环携带依赖的最大连续迭代次数。len 是任何循环携带依赖距离的下界，并且适用于任意对齐。例如，任意 4 个连续迭代都可以使用 cl::ivdep(4) 进行向量化。len 参数必须是正整数。是否自动向量化完整循环的最终决定可能还取决于其他编译器启发式方法以及标志，例如 -cl-fast-relaxed-math 以忽略非结合操作。

示例：

```cpp
[[cl::ivdep]]
for (int i=0; i<N; i++) {
    C[i+offset] = A[i+offset] * B[i+offset];
}
```

在上面的示例中，假设 A 和 B 不是受限指针，则无法知道 C 是否与 A 或 B 别名。将 [[cl::ivdep]] 属性放在循环之前，可让编译器假设循环迭代之间没有内存依赖。

```cpp
[[cl::ivdep(8)]]
for (int i=0; i<N; i++) {
    A[i+K] = A[i] * B[i];
}
```

在上面的示例中，缓冲区 A 在循环迭代中被读取和写入。在每次迭代中，对 A 的读取和写入针对不同的索引。在这种情况下，将循环向量化为大于 K 的向量长度是不安全的，因此 len 参数被指定为一个已知不大于 K 在循环执行期间可能取到的任何值的值。在此示例中，我们由 len 保证 K 将始终大于或等于 8。

以下是一个无效使用 [[cl::ivdep]] 的示例。

```cpp
[[cl::ivdep(-1)]]
for (int i=0; i<N; i++) {
    C[i+offset] = A[i+offset] * B[i+offset];
}
```

上面的示例是属性限定符的无效用法，因为 len 为负数。

## 2.8.6. 扩展属性限定符

属性语法可以针对标准语言扩展和供应商特定扩展进行扩展。任何扩展都应遵循 OpenCL 2.2 扩展规范第 9 节引言中概述的命名约定。

属性旨在为编译器提供有用的提示。我们的意图是，特定的 OpenCL 实现可以自由地忽略所有属性，并且生成的可执行二进制文件将产生相同的结果。这并不排除实现利用属性提供的附加信息，并按照其认为合适的方式执行优化或其他转换。在这种情况下，程序员有责任保证所提供的信息在某种意义上正确。

## 2.9. 限制

OpenCL C++ 不支持以下 C++14 特性：

- `dynamic_cast` 运算符（*ISO C++ 第 5.2.7 节*）
- 类型识别（*ISO C++ 第 5.2.8 节*）
- 递归函数调用（*ISO C++ 第 5.2.2 节，第 9 项*），除非它们是编译时常量表达式
- 非定位 `new` 和 `delete` 运算符（*ISO C++ 第 5.3.4 和 5.3.5 节*）
- `register` 和 `thread_local` 存储限定符（*ISO C++ 第 7.1.1 节*）
- 虚函数限定符（*ISO C++ 第 7.1.2 节*）
- 函数指针（*ISO C++ 第 8.3.5 和 8.5.3 节*），除非它们是编译时常量表达式
- 虚函数和抽象类（*ISO C++ 第 10.3 和 10.4 节*）
- 异常处理（*ISO C++ 第 15 节*）
- C++ 标准库（*ISO C++ 第 17 ... 30 节*）
- 无隐式 lambda 到函数指针转换（*ISO C++ 第 5.1.2 节，第 6 项*）
- 可变参数函数（*ISO C99 第 7.15 节，可变参数 `<stdarg.h>`*）
- 并且，与 C++ 一样，OpenCL C++ 不支持变长数组（*ISO C99，第 6.7.5 节*）
- 不可约控制流是否合法由实现定义。

为避免与上述内容产生潜在混淆，请注意以下特性*确实*受 OpenCL C++ 支持：

- 支持所有可变参数模板（*ISO C++ 第 14.5.3 节*），包括可变参数函数模板。
- 支持虚继承（*ISO C++ 第 10.1 节，第 4 项*）。

本页引用 *ISO C99* 而不是 *ISO C11*，因为 *ISO C++14* 文档在 *ISO C++ 第 1.2 节和附录 C* 中引用了 *ISO C99*。

## 第 3 章 OpenCL C++ 标准库

OpenCL C++ 不支持 C++14 标准库，而是实现其自己的标准库。不会自动包含任何 OpenCL 类型和函数。

### 3.1. OpenCL 定义

头文件 `<opencldef>` 定义 OpenCL 标量、向量类型和宏。保证 `cl_*` 类型的大小与 cl_platform.h 文件中定义的其主机对应类型完全相同。

### 3.1.1. 头文件 `<opencldef>` 概要

```cpp
#define __OPENCL_CPP_VERSION__ 100

typedef __SIZE_TYPE__      size_t;
typedef __PTRDIFF_TYPE__   ptrdiff_t;
typedef decltype(nullptr)  nullptr_t;
#define NULL               nullptr

typedef __INT8_TYPE__      int8_t    [[cl::aligned(1)]];
typedef __UINT8_TYPE__     uint8_t   [[cl::aligned(1)]];
typedef __INT16_TYPE__     int16_t   [[cl::aligned(2)]];
typedef __UINT16_TYPE__    uint16_t  [[cl::aligned(2)]];
typedef __INT32_TYPE__     int32_t   [[cl::aligned(4)]];
typedef __UINT32_TYPE__    uint32_t  [[cl::aligned(4)]];
typedef __INT64_TYPE__     int64_t   [[cl::aligned(8)]];
typedef __UINT64_TYPE__    uint64_t  [[cl::aligned(8)]];

#if   __INTPTR_WIDTH__ == 32
typedef int32_t            intptr_t;
typedef uint32_t           uintptr_t;
#elif __INTPTR_WIDTH__ == 64
typedef int64_t            intptr_t;
typedef uint64_t           uintptr_t;
#endif

namespace cl
{
using ::intptr_t;
using ::uintptr_t;
using ::ptrdiff_t;
using ::nullptr_t;
using ::size_t;
}

typedef int8_t             cl_char;
typedef uint8_t            cl_uchar;
typedef int16_t            cl_short;
typedef uint16_t           cl_ushort;
```


```c
typedef int32_t        cl_int;
typedef uint32_t       cl_uint;
typedef int64_t        cl_long;
typedef uint64_t       cl_ulong;

#ifdef cl_khr_fp16
typedef half           cl_half   [[aligned(2)]];
#endif
typedef float          cl_float  [[aligned(4)]];
#ifdef cl_khr_fp64
typedef double         cl_double [[aligned(8)]];
#endif

typedef implementation-defined bool2;
typedef implementation-defined bool3;
typedef implementation-defined bool4;
typedef implementation-defined bool8;
typedef implementation-defined bool16;
typedef implementation-defined char2;
typedef implementation-defined char3;
typedef implementation-defined char4;
typedef implementation-defined char8;
typedef implementation-defined char16;
typedef implementation-defined uchar2;
typedef implementation-defined uchar3;
typedef implementation-defined uchar4;
typedef implementation-defined uchar8;
typedef implementation-defined uchar16;
typedef implementation-defined short2;
typedef implementation-defined short3;
typedef implementation-defined short4;
typedef implementation-defined short8;
typedef implementation-defined short16;
typedef implementation-defined ushort2;
typedef implementation-defined ushort3;
typedef implementation-defined ushort4;
typedef implementation-defined ushort8;
typedef implementation-defined ushort16;
typedef implementation-defined int2;
typedef implementation-defined int3;
typedef implementation-defined int4;
typedef implementation-defined int8;
typedef implementation-defined int16;
typedef implementation-defined uint2;
typedef implementation-defined uint3;
typedef implementation-defined uint4;
typedef implementation-defined uint8;
typedef implementation-defined uint16;
typedef implementation-defined long2;
typedef implementation-defined long3;
typedef implementation-defined long4;
typedef implementation-defined long8;
typedef implementation-defined long16;
typedef implementation-defined ulong2;
typedef implementation-defined ulong3;
typedef implementation-defined ulong4;
typedef implementation-defined ulong8;
typedef implementation-defined ulong16;
typedef implementation-defined float2;
typedef implementation-defined float3;
typedef implementation-defined float4;
typedef implementation-defined float8;
typedef implementation-defined float16;
#ifdef cl_khr_fp16
typedef implementation-defined half2;
typedef implementation-defined half3;
typedef implementation-defined half4;
typedef implementation-defined half8;
typedef implementation-defined half16;
#endif
#ifdef cl_khr_fp64
typedef implementation-defined double2;
typedef implementation-defined double3;
typedef implementation-defined double4;
typedef implementation-defined double8;
typedef implementation-defined double16;
#endif

typedef bool2    cl_bool2;
typedef bool3    cl_bool3;
typedef bool4    cl_bool4;
typedef bool8    cl_bool8;
typedef bool16   cl_bool16;
typedef char2    cl_char2;
typedef char3    cl_char3;
typedef char4    cl_char4;
typedef char8    cl_char8;
typedef char16   cl_char16;
typedef uchar2   cl_uchar2;
typedef uchar3   cl_uchar3;
typedef uchar4   cl_uchar4;
typedef uchar8   cl_uchar8;
typedef uchar16  cl_uchar16;
typedef short2   cl_short2;
typedef short3   cl_short3;
typedef short4   cl_short4;
typedef short8   cl_short8;
typedef short16  cl_short16;
typedef ushort2  cl_ushort2;
typedef ushort3  cl_ushort3;
typedef ushort4  cl_ushort4;
typedef ushort8  cl_ushort8;
typedef ushort16 cl_ushort16;
typedef int2 cl_int2;
typedef int3 cl_int3;
typedef int4 cl_int4;
typedef int8 cl_int8;
typedef int16 cl_int16;
typedef uint2 cl_uint2;
typedef uint3 cl_uint3;
typedef uint4 cl_uint4;
typedef uint8 cl_uint8;
typedef uint16 cl_uint16;
typedef long2 cl_long2;
typedef long3 cl_long3;
typedef long4 cl_long4;
typedef long8 cl_long8;
typedef long16 cl_long16;
typedef ulong2 cl_ulong2;
typedef ulong3 cl_ulong3;
typedef ulong4 cl_ulong4;
typedef ulong8 cl_ulong8;
typedef ulong16 cl_ulong16;
typedef float2 cl_float2;
typedef float3 cl_float3;
typedef float4 cl_float4;
typedef float8 cl_float8;
typedef float16 cl_float16;
#ifdef cl_khr_fp16
typedef half2 cl_half2;
typedef half3 cl_half3;
typedef half4 cl_half4;
typedef half8 cl_half8;
typedef half16 cl_half16;
#endif
#ifdef cl_khr_fp64
typedef double2 cl_double2;
typedef double3 cl_double3;
typedef double4 cl_double4;
typedef double8 cl_double8;
typedef double16 cl_double16;
#endif
```

### 3.2. 转换库

本节描述显式转换强制转换函数。这些函数在受支持的标量和向量数据类型之间提供完整的一组类型转换（参见 *内置标量数据类型* 和 *内置向量数据类型* 部分），但以下类型除外：`size_t`、`ptrdiff_t`、`intptr_t`、`uintptr_t` 和 `void`。

转换的行为可由一个或两个可选修饰符修改，这些修饰符指定超出范围输入的饱和行为以及舍入行为。还提供了指定舍入模式和饱和的 `convert_cast` 类型转换运算符。

### 3.2.1. 头文件 <opencl_convert> 概要

```cpp
namespace cl
{
enum class rounding_mode { rte, rtz, rtp, rtn };
enum class saturate { off, on };

    template <class T, class U>
    T convert_cast(U const& arg);
    template <class T>
    T convert_cast(T const& arg);

    template <class T, rounding_mode rmode, class U>
    T convert_cast(U const& arg);
    template <class T, rounding_mode rmode>
    T convert_cast(T const& arg);

    template <class T, saturate smode, class U>
    T convert_cast(U const& arg);
    template <class T, saturate smode>
    T convert_cast(T const& arg);

    template <class T, rounding_mode rmode, saturate smode, class U>
    T convert_cast(U const& arg);
    template <class T, rounding_mode rmode, saturate smode>
    T convert_cast(T const& arg);
}
```

### 3.2.2. 数据类型

以下标量类型可使用转换：`bool`、`char`、`uchar`、`short`、`ushort`、`int`、`uint`、`long`、`ulong`、`half [4]`、`float`、`double`，以及由此派生的内置向量类型。操作数和结果类型必须具有相同数量的元素。操作数和结果类型可以是相同类型，在这种情况下，转换对表达式的类型或值没有影响。

整数类型之间的转换遵循 C++14 规范中指定的转换规则，但超出范围行为和饱和转换除外，这些将在下面的 *超出范围行为与饱和转换* 部分中描述。

### 3.2.3. 舍入模式

到浮点类型和从浮点类型的转换应遵守 IEEE-754 舍入规则。转换可以指定可选的舍入模式，如下表所述。

*表 9. 舍入模式*

| 舍入模式 | 描述 |
|---|---|
| rte | 舍入到最近偶数 |
| rtz | 向零舍入 |
| rtp | 向正无穷舍入 |
| rtn | 向负无穷舍入 |

如果未指定舍入模式，则到整数类型的转换使用 rtz（向零舍入）舍入模式，而到浮点类型的转换 [5] 使用 rte 舍入模式。

### 3.2.4. 超出范围行为与饱和转换

当转换操作数大于可表示的最大目标值或小于可表示的最小目标值时，称其超出范围。超出范围转换的结果由 C++14 规范第 4.9 章指定的转换规则确定。从浮点类型转换为整数类型时，行为由实现定义。

到整数类型的转换可以选择使用可选的饱和模式进行转换。在饱和模式下，超出可表示范围的值应钳制到目标格式中最接近的可表示值。（NaN 应转换为 0）。

到浮点类型的转换应遵守 IEEE-754 舍入规则。带有 saturate 参数的 convert_cast 运算符不得用于转换为浮点格式。

### 3.2.5. 示例

### 示例 1

在两种向量类型之间进行带饱和的强制转换的示例。

```cpp
#include <opencl_convert>
using namespace cl;

kernel void Foo() {
    short4 s;
    // negative values clamped to 0
    ushort4 u = convert_cast<ushort4, saturate::on>(s);

    // values > CHAR_MAX converted to CHAR_MAX
    // values < CHAR_MIN converted to CHAR_MIN
    char4 c = convert_cast<char4, saturate::on>(s);
}
```

### 示例 2

从 float 转换为整数向量类型并指定饱和和舍入模式的示例。





```cpp
#include <opencl_convert>
using namespace cl;

kernel void Foo() {
    float4 f;

    // values implementation defined for
    // f > INT_MAX, f < INT_MIN or NaN
    int4   i1 = convert_cast<int4>(f);

    // values > INT_MAX clamp to INT_MAX, values < INT_MIN clamp
    // to INT_MIN. NaN should produce 0.
    // The rtz rounding mode is used to produce the integer
    // values.
    int4   i2 = convert_cast<int4,saturate::on>(f);

    // similar to convert_cast<int4>, except that floating-point
    // values are rounded to the nearest integer instead of
    // truncated
    int4   i3 = convert_cast<int4, rounding_mode::rte>(f);

    // similar to convert_cast<int4, saturate::on>, except that
    // floating-point values are rounded to the nearest integer
    // instead of truncated
    int4   i4 = convert_cast<int4, rounding_mode::rte,
    saturate::on>(f);
}
```

#### 示例 3

从整数向量类型转换为浮点向量类型的示例。

```cpp
#include <opencl_convert>
using namespace cl;

kernel void Foo() {
    int4   i;

    // convert ints to floats using the default rounding mode.
    float4 f1 = convert_cast<float4>(i);

    // convert ints to floats. integer values that cannot
    // be exactly represented as floats should round up to the
    // next representable float.
    float4 f2 = convert_cast<float4, rounding_mode::rtp>(i);
}
```

## 3.3. 数据重解释库

在 OpenCL C++ 中，经常需要将一种数据类型中的位重新解释为另一种数据类型。当需要直接访问浮点类型中的位时通常会有此需求，例如屏蔽符号位，或者利用浮点数据上向量关系运算符的结果。

### 3.3.1. 头文件 `<opencl_reinterpret>` 概要

```cpp
namespace cl
{
 template <class T, class U>
 T as_type(U const& arg);
}
```

### 3.3.2. 重解释类型

设备内置标量数据类型和设备内置向量数据类型表中描述的所有数据类型（`bool` 和 `void` 除外），都可以使用 `as_type()` [6] 函数（适用于标量和向量数据类型）重新解释为另一个大小相同的数据类型。当操作数和结果类型包含相同数量的元素时，操作数中的位应直接返回而不作修改，作为新类型。不应执行函数参数的常规类型提升。

例如，`as_type<float>(0x3f800000)` 返回 `1.0f`，这是位模式 `0x3f800000` 被视作 IEEE-754 单精度值时所具有的值。

当操作数和结果类型包含不同数量的元素时，结果由实现定义，除非操作数是 4 分量向量而结果是 3 分量向量。在这种情况下，操作数中的位应直接返回而不作修改，作为新类型。也就是说，符合规范的实施应明确定义一种行为，但当结果类型和操作数类型的元素数量不匹配时，两个符合规范的实施不必具有相同的行为。实现可以自行选择顺序，定义结果包含原始位中的全部、部分或零个。使用 `as_type<>` 运算符将数据重解释为字节数不同的类型是错误。

### 3.3.3. 示例

### 示例 1

使用 `as_type<>` 函数重解释数据类型的示例。

```cpp
#include <opencl_reinterpret>
using namespace cl;

kernel void Foo() {
  float f = 1.0f;
  uint u = as_type<uint>(f);       // Legal. Contains: 0x3f800000

  float4 f = float4(1.0f, 2.0f, 3.0f, 4.0f);
  // Legal. Contains:
  // int4(0x3f800000, 0x40000000, 0x40400000, 0x40800000)
  int4 i = as_type<int4>(f);

  int i;
  // Legal. Result is implementation-defined.
  short2 j = as_type<short2>(i);

  int4 i;
  // Legal. Result is implementation-defined.
  short8 j = as_type<short8>(i);

  float4 f;
  // Error. Result and operand have different sizes
  double4 g = as_type<double4>(f);

  float4 f;
  // Legal. g.xyz will have same values as f.xyz. g.w is
  // undefined
  float3 g = as_type<float3>(f);
}
```

## 3.4. 地址空间库

与 OpenCL C 不同，OpenCL C++ 不要求使用地址空间限定符来从全局、本地和常量内存池分配存储。相同的功能通过存储类和指针类提供。这些新类型旨在避免许多编程问题，即使并非必需，也建议将它们用于静态和程序作用域变量。

### 3.4.1. 头文件 `<opencl_memory>` 概要

```cpp
namespace cl
{
enum class mem_fence
{
       local,
       global,
       image
};

inline mem_fence operator ~(mem_fence flags);
inline mem_fence operator &(mem_fence LHS, mem_fence RHS);
inline mem_fence operator |(mem_fence LHS, mem_fence RHS);
inline mem_fence operator ^(mem_fence LHS, mem_fence RHS);

// address space pointer classes
template<class T>
class global_ptr;

template<class T>
class local_ptr;

template<class T>
class private_ptr;

template<class T>
class constant_ptr;

template<class T>
using global = see 'global class' section;

template<class T>
using local = see 'local class' section;

template<class T>
using priv = see 'priv class' section;

template<class T>
using constant = see 'constant class' section;

// address space query functions
template<class T>
mem_fence get_mem_fence(T *ptr);

// address space cast functions
template<class T>
T dynamic_asptr_cast(T *ptr) noexcept;

template <class T, class U>
local_ptr<T> static_asptr_cast(local_ptr<U> const& ptr) noexcept;
template <class T, class U>
global_ptr<T> static_asptr_cast(global_ptr<U> const& ptr) noexcept;
template <class T, class U>
constant_ptr<T> static_asptr_cast(constant_ptr<U> const& ptr) noexcept;
template <class T, class U>
private_ptr<T> static_asptr_cast(private_ptr<U> const& ptr) noexcept;

template <class T, class U>
local_ptr<T> reinterpret_asptr_cast(local_ptr<U> const& ptr) noexcept;
template <class T, class U>
global_ptr<T> reinterpret_asptr_cast(global_ptr<U> const& ptr) noexcept;
template <class T, class U>
constant_ptr<T> reinterpret_asptr_cast(constant_ptr<U> const& ptr) noexcept;
template <class T, class U>
private_ptr<T> reinterpret_asptr_cast(private_ptr<U> const& ptr) noexcept;

template <class T>
T* addressof(T& t) noexcept;
}
```

### 3.4.2. 显式地址空间存储类

本节描述的显式地址空间存储类旨在在以下命名地址空间之一中分配内存：全局（global）、本地（local）、常量（constant）或私有（private）。

### global 类

使用 `global<T>` 类声明的变量指向从全局内存池分配的内存对象（参见*全局内存池*一节）。全局存储类只能用于在程序、函数和类作用域声明变量。函数和类作用域的变量必须使用 `static` 说明符声明。

如果 **T** 是基本类型或数组类型，`global` 类应满足以下要求：

- 无用户提供的默认构造函数
- 默认的复制和移动构造函数
- 默认的复制和移动赋值运算符
- 返回泛型 **T** 指针（**T***）的地址运算符
- 转换为泛型 **T** 左值引用类型（**T&**）的转换运算符
- 赋值 `const T&` 运算符
- 返回 `global_ptr<T>` 指针类的 `ptr()` 方法

如果 **T** 是类类型，`global` 类应提供以下接口：

- 与 **T** 类型相同的公共接口，包括构造函数和赋值运算符、返回泛型 **T** 指针（**T***）的地址运算符
- 转换为泛型 **T** 左值引用类型（**T&**）的转换运算符
- 返回 `global_ptr<T>` 指针类的 `ptr()` 方法

### local 类

使用 `local<T>` 类声明的变量指向从本地内存池分配的内存对象（参见*本地内存池*一节）。本地存储类只能用于在程序、内核和类作用域声明变量。类作用域的变量必须使用 `static` 说明符声明。

如果 **T** 是基本类型或数组类型，`local` 类应满足以下要求：





- 无用户提供的默认构造函数
- 默认的拷贝和移动构造函数
- 默认的拷贝和移动赋值运算符
- 返回通用 `T` 指针（`T*`）的取地址运算符
- 到通用 `T` 左值引用类型（`T&`）的转换运算符
- `const T&` 赋值运算符
- 返回 `local_ptr<T>` 指针类的 `ptr()` 方法

如果 `T` 是类类型，`local` 类应提供以下接口：

- 与 `T` 类型相同的公共接口，包括构造函数和赋值运算符
- 返回通用 `T` 指针（`T*`）的取地址运算符
- 到通用 `T` 左值引用类型（`T&`）的转换运算符
- 返回 `local_ptr<T>` 指针类的 `ptr()` 方法

#### priv 类

使用 `priv<T>` 类声明的变量指的是从私有内存池分配的内存对象。

`priv` 存储类不能用于在程序作用域中声明变量，也不能与 `static` 说明符或 `extern` 说明符一起使用。

如果 `T` 是基本类型或数组类型，`priv` 类应满足以下要求：

- 无用户提供的默认构造函数
- 默认的拷贝和移动构造函数
- 默认的拷贝和移动赋值运算符
- 返回通用 `T` 指针（`T*`）的取地址运算符
- 到通用 `T` 左值引用类型（`T&`）的转换运算符
- `const T&` 赋值运算符
- 返回 `private_ptr<T>` 指针类的 `ptr()` 方法

如果 `T` 是类类型，`priv` 类应提供以下接口：

- 与 `T` 类型相同的公共接口，包括构造函数和赋值运算符
- 返回通用 `T` 指针（`T*`）的取地址运算符
- 到通用 `T` 左值引用类型（`T&`）的转换运算符
- 返回 `private_ptr<T>` 指针类的 `ptr()` 方法

#### constant 类

使用 `constant<T>` 类声明的变量指的是从全局内存池分配的，并且在内核（s）内部作为只读变量访问的内存对象。constant 存储类只能用于在程序、内核和类作用域中声明变量。类作用域中的变量必须使用 `static` 说明符声明。

`T` 类型必须满足以下要求：

- `T` 必须在编译时可构造
- `T` 不能有用户定义的构造函数、析构函数、方法和运算符

如果 `T` 是基本类型、数组或类类型，constant 类应满足以下要求：

- 无用户提供的默认构造函数
- 默认的拷贝和移动构造函数
- 删除拷贝和移动赋值运算符
- 返回 `constant_ptr<T>` 指针类的取地址运算符
- 返回 `constant_ptr<T>` 指针类的 `ptr()` 方法
- 到常量 `T` 左值引用类型（`add_const_t<T>&`）的转换运算符

## 3.4.3. 显式地址空间指针类

显式地址空间指针类就像指针一样：它们可以与具有兼容地址空间、限定符和类型的指针相互转换。在具有不兼容地址空间的显式指针类型之间进行赋值或强制转换是不合法的。

所有命名地址空间与其他所有地址空间都不兼容，但 local、global 和 private 指针可以转换为标准 C++ 指针。

### `global_ptr` 类

```cpp
namespace cl
{
template <class T> class global_ptr
{
public:
  //types:
  typedef T element_type;
  typedef ptrdiff_t difference_type;
  typedef add_global_t<T>& reference;
  typedef const add_global_t<T>& const_reference;
  typedef add_global_t<T>* pointer;
  typedef const add_global_t<T>* const_pointer;

  //constructors:
  constexpr global_ptr() noexcept;
  explicit global_ptr(pointer p) noexcept;
  global_ptr(const global_ptr &r) noexcept;
  global_ptr(global_ptr &&r) noexcept;
  constexpr global_ptr(nullptr_t) noexcept;

  //assignment:
  global_ptr &operator=(const global_ptr &r) noexcept;
  global_ptr &operator=(global_ptr &&r) noexcept;
  global_ptr &operator=(pointer r) noexcept;
  global_ptr &operator=(nullptr_t) noexcept;

  //observers:
  add_lvalue_reference_t<add_global_t<T>> operator*() const noexcept;
  pointer operator->() const noexcept;
  pointer get() const noexcept;
  explicit operator bool() const noexcept;

  //modifiers:
  pointer release() noexcept;
  void reset(pointer p = pointer()) noexcept;
  void swap(global_ptr& r) noexcept;

  global_ptr &operator++() noexcept;
  global_ptr operator++(int) noexcept;
  global_ptr &operator--() noexcept;
  global_ptr operator--(int) noexcept;
  global_ptr &operator+=(difference_type r) noexcept;
  global_ptr &operator-=(difference_type r) noexcept;
  global_ptr operator+(difference_type r) noexcept;
  global_ptr operator-(difference_type r) noexcept;
};

template <class T> class global_ptr<T[]>
{
public:
    //types:
    typedef T element_type;
    typedef ptrdiff_t difference_type;
    typedef add_global_t<T>& reference;
    typedef const add_global_t<T>& const_reference;
    typedef add_global_t<T>* pointer;
    typedef const add_global_t<T>* const_pointer;

    //constructors:
    constexpr global_ptr() noexcept;
    explicit global_ptr(pointer p) noexcept;
    global_ptr(const global_ptr &r) noexcept;
    global_ptr(global_ptr &&r) noexcept;
    constexpr global_ptr(nullptr_t) noexcept;

    //assignment:
    global_ptr &operator=(const global_ptr &r) noexcept;
    global_ptr &operator=(global_ptr &&r) noexcept;
    global_ptr &operator=(pointer r) noexcept;
    global_ptr &operator=(nullptr_t) noexcept;

    //observers:
    reference operator[](size_t pos) const noexcept;
    pointer get() const noexcept;
    explicit operator bool() const noexcept;

    //modifiers:
    pointer release() noexcept;
    void reset(pointer p) noexcept;
    void reset(nullptr_t p = nullptr) noexcept;
    void swap(global_ptr& r) noexcept;

    global_ptr &operator++() noexcept;
    global_ptr operator++(int) noexcept;
    global_ptr &operator--() noexcept;
    global_ptr operator--(int) noexcept;
    global_ptr &operator+=(difference_type r) noexcept;
    global_ptr &operator-=(difference_type r) noexcept;
    global_ptr operator+(difference_type r) noexcept;
    global_ptr operator-(difference_type r) noexcept;
};

template<class T, class U>
bool operator==(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator!=(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;

template<class T>
bool operator==(const global_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const global_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator<(const global_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator>(const global_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const global_ptr<T>& x) noexcept;
template<class T>
bool operator<=(const global_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const global_ptr<T>& x) noexcept;
template<class T>
bool operator>=(const global_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const global_ptr<T>& x) noexcept;

template<class T>
void swap(global_ptr<T>& a, global_ptr<T>& b) noexcept;

}
```

### `local_ptr` 类

```cpp
namespace cl
{
template <class T> class local_ptr
{
public:
    struct size_type
    {
        explicit constexpr size_type(size_t size);
        operator size_t();
    };

    //types:
    typedef T element_type;
    typedef ptrdiff_t difference_type;
    typedef add_local_t<T>& reference;
    typedef const add_local_t<T>& const_reference;
    typedef add_local_t<T>* pointer;
    typedef const add_local_t<T>* const_pointer;

    //constructors:
    constexpr local_ptr() noexcept;
    explicit local_ptr(pointer p) noexcept;
    local_ptr(const local_ptr &r) noexcept;
    local_ptr(local_ptr &&r) noexcept;
    constexpr local_ptr(nullptr_t) noexcept;

    //assignment:
    local_ptr &operator=(const local_ptr &r) noexcept;
    local_ptr &operator=(local_ptr &&r) noexcept;
    local_ptr &operator=(pointer r) noexcept;
    local_ptr &operator=(nullptr_t) noexcept;

    //observers:
```

```cpp
add_lvalue_reference_t<add_local_t<T>> operator*() const noexcept;
pointer operator->() const noexcept;
pointer get() const noexcept;
explicit operator bool() const noexcept;

//modifiers:
pointer release() noexcept;
void reset(pointer p = pointer()) noexcept;
void swap(local_ptr& r) noexcept;

local_ptr &operator++() noexcept;
local_ptr operator++(int) noexcept;
local_ptr &operator--() noexcept;
local_ptr operator--(int) noexcept;
local_ptr &operator+=(difference_type r) noexcept;
local_ptr &operator-=(difference_type r) noexcept;
local_ptr operator+(difference_type r) noexcept;
local_ptr operator-(difference_type r) noexcept;
};

template <class T> class local_ptr<T[]>
{
public:
  //types:
  typedef T element_type;
  typedef ptrdiff_t difference_type;
  typedef add_local_t<T>& reference;
  typedef const add_local_t<T>& const_reference;
  typedef add_local_t<T>* pointer;
  typedef const add_local_t<T>* const_pointer;

  //constructors:
  constexpr local_ptr() noexcept;
  explicit local_ptr(pointer p) noexcept;
  local_ptr(const local_ptr& r) noexcept;
  local_ptr(local_ptr&& r) noexcept;
  constexpr local_ptr(nullptr_t) noexcept;

  //assignment:
  local_ptr& operator=(const local_ptr& r) noexcept;
  local_ptr& operator=(local_ptr&& r) noexcept;
  local_ptr& operator=(pointer r) noexcept;
  local_ptr& operator=(nullptr_t) noexcept;

  //observers:
  reference operator[](size_t pos) const noexcept;
  pointer get() const noexcept;
  explicit operator bool() const noexcept;

  //modifiers:
  pointer release() noexcept;
  void reset(pointer p) noexcept;
  void reset(nullptr_t p = nullptr) noexcept;
  void swap(local_ptr& r) noexcept;

  local_ptr& operator++() noexcept;
  local_ptr operator++(int) noexcept;
  local_ptr& operator--() noexcept;
  local_ptr operator--(int) noexcept;
  local_ptr& operator+=(difference_type r) noexcept;
  local_ptr& operator-=(difference_type r) noexcept;
  local_ptr operator+(difference_type r) noexcept;
  local_ptr operator-(difference_type r) noexcept;

};

template<class T, class U>
bool operator==(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator!=(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator<(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator>(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator<=(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;
template<class T, class U>
bool operator>=(const local_ptr<T>& a, const local_ptr<U>& b) noexcept;

template<class T>
bool operator==(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator!=(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator<(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator>(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator<=(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const local_ptr<T>& x) noexcept;
template<class T>
bool operator>=(const local_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const local_ptr<T>& x) noexcept;

template<class T>
void swap(local_ptr<T>& a, local_ptr<T>& b) noexcept;

}
```

#### private_ptr 类

```cpp
namespace cl
{
template <class T> class private_ptr
{
public:
    //types:
    typedef T element_type;
    typedef ptrdiff_t difference_type;
    typedef add_private_t<T>& reference;
    typedef const add_private_t<T>& const_reference;
    typedef add_private_t<T>* pointer;
    typedef const add_private_t<T>* const_pointer;

    //constructors:
    constexpr private_ptr() noexcept;
    explicit private_ptr(pointer p) noexcept;
    private_ptr(const private_ptr &r) noexcept;
    private_ptr(private_ptr &&r) noexcept;
    constexpr private_ptr(nullptr_t) noexcept;

    //assignment:
    private_ptr &operator=(const private_ptr &r) noexcept;
    private_ptr &operator=(private_ptr &&r) noexcept;
    private_ptr &operator=(pointer r) noexcept;
    private_ptr &operator=(nullptr_t) noexcept;

    //observers:
    add_lvalue_reference_t<add_private_t<T>> operator*() const noexcept;
    pointer operator->() const noexcept;
    pointer get() const noexcept;
    explicit operator bool() const noexcept;

    //modifiers:
    pointer release() noexcept;
    void reset(pointer p = pointer()) noexcept;
    void swap(private_ptr& r) noexcept;

    private_ptr &operator++() noexcept;
    private_ptr operator++(int) noexcept;
    private_ptr &operator--() noexcept;
    private_ptr operator--(int) noexcept;
    private_ptr &operator+=(difference_type r) noexcept;
    private_ptr &operator-=(difference_type r) noexcept;
    private_ptr operator+(difference_type r) noexcept;
    private_ptr operator-(difference_type r) noexcept;
};

template <class T> class private_ptr<T[]> {
public:
    //types:
    typedef T element_type;
    typedef ptrdiff_t difference_type;
    typedef add_private_t<T>& reference;
    typedef const add_private_t<T>& const_reference;
    typedef add_private_t<T>* pointer;
    typedef const add_private_t<T>* const_pointer;

    //constructors:
    constexpr private_ptr() noexcept;
    explicit private_ptr(pointer p) noexcept;
    private_ptr(const private_ptr &r) noexcept;
    private_ptr(private_ptr &&r) noexcept;
    constexpr private_ptr(nullptr_t) noexcept;

    //assignment:
    private_ptr &operator=(const private_ptr &r) noexcept;
    private_ptr &operator=(private_ptr &&r) noexcept;
    private_ptr &operator=(pointer r) noexcept;
    private_ptr &operator=(nullptr_t) noexcept;

    //observers:
    reference operator[](size_t pos) const noexcept;
    pointer get() const noexcept;
    explicit operator bool() const noexcept;

    //modifiers:
    pointer release() noexcept;
    void reset(pointer p) noexcept;
    void reset(nullptr_t p = nullptr) noexcept;
    void swap(private_ptr& r) noexcept;

    private_ptr& operator++() noexcept;
    private_ptr operator++(int) noexcept;
    private_ptr& operator--() noexcept;
    private_ptr operator--(int) noexcept;
    private_ptr &operator+=(difference_type r) noexcept;
    private_ptr &operator-=(difference_type r) noexcept;
    private_ptr operator+(difference_type r) noexcept;
    private_ptr operator-(difference_type r) noexcept;
};

template<class T, class U>
bool operator==(const private_ptr<T>& a, const private_ptr<U>& b) noexcept;
template<class T, class U>
bool operator!=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;

template<class T>
bool operator==(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator<(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator>(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator<=(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator>=(const private_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const private_ptr<T> &x) noexcept;

template<class T>
void swap(private_ptr<T>& a, private_ptr<T>& b) noexcept;

}
```

#### constant_ptr 类

```cpp
namespace cl
{
    template <class T> class constant_ptr
    {
    public:
        //types:
        typedef T element_type;
```




```cpp
typedef ptrdiff_t difference_type;
typedef add_constant_t<T>& reference;
typedef const add_constant_t<T>& const_reference;
typedef add_constant_t<T>* pointer;
typedef const add_constant_t<T>* const_pointer;

//构造器:
constexpr constant_ptr() noexcept;
explicit constant_ptr(pointer p) noexcept;
constant_ptr(const constant_ptr &r) noexcept;
constant_ptr(constant_ptr&& r) noexcept;
constexpr constant_ptr(nullptr_t) noexcept;

//赋值:
constant_ptr& operator=(const constant_ptr &r) noexcept;
constant_ptr& operator=(constant_ptr&& r) noexcept;
constant_ptr& operator=(pointer r) noexcept;
constant_ptr& operator=(nullptr_t) noexcept;

//观察者:
add_lvalue_reference_t<add_constant_t<T>> operator*() const noexcept;
pointer operator->() const noexcept;
pointer get() const noexcept;
explicit operator bool() const noexcept;

//修改器:
pointer release() noexcept;
void reset(pointer p = pointer()) noexcept;
void swap(constant_ptr& r) noexcept;

constant_ptr& operator++() noexcept;
constant_ptr operator++(int) noexcept;
constant_ptr& operator--() noexcept;
constant_ptr operator--(int) noexcept;
constant_ptr& operator+=(difference_type r) noexcept;
constant_ptr& operator-=(difference_type r) noexcept;
constant_ptr operator+(difference_type r) noexcept;
constant_ptr operator-(difference_type r) noexcept;
};

template <class T> class constant_ptr<T[]>
{
public:
//类型:
typedef T element_type;
typedef ptrdiff_t difference_type;
typedef add_constant_t<T>& reference;
typedef const add_constant_t<T>& const_reference;
typedef add_constant_t<T>* pointer;
typedef const add_constant_t<T>* const_pointer;

//构造器:
constexpr constant_ptr() noexcept;
explicit constant_ptr(pointer p) noexcept;
constant_ptr(const constant_ptr &r) noexcept;
constant_ptr(constant_ptr&& r) noexcept;
constexpr constant_ptr(nullptr_t) noexcept;

//赋值:
constant_ptr& operator=(const constant_ptr& r) noexcept;
constant_ptr& operator=(constant_ptr&& r) noexcept;
constant_ptr& operator=(pointer r) noexcept;
constant_ptr& operator=(nullptr_t) noexcept;

//观察者:
reference operator[](size_t pos) const noexcept;
pointer get() const noexcept;
explicit operator bool() const noexcept;

//修改器:
pointer release() noexcept;
void reset(pointer p) noexcept;
void reset(nullptr_t p = nullptr) noexcept;
void swap(constant_ptr& r) noexcept;

constant_ptr& operator++() noexcept;
constant_ptr operator++(int) noexcept;
constant_ptr& operator--() noexcept;
constant_ptr operator--(int) noexcept;
constant_ptr& operator+=(difference_type r) noexcept;
constant_ptr& operator-=(difference_type r) noexcept;
constant_ptr operator+(difference_type r) noexcept;
constant_ptr operator-(difference_type r) noexcept;
};

template<class T, class U>
bool operator==(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator!=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;

template<class T>
bool operator==(const constant_ptr<T> &x, nullptr_t) noexcept;
template<class T>
bool operator==(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const constant_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator!=(nullptr_t, const constant_ptr<T>& x) noexcept;
template<class T>
bool operator<(const constant_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<(nullptr_t, const constant_ptr<T>& x) noexcept;
template<class T>
bool operator>(const constant_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>(nullptr_t, const constant_ptr<T>& x) noexcept;
template<class T>
bool operator<=(const constant_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator<=(nullptr_t, const constant_ptr<T>& x) noexcept;
template<class T>
bool operator>=(const constant_ptr<T>& x, nullptr_t) noexcept;
template<class T>
bool operator>=(nullptr_t, const constant_ptr<T>& x) noexcept;
template<class T>
void swap(constant_ptr<T>& a, constant_ptr<T>& b) noexcept;
}
```

#### 构造器

```cpp
constexpr global_ptr() noexcept;
constexpr local_ptr() noexcept;
constexpr private_ptr() noexcept;
constexpr constant_ptr() noexcept;
```

构造一个不指向任何对象的对象。

```cpp
explicit global_ptr(pointer p) noexcept;
explicit local_ptr(pointer p) noexcept;
explicit private_ptr(pointer p) noexcept;
explicit constant_ptr(pointer p) noexcept;
```

构造一个指向 `p` 的对象。

```cpp
global_ptr(const global_ptr& r) noexcept;
local_ptr(const local_ptr& r) noexcept;
private_ptr(const private_ptr& r) noexcept;
constant_ptr(const constant_ptr& r) noexcept;
```

拷贝构造器。

```cpp
global_ptr(global_ptr&& r) noexcept;
local_ptr(local_ptr&& r) noexcept;
private_ptr(private_ptr&& r) noexcept;
constant_ptr(constant_ptr&& r) noexcept;
```

移动构造器。

```cpp
constexpr global_ptr(nullptr_t) noexcept;
constexpr local_ptr(nullptr_t) noexcept;
constexpr private_ptr(nullptr_t) noexcept;
constexpr constant_ptr(nullptr_t) noexcept;
```

构造一个初始化为 `nullptr` 的对象。

#### 赋值运算符

```cpp
global_ptr& operator=(const global_ptr& r) noexcept;
local_ptr& operator=(const local_ptr& r) noexcept;
private_ptr& operator=(const private_ptr& r) noexcept;
constant_ptr& operator=(const constant_ptr& r) noexcept;
```

拷贝赋值运算符。

```cpp
global_ptr& operator=(global_ptr&& r) noexcept;
local_ptr& operator=(local_ptr&& r) noexcept;
private_ptr& operator=(private_ptr&& r) noexcept;
constant_ptr& operator=(constant_ptr&& r) noexcept;
```

移动赋值运算符。

```cpp
global_ptr& operator=(pointer r) noexcept;
local_ptr& operator=(pointer r) noexcept;
private_ptr& operator=(pointer r) noexcept;
constant_ptr& operator=(pointer r) noexcept;
```

将指针 `r` 赋值给内部存储的指针。

```cpp
global_ptr& operator=(nullptr_t) noexcept;
local_ptr& operator=(nullptr_t) noexcept;
private_ptr& operator=(nullptr_t) noexcept;
constant_ptr& operator=(nullptr_t) noexcept;
```

将 `nullptr` 赋值给内部存储的指针。

#### 观察者

```cpp
add_lvalue_reference_t<add_global_t<T>> operator*() const noexcept;
add_lvalue_reference_t<add_local_t<T>> operator*() const noexcept;
add_lvalue_reference_t<add_private_t<T>> operator*() const noexcept;
add_lvalue_reference_t<add_constant_t<T>> operator*() const noexcept;
```

返回 `*get()`。该运算符仅在显式地址空间指针类的单对象版本中定义。如果 `get() == nullptr`，该运算符的结果是未定义的。

```cpp
pointer operator->() const noexcept;
```

返回 `get()`。该运算符仅在显式地址空间指针类的单对象版本中定义。如果 `get() == nullptr`，该运算符的结果是未定义的。

```cpp
reference operator[](size_t pos) const noexcept;
```

返回 `get()[pos]`。下标运算符仅在数组类型的特化版本 `global_ptr<T>`、`local_ptr<T>`、`private_ptr<T>` 和 `constant_ptr<T>` 中定义。如果 `pos >=` 内部指针所指向数组的元素数量，该运算符的结果是未定义的。

```cpp
pointer get() const noexcept;
```

返回内部存储的指针。

```cpp
explicit operator bool() const noexcept;
```

返回 `get() != nullptr`。

#### 修改器

```cpp
pointer release() noexcept;
```

将 `nullptr` 赋值给内部存储的指针，并返回在调用 `release` 开始时 `get()` 的值。

```cpp
void reset(pointer p = pointer()) noexcept;
```

将 `p` 赋值给内部存储的指针。该函数仅在显式地址空间指针类的单对象版本中定义。




#### 空间指针类

```cpp
void reset(pointer p) noexcept;
```

将 `p` 赋值给存储的指针。仅针对数组类型，在特化的 `global_ptr<T[]>`、`local_ptr<T[]>`、`private_ptr<T[]>` 和 `constant_ptr<T[]>` 版本中定义。

```cpp
void reset(nullptr_t p = nullptr) noexcept;
```

等效于 `reset(pointer())`。仅针对数组类型，在特化的 `global_ptr<T[]>`、`local_ptr<T[]>`、`private_ptr<T[]>` 和 `constant_ptr<T[]>` 版本中定义。

```cpp
void swap(global_ptr& r) noexcept;
void swap(local_ptr& r) noexcept;
void swap(private_ptr& r) noexcept;
void swap(constant_ptr& r) noexcept;
```

对存储的指针调用 `swap`。

```cpp
global_ptr &operator++() noexcept;
local_ptr &operator++() noexcept;
private_ptr &operator++() noexcept;
constant_ptr &operator++() noexcept;
```

前置递增运算符。将存储的指针递增 1。

```cpp
global_ptr operator++(int) noexcept;
local_ptr operator++(int) noexcept;
private_ptr operator++(int) noexcept;
constant_ptr operator++(int) noexcept;
```

后置递增运算符。将存储的指针递增 1。

```cpp
global_ptr &operator--() noexcept;
local_ptr &operator--() noexcept;
private_ptr &operator--() noexcept;
constant_ptr &operator--() noexcept;
```

前置递减运算符。将存储的指针递减 1。

```cpp
global_ptr operator--(int) noexcept;
local_ptr operator--(int) noexcept;
private_ptr operator--(int) noexcept;
constant_ptr operator--(int) noexcept;
```

后置递减运算符。将存储的指针递减 1。

```cpp
global_ptr &operator+=(difference_type r) noexcept;
local_ptr &operator+=(difference_type r) noexcept;
private_ptr &operator+=(difference_type r) noexcept;
constant_ptr &operator+=(difference_type r) noexcept;
```

将 `r` 加到存储的指针上，并返回 *this。

```cpp
global_ptr &operator-=(difference_type r) noexcept;
local_ptr &operator-=(difference_type r) noexcept;
private_ptr &operator-=(difference_type r) noexcept;
constant_ptr &operator-=(difference_type r) noexcept;
```

将 `r` 从存储的指针中减去，并返回 *this。

```cpp
global_ptr operator+(difference_type r) noexcept;
local_ptr operator+(difference_type r) noexcept;
private_ptr operator+(difference_type r) noexcept;
constant_ptr operator+(difference_type r) noexcept;
```

将 `r` 加到存储的指针上，并返回 `operator+` 开始时 *this 持有的值。

```cpp
global_ptr operator-(difference_type r) noexcept;
local_ptr operator-(difference_type r) noexcept;
private_ptr operator-(difference_type r) noexcept;
constant_ptr operator-(difference_type r) noexcept;
```

将 `r` 从存储的指针中减去，并返回 `operator-` 开始时 *this 持有的值。

### 非成员函数

```cpp
template<class T, class U>
bool operator==(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator==(const local_ptr<T> &a, const local_ptr<U> &b) noexcept;
template<class T, class U>
bool operator==(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator==(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
```

显式地址空间指针类的比较 `operator==`。

```cpp
template<class T>
bool operator==(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator==(const global_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator==(nullptr_t, const local_ptr<T> &x) noexcept;
template<class T>
bool operator==(const local_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator==(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator==(const private_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator==(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator==(const constant_ptr<T> &x, nullptr_t) noexcept;
```

显式地址空间指针类与 `nullptr_t` 的比较 `operator==`。

```cpp
template<class T, class U>
bool operator!=(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator!=(const local_ptr<T> &a, const local_ptr<U> &b) noexcept;
template<class T, class U>
bool operator!=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator!=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
```

显式地址空间指针类的比较 `operator!=`。

```cpp
template<class T>
bool operator!=(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const global_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator!=(nullptr_t, const local_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const local_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator!=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const private_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator!=(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator!=(const constant_ptr<T> &x, nullptr_t) noexcept;
```

显式地址空间指针类与 `nullptr_t` 的比较 `operator!=`。

```cpp
template<class T, class U>
bool operator<(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const local_ptr<T> &a, const local_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
```

显式地址空间指针类的比较 `operator<`。

```cpp
template<class T>
bool operator<(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator<(const global_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator<(nullptr_t, const local_ptr<T> &x) noexcept;
template<class T>
bool operator<(const local_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator<(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator<(const private_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator<(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator<(const constant_ptr<T> &x, nullptr_t) noexcept;
```

显式地址空间指针类与 `nullptr_t` 的比较 `operator<`。

```cpp
template<class T, class U>
bool operator<(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const local_ptr<T> &a, const local_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
```

显式地址空间指针类的比较 `operator<`。

```cpp
template<class T>
bool operator>(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator>(const global_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator>(nullptr_t, const local_ptr<T> &x) noexcept;
template<class T>
bool operator>(const local_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator>(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator>(const private_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator>(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator>(const constant_ptr<T> &x, nullptr_t) noexcept;
```

显式地址空间指针类与 `nullptr_t` 的比较 `operator>`。

```cpp
template<class T, class U>
bool operator<=(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const local_ptr<T> &a, const local_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator<=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
```

显式地址空间指针类的比较 `operator<=`。





```cpp
template<class T>
bool operator<=(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator<=(const global_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator<=(nullptr_t, const local_ptr<T> &x) noexcept;
template<class T>
bool operator<=(const local_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator<=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator<=(const private_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator<=(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator<=(const constant_ptr<T> &x, nullptr_t) noexcept;
```

用于显式地址空间指针类与 `nullptr_t` 之间的比较 `operator<=`。

```cpp
template<class T, class U>
bool operator>=(const global_ptr<T> &a, const global_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const local_ptr<T> &a, const local_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const private_ptr<T> &a, const private_ptr<U> &b) noexcept;
template<class T, class U>
bool operator>=(const constant_ptr<T> &a, const constant_ptr<U> &b) noexcept;
```

用于显式地址空间指针类的比较 `operator>=`。

```cpp
template<class T>
bool operator>=(nullptr_t, const global_ptr<T> &x) noexcept;
template<class T>
bool operator>=(const global_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator>=(nullptr_t, const local_ptr<T> &x) noexcept;
template<class T>
bool operator>=(const local_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator>=(nullptr_t, const private_ptr<T> &x) noexcept;
template<class T>
bool operator>=(const private_ptr<T> &x, nullptr_t) noexcept;

template<class T>
bool operator>=(nullptr_t, const constant_ptr<T> &x) noexcept;
template<class T>
bool operator>=(const constant_ptr<T> &x, nullptr_t) noexcept;
```

用于显式地址空间指针类与 `nullptr_t` 之间的比较 `operator>=`。

```cpp
template<class T>
void swap(global_ptr<T>& a, global_ptr<T>& b) noexcept;
template<class T>
void swap(local_ptr<T>& a, local_ptr<T>& b) noexcept;
template<class T>
void swap(private_ptr<T>& a, private_ptr<T>& b) noexcept;
template<class T>
void swap(constant_ptr<T>& a, constant_ptr<T>& b) noexcept;
```

调用 `a.swap(b)`

### 3.4.4. 其他函数

OpenCL C++ 地址空间库实现了地址空间查询和转换函数。转换函数允许将泛型地址空间中的指针显式转换为全局、局部和私有地址空间中的指针。

### get_mem_fence

```cpp
template <class T>
mem_fence get_mem_fence (T *ptr);
```

返回 `ptr` 的 `mem_fence` 值。`ptr` 必须是泛型指针，且不能是显式地址空间指针（`global_ptr<>`、`local_ptr<>`、`private_ptr<>` 和 `constant_ptr<>`）或指向地址空间存储类的指针（`global<*>`、`local<*>`、`priv<*>` 和 `constant<*>`）。

### dynamic_asptr_cast

```cpp
template<class T, class U>
T dynamic_asptr_cast(U *ptr);
```

如果 `dynamic_asptr_cast` 可以将 `ptr` 转换为指定的地址空间，则返回指向 `T` 中指定的地址空间指针类区域的指针。否则返回 `nullptr`。只有 `global_ptr<U>`、`local_ptr<U>` 和 `private_ptr<U>` 是有效的 `T` 模板参数。`ptr` 必须是泛型指针，且不能是显式地址空间指针（`global_ptr<>`、`local_ptr<>`、`private_ptr<>` 和 `constant_ptr<>`）或指向地址空间存储类的指针（`global<>*`、`local<>*`、`priv<>*` 和 `constant<>*`）。

### static_asptr_cast

```cpp
template <class T, class U>
local_ptr<T> static_asptr_cast(local_ptr<U> const& ptr) noexcept;
template <class T, class U>
global_ptr<T> static_asptr_cast(global_ptr<U> const& ptr) noexcept;
template <class T, class U>
constant_ptr<T> static_asptr_cast(constant_ptr<U> const& ptr) noexcept;
template <class T, class U>
private_ptr<T> static_asptr_cast(private_ptr<U> const& ptr) noexcept;
```

表达式 `static_cast(r.get())` 应当是格式良好的。

### reinterpret_asptr_cast

```cpp
template <class T, class U>
local_ptr<T> reinterpret_asptr_cast(local_ptr<U> const& ptr) noexcept;
template <class T, class U>
global_ptr<T> reinterpret_asptr_cast(global_ptr<U> const& ptr) noexcept;
template <class T, class U>
constant_ptr<T> reinterpret_asptr_cast(constant_ptr<U> const& ptr) noexcept;
template <class T, class U>
private_ptr<T> reinterpret_asptr_cast(private_ptr<U> const& ptr) noexcept;
```

表达式 `reinterpret_cast(r.get())` 应当是格式良好的。

### 3.4.5. 限制

- 1. 使用 `global`、`local` 和 `constant` 存储类分配的对象只能以引用或指针的形式传递给函数

```cpp
#include <opencl_memory>
#include <opencl_array>
using namespace cl;

kernel void foo(global<array<int, 5>> val) {
    // 错误：在全局
    //         地址空间中按值传递的变量
    //...
}

kernel void bar(global<array<int, 5>> &val) { // 正确
    //...
}

kernel void foobar(global_ptr<int> val) { // 正确
    //...
}

kernel void barfoo(global_ptr<int[]> val) { // 正确
    //...
}
```

- 2. `global`、`local`、`priv` 和 `constant` 存储类不能作为函数的返回类型

```cpp
#include <opencl_memory>
#include <opencl_array>
using namespace cl;

global<array<int, 5>> programVar;

global<array<int, 5>> foo() { // 错误：在全局
                             // 地址空间中按值返回的变量
    return programVar;
}

global<array<int, 5>> &bar() { // 正确
    return programVar;
}
```

- 3. 除非使用 `static` 关键字，否则 `global`、`local` 和 `constant` 存储类不能用于声明类成员

```cpp
#include <opencl_memory>
#include <opencl_array>
using namespace cl;

struct Foo {
    global<int> a; // 错误：类成员不能
                   // 限定地址空间
    local<array<int, 5>> b; // 错误：类成员不能
                            // 限定地址空间

    static global<int> c; // 正确
    static local<array<int, 5>> d; // 正确
};
```

- 4. 除非使用 *static* 关键字，否则全局存储类不能用于在函数作用域声明变量

```cpp
#include <opencl_memory>
using namespace cl;

kernel void foo() {
    global<int> b; // 错误
    static global<int> b; // 正确
}
```

- 5. 局部变量只能在核函数作用域、程序作用域以及使用 *static* 关键字时声明

```cpp
#include <opencl_memory>
#include <opencl_array>
using namespace cl;

// 一个分配在
// 局部地址空间中的 5 个 int 的数组。
local<array<int, 5>> a = { 10 }; // 正确：程序作用域局部
                                 // 变量

kernel void foo() {
    // 一个分配在
    // 局部地址空间中的单个 int
    local<int> b{1}; // 正确
    static local<int> d{1}; // 正确

    if(get_local_id(0) == 0) {
        // 局部地址空间中变量的例子
        // 但未在 __kernel 函数作用域中声明。
        local<int> c{2}; // 不允许
    }
}
```

- 6. 使用全局存储类分配的对象必须使用常量表达式参数进行初始化

```cpp
#include <opencl_memory>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    int a = get_local_id(0);
    static global<int> b{a}; // 未定义行为
    static global<int> c{0}; // 正确
}
```

- 7. 使用常量存储类分配的对象的构造函数必须是常量表达式

```cpp
#include <opencl_memory>
#include <opencl_work_item>
using namespace cl;

constant<int> b{0}; // 正确

kernel void foo() {
    int a = get_local_id(0);
    static constant<int> b{a}; // 未定义行为
}
```

- 8. 常量变量必须进行初始化

```cpp
#include <opencl_memory>
using namespace cl;

constant<int> a{0}; // 正确
constant<int> b; // 错误：常量变量必须初始化

kernel void foo() {
    static constant<int> c{0}; // 正确
    static constant<int> d; // 错误：常量变量必须初始化
}
```

- 9. `priv` 存储类不能用于在程序作用域声明变量或使用 `static` 说明符。

```cpp
#include <opencl_memory>
using namespace cl;

priv<int> a{0}; // 错误：程序作用域中的 priv 变量

kernel void foo() {
    static priv<int> c{0}; // 错误：带有 static 说明符的 priv 变量
    priv<int> d; // 正确
}
```

- 10. 在 `constant` 存储类中使用的 T 类型不能有任何用户定义的构造函数、析构函数、运算符和方法

```cpp
#include <opencl_memory>
using namespace cl;

struct bar {
    int get() { return 10; }
};

kernel void foo() {
    constant<bar> a;
    int b = a.get() // 未定义行为
}
```

- 11. 在 `global`、`local`、`priv` 和 `constant` 存储类中使用的 T 类型不能是密封类





## 3.4.5. 规则

11. 在全局和局部对象的构造函数和析构函数中使用工作组屏障或依赖特定工作项被执行可能导致未定义行为。

```cpp
#include <opencl_memory>
#include <opencl_synchronization>
using namespace cl;

struct Foo {
    Foo() {
        work_group_barrier(mem_fence::local); // not allowed
    }

    ~Foo() {
        if(get_local_id(0) != 5) { // not allowed
            while(1) {}
        }
    }
};

kernel void bar() {
    local<Foo> a;
}
```

12. 内核作用域中的所有局部（地址空间）变量声明应在任何显式 return 语句之前声明。在 return 语句之后声明局部变量可能导致未定义行为。鼓励实现至少在此类情况下生成警告。

## 3.4.6. 示例

### 示例 1

将显式地址空间存储对象传递给内核的示例。

```cpp
#include <opencl_memory>
using namespace cl;

kernel void foo(global<int> *arg) {
    //...
}
```

### 示例 2

将显式地址空间指针对象传递给内核的示例。

```cpp
#include <opencl_memory>
using namespace cl;

kernel void foo(global_ptr<int> arg) {
    //...
}
```

### 示例 3

将通用指针强制转换为显式地址空间指针对象的示例。这是运行时操作，dynamic_asptr_cast 可能失败。

```cpp
#include <opencl_memory>
using namespace cl;

kernel void foo(global_ptr<int> arg) {
    int *ptr = arg;
    auto globalPtr = dynamic_asptr_cast<global_ptr<int>>(ptr);
    if(globalPtr)
    {
        //...
    }
}
```

### 示例 4

使用具有显式地址空间存储类别的数组的示例。

```cpp
#include <opencl_memory>
#include <opencl_array>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    local<array<int, 2>> localArray;
    if(get_local_id(0) == 0) {
        for(auto it = localArray.begin(); it != localArray.end(); ++it)
            *it = 0;
    }
    work_group_barrier(mem_fence::local);
    localArray[0] += 1;
}
```

### 示例 5

使用具有显式地址空间存储类别的基本类型的示例。

```cpp
#include <opencl_memory>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    local<int> a;
    if(get_local_id(0) == 0)
        a = 1;

    work_group_barrier(mem_fence::local);
    if(get_local_id(0) == 1)
        a += 1;
}
```

## 3.5. 特化常量库

特化常量是在以中间表示格式（例如 SPIR-V）初始生成模块之前不会具有已知常量值的对象。此类对象称为特化常量。应用程序可以为特化常量提供值，这些值将在从中间格式构建程序时使用。

### 3.5.1. 头文件 <opencl_spec_constant> 概要

```cpp
namespace cl
{
template<class T, unsigned int ID>
struct spec_constant
{
    spec_constant() = delete;
    spec_constant(const spec_constant &) = default;
    spec_constant(spec_constant&&) = default;

    constexpr spec_constant(const T& value);

    spec_constant& operator=(const spec_constant&) = delete;
    spec_constant& operator=(spec_constant&&) = delete;

    const T& get() const noexcept;

    operator const T&() const noexcept;
};

template<class T, unsigned int ID>
const T& get(const spec_constant<T, ID>& r) noexcept;
}
```

### 3.5.2. spec_constant 类方法和 get 函数

#### spec_constant::spec_constant

```cpp
constexpr spec_constant(const T& value);
```

spec_constant 类的构造函数。value 参数是特化常量的默认值，如果主机 API 未设置值，将使用该默认值。它必须是字面值。

#### get

```cpp
const T& get() const noexcept;

operator const T&() const noexcept;

template<class T, unsigned int ID>
const T& get(const spec_constant<T, ID>& r) noexcept;
```

返回特化常量的值。如果对象未由主机特化，将返回默认值。

### 3.5.3. 要求

特化常量变量不能定义为 `constexpr`。

#### 数据

`spec_constant` 类模板中的模板参数 T 表示特化常量的数据类型。类型 T 必须是整型或浮点类型。

#### ID

`spec_constant` 类模板中的模板参数 ID 表示特化常量的唯一 ID，可用于从主机 API 设置值。ID 的值必须在此编译单元内以及与其链接的任何其他模块中唯一。

### 3.5.4. 示例

#### 示例 1

在内核中使用特化常量的示例。

```cpp
#include <opencl_spec_constant>
cl::spec_constant<int, 1> spec1{ 255 };
constexpr cl::spec_constant<int, 2> spec2{ 255 }; // error, constexpr specialization
                                                // constant variables are not
allowed

kernel void myKernel()
{
    if(cl::get(spec1) == 255)
    {
        // do something if a default value is used
    }
    else
    {
        // do something if the spec constant was specialized by the host
    }
}
```

#### 示例 2

对 `cl::required_work_group_size` 属性中某一维度进行特化的示例。

```cpp
#include <opencl_spec_constant>
cl::spec_constant<int, 1> spec1{ 512 };

[[cl::required_work_group_size(spec1, 1, 1)]]
kernel void myKernel()
{
    //...
}
```

## 3.6. Half 包装库

OpenCL C++ 编程语言为内置 half 数据类型实现了一个包装类（参见*内置 Half 数据类型*一节）。该类方法执行来自*向量数据加载和存储函数*一节的隐式 `vload_half` 和 `vstore_half` 操作。

### 3.6.1. 头文件 <opencl_half> 概要

```cpp
namespace cl {
struct fp16
{
    fp16() = default;
    fp16(const fp16 &) = default;
    fp16(fp16 &&) = default;
    fp16 &operator=(const fp16 &) = default;
    fp16 &operator=(fp16 &&) = default;

    explicit operator bool() const noexcept;

#ifdef cl_khr_fp16
    fp16(half r) noexcept;
    fp16 &operator=(half r) noexcept;
    operator half() const noexcept;
#endif

    fp16(float r) noexcept;
    fp16 &operator=(float r) noexcept;
    operator float() const noexcept;

#ifdef cl_khr_fp64
    fp16(double r) noexcept;
    fp16 &operator=(double r) noexcept;
    operator double() const noexcept;
#endif

    fp16 &operator++() noexcept;
    fp16 operator++(int) noexcept;
    fp16 &operator--() noexcept;
    fp16 operator--(int) noexcept;
    fp16 &operator+=(const fp16 &r) noexcept;
    fp16 &operator-=(const fp16 &r) noexcept;
    fp16 &operator*=(const fp16 &r) noexcept;
    fp16 &operator/=(const fp16 &r) noexcept;
};

bool operator==(const fp16& lhs, const fp16& rhs) noexcept;
bool operator!=(const fp16& lhs, const fp16& rhs) noexcept;
bool operator<(const fp16& lhs, const fp16& rhs) noexcept;
bool operator>(const fp16& lhs, const fp16& rhs) noexcept;
bool operator<=(const fp16& lhs, const fp16& rhs) noexcept;
bool operator>=(const fp16& lhs, const fp16& rhs) noexcept;
fp16 operator+(const fp16& lhs, const fp16& rhs) noexcept;
fp16 operator-(const fp16& lhs, const fp16& rhs) noexcept;
fp16 operator*(const fp16& lhs, const fp16& rhs) noexcept;
fp16 operator/(const fp16& lhs, const fp16& rhs) noexcept;

}
```

### 3.6.2. 构造函数

```cpp
fp16(const half &r) noexcept;
```

使用 half 内置类型构造对象。

```cpp
fp16(const float &r) noexcept;
```

使用 float 内置类型构造对象。如果不支持 cl_khr_fp16 扩展，则使用默认舍入模式调用 vstore_half 内置函数。

```cpp
fp16(const double &r) noexcept;
```

使用 double 内置类型构造对象。如果不支持 cl_khr_fp16 扩展，则使用默认舍入模式调用 vstore_half 内置函数。仅当启用双精度支持时，才存在此构造函数。

### 3.6.3. 赋值运算符

```cpp
fp16 &operator=(const half &r) noexcept;
```

将 r 赋值给存储的 half 类型。

```cpp
fp16 &operator=(const float &r) noexcept;
```

将 r 赋值给存储的 half 类型。如果不支持 cl_khr_fp16 扩展，则使用默认舍入模式调用 vstore_half 内置函数。

```cpp
fp16 &operator=(const double &r) noexcept;
```

将 r 赋值给存储的 half 类型。如果不支持 cl_khr_fp16 扩展，则使用默认舍入模式调用 vstore_half 内置函数。仅当启用双精度支持时，才存在此运算符。

### 3.6.4. 转换运算符

```cpp
explicit operator bool() const noexcept;
```

返回 m != 0.0h。如果不支持 cl_khr_fp16 扩展，则调用 vload_half 内置函数。




### 3.6.5. 算术运算

```cpp
operator half() const noexcept;
```

转换运算符，用于转换为内置的 half 类型。

```cpp
operator float() const noexcept;
```

转换运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
operator double() const noexcept;
```

转换运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。仅当启用双精度支持时，该运算符才存在。

```cpp
fp16 &operator++() noexcept;
```

前置自增运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 operator++(int) noexcept;
```

后置自增运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 &operator--() noexcept;
```

前置自减运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 operator--(int) noexcept;
```

前置自减运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 &operator+=(const fp16 &r) noexcept;
```

加法赋值运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 &operator-=(const fp16 &r) noexcept;
```

减法赋值运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 &operator*=(const fp16 &r) noexcept;
```

乘法赋值运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 &operator/=(const fp16 &r) noexcept;
```

除法赋值运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

### 3.6.6. 非成员函数

```cpp
bool operator==(const fp16& lhs, const fp16& rhs) noexcept;
```

比较运算符 ==。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
bool operator!=(const fp16& lhs, const fp16& rhs) noexcept;
```

比较运算符 !=。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
bool operator<(const fp16& lhs, const fp16& rhs) noexcept;
```

比较运算符 <。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
bool operator>(const fp16& lhs, const fp16& rhs) noexcept;
```

比较运算符 >。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
bool operator<=(const fp16& lhs, const fp16& rhs) noexcept;
```

比较运算符 <=。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
bool operator>=(const fp16& lhs, const fp16& rhs) noexcept;
```

比较运算符 >=。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 内置函数。

```cpp
fp16 operator+(const fp16& lhs, const fp16& rhs) noexcept;
```

加法运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 operator-(const fp16& lhs, const fp16& rhs) noexcept;
```

减法运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 operator*(const fp16& lhs, const fp16& rhs) noexcept;
```

乘法运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

```cpp
fp16 operator/(const fp16& lhs, const fp16& rhs) noexcept;
```

除法运算符。如果未支持 `cl_khr_fp16` 扩展，则调用 `vload_half` 和 `vstore_half` 内置函数。

## 3.7. 向量封装库

OpenCL C++ 编程语言实现了一种在 OpenCL 设备上高效工作的向量封装类型。向量类支持从一组经过 swizzle 排列的组件元素或从内置向量类型构造新向量的方法。向量类可以转换为对应的内置向量类型。

*Size* 参数可以是以下值之一：2、3、4、8 或 16。任何其他值都应当导致编译失败。元素类型参数 *T* 必须是 *设备内置标量数据类型表* 中定义的基本标量类型之一，但不能是 void 类型。

### 3.7.1. 头文件 <opencl_vec> 概要

```cpp
namespace cl {
  static constexpr size_t undef_channel = static_cast<size_t>(-1);
  enum class channel : size_t { r = 0, g = 1, b = 2, a = 3, x = 0, y = 1, z = 2, w = 3,
undef = undef_channel };

template<class T, size_t Size>
struct vec
{
    using element_type = T;
    using vector_type = make_vector_t<T, Size>;
    static constexpr size_t size = Size;

    vec() = default;
    vec(const vec &) = default;
    vec(vec &&) = default;

    vec(const vector_type &r) noexcept;
    vec(vector_type &&r) noexcept;

    template <class... Params>
    vec(Params... params) noexcept;

    vec& operator=(const vec &) = default;
    vec& operator=(vec &&) = default;

    vec& operator=(const vector_type &r) noexcept;
    vec& operator=(vector_type &&r) noexcept;

    operator vector_type() const noexcept;

    vec& operator++() noexcept;
    vec& operator++(int) noexcept;
    vec& operator--() noexcept;
    vec& operator--(int) noexcept;
    vec& operator+=(const vec &r) noexcept;
    vec& operator+=(const element_type &r) noexcept;
    vec& operator-=(const vec &r) noexcept;
    vec& operator-=(const element_type &r) noexcept;
    vec& operator*=(const vec &r) noexcept;
    vec& operator*=(const element_type &r) noexcept;
    vec& operator/=(const vec &r) noexcept;
    vec& operator/=(const element_type &r) noexcept;
    vec& operator%=(const vec &r) noexcept;
    vec& operator%=(const element_type &r) noexcept;

    template <size_t... Sizes>
    auto swizzle() noexcept;

    template <size_t... Sizes>
    auto swizzle() const noexcept;

#ifndef SIMPLE_SWIZZLES
    auto x() noexcept;
...
}
auto xyzw() noexcept;
...
    auto zzzz() noexcept;
#endif
};

template <size_t... Swizzle, class Vec>
auto swizzle(Vec& v);
template <channel... Swizzle, class Vec>
auto swizzle(Vec& v);

template<class T, size_t Size>
make_vector_t<bool, Size> operator==(const vec<T, Size> &lhs,
                                     const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
make_vector_t<bool, Size> operator!=(const vec<T, Size> &lhs,
                                     const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
make_vector_t<bool, Size> operator<(const vec<T, Size> &lhs,
                                    const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
make_vector_t<bool, Size> operator>(const vec<T, Size> &lhs,
                                    const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
make_vector_t<bool, Size> operator<=(const vec<T, Size> &lhs,
                                     const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
make_vector_t<bool, Size> operator>=(const vec<T, Size> &lhs,
                                     const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator+(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator+(const vec<T, Size> &lhs, const T &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator+(const T &lhs, const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator-(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator-(const vec<T, Size> &lhs, const T &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator-(const T &lhs, const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator*(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator*(const vec<T, Size> &lhs, const T &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator*(const T &lhs, const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
```





```
vec<T
```

### 3.7.2. 构造函数

```
vec(const vector_type &r) noexcept;
```

拷贝构造函数。构造一个具有相应内建向量类型的对象。

```
vec(vector_type &&r) noexcept;
```

移动构造函数。构造一个具有相应内建向量类型的对象。

```
template <class... Params>
vec(Params... params) noexcept;
```

从分量元素的一个 swizzle 集合构造一个向量对象。

### 3.7.3. 赋值运算符

```
vec& operator=(const vector_type &r) noexcept;
```

拷贝赋值运算符。该运算符赋值一个相应的内建向量类型。

```
vec& operator=(vector_type &&r) noexcept;
```

移动赋值运算符。该运算符赋值一个相应的内建向量类型。

### 3.7.4. 转换运算符

```
operator vector_type() const noexcept;
```

转换运算符。该运算符从向量包装类转换为相应的内建向量类型。

### 3.7.5. 算术运算

```
vec& operator++() noexcept;
```

前置递增运算符。

```
vec& operator++(int) noexcept;
```

后置递增运算符。

```
vec& operator--() noexcept;
```

前置递减运算符。

```
vec& operator--(int) noexcept;
```

后置递减运算符。

```
vec& operator+=(const vec &r) noexcept;
vec& operator+=(const element_type &r) noexcept;
```

将 r 的每个元素就地加到当前向量的相应元素上。

```
vec& operator-=(const vec &r) noexcept;
vec& operator-=(const element_type &r) noexcept;
```

将 r 的每个元素从当前向量的相应元素中就地减去。

```
vec& operator*=(const vec &r) noexcept;
vec& operator*=(const element_type &r) noexcept;
```

将 r 的每个元素与当前向量的相应元素就地相乘。

```
vec& operator/=(const vec &r) noexcept;
vec& operator/=(const element_type &r) noexcept;
```

将当前向量的每个元素就地除以 r 的相应元素。

```
vec& operator%=(const vec &r) noexcept;
vec& operator%=(const element_type &r) noexcept;
```

将当前向量的每个元素就地除以 r 的相应元素并取余。

### 3.7.6. Swizzle 方法

所有 swizzle 方法都返回一个临时对象，表示原始向量成员元素的一个 swizzle 集合。swizzle 后的向量既可用作源（右值），也可用作目标（左值）。为了使右值和左值 swizzle 能够工作，这里返回一个中间 swizzled-vector 类，该类可以隐式转换为向量（右值求值）或被赋值。

```cpp
template <size_t... Sizes>
auto swizzle() noexcept;

template <size_t... Sizes>
auto swizzle() const noexcept;
```

返回一个向量 swizzle。Sizes 中指定的模板参数数量必须为 1 到 Size。Sizes 参数必须是通道值：channel::r、channel::b、…… Swizzle 字母可以重复或重新排序。

```cpp
auto x() noexcept;
...
auto xyzw() noexcept;
...
auto zzzz() noexcept;
```

返回一个 swizzle。仅当用户在包含 opencl_vec 头文件之前定义了 SIMPLE_SWIZZLES 宏时，才会生成这些 swizzle 方法。

### 3.7.7. 非成员函数

```cpp
template <size_t... Swizzle, class Vec>
auto swizzle(Vec& v);

template <channel... Swizzle, class Vec>
auto swizzle(Vec& v);
```

返回一个向量 swizzle。Sizes 中指定的模板参数数量必须为 1 到 Size。Sizes 参数必须是通道值：channel::r、channel::b、…… Swizzle 字母可以重复或重新排序。

```cpp
template<class T, size_t Size>
make_vector_t<bool, Size> operator==(const vec<T, Size> &lhs,
                                     const vec<T, Size> &rhs) noexcept;
```

如果 rhs 的所有元素都与 lhs 的相应元素比较相等，则返回 true。

```cpp
template<class T, size_t Size>
make_vector_t<bool, Size> operator!=(const vec<T, Size> &lhs,
                                    const vec<T, Size> &rhs) noexcept;
```

如果 `rhs` 的任一元素与 `lhs` 的相应元素比较不相等，则返回 `true`。

```cpp
template<class T, size_t Size>
make_vector_t<bool, Size> operator<(const vec<T, Size> &lhs,
                                   const vec<T, Size> &rhs) noexcept;
```

如果 `lhs` 的所有元素都小于 `rhs` 的相应元素，则返回 `true`。

```cpp
template<class T, size_t Size>
make_vector_t<bool, Size> operator>(const vec<T, Size> &lhs,
                                   const vec<T, Size> &rhs) noexcept;
```

如果 `lhs` 的所有元素都大于 `rhs` 的相应元素，则返回 `true`。

```cpp
template<class T, size_t Size>
make_vector_t<bool, Size> operator<=(const vec<T, Size> &lhs,
                                    const vec<T, Size> &rhs) noexcept;
```

如果 `lhs` 的所有元素都小于或等于 `rhs` 的相应元素，则返回 `true`。

```cpp
template<class T, size_t Size>
make_vector_t<bool, Size> operator>=(const vec<T, Size> &lhs,
                                    const vec<T, Size> &rhs) noexcept;
```

如果 `lhs` 的所有元素都大于或等于 `rhs` 的相应元素，则返回 `true`。

```cpp
template<class T, size_t Size>
vec<T, Size> operator+(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;

template<class T, size_t Size>
vec<T, Size> operator+(const vec<T, Size> &lhs, const T &rhs) noexcept;

template<class T, size_t Size>
vec<T, Size> operator+(const T &lhs, const vec<T, Size> &rhs) noexcept;
```

将 `rhs` 的每个元素加到 `lhs` 的相应元素上。

```cpp
template<class T, size_t Size>
vec<T, Size> operator-(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator-(const vec<T, Size> &lhs, const T &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator-(const T &lhs, const vec<T, Size> &rhs) noexcept;
```

将 rhs 的每个元素从 lhs 的相应元素中减去。

```cpp
template<class T, size_t Size>
vec<T, Size> operator*(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator*(const vec<T, Size> &lhs, const T &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator*(const T &lhs, const vec<T, Size> &rhs) noexcept;
```

将 rhs 的每个元素与 lhs 的相应元素相乘。

```cpp
template<class T, size_t Size>
vec<T, Size> operator/(const vec<T, Size> &lhs,
                       const vec<T, Size> &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator/(const vec<T, Size> &lhs, const T &rhs) noexcept;
template<class T, size_t Size>
vec<T, Size> operator/(const T &lhs, const vec<T, Size> &rhs) noexcept;
```

将 lhs 的每个元素除以 rhs 的相应元素。

## 3.8. 范围库

OpenCL C++ 实现了一个小型库，其中包含用于操作迭代器范围的有用工具。

### 3.8.1. 头文件 <opencl_range> 概要

```cpp
namespace cl
{
template <class It>
struct range_type
{
    constexpr range_type(It& it) noexcept;
    constexpr range_type(It& it, difference_type end) noexcept;
    constexpr range_type(It& it, difference_type begin,
                         difference_type end) noexcept;

    constexpr auto begin() noexcept;
    constexpr auto end() noexcept;
};

template <class It>
constexpr auto range(It& it) noexcept;

template <class It>
constexpr auto range(It& it, difference_type end) noexcept;

template <class It>
constexpr auto range(It& it, difference_type begin,
                     difference_type end) noexcept;

// difference_type is It::difference_type if present ptrdiff_t otherwise.

}
```

### 3.8.2. 范围类型

范围类型表示可迭代类型上的给定范围。具体取决于所使用的构造函数：

```cpp
constexpr range_type(It& it) noexcept;
```

表示从 begin(it) 到 end(it) 的范围。

```cpp
constexpr range_type(It& it, difference_type end) noexcept;
```

表示从 begin(it) 到 begin(it)+end 的范围。

```cpp
constexpr range_type(It& it, difference_type begin,
                     difference_type end) noexcept;
```

表示从 begin(it)+begin 到 begin(it)+end 的范围。





## 3.8.3. Range 函数

Range 函数有三种重载形式，与*range_type* 的构造函数相对应。它是一个用于构建*range_type* 的工厂函数。

> 该函数的主要目的是使得内建向量能够用于基于范围的 for 循环。

## 3.9. 向量工具库

OpenCL C++ 实现了一个向量工具库，其中包含多个辅助类，用于帮助操作内建向量。

### 3.9.1. 头文件 <opencl_vector_utility> 概要

```cpp
namespace cl
{
    template <size_t Channel, class Vec>
    constexpr remove_attrs_t<vector_element_t<Vec>> get(Vec & vector) noexcept;

    template <size_t Channel, class Vec>
    constexpr void set(Vec & vector, 
                       remove_attrs_t<vector_element_t<Vec>> value) noexcept;

    template <class Vec>
    struct channel_ref
    {
        using type = remove_attrs_t<vector_element_t<Vec>>;

        constexpr operator type() noexcept;
        constexpr channel_ref& operator=(type value) noexcept;
        constexpr channel_ref& operator +=(type value) noexcept;
        constexpr friend type operator +(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator -=(type value) noexcept;
        constexpr friend type operator -(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator *=(type value) noexcept;
        constexpr friend type operator *(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator /=(type value) noexcept;
        constexpr friend type operator /(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator %=(type value) noexcept;
        constexpr friend type operator %(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator ^=(type value) noexcept;
        constexpr friend type operator ^(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator &=(type value) noexcept;
        constexpr friend type operator &(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator |=(type value) noexcept;
        constexpr friend type operator |(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator++() noexcept;
        constexpr channel_ref operator++(int) noexcept;
        constexpr channel_ref& operator--() noexcept;
        constexpr channel_ref operator--(int) noexcept;
    };

    template <>
    struct channel_ref<floating_point_vector>
    {
        using type = remove_attrs_t<vector_element_t<floating_point_vector>>;

        constexpr operator type() noexcept;
        constexpr channel_ref& operator=(type value) noexcept;
        constexpr channel_ref& operator+=(type value) noexcept;
        constexpr friend type operator +(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator -=(type value) noexcept;
        constexpr friend type operator -(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator *=(type value) noexcept;
        constexpr friend type operator *(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator /=(type value) noexcept;
        constexpr friend type operator /(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator++() noexcept;
        constexpr channel_ref& operator++(int) noexcept;
        constexpr channel_ref& operator--() noexcept;
        constexpr channel_ref& operator--(int) noexcept;
    };

    template <>
    struct channel_ref<boolean_vector>
    {
        using type = remove_attrs_t<vector_element_t<boolean_vector>>;

        constexpr operator type() noexcept;
        constexpr channel_ref& operator=(type value) noexcept;
        constexpr channel_ref& operator+=(type value) noexcept;
        constexpr friend type operator +(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator -=(type value) noexcept;
        constexpr friend type operator -(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator *=(type value) noexcept;
        constexpr friend type operator *(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator /=(type value) noexcept;
        constexpr friend type operator /(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator %=(type value) noexcept;
        constexpr friend type operator %(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator ^=(type value) noexcept;
        constexpr friend type operator ^(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator &=(type value) noexcept;
        constexpr friend type operator &(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator |=(type value) noexcept;
        constexpr friend type operator |(channel_ref lhs, type rhs) noexcept;
        constexpr channel_ref& operator++() noexcept;
        constexpr channel_ref& operator++(int) noexcept;
    };

    template <class Vec>
    struct channel_ptr
    {
        constexpr channel_ptr() noexcept;
        constexpr channel_ptr(const channel_ref<Vec>& ref) noexcept;
        constexpr channel_ptr(const channel_ptr&) noexcept = default;
        constexpr channel_ptr(channel_ptr&&) noexcept = default;
        constexpr channel_ptr& operator=(const channel_ptr&) noexcept = default;
        constexpr channel_ptr& operator=(channel_ptr&&) noexcept = default;

        using type = remove_attrs_t<vector_element_t<Vec>>;

        constexpr channel_ref<Vec>& operator*() noexcept;
    };

    template <class Vec>
    struct vector_iterator : iterator<random_access_iterator_tag,
        remove_attrs_t<vector_element_t<remove_attrs_t<Vec>>>,
        ptrdiff_t,
        channel_ptr<remove_attrs_t<Vec>>,
        channel_ref<remove_attrs_t<Vec>>>
    {
        using type = remove_attrs_t<Vec>;

        constexpr vector_iterator(type& vector, size_t offset) noexcept;
        constexpr vector_iterator() noexcept = default;
        constexpr vector_iterator(const vector_iterator&) noexcept = default;
        constexpr vector_iterator(vector_iterator&&) noexcept = default;
        constexpr vector_iterator& operator=(
            const vector_iterator&) noexcept = default;
        constexpr vector_iterator& operator=(vector_iterator&&) noexcept = default;

        constexpr vector_iterator& operator+=(difference_type value) noexcept;
        constexpr friend vector_iterator operator+(const vector_iterator& lhs,
            difference_type rhs) noexcept;
        constexpr friend vector_iterator operator+(difference_type lhs,
            const vector_iterator& rhs) noexcept;
        constexpr vector_iterator& operator-=(difference_type value) noexcept;
        constexpr friend vector_iterator operator-(const vector_iterator& lhs,
            difference_type rhs) noexcept;

        constexpr vector_iterator operator++(int) noexcept;
        constexpr vector_iterator& operator++() noexcept;
        constexpr vector_iterator operator--(int) noexcept;
        constexpr vector_iterator& operator--() noexcept;

        friend constexpr bool operator==(const vector_iterator& lhs,
            const vector_iterator& rhs) noexcept;
        friend constexpr bool operator!=(const vector_iterator& lhs,
            const vector_iterator& rhs) noexcept;
        friend constexpr bool operator<(const vector_iterator& lhs,
            const vector_iterator& rhs) noexcept;
        friend constexpr bool operator<=(const vector_iterator& lhs,
            const vector_iterator& rhs) noexcept;
        friend constexpr bool operator>(const vector_iterator& lhs,
            const vector_iterator& rhs) noexcept;
        friend constexpr bool operator>=(const vector_iterator& lhs,
            const vector_iterator& rhs) noexcept;

        constexpr reference operator[](difference_type value) noexcept;
        constexpr reference operator*() noexcept;

        constexpr pointer operator->() noexcept;
    };

    template <class Vec, class = enable_if_t<is_vector_type<Vec>::value, void>>
    constexpr channel_ref<Vec> index(Vec& vector, size_t channel) noexcept;

    template <class Vec, class = enable_if_t<is_vector_type<Vec>::value, void>>
    constexpr vector_iterator<Vec> begin(Vec& vector) noexcept;

    template <class Vec, class = enable_if_t<is_vector_type<Vec>::value, void>>
    constexpr vector_iterator<Vec> end(Vec& vector) noexcept;
}
```

### 3.9.2. 向量迭代器

向量迭代器是一种随机访问迭代器，允许在运行时遍历向量的各个通道。它满足随机访问迭代器的所有要求。在向量边界之外进行迭代属于未定义行为。

该库还为向量提供了非成员的 begin 和 end 函数。

> 由于在基于范围的 for 循环中使用了依赖参数的查找（ADL），这些函数不可用，必须改用新的范围适配器。

库中还存在一个 `index` 函数，它允许在运行时按数值对通道进行索引。该函数返回指向给定通道号的通道引用。索引超出向量边界会导致未定义行为。

下面的示例将给出一个简单的模板函数，用于计算给定向量各通道之和：


```cpp
template<class V>
auto sum(const V& v) {
    vector_element_t<V> temp = 0;
    for(auto e : range(v)) {
        temp += e;
    }
    return temp;
}
```

### 3.9.3. 通道引用和通道指针

channel_ref 和 channel_ptr 类为向量通道提供轻量级引用和指针包装器。这是必要的，因为向量通道在执行期间可能跨内存移动，因此无法进行直接物理寻址。引用包装器提供一组二元运算符（取决于向量通道类型）。

下面的示例将展示通道引用的简单用法，即将给定向量的第一个通道设置为 0：

```cpp
template <class V>
void fun(V& v) {
    channel_ref<V> r = *begin(v);
    r = 0;
}
```

### 3.9.4. Get 和 set 函数

Get 和 set 函数允许在编译时对通道进行数值索引，以替代正常的 swizzling。索引超出向量范围会产生编译错误。Get 函数返回通道值的副本。

下面的示例将展示如何使用 get 和 set 函数复制给定向量第一个通道的值：

```cpp
template <class V>
void fun(V& v) {
    auto c = get< 0 >(v);
    set< 0 >(v, 2*c);
}
```

### 3.9.5. 示例

### 示例 1

使用内置向量迭代器的示例。

```cpp
#include <opencl_vector_utility>
#include <opencl_range>
using namespace cl;

kernel void foo() {
    int8 v_i8;
    auto iter_begin = begin(v_i8);
    auto iter_end = end(v_i8);

    iter_begin = iter_end;

    int a = 0;
    a = *iter_begin;
    a = iter_begin[0];

    iter_begin++;
    iter_begin += 1;
    iter_begin = iter_begin + 1;

    iter_begin--;
    iter_begin -= 1;
    iter_begin = iter_begin - 1;
}
```

### 示例 2

遍历内置向量通道并使用 range 库的示例。

```cpp
#include <opencl_vector_utility>
#include <opencl_range>

kernel void foo() {
    int16 a;

    for (auto it = cl::begin(a); it != cl::end(a); it++) {
        int b = *it;
        *it = 2;
    }

    for (auto c : cl::range(a, 3, 6)) {
        int b = c;
        c = 2;
    }
}
```

## 3.10. 标记类型

OpenCL C++ 中的某些类型被视为标记类型。这些类型的特殊之处在于，编译器需要跟踪它们的使用情况。这导致标记类型必须遵循以下限制：

- 标记类型删除了默认构造函数。
- 标记类型删除了所有默认的复制和移动赋值运算符。
- 标记类型删除了取地址运算符。
- 标记类型不能用于发散控制流。这可能导致未定义行为。
- 标记类型的大小未定义。

### 3.10.1. 头文件 `<opencl_marker>` 概要

```cpp
namespace cl
{
struct marker_type;

template<class T>
struct is_marker_type;

}
```

### 3.10.2. `marker_type` 类

所有特殊的 OpenCL C++ 类型都必须使用 `marker_type` 类作为基类。

### 3.10.3. `is_marker_type` 类型特征

`is_marker_type` 类型特征提供编译时检查，判断某个类的基类是否为 `marker_type`。

```cpp
namespace cl
{
template<class T>
struct is_marker_type : integral_constant<bool, is_base_of<marker_type, T>::value> {
};

}
```

### 3.10.4. 示例

### 示例 1

无效使用 `marker types` 的示例。

```cpp
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

float4 bar(image1d<float4> img) {
    return img.read({get_global_id(0), get_global_id(1)});
}

kernel void foo(image1d<float4> img1, image1d<float4> img2) {
    image1d<float4> img3;  //error: marker type cannot be declared in the kernel

    img1 = img2;  //error: marker type cannot be assigned

    image1d<float4> *imgPtr = &img1;  //error: taking address of marker type

    size_t s = sizeof(img1);  //undefined behavior: size of marker type is not defined

    float4 val = bar(get_global_id(0) ? img1 : img2);
                  //undefined behavior: divergent control flow
}
```

### 示例 2

如何使用 `is_marker_type` 特征的示例。

```cpp
#include <opencl_image>
using namespace cl;

kernel void foo(image1d<float4> img) {
    static_assert(is_marker_type<decltype(img)>{}, "");
}
```

## 3.11. 图像与采样器库

本节描述可用于从图像读取和/或写入图像的图像和采样器类型及函数。`image1d`、`image1d_buffer`、`image1d_array`、`image2d`、`image2d_array`、`image3d`、`image2d_depth`、`image2d_array_depth`、`image2d_ms`、`image2d_array_ms`、`image2d_depth_ms`、`image2d_array_depth_ms` [13] 和 sampler 遵循标记类型的规则（参见*标记类型*一节）。仅当设备支持图像时，即 OpenCL 2.2 规范表 4.3 中所述的 `CL_DEVICE_IMAGE_SUPPORT` 为 `CL_TRUE` 时，才能使用图像和采样器类型。

### 3.11.1. 图像与采样器主机类型

下表描述了 OpenCL 图像和采样器数据类型以及应用程序可用的相应数据类型：

表 10. 主机图像和采样器类型

| OpenCL C++ 中的类型 | 应用程序的 API 类型 |
|---|---|
| cl::image1d,<br>cl::image1d_buffer,<br>cl::image1d_array,<br>cl::image2d,<br>cl::image2d_array,<br>cl::image3d,<br>cl::image2d_depth,<br>cl::image2d_array_depth,<br>cl::image2d_ms,<br>cl::image2d_array_ms,<br>cl::image2d_depth_ms,<br>cl::image2d_array_depth_ms | cl_image |
| cl::sampler | cl_sampler |

### 3.11.2. 头文件 `<opencl_image>` 概要

```cpp
namespace cl
{
enum class image_access;
enum class image_channel_type;
enum class image_channel_order;
enum class addressing_mode;
enum class normalized_coordinates;
enum class filtering_mode;

struct sampler;

template <addressing_mode A, normalized_coordinates C, filtering_mode F>
constexpr sampler make_sampler();

template <class T, image_access A, image_dim Dim, bool Depth, bool Array,
          bool MS>
struct image;

template <class T, image_access A = image_access::read>
using image1d = image<T, A, image_dim::image1d, false, false, false>;

template <class T, image_access A = image_access::read>
using image1d_buffer = image<T, A, image_dim::image_buffer, false, false,
                              false>;

template <class T, image_access A = image_access::read>
using image1d_array = image<T, A, image_dim::image1d, false, true, false>;

template <class T, image_access A = image_access::read>
using image2d = image<T, A, image_dim::image2d, false, false, false>;

template <class T, image_access A = image_access::read>
using image2d_depth = image<T, A, image_dim::image_2d, true, false, false>;

template <class T, image_access A = image_access::read>
using image2d_array = image<T, A, image_dim::image_2d, false, true, false>;

template <class T, image_access A = image_access::read>
using image3d = image<T, A, image_dim::image_3d, false, false, false>;

template <class T, image_access A = image_access::read>
using image2d_array_depth = image<T, A, image_dim::image_2d, true, true,
                                  false>;

#if defined(cl_khr_gl_msaa_sharing) && defined(cl_khr_gl_depth_images)
template <class T, image_access A = image_access::read>
using image2d_ms = image<T, A, image_dim::image_2d, false, false, true>;

template <class T, image_access A = image_access::read>
using image2d_array_ms = image<T, A, image_dim::image_2d, false, true, true>;

template <class T, image_access A = image_access::read>
using image2d_depth_ms = image<T, A, image_dim::image_2d, true, false, true>;

template <class T, image_access A = image_access::read>
using image2d_array_depth_ms = image<T, A, image_dim::image_2d, true, true,
                                     true>;
#endif
}
```

其中 `T` 是从给定图像读取或采样时返回值类型，或用于写入图像的颜色类型。

### 3.11.3. image 类

每种图像类型都具有以下一组公开可用的成员和 typedef：

```cpp
template <class T, image_access A, image_dim Dim, bool Depth, bool Array,
    bool MS>
struct image : marker_type
{
    static constexpr image_dim dimension = Dim;
    static constexpr size_t dimension_num = image_dim_num<Dim>::value;
    static constexpr size_t image_size = dimension_num + (Array ? 1 : 0);
    static constexpr image_access access = A;
    static constexpr bool is_array = Array;
    static constexpr bool is_depth = Depth;
    #if defined(cl_khr_gl_msaa_sharing) && defined(cl_khr_gl_depth_images)
    static constexpr bool is_ms = MS;
    #else
    static constexpr bool is_ms = false;
    #endif
    typedef element_type T;
    typedef integer_coord make_vector_t<int, image_size>;
    typedef float_coord make_vector_t<float, image_size>;
    #ifdef cl_khr_mipmap_image
    typedef gradient_coord make_vector_t<float, dimension_num>;
    #endif
    struct pixel;
    image() = delete;
    image(const image&) = default;
    image(image&&) = default;
    image& operator=(const image&) = delete;
    image& operator=(image&&) = delete;
    image* operator&() = delete;
};
```

### 3.11.4. 图像元素类型

我们可以将图像分为四类：Depth 模板参数设置为 true 的深度图像，Depth 和 MS 模板参数均设置为 true 的多重采样深度图像，MS 模板参数设置为 true 的多重采样图像，以及 Depth 和 MS 模板参数均设置为 false 的普通图像。

- 对于非多重采样深度图像，唯一有效的元素类型是：float 和 half [4]
- 对于普通图像，唯一有效的元素类型是：float4、half4 [4]、int4 和 uint4
- 对于多重采样 2D 和多重采样 2D 数组图像，唯一有效的元素类型是：float4、int4 和 uint4
- 对于多重采样 2D 深度和多重采样 2D 数组深度图像，唯一有效的元素类型是：float





### 3.11.5. 图像维度

图像类型根据其维度和是否为数组形式，提供不同的方法集合。

- 一维图像（`image_dim::image_1d` 和 `image_dim::image_buffer`）具有方法：
  ```cpp
  int width() const noexcept;
  ```

- 二维图像（`image_dim::image_2d`）具有一维图像的所有方法，以及
  ```cpp
  int height() const noexcept;
  ```

- 三维图像（`image_dim::image_3d`）具有二维图像的所有方法，以及
  ```cpp
  int depth() const noexcept;
  ```

- 数组图像具有额外的方法
  ```cpp
  int array_size() const noexcept;
  ```

如果启用了 `cl_khr_mipmap_image` 或 `cl_khr_mipmap_image_writes` 扩展，则还存在以下方法：

- 一维图像（`image_dim::image_1d` 和 `image_dim::image_buffer`）具有方法：
  ```cpp
  int width(int lod) const noexcept;
  ```

- 二维图像（`image_dim::image_2d`）具有一维图像的所有方法，以及
  ```cpp
  int height(int lod) const noexcept;
  ```

- 三维图像（`image_dim::image_3d`）具有二维图像的所有方法，以及
  ```cpp
  int depth(int lod) const noexcept;
  ```

- 数组图像具有额外的方法
  ```cpp
  int array_size(int lod) const noexcept;
  ```

如果启用了 `cl_khr_gl_msaa_sharing` 和 `cl_khr_gl_depth_images` 扩展，则还存在以下方法：

- 二维图像（`image_dim::image_2d`）具有方法：
  ```cpp
  int num_samples() const noexcept;
  ```

下表描述了 `image_dim_num` trait，它根据 `image_dim` 参数返回维度数。

*表 11. image_dim_num trait*

| 模板 | 值 |
|---|---|
| `template <image_dim Dim> struct image_dim_num;` | 如果 Dim 为 `image_dim::image_1d` 或 `image_dim::image_buffer`，则图像维度为 1。<br>如果 Dim 为 `image_dim::image_2d`，则图像维度为 2。<br>如果 Dim 为 `image_dim::image_3d`，则图像维度为 3。 |

### 3.11.6. 图像访问

非多重采样图像模板类的特化根据各自的访问参数提供不同的方法集合。

- 以 `image_access::read` 指定的图像提供额外的方法：
  ```cpp
  element_type image::read(integer_coord coord) const noexcept;

  pixel image::operator[](integer_coord coord) const noexcept;

  element_type image::pixel::operator element_type() const noexcept;
  ```

- 以 `image_access::write` 指定的图像提供额外的方法：
  ```cpp
  void image::write(integer_coord coord, element_type color) noexcept;

  image::pixel image::operator[](integer_coord coord) noexcept;

  image::pixel & image::pixel::operator=(element_type color) noexcept;
  ```

- 以 `image_access::read_write` 指定的图像提供额外的方法：
  ```cpp
  element_type image::read(integer_coord coord) const noexcept;

  void image::write(integer_coord coord, element_type color) noexcept;

  image::pixel image::operator[](integer_coord coord) noexcept;

  element_type image::pixel::operator element_type() const noexcept;

  image::pixel & image::pixel::operator=(element_type color) noexcept;
  ```

- 以 `image_access::sample` 指定的图像提供额外的方法：
  ```cpp
  element_type image::read(integer_coord coord) const noexcept;

  element_type image::sample(const sampler &s,
                             integer_coord coord) const noexcept;

  element_type image::sample(const sampler &s, float_coord coord) const noexcept;

  image::pixel image::operator[](integer_coord coord) const noexcept;

  element_type image::pixel::operator element_type() const noexcept;
  ```

如果启用了 `cl_khr_mipmap_image` 扩展，则非多重采样图像类型会添加以下方法：

- 以 `image_access::sample` 指定的图像提供额外的方法：
  ```cpp
  element_type image::sample(const sampler &s, float_coord coord,
                             float lod) const noexcept;

  element_type image::sample(const sampler &s, float_coord coord,
                             gradient_coord gradient_x,
                             gradient_coord gradient_y) const noexcept;
  ```

如果启用了 `cl_khr_mipmap_image_writes` 扩展，则非多重采样图像类型会添加以下方法：

- 以 `image_access::write` 指定的图像提供额外的方法：
  ```cpp
  void image::write(integer_coord coord, element_type color, int lod) noexcept;
  ```

如果启用了 `cl_khr_gl_msaa_sharing` 和 `cl_khr_gl_depth_images` 扩展并且使用了多重采样图像类型，则可以使用以下方法：

- 以 `image_access::read` 指定的多重采样图像提供方法：
  ```cpp
  element_type image::read(integer_coord coord, int sample) noexcept;
  ```

### 3.11.7. 通用图像方法

每种图像类型都实现了一组通用方法：

```cpp
image_channel_type image::data_type() const noexcept;
image_channel_order image::order() const noexcept;
```

如果启用了 `cl_khr_mipmap_image` 或 `cl_khr_mipmap_image_writes` 扩展，则非多重采样图像类型中还存在以下方法：

```cpp
int image::miplevels() const noexcept;
```

其中 `image_channel_type` 和 `image_channel_order` 定义如下：

### 3.11.8. 其他图像方法

`image::sample`

```cpp
element_type image::sample(const sampler &s, float_coord coord) const noexcept;
```

使用采样器和浮点坐标从非多重采样图像中读取颜色值。

```cpp
element_type image::sample(const sampler &s, integer_coord coord) const noexcept;
```

使用采样器和整数坐标从非多重采样图像中读取颜色值。采样器必须使用设置为 `filtering_mode::nearest` 的过滤模式、归一化坐标，以及设置为 `addressing_mode::clamp_to_edge`、`addressing_mode::clamp`、`addressing_mode::none` 的寻址模式，否则返回的值是未定义的。

```cpp
element_type image::sample(const sampler &s, float_coord coord, float lod) const noexcept;
```

使用采样器和 `lod` 所指定的 mip 级别中的浮点坐标，从非多重采样图像中读取颜色值。如果启用了 `cl_khr_mipmap_image` 扩展，则非多重采样图像中存在该方法。

```cpp
element_type image::sample(const sampler &s, float_coord coord,
                           gradient_coord gradient_x,
                           gradient_coord gradient_y) const noexcept;
```

使用梯度来计算 lod，并使用坐标 `coord` 在计算出的 lod 所指定的 mip 级别中查找元素。如果启用了 `cl_khr_mipmap_image` 扩展，则存在该方法。

根据在主机端创建图像时所使用的参数，该函数将返回不同范围的值：

- 对于使用预定义打包格式之一或 `image_channel_type::unorm_int8` 或 `image_channel_type::unorm_int16` 作为 `image_channel_type` 创建的图像对象，返回 [0.0, 1.0] 范围内的浮点值。
- 对于使用 `image_channel_type::snorm_int8` 或 `image_channel_type::snorm_int16` 创建的图像对象，返回 [-1.0, 1.0] 范围内的浮点值。
- 对于使用 `image_channel_type::float16` 或 `image_channel_type::float32` 创建的图像对象，返回浮点值。

当 T 为浮点类型时，`image::sample` 返回的值，对于具有



上述描述中未指定的 `image_channel_type` 值的行为是未定义的。

接受 `T` 为有符号整数类型的图像对象的 `image::sample` 函数只能用于使用以下 `image_channel_type` 创建的图像对象：

-   `image_channel_type::sint8`，
-   `image_channel_type::sint16` 和
-   `image_channel_type::sint32`。

如果 `image_channel_type` 不是上述值之一，`image::sample` 返回的值是未定义的。

接受 `T` 为无符号整数类型的图像对象的 `image::sample` 函数只能用于使用以下 `image_channel_type` 创建的图像对象：

-   `image_channel_type::uint8`，
-   `image_channel_type::uint16` 和
-   `image_channel_type::uint32`。

如果 `image_channel_type` 不是上述值之一，`image::sample` 返回的值是未定义的。

#### image::read

```cpp
element_type image::read(integer_coord coord) const noexcept;
```

从没有采样器的非多重采样图像中读取颜色值，使用整数坐标。如果存在 `cl_khr_mipmap_image` 扩展，也可以从 mipmap 层 0 执行读取操作。

图像读取函数的行为与使用特定采样器的对应图像采样函数完全相同，该采样器的过滤模式设置为 `filtering_mode::nearest`，归一化坐标设置为 `normalized_coordinates::unnormalized`，寻址模式设置为 `addressing_mode::none`。对于图像采样类型为 `image_channel_type::fp32` 的情况有一个例外。在这种例外情况下，当通道数据值被非归一化时，图像读取函数可能返回非归一化的数据，而采样函数可能将非归一化的通道数据值刷新为零。坐标必须在 0 到该维度图像尺寸之间（不包括边界）。

根据在主机端创建图像时使用的参数，函数将返回不同范围的值

-   对于使用预定义打包格式或 `image_channel_type::unorm_int8` 或 `image_channel_type::unorm_int16` 设置的 `image_channel_type` 创建的图像对象，返回范围在 [0.0, 1.0] 内的浮点值。
-   对于使用 `image_channel_type::snorm_int8` 或 `image_channel_type::snorm_int16` 创建的图像对象，返回范围在 [-1.0, 1.0] 内的浮点值。
-   对于使用 `image_channel_type::float16` 或 `image_channel_type::float32` 创建的图像对象，返回浮点值。

对于 `image_channel_type` 未在上述描述中指定的图像对象，`image::read` 中 `T` 为浮点类型时返回的值是未定义的。

接受 `T` 为有符号整数类型的图像对象的 `image::read` 函数只能用于使用以下 `image_channel_type` 创建的图像对象：

-   `image_channel_type::sint8`，
-   `image_channel_type::sint16` 和
-   `image_channel_type::sint32`。

如果 `image_channel_type` 不是上述值之一，`image::read` 返回的值是未定义的。

接受 `T` 为无符号整数类型的图像对象的 `image::read` 函数只能用于使用以下 `image_channel_type` 值创建的图像对象：

-   `image_channel_type::uint8`，
-   `image_channel_type::uint16` 和
-   `image_channel_type::uint32`。

如果 `image_channel_type` 不是上述值之一，`image::read` 返回的值是未定义的。

```
element_type image::read(integer_coord coord, int sample) noexcept;
```

使用坐标和采样在图像对象中进行元素查找。该方法仅在 MSAA 图像类型中可用，并且需要启用 `cl_khr_gl_msaa_sharing` 和 `cl_khr_gl_depth_images` 扩展。

在内核中访问多重采样图像时，访问需要一个描述要获取哪个像素的整数向量，以及一个对应于描述在像素内获取哪个采样的采样编号的整数。`sample` 识别多重采样图像中的采样位置。

为了获得最佳性能，我们建议 `sample` 是字面量值，以便在编译时已知，OpenCL 编译器可以对设备上的多重采样读取执行适当的优化。

不允许在多重采样图像上使用标准采样指令。访问图像外部的坐标和/或图像中每个像素关联的采样数之外的采样是未定义的。

#### image::write

```
void image::write(integer_coord coord, element_type color) noexcept;
```
从非多重采样图像中将颜色值写入坐标指定的位置。如果存在 `cl_khr_mipmap_image_writes` 扩展，也可以向 mipmap 层 0 执行写入操作。坐标必须在 0 到该维度图像尺寸之间（不包括边界）。

根据在主机端创建图像时使用的参数，函数将在写入颜色值之前执行适当的数据格式转换。

```cpp
void image::write(integer_coord coord, element_type color, int lod) noexcept;
```

从 mipmap 图像中将颜色值写入坐标和 lod 指定的位置。坐标必须在 0 到该维度图像尺寸之间（不包括边界）。

如果启用了 `cl_khr_mipmap_image` 扩展，则存在该方法。

根据在主机端创建图像时使用的参数，函数将在写入颜色值之前执行适当的数据格式转换。

接受 `T` 为浮点类型的图像对象的 `image::write` 函数只能用于使用以下预定义打包格式之一设置的 `image_channel_type`，或设置为以下值的图像对象：

-   `image_channel_type::snorm_int8`
-   `image_channel_type::unorm_int8`
-   `image_channel_type::snorm_int16`
-   `image_channel_type::unorm_int16`
-   `image_channel_type::float16`
-   `image_channel_type::float32`

接受 `T` 为有符号整数类型的图像对象的 `image::write` 函数只能用于使用以下 `image_channel_type` 创建的图像对象：

-   `image_channel_type::sint8`
-   `image_channel_type::sint16`
-   `image_channel_type::sint32`

接受 `T` 为无符号整数类型的图像对象的 `image::write` 函数只能用于使用以下 `image_channel_type` 创建的图像对象：

-   `image_channel_type::uint8`
-   `image_channel_type::uint16`
-   `image_channel_type::uint32`

对于使用上述描述中未指定的 `image_channel_type` 值创建的图像对象，`image::write` 的行为是未定义的。

#### image::operator[]

```cpp
pixel operator[](integer_coord coord) noexcept;

pixel operator[](integer_coord coord) const noexcept;
```
创建一个像素，可用于执行读取和/或写操作。这取决于图像中指定的 `image_access`。

像素存储对图像和坐标的引用。此操作可能比 `image::read` 和 `image::write` 方法消耗更多的私有内存。它也可能对性能产生负面影响。

### image::pixel::operator element_type

```cpp
element_type pixel::operator element_type() const noexcept;
```

从非多重采样图像中读取颜色值，没有采样器，使用像素中指定的整数坐标。如果存在 `cl_khr_mipmap_image` 扩展，也可以从 mipmap 层 0 执行读取操作。

此函数类似于 `image::read` 方法。有关更多详细信息，请参阅该方法的描述。

### image::pixel::operator=

```cpp
pixel & pixel::operator=(element_type color) noexcept;
```
从非多重采样图像中将颜色值写入像素中坐标指定的位置。如果存在 `cl_khr_mipmap_image_writes` 扩展，也可以向 mipmap 层 0 执行写入操作。像素中指定的坐标必须在 0 到该维度图像尺寸之间（不包括边界）。

根据在主机端创建图像时使用的参数，函数将在写入颜色值之前执行适当的数据格式转换。

此函数类似于 `image::write` 方法。有关更多详细信息，请参阅该方法的描述。

### image::width

```cpp
int width() const noexcept;
```

返回图像的宽度。

```cpp
int width(int lod) const noexcept;
```





返回由 lod 指定的 mip 级别的宽度。

如果启用了 **cl_khr_mipmap_image** 扩展，该方法在非多重采样图像类型中可用。

#### image::height

```cpp
int height() const noexcept;
```

返回图像的高度。

```cpp
int height(int lod) const noexcept;
```

返回由 lod 指定的 mip 级别的高度。

如果启用了 **cl_khr_mipmap_image** 扩展，该方法在非多重采样图像类型中可用。

#### image::depth

```cpp
int depth() const noexcept;
```

返回图像的深度。

```cpp
int depth(int lod) const noexcept;
```

返回由 lod 指定的 mip 级别的深度。

如果启用了 **cl_khr_mipmap_image** 扩展，该方法在非多重采样图像类型中可用。

#### image::array_size

```cpp
int array_size() const noexcept;
```

返回图像数组的大小。

```cpp
int array_size(int lod) const noexcept;
```

返回由 lod 指定的图像数组的大小。

如果启用了 **cl_khr_mipmap_image** 扩展，该方法在非多重采样图像类型中可用。

#### image::size

```cpp
integer_coord size() const noexcept;
```

返回一个大小适当的向量（对于一维图像则为标量），其中依次包含所有图像维度以及数组大小。

#### image::data_type

```cpp
image_channel_type image::data_type() const noexcept;
```

返回图像在主机端创建时所指定的格式。

#### image::order

```cpp
image_channel_order image::order() const noexcept;
```

返回图像在主机端创建时所指定的通道顺序。

#### image::miplevels

```cpp
int miplevels() const noexcept;
```

返回图像的 mipmap 数量。如果启用了 `cl_khr_mipmap_image` 或 `cl_khr_mipmap_image_writes` 扩展，则该方法可用。

#### image::num_samples

```cpp
int num_samples() const noexcept;
```

### 3.11.9. 采样器

```cpp
namespace cl
{
struct sampler: marker_type
{
    sampler() = delete;
    sampler(const sampler&) = default;
    sampler(sampler&&) = default;

    sampler& operator=(const sampler&) = delete;
    sampler& operator=(sampler&&) = delete;
    sampler* operator&() = delete;

};

template <addressing_mode A, normalized_coordinates C, filtering_mode F>
constexpr sampler make_sampler();

}
```

在内核中获取采样器只有两种方式。一种是通过 `clSetKernelArg` 从主机端将其作为内核参数传入，另一种是在内核代码中使用 `make_sampler` 函数创建一个。`make_sampler` 函数有三个模板参数，用于指定采样器的行为。采样器一旦获取，就只能以引用的方式传递，与其他所有标记类型一样。非程序作用域的采样器对象必须使用 static 说明符声明。

内核中可声明的采样器最大数量可以通过 `clGetDeviceInfo` 中的 `CL_DEVICE_MAX_SAMPLERS` 令牌查询。

### 3.11.10. 采样器模式

```cpp
namespace cl
{
enum class addressing_mode
{
    mirrored_repeat,
    repeat,
    clamp_to_edge,
    clamp,
    none
};

enum class normalized_coordinates
{
    normalized,
    unnormalized
};

enum class filtering_mode
{
    nearest,
    linear
};

}
```

以下表格描述了内联采样器参数及其行为。

*表 12. 寻址模式*

| 寻址模式 | 描述 |
| --- | --- |
| mirrored_repeat | 超出范围的坐标将在每个整数交界处翻转。此寻址模式只能与归一化坐标一起使用。如果不使用归一化坐标，此寻址模式可能会生成未定义的图像坐标。 |
| repeat | 超出范围的图像坐标会被回绕到有效范围内。此寻址模式只能与归一化坐标一起使用。如果不使用归一化坐标，此寻址模式可能会生成未定义的图像坐标。 |
| clamp_to_edge | 超出范围的图像坐标会被钳制到边界范围。 |
| clamp | 超出范围的图像坐标将返回边框颜色。 |
| `none` | 对于此寻址模式，程序员需保证用于对图像元素进行采样的图像坐标引用的是图像内部的位置；否则结果未定义。 |

对于一维和二维图像数组，寻址模式仅适用于 x 和 (x, y) 坐标。用于指定数组索引的坐标，其寻址模式始终为 `clamp_to_edge`。

*表 13. 归一化坐标*

| 归一化坐标值 | 描述 |
|---|---|
| `normalized` | 指定 x、y 和 z 坐标是否以归一化值传入。 |
| `unnormalized` | 指定 x、y 和 z 坐标是否以非归一化值传入。 |

使用在坐标归一化规范上不同的采样器对图像进行采样，会导致未定义行为。

*表 14. 坐标过滤模式*

| 过滤模式 | 描述 |
|---|---|
| `nearest` | 选择最近像素的颜色。 |
| `linear` | 对相邻像素执行线性采样。 |

关于这些过滤模式的说明，请参阅 OpenCL API 规范中的*第 4.2 节*。

### 3.11.11. 确定边框颜色或值

如果采样器中的 `<addressing mode>` 为 `clamp`，则超出范围的图像坐标返回边框颜色。所选的边框颜色取决于图像通道顺序，可以是以下值之一：

- 如果图像通道顺序为 `image_channel_order::a`、`image_channel_order::intensity`、`image_channel_order::rx`、`image_channel_order::ra`、`image_channel_order::rgx`、`image_channel_order::rgbx`、`image_channel_order::srgbx`、`image_channel_order::argb`、`image_channel_order::bgra`、`image_channel_order::abgr`、`image_channel_order::rgba`、`image_channel_order::srgba` 或 `image_channel_order::sbgra`，则边框颜色为 (0.0f, 0.0f, 0.0f, 0.0f)。
- 如果图像通道顺序为 `image_channel_order::r`、`image_channel_order::rg`、`image_channel_order::rgb` 或 `image_channel_order::luminance`，则边框颜色为 (0.0f, 0.0f, 0.0f, 1.0f)。
- 如果图像通道顺序为 `image_channel_order::depth`，则边框值为 0.0f。

### 3.11.12. sRGB 图像

如果图像是 sRGB 图像，则内建图像读取函数会执行从 sRGB 到线性 RGB 的转换。从内核向 sRGB 图像写入是一个可选扩展。如果设备支持使用 `image::write` 向 sRGB 图像写入，则 `cl_khr_srgb_image_writes` 扩展会出现在 `CL_DEVICE_EXTENSIONS` 字符串中。如果在 `flags` 参数中指定了 `CL_MEM_READ_WRITE` 或 `CL_MEM_WRITE_ONLY`，并且设备支持向 sRGB 图像写入，则 `clGetSupportedImageFormats` 将返回受支持的 sRGB 图像。如果支持并已启用 `cl_khr_srgb_image_writes` 扩展，则内建图像写入函数会执行从线性到 sRGB 的转换。

只有 R、G 和 B 分量会在线性与 sRGB 之间转换，反之亦然。Alpha 分量按原样返回。

### 3.11.13. 在内核中读取和写入同一图像

要在内核中读取和写入同一图像，该图像必须使用 `image_access::read_write` 声明。对于使用 `image_access::read_write` 访问限定符声明的图像，只能调用无采样器的读取和写入函数。对使用 `image_access::read_write` 声明的图像调用 `image::sample` 函数将导致编译错误。

*原子栅栏* 一节中的 `atomic_fence` 函数可用于确保写入对后续同一工作项的读取可见。如果不使用 `atomic_fence` 函数，则图像对象上的写读一致性无法保证；如果某个工作项在读取它先前写入过的图像时中间没有插入 atomic_fence，则无法保证那些先前的写入对该工作项可见。当向 `atomic_fence` 传入 `mem_fence::image` 标志时，只有 `memory_order_acq_rel` 作用域是有效的。如果有多个工作项正在写入和读取图像中的多个位置，则应使用 *同步函数* 一节中的 `work_group_barrier`。

考虑以下示例：


### 3.11.14. 将图像通道映射到 image::sample、image::read 返回的颜色值，以及将传递给 image::write 的颜色值映射到图像通道

下表描述了图像元素的通道数到 float4、int4 或 uint4 向量数据类型中相应分量的映射，这些颜色值由 image::sample、image::read 返回或提供给 image::write。未映射的分量在红色、绿色和蓝色通道中将设置为 0.0，在 alpha 通道中将设置为 1.0。

表 15. 图像通道映射

| 图像通道顺序 | 通道数据的 float4、int4 或 uint4 分量 |
|---|---|
| r, rx | (r, 0.0, 0.0, 1.0) |
| a | (0.0, 0.0, 0.0, a) |
| rg, rgx | (r, g, 0.0, 1.0) |
| ra | (r, 0.0, 0.0, a) |
| rgb, rgbx, srgb, srgbx | (r, g, b, 1.0) |
| rgba, bgra, argb, abgr, srgb, sbgra | (r, g, b, a) |
| intensity | (I, I, I, I) |
| luminance | (L, L, L, 1.0) |

对于 image_channel_order::depth 图像，image::sample、image::read 返回一个标量值，或者向 `image::write` 提供一个标量值。

![](img/58e15be74d9c174808180b4b3ad6637d_129_0.png)

使用带有 clamp 寻址模式采样器且涉及多个图像的内核，可能导致实现内部使用额外的采样器。如果在通过 `image::sample` 调用的多个图像上使用同一个采样器，则实现可能需要分配一个额外的采样器，以处理根据所用图像格式可能需要的不同边框颜色值。实现分配的采样器将计入设备所支持并由 `CL_DEVICE_MAX_SAMPLERS` 给出的最大采样器值。提交一个需要比实现所能支持的更多采样器的内核，将导致返回 `CL_OUT_OF_RESOURCES` 错误。

### 3.11.15. 限制

-   - 图像和采样器类型不能用于类或联合体字段内声明的变量、指针类型、数组、程序作用域声明的全局变量或函数的返回类型。
-   - 图像和采样器类型不能与 `global`、`local`、`priv` 和 `constant` 地址空间存储类一起使用（参见 *显式地址空间存储类* 一节）。
-   - 对图像和采样器类型应用 `sizeof` 运算符返回的值是实现定义的。

### 3.11.16. 示例

#### 示例 1

如何使用图像对象进行无采样器读取的示例。

```cpp
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

kernel void foo(image2d<float4, image_access::read> img) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    float4 val = img.read(coord);
}
```

#### 示例 2

如何使用具有 `image_access::read_write` 访问权限的图像对象和 `atomic_fence` 函数的示例。

```c
#include <opencl_image>
#include <opencl_atomic>
#include <opencl_work_item>
using namespace cl;

kernel void foo(image2d<float4, image_access::read_write> img) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    float4 val1{0.5f};
    img[coord] = val1;

    atomic_fence(mem_fence::image, memory_order_acq_rel,
                 memory_scope_work_item);

    float4 val2 = img[coord];
}
```

**示例 3**

如何通过内核参数传递采样器来使用图像对象的示例。

```c
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

kernel void foo(image2d<float4, image_access::sample> img, sampler s) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    float4 val = img.sample(s, coord);
}
```

**示例 4**

如何在程序作用域声明采样器来使用图像对象的示例。

```cpp
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

sampler s = make_sampler<addressing_mode::clamp,
                        normalized_coordinates::unnormalized,
                        filtering_mode::nearest>();

kernel void foo(image2d<float4, image_access::sample> img) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    float4 val = img.sample(s, coord);
}
```

**示例 5**

如何在非程序作用域声明采样器来使用图像对象的示例。

```cpp
#include <opencl_image>
#include <opencl_work_item>
using namespace cl;

kernel void foo(image2d<float4, image_access::sample> img) {
    int2 coord;
    coord.x = get_global_id(0);
    coord.y = get_global_id(1);

    static sampler s = make_sampler<addressing_mode::clamp,
                                    normalized_coordinates::unnormalized,
                                    filtering_mode::nearest>();

    float4 val = img.sample(s, coord);
}
```

## 3.12. 管道库

头文件 `<opencl_pipe>` 定义了 `pipe` 和 `pipe_storage` 模板类。`pipe` 和 `pipe_storage` 可用作内核之间的通信通道。`pipe`、`reservation` 和 `pipe_storage` 模板类遵循 *标记类型* 一节中规定的所有标记类型规则。

### 3.12.1. 管道主机类型

下面描述了 OpenCL 管道数据类型以及应用程序可用的相应数据类型：

表 16. 主机管道类型

| OpenCL C++ 中的类型 | 应用程序的 API 类型 |
| --- | --- |
| cl::pipe | cl_pipe |

### 3.12.2. 头文件 `<opencl_pipe>` 概要

```cpp
namespace cl
{
enum class pipe_access { read, write };

template <class T, pipe_access Access = pipe_access::read>
struct pipe;

template <class T, size_t N>
struct pipe_storage;

template<pipe_access Access = pipe_access::read, class T, size_t N>
pipe<T, Access> make_pipe(const pipe_storage<T, N>& ps);

}
```

### 3.12.3. pipe 类特化

pipe 类根据 pipe_access 参数有两个不同的特化，定义如下：

```cpp
namespace cl
{
template <class T, pipe_access Access = pipe_access::read>
struct pipe: marker_type
{
    typedef T element_type;
    static constexpr pipe_access access = Access;

    template<memory_scope S>
    struct reservation: marker_type
    {
        reservation() = delete;
        reservation(const reservation&) = default;
        reservation(reservation&&) = default;

        reservation& operator=(const reservation&) = delete;
        reservation& operator=(reservation&&) = delete;
        reservation* operator&() = delete;

        bool is_valid() const noexcept;
        bool read(uint index, T& ref) const noexcept;
        void commit() noexcept;

        explicit operator bool() const noexcept;
    };

    pipe() = delete;
    pipe(const pipe&) = default;
    pipe(pipe&&) = default;

    pipe& operator=(const pipe&) = delete;
    pipe& operator=(pipe&&) = delete;
    pipe* operator&() = delete;

    bool read(T& ref) const noexcept;
    reservation<memory_scope_work_item> reserve(
            uint num_packets) const noexcept;
    reservation<memory_scope_work_group> work_group_reserve(
            uint num_packets) const noexcept;
    reservation<memory_scope_sub_group> sub_group_reserve(
            uint num_packets) const noexcept;

    uint num_packets() const noexcept;
    uint max_packets() const noexcept;
};

template <class T>
struct pipe<T, pipe_access::write>: marker_type
{
    typedef T element_type;
    static constexpr pipe_access access = pipe_access::write;

    template<memory_scope S>
    struct reservation: marker_type
    {
        reservation() = delete;
        reservation(const reservation &) = default;
        reservation(reservation &&) = default;

        reservation& operator=(const reservation &) noexcept = delete;
        reservation& operator=(reservation &&) noexcept = delete;
        reservation* operator&() = delete;

        bool is_valid() const noexcept;
        bool write(uint index, const T& ref) noexcept;
        void commit() noexcept;

        explicit operator bool() const noexcept;
    };

    pipe() = delete;
    pipe(const pipe&) = default;
    pipe(pipe&&) = default;
};
}
```

```
pipe& operator=(const pipe&) = delete;
pipe& operator=(pipe&&) = delete;
pipe* operator&() = delete;

bool write(const T& ref) noexcept;
reservation<memory_scope_work_item> reserve(uint num_packets) noexcept;
reservation<memory_scope_work_group> work_group_reserve(
    uint num_packets) noexcept;
reservation<memory_scope_sub_group> sub_group_reserve(
    uint num_packets) noexcept;

uint num_packets() const noexcept;
uint max_packets() const noexcept;
};
}
```

### 3.12.4. pipe 类方法

### pipe::read

```
bool read(T& ref) const noexcept;
```

将数据包从管道读取到 ref 中。

如果读取成功则返回 true，如果管道为空则返回 false。

### pipe::write

```
bool write(const T& ref) noexcept;
```

将由 ref 指定的数据包写入管道。如果写入成功则返回 true，如果管道已满则返回 false。

### pipe::reserve

```
reservation reserve(uint num_packets) const noexcept;
reservation reserve(uint num_packets) noexcept;
```

为从/向管道读取/写入保留 num_packets 个条目。如果保留成功，则返回一个有效的 reservation。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

### pipe::work_group_reserve

```
reservation work_group_reserve(uint num_packets) const noexcept;
reservation work_group_reserve(uint num_packets) noexcept;
```

为从/向管道读取/写入保留 num_packets 个条目。如果保留成功，则返回一个有效的 reservation。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

### pipe::sub_group_reserve

```
reservation sub_group_reserve(uint num_packets) const noexcept;
reservation sub_group_reserve(uint num_packets) noexcept;
```

为从/向管道读取/写入保留 num_packets 个条目。如果保留成功，则返回一个有效的 reservation。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

### pipe::num_packets

```
uint num_packets() const noexcept;
```

返回当前已写入管道但尚未从管道读取的数据包数量。管道中可用条目的数量是一个动态值。返回的值应立即被视为过期。

### pipe::max_packets

```
uint max_packets() const noexcept;
```

返回创建管道时指定的最大数据包数量。

### pipe::reservation::read

```
bool pipe::reservation::read(uint index, T& ref) const noexcept;
```

将管道保留区域中由 index 指代的数据包读取到 ref 中。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

如果读取成功则返回 true，否则返回 false。

### pipe::reservation::write

```
bool pipe::reservation::write(uint index, const T& ref) noexcept;
```

将由 ref 指定的数据包写入管道保留区域中由 index 指代的位置。

保留的管道条目通过索引引用，索引范围为 0 ... num_packets - 1。

如果写入成功则返回 true，否则返回 false。

### pipe::reservation::commit

```
void pipe::reservation::commit() const noexcept;
void pipe::reservation::commit() noexcept;
```

表示与 reservation 相关的 num_packets 的所有读取/写入操作已完成。

### pipe::reservation::is_valid

```
bool pipe::reservation::is_valid();
```

如果 reservation 是有效的保留，则返回 true，否则返回 false。

### pipe::reservation::operator bool

```
explicit pipe::reservation::operator bool() const noexcept;
```

如果 reservation 是有效的保留，则返回 true，否则返回 false。

### 3.12.5. pipe_storage 类

pipe_storage 对象的生命周期与其声明所在的程序相同。该类型的变量不在设备之间共享。

pipe_storage 模板类中的 N 指定对象可以容纳的最大数据包数量。

```
namespace cl
{
template<class T, size_t N>
struct pipe_storage: marker_type
{
	pipe_storage();
	pipe_storage(const pipe_storage&) = default;
	pipe_storage(pipe_storage&&) = default;

	pipe_storage& operator=(const pipe_storage&) = delete;
	pipe_storage& operator=(pipe_storage&&) = delete;
	pipe_storage* operator&() = delete;

	template<pipe_access Access = pipe_access::read>
	pipe<T, Access> get() const noexcept
};

template<pipe_access Access = pipe_access::read, class T, size_t N>
pipe<T, Access> make_pipe(const pipe_storage<T, N>& ps);
}
```

### 3.12.6. pipe_storage 类方法及 make_pipe 函数

### pipe_storage::get

```
template<pipe_access Access = pipe_access::read>
pipe<T, Access> get() noexcept;
```

从 pipe_storage 对象构造一个只读或只写管道。一个内核只能将一个管道访问器与一个 pipe_storage 对象相关联。

### make_pipe

```
template<pipe_access Access = pipe_access::read, class T, size_t N>
pipe<T, Access> make_pipe(const pipe_storage<T, N>& ps);
```

从 pipe_storage 对象构造一个只读或只写管道。一个内核只能将一个管道访问器与一个 pipe_storage 对象相关联。

### 3.12.7. 使用保留进行操作排序

`reservation::read` 和 `reservation::write` 管道函数可用于读取或写入数据包索引。这些函数可以一次或多次读取或写入数据包索引。如果某个保留用于写入的数据包索引未使用 `reservation::write` 方法写入，则该管道中该数据包的内容是未定义的。`reservation::commit` 会移除管道中保留用于读取的条目。`reservation::commit` 确保保留用于写入的条目作为一个连续的包集合按顺序全部添加到管道中。

在设备上执行的内核中，每个工作项（work-item）或工作组（work-group）对于管道只能有 `CL_DEVICE_PIPE_MAX_ACTIVE_RESERVATIONS`（参见 *Table 4.3*）个有效保留（即已保留但未提交的保留）。

由工作项创建的工作项级保留在管道中的顺序与其在程序中的顺序一致。属于同一工作组的不同工作项创建的保留可以使用工作组屏障函数进行排序。属于不同工作组的工作项级保留的顺序由实现定义。

由工作组创建的工作组级保留在管道中的顺序与其在程序中的顺序一致。不同工作组创建的工作组级保留的顺序由实现定义。

### 3.12.8. 要求

### 数据

`pipe` 和 `pipe_storage` 类模板中的模板参数 `T` 表示存储在管道中的数据类型的。类型 `T` 必须是一个 POD 类型，即满足 `is_pod<T>::value == true`。

### 工作组操作

所有工作组特定函数必须由执行内核的所有工作组工作项以相同的参数值遇到，否则行为是未定义的。

### 子组操作

所有子组特定函数必须由执行内核的所有子组工作项以相同的参数值遇到，否则行为是未定义的。

### 3.12.9. 限制

### pipe

- `pipe` 类型不能用于类或 union 字段内部声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。
- 内核不能同时读取和写入同一个 `pipe` 对象。
- `pipe` 类型不能与 `global`、`local`、`private` 和 `constant` 地址空间存储类一起使用（参见 *显式地址空间存储类* 章节）。
- 对 `pipe` 类型应用 `sizeof` 运算符返回的值是实现定义的。

### reservation

- `reservation` 类型不能用于类或 union 字段内部声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。




### pipe_storage

- 类型为 `pipe_storage` 的变量只能在程序作用域中声明，或带有 static 说明符。
- `pipe_storage` 类型不能用作类或联合字段、指针类型、数组或函数的返回类型。
- `pipe_storage` 类型不能与 `global`、`local`、`priv` 和 `constant` 地址空间存储类一起使用（参见*显式地址空间存储类*一节）。
- 对 `pipe_storage` 类型应用 `sizeof` 运算符所返回的值由实现定义。
- 由 `pipe_storage` 创建的 `pipe` 类型变量只能在内核函数内部的内核作用域中声明。

以下行为未定义

- 一个内核不能包含由同一个 `pipe_storage` 对象创建的多个 `pipe` 访问器。否则行为未定义。

#### 3.12.10. 示例

### 示例 1

从管道对象读取的示例。

```cpp
#include <opencl_pipe>
using namespace cl;

kernel void reader(pipe<int> p) {
    int val;
    if(p.read(val)) {
        //...
    }
}
```

### 示例 2

向管道对象写入的示例。

```cpp
#include <opencl_pipe>
using namespace cl;

kernel void writer(pipe<int, pipe_access::write> p) {
    //...
    int val;
    if(p.write(val)) {
        //...
    }
}
```

### 示例 3

使用预留从管道对象读取的示例。

```cpp
#include <opencl_pipe>
using namespace cl;

kernel void reader(pipe<int, pipe_access::read> p) {
    int val;
    auto rid = p.reserve(1);
    if(rid.read(0, val)) {
        //...
    }
    rid.commit();
}
```

### 示例 4

使用 pipe_storage 对象以及如何从中创建 pipe 对象/访问器的示例。

```cpp
#include <opencl_pipe>

cl::pipe_storage <int, 100> myProgramPipe0;

kernel void producer() {
    cl::pipe<int, cl::pipe_access::write> p =
    myProgramPipe0.get<cl::pipe_access::write>();
    //...
    p.write(...);
}

kernel void consumer() {
    cl::pipe<int, cl::pipe_access::read> p =
    myProgramPipe0.get<cl::pipe_access::read>();
    if(p.read(...)) {
        //...
    }
}
```

### 示例 5

使用多个 pipe_storage 对象的示例。

```cpp
#include <opencl_pipe>
using namespace cl;

pipe_storage<int2, 20> myProgramPipe2;
pipe_storage<float, 40> myProgramPipe3;

kernel void input() {
    auto p = make_pipe<pipe_access::write>(myProgramPipe2);
    //...
    p.write(...);
}

kernel void processor() {
    auto p_in = make_pipe<pipe_access::read>(myProgramPipe2);
    auto p_out = make_pipe<pipe_access::write>(myProgramPipe3);
    ...
    if(p_in.read(...)) {
        //...
    }
    p_out.write(...);
}

kernel void output() {
    auto p = make_pipe<pipe_access::read>(myProgramPipe3);
    if(p.read(...)) {
        //...
    }
}
```

### 3.13. 设备入队库

OpenCL C++ 设备入队功能允许内核在不与主机交互的情况下将同一设备入队。内核可以入队由 lambda 语法表示的代码，并使用事件依赖（包括用户事件和标记）控制执行顺序。`device_queue` 遵循*标记类型*一节中规定的所有标记类型规则。

### 3.13.1. 队列主机类型

下表描述了 OpenCL 队列数据类型以及应用程序可用的相应数据类型：

*表 17. 主机队列类型*

| OpenCL C++ 中的类型 | 应用程序的 API 类型 |
|---|---|
| `cl::device_queue` | `cl_queue` |

### 3.13.2. 头文件 <opencl_device_queue> 概要

```cpp
namespace cl
{
enum class enqueue_status;
enum class enqueue_policy;
enum class event_status;
enum class event_profiling_info;

struct event
{
event();
event(const event&) = default;
event(event&) = default;

event& operator=(const event&) = default;
event& operator=(event&) = default;

bool is_valid() const noexcept;
void retain() noexcept;
void release() noexcept;

explicit operator bool() const noexcept;

void set_status(event_status status) noexcept;
void profiling_info(event_profiling_info name,
    global_ptr<long> value) noexcept;
};

event make_user_event();

struct ndrange
{
explicit ndrange(size_t global_work_size) noexcept;
ndrange(size_t global_work_size,
    size_t local_work_size) noexcept;
ndrange(size_t global_work_offset,
    size_t global_work_size,
    size_t local_work_size) noexcept;

template <size_t N>
ndrange(const size_t (&global_work_size)[N]) noexcept;
template <size_t N>
ndrange(const size_t (&global_work_size)[N],
    const size_t (&local_work_size)[N]) noexcept;
template <size_t N>
ndrange(const size_t (&global_work_offset)[N],
    const size_t (&global_work_size)[N],
    const size_t (&local_work_size)[N]) noexcept;
};

struct device_queue: marker_type
{
    device_queue() noexcept = delete;
    device_queue(const device_queue&) = default;
    device_queue(device_queue&&) = default;

    device_queue& operator=(const device_queue&) = delete;
    device_queue& operator=(device_queue&&) = delete;
    device_queue* operator&() = delete;

    template <class Fun, class... Args>
    enqueue_status enqueue_kernel(enqueue_policy flag,
                                  const ndrange &ndrange,
                                  Fun fun,
                                  Args... args) noexcept;

    template <class Fun, class... Args>
    enqueue_status enqueue_kernel(enqueue_policy flag,
                                  uint num_events_in_wait_list,
                                  const event *event_wait_list,
                                  event *event_ret,
                                  const ndrange &ndrange,
                                  Fun fun,
                                  Args... args) noexcept;

    enqueue_status enqueue_marker(uint num_events_in_wait_list,
                                  const event *event_wait_list,
                                  event *event_ret) noexcept;
};

device_queue get_default_device_queue();

template <class Fun, class... Args>
uint get_kernel_work_group_size(Fun fun, Args... args);
template <class Fun, class... Args>
uint get_kernel_preferred_work_group_size_multiple(Fun fun,
                                                   Args... args);

template <class Fun, class... Args>
uint get_kernel_sub_group_count_for_ndrange(const ndrange &ndrange,
                                            Fun fun,
                                            Args... args);

template <class Fun, class... Args>
uint get_kernel_max_sub_group_size_for_ndrange(const ndrange &ndrange,
                                               Fun fun,
                                               Args... args);

template <class Fun, class... Args>
uint get_kernel_local_size_for_sub_group_count(uint num_sub_groups,
                                               Fun fun,
                                               Args... args);

template <class Fun, class... Args>
```





```cpp
uint get_kernel_max_num_sub_groups(Fun fun, Args... args);
}
```

### 3.13.3. device_queue 类方法

device_queue 对象表示设备的工作队列。设备队列满足“标记类型”一节中标记类型的所有要求。

### device_queue::enqueue_kernel

```cpp
template <class Fun, class... Args>
enqueue_status enqueue_kernel(enqueue_policy policy,
                              const nd_range &ndrange,
                              Fun fun,
                              Args... args) noexcept;
```

此方法允许使用指定的策略在指定的 nd_range 上将函子或 lambda fun 入队到设备。

args 是在内核入队时将传递给 fun 的参数，local_ptr 参数除外。对于局部指针，用户必须使用 local_ptr<T>::size_type({num elements}) 提供将分配的本地内存大小。有关如何使用 enqueue_kernel 的示例，请参见“示例”一节。

```cpp
template <class Fun, class... Args>
enqueue_status enqueue_kernel(enqueue_policy policy,
                              uint num_events_in_wait_list,
                              const event *event_wait_list,
                              event *event_ret,
                              const nd_range &ndrange,
                              Fun fun,
                              Args... args) noexcept;
```

此方法以与上面重载相同的方式将函子或 lambda fun 入队，但传入的事件列表除外。如果返回事件，enqueue_kernel 会对返回的事件执行隐式保留。

### device_queue::enqueue_marker

```cpp
enqueue_status enqueue_marker(uint num_events_in_wait_list,
                              const event *event_wait_list,
                              event *event_ret) noexcept;
```

此方法将标记入队到设备队列。标记命令在标记完成之前，等待 event_wait_list 指定的事件列表完成。event_ret 不得为 nullptr，否则这是一个空操作。

如果返回事件，enqueue_marker 会对返回的事件执行隐式保留。

### 3.13.4. event 类方法

### event::is_valid

```cpp
bool is_valid() const noexcept;
```

如果事件对象是有效事件，则返回 true；否则返回 false。

### event::operator bool

```cpp
explicit operator bool() const noexcept;
```

如果事件对象是有效事件，则返回 true；否则返回 false。

### event::retain

```cpp
void retain() noexcept;
```

递增事件引用计数。事件必须是 enqueue_kernel 或 enqueue_marker 返回的事件，或者是用户事件。

### event::release

```cpp
void release() noexcept;
```

递减事件引用计数。当事件引用计数为零、由此事件标识的特定命令已完成（或已终止），并且任何设备命令队列中都没有需要等待此事件完成的命令时，事件对象将被删除。事件必须是 enqueue_kernel、enqueue_marker 返回的事件，或者是用户事件。

### event::set_status

```cpp
void set_status(event_status status) noexcept;
```

设置用户事件的执行状态。事件必须是用户事件。status 可以是 event_status::complete 或 event_status::error 值，后者表示错误。

### event::profiling_info

```cpp
void profiling_info(event_profiling_info name,
                    global_ptr<long> value) noexcept;
```

捕获作为命令入队的函数的性能分析信息。所指的是特定函数：`enqueue_kernel`。这些入队命令由唯一的事件对象标识。一旦由 `event` 标识的命令完成，性能分析信息将在 `value` 中可用。`Event` 必须是 `enqueue_kernel` 返回的事件。

`name` 标识要查询的性能分析信息，可以是：

- `event_profiling_info::exec_time`

`value` 是指向两个 64 位值的指针。

第一个 64 位值描述由 `event` 标识的命令的经过时间 `CL_PROFILING_COMMAND_END` - `CL_PROFILING_COMMAND_START`，单位为纳秒。

第二个 64 位值描述由 `event` 标识的命令的经过时间 `CL_PROFILING_COMMAND_COMPLETE` - `CL_PROFILING_COMMAND_START`，单位为纳秒。

> 对同一个事件多次调用 `profiling_info` 是未定义的。

### 3.13.5. 其他操作

### get_default_device_queue

```cpp
device_queue get_default_device_queue();
```

返回默认设备队列。如果尚未创建默认设备队列，`device_queue::is_valid()` 将返回 `false`。

### make_user_event

```cpp
event make_user_event();
```

创建一个用户事件。返回该用户事件。所创建用户事件的执行状态被设置为 `event_status::submitted`。

### get_kernel_work_group_size

```cpp
template <class Fun, class... Args>
uint get_kernel_work_group_size(Fun fun, Args... args);
```

这提供了一种机制，用于查询可在当前设备上执行函子所使用的最大工作组大小。

fun 指定表示将被入队的内核代码的函子。

args 是在内核入队时将传递给 fun 的参数，local_ptr 参数除外。对于局部指针，用户必须提供将分配的本地内存大小。

### get_kernel_preferred_work_group_size_multiple

```cpp
template <class Fun, class... Args>
uint get_kernel_preferred_work_group_size_multiple(Fun fun,
                                                   Args... args);
```

返回启动时首选的工作组大小倍数。这是一个性能提示。将不是此查询返回值倍数的组大小指定为入队的本地工作大小参数值，不会导致函子入队执行失败，除非指定的工作组大小大于设备最大值。

fun 指定表示将被入队的内核代码的函子。

args 是在内核入队时将传递给 fun 的参数，local_ptr 参数除外。对于局部指针，用户必须提供将分配的本地内存大小。

### get_kernel_sub_group_count_for_ndrange

```cpp
template <class Fun, class... Args>
uint get_kernel_sub_group_count_for_ndrange(const ndrange &ndrange,
                                            Fun fun,
                                            Args... args);
```

给定传入的 ndrange 和函子的组合，返回调度中每个工作组内的子组数量（在全局大小不能整除工作组的情况下，最后一个工作组除外）。

fun 指定表示将被入队的内核代码的函子。

args 是在内核入队时将传递给 fun 的参数，local_ptr 参数除外。对于局部指针，用户必须提供将分配的本地内存大小。

### get_kernel_max_sub_group_size_for_ndrange

```cpp
template <class Fun, class... Args>
uint get_kernel_max_sub_group_size_for_ndrange(const ndrange &ndrange,
                                               Fun fun,
                                               Args... args);
```

返回函子的最大子组大小。

`fun` 指定表示将被入队的内核代码的函子。

`args` 是在内核入队时将传递给 `fun` 的参数，`local_ptr` 参数除外。对于局部指针，用户必须提供将分配的本地内存大小。

### get_kernel_local_size_for_sub_group_count

```cpp
template <class Fun, class... Args>
uint get_kernel_local_size_for_sub_group_count(uint num_sub_groups,
                                                Fun fun,
                                                Args... args);
```

返回一个有效的本地大小，该大小将产生请求的子组数量，并且每个子组都是完整的，没有部分子组。

`fun` 指定表示将被入队的内核代码的函子。

`args` 是在内核入队时将传递给 `fun` 的参数，`local_ptr` 参数除外。对于局部指针，用户必须提供将分配的本地内存大小。

### get_kernel_max_num_sub_groups

```cpp
template <class Fun, class... Args>
uint get_kernel_max_num_sub_groups(Fun fun, Args... args);
```

提供了一种机制，用于查询可在当前设备上执行所传递函子所使用的最大子组数量。

`fun` 指定表示将被入队的内核代码的函子。

`args` 是在内核入队时将传递给 `fun` 的参数，`local_ptr` 参数除外。对于局部指针，用户必须提供将分配的本地内存大小。

### 3.13.6. ndrange

`ndrange` 类型用于表示入队工作负载的大小。工作负载的维度范围为 1 到 3。用户可以指定全局工作大小、本地工作大小和全局工作偏移。未指定的参数默认为 0。

### 3.13.7. 入队策略





### 3.13.8. 入队策略

```cpp
enum class enqueue_policy
{
    no_wait,
    wait_kernel,
    wait_work_group
};
```

入队策略枚举用于指定入队内核的启动策略。其定义如下：

**表 18. 入队策略**

| 策略 | 描述 |
| --- | --- |
| no_wait | 表示入队的内核无需等待父内核执行完成即可开始执行。 |
| wait_kernel | 表示父内核的所有工作项必须执行完成，并且所有直接[14]副作用均已提交，之后入队的子内核才能开始执行。 |
| wait_work_group [15] | 表示入队的内核只需等待入队这些内核的工作组执行完成即可开始执行。 |

### 3.13.8. 入队状态

```cpp
enum class enqueue_status
{
    success,
    failure,
    invalid_queue,
    invalid_ndrange,
    invalid_event_wait_list,
    queue_full,
    invalid_arg_size,
    event_allocation_failure,
    out_of_resources
};
```

`enqueue_kernel` 和 `enqueue_marker` 方法在命令成功入队时返回 `enqueue_status::success`，否则返回 `enqueue_status::failure`。如果在传递给 `clBuildProgram` 的编译器选项中指定了 `-g` 编译选项，则可能返回其他错误而非 `enqueue_status::failure`，以指明 `enqueue_kernel` 或 `enqueue_marker` 失败的原因。入队状态的定义如下：

**表 19. 入队状态**

| 状态 | 描述 |
| --- | --- |
| `success` | |
| `failure` | |
| `invalid_queue` | `queue` 不是有效的设备队列。 |
| `invalid_ndrange` | 如果 `ndrange` 不是有效的 ND-range 描述符，或者程序在编译时指定了 `-cl-uniform-work-group-size`，且在 `ndrange` 中指定了本地工作大小，但 `ndrange` 中指定的全局工作大小不是本地工作大小的整数倍。 |
| `invalid_event_wait_list` | 如果 `event_wait_list` 为 `nullptr` 且 `num_events_in_wait_list` > 0，或者 `event_wait_list` 不为 `nullptr` 而 `num_events_in_wait_list` 为 0，或者 `event_wait_list` 中的事件对象不是有效事件。 |
| `queue_full` | 如果 `queue` 已满。 |
| `invalid_arg_size` | 如果局部内存参数的大小为 0。 |
| `event_allocation_failure` | 如果 `event_ret` 不为 `nullptr` 且无法分配事件。 |
| `out_of_resources` | 如果由于执行内核所需的资源不足，导致无法将内核排队到 `queue` 中。 |

### 3.13.9. 事件状态

```cpp
enum class event_status
{
    submitted,
    complete,
    error,
};
```

事件状态枚举用于设置用户事件的状态。其定义如下：

**表 20. 事件状态**

| 状态 | 描述 |
| --- | --- |
| `submitted` | 用户事件的初始状态 |
| `complete` | |
| `error` | 表示发生错误的状态 |

### 3.13.10. 确定父内核何时执行完成

当父内核及其所有子内核都执行完成时，父内核的执行状态即被视为完成。如果该内核及其所有子内核都成功执行完成，则父内核的执行状态为 `event_status::complete`。如果该内核或其任一子内核遇到错误，或被异常终止，则该内核的执行状态为 `event_status::error`。

例如，假设主机将一个内核 k 入队以在设备上执行。内核 k 在设备上执行时，将内核 A 和 B 入队到一个设备队列。将内核 B 入队的 `enqueue_kernel` 调用在 `event_wait_list` 参数中指定了与内核 A 关联的事件，即等待内核 A 执行完成后内核 B 才能开始执行。假设内核 A 又入队了内核 X、Y 和 Z。只有在 A 以及 A 所入队的内核（以及这些被入队的内核所入队的内核，依此类推）都执行完成后，内核 A 才被视为执行完成，即其执行状态为 `event_status::complete`。

### 3.13.11. 事件性能分析信息

```cpp
enum class event_profiling_info
{
    exec_time,
};
```

事件性能分析信息枚举用于确定 `event::profiling_info` 函数的结果。其定义如下：

**表 21. 事件性能分析信息**

| 状态 | 描述 |
| --- | --- |
| `exec_time` | 标识要查询的性能分析信息。如果指定该项，则返回两个 64 位值<br><br>第一个 64 位值描述所经过的时间：由事件所标识的命令的 `CL_PROFILING_COMMAND_END` - `CL_PROFILING_COMMAND_START`，单位为纳秒。<br><br>第二个 64 位值描述所经过的时间：由事件所标识的命令的 `CL_PROFILING_COMMAND_COMPLETE` - `CL_PROFILING_COMMAND_START`，单位为纳秒。 |

### 3.13.12. 要求

传递给设备队列 `enqueue_kernel` 方法的仿函数和 lambda 对象必须遵循特定的限制：

- 它必须是可平凡复制的（trivially copyable）。
- 它必须是可平凡复制构造的（trivially copy constructible）。
- 它必须是可平凡析构的（trivially destructible）。

对不符合这些标准的函数对象进行入队的代码是格式不良的（ill-formed）。

### 3.13.13. 指针、引用和标记类型

被入队的仿函数不能有任何引用和指针字段，也不能有标记类型的字段。如果入队了包含此类字段的对象，则行为未定义。

同样的限制适用于 lambda 中的捕获列表变量。

> 这一要求的原因是：内核可能在父内核终止之后才入队，届时所有指针和引用都将失效。

#### 事件

事件可用于标识从主机端入队到命令队列的命令。这些由 OpenCL 运行时创建的事件只能在主机端使用，即作为传递给各种 clEnqueue* API 的 event_wait_list 参数的事件，或作为以事件为参数的运行时 API（如 clRetainEvent、clReleaseEvent、clGetEventProfilingInfo）的参数。

类似地，事件可用于标识（由内核）入队到设备队列的命令。这些事件对象不能传递给主机，也不能被 OpenCL 运行时 API（如 clEnqueue* API 或以事件为参数的运行时 API）使用。

如果指定的事件是使用 enqueue_kernel 或 enqueue_marker 入队到设备队列的任意内核所对应的事件，或者是通过 make_user_event 创建的用户事件，则 clRetainEvent 和 clReleaseEvent 将返回 CL_INVALID_OPERATION。

类似地，clSetUserEventStatus 只能用于设置使用 clCreateUserEvent 创建的事件的执行状态。在设备上创建的用户事件可以使用 event::set_status 方法来设置。

### 3.13.14. 限制

- device_queue 类型不能用于类或联合体字段内声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。
- event 类型不能用于类或联合体字段内声明的变量、在程序作用域声明的全局变量或函数的返回类型。
- event 和 device_queue 类型不能与 global、local、priv 和 constant 地址空间存储类一起使用（参见“显式地址空间存储类”一节）。
- 对 device_queue 和 event 类型应用 sizeof 运算符所返回的值由实现定义。

### 3.13.15. 示例

### 示例 1

```cpp
#include <opencl_device_queue>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    auto q = get_default_device_queue();
    q.enqueue_kernel(enqueue_policy::no_wait,
                ndrange(1),
                []() { uint tid = get_global_id(0); } });
}
```

### 示例 2

在 enqueue_kernel 方法中使用显式局部指针类的示例。

```cpp
#include <opencl_device_queue>
#include <opencl_work_item>
using namespace cl;

kernel void foo(device_queue q) {
    auto lambda = [] (local_ptr<ushort16> p) { uint tid = get_global_id(0); };
    q.enqueue_kernel(enqueue_policy::no_wait,
                    ndrange(1),
                    lambda,
                    local_ptr<ushort16>::size_type(1));
}
```

### 示例 3

将仿函数入队到 device_queue 对象的示例。

```cpp
#include <opencl_device_queue>
#include <opencl_work_item>
using namespace cl;

struct Lambda {
    template <typename T>
    void operator ()(T t) const { uint tid = get_global_id(0); }
};

kernel void foo(device_queue q) {
    auto lambda = Lambda{};
    q.enqueue_kernel(enqueue_policy::no_wait,
                    ndrange(1),
                    lambda,
                    local_ptr<ushort16>::size_type(1));
}
```




### 3.14. 工作项函数

本节介绍工作项函数库，这些函数可用于查询维度数、指定给 `clEnqueueNDRangeKernel` 的全局和局部工作大小，以及当此内核在设备上执行时每个工作项的全局和局部标识符。

### 3.14.1. 头文件 `<opencl_work_item>` 概要

```c
namespace cl
{
uint get_work_dim();
size_t get_global_size(uint dimindx);
size_t get_global_id(uint dimindx);
size_t get_local_size(uint dimindx);
size_t get_enqueued_local_size(uint dimindx);
size_t get_local_id(uint dimindx);
size_t get_num_groups(uint dimindx);
size_t get_group_id(uint dimindx);
size_t get_global_offset(uint dimindx);
size_t get_global_linear_id();
size_t get_local_linear_id();
size_t get_sub_group_size();
size_t get_max_sub_group_size();
size_t get_num_sub_groups();
size_t get_enqueued_num_sub_groups();
size_t get_sub_group_id();
size_t get_sub_group_local_id();

}
```

### 3.14.2. 工作项操作

#### get_work_dim

```c
uint get_work_dim()
```

返回正在使用的维度数。该值是 `clEnqueueNDRangeKernel` 中指定的 `work_dim` 参数的值。

#### get_global_size

```c
size_t get_global_size(uint dimindx)
```

返回由 `dimindx` 标识的维度所指定的全局工作项数。该值由 `clEnqueueNDRangeKernel` 的 `global_work_size` 参数给出。`dimindx` 的有效值为 0 到 `get_work_dim()-1`。对于 `dimindx` 的其他值，`get_global_size()` 返回 1。

#### get_global_id

```c
size_t get_global_id(uint dimindx)
```

返回由 *dimindx* 标识的维度的唯一全局工作项 ID 值。全局工作项 ID 根据为执行内核而指定的全局工作项数量来指定工作项 ID。*dimindx* 的有效值为 *0* 到 *get_work_dim()*-1。对于 *dimindx* 的其他值，*get_global_id()* 返回 *0*。

#### get_local_size

```c
size_t get_local_size(uint dimindx)
```

返回由 *dimindx* 标识的维度中指定的局部工作项数。如果 *local_work_size* 不为 *NULL*，该值至多为 *clEnqueueNDRangeKernel* 的 *local_work_size* 参数所给出的值；否则，OpenCL 实现会选择适当的 *local_work_size* 值，并由该函数返回。如果内核以非一致工作组大小 [19] 执行，则来自某些工作组的对此内建函数的调用可能返回与来自其他工作组的对此内建函数的调用不同的值。

*dimindx* 的有效值为 *0* 到 *get_work_dim()*-1。对于 *dimindx* 的其他值，*get_local_size()* 返回 *1*。

#### get_enqueued_local_size

```c
size_t get_enqueued_local_size(uint dimindx)
```

如果内核以一致工作组大小执行，则返回与 *get_local_size(dimindx)* 返回的值相同的值。

如果内核以非一致工作组大小执行，则返回在由 *dimindx* 标识的维度中构成全局范围一致区域的每个工作组中的局部工作项数。如果 *clEnqueueNDRangeKernel* 的 *local_work_size* 参数不为 *NULL*，则该值将与 *local_work_size[dimindx]* 中指定的值匹配。如果 *local_work_size* 为 *NULL*，则该值将与实现确定的、在实现全局范围一致区域时最高效的局部大小匹配。

*dimindx* 的有效值为 *0* 到 *get_work_dim()*-1。对于 *dimindx* 的其他值，*get_enqueued_local_size()* 返回 *1*。

#### get_local_id

```c
size_t get_local_id(uint dimindx)
```

返回由 dimidx 标识的维度的唯一局部工作项 ID，即特定工作组内的工作项。dimidx 的有效值为 0 到 get_work_dim()-1。对于 dimidx 的其他值，get_local_id() 返回 0。

#### get_num_groups

```c
size_t get_num_groups(uint dimidx)
```

返回将针对由 dimidx 标识的维度执行内核的工作组数。dimidx 的有效值为 0 到 get_work_dim()-1。对于 dimidx 的其他值，get_num_groups() 返回 1。

#### get_group_id

```c
size_t get_group_id(uint dimidx)
```

get_group_id 返回工作组 ID，该 ID 是 0 ... get_num_groups(dimidx)-1 范围内的数字。dimidx 的有效值为 0 到 get_work_dim()-1。对于其他值，get_group_id() 返回 0。

#### get_global_offset

```c
size_t get_global_offset(uint dimidx)
```

get_global_offset 返回 clEnqueueNDRangeKernel 的 global_work_offset 参数中指定的偏移值。dimidx 的有效值为 0 到 get_work_dim()-1。对于其他值，get_global_offset() 返回 0。

#### get_global_linear_id

```c
size_t get_global_linear_id()
```

返回工作项的一维全局 ID。

对于 1D 工作组，其计算方式为：

- get_global_id(0) - get_global_offset(0)

对于 2D 工作组，其计算方式为：

- ( get_global_id(1) - get_global_offset(1) ) * get_global_size(0) + (get_global_id(0) - get_global_offset(0) )

对于 3D 工作组，其计算方式为：

- ( (get_global_id(2) - get_global_offset(2) ) * get_global_size(1) * get_global_size(0)) + ( (get_global_id(1) - get_global_offset(1) ) * get_global_size(0) ) + ( get_global_id(0) - get_global_offset(0) ).

#### get_local_linear_id

```c
size_t get_local_linear_id()
```

返回工作项的一维局部 ID。

对于 1D 工作组，其值与以下值相同：

- `get_local_id(0)`

对于 2D 工作组，其计算方式为：

- `get_local_id(1) * get_local_size(0) + get_local_id(0)`

对于 3D 工作组，其计算方式为：

- `(get_local_id(2) * get_local_size(1) * get_local_size(0)) + (get_local_id(1) * get_local_size(0)) + get_local_id(0)`

#### get_sub_group_size

```c
size_t get_sub_group_size()
```

返回子组中的工作项数。该值不超过最大子组大小，并且由编译后的内核与分派维度的组合来定义（由实现定义）。该值在子组的生命周期内将是常量。

#### get_max_sub_group_size

```c
size_t get_max_sub_group_size()
```

返回分派中子组的最大大小。对于给定的一组分派维度以及为给定设备编译的内核对象，该值将保持不变。

#### get_num_sub_groups

```c
size_t get_num_sub_groups()
```

返回当前工作组被划分成的子组数。

该数字在工作组执行期间将是常量。如果内核以任何维度的非一致工作组大小 [17] 值执行，则来自某些工作组的对此内建函数的调用可能返回与来自其他工作组的对此内建函数的调用不同的值。

#### get_enqueued_num_sub_groups

```c
size_t get_enqueued_num_sub_groups()
```

如果内核以一致工作组大小执行，则返回与 `get_num_sub_groups()` 返回的值相同的值。

如果内核以非一致工作组大小执行，则返回构成全局范围一致区域的每个工作组中的子组数。

#### get_sub_group_id

```c
size_t get_sub_group_id()
```

`get_sub_group_id()` 返回子组 ID，该 ID 是 0 ... `get_num_sub_groups()`-1 范围内的数字。

对于 `clEnqueueTask`，该函数返回 0。

#### get_sub_group_local_id

```c
size_t get_sub_group_local_id()
```

返回当前子组内的唯一工作项 ID。从 `get_local_id(dimindx)` 到 `get_sub_group_local_id()` 的映射在工作组的生命周期内将保持不变。

### 3.15. 工作组函数

OpenCL C++ 库实现了以下在工作组级别操作的函数。执行内核的工作组中的所有工作项都必须遇到这些内建函数。

此处 gentype 匹配：`int`、`uint`、`long`、`ulong`、`float`、`half` [4] 或 `double` [18]。

### 3.15.1. 头文件 `<opencl_work_group>` 概要

```c
namespace cl
{
enum class work_group_op { add, min, max };

//logical operations
bool work_group_all(bool predicate);
bool work_group_any(bool predicate);
bool sub_group_all(bool predicate);
bool sub_group_any(bool predicate);

//broadcast functions
int work_group_broadcast(int a, size_t local_id);
}
```


```cpp
uint work_group_broadcast(uint a, size_t local_id);
long work_group_broadcast(long a, size_t local_id);
ulong work_group_broadcast(ulong a, size_t local_id);
float work_group_broadcast(float a, size_t local_id);
#ifdef cl_khr_fp16
half work_group_broadcast(half a, size_t local_id);
#endif
#ifdef cl_khr_fp64
double work_group_broadcast(double a, size_t local_id);
#endif

int work_group_broadcast(int a, size_t local_id_x, size_t local_id_y);
uint work_group_broadcast(uint a, size_t local_id_x, size_t local_id_y);
long work_group_broadcast(long a, size_t local_id_x, size_t local_id_y);
ulong work_group_broadcast(ulong a, size_t local_id_x, size_t local_id_y);
float work_group_broadcast(float a, size_t local_id_x, size_t local_id_y);
#ifdef cl_khr_fp16
half work_group_broadcast(half a, size_t local_id_x, size_t local_id_y);
#endif
#ifdef cl_khr_fp64
double work_group_broadcast(double a, size_t local_id_x, size_t local_id_y);
#endif

int work_group_broadcast(int a, size_t local_id_x, size_t local_id_y,
                        size_t local_id_z);
uint work_group_broadcast(uint a, size_t local_id_x, size_t local_id_y,
                          size_t local_id_z);
long work_group_broadcast(long a, size_t local_id_x, size_t local_id_y,
                          size_t local_id_z);
ulong work_group_broadcast(ulong a, size_t local_id_x, size_t local_id_y,
                           size_t local_id_z);
float work_group_broadcast(float a, size_t local_id_x, size_t local_id_y,
                           size_t local_id_z);
#ifdef cl_khr_fp16
half work_group_broadcast(half a, size_t local_id_x, size_t local_id_y,
                          size_t local_id_z);
#endif
#ifdef cl_khr_fp64
double work_group_broadcast(double a, size_t local_id_x, size_t local_id_y,
                            size_t local_id_z);
#endif

int sub_group_broadcast(int a, size_t sub_group_local_id);
uint sub_group_broadcast(uint a, size_t sub_group_local_id);
long sub_group_broadcast(long a, size_t sub_group_local_id);
ulong sub_group_broadcast(ulong a, size_t sub_group_local_id);
float sub_group_broadcast(float a, size_t sub_group_local_id);
#ifdef cl_khr_fp16
half sub_group_broadcast(half a, size_t sub_group_local_id);
#endif
#ifdef cl_khr_fp64
double sub_group_broadcast(double a, size_t sub_group_local_id);
#endif

//numeric operations
template <work_group_op op> int work_group_reduce(int x);
template <work_group_op op> uint work_group_reduce(uint x);
template <work_group_op op> long work_group_reduce(long x);
template <work_group_op op> ulong work_group_reduce(ulong x);
template <work_group_op op> float work_group_reduce(float x);
#ifdef cl_khr_fp16
template <work_group_op op> half work_group_reduce(half x);
#endif
#ifdef cl_khr_fp64
template <work_group_op op> double work_group_reduce(double x);
#endif

template <work_group_op op> int work_group_scan_exclusive(int x);
template <work_group_op op> uint work_group_scan_exclusive(uint x);
template <work_group_op op> long work_group_scan_exclusive(long x);
template <work_group_op op> ulong work_group_scan_exclusive(ulong x);
template <work_group_op op> float work_group_scan_exclusive(float x);
#ifdef cl_khr_fp16
template <work_group_op op> half work_group_scan_exclusive(half x);
#endif
#ifdef cl_khr_fp64
template <work_group_op op> double work_group_scan_exclusive(double x);
#endif

template <work_group_op op> int work_group_scan_inclusive(int x);
template <work_group_op op> uint work_group_scan_inclusive(uint x);
template <work_group_op op> long work_group_scan_inclusive(long x);
template <work_group_op op> ulong work_group_scan_inclusive(ulong x);
template <work_group_op op> float work_group_scan_inclusive(float x);
#ifdef cl_khr_fp16
template <work_group_op op> half work_group_scan_inclusive(half x);
#endif
#ifdef cl_khr_fp64
template <work_group_op op> double work_group_scan_inclusive(double x);
#endif

template <work_group_op op> int sub_group_reduce(int x);
template <work_group_op op> uint sub_group_reduce(uint x);
template <work_group_op op> long sub_group_reduce(long x);
template <work_group_op op> ulong sub_group_reduce(ulong x);
template <work_group_op op> float sub_group_reduce(float x);
#ifdef cl_khr_fp16
template <work_group_op op> half sub_group_reduce(half x);
#endif
#ifdef cl_khr_fp64
template <work_group_op op> double sub_group_reduce(double x);
#endif

template <work_group_op op> int sub_group_scan_exclusive(int x);
template <work_group_op op> uint sub_group_scan_exclusive(uint x);
template <work_group_op op> long sub_group_scan_exclusive(long x);
template <work_group_op op> ulong sub_group_scan_exclusive(ulong x);
template <work_group_op op> float sub_group_scan_exclusive(float x);
#ifdef cl_khr_fp16
template <work_group_op op> half sub_group_scan_exclusive(half x);
#endif
#ifdef cl_khr_fp64
template <work_group_op op> double sub_group_scan_exclusive(double x);
#endif

template <work_group_op op> int sub_group_scan_inclusive(int x);
template <work_group_op op> uint sub_group_scan_inclusive(uint x);
template <work_group_op op> long sub_group_scan_inclusive(long x);
template <work_group_op op> ulong sub_group_scan_inclusive(ulong x);
template <work_group_op op> float sub_group_scan_inclusive(float x);
#ifdef cl_khr_fp16
template <work_group_op op> half sub_group_scan_inclusive(half x);
#endif
#ifdef cl_khr_fp64
template <work_group_op op> double sub_group_scan_inclusive(double x);
#endif
```

### 3.15.2. 逻辑运算

### work_group_all

```cpp
bool work_group_all(bool predicate)
```

对工作组中的所有工作项计算谓词，如果谓词对工作组中的所有工作项都求值为 true，则返回 true。

### work_group_any

```cpp
bool work_group_any(bool predicate)
```

对工作组中的所有工作项计算谓词，如果谓词对工作组中的任意工作项求值为 true，则返回 true。

### sub_group_all

```cpp
bool sub_group_all(bool predicate)
```

### sub_group_any

```cpp
bool sub_group_any(bool predicate)
```

对子组中的所有工作项计算 `predicate`，如果 `predicate` 对子组中的所有工作项都求值为 `true`，则返回 `true` 值。

示例：

```cpp
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

kernel void foo(int *p) {
    //...
    bool check = work_group_all(p[get_local_id(0)] == 0);
}
```

在这种情况下，如果 `p` 中由工作组大小指定范围内的所有元素都为 `true`，则 `work_group_all` 会对工作组中的所有工作项返回 `true`。

也可以通过对 `work_group_any` 进行类似的调用来获得相似的结果：

```cpp
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

kernel void foo(int *p) {
    //...
    bool check = !work_group_any(p[get_local_id(0)] != 0);
}
```

### 3.15.3. 广播函数

### work_group_broadcast

```c
gentype work_group_broadcast(gentype a,
                            size_t local_id);

gentype work_group_broadcast(gentype a,
                            size_t local_id_x,
                            size_t local_id_y);

gentype work_group_broadcast(gentype a,
                            size_t local_id_x,
                            size_t local_id_y,
                            size_t local_id_z);
```

将 `local_id` 所标识的工作项的 `a` 值广播到工作组中的所有工作项。

`local_id` 对工作组中的所有工作项必须是相同的值。

### sub_group_broadcast

```c
gentype sub_group_broadcast(gentype a,
                            size_t sub_group_local_id);
```

将 `sub_group_local_id`（由 `get_sub_group_local_id` 返回的值）所标识的工作项的 `a` 值广播到子组中的所有工作项。

`sub_group_local_id` 对子组中的所有工作项必须是相同的值。

示例：

```c
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

kernel void foo(int *p) {
    //...
    int broadcasted_value = work_group_broadcast(p[get_local_id(0)], 0);
}
```

这里，我们广播的是由 `local_id = 0` 的工作项（即 `p[0]`）传递给 `work_group_broadcast` 函数的值。该函数将对所有调用者返回 `p[0]`。请注意，`local_id` 对所有工作项必须相同，因此类似下面的写法是无效的：





```cpp
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

kernel void foo(int *p) {
    //...
    int broadcasted_value =
        work_group_broadcast(p[get_local_id(0)], get_local_id(0));
            //invalid: second argument has different value
            // for different work-items in work-group
}
```

### 3.15.4. 数值运算

### work_group_reduce

```cpp
template <work_group_op op>
gentype work_group_reduce(gentype x);
```

返回由工作组内所有工作项指定的 `x` 的所有值按 `op` 指定的归约操作的结果。

### work_group_scan_exclusive

```cpp
template <work_group_op op>
gentype work_group_scan_exclusive(gentype x);
```

对工作组内所有工作项指定的所有值执行由 `op` 指定的独占扫描操作。扫描结果为每个工作项返回。

扫描顺序由工作组内递增的一维线性全局 ID 定义。

### work_group_scan_inclusive

```cpp
template <work_group_op op>
gentype work_group_scan_inclusive(gentype x);
```

对工作组内所有工作项指定的所有值执行由 `op` 指定的包含扫描操作。扫描结果为每个工作项返回。

扫描顺序由工作组内递增的一维线性全局 ID 定义。

### sub_group_reduce

```cpp
template <work_group_op op>
gentype sub_group_reduce(gentype x);
```

返回由子组内所有工作项指定的 `x` 的所有值按 `op` 指定的归约操作的结果。

### sub_group_scan_exclusive

```cpp
template <work_group_op op>
gentype sub_group_scan_exclusive(gentype x);
```

对子组内所有工作项指定的所有值执行由 `op` 指定的独占扫描操作。扫描结果为每个工作项返回。

扫描顺序由子组内递增的一维线性全局 ID 定义。

### sub_group_scan_inclusive

```cpp
template <work_group_op op>
gentype sub_group_scan_inclusive(gentype x);
```

对工作组内所有工作项指定的所有值执行由 `op` 指定的包含扫描操作。扫描结果为每个工作项返回。

扫描顺序由子组内递增的一维线性全局 ID 定义。

包含扫描操作接受一个带单位元 `I` 的二元运算符 `op` 以及 `n` 个元素（其中 `n` 是工作组的大小）[a₀, a₁, ... aₙ₋₁]，并返回 [a₀, (a₀ `op` a₁), ... (a₀ `op` a₁ `op` ... `op` aₙ₋₁)]。如果 `op` 是 `work_group_op::add`，单位元 `I` 为 0。如果 `op` 是 `work_group_op::min`，对于 `int`、`uint`、`long`、`ulong` 类型，单位元 `I` 分别为 `INT_MAX`、`UINT_MAX`、`LONG_MAX`、`ULONG_MAX`，对于浮点类型为 `+INF`。类似地，如果 `op` 是 `work_group_op::max`，单位元 `I` 为 `INT_MIN`、0、`LONG_MIN`、0 和 `-INF`。

考虑以下示例：

```cpp
#include <opencl_work_item>
#include <opencl_work_group>
using namespace cl;

void foo(int *p)
{
    ...
    int prefix_sum_val =
        work_group_scan_inclusive<work_group_op::add>(
            p[get_local_id(0)]);
}
```

对于上面的示例，假设工作组大小为 8，且 p 指向以下元素 [3 1 7 0 4 1 6 3]。工作项 0 以 3 调用 `work_group_scan_inclusive<work_group_op::add>` 并返回 3。工作项 1 以 1 调用 `work_group_scan_inclusive<work_group_op::add>` 并返回 4。工作项 0 ... 7 调用 `work_group_scan_inclusive<work_group_op::add>` 返回的完整值集合为 [3 4 11 11 15 16 22 25]。

独占扫描操作接受一个带单位元 I 的二元结合运算符 `op` 以及 `n` 个元素（其中 `n` 是工作组的大小）[a0, a1, ... an-1]，并返回 [I, a0, (a0 `op` a1), ... (a0 `op` a1 `op` ... `op` an-2)]。对于上面的示例，对有序集合 [3 1 7 0 4 1 6 3] 执行独占扫描加法操作将返回 [0 3 4 11 11 15 16 22]。

对于操作 `half`、`float` 和 `double` 数据类型的 `work_group_reduce<op>`、`work_group_scan_inclusive<op>` 和 `work_group_scan_exclusive<op>` 内建函数，浮点运算的顺序不作保证。对于给定工作组，这些浮点运算的顺序也是非确定性的。

### 3.16. 同步函数

OpenCL C++ 库实现了以下同步函数。

### 3.16.1. 头文件 `<opencl_synchronization>` 概要

```cpp
namespace cl
{
    void work_group_barrier(mem_fence flags,
                            memory_scope scope = memory_scope_work_group);
    void sub_group_barrier(mem_fence flags,
                           memory_scope scope = memory_scope_work_group);

    #ifdef cl_khr_subgroup_named_barrier
    struct work_group_named_barrier: marker_type
    {
        work_group_named_barrier(uint sub_group_count);
        work_group_named_barrier() = delete;
        work_group_named_barrier(const work_group_named_barrier&) = default;
        work_group_named_barrier(work_group_named_barrier&&) = default;

        work_group_named_barrier& operator=(const work_group_named_barrier&) = delete;
        work_group_named_barrier& operator=(work_group_named_barrier&&) = delete;
        work_group_named_barrier* operator&() = delete;

        void wait(mem_fence flags,
                  memory_scope scope = memory_scope_work_group) const noexcept;
    };
    #endif
}
```

### 3.16.2. 同步操作

### work_group_barrier

```cpp
void work_group_barrier(mem_fence flags,
                        memory_scope scope = memory_scope_work_group);
```

在处理器上执行内核的工作组中的所有工作项，必须在任何工作项被允许越过 `work_group_barrier` 继续执行之前执行此函数。执行内核的工作组中的所有工作项都必须遇到此函数。这些规则适用于使用一致和非一致工作组实现的 ND 范围。

如果 `work_group_barrier` 位于条件语句内，则只要任何工作项进入该条件语句并执行 `work_group_barrier`，所有工作项都必须进入该条件语句。

如果 `work_group_barrier` 位于循环内，则所有工作项都必须在循环的每次迭代中执行 `work_group_barrier`，之后任何工作项才被允许越过 `work_group_barrier` 继续执行。

`scope` 参数指定工作组中工作项对由 `flags` 标识的内存地址空间的访问，是否对工作组中的所有工作项、设备或所有 SVM 设备可见。

`work_group_barrier` 函数还可用于指定哪些内存操作（即对全局内存、本地内存或图像的操作）对由 `scope` 标识的适当内存作用域可见。`flags` 参数指定内存地址空间。这是一个位域，可以设置为 0，或设置为以下值按位或组合。当这些标志按位或组合时，`work_group_barrier` 充当由标志指定的所有地址空间的组合屏障，对指定地址空间内和跨指定地址空间的内存访问进行排序。

- `mem_fence::local` - `work_group_barrier` 函数将确保所有本地内存访问对工作组中的所有工作项可见。注意，由于内存作用域始终为 `memory_scope_work_group`，`scope` 的值会被忽略。
- `mem_fence::global` - `work_group_barrier` 函数确保所有全局内存访问对由 `scope` 给出的适当作用域可见。
- `mem_fence::image` - `work_group_barrier` 函数将确保所有图像内存访问对由 `scope` 给出的适当作用域可见。`scope` 的值必须为 `memory_scope_work_group` 或 `memory_scope_device`。

`mem_fence::image` 不能与 `mem_fence::local` 或 `mem_fence::global` 一起使用。

对于工作组中的所有工作项，`flags` 和 `scope` 的值必须相同。

### sub_group_barrier

```cpp
void sub_group_barrier(mem_fence flags,
memory_scope scope = memory_scope_work_group);
```

在处理器上执行内核的子组中的所有工作项，必须在任何工作项被允许越过子组屏障继续执行之前执行此函数。执行内核的子组中的所有工作项都必须遇到此函数。这些规则适用于使用一致和非一致工作组实现的 ND 范围。

如果 `sub_group_barrier` 位于条件语句内，则只要子组中的任何工作项进入该条件语句并执行 `sub_group_barrier`，子组内的所有工作项都必须进入该条件语句。

如果 `sub_group_barrier` 位于循环内，则子组内的所有工作项都必须在循环的每次迭代中执行 `sub_group_barrier`，之后任何工作项才被允许越过 `sub_group_barrier` 继续执行。

`sub_group_barrier` 函数还会排队一个内存屏障（读取和写入），以确保对本地内存或全局内存的内存操作顺序正确。

`flags` 参数指定内存地址空间。这是一个位域，可以设置为 0，或设置为以下值按位或组合。当这些标志按位或组合时，`sub_group_barrier` 充当由标志指定的所有地址空间的组合屏障，对指定地址空间内和跨指定地址空间的内存访问进行排序。




`mem_fence::local` - `sub_group_barrier` 函数将确保所有局部内存访问对子组中的所有工作项可见。注意，`scope` 的值会被忽略，因为内存作用域始终为 `memory_scope_work_group`。

`mem_fence::global` - `sub_group_barrier` 函数确保所有全局内存访问对 `scope` 所给出的适当作用域可见。

`mem_fence::image` - `sub_group_barrier` 函数将确保所有图像内存访问对 `scope` 所给出的适当作用域可见。`scope` 的值必须是 `memory_scope_work_group` 或 `memory_scope_device`。

`mem_fence::image` 不能与 `mem_fence::local` 或 `mem_fence::global` 一起使用。

对于子组中的所有工作项，`flags` 和 `scope` 的值必须相同。

### 3.16.3. 命名屏障

本节介绍可选的 `cl_khr_sub_group_named_barrier` 扩展，该扩展提供了在执行域的灵活部分上执行屏障同步的能力。

如果设备支持 `cl_khr_sub_group_named_barrier` 扩展，则想要使用该扩展的应用程序需要在包含 OpenCL C++ 标准库头文件之前定义 `cl_khr_sub_group_named_barrier` 宏，或者使用 `-D` 编译器选项（*预处理器选项*一节）。

实现应至少支持每个工作组 8 个命名屏障。确切的最大数量可以使用 OpenCL 2.2 扩展规范中的 `clGetDeviceInfo` 与 `CL_DEVICE_MAX_NAMED_BARRIER_COUNT_KHR` 查询。

限制：

-   `work_group_named_barrier` 类型不能用于在类或联合体字段中声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。
-   `work_group_named_barrier` 类型不能与 `global`、`priv` 和 `constant` 地址空间存储类一起使用（参见*显式地址空间存储类*一节）。
-   对 `work_group_named_barrier` 类型应用 `sizeof` 运算符所返回的值由实现定义。

**`work_group_named_barrier`**

```c
work_group_named_barrier(uint sub_group_count);
```

初始化一个新的命名屏障对象，以同步当前工作组中的 `sub_group_count` 个子组。命名屏障对象的构造是工作组操作，因此必须在整个工作组中一致调用。`sub_group_count` 必须在整个工作组中保持一致。

命名屏障对象可以由编译器重建并分配给底层实体，也可以重用。重用的屏障将始终具有相同的大小，并按阶段起作用，使得当每个参与的子组都已等待后，等待计数被设置为 0，整个过程可以重新开始。在屏障使用的每个阶段中，内部等待计数将在 `0` 到 `sub_group_count` 的范围内循环。

命名屏障对象只能在内核中构造，不能在任意函数中构造。

### wait

```cpp
void wait(mem_fence flags,
          memory_scope scope = memory_scope_work_group) const noexcept;
```

在处理器上执行内核的子组中，所有工作项都必须执行此方法，之后任何工作项才能继续执行到屏障之后。执行内核的子组中所有工作项都必须遇到此函数。

这些规则适用于使用一致和非一致工作组实现的 ND 范围。

如果在条件语句内调用 `wait`，则只要子组中的任何工作项进入该条件语句并执行对 wait 的调用，子组内的所有工作项都必须进入该条件。

如果在循环内调用 `wait`，则子组内的所有工作项都必须在循环的每次迭代中执行 wait 操作，之后任何工作项才能继续执行到对 wait 的调用之后。wait 函数会使整个子组等待，直到 `sub_group_count` 个子组已在命名屏障上等待，其中 `sub_group_count` 是传递给命名屏障构造函数调用的初始化值。一旦等待计数等于 `sub_group_count`，任何在命名屏障处等待的子组都将被释放，并且屏障的等待计数重置为 0。

`flags` 参数指定内存地址空间。这是一个位字段，可以设置为 0，或者设置为以下值按位或组合。当这些标志按位或组合时，wait 将充当针对标志所指定的所有地址空间的组合等待操作，对指定地址空间内部和之间的内存访问进行排序。

`mem_fence::local` - wait 函数将确保所有局部内存访问对子组中的所有工作项可见。注意，`scope` 的值会被忽略，因为内存作用域始终为 `memory_scope_work_group`。

`mem_fence::global` - wait 函数确保所有全局内存访问对 `scope` 所给出的适当作用域可见。

不能将 `mem_fence::image` 指定为此函数的标志。

对于子组中的所有工作项，`flags` 和 `scope` 的值必须相同。

下面的示例展示了如何使用命名屏障：

```cpp
#include <opencl_memory>
#include <opencl_synchronization>
#include <opencl_work_item>

using namespace cl;

void aFunction(work_group_named_barrier &b) {
    while(...) {
        // Do something in first set
        b.wait(mem_fence::global);
    }
}

kernel void aKernel() {
    // Initialize a set of named barriers
    local<work_group_named_barrier> a(4);
    local<work_group_named_barrier> b(2);
    local<work_group_named_barrier> c(2);

    if(get_sub_group_id() < 4) {
        a.wait(mem_fence::local);
        if(get_sub_group_id() < 2) {
            // Pass one of the named barriers to a function by reference
            // Barrier cannot be constructed in a non-kernel function
            aFunction(b);
        } else {
            // Do something else
            c.wait(mem_fence::local);
            // Continue
        }

        // Wait a second time on the first barrier
        a.wait(mem_fence::global);
    }


    // Back to work-group uniform control flow,
    // we can synchronize the entire group if necessary
    work_group_barrier(mem_fence::global);
}
```

### 3.17. 通用函数

本节介绍 OpenCL C++ 库中的通用函数，这些函数接受标量或向量参数。通用函数的向量版本按分量操作。描述始终针对每个分量。

内置通用函数使用舍入到最近偶数舍入模式实现。

此处 gentytype 匹配：halfn [4]、floatn 或 double [18]

### **3.17.1. 头文件 <opencl_common> 概要**

```c
namespace cl
{
  #ifdef cl_khr_fp16
  halfn clamp(halfn x, halfn min, halfn max);
  halfn degrees(halfn t);
  halfn max(halfn x, halfn y);
  halfn min(halfn x, halfn y);
  halfn mix(halfn x, halfn y, halfn a);
  halfn radians(halfn t);
  halfn step(halfn edge, halfn x);
  halfn smoothstep(halfn edge0, halfn edge1, halfn x);
  halfn sign(halfn t);
  #endif

  #ifdef cl_khr_fp64
  doublen clamp(doublen x, doublen min, doublen max);
  doublen degrees(doublen t);
  doublen max(doublen x, doublen y);
  doublen min(doublen x, doublen y);
  doublen mix(doublen x, doublen y, doublen a);
  doublen radians(doublen t);
  doublen step(doublen edge, doublen x);
  doublen smoothstep(doublen edge0, doublen edge1, doublen x);
  doublen sign(doublen t);
  #endif

  floatn clamp(floatn x, floatn min, floatn max);
  floatn degrees(floatn t);
  floatn max(floatn x, floatn y);
  floatn min(floatn x, floatn y);
  floatn mix(floatn x, floatn y, floatn a);
  floatn radians(floatn t);
  floatn step(floatn edge, floatn x);
  floatn smoothstep(floatn edge0, floatn edge1, floatn x);
  floatn sign(floatn t);
}
```

### **3.17.2. 通用操作**

**钳制（clamp）**

```c
gentype clamp(gentype x, gentype minval, gentype maxval);
```



返回 `fmin(fmax(x, minval), maxval)`。

如果 `minval > maxval`，结果未定义。

#### degrees

```
gentype degrees(gentype radians);
```

将弧度转换为角度，即 `(180 / π) * radians`。

#### max

```
gentype max(gentype x, gentype y);
```
如果 `x < y`，返回 `y`，否则返回 `x`。如果 `x` 或 `y` 是 `infinite` 或 `NaN`，返回值未定义。

#### min

```
gentype min(gentype x, gentype y);
```
如果 `y < x`，返回 `y`，否则返回 `x`。如果 `x` 或 `y` 是 `infinite` 或 `NaN`，返回值未定义。

#### mix

```
gentype mix(gentype x, gentype y, gentype a);
```

返回 `x` 和 `y` 的线性混合，实现如下：

```
x + (y - x) * a
```

`a` 必须是 `0.0 ... 1.0` 范围内的值。如果 `a` 不在 `0.0 ... 1.0` 范围内，返回值未定义。

#### radians

```
gentype radians(gentype degrees);
```

将角度转换为弧度，即 `(π / 180) * degrees`。

#### step

```
gentype step(gentype edge, gentype x);
```

如果 `x < edge`，返回 `0.0`，否则返回 `1.0`。

#### smoothstep

```cpp
gentype smoothstep(gentype edge0, gentype edge1, gentype x);
```

如果 `x <= edge0`，返回 `0.0`；如果 `x >= edge1`，返回 `1.0`；当 `edge0 < x < edge1` 时，在 `0` 和 `1` 之间执行平滑 Hermite 插值。这在需要具有平滑过渡的阈值函数时很有用。

这等效于：

```cpp
gentype t;
t = clamp((x - edge0) / (edge1 - edge0), 0, 1);
return t * t * (3 - 2 * t);
```

如果 `edge0 >= edge1`，或者 `x`、`edge0` 或 `edge1` 是 NaN，结果未定义。

#### sign

```cpp
gentype sign(gentype x);
```

如果 `x > 0`，返回 `1.0`；如果 `x = -0.0`，返回 `-0.0`；如果 `x = 0.0`，返回 `+0.0`；如果 `x < 0`，返回 `-1.0`。如果 `x` 是 NaN，返回 `0.0`。

### 3.18. 几何函数

本节描述了 OpenCL C++ 库中接受标量或向量参数的几何函数。几何函数的向量版本按分量操作。描述总是针对单个分量的。几何函数使用向最近偶数舍入模式（round to nearest even）实现。

- `floatn` 是 `float`、`float2`、`float3` 或 `float4`。
- `halfn [4]` 是 `half`、`half2`、`half3` 或 `half4`。
- `doublen [18]` 是 `double`、`double2`、`double3` 或 `double4`。

### 3.18.1. 头文件 `<opencl_geometric>` 摘要

```cpp
namespace cl
{
#ifdef cl_khr_fp16
half3 cross(half3 p0, half3 p1);
half4 cross(half4 p0, half4 p1);
half dot(half p0, half p1);
half dot(half2 p0, half2 p1);
half dot(half3 p0, half3 p1);
half dot(half4 p0, half4 p1);
half distance(half p0, half p1);
half distance(half2 p0, half2 p1);
half distance(half3 p0, half3 p1);
half distance(half4 p0, half4 p1);
half length(half t);
half length(half2 t);
half length(half3 t);
half length(half4 t);
half normalize(half t);
half2 normalize(half2 t);
half3 normalize(half3 t);
half4 normalize(half4 t);
#endif

#ifdef cl_khr_fp64
double3 cross(double3 p0, double3 p1);
double4 cross(double4 p0, double4 p1);
double dot(double p0, double p1);
double dot(double2 p0, double2 p1);
double dot(double3 p0, double3 p1);
double dot(double4 p0, double4 p1);
double distance(double p0, double p1);
double distance(double2 p0, double2 p1);
double distance(double3 p0, double3 p1);
double distance(double4 p0, double4 p1);
double length(double t);
double length(double2 t);
double length(double3 t);
double length(double4 t);
double normalize(double t);
double2 normalize(double2 t);
double3 normalize(double3 t);
double4 normalize(double4 t);
#endif

float3 cross(float3 p0, float3 p1);
float4 cross(float4 p0, float4 p1);
float dot(float p0, float p1);
float dot(float2 p0, float2 p1);
float dot(float3 p0, float3 p1);
float dot(float4 p0, float4 p1);
float distance(float p0, float p1);
float distance(float2 p0, float2 p1);
float distance(float3 p0, float3 p1);
float distance(float4 p0, float4 p1);
float length(float t);
float length(float2 t);
float length(float3 t);
float length(float4 t);
float normalize(float t);
float2 normalize(float2 t);
float3 normalize(float3 t);
float4 normalize(float4 t);

float fast_distance(float p0, float p1);
float fast_distance(float2 p0, float2 p1);
float fast_distance(float3 p0, float3 p1);
float fast_distance(float4 p0, float4 p1);
float fast_length(float t);
float fast_length(float2 t);
float fast_length(float3 t);
float fast_length(float4 t);
float fast_normalize(float t);
float2 fast_normalize(float2 t);
float3 fast_normalize(float3 t);
float4 fast_normalize(float4 t);
}
```

### 3.18.2. 几何运算

#### cross

```cpp
float4 cross(float4 p0, float4 p1);
float3 cross(float3 p0, float3 p1);
double4 cross(double4 p0, double4 p1);
double3 cross(double3 p0, double3 p1);
half4 cross(half4 p0, half4 p1);
half3 cross(half3 p0, half3 p1);
```

返回 p0.xyz 和 p1.xyz 的叉积。返回的 float4 结果的 w 分量为 0.0。

#### dot

```cpp
float dot(floatn p0, floatn p1);
double dot(doublen p0, doublen p1);
half dot(halfn p0, halfn p1);
```

计算点积。

#### distance

```cpp
float distance(floatn p0, floatn p1);
double distance(doublen p0, doublen p1);
halfn distance(halfn p0, halfn p1);
```

返回 `p0` 和 `p1` 之间的距离。

这计算为 `length(p0 - p1)`。

#### length

```cpp
float length(floatn p);
double length(doublen p);
halfn length(halfn p);
```

返回向量 `p` 的长度，即 $\sqrt{p.x^2 + p.y^2 + ...}$

#### normalize

```cpp
floatn normalize(floatn p);
doublen normalize(doublen p);
halfn normalize(halfn p);
```

返回一个与 `p` 同方向但长度为 `1` 的向量。

#### fast_distance

```cpp
float fast_distance(floatn p0, floatn p1);
```

返回 `fast_length(p0 - p1)`。

#### fast_length

```cpp
float fast_length(floatn p);
```

返回向量 `p` 的长度，计算如下：

```
half sqrt(p.x^2 + p.y^2 + ...)
```

#### fast_normalize

```cpp
floatn fast_normalize(floatn p);
```

返回一个与 `p` 同方向但长度为 1 的向量。`fast_normalize` 的计算如下：

```
p * half_rsqrt(p.x^2 + p.y^2 + ...)
```

结果应在无限精度结果的 8192 ulps 误差范围内：

```
if (all(p == 0.0f))
    result = p;
else
    result = p / sqrt(p.x^2 + p.y^2 + ... );
```

有以下例外情况：

- 如果平方和大于 `FLT_MAX`，则结果向量中浮点值的值未定义。
- 如果平方和小于 `FLT_MIN`，则实现可能会返回 `p`。
- 如果设备处于“非规格化数冲刷为零”（denorms are flushed to zero）模式，则幅度小于 `sqrt(FLT_MIN)` 的个别操作数元素可能会在继续计算之前被冲刷为零。

### 3.19. 数学函数

OpenCL C++ 库数学函数列表在三角函数、对数函数、指数函数、浮点函数、比较函数和其他函数章节中进行了描述。

内置数学函数分为以下几类：

- 具有标量或向量参数版本的内置函数列表。
- 仅接受标量 float 参数的内置函数列表。

数学函数的向量版本按分量操作。描述是针对单个分量的。

内置数学函数不受调用环境中当前舍入模式的影响，并且始终返回与使用向最近偶数舍入模式调用时相同的值。

此处 gentype 匹配：`halfn` [4]、`floatn` 或 `doublen` [18]

### 3.19.1. 头文件 `<opencl_math>` 摘要

```cpp
namespace cl
{
//trigonometric functions
gentype acos(gentype x);
gentype acosh(gentype x);
gentype acospi(gentype x);
gentype asin(gentype x);
gentype asinh(gentype x);
gentype asinpi(gentype x);
gentype atan(gentype x);
gentype atanh(gentype x);
gentype atanpi(gentype x);
gentype atan2(gentype y, gentype x);
gentype atan2pi(gentype y, gentype x);
gentype cos(gentype x);
gentype cosh(gentype x);
gentype cospi(gentype x);
gentype sin(gentype x);
gentype sincos(gentype x, gentype * cosval);
gentype sinh(gentype x);
gentype sinpi(gentype x);
gentype tan(gentype x);
gentype tanh(gentype x);
gentype tanpi(gentype x);

//power functions
gentype cbrt(gentype x);
gentype pow(gentype x, gentype y);
gentype pown(gentype x, intn y);
gentype powr(gentype x, gentype y);
gentype rootn(gentype x, intn y);
gentype rsqrt(gentype x);
gentype sqrt(gentype x);

//logarithmic functions
intn ilogb(gentype x);
gentype lgamma(gentype x);
gentype lgamma_r(gentype x, intn* signp);
gentype log(gentype x);
gentype logb(gentype x);
gentype log2(gentype x);
gentype log10(gentype x);
gentype log1p(gentype x);

//exponential functions
gentype exp(gentype x);
gentype expm1(gentype x);
gentype exp2(gentype x);
gentype exp10(gentype x);
gentype ldexp(gentype x, intn k);

//floating-point functions
gentype ceil(gentype x);
gentype copysign(gentype x, gentype y);
gentype floor(gentype x);
```




### 3.19.2. 三角函数

### acos
```c
gentype acos(gentype x);
```

反余弦函数。返回以弧度表示的角度。

### acosh
```c
gentype acosh(gentype x);
```

反双曲余弦。返回以弧度表示的角度。

### acospi
```c
gentype acospi(gentype x);
```

计算 acos(x) / π。

### asin
```c
gentype asin(gentype x);
```

反正弦函数。返回以弧度表示的角度。

### asinh
```c
gentype asinh(gentype x);
```

反双曲正弦。返回以弧度表示的角度。

### asinpi
```c
gentype asinpi(gentype x);
```

计算 asin(x) / π。

### atan
```c
gentype atan(gentype y_over_x);
```

反正切函数。返回以弧度表示的角度。

### atan2
```c
gentype atan2(gentype y, gentype x);
```

y / x 的反正切。返回以弧度表示的角度。

### atanh
```c
gentype atanh(gentype x);
```

反双曲正切。返回以弧度表示的角度。

### atanpi
```c
gentype atanpi(gentype x);
```

计算 atan(x) / π。

### atan2pi
```c
gentype atan2pi(gentype y, gentype x);
```

计算 atan2(y, x) / π。

### cos
```c
gentype cos(gentype x);
```

计算余弦，其中 x 是以弧度表示的角度。

### cosh
```c
gentype cosh(gentype x);
```

计算双曲余弦，其中 x 是以弧度表示的角度。

### cospi
```c
gentype cospi(gentype x);
```

计算 cos(π x)。

### sin
```c
gentype sin(gentype x);
```

计算正弦，其中 x 是以弧度表示的角度。

### sincos
```c
gentype sincos(gentype x, gentype *cosval);
```

计算 x 的正弦和余弦。计算得到的正弦作为返回值，计算得到的余弦通过 cosval 返回，其中 x 是以弧度表示的角度。

### sinh
```c
gentype sinh(gentype x);
```

计算双曲正弦，其中 x 是以弧度表示的角度。

### sinpi
```c
gentype sinpi(gentype x);
```

计算 sin(π x)。

### tan
```c
gentype tan(gentype x);
```

计算正切，其中 x 是以弧度表示的角度。

### tanh
```c
gentype tanh(gentype x);
```

计算双曲正切，其中 x 是以弧度表示的角度。

### tanpi
```c
gentype tanpi(gentype x);
```

计算 tan(π x)。

### 3.19.3. 幂函数

### cbrt
```c
gentype cbrt(gentype x);
```

计算立方根。

### pow
```c
gentype pow(gentype x, gentype y);
```

计算 x 的 y 次幂。

### pown
```c
floatn pown(gentype x, intn y);
```

计算 x 的 y 次幂，其中 y 是整数。

### powr
```c
gentype powr(gentype x, gentype y);
```

计算 x 的 y 次幂，其中 x >= 0。

### root
```c
gentype powr(gentype x, gentype y);
```

计算 x 的 1/y 次幂。

### rsqr
```c
gentype rsqr(gentype x);
```

计算平方根的倒数。

### sqrt
```c
gentype sqrt(gentype x);
```

计算平方根。

### 3.19.4. 对数函数

### ilogb
```c
intn ilogb(gentype x);
```

返回以整数值表示的指数。

### lgamma
```c
gentype lgamma(gentype x);
gentype lgamma_r(gentype x, intn *signp);
```

对数伽马函数。返回伽马函数绝对值的自然对数。伽马函数的符号通过 lgamma_r 的 signp 参数返回。

### log
```c
gentype log(gentype x);
```

计算自然对数。

### log2
```c
gentype log2(gentype x);
```

计算以 2 为底的对数。

### log10
```c
gentype log10(gentype x);
```

计算以 10 为底的对数。

### log1p
```c
gentype log1p(gentype x);
```

计算 logₑ(1.0 + x)。

### logb
```c
gentype logb(gentype x);
```

计算 x 的指数，即 log₂|x| 的整数部分。

### 3.19.5. 指数函数

### exp
```c
gentype exp(gentype x);
```

计算 x 的以 e 为底的指数。

### exp2
```c
gentype exp2(gentype x);
```

以 2 为底的指数函数。

### exp10
```c
gentype exp10(gentype x);
```

以 10 为底的指数函数。

### expm1
```c
gentype expm1(gentype x);
```

计算 e^x - 1.0。

### ldexp
```c
gentype ldexp(gentype x, intn k);
```

将 x 乘以 2 的 k 次幂。

### 3.19.6. 浮点函数

### ceil
```c
gentype ceil(gentype x);
```

使用向正无穷舍入模式舍入到整数值。

### copysign
```c
gentype copysign(gentype x, gentype y);
```

返回 x，并将其符号改为与 y 的符号相同。

### floor
```c
gentype floor(gentype x);
```

使用向负无穷舍入模式舍入到整数值。

### fma
```c
gentype fma(gentype a, gentype b, gentype c);
```

返回 c 与 a 和 b 的无限精确乘积之和的正确舍入的浮点表示。中间乘积不得发生舍入。边界情况行为遵循 IEEE 754-2008 标准。

### fmod
```c
gentype fmod(gentype x, gentype y);
```

取模。返回 x - y * trunc(x/y)。

### fract
```c
gentype fract(gentype x, gentype *iptr);
```

返回 fmin(x - floor(x), 0x1.ffffeep-1f)。

floor(x) 通过 iptr 返回。

### frexp
```c
gentype frexp(gentype x, int *exp);
```

从 x 中提取尾数和指数。对于每个分量，返回的尾数是一个大小在区间 [1/2, 1) 内的值或 0。x 的每个分量等于返回的尾数 * 2^expo。

### modf
```c
gentype modf(gentype x, gentype *iptr);
```

分解一个浮点数。modf 函数将参数 x 分解为整数部分和小数部分，每部分都与参数具有相同的符号。它将整数部分存储在 iptr 指向的对象中。

### nan
```c
float nan(uint nancode);
double nan(ulong nancode);
half nan(ushort nancode);
```

返回一个静默 NaN。nancode 可以放置在结果 NaN 的尾数中。

### nextafter
```c
gentype nextafter(gentype x, gentype y);
```

计算沿 y 方向在 x 之后的下一个可表示的单精度浮点值。因此，如果 y 小于 x，nextafter() 返回小于 x 的最大可表示浮点数。

### remainder
```c
gentype remainder(gentype x, gentype y);
```

计算值 r，使得 r = x - n*y，其中 n 是最接近 x/y 精确值的整数。如果最接近 x/y 的整数有两个，n 应为偶数。如果 r 为零，则赋予与 x 相同的符号。

### remquo
```c
gentype remquo(gentype x, gentype y, intn *quo);
```

remquo 函数计算值 r，使得 r = x - k*y，其中 k 是最接近 x/y 精确值的整数。如果最接近 x/y 的整数有两个，k 应为偶数。如果 r 为零，则赋予与 x 相同的符号。这与 remainder 函数返回的值相同。remquo 还至少计算 x/y 的整数商的低七位，并赋予该值与 x/y 相同的符号。它将该带符号值存储在 quo 指向的对象中。

### rint
```c
gentype rint(gentype x);
```

以浮点格式舍入到整数值（使用舍入到最近偶数舍入模式）。有关舍入模式的描述，请参阅舍入模式部分。

### round
```c
gentype round(gentype x);
```

返回最接近 x 的整数值，对于恰好位于中间的情况，远离零舍入，而不考虑当前舍入方向。





### 3.19.7. 比较函数

### trunc

```c
gentype trunc(gentype x);
```

使用舍入到零的舍入模式舍入为整数值。

### fdim

```c
gentype fdim(gentype x, gentype y);
```

若 $x > y$，则为 $x - y$；若 $x$ 小于或等于 $y$，则为 $+0$。

### fmax

```c
gentype fmax(gentype x, gentype y);
```

若 $x < y$ 则返回 $y$，否则返回 $x$。若其中一个参数是 NaN，`fmax()` 返回另一个参数。若两个参数都是 NaN，`fmax()` 返回一个 NaN。

### fmin [21]

```c
gentype fmin(gentype x, gentype y);
```

若 $y < x$ 则返回 $y$，否则返回 $x$。若其中一个参数是 NaN，`fmin()` 返回另一个参数。若两个参数都是 NaN，`fmin()` 返回一个 NaN。

#### fmod

```c
gentype fmod(gentype x, gentype y);
```

取模。返回 $x - y * trunc(x/y)$。

### maxmag

```c
gentype maxmag(gentype x, gentype y);
```

若 $|x| > |y|$ 则返回 $x$，若 $|y| > |x|$ 则返回 $y$，否则返回 `fmax(x, y)`。

### 3.19.8. 其他函数

### minmag

```c
gentype minmag(gentype x, gentype y);
```

若 |x| < |y| 则返回 x，若 |y| < |x| 则返回 y，否则返回 fmin(x, y)。

### erfc

```c
gentype erfc(gentype x);
```

互补误差函数。

### erf

```c
gentype erf(gentype x);
```

在对[正态分布](normal distribution)进行积分时遇到的误差函数。

### fabs

```c
gentype fabs(gentype x);
```

计算浮点数的绝对值。

### hypot

```c
gentype hypot(gentype x, gentype y);
```

计算 x^2 + y^2 的平方根值，且不产生过度的上溢或下溢。

### mad

```c
gentype mad(gentype a, gentype b, gentype c);
```

mad 计算 a * b + c。在嵌入式配置文件中，该函数可能以降低的精度计算 a * b + c。它既可以作为正确舍入的 fma 实现，也可以作为先乘法后加法实现，两者都是正确舍入的。在某些硬件上，mad 指令可能比展开计算 a * b + c 提供更好的性能。[22]

### tgamma

```cpp
gentype tgamma(gentype x);
```

计算伽马函数。

### 3.19.9. 原生函数

本节描述以下函数：

-   前面各节中定义在 `cl::native_math` 命名空间中的一部分函数。这些函数可能映射到一个或多个原生设备指令，与 *三角函数*、*对数函数*、*指数函数*、*浮点函数*、*比较函数* 和 *其他函数* 各节中描述的相应函数（不带 `native_math` 命名空间）相比，通常具有更好的性能。这些函数的精度（在某些情况下还包括输入范围）由实现定义。
-   用于以下基本运算的原生函数：除法和倒数。
-   对于原生函数，对非规格化值的支持由实现定义。

### native_math::cos

```cpp
floatn native_math::cos(floatn x);
```

在由实现定义的取值范围内计算余弦，其中 *x* 是以弧度表示的角度。最大误差由实现定义。

### native_math::divide

```cpp
floatn native_math::divide(floatn x, floatn y);
```

在由实现定义的取值范围内计算 *x* / *y*。最大误差由实现定义。

### native_math::exp

```cpp
floatn native_math::exp(floatn x);
```

在由实现定义的取值范围内计算 *x* 以 *e* 为底的指数。最大误差由实现定义。

### native_math::exp2

```cpp
floatn native_math::exp2(floatn x);
```

在由实现定义的取值范围内计算 x 以 2 为底的指数。最大误差由实现定义。

### native_math::exp10

```cpp
floatn native_math::exp10(floatn x);
```

在由实现定义的取值范围内计算 x 以 10 为底的指数。最大误差由实现定义。

### native_math::log

```cpp
floatn native_math::log(floatn x);
```

在由实现定义的取值范围内计算自然对数。最大误差由实现定义。

### native_math::log2

```cpp
floatn native_math::log2(floatn x);
```

在由实现定义的取值范围内计算以 2 为底的对数。最大误差由实现定义。

### native_math::log10

```cpp
floatn native_math::log10(floatn x);
```

在由实现定义的取值范围内计算以 10 为底的对数。最大误差由实现定义。

### native_math::powr

```cpp
floatn native_math::powr(floatn x, floatn y);
```

计算 x 的 y 次幂，其中 x >= 0。x 和 y 的范围由实现定义。最大误差由实现定义。

### native_math::recip

```cpp
floatn native_math::recip(floatn x);
```

在由实现定义的取值范围内计算倒数。最大误差由实现定义。

### native_math::rsqrt

```cpp
floatn native_math::rsqrt(floatn x);
```

在由实现定义的取值范围内计算平方根的倒数。最大误差由实现定义。

### native_math::sin

```cpp
floatn native_math::sin(floatn x);
```

在由实现定义的取值范围内计算正弦，其中 $x$ 是以弧度表示的角度。最大误差由实现定义。

### native_math::sqrt

```cpp
floatn native_math::sqrt(floatn x);
```

在由实现定义的取值范围内计算平方根。最大误差由实现定义。

### native_math::tan

```cpp
floatn native_math::tan(floatn x);
```

在由实现定义的取值范围内计算正切，其中 $x$ 是以弧度表示的角度。最大误差由实现定义。

### 3.19.10. 半精度函数

本节描述以下函数：

-   前面各节中定义在 `cl::half_math` 命名空间中的一部分函数。这些函数以至少 10 位的精度实现，即 ULP 值 <= 8192 ulp。
-   用于以下基本运算的半精度函数：除法和倒数。
-   对于 `half_math::` 函数，对非规格化值的支持是可选的。即使 `-cl-denorms-are-zero` 未生效，`half_math::` 函数也可能返回 *舍入至零模式下的边界情况行为* 一节所允许的任何结果。

### half_math::cos

```cpp
floatn half_math::cos(floatn x);
```

计算余弦。x 是以弧度表示的角度，其取值必须在 -2¹⁶ ... +2¹⁶ 范围内。

### half_math::divide

```cpp
floatn half_math::divide(floatn x, floatn y);
```

计算 x / y。

### half_math::exp

```cpp
floatn half_math::exp(floatn x);
```

计算 x 以 e 为底的指数。

### half_math::exp2

```cpp
floatn half_math::exp2(floatn x);
```

计算 x 以 2 为底的指数。

### half_math::exp10

```cpp
floatn half_math::exp10(floatn x);
```

计算 x 以 10 为底的指数。

### half_math::log

```cpp
floatn half_math::log(floatn x);
```

计算自然对数。

### half_math::log2

```cpp
floatn half_math::log2(floatn x);
```

计算以 2 为底的对数。

### half_math::log10

```cpp
floatn half_math::log10(floatn x);
```

计算以 10 为底的对数。

### half_math::powr

```cpp
floatn half_math::powr(floatn x, floatn y);
```

计算 $x$ 的 $y$ 次幂，其中 $x$ 为 $>= 0$。

### half_math::recip

```cpp
floatn half_math::recip(floatn x);
```

计算倒数。

### half_math::rsqrt

```cpp
floatn half_math::rsqrt(floatn x);
```

计算平方根的倒数。

### half_math::sin

```cpp
floatn half_math::sin(floatn x);
```

计算正弦。$x$ 是以弧度表示的角度，其取值必须在 $-2^{16}$ … $+2^{16}$ 范围内。

### half_math::sqrt

```cpp
floatn half_math::sqrt(floatn x);
```

计算平方根。

### half_math::tan

```cpp
floatn half_math::tan(floatn x);
```

计算正切。$x$ 是以弧度表示的角度，其取值必须在 $-2^{16}$ … $+2^{16}$ 范围内。




#### 3.19.11. 浮点预处理器

FP_CONTRACT 预处理器可用于允许（如果状态为 on）或禁止（如果状态为 off）实现对表达式进行收缩。每个预处理器可以出现在外部声明之外，或者出现在复合语句内部所有显式声明和语句之前。当预处理器位于外部声明之外时，它从出现处开始生效，直到遇到另一个 FP_CONTRACT 预处理器，或者直到翻译单元结束。当预处理器位于复合语句内部时，它从出现处开始生效，直到遇到另一个 FP_CONTRACT 预处理器（包括在嵌套复合语句中），或者直到复合语句结束；在复合语句结束时，预处理器的状态会恢复到复合语句之前的状态。如果此预处理器在任何其他上下文中使用，则行为是未定义的。

用于设置 FP_CONTRACT 的预处理器定义为：

```c
#pragma OPENCL FP_CONTRACT on-off-switch
                    // on-off-switch 可以是以下之一：ON, OFF 或 DEFAULT。
```

DEFAULT 的值为 ON。

### 3.20. 整型函数

本节描述了 OpenCL C++ 库中接受标量或向量参数的整型函数。整型函数的向量版本按分量进行操作。描述始终针对每个分量。

这里的 gentype 匹配：char, uchar, short, ushort, int, uint, long 和 ulong。

### 3.20.1. 头文件 <opencl_integer> 概要

```c
namespace cl
{
//位运算函数
gentype clz(gentype x);
gentype ctz(gentype x);
gentype popcount(gentype x);
gentype rotate(gentype v, gentype i);

shortn upsample(charn hi, uchar lo);
ushortn upsample(ucharn hi, uchar lo);
intn upsample(shortn hi, ushortn lo);
uintn upsample(ushortn hi, ushortn lo);
longn upsample(intn hi, uintn lo);
ulongn upsample(uintn hi, uintn lo);

//数值函数
ugentype abs(gentype x);
ugentype abs_diff(gentype x, gentype y);
gentype add_sat(gentype x, gentype y);
gentype hadd(gentype x, gentype y);
gentype rhadd(gentype x, gentype y);
gentype clamp(gentype x, gentype minval, gentype maxval);
gentype clamp(gentype x, sgentype minval, sgentype maxval);
gentype mad_hi(gentype a, gentype b, gentype c);
gentype mad_sat(gentype a, gentype b, gentype c);
gentype max(gentype x, gentype y);
gentype max(gentype x, sgentype y);
gentype min(gentype x, gentype y);
gentype min(gentype x, sgentype y);
gentype mul_hi(gentype x, gentype y);
gentype sub_sat(gentype x, gentype y);

//24位函数
intn mad24(intn x, intn y, intn z);
uintn mad24(uintn x, uintn y, uintn z);
intn mul24(intn x, intn y);
uintn mul24(uintn x, uintn y);

}
```

### 3.20.2. 位运算

#### clz

```c
gentype clz(gentype x);
```

返回 x 中前导 0 位的数量，从最高有效位位置开始计数。如果 x 为 0，则返回 x 的类型大小（以位为单位）；如果 x 是向量，则返回 x 的分量类型大小（以位为单位）。

#### ctz

```c
gentype ctz(gentype x);
```

返回 $x$ 中尾部 0 位的计数。如果 $x$ 为 0，则返回 $x$ 的类型大小（以位为单位）；如果 $x$ 是向量，则返回 $x$ 的分量类型大小（以位为单位）。

#### rotate

```c
gentype rotate(gentype v, gentype i);
```

对于 $v$ 中的每个元素，位将根据 $i$ 中对应元素指定的位数向左移位（遵循*表达式*章节中描述的常规移位取模规则）。从元素左侧移出的位将从右侧移回。

#### upsample

```c
shortn upsample(charn hi, uchar lo);
ushortn upsample(ucharn hi, uchar lo);
intn upsample(shortn hi, ushortn lo);
uintn upsample(ushortn hi, ushortn lo);
longn upsample(intn hi, uintn lo);
ulongn upsample(uintn hi, uintn lo);
```

```c
result[i] = ((short)hi[i] << 8) | lo[i]
result[i] = ((ushort)hi[i] << 8) | lo[i]
result[i] = ((int)hi[i] << 16) | lo[i]
result[i] = ((uint)hi[i] << 16) | lo[i]
result[i] = ((long)hi[i] << 32) | lo[i]
result[i] = ((ulong)hi[i] << 32) | lo[i]
```

#### popcount

```c
gentype popcount(gentype x);
```

返回 $x$ 中非零位的数量。

### 3.20.3. 数值函数

#### abs

```c
ugentype abs(gentype x);
```

返回 $|x|$。

#### abs_diff

```c
ugentype abs_diff(gentype x, gentype y);
```

返回 $|x - y|$，且不发生模溢出。

#### add_sat

```c
gentype add_sat(gentype x, gentype y);
```

返回 $x + y$ 并对结果进行饱和处理。

#### hadd

```c
gentype hadd(gentype x, gentype y);
```

返回 $(x + y) >> 1$。中间和不会发生模溢出。

#### rhadd

rhadd [23]：

```c
gentype rhadd(gentype x, gentype y);
```

返回 $(x + y + 1) >> 1$。中间和不会发生模溢出。

#### clamp

```c
gentype clamp(gentype x, gentype minval, gentype maxval);
gentype clamp(gentype x, sgentype minval, sgentype maxval);
```

返回 $min(max(x, minval), maxval)$。

如果 $minval > maxval$，结果未定义。

#### mad_hi

```c
gentype mad_hi(gentype a, gentype b, gentype c);
```

返回 mul_hi(a, b) + c。

#### mad_sat

```c
gentype mad_sat(gentype a, gentype b, gentype c);
```

返回 a * b + c 并对结果进行饱和处理。

#### max

```c
gentype max(gentype x, gentype y);
gentype max(gentype x, sgentype y);
```

如果 x < y，则返回 y，否则返回 x。

#### min

```c
gentype min(gentype x, gentype y);
gentype min(gentype x, sgentype y);
```

如果 y < x，则返回 y，否则返回 x。

#### mul_hi

```c
gentype mul_hi(gentype x, gentype y);
```

计算 x * y 并返回 x 和 y 乘积的高半部分。

#### sub_sat

```c
gentype sub_sat(gentype x, gentype y);
```

返回 x - y 并对结果进行饱和处理。

### 3.20.4. 24位操作

本节描述了可用于优化内核性能的高速整型函数。

#### mad24

```c
intn mad24(intn x, intn y, intn z);
uintn mad24(uintn x, uintn y, uintn z);
```

将两个 24 位整数值 *x* 和 *y* 相乘，并将 32 位整型结果加到 32 位整型 *z* 上。参考 `mul24` 的定义以了解 24 位整型乘法是如何执行的。

```c
intn mul24(intn x, intn y);
uintn mul24(uintn x, uintn y);
```

将两个 24 位整数值 *x* 和 *y* 相乘。*x* 和 *y* 是 32 位整数，但仅使用低 24 位来执行乘法。仅当 *x* 和 *y* 是有符号整数且值在 [-2^23, 2^23-1] 范围内，或者 *x* 和 *y* 是无符号整数且值在 [0, 2^24-1] 范围内时，才应使用 `mul24`。如果 *x* 和 *y* 不在此范围内，则乘法结果由实现定义。

### 3.21. 关系函数

关系和相等运算符（`<`、`<=`、`>`、`>=`、`!=`、`==`）可与标量和向量内置类型一起使用，并分别产生标量或向量布尔结果，具体描述见*表达式*章节。

这里的 *gentype* 匹配：`charn`、`ucharn`、`shortn`、`ushortn`、`intn`、`uintn`、`longn`、`ulongn`、`halfn` [4]、`floatn` 和 `doublen` [18]。

关系函数 `isequal`、`isgreater`、`isgreaterequal`、`isless`、`islessequal` 和 `islessgreater` 在任一参数不是数字（NaN）时始终返回 `false`。如果任一或两个参数不是数字（NaN），`isnotequal` 返回 `true`。

### 3.21.1. 头文件 <opencl_relational> 概要

```c
namespace cl
{
#ifdef cl_khr_fp16
booln isequal( halfn x, halfn y);
booln isnotequal( halfn x, halfn y);
booln isgreater( halfn x, halfn y);
booln isgreaterequal( halfn x, halfn y);
booln isless( halfn x, halfn y);
booln islessequal( halfn x, halfn y);
booln islessgreater( halfn x, halfn y);
booln isordered( halfn x, halfn y);
booln isunordered( halfn x, halfn y);
booln isfinite( halfn t);
booln isinf( halfn t);
booln isnan( halfn t);
booln isnormal( halfn t);
bool signbit(halfn t);

#endif

#ifdef cl_khr_fp64
bool isequal(double x, double y);
bool isnotequal(double x, double y);
bool isgreater(double x, double y);
bool isgreaterequal(double x, double y);
bool isless(double x, double y);
bool islessequal(double x, double y);
bool islessgreater(double x, double y);
bool isordered(double x, double y);
bool isunordered(double x, double y);
bool isfinite(double t);
bool isinf(double t);
bool isnan(double t);
bool isnormal(double t);
bool signbit(double t);

#endif //cl_khr_fp64

bool isequal(floatn x, floatn y);
bool isnotequal(floatn x, floatn y);
bool isgreater(floatn x, floatn y);
bool isgreaterequal(floatn x, floatn y);
bool isless(floatn x, floatn y);
bool islessequal(floatn x, floatn y);
bool islessgreater(floatn x, floatn y);
bool isordered(floatn x, floatn y);
bool isunordered(floatn x, floatn y);
bool isfinite(floatn t);
bool isinf(floatn t);
bool isnan(floatn t);
bool isnormal(floatn t);
bool signbit(floatn t);

bool any(booln t);
bool all(booln t);

gentype bitselect(gentype a, gentype b, gentype c);
gentype select(gentype a, gentype b, booln c);

}
```

#### 3.21.2. 比较操作

##### isequal





```c
bool isequal(gentype x, gentype y);
```

返回 x == y 的逐分量比较结果。

#### isnotequal

```c
bool isnotequal(gentype x, gentype y);
```

返回 x != y 的逐分量比较结果。

#### isgreater

```c
bool isgreater(gentype x, gentype y);
```

返回 x > y 的逐分量比较结果。

#### isgreaterequal

```c
bool isgreaterequal(gentype x, gentype y);
```

返回 x >= y 的逐分量比较结果。

#### isless

```c
bool isless(gentype x, gentype y);
```

返回 x < y 的逐分量比较结果。

#### islessequal

```c
bool islessequal(gentype x, gentype y);
```

返回 x <= y 的逐分量比较结果。

#### islessgreater

```c
bool islessgreater(gentype x, gentype y);
```

返回 (x < y) || (x > y) 的逐分量比较结果。

### 3.21.3. 测试操作

### isfinite

```c
bool isfinite(gentype t);
```

测试是否为有限值。

### isinf

```c
bool isinf(gentype t);
```

测试是否为无穷值（正无穷或负无穷）。

### isnan

```c
bool isnan(gentype t);
```

测试是否为 NaN。

### isnormal

```c
bool isnormal(gentype t);
```

测试是否为规格化数值。

### isordered

```c
bool isordered(gentype x, gentype y);
```

测试参数是否有序。`isordered()` 接受参数 `x` 和 `y`，并返回 `isequal(x, x) && isequal(y, y)` 的结果。

### isunordered

```c
bool isunordered(gentype x, gentype y);
```

测试参数是否无序。`isunordered()` 接受参数 `x` 和 `y`，如果 `x` 或 `y` 为 `NaN` 则返回 `true`，否则返回 `false`。

### signbit

```c
bool signbit(gentype t);
```

测试符号位。如果浮点数中的符号位被置位则返回 `true`，否则返回 `false`。

### any

```c
bool any(booln t);
```

如果 `t` 的任一分量为 `true`，则返回 `true`；否则返回 `false`。

### all

```c
bool all(booln t);
```

如果 `t` 的所有分量均为 `true`，则返回 `true`；否则返回 `false`。

### 3.21.4. 选择操作

### bitselect

```c
gentype bitselect(gentype a, gentype b, gentype c);
```

如果 `c` 的对应位为 `0`，则结果的每一位取 `a` 的对应位；否则取 `b` 的对应位。

### select

```c
gentype select(gentype a, gentype b, booln c);
```

对于向量类型的每个分量，

`result[i] = c[i] ? b[i] : a[i].`

对于标量类型，`result = c ? b : a`。

`booln` 的元素个数必须与 `gentype` 相同。

### 3.22. 向量数据加载与存储函数

本节描述的函数允许用户通过指向内存的指针读写向量类型。如果读取或写入的地址未按下列小节所述正确对齐，则这些函数的结果是未定义的。

此处 `gentype` 匹配：`char`、`uchar`、`short`、`ushort`、`int`、`uint`、`long`、`ulong`、`halfn` [4]、`floatn` 和 doubleN [18]。

### 3.22.1. 头文件 `<opcl_vector_load_store>` 概要

```cpp
namespace cl
{
//basic load & store
template <size_t N, class T>
make_vector_t<T, N> vload(size_t offset, const T* p);

template <size_t N, class T>
make_vector_t<T, N> vload(size_t offset, const constant_ptr<T>* p);

template <class T>
void vstore(T data, size_t offset, vector_element_t<T>* p);

//half load & store
template <size_t N>
make_vector_t<float, N> vload_half(size_t offset, const half* p);

template <size_t N>
make_vector_t<float, N> vload_half(size_t offset, const constant_ptr<half>* p);

template <rounding_mode rmode = rounding_mode::rte, class T>
void vstore_half(T data, size_t offset, half* p);

//half array load & store
template <size_t N>
make_vector_t<float, N> vloada_half(size_t offset, const half* p);

template <size_t N>
make_vector_t<float, N> vloada_half(size_t offset, const constant_ptr<half>* p);

template <rounding_mode rmode = rounding_mode::rte, class T>
void vstorea_half(T data, size_t offset, half* p);
}
```

### 3.22.2. 基本加载与存储

### vload

```cpp
template <size_t N, class T>
make_vector_t<T, N> vload(size_t offset, const T* p);

template <size_t N, class T>
make_vector_t<T, N> vload(size_t offset, const constant_ptr<T>* p);
```

返回从地址 (p + (offset * n)) 读取的 sizeof(make_vector_t<T, N>) 字节数据。

要求：

- 如果 T 为 char 或 uchar，则按 (p+(offset*n)) 计算得到的地址必须 8 位对齐；如果 T 为 short、ushort 或 half [4]，则必须 16 位对齐；如果 T 为 int、uint 或 float，则必须 32 位对齐；如果 T 为 long、ulong 或 double [18]，则必须 64 位对齐。
- vload 函数仅在 n = 2、3、4、8、16 时有定义。
- half 版本仅在支持 cl_khr_fp16 扩展时有定义。
- double 版本仅在支持双精度时有定义。

### vstore

```cpp
template <class T>
void vstore(T data, size_t offset, vector_element_t<T>* p);
```

将 data 给出的 sizeof(T) 字节写入地址 (p+(offset*n))。

要求：

- 如果 T 为 char 或 uchar，则按 (p+(offset*n)) 计算得到的地址必须 8 位对齐；如果 T 为 short、ushort 或 half [4]，则必须 16 位对齐；如果 T 为 int、uint 或 float，则必须 32 位对齐；如果 T 为 long、ulong 或 double [18]，则必须 64 位对齐。
- vstore 函数仅在 n = 2、3、4、8、16 时有定义。
- half 版本仅在支持 cl_khr_fp16 扩展时有定义。
- double 版本仅在支持双精度时有定义。

### 3.22.3. half 的 vload 与 vstore

### vload_half

```cpp
template <size_t N>
make_vector_t<float, N> vload_half(size_t offset, const half* p);

template <size_t N>
make_vector_t<float, N> vload_half(size_t offset, const constant_ptr<half>* p);
```

从地址 (p+(offset*n)) 读取 sizeof(halfn) 字节数据。读取的数据被解释为 halfn 值。读取的 halfn 值被转换为 float 值，并返回该 floatn 值。

要求：

- 按 (p+(offset*n)) 计算得到的读取地址必须 16 位对齐。
- vload_half 函数仅在 n = 1、2、3、4、8、16 时有定义。

### vstore_half

```cpp
template <rounding_mode rmode = rounding_mode::rte, class T>
void vstore_half(T data, size_t offset, half* p);
```

首先使用适当的舍入模式将 `data` 给出的 `T` 值转换为 `halfn` 值。然后将 `half` 值写入按 `(p+offset)` 计算得到的地址。

要求：

- 按 `(p+offset)` 计算得到的地址必须 16 位对齐。
- `T` 可以为 `float` 或 `double` [18]。
- `double` 版本仅在支持双精度时有定义。
- `vstore_half` 函数仅在 `n = 1, 2, 3, 4, 8, 16` 时有定义。

### 3.22.4. half 数组的 vload 与 vstore

### vloada_half

```cpp
template <size_t N>
make_vector_t<float, N> vloada_half(size_t offset, const half* p);

template <size_t N>
make_vector_t<float, N> vloada_half(size_t offset, const constant_ptr<half>* p);
```

对于 `N = 2, 4, 8 and 16`，从地址 `(p+(offset*n))` 读取 `sizeof(halfn)` 字节数据。读取的数据被解释为 `halfn` 值。读取的 `halfn` 值被转换为 `floatn` 值，并返回该 `floatn` 值。

要求：

- 按 `(p+(offset*n))` 计算得到的地址必须按 `sizeof(halfn)` 字节对齐。
- 对于 `n = 3`，`vloada_half` 从地址 `(p+(offset*4))` 读取一个 `half3` 并返回一个 `float3`。按 `(p+(offset*4))` 计算得到的地址必须按 `sizeof(half)*4` 字节对齐。
- `vloada_half` 函数仅在 `N = 2, 3, 4, 8, 16` 时有定义。

### vstorea_half

```cpp
template <rounding_mode rmode = rounding_mode::rte, class T>
void vstorea_half(T data, size_t offset, half* p);
```

使用适当的舍入模式将 `T` 值转换为 `halfn` 值。对于 `n = 2, 4, 8 or 16`，将 `halfn` 值写入按 `(p+(offset*n))` 计算得到的地址。对于 `n = 3`，将 `half3` 值写入按 `(p+(offset*4))` 计算得到的地址。按 `(p+(offset*4))` 计算得到的地址必须按 `sizeof(half)*4` 字节对齐。




### 要求：

-   计算为 `(p+(offset* n))` 的地址必须按 `sizeof(halfn)` 字节对齐。
-   对于 n = 3，计算为 `(p+(offset*4))` 的地址必须按 `sizeof(half)*4` 字节对齐。
-   `T` 可以是 `float` 或 `double` [18]。
-   仅当支持双精度时，才定义 `double` 版本。
-   `vstorea_half` 函数仅针对 n = 2、3、4、8、16 定义。

### 3.23. printf

OpenCL C++ 编程语言实现了 `printf` [24] 函数。该函数定义在头文件 `<opencl_printf>` 中。

### 3.23.1. 头文件 `<opencl_printf>` 概要

```c
namespace cl
{
int printf(const char *format, ...);

}
```

### 3.23.2. printf 函数

**printf**

```c
int printf(const char *format, ...);
```

`printf` 内置函数将输出写入由实现定义的流（例如 stdout），其控制方式由 `format` 指向的字符串指定，该字符串规定后续参数如何转换为输出。如果格式对应的参数不足，则行为未定义。如果格式已耗尽但仍有参数剩余，则多余参数会被求值（始终如此），但除此之外会被忽略。当遇到格式字符串末尾时，`printf` 函数返回。

如果执行成功，`printf` 返回 0，否则返回 -1。

**限制：**

-   格式必须在编译时已知；否则将导致编译时错误。

**printf 输出同步**

当与特定内核调用关联的事件完成时，该内核调用执行的所有 `printf()` 调用的输出会被刷新到由实现定义的输出流中。对主机命令队列调用 `clFinish` 会将先前入队且已完成命令中 `printf` 的所有待处理输出刷新到由实现定义的输出流中。在多个工作项并发执行打印的情况下，不保证写入数据的顺序。例如，全局 id 为 (0,0,1) 的工作项的输出与全局 id 为 (0,0,4) 的工作项的输出交错出现是有效的，依此类推。

### printf 格式字符串

格式应为一个字符序列，并以其初始移位状态开始和结束。格式由零个或多个指令组成：普通字符（非 %），它们会原样复制到输出流；以及转换说明，每个转换说明都会获取零个或多个后续参数，若适用，则根据相应的转换说明符进行转换，然后将结果写入输出流。格式位于常量地址空间，并且必须在编译时可解析，即不能由正在执行的程序本身动态创建。

每个转换说明由字符 % 引入。在 % 之后，以下内容按顺序出现：

-   零个或多个标志（以任意顺序），用于修改转换说明的含义。
-   可选的最小字段宽度。如果转换后的值字符数少于字段宽度，则（默认）在左侧用空格填充到字段宽度（如果指定了后面描述的左调整标志，则在右侧填充）。字段宽度采用非负十进制整数的形式。[25]
-   可选的精度，用于指定 d、i、o、u、x 和 X 转换中出现的最少数字位数，a、A、e、E、f 和 F 转换中小数点字符后出现的数字位数，g 和 G 转换的最大有效数字位数，或 s 转换要写入的最大字节数。精度采用句点 (.) 后跟可选十进制整数的形式；如果只指定句点，则精度视为零。如果精度与任何其他转换说明符一起出现，则行为未定义。
-   可选的向量说明符。
-   长度修饰符，用于指定参数的大小。长度修饰符必须与向量说明符一起使用，并共同指定向量类型。禁止向量类型之间的隐式转换（按照隐式类型转换一节的规定）。如果未指定向量说明符，则长度修饰符是可选的。
-   转换说明符字符，用于指定要应用的转换类型。

标志字符及其含义如下：

-   `-`
    -   转换结果在字段内左对齐。（如果未指定此标志，则右对齐。）
-   `+`
    -   有符号转换的结果始终以加号或减号开头。（如果未指定此标志，则仅在转换负值时才以符号开头。）[26]

`space`

如果有符号转换的第一个字符不是符号，或者有符号转换未产生任何字符，则在结果前添加一个空格。如果 *space* 和 + 标志同时出现，则忽略 *space* 标志。

`#`

结果会被转换为“替代形式”。对于 *o* 转换，当且仅当必要时，它会增加精度，以强制结果的第一位数字为零（如果值和精度均为 0，则打印单个 0）。对于 *x*（或 *X*）转换，非零结果会添加前缀 **0x**（或 **0X**）。对于 *a*、*A*、*e*、*E*、*f*、*F*、*g* 和 *G* 转换，转换浮点数的结果始终包含小数点字符，即使其后没有数字。（通常，这些转换的结果中只有在小数点后跟数字时才出现小数点字符。）对于 *g* 和 *G* 转换，结果中的尾随零*不会*被移除。对于其他转换，行为未定义。

`0`

对于 *d*、*i*、*o*、*u*、*x*、*X*、*a*、*A*、*e*、*E*、*f*、*F*、*g* 和 *G* 转换，前导零（跟随任何符号或基数指示之后）用于填充到字段宽度，而不是执行空格填充，除非转换无穷大或 NaN。如果 *0* 和 - 标志同时出现，则忽略 *0* 标志。对于 *d*、*i*、*o*、*u*、*x* 和 *X* 转换，如果指定了精度，则忽略 *0* 标志。对于其他转换，行为未定义。

向量说明符及其含义如下：

`vn`

指定后续 *a*、*A*、*e*、*E*、*f*、*F*、*g*、*G*、*d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于向量参数，其中 *n* 是向量的大小，必须为 2、3、4、8 或 16。

向量值按以下一般形式显示：

*value1* , *value2* , ... , *valuen*

其中 , 是分隔符字符。该分隔符字符的值为逗号。

如果未使用向量说明符，则长度修饰符及其含义如下：

`hh`

指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 `char` 或 `uchar` 参数（该参数将已根据整数提升进行了提升，但其值在打印前应转换为 `char` 或 `uchar`）。

`h`

指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 `short` 或 `ushort` 参数（该参数将已根据整数提升进行了提升，但其值在打印前应转换为 `short` 或 `ushort`）。

`l` (ell)

指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 `long` 或 `ulong` 参数。*l* 修饰符由完整配置文件支持。对于嵌入式配置文件，仅当设备支持 64 位整数时，才支持 *l* 修饰符。

如果使用向量说明符，则长度修饰符及其含义如下：

`hh`

指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 *charn* 或 *ucharn* 参数（该参数不会被提升）。

`h`

指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 *shortn* 或 *ushortn* 参数（该参数不会被提升）；后续 *a*、*A*、*e*、*E*、*f*、*F*、*g* 或 *G* 转换说明符适用于 *halfn* 参数。

`hl`

此修饰符只能与向量说明符一起使用。指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 *intn* 或 *uintn* 参数；后续 *a*、*A*、*e*、*E*、*f*、*F*、*g* 或 *G* 转换说明符适用于 *floatn* 参数。

`l` (ell)

指定后续 *d*、*i*、*o*、*u*、*x* 或 *X* 转换说明符适用于 *longn* 或 *ulongn* 参数；后续 *a*、*A*、*e*、*E*、*f*、*F*、*g* 或 *G* 转换说明符适用于 *doublen* 参数。*l* 修饰符由完整配置文件支持。对于嵌入式配置文件，仅当设备支持 64 位整数或双精度浮点数时，才支持 *l* 修饰符。

如果向量说明符未与长度修饰符一起出现，则行为未定义。由向量说明符和长度修饰符描述的向量数据类型必须与参数的数据类型匹配；否则行为未定义。

如果长度修饰符与上文规定之外的任何转换说明符一起出现，则行为未定义。

转换说明符及其含义如下：

`d, i`

*intn*、*charn*、*shortn*、*intn* 或 *longn* 参数会被转换为带符号十进制数，样式为 [-]*dddd*。精度指定出现的最少数字位数；如果待转换的值可以用更少的位数表示，则用前导零扩展。默认精度为 1。以零精度转换零值的结果是不产生任何字符。

`o, u, x, X`

*uint*、*uchar*、*ushort*、*uintn* 或 *ulongn* 参数会被转换为无符号八进制（*o*）、无符号十进制（*u*）或无符号十六进制表示法（*x* 或 *X*），样式为 *dddd*；*x* 转换使用字母 *abcdef*，*X* 转换使用字母 *ABCDEF*。精度指定出现的最少数字位数；如果待转换的值可以用更少的位数表示，则用前导零扩展。默认精度为 1。以零精度转换零值的结果是不产生任何字符。

`f, F`



#### e, E

表示浮点数的 `double`、`halfn`、`floatn` 或 `doublen` 参数按 `[-]d.ddde±dd` 形式转换，其中小数点字符前有一位数字（如果参数非零，则该数字非零），小数点后的数字位数等于精度；如果省略精度，则取为 6；如果精度为零且未指定 `#` 标志，则不出现小数点字符。该值会舍入到适当的位数。`E` 转换说明符产生的数字使用 `E` 而非 `e` 来引入指数。指数始终至少包含两位数字，并且仅包含表示指数所需的更多位数。如果值为零，指数为零。表示无穷大或 NaN 的 `double`、`halfn`、`floatn` 或 `doublen` 参数按 `f` 或 `F` 转换说明符的形式转换。

#### g, G

表示浮点数的 `double`、`halfn`、`floatn` 或 `doublen` 参数根据被转换的值和精度，按 `f` 或 `e` 形式转换（对于 `G` 转换说明符，则按 `F` 或 `E` 形式转换）。令 `P` 等于精度（如果非零），如果省略精度则为 6，如果精度为零则为 1。那么，如果采用 `E` 形式的转换其指数为 `X`：

-   如果 `P > X ≥ −4`，则采用 `f`（或 `F`）形式转换，精度为 `P - (X + 1)`。
-   否则，采用 `e`（或 `E`）形式转换，精度为 `P - 1`。

最后，除非使用 `#` 标志，否则会移除结果小数部分中的任何尾随零，并且如果不再剩余小数部分，则移除小数点字符。表示无穷大或 NaN 的 `double`、`halfn`、`floatn` 或 `doublen` 参数按 `f` 或 `F` 转换说明符的形式转换。

#### a, A

表示浮点数的 `double`、`halfn`、`floatn` 或 `doublen` 参数按 `[-]0xh.hhhhp±d` 形式转换，其中小数点字符前有一位十六进制数字（如果参数是规格化浮点数，则该数字非零，否则未指定）[28]，小数点后的十六进制数字位数等于精度；如果省略精度，则精度足以精确表示该值；如果精度为零且未指定 `#` 标志，则不出现小数点字符。`a` 转换使用字母 `abcdef`，`A` 转换使用字母 `ABCDEF`。`A` 转换说明符产生的数字使用 `X` 和 `P` 而非 `x` 和 `p`。指数始终至少包含一位数字，并且仅包含表示 2 的十进制指数所需的更多位数。如果值为零，指数为零。表示无穷大或 NaN 的 `double`、`halfn`、`floatn` 或 `doublen` 参数按 *f* 或 *F* 转换说明符的形式转换。

![](img/58e15be74d9c174808180b4b3ad6637d_216_0.png)

> 仅当支持 `double` 数据类型时，转换说明符 *e、E、g、G、a、A* 才会将标量类型的 `float` 或 `half` 参数转换为 `double`。如果不支持 `double` 数据类型，该参数将是 `float` 而非 `double`，并且 `half` 类型将被转换为 `float`。

*c*

`int` 参数被转换为 `uchar`，并写出结果字符。

*s*

该参数应为字符串字面量。[29] 从字符串字面量数组中写出字符，直到（但不包括）结尾空字符。如果指定了精度，则写入的字节数不超过该值。如果未指定精度或精度大于数组大小，则该数组应包含空字符。

*p*

该参数应为指向 `void` 的指针。该指针可以引用全局、常量、本地、私有或通用地址空间中的内存区域。指针的值以由实现定义的方式转换为一系列可打印字符。

%

写出一个 % 字符。不转换任何参数。完整的转换说明应为 %%。

如果转换说明无效，则行为未定义。如果任何参数对于相应的转换说明不是正确的类型，则行为未定义。

在任何情况下，不存在或较小的字段宽度都不会导致字段被截断；如果转换结果宽于字段宽度，则字段会扩展以容纳转换结果。

对于 *a* 和 *A* 转换，该值会按给定精度正确舍入为十六进制浮点数。

```C
float4  f = float4(1.0f, 2.0f, 3.0f, 4.0f);
uchar4 uc = uchar4(0xFA, 0xFB, 0xFC, 0xFD);

printf("f4 = %.2v4hl\n", f);
printf("uc = %#v4hhx\n", uc);
```

上述两个 `printf` 调用打印以下内容：

```
f4 = 1.00,2.00,3.00,4.00
uc = 0xfa,0xfb,0xfc,0xfd
```

下面给出了 `printf` 用于转换说明符 `s` 的几个有效用例示例。参数值必须是指向字符串字面量的指针。

```C
#include <opencl_printf>

kernel void my_kernel( ... )
{
    cl::printf("%s\n", "this is a test string\n");
}
```

下面给出了 `printf` 用于转换说明符 `s` 的几个无效用例示例：

```C
#include <opencl_printf>

kernel void my_kernel(char *s, ... )
{
    cl::printf("%s\n", s);
}
```

下面给出了几个无效用例示例，其中由向量说明符和长度修饰符给出的数据类型与参数类型不匹配：

```C
#include <opencl_printf>
using namespace cl;

kernel void my_kernel( ... )
{
    uint2 ui = uint2(0x12345678, 0x87654321);
    printf("unsigned short value = (%v2hx)\n", ui);
    printf("unsigned char value = (%v2hxx)\n", ui);
}
```

### 3.23.3. OpenCL C++ 与 C++14 `printf` 的差异

-   OpenCL C++ 不支持后接 `c` 转换说明符或 `s` 转换说明符的 `l` 修饰符。
-   OpenCL C++ 不支持 `ll`、`j`、`z`、`t` 和 `L` 长度修饰符，但予以保留。
-   OpenCL C++ 不支持 `n` 转换说明符，但予以保留。
-   OpenCL C++ 增加了可选的 `vn` 向量说明符，以支持打印向量类型。
-   仅当支持 `double` 数据类型时，转换说明符 `f`、`F`、`e`、`E`、`g`、`G`、`a`、`A` 才将 `float` 参数转换为 `double`。请参阅表 4.3 中 `CL_DEVICE_DOUBLE_FP_CONFIG` 的描述。如果不支持 `double` 数据类型，该参数将是 `float` 而非 `double`。
-   对于嵌入式配置文件，仅当支持 64 位整数时，才支持 `l` 长度修饰符。

-   在 OpenCL C++ 中，如果 `printf` 执行成功则返回 0，否则返回 -1；而在 C++14 中，`printf` 返回打印的字符数，或者在发生输出或编码错误时返回负值。

-   在 OpenCL C++ 中，转换说明符 `s` 只能用于字符串字面量参数。

### 3.24. 原子操作库

OpenCL C++ 编程语言实现了 C++14 原子操作（参见 C++14 规范的*第 29 章*）和同步操作的一个子集。这些操作在使一个工作项中的赋值对另一个工作项可见方面起着特殊作用。请注意，本章仅给出原子操作库概要以及与 C++14 规范的差异。

### 3.24.1. 头文件 <opencl_atomic> 概要

```cpp
namespace cl
{
enum memory_order;
enum memory_scope;

template<class T> struct atomic;
// specialization for scalar types T that satisfy cl::is_integral<T>
template<> struct atomic<integral>;
template<class T> struct atomic<T*>;

using atomic_int = atomic<int>;
using atomic_uint = atomic<unsigned int>;
#if defined(cl_khr_int64_base_atomics) && defined(cl_khr_int64_extended_atomics)
using atomic_long = atomic<long>;
using atomic_ulong = atomic<unsigned long>;
#endif
using atomic_float = atomic<float>;
#if defined(cl_khr_fp64) &&
    defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics)
using atomic_double = atomic<double>;
#endif
#if (defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics) &&
    __INTPTR_WIDTH__ == 64) ||
   __INTPTR_WIDTH__ == 32
using atomic_intptr_t = atomic<intptr_t>;
using atomic_uintptr_t = atomic<uintptr_t>;
#endif
#if (defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics) &&
    __SIZE_WIDTH__ == 64) ||
   __SIZE_WIDTH__ == 32
using atomic_size_t = atomic<size_t>;
```



```cpp
#endif
#if (defined(cl_khr_int64_base_atomics) &&
     defined(cl_khr_int64_extended_atomics) &&
     __PTRDIFF_WIDTH__ == 64) || \
    __PTRDIFF_WIDTH__ == 32
using atomic_ptrdiff_t = atomic<ptrdiff_t>;
#endif

// Please note that all operations taking memory_order as a parameter have,
// in addition to cpp14 specification, additional parameter for memory_scope
template <class T>
bool atomic_is_lock_free(const volatile atomic<T>*) noexcept;
template <class T>
bool atomic_is_lock_free(const atomic<T>*) noexcept;
template <class T>
void atomic_init(volatile atomic<T>*, T) noexcept;
template <class T>
void atomic_init(atomic<T>*, T) noexcept;
template <class T>
void atomic_store(volatile atomic<T>*, T) noexcept;
template <class T>
void atomic_store(atomic<T>*, T) noexcept;
template <class T>
void atomic_store_explicit(volatile atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
void atomic_store_explicit(atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_load(const volatile atomic<T>*) noexcept;
template <class T>
T atomic_load(const atomic<T>*) noexcept;
template <class T>
T atomic_load_explicit(const volatile atomic<T>*, memory_order,
                       memory_scope) noexcept;
template <class T>
T atomic_load_explicit(const atomic<T>*, memory_order, memory_scope) noexcept;
template <class T>
T atomic_exchange(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_exchange(atomic<T>*, T) noexcept;
template <class T>
T atomic_exchange_explicit(volatile atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_exchange_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak(volatile atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_weak(atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_strong(volatile atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_strong(atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(volatile atomic<T>*, T*, T,
                                            memory_order, memory_order,
                                            memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(atomic<T>*, T*, T, memory_order,
                                           memory_order, memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(volatile atomic<T>*, T*, T,
                                             memory_order, memory_order,
                                             memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(atomic<T>*, T*, T,
                                             memory_order, memory_order,
                                             memory_scope) noexcept;

// Please note that all operations taking memory_order as a parameter have
// additional overloads, in addition to cpp14 specification, taking both
// memory_order and memory_scope parameters.
template <class T>
T atomic_fetch_add(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_add(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_add_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_add_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_sub(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_sub(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_sub_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_sub_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_and(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_and(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_and_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_and_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_or(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_or(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_or_explicit(volatile atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_fetch_or_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_xor(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_xor(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_xor_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_xor_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
//OpenCL specific min/max atomics:
T atomic_fetch_min(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_min(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_min_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_min_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
T atomic_fetch_max(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_max(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_max_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_max_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
void atomic_store(atomic<T>* object, T value) noexcept;
template <class T>
void atomic_store(volatile atomic<T>* object, T value) noexcept;
template <class T>
void atomic_store_explicit(atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;
template <class T>
void atomic_store_explicit(volatile atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_load(atomic<T>* object) noexcept;
template <class T>
T atomic_load(volatile atomic<T>* object) noexcept;
template <class T>
T atomic_load_explicit(atomic<T>* object, memory_order, memory_scope) noexcept;
template <class T>
T atomic_load_explicit(volatile atomic<T>* object, memory_order,
                       memory_scope) noexcept;

template <class T>
T atomic_exchange(atomic<T>* object, T value) noexcept;
template <class T>
T atomic_exchange(volatile atomic<T>* object, T value) noexcept;
template <class T>
T atomic_exchange_explicit(atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_exchange_explicit(volatile atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;

template <class T>
bool atomic_compare_exchange_strong(atomic<T>* object, T* expected,
                                    T desired) noexcept;
template <class T>
bool atomic_compare_exchange_strong(volatile atomic<T>* object, T* expected,
                                    T desired) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(atomic<T>* object, T* expected,
                                             T desired, memory_order,
                                             memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(volatile atomic<T>* object,
                                             T* expected, T desired,
                                             memory_order,
                                             memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak(atomic<T>* object, T* expected,
                                  T desired) noexcept;
template <class T>
bool atomic_compare_exchange_weak(volatile atomic<T>* object, T* expected,
                                  T desired) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(atomic<T>* object, T* expected,
                                           T desired, memory_order,
                                           memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(volatile atomic<T>* object,
                                           T* expected, T desired,
                                           memory_order, memory_scope) noexcept;

template <class T>
T atomic_fetch_add(atomic<T>* object, T value) noexcept;
template <class T>
T atomic_fetch_add(volatile atomic<T>* object, T value) noexcept;
template <class T>
T atomic_fetch_add_explicit(atomic<T>* object, T value, memory_order,
```


```cpp
template <class T>
T* atomic_fetch_add(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_add(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_add_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_add_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_and(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_and(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_and_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_and_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_or(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_or(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_or_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_or_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_sub(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_sub(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_sub_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_sub_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_xor(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_xor(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_xor_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_xor_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
#endif

void atomic_fence(mem_fence flags, memory_order order,
memory_scope scope) noexcept;

#define ATOMIC_VAR_INIT(value) as described in cpp14 specification
[atomics.types.operations]

}
```

### 3.24.2. 顺序与作用域

```cpp
namespace cl
{
enum memory_order
{
 memory_order_relaxed,
 memory_order_acquire,
 memory_order_release,
 memory_order_acq_rel,
 memory_order_seq_cst
};

enum memory_scope
{
 memory_scope_all_svm_devices,
 memory_scope_device,
 memory_scope_work_group,
 memory_scope_sub_group,
 memory_scope_work_item
};
}
```

枚举 `memory_order` 在 C++14 规范的章节 [atomics.order] 中有描述。[7]

枚举类型 `memory_scope` 指定了由 `memory_order` 给出的内存排序约束是否适用于工作组中的工作项，或者是正在设备上执行的一个或多个内核的工作项，或者是跨设备（在共享虚拟内存的情况下）。其枚举常量如下：

- `memory_scope_work_item` [8]
- `memory_scope_sub_group`
- `memory_scope_work_group`
- `memory_scope_device`
- `memory_scope_all_svm_devices`

内存作用域仅应在对全局内存执行原子操作时使用。对本地内存的原子操作仅保证工作组内的内存排序，而不保证跨工作组的排序，因此会忽略 `memory_scope` 值。

对于细粒度系统 SVM，共享发生在主机内存中任意位置单个加载和存储的粒度上。内存一致性始终在同步点得到保证，但为了获得对一致性的更细粒度控制，可以使用 OpenCL 原子函数来确保一个执行单元对单个数据值的更新对其他执行单元可见。特别是，当主机线程需要对其与一个或多个 OpenCL 设备共享的内存的一致性进行细粒度控制时，它必须使用与 C++14 原子操作兼容的原子操作和栅栏操作 [9]。

### 3.24.3. 原子无锁属性

OpenCL C++ 要求所有原子类型都必须是无锁的。

### 3.24.4. 原子类型

```cpp
namespace cl
{

template <class T>
struct atomic
{
    bool is_lock_free() const volatile noexcept;
    bool is_lock_free() const noexcept;
    void store(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    void store(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
    T load(memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) const volatile noexcept;
    T load(memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) const noexcept;
    operator T() const volatile noexcept;
    operator T() const noexcept;
    T exchange(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    T exchange(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_weak(T&, T, memory_order,
                memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_weak(T&, T, memory_order,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_strong(T&, T, memory_order,
                memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_strong(T&, T, memory_order,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
```



```cpp
    bool compare_exchange_strong(T&, T, memory_order = memory_order_seq_cst,
                            memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_strong(T&, T, memory_order = memory_order_seq_cst,
                            memory_scope = memory_scope_device) noexcept;

    atomic() noexcept = default;
    constexpr atomic(T) noexcept;
    atomic(const atomic&) = delete;
    atomic& operator=(const atomic&) = delete;
    atomic& operator=(const atomic&) volatile = delete;
    T operator=(T) volatile noexcept;
    T operator=(T) noexcept;
};

template <>
struct atomic<integral>
{
    bool is_lock_free() const volatile noexcept;
    bool is_lock_free() const noexcept;

    void store(integral, memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) volatile noexcept;
    void store(integral, memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) noexcept;

    integral load(memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) const volatile noexcept;
    integral load(memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) const noexcept;

    operator integral() const volatile noexcept;
    operator integral() const noexcept;

    integral exchange(integral, memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) volatile noexcept;
    integral exchange(integral, memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) noexcept;

    bool compare_exchange_weak(integral&, integral, memory_order,
        memory_order, memory_scope) volatile noexcept;
    bool compare_exchange_weak(integral&, integral, memory_order, memory_order,
        memory_scope) noexcept;

    bool compare_exchange_strong(integral&, integral, memory_order,
        memory_order, memory_scope) volatile noexcept;
    bool compare_exchange_strong(integral&, integral, memory_order,
        memory_order, memory_scope) noexcept;

    bool compare_exchange_weak(integral&, integral,
        memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_weak(integral&, integral,
        memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) noexcept;

    bool compare_exchange_strong(integral&, integral,
        memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_strong(integral&, integral,
        memory_order = memory_order_seq_cst,
        memory_scope = memory_scope_device) noexcept;
    integral fetch_add(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_add(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) noexcept;
    integral fetch_sub(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_sub(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) noexcept;
    integral fetch_and(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_and(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) noexcept;
    integral fetch_or(integral, memory_order = memory_order_seq_cst,
                      memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_or(integral, memory_order = memory_order_seq_cst,
                      memory_scope = memory_scope_device) noexcept;
    integral fetch_xor(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_xor(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) noexcept;
    integral fetch_min(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_min(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) noexcept;
    integral fetch_max(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) volatile noexcept;
    integral fetch_max(integral, memory_order = memory_order_seq_cst,
                       memory_scope = memory_scope_device) noexcept;
    atomic() noexcept = default;
    constexpr atomic(integral) noexcept;
    atomic(const atomic&) = delete;
    atomic& operator=(const atomic&) = delete;
    atomic& operator=(const atomic&) volatile = delete;
    integral operator=(integral) volatile noexcept;
    integral operator=(integral) noexcept;
    integral operator++(int) volatile noexcept;
    integral operator++(int) noexcept;
    integral operator--(int) volatile noexcept;
    integral operator--(int) noexcept;
    integral operator++() volatile noexcept;
    integral operator++() noexcept;
    integral operator--() volatile noexcept;
    integral operator--() noexcept;
    integral operator+=(integral) volatile noexcept;
    integral operator+=(integral) noexcept;
    integral operator-=(integral) volatile noexcept;
    integral operator-=(integral) noexcept;
    integral operator&=(integral) volatile noexcept;
    integral operator&=(integral) noexcept;
    integral operator|=(integral) volatile noexcept;
    integral operator|=(integral) noexcept;
    integral operator^=(integral) volatile noexcept;
    integral operator^=(integral) noexcept;
};

#if (defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics) &&
    __SIZE_WIDTH__ == 64) ||
    __SIZE_WIDTH__ == 32
template <class T>
struct atomic<T>
{
    bool is_lock_free() const volatile noexcept;
    bool is_lock_free() const noexcept;
    void store(T*, memory_order = memory_order_seq_cst,
               memory_scope = memory_scope_device) volatile noexcept;
    void store(T*, memory_order = memory_order_seq_cst,
               memory_scope = memory_scope_device) noexcept;
    T* load(memory_order = memory_order_seq_cst,
            memory_scope = memory_scope_device) const volatile noexcept;
    T* load(memory_order = memory_order_seq_cst,
            memory_scope = memory_scope_device) const noexcept;
    operator T*() const volatile noexcept;
    operator T*() const noexcept;
    T* exchange(T*, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    T* exchange(T*, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_weak(T*&, T*, memory_order,
                               memory_order, memory_scope) volatile noexcept;
    bool compare_exchange_weak(T*&, T*, memory_order,
                               memory_order, memory_scope) noexcept;
    bool compare_exchange_strong(T*&, T*, memory_order,
                                 memory_order, memory_scope) volatile noexcept;
    bool compare_exchange_strong(T*&, T*, memory_order,
                                 memory_order, memory_scope) noexcept;
    bool compare_exchange_weak(T*&, T*, memory_order = memory_order_seq_cst,
                               memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_weak(T*&, T*, memory_order = memory_order_seq_cst,
                               memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_strong(T*&, T*, memory_order = memory_order_seq_cst,
                                 memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_strong(T*&, T*, memory_order = memory_order_seq_cst,
                                 memory_scope = memory_scope_device) noexcept;
    T* fetch_add(ptrdiff_t, memory_order = memory_order_seq_cst,
                 memory_scope = memory_scope_device) volatile noexcept;
    T* fetch_add(ptrdiff_t, memory_order = memory_order_seq_cst,
                 memory_scope = memory_scope_device) noexcept;
    T* fetch_sub(ptrdiff_t, memory_order = memory_order_seq_cst,
                 memory_scope = memory_scope_device) volatile noexcept;
    T* fetch_sub(ptrdiff_t, memory_order = memory_order_seq_cst,
```



```cpp
memory_scope = memory_scope_device) noexcept;
    atomic() noexcept = default;
    constexpr atomic(T*) noexcept;
    atomic(const atomic&) = delete;
    atomic& operator=(const atomic&) = delete;
    atomic& operator=(const atomic&) volatile = delete;
    T* operator=(T*) volatile noexcept;
    T* operator=(T*) noexcept;
    T* operator++(int) volatile noexcept;
    T* operator++(int) noexcept;
    T* operator--(int) volatile noexcept;
    T* operator--(int) noexcept;
    T* operator++() volatile noexcept;
    T* operator++() noexcept;
    T* operator--() volatile noexcept;
    T* operator--() noexcept;
    T* operator+=(ptrdiff_t) volatile noexcept;
    T* operator+=(ptrdiff_t) noexcept;
    T* operator-=(ptrdiff_t) volatile noexcept;
    T* operator-=(ptrdiff_t) noexcept;
};
#endif

}
```

*opencl_atomic* 头文件为类模板 `atomic<T>` 定义了通用特化。

存在针对整型的显式特化。每个这样的特化都提供了一组适合整型的额外运算符。

针对指针类型存在 atomic 模板的显式特化。

所有 atomic 类都具有被删除的拷贝构造函数和被删除的拷贝赋值运算符。

指定了若干 atomic 类型的 typedef，如下所示：

```cpp
namespace cl
{
using atomic_int = atomic<int>;
using atomic_uint = atomic<uint>;
#if defined(cl_khr_int64_base_atomics) && defined(cl_khr_int64_extended_atomics)
using atomic_long = atomic<long>;
using atomic_ulong = atomic<ulong>;
#endif
using atomic_float = atomic<float>;
#if defined(cl_khr_fp64) &&
    defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics)
using atomic_double = atomic<double>;
#endif
#if (defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics) &&
    __INTPTR_WIDTH__ == 64) ||
    __INTPTR_WIDTH__ == 32
using atomic_intptr_t = atomic<intptr_t>;
using atomic_uintptr_t = atomic<uintptr_t>;
#endif
#if (defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics) &&
    __SIZE_WIDTH__ == 64) ||
    __SIZE_WIDTH__ == 32
using atomic_size_t = atomic<size_t>;
#endif
#if (defined(cl_khr_int64_base_atomics) &&
    defined(cl_khr_int64_extended_atomics) &&
    __PTRDIFF_WIDTH__ == 64) ||
    __PTRDIFF_WIDTH__ == 32
using atomic_ptrdiff_t = atomic<ptrdiff_t>;
#endif

}
```

#### 3.24.5. 标志类型与操作

```cpp
namespace cl
{
struct atomic_flag
{
    bool test_and_set(memory_order = memory_order_seq_cst,
                      memory_scope = memory_scope_device) volatile noexcept;
    bool test_and_set(memory_order = memory_order_seq_cst,
                      memory_scope = memory_scope_device) noexcept;
    void clear(memory_order = memory_order_seq_cst,
               memory_scope = memory_scope_device) volatile noexcept;
    void clear(memory_order = memory_order_seq_cst,
               memory_scope = memory_scope_device) noexcept;
    atomic_flag() noexcept = default;
    atomic_flag(const atomic_flag&) = delete;
    atomic_flag& operator=(const atomic_flag&) = delete;
    atomic_flag& operator=(const atomic_flag&) volatile = delete;
};

bool atomic_flag_test_and_set(volatile atomic_flag*) noexcept;
bool atomic_flag_test_and_set(atomic_flag*) noexcept;
bool atomic_flag_test_and_set_explicit(volatile atomic_flag*, memory_order,
                                       memory_scope) noexcept;
bool atomic_flag_test_and_set_explicit(atomic_flag*, memory_order,
                                       memory_scope) noexcept;
void atomic_flag_clear(volatile atomic_flag*) noexcept;
void atomic_flag_clear(atomic_flag*) noexcept;
void atomic_flag_clear_explicit(volatile atomic_flag*, memory_order,
                                memory_scope) noexcept;
void atomic_flag_clear_explicit(atomic_flag*, memory_order,
                                memory_scope) noexcept;

#define ATOMIC_FLAG_INIT as described in cpp14 specification [atomics.flag]

}
```

#### 3.24.6. 栅栏

### atomic_fence

```cpp
void atomic_fence(mem_fence flags, memory_order order, memory_scope scope) noexcept;
```

对执行内核的工作项的加载和/或存储进行排序。

`flags` 必须设置为 `mem_fence::global`、`mem_fence::local`、`mem_fence::image` 或这些值按位或组合在一起；否则行为未定义。将 `mem_fence::global` 和 `mem_fence::local` 按位或组合后调用 `atomic_fence` 的行为，等同于针对 `flags` 中设置的每个栅栏值分别调用 `atomic_fence`。`mem_fence::image` 不能与 `mem_fence::global` 和 `mem_fence::local` 按位或组合指定。

根据 order 的值，此操作：

- 如果 `order == memory_order_relaxed`，则无效果。
- 如果 `order == memory_order_acquire`，则是一个获取栅栏。
- 如果 `order == memory_order_release`，则是一个释放栅栏。
- 如果 `order == memory_order_acq_rel`，则既是获取栅栏又是释放栅栏。
- 如果 `order == memory_order_seq_cst`，则是一个顺序一致的获取和释放栅栏。

对于使用 `image_access::read_write` 声明的图像，必须调用 `atomic_fence`，以确保工作项对该图像的写入在该工作项后续读取该图像时对该工作项可见。当传入 `mem_fence::image` 标志时，只有 `memory_order_acq_rel` 的作用域对 `atomic_fence` 有效。

#### 3.24.7. 64 位原子操作

可选扩展 `cl_khr_int64_base_atomics` 和 `cl_khr_int64_extended_atomics` 在全局和局部内存位置对 64 位有符号和无符号整数执行原子操作。

想要使用 64 位原子类型的应用程序需要在包含 OpenCL C++ 标准库头文件之前，在代码中定义 `cl_khr_int64_base_atomics` 和 `cl_khr_int64_extended_atomics` 宏，或使用 `-D` 编译器选项（参见预处理器选项部分）。

#### 3.24.8. 限制

- 仅当 `T` 为 `int`、`uint`、`long`、`ulong` [10]、`float`、`double` [11]、`intptr_t` [12]、`uintptr_t`、`size_t`、`ptrdiff_t` 时，通用 `atomic<T>` 类模板才可用。
- OpenCL C++ 不支持 `atomic_bool`、`atomic_char`、`atomic_uchar`、`atomic_short`、`atomic_ushort`、`atomic_intmax_t` 和 `atomic_uintmax_t` 类型。
- OpenCL C++ 要求针对原子类型的内置原子函数是无锁的。
- 原子数据类型不能在 kernel 或非 kernel 函数内部声明，除非它们被声明为 `static` 关键字，或位于 `local<>` 和 `global<>` 容器中。
- 对私有内存执行原子操作可能导致未定义行为。
- OpenCL C++ 不支持 `memory_order_consume`。

#### 3.24.9. 示例

##### 示例 1

使用 atomic 时带和不带显式地址空间存储类的示例。

```cpp
#include <opencl_memory>
#include <opencl_atomic>
using namespace cl;

atomic<int> a; // OK: atomic in the global memory
local<atomic<int>> b; // OK: atomic in the local memory
global<atomic<int>> c; // OK: atomic in the global memory

kernel void foo() {
    static global<atomic<int>> d; // OK: atomic in the global memory
    atomic<global<int>> e; // error: class members cannot be
    //              in address space
    local<atomic<int>> f; // OK: atomic in the local memory
    static atomic<int> g; // OK: atomic in the global memory
    atomic<int> h; // undefined behavior
}
```

### 3.25. 数组库

OpenCL C++ 实现了 C++14 标准中数组库的一部分（*第 23.3.2 章，[array]*）。

有关详细说明，请参阅 C++14 标准。

### 3.25.1. 头文件 `<opencl_array>` 概要

```cpp
namespace cl
{
template<class T, size_t N>
struct array
{
    //types:
    typedef T value_type;
    typedef size_t size_type;
    typedef ptrdiff_t difference_type;
    typedef T& reference;
    typedef const T& const_reference;
    typedef implementation-defined iterator;
    typedef implementation-defined const_iterator;
    typedef T* pointer;
    typedef const T* const_pointer;
    typedef cl::reverse_iterator<iterator> reverse_iterator;
    typedef cl::reverse_iterator<const_iterator> const_reverse_iterator;

    value_type __elems[N]; // exposition only

    // no explicit construct/copy/destroy for aggregate type

    // iterators:
```



```cpp
iterator begin() noexcept;
const_iterator begin() const noexcept;
iterator end() noexcept;
const_iterator end() const noexcept;

reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;

const_iterator cbegin() const noexcept;
const_iterator cend() const noexcept;
const_reverse_iterator crbegin() const noexcept;
const_reverse_iterator crend() const noexcept;

// capacity:
constexpr size_type size() const noexcept;
constexpr size_type max_size() const noexcept;
constexpr bool empty() const noexcept;

// element access:
reference operator[](size_type n) noexcept;
const_reference operator[](size_type n) const noexcept;
reference front() noexcept;
const_reference front() const noexcept;
reference back() noexcept;
const_reference back() const noexcept;

pointer data();
const_pointer data() const noexcept;
};

template <class T> class tuple_size;
template <size_t I, class T> class tuple_element;

template <class T, size_t N>
struct tuple_size<array<T, N>>;

template <size_t I, class T, size_t N>
struct tuple_element<I, array<T, N>>;

template <size_t I, class T, size_t N>
constexpr T& get(array<T, N>& a) noexcept;
template <size_t I, class T, size_t N>
constexpr T&& get(array<T, N>&& a) noexcept;
template <size_t I, class T, size_t N>
constexpr const T& get(const array<T, N>& a) noexcept;

}
```

### 3.26. 限制库

OpenCL C++ 标准库实现了 C++14 标准第 18.3 章 [support.limits] 中描述的数值限制库的修改版本。

### 3.26.1. 头文件 <opencl_limits> 概要

```cpp
namespace cl
{

template<class T> class numeric_limits;

enum float_round_style;
enum float_denorm_style;

#define CHAR_BIT 8
#define CHAR_MAX SCHAR_MAX
#define CHAR_MIN SCHAR_MIN
#define INT_MAX 2147483647
#define INT_MIN (-2147483647 - 1)
#define LONG_MAX 0x7fffffffffffffffL
#define LONG_MIN (-0x7fffffffffffffffL - 1)
#define SCHAR_MAX 127
#define SCHAR_MIN (-127 - 1)
#define SHRT_MAX 32767
#define SHRT_MIN (-32767 - 1)
#define UCHAR_MAX 255
#define USHRT_MAX 65535
#define UINT_MAX 0xffffffff
#define ULONG_MAX 0xffffffffffffffffUL

template<> class numeric_limits<bool>;
template<> class numeric_limits<bool2>;
template<> class numeric_limits<bool3>;
template<> class numeric_limits<bool4>;
template<> class numeric_limits<bool8>;
template<> class numeric_limits<bool16>;
template<> class numeric_limits<char>;
template<> class numeric_limits<char2>;
template<> class numeric_limits<char3>;
template<> class numeric_limits<char4>;
template<> class numeric_limits<char8>;
template<> class numeric_limits<char16>;
template<> class numeric_limits<uchar>;
template<> class numeric_limits<uchar2>;
template<> class numeric_limits<uchar3>;
template<> class numeric_limits<uchar4>;
template<> class numeric_limits<uchar8>;
template<> class numeric_limits<uchar16>;
template<> class numeric_limits<short>;
template<> class numeric_limits<short2>;
template<> class numeric_limits<short3>;
template<> class numeric_limits<short4>;
template<> class numeric_limits<short8>;
template<> class numeric_limits<short16>;
template<> class numeric_limits<ushort2>;
template<> class numeric_limits<ushort3>;
template<> class numeric_limits<ushort4>;
template<> class numeric_limits<ushort8>;
template<> class numeric_limits<ushort16>;
template<> class numeric_limits<int>;
template<> class numeric_limits<int2>;
template<> class numeric_limits<int3>;
template<> class numeric_limits<int4>;
template<> class numeric_limits<int8>;
template<> class numeric_limits<int16>;
template<> class numeric_limits<uint>;
template<> class numeric_limits<uint2>;
template<> class numeric_limits<uint3>;
template<> class numeric_limits<uint4>;
template<> class numeric_limits<uint8>;
template<> class numeric_limits<uint16>;
template<> class numeric_limits<long>;
template<> class numeric_limits<long2>;
template<> class numeric_limits<long3>;
template<> class numeric_limits<long4>;
template<> class numeric_limits<long8>;
template<> class numeric_limits<long16>;
template<> class numeric_limits<ulong>;
template<> class numeric_limits<ulong2>;
template<> class numeric_limits<ulong3>;
template<> class numeric_limits<ulong4>;
template<> class numeric_limits<ulong8>;
template<> class numeric_limits<ulong16>;

#ifdef CL_KHR_fp16
#define HALF_DIG             3
#define HALF_MANT_DIG       11
#define HALF_MAX_10_EXP     +4
#define HALF_MAX_EXP         +16
#define HALF_MIN_10_EXP     -4
#define HALF_MIN_EXP         -13
#define HALF_RADIX           2
#define HALF_MAX       0x1.ffcp15h
#define HALF_MIN       0x1.0p-14h
#define HALF_EPSILON   0x1.0p-10h

template<> class numeric_limits<half>;
#endif

#define FLT_DIG       6
#define FLT_MANT_DIG  24
#define FLT_MAX_10_EXP +38
#define FLT_MAX_EXP   +128
#define FLT_MIN_10_EXP -37
#define FLT_MIN_EXP   -125
#define FLT_RADIX     2
#define FLT_MAX       0x1.fffffep127f
#define FLT_MIN       0x1.0p-126f
#define FLT_EPSILON   0x1.0p-23f
template<> class numeric_limits<float>;

#ifdef CL_KHR_fp64
#define DBL_DIG       15
#define DBL_MANT_DIG  53
#define DBL_MAX_10_EXP +308
#define DBL_MAX_EXP   +1024
#define DBL_MIN_10_EXP -307
#define DBL_MIN_EXP   -1021
#define DBL_MAX       0x1.fffffffffffffp1023
#define DBL_MIN       0x1.0p-1022
#define DBL_EPSILON   0x1.0p-52

template<> class numeric_limits<double>;
#endif

}
```

### 3.26.2. 类 numeric_limits

```cpp
namespace cl
{
template<class T>
class numeric_limits
{
public:
  static constexpr bool is_specialized = false;
  static constexpr T min() noexcept { return T(); }
  static constexpr T max() noexcept { return T(); }
  static constexpr T lowest() noexcept { return T(); }
  static constexpr int digits = 0;
  static constexpr int digits10 = 0;
  static constexpr int max_digits10 = 0;
  static constexpr bool is_signed = false;
  static constexpr bool is_integer = false;
  static constexpr bool is_exact = false;
  static constexpr int radix = 0;
  static constexpr T epsilon() noexcept { return T(); }
  static constexpr T round_error() noexcept { return T(); }
  static constexpr int min_exponent = 0;
  static constexpr int min_exponent10 = 0;
  static constexpr int max_exponent = 0;
  static constexpr int max_exponent10 = 0;
  static constexpr bool has_infinity = false;
  static constexpr bool has_quiet_NaN = false;
  static constexpr bool has_signaling_NaN = false;
  static constexpr float_denorm_style has_denorm = denorm_absent;
  static constexpr bool has_denorm_loss = false;
  static constexpr T infinity() noexcept { return T(); }
  static constexpr T quiet_NaN() noexcept { return T(); }
  static constexpr T signaling_NaN() noexcept { return T(); }
  static constexpr T denorm_min() noexcept { return T(); }
  static constexpr bool is_iec559 = false;
  static constexpr bool is_bounded = false;
  static constexpr bool is_modulo = false;
  static constexpr bool traps = false;
  static constexpr bool tinyness_before = false;
  static constexpr float_round_style round_style = round_toward_zero;
  static constexpr bool is_scalar = false;
  static constexpr bool is_vector = false;
};

template<class T> class numeric_limits<const T>;
template<class T> class numeric_limits<volatile T>;
template<class T> class numeric_limits<const volatile T>;

}
```

### 3.26.3. has_denorm numeric_limits 类成员

`has_denorm` 类成员的值取决于以下宏：

- 对于类型 `float`，使用 `HAS_SINGLE_FP_DENORM`。
- 对于类型 `half`，使用 `HAS_HALF_FP_DENORM`。
- 对于类型 `double`，使用 `HAS_DOUBLE_FP_DENORM`。

如果定义了某个宏，`has_denorm` 被设置为 `denorm_present`。否则，它是 `denorm_absent`。

### 3.26.4. 浮点宏和限制值

以下列表中给出的宏名称必须使用指定的值。这些常量表达式适用于在 `#if` 预处理指令中使用。

```c
#define FLT_DIG           6
#define FLT_MANT_DIG      24
#define FLT_MAX_10_EXP   +38
#define FLT_MAX_EXP      +128
#define FLT_MIN_10_EXP   -37
#define FLT_MIN_EXP      -125
#define FLT_RADIX         2
#define FLT_MAX           0x1.fffffep127f
#define FLT_MIN           0x1.0p-126f
#define FLT_EPSILON       0x1.0p-23f
```

下表描述了 OpenCL C++ 库中上述内置宏名称以及应用程序可用的对应宏名称。

表 22. 浮点数内置宏

| OpenCL C++ 中的宏 | 应用程序中的宏 |
|---|---|
| `FLT_DIG` | `CL_FLT_DIG` |
| `FLT_MANT_DIG` | `CL_FLT_MANT_DIG` |
| `FLT_MAX_10_EXP` | `CL_FLT_MAX_10_EXP` |
| `FLT_MAX_EXP` | `CL_FLT_MAX_EXP` |
| `FLT_MIN_10_EXP` | `CL_FLT_MIN_10_EXP` |
| `FLT_MIN_EXP` | `CL_FLT_MIN_EXP` |
| `FLT_RADIX` | `CL_FLT_RADIX` |
| `FLT_MAX` | `CL_FLT_MAX` |
| `FLT_MIN` | `CL_FLT_MIN` |
| `FLT_EPSILON` | `CL_FLT_EPSILON` |

以下宏应展开为整数常量表达式，其值分别为当 `x` 为零或 NaN 时由 `ilogb(x)` 返回的值。`FP_ILOGB0` 的值应为 `INT_MIN` 或 `INT_MAX`。`FP_ILOGBNAN` 的值应为 `INT_MAX` 或 `INT_MIN`。

如果设备支持双精度，则以下宏和常量可用：


```c
#define DBL_DIG          15
#define DBL_MANT_DIG     53
#define DBL_MAX_10_EXP   +308
#define DBL_MAX_EXP      +1024
#define DBL_MIN_10_EXP   -307
#define DBL_MIN_EXP      -1021
#define DBL_MAX          0x1.fffffffffffffp1023
#define DBL_MIN          0x1.0p-1022
#define DBL_EPSILON      0x1.0p-52
```

下面列表中给出的宏名必须使用指定的值。这些常量表达式适合在 `#if` 预处理指令中使用。

下表描述了上述在 OpenCL C++ 库中给出的内置宏名，以及应用程序可用的相应宏名。

*表 23. 双精度内置宏*

| OpenCL C++ 中的宏 | 应用程序可用的宏 |
| --- | --- |
| DBL_DIG | CL_DBL_DIG |
| DBL_MANT_DIG | CL_DBL_MANT_DIG |
| DBL_MAX_10_EXP | CL_DBL_MAX_10_EXP |
| DBL_MAX_EXP | CL_DBL_MAX_EXP |
| DBL_MIN_10_EXP | CL_DBL_MIN_10_EXP |
| DBL_MIN_EXP | CL_DBL_MIN_EXP |
| DBL_MAX | CL_DBL_MAX |
| DBL_MIN | CL_DBL_MIN |
| DBL_EPSILON | CL_DBL_EPSILON |

如果支持半精度算术运算，则可以使用以下用于半精度浮点数的宏和常量：

```c
#define HALF_DIG          3
#define HALF_MANT_DIG     11
#define HALF_MAX_10_EXP   +4
#define HALF_MAX_EXP      +16
#define HALF_MIN_10_EXP   -4
#define HALF_MIN_EXP      -13
#define HALF_RADIX        2
#define HALF_MAX          0x1.ffcp15h
#define HALF_MIN          0x1.0p-14h
#define HALF_EPSILON      0x1.0p-10h
```

下面列表中给出的宏名必须使用指定的值。这些常量表达式适合在 `#if` 预处理指令中使用。

下表描述了上述在 OpenCL C++ 库中给出的内置宏名，以及应用程序可用的相应宏名。

**表 24. 半精度内置宏**

| OpenCL C++ 中的宏 | 应用程序可用的宏 |
|---|---|
| HALF_DIG | CL_HALF_DIG |
| HALF_MANT_DIG | CL_HALF_MANT_DIG |
| HALF_MAX_10_EXP | CL_HALF_MAX_10_EXP |
| HALF_MAX_EXP | CL_HALF_MAX_EXP |
| HALF_MIN_10_EXP | CL_HALF_MIN_10_EXP |
| HALF_MIN_EXP | CL_HALF_MIN_EXP |
| HALF_RADIX | CL_HALF_RADIX |
| HALF_MAX | CL_HALF_MAX |
| HALF_MIN | CL_HALF_MIN |
| HALF_EPSILON | CL_HALF_EPSILON |

可以使用以下符号常量。它们的值类型为 float，并且在单精度浮点数的精度范围内是准确的。

**表 25. 单精度符号常量**

| 常量名 | 描述 |
|---|---|
| MAXFLOAT | 最大非无穷单精度浮点数的值。 |
| HUGE_VALF | 一个正的 float 常量表达式。`HUGE_VALF` 求值为正无穷。用作内置数学函数返回的错误值。 |
| INFINITY | 一个表示正无穷或无符号无穷的 float 类型常量表达式。 |
| NAN | 一个表示静默 NaN 的 float 类型常量表达式。 |

如果设备支持双精度，则还可以使用以下符号常量：

**表 26. 双精度符号常量**

| 常量名 | 描述 |
|---|---|
| HUGE_VAL | 一个正的 double 常量表达式。`HUGE_VAL` 求值为正无穷。用作内置数学函数返回的错误值。 |

### 3.26.5. 整数宏与限制

下面列表中给出的宏名必须使用指定的值。这些值都应是适合在 `#if` 预处理指令中使用的常量表达式。

```c
#define CHAR_BIT      8
#define CHAR_MAX      SCHAR_MAX
#define CHAR_MIN      SCHAR_MIN
#define INT_MAX       2147483647
#define INT_MIN       (-2147483647 - 1)
#define LONG_MAX      0x7fffffffffffffffL
#define LONG_MIN      (-0x7fffffffffffffffL - 1)
#define SCHAR_MAX     127
#define SCHAR_MIN     (-127 - 1)
#define SHRT_MAX      32767
#define SHRT_MIN      (-32767 - 1)
#define UCHAR_MAX     255
#define USHRT_MAX     65535
#define UINT_MAX      0xffffffff
#define ULONG_MAX     0xffffffffffffffffUL
```

下表描述了上述在 OpenCL C++ 库中给出的内置宏名，以及应用程序可用的相应宏名。

*表 27. 整数内置宏*

| OpenCL C++ 中的宏 | 应用程序可用的宏 |
| --- | --- |
| CHAR_BIT | CL_CHAR_BIT |
| CHAR_MAX | CL_CHAR_MAX |
| CHAR_MIN | CL_CHAR_MIN |
| INT_MAX | CL_INT_MAX |
| INT_MIN | CL_INT_MIN |
| LONG_MAX | CL_LONG_MAX |
| LONG_MIN | CL_LONG_MIN |
| SCHAR_MAX | CL_SCHAR_MAX |
| SCHAR_MIN | CL_SCHAR_MIN |
| SHRT_MAX | CL_SHRT_MAX |
| SHRT_MIN | CL_SHRT_MIN |
| UCHAR_MAX | CL_UCHAR_MAX |
| USHRT_MAX | CL_USHRT_MAX |
| UINT_MAX | CL_UINT_MAX |
| ULONG_MAX | CL_ULONG_MAX |

### 3.27. 数学常量库

OpenCL C++ 实现了数学常量库。该库的目的是为 half、float 和 double 数据类型提供常用常量。

### 3.27.1. 头文件 `<opencl_math_constants>` 概要

```cpp
namespace cl
{
template<class T> class math_constants;

#ifdef cl_khr_fp16
#define M_E_H           see below
#define M_LOG2E_H       see below
#define M_LOG10E_H      see below
#define M_LN2_H         see below
#define M_LN10_H        see below
#define M_PI_H          see below
#define M_PI_2_H        see below
#define M_PI_4_H        see below
#define M_1_PI_H        see below
#define M_2_PI_H        see below
#define M_2_SQRTPI_H    see below
#define M_SQRT2_H       see below
#define M_SQRT1_2_H     see below

template<> class math_constants<half>;
template<> class math_constants<half2>;
template<> class math_constants<half3>;
template<> class math_constants<half4>;
template<> class math_constants<half8>;
template<> class math_constants<half16>;
#endif

#define M_E_F           see below
#define M_LOG2E_F       see below
#define M_LOG10E_F      see below
#define M_LN2_F         see below
#define M_LN10_F        see below
#define M_PI_F          see below
#define M_PI_2_F        see below
#define M_PI_4_F        see below
#define M_1_PI_F        see below
#define M_2_PI_F        see below
#define M_2_SQRTPI_F    see below
#define M_SQRT2_F       see below
#define M_SQRT1_2_F     see below

template<> class math_constants<float>;
template<> class math_constants<float2>;
template<> class math_constants<float3>;
template<> class math_constants<float4>;
template<> class math_constants<float8>;
template<> class math_constants<float16>;

#ifdef cl_khr_fp64
#define M_E             see below
#define M_LOG2E         see below
#define M_LOG10E        see below
#define M_LN2        see below
#define M_LN10       see below
#define M_PI         see below
#define M_PI_2       see below
#define M_PI_4       see below
#define M_1_PI       see below
#define M_2_PI       see below
#define M_2_SQRTPI   see below
#define M_SQRT2      see below
#define M_SQRT1_2    see below

template<> class math_constants<double>;
template<> class math_constants<double2>;
template<> class math_constants<double3>;
template<> class math_constants<double4>;
template<> class math_constants<double8>;
template<> class math_constants<double16>;
#endif

template<class T>
constexpr T e_v = math_constants<T>::e();
template<class T>
constexpr T log2e_v = math_constants<T>::log2e();
template<class T>
constexpr T log10e_v = math_constants<T>::log10e();
template<class T>
constexpr T ln2_v = math_constants<T>::ln2();
template<class T>
constexpr T ln10_v = math_constants<T>::ln10();
template<class T>
constexpr T pi_v = math_constants<T>::pi();
template<class T>
constexpr T pi_2_v = math_constants<T>::pi_2();
template<class T>
constexpr T pi_4_v = math_constants<T>::pi_4();
template<class T>
constexpr T one_pi_v = math_constants<T>::one_pi();
template<class T>
constexpr T two_pi_v = math_constants<T>::two_pi();
template<class T>
constexpr T two_sqrtpi_v = math_constants<T>::two_sqrtpi();
template<class T>
constexpr T sqrt2_v = math_constants<T>::sqrt2();
template<class T>
constexpr T sqrt1_2_v = math_constants<T>::sqrt1_2();

}
```




### 3.27.2. 类 math_constants

```cpp
namespace cl
{
template<class T>
class math_constants
{
public:
    static constexpr T e() noexcept { return T(); }
    static constexpr T log2e() noexcept { return T(); }
    static constexpr T log10e() noexcept { return T(); }
    static constexpr T ln2() noexcept { return T(); }
    static constexpr T ln10() noexcept { return T(); }
    static constexpr T pi() noexcept { return T(); }
    static constexpr T pi_2() noexcept { return T(); }
    static constexpr T pi_4() noexcept { return T(); }
    static constexpr T one_pi() noexcept { return T(); }
    static constexpr T two_pi() noexcept { return T(); }
    static constexpr T two_sqrtpi() noexcept { return T(); }
    static constexpr T sqrt2() noexcept { return T(); }
    static constexpr T sqrt1_2() noexcept { return T(); }
};

}
```

### 3.27.3. Half 常量

以下常量也可用。它们为 half 类型，其精度在 half 类型的精度范围内。

*表 28. Half 常量*

| 常量 | 描述 |
|---|---|
| e | e 的值 |
| log2e | log₂e 的值 |
| log10e | log₁₀e 的值 |
| ln2 | logₑ2 的值 |
| ln10 | logₑ10 的值 |
| pi | π 的值 |
| pi_2 | π / 2 的值 |
| pi_4 | π / 4 的值 |
| one_pi | 1 / π 的值 |
| two_pi | 2 / π 的值 |
| two_sqrtpi | 2 / √π 的值 |
| sqrt2 | √2 的值 |
| sqrt1_2 | 1 / √2 的值 |

### 3.27.4. Float 常量

以下常量也可用。它们为 `float` 类型，其精度在 `float` 类型的精度范围内。

*表 29. Float 常量*

| 常量 | 描述 |
|---|---|
| e | e 的值 |
| log2e | log₂e 的值 |
| log10e | log₁₀e 的值 |
| ln2 | logₑ2 的值 |
| ln10 | logₑ10 的值 |
| pi | π 的值 |
| pi_2 | π / 2 的值 |
| pi_4 | π / 4 的值 |
| one_pi | 1 / π 的值 |
| two_pi | 2 / π 的值 |
| two_sqrtpi | 2 / √π 的值 |
| sqrt2 | √2 的值 |
| sqrt1_2 | 1 / √2 的值 |

### 3.27.5. Double 常量

以下常量也可用。它们为 `double` 类型，其精度在 `double` 类型的精度范围内。

*表 30. Double 常量*

| 常量 | 描述 |
|---|---|
| e | e 的值 |
| log2e | log₂e 的值 |
| log10e | log₁₀e 的值 |
| ln2 | logₑ2 的值 |
| ln10 | logₑ10 的值 |
| pi | π 的值 |
| pi_2 | π / 2 的值 |
| pi_4 | π / 4 的值 |
| one_pi | 1 / π 的值 |
| two_pi | 2 / π 的值 |
| two_sqrtpi | 2 / √π 的值 |
| sqrt2 | √2 的值 |
| sqrt1_2 | 1 / √2 的值 |

### 3.28. 元组库

OpenCL C++ 标准库实现了 C++14 标准中*第 20.4 章 [tuple]* 所描述的大部分元组。

元组库的以下部分不受支持：

- 与分配器相关的 traits（C++14 标准，第 20.4.2.8 节）

### 3.28.1. 头文件 `<opencl_tuple>` 概要

```cpp
namespace cl
{
// class template tuple:
template <class... Types> class tuple;

// tuple creation functions:
const unspecified ignore;
template <class... Types>
constexpr tuple<VTypes ...> make_tuple(Types&&...);
template <class... Types>
constexpr tuple<Types&&...> forward_as_tuple(Types&&...) noexcept;
template<class... Types>
constexpr tuple<Types&...> tie(Types&...) noexcept;
template <class... Types>
constexpr tuple<CTypes ...> tuple_cat(Tuples&&...);

// tuple helper classes:
template <class T> class tuple_size; // undefined
template <class T> class tuple_size<const T>;
template <class T> class tuple_size<volatile T>;
template <class T> class tuple_size<const volatile T>;
template <class... Types> class tuple_size<tuple<Types...> >;
template <size_t I, class T> class tuple_element; // undefined
template <size_t I, class T> class tuple_element<I, const T>;
template <size_t I, class T> class tuple_element<I, volatile T>;
template <size_t I, class T> class tuple_element<I, const volatile T>;
template <size_t I, class... Types> class tuple_element<I, tuple<Types...> >;
template <size_t I, class T>
using tuple_element_t = typename tuple_element<I, T>::type;

// element access:
template <size_t I, class... Types>
constexpr tuple_element_t<I, tuple<Types...>>&
get(tuple<Types...>&) noexcept;
template <size_t I, class... Types>
constexpr tuple_element_t<I, tuple<Types...>>&&
get(tuple<Types...>&&) noexcept;
template <size_t I, class... Types>
constexpr const tuple_element_t<I, tuple<Types...>>&
get(const tuple<Types...>&) noexcept;
template <class T, class... Types>
constexpr T& get(tuple<Types...>& t) noexcept;
template <class T, class... Types>
constexpr T&& get(tuple<Types...>&& t) noexcept;
template <class T, class... Types>
constexpr const T& get(const tuple<Types...>& t) noexcept;

// relational operators:
template<class... TTypes, class... UTypes>
constexpr bool operator==(const tuple<TTypes...>&, const tuple<UTypes...>&);
template<class... TTypes, class... UTypes>
constexpr bool operator<(const tuple<TTypes...>&, const tuple<UTypes...>&);
template<class... TTypes, class... UTypes>
constexpr bool operator!=(const tuple<TTypes...>&, const tuple<UTypes...>&);
template<class... TTypes, class... UTypes>
constexpr bool operator>(const tuple<TTypes...>&, const tuple<UTypes...>&);
template<class... TTypes, class... UTypes>
constexpr bool operator<=(const tuple<TTypes...>&, const tuple<UTypes...>&);
template<class... TTypes, class... UTypes>
constexpr bool operator>=(const tuple<TTypes...>&, const tuple<UTypes...>&);

// specialized algorithms:
template <class... Types>
void swap(tuple<Types...>& x, tuple<Types...>& y) noexcept(see cpp14 standard);

}
```

### 3.29. 类型特性库

OpenCL C++ 支持 C++14 规范中定义的类型特性，但有以下变更：

- *一元类型特性（Unary Type Traits）*一节描述了对 *UnaryTypeTraits* 的增补和变更。
- *二元类型特性（Binary type traits）*一节描述了对 *BinaryTypeTraits* 的增补和变更。
- *变换特性（Transformation traits）*一节描述了对 *TransformationTraits* 的增补和变更。

本节仅规定 OpenCL 特有的类型特性及修改。所有 C++ 类型特性均在 C++14 标准的第 20.10 章 [meta] 中描述。

### 3.29.1. 头文件 `<opencl_type_traits>` 概要

```cpp
namespace cl
{
// helper class:
template <class T, T v> struct integral_constant;
typedef integral_constant<bool, true> true_type;
typedef integral_constant<bool, false> false_type;

// primary type categories:
template <class T> struct is_void;
template <class T> struct is_null_pointer;
template <class T> struct is_integral;
template <class T> struct is_floating_point;
template <class T> struct is_array;
template <class T> struct is_pointer;
template <class T> struct is_lvalue_reference;
template <class T> struct is_rvalue_reference;
template <class T> struct is_member_object_pointer;
template <class T> struct is_member_function_pointer;
template <class T> struct is_enum;
template <class T> struct is_union;
template <class T> struct is_class;
template <class T> struct is_function;

// composite type categories:
template <class T> struct is_reference;
template <class T> struct is_arithmetic;
template <class T> struct is_fundamental;
template <class T> struct is_object;
template <class T> struct is_scalar;
template <class T> struct is_compound;
template <class T> struct is_member_pointer;

// type properties:
template <class T> struct is_const;
template <class T> struct is_volatile;
template <class T> struct is_private;
template <class T> struct is_local;
template <class T> struct is_global;
template <class T> struct is_constant;
template <class T> struct is_generic;
template <class T> struct is_vector;
template <class T> struct is_trivial;
template <class T> struct is_trivially_copyable;
template <class T> struct is_standard_layout;
template <class T> struct is_pod;
template <class T> struct is_literal_type;
template <class T> struct is_empty;
template <class T> struct is_polymorphic;
}
```



```cpp
template <class T> struct is_abstract;
template <class T> struct is_final;
template <class T> struct is_signed;
template <class T> struct is_unsigned;
template <class T, class... Args> struct is_constructible;
template <class T> struct is_default_constructible;
template <class T> struct is_copy_constructible;
template <class T> struct is_move_constructible;
template <class T, class U> struct is_assignable;
template <class T> struct is_copy_assignable;
template <class T> struct is_move_assignable;
template <class T> struct is_destructible;
template <class T, class... Args> struct is_trivially_constructible;
template <class T> struct is_trivially_default_constructible;
template <class T> struct is_trivially_copy_constructible;
template <class T> struct is_trivially_move_constructible;
template <class T, class U> struct is_trivially_assignable;
template <class T> struct is_trivially_copy_assignable;
template <class T> struct is_trivially_move_assignable;
template <class T> struct is_trivially_destructible;
template <class T, class... Args> struct is_nothrow_constructible;
template <class T> struct is_nothrow_default_constructible;
template <class T> struct is_nothrow_copy_constructible;
template <class T> struct is_nothrow_move_constructible;
template <class T, class U> struct is_nothrow_assignable;
template <class T> struct is_nothrow_copy_assignable;
template <class T> struct is_nothrow_move_assignable;
template <class T> struct is_nothrow_destructible;
template <class T> struct has_virtual_destructor;

// 类型属性查询：
template <class T> struct alignment_of;
template <class T> struct rank;
template <class T, unsigned I = 0> struct extent;
// 类型关系：
template <class T, class U> struct is_same;
template <class Base, class Derived> struct is_base_of;
template <class From, class To> struct is_convertible;

// const-volatile 修饰：
template <class T> struct remove_const;
template <class T> struct remove_volatile;
template <class T> struct remove_cv;
template <class T> struct add_const;
template <class T> struct add_volatile;
template <class T> struct add_cv;
template <class T>
using remove_const_t = typename remove_const<T>::type;
template <class T>
using remove_volatile_t = typename remove_volatile<T>::type;
template <class T>
using remove_cv_t = typename remove_cv<T>::type;
template <class T>
using add_const_t = typename add_const<T>::type;
template <class T>
using add_volatile_t = typename add_volatile<T>::type;
template <class T>
using add_cv_t = typename add_cv<T>::type;

// as 修饰
template <class T> struct remove_constant;
template <class T> struct remove_local;
template <class T> struct remove_global;
template <class T> struct remove_private;
template <class T> struct remove_generic;
template <class T> struct remove_as;
template <class T> struct remove_attrs;
template <class T> struct add_constant;
template <class T> struct add_local;
template <class T> struct add_global;
template <class T> struct add_private;
template <class T> struct add_generic;
template <class T>
using remove_constant_t = typename remove_constant<T>::type;
template <class T>
using remove_local_t = typename remove_local<T>::type;
template <class T>
using remove_global_t = typename remove_global<T>::type;
template <class T>
using remove_private_t = typename remove_private<T>::type;
template <class T>
using remove_generic_t = typename remove_generic<T>::type;
template <class T>
using remove_as_t = typename remove_as<T>::type;
template <class T>
using remove_attrs_t = typename remove_attrs<T>::type;
template <class T>
using add_constant_t = typename add_constant<T>::type;
template <class T>
using add_local_t = typename add_local<T>::type;
template <class T>
using add_global_t = typename add_global<T>::type;
template <class T>
using add_private_t = typename add_private<T>::type;
template <class T>
using add_generic_t = typename add_generic<T>::type;

// 引用修饰：
template <class T> struct remove_reference;
template <class T> struct add_lvalue_reference;
template <class T> struct add_rvalue_reference;
template <class T>
using remove_reference_t = typename remove_reference<T>::type;
template <class T>
using add_lvalue_reference_t = typename add_lvalue_reference<T>::type;
template <class T>
using add_rvalue_reference_t = typename add_rvalue_reference<T>::type;

// 符号修饰：
template <class T> struct make_signed;
template <class T> struct make_unsigned;
template <class T>
using make_signed_t = typename make_signed<T>::type;
template <class T>
using make_unsigned_t = typename make_unsigned<T>::type;

// 数组修饰：
template <class T> struct remove_extent;
template <class T> struct remove_all_extents;
template <class T>
using remove_extent_t = typename remove_extent<T>::type;
template <class T>
using remove_all_extents_t = typename remove_all_extents<T>::type;

// 指针修饰：
template <class T> struct remove_pointer;
template <class T> struct add_pointer;
template <class T>
using remove_pointer_t = typename remove_pointer<T>::type;
template <class T>
using add_pointer_t = typename add_pointer<T>::type;

// 内置向量查询
template <class T> struct is_vector_type;
template <class T> struct vector_size;

// 内置向量修饰
template <class T> struct vector_element;
template <class T, uint DIM> struct make_vector;
template <class T>
using vector_element_t = typename vector_element<T>::type;
template <class T, uint DIM>
using make_vector_t = typename make_vector<T,DIM>::type;

// 其他转换：
template <cl::size_t Len,
cl::size_t Align = default-alignment>
struct aligned_storage;
template <cl::size_t Len, class... Types> struct aligned_union;
template <class T> struct decay;
template <bool, class T = void> struct enable_if;
template <bool, class T, class F> struct conditional;
template <class... T> struct common_type;
template <class T> struct underlying_type;
template <class> class result_of; // 未定义
template <class F, class... ArgTypes> class result_of<F(ArgTypes...)>;
template <cl::size_t Len,
cl::size_t Align = default-alignment >
using aligned_storage_t = typename aligned_storage<Len,Align>::type;
template <cl::size_t Len, class... Types>
using aligned_union_t = typename aligned_union<Len,Types...>::type;
template <class T>
using decay_t = typename decay<T>::type;
template <bool b, class T = void>
using enable_if_t = typename enable_if<b,T>::type;
template <bool b, class T, class F>
using conditional_t = typename conditional<b,T,F>::type;
template <class... T>
using common_type_t = typename common_type<T...>::type;
template <class T>
using underlying_type_t = typename underlying_type<T>::type;
template <class T>
using result_of_t = typename result_of<T>::type;
template <class...>
using void_t = void;

}
```

## 3.29.2. 一元类型特征

### 额外的类型属性谓词

*表 31. 额外的类型属性谓词*

| 模板 | 条件 |
|---|---|
| `template <class T> struct is_private;` | 由实现定义。 |
| `template <class T> struct is_local;` | 由实现定义。 |
| `template <class T> struct is_global;` | 由实现定义。 |
| `template <class T> struct is_constant;` | 由实现定义。 |
| `template <class T> struct is_generic;` | 由实现定义。 |
| `template <class T> struct is_vector;` | T 是内置向量类型。 |

### 额外的类型属性查询

*表 32. 额外的类型属性查询*

| 模板 | 值 |
|---|---|
| `template <class T> struct vector_size;` | 如果 T 指定内置向量类型，则表示 T 的分量数的整数值；否则为 1。 |

## 3.29.3. 二元类型特征

### 变化的关系特征

*表 33. 变化的关系特征*

| 模板 | 条件 |
|---|---|
| `template <class T, class U> struct is_same;` | `T` 和 `U` 指定具有相同 cv 限定的相同类型。 |

## 3.29.4. 转换特征

### 地址空间和向量修饰

*表 34. 地址空间和向量特征*

| 模板 | 注释 |
|---|---|
| `template <class T> struct remove_private;` | 由实现定义。 |
| `template <class T> struct remove_local;` | 由实现定义。 |
| `template <class T> struct remove_global;` | 由实现定义。 |
| `template <class T> struct remove_constant;` | 由实现定义。 |
| `template <class T> struct remove_generic;` | 由实现定义。 |
| `template <class T> struct remove_as;` | 由实现定义。 |
| `template <class T> struct remove_attrs;` | 由实现定义。 |
| `template <class T> struct add_private;` | 由实现定义。 |
| `template <class T> struct add_local;` | 由实现定义。 |
| `template <class T> struct add_global;` | 由实现定义。 |
| `template <class T> struct add_constant;` | 由实现定义。 |
| `template <class T> struct add_generic;` | 由实现定义。 |
| `template <class T> struct vector_element;` | 如果 `T` 是内置向量类型，则成员 typedef `T` 应当指定 `T` 的分量类型；否则应当指定 `T`。 |
| `template <class T, size_t Dim> struct make_vector;` | 如果存在类型 `U` 且指定具有 `Dim` 个 `T` 类型分量的内置向量类型，则成员 typedef type 应当指定 `U`；否则应当指定 `T`。 |

### 3.30. 迭代器库

OpenCL C++ 实现了 C++14 标准中迭代器库（第 24 章，[iterators]）的一部分。支持原语（C++14 标准，第 24.4 节）、迭代器操作（C++14 标准，第 24.4.4 节）、预定义迭代器（C++14 标准，第 24.5 节）和范围访问（C++14 标准，第 24.7 节）。

关于详细描述，请参阅 C++14 标准。




## 3.30.1. 头文件 `<opencl_iterator>` 概要

```cpp
namespace cl
{
// primitives:
template<class Iterator> struct iterator_traits;
template<class T> struct iterator_traits<T*>;
template<class Category, class T, class Distance = ptrdiff_t,
class Pointer = T*, class Reference = T&> struct iterator;

struct input_iterator_tag { };
struct output_iterator_tag { };
struct forward_iterator_tag: public input_iterator_tag { };
struct bidirectional_iterator_tag: public forward_iterator_tag { };
struct random_access_iterator_tag: public bidirectional_iterator_tag { };

// iterator operations:
template <class InputIterator, class Distance>
void advance(InputIterator& i, Distance n);
template <class InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
template <class ForwardIterator>
ForwardIterator next(ForwardIterator x,
typename std::iterator_traits<ForwardIterator>::difference_type n = 1);
template <class BidirectionalIterator>
BidirectionalIterator prev(BidirectionalIterator x,
typename std::iterator_traits<BidirectionalIterator>::difference_type n = 1);

// predefined iterators:
template <class Iterator> class reverse_iterator;
template <class Iterator1, class Iterator2>
bool operator==(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator<(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator!=(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator>(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator>=(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator<=(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
auto operator-(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y) ->decltype(y.base() - x.base());
template <class Iterator>
reverse_iterator<Iterator>
operator+(typename reverse_iterator<Iterator>::difference_type n,
          const reverse_iterator<Iterator>& x);
template <class Iterator>
reverse_iterator<Iterator> make_reverse_iterator(Iterator i);
template <class Container> class back_insert_iterator;
template <class Container>
back_insert_iterator<Container> back_inserter(Container& x);
template <class Container> class front_insert_iterator;
template <class Container>
front_insert_iterator<Container> front_inserter(Container& x);
template <class Container> class insert_iterator;
template <class Container>
insert_iterator<Container> inserter(Container& x,
                                    typename Container::iterator i);
template <class Iterator> class move_iterator;
template <class Iterator1, class Iterator2>
bool operator==(
const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator!=(
const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator<(
const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator<=(
const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator>(
const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
bool operator>=(
const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
auto operator-(
const move_iterator<Iterator1>& x,
const move_iterator<Iterator2>& y) -> decltype(x.base() - y.base());
template <class Iterator>
move_iterator<Iterator> operator+(
          typename move_iterator<Iterator>::difference_type n,
const move_iterator<Iterator>& x);
template <class Iterator>
move_iterator<Iterator> make_move_iterator(Iterator i);

// range access:
template <class C> auto begin(C& c) -> decltype(c.begin());
template <class C> auto begin(const C& c) -> decltype(c.begin());
template <class C> auto end(C& c) -> decltype(c.end());
template <class C> auto end(const C& c) -> decltype(c.end());
template <class T, size_t N> constexpr T* begin(T (&array)[N]) noexcept;
template <class T, size_t N> constexpr T* end(T (&array)[N]) noexcept;
template <class C>
constexpr auto cbegin(const C& c) noexcept(noexcept(std::begin(c)))
-> decltype(std::begin(c));
template <class C>
constexpr auto cend(const C& c) noexcept(noexcept(std::end(c)))
-> decltype(std::end(c));
template <class C> auto rbegin(C& c) -> decltype(c.rbegin());
template <class C> auto rbegin(const C& c) -> decltype(c.rbegin());
template <class C> auto rend(C& c) -> decltype(c.rend());
template <class C> auto rend(const C& c) -> decltype(c.rend());
template <class T, size_t N> reverse_iterator<T*> rbegin(T (&array)[N]);
template <class T, size_t N> reverse_iterator<T*> rend(T (&array)[N]);
template <class E> reverse_iterator<const E*> rbegin(initializer_list<E> il);
template <class E> reverse_iterator<const E*> rend(initializer_list<E> il);
template <class C> auto crbegin(const C& c) -> decltype(std::rbegin(c));
template <class C> auto crend(const C& c) -> decltype(std::rend(c));

}
```

## 3.31. 通用工具库

OpenCL C++ 实现了 C++14 标准中工具库的一部分（第 20.2 章，[utilities]）。

有关详细说明，请参阅 C++14 标准。

### 3.31.1. 头文件 `<opencl_utility>` 概要

```cpp
namespace cl
{
    template<class T>
    add_rvalue_reference_t<T> declval( );

    template <class T>
    constexpr T&& forward(typename remove_reference_t&) noexcept;
    template <class T>
    constexpr T&& forward(typename remove_reference_t&& t) noexcept;
    template <class T>
    constexpr typename remove_reference_t&& move(T&& t) noexcept;

    template<class T>
    void swap(T& a, T& b) noexcept;

    template <class T>
    constexpr conditional_t<
    is_nothrow_move_constructible<T>::value && is_copy_constructible<T>::value,
    const T&, T&&> move_if_noexcept(T& x) noexcept;
}
```

## 第 4 章 OpenCL 数值合规性

本节描述所有符合 OpenCL 的设备必须支持的 C++14 和 IEEE 754 标准的特性。

本节描述所有 OpenCL 设备必须支持的单精度浮点数功能。目前，仅要求支持单精度和半精度浮点数。双精度浮点数是可选特性。

### 4.1. 舍入模式

浮点计算可以在内部以额外精度执行，然后舍入以适应目标类型。IEEE 754 定义了四种可能的舍入模式：

- 舍入到最近偶数。
- 向正无穷方向舍入。
- 向负无穷方向舍入。
- 向零方向舍入。

*舍入到最近偶数* 目前是 OpenCL 规范对单精度和双精度运算唯一要求的舍入模式 [30]，因此也是默认舍入模式。此外，仅支持静态选择舍入模式。不支持舍入模式的静态和动态选择。

### 4.2. INF、NaN 和非规格化数

必须支持 INF 和 NaN。不要求支持信号 NaN。

单精度浮点数的非规格化数支持是可选的。作为输入传入，或由单精度浮点运算（例如 add、sub、mul、divide，以及 *数学函数、通用函数和几何函数* 中定义的函数）产生的非规格化单精度浮点数，可能被冲刷为零。

### 4.3. 浮点异常

OpenCL 中禁用浮点异常。浮点异常的结果必须与 IEEE 754 规范中未启用异常的情况相匹配。实现是否以及何时设置浮点标志或引发浮点异常是实现定义的。本标准未提供查询、清除或设置浮点标志，或捕获已引发异常的方法。由于陷阱机制不具备性能优势、不可移植，以及在向量上下文中（尤其是在异构硬件上）处理精确异常不切实际，因此不鼓励使用此类特性。

尽管如此，若实现通过标准的扩展支持此类操作，则应在初始化时清除所有异常标志，并设置异常掩码，使得算术运算引发的异常不会触发陷阱。如果底层工作被

实现；但是，实现不负责在进入内核之前重新清除标志或将异常掩码重置为默认值。也就是说，不检查标志或启用陷阱的内核可以预期其算术运算不会触发陷阱。检查标志或启用陷阱的内核负责在将控制权返回给实现之前清除标志状态并禁用所有陷阱。底层工作项（以及任何附带的局浮点状态）是否以及何时被重用是由实现定义的。

表达式 math_errorhandling 和 MATH_ERR_EXCEPT 保留供本标准使用，但未定义。使用浮点异常支持扩展本规范的实现应依据 ISO/IEC 9899:TC2 定义 math_errorhandling 和 MATH_ERR_EXCEPT。

## 4.4. 以 ULP 表示的相对误差

本节讨论以 ulp（最后一位单位）定义的最大相对误差。加法、减法、乘法、融合乘加以及整数与单精度浮点格式之间的转换符合 IEEE 754 标准，因此是正确的舍入。浮点格式之间的转换以及*转换库*一节中指定的显式转换必须正确舍入。

ULP 定义如下：

如果 x 是位于两个有限连续浮点数 a 和 b 之间但不等于其中任何一个的实数，则 ulp(x) = |b - a|；否则，ulp(x) 是离 x 最近的两个不相等有限浮点数之间的距离。此外，ulp(NaN) 为 NaN。

*出处：经 Jean-Michel Muller 同意采用此定义，并对零处的行为作了轻微澄清。*

Jean-Michel Muller. 论 ulp(x) 的定义. RR-5504, INRIA. 2005, pp.16. <inria-00070503> 当前托管于 https://hal.inria.fr/inria-00070503/document.

单精度内置数学函数的 ULP 值 [31] 表描述了以 ULP 值给出的单精度浮点运算的最小精度。用于计算算术运算 ULP 值的参考值是无限精确的结果。

表 35. 单精度内置数学函数的 ULP 值

| 函数 | 最小精度 - ULP 值 [32] |
| --- | --- |
| x + y | 正确舍入 |
| x - y | 正确舍入 |
| x * y | 正确舍入 |
| 1.0 / x | <= 2.5 ulp |
| x / y | <= 2.5 ulp |
| acos | <= 4 ulp |
| acospi | <= 5 ulp |
| asin | <= 4 ulp |
| asinpi | <= 5 ulp |
| atan | <= 5 ulp |
| atan2 | <= 6 ulp |
| atanpi | <= 5 ulp |
| atan2pi | <= 6 ulp |
| acosh | <= 4 ulp |
| asinh | <= 4 ulp |
| atanh | <= 5 ulp |
| cbrt | <= 2 ulp |
| ceil | 正确舍入 |
| copysign | 0 ulp |
| cos | <= 4 ulp |
| cosh | <= 4 ulp |
| cospi | <= 4 ulp |
| erfc | <= 16 ulp |
| erf | <= 16 ulp |
| exp | <= 3 ulp |
| exp2 | <= 3 ulp |
| exp10 | <= 3 ulp |
| expm1 | <= 3 ulp |
| fabs | 0 ulp |
| fdim | 正确舍入 |
| floor | 正确舍入 |
| fma | 正确舍入 |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | 正确舍入 |
| frexp | 0 ulp |
| hypot | <= 4 ulp |
| ilogb | 0 ulp |
| ldexp | 正确舍入 |
| log | <= 3 ulp |
| log2 | <= 3 ulp |
| log10 | <= 3 ulp |
| log1p | <= 2 ulp |
| logb | 0 ulp |
| mad | 实现为正确舍入的 fma，或实现为乘法后接加法，两者均为正确舍入 |
| maxmag | 0 ulp |
| minmag | 0 ulp |
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 16 ulp |
| pown(x, y) | <= 16 ulp |
| powr(x, y) | <= 16 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | 正确舍入 |
| rootn | <= 16 ulp |
| round | 正确舍入 |
| rsqrt | <= 2 ulp |
| sin | <= 4 ulp |
| sincos | 正弦和余弦值 <= 4 ulp |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | <= 3 ulp |
| tan | <= 5 ulp |
| tanh | <= 5 ulp |
| tanpi | <= 6 ulp |
| tgamma | <= 16 ulp |
| trunc | 正确舍入 |
| native_math::cos | 实现定义 |
| native_math::divide | 实现定义 |
| native_math::exp | 实现定义 |
| native_math::exp2 | 实现定义 |
| native_math::exp10 | 实现定义 |
| native_math::log | 实现定义 |
| native_math::log2 | 实现定义 |
| native_math::log10 | 实现定义 |
| native_math::powr | 实现定义 |
| native_math::recip | 实现定义 |
| native_math::rsqrt | 实现定义 |
| native_math::sin | 实现定义 |
| native_math::sqrt | 实现定义 |
| native_math::tan | 实现定义 |

嵌入式配置下单精度内置数学函数的 ULP 值表描述了以 ULP 值给出的嵌入式配置下单精度浮点运算的最小精度。用于计算算术运算 ULP 值的参考值是无限精确的结果。

*表 36. 嵌入式配置下单精度内置数学函数的 ULP 值*

| 函数 | 最小精度 - ULP 值 [32] |
| --- | --- |
| x + y | 正确舍入 |
| x - y | 正确舍入 |
| x * y | 正确舍入 |
| 1.0 / x | <= 3 ulp |
| x / y | <= 3 ulp |
| acos | <= 4 ulp |
| acospi | <= 5 ulp |
| asin | <= 4 ulp |
| asinpi | <= 5 ulp |
| atan | <= 5 ulp |
| atan2 | <= 6 ulp |
| atanpi | <= 5 ulp |
| atan2pi | <= 6 ulp |
| acosh | <= 4 ulp |
| asinh | <= 4 ulp |
| atanh | <= 5 ulp |
| cbrt | <= 4 ulp |
| ceil | 正确舍入 |
| copysign | 0 ulp |
| cos | <= 4 ulp |
| cosh | <= 4 ulp |
| cospi | <= 4 ulp |
| erfc | <= 16 ulp |
| erf | <= 16 ulp |
| exp | <= 4 ulp |
| exp2 | <= 4 ulp |
| exp10 | <= 4 ulp |
| expm1 | <= 4 ulp |
| fabs | 0 ulp |
| fdim | 正确舍入 |
| floor | 正确舍入 |
| fma | 正确舍入 |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | 正确舍入 |
| frexp | 0 ulp |
| hypot | <= 4 ulp |
| ilogb | 0 ulp |
| ldexp | 正确舍入 |
| log | <= 4 ulp |
| log2 | <= 4 ulp |
| log10 | <= 4 ulp |
| log1p | <= 4 ulp |
| logb | 0 ulp |
| mad | 允许任意值（无限 ulp） |
| maxmag | 0 ulp |
| minmag | 0 ulp |
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 16 ulp |
| pown(x, y) | <= 16 ulp |
| powr(x, y) | <= 16 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | 正确舍入 |
| rootn | <= 16 ulp |
| round | 正确舍入 |
| rsqrt | <= 4 ulp |
| sin | <= 4 ulp |
| sincos | 正弦和余弦值 <= 4 ulp |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | <= 4 ulp |
| tan | <= 5 ulp |
| tanh | <= 5 ulp |
| tanpi | <= 6 ulp |
| tgamma | <= 16 ulp |
| trunc | 正确舍入 |
| half_cos | <= 8192 ulp |
| half_divide | <= 8192 ulp |
| half_exp | <= 8192 ulp |
| half_exp2 | <= 8192 ulp |
| half_exp10 | <= 8192 ulp |
| half_log | <= 8192 ulp |
| half_log2 | <= 8192 ulp |
| half_log10 | <= 8192 ulp |
| half_powr | <= 8192 ulp |
| half_recip | <= 8192 ulp |
| half_rsqrt | <= 8192 ulp |
| half_sin | <= 8192 ulp |
| half_sqrt | <= 8192 ulp |
| half_tan | <= 8192 ulp |
| native_math::cos | 实现定义 |
| native_math::divide | 实现定义 |
| native_math::exp | 实现定义 |
| native_math::exp2 | 实现定义 |
| native_math::exp10 | 实现定义 |
| native_math::log | 实现定义 |
| native_math::log2 | 实现定义 |
| native_math::log10 | 实现定义 |
| native_math::powr | 实现定义 |
| native_math::recip | 实现定义 |
| native_math::rsqrt | 实现定义 |
| native_math::sin | 实现定义 |
| native_math::sqrt | 实现定义 |
| native_math::tan | 实现定义 |

在编译或构建 OpenCL 程序时指定 -cl-unsafe-math-optimizations 编译器选项的情况下，带有不安全数学优化的单精度内置数学函数的 ULP 值表描述了常用单精度浮点运算以 ULP 值给出的最小精度。对于派生实现，推导中使用的运算本身可以根据带有不安全数学优化的单精度内置数学函数的 ULP 值表进行放宽。指定 -cl-unsafe-math-optimizations 编译器选项时，带有不安全数学优化的单精度内置数学函数的 ULP 值表中未定义的数学函数的最小精度，在完整配置下运行时如单精度内置数学函数的 ULP 值表所定义，在嵌入式配置下运行时如嵌入式配置下单精度内置数学函数的 ULP 值表所定义。用于计算算术运算 ULP 值的参考值是无限精确的结果。

表 37. 完整配置和嵌入式配置下带有不安全数学优化的单精度内置数学函数的 ULP 值

| 函数 | 最小精度 - ULP 值 [32] |
| --- | --- |
| 1.0 / x | 完整配置下，x 在 2^-126 到 2^126 的范围内时 <= 2.5 ulp；嵌入式配置下 <= 3 ulp。 |
| x / y | 完整配置下，x 在 2^-62 到 2^62 的范围内且 y 在 2^-62 到 2^62 的范围内时 <= 2.5 ulp；嵌入式配置下 <= 3 ulp。 |
| acos(x) | <= 4096 ulp |
| acospi(x) | 实现为 acos(x) * M_PI_F。对于非派生实现，误差 <= 8192 ulp。 |
| asin(x) | <= 4096 ulp |
| asinpi(x) | 实现为 asin(x) * M_PI_F。对于非派生实现，误差 <= 8192 ulp。 |
| atan(x) | <= 4096 ulp |
| atan2(y, x) | 当 x > 0 时实现为 atan(y/x)，当 x < 0 且 y > 0 时实现为 atan(y/x) + M_PI_F，当 x < 0 且 y < 0 时实现为 atan(y/x) - M_PI_F。 |
| atanpi(x) | 实现为 atan(x) * M_1_PI_F。对于非派生实现，误差 <= 8192 ulp。 |



| 函数 | 最小精度 - ULP 值 [32] |
|---|---|
| atan2pi(y, x) | 实现为 atan2(y, x) * M_1_PI_F。对于非派生实现，误差 <= 8192 ulp。 |
| acosh(x) | 实现为 log(x + sqrt(x*x - 1))。 |
| asinh(x) | 实现为 log(x + sqrt(x*x + 1))。 |
| atanh(x) | 定义于 x 在定义域 (-1, 1) 内。对于 x 在 [-2^-10, 2^-10] 内，实现为 x。对于 x 在 [-2^-10, 2^-10] 之外，实现为 0.5f * log((1.0f + x) / (1.0f - x))。对于非派生实现，误差 <= 8192 ulp。 |
| cbrt(x) | 实现为 rootn(x, 3)。对于非派生实现，误差 <= 8192 ulp。 |
| cos(x) | 对于 x 在定义域 [-π, π] 内，最大绝对误差 <= 2^-11，其他情况下更大。 |
| cosh(x) | 定义于 x 在定义域 [-88, 88] 内，实现为 0.5f * ( exp(x) + exp(-x) )。对于非派生实现，误差 <= 8192 ULP。 |
| cospi(x) | 对于 x 在定义域 [-1, 1] 内，最大绝对误差 <= 2^-11，其他情况下更大。 |
| exp(x) | 完整配置下 <= 3 + floor( fabs(2 * x) ) ulp，嵌入式配置下 <= 4 ulp。 |
| exp2(x) | 完整配置下 <= 3 + floor( fabs(2 * x) ) ulp，嵌入式配置下 <= 4 ulp。 |
| exp10(x) | 派生实现将其实现为 exp2(x * log2(10))。对于非派生实现，误差 <= 8192 ulp。 |
| expm1(x) | 派生实现将其实现为 exp(x) - 1。对于非派生实现，误差 <= 8192 ulp。 |
| log(x) | 对于 x 在定义域 [0.5, 2] 内，最大绝对误差 <= 2^-21；否则，完整配置下最大误差 <=3 ulp，嵌入式配置下 <= 4 ulp |
| log2(x) | 对于 x 在定义域 [0.5, 2] 内，最大绝对误差 <= 2^-21；否则，完整配置下最大误差 <=3 ulp，嵌入式配置下 <= 4 ulp |
| log10(x) | 对于 x 在定义域 [0.5, 2] 内，最大绝对误差 <= 2^-21；否则，完整配置下最大误差 <=3 ulp，嵌入式配置下 <= 4 ulp |
| log1p(x) | 派生实现将其实现为 log(x + 1)。对于非派生实现，误差 <= 8192 ulp。 |
| pow(x, y) | 当 x = 0 且 y = 0 时未定义。当 x < 0 且 y 为非整数时未定义。当 x < 0 且 y 在定义域 [-2^24, 2^24] 之外时未定义。对于 x > 0，或 x < 0 且 y 为偶数的情况，派生实现将其实现为 exp2( y * log2( fabs(x) ) )。对于 x < 0 且 y 为奇数的情况，派生实现将其实现为 -exp2( y * log2( fabs(x) ) ) [33]。对于 x == 0 且 y 非零的情况，派生实现返回零。对于非派生实现，误差 <= 8192 ULP。 |
| pown(x, y) | 仅对 y 的整数值定义。当 x = 0 且 y = 0 时未定义。对于 x >= 0，或 x < 0 且 y 为偶数的情况，派生实现将其实现为 exp2( y * log2( fabs(x) ) )。对于 x < 0 且 y 为奇数的情况，派生实现将其实现为 -exp2( y * log2( fabs(x) ) )。对于非派生实现，误差 <= 8192 ulp。 |
| powr(x, y) | 仅对 x >= 0 定义。当 x = 0 且 y = 0 时未定义。派生实现将其实现为 exp2( y * log2(x) )。对于非派生实现，误差 <= 8192 ulp。 |
| rootn(x, y) | 当 y 非零时，对 x > 0 定义；派生实现将该情况实现为 exp2( log2(x) / y )。当 y 为奇数时，对 x < 0 定义；派生实现将该情况实现为 -exp2( log2(-x) / y )。当 y > 0 时，对 x = +/-0 定义；派生实现在该情况下将返回 +0。对于非派生实现，误差 <= 8192 ULP。 |
| sin(x) | 对于 x 在定义域 [-π, π] 内，最大绝对误差 <= 2^-11，其他情况下更大。 |
| sincos(x) | ULP 值如 sin(x) 和 cos(x) 所定义。 |
| sinh(x) | 定义于 x 在定义域 [-88, 88] 内。对于 x 在 [-2^-10, 2^-10] 内，派生实现实现为 x。对于 x 在 [-2^-10, 2^-10] 之外，派生实现实现为 0.5f * ( exp(x) - exp(-x) )。对于非派生实现，误差 <= 8192 ULP。 |
| sinpi(x) | 对于 x 在定义域 [-1, 1] 内，最大绝对误差 <= 2^-11，其他情况下更大。 |
| tan(x) | 派生实现将其实现为 sin(x) * ( 1.0f / cos(x) )。对于非派生实现，误差 <= 8192 ulp。 |
| tanh(x) | 定义于 x 在定义域 [-88, 88] 内。对于 x 在 [-2^-10, 2^-10] 内，派生实现实现为 x。对于 x 在 [-2^-10, 2^-10] 之外，派生实现实现为 ( exp(x) - exp(-x) ) / ( exp(x) + exp(-x) )。对于非派生实现，误差 <= 8192 ULP。 |
| tanpi(x) | 派生实现将其实现为 tan(x * M_PI_F)。对于非派生实现，当 x 在定义域 [-1, 1] 内时，误差 <= 8192 ulp。 |
| x * y + z | 实现为正确舍入的 fma，或实现为一个乘法和一个加法，二者均为正确舍入。 |

“双精度内置数学函数的 ULP 值”表以 ULP 值形式描述了双精度浮点算术运算的最小精度。用于计算算术运算 ULP 值的参考值是无限精确的结果。

### 表 38. 双精度内置数学函数的 ULP 值

| 函数 | 最小精度 - ULP 值 [32] |
|---|---|
| x + y | 正确舍入 |
| x - y | 正确舍入 |
| x * y | 正确舍入 |
| 1.0 / x | 正确舍入 |
| x / y | 正确舍入 |
| acos | <= 4 ulp |
| acospi | <= 5 ulp |
| asin | <= 4 ulp |
| asinpi | <= 5 ulp |
| atan | <= 5 ulp |
| atan2 | <= 6 ulp |
| atanpi | <= 5 ulp |
| atan2pi | <= 6 ulp |
| acosh | <= 4 ulp |
| asinh | <= 4 ulp |
| atanh | <= 5 ulp |
| cbrt | <= 2 ulp |
| ceil | 正确舍入 |
| copysign | 0 ulp |
| cos | <= 4 ulp |
| cosh | <= 4 ulp |
| cospi | <= 4 ulp |
| erfc | <= 16 ulp |
| erf | <= 16 ulp |
| exp | <= 3 ulp |
| exp2 | <= 3 ulp |
| exp10 | <= 3 ulp |
| expm1 | <= 3 ulp |
| fabs | 0 ulp |
| fdim | 正确舍入 |
| floor | 正确舍入 |
| fma | 正确舍入 |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | 正确舍入 |
| frexp | 0 ulp |
| hypot | <= 4 ulp |
| ilogb | 0 ulp |
| ldexp | 正确舍入 |
| log | <= 3 ulp |
| log2 | <= 3 ulp |
| log10 | <= 3 ulp |
| log1p | <= 2 ulp |
| logb | 0 ulp |
| mad | 实现为正确舍入的 fma，或实现为一个乘法后接一个加法，二者均为正确舍入 |
| maxmag | 0 ulp |
| minmag | 0 ulp |
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 16 ulp |
| pown(x, y) | <= 16 ulp |
| powr(x, y) | <= 16 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | 正确舍入 |
| rootn | <= 16 ulp |
| round | 正确舍入 |
| rsqrt | <= 2 ulp |
| sin | <= 4 ulp |
| sincos | 正弦和余弦值 <= 4 ulp |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | 正确舍入 |
| tan | <= 5 ulp |
| tanh | <= 5 ulp |
| tanpi | <= 6 ulp |
| tgamma | <= 16 ulp |
| trunc | 正确舍入 |

“半精度内置数学函数的 ULP 值”表以 ULP 值形式描述了半精度浮点算术运算的最小精度。用于计算算术运算 ULP 值的参考值是无限精确的结果。

### 表 39. 半精度内置数学函数的 ULP 值

| 函数 | 最小精度 - ULP 值 [32] |
|---|---|
| x + y | 正确舍入 |
| x - y | 正确舍入 |
| x * y | 正确舍入 |
| 1.0 / x | 正确舍入 |
| x / y | 正确舍入 |
| acos | <= 2 ulp |
| acospi | <= 2 ulp |
| asin | <= 2 ulp |
| asinpi | <= 2 ulp |
| atan | <= 2 ulp |
| atan2 | <= 2 ulp |
| atanpi | <= 2 ulp |
| atan2pi | <= 2 ulp |
| acosh | <= 2 ulp |
| asinh | <= 2 ulp |
| atanh | <= 2 ulp |
| cbrt | <= 2 ulp |
| ceil | 正确舍入 |
| copysign | 0 ulp |
| cos | <= 2 ulp |
| cosh | <= 2 ulp |
| cospi | <= 2 ulp |
| erfc | <= 4 ulp |
| erf | <= 4 ulp |
| exp | <= 2 ulp |
| exp2 | <= 2 ulp |
| exp10 | <= 2 ulp |
| expm1 | <= 2 ulp |
| fabs | 0 ulp |
| fdim | 正确舍入 |
| floor | 正确舍入 |
| fma | 正确舍入 |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | 正确舍入 |
| frexp | 0 ulp |
| hypot | <= 2 ulp |
| ilogb | 0 ulp |
| ldexp | 正确舍入 |
| log | <= 2 ulp |
| log2 | <= 2 ulp |
| log10 | <= 2 ulp |
| log1p | <= 2 ulp |
| logb | 0 ulp |
| mad | 实现为正确舍入的 fma，或实现为一个乘法后接一个加法，二者均为正确舍入 |
| maxmag | 0 ulp |
| minmag | 0 ulp |




| 函数 | 最小精度 - ULP 值 [32] |
|---|---|
| modf | 0 ulp |
| nan | 0 ulp |
| nextafter | 0 ulp |
| pow(x, y) | <= 4 ulp |
| pown(x, y) | <= 4 ulp |
| powr(x, y) | <= 4 ulp |
| remainder | 0 ulp |
| remquo | 0 ulp |
| rint | 正确舍入 |
| rootn | <= 4 ulp |
| round | 正确舍入 |
| rsqrt | <= 1 ulp |
| sin | <= 2 ulp |
| sincos | 正弦和余弦值均 <= 2 ulp |
| sinh | <= 2 ulp |
| sinpi | <= 2 ulp |
| sqrt | 正确舍入 |
| tan | <= 2 ulp |
| tanh | <= 2 ulp |
| tanpi | <= 2 ulp |
| tgamma | <= 4 ulp |
| trunc | 正确舍入 |

## 4.5. 边界情况行为

数学函数的边界情况行为（参见 *Math Functions* 章节）应符合 ISO/IEC 9899:TC2 的 F.9 节和 G.6 节，除非在 *Additional Requirements Beyond ISO/IEC 9899:TC2* 章节中另有说明。

### 4.5.1. 超出 ISO/IEC 9899:TC2 的额外要求

返回 NaN 且拥有一个以上 NaN 操作数的函数应当返回其中一个 NaN 操作数。返回 NaN 操作数的函数可能会使 NaN 静默，如果它是一个信号 NaN。非信号 NaN 应被转换为非信号 NaN。信号 NaN 应被转换为 NaN，并应当被转换为非信号 NaN。其余 NaN 载荷位或 NaN 的符号如何转换是未定义的。

对于 ISO/IEC 9899:TC2 的 *section F.9*、*Additional Requirements Beyond ISO/IEC 9899:TC2* 章节以及下文 *Edge Case Behavior in Flush To Zero Mode* 章节（以及其他浮点精度的类似章节）规定了结果的数值，通常的舍入误差容忍（参见 *Relative Error as ULPs* 章节）或冲刷行为（参见 *Edge Case Behavior in Flush To Zero Mode* 章节）不应适用。这些数值应产生确切规定的结果，且仅此而已。当使用 $\pm$ 符号时，符号应被保留。例如，$\sin(\pm 0) = \pm 0$ 应解释为 $\sin(+0)$ 是 $+0$ 且 $\sin(-0)$ 是 $-0$。

- acospi( 1 ) = +0.
- acospi( x ) 在 | x | > 1 时返回 NaN.
- asinpi( $\pm$ 0 ) = $\pm$ 0.
- asinpi( x ) 在 | x | > 1 时返回 NaN.
- atanpi( $\pm$ 0 ) = $\pm$ 0.
- atanpi( $\pm$ $\infty$ ) = $\pm$ 0.5.
- atan2pi( $\pm$ 0, -0 ) = $\pm$ 1.
- atan2pi( $\pm$ 0, +0 ) = $\pm$ 0.
- atan2pi( $\pm$ 0, x ) 在 x < 0 时返回 $\pm$ 1.
- atan2pi( $\pm$ 0, x ) 在 x > 0 时返回 $\pm$ 0.
- atan2pi( y, $\pm$ 0 ) 在 y < 0 时返回 -0.5.
- atan2pi( y, $\pm$ 0 ) 在 y > 0 时返回 0.5.
- atan2pi( $\pm$ y, -$\infty$ ) 在对有限 y > 0 时返回 $\pm$ 1.
- atan2pi( $\pm$ y, +$\infty$ ) 在对有限 y > 0 时返回 $\pm$ 0.
- atan2pi( $\pm$ $\infty$, x ) 在对有限 x 时返回 $\pm$ 0.5.
- atan2pi( $\pm$ $\infty$, -$\infty$ ) 返回 $\pm$ 0.75.
- atan2pi( $\pm$ $\infty$, +$\infty$ ) 返回 $\pm$ 0.25.
- ceil( -1 < x < 0 ) 返回 -0.
- cospi( $\pm$ 0 ) 返回 1
- cospi( n + 0.5 ) 对于任何整数 n（只要 n + 0.5 可表示）均为 + 0.
- cospi( $\pm$ $\infty$ ) 返回一个 NaN.
- exp10( $\pm$ 0 ) 返回 1.
- exp10( -$\infty$ ) 返回 +0.
- exp10( +$\infty$ ) 返回 +$\infty$.
- distance( x, y ) 计算从 x 到 y 的距离，而不发生溢出或因下溢导致的精度异常损失.
- fdim( any, NaN ) 返回 NaN.
- fdim( NaN, any ) 返回 NaN.
- fmod( $\pm$ 0, NaN ) 返回 NaN.
- frexp( +$\infty$, exp ) 返回 $\pm$ $\infty$ 并在 exp 中存储 0.
- frexp( NaN, exp ) 返回该 NaN 并在 exp 中存储 0.
- `fract( x, iptr )` 不得返回大于或等于 1.0 的值，也不得返回小于 0 的值.
- `fract( +0, iptr )` 返回 +0 并在 `iptr` 中为 +0.
- `fract( -0, iptr )` 返回 -0 并在 `iptr` 中为 -0.
- `fract( +inf, iptr )` 返回 +0 并在 `iptr` 中为 `+inf`.
- `fract( -inf, iptr )` 返回 -0 并在 `iptr` 中为 `-inf`.
- `fract( NaN, iptr )` 返回该 NaN 并在 `iptr` 中为 NaN.
- `length` 计算向量的长度，而不发生溢出或因下溢导致的精度异常损失.
- `lgamma_r( x, signp )` 如果 `x` 为零或负整数，则在 `signp` 中返回 0.
- `nextafter( -0, y > 0 )` 返回最小的正非规格化值.
- `nextafter( +0, y < 0 )` 返回最小的负非规格化值.
- `normalize` 应将向量缩减为单位长度，指向相同方向，而不发生溢出或因下溢导致的精度异常损失.
- `normalize( v )` 如果 `v` 的所有元素均为零，则返回 `v`.
- `normalize( v )` 如果任何元素为 NaN，则返回充满 NaN 的向量.
- 如果 `v` 中任何元素为无穷大，`normalize( v )` 的行为应如下：就好像 `v` 中的元素被替换为以下形式：

```
for( i = 0; i < sizeof(v) / sizeof(v[0] ); i++ )
	v[i] = isinf(v[i] ) ? copysign(1.0, v[i]) : 0.0 * v[i];
```

- `pow( ±0, -∞ )` 返回 `+∞`
- `pown( x, 0 )` 对于任何 `x`（即使是零、NaN 或无穷大）均为 1.
- `pown( ±0, n )` 对于奇数 n < 0 为 `±∞`.
- `pown( ±0, n )` 对于偶数 n < 0 为 `+∞`.
- `pown( ±0, n )` 对于偶数 n > 0 为 `+0`.
- `pown( ±0, n )` 对于奇数 n > 0 为 `±0`.
- `powr( x, ±0 )` 对于有限 x > 0 为 1.
- `powr( ±0, y )` 对于有限 y < 0 为 `+∞`.
- `powr( ±0, -∞ )` 为 `+∞`.
- `powr( ±0, y )` 对于 y > 0 为 `+0`.
- `powr( +1, y )` 对于有限 y 为 1.
- `powr( x, y )` 对于 x < 0 返回 NaN.
- `powr( ±0, ±0 )` 返回 NaN.
- `powr( +∞, ±0 )` 返回 NaN.
- `powr( +1, ±∞ )` 返回 NaN.
- powr( x, NaN ) 对于 x >= 0 返回该 NaN.
- powr( NaN, y ) 返回该 NaN.
- rint( -0.5 <= x < 0 ) 返回 -0.
- remquo(x, y, &quo) 如果 x 是 ±∞，或者 y 是 0 且另一个参数是非-NaN，或者任一参数是 NaN，则返回 NaN 并在 quo 中为 0.
- rootn( ±0, n ) 对于奇数 n < 0 为 ±∞.
- rootn( ±0, n ) 对于偶数 n < 0 为 +∞.
- rootn( ±0, n ) 对于偶数 n > 0 为 +0.
- rootn( ±0, n ) 对于奇数 n > 0 为 ±0.
- rootn( x, n ) 对于 x < 0 且 n 为偶数返回一个 NaN.
- rootn( x, 0 ) 返回一个 NaN.
- round( -0.5 < x < 0 ) 返回 -0.
- sinpi( ±0 ) 返回 ±0.
- sinpi( +n ) 对于正整数 n 返回 +0.
- sinpi( -n ) 对于负整数 n 返回 -0.
- sinpi( ±∞ ) 返回一个 NaN.
- tanpi( ±0 ) 返回 ±0.
- tanpi( ±∞ ) 返回一个 NaN.
- tanpi( n ) 对于偶数整数 n 为 copysign( 0.0, n ).
- tanpi( n ) 对于奇数整数 n 为 copysign( 0.0, -n ).
- tanpi( n + 0.5 ) 对于偶数整数 n 为 +∞（假设 n + 0.5 可表示）.
- tanpi( n + 0.5 ) 对于奇数整数 n 为 -∞（假设 n + 0.5 可表示）.
- trunc( -1 < x < 0 ) 返回 -0.

### 4.5.2. ISO/IEC 9899: TC2 行为的变更

modf 的行为好像是通过以下方式实现的：

```
gentype modf( gentype value, gentype *iptr )
{
    *iptr = trunc( value );
    return copysign( isinf( value ) ? 0.0 : value - *iptr, value );
}
```

无论调用者处于何种舍入模式，rint 始终按照向最近偶数舍入模式进行舍入。

### 4.5.3. 冲刷至零模式下的边界情况行为

如果非规格化数被冲刷至零，则函数可能返回以下四种结果之一：

1. 非冲刷至零模式下的任何符合标准的结果.
2. 如果第 1 点给出的结果在舍入前是非规格化的，它可能被冲刷至零.
3. 如果其中一个或多个非规格化操作数被冲刷至零，则函数可能返回任何非冲刷的符合标准的结果.
4. 如果第 3 点的结果在舍入前是非规格化的，结果可能被冲刷至零.

在上述每种情况下，如果操作数或结果被冲刷至零，则零的符号是未定义的.

如果非规格化数被冲刷至零，设备可以选择遵循 *Additional Requirements Beyond ISO/IEC 9899:TC2* 章节中列出的 nextafter 边界情况，而不是以下列出的边界情况：

- **nextafter** ( +最小规格化值, y < +最小规格化值 ) = +0.
- **nextafter** (-最小规格化值, y > -最小规格化值 ) = -0.
- **nextafter** (-0, y > 0 ) 返回最小的正规格化值.
- **nextafter** ( +0, y < 0 ) 返回最小的负规格化值.

为了清晰起见，非规格化数（subnormals）或 denormals 定义为范围 0 < x < `TYPE_MIN` 和 -`TYPE_MIN` < x < -0 中可表示数字的集合。它们不包括 ±0。如果一个非零数字在归一化后，其二进制指数小于 (`TYPE_MIN_EXP` - 1)，则称该数字在舍入前是非规格化的。 [35]





# 第5章. 图像寻址与过滤

设 w、h 和 d 分别为图像以像素为单位的宽度、高度（对于一维图像数组则为图像数组大小）和深度（对于二维图像数组则为图像数组大小）。设指定给 `image::read` 的坐标 coord.xy（也称为 (s,t)）或 coord.xyz（也称为 (s,t,r)）为坐标值。`image::read` 中指定的采样器用于确定如何采样图像并返回相应的颜色值。

### 5.1. 图像坐标

这会影响图像坐标的解释。如果指定给 `image::read` 的图像坐标是经过归一化的（如采样器中所规定），则 s、t 和 r 坐标值分别乘以 w、h 和 d，以生成未归一化的坐标值。对于图像数组，指定给 `image::read` 的图像数组坐标（即一维图像数组中的 t 或二维图像数组中的 r）始终必须是未归一化的图像坐标值。

设 (u,v,w) 表示未归一化的图像坐标值。

### 5.2. 寻址与过滤模式

首先，我们将描述当寻址模式既不是 `addressing_mode::repeat` 也不是 `addressing_mode::mirrored_repeat` 时，如何应用寻址和过滤模式来生成从图像中读取的适当采样位置。

在生成图像坐标 (u,v,w) 之后，我们应用适当的寻址和过滤模式，以生成从图像中读取的适当采样位置。

如果 (u,v,w) 中的值为 INF 或 NaN，则 `image::read` 的行为未定义。

#### 5.2.1. filtering_mode::nearest

当过滤模式为 `filtering_mode::nearest` 时，获取图像中与 (u,v,w) 指定的位置最近（按曼哈顿距离计算）的图像元素。这意味着位置 (i,j,k) 处的图像元素成为图像元素值，其中

```
i = address_mode(int)floor(u)
j = address_mode(int)floor(v)
k = address_mode(int)floor(w)
```

对于三维图像，位置 (i, j, k) 处的图像元素成为颜色值。对于二维图像，位置 (i, j) 处的图像元素成为颜色值。

下表描述了 `address_mode` 函数。

表 40. 用于生成体素位置的寻址模式

| 寻址模式 | address_mode(coord) 的结果 |
|---|---|
| `clamp_to_edge` | `clamp (coord, 0, size - 1)` |
| `clamp` | `clamp (coord, -1, size)` |
| `none` | `Coord` |

“用于生成体素位置的寻址模式”表中的 size 项对于 u 为 w_t，对于 v 为 h_t，对于 w 为 d_t。

“用于生成体素位置的寻址模式”表中使用的 clamp 函数定义如下：

```
clamp(a, b, c) = return(a<b)?b : ((a>c)?c : a)
```

如果选定的体素位置 (i,j,k) 指向图像外部的某个位置，则使用边界颜色作为该体素的值。

#### 5.2.2. filtering_mode::linear

当过滤模式为 `filtering_mode::linear` 时，对于二维图像，选取 2 x 2 的图像元素正方形；对于三维图像，选取 2 x 2 x 2 的图像元素立方体。该 2 x 2 正方形或 2 x 2 x 2 立方体通过以下方式获取。

设

```
i0 = address_mode((int)floor(u - 0.5))
j0 = address_mode((int)floor(v - 0.5))
k0 = address_mode((int)floor(w - 0.5))
i1 = address_mode((int)floor(u - 0.5) + 1)
j1 = address_mode((int)floor(v - 0.5) + 1)
k1 = address_mode((int)floor(w - 0.5) + 1)
a = frac(u - 0.5)
b = frac(v - 0.5)
c = frac(w - 0.5)
```

其中 frac(x) 表示 x 的小数部分，计算方式为 x - floor(x)。

对于三维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*(1-c)*T_{i0,j0,k0}
  + a*(1-b)*(1-c)*T_{i1,j0,k0}
  + (1-a)*b*(1-c)*T_{i0,j1,k0}
  + a*b*(1-c)*T_{i1,j1,k0}
  + (1-a)*(1-b)*c*T_{i0,j0,k1}
  + a*(1-b)*c*T_{i1,j0,k1}
  + (1-a)*b*c*T_{i0,j1,k1}
  + a*b*c*T_{i1,j1,k1}
```

其中 T_ijk 是三维图像中位置 (i,j,k) 处的图像元素。

对于二维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*T_{i0,j0}
  + a*(1-b)*T_{i1,j0}
  + (1-a)*b*T_{i0,j1}
  + a*b*T_{i1,j1}
```

其中 T_{ij} 是二维图像中位置 (i,j) 处的图像元素。

如果上述公式中选取的任何 T_{ijk} 或 T_{ij} 指向图像外部的某个位置，则使用边界颜色作为 T_{ijk} 或 T_{ij} 的颜色值。

如果图像通道类型为 `CL_FLOAT` 或 `CL_HALF_FLOAT`，且图像元素 T_{ijk} 或 T_{ij} 中有任何一个为 INF 或 NaN，则内置图像读取函数的行为未定义。

现在，我们将讨论当寻址模式为 `addressing_mode::repeat` 时，如何应用寻址和过滤模式来生成从图像中读取的适当采样位置。

##### 5.2.3. filtering_mode::nearest

当过滤模式为 `filtering_mode::nearest` 时，位置 (i,j,k) 处的图像元素成为图像元素值，其中 i、j 和 k 计算如下

```
u = (s - floor(s)) * w_t
i = ((int) floor(u))
if (i > w_t - 1)
    i = i - w_t
v = (t - floor(t)) * h_t
j = ((int) floor(v))
if (j > h_t - 1)
    j = j - h_t
w = (r - floor(r)) * d_t
k = ((int) floor(w))
if (k > d_t - 1)
    k = k - d_t
```

对于三维图像，位置 (i, j, k) 处的图像元素成为颜色值。对于二维图像，位置 (i, j) 处的图像元素成为颜色值。

##### 5.2.4. filtering_mode::linear

当过滤模式为 `filtering_mode::linear` 时，对于二维图像，选取 2 x 2 的图像元素正方形；对于三维图像，选取 2 x 2 x 2 的图像元素立方体。该 2 x 2 正方形或 2 x 2 x 2 立方体通过以下方式获取。

设

```
u = (s - floor(s)) * w_t
i0 = (int)floor(u - 0.5)
i1 = i0 + 1
if(i0<0)
    i0 = w_t + i0
if(i1>w_t - 1)
    i1 = i1 - w_t
v = (t - floor(t)) * h_t
j0 = (int)floor(v - 0.5)
j1 = j0 + 1
if(j0<0)
    j0 = h_t + j0
if(j1>h_t - 1)
    j1 = j1 - h_t
w = (r - floor(r)) * d_t
k0 = (int)floor(w - 0.5)
k1 = k0 + 1
if(k0<0)
    k0 = d_t + k0
if(k1>d_t - 1)
    k1 = k1 - d_t
a = frac(u - 0.5)
b = frac(v - 0.5)
c = frac(w - 0.5)
```

其中 frac(x) 表示 x 的小数部分，计算方式为 x - floor(x)。

对于三维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*(1-c)*T_{i0j0k0}
  + a*(1-b)*(1-c)*T_{i1j0k0}
  + (1-a)*b*(1-c)*T_{i0j1k0}
  + a*b*(1-c)*T_{i1j1k0}
  + (1-a)*(1-b)*c*T_{i0j0k1}
  + a*(1-b)*c*T_{i1j0k1}
  + (1-a)*b*c*T_{i0j1k1}
  + a*b*c*T_{i1j1k1}
```

其中 T_{ijk} 是三维图像中位置 (i,j,k) 处的图像元素。

对于二维图像，图像元素值通过以下方式计算

```
T = (1-a)*(1-b)*T_{i0j0}
  + a*(1-b)*T_{i1j0}
  + (1-a)*b*T_{i0j1}
  + a*b*T_{i1j1}
```

其中 T_{ij} 是二维图像中位置 (i,j) 处的图像元素。

如果图像通道类型为 `CL_FLOAT` 或 `CL_HALF_FLOAT`，且图像元素 T_{ijk} 或 T_{ij} 中有任何一个为 INF 或 NaN，则内置图像读取函数的行为未定义。

现在，我们将讨论当寻址模式为 `addressing_mode::mirrored_repeat` 时，如何应用寻址和过滤模式来生成从图像中读取的适当采样位置。`addressing_mode::mirrored_repeat` 寻址模式会导致图像被读取，仿佛它在每个整数接缝处都进行了平铺，并且在每个整数交叉点处翻转图像数据的解释。例如，2 到 3 之间的 (s,t,r) 坐标作为从 1 到 0 的坐标寻址到图像中。如果 (s,t,r) 中的值为 INF 或 NaN，则内置图像读取函数的行为未定义。

##### 5.2.5. filtering_mode::nearest

当过滤模式为 `filtering_mode::nearest` 时，位置 (i,j,k) 处的图像元素成为图像元素值，其中 i、j 和 k 计算如下

```
s' = 2.0f * rint(0.5f * s)
s' = fabs(s - s')
u = s' * w_t
i = (int)floor(u)
i = min(i, w_t - 1)
t' = 2.0f * rint(0.5f * t)
t' = fabs(t - t')
v = t' * h_t
j = (int)floor(v)
j = min(j, h_t - 1)
r' = 2.0f * rint(0.5f * r)
r' = fabs(r - r')
w = r' * d_t
k = (int)floor(w)
k = min(k, d_t - 1)
```

对于三维图像，位置 (i, j, k) 处的图像元素成为颜色值。对于二维图像，位置 (i, j) 处的图像元素成为颜色值。

##### 5.2.6. filtering_mode::linear

当过滤模式为 `filtering_mode::linear` 时，对于二维图像，选取 2 x 2 的图像元素正方形；对于三维图像，选取 2 x 2 x 2 的图像元素立方体。该 2 x 2 正方形或 2 x 2 x 2 立方体通过以下方式获取。

设


s' = 2.0f * rint(0.5f * s)
s' = fabs(s - s')
u = s' * w_i
i0 = (int)floor(u - 0.5f)
i1 = i0 + 1
i0 = max(i0, 0)
i1 = min(i1, w_i - 1)
t' = 2.0f * rint(0.5f * t)
t' = fabs(t - t')
v = t' * h_i
j0 = (int)floor(v - 0.5f)
j1 = j0 + 1
j0 = max(j0, 0)
j1 = min(j1, h_i - 1)
r' = 2.0f * rint(0.5f * r)
r' = fabs(r - r')
w = r' * d_i
k0 = (int)floor(w - 0.5f)
k1 = k0 + 1
k0 = max(k0, 0)
k1 = min(k1, d_i - 1)
a = frac(u - 0.5)
b = frac(v - 0.5)
c = frac(w - 0.5)

其中 frac(x) 表示 x 的小数部分，计算方式为 x - floor(x)。

对于 3D 图像，图像元素值按下式求得

T = (1 - a) * (1 - b) * (1 - c) * T_{i0j0k0}
+ a * (1 - b) * (1 - c) * T_{i1j0k0}
+ (1 - a) * b * (1 - c) * T_{i0j1k0}
+ a * b * (1 - c) * T_{i1j1k0}
+ (1 - a) * (1 - b) * c * T_{i0j0k1}
+ a * (1 - b) * c * T_{i1j0k1}
+ (1 - a) * b * c * T_{i0j1k1}
+ a * b * c * T_{i1j1k1}

其中 T_{ijk} 是 3D 图像中位置 (i,j,k) 处的图像元素。

对于 2D 图像，图像元素值按下式求得

T = (1 - a) * (1 - b) * T_{i0j0}
+ a * (1 - b) * T_{i1j0}
+ (1 - a) * b * T_{i0j1}
+ a * b * T_{i1j1}

其中 T_{ij} 是 2D 图像中位置 (i,j) 处的图像元素。

对于 1D 图像，图像元素值按下式求得

T = (1 - a) * T_{i0} + a * T_{i1}

其中 T_i 是 1D 图像中位置 (i) 处的图像元素。

如果图像通道类型是 CL_FLOAT 或 CL_HALF_FLOAT，且任一图像元素 T_{ijk} 或 T_{ij} 为 INF 或 NaN，则内置图像读取函数的行为未定义。

如果采样器被指定为使用非归一化坐标（浮点坐标或整数坐标），过滤模式设为 `filtering_mode::nearest`，且寻址模式设为以下模式之一——`addressing_mode::none`、`addressing_mode::clamp_to_edge` 或 `addressing_mode::clamp`，则由 (i, j, k) 给出的图像中图像元素的位置将无精度损失地计算出来。对于归一化或非归一化坐标、过滤模式和寻址模式的所有其他采样器组合，本版 OpenCL 规范未定义寻址模式计算和图像过滤操作的相对误差或精度。为确保在任何 OpenCL 设备上图像寻址和滤波计算具有最低精度，对于这些采样器组合，开发者应在内核中对图像坐标进行非归一化处理，并在内核中实现线性滤波器，适当调用 `image::read`，并使用采用非归一化坐标、过滤模式设为 `filtering_mode::nearest`、寻址模式设为 `addressing_mode::none`、`addressing_mode::clamp_to_edge` 或 `addressing_mode::clamp` 的采样器，最后对从图像读取的颜色值进行插值，以生成滤波后的颜色值。

## 5.3. 转换规则

本节讨论在内核中读写图像时应用的转换规则。

### 5.3.1. 归一化整数的转换规则

本节讨论将归一化整数通道数据类型转换为半精度和单精度浮点值以及反向转换。

#### 将归一化整数通道数据类型转换为半精度浮点值

对于以图像通道数据类型 `CL_UNORM_INT8` 和 `CL_UNORM_INT16` 创建的图像，`image::read` 会将通道值从 8 位或 16 位无符号整数转换为范围 [0.0h ... 1.0h] 内的归一化半精度浮点值。

对于以图像通道数据类型 `CL_SNORM_INT8` 和 `CL_SNORM_INT16` 创建的图像，`image::read` 会将通道值从 8 位或 16 位有符号整数转换为范围 [-1.0h ... 1.0h] 内的归一化半精度浮点值。

这些转换按如下方式进行：

- `CL_UNORM_INT8`（8 位无符号整数）→ `half`
  normalized_half_value(x) = round_to_half(x / 255)
- `CL_UNORM_INT101010`（10 位无符号整数）→ `half`
  normalized_half_value(x) = round_to_half(x / 1023)
- `CL_UNORM_INT16`（16 位无符号整数）→ `half`
  normalized_half_value(x) = round_to_half(\frac{x}{65535})
- `CL_SNORM_INT8`（8 位有符号整数）→ `half`
  normalized_half_value(x) = max(-1.0h, round_to_half(\frac{x}{127}))
- `CL_SNORM_INT16`（16 位有符号整数）→ `half`
  normalized_half_value(x) = max(-1.0h, round_to_half(\frac{x}{32767}))

上述转换的精度 <= 1.5 ulp，以下情况除外。

对于 `CL_UNORM_INT8`：

- 0 必须转换为 0.0h，且
- 255 必须转换为 1.0h

对于 `CL_UNORM_INT101010`：

- 0 必须转换为 0.0h，且
- 1023 必须转换为 1.0h

对于 `CL_UNORM_INT16`：

- 0 必须转换为 0.0h，且
- 65535 必须转换为 1.0h

对于 `CL_SNORM_INT8`：

- -128 和 -127 必须转换为 -1.0h，
- 0 必须转换为 0.0h，且
- 127 必须转换为 1.0h

对于 `CL_SNORM_INT16`：

- -32768 和 -32767 必须转换为 -1.0h，
- 0 必须转换为 0.0h，且
- 32767 必须转换为 1.0h

#### 将半精度浮点值转换为归一化整数通道数据类型

对于以图像通道数据类型 `CL_UNORM_INT8` 和 `CL_UNORM_INT16` 创建的图像，image::write 会将半精度浮点颜色值转换为 8 位或 16 位无符号整数。

对于以图像通道数据类型 `CL_SNORM_INT8` 和 `CL_SNORM_INT16` 创建的图像，image::write 会将半精度浮点颜色值转换为 8 位或 16 位有符号整数。

OpenCL 实现可以选择近似下面描述的转换中所使用的舍入模式。当使用近似舍入而非首选舍入时，转换结果必须满足下面给出的界限。

从半精度浮点值到归一化整数值的转换按如下方式进行：

- **half → CL_UNORM_INT8（8 位无符号整数）**
  $$f(x) = \max(0, \min(255,255 \times x))$$
  $$f_{\text{preferred}}(x) = \begin{cases}
  \text{round\_to\_nearest\_even\_uint8}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$f_{\text{approx}}(x) = \begin{cases}
  \text{round\_to\_impl\_uint8}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$|f(x) - f_{\text{approx}}(x)| \le 0.6, \quad x \neq \pm\infty \text{ and } x \neq \mathrm{NaN}$$

- **half → CL_UNORM_INT16（16 位无符号整数）**
  $$f(x) = \max(0, \min(65535, 65535 \times x))$$
  $$f_{\text{preferred}}(x) = \begin{cases}
  \text{round\_to\_nearest\_even\_uint16}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$f_{\text{approx}}(x) = \begin{cases}
  \text{round\_to\_impl\_uint16}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$|f(x) - f_{\text{approx}}(x)| \le 0.6, \quad x \neq \pm\infty \text{ and } x \neq \mathrm{NaN}$$

- **half → CL_SNORM_INT8（8 位有符号整数）**
  $$f(x) = \max(-128, \min(127,127 \times x))$$
  $$f_{\text{preferred}}(x) = \begin{cases}
  \text{round\_to\_nearest\_even\_uint8}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$f_{\text{approx}}(x) = \begin{cases}
  \text{round\_to\_impl\_uint8}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$|f(x) - f_{\text{approx}}(x)| \le 0.6, \quad x \neq \pm\infty \text{ and } x \neq \mathrm{NaN}$$

- **half → CL_SNORM_INT16（16 位有符号整数）**
  $$f(x) = \max(-32768, \min(32767, 32767 \times x))$$
  $$f_{\text{preferred}}(x) = \begin{cases}
  \text{round\_to\_nearest\_even\_uint16}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$f_{\text{approx}}(x) = \begin{cases}
  \text{round\_to\_impl\_uint16}(f(x)) & x \neq \pm\infty \text{ and } x \neq \mathrm{NaN} \\
  \text{implementation-defined} & x = \pm\infty \text{ or } x = \mathrm{NaN}
  \end{cases}$$
  $$|f(x) - f_{\text{approx}}(x)| \le 0.6, \quad x \neq \pm\infty \text{ and } x \neq \mathrm{NaN}$$

#### 将归一化整数通道数据类型转换为浮点值

对于以图像通道数据类型 CL_UNORM_INT8 和 CL_UNORM_INT16 创建的图像，image::read 会将通道值从 8 位或 16 位无符号整数转换为范围 [0.0f ... 1.0f] 内的归一化浮点值。

对于以图像通道数据类型 CL_SNORM_INT8 和 CL_SNORM_INT16 创建的图像，image::read 会将通道值从 8 位或 16 位有符号整数转换为归一化浮点值


值为范围 [-1.0f ... 1.0f] 内的浮点数。

这些转换执行方式如下：

- CL_UNORM_INT8（8位无符号整数）→ 浮点数

$$ normalized\_float\_value(x) = round\_to\_float\left(\frac{x}{255}\right) $$

- CL_UNORM_INT_101010（10位无符号整数）→ 浮点数

$$ normalized\_float\_value(x) = round\_to\_float\left(\frac{x}{1023}\right) $$

- CL_UNORM_INT16（16位无符号整数）→ 浮点数

$$ normalized\_float\_value(x) = round\_to\_float\left(\frac{x}{65535}\right) $$

- CL_SNORM_INT8（8位有符号整数）→ 浮点数

$$ normalized\_float\_value(x) = max(-1.0f, round\_to\_float\left(\frac{x}{127}\right)) $$

- CL_SNORM_INT16（16位有符号整数）→ 浮点数

$$ normalized\_float\_value(x) = max(-1.0f, round\_to\_float\left(\frac{x}{32767}\right)) $$

上述转换的精度 <= 1.5 ulp，除以下情况外：

对于 CL_UNORM_INT8：

- 0 必须转换为 0.0f，且
- 255 必须转换为 1.0f

对于 CL_UNORM_INT_101010：

- 0 必须转换为 0.0f，且
- 1023 必须转换为 1.0f

对于 CL_UNORM_INT16：

- 0 必须转换为 0.0f，且
- 65535 必须转换为 1.0f

对于 CL_SNORM_INT8：

- -128 和 -127 必须转换为 -1.0f，
- 0 必须转换为 0.0f，且
- 127 必须转换为 1.0f

对于 CL_SNORM_INT16：

- -32768 和 -32767 必须转换为 -1.0f，
- 0 必须转换为 0.0f，且
- 32767 必须转换为 1.0f

#### 将浮点值转换为规范化整数字通道数据类型

对于使用图像通道数据类型 `CL_UNORM_INT8` 和 `CL_UNORM_INT16` 创建的图像，`image::write` 将把浮点颜色值转换为8位或16位无符号整数。

对于使用图像通道数据类型 `CL_SNORM_INT8` 和 `CL_SNORM_INT16` 创建的图像，`image::write` 将把浮点颜色值转换为8位或16位有符号整数。

OpenCL 实现可以选择近似下文描述转换中使用的舍入模式。当使用近似舍入代替首选舍入时，转换结果必须满足以下给出的界限。

半精度浮点值到规范化整数值转换执行方式如下：

- `float → CL_UNORM_INT8`（8位无符号整数）

![](img/58e15be74d9c174808180b4b3ad6637d_289_0.png)

- `float → CL_UNORM_INT_101010`（10位无符号整数）

![](img/58e15be74d9c174808180b4b3ad6637d_289_1.png)

- `float → CL_UNORM_INT16`（16位无符号整数）

![](img/58e15be74d9c174808180b4b3ad6637d_289_2.png)

- `float → CL_SNORM_INT8`（8位有符号整数）

```
f(x) = max(-128, min(127, 127x))
f_preferred(x) = { round_to_nearest_even_uint8(f(x))   x ≠ ±∞ and x ≠ NaN
                 { implementation-defined             x = ±∞ or NaN
f_approx(x) = { round_to_impl_uint8(f(x))   x ≠ ±∞ and x ≠ NaN
              { implementation-defined      x = ±∞ or NaN
|f(x) - f_approx(x)| ≤ 0.6, x ≠ ±∞ and x ≠ NaN
```

- `float → CL_SNORM_INT16`（16位有符号整数）

```
f(x) = max(-32768, min(32767, 32767x))
f_preferred(x) = { round_to_nearest_even_uint16(f(x))   x ≠ ±∞ and x ≠ NaN
                 { implementation-defined             x = ±∞ or NaN
f_approx(x) = { round_to_impl_uint16(f(x))   x ≠ ±∞ and x ≠ NaN
              { implementation-defined      x = ±∞ or NaN
|f(x) - f_approx(x)| ≤ 0.6, x ≠ ±∞ and x ≠ NaN
```

### 5.3.2. 半精度浮点数字通道数据类型的转换规则

对于通道数据类型为 CL_HALF_FLOAT 的图像，half 到 float 以及 half 到 half 的转换是无损的（如“内置 Half 数据类型”部分所述）。从 float 到 half 的转换使用“最近偶数舍入”或“向零舍入”模式对尾数进行舍入。将 float 转换为 half 时可能产生的 half 数据类型非正规数可能会被冲刷为零。float NaN 必须转换为 half 类型中相应的 NaN。float INF 必须转换为 half 类型中相应的 INF。

### 5.3.3. 浮点数字通道数据类型的转换规则

以下规则适用于读写通道数据类型为 CL_FLOAT 创建的图像。

- NaN 可能转换为设备支持的 NaN 值。
- 非正规数可以被冲刷为零。
- 其他所有值必须保留。

### 5.3.4. 有符号和无符号8位、16位和32位整数字通道数据类型的转换规则

使用通道数据类型值 CL_SIGNED_INT8、CL_SIGNED_INT16 和 CL_SIGNED_INT32 调用 `image::read` 将返回存储在图像指定位置中未修改的整数值。

使用通道数据类型值 CL_UNSIGNED_INT8、CL_UNSIGNED_INT16 和 CL_UNSIGNED_INT32 调用 `image::read` 将返回存储在图像指定位置中未修改的整数值。

调用 `image::write` 将执行以下其中一个转换：

32位有符号整数 → 8位有符号整数

```
convert_cast<char,saturate::on>(i)
```

32位有符号整数 → 16位有符号整数

```
convert_cast<short,saturate::on>(i)
```

32位有符号整数 → 32位有符号整数

```
no conversion is performed
```

调用 `image::write` 将执行以下其中一个转换：

32位无符号整数 → 8位无符号整数

```
convert_cast<uchar,saturate::on>(i)
```

32位无符号整数 → 16位无符号整数

```
convert_cast<ushort,saturate::on>(i)
```

32位无符号整数 → 32位无符号整数

```
no conversion is performed
```

本节描述的转换必须正确饱和。

### 5.3.5. sRGBA 和 sBGRA 图像的转换规则

标准 RGB 数据，大致显示颜色的线性亮度水平渐变，使得在平均观看条件下，平均观察者可以在平均显示器上将其视为感知上相等的步长。全0映射到 0.0f，全1映射到 1.0f。全0和全1之间的无符号整数编码序列代表 0.0f 到 1.0f 之间数字浮点解释的非线性进程。更多细节，请参见 sRGB 颜色标准。

如果图像通道顺序是上述描述的 sRGB 值之一，则从 sRGB 空间的转换由 `image::read` 内置函数自动完成。从 sRGB 图像读取时，在应用指定给 `image::sample` 采样器的滤波器之前，会执行从 sRGB 到线性 RGB 的转换。如果格式具有 alpha 通道，alpha 数据存储在线性颜色空间中。如果图像通道顺序是上述描述的 sRGB 值之一，且设备支持写入 sRGB 图像，则到 sRGB 空间的转换由 `image::write` 内置函数自动完成。

如果格式具有 alpha 通道，alpha 数据存储在线性颜色空间中。

- 1. `image::read` 和 `image::sample` 使用以下过程将规范化8位无符号整数 sRGB 颜色值 x 转换为浮点线性 RGB 颜色值 y：
  - a. 按照“将浮点值转换为规范化整数字通道数据类型”部分描述的规则，将规范化8位无符号整数 sRGB 值 x 转换为浮点 sRGB 值 r。

    r = normalized_float_value(x)

  - b. 将浮点 sRGB 值 r 转换为浮点线性 RGB 颜色值 y：

    c_linear(x) = { r / 12.92, if r ≥ 0 and r ≤ 0.04045; ((r + 0.055) / 1.055)^2.4, if r > 0.04045 and r ≤ 1 }

    y = c_linear(r)

- 2. `image::write` 使用以下过程将线性 RGB 浮点颜色值 y 转换为规范化8位无符号整数 sRGB 值 x：
  - a. 将浮点线性 RGB 值 y 转换为规范化浮点 sRGB 值 r：

    c_linear(x) = { 0, if y is NaN or y < 0; 12.92 × y, if y ≥ 0 and y < 0.0031308; 1.055 × y^(1/2.4) - 0.055, if y ≥ 0.0031308 and y ≤ 1; 1, if y > 1 }

    r = c_sRGB(y)

  - b. 按照“将规范化整数字通道数据类型转换为半精度浮点值”部分描述的规则，将规范化浮点 sRGB 值 r 转换为规范化8位无符号整数 sRGB 值 x。

    g(r) = { f_preferred(r), if rounding mode is round to even; f_approx(r), if implementation-defined rounding mode }

    x = g(r)

使用 `image::read` 和 `image::sample` 将规范化8位无符号整数 sRGB 颜色值 x 转换为浮点线性 RGB 颜色值 y 所需的精度由以下公式给出：

|x - 255 × c_sRGB(y)| ≤ 0.5

使用 `image::write` 将线性 RGB 浮点颜色值 y 转换为规范化8位无符号整数 sRGB 值 x 所需的精度由以下公式给出：

|x - 255 × c_sRGB(y)| ≤ 0.6

## 5.4. 从图像数组中选择图像

设 (u,v,w) 代表读取和/或写入二维图像数组中二维图像的未规范化图像坐标值。

在使用采样器读取时，选定的二维图像层计算方式为：


layer = clamp(rint(w), 0, d_i - 1)

否则，所选层计算为：

layer = w

（因为 w 已经是整数），并且如果 w 不是整数 0, 1, ... d_i - 1 之一，则结果是未定义的。

令 (u,v) 表示用于从 1D 图像数组中的 1D 图像进行读取和/或写入的非归一化图像坐标值。

当使用采样器读取时，所选的 1D 图像层计算为：

layer = clamp(rint(v), 0, h_i - 1)

否则，所选层计算为：

layer = v

（因为 v 已经是整数），并且如果 v 不是整数 0, 1, ... h_i - 1 之一，则结果是未定义的。

# 第 6 章。编译器选项

编译器选项分为预处理器选项、控制 OpenCL C++ 版本的选项以及控制 FP16 和 FP64 支持的选项。本规范定义了一组标准选项，在从 OpenCL C++ 在线或离线构建程序可执行文件到 IL 时，编译器必须支持这些选项。这些选项可以通过一组特定于供应商或平台的选项进行扩展。

### 6.1. 预处理器选项

这些选项控制 OpenCL C++ 预处理器，该预处理器在实际编译之前会在每个程序源上运行。

- `-D name`
  预定义名为宏，定义为 1。

- `-D name=definition`
  definition 的内容将被标记化并处理，就好像它们出现在翻译阶段三的 \#define 指令中。特别是，定义将由嵌入的换行符截断。

### 6.2. 控制 OpenCL C++ 版本的选项

以下选项控制编译器接受的 OpenCL C++ 版本。

- `-cl-std=`
  确定要使用的 OpenCL C++ 语言版本。必须为此选项提供值。有效值包括：
  - `c++`：支持使用 OpenCL C++ 编程语言部分中定义的 OpenCL C++ 语言功能的所有 OpenCL C++ 程序。

### 6.3. 双精度和半精度浮点选项

以下选项控制编译器接受的双精度和半精度浮点支持。

- `-cl-fp16-enable`
  此选项启用完整的半精度数据类型支持。该选项定义 `cl_khr_fp16` 宏。默认情况下已禁用。

- `-cl-fp64-enable`
  此选项启用双精度数据类型支持。该选项定义 `cl_khr_fp64` 宏。默认情况下已禁用。

### 6.4. 其他选项

- `-cl-zero-init-local-mem-vars`
  此选项启用对分配在局部内存中的变量的软件零初始化。

- [2] `double` 数据类型是一种可选类型，如果表 4.3 中设备的 `CL_DEVICE_DOUBLE_FP_CONFIG` 不为零，则支持该类型。
- [3] 数值选择器中的问号 `?` 指的是向量的特殊未定义分量；从中读取将导致未定义值，写入将被丢弃。
- [4] 仅当 `cl_khr_fp16` 扩展被启用且受到支持时
- [5] 对于转换为浮点格式，当有限的源值超过可表示的最大有限浮点目标值时，舍入模式将决定结果是最大有限浮点值还是与源值符号相同的无穷大，遵循 IEEE-754 舍入规则。
- [6] `as_type<>` 函数旨在反映寄存器中数据的组织。`as_type<>` 构造旨在编译为不产生指令，用于在针对操作数和结果类型都设计使用共享寄存器文件的设备上。请注意，尽管内存组织方面的差异预计主要局限于由字节序引起的差异，但基于寄存器的表示也可能因寄存器中元素的大小而异。（例如，架构可以将 char 加载到 32 位寄存器中，或将 char 向量加载到具有固定 32 位元素大小的 SIMD 向量寄存器中。）如果元素计数不匹配，则实现应选择最接近对包含源类型数据的寄存器应用适当的结果类型运算符时会发生的数据表示。因此，例如，如果实现将单精度数据在寄存器中存储为双精度，它应通过首先将双精度向下转换为单精度，然后（如果需要）将单精度位移动到适合操作整数数据的寄存器来实现 `as_type<int>(float)`。如果存储在不同地址空间中的数据不具有相同的字节序，则设备的“主要字节序”应占主导。
- [7] `memory_order_consume` 在 OpenCL C++ 中不受支持
- [8] 此 `memory_scope` 值只能与标志设置为 `mem_fence::image` 的 `atomic_fence` 一起使用。
- [9] 我们不能要求 C++14 原子操作，因为宿主程序可以用其他编程语言和 C 或 C++ 版本实现，但我们确实要求宿主程序使用原子操作，并且这些原子操作必须与 C++14 中的原子操作兼容。
- [10] 如果支持并启用了 `cl_khr_int64_base_atomics` 和 `cl_khr_int64_extended_atomics` 扩展，则支持 `atomic_long` 和 `atomic_ulong` 类型。
- [11] 仅当支持双精度且支持并启用了 `cl_khr_int64_base_atomics` 和 `cl_khr_int64_extended_atomics` 扩展时，才支持 `atomic_double` 类型。
- [12] 如果设备地址空间为 64 位，则数据类型 `atomicintptr_t`、`atomic_uintptr_t`、`atomic_size_t` 和 `atomic_ptrdiff_t` 仅在支持并启用了 `cl_khr_int64_base_atomics` 和 `cl_khr_int64_extended_atomics` 扩展时才受支持。
- [13] 仅当支持并启用了 `*cl_khr_gl_msaa_sharing*` 和 `cl_khr_gl_depth_images` 扩展时，才支持 `*_ms` 类型。
- [14] 此处“立即”意指非由子内核产生的副作用。副作用包括对全局内存的存储以及对管道的读取和写入。
- [15] 这充当工作组中工作项之间以及由工作组中的工作项排入队列的子内核之间的内存同步点。
- [17] 即，指定给 `clEnqueueNDRangeKernel` 的 `global_work_size` 值不能均匀地除以每个维度的 `local_work_size` 值。
- [18] 仅当支持并启用了双精度时。
- [19] 有关 `memory_scope` 的描述，请参阅 *内存顺序和范围* 部分。
- [20] 存在 `min()` 运算符是为了防止 `fract(-small)` 返回 1.0。它返回小于 1.0 的最大正浮点数。
- [21] fmin 和 fmax 的行为由 C++14 定义，可能不会就信令 NaN 与 IEEE 754-2008 对 minNum 和 maxNum 的定义匹配。具体来说，信令 NaN 可能会表现为安静 NaN。
- [22] 需提醒用户注意，对于某些用法，例如 `mad(a, b, -a*b)`，嵌入配置文件中的 `mad()` 定义足够宽松，以至于对于 `a` 和 `b` 的某些值，`mad()` 几乎允许任何结果。
- [23] 通常，向量运算需要临时使用 `n + 1` 位来计算结果。rhadd 指令提供额外的位，而无需上采样和下采样。这可能带来显著的性能提升。
- [24] printf 函数的主要目的是帮助调试 OpenCL 内核。
- [25] 请注意，`0` 被视为标志，而不是字段宽度的开始。
- [26] 所有负零的浮点转换结果，以及舍入为零的负值的结果，都包含一个减号。
- [27] 当应用于无穷大和 NaN 值时，`-`、`+` 和空格标志字符具有其通常的含义；`#` 和 `0` 标志字符没有影响。
- [28] 二进制实现可以选择小数点字符左侧的十六进制数字，以便后续数字对齐到 4 位边界（nibble）。
- >= 0，考虑使用 `powr()` 代替 `pow()`，或者如果已知 y 是整数，考虑使用 `pown()` 代替 `pow()`。
- [35] 此处 `TYPE_MIN` 和 `TYPE_MIN_EXP` 应替换为适合当前考虑的浮点类型的常量，例如对于 float 使用 `FLT_MIN` 和 `FLT_MIN_EXP`。




## 致谢

OpenCL C++ 规范是众多人士贡献的成果，他们代表了桌面、手持和嵌入式计算机行业的各个层面。以下是贡献者的部分名单，包括他们在贡献时代表的公司：

- Eric Berdahl, Adobe
- Aaftab Munshi, Apple
- Brian Sumner, AMD
- Andrew Richards, Codeplay
- Maria Rovatsou, Codeplay
- Adam Stański, Intel
- Alexey Bader, Intel
- Allen Hux, Intel
- Bartosz Sochacki, Intel
- Ben Ashbaugh, Intel
- Kevin Stevens, Intel
- Lukasz Dudziak, Intel
- Lukasz Towarek, Intel
- Marcin Walkowiak, Intel
- Michael Kinsner, Intel
- Raun Krisch, Intel
- Tomasz Fiechowski, Intel
- Kedar Patil, NVIDIA
- Yuan Lin, NVIDIA
- Alex Bourd, Qualcomm
- Lee Howes, Qualcomm
- Anton Gorenko, StreamComputing
- Jakub Szuppe, StreamComputing
- James Price, University of Bristol
- Paul Preney, University of Windsor
- Ronan Keryell, Xilinx
- AJ Guillon, YetiWare Inc.
