
S <: Top
(S_Top)

Top 类型是 Java 和 C# 中 Object 类型的类比。

## 摘要

总之，我们通过从纯 STLC（基于某组基础类型）开始，然后……来构建带子类型的 STLC。

- 添加基础类型 Top，
- 添加子类型规则

```
Gamma   t   S   S <: T
-------------------
Gamma   t   T
(T_Sub)
```

到类型关系中，并

- 定义子类型关系如下：

```
S <: U   U <: T
----------------
S <: T
(S_Trans)
```

```
-----------
T <: T
(S_Refl)
```

```
-------
S <: Top
(S_Top)
```

```
S1 <: T1   S2 <: T2
-------------------
S1 * S2 <: T1 * T2
(S_Prod)
```

```
T1 <: S1   S2 <: T2
-------------------
S1 -> S2 <: T1 -> T2
(S_Arrow)
```

```
n > m
-------------------
{i1:T1...in:Tn} <: {i1:T1...im:Tm}
(S_RcdWidth)
```

```
S1 <: T1 ... Sn <: Tn
-------------------
{i1:S1...in:Sn} <: {i1:T1...in:Tn}
(S_RcdDepth)
```

```
{i1:S1...in:Sn} is a permutation of {j1:T1...jn:Tn}
---------------------------------------------------
{i1:S1...in:Sn} <: {j1:T1...jn:Tn}
(S_RcdPerm)
```

## 练习

### 练习：1 星，标准，可选 (subtype_instances_tf_1)

假设我们有类型 S、T、U 和 V，且 S <: T 以及 U <: V。那么以下哪些子类型断言为真？在每个断言后写出 true 或 false。（此处的 A、B 和 C 是 Bool、Nat 等基础类型。）

- T→S <: T→S
- Top→U <: S→Top
- (C→C) → (A*B) <: (C→C) → (Top*B)
- T→T→U <: S→S→V
- (T→T)→U <: (S→S)→V
- ((T→S)→T)→U <: ((S→T)→S)→V
- S*V <: T*U

### 练习：2 星，标准 (subtype_order)

以下类型恰好在子类型关系下形成线性序：

- Top
- Top → Student
- Student → Person
- Student → Top
- Person → Student

请将这些类型按从最具体到最一般的顺序排列。

类型 Top→Top→Student 在这个序列中的位置在哪里？也就是说，请说明 Top → (Top → Student) 与上述五种类型各自的关系。它可能与其中一些无关。

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_order : option (nat*string) :=
None.
```

### 练习：1 星，标准 (subtype_instances_tf_2)

以下哪些陈述为真？在每个陈述后写出 true 或 false。

```
S T,
S <: T →
S→S <: T→T

S,
S <: A→A →
T,
S = T→T   T <: A
```

```
S T1 T2,
(S <: T1 -> T2) ->
S1 S2,
S = S1 -> S2 T1 <: S1 S2 <: T2
```

```
S,
S <: S→S
```

```
S,
S→S <: S
```

```
S T1 T2,
S <: T1*T2 ->
S1 S2,
S = S1*S2 S1 <: T1 S2 <: T2
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_instances_tf_2 : option (nat*string) := None.
```

### 练习：1 星，标准 (subtype_concepts_tf)

以下哪些陈述为真，哪些为假？

- 存在一个类型是所有其他类型的超类型。
- 存在一个类型是所有其他类型的子类型。
- 存在一个对类型是所有其他对类型的超类型。
- 存在一个对类型是所有其他对类型的子类型。
- 存在一个箭头类型是所有其他箭头类型的超类型。
- 存在一个箭头类型是所有其他箭头类型的子类型。
- 子类型关系中存在不同类型的无限下降链——即，类型的无限序列 S0、S1 等，使得所有 Si 互不相同，且每个 S(i+1) 都是 Si 的子类型。
- 子类型关系中存在不同类型的无限上升链——即，类型的无限序列 S0、S1 等，使得所有 Si 互不相同，且每个 S(i+1) 都是 Si 的超类型。

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_concepts_tf : option (nat*string) := None.
```

