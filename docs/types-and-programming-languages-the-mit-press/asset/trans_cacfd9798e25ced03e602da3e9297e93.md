

let termShift d t =
  let rec walk c t = match t with
    TmVar(fi,x,n) -> if x>=c then TmVar(fi,x+n,d+n)
                     else TmVar(fi,x,n+d)
  | TmAbs(fi,x,t1) -> TmAbs(fi, x, walk (c+1) t1)
  | TmApp(fi,t1,t2) -> TmApp(fi, walk c t1, walk c t2)
  in walk 0 t

这里的内部移位 \(t \uparrow_c^j(t)\) 通过对内部函数 walk c t 的调用来表示。由于 d 永不改变，无需将其传递给每次 walk 调用：我们只需在 walk 的变量情况中需要时使用外部绑定的 d。顶层移位 \(t \uparrow^j(t)\) 由 termShift d t 表示。（请注意，termShift 本身未标记为递归，因为它所做的只是调用一次 walk。）

同样，替换函数几乎直接来自定义 6.2.4：

let termSubst j s t =
  let rec walk c t = match t with
    TmVar(fi,x,n) -> if x==j+c then termShift c s else TmVar(fi,x,n)
  | TmAbs(fi,x,t1) -> TmAbs(fi, x, walk (c+1) t1)
  | TmApp(fi,t1,t2) -> TmApp(fi, walk c t1, walk c t2)
  in walk 0 t

这里将术语 t 中编号为 j 的变量替换为术语 s 的替换 \([j \mapsto s]t\) 写作 `termSubst j s t`。与替换的原始定义的唯一区别在于，这里我们在 `TmVar` 情况中一次性完成对 s 的所有移位，而不是每次通过绑定器时都将 s 上移一位。这意味着参数 j 在每次调用 walk 中都相同，因此我们可以从内部定义中省略它。

读者可能会注意到，`termShift` 和 `termSubst` 的定义非常相似，仅在遇到变量时采取的操作有所不同。本书网站上提供的无类型实现利用这一观察，将移位和替换操作都表示为名为 `tmap` 的更通用函数的特例。给定一个术语 t 和一个函数 onvar，`tmap onvar t` 的结果是一个与 t 形状相同的术语，其中每个变量都已被替换为对该变量调用 onvar 的结果。这种记法技巧在某些更大的演算中节省了大量枯燥的重复；§25.2 对此进行了更详细的说明。

在 λ-演算的运行语义中，使用替换的唯一场所是 β-约简规则。如前所述，该规则实际上执行多个操作：首先将要替换绑定变量的术语上移一位，然后进行替换，最后将整个结果下移一位，以考虑绑定变量已被用完的事实。以下定义封装了这一步骤序列：

let termSubstTop s t =
  termShift (-1) (termSubst 0 (termShift 1 s) t)

### 7.3 求值

与第 3 章一样，求值函数依赖于一个名为 isval 的辅助谓词：

let rec isval ctx t = match t with
  TmAbs(_,_,_) -> true
| _ -> false

单步求值函数是求值规则的直接转录，只不过我们将上下文 ctx 与术语一起传递。该参数在当前的 evall 函数中未使用，但后面一些更复杂的求值器需要它。

let rec evall ctx t = match t with
  TmApp(fi,TmAbs(_,x,t12),v2) when isval ctx v2 ->
  termSubstTop v2 t12
