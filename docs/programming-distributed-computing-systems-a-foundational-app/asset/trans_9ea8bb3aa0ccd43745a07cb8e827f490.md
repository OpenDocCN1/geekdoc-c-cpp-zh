

## 8.4 常见示例

```
type MobRefInt =
[
  get=/[Agent /Int]
  set=/[Agent Int Sig]
  mig=/[Agent Site Sig]
]

def mobRefInt (s:Site) : MobRefInt =
(
  new get:^[Agent /Int]
  new set:^[Agent Int Sig]
  new mig:^[Agent Site Sig]

  agent refIntAg =
  (
    new contents:^Int
    run contents!0
    migrate to s

    ( get?*[a:Agent res:[Int] =
      | set?*[a:Agent v:Int c:Sig] =
        contents?_ = (contents!v | res&a!v)
      | set?*[a:Agent v:Int c:Sig] =
        contents?_ = (contents!v | c&a![])
      | mig?*[a:Agent s:Site c:Sig] =
        migrate to s c&a![]
    ) in
    [
      get = \[a:Agent res:[Int] = get&refIntAg![a res]
      set = \[a:Agent v:Int c:Sig] = set&refIntAg![a v c]
      mig = \[a:Agent s:Site c:Sig] = mig&refIntAg![a s c]
    ]
  )
)

```

图 8.8
Nomadic Pict 中的移动引用单元。

## 8.5 讨论与进一步阅读

Pict 编程语言（Pierce and Turner, 2000）是探索基于 $\pi$ 演算的并发编程语言设计空间的结果，其方式类似于基于 $\lambda$ 演算的顺序函数式编程语言，如 ML 和 Haskell。Pict 由 Benjamin Pierce 和 David Turner 于 1992 年创建。

Nomadic Pict 扩展由 Paweł Wojciechowski、Peter Sewell 和 Benjamin Pierce 设计（Sewell et al., 1998, 2010），它将移动代理的概念引入 Pict，以使用 $\pi$ 演算探索分布式和移动系统编程。Nomadic Pict 使用两级通信架构来区分与位置无关和与位置相关的通信。

第 8 章在很大程度上遵循了已发表研究文章和教程中提供的演示和示例（Pierce and Turner, 2000; Pierce, 1998; Sewell et al., 2010; Wojciechowski, 2000）。由于本书的重点在于 Pict 和 Nomadic Pict 如何以 $\pi$ 演算为基础支持并发、分布式和移动系统编程，我们没有详细讨论类型、多态、标准库以及程序编译和执行说明等主题。有关这些主题的详细处理，我们将感兴趣的读者引向 Pierce (1998) 和 Wojciechowski (2000)。

## 8.6 练习

- 1. Pict 不直接支持 $\pi$ 演算中的非确定性选择算子：$P + Q$。你如何使用 Pict 的算子获得相同的行为？提示：$P + Q$ 可以为新鲜的 $c$ 编码为 $(\nu c)(\bar{c} \mid c.P \mid c.Q)$。

- 2. Pict 不支持 $\pi$ 演算中的同步输出：$\bar{c}x.P$。你如何在 Pict 中获得该行为？给出以下编码到异步多元 $\pi$ 演算中，其中 $a \notin fv(P) \cup fv(Q)$：

  \(\bar{c}x.P \triangleq (\nu a)(\bar{c}\langle x, a \rangle \mid a.P)\)

  \(c(x).Q \triangleq c(x, a).\bar{a} \mid Q\)。

  - (a) 在 Pict 中表示它。
  - (b) 评论其正确性。行为是否与同步 $\pi$ 演算中预期的行为相同？

- 3. Pict 仅支持 $\pi$ 演算中的复制输入表达式：$!x(y).P$。你如何表示复制输出，例如 $\bar{x}y$？

- 4. 在 Pict 中编写列表的抽象数据类型。

- 5. 在 Pict 中，定义一个 `compose` 抽象作为高阶函数，它接受两个函数并返回表示它们组合的函数。使用它将 `double` 函数（将数字乘以 2）与 `increment` 函数（向数字加 1）组合。使用它与两个表示函数的匿名抽象。

- 6. 修改 Pict 中的哲学家就餐示例（参见第 8.4.3 节）以：
  - (a) 打印“thinking”和“eating”消息。
  - (b) 接收 n 作为参数并创建一个有 n 位哲学家的桌子。
  - (c) 消除死锁的可能性。

- 7. 你如何将与位置无关的通信编码为与位置相关的通信原语？（参见图 8.4 中 Nomadic Pict 的与位置相关的通信原语。）

- 8. 在 Nomadic Pict 中，通道与代理关联，因此进程间通信只能在代理内部发生。编写一个 Nomadic Pict 程序，其中两个代理共享同一个通道（在作用域挤出后），但由于写入进程在一个代理上而读取进程在另一个代理上，因此无法通过该通道进行通信。

- 9. 在 Nomadic Pict 中编写分布式列表的抽象数据类型。列表中的不同元素可以位于不同站点。

- 10. 在 Nomadic Pict 中创建一个移动哲学家就餐示例。哲学家在餐厅吃饭并在 a to a message 中思考，一个 actor 可以：(1) 修改其局部状态，(2) 创建新的 actor，和/或 (3) 向熟人发送消息。

| 面向 Actor 的编程 | 面向对象的编程 |
|---|---|
| 行为 | 类（扩展 `UniversalActor`） |
| Actor | 对象（行为类的实例） |
| 消息 | 异步方法调用 |
| 令牌 | 消息返回值 |

图 9.2 在面向对象编程语言中建模 Actor。

| AMST | SALSA | |
|---|---|---|
| `send(a,pzr(m,v))` | `a <- m(v);` | 发送命名消息 |
| `new(b)` | `new B();` | 创建新 actor |
| `ready(e)` | `s = e; return;` | 行为改变 |

图 9.3 AMST 语法和等效的 SALSA 语法。

- 协作构造 AMST 将异步消息发送作为唯一的原始通信形式。SALSA 提供了一系列更高级别的构造，以便协调 Actor 之间原本独立的活动。
- 分布与移动 AMST 不显式建模 Actor 位置和移动性。SALSA 具有 `universal actor names` 的概念，可实现透明的 Actor 迁移和与位置无关的通信。

在第 9.1 节中，我们介绍 SALSA 的语法。第 9.2 节指定 SALSA 的运行语义。第 9.3 节介绍 SALSA 程序中使用的编程惯用法和模式，包括更高级别的协作构造。第 9.4 节介绍 SALSA 中的并发、分布式和移动编程示例。第 9.5 节和第 9.6 节以讨论和练习结束。

## 9.1 SALSA 编程语言语法

### 9.1.1 并发系统编程

图 9.3 给出了关键 AMST Actor 语言原语及其等效的 SALSA 编程语言语法的摘要。AMST 可以使用简单值作为消息；另一方面，SALSA Actor 将潜在方法调用作为消息。发送消息是异步的：发送方不会阻塞，而是继续其顺序计算。消息通常被缓冲，当接收 Actor 最终接收到消息时，相应的

