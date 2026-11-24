

ready(laser)
ready(laser) | job(f1).

Reactions are denoted D or J > P, where J denotes a join pattern that existing molecules in the solution must match for the reaction to take place, and P denotes the molecules that result from the reaction. For example:

```
D = ready(printer) | job(file) > printer(file).
```

Notice that | has precedence over >, i.e., the preceding definition means (ready(printer) | job(file)) > printer(file).

Combining a multiset of reaction rules with a multiset of molecules produces the higher-order solution, R |- M. For example:

```
D = ready(printer) | job(file) > printer(file)
D |- ready(laser) | job(f1)
->
D |- laser(f1).
```

Notice that the formal parameters of J have been instantiated to the actual arguments that caused the join pattern to match, that is, the substitution ([laser,f1]/(printer,file)) was applied to P. A pictorial representation of this interaction is shown in figure 5.1.

Since the join calculus is a reflective model, reaction rules can be added to the solution by molecules, using the defining molecule primitive, def D in P. For example, the following derivation adds the reaction rule to the solution, before the reaction takes place:

![](img/ee1d222bab0953ae7d3b05a91d883d91_98_0.png)

### 图 5.1 连接演算中化学反应的图形表示。

| 非终结符 | 产生式 | 描述 |
|---|---|---|
| P | `x(𝑣̄)` | 原子 |
| P | `def D in P` | 定义 |
| P | `P | P` | 分子 |

| 非终结符 | 产生式 | 描述 |
|---|---|---|
| D | `J > P` | 反应规则 |
| D | `D \land D` | 多重集构造子 |

| 非终结符 | 产生式 | 描述 |
|---|---|---|
| J | `x(𝑣̄)` | 原子模式 |
| J | `J | J` | 分子模式 |

### 图 5.2 连接演算语法。

```
∅ ⊢ def D in ready(laser) | job(f1)
⇐⇒ D ⊢ ready(laser) | job(f1)
```

Structural equivalence, denoted by ⇒ relates these two solutions.

The formal syntax of the join calculus is depicted in figure 5.2. Processes are either atoms which can be regarded as asynchronous polyadic messages x(𝑣̄), definitions of new reaction rules, or parallel compositions of other processes. Definitions are multisets of reaction rules, of the form J > P, connected by the ∧ operator, that match patterns J receiving messages to guarded processes P.

Join patterns are compositions of atom patterns of the form x(𝑣̄), where x is called a defined port name and 𝑣̄ are called received names. There is a syntactic restriction on join patterns, which disallows a received variable from appearing twice in the same pattern J. This prevents using join patterns for comparison of names.

## 5.1.1 自由变量和绑定变量

The sets of received, bound, and free variables are inductively defined as depicted in figure 5.3. We use the notation u ∈ 𝑣̄ to mean the set {v₀, ..., vₙ}, if 𝑣̄ = v₀, ..., vₙ. The only binding construct is the definition primitive def J > P in P', however it binds differently defined variables and received variables. Received variables in J are only bound in the consequent of the reaction rule P, while defined variables in J are bound in the whole defining process, that is in both P and P'.

For example, consider again the join calculus expression:

```
def ready(printer) | job(file) > printer(file) in ready(laser) | job(f1).
```

### 接收变量（连接模式 J）