| TmApp(fi,v1,t2) when isval ctx v1 ->
  let t2' = evall ctx t2 in
  TmApp(fi, v1, t2')
| TmApp(fi,t1,t2) ->
  let t1' = evall ctx t1 in
  TmApp(fi, t1', t2)
| _ ->
  raise NoRuleApplies

多步求值函数与之前相同，只是多了 ctx 参数：

let rec eval ctx t =
  try let t' = evall ctx t
  in eval ctx t'
  with NoRuleApplies -> t

### 7.3.1 练习 [推荐, *** +/-]: 将此实现更改为使用练习 5.3.8 中引入的“大步”求值风格。

### 7.4 注释

本章介绍的替换处理方式，虽然足以满足本书的需求，但远非该主题的最终定论。特别是，我们的求值器中的 β-约简规则会“急切”地将参数值替换为函数体中的绑定变量。为了速度而非简单性而调优的函数式语言解释器（和编译器）采用不同的策略：不实际执行替换，而是在一个称为 _环境_ 的辅助数据结构中简单地记录绑定变量名与参数值之间的关联，该结构随正在求值的术语一起传递。当我们遇到变量时，在当前环境中查找其值。这种策略可以通过将环境视为一种 _显式替换_ 来建模——即，将替换机制从元语言移入对象语言，使其成为求值器操作的术语的 _语法_ 的一部分，而不是对术语的外部操作。显式替换最早由 Abadi、Cardelli、Curien 和 Lévy (1991a) 研究，此后已成为一个活跃的研究领域。

> 仅仅因为你实现了某样东西，并不意味着你理解它。
> ——Brian Cantwell Smith

## 第二部分

## 简单类型

## 8 类型算术表达式

在第 3 章中，我们使用了一种简单的布尔和算术表达式语言来介绍用于精确描述语法和求值的基本工具。我们现在回到这种简单语言，并为其添加静态类型。同样，类型系统本身几乎是平凡的，但它为介绍贯穿全书的概念提供了环境。

### 8.1 类型

回顾算术表达式的语法：

t ::= true          常量 true
      false         常量 false
      if t then t else t 条件表达式
      0             常量 0
      succ t        后继
      pred t        前驱
      iszero t      零测试

我们在第 3 章中看到，对术语求值要么得到一个值...

v ::= true          真值
      false         假值
      nv            数值

nv ::= 0            零值
       succ nv      后继值

本章研究的系统是布尔和数字的类型演算（图 8-2）。相应的 OCaml 实现是 tyarith。

或者在某个阶段卡住，例如到达 pred false 这样的术语，没有任何求值规则适用。

卡住的术语对应于无意义或错误的程序。因此，我们希望能够在不实际对术语求值的情况下，判断其求值肯定 *不会* 卡住。为此，我们需要能够区分结果为数值的术语（因为只有这些术语应该作为 pred、succ 和 iszero 的参数出现）和结果为布尔值的术语（因为只有这些术语应该作为条件表达式的守卫出现）。我们引入两种类型，Nat 和 Bool，以这种方式对术语进行分类。元变量 S、T、U 等将在全书中用于表示类型。

说“术语 \(\tau\) 具有类型 T”（或“\(\tau\) 属于 T”，或“\(\tau\) 是 T 的元素”）意味着 \(\tau\) “显然”求值为适当形式的值——这里的“显然”是指我们可以*静态地*看到这一点，而无需对 \(\tau\) 进行任何求值。例如，术语 if true then false else true 具有类型 Bool，而 pred (succ (pred (succ 0))) 具有类型 Nat。然而，我们对术语类型的分析将是*保守的*，仅利用静态信息。这意味着我们无法得出 if (iszero 0) then 0 else false 甚至 if true then 0 else false 这样的术语具有任何类型的结论，尽管它们的求值实际上并不会卡住。

### 8.2 类型关系

算术表达式的类型关系，写作\(\vdash t : T\)，由一组为术语分配类型的推理规则定义，总结在图 8-1 和图 8-2 中。与第 3 章一样，我们将布尔的规则和数字的规则分别放在两个不同的图中，因为以后我们有时希望分别引用它们。

图 8-1 中的规则 T-TRUE 和 T-FALSE 将类型 Bool 赋予布尔常量 true 和 false。规则 T-IF 根据子表达式的类型为条件表达式分配类型：守卫 \(t_1\) 必须求值为布尔值，而 \(t_2\) 和 \(t_3\) 必须都求值为*相同*类型的值。单个元变量 T 的两次使用表达了这样的约束：if 的结果是 then- 和 else- 分支的类型，且这可以是任何类型（要么是 Nat，要么是 Bool，或者当我们进入具有更有趣类型集的演算时，是任何其他类型）。

图 8-2 中数字的规则形式相似。T-ZERO 将类型 Nat 赋予常量 0。T-SUCC 只要 \(t_1\) 具有类型 Nat，就给形式为 succ \(t_1\) 的术语赋予类型 Nat。同样，T-PRED 和 T-ISZERO 说 pred

1. 符号 \(\in\) 经常用来代替 :。

