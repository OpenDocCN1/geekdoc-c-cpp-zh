

源于第3.6节中关于约简λ演算表达式的内容。如果标识符I在逻辑断言Q中不被存在量词“there exists”或全称量词“for all”约束，则称其在Q中是自由的。因此，在下面的断言中，j是自由的，但i是受约束的（因此不是自由的）：

```
Q = (for all i, a[i] . a[i|j])
```

在此情况下，Q[I/j] = (for all i, a[i] . a[I|])，Q[I|j] = Q。在常见的断言中，这不应成为问题，在没有量词的情况下，可以简单地将Q[E/I]理解为将所有i的出现替换为E。

公理语义 wp(I := E . Q) = Q[E/I] 简单地说，为了在赋值 I := E 之后Q为真，Q关于I所说的内容在执行赋值之前必须关于E为真。

下面举几个例子来解释赋值的语义。

首先，考虑前面的例子 wp(x := x + 1 . x > 0)。这里 Q = (x > 0)，且 Q[x + 1/x] = (x + 1 > 0)。因此，

```
wp(x := x + 1 . x > 0) = (x + 1 > 0) = (x > -1)
```

这与我们之前得到的结果一致。同样，

```
wp(x := x + 1, x = A) = (x = A)[(x + 1)/x]
= (x + 1 = A)
= (x = A - 1)
```

### If 语句。

请回顾，我们示例语言中 if 语句的语义有些不同寻常：if E then L1 else L2 fi 表示，当 E 的值大于 0 时执行 L1，当 E 的值小于或等于 0 时执行 L2。该语句的最弱前置条件定义如下：

```
wp(if E then L1 else L2 fi, Q) = (E > 0 → wp(L1, Q)) and (E <= 0 → wp(L2, Q))
```

作为示例，我们计算

```
wp(if x then x := 1 else x := -1 fi, x = 1) =
(x > 0 → wp(x := 1, x = 1)) and (x <= 0 → wp(x := -1, x = 1))
```

回顾 (P -> Q) 等同于 Q 或非 P（参见练习 12.1），我们得到

```
(x > 0 → 1 = 1) = ((1 = 1) or not(x > 0)) = true
```

和

```
(x <= 0 → 1 = 1) = (-1 = 1) or not(x <= 0) =
not(x <= 0) = (x > 0)
```

因此

```
wp(if x then x := 1 else x := -1 fi, x = 1) = (x > 0)
```

这与我们预期一致。

### While 语句。

如第12.1节所定义，while 语句 while E do L od 会一直执行，只要 E > 0。与其他形式语义方法一样，while 循环的语义存在特殊问题。我们必须基于循环执行的次数给出一个归纳定义。设 $H_i(\text{while } E \text{ do } L \text{ od}, Q)$ 表示循环执行 $i$ 次并终止于满足 $Q$ 的状态的语句。显然

$H_0(\text{while } E \text{ do } L \text{ od}, Q) = E \le 0 \text{ and } Q$

和

$H_i(\text{while } E \text{ do } L \text{ od}, Q) = E > 0 \text{ and } wp(L, Q \text{ and } E \le 0) = E > 0 \text{ and } wp(L, H_{i-1}(\text{while } E \text{ do } L \text{ od}, Q))$

继续这种方式，我们一般有

$H_{i+1}(\text{while } E \text{ do } L \text{ od}, Q) = E > 0 \text{ and } wp(L, H_i(\text{while } E \text{ do } L \text{ od}, Q))$

现在我们定义

$wp(\text{while } E \text{ do } L \text{ od}, Q) = \text{there exists an } i \text{ such that } H_i(\text{while } E \text{ do } L \text{ od}, Q)$

请注意，对 while 语义的此定义要求 while 循环必须终止。因此，一个非终止循环的最弱前置条件始终为 false；也就是说，它永远无法使后置条件为真。例如，

$wp(\text{while } 1 \text{ do } L \text{ od}, Q) = \text{false, for all } L \text{ and } Q$

我们刚刚给出的循环语义有一个缺点，即在公理语义的主要应用领域——程序正确性证明中——非常难以使用。在下一节中，我们将描述一种更实用的循环语义近似。

## 12.5 程序正确性证明

公理语义理论被开发为证明程序和程序片段正确性的工具，并且这仍然是其主要应用。在本节中，我们将使用上一节的公理语义来证明用我们示例语言编写的程序的属性。

