
# OpenCL™ C++ 1.0 规范

Khronos® OpenCL 工作组

版本 V2.2-11，2019 年 7 月 19 日星期五 14:11:33 +0000

![](img/58e15be74d9c174808180b4b3ad6637d_0_0.png)

## 目录

- 1. 泛型类型名称表示法 ..... 2
- 2. OpenCL C++ 编程语言 ..... 4
    - 2.1. 支持的内置数据类型 ..... 4
    - 2.2. 关键字 ..... 22
    - 2.3. 隐式类型转换 ..... 22
    - 2.4. 表达式 ..... 22
    - 2.5. 地址空间 ..... 25
    - 2.6. 内核函数 ..... 28
    - 2.7. 预处理指令和宏 ..... 29
    - 2.8. 属性限定符 ..... 30
    - 2.9. 限制 ..... 38
- 3. OpenCL C++ 标准库 ..... 40
    - 3.1. OpenCL 定义 ..... 40
    - 3.2. 转换库 ..... 43
    - 3.3. 数据重解释库 ..... 47
    - 3.4. 地址空间库 ..... 48
    - 3.5. 特化常量库 ..... 81
    - 3.6. Half 包装库 ..... 84
    - 3.7. 向量包装库 ..... 89
    - 3.8. 范围库 ..... 96
    - 3.9. 向量实用工具库 ..... 98
    - 3.10. 标记类型 ..... 104
    - 3.11. 图像和采样器库 ..... 105
    - 3.12. 管道库 ..... 129
    - 3.13. 设备入队库 ..... 140
    - 3.14. 工作项函数 ..... 153
    - 3.15. 工作组函数 ..... 157
    - 3.16. 同步函数 ..... 165
    - 3.17. 公共函数 ..... 170
    - 3.18. 几何函数 ..... 173
    - 3.19. 数学函数 ..... 177
    - 3.20. 整数函数 ..... 196
    - 3.21. 关系函数 ..... 201
    - 3.22. 向量数据加载和存储函数 ..... 205
    - 3.23. printf ..... 209
    - 3.24. 原子操作库 ..... 216
    - 3.25. 数组库 ..... 232
    - 3.26. 限制库 ..... 234
    - 3.27. 数学常数库 .......... 241
    - 3.28. 元组库 .......... 246
    - 3.29. 类型特征库 .......... 247
    - 3.30. 迭代器库 .......... 253
    - 3.31. 通用工具库 .......... 256
- 4. OpenCL 数值合规性 .......... 258
    - 4.1. 舍入模式 .......... 258
    - 4.2. INF、NaN 和非规格化数 .......... 258
    - 4.3. 浮点异常 .......... 258
    - 4.4. 以 ULP 表示的相对误差 .......... 259
    - 4.5. 边界情况行为 .......... 272
- 5. 图像寻址和过滤 .......... 277
    - 5.1. 图像坐标 .......... 277
    - 5.2. 寻址和过滤模式 .......... 277
    - 5.3. 转换规则 .......... 283
    - 5.4. 从图像数组中选择图像 .......... 290
- 6. 编译器选项 .......... 292
    - 6.1. 预处理器选项 .......... 292
    - 6.2. 控制 OpenCL C++ 版本的选项 .......... 292
    - 6.3. 双精度和半精度浮点选项 .......... 292
    - 6.4. 其他选项 .......... 293

## 版权所有 2008-2019 The Khronos Group

本规范受版权法保护，并包含 The Khronos Group, Inc. 的专有材料。除非这些条款另有描述，未经 Khronos Group 明确事先书面许可，不得以任何方式复制、再发布、分发、传输、展示、广播或以其他方式利用本规范或其任何组成部分。

Khronos Group 授予有条件的版权许可，允许为任何目的免费且无需支付版税地使用和复制未经修改的规范，但本条款不授予任何专利、商标或其他知识产权许可。希望实施本规范并在该实施中使用 Khronos 商标，且根据 Khronos IP 政策获得互惠专利许可保护的各方，必须成为采用者，并按照 Khronos 为本规范定义的流程确认该实施符合要求；参见 [https://www.khronos.org/adopters](https://www.khronos.org/adopters)。

Khronos Group 不作出且明确否认任何关于本规范的明示或默示的陈述或保证，包括但不限于：适销性、特定用途适用性、不侵犯任何知识产权、正确性、准确性、完整性、及时性和可靠性。在任何情况下，Khronos Group 或其任何推动者、贡献者或成员，或其各自的合作伙伴、高级职员、董事、员工、代理人或代表，均不对因这些材料引起或与之相关的任何损害承担责任，无论是直接、间接、特殊还是后果性损害，包括收入损失、利润损失或其他损害。

Vulkan 和 Khronos 是注册商标，OpenXR、SPIR、SPIR-V、SYCL、WebGL、WebCL、OpenVX、OpenVG、EGL、COLLADA、glTF、NNEF、OpenKODE、OpenKCAM、StreamInput、OpenWF、OpenSL ES、OpenMAX、OpenMAX AL、OpenMAX IL、OpenMAX DL、OpenML 和 DevU 是 Khronos Group Inc. 的商标。ASTC 是 ARM Holdings PLC 的商标，OpenCL 是 Apple Inc. 的商标，OpenGL 和 OpenML 是注册商标，OpenGL ES 和 OpenGL SC 徽标是 Silicon Graphics International 的商标，经 Khronos 许可使用。所有其他产品名称、商标和/或公司名称仅用于识别，归其各自所有者所有。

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
