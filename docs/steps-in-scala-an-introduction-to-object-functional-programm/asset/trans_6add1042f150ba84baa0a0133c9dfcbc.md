

我们可以通过使用 -Xshow-phases 选项获取所有可用阶段的列表：

```
$ scala -Xshow-phases
namer, typer, superaccessors, pickler, refchecks, liftcode,
uncurry, tailcalls, explicitouter, erasure, lazyvals,
lambdalift, constructors, flatten, mixin, cleanup, icode,
inliner, closelim, dce, jvm, sample-phase
```

对这些阶段的目的和内部工作原理进行描述超出了本书的范围。更多信息可以在 Scala 网站上找到。

解析后，源代码被转换为中间 AST 表示。然后每个阶段都会转换这个抽象语法树，可能会改变树中包含的符号信息，通过添加额外节点或修剪现有节点来增强树。如果我们希望查看编译器在某个特定阶段后“看到”的初始程序，则必须在命令行中包含选项 -Xprint:<phase>。

让我们来查看针对测试输入文件 testprintphase.scala 的 -Xprint:<phase> 可能的输出，该文件包含以下代码：

```
// file: testprintphase.scala
package testopt

object testprintphase {
  def factorial(x: Int): Int =
    if(x <= 0) 1 else x * factorial(x - 1)
}

val list = List(0, 1, 2, 3)
val map = list map factorial
val sum = map reduceLeft(_+_)
}
```

为了演示方便，我们避免显式类型，尤其是在使用 map 和 reduceLeft 等高阶函数时。factorial 方法的显式类型是必要的，因为 Scala 类型推断算法在我们定义递归方法时需要它。

## 使用 -Xprint:namer

namer 阶段负责从我们的源代码中声明编译器内部符号：

```
[syntax trees at end of namer]
// Scala source: testprintphase.scala
package testopt {
final object testprintphase extends scala.ScalaObject {
  def <init>() = {
    super.<init>();
    ()
  };

  def factorial(x: Int): Int = if (x.$less$eq(0))
    1
  else
    x.$times(factorial(x.$minus(1)));

  val list = List(0, 1, 2, 3);
  val map = list.map(factorial);
  val sum = map.reduceLeft(((x$1, x$2) => x$1.$plus(x$2)))
}
```

几条值得注意的简短说明。

- 方法 <init> 是底层类的构造函数。
- 在 factorial 的实现中，调用 x.$less$eq(0) 使用了 <= 运算符等效方法的内部编译器相关名称。
- 运算符通常会被转换为等效的方法名称，即，乘法运算符 * 被转换为对方法 $times 的调用。同样，减法运算符 - 被转换为对方法 $minus 的调用。
- 编译器将 reduceLeft(_ + _) 转换为

```
reduceLeft(((x$1, x$2) => x$1.$plus(x$2)))
```

带有美元符号的奇怪名称是由 scala 即时生成的合成名称。根据 Scala 语言规范 [57]：

> “$” 字符保留给编译器合成的标识符。用户程序不应定义包含 “$” 字符的标识符。

## 使用 -Xprint:typer

下一个阶段 typer 负责类型推断。它确保程序员在源代码中定义的类型是正确的，并尝试从本地编码上下文中查找缺失的类型。输出现在稍微冗长一些：

```
[[syntax trees at end of typer]]
// Scala source: testprintphase.scala
package testopt {
    final object testprintphase extends java.lang.Object
        with ScalaObject {
    def this(): object testopt.testprintphase = {
        testprintphase.super.this();
        ()
    };

    def factorial(x: Int): Int = if (x.<=(0))
        1
    else
        x.*(testprintphase.this.factorial(x.-(1)));

    private[this] val list: List[Int] =
        scala.List.apply[Int](0, 1, 2, 3);

    <stable> <accessor> def list: List[Int] =
        testprintphase.this.list;

    private[this] val map: List[Int] =
        testprintphase.this.list.map[Int]{
        ((eta$0$1: Int) =>
        testprintphase.this.factorial(eta$0$1))};

    <stable> <accessor> def map: List[Int] =
        testprintphase.this.map;

    private[this] val sum: Int =
        testprintphase.this.map.reduceLeft[Int](
        ((x$1: Int, x$2: Int) => x$1.+(x$2)));

    <stable> <accessor> def sum: Int =
        testprintphase.this.sum
    }
}
```

