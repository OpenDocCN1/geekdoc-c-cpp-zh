

一个应用。

```
Definition tseq t1 t2 :=
  app (abs "x" Unit t2) t1.
```

# 引用与别名

必须牢记绑定到某个变量 `r` 的 _引用_ 与该引用所指向的存储中的 _单元_ 之间的区别。

如果我们复制 `r`，例如将其值绑定到另一个变量 `s`，那么被复制的只是 _引用_，而非单元本身的内容。

例如，在归约

```
let r = ref 5 in
let s = r in
s := 82;
(!r)+1
```

之后，`r` 所引用的单元将包含值 82，而整个表达式的结果将是 83。引用 `r` 和 `s` 被称为同一单元的 _别名_。

别名的可能性会使带有引用的程序推理起来相当棘手。例如，表达式

```
r := 5; r := !s
```

将 5 赋值给 `r`，然后立即用 `s` 的当前值将其覆盖；这与单个赋值

```
r := !s
```

的效果完全相同；_除非_ 我们碰巧在 `r` 和 `s` 是同一单元的 _别名_ 的上下文中执行此操作!!

# 共享状态

当然，别名也是引用有用的很大一部分。特别是，它允许我们在程序的不同部分之间建立“隐式通信通道”——共享状态。例如，假设我们定义一个引用单元和两个操作其内容的函数：

```
let c = ref 0 in
let incc = \_:Unit. (c := succ (!c); !c) in
let decc = \_:Unit. (c := pred (!c); !c) in
...
```

请注意，由于它们的参数类型是 `Unit`，`incc` 和 `decc` 定义中的抽象的参数并未向这些函数的函数体提供任何有用信息（将通配符 `_` 用作绑定变量的名称是对此的提醒）。相反，这些抽象的目的是“减慢”函数体的执行。由于函数抽象是值，这两个 `let` 仅通过将这些函数绑定到名称 `incc` 和 `decc` 来执行，而不是实际递增或递减 `c`。之后，对这些函数中的每一个的调用都会导致其函数体执行一次，并对 `c` 执行相应的变更。这类函数通常被称为 thunks。

在这些声明的上下文中，调用 inc 会导致可以通过调用 decc 观察到的对 c 的更改。例如，如果我们将 ... 替换为 (inc unit; inc unit; decc unit)，则整个程序的结果将是 1。

## 对象

我们可以进一步编写一个函数，创建 c、inc 和 decc，将 inc 和 decc 打包到一个记录中，并返回该记录：

```
newcounter =
  \_:Unit.
  let c = ref 0 in
  let inc = \_:Unit. (c := succ (!c); !c) in
  let decc = \_:Unit. (c := pred (!c); !c) in
  (i=inc, d=decc)
```

现在，每次调用 newcounter 时，我们都会得到一个共享对同一存储单元 c 访问权限的函数新记录。newcounter 的调用者无法直接访问此存储单元，但可以通过调用这两个函数间接影响它。换句话说，我们创建了一种简单形式的对象。

```
let c1 = newcounter unit in
let c2 = newcounter unit in
// Note that we've allocated two separate storage cells now!
let r1 = c1.i unit in
let r2 = c2.i unit in
r2 // yields 1, not 2!
```

## 练习：1 星，标准，可选 (store_draw)

在执行到前两个 let 完成且第三个 let 即将开始的点上，在纸上绘制存储的内容。

```
(* FILL IN HERE *)
```

## 复合类型的引用

引用单元不必仅包含一个数字：我们上面定义的原语允许我们创建任何类型值的引用，包括函数。例如，我们可以使用函数的引用来给出数字数组的（低效）实现，如下所示。将 NatArray 写为类型 Ref (Nat->Nat)。

回顾 MoreStlc 章节中的 equal 函数：

```
equal =
```

```
fix
(\eq:Nat->Nat->Bool.
\m:Nat. \n:Nat.
if m=0 then iszero n
else if n=0 then false
else eq (pred m) (pred n))
```

要构建一个新数组，我们分配一个引用单元，并用一个函数填充它，该函数在给定索引时始终返回 0。

```
newarray = \_:Unit. ref (\n:Nat.0)
```

要查找数组中的元素，我们只需将函数应用于所需索引。

```
lookup = \a:NatArray. \n:Nat. (!a) n
```

编码中有趣的部分是 update 函数。它接受一个数组、一个索引和一个要存储在该索引处的新值，并通过创建（并在引用中存储）一个新函数来完成其工作，当该函数被要求返回此特定索引处的值时，它将返回传递给 update 的新值，而在所有其他索引上，它将查找传递给先前存储在引用中的函数。

```
update = \a:NatArray. \m:Nat. \v:Nat.
let oldf = !a in
a := (\n:Nat. if equal m n then v else oldf n);
```

对包含其他引用的值的引用也非常有用，允许我们定义可变列表和树等数据结构。

## 练习：2 星，标准，推荐 (compact_update)

如果我们将 update 更紧凑地定义如下

```
update = \a:NatArray. \m:Nat. \v:Nat.
a := (\n:Nat. if equal m n then v else (!a) n)
```

它的行为会相同吗？

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_compact_update : option (nat*string) :=
None.
```

# 空引用

我们的引用与 C 风格可变变量之间还有一个最终的显著区别：在 C 类语言中，持有指向堆的指针的变量有时可能具有 NULL 值。解引用这样的“空指针”是一个错误，结果要么是一个干净的异常（Java 和 C#），要么是任意且可能不安全的行为（C 及其亲戚，如 C++）。空指针在 C 类语言中会造成重大麻烦：任何指针都可能为 null 的事实意味着程序中的任何解引用操作都可能失败。

即使在 ML 类语言中，也偶尔会出现我们手头可能有也可能没有有效指针的情况。幸运的是，不需要扩展引用的基本机制来表示这种情况：MoreStlc 章节中引入的和类型已经为我们提供了所需的一切。

首先，我们可以使用和类型来构建 Logical Foundations 的 Lists 章节中引入的选项类型的类比。将 Option T 定义为 Unit + T 的缩写。

然后，对 T 的“可空引用”只是类型 Option { Ref T } 的一个元素。

# 垃圾回收

在我们继续形式化引用之前，应该提及的最后一个问题是存储释放。我们没有提供任何用于在不再需要引用单元时释放它们的原语。相反，像许多现代语言（包括 ML 和 Java）一样，我们依赖运行时系统执行垃圾回收，自动识别并重用程序已无法到达的单元。

这不仅仅是语言设计的品味问题：在存在显式释放操作的情况下，要实现类型安全是极其困难的。原因之一是熟悉的悬空引用问题：我们分配一个保存数字的单元，将其引用保存在某个数据结构中，使用一段时间，然后释放它并分配一个保存布尔值的新单元，可能重用相同的存储。现在我们可以有两个指向同一存储单元的名称——一个类型为 Ref Nat，另一个类型为 Ref Bool。

## 练习：2 星，标准 (type_safety_violation)

展示这如何导致类型安全的违反。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_type_safety_violation : option (nat*string) := None.
```

# 操作语义

## 位置

引用处理中最微妙的方面出现在我们考虑如何形式化其操作行为时。要了解原因，一种方法是问：“Ref T 类型的值应该是什么？”我们需要考虑到的关键观察是，归约 ref 运算符应该做一些事情——即分配一些存储——并且该操作的结果应该是对该存储的引用。

那么，引用是什么？

