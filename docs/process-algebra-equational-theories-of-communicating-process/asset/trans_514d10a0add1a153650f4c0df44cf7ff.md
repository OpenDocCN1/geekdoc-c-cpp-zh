

$X_5 = five.S_2 + 0$
$X_6 = \tau.six.1$

那么，$C = \{S_2, X_0, X_1, X_2, X_4, X_5\}$ 是 $I = \{throw, one, two, three, four, five\}$ 的一个保守簇，其退出为 $X_6$，适用于任何过程 $\mu X.E$ 且 $X \in C$。注意，方程中的零项对应于空求和。它们被包含进来是为了说明方程如何符合定义 8.8.15。

**定义 8.8.17 (CFAR$^b$)** 设 $E$ 是一个包含递归变量 $X$ 的受保护递归规范，且 $I \subseteq A$。设 $C$ 是 $\mu X.E$ 中 $I$ 的一个有限保守簇，并设 $U$ 是簇 $C$ 的退出集合。那么，以下恒等式可推导。

```
$\tau.\tau_I(X) = \tau.(\sum_{Y \in U} \tau_I(Y)) \quad (\text{CFAR}^b)$.
```

注意，CFAR$^b$ 与 KFAR$^b$ 一样，是一个条件公理。它对理论 TCP$_{rec}(A, \gamma)$ 的标准项模型有效（Baeten & Weijland, 1990; Vaandrager, 1986）。

**示例 8.8.18 (CFAR$^b$ 的应用)** 回到示例 8.8.16。给定的簇 $C$ 是有限的。考虑由 $X_0$ 指定的过程。根据 CFAR$^b$，可得

```
(TCP$_{rec}$ + CFAR$^b$)(A, \gamma) \vdash \tau.\tau_I(X_0) = \tau.\tau_I(X_6) = \tau.six.1.
```

此结果容易导出以下结果

```
(TCP$_{rec}$ + CFAR$^b$)(A, \gamma) \vdash \tau_I(S_2) = \tau.six.1.
```

这是期望的结果，如示例 8.8.14 所述。

## 练习

- 8.8.1 回顾第 7.6 节中关于双缓冲区的规范和计算。带有输入通道 $i$ 和输出通道 $o$ 的双缓冲区由以下方程给出：

```
$Buf2 = 1 + \sum_{d \in D} i?d.B_d, \text{ and, for all } d \in D,$
$B_d = o!d.Buf2 + \sum_{e \in D} i?e.o!d.B_e.$
```

假设 $Buf1_{pq}$ 是一个带有输入端口 $p$ 和输出端口 $q$ 的单位置缓冲区，即，

```
$Buf1_{pq} = 1 + \sum_{d \in D} p?d.q!d.Buf1_{pq}.$
```

并假设标准通信函数 \(\gamma_S\)（参见定义 7.3.1），证明
\((\text{TCP}_{\text{rec}} + \text{RSP})(A, \gamma_S) \vdash \text{Buf}_2 = \tau(\delta(\text{Buf} \| I \| \text{Buf} \| I_0)),\)

