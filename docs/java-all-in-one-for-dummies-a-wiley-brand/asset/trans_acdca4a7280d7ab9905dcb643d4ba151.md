

![](img/a7a3ea72276c112c1453bb006c12f3e8_58_0.png)

图 3-2: 在 TextPad 中编辑 Java 文件。

以下段落介绍了 TextPad 用于处理 Java 文件的一些最值得注意的功能：

- 从图 3-2 你可能看不出来，但 TextPad 使用不同颜色来指示程序中每个单词或符号的功能。括号为红色，以便你能快速发现它们并确保配对正确。关键字为蓝色。注释和字符串字面量为绿色。其他文本（如变量名和方法名）为黑色。
- 每当你输入一个左括号时，TextPad 会自动缩进，并在你输入右括号时恢复到之前的缩进。此功能使保持代码对齐变得轻松。
- 行号显示在编辑窗口的左侧边缘。你可以通过选择 View->Line Numbers 来打开或关闭这些行号。
- 要转到特定行，请按 Ctrl+G 打开“转到”对话框。确保在“转到什么”框中选择了“行”，在文本框中输入行号，然后单击确定。

## 使用工作区

在 TextPad 中，_工作区_ 是你一起处理的一组文件。工作区对于涉及多个文件的项目很有用。当你打开一个工作区时，TextPad 会打开工作区中的所有文件。

要创建工作区，首先打开所有要包含在工作区中的文件。然后选择 File:Workspace:Save As，在“另存为”对话框中，为工作区命名。（构成工作区的文件保存在带有 .jws 扩展名的单个文件中。）

要打开工作区，请选择 File:Workspace:Open 以显示“打开”对话框，选择你之前保存的工作区文件，然后单击打开。或者，你可以从 File:Workspace 子菜单底部的最近使用的工作区列表中选择工作区。

要配置 TextPad 在每次启动 TextPad 时自动打开最近使用的工作区，请选择 Configure:Preferences 打开“首选项”对话框，单击对话框左侧树中的 General，选择“启动时重新加载上一个工作区”复选框，然后单击确定以关闭对话框。

- 如果打开了多个文件，可以使用文档选择器（TextPad 窗口左侧的窗格，请参阅图 3-2）在文件之间切换。如果文档选择器不可见，请选择 View:Document Selector 将其调出。
- 在两个（或多个）文件之间切换的另一种方法是选择 View:Document Tabs。选项卡出现在文档窗口底部，你可以单击这些选项卡来切换文档。
- 方便的“匹配括号”功能可让你配对括号、花括号和圆括号。要使用此功能，请将插入点移动到括号、花括号或圆括号处，然后按 Ctrl+M。TextPad 会查找匹配的元素。
- 要搜索文本，请按 F5。在“查找”对话框中，输入要查找的文本，然后单击确定。要重复搜索，请按 Ctrl+F。
- 要替换文本，请按 F8。

## 编译程序

要在 TextPad 中编译 Java 程序，请选择 Tools:Compile Java 或使用键盘快捷键 Ctrl+1。javac 命令编译程序，编译器输出显示在 TextPad 窗口的工具结果窗格中。如果程序编译成功，消息“工具已成功完成”将出现在工具结果窗格中。如果编译器发现程序有问题，将显示一条或多条错误消息，如图 3-3 所示。

![](img/a7a3ea72276c112c1453bb006c12f3e8_60_0.png)

图 3-3: Java 编译器显示的错误消息。

在此示例中，显示了八条编译器错误消息：

```
javac 1.8.0-ea
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:5:
error: unclosed string literal
public static void main(String[] args)
^
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:5:
error: ';' expected
public static void main(String[] args)
^
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:8:
error: illegal start of expression
public static void printHello(String greetee)
^
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:8:
error: ';' expected
public static void printHello(String greetee)
^
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:8:
error: illegal start of expression
public static void printHello(String greetee)
^
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:8:
error: ';' expected
public static void printHello(String greetee)
^
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.java:8:
error: ';' expected
public static void printHello(String greetee)
C:\Users\Doug\Documents\Java 4E\Manuscript\Apps\Book I\Chapter 3\HelloApp.
java:12: error: reached end of file while parsing
]
8 errors

Tool completed with exit code 1
```

如果你双击每条错误消息的第一行，TextPad 会带你到发生错误的位置。例如，如果你双击带有未闭合字符串字面量消息的行，你会被带到第 5 行，插入点定位在编译器发现错误的位置。然后你可以更正错误并重新编译程序。

通常，单个错误可能导致显示多条错误消息，如图 3-3 所示。错误是在第 5 行单词 Hello 后面漏掉了一个右引号。这一个错误导致了所有八条错误消息！

## 运行 Java 程序

在没有错误的情况下编译 Java 程序后，可以通过选择 Tools->Run Java Application 或按 Ctrl+2 来运行它。将打开一个命令窗口，程序在其中运行。图 3-4 显示 HelloApp 程序在 TextPad 窗口上方的单独窗口中运行。

![](img/a7a3ea72276c112c1453bb006c12f3e8_61_0.png)

图 3-4: 运行程序。

当程序结束时，消息“按任意键继续”将出现在命令窗口中。当你按下一个键时，窗口关闭，TextPad 重新启动。

如果你想知道，TextPad 实际上是通过创建和运行批处理文件（包含运行程序所需命令的短文本文件）来运行你的程序的。此批处理文件被赋予一个晦涩的名称，例如 tp02a1c.BAT。以下是为 HelloApp 程序生成的批处理文件：

```
@ECHO OFF
C:
CD "C:\Users\Doug\Documents\Java 3E\Applications\Book I\Chapter 3"
"C:\Program Files\Java\jdk1.6.0_01\bin\java.exe" HelloApp
PAUSE
```

以下是这些命令的详细说明：

- 第一个命令告诉 MS-DOS 在批处理文件执行时不要在命令窗口中显示命令。
- 接下来的两个命令切换到包含 Java 程序的驱动器和目录。
- 接下来，调用 java.exe 程序来运行 HelloApp 类。
- 最后，执行 PAUSE 命令。该命令在程序结束时显示“按任意键继续”消息。

## 运行小程序

你也可以直接从 TextPad 运行小程序。首先，编译程序。然后，如果程序没有错误，请选择 Tools->Run Java Applet 或按 Ctrl+F3。将出现一个命令窗口，Java 小程序查看器启动。此查看器在单独窗口中运行小程序，无需 Web 浏览器。图 3-5 显示小程序在运行。（你将在 Book VII, Chapter 1 中了解如何编写此小程序的代码。）

当你退出小程序时，小程序查看器窗口和 DOS 命令窗口关闭，你将返回到 TextPad。

![](img/a7a3ea72276c112c1453bb006c12f3e8_63_0.png)

图 3-5: 运行小程序。

## Book II

## 编程基础

![](img/a7a3ea72276c112c1453bb006c12f3e8_64_0.png)

![](img/a7a3ea72276c112c1453bb006c12f3e8_64_1.png)

你可以在 www.dummies.com/extras/javaaio 找到一个有趣的编程挑战，该挑战需要使用本小书中涵盖的许多编程技术。挑战是创建一个玩简单井字棋游戏的程序。

