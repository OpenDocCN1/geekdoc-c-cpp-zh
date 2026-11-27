

一些纪律。在第 2 天，你将开始看到如何使用 Io 的槽和消息来塑造核心行为。

## 条件语句和循环

Io 中的所有条件语句都没有使用语法糖实现。你会发现它们易于理解和记忆，但由于缺乏语法线索，阅读起来稍微困难一些。设置一个简单的无限循环很容易。输入 Control+C 以退出：

```
Io> loop("getting dizzy..." println)
getting dizzy...
getting dizzy...
...
getting dizzy.^C
IoVM:
Received signal. Setting interrupt flag.
...
```

循环通常与各种并发构造一起有用，但你通常会希望选择一种条件循环构造，例如 while 循环。while 循环接受一个条件和一条要评估的消息。请记住，分号会连接两条不同的消息：

```
Io> i := 1
==> 1
Io> while(i <= 11, i println; i = i + 1); "This one goes up to 11" println
1
2
...
10
11
This one goes up to 11
```

你也可以使用 for 循环做同样的事情。for 循环接受计数器的名称、第一个值、最后一个值、一个可选的增量，以及带有发送者的消息：

```
Io> for(i, 1, 11, i println); "This one goes up to 11" println
1
2
...
10
11
This one goes up to 11
==> This one goes up to 11
```

以及带有可选增量：

```
Io> for(i, 1, 11, 2, i println); "This one goes up to 11" println
1
3
5
7
9
11
This one goes up to 11
==> This one goes up to 11
```

事实上，你通常可以有任意数量的参数。你注意到那个可选参数是第四个吗？Io 允许你附加额外参数。这看起来可能很方便，但你需要仔细注意，因为没有编译器来替你把关：

```
Io> for(i, 1, 2, 1, i println, "extra argument")
1
2
==> 2
Io> for(i, 1, 2, i println, "extra argument")
2
==> extra argument
```

在第一种形式中，“额外参数”确实是多余的。在第二种形式中，你省略了可选增量参数，这实际上将所有内容向左移动了一位。你的“额外参数”现在是消息，你正在以 i println 的步长工作，它返回 i。如果那行代码深埋在复杂的包中，Io 就会把烂摊子甩给你。有时候，你不得不接受好坏参半。Io 给你自由。有时候，自由会带来伤害。

if 控制结构被实现为形式为 if(condition, true code, false code) 的函数。如果条件为真，该函数将执行 true code；否则，它将执行 false code：

```
Io> if(true, "It is true.", "It is false.")
==> It is true.
==> if(false) then("It is true") else("It is false")
==> nil
Io> if(false) then("It is true." println) else("It is false." println)
It is false.
==> nil
```

你已经花了一些时间在控制结构上。现在，我们可以使用它们来开发自己的运算符。

## 运算符

与面向对象语言一样，许多基于原型的语言允许使用语法糖来支持运算符。这些是像 + 和 / 这样的特殊方法，采用特殊形式。在 Io 中，你可以直接查看运算符表，如下所示：

```
Io> OperatorTable
=> OperatorTable_0x1002960998:
```

| 级别 | 运算符 |
|-------|-----------|
| 0 | `? @ @@` |
| 1 | `**` |
| 2 | `% * /` |
| 3 | `+ -` |
| 4 | `<< >>` |
| 5 | `< <= > >=` |
| 6 | `! ==` |
| 7 | `&` |
| 8 | `^` |
| 9 | `\|` |
| 10 | `&& and` |
| 11 | `or \|\|` |
| 12 | `..` |
| 13 | `:= == += -= *= /= <<= >>= ^= \|= \|` |
| 14 | `return` |

赋值运算符
:= newSlot
= setSlot

要添加新运算符：OperatorTable addOperator("+", 4)
要添加并实现 + 消息。
要添加赋值运算符：OperatorTable addAssignOperator(
"=", "updateSlot") 并实现 updateSlot 消息。

你可以看到，赋值是一种不同的运算符。左侧的数字显示优先级别。越接近 0 的参数先绑定。你可以看到 + 在 == 之前求值，* 在 + 之前求值，这与你预期的一致。你可以使用 () 来覆盖优先级。让我们定义一个异或运算符。当且仅当参数中恰好有一个为真时，我们的 xor 返回真，否则返回假。首先，我们将运算符添加到表中：

```
Io> OperatorTable addOperator("xor", 11)
=> OperatorTable_0x1002960998:
Operators
...
10 && and
11 or xor ||
12 ..
...
```

你可以看到新运算符在正确的位置。接下来，我们需要在 true 和 false 上实现 xor 方法：

```
Io> true xor := method(bool, if(bool, false, true))
==> method(bool,
    if(bool, false, true)
)

Io> false xor := method(bool, if(bool, true, false))
==> method(bool,
    if(bool, true, false)
)
```

