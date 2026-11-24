

小程序客户端首先使用名称服务器获取对单元小程序服务器的引用，然后创建一个用户位置来托管单元小程序，接着从服务器请求一个新的单元小程序，最后通过其导出的 put 和 get 方法与单元进行交互。

## 10.2 JoCaml 编程语言操作语义

### 10.2.1 并发执行的操作语义

JoCaml 的操作语义由一组加热和冷却的可逆规则给出，记为 \(\Rightarrow\)，以及一个归约规则，记为 \(\longrightarrow\)，如图 10.4 所示。这些规则作用于形式为 \(\mathcal{R} \vdash \mathcal{M}\) 的 *溶液*，其中我们只显示参与转换的溶液中的反应规则和分子。这些分别取自多重集 \(\mathcal{R}\) 和 \(\mathcal{M}\)。

前三条规则是可逆的，对应于结构等价的概念，包括自反性。最后一条规则是 JoCaml 中唯一的归约规则。我们假设纯 Objective Caml 表达式的语义被保留，也就是说，如果表达式 \(e\) 在 Objective Caml 中可以演变为 \(e'\)，那么相同的“纯”Objective Caml 归约可以应用于作为溶液中分子内部 JoCaml 表达式的 \(e\)。

前两个结构规则，(*str-join*) 和 (*str-and*)，本质上表示进程的并行组合算子 \(\mid\) 和反应规则的多重集并集算子 \(\text{or}\) 都满足交换律和结合律。我们忽略 \(\text{and}\) 定义算子，因为它从高效代码生成的角度很有用，但从语义角度看，它可以被 \(\text{or}\) 替换。

第三个结构规则，(*str-def*)，指定了定义分子 `def d in p` 的 *加热*，它通过添加新定义 \(d\) 来更改反应规则的多重集 \(\mathcal{R}\)。替换 \(\sigma_d\) 应用于 \(d\) 和 \(p\) 两者，以确保定义的变量 \(dv(d)\) 是 *新鲜* 的，即 \(dom(\sigma_d) = dv(d) \land ran(\sigma_d) \cap fn(\mathcal{R} \vdash \mathcal{M}) = \emptyset\)。因此，该替换确保了定义名称的作用域是静态的。通过从右向左应用该规则，我们还可以将定义变量的作用域外移，如同在 \(\pi\) 演算中一样。

![](img/ee1d222bab0953ae7d3b05a91d883d91_230_0.png)

归约规则 (red) 定义了一个单步计算，其中连接模式 j 由溶液中的一个分子匹配，使用替换 σr，其定义域为接收变量 rv(j)。一旦替换 σr 被应用，反应规则右侧的分子 pj 就会被放入溶液中。我们可以将定义的变量视为端口，将接收的变量视为形式参数，并将替换 σr 应用于 pj 视为根据模式匹配替换（实际接收名称）将形式参数替换为实际参数。再次，我们假设 Objective Caml 模式匹配语义被提升到 JoCaml 模式。

同步通道（reply to 和 ; 语法形式）的语义可以表示为从同步通信到带有显式延续通道的异步通信的翻译。例如，

```
def p(v) = reply to p in
spawn p(v); q ;;
```

可以翻译为延续传递风格，如下所示：

```
def c() = q
and p(v c) = c() in
spawn p(v c) ;;
```

其中，我们基本上将延续通道 c 作为额外参数传递给通道 p 上的消息，以通知 q 完成。请注意，该翻译不使用任何同步通信原语。

### 10.2.2 分布、移动性和故障检测的操作语义

JoCaml 的分布和移动性操作语义基于分布连接演算（Fournet et al., 1996），该演算为位置、移动性和故障检测扩展了连接演算的原语。图 10.5 说明了分布连接演算中的新原语及其等效的 JoCaml 原语。

JoCaml 中分布式和移动计算的语义遵循分布连接演算的语义。分布连接演算通过在嵌套（且可能失败）的位置树上实现扩展，扩展了连接演算。这些位置使用分布式自反化学抽象机建模，它是由 | 分隔的形式为 R_i ⊢ M_i 的溶液的多重集。每个局部溶液的演化方式与连接演算中相同。但是，溶液也可以通过分子自动迁移到可以根据定义进行反应的位置来进行交互（参见图 10.6 中的规则 (comm)）。通过仅允许每个名称在最多一个溶液中定义的格式正确机器，避免了跨多个位置的同步。

| 分布连接演算 | JoCaml | |
|---|---|---|
| `go [a,k]` | `go a; p` | 迁移 |
| `halt ()` | `halt ()` | 终止 |
| `fail [a,k]` | `fail a; p` | 故障检测 |
| `a[D : P]` | `let loc a d do p` | 创建 |

图 10.5
分布连接演算语法及其等效的 JoCaml 语法。

```
(comm)      |- x(y) || j|-p |-> |- || j|-p |- x(y)
            (x \in dv(j))

(str-loc)   let loc a d do p |-phi => |-phi || d |-phi_a p
            (a frozen)

(move)      let loc a d do p & go b; q |-psi || |-psi_b |->
            |-psi || let loc a d do p & q |-psi_b

(halt)      let loc a d do p & halt() |-phi --> failed loc a |-phi

(detect)    |-psi fail a ; p || |-phi_a --> |-psi p || |-phi_a
            (psi a location failed)
```

图 10.6
JoCaml 的分布和移动性操作语义。

位置树通过为位置分配名称（例如，a, b, ...）并使用名称字符串表示嵌套位置（例如，$\phi = ab$ 表示位置 $b$ 在位置 $a$ 内部）来建模。运行中的位置是标记的局部解 $\mathcal{R} |_\phi \mathcal{M}$。当一个位置失败时，其所有子位置也会失败。因此，图 10.6 中的所有规则都假设位置 $\phi$ 是活跃的。

创建新位置会向多重集中添加带有适当标签的新解（参见图 10.6 中的规则 (str-loc)）。(a frozen) 边条件意味着当此结构等价规则生效时，解的多重集中不能有 a 的子位置。这确保了当规则从右向左应用时，位置仍然组织成一棵格式正确的树。

位置迁移被建模为主观移动（参见第 6.2 节），其中位置 a 内部的进程将其封闭位置移动到另一个位置 b。规则 (move) 指定了位置 a 如何从 $\phi a$ 移动到 $\psi ba$。封闭的进程，如本规则中的 p 和内部位置，也随 a 一起移动。

位置故障和恢复由两个新原语支持：_停止_ 和 _故障_。停止一个位置会使其永久惰性（参见图 10.6 中的规则 (_停止_)）。我们使用 _失败_ 关键字表示它。失败的子位置无法取得进展，因为不应用归约或加热/冷却规则。_故障_ 原语检测位置或其任何父位置是否失败（参见规则 (_检测_)）。

## 10.3 JoCaml 编程模式

### 10.3.1 连接模式中的 Objective Caml 模式匹配

JoCaml 的一个关键特性是其能够在连接定义模式中使用 Objective Caml 模式。例如，要合并两个已排序列表，可以使用以下定义：

```
def merge([],[]) = reply [] to merge
or merge(xs,[]) = reply xs to merge
or merge([],xs) = reply xs to merge
or merge(x::xs,y::ys) =
  if x<y then reply x::merge(xs,y::ys) to merge
  else reply y::merge(x::xs,ys) to merge
in
spawn merge([1;3;4],[2,3]) ;;
```

连接演算模式固有的非确定性语义在 JoCaml 中得到尊重。例如，考虑：

```
def c([]) = echo_string "Nil"
or c(_) = echo_string "Anything"
in
spawn c([]) ;;
```

执行可以自由打印 `Nil` 或 `Anything`。但是，在长时间选择多个匹配模式时，没有 _公平性_（参见第 4 章）的要求。另一方面，Objective Caml 模式是确定性解析的：第一个匹配的文本模式将始终被选中。例如，考虑：

```
def c(x) =
  match x with
  | [] -> echo_string "Nil"
  | _ -> echo_string "Anything"
in
spawn c([]) ;;
```

任何有效执行都必须始终打印 `Nil`。

