

假设最后一条规则是 S-TRANS 的一个实例——即，我们有 Γ ⊢ S₁ ≺ S₂ ≺ U 和 Γ ⊢ U ≺ T，其中 U 为某个类型。根据归纳假设，要么 U 是 Top（在这种情况下，根据练习的第 (4) 部分，T 也是 Top，我们就完成了），要么 U 具有 U1 -> U2 的形式，且 Γ ⊢ U₁ ≺ S₁ 和 Γ ⊢ S₂ ≺ U₂。在后一种情况下，我们再次对原始 S-TRANS 的第二个子推导应用归纳假设，得知要么 T = Top（我们就完成了），要么 T 具有 T1 -> T2 的形式，且 Γ ⊢ T₁ ≺ U₁ 和 Γ ⊢ U₂ ≺ T₂。两次使用传递性告诉我们 Γ ⊢ T₁ ≺ S₁ 和 Γ ⊢ S₂ ≺ T₂，所需结果随之由 S-ARROW 得出。

## 26.5.1 解：

```
Γ ⊢ S₁ ≺ T₁   Γ, X ≺ S₁ ⊢ S₂ ≺ T₂
----------------------------------- (S-SOME)
Γ ⊢ {*X ≺ S₁, S₂} ≺ {*X ≺ T₁, T₂}
```

## 26.5.2 解：没有子类型，只有四个：

- `{*Nat, {a=5,b=7}} as {*X, {a:Nat,b:Nat}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:X,b:Nat}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:Nat,b:X}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:X,b:X}};`

有子类型和有界量化时，则有更多——例如：

- `{*Nat, {a=5,b=7}} as {*X, {a:Nat}};`
- `{*Nat, {a=5,b=7}} as {*X, {b:X}};`
- `{*Nat, {a=5,b=7}} as {*X, {a:Top,b:X}};`
- `{*Nat, {a=5,b=7}} as {*X, Top};`
- `{*Nat, {a=5,b=7}} as {*X<:Nat, {a:X,b:X}};`
- `{*Nat, {a=5,b=7}} as {*X<:Nat, {a:Top,b:X}};`

## 26.5.3 解：实现这一点的一种方法是将重置计数器 ADT 嵌套在计数器 ADT 内部：

```
counterADT =
  {*Nat,
   {new = 1, get = λi:Nat. i, inc = λi:Nat. succ(i),
    rcADT =
      {*Nat,
       {new = 1, get = λi:Nat. i, inc = λi:Nat. succ(i),
        reset = λi:Nat. 1}}
       as {*ResetCounter<:Nat,
           {new = ResetCounter, get = ResetCounter -> Nat,
            inc: ResetCounter -> ResetCounter,
            reset: ResetCounter -> ResetCounter}}}
   as {*Counter,
       {new: Counter, get: Counter -> Nat, inc: Counter -> Counter,
        rcADT: {*ResetCounter<:Counter,
                {new: ResetCounter, get: ResetCounter -> Nat,
                 inc: ResetCounter -> ResetCounter,
                 reset: ResetCounter -> ResetCounter}}}}
```

