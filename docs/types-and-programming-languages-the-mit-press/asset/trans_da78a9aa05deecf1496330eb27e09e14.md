

例如，假设我们正在编写一个程序来进行多种货币的财务计算。这样的程序可能包括在美元和欧元之间转换的函数。如果两者都表示为 Floats，那么这些函数可能如下所示：

```
dollars2euros = \d:Float. timesfloat d 1.1325;
```

- > dollars2euros : Float -> Float

```
euros2dollars = \e:Float. timesfloat e 0.883;
```

- > euros2dollars : Float -> Float

（其中 timesfloat : Float -> Float -> Float 用于乘浮点数。如果我们随后从一个美元金额开始

```
mybankbalance = 39.50;
```

我们可以将其转换为欧元，然后再转换回美元，如下所示：

```
euros2dollars (dollars2euros mybankbalance);
```

- > 39.49990125 : Float

这一切都完全合理。但我们同样容易进行完全毫无意义的操作。例如，我们可以将我的银行余额转换为欧元两次：

```
dollars2euros (dollars2euros mybankbalance);
```

- > 50.660971875 : Float

由于我们所有的金额都简单地表示为浮点数，类型系统无法帮助防止这种荒谬的操作。但是，如果我们将美元和欧元定义为不同的变体类型（其底层表示均为浮点数）

```
DollarAmount = <dollars:Float>;
```

```
EuroAmount = <euros:Float>;
```

然后我们可以定义转换函数的安全版本，这些函数只接受正确货币的金额：

```
dollars2euros =
\d:DollarAmount.
case d of <dollars:x> =>
<euros = timesfloat x 1.1325> as EuroAmount;
```

- > dollars2euros : DollarAmount -> EuroAmount

```
euros2dollars =
  \e:EuroAmount.
  case e of <euros:x> =>
    <dollars = timesfloat x 0.883> as DollarAmount;
```

- > euros2dollars : EuroAmount -> DollarAmount

现在类型检查器可以跟踪我们计算中使用的货币，并提示我们如何解释最终结果：

```
mybankbalance = <dollars=39.50> as DollarAmount;
euros2dollars (dollars2euros mybankbalance);
```

- > <dollars=39.49900125> as DollarAmount : DollarAmount

此外，如果我们编写一个毫无意义的双重转换，类型将无法匹配，我们的程序将（正确地）被拒绝：

```
dollars2euros (dollars2euros mybankbalance);
```

- > Error: parameter type mismatch

## 变体类型与数据类型

形式为 <l1;T1...ln,tn> 的变体类型 T 大致相当于 ML 中定义的数据类型：

```
type T = l1 of T1
       | l2 of T2
       | ...
       | ln of Tn
```

但有几个差异值得注意。

- 1. 一个微不足道但可能令人困惑的点是，我们在此处假设的标识符大小写约定与 OCaml 不同。在 OCaml 中，类型必须以小写字母开头，而数据类型构造函数（按我们的术语，即标签）必须以大写字母开头，因此，严格来说，上面的数据类型声明应写成如下形式：

```
type T = L1 of t1 | ... | Ln of tn
```

7. 本节为保持与本书其他实现章节的一致性，采用了 OCaml 的数据类型具体语法，但它们起源于早期的 ML 方言，并且在 Standard ML 以及 Haskell 等 ML 亲属语言中可以找到，形式基本相同。数据类型和模式匹配可以说是这些语言在日常编程中最有用的优势之一。

为了避免术语 t 与类型 T 之间的混淆，我们将在其余讨论中忽略 OCaml 的约定，改用我们自己的约定。

- 2. 最有趣的差异是，当构造函数 l_j 用于将 T_i 的元素注入到数据类型 T 时，OCaml 不需要类型注解：我们只需写 l_j(t)。OCaml 能够做到这一点（并保留唯一类型）的方式是，数据类型 T 必须在使用前声明。此外，T 中的标签不能被同一作用域中声明的任何其他数据类型使用。因此，当类型检查器看到 l_j(t) 时，它知道注解只能是 T。实际上，注解“隐藏”在标签本身中。

这个技巧消除了大量愚蠢的注解，但确实会导致用户中的一定程度的抱怨，因为这意味着标签不能在不同的数据类型之间共享——至少在同一模块中不能。在第 15 章中，我们将看到另一种省略注解的方法，可以避免这一缺点。

- 3. OCaml 使用的另一个方便技巧是，当数据类型定义中与标签关联的类型仅为 unit 时，可以完全省略。这允许通过编写枚举来定义

```
type Weekday = monday | tuesday | wednesday | thursday | friday
```