rv(x(\tilde{v})) \triangleq \{u \in \tilde{v}\}
rv(J | J') \triangleq rv(J) \cup rv(J') \quad \text{assuming } rv(J) \cap rv(J') = \emptyset

### 定义变量（连接模式 J 和定义 D）

dv(x(\tilde{v})) \triangleq \{x\}
dv(J | J') \triangleq dv(J) \cup dv(J')
dv(J > P) \triangleq dv(J)
dv(D \land D') \triangleq dv(D) \cup dv(D')

### 自由变量（定义 D 和进程 P）

fv(J > P) \triangleq dv(J) \cup (fv(P) - rv(J))
fv(D \land D') \triangleq fv(D) \cup fv(D')
fv(x(\tilde{v})) \triangleq \{x\} \cup \{u \in \tilde{v}\}
fv(def D in P) \triangleq (fv(P) \cup fv(D)) - dv(D)
fv(P | P') \triangleq fv(P) \cup fv(P')

### 图 5.3 接收变量、定义变量和自由变量。

Let J = ready(printer) | job(file), P = printer(file), and P' = ready(laser) | job(f1). The free variables in the expression def J > P in P' are laser and f1. The variables printer and file, which appear free in P, are bound in J > P, since they are received variables in J. The variables ready and job, which appear free in P', are bound by the process def J > P in P' since they are defined variables in J and therefore J > P. Notice that any occurrence of printer or file in P' would appear free in def J > P in P'. Conversely, occurrences of ready or job in P would be bound by the defined process port names.

## 5.2 运行语义

The operational semantics of the join calculus is given by a set of heating and cooling reversible rules, denoted by =, and by a single reduction rule, denoted by ->, as shown in figure 5.4. These rules operate on solutions of the form R |- M, where we only display the reaction rules and molecules in the solution in focus, i.e., those

| 规则 | 定义 |
|---|---|
| (str-join) | `\|- P \| Q <=> \|- P \uplus Q` |
| (str-and) | `D \land E \|- ... D \uplus E \|- ...` |
| (str-def) | `\|- def D in P <=> D \sigma_j \|- P \sigma_j` |
| (red) | `J > P \|- J \sigma_r \rightarrow J > P \|- P \sigma_r` |

### 图 5.4 连接演算运行语义。

that participate in the transition. These are taken from the multisets R and M respectively.

The first three rules are reversible, and correspond to a notion of structural equivalence, including reflection. The last rule is the only reduction rule in the join calculus.

The first two structural rules, (str-join) and (str-and), essentially say that the parallel composition operator for processes, |, and the multiset union operator for reaction rules, \land, are both commutative and associative.

The third structural rule, (str-def), specifies the *heating* of a defining molecule, def D in P, which changes the multiset of reaction rules, R, by adding a new definition D. The substitution \sigma_j is applied to both D and P to ensure that the defined variables, dv(D) are fresh, i.e., dom(\sigma_j) = dv(D) \land ran(\sigma_j) \land fn(R \ M) = \emptyset. This substitution thus ensures that the scope of defined names is static. By applying the rule from right to left, we can also extrude the scope of defined variables, as in the pi calculus (see section 3.1.2).

The reduction rule, (red), defines a single computation step where the join pattern J is matched by a molecule in the solution, using substitution \sigma_r, whose domain is the received variables rv(J). The molecule on the right-hand side of the reaction rule, P, is placed in the solution, once the substitution \sigma_r has been applied. We can think of defined variables as ports, received variables as formal arguments, and applying the substitution \sigma_r to P as replacing formal arguments by actual arguments according to the pattern match (actually received names).

Let us consider some sample join calculus expressions from (Fournet and Gonthier, 1996):

## 示例 5.1

```
def x(u) > y(u) in P.
```

In this join calculus expression, x is a defined name, bound in P, while y is a free variable. The expression takes names transmitted locally over x in P and forwards them outside the definition over y. This is illustrated by the following sequence of transition steps, assuming P = (x(u) | x(u)):

```
\emptyset \vdash \text{def } x(u) > y(u) \text{ in } x(v) \mid x(w)
\equiv x(u) > y(u) \vdash x(v) \mid x(w)
\equiv x(u) > y(u) \vdash x(v) \uplus x(w)
\longrightarrow x(u) > y(u) \vdash y(v) \uplus x(w)
\equiv \emptyset \vdash (\text{def } x(u) > y(u) \text{ in } x(w)) \uplus y(v).
\equiv \emptyset \vdash y(v) \mid \text{def } x(u) > y(u) \text{ in } x(w).
```

Notice that in the reduction step, we apply the substitution $\{v/u\}$ to the right-hand side of the reaction rule, $y(u)$, to get the replacing atom in the solution: $y(v)$. Also, notice that the cooling rule, $(str-def)$, when applied from right to left, to get to the solution 5.1 only considers the atom $x(w)$. This is possible because the only defined variable, $x$, does not appear free in the rest of the solution: the atom $y(v)$.

## 示例 5.2

```
def y(u) > x(u) in def x(u) > y(u) in P.
```

In this expression, any free occurrences of $x$ in $P$ are bound by the second definition. However, the leftmost occurrence of $x$ appears free. The rightmost $y$, as well as any free occurrences of $y$ in $P$ are bound by the first definition. This join calculus expression takes names communicated over the local $x$ and in two steps forwards them to the outside over the nonlocal name $x$. This is illustrated by the following sequence of steps, assuming $P = (x(v) \mid Q)$:

```
\emptyset \vdash \text{def } y(u) > x(u) \text{ in } \text{def } x(u) > y(u) \text{ in } (x(v) \mid Q):
\equiv y(u) > x(u) \vdash \text{def } x(u) > y(u) \text{ in } (x(v) \mid Q)
\equiv y(u) > x(u) \uplus x'(u) > y(u) \vdash (x'(v) \mid Q[x'/x])
\equiv y(u) > x(u) \uplus x'(u) > y(u) \vdash x'(v) \uplus Q[x'/x]
\longrightarrow y(u) > x(u) \uplus x'(u) > y(u) \vdash y(v) \uplus Q[x'/x]
\longrightarrow y(u) > x(u) \uplus x'(u) > y(u) \vdash x(v) \uplus Q[x'/x]
\equiv y(u) > x(u) \vdash (\text{def } x(u) > y(u) \text{ in } Q) \uplus x(v)
\equiv \emptyset \vdash (\text{def } y(u) > x(u) \text{ in } \text{def } x(u) > y(u) \text{ in } Q) \uplus x(v)
\equiv \emptyset \vdash x(v) \mid \text{def } y(u) > x(u) \text{ in } \text{def } x(u) > y(u) \text{ in } Q.
```

Notice that to get to the solution 5.2 we apply the rule $(str-def)$ from left to right. However, we cannot use for $\sigma_j$ the empty substitution, since the defined variable $x$ appears free in the multiset of rules $\mathcal{R}$, i.e., $x \in fv(y(u) > x(u))$. Therefore, we must

