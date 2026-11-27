

在 Lisp 中，我们可以使用宏。当我们输入 (unless test body) 时，我们希望 Lisp 将其翻译为 (if (not test) body)。宏来解救。

Clojure 程序分两个阶段执行。宏展开将语言中的所有宏翻译为其展开形式。你可以使用一个名为 macroexpand 的命令来查看发生了什么。我们已经使用过几个宏，称为读取器宏。分号 (;) 是注释，单引号 (') 是引用，井号 (#) 是匿名函数。为了防止过早执行，我们会在要展开的表达式前加上引号：

```
user=> (macroexpand 'something-we-do-not-want-interpreted)
(quote something-we-do-not-want-interpreted)
user=> (macroexpand '#(count %))
(fn* [p1__97#] (count p1__97#))
```

这些是宏。一般来说，宏展开会让你把代码当作列表来处理。如果你不希望函数立即执行，就给它加上引号。Clojure 会完整地替换参数。我们的 unless 将如下所示：

```
user=> (defmacro unless [test body]
             (list 'if (list 'not test) body))
#'user/unless
```

请注意，Clojure 在不求值的情况下替换 test 和 body，但我们必须给 if 和 not 加上引号。我们还必须将它们包装在列表中。我们正在构建一个 Clojure 将按原样执行的代码列表。我们可以对其进行宏展开：

```
user=> (macroexpand '(unless condition body))
(if (not condition) body)
```

我们还可以执行它：

```
user=> (unless true (println "No more danger, Will."))
nil
user=> (unless false (println "Now, THIS is The FORCE."))
Now, THIS is The FORCE.
nil
```

我们所做的就是改变语言的基础定义。我们正在添加自己的控制结构，而不需要语言设计师添加自己的关键字。宏展开或许是 Lisp 最强大的功能，而少数语言能够做到这一点。秘诀在于将数据表达为代码，而不仅仅是字符串。代码已经处于高阶数据结构中。

让我们总结一下第 2 天。这里有很多干货。我们应该停下来运用所学的知识。

## 第 2 天我们学到了什么

又是一天满载收获。你向不断扩充的技巧包中添加了一大套抽象。让我们回顾一下。

首先，我们学习了使用递归。由于 JVM 不支持尾递归优化，我们不得不使用 loop 和 recur。这种循环结构让我们能够实现许多通常使用递归函数调用来实现的算法，尽管语法更具侵入性。

我们还使用了序列。借助序列，Clojure 封装了对所有集合的访问。通过一个通用库，我们可以应用处理集合的通用策略。我们使用不同的函数来变换、转换和搜索序列。高阶函数为序列库增加了强大功能和简洁性。

借助惰性序列，我们能够为序列添加另一个强大的层级。惰性序列简化了算法。它们还提供了延迟执行，可能显著提高性能并降低耦合度。

接下来，我们花了一些时间实现类型。借助 defrecord 和协议，我们能够实现 JVM 上的全等类型。

最后，我们使用宏为语言添加功能。我们了解到，在 Clojure 实现或解释代码之前，有一个称为宏展开的步骤。我们通过在宏展开中使用 if 函数实现了 unless。

有很多内容需要消化。花些时间运用所学的知识。

## 第 2 天自学

这一天包含了 Clojure 语言中一些最精巧、最强大的元素。花些时间去探索和理解这些特性。

查找：

- Clojure 语言中一些常用宏的实现
- 定义你自己的惰性序列的示例
- defrecord 和协议特性的当前状态（编写本书时，这些特性仍在开发中）

执行：

- 使用宏实现一个带有 else 条件的 unless。
- 使用 defrecord 编写一个实现协议的类型。

## 7.4 第 3 天：慧眼识邪

在《星球大战》中，尤达是第一个察觉达斯·维德体内邪恶的人。在 Clojure 中，Rich Hickey 已经识别出困扰并发面向对象系统开发的核心问题。我们经常说，可变状态是潜伏在面向对象程序内心的邪恶。我们展示了几种处理可变状态的不同方法。Io 和 Scala 使用基于角色的模型，并提供了不可变结构，使程序员能够在不使用可变状态的情况下解决这些问题。Erlang 提供了带有轻量级进程的角色，以及一个允许有效监控和通信的虚拟机，从而实现了前所未有的可靠性。Clojure 的并发方法不同。它使用软件事务内存（STM）。在本节中，我们将探讨 STM 以及几种在多线程应用程序之间共享状态的工具。

## 引用与事务内存

数据库使用事务来确保数据完整性。现代数据库使用至少两种并发控制类型。锁防止两个竞争事务同时访问同一行。版本控制使用多个版本，允许每个事务拥有其数据的私有副本。如果任何事务干扰另一个事务，数据库引擎会简单地重新运行该事务。

像 Java 这样的语言使用锁来保护一个线程的资源免受可能损坏它们的竞争线程的影响。锁基本上将并发控制的负担放在了程序员身上。我们正在迅速意识到，这个负担太重了，难以承受。

像 Clojure 这样的语言使用软件事务内存（STM）。这种策略使用多个版本来保持一致性和完整性。与 Scala、Ruby 或 Io 不同，当你想要更改 Clojure 中引用的状态时，必须在事务范围内进行。让我们看看它是如何工作的。

### 引用

在 Clojure 中，ref（reference 的缩写）是一段包装的数据。所有访问都必须符合指定规则。在这里，规则是支持 STM。你不能在事务之外更改引用。为了看看它是如何工作的，让我们创建一个引用：

```
user=> (ref "Attack of the Clones")
#<Ref@ffddac: "Attack of the Clones">
```

这不太有趣。我们应该将引用赋值给一个值，如下所示：

```
user=> (def movie (ref "Star Wars"))
#'user/movie
```

你可以这样获取引用：

```
user=> movie
#<Ref@579d75ee: "Star Wars">
```

但我们真正关心的是引用中的值。使用 deref：

```
user=> (deref movie)
"Star Wars"
```

或者，你可以使用 deref 的简写形式：

```
user=> @movie
"Star Wars"
```

这样更好。现在，我们可以轻松访问引用中的值。我们还没有尝试更改引用的状态。让我们试一下。在 Clojure 中，我们会发送一个会变异值的函数。解引用后的 ref 将作为函数的第一个参数传递：

```
user=> (alter movie str : "The Empire Strikes Back")
java.lang.IllegalStateException: No transaction running (NO_SOURCE_FILE:0)
```

正如你所见，你只能在事务内变异状态。使用 dosync 函数来实现。修改引用的首选方法是使用某个转换函数对其进行 alter，如下所示：

```
user=> (dosync (alter movie str : "The Empire Strikes Back"))
"Star Wars: The Empire Strikes Back"
```

我们也可以使用 refset 设置一些初始值：

```
user=> (dosync (ref-set movie "Star Wars: The Revenge of the Sith"))
"Star Wars: The Revenge of the Sith"
```

你可以看到引用已更改：

```
user=> @movie
"Star Wars: The Revenge of the Sith"
```

这正是我们预期的。引用不同了。以这种方式修改可变变量可能看起来很痛苦，但 Clojure 现在正在强制执行一项小策略，以避免以后带来很多痛苦。我们知道，以这种方式运行的程序在竞态条件和死锁方面绝对会正确执行。我们的大部分代码将使用函数式范式，我们将把 STM 留给那些最能从可变性中受益的问题。

### 使用原子

如果你想为单个引用提供线程安全，且与任何其他活动不协调，那么你可以使用原子。这些数据元素允许在事务上下文之外进行更改。像引用一样，Clojure 原子是一个封装的状态位。让我们试一下。创建一个原子：

```
user=> (atom "Split at your own risk.")
#<Atom@53f64158: "Split at your own risk.">
```

现在，绑定一个原子：

```
user=> (def dangerous (atom "Split at your own risk."))
#'user/danger
user=> danger
#<Atom@3a5686b0: "Split at your own risk.">
user=> @danger
"Split at your own risk."
```

你可以使用 reset! 将 danger 绑定到一个新值：

```
user=> (reset! danger "Split with impunity")
"Split with impunity"
user=> danger
#<Atom@455f40c0: "Split with impunity">
user=> @danger
"Split with impunity"
```

reset! 替换整个原子，但首选用法是提供一个函数来转换原子。如果你正在更改一个大型向量，你可以使用 swap! 原地修改原子，如下所示：

```
user=> (def top-sellers (atom []))
#'user/top-sellers
user=> (swap! top-sellers conj {:title "Seven Languages" , :author "Tate"})
[{:title "Seven Languages", :author "Tate"}]
user=> (swap! top-sellers conj {:title "Programming Clojure" :author "Halloway"})
[{:title "Seven Languages", :author "Tate"} {:title "Programming Clojure", :author "Halloway"}]
user=> (swap! top-sellers conj {:title "Programming Clojure", :author "Halloway"})
[{:title "Seven Languages", :author "Tate"} {:title "Programming Clojure", :author "Halloway"} {:title "Programming Clojure", :author "Halloway"}]
```

