

当你按下 Enter 键时，JShell 会计算新的代码片段，并将值存储在指定的变量中。

## 25.5.6 保存和打开代码片段文件

你可以将会话中的所有有效代码片段保存到一个文件中，然后根据需要将其加载到 JShell 会话中。要仅保存有效片段，请使用 /save 命令，如下所示：

```
/save filename
```

默认情况下，文件将在启动 JShell 的文件夹中创建。要将文件存储在不同位置，请指定文件的完整路径。

保存代码片段后，可以使用 /open 命令重新加载它们：

```
/open filename
```

该命令将执行文件中的每个代码片段。

## 使用 /open 加载 Java 源代码文件

你也可以使用 /open 打开现有的 Java 源代码文件。例如，假设你想尝试图 3.1 中的类 Account（如你在第 25.5.1 节中所做的那样）。与其将其代码输入到 JShell 中，不如从源文件 Account.java 加载该类以节省时间。在命令窗口中，切换到包含 Account.java 的文件夹，执行 JShell，然后使用以下命令将类声明加载到 JShell 中：

```
/open Account.java
```

要从另一个文件夹加载文件，可以指定要打开的文件的完整路径名。在第 25.10 节中，我们将展示如何在 JShell 中使用现有的已编译类。

## 25.6 使用 JShell 自动补全进行探索

> [注意：本节可在学习第 3 章“类、对象、方法和字符串简介”并完成第 25.5 节后阅读。]

JShell 可以帮助你编写代码。当你部分输入现有类、变量或方法的名称，然后按 Tab 键时，JShell 会执行以下操作之一：

- 如果没有其他名称与你迄今输入的内容匹配，JShell 会为你输入其余的名称。
- 如果有多个名称以相同字母开头，JShell 会显示这些名称的列表，以帮助你决定接下来输入什么——然后你可以输入下一个字母并再次按 Tab 键来完成名称。
- 如果没有名称与你迄今输入的内容匹配，JShell 不会执行任何操作，并且你的操作系统的提示音会作为反馈播放。

自动补全通常是 IDE 功能，但使用 JShell 时它与 IDE 无关。

让我们先列出自上次 /reset（来自第 25.5 节）以来输入的代码片段：

```
jshell> /list
   1 : public class Account {
      private String name;
      public void setName(String name) {
         this.name = name;
      }
      public String getName() {
         return name;
      }
   }
   2 : Account account;
   3 : account = new Account()
   4 : new Account()
   5 : account.setName("Amanda")
   6 : account.getName()
   7 : System.out.println(account.getName())
   8 : String name = account.getName();
jshell>
```

### 25.6.1 自动补全标识符

迄今为止声明的唯一以小写“a”开头的变量是 account，它在代码片段 2 中声明。自动补全区分大小写，因此“a”不匹配类名 Account。如果在 jshell> 提示符下输入“a”：

```
jshell> a
```

然后按 Tab 键。JShell 会自动补全名称：

```
jshell> account
```

如果你随后输入一个点：

```
jshell> account.
```

然后按 Tab 键。JShell 不知道你想调用什么方法，因此它会显示可以出现在点右侧的所有内容列表——在此例中，即所有方法：

```
jshell> account.
equals()   getClass()   getName()   hashCode()   notify()
notifyAll() setName()   toString()   wait()
jshell> account.
```

列表后面跟着一个新的 jshell> 提示符，其中包含你迄今输入的内容。列表包括我们在类 Account（代码片段 1）中声明的方法以及所有 Java 类都有的几个方法（如在第 9 章中讨论的那样）。在方法名称列表中