### 练习：2 星，标准 (proper_subtypes)

以下陈述是真还是假？简要说明你的答案。（此处 Base n 表示一个基础类型，其中 n 是表示基础类型名称的字符串。参见下面的语法部分。）

```
T,
~(T = Bool   n, T = Base n) ->
S,
S <: T   S <> T
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_proper_subtypes : option (nat*string) :=
```

```
None.
```

### 练习：2 星，标准 (small_large_1)

- 以下断言为真所需的最小类型 T 是什么（“最小”在子类型关系中）？（假设我们在基础类型中有 Unit，以及该类型的常量 unit。）

```
empty  (\p:T*Top. p.fst) ((\z:A.z), unit)  A→A
```

- 使同一断言为真的最大类型 T 是什么？

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_small_large_1 : option (nat*string) :=
```

```
None.
```

### 练习：2 星，标准 (small_large_2)

- 以下断言为真所需的最小类型 T 是什么？

```
empty  (\p:(A→A * B→B). p) ((\z:A.z), (\z:B.z))  T
```

- 使同一断言为真的最大类型 T 是什么？

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_small_large_2 : option (nat*string) :=
```

```
None.
```

### 练习：2 星，标准，可选 (small_large_3)

- 以下断言为真所需的最小类型 T 是什么？

```
a:A \p:(A*T). (p.snd) (p.fst) (a, \z:A.z) A
```

- 使同一断言为真的_最大_类型 T 是什么？

### 练习：2 星，标准 (small_large_4)

- 以下断言为真所需的_最小_类型 T 是什么？

```
S,
empty (\p:(A*T). (p.snd) (p.fst)) S
```

- 使同一断言为真的_最大_类型 T 是什么？

```
(* Do not modify the following line: *)
Definition manual_grade_for_small_large_4 : option (nat*string) := None.
```

### 练习：2 星，标准 (smallest_1)

以下断言为真所需的_最小_类型 T 是什么？

```
S t,
empty (\x:T. x x) t S
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_smallest_1 : option (nat*string) := None.
```

### 练习：2 星，标准 (smallest_2)

以下断言为真所需的_最小_类型 T 是什么？

```
empty (\x:Top. x) (\z:A.z) , (\z:B.z) T
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_smallest_2 : option (nat*string) := None.
```

### 练习：3 星，标准，可选 (count_supertypes)

记录类型 {x:A, y:C→C} 有多少个超类型？也就是说，有多少个不同的类型 T 满足 {x:A, y:C→C} <: T？（如果两种类型的写法不同，则我们认为它们不同，即使它们互为子类型。例如，{x:A, y:B} 和 {y:B, x:A} 是不同的。）

### 练习：2 星，标准 (pair_permutation)

乘积类型的子类型规则

```
S1 <: T1   S2 <: T2
------------------- (S_Prod)
S1*S2 <: T1*T2
```

直观上对应于记录的“深度”子类型规则。延续这一类比，我们可以考虑添加一个“置换”规则

```
T1*T2 <: T2*T1
```

用于乘积类型。这是个好主意吗？简要解释原因。

```
(* Do not modify the following line: *)
Definition manual_grade_for_pair_permutation : option (nat*string) :=
None.
```

## 正式定义

形式化我们上面讨论的大部分所需定义——特别是语言的语法和运行语义——与我们在上一章中看到的相同。我们只需用子类型规则扩展类型关系，并为子类型关系添加一个新的归纳式定义。让我们先处理相同的部分。

## 核心定义

## 语法

在本章剩余部分，我们仅形式化基础类型、布尔值、箭头类型、Unit 和 Top，省略记录类型并将乘积类型留作练习。为了更有趣的示例，我们将添加一组任意的基础类型，如 String、Float 等。（由于它们仅用于示例，我们不会费心为这些基础类型添加任何操作，但可以轻松地这样做。）

```
Inductive ty : Type :=
  | Top : ty
  | Bool : ty
  | Base : string → ty
  | Arrow : ty → ty → ty
  | Unit : ty
.
```
