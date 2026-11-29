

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

