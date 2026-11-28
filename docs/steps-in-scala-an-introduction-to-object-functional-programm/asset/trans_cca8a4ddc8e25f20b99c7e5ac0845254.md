

```
program = commands
command = { command }
command = if-command
        | while-command
        | assignment-command
        | input-command
        | output-command
if-command = "if" check "then" commands
           ["else" commands]
           "end"
while-command = "while" check "do"
                commands
                "end"
assignment-command = variable ("+=" | "-=")
input-command = "read" variable
output-command = "write" variable
check = variable "=" "0"
variable = letter (letter | digit)
letter = "a" | ... | "z" | "A" | ... | "Z"
digit = "0" | "1" | ... | "9"
```

图 4.2 RAM++ 的文法。

该语言更具表达能力，因为它允许与环境交互，而这是任何图灵机都无法做到的。以下 RAM++ 程序读取两个数并计算它们的和：

```
read x read y
if x=0 then
    write y
else if y=0 then
    write x
else
while z=0 do
    x++
    y--
    if y=0 then
        z++
    end
end
write x
end
end
```

如上所述，在 RAM++ 中编程很棘手！让我们现在描述如何在 Scala 中实现一个 RAM++ 解释器。

首先要做的是定义解析树的结构。以下定义定义了可以表示原始代码的结构：

```
trait Command
case class Commands(cmds: List[Command]) extends Command
case class IFcomm(cond: String,
	then_part: Commands,
	else_part: Commands) extends Command
case class WHILEcomm(cond: String,
	do_part: Commands) extends Command
case class WRITEcomm(outvar: String) extends Command
case class READcomm(invar: String) extends Command
case class ASSIGNMENTcomm(ass_var: String,
	action: String) extends Command
```

有五种不同的命令，因此，对于每种命令，我们需要定义一个不同的 case 类，以保存每种命令的基本信息。例如，IFcomm case 类有三个字段，分别对应条件中使用的变量、“then”部分中的命令和“else”部分中的命令（后者可能为空）。由于程序只是一系列命令，因此不需要单独的结构来保存整个程序。在我们的情况中，命令列表是保存完整程序的理想结构。下一步是定义一个对象，其中将放置所有与解析器相关的定义。事实上，这个对象将是特定语言的解析器。图 4.3 显示了 RAM++ 的 Scala 解析器定义。

rep 组合子返回一个包含相同类型对象的列表，因此，RAM++ 解析器将返回一个列表，其中每个元素将对应构成 RAM++ 程序的命令。此外，这个解析器展示了如何使用 ~~ 组合子。该组合子接受一个匿名函数，并将解析结果作为参数传递给匿名函数。例如，在以下定义中

```
def commands = rep(command) ~~ {case cmds => Commands(cmds)}
```

解析结果（即表示命令的对象列表）被传递给一个匿名函数，该函数使用它来构建表示命令序列的适当对象。

RAM++ 解析器的另一个有趣之处在于，它展示了如何处理可选的语法结构。通过检查解析器的代码，读者可能会注意到 optElse 解析器返回 None 值或 Some(m) 值，其中 `m` 是解析器实际匹配的内容。None 值表示可选结构不存在，而 Some 值显然表示解析器找到了可选的语法结构。

如果解析器遇到左括号，它将打印错误消息 `unexpected symbol`，因为它被指示如此。一般来说，当解析器必须从多个备选项中选择时，如果解析器失败，最好发出特定的错误消息。这可以通过添加以下形式的备选项来实现：

```
failure("error message")
```

显然，`error message` 必须具有信息性并解释解析器失败的原因。

通常，语言求值器在验证源代码至少在语法上正确后，执行存储在某个输入文件中的源代码。图 4.3 中的解析器可用于验证某些输入是否正确。因此，我们需要定义一个函数来求值解析器生成的输出。由于我们的语言支持变量，我们需要定义一个结构来保存变量及其对应的值。显然，自然的选择是使用哈希表：

```
var ST: Map[String, Int] = Map()
```

