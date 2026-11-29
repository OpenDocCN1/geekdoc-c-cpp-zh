
我们对 Stm 的构造规则现在扩展为

```
S ::= ... | abort.
```

有了这个扩展，我们就可以编写如下内容（假设 Bims 的扩展允许整数除法）：

```
if ~(x=0) then x := 1/x else abort.
```

直观地讲，形如 (abort, s) 的配置不会有任何转换。在我们的大步语义和小步语义中，这都很容易捕捉，因为根据定义，当且仅当可以使用转换规则得出结论时，转换才存在。因此，abort 没有转换规则。

鉴于此，显然不可能出现 abort ~_bss skip 或 abort ~_sss skip 的情况。

### 稍作思考 5.13 为什么不行？

我们在 Bims 的大步语义中已经见过其他没有转换的语句示例。一个例子是 while 0=0 do skip。由此我们得出 while 0=0 do skip ~_bss abort。因此，我们的大步语义不区分异常终止和无限循环。在我们的小步语义中，同样的等价性成立，即 while 0=0 do skip ~_sss abort。

### 稍作思考 5.14 为什么成立？

另一方面，小步语义中对两种非终止来源的捕捉方式不同。while 0=0 do skip 从 s 开始产生一个无限转换序列，而从 (abort, s) 唯一的转换序列是长度为 0 的序列，即 (abort, s) => (abort, s)。

这意味着，如果我们使用不同的语义等价概念，即一个语句的各个转换必须由另一个语句的各个转换来匹配，那么我们就可以区分异常终止和无限循环。双模拟等价（参见第 8.5 节）的概念将使我们能够做到这一点。

## 5.5 非确定性

另一个扩展是非确定性。在这里，非确定性应被视为在不同执行分支之间自由选择的能力。如果一个分支未被选中，那么它就简单地消失。在 Bims 中，我们可以将非确定性作为一个 or-语句引入：

\( S ::= \cdots \mid S_1 \text{ or } S_2. \)

\( S_1 \text{ or } S_2 \) 此时应读作“程序可以选择执行 \( S_1 \) 或 \( S_2 \)”。这被称为有界非确定性，因为在单个转换步骤中的潜在选择数量是有界的。

非确定性是一种通常不出现在编程语言中的语言构造，因为它难以实现。如何实现真正的自由选择？在实际实现中，有界非确定性可以使用随机数生成器作为“抛硬币”来实现。另一方面，非确定性在算法规范中很有用，并且在某些并行计算形式主义中，如 CSP (Hoare, 1988) 和 CCS (Milner, 1989)，它是一个核心特性。

为非确定性提供操作语义是简单直接的。表 5.3 包含了 or-语句的大步转换规则。

| 规则 | 转换 |
| :--- | :--- |
| [or-1BSS] | \(\frac{\langle S_1, s \rangle \to s'}{\langle S_1 \text{ or } S_2, s \rangle \to s'}\) |
| [or-2BSS] | \(\frac{\langle S_2, s \rangle \to s'}{\langle S_1 \text{ or } S_2, s \rangle \to s'}\) |

表 5.3 or-语句的大步转换规则

表 5.3 的规则捕捉了这样的直觉：执行 \( S_1 \text{ or } S_2 \) 的效果将是执行 \( S_1 \) 的效果或执行 \( S_2 \) 的效果。

### 示例 5.15

我们有如下转换

```
\(\langle x:= 1 \text{ or } (x:=2; x:= x+3), s \rangle \to s[x \mapsto 1]\)
```

和

```
\(\langle x:= 1 \text{ or } (x:=2; x:= x+3), s \rangle \to s[x \mapsto 5].\)
```

我们也可以给出非确定性的小步语义。这里的想法是，执行 \( S_1 \text{ or } S_2 \) 的第一步是在 \( S_1 \) 和 \( S_2 \) 之间进行选择。规则如表 5.4 所示。

### 示例 5.16

根据我们的小步语义，我们得到如下转换序列

```
\(\langle x:= 1 \text{ or } (x:=2; x:= x+3), s \rangle \Rightarrow^* s[x \mapsto 1]\)
```

| 规则 | 转换 |
| :--- | :--- |
| [or-1sss] | <S1 or S2, s> => <S1, s> |
| [or-2sss] | <S1 or S2, s> => <S2, s> |

表 5.4 or-语句的小步转换规则

和

```
<(x := 1) or (x:=2; x:= x+3), s> =>* s[x \mapsto 5].
```

两种语义对非确定性提供了不同的解释。考虑语句 (x := 1) or while (0=0) do skip。由于对于状态集 States 中的任何 s, s'，都不存在转换 (while (0=0) do skip, s) -> s'，因此唯一适用的规则是 [or-1sss]，因此我们有如下转换

```
<(x := 1) or while (0=0) do skip, s> -> s[x \mapsto 1].
```

因此可以说，我们的大步语义抑制了无限循环，即不幸的选择不会导致转换。这被称为天使式非确定性。

小步语义不抑制无限循环。这里我们有两个转换序列。一个是

