

Scala 很容易被用作脚本语言，因为 Scala 的发行版包含编译器和解释器。

在 Scala 中，可以定义类或特质，即不能实例化但只能继承的类，并且可以通过 mixin 进行组合。Scala 不包含以下 _useless_ 的 Java 特性：静态成员、原始类型（一切皆对象）、break 和 continue 命令、对接口的特殊处理、通配符、原始类型和枚举。另一方面，Scala 具有 _lightweight syntax_，即其基本语法的简化形式，这源于多个特性：分号推断、类型推断、轻量级类、可扩展 API 和闭包，即作为控制抽象的特殊函数。因此，Scala 程序通常比其 Java 对应物更短。

参与者模型是一种面向对象的并发抽象 [3]。参与者是一个拥有邮箱地址，因此也拥有邮箱和行为的代理。参与者通过消息传递进行通信，并并发地执行其操作。Erlang 是第一个提供参与者库的广泛使用的编程语言。Scala 也提供参与者库。然而，该库的实现方式使用户认为它是语言原始语法的一部分。这是 Scala 作为一种语言能够增长的最佳示例。

XML 内容可以直接在 Scala 程序中使用。例如，可以像下面这样将 XML 树赋值给变量：

```
var person =
<person>
  <name>
    <first_name>Alan</first_name>
    <last_name>Turing</last_name>
  </name>
  <profession>Computer Scientist</profession>
  <profession>Mathematician</profession>
  <profession>Cryptographer</profession>
</person>
```

这些以及许多其他特性使 Scala 成为一种流行的编程语言，目前被许多企业使用。我们真诚希望，对 Scala 关键特性的这份简要概述能激发您对更多 Scala 内容的兴趣！

## 核心特性

Scala 是一种设计为使程序倾向于简洁的编程语言。因此，它不包含许多预定义的数据类型和流程控制结构。相反，它提供少量重要的预定义数据类型（例如，整数、浮点数等）和流程控制结构（例如，while 循环等），同时还提供工具，允许用户以适合其需求的方式构建程序。

## 2.1 Scala 中的“Hello World！”

标准的 Scala 发行版包含解释器和编译器。编译器可用于生成 .class 文件，即可由 JVM 执行的二进制文件，而解释器可用于执行文本文件中包含的源代码，或用于与 Scala 进行交互式工作。下面的程序是 Scala 中惯用的“Hello World！”程序，即仅在计算机屏幕上打印消息“Hello World！”的程序：

```
object HelloWorld {
  def main(args: Array[String]) {
    println("Hello, world!")
  }
}
```

标识符 args 指命令行参数（有关说明见第 2.9 节）。此外，main 是一个预定义方法（见第 2.3 节）。假设此代码存储在名为 hello.scala 的文件中。请注意，与 Java 程序一样，Scala 程序可以存储在文件名与包含 main 函数的类/对象名称不同的文件中。下面的命令显示了编译然后执行生成的 .class 文件应执行的操作：

```
$ scalac hello.scala
$ scala -classpath . HelloWorld
Hello, world!
$
```

这里美元符号表示命令行提示符。此外，-classpath 用于指定一个或多个 .class 文件的位置。句点表示当前工作目录。通常，人们更喜欢使用 -cp 开关，它具有完全相同的功能（另见第 6.1 节的讨论）。如果有人想要使用解释器，并且正在使用 Unix 系统或类 Unix 系统（如 OpenSolaris 或 Linux），则必须键入以下代码之一：

```
#!/bin/bash
exec scala "$0" "$@"
!#
println("Hello World!")
```

或以下代码

```
#!/bin/bash
exec scala "$0" "$@"
!#
object HelloWorld {
  def main(args: Array[String]) {
    println("Hello, world! " + args.toList)
  }
}
HelloWorld.main(args)
```

在文本文件中，例如 hello。然后必须更改此文件的属性并使其可执行，以便能够执行它：

```
$ chmod +x hello
```

可以通过输入以下命令来执行该程序：

```
$ hello
```

所呈现的两个版本不会产生完全相同的输出。例如，第二个版本将打印以下消息：

```
Hello, world! List()
```

而第一个版本将仅打印该消息。

在 Windows 系统上，用户可以通过创建文本文件（例如 hello.bat）来获得等效结果，该文件将包含以下行：

