

然后将 X 代入 CounterM 的主体，得到

```
{∃X, {state:X, methods:{get:X→Nat, inc:X→X}}}.
```

如果我们以同样的方式拆分 ResetCounter，

```
ResetCounterM = λR. {get: R→Nat, inc:R→R, reset:R→R};
ResetCounter = Object ResetCounterM;
```

那么我们不仅有

```
ResetCounter <: Counter
```

如前所述，还有

```
ResetCounterM <: CounterM
```

根据上述关于类型运算符之间子类型化的规则。也就是说，我们将对象类型分解为通用样板代码加上特定接口，这为我们提供了一种有意义的接口子类型化概念，它与完整对象类型之间的子类型关系是分离的。

接口子类型化与 Bruce 等人（1997）引入的匹配概念以及 Abadi 和 Cardelli（1995；1996）进一步研究的概念密切相关——无论是概念上还是技术上。

## 32.5 向对象发送消息

我们现在可以通过对 CounterM 的子接口（而非 Counter 的子类型）进行抽象，来修复 §32.3 中 sendinc 的损坏版本。

```
sendinc =
ΛM:<:CounterM. Λc:Object M.
let {X, b} = c in
{*X,
{state = b.methods.inc(b.state),
methods = b.methods}
as Object M;
```

+   ▶ sendinc : ∀M:<:CounterM. Object M → Object M

直观地讲，sendinc 的类型可以读作：“给我一个细化计数器接口的对象接口，然后给我一个具有该接口的对象，我将返回给你另一个具有相同接口的对象。”

### 32.5.1 练习 [★]: 为什么这个 sendinc 是类型正确的，而之前的那个不是？

要调用计数器和可重置计数器对象的方法，我们使用适当的接口签名（CounterM 或 ResetCounterM）来实例化多态方法调用函数（假设 sendget 和 sendreset 已以类似方式定义）。

```
sendget [CounterM] (sendinc [CounterM] c);
▶ 6 : Nat
sendget [ResetCounterM]
(sendreset [ResetCounterM]
(sendinc [ResetCounterM] rc));
▶ 0 : Nat
```

### 32.5.2 练习 [推荐, **]: 定义 sendget 和 sendreset。

## 32.6 简单类

现在让我们考虑类，像第18章那样，从没有 self 的简单类开始。

在 §18.6 中，我们为命令式对象编码（其中对象是方法的记录）定义了一个简单类，即从状态到对象的函数——一种制造多个具有相同方法但每个都有新分配的一组实例变量的对象的方法。在本章中，一个对象不仅仅是方法的记录：它还包括一个表示类型和一个状态。另一方面，由于这是一个纯函数模型，每个方法都将状态作为参数（并在必要时返回一个具有更新状态的对象），因此我们不需要在对象创建时将状态传递给类。事实上，在这里的一个类——鉴于我们仍然假设所有对象都使用相同的表示类型——可以被视为仅仅是一个方法的记录，

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as {get:CounterR→Nat, inc:CounterR→CounterR};
▶ counterClass : {get:CounterR→Nat, inc:CounterR→CounterR}
```

或者，使用 CounterM 运算符以更简洁的方式编写注解：

```
counterClass =
{get = λr:CounterR. r.x,
 inc = λr:CounterR. {x=succ(r.x)}}
as CounterM CounterR;
```

+   ▶ counterClass : CounterM CounterR

我们通过为状态提供初始值并将此状态与方法（即类）打包成一个对象来构建此类类的实例。

```
c = {*CounterR,
 {state = {x=0},
 methods = counterClass}}
 as Counter;
```

+   ▶ c : Counter

定义子类仅仅是构建一个新的方法记录，并从先前定义的一个复制一些字段。

```
resetCounterClass =
  let super = counterClass in
  {get = super.get,
   inc = super.inc,
   reset = λr:CounterR. {x=0}}
  as ResetCounterM CounterR;