- counterADT : {*Counter,
  {new: Counter, get: Counter -> Nat, inc: Counter -> Counter,
   rcADT: {*ResetCounter <: Counter,
           {new: ResetCounter, get: ResetCounter -> Nat,
            inc: ResetCounter -> ResetCounter,
            reset: ResetCounter -> ResetCounter}}}

打开这些包后，其余程序被检查的上下文将包含形式为 Counter<:Top, counter:{...}, ResetCounter<:Counter, resetCounter:{...} 的类型变量绑定：

```
let {Counter, counter} = counterADT in
let {ResetCounter, resetCounter} = counter.rcADT in
counter.get
(counter.inc
(resetCounter.reset (resetCounter.inc resetCounter.new)));
```

- 2 : Nat

## 26.5.4 解：我们只需要将 §24.3 中的编码在明显的位置添加上界即可。在类型层面，我们得到：

```
{*X<:S,T} def = ∀Y. (∀X<:S. T→Y) → Y.
```

项层面的变化直接由此得出。

## 27.1 解：一种方法如下：

```
setCounterClass =
\M<:SetCounter. \R<:Counter.Rep.
\self: Ref (R->M).
\r: R.
{get = \_ :Unit. !(r.x),
set = \x:Nat. r.x := (!self r).set (succ((!self r).get unit));
inc = \_ :Unit. (!self r).set (succ((!self r).get unit))};
```

- setCounterClass : ∀M<:SetCounter.
  ∀R<:CounterRep.
  (Ref (R->M)) → R → SetCounter

```
instrCounterClass =
\M<:InstrCounter.
\R<:InstrCounterRep.
\self: Ref (R->M).
\r: R.
let super = setCounterClass [M] [R] self in
{get = (super r).get,
set = \i:Nat. (r.a := succ((!r.a)); (super r).set i),
inc = (super r).inc,
accesses = \_ :Unit. ! (r.a)};
```

- instrCounterClass : ∀M<:InstrCounter.
  ∀R<:InstrCounterRep.
  (Ref (R->M)) -> R -> InstrCounter

```
newInstrCounter =
let m = ref (\r:InstrCounterRep. error as InstrCounter) in
let m' =
instrCounterClass [InstrCounter] [InstrCounterRep] m in
(m : m';
\_ : m'; let r = {x=ref 1, a=ref 0} in m' r);
```

- newInstrCounter : Unit -> InstrCounter

## 28.2.3 解：在 T-TABS 情况下，我们添加 S-REFL 的平凡使用来为 S-ALL 提供额外前提。在 T-TApp 情况下，子类型反演引理（针对完整 F<:）告诉我们 N1 = ∀X<:N11. N2，且 Γ ⊢ T11 <: N11 以及 Γ, X<:T11 ⊢ N2 <: T12。利用传递性，我们看到 Γ ⊢ T2 <: T11，这证明使用 TA-TApp 以获得 Γ ⊢ t1 [T2] : [X -> T2]N12 是合理的。我们像以前一样，使用代换下的保持性（引理 26.4.8）来获得 Γ ⊢ [X -> T2]N12 <: [X -> T2]T12 = T。

## 28.5.1 解：定理 28.3.5（特别是 S-ALL 的情况）对于完整 F<: 不成立。

## 28.5.6 解：首先，请注意，有界量化词和无界量化词不应混用：应有一个用于比较两个有界量化词的子类型规则和另一个用于比较两个无界量化词的规则，但不应有用于比较有界量化词与无界量化词的规则。否则我们就回到了原点！对于第 (1) 和 (2) 部分，详情请参见 Katayar 和 Sankar (1992)。对于第 (3) 部分，答案是否定的：向受限系统中添加具有宽度子类型的记录类型会使其再次变得不可判定。问题在于，空记录类型是一种（记录类型中的）最大类型，并且可以使用 Ghelli 示例的修改版本在子类型检查器中引起发散。如果 T = ∀X<:{}.{a: ∀Y<:X. ¬Y}，那么输入 X₀<:{a:{T}} ↦ X₀ <:{a: ∀X₁<:X₀. ¬X₁} 将导致子类型检查器发散。

Martin Hofmann 帮助我解出了这个示例。Katayar 和 Sankar (1992) 也做出了同样的观察。

## 28.6.3 解：

- 1. 我数出 9 个共同子类型：
  - ∀X<:Y→Z. Y→Z   ∀X<:Y→Z. Top→Z'   ∀X<:Y→Z. X
  - ∀X<:Y→Top. Y→Z'   ∀X<:Y→Top. Top→Z'   ∀X<:Y→Top. X
  - ∀X<:Top. Y→Z'   ∀X<:Top. Top→Z'   ∀X<:Top. X

- 2. ∀X<:Y→Z. Y→Z' 和 ∀X<:Y→Z. X 都是 S 和 T 的下界，但这两个类型没有既是 S 和 T 的子类型的共同超类型。

- 3. 考虑 S→Top 和 T→Top。（或 ∀X<:Y→Z. Y→Z' 和 ∀X<:Y→Z. X）

## 28.7.1 解：

函数 R_Xf 和 L_Xf 分别将类型映射为其最小的 X-无超类型和最大的 X-无子类型，定义在图 A-2 中。（为了避免混乱，我们省略了下标 X 和 I。）这两个定义有不同的附加条件，因为每当出现 L 时，我们都要检查它是否已定义（写作 L(T) ≠ fail），而 R 总是已定义，这要归功于 Top 类型的存在。这些定义的正确性在 Ghelli 和 Pierce (1998) 中得到证明。

## 28.7.2 解：

展示完全有界存在类型不可判定性（归功于 Ghelli 和 Pierce，1998）的一种简单方法是，给出一个从完全 F_c 中的子类型问题到仅含存在类型的系统中的子类型问题的翻译 [—]，使得 Γ ⊢ S <: T 在 F_c 中可证当且仅当 [Γ ⊢ S <: T] 在含存在类型的系统中可证。这种编码可以在类型上定义为

```
[[X]] = X
[[∀X<:T₁. T₂]] = ¬{∃X<:T₁. ¬[[T₂]]}
[[Top]] = Top
[[T₁ → T₂]] = [[T₁]] → ¬[[T₂]]
```

其中 ¬S = ∀X<:S.X。我们将其扩展到上下文，[[X₁<:T₁, ..., Xₙ<:Tₙ]] = X₁<:[[T₁]], ..., Xₙ<:[[Tₙ]]，以及子类型语句，[[Γ ⊢ S <: T]] = [[Γ]] ⊢ [[S]] <: [[T]]。

## 29.1.1 解：

解：∀X.X→X 是一个适当类型，其元素如 ΛX.Λx:X.x。这些项是多态函数，当用类型 T 实例化时，会产生一个从 T 到 T 的函数。相比之下，ΛX.X→X 是一个类型算子——一个函数

| R(∀Y<:S.T) = | { ∀Y<:S. R(T) 若 X ∉ FV(S); Top 若 X ∈ FV(S) } | L(∀Y<:S.T) = | { ∀Y<:S. L(T) 若 L(T) ≠ fail 且 X ∉ FV(S); 否则 fail } |
| --- | --- | --- | --- |
| R({∃Y<:S.T}) = | { {∃Y<:S. R(T)} 若 X ∉ FV(S); Top 若 X ∈ FV(S) } | L({∃Y<:S.T}) = | { {∃Y<:S. L(T)} 若 L(T) ≠ fail 且 X ∉ FV(S); 否则 fail } |
| R(S→T) = | { L(S) → R(T) 若 L(S) ≠ fail; Top 若 L(S) = fail } | L(S→T) = | { fail 若 L(T) = fail } |
| R(X) = | T 其中 X<:T ∈ Γ | L(X) = | fail |
| R(Y) = | Y 当 Y ≠ X | L(Y) = | Y 当 Y ≠ X |
| R(Top) = | Top | L(Top) = | Top |

图 A-2：给定类型的最小 X-无超类型和最大 X-无子类型

当应用于类型 T 时，它产生从 T 到 T 的函数的适当类型 T→T。

换句话说，∀X.X→X 是一种类型，其元素是从类型到项的项级函数；实例化其中一个（通过将其应用于一个类型，写作 τ [T]）会产生箭头类型 T→T 的一个元素。另一方面，λX.X→X 本身是一个函数（从类型到类型）；用类型 T 实例化它（写作 (λX.X→X) T）会产生类型 T→T 本身，而不是其元素之一。

例如，如果 fn 的类型为 ∀X.X→X 且 op = λX.X→X，那么 fn [T] : T→T = op T。

## 29.1.2 解：Nat = Nat 是一个（适当的）函数类型，而不是类型层面的函数。

## 30.3 解：引理 30.3.1 用于 T-ABS、T-TAPP 和 T-EQ 情况。引理 30.3.2 用于 T-VAR 情况。

## 30.3.8 解：通过对给定推导的总大小进行归纳，并对两者的最终规则进行情况分析。如果其中一个推导以 QR-REFL 结束，那么另一个推导就是所需结果。如果其中一个推导以 QR-ABS、QR-ARROW 或 QR-ALL 结束，那么根据规则的形式，两个推导都必须以相同的规则结束，结果随之通过直接的

