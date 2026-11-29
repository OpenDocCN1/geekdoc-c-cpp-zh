

或

- [ ... ]
- [ ... ]

## **向量分量访问**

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

### 表 6. 选择符值及其在 swizzle 中对应的分量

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

### **表 7. 特殊选择符值**

| 向量表达式中的分量数 | 选择符值 | 等价的数值选择符 | 结果向量 swizzle 中的分量数（swizzle 大小） |
| :--- | :--- | :--- | :--- |
| 2 | `hi` | `s1` | 1 |
| 3 | `hi` | `s2?` [3] | 2 |
| 4 | `hi` | `s23` | 2 |
| 8 | `hi` | `s4567` | 4 |
| 16 | `hi` | `s89abcdef` | 8 |
| 2 | `lo` | `s0` | 1 |

