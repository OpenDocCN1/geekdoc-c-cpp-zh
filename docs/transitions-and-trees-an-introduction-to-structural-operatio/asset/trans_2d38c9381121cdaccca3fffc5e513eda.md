

一个明显的补充是构建一个解析器，以 Bims 源代码作为输入并返回相应的数据类型值。

## B.2 过渡系统

我们以一种略微间接的方式表示过渡系统。让我们先考虑算术表达式的大步语义，然后再考虑语句的语义。

### B.2.1 程序状态

我们将程序状态集表示为从变量到整数的函数的数据类型。这变为

```
type Z = int
type T = bool
type States = Var -> Z
```

程序状态 [x |-> 3, y |-> 0] 描述为

```
fun s_init "x" = 3
  | s_init "y" = 0
```

### B.2.2 算术和布尔表达式的语义

我们用函数来描述过渡关系 ->_a

```
a_val :: aexp -> (States -> Z)
```

定义如下

a_val a s = v 当 s |- a ->_a v 时。

在 ->_a 的定义中的每个过渡规则都由 a_val 定义中的一个子句表示。例如，规则

```
[MULTbss] s |- a1 ->a v1   s |- a2 ->a v2
---------------------------------------- where v = v1 . v2
s |- a1 * a2 ->a v
```

变为

...

(* a_val 的其他子句 *)

```
a_val (Mult (a1, a2)) s = (a_val a1 s) * (a_val a2 s)
```

如果我们想找到算术表达式求值得到的值，我们可以将 a_val 应用于一个算术表达式和一个状态，例如

```
(* other clauses for a_val *)
a_val (Add ((N 2), (N 2))) s_init
```

## B.3 语句的大步语义

我们必须首先定义配置集。我们通过声明数据类型 config 来实现这一点

```
datatype config = Inter of Stm * States |
   Terminal of States
```

语句大步语义的实现遵循与算术表达式语义实现相同的思想。我们通过定义函数 bss_stm 来实现过渡关系 ->，给出如下

```
bss_stm S = s' if <S, s> -> s'.
```

bss_stm 的定义中必须为每个过渡规则提供一个子句。例如，规则

```
[COMPBSS] <S1, s> -> s'' <S2, s''> -> s'
-----------------------------
      <S1;S2, s> -> s'
```

变为

```
(* other clauses for bss_stm *)
```

```
bss_stm (Inter ((Comp (ss1, ss2)), s)) =
let val Terminal s' = bss_stm (Inter (ss1, s))
    val Terminal s'' = bss_stm (Inter (ss2, s'))
in Terminal s''
end;
```

要模拟 Bims 程序的执行，我们将 bss_stm 应用于一个配置。