```
<(x := 1) or while (0=0) do skip, s> => (x := 1, s) => s[x \mapsto 1].
```

另一个是无限序列

```
<(x := 1) or while (0=0) do skip, s> => (while (0=0) do skip, s) => ...
```

因此，不幸的选择在我们的小步语义中也会导致转换。这被称为恶魔式非确定性。

因此，一个非常现实的问题是：我们希望在语义中描述什么？在某些编程语言和某些情况下，无限循环可能非常可取。例如，可以将操作系统视为一个永不应该终止的计算。

如果有人想要推理非终止计算的属性，那么这意味着必须能够描述此类计算的存在。

### 问题 5.17

将语句 morph(x) 引入 Bims。该语句导致一种无界非确定性；完成后，变量 x 的值将是一个任意整数。给出 morph 语句的大步语义和小步语义。如果 Bims 中已经有 or-语句可用，那么该语句是必要的补充吗？

## 5.6 并发

作为我们的最后一个示例，我们将简要地看一下非通信并行性——与例如 CSP (Hoare, 1988) 和 CCS (Milner, 1989) 中发现的基于通道的并发（也是第 8 章的重点）相对。在 Bims 中，我们按如下方式引入 par-语句：

```
S ::= ... | S1 par S2.
```

S1 par S2 的预期含义是 S1 和 S2 并行执行。

由此我们的意思是，两个语句的执行是交错的。这意味着语句

```
x:=1 par (x:=2; x:= x+3)
```

可能会给我们 x 的三个不同值，即 1、4 和 5。如果我们先执行语句 x:=1，最终我们会得到 x 的值为 5。另一方面，如果我们先执行 x:= 2，然后执行 x:=1，最后执行 x:= x+3，我们得到 4。

### 稍作思考 5.18

我们如何得到 x 的最终值为 1？我们可以通过表 5.5 的小步转换规则来捕捉这一点。规则 [PAR-1sss] 和 [PAR-2sss] 涵盖左侧并行组件 S1 进行一步的情况。如果组件在一步内终止，它就消失。规则 [PAR-3sss] 和 [PAR-4sss] 是类似的，适用于右侧组件。

### 示例 5.19

我们可以使用表 5.5 的规则来找到转换序列

```
<x:= 1 par (x:=2; x:= x+3), s> => (<x:=2; x:= x+3), s[x \mapsto 1]>
=> (x:= x+3, s[x \mapsto 2])
=> s[x \mapsto 5]
```

和

```
<x:= 1 par (x:=2; x:= x+3), s> => (x:= 1 par (x:= x+3), s[x \mapsto 2])
=> (x:= x+3, s[x \mapsto 1])
=> s[x \mapsto 4]
```

和

```
<x:= 1 par (x:=2; x:= x+3), s> => (x:= 1 par (x:= x+3), s[x \mapsto 2])
=> (x:= 1, s[x \mapsto 5])
=> s[x \mapsto 1].
```

| 规则 | 推理规则 |
| :--- | :--- |
| [PAR-1SSS] | \(\frac{\langle S_1, s \rangle \Rightarrow \langle S'_1, s' \rangle}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S'_1 \mathbf{par} S_2, s' \rangle}\) |
| [PAR-2SSS] | \(\frac{\langle S_1, s \rangle \Rightarrow s'}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S_2, s' \rangle}\) |
| [PAR-3SSS] | \(\frac{\langle S_2, s \rangle \Rightarrow \langle S'_2, s' \rangle}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S_1 \mathbf{par} S'_2, s' \rangle}\) |
| [PAR-4SSS] | \(\frac{\langle S_2, s \rangle \Rightarrow s'}{\langle S_1 \mathbf{par} S_2, s \rangle \Rightarrow \langle S_1, s' \rangle}\) |

表 5.5 par-语句的小步语义

| 规则 | 推理规则 |
| :--- | :--- |
| [PAR-1BSS] | \(\frac{\langle S_1, s \rangle \to s' \quad \langle S_2, s' \rangle \to s''}{\langle S_1 \mathbf{par} S_2, s \rangle \to s''}\) |
| [PAR-2BSS] | \(\frac{\langle S_2, s \rangle \to s' \quad \langle S_1, s' \rangle \to s''}{\langle S_1 \mathbf{par} S_2, s \rangle \to s''}\) |

表 5.6 par-语句大步转换规则的一次尝试

并行算子的大步语义会是什么样子？一种尝试是使用表 5.6 的转换规则。

但是，这里缺少了一些东西！现在无法描述各个步骤的交错。表 5.6 的规则告诉我们，要么先执行完所有的 \(S_1\) 再执行 \(S_2\)，要么反之。这是因为大步语义的原子步骤对应于整个语句的执行。换句话说，如果我们想要描述并行计算，大步语义将毫无用处。

### 问题 5.20

考虑新语句 **原子** \(S\) **结束**，其直观含义是 \(S\) 应该不可分割地执行，即 \(S\) 的执行不允许与任何其他命令的执行交错。