其中 \(H = \{!d, !d' \mid d \in D\}\) 且 \(I = \{!d \mid d \in D\}\)。

- 8.8.2 证明递归规范 $\{X = i.\tau_{ij}(X).Y, Y = j.\tau_{ij}(X)\}$ 在基于根分支双相似性的理论 $\text{TCP}_{\text{rec}}(A, \gamma)$ 的标准项模型中有多于一个解。

- 8.8.3 尝试为递归规范定义受保护性的概念，这类规范与定义 8.8.3（$\text{TCP}_{\text{rec}}(A, \gamma)$ 中的受保护性）所允许的不同，可能包含抽象算子。像往常一样，该定义应保证每个受保护的递归规范在当前上下文中基于根分支双相似性的标准项模型中有唯一解。仅考虑有限规范。

- 8.8.4 证明 KFAR\(^\text{B}\) 推导规则的结论可以等价地表述如下：
\(\tau_I(x_1) = \tau_I(y_1) + \cdots + \tau_I(y_n).\)

- 8.8.5 设 \(I \subseteq A\) 为某个动作集合，并设 \(t \in A\) 为某个动作。按如下方式定义重命名函数（参见第 6.7 节）\(f\)：若 \(a \in I\)，则 \(f(a) = t\)；否则 \(f(a) = a\)。重命名算子 \(\rho_f\) 记作 \(\tau_I\)，称为预抽象算子。证明对于所有闭合的 \(\text{TCP}_{\text{rec}}(A, \gamma)\)-项 \(p\)，若 \(t\) 不出现在 \(p\) 中，则 \(\text{TCP}_{\text{rec}}(A, \gamma) \vdash \tau_I(p) = \tau_I(\tau_I(p))$。

假设该等式也对递归定义的过程成立，并重新考虑示例 8.8.14（掷骰子）。仅使用 \(\text{TCP}_{\text{rec}}(A, \gamma)\) 的公理和 KFAR\(^\text{B}\)，利用该等式推导 \(\tau_I(S5) = \tau.S1$。

- 8.8.6 证明 KFAR\(^\text{B}\) 可从 CFAR\(^\text{B}\) 推导出来。

- 8.8.7 假设有人从下图所示 3×3 网格的左下角开始随机行走。当到达右上角时，此人停止行走。描述此随机行走的过程 \(P$ 具有动作 begin、north、west、south、east、end。为 \(P$ 给出一个递归规范。令 \(I = \{\text{north, west, south, east}\}\) 并使用 CFAR\(^\text{B}\) 计算 \(\tau_I(P)$。此结果是否符合你的直觉？

![](img/619ff34883e27f18a1edbc94b2635249_312_0.png)

![](img/619ff34883e27f18a1edbc94b2635249_312_1.png)

- 8.8.8 制定 KFAR<sup>R</sup> 原则的一个变体，使其适用于不稳定发散的抽象（如练习 8.7.4 所述）。使用所得规则来建立示例 8.8.11（抛硬币）中所期望的恒等式。

## 8.9 交替位协议和队列的验证再探

再次考虑第 7.8 节中的交替位协议。在该节中，已经提到过程 \(\delta_T(S \| K \| L \| R)$ 在对内部动作进行抽象后，满足单位置缓冲区 \(\text{Buf}^1_{io}$ 的规范。在本章中，这些说法通过以下定理的正式推导得到支持。

### 定理 8.9.1 (交替位协议) 交替位协议是一个正确的通信协议，即，\(((\text{TCP}_{\text{rec}} + \text{HA}) + \text{RSP}^A)(A, \gamma_S) \vdash \tau_I(\delta_T(S \| K \| L \| R)) = \text{Buf}^1_{io}$。

其中 \(H = \{p?x, p!x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\}$ 且 \(I = \{p!x \mid x \in F \cup \{0, 1, \perp\}, p \in \{sk, kr, rl, ls\}\} \cup \{t\}$。

**证明.** 在第 7.8 节中，已为过程 \(\delta_T(S \| K \| L \| R)$ 推导出以下递归规范，其中使用了包括握手公理 HA 在内的若干公理。该规范使用递归变量 \(X, X1_d, X2_d, Y, Y1_d$ 和 \(Y2_d$（对于每个 \(d \in D$），其中过程 \(X$ 等于 \(\delta_T(S \| K \| L \| R)$：
\(X = 1 + \sum_{d \in D} ?d X1_d\)
\(X1_d = sk?d! . (t.kr!1.rl?1.(t.ls?1...X1_d + t.ls?1.X1_d)\)
\(X2_d = rl?0 . (t.kr?d!0.d!(t.kr?2...X2_d + t.kr?d!0.X2_d) + t.ls?0.Y)\)
\(Y = 1 + \sum_{d \in D} ?d Y1_d\)
\(Y1_d = sk?d! . (t.kr!1.rl?0.(t.ls?1...Y1_d + t.ls?0.Y1_d) + t.kr?d!1.d0.Y2_d)\)
\(Y2_d = rl?1 . (t.ls?1...sk?d!1.(t.kr?1...Y2_d + t.kr?d!1.Y2_d) + t.ls?1.X)\)

接下来，对于过程 $X1_d$，给出了一个使用额外递归变量 $Z_1, \cdots, Z_6$ 的替代递归规范。这样做的原因是上述递归规范与应用 CFAR$^b$ 所需的格式不太匹配。两个递归规范的等价性可以直接证明。

```
X1_d = sk\tau d.0.Z_1,
Z_1 = t.Z_2 + t.k\tau d!0.o!d.X2_d,
Z_2 = kr\downarrow.L_+.Z_3,
Z_3 = r!1.Z_4,
Z_4 = t.Z_5 + t.Z_6,
Z_5 = ls!1.X1_d,
Z_6 = ls!\downarrow.X1_d.
```

然后，$\{X1_d, Z_1, Z_2, Z_3, Z_4, Z_5, Z_6\}$ 是 $I$ 的一个有限保守簇，其退出为 $t.k\tau d!0.o!d.X2_d$。（注意，严格遵循定义 8.8.15（簇）时，退出应使用额外的递归变量来定义。）根据 CFAR$^b$，随后可得

```
(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(X1_d) = \tau_I(t.(k\tau d!0.o!d.X2_d) = \tau.o!d.\tau_I(X2_d).
```

因此，如图 7.9 所示的第一组内部步骤已消失。对围绕 $X2_d$ 的簇采用相同的程序。替代递归规范如下：

```
X2_d = r!0.Z_1,
Z_1 = t.Z_2 + t.ls!0.Y,
Z_2 = ls!\downarrow.L_+.Z_3,
Z_3 = sk\tau d.0.Z_4,
Z_4 = t.Z_5 + t.Z_6,
Z_5 = kr\tau d!0.X2_d,
Z_6 = kr!\downarrow.X2_d.
```

同样，由于 $\{X2_d, Z_1, Z_2, Z_3, Z_4, Z_5, Z_6\}$ 是 $I$ 的一个有限保守簇，可得：

```
(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(X2_d) = \tau.\tau_I(t.ls!0.Y) = \tau.\tau_I(Y).
```

结合这些结果可得

(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(X) = 1 + \sum_{d \in D} i?d.\tau_I(X1_d)
= 1 + \sum_{d \in D} i?d.o!d.\tau_I(X2_d)
= 1 + \sum_{d \in D} i?d.o!d.\tau_I(Y)
= 1 + \sum_{d \in D} i?d.o!d.\tau_I(Y).

同样，可以推导出

(TCP_{rec} + CFAR^b)(A, \gamma_S) \vdash
\tau_I(Y) = 1 + \sum_{d \in D} i?d.o!d.\tau_I(X).

现在，考虑受保护的递归规范：

W_1 = 1 + \sum_{d \in D} i?d.o!d.W_2,
W_2 = 1 + \sum_{d \in D} i?d.o!d.W_1.

显然，W_1 和 W_2 的方程可以从 (TCP_{rec} + CFAR^b)(A, \gamma_S) 中对 W_1 和 W_2 的以下两种替换推导出来：

W_1 \mapsto \tau_I(X)，以及 W_1 \mapsto Buf^1_{io}，
W_2 \mapsto \tau_I(Y)，W_2 \mapsto Buf^1_{io}。

使用 RSP，可得

(TCP_{rec} + CFAR^b + RSP)(A, \gamma_S) \vdash \tau_I(X) = Buf^1_{io}.

请注意，在交替位协议的验证中使用 CFAR^b 实际上意味着通道所做的选择是公平的。这样做排除了任何通道完全损坏的可能性。

为结束本节，再次考虑命题 7.7.4（队列）中证明相等的两个进程队列规范。这里给出了无界 FIFO 队列的另一个规范，该规范以本质方式使用抽象。以下规范背后的思想是，只要内部通信被隐藏，串联在一起的两个队列的行为就与单个队列完全相同。该思想在图 8.14 中得到说明。这里，

为 p = i, l, o 定义 H_p = {p!d, p?d | d \in D} 和 I_p = {p!d | d \in D}。考虑 Q^p 的以下递归规范。该规范有六个变量 Q^m，分别对应 {i, l, o} 中每一对不同的值，且 Q^p 使用辅助端口 r，使得 {p, q, r} = {i, l, o}。