**问题 B.1（重要）** 实现一个描述 **Aexp** 语义中推导树的 SML 数据类型，并定义一个函数 **maketree**，对于任何给定的配置 \(\langle S, s \rangle\)，如果存在这样的树，则返回根为 \(\langle S, s \rangle \Rightarrow s'\) 的推导树。

## B.4 语句的小步语义

实现 **Bims** 小步语义背后的思想与实现大步语义所用的思想完全类似。我们将过渡关系 \(\Rightarrow\) 实现为函数 **sss_stmt**，给出如下

```
sss_stmt S = \gamma if \langle S, s \rangle \Rightarrow \gamma.
```

与之前一样，过渡规则变为函数定义中的子句。规则

```
[COMP-1sss] \frac{\langle S_1, s \rangle \Rightarrow \langle S'_1, s' \rangle}{\langle S_1; S_2, s \rangle \Rightarrow \langle S'_1; S_2, s \rangle}

[COMP-2sss] \frac{\langle S_1, s \rangle \Rightarrow s'}{\langle S_1; S_2, s \rangle \Rightarrow \langle S_2, s' \rangle}
```

变为

```
sss_stmt (Inter (Comp (ss1, ss2)) s) =
case sss_stmt (Inter (ss1, s)) of
  Inter (ss1',s') => Inter (Comp (ss1', ss2)) s',
| Terminal s' => Inter (ss2,s'));
```

请注意，规则的侧边条件如何对应 case 构造。

**问题 B.2** 实现 **Aexp** 的小步语义。

## B.5 并行性

当我们实现描述具有非确定性语言的过渡规则时——例如 **Bims** 的非确定性选择或并行组合扩展——我们必须以某种不同的方式进行。

考虑扩展了并行组合的 **Bims** 语义。这里我们实现函数 **sss_stmt**:

sss_stm <S, s> = {γ | (S, s) => γ}。

也就是说，对于任何给定的配置，我们计算*所有可能的直接后继配置的集合*。SML 中没有集合类型，因此我们定义 `sss_stm` 使其返回所有直接后继配置的*列表*。

考虑规则

```
[PAR-1-sss] <S1, s> => <S1', s'> / <S1 par S2, s> => <S1' par S2, s'>
```

```
[PAR-2-sss] <S1, s> => s' / <S1 par S2, s> => <S2, s'>
```

```
[PAR-3-sss] <S2, s> => <S2', s'> / <S1 par S2, s> => <S1 par S2', s'>
```

```
[PAR-4-sss] <S2, s> => s' / <S1 par S2, s> => <S1, s'>
```

这些共同在 `sss_stm` 的定义中产生以下子句。我们定义辅助函数 *左合并* 和 *右合并*。它们分别将左组件和右组件的后继配置列表与另一个并行组件的后继列表组合成一个新的配置列表。

```
local
fun leftcombine (Inter (ss1,s1) :: l1) ss2 =
    (Inter (Par (ss1,ss2),s1)) :: (leftcombine l1 ss2)
  | leftcombine ( (Terminal s1) :: l1) ss2 =
    (Inter (ss2,s1)) :: (leftcombine l1 ss2)
  | leftcombine [] ss2 = []
```

```
fun rightcombine ss1 (Inter (ss2,s2)) :: l2) =
(Inter (Par (ss1,ss2),s2)) :: (rightcombine ss1 l2)
| rightcombine ss1 ( (Terminal s2) :: l2) =
(Inter (ss1,s2)) :: (rightcombine ss1 l2)
| rightcombine ss1 [] = []
```

```
in
...
(* other clauses for sss_stm *)
sss_stm (Inter ((Par (ss1, ss2)), s)) =
let val ss1parts = (sss_stm (Inter (ss1, s)))
val ss2parts = (sss_stm (Inter (ss1, s)))
val ss1results = leftcombine ss1parts ss2
val ss2results = rightcombine ss1 ss2parts
in ss1results @ ss2results
end;
end;
```

## 参考文献

- Abadi, M., and Gordon, A. D. 1999. 加密协议演算：spi 演算。*信息与计算*，**148**(1), 1–70.
- Aceto, L., Ingólfsdóttir, A., Larsen, K.G., and Srba, J. 2007. *响应系统：建模、规范与验证*. 剑桥：剑桥大学出版社.
- Aczel, P. 1988. *非良基集合*. CSLI 讲义，第 14 卷。斯坦福：语言与信息研究中心.
- Allison, L. 1987. *指称语义实用介绍*. 剑桥：剑桥大学出版社.
- Alves-Foss, J. (编). 1999. *Java 的形式语法与语义*. 计算机科学讲义，第 1523 卷。柏林：Springer-Verlag.
- Amadio, R. M., and Curien, P.-L. 1998. *域与 Lambda 演算*. 剑桥：剑桥大学出版社.
- Apt, K. R. 1981. Hoare 逻辑十年：综述 – 第 1 部分。*ACM 程序设计语言与系统事务*，**3**(4).
- Backus, J. 1978. 编程能否摆脱 von Neumann 风格？*ACM 通讯*，**21**(8), 613–641.
- Backus, J., and Naur, P. 1960. 算法语言 ALGOL 60 报告。*ACM 通讯*，**3**, 299–314.
- Backus, J., and Naur, P. 1963. 算法语言 ALGOL 60 修订报告。*ACM 通讯*，**6**(1), 1–20.
- Bengtsson, J., Larsen, K. G., Larsson, F., Pettersson, P., and Yi, W. 1995. UPPAAL - 实时系统自动验证工具套件。收录于 Alur, R., Henzinger, T. A., and Sontag, E. D. (编), *混合系统*。计算机科学讲义，第 1066 卷。柏林：Springer-Verlag。页 232–243。
- Berry, G., and Boudol, G. 1992. 化学抽象机。*理论计算机科学*，**96**(1), 217–248.
- Board, Ariane 501 Inquiry. 1996. *报告*. `http://esamultimedia.esa.int/docs/esa-x-1819eng.pdf`.
- Börger, E., Fruja, N. G., Gervasi, V., and Stärk, R. F. 2005. C# 语义的高级模块化定义。*理论计算机科学*，**336**(2–3), 235–284.
- Bradfield, J., and Stirling, C. 2001. 模态逻辑与 mu-演算：导论。收录于 Bergstra, J. A., Ponse, A., and Smolka, S. A. (编), *过程代数手册*。阿姆斯特丹：Elsevier Science。第 1.4 章。

