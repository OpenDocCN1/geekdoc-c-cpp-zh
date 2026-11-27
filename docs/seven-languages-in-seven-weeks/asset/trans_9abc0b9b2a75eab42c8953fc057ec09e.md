

5. 该消息不是假，因此我们将执行第三个代码块，它简化为 westley ("it's true" println)。

我们利用Io不执行参数来计算返回值这一事实，实现了unless控制结构。这一概念极其强大。到目前为止，你已经看到反射的一面：带消息反射的行为。等式的另一面是状态。我们将通过对象的槽来查看状态。

## Reflection

Io为你提供了一组简单的方法来了解槽中发生了什么。以下是其中几种方法的实际应用。这段代码创建了一些对象，然后使用名为ancestors的方法沿原型链向上遍历：

```
Download io/animals.io
Object ancestors := method(
  prototype := self proto
  if(prototype != Object,
    writeln("Slots of ", prototype, " \n-----------------")
    prototype slotNames foreach(slotName, writeln(slotName))
    writeln
    prototype ancestors))

Animal := Object clone
Animal speak := method(
  "ambiguous animal noise" println)

Duck := Animal clone
Duck speak := method(
  "quack" println)

Duck walk := method(
  "waddle" println)

disco := Duck clone
disco ancestors
```

这段代码并不复杂。首先，我们创建一个Animal原型，并使用它来创建一个带有speak方法的Duck实例。disco的原型是Duck。ancestors方法打印对象原型的槽，然后在原型上调用ancestors。请记住，一个对象可以有多个原型，但我们不处理这种情况。为了节省篇幅，我们在打印Object原型的所有槽之前停止递归。使用io animals.io运行它：

以下是输出：

Slots of Duck
- speak
- walk
- type

Slots of Animal
- speak
- type

这并不意外。每个对象都有一个原型，而这些原型本身是带有槽的对象。在Io中，处理反射分为两部分。在邮局示例中，你看到了消息反射。对象反射意味着处理对象及其上的槽。任何地方都不涉及类。

## 第2天我们学到了什么

如果你一直跟进，第2天应该算是某种突破日。你应该已经掌握足够的Io知识，在文档的少量支持下完成基本任务。你知道如何做决策、定义方法、使用数据结构和使用基本控制结构。在这些练习中，我们将对Io进行全面测试。要彻底熟悉Io。当我们进入将Io推向元编程和并发领域的问题时，你真的希望已经掌握基础知识。

## 第2天自学

做：

- 1. 斐波那契数列以两个1开头。每个后续数字是前两个数字之和：1, 1, 2, 3, 5, 8, 13, 21，依此类推。编写一个程序来查找第n个斐波那契数。fib(1)是1，fib(4)是3。作为奖励，使用递归和循环解决这个问题。

- 2. 你会如何更改/，使其在分母为零时返回0？

- 3. 编写一个程序，将二维数组中的所有数字相加。

- 4. 向列表添加一个名为myAverage的槽，用于计算列表中所有数字的平均值。如果列表中没有数字会发生什么？（奖励：如果列表中的任何项不是数字，则引发Io异常。）

- 5. 为二维列表编写一个原型。dim(x, y)方法应分配一个包含y个列表的列表，每个列表长度为x元素。set(x, y, value)应设置一个值，get(x, y)应返回该值。

- 6. 奖励：编写一个转置方法，使得在原始列表上(new_matrix get(y, x)) == matrix get(x, y)。

- 7. 将矩阵写入文件，并从文件读取矩阵。

- 8. 编写一个程序，给你十次机会猜测1到100之间的随机数。如果愿意，在第一次猜测后给出"更热"或"更冷"的提示。

## 3.4 第3天：游行及其他奇怪的地方

我最初几天使用Io感到沮丧，但几周后，我发现自己像个小女孩一样咯咯笑，因为这门语言会带我去意想不到的地方。这就像费里斯出现在新闻、棒球场、游行中——出现在你意想不到的每个地方。最终，我从Io中得到了我所想要的一切，那就是一门改变我思维方式的语言。

### 领域特定语言

几乎所有深入参与Io的人都欣赏Io在DSL领域赋予你的能力。Io的核心提交者之一Jeremy Tregunna告诉我，有人在Io中实现了一个C语言子集，只用了大约40行代码！由于这个例子对于我们来说有点太深奥了，这里是Jeremy的另一个杰作。这个实现了一个API，为电话号码提供了有趣的语法。