我们在上一节中已经提到，程序 $C$ 的规格说明可以写成 $\{P\} C \{Q\}$，其中 $P$ 表示程序开始时预期成立的条件集合，$Q$ 表示希望在执行代码 $C$ 后为真的条件集合。作为示例，我们给出了对数组 a[1]...a[n] 进行排序的程序的以下规格说明：

```
{n >= 1 and for all i, 1 <= i <= n, a[i] = A[i]}
sort program
{sorted(a) and permutation(a, A)}
```

可在我们示例语言中编写的程序的两个更简单的规格说明示例如下：

- 1. 一个交换 x 和 y 值的程序：

```
{x = X and y = Y}
swappy
{x = Y and y = X}
```

- 2. 一个计算小于或等于正整数 n 的整数之和的程序：

```
{n > 0}
sum_to_n
{sum = 1 + 2 + ... + n}
```

我们将给出正确性证明，证明我们提供的两个程序满足 (1) 和 (2) 的规格说明。

请回顾上一节，C 满足规格说明 [P] C [Q] 的条件是 P -> wp(C,Q)。因此，要证明 C 满足一个规格说明，需要两个步骤：首先，我们必须从公理语义和 wp 的一般性质中计算 wp(C,Q)；其次，我们必须证明 P -> wp(C,Q)。

- 1. 我们声称以下程序是正确的：

```
{x = X and y = Y}
t := x;
x := y;
y := t
{x = Y and y = X}
```

我们首先按如下方式计算 wp(C,Q)：

```
wp[t := x ; x := y ; y := t : x = Y and y = X]
= wp[t := x, wp[x := y, wp[y := t : t, x = Y and y = X])]
= wp[t := x, wp[x := y, wp[y := t : t, x = Y and y = X])]
= wp[t := x, wp[x := y, wp[y := t : t, x = Y])]
and wp(y := t : x = Y, wp[y := t : t, x = Y]))
= wp[t := x, wp[x := y, wp[y := t : y, wp(y := t : t, y = Y]))]
and wp(t := x, wp[x := y, wp[y := t : t, y = X]))
```

根据合取的分配律和语句列表的公理语义。现在

wp(t := x, wp(x := y, wp(y := t : x = Y)) = wp(t := x, y = Y) = (y = Y)

和

wp(t := x, wp(x := y, wp(y := t := x, y = X))) =
wp(t := x, wp(x := y, t = X)) = wp(t := x, t = x) = (x = X)

根据赋值的替换规则。因此，

```
wp(t := x; x := y; y := t, x = Y and y = X) = (y = Y and x = X)
```

第二步是证明 P -> wp(C,Q)。但在此例中，P 实际上等于最弱前置条件，因为 P = (x = X and y = Y)。由于 P = wp(C,Q)，显然也有 P -> wp(C,Q)。正确性证明完成。

- 2. 我们声称以下程序是正确的：

```
{n > 0}
i := n;
sum := 0;
while i do
  sum := sum + i;
  i := i - 1
od
{sum = 1 + 2 + ... + n}
```

现在的问题是，我们的 while 语句语义过于复杂，难以用于证明正确性。要证明一个 while 语句的正确性，我们实际上不需要完全推导其最弱前置条件 wp(while ... , Q)，只需要一个近似，即某个断言 W，使得 W -> wp(while ... , Q)。然后，如果我们能证明 P -> W，我们也就证明了 {P} while ... {Q} 的正确性，因为 P -> W 和 W -> wp(while ... , Q) 蕴含 P -> wp(while ... , Q)。

我们按以下方式进行。给定循环 while E do L od，假设我们找到一个断言 W，使得以下三个条件成立：

- (a) W and (E > 0) -> wp(L,W)
- (b) W and (E <= 0) -> Q
- (c) P -> W

然后，如果我们知道循环 while E do L od 终止，则必须有 W -> wp(while E do L od, Q)。这是因为每次循环执行时，根据条件 (a)，W 继续为真；当循环终止时，条件 (b) 表示 Q 必须为真。最后，条件 (c) 意味着 W 是 wp(while ... , Q) 所需的近似。

满足条件 (a) 的断言 W 被称为循环 while E do L od 的循环不变式，因为循环的重复会使 W 保持为真。一般来说，循环有许多不变式 W，要证明循环的正确性，有时需要一点技巧来找到一个合适的 W，即一个同时满足条件 (b) 和 (c) 的 W。

然而，在我们的示例程序中，循环不变式并不难找到：

W = (sum = (i + 1) + ... + n and i >= 0)