我们在这里使用暴力法来保持概念简单。我们的运算符的行为完全符合你的预期：

```
Io> true xor true
==> false
Io> true xor false
==> true
Io> false xor true
==> true
Io> false xor false
==> false
```

归根结底，true xor true 被解析为 true xor(true)。运算符表中的方法确定优先级顺序和简化语法。

赋值运算符位于另一个表中，工作方式略有不同。赋值运算符作为消息工作。你将在第 83 页的“特定领域语言”中看到它们的实际示例。目前，关于运算符我们就说这些。让我们继续学习消息，你将在其中学习如何实现自己的控制结构。

## 消息

在学习本章时，一位 Io 提交者正在帮助我度过一个沮丧的时刻。他说：“Bruce，关于 Io 有一件事你必须理解。几乎一切都是消息。”如果你查看 Io 代码，除了注释标记和参数之间的逗号 (,)，一切都是消息。一切。学好意味着学会超越基本调用来操纵它们。该语言最关键的能力之一是消息反射。你可以查询任何消息的任何特征并做出适当响应。

消息有三个组成部分：发送者、目标和参数。在 Io 中，发送者向目标发送消息。目标执行消息。

call 方法让你可以访问任何消息的元信息。让我们创建几个对象：接收消息的 postOffice 和投递消息的 mailer：

```
Io> postOffice := Object clone
==> Object_0x100444d38:
Io> postOffice packageSender := method(call sender)
==> method(
        call sender
)
```

接下来，我将创建 mailer 来投递消息：

```
Io> mailer := Object clone
==> Object_0x1005bfda0:
Io> mailer deliver := method(postOffice packageSender)
==> method(
        postOffice packageSender
)
```

有一个槽，即 deliver 槽，它向 postOffice 发送 packageSender 消息。现在，我可以让 mailer 投递消息：

```
Io> mailer deliver
==> Object_0x1005bfda0:
        deliver = method(...)
```

因此，拥有 deliver 方法的对象（mailer）是发送消息的对象。我们也可以这样获取目标：

```
Io> postOffice messageTarget := method(call target)
==> method(
        call target
)
```

```
Io> postOffice messageTarget
==> Object_0x1004ce658:
        messageTarget = method(...)
        packageSender = method(...)
```

很简单。目标是邮局，从槽名称可以看出。获取原始消息名称和参数，如下所示：

```
Io> postOffice messageArgs := method(call message arguments)
==> method(
        call message arguments
)
```

```
Io> postOffice messageName := method(call message name)
==> method(
        call message name
)
```

```
Io> postOffice messageArgs("one", 2, three)
==> list("one", 2, three)
Io> postOffice messageName
==> messageName
```

因此，Io 提供了一些方法来让你进行消息反射。下一个问题是：“Io 何时计算消息？”

大多数语言将参数作为值传递到堆栈上。例如，Java 先计算每个参数的值，然后将这些值放入堆栈。Io 不是这样。它传递消息本身和上下文。然后，接收者评估消息。你实际上可以使用消息实现控制结构。回顾 Io 的 if。形式是 if(booleanExpression, trueBlock, falseBlock)。假设你想实现一个 unless。以下是具体做法：

下载 io/unless.io

```
unless := method(
  (call sender doMessage(call message argAt(0))) ifFalse(
    call sender doMessage(call message argAt(1)))
  ifTrue(
    call sender doMessage(call message argAt(2)))
)
unless(1 == 2, write("One is not two\n"), write("one is two\n"))
```

这个小示例很精彩，所以请仔细阅读。将 doMessage 视为有点像 Ruby 的 eval，但级别更低。Ruby 的 eval 将字符串作为代码求值，而 doMessage 执行任意消息。Io 正在解释消息参数，但推迟绑定和执行。在典型的面向对象语言中，解释器或编译器会计算所有参数，包括两个代码块，或者将它们的返回值放入堆栈。在 Io 中，情况完全不是这样。

假设对象 westley 发送消息 `pprintButtercup unless(trueLove, "It is false" println(), ("It is true" println()))。结果是这个流程：

- 1. 对象 westley 发送前一条消息。
- 2. Io 获取已解释的消息和上下文（调用发送者、目标和消息），并将其放入堆栈。
- 3. 现在，`pprintButtercup` 评估消息。没有 unless 槽，因此 Io 沿原型链向上查找，直到找到 unless。
- 4. Io 开始执行 unless 消息。首先，Io 执行 `call sender doMessage(call message argAt(0))`。该代码简化为 westley `trueLove`。如果你曾经看过电影 *公主新娘*，你就会知道 westley 有一个名为 `trueLove` 的槽，其值为真。