```
::#!
@echo off
call scala %0 %*
goto :eof
::!#!
rem *
rem Scala code follows
rem *
println("Hello World!")
```

可以通过在 CMD shell 中输入类似以下的命令来执行此程序：

```
C:\My Programs>hello.bat
```

启动 Scala 解释器很容易：只需在命令提示符中键入 scala。接下来的几行显示了与 Scala 解释器的典型会话。

```
$ scala
Welcome to Scala version 2.7.7.final
(Java HotSpot(TM) Server 64-Bit VM, Java 1.6.0_18).
Type in expressions to have them evaluated.
Type :help for more information.

scala> 4+5
res0: Int = 9

scala> ("abcd").length
res1: Int = 4

scala> var x=4
x: Int = 4

scala> :quit
$
```

## 2.2 Scala 的基本类型

典型的 Scala 程序描述对象之间的交互，对象之间互相传递消息。例如，数字、字符序列和字符串（或简称字符串）等事物是可以与同类或相似类型的其他对象交互的对象。没有内部结构（即没有组件）的对象被称为基本类型。表 2.1 列出了 Scala 支持的基本类型。在以下内容中，将使用 Scala 解释器来演示基本类型的属性。

## 表 2.1 Scala 编程语言支持的基本类型

| 数据类型 | 值范围 |
|---|---|
| Byte | -128 到 127 之间的整数 |
| Short | -32768 到 32767 之间的整数 |
| Int | -2147483648 到 2147483647 之间的整数 |
| Long | -9223372036854775808 到 9223372036854775807 之间的整数 |
| Float | 最大的正有限浮点数是 3.4028235 x 10^38，最小的正有限非零浮点数是 1.40 x 10^-45 |
| Double | 最大的正有限双精度浮点数是 1.7976931348623157 x 10^308，最小的正有限非零双精度浮点数是 4.9 x 10^-324 |
| Char | 代码点范围从 U+0000 到 U+FFFF 的 Unicode 字符 |
| String | Char 的（有限）序列 |
| Boolean | 仅限于字面量 true 或字面量 false |
| Unit | 对应于无值 |
| Null | null 或空引用 |
| Nothing | 所有其他类型的子类型；不包含任何值 |
| Any | 任何类型的超类型；任何对象都是 Any 类型 |
| AnyRef | 任何引用类型的超类型（即，非值 Scala 类和用户定义的类） |

在声明变量或常量时，我们要么写关键字 var，要么写关键字 val，接着是变量或常量的名称、等号（即符号 =），然后是变量或常量将要赋予的值。可选地，我们可以在名称后写上冒号 (:) 及其类型，来指定变量或常量的类型：

```
scala> val w : Byte = 32
w: Byte = 32
```

如果值与类型不一致，将发生类型错误：

```
val z : Byte = 567
<console>:4: error: type mismatch;
 found : Int(567)
 required: Byte
val z : Byte = 567
          ^
```

默认情况下，Scala 假设整数字面量（即可能带加号或减号前缀的数字序列）的类型为 Int：

```
scala> var x=3
x: Int = 3
```

带有 L 或 l 后缀的整数字面量被假定为 Long 类型：

```
scala> var x=3l
x: Long = 3
```

将 Int 与 Long 混合会产生 Long：

```
scala> var y=x+1
y: Long = 5
```

一般来说，数字可以写成十进制、八进制或十六进制数字。八进制数字必须以数字零为前缀：

```
scala> 0755
res0: Int = 493
```

十六进制数字必须以 0x 或 0X 为前缀，即数字零后跟字母 x 或字母 X：

```
scala> 0x2009
res1: Int = 8201
```

显然，如果给八进制或十六进制数字加上 L 或 l 后缀，则假定其类型为 Long：

```
scala> 0755l
res2: Long = 493
```

```
scala> 0x2009L
res3: Long = 8201
```

在某些情况下，每个整数都会自动转换为其浮点等效值：

```
scala> var x = 1
x: Float = 1.0
```

浮点数由整数部分和一个可选的小数点（由句点字符表示）组成，后面可跟可选的小数部分、可选的指数和可选的类型后缀。指数以字母 E 或字母 e 开头，后跟带符号的整数，即一个

