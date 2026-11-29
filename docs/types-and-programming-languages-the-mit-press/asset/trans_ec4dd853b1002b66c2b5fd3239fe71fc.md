

counterADT : {*计数器 = 自然数，
 {new:Counter, get:Counter->Nat, inc:Counter->Counter}}

我们可以像以前一样使用这个计数器 ADT，将其类型和项组件绑定到变量 Counter 和 counter，然后使用 counter 的字段对计数器执行操作。

```
let {Counter,counter} = counterADT in
counter.get (counter.inc (counter.inc counter.new));
```

```
2 : Nat
```

此外，我们现在被允许直接将 Counter 值用作数字：

```
let {Counter,counter} = counterADT in
succ (succ (counter.inc counter.new));
```

```
4 : Nat
```

另一方面，我们仍然无法将数字用作 Counters：

```
let {Counter,counter} = counterADT in
counter.inc 3;
```

```
Error: parameter type mismatch
```

实际上，在这个计数器抽象的版本中，我们选择通过揭示其表示来使外部世界更容易使用计数器，同时保留对计数器如何被创建的控制。

### 26.5.3 练习 [***]: 假设我们想要定义两个抽象数据类型，Counter 和 ResetCounter，使得 (1) 两个 ADT 都提供操作 new、get 和 inc，(2) ResetCounter 另外提供一个 reset 操作，它接受一个计数器并返回一个设置为某个固定值（比如说 1）的新计数器，(3) 两个 ADT 的客户端被允许在 Counter 的位置使用 ResetCounter（即，我们有 ResetCounter <: Counter），并且 (4) 对客户端来说，不再透露关于计数器和重置计数器如何表示的任何更多信息。可以使用有界存在性包来实现这一点吗？

我们可以对用存在性来编码对象的方式做出类似的改进，源自 §24.2。在那里，存在性包的见证类型被用来表示对象内部状态的类型，这些内部状态是实例变量的记录。通过使用有界存在性来代替无界存在性，我们可以向外部世界揭示对象一些（但不是全部）实例变量的名称和类型。例如，这里是一个计数器对象，其内部状态部分可见，仅显示其 x 字段，同时限制其（并不十分有趣）私有字段的可见性：

```
c = {*x:Nat, private:Bool},
{state = {x=5, private=false},
 methods = {get = λs:{x:Nat}. s.x,
            inc = λs:{x:Nat}. {x = succ(s.x), private = s.private}}}
as {∃X:<:{x:Nat}, {state:X, methods: {get:X->Nat, inc:X->X}}};
c : {∃X:<:{x:Nat}, {state:X, methods: {get:X->Nat, inc:X->X}}}
```

与上面的部分抽象计数器 ADT 类似，这样的计数器对象让我们可以选择通过调用其 get 方法来访问其值，或者直接深入内部查看其状态的 x 字段。

### 26.5.4 练习 [**]*: 展示如何将 §24.3 中用全称来编码存在性的方式扩展到用有界全称来编码有界存在性。检查子类型规则 S-SOME 是否从该编码和有界全称的子类型规则中得出。□

## 26.6 注释

CLU (Liskov et al., 1977, 1981; Schaffert, 1978; Scheifler, 1978) 似乎是最早的具有类型安全有界量化的语言。CLU 的参数边界概念本质上是将量化-有界量化（§26.2）推广到多个类型参数。

此处所呈现形式的有界量化的想法是由 Cardelli 和 Wegner (1985) 在语言 Fun 中引入的。他们的 "Kernel Fun" 演算对应于我们的 kernel F<:。基于 Cardelli 早先的非正式想法，并使用 Mitchell (1984b) 开发的技术进行形式化，Fun 将 Girard-Reynolds 多态（Girard, 1972; Reynolds, 1974）与 Cardelli 的一阶子类型演算（1984）相结合。原始的 Fun 由 Bruce 和 Longo (1990) 简化并略作推广，随后又由 Curien 和 Ghelli (1992) 简化并推广，得出了我们称之为 full F<: 的演算。关于有界量化最全面的论文是 Cardelli, Martini, Mitchell, 和 Scedrov (1994) 的调查论文。

F<:< 已被 Cardelli 和 Mitchell (1991)、Bruce (Bruce, 1991)、Cardelli (1992) 以及 Canning, Cook, Hill, Olthoff, 和 Mitchell (1989b) 扩展，以包含记录类型和更丰富的继承概念。有界量化在 Cardelli 的编程语言 Quest (1991, Cardelli and Longo, 1991)、在 HP Labs 开发的 Abel 语言 (Canning, Cook, Hill, and Olthoff, 1989a; Canning, Cook, Hill, Olthoff, and Mitchell, 1989b; Canning, Hill, and Olthoff, 1988; Cook, Hill, and Canning, 1990)，以及在诸如 GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998)、Pict (Pierce and Turner, 2000) 和 Funnel (Odersky, 2000) 等更新的设计中也起着关键作用。