- 后跟“()”的是不需要参数的方法，以及
- 后跟仅“(”的是需要至少一个参数的方法，或所谓的_重载方法_——多个同名但参数列表不同的方法（如在第 6.12 节中讨论的那样）。

假设你想使用 Account 的 setName 方法将 account 对象中存储的名称更改为 "John"。只有一个方法以 "s" 开头，因此你可以输入 s 然后按 Tab 键来自动补全 setName：

```
jshell> account.setName(
```

JShell 会自动插入方法调用的左括号。现在你可以像这样完成代码片段：

```
jshell> account.setName("John")
jshell>
```

### 25.6.2 自动补全 JShell 命令

自动补全也适用于 JShell 命令。如果你输入 / 然后按 Tab 键，JShell 会显示 JShell 命令列表：

```
jshell> /   /?
/   /help   /history   /imports   /list   /env   /exit
/help   /reload   /reset   /save   /list   /methods   /open
/vars
```

如果你随后输入 h 并按 Tab 键，JShell 只会显示以 /h 开头的命令：

```
jshell> /h
/help   /history
jshell> /h
```

最后，如果你输入 "i" 并按 Tab 键，JShell 会自动补全为 /history。同样，如果你输入 /l 然后按 Tab 键，JShell 会将命令自动补全为 /list，因为只有该命令以 /l 开头。

## 25.7 探索类的成员并查看文档

> [注意：本节可在学习第 6 章“方法：深入探讨”以及第 25 章的前面部分后阅读。]

前一节介绍了基本的自动补全功能。在使用 JShell 进行实验和探索时，你通常会在使用类之前想要了解更多关于该类的信息。在本节中，我们将向你展示如何：

- 查看方法所需的参数，以便你可以正确调用它
- 查看方法的文档
- 查看类字段的文档
- 查看类的文档，以及
- 查看给定方法的重载列表

为了演示这些功能，让我们探索类 Math。启动一个新的 JShell 会话或 /reset 当前会话。

### 25.7.1 列出类 Math 的静态成员

如在第 6 章中讨论的那样，类 Math 仅包含静态成员——用于各种数学计算的静态方法以及静态常量 PI 和 E。要查看完整列表，请输入“Math.”然后按 Tab 键：

```
jshell> Math.
E
acos(
atan2(
copySign(
exp(
floorMod(
floorMod(
incrementExact(
max(
max(
multiplyHigh(
negate(
round(
sign(
sin(
tanh(
ulp(
IEEEremainder(
addExact(
cbrt(
cos(
expm1(
fma(
log(
log1p(
min(
negativeExact(
nextAfter(
nextDown(
scalb(
sqrt(
toDegrees(
PI
asin(
ceil(
cosh(
floor(
getExponent(
hypot(
log10(
multiplyExact(
nextAfter(
nextUp(
rint(
signum(
subtractExact(
toIntExact(
abs(
atan(
class
decrementExact(
floorDiv(
hypot(
log1p(
multiplyFull(
nextDown(
nextUp(
rint(
sin(
tan(
toRadians(
```

jshell> Math.
```

如你所知，JShell 自动补全会显示可以出现在点（. ）右侧的所有内容列表。在这里，我们输入了类名和一个点（. ），因此 JShell 仅显示类的静态成员。后面没有跟任何括号的名称（E 和 PI）是类的静态变量。所有其他名称都是类的静态方法：

- 任何后跟 () 的方法名称——在此例中只有 random——不需要任何参数。
- 任何后跟仅左括号 ( 的方法名称都需要至少一个参数或是重载的。

你可以轻松查看常量 PI 和 E 的值：

```
jshell> Math.PI
$1 ==> 3.141592653589793

jshell> Math.E
$2 ==> 2.718281828459045

jshell>
```

### 25.7.2 查看方法的参数

假设你想测试 Math 的 pow 方法（在第 5.4.2 节中介绍），但你不知道它需要哪些参数。你可以输入

```
Math.pow
```

然后按 Tab 键来自动补全名称 pow：

```
jshell> Math.pow(
```

由于没有其他方法以“pow”开头，JShell 还会插入左括号以指示方法调用的开始。接下来，你可以输入 Shift + Tab 来查看方法的参数：

```
jshell> Math.pow(
double Math.pow(double a, double b)
<press shift-tab again to see javadoc>
jshell> Math.pow(
```

JShell 显示方法的返回类型、名称和完整参数列表，后面跟着包含你迄今输入内容的下一个 jshell> 提示符。如你所见，该方法需要两个 double 参数。

### 25.7.3 查看方法的文档

JShell 集成了 Java API 文档，因此你可以方便地在 JShell 中查看文档，而无需使用单独的网络浏览器。假设你想在完成代码片段之前了解更多关于 pow 的信息。你可以再次按 Shift + Tab 来查看方法的 Java 文档（称为其 javadoc）——我们删除了部分文档文本，并用垂直省略号 (...) 替换以节省空间（在你自己的 JShell 会话中尝试这些步骤以查看完整文本）：

```
jshell> Math.pow(
double Math.pow(double a, double b)
Returns the value of the first argument raised to the power of the second argument. Special cases:
* If the second argument is positive or negative zero, then the result is 1.0.
.
.
.
<press space for next page, Q to quit>
```

对于长文档，JShell 会显示部分内容，然后显示消息

```
<press space for next page, Q to quit>
```

你可以按空格键查看下一页文档。如果你按 Q（或 q）键，或者 JShell 已经显示了完整文档，则下一个 jshell> 提示符会显示你迄今输入的代码片段部分：

```
jshell> Math.pow(
```

### 25.7.4 查看 public 字段的文档

你可以使用 Shift + Tab 功能来了解更多关于类的 public 字段的信息。例如，如果你输入 Math.PI 后跟 Shift + Tab，JShell 会显示

```
jshell> Math.PI
Math.PI:double
<press shift-tab again to see javadoc>
```

