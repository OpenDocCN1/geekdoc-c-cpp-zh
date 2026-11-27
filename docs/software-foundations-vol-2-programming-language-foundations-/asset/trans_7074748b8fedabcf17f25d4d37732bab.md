

函数 f 的不动点是一个输入 x，使得 f(x) = x。这里，类型 (Nat -> Nat) -> (Nat -> Nat) 的函数 F 的不动点是一个类型 Nat -> Nat 的函数 f，使得 F f 的行为与 f 相同。)

### 语法：

```
t ::
  | ...
  | fix t             fixed-point operator
```

### 归约：

```
  t1 --> t1'
------------------- (ST_Fix1)
fix t1 --> fix t1'

--------------------------------- (ST_FixAbs)
fix (\x:T1.t2) --> [x:=fix (\x:T1.t2)] t2
```

### 类型化：

```
  Gamma   t1   T1 -> T1
------------------------- (T_Fix)
  Gamma   fix t1   T1
```

让我们看看 ST_FixAbs 是如何通过归约 fact 3 = fix F 3 来工作的，其中 F = (\f. \x. test x=0 then 1 else x * (f (pred x)))（为简洁起见，省略了类型注解）。

```
fix F 3
=> ST_FixAbs + ST_App1
   (\x. test x=0 then 1 else x * (fix F (pred x))) 3
=> ST_AppAbs
   test 3=0 then 1 else 3 * (fix F (pred 3))
=> ST_Test0_Nonzero
   3 * (fix F (pred 3))
=> ST_FixAbs + ST_Mult2
   3 * ((\x. test x=0 then 1 else x * (fix F (pred x))) (pred 3))
=> ST_PredNat + ST_Mult2 + ST_App2
   3 * ((\x. test x=0 then 1 else x * (fix F (pred x))) 2)
=> ST_AppAbs + ST_Mult2
   3 * (test 2=0 then 1 else 2 * (fix F (pred 2)))
=> ST_Test0_Nonzero + ST_Mult2
   3 * (2 * (fix F (pred 2)))
=> ST_FixAbs + 2 x ST_Mult2
   3 * (2 * ((\x. test x=0 then 1 else x * (fix F (pred x))) (pred 2)))
=> ST_PredNat + 2 x ST_Mult2 + ST_App2
   3 * (2 * ((\x. test x=0 then 1 else x * (fix F (pred x))) 1))
=> ST_AppAbs + 2 x ST_Mult2
   3 * (2 * (test 1=0 then 1 else 1 * (fix F (pred 1))))
=> ST_Test0_Nonzero + 2 x ST_Mult2
3 * (2 * (1 * (fix F (pred 1)))))
~~> ST_FixAbs + 3 x ST_Mult2
3 * (2 * (1 * (\x. test x=0 then 1 else x * (fix F (pred x))) (pred 1))))
~~> ST_PredNat + 3 x ST_Mult2 + ST_App2
3 * (2 * (1 * (\x. test x=0 then 1 else x * (fix F (pred x))) 0)))
~~> ST_AppAbs + 3 x ST_Mult2
3 * (2 * (1 * (test 0=0 then 1 else 0 * (fix F (pred 0)))))
~~> ST_Test0Zero + 3 x ST_Mult2
3 * (2 * (1 * 1))
~~> ST_MultNats + 2 x ST_Mult2
3 * (2 * 1)
~~> ST_MultNats + ST_Mult2
3 * 2
~~> ST_MultNats
6
```

需要注意的是，与 Coq 中的 Fixpoint 定义不同，没有什么能阻止使用 fix 定义的函数发散。

### 练习：1 星，标准，可选 (halve_fix)

将这个非正式的递归定义翻译成使用 fix 的定义：

```
halve =
\x:Nat.
  test x=0 then 0
  else test (pred x)=0 then 0
  else 1 + (halve (pred (pred x)))
(* FILL IN HERE *)
```

### 练习：1 星，标准，可选 (fact_steps)

写出术语 `fact 1` 归约到范式所经历的步骤序列（假设算术运算的常规归约规则）。

```
(* FILL IN HERE *)
```

对任何 `T`，能够形成类型 `T->T` 的函数的不动点这一能力有一些令人惊讶的后果。特别是，它意味着 *每个* 类型都由某个术语 inhabiting。要看到这一点，请注意，对于每个类型 `T`，我们可以定义术语

```
fix (\x:T.x)
```

根据 `T_Fix` 和 `T_Abs`，此术语具有类型 `T`。根据 `ST_FixAbs`，它反复归约到其自身。因此它是 T 的一个发散元素。

更有用的是，这里有一个使用 fix 定义两参数递归函数的示例：

```
equal =
  fix
    (\eq:Nat->Nat->Bool.
      \m:Nat. \n:Nat.
        test m=0 then iszero n
        else test n=0 then fls
        else eq (pred m) (pred n))
```

最后，这里有一个使用 fix 定义一对递归函数的示例（说明规则 T_Fix 中的类型 T₁ 不必是函数类型）：

```
evenodd =
  fix
    (\eo: (Nat->Bool * Nat->Bool).
      let e = \n:Nat. test n=0 then tru else eo.snd (pred n) in
      let o = \n:Nat. test n=0 then fls else eo.fst (pred n) in
      (e, o))
even = evenodd.fst
odd = evenodd.snd
```

## 记录

作为 STLC 基本扩展的最后一个示例，让我们简要地看看如何定义记录及其类型。直观地说，记录可以通过两个直接的推广从对获得：它们是 n 元的（而不仅仅是二元的），并且它们的字段通过标签（而不是位置）来访问。