有界量化对代数数据类型的 Church 编码（§26.3）的影响已被 Ghelli (1990) 以及 Cardelli, Martini, Mitchell, 和 Scedrov (1994) 考虑过。

F<:< 与交叉类型（§15.7）的扩展已被 Pierce (1991b, 1997b) 研究。该系统的带高种的变体已被 Compagnoni 和 Pierce (1996) 应用于具有多重继承的面向对象语言的建模；其元理论特性已被 Compagnoni (1994) 分析。

## 27 案例研究：命令式对象，再探

第 18 章在带有记录、引用和子类型的简单类型演算中开发了一系列惯用法，模拟了命令式面向对象编程风格的核心。在该章的末尾（在 §18.12 中），我们花费了一些精力来提高我们对象的运行时效率，方法是将构建对象方法表的工作从方法调用时间移到对象创建时间。在本章中，我们使用有界量化来进一步提高模型的效率。

§18.12 中的关键思想是，在调用类时将一个指向“自身方法表”的引用传递给该类。类在定义其自身方法时使用这个引用，随后我们回填该引用以指向类返回的完成的方法表。例如，如果 SetCounter 和 SetCounterRep 是带有 get、set 和 inc 方法的一类计数器对象的公共接口和内部表示类型，

```
SetCounterRep = {get:Unit->Nat, set:Nat->Unit, inc:Unit->Unit};
```

```
CounterRep = {x: Ref Nat};
```

那么我们可以像这样实现一类设置计数器：

```
setCounterClass =
  λr:CounterRep. λself: Source SetCounter.
    {get = λ_:Unit. !(r.x),
     set = λi:Nat. r.x:=i,
     inc = λ_:Unit. {self.set
       (succ (!self.get))}};
```

```
setCounterClass : CounterRep → (Source SetCounter) → SetCounter
```

本章中的示例是带有记录（图 15-3）和引用（13-1）的 Fc<sub>c</sub> 项。相关的 OCaml 实现是 fullsubref。

我们为 self 参数使用类型 Source SetCounter 而不是 Ref SetCounter，因为当我们定义 setCounterClass 的子类时，这个新类的 self 将具有不同的类型。例如，如果 InstrCounter 和 InstrCounterRep 是一类带有计数器对象的接口和表示类型，

```
InstrCounter = {get:Unit->Nat, set:Nat->Unit,
 inc:Unit->Unit, accesses:Unit->Nat};
```

```
InstrCounterRep = {x: Ref Nat, a: Ref Nat};
```

那么我们可以像下面这样定义类本身：

```
instrCounterClass =
\r:InstrCounterRep. \self: Source InstrCounter.
let super = setCounterClass r self in
{get = super.get,
 set = \i:Nat. (r.a:=succ((!r.a)); super.set i),
 inc = super.inc,
 accesses = \_:Unit.
 (!r.a);
};
```

```
instrCounterClass : InstrCounterRep ->
 (Source InstrCounter) -> InstrCounter
```

这里 self 参数的类型是 Source InstrCounter，我们需要能够从 Source InstrCounter 强制转换为 Source SetCounter，以便在构建 super 时将此 self 作为 self 参数传递给 setCounterClass。协变的 Source 构造器允许这种强制转换，而不变的 Ref 构造器则不允许。

然而，正如我们在 §18.12 末尾所观察到的，这个类模型的效率仍然不是最优的。由于同一个方法表与从给定类实例化的每个对象相关联，我们理应只在类创建时构建一次这个表，并在每次创建对象时重复使用它。这将更准确地反映现实世界面向对象语言的实现惯例，在其中，一个对象不携带任何方法，而只是携带一个指向表示其类的数据结构的指针，方法实际上存储在那里。1

说同样事情的另一种方式是观察到，上面类的参数顺序（首先是实例变量，然后是 self）是颠倒的：

1. 事实上，现实世界的面向对象语言更进一步。与其计算和存储一个完整的方法表，不如每个类只存储它相对于其超类所添加或重写的方法。因此，按我们的意义上的方法表根本不会被构建——在方法调用时，我们只需从接收器对象的实际类开始，沿着类层次结构向上查找，直到找到我们想要的方法的定义。这种运行时查找对静态类型分析来说棘手，我们在这里不予处理。