```
import scala.util.parsing.combinator._

object RAMParser extends JavaTokenParsers {
  def commands = rep(command) ^^ { case cmds => Commands(cmds) }

  def command
    = whileCommand | writeCommand | readCommand | assignment |
    failure("unexpected symbol")

  def ifCommand: Parser[Command] =
    ("if" ~ ident ~ "=" ~ "0" ~ "then" ~ commands ~ optElse ~ "end" ~~
    { case fst ~ id ~ _ ~ _ ~ _ ~ snd ~ opt ~ _ =>
      IFcomm(id, snd, opt) } |
    ("if" ~ ident ~ "then" ~ commands ~ optElse ~ "end" ~~
    { case _ ~ id ~ _ ~ snd ~ opt ~ _ =>
      IFcomm(id, snd, opt) })

  def optElse: Parser[Command] =
    opt("else" ~ command) ^^ { case None => Commands(Nil)
    case Some(x ~ cmds) => cmds }

  def whileCommand: Parser[Command] =
    ("while" ~ ident ~ "=" ~ "0" ~ "do" ~ commands ~ "end" ~~
    { case _ ~ id ~ _ ~ _ ~ _ ~ cmds ~ _ =>
      WHILEcomm(id, cmds) })

  def writeCommand =
    ("write" ~ ident) ^^ { case "write" ~ id => WRITEcomm(id) }

  def readCommand =
    ("read" ~ ident) ^^ { case "read" ~ id => READcomm(id) }

  def assignment =
    ident ~ ":=" ~ ("+=" | "-=") ~~ { case id ~ op ~ _ =>
      ASSIGNMENTcomm(id, op) }
  }
```

图 4.3 使用 Scala 解析器构建器定义的 RAM++ 解析器。

程序求值器的一般结构如下：

```
def eval(commands: List[Command]): Unit = {
  if (! commands.isEmpty) {
    commands.head match {
      . . . . . . . .
    }
    eval(commands.tail)
  }
}
```

如果列表不为空，求值器需要找出列表头部（即程序的第一个命令）代表哪种命令，然后对其求值。最后，程序求值器递归求值程序的其余部分。让我们现在展示如何处理每种情况。我们先展示如何实现输出命令：

```
case WRITEcomm(myvar) => if ( ! ST.contains(myvar) )
                             ST += (myvar -> 0)
                             println(ST(myvar))
```

由于变量未声明，某个变量很可能首次在输出命令中被使用。因此，我们需要将先前未使用过的变量添加到符号表中。下一步很简单：只需打印变量的值即可。

如下所示，输入命令的代码更复杂：

```
case READcomm(myvar) =>
    if ( ! ST.contains(myvar) )
      ST += (myvar -> 0)
      print("? ")
      var x = readInt()
      if (x < 0) {
        println("***ERROR: Number cannot be negative")
        return
      }
    else
      ST += (myvar -> x)
```

与输出命令的情况一样，有必要确保所使用的变量在符号表中。接下来，我们使用标准 Scala 方法来输入变量的值，该值必须是大于或等于零的整数。

### 练习 4.5
不要依赖 readInt 处理错误输入的方式，而要使用 readLine 方法和正则表达式来验证用户只输入有效输入。

“赋值”命令没有什么特别之处，只是当变量等于零时，其值不能再减少：

```
case ASSIGNMENTcomm(invar, act) =>
    if ( ! ST.contains(invar) )
        ST += (invar -> 0)
    if ( act == "+=" )
        ST += (invar -> (ST(invar)+1))
    else
        if ( ST(invar) > 0 )
            ST += (invar -> (ST(invar)-1))
```

if 命令和 while 命令是 RAM++ 中仅有的选择和重复结构。它们的含义是标准的，因此其实现几乎是不言而喻的。让我们先从 if 命令开始：

```
case IFcomm(condvar, thenPart, elsePart) =>
    if ( ! ST.contains(condvar) )
        ST += (condvar -> 0)
    if ( ST(condvar) == 0 )
        eval(thenPart.cmds)
    else
        eval(elsePart.cmds)
```

代码执行通常的检查，然后检查变量是否等于零。如果是，则执行命令的 then 部分。否则，执行命令的 else 部分。

### 练习 4.6
如果 elsePart.cmds 是空列表，则 eval 将以空列表调用，因此什么也不做。修改代码以避免这种不必要的递归调用。

while 命令的实现非常简单——它通过 while 循环实现，如下所示：

```
case WHILEcomm(condvar, doCmds) =>
    if ( ! ST.contains(condvar) )
        ST += (condvar -> 0)
    while ( ST(condvar) == 0 ) {
        eval(doCmds.cmds)
    }
```