语法：

```
t ::=             Terms
  | ...
  | {i1=t1, ..., in=tn}   record
  | t.i           projection

v ::=             Values
  | ...
  | {i1=v1, ..., in=vn}   record value

T ::=             Types
  | ...
  | {i1:T1, ..., in:Tn}   record type
```

从乘积的推广应该相当明显。但值得注意的是，我们实际写下的内容比我们在前面各节和章节中使用的非正式语法更加非正式：我们在几个地方使用了 "..." 来表示"任意数量的这些"，并且省略了通常的边界条件的明确说明，即记录的标签不应包含任何重复。

### 归约：

```
ti --> ti'
--------------------------------------- (ST_Rcd)
{i1=v1, ..., im=vm, in=ti , ...}
--> {i1=v1, ..., im=vm, in=ti', ... }
```

```
t1 --> t1'
------------------- (ST_Proj1)
t1.i --> t1'.i
```

```
({..., i=vi, ...}).i --> vi   (ST_ProjRcd)
```

同样，这些规则有点非正式。例如，第一条规则的意思是"如果 ti 是最左边的非值字段，并且 ti 归约到 ti'，那么整个记录归约..." 在最后一条规则中，意图是只有一个字段名为 i，并且所有其他字段都必须包含值。

### 类型化规则也很简单：

```
Gamma   t1   T1   ...   Gamma   tn   Tn
--------------------------------------- (T_Rcd)
Gamma   {i1=t1, ..., in=tn}   {i1:T1, ..., in:Tn}

Gamma   t   {..., i:Ti, ...}
--------------------------- (T_Proj)
Gamma   t.i   Ti
```

形式化上述定义有几种方法。

- 我们可以直接形式化语法形式和推理规则，尽可能贴近我们上面给出的形式。这在概念上很简单，如果我们要构建一个真正的编译器，这可能是我们想要做的（特别是，它将允许我们以程序员容易理解的形式打印错误消息）。但是，规则的正式版本不会很漂亮或易于处理，因为上面的所有 ... 都必须被替换为显式的量化或推导。出于这个原因，记录未包含在本章末尾的扩展练习中。（在这里非正式地讨论它们仍然有用，因为它们将帮助激励在我们进入 Sub 章节时向类型系统添加子类型。）

- 或者，我们可以寻找一种更平滑的记录表示方式——例如，一种二进制表示，一个构造函数用于空记录，另一个构造函数用于向现有记录添加单个字段，而不是一个单体构造函数一次构建整个记录。如果我们主要有兴趣研究带有记录的演算的元理论，这是正确的方法，因为它导致了干净优雅的定义和证明。Records 章展示了如何做到这一点。

- 最后，如果我们愿意，可以完全避免形式化记录，通过规定记录表示法只是涉及对和积类型的更复杂表达式的非正式简写。我们在下一节中概述了这种方法。

### 记录编码（可选）

让我们看看如何仅使用对和 `unit` 来编码记录。（这种巧妙的编码，以及它也可以扩展到具有子类型的系统的观察，归功于 Luca Cardelli。）

首先，请注意，我们可以使用嵌套对和 `unit` 值来编码任意大小的 *元组*。为了避免重载对表示法 `(t1, t2)`，我们将使用不带标签的花括号来写下元组，所以 `()` 是空元组，`(5)` 是单例元组，`(5, 6)` 是 2-元组（从道德上讲与对相同），`(5, 6, 7)` 是三元组，等等。

```
{ } ---> unit (t1, t2, ..., tn) ---> (t1, rest) where (t2, ..., tn) ---> trest
```

同样，我们可以使用嵌套积类型来编码元组类型：

```
{ } ---> Unit (T1, T2, ..., Tn) ---> T1 * TRest where (T2, ..., Tn) ---> TRest
```

从元组中投影字段的操作可以使用一系列第二投影后跟第一投影来编码：

```
t.0 ---> t.fst t.(n+1) ---> (t.snd).n
```

接下来，假设记录标签上存在某种全序，这样我们可以将每个标签与一个唯一的自然数关联。这个数字称为标签的 *位置*。例如，我们可以这样分配位置：

| 标签 | 位置 |
|------|------|
| a | 0 |
| b | 1 |
| c | 2 |
| ... | ... |
| bar | 1395 |
| ... | ... |
| foo | 4460 |
| ... | ... |

我们使用这些位置通过按位置对字段进行排序来将记录值编码为元组（即嵌套对）。例如：

```
{a=5,b=6} ---> (5, 6) {a=5,c=7} ---> (5,unit,7) {c=7,a=5} ---> {5,unit,7} {c=5,b=3} ---> (unit,3,5) {f=8,c=5,a=7} ---> {7,unit,5,unit,8} {f=8,c=5} ---> {unit,unit,5,unit,8}
```

请注意，每个字段都出现在与其标签关联的位置，元组的大小由位置最高的标签决定，并且我们用 `unit` 填充未使用的位置。

我们对记录类型也做完全相同的事情：

```
{a:Nat,b:Nat} ---> {Nat,Nat} {c:Nat,a:Nat} ---> {Nat,Unit,Nat} {f:Nat,c:Nat} ---> {Unit,Unit,Nat,Unit,Nat}
```

最后，记录投影被编码为从适当位置进行的元组投影：

```
t.l ---> t.(position of l)
```

不难检查，这种编码验证了记录原始 "直接" 表示的所有类型化规则。（归约规则 "几乎被验证" —— 不完全是，因为编码重新排序了字段。）

当然，如果我们碰巧使用带有标签 `foo` 的记录，这种编码效率不会很高，但是