此输出肯定比前一个看起来更嘈杂。与我们关于类型的讨论相关的部分显然是所有定义（list、map、sum），其中 typer 阶段的 scalac 添加了显式类型信息。例如，匿名函数 _+_ 的类型，我们将其用作 reduceLeft 的参数以添加两个列表元素，scalac 将其视为程序员键入了

```
(x$1: Int, x$2: Int) => x$1.+(x$2)
```

上面是一个带有两个 Int 参数并生成 Int 结果的函数。

## 其他高级选项

插件选项 我们可以通过编写插件来扩展 scalac。这些编译器插件是软件组件，可以注入到多个编译器阶段之间，其作用是提供一些新功能。插件利用内部 scala API，因此必须针对随 Scala 发行版一起提供的 scala-compiler.jar 进行编译。相比之下，普通的日常应用程序大多使用 scala-library.jar。所有这些 jar 文件都可以在文件夹 $SCALA_HOME/lib 下找到。根据表 C.2，所有与插件相关的选项都以 -Xplugin 开头。

禁用断言 断言，即被检查且如果不成立则抛出异常的条件，默认处于启用状态。如果我们使用选项 -Xdisable-assertion，则可能会获得轻微的性能提升，因为省略了运行时检查。通常的做法是在应用程序或库处于开发和测试阶段时启用断言，然后在进入“生产”模式时禁用它们。然而，日常实践表明，人们通常不遵循此建议，而是始终保留断言。

以脚本形式编译 有时，以最直接的方式编写我们的小脚本，然后使用 -Xscript 选项让编译器将其包装为普通 Scala 对象是非常方便的。我们在附录 B 中已经使用过这种技术，其中小型 findcmd 脚本同时被包装为对象并保存为 jar 文件。

我们必须特别注意不要在脚本中包含包定义，如以下情况所示：

```
// file: testscript-err.scala
package testopt
println(args.toList)
```

因为，否则编译器会报错

```
$ scalac -Xscript printargs testscript-err.scala
!!!
discarding <script preamble>
(fragment of testscript-err.scala):1: error: illegal start of
definition
package testopt
~
one error found
```

实现相同功能的正确方法是使用更简单的脚本

```
// file: testscript.scala
println(args.toList)
```

然后使用 scalac 提供的所有机制来注入我们需要的信息：

```
$ scalac -Xscript testopt.printargs testscript.scala
```

```
$ ls testopt/
printargs$$anon$1.class printargs$.class printargs.class
```

```
$ scala testopt.printargs Hello World
List(Hello, World)
```

请注意，我们没有使用简单的名称 printargs，而是使用了完全限定名称 testopt.printargs，scalac 自动将其转换为新创建对象的包声明。

练习 C.1 如果在文件 testscript.scala 中，我们使用名称 argv 而不是 args 会怎样？利用之前提到的选项 -Xprint:<phase>（在此处选择一个阶段，虽然 namer 就足够了）来查看 scalac 实际上在幕后做了什么。另外，尝试验证对象 printargs 的包声明。

## 私有/实验性 -Y 选项

除了 -X 选项，scalac 还接受一组有限的实验性或私有选项，以 -Y 开头，如表 C.3 所示。它们要么是供编译器开发团队用于调试，要么被视为实验性选项。无论如何，它们都可能在没有任何通知的情况下更改。尽管如此，正如我们将看到的，它们可能非常有用。

### 使用 -Ybrowse: tree

这将弹出一个图形应用程序，显示 scalac 在成功解析输入文件后生成的抽象语法树。例如，使用 testprintphase.scala 我们可以在图 C.1 中看到图形表示。

无需深入 scalac 内部工作原理的技术细节，在图的左侧我们可以看到高亮显示的 ValDef，即值定义，对应于我们的 val list = List(0, 1, 2, 3)。右侧是