```

+   ▶ resetCounterClass : ResetCounterM CounterR

要将这些简单类推广到处理与第18章结尾处相同类型的示例，还需要两样东西：在子类中添加新实例变量的能力，以及对 self 的处理。接下来的两个部分解决了前者；§32.9 以对 self 的处理来结束本章。

## 32.7 多态更新

要向类添加实例变量，我们需要添加一种新机制——一种用于记录字段原地多态更新的原语，以及对记录类型的相应细化。需要这些功能是因为允许类之间的实例变量变化意味着使超类在其子类的实例变量上是多态的。让我们看看这是如何发生的。

假设我们想定义 resetCounterClass 的一个子类，添加一个保存计数器当前值的 backup 方法，并将 reset 的行为更改为恢复到这个保存的值而不是恒定的初始值。为了保存这个值，我们需要将状态类型从 {x:Nat} 扩展到 {x:Nat, old:Nat}。表示上的这种差异立即造成了一个技术困难。我们在定义 backupCounterClass 时重用来自 resetCounterClass 的 inc 方法的能力取决于该方法在两个类中的行为相同。但是，如果实例变量的集合不同，那么它的行为就不完全相同：ResetCounter 的 inc 期望一个类型为 {x:Nat} 的状态并返回相同类型的新状态，而 BackupCounter 的 inc 期望并生成类型为 {x:Nat, old:Nat} 的状态。

要解决这个困难，只需观察到 inc 方法实际上不需要知道状态类型是 {x:Nat} 还是 {x:Nat, old:Nat}，只需要知道状态包含一个名为 x 的实例变量。换句话说，我们可以通过给这两个方法都赋予类型 ∀X<:{x:Nat}. X→X 来统一它们。

现在，与 §32.3 中整个对象一样，状态也出现了同样的困难：在我们当前的语言中，类型 ∀X<:{x:Nat}. X→X 仅由恒等函数构成。同样，为了解决这个困难，我们需要一种允许更精确形式的有界量化的机制；在这里，最直接的机制是添加一种用于记录字段多态更新的原语。1 如果 r 是一个具有类型 T 的字段 x 的记录，而 t 是一个类型 T 的项，那么我们写 r.x=t 来表示“一个与 r 完全相同，只是其 x 字段具有值 t 的记录”。请注意，这是一种纯函数形式的更新操作——它不改变 r，而是制作一个具有不同 x 字段的副本。

使用这个记录更新原语，一个捕获 inc 方法体预期行为的函数可以大致写成如下：

```
f = \X<:{a:Nat}. \r:X. r <- a = succ(r.a);
```

然而，我们必须小心。更新运算符的一个天真类型规则将是：

```
Γ |- r : R   Γ |- t : T
-------------------------
Γ |- r <- l = t : R
```

但此规则是不健全的。例如，假设我们有：

```
s = {x={a=5,b=6},y=true};
```

由于 s : {x:{a:Nat,b:Nat},y:Bool}，且 {x:{a:Nat,b:Nat},y:Bool} <: {x:{a:Nat},y:Bool}，上述规则将允许我们推导

```
s <- x = {a=8} : {x:{a:Nat,b:Nat},y:Bool},
```

这将是错误的，因为 s <- x = {a=8} 归约为 {x={a=8},y=true}。

这个问题是由于在字段 x 上使用深度子类型化来推导 {x:{a:Nat,b:Nat},y:Bool} <: {x:{a:Nat}} 造成的。深度子类型化应该

2. 如前所述，实际上有几种实现类似效果的方法——通过引入不同的原语（其中一些在 §32.10 中列出），或通过使用多态性，如 Pierce and Turner (1994) 所示——这是一种记法更繁重但在理论上更基础的替代方案。这里使用的方法因其简单性以及与后续示例的自然契合性而被选中。

### 新语法形式

t ::= ... | { l_i = t_i }_{i \in 1..n} | t.l | t <- l = t
术语：
字段更新

T ::= ... | { l_i : T_i }_{i \in 1..n}
类型：
记录类型

l ::= # | omitted
不变（可更新）字段
协变（固定）字段
省略

### 新子类型化规则

Γ |- { l_i : T_i }_{i \in 1..n} <: { l_j : S_j }_{j \in 1..m} (S-RCDWIDTH)
对于每个 i，如果 i != #，则 Γ |- T_i <: S_i
Γ |- { l_i : T_i }_{i \in 1..n} <: { l_j : T_j }_{j \in 1..n} (S-RCDDEPTH)
Γ |- { ... l_i : S_i ... } <: { ... l_j : S_j ... } (S-RCDVARIANCE)

### 新求值规则

{ l_j }_{j \in J} = { l_j }_{j \in 1..n} - { l } \/ v
--> { t_j }_{j \in J=v} [ l_j \mapsto v_j ] { l_k \mapsto v_k }_{k \in 1..n} (E-UPDATEV)
{ l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] . l_j \downarrow v_j (E-PROJRCD)
t_j \downarrow t'_j
{ l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] , t_j \downarrow t'_j , l_k = t_k [ k \in 1..n } --> { l_i }_{i \in 1..n} = v_i [ l_i \mapsto l_j ] , t'_j \downarrow t'_j , l_k = t_k [ k \in 1..n } (E-RCD)

### 新类型规则

对于每个 i Γ |- t_i : T_i
Γ |- { l_i : t_i }_{i \in 1..n} : { l_i : T_i }_{i \in 1..n} (T-RCD)
Γ |- t : { l_i : T_i }_{i \in 1..n}
Γ |- t . l_j : T_j (T-PROJ)
Γ |- r : R   Γ |- R <: { # l_j : T_j }
Γ |- t : T_j
Γ |- r <- l_j = t : R (T-UPDATE)

图 32-1：多态更新