假设你想以这种形式表示电话号码：

```
{
 "Bob Smith": "5195551212",
 "Mary Walsh": "4162223434"
}
```

管理这样的列表有很多方法。想到的两种方法是解析列表或解释它。解析意味着你会编写一个程序来识别语法的各种元素，然后你可以将代码放在Io理解的结构中。那是另一天的另一个问题。将该代码作为Io哈希来解释会有趣得多。为此，你将不得不修改Io。完成后，Io将接受此列表作为构建哈希的有效语法！

以下是Jeremy解决该问题的方法，Chris Kappler提供了协助，他将此示例更新到了Io的当前版本：

```
Download io/phonebook.io
OperatorTable addAssignOperator(":=", "atPutNumber")
curlyBrackets := method(
  r := Map clone
  call messageArguments foreach(arg,
    r doMessage(arg)
  )
  r
)
Map atPutNumber := method(
  self atPut(
    call evalArgAt(0) asMutable removePrefix("\"") removeSuffix("\""),
    call evalArgAt(1))
)
s := File with("phonebook.txt") openForReading contents
phoneNumbers := doString(s)
phoneNumbers keys println
phoneNumbers values println
```

这段代码比你迄今看到的任何东西都稍微复杂一些，但你了解基本构建块。让我们来拆解它：

```
OperatorTable addAssignOperator(":=", "atPutNumber")
```

第一行向Io的赋值运算符表添加一个运算符。每当遇到:时，Io会将其解析为atPutNumber，理解第一个参数是名称（因此是字符串），第二个是值。因此，key : value将被解析为atPutNumber("key", value)。继续：

```
curlyBrackets := method(
  r := Map clone
  call messageArguments foreach(arg,
    r doMessage(arg)
  )
  r
)
```

解析器在每次遇到花括号([])时都会调用curlyBrackets方法。在此方法中，我们创建一个空映射。然后，我们为每个参数执行call messageArguments foreach(arg, r doMessage(arg))。这是一行非常密集的代码！让我们来拆解它。

从左到右，我们获取call消息，即花括号之间的代码部分。然后，我们使用forEach遍历列表中的每个电话号码。对于每个电话姓名和电话号码，我们执行r doMessage(arg)。例如，第一个电话号码将作为r "Bob Smith": "5195551212"执行。由于:在我们的运算符表中是atPutNumber，

我们将执行r atPutNumber("Bob Smith", "5195551212")。这带来了以下内容：

```
Map atPutNumber := method(
  self atPut(
    call evalArgAt(0) asMutable removePrefix("\"") removeSuffix("\""),
    call evalArgAt(1)
  )
)
```

请记住，key:value将解析为atPutNumber("key", value)。在我们的例子中，键已经是字符串，因此我们去掉首尾引号。你可以看到，atPutNumber只是在目标范围（即self）上调用atPut，去掉第一个参数的引号。由于消息是不可变的，要去掉引号，我们必须将消息转换为可变值才能工作。

你可以这样使用代码：

```
s := File with("phonebook.txt") openForReading contents
phoneNumbers := doString(s)
phoneNumbers keys println
phoneNumbers values println
```

理解Io的语法微不足道。你只需要知道库中发生了什么。在此示例中，你看到了几个新库。doString消息将我们的电话簿作为代码求值，File是用于处理文件的原型，with指定文件名并返回文件对象，openForReading打开该文件并返回文件对象，contents返回该文件的内容。综合起来，这段代码将读取电话簿并将其作为代码求值。

然后，花括号定义一个映射。映射中的每一行"string1": "string2"都会执行map atPut("string1", "string2")，最终我们得到一个电话号码哈希。因此，在Io中，由于你可以重新定义从运算符到构成语言的符号的任何东西，你可以随心所欲地构建DSL。

因此，你现在可以开始看到如何更改Io的语法。你将如何动态更改语言的行为？这是下一节的主题。

## Io的method_missing

让我们回顾控制流。给定消息发生什么的行为都内置于Object中。当你向对象发送消息时，它将执行以下操作：

- 1. 从内到外计算参数。这些只是消息。
- 2. 获取消息的名称、目标和发送者。