例如，而不是：

```
type Weekday = monday of unit
               | tuesday of unit
               | wednesday of unit
               | thursday of unit
               | friday of unit
```

同样，标签 monday 本身（而不是 monday 应用于平凡值 unit）被视为类型 Weekday 的一个值。

- 4. 最后，OCaml 数据类型实际上将变体类型与几个我们将在后续章节中单独考察的其他功能捆绑在一起。

- • 数据类型定义可以是递归的——即，正在定义的类型允许出现在定义体中。例如，在 Nats 列表的标准定义中，带有 cons 标记的值是一对，其第二个元素是 NatList。

```
type NatList = nil
             | cons of Nat * NatList
```

- • OCaml 数据类型可以在类型变量上参数化，如 List 数据类型的一般定义所示：

```
type 'a List = nil
| cons of 'a * 'a List
```

从类型理论角度看，List 可以被视为一种函数——称为类型算子——它将 'a 的每个选择映射到一个具体的数据类型。Nat 到 NatList，等等。类型算子是第 29 章的主题。

## 作为不相交并集的变体类型

和类型与变体类型有时被称为 *不相交并集*。类型 T1+T2 是 T1 和 T2 的“并集”，因为其元素包括来自 T1 和 T2 的所有元素。这个并集是不相交的，因为在合并之前，T1 或 T2 的元素集分别被标记为 `inl` 或 `inr`，因此始终清楚并集中的给定元素来自 T1 还是 T2。*并集类型*一词也用于指代 *未标记*（非不相交）并集类型，如 §15.7 中所述。

## 动态类型

即使在静态类型语言中，也常常需要处理其类型无法在编译时确定的数据。这种情况尤其发生在数据的生命周期跨越多台机器或多次编译器运行时——例如，当数据存储在外部文件系统或数据库中，或通过网络通信时。为了安全地处理此类情况，许多语言提供了在运行时检查值类型的设施。

实现此目的的一个有吸引的方法是添加一个名为 Dynamic 的类型，其值是值 v 和类型标签 T 的对，其中 v 具有类型 T。Dynamic 的实例通过显式标记构造构建，并通过类型安全的 typecase 构造进行检查。实际上，Dynamic 可以被视为一个无限不相交并集，其标签为类型。参见 Gordon（约 1980 年）、Mycroft（1983）、Abadi、Cardelli、Pierce 和 Plotkin（1991b）、Leroy 和 Mauny（1991）、Abadi、Cardelli、Pierce 和 Rémy（1995）以及 Henglein（1994）。

## 11.11 一般递归

大多数编程语言中常见的另一项设施是定义递归函数的能力。我们已经看到（第 5 章，第 65 页），在无类型 lambda 演算中，可以借助 fix 组合子定义此类函数。

递归函数可以在类型化环境中以类似方式定义。例如，这里有一个名为 iseven 的函数，当以偶数参数调用时返回 true，否则返回 false：

```
ff = \x:Nat->Bool.
    \x:Nat.
    if iszero x then true
    else if iszero (pred x) then false
    else ie (pred (pred x));
```

```
> ff : (Nat->Bool) -> Nat -> Bool
iseven = fix ff;
> iseven : Nat -> Bool
iseven 7;
> false : Bool
```

直觉是，传递给 fix 的高阶函数 ff 是 iseven 函数的生成器：如果将 ff 应用于一个函数 ie，该函数近似了 iseven 直到某个数字 n 的所需行为（即，一个在输入小于或等于 n 时返回正确结果的函数），那么它将返回一个更好的 iseven 近似——一个对最多 n + 2 的输入返回正确结果的函数。将 fix 应用于此生成器返回其不动点——一个对所有输入 n 都给出所需行为的函数。

然而，与无类型环境有一个重要区别：fix 本身不能在简单类型化 lambda 演算中定义。确实，我们将在第 12 章中看到，没有任何可能导致非终止计算的表达式可以仅使用简单类型进行类型化。8 因此，我们不是将 fix 作为语言中的一个术语来定义，而是简单地将其添加为一个新的原语，带有模仿无类型 fix 组合子行为的求值规则以及捕获其预期用途的类型规则。这些规则在图 11-12 中给出。（TeXrec 缩写将在下文讨论。）

带有数字和 fix 的简单类型化 lambda 演算长期以来一直是编程语言研究人员喜爱的实验对象，因为它是出现一系列微妙语义现象（如完全抽象）的最简单语言。它通常被称为 PCF。

8. 在后续章节——第 13 章和第 20 章——中，我们将看到一些简单类型的扩展，这些扩展恢复了在系统内定义 fix 的能力。

