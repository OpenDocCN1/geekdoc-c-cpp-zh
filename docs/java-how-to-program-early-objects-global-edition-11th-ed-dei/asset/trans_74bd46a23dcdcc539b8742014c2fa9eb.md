

```java
// Fig. 25.1: Welcome1.java
// Text-printing program.

public class Welcome1 {
   // main method begins execution of Java application
   public static void main(String[] args) {
      System.out.println("Welcome to Java Programming!");
   } // end method main
} // end class Welcome1
```

欢迎来到 Java 编程！

图 25.1 文本打印程序。

在 JShell 中，您可以执行第 7 行的语句，而无需创建 Welcome1 类及其 main 方法的所有基础结构：

```java
jshell> System.out.println("Welcome to Java Programming!")
Welcome to Java Programming!
jshell>
```

在这种情况下，JShell 会在初始 jshell> 提示符和您输入的语句下方显示代码段的命令行输出。按照我们的惯例，我们以粗体显示用户输入。请注意，我们没有输入前一条语句的分号 (;)。JShell 仅添加终止分号。如果语句的结束不是行的结束——例如，语句位于大括号 ({ 和 }) 内——则需要添加分号。另外，如果一行中有多条语句，则需要在语句之间加分号，但最后一条语句后不需要。

第二个 jshell> 提示符前的空行是由方法 println 显示的换行符以及 JShell 在每个 jshell> 提示符前始终显示的换行符共同造成的。使用 print 而不是 println 可以消除空行：

```java
jshell> System.out.print("Welcome to Java Programming!")
Welcome to Java Programming!jshell>
```

JShell 会跟踪您输入的所有内容，这对于重新执行先前的语句以及修改语句以更新其执行的任务非常有用。

### 25.3.3 显式声明变量

典型 Java 源代码文件中几乎可以声明的任何内容，也都可以在 JShell 中声明（第 25.14 节讨论了您无法使用的一些功能）。例如，您可以按如下方式显式声明变量：

```java
jshell> int number1
number1 ==> 0
jshell>
```

- 2. 不要求分号是 JShell 为便于交互式使用而重新诠释标准 Java 的一个示例。我们将在本章中讨论其中的几个，并在第 25.14 节中加以总结。

当您输入变量声明时，JShell 会显示变量名（在此例中为 number1），后跟 =>（意为“具有值”）和变量的初始值（0）。如果您未显式指定初始值，则变量将初始化为其类型的默认值——在此例中，int 变量的默认值为 0。

变量可以在声明时初始化——让我们重新声明 number1：

```java
jshell> int number1 = 30
number1 ==> 30
```

jshell>

JShell 显示

```java
number1 ==> 30
```

以指示 number1 现在具有值 30。当您在当前 JShell 会话中声明与另一个变量同名的新变量时，JShell 会用新声明替换第一个声明。” 由于 number1 已经声明过，我们也可以直接为 number1 赋值，如下所示：

```java
jshell> number1 = 45
number1 ==> 45
jshell>
```

### JShell 中的编译错误

在 JShell 中使用变量之前必须先声明变量。以下 int 变量 sum 的声明尝试使用名为 number2 的变量，但我们尚未声明该变量，因此 JShell 报告编译错误，指示编译器未找到名为 number2 的变量：

```java
jshell> int sum = number1 + number2
|  Error:
|  cannot find symbol
|  symbol:   variable number2
|  int sum = number1 + number2;
|  ^-----^
```

错误消息使用 ^-----^ 符号来突出显示语句中的错误。先前声明的变量 number1 不会报告错误。由于此代码段存在编译错误，因此无效。不过，JShell 仍会将该代码段作为 JShell 会话历史记录的一部分予以保留，历史记录包括您输入的有效代码段、无效代码段和命令。如您很快将看到，您可以调用此无效代码段并稍后再次执行。JShell 的 /history 命令显示当前会话的历史记录——即您输入的所有内容：

- 3. 重新定义现有变量是 JShell 为交互式使用而重新诠释标准 Java 的另一个示例。此行为与 Java 编译器处理现有变量的新声明的方式不同——这种“重复声明”会生成编译错误。

```java
jshell> /history
System.out.println("Welcome to Java Programming!")
System.out.print("Welcome to Java Programming!")
int number1
int number1 = 45
number1 = 45
int sum = number1 + number2
/history
jshell>
```

### 修复错误

JShell 使修复先前的错误并重新执行代码段变得容易。让我们先声明值为 72 的 number2 来修复前面的错误：

```java
jshell> int number2 = 72
number2 ==> 72
jshell>
```

后续代码段现在可以使用 number2——稍后，您将重新执行使用 number1 + number2 声明并初始化 sum 的代码段。

### 调用并重新执行先前的代码段

既然 number1 和 number2 都已声明，我们现在可以声明 int 变量 sum。您可以使用上下箭头键在之前输入的代码段和 JShell 命令之间向前和向后导航。与其重新输入 sum 的声明，不如按三次上箭头键来调用您之前输入的声明。JShell 会按逆序调用您的先前输入——您输入的最后一行文本会被首先调用。因此，第一次按上箭头键时，jshell> 提示符处会出现以下内容：

```java
jshell> int number2 = 72
```

第二次按上箭头键时，/history 命令会出现：

```java
jshell> /history
```

第三次按上箭头键时，sum 的先前声明会出现：

```java
jshell> int sum = number1 + number2
```

现在您可以按 Enter 键重新执行声明并初始化 sum 的代码段：

```java
jshell> int sum = number1 + number2
sum ==> 117
jshell>
```

JShell 将 number1（45）和 number2（72）的值相加，将结果存储在新的 sum 变量中，然后显示 sum 的值（117）。

### 25.3.4 列出并执行先前的代码段

您可以使用 JShell 的 /list 命令查看所有先前有效 Java 代码段的列表——JShell 会按您输入的顺序显示代码段：

```java
jshell> /list
   1 : System.out.println("Welcome to Java Programming!")
   2 : System.out.print("Welcome to Java Programming!")
   3 : int number1 = 30;
   5 : number1 = 45;
   6 : int number2 = 72;
   7 : int sum = number1 + number2;
jshell>
```

每个有效代码段都由一个顺序代码段 ID 标识。上述 ID 3 的代码段缺失，是因为我们用 ID 4 的代码段替换了原始代码段 `int number1`。请注意，/list 可能不会显示 /history 所显示的所有内容。如您所记得，如果省略终止分号，JShell 会在幕后为您插入它。当您输入 /list 时，只有声明（代码段 4、6 和 7）实际显示了 JShell 插入的分号。

上述代码段 1 只是一个表达式。如果我们在其后加上终止分号，它就成为一个表达式语句。

### 按 ID 编号执行代码段

您可以通过键入 /id 来执行任何先前的代码段，其中 id 是代码段的 ID。例如，当您输入 /1 时：

```java
jshell> /1
System.out.println("Welcome to Java Programming!")
Welcome to Java Programming!
jshell>
```

JShell 会显示我们输入的第一个代码段，执行它并显示结果。4 您可以使用 /! 重新执行最后输入的代码段（无论其是否有效）：

```java
jshell> /!
System.out.println("Welcome to Java Programming!")
Welcome to Java Programming!
jshell>
```

JShell 会为您执行的每个有效代码段分配一个 ID，因此即使 `System.out.println("Welcome to Java Programming!")` 已作为代码段 1 存在于此会话中，JShell 也会创建一个带有下一个顺序 ID 的新代码段（在此例中，最后两个代码段的 ID 为 8 和 9）。执行 /1 命令显示代码段 1、8 和 9 相同：

