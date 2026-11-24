# R 图形用户界面编程 (Chapman & Hall／CRC The R Series)






![](img/b954c997605e3b9e63bd4fa3699aae4a_0_0.png)





















## 关于本书

统计计算中两种常见的用户界面是命令行界面（CLI）和图形用户界面（GUI）。

通常的 CLI 由一个文本控制台组成，用户在提示符处输入一系列命令，命令的输出以文本形式打印到控制台。R 控制台是 CLI 的一个示例。

GUI 是与桌面环境（如 Windows 和 Mac OS X）以及统计软件（如 JMP）交互的主要方式。

GUI 包含在窗口中，资源（如文档）由图形图标表示。

用户控件被打包到分层下拉菜单、按钮、滑块等中。

用户使用指针设备（如鼠标）操作窗口、图标和菜单。

R 语言（如同其前身 S）旨在通过命令行界面（CLI）进行交互式使用，CLI 仍然是 R 的主要界面。

然而，图形用户界面（GUI）已成为一种有效的替代方案，具体取决于任务和目标受众。

就 GUI 而言，我们看到 R 用户分为三类主要目标受众：熟悉 R 编程的人、仍在学习如何编程的人，以及对编程不感兴趣的人。

在某些平台（如 Windows 和 Mac OS X）上，R 具有图形前端，可通过文本控制台控件提供 CLI。

类似示例包括跨平台的 RStudio™ IDE、基于 Java 的 JGR 以及面向 Linux KDE 桌面的 RKWard GUI。

尽管这些界面是 GUI，但它们本质上仍然是 CLI，因为与 R 交互的主要模式是相同的。

因此，这些 GUI 主要吸引那些熟悉 R 编程的人。

另一组 GUI 针对第二组用户，即正在学习 R 语言的人。

由于该组包含许多学生，这些 GUI 通常设计为除了 R 之外还教授一般统计概念。

界面中通常存在 CLI 组件，但被周围的 GUI 淡化，这类似于自行车上的辅助轮。

这种 GUI 的示例是 R Commander，它为 R 的广泛功能提供菜单和对话框驱动的界面，并提供插件支持以扩展功能。

第三组用户（即仅为特定任务需要 R 且不希望学习该语言的人）由任务特定的 GUI 针对。

这些界面通常不包含命令行，因为任务范围有限，不需要命令行。

如果任务特定的 GUI 特别适合某项任务，它甚至可能吸引有经验的用户。

R 中有许多任务特定的 GUI 示例。

许多 GUI 协助探索性数据分析，包括 `explorase`、`lmmGUI`、`playwith`、`latticist` 和 `Rattle`。

其他 GUI 旨在教授统计学，例如 `teachingDemos` 和 `mosaicManip`。

有一些工具可以自动生成调用特定 R 函数的 GUI，例如 `fgui` 包和 `svDialogs` 包中的 `guiDlgFunction`。

所有这些示例都在本书范围内。

我们旨在表明，对于许多目的，为工作添加图形界面并不十分复杂或耗时。

本书不试图涵盖需要了解另一种编程语言的 GUI 开发，尽管存在几个此类项目。

一个示例是通过 `rJava`（R 和 Java 之间的本机接口）编程 Java/Swing GUI。

还可以使用 XML 和 JavaScript 的混合体扩展 `Rcmdr` GUI，`biocpep` 包支持 Java 扩展。

我们的重点相反，是使用 R 语言编程 GUI。

本文的大部分内容介绍了用于在 R 中编写 GUI 的四个不同包。

首先介绍 `gWidgets` 包。

它提供了一个通用编程接口，覆盖多个实现低级 GUI 工具包本机接口的 R 包。

`gWidgets` 接口比本机工具包简单得多——功能也较弱——因此对于不想花太多时间完善 GUI 的程序员很有用。

还有几个其他包为工具包（如 `rpanel` 或 `svDialogs`）提供高级 R 接口，但我们专注于 `gWidgets`，因为它是最通用的。

接下来的三个部分介绍 `gWidgets` 构建所基于的本机接口。

它们提供了对底层工具包更完整、更直接的控制，因此非常适合开发需要特殊功能或性能特征的 GUI。

其中第一个是 `RGtk2` 包，它在 R 和跨平台 GTK+ 库之间提供链接。

GTK+ 成熟、功能丰富，并被多个广泛使用的项目所采用。

另一个成熟且功能丰富的工具包是 Qt，来自 Nokia 的开源 C++ 库。

R 包 `qtbase` 从 R 到 Qt 提供本机接口。

由于 Qt 是用 C++ 实现的，它围绕创建扩展 Qt 类的类的能力进行设计。

`qtbase` 在 R 内部支持此功能，尽管这些面向对象概念对许多 R 用户可能不熟悉。

最后，我们讨论 tcltk 包，它与 Tk 库进行接口。

尽管不如 GTK+ 或 Qt 现代，但这些库随 Windows 二进制文件预安装，从而避免了普通最终用户的任何安装问题。

Tk 的绑定是最早出现在 R 上的绑定，上述大多数 GUI 项目（尤其是 Rcmdr）都使用此工具包。

这四个主要部分之前有一章关于 GUI 的介绍章节。

本文的撰写基于这样一种信念：通过研究示例可以学到很多东西。

主要文本中穿插着示例，还有简单但相当完整的应用程序的独立演示。

本文范围仅限于统计学家最感兴趣的功能，旨在为在 R 中实现的功能提供实用界面。

因此，不会涵盖工具包的每个角落。

对于 tcltk、RGtk2 和 qtbase 包，底层工具包有文档齐全的 API。

包 ProgGUIinR 随附于本文。

它包含所有示例的完整代码。

为了节省空间，文本中的一些示例未显示代码。

该包提供函数 browseWidgetsFiles、browseRGtk2Files、browseQtFiles 和 browseTclTkFiles，用于浏览各章节的示例。

作者谨感谢以下人士对本书草稿版本提出的有益意见：Richie Cotton、Erich Neuwirth、Jason Crowley 和 Tengfei Yin。

## 图形用户界面基础

### 1.1 R 中的简单 GUI

我们从一个示例开始，展示如何使用 R 的标准图形设备作为与计算机进行“井字游戏”的画布（图 1.1）。

虽然此示例与统计学无关，但它以一种熟悉的方式说明了在 R 中开发 GUI 时涉及的一些问题。

一般来说，GUI 提供了查看和控制某些底层数据结构的手段。

在此示例中，数据仅由保存游戏状态的信息组成，此处定义在全局变量 board 中。

```
board <- matrix(rep(0,9), nrow=3)
```

GUI 包含一个或多个视图，每个视图以特定方式显示数据。

在我们的例子中，视图是我们通过 R 图形设备显示的游戏板。

layout_board 函数为此视图创建画布：

```
layout_board <- function() {
  plot.new()
  plot.window(xlim=c(1,4), ylim=c(1,4))
  abline(v=2:3); abline(h=2:3)
  mtext("Tic Tac Toe", "Click a square.")
}
```

此示例使用单个视图；更复杂的 GUI 将包含多个协调的交互式视图。

GUI 的布局应帮助用户导航界面，是可用性的重要因素。

在此示例中，我们受益于对棋盘游戏的普遍熟悉。

用户通常通过鼠标或键盘向 GUI 发送输入。

底层工具包允许程序员分配在发生特定事件（例如用户交互）时调用的函数。

通常，工具包会发出某个操作已发生的信号，然后调用程序员分配的回调或事件处理程序。

每个工具包



![](img/b954c997605e3b9e63bd4fa3699aae4a_17_0.png)

图 1.1: 使用图形设备进行井字棋游戏。

has a different implementation. For our game, we will use the locator function built into the base R graphics system:

具有不同的实现。对于我们的游戏，我们将使用基础 R 图形系统中内置的 locator 函数：

```
do.play <- function() {
  iloc <- locator(n=1, type="n")
  click_handler(iloc)
}
```

The locator function responds to mouse clicks. We specify how many mouse clicks to gather and the control of the program is suspended until the user clicks the sufficient number of times (or somehow interrupts the loop). A GUI that enters a mode in which the flow of a program is blocked and waiting for user input is known as a modal GUI. This design is common for simple dialogs that require immediate user attention, although in general a GUI will listen asynchronously for user input.

locator 函数响应鼠标单击。我们指定要收集的鼠标单击次数，程序控制权将被挂起，直到用户单击足够次数（或以某种方式中断循环）。进入一种程序流程被阻塞并等待用户输入的模式的 GUI，称为模态 GUI。这种设计常用于需要立即用户关注的简单对话框，尽管一般来说，GUI 会异步监听用户输入。

In the above function do.play, click_handler is an event handler. Its job is to process the output of the locator function, checking first to see if the user terminated locator using the keyboard. If not, it proceeds to draw the move and then, if necessary, the computer move. Afterwards, play is repeated until there is a winner or a cat's game.

在上面的 do.play 函数中，click_handler 是一个事件处理程序。它的工作是处理 locator 函数的输出，首先检查用户是否使用键盘终止了 locator。如果没有，它将继续绘制移动，然后（如有必要）绘制计算机移动。之后，游戏重复进行，直到出现胜负或平局。

```
click_handler <- function(iloc) {
  if(is.null(iloc))
    stop("Game terminated early")
  move <- floor(unlist(iloc))
  draw.move(move, "x")
  board[3*(move[2]-1) + move[1]] <- -1
  if(!is.finished())
    do.computer.move()
  if(is.finished()) {
    do.play()
  }
}
```

The use of <<- in the handler illustrates a typical issue in GUI design in R. User input changes the state of the application through callback functions. These callbacks need to modify variables in some shared scope, which may be application-wide or specific to a component. The lexical scoping rules of R, i.e., nesting of closures, has proven to be a useful strategy for managing GUI state. In the above case, we simply modify the global environment, which encloses `click_handler`. When this is inconvenient, direct manipulation of environment objects is sometimes a feasible option. If the scale of the GUI demands more formal mechanisms, we recommend the reference class framework from the methods package.

处理程序中使用 <<- 说明了 R 中 GUI 设计的一个典型问题。用户输入通过回调函数更改应用程序的状态。这些回调需要修改某些共享作用域中的变量，这些作用域可能是应用程序范围的，也可能是特定于某个组件的。R 的词法作用域规则，即闭包的嵌套，已被证明是管理 GUI 状态的有用策略。在上面的例子中，我们只是修改了全局环境，该环境包围 `click_handler`。当这不方便时，直接操作环境对象有时是一个可行的选择。如果 GUI 的规模需要更正式的机制，我们推荐来自 methods 包的引用类框架。

Validation of user input is an important task for a GUI. In the above example, the `click_handler` function checks to see if the user terminated the game early and issues a message.

验证用户输入是 GUI 的一项重要任务。在上面的示例中，`click_handler` 函数检查用户是否提前终止了游戏并发出一条消息。

At this point, we have a data model, a view of the model, and the logic that connects the two, but we still need to implement some of the functions to tie it together.

此时，我们有了数据模型、模型的视图以及连接两者的逻辑，但我们仍需要实现一些函数来将它们连接起来。

This next function draws either an “x” or an “o.” It does so using the lines function. The z argument contains the coordinates of the square to draw.

下一个函数绘制“x”或“o”。它使用 lines 函数来实现。z 参数包含要绘制的方格的坐标。

```
draw.move <- function(z,type="x") {
i <- max(1,min(3,z[1])); j <- max(1,min(3,z[2]))
if(type == "x") {
lines(i + c(.1,.9),j + c(.1,.9))
lines(i + c(.1,.9),j + c(.9,.1))
} else {
theta <- seq(0,2*pi,length=100)
lines(i + 1/2 + .4*cos(theta), j + 1/2 + .4*sin(theta))
}
}
```

We could use text to place a text “x” or “o,” but this may not scale well if the GUI is resized. Most GUI layouts allow for dynamic resizing. This is necessary to handle the variety of data a GUI will display. Even the labels, which one generally considers static, will display different text depending on the language (as long as translations are available).

我们可以使用 text 来放置文本“x”或“o”，但如果 GUI 调整大小，这可能无法很好地缩放。大多数 GUI 布局允许动态调整大小。这是处理 GUI 将显示的各种数据所必需的。即使是通常被认为是静态的标签，也会根据语言显示不同的文本（只要有可用的翻译）。

This function is used to test whether a game is finished:

此函数用于测试游戏是否结束：

```
is.finished <- function() {
(any(abs(rowSums(board)) == 3) ||
any (abs(colSums(board)) == 3) ||
abs (sum(diag(board))) == 3 ||
abs(sum(diag(apply(board, 2, rev)))) == 3)
}
```

The matrix n allows us to check easily all the possible ways to get three in a row.

矩阵 n 使我们可以轻松检查所有可能的三连线方式。

This function picks a move for the computer:

此函数为计算机选择一个移动：

```
do_computer_move <- function() {
  new_move <- sample(which(board == 0),1) # random !
  board[new_move] <<- -1
  z <- c((new_move-1) %% 3, (new_move-1) %/% 3) + 1
  draw.move(z,"o")
}
```

The move is converted into coordinates using %% to get the remainder and %/% to get the quotient when dividing an integer by an integer. This function just chooses at random from the leftover positions; we leave implementing a better strategy for the interested reader.

移动使用 %% 获取余数和 %/% 获取商来转换为坐标（当整数除以整数时）。此函数仅从剩余位置中随机选择；我们将实现更好的策略留给感兴趣的读者。

Finally, we implement the main entry point for our GUI:

最后，我们实现 GUI 的主入口点：

```
play_game <- function() {
  board <<- matrix(rep(0,9) , nrow=3)
  layout_board()
  do.play()
  mtext("All done\n",1)
}
```

When the game is launched, we first lay out the board and then call do.play(). When do.play returns, a message is written on the screen.

启动游戏时，我们先布置棋盘，然后调用 do.play()。当 do.play 返回时，一条消息会写在屏幕上。

This example adheres to the model-view-controller design pattern that is implemented by virtually every complex GUI. We will encounter this pattern throughout this book, although it is not always explicit.

此示例遵循几乎每个复杂 GUI 都实现的模型-视图-控制器设计模式。在本书中我们将多次遇到这种模式，尽管它并不总是显式的。

For many GUIs there is a necessary trade-off between usability and complexity. As with any software, there is always the temptation to add features continuously without regard for the long-term cost. In this case, there are many obvious improvements: implementing a better artificial intelligence, drawing a line connecting three in a row when there is a win, indicating who won, etc. Adding a feature increases the functionality, at the cost of increased complexity and burden on the user.

对于许多 GUI，可用性和复杂性之间存在必要的权衡。与任何软件一样，总有不断添加功能而不考虑长期成本的诱惑。在这种情况下，有许多明显的改进：实现更好的人工智能，在获胜时绘制一条连接三连线的线，指示谁赢了等等。添加功能会增加功能，代价是增加复杂性和用户负担。

### 1.2 GUI 设计原则

The most prevalent pattern of user interface design is denoted WIMP, which stands for Window, Icon, Menu, and Pointer. The WIMP approach was developed at Xerox PARC in the 1970's and later popularized by the Apple Macintosh in 1984. This is particularly evident in the separation of the window from the menu bar on the Mac desktop. Other graphical operating systems, such as Microsoft Windows, later adapted the WIMP paradigm, and libraries of reusable GUI components emerged to support development of applications in such environments. Thus, GUI development in R adheres to the WIMP approach.

用户界面设计最普遍的模式称为 WIMP，代表窗口（Window）、图标（Icon）、菜单（Menu）和指针（Pointer）。WIMP 方法在 20 世纪 70 年代于施乐 PARC 开发，后来由 Apple Macintosh 在 1984 年推广。这在 Mac 桌面上窗口与菜单栏的分离中尤为明显。其他图形操作系统，如 Microsoft Windows，后来采用了 WIMP 范式，并出现了可重用 GUI 组件库，以支持在该类环境中开发应用程序。因此，R 中的 GUI 开发遵循 WIMP 方法。

The primary WIMP component from our perspective is the window. A typical interface design consists of a top-level window referred to as the document window that shows the current state of a “document,” whatever that is taken to be. In R it could be a data frame, a command line, a function editor, a graphic or an arbitrarily complex form containing an assortment of such elements.

从我们的角度来看，主要的 WIMP 组件是窗口。典型的界面设计由一个顶级窗口组成，称为文档窗口，它显示“文档”的当前状态，无论“文档”被定义为什么。在 R 中，它可以是数据框、命令行、函数编辑器、图形或包含此类元素集合的任意复杂表单。

Abstractly, WIMP is a command language, in which the user executes commands, often called actions, on a document by interacting with graphical controls. Every control in a window belongs to some abstract menu. Two common ways of organizing controls into menus are the menu bar and toolbar.

抽象地说，WIMP 是一种命令语言，用户通过与图形控件交互，在文档上执行命令（通常称为操作）。窗口中的每个控件都属于某个抽象菜单。将控件组织成菜单的两种常见方式是菜单栏和工具栏。

The parameters of an action call, if any, are controlled in sub-windows. These sub-windows are termed application windows by Apple[8], but we prefer the term dialogs, or dialog boxes. These terms may also refer to smaller sub-windows that are used for alerts or confirmation. The program often needs to wait for user input before continuing with an action, in which case the window is modal. We refer to these as modal dialog boxes.

操作调用的参数（如果有）在子窗口中控制。这些子窗口被 Apple[8] 称为应用程序窗口，但我们更喜欢使用对话框或对话框框这些术语。这些术语也可能指用于警报或确认的较小子窗口。程序通常需要在继续执行操作之前等待用户输入，在这种情况下窗口是模态的。我们将这些称为模态对话框。

Each window or dialog typically consists of numerous controls laid out in some manner to facilitate the user interaction. Each window and control is a type of widget, the basic element of a GUI. Every GUI is constituted by its widgets. Not all widgets are directly visible by the user; for example, many GUI frameworks employ invisible widgets to lay out the other widgets in a window.

每个窗口或对话框通常由以某种方式布置的众多控件组成，以便于用户交互。每个窗口和控件都是一种小部件，即 GUI 的基本元素。每个 GUI 都由其小部件构成。并非所有小部件都直接对用户可见；例如，许多 GUI 框架使用不可见的小部件来布置窗口中的其他小部件。

There is a wide variety of available widget types, and widgets may be combined in an infinite number of ways. Thus, there are often numerous means to achieve the same goals. For example, Figures 1.2 and 1.3 show three dialogs, representing typical dialogs from the three main operating systems, that perform the same task – collecting arguments from the user to customize the printing of a document. Although all were designed to do the same thing, there are many differences in implementation.

可用的小部件类型多种多样，小部件可以以无数种方式组合。因此，通常有多种方法来实现相同的目标。例如，图 1.2 和 1.3 显示了三个对话框，分别代表三种主要操作系统的典型对话框，它们执行相同的任务——从用户那里收集参数以自定义文档的打印。尽管所有这些都是为了做同一件事而设计的，但在实现上存在许多差异。

In some cases, typical usage suggests one control over another. The choice of printer for each is specified through a combo box. However, for other choices various widgets are employed. For example, the control to indicate the number of copies for the Mac is a simple text-entry window, whereas for the KDE and Windows dialog it is a spin button. The latter provides a bit more functionality, for a bit more complexity. The KDE and Mac dialogs have icons to represent actions compactly, whereas the Windows example has none. The landscape icon for the Mac is very clear and provides this feature without having to use a sub-dialog.

在某些情况下，典型用法暗示选择某个控件而非另一个。每个的打印机选择通过组合框指定。但是，对于其他选择，会使用各种小部件。例如，Mac 上用于指定份数的控件是一个简单的文本输入窗口，而对于 KDE 和 Windows 对话框，它是一个旋转按钮。后者提供了更多功能，代价是稍微复杂一些。KDE 和 Mac 对话框有图标来紧凑地表示操作，而 Windows 示例则没有。Mac 的横向图标非常清晰，无需使用子对话框即可提供此功能。

[8] 苹果公司 http://developer.apple.com/





![](img/b954c997605e3b9e63bd4fa3699aae4a_21_0.png)

![](img/b954c997605e3b9e63bd4fa3699aae4a_21_1.png)

图 1.2：两个打印对话框。一个来自 Mac OS X 10.6，一个来自 KDE 3.5。

![](img/b954c997605e3b9e63bd4fa3699aae4a_22_0.png)

图 1.3：Windows XP 下 R 的打印对话框，使用 XP 原生对话框。

界面的布局方式也各不相同。所有面板均从上到下阅读，尽管 Mac 界面在左侧还有一个非常好的预览功能。KDE 对话框使用框架将打印机参数与指定打印作业如何进行的参数分开。Mac 使用垂直排列来引导用户完成此过程。对于 Mac，使用水平分隔符而不是框架来划分区域，尽管底部使用了一个框架。Apple 对其控件使用居中对齐。Apple 对话框不像 KDE 和 Windows 对话框那样左对齐。Apple 有严格的用户界面指南，这种居中对齐是一个设计决定。

布局还决定了在给定时间内用户可见的功能和选择有多少。例如，Mac GUI 使用“展开按钮”来访问打印机属性和 PDF 设置，而 KDE 使用笔记本容器一次只显示一部分选项。

Mac GUI 为当前文档提供了非常好的预览，清楚地指示用户将打印什么以及打印多少份。根据可能的状态调整 GUI 是一项重要的用户界面属性。当前对用户输入不敏感的 GUI 区域会被置灰。例如，GUI 的“整齐排序”功能仅在选择多份副本时才有意义，因此设计者在选择之前将其置灰。GUI 设计的一个常见元素是仅在应用程序状态允许相关操作时才启用控件。

## 1. 图形用户界面基础

表 1.1：按数据类型、大小和选择模式（单选或多选）划分的可能选择小部件表。

| 数据类型 | 单选 | 多选 |
| :--- | :--- | :--- |
| 布尔值 | 复选框，切换按钮 | - |
| 小列表 | 单选按钮组<br>组合框<br>列表框 | 复选框组<br>列表框 |
| 中等列表 | 组合框<br>列表框 | 列表框 |
| 大列表 | 列表框，自动完成 | 列表框 |
| 序列 | 滑块<br>旋转按钮 | |
| 表格 | 表格 | 表格 |
| 层次结构 | 树 | 树 |

Mac GUI 将页数置于焦点，而 Windows 将打印机置于焦点。焦点允许用户在不使用鼠标的情况下与 GUI 交互。通常，使用 Tab 键在控件之间切换。GUI 通常有快捷方式，允许高级用户通过键盘启动操作或将焦点直接转移到特定小部件。大多数对话框还有一个默认按钮，按下回车键时将启动对话框操作。例如，KDE 对话框通过特殊的阴影指示“打印”按钮是默认按钮。

每个对话框都向用户提供一系列按钮来启动或取消打印。Windows 的按钮位于右侧，由标准的“确定”和“取消”按钮组成。Mac 界面使用弹簧将一些按钮推向左侧，一些推向右侧，以区分它们的重要性级别。KDE 按钮也如此，尽管在图中看不到。按钮上使用常规图标也有助于引导用户。

### 1.3 控件

本节概述了许多常见控件，即接受输入、显示数据或提供视觉指南以帮助用户导航界面的小部件。如果读者已经熟悉常规小部件类型及其在屏幕上的排列方式，则本节和下一节可视为可选。

### 控件选择

GUI 包含一个或多个小部件。适当的选择取决于多种考虑因素的平衡。例如，许多小部件为用户提供从一个或多个可能选项中进行选择的功能。适当的选择取决于所显示信息的类型和大小、用户输入的限制以及布局中可用的空间。例如，表 1.3 根据数据的类型和大小以及要选择的项目数量，建议用于此目的的不同类型的小部件。

图 1.4 在单个对话框中显示了几个这样的控件。复选框启用截距，单选按钮组选择全因子或自定义模型，组合框选择“平方和”类型，列表框允许从数据集中的可用变量进行多选。

对于许多 R 对象类型，有自然的小部件选择。例如，序列中的值自然映射到滑块或旋转按钮；数据框自然映射到表格小部件；或者结构相似的列表可以自然映射到树小部件。但是，某些 R 类型有不太常见的隐喻。例如，公式对象可能相当复杂。图 1.4 显示了一个 SPSS 对话框，用于指定模型中的项。R 高级用户可能通过文本输入框指定公式要快得多，但正在熟悉命令行和公式概念的初学者 R 用户可能从设计良好的 GUI 的帮助中受益。人们可能希望有一个平衡两类用户需求的界面，或者 SPSS 界面可能合适。了解潜在用户群很重要。

### 呈现选项

接收用户输入的小部件需要将该输入转换为修改应用程序状态的命令。命令（如 R 函数）通常带有参数或选项。对于许多选项，存在一组离散的可能选择，用户需要从中选择一个。示例包括从数据框列表中选择数据框、在数据框中选择变量、在数据框中选择某些病例、为函数参数选择逻辑值、为置信水平选择数值或选择字符串以指定备择假设。显然，不存在一种万能的小部件来处理值的选择。

### 复选框

复选框为逻辑（布尔）选项指定一个值。复选框带有标签以指示正在选择哪个变量。将多个复选框组合成一组，可以一次选择一个或多个值。

## 1. 图形用户界面基础

![](img/b954c997605e3b9e63bd4fa3699aae4a_25_0.png)

图 1.4：SPSS 11 版的一个对话框，用于指定线性模型的项。该图显示了一个对话框，允许用户使用多种类型的小部件来指定模型中的各个项，用于值的选择，例如单选按钮组、复选框、组合框和列表框。

### 单选按钮

单选按钮组从一组可能值中选择恰好一个值。这种类比可以追溯到旧式汽车收音机，那里有几个按钮用于选择预设频道。当推入新按钮时，先前按下的按钮会弹出。单选按钮组很有用，前提是选择的值不太多，因为所有值都显示出来。这些值可以排列成一行、一列或行和列的组合，以更好地填充可用空间。图 1.5 使用单选按钮组来选择密度图的分布、核和样本大小。

### 组合框

组合框类似于单选按钮组，因为它用于从多个值中选择一个值。但是，组合框仅显示当前选定的值，这降低了视觉复杂性并节省了空间，代价是需要多点击一下才能显示选项。工具包通常将组合框与文本输入区域结合，用于指定任意值，可能是选项集中未表示的值。当选择超过四五个时，组合框通常比单选按钮更可取。但是，组合框也有其局限性。例如，某些 Web 表单要求从数百个国家中选择一个。在这种情况下，增量式前向搜索等功能很有用。





![](img/b954c997605e3b9e63bd4fa3699aae4a_26_0.png)

图 1.5：tcltk 包的两个应用。左侧图形由 chooseCRANmirror 生成，使用列表框从长长的可能性列表中进行选择。右侧图形是 tcltk 包中的 tkdensity 演示。它使用单选按钮和滑块来选择密度图的参数值。

## 列表框

列表框在一列中显示一系列可能的选择。虽然单选按钮组和组合框只能选择单个值，但列表框支持多选。另一个区别是，显示的选择数量取决于可用空间，会动态变化。如果列表框包含太多项目无法同时显示，通常会提供滚动条来调整可见范围。与组合框不同，选择对用户立即可见。图 1.5 显示了由 R 函数 chooseCRANmirror 创建的列表框。镜像太多，无法在屏幕上显示，但组合框无法充分利用可用空间。列表框是一个合理的折中方案。

## 滑块和旋转按钮

滑块是一个小部件，用于从一系列可能的值中选择一个值，通常通过操作沿着表示可能值范围的线移动或“滑动”的旋钮来实现。某些工具包将其推广到数字序列之外。滑块是为用户提供有序或数值参数值选择的良好选项。例如，字母表的字母可以是一个序列。tcltk 包的 tkdensity 演示（图 1.5）使用滑块动态调整密度估计的带宽。

## 启动操作

在用户指定了操作的参数后，通常是通过与上面介绍的选择小部件交互来完成，这时就该执行该操作了。执行操作的小部件包括熟悉的按钮，这些按钮通常组织成菜单栏和工具栏。

## 按钮

按钮在被调用时发出命令，通常通过鼠标单击。在图 1.2 中，单击“属性”按钮会打开一个用于设置打印机属性的对话框。带有向导图标的按钮也会打开一个对话框。由于按钮执行操作，它们通常标记为动词。[8] 在图 1.4 中，我们看到 SPSS 如何在其对话框中使用按钮：在当前状态下无效的按钮被禁用；设计用于打开后续对话框的按钮带有尾随点；重置数据、取消对话框或请求帮助等标准操作在对话框右侧各自拥有按钮。

为了加快用户通过对话框的速度，一个按钮可以被指定为默认按钮，因此如果用户按下回车键，将调用其操作。操作可以有快捷键绑定，其按钮代理通常反映调用操作的正确按键组合。图 1.2 中的 KDE 打印对话框通过按钮标签上的下划线字母指示这些绑定。

## 图标

在 WIMP 范式中，图标是资源的图形表示，例如文档或程序，或者更一般地说，是概念，例如文件类型。应用程序 GUI 通常采用更通用的定义，即图标用于补充或替换按钮或其他控件上的文本标签。按钮表示一个操作，因此按钮上的图标应直观地描绘一个操作。

## 菜单栏

菜单在 WIMP 桌面中起着核心作用。_菜单栏_ 包含应用程序支持的许多操作的项目。按照惯例，菜单栏与顶级窗口关联。某些工具包和操作系统强制执行此规则，但并非全部。在 Mac OS X 中，菜单栏出现在显示器的顶行，但其他平台将菜单栏放在顶级窗口的顶部。在统计应用程序中，“文档”可能是活动数据框、报告或图形。

用于菜单栏的样式相当标准化，因为这允许新用户在 GUI 中快速定位。可见菜单名称通常按文件、编辑、视图、工具、特定于应用程序的菜单，最后是帮助菜单的顺序排列。每个可见菜单项被单击时，都会打开一个可能操作的菜单。这些操作的文本惯例上使用“...”来表示将打开后续对话框，以便收集更多信息来完成操作。文本还可以指示键盘加速器，例如“查找下一项 F3”，表示“N”作为键盘加速器和 F3 作为快捷键都将启动相同的操作。（快捷键不翻译，但键盘加速器必须翻译。因此，它们使用频率较低。特别是，Mac OS X 菜单不支持键盘加速器。）

并非所有操作在任何给定时间都适用。建议不要删除这些菜单项，而是禁用它们（变灰）而不是删除。

菜单可能包含许多项目。为了帮助用户导航，菜单项通常通过水平分隔符或层级子菜单进行分组。

使用菜单的用途已演变为允许用户查看和控制应用程序状态的属性。菜单项旁边可能绘制复选框，或指示当前状态的图标。

菜单的另一种用途是将上下文菜单（弹出菜单）绑定到 GUI 元素上的某些鼠标单击。通常，右键单击会弹出一个列出适用于该小部件和 GUI 当前状态的常用命令的菜单。在 Mac OS X 单按钮用户中，这些菜单绑定到控制单击。

## 工具栏

工具栏用于立即访问菜单栏中定义的常用操作。工具栏通常带有表示操作的图标，也许还有伴随文本。它们传统上出现在窗口顶部，但有时也沿边缘使用。

## 操作对象

单击按钮时，用户期望发生某种“操作”。例如，会调出保存对话框，或打印一页。GUI 工具包通常将此类操作表示为正式的、不可见的对象，由屏幕上的小部件（通常是按钮）代理。通常，应用程序支持的所有主要命令都有相应的操作对象，与这些操作关联的按钮被组织成菜单栏和工具栏。

操作对象本质上是一个数据模型，每个代理小部件充当视图。操作的常见组件包括文本标签、图标、也许还有快捷键，以及在选择操作时调用的处理程序。

## 模态对话框

模态对话框是一个在用户采取操作关闭对话框之前保持焦点的对话框。它提示用户立即输入，例如询问是否确认写入文件。模态对话框可能会干扰交互流程，因此使用得比较少。由于控制流在窗口关闭前被阻塞，显示模态对话框的函数可以在发生事件时返回一个值，而不是让处理程序响应异步输入。下面提到的 file.choose 函数就是一个很好的示例。在交互式 R 会话中调用此函数时，用户在指定文件或关闭对话框之前无法与命令行交互。

## 消息对话框

消息对话框是一个高级对话框小部件，用于向用户传达消息。按照惯例，屏幕中间会出现一个小矩形框，左侧有一个图标，右侧有一条消息。底部有一个按钮，通常标记为“确定”，用于关闭对话框。还可以有其他按钮/响应。确认对话框变体会添加一个“取消”按钮，这将使所提议的操作无效。

## 文件选择器

文件选择器允许选择文件和目录。任何 GUI 用户都对此很熟悉。典型的 R 安装具有 file.choose 和 tkchooseDirectory（在 tcltk 包中）函数，用于选择文件和目录。

其他常见的选择器包括颜色选择器和字体选择器。





![](img/b954c997605e3b9e63bd4fa3699aae4a_30_0.png)

Figure 1.6: 这张来自 Tibco's Spotfire Web 播放器的屏幕截图展示了一个表格小部件（左下角），显示了图形中汇总的案例。右侧栏过滤表格中的案例。

## 显示数据

Table and tree widgets support the display and manipulation of tabular and hierarchical data, respectively. More arbitrary data visualization, such as statistical plots, can be drawn within a GUI window. All the toolkits we discuss have some means to embed R's graphics.

表格小部件和树小部件分别支持表格数据和层次数据的显示与操作。更多任意的数据可视化，例如统计图，可以在 GUI 窗口中绘制。我们讨论的所有工具包都有某种方式来嵌入 R 的图形。

### Tabular display

### 表格显示

A _table widget_ shows tabular data, such as a data frame, in which each column has a specific data type and cell-rendering strategy. Table widgets handle the display, sorting, and selection of records from a dataset. Depending on the configuration of the widget, cells may be editable. Figure 1.6 shows a table widget in a Spotfire web player demonstration.

_表格小部件_ 显示表格数据，例如数据框，其中每个列都有特定的数据类型和单元格渲染策略。表格小部件处理来自数据集的记录的显示、排序和选择。根据小部件的配置，单元格可能是可编辑的。Figure 1.6 展示了 Spotfire Web 播放器演示中的一个表格小部件。

### Tree widgets

### 树小部件

So far, we have seen how list boxes display homogeneous vectors of data, and how table widgets display tabular data, such as that in a data frame. Other widgets support the display of more complex data structures. If the data has a hierarchical structure, then a tree widget may be appropriate for its display. Examples of hierarchical data in R are directory structures, the components of a list, or class hierarchies. The object browser in JGR uses a tree widget to show the components of the objects in a user session (Figure 1.7). The root node of the tree is the “data” folder, and each data object in the global workspace is treated as an offspring of this root node. For the data frame iraq, its variables are considered as offspring of the data frame. In this case these variables have no further offspring, as indicated by the “page” icon.

到目前为止，我们已经了解列表框如何显示同质数据向量，以及表格小部件如何显示表格数据，例如数据框中的数据。其他小部件支持显示更复杂的数据结构。如果数据具有层次结构，则树小部件可能适合其显示。R 中层次数据的示例包括目录结构、列表的组件或类层次结构。JGR 中的对象浏览器使用树小部件来显示用户会话中对象的组件（Figure 1.7）。树的根节点是“data”文件夹，全局工作区中的每个数据对象都被视为该根节点的后代。对于数据框 iraq，其变量被视为数据框的后代。在这种情况下，这些变量没有更多的后代，如“page”图标所示。

## Displaying and editing text

## 显示和编辑文本

The letter P in WIMP stands for “pointer,” so it is not surprising that WIMP GUIs are designed around the pointing device. The keyboard is generally relegated to a secondary role, in part because it is difficult to type and move the mouse at the same time. For statistical GUIs, especially when integrating with the command-line interface of R, the flexibility afforded by arbitrary text entry is essential for any moderately complex GUI. Toolkits generally provide separate widgets for text entry depending on whether the editor supplies a single line or multiple lines.

WIMP 中的字母 P 代表“指针”，因此 WIMP GUI 围绕指针设计并不奇怪。键盘通常被置于次要地位，部分原因是难以同时打字和移动鼠标。对于统计 GUI，尤其是与 R 的命令行界面集成时，任意文本输入提供的灵活性对于任何中等复杂度的 GUI 都是必不可少的。工具包通常根据编辑器提供单行还是多行，为文本输入提供不同的小部件。

### Single lines of text

### 单行文本

A text-entry widget for editing a single line of text is found in the KDE print dialog (Figure 1.2). It specifies the page range. Specifying a complex page range, which might include gaps, would require a complex point-and-click interface. In order to avoid complicating the GUI for a feature that is rarely useful, a simple language has been developed for specifying page ranges. There is overhead involved in the parsing and validation of such a language, but it is still preferable to the alternative.

用于编辑单行文本的文本输入小部件出现在 KDE 打印对话框中（Figure 1.2）。它指定页面范围。指定可能包含间隔的复杂页面范围将需要复杂的点击式界面。为了避免为一个很少有用的功能使 GUI 复杂化，已经开发出一种用于指定页面范围的简单语言。解析和验证这种语言涉及开销，但这仍然优于替代方案。

### Text-editing boxes

### 文本编辑框

Figure 1.8 shows three multiline text entries in an Rcmdr window. It provides an R console and status message area. The “Output Window” demonstrates the utility of formatting attributes. In this case, attributes specify the color of the commands, so that the input can be distinguished from the output.

Figure 1.8 显示了 Rcmdr 窗口中的三个多行文本输入。它提供了一个 R 控制台和状态消息区域。“输出窗口”展示了格式属性的实用性。在这种情况下，属性指定命令的颜色，以便可以将输入与输出区分开。

### Guides and feedback

### 指南和反馈

Some widgets display information but do not respond to user input. Their main purpose is to guide the user through the GUI and to display feedback and status messages. Communicating application status, such as during

有些小部件显示信息但不响应用户输入。它们的主要目的是引导用户浏览 GUI 并显示反馈和状态消息。在

![](img/b954c997605e3b9e63bd4fa3699aae4a_32_0.png)

Figure 1.7: The object browser in the JGR GUI uses a tree widget to display the possibly hierarchical nature of R objects.

Figure 1.7: JGR GUI 中的对象浏览器使用树小部件来显示 R 对象可能的层次性质。

long-running calculations or when errors occur, is an often overlooked but critically important feature of any effective GUI.

长时间计算期间或发生错误时传达应用程序状态，是任何有效 GUI 一个常被忽视但至关重要的功能。

### Labels

### 标签

A label is a widget for placing text into a GUI that is typically not intended for editing, or even for selecting with a mouse. The main role of a label is to describe another component of the GUI. Most toolkits support rich text in labels. Figure 1.8 shows labels marked in red and blue in tcltk.

标签是一种用于在 GUI 中放置文本的小部件，通常不打算编辑，甚至不打算用鼠标选择。标签的主要作用是描述 GUI 的另一个组件。大多数工具包在标签中支持富文本。Figure 1.8 显示了 tcltk 中标记为红色和蓝色的标签。

### Status bars

### 状态栏

A statusbar displays general status messages, as well as feedback on actions initiated by the user, such as progress or errors. Messages replace the previous message and may disappear after a certain period of time. In the traditional document-oriented GUI, statusbars are placed at the bottom.

状态栏显示一般状态消息，以及用户发起的操作的反馈，例如进度或错误。消息会替换之前的消息，并可能在一段时间后消失。在传统的面向文档的 GUI 中，状态栏位于底部。

Related to status bars are info bars or alert boxes, which allow a programmer to display a transient message dialog that emerges from either the top or bottom of the application window. An example is the Firefox dialog that asks whether Firefox should remember a password entered on the previous page. It appears just below the toolbar and disappears automatically as the user continues to browse.

与状态栏相关的是信息栏或警告框，它们允许程序员显示一个短暂的消息对话框，该对话框从应用程序窗口的顶部或底部弹出。一个示例是 Firefox 对话框，询问 Firefox 是否应记住上一页输入的密码。它出现在工具栏下方，并在用户继续浏览时自动消失。

### Tooltips

### 工具提示

A tooltip is a small window that is displayed when a user hovers the mouse over a tooltip-enabled widget. Tooltips are an embellishment for providing extra information about a particular piece of content displayed by a widget. A common use case is to guide new users of a GUI. Many toolkits support the display of interactive hypertext in a tooltip, which allows the user to request additional details.

工具提示是当用户将鼠标悬停在启用工具提示的小部件上时显示的一个小窗口。工具提示是一种装饰，用于提供关于小部件显示的特定内容的额外信息。常见用例是引导 GUI 的新用户。许多工具包支持在工具提示中显示交互式超文本，这允许用户请求更多详细信息。

### Progress bars

### 进度条

A progress bar indicates progress on a particular task, which may or may not be bounded. A bounded progress bar usually reports progress in terms of percentage completed. Progress bars should be familiar, as they are often displayed during software installation and while downloading a file. For long-running statistical procedures they can give useful feedback that something is happening.

进度条指示特定任务的进度，该进度可能有界也可能无界。有界进度条通常以完成百分比报告进度。进度条应该很熟悉，因为它们通常在软件安装和文件下载期间显示。对于长时间运行的统计过程，它们可以提供有用的反馈，表明有事情正在发生。

### 1.4 Containers

### 1.4 容器

The KDE print dialog of Figure 1.2 contains many of the widgets we discussed in the previous section. Before we can create such a dialog, we need to discuss the positioning of widgets on the screen. This process is called widget layout.

Figure 1.2 中的 KDE 打印对话框包含我们在上一节讨论过的许多小部件。在创建这样的对话框之前，我们需要讨论屏幕上小部件的定位。此过程称为小部件布局。

A layout emerges from the organization of the widgets into a hierarchy, in which a parent widget positions its children within its allocated space. The top-level window is parentless and forms the root of the hierarchy. A parent visually contains its children and thus is usually called a container. This design is natural, because almost every GUI has a hierarchical layout. It is easy to apply a different layout strategy to each region of a GUI, and when a parent is added or removed from the GUI, so are its children.

布局源于将小部件组织成层次结构，其中父小部件在其分配的空间内定位其子项。顶级窗口没有父级，并构成层次结构的根。父级在视觉上包含其子项，因此通常称为容器。这种设计很自然，因为几乎每个 GUI 都有层次布局。可以轻松地为 GUI 的每个区域应用不同的布局策略，并且当父级从 GUI 中添加或删除时，其子项也是如此。

It is sometimes tempting for novices to assign simply a fixed position and dimensions for every widget in a GUI. However, such static layouts do not scale well to changes in the state of the application or simply changes in the window size dictated by the window manager. Thus, it is strongly encouraged to delegate the responsibility of layout to a layout manager, which dynamically calculates the layout as constraints change. Depending on the toolkit, the layout manager might be the container itself, or it might be a separate object to which the container delegates.

初学者有时会想为 GUI 中的每个小部件简单地分配固定位置和尺寸。然而，这种静态布局不能很好地适应应用程序状态的变化，或者窗口管理器规定的窗口大小的变化。因此，强烈建议将布局责任委托给布局管理器，它会在约束变化时动态计算布局。取决于工具包，布局管理器可能是容器本身，也可能是容器委托的单独对象。

Regardless, the type of layout is generally orthogonal to the type of container. For example, a container might draw a border around its children, and this would be independent of how its children are laid out. The rest of this section is divided into two parts: container widgets and layout algorithms. We will continually refer back to the KDE print dialog example as we proceed.

无论如何，布局类型通常与容器类型独立。例如，容器可能在其子项周围绘制边框，这与其子项的布局方式无关。本节的其余部分分为两部分：容器小部件和布局算法。在继续进行时，我们将不断回到 KDE 打印对话框示例。

### Top-level windows

### 顶级窗口

The top-level window of a GUI is the root of the container hierarchy. All other widgets are contained within it. The conventional main application window will consist of a menubar, a toolbar and a status bar. The primary content of the window is inserted between the toolbar and the status bar, in an area known as the client area or content area. In the case of a dialog, the content usually appears above a row of buttons, each of which represents a possible response. The print dialog conforms to the dialog convention. The print options fill the content area, and there is a row of buttons at the bottom for issuing a response, such as "Print."

GUI 的顶级窗口是容器层次结构的根。所有其他小部件都包含在其中。传统的主应用程序窗口将由菜单栏、工具栏和状态栏组成。窗口的主要内容插入在工具栏和状态栏之间，在一个称为客户区或内容区的区域中。在对话框的情况下，内容通常出现在一排按钮上方，每个按钮代表一个可能的响应。打印对话框符合对话框惯例。打印选项填充内容区域，底部有一排按钮用于发出响应，例如“打印。”

A window is typically decorated with a title and buttons to iconify, maximize, or close. In the case of the print dialog, the top-level window is entitled "Print – KDE." Besides the text of the title, the decorations are generally the domain of the window manager (often part of the operating system). The application controls the contents of the window.

窗口通常带有标题以及用于最小化、最大化或关闭的按钮进行装饰。在打印对话框的情况下，顶级窗口的标题为“Print – KDE”。除了标题文本外，装饰通常由窗口管理器（通常是操作系统的一部分）管辖。应用程序控制窗口的内容。

Once a window is shown, its dimensions are managed by the user, through the window manager. Thus, the programmer must size the window before it becomes visible. This is often referred to as the "default"

一旦窗口显示，其尺寸将通过窗口管理器由用户管理。因此，程序员必须在窗口可见之前设置其大小。这通常被称为“默认”



窗口的大小。顶级窗口的定位通常交由窗口管理器处理。

顶级窗口将窗口管理器事件转发给应用程序。例如，应用程序可能会监听窗口关闭事件，以便在文档有未保存的更改时提示用户。

### 选项卡笔记本

笔记本小部件将每个子项描绘成笔记本中的一页。通过单击显示为选项卡的按钮来选择一页。一次只显示一个子项。选项卡笔记本是一种节省空间的分类容器，最适合用户一次只关注一个页面的情况。现代网络浏览器利用选项卡笔记本，允许在同一窗口中同时打开多个网页。在 KDE 打印对话框中，详细选项被折叠到一个笔记本中，以节省空间并将众多选项组织为简单的类别：“副本”、“高级选项”和“其他标签”。

### 框架

框架是一个简单的容器，在其子项周围绘制边框，可能带有标签。框架的目的是通过视觉上将一组组件与其他组件区分开来，来增强对 GUI 的理解。图 1.2 中显示的笔记本页面包含两个框架，按功能对小部件进行视觉分组：页面选择或输出设置。

### 可展开框

可展开容器（或称框）会根据切换按钮的状态显示或隐藏其子项。打个比方，单选按钮对应笔记本，复选按钮对应可展开容器。可展开框允许用户根据特定用例或操作模式调整 GUI。通常，可展开框包含所谓的“高级”小部件，这些小部件仅偶尔有用，且只对少数用户有吸引力。例如，图 1.2 中的选项按钮控制一个包含打印选项的可展开框，这些选项通常最好保持默认值。

### 分栏框

通常，布局管理器会为小部件分配屏幕空间，但有时用户需要调整分配。例如，用户可能希望增大图像的大小以查看细节。分栏容器通过并置窗格（垂直堆叠或水平排列）来支持这一点。分隔窗格的区域（有时称为分隔条）可以由用户使用鼠标进行调整。

## 布局算法

### 框布局

框布局是定位子组件最常见的布局算法类型。框会将其子项水平或垂直地排列。1 通常，对于水平框，小部件从左到右排列；对于垂直框，则从上到下排列。图 1.9 左上角的图示说明了这些可能性。

框布局需要在垂直和水平方向上为其子项分配空间。典型的框布局算法首先满足其子项的最小尺寸要求。框可能需要为自己请求更多空间以满足要求。

满足最小要求后，通常希望小部件填充与排列方向正交的空间。例如，水平框中的小部件会填充其所有垂直空间（图 1.9 右上角的图示显示了一些填充可能性）。当不希望这样时，大多数框小部件支持不同的方式来垂直（或水平）对齐小部件（图 1.9 左下角的图示）。

在排列方向上分配空间涉及更复杂的逻辑。满足最小要求后，任何可用空间需要分配给子项或保持为空。这取决于是否有子项设置为可展开。可用空间将均匀分配给所有可展开的子项。每个子项可以填充该空间或将其留空。非可展开的子项只是简单地紧贴容器的一侧排列。如果没有可展开的子项，剩余空间将保持为空，位于中间（或末端，如果没有小部件紧贴另一侧）。请参见图 1.9 右下角的面板。可以将此空间视为被不可见的弹簧占据。不可见的可展开小部件也充当弹簧。

KDE 打印对话框中的按钮框显示五个按钮作为子组件。乍一看，大小似乎显示每个按钮都绘制以完全显示其标签，按钮之间放置一些固定空间。如果对话框被扩展，可以看到第三个和第四个按钮之间有一个弹簧，因此前三个按钮与窗口左侧对齐，最后两个按钮与右侧对齐。

1 例外情况：tcl/tk 的 pack 命令可以混合两个方向。

![](img/b954c997605e3b9e63bd4fa3699aae4a_37_0.png)

图 1.9：在框内排列子组件的不同可能性。左上角显示水平和垂直布局。右上角显示一些可能的对齐或锚定。左下角显示子项可以“展开”以水平、垂直或两者都填充空间。右下角显示子项之间既有固定空间，也有子组件之间的可展开弹簧。

### 网格布局

框布局算法通常沿单一维度对齐其子项。例如，水平框垂直对齐其子项。尽管如此，嵌套允许仅使用简单框构建复杂布局。有时希望在两个维度上对齐小部件，即将它们布置在网格上。最灵活的网格布局算法允许行和列的非规则大小，以及小部件跨越多个单元格的能力。通常，小部件填充分配给它的单元格，但如果不可能，它可以锚定在其单元格内的特定点。

# 第一部分

## gWidgets 包

### gWidgets：概述

gWidgets 包提供了一种在 R 中快速创建小型到中型 GUI 的便捷方式。该包为本文讨论的其他图形工具包提供了抽象接口，允许以类似方式访问每个工具包。与底层工具包不同，gWidgets 拥有相对较少的构造函数和方法。基本上，整个集合在表 2.2、3.1、3.2 和 4.1 中列出。这意味着 gWidgets 相对容易学习，允许快速原型开发。（这也意味着随着项目的进展，可能需要转向更强大的底层工具包。）

用 R 编写的 GUI 的典型用途包括教学演示和与技术水平较低的同事共享功能等。在许多情况下，最终用户可能安装了不同的操作系统或不同的图形库。gWidgets 支持的底层工具包都是跨平台的，gWidgets 代码大多是跨工具包的，尽管确实会出现差异。（例如，比较图 2.1 中相同代码在不同操作系统和工具包上的实现。）这意味着你编写的代码很有可能轻松地与他人共享。

gWidgets 包最初是 Simon Urbanek 的 iWidgets 包（该包通过 rJava 为 Swing 编写）移植到 Rgtk2 的版本。在此过程中，gWidgets 被扩展和抽象，以便与 R 中可用的其他 GUI 工具包后端协同工作。一个单独的包提供接口。截至撰写时，有适用于 Rgtk2、qtbase 和 tcltk 的接口。gWidgetsWWW 包为 Web 编程提供了类似的接口，但差异足够大，我们将不再进一步讨论。

我们直接通过一个示例开始，并将安装相关评论留到章节末尾。以下显示了一些示例 gWidgets 命令，用于设置一个基本界面，允许用户搜索他或她的

[12] Simon Urbanek. iWidgets - R 的基本 GUI 小部件。http://www.rforge.net/iWidgets/index.html.





![](img/b954c997605e3b9e63bd4fa3699aae4a_40_0.png)

图 2.1: gWidgets 包可与不同的操作系统和不同的 GUI 工具包协同工作。这显示，使用 RGtk2、tcltk、qtbase 包为某个工具包编写的相同代码。此外，gWidgetsWWW 包用于右下角的图形。

hard drive for files matching a user-specified pattern.1 The first line loads the package; the others will be described in the following.

```
require(gWidgets)
options(guiToolkit="RGtk2")
##
window <- gwindow("File search", visible=FALSE)
paned <- gpanedgroup(cont = window)
## label and file selection widget
group <- ggroup(cont = paned, horizontal = FALSE)
glabel("Search for: filename.", cont = group, anchor=c(-1,0))
txt_pattern <- gedit("", initial.msg = "Possibly wildcards",
                     cont = group)
##
glabel("Search in:", cont = group, anchor = c(-1,0))
start_dir <- gfilebrowse(text = "Select a directory ...",
                         quote = FALSE,
## A button to initiate the search
type = "selectdir", cont = group)
search_button <- gbutton("Search", cont = group)
addSpring(group)

## Area for output
frame <- gframe("Output:", cont = paned, horizontal = FALSE)
search_results <- gtext("", cont = frame, expand = TRUE)
size(search_results) <- c(350, 200)

## add interactivity
addHandlerChanged(search_button, handler = function(h,...) {
  pattern <- glob2rx(svalue(txt_pattern))
  file_names <- dir(svalue(start_dir), pattern,
                    recursive = TRUE)
  if(length(file_names)) {
    svalue(search_results) <- file_names
  } else
    galert("No matching files found", parent = window)
})

## display GUI
visible(window) <- TRUE
```

1Many thanks to Richie Cotton for suggesting this example and its follow-up in Example 4.5.

![](img/b954c997605e3b9e63bd4fa3699aae4a_41_0.png)

图 2.2: 用于查找匹配模式文件的简单 GUI。此 GUI 使用分组窗格将搜索控件与结果分开。

This example shows several different widgets being used to construct a GUI, as seen in Figure 2.2. For example, on the left is a text-entry widget (gedit), a directory-browsing widget (gfilebrowse) and a button (gbutton). On the right is a multiline text widget (gtext) in a framed container (gframe).

### 2.1 构造函数

The widgets are all produced by calling the appropriate constructor. In the gwidgets API most of these constructors have the following basic form:

```
gnome(some_arguments, handler = NULL, action = NULL,
container = NULL, ..., toolkit = guiToolkit())
```

where some_arguments varies depending on the object being made. We discuss now the common arguments.

In the example above, we can see that the gwindow constructor, for a top-level window, has two arguments passed in, an unnamed one for a window title and a value for the visible property, whereas the gpanedgroup constructor takes all the default arguments except for the parent container.

**The handler and action arguments** The handler and action arguments are used to pass in event handlers. We discuss those in Section 2.3.

**The container argument** A top-level window does not have a parent container, but the other GUI components do. In gWidgets, for the sake of portability, the parent container is passed to the widget constructor through the container argument, as is done in all the other constructors. This argument name can always be abbreviated cont. The ... arguments are used to pass layout information to the parent container. This nesting defines the GUI layout, a topic taken up in Chapter 3.

**The ... argument** Not only is the ... mechanism used to pass in arguments to the add method of the parent container, it may also used to pass in additional values to the constructor in the toolkit package. Some toolkits allow additional functionality beyond that specified in the basic API. Any documentation for these additional arguments appears in the toolkit package.

**The toolkit argument** The toolkit argument is usually not specified. It is there to allow the user to mix toolkits within the same R session, but in practice this can cause problems due to competing event loops. The default for the toolkit argument is to call guiToolkit. This function will check whether a toolkit has been specified, or if only one is available. If neither case is so, then a menu will be provided for the user to choose one. In our example we have called

```
options(guiToolkit = "RGtk2")
```

to explicitly set the toolkit.

**Side effects** The constructors produce one of three general types of widgets:

- Containers: such as the top-level window window, the panned group panned, or the frame frame (Table 3.1)
- Components: such as the unnamed labels the edit area txt_pattern, or the button search_button (Tables 4.1 and 5.1)
- Dialogs: such as galert and gfilebrowse (Table 2.4)

### 2.2 方法

In addition to creating a GUI object, most gWidgets constructors also return a useful R object. This is an S4 object of a certain class, containing two components: toolkit and widget. (Modal dialogs do not return an object, as the dialog will be destroyed before the constructor returns. Instead, their constructors return values reflecting the user response to the dialog.)

GUI objects have a state determined by one or more of their properties. In gWidgets, many properties are set at the time of construction. However, there are also several methods to adjust these properties for gWidgets objects.

Depending on the class of the object, the gWidgets package provides methods for the familiar S3 generics [, [<-, dim, length, names, names<-, dimnames, dimnames<- and update.

In our example, we see two cases of the use of generic methods defined by gWidgets. The call

```
svalue(txt_pattern)
```

demonstrates the most used new generic svalue, that is used to get the main property of the widget. For the object txt_pattern, the main property is the text, for the button and label widgets this property is the label. The svalue<- assignment method is used to set this property programmatically. We see the call

```
svalue(search_results) <- file_names
```

to update the text for the multi-line text widget search_results.

For the selection widgets (of which there are none in our example), there is a natural mapping between vectors or data frames, and the data to be selected. In this case, the user may want the value selected or the index of the selected value. The index=TRUE argument of svalue may be specified to refer to values by their index.

For these selection widgets the familiar [ and [< methods refer to the underlying data to be selected from.

2 We are a bit imprecise about the term “method” here. The gWidgets methods call further methods in the underlying toolkit interface, which we think of as a single method call. An actual S4 object has a slot for the toolkit and the widget created by the toolkit interface to dispatch on.

```
visible(window) <- TRUE
```

sets the visibility property of the top-level window. In our example, the gwindow constructor passed visible=FALSE to suppress an initial drawing, making this call to visible<- necessary to show the GUI. The visible<- generic has different interpretations for the various widgets.

Some other methods to adjust the widget's underlying properties are font<-, to adjust a font of an object; size and size<- to query and set the size of a widget; and enabled<-, to adjust whether a widget is sensitive to user input.

## 底层工具包小部件

The gWidgets API provides just a handful of generic functions for manipulating an object's properties compared to the number of methods typically provided by a GUI toolkit for a similar object. Although this simplicity makes gWidgets easier to work with, one may wish to access the underlying toolkit object to take advantage of a richer API. In most cases, the getToolkitWidget will provide that object. For convenience, the method $ is implemented to call a method on the underlying toolkit widget, and the methods [[]] and [<– are implemented to inspect and set properties of the underlying widget. We will not illustrate here though, as we try to stay toolkit-agnostic in our examples.

### 2.3 事件处理程序

In our example, the search button is created with:

```
search_button <- gbutton("Search", cont = group)
```

However, without doing more work, this button will not initiate an action. For that we need to add an event handler, or callback, to be called when an event occurs. For our example, our event is a button click, and the action we want consists of several steps: turning our pattern into a regular expression, searching for the specified pattern, and presenting the results. In our example, this is done through:

```
addHandlerChanged(search_button, handler = function(h,...) {
pattern <- glob2rx(svalue(txt_pattern))
file_names <- dir(start_dir, pattern, recursive=TRUE)
if(length(file_names))
svalue(search_results) <- file_names
else
galert("No matching files found", parent = window)
})
```

Callbacks in gWidgets have a common signature (h,...). The first argument is a list with components obj, to pass in the receiver of the event





表 2.1: gWidgets API 中提供或使用的通用函数。

| 方法 | 描述 |
| :--- | :--- |
| svalue, svalue<- | 获取或设置小部件的主属性 |
| size<- | 以像素为单位设置小部件的首选大小请求 |
| show | 如果小部件不可见则显示它 |
| dispose | 销毁小部件或其父级 |
| disabled, enabled<- | 调整对用户输入的敏感度 |
| visible, visible<- | 显示或隐藏对象或对象的一部分 |
| focus<- | 将焦点设置到小部件 |
| insert | 将文本插入多行文本小部件 |
| font<- | 设置小部件的字体 |
| update | 更新小部件值 |
| isExtant | R 对象是否引用仍然存在的 GUI 对象 |
| [, [<- | 引用数据存储中的值 |
| length | 数据存储的长度 |
| dim | 数据存储的维度 |
| names | 数据存储的名称 |
| dimnames | 数据存储的维度名称 |
| getToolkitWidget | 返回用于低级使用的底层工具包小部件 |

(在此例中为按钮)，以及 action 用于传递由 action 参数指定的任何值。

例如，回调中的典型惯用法是

```
prop <- svalue(h$obj)
```

这将对象的主属性赋值给 prop。某些工具包通过回调的 ... 参数传递额外参数，因此为了可移植性，签名的这一部分不是可选的。对某些处理程序调用，额外信息通过列表 h 传递。例如，在放下目标回调中，组件 $dropdata 保存拖放值。

虽然通常最好将小部件的构建与处理程序的定义分开，但可以通过构造函数的 handler 参数传入主事件的处理程序。该参数连同 action 参数将被传递给小部件的 addHandlerChanged 方法。

该包提供了一系列通用方法（表 2.2），用于为 addHandlerChanged 之外的不同事件添加回调，addHandlerChanged 用于为小部件的典型事件（例如单击按钮）分配回调。我们将这些方法称为“addHandlerXXX”，其中

## 2. gWidgets：概述

XXX 描述事件。当对该小部件的多个事件感兴趣时，这些方法很有用。例如，对于单行文本小部件（如我们示例中的 `txt_pattern`），`addHandlerChanged` 方法设置一个回调以在用户完成编辑时响应，而由 `addHandlerKeystroke` 设置的处理程序在每次按键时被调用。

作为将处理程序和构造函数结合的示例，我们可以通过以下方式指定搜索按钮：

```
search_button <- gbutton("Search", cont = group,
    handler = function(h,...) {
        pattern <- glob2rx(svalue(h$action$txt))
        file_names <- dir(svalue(h$action$dir),
            pattern, recursive = TRUE)
        if(length(file_names))
            svalue(h$action$results) <- file_names
        else
            galert("No matching files found", parent = w)
    },
    action = list(txt = txt_pattern, dir = start_dir,
        results = search_results)
)
```

通过 action 参数传入其他小部件，我们可以避免担心任何潜在的作用域问题。

addHandlerXXX 方法返回一个 ID。该 ID 可与 removeHandler 方法一起用于移除回调，或与 blockHandler 和 unblockHandler 方法一起用于暂时阻止处理程序被调用。

如果这些方法不足且不关心工具包可移植性，则可以使用 addHandler 通用方法指定工具包特定的信号，然后可以使用 addHandler 通用方法指定工具包特定的回调。

### 2.4 对话框

gWidgets 包提供了一些构造函数，用于快速创建一些基本对话框以显示消息或收集信息。这些大多是模态对话框，它们控制事件循环，不允许 GUI 的其他部分处于活动交互状态。因此，在 gWidgets 中，模态对话框的构造函数不返回可通过其方法操作的对象，而是返回对话框的用户响应。例如，稍后描述的 gfile 对话框是一个模态对话框，它弹出一个用于选择文件的方式，返回所选文件路径或 NA。它的用法如下：

```
if(!is.na(f <- gfile())) source(f)
```

表 2.2: gWidgets API 中用于添加回调的通用函数。

| 方法 | 描述 |
| :--- | :--- |
| addHandlerChanged | 当小部件值“更改”时的主处理程序调用。“更改”的解释取决于小部件。 |
| addHandlerClicked | 设置在用（左）鼠标单击小部件时的处理程序。可通过 h 列表的 x 和 y 组件返回单击位置。 |
| addHandlerDoubleclick | 设置在双击小部件时的处理程序。 |
| addHandlerRightclick | 设置在右键单击小部件时的处理程序。 |
| addHandlerKeystroke | 设置在按键时的处理程序。如果可能，键组件将设置为此值。 |
| addHandlerFocus | 设置在小部件获得焦点时的处理程序。 |
| addHandlerBlur | 设置在小部件失去焦点时的处理程序。 |
| addHandlerExpose | 设置在小部件首次绘制时的处理程序。 |
| addHandlerUnrealize | 设置在小部件从屏幕上取消绘制时的处理程序。 |
| addHandlerDestroy | 设置在小部件被销毁时的处理程序。 |
| addHandlerMouseMotion | 设置在鼠标移过小部件时的处理程序。 |
| addDropSource | 指定小部件作为放下源。 |
| addDropMotion | 设置在项目拖过小部件时调用的处理程序。 |
| addDropTarget | 设置在放下事件时调用的处理程序。添加 dropdata 组件。 |
| addHandler | （非跨工具包）允许指定图形工具包的底层信号和处理程序。 |
| removeHandler | 从小部件移除处理程序。 |
| blockHandler | 暂时阻止处理程序被调用。 |
| unblockHandler | 恢复已被阻止的处理程序。 |
| addHandlerIdle | 在空闲期间调用处理程序。 |
| addPopupmenu | 将弹出菜单绑定到小部件。 |
| add3rdMousePopupmenu | 将弹出菜单绑定到右键单击。 |

表 2.3: gWidgets 中基本对话框的构造函数表。

| 构造函数 | 描述 |
| :--- | :--- |
| gmessage | 用于显示消息的对话框。 |
| galert | 用于显示消息的不突兀（非模态）对话框。 |
| gconfirm | 确认对话框。 |
| ginput | 允许用户输入的对话框。 |
| gbasicdialog | 灵活的模态对话框。 |
| gfile | 文件和目录选择对话框。 |

在示例中，我们使用两个非模态对话框：gfilebrowse 用于选择目录；galert 用于在搜索未找到文件时显示临时消息。在此，我们描述可用于显示消息或收集少量文本的对话框。gfile 对话框在 4.4 节中描述，gbasicdialog（其实现类似于容器）在 3.1 节中描述。

信息对话框是简单的一行命令。例如，此命令将弹出一个确认对话框，允许用户选择一个值，该值将作为 TRUE 或 FALSE 返回：

```
gconfirm("Yes or no? Click one.")
```

信息对话框具有 message 参数（用于消息）、title 参数（用于窗口标题）和 icon 参数（用于指定图标，其值为 "info"、"warning"、"error" 或 "question" 之一）。按钮将出现在对话框底部，由构造函数的选择决定。parent 参数用于将对话框定位在指定的 gWidgets 实例附近。否则，位置将由窗口管理器控制。

除了 galert 之外，对话框都具有用于调用处理程序的标准 handler 和 action 参数，但通常在编程时使用返回值更简单。

**消息对话框** 最简单的对话框由 gmessage 生成，用于显示消息。用户有一个取消按钮来关闭对话框。

```
gmessage("Message goes here", title = "example dialog")
```

**警告对话框** galert 对话框与 gmessage 类似，但旨在不那么突兀，因此是非模态的。它不会获取焦点，并在一段时间后消失。





![](img/b954c997605e3b9e63bd4fa3699aae4a_49_0.png)

图 2.3: 在 gWidgets 中构建按钮小部件需要几个步骤

### 确认对话框

构造函数 gconfirm 生成一个对话框，允许用户确认消息。该对话框根据用户的选择返回 TRUE 或 FALSE。

这里我们为确认对话框使用问题图标。

```
ret <- gconfirm("Really delete file?", icon = "question")
```

### 输入对话框

ginput 构造函数生成一个对话框，允许用户输入单行文本。如果用户确认对话框，则返回字符串的值。如果用户通过按钮取消对话框，则返回 NA 值。

这说明了如何使用返回值。

```
ret <- ginput("Enter your name", icon = "info")
if(!is.na(ret))
  message("Hello", ret, "\n")
```

### 2.5 安装

gWidgets 包通过中间包与底层 R 包进行交互。图 2.3 显示了生成按钮的调用序列。首先，gWidgets 包分发到工具包包（gWidgetsRGtk2），进而调用底层 R 包（RGtk2）中的函数，再进而调用图形工具包以生成对象。然后将其封装为 S4 对象以进行操作。

因此，要将 gWidgets 与 GTK+ 工具包一起使用，必须安装 GTK 库、RGtk2 包、gWidgetsRGtk2 包和 gWidgets 包。

对最终用户而言，困难在于图形工具包的安装，因为所有其他包都通过 CRAN 安装或被推荐。

S4 对象由 gWidgets 对象和工具包引用组成。gWidgets 包仅提供泛型函数，使用此 S4 对象分发到工具包对应项。实际的类结构、方法及其继承关系在工具包包中。（这允许人们遵循底层图形库的类结构。）因此，gWidgets 仅为工具包包提供一个接口（即要实现的构造函数和方法）。因此，此处关于 gWidgets 的类、方法和继承的任何讨论都是为了简化说明。

## 表 2.4: GUI 工具包安装说明。

| Gtk+ | Qt | Tk |
|---|---|---|
| Windows | 由 RGtk2 安装 | 与 qtbase 一起包含 | R 的二进制安装中 |
| Linux | 标准 | 标准 | 标准 |
| OS X | 下载二进制 .pkg | 厂商提供 | R 的二进制安装中 |

与 R 一起安装的包（tcltk）。表 2.4 大致描述了不同操作系统和工具包的安装过程。对于 Windows 用户，一些详细信息在 R for Windows FAQ 中有链接。

并非 gWidgets API 的所有功能都为某个工具包实现。特别是，最容易安装的工具包包（gWidgetstcltk）可能功能最少，因为 Tk 库本身功能也不多。gWidgets 包中的帮助页面描述了 API，而工具包包中的帮助页面则指示与 API 的差异或遗漏（例如 ?gWidgetsRGtk2-package）。在大多数情况下，遗漏通过仅提供较少功能来优雅处理。

## gWidgets：容器小部件

在确定要操作的底层数据并决定如何表示它之后，GUI 构造涉及三个基本步骤：

- 主要组件的创建和配置，
- 这些组件的布局，以及
- 通过回调连接组件以使 GUI 交互。

本章讨论 gWidgets 中的布局过程。gWidgets 中的布局是通过将子组件放置在父容器中来完成的，父容器又可以嵌套在其他容器中。[1] 在上一章的文件搜索示例中，我们将带框的盒子容器嵌套在分栏容器中，再嵌套在顶级窗口中。

gWidgets 包仅提供几种类型的容器：顶级窗口（gwindow）、盒子容器（ggroup, gframe, gexpandedgroup）、网格容器（glayout）、分栏容器（gpanedgroup）和笔记本容器（gnotebook）。图 3.1 展示了其中大部分，用于生成一个 GUI 以选择并显示文件内容。

在某些工具包中，尤其是 tcltk，小部件构造函数需要指定小部件的父容器。为了适应这一点，gWidgets 构造函数（顶级窗口和对话框除外）具有 container 参数来指定直接父级。在构造函数中是 add(container, child, ...) 调用，构造函数创建子组件，... 值从构造函数传递到 add 方法。也就是说，小部件构造和布局是耦合在一起的。虽然在使用 RGtk2 或 qtbase 时这不是必需的——而且这两个方面无法分离——但为了跨工具包可移植性，我们在此不演示这种风格。

[1] 这更类似于 GTK+，而不是 Qt，在 Qt 中布局管理器控制组件的显示位置。

![](img/b954c997605e3b9e63bd4fa3699aae4a_52_0.png)

图 3.1: gWidgets 的示例浏览器，显示不同的布局组件。下方的图像显示了使用的容器。

### 3.1 顶级窗口

`gwindow` 构造函数创建顶级窗口。主要窗口属性是标题，通常显示在窗口的标题栏中。这可以在构造期间通过 `title` 参数设置，或稍后通过对象的 `svalue<-` 方法访问。基本窗口构造如下：

```
window <- gwindow("Our title", visible = TRUE)
```

我们可以将其用作构造函数的父容器。例如：

```
label <- glabel("A child label", container = window)
```

但是，顶级窗口只允许一个子组件。通常，这个子组件是一个容器，例如盒子容器，允许有多个子组件。

可选的 `visible` 参数（上面使用的默认值为 `TRUE`）控制窗口是否最初绘制。如果未绘制，可以使用接受逻辑值的 `visible<-` 方法稍后绘制窗口。通常，抑制初始绘制是良好做法，尤其是在显示带有多个控件的 GUI 时，因为后续子组件的增量绘制会使 GUI 显得迟缓。此外，这允许底层工具包在显示前计算必要的大小。

³对于 `gWidgetstcltk`，`update` 方法将启动此重新计算。这可能是使窗口正确调整大小所必需的。

例如，典型用法遵循以下模式：

```
window <- gwindow("Title", visible = FALSE)
## perform layout here ...
visible(window) <- TRUE
```

### 大小和位置

在 GUI 编程中，窗口几何是位置和大小的规范，通常缩写为 `w x h + x + y`。宽度和高度可以在构造时通过 `width` 和 `height` 参数指定。这个初始大小是默认大小，但可以稍后通过 `size` 方法或通过窗口管理器进行调整。

窗口的初始位置 `"x+y"` 将由窗口管理器决定，除非指定了 parent 参数。如果使用 `x` 和 `y` 像素值的向量来完成此操作，则左上角将放置在此点。parent 参数也可以是另一个 `gwindow` 实例。在这种情况下，新窗口将定位在指定窗口上方，并且对于该窗口是暂态的。也就是说，当父窗口关闭时，它也会被销毁。例如，当主窗口打开一个对话框窗口以收集值时，这很有用。

²如果选项 `gwidgets:gwindow-default-visible-is-false` 非 NULL，则默认值将为 FALSE。

例如，此调用会创建一个子窗口，属于 window，大小为 200 像素的正方形。

```
child_window <- gwindow("A child window", parent = window,
width = 200, height = 200)
```

### 处理程序

窗口对象可以通过其 dispose 方法以编程方式关闭。窗口也可以通过单击标题栏中的关闭图标，由窗口管理器关闭。默认事件是关闭事件。例如，以下代码将在窗口关闭之前，通过调用 galert 弹出任何错误消息：

```
old_options <- options(error = function() {
if(msg <- geterrmessage()) != "")
galert(msg, parent = window)
invisible(msg)
})
# window <- gwindow( "Popup errors", visible = FALSE,
handler = function(h, ...) {
# restore old options when gui is closed
options(old_options)
})
```

为了说明，我们添加一个按钮来触发错误：

```
button <- gbutton("Click for error", cont = window,
handler = function(h, ...) {
stop("This is an error")
})
```

单击按钮将发出错误信号，错误处理程序将显示警告弹出窗口。（最后这部分属于 tcltk，因为该包在回调中处理错误。）

handler 参数在窗口销毁前被调用，但无法阻止这种情况发生。addHandlerUnrealize 方法可用于在单击关闭图标和随后的窗口销毁事件之间调用处理程序。该处理程序必须返回一个逻辑值：如果为 TRUE，则窗口不会被销毁；如果为 FALSE，则窗口将被销毁。例如：

```
window <- gwindow("Close through the window manager")
id <- addHandlerUnrealize(window, handler = function(h,...) {
gconfirm("Really close", parent = h$obj)
})
```





### Table 3.1: Constructors for container objects.

| Constructor | Description |
| :--- | :--- |
| gwindow | 创建顶级窗口。 |
| ggroup | 创建类似盒子的容器。 |
| gframe | 创建带文本标签的盒子容器。 |
| gexpandedgroup | 创建带标签和展开/折叠触发器的盒子容器。 |
| glayout | 创建网格容器。 |
| gpanedgroup | 创建用于两个子部件的容器，带有用于分配空间的句柄。 |
| gnotebook | 创建选项卡式笔记本容器，用于保存子部件集合。 |

在大多数 GUI 中，菜单栏、工具栏和状态栏的使用通常仅限于主窗口，而对话框则不这样装饰。在 `gwidgets` 中，建议（尽管除非由底层工具包执行，否则并非严格强制）仅将这些添加到顶级窗口。我们将在 4.7 节中讨论这些部件。

## A modal window

`gbasicdialog` 构造函数允许将任意部件放置在模态窗口中。它还会添加“确定”和“取消”按钮，除非参数 `do.buttons` 被指定为 `FALSE`。参数 `title` 用于指定窗口标题。

与 `gconfirm` 对话框类似，此部件根据用户的选择返回 `TRUE` 或 `FALSE`。要执行比 `gconfirm` 更复杂的操作，可以在构造时指定处理程序。这将在对话框被销毁前调用。

此对话框的使用方式略有不同，需要调用 `visible`（而不是 `visible<-`）。有三个基本步骤：首先调用 `gbasicdialog` 返回一个容器，用作子组件的父容器；构建对话框；然后在对话框上调用 `visible` 方法并指定 `set=TRUE`。对话框通过单击其按钮之一、通过窗口管理器事件，或通过其 `dispose` 方法以编程方式关闭。

在示例 4.6 中，我们定义了一个 GUI 来协助折叠因子级别的任务。使用了以下包装函数：

```
collapseFactor <- function(fac, parent = NULL) {
out <- character()
window <-
gbasicdialog("Collapse factor levels", parent = parent,
handler = function(h,...) {
  new_fac <- relevel_factor$get_value()
  out <<- factor(new_fac)
})
group <- ggroup(cont = window)
relevel_factor <- CollapseFactor$new(fac, cont = group)
visible(window, set = TRUE)
out
}
```

通过将 `gbasicdialog` 调用封装在函数闭包中，我们可以返回因子，而不仅仅是逻辑值，因此上述内容可以用作

```
mtcars$am <- collapseFactor(mtcars$am)
```

### Table 3.2: Container methods.

| Method | Description |
| :--- | :--- |
| add | 将子对象添加到父容器中。当将父容器指定为部件构造函数的 container 参数时调用，此时 ... 参数将传递给此方法。 |
| delete | 从父容器中删除子对象。 |
| dispose | 销毁容器及其子项。 |
| disable<- | 设置子组件的灵敏度。 |
| enabled<- | |
| visible<- | 隐藏或显示子组件。 |

### 3.2 Box containers

由 `gwindow` 生成的容器旨在仅包含一个子部件，而不是多个。本节演示了可用于容纳多个子组件的盒子容器的变体。通过嵌套，可以生成相当复杂的布局。

### The ggroup container

基本盒子容器由 `ggroup` 生成。其主要参数是 horizontal，用于指定子部件是从左到右水平打包（默认）还是从上到下垂直打包。

例如，要将取消和确定按钮打包到盒子容器中，我们可以这样做：

```
window <- gwindow("Some buttons", visible = FALSE)
group <- ggroup(horizontal = TRUE, cont = window)
cancel_button <- gbutton("cancel", cont = group)
ok_button <- gbutton("ok", cont = group)
visible(window) <- TRUE
```

### The add method

在打包子部件时，使用 add 方法。在上面的示例中，当指定 container 参数时，这是由 gbutton 构造函数调用的。4 与底层图形工具包不同，无法指定其他打包样式，例如从两端或按某个索引在中间打包。

盒子容器的 add 方法有几个参数，用于自定义子部件的放置位置以及它们在父窗口大小调整时的响应方式。这些参数通过构造函数的 ... 参数传递。图 3.2 显示了这些参数实现方式的一些差异。5

### expand

底层布局算法有一种机制，当父容器扩展以提供比子部件请求更多的空间时，可以向子部件分配空间。指定了 expand=TRUE 的部件应共享多余的空间。（在 gwidgetstcltk 中情况并非如此，还需要指定 fill 值。）

### fill, anchor

当子部件被放置到其分配的空间中时，该空间通常足以容纳子部件。如果有额外空间，可能希望部件增长以填充可用空间。fill 参数接受 x、y 或 both（也可以是 TRUE）的值，指示部件应如何填充任何额外分配（仅当 expand=TRUE 时）。6

如果部件不扩展，或者扩展了但没有在两个方向上填充，则可以将其锚定到可用空间中的多个位置之一。可以指定 anchor 参数来建议子部件的锚定位置。它接受一个表示笛卡尔

![](img/b954c997605e3b9e63bd4fa3699aae4a_58_0.png)

图 3.2: 不同包中对 expand、fill 和 anchor 参数的实现略有不同。（左侧为 gWidgetsRGtk2，中间为 gWidgetstcltk，右侧为 gWidgetsQt。）对于 GTK+，盒子容器中打包的子组件始终沿与打包方向相反的方向填充，在此例中为 "x" 方向。因此，anchor 指令无效。对于 tcltk，仅当给定 expand=TRUE 时，部件才会填充。对于 gWidgetsQt，扩展和填充是关联在一起的。

坐标（长度为两个），每个值可以是 -1、0 或 1。例如，值 c(1,1) 将指定西北角。

### Deleting components

delete 方法可用于从容器中删除子组件。在某些工具包中，此子组件以后可以重新添加（使用 add），但这不是 API 的一部分。如果希望暂时隐藏子组件，通常可以使用其 visible<- 方法，尽管某些部件为该方法赋予不同的含义。7

### Spacing

对于子组件之间的间距，可以使用构造函数的 spacing 参数以像素为单位指定子部件之间的空间量。对于 ggroup 实例，以后可以通过 svalue 方法设置。addSpace 方法可以在两个相邻打包的部件之间添加非均匀的空间，而 addSpring 方法会在两个部件之间放置一个不可见的弹簧，将它们分开。两者都有助于布局按钮。我们在图 3.1 的 GUI 中在 "source" 按钮之前使用了一个弹簧，将其推向右侧。

例如，我们可以修改按钮布局示例，在最左侧包含一个 "help" 按钮，在右侧包含其他按钮，并且它们之间有固定的空间，如下所示（图 3.3）：

```
window <- gwindow("Some buttons", visible = FALSE)
group <- ggroup(horizontal = TRUE, spacing = 6, cont = window)
help_button <- gbutton("help", cont = group)
addSpring(group)
```

4在本文中，add 方法通常从构造函数调用，但有两种情况会直接调用它。第一种是如果希望将底层图形工具包中的部件集成到 gWidgets GUI 中。第 5.1 节给出了将 tkplot 包嵌入 GUI 的示例。第二种情况是当部件通过 delete 从 GUI 中删除时。在大多数情况下，可以使用 add 将其重新添加。

5这些参数并非在所有底层工具包中都实现，但底层工具包确实允许指定它们的添加方式（水平部件始终从上到下填充），而 tcltk 部件仅在 expand 参数为 TRUE 时才会填充。

6对于 GTK+，填充始终与打包方向正交发生。这就是为什么图 3.2 中 gWidgetstcltk 的顶部和底部按钮（当 expand=FALSE 时）会横跨容器：要避免这种填充，请将按钮打包到水平 ggroup 容器中。

7在 gWidgetstcltk 中，不支持使用 visible<- 来隐藏组件。





![](img/b954c997605e3b9e63bd4fa3699aae4a_59_0.png)

图 3.3：Rgtk2（顶部）、tcltk（中部）和 qtbase（底部）的按钮布局。虽然每个使用相同的代码，但不同的样式会产生不同的尺寸。

```r
cancel_button <- gbutton("cancel", cont = group)
addSpace(group, 12) # 6 + 12 + 6 pixels
ok_button <- gbutton("ok", cont = group)
visible(window) <- TRUE
```

### 大小调整

ggroup 容器的整体大小通常由其添加到父容器的方式决定。不过，可以通过 size<- 方法分配请求的大小。

对于某些工具包，当参数 use.scrollwindow 指定为 TRUE 时，会向按钮容器添加滚动条，以便维持固定大小。在这种情况下设置请求大小是个好主意。（虽然通常认为当对话框的关键控件可能被隐藏时使用滚动条是个糟糕的主意，但这对于显示数据列表可能很有用。）

## gframe 和 gexpandedgroup 容器

我们简要讨论两个与 ggroup 提供相同接口的小部件。之前的大部分讨论同样适用。

带框容器使用边框和标签在视觉上关联子元素。gframe 构造函数生成它们。在图 3.1 中，用于选择文件的表格嵌套在一个框架中，以向用户指示该做什么。

对于 gframe，第一个参数 text 用于指定标签。以后可以通过 names<- 方法进行调整。可以指定参数 pos 来调整标签的位置，0 表示左侧，1 表示右侧。

## 3. gWidgets：容器小部件

基本带框容器的用法如下：

```r
window <- gwindow("gframe example")
frame <- gframe("gWidgets Examples:", cont = window)
files <- list.files(system.file("Examples", "ch-gWidgets",
package = "ProgGUIinR"))
vars <- gtable(files, cont = frame, expand = TRUE)
```

当子项不需要始终可见时，可展开容器很有用。典型设计涉及一个触发图标及其伴随标签，指示用户点击可以显示或隐藏一些附加信息。8 此类重写了 visible<- 方法，以启动子区域（而非整个容器）的隐藏或显示。此外，可以添加一个处理程序，每当小部件切换状态时都会调用它。

这里展示了如何使模型统计摘要的显示成为可选。

```r
res <- lm(mpg ~ wt, mtcars)
out <- capture.output(summary(res))
##
window <- gwindow("expandedgroup example", visible = FALSE)
exp_group <- gexpandedgroup("Summary", cont = window)
label <- glabel(out, cont = exp_group)
visible(exp_group) <- TRUE
visible(window) <- TRUE # display summary
```

分隔符 虽然不是容器，但 gseparator 小部件可用于在布局中放置水平或垂直线（使用 horizontal=FALSE 参数），以分隔 GUI 的各个部分。

### 3.3 网格布局：glayout 容器

对话框和表单的布局通常在小部件之间采用某种对齐方式。glayout 构造函数提供一个网格容器来实现此目的，使用矩阵表示法指定子项的位置。为了展示其用法，我们可以按如下方式布置一个用于收集信息的简单表单：

```r
window <- gwindow("glayout example", visible = FALSE)
lyt <- glayout(cont = window, spacing = 5)
right <- c(1,0); left <- c(-1,0)
lyt[1,1, anchor = right] <- "name"
lyt[2,1, anchor = left] <- gedit("George Washington",
cont = lyt)

# lyt[2,1, anchor = right] <- "rank"
# lyt[2,2, anchor = left] <- gedit("General", cont = lyt)
#
lyt[3,1, anchor = right] <- "serial number"
lyt[3,2, anchor = left] <- gedit("1", cont = lyt)
visible(window) <- TRUE
```

8. 每个工具包在子小部件折叠后的调整大小方式各不相同，因此如果跨工具包可移植性是一个问题，使用此容器可能会导致布局问题。

添加子项时，除了位于
[<-
调用的左侧外，还应将 glayout 容器指定为小部件的父容器。9 为方便起见，如果右侧是字符串，则会生成一个标签。要在单元格内对齐小部件，会使用 [<-glayout 方法的 anchor 参数。上述示例说明了如何使用它来实现居中平衡。

构造函数有几个参数用于配置容器的外观。每个单元格之间的间距可通过 spacing 参数指定；默认值为 10 像素。上面使用了值 5 来收紧显示。要强制统一单元格大小，可以将 homogeneous 参数指定为 TRUE。默认值为 FALSE。

如所见，子项可以添加到网格的特定行和列。为此，使用 R 的矩阵表示法 [<-
，索引反映按行和列的位置。子项可能跨越多行或多列。相应的索引应为指示此情况的连续索引向量。

[ 方法可用于返回子项。该方法返回单个项目、项目列表或项目矩阵。上述示例中小部件的主要属性可通过以下方式返回：

```r
| sapply(lyt[, 2], svalue)
```

```
[1] "George Washington" "General" "1"
```

### 3.4 分栏容器：gpanedgroup 容器

gpanedgroup 构造函数生成一个容器，该容器有两个子项，中间由用户可用鼠标调整的视觉间隔分隔，以分配它们之间的空间。图 3.1 使用此类容器将文件选择控件与文件显示控件分开。对于此容器，子项默认并排对齐，或者如果 horizontal 参数设为 FALSE，则上下对齐。

要添加子项，在构建每个子小部件时应将容器作为父容器传递。这些可能是其他容器构造函数，这是更复杂布局的典型用法。

此容器的主要属性是分隔条位置，一个 [0,1] 之间的值。可以通过 svalue<- 方法以编程方式配置。0 到 1 之间的值指定分配给最左侧（最顶部）子项的空间比例。此规范仅在包含窗口绘制后才生效，因为百分比基于窗口大小。

图 3.1 中布局代码的简化版本如下

```r
examples <- system.file("Examples", "ch-gWidgets",
package = "ProgGUIinR")
files <- list.files(examples)
#
window <- gwindow("gpanedgroup example", visible = FALSE)
paned <- gpanedgroup(cont = window)
tbl <- gtable(files, cont = paned) # left side
txt_view <- gtext("", cont = paned, expand = TRUE) # right
visible(window) <- TRUE # after drawing
visible(paned) <- 0.33
```

### 3.5 选项卡笔记本：gnotebook 容器

gnotebook 构造函数生成一个选项卡笔记本容器。图 3.1 中的 GUI 使用笔记本容纳不同的文本小部件，每个显示的文件对应一个。

构造函数有几个参数，并非每个工具包都支持所有参数。参数 tab.pos 用于通过分配 1 到 4 的值来指定选项卡的位置，1 表示底部，2 表示左侧，3 表示顶部，4 表示右侧，默认值为 3（与 par 中使用的编号类似）。参数 closebuttons 接受一个逻辑值，指示选项卡是否应带有关闭按钮。在这种情况下，可以使用参数 dontCloseThese 指定按索引哪些选项卡不应可关闭。

### 方法

页面通过笔记本容器的 add 方法添加。额外的 label 参数用于指定选项卡标签。（由于在构建小部件时会隐式调用 add，此参数通常传递给构造函数。）

svalue 方法返回当前激活选项卡的索引，而 svalue<- 可用于切换到指定选项卡。当前显示的选项卡可以使用 dispose 方法移除。要移除不同的选项卡，请将此方法与 svalue<- 结合使用。





(当移除许多制表符时，你会希望从末尾开始，否则在移除过程中制表符位置会发生变化。)

从某个角度来看，笔记本小部件被视为子小部件的向量，根据标签页标签命名。因此，`[` 方法返回子组件（按索引），names 方法指代标签页名称，length 方法返回笔记本所持页面的数量。

## 示例 3.1：标签页笔记本示例

在图 3.1 的 GUI 中，使用笔记本来容纳不同的页面。以下是使用的基本设置：

```
window <- gwindow("gnotebook example")
notebook <- gnotebook(cont = window)
```

新页面按以下方式添加：

```
add_a_page <- function(file_name) {
  f <- system.file(file_name, package = "ProgGUIinR")
  gtext(paste(readLines(f), collapse="\n"),
        cont=notebook, label = file_name)
}
add_a_page("DESCRIPTION")
```

对于容纳多个小部件的页面，使用一个容器：

```
lyt <- glayout(cont = notebook, horizontal = FALSE,
                   label = "Help")
lyt[1,1] <- gimage("help", dir = "stock", cont = lyt)
lyt[1,2] <- glabel(paste("To add a page:",
                         "Click on a file in the left pane, and its contents",
                         "are displayed in a notebook page.", sep = "\n"),
                   cont = lyt)
```

要操作显示的页面，例如将页面设置为最后一个，我们有：

```
svalue(notebook) <- length(notebook)
```

要移除当前页面：

```
dispose(notebook)
```

本章讨论 gwidgets 提供的基本 GUI 控件。我们将 R 特定小部件的讨论推迟到下一章。

### 4.1 按钮

按钮小部件允许用户通过点击它来启动一个操作。按钮带有标签，通常是动词，表示操作，并且通常带有图标。gbutton 构造函数有一个 text 参数来指定文本。对于与 gWidgets 的存储图标（第 4.2 节）匹配的文本，将出现一个图标。（下面的 ok 按钮，但不是 parButton。）

与其他控件一样，handler 参数用于指定回调，action 参数将传递给此回调（除非它是 gaction 对象，其情况将在第 4.7 节中描述）。默认处理程序是点击处理程序，可以在构造时指定，或之后通过 addHandlerClicked 指定。

以下示例展示了如何使用按钮来调用子对话框以收集可选信息。我们将此设想为生成图表对话框的一部分。

```
window <- gwindow("Make a plot")
group <- ggroup(horizontal = FALSE, cont = window)
glabel("... Fill me in ...", cont = group)
button_group <- ggroup(cont = group)
addSpring(button_group)
parButton <- gbutton("par (mfrow) ...", cont = button_group)
```

我们的回调打开一个子窗口以收集 mfrow 选项的几个值。

```
addHandlerClicked(parButton, handler = function(h,...) {
  child <- gwindow("Set par values for mfrow", parent = window)
  lyt <- glayout(cont = child)
  lyt[1,1, align = c(-1,0)] <- "mfrow: c(nr,nc)"
  lyt[2,1] <- (nr <- gedit(1, cont = lyt))
  lyt[2,2] <- (nc <- gedit(1, cont = lyt))
})
```

表 4.1：gWidgets 中控件小部件的构造函数表。大多数，但并非全部，都为每个工具包实现。

| 构造函数 | 描述 |
|---|---|
| glabel | 文本标签。 |
| gbutton | 用于启动操作的按钮。 |
| gcheckbox | 复选框。 |
| gcheckboxgroup | 复选框组。 |
| gradio | 单选按钮组。 |
| gcombobox | 可选编辑的值的下拉列表。 |
| gtable | 用于选择的值的表（向量或数据框）。 |
| gslider | 用于从序列值中选择的滑块。 |
| gspinbutton | 用从序列值中选择的旋转按钮。 |
| gedit | 单行可编辑文本。 |
| gtext | 多行文本编辑区域。 |
| ghtml | 显示用 HTML 标记的文本。 |
| gdf | 数据框查看器和编辑器。 |
| gtree | 层次数据的显示。 |
| gimage | 图标和图像的显示。 |
| ggraphics | 包含图形设备的小部件。 |
| gsvg | 用于显示 SVG 文件的小部件。 |
| gfilebrowse | 用于选择文件或目录的小部件。 |
| gcalendar | 用于选择日期的小部件。 |
| gaction | 可重用的操作定义。 |
| gmenubar | 向顶级窗口添加菜单栏。 |
| gtoolbar | 向顶级窗口添加工具栏。 |
| gstatusbar | 向顶级窗口添加状态栏。 |
| gtooltip | 向小部件添加工具提示。 |
| gseparator | 用于显示水平或垂直线的小部件。 |

```
lyt[3, 2] <-
  gbutton("ok", cont = lyt, handler =
    function(h,...) {
      x <- as.numeric(c(svalue(nr), svalue(nc)))
      par(mfrow = x)
      dispose(child)
    }
  )
```

按钮标签是其主要属性，可以使用 svalue 或 svalue<- 进行查询或设置。大多数 GUI 会在按钮的操作当前不可执行时，使按钮对用户输入不敏感。工具包会将此类按钮绘制为灰色状态。与其他组件一样，enabled<- 方法可以设置或禁用小部件是否可以接受输入。

### 4.2 标签

glabel 构造函数生成一个基本标签小部件。我们在多个示例中已经见过它的用法。主要属性，即标签的文本，通过 text 参数指定。这是一个长度为 1 的字符向量，或通过用换行符折叠向量被强制转换为一个。svalue 方法将返回标签文本作为单个字符串，而 svalue<- 方法可用于以编程方式设置文本。font<- 方法也可以用于以编程方式设置文本（表 4.3）。

要使表单的标签带有一些强调，我们可以这样做：

```
window <- gwindow("label example")
frame <- gframe("Summary statistics:", cont = window)
lyt <- glayout(cont = frame)
lyt[1,1] <- glabel("xbar:", cont = lyt)
lyt[1,2] <- gedit("", cont = lyt)
lyt[2,1] <- glabel("s:", cont = lyt)
lyt[2,2] <- gedit("", cont = lyt)
sapply(lyt[,1], function(i) {
font(i) <- c(weight = "bold", color = "blue")
})
```

小部件构造函数还具有 editable 参数，当指定为 TRUE 时，将向事件添加一个处理程序，以便在单击标签时可以编辑文本。尽管这在某些熟悉的界面中很流行，例如电子表格标签，但已被证明对大多数用户来说不直观，因为标签通常不被期望会更改。

### HTML 文本

并非所有工具包都具有原生能力，但对于具有此能力的工具包（Qt），ghtml 构造函数允许显示 HTML 格式的文本，方式类似于 glabel。此小部件仅用于显示 HTML 格式的页面。没有处理链接点击等的方法。

### 状态栏

在 gWidgets 中，状态栏只是放置在顶级窗口底部的标签，用于为用户留下信息性但不干扰性的消息。gstatusbar 构造函数提供此小部件。container 参数应为顶级窗口实例。唯一属性是标签的文本。<sup>1</sup> 这可以在构造时通过 text 参数指定。后续更改通过 svalue<- 方法进行。

<sup>1</sup> 对于某些底层工具包，将 markup 参数设置为 TRUE 允许使用原生标记语言（GTK+ 拥有 PANGO，Qt 拥有富文本）。

## 图标和图像

gWidgets 包提供了一些存储图标，可以添加到各种 GUI 组件中。定义的存储图标列表由函数 getStockIcons() 返回。names 属性定义有效的存储图标名称。已提到，如果按钮的标签文本与存储图标名称匹配，该图标将出现在标签旁边。

其他图形文件和存储图标可以由 gimage 小部件显示。要显示的文件通过构造函数的 filename 参数指定。该值与 dirname 参数的值结合以指定文件路径。存储图标通过将它们的名称用于 filename 参数，并将字符串 "stock" 用于 dirname 参数来指定。

svalue<- 方法用于更改显示的文件。在这种情况下，指定完整路径名或存储图标名称。

默认处理程序是按钮点击处理程序。

为示例，在 GUI 中嵌入图表的简单方法如下：

```
f <- tempfile()
png(f)
hist(rnorm(100)) # not gWidgetstcltk!
dev.off()
#
window <- gwindow("Example to show a graphic")
gimage(basename(f), dirname(f), cont = window)
```

可以通过函数 addStockIcons 添加更多存储图标名称。该函数需要一个存储图标名称向量和一个相应的文件路径向量，并通过以下示例说明。

### 示例 4.1：添加和使用存储图标

此示例展示了如何添加可用的存储图标并使用 gimage 显示它们。它创建一个表（图 4.1）以从中选择颜色，作为更复杂颜色选择器对话框的替代方案。<sup>4</sup> 我们首先定义 16 种任意颜色。

<sup>4</sup> 并非所有文件类型都可以由每个工具包显示。特别是，gWidgetstcltk 只能显示 gif、png 和 xbm 文件。
<sup>5</sup> 对于 gWidgetsRGtk2，存储图标的大小可以通过 size 参数进行调整，其值可为 "menu"、"small_toolbar"、"large_toolbar"、"button" 或 "dialog"。
<sup>6</sup> 如果使用 gWidgetstcltk，图像文件需要转换为 gif 格式，因为 png 格式不是原生支持的图像类型。





![](img/b954c997605e3b9e63bd4fa3699aae4a_68_0.png)

```
some_colors <- c("black", "red", "blue", "brown",
 "green", "yellow", "purple",
 paste("grey", seq.int(10,90,by=10), sep = ""))
```

这是用于创建图标文件的函数。我们使用一些底层的 grid 函数将图像绘制到 png 文件中。

```
require(grid)
icon_dir <- tempdir(); iconSize <- 16;
make_color_icon <- function(i) {
 filename <- file.path(icon_dir,
 sprintf("color-%s.png", i))
 png(file = filename, width = iconSize, height = iconSize)
 grid.newpage()
 grid.draw(rectGrob(gp = gpar(fill = i)))
 dev.off()
 return(filename)
}
```

要添加图标，我们需要为 addStockIcons 定义股票名称和文件路径。

```
icons <- apply(some_colors, make_color_icon)
icon_names <- sprintf("color-%s", some_colors)
addStockIcons(icon_names, icons)
```

我们使用表格布局来显示 16 种颜色。作为为点击事件分配处理程序的示例，我们分配一个返回相应股票图标名称的处理程序。

```
window <- gwindow("Icon example", visible=FALSE)
callback <- function(h,...) galert(h$action, parent = window)
lyt <- glayout(cont = window, spacing = 0)
for(i in 1:4) {
 for(j in 1:4) {
 ind <- (i - 1) * 4 + j
 lyt[i,j] <- gimage(icons[ind], handler = callback,
 action = icon_names[ind], cont = lyt)
 }
}
visible(window) <- TRUE
```

SVG 图形 最后，我们提到 gsvg 构造函数与 gimage 类似，但允许我们显示由 svg 驱动程序生成的 SVG 文件。它目前不适用于 gWidgetsRGtk2 和 gWidgetstcltk。

### 4.3 文本编辑控件

gWidgets 包遵循底层工具包，拥有两个主要的文本编辑小部件：gedit 用于单行可编辑文本，gtext 用于多行可编辑文本。每个都易于使用，但提供的灵活性远不如工具包小部件。

## 单行可编辑文本

gedit 构造函数生成一个用于显示单行可编辑文本的小部件。主要属性是文本，可以通过 text 参数初始设置。如果未指定，但指定了 initial.msg 参数，则在小部件获得焦点以指导用户之前，将显示此初始消息。如果希望设置小部件的宽度，width 参数允许以可在不水平滚动的情况下显示的字符数来指定。小部件的宽度也可以通过 size<- 方法以像素大小指定。

简单用法如下：

```
window <- gwindow("Simple gedit example", visible = FALSE)
group <- ggroup(cont = window)
entry <- gedit("", initial.msg = "Enter your name...",
cont = group)
visible(window) <- TRUE
```

## 方法

文本由 svalue 方法返回，并可通过 svalue<- 方法设置。svalue 方法默认返回字符向量。但是，可能希望使用此小部件收集数值或其他类型的变量。我们可以编写代码将字符强制转换为所需类型，但有时让返回值为某个非字符类型很方便。在这种情况下，可以使用 coerce.with 参数指定一个单参数函数，在 svalue 返回值之前调用该函数。

visible 方法被重写以屏蔽字段中的字母，而不是隐藏组件。这允许我们使用此小部件收集密码。

## 自动补全

底层工具包提供某种形式的自动补全，其中输入的文本与一组值进行匹配。这些值预测用户希望输入的内容，并提供一种简单的方式来完成条目。[]<- 方法允许通过字符向量指定这些值，如 box[] <- values。

例如，以下可用于收集美国五十个州名称中的一个：

```
window <- gwindow("gedit example", visible = FALSE)
group <- ggroup(cont = window)
glabel("State name: ", cont = group)
entry <- gedit("", cont = group)
entry[] <- state.name
visible(window) <- TRUE
```

## 处理程序

当按回车键激活文本区域时，将调用 gedit 小部件的默认处理程序。使用 addHandlerBlur 为失去焦点事件添加回调。addHandlerKeystroke 方法可以分配一个在按键释放时调用的处理程序。对于支持此功能的工具包，特定键在列表 h（第一个参数）的 key 组件中给出。5

5 返回的键存在差异。目前，仅一致给出字母键。特别是，不会返回修饰键或其他键。

## 示例 4.2：验证

R 的 GUI 可能与用户通常交互的许多 GUI 有所不同，因为 R 用户期望能够使用变量和表达式，而典型的 GUI 只期望字符或数字。因此，向用户指示一个值是否为有效表达式很有帮助。本示例展示了如何在单行编辑小部件上实现验证框架，以便在表达式无法正确求值时向用户提供反馈。当值无效时，我们将文本颜色设置为红色。

```
window <- gwindow("Validation example")
lyt <- glayout(cont = window)
lyt[1,1] <- "R expression:"
lyt[1,2] <- (entry <- gedit("", cont = lyt))
```

我们使用 evaluate 包来查看表达式是否有效。6

6 评估作为字符串给出的 R 表达式的基本方法是使用 eval 和 parse 的组合，如 eval(parse(text=string))。结果输出通常可以用 capture.output 函数捕获。但是，可能会出现错误、解析错误或其他问题。一些包提供函数来协助此任务，特别是同名 evaluate 包中的 evaluate 函数，以及 svMisc 包中的 parse.text 和 captureAll 函数。我们在本部分文本中说明了这两者。

当用户在小部件有焦点时按回车键提交更改时，我们验证表达式。

```
addHandlerChanged(entry, handler = function(h,...) {
  cur.val <- svalue(entry)
  if(isValid(cur.val)) {
    font(entry) <- c(color = "black")
  } else {
    font(entry) <- c(color = "red")
  }
})
```

## 多行可编辑文本

gtext 构造函数生成一个带有滚动条的多行文本编辑小部件，以容纳大量文本。text 参数用于指定初始文本。初始宽度和高度可以通过同名参数设置。对于带有滚动条的小部件，通常需要指定初始大小，否则无法指示小部件应该有多大。

svalue 方法检索缓冲区中存储的文本。如果指定了 drop=TRUE 参数，则只返回当前选定的文本。多行文本作为单个字符串返回，行之间用 "\n" 分隔。

文本缓冲区的内容可以通过 svalue<- 方法替换。要清除缓冲区，可以使用 dispose 方法。insert 方法将文本添加到缓冲区。签名是 insert(obj, text, where, font.attr)，其中 text 是字符向量。默认情况下，新文本添加到缓冲区末尾，但 where 参数可以指定 "beginning" 或 "at.cursor"。

**字体** 可以使用表 4.3 中的规范为整个缓冲区或选定内容指定字体。要为整个缓冲区指定字体，请使用构造函数的 font.attr 参数。font<- 方法服务于相同目的，前提是调用时没有选择。如果存在

表 4.2：设置字体属性的可能规范。对象的字体值通过命名列表更改，如 `font(obj)<-list(weight="bold", size=12, color="red")`。

| 属性 | 可能值 |
| :--- | :--- |
| weight | light, normal, bold |
| style | normal, oblique, italic |
| family | normal, sans, serif, monospace |
| size | 点数大小，例如 12 |
| color | 命名颜色 |

![](img/b954c997605e3b9e63bd4fa3699aae4a_72_0.png)

图 4.2：使用 gwidgets 简化 R 以制作计算器界面。

选定内容，字体更改将仅应用于选定内容。最后，insert 方法的 font.attr 参数指定插入文本的字体属性。

与 gedit 类似，addHandlerKeystroke 方法为每次按键设置一个要调用的处理程序。这是默认处理程序。

## 示例 4.3：计算器

本示例展示了如何使用刚才讨论的小部件制作类似计算器的 GUI（图 4.2）。这样的 GUI 可能会让新 R 用户感到熟悉，尽管它当然不能替代命令行。

glayout 容器用于整齐地排列小部件。本示例说明了子小部件如何通过使用适当的索引跨越多个单元格的块。此外，spacing 参数是



used to tighten up the appearance. The example also illustrates a useful strategy: storing the widgets using a list for subsequent manipulations.

The following sets up the layout of the display and buttons:

```
buttons <- rbind(c(7:9, "", "", ""),
                 c(4:6, "*", "/", ""),
                 c(1:3, "+", "-", ""))
#
# window <- gwindow("gayout for a calculator", visible = FALSE)
group <- ggroup(cont = window, expand = TRUE, horiz = FALSE)
lyt <- glayout(cont = group, spacing = 2)
lyt[1, 1, anchor = c(-1,0)] <- # span 5 columns
  (eqn_area <- gedit("", cont = lyt))
lyt[2, 1.5, anchor = c(1,0)] <-
  (output_area <- glabel("", cont = lyt))
#
button_list <- list()
for(i in 3:5) {
  for(j in 1:5) {
    val <- buttons[i-2, j]
    lyt[i,j] <- (button_list[[val]] <- gbutton(val, cont=lyt))
  }
}
lyt[6,2] <- (button_list[["0"]] <- gbutton("0", cont = lyt))
lyt[6,3] <- (button_list[[""]] <- gbutton("", cont = lyt))
lyt[6,4:5] <- (eq_button <- gbutton(" = ", cont = lyt))
#
visible(window) <- TRUE
```

This code defines the handler for each button except the equals button and then assigns the handler to each button. This is done efficiently, using the generic addHandlerChanged. The handler simply pastes the text for each button into the equation area.

```
add_button <- function(h, ...) {
  cur_expr <- svalue(eqn_area)
  new_char <- svalue(h$obj)
  svalue(eqn_area) <- paste(cur_expr, new_char, sep = "")
  svalue(output_area) <- "" # clear label
}
sapply(button_list, addHandlerChanged, handler = add_button)
```

When the equals sign is clicked, the expression is evaluated, and, if there are no errors, the output is displayed in the label.

```
require(evaluate)
addHandlerClicked(eq_button, handler = function(h,...) {
  curExpr <- svalue(eqn_area)
  out <- try(evaluate::evaluate(curExpr, silent = TRUE))
  if(inherits(out, "try-error")) {
    galert("Parse error", parent = eq_button)
  } else if(inherits(out[[2]], "error")) {
    msg <- sprintf("Error: %s", out[[2]]$message)
    galert(msg, parent = eq_button)
  } else {
    svalue(output_area) <- out[[2]]
    svalue(eqn_area) <- ""   # restart
  }
})
```

### 4.4 Selection controls

A common task for a GUI control is to select a value or values from a set of numbers or a table of numbers. Figure 4.3 shows a simple GUI for the EBImage package allowing a user to adjust a few of the image properties using various selection widgets. Although it is unlikely we would use R for such a task, as opposed to Gimp, say, we use this example, as the mapping between controls and actions should be familiar.

In gWidgets the abstract view for selection widgets is that the user is choosing from a set of items stored as a vector (or data frame). The familiar R methods are used to manipulate this underlying data store. The controls in gWidgets that display such data have the methods `[`, `<-`, length, dim, names, and names<-, as appropriate. The svalue method then refers to the user-selected value. This selection may be a value or an index, and the svalue method has the argument index to specify which.

This section discusses several such selection controls, which serve a similar purpose but make different use of screen space.

### Checkbox widget

The simplest selection control is the checkbox widget that allows the user to set a state as TRUE or FALSE. The constructor has an argument text to set a label and checked to indicate whether the widget should initially be checked. The default is TRUE (there is no third, uncommitted state as is possible with some toolkits). By default the label will be drawn aside a box that the user can check. If the argument use.togglebutton is TRUE, a toggle button - which appears depressed when TRUE - is used instead.

In Figure 4.3, a toggle button is used for “Thresh” and could be constructed as

```
window <- gwindow("Checkbox example with toggle button")
check_box <- gcheckbox("Thresh", checked = TRUE,
   use.togglebutton = TRUE, cont = window)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_75_0.png)

Figure 4.3: A simple GUI for the EBImage package illustrating many selection widgets.

The svalue method returns a logical indicating whether the widget is in the checked state. Use svalue<- to set the state. The label's value is returned by the `[` method, and can be adjusted through `[<-`. (We take the abstract view that the user is selecting, or not, from the length-1 vector, so [ is used to set the data to select from).

The default handler would be when the state toggles. If it is desired that the handler be called only in the TRUE state, say, we need to check within the handler for this. For example:

```
window <- gwindow("checkbox example")
check_button <- gcheckbox("label", cont = window,
 handler = function(h,...) {
 if(svalue(h$obj)) # it is checked
 print("define handler here")
 })
```

### Radio buttons

A radio-button group allows the user to choose one of a few items. A radio-button group object is returned by gradio. The items to choose from are specified as a vector of values to the items argument (two or more). These items may be displayed horizontally or vertically (the default) as specified by the horizontal argument, which expects a logical. The selected argument specifies the initially selected item, by index, with a default of the first.

In Figure 4.3 a radio button is used for ColorMode and could be constructed as

```
window <- gwindow("Radio button example")
radio_button <- gradio(c("Color", "Grayscale"), selected = 2,
horizontal = FALSE, cont = window)
```

The currently selected item is returned by svalue as the label text or by the index if the argument index is TRUE. The item may be set with the svalue<- method. Again, the item may be specified by the label or by an index, the latter when the argument index=TRUE is specified.

The data store is the set of labels and may be respecified with the `[<-` method.

The handler, if given to the constructor or set with addHandlerChanged, is called on a toggle event.

### A group of checkboxes

A group of checkboxes is produced by the gcheckboxgroup constructor. This convenience widget is similar to a radio group, except that it allows the selection of none, one, or more than one of a set of items. The items argument is used to specify the values. The state of whether an item is selected can be set with a logical vector of the same size as the number of items to the checked argument, recycling is used. The item layout can be controlled by the horizontal argument. The default is a vertical layout (horizontal=FALSE).

For some toolkits, the argument specification use.table=TRUE will render the widget in a table with checkboxes to select. This allows much larger sets of items to be used comfortably, as there is a scroll bar provided. (This offers a similar functionality to using the gtable widget with multiple selection.)

In Figure 4.3 a group of check boxes is used to allow the user to flip or flop the image. It could be created with

```
window <- gwindow("Checkbox group example")
check_box_group <-
gcheckboxgroup(c("Flip", "Flop"), horizontal = FALSE,
checked = c(FALSE, TRUE), cont = window)
```

The current selection is retrieved as a character vector through the svalue method. The index=TRUE argument instructs svalue to return the selected indices instead. These are 0-length if no selection is made. As a checkbox group is like both a checkbox and a radio button group, we can set the selected values three different ways. As with a checkbox, the selected values can be set by specifying a logical vector through the svalue<- method. As with radio-button groups, the selected values can also be set with a character vector indicating which labels should be selected, or if index=TRUE is given, using a numeric index vector.

That is, each of these has the same effect:

```
svalue(check_box_group) <- c("Flop")
svalue(check_box_group) <- c(FALSE, TRUE)
svalue(check_box_group, index = TRUE) <- 2
```

The labels are returned through the `[` method and, if the underlying toolkit allows it, set through the `[<-` method. As with gradio, the length method returns the number of items.

### A combo box

Combo boxes are constructed by gcombobox.7 As with the other selection widgets, the choices are specified to the argument items. However, this may be a vector of values or a data frame in which the first column defines the choices. For toolkits that support icons in the combo box widget, if the data is specified as a data frame, the second column may be used to signify a stock icon to decorate a selection, and, by design (but implemented only for gWidgetsQt), a third column specifies a tooltip to appear when the mouse hovers over a possible selection.

The combo box in Figure 4.3 could be coded with:

```
window <- gwindow("gcombobox example")
combo_box <- gcombobox(c("None", "Low", "High"), cont = window)
```

This example shows how to create a combo box to select from the available stock icons. For toolkits that support icons in a combo box, the icons appear next to the label.

```
# gWidgets icons
nms <- getStockIcons()
DF <- data.frame(names = names(nms), icons = names(nms),
                 stringsAsFactors = FALSE)
window <- gwindow("Combo box with icons example")
combo_box <- gcombobox(DF, cont = window)
```

The argument editable accepts a logical value indicating whether the users can supply their own values by typing into a text-entry area. The default is FALSE. When editing is possible, the constructor, like gedit, also supports the coerce.with argument.

7Some make a distinction between drop-down lists and combo boxes, the latter allowing editing. We don't here, although we note that the constructor gdroplist is an alias for gcombobox.





![](img/b954c997605e3b9e63bd4fa3699aae4a_78_0.png)

图 4.4: 用于为 mean.default 调用收集参数的 GUI。

### 方法

当前选定的值通过 svalue 方法返回。如果 index 为 TRUE，则尽可能给出所选项目的索引。可以通过 svalue<- 方法按值设置值，如果 index 为 TRUE，则按索引设置。[ 方法返回数据存储中的项目，[<- 用于向数据存储分配新值。该值可以是向量，或者如果正在分配图标或工具提示，则可以是数据框。length 方法返回可能选择的数量。

当小部件状态更改时，会调用默认处理程序。这也别名为 addHandlerClicked。当 editable 为 TRUE 时，addHandlerKeystroke 方法设置一个处理程序以响应按键事件。

## 示例 4.4: 更新组合框

许多 GUI 中的常见功能是：一旦做出选择，一个组合框就会更新另一个组合框。以下示例采用这种设计来创建一个简单的 GUI，用于收集计算数值变量均值的参数（图 4.4）。

我们在以下命令中使用 ProgGUIinR 包中的函数，以返回数据框名称和数值变量的字符向量。

```
avail.DFs <- function() {
c("", "GlobalEnv", ProgGUIinR:::avail_dfs(.GlobalEnv))
}
```

```
get.numeric <- function(where) {
val <- get(where, envir = .GlobalEnv)
ProgGUIinR:::find_vars(val, is.numeric)
}
```

我们的布局使用嵌套组和 glayout 容器。

```
window <- gwindow("Find the mean", visible = FALSE)
group <- ggroup(cont = window, horizontal = FALSE)
group1 <- ggroup(cont = group)
glabel("Select data frame:", cont = group1)
df_combo_box <- gcombobox(avail.DFs(), cont = group1)
##
frame <- gframe("Arguments:", cont = group, horizontal=FALSE)
enabled(frame) <- FALSE
lyt <- glayout(cont = frame, expand = TRUE)
widget_list <- list()
##
lyt[1,1] <- "x"
lyt[1,2] <- (widget_list$x <- gcombobox("
 cont = lyt))
##
lyt[2,1] <- "trim"
lyt[2,2] <-
(widget_list$trim <- gslider(from = 0, to = 0.5, by = 0.01,
 cont = lyt))
##
lyt[3,1] <- "na.rm"
lyt[3,2] <-
(widget_list$na.rm <- gcheckbox("", checked = TRUE,
 cont = lyt))
group2 <- ggroup(cont = group)
compute_button <- gbutton("compute", cont = group2)
```

我们将主要小部件存储在一个列表中，其名称与我们函数 mean.default 的参数匹配。此外，x 组合框的初始参数在某些工具包下会填充宽度。

以下是当数据框选择组合框更改时如何更新 x 组合框。如果存在值，我们启用小部件，然后用数值变量的名称填充次要组合框。

```
addHandlerChanged(df_combo_box, handler = function(h,...) {
 val <- svalue(h$obj)
 enabled(frame) <- val != ""
 enabled(compute_button) <- val != ""
 if(val != "")
 widget_list$x[] <- get_numeric(val)
 svalue(widget_list$x, index = TRUE) <- 0
 })
```

由于我们将小部件存储在适当命名的列表中，可以方便地使用 do.call（如下）在几行内为 compute_button 按钮编写回调。唯一的诀窍是将变量名替换为其实际值。

```
addHandlerChanged(compute_button, handler = function(h,...) {
out <- lapply(widget_list, svalue)
out$x <- get(out$x, get(svalue(df_combo_box)),
             envir = .GlobalEnv))
print(do.call(mean.default, out))
})
```

## 滑块控件

gslider 构造函数创建一个刻度小部件，允许用户从指定序列中选择一个值。基本参数与 R 中的 seq 函数相同：from、to 和 by。但是，如果 from 是向量，则假设它提供了一组可供选择的有序值。除了指定序列的参数外，value 参数用于设置小部件的初始值，horizontal 控制滑块的绘制方式，TRUE 表示水平，FALSE 表示垂直。

在图 4.3 中，滑块用于更新亮度。调用类似于：

```
window <- gwindow("Slider example")
brightness <- gslider(from = -1, to = 1, by = .05, value = 0,
                     handler = function(h,...) {
                       cat("Update picture with brightness", svalue(h$obj),"\n")
                     }, cont = window)
```

svalue 方法返回当前选定的值。[<- 方法可用于更新可供选择的值序列。

在图 4.3 中，使用了 gWidgetsRGtk2 包。该工具包显示带有当前值的工具提示；对于其他工具包，滑块实现不显示值。我们可以添加一个标签来显示此值（或将滑块与旋钮按钮结合）。添加标签遵循以下模式：

```
window <- gwindow("Add a label to the slider", visible=FALSE)
group <- ggroup(cont = window, expand = TRUE)
slider <- gslider(from = 0, to = 100, by = 1, cont = group,
                 expand = TRUE)
label <- glabel(sprintf("%3d", svalue(slider)), cont = group)
font(label) <- c(family = "monospace")
addHandlerChanged(slider, function(h,...) {
  svalue(h$action) <- sprintf("%3d", svalue(h$obj))
}, action = label)
visible(window) <- TRUE
```

（使用 sprintf 和等宽字体可确保标签占用固定空间。）

## 旋钮按钮控件

由 gspinbutton 构造的旋钮按钮控件在用于数值数据时与 gslider 类似，但为用户提供了一种更精确的选择值的方式。必须指定 from、to 和 by 参数。digits 参数指定显示的位数。

在图 4.3 中，旋钮按钮用于调整对比度，它期望一个数值。以下示例将重现此功能：

```
window <- gwindow("Spin button example")
spin_button <- gspinbutton(from = 0, to = 10, by = .05,
       value = 1, cont = window)
```

## 从文件系统选择

gfile 对话框允许我们从文件系统选择文件或目录。这是一个模态对话框，返回所选文件或目录的名称。gfilebrowse 构造函数创建一个带有按钮的小部件，用于启动此选择。

图 4.3 中的“打开”按钮绑定到此操作：

```
f <- gfile("Open an image file",
           type="open",
           filter=list("Image file" = list(
             patterns = c("*.gif", "*.jpg", "*.png")
             ),
           "All files" = list(patterns = c("*.*"))
           ))
if(!is.na(f))
  readImage(f) ### ...
```

选择类型由 type 参数指定，open 用于选择现有文件，save 用于选择要写入的文件，selectdir 用于选择目录。filter 参数取决于工具包。对于 RGtk2，上面使用的 filter 参数将过滤可能的选择。对话框返回文件路径，如果对话框被取消，则返回 NA。

尽管处理返回值足够简单，但如果需要，可以向构造函数指定一个处理程序，以在文件或目录名上调用。处理程序第一个参数的 file 组件包含文件名。

## 选择日期

gcalendar 构造函数返回一个用于选择日期的小部件。如果底层工具包中有原生小部件，则这将是一个带有按钮的文本区域，用于打开日期选择小部件。否则它只是一个文本输入小部件。text 参数指定初始文本。日期格式由 format 参数指定。

该小部件的方法继承自 gedit。特别是，svalue 方法返回文本框中的文本，作为由 format 参数指定的值格式化的字符向量。要返回不同类的值，请将函数（如 as.Date）传递给 coerce.with 参数。

![](img/b954c997605e3b9e63bd4fa3699aae4a_82_0.png)

图 4.5: 显示高级搜索功能的文件搜索对话框。

## 示例 4.5: 从文件系统选择

我们回到第 2 章中用作示例的文件选择 GUI。我们的目标是添加更多功能以支持高级搜索。假设我们有一个 file.search 函数，除了模式和目录的参数外，还有用于传递日期字符串的参数；用于传递描述性小、中或大的 size 参数；以及一个 visible 参数，用于指示是否应查看所有文件（包括点文件）。

我们希望更新 GUI 以收集这些值。由于这些是高级选项，我们希望用户仅在请求时才能访问。我们使用 gexpdgroup 来提供此功能。这里我们定义布局的附加代码：

```
adv_search <- gexpdgroup("Advanced search:",
  cont = nested_group)
visible(adv_search) <- FALSE
lyt <- glayout(cont = adv_search)
lyt[1,1] <- "Recursive"
lyt[1,2] <- (adv_re <-
  gcheckbox("search directories", checked = TRUE, cont=lyt))
lyt[2,1] <- "Size"
lyt[2,2] <- (adv_size <-
  gcombobox(c("", "small", "medium", "large"), cont = lyt))
lyt[3,1] <- "All files"
lyt[3,2] <- (adv_visible <-
  gradio(c(TRUE, FALSE), horizontal = TRUE, cont = lyt))
```





lyt[4,1] <- "Last modified"
lyt[4,2] <- (adv_modified <-
gcalendar("", format = "%Y-%m-%d", con = lyt))

As can be seen (Figure 4.5), we use a grid layout and a mix of the controls offered by gWidgets.

We modify our button handler so that it uses these values, if specified.

```
addHandlerChanged(btn, handler=function(h,...) {
  pattern <- glob2Rx(svalue(txt_pattern))
  start_at <- svalue(start_dir)
  modified <- NULL
  size <- NULL

  ## from advanced
  subfolders <- svalue(adv_rec)
  visible <- svalue(adv_visible)
  if((tmp <- svalue(adv_size)) != "") size <- tmp
  if((is.na(tmp <- svalue(adv_modified)))) modified <- tmp

  ## file name call
  file_names <- file_search(pattern, start_at, subfolders,
                            modified = modified,
                            size = size, visible = visible)
  dispose(search_results) # clear
  if(length(file_names))
    svalue(search_results) <- file_names
  else
    galert("No matching files found", parent = window)
})
```

### 4.5 表格数据的显示

The gtable constructor produces a widget that displays data in a tabular format from which the user can select one (or more) rows. The performance under gWidgets2Rtk2 and gWidgetsQt is much faster and able to handle larger data stores than under gWidgetstcltk, as there is no enhanced data frame model in Tcl/Tk. At a minimum, all perform well on moderate-sized data sets (ten or so columns and fewer than 500 rows).

The gtable widget shows clearly the tradeoffs between using gWidgets and a native toolkit under R. As will be seen in later chapters, setting up a table to display a data frame using the toolkit packages directly involve a fair amount of coding as compared to gtable, which makes it very easy. However, gWidgets provides far less functionality. For example, there is no means to adjust the formatting of the displayed text, or to embed other widgets, such as check boxes, into the tabular display.

For gWidgets2RGtk2, the gdfedit widget can show very large tables taking advantage of the underlying RGtk2Extras package.

The data is specified through the items argument. This value may be a data frame, matrix, or vector. Vectors and matrices are coerced to data frames, with stringsAsFactors=FALSE. The data is presented in a tabular form, with column headers derived from the names attribute of the data frame (but no row names). The items argument can be a 0-row data frame, but the column classes must match the eventual data to be used.

To illustrate, a widget to select from the available data frames in the global environment can be generated with:

```
window <- gwindow("gtable example")
DFs <- gtable(DGuiRln::avail_dfs()), cont = window)
```

Often the table widget is added to a box container with the argument expand=TRUE. Otherwise, the size of the widget should be specified through size=. This size can be a list of components width and height (pixel widths). As well, the component columnWidths can be used to specify the column widths. (Otherwise a heuristic is employed.)

### Icons

The icon.FUN argument can be used to place a stock icon in a left-most column. This argument takes a function of a single argument – the data frame being shown – and should return a character vector of stock icon names, one for each row.

### Selection

Users can select by case (row) – not by observation (column) – from this widget. The actual value returned by a selection is controlled by the constructor's argument chosencol, which specifies which column's value will be returned for the given index, as the user can specify only the row. The multiple argument can be specified to allow the user to select more than one row.

### Methods

The svalue method will return the currently selected value. If the argument index is specified as TRUE, then the selected row index (or indices) will be returned. These refer to the data store, not the visible data, when filtering is being used (below). The argument drop specifies whether just the chosen column's value is returned (the default) or, if specified as FALSE, the entire row is.

The underlying data store is referenced by the [ method. (That is matrix-like access is supported, but not list-like.) Indices can be used to access a slice. Values can be set using the [<- method, but be warned that this method is not as flexible as assigning to a data frame. The underlying toolkit may not like to change the type of data displayed in a column or reduce the number of columns displayed, so when updating a column do not assume some underlying coercion, as can happen with R's data frames. (This is why the initial items, even if specified through a 0-row data frame, need to be of the correct class.)

### 4.6 gWidgets：控件小部件

To replace the data store, the [<- can be used, as with obj[] <- new_data_frame. The methods names and names<- refer to the column headers, and dim and length the underlying dimensions of the data store.

To update the list of data frames in our DFs widget, we can define a function such as the following:

```
updateDfs <- function() {
  DFs[] <- ProgGUIinR:::avail_dfs()
}
```

Handlers Selection is done through a single click. The addHandlerClick method can be used to assign a handler to a change of selection event. The default handler, addHandlerDoubleclick, will assign a handler for a double-click event. Also of interest are the addHandlerRightclick and add3dMousePopupMenu methods for assigning handlers to right-click events.

To add a handler to the data-frame selection widget above, we could have:

```
addHandlerDoubleclick(DFs, handler = function(h,...) {
  val <- svalue(h$obj)
  print(summary(get(val, envir = .GlobalEnv))) # some action
})
```

## 示例 4.6：折叠因子

A somewhat tedious task in R is the recoding or collapsing of factor levels. This example provides a GUI to facilitate this. In Section 3.1 we provided a function to wrap this GUI within a modal dialog.

We will use a reference class, as it allows us to couple the main method and the widgets without worrying about scoping issues. For formatting purposes, we define the methods individually, then piece them together.

Our initialization call simply stores the values and then passes on the call to make the GUI.

```
initialize <- function(fac, cont = gwindow()) {
  old <- as.character(fac)
  make_gui(cont)
  callSuper()
}
```

This make_gui function does the hard work. (Figure 4.6 shows a screenshot.) We have just two widgets, placed in a paned group. The one on the left is a table that displays two columns: the old values and the collapsed or recoded values. The widget on the right is a combo box for entering a new factor level or selecting an existing level. The handler on the combo box updates the second column of the table to reflect the new values. We block any handler calls to avoid a loop when we set the index back to 0.

![](img/b954c997605e3b9e63bd4fa3699aae4a_86_0.png)

Figure 4.6: A GUI to facilitate the recoding or collapsing of a factor’s levels. For this, we select the desired levels to rename or collapse, then enter a new label on the right. Activating the combo box will update the “new” column on the left.

```
make_gui <- function(cont) {
  group <- gpanedgroup(cont = cont)
  levels <- sort(unique(as.character(old)))
  DF <- data.frame(original = levels,
                   new = levels, stringsAsFactors = FALSE)

  ## widget <<- tbl <- gtable(DF, cont = group, multiple = TRUE)
  size(tbl) <- c(300, 200)
  #
  nested_group <- ggroup(cont = group, horizontal = FALSE)
  instructions <- gettext("Select levels, then\
  enter a new combined level\
  by typing or selecting a level and then enter")
  #
  glabel(instructions, cont = nested_group)
  combo_box <- gcombobox(levels, selected = 0, editable = TRUE,
                         cont = nested_group)
  enabled(combo_box) <- FALSE
  #
  addHandlerClicked(widget, function(h,...) {
    ind <- svalue(widget, index = TRUE)
    enabled(combo_box) <- (length(ind) > 0)
  })
  #
  addHandlerChanged(combo_box, handler = function(h,...) {
    ind <- svalue(tbl, index = TRUE)
```





## 4. gWidgets: 控件小部件

```
if(length(ind) == 0)
  return()

#
tbl[ind,2] <- svalue(combo_box)
svalue(tbl, index = TRUE) <- 0
blockHandler(combo_box)
combo_box[ ] <- sort(unique(tbl[ ,2]))
svalue(combo_box, index = TRUE) <- 0
unblockHandler(combo_box)
})
}
```

此方法返回重新编码后的因子。该任务的繁琐之处在于对新水平的规范，而不一定是此部分。

```
get_value <- function() {
  "Return value with new levels"
  old_levels <- widget[,1]
  new_levels <- widget[,2]
  new <- old
  for(i in seq_along(old_levels)) # one pass
    new[new == old_levels[i]] <- new_levels[i]
  factor(new)
}
```

最后，我们将上述内容缝合为一个引用类：

```
CollapseFactor <- setRefClass("CollapseFactor",
  fields = list(
    old = "ANY",
    widget = "ANY"
  ),
  methods = list(
    initialize = initialize,
    make_gui = make_gui,
    get_value = get_value
  )
)
```

**过滤** 参数 filter.column 和 filter.FUN 允许我们指定用户是否可以过滤或限制数据存储中值的显示。最简单的情况是向 filter.column 参数指定一个列号。在这种情况下，将向小部件添加一个组合框，其值取自指定列中的唯一值。更改组合框的值将限制数据的显示，仅限于过滤列中的值与组合框值匹配的那些行。可以使用 filter.FUN 参数指定更高级的过滤。如果这是一个函数，则它接受参数 (data_frame, filter.by)，其中 data frame 是数据，而 filter.by 值是

![](img/b954c997605e3b9e63bd4fa3699aae4a_88_0.png)

图 4.7: 使用过滤器缩小表格数据显示范围的示例。

组合框的状态，其值通过参数 filter.labels 指定。此函数应返回一个逻辑向量，其长度与数据框中的行数匹配。仅显示对应 TRUE 值的行。

如果 filter.FUN 是字符串 "manual"，则可以使用 visible<- 方法来控制过滤，同样是通过指定适当长度的逻辑向量。有关应用，请参见示例 4.8。

### 示例 4.7：简单过滤

我们使用 MASS 包中的 Cars93 数据集来展示如何设置数据显示，该显示基于汽车类型提供简单过滤，汽车类型的值存储在第 3 列。

```
require(MASS)
window <- gwindow("gtable example")
tbl <- gtable(Cars93, chosencol = 1, filter.column = 3,
              cont = window)
```

下面演示了为双击事件添加处理程序。调用时，此处理程序会打印当前选定行的制造商和型号。

```
addHandlerChanged(tbl, handler = function(h,...) {
  val <- svalue(h$obj, drop = FALSE)
  cat(sprintf("You selected the %s %s", val[,1], val[,2]))
})
```

### 示例 4.8：更复杂的过滤

即使是中等大小的数据集，行数也可能相当多，在这种情况下，除非使用某种搜索或过滤数据的方法，否则使用表格进行选择很不方便。本示例显示许多可能的 CRAN 包，以展示如何使用 gedit 实例作为搜索框来过滤数据的显示（图 4.7）。使用了 addHandlerKeystroke 方法，以便在用户输入时更新搜索结果。

available.packages 函数返回一个包含所有可用包的数据框。如果未设置 CRAN 站点，系统将提示用户设置一个。

```
avail_pkgs <- available.packages() # pick a cran site
```

这个基本 GUI 非常简陋：例如，我们跳过添加文本标签来指导用户。

```
window <- gwindow("test of filter")
group <- ggroup(cont = window, horizontal = FALSE)
entry <- gedit("", cont = group)
tbl <- gtable(avail_pkgs, cont = group, filter.FUN = "manual",
              expand = TRUE)
```

"manual" 的 filter.FUN 值允许我们通过指定逻辑向量来进行过滤。

可能需要不同的搜索条件，因此使用函数将此代码与 GUI 代码分开是合理的。下面的函数使用 grep 进行匹配，以便可以使用正则表达式。另一个合理的选择是使用包的首字母。（该过滤也可以轻松地通过 filter.FUN 参数指定。）

```
our_match <- function(cur_val, vals) {
  grepl(cur_val, vals)
}
```

最后，addHandlerKeystroke 方法在编辑小部件获得焦点且每次释放按键时都会调用其处理程序。在这种情况下，处理程序使用 our_match 函数查找匹配的索引，将这些转换为逻辑格式，然后使用 gtable 的 visible<- 方法更新显示。

```
id <- addHandlerKeystroke(entry, handler = function(h, ...) {
  vals <- tbl[, 1, drop = TRUE]
  cur_val <- svalue(h$obj)
  visible(tbl) <- our_match(cur_val, vals)
})
```

### 示例 4.9：使用“观察者模式”编写工作区视图

本示例采用较长的方法来构建工作区浏览器。（较短的方法是使用 gvarbrowser）。目标是生成一个 GUI，允许用户查看当前工作区中的对象。我们希望此视图是动态的——当工作区发生变化时，我们希望视图更新。此外，我们可能希望有不同的视图，例如一个用于函数，一个用于数据集。这些视图都应当保持协调。

![](img/b954c997605e3b9e63bd4fa3699aae4a_90_0.png)

图 4.8: 显示全局工作区中对象的各种视图的笔记本。本示例使用观察者模式来保持视图同步。

这种模式——即中央动态数据源被许多不同的 GUI 组件使用和共享——是一种常见模式。为了应对 GUI 组件日益交织所带来的复杂性，已采用标准设计模式。对于此任务，通常使用观察者模式。该模式在 Head First Design Patterns[7] 中定义，用于描述一组对象之间的一对多关系，即当一个对象的状态发生变化时，所有其依赖对象都会收到通知。

图 4.9 显示了所涉及的两种不同类型对象的类图：

**可观察对象** 在发生更改时通知观察者的对象。基本方法是添加和删除观察者；并在发生更改时通知所有观察者。在我们的示例中，我们将创建一个工作区模型，当 R 的全局工作区发生更改时，它会通知各个观察者（视图）。

**观察者** 监听可观察对象更改的对象。观察者会向可观察对象注册，并通过调用观察者的 update 方法来接收更改通知。在我们的示例中，工作区的不同视图是观察者。

objectSignals 包提供了该模式的全面实现。在此基础上，objectProperties 包实现了属性：具有增强功能（包括可观察性）的字段。这些属性类似于我们稍后将在 GTK+ 和 Qt 库中看到的属性。我们使用 properties 函数创建一个“可观察”属性，并从 objectSignals 连接以添加观察者。当属性更改时，任何观察者都会收到通知。

[7] Eric T. Freeman, Elisabeth Robson, Bert Bates, and Kathy Sierra. Head First Design Patterns. O’Reilly Media, Inc, October 25, 2004.

![](img/b954c997605e3b9e63bd4fa3699aae4a_91_0.png)

图 4.9: 可观察对象和观察者类及其基本方法。可观察对象可能有许多观察者，在发生更改时，它们会通过其 update 方法收到通知。

我们的工作区模型中的数据按名称跟踪工作区中的对象，并记录每个变量的摘要。摘要使我们可以查看对象是否已更新，而不仅仅是重命名。由于通知视图可能代价高昂，我们将仅在发生更改时进行通知。

```
library(objectProperties)
require(digest)
WSModel <- setRefClass("WSModel",
    fields = c(
        properties = list(list(ws_objects = "character")),
        ws_objects_digests = "character"
    )
)
```

对于手头的任务，我们并没有真正的 set 方法。相反，我们定义了一个 refresh 方法来将工作区与我们的模型对象同步。当属性 ws_objects 被设置时，objectProperties 和 objectSignals 包会负责通知任何已注册的观察者。此模型需要跟踪底层工作区的更改。这可以通过定期调用 refresh 方法、通过 taskCallback 或由用户请求来完成。在下面的定义中，我们调用一个辅助函数来列出全局环境中的对象并为每个对象生成摘要。

```
WSModel$methods(
    .get_objects_digests = function() {
        "Helper function to return list with names, digests"
        items <- ls(envir = .GlobalEnv)
        objects <- mget(items, .GlobalEnv)
        trim <- !sapply(objects, is, class2 = "refClass")
        list(items[trim],
            sapply(objects[trim], digest))
    },
)
```



```
initialize = function() {
  objs <- .get_objects_digests() # call helper
  initFields(ws_objects = objs[[1]],
             ws_objects_digests = objs[[2]])
  callSuper()
},
refresh = function() {
  objs <- .get_objects_digests()
  cur_objects <- objs[[1]]
  cur_digests <- objs[[2]]
  ## changes?
  if(length(cur_digests) != ws_objects_digests ||
     length(ws_objects_digests) == 0 ||
     any(cur_digests != ws_objects_digests)) {
    ws_objects <<- cur_objects # signal
    ws_objects_digests <<- cur_digests
  }}
```

为了简化我们视图的工作，我们的模型提供了一个 get 方法，它会将返回值过滤到指定的类。这个类是用字符串指定的，并且可能包含非运算符。

```
WSModel$methods(
  get = function(klass) {
    "class a string, such as 'numeric' or '!function'"
    if(missing(klass) || length(klass) == 0)
      return(ws_objects)
    ## if we have klass, more work
    ind <- sapply(mget(ws_objects, .GlobalEnv),
                  function(x) {
                    any(sapply(klass, function(j) {
                      if(grepl("^!", j))
                        !is(x, substr(j, 2, nchar(j)))
                      else
                        is(x, j)
                    }))
                  })
    ##
    if(length(ind))
      ws_objects[ind]
    else
      character(0)
  })

```

最后，我们的模型定义了一个便捷方法，使用 objectProperties 的命名约定来添加观察者。

```
WSModel$methods(
  add_observer = function(FUN, ...) {
    .self$ws_objectsChanged$connect(FUN, ...)
  })
```

要使用这个模型，我们创建一个基础视图类，添加一个新方法来设置模型。视图至少有两个方法：一个用于刷新视图的 update 方法，以及一个用于设置模型的方法，这样它就可以充当观察者的角色。

```
WSView <- setRefClass("WSView",
    methods = list(
        update = function(model) {
            "Subclass this"
        },
        set_model = function(model) {
            FUN <- function() .self$update(model)
            model$add_observer(FUN)
        }
    )
)
```

下面的 WidgetView 类使用了模板方法模式，将构建小部件的工作通过对 initialize 的调用留给子类。

```
WidgetView <-
    setRefClass("WidgetView",
        contains = "WSView",
        fields = list(
            klass = character, # which classes to show
            widget = "ANY"
        ),
        methods = list(
            initialize = function(parent, model,
                klass=character(0), ...) {
                if(!missing(model)) set_model(model)
                if(!missing(parent)) init_widget(parent, ...)
                initFields(klass=klass)
                update(model)
                callSuper()
            },
            init_widget = function(parent, ...) {
                "Initialize widget"
            }
        )
    )
```

我们编写一个 WidgetView 的子类，使用 gtable 小部件来查看工作区对象：

```
TableView <-
    setRefClass("TableView",
        contains = "WidgetView",
        methods = list(
            init_widget = function(parent, ...) {
                widget <- gtable(makeDataFrame(character(0)),
                                 cont = parent, ...)
            },
            update = function(model, ...) {
              widget[] <<- makeDataFrame(model$get(klass))
            }))
```

这个小部件视图类的子类使用表格小部件显示工作区中的值。makeDataFrame 函数生成详细信息。我们现在转向定义该函数的任务。

为了生成每个对象的数据，我们定义了一些 S3 类。对于这个任务，这些类比引用类更方便。首先，我们想要一个关于对象大小的良好描述：

```
size_of <- function(x, ...) UseMethod("size_of")
size_of.default <- function(x, ...) "NA"
size_of.character <- size_of.numeric <-
function(x, ...) sprintf("%s elements", length(x))
size_of.matrix <- function(x, ...)
sprintf("%s x %s", nrow(x), ncol(x))
```

现在，我们希望对拥有的对象类型有一个简短的描述：

```
short_description <- function(x, ...)
UseMethod("short_description")
short_description.default <- function(x, ...) "R object"
short_description.numeric <- function(x, ...) "Numeric vector"
short_description.integer <- function(x, ...) "Integer"
```

下面的函数生成一个数据框，总结按名称传递给 x 的对象。这有点笨拙，因为数据是一行一行地传入，而不是一列一列，并且当 x 为空时我们希望有一个默认值。

```
makeDataFrame <- function(x, envir = .GlobalEnv) {
DF <- data.frame(variable = character(0),
                 size = character(0),
                 description = character(0),
                 class = character(0),
                 stringsAsFactors = FALSE)
if (length(x)) {
  obj <- mget(x, envir)
  short_class <- function(x) class(x)[1]
  DF <- data.frame(variable = x,
                   size = sapply(obj, size_of),
                   description = sapply(obj, short_description),
                   class = sapply(obj, short_class),
                   stringsAsFactors = FALSE)
}
DF
}
```

为了说明这个框架的灵活性，我们还定义了一个 WidgetView 的子类，用于在组合框中仅显示数据框。在 R GUI 中选择数据框是一项常见任务，这样可以使可能的选择与工作区保持同步。

```
DfView <-
setRefClass("DfView",
           contains = "WidgetView",
           methods = list(
             initialize = function(...) { klass <<- "data.frame" },
             init_widget = function(parent, ...) {
               DF <- data.frame("Data frames" = character(0),
                                stringsAsFactors = FALSE)
               widget <<- gcombobox(DF, cont = parent, ...)
             },
             update = function(model, ...) {
               widget[] <<- model$get(klass)
             }
           ))
```

我们可以将这些部分组合起来，创建一个简单的 GUI：

```
window <- gwindow()
notebook <- gnotebook(cont = window)
##
## model <- WSModel$new()
## basic view of certain classes
view <- TableView$new(parent = notebook, model = model,
                      label = "data",
                      klass=c("factor","numeric","character",
                              "data.frame","matrix","list"))
## view of non functions
view1 <- TableView$new(parent = notebook, model = model,
                       label = "not a function",
                       klass = "!function"
                       )
## view of all
view2 <- TableView$new(parent = notebook, model = model,
                       label = "all")
## a bit contrived here, but useful elsewhere
view3 <- DfView$new(parent = notebook, model = model,
                    label = "data frames")
#
model$refresh()
svalue(notebook) <- 1
```

## 4.6 层次数据的显示

gtree 构造函数可用于显示层次结构，例如文件系统或列表的组件。要使用 gtree，我们通过一个函数动态描述要显示的树，该函数根据父节点的路径计算子组件。虽然这种方法有点复杂，但它允许显示具有许多祖先的树，而无需在构建时计算整个树。

offspring 参数被赋予一个带有两个参数的函数：特定节点的路径，以及通过可选 offspring.data 参数传递的任意对象。这个函数应该返回一个数据框，每一行都指向节点的一个后代，其第一列是一个用于标识每个后代的键。

为了指示节点是否有后代，可以通过 hasOffspring 参数传递一个函数。这个函数接受 offspring 函数返回的数据框，并应返回一个逻辑向量，每个值指示哪些行有后代。如果在 offspring 函数内部计算这个更方便，那么当 hasOffspring 未指定且 offspring 返回的第二列是逻辑向量时，将使用该列。

作为示例，这个函数生成一个 offspring 函数来探索列表的层次结构。列表通过构造函数的 offspring.data 参数传入。

```
offspring <- function(path = character(0), lst, ...) {
  if (length(path))
    obj <- lst[[path]]
  else
    obj <- lst
  # <- function(i) is.recursive(i) & !is.null(names(i))
  data.frame(comps = names(obj),
             hasOffspring = sapply(obj, f),
             stringsAsFactors = FALSE)
}
```

上面的 offspring 函数将生成只有一列的树，因为数据框只有 comps 列来指定值。通过向上面的数据框添加列，例如记录变量类的列，可以轻松呈现更多信息。

为了查看上面的用法，我们定义一个列表来探索。

```
lst <- list(a = "1", b = list(a = "2", b = "3",
c = list(a = "4")))
window <- gwindow("Tree test")
tree <- gtree(offspring, offspring.data = lst, cont = window)
```





## 4. gWidgets: 控件小部件

单击用于选择一行。如果 multiple 参数被赋值为 TRUE，则允许多选。

对于某些工具包，可以使用 icon.FUN 参数指定在第一列旁边显示的库存图标。此函数（如 hasOffspring）以 offspring 返回的数据框作为参数，并应返回一个字符向量，每个条目指示要显示哪个库存图标。

对于某些工具包，必须在呈现前确定列类型（就像 gtable 所需的那样）。默认情况下，会使用参数 t=c()（指示根节点）调用 offspring。返回的数据框用于确定列类型。如果不正确，可以使用 col.types 参数。它应该是一个与 offspring 返回的列类型匹配的数据框。

### 方法

svalue 方法返回当前选中的键或节点标签。没有赋值方法。[ 方法返回当前选中节点的路径。这就是传递给 offspring 函数的内容。update 方法通过重新考虑根节点的子节点来更新显示的树。addHandlerDoubleclick 方法指定在双击事件时调用的函数。

### 示例 4.10：使用 gtree 探索递归分区

party 包为基于树的回归和分类模型实现了递归分区算法。该包为对象提供了出色的 plot 方法，但在此示例中，我们演示了如何使用 gtree 小部件来显示拟合对象的层次结构。由于直接处理返回对象并非易事，这样的 GUI 可能很有用。

首先，我们从包的 vignette 中出现的示例拟合一个模型。

```
require(party)
data("GlaucomaM", package = "ipred") # load data
gt <- ctree(Class ~ ., data = GlaucomaM) # fit model
```

party 对象通过其节点跟踪层次结构。该对象使用列表存储关于节点的数据，具有复杂的结构。接下来，我们定义一个 offspring 函数，它：

- 按编号跟踪节点，如 party 对象中所做，
- 通过 terminal 组件记录节点是否有后代（绕过 hasOffspring 函数），以及
- 计算创建节点的变量上的条件。

![](img/b954c997605e3b9e63bd4fa3699aae4a_98_0.png)

图 4.10：用于探索 party 包拟合模型返回值的 GUI。

对于此示例，树都是带有 0 或 2 个后代的二叉树，因此此数据框只有 0 或 2 行。

```
offspring <- function(key, offspring_data) {
    if(missing(key) || length(key) == 0) # which party node?
        node <- 1
    else
        node <- as.numeric(key[length(key)]) # key is a vector

    if(nodes(gt, node)[[1]]$terminal) # return if terminal
        return(data.frame(node = node, hasOffspring = FALSE,
            description = "terminal",
            stringsAsFactors = FALSE))

    DF <- data.frame(node = integer(2), hasOffspring=logical(2),
        description = character(2),
        stringsAsFactors = FALSE)

    ## party internals
    children <- c("left","right")
    ineq <- c("< ", " > ")
    varName <- nodes(gt, node)[[1]]$split$variableName
    splitPoint <- nodes(gt, node)[[1]]$split$splitpoint

    for(i in 1:2) {
        DF[i,1] <- nodes(gt, node)[[1]][[children[i]]][[1]]
        DF[i,2] <- nodes(gt, DF[i,1])[[1]]$terminal
        DF[i,3] <- paste(varName, splitPoint, sep = ineq[i])
    }
    DF # returns a data frame
}
```

我们创建一个简单的 GUI 来显示小部件（图 4.10）。

```
window <- gwindow("Example of gtree")
group <- ggroup(cont = window, horizontal = FALSE)
label <- glabel("Click on the tree to investigate the
partition", cont = group)
tree <- gtree(offspring, cont = group, expand = TRUE)
```

单击用于展开树。这里我们创建一个双击事件的绑定以生成基本图形。party 的 vignette 展示了如何为该模型拟合制作更复杂且更有意义的图形。

```
addHandlerDoubleclick(tree, handler = function(h, ...) {
  node <- as.numeric(value(h$obj))
  if(nodes(gt, node)[[1]]$terminal) { # if terminal plot
    weights <- as.logical(nodes(gt,node)[[1]]$weights)
    plot(response(gt)[weights, ])
  }
})
```

### 4.7 操作、菜单和工具栏

操作是非图形对象，表示可通过一个或多个小部件执行的应用程序命令。gWidgets 中的操作通过 gaction 构造函数创建。参数为 label、tooltip、icon、key.accel、parent，以及标准的 handler 和 action。

label 作为按钮、菜单项或工具栏按钮上的文本出现，而 icon（如果可能）会装饰同一元素。对于某些工具包，当鼠标悬停时 tooltip 会弹出。parent 参数用于指定其顶级容器将处理快捷方式的小部件。

### 方法

操作的主要方法是 svalue<-（用于设置标签文本）和 enabled<-（用于调整小部件是否对用户输入敏感）。操作的所有代理都通过一次调用设置。没有调用操作的方法。

### 按钮

可以通过将操作设置为 gbutton 构造函数的 action 参数来将其分配给按钮，在这种情况下，构造函数的所有其他参数都将被忽略。

```
window <- gwindow("gaction example")
action <- gaction("click me", tooltip = "Click for a message",
icon = "ok",
handler = function(h, ...) {
  print("Hello")
},
button <- gbutton(action = action, cont = window)
## .. to change
enabled(action) <- FALSE # can't click now
```

操作处理程序不会将发送者对象（上面的按钮）传回给它们。

### 工具栏

工具栏和菜单栏在 gWidgets 中使用 gaction 项实现。两者都使用操作组件的命名列表指定。

对于工具栏，此列表具有简单的结构。每个命名组件描述一个工具栏项或分隔符，其中工具栏项由 gaction 实例指定，分隔符由未指定容器的 gseparator 实例指定。

例如，首先我们定义一些操作：

```
stub <- function(b,...) gmessage("called handler",
parent = window)
action_list = list(
new = gaction(label = "new", icon = "new",
handler = stub, parent = window),
open = gaction(label = "open", icon = "open",
handler = stub, parent = window),
save = gaction(label = "save", icon = "save",
handler = stub, parent = window),
save.as = gaction(label = "save as...", icon = "save as...",
handler = stub, parent = window),
quit = gaction(label = "quit", icon = "quit",
handler = function(...) dispose(window), parent = window),
cut = gaction(label = "cut", icon = "cut",
handler = stub, parent = window)
)
```

然后工具栏列表可能如下所示：

```
window <- gwindow("gtoolbar example")
tool_bar_list<- c(action_list[c("new","save")],
sep = gseparator()),
action_list["quit"])
tool_bar <- gtoolbar(tool_bar_list, cont = window)
gtext("Lorem ipsum ...", cont = window)
```

gtoolbar 构造函数将列表作为其第一个参数。由于工具栏属于窗口，相应的 gWidgets 对象使用 gwindow 对象作为父容器。（某些工具包放宽了此限制，以允许其他容器。）style 参数可以是 "both"、"icons"、"text" 或 "both-horiz"，用于指定工具栏的呈现方式。

### 菜单栏和弹出菜单

菜单栏和弹出菜单的指定方式与工具栏类似，菜单项通过 gaction 实例定义，视觉分隔符通过 gseparator 实例定义。菜单与工具栏不同，因为子菜单需要嵌套结构。这是使用嵌套列表作为描述子菜单的组件来指定的。所有列表都有命名组件。在这种情况下，相应的名称标记子菜单项。对于菜单栏，通常所有顶级组件都是列表，但对于弹出菜单，情况不一定如此。

这样的列表示例可能是：

```
menu_bar_list <- list(list = list(
  new = action_list$new,
  open = action_list$open,
  save = action_list$save,
  "save as..." = action_list$save_as,
  sep = gseparator(),
  quit = action_list$quit
  ),
  edit = list(
    cut = action_list$cut
  )
)
```

图 4.11 显示了使用 gWidgetsRGtk2 的这个简单 GUI。在 Mac OS X 下，使用本机工具包时，菜单栏可能沿屏幕顶部绘制，符合该操作系统的惯例。

### 菜单栏和工具栏方法

工具栏和菜单栏实例的主要方法是 svalue 方法，它将返回列表。svalue<- 方法可用于重新定义菜单栏或工具栏。使用 add 方法将新项追加到现有菜单栏或工具栏，再次使用列表来指定新项。

这里我们展示如何禁用操作组。假设我们想在文本缓冲区中没有字符时禁用保存和剪切操作。我们可以使用这个处理程序：

```
no_changes <- c("save","save.as","cut")
keyhandler <- function(...) {
  for(i in no_changes) {
    enabled(action_list[[i]]) <-
      (nchar(svalue(text_widget)) > 0)
  }
}
```





![](img/b954c997605e3b9e63bd4fa3699aae4a_102_0.png)

图 4.11：装饰基本文本编辑小部件的菜单栏和工具栏。“保存”图标已禁用，因为缓冲区中没有输入文本。

```
addHandlerKeystroke(txt_widget, handler = keyhandler)
keyhandler()
```

### 弹出式菜单

可以通过 `add3rdMousePopupmenu` 构造函数（Mac OS X 上为 `control-button-1`）为右键单击事件创建弹出式菜单。该构造函数具有参数 `obj`，用于指定要启动弹出式菜单的小部件（如按钮），`menulist` 用于指定菜单，以及可选的 `action` 参数。

## 示例 4.11：弹出式菜单

本示例演示如何向按钮添加一个简单的弹出式菜单。

```
window <- gwindow("Popup example")
button <- gbutton("click me or right click me", cont = window,
 handler = function(h, ...) {
   cat("You clicked me\n")
 }
)
f <- function(h,...) cat("you right clicked on", h$action)
menu_bar_list <-
 list(one = gaction("one", action = "one", handler = f),
      two = gaction("two", action = "two", handler = f)
 )
add3rdMousePopupmenu(button, menu_bar_list)
```

## gWidgets：R 特定小部件

gwidgets 包提供了一些用于生成 GUI 的 R 特定小部件。表 5.1 列出了这些小部件。

表 5.1：gwidgets 中 R 特定小部件的构造函数表

| 构造函数 | 说明 |
| :--- | :--- |
| ggraphics | 可嵌入的图形设备 |
| ggraphicnotebook | 多设备笔记本 |
| gdf | 数据框编辑器 |
| gdfnotebook | 多个 gdf 实例的笔记本 |
| gvarbrowser | 用于浏览工作区变量的 GUI |
| gcommandline | 命令行小部件 |
| gformlayout | 从指定布局的列表创建 GUI |
| ggenericwidget | 基于函数的形式参数或定义列表为函数创建 GUI |

### 5.1 图形设备

某些工具包支持可嵌入的图形设备（gWidgetsRGtk2 通过 cairoDevice，gWidgetsQt 通过 qtutils）。在这种情况下，`ggraphics` 构造函数生成一个可以添加到容器中的小部件。参数 `width`、`height`、`dpi` 和 `ps` 与其他图形设备类似。

使用多个设备时，有必要在设备之间切换。在 `ggraphics` 实例中单击鼠标会将该设备设为当前设备。否则，可以使用 `visible<-` 方法将对象设为当前设备。`ggraphicnotebook` 创建一个笔记本，使用户可以轻松浏览多个图形设备。

小部件的默认处理程序由 `addHandlerClicked` 设置。鼠标单击的坐标（用户坐标）通过组件 `x` 和 `y` 传递给处理程序。此外，方法 `addHandlerChanged` 用于分配处理程序，以便在通过拖动鼠标选择区域时调用。组件 `x` 和 `y` 描述了绘制出的矩形，同样以用户坐标表示。

这展示了两者的用法：

```
library(gWidgets); options(guiToolkit = "RGtk2")
window <- gwindow("graphics example", visible = FALSE)
plot_device <- ggraphics(cont = window)
x <- mtcars$wt; y <- mtcars$mpg
# addHandlerClicked(plot_device, handler = function(h, ...) {
#   cat(sprintf("You clicked %.2f x %.2f\n", h$x, h$y))
# })
addHandlerChanged(plot_device, handler = function(h,...) {
  rx <- h$x; ry <- h$y
  if(diff(rx) > diff(range(x))/100 &&
     diff(ry) > diff(range(y))/100) {
    ind <- rx[1] <= x & x <= rx[2] & ry[1] <=y & y <= ry[2]
    if(any(ind)) {
      print(cbind(x = x[ind], y = y[ind]))
    }
  })
})
visible(window) <- TRUE
#
plot(x, y)
```

底层工具包可能会传递更多关于事件的信息，例如是否按下了修饰键，但这并不与工具包无关。

### 使用 tkplot

`tkplot` 提供了一种在 Tk GUI 中嵌入图形的方法，但它不是图形设备。因此，`gWidgetstcltk` 中没有 `ggraphics` 实现。不过，你可以嵌入 `tkplot`。以下是对 `tkplot` 帮助页面中示例的简单修改：

```
options(guiToolkit = "tcltk"); require(tkplot)
window <- gwindow("How to embed tkplot", visible = FALSE)
group <- ggroup(cont = window, horizontal = FALSE)
bb <- 1
img <- tkplot(getToolkitWidget(group),
              fun = function() plot(1:20,(1:20)^bb))
add(group, img)
f <- function(...) {
  b <- svalue(slider)
  print(b)
  if (b != bb) {
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_105_0.png)

图 5.1：用于过滤数据框并显示伴随图形的 GUI。

```
bb <- b
tkrreplot(img)
}
slider <- gslider(from = 0.05, to = 2, by = 0.05, cont = group,
             handler = f, expand = TRUE)
visible(window) <- TRUE
```

### 示例 5.1：用于过滤和可视化数据集的 GUI

用于数据分析的常见 GUI 应用程序包括可视化、查询、聚合和过滤数据集的手段。本示例展示了如何使用带有嵌入式图形设备的 gWidgets 创建此类 GUI。

此外，还展示了过滤后数据的可视化显示，以及过滤或缩小正在考虑的数据范围的手段（图 5.1）。虽然我们的示例功能并不十分丰富，但它说明了一个可以轻松扩展的框架。

本示例围绕过滤数据集展开；我们选择一个方便的数据集：

```
data("Cars93", package = "MASS")
```

## 5. gWidgets：R 特定小部件

我们使用一个笔记本来容纳两个选项卡，一个用于提供信息，一个用于主 GUI。这种基本设计来自 tibco.com 的 Spotfire 演示。

```
window <- gwindow("Spotfire example", visible = FALSE)
notebook <- gnotebook(cont = window)
```

我们使用一个简单的标签来显示信息，尽管在实际应用中，更详细的描述是合理的。

```
descr <- glabel(gettext("A basic GUI to explore a data set"),
cont = notebook, label = gettext("About"))
```

现在我们为第二个选项卡指定布局。这是一个由三个盒容器组成的嵌套布局。第一个 `group` 使用水平布局，我们在其中放入将使用垂直布局的盒容器。

```
group <- ggroup(cont = notebook, label = gettext("Explore..."))
left_group <- ggroup(cont = group, horizontal = FALSE)
right_group <- ggroup(cont = group, horizontal = FALSE)
```

左侧将包含一个嵌入式图形设备和过滤后数据的视图。`ggraphics` 小部件提供图形设备。

```
ggraphics(cont = left_group)
```

我们对数据的表格视图由 `gtable` 小部件提供，该小部件便于显示数据框。最后两个参数允许多选（用于在图形上标记点）以及通过 `visible<-` 方法进行过滤。除了表格之外，我们还添加了一个标签来显示正在显示的案例数量。该标签被放入一个盒容器中，并通过盒容器的 `addSpring` 方法强制靠右对齐。

```
tbl <- gtable(Cars93, cont = left_group, multiple = TRUE,
filter.FUN = "manual")
size(tbl) <- c(500, 200) # set size
label_group <- ggroup(cont = left_group)
addSpring(label_group)
no_cases <- glabel("", cont = label_group)
```

右侧面板用于为用户提供过滤显示的手段。我们将用于此目的的小部件放置在一个框架中，以指导用户。

```
filter_frame <- gframe(gettext("Filter by:"),
cont = right_group, expand = TRUE)
```

控件以网格形式布局。这里有两个用于过滤：类型和气缸数量。

```
lyt <- glayout(cont = filter_frame)
widget_list <- list() # store widgets
```

```
lyt[1,1] <- "Type:"
lyt[1,2] <- (widget.list$Type <-
    gcombobox(c("", levels(Cars93$Type)),
    cont = lyt))
lyt[2,1] <- "Cylinders:"
lyt[2,2] <- (widget.list$Cylinders <-
    gcombobox(c("", levels(Cars93$Cyl)), cont = lyt))
```

当然，我们可以使用更多条件进行过滤。上述过滤器自然由组合框表示。但是，根据数据类型，可以使用许多不同的样式。例如，可以使用复选框来过滤布尔数据，使用复选框组来允许多选，使用滑块来选择数值数据，或使用文本框来指定按字符串过滤。数据类型决定了这一点。在本示例中不需要，但由于布局已完成，我们可能有代码来初始化过滤器中的控件。添加这样的调用可以轻松保存 GUI 的状态。

我们现在进入使三个主要组件（显示、表格和过滤器）相互交互的任务。我们保持示例简单，但请注意，如果扩展示例，我们可能会使用示例 4.9 中介绍的观察者模式编写，因为这使得接口组件易于解耦。目前，我们定义函数调用来 a) 在过滤器更改时更新数据框，以及 b) 更新图形。

对于第一点，我们需要计算一个逻辑变量，指示要显示哪些行。在以下函数的定义中，我们使用全局变量 `widget_list`、`tbl` 和 `no_cases`。

```
update_data_frame <- function(...) {
    vals <- lapply(widget_list, sapply)
    vals <- vals[vals != ""]
    out <- sapply(names(vals), function(i) {
        Cars93[[i]] == vals[[i]]
    })
    ind <- apply(out, 1, function(x) Reduce("&&", x))
    ## update table
    visible(tbl) <- ind
    ## update label
    nsprintf <- function(n, msg1, msg2, ...)
        ngettext(n, sprintf(msg1, n), sprintf(msg2, n), ...)
    svalue(no_cases) <- nsprintf(sum(ind), "%s case", "%s cases")
}
```

下一个函数用于更新图形。实际应用程序将提供更具说服力的图表。

```
update_graphic <- function(...) {
    ind <- visible(tbl)
```



if(any(ind))
  plot(MPG.city ~ Weight, data = Cars93[ind,])
else
  plot.new()
}

我们现在添加一个处理程序，每当我们的某个组合框发生更改时就会调用它。该处理程序仅调用我们的两个更新函数。

```
callback <- function(h, ...) {
  update_data_frame()
  update_graphic()
}
sapply(widget_list, addHandlerChanged, handler = callback)
```

对于数据显示，我们希望允许用户通过单击表格中的某一行来查看单个案例。以下代码将实现此功能。

```
addHandlerClicked(tbl, handler = function(h,...) {
  update_graphic()
  ind <- svalue(h$obj, index = TRUE)
  points(MPG.city ~ Weight, cex = 2, col = "red", pch = 16,
         data = Cars93[ind,])
})
```

我们也可以使用 addHandlerChanged 方法在用户在图形设备中拖选一个区域时添加一个要调用的处理程序，但将此留给感兴趣的读者。

最后，我们使用初始图形绘制 GUI：

```
visible(window) <- TRUE
update_graphic()
```

### 5.2 数据框编辑器

gdf 构造函数返回一个用于编辑数据框的小部件。其意图是让每个工具包生成的小部件至少与 data.entry 函数一样强大。不同工具包之间的实现有所不同，有些提供的功能更多。下面我们描述它们的共同点：1

1 对于 gWidgetstcltk，没有用于编辑表格数据的原生小部件，因此使用 tktable 插件小部件（tktable.sourceforge.net）。如果未安装此项，将发出警告。同样，与 grapheR 一样，gWidgetstcltk 下的小部件速度较慢，但可以加载中等大小的数据框。

对于 gWidgetsRGtk2，还有 gdfedit 小部件，可以处理非常大的数据集，并具有许多改进的可用性功能。gWidgets 函数仅封装了来自 RGtk2Extras 的 gtkDFedit 函数。该函数未由 gWidgets 导出，因此在使用前必须加载工具包包。

```
window <- gwindow("gdf example")
DF <- gdf(mtcars, cont = window)
## ... do some edits ...
new_data_frame <- DF[] # store changes
```

某些工具包会针对不同的数据类型以不同方式呈现列，而某些工具包则对所有数据都使用字符值，因此在将值传输到 R 值时必须将其强制转换回原始类型。因此，列类型很重要。即使是从 0 行数据框开始，也应按需定义列类型。此外，因子类型和字符类型可能会被不同对待，尽管它们的呈现方式可能相似。

**方法** svalue 方法将返回所选值，或者如果给定 index=TRUE 则返回所选索引。svalue<- 方法用于按索引指定选择。这是一个行索引向量，或者对于某些工具包，是一个带有 rows 和 columns 组件的列表，用于指示要标记的选择。[ 和 [<- 方法可用于按索引从数据框中提取和设置值。与 gtable 类似，这些方法不如数据框灵活。特别是，可能无法通过这些方法更改列的类型，或添加新行或新列。不使用索引（如上面示例中的 df[]）将返回当前数据框。当替换调用中未指定索引时，可以完全替换当前数据框。

还定义了几个遵循数据框方法的方法：dimnames、dimnames<-、names、names<- 和 length。

以下方法可用于分配处理程序：addHandlerChanged（单元格更改）、addHandlerClicked、addHandlerDoubleclick。某些工具包还实现了 addHandlerColumnClicked、addHandlerColumnDoubleclick 和 addHandlerColumnRightclick。

gdfnotebook 构造函数生成一个笔记本，可以一次容纳多个数据框进行编辑。

### 5.3 工作区浏览器

工作区浏览器由 gvarbrowser 构造，提供了一种浏览和选择当前全局环境中对象的方法。此工作区浏览器使用树形小部件来显示项目及其命名组件。

svalue 方法使用 $-表示法返回当前选定值的名称，以引用子元素。可以在此字符串上调用 svalue 以获取相应的 R 对象。

默认处理程序对象会对通过 action 参数按名称指定的函数在对象上调用 do.call。（默认是打印

## 5. gWidgets：R 特定的小部件

对象的摘要)。此处理程序在双击时调用。单击用于选择。如果需要，可以传入其他处理程序函数。

update 方法将更新正在显示的项目列表。这可能很耗时。如果工作区大小足够小，会采用一些启发式方法自动完成此操作。否则，可以以编程方式完成。

### 示例 5.2：将拖放与 gWidgets 结合使用

我们使用拖放功能来创建一种从工作区浏览器绘制变量的方法。我们的基本布局非常简单。我们将工作区浏览器放在左侧，右侧有一个图形设备和几个标签作为放置目标。

```
window <- gwindow("Drag-and-drop example")
group <- ggroup(cont = window)
workspace_browser <- gvarbrowser(cont = group)
nested_group <- ggroup(horizontal = FALSE, cont = group,
                      expand = TRUE)
ggraphics(cont = nested_group)
xlabel <- glabel("", cont = nested_group)
ylabel <- glabel("", cont = nested_group)
clear <- gbutton("Clear", cont = nested_group)
```

我们创建一个函数来初始化界面。

```
init_txt <- "<Drop %s variable here>"
initUI <- function(...) {
  svalue(xlabel) <- sprintf(init_txt, "x")
  svalue(ylabel) <- sprintf(init_txt, "y")
  enabled(ylabel) <- FALSE
}
initUI() # initial call
```

将其分离出来使我们可以将其与清除按钮关联。

```
addHandlerClicked(clear, handler = initUI)
```

接下来，我们编写一个函数来更新用户界面。由于我们没有从 GUI 中抽象出数据，因此需要通过查询每个标签中的文本来确定 GUI 当前处于哪种状态。

```
updateUI <- function(...) {
  if(grepl(svalue(xlabel), sprintf(init_txt, "x"))) {
    # none set
    enabled(ylabel) <- FALSE
  } else if (grepl(svalue(ylabel), sprintf(init_txt, "y"))) {
    # x, not y
    enabled(ylabel) <- TRUE
    x <- eval(parse(text = svalue(xlabel)), envir=.GlobalEnv)
    plot(x, xlab = svalue(xlabel))
  } else {
    enabled(ylabel) <- TRUE
    x <- eval(parse(text = svalue(xlabel)), envir=.GlobalEnv)
    y <- eval(parse(text = svalue(ylabel)), envir=.GlobalEnv)
    plot(x, y, xlab = svalue(xlabel), ylab = svalue(ylabel))
  }
}
```

现在我们添加拖放信息。gWidgets 中的拖放支持通过三种方法实现：一种用于将小部件设置为拖放源（addDropSource），一种用于将小部件设置为放置目标（addDropTarget），一种用于在放置事件经过小部件时调用处理程序（addDropMotion）。

addDropSource 方法需要一个小部件和一个在启动拖放事件时调用的处理程序。该处理程序应返回将传递给放置目标的值。默认值是对对象调用 svalue 所返回的值。在此示例中，我们不需要设置此项，因为 gvarbrowser 已经使用子组件的美元符号表示法，将变量名作为放置数据调用此项。

addDropTarget 方法用于允许小部件接收放置的值，并指定在放置值时调用的处理程序。回调的第一个参数 h 的 dropdata 组件保存放置数据。在下面的示例中，我们使用它来更新接收器对象，即 x 标签或 y 标签。

```
dropHandler <- function(h, ...) {
  svalue(h$obj) <- h$dropdata
  updateUI()
}
addDropTarget(xlabel, handler = dropHandler)
addDropTarget(ylabel, handler = dropHandler)
```

addDropMotion 为拖放事件经过小部件时注册处理程序。我们的 GUI 不需要此功能。

### 5.4 帮助浏览器

ghelp 构造函数生成一个小部件，使用笔记本容器显示帮助页面。尽管 R 现在有通过 Web 浏览器动态查看帮助页面的优秀方式（特别是 helppr 包和标准内置帮助页面服务器），但此小部件提供了一种轻量级替代方案，可以嵌入到 GUI 中。

要添加帮助页面，请使用 add 方法，其中 value 参数描述所需页面。这可以是一个包含



topic，一个形式为 package:::topic 的字符串，用于指定包，或者一个带有命名组件 package 和 topic 的列表。notebooks 的 dispose 方法可用于移除当前标签页。

The ghelpbrowser constructor produces a stand-alone GUI for displaying help pages, running examples from the help pages or opening vignettes provided by the package. This GUI provides its own top-level window and does not return a value for which methods are defined.

ghelpbrowser 构造函数生成一个独立的 GUI，用于显示帮助页面、运行帮助页面中的示例或打开包提供的 vignettes。此 GUI 提供其自身的顶级窗口，并不返回有定义方法的值。

### 5.5 命令行小部件

A simple command line widget is created by the gcommandline constructor. This is not meant as a replacement for any of R's command lines, but is provided for light-weight usage. A text box allows users to enter R commands. The programmer may issue commands to be evaluated and displayed through the svalue<- method. The value assigned is a character string holding the commands. If there is a names attribute, the results will be assigned to a variable in the global workspace with that name. The svalue and [ methods return the command history.

简单的命令行小部件由 gcommandline 构造函数创建。这并非旨在替代 R 的任何命令行，而是为轻量级使用而提供的。一个文本框允许用户输入 R 命令。程序员可以通过 svalue<- 方法发出要评估和显示的命令。赋予的值是一个包含命令的字符串。如果存在 names 属性，结果将被赋予该名称的全局工作区中的变量。svalue 和 [ 方法返回命令历史记录。

### 5.6 简化对话框的创建

The gWidgets package has two means to simplify the creation of GUIs.2 The gformlayout constructor takes a list defining a layout and produces a GUI, the ggenericwidget constructor can take a function name and produce a GUI based on the formal arguments of the function. This too uses a list, which can be modified by the user before the GUI is constructed. We leave the details to their manual pages.

gWidgets 包有两种简化 GUI 创建的方法。2 gformlayout 构造函数接受一个定义布局的列表并生成一个 GUI，ggenericwidget 构造函数可以接受一个函数名并基于函数的形式参数生成一个 GUI。这也使用一个列表，用户可以在构建 GUI 之前对其进行修改。我们将详细内容留给它们的手册页。

2The tcltk package provides another, but is not discussed here. There are similar facilities in RGtk2Extras for RGtk2 and the fgui package can do such a thing for tcltk.

2 tcltk 包提供了另一种方法，但此处不予讨论。RGtk2Extras 为 RGtk2 提供了类似的功能，而 fgui 包可以为 tcltk 执行此类操作。

# 第二部分

## RGtk2 包

## 6. RGtk2：概述

As the name implies, the RGtk2 package is an interface, or binding, between R and GTK+, a mature, cross-platform GUI toolkit. The letters GTK stand for the GIMP ToolKit, with the word GIMP recording the origin of the library as part of the GNU Image Manipulation Program. GTK+ provides the same widgets on every platform, though it can be customized to emulate platform-specific look and feel. The library is written in C, which facilitates access from languages like R that are also implemented in C. GTK+ is licensed under the Lesser GNU Public License (LGPL), while RGtk2 is under the GNU Public License (GPL). The package is available from the Comprehensive R Archive Network (CRAN) at http://CRAN.R-project.org/package=RGtk2.

正如名称所暗示的，RGtk2 包是 R 与 GTK+ 之间的接口或绑定，GTK+ 是一个成熟的跨平台 GUI 工具包。GTK 字母代表 GIMP 工具包，其中 GIMP 一词记录了该库作为 GNU 图像处理程序一部分的起源。GTK+ 在每个平台上提供相同的小部件，尽管可以对其进行自定义以模拟特定平台的外观和感觉。该库用 C 编写，这有助于从像 R 这样也用 C 实现的语言中访问。GTK+ 根据较小 GNU 公共许可证（LGPL）授权，而 RGtk2 根据 GNU 公共许可证（GPL）授权。该包可从综合 R 存档网络（CRAN）获得，网址为 http://CRAN.R-project.org/package=RGtk2。

The name RGtk2 also implies that there exists a package named RGtk, which is indeed the case. The original RGtk is bound to the previous generation of GTK+, version 1.2. RGtk2 is based on GTK+ 2.0, the current generation. This book covers RGtk2 specifically, although many of the fundamental features of RGtk2 are inherited from RGtk.

RGtk2 这个名称也暗示存在一个名为 RGtk 的包，事实确实如此。原始 RGtk 绑定到 GTK+ 的上一代，即版本 1.2。RGtk2 基于 GTK+ 2.0，即当前一代。本书专门介绍 RGtk2，尽管 RGtk2 的许多基本功能都是从 RGtk 继承的。

RGtk2 provides virtually all of the functionality in GTK+ to the R programmer. In addition, RGtk2 interfaces with several other libraries in the GTK+ stack: Pango for font rendering; Cairo for vector graphics; Gdk-Pixbuf for image manipulation; GIO for synchronous and asynchronous input/output for files and network resources; ATK for accessible interfaces; and GDK, an abstraction over the native windowing system, supporting either X11 or Windows. These libraries are multi-platform and extensive, and have been used for many major projects, such as the Linux versions of FireFox and Open Office.

RGtk2 为 R 程序员提供了 GTK+ 中几乎所有的功能。此外，RGtk2 与 GTK+ 堆栈中的几个其他库进行接口：Pango 用于字体渲染；Cairo 用于矢量图形；Gdk-Pixbuf 用于图像处理；GIO 用于文件和网络资源的同步和异步输入/输出；ATK 用于可访问接口；以及 GDK，它是对原生窗口系统的抽象，支持 X11 或 Windows。这些库是多平台且广泛的，已用于许多主要项目，例如 FireFox 和 Open Office 的 Linux 版本。

The API of each of these libraries is mapped to R in a way that is consistent with R conventions and familiar to the R user. Much of the RGtk2 API consists of autogenerated R functions that call into one of the underlying libraries. For example, the R function gtkContainerAdd eventually calls the C function gtk_container_add. The naming convention is that the C name has its underscores removed and each following letter capitalized (camelCase style).

这些库中的每个库的 API 都以符合 R 约定且对 R 用户熟悉的方式映射到 R。RGtk2 API 的大部分由自动生成的 R 函数组成，这些函数调用底层库之一。例如，R 函数 gtkContainerAdd 最终调用 C 函数 gtk_container_add。命名约定是：C 名称的下划线被删除，随后的每个字母大写（驼峰式样式）。

The full API for GTK+ is quite large, and complete documentation of it is beyond our scope. However, the GTK+ documentation is algorithmically converted into the R help format during the generation of RGtk2. This allows the programmer to refer to the appropriate documentation within an R session without having to consult a web page, such as http://library.gnome.org/devel/gtk/stable/, which lists the C API of the stable version of GTK+.

GTK+ 的完整 API 非常庞大，对其的完整文档超出了我们的范围。但是，在生成 RGtk2 期间，GTK+ 文档会以算法方式转换为 R 帮助格式。这使程序员可以在 R 会话中查阅相应的文档，而无需查阅网页，例如 http://library.gnome.org/devel/gtk/stable/，该网页列出了 GTK+ 稳定版的 C API。

In this chapter, we give an overview of how RGtk2 maps the GTK+ API, including its classes, constructors, methods, properties, signals, and enumerations, to an R-level API that is relatively familiar to, and convenient for, an R user.

在本章中，我们概述了 RGtk2 如何将 GTK+ API（包括其类、构造函数、方法、属性、信号和枚举）映射到对 R 用户相对熟悉且方便的 R 级 API。

### 6.1 RGtk2 API 概要

Constructing a GUI with RGtk2 generally proceeds by constructing a widget and then configuring it by calling methods and setting properties. Handlers are connected to signals, and the widget is combined with other widgets to form the GUI. For example:

使用 RGtk2 构建 GUI 通常通过构建一个小部件，然后通过调用方法和设置属性来对其进行配置。处理程序连接到信号，小部件与其他小部件组合以形成 GUI。例如：

```
button <- gtkButton("Click Me")
button["image"] <- gtkImage(stock = "gtk-apply",
size = "button")
gSignalConnect(button, "clicked", function(button) {
message("Hello World!")
})
##
window <- gtkWindow(show = FALSE)
window$add(button)
window$showAll()
```

Once one understands the syntax and themes of the above example, it is only a matter of reading through the proceeding chapters and the documentation to discover all of the widgets and their features. The rest of this chapter will explain these basic components of the API.

一旦理解上述示例的语法和主题，只需阅读后续章节和文档即可发现所有小部件及其功能。本章余下部分将解释这些 API 的基本组件。

### 6.2 对象和类

In any toolkit, all widget types have functionality in common. For example, they are all drawn on the screen in a consistent style. They can be hidden and shown again. To formalize this relationship and to simplify implementation by sharing code between widget, GTK+, like many other toolkits, defines an inheritance hierarchy for its widget types. In the parlance of object-oriented programming, each type is represented by a class.

在任何工具包中，所有小部件类型都具有共同的功能。例如，它们都以一致的样式绘制在屏幕上。它们可以被隐藏并再次显示。为了形式化这种关系并通过在小部件之间共享代码来简化实现，GTK+ 像许多其他工具包一样，为其小部件类型定义了继承层次结构。在面向对象编程的术语中，每种类型都由一个类表示。

For specifying the hierarchy, GTK+ relies on GObject, a C library that implements a class-based, single-inheritance, object-oriented system. A GObject class encapsulates behaviors that all instances of the class share. Every class has at most one parent through which it inherits the behaviors of its ancestors. A subclass can override some specific inherited behaviors. The interface defined by a class consists of constructors, methods, properties, and signals.

为了指定层次结构，GTK+ 依赖于 GObject，这是一个实现基于类、单继承、面向对象系统的 C 库。GObject 类封装了类的所有实例共享的行为。每个类最多有一个父类，通过它继承其祖先的行为。子类可以覆盖某些特定的继承行为。类定义的接口由构造函数、方法、属性和信号组成。

The type system supports reflection, so we can, for example, obtain a list of the ancestors for a given class:

类型系统支持反射，因此我们可以，例如，获取给定类的祖先列表：

```
gTypeGetAncestors("GtkWidget")
```

```
[1] "GtkWidget" "GtkObject"
[3] "GInitiallyUnowned" "GObject"
```

For those familiar with object-oriented programming in R, the returned character vector could be interpreted as if it were a class attribute on an S3 object.

对于熟悉 R 中面向对象编程的人来说，返回的字符向量可以解释为 S3 对象上的类属性。

Single inheritance can be restrictive when a class performs multiple roles in a program. To circumvent this, GTK+ adopts the popular concept of the interface, which is essentially a contract that specifies which methods, properties and signals a class must implement. As with languages like Java and C#, a class can implement multiple interfaces, and an interface can be composed of other interfaces. An interface allows the programmer to treat all instances of implementing classes in a similar way. However, unlike class inheritance, the implementation of the methods, properties, and signals is not shared. For example, we list the interfaces implemented by GtkWidget:

当类在程序中扮演多种角色时，单继承可能具有局限性。为规避这一问题，GTK+ 采用了接口的流行概念，这本质上是一个合同，指定类必须实现哪些方法、属性和信号。与 Java 和 C# 等语言一样，一个类可以实现多个接口，一个接口可以由其他接口组成。接口允许程序员以类似的方式处理实现类的所有实例。但是，与类继承不同，方法、属性和信号的实现不共享。例如，我们列出 GtkWidget 实现的接口：

```
gTypeGetInterfaces("GtkWidget")
```

```
[1] "AtkImplementorIface" "GtkBuildable"
```

We explain the constructors, methods, properties, and signals of classes and interfaces in the following sections and demonstrate them in the construction of a simple “Hello World” GUI, shown in Figure 6.1. A more detailed and technical explanation of GObject is available in Chapter 11.

我们将在以下章节中解释类和接口的构造函数、方法、属性和信号，并在构建一个简单的“Hello World”GUI（如图 6.1 所示）中对其进行演示。关于 GObject 的更详细和技术性的解释可在第 11 章中找到。

### 6.3 构造函数

The next few sections will contribute to a unifying example that displays a button in a window. When clicked, the button will print a message to the R console. The first step in our example is to create a top-level window to contain our GUI. Creating an instance of a GTK widget requires calling a single R function, known as a constructor. Following R conventions, the constructor for a class has the same name as the class, except the first character is lowercase. The following statement constructs an instance of the GtkWindow class:

接下来的几个部分将有助于一个统一的示例，该示例在窗口中显示一个按钮。单击时，按钮将向 R 控制台打印一条消息。我们示例的第一步是创建一个顶级窗口来包含我们的 GUI。创建 GTK 小部件的实例需要调用一个称为构造函数的单个 R 函数。遵循 R 约定，类的构造函数与类名相同，只是首字符为小写。以下语句构造 GtkWindow 类的一个实例：



![](img/b954c997605e3b9e63bd4fa3699aae4a_117_0.png)

图 6.1：“Hello World”在 GTK+ 中。一个包含单个按钮的窗口，按钮显示文本为“Hello World”的标签。

```
window <- gtkWindow("toplevel", show = FALSE)
```

GtkWindow 构造函数的第一个参数指示窗口管理器将窗口视为顶级窗口。show 参数是每个小部件构造函数的最后一个参数。它指示小部件是否应在构造后立即可见。show 的默认值为 TRUE。在此示例中，我们希望推迟显示窗口，直到完成简单 GUI 的构建。

在 GTK+ 层级，一个类通常有多个构造函数，每个都作为单独的 C 函数实现。在 RGtk2 中，这些函数的名称都以 New 结尾。上面调用的“元”构造函数 gtkWindow 会根据提供的参数自动委托给一个低级构造函数。我们更喜欢这些更短、更灵活的构造函数，例如 gtkWindow 或 gtkButton，但请注意，它们的文档由 R 包作者提供，是对正式 API 的补充。这些构造函数可以接受许多参数，并且一次只能指定部分参数子集。例如，此调用

```
gtkImage(stock = "gtk-apply", size = "button")
```

仅使用两个参数，stock 和 size，这两个参数必须始终一起指定。完整的签名更复杂：

```
args(gtkImage)
```

```
function (size, mask = NULL, pixmap = NULL, image = NULL,
filename, pixbuf = NULL, stock.id, icon.set, animation,
icon, show = TRUE)
```

由 R 用户创建的 GTK+ 对象具有 R 级对象作为其代理。因此，window 是对 GtkWindow 实例的引用。引用对象在修改前不会被复制。这与大多数 R 对象的行为不同。例如，在数值向量上调用 abs 不会更改分配给原始符号的值：

```
a <- -1
abs(a)
```

```
[1] 1
```

```
a
```

```
[1] -1
```

然而，为我们的按钮设置文本标签将更改原始值：

```
gtkButtonSetLabel(button, "New text")
gtkButtonGetLabel(button)
```

```
[1] "New text"
```

如果此小部件在屏幕上显示，标签也会更新。

对象的类层次结构由 class 属性表示。我们根据 S3 约定解释该属性，因此类名称按从最派生到最不派生的顺序排列：

```
class(window)
```

```
[1] "GtkWindow"       "GtkBin"          "GtkContainer"
[4] "GtkWidget"       "GtkObject"       "GInitiallyUnowned"
[7] "GObject"
```

我们发现 GtkWindow 类从 GtkBin、GtkContainer、GtkWidget、GtkObject、GInitiallyUnowned 和 GObject 类继承方法、属性和信号。每种 GTK+ 小部件都继承自基类 GtkWidget，该类实现了所有小部件类共享的一般特征，例如存储位置和背景颜色的属性，以及用于隐藏、显示和绘制小部件的方法。我们还可以查询 window 以了解它实现的接口：

```
interface(window)
```

```
[1] "AtkImplementorIface" "GtkBuildable"
```

当底层 GTK+ 对象被销毁（即从内存中删除）时，代理对象的类会被设置为 <invalid>，表示它不再可操作。

### 6.4 方法

在我们的示例中，下一步是创建一个“Hello World”按钮，并将按钮放入我们已经创建的窗口中。这依赖于通过调用方法以编程方式操作小部件的理解。在 RGtk2 中，方法表示传递给小部件的一种消息。方法作为函数实现，以其类的实例作为第一个参数，并根据任何其他参数指示小部件执行某些行为。

虽然类信息以 S3 风格存储，但 RGtk2 引入了其自身的方法分派机制。1 调用 obj$method(...) 会解析为函数调用 f(obj, ...)。函数通过查找与模式 classNameMethodName 匹配的任何函数来确定，该模式是 class(obj) 或 interface(obj) 中的名称之一与方法名的串联。搜索从接口开始，按顺序遍历每个字符向量。

例如，如果 win 是 gtkWindow 实例，那么要解析调用 win$add(widget)，RGtk2 会考虑 gtkBuildableAdd、atkImplementorIfaceAdd、gtkWindowAdd、gtkBinAdd，最后找到 gtkContainerAdd，并将其作为 gtkContainerAdd(win, widget) 调用。RGtk2 对象的 $ 方法完成这项工作。

当我们将“Hello World”按钮添加到窗口并设置其大小时，我们利用了这种便利性：

```
button <- gtkButton("Hello World")
window$add(button)
window$setDefaultSize(200, 200)
```

上述代码调用了 gtkContainerAdd 和 gtkWindowSetDefaultSize 函数，减少了输入量，也降低了对用户记忆的要求。

理解这种机制使我们能够扩展 RGtk2 API。例如，我们可以通过以下方式扩展按钮 API：

```
gtkButtonSayHello <- function(obj, target)
obj$setLabel(paste("Hello", target))
button$sayHello("world")
button$getLabel()
```

[1] “Hello World”

所有小部件都继承一些常用方法，因为它们在基类 GtkWidget 中定义。这些方法包括：show 用于指定应绘制小部件；hide 用于在指定前隐藏小部件；destroy 用于销毁小部件并清除对其的任何引用；getParent 用于查找小部件的父容器；modifyBg 用于修改小部件的背景颜色；以及 modifyFg 用于修改小部件的前景颜色。

1 RGtk2 使用 R 的标准美元符号表示法（也用于引用类）进行基于类的方法分派。

### 6.5 属性

GTK+ API 使用属性来存储公共对象状态。属性类似于 R 属性，甚至更类似于 S4 插槽。它们是可继承的、有类型的、自描述的且封装的，因此对象可以拦截对底层数据（如果有）的访问（某些属性可能是完全动态的）。对象所属属性及其定义的列表由其 getPropInfo 方法返回。在对象上调用 names 会返回属性名称。属性名称的自动完成功能是副作用。对于刚刚定义的按钮，我们可以使用以下命令查看列出的前八个属性：

```
head(names(button), n = 8) # or $getPropInfo()
```

| | | |
|---|---|---|
| [1] | "use-action-appearance" | "related-action" |
| [3] | "user-data" | "name" |
| [5] | "parent" | "width-request" |
| [7] | "height-request" | "visible" |

一些常用属性包括：parent，用于存储父小部件（如果有）；user-data，允许我们与小部件一起存储任意数据；以及 sensitive，用于控制小部件是否可以接收用户事件。

访问这些属性有几种不同的方法。可以使用 get 或 set 方法分别获取或设置小部件的属性。set 函数将参数名视为属性名，并支持一次设置多个属性。在这里，我们在窗口左上角添加一个图标并设置标题：

```
image <- gdkPixbuf(filename = imagefile("rgtk-logo.gif"))
window$set(icon = image, title = "Hello World 1.0")
```

此外，大多数用户可访问的属性都有专门为其定义的 get 和 set 方法。例如，要设置窗口标题，我们可以使用 setTitle 方法，并使用 getTitle 验证更改。

```
window$setTitle("Hello World 1.0")
window$getTitle()
```

```
[1] "Hello World 1.0"
```

[ 和 <- 方法。RGtk2 提供了方便且熟悉的 [ 和 <- 方法来获取和访问对象的属性。在我们的示例中，我们可以检查窗口以确保它尚未可见，方法如下：



```
window["visible"]
```

```
[1] FALSE
```

最后，我们可以通过设置“visible”属性来使窗口可见，尽管调用 gtkWidgetShow 更为常规：

```
window["visible"] <- TRUE
window$show() # same effect
```

为了方便引用相应的帮助页面，我们在示例中倾向于使用完整的方法名，尽管有时会对常用属性使用更 R 风格的向量表示法。

### 6.6 事件和信号

在 RGtk2 中，用户操作（如鼠标单击、按键或拖放移动）会触发小部件发出相应的信号。通过指定在特定信号发出时调用的回调函数，可以使 GUI 具有交互性。

类或接口提供的信号由函数 gTypeGetSignals 返回。例如

```
names(gTypeGetSignals("GtkButton"))
```

```
[1] "pressed" "released" "clicked" "enter" "leave"
[6] "activate"
```

除了其他信号外，还显示了“clicked”信号。请注意，这仅列出了 GtkButton 直接提供的信号。要列出所有继承的信号，我们需要遍历层次结构，但在实际中很少这样做，因为文档中包含了信号信息。

gSignalConnect 函数将回调添加到小部件的信号。其签名为

```
args(gSignalConnect)
```

```
function (obj, signal, f, data = NULL, after = FALSE,
user.data.first = FALSE)
```

基本用法是调用 gSignalConnect 将回调函数 f 连接到对象 obj 上名为 signal 的信号。该函数返回一个用于管理连接的标识符。通常不需要保存它，但其用途将在后面讨论。

我们通过在“Hello World”示例中添加回调来演示 gSignalConnect，以便在单击按钮时将“Hello World”打印到控制台：

```
gSignalConnect(button, "clicked",
function(button) message("Hello World!"))
```

现在我们回顾其余参数。data 参数允许将任意数据传递给回调。user.data.first 参数指定 data 参数是应作为回调的第一个参数还是（默认情况下）最后一个参数。after 参数是一个逻辑值，指示回调是否应在默认处理程序之后调用（参见 ?gSignalConnect）。

每个信号的回调签名各不相同。除非 user.data.first 为 TRUE，否则第一个参数是小部件。根据信号类型，可能还有其他参数。对于窗口事件，第二个参数是 GdkEvent 类型，它可以携带有关所发生事件的额外信息。GTK+ API 列出了每个信号的签名。

重要的是要注意，小部件（以及可能的其他参数）是引用，因此对其操作会在回调之外产生副作用。这显然是一个关键特性，但对于 R 用户来说可能会感到惊讶。

```
window <- gtkWindow(); window['title'] <- "test signals"
x <- 1;
button <- gtkButton("click me"); window$add(button)
gSignalConnect(button, signal = "clicked",
               f = function(button) {
                 button$setData("x", 2)
                 x <- 2
                 return(TRUE)
               })
```

然后单击后，我们将得到

```
cat(x, button$getData("x"), "\n") # 1 and 2
```

1 2

窗口管理器事件发出的信号的回调预期返回一个逻辑值。未这样做可能会引发错误。返回值 TRUE 表示不应再调用其他回调，而 FALSE 表示应调用下一个回调。换句话说，返回值表示处理程序是否已消耗该事件。在以下示例中，当用户单击按钮时，仅执行前两个回调：

```
button <- gtkButton("click")
window <- gtkWindow()
window$add(button)
gSignalConnect(button, "button-press-event",
               function(button, event, data) {
                 message("hi"); return(FALSE)
               })
gSignalConnect(button, "button-press-event",
               function(button, event, data) {
                 message("and"); return(TRUE)
               })
gSignalConnect(button, "button-press-event",
               function(button, event, data) {
                 message("bye"); return(TRUE)
               })
```

每个信号可以分配多个回调。它们将按照绑定到信号的顺序进行处理。`gSignalConnect` 函数返回一个 ID，如果需要，可以使用 `gSignalHandlerDisconnect` 断开处理程序。要暂时阻止处理程序，请调用 `gSignalHandlerBlock`，然后调用 `gSignalHandlerUnblock` 以解除阻止。`gSignalConnect` 的帮助页面提供了详细信息。

### 6.7 枚举类型和标志

在示例开始时，我们这样构建窗口：

```
window <- gtkWindow("toplevel", show = FALSE)
```

第一个参数指示窗口类型。可能的窗口类型集合由 C 中称为 *枚举* 的内容指定。枚举中的一个值可以被视为 R 中长度为一的因子。枚举定义的可能值类似于因子水平。由于枚举在 R 中是外来的，`RGtk2` 接受枚举值的字符串表示，例如 "toplevel"。

对于每个 GTK+ 枚举，`RGtk2` 提供一个 R 向量，将昵称映射到底层数值。在上述情况下，该向量名为 `GtkWindowType`。

```
GtkWindowType
```

```
An enumeration with values:
toplevel popup
0 1
```

向量的名称指示枚举每个值允许的昵称。很少需要显式使用枚举向量；在大多数情况下（包括所有方法调用）指定昵称即可，并且更可取，因为这对人类读者来说更易于理解。

标志是枚举的扩展，其中每个成员的值都是唯一的 2 的幂，因此值可以明确地组合。标志枚举的一个示例是 `GtkWidgetFlags`。

```
GtkWidgetFlags
```

| toplevel | no-window | realized |
|---|---|---|
| 16 | 32 | 64 |
| mapped | visible | sensitive |
| 128 | 256 | 512 |
| parent-sensitive | can-focus | has-focus |
| 1024 | 2048 | 4096 |
| can-default | has-default | has-grab |
| 8192 | 16384 | 32768 |
| rc-style | composite-child | no-reparent |
| 16384 | 131072 | 262144 |
| app-paintable | receives-default | double-buffered |
| 524288 | 1048576 | 2097152 |
| no-show-all | | |
| 4194304 | | |

GtkWidgetFlags 表示可以在小部件上设置的可能标志。我们可以检索当前在窗口上设置的标志：

```
window$flags()
```

```
GtkWidgetFlags: toplevel, realized, mapped, visible,
sensitive, parent-sensitive, double-buffered
```

标志值可以使用 |（按位或）组合。& 函数（按位与）允许我们检查一个值是否属于某个组合。例如，我们可以检查窗口是否为顶层：

```
(window$flags() & GtkWidgetFlags["toplevel"]) > 0
```

```
[1] TRUE
```

### 6.8 事件循环

RGtk2 通过将 R 循环视为主循环并在 R 空闲时迭代 GTK+ 事件循环，来集成 GTK+ 和 R 事件循环。在长时间计算期间，GUI 可能看起来无响应。为避免这种情况，应将以下结构插入到长时间运行的算法中，以确保定期处理 GTK+ 事件：

```
while(gtkEventsPending())
gtkMainIteration()
```

这通常很有用，例如，用于更新进度条。

如果以非交互方式运行 RGtk2 脚本（例如，通过分配图标在 Windows 下启动 GUI），R 将在脚本结束后退出，GUI 将在出现后立即消失。为解决此问题，请调用函数 gtkMain 运行主循环，直到调用函数 gtkMainQuit。由于没有交互会话，gtkMainQuit 应通过某个事件处理程序调用。

### 6.9 从 Glade 导入 GUI

本书几乎完全专注于 GUI 的直接程序化构建。一些开发者更喜欢通过在另一个 GUI 中指向、单击和拖拽来可视化构建 GUI，这可能被称为 GUI 构建器，一种 RAD（快速应用开发）工具。Glade 是 GTK+ 的主要 GUI 构建器，并将界面导出为可由 GtkBuilder 加载的 XML。它可从 http://glade.gnome.org/ 免费获取，适用于所有主要平台。文档也位于该位置。

我们将假设读者已将界面保存为名为 buildable.xml 的 GtkBuilder XML 文件，并准备使用 RGtk2 加载它：

```
builder <- gtkBuilder()
builder$addFromFile("buildable.xml")
```

```
$retval
[1] 1

$error
NULL
```

getObject 按 ID 提取小部件，该 ID 由用户通过 Glade 指定。通常只需加载顶级小部件（在本示例中名为 dialog1）并显示它即可：

```
dialog1 <- builder$getObject("dialog1")
dialog1$showAll()
```

要为 GUI 添加所有行为，我们需要将 R 函数注册为信号处理程序。在 Glade 中，用户应指定 R 函数的名称作为某个信号的处理程序。RGtk2 扩展了 GtkBuilder 以查找函数并将其连接到相应的信号。假设用户已将 ok_button_clicked 函数命名为 GtkButton 上 clicked 信号的处理程序。connectSignals 方法将建立该连接以及界面中的任何其他连接：

```
ok_button_clicked <- function(button, userData) {
  message("hello world.")
}
builder$connectSignals()
```

GUI 现在应该可以使用了。





## 7. RGtk2: 窗口、容器和对话框

本章介绍 GTK+ 提供的顶级窗口、对话框和容器对象。

### 7.1 顶级窗口

如我们在“Hello World”示例中所见，顶级窗口由 `gtkWindow` 构造函数构建。该函数具有参数 `type`，用于指定要创建的窗口类型。默认值为顶级窗口，我们将始终使用它，因为另一种是弹出窗口，用于内部用途，例如实现菜单。第二个参数是 `show`，默认值为 `TRUE`，表示应显示窗口。如果设置为 `FALSE`，则窗口（如其他小部件一样）可以稍后通过调用其 `show` 方法来显示。`showAll` 方法也会显示任何子组件。这些操作可以通过 `hide` 和 `hideAll` 撤销。

与所有对象一样，窗口具有多个属性。窗口标题存储在 title 属性中。与往常一样，此属性可以通过“get”和“set”方法 `getTitle` 和 `setTitle` 访问，或使用 `[` 函数。例如，以下代码设置一个带有标题的新窗口。

```
window <- gtkWindow(show=FALSE)    # use default type
window$setTitle("Window title")    # set window title
window['title']                    # or use getTitle
```

```
[1] "Window title"
```

```
window$setDefaultSize(250,300)    # 250 wide, 300 high
window$show()                      # show window
```

**窗口大小** 窗口的初始大小可以通过 `setDefaultSize` 方法设置，如上所示，该方法接受以像素指定的宽度和高度参数。此规范允许调整窗口大小，但必须在窗口绘制之前进行，因为之后窗口将受窗口管理器控制。`setSizeRequest` 方法将请求最小大小，窗口管理器通常会遵守，只要不违反最大边界。要固定窗口大小，可以将 resizable 属性设置为 FALSE。

### 向窗口添加子组件

窗口是一个容器。GtkWindow 继承自 GtkBin，GtkBin 派生自 GtkContainer，且只允许一个子组件。与之前一样，此子组件通过 add 方法添加。我们通过向窗口添加一个简单标签来说明基础知识。

```
window <- gtkWindow(show = FALSE)
window$setTitle("Hello World")
label <- gtkLabel("Hello World")
window$add(label)
```

要在窗口中显示多个小部件，只需将非 GtkBin 容器作为子小部件添加即可。我们将在第 7.2 节讨论其他容器类型。

### 销毁窗口

窗口通常由窗口管理器关闭。最常见的情况是，用户单击标题栏上的关闭按钮时发生这种情况。当这种情况发生时，窗口管理器请求删除窗口，并发出 delete-event 信号。与任何窗口管理器事件一样，如果连接到 delete-event 的回调返回 TRUE，则默认处理程序会被覆盖。这在关闭窗口前确认用户意图时很有用。例如：

```
gSignalConnect(window, "delete-event", function(event, ...) {
  dialog <- gtkMessageDialog(parent = window, flags = 0,
    type = "question",
    buttons = "yes-no",
    "Are you sure you want to quit?")
  out <- dialog$run(); dialog$destroy()
  out != GtkResponseType["yes"]
})
```

（我们将在第 7.3 节介绍消息对话框的用法。）删除的契约是窗口不应再在屏幕上可见。不需要从内存中删除实际窗口对象，尽管这是默认行为。调用 hideOnDelete 方法将窗口配置为隐藏但不销毁自身。

也可以通过调用 destroy 方法以编程方式关闭窗口：

```
window$destroy()
```

### 瞬态窗口

新窗口可以是独立的顶级窗口，也可以与其他窗口关联。例如，对话框通常与主文档窗口关联。setTransientFor 方法指定瞬态（对话框）窗口关联的窗口。这向窗口管理器提示，瞬态窗口应保持在其父窗口之上。相对于父窗口的位置可以通过 setPosition 指定，该方法接受 GtkWindowPosition 枚举中的值。可选地，可以设置对话框随其父窗口一起销毁。例如：

```
## create a window and a dialog window
window <- gtkWindow(show = FALSE)
window$setTitle("Top level window")
##
##
dialog <- gtkWindow(show = FALSE)
dialog$setTitle("dialog window")
dialog$setTransientFor(window)
dialog$setPosition("center-on-parent")
dialog$setDestroyWithParent(TRUE)
window$show()
dialog$show()
```

上述代码从头生成一个非模态对话框窗口。由于其瞬态特性，它可以隐藏顶级窗口的部分内容，但与模态对话框不同，它不会阻止该窗口接收事件。GTK+ 提供了许多方便的高级对话框，将在第 7.3 节讨论，这些对话框支持模态操作。

### 7.2 布局容器

构建顶级窗口后，还需要用构成 GUI 的控件填充窗口。由于这些控件是图形的，它们必须占据屏幕上的特定区域。该区域可以指定为固定矩形。但是，作为用户界面，GUI 是动态且交互的。小部件的大小约束会发生变化，窗口也会被调整大小。程序员无法承担显式管理动态布局的开销。因此，GTK+ 以容器小部件的形式实现自动布局。

### 基础

在 GTK+ 中，当子组件添加到父容器时，会构建小部件层次结构。在此示例中，窗口被设为标签的父组件：

```
window <- gtkWindow(show=FALSE)
window$setTitle("Hello World")
label <- gtkLabel("Hello World")
window$add(label)
```

getChildren 方法将以列表形式返回容器的子组件。由于在此方法中列表长度最多为 1，getChild 方法可能更方便，因为它直接返回唯一的子组件（如果有的话）。例如，要获取标签文本，可以执行：

```
window$getChild()[['label']]
```

```
[[1]] "Hello World"
```

[[ 方法按数字访问子小部件，作为 getChildren 方法的便捷包装器：

```
window[[1]]['label']
```

```
[[1]] "Hello World"
```

相反，GTK+ 小部件的 getParent 方法将返回小部件的父容器。

每个容器都支持使用 remove 方法移除子组件。子组件稍后可以重新添加。例如

```
window$remove(label)
window$add(label)
```

要从屏幕上移除小部件但不移除其容器，请在小部件上使用 hide 方法。reparent 方法是在容器之间移动小部件的便捷方式，它确保子组件在转换过程中不会被垃圾回收。1

### 小部件大小协商

我们已经看到也许是最简单的自动布局容器 GtkBin，它用其子组件填充所有空间。尽管看似简单，但计算屏幕上小部件大小的逻辑量相当大。子组件首先会向父组件通知其所需的自然大小。例如，标签可能会请求显示其所有文本所需的尺寸。然后容器决定是分配请求的大小，还是分配多于或少于请求量的大小。子组件随后占用分配的空间。考虑之前向窗口添加标签的示例：

```
window <- gtkWindow()
window$setTitle("Hello World")
label <- gtkLabel("Hello World")
window$add(label)
window$add(label)
```

在添加标签之前显示窗口，默认大小可能远大于标签显示“Hello World”所需的空间。但是，由于窗口大小现在由窗口管理器控制，GtkWindow 不会调整其大小。因此，标签被分配的空间多于其所需。

```
label$getAllocation()$allocation

x   y width height
0   0   200   200
```

但是，如果我们在添加标签之前避免显示窗口，窗口将自行调整大小，使标签具有其自然大小：

```
window <- gtkWindow(show = FALSE)
window$setTitle("Hello World")
label <- gtkLabel("Hello World")
window$add(label)
window$show()

label$getAllocation()$allocation

x   y width height
0   0   83   18
```

人们可能会注意到，无法进一步减小窗口大小。这是因为 GtkLabel 断言了一个足以显示其文本的最小大小请求。setSizeRequest 为任何小部件设置用户级最小大小请求。然而，从方法名称可以明显看出，这仍然严格只是一个请求。例如，如果违反了窗口管理器的最大窗口大小约束，可能无法满足。更重要的是，通常不鼓励设置最小大小请求，因为这会降低布局的灵活性。

任何非平凡的 GUI 都需要一个包含多个小部件的窗口。让我们考虑这样一种情况：窗口的子组件本身就是一个容器，并带有多个子组件。基本上，容器与其子组件（窗口的孙组件）之间发生相同的协商过程。容器根据其子组件的请求计算其大小请求，并将其传达给窗口。分配给容器的大小随后根据其布局算法分配给子组件。容器层次结构中的每个级别都遵循相同的过程。

### 盒子容器

GTK+ 中最常用的多子容器是盒子（由 GtkBox 类实现），它将子组件打包，仿佛它们在一个盒子中一样。GtkBox 的实例由 gtkHBox 和 gtkVBox 构造。这些分别生成水平或垂直盒子。每个子小部件在盒子中分配一个单元格。单元格排列在单列中（GtkVBox）



or 行 (gtkHBox)。这种一维堆叠通常足以满足布局需求。子部件本身可以是容器，从而允许非常灵活的布局。对于某些部件需要跨越多行或多列并在两个维度上对齐的特殊情况，GTK+ 提供了 GtkTable 类，将在后面讨论。本节讨论的许多原则也适用于 GtkTable。

这里我们将解释和演示 gtkHBox 的使用，这是通用的水平盒布局容器。GtkVBox 的使用方式完全相同；只有堆叠方向不同。图 7.1 说明了使用 gtkHBox 可能实现的布局示例。

这里展示了其中一些布局的代码。我们首先创建一个 gtkHBox 部件。第一个参数 homogeneous 传入 TRUE。这意味着盒子的水平分配将在子部件之间均匀分配。第二个参数指示盒子在子部件之间留出五像素的空间。以下代码构建了 gtkHBox：

```
box <- gtkHBox(TRUE, 5)
```

可用空间的均匀分配被严格强制执行；同质盒子的最小大小要求被设置，使得盒子始终满足此断言，以及其子部件的最小大小要求。

packStart 和 packEnd 方法分别将部件打包到盒子的左侧和右侧（对于 GtkVBox 则是顶部和底部）。为了说明，我们仅限于 packStart，因为 packEnd 的工作方式相同，只是方向不同。下面我们将两个按钮 button_a 和 button_b 打包到左侧：

```
button_a <- gtkButton("Button A")
button_b <- gtkButton("Button B")
box$packStart(button_a, fill = FALSE)
box$packStart(button_b, fill = FALSE)
```

首先，button_a 被打包到盒子的左侧，然后我们将 button_b 打包到 button_a 的右侧。这产生了图 7.1 中的第一行。空间分配是同质的，但向子部件提供可用空间并不意味着子部件会填充它。这取决于子部件的自然大小，以及传递给 packStart 的 fill 参数的值。在此示例中，fill 为 FALSE，因此额外空间未被填充，部件在其空间中居中对齐。当部件的 fill 参数设置为 TRUE 时，部件将被调整大小以消耗可用空间。这产生了图 7.1 中的第 2 行和第 3 行。

在许多情况下，希望给予子部件不等量的可用空间，如图 7.1 中的第 4–9 行所示。要创建间距不均匀的 gtkHBox，我们将 FALSE 作为第一个参数传递给构造函数，如以下代码所示：

![](img/b954c997605e3b9e63bd4fa3699aae4a_132_0.png)

图 7.1：展示使用 packStart 方法将两个按钮打包到 GtkHBox 实例中，并使用不同的 expand 和 fill 设置组合的效果的截图。同时也展示了同质间距设置对 GtkHBox 的影响。

![](img/b954c997605e3b9e63bd4fa3699aae4a_133_0.png)

图 7.2：将部件打包到盒容器中的示例。第一行显示没有填充，而第二行和第三行说明了填充（每个子部件周围的空间）和间距（子部件之间的空间）之间的区别。最后两行展示了 expand=TRUE 时 fill 的效果。此插图遵循原始 GTK+ 教程中的一个示例。

```
box <- gtkHBox(FALSE, 5)
```

非同质布局摆脱了所有部件必须获得相同可用空间的限制；它只需确保每个子部件有足够的空间来满足其最小大小要求。满足此约束后，盒子通常会剩下额外空间。程序员可以通过 packStart 的 expand 参数来控制此额外空间的分配。当部件的 expand 设置为 TRUE 时，我们将该部件称为 _可扩展的_ 部件。盒子中所有可扩展部件都会获得额外空间的等份。如果盒子中没有部件是可扩展的，如图 7.1 中的第 5 行，则额外空间保持未分配状态。

在同一个盒子中混合使用可扩展和不可扩展部件是很常见的。下面给出了一个示例，其中 button_a 是可扩展的，而 button_b 不是：

```
box$packStart(button_a, expand = TRUE, fill = FALSE)
box$packStart(button_b, expand = FALSE, fill = FALSE)
```

结果显示在图 7.1 中的第 6 行。该图包含同质、expand 和 fill 设置的几种其他排列。

### 填充

填充 有几种方法可以在盒容器中在部件周围添加空间。构造函数的 spacing 参数指定单元格之间的空间量，以像素为单位。默认值为零。打包方法也有一个 padding 参数，默认值也为零，用于指定子部件两侧的填充像素。需要注意的是：间距是在子部件之间且对每个边界都相同，而填充是特定于某个子部件的，并且发生在两侧，甚至在两端。添加子部件时，部件之间的间距是间距值和两个填充值的总和。示例 8.3 提供了一个示例，图 7.2 提供了一个说明。

### 定位

reorderChild 方法重新排序子部件。子部件的新位置使用基于 0 的索引指定。此代码将把 hbox 的第三个子部件移动到第二个位置：

```
b3 <- hbox[[3]]
hbox$reorderChild(b3, 2 - 1)    # second is 2 - 1
```

### 对齐

我们以一个包含标签的简单窗口示例开始本节：

```
window <- gtkWindow(); window$setTitle("Hello World")
label <- gtkLabel("Hello World")
window$add(label)
```

窗口将其所有空间分配给标签，尽管实际文本占用的区域要小得多。文本的大小根据字体大小固定，因此无法扩展。于是，标签决定在其自身内部（因此也在窗口内）居中文本。显示图像的部件也面临类似问题。图像在不失真的情况下无法扩展。显示固定大小对象的部件继承自 GtkMisc，它提供了方法和属性来调整对象在部件空间内的对齐方式。例如，xalign 和 yalign 属性指定标签中文本的对齐方式，取值介于 0 和 1 之间，其中 0 表示左和上。它们的默认值为 0.5，表示居中对齐。我们将它们修改如下，以使我们的标签左对齐：

```
label["xalign"] <- 0
```

与文本块或图像不同，部件通常没有固定大小。但是，用户可能希望调整部件如何填充其容器分配的空间。GTK+ 提供了 GtkAlignment 容器用于此目的。例如，我们可以不调整标签文本的对齐方式，而是指示标签不扩展，而是将其自身定位在窗口的左侧：

```
window <- gtkWindow(); window$setTitle("Hello World")
alignment <- gtkAlignment()
alignment$set(xalign = 0, yalign = 0.5, xscale = 0, yscale=1)
window$add(alignment)
label <- gtkLabel("Hello World")
alignment$add(label)
```

### 7.3 对话框

GTK+ 为最常见的用例提供了许多方便的对话框，以及构建自定义对话框的通用基础架构。对话框是一个窗口，通常由图标、内容区域和包含一行按钮的操作区域组成，这些按钮代表可能的用户响应。通常，对话框属于主应用程序窗口，并且可能是模态的，在这种情况下，GUI 的其他部分的输入将被阻塞。GtkDialog 表示一个通用对话框，并作为 GTK+ 中所有特殊用途对话框的基类。

### 消息对话框

向用户传递文本消息或许是对话框最常见的应用。GTK+ 提供了 gtkMessageDialog 便捷包装器用于 GtkDialog，用于创建显示主消息和次要消息的消息对话框。我们现在构建一个：

```
window <- gtkWindow(); window['title'] <- "Parent window"
#
dialog <- gtkMessageDialog(parent=window,
   flags="destroy-with-parent",
   type="question",
   buttons="ok",
   "My message")
dialog['secondary-text'] <- "A secondary message"
```

flags 参数允许我们指定来自 GtkDialogFlags 的值的组合。这些包括 destroy-with-parent 和 modal。在此，当父窗口被销毁时，对话框将被销毁。type 参数指定消息类型，使用 GtkMessageType 的四个值之一，这决定了放置在消息文本旁边的图标。buttons 参数指示来自 GtkButtonsType 的值的一组响应按钮。其余参数被粘贴在一起形成主消息。对话框有一个 secondary-text 属性，可以设置它以提供次要消息。

对话框可以是可选的模态。下面，我们通过调用 run 方法来启用模态，这还会阻塞 R 会话：

```
response <- dialog$run()
if(response == GtkResponseType["cancel"] ||
   response == GtkResponseType["close"] ||
   response == GtkResponseType["delete-event"]) {
```





![](img/b954c997605e3b9e63bd4fa3699aae4a_136_0.png)

图 7.3：使用 gtkDialog 创建自定义对话框，在此示例中显示一个标签和输入框小部件。

```
# pass
} else if(response == GtkResponseType["ok"]) {
  message("Ok")
}
dialog$destroy()
```

然后可以检查返回值以了解操作，例如按下了哪个按钮。GtkMessageDialog 将返回来自 GtkResponseType 枚举的响应代码。我们将在下一节中看到异步响应处理的示例。

## 自定义对话框

gtkDialog 构造函数返回一个通用对话框对象，可根据其内容和响应按钮进行自定义。通常，GtkDialog 使用 gtkDialogNewWithButtons 构造，因为对话框几乎总是包含一组响应按钮，例如 Ok、Yes、No 和 Cancel。在本示例中，我们将创建一个显示标签和文本输入框的简单对话框：

```
dialog <- gtkDialogNewWithButtons(title = "Enter a value",
  parent = NULL, flags = 0,
  "gtk-ok", GtkResponseType["ok"],
  "gtk-cancel", GtkResponseType["cancel"],
  show = FALSE)
```

按钮通过标签和响应 ID 添加，其顺序取自调用中的顺序。没有基于操作系统惯例的自动排序。当按钮标签与存储 ID 匹配时，图标和文本取自存储定义。我们使用了 GtkResponseType 的标准响应，尽管通常代码只是整数值；解释权归程序员所有。

对话框有一个内容区域，即 GtkVBox 的实例。要完成我们的对话框，我们将带标签的文本输入框放入内容区域：

```
#
hbox <- gtkHBox()
hbox['spacing'] <- 10

hbox$packStart(gtkLabel("Enter a value:"))
entry <- gtkEntry()
hbox$packStart(entry)
#
vbox <- dialog$getContentArea()
vbox$packStart(hbox)
```

内容放置在按钮框上方，两者之间有一个分隔符。

在消息对话框示例中，我们调用了 run 方法使对话框模态化。要创建非模态对话框，请勿调用 run，而是连接到模态对话框的响应信号。单击按钮的响应代码将传递给回调函数。

```
gSignalConnect(dialog, "response",
               f=function(dialog, response, user.data) {
                 if(response == GtkResponseType["ok"]) {
                   print(entry$getText()) # Replace this
                   dialog$destroy()
                 }
               })
dialog$showAll()
dialog$setModal(TRUE)
```

## 文件选择器

GUI 中的常见任务是选择文件和目录，例如加载或保存文档。GtkFileChooser 是文件选择小部件共享的接口。GTK+ 提供了三个这样的小部件。第一个是 GtkFileChooserWidget，可以放置在 GUI 的任何位置。另外两个基于第一个。GtkFileChooserDialog 将选择器小部件嵌入模态对话框中，而 GtkFileChooserButton 是一个显示文件路径并在单击时启动对话框的按钮。

### 示例 7.1：打开文件对话框

在此，我们演示三个文件选择对话框中最常用的一个。打开文件对话框可以这样创建：

```
dialog <- gtkFileChooserDialog(title = "Open a file",
                               parent = NULL, action = "open",
                               "gtk-ok", GtkResponseType["ok"],
                               "gtk-cancel", GtkResponseType["cancel"],
                               show = FALSE)
```

对话框构造函数允许我们指定标题、父窗口和操作；操作可以是 open、save、select-folder 或 create-folder。此外，必须指定对话框按钮，如同上一个示例一样，使用 gtkDialogButtons。

我们连接到响应信号

```
gSignalConnect(dialog, "response",
  f = function(dialog, response, data) {
    if(response == GtkResponseType["ok"]) {
      filename <- dialog$getFilename()
      print(filename)
    }
    dialog$destroy()
  }
)
```

所选文件由 getFileName 返回。如果启用了多选（通过 select-multiple 属性），我们应该调用复数形式的 getFilenames。

对于打开对话框，我们可能希望指定一个或多个过滤器，以缩小可供选择的文件范围：

```
fileFilter <- gtkFileFilter()
fileFilter$setName("R files")
fileFilter$addPattern("*.R*")
fileFilter$addPattern("*.Rdata")
dialog$addFilter(fileFilter)
```

gtkFileFilter 函数构建一个过滤器，为其指定名称和一组文件名模式，然后将其添加到文件选择器中。还支持按 MIME 类型过滤。

保存文件对话框类似。初始文件名可以用 setFilename 指定，文件夹可以用 setFolder 指定。do-overwrite-confirmation 属性控制在尝试覆盖现有文件时是否提示用户。

此处未讨论的其他功能包括嵌入预览和其他自定义小部件，以及指定快捷文件夹。

### 7.4 特殊用途容器

在第 7.2 节中，我们介绍了 GtkBox 和 GtkAlignment，这是 GTK+ 中最有用的两个布局容器。本节介绍一些其他重要容器。这些包括仅用于装饰的 GtkFrame；交互式的 GtkExpander、GtkPaned 和 GtkNotebook；以及网格样式的布局容器 GtkTable。所有这些小部件都派生自 GtkContainer，因此共享许多方法。

### 带框容器

gtkFrame 函数构建一个容器，在其单个子项周围绘制带标签的装饰性框架：

```
frame <- gtkFrame("Options")
vbox <- gtkVBox()
vbox$packStart(gtkCheckButton("Option 1"), FALSE)
vbox$packStart(gtkCheckButton("Option 2"), FALSE)
frame$add(vbox)
```

框架对于将一组概念上相关的小部件与 GUI 的其余部分在视觉上分隔开很有用。装饰性阴影的类型存储在 shadow-type 属性中。setLabelAlign 将标签相对于框架对齐。默认情况下，这是左对齐。

### 可展开容器

GtkExpander 小部件提供一个按钮，可按需隐藏和显示单个子项。这通常是管理屏幕空间的有效机制。可展开容器由 gtkExpander 构建：

```
expander <- gtkExpander("Advanced")
expander$add(frame)
```

如果需要助记符，请使用 gtkExpanderNewWithMnemonic。expanded 属性可以通过 getExpanded 和 setExpanded 访问，表示小部件的可见状态。当 expanded 属性发生变化时，会发出 activate 信号。

### 笔记本

gtkNotebook 构造函数创建一个笔记本容器，这是一个显示类似笔记本选项卡的按钮数组的小部件。每个选项卡对应一个小部件，当选定选项卡时，其小部件变为可见，而其他小部件则被隐藏。如果 GtkExpander 像复选按钮，那么 GtkNotebook 就像单选按钮组。

我们创建一个笔记本并添加一些页面：

```
notebook <- gtkNotebook()
notebook$appendPage(gtkLabel("Page 1"), gtkLabel("Tab 1"))
```

```
[1] 0
```

```
notebook$appendPage(gtkLabel("Page 2"), gtkLabel("Tab 2"))
```

```
[1] 1
```

页面规范由页面的小部件和选项卡的小部件组成。接受任何类型的小部件，尽管通常使用标签作为选项卡。这种灵活性允许更复杂的选项卡，例如带有标签和关闭图标的框容器。

选项卡可以放置在笔记本的四个边中的任何一边；这取决于 tab-pos 属性，其值来自 GtkPositionType："left"、"right"、"top" 或 "bottom"。默认情况下，选项卡在顶部。我们将当前选项卡移动到底部：

```
notebook["tab-pos"] <- "bottom"
```

影响页面的方法和属性期望页面索引，而不是页面小部件。要从子小部件映射到页码，请使用 pageNum 方法。page 属性保存活动选项卡的基于零的索引。我们使第二个选项卡处于活动状态：

```
notebook['page'] <- 1
notebook["page"]
```

```
[1] 1
```

要顺序浏览页面，请调用 nextPage 和 prevPage 方法。当当前页面更改时，会发出 switch-page 信号。

页面可以使用 reorderChild 重新排序，尽管通常希望允许用户重新排序页面。setTabReorderable 为特定选项卡启用拖放重新排序。用户也可以在笔记本之间拖放页面，只要它们属于同一组，这取决于 group-id 属性。页面可以使用 removePage 方法删除。

### 管理多个页面

默认情况下，笔记本会请求足够的空间以显示所有选项卡。如果选项卡很多，可能会浪费空间。GtkNotebook 通过滚动惯用法解决此问题。如果将 scrollable 属性设置为 TRUE，将添加箭头以允许用户滚动浏览选项卡。在这种情况下，选项卡可能变得难以导航。将 enable-popup 属性设置为 TRUE 可启用右键弹出菜单，列出所有选项卡以便直接导航。





![](img/b954c997605e3b9e63bd4fa3699aae4a_141_0.png)

图 7.4: 笔记本中自定义选项卡的简单示意图。这些选项卡包含关闭按钮。

## 示例 7.2: 添加带关闭按钮的页面

许多网页浏览器中的笔记本有一个熟悉的元素，即选项卡关闭按钮。以下定义了一个新方法 insertPageWithCloseButton，它将使用标准关闭图标。回调通过 data 参数同时传递笔记本和页面，以便可以删除正确的页面。

```
gtkNotebookInsertPageWithCloseButton <-
function(object, child, label.text="", position=-1) {
  icon <- gtkImage(pixbuf =
  object$renderIcon("gtk-close", "button", size = "menu"))
  closeButton <- gtkButton()
  closeButton$setImage(icon)
  closeButton$setRelief("none")
  ##
  label <- gtkHBox()
  label$packStart(gtkLabel(label.text))
  label$packEnd(closeButton)
  ##
  gSignalConnect(closeButton, "clicked", function(button) {
    index <- object$pageNum(child)
    object$removePage(index)
  })
  object$insertPage(child, label, position)
}
```

以下是其用法的简单演示：

```
window <- gtkWindow()
notebook <- gtkNotebook(); window$add(notebook)
notebook$insertPageWithCloseButton(gtkButton("hello"),
label.text = "page 1")
notebook$insertPageWithCloseButton(gtkButton("world"),
label.text = "page 2")
```

## 可滚动窗口

GtkExpander 和 GtkNotebook 小部件支持高效利用屏幕空间。但是，当小部件始终太大而无法适应 GUI 时，需要部分显示。GtkScrolledWindow 通过为用户提供滚动条来支持这一点，用户可以调整单个子项的可见区域。GtkScrollbar 的范围、步长和位置由 GtkAdjustment 的实例控制，就像滑块和旋转按钮一样。可滚动窗口最常用于潜在的大型小部件，如表格视图，以及显示图像和图形时。

我们的示例将在可滚动窗口中嵌入一个 R 图形设备，并允许用户放大和缩小，并拖动滚动条来平移视图。首先，我们使用 cairoDevice 包创建一个 R 图形设备

```
library(cairoDevice)
device <- gtkDrawingArea()
device$setSizeRequest(600, 400)
asCairoDevice(device)
```

然后将其嵌入可滚动窗口中：

```
scrolled <- gtkScrolledWindow()
scrolled$addWithViewport(device)
```

可滚动窗口中的小部件必须知道如何仅显示其自身的一部分，即它必须是可滚动的。一些小部件，包括 GtkTreeView 和 GtkTextView，具有原生滚动支持。其他小部件，如我们的 GtkDrawingArea，必须嵌入在代理 GtkViewport 中。GtkScrolledWindow 的便捷方法 addWithViewport 允许程序员跳过 GtkViewport 步骤。

接下来，我们定义一个用于缩放图表的函数：

```
zoomPlot <- function(x = 2.0) {
  allocation <- device$getAllocation()$allocation
  device$setSizeRequest(allocation$width * x,
                        allocation$height * x)
  updateAdjustment <- function(adjustment) {
    adjustment$setValue(x * adjustment$getValue() +
                        (x - 1) * adjustment$getPageSize()/2)
  }
  updateAdjustment(scrolled$getHadjustment())
  updateAdjustment(scrolled$getVadjustment())
}
```

该函数从设备获取当前大小分配，按 x 进行缩放，并请求新大小。然后它滚动窗口以保持中心点。每个滚动条的状态由 GtkAdjustment 表示。我们更新水平和垂直调整的值以滚动窗口。调整的值对应于窗口的左/上位置，因此在缩放值后，我们按页面大小的一半进行调整。

我们有按键事件，因此按 + 键放大，按 - 键缩小：

```
gSignalConnect(scrolled, "key-press-event",
                   function(scrolled, event) {
                     key <- event[["keyval"]]
                     if (key == GDK_plus)
                       zoomPlot(2.0)
                     else if (key == GDK_minus)
                       zoomPlot(0.5)
                     TRUE
                   })
```

尽管名为可滚动窗口，但它不是顶级窗口。因此，它需要添加到顶级窗口中：

```
win <- gtkWindow(show = FALSE)
win$add(scrolled)
win$showAll()
```

最后，查看器中显示了一个基本散点图：

```
plot(mpg ~ hp, data = mtcars)
```

属性 hscrollbar-policy 和 vscrollbar-policy 决定何时绘制滚动条。默认情况下，它们始终绘制。GtkPolicyType 枚举中的 "automatic" 值仅在需要时绘制滚动条，即当子小部件请求的空间超过可分配空间时。setPolicy 方法允许一次性设置两者。

## 分割容器

gtkHPaned 和 gtkVPaned 构造函数创建容纳两个子小部件的容器，水平或垂直排列，并由显示句柄的分隔符分隔，允许用户调整子组件之间的空间分配。我们在此仅演示水平窗格 GtkHPaned，这不失一般性。

首先，我们构建一个 GtkHPaned 实例：

```
paned <- gtkHPaned()
```

可以用两种不同的方式添加两个子项。最简单的方法是分别调用 add1 和 add2 来添加第一个和第二个子项。

```
paned$add1(gtkLabel("Left (1)"))
paned$add2(gtkLabel("Right (2)"))
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_144_0.png)

图 7.5: 使用 gtkTable 容器进行布局的基本对话框。

这将容器配置为允许两个子项都缩小，但只有第二个小部件可以扩展。这种配置适用于带有主小部件和左侧侧边窗格的 GUI。pack1 和 pack2 方法提供了更多灵活性，它们带有参数来指定子项是否应扩展（"resize"）和/或"缩小"。此处我们添加子项，使两者都可以扩展和缩小：

```
paned$pack1(gtkLabel("Left (1)"), resize = TRUE, shrink=TRUE)
paned$pack2(gtkLabel("Right (2)"), resize = TRUE, shrink=TRUE)
```

添加子项后，可以通过 getChild1 和 getChild2 方法从容器中检索它们。可以使用 setPosition 方法设置句柄的屏幕位置。属性 min-position 和 max-position 可用于将百分比转换为屏幕位置。当句柄位置更改时，会发出 move-handle 信号。

## 表格布局

GtkTable 是一个用于以表格（或网格）格式布局对象的容器。它不适用于显示表格数据。该容器将其空间划分为网格单元格，子小部件可以占用一个或多个单元格。行或列内的空间分配遵循与盒子布局类似的逻辑。GtkTable 最常见的用例是表单布局，我们将在示例中演示：

## 示例 7.3: 对话框布局

本示例展示了如何在对话框中布局表单，并注意小部件的对齐方式以及它们如何响应窗口大小调整。

我们的表单布局将需要三行两列：

```
table <- gtkTable(rows = 3, columns = 2, homogeneous = FALSE)
```

默认情况下，单元格可以具有不同的大小。这可以通过向构造函数传递 "homogeneous = TRUE" 来覆盖，这将强制所有单元格具有相同的大小。

我们构建将放置在表单中的小部件：

```
size_label <- gtkLabel("Sample size:")
size_combo <- gtkComboBoxEntryNew()
sapply(c(5, 10, 15, 30), size_combo$appendText)
##
diag_label <- gtkLabel("Diagnostic:")
diag_radio <- gtkVBox()
radiogp <- list()
radiogp$stat <- gtkRadioButton(label = "t-statistic")
radiogp$mean <- gtkRadioButton(radiogp, label = "mean")
radiogp$median <- gtkRadioButton(radiogp, label = "median")
sapply(radiogp, diag_radio$packStart)
##
submit_vbox <- gtkVBox()
submit_vbox$packEnd(gtkButton("Run simulation"), expand=FALSE)
```

我们将标签右对齐，紧贴其对应的输入小部件，这些输入小部件左对齐：

```
size_label['xalign'] <- 1
diag_label['xalign'] <- 1; diag_label['yalign'] <- 0
diag_align <- gtkAlignment(xalign = 0)
diag_align$add(diag_radio)
```

标签通过 GtkLabel 继承的 GtkMisc 功能进行对齐。带有单选按钮的 GtkVBox 不支持此功能，因此我们将其嵌入在 GtkAlignment 实例中。我们将诊断标签对齐到其单元格的顶部；否则，它将垂直居中。单选按钮左对齐，紧贴标签（参见图 7.5）。

子小部件通过 GtkTable 实例的 attach 方法添加。子项可以跨越多个单元格。参数 left.attach 和 right.attach 分别指定子项的左列和右列，即其水平边界。类似地，top.attach 和 bottom.attach 定义垂直边界。默认情况下，小部件将扩展并填充可用空间，就像将 expand 和 fill 作为 TRUE 传递给 packStart 一样（参见第 7.2 节）。默认情况下，子项之间没有填充。可以通过向 attach 指定其他参数来覆盖调整大小行为和填充。

以下将组合框、单选按钮及其标签附加到表格：



table$attach(size_label, left.attach = 0, 1, top.attach = 0, 1,
    xoptions = c("expand"), yoptions = "fill")
table$attach(size.combo, left.attach = 1, 2, top.attach = 0, 1,
    xoptions = "fill", yoptions = "")
##
table$attach(diag_label, left.attach = 0, 1, top.attach = 1, 2,
    xoptions = c("expand", "fill"),
    yoptions = c("expand", "fill"))
##
table$attach(diag.align, left.attach = 1, 2, top.attach = 1, 2,
    xoptions = c("expand", "fill"), yoptions = "")
##
table$attach(submit.vbox, left.attach = 1, 2, top.attach = 2, 3,
    xoptions = "", yoptions = c("expand", "fill"))

标签被允许在 x 方向上扩展和填充，因为正确的右对齐要求它们具有相同的大小。组合框被指示填充其空间，否则由于其菜单项较短，它会不希望地很小。

```
table$setColSpacing(0, 5)
```

我们通过将表格放入窗口来完成示例：

```
window <- gtkWindow(show = FALSE)
window['border-width'] <- 14
window$setTitle("GtkTable Example")
window$add(table)
```

## 8. RGtk2：基本组件

### 8.1 按钮

按钮是 GUI 的精髓。它向用户传达其目的，并响应简单的点击或按键执行命令。在 GTK+ 中，基本按钮通常使用 gtkButton 构建，如下示例所示。

### 示例 8.1：按钮构造函数

```
window <- gtkWindow(show = FALSE)
window$setTitle("Various buttons")
window$setDefaultSize(400, 25)
hbox <- gtkHBox(homogeneous = FALSE, spacing = 5)
window$add(hbox)
button <- gtkButtonNew()
button$setLabel("long way")
hbox$packStart(button)
hbox$packStart(gtkButton(label = "label only") )
hbox$packStart(gtkButton(stock.id = "gtk-ok") )
hbox$packStart(gtkButtonNewWithMnemonic("_Mnemonic") )
window$show()
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_147_0.png)

图 8.1：各种按钮。

GtkButton 只是屏幕上呈现为按钮的可点击区域。GtkButton 是 GtkBin 的子类，因此它会接受任何小部件作为其目的的指示。最常见的按钮装饰是标签。gtkButton 的第一个参数 label 接受自动创建的 GtkLabel 的文本。我们在“Hello World”示例和其他示例中见过这种用法。

将 stock.id 参数传递给 gtkButton 将使用与所谓的标识符（stock identifier）关联的装饰（参见第 8.2 节）。例如，“gtk-ok”将生成一个带有主题相关图像（如对勾）和“OK”标签的按钮，并带有适当的助记符（见下文）和语言翻译。可用的标识符由 gtkStockListIds 列出。

GtkButtonNewWithMnemonic 构造函数创建带有助记符的按钮。助记符是一种按键，用于激活按钮，通过在字符前加下划线来指示。在我们的示例中，我们传递字符串“_Mnemonic”，因此按下 Alt-M 将有效地按下按钮。

### 信号

当用鼠标单击按钮、按下关联的助记符，或按钮获得焦点并按下回车键时，会发出 clicked 信号。回调可以监听此事件，以便在单击按钮时执行命令。

### 示例 8.2：gtkButton 的回调示例

```
window <- gtkWindow(); button <- gtkButton("click me");
window$add(button)
gSignalConnect(button, "button-press-event", # just mouse
    f = function(widget, event, data) {
    print(event$getButton()) # which button
    return(FALSE) # propagate
    })
gSignalConnect(button, "clicked",
    f = function(widget, ...) { # keyboard too
    print("clicked")
    })
```

由于按钮旨在单击后立即调用操作，因此在操作不可能时，建议使其对用户输入不敏感。例如，我们通过以下方式将按钮设置为不敏感：

```
button$setSensitive(FALSE)
```

窗口通常有一个默认操作。例如，如果窗口包含表单，默认操作会提交表单。如果按钮执行

![](img/b954c997605e3b9e63bd4fa3699aae4a_149_0.png)

图 8.2：在删除和取消按钮之间添加额外间距的标识符按钮示例。

窗口的默认操作，则可以设置按钮，以便在父窗口获得焦点且用户按下回车键时激活它。要实现此功能，can-default 属性必须为 TRUE，并且必须调用小部件方法 grabDefault。（这不仅适用于按钮，也适用于任何可激活的小部件。）GtkDialog 小部件及其衍生物以这种方式促进按钮的使用（参见第 7.3 节）。

如果按钮发起的操作需要在 GUI 的其他位置（例如菜单栏）中表示，则 GtkAction 对象可能合适。操作对象在第 10.5 节中介绍。

### 示例 8.3：按钮之间的间距

本示例展示了如何将按钮打包到框中，使相似按钮之间的间距为十二像素，而潜在危险的按钮与其他按钮之间相隔二十四像素，符合 Apple 人机界面指南。

GTK+ 提供了 GtkButtonBox 小部件，用于以跨应用程序一致的方式组织按钮。但是，默认布局模式无法产生所需的间距。因此，我们将说明如何自定义间距。我们假设父容器 hbox 是一个水平框容器。

我们包含标准按钮，因此使用标识符名称和图标。

```
ok <- gtkButton(stock.id="gtk-ok")
cancel <- gtkButton(stock.id="gtk-cancel")
delete <- gtkButton(stock.id="gtk-delete")
```

我们在从右到左将小部件打包到框中时，使用 padEnd 指定填充：

```
hbox$packEnd(ok, padding = 0)
hbox$packEnd(cancel, padding = 12)
hbox$packEnd(delete, padding = 12)
hbox$packEnd(gtkLabel(""), expand = TRUE, fill = TRUE)
##
ok$grabFocus()
```

填充发生在子项的左侧和右侧。ok 按钮没有填充。cancel 按钮打包时带有十二像素的间距，这使其与 ok 按钮分开。认识到 delete 按钮可能是不可逆的，我们在它与 cancel 按钮之间添加十二像素的分隔，总共二十四像素。空白标签将

![](img/b954c997605e3b9e63bd4fa3699aae4a_150_0.png)

图 8.3：标签的各种格式：换行、对齐、“省略号”和 Pango 标记。

按钮推向框的右侧。在最后一行，我们指示 ok 按钮获取焦点，以便它成为默认按钮：。

### 8.2 静态文本和图像

### 标签

标签的主要目的是传达另一个小部件的角色，就像我们为按钮所示的那样。标签由 gtkLabel 构造函数创建，该函数将标签文本作为其第一个参数。此文本可以使用 setLabel 或 setText 设置，并使用 getLabel 或 getText() 检索。两者的区别在于，前者尊重格式标记。

### 示例 8.4：标签格式

由于 GTK+ GUI 中的大多数文本最终由 GtkLabel 显示，因此有许多格式选项可用。本示例演示了其中一些（图 8.3）。

```
string <- "the quick brown fox jumped over the lazy dog"
## wrap by setting number of characters
basicLabel <- gtkLabel(string)
basicLabel$setLineWrap(TRUE)
basicLabel$setWrapChars(35)    # no. characters
## Set ellipsis to shorten long text
ellipsized <- gtkLabel(string)
ellipsized$setEllipsize("middle")
## Right justify text lines
## use xalign property for aligning entire block
rightJustified <- gtkLabel("right justify")
rightJustified$setJustify("right")
rightJustified["xalign"] <- 1

## PANGO markup
pangoLabel <- gtkLabel()
tmpl <- "<span foreground='blue' size='x-small'>%s</span>"
pangoLabel$setMarkup(sprintf(tmpl, string))
#
sapply(list(basicLabel, ellipsized,rightJustified), pangoLabel),
vbox$packStart(expand = TRUE, fill = TRUE)
window$showAll()
```

示例 8.4 演示了许多文本格式选项。使用 `setLineWrap` 启用换行。标签还支持使用 "\n" 指定的显式换行。`setWidthChars` 方法是一种便捷方式，用于指示标签请求足够的空间来显示一行中指定数量的字符。当空间紧张时，长标签可以被省略，即用省略号 "..." 替换部分文本。默认情况下，此功能处于关闭状态；要启用，请调用 `setEllipsize`。属性 `justify`（值取自 `GtkJustification`）控制标签内多行的对齐方式。要对齐分配给标签的空间内的整个文本块，请修改 `xalign` 属性，如第 7.2 节所述。

**Pango 标记** GTK+ 允许使用 `Pango` 文本属性标记语言对文本元素进行标记，这是一种类似基本 HTML 的基于 XML 的格式。方法 `setMarkup` 接受该格式的文本。文本使用标记进行标记以指示样式。一些方便的标记是 `<b>`（粗体）、`<i>`（斜体）、`<u>`（下划线）和 `<tt>`（等宽文本）。从版本 2.18 开始，可以使用 `<a>` 实现超链接，并实现了类似于 `browseURL` 的逻辑来启动网络浏览器。连接到 `activate_link` 信号以覆盖它。更复杂的标记涉及 `<span>` 标记标记，例如 `<span color='red'>some text</span>`。与 HTML 一样，文本需要先进行转义，以便指定的实体替换保留字符。

虽然 GtkLabel 主要用于静态文本显示，但它具有一些交互功能。如果 `selectable` 属性设置为 `TRUE`，则文本可以被选中并复制到剪贴板。标签可以为其他小部件保存助记符；这对于导航表单很有用。助记符在构造时使用 `gtkLabelNewWithMnemonic` 指定。`setMnemonicWidget` 方法标识助记符所引用的小部件。

出于效率原因，`GtkLabel` 不接收任何输入事件。它缺乏底层 `GdkWindow`，这意味着没有为接收事件分配窗口系统资源。因此，要使标签交互-



active，我们必须先将其嵌入 GtkEventBox 中，后者提供 GdkWindow。

## 图片

人们常说一图胜千言。将此应用于 GUI，好的图片可以抵得上成千上万个屏幕像素，因为它们可以紧凑地表示想法和操作。GtkImage 是显示图片的小部件。构造函数 gtkImage 从各种内存中的图像表示、文件和其他来源创建图片。构造后也可以加载图片。例如，setFromFile 方法从文件加载图片。

## 示例 8.5：使用位图呈现图形

本示例展示如何使用 GtkImage 对象在 RGtk2 中嵌入图形，使用 cairoDevice 包。基本思路是使用 cairoDevice 在屏幕外位图上绘图，然后从位图构造 GtkImage。

我们首先创建一个特定大小的窗口。

```
window <- gtkWindow(show = FALSE)
window$setTitle("Graphic window")
window$setSizeRequest(400, 400)
hbox <- gtkHBox(); window$add(hbox)
window$showAll()
```

图片的大小取为分配给盒子 hbox 的大小。这样可以在绘制图形之前调整窗口大小。与交互式设备不同，绘制后，当窗口大小改变时，此图形不会自动调整大小。

```
theSize <- hbox$getAllocation()$allocation
width <- theSize$width; height <- theSize$height
```

我们创建正确尺寸的 GdkPixmap，并初始化一个针对该位图的 R 图形设备。然后使用基础 R 图形绘制一个简单的直方图。

```
require(cairoDevice)
pixmap <- GdkPixmap(drawable = NULL,
                    width = width, height = height, depth=24)
asCairoDevice(pixmap)
hist(rnorm(100))
```

最后一步是创建 GtkImage 小部件以显示位图：

```
image <- gtkImage(pixmap = pixmap)
hbox$packStart(image, expand = TRUE, fill = TRUE)
```

像标签小部件一样，图片小部件没有父级 GdkWindow，这意味着它不接收窗口事件。与标签小部件一样，如果我们希望连接此类事件，可以将图片小部件放入 GtkEventBox 容器中。

## 存储图标

在 GTK+ 中，标准图标（如“确定”按钮上的图标）可以通过主题自定义。这是通过一个数据库实现的，该数据库将存储标识符映射到图标图像。存储标识符对应于常见操作类型，例如“确定”响应或“保存”操作。不过，没有硬编码的存储标识符集，GTK+ 为最常见的操作提供了一组默认标识符。这些标识符均以“gtk-”开头。用户可以注册新类型的存储图标。如前所述，gtkStockListIds 以列表形式返回完整的存储图标列表。前三个是：

```
head (unlist (gtkStockListIds ()), n=3)
```

```
[1] "gtk-zoom-out" "gtk-zoom-in" "gtk-zoom-fit"
```

鼓励使用存储标识符而非特定图片，因为这允许通过主题自定义应用程序。gtkButton 和 gtkImage 构造函数接受作为 stock.id 参数传递的存储标识符，工具栏和菜单中的图标最方便地通过存储标识符指定。

### 8.3 输入控件

## 文本输入

迄今为止解释的小部件大多是静态的，即无法编辑标签或图片。GTK+ 有两个不同的小部件用于编辑文本。一个针对多行文本文档进行了优化，另一个针对单行输入。我们将在 9.6 节讨论复杂的多行文本编辑。对于输入单行文本，GtkEntry 小部件很合适：

```
entry <- gtkEntry()
```

text 属性存储文本。可以使用 setText 方法设置，并使用 getText 检索。当用户提交输入（例如按下回车键）时，会发出 activate 信号。这里我们连接到该信号，以在激活时获取输入的文本：

```
gSignalConnect(entry, "activate", function() {
message("Text entered: ", entry$getText())
})
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_154_0.png)

图 8.4：向 GtkEntry 实例添加图标以指示输入的文本是否有效的示意图。

有时需要将文本长度限制为一定数量的字符。gtkEntry 的 max 参数指定此限制，但该用法已弃用，改用 setMaxLength 方法。

**GtkEditable 接口** 以编程方式编辑文本依赖于 GtkEditable 接口，GtkEntry 实现了该接口。insertText 方法在由基于 0 的索引指定的位置之前插入文本。返回值是一个列表，其中 position 组件指示新文本之后的位置。deleteText 方法删除两个位置之间的文本。

GtkEditable 接口支持三个信号：文本更改时的 changed、删除事件的 delete-text 和插入事件的 insert-text。可以通过连接相应信号并使用 gSignalStopEmission 停止信号传播来防止文本的插入或删除。

**GtkEntry 高级功能** GtkEntry 除了基本文本输入外，还具有许多功能，包括：自动完成、缓冲区共享、图标和进度报告。我们将在 9.4 节讨论自动完成，在 9.5 节讨论共享缓冲区。版本 2.16 引入的进度报告 API 与 8.4 节介绍的 GtkProgressBar 几乎相同。我们在此处讨论图标。此功能自版本 2.16 起即存在。

我们可以从 GdkPixbuf、存储 ID、图标名称或 GIcon 为输入框设置图标（图 8.4）。可以设置两个图标，一个在开头（主图标），一个在结尾（次图标）。常见用法是在用于搜索的输入框小部件中放置搜索图标。在下面的示例中，输入框可能会监听其输入并更新图标，以指示输入的文本是否有效（在此例中，仅由字母组成）：

```
validatedEntry <- gtkEntry()
gSignalConnect(validatedEntry, "changed", function(entry) {
  text <- entry$getText()
  if (nchar(gsub("[a-zA-Z]", "", text))) {
    entry$setIconFromStock("primary", "gtk-no")
    entry$setIconTooltipText("primary",
} else {
  "Only letters are allowed")
entry$setIconFromStock("primary", "gtk-yes")
entry$setIconTooltipText("primary", NULL)
})
validatedEntry$setIconFromStock("primary", "gtk-yes")
```

我们在错误图标上添加提示，以向用户指示问题的性质。图标也可以设置为可点击，并用作拖放操作的源。

## 复选按钮

按钮执行的操作通常只是更改应用程序中状态变量的值。GTK+ 定义了几种类型的按钮，用于显式管理和显示应用程序状态的一个方面。最简单的状态变量类型是二进制（布尔值），通常由 GtkCheckButton 代理。

GtkCheckButton 由 gtkCheckButton 构造：

```
checkButton <- gtkCheckButton("Option")
```

二进制变量的状态由 active 属性表示。我们检查按钮：

```
checkButton['active']
```

```
[1] FALSE
```

```
checkButton['active'] <- TRUE
```

当状态更改时，会发出 toggled 信号。回调应检查 active 属性以确定按钮是否已启用或禁用：

```
gSignalConnect(checkButton, "toggled", function(button) {
  state <- ifelse(button$active, "active", "inactive")
  message("Button is ", state)
})
```

GtkCheckButton 的替代品是较少使用的 GtkToggleButton，它实际上是 GtkCheckButton 的父类。切换按钮绘制为普通按钮。当状态变量为 TRUE 时，它显示为按下状态，而不是依赖复选框来传达二进制值。

## 单选按钮组

GTK+ 提供两个小部件用于接受多于两个可能值的离散状态变量：下一节讨论的组合框和单选按钮。gtkRadioButton 构造函数创建 GtkCheckButton 的扩展 GtkRadioButton 的实例。每个单选按钮属于一个组，同一组中一次只能有一个按钮处于活动状态。

## 示例 8.6：基本单选按钮用法

构造单选按钮时，需要将其添加到组中。没有显式的组对象；相反，按钮作为链表链接在一起。默认情况下，新构造的按钮被添加到其自身组中。如果将组列表传递给构造函数，则新创建的按钮将添加到该组中。

```
labels <- c("two.sided", "less", "greater")
radiogp <- list()    # list for group
radiogp[[labels[1]]] <- gtkRadioButton(label=labels[1])
for(label in labels[-1])
    radiogp[[label]] <- gtkRadioButton(radiogp, label=label)
```

为方便起见，有以 FromWidget 结尾的构造函数，可从属于该组的单选按钮确定组。如我们在第二个示例中将看到，这允许更自然的供给惯用法，避免了分配列表并在 for 循环中填充它的需要。

我们将每个按钮添加到垂直盒子中：

```
window <- gtkWindow(); window$setTitle("Radio group example")
vbox <- gtkVBox(FALSE, 5); window$add(vbox)
sapply(radiogp, gtkBoxPackStart, object = vbox)
```

我们可以设置和查询哪个按钮处于活动状态：

```
vbox[[3]]$setActive(TRUE)
sapply(radiogp, '', 'active')
```

| two.sided | less | greater |
|-----------|------|---------|
| FALSE     | FALSE| TRUE    |

当按钮被切换时，会发出 toggled 信号。我们需要为每个按钮连接一个处理程序：

```
sapply(radiogp, gSignalConnect, "toggled", # connect each
       f = function(button, data) {
           if(button$active()) # set before callback
               message("clicked", button$getLabel(),"\n")
       })





## 示例 8.7：通过 FromWidget 构造函数实现单选按钮组

在本示例中，我们说明如何使用 gtkRadioButtonNewWithLabelFromWidget 函数向组中添加新按钮：

```
radiogrp <- gtkRadioButton(label=labels[1])
btns <- sapply(labels[-1], gtkRadioButtonNewWithLabelFromWidget,
group = radiogrp)
window <- gtkWindow()
window[['title']] <- "Radio group example"
vbox <- gtkVBox(); window$add(vbox)
sapply(rev(radiogrp$getGroup()), gtkBoxPackStart(), object = vbox)
```

getGroup 方法返回一个包含同一组中单选按钮的列表。但是，它的顺序与构建顺序相反（最新的在前面）。这是因为内部优化会将按钮预置（prepend）而不是追加（append）到链表中。因此，在将小部件打包到框中之前，我们需要调用 rev 来反转列表。

## 组合框

组合框是单选按钮组更节省空间的替代方案，当选项数量较多时更为合适。仅文本的基本 GtkComboBox 由 gtkComboBoxNewText 构建。在第 9.3 节中，我们将讨论基于外部数据模型的组合框。

我们可以使用以下方式构建并填充一个简单的组合框：

```
combo <- gtkComboBoxNewText()
sapply(c("two.sided", "less", "greater"), combo$appendText)
```

当前活动项目的索引存储在 active 属性中。索引与往常一样是从 0 开始的，值为 -1 表示未选择任何值（默认值）：

```
combo['active']
```

```
[1] -1
```

getActiveText 方法检索基本组合框显示的文本。

当活动索引更改时，会发出 changed 信号。处理程序随后需要检索活动索引：

```
gSignalConnect(combo, "changed",
f = function(button, ...) {
  if (button$getActive() < 0)
    message("No value selected")
  else
    message("Value is", button$getActiveText())
})
```

虽然组合框比单选按钮节省得多空间，但当项目数量较多时，使用组合框仍然可能比较困难。将项目放置在列中可以缓解这一问题。setWrapWidth 方法指定显示项目的首选列数。

### 示例 8.8：使用一个组合框填充另一个组合框

本示例的目标是：当在另一个组合框中选择数据框时，填充变量组合框。我们使用 ProgGUIinR 包中的两个便捷函数来查找可能的数据框，并为数据框查找其变量。

我们创建两个组合框和包含它们的窗口：

```
window <- gtkWindow(show = FALSE)
window$setTitle("gtkComboBox example")
df_combo <- gtkComboBoxNewText()
var_combo <- gtkComboBoxNewText()
```

我们的布局使用盒子。为了增加一些变化，我们将在最初选择数据框之前隐藏变量组合框。

```
vbox <- gtkVBox(); window$add(vbox)
#
vbox1 <- gtkHBox(); vbox$packStart(vbox1)
vbox1$packStart(gtkLabel("Data frames: "))
vbox1$packStart(df_combo)
#
vbox2 <- gtkHBox(); vbox$packStart(vbox2)
vbox2$packStart(gtkLabel("Variable: "))
vbox2$packStart(var_combo)
vbox2$hide()
```

最后，我们配置组合框。选择数据框时，我们首先清空变量组合框，然后填充它：

```
sapply(avail_dfs(), df_combo$appendText)
df_combo$setActive(-1)
#
gSignalConnect(df_combo, "changed", function(df_combo, ...) {
  var_combo$getModel()$clear()
  sapply(find_vars(df_combo$getActiveText()),
         var_combo$appendText)
  vbox2$show()
})
```

GtkComboBoxEntry 是 GtkComboBox 的扩展，它用文本输入框替换主按钮。这除了菜单中已有的值外，还支持输入任意值。

## 滑块和旋转按钮

滑块小部件和旋转按钮小部件允许从等间距的半连续值列表中进行选择。两者的可选值都由 GtkAdjustment 的实例确定，该实例用于表示带有上下限以及步长和页增量的范围。此调整可以指定给构造函数，或者更常见的是，在适当指定范围后由小部件创建。

### 滑块

滑块由 GtkScale 实现，构造函数为 gtkHScale 和 gtkVScale，区别在于方向。

如果未指定调整，这些构造函数具有 min、max 和 step 参数来指定范围。

value 属性存储当前选定的值。当此值更改时，会发出 value-changed 信号。

少数几个属性定义了滑块小部件的外观。digits 属性控制小数点后的位数。draw-value 属性切换在滑块附近绘制选定值的开关。最后，value-pos 指定使用 GtkPositionType 的值绘制该值的位置。默认值为 top。

在示例 8.12 中，我们展示了如何使用滑块来更新图形。

### 旋转按钮

旋转按钮小部件在概念上和 GTK+ API 方面与滑块小部件非常相似。旋转按钮使用 gtkSpinButton 构建。与滑块一样，此构造函数需要指定调整值，可以是 GtkAdjustment，也可以通过 min、max 和 step 参数指定。digits 参数用于配置显示的位数，climb-rate 可以调整按住按钮时显示变化的速度。

与 GtkScale 一样，value 属性保存状态，当此值更改时会发出 value-changed 信号。

旋转按钮有一些额外功能。snap-to-ticks 属性可以设置为 TRUE，以强制新值属于调整中的值序列。wrap 属性指示序列是否会在边界处“环绕”。

### 示例 8.9：范围小部件

本示例展示了如何制作一个范围小部件，它结合了滑块和旋转按钮来选择单个数字（图 8.5）。这样的小部件很有用，因为滑块更适合大幅度变化，而旋转按钮更适合精细变化。在 GTK+ 中，我们使用相同的 GtkAdjustment 模型，因此一个小部件的更改会自动传播到另一个小部件。

![](img/b954c997605e3b9e63bd4fa3699aae4a_160_0.png)

图 8.5：带有协调滑块和旋转框的范围小部件，共享同一个 GtkAdjustment 实例。

我们根据 seq 函数的相应参数命名缩放参数：

```
from <- 0; to <- 100; by <- 1
```

滑块不绘制值，因为值已由旋转按钮显示。对 gtkScale 的调用会隐式为滑块创建一个调整。然后使用相同的调整创建旋转按钮。

```
slider <- gtkScale(min = from, max = to, step = by)
slider['draw-value'] <- FALSE
adjustment <- slider$getAdjustment()
spinbutton <- gtkSpinButton(adjustment = adjustment)
```

我们的布局将两个小部件放在一个水平盒子容器中，滑块（但不是旋转按钮）设置为扩展到可用空间。

```
hbox <- gtkHBox()
hbox$packStart(slider, expand=TRUE, fill = TRUE, padding = 5)
hbox$packStart(spinbutton, expand = FALSE, padding = 5)
```

### 8.4 进度报告

### 进度条

通常使用进度条来指示长时间运行计算的进度。这是由 GtkProgressBar 实现的。文本标签描述当前操作，进度条传达已完成的比例：

```
window <- gtkWindow(); window$setTitle("Progress bar example")
progress.bar <- gtkProgressBar()
window$add(progress.bar)
#
progress.bar$setText("Please be patient...")
for(i in 1:100) {
  progress.bar$setFraction(i/100)
  Sys.sleep(0.05) ## replace with a step in the process
}
progress.bar$setText("All done.")
```

我们可以通过定期脉冲条来指示无限期活动：

```
progress_bar$pulse()
```

### 旋转器

与进度条相关的是 GtkSpinner 小部件，它是一个图形心跳，用于向用户保证应用程序在长时间运行操作期间仍然活跃。旋转器通常出现在网络浏览器中。基本用法很简单：

```
spinner <- gtkSpinner()
spinner$start()
spinner$stop()
```

### 8.5 向导

GtkAssistant 类为 GTK+ 提供了一个向导小部件。最简单的设置是向助手对象添加页面，以线性方式导航。在我们的示例中，我们覆盖了此行为。

向导页面有一定的类型，必须声明。这些类型在 GtkAssistantPageType 中枚举，并通过 setPageType 设置。最后一页必须是 "confirm"、"summary" 或 "progress" 类型。每个向导页面都有内容区域和按钮。此外，助手对象中的每个页面都有可选的侧边图像、标题图像和/或页面标题，可以自定义。按钮允许用户在向导中导航。向导页面的内容区域只是 GtkWidget 类的一个实例（例如，某个容器），并通过 appendPage、insertPage 或 prependPage 方法添加到助手中。页面通过 GtkWidget 对象或其页面索引（从 0 开始）来引用。页面上的前进按钮必须通过调用 setPageComplete 并传递小部件和逻辑值来设置为敏感。

**信号** 取消按钮发出一个取消信号，可以连接该信号来销毁向导小部件。apply 信号在页面更改时发出。prepare 信号在页面即将变得可见之前发出，这对于在我们的示例中创建动态生成的页面是必需的。

### 示例 8.10：install_packages 向导

本示例将 install.packages 函数封装为一个向导，包含不同的页面，用于（可选）选择 CRAN 镜像、选择要安装的包、提供的配置选项以及反馈。一般来说，向导在软件安装中非常常见。

首先，我们定义助手并连接到其取消信号：



![](img/b954c997605e3b9e63bd4fa3699aae4a_162_0.png)

图 8.6: 使用 GtkAssistant 编程的安装向导。这是第四页，允许配置对 install.packages 的调用选项。

```r
assistant <- gtkAssistant(show=FALSE)
assistant$setSizeRequest(500, 500)
gSignalConnect(assistant, "cancel",
    function(assistant) assistant$destroy())
```

我们的页面将动态计算。这里我们使用盒子容器填充页面，并指定它们各自的类型：

```r
pages <- lapply(1:5, gtkVBox, spacing=5, homogeneous = FALSE)
page.types <- c("intro", rep("confirm", 3), "summary")
lapply(pages, gtkAssistantAppendPage, object = assistant)
lapply(pages, gtkAssistantSetPageType, object = assistant,
    type = page.types)
```

我们为每个页面自定义一个侧边徽标。

```r
image <- gdkPixbuf(filename = imagefile("rgtk-logo.gif"))[[1]]
lapply(pages, gtkAssistantSetPageSideImage, object=assistant,
    pixbuf = image)
```

当页面即将被调用时，会发出 prepare 信号。在我们的处理程序中，我们检查它是否有子项。如果没有，我们会调用一个函数来惰性创建页面。这些函数存储在一个列表中，以便我们可以通过索引引用它们。

```r
populate_page <- list()
gSignalConnect(assistant, "prepare",
function(assistant, page, data) {
page.no <- which(sapply(pages, identical, page))
if(!length(page$getChildren()))
populate_page[[page.no]]()
})
```

虽然我们没有展示如何创建 CRAN 选择页面（有关类似构造，请参见示例 9.5），但我们调用 SetForwardPageFunc 来设置一个函数，如果不需要该页面，则跳过该页面，即，如果镜像已被选中。回调函数仅根据前一个页面返回一个整数，表示下一个页面编号。

```r
assistant$setForwardPageFunc(function(page_index, data) {
if(page_index == 0 && have_CRAN())
2L
else
as.integer(page_index + 1)
}, data=NULL)
```

我们有一些脚本全局变量，允许我们在页面之间传递数据：

```r
CRAN_package <- NA
install_options <- list() #type, dependencies, lib
```

我们现在展示如何填充一些页面。初始屏幕只是一个带有欢迎消息的标签。

```r
populate_page[[1]] <- function() {
assistant$setPageTitle(pages[[1]], "Install a CRAN package")
pages[[1]]$packStart(label <- gtkLabel())
pages[[1]]$packStart(gtkLabel(), expand=TRUE) # a spring
label$setMarkup(paste(
"<span font="x-large">Install a CRAN package</span>",
"This wizard will help you install a package from",
"<b>CRAN</b>. If you have not already specified a",
"CRAN repository, you will be prompted to do so.",
sep="\n"))
assistant$setPageComplete(pages[[1]], TRUE)
}
```

我们跳过显示选择 CRAN 站点和包的页面，这些页面将在即将介绍的 GtkTreeView 类中展示。在第四页（有关实现，请参见图 8.6）中，是从 CRAN 获取的包摘要，并让用户有机会为 install.packages 函数配置一些选项。

## 8. RGtk2: 基本组件

```r
populate_page[[4]] <- function() {
assistant$setPageTitle(pages[[4]], "Install a CRAN package")
##
get_desc <- function(pkgname) {
  o <- "http://cran.r-project.org/web/packages/%s/%s"
  x <- readLines(sprintf(o, pkgname, "DESCRIPTION"))
  f <- tempfile(); cat(paste(x, collapse="\n"), file=f)
  read.dcf(f)
}
desc <- get_desc(CRAN_package)
##
label <- gtkLabel()
label$setLineWrap(TRUE)
label$setWidthChars(40)
label$setMarkup(paste(
  sprintf("Install package: <b>%s</b>", desc[1,'Package']),
  "\n",
  sprintf("%s", gsub("\\n", " ", desc[1,'Description'])),
  sep="\n"))
##
pages[[4]]$packStart(label)
##
table <- gtkTable()
pages[[4]]$packStart(table, expand=FALSE)
pages[[4]]$packStart(gtkLabel(), expand=TRUE)
##
combo <- gtkComboBoxNewText()
pkg_types <- c("source", "mac.binary", "mac.binary.leopard",
  "win.binary", "win64.binary")
sapply(pkg_types, combo$appendText)
combo$setActive(which(getOption("pkgType") == pkg_types)-1)
gSignalConnect(combo, "changed", function(combo, ...) {
  cur <- 1L + combo$getActive()
  install_options[['type']] <- pkg_types[cur]
})
table$attachDefaults(gtkLabel("Package type:"), 0, 1, 0, 1)
table$attachDefaults(combo, 1, 2, 0, 1)
##
checkButton <- gtkCheckButton()
checkButton$setActive(TRUE)
gSignalConnect(checkButton, "toggled", function(ck_btn) {
  install_options$dependencies <- ck_btn$getActive()
})
table$attachDefaults(gtkLabel("Install dependencies"),
  0, 1, 1, 2)
table$attachDefaults(checkButton, 1, 2, 1, 2)
##
file_chooser <- gtkFileChooserButton("Select directory ...",
    "select-folder")
file_chooser$setFilename(.libPaths()[[1]])
gSignalConnect(file_chooser, "selection-changed",
    function(file_chooser) {
        dir <- file_chooser$getFilename()
        install_options[['lib']] <- dir
    })
table$attachDefaults(gtkLabel("Where"), 0, 1, 2, 3)
table$attachDefaults(file_chooser, 1, 2, 2, 3)
## align labels to right and set spacing
lapply(table$getChildren(), function(child) {
    widget <- child$getWidget()
    if(is(widget, "GtkLabel")) widget["xalign"] <- 1
})
table$setColSpacing(0L, 5L)
##
assistant$setPageComplete(pages[[4]], TRUE)
}
```

我们的最后一页，安装所选包的页面，自然应为 progress 类型，但没有办法中断安装包的流程以更新页面。更好的应用程序需要重新实现 install.packages 功能。相反，我们仅在包安装尝试完成后设置一条消息。

```r
populate_page[[5]] <- function() {
    assistant$setPageTitle(pages[[5]], "Done")
    install_options$pkgs <- CRAN_package
    out <- try(do.call("install.packages", install_options),
        silent=TRUE)
    label <- gtkLabel(); pages[[5]]$packStart(label)
    if(!inherits(out, "try-error")) {
        label$setMarkup(sprintf("Package %s was installed.",
            CRAN_package))
    } else {
        label$setMarkup(paste(sprintf("Package %s, failed install.",
            CRAN_package),
            paste(out, collapse="\n"),
            sep="\n"))
    }
    assistant$setPageComplete(pages[[5]], FALSE)
}
```

最后，我们填充第一页并调用助手的 show 方法：

```r
populate_page[[1]]()
assistant$show()
```

### 8.6 嵌入 R 图形

cairoDevice 包是一个基于 Cairo 图形库的 R 图形设备。它支持 alpha 混合和抗锯齿，并通过 getGraphicsEvent 函数报告用户事件。RGtk2 和 cairoDevice 通过 asCairoDevice 函数集成。如果将 GtkDrawingArea、GdkDrawable、Cairo 上下文或 GtkPrintContext 传递给 asCairoDevice，将初始化一个 R 图形设备，其绘图目标为该对象。对于在 GUI 中仅显示图形，GtkDrawingArea 是最佳选择。

这是最简单的用法：

```r
library(cairoDevice)
device <- gtkDrawingArea()
asCairoDevice(device)
##
window <- gtkWindow(show=FALSE)
window$add(device)
window$showAll()
plot(mpg ~ hp, data = mtcars)
```

在上面的示例中，我们创建 GtkDrawingArea，将其强制转换为基于 Cairo 的图形设备，然后将其放置在窗口中。示例 7.4 进一步将绘图区域嵌入到滚动窗口中，以支持缩放和平移。

对于更复杂的用例，例如在 R 图形上方或下方合成图层，应传递一个离屏 GdkDrawable，例如 GdkPixmap，或一个 Cairo 上下文。离屏绘图在显示时可以与其他图像合成。示例 8.5 通过将设备指向位图来生成一个图标。最后，将 GtkPrintContext 传递给 asCairoDevice 允许通过 GTK+ 打印对话框打印 R 图形。

### 示例 8.11：打印 R 图形

本示例将展示如何使用 GTK+ 的打印支持来打印 R 图表。

打印操作由 GtkPrintOperation 封装：

```r
print_op <- gtkPrintOperation()
```

打印操作可以执行多种不同的操作：直接打印、通过对话框打印、显示打印预览和导出到文件。在执行任何此类操作之前，我们需要实现将文档渲染为打印形式。这是通过连接到 draw-page 信号来完成的。处理程序会传递一个 GtkPrintContext，其中包含目标 Cairo 上下文。通常，人们会调用 Cairo 函数来渲染文档，这超出了我们的范围。但是，在此示例中，我们可以将上下文直接传递给 cairoDevice 来渲染 R 图表：

```r
gSignalConnect(print_op, "draw-page",
               function(print_op, context, page_nr) {
                   asCairoDevice(context)
                   plot(mpg ~ wt, data = mtcars)
               })
```

最后一步是运行操作以执行可用操作之一。在此示例中，我们启动打印对话框：

```r
print_op$run(action = "print-dialog", parent = NULL)
```

当用户确认对话框时，会调用 draw-page 处理程序，并将渲染的页面发送到打印机。

### 示例 8.12：RGtk2 中的 manipulate 包

RStudio™ 是一个出色的 R IDE，无论在其支持的任何操作系统上运行还是通过 Web 浏览器运行，都提供类似的界面。伴随 IDE 的是一个名为 manipulate 的 R 包，它提供了一种方便的方法来为绘图创建简单的图形界面。由于 RStudio 利用 Web 技术渲染其小部件且没有公共接口，该包不提供给非 RStudio 用户使用。真遗憾。本示例展示了如何使用 RGtk2 提供类似的界面。在示例中，我们大量借用了 manipulate 代码（该代码根据 AGPL 许可证发布）。虽然我们在此不展示完整代码，但 ProgGUIinR 包包含了所有代码。

manipulate 包使用环境来存储状态等。在这里，我们使用引用类，因为它们允许更结构化的编程接口。

manipulate 的典型用法（图 8.7）如下，来自 manipulate 帮助页面的示例：

```r
manipulate(## expression
           plot(cars, xlim = c(x.min, x.max), type = type,
                axes = axes, ann = label),
           ## controls
           x.min = slider(0, 15),
           x.max = slider(15, 30, initial = 25),
           type = picker("p", "l", "b", "c", "o", "h", "s"),
           axes = checkbox(TRUE, label = "Draw Axes"),
```





![](img/b954c997605e3b9e63bd4fa3699aae4a_168_0.png)

图 8.7: RStudio™ manipulate 包在 RGtk2 中的一个实现。

```
label = checkbox(FALSE, label = "Draw Labels")
)
```

第一个参数是一个表达式，可能包含参数，用于生成图表。其他参数创建用于控制绘图表达式中参数值的小部件。有三种基本控件：滑块、选择器（组合框）和复选框。构造函数具有一组简洁但简单的参数。接下来的主要任务是将这些控件映射到 GTK+ 的某个小部件上。

目前，我们首先定义 Manipulate 类，使其具有两个属性：一个用于保存表达式，另一个用于保存控件列表。

```
Manipulate <- setRefClass("Manipulate",
fields=list(
.code="ANY",
.controls="list"
))
```

当某个控件发生变化时，整个图表将被重新绘制。以下处理程序将分配给每个控件。请注意，每个控件都应提供其自己的 get_value 方法。

```
Manipulate$methods(
get_values = function() {
apply(.controls,
function(control) control$get_value(),
simplify=FALSE) # return a list
},
change_handler = function(...) {
  "Evaluate code with current values"
  values <- .get_values()
  result <- withVisible(eval(.code, envir=values))
  if (result$visible) {
    eval(print(result$value))
  }
}
)
```

execute 方法在初始化后被调用以设置 GUI。我们使用 GtkHPaned 实例来允许用户调整图形设备与控件框架之间的空间。每个控件都应提供 make_gui 方法。

```
Manipulate$methods(
  execute=function() {
    "Make the GUI"
    window <- gtkWindow(show=FALSE)
    window$setTitle("ManipulateR")
    ## Set up graphic device
    hpanned <- gtkHPaned()
    window$add(hpanned)
    device <- gtkDrawingArea()
    device$setSizeRequest(480, 480)
    asCairoDevice(device)
    hpanned$add(device)
    ## Controls frame
    frame <- gtkFrame("Controls")
    control_table <- gtkTableNew()
    control_table$setHomogeneous(FALSE)
    control_table[,'column-spacing'] <- 10
    ## insert horizontal strut
    control_table$attach(strut <- gtkHBox(), 1,2,0,1,
      options="", yoptions="shrink")
    strut$setSizeRequest(75, -1)
    frame$add(control_table)
    hpanned$add(frame)
    ## add each control
    sapply(.controls, function(control) {
      control$make_gui(cont=control_table,
        handler=self$change_handler)
    })
    window$show()
    change_handler() # initial
  })
```

control_table 用于保存各个控件。我们添加了一个 strut 来请求第二列的最小宽度，否则滑块控件可能会渲染得太窄。

initialize 方法调用 manipulate 包提供的一个函数，从 ... 参数中提取控件。validate_controls 方法未显示，但仅从包中借用代码进行一些错误检查，以确保控件定义正确。

```
Manipulate$methods(
  initialize = function(code, ...) {
    controls <- resolveVariableArguments(list(...))
    initFields(.code = code,
               .controls = controls)
    validate_controls()
    callSuper()
  }
)
```

我们现在提供一个构造函数，允许访问我们的类。

```
manipulate <- function(expr, ...) {
  manip <- Manipulate$new(substitute(expr), ...)
  manip$execute()
}
```

有三个主要控件，但也许可以添加更多。我们通过为可子类化的控件创建基类，为自己提供扩展的灵活性。我们在下面定义该类。属性包括：l，用于存储参数列表（原始代码的遗留）；widget，用于存储小部件；label，用于保存控件的标签；以及 initial。

```
ManipulateControls <- setRefClass("ManipulateControls",
  fields=list(
    l=list(),
    widget = "ANY",
    label="ANY",
    initial="ANY"
  )
)
```

控件的主要接口需要三个方法：validate_inputs（用于确保控件定义正确）、之前提到的 get_value，以及 make_gui（单独定义）。

```
ManipulateControls$methods(
  validate_inputs = function(...) {
    "Validate input code"
  },
  get_value = function(...) {
    "Get value of widget"
  }
)
```

make_gui 方法有两个任务：定义小部件实例，并将小部件添加到 GUI 中。这在基类中完成。标签和小部件作为一行添加到 GtkTable 实例中。

```
ManipulateControls$methods(make_gui = function(cont) {
  "Create widget, then add to table"
  ## cont a GtkTable instance
  nrows <- cont["n-rows"]
  label_widget <- gtkLabel(label)
  label_widget["xalign"] <- 1
  cont$attach(label_widget, 0, 1, nrows, nrows + 1,
              xoptions = "shrink", yoptions="shrink"
             )
  cont$attach(widget, 1, 2, nrows, nrows + 1,
              xoptions = c("expand", "fill"),
              yoptions = "")
})
```

滑块构造函数只是创建一个即将定义的 ManipulateControls 类子类的实例。参数遵循 RStudio 的规范。

```
slider <- function(min, max, initial = min, label=NULL,
                   step = -1, ticks = TRUE) {
  Slider$new(min = min, max = max, initial = initial,
             step = step, ticks = ticks)
}
```

Slider 类没有新属性：

```
Slider <- setRefClass("Slider",
                      contains = "ManipulateControls")
```

initialize 方法只是创建一个列表并设置一些属性。这遵循原始包的设置。

```
Slider$methods(
  initialize = function(min, max, initial = min,
                        label = NULL, step = -1, ticks = TRUE, ...) {
    validate_inputs(min, max, initial, step, ticks)
    ## create slider and return it
    slider <- list(type = 0,
                   min = min,
                   max = max,
                   step = step,
                   ticks = ticks)
    initFields(l = slider, label = label,
               initial = initial)
    callSuper()
  }
)
```

## 8. RGtk2：基本组件

我们的 make_gui 方法基本上定义小部件，将构造函数的参数转换为 GTK+ 小部件的参数。然后它调用超类中的相同方法来布局小部件。在这里，我们定义一个滑块，并使用列表 l 中的值对其进行初始化。处理程序是从 Manipulate 实例传入的变更处理程序。

```
Slider$methods(
  make_gui = function(cont, handler, ...) {
    widget <<- gtkHScale(min = l$min, max = l$max,
                         step = l$step)
    widget$setValue(initial)
    gSignalConnect(widget, "value-changed", handler)
    callSuper(cont)
  },
  get_value = function() {
    as.numeric(widget$getValue())
  }
)
```

选择器和复选框函数（及其类）以类似方式定义。例如，对于 Checkbox 类，三个主要方法如下：

```
Checkbox$methods(
  initialize = function(initial=FALSE, label= NULL) {
    validate_inputs(initial, label)
    checkbox <- list(type = 2)
    initFields(l = checkbox, label = label,
                 initial = initial)
    callSuper()
  },
  make_gui = function(cont, handler, ...) {
    widget <<- gtkCheckButton() # no label
    widget$setActive(initial)
    gSignalConnect(widget, "toggled", handler)
    callSuper(cont)
  },
  get_value = function() widget['active']
)
```

我们不为复选按钮提供标签，因为表格中已提供一个标签。

### 8.7 拖放

拖放操作是将数据从源小部件移动到目标小部件。在 GTK+ 中，源小部件将所选项序列化为 MIME 数据，目标小部件解释该数据以执行某些操作，通常会创建其自身的一个项。我们的任务是配置源小部件和目标小部件，使它们监听适当的事件并能相互理解。作为一个简单的示例，我们允许用户将文本从一个按钮拖到另一个按钮。

### 发起拖放

当发起拖放时，可能会传输不同类型的数据。我们需要为每种数据类型定义目标类型，作为 GtkTargetEntry 结构。

```
TARGET_TYPE_TEXT <- 80    # our enumeration
TARGET_TYPE_PIXMAP <- 81
widget.target_types <-
    list(target = gtkTargetEntry("text/plain", 0,
        TARGET_TYPE_TEXT),
        pixmap = gtkTargetEntry("image/x-pixmap", 0,
            TARGET_TYPE_PIXMAP))
```

GtkTargetEntry 的第一个组件是名称，通常是 MIME 类型。接下来是标志，通常保持为 0，最后我们为目标指定一个任意标识符。在本示例中，我们将仅使用 "text" 目标。

我们构建一个按钮并调用 gtkDragSourceSet 来指示其充当拖放源：

```
window <- gtkWindow(); window['title'] <- "Drag Source"
drag_source_widget <- gtkButton("Text to drag")
window$add(drag_source_widget)
gtkDragSourceSet(drag_source_widget,
    start.button.mask=c("button1-mask", "button3-mask"),
    targets=widget$targetTypes[["text"]],
    actions="copy")
```

start.button.mask 具有来自 GdkModifierType 的值，指示发起拖放时需要按下的修饰按钮。在这种情况下，允许的目标是 "text"。actions 参数列出了支持的操作，例如从 GdkDragAction 枚举中复制或移动。

当发起拖放时，我们将收到 drag-data-get 信号，该信号需要将一些数据放入传入的 GtkSelectionData 对象中：

```
gSignalConnect(drag_source_widget, "drag-data-get",
    function(widget, context, sel, cType, eTime) {
    sel$setText(widget$getLabel())
    })
```

如果我们允许移动操作，我们还需要连接到 drag-data-delete，以删除已移走的数据。





## 处理拖放

In a separate window from the drag source button, we construct another button and call gtkDragDestSet to mark it as a drag target:

```
window <- gtkWindow(); window[['title']] <- "Drop Target"
drop_target_widget <- gtkButton("Drop here")
window$add(drop_target_widget)
gtkDragDestSet(drop_target_widget,
    flags="all",
    targets=widgetTargetTypes([ ["text"] ]),
    actions="copy")
```

其签名与 gtkDragSourceSet 类似，区别在于 flags 参数，该参数指示 GTK+ 将以合理的默认行为处理设置运动、高亮显示和放置操作中的哪些操作。指定 all 是最方便的做法，在这种情况下，我们只需实现从 GtkSelectionData 对象中提取数据。要发生放置，传递给 gtkDragSourceSet 和 gtkDragDestSet 的 targets 必须有非空交集。

When data is dropped, the destination widget emits the drag-data-received signal. The handler is responsible for extracting the dragged data from selection and performing some operation with it. In this case, we set the text on the button:

```
gSignalConnect(drop_target_widget, "drag-data-received",
    function(widget, context, x, y, sel, tType, eTime) {
        dropdata <- sel$getText()
        widget$setLabel(rawToChar(dropdata))
    })
```

The context argument is a GdkDragContext, containing information about the drag event. The x and y arguments are integer valued and represent the position in the widget where the drop occurred. The text data is returned by getText as a raw vector, so it is converted with rawToChar.

Many widgets in GTK+ use the model-view-controller (MVC) paradigm. For most, like the button widget, the MVC pattern is implicit; however, widgets that primarily display data explicitly incorporate the MVC pattern into their design. The data model is factored out as a separate object, while the widget plays the role of the view and controller. The MVC approach adds a layer of complexity but facilitates the display of the dynamic data in multiple, coordinated views.

### 9.1 显示表格数据

Widgets that display lists, tables, and trees are all based on the same basic data model, GtkTreeModel. Although its name suggests a hierarchical structure, GtkTreeModel is also tabular. We first describe the display of an R data frame in a list or table view. The display of hierarchical data, as well as further details of the GtkTreeModel framework, are treated subsequently.

### 加载数据帧

As an interface, GtkTreeModel can be implemented in any number of ways. GTK+ provides simple in-memory implementations for hierarchical and nonhierarchical data. R uses data frames to hold tabular data, where each column is of a certain class, and each row is related to some observational unit. This fits the structure of GtkTreeModel when there is no hierarchy. The RgtkDataFrame class implements GtkTreeModel on top of an R data frame. Compared to the model implementations built into GTK+, RgtkDataFrame affords the R programmer the benefits of improved speed, convenience and familiarity.

For nonhierarchical data, this is usually the model of choice, so we discuss it first. Populating an RgtkDataFrame is far faster than for a GTK+ model, because data is retrieved from the data frame on demand. There is no need to copy the data row by row into a separate data structure. Such an approach would be especially slow if implemented as a loop in R. The constructor rGtkDataFrame takes a data frame as an argument. The column classes are important, so even if this data frame is empty, the user should specify the desired column classes upon construction.

An object of class RGtkDataFrame supports the familiar S3 methods [, <-, dim, and as.data.frame. The [<- method does not have quite the same functionality as it does for a data frame. Columns cannot be removed by assigning values to NULL, and column types should not be changed. These limitations are inherent in the design of GTK+: columns cannot be removed from GtkTreeModel, and views expect the data type to remain the same.

### 示例 9.1：定义和操作 RGtkDataFrame

The basic data frame methods are similar.

```
data(Cars93, package="MASS")    # mix of classes
model <- rGtkDataFrame(Cars93)
model[1, 4] <-
model[1, 4]    # get value
[1] 12
```

As with a data frame, assignment to a factor must be from one of the possible levels.

The data frame combination functions rbind and cbind are unsupported, as they would create a new data model, rather than modify the model in place. Thus, we should add rows with appendRows and add columns with appendColumns (or sub-assignment, [<).

The setFrame method replaces the underlying data frame.

```
model$setFrame(Cars93[1:5, 1:5])
```

Replacing the data frame is the only way to remove rows, as this is not possible with the conventional data frame sub-assignment interface. Removing columns or changing their types remains impossible. The new data frame cannot contain more columns and rows than the current one.

If the new data frame has more rows or columns, then the appropriate append method should be used first.

### 以列表或表格形式显示数据

GtkTreeView is the primary view of GtkTreeModel. It serves as the list, table, and tree widget in GTK+. A treview is essentially a container of columns, where every column has the same number of rows. If the view has a single column, it is essentially a list. If there are multiple columns, it is a table. If the rows are nested, it is a tree table, where every node has values on the same columns.

A treview is constructed by gtkTreeView:

```
view <- gtkTreeView(model)
```

Usually, as in the above, the model is passed to the constructor. Otherwise, the model may be accessed with setModel and getModel.

A newly created treview displays zero columns, regardless of the number of columns in the model. Each column, an instance of GtkTreeViewColumn, must be constructed, inserted into the view, and instructed to render content based on one or more columns in the data model:

```
column <- gtkTreeViewColumn()
column$setTitle("Manufacturer")
cell_renderer <- gtkCellRendererText()
column$packStart(cell, render)
column$addAttribute(cell, renderer, "text", 0)
view$insertColumn(column, 0)
```

A column with the title “制造商” is inserted at the first position (0-based). For displaying a simple data frame, we need only to render text. Each row in a column consists of one or more cells, managed in a layout. The number of cells and how each cell is rendered is uniform down a column. As an implementation of GtkCellLayout, GtkTreeViewColumn delegates the responsibility of rendering to one or more GtkCellRenderer objects. The cell renderers are packed into the column, which behaves much like a box container. Rendering of text cells is the role of the GtkCellRendererText class. There are several properties that control how the text is rendered. An attribute links the model column to a renderer property. The most important property is text, the text itself. In the example, we bind the text property to the first (0-indexed) column in the model.

GtkTreeView provides the insertColumnWithAttributes convenience method to perform all of these steps with a single call. We invoke it to add a second column in our view:

```
view$insertColumnWithAttributes(position = -1,
                                    title = "Model",
                                    cell = gtkCellRendererText(),
                                    text = 2 - 1) # second column
```

The -1 passed as the first argument indicates that the column should be appended. Next, we specify the column title, a cell renderer, and an attribute that links the text renderer property to the second column in the model. In general, any number of attributes may be defined after the third argument. We will use the above idiom in all of the following examples, as it is much more concise than performing each step separately.

1如 tcltk 所证明，在需要时如此。





![](img/b954c997605e3b9e63bd4fa3699aae4a_178_0.png)

图 9.1: 带有滚动窗口的 GtkTreeView 实例。

显示整个 Cars93 数据帧并无太大不同。在这里，我们重新构建视图，为数据帧中的每一列插入一个视图列，即模型。

```
view <- gtkTreeView(model)
  mapply(view$insertColumnWithAttributes ,
         position = -1,
         title = colnames(model),
         cell = list(gtkCellRendererText()),
         text = seq_len(ncol(model)) - 1
       )
```

图 9.1 显示了可滚动窗口中的视图：

```
window <- gtkWindow()
window$setTitle("Tabular view of data frame")
scrolled_window <- gtkScrolledWindow()
window$add(scrolled_window)
scrolled_window$add(view)
```

## 操作视图列

GtkTreeView 小部件本质上是一组列。列通过 insertColumn 方法或如上所示的 insertColumnWithAttributes 方法添加到树视图中。列可以通过 moveColumnAfter 方法移动，并通过 removeColumn 方法移除。getColumns 方法返回包含所有树视图列的列表。

有几个属性用于控制 GtkTreeView 实例的行为和尺寸。属性“resizable”决定用户是否可以通过拖动鼠标来调整列的大小。尺寸属性“width”、“min-width”和“fixed-width”控制大小。列的可见性可以通过 setVisible 方法进行调整。

## 其他功能

树视图具有多种特殊功能，包括排序、增量搜索和拖放重新排序。排序在第 9.1 节中讨论。要启用搜索，enable-search 应为 TRUE（默认值），并且 search-column 属性应设置为要搜索的列。当用户输入 control-f 时，树视图会弹出搜索框。要将任意文本输入小部件指定为搜索框，请调用 setSearchEntry。输入框可以放置在 GUI 的任何位置。列始终可以通过拖放重新排序。通过拖放重新排序行由 reorderable 属性启用。

## 美学属性

GtkTreeView 能够呈现一些视觉指南。如果 rules-hint 为 TRUE，则会指示主题以交替颜色绘制行。要显示网格线，请将 enable-grid-lines 设置为 TRUE。

## 访问 GtkTreeModel

虽然 RgtkDataFrame 为操作 GtkTreeModel 中的数据提供了熟悉的接口，但通常需要直接与 GTK+ API 交互，例如在使用另一种数据模型或解释用户选择时。有两种主要方式可以索引树模型中的行：路径和迭代器。

要直接索引任意行，GtkTreePath 是合适的。对于表格，树路径本质上是行号，从 0 开始；对于树，它是指每个层级子代索引的一整数序列。整数序列可以表示为数值向量或字符串，分别使用 gtkTreePathNewFromIndices 或 gtkTreePathNewFromString。对于平面表模型，序列中只有一个整数：

```
second_row <- gtkTreePathNewFromIndices(1)
```

引用层次结构中的行稍微复杂一些：

```
abc_path <- gtkTreePathNewFromIndices(c(0, 2, 1))
abc_path <- gtkTreePathNewFromString("0:2:1")
```

在上述内容中，两个路径都指向第一个顶级节点的第三个子节点的第二个子节点。要恢复路径的整数或字符串表示，分别使用 getIndices 或 toString。

## 迭代器

行索引的第二种方式是通过迭代器 GtkTreeIter，它更适合遍历模型。迭代器是用于遍历某些数据（如文本缓冲区或值表）的编程对象。迭代器通常是暂时的，这意味着当其源被修改时会失效。迭代器通常通过引用更新，这种行为在 R 编程中不常见。

虽然树路径是直观且透明的行索引，但迭代器是一个不透明索引，可以高效地递增。模型通常以迭代方式访问，因此 GtkTreeModel 的所有数据访问器方法都期望 GtkTreeIter，而不是 GtkTreePath。GTK+ 设计者想象典型用户会为第一行获取一个迭代器并按顺序访问每一行：

```
iter <- model$getIterFirst()
manufacturer <- character()
while(iter$retval) {
  manufacturer <- c(manufacturer, model$get(iter$iter, 0)[[1]])
  iter$retval <- model$iterNext(iter$iter)
}
```

在上述内容中，我们从 Cars93 数据帧中恢复制造商列。每当 GtkTreeModel 返回 GtkTreeIter 时，R 中的返回值是一个包含两个组件的列表：retval，一个逻辑值，指示迭代器是否有效；以及 iter，指向底层 C 数据结构的指针。get 的调用也返回一个列表，为每个作为参数传递的列索引包含一个元素。iterNext 方法就地更新传递的迭代器，即通过引用，以指向下一行。因此，不会返回新的迭代器。这在 R 中是不熟悉的行为。相反，该方法返回一个逻辑值，指示迭代器是否仍然有效，即如果不存在下一行，则返回 FALSE。

很明显，上述用法是为类似 C 的语言设计的，其中多个返回值可以方便地通过引用参数传递。这种迭代器设计还阻止了使用 apply 函数（R 的迭代器），这些函数通常因性能和清晰度的原因而优于 while 循环。一种改进方法是获取子项数量，生成行索引序列，并访问每个索引的行：

```
nrows <- model$iterNChildren(NULL)
manufacturer <- sapply(seq(nrows) - 1L, function(i) {
  iter <- model$iterNthChild(NULL, i)
  model$get(iter$iter, 0)[[1]]
})
```

在这里，我们使用 NULL 来引用位于表格行之上的虚拟根节点。不幸的是，这种用法既不直观也不快，因此 RgtkDataFrame 的优势应该显而易见。

## 在路径和迭代器之间转换

我们可以在路径和迭代器之间转换。GtkTreeModel 上的 getIter 方法为路径返回一个迭代器。从路径的字符串表示到迭代器的快捷方式是 getIterFromString。迭代器指向的路径由 getPath 返回。

最后的一点：GtkTreeIter 由模型创建和管理，而 GtkTreePath 与模型无关。不可能在模型之间甚至在模型修改之间使用迭代器。模型更改后，迭代器无效。树路径可能仍然指向有效行，但通常不会是更改前的同一行。要在树模型更改之间引用同一行，使用 GtkTreeRowReference。

## 选择

用户与树视图交互有多种模式：如果单元格不可编辑，则选择是主要模式。单击选择值，双击通常用于启动操作。如果单元格可编辑，则双击或单击已选中的行将启动内容的编辑。单元格值的编辑是一个复杂的话题，由 GtkCellRenderer 的派生类处理，见第 9.1 节。在这里，我们将讨论限制在行的选择上。

GTK+ 提供了类 GtkTreeSelection 来管理行选择。每个树视图都有一个由 getSelection 方法返回的 GtkTreeSelection 实例。

选择对象的用法取决于选择模式，即是否可以选择多行。模式通过 setMode 方法配置，值来自 GtkSelectionModel，包括“multiple”用于允许选择多行，以及“single”用于将选择限制为单行或无。例如，我们创建一个视图并将其限制为单选：

```
model <- rGtkDataFrame(mtcars)
view <- gtkTreeView(model)
selection <- view$getSelection()
selection$setMode("single")
```

当只能进行单选时，getSelected 方法将所选行作为列表返回，包含用于指示成功的 retval、指向树模型的 model 以及表示模型中所选行的迭代器的 iter。如果我们的树视图已显示并进行了选择，此代码将返回第一列中的值：

```
selected <- selection$getSelected()
with(selected, model$getValue(iter, 0)$value)
```

[1] 21.4

当允许多选时，getSelectedRows 方法返回包含 model 和 retval 的列表，retval 是树路径列表。

要响应选择，请连接到 GtkTreeSelection 上的 changed 信号。在选择时，此处理程序将打印第一列中的所选值：




```
gSignalConnect(selection, "changed", function(selection) {
  selected_rows <- selection$getSelectedRows()
  if(length(selected_rows$retval)) {
    rows <- sapply(selected_rows$retval,
                   gtkTreePathGetIndices) + 1L
    selected_rows=model[rows, 1]
  }
})
```

当某行不可编辑时，双击事件或键盘命令会触发 treeview 的 row-activated 信号。回调函数的参数包括：tree.view 指向发出信号的小部件，path 存储所选行的树路径，column 包含 treeview 列。列号不会被返回。如果对此感兴趣，可以通过用户数据参数传递，或通过类似下面的命令将其与 treeview 的子项进行匹配：

```
apply(view$getColumns(), function(i) i == column)
```

### 排序

表格小部件按列排序是常见的 GUI 功能。按照惯例，用户单击列标题以切换排序。GtkTreeView 支持这种交互，尽管实际排序发生在模型中。任何实现 GtkTreeSortable 接口的模型都支持排序。RGtkDataFrame 属于此类。当 GtkTreeView 直接附加到可排序模型时，只需在点击标题时告知每个视图列要用于排序的模型列即可：

```
column <- view$getColumn(0)
column$setSortColumnId(0)
```

在上述示例中，单击第一个视图列的标题将按第一个模型列进行排序。幕后，GtkTreeViewColumn 会将其排序列设置为模型上的排序列，即：

```
model$setSortColumnId(0, "ascending")
```

然而，某些模型（如下一节将介绍的 GtkTreeModelFilter）不实现 GtkTreeSortable。此外，对模型进行排序会永久更改其行的顺序，在某些情况下可能不可取。解决方案是使用可排序模型对原始模型进行代理。代理从原始模型获取所有数据，并根据排序列的顺序重新排列行。GTK+ 提供了 GtkTreeModelSort 以实现此目的：

```
model <- rGtkDataFrame(Cars93)
sorted_model <- gtkTreeModelSortNewWithModel(model)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_183_0.png)

图 9.2：当可排序模型传递给 treeview 时，我们可以单击列标题对数据进行排序。“Type”列应用了自定义排序函数。

```
view <- gtkTreeView(sorted_model)
mapply(view$insertColumnWithAttributes ,
       position = -1,
       title = colnames(model),
       cell = list(gtkCellRendererText()),
       text = seq_len(ncol(model)) - 1)
apply(seq_len(ncol(model)), function(i)
      view$setColumn(i - 1)$setSortColumnId(i - 1))
```

当用户对表格进行排序时，底层存储不会被修改。可以通过在可排序模型上调用 setSortFunc 方法来更改默认排序函数。以下函数展示了如何为 Type 变量实现特殊排序（图 9.2）。

```
f <- function(model, iter1, iter2, user.data) {
  types <- c("Compact", "Small", "Sporty", "Midsize",
             "Large", "Van")
  column <- user.data
  val1 <- model$getValue(iter1, column)$value
  val2 <- model$getValue(iter2, column)$value
  as.integer(match(val1, types) - match(val2, types))
}
sorted_model$setSortFunc(sort.column.id = 3 - 1, sort.func=f,
                         user.data = 3 - 1)
```

### 过滤

上一节介绍了 GtkTreeModelSort 中代理模型的概念。代理的另一个常见应用是过滤。对于通过代理模型进行过滤，GTK+ 提供了 GtkTreeModelFilter 类。基本思想是，基模型中的额外列存储逻辑值，以指示某行是否应可见。该列的索引

![](img/b954c997605e3b9e63bd4fa3699aae4a_184_0.png)

图 9.3：通过文本输入小部件输入的值过滤数据模型的示例。

将被传递给过滤模型，该模型仅提供过滤列为 TRUE 的那些行。

这是基本用法：

```
DF <- Cars93
model <- rGtkDataFrame(cbind(DF, .vis=rep(TRUE, nrow(DF))))
filtered.model <- model$filter()
filtered.model$setVisibleColumn(length(DF))
view <- gtkTreeView(filtered.model) # 0-based
## Adjust filter
model[,"vis"] <- DF$MPG.highway >= 30
```

过滤模型的构造函数是 gtkTreeModelFilter，它巧合地也作为基模型上的方法工作，即 model$filter()。要从过滤器中检索原始模型，请调用其 getModel 方法。setVisibleColumn 方法指定模型中存储逻辑值的列。要自定义过滤，可以使用 setVisibleFunc 注册一个函数。回调函数给定行指针，如果行通过过滤则应返回 TRUE（参见示例 9.4）。过滤模型可以像任何其他树模型一样处理，包括附加到 GtkTreeView。

### 示例 9.2：使用过滤

本示例展示了如何使用 GtkTreeModelFilter 根据行是否匹配文本输入框中输入的值来过滤行。最终结果类似于具有自动完成功能的输入小部件。

首先，我们创建一个数据框。可见列将添加到 GtkDataFrame 实例中以调整可见行。

```
DF <- data.frame(state.name)
DF$visible <- rep(TRUE, nrow(DF))
```

```
model <- rGtkDataFrame(DF)
```

过滤模型需要指定包含逻辑值的列；在本示例中，它是最后一列。

```
filtered_model <- model$filter()
filtered_model$setVisibleColumn(ncol(DF) - 1) # offset
view <- gtkTreeView(filtered_model)
```

接下来，我们创建一个单列的基本视图：

```
view$insertColumnWithAttributes(0, "Col",
gtkCellRendererText(), text = 0)
```

将使用一个输入小部件来控制过滤。在回调中，我们调整 rGtkDataFrame 实例的可见列以反映要显示的行。当 val 为空字符串时，grepl 的结果为 TRUE，因此将显示所有行。

```
entry <- gtkEntry()
gSignalConnect(entry, "changed", function(entry, user.data) {
pattern <- entry$getText()
DF <- user.data$getModel()
values <- DF[, "state.name"]
DF[, "visible"] <- grepl(pattern, values)
}, data=filtered_model)
```

图 9.3 显示了两个小部件放置在简单 GUI 中。

### 单元格渲染器详情

树模型中的值由 GtkCellRenderer 的派生类在矩形单元格中渲染。单元格渲染器是交互式的，因为它们还管理单元格的编辑和激活。

单元格渲染器与任何数据模型无关。其渲染角色仅限于根据当前属性值在指定的矩形区域内绘制。实现 GtkCellLayout 接口的对象（如 GtkTreeViewColumn 和 GtkComboBox，参见第 9.3 节）将一组属性与单元格渲染器关联。属性是单元格渲染器的美学属性与数据模型中的列之间的链接。当 GtkCellLayout 对象需要渲染特定单元格时，它会根据属性使用当前模型行的值来配置渲染器的属性。因此，从数据到可视化的映射取决于渲染器实例的类、其显式属性设置以及单元格布局中与渲染器关联的属性。

例如，要渲染文本，GtkCellRendererText 是合适的。text 属性通常通过属性链接到模型中的文本列，因为文本会随行而变化。然而，背景

## 9. RGtk2: 使用数据模型的小部件

颜色（cell-background 属性）可能对列中的所有行都相同，因此会显式设置，而无需使用属性：

```
cell_renderer <- gtkCellRendererText()
cell_renderer['cell-background'] <- "gray"
```

基类 GtkCellRenderer 定义了所有渲染任务共有的许多属性。xalign 和 yalign 属性指定对齐方式，即当渲染区域未填满整个单元格时如何定位渲染区域。cell-background 属性指示整个单元格背景的颜色。

本节其余部分将描述每种类型的单元格渲染器，以及一些高级功能。

### 文本单元格渲染器

GtkCellRendererText 显示文本和数值。模型中的数值显示为字符串。最重要的属性是 text，即实际显示的文本。其他属性控制文本的显示，例如字体系列和大小、前景色和背景色，以及在显示空间不足时是否省略或换行文本。例如，我们使用 Helvetica 字体显示右对齐文本：

```
cell_renderer <- gtkCellRendererText()
cell_renderer['xalign'] <- 1 # default 0.5 = centered
cell_renderer['family'] <- "Helvetica"
```

当属性将 text 属性链接到模型中的数值列时，属性系统会自动将数字转换为其字符串表示。这遵循 R 打印数值时的相同逻辑，因此会考虑 scipen 和 digits 等选项。有关进一步自定义，请参见下文“覆盖属性映射”段落。

### 可编辑单元格

当文本单元格的 editable 属性（或切换单元格的 activatable 属性）设置为 TRUE 时，单元格内容可以更改。这允许用户通过 GUI 对底层模型进行更改。尽管视图会自动反映对模型所做的更改，但反之则不然。必须为单元格渲染器的 editable（toggled）信号分配回调函数以实现更改。“edited”信号的回调函数具有 renderer、path（所选行的路径，作为字符串）和 new.text（包含编辑后文本的值，作为字符串）参数。这些参数不包括 treeview 对象或列索引，因此应通过其他方式提供，例如从处理程序的封闭环境中提供。例如，以下是如何在回调函数中更新 RGtkDataFrame 模型：




![](img/b954c997605e3b9e63bd4fa3699aae4a_187_0.png)

图 9.4: 用于为对 title 的调用收集参数的树视图。

```
cell_renderer['editable'] <- TRUE
gSignalConnect(cell_renderer, "edited",
               f=function(cell_renderer, path, newtext, user.data) {
                 i <- as.numeric(path) + 1
                 j <- user.data$column
                 model <- user.data$model
                 model[i, j] <- newtext
               },
               data=list(model=store, column=1))
```

在使用可编辑单元格创建数据框编辑器之前，我们应先查看 RGtk2Extras 包中 gtkDFEdit 提供的编辑器是否满足要求。

用户可能期望，一旦某个单元格被编辑，下一个单元格即被设置为可编辑状态。为此，我们必须移动光标并激活下一个单元格的编辑。对于 GtkTreeView，这是通过 setCursor 方法实现的。

## 示例 9.3: 使用表格收集参数

本示例展示了一种在表格中使用可编辑单元格来收集参数或选项的方法，而非使用独立的文本输入小部件。表格可以在熟悉的界面中提供紧凑的输入区域。

在本示例中，我们收集 title 函数参数的值。我们首先创建一个包含参数名和默认值以及一些附加值的数据框：

```
opts <- c("main", "sub", "xlab", "ylab", "line", "outer")
DF <- data.frame(option = opts,
                 value = c("", "", "", "", "0", "FALSE"),
                 class = c(rep("character", 4), "integer", "logical"),
                 edit_color = rep("gray95", 6),
                 dirty = rep(FALSE, 6),
                 stringsAsFactors = FALSE)
```

不幸的是，我们需要将默认值强制转换为字符型，以便将其存储在单个列中。我们将类保留在 class 列中，以便日后进行强制转换。edit_color 和 dirty 列与编辑相关，将在后文说明。

现在我们创建模型并配置第一列：

```
model <- gtkTreeDataFrame(DF)
view <- gtkTreeView(model)
##
cell_renderer <- gtkCellRendererText()
cell_renderer['background'] <- 'gray80'
view$InsertColumnWithAttributes(position = -1,
                                title = "Option",
                                cell = cell_renderer,
                                text = 1 - 1)
```

第一列具有下面指定的特殊背景色，指示单元格不可编辑。第二列可编辑，并具有状态相关的背景色，指示单元格是否已被编辑（图 9.4 中的 xlab 列）：

```
cell_renderer <- gtkCellRendererText()
cell_renderer['editable'] <- TRUE
view$InsertColumnWithAttributes(position = -1,
                                title = "Value",
                                cell = cell_renderer,
                                text = 2 - 1,
                                background = 4 - 1
                                )
```

要将视图附加到模型，我们将单元格渲染器连接到 edited 信号。在此，我们使用 class 值来格式化文本，然后设置条目的背景色和 dirty 标志。后者使我们能够轻松找到已编辑的值。

```
gSignalConnect(cell_renderer, "edited",
                 function(cell_renderer, path, new.text, user.data) {
                   model <- user.data$model
                   i <- as.numeric(path) + 1; j <- user.data$column
                   val <- as(new.text, model[i, j]$class)
                   model[i,j] <- as(val, "character")
                   model[i, 'dirty'] <- TRUE   # mark dirty
                   model[i, 'edit_color'] <- 'gray70' # change color
                 }, data=list(model=model, column=2))
```

一个简单的窗口显示我们的 GUI。

```
window <- gtkWindow(show=FALSE)
window[["title"]] <- "Option editor"
window$setSizeRequest(300,500)
scrolled_window <- gtkScrolledWindow()
window$add(scrolled_window)
scrolled_window$add(view)
window$show()
```

将此对话框实现到 GUI 中需要编写一个函数，将模型值映射到对 title 函数的适当调用。dirty 标志使此变得容易，但此处我们不深入探讨此任务。相反，我们通过提供提示信息来添加一些额外细节。

### 提示信息

在本示例中，我们的函数具有内置文档。下面，我们使用 helpr 包中的一个内部函数来提取每个参数的描述。我们将其保留在名为 descs 的列表中，以便日后查找。

```
require(helpr, quietly=TRUE)
package <- "graphics"; topic <- "title"
rd <- helpr:::parse_help(helpr:::pkg_topic(package, topic),
package = package)
descs <- rd$params$args
names(descs) <- sapply(descs, function(i) i$param)
```

对于许多小部件，添加提示信息只需调用 setTooltipText 即可。然而，在树视图中这更复杂，因为每个单元格应获得不同的提示。要为树视图添加提示信息，我们首先指示需要提示信息，然后连接到 query-tooltip 信号：

```
view["has-tooltip"] <- TRUE
gSignalConnect(view, "query-tooltip",
function(view, x, y, key_mode, tooltip, user.data) {
out <- view$getTooltipContext(x, y, key_mode)
if(!out$retval) {
model <- view$getModel()
i <- as.numeric(out$path$toString()) + 1
val <- model[i, "option"]
txt <- descs[[val]]$desc
txt <- gsub("<code>", "<b>", txt) # no code in Pango
tooltip$setMarkup(txt)
}
out$retval
})
```

需要注意的是，我们正在调用一个仍在积极开发中的包的内部例程，而该包又依赖于 R 的不稳定特性。一般来说，这种做法可能导致维护麻烦。本示例的目的仅在于在树视图上提供提示信息的自然演示。

在此回调中，我们检查是否拥有适当的上下文（即位于某一行中），如果是，则使用路径查找要在提示信息中设置的描述。描述使用 HTML 进行标记，但提示信息仅使用 Pango。由于 code 标签不是 Pango，我们使用 gsub 将其更改为粗体标签。

## 组合框和微调按钮单元格渲染器

GtkCellRendererCombo 和 GtkCellRendererSpin 分别允许使用组合框或微调按钮编辑文本单元格。填充组合框菜单需要指定两个属性：model 和 text-column。菜单项从 model 给定的 GtkTreeModel 中按 text-column 给定的列索引检索。如果 has-entry 为 TRUE，则显示组合框输入项。

```
cell_renderer <- gtkCellRendererCombo()
model <- rGtkDataFrame(state.name)
cell_renderer["model"] <- model
cell_renderer["text-column"] <- 0
cell_renderer["editable"] <- TRUE   # needed
```

微调按钮编辑器通过在 adjustment 属性上设置 GtkAdjustment 来配置。

当在组合框中选择某个项时，会发出 changed 信号。微调按钮单元格渲染器从 GtkCellRendererText 继承 edited 信号。

## Pixbuf 单元格渲染器

要在单元格中显示图像，GtkCellRendererPixbuf 是合适的选择。图像通过以下属性之一指定：stock-id（标识符）；icon-name（主题图标的名称）；或 pixbuf（持有内存中图像的实际 GdkPixbuf 对象）。使用列表，我们可以将 GdkPixbuf 存储在 data.frame 中，从而也可存储在 RGtkDataFrame 中。这将在下一个示例中演示。

## 示例 9.4: 变量选择小部件

本示例展示如何创建一个用于从数据框中选择变量的 GUI。该 GUI 基于两个列表。左侧列表指示可选择的变量，右侧列表显示已选择的变量。一个指示变量类型的图标放置在变量名旁边（图 9.5）。类似的机制是图 1.4 中 SPSS 模型规范 GUI 的一部分。为说明目的，我们使用 Cars93 数据集。

```
DF <- get(data(Cars93, package="MASS"))
```

首先，我们为每个变量渲染一个图标。ProggGUIinR 包中的 make_icon 函数创建一个作为网格对象的图标，我们使用 cairoDevice 将其渲染：



![](img/b954c997605e3b9e63bd4fa3699aae4a_191_0.png)

图 9.5: 用于选择一个或多个变量的界面示例。表格视图中使用图标来指示变量类型。

```
make_icon_pixmap <- function(x, ...) {
  require(grid); require(cairoDevice)
  pixmap <- gdkPixmapNew(drawable = NULL, width = 16, height=16,
                         depth = 24)
  asCairoDevice(pixmap)
  grid.newpage()
  grid.draw(make_icon(x))
  dev.off()
  gdkPixbufGetFromDrawable(NULL, pixmap, NULL, 0,0,0,0,-1,-1)
}
```

两个列表视图基于相同的底层数据模型，该模型包含三列：变量名、图标以及变量是否已选中。我们构建相应的数据框，并将其封装在 RGtkDataFrame 实例中：

```
model_df <- data.frame(Variables = I(sort(names(DF))),
                         icon = I(apply(DF, make_icon_pixmap)),
                         selected = rep(FALSE, ncol(DF)))
model <- RGtkDataFrame(model_df)
```

第一个视图仅显示未选中的变量，而另一个视图仅限于选中的变量。因此，每个视图将基于不同的过滤器：

```
selected_filter <- model$filter()
selected_filter$SetVisibleColumn(2)
unselected_filter <- model$filter()
unselected_filter$SetVisibleFunc(function(model, iter) {
  !model$Get(iter, 2)[[1]]
})
```

## 9. RGtk2: 使用数据模型的小部件

选中过滤器相对容易定义，使用 selected 作为可见列。对于未选中过滤器，我们需要定义一个自定义可见函数，以反转选中列。

接下来，我们为每个过滤器创建一个视图：

```
views <- list()
views$unselected_view <- gtkTreeView(unselected_filter)
views$selected_view <- gtkTreeView(selected_filter)
# #
apply(views, function(view) {
  selection <- view$getSelection()
  selection$setMode('multiple')
})
```

每个单元格都需要同时显示图标和标签。这是通过将两个单元格渲染器打包到列中来实现的：

```
make_view_column <- function() {
  column <- gtkTreeViewColumn()
  column$setTitle("Variable")
  column$packStart(cell_renderer <- gtkCellRendererPixbuf())
  column$addAttribute(cell_renderer, "pixbuf", IL)
  column$packStart(cell_renderer <- gtkCellRendererText())
  column$addAttribute(cell_renderer, "text", OL)
  column
}
apply(views, function(view)
  view$insertColumn(make_view_column(), 0))
```

为后续使用，我们扩展了 treeview 的 API：一个方法用于查找选中的索引（从 1 开始），另一个方法用于指示是否存在选中：

```
## add to the gtkTreeView API for convenience
gtkTreeViewSelectedIndices <- function(object) {
  model <- object$getModel() # Filtered!
  paths <- object$getSelection()$getSelectedRows()$retval
  path_strings <- sapply(paths, function(i)
    model$convertPathToChildPath(i)$toString()
  )
  if(length(path_strings) == 0)
    integer(0)
  else
    as.numeric(path_strings) + 1 #1-based
}
## does object have selection?
gtkTreeViewHasSelection <-
  function(obj) length(obj$selectedIndices()) > 0
```

现在我们创建按钮并连接到 clicked 信号。处理程序通过切换选中变量，将选中的值移动到另一个列表：

```
buttons <- list()
buttons$unselect_button <- gtkButton("< ")
buttons$select_button <- gtkButton("> ")
toggleSelectionOnClick <- function(button, view) {
  gSignalConnect(button, "clicked", function(button) {
    message("clicked")
    ind <- view$getSelectedIndices()
    model[ind, "selected"] <- !model[ind, "selected"]
  })
}
apply(1:2, function(i) toggleSelectionOnClick(buttons[[i]],
    views[[3-i]]]))
```

我们希望按钮仅在存在可能移动时才敏感。这是由是否存在选中来决定的：

```
apply(buttons, gtkWidgetSetSensitive, FALSE)
trackSelection <- function(button, view) {
  gSignalConnect(view$getSelection(), "changed",
    function(x) button["sensitive"] <- !view$hasSelection())
}
apply(1:2, function(i) trackSelection(buttons[[i]],
    views[[3-i]]]))
```

现在我们使用水平盒布局 GUI，将视图和包含选择按钮的盒子打包其中。视图将是可滚动的，因此放置在滚动窗口中。

```
window <- gtkWindow(show=FALSE)
window$setTitle("Select variables example")
window$setDefaultSize(600, 400)
hbox <- gtkHBox()
window$add(hbox)
## scrollbars
scrolls <- list()
scrolls$unselected_scroll <- gtkScrolledWindow()
scrolls$selected_scroll <- gtkScrolledWindow()
mapply(gtkContainerAdd, object = scrolls, widget = views)
mapply(gtkScrolledWindowSetPolicy, scrolls,
    "automatic", "automatic")
## buttons
button_box <- gtkVBox()
centered_box <- gtkVBox()
button_box$packStart(centered_box, expand=TRUE, fill = FALSE)
centered_box$setSpacing(12)
```

```
sapply(buttons, centered_box$packStart, expand = FALSE)
##
hbox$packStart(scrolls$unselected_scroll, expand = TRUE)
hbox$packStart(button_box, expand = FALSE)
hbox$packStart(scrolls$selected_scroll, expand = TRUE)
```

最后，我们显示顶级窗口：

```
window$show()
```

## 切换单元格渲染器

二进制数据可以通过切换来表示。gtkCellRendererToggle 将在单元格中创建一个复选框，如果 active 属性为 TRUE，则该复选框会显示为选中状态。如果为该属性定义了属性，则模型的更改将反映在视图中。为了响应用户与视图的交互来修改模型，需要更多工作。单元格的 activatable 属性必须为 TRUE，才能接收用户输入。程序员随后需要连接到 toggled 信号，以响应 active 状态的变化来更新模型。

```
cell_renderer <- gtkCellRendererToggle()
cell_renderer["activatable"] <- TRUE # cell can be activated
cell_renderer["active"] <- TRUE
gSignalConnect(cell_renderer, "toggled", function(w, path) {
    model$active(as.numeric(path) + 1) <- w["active"]
})
```

要将切换呈现为单选按钮而不是复选框，请将 radio 属性设置为 TRUE。同样，程序员负责通过 toggled 信号实现单选按钮逻辑。

## 示例 9.5: 在树视图中显示复选框列

此示例演示了构建一个 GUI，用于从数据框中选择一行或多行。我们将显示可从 CRAN 升级的已安装包列表，尽管此代码可以平凡地推广到任何选择列表。用户通过单击由切换单元格渲染器生成的复选框来选择一行。

要获取可升级的已安装包，我们使用 utils 包提供的一些函数。

```
old_packages <-
old.packages()[, c("Package", "Installed", "ReposVer")]
DF <- as.data.frame(old_packages)
```

此函数将在选定的行上调用。在这里，我们只需调用 install.packages 来更新选定的包。

```
doUpdate <- function(old_packages)
install.packages(old_packages$Package)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_195_0.png)

图 9.6: 使用 GtkCellRendererToggle 实例呈现的复选框来选择包的 GUI。

要显示数据框，我们首先向数据框追加一列以存储选择信息，然后创建相应的 RGtkDataFrame。

```
model <- RGtkDataFrame(cbind(DF, .toggle=rep(FALSE, nrow(DF))))
```

我们的树视图为每个文本列使用简单的文本单元格渲染器，但包含选择复选框的第一列除外。

```
view <- gtkTreeView()
cell_renderer <- gtkCellRendererToggle() # add toggle
view$insertColumnWithAttributes(0, "", cell_renderer,
active = ncol(DF))

cell_renderer['activatable'] <- TRUE
gSignalConnect(cell_renderer, "toggled",
function(cell_renderer, path, user.data) {
view <- user.data
row <- as.numeric(path) + 1
model <- view$getModel()
n <- dim(model)[2]
model[row, n] <- !model[row, n]
], data=view)
}
```

文本列一次性添加：

```
mapply(view$insertColumnWithAttributes, -1, colnames(DF),
list(gtkCellRendererText()), text = seq_along(DF) -1L)
```

最后，我们将存储连接到模型。

```
view$setModel(model)
```





为了允许用户发起操作，我们创建一个按钮并分配一个回调函数。我们传入视图，而不是模型，以防模型会被 doUpdate 调用重新创建。在实际应用中，一旦某个包被升级，它就会从显示中移除。

```
button <- gtkButton("Update packages")
gSignalConnect(button, "clicked", function(button, data) {
  view <- data
  model <- view$getModel()
  old_packages <-
    model[model[, ncol(model)], -ncol(model), drop = FALSE]
  doUpdate(old_packages)
}, data=view)
```

我们的基本 GUI 将视图放入一个盒子容器中，该容器还保存用于发起操作的按钮。

```
window <- gtkWindow(show = FALSE)
window$setTitle("Installed packages that need upgrading")
window$setSizeRequest(300, 300)
vbox <- gtkVBox(); window$add(vbox)
scrolled_window <- gtkScrolledWindow()
vbox$packStart(scrolled_window, expand = TRUE, fill = TRUE)
scrolled_window$add(view)
scrolled_window$setPolicy("automatic", "automatic")
vbox$packStart(button, expand = FALSE)
window$show()
```

## 进度单元格渲染器

为了在单元格中以可视方式传达进度，支持进度条和旋转器动画这两种模式。这些模式分别对应 GtkCellRendererProgress 和 GtkCellRendererSpinner。

在 GtkCellRendererProgress 的情况下，其 value 属性接受 0 到 100 之间的值，表示完成的量，默认值为 0。超出此范围的值将通过错误消息发出信号。例如，

```
cell_renderer <- gtkCellRendererProgress()
cell_renderer["value"] <- 50
```

在没有明确终点的情况下指示进度时，GtkCellRendererSpinner 更合适。当 active 属性为 TRUE 时显示旋转器。递增 pulse 属性以驱动动画。

## 覆盖属性映射

将模型值映射到渲染器属性的默认行为很简单：值从模型中提取并直接传递给单元格渲染器属性。如果数据类型不同，例如字符串属性的数值，则使用属性系统定义的低级例程转换该值。有时希望用更复杂的逻辑覆盖此映射。

例如，将数字转换为字符串是一项非平凡的任务。尽管 R 打印系统中的逻辑通常表现可接受，但肯定有定制的空间。一个示例是通过固定小数位数来对齐浮点数。这可以在模型中完成（例如，使用 `sprintf` 格式化并强制转换为字符数据）。或者，我们可以保持数据的完整性并在渲染期间执行转换。这需要在将模型值传递给单元格渲染器之前拦截它。

在 GtkTreeView 的特定情况下，可以指定一个覆盖此步骤的回调函数。该回调函数类型为 `GtkTreeCellDataFunc`，传递的参数包括 treeview 列、单元格渲染器、模型、指向模型中行的迭代器，以及可选的用户数据参数。该函数的任务是设置单元格渲染器的适当属性。例如，此回调函数将格式化浮点数：

```
func <- function(column, cell_renderer, model, iter, data) {
  val <- model$getValue(iter, 0)$value
  f_val <- sprintf("%.3f", val)
  cell_renderer['text'] <- f_val
  cell_renderer['xalign'] <- 1
}
```

然后需要将该函数注册到正在从模型中渲染数值列的 `GtkTreeViewColumn` 上：

```
view <- gtkTreeView(rGtkDataFrame(data.frame(rnorm(100))))
cell_renderer <- gtkCellRendererText()
view$insertColumnWithAttributes(0, "numbers", cell_renderer,
                                text = 0)
column <- view$getColumn(0)
column$setCellDataFunc(cell_renderer, func)
```

最后一行是关键：调用 `setCellDataFunc` 将我们的自定义格式化函数注册到视图列上。

使用此类函数的一个缺点是每次渲染单元格时都会执行 R 代码。如果性能很重要，请考虑在模型中预先转换数据，或调整 R 中打印实数的选项，即 `scipen` 和 `digits`。

为了进一步自定义渲染，并在超出 GtkTreeView 的一般情况下，我们可以实现一种新的 `GtkCellRenderer` 类型。有关扩展 GTK+ 类的更多详细信息，请参见第 11 章。

### 9.2 显示层次结构数据

虽然 GtkDataFrame 模型是 GtkTreeModel 的一个方便实现，但它有其局限性。其中主要的是它不支持层次结构数据。GTK+ 使用 GtkListStore 和 GtkTreeStore 实现 GtkTreeModel，它们分别存储非层次结构和层次结构表格数据。GtkListStore 是一个平面表，而 GtkTreeStore 将表组织成层次结构。在这里，我们讨论 GtkTreeStore。

### 加载层次结构数据

树存储使用 gtkTreeStore 构建。列类型在构建时通过字符向量指定。规范使用 "GTypes"，例如用于字符数据的 gchararray、用于逻辑数据的 gboolean、用于整数数据的 gint、用于数值数据的 gdouble，以及用于 GTK+ 对象（如 pixbufs）的 GObject。

### 示例 9.6：定义树

下面，我们基于 Cars93 数据集创建一棵树，其中汽车型号（Model）按制造商（Manufacturer）组织，即每个型号行都是其制造商行的子项：

```
model <- gtkTreeStore("gchararray")
by(Cars93, Cars93$Manufacturer, function(DF) {
  parent_iter <- model$append()
  model$setValue(parent_iter, column = 0, value =
    DF$Manufacturer[1])
  sapply(DF$Model, function(car_model) {
    child_iter <- model$append(parent = parent_iter)
    if (is.null(child_iter$retval))
      model$setValue(child_iter$iter, column = 0,
        value = car_model)
  })
})
```

要使用路径从树存储中检索值，我们有：

```
iter <- model$getIterFromString("0:0")
model$getValue(iter$iter, column = 0)$value
```

```
[1] "Integra"
```

如上例所示，填充树存储依赖于两个函数：append 用于追加行，setValue 用于设置行值。将父行的迭代器传递给 append。父项为 NULL（默认值）表示该行应位于顶层。也可以使用 insert、insertBefore 或 insertAfter 插入行。

setValue 方法期望行迭代器和基于 0 的列索引。可以通过 set 方法分配整行。该方法使用位置参数以交替方式指定列和值。列索引作为偶数参数（例如 2k）出现，相应的值在奇数参数（例如 2k + 1）中。值由 getValue 方法返回，在一个列表中，组件 value 存储该值。

遍历树存储最容易通过使用 GtkTreeIter 实现，该迭代器之前在平面表的上下文中介绍过。这里我们对 Cars93 模型执行深度优先遍历以获取模型值：

```
iter <- model$getIterFirst()
values <- NULL
while(iter$retval) {
  child_iter <- model$iterChildren(iter$iter)
  while(child_iter$retval) {
    values <- c(values, model$get(child_iter$iter, 0)[[1]])
    child_iter$retval <- model$iterNext(child_iter$iter)
  }
  iter$retval <- model$iterNext(iter$iter)
}
```

层次结构引入了 iterChildren 方法，用于获取行第一个子项的迭代器。与其他返回迭代器的方法一样，返回值是一个列表，其中 retval 组件指示迭代器的有效性，存储在 iter 组件中。iterParent 方法执行相反操作，从子项迭代到父项。

**行操作** 存储中的行可以使用多种方法重新排列。调用 swap 方法交换由其迭代器引用的行。moveAfter 和 moveBefore 方法分别将一行移动到另一行之后或之前。reorder 方法根据行索引向量（例如 order 返回的向量）完全重新排序指定父项下的行。添加后，可以使用 remove 方法删除行。要删除每一行，请调用 clear 方法。

### 以树形式显示数据

一旦将层次结构数据集加载到 GtkTreeStore 等 GtkTreeModel 实现中，就可以将其传递给 GtkTreeView 小部件以树形式显示。确实，这是前一节中显示我们平面数据框的同一小部件。与之前一样，GtkTreeView 将 GtkTreeModel 显示为表格；但是，它现在添加了用于展开和折叠嵌套行的节点控件。





用户可以单击以展开或折叠树的一部分。这些操作分别触发 row-expanded 和 row-collapsed 信号的发射。

### 示例 9.7：简单的树显示

这里，我们演示了将 GtkTreeView 应用于层次数据显示的方法。我们将使用从 Cars93 数据集中构建的、在示例 9.6 中建立的模型。在该示例中，我们从数据帧定义了一个简单的树存储，包含制造商层级和不同汽车的品牌。下文将该模型称为 tstore。

创建基本视图与之前介绍的矩形数据的视图类似。

```
view <- gtkTreeView()
view$InsertColumnWithAttributes(0, "Make",
                                gtkCellRendererText(), text = 0)
```

```
[1] 1
```

```
view$setModel(model)
```

为演示 GtkTreeView 支持层次模型和平面表格模型，我们将创建一个类似的 RGtkDataFrame 并将其设置到视图上：

```
model <- RGtkDataFrame(Cars93[, "Model", drop=FALSE])
view$setModel(model)
```

### 9.3 基于模型的组合框

在 8.3 节中讨论了基本的组合框用法；在此，我们讨论使用显式数据模型来存储菜单项的更灵活、更复杂的方法。项数据是表格形式的，尽管仅限于单列。因此，GtkTreeModel 仍然是合适的模型，RGtkDataFrame 通常是首选的实现。

要基于用户创建的模型构建 GtkComboBox，应将模型传递给构造函数 gtkComboBox。该模型可以通过 setModel 方法更改或设置，并由 getModel 返回。与 GtkTreeViewColumn 类似，GtkComboBox 实现了 GtkCellLayout 接口，因此将模型值的渲染委托给打包到组合框中的 GtkCellRenderer 实例。

getActiveIter 返回一个列表，包含指向模型中当前选定行的迭代器。如果未选定任何行，列表的 retval 组件为 FALSE。setActiveIter 按迭代器设置当前选定的项。如前所述，getActive 和 setActive 方法的行为与基于 0 的索引类似。

### 示例 9.8：带记忆功能的组合框

本示例使用可编辑的组合框作为 R 帮助系统的简单界面。在此过程中，我们记录用户搜索页面的次数。

我们的组合框模型将是一个带有三列的 `RGtkDataFrame` 实例：函数名、描述访问次数的字符串，以及用于记录访问次数的整数。

```
model <- RGtkDataFrame(data.frame(filename = character(0),
 visits = character(0),
 nvisits = integer(0),
 stringsAsFactors = FALSE))
```

如前一章所介绍，GtkComboBoxEntry 小部件扩展了 GtkComboBox，为用户提供一个用于输入任意值的输入框小部件。要在树模型之上构建组合框输入框，应将模型以及保存文本项标签的列索引传递给 gtkComboBoxEntry 构造函数。无需为显示文本创建单元格渲染器，因为输入框依赖于文本标签并因此强制显示它们。当然，仍然可以为其他模型列添加单元格渲染器。我们使用此模型创建组合框，并将第一列用于文本：

```
combo_box <- gtkComboBoxEntryNewWithModel(model,
 text.column = 0)
```

目前无法将提示信息添加到组合框的下拉元素中，就像对 treeview 所做的那样。相反，我们借鉴流行的 Web 浏览器界面，将关于访问次数的文本信息添加到下拉菜单中。这要求我们打包一个新的单元格渲染器，以配合 gtkComboBoxEntry 小部件提供的原始标签：

```
cell_renderer <- gtkCellRendererText()
combo_box$packStart(cell_renderer)
combo_box$addAttribute(cell_renderer, "text", 1)
cell_renderer['foreground'] <- "gray50"
cell_renderer['ellipsize'] <- "end"
cell_renderer['style'] <- "italic"
cell_renderer['alignment'] <- "right"
```

每次请求帮助页面时都会调用此辅助函数。它首先更新访问信息，选择文本以便下次更轻松地编辑，然后调用帮助。

```
callHelpFunction <- function(combo_box, value) {
 model <- combo_box$getModel()
 ind <- match(value, model[,1, drop=TRUE])
 nvisits <- model[ind, "nvisits"] <- model[ind, "nvisits"]+1
 model[ind, "visits"] <-
   sprintf(ngettext(nvisits, "%s visit", "%s visits"), nvisits)
 ## select for easier editing
 combo_box$getChild()$selectRegion(start = 0, end = -1)
 help(value)
}
gSignalConnect(combo_box, "changed",
  f = function(combo_box, ...) {
    if(combo_box$getActive() >= 0) {
      value <- combo_box$getActiveText()
      callHelpFunction(combo_box, value)
    }
  })
```

当用户在输入框中输入新值时，我们需要检查是否之前访问过该项。如果没有，则将该值添加到我们的模型中。

```
gSignalConnect(combo_box$getChild(), "activate",
  f = function(combo_box, entry, ...) {
    value <- entry$getText()
    if(any(value == combo_box$getModel()[, 1])) {
      model <- combo_box$getModel()
      tmp <- data.frame(filename = value, visits = "",
                        nvisits = 0,
                        stringsAsFactors = FALSE)
      model$appendRows(tmp)
    }
    callHelpFunction(combo_box, value)
  },
  data = combo_box)
```

我们将其放入带有标签的最小 GUI 中：

```
window <- gtkWindow(show = FALSE)
window['border-width'] <- 15
hbox <- gtkHBox(); window$add(hbox)
hbox$packStart(gtkLabel("Help on:"))
hbox$packStart(combo_box, expand = TRUE, fill = TRUE)
#
window$show()
```

另一种方法是使用接下来介绍的 GtkEntry 的补全支持，但我们将其留给读者作为练习。

### 9.4 带补全功能的文本输入框小部件

通常，可能的选项数量太多，无法在组合框中列出。一个例子是基于 Web 的搜索引擎：可能的搜索词虽然已知且数量有限，但太多，无法列出。自动补全文本输入框已成为组合框的替代方案，可以描述为一种动态组合框输入框小部件。当用户输入字符串时，与该字符串部分匹配的内容会显示在从输入框下拉的菜单中。

GtkEntryCompletion 对象在 GTK+ 中实现文本补全。实例通过 gtkEntryCompletion 构造。底层数据库是 GtkTreeModel，例如 RGtkDataFrame，通过 setModel 方法。要将 GtkEntryCompletion 连接到实际的 GtkEntry 小部件，请在 GtkEntry 上调用 setCompletion 方法。text-column 属性指定包含补全候选项的列。

有几个属性可以调整以定制补全功能；我们提及其中一些。将 inline-selection 属性设置为 TRUE 会在滚动补全项时将顶部补全建议内联放置到输入框中；inline-completion 会自动将公共前缀添加到输入框小部件；popup-single-match 是一个逻辑值，指示在单个匹配时是否显示弹出窗口；minimum-key-length 接受一个整数，指定在检查补全之前输入框中所需的字符数（默认值为 1）。

默认情况下，数据模型中以不区分大小写的方式与输入框小部件当前值匹配的行会被显示。可以通过 setMatchFunc 方法设置新的 R 函数来覆盖此匹配函数。该函数的签名为：补全对象、来自输入框小部件的字符串（小写）、指向模型中某行的迭代器，以及可选的用户数据（通过 setMatchFunc 方法的 func.data 参数传递）。此回调应根据该行是否应显示在补全集中而返回 TRUE 或 FALSE。

### 示例 9.9：带补全功能的文本输入框

本示例说明向文本输入框添加文本输入框的步骤。

我们创建一个带有补全数据库的输入框：

```
entry <- gtkEntry(); completion <- gtkEntryCompletion()
entry$setCompletion(completion)
```

我们将使用一个 RGtkDataFrame 实例作为补全模型，为示例选取一个方便的名称列表。我们在补全对象上设置模型和文本列索引，然后设置一些属性以定制补全处理方式：

```
model <- RGtkDataFrame(state.name)
completion$setModel(model)
completion$setTextColumn(0)
completion['inline-completion'] <- TRUE
completion['popup-single-match'] <- FALSE
```





我们希望文本搜索能够匹配字符串的任意部分，而不仅仅是开头，因此我们定义了自己的匹配函数：

```
matchAnywhere <- function(completion, key, iter, user.data) {
  model <- completion$getModel()
  row.value <- model$getValue(iter, 0)$value
  key <- completion$getEntry()$getText() # case sensitivity
  grepl(key, row.value)
}
completion$setMatchFunc(matchAnywhere)
```

我们从条目小部件中获取字符串，而不是传递的值，因为后者已被标准化为小写。

### 9.5 在文本条目之间共享缓冲区

从 GTK+ 版本 2.18 开始，多个 GtkEntry 实例可以通过共享缓冲区同步其文本。每个条目从同一底层模型（即 GtkEntryBuffer）获取其文本。这里，我们构建两个条目，共享一个缓冲区：

```
buffer <- gtkEntryBuffer()
entry1 <- gtkEntry(buffer = buffer)
entry2 <- gtkEntry(buffer = buffer)
entry1$setText("echo")
entry2$getText()
```

[1] "echo"

"entry1" 中的文本更改已反映在 "entry2" 中。

### 9.6 文本视图

多行文本区域通过 GtkTextView 实例显示。这些实例提供了对伴随的 GtkTextBuffer 的视图，后者是存储文本及其他待渲染对象的模型。视图负责显示缓冲区中的文本，并提供用于调整制表符、边距、缩进等的方法。文本缓冲区存储实际文本，其方法用于添加和操作文本。

使用 GtkTextView 创建文本视图。底层文本缓冲区可以传递给构造函数。否则，会自动创建一个缓冲区。该缓冲区由 getBuffer 方法返回，并可以通过 setBuffer 方法设置。文本视图提供原生滚动支持，因此可以轻松添加到滚动窗口中（第 7.4 节）。

### 示例 9.10: gtkTextView 基本用法

构建文本视图的步骤如下：

```
view <- gtkTextView()
scrolled_window <- gtkScrolledWindow()
scrolled_window$add(view)
scrolled_window$setPolicy("automatic", "automatic")
##
window <- gtkWindow()
window['border-width'] <- 15
window$add(scrolled_window)
```

要设置缓冲区中的所有文本，需要访问底层缓冲区：

```
buffer <- view$getBuffer()
buffer$setText("Lorem ipsum dolor sit amet ...")
```

操作文本需要了解如何在缓冲区中引用位置（迭代器或标记）。例如，获取缓冲区内容可以按以下方式进行：

```
start <- buffer$getStartIter()$iter
end <- buffer$getEndIter()$iter
buffer$getText(start, end)
```

[1] "Lorem ipsum dolor sit amet ..."

### 添加文本

可以通过文本缓冲区的各种方法以编程方式添加文本。最基本的 setText 方法仅替换当前文本，如上例所示。insertAtCursor 方法会将文本添加到缓冲区中光标当前位置。其他方法将在后续章节中介绍。

### 属性

默认情况下，视图中的文本是可编辑的。可以通过 editable 属性禁用编辑。通常，我们随后将 cursor-visible 属性设置为 "FALSE"，以隐藏光标：

```
view['editable'] <- FALSE
view['cursor-visible'] <- FALSE
```

### 格式化

文本视图支持多种常规格式选项。自动换行通过 setWrapMode 启用，该方法接受 GtkWrapMode 的值：即 "none"、"char"、"word" 和 "word-char" 之一。整个缓冲区的对齐方式由 justification 属性控制，该属性接受 GtkJustification 的值：即 "left"、"right"、"center" 和 "fill"。全局值可以通过使用文本标记（参见第 9.7 节）对缓冲区的部分内容进行覆盖。左边距和右边距通过 left-margin 和 right-margin 属性进行调整。

### 字体

可以使用 modifyFont 方法为文本视图全局设置大小和字体。要为特定区域设置字体，请使用文本标记（参见第 9.7 节）。字体指定为 Pango 字体描述，可以通过 pangoFontDescriptionFromString 从字符串生成。这些字符串最多可包含三部分：第一部分是逗号分隔的字体系列列表，第二部分是空格分隔的样式选项列表，第三部分是如果包含单位 "px" 则为点或像素大小。典型值可能类似于 "serif, monospace bold italic condensed 16"。各种样式选项在 PangoStyle、PangoVariant、PangoWeight、PangoStretch 和 PangoGravity 中列举。PangoFontDescription 的帮助页面包含更多信息。

### 9.7 文本缓冲区

文本缓冲区属性包括用于存储文本的 text 以及用于指示视图中当前是否选中了文本的 has-selection。缓冲区还会跟踪是否已被修改。此信息可通过缓冲区的 getModified 方法获取，如果缓冲区已更改，则返回 TRUE。要清除此状态（例如，当缓冲区已保存到磁盘时），可以向 setModified 传递 FALSE。

为了对文本缓冲区做更多操作（例如检索选区或修改文本属性），我们需要熟悉在缓冲区中引用文本的两种机制：迭代器和标记。文本迭代器是指向文本区域的不透明、短暂指针，而文本标记指定了在缓冲区修改后仍然保持有效的位置。

### 迭代器

在 GTK+ 中，文本迭代器是指定缓冲区中位置的主要方式。如第 9.1 节所述，迭代器通常是短暂的，即当其源被修改时，它们会被使失效或按引用更新。

文本缓冲区的几个方法会返回标记缓冲区中位置的迭代器。迭代器作为包含两个组件的列表返回：iter（表示实际的 C 迭代器对象）和 retval（表示迭代器是否有效的逻辑值）。缓冲区的开头和结尾由 getStartIter 和 getEndIter 方法返回。这两个迭代器由 getBounds 方法一起在一个列表中返回。例如：

```
bounds <- buffer$getBounds()
bounds
```

```
$retval
NULL
```

```
$start
<pointer: 0x116458ec0>
attr(,"interfaces")
character(0)
attr(,"class")
[1] "GtkTextIter" "GBoxed"      "RGtkObject"
```

```
$end
<pointer: 0x116458ec0>
attr(,"interfaces")
character(0)
attr(,"class")
[1] "GtkTextIter" "GBoxed"      "RGtkObject"
```

当前选区由 getSelectionBounds 方法返回，结构相同的列表。如果没有选区，则 retval=FALSE。

我们还可以获取文档中特定位置的迭代器。getIterAtLine 方法将返回指向行开头的迭代器，该行由从 0 开始的行号指定。getIterAtLineOffset 方法有一个额外参数，用于指定给定行的偏移量。偏移量计算单个字符的数量，并跟踪文本编码 UTF-8 可能每个字符使用多个字节的事实。例如，我们可能请求第一行的第七个字符：

```
iter <- buffer$getIterAtLineOffset(0, 6)
iter$iter$getChar()   # unicode , not text
```

[1] 105

除了文本缓冲区外，文本视图还具有 getIterAtLocation 方法，用于返回指示缓冲区中最接近指定 x-y 坐标点的单词间空格的迭代器。

一旦获得迭代器，我们通常会进入一个循环，对迭代器位置的文本执行某些操作，并在每次迭代中更新迭代器。这需要获取迭代器所引用的文本。迭代器位置的字符由 getChar 返回。我们获取缓冲区中的第一个字符：

```
bounds$start$getChar()   # unicode
```

[1] 76

要获取两个文本迭代器之间的文本，请在左侧迭代器上调用 getText 方法，并将右侧迭代器作为参数传递：

```
bounds$start$getText(bounds$end)
```





## 9. RGtk2: 使用数据模型的小部件

```
[1] "Lorem ipsum dolor sit amet ..."
```

insert 方法将在指定迭代器处插入文本：

```
buffer$insert(bounds$start, "prefix")
```

delete 方法将删除两个迭代器之间的文本。一个重要的观察是，我们始终将实际迭代器（即列表的 iter 组件）传递给上述方法。传递原始列表将不起作用。

接下来，我们介绍用于更新迭代器的方法。我们可以将迭代器向前或向后移动，在特定类型的地标处停止。支持的地标包括字符（forwardChar、forwardChars、backwardChar 和 backwardChars）、单词（forwardWordEnd 和 backwardWordStart）以及句子（backwardSentenceStart 和 forwardSentenceEnd）。还有各种方法，例如 insideWord，用于确定迭代器的文本上下文。示例 9.11 展示了上述方法的一些用法，特别是这些方法如何更新迭代器而不是返回一个新迭代器。

### 示例 9.11：查找用户单击的单词

此示例展示了如何找到与鼠标单击对应的迭代器。在回调中，我们获取鼠标按钮按下事件的 X 和 Y 坐标，找到相应的迭代器，并检索周围的单词：

```
gSignalConnect(view, "button-press-event",
 f=function(view, event, ...) {
 start <- view$getIterAtLocation(event$getX(),
 event$getY())$iter
 end <- start$copy()
 start$backwardWordStart()
 end$forwardWordEnd()
 val <- start$getText(end)
 print(val)
 return(FALSE) # call next handler
 })
```

### 标记

文本标记跟踪文档中相对于其他文本的位置，并在缓冲区修改后保留。我们可以将标记视为夹在两个字符之间的不可见对象。一个示例是文本光标，其位置由标记表示。

标记按名称标识。我们检索名为 "insert" 的光标标记：

```
insert <- buffer$getMark("insert")
```

要访问标记处的文本，我们需要相应的迭代器：

```
insert_iter <- buffer$getIterAtMark(insert)$iter
bounds_start$getText(insert_iter)
```

```
[1] "Lorem ipsum dolor sit amet ..."
```

标记具有 "left" 或 "right" 的重力，默认为 "right"。如果在具有右重力的标记处插入文本，则标记会移动到插入末尾。具有左重力的标记不会移动。如果将其与文本光标的行为联系起来，这很直观，文本光标具有右重力。出于显而易见的原因，当用户通过键入插入文本时，光标始终会前进。我们以编程方式演示这一点：

```
insert_iter$getOffset()
```

```
[1] 36
```

```
buffer$insert(insert_iter, "at insertion point")
buffer$getIterAtMark(insert)$iter$getOffset()
```

```
[1] 54
```

自定义标记使用其名称、重力和位置创建。我们为文档开头创建一个：

```
mark <- buffer$createMark(mark.name = "start",
                      where = buffer$getStartIter()$iter,
                      left.gravity = TRUE)
```

如果将 left.gravity 设置为 "TRUE"，则在插入文本时迭代器不会移动。

### 标签

标签是放置在文本缓冲区特定区域上的注释。要创建标签，我们调用 createTag 方法，该方法为要应用于文本的每个属性接受一个参数。在这里，我们创建三个标签：一个用于粗体文本，一个用于斜体文本，一个用于大号文本：

```
tag_bold <- buffer$createTag(tag.name="bold",
         weight=PangoWeight["bold"])
tag_emph <- buffer$createTag(tag.name="emph",
         style=PangoStyle["italic"])
tag_large <- buffer$createTag(tag.name="large",
         font="Serif normal 18")
```

接下来，我们将标签与一个或多个文本区域关联：

```
iter <- buffer$getBounds()
buffer$applyTag(tag_bold, iter$start, iter$end) # iters update
buffer$applyTagByName("emph", iter$start, iter$end)
```

### 选择和剪贴板

选择由文本缓冲区定义为 "insert" 和 "selection_bound" 标记之间的区域。虽然我们可以直接移动标记，但调用 selectRange 更高效且更方便。在这里，我们选择第一个单词：

```
start_iter <- buffer$getStartIter()$iter
end_iter <- start_iter$copy(); end_iter$forwardWordEnd()
buffer$selectRange(start_iter, end_iter)
```

GtkTextBuffer 提供了一些用于与剪贴板交互的便捷方法：copyClipboard、cutClipboard 和 pasteClipboard。要使用这些方法，我们首先需要一个剪贴板对象：

```
clipboard <- gtkClipboardGet()
```

然后，例如，我们可以复制所选文本（第一个单词）并将其粘贴到末尾：

```
buffer$copyClipboard(clipboard)
buffer$pasteClipboard(clipboard,
override.location = buffer$getEndIter()$iter,
default.editable = TRUE)
```

default.editable 参数指示粘贴的文本应可编辑。如果我们将 NULL 传递给 override.location 参数，插入将发生在光标处。

### 插入非文本项目

如果需要，我们可以将图像和/或小部件插入文本缓冲区。insertPixbuf 方法将插入一个 GdkPixbuf 对象。缓冲区会将图像计为一个字符，尽管 getText 显然不会返回图像。

任意子小部件（如按钮）也可以插入。首先，我们必须使用 createChildAnchor 在文本缓冲区中创建一个锚点：

```
anchor <- buffer$createChildAnchor(buffer$getEndIter()$iter)
```

要添加小部件，我们调用 textview 方法 addChildAtAnchor：

```
button <- gtkButton("click me")
view$addChildAtAnchor(button, anchor)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_211_0.png)

图 9.7：使用 gtkTextView 小部件实现的基本 R 终端。

### 示例 9.12：一个简单的命令行界面

此示例展示了如何使用 textview 小部件创建一个简单的命令行界面（图 9.7）。虽然很少有统计应用程序会包含命令行小部件，但该示例很熟悉，并展示了该小部件的几个不同但有用的方面。

我们首先定义 textview 小部件并检索其缓冲区。然后我们为缓冲区指定等宽字体：

```
view <- gtkTextView()
buffer <- view$getBuffer()
font <- pangoFontDescriptionFromString("Monospace")
view$modifyFont(font) # widget wide
```

我们将使用几个格式标签，如下定义。我们不需要将标签对象作为工作区中的变量，因为我们稍后将按名称引用它们。

```
buffer$createTag(tag.name = "cmdInput")
buffer$createTag(tag.name = "cmdOutput",
weight = PangoWeight["bold"])
buffer$createTag(tag.name = "cmdError",
weight = PangoStyle["italic"], foreground = "red")
buffer$createTag(tag.name = "uneditable", editable = FALSE)
```

我们定义一个标记来指示新输入命令的开始；另一个标记跟踪缓冲区的末尾。

```
start_cmd <- buffer$createMark("start_cmd",
buffer$getStartIter()$iter,
left.gravity = TRUE)
bufferEnd <- buffer$createMark("bufferEnd",
buffer$getEndIter()$iter)
```

需要两种类型的提示：一种用于输入新命令，另一种用于续行。此函数根据其参数添加其中一种：

```
add_prompt <- function(obj, prompt = c("prompt", "continue"),
                       set_mark = TRUE)
{
  prompt <- match.arg(prompt)
  prompt <- getOption(prompt)
  end_iter <- obj$getEndIter()
  obj$insert(end_iter$iter, prompt)
  if(set_mark)
  {
    obj$moveMarkByName("start_cmd", end_iter$iter)
    obj$applyTagByName("uneditable", obj$getStartIter()$iter,
                       end_iter$iter)
  }
}
add_prompt(buffer) ## place an initial prompt
```

此辅助方法将命令的输出写入文本缓冲区：

```
add_output <- function(obj, output, tag_name = "cmdOutput") {
  end_iter <- obj$getEndIter()
  if(length(output) > 0)
  {
    apply(output, function(i) {
      obj$insertWithTagsByName(end_iter$iter, i, tag_name)
      obj$insert(end_iter$iter, "\n", len=-1)
    })
  }
}
```

我们没有安排截断大输出，但这将是一个不错的补充。通过传入标签名称，我们可以指定这是正常输出还是错误消息。

下一个函数使用 start_cmd 标记和缓冲区末尾来提取当前命令。"regex" 用于解析多行命令。

```
find_cmd <- function(obj) {
  end_iter <- obj$getEndIter()
  start_iter <- obj$getIterAtMark(start_cmd)
  cmd <- obj$getText(start_iter$iter, end_iter$iter, TRUE)
  regex <- paste("\n", getOption("continue"), "] ", sep = "")
  cmd <- unlist(strsplit(cmd, regex))
  cmd
}
```

以下函数获取当前命令并使用 evaluate 包对其进行求值。它使用一个技巧（涉及 grep！）来区分不完整的命令和真正的语法错误。

```
require(evaluate)
eval_cmd <- function(view, cmd) {
  buffer <- view$getBuffer()
  out <- try(evaluate::evaluate(cmd, .GlobalEnv),
```





silent = TRUE)

if(inherits(out, "try-error")) {
  ## parse error
  add_output(buffer, out, "cmdError")
} else if(inherits(out[[2]], "error")) {
  if(grepl("^end, out[[2]]))) { # a hack here
    add_prompt(buffer, "continue", set_mark = FALSE)
    return()
  } else {
    add_output(buffer, out[[2]]$message, "cmdError")
  }
} else {
  add_output(buffer, out[[2]], "cmdOutput")
}
add_prompt(buffer, "prompt", set_mark = TRUE)
}

我们安排在下次按下回车键时调用 `eval_cmd` 命令。其他按键绑定也可能值得关注，例如用于制表符补全的绑定。

```
gSignalConnect(view, "key-release-event",
  f=function(view, event) {
    buffer <- view$getBuffer()
    keyval <- event$getKeyval()
    if(keyval == GDK_Return) {
      cmd <- find_cmd(buffer)
      if(length(cmd) & nchar(cmd) > 0)
        eval_cmd(view, cmd)
    }
  })
```

最后，我们将 `moveViewport` 连接到文本缓冲区的 `changed` 信号，以便在缓冲区内容被修改时，视图始终滚动到底部：

```
scroll_viewport <- function(view, ...) {
  view$scrollToMark(bufferEnd, within.margin = 0)
  return(FALSE)
}
gSignalConnect(buffer, "changed", scroll_viewport, data=view,
  after = TRUE, user.data.first = TRUE)
```

在传统的 WIMP 风格 GUI 中，用户通过从菜单中选择项目来执行命令。在 GUI 术语中，这样的命令称为动作。GUI 可能提供多个命令来执行特定动作。菜单栏和工具栏是组织应用程序级动作的两种最常见的小部件。应用程序还需要以不显眼的方式报告其状态。因此，典型的应用程序窗口从上到下包含菜单栏、工具栏、一个大型应用程序特定区域和状态栏。在本章中，我们将介绍动作、菜单、工具栏和状态栏，并最后解释 GTK+ 中用于在大型应用程序中方便地定义和管理动作及其关联小部件的机制。

### 10.1 动作

GTK+ 使用 `GtkAction` 类表示动作。`GtkAction` 可以由 `GtkMenuBar` 或 `GtkToolbar` 中的按钮等小部件代理。`gtkAction` 函数是构造函数：

```
action <- gtkAction(name = "ok", label = "_Ok",
tooltip = "An OK button", stock.id = "gtk-ok")
```

构造函数接受参数 `name`（用于以编程方式引用动作）、`label`（显示文本）、`tooltip` 和 `stock.id`（标识库存图标）。与动作关联的命令通过连接到 `activate` 信号的回调来实现：

```
gSignalConnect(action, "activate",
f = function(action, data) {
print(action$getName())
})
```

动作扮演描述命令的数据模型的角色，而实现 `GtkActivatable` 接口的小部件是视图和

![](img/b954c997605e3b9e63bd4fa3699aae4a_215_0.png)

图 10.1：显示菜单栏、工具栏和信息栏的应用程序窗口模型。

控制器。所有按钮、菜单项和工具项都实现 `GtkActivatable`，因此可以充当动作代理。动作通过方法 `setRelatedAction` 连接到小部件：

```
button <- gtkButton()
button$setRelatedAction(action)
```

代理小部件的某些方面通过动作进行协调。这些包括灵敏度和可见性，分别对应 `sensitive` 和 `visible` 属性。默认情况下，诸如 `label` 和 `stock-id` 等美学属性也会被继承。

通常，应用程序中的命令有自然的分组。协调整个动作组的灵敏度和可见性可能很方便。`GtkActionGroup` 表示一组动作。按照惯例，键盘加速器按组织织，动作的加速器通常在插入时指定：

```
group <- gtkActionGroup()
group$addActionsWithAccel(action, "<control>0")
```

除了已介绍的属性外，动作可能有一个用于在工具栏中显示的较短标签（`short_label`），以及关于何时显示其标签（`is_important`）和图像（`always_show_image`）的提示。

有一种特殊的动作具有切换状态：`GtkToggleAction`。`active` 属性表示切换。进一步的扩展是 `GtkRadioAction`，其中切换状态通过 `group` 属性在一组单选动作之间共享。代理小部件分别使用类似复选框和单选按钮的控件来表示切换动作和单选动作。这里，我们为全屏模式创建一个切换动作：

```
full_screen_act <-
  gtkToggleAction("fullscreen", "Full screen",
       "Toggle full screen",
       stock.id = "gtk-fullscreen")
gSignalConnect(full_screen_act, "toggled", function(action) {
  if(full_screen_action['active'])
    window$fullscreen()
  else
    window$unfullscreen()
})
```

我们连接到 `toggled` 信号以响应动作状态的变化。

### 10.2 菜单

菜单是一个紧凑的、按层级组织的按钮集合，每个按钮都可以代理一个动作列表。列出窗口级动作的菜单通常包含在窗口或屏幕顶部的菜单栏中。针对特定 GUI 元素的选项菜单可能在用户与元素交互时“弹出”，例如单击鼠标右键。菜单栏和弹出菜单可以通过分别追加每个菜单项和子菜单来构建，如下所示。对于包含多个项目的菜单，我们建议采用第 10.5 节中描述的策略。

### 菜单栏

我们将首先演示菜单栏，弹出菜单留到后面。图 10.1 显示了一个实现。第一步是构建菜单栏本身：

```
menubar <- gtkMenuBar()
```

菜单栏是一种称为菜单壳的特殊容器。`GtkMenuShell` 的实例包含一个或多个菜单项。`GtkMenuItem` 是 `GtkActivatable` 的实现，因此每个菜单项都可以代理一个动作。通常，菜单栏由另一种菜单壳的多个实例组成：菜单。这里，我们为我们的“文件”菜单创建一个菜单对象：

```
file_menu <- gtkMenu()
```

由于菜单本身不是菜单项，我们首先必须将菜单嵌入到一个菜单项中，该菜单项带有菜单标题：

```
file_item <- gtkMenuItemNewWithMnemonic(label = "_File")
file_item$setSubmenu(file_menu)
```

标签中的下划线表示用于使用键盘导航菜单时关联的助记符键。最后，我们将包含文件项的项目追加到菜单栏：

```
menubar$append(file_item)
```

除了 `append`，还可以将菜单项前置和插入到菜单壳中。与任何容器一样，我们可以删除子菜单项，但惯例是通过 `sensitive` 属性使项目禁用，当它当前不相关时。

接下来，我们用执行某些命令的菜单项填充我们的文件菜单。例如，我们可能需要一个打开项：

```
open_item <- gtkMenuItemNewWithMnemonic("_Open")
```

该项没有关联的 `GtkAction`，因此我们需要直接实现其 `activate` 信号：

```
gSignalConnect(open_item, "activate", function(item) {
  file.show(file.choose())
})
```

该项现在可以添加到文件菜单中：

```
file_menu$append(open_item)
```

但是，建议我们创建代理动作的菜单项。这将有助于以后添加等效的工具栏项。我们以“保存”动作为例：

```
save_action <-
  gtkAction("save", "Save", "Save object", "gtk-save")
```

然后从动作生成相应的菜单项并将其添加到文件菜单：

```
save_item <- save_action$createMenuItem()
file_menu$append(save_item)
```

组织菜单项的一种简单方法，除了将其分组到菜单中之外，是在项目的逻辑组之间插入分隔符。这里，我们插入一个呈现为线条的分隔符项，以将打开和保存命令与菜单的其余部分分组：

```
file_menu$append(gtkSeparatorMenuItem())
```

还支持切换菜单项，即复选框旁边的标签。切换动作会隐式创建一个：

```
auto_save_action <- gtkToggleAction("autosave", "Autosave",
                                     "Enable autosave")
auto_save_item <- auto_save_action$createMenuItem()
file_menu$append(auto_save_item)





最后，我们将菜单栏添加到窗口顶部：

```
main_window <- gtkWindow()
vbox <- gtkVBox()
main_window$add(vbox)
vbox$packStart(menubar, FALSE, FALSE)
```

## 弹出式菜单

### 示例 10.1：弹出式菜单

为了说明弹出式菜单，我们构建一个并在鼠标单击时显示它。我们从一个 gtkMenu 实例开始，向其中添加一些项目：

```
popup <- gtkMenu()          # top level
popup$append(gtkMenuItem("cut"))
popup$append(gtkMenuItem("copy"))
popup$append(gtkSeparatorMenuItem())
popup$append(gtkMenuItem("paste"))
```

假设我们有一个按钮，当使用第三个（右）鼠标按钮单击时会弹出菜单：

```
button <- gtkButton("Click me with right mouse button")
window <- gtkWindow(); window$setTitle("Popup menu example")
window$add(button)
```

通过在按钮的 button-press-event 信号上调用 gtkMenuPopup 来显示此菜单：

```
gSignalConnect(button, "button-press-event",
               f = function(button, event, menu) {
                 if (event$getButton() == 3 ||
                     (event$getButton() == 1 && # a mac
                      event$getState() == GdkModifierType['control-mask']))
                 gtkMenuPopup(menu,
                              button = event$getButton(),
                              activate.time = event$getTime())
                 return(FALSE)
               }, data = popup)
```

gtkMenuPopup 函数使用菜单、一些用于放置的可选参数以及描述事件的一些值（鼠标按钮和时间）来调用。事件值可以从回调的第二个参数（一个 GdkEvent）中检索。

上面的代码会弹出一个菜单，但直到我们将回调绑定到每个项目的 activate 信号上，选择菜单项时才不会发生任何事情。下面我们提供一个示例桩：

```
sapply(popup$getChildren(), function(child) {
  if(!inherits(child, "GtkSeparatorMenuItem")) # skip these
    gSignalConnect(child, "activate",
                   f = function(child, data) message("replace me"))
})
```

我们遍历子项，避开分隔符。

### 10.3 工具栏

工具栏与菜单栏类似，都是可激活项目的容器，但工具栏不是层级结构。此外，它们的项目通常在应用程序生命周期内始终可见，而非在用户交互时才显示。因此，工具栏不适合存储大量项目，只适合存储最常激活的那些项目。

我们首先构建一个 GtkToolbar 实例：

```
toolbar <- gtkToolbar()
```

与菜单栏类似，工具栏是工具项的容器。从技术上讲，GtkToolItem 实例可以包含任何类型的小部件，但工具栏通常使用按钮表示操作。GtkToolButton 小部件实现了这种常见情况。这里，我们创建一个用于打开文件的工具按钮：

```
open_button <- GtkToolButton(stock.id = "gtk-open")
```

工具按钮有许多属性，包括标签和几个用于图标的属性。上面，我们指定了一个存储标识符，它具有预定义的翻译标签和特定于主题的图标。与任何其他容器一样，可以使用 add 方法将按钮添加到工具栏：

```
toolbar$add(open_button)
```

这将打开按钮追加到工具栏末尾。要插入到特定位置，我们将调用 insert 方法。

通常，任何带有工具栏的应用程序也有菜单栏，在这种情况下，许多操作在两个容器之间共享。因此，通常直接从相应的操作构建工具按钮是有益的：

```
save_button <- save_action$createToolItem()
toolbar$add(save_button)
```

工具按钮是从上一节的 saveAction 对象创建的。与菜单一样，相关按钮可以使用分隔符分组：

```
toolbar$add(gtkSeparatorToolItem())
```

任何切换操作都将创建一个切换工具按钮作为其代理：

```
full_screen_button <- full_screen_act$createToolItem()
toolbar$add(full_screen_button)
```

GtkToggleToolButton 嵌入了一个 GtkToggleButton，当其 active 属性为 TRUE 时会被按下。

如上所述，与菜单不同，工具栏通常在应用程序运行期间始终可见。这是可取的，因为工具栏中的操作是最常执行的操作之一。但是，必须注意节省屏幕空间。工具栏样式控制工具项是显示图标、文本还是两者都显示。可能的设置在 GtkToolbarStyle 枚举中。默认值由全局 GTK+ 样式（主题）指定。这里，我们覆盖默认值以仅显示图像：

```
toolbar$setStyle("icon")
```

对于打开和保存等规范操作，图标通常就足够了。但是，某些操作可能需要文本说明。操作上的 is-important 属性将请求在特定工具项中显示标签，除图标之外：

```
full_screen_act["is-important"] <- TRUE
```

通常，工具项紧密排列在工具栏左侧。有时，需要更复杂的布局。例如，我们可能希望将帮助项放在右侧。我们可以通过一个与其兄弟项扩展的不可见项来实现这一点：

```
expander <- gtkSeparatorToolItem()
expander["draw"] <- FALSE
toolbar$add(expander)
toolbar$childSet(expander, expand = TRUE)
```

这个虚拟项是一个分隔符，其 draw 属性设置为 FALSE，expand 子属性设置为 TRUE。现在我们可以添加帮助项：

```
help_action <- gtkAction("help", "Help", "Get help", "gtk-help")
toolbar$add(help_action$createToolItem())
```

现在我们的责任是将工具栏放在窗口顶部，位于上一节创建的菜单下方：

```
vbox$packStart(toolbar, FALSE, FALSE)
```

### 示例 10.2：颜色菜单工具按钮

工具栏中的空间有限，有时有几个操作仅在单个参数上有所不同。一个很好的例子是许多文字处理器中找到的颜色工具按钮。为调色板中的每种颜色包含一个按钮会消耗过多空间。一种常见的做法是在按钮旁边嵌入一个下拉菜单，类似于组合框，用于指定颜色，或者更一般地说，任何离散参数。

我们演示如何构建一个颜色选择工具按钮。我们的菜单将列出 R 调色板中的颜色。关联的按钮是 GtkColorButton。当用户单击按钮时，会出现一个更复杂的颜色选择对话框，允许完全自定义。

```r
gdk_color <- gdkColorParse(palette()[1])$color
color_button <- gtkColorButton(gdk_color)
```

gtkColorButton 构造函数要求将初始颜色指定为 GdkColor，我们从 R 颜色名称解析它。

下一步是构建菜单。每个菜单项将在颜色名称旁边显示一个填充颜色的 20x20 矩形：

```r
colorMenuItem <- function(color) {
  drawing_area <- gtkDrawingArea()
  drawing_area$setSizeRequest(20, 20)
  drawing_area$modifyBg("normal", color)
  image_item <- gtkImageMenuItem(color)
  image_item$SetImage(drawing_area)
  image_item
}
color_items <- sapply(palette(), colorMenuItem)
for (item in color_items)
  color_menu$append(item)
```

一个重要的认识是，GtkImageMenuItem 中的图像可以是任何 presumably 绘制图标的小部件；它不必是实际的 GtkImage。在此示例中，我们使用一个背景设置为颜色的绘图区域。当选择一个项时，其颜色将设置到颜色按钮上：

```r
colorMenuItemActivated <- function(item) {
  color <- gdkColorParse(item$getLabel())$color
  color_button$setColor(color)
}
sapply(color_items, gSignalConnect, "activate",
       colorMenuItemActivated)
```

最后，我们将颜色按钮和菜单放在一起在菜单工具按钮中：

```r
menu_button <- gtkToolButton(color_button, "Color")
menu_button$setMenu(color_menu)
toolbar$add(menu_button)
```

有些应用程序可能提供大量操作，其中没有明显的操作子集比其他操作更常被执行。





其余部分。在静态工具栏中为每个操作放置一个工具项目是不切实际的。GTK+ 提供了一个工具调色板小部件，作为一种解决方案，它将多行工具栏的配置留给用户。工具项目被组织成可折叠的组，并且分组可以通过拖放进行自定义。

GtkToolPalette 是 GtkToolItemGroup 小部件的容器，每个小部件都是工具项目的容器并实现 GtkToolShell，类似于 GtkToolbar。我们首先通过创建两组工具项目来开始我们的简短示例：

```r
file_group <- gtkToolItemGroup("File")
file_group$add(gtkToolButton(stock.id = "gtk-open"))
file_group$add(save_action$createToolItem())
help_group <- gtkToolItemGroup("Help")
help_group$add(help_action$createToolItem())
```

然后将这些组添加到 GtkToolPalette 的实例中：

```r
palette <- gtkToolPalette()
palette$add(file_group)
palette$add(help_group)
```

最后，我们可以以编程方式折叠一个组：

```r
help_group$setCollapsed(TRUE)
```

### 10.4 状态报告

### 状态栏

在 GTK+ 中，状态栏通过 gtkStatusbar 函数构建。状态栏必须放置在顶级窗口的底部。状态栏保存各种消息堆栈以供显示。堆栈和消息与上下文 ID 相关联，该 ID 表示消息源。需要将每个上下文 ID 与字符串描述进行注册。可见性取决于全局堆栈的顺序，而上下文 ID 允许状态栏为应用程序的每个部分维护单独的消息堆栈，而无需担心组件之间的干扰。

要显示消息，我们通过 push 方法将其推入全局堆栈顶部以及上下文堆栈，该方法要求 context.id 为整数值并附带一条消息。要从上下文堆栈中弹出一条消息，请将上下文 ID 传递给 pop 方法。如果该消息位于全局堆栈顶部，则下一条消息将变为可见。

下面，我们创建一个状态栏，为 I/O 相关消息注册一个上下文，显示消息，然后弹出它以恢复原始状态：

```r
statusbar <- gtkStatusbar()
io_id <- statusbar$getContextID("I/O")
statusbar$push(io_id, "Incomplete final line")
# ...
statusbar$pop(io_id)
```

### 信息栏

信息栏的用途与消息对话框类似，但旨在更不显眼。通常，信息栏从窗口底部弹起，显示一条消息，可能带有响应按钮。然后在几秒钟后逐渐消失。焦点不受影响，用户也不会被打断。GTK+ 提供了 GtkInfoBar 类用于此目的。用法与对话框类似：我们将小部件放入内容区域并监听响应信号。

我们创建信息栏：

```r
info_bar <- gtkInfoBar(show=FALSE)
info_bar$setNoShowAll(TRUE)
```

我们调用 setNoShowAll 以防止在父级上调用 showAll 时显示小部件。通常，信息栏在有消息之前不会显示。

我们将通过添加带有文本的简单标签并指定消息类型为 warning（来自 GtkMessageType）来发出警告消息：

```r
label <- gtkLabel("Warning, Warning ...")
info_bar$setMessageType("warning")
info_bar$getContentArea()$add(label)
```

可以按如下方式添加一个按钮以允许用户隐藏栏：

```r
info_bar$addButton(button.text = "gtk-ok",
response.id = GtkResponseType["ok"])
```

这与对话框 API 类似：“Ok”按钮的外观由股票 ID gtk-ok 定义，当按钮被单击时，响应 ID 将传递给响应信号。我们的处理程序只是关闭栏：

```r
gSignalConnect(info_bar, "response",
function(info_bar, resp.id) info_bar$hide())
```

最后，我们将信息栏添加到主窗口并显示它：

```r
vbox$packStart(info_bar, expand = FALSE)
info_bar$show()
```

### 10.5 管理复杂用户界面

复杂应用程序实现大量操作并在多种不同模式下运行。在给定模式下，仅适用一部分操作。例如，文字处理器可能具有编辑模式和打印预览模式。GTK+ 提供了一个用户界面管理器 GtkUIManager，用于管理跨多种用户界面模式的工具栏和菜单栏布局。我们通过一个示例来说明。

使用 GTK+ UI 管理器所需的步骤如下：

- 1. 构建 UI 管理器，
- 2. 在 XML 中指定菜单栏和工具栏的布局，
- 3. 在组中定义操作，
- 4. 将操作组连接到 UI 管理器，
- 5. 为键盘快捷键设置加速器组，最后
- 6. 显示小部件。

### 示例 10.3：UI 管理器示例

在本示例中，我们展示如何使用 UI 管理器为数据帧编辑器创建菜单和工具栏，类似于 data.entry 函数在某些平台上生成的功能，但功能更加增强。

我们的菜单栏和工具栏布局根据 UI 管理器框架指定的架构以 XML 表示。XML 可以存储在文件或 R 字符向量中。可以从本示例中快速掌握文件的结构：

```r
ui.xml <- readLines(out <- textConnection('')
<ui>
<menubar name="menubar">
<menu name="FileMenu" action="File">
<menuitem action="Save"/>
<menuitem action="SaveAs" />
<menu name="Export" action="Export">
<menuitem action="ExportToCSV" />
<menuitem action="ExportToSaveFile" />
</menu>
</menu>
<separator />
<menuitem name="FileQuit" action="CloseWindow" />
</menu>
<menu action="Edit">
<menuitem name="EditUndo" action="Undo" />
<menuitem name="EditRedo" action="Redo" />
<menuitem action="ChangeColumnName" />
</menu>
<menu action="Tools">
<menuitem action="Filter" />
<menuitem action="Sort" />
</menu>
</menubar>
<toolbar name="toolbar">
<toolitem action="Save"/>
<toolitem action="SaveAs"/>
<separator />
<toolitem action="CloseWindow"/>
</toolbar>
</ui>'), warn=FALSE)
close(out)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_225_0.png)

图 10.2：使用 GtkUIManager 实例指定菜单和工具栏的可编辑数据帧实例。本示例实现了命令模式以提供简单的撤销和重做功能。

我们使用缩进来显示菜单的嵌套。对于菜单，我们看到了菜单栏、菜单和菜单项的使用。菜单和菜单项都有相关联的操作，可以提供回调。

如果 uimanager 是我们的 GtkUIManager 实例，则可以通过以下命令添加它：

```r
id <- uimanager$addUiFromString(ui.xml)
```

或者，我们可以从文件加载代码。返回值是一个 ID，可用于取消合并 UI 的这一部分。合并和取消合并 UI 部分的能力是使用此框架的主要吸引力之一，尽管我们在此不加以说明。

要定义操作，我们可以使用列表。每个项目包含六个信息：一个名称（我们在 fun 中使用它来调用适当的方法）、一个 stock-id、一个标签、一个键盘加速器、一个工具提示，最后是调用操作时的回调。此列表定义了文件菜单：

```r
file_list <-
  list(#-- name, ID, label, accelerator, tooltip, callback
       list("File", NULL, "File", NULL, NULL, NULL),
       list("Save", "gtk-save", "Save", "<ctrl>S",
            "Save data to variable", fun),
       list("SaveAs", "gtk-save", "Save as ...", NULL,
            "Save data to variable", fun),
       list("Export", NULL, "Export", NULL, NULL, NULL),
       list("ExportToCSV", "gtk-export", "Export to CSV",
            NULL, "Save data to CSV file", fun),
       list("ExportToSaveFile", "gtk-export",
            "Export to save file", NULL,
            "Save data to save() file", fun),
       list("CloseWindow", "gtk-close", "Close window",
            "<ctrl>W", "Close current window", fun)
       )
```

我们可以将这些项目添加到操作组中，如下所示：

```r
action_group <- gtkActionGroup("FileGroup")
action_group$addActions(file_list)
```

然后我们可以将操作组插入到 UI 管理器中：

```r
uimanager$insertActionGroup(action_group, 0)
```

位置（0）用于确定当有多个同名操作时将调用哪个操作。

我们现在将 UI 管理器控件放入 GUI。uimanager 实例创建可以通过其 getWidget 方法检索的小部件。以下代码使用此方法来勾勒 GUI 的布局：

```r
window <- gtkWindow(show = FALSE)
vbox <- gtkVBox()
window$add(vbox)
menubar <- uimanager$getWidget("/menubar")
vbox$packStart(menubar, FALSE)
toolbar <- uimanager$getWidget("/toolbar")
vbox$packStart(toolbar, FALSE)
```



## ...

菜单栏和工具栏小部件通过其路径来引用，该路径来自 XML 描述中指定的名称，用 "/" 分隔。因此，在上面的定义中，以下行定义了路径 "/menubar"，其中 <ui> 始终是根元素，并且可以从路径中省略：

```
<ui>
<menubar name="menubar">
...
</ui>
```

最后，要将 UI 管理器连接到窗口，我们添加键盘加速器组：

```
window$addAccelGroup(uimanager$getAccelGroup())
```

图 10.2 展示了完成应用程序的示意图。完整细节见我们随附包 ProgGUIinR 中的代码。

**命令模式** 现在，我们讨论如何实现命令模式，为我们的编辑提供简单的撤销和重做功能。根据 *Head First 设计模式*[7]，命令模式用于将请求（方法调用）封装为对象。一个基本命令对象只有一个方法，execute。所需的任何参数都作为属性存储在对象中。命令模式除了撤销和重做栈之外，还有 GUI 相关的应用，包括动作对象（即由 `GtkUIManager` 管理的 `GtkAction` 实例）。

对于我们的撤销/重做栈实现，我们使用带有字段的引用类：

```
Command <- setRefClass("Command",
 fields = list(
 receiver="ANY",
 meth="character",
 params="list",
 old_params="list"
 ))
```

receiver 属性存储方法调用中引用的对象。对于简单的函数调用，这可能是函数所在的环境。`meth` 属性是方法名，`params` 是参数列表。有了这些，我们定义主要方法：

```
Command$methods(
 initialize = function(receiver, meth, ...) {
 .params <- list(...)
 initFields(receiver = receiver, meth = meth,
            params = .params, old_params = .params)
 callSuper()
 },
 execute = function(params) {
     do.call(call_meth(receiver), params)
 })
```

注意，我们将参数传递给 execute 方法，而不是使用属性 params 中的参数。这使我们能够以类似的方式实现 do 和 undo 方法：

```
Command$methods(
    do = function() {
        out <- execute(params)
        old_params$value <- out
    },
    undo = function() execute(old_params)
)
```

这假设所执行的方法可以返回一个可用于反转调用的值。如果方法调用不那么容易反转，我们只需对 Command 进行子类化并提供一个新的 undo 方法。

一个简单的示例可能是：

```
x <- 1
set_x <- function(value) {
    old <- x
    x <<- value
    old
}
cmd <- Command$new(.GlobalEnv, "set_x", value = 2)
cmd$do(); x
```

```
[1] 2
```

```
cmd$undo();
```

```
x
```

```
[1] 1
```

在我们的示例中，我们创建一个命令栈来跟踪已完成的操作。这个栈有 add、undo 和 redo 方法，每个方法分别调用栈中相应命令的 do 或 undo 方法。

我们添加到栈中的第一个命令是设置数据框的列名：

```
cmd <- Command$new(df_model, "set_col_name", j=j, value=value)
command_stack$add(cmd)
```

为了解释，df_model 是一个尚未定义的引用类的实例，该类定义了正在编辑的数据框的数据模型，j 和 value 是在创建命令之前由一个对话框确定的。重点是，df_model 对象的方法调用连同所需的参数（列号和新名称）一起被封装，然后添加到命令栈中。add 方法调用命令的 do 方法以调用名称的更改。

数据框模型（在我们的引用类 DFModel 中定义）是围绕持有数据的 RGtkDataFrame 对象的包装器。上面的方法调用由以下内容实现：

```
DFModel$methods(
  get_col_name = function(j) varnames[j,1],
  get_col_names = function() varnames[,1],
  set_col_name = function(j, value) {
    "Set name, return old"
    old_col_name <- get_col_name(j)
    varnames[j,1] <- value
    old_col_name
  }
)
```

我们返回旧值，因为这是命令的 do 方法实现所要求的。RGtkDataFrame 的实例存储变量（列）名称，因此使用双索引。这使我们可以通过模型上的 row-changed 信号监听更改。更多细节见随附包。

## 扩展 GObject 类

GTK+ 及其几个依赖项（著名的例外是 Cairo）基于 GObject 库进行 C 语言的面向对象编程。GObject 形成了许多其他开源项目的基础，包括 GNOME 和 XFCE 桌面以及 GStreamer 多媒体框架。

鉴于 GTK+ API 中信号的广泛使用，在开发典型 GUI 时，很少需要扩展小部件类。然而，通常将小部件的行为封装在正式类中是良好的做法。虽然 R 中有几种这样的形式主义，但 Rgtk2 提供了一种与 GTK+ 其余部分一致的形式主义。它与 GObject 的部分进行交互，并允许 R 程序员在 R 中创建新的 GObject 类。子类可以覆盖从父类继承的某些方法，并定义新的方法、属性和信号。如果方法由 C 类声明，只有当它是所谓的虚方法时才能被覆盖，并且没有文档说明哪些方法是虚方法。有一种松散的约定，即每个信号都有一个对应的虚方法。终极资源是 C 头文件。方法覆盖中的错误很容易导致 R 崩溃，因此使用此功能需要程序员有一定的投入。任何由 R 类声明的方法都可以由 R 子类覆盖。

我们的示例将是一个 GUI，它显示散点图以及一个用于调整点 alpha 级别的滑块（图 11.1）。通常，滑块以线性方式工作。当点数量达到数万或更多时，更改 alpha 级别直到接近其下限才会有强烈的视觉效果。我们希望在 alpha 刻度的下半部分获得更大的控制，而不限制滑块的范围。为了实现这一点，我们需要从滑块值到图表 alpha 的非线性转换，并在滑块标签上反映该转换。一个解决方案是连接到 format-value 信号以覆盖标签中的文本。我们提出了一种替代方案，涉及扩展 GtkHScale 并覆盖其 format_value 虚方法。

![](img/b954c997605e3b9e63bd4fa3699aae4a_231_0.png)

图 11.1：使用自定义滑块以非线性方式调整 alpha 级别的界面。

类通过调用 gClass 定义，向其传递类名、父类名以及若干定义类属性、信号和方法的列表参数。为了整洁，所有内容都定义为 gClass 调用的一部分：

```
tform_scale_type <-
  gClass("RTransformedHScale", "GtkHScale",
         .props = list(
           gParamSpec(type = "R", name = "expr", nick = "e",
                      blurb = "Transformation of scale value",
                      default.value = expression(x))
         ),
GtkScale = list(
  format_value = function(self, x)
    as.character(self$transformValue(x))
  ),
.public = list(
  getExpr = function(self) self[["expr"]],
  getTransformedValue = function(self)
    self$transformedValue(self$value)
  ),
.private = list(
  transformValue = function(self, x)
    eval(self$expr, list(x = x))
)
)
```

RTransformedHScale 的类定义以一个属性开始，用于将滑块值转换为 alpha 级别的 R 表达式。属性由 GParamSpec 结构定义，该结构指定名称、昵称、描述性 blurb、值类型和其他选项。有针对特定类型的 GParamSpec 子类，允许指定进一步约束。例如，GParamSpecInt 特定于整数，可以配置为将其有效整数值范围限制在最小值和最大值之间。许多 GParamSpec 子类还允许默认值。type 参数可以按名称引用任何 C 类型。R 类型的名称，如 "integer" 和 "character"，如果可用，则映射到相应的标量 C 类型。像我们的表达式这样的 "R" 属性存储任何本机 R 值。实际 R 类型（由 typeof 返回）可以作为 s.type 参数指定；否则，它从默认值中获取。

我们将注意力转向类定义中的方法。该类覆盖了 GtkScale 的 format_value 虚方法，并定义了两个公共方法 getExpr 和 getTransformedValue，分别用于检索转换表达式和转换后的值。还有一个私有方法 transformValue，它是用于在当前值上评估表达式的实用程序。

方法由 R 函数实现，这些函数分组到列表中。列表的名称标识方法。覆盖被放置在声明原始方法的类对应的列表中。对于新方法，划分依据是访问级别：public、protected 或 private。公共成员可以被任何代码访问，而受保护成员仅限于属于同一类或子类的方法。对私有成员的访问受到最严格的限制，因为它们仅可供同一类中的方法使用。

实现虚方法的函数可以委托给它所覆盖的方法。这是通过调用 parentHandler 函数并将其传递给要转发到该方法的方法名和参数来实现的。这类似于 qtbase 中的 super 函数。例如，在 RgtkTransformedScale 类中对 format_value 的覆盖中，我们可以调用 parentHandler("format_value", self, x) 以委托给 GtkScale 中 format_value 的实现。

如果将非函数（如向量）放入 .public、.protected 或 .private 列表中，它表示一个字段，初始化为给定值。

类定义中上面示例中没有的两个元素是信号定义列表和初始化函数。信号定义列表作为名为 .signals 的参数传递，包含每个信号的一个列表。每个列表包括信号的名称、返回类型和参数类型。类型可以以与



用于属性定义。初始化函数，作为 `.initialize` 参数传递，每当创建类的实例时都会被调用，此时任何属性都尚未设置。它将新创建的类实例作为其唯一参数。

在我们的示例中，下一步是创建 RGtkTransformedScale 的实例，并在 value-changed 信号上注册一个处理程序，该处理程序将使用转换后的值作为 alpha 设置来绘制图表：

```
adj <- gtkAdjustment(0.5, 0.15, 1.00, 0.05, 0.5, 0)
s <- gObject(tform_scale_type, adjustment = adj,
             expr = expression(x^3))
gSignalConnect(s, "value_changed", function(scale) {
  plot(ma_data, col = rgb(0,0,0, scale$getTransformedValue()),
       xlab = "Replicate 1", ylab = "Replicate 2",
       main = "Expression levels of WT at time 0", pch = 19)
})
```

任何 GObject 类的实例都可以使用 gObject 函数创建。对象创建时，expr 属性的值被设置为 R 表达式 x^3。信号处理程序现在调用新的 getTransformedValue 方法，而不是原始版本中的 getValue。ma_data 对象是一个点矩阵，旨在模拟来自微阵实验两个重复的表达值。

我们通过将滑块和图形设备放置在窗口中来完成示例：

```
win <- gtkWindow(show = FALSE)
da <- gtkDrawingArea()
vbox <- gtkVBox()
vbox$packStart(da)
vbox$packStart(s, FALSE)
win$add(vbox)
win$setDefaultSize(400, 400)
#
require(cairoDevice)
asCairoDevice(da)
#
win$showAll()
par(pty = "s")
s$setValue(0.7)
```

# 第三部分

## qtbase 包

### 12.1 Qt 库

Qt 是一个开源的跨平台应用程序框架，或许最以其小部件工具包而闻名。Qt 的功能分为大约十几个模块。我们重点介绍一些更重要和更有趣的模块：

- **核心** 基础实用程序、集合、线程、I/O 等
- **图形界面** 用于图形用户界面的小部件、模型等
- **OpenGL** OpenGL 上的便捷层（例如，2-D 绘图 API）
- **WebKit** 可嵌入的 HTML 渲染器（与 Safari、Chrome 共享）

其他模块包括用于网络、XML、SQL 数据库、SVG 和多媒体的功能。但是，R 包已经提供了其中许多功能。

Qt 的历史始于 1991 年的 Haavard Nord 和 Eirik Chambe-Eng，随后是 Trolltech 公司，直至 2008 年。它现在由诺基亚（一家主要的手机制造商）所有。虽然它最初并非在每个平台上都可作为开源软件使用，但第 4 版普遍根据 GPL 发布。随着 Qt 4.5 的发布，诺基亚还将 Qt 放在 LGPL 下，因此它也可用于专有软件。使用 Qt 开发的流行软件包括通信应用程序 Skype 和 Linux 的 KDE 桌面。RStudio 的桌面版本使用 QtWebKit 小部件在桌面上呈现跨平台 Web 应用程序。本书假设使用 Qt 4.7.3 版本，并应在 4.x 系列的其余版本中保持兼容。

Qt 使用 C++ 开发，并带有需要一种名为 Meta Object Compiler（MOC）的特殊预处理器的扩展。MOC 允许在定义信号、槽（信号处理程序）和属性时使用便捷的语法，这些信号、槽和属性的行为与 GTK+ 的非常相似。

有许多语言提供了与 Qt 的绑定，R 就是其中一种语言。qtbase 包与库的每个模块进行交互。正如其名称所示，qtbase 为许多提供 Qt 高级特殊用途接口的 R 包奠定了基础。qtpaint 包扩展了 qtGraphicsView 画布，以更好地支持交互式统计图形。功能包括：分层缓冲策略、用于将用户操作映射到数据的高效空间查询，以及针对统计图表优化的 OpenGL 渲染器。mosaic 包为 qtpaint 提供了类似于 lattice 包的接口。canvas 包在 qtpaint 基础上构建，提供一组高级交互式图表，其理念类似于 GGobi。qtutils 实现了一些通用实用程序，包括对象浏览器小部件、R 控制台小部件以及基于 qtGraphicsView 的常规 R 图形设备。

虽然 qtbase 尚不如 tcltk 和 Rgtk2 成熟，但我们将其纳入本书，因为 Qt 在 GUI 功能方面与 GTK+ 相比具有优势，并在几个其他方面表现出色，包括其快速图形画布和 WebKit Web 浏览器的集成。此外，Qt 作为一个商业支持的软件包，对其 API [2] 有详尽的文档，包括许多 C++ 示例。然而，C++ 和 Qt 的复杂性可能给 R 用户带来一些挑战。特别是，开发人员应具有扎实的面向对象编程基础，并对内存管理有基本了解。

qtbase 包可从 CRAN 获得。该包依赖于 Qt 框架，可从 http://qt.nokia.com/ 作为二进制安装包获得。在加载 qtbase 之前，如果框架尚未存在，会自动尝试安装它。

[1] 存在 GTK+ WebKit 移植版，但它未随 GTK+ 本身一起提供。

[2] 诺基亚公司。http://doc.qt.nokia.com/.

### 12.2 入门示例

作为使用 qtbase 编程 GUI 的概要，我们展示了一个允许用户输入日期的简单对话框。本示例之后将详细介绍这些概念。

该包可以像任何其他 R 包一样加载：

```
library(qtbase)
```

**构造函数。** 与所有其他工具包一样，Qt 小部件是对象，并且对象是通过构造函数创建的。对于我们的 GUI，我们有四个基本小部件：一个用作容器以容纳其他小部件的小部件、一个标签、一个单行编辑区域和一个按钮。

![](img/b954c997605e3b9e63bd4fa3699aae4a_237_0.png)

图 12.1：从用户处收集日期的示例 GUI 截图。

```
window <- Qt$QWidget()
label <- Qt$QLabel("Date: ")
edit <- Qt$QLineEdit()
button <- Qt$QPushButton("Ok")
```

构造函数不在全局环境中，而是在 Qt 环境中，这是从 qtbase 命名空间导出的一个对象。因此，使用 $ 查找运算符。

Qt 中的小部件具有指定对象状态的各种属性。例如，windowTitle 属性控制顶级小部件的标题：

```
window$windowTitle <- "An example"
```

Qt 对象表示为扩展的 R 环境，每个属性都是环境的成员。上面调用的 $ 函数只是环境的那个函数。

方法调用指示对象执行某些行为。与属性一样，方法可从实例环境访问。例如，QLineEdit 小部件支持输入掩码，可将用户输入限制为特定语法。对于日期，我们可能希望值采用“年-月-日”的形式。这将使用“0000-00-00”指定，如查询 QLineEdit 的帮助页面所示。要设置输入掩码，我们有：

```
edit$setInputMask("0000-00-00")
```

布局管理器 Qt 使用单独的布局管理器对象来组织小部件。这与 Java/Swing 和 tcltk 类似，但与 Rgtk2 不同。布局管理器将在第 13 章中更详细地讨论，但在此示例中，我们将使用网格布局来组织我们的小部件。将子小部件放置到网格中是通过 addWidget 方法完成的，并需要按索引和跨度指定子项将占据的单元格：

```
layout <- Qt$QGridLayout()
```

```
layout$addWidget(label, row = 0, column = 0,
 rowSpan = 1, columnSpan = 1)
layout$addWidget(edit, 0, 1, 1, 1)
layout$addWidget(button, 1, 0, 1, 1)
```

我们需要将布局附加到小部件窗口：

```
window$setLayout(layout)
```

最后，要查看我们的 GUI（图 12.1），必须调用其 show 方法。

```
window$show()
```

### 回调

回调。与其他 GUI 工具包一样，交互性是通过连接到特定信号的回调来实现的。为了响应按钮的单击，程序员使用 qconnect 函数将处理程序附加到 clicked 信号。该函数需要对象、信号名称和处理程序。这里，我们打印“Date”字段中存储的值。

```
handler <- function() print(edit$text)
qconnect(button, "clicked", handler)
```

我们将在 12.6 节中更完整地讨论回调。

### 面向对象支持

QLineEdit 可以验证文本输入，我们希望验证输入的日期。有一些内置验证器。为此，可以使用正则表达式验证器，但要编写足够健壮的表达式会很困难。相反，我们尝试使用 R 的 as.Date 函数将字符串值强制转换为日期，格式为 "%Y-%m-%d"。在 GTK+ 中，验证将由信号处理程序或其他回调实现。但是，由于 C++ 是面向对象的，Qt 期望程序员从 QValidator 派生一个新类，并将实例传递给 QLineEdit 上的 setValidator 方法。

可以使用 qtbase 定义 C++ 类的 R 子类。有关使用类和方法的更多详细信息将在 12.8 节中提供。对于此任务，我们需要扩展 QValidator 并重写其 validate 虚方法。qsetClass 函数定义一个新类：

```
qsetClass("DateValidator", Qt$QValidator,
 function(parent = NULL) {
 super(parent)
 })
```

要重写 validate，我们调用 qsetMethod：

```
qsetMethod("validate", DateValidator, function(input, pos) {
 if (grepl("^[0-9]{4}-[0-9]{2}-[0-9]{2}$", input))
 return(Qt$QValidator$Acceptable)
 else if (is.na(as.Date(input, format="%Y-%m-%d")))
```





```
return(Qt$QValidator$Invalid)
else
return(Qt$QValidator$Acceptable)
})
```

validate 方法的签名是一个字符串，包含输入值和一个指示光标在文本框中位置的索引。返回值表示“Acceptable”、“Invalid”的状态，或者如果两者都无法确定，则表示“Intermediate”。这些值在 Qt$QValidator 类的枚举中列出（有关枚举的更多信息，请参见第 12.7 节）。

类对象（同时也充当构造函数）作为 qsetMethod 的副作用，在当前顶层环境中定义。我们调用它来构造一个实例，该实例被传递给编辑小部件：

```
validator <- DateValidator()
edit$setValidator(validator)
```

### 12.3 类和对象

qtbase 包导出的对象非常少。核心对象是一个环境，Qt，它在 R 中表示 Qt 库。² 该环境的组件是 RQtClass 对象，表示实际的 C++ 类或命名空间。例如，QWidget 类由 Qt$QWidget 表示：

```
Qt$QWidget
```

```
Class 'QWidget' with 315 public methods
```

RQtClass 对象包含类作用域中的方法（C++ 中的静态方法）、类定义的枚举，以及表示嵌套类或命名空间的其他 RQtClass 对象。这里我们列出 QWidget 的一些组件：

```
head(names(Qt$QWidget), n = 3)
```

```
[1] "connect" "DrawChildren" "DrawWindowBackground"
```

然后访问其中一个枚举值：

```
Qt$QWidget$DrawChildren
```

```
Enum value: DrawChildren (2)
```

然而，最重要的是，RQtClass 的实例实际上是一个 R 函数对象，并充当该类实例的构造函数。例如，我们可以这样构造 QWidget 的实例：

² Qt 对象是 RQtLibrary 的一个实例。qtbase 包提供了绑定任何常规 C++ 库的基础设施，即使那些与 Qt 无关的库。第三方包可以为其他库定义自己的 RQtLibrary 对象。

```
widget <- Qt$QWidget()
```

widget 对象具有一个类结构，反映了 Qt 的类继承结构：

```
class(widget)
```

```
[1] "QWidget" "QObject" "QPaintDevice"
[4] "UserDefinedDatabase" "environment" "RQtObject"
```

基类 RQtObject 是一个包含实例属性和方法的环境。对于 widget，我们使用 ls 列出前几个：

```
head(ls(widget), n=3)
```

```
[1] "mapFromParent" "setContextMenuPolicy" "showMinimized"
```

属性和方法以通常的方式从环境中访问。最方便的提取器是 $ 运算符，但 [[]] 和 get 也可以使用。（使用 $ 运算符时，R 的补全机制可用（?rcmpgen）。）例如，QWidget 具有一个 windowTitle 属性，当小部件带有窗口绘制自身时使用该属性：

```
widget$windowTitle # initially NULL
```

```
NULL
```

```
widget$windowTitle <- "a new title" # set property
widget$windowTitle
```

```
[1] "a new title"
```

虽然 Qt 定义了访问属性的方法，但 R 用户通常会调用执行某些操作的方法。例如，我们可以显示我们的小部件：

```
widget$show()
```

对象的环境结构掩盖了这样一个事实：属性和方法可以定义在对象的父类中。例如，按钮小部件由 QPushButton 构造函数提供，如下所示：

```
button <- Qt$QPushButton()
```

QPushButton 扩展 QWidget，因此继承了 visible 等属性：

```
is(button, "QWidget")
```

```
[1] TRUE
```

```
button$visible
```

```
[1] FALSE
```

在参考文档时，认识到这一区别很重要。与 GTK+ 一样，方法是与声明该方法的类一起记录的。

### 12.4 方法和分派

在 C++ 中，可以有多个名称相同但签名不同的方法和构造函数。这称为重载。重载方法大致类似于 S4 泛型，唯一明显的区别是 S4 泛型不属于任何类。所选重载是签名与参数类型最匹配的那个。重载解析的确切规则超出了我们的范围。

重载构造函数尤其常见。例如，一个简单的推送按钮可以以几种不同的方式构造。这里再次展示了无参数调用 QPushButton 构造函数：

```
button <- Qt$QPushButton()
```

按照惯例，所有从 QObject 派生的类（包括 QWidget）都提供接受父 QObject 的构造函数。这有重要的后果，将在后面讨论。我们以 QPushButton 为例演示这一点：

```
widget <- Qt$QWidget()
button <- Qt$QPushButton(widget)
```

QPushButton 的另一个构造函数接受按钮标签上的文本：

```
button <- Qt$QPushButton("Button text")
```

按钮也可以有图标。例如，

```
style <- Qt$QApplication$style()
icon <- style$standardIcon(Qt$QStyle$SP_DialogOkButton)
button <- Qt$QPushButton(icon, "Ok")
```

我们已将三种类型的对象作为第一个参数传递给 Qt$QPushButton：一个 QWidget、一个字符串，最后是一个 QIcon。分派仅取决于参数的类型，这与 Rgtk2 中的构造函数不同，后者基于指定的参数进行分派。（特别是，Qt 中的分派基于参数的位置，而不是基于给参数的名称。我们在示例中仅使用名称以提高清晰度。）

函数 qmethods 将显示为类定义的方法。它返回一个数据框，包含指示名称、返回值、签名以及方法是否受保护和静态的变量。例如，要了解简单按钮的方法，我们将调用：

```
method_info <- qmethods(Qt$QPushButton)
dim(method_info)
```

```
[1] 431   6
```

```
head(method_info[,1:3], n = 3)
```

| | 名称 | 返回值 | 签名 |
|---|---|---|---|
| 1 | QPushButton | QPushButton* | QPushButton() |
| 2 | QPushButton | QPushButton* | QPushButton(QWidget*) |
| 3 | QPushButton | QPushButton* | QPushButton(QIcon, QString) |

### 12.5 属性

每个 QObject（包括每个小部件）都可以声明一组表示其状态的属性。我们列出按钮的一些可用属性：

```
head(qproperties(button))
```

| | 类型 | 可读 | 可写 |
|---|---|---|---|
| objectName | QString | TRUE | TRUE |
| modal | bool | TRUE | FALSE |
| windowModality | Qt::WindowModality | TRUE | TRUE |
| enabled | bool | TRUE | TRUE |
| geometry | QRect | TRUE | TRUE |
| frameGeometry | QRect | TRUE | FALSE |

如表所示，每个属性都有一个类型以及关于属性是否可读和/或可写的逻辑设置。几乎每个属性值都可以读取，属性为只读的情况也很常见。例如，我们可以完全操作 objectName 属性，但我们修改 modal 属性的尝试失败：

```
button$objectName <- "My button"
button$objectName
```

```
[1] "My button"
```

```
button$modal
```

```
[1] FALSE
```

```
cat(try(button$modal <- TRUE))
```

```
Error in button$modal <- TRUE : Property 'modal' is read-only
```

Qt 提供用于获取和设置属性的访问器方法。获取器方法与属性同名，因此在 R 级别被屏蔽。设置器方法可用，通常命名为 "set" 加上属性名：

```
button$setObjectName("My button")
```

但是，出于对称性考虑，建议使用前面示例中所示的替换语法。

### 12.6 信号

Qt 使用信号和槽架构使组件之间相互通信。当发生某个事件时（例如用户单击按钮），组件会发出信号。Qt 允许我们在另一个组件（或同一组件）中定义一种特殊类型的方法，称为槽，它可以作为处理程序连接到信号。两个组件是解耦的，因为发射器不需要知道接收器，除非通过信号连接。在 R 中，任何函数都可以被视为槽并连接为信号处理程序。这与 Rgtk2 中的信号处理类似。函数 qconnect 建立 R 函数与信号之间的连接。例如：

```
button <- Qt$QPushButton("click me")
qconnect(button, "clicked()", function() message("ouch"))
button$show()
```

信号由类定义并被子类继承。这里，我们列出 QPushButton 类的一些可用信号：

```
tail(qsignals(Qt$QPushButton), n = 5)
```

| 名称 | 签名 |
|------|-----------|
| pressed | pressed() |
| released | released() |
| clicked | clicked(bool) |
| clicked | clicked() |
| toggled | toggled(bool) |

信号定义指定回调签名，如签名列所示。与其他方法一样，信号可以重载，因此给定信号名称可以有多个签名。信号也可以有默认参数，带有默认值的参数在信号处理程序中是可选的。我们可以在 clicked 信号中看到这一点，其中 bool（逻辑）参数（指示按钮是否被选中）的默认值为 FALSE。clicked 信号会自动重载为不带任何参数的签名。





qconnect 函数尝试通过考虑回调中的形式参数数量来选择正确的签名。很少情况下，两个签名会有相同数量的参数，此时将任意选择一个。要连接到特定签名，应将完整签名而非仅名称传递给 qconnect。例如，clicked 信号有两个签名：clicked() 和 clicked(bool)。即使我们仅将 clicked 指定为信号名称，也会选择 clicked(bool) 签名，因为我们的处理程序只有一个参数。因此，这两个调用是等价的：

```
qconnect(button, "clicked", function(checked) print(checked))
qconnect(button, "clicked(bool)",
         function(checked) print(checked))
```

传递给可选参数 user.data 的任何对象都将作为最后一个参数传递给信号处理程序。用户数据用于参数化回调。特别是，它可以用于传递发送方对象本身的引用，尽管我们鼓励为此目的使用闭包。

### Disconnecting or blocking signals

qconnect 函数返回一个虚拟 QObject 实例，该实例提供包装 R 函数的槽。此虚拟对象可与发送方上的 disconnect 方法一起用于断开信号连接：

```
proxy <- qconnect(button, "clicked",
                      function() message("ouch"))
button$disconnect(proxy)
```

[1] TRUE

上述操作将永久断开信号处理程序。要临时阻止特定 QObject 发出的所有信号，请调用 blockSignals 方法。该方法接受一个逻辑值，指示是否应阻止信号。

### Hardware events

与 GTK+ 不同，Qt 小部件通常不会通过信号发出硬件事件，例如鼠标按下事件。相反，在接收到事件时会调用小部件中的一个方法。开发人员应扩展小部件的类并重写该方法以捕获事件。Qt 的明显理念是，硬件事件是低级别的，因此应由小部件而非其他实例来处理。我们将在第 12.8 节讨论扩展类。

### 12.7 Enumerations and flags

通常，拥有超过两个状态的离散变量很有用，在这种情况下，逻辑值已不再足够。例如，标签小部件有一个属性用于指定其文本的对齐方式。它支持左对齐、右对齐、居中、顶部、底部等对齐样式。这些样式由整数值枚举，Qt 在相关类中按名称定义这些样式，对于全局枚举，则在 Qt 命名空间中定义。以下是两者的示例：

```
| Qt$Qt$AlignRight
```

枚举值：AlignRight (2)

```
| Qt$QSizePolicy$Expanding
```

枚举值：Expanding (7)

第一个是 Qt 命名空间中 Alignment 枚举的右对齐值，第二个是 QSizePolicy 类中 Policy 枚举的值。

虽然这些枚举可以直接作为整数指定，但它们被赋予了 QtEnum 类，并具有重载的运算符 | 和 & 以按位组合值。当值对应于位标志时（如对齐样式的情况），这最有意义。例如，可以通过以下方式将标签中的文本右上对齐：

```
label <- Qt$QLabel("Our text")
label$alignment <- Qt$Qt$AlignRight | Qt$Qt$AlignTop
```

要检查对齐是否为右对齐，可以通过以下方式查询：

```
| as.logical(label$alignment & Qt$Qt$AlignRight)
```

[1] TRUE

### 12.8 Extending Qt classes from R

由于 Qt 是用面向对象语言 C++ 实现的，API 设计人员期望开发人员在 GUI 开发的正常过程中扩展 Qt 类，例如 QWidget。这与 GTK+ 有显著区别，在 GTK+ 中，只有在需要从根本上更改小部件行为时才需要扩展类（参见第 11 章）。Qt-base 包允许 R 用户扩展 C++ 类以增强 Qt 的功能。qtbase 包包含函数 qsetClass 和 qsetMethod，用于创建子类及其方法。方法可以重写祖先 C++ 类中的虚方法，C++ 代码在调用被重写的虚方法时会调用 R 实现。可以使用 getter 和 setter 函数定义属性。如果指定了类型，并且类派生自 QObject，则该属性将由 Qt 公开。还可以在 R 类的实例中存储任意对象；我们将这些称为动态字段。它们对类是私有的，但否则与任何 R 对象上的属性类似。它们的类型不被检查，并且可作为实现属性的存储机制很有用。

### Defining a class

这里，我们展示一个通用示例，然后给出一个具体示例。

```
qsetClass("SubClass", Qt$QWidget)
```

这在工作区中创建一个名为 SubClass 的变量：

```
SubClass
```

类 'R.::GlobalEnv::SubClass' 带有 315 个公共方法

其值是一个 RQtClass 对象，其行为类似于内置类（如 Qt$QWidget）的 RQtClass。R 类中没有静态方法或枚举，因此类对象本质上是构造函数：

```
instance <- SubClass()
```

默认情况下，构造函数直接委托给父类中的构造函数。自定义构造函数通常很有用，例如，用于初始化字段或创建复合小部件。实现构造函数的函数应作为 constructor 参数传递。按照惯例，QObject 子类应提供 parent 构造函数参数以指定父对象。典型用法如下：

```
qsetClass("SubClass2", Qt$QWidget,
    function(property, parent = NULL) {
        super(property)
        this$property <- property
    })
```

在构造函数体中，super 变量指的是父类（通常称为“超类”）的构造函数。在上面的示例中，我们调用 super 将父对象的注册委托给 QWidget 构造函数。构造函数体中的另一个特殊符号是 this，它指的是正在构建的实例。我们可以使用与设置属性相同的语法在实例中设置并隐式创建字段。

### Defining methods

我们可以通过 qsetMethod 函数定义新方法，或重写基类中的方法。例如，可以使用以下方式为字段定义访问器：

```
qsetMethod("field", SubClass, function() field)
qsetMethod("setField", SubClass, function(value) {
    this$field <- value
})
```

要使对现有方法的重写对 C++ 可见，该方法必须在 C++ 中声明为虚方法。access 参数指定方法的作用域："public"（默认）、"protected" 或 "private"。这些含义与 C++ 中相同。

与构造函数一样，方法定义中的符号 this 指的是实例。还有一个 super 函数，其行为类似于构造函数中的 super：它搜索给定名称的继承方法，并使用传递的参数调用它：

```
qsetMethod("setVisible", SubClass, function(value) {
    message("Visible: ", value)
    super("setVisible", value)
})
```

在上面的示例中，我们拦截了小部件可见性的设置。如果我们隐藏或显示小部件，将收到控制台通知：

```
instance$show()
```

这与 callNextMethod 的行为有些相似，但 super 不限于调用同一方法。

### Defining signals and slots

两种特殊的方法类型是槽和信号，前面章节中已介绍。这些仅存在于 QObject 派生类中。最有用的是信号。这里我们定义一个信号：

```
qsetSignal("somethingHappened", SubClass)
```

如果信号带有参数，则需要在签名中指明：

```
qsetSignal("somethingHappenedAtIndex(int)", SubClass)
```

编写签名需要一些 C/C++ 类型和语法方面的熟悉，但这简洁且与 Qt 描述其方法的方式一致。尽管几乎总是公共的，但可以通过 access 参数将信号设置为受保护或私有。

定义槽与定义信号非常相似，区别在于必须提供作为 R 函数的方法实现：

```
qsetSlot("doSomethingToIndex(int)", SubClass, function(index) {
    # ...
})
```





与方法相比，槽的优势在于槽会暴露给 Qt 元对象系统。这意味着槽可以从另一个动态环境中调用，例如在 QScript 模块中运行的 JavaScript，或通过 qDBus 模块通过 D-Bus 调用。如果我们使用自动连接功能（参见第 12.10 节），还需要将槽用作用 QtDesigner 构建的 GUI 的信号处理程序。

### 定义属性

前面介绍过，属性是一个由 getter 和 setter 封装的自描述字段。我们可以使用 qsetProperty 函数在任何类上定义属性。以下是最简单的用法：

```
qsetProperty("property", SubClass)
```

现在可以像访问其他属性一样访问 property；例如：

```
instance <- SubClass()
instance$property    # initially NULL
```

```
NULL
```

```
instance$property <- "value"
instance$property
```

```
[1] "value"
```

不过，Qt 并未将属性实际暴露给动态系统，例如仅理解 Qt 类型的 QScript JavaScript 引擎。要导出属性，必须提供 type 参数，这将在后面介绍。

默认情况下，属性值实际上作为对象中的（私有）字段存储，命名格式为 ".property"。我们可以通过将 getter 和/或 setter 函数分别传递给 read 和/或 write 参数来覆盖默认行为。例如：

```
qsetProperty("checkedProperty", SubClass, write=function(x) {
  if (is(x, "character"))
    stop("'checkedProperty' must be a character vector")
  this$.checkedProperty <- x
})
```

我们利用 setter 覆盖来检查传入值的有效性。如果将 NULL 传递为 write 参数，则属性为只读。我们可能还想覆盖 read 函数，用于属性仅依赖于其他属性或某些外部资源的情况。

要在设置属性时自动发出信号，可以将信号名称传递给 qsetProperty 的 notify 参数：

```
qsetSignal("propertyChanged", SubClass)
qsetProperty("property", SubClass, notify = "propertyChanged")
```

如果类派生自 QObject（如任何小部件），我们可以指定属性的 C++ 类型，以将其暴露给 Qt 元对象系统：

```
qsetProperty("typedProperty", SubClass, type = "QString")
```

```
tail(qproperties(SubClass()), 1)
```

```
typedProperty QString\\x84\\x9c\\x0\\020 TRUE TRUE
```

现在，该类型通过通用 qproperties 函数暴露。指定类型可启用 Qt 属性的所有功能。

## 示例 12.1：工作区对象监视器

Qt 提供 QFileSystemWatcher 类用于监视底层文件系统的更改。在此，我们创建一个类似组件来监视全局工作区的更改。使用 gwidgets（参见示例 4.9），我们实现了观察者模式以通知监听器工作区的更改。使用 Qt，我们可以利用现有的信号框架。本示例仅演示监视器；视图的实现留给示例 15.1。

我们的基本模型继承自 QObject 而非 QWidget，因为它没有图形表示——这项工作留给其视图：

```
qsetClass("WSWatcher", Qt$QObject, function(parent = NULL) {
  super(parent)
  updateVariables()
})
```

我们有两个主要属性：工作区对象列表和每个对象的摘要哈希，我们用它们进行比较。摘要由 digest 包生成，我们加载它：

```
library(digest)
```

我们在属性中存储摘要：

```
qsetProperty("digests", WSWatcher)
```

当添加新对象、删除对象或更改对象时，我们希望向模型的任何视图发出该事件信号。为此，我们定义如下新信号：

```
qsetSignal("objectsChanged", WSWatcher)
```

然后在定义 objects 属性时将此信号名称传递给 `notify` 参数，以便赋值会发出信号：

```
qsetProperty("objects", WSWatcher, notify = "objectsChanged")
```

为监视更改，我们跟踪旧对象的摘要值和名称：

```
qsetProperty("old_digests", WSWatcher)
qsetProperty("old_objects", WSWatcher)
```

我们的类定义了几个方法。我们需要一个方法来更新变量列表。此实现仅将当前工作区对象的摘要与缓存列表进行比较。如果存在差异，我们会更新对象，进而发出变更信号。

```
qsetMethod("updateVariables", WSWatcher, function() {
  x <- sort(ls(envir = .GlobalEnv))
  obs <- sapply(mget(x, .GlobalEnv), digest)
  if((length(obs) != length(digests)) ||
     length(digests) == 0 ||
     any(obs != digests)) {
    this$old_digests <- digests  # old
    this$old_objects <- objects  # update cache
    this$digests <- obs          # emits signal
    this$objects <- x
  }
  invisible()
})
```

为方便该类的任何用户，我们定义了另外两个方法：一个用于指示哪些对象已更改，另一个用于指示哪些对象已添加：

```
qsetMethod("changedVariables", WSWatcher, function() {
  changed <- setdiff(old_digests, digests)
  old_objects[old_digests %in% changed]
})
```

```
qsetMethod("addedVariables", WSWatcher, function() {
  added <- setdiff(digests, old_digests)
  objects[digests %in% added]
})
```

最后，我们按需安排调用更新函数。如果工作区大小适中，使用任务回调是一种合理的策略：

```
watcher <- WSWatcher()  # an instance
addTaskCallback(function(expr, value, ok, visible) {
  watcher$updateVariables()
  TRUE
})
```

另一种替代方案是使用定时器定期调用 updateVariables 方法：

```
timer <- Qt$QTimer()
timer$setSingleShot(FALSE) # or TRUE for run once
qconnect(timer, "timeout", function() watcher$updateVariables())
timer$start(as.integer(3*1000)) # 3 seconds
```

为示例，我们将处理程序连接到 objectsChanged 信号，并期望在工作区中创建 new_object 时调用该处理程序：

```
qconnect(watcher, "objectsChanged", function()
 message("workspace objects were updated"))
new_object <- "The change should be announced"
```

```
workspace objects were updated
```

### 12.9 QWidget 基础

下一节讨论的小部件从基类 QObject 和 QWidget 类继承了许多属性和方法。QObject 类是基类，构成对象层次结构的基础。它实现了事件处理和属性系统。QWidget 类是所有小部件的基类，实现了它们的共享功能。

构造时，小部件不可见，以便可以在幕后配置它们。visible 属性控制小部件是否可见。

```
widget <- Qt$QWidget()
widget$visible
```

```
[1] FALSE
```

show 和 hide 方法分别是使小部件可见和不可见的相应便捷函数。

```
widget$show()
widget$visible
[1] TRUE
widget$hide()
widget$visible
[1] FALSE
```

QWidget 上的 print 有 S3 方法，会调用 show。每当显示小部件时，其所有子项也会变为可见。raise 方法会将窗口提升到窗口堆栈的顶部。

同样，enabled 属性控制小部件是否对用户输入（包括鼠标事件）敏感。

```
button <- Qt$QPushButton("button")
button$enabled <- FALSE
```

同一时间只能有一个小部件拥有键盘焦点。用户通过 Tab 键导航或鼠标单击转移焦点（尽管可以自定义此行为，参见 focusPolicy）。当小部件拥有焦点时，其 focus 属性为 TRUE。该属性为只读；通过调用小部件的 setFocus 方法以编程方式将焦点转移到小部件。

Qt 提供了多种机制供用户查询小部件的用途和用途说明。工具提示作为字符串存储在 toolTip 属性中，当鼠标悬停在小部件上时可能会显示。同样，statusTip 属性保存一个字符串，用于在状态栏中显示而不是在弹出窗口中。最后，Qt 提供了一个“这是什么？”工具，用于响应查询（例如，当小部件有焦点时按下 SHIFT+F1）显示 whatsThis 属性中的文本。

除顶级窗口外，小部件的位置和大小由布局算法自动确定；参见第 13 章。要指定顶级窗口的大小，请操作 size 属性，该属性持有一个 QSize 对象：

```
widget$size <- qsize(400, 400)
# or
widget$resize(400, 400)
widget$show()
```

我们使用 qtbase 包实现的 qsize 便捷函数创建 QSize 对象。resize 方法是另一个便捷快捷方式。我们通常应在显示窗口之前配置窗口大小，因为这有助于窗口管理器将窗口放置在最佳位置。

### 字体

Qt 中的字体由 QFont 类表示。qtbase 包为 QFont 定义了一个名为 qfont 的便捷构造函数。构造函数接受一个系列，例如 helvetica；pointsize，一个整数；weight，一个枚举值，例如 Qt$QFont$Light（或 Normal、DemiBold、Bold 或 Black）；以及字体是否应斜体，作为逻辑值。默认值从应用程序字体获取，由 Qt$qApplication$font() 返回。

例如，我们可以使用以下方式从 Helvetica 系列创建一个 12 点、粗体、斜体字体：



```
font <- qfont(family = "helvetica", pointsize = 12,
weight = Qt$QFont$Bold, italic = TRUE)
```

小部件的字体存储在 font 属性中。例如，我们更改标签的字体：

```
label <- Qt$QLabel("Text for the label")
label$setFont(font)
```

QFont 类有多种方法来查询字体和调整属性。例如，有 setFamily、setUnderline、setStrikeout 和 setBold 等方法。

要发现窗口系统中可用的字体，构建一个 QFontDatabase 并调用其方法，如 families、pointSizes、styles 等。

## 样式

## 调色板

每个平台都有其独特的外观和感觉，应用程序通常应遵循平台惯例。Qt 向应用程序隐藏这些细节。每个小部件都有一个调色板，存储在其 palette 属性中并由 QPalette 对象表示。QPalette 将小部件的状态映射到一组用于绘制小部件的颜色。可能的状态有 active、inactive 和 disabled。组内的每种颜色都有特定角色，如 QPalette::ColorRole 中枚举。示例包括背景（Window）的颜色、前景（WindowText）和选定状态（Highlight）。Qt 根据平台和小部件类型选择正确的默认调色板。我们可以通过操作调色板来更改渲染小部件所用的颜色。

## 样式表

层叠样式表（CSS）被网页设计师用于将网页的布局和外观与感觉与页面内容解耦。在 Qt 中，也可以使用 CSS 语法自定义小部件的渲染。支持的语法在 Qt 文档提供的样式表概述中有描述，此处不再赘述，因为它非常易读。

小部件的样式表作为字符串存储在其 styleSheet 属性中。例如，对于按钮，我们可以将背景设置为白色，前景设置为红色（参见图 12.2）：

```
button <- Qt$QPushButton("Style sheet example")
button$show()
button$styleSheet <- "QPushButton {color: red; background: white}"
```

CSS 语法对 R 程序员可能不熟悉，因此 qtbase 包提供了一个替代接口，类似于 par 函数。我们使用此语法指定上述样式表：

![](img/b954c997605e3b9e63bd4fa3699aae4a_254_0.png)

图 12.2：使用样式表设置小部件样式可以显著改变其外观。

```
qsetStyleSheet(color = "red", background = "white",
what = "QPushButton", widget = button)
```

widget 参数默认为 NULL，这会将样式表应用于应用程序中与 what 匹配的每个小部件。what 的默认值为 "*"，意味着样式表适用于任何小部件类。以下会导致应用程序中的所有小部件都具有与按钮相同的颜色：

```
qsetStyleSheet(color = "red", background = "white")
```

## 示例 12.2：'错误标签'

此示例扩展了行编辑小部件，通过在输入框中嵌入图标来显示错误状态。在验证输入值时，此类小部件可能很有用。我们的实现使用样式表将图标放在背景中，并防止文本与图标重叠。

要指示错误，我们将添加一个图标并设置工具提示以显示信息性消息（图 12.3）。构造函数将是默认的，因此我们的类定义如下：

```
qsetClass("LineEditWithError", Qt$QLineEdit)
```

主要方法设置错误状态。我们使用样式表将图像放在输入消息的左侧并设置工具提示。

```
qsetMethod("setError", LineEditWithError, function(msg) {
  file <- system.file("images/cancel.gif", package="gwidgets")
  qsetStyleSheet("background-image = sprintf('url(%s)', file),
                 background-repeat = "no-repeat",
                 "background-position" = "left top",
                 padding-left = "20px",
                 widget = this)
  setToolTip(msg)
})
```

我们可以通过将属性重置为 NULL 来清除错误。

![](img/b954c997605e3b9e63bd4fa3699aae4a_255_0.png)

图 12.3：使用样式表自定义行编辑类以显示错误指示器。

```
qsetMethod("clearError", LineEditWithError, function() {
  setStyleSheet(NULL)
  setToolTip(NULL)
})
```

```
edit <- LineEditWithError()
edit$text <- "The quick brown fox..."
edit$setError("Replace with better boilerplate text")
edit$clearError()
```

### 12.10 从 QtDesigner 导入 GUI

QtDesigner 是一种用于图形化拖放设计 GUI 表单的工具。虽然本书专注于通过在 R 中编程来构建 GUI，但我们认识到在某些情况下，图形化方法可能更可取。QtDesigner 以“UI”格式输出 XML 文件中的 GUI 定义。QUiLoader 类通过其 load 方法加载“UI”定义³：

```
loader <- Qt$QUiLoader()
widget <- loader$load(Qt$QFile("textfinder.ui"))
```

widget 对象可以直接显示；但是，我们首先需要通过连接信号来实现 GUI 的行为。通过 QtDesigner GUI，用户可以将信号连接到内置小部件上的槽。这对某些简单情况有效，但通常我们需要使用 R 代码处理信号。有两种方法可以实现这一点：手动和自动。

要手动将 R 处理程序连接到信号，我们首先需要获取带有信号的小部件。UI 文件中的每个小部件都有名称，因此我们可以调用 qfindChild 实用函数来查找特定小部件。假设我们在 UI 文件中有一个名为“findButton”的按钮和相应的文本输入“lineEdit”，则我们使用以下方式检索它们：

```
find_button <- qfindChild(widget, "findButton") # by name
line_edit <- qfindChild(widget, "lineEdit")
```

然后我们连接到 clicked 信号：

```
qconnect(find_button, "clicked", function () {
    findText(line_edit$text)
})
```

或者，我们可以自动建立信号连接。这要求将每个信号处理程序定义为父对象中的槽，该对象需要是自定义类：

```
qsetClass("MyMainWindow", QWidget, function() {
    loader <- Qt$QUiLoader()
    widget <- loader$load(Qt$QFile("textfinder.ui"), this)
    Qt$QMetaObject$connectSlotsByName(this)
})
```

构造函数首先加载 UI 定义，以主窗口作为加载界面的父对象。然后它调用 connectSlotsByName 来自动建立连接。这会下降小部件层次结构，尝试将后代中的信号与顶级小部件中的槽匹配。要将槽连接到正确的信号，它必须按照约定“on_[objectName]_[signalName]”命名。例如，

```
qsetSlot("on_findButton_clicked", MyMainWindow, function() {
    findText(line_edit$text)
})
```

这定义了 findButton 上 clicked 信号的处理程序。最后，在构建主窗口时建立信号处理程序连接：

```
MyMainWindow()
```

对于大型复杂 GUI，这种自动方法可能比手动建立连接更方便。

## Qt：布局管理器和容器

Qt 提供了一组类，以便于布局组件的子小部件。这些布局管理器派生自 QLayout 类，负责根据特定布局算法确定子小部件的几何形状。布局管理器通常会在修改参数、添加或删除子小部件或父对象大小发生变化时更新布局。与 GTK+ 不同，GTK+ 中此管理绑定到容器对象，而 Qt 将布局与小部件解耦。

本章将介绍可用的布局管理器，共有三种类型：盒子（QBoxLayout）、网格（QGridLayout）和表单（QFormLayout）。主要用作容器的小部件，如框架和笔记本，也在此处描述。

## 示例 13.1：Qt 中布局的概要

此示例使用不同布局管理器的组合来组织一个相当复杂的 GUI。它作为 Qt 中布局功能的概要。更循序渐进和详细的介绍将在本示例之后进行。图 13.1 显示了完成布局的屏幕截图。

首先，我们需要一个小部件作为顶级容器。我们将网格布局分配给窗口以排列应用程序的主要组件：

```
window <- Qt$QWidget()
window$setWindowTitle("Layout example")
grid_layout <- Qt$QGridLayout()
window$setLayout(grid_layout)
```

网格布局管理三个对象：一个表（我们使用标签作为占位符）、一个笔记本和一个用于一些按钮的水平盒子布局。我们使用以下方式构建它们：

```
fake_table <- Qt$QLabel("Table widget")
notebook <- Qt$QTabWidget()
button_layout <- Qt$QHBoxLayout()
```

然后将它们添加到网格布局中：



![](img/b954c997605e3b9e63bd4fa3699aae4a_258_0.png)

图 13.1: 一个模拟 GUI，展示 Qt 提供的各种布局管理器。

```cpp
grid_layout$addWidget(fake_table, row=0, column=0,
                      rowspan=1, colspan=1)
grid_layout$addWidget(notebook, 0, 1)
grid_layout$addLayout(button_layout, 1, 1)
```

接下来，我们构建按钮并将它们添加到框中，在最后两个按钮之间留出 12 像素的空间。

```cpp
b <- sapply(c("OK", "Cancel", "Help"),
            function(i) Qt$QPushButton(i))
button_layout$setDirection(Qt$QBoxLayout$RightToLeft)
button_layout$addStretch(1L)    # stretch
button_layout$addWidget(b$OK)
button_layout$addWidget(b$Cancel)
button_layout$addSpacing(12L)   # spacing
button_layout$addWidget(b$Help)
```

我们添加了一个伸缩项，它很像弹簧，用于将按钮紧贴框的右侧。在“Cancel”和“Help”按钮之间插入了固定的 12 像素空间。

接下来构建带有单个页面的笔记本小部件：

```cpp
notebook_page <- Qt$QWidget()
notebook$addTab(notebook_page, "Tab label")
notebook$setTabToolTip(0, "A notebook page with a form")
```

表单布局允许我们创建标准化的表单，每行包含一个标签和一个小部件。虽然这可以使用网格布局来完成，但使用表单布局更方便，并允许 Qt 根据底层操作系统对页面进行样式设置。我们在笔记本页面中放置一个表单布局并填充它：

```cpp
form_layout <- Qt$QFormLayout()
notebook_page$setLayout(form_layout)
l <- apply(c("name", "rank", "snumber"), Qt$QLineEdit)
form_layout$addRow("Name", l$name)
form_layout$addRow("Rank", l$rank)
form_layout$addRow("Serial number", l$snumber)
```

每次 addRow 调用都会添加一个标签和一个相邻的输入小部件，在这里是一个文本输入框。

这结束了我们对 Qt 布局的简要演示。我们使用了框布局、网格布局和表单布局管理器构建了一个典型应用程序布局的模型。

### 13.1 布局基础

## 添加和操作子组件

我们将使用水平框布局 QHBoxLayout 来演示 Qt 中布局的基础知识：

```cpp
layout <- Qt$QHBoxLayout()
```

QHBoxLayout 与其他所有布局一样，派生自 QLayout 基类。特定于框布局的详细信息将在第 13.2 节中介绍。

布局不是小部件。相反，布局被设置在小部件上，小部件将其子项的布局委托给布局对象：

```cpp
widget <- Qt$QWidget()
widget$setLayout(layout)
```

子小部件通过 addWidget 方法添加到容器中：

```cpp
layout$addWidget(Qt$QPushButton("Push Me"))
```

除了添加子小部件外，我们还可以通过调用 addLayout 来嵌套子布局。

在内部，布局将子组件存储为 QLayoutItem 类的项。给定索引（从 0 开始）处的项由 itemAt 方法返回。我们获取布局中的第一个项：

```cpp
item <- layout$itemAt(0)
```

通过在项上调用 widget 方法来检索实际子小部件：

```cpp
button <- item$widget()
```

Qt 提供了 removeItem 和 removeWidget 方法，用于从布局中移除项或小部件：

```cpp
layout$removeWidget(button)
```

尽管小部件不再由布局管理，但其父小部件保持不变。只要小部件有父级，它就不会被销毁（从内存中移除）。因此，要销毁小部件，我们应该使用 setParent 将小部件的父级设置为 NULL：

```cpp
button$setParent(NULL)
```

## 大小和空间协商

分配给子小部件的空间取决于多个因素。Qt 布局文档很好地概述了步骤：1

- 1. 所有小部件最初将根据其 sizePolicy 和 sizeHint 分配一定量的空间。
- 2. 如果任何小部件设置了大于零的伸缩因子，则它们将按伸缩因子的比例分配空间。
- 3. 如果任何小部件的伸缩因子设置为零，则只有在没有其他小部件需要空间时，它们才会获得更多空间。在这些小部件中，空间首先分配给具有扩展大小策略的小部件。
- 4. 分配给任何小部件的空间少于其最小大小（或如果未指定最小大小，则为最小大小提示）的小部件，将分配其所需的最小大小。（小部件不必具有最小大小或最小大小提示，在这种情况下，伸缩因子是其决定因素。）
- 5. 分配给任何小部件的空间超过其最大大小的小部件，将分配其所需的最大大小空间。（小部件不必具有最大大小，在这种情况下，伸缩因子是其决定因素。）

每个小部件都会通过 sizeHint 方法/属性向布局返回一个大小提示。大小提示的解释取决于 sizePolicy 属性。大小策略是 QSizePolicy 类的一个对象。

<http://doc.qt.nokia.com/4.7/layout.html>

表 13.1: QSizePolicy 的可能大小策略

| 策略 | 含义 |
|---|---|
| Fixed | 精确要求大小提示 |
| Minimum | 将大小提示视为最小值，允许扩展 |
| Maximum | 将大小提示视为最大值，允许收缩 |
| Preferred | 请求大小提示，但允许扩展或收缩 |
| Expanding | 类似于 Preferred，但小部件希望尽可能多地获取空间 |
| MinimumExpanding | 类似于 Minimum，但小部件希望尽可能多地获取空间 |
| Ignored | 忽略大小提示，并请求尽可能多的空间 |

它为垂直和水平方向分别包含一个来自 QSizePolicy 枚举的策略值。如果在小部件上设置了布局，则小部件将从布局继承其大小策略。可能的大小策略在表 13.1 中列出。

以 QPushButton 为例。惯例是按钮允许水平扩展，但不允许垂直扩展。它还需要足够的空间来显示其完整的标签。因此，QPushButton 实例根据标签尺寸返回一个大小提示，并将其垂直和水平策略分别设置为 Fixed 和 Minimum。我们可以完全阻止按钮扩展：

```cpp
button <- Qt$QPushButton("No expansion")
button$setSizePolicy(vertical = Qt$QSizePolicy$Fixed,
horizontal = Qt$QSizePolicy$Fixed)
```

因此，大小行为在很大程度上是小部件或其布局（如果有）固有的，而不是任何父布局参数。这与 GTK+ 有重大区别，在 GTK+ 中，小部件只能请求最小大小，其他一切都取决于父容器小部件。Qt 的方法似乎更有助于鼓励特定类型小部件的布局行为的一致性。

大多数小部件试图填充分配的空间；然而，这并不总是合适的，例如标签的情况。在这种情况下，小部件不会扩展，并且需要在其空间内对齐。默认情况下，小部件是居中的。我们可以通过 setAlignment 方法控制小部件的对齐方式。例如，我们通过以下方式将标签对齐到布局的左侧：

```cpp
label <- Qt$QLabel("Label")
layout$addWidget(label)
layout$setAlignment(label, Qt$Qt$AlignLeft)
```

对齐也可以是顶部、底部和右侧。对齐值是标志，可以用 | 组合以指定垂直和水平对齐。

布局中每个单元格之间的间距在 spacing 属性中。以下请求五像素的空间：

```cpp
layout$spacing <- 5L
```

### 13.2 框布局

框布局将子小部件排列得好像它们被装入一个水平或垂直方向的框中。QHBoxLayout 类实现水平布局，而 QVBoxLayout 提供垂直布局。这两个类都扩展了 QBoxLayout 类，其中记录了大部分功能。我们创建一个水平布局并将其放置在窗口中：

```cpp
hbox <- Qt$QHBoxLayout()
widget <- Qt$QWidget()
widget$setLayout(hbox)
```

子小部件通过 addWidget 方法添加到框容器中：

```cpp
buttons <- sapply(letters[1:3], Qt$QPushButton)
sapply(buttons, hbox$addWidget)
```

direction 属性指定小部件添加到布局的方向。默认情况下，这是从左到右（对于垂直框，则是从上到下）。

框布局的 addWidget 方法接受两个可选参数：伸缩因子和对齐方式。当小部件扩展时，伸缩因子按比例分配空间。2 但是，请记住，小部件的大小策略和提示可以改变伸缩因子的效果。子项添加后，可以使用 setStretchFactor 修改伸缩因子：

```cpp
hbox$setStretchFactor(buttons[[1]], 2.0)
```

如果布局后来水平增长，第一个按钮将以其他按钮两倍的速率增长（伸缩）。

2 对于熟悉 GTK+ 的人来说，伸缩因子 0 和 1 之间的区别大致相当于 gtkBoxPackStart 的 expand 参数值为“FALSE”和“TRUE”之间的区别。





## 间距

两个子项之间有两种间距类型：固定和可扩展。任何两个子项之间的固定间距已在前面描述过。

要在两个特定子项之间添加固定量的空间，请在填充容器时调用 addSpacing 方法。以下行来自示例 13.1：

```
hbox->addSpacing(12L)
hbox->addWidget(Qt$QPushButton("d"))
```

我们在按钮 "c" 和新按钮 "d" 之间放置了十二像素的间隙。

两个小部件之间像弹簧一样可扩展的间距称为伸展量（stretch）。我们添加一个因子为 2.0 的伸展量，随后添加一个子按钮，当布局水平增长时，该按钮将被压在框的右侧：

```
hbox->addStretch(2)
hbox->addWidget(Qt$QPushButton("Help..."))
```

这只是添加带有某个伸展因子的不可见小部件的一种便捷方式。

## 撑块

有时有必要限制布局在垂直方向上的最小尺寸。对于水平框，这是高度。框布局为此目的提供了撑块：

```
hbox->addStrut(10)    # at least 10 pixels high
```

### 13.3 网格布局

QGridLayout 类提供网格布局，用于将其子小部件排列成行和列。为了说明网格布局，我们模拟了一个以文本区域小部件为中心的 GUI（图 13.2）。首先，我们使用 Qt 网格布局创建窗口：

```
window <- Qt$QWidget()
window$setWindowTitle("Layout example")
layout <- Qt$QGridLayout()
window$setLayout(layout)
```

当我们向网格布局添加子项时，需要指定从零开始的行和列索引：

```
layout$addWidget(Qt$QLabel("Entry:"), 0, 0)
layout$addWidget(Qt$QLineEdit(), 0, 1, rowspan = 1, colspan=2)
```

在第二次调用 addWidget 时，我们向行跨度和列跨度的可选参数传递值。这些分别是子项跨越的行数和列数。对于我们的第二行，我们添加一个带标签的组合框：

![](img/b954c997605e3b9e63bd4fa3699aae4a_264_0.png)

图 13.2：使用 QGridLayout 类模拟的布局。有三列和四个非同质行；此外，几个子组件跨越多个单元格。

```
layout$addWidget(Qt$QLabel("Choice:"), 1, 0)
layout$addWidget(Qt$QComboBox(), 1, 1)
```

第三列底部的三个单元格由一个子布局管理，在这里是一个垂直框布局。我们使用标签作为占位符，并设置框架样式使其突出：

```
layout$addLayout(sub_layout <- Qt$QVBoxLayout(), 1, 2, rowspan=3, colspan=1)
sub_layout$addWidget(label <- Qt$QLabel("Category\nSelector"))
label$setFrameStyle(Qt$QFrame$Box)
```

文本编辑小部件被添加到第三行第二列：

```
layout$addWidget(Qt$QLabel("Text:"), 2, 0, Qt$AlignTop)
layout$addWidget(edit <- Qt$QTextEdit(), 2, 1)
```

由于此小部件会扩展，我们将标签对齐到其单元格的顶部。否则，它将在垂直方向上居中。

最后，我们在第四行添加一个用于信息的空间：

```
layout$addWidget(label <- Qt$QLabel("More info:"), 3, 0, rowspan = 1, colspan = 2)
label$setSizePolicy(Qt$QSizePolicy$Fixed, Qt$QSizePolicy$Preferred)
label$setFrameStyle(Qt$QFrame$Box)
```

我们再次在标签周围绘制一个框架。默认情况下，框会扩展以填充两列的空间，但我们通过“固定”大小策略阻止此行为。

有许多参数控制行和列的大小和间距。这些概念同样适用于行和列，因此我们将讨论限制在列上，这并不失去一般性。最小宽度通过 setColumnMinimumWidth 设置。如果需要，实际最小宽度将增加，以满足列中小部件的最小宽度要求。如果分配给列的空间多于请求的空间，则额外空间将根据伸展因子分配。列伸展因子通过调用 setColumnStretch 方法设置。

由于我们的示例中未设置伸展因子，调整大小时分配给每行和每列的空间将相同。为了向文本区域分配额外空间，我们为第三行和第二列设置正伸展因子：

```
layout$setRowStretch(2, 1) # third row
layout$setColumnStretch(1, 1) # second column
```

由于它是唯一具有正伸展因子的项目，因此在调整父小部件大小时，它将是唯一扩展的小部件。

小部件之间的间距可以通过 spacing 属性在两个方向上设置，或使用 setHorizontalSpacing 或 setVerticalSpacing 为特定方向设置。默认值源自样式。

方法 itemAtPosition 返回指定行和列对应的 QLayoutItem 实例：

```
edit <- layout$itemAtPosition(0, 1)$widget()
```

item 方法的 widget 返回相应的小部件。移除小部件类似于框布局，使用 removeItem 或 removeWidget。方法 rowCount 和 columnCount 返回网格的尺寸。

### 13.4 表单布局

表单可以轻松使用网格布局排列，但 Qt 提供了一个方便的高级表单布局（QFormLayout），符合平台特定的约定。表单由若干行组成，每行有一个标签和一个输入小部件。我们创建一个表单并添加一些行来收集 dnorm 函数的参数：

```
window <- Qt$QWidget()
window$setWindowTitle("Wrapper for 'dnorm' function")
window$setLayout(layout <- Qt$QFormLayout())
apply(c("quantile", "mean", "sd"), function(statistic) {
    layout$addRow(statistic, Qt$QLineEdit())
})
layout$addRow(Qt$QCheckBox("log"))
```

前三次调用 addRow 采用字符串作为标签和文本输入框来输入数值。任何小部件都可以作为标签。字段可以是任何小部件或布局。最后一次调用 addRow 在行中仅放置一个小部件。与其他布局一样，我们可以调用 setSpacing 来调整行之间的间距。

要从布局中检索小部件，请调用 itemAt 方法，传递从零开始的行索引和所需小部件的角色。在这里，我们获取 quantile 参数的编辑框：

```
item <- layout$itemAt(0, Qt$QFormLayout$FieldRole)
quantile_edit <- item$widget()
```

### 13.5 框架

框架小部件 QGroupBox 通过在周围绘制边框并显示标题来对概念上相关的小部件进行分组。QGroupBox 常用于对单选按钮进行分组（示例见第 14.5 节）。标题存储在 title 属性中，可根据 alignment 属性对齐到左、右或中心。如果 checkable 属性为 TRUE，则可以通过点击伴随的复选按钮来切换内容对事件的敏感性。

### 13.6 分隔符

与框架一样，水平或垂直线也可用于在视觉上将小部件分隔为概念组。Qt 中没有显式的线或分隔符小部件。相反，我们配置更通用的小部件 QFrame，它在其子项周围绘制框架。有些违背直觉的是，框架可以采用线的形状：

```
separator <- Qt$QFrame()
separator$frameShape <- Qt$QFrame$HLine
```

这会产生一个水平分隔符。框架形状 Qt$QFrame$VLine 将产生一个垂直分隔符。

### 13.7 选项卡容器

选项卡容器由类 QTabWidget 提供：

```
notebook <- Qt$QTabWidget()
```

要创建页面，我们需要指定选项卡的标签以及页面激活时要显示的小部件：

```
notebook$addTab(Qt$QPushButton("page 1"), "page 1")
icon <- Qt$QIcon("small-R-logo.jpg")
notebook$addTab(Qt$QPushButton("page 2"), icon, "page 2")
```

如第二次调用 addTab 所示，我们可以提供一个图标显示在选项卡标签旁边。我们还可以为特定选项卡添加工具提示，使用从零开始的索引：

```
notebook$setTabToolTip(0, "This is the first page")
```

currentIndex 属性保存活动选项卡的从零开始的索引。

我们使第二个选项卡激活：

```
notebook$currentIndex <- 1
```

选项卡可以位于笔记本的四个边中的任何一边；这取决于 tabPosition 属性。默认情况下，选项卡在顶部，即“北”。我们将它们移到底部：

```
notebook$tabPosition <- Qt$QTabWidget$South
```

其他功能包括关闭按钮、通过拖放移动页面，以及当选项卡数量超过可用空间时的滚动按钮。我们启用所有这些功能：

```
notebook$tabsClosable <- TRUE
qconnect(notebook, "tabCloseRequested", function(index) {
    notebook$removeTab(index)
})
notebook$movable <- TRUE
notebook$usesScrollButtons <- TRUE
```

当点击关闭按钮时，我们需要连接到 tabCloseRequested 信号才能实际关闭选项卡。

## 示例 13.2：帮助页面浏览器

此示例展示了如何使用 QWebView 类创建帮助浏览器以显示网页。我们从该类使用的唯一方法是 setUrl。关键在于告知 browseURL 使用 R 函数打开网页，而不是默认系统浏览器。

```
qsetClass("HelpBrowser", Qt$QTabWidget, function(parent=NULL) {
    super(parent)
    #
    this$tabsClosable <- TRUE
    qconnect(this, "tabCloseRequested", function(index) {
        this$removeTab(index)
    })
    this$movable <- TRUE; this$usesScrollButtons <- TRUE
    #
    this$browser <- getOption("browser")
}
```



![](img/b954c997605e3b9e63bd4fa3699aae4a_268_0.png)

图 13.3: 一个示例，其中笔记本用于在 QWebView 实例中显示各种帮助页面。

```
options("browser" = function(url) openPage(url))
)
```

此类唯一的新方法是一个用于打开页面的方法。url 值由 R 的帮助系统生成。

```
setMethod("openPage", HelpBrowser, function(url) {
  tokens <- strsplit(url, "/")[[1]]
  tab_title <- sprintf("%s", tokens[length(tokens)-2],
                       tokens[length(tokens)])
  webview <- Qt$QWebView()
  webview$setUrl(Qt$QUrl(url))
  this$currentIndex <- addTab(webview, tab_title)
})
```

图 13.3 是通过以下调用创建的：

```
help_browser <- HelpBrowser()
help_browser$windowTitle <- "Help Browser example"
help_browser$show()
help_browser$raise()
##
options("help_type"="html")
help("mean")
help("boxplot")
```

通用小部件堆叠 有时，拥有一个一次只显示一个子小部件的小部件很有用，类似于 QTabWidget，但没有选项卡。无法隐藏 QTabWidget 的选项卡。相反，我们应该使用 QStackedWidget，它堆叠其子项，以便只有堆栈顶部的小部件可见。用户无法在子项之间切换；必须以编程方式完成。实际布局由 QStackedLayout 管理，如果只需要布局，则应直接使用它，例如，作为子布局。

### 13.8 滚动区域

有时小部件太大无法适应布局，因此必须部分显示。此时滚动条允许用户调整小部件的可见部分。经常变得太大的小部件包括表格、列表和文本编辑窗格。这些继承自 QAbstractScrollArea，因此无需用户特别关注即可原生提供滚动条。偶尔，我们面对的是缺乏此类支持的小部件，因此需要显式地将小部件嵌入 QScrollArea。这在显示图形和图像时经常发生。为了演示，我们将创建一个简单的可缩放图像查看器。用户可以放大和缩小，并使用滚动条在图像上平移。首先，我们将图像放在标签中并将其添加到标签区域：

```
image <- Qt$QLabel()
image$pixmap <- Qt$QPixmap("someimage.png")
scroll_area <- Qt$QScrollArea()
scroll_area$setWidget(image)
```

接下来，我们定义一个用于放大图像的函数：

```
zoomImage <- function(x = 2.0) {
    image$resize(x * image$pixmap$size())
    updateScrollBar <- function(sb) {
        sb$value <- x * sb$value + (x - 1) * sb$pageStep / 2
    }
    updateScrollBar(scroll_area$horizontalScrollBar())
    updateScrollBar(scroll_area$verticalScrollBar())
}
```

值得注意的是，我们使用 * 函数缩放像素图的大小，qtbase 将其转发到 QSize 对象上的相应方法。更新滚动条也有些棘手，因为它们的值对应于左上角，而我们希望保持中心点不变。我们将调用 zoomImage 函数的接口留给感兴趣的读者作为练习。

滚动区域的几何特征是，在滚动条末端之间的角落有一个空白空间。要在角落放置小部件，请将其传递给 setCornerWidget 方法。

### 13.9 分割窗口

QSplitter 是一个分割窗格小部件，一个在其子项之间拆分空间的容器，带有可拖动的分隔符以调整空间分配的平衡。

与 GTK+ 中的 GtkPaned 不同，子窗格的数量没有限制。我们使用 addWidget 添加三个：

```
splitter <- Q$QSplitter()
splitter$addWidget(Q$QLabel("One"))
splitter$addWidget(Q$QLabel("Two"))
splitter$addWidget(Q$QLabel("Three"))
```

方向可以通过 setOrientation 动态调整。

```
splitter$setOrientation(Qt$Qt$Vertical)
```

除了使用鼠标调整空间分配外，我们还可以通过 setSizes 方法以编程方式调整大小：

```
splitter$setSizes(c(100L, 200L, 300L))
```

如果需要，我们可以连接到 splitterMoved 信号。回调接收移动的句柄位置及其索引。

本章介绍了 Qt 提供的一些基本对话框和小部件。连同布局，这些构成了大多数用户界面的基础。下一章将介绍通常充当独立数据模型视图的更复杂的小部件。

### 14.1 对话框

Qt 实现了常规的高级对话框，包括用于打印、选择文件、选择颜色以及最有用的向用户发送简单消息和输入请求的对话框。我们首先介绍消息和输入对话框。随后讨论 Qt 中用于实现自定义对话框和向导的基础架构。最后，我们简要介绍一些其余的高级对话框，例如文件选择器。

### 消息对话框

Qt 中的所有对话框都派生自 QDialog。消息对话框 QMessageBox 向用户传达文本消息。对话框底部有一组按钮，每个按钮代表一种可能的响应。通常，消息类型由图标指示。如果有额外详细信息，对话框提供让用户查看它们的选项。

Qt 提供两种创建消息框的方式（图 14.1）。最简单的方法是调用静态便捷方法来发布常见类型的消息，包括警告和简单问题。稍后描述的替代方法涉及多个步骤，以牺牲便利性为代价提供更多控制。这里我们采用简单路径来呈现警告对话框：

```
response <- Qt$QMessageBox$warning(parent = NULL,
title = "Warning!", text = "Warning message...")
```

此调用将阻塞程序流程，直到用户响应，并返回被单击按钮的标准标识符。每种按钮类型对应一种固定的响应类型。标准按钮/响应代码列在 QMessageBox::StandardButton 枚举中。在此例中，只有一个按钮，"QMessageBox$Ok"。该对话框是模态的，这意味着用户在响应之前无法与“父”窗口交互。如果父项为 NULL，如本例所示，则所有窗口的输入都被阻塞。指定父项会自动将对话框定位在其父项附近，如果父项被销毁，对话框也会被销毁。其他参数指定可用的按钮/响应和默认响应。我们依赖于这些的默认值。

![](img/b954c997605e3b9e63bd4fa3699aae4a_272_0.png)

图 14.1: 消息对话框。左侧使用便捷静态方法创建，右侧使用 QMessageBox 方法创建，包含更多细节。

为了更好地控制对话框的外观和行为，我们可以采取更循序渐进的路径。这里，我们构建一个 QMessageBox 实例。在构建时可以指定多个属性。以下是构建警告对话框的示例：

```
dialog <- Qt$QMessageBox(icon = Qt$QMessageBox$Warning,
         title = "Warning",
         text = "Warning text...",
         buttons = Qt$QMessageBox$Ok,
         parent = NULL)
```

此调用引入了 icon 属性，它是 QMessageBox::Icon 枚举中的代码，用于标识标准的可主题化图标。图标还暗示消息类型，就像按钮暗示响应类型一样。我们还需要使用 "buttons" 参数指定可能的响应。

我们的对话框已经足够完整可以显示。但是，我们有机会指定更多属性。其中最有用的两个是 informativeText 和 detailedText：

```
dialog$informativeText <- "Less important warning information"
```

```
dialog$detailedText <- "Extra details most do not care to see"
```

两者都提供逐级详细的额外文本信息。informativeText 将呈现为相对于实际消息文本的次要内容。要显示 detailedText，用户需要与对话框中的控件交互。一个示例是警告的堆栈跟踪。

指定所需属性后，将显示对话框。显示对话框的方法取决于对话框是否应为模态。模态对话框使用 exec 方法显示。

```
dialog$exec() # returns response code
```

[1] 1024

正如其名称所暗示的，exec 执行一个循环，将阻塞直到用户响应。与静态便捷方法一样，返回值指示按钮/响应。

要呈现非模态对话框，我们首先需要注册响应监听器，因为响应将异步到达：

```
qconnect(dialog, "finished", function(response) {
 dialog$close()
})
```

有几个信号指示用户响应，包括 "finished"、"accepted" 和 "rejected"。最通用的是 "finished"，它将按钮/响应代码作为其唯一参数传递。

最后，我们使用以下命令显示、提升和激活对话框：

```
dialog$show()
dialog$raise()
dialog$activateWindow()
```

模态对话框可以是窗口模态（Qt$Qt$WindowModal），其中对话框阻止对其祖先窗口的所有访问，或应用程序模态（Qt$Qt$ApplicationModal），默认值，其中所有窗口都被阻塞。要指定模态类型，请调用 setWindowModality。

总结一下，我们展示一个支持多个响应的通用消息框：

```
dialog <- Qt$QMessageBox()
dialog$windowTitle <- "[This space for rent]"
dialog$text <- "This is the main text"
dialog$informativeText <- "This should give extra info"
dialog$detailedText <- "And this provides\neven more detail"
dialog$icon <- Qt$QMessageBox$Critical
dialog$standardButtons <- Qt$StandardButtons$Cancel - Qt$QMessageBox$Ok
## 'Cancel' instead of 'OK' is the default
```



![](img/b954c997605e3b9e63bd4fa3699aae4a_274_0.png)

![](img/b954c997605e3b9e63bd4fa3699aae4a_274_1.png)

![](img/b954c997605e3b9e63bd4fa3699aae4a_274_2.png)

图 14.2: Qt 为输入对话框提供了三个静态构造函数，使从用户那里收集整数、选择或文本变得简单直接。

```
dialog$setDefaultButton(Qt$QMessageBox$Cancel)
##
if(dialog$exec() == Qt$QMessageBox$Ok())
print("Ok")
```

## 输入对话框

QInputDialog 类提供了一种从用户那里收集信息的便捷方式，在一定意义上是 QMessageBox 的逆操作。可能的输入模式包括从列表中选择值或输入文本或数字。默认情况下，输入对话框由一个输入控件、一个图标和两个按钮组成：“确定”和“取消”（图 14.2）。

与 QMessageBox 类似，我们可以通过调用静态便捷方法或构造实例并在显示前对其进行配置来显示 QInputDialog。我们演示前一种方法，用于请求文本输入的对话框：

```
text <- Qt$QInputDialog$getText(parent = NULL,
    title = "Gather text",
    label = "Enter some text")
```

返回值是输入的字符串，如果用户取消了对话框，则为 NULL。其他参数允许我们指定初始文本并覆盖输入模式，例如，用于密码样式的输入。

我们也可以显示一个用于整数输入的对话框。这里，我们要求用户输入 1 到 10 之间的偶数整数：

```
even_integer <- Qt$QInputDialog$getInt(parent = NULL,
    title = "Gather integer",
    label = "Enter an integer from 1 to 10",
    value = 0, min = 2, max = 10, step = 2)
```

数字使用带边界的旋转框选择。要请求实数值，请改用 Qt$QInputDialog$getDouble。

最后一种输入类型是从选项列表中选择一个选项：

![](img/b954c997605e3b9e63bd4fa3699aae4a_275_0.png)

图 14.3: 对话框按钮框及其在 Mac OS X 和 Linux 下的实现。

```
item <- Qt$QInputDialog$getItem(parent = NULL,
                      title = "Select item",
                      label = "Select a letter",
                      items = LETTERS, current = 17)
```

对话框包含一个填充了大写字母的组合框。初始选择是基于 0 的索引 17，即字母 "R"。将返回所选字符串。
QInputDialog 有许多选项无法通过静态便捷方法之一指定。这些选项标志列在 QInputDialog$QInputDialogOption 枚举中，包括隐藏“确定”和“取消”按钮以及使用列表小部件而不是组合框来选择项目。如果需要此类控制，我们必须显式构造一个对话框实例，对其进行配置，执行它，并检索所选项目。

```
dialog <- Qt$QInputDialog()
dialog$setWindowTitle("Select item")
dialog$setLabelText("Select a letter")
dialog$setComboBoxItems(LETTERS)
dialog$setTextValue(LETTERS[18])
dialog$setOptions(Qt$QInputDialog$UseListViewForComboBoxItems)
```

```
if (dialog$exec())
  print(dialog$textValue())
```

```
[1] "Q"
```

## 按钮框

在讨论自定义对话框之前，我们首先介绍 QDialogButtonBox 实用程序，以一种一致且跨平台的方式排列对话框按钮。对话框通常具有因桌面环境而异的标准按钮位置。QDialogButtonBox 是一个按钮容器，它根据平台约定排列其子项。我们将一些标准按钮放入按钮框中：

```
btn_box <- Qt$QDialogButtonBox(Qt$QDialogButtonBox$Ok |
Qt$QDialogButtonBox$Cancel |
Qt$QDialogButtonBox$Help)
```

图 14.3 显示了按钮在两种不同操作系统上的显示方式。要指示所需的按钮，我们传递 QDialogButtonBox$StandardButton 枚举中的标志组合。每个标准按钮代码都隐含一个默认标签和角色，取自 QDialogButtonBox$ButtonRole 枚举。在上面的示例中，我们添加了一个标准 Ok 按钮，标签为“OK”（取决于语言），角色为 AcceptRole。Cancel 按钮具有适当的标签和 CancelRole 作为其角色。图标也会显示，具体取决于平台和主题。使用标准按钮的好处包括便利性、标准化、平台一致性和标签的自动翻译。

要响应用户输入，我们可以直接连接到给定按钮上的 clicked 信号。然而，连接到高级按钮框信号之一通常更方便，这些信号包括：accepted，当单击具有 AcceptRole 或 YesRole 的按钮时发出；rejected，当单击具有 RejectRole 或 NoRole 的按钮时发出；helpRequested；或者 clicked，当单击任何按钮时发出。对于最后一个信号，回调会传递按钮对象。

```
qconnect(btn_box, "accepted", function() message("accepted"))
qconnect(btn_box, "rejected", function() message("rejected"))
qconnect(btn_box, "helpRequested", function() message("help"))
qconnect(btn_box, "clicked",
function(button) message(button$text))
```

第一个添加了 AcceptRole 角色的按钮被设为默认按钮。要覆盖此设置，需要使用 addButton 添加默认按钮，并在返回的按钮对象上设置 default 属性。

## 自定义对话框

Qt 中的每个对话框都继承自 QDialog，我们可以利用它来构建自己的自定义对话框。一种方法是构造 QDialog 的实例并将任意小部件添加到其布局中。但是，我们建议另一种方法：扩展 QDialog 或其派生类之一，并在子类中实现自定义功能。这更正式地封装了自定义对话框的状态和行为。我们通过构造一个请求用户输入日期的对话框来演示子类方法。我们首先定义我们的类及其构造函数：

```
qsetClass("DateDialog", Qt$QDialog,
function(parent = NULL) {
super(parent=parent)
setWindowTitle("Choose a date")
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_277_0.png)

图 14.4: 一个自定义对话框，嵌入了带有 QDialog 实例的日期选择小部件。

```
this$calendar <- Qt$QCalendarWidget()
#
btn_box <-
Qt$QDialogButtonBox(Qt$QMessageBox$Cancel |
Qt$QMessageBox$Ok)
qconnect(btn_box, "accepted",
function() {
this$setResult(Qt$QMessageBox$Ok)
})
qconnect(btn_box, "rejected",
function() this$close())
#
layout <- Qt$QVBoxLayout()
supply(list(calendar, btn_box), layout$addWidget)
setLayout(layout)
)
```

我们的对话框由一个日历组成，由 QCalendarWidget 实现，以及一组由 QDialogButtonBox 组织的响应按钮。日历作为实例上的字段存储，以便在请求时检索所选日期。

我们定义一个获取当前选定日期的方法：

```
qsetMethod("selectedDate", DateDialog,
function(x) calendar$selectedDate$toString())
```

DateDialog 可以像任何其他 QDialog 一样执行：

```
date_dialog <- DateDialog()
if (date_dialog$exec())
message(date_dialog$selectedDate())
```

## 向导

QWizard 实现了一个向导——一个多页对话框，引导用户完成顺序的、可能是分支的过程。向导由页面组成，每个页面都有一个一致的界面，通常包括用于在页面之间前后移动的按钮。QWizard 的外观和感觉与平台约定一致。

我们创建一个向导对象并设置其标题：

```
wizard <- Qt$QWizard()
wizard$setWindowTitle("A wizard")
```

每个页面由 QWizardPage 表示。我们创建一个用于请求用户年龄的页面，并将页面添加到向导中：

```
get_age_page <- Qt$QWizardPage(wizard)
get_age_page$setTitle("What is your age?")
layout <- Qt$QFormLayout()
get_age_page$setLayout(layout)
layout$addRow("Age", age <- Qt$QLineEdit()))
wizard$addPage("get_age_page")
```

添加了两个更多页面：

```
get_toys_page <- Qt$QWizardPage(wizard)
get_toys_page$setTitle("What toys do you like?")
layout <- Qt$QFormLayout()
get_toys_page$setLayout(layout)
layout$addRow("Toys", toys <- Qt$QLineEdit()))
wizard$addPage("get_toys_page")
```

```
get_games_page <- Qt$QWizardPage(wizard)
get_games_page$setTitle("What games do you like?")
layout <- Qt$QFormLayout()
get_games_page$setLayout(layout)
layout$addRow("Games", games <- Qt$QLineEdit()))
wizard$addPage("get_games_page")
```

最后，我们通过调用其 exec 方法运行向导：

```
response <- wizard$exec()
if (response)
message(toys$text)
```

## 文件和目录选择对话框

QFileDialog 默认允许用户使用平台原生文件对话框选择文件和目录。与其他对话框一样，有静态方法可用于创建带有标准选项的对话框。这些是 "getOpenFileName",


"getOpenFileNames", "getExistingDirectory", 和 "getSaveFileName"。

要打开一个文件名，我们会有：

```
filename <- Qt$QFileDialog$getOpenFileName(NULL,
"Open a file...", getwd())
```

它们都以父组件、标题和目录作为初始参数。其他参数允许我们设置过滤器等。对于基本用途，它们几乎和 R 的 file.choose() 函数一样易于使用。如果选中了文件，filename 将包含文件的完整路径；否则它将为 NULL。

要允许多选，请调用该方法的复数形式：

```
filenames <- Qt$QFileDialog$getOpenFileNames(NULL,
"Open file(s)...", getwd())
```

要选择用于保存的文件名，我们有：

```
filename <- Qt$QFileDialog$getSaveFileName(NULL,
"Save as...", getwd())
```

要选择目录，

```
dirname <- Qt$QFileDialog$getExistingDirectory(NULL,
"Select directory", getwd())
```

要按文件扩展名指定过滤器，我们使用“名称过滤器”。名称过滤器的形式为 Description (*.ext *.ext2)，不带逗号，这将匹配扩展名为 .ext 或 .ext2 的文件。可以通过用两个分号分隔多个过滤器来使用。例如，这将是 R 用户的自然过滤器：

```
name_filter <- paste("R files (*.R *.Rdata)",
"Sweave files (*.Rnw)",
"All files (*.*)",
sep=";")
```

filenames <- Qt$QFileDialog$getOpenFileNames(NULL,
"Open file(s)...", getwd(), name_filter)

尽管静态函数提供了大部分功能，但要完全配置对话框，可能需要显式构造和操作对话框实例。静态方法中不可用的选项示例包括历史记录（之前选中的文件名）、侧边栏快捷方式 URL 以及基于低级文件属性（如权限）的过滤器。

### 示例 14.1：文件对话框

我们构建一个用于打开 R 相关文件的对话框，使用上面选择的目录名作为历史记录：

```
dialog <- Qt$QFileDialog(NULL, "Choose an R file", getwd(),
name_filter)
dialog$fileMode <- Qt$QFileDialog$ExistingFiles
dialog$setHistory(dirname)
```

对话框的执行方式与其他对话框相同。要获取指定的文件，请调用 selectedFiles：

```
if(dialog$exec())
print(dialog$selectedFiles())
```

### 其他选择器

Qt 提供了几种用于选择特定类型项目的其他对话框类型。这些包括用于选择颜色的 QColorDialog 和用于选择字体的 QFontDialog。这些特殊情况的对话框在此不再进一步讨论。

### 14.2 标签

如前面许多示例所示，Qt 中的基本标签是 QLabel 类的实例。Qt 中的标签是显示静态文本和图像的主要方式。文本标签最常见，构造函数接受一个文本字符串，可以是纯文本，也可以是用于富文本的 HTML。这里我们使用 HTML 来显示红色文本：

```
label <- Qt$QLabel("<font color="red">Red</font>")
```

默认情况下，QLabel 会猜测字符串是富文本还是纯文本。在上面的示例中，富文本格式是从标记中识别出来的。textFormat 属性可以覆盖此行为。

标签文本存储在 text 属性中。与文本布局相关的属性包括对齐方式、缩进（以像素为单位）、边距和自动换行。

### 14.3 按钮

如我们所见，Qt 中的普通按钮由 QPushButton 创建，它从 QAbstractButton（按钮的通用基类）继承了大部分功能。我们创建一个简单的“Ok”按钮：

```
button <- Qt$QPushButton("Ok")
```

与其他小部件一样，按钮可以被禁用，以便用户无法按下它：

```
button$enabled <- FALSE
```

这对于防止用户尝试执行不适用于应用程序当前状态的命令很有用。Qt 会更改渲染小部件（包括图标）以指示禁用状态。

### 信号

单击或以其他方式调用推送按钮时，通常会执行某个命令。QAbstractButton 类提供了 clicked 信号（按钮被激活时），以及 pressed 和 released 信号来跟踪按钮的按下和释放。例如，要用简单消息响应，我们可以有：

```
qconnect(button, "clicked", function() message("Ok clicked") )
```

### 图标和位图

按钮通常会装饰一个图标，作为按钮用途的视觉指示器。QIcon 类表示图标。可以为不同的大小和显示模式（正常、禁用、激活、选中）定义图标；然而，这通常不是必需的，因为 Qt 会根据需要调整图标。如我们所见，Qt 会自动将适当的图标添加到对话框中的标准按钮。直接使用 QPushButton 时，没有这种便利。对于我们的“Ok”按钮，我们可以从文件添加一个图标：

```
icon_file <- system.file("images/ok.gif", package="gWidgets")
button$icon <- Qt$QIcon(icon_file)
```

但是，一般来说，这与当前样式不一致。相反，我们需要从 QStyle 获取图标：

```
style <- Qt$QApplication$style()
button$icon <- style$standardIcon(Qt$QStyle$SP_DialogOkButton)
```

QStyle::StandardPixmap 枚举列出了样式应提供的所有可能图标。在上面的示例中，我们传递了对话框中“Ok”按钮的键。

我们也可以从 QPixmap 对象中的图像数据创建 QIcon。QPixmap 以高效于屏幕显示的方式存储图像。我们可以从文件加载位图，或创建空白图像并使用 Qt 绘图 API（本书不讨论）在其上绘制。另外，使用 qtutils 包，我们可以使用 R 图形引擎绘制位图。例如，以下代码使用 ggplot2 生成表示直方图的图标。首先，我们创建 Qt 图形设备（参见第 14.10 节）并使用 grid 绘制图标：

```
require(qtutils)
device <- QT()
grid::grid.newpage()
grid::grid.draw(ggplot2:::GeomHistogram$icon())
```

QPixmap 不应与 QImage 混淆，QImage 针对图像操作进行了优化，或者与基于矢量的 QPicture 混淆。

接下来，我们创建空白位图并将设备渲染到附加到位图的绘图上下文中：

```
pixmap <- Qt$QPixmap(device$sizeToSize())
pixmap$fill()
painter <- Qt$QPainter()
painter$begin(pixmap)
device$render(painter)
painter$end()
```

最后，我们在按钮中使用图标：

```
button <- Qt$QPushButton("Histogram")
button$setIcon(Qt$QIcon(pixmap))
```

### 14.4 复选框

QCheckBox 类实现了复选框。与 QPushButton 类一样，QCheckBox 扩展了 QAbstractButton。因此，QCheckBox 继承了 clicked、pressed 和 released 信号，并添加了 stateChanged 信号。

我们使用以下代码创建一个复选框以供演示：

```
checkbox <- Qt$QCheckBox("Option")
```

checked 属性指示按钮是否被选中：

```
checkbox$checked
```

```
[1] FALSE
```

有时，复选框具有既非选中也非未选中的不确定状态很有用。要启用此功能，请将 tristate 属性设置为 TRUE。在这种情况下，我们需要调用 checkState 方法来确定状态，因为它不再是布尔值，而是来自 Qt::CheckState 枚举。

每当按钮的选中状态发生变化时，就会发出 stateChanged 信号：

```
qconnect(checkbox, "stateChanged", function(state) {
  if (state == Qt$Qt$Checked)
    message("checked")
})
```

参数来自 Qt::CheckState 枚举；它不是逻辑向量。

### 复选框组

复选框和其他类型的按钮通常自然地分组为逻辑单元。框架小部件 QGroupBox 适用于以视觉方式表示这种分组。但是，QGroupBox 可以容纳任何类型的小部件，因此它没有按钮组的高级概念。QButtonGroup 对象（不是小部件）通过在幕后正式化按钮分组来填补这一空白。

为了演示（图 14.5），我们将构建一个按因子水平过滤数据集的界面。常见的设计是让每个因子水平对应组中的一个复选按钮。在我们的示例中，我们取 MASS 包的 Cars93 数据集中的 cylinders 变量。首先，我们创建 QGroupBox 作为按钮的容器：

```
window <- Qt$QWidget()
group_box <- Qt$QGroupBox("Cylinders:")
layout <- Qt$QVBoxLayout()
window$setLayout(layout)
```

接下来，我们创建按钮组：

```
btn_group <- Qt$QButtonGroup()
btn_group$setExclusive <- FALSE
```

默认情况下，按钮是互斥的，如单选按钮组。我们通过将 exclusive 属性设置为“FALSE”来禁用上述行为。

我们为“Cylinders”变量的每个水平添加一个按钮，同时添加到按钮组和组框小部件的布局中：

```
data(Cars93, package="MASS")
cylinders <- levels(Cars93$Cylinders)
sapply(seq_along(cylinders), function(i) {
    button <- Qt$QCheckBox(sprintf("%s Cylinders", cylinders[i]))
    layout$addWidget(button)
    btn_group$addButton(button, i)
})




sapply(btn_group$buttons(),
function(button) button$checked <- TRUE)

每个按钮最初都是选中的。（buttons 方法返回受管理按钮的列表。）

可以通过 removeButton 移除按钮，此时需指定按钮对象（而非其索引）以进行移除。

此处，我们获取组中的按钮并查询其选中状态：

```
checked <- sapply(btn_group$buttons(), function(i) i$checked)
if(any(checked)) {
  checked_cyls <- Cars93$Cylinders %in% cylinders[checked]
  message(sprintf("You've selected %d cases", sum(checked_cyls)))
}
```

按钮组发出与 QAbstractButton 类平行的信号（特别是 buttonClicked 信号，但也包括 buttonPressed 和 buttonReleased）。通过向 buttonClicked 信号附加回调，当组中任何按钮被点击时，我们都会收到通知：

```
qconnect(btn_group, "buttonClicked(QAbstractButton*)",
  function(button) {
    msg <- sprintf("Level '%s': %s", button$text, button$checked)
    message(msg)
  })
```

### 14.5 单选按钮组

另一种可选按钮是单选按钮 QRadioButton。单选按钮始终属于一个组，且组内同一时间只能有一个单选按钮被选中（它们是互斥的）。延续我们的筛选示例（图 14.5），我们创建多个单选按钮，用于为 "Cars93" 数据集中的 "Weight" 变量选择一个范围：

```
window <- Qt$QGroupBox("Weight:")
radio_buttons <-
  list(Qt$QRadioButton("Weight < 3000", window),
    Qt$QRadioButton("3000 <= Weight < 4000", window),
    Qt$QRadioButton("4000 <= Weight", window))
```

在上述代码中，我们向构造函数指定了父对象以对对象进行分组。排列单选按钮的最简单方式是将它们放入同一个布局中：

```
layout <- Qt$QVBoxLayout()
window$setLayout(layout)
sapply(radio_buttons, layout$addWidget)
radio_buttons[[1]]$setChecked(TRUE)
```

2 有关为何需要 (QAbstractButton*) 的说明，请参见第 12.6 节。

与 QAbstractButton 的任何其他派生类一样，选中状态存储在 checked 属性中：

```
radio_buttons[[1]]$checked
```

```
[1] TRUE
```

当按钮被选中或取消选中时，会发出按钮的 toggled 信号：

```
sapply(radio_buttons, function(button) {
  qconnect(button, "toggled", function(checked) {
    if(checked) {
      message(sprintf("You checked %s.", button$text))
    }
  })
})
```

如上所述，将单选按钮放在列表中管理通常不方便且难以维护。相反，我们可以让 QButtonGroup 实例来管理单选按钮：

```
btn_group <- Qt$QButtonGroup()
sapply(radio_buttons, btn_group$addButton)
```

由于我们的按钮组是互斥的，可以通过 checkedButton() 方法查询当前选中的按钮：

```
btn_group$checkedButton()$text
```

```
[1] "Weight < 3000"
```

同样，我们可以在按钮组上监听事件，而非像上面那样在每个单选按钮上监听。这种策略使添加（或移除）项目变得容易得多，尽管我们需要同时向布局和按钮组添加（或从中移除）项目。

### 14.6 组合框

组合框允许从下拉选项列表中进行单选。本节将介绍 QComboBox 的基本用法。这包括使用字符串列表填充菜单，并可选择通过关联的文本输入框允许任意输入。关于从独立数据模型派生菜单的更复杂方法，请参见第 15.3 节。

![](img/b954c997605e3b9e63bd4fa3699aae4a_286_0.png)

图 14.6：表单布局中的两个组合框。

本示例展示了一个列出美国地区的组合框如何更新另一个列出该地区州份的组合框（图 14.6）。首先，我们准备一个包含各州名称、地区和人口的 data.frame，并按地区拆分该 data.frame：

```
df <- data.frame(name=state.name, region=state.region,
population=state.x77[, 'Population'],
stringsAsFactors=FALSE)
states_by_region <- split(df, df$region)
```

我们创建组合框，并用地区列表填充地区组合框：

```
state_combo <- Qt$QComboBox()
region_combo <- Qt$QComboBox()
region_combo$addItems(names(states_by_region))
```

addItems 方法接受一个字符向量选项，是用简单字符串列表填充组合框的最便捷方式。

要获取值，currentText 属性保存当前文本，而 currentIndex 属性指示当前选中项目的索引：

```
region_combo$currentText
[1] "Northeast"
```

```
region_combo$currentIndex # 0-based
[1] 0
```

将其设置为 -1，可清除选择。

```
region_combo$currentIndex <- -1
```

要响应当前索引的变化，我们连接到 activated 信号：

```
qconnect(region_combo, "activated(int)", function(index) {
state_combo$clear()
state_combo$addItems(states_by_region[[index+1]]$name)
})
```

我们的处理程序会根据选中的地区（由 0-based 的 “index” 指示）重置州份组合框。最后，我们将小部件放入表单布局中：

```
window <- Qt$QGroupBox("Two combo boxes")
layout <- Qt$QFormLayout()
window$setLayout(layout)
layout$addRow("Region:", region_combo)
layout$addRow("State:", state_combo)
layout$fieldGrowthPolicy <- Qt$QFormLayout$AllNonFixedFieldsGrow
```

要允许用户输入菜单中不存在的值，可以将 editable 属性设置为 TRUE。但在我们的示例中这样做并不合理。

### 14.7 滑块和旋转框

滑块和旋转框是用于从一系列值中进行选择的类似小部件。滑块营造出从连续范围中选择的错觉，而旋转框则提供离散选择。然而，两者的底层都是等差数列。我们的示例将同时包含这两个小部件，并将其同步以指定单个范围。滑块允许在范围内快速移动，而旋转框最适合进行微调。

### 滑块

滑块由 QSlider 实现，它是 QAbstractSlider 的子类。该类仅允许从整数值中选择。我们创建一个实例并指定范围的边界：

```
slider <- Qt$QSlider()
slider$minimum <- 0
slider$maximum <- 100
```

我们还可以自定义步长：

```
slider$singleStep <- 1
slider$pageStep <- 5
```

单步是指按下方向键之一的效果，而按下“Page Up/Down”会按 pageStep 调整滑块。

当前光标位置由 value 属性给出；我们将其设置为范围的中间：

```
slider$value
```

```
[1] 0
```

```
slider$value <- 50
```

滑块有多个外观属性。我们将滑块设置为水平方向（垂直为默认方向），并将刻度标记放在滑块下方，每十个值一个标记：

```
slider$orientation <- Qt$Qt$Horizontal
slider$tickPosition <- Qt$Qt$Slider$TicksBelow
slider$tickInterval <- 10
```

每当 value 属性被修改时，就会发出 valueChanged 信号。示例将在介绍旋转框后给出。

### 旋转框

有几种旋转框类：QSpinBox（用于整数）、QDoubleSpinBox 和 QDateTimeEdit。它们都源自共同基类 QAbstractSpinBox。由于我们的滑块是整数值，此处将介绍 QSpinBox。配置 QSpinBox 的过程与 QSlider 大致相同：

```
spinbox <- Qt$QSpinBox()
spinbox$minimum <- slider$minimum
spinbox$maximum <- slider$maximum
spinbox$singleStep <- slider$singleStep
```

旋转框没有“pageStep”。由于我们要传达百分比，因此将“%”指定为旋转框文本的后缀：

```
spinbox$suffix <- "%"
```

也可以设置前缀。

QSlider 和 QSpinBox 在值变化时都会发出 valueChanged 信号。我们在两个小部件上都连接到该信号，以保持它们同步：

```
f <- function(value, obj) obj$value <- value
qconnect(spinbox, "valueChanged", f, user.data = slider)
qconnect(slider, "valueChanged", f, user.data = spinbox)
```

我们将另一个小部件作为用户数据传递，以便一个小部件的状态变化会转发到另一个小部件。避免了竞争条件，因为 valueChanged 仅在值实际变化时才会发出。





### 14.8 单行文本

如前示例所示，用于输入或显示单行文本的小部件由 QLineEdit 类提供：

```
edit <- Qt$QLineEdit("Initial contents")
```

text 属性保存当前值：

```
edit$text
```

```
[1] "Initial contents"
```

这里我们选择文本，以便在用户开始输入时覆盖初始内容：

```
edit$setSelection(start = 0, length = nchar(edit$text))
```

```
edit$selectedText
```

```
[1] "Initial contents"
```

如果 dragEnabled 为 TRUE，则选定的文本可以拖放到相应的目标上。

默认情况下，行编辑器显示输入的字符。echoMode 属性指定了其他可用的回显模式。例如，QLineEdit$Password 模式将表现为密码输入，仅回显星号。

在 Qt 4.7 及更高版本中，我们可以指定占位符文本，当输入框为空且未聚焦时，该文本会填充在其中。通常，此文本向用户指示输入框的预期内容：

```
edit$text <- ""
edit$setPlaceholderText("Enter some text here")
```

当用户提交编辑（通常通过按回车键）且输入已验证时，会发出 editingFinished 信号：

```
qconnect(edit, "editingFinished", function() {
  message("Entered text: ", edit$text, "")
})
```

要响应任何编辑而无需等待其提交，需要连接到 textEdited 信号。新输入的文本将传递给回调函数。

selectionChanged 信号报告选择变化。

### 完成

使用 QCompleter 框架，当文本输入到 QLineEdit 中时，可以显示可能单词的列表以供补全。

### 示例 14.2：实现 Qt 类和方法的补全

本示例展示了补全如何帮助探索 Qt 库的类和命名空间。表单布局排列了两个行编辑小部件——一个用于收集类名，另一个用于方法和属性名称。请参见图 14.8，查看此小部件示例嵌入到网页中的情况。

```
class_browser <- Qt$QWidget()
layout <- Qt$QFormLayout()
class_browser$setLayout(layout)
layout$addRow("Class name", class_edit <- Qt$QLineEdit())
layout$addRow("Method name", method_edit <- Qt$QLineEdit())
```

接下来，我们为类条目构建补全器，列出 "Qt" 环境的组件，并附带 1s：

```
class_completer <- Qt$QCompleter(ls(Qt))
class_edit$setCompleter(class_completer)
```

方法的补全取决于类。因此，我们在类名编辑完成后更新补全：

```
qconnect(class_edit, "editingFinished", function() {
  class_name <- class_edit$text()
  if(class_name == "") return()
  class_object <- get(class_name, envir = Qt)
  if(!is.null(class_object)) {
    method_completer <- Qt$QCompleter(ls(class_object()))
    method_edit$setCompleter(method_completer)
  }
})
```

### 掩码和验证

QLineEdit 提供了多种限制和验证用户输入的方法。maxLength 属性限制允许字符的数量。除此之外，还有两种验证输入的机制：掩码和 QValidator。输入掩码便于将输入限制为简单模式。例如，我们可以强制输入符合美国社会安全号码的模式：

```
edit$InputMask <- "999-99-9999"
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_291_0.png)

图 14.7：用于收集 read.csv 调用参数的对话框。

有关输入掩码格式的完整说明，请参阅 QLineEdit 的 API 文档。

如示例 12.2 所示，QValidator 是一种更通用的验证机制，其中小部件中的值在提交前由验证器进行检查。

### 示例 14.3：用于调用 read.csv 的对话框

在以下示例中，我们说明了本章讨论的一些小部件和对话框，该示例收集通过 read.csv 将文件导入 R 所需的参数。图 14.7 显示了完成的 GUI。我们使用表单布局来组织控件，但首先需要定义它们。

我们使用下面的命名列表来存储控件：

```
controls <- list()
controls$file <- Qt$QPushButton("click to select...")
##
controls$header <- Qt$QCheckBox()
controls$header$setChecked(TRUE)    # no name
##
controls$sep <- Qt$QComboBox()
controls$sep$addItems(sprintf("%s", c("'", '"', ";", ",", "\\t")))
controls$sep$setEditable(TRUE)
##
controls$quote <- Qt$QLineEdit(""")
##
controls$fill <- Qt$QCheckBox()
controls$fill$setChecked(TRUE)
```

列表的名称将成为相应控件关联的标签。文件选择了一个按钮，我们稍后将使用它打开文件选择对话框。否则，控件与 read.csv 的参数之间有相当明显的映射。

为了说明单选按钮，我们使用一组单选按钮来选择注释字符参数。这里我们将容器存储在列表中，并创建一个单独的（全局）变量来保存单选按钮小部件本身。

```
controls$comment.char <- Qt$QGroupBox() # container
comment.char <- lapply(sprintf("%s", c("", "#", "%")),
Qt$QRadioButton, controls$comment.char)
comment.char[[1]]$setChecked(TRUE)
## manage
comment.char.bg <- Qt$QButtonGroup()
apply(comment.char, comment.char.bg$addButton)
## layout
layout <- Qt$QVBoxLayout()
controls$comment.char$setLayout(layout)
apply(comment.char, layout$addWidget)
```

变量名使用一个简单的行编辑小部件，我们向其中添加了一个说明性占位符。我们还使用当前全局工作区变量名填充其自动补全数据库。

```
controls$name <- Qt$QLineEdit("")
controls$name$setPlaceholderText("Variable name to store data")
completer <- Qt$QCompleter(ls(.GlobalEnv))
controls$name$setCompleter(completer)
```

表单布局很快就能完成，因为我们可以遍历列表组件：

```
form_layout <- Qt$QFormLayout()
maply(form_layout$addRow, names(controls), controls)
```

对话框按钮框确保与操作系统惯例保持一致。

```
button_box <-
Qt$QDialogButtonBox(Qt$QMessageBox$Cancel |
Qt$QMessageBox$Ok)
```

我们使用一个简单的小部件来布局表单和按钮。

```
window <- Qt$QWidget()
window$windowTitle <- "Read csv file"
window$setLayout(window_layout <- Qt$QVBoxLayout())
window_layout$addWidget(form_layout)
window_layout$addWidget(button_box)
```

此时，小部件已设置并布局完成。我们转向添加交互性的任务。首先，单击文件按钮时，应打开文件选择对话框。如果文件加载成功，我们会更改按钮上的标签以指示选择，并使用全局 `filename` 来存储值。

```
filename <- NULL
qconnect(controls$file, "clicked", function() {
    name_filter <- "CSV file (*.csv);; All files (*.*)"
    filename <<- Qt$QFileDialog$getOpenFileName(window,
        "Select a CSV file...", getwd(), name_filter)
    if(!is.null(filename)) {
        SetVariableText(val, filename)
        controls$file$setText(basename(filename))
    }
})
```

我们连接到对话框按钮框上的信号。rejected 回调仅隐藏对话框。accepted 回调更复杂。在检查已选择文件和变量名后，我们通过各种方式从对话框收集值。这些值存储在下面的列表 `args` 中。最后，收集参数后，我们执行对 `read.csv` 的调用。

```
qconnect(button_box, "rejected", function() window$hide())
qconnect(button_box, "accepted", function() {
    if(!is.null(filename) && nchar(controls$name$text) > 0) {
        args <- list(file=filename,
            header=controls$header$checked,
            sep=controls$sep$currentText,
            quote=controls$quote$text,
            fill=controls$fill$checked
        )
        args$comment.char <- comment.char.bg$checkedButton()$text
        val <- do.call("read.csv", args)
        assign(controls$name$text, val, .GlobalEnv)
        window$hide()
    } else {
        Qt$QMessageBox$warning(parent = window,
            title = "Warning!",
            text = "You need to select a file and variable name")
    }
})
```



![](img/b954c997605e3b9e63bd4fa3699aae4a_294_0.png)

图 14.8: QWebView 在网页中嵌入小部件的示例。

### 14.9 QWebView 小部件

QtWebKit 模块提供了跨平台 WebKit API 的基于 Qt 的实现。标准支持与其他 WebKit 实现（如 Safari 和 Chrome）相当。这包括 HTML 5、JavaScript 和 SVG。由 QtScript 模块提供的 JavaScript 引擎允许连接 JavaScript 和 R，此处不予讨论。小部件 QWebView 允许 QtWebKit 在 GUI 中呈现网页。

这是基本用法：

```
webview <- Qt$QWebView()
webview$load(Qt$QUrl("http://www.r-project.org"))
```

Web 浏览器通常会提供 URL 加载过程的反馈。为此提供了信号 loadStarted、loadProgress 和 loadFinished。历史记录存储在 QWebHistory 对象中，通过在 Web 视图上调用 history 检索。这可用于实现“后退”按钮。

嵌入 Qt 小部件。QtWebKit 的一个独特功能是能够将 Qt 小部件嵌入到网页中（图 14.8）。这是构建混合 Web/桌面应用程序的一种机制。小部件嵌入是通过标准 HTML "object" 标签实现的。我们可以为特定 MIME 类型注册一个插件，该插件表现为 QWidget，MIME 类型通过 "object" 元素的 "type" 属性指定。

例如，我们可能有以下简单的 HTML：

```
html <- readLines(out <- textConnection(""
<html xmlns="http://www.w3.org/1999/html">
<body>
<h1>Qt class browser embedded into a QWebView</h1>
Search for a class:<br/>
<object type="application/x-qt-class-browser" width="500"
        height="100"/>
</body>
</html>
")); close(out)
html <- paste(html, collapse = "\n")
```

对于我们的插件，我们使用在示例 14.2 中构建的类浏览器小部件。要提供插件，我们需要实现一个自定义 QWebPluginFactory：

```
qsetClass("RPluginFactory", Qt$QWebPluginFactory)
```

工厂有两项职责：描述其可用插件，并为给定 MIME 类型创建以 QWidget 形式的插件。plugins 方法返回插件描述列表：

```
qsetMethod("plugins", RPluginFactory, function () {
  plugin <- Qt$QWebPluginFactory$Plugin()
  plugin$setName("Class Browser")
  mimeType <- Qt$QWebPluginFactory$MimeType()
  mimeType$setName("application/x-qt-class-browser")
  plugin$setMimeTypes(list(mimeType))
  list(plugin)
})
```

我们的工厂提供一个插件，具有一个与 HTML 中 "object" 元素类型匹配的 MIME 类型。create 方法构建与插件对应的实际 QWidget：

```
qsetMethod("create", RPluginFactory,
  function(mime_type, url, arg_names, arg_vals) {
    if (mime_type == "application/x-qt-class-browser")
      class_browser
    else Qt$QWidget()
  })
```

如果 MIME 类型与我们的插件不匹配，我们只需返回一个空小部件。

最后，我们需要启用插件、注册我们的工厂并加载 HTML：

```
globalSettings <- Qt$QWebSettings$globalSettings()
globalSettings$setAttribute(Qt$QWebSettings$PluginsEnabled,
  TRUE)
webview$page()$setPluginFactory(RPluginFactory())
webview$setHtml(html)
```

### 14.10 嵌入 R 图形

qtutils 包包含一个基于 Qt 的图形设备，由 Deepayan Sarkar 编写。我们制作一个简单的散点图：

```
library(qtutils)
qt.device <- Qt()
plot(mpg ~ hp, data = mtcars)
```

"qtDevice" 对象可以直接显示或嵌入到 GUI 中。例如，我们可以将其放置在多个图表的笔记本中：

```
notebook <- Qt$QTabWidget()
notebook$addTab(qt.device, "Plot 1")
print(notebook)
```

该设备提供一个上下文菜单，包含用于缩放、导出和打印图表的操作。我们可以通过从 "qtDevice" 提取操作并激活它来以编程方式执行操作。

为了以略微牺牲质量为代价提高性能，我们可以指导设备通过 OpenGL 利用硬件加速。这需要将 "opengl = TRUE" 传递给 qt 构造函数：

```
qt_opengl_device <- Qt(opengl = TRUE)
```

即使没有 OpenGL 的帮助，该设备也比大多数其他图形设备更快，特别是 cairoDevice，这归功于 Qt 图形的一般效率。

在内部，该设备呈现到 QGraphicsScene。R 绘制的每个原语都成为场景中的一个对象。在场景显示在屏幕上之前，没有任何内容被光栅化为像素。这提供了在绘制后以编程方式操作图形原语的有趣可能性；然而，这超出了我们的范围。请参见示例 14.3，了解将场景呈现到屏幕外 QPixmap 以用作图标的方法。

### 14.11 拖放

某些 Qt 小部件（例如用于文本编辑的小部件）原生支持基本拖放活动。对于其他情况，有必要针对此处介绍的低级拖放 API 进行编程。拖放事件包含几个阶段：用户选择发起拖动事件的对象，将对象拖动到目标，最后将对象放置在目标上。对于我们的示例，我们将按照 Qt 教程启用从一个标签向另一个标签拖动文本。示例 15.2 有一个更现实的示例。

### 发起拖动

我们首先设置一个标签作为拖动目标：

```
qsetClass("DragLabel", QLabel,
    function(text = "", parent = NULL) {
        super(parent)
        setText(text)
        setAlignment(Qt$Qt$AlignCenter)
        setMinimumSize(200, 200)
    }
)
```

当启动拖放序列时，源（即接收鼠标按下事件的小部件）需要将所选图形对象编码为 MIME 数据。这可以是图像、文本或其他数据类型。这发生在源的 mousePressEvent 中：

```
qsetMethod("mousePressEvent", DragLabel, function(event) {
    mime.data <- Qt$QMimeData()
    mime.data$setText(text)

    drag <- Qt$QDrag(this)
    drag$setMimeData(mime.data)

    drag$exec()
})
```

我们将文本存储在 QMimeData 中，并将其传递到表示拖动操作的 QDrag 对象。将此对象作为拖动对象的父对象，以便在处理程序返回时拖动不会被垃圾回收。最后，调用 exec 方法是启动拖动所必需的。还可以调用 setPixmap 来设置一个 pixmap，以表示对象在拖动到目标过程中的样子。

### 处理放置

将标签实现为放置目标需要更多工作，因为我们自定义了其外观。我们的基本构造函数如下：

```
qsetClass("DropLabel", QLabel,
    function(text="", parent=NULL) {
        super(parent)
        setText(text)
        this$acceptDrops <- TRUE

        this$bgrole <- backgroundRole()
        this$alignment <- Qt$Qt$AlignCenter
        setMinimumSize(200, 200)
        this$autoFillBackground <- TRUE
        clear()
    }
)
```

重要步骤是通过将 acceptDrops 设置为 TRUE 来允许小部件接收放置。其他设置确保标签占用最小空间并绘制其背景。保留背景角色，以便在应用高亮后稍后恢复它。

首先，我们定义几个实用方法：

```
qsetMethod("clear", DropLabel, function() {
    setText(this$orig.text)
    setBackgroundRole(this$bgrole)
})
qsetMethod("setText", DropLabel, function(text) {
    this$orig.text <- text
    super("setText", text) # next method
})
```

clear 方法用于将标签恢复到初始状态。背景角色在构造函数中被记住，setText 重写保存原始文本。

当用户将对象拖动到我们的目标上方时，我们需要验证数据是否为可接受的类型。这是由 dragEnterEvent 处理程序实现的：

```
qsetMethod("dragEnterEvent", DropLabel, function(event) {
    mime_data <- event$mimeData()
    if (mime_data$hasImage() || mime_data$hasHtml() ||
        mime_data$hasText()) {
        super("setText", "Drop Text Here")
        setBackgroundRole(Qt$QPalette$Highlight)
        event$acceptProposedAction()
    }
})
```

如果数据类型可接受，我们接受该事件。这会更改鼠标光标，指示可以放置。此处理程序的次要作用是指示目标愿意接受放置；我们高亮标签的背景并更改文本。要取消高亮，我们重写 dragLeaveEvent 方法：

```
qsetMethod("dragLeaveEvent", DropLabel, function(event) {
    clear()
})
```





最后，我们有重要的拖放事件处理程序。以下代码实现此功能比本示例所需的更通用，因为我们的 MIME 数据中只有文本：

```
qsetMethod("dropEvent", DropLabel, function(event) {
    mime_data <- event$mimeData()

    if(mime_data$hasImage()) {
        setPixmap(mime_data$imageData())
    } else if(mime_data$hasHtml()) {
        setText(mime_data$html)
        setTextFormat(Qt$Qt$RichText)
    } else if(mime_data$hasText()) {
        setText(mime_data$text())
        setTextFormat(Qt$Qt$PlainText)
    } else {
        setText("No match")
    } # replace ...
})

setBackgroundRole(this$bgrole)
event$acceptProposedAction()
})
```

我们接收到一个 QDropEvent 对象，它包含由源在 QDrag 上设置的 QMimeData。数据被提取并转换为目标的一个或多个属性。最后一步是接受拖放事件，以便拖放操作完成。

模型-视图-控制器（MVC）模式是显示和操作数据的小部件设计的基础。将模型与视图分离允许为同一数据提供多个视图。通常，模型是一个抽象接口。因此，相同的视图和控制器组件能够对任何存在模型实现的数据源（例如，数据库）进行操作。

Qt 提供 QAbstractItemModel 作为其所有数据模型的基础。与 GtkTreeModel 类似，QAbstractItemModel 表示表格，可选带有层次结构。精确实现取决于子类。查看项模型的小部件扩展 QAbstractItemView，包括表格、列表、树和组合框。本节将概述 Qt 和 qtbase 中可用的模型和视图实现。

### 15.1 显示表格数据

### 显示 R 数据框

如前所述，Qt 期望数据存储在 QAbstractItemModel 实例中。在 R 中，表格数据的标准结构是 data.frame。DataFrameModel 类通过将 data.frame 封装在 QAbstractItemModel 的实现中来连接这些结构。这基本上允许将 data.frame 对象传递给 Qt 中任何期望表格数据的部分。它还提供显著的性能优势：无需将数据框复制到 C++ 数据结构中，如果循环在 R 中发生，这将特别慢。

使用 DataFrameModel 显示简单的数据表比使用 GTK+ 和 RGtkDataFrame 容易得多。在这里，我们构建一个小部件以在表格视图中显示 data.frame：

```
model <- qdataFrameModel(mtcars)
view <- Q$QTableView()
view$setModel(model)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_301_0.png)

图 15.1：仅使用三个命令显示数据框的基本方式。

图 15.1 显示了生成的小部件。我们也可以将模型传递给任何期望 QAbstractItemModel 的其他视图。例如，第一列可以显示在列表或组合框中。

DataFrameModel 的 R 数据框可以使用 qdataFrame 访问：

```
DF <- qdataFrame(model)
DF[1:3, 1:10]
```

| Mazda RX4 | 21.0 | 6 | 160 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 |
| Datsun 710 | 22.8 | 4 | 108 | 93 | 3.85 | 2.320 | 18.61 | 1 | 1 | 4 |

赋值也是可能的：

```
qdataFrame(model)$hpToMpg <- with(qdataFrame(model), hp / mpg)
```

我们的表格视图现在包含一个新列，存储马力与每加仑英里数的比率。DataFrameModel 对象是一个引用，因此修改就地发生，而不是被合并到新构建的对象中。一个后果是，在函数体内所做的更改可能会传播到局部环境之外。重要的是要注意，模型的任何视图都将反映底层模型的更改，而无需任何显式更新。

### 标题

表格视图具有水平和垂直标题。水平标题显示列名，而垂直标题显示行名（如果有）。QHeaderView 是负责显示标题的类。它有许多参数，例如列是否可移动（setMovable）和标签的 defaultAlignment，稍后我们将看到，模型可以为特定列覆盖此设置。默认情况下，标签居中。在这里，我们为列标签指定左对齐：

```
header <- view$horizontalHeader()
header$defaultAlignment <- Qt$Qt$AlignLeft
```

### 美学属性

QTableView 提供多种美学功能。默认情况下，会绘制网格以划分单元格。我们可以将 showGrid 设置为 "FALSE" 以禁用此功能。如果表格有多个列，用交替颜色填充行背景可能是个好主意：

```
view$alternatingRowColors <- TRUE
```

### 内存管理

视图保留对其模型的引用，model 方法返回模型对象。然而，我们需要提醒：由于多个视图可以引用同一个模型，视图不拥有其模型。这意味着如果模型对 R 变得不可访问，即超出作用域，模型将因缺乏所有者而被垃圾回收。例如，这行不通：

```
broken_view <- Qt$QTableView()
broken_view$setModel(qdataFrameModel(mtcars))
gc()
```

```
broken_view$model() # NULL, garbage collected
```

NULL

为防止这种情况，我们应该（1）在 R 中保留对模型的引用，这在本文中通常如此，或（2）通过将视图设置为模型的父级来明确赋予视图对模型的所有权，如下所示：

```
parental_view <- Qt$QTableView()
broken_view$setModel(qdataFrameModel(mtcars,
                                         parent = parental_view))
gc()
```

```
broken_view$model() # not garbage collected
```

DataFrameModel 实例

### 格式化单元格

现在假设我们的数据集中引入了缺失值（NA）：

```
qdataFrame(model)$mpg[1] <- NA
```

表格视图将其显示为 "nan" 或 "inf"，这与 R 的表示法不一致。数值数据到文本的转换由项委托执行。类似于 GTK+ 单元格渲染器（第 9.1 节），项委托负责视图中项（单元格）的渲染和编辑。每种类型的项委托都派生自 QAbstractItemDelegate 类。默认情况下，Qt 中的视图将使用 QStyledItemDelegate 的实例，该实例根据当前样式渲染项。由于 Qt 不知道 R 中缺失值的概念和编码，我们需要给 Qt 额外的指导。qtbase 包提供 RTextFormattingDelegate 类用于此目的。要使用它，我们创建一个实例并将其设置为视图的项委托：

```
delegate <- qtTextFormattingDelegate()
view$setItemDelegate(delegate)
```

委托也可以按列或按行分配。RTextFormattingDelegate 将处理数值向量中的缺失值，并遵守 options() 中的数值格式设置，即 "digits" 和 "scipen"。

### 列大小调整

管理表格视图的列宽是一项挑战。本节将描述一些策略并提出一些最佳实践。适当的策略部分取决于表格在其容器中是否正在扩展。

当表格视图正在扩展时，它不一定会填充其可用空间。为了演示，

```
model <- qdataFrameModel(mtcars[, 1:5])
view <- Qt$QTableView()
view$setModel(model)
window <- Qt$QWidget()
window$resize(1000, 500)
vbox <- Qt$QVBoxLayout()
vbox$addWidget(view)
window$setLayout(vbox)
```

最后一列与窗口右侧之间存在间隙。很难适当调整扩展表格的列大小。最简单的解决方案是扩展最后一列：

```
header <- view$horizontalHeader()
header$stretchLastSection <- TRUE
```

为避免最后一列过大，我们可以在其他列上设置像素宽度。最简单的方法是设置 defaultSectionSize 属性，它为所有列（最后一列除外）提供相同的初始大小：

```
header$defaultSectionSize <- 150
header$stretchLastSection <- TRUE
```

这通常会产生适当的初始大小。要调整特定列的大小，我们可以调用 resizeSection。虽然指定确切的像素大小本质上不够灵活，但用户仍然可以自由调整列宽。

如果我们希望将表格打包使其不扩展，则可能希望初始化列宽，以便列能够最佳适应其内容：

```
view$resizeColumnsToContents()
```

每次内容更改时都需要调用此操作。

默认情况下，大小始终由用户（和程序员，尽管这取决于调整模式）控制。resizeMode 属性表示所有列的默认调整模式，默认为 "Interactive"。其他模式为 "Fixed"、"Stretch"（扩展）和 "ResizeToContents"（受限于适应内容所需的宽度）。setResizeMode() 方法更改特定列的调整模式。下面，我们使所有列扩展：

```
header$resizeMode(Qt$QHeaderView$Stretch)
```

这些模式的缺点是调整大小不再是交互式的：用户无法微调列宽。

当列的大小减小到无法自然显示其内容时，需要特殊逻辑。默认情况下，QTableView 将在单词边界处换行。这由 wordWrap 属性控制。当单个单词太长时，文本将被省略，即截断并附加 "..."。可以使用以下方法禁用：

```
view$textElideMode <- Qt$Qt$ElideNone
```

当用户尝试将列大小减小到需要省略的程度时，最好减少其他列的宽度。可以使用以下方法启用此模式：

```
header$cascadingSectionResizes <- TRUE
```



### 15.2 显示列表

通常希望以文本形式显示项目列表。单列 QTableView 大致可以实现此目的，但默认情况下还包含行和列标题。此外，QTableView 的二维 API 对于一维列表来说比需要的更复杂。出于这些及其他原因，Qt 提供了 QListView，用于将 QAbstractItemModel 的单列显示为列表。我们可以使用 DataFrameModel 快速显示数据帧（或任何可强制转换为数据帧的内容）的第一列：

```
model <- qdataFrameModel(rownames(mtcars))
view <- Qt$QListView()
view$setModel(model)
```

默认情况下，QListView 显示模型的第一列，尽管可以自定义列索引。

使用数据模型允许我们在多个视图之间共享数据。例如，我们可以使用 QTableView 将数据帧视为表格，并同时在单独的列表中显示行标识符：

```
mtcars_id <- cbind(makeAndModel = rownames(mtcars), mtcars)
model <- qdataFrameModel(mtcars_id)
table_view <- Qt$QTableView()
table_view$setModel(model)
##
list_view <- Qt$QListView()
list_view$setModel(model)
```

现在，当我们对模型进行重新排序时，两个视图都会更新：

```
DF <- qdataFrame(model)
qdataFrame(model) <- DF[order(DF$mpg), ]
```

### QStringListModel 类

当列表项与数据帧不相关联时，可以方便地将其表示为字符向量。在这种情况下，DataFrameModel 不太合适，因为字符向量会被强制转换为数据帧。相反，请考虑来自 Qt 的 QStringListModel。在 qtbase 中，QStringList 指的是字符向量。我们演示如何使用 QStringListModel 从字符向量填充列表视图：

```
model <- Qt$QStringListModel(rownames(mtcars))
list_view <- Qt$QListView()
list_view$setModel(model)
```

现在我们可以使用 stringList 方法将值检索为字符向量，而不是数据帧：

```
head(model$stringList())
```

```
[1] "Mazda RX4"   "Mazda RX4 Wag"   "Datsun 710"
[4] "Hornet 4 Drive"   "Hornet Sportabout"   "Valiant"
```

QListView 支持超出简单列表范围的功能，包括文件浏览器和桌面中常见的功能。例如，项可以换行到额外的列中或以图标模式显示。该小部件还支持无限制布局和拖放。

### 15.3 基于模型的组合框

组合框之前已作为字符串项及其伴随图标的容器进行介绍。高级 API 对大多数用途已经足够；然而，有必要了解组合框使用 QListView 显示其弹出菜单，该视图默认基于 QStandardItemModel。可以为列表视图提供自定义数据模型。与组合框一起显式利用 MVC 模式可提供更大的美学控制，并有助于将项与其他视图同步。

例如，我们可以创建一个组合框，列出与我们的表格和列表视图中相同的汽车：

```
combo_box <- Qt$QComboBox()
combo_box$setModel(model)
```

默认情况下，显示模型的第一列；这由 modelColumn 属性控制。

### 15.4 访问项模型

我们已经展示了 DataFrameModel 和 QStringListModel 如何允许在熟悉的数据结构中存储和检索数据。然而，这并不适用于所有数据模型，包括 Qt 中的大多数模型。在某些情况下，例如处理层次结构数据时，需要替代模型。在这种情况下，或在解释用户输入（例如选择）时，有必要与项/视图框架的低级通用 API 进行交互。

项模型使用由模型创建的 QModelIndex 对象引用其行、列和单元格：

```
index <- model$index(0, 0)
c(row = index$row(), column = index$column())
```

| 行 | 列 |
|-----|--------|
| 0   | 0      |

我们的“索引”引用 QStringListModel 的第一行，使用基于 0 的索引。索引指向模型中的一个单元格，我们可以仅使用索引检索该单元格中的数据：

```
[(first_car <- index$data())]
```

```
[1] "Mazda RX4"
```

我们对上述内容进行向量化以检索列表中的所有项：

```
items <- sapply(seq(model$rowCount()), function(i) {
  model$index(i - 1, 0)$data()
})
head(items, n=6)
```

```
[1] "Mazda RX4 Wag" "Datsun 710"
[4] "Hornet 4 Drive" "Hornet Sportabout" "Valiant"
```

设置数据也是可能的，但需要在模型上调用 setData，而不是在索引上：

```
model$setData(index, toupper(first_car))
```

```
[1] TRUE
```

我们将使用低级 API 填充模型作为读者的练习。请记住，DataFrameModel 和 QStringListModel 提供了一个快得多且更方便的接口。使用此类模型时，通常只有在处理用户输入时才需要直接操作 QModelIndex，如我们在下一节中所述。

### 15.5 项选择

选择可能是用户与列表和表格交互的最常见类型。项视图有五种选择模式；它们由 QAbstractItemView::SelectionMode 枚举定义，包括：

- "SingleSelection" 模式：一次只允许选择单个项。
- "ExtendedSelection" 模式：默认模式；支持规范的多选，即按住 Shift 键单击端点来选择一系列项；按住 Ctrl 键单击可将任意项添加到选择中。
- "ContiguousSelection" 模式：不允许 Ctrl 键行为。
- "MultiSelection" 模式：允许鼠标悬停时选择，并通过单击和拖动进行范围选择。

我们使用以下方式将列表视图配置为单选：

```
list_view$selectionMode <- Qt$QAbstractItemView$SingleSelection
```

对于我们的表格视图，选择可以是按行、按列或按项（相比之下，GTK+ 仅支持按行选择）。默认情况下，选择是按项进行的。虽然这在电子表格中很常见，但我们通常希望在表格中按行选择，因此我们将覆盖默认设置：

```
table_view$selectionBehavior <- Qt$QAbstractItemView$SelectRows
```

### 访问选择

选择状态存储在其自身的数据模型 QItemSelectionModel 中：

```
selection_model <- list_view$selectionModel()
```

这种设计允许视图同步选择。它还支持对选择状态的视图，例如指示选择了多少项的标签，与特定的项视图类型无关。

我们可以查询选择模型以获取列表中选定的项。假设我们已选择第三行。我们检索该行中的数据（标签）：

```
indices <- selection_model$selectedIndexes()
indices[[1]]$data()
```

```
[1] "Datsun 710"
```

当允许多选时，我们必须注意高效地解释选择，尤其是当表格有许多行时。在上面，我们获得了选定的索引。选择更正式地由 QItemSelection 对象表示，它是 QItemSelectionRange 对象的列表。假设用户从列表视图中选择了三个独立的项范围，我们从选择模型中检索该选择：

```
selection <- selection_model$selection()
```

接下来，我们将 QItemSelection 强制转换为 QItemSelectionRange 对象的显式列表，并生成选定索引的向量：

```
indicesForSelection <- function(selection) {
  selection_ranges <- as.list(selection)
  unlist(lapply(selection_ranges, function(range) {
    seq(range$top(), range$bottom())
  }))
}
indicesForSelection(selection)
```

```
[1] 3 4 5 10 11 12 13 14 15 16 20 21 22 23 24
```

as.list 的强制转换适用于任何扩展 QList 的类；QItemSelection 是读者可能遇到的唯一此类类。通常，用户选择的范围数量相对较少，尽管范围可能很广。遍历范围而不是单个索引，对于大型选择将显著更高效。

### 响应选择更改

要响应选择更改，请连接到选择模型上的 selectionChanged 信号：

```
selected_indices <- rep(FALSE, nrow(mtcars))
selectionChangedHandler <- function(selected, deselected) {
  selected_indices[indicesForSelection(selected)] <<- TRUE
  selected_indices[indicesForSelection(deselected)] <<- FALSE
}
qconnect(selection_model, "selectionChanged",
         selectionChangedHandler)
```

选择更改作为两个 QItemSelection 对象传达：一个用于选定的项，另一个用于取消选定的项。我们根据更改更新选定索引的向量。

### 分配选择

也可以以编程方式更改选择。例如，我们可能希望选择第一个列表项：

```
list_view$setCurrentIndex(model$index(0, 0))
```

这种方法很简单，但仅支持选择单个项。选择通常通过在选择模型上调用 select 方法来修改：

```
selection_model$select(model$index(0, 0),
Qt$QItemSelectionModel$Select)
```

第二个参数描述了相对于索引应如何更改选择。它是一个标志值，因此可以一次指定多个选项，全部列在 QItemSelectionModel::SelectionFlags 中。在上面，我们发出了“Select”命令。其他命令包括“Deselect”和“Toggle”。因此，我们可以以类似的方式取消选择该项：

```
selection_model$select(model$index(0, 0),
Qt$QItemSelectionModel$Deselect)
```

要高效地选择一系列项，我们构建一个 QItemSelection 对象并将其设置在模型上：



```
selection <- Qt$QItemSelection(model$index(3, 0),
model$index(10, 0))
selection_model$select(selection,
Qt$QItemSelectionModel$Select)
```

我们已选择第 4 到第 11 个项目。可以通过反复调用 QItemSelection 对象的 select 方法来添加多个范围。

Querying a selection in a table view is essentially the same as for the list view, except we can request indices representing entire rows or columns. In this example, we are interested in the rows, where the user has selected:

```
selection_model <- table_view$selectionModel()
apply(selection_model$selectedRows(), qinvoke, "row")
```

```
list()
```

We invoke the row method on each returned QModelIndex object to get the row indices.

When we are setting the selection, there are conveniences for selecting an entire row or column. We select the first row of the table:

```
table_view$selectRow(0)
```

Selecting a range of rows is very similar to selecting a range of list items, except we need to add the "Rows" selection flag:

```
selection_model$select(selection,
Qt$QItemSelectionModel$Select | Qt$QItemSelectionModel$Rows)
```

### 15.6 排序与筛选

One of the benefits of the MVC design is that models can serve as proxies for other models. Two common applications of proxy models are sorting and filtering. Decoupling the sorting and filtering from the source model avoids modifying the original data. The filtering and sorting is dynamic, in the sense that no data is actually stored in the proxy. The proxy delegates to the child model, while mapping indices between the filtered and unfiltered (or sorted and unsorted) coordinate space. Thus, there is little cost in memory.

```
proxy_model <- Qt$QSortFilterProxyModel()
proxy_model$setSourceModel(model)
table_view$setModel(proxy_model)
list_view$setModel(proxy_model)
```

¹In RQt2 there are separate proxy models for sorting and filtering, cf. Section 9.1.

Our views will now draw data through the proxy, rather than from the original model.

Both table views and tree views provide interfaces for the user to sort the underlying model. The user clicks on a column header to sort by the corresponding column. Clicking multiple times toggles the sort order. This behavior is enabled by setting the sortingEnabled property:

```
table_view$sortingEnabled <- TRUE
```

Since the sort occurs in the model, both the table view and list view display the sorted data. The sort has been applied to both the table and list view. It is also possible to sort programmatically by calling the sort method, passing the index of the sort column. We sort our data by the "mpg" variable:

```
proxy_model$sort(1) # mpg in column 2 of model
```

The built-in sorting logic understands basic data types such as strings and numbers. Customizing the sorting requires overriding the lessThan virtual method in a new class.

QSortFilterProxyModel supports filtering by row. The column indicated by the filterKeyColumn property is matched against a string pattern. Only rows with a matching value in the key column are allowed past the filter. The pattern is a QRegExp, which supports several different syntax forms, including: fixed strings, wild cards (globs), and regular expressions. For example, we can filter for cars made by Mercedes:

```
proxy_model$filterKeyColumn <- 0
proxy_model$filterRegExp <- Qt$QRegExp("^Merc*")
```

This approach should satisfy the majority of use cases. To achieve more complex filtering, including filtering of columns, subclassing is necessary.

It is also possible to hide rows and columns at the view by calling setColumnHidden or setRowHidden. For example, we hide the "Price" column (column 5):

```
table_view$setColumnHidden(5 - 1L, TRUE)
```

It is common for different views to display different types of information, which translates to different sets of columns. For row filtering, the proxy model approach is usually preferable to hiding view rows, as the filtering will apply to all views of the data.

### 15.7 装饰项目

Thus far, we have considered only the display of plain text in item views. To move beyond this, the model needs to communicate extra rendering information to the view. With GTK+, this information is stored in extra columns, which are mapped to visual properties. Unlike GTK+, however, Qt does not require every cell in a column to have the same rendering strategy or even the same type of data. Thus, Qt stores rendering information at the item level. An item is actually a collection of data elements, each with a unique role identifier. The mapping of roles to visual properties depends on the QItemDelegate associated with the item. The default item delegate, QStyledItemDelegate, understands most of the standard roles listed in the Qt::ItemDataRole enumeration, selectively listed in Table 15.7.

For example, when we create a DataFrameModel, the default behavior to associate the data-frame values with the Qt$DisplayRole. QStyledItemDelegate (and its extension RTextFormattingDelegate) convert the value to a string for display. Other control aspects like the background and foreground colors, the font, and the decorative icon, if any.

### DataFrameModel 角色

DataFrameModel instances support role-specific values for each item, provided “useRoles = TRUE” is passed to the constructor. It is then up to the programmer to indicate the mapping from a data-frame column to a column and role in the model. The mapping is encoded in the column names. Each column name should have the syntax “[.NAME] [.ROLE]”, where “NAME” indicates the column name in the model² and “ROLE” refers to a value in Qt::ItemDataRole, without the “Role” suffix. If the column name does not contain a period (i.e., there is no “ROLE”), the display role is assumed.

For example, to customize the row names, we could shade the background of the first column, the makes and models, in gray:

```
mtcars_id <- cbind(makeAndModel=rownames(mtcars), mtcars)
model <- qtDataFrameModel(mtcars_id, useRoles = TRUE)
qdataFrame(model).$makeAndModel.background <-
list(qcolor("gray"))
```

In the above, we store a list of QColor instances in our data frame.³

The set of supported data types for each role depends on the delegate. For delegates derived from QStyledItemDelegate, see the documentation for that class. Due to implicit conversion in the internals of Qt, the number of possible inputs is much greater than those explicitly documented. For example, the “background” role demonstrated above formally accepts a QBrush object, while implicit conversion allows types such as QColor and QGradient.

²NAME can refer to multiple columns, if separated by periods, or all columns if omitted.
³Storing objects other than atomic vectors in a data frame requires some care, which we avoid here. If we had added that column in a call to “data.frame” or cbind, it would have been necessary to wrap the list with I() in order to prevent coercion of the list to a data frame.

![](img/b954c997605e3b9e63bd4fa3699aae4a_313_0.png)

Figure 15.2: Example decorating cell items using role specification of DataFrameModel.

It is possible for a single data frame column to specify the values for a particular role across multiple model columns. This is useful, for example, when modifying the font uniformly across several columns of interest. Here, we bold the "mpg" and "hp" columns:

```
qdataFrame(model).$mpg.qp.font <- list(qfont(weight = Qt$QFont$Bold))
```

After these modifications, the model can be passed to a view, as in Figure 15.2.

```
view <- Qt$QTableView()
view$setModel(model)
view$verticalHeader()$hide() # hide default row names
```

If the "NAME" component is omitted, the role will apply to all columns for which a role of the same type has not already been specified. Here, we change the foreground color for all cells:

```
qdataFrame(model)$foreground <- list(qcolor("darkgray"))
```

### 其他模型中的角色

For models other than DataFrameModel, we set data for a specific role by passing the optional role argument to the model's setData method. The value of role defaults to "EditRole", meaning that the data is in an editable form, i.e., it is treated as input from the user.

Here, we show how to create a list view and set the background of the first item to yellow:

```
list_model <- Qt$QStringListModel(rownames(mtcars))
list_model$setData(list_model$index(0, 0), "yellow", Qt$Qt$BackgroundRole)
list_view <- Qt$QListView()
list_view$setModel(list_model)
```



| 常量 | 说明 |
| :--- | :--- |
| DisplayRole | 数据的显示方式 (QString) |
| EditRole | 编辑用数据 (QString) |
| ToolTipRole | 在工具提示中显示 (QString) |
| StatusTipRole | 在状态栏中显示 (QString) |
| SizeHintRole | 视图的大小提示 (QSize) |
| DecorationRole | (QColor, QIcon, QPixmap) |
| FontRole | 默认委托的字体 (QFont) |
| TextAlignmentRole | 默认委托的对齐方式 (Qt::AlignmentFlag) |
| BackgroundRole | 默认委托的背景 (QBrush) |
| ForegroundRole | 默认委托的前景 (QBrush) |
| CheckStateRole | 指示项目的选中状态 (Qt::CheckState) |

### 15.8 显示层次数据

层次数据通常存储在 QStandardItemModel 中，这是 Qt 内置的 QAbstractItemModel 的主要实现。在 R 中，层次数据通常在按某些因素组合拆分表格数据集时产生。为了演示，我们将在树中显示按制造商拆分的 Cars93 数据集的结果。我们演示的第一步是创建模型，只有一列：

```
tree_model <- Qt$QStandardItemModel(rows = 0, columns = 1)
```

我们需要为每个制造商创建一个项目，并将相应的记录存储为其子项：

```
by(Cars93, Cars93$Manufacturer, function(DF) {
    tree_model$insertRows(tree_model$rowCount(),
                          manufacturer <- tree_model$index(tree_model$rowCount() - 1L, 0))
    tree_model$setData(manufacturer, DF$Manufacturer[1])
    tree_model$insertRows(0, nrow(DF), manufacturer)
    tree_model$insertColumn(0, manufacturer)
    for (i in seq_along(DF$Model)) {
        record <- tree_model$index(i - 1L, 0, manufacturer)
        tree_model$setData(record, DF$Model[i])
    }
})
```

与之前一样，我们创建一个 QModelIndex 对象来访问模型的每个单元格（第 3 行）。在创建子项之前，我们需要为每个制造商节点添加行和列（第 5 行和第 6 行）。这种用嵌套循环填充模型的方法比将 data.frame 转换为 DataFrameModel 效率低得多，但在这里有必要传达层次信息。

![](img/b954c997605e3b9e63bd4fa3699aae4a_315_0.png)

图 15.3: 在树视图、表格视图和列表视图中查看的 tree_model 实例。

### QStandardItem 类

除了实现 QAbstractItemModel 接口外，QStandardItemModel 还将项目表示为 QStandardItem 对象。许多操作，包括插入、删除和操作子项，都可以在 QStandardItem 上执行，而不是直接在模型上执行。在某些情况下，这可能很方便。例如，上面用于填充模型的代码简化为：

```
by(Cars93, Cars93$Manufacturer, function(DF) {
  manufacturer <- as.character(DF$Manufacturer[1])
  manufacturer_item <- Qt$QStandardItem(manufacturer)
  tree_model$appendRow(manufacturer_item)
  children <- lapply(as.character(DF$Model), Qt$QStandardItem)
  lapply(children, manufacturer_item$appendRow)
})
```

QTreeView 小部件以表格形式显示数据，左侧有用于展开和折叠节点的常规按钮。我们创建一个实例并设置模型：

```
tree_view <- Qt$QTreeView()
tree_view$setModel(tree_model)
```

可以通过调用 setHorizontalHeaderNames 为 QStandardItemModel 中的列命名，如下面的工作区浏览器示例所示。通常，如我们的情况一样，树视图只有一列。可能希望使用以下方法隐藏该列标题：

```
tree_view$headerHidden <- TRUE
```

图 15.3 显示了我们讨论的三种不同类型的视图中的 tree_model，最左边是 QTreeView 实例，如刚才所示。

![](img/b954c997605e3b9e63bd4fa3699aae4a_316_0.png)

图 15.4: 显示全局环境中对象层次视图的完成的工作区浏览器。

### 示例 15.1：工作区浏览器

本示例展示了如何使用树小部件项目显示当前工作区的快照。图 15.4 显示了一个示意图。工作区中的每个对象都映射到一个项目，带有名称的递归对象将以层次方式表示其组件。在示例 12.1 中，我们创建了一个名为 WSWatcher 的类来监控工作区的变化。现在我们构建该示例。

以下 addItem 函数从父对象的命名组件创建一个项目，并将新项目添加到给定父索引下：

```
addItem <- function(varname, parent_object, parent_item) {
    obj <- parent_object[[varname]]
    ## main interaction with tree model
    item <- Qt$QStandardItem(varname)
    class(item) <- c("QsQtStandardItem(paste(obj),
    collapse = ","))
    parent_item$appendRow(list(item, classItem))
    ## Recursively create ancestor items, if needed
    nms <- NULL
    if (is.recursive(obj)) {
        if (is.environment(obj))
            nms <- ls(obj)
        else if (is.null(names(obj)))
            nms <- names(obj)
    }
```

```
supply(nms, addItem, parent_item = item,
       parent_object = obj)
}
```

我们的主函数是在对工作区进行更改时调用的。有两种情况：需要删除过期项目时和需要添加新项目时。

```
updateTopLevelItems <- function(ws_watcher, view,
                                env = .GlobalEnv) {
  ## remove these (by index)
  remove <- .ws_watcher$changedVariables()
  cur_show <- supply(seq(model$rowCount()),
                     function(i) model$index(i - 1, 0)$data())
  indices_to_remove <- which(cur_show == remove)
  indices_to_remove <- sort(indices_to_remove, decreasing=TRUE)
  ## add these (by variable name)
  new_names <- .ws_watcher$addedVariables()
  ## replace/add these
  model <- view$model()
  view$UpdatesEnabled <- FALSE
  if(length(indices_to_remove))
    supply(indices_to_remove - 1L, model$removeRow)
  ## add
  supply(new_names, addItem, parent_object = env,
         parent_item = model$invisibleRootItem())
  model$sort(0, Qt$SortAscendingOrder)
  view$UpdatesEnabled <- TRUE
}
```

我们按索引删除对应过期摘要的对象。我们需要按降序对索引进行排序，以免在过程中使任何索引失效。然后添加新的或更改的变量名。最后，对模型进行排序。我们将 updatesEnabled 属性设置为在更新模型时冻结视图，以实现更平滑的过渡。

此函数用于初始化视图：

```
initializeTopLevelItems <- function(ws_watcher, view,
                                    env = .GlobalEnv)
{
  current_names <- .ws_watcher$objects
  model <- view$model()
  view$UpdatesEnabled <- FALSE
  supply(current_names, addItem, parent_object = env, # add
         parent_item = model$invisibleRootItem())
  model$sort(0, Qt$SortAscendingOrder)
  view$UpdatesEnabled <- TRUE
}
```

最后，我们构建模型和视图：

```
model <- Qt$QStandardItemModel(rows = 0, columns = 2)
model$setHorizontalHeaderLabels(c("Name", "Class"))
view <- Qt$QTreeView()
view$windowTitle <- "Workspace Browser"
view$headerHidden <- FALSE
view$setModel(model)
```

最后一次调用初始化工作区模型和显示：

```
ws_watcher <- WSWatcher()
ws_watcher$updateVariables()
initializeTopLevelItems(ws_watcher, view)
```

假设我们通过某种方式更新工作区模型，剩下的就是根据需要调用函数来更新顶级项目：

```
qconnect(ws_watcher, "objectsChanged", function()
updateTopLevelItems(ws_watcher, view))
```

### 15.9 用户编辑数据模型

一些数据模型，包括 DataFrameModel、QStringListModel 和 QStandardItemModel，支持修改其数据。要确定项目是否可编辑，请在模型上调用 flags 方法，传递项目的索引，并检查 ItemIsEditable 标志：

```
(tree_model$index(0, 0)$flags() & Qt$Qt$ItemIsEditable) > 0
```

```
[1] TRUE
```

要在 DataFrameModel 的列上启用编辑，有必要为该列指定编辑角色。例如，我们可以向 mtcars 数据框添加一个名为 Analyze 的逻辑列，用于指示记录是否应包含在分析中。在视图中，用户可以使用组合框在 TRUE 和 FALSE 之间选择。我们可以通过添加名为 .Analyze.edit 的列来显示 Analyze 列，但相反，我们利用了 DataFrameModel 的便利性。我们只需添加 Analyze 列，并将其名称作为 editable 参数传递给 qtdataFrameModel：

```
DF <- mtcars
DF$Analyze <- TRUE
model <- qtdataFrameModel(DF, editable = "Analyze")
```

如果视图被分配了可编辑模型，它将在某个触发条件下进入编辑模式。默认情况下，QAbstractItemView 的派生类将



在双击鼠标按钮或按键时启动对可编辑列的编辑。这由 editTriggers 属性控制，该属性接受 QAbstractItemView::EditTrigger 标志的组合。例如，我们可以通过视图禁用编辑：

```
view->editTriggers() <- Qt::QAbstractItemView::NoEditTriggers
```

当请求编辑时，视图会将请求传递给项目的代理。标准项目代理 QStyledItemDelegate 将呈现由其 QItemEditorFactory 实例创建的编辑小部件。默认项目编辑器工厂将为逻辑数据创建组合框，为数值数据创建旋转框，为字符数据创建文本编辑框。其他类型的数据，如时间和日期，也受支持。要为某些数据类型指定自定义编辑器小部件，有必要子类化 QItemEditorCreatorBase 并将实例注册到项目编辑器工厂。

### 15.10 项目视图中的拖放

项目视图原生支持拖放。所有内置模型以及 DataFrameModel 都以通用格式传递数据，因此拖放在视图之间自动工作。DataFrameModel 还以 R 序列化格式提供其数据，对应于 "application/x-rlang-transport" MIME 类型。这有助于在 R 中为项目实现自定义放置目标。通过将 dragEnabled 属性设置为 "TRUE" 来启用拖动：

```
view->dragEnabled <- TRUE
```

启用放置与任何其他小部件相同，只需添加一行：

```
view->acceptDrops <- TRUE
view->showDropIndicator <- TRUE
```

第二行告诉视图在视觉上指示项目将被放置的位置。

以下内容启用在视图内移动项目，即重新排序：

```
view->dragDropMode <- Qt::QAbstractItemView::InternalMove
```

然而，这将阻止接收来自其他视图的放置，并且拖动到其他视图始终是移动，而非复制。

虽然我们已在视图上启用拖放，但实际支持程度取决于模型。支持的操作可以通过 supportedDragActions 和 supportedDropActions 查询。项目标志决定单个项目是否可以被拖动或放置。大多数内置模型在拖动或放置时都支持复制和移动操作。DataFrameModel 在拖动时仅支持复制操作；不支持放置。

![](img/b954c997605e3b9e63bd4fa3699aae4a_320_0.png)

图 15.5: 用于显示列联表并通过拖放指定变量的表格小部件。

## 示例 15.2: xtabs 的拖放界面

本示例使用表格视图显示 xtabs 的输出。要指定变量，用户将变量名从列表拖动到两个标签之一，表示公式中的项。

### VariableSelector 类

首先，我们定义 VariableSelector 小部件，它包含用于选择数据框的组合框和用于变量名的列表视图。当在组合框中选择数据框时，其变量将显示在列表中：

```
qsetClass("VariableSelector", Qt$Widget,
function(parent = NULL) {
  super(parent)
  ## widgets
  this$df_combo_box <- Qt$QComboBox()
  this$variable_list <- Qt$QListView()
  this$variable_list$setModel(
    qdataFrameModel(data.frame(),
                    useRows = TRUE))
  this$variable_list$dragEnabled <- TRUE

  ## layout
  layout <- Qt$QVBoxLayout()
  layout$addWidget(df_combo_box)
  layout$addWidget(variable_list)
  variable_list$setSizePolicy(Qt$QSizePolicy$Expanding,
                              Qt$QSizePolicy$Expanding)

  setLayout(layout)

  updateDataSets()
}
```

```
qconnect(df_combo_box, "activated(int)", function(ind) {
  this$dataFrame <- df_combo_box$currentText
})
```

此实用程序用数据框列表填充组合框，如果所选数据框仍然有效，则保留它。

```
qsetMethod("updateDataSets", VariableSelector, function() {
  current_text <- df_combo_box$currentText
  df_combo_box$clear()
  DFs <- ProgGUIinR::.avail_dfs(.GlobalEnv)
  if(length(DFs)) {
    this$df_combo_box$addItems(DFs)
    if(is.null(current_text) || !current_text %in% DFs) {
      this$df_combo_box$currentIndex <- -1
      this$dataFrame <- NULL
    } else {
      this$df_combo_box$currentIndex <-
        which(current_text == DFs)
      this$dataFrame <- current_text
    }
  }
})
```

数据框在以下对 qsetProperty 的调用中存储。我们还重写底层写入方法，以更新变量列表的模型。

```
qsetProperty("dataFrame", VariableSelector,
  write = function(DF) {
    if (is.null(DF))
      DF <- data.frame()
    else if (is.character(DF))
      DF <- get(DF, .GlobalEnv)
    ##
    model <- variable_list$model()
    icons <- lapply(DF, getIcon)
    qdataFrame(model) <-
      data.frame(variable=names(DF),
                 variable.decoration=I(icons))
    this$dataFrame <- DF
    dataFrameChanged()
  })
```

写入属性时，变量选择器将发出此信号：

```
qsetSignal("dataFrameChanged", VariableSelector)
```

### QLabel 子类

接下来，定义了一个 QLabel 的派生类，它接受来自变量列表的放置，并能够旋转文本以显示 y 标签组件：

```
qsetClass("VariableLabel", Qt$QLabel, function(parent=NULL) {
    super(parent)
    this$rotation <- 0L
    setAcceptDrops(TRUE)
    setAlignment(Qt$Qt$AlignHCenter | Qt$Qt$AlignVCenter)
})
```

我们定义两个属性，一个用于旋转，另一个用于变量名，变量名不一定与标签文本相同：

```
qsetProperty("rotation", VariableLabel)
qsetProperty("variableName", VariableLabel)
```

为了使客户端代码能够响应放置，我们定义一个信号：

```
qsetSignal("variableNameDropped", VariableLabel)
```

此实用程序尝试从 MIME 数据中提取变量名，DataFrameModel 应已将其适当序列化：

```
variableNameFromMimeData <- function(mime_data) {
    name <- NULL
    RDA_MIME_TYPE <- "application/x-rlang-transport"
    if(mime_data$hasFormat(RDA_MIME_TYPE)) {
        name_list <- unserialize(mime_data$data(RDA_MIME_TYPE))
        if(length(name_list) && is.character(name_list[[1]]))
            name <- name_list[[1]]
    }
    name
}
```

为了处理拖动事件，我们重写了 dragEnterEvent、dragLeaveEvent 和 dropEvent 方法。前两个方法仅更改标签的背景以指示有效的放置：

```
qsetMethod("dragEnterEvent", VariableLabel, function(event) {
    mime_data <- event$mimeData()
    if(!is.null(variableNameFromMimeData(mime_data))) {
        setForegroundRole(Qt$QPalette$Dark)
        event$acceptProposedAction()
    }
})
qsetMethod("dragLeaveEvent", VariableLabel, function(event) {
    setForegroundRole(Qt$QPalette$WindowText)
    event$accept()
})
```

为了响应放置事件，我们获取变量名，设置标签的文本，并发出 variableNameDropped 信号：

```
qsetMethod("dropEvent", VariableLabel, function(event) {
    setForegroundRole(Qt$QPalette$WindowText)
    mime_data <- event$mimeData()
    this$variable_name <- variableNameFromMimeData(mime_data)
    if(!is.null(variable_name)) {
        this$text <- variable_name
        variableNameDropped()
        setBackgroundRole(Qt$QPalette$Window)
        event$acceptProposedAction()
    }
})
```

为了完成 VariableLabel 类，我们重写 paintEvent 事件以遵循旋转属性。绘制低级图形超出了我们的范围。简而言之，我们将原点平移到标签矩形的中心，按角度旋转坐标系，然后绘制文本：

```
qsetMethod("paintEvent", VariableLabel, function(event) {
    painter <- Qt$QPainter()
    painter$begin(this)
    painter$save()
    painter$translate(width / 2, height / 2)
    painter$rotate(-(rotation))
    rect <- painter$boundingRect(0, 0, 0, 0,
    Qt$Qt$AlignCenter, text)
    painter$drawText(rect, Qt$Qt$AlignCenter, text)
    painter$restore()
})
```

### XTabsWidget 类

我们的主小部件由三个子小部件组成：两个用于公式的放置标签和一个用于显示输出的表格小部件。这可以扩展以包含第三个变量用于三向表，但我们将该练习留给感兴趣的读者。构造函数仅调用两个方法：

```
qsetClass("XTabsWidget", Qt$QWidget, function(parent = NULL) {
    super(parent)
    initWidgets()
    initLayout()
})
```

我们不列出 initLayout 方法，因为它只是将小部件添加到网格布局中。initWidgets 方法初始化三个小部件：



```
qsetMethod("initWidgets", XtabsWidget, function() {
  this$xlabel <- VariableLabel()
  qconnect(xlabel, "variableNameDropped", invokeXtabs)

  this$ylabel <- VariableLabel()
  pt <- ylabel$font$pointSize()
  ylabel$minimumWidth <- 2*pt; ylabel$maximumWidth <- 2*pt
  ylabel$rotation <- 90L
  qconnect(ylabel, "variableNameDropped", invokeXtabs)

  this$table_view <- Qt$QTableView()
  table_view$setModel(qdataFrameModel(data.frame(), this))
  clearLabels()
})
```

xlabel 很简单：我们构建它，然后连接到放下信号。对于 ylabel，我们还调整旋转并根据字体大小限制宽度（否则标签宽度会反映放下文本的长度）。clearLabels 方法（未显示）只是初始化标签。

```
qsetMethod("invokeXtabs", XtabsWidget, function() {
  if (is.null(dataFrame))
    return()

  x <- xlabel$variable_name
  y <- ylabel$variable_name

  if(!is.null(table <- call_xtabs(dataFrame, x, y)))
    updateTableView(table)
})
```

我们定义一个方法来更新表格视图：

```
qsetMethod("updateTableView", XtabsWidget, function(table) {
  model <- table_view$model()
  if (length(dim(table)) == 1)
    qdataFrame(model) <- data.frame(count = unclass(table))
  else qdataFrame(model) <- data.frame(unclass(table))
})
```

最后，我们为 XtabsWidget 类中持有的数据框定义一个属性：

```
qsetProperty("dataFrame", XtabsWidget,
  write = function(dataFrame) {
    clearLabels()
    this$.dataFrame <- dataFrame
  }
)
```

剩下的就是将 VariableSelector 和 XtabsWidget 放在一起在分割窗格中，然后连接一个处理程序以保持数据集同步：

```
w <- Qt$QSplitter()
w$setWindowTitle("GUI for xtabs()")
w$addWidget(vs <- VariableSelector())
w$addWidget(tw <- XtabsWidget())
w$setStretchFactor(1, 1)
qconnect(vs, "dataFrameChanged", function() {
  tw$dataFrame <- vs$dataFrame
})
w$show(); w$raise()
```

图 15.5 显示了用户将两个变量拖放到标签上后的结果。

### 15.11 带有内部模型的小部件

虽然将模型与视图分离提供了很大的灵活性，但在实践中，操作带有内置数据模型的视图通常已经足够，并且稍微方便一些。Qt 提供了一组带有内部模型的视图小部件：

- QListWidget 用于简单的项目列表，
- QTableWidget 用于平面表，以及
- QTreeWidget 用于树形表。

根据我们的经验，这些类带来的便利并不值得牺牲模型/视图设计模式的灵活性和其他优势。特别是，QTableWidget 排除了使用 DataFrameModel，因此 QTableWidget 通常远不如基于模型的 QTableView 方便或高效。因此，我们倾向于省略对这些小部件的详细描述。然而，我们将描述 QListWidget，出于承认在 GUI 中显示一个简短、简单的项目列表是一项常见任务。

### 显示简短、简单的列表

QListWidget 是一个易于使用的小部件，用于显示一组可供选择的项目（图 15.6）。与组合框一样，我们可以通过 addItems 方法直接从字符向量填充项目：

```
list_widget <- Qt$QListWidget()
list_widget$addItems(state.name)
```

与通过 QStringListModel 填充 QListView 相比，这节省了一行代码。要清除列表中的项目，请调用 clear 方法。将项目传递给 takeItem 将从小部件中删除该特定项目。

QListWidget 实例中的项目属于 QListWidgetItem 类。

新项目可以直接通过构造函数构建：

```
item <- Qt$QListWidgetItem("Puerto Rico", list_widget)
```

要根据索引检索项目，我们调用 item 方法：

```
first <- list_widget$item(0)
first$text()
```

```
[1] "Alabama"
```

项目的许多方面都可以操作。这些大致对应于 QAbstractItemModel 中项目的内置角色。我们可以指定文本、字体、图标、状态和工具提示，以及前景色和背景色。

默认情况下，QListWidget 只允许同时选择一个项目。与其他 QAbstractItemView 派生类一样，这可以通过 selectionMode 属性调整为允许多选：

```
list_widget$selectionMode <- Qt$QListWidget$ExtendedSelection
```

我们可以以编程方式选择以 "A" 开头的州：

```
sapply(grep("^A", state.name),
function(i) list_widget$item(i - 1)$setSelected(TRUE))
```

selectedItems 方法将以列表形式返回选定的项目：

```
selected_items <- list_widget$selectedItems()
sapply(selected_items, qinvoke, "text")
```

```
[1] "Alabama" "Alaska" "Arizona" "Arkansas"
```

要处理选择的变化，请连接到 itemSelectionChanged：

```
qconnect(list_widget, "itemSelectionChanged", function() {
  selected <- list_widget$selectedItems()
  selected_text <- sapply(selected, qinvoke, "text")
  message("Selected: ", paste(selected_text, collapse = ", "))
})
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_327_0.png)

图 15.6：从 QListWidget 实例中选择项目的两种易于实现的样式：传统选择和使用复选按钮。

### 使用复选按钮进行选择

用户通常通过单击所需项目旁边的复选按钮来选择多个项目，这样往往更容易。图 15.6 中的右图显示了一个示例。复选框仅在我们显式设置项目的选中状态时才显示。可能的值为 "Checked"、"Unchecked" 和 "PartiallyChecked"。在这里，我们将所有项目设置为未选中以显示复选按钮，选中所选项目，然后关闭选择。

```
items <- sapply(seq(list_widget$count) - 1L, list_widget$item)
sapply(items, qinvoke, "setCheckState", Qt$Qt$Unchecked)
## check selected
selected <- list_widget$selectedItems()
sapply(selected, function(x) x$setCheckState(Qt$Qt$Checked))
## clear selection now
list_widget$selectionModel()$clear()
list_widget$selectionMode <- Qt$QListWidget$NoSelection
```

要获取选定的项目，我们可以像上面一样遍历项目，并调用 checkState 方法：

```
state <- sapply(items, "qinvoke", "checkState")
head(state, n = 8)      # 2 is checked , 0 not
```

```
[1] 2 2 2 2 2 0 0 0
```

对于长列表，这种循环会很耗时。在这种情况下，使用 QListView、DataFrameModel 和 "Checked-StateRole" 可能更可取。

### 15.12 实现自定义模型

通常，DataFrameModel 和 Qt 中的模型就足够了。然而，我们可以想象其他情况。例如，我们可能需要查看符合表格或层次结构的正式引用类的实例。在这种情况下，在 R 中实现自定义模型可能是合适的。我们提醒读者，这是一项重大的工作，而且不幸的是，由于频繁回调到 R，自定义模型的扩展性不佳。

### 所需方法

模型的基本接口要求至少提供 rowCount、columnCount 和 data 方法。前两个方法描述任何视图的表格大小。我们在前面的部分中已经演示了 data 方法的用法。它为特定单元格和角色向视图提供数据。例如，如果我们显示数值数据，DisplayRole 可能会格式化数值（显示固定数量的数字，例如），而 EditRole 角色可能会显示所有数字，以免丢失精度。如果未实现某个角色，应返回 NULL 值。我们还可以实现 headerData 方法来填充视图标题。

### 可编辑模型

对于可编辑模型，我们还必须实现 flags 方法以返回包含 ItemIsEditable 的标志，以及 setData 方法。当值更新时，我们应该调用 dataChanged 方法来通知视图模型的一部分已更改。该方法接受两个索引，它们共同指定表格中的一个矩形区域。

为了支持可调整大小的表格，Qt 要求我们通知视图尺寸变化。例如，实现的 insertColumns 应该在将列添加到模型之前调用 beginInsertColumns，然后在之后立即调用 endInsertColumns。

### 示例 15.3：使用自定义模型编辑数据框

本示例展示了如何创建自定义模型来编辑数据框。鉴于 DataFrameModel 支持编辑，实际上没有理由使用此模型。其目的是说明模型实现的步骤。与 DataFrameModel 相比，性能较差，因为大部分操作在 R 级别完成。我们通过将列标题放入表格的第一行，而不是重写 Qt 视图调用过于频繁的 headerData 方法，来稍微加快速度。

我们的基本构造函数只是将传递给它的数据框分配给一个 dataframe 属性。

```
qsetClass("DFModel", Qt$QAbstractTableModel,
function(DF = data.frame(Vi = character(0)),
```





![](img/b954c997605e3b9e63bd4fa3699aae4a_329_0.png)

图 15.7: 提供编辑数据帧内容的视图。底层模型子类化 QAbstractTableModel，在定制能力和响应性之间进行了权衡。

```
{
    super(parent)
    this$DF <- DF
})
```

在这里，我们配置 dataframe 属性，实现一个写入方法，以便对该属性赋值时会调用 dataChanged 方法来通知任何视图发生了更改：

```
qsetProperty("DF", DFmodel, write = function(DF) {
    this$.DF <- DF
    dataChanged(index(0, 0), index(nrow(DF), ncol(DF)))
})
```

如前所述，接口要求三个虚方法：rowCount、columnCount 和 data。前两个方法委托给 nrow 和 ncol：

```
qsetMethod("rowCount", DFmodel,
    function(index) nrow(this$DF) + 1)
qsetMethod("columnCount", DFmodel,
    function(index) ncol(this$DF))
```

然后，data 方法是要实现的主要方法。在这里，我们希望根据列中所表示变量的类来自定义数据显示，这是 S3 方法的自然用途，S3 方法正好基于此进行分派：

下面是定义显示角色的方法：

```
display_role <- function(x, row, ...) UseMethod("display_role")
display_role.default <- function(x, row)
    sprintf("%s", x[row])
```

```
display_role.numeric <- function(x, row)
sprintf("%.2f", x[row])
display_role.integer <- function(x, row)
sprintf("%d", x[row])
```

我们可以看到，数值被格式化为带有小数点。数据仍以其原生形式存储；仅为显示目的返回字符串。另一种方法是提供原始数据，并依赖 RTextFormattingDelegate 根据当前 R 配置显示数值。但是，上述方法对基本数值格式化具有更好的通用性。

我们的 data 方法具有如下基本结构（我们避免展示所有不同角色的情况）：

```
qsetMethod("data", DfModel, function(index, role) {
row <- index$row()
col <- index$column() + 1

if(role == Qt$Qt$DisplayRole) {
if(row > 0)
display_role(DF[,col], row)
else
names(DF)[col]
} else if(role == Qt$Qt$EditRole) {
if(row > 0)
as.character(DF[row, col])
else
names(DF)[col]
} else
NULL
})
```

为了允许用户编辑值，我们需要重写 flags 方法，在标志中返回 ItemIsEditable，以便任何视图都知晓此能力：

```
qsetMethod("flags", DfModel, function(index) {
if(!index$isValid())
return(Qt$Qt$ItemIsEnabled)
else {
current_flags <- super("flags", index)
return(current_flags | Qt$Qt$ItemIsEditable)
}
})
```

要编辑单元格，我们还需要实现一个方法来设置编辑后的数据。由于 data 方法为编辑角色提供字符串，setData 也会接收一个字符串。我们在 S3 泛型 fit_in 上定义了一些方法，它会将字符串强制转换回原始类型。例如：

```r
fit_in <- function(x, value) UseMethod("fit_in")
fit_in.default <- function(x, value) value
fit_in.numeric <- function(x, value) as.numeric(value)
```

setData 方法负责从代理获取值并将其赋给模型：

```r
qsetMethod("setData", DfModel, function(index, value, role) {
  if(index$isValid() && role == Qt$Qt$EditRole) {
    DF <- this$DF
    row <- index$row()
    col <- index$column() + 1
    if(row > 0) {
      x <- DF[, col]
      DF[row, col] <- fit_in(x, value)
    } else {
      names(DF)[col] <- value
    }
    this$DF <- DF
    dataChanged(index, index)
    return(TRUE)
  } else {
    super("setData", index, value, role)
  }
})
```

对于数据帧编辑器，我们可能希望将我们的表格项 API 扩展为 R 特定的。例如，此方法允许我们替换一列值：

```r
qsetMethod("setColumn", DfModel, function(col, value) {
  ## pad with NA if needed
  n <- nrow(this$DF)
  if(length(value) < n)
    value <- c(value, rep(NA, n - length(value)))
  value <- value[1:n]
  DF <- this$DF
  DF[,col] <- value
  this$DF <- DF
  dataChanged(index(0, col - 1),
              index(rowCount() - 1, col - 1))
  return(TRUE)
})
```

我们实现了一个类似于 insertColumn 方法但针对我们任务的方法。由于我们可能会添加新列，因此会调用“begin”和“end”方法来通知任何视图。

```
qsetMethod("addColumn", DFModel, function(name, value) {
  DF <- this$DF
  if (name %in% names(DF)) {
    return(setColumn(min(which(name == names(DF))), value))
  }
  beginInsertColumns(Qt$QModelIndex(),
    columnCount(), columnCount())
  DF[[name]] <- value
  this$DF <- DF
  endInsertColumns()
  return(TRUE)
})
```

为了演示我们的模型，我们构建一个实例并将其设置到视图上：

```
model <- DFModel(mtcars)
view <- Qt$QTableView()
view$setModel(model)
```

最后，我们通过定义编辑触发器并隐藏行和列标题来自定义视图：

```
trigger_flag <- Qt$QAbstractItemView$DoubleClicked |
  Qt$QAbstractItemView$SelectedClicked |
  Qt$QAbstractItemView$EditKeyPressed
view$setEditTriggers(trigger_flag)
view$verticalHeader()$setHidden(TRUE)
view$horizontalHeader()$setHidden(TRUE)
```

### 15.13 实现自定义视图

迄今为止，我们已讨论了使用 QAbstractItemView 在 QAbstractItemModel 中查看项的方法。这是 Qt 中规范的模型/视图方法。QAbstractItemView 的角色是多少有点同时地显示模型中的每个项。有时，在标签或甚至编辑小部件（如行编辑框或旋转框）等简单小部件中查看模型中的单个项很有用。例如，用于向数据库输入记录的 GUI 可能希望将其每个小部件与模型中的一列关联，一次一行。

（QDataWidgetMapper 类通过将模型中的一列（或一行）与小部件上的属性关联来促进此功能。默认情况下，用户

![](img/b954c997605e3b9e63bd4fa3699aae4a_333_0.png)

图 15.8: QDataWidgetMapper 将列中的单元格值映射到一个或多个小部件的属性。这里，行编辑小部件与所选行的模型同步。

属性被选中。用户属性被标记为小部件的主要面向用户的属性；每个类只有一个。示例是 QLineEdit 上的 text 属性。

### 示例 15.4: 将所选模型项映射到文本输入

我们将通过显示 Cars93 数据集的表格视图以及一个标签来演示 QDataWidgetMapper。当选中一行时，记录的 Model 名称将显示在标签中。首先，我们建立映射：

```
data(Cars93, package="MASS")
model <- qdataFrameModel(Cars93, editable=names(Cars93))
mapper <- Qt$QDataWidgetMapper()
mapper$setModel(model)
##
label <- Qt$QLineEdit()
mapper$addMapping(label, 1)
```

addMapping 在视图小部件与模型中的基于 0 的列索引之间建立映射。方法前缀是 add 而不是 set，因为可能存在多个映射。

接下来，我们构建一个表格视图，并建立一个处理程序，在选择时更改数据映射器的当前行：

![](img/b954c997605e3b9e63bd4fa3699aae4a_334_0.png)

图 15.9: 使用标签作为自定义视图。在此情况下，当编辑被提交时，标签将更新以反映新的均值。

```
table_view <- Qt$QTableView()
table_view$setModel(model)
qconnect(table_view$selectionModel(), "currentRowChanged",
         function(cur,prev) mapper$setCurrentIndex(cur$row()))
```

最后，我们布局我们的 GUI（图 15.8）：

```
window <- Qt$QWidget()
layout <- Qt$QVBoxLayout()
window$setLayout(layout)
layout$addWidget(table_view)
layout$addWidget(label)
```

现在，让我们考虑一个不同的问题：汇总或聚合多个模型项（例如整列），并在小部件中显示结果。例如，标签可能显示一列的均值，并且随着模型的变化，标签将被更新。`QDataWidgetMapper` 不适用于此类情况，因为它在任何给定时间仅限于模型项与小部件之间的一对一映射。下一个示例为此提出了一个临时解决方案。

### 示例 15.5: 随模型更新而更新的标签

此示例展示了如何为表格模型创建一个聚合视图。我们将子类化 QLabel 以创建一个小部件（图 15.9），该小部件同步显示给定列的均值。





在构造函数中，我们定义了一个标签属性并调用 setModel 方法：

```
qsetClass("MeanLabel", Qt$QLabel,
          function(model, column = 0, parent = NULL)
          {
            super(parent)
            this$model <- model
            this$column <- column
            updateMean() # initialize text
            qconnect(model, "dataChanged",
                     function(top_left, bottom_right) {
                       if (top_left$column() <= column &&
                           bottom_right$column() >= column)
                         updateMean()
                     })
          })
```

当模型中的数据发生变化时，我们希望更新均值的显示。在上面的代码中，我们调用这个私有方法来执行更新：

```
qsetMethod("updateMean", MeanLabel, function() {
  if(is.null(model)) {
    text <- "No model"
  } else {
    DF <- qdataFrame(model)
    colname <- colnames(DF)[column + 1L]
    text <- sprintf("Mean of '%s': %s", colname,
                    mean(DF[,colname]))
  }
  this$text <- text
}, access="private")
```

为了演示自定义视图的用法，我们将其与一个可编辑的数据帧视图一起放入一个简单的 GUI 中。当我们编辑数据时，标签中的文本会相应更新。

```
model <- qdataFrameModel(mtcars, editable = colnames(mtcars))
table_view <- Qt$QTableView()
table_view$setModel(model)
table_view$setEditTriggers(Qt$QAbstractItemView$DoubleClicked)
##
mean_label <- MeanLabel(model)
##
window <- Qt$QWidget()
layout <- Qt$QVBoxLayout()
window$setLayout(layout)
layout$addWidget(table_view)
layout$addWidget(mean_label)
```

### 15.14 查看和编辑文本文档

多行文本由 QTextEdit 小部件显示和编辑，它是 QTextDocument 模型的视图和控制器。该模型可以在多个不同的视图之间共享，从而实现缓冲区同步。

QTextEdit 支持 HTML 格式的纯文本和富文本，包括图像、列表和表格。仅显示纯文本的应用程序可能更适合使用 QPlainTextEdit，因为其更简单的布局算法使其速度更快。除此之外，QPlainTextEdit 在 API 和功能上与 QTextEdit 等效，因此我们将讨论重点放在 QTextEdit 上，这几乎不会损失普遍性。

构造函数 这里，我们创建一个 QTextEdit 实例并向其中填充一些文本。虽然文本实际上存储在 QTextDocument 实例中，但通常直接与 QTextEdit 交互就足够了：

```
text_edit <- Qt$QTextEdit()
```

底层的 QTextDocument 实例可以通过 setDocument 方法设置，但不必如此，因为构造时会创建一个。

可以通过槽 setPlainText 轻松向文档添加文本，它会替换现有文本；或者通过槽 append，它将文本作为新段落追加到缓冲区末尾。

```
text_edit$setPlainText("The quick brown fox")
text_edit$append("jumped over the lazy dog")
```

如其手册页所述，该小部件以段落和字符为单位工作，段落是一个格式化的字符串，会自动换行以适应小部件的宽度。对于纯文本，新行表示段落。

要以文本形式返回模型的内容，可以使用 toPlainText 方法：

```
text_edit$toPlainText()
```

```
[1] "The quick brown fox\njumped over the lazy dog"
```

存在硬换行符 \n，因为 append 创建了一个新段落。

当文本添加到缓冲区时，可以通过 undo 槽撤销。还有 redo 用于反转决定，以及 undoAvailable 和 redoAvailable 用于检查每个操作的可能性。

HTML 支持 除了纯文本，我们还可以添加和插入 HTML 格式的文本进行显示。可以使用槽 setHTML 和 append。toPlainText 方法将返回去除标记的文本，而 toHtml 将返回页面的源 HTML。

### 文本光标

要管理选区、插入表格和图像等特殊对象，或应用完整的格式选项，需要与文本光标对象（类 QTextCursor）交互。这里，我们获取用户可见的光标并将其移动到文档末尾：

```
n <- nchar(text_edit$toPlainText())
cursor <- text_edit$textCursor()
cursor$setPosition(n)
text_edit$setTextCursor(cursor)
```

操作光标对象并不会实际修改屏幕上光标的位置和参数。我们需要通过 QTextEdit 的 setTextCursor 方法显式设置修改后的光标对象。这种行为通常很方便，因为它允许我们修改文档的任意部分，而不影响用户光标。例如，我们可以在开头插入一个 32 x 32 像素的图像：

```
cursor$setPosition(0) # move to beginning
style <- Qt$QApplication$style()
icon <- style$standardIcon(Qt$QStyle$SP_DialogOkButton)
sz <- qsize(32L,32L)
anImage <- icon$pixmap(icon$actualSize(sz))$toImage()
cursor$insertImage(anImage)
```

在上面的代码中，我们通过 setPosition 方法移动了光标。如果将文档视为一个字符字符串，位置 i 将指第 i 个字符和第 i+1 个字符之间的空格，0 是文档的起始点。

光标的移动由枚举 QTextCursor$MoveOperation 描述，包含多个值，例如 "Start"、"End"、"StartOfLine"、"EndOfLine"、"StartOfWord"、"EndOfWord" 等。

例如，要将光标移动到第二行的开头，可以执行以下操作：

```
cursor <- text_edit$textCursor()
cursor$movePosition(Qt$QTextCursor$Start) # MoveAnchor default
cursor$movePosition(Qt$QTextCursor$Down) # down one line
text_edit$setTextCursor(cursor)
```

### 选区

选区是 QTextCursor 状态的一个组成部分。对于纯文本，选定的文本由 selectedText 方法返回：

```
text_edit$textCursor()$selectedText() # no current selection
```

```
NULL
```

NULL 值表示用户未选中任何文本。

文本光标除了位置外，还有一个锚点位置。选区是两者之间的文本。通过 movePosition 方法移动光标时，可以选择移动锚点或保持锚点不动。通常，锚点和光标位于同一位置。要以编程方式创建选区，我们需要独立于锚点移动光标。

可以将 QTextCursor$MoveMode 枚举（值为 "MoveAnchor" 和 "KeepAnchor"）指定给 movePosition 来控制此行为。这里我们将选区设置为包含第二行文本中的前三个单词。

代码如下：

```
cursor <- Qt$QTextCursor(text_edit$document())
cursor$movePosition(Qt$QTextCursor$Start) # as before
cursor$movePosition(Qt$QTextCursor$Down) # moves anchor
cursor$movePosition(Qt$QTextCursor$WordRight, # anchor fixed
                    Qt$QTextCursor$KeepAnchor, 3)
text_edit$setTextCursor(cursor)
```

传递给 movePosition 的 3 表示该操作将被调用三次。

现在我们的选区结果为：

```
cursor$selectedText()
```

```
[1] "jumped over the "
```

### 信号

QTextEdit 实例会发出多种不同的信号：textChanged（文本更改时）；cursorPositionChanged（光标位置更改时）；以及 selectionChanged（选区更改时，根据用户可见光标）。对于后者，copyAvailable 信号大体等效，只不过它传递一个布尔参数，指示选区是否非空。

```
qconnect(text_edit, "textChanged", function() {
  message("Text has changed to ", text_edit$toPlainText())
})
##
qconnect(text_edit, "cursorPositionChanged", function() {
  message("Cursor has changed. It is now in position ",
          text_edit$textCursor()$position())
})
##
qconnect(text_edit, "selectionChanged", function() {
  message("text: ", text_edit$textCursor()$selectedText())
})
```

### 格式属性

默认情况下，小部件会按输入内容换行。作为代码编辑器使用时，这并不理想。lineWrapMode 属性采用枚举 QTextEdit::LineWrapMode 的值来控制此行为：



![](img/b954c997605e3b9e63bd4fa3699aae4a_339_0.png)

图 15.10：显示当前选择中标记 "mean" 的补全候选项的上下文菜单。

```
text_edit$lineWrapMode <- Qt$QTextEdit$NoWrap
```

我们可以通过使用 FixedColumnWidth 换行模式并通过 lineWrapColumnWidth 设置计数，来在特定字符数处固定换行。

The setAlignment method aligns the current paragraph (the one with the cursor) with values from Qt::Alignment.

setAlignment 方法使用 Qt::Alignment 的值将当前段落（即带有光标的段落）对齐。

### 字符属性

The widget keeps track of a current set of formatting options on an object of class QTextCharFormat. The text-edit methods setCurrentFont, setFontFamily, and setFontWeight, among others, modify the current settings. If called when there is a selection, the change will be applied to the selection in addition to any new text.

小部件跟踪 QTextCharFormat 类对象上当前的一组格式选项。文本编辑方法 setCurrentFont、setFontFamily 和 setFontWeight 等修改当前设置。如果在有选区时调用，更改将应用于选区以及任何新文本。

### 语法高亮

The text-edit widget supports syntax highlighting through the QSyntaxHighlighter class. To implement a specific highlighting rule, we must subclass QSyntaxHighlighter and override the highlightingBlock method to apply highlighting. This is of somewhat special interest, so we will not give an example. For a syntax-highlighting R-code viewer and editor, see qeditor in the qtutils package.

文本编辑小部件通过 QSyntaxHighlighter 类支持语法高亮。要实现特定的高亮规则，我们必须子类化 QSyntaxHighlighter 并重写 highlightingBlock 方法来应用高亮。由于这有些特殊，我们将不提供示例。有关语法高亮的 R 代码查看器和编辑器，请参见 qtutils 包中的 qeditor。

### 搜索

The find method will search for a given string and adjust the cursor to select the match. For example, we can search through a standard typesetting string starting at the cursor point for the common word “qui” as follows:

find 方法将搜索给定字符串并调整光标以选中匹配项。例如，我们可以从光标位置开始，在标准排版字符串中搜索常见单词“qui”，如下所示：

```
text_edit <- Qt$QTextEdit(LoremIpsum)    # some text
text_edit$find("qui", Qt$QTextDocument$FindWholeWords)
```

[1] TRUE

```
text_edit$textCursor()$selection()$toPlainText()
```

[1] "qui"

The second parameter to find takes a combination of flags from QTextDocument::FindFlag, with values "FindBackward", "FindCaseSensitively", and "FindWholeWords".

find 的第二个参数采用 QTextDocument::FindFlag 的标志组合，值为 "FindBackward"、"FindCaseSensitively" 和 "FindWholeWords"。

### 上下文菜单

As we introduce in Section 16.3 of Chapter 16, we can enable a dynamic context menu on a widget by overriding the contextMenuEvent virtual. For our demonstration, we aim to list candidate completions based on the currently selected text:

如在第 16 章第 16.3 节中介绍的那样，我们可以通过重写 contextMenuEvent 虚函数在小部件上启用动态上下文菜单。为了演示，我们旨在根据当前选定的文本列出候选补全项：

```
qsetClass("QTextEditWithCompletions", Qt$QTextEdit)
#
qsetMethod("contextMenuEvent", QTextEditWithCompletions,
    function(event) {
    menu <- this$createStandardContextMenu()
    if (this$textCursor()$hasSelection()) {
    selection <- this$textCursor()$selectedText()
    completions <- utils::matchAvailableTopics(selection)
    completions <- setdiff(completions, selection)
    if (length(completions) > 0 && length(completions) < 25) {
    menu$addSeparator() # add actions
    sapply(completions, function(completion) {
    action <- Qt$QAction(completion, this)
    qconnect(action, "triggered", function(checked) {
    insertPlainText(completion)
    })
    menu$addAction(action)
    })
    }
    }
    menu$exec(event$globalPos())
    })
text_edit <- QTextEditWithCompletions()
```

The createStandardContextMenu method returns the base context menu, including functions like copy and paste. We add an action for every possible completion (Figure 15.10). Triggering an action will paste the completion into the document replacing the current selection with the chosen completion candidate.

createStandardContextMenu 方法返回基本上下文菜单，包括复制和粘贴等功能。我们为每个可能的补全项添加一个操作（图 15.10）。触发操作将把补全项粘贴到文档中，用所选的补全候选项替换当前选区。

Many applications have a central window that typically contains a menu bar, toolbar, an application-specific area, and a status bar at the bottom. This is known as an application window and is implemented by the QMainWindow widget. Although any widget in Qt might serve as a top-level window, QMainWindow has explicit support for a menu bar, toolbar and status bar, and also provides a framework for dockable windows.

许多应用程序都有一个中央窗口，通常包含菜单栏、工具栏、应用程序特定区域以及底部的状态栏。这被称为应用程序窗口，由 QMainWindow 小部件实现。虽然 Qt 中的任何小部件都可以作为顶级窗口，但 QMainWindow 明确支持菜单栏、工具栏和状态栏，并还为可停靠窗口提供了框架。

To demonstrate the QMainWindow framework, we will create a simple spreadsheet application (Figure 16.1). First, we construct a QMainWindow object:

为了演示 QMainWindow 框架，我们将创建一个简单的电子表格应用程序（图 16.1）。首先，我们构建一个 QMainWindow 对象：

```
main_window <- Qt$QMainWindow()
```

The region between the toolbar and status bar, known as the central widget, is completely defined by the application. We wish to display a spreadsheet, i.e., an editable table:

工具栏和状态栏之间的区域（即中央小部件）完全由应用程序定义。我们希望显示一个电子表格，即一个可编辑的表格：

```
data(mtcars)
model <- qdataFrameModel(mtcars, editable = TRUE)
table_view <- Qt$QTableView()
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_341_0.png)

图 16.1：使用 QMainWindow 实例构建的带有菜单、工具和状态栏以及可停靠窗口的 GUI 示例。

```
table_view$setModel(model)
main_window$setCentralWidget(table_view)
```

We will continue by adding a menu bar and toolbar to our window. This depends on an understanding of how Qt represents actions.

我们将继续向窗口添加菜单栏和工具栏。这取决于对 Qt 如何表示操作的理解。

### 16.1 操作

The buttons in the menu bar and toolbar, as well as other widgets in the GUI, might share the same action. Thus, it is sensible to separate the definition of an action from any individual control. An action is defined by the QAction class. As with other toolkits, an action encapsulates a command that may be shared among parts of a GUI, in this case menu bars, toolbars, and keyboard shortcuts. The properties of a QAction include the label text, icon, toolTip, statusTip, keyboard shortcut, and whether the action is enabled.

菜单栏和工具栏中的按钮以及 GUI 中的其他小部件可能共享同一个操作。因此，将操作的定义与任何单独的控件分开是合理的。操作由 QAction 类定义。与其他工具包一样，操作封装了可在 GUI 部分之间共享的命令，在此情况下为菜单栏、工具栏和键盘快捷键。QAction 的属性包括标签文本、图标、toolTip、statusTip、键盘快捷键以及操作是否启用。

We construct an action for opening a file:

我们构建一个用于打开文件的操作：

```
open_action <- Qt$QAction("Open", main_window)
```

The label text is passed to the constructor along with the parent window. We can specify additional properties, such as the text to display in the status bar when the user moves the mouse over a widget proxying the action:

标签文本连同父窗口一起传递给构造函数。我们可以指定其他属性，例如当用户将鼠标移动到代理该操作的小部件上时在状态栏中显示的文本：

```
open_action$StatusTip <- "Load a spreadsheet from a CSV file"
```

We could also set an icon:

我们还可以设置图标：

```
style <- Qt$QApplication$style()
open_action$icon <-
style$standardIcon(Qt$QStyle$SP_DialogOpenButton)
```

Actions emit a triggered signal when activated. The application should connect to this signal to implement the command behind the action:

操作在激活时会发出 triggered 信号。应用程序应连接到此信号以实现操作背后的命令：

```
qconnect(open_action, "triggered", function() {
  filename <- Qt$QFileDialog$getOpenFileName()
  table_view$model <-
  qdataFrameModel(read.csv(filename), editable = TRUE)
})
```

### 切换和单选操作

An action may have a Boolean state, i.e., it may be checkable. This is controlled by the checkable property. When a checkable action is triggered, its state is toggled and the current state is passed to the trigger handler. For example, we could have an action to toggle whether the spreadsheet will be saved on exit:

操作可以具有布尔状态，即它可以是可选中的。这由 checkable 属性控制。当可选中的操作被触发时，其状态会切换，并且当前状态会传递给触发处理程序。例如，我们可以有一个操作来切换退出时是否保存电子表格：

```
save_on_exit_action <- Qt$QAction("Save on exit", main_window)
save_on_exit_action$setCheckable <- TRUE
```

The checked property reports whether the action has been checked or not. For this type of action, we would query this on exit. For other implementations, where the action should be enacted immediately, we would connect to the changed signal.

checked 属性报告操作是否已被选中。对于此类操作，我们会在退出时查询此状态。对于其他实现（其中操作应立即执行），我们会连接到 changed 信号。

A checkable action in isolation behaves much like a check button. If checkable actions are placed together into a QActionGroup, the default behavior is such that only one is checked at once, analogous to a set of radio buttons. We could have an action for controlling the justification mode for the text entry:

孤立的可选中操作行为很像复选按钮。如果将可选中操作放在一起到 QActionGroup 中，默认行为是一次只有一个被选中，类似于一组单选按钮。我们可以有一个用于控制文本输入对齐方式的操作：

```
just_group <- Qt$QActionGroup(main_window)
just_action <- list()
just_action$Left <- Qt$QAction("Left Align", just_group)
just_action$Right <- Qt$QAction("Right Align", just_group)
just_action$Center <- Qt$QAction("Center", just_group)
supply(just_action, function(action) action$setCheckable <- TRUE)
```

Here, we connect to each action's changed signal to broadcast which button was pressed.

在这里，我们连接到每个操作的 changed 信号以广播按下了哪个按钮。

```
supply(just_action, function(action)
qconnect(action, "changed", function() {
button_number <-
which(sapply(just_action, '[[' , "checked"))
message("Button ", button_number, " was depressed")
})
})
```

We could also connect to the triggered signal of the action group. The callback is passed the action object.

我们还可以连接到操作组的 triggered 信号。回调会传递操作对象。

```
qconnect(just_group, "triggered", function(action) {
message(action$text)
})
```

### 键盘快捷键

Every platform has a particular convention for mapping key presses to typical actions. Qt abstracts some common commands via the QKeySequence::StandardKey enumeration, a member of which may refer to multiple key combinations, depending on the command and the platform. We assign the appropriate shortcuts for our "Open" action:

每个平台都有将按键映射到典型操作的特定约定。Qt 通过 QKeySequence::StandardKey 枚举抽象了一些常用命令，其成员可能引用多个按键组合，具体取决于命令和平台。我们为 "Open" 操作分配适当的快捷键：

```
open_action$setShortcut(Qt$QKeySequence(Qt$QKeySequence$Open))
```

Whenever the window has focus and the user presses the conventional key sequence, such as Ctrl+O on Windows, our action will be triggered. It is important not to confuse this shortcut mechanism with mnemonics, which

每当窗口获得焦点且用户按下常规按键序列（例如 Windows 上的 Ctrl+O）时，我们的操作将被触发。重要的是不要将此快捷键机制与助记符混淆，



通常通过在菜单项的标签文本中加下划线来表示。助记符仅在父菜单处于活动状态时才生效。在 Windows 和 Mac 上的 Qt 安装中，助记符默认处于禁用状态，因此此处不予介绍。

### 16.2 菜单栏

应用程序通常支持的操作太多，无法一次性全部显示。典型的解决方案是将操作分组为分层菜单系统。菜单栏是该层次结构的顶级入口。菜单栏的位置取决于平台。在 Mac OS X 上，应用程序共享屏幕顶部的菜单栏区域。在其他平台上，菜单栏通常位于应用程序主窗口的顶部。

我们创建一个 QMenuBar 实例并将其设置为主窗口：

```
menubar = new QMenuBar()
main_window->setMenuBar(menubar)
```

QMenuBar 实例是 QMenu 对象的容器，QMenu 对象代表子菜单。我们为“文件”和“编辑”菜单创建 QMenu，并将它们添加到菜单栏：

```
file_menu = new QMenu("File")
menubar->addMenu(file_menu)
edit_menu = new QMenu("Edit")
menubar->addMenu(edit_menu)
```

对于每个 QMenu，我们可以添加：

- 通过 addAction 方法添加一个操作，
- 通过 addSeparator 添加一个分隔符，或
- 通过 addMenu 方法添加嵌套子菜单。

我们通过填充“文件”和“编辑”菜单来演示每种操作：

```
file_menu->addAction(open_action)
file_menu->addSeparator()
file_menu->addAction(save_on_exit_action)
file_menu->addSeparator()
quit_action = file_menu->addAction("Quit")
just_menu = edit_menu->addMenu("Justification")
apply(just_action, just_menu->addAction)
```

在上面的示例中，我们利用 addAction 和 addMenu 的方便重载，它们接受字符串标题，并分别返回新的 QAction 或 QMenu。

### 16.3 上下文菜单

有时，某个操作涉及单个小部件或小部件的一部分，而不是整个应用程序。在这种情况下，菜单栏不是合适的容器。一种替代方案是将操作放置在特定于其上下文的菜单中。这称为上下文菜单。显示上下文菜单的确切用户操作取决于平台。通常，在指针位于小部件上方时单击鼠标右键即可。提供上下文菜单的最简单方法包括两个步骤。首先，将所需操作添加到小部件：

```
sort_menu <- Qt$QMenu("Sort by")
supply(colnames(qtaFrame(model)), sort_menu$addAction)
table_view$addAction(sort_menu$menuAction())
```

其次，我们配置小部件，以便在请求上下文菜单时显示操作菜单：

```
table_view$contextMenuPolicy <- Qt$Qt$ActionsContextMenu
```

简单方法在大多数情况下都适用。然而，一个局限是，操作需要在上下文菜单请求之前定义。例如，如果我们允许在电子表格中添加和删除列，则需要调整排序上下文菜单中的操作。另一个示例是代码输入小部件，弹出窗口可以列出可能的代码补全。在第 15.14 节中，我们在 contextMenuEvent 虚方法的重写中实现了文本补全弹出窗口。

如果不希望子类化，我们可以将上下文菜单策略更改为 CustomContextMenu 并连接 customContextMenuRequested 信号：

```
showCompletionPopup <- function(event, edit) {
popup <- Qt$QMenu()
completions <- utils:::matchAvailableTopics(edit$text)
completions <- head(completions, 10) # trim if large
supply(completions, function(completion) {
action <- popup$addAction(completion)
qconnect(action, "triggered",
function(...) edit$setText(completion))
})
popup$popup(edit$mapToGlobal(qpoint(0L,0L)))
}
##
edit <- Qt$QLineEdit()
edit$contextMenuPolicy <- Qt$Qt$CustomContextMenu
qconnect(edit, "customContextMenuRequested",
 showCompletionPopup, user.data = edit)
```

### 16.4 工具栏

工具栏管理频繁执行操作的紧凑布局，以便用户可以轻松访问这些操作，而不会占用过多屏幕空间。我们创建一个 QToolBar 并将其添加到主窗口：

```
toolbar <- Qt$QToolBar()
main_window$addToolBar(toolbar)
```

主窗口将工具栏放置在工具栏区域中，该区域可能包含多个工具栏。默认情况下，用户可以通过单击并拖动鼠标来重新排列工具栏。如果将工具栏从工具栏区域拖出，它将成为一个独立窗口。

要向工具栏添加项目，我们可以调用

- addAction 添加一个操作，
- addWidget 嵌入任意小部件，或
- addSeparator 在项目之间放置一个分隔符。

我们创建每个操作，设置其图标（getIcon 函数未显示），并将其存储在列表中，以便在程序后续时间轻松操作：

```
file_actions <- list()
file_actions$open <- Qt$QAction("Open", main_window)
file_actions$open$setIcon(getIcon("open"))
file_actions$save <- Qt$QAction("Save", main_window)
file_actions$save$setIcon(getIcon("save"))
plot_actions <- list()
plot_actions$barplot <- Qt$QAction("Barplot", main_window)
plot_actions$barplot$setIcon(getIcon("barplot"))
plot_actions$boxplot <- Qt$QAction("Boxplot", main_window)
plot_actions$boxplot$setIcon(getIcon("boxplot"))
sapply(file_actions, toolbar$addAction)
toolbar$addSeparator()
sapply(plot_actions, toolbar$addAction)
```

QToolBar 将操作显示为按钮，按钮的确切配置取决于工具栏样式。例如，按钮可能仅显示文本、仅显示图标，或两者都显示。默认情况下，仅显示图标。我们指示工具栏显示图标，并在其下方显示标签：

```
toolbar$setToolButtonStyle(Qt$Qt$ToolButtonTextUnderIcon)
```

默认情况下，工具栏水平排列其项目。垂直排列也是可能的；请参阅 orientation 属性。

### 16.5 状态栏

主窗口在窗口底部预留一个区域用于状态栏。状态栏用于显示有关程序当前状态的消息，以及分配给操作的任何状态提示。

状态栏是 QStatusBar 类的一个实例。我们创建一个并将其添加到窗口：

```
statusbar <- Qt$QStatusBar()
main_window$setStatusBar(statusbar)
```

状态栏中有三种类型的消息：

- 临时，消息短暂停留，例如用于状态提示；
- 正常，消息停留但可能被临时消息隐藏；以及
- 永久，消息永不隐藏并出现在最右侧。

除了消息，我们还可以将小部件嵌入状态栏。

例如，在加载数据集时，我们可以传递一条临时消息：

```
statusbar$showMessage("Load complete", 1000)
```

上面的第二个参数是可选的，指示消息的持续时间（以毫秒为单位）。如果未指定，必须使用 clearMessage() 显式清除消息。

正常和永久消息必须放置在 QLabel 中，然后像任何其他小部件一样添加到状态栏：

```
statusbar$addWidget(Qt$QLabel("Ready"))
statusbar$addPermanentWidget(Qt$QLabel("Version 1.0"))
```

### 16.6 可停靠小部件

QMainWindow 支持窗口停靠。窗口的四个边（顶部、底部、左侧和右侧）各有一个停靠区域。如果将小部件分配给停靠区域，默认情况下，用户可以将小部件在停靠区域之间拖动。如果将多个小部件放置在同一区域，它们将被分组为选项卡式笔记本。将停靠的小部件拖到停靠区域外的位置，会将小部件转换为顶级窗口。

例如，我们可以将 R 图形设备作为可停靠小部件添加。第一步是将小部件包装在 QDockWidget 中：

```
library (qtui)
device <- QT ()
dock <- Qt$QDockWidget("Device 1")
dock$setWidget(device)
```

传递给 QDockWidget 构造函数的字符串是停靠窗口的可选标签/标题。

默认情况下，停靠小部件可关闭、可移动和可浮动。这可以通过 features 属性进行调整。例如，我们可以禁用图形设备的关闭：

```
dock$features <- Qt$QDockWidget$DockWidgetMovable |
Qt$QDockWidget$DockWidgetFloatable
```

allowedAreas 属性指定停靠小部件的有效停靠区域。默认情况下，所有区域均允许。

配置停靠小部件后，我们将其添加到主窗口的左侧停靠区域：

```
main_window$addDockWidget(Qt$Qt$LeftDockWidgetArea, dock)
```

第二个图形设备可以与第一个一起添加，位于选项卡式笔记本的单独页面上：

```
device2 <- QT ()
dock2 <- Qt$QDockWidget("Device 2", device2)
main_window$addDockWidget(dock, dock2)
```

要使 dock2 成为顶级窗口，我们可以将 floating 属性设置为 "TRUE"：

```
dock2$floating <- TRUE
```





# 第四部分

## 17. tcltk 包

“工具命令语言”（Tcl）是一种脚本语言及其解释器。该语言最初由 John Ousterhout 在 20 世纪 80 年代末开发，作为一种“胶水”来组合两个或多个复杂的应用程序，随着时间的推移，它不仅被用作中间件，还演变为一种独立的开发工具。

Tk 是 Tcl 的扩展，通过 Tcl 提供 GUI 组件。Tk 最初由 John Ousterhout 于 1990 年开发。它迅速获得了广泛应用，因为当时它使得为 X11 编程 GUI 变得更容易、更快速。多年来，其他图形工具包不断发展并超越了它，但 Tk 仍然有许多用户。

Tk 有大量可用的语言绑定，包括 Perl、Python、Ruby，以及通过 tcltk 包的 R。tcltk 包由 Peter Dalgaard 开发，自 R 1.1.0 版本起已包含在基础 R 中。从那时起，该包已被用于许多 R 的 GUI 项目，最著名的是 Rcmdr GUI。tcltk2 包提供了额外的绑定，并捆绑了一些有用的外部 Tcl 代码。我们在此只关注基础 tcltk 包。

Tk 在 8.4 和 8.5 版本之间发生了重大变化，后者引入了主题小部件。许多小部件被重写，其 API 大大简化。在 tcltk 中，可以有两个不同的函数来构建类似的小部件。例如，tklabel 或 ttkLabel。后者带有 ttk 前缀，对应小部件的较新主题变体。我们假设 Tk 版本为 8.5 或更高，因为这是一个重大进步。1

尽管与 GTK+ 或 Qt 相比，Tk 作为图形工具包存在局限性，但 Tk 库广泛用于 R GUI。R for Windows 长期以来已捆绑所需的 Tk 版本，因此该平台没有安装问题。对于 Linux 用户，安装较新的库通常非常简单，而对于 Mac OS X 用户，提供的二进制安装包包含较新的 Tk 库。

1 实际上，我们假设版本为 8.5.8，这是随 R for Windows 2.13.1 版本发布的版本。

![](img/b954c997605e3b9e63bd4fa3699aae4a_351_0.png)

图 17.1：一个用于收集稍后使用的姓名的简单对话框，说明了三个基本小部件：标签、输入小部件和按钮。

Tk 拥有文档齐全的 API[10]（www.tcl.tk/man/tcl8.5）。还有几本书可作为补充。在开发本材料时，我们经常参考 Welch、Jones 和 Hobbs[1] 的著作。Walsh[13] 关于几何管理的在线样章也被研读，因为它对该主题进行了详尽的讨论。此外，Mark Roseman[9] 的 Tk 教程（www.tkdocs.com/tutorial）提供了大量细节。R 特定的文档包括 Peter Dalgaard（该包作者）的两篇优秀的 R News 文章和论文集论文[3][5][4]。James Wettenhall[14] 的一组示例也非常有指导意义。tcltk 的主要用途是在 Rcmdr 框架内。为该框架编写扩展在 John Fox（该包作者）的一篇 R News 文章[6] 中有详细记录。

### 17.1 第一个示例

在本章中，我们将通过 tcltk 包使用以下收集姓名并回显消息的小对话框示例（图 17.1），概述 Tk 及其通过 tcltk 包与 R 的接口。在后续章节中，我们将详细介绍 Tk 提供的各种小部件。

```
library(tcltk)
##
```

- [10] Tcl 核心团队。http://www.tcl.tk/man/tcl8.5/。
- [1] Jeffrey Hobbs、Brent B. Welch、Ken Jones。《Tcl 和 Tk 实用编程》。Prentice Hall，新泽西州上沙德尔河，第四版，2003 年。
- [13] Nancy Walsh。《学习 Perl/Tk：使用 Perl 构建图形用户界面》。O'Reilly，第一版，1999 年 1 月。http://oreilly.com/catalog/9781565923140。
- [9] Mark Roseman。http://www.tkdocs.com/tutorial/。
- [5] Peter Dalgaard。R-Tcl/Tk 包入门。R News，1(3):27-31，2001 年 9 月。
- [4] Peter Dalgaard。对 R-Tcl/Tk 包的更改。R News，2(3):25-27，2002 年 12 月。
- [5] Peter Dalgaard。R-Tcl/Tk 接口。载于 Kurt Hornik 和 Friedrich Leisch（编），《第 2 届分布式统计计算国际研讨会论文集》，2001 年。ISSN 1609-395X。
- [14] James Wettenhall。http://bioinf.wehi.edu.au/~wettenhall/RTclTkExamples/。
- [6] John Fox。通过“插件”包扩展 R Commander。R News，7(3):46-52，2007 年 12 月。

```
window <- toplevel()
tkwm.title(window, "Simple dialog")
##
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
##
nested_frame <- ttkframe(frame); tkpack(nested_frame)
##
label <- tklabel(nested_frame, text = "Enter your name:")
tkpack(label, side = "left")
##
text_var <- tclVar("")
entry <- tkentry(nested_frame, textvariable = text_var)
tkpack(entry)
##
button_frame <- ttkframe(frame)
tkpack(button_frame, anchor = "ne")
button <- ttkbutton(button_frame, text = "Click")
tkpack(button, side = "right")
##
handler <- function() {
  msg <- sprintf("Hello %s", tclvalue(text_var))
  print(msg)
}
tkconfigure(button, command = handler)
```

在上述内容中，第一个块定义了一个顶级窗口，第二个块定义了一个底层框架容器。然后我们定义并将三个小部件——标签、输入小部件和按钮——放入一个框架中。最后，我们添加一个回调，以响应按钮单击事件。

### 17.2 与 Tcl 交互

如上例所示，使用 tcltk 不一定需要了解底层 Tk 或 Tcl 的工作原理，尽管对这些技术及其与 tcltk 的接口方式有大致了解可能很有用。因此，我们给出一个快速概述。

尽管两者都是脚本语言，但 Tcl 的基本语法与 R 不同。例如，简单的字符串赋值将在 tclsh（Tcl shell，使用 % 作为提示符）中进行：

```
% set x {hello world}
hello world
```

与 R 不同，R 使用花括号来形成块，而此示例显示 Tcl 使用花括号而不是引号将单词分组为单个字符串。在此示例中，使用花括号而不是引号是可选的，但通常情况下不是，因为花括号内的表达式不会被求值。

上述示例将变量 x 赋值为 hello world。

一旦完成赋值，我们就可以使用 $ 前缀对存储在 x 中的值调用命令：

```
% puts $x
hello world
```

在此用法中，puts 命令只是将其参数写回终端。如果我们使用了花括号，则参数将不会被替换：

```
% puts {$x}
$x
```

在 tcltk 包中，更典型的想法是子命令。

例如，string 命令提供了 length 子命令，用于返回字符串中的字符数。

```
% string length $x
11
```

tcltk 包提供了低级函数 .Tcl，用于直接访问 Tcl 解释器：

```
library(tcltk)
.Tcl("set x {some text}")       # assignment
<Tcl>  some text
.Tcl("puts $x")                 # prints to stdout
some text
.Tcl("string length $x")        # call a command
<Tcl>  9
```

.Tcl 函数只是将命令作为文本字符串发送到 Tcl 解释器，并将结果作为 tclObj 类的对象返回（参见 ?.Tcl）。

.Tcl 函数可用于读取 Tcl 脚本，如 .Tcl("source filename")。这允许在 R 会话中运行任意 Tcl 脚本。Tcl 包可以通过 tclRequire 读取。2

2 附加包 tcltk2 同时使用这两种技术，通过一些开源 Tk 扩展来增强基础 tcltk 包。

#### tclObj 类

tcltk 包创建具有几个不同类的对象，tclObj 是主要类（tclVar 和 tclwin 是另外两个重要类）。tclObj 对象带有前导 <tcl> 打印。tclObj 类对象的字符串表示由 tclvalue 或通过 as.character 函数的强制转换返回。这两者在处理空格和换行符方面有所不同。可以转换为字符、双精度、整数和逻辑模式的向量，但一般来说，不支持直接转换复杂的 Tcl 表达式。我们可以通过 as.tclObj 创建此类对象。

#### 便捷函数

Tcl 的 Tk 扩展具有复杂的命令结构，幸运的是，tcltk 提供了一些命名更方便的函数。例如，配置标签对象（.label）文本属性的 Tcl 命令如下所示：

```
% .label configure -text "new text"
```

tcltk 包提供了相应的函数 tkconfigure。上述操作可以以类似 R 的方式完成（假设 label 是一个标签对象）：

```
tkconfigure(label, text = "new text")
```

tklabel configure 子命令的 Tk API 为

```
pathName configure ?option? ?value option value ...?
```

pathName 是标签小部件的 ID。可以从上面的对象 label 中的 label$ID 找到，或者在某些情况下是其他命令调用的返回值。在 Tk 文档中，成对的问号表示可选参数。在此情况下，我们可以不指定任何内容，返回所有选项的列表；仅指定一个选项，以查询配置的值；指定带有值的选项，以修改该选项；或者可能一次指定多个。对于 configure 等命令，通常会对应一个同名的 R 函数，带有 tk 前缀，如 tkconfigure。

为了在文本中更轻松地查阅 Tk 手册页，我们将 configure 子命令描述为 tklabel configure [options]。（R 手册页只是将读者重定向到原始 Tk 文档；理解这一点对于阅读 API 很重要。）但是，如果存在这样的函数快捷方式，我们在说明代码时通常会使用快捷方式。

某些子命令还有进一步的子命令。一个示例是设置选择。在 R 函数中，第二个命令附加一个点，如 tkselection.set。（此规则有少数必要的例外。）





tcl 函数。在 tcltk 中，tkconfigure 函数定义为

```
function(widget, ...) tcl(widget, "configure", ...)
```

tcl 函数是用于拼接 Tcl 命令、调用解释器，然后返回 tclObj 类对象的主力函数。在幕后，它

- 将 R 对象 widget 转换为上面的 pathName（使用其 ID 组件）
- 将字符串作为子命令传递（configure）
- 将 R 的 key=value 对转换为 Tcl 的 -key value 选项；命名参数仅用于 -key value 展开，我们遵循 Tcl 语言，在下文中将参数称为“选项”
- 调整任何回调函数，以允许调用 R 函数和表达式

tcl 函数使用位置来创建其命令。子命令的顺序需要与 Tk API 匹配，因此虽然 R 对象通常是第一个，但并非总是如此。

### 17.3 构造函数

在本章中，我们将只使用几个基本小部件——标签、输入小部件和按钮——来说明 tcltk 的用法，容器和小部件的更多细节留到后面介绍。

与 GTK+ 等工具包不同，tcltk 中小部件的构建与小部件层次结构相关联。Tk 小部件作为父对象的子项构建，父对象在构造函数中指定。当使用 Tk shell wish，或通过 Tcl 命令 package require Tk 加载 Tk 包时，会创建一个名为“.”的顶级窗口。（在 R 中这是 .TkRoot。）在上面的变量名 .label 中，点号指代顶级窗口。在 tcltk 中，顶级窗口通过 tktoplevel 构造函数单独创建，如示例中所示：

```
window <- tktoplevel()
```

顶级窗口将在第 18 章中详细介绍。其他小部件构造函数要求将父小部件指定为构造函数的第一个参数。示例中给出了典型调用。

```
label <- tklabel(nested_frame, text = "Enter your name:")
```

选项 小部件构造函数的第一个参数是父容器；随后的参数以 key=value 对形式给出，用于指定构造函数的选项。Tk API 列出了这些选项及其描述。

对于简单标签，可能的选项有：anchor、background、font、foreground、justify、padding、relief、text 和 wraplength。此外还有标准选项 class、compound、cursor、image、state、style、takefocus、text、textvariable、underline 和 width。（虽然显然很长，但此列表相比 tklabel 的选项已大幅精简，tklabel 的选项还包含许多样式属性的选项。）

许多选项的含义从其名称即可清楚明白。主要选项 text 接受一个字符串。如果标签包含换行符，则将是多行的。padding 参数允许指定标签文本与小部件边界之间的像素空间。可以设置为四个值（左、上、右、下），或更少，其中 bottom 默认等于 top，right 默认等于 left，top 默认等于 left。relief 参数指定标签周围 3-D 效果的外观（如果指定）。可能的值为 “flat”、“groove”、“raised”、“ridge”、“solid” 和 “sunken”。

### 函数 tkconfigure 和 tkcget

选项值可以通过构造函数设置，或之后通过 tkconfigure 进行调整。通过仅将小部件作为参数调用 tkconfigure，可以查看可调整选项的列表（Tcl 代码形式）。

```
head(as.character(tkconfigure(label))) # first 6 only
```

```
[1] "-background frameColor FrameColor {} {}"
[2] "-foreground textColor TextColor {} {}"
[3] "-font font Font {} {}"
[4] "-borderwidth borderWidth BorderWidth {} {}"
[5] "-relief relief Relief {} {}"
[6] "-anchor anchor Anchor {} {}"
```

tkcget 函数返回选项的值（同样作为 tclObj 对象）。选项可以有两种指定方式：使用带前导短横线的 Tk 风格，或使用 R 约定，即 NULL 值表示返回值而不设置它。

```
tkcget(label, "-text") # retrieve text property
```

```
<Tcl> Enter your name:
```

```
tkcget(label, text = NULL) # alternate syntax
```

```
<Tcl> Enter your name:
```

### 强制转换为字符

如前所述，tclObj 对象可以以两种方式强制转换为字符。通过 as.character 的转换会按空白符拆分返回值：

```
as.character(tkget(label, text = NULL))
```

```
[1] "Enter" "your" "name:"
```

而通过 tclvalue 函数的转换则不会：

```
tclvalue(tkget(label, text = NULL))
```

```
[1] "Enter your name:"
```

### tkwidget 函数

构造函数调用 tkwidget 函数，该函数返回 tkwin 类对象。（在 Tk 中，“window”一词用于指代绘制的小部件，而不仅仅是顶级窗口。）例如，

```
str(button)
```

```
List of 2
$ ID : chr ".1.1.2.1"
$ env:<environment: 0x1032edd40>
- attr(*, "class")= chr "tkwin"
```

返回的小部件对象是带有两个组件的列表：一个 ID 和一个环境。ID 组件保存构建的小部件的唯一 ID。这是一个字符串，例如 ".1.2.1"，来自对象的小部件层次结构。此值由 tcltk 包在幕后生成，使用数值来跟踪层次结构。env 组件包含一个环境，用于保存子窗口数、父窗口以及任何回调函数。这有助于确保小部件的任何副本都引用同一个对象。[4] 由于构建新小部件需要其父对象的 ID 和环境，tkwidget（因此任何构造函数）的第一个参数 parent 必须是 tkwin 对象，而不仅仅是其字符 ID，这与 tcl 函数的情况不同。

### 几何布局管理器

在示例中，我们看到了多次 tkpack 调用。例如，

```
tkpack(frame, expand = TRUE, fill = "both")
tkpack(label, side = "left")
tkpack(entry)
tkpack(button_frame, anchor = "ne")
```

与 Qt 类似，构建新小部件时不会自动映射。Tk 使用几何布局管理器来指定小部件将在父容器中如何绘制。我们将在第 18 章中讨论两种此类几何布局管理器：tkpack 和 tkgrid。

tkpack 命令以盒状方式将小部件打包到父容器中。示例展示了各种参数，用于调整子组件的位置，以及在空间过剩时如何分配空间。

### Tcl 变量

在我们的示例中，按钮和标签小部件的 text 属性通过调用其构造函数来配置。许多小部件允许使用独立的 Tcl 变量来指定一个或两个重要属性的替代方法。

在示例中对 ttkentry 的调用中，我们有：

```
text_var <- tclVar("")
entry <- ttkentry(g, textvariable = text_var)
```

第一行定义了一个 tclVar 类的新对象，在定义输入小部件时用于 textvariable 选项。该变量与小部件动态绑定，因此对变量的更改会传播到 GUI。（Tcl 变量是模型，小部件是模型的视图。）Tcl 变量可以与多个小部件一起使用，从而实现简单的同步形式。

涉及的基本函数是 tclVar（用于创建 Tcl 变量）、tclvalue（用于获取赋值）和 tclvalue<-（用于修改值）。

```
tclvalue(text_var) <- "Somebody's name"
tclvalue(text_var)
```

```
[1] "Somebody's name"
```

Tcl 变量有一个唯一标识符，由 as.character 返回：

```
as.character(text_var)
```

```
[1] ":Rtcl1"
```

Tcl 变量的优点类似于 MVC 范式——单个数据源的更改可以自动传播到多个小部件。如果相同文本需要出现在不同位置，建议使用 Tcl 变量。一个缺点是，在回调中，变量不会传递给回调，也无法从对象本身中恢复。因此，必须通过 R 的作用域规则来查找它。（在第 19.2 节中，我们展示了一种解决方法。）





该包还提供了函数 `tclArray` 来存储 Tcl 变量数组。常规列表方法 `[` 和 `$` 及其赋值形式也可用于数组，但值仅通过名称引用，而非索引：

```
x <- tclArray()      # no init
x$one <- 1; x[[2]] <- 2   # $<- and [[<-
x[[1]]             # no match by index
```

```
NULL
```

```
names(x)          # the stored names
```

```
[1] "2" "one"
```

```
x[['?']]            # match by name, not index
```

```
<Tcl> 2
```

## 命令

在按钮的定义中我们看到了：

```
button <- ttkbutton(button_frame, text = "Click")
#
handler <- function() {
  msg <- sprintf("Hello %s", tclvalue(text_var))
  print(msg)
}
tkconfigure(button, command = handler)
```

按钮小部件用于启动某些操作或命令，command 选项用于指定此内容。这可以作为函数或表达式给出，尽管我们仅说明前者。命令通过在按钮上单击并释放鼠标、在按钮获得焦点时按空格键，或调用小部件的 ttkbutton invoke 子命令来触发。

command 选项适用于许多小部件，但它不是调用函数的唯一方式，因为 Tk 还允许我们绑定到各种类型的事件（例如，按钮单击）。有关 tcltk 中回调的更多内容将在第 17.4 节中解释。

## 主题

如前所述，较新的主题小部件具有一个样式，该样式根据小部件的状态确定其绘制方式。将样式属性与小部件分离，而不是为每个小部件构建设置这些属性，这使得更改 GUI 的外观变得更加容易，也更容易维护代码。一组样式构成一个主题。可用的主题取决于系统。默认主题允许 GUI 具有操作系统的原生外观和感觉。（对于较旧的 Tk 小部件，情况绝非如此）。

在我们的示例中，顶级窗口通过以下命令在其内部立即打包了一个框架：

```
window <- tktoplevel()
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
```

tkpack 的参数设置为使框架扩展并填充顶级窗口分配的所有空间。由于顶级窗口不是主题小部件，不这样做可能会留下奇怪的视觉效果，请参见图 17.2。

![](img/b954c997605e3b9e63bd4fa3699aae4a_360_0.png)

图 17.2：主题对话框与非主题对话框的比较。非主题对话框（右侧）不使用内部 ttkframe，除了没有填充外，颜色也不匹配。

没有内置命令来返回主题，因此我们使用 .Tcl 调用适当的 names 子命令：

```
.Tcl("ttk::style theme names")
```

```
<Tcl> clam alt default classic
```

use 子命令用于设置主题：

```
.Tcl("ttk::style theme use clam")
```

## 主题小部件的状态

主题小部件（具有 ttk 构造函数的小部件）具有一个状态，用于确定在绘制小部件时应用哪个样式。这些状态可以通过 state 命令调整，并通过 instate 命令查询。例如，要查看按钮小部件 b 是否具有焦点，我们有：

```
as.logical(tcl(button, "instate", "focus"))
```

```
[1] FALSE
```

要将小部件设置为对用户输入不敏感，我们有：

```
tcl(button, "state", "disabled") # not sensitive
```

```
<Tcl> !disabled
```

状态是位，可以通过在值前加 ! 来取反：

```
tcl(button, "state", "!disabled") # sensitive again
```

```
<Tcl> disabled
```

完整的状态列表在 ttk::widget 的手册页中。

主题的编写将不予介绍，但在示例 18.5 中我们展示了如何为按钮创建新样式。该主题在 Roseman 的 Tk 教程中有详细介绍。

## 窗口属性和状态：tkwinfo

对于小部件，函数 tkget 用于获取其选项的值。如果它是主题小部件，则实例命令返回其状态值。

要查询小部件所在窗口的值，使用 tkwinfo 函数。当小部件被映射时，它们渲染到的“窗口”具有属性，例如类或大小。tcltk 提供了一些子命令，但绝非穷尽。相反，可以将子命令作为参数传递给 tkwinfo。如果子命令的 API 形式为

```
winfo subcommand_name window
```

tkwinfo 的规范顺序相同（小部件不是第一个参数）。例如，标签的类³由 class 子命令返回：

```
tkwinfo("class", label)
```

```
<Tcl> TLabel
```

在此示例中，窗口（即 label）可以作为 R 对象或通过其字符 ID 指定。这很有用，因为某些函数的返回值是 ID。例如，children 子命令返回 ID。下面的 as.character 函数将这些强制转换为 ID 向量。

```
(children <- tkwinfo("children", window))
```

```
<Tcl> .4.1 .4.2
```

```
sapply(as.character(children), function(i) tkwinfo("class", i))
```

³小部件的类更像是一个属性，不应与面向对象意义上的 class 混淆。类在内部用于绑定和样式。

```
$'.4.1'
<Tcl> TButton
```

```
$'.4.2'
<Tcl> TButton
```

有几种可能的子命令。这里列出其中几个。`tkwinfo` geometry 子命令以 width x height + x + y 的形式返回小部件窗口的位置和大小；子命令 `tkwinfo` height、`tkwinfo` width、`tkwinfo` x 或 `tkwinfo` y 可用于仅返回这些部分。`tkwinfo` exists 命令如果窗口存在则返回 1（TRUE），否则返回 0；`tkwinfo` ismapped 子命令如果窗口当前被映射（绘制）则返回 1 或 0；`tkwinfo` viewable 子命令类似，但它检查所有父窗口是否也被映射。

为了遍历小部件层次结构，我们可以使用 `tkwinfo` parent 子命令，它返回组件的直接父级；`tkwinfo` toplevel，它返回顶级窗口的 ID；以及 `tkwinfo` children，如果对象是容器（例如顶级窗口），它返回所有直接子组件的 ID。

## 颜色和字体

颜色和字体通常通过主题指定，但有时希望对其进行自定义。

标签颜色可以通过其 foreground 属性设置。颜色可以通过名称指定（用于常见颜色），或通过 Web 编程中常见的十六进制 RGB 值指定。

```
tconfigure(label, foreground = "red")
tkconfigure(label, foreground = "#00aa00")
```

要查找十六进制 RGB 值，可以使用 `rgb` 函数从 [0,1] 的强度创建 RGB 值。`R` 函数 `col2rgb` 可以将命名颜色转换为 RGB 值。`as.hexmode` 函数将以十六进制表示法显示整数。

在示例 19.2 中，我们展示了如何修改样式（而不是 foreground 选项）来更改输入小部件中的文本颜色。

## 字体

字体比颜色稍微复杂一些。Tk 8.5 版本遵循集中样式选项的做法，以保持一致性、易于维护代码和易于主题化，这使得更改单个小部件的字体属性变得更加困难。要为标签设置字体，而不是指定字体属性，我们使用预定义的字体名称配置字体选项，例如

```
tconfigure(label, font = "TkFixedFont")
```

### 表 17.1：主题定义的标准字体名称。

| 标准字体名称 | 描述 |
|---|---|
| TkDefaultFont | 所有未另行指定的 GUI 项目的默认字体 |
| TkTextFont | 文本小部件的字体 |
| TkFixedFont | 等宽字体 |
| TkMenuFont | 菜单栏字体 |
| TkHeadingFont | 列标题的字体 |
| TkCaptionFont | 标题字体（对话框） |
| TkSmallCaptionFont | 较小的标题字体 |
| TkIconFont | 图标和文本字体 |

“TkFixedFont”值是标准字体名称之一，在此情况下用于使用等宽字体。标准名称的完整列表在表 17.3 中提供。每个主题相应地设置这些默认值。

## 使用 tkfont.create

tkfont.create 函数可用于创建新字体，如以下命令所示：

```
tkfont.create("our_font", family = "Helvetica", size = 12,
weight = "bold")
```

```
<Tcl> our_font
```

```
tkconfigure(label, font = "our_font")
```

由于字体系列取决于系统，只有“Courier”、“Times”和“Helvetica”保证存在。函数 tkfont.families 返回安装中可用字体系列的列表。图 17.3 显示了 Mac OS X 机器上一些可用字体系列的显示。详情请参见示例 20.7。

tkfont.create 的参数是可选的。size 参数指定像素大小。weight 参数可用于指定“bold”或“normal”。此外，slant 参数可用于指定 roman（正常）或“italic”。最后，underline 和 overstrike 可以设置为 TRUE 或 FALSE 值。

## 字体度量

平均字符大小在设置某些组件的宽度和高度时很重要。（例如，文本小部件以行而非像素指定其高度。）可以使用 tkfont.measure 和 tkfont.metrics 查找这些大小。尽管比例字体的平均文本大小有所不同，但通常使用 M 字符的大小。

```
font_measure <- tcl("font", "measure", "TkTextFont", "M")
font_width <- as.integer(tclvalue(font_measure))
```



![](img/b954c997605e3b9e63bd4fa3699aae4a_364_0.png)

图 17.3：可滚动框架小部件（参见示例 20.7），显示系统上的可用字体。

```
tmp <- tkfont.metrics("TkTextFont", "linespace" = NULL)
font_height <- as.numeric(tclvalue(tmp))
#
c(width = font_width, height = font_height)
```

| 宽度 | 高度 |
|------|------|
| 10   | 14   |

## 图像

许多 tcltk 小部件，包括标签和按钮，都可以显示图像（在这些情况下，可以有或没有伴随的文本标签）。构建要显示的图像类似于构建新字体，即创建一个新图像对象，可由各种小部件重复使用。这种资源的共享使用减少了内存消耗，是享元设计模式的一个示例。

图像由 tkimage.create 函数创建。以下命令展示如何从当前目录的文件 tclp.gif 创建图像对象：

```
tkimage.create("photo", "::img::tclLogo", file = "tclp.gif")
```

```
<Tcl> ::img::tclLogo
```

第一个参数 "photo" 指定使用全彩色图像（此选项也可以是 "bitmap"，但那更多是遗留选项）。4 第二个参数指定对象的名称。我们遵循 Tk 手册的建议，在名称前加上 `::img::` 前缀，以免不小心覆盖任何现有的 Tcl 命令。（命令 `tcl("image", "names")` 将返回所有定义的图像名称。）第三个参数 file 指定图形文件。基本 Tk 图像命令只能显示 GIF 和 PPM/PNM 图像。不幸的是，不是许多 R 设备输出这些格式。（GD 设备驱动程序可以。）我们可能需要系统实用程序来转换为允许的格式，或安装可以显示其他格式的附加 Tcl 包。

要使用图像，需将图像名称指定给 image 选项：

```
label <- tklabel(window, image = "::img::tclLogo",
text = "logo text", compound = "top")
```

默认情况下文本不会显示。compound 参数可取 "text"、"image"（默认）、"center"、"top"、"left"、"bottom" 或 "right" 之一，指定标签相对于文本的位置。

### 图像操作

一旦创建了图像，就有几个选项可以操作图像。这些选项在 Tk 手册页的 photo 部分，而不是 image 部分。例如，要更改调色板，使显示图标时仅使用十六种灰色而非全彩色，可以发出命令

```
tkconfigure("::img::tclLogo", palette = 16)
```

其他命令允许我们缩放图像（copy zoom 和 copy subsample）。

### 17.4 事件和回调

按钮小部件具有 command 选项，用于分配回调，当用户单击鼠标点击按钮时（以及其他方式）会调用该回调。除了这些命令外，我们可以使用 `tkbind` 来响应用户可能发起的许多其他事件来调用回调。基本调用是 `tkbind(tag, event, script)`。

4 `tkrplot` 包允许第三个选项 `Bplot`。该包具有高级命令 `tkrplot`，但低级用法 a) 调用 `my.tkdev(scale = 1, vscale = 1)`，b) 创建图形，以及 c) 通过 `tkimage.create("Rplot", img_name)` 创建图像对象，将生成我们可以使用的新图像对象。

### 标签

标签对象比小部件（或其 id）更通用。它可以是：

- **小部件的名称**，在这种情况下，命令将绑定到该小部件；

- **顶级窗口**，在这种情况下，命令将绑定到窗口及其所有内部小部件的事件；

- **小部件类**，例如 "TButton"，在这种情况下，所有此类小部件都将获得绑定；或

- **值 "all"**，在这种情况下，应用程序中的所有小部件都将获得绑定。

这种灵活性使得创建键盘加速器变得容易。例如，以下内容模仿 Linux 快捷键 Control-q 以关闭窗口。

```
window <- tktoplevel()
button <- tkbutton(window, text = "Some widget with focus")
tkpack(button)
tkbind(window, "<Control-q>", function() tkdestroy(window))
```

通过绑定到顶级窗口，我们确保无论哪个小部件获得焦点，命令都将由键盘快捷键调用。

### 事件

当然，可能的事件（或事件序列）因小部件而异。此外，这些事件可以以几种方式指定。

下面的示例使用两种类型的事件。单个按键事件，例如 "C" 或 "O"，可以调用命令，并仅通过其字符指定，而按回车键的事件则使用 Return 指定。在以下内容中，我们将按键绑定到顶级窗口，并将回车事件绑定到默认类 TButton 的任何按钮。

```
window <- tktoplevel()
label <- tklabel(window, text = "Click Ok for a message")
button1 <- tkbutton(window, text = "Cancel",
                    command = function() tkdestroy(window))
button2 <- tkbutton(window, text = "Ok", command=function() {
    print("initiate an action")
})
apply(list(label, button1, button2), tkpack)
##
tkbind(window, "C", function() tcl(button1, "invoke"))
tkconfigure(button1, underline = 0)
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_367_0.png)

图 17.4：显示带有下划线属性的按钮的简单 GUI。下划线字母与绑定到顶级窗口以调用按钮相匹配。

```
##
tkbind(window, "O", function() tcl(button1, "invoke"))
tkconfigure(button2, underline = 0)
tkfocus(button2)
##
tkbind("TButton", "<Return>", function(W) {
    tcl(W, "invoke")
})
```

我们使用 underline 选项修改了按钮，以向用户指示“C”和“O”键将启动某些操作（图 17.4）。我们的回调只是导致相应的按钮调用其命令。后者使用百分比替换（如下），这是 Tk 将有关事件的信息传递给回调的方式。

### 带修饰符的事件

更复杂的事件可以使用模式描述

```
<modifier-modifier-type-detail>.
```

“类型”的示例是 <KeyPress> 或 <ButtonPress>。上面使用的事件 <Control-q> 具有类型 q 和修饰符 Control，而 <Double-Button-1> 使用详细信息 1 来指示哪个鼠标按钮。修饰符和类型的完整列表在 bind 的手册页中描述。一些常见的修饰符是 Control、Alt、Double 和 Triple。事件类型是标准 X 事件类型，以及一些缩写。这些也列在 bind 手册页中。一些常用的有 Return（如上）、ButtonPress、ButtonRelease、KeyPress、KeyRelease、FocusIn 和 FocusOut。

### 窗口管理器事件

一些事件基于窗口管理器事件。<Configure> 事件在组件大小调整时发生。<Map> 和 <Unmap> 事件在组件绘制或取消绘制时发生。

### 虚拟事件

最后，事件可能是“虚拟事件”。这些表示为 <<EventName>>。事件 man 页中列出了预定义的虚拟事件。这些包括使用菜单时的 <<MenuSelect>>、文本小部件的 <<Modified>>、文本小部件的 <<Selection>>，以及用于剪贴板操作的 <<Cut>>、<<Copy>> 和 <<Paste>>。可以使用 tkevent.add 函数生成新的虚拟事件。该函数至少需要两个参数，即事件名称和将启动该事件的序列。事件 man 页中有来自 Emacs 世界的这些示例：

```
tkevent.add("<<Paste>>", "<Control-y>")
tkevent.add("<<Save>>", "<Control-x><Control-s>")
```

除了在执行序列时发生的虚拟事件外，tkevent.generate 可用于为小部件强制触发事件。该函数需要一个小部件（或其 ID）和事件名称。其他选项可用于指定替换值，如下所述。为了说明，此命令将为按钮 button 生成 <<Save>> 事件：

```
tkevent.generate(button, "<<Save>>")
```

示例 17.1 使用虚拟事件实现拖放功能。

### 回调

tcltk 包以与 Tk 不同的方式实现回调，因为回调函数是 R 函数，而不是 Tk 过程。这更加方便，但引入了一些细微差别。在 tcltk 中，这些回调可以是表达式（未求值的调用）或函数。我们仅使用后者。基本回调函数不需要任何参数，而带有参数的回调仅接收传入的百分比替换。

回调的返回值通常不重要，尽管我们将看到在输入小部件的验证框架（第 19.2 节）中它可能很重要。5

5 返回值处理的差异可能使将某些 Tk 代码移植到 tcltk 变得困难。例如，用于停止回调链的 break 命令不起作用。





tkbind another time will replace the callback. To remove a callback, simply assign a new callback that does nothing.⁶

## 百分号替换

我们无法将任意用户数据传递给回调；相反，此类值必须通过 R 通常的作用域规则来查找。但是，Tk 提供了一种称为百分号替换的机制，用于将事件相关信息传递给绑定到该事件的回调。基本思路是，在 Tcl 回调中，%X 形式的表达式（X 为不同字符）将被来自事件的值所替换。在 tcltk 中，如果回调函数有一个参数 X，则该变量将对应 %X 指定的值。替换的完整列表在 bind 手册页中。一些有用的替换包括 x 和 X，用于指定鼠标单击的相对或绝对 x 位置（差异可通过小部件的 rootx 属性找到），y 和 Y 用于 y 位置，k 和 K 用于 <KeyPress> 事件的键码（ASCII）和键符号，以及 W 用于引用触发回调绑定事件的小部件 ID。

下面的简单示例说明了相关步骤，而示例 17.1 将加以应用。

```
window <- tktoplevel()
button <-
  ttkbutton(window, text = "Click me for the x,y position")
tkpack(button)
tkbind(button, "<ButtonPress-1>", function(w, x, y, X, Y) {
  print(w)      # an ID
  print(c(x, X)) # character class
  print(c(y, Y))
})
```

## after 命令

Tcl 命令 after 会在指定延迟（以整数形式表示的毫秒数）后执行命令，且在等待延迟期间不会中断控制流。该函数的调用方式如下：

```
ID <- tcl("after", 1000, function() print("1 second passed"))
```

after 返回的 ID 可用于在命令执行前将其取消。要重复执行命令，可以采用如下方式：

```
after_ID <- ""
some_flag <- TRUE
```

这种事件处理可能会阻止我们将某些 Tk 代码移植到 tcltk。在这些情况下，我们可以考虑直接 source Tcl 代码。

```
repeat_call <- function(ms = 100, f) {
after_ID <- tcl("after", ms, function() {
if(someFlag) {
f()
after_ID <<- repeat_call(ms, f)
} else {
tcl("after", "cancel", after_ID)
}
})
}
repeat_call(2000, function() {
print("Running. Set someFlag <- FALSE to stop.")
})
```

## 示例 17.1：拖放

这个相对复杂的示例展示了使用事件框架在两个小部件之间实现拖放行为的几种不同方式。初次阅读时完全可以跳过。

与 Rgtk2 和 gqbase 相比，tcltk 中实现拖放需要更多工作，因为没有提供现成的框架。

下面我们将介绍将一个小部件设为拖放源、另一个设为拖放目标所需的步骤。基本思路是，当正在拖动一个值时，光标所在的小部件会生成虚拟事件。如果该小部件有监听这些事件的回调，则可以处理拖放操作。

首先，我们创建一个简单的 GUI 来容纳三个小部件。我们使用按钮进行拖放，但这仅出于方便。在实际应用中会使用其他小部件。

```
window <- tktoplevel()
b_drag <- tkbutton(window, text = "Drag me")
b_drop <- tkbutton(window, text = "Drop here")
tkpack(b_drag)
tkpack(tklabel(window, text = "Drag over me"))
tkpack(b_drop)
```

开始之前，我们定义三个全局变量，这些变量可在拖放源之间共享，以跟踪拖放状态。

```
.dragging <- FALSE # currently dragging?
.drag_value <- "" # value to transfer
.last_widget_id <- "" # last widget dragged over
```

要设置拖放源，我们绑定三个事件：鼠标按钮按下、鼠标移动和鼠标按钮释放。对于鼠标按钮按下事件，我们设置三个全局变量的值。

7 示例代码的构思源自 http://wiki.tcl.tk/416

```
tkbind(b_drag, "<ButtonPress-1>", function(W) {
    .dragging <<- TRUE
    .drag_value <<- as.character(tkcget(W, text = NULL))
    .last_widget_id <<- as.character(W)
})
```

这会立即启动拖动。更常见的策略是记录鼠标单击的位置，然后在检测到一定最小移动后启动拖动。

对于鼠标移动，我们要做几件事。首先，我们设置光标以指示拖放操作。光标的选择有点过时。注释引用了一个网页，展示了如何从 xbm 文件加入自定义光标，但这在所有平台上都不适用（例如 OS X 和 Aqua）。设置光标后，我们查找光标悬停所在的小部件 ID。我们使用 tkwinfo 查找包含光标 x 和 y 坐标的小部件。然后，我们为该小部件生成 <<DragOver>> 虚拟事件，如果该小部件与之前的“最后一个小部件”不同，则生成 <<DragLeave>> 虚拟事件。

```
tkbind(window, "<B1-Motion>", function(W, X, Y) {
    if(! .dragging) return()
    ## see cursor help page in API for more options
    ## For custom cursors cf. http://wiki.tcl.tk/8674.
    tkconfigure(W, cursor = "coffee_mug") # set cursor
    win <- tkwinfo("containing", X, Y) # widget mouse is over
    if(as.logical(tkwinfo("exists", win))) # does widget exist?
        tkevent.generate(win, "<<DragOver>>")
    ## generate drag leave if we left last widget
    if(as.logical(tkwinfo("exists", win)) &&
        nchar(as.character(win)) > 0 &&
        length(.last_widget_id) > 0) { # if not character(0)
        if(as.character(win) != .last_widget_id)
            tkevent.generate(.last_widget_id, "<<DragLeave>>")
    }
    .last_widget_id <<- as.character(win)
})
```

最后，如果释放按钮，我们为光标所在的小部件生成 <<DragLeave>> 和，最重要的是，<<DragDrop>> 虚拟事件。

```
tkbind(b_drag, "<ButtonRelease-1>", function(W, X, Y) {
    if(! .dragging) return()
    w <- tkwinfo("containing", X, Y)
    if(as.logical(tkwinfo("exists", w))) {
        tkevent.generate(w, "<<DragLeave>>")
        tkevent.generate(w, "<<DragDrop>>")
        tkconfigure(w, cursor = "")
    }
    .dragging <- FALSE
    .last_widget_id <- ""
})
```

要设置拖放目标，我们将上面生成的虚拟事件的回调绑定到小部件。对于 <<DragOver>> 事件，我们使小部件处于活动状态，以便它看起来准备好接收拖放值。

```
tkbind(b_drop, "<<DragOver>>", function(W) {
  if (.dragging) {
    tcl(W, "state", "active")
  }
})
```

如果拖放事件在未放下的情况下离开小部件，我们将状态改回非活动状态。

```
tkbind(b_drop, "<<DragLeave>>", function(W) {
  if (.dragging) {
    tkconfigure(w, cursor = "")
    tcl(W, "state", "!active")
  }
})
```

最后，如果发生 <<DragDrop>> 虚拟事件，我们将小部件的值设置为全局变量 .drag_value 中存储的值。

```
tkbind(b_drop, "<<DragDrop>>", function(W) {
  tkconfigure(W, text = .drag_value)
  .drag_value <- ""
})
```

### 18.1 顶层窗口

顶层窗口通过 tk 顶层构造函数创建。基本选项包括指定首选宽度和高度，以及通过 menu 参数指定菜单栏。（菜单将在第 20.3 节中介绍。）

其他属性可以通过 Tk 命令 wm 进行查询和设置。该命令有多个子命令，从而产生诸如 tkwm.title 等 tcltk 函数，该函数用于设置窗口标题。对于所有此类函数，顶层窗口对象或其 ID 必须是第一个参数。在这种情况下，新标题是第二个参数。

### 抑制初始绘制

构造顶层窗口时，没有选项可以不显示它。但是，我们可以使用 tclServiceMode 函数通过 Tk 挂起/恢复任何小部件的绘制。该函数接受一个逻辑值，指示应挂起小部件的更新。我们可以将值设置为 FALSE，初始化小部件，然后设置为 TRUE 以显示小部件。要将已绘制的窗口图标化，可以使用 tkwm.withdraw 函数，并使用 tkwm.deiconify 函数将其恢复。在构建复杂 GUI 时，这些函数都很有用，因为小部件的绘制可能看起来很慢。（同样可以通过 tkwm.state 函数，使用 "withdraw" 或 "normal" 选项来完成。）

### 窗口大小

顶层窗口的首选大小可以通过构造函数的 width 和 height 参数进行配置。负值表示窗口不会请求任何大小。顶层窗口的绝对大小和位置（以像素为单位）可以通过 tkwm.geometry 函数进行查询或指定。几何信息以字符串形式指定，如第 17.3 节中 tkwinfo 所述。如果该字符串为空，则窗口将调整大小以容纳其子组件。





tkwm.resizable 函数可用于禁止调整顶级窗口的大小。语法允许约束宽度或高度。以下命令将防止调整顶级窗口的宽度和高度。

```
tkwm.resizable(v, FALSE, FALSE) # width first
```

调整窗口大小时，可以使用 tkwm.minsize 和 tkwm.maxsize 约束最小和最大尺寸。宽高比（width/height）可通过 tkwm.aspect 设置。

对于可调整大小的窗口，可以使用 ttk::sizegrip 小部件添加一个可视区域（通常是右下角），供用户用鼠标抓取以调整窗口大小。在某些操作系统（例如 Mac OS X）上，这些由窗口管理器自动添加。

### Dialog windows

对于对话框，一个顶级窗口可以与另一个顶级窗口相关联。函数 tkwm.transient 允许将其第二个参数指定为主窗口（参见示例 18.1）。新窗口将镜像主窗口的状态，包括主窗口被撤销的情况。

对于某些对话框，可能不希望窗口管理器用标题栏等装饰窗口。命令 tktoplevel wm overrideredirect logical 接受一个逻辑值，指示窗口是否应被装饰。并非所有窗口管理器都遵循此设置。

### Bindings

顶级窗口的绑定会向下传播到所有子小部件。如果希望为所有子项使用相同的绑定，则只需为顶级窗口指定一次（参见第 17.4 节，其中键盘快捷键以这种方式定义）。

tkwm.protocol 函数（而非 tkbind）用于将命令分配给窗口管理器事件，最常见的是用户单击窗口装饰上的关闭按钮时的删除事件。顶级窗口可以通过 tkdestroy 函数或用户单击正确的窗口装饰来移除。单击窗口装饰时，窗口管理器会发出 "WM_DELETE_WINDOW" 事件。要绑定此事件，使用形式为 tkwm.protocol(win, "WM_DELETE_WINDOW", callback) 的命令。

例如，如果 window 是顶级窗口，entry 是文本输入小部件（参见第 20.2 节中的 tktext），则以下代码片段将在关闭窗口前检查文本小部件是否已修改。这使用了第 19.1 节中描述的模态消息框。

```
tkwm.protocol(window, "WM_DELETE_WINDOW", function() {
  modified <- tcl(entry, "edit", "modified")
  if(as.logical(modified)) {
    response <-
      tkmessageBox(icon = "question",
                   message = "Really close?",
                   detail = "Changes need to be saved",
                   type = "yesno",
                   parent = window)
    if(as.character(response) == "no")
      return()
  }
  tkdestroy(window)       # otherwise close
})
```

### Example 18.1: A window constructor

此示例展示了顶级窗口的一个可能构造函数，允许传入一些有用选项。我们使用即将介绍的 tkframe 构造函数和 tkpack 命令。

```
newWindow <- function(title, command, parent,
                      width, height) {
  window <- tktoplevel(window)

  if(!missing(title)) tkwm.title(window, title)

  if(!missing(command)) {
    tkwm.protocol(window, "WM_DELETE_WINDOW", function() {
      if(command()) # command returns logical
        tkdestroy(window)
    })
  }

  if(!missing(parent)) {
    parent_window <- tkwinfo("top-level", parent)
    if(as.logical(tkwinfo("viewable", parent_window))) {
      tkwm.transient(window, parent)
    }
  }

  if(!missing(width)) tkconfigure(window, width = width)
  if(!missing(height)) tkconfigure(window, height = height)

  window_system <- tclvalue(tcl("tk", "windowingsystem"))
  if(window_system == "aqua") {
    frame <- ttkframe(window, padding = c(3,3,12,12))
  } else {
    int_frame <- ttkframe(window, padding = 0)
    tkpack(int_frame, expand = TRUE, fill = "both")
    frame <- ttkframe(int_frame, padding = c(3,3,12,0))
  }
  sizegrip <- tksizegrip(int_frame)
  tkpack(sizegrip, side = "bottom", anchor = "se")
}
tkpack(frame, expand = TRUE, fill = "both", side = "top")
return(frame)
}
```

### 18.2 Frames

ttkframe 构造函数生成一个可主题化的容器，可用于在 GUI 中组织可见组件。如前所述，出于主题原因，它通常是顶级窗口中首先打包的内容。

选项包括 width 和 height 以设置请求大小。padding 选项可用于在边框和后续子项之间留出空间。框架可以装饰。使用 borderwidth 选项指定给定宽度的框架周围边框，并使用 relief 设置边框样式。relief 的值从（默认值）"flat"、"groove"、"raised"、"ridge"、"solid" 和 "sunken" 中选择。

### Label frames

tklabelframe 构造函数生成一个带有可选标签的框架，可用于区分和组织 GUI 组件。标签通过 text 选项设置。其位置由 labelanchor 选项确定，该选项采用罗盘方向标记的值（n、e、w、s 的组合）。默认值取决于主题，但通常为 "nw"（左上角）。

### Separators

作为边框的替代方案，可以使用 ttkseparator 小部件在 GUI 中放置一条单线以分隔区域。唯一的小部件特定选项是 orient，其值为 "horizontal"（默认值）或 "vertical"。将此小部件添加到容器时，必须指示其拉伸，如下一节所述。

### 18.3 Geometry managers

Tcl 使用几何管理器将子组件放置在其父窗口中。有三种此类管理器，但我们仅描述其中两种，将较低级别的 place 命令留给官方文档。使用几何管理器可让 Tk 在调整窗口大小时快速重新分配 GUI 组件的空间。tkpack 函数将以盒状方式将子项放置到其父项中。文中已展示了几个使用嵌套盒子构建相当灵活布局的示例。示例 18.4 将再次说明这一点。当需要同时对子组件进行水平和垂直对齐时，可以使用 tkgrid 函数来管理组件。1

GUI 可以混合使用 pack 和 grid 来管理子组件，但小部件层次结构中所有直接兄弟项必须以相同方式管理。混合使用两者通常会导致 R 会话锁定。

### Pack

我们已说明如何使用 tkpack 来管理子组件在其父项中的显示方式。基本用法 tkpack(child) 将从上到下打包子组件。有许多选项可用于调整此默认行为。

side 选项可采用 "left"、"right"、"top"（默认值）或 "bottom" 的值，以调整子项的放置位置。与 GTK+ 或 Qt 不同，后者盒子仅向一个方向打包，这些可以混合搭配，但通常坚持只使用一个方向，并通过嵌套框架来提供额外灵活性。

### before, after

before 和 after 选项可用于在另一个组件之前或之后放置子项。用法如 tkpack(child1, after = child2)。对象 child2 可以是 R 对象或其 ID。

### forget

子组件可以通过 tkpack forget 子命令或便捷函数 tkpack.forget 被窗口管理器“遗忘”，即取消映射但不销毁它们。示例 20.5 展示了用法。以这种方式移除子组件后，可以使用几何管理器将其重新放置到 GUI 中。

### Introspection

tkpack slaves 子命令将返回打包到框架中的子组件列表。通过 as.character 将这些返回值强制转换为字符将生成子组件的 ID。tkpack info 子命令将提供子项的打包信息。

以下命令进行了说明，其中展示了如何实现滚动条效果，单词向左滚动。

```
window <- tktoplevel()
frame <- ttkframe(window, padding = c(3,3,12,12))
```





![](img/b954c997605e3b9e63bd4fa3699aae4a_378_0.png)

图 18.1: 使用 tpack 在小部件之间添加填充的各种方式。盒子容器的 padding 选项会为所有小部件在空腔周围添加填充。tpack 的 pady 选项会在每个小部件边框的顶部和底部添加填充。tpack 的 ipady 选项会在每个子部件边框的顶部和底部内部添加填充（在 Mac OS X 下会破坏主题）。

```
tpack(frame, expand = TRUE, fill = "both")
#
x <- strsplit("Lorem ipsum dolor sit amet ...", "\\s")[[1]]
labels <- lapply(x, function(i) tklabel(frame, text = i))
sapply(labels, function(i) tpack(i, side = "left"))
#
rotateLabel <- function() {
  children <- as.character(tkpack("slaves", frame))
  tkpack.forget(children[[1]])
  tpack(children[[1]], after = children[length(children)],
        side = "left")
}
```

我们可以使用 after 命令在后台执行此操作，但这里我们只是在阻塞循环中旋转值：

```
for(i in 1:20) {rotateLabel(); Sys.sleep(1)}
```

## 在子部件周围指定空间

除了帧容器的 padding 选项外，还可以使用 ipadx、ipady、padx 和 pady 选项在子部件指示器周围添加空间。图 18.1 中有一个示例。在上述选项中，x 和 y 分别表示左侧空间和上下空间。i 代表内部填充，即子部件在边框内侧边或顶部/底部保留的填充，padx 是用于在子部件边框周围添加的外部填充。值可以是单个数字或一对数字，用于非对称填充。

此示例代码展示了如何使用 tpack "configure" 子命令轻松在 frame 帧的所有子部件周围添加填充。

```
all_children <- as.character(tkwinfo("children", frame))
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_379_0.png)

图 18.2: anchor 参数通过罗盘方向指定。

```
sapply(all_children, tkpack.configure, padx = 10, pady = 5)
```

空腔模型。如 Tk 文档中所述，打包算法基于将 slave 放置到名为“空腔”的矩形未分配空间中。我们使用更友好的术语“子部件”和“盒子”来描述这一点。当子部件被放置在盒子内部（例如顶部）时，分配给子部件的空间是矩形空间，其宽度由盒子的宽度给出，高度为子部件请求的高度加上两倍的 ipady 值（如果指定了两个数字，则为两者之和）。然后打包器再次从请求大小加上 x 和 y 的 ipad 值来选择子部件的尺寸。这两个空间当然可能具有不同的尺寸。默认情况下，子部件将在分配空间内沿盒子边缘居中放置，两侧（如果有）留有空白空间。

anchor、expand、fill 参数 当盒子中的空间多于子部件请求的空间时，还有其他选项。anchor 选项可用于通过指定一个有效的罗盘点（例如“n”或“se”）将子部件锚定在盒子中的某个位置，在子部件周围留出空白空间（图 18.2）。另一种方法是让一个或多个小部件扩展以填充可用空间。每个设置 expand 为 TRUE 打包的子部件都会以均匀的方式分配额外空间。fill 选项用于基于盒子中可用的空腔（而不是子部件的请求大小）来确定子部件的大小。fill 选项可以是“x”、“y”或“both”。前两个仅在一个方向上扩展子部件的大小，后者在两个方向上扩展。

## 示例 18.2: tkpack 的 expand/fill 选项

图 18.3 显示了在指定 pack=TRUE 时“fill”不同值的示例。遵循 Walsh[13] 的示例，我们使用以下代码创建了图像：

![](img/b954c997605e3b9e63bd4fa3699aae4a_380_0.png)

图 18.3: 具有 expand=TRUE 但不同 fill 值的类似布局。通过扩展分配给顶部和底部按钮的空间填充垂直区域，因为它们分别使用 side 设置为 "top" 和 "bottom" 添加，而左侧和右侧按钮在水平方向上扩展，因为它们使用 sides "left" 和 "right" 添加。不同的 fill 值指导按钮以不同方式占用此分配空间。

```
window <- tktoplevel()
tkwm.title(window, "Expand/Fill arguments")
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
##
pack_btn <- function(txt, ...)
    ttkpack(button <- ttkbutton(frame, text = txt), ...)
##
pack_btn("Top", side="top", expand=TRUE, fill="both")
pack_btn("Bottom", side="bottom", expand=TRUE, fill="both")
pack_btn("Left", side="left", expand=TRUE, fill="both")
pack_btn("Right", side="right", expand=TRUE, fill="both")
```

修改 fill 样式很容易。例如，

```
children <- as.character(tkwinfo("children", frame))
sapply(children, tkpack.configure, fill = "none")
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_381_0.png)

图 18.4: 使用 tkpack 选项的演示，展示了使用 side 和 padx 选项创建对话框按钮的效果。

### 空间不足

当顶级窗口没有足够空间来满足其子部件的综合大小请求时，某些小部件会被遮挡，或者我们可以调整顶级窗口的大小。当组件被遮挡时，先打包的组件在大小请求中具有最高优先级。

要强制重新计算顶级窗口的大小，可以使用空字符串调用 wm geometry 子命令：

```
tkwm.geometry(window, "")
```

可以通过子部件（例如 button）检索上述顶级窗口 window：

```
tkinfo("top-level", button)
```

### propagate

在示例 20.3 中，我们定义了一个创建表格小部件的便捷函数。在那里，我们调用了 pack propagate 子命令。这防止查询子部件来计算大小请求。在示例中，这很有用，因为使用的滚动条应取决于父部件请求的大小，而不是底层表格小部件。

## 示例 18.3: 打包对话框按钮

此示例展示了如何打包操作按钮，例如在创建对话框时。

第一个示例仅使用 tkpack，除了 side 参数外没有任何参数，以指示按钮是从左到右打包，而不是从上到下。

```
frame_1 <- ttkLabelFrame(frame, text="plain vanilla")
tkpack(frame_1, expand = TRUE, fill = "x")
l <- function(f)
  list(ttkbutton(f, text="cancel"), ttkbutton(f, text="ok"))
sapply(list(frame_1), tkpack, side = "left")
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_382_0.png)

图 18.5: 简单对话框示例。

通常按钮是右对齐的。一种方法是使用 side 值为“right”进行打包。这展示了如何使用空白扩展标签来占用左侧空间。

```
frame_2 <- tklabelframe(frame, text = "push to right")
tkpack(frame_2, expand = TRUE, fill = "x")
tkpack(tklabel(frame_2, text = " "), expand = TRUE, fill = "x", side = "left")
sapply(l(frame_2), tkpack, side = "left")
```

最后，我们添加一些填充以符合 Apple 的设计规范，即此类按钮应有 12 像素的间距。

```
frame_3 <- tklabelframe(frame, text="push right with space")
tkpack(frame_3, expand = TRUE, fill = "x")
tkpack(tklabel(frame_3, text = " "), expand=TRUE, fill="x", side = "left")
sapply(l(frame_3), tkpack, side = "left", padx = 6)
```

## 示例 18.4: 非模态对话框

此示例展示了如何使用窗口、帧、标签、按钮、图标、打包和绑定来创建非模态对话框。

虽然它不是作为函数编写的，但我们预留了如果它是函数时会传入的值。

```
title <- "message dialog"
message <- "Do you like tcltk so far?"
parent <- NULL
tkimage.create("photo", "::img::tclLogo",
file = system.file("images","tclp.gif",
package = "ProgGUIinR"))
```

主顶级窗口被赋予标题，然后在创建 GUI 时被撤回。

```
window <- tktoplevel()
tkwm.title(window, title)
tkwm.state(window, "withdrawn")
frame <- ttkframe(window, padding = c(3, 3, 12, 12))
tkpack(frame, expand = TRUE, fill = "both")
```



惯例，我们添加了一个框架，以便尊重任何主题。

如果父窗口非空且可见，则对话框会设置为相对于父窗口的临时窗口。父窗口不必是顶级窗口，因此使用 tkwinfo 来查找父窗口的顶级窗口。对于 Mac OS X，我们使用 notify 属性使 dock 图标跳动，直到鼠标进入窗口区域。

```
if (is.null(parent)) {
parent_window <- tkwinfo("toplevel", parent)
if (as.logical(tkwinfo("viewable", parent_window))) {
tkwm.transient(window, parent)
## have fun with OS X
if (as.character(tcl("tk", "windowingsystem")) == "aqua") {
tcl("wm", "attributes", parent_window, notify = TRUE)
tkbind(parent_window, "<Enter>", function()
tcl("wm", "attributes", parent_window,
notify = FALSE)) # stop bounce
}
}
}
```

我们将为对话框使用标准布局，左侧放置图标，中间是消息，右侧是按钮。我们将图标打包到框架的左侧，

```
label <- tklabel(frame, image = "::img::tclLogo", padding=5)
tkpack(label, side = "left")
```

将使用嵌套框架来布局消息区域和按钮区域。由于 tkpack 的默认行为是从上到下打包，因此未指定 side 参数。

```
frame_1 <- tkframe(frame)
tkpack(frame_1, expand = TRUE, fill = "both")
#
m <- tklabel(frame_1, text = message)
tkpack(m, expand = TRUE, fill = "both")
```

按钮有自己的框架，因为它们是水平排列的。

```
frame_2 <- tkframe(frame_1)
tkpack(frame_2)
```

"OK" 按钮的回调函数会打印一条消息，然后销毁窗口。

```
ok_callback <- function() {
print("That's great")
tkdestroy(window)
}
ok_button <- tkbutton(frame_2, text = "OK",
command = ok_callback)
```

```
cancel_button <- ttkbutton(frame_2, text = "Cancel",
 command = function() tkdestroy(window))
#
tkpack(ok_button, side = "left", padx = 12) # give some space
tkpack(cancel_button)
```

由于两个按钮的交互行为一致，我们将绑定到 TButton 类，而不是分别绑定到每个按钮。第一个绑定会在按下回车键时调用按钮命令；后两个绑定会在焦点位于按钮上时高亮显示该按钮。

```
tkbind("TButton", "<Return>", function(W) tcl(W, "invoke"))
tkbind("TButton", "<FocusIn>", function(W)
tcl(W, "state", "active"))
tkbind("TButton", "<FocusOut>", function(W)
tcl(W, "state", "!active"))
```

现在我们将对话框从隐藏状态恢复，固定其大小，并将初始焦点设置在 "OK" 按钮上。

```
tkwm.state(window, "normal")
tkwm.resizable(window, FALSE, FALSE)
tkfocus(ok_button)
```

## 网格

tkgrid 几何管理器用于在行和列中对齐子部件。在最简单的用法中，像这样的命令

```
tkgrid(child1, child2, ..., childn)
```

将把 n 个子部件放置在新行中，列从 1 到 n。如果需要，可以通过 row 和 column 选项指定特定的行和列。行和列的计数从 0 开始。可以通过 rowspan 和 colspan 选项使用 2 或更大的整数来指定跨多行和多列。这些选项及其他选项可以通过 tkgrid.configure 函数进行调整。

### tkgrid.rowconfigure 和 tkgrid.columnconfigure 命令

当受管理的容器大小调整时，网格管理器会查询分配给每行和每列的权重，以确定如何分配额外空间。分配基于比例，而非指定的大小。权重通过 tkgrid.rowconfigure 和 tkgrid.columnconfigure 函数的 weight 选项进行配置。权重是 0 到 1 之间的值。如果只有两行，第一行权重为 1/2，第二行权重为 1，那么第二行分配的额外空间是第一行的两倍。还必须指定特定的行或列。同样，行和列的引用是从 0 开始，而不是

![](img/b954c997605e3b9e63bd4fa3699aae4a_385_0.png)

常见的 R 风格的 1。要为第一行指定权重 1，可以使用如下命令：

```
tkgrid.rowconfigure(parent, 0, weight = 1)
```

### sticky 选项

tkpack 命令具有 anchor、expand 和 fill 选项，用于控制当可用空间超过子部件请求时的行为。tkgrid 的 sticky 选项结合了这些功能。其值是指南针点 "n"、"e"、"w" 和 "s" 的组合。指定 "ns" 会使子部件“粘附”在提供的空洞的顶部和底部，类似于 tkpack 的 fill="y" 选项。值为 "news" 会使子部件向所有方向扩展，类似于 expand=TRUE, fill="both"。

### 内边距

与 tkpack 类似，tkgrid 具有 ipadx、ipady、padx 和 pady 选项，用于在子部件周围提供内部和外部空间。

### 大小

函数 tkgrid.size 将返回由网格管理的指定父容器的列数和行数。在尝试通过 row 和 column 选项定位子部件时，这可能很有用。

### 移除

要从父容器中移除子部件，可以使用 tkgrid.forget 函数，并将子部件对象作为其参数。

## 示例 18.5：使用 tkgrid 创建工具栏

Tk 没有工具栏部件。这里我们使用 tkgrid 来展示如何以不受大小调整影响的方式将工具栏添加到顶级窗口。我们首先将一个框架打包到顶级窗口中。

```
window <- tkToplevel(); tkwm.title(window, "Toolbar example")
frame <- tkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
```

我们的示例有两个主要容器：一个用于容纳工具栏按钮，另一个用于容纳主内容。

```
tool_bar_frame <- tkframe(frame, padding = 0)
content_frame <- tkframe(frame, padding = 4)
```

tkgrid 几何管理器用于将工具栏放置在顶部，内容框架放置在下方。sticky 和权重的选择确保如果窗口大小调整，工具栏不会垂直调整大小。

```
tkgrid(tool_bar_frame, row = 0, column = 0, sticky = "we")
tkgrid(content_frame, row = 1, column = 0, sticky = "news")
tkgrid.rowconfigure(frame, 0, weight = 0)
tkgrid.rowconfigure(frame, 1, weight = 1)
tkgrid.columnconfigure(frame, 0, weight = 1)
#
txt <- "Lorem ipsum dolor sit amet... # sample text
tkpack(ttklabel(content_frame, text = txt))
```

现在要向工具栏添加一些按钮。我们首先展示如何为按钮创建一个新样式（ToolBar.TButton），稍微修改主题按钮以设置字体和内边距，并在操作系统允许的情况下消除边框。

```
tcl("ttk::style", "configure", "Toolbar.TButton",
    font = "helvetica 12", padding = 0, borderwidth = 0)
```

这个 make_icon 函数从 gWidgets 包中查找存储图标并将其添加到按钮。

```
make_icon <- function(parent, stock_name, command = NULL) {
  icon_file <- system.file("images",
    paste(stock_name,".gif",sep = "."),
    package = "gWidgets")
  if(nchar(icon_file) == 0) {
    b <- ttkbutton(parent, text = stock_name, width = 6)
  } else {
    icon_name <- paste(":img::",stock_name, sep = "")
    tkimage.create("photo", icon_name, file = icon_file)
    b <- ttkbutton(parent, image = icon_name,
      style = "Toolbar.TButton", text=stock_name,
      compound = "top", width = 6)
    if(!is.null(command))
      tkconfigure(b, command = command)
  }
  return(b)
}
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_387_0.png)

## 图 18.7：展示各种布局的月历。

为进行说明，我们打包了一些图标。这里我们使用 tkpack。我们不使用 tkpack 和 tkgrid 来管理同一父容器的子部件，但这些是 tool_bar_frame 的子部件，而不是 frame 的子部件。

```
apply(c("ok", "quit", "cancel"), function(i) tkpack(make_icon(tool_bar_frame, i), side = "left"))
```

这两个绑定会在鼠标悬停在按钮上时更改按钮的状态：

```
setState <- function(w, state) tcl(w, "state", state)
tkbind("TButton", "<Enter>", function(w) setState(w, "active"))
tkbind("TButton", "<Leave>", function(w) setState(w, "active"))
```

如果希望将上述内容限制为仅工具栏按钮，可以检查按钮的样式，如下所示：

```
function(w) {
if(as.character(tkcget(w, "-style")) == "Toolbar.TButton")
cat("... do something for toolbar buttons ...")
}
```

## 示例 18.6：使用 tkgrid 布局日历

本示例展示如何使用网格布局创建一个简单的日历。（tcltk 中没有此类标准部件。）我们使用 ProgGUIinR 包的一些数据函数。一旦确定了适当的行和列，tkgrid 的实际使用就很简单了。

```
make_month <- function(parent, year, month) {
## add headers
days <- c("S","M","T","W","Th","F","S")
sapply(1:7, function(i) {



```r
label <- ttkLabel(parent, text = days[i])
tkgrid(label, row = 0, column = i - 1, sticky = "")
})
## add days
sapply(seq_len(ProgGUIinR:::days.in.month(year, month)),
       function(day) {
         label <- ttkLabel(parent, text = day)
         row <- ProgGUIinR:::week.of.month(year, month, day)
         col <- ProgGUIinR:::day.of.week(year, month, day)
         tkgrid(label, row = 1 + row, column = col,
                sticky = "e")
       })
}
```

接下来，我们希望将日历小部件集成到一个界面中，该界面允许用户逐月滚动，起始于：

```r
year <- 2000; month <- 1
```

我们的基本布局将使用盒子布局，包含用于逐步控件的嵌套布局和另一个用于容纳日历小部件的布局。

```r
window <- tktoplevel()
frame <- ttkFrame(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both", side = "top")
c_frame <- ttkFrame(frame)
cal_frame <- ttkFrame(frame)
tkpack(c_frame, fill = "x", side = "top")
tkpack(cal_frame, expand = TRUE, anchor = "n")
```

我们的逐步控件通过水平布局进行打包。我们使用锚点和 expand=TRUE 来保持箭头在边缘，并在容器调整大小时保持显示当前月份的标签居中。

```r
previous_button <- ttkLabel(c_frame, text = "<")
next_button <- ttkLabel(c_frame, text = ">")
current_month <- ttkLabel(c_frame)
##
tkpack(previous_button, side = "left", anchor = "w")
tkpack(current_month, side = "left", anchor = "center",
       expand = TRUE)
tkpack(next_button, side = "left", anchor = "e")
```

set_month 函数首先删除之前的日历容器，然后重新定义一个容器来容纳月度日历。然后它添加一个新的月度日历以匹配年份和月份。对 make_month 的调用创建日历。在添加子组件后打包框架，使 GUI 看起来更加灵敏。

```r
set_month <- function() {
  tkpack.forget(cal_frame)
  cal_frame <- ttkFrame(frame)
  make_month(cal_frame, year, month)
  tkconfigure(current_month,
              text = sprintf("%s %s", month.abb[month], year))
  tkpack(cal_frame)
}
set_month()  # initial calendar
```

箭头标签用于滚动，因此我们将相应的命令绑定到 Button-1 事件。这展示了如何使用全局变量 month 和 year 绑定递减月份和年份的操作。

```r
tkbind(previous_button, "<Button-1>", function() {
  if(month > 1) {
    month <<- month - 1
  } else {
    month <<- 12; year <<- year - 1
  }
  set_month()
})
```

我们的日历是静态的，但如果我们想为鼠标单击添加交互性，可以按如下方式进行绑定：

```r
tkbind("TLabel", "<Button-1>", function(W) {
  day <- as.numeric(tkcget(W, "-text"))
  if(!is.na(day))
    print(sprintf("You selected: %s/%s/%s", month, day, year))
})
```

### 18.4 其他容器

Tk 提供了几个其他基本容器。这里我们描述分栏窗口和笔记本。

### 分栏窗口

分栏窗口由函数 tkpanedwindow 构建，带有用于控制各个窗格大小的分隔条。除了使用 width 和 height 设置请求的宽度或高度之外，主要选项是 orient，其值为 "vertical"（默认值）或 "horizontal"。这指定了子组件的堆叠方式，与分隔条的绘制方向相反。

返回的对象可以用作父容器，尽管我们不使用几何管理器来管理这些对象。相反，使用 add 命令添加子组件。例如：

![](img/b954c997605e3b9e63bd4fa3699aae4a_390_0.png)

图 18.8：Mac OS X 下的基本笔记本。

```r
window <- tktoplevel()
tkwm.title(window, "Panned window example")
paned <- tkpanedwindow(window, orient = "horizontal")
tkpack(paned, expand = TRUE, fill = "both")
left <- tklabel(paned, text = "left")
right <- tklabel(paned, text = "right")
#
tkadd(paned, left, weight = 1)
tkadd(paned, right, weight = 2)
```

调整大小时，子组件之间的空间分配由其关联的权重决定，权重指定为整数。默认使用均匀权重。与 GTK+ 不同，这里允许超过两个子组件。

### 忘记（Forget）

子命令 `tkpanedwindow forget` 可用于取消管理子组件。对于分栏窗口，我们没有便捷函数，因此调用如下：

```r
tcl(paned, "forget", right)
tkadd(paned, right, weight = 2) ## how to add back
```

### 分隔条位置

两个子组件之间的分隔条可通过子命令 `tkpanedwindow sashpos` 进行调整。需要指定分隔条的索引，因为可能有多个。计数从 0 开始。sashpos 的值以分栏窗口的像素宽度（或高度）为单位。宽度可以按如下方式返回和使用：

```r
width <- as.integer(tkwinfo("width", paned)) # or "height"
tcl(paned, "sashpos", 0, floor(0.75*width))
```

```
<Tcl> 54
```

### 笔记本

选项卡式笔记本容器由 `ttknotebook` 构造函数生成。笔记本页面可以通过 `ttknotebook` 的 add 子命令添加，或通过 ttknotebook 的 insert 子命令在某个页面之后插入。后者需要指定标签 ID，如下所述。通常，子组件将是用于容纳更复杂布局的容器。选项卡标签通过 text 和（可选的）image 选项进行配置，类似于 tklabel；如果给出 image，其位置由 compound 决定。子组件在笔记本页面内的位置通过 sticky 选项进行操作，类似于 tktgrid，值通过罗盘点指定。可以使用 padding 选项在子组件周围添加额外的填充。

### 标签标识符

笔记本的许多命令都需要指定所需的选项卡。可以通过索引（从 0 开始）给出；通过值 "current" 或 "end"；通过添加到选项卡的子对象（作为 R 对象或 ID）；或以 "x,y" 形式的 x-y 坐标给出（可能通过绑定找到）。

为了说明，如果 notebook 是 ttknotebook 对象，则这些命令将添加页面（参见图 18.8）：

```r
icon_file <- system.file("images", paste("help", "gif", sep="."), package = "gWidgets")
icon_name <- "::tcl::helpIcon"
tkimage.create("photo", icon_name, file = icon_file)
#
page2_label <- tklabel(notebook, text = "Page 2")
tkadd(notebook, page2_label, sticky = "nswe", text="label 2",
image = icon_name, compound = "right")
## put page 1 label first (a tabID of 0; use tclinsert
page1_label <- tklabel(notebook, text = "Page 1")
tclinsert(notebook, 0, page1_label, sticky = "nswe",
text = "label 1")
```

有几个有用的子命令可用于从笔记本对象提取信息。例如，index 用于返回页面索引（从 0 开始），tabs 用于返回页面 ID，select 用于选择显示的页面，forget 用于从笔记本中删除页面。（无法在选项卡上放置关闭图标）。除了 tabs，这些命令都需要指定标签 ID。

```r
tcl(notebook, "index", "current") # current page for tabID
```

```
<Tcl> 1
```

```r
length(as.character(tcl(notebook,"tabs"))) # number of pages
```

```
[1] 2
```

```r
tcl(notebook, "select", 0)        # select by index
tcl(notebook, "forget", page1_label) # "forget" removes a page
tcl(notebook, "add", page1_label)    # can be managed again.
```

只要启用了遍历，就可以通过键盘操作笔记本状态。可以通过以下方式完成：

```r
tcl("ttk::notebook::enableTraversal", notebook)
```

如果启用，则会实现 control-tab 等快捷键以移动到下一个选项卡。如果添加或插入新页面时使用了 underline 选项（接受整数值，从 0 开始，指定标签中哪个字符下划线），则会为该字母添加键盘加速键。

### 绑定

除了常规事件外，笔记本小部件在选择新选项卡后还会生成 <<NotebookTabChanged>> 虚拟事件。

Tk 中的笔记本容器有一些局限性。例如，没有优雅地管理过多选项卡的机制，不像 GTK+ 那样；同样，也没有像 Qt 那样轻松实现关闭图标的方法。





### 19.1 对话框

### 模态对话框

tkmessageBox 构造函数可用于创建简单的模态对话框，允许用户确认操作。如果可能，这些对话框使用本地工具包。此构造函数取代了较旧的 tkdialog 对话框。参数 title、message 和 detail 用于设置对话框的文本。title 在所有操作系统上可能都不会显示。消息对话框有一个 icon 参数。默认图标是 "info"，但也可以是 "error"、"question" 或 "warning"。使用的按钮通过 type 参数指定，值为 "ok"、"okcancel"、"retrycancel"、"yesno" 或 "yesnocancel"。单击按钮时，对话框被销毁，并将按钮标签作为值返回。可以给定 parent 参数以指定对话框所属的窗口。根据操作系统，绘制对话框时可能会用到此参数。

示例用法如下：

![](img/b954c997605e3b9e63bd4fa3699aae4a_393_0.png)

图 19.1：由 tkmessageBox 构建的基本模态对话框。

```
tkmessageBox(title = "Confirm", message = "Really exit?",
 detail = "Changes need saving.",
 icon = "question", type = "okcancel")
```

### tkwait 函数

如果默认模态对话框不够用——例如，没有收集用户输入的方法——则可以将顶级窗口设为模态。tkwait 函数会使顶级窗口变为模态，而 tkgrab.release 会将窗口的交互性返回。我们通过示例说明简单用法，首先向窗口添加一个标签：

```
msg <- "We care ..."
dialog <- tktoplevel(); tkwm.withdraw(dialog)
tkwm.overrideredirect(dialog, TRUE) # no decoration
frame <- tkframe(dialog, padding = 5)
tkpack(frame, expand = TRUE, fill = "both")
tkpack(tklabel(frame, text = msg), pady = 5)
```

使用 tkwait 有不同的方法。函数 tkwait.window 会使顶级窗口变为模态，并等待直到其被销毁。在以下示例中，我们将使用 tkwait.variable。这将保持窗口模态，直到指定变量（在此例中为 flag）发生更改。在按钮的命令中，我们释放窗口然后更改此值，从而结束等待。

```
flag <- tclVar("")
tkpack(tkbutton(frame, text="dismiss", command=function() {
 tkgrab.release(dialog)
 tclvalue(flag) <- "Destroy"
}))
```

现在我们显示窗口并等待 flag 变量发生更改。

```
tkwm.deiconify(dialog)
tkwait.variable(flag)
```

当回调中 flag 的值发生更改时，控制流返回到程序。

### 文件和目录选择

Tk 提供用于选择文件、选择目录或在保存时指定文件名的构造函数。这些分别由 tkgetOpenFile、tkchooseDirectory 和 tkgetSaveFile 实现。每个都可以不带参数调用，并且每个都返回一个 tclObj 对象。当未做出选择时，值为空。

如果指定了 parent 参数，对话框将与顶级窗口相关联显示。initialdir 和 initialfile 可用于指定对话框中的初始值。默认扩展名参数可用于指定文件的默认扩展名。

在浏览文件时，过滤可选文件类型可能很方便。filetypes 参数用于此任务。但是，文件类型是使用 Tcl 花括号表示法指定的，而不是 R 代码。例如，要过滤各种图像类型，我们可以使用：

```
tkgetOpenFile(filetypes = paste(
    "{jpg files} {.jpg .jpeg} }",
    "{png files} {.png}}",
    "{All files} {*}}", sep = " ") # needs space
```

希望从上面可以清楚地扩展此模式。

### 示例 19.1：“文件”菜单

为说明，文件菜单（第 20.3 节）的一个简单示例可能包括：

```
window <- tktoplevel()
tkwm.title(window, "File menu example")
menu_bar <- tkmenu(window)
tkconfigure(window, menu = menu_bar)
file_menu <- tkmenu(menu_bar)
tkadd(menu_bar, "cascade", label="File", menu = file_menu)
tkadd(file_menu, "command", label = "Source file...",
      command = function() {
        file_name <- tkgetOpenFile(filetypes=
            "{{f files} {.R}} {{All files} *}}")
        if(file.exists(file_name) <- as.character(file_name)))
      })
tkadd(file_menu, "command", label = "Save workspace as...",
      command = function() {
        file_name <- tkgetSaveFile(defaultextension = "Rsave")
        if(nchar(file_name) <- as.character(file_name)))
      })
tkadd(file_menu, "command", label="Set working directory...",
      command = function() {
        dir_name <- tkchooseDirectory()
        if(nchar(dir_name) <- as.character(dir_name)))
        setwd(dir_name)
      })
```

### 选择颜色

Tk 提供了 tk_chooseColor 命令，用于构建按 RGB 值选择颜色的对话框。有三个可选参数：initial-color 用于指定初始颜色（例如 "#efefef"），parent 用于将对话框设为指定窗口的子窗口，title 用于指定对话框的标题。返回值是十六进制编码的 RGB 数值。tcltk 中没有构造函数，但我们可以按以下方式使用该对话框：

```
window <- tktoplevel()
tkwm.title(window, "Select a color")
frame <- tkframe(window, padding = c(3,3,3,12))
tkpack(frame, expand = TRUE, fill = "both")
color_well <- tkcanvas(frame, width = 40, height = 16,
                       background = "#fe11aa",
                       highlightbackground = "#ababab")
tkpack(color_well)
tkpack(tklabel(frame, text = "Click color to change"))
#
tkbind(color_well,"<Button-1>", function(W) {
  color <- tcl("tk_chooseColor", parent = W,
             title = "Set box color")
  color <- tclvalue(color)
  print(color)
  if(nchar(color))
    tkconfigure(W, background = color)
})
```

### 19.2 选择小部件

本节介绍了向用户呈现数据以供其选择值的多种方法。小部件可以使用 Tcl 变量来引用显示的值或用户选择的值。请回顾，这些是通过 tclVar 构造并通过 tclvalue 操作的。例如，逻辑值可以存储为：

```
value <- tclVar(TRUE)
tclvalue(value) <- FALSE
tclvalue(value)
```

+   [1] "0"

由于 tclvalue 将逻辑值强制转换为字符串 "0" 或 "1"，可能需要进行一些强制转换。

### 复选按钮

ttkcheckbutton 构造函数返回一个 checkbutton 对象。复选按钮的值（TRUE 或 FALSE）链接到一个 Tcl 变量，可以使用逻辑值指定。复选按钮标签也可以通过使用 textvariable 选项的 Tcl 变量指定。或者，如

![](img/b954c997605e3b9e63bd4fa3699aae4a_397_0.png)

图 19.2：用于收集 t 检验值的对话框（参见示例 19.4），显示了本节讨论的几个选择小部件：复选按钮、单选按钮、组合框、刻度小部件和旋转框。

与 `ttklabel` 构造函数一样，标签可以通过 text 选项指定。同样，我们可以指定图像并安排其显示——如同使用 `ttklabel` 所做的那样——使用 compound 选项。

command 参数在构造时用于指定单击按钮时的回调。当状态切换时会调用回调，因此回调通常在继续之前会考虑小部件的状态。要使用 `tkbind` 添加回调，请使用 `<ButtonRelease-1>`，因为事件 `<Button-1>` 的回调在变量更新之前被调用。

例如，如果 `frame` 是一个框架，我们可以按以下方式创建一个新的复选按钮：

```
value_var <- tclVar(TRUE)
callback <- function() print(tclvalue(value_var)) # uses global
label_var <- tclVar("check button label")
check_button <-
    tkcheckbutton(frame, variable = value_var,
                  textvariable = label_var, command = callback)
tkpack(check_button)
```

### 切换按钮

默认情况下，小部件带复选框绘制。可选地，小部件可以绘制为按钮，通过显示为按下状态来指示 TRUE 状态。这是通过使用 Toolbutton 样式完成的，如下所示：

```
tkconfigure(check_button, style = "Toolbutton")
```

一般来说，“Toolbutton”样式用于将小部件放置在工具栏中。

### 避免全局变量

没有简单的方法将用户数据传递给回调，也没有简单的方法从传递的值中获取 R 对象。





百分比替换值。持有该值的变量可以通过以下方式找到：

```
tkcget(check_button, "variable" = NULL)
```

```
<Tcl> ::RTcl5
```

但是，我们需要一种从该 ID 查找变量的方法。这里是 tclVar 函数的一个包装器，以及一个查找函数，它们使用 tcltk 包创建的环境来代替全局变量。

```
our_tcl_var <- function(...) {
  var <- tclVar(...)
  .TkRoot$env[[as.character(var)]] <- var
}

## lookup function
get_tcl_var_by_id <- function(id) {
  .TkRoot$env[[as.character(id)]]
}
```

假设我们上面使用了 our_tcl_var，那么回调可以定义为避免（新的）全局变量，如下所示：

```
callback <- function(w) {
  id <- tkget(w, "variable" = NULL)
  print(get_tcl_var_by_id(id))
}
```

在第 19.2 节中，我们演示了一种更好的方法——将小部件及其变量封装在引用类中，以便我们不必担心引用变量的作用域规则。

## 单选按钮

单选按钮基本上是通过共享 Tcl 变量链接的不同样式的复选按钮。每个单选按钮通过 ttk-radiobutton 构造函数构建。每个按钮都有一个值和一个文本标签，两者不必相同。variable 选项指的是该值。与 ttkLabel 小部件一样，单选按钮标签可以通过文本变量或 text 选项指定，在这种情况下，与 ttkLabel 一样，图像也可以通过 image 和 compound 选项加入。在 Tk 中，按钮的位置由程序员管理。

这个小示例展示了如何使用单选按钮来选择备选假设，假设 frame 是父容器。

```
values <- c("less", "greater", "two.sided")
var <- tclVar(values[3]) # initial value
callback <- function() print(tclvalue(var))
sapply(values, function(i) {
radio_button <- ttkradiobutton(frame, variable = var,
text = i, value = i,
command = callback)
tkpack(radio_button, side = "top", anchor = "w")
})
```

## 输入小部件

ttkentry 构造函数提供一个单行文本输入小部件。该小部件在构建时可以与 Tcl 变量关联，以便通过其 textvariable 参数方便地获取和设置显示的值。小部件的宽度可以在构建时通过 width 参数调整。该参数取一个值，表示要显示的字符数，假设为平均宽度字符。文本对齐方式可以通过 justify 参数设置，其值为 "left"（默认）、"right" 和 "center"。对于密码收集，可以使用 show 参数，例如 show="*"，以显示星号代替所有字符。下面构建一个基本示例。

```
txt_var <- tclVar("initial value")
entry <- ttkentry(window, textvariable = txt_var)
tkpack(entry)
```

我们可以使用 Tcl 变量来获取和设置值。

```
tclvalue(txt_var)
```

```
[1] "initial value"
```

```
tclvalue(txt_var) <- "set value"
```

也可以使用 get 命令。

```
tkget(entry)
```

```
<Tcl> set value
```

### 索引

输入小部件使用索引来记录输入框内的不同位置。该索引可以是一个数字（从 0 开始）、值的 x 坐标（@x），或者是 "end" 或 "insert" 之一，分别指当前文本的末尾和由键盘或鼠标设置的插入点。鼠标也可以用于选择。在这种情况下，索引 "sel.first" 和 "sel.last" 描述选择。

使用索引，我们可以使用 tkentry insert 命令插入文本。

```
tkinsert(entry, "end", "new text")
```

或者，我们可以使用 `tkentry delete` 删除一段文本，在这里是前四个字符：

```
tkdelete(entry, 0, 4)
```

第一个值是要删除的最左侧索引（从 0 开始），第二个值是最后一个被删除值右侧的索引。

`tkentry icursor` 命令可用于将光标位置设置为指定索引。

```
tkicursor(entry, 0)    # move to beginning
```

最后，我们注意到可以使用 `tkentry` selection range 子命令调整选择。这需要两个索引。与 delete 类似，第一个索引指定选择的第一个字符，第二个指示选择边界右侧的字符。下面的示例将选择所有文本。

```
tkselection.range(entry, 0, "end")
```

`tkentry` selection clear 子命令清除选择，`tkentry` selection present 子命令指示当前是否有选择。

### 事件

几个有用的事件包括 `<KeyPress>` 和 `<KeyRelease>` 用于按键，以及 `<FocusIn>` 和 `<FocusOut>` 用于焦点事件。

## 示例 19.2：插入初始消息

在这个示例中，我们展示如何增强 `tkentry` 小部件，以允许包含一条初始消息来引导用户。一旦用户将焦点放在输入区域上（例如单击鼠标），初始消息就会清除，用户就可以输入值。

我们使用 R 引用类进行编程，因为它允许我们封装输入小部件、其 Tcl 变量和初始消息。我们拥有的主要属性通过以下方式定义：

```
setOldClass(c("tkwim", "tclVar"))
TkEntry <- setRefClass("TkEntry",
    fields = list(
        entry = "tkwim",      # entry
        tcl_var = "tclVar",   # text variable
        init_msg = "character"
    ))
```

我们需要向用户指示初始消息不是当前文本。我们通过一个样式来实现这一点，该样式仅将前景（文本）颜色设置为灰色：

```
.Tcl("ttk::style configure Gray.TEntry -foreground gray")
```

现在我们创建方法来容纳初始消息。我们有 is_init_msg 方法，用于将当前文本与初始消息进行比较，以及 show_init_msg 和 hide_init_msg 方法来切换消息。唯一的新颖之处是为可主题化小部件使用 style 选项。

```
TkEntry$methods(
  is_init_msg = function() {
    "Is the init text showing?"
    as.character(tclvalue(tcl_var)) == init_msg
  },
  hide_init_msg = function() {
    "Hide the initial text"
    if(is_init_msg()) {
      tkconfigure(entry, style = "TEntry")
      set_text("", hide = FALSE)
    }
  },
  show_init_msg = function() {
    "Show the initial text"
    tkconfigure(entry, style = "Gray.TEntry")
    set_text(init_msg, hide = FALSE)
  }
)
```

我们的访问器方法 set_text 和 get_text 必须绕过可能的初始消息。

```
TkEntry$methods(
  set_text = function(text, hide = TRUE) {
    "Set text into widget"
    if(hide) hide_init_msg()
    tcl_var <- tcl_var # avoid warning
    tclvalue(tcl_var) <- text
  },
  get_text = function() {
    "Get the text value"
    if(!is_init_msg())
      as.character(tclvalue(tcl_var))
    else
      ""
  }
)
```

在 initialize 方法中，我们将添加绑定以在初始消息和输入区域之间切换。我们使用焦点进入和焦点离开事件来启动此过程。

```
TkEntry$methods(
  add_bindings = function() {
    "Add focus bindings to make this work"
    tkbind(entry, "<FocusIn>", hide_init_msg)
    tkbind(entry, "<FocusOut>", function() {
      if(nchar(get_text()) == 0)
        show_init_msg()
    })
  }
)
```

我们的初始化方法如下。

```
TkEntry$methods(
initialize = function(parent, text, init_msg = "", ...) {
tcl_var <- tclVar()
entry <- ttkentry(parent, textvariable = tcl_var)
init_msg <- init_msg
## if(missing(text))
show_init_msg()
else
set_text(text)
add_bindings()
callSuper(...)
})
```

最后，要使用此小部件，我们调用其 new 方法来创建一个实例。实际的输入小部件保存在 entry 字段中，因此我们打包 widget$entry。

```
window <- tktoplevel()
widget <- TkEntry$new(parent = window,
init_msg = "type value here")
tkpack(widget$entry)
#
button <- ttkbutton(window, text = "focus out onto this",
command = function() {
print(widget$get_text())
})
tkpack(button)
```

## 示例 19.3：使用验证处理日期

如前所述，tcltk 中没有原生日历小部件。这个示例展示了如何使用输入小部件的验证框架来检查用户输入的日期是否符合预期格式。

验证分几个步骤进行。验证命令被分配给某个事件。此调用可以有两种形式。预验证是在更改提交之前进行验证——例如，每次按键时。再验证是在值被发送以提交后进行检查，例如，当输入小部件失去焦点或按下回车键时。





当调用验证命令时，它应检查当前输入部件的状态是否有效。如果有效，则返回 TRUE；否则返回 FALSE。这些需要是 Tcl 布尔值，因此在下文中，使用命令 tcl("eval", "TRUE")（或 tcl("eval", "FALSE")）。如果验证命令返回 FALSE，则会随后调用指定的验证命令。

对于每个回调，除了标准替换值外，还可能有多个替换值，例如 W 用于引用小部件。这些包括：d 表示正在执行的验证类型：1 表示插入前验证，0 表示删除前验证，或 -1 表示重新验证；i 表示要插入或删除的字符串的索引，或 -1；P 表示如果编辑被接受（在前验证中）的新值，或重新验证中的当前值；s 表示编辑前的值；S 表示正在插入或删除的字符串，v 表示验证的当前值；以及 V 表示触发回调的条件。

在以下回调定义中，我们使用 W 以便将输入文本颜色更改为黑色并以标准方式格式化数据，并使用 P 来获取验证前输入部件的值。

首先，我们定义一些可接受日期格式的模式。

```
date_patterns <- c()
for(i in list(c("%m","%d","%Y"),
             c("%m","%d","%y"),
             c("%Y","%m","%d","%Y"))) {
  for(j in c("/","-","."," ")) {
    date_patterns[length(date_patterns)+1] <-
      paste(i,sep = "", collapse = j)
  }
}
```

我们的回调根据是否有有效日期将颜色设置为黑色或红色。首先，我们的验证命令。

```
is_valid_date <- function(W, P) { # P is the current value
  for(i in date_patterns) {
    date <- try(as.Date(P, format = i), silent = TRUE)
    if(!inherits(date, "try-error") && !is.na(date)) {
      tkconfigure(W, foreground = "black") # or use style
      tkdelete(W, 0, "end")
      tkinsert(W, 0, format(date, "%m/%d/%y"))
      return(tcl("expr", "TRUE"))
    }
  }
  return(tcl("expr", "FALSE"))
}
```

这是我们的无效命令。

```
indicate_invalid_date <- function(W) {
  tkconfigure(W, foreground = "red")
  tcl("expr", "TRUE")
}
```

validate 参数用于指定何时调用验证命令。其值可以是 "none"（表示通过验证命令调用时进行验证）、"key"（表示每次按键时）、“focusin”（表示小部件获得焦点时）、“focusout”（表示失去焦点时）、“focus”（表示前两者皆然）；以及 "all"（表示前者中任何一种情况）。下文中我们使用 "focusout"，因此还提供一个按钮小部件，以便将焦点设置到其他位置。

```
entry <- ttkentry(frame, validate = "focusout",
validatecommand = is_valid_date,
invalidcommand = indicate_invalid_date)
button <- ttkbutton(frame, text = "click") # focus target
sapply(list(entry, button), tkpack, side = "left", padx = 2)
```

## 组合框

ttkcombobox 构造函数返回一个组合框对象，允许从值列表中进行选择，或者，通过适当的选项，允许用户使用输入部件指定一个值。组合框的值可以通过选项 textvariable 指定一个 Tcl 变量，从而使显示值的获取和设置变得简单。可供选择的值通过 values 选项作为字符向量指定。（这可能要求我们将结果强制转换为所需的类。）

与 GTK+ 和 Qt 不同，没有选项可以在显示文本中包含图像。我们可以通过 justify 选项调整对齐方式。默认情况下，用户可以通过组合框的输入部件部分添加其他值。state 选项控制此行为，默认值为 "normal"，"readonly" 作为替代值。对于可编辑的组合框，该小部件还支持刚才讨论的一些 ttkentry 命令。

为举例说明，再次假设 frame 是一个父容器。然后我们首先定义一些可供选择的值和一个 Tcl 变量。

```
values <- state.name
var <- tclVar(values[1]) # initial value
```

构造函数调用如下：

```
combo_box <- ttkcombobox(frame,
values = values,
textvariable = var,
state = "normal", # or "readonly"
justify = "left")
tkpack(combo_box)
```

用户可选择的值可以在构造后通过 values 选项进行配置：

```
tkconfigure(combo_box, values = tolower(values))
```

有一种情况上述方法不起作用：当只有一个值且该值包含空格时。在这种情况下，我们可以将值强制转换为 tclObj 类：

```
tkconfigure(combo_box, values = .as.tclObj("New York"))
```

**设置值** 可以通过 Tcl 变量设置值。此外，还可以通过 tkset 使用 ttkcombobox set 子命令按匹配值设置，或通过 ttkcombobox current 子命令按索引（从 0 开始）设置。

```
tclvalue(var) <- values[2] # using tcl variable
tkset(combo_box, values[4]) # by value
tcl(combo_box, "current", 4) # by index
```

**获取值** 我们可以通过多种方式检索所选对象：从 Tcl 变量，或通过 tkget 使用 ttkcombobox get 子命令。

```
tclvalue(var) # TCL variable
```

```
[1] "california"
```

```
tkget(combo_box) # get subcommand
```

```
<Tcl> california
```

```
tcl(combo_box, "current") # 0-based index
```

```
<Tcl> 4
```

**事件** 虚拟事件 <<ComboboxSelected>> 在选择时发生。当组合框可编辑时，用户在按下回车键时可能期望某些操作。这会触发一个 <Return> 事件。要绑定到此事件，我们可以执行类似以下的操作：

```
tkbind(combo_box, "<Return>", function(W) {
val <- tkget(W)
cat(as.character(val), "\n")
})
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_406_0.png)

图 19.3: 添加了标签的 ttk::scale 小部件。

## 刻度小部件

用于生成可主题化刻度（滑块）控件的 ttkscale 构造函数缺失。1 我们可以简单地自行定义：

```
ttkscale <- function(parent, ...)
tkwidget(parent, "ttk::scale", ...)
```

通过 orient 选项设置方向，其值可以是 "horizontal"（默认）或 "vertical"。对于滑块大小，可使用 length 选项。

要设置范围，基本选项是 from 和 to。截至 Tk 8.5，没有 by 选项。构造函数 ttkscale（非主题化）具有 resolution 选项来指定此类步长。此外，可主题化的滑块没有任何标签或工具提示来指示其当前值。

作为一种变通方法，我们展示如何通过滑动索引来显示值向量，并在滑块两端放置标签以指示范围（图 19.3）。我们使用 R 引用类来编写此功能。

```
Slider <- setRefClass("TtkSlider",
    fields = c("frame", "widget", "var", "x", "Y"),
    methods = list(
        initialize = function(parent, x, ...) {
            initFields(x = x, var = tclVar(1))
            FUN <<- NULL
            frame <<- ttkframe(parent)
            widget <<- ttkscale(frame, from = 1, to = length(x),
                variable = var, orient = "horizontal")
            ## For this widget, the callback is passed a value
            ## which we ignore here
            tkconfigure(widget, command = function(...) {
                if (is.function(FUN)) FUN(.self)
            })
            layout_gui()
            callSuper(...)
        },
```

1 随 R 2.13.1 附带的 tcltk 版本。

```
layout_gui = function() {
tkgrid(widget, row = 0, column = 0, columnspan = 3,
	sticky = "we")
tkgrid(tklabel(frame, text = x[1]),
	row = 1, column = 0)
tkgrid(tklabel(frame, text = x[length(x)]),
	row = 1, column = 2)
tkgrid.columnconfigure(frame, 1, weight = 1)
}
add_callback = function(FUN) FUN <<- FUN,
get_value = function() as.numeric(tclvalue(var)),
set_value = function(value) {
	"Set value. Value must be in x"
	if (!is.na(value)) {
		var_local <- var
		tclvalue(var_local) <- value
	}
}
})
```

要使用它，我们有：

```
window <- tktoplevel()
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
x <- seq(0,1,by = 0.05)
##
slider <- Slider$new(parent = window, x = x)
tkpack(slider$frame, expand = TRUE, fill = "x", anchor = "n")
##
slider$set_value(0.5)
print(slider$get_value())
```

```
[1] 0.5
```

如 initialize 和 get_value 方法所示，variable 选项可用于指定一个 Tcl 变量来记录滑块的值。当变量和小部件像上面一样封装到类中时，这很方便。否则，可使用 value 选项。tkget 和 tkset 函数（使用 tkscale get 和 tkscale set 子命令）可用于获取和设置显示的值。它们的使用方式与组合框中同名子命令相同。

add_callback 方法可用于在滑块值更改时添加回调函数。

```
slider$add_callback(function(obj) print(obj$get_value()))
```

调用此函数时，我们会返回对该对象的引用，因此查找 Tcl 变量以获取值没有问题。





## 旋转框

可主题化的旋转框在 Tk 8.5.9 版本中引入。然而，截至撰写本文时，随 R for Windows 附带的库为 8.5.8，因此我们将假设不存在可主题化的旋转框小部件。在 Tk 中，spinbox 命令生成一个不可主题化的旋转框。同样，没有直接的 tkspinbox 构造函数，但可以通过以下方式定义：2

```
tkspinbox <- function(parent, ...)
tkwidget(parent, "tk::spinbox", ...)
```

不可主题化的小部件比可主题化的小部件有更多选项，因为样式属性可以按小部件单独设置。我们不会在此讨论这些内容。旋转框可用于从一系列数值或字符向量中进行选择。

例如，以下内容允许用户向任一方向滚动浏览美国的五十个州。

```
window <- tktoplevel()
spin_box <- tkspinbox(window, values = state.name, wrap=TRUE)
```

而此调用将允许滚动浏览数值序列：

```
spin_box1 <- tkspinbox(window, from=1, to = 10, increment = 1)
```

设置数值旋转框范围的基本选项是 from、to 和 increment。textvariable 选项可用于将旋转框链接到 Tcl 变量。像往常一样，这允许用户轻松获取和设置显示的值。否则，可以使用 tkget 和 tkset 函数完成这些任务。

如所见，在 Tk 中，旋转框也可用于从文本值列表中选择。这些值通过 values 选项指定。在上面的 state.name 示例中，我们将 wrap 选项设置为 TRUE，以便在到达末尾时值循环回绕。

state 选项可用于指定用户是否可以输入值，默认值为 "normal"（不编辑值，而是从给定值中选择一个，即 "readonly"），或不选择值（"disabled"）。与组合框类似，当 Tk 旋转框显示字符数据并处于 "normal" 状态时，该小部件可以像第 19.2 节中的 entry 小部件一样进行控制。

## 示例 19.4：t.test 的 GUI

本示例说明如何将基本小部件组合起来，制作一个用于收集信息以运行 t 检验的对话框。实现效果如图 19.2 所示。

2 我们将此增强为比较 tcl("info", "patchlevel") 的结果与 8.5.9，并在底层库支持时使用 "tk::spinbox"。

我们将使用一个数据存储来保存要传递给 t.test 的值。对于数据存储，我们使用一个环境来保存 Tcl 变量。

```
e <- new.env()
e$x <- tclVar(""); e$f <- tclVar(""); e$sdata <- tclVar("")
e$mu <- tclVar(0); e$alternative <- tclVar("two.sided")
e$conf.level <- tclVar(0.95); e$var.equal <- tclVar(FALSE)
```

这使我们可以轻松编写一个函数来评估 t 检验，尽管我们不予演示。

我们的布局很简单。这里我们将一个标签框架打包到窗口中，以使对话框看起来更美观。我们将在下面使用 tkgrid 几何布局管理器。

```
label_frame <- tklabelframe(frame, text = "t.test()",
                            padding = 10)
tkpack(label_frame, expand = TRUE, fill = "both",
       padx = 5, pady = 5)
```

网格将有四列，其中第 0 列和第 2 列用于标签。我们不希望标签像小部件列那样扩展，因此分配不同的权重：

```
tkgrid.columnconfigure(label_frame, 0, weight = 1)
tkgrid.columnconfigure(label_frame, 1, weight = 10)
tkgrid.columnconfigure(label_frame, 2, weight = 1)
tkgrid.columnconfigure(label_frame, 3, weight = 10)
```

这个辅助函数简化了添加标签的任务。

```
put_label <- function(parent, text, row, column) {
  label <- tklabel(parent, text = text)
  tkgrid(label, row = row, column = column, sticky = "e")
}
```

我们的第一个小部件将用于选择数据框。为此，使用了一个组合框，尽管如果存在大量数据框，则另一个小部件可能更合适。未显示的是创建组合框 x_combo 和 factor_combo 的两个类似调用，它们允许用户指定公式的部分内容。

```
put_label(label_frame, "data:", 0, 0)
data_combo <- ttkcombobox(label_frame, state = "readonly",
                          values = ProgGUIinR:::avail_dfs(),
                          textvariable = e$sdata)
tkgrid(data_combo, row = 0, column = 1, sticky="ew", padx = 2)
tkfocus(data_combo) # give focus
```

我们使用 ttkentry 小部件让用户指定均值。为此，用法很简单。

```
put_label(label_frame, "mu:", 2, 0)
mu_combo <- ttkentry(label_frame, textvariable = e$mu)
tkgrid(mu_combo, row = 2, column = 1, sticky = "ew", padx = 2)
```

选择备择假设，组合框或单选按钮组是自然选择；我们使用后者。

```
put_label(label_frame, "alternative:", 3, 0)
rb_frame <- ttkframe(label_frame)
sapply(c("two.sided","less","greater"), function(i) {
  radiobutton <-
    ttkradiobutton(rb_frame, variable = e$alternative,
                   text = i, value = i)
  tkpack(radiobutton, side = "left")
})
tkgrid(rb_frame, row = 3, column = 1, sticky = "ew", padx = 2)
```

这里我们使用范围小部件来指定置信水平。滑块使用更快，但不如旋转框精确。通过共享文本变量，小部件会自动同步。

```
put_label(label_frame, "conf.level:", 3, 2)
conf_level_frame <- ttkframe(label_frame)
tkgrid(conf_level_frame, row = 3, column = 3, columnspan = 2,
       sticky = "ew", padx = 2)
##
conf_level_scale <- tkscale(conf_level_frame,
                            from = 75, to = 100,
                            variable = e$conf_level)
conf_level_spin <- tkspinbox(conf_level_frame,
                             from = 75, to = 100, increment = 1,
                             textvariable = e$conf_level, width = 5)
##
tkpack(conf_level_scale, expand = TRUE, fill = "y",
       side = "left")
tkpack(conf_level_spin, side = "left")
```

复选框用于收集 var.equal 的逻辑值：

```
put_label(label_frame, "var.equal:", 4, 0)
var_equal_check <-
  tkcheckbutton(label_frame, variable = e$var.equal)
tkgrid(var_equal_check, row = 4, column = 1, sticky = "w",
       padx = 2)
```

对话框有标准的“取消”和“确定”按钮。

```
button_frame <- ttkframe(frame)
cancel_button <- tkbutton(button_frame, text = "cancel")
ok_button <- tkbutton(button_frame, text = "ok")
#
```

```
tkpack(button_frame, fill = "x", padx = 5, pady = 5)
tkpack(tklabel(button_frame, text = " "), expand = TRUE,
       fill = "y", side = "left")   # add a spring
sapply(list(cancel_button, ok_button), tkpack,
       side = "left", padx = 6)
```

对于 `ok_button` 按钮，我们希望收集值并运行函数。`runTTest` 函数完成此操作。我们配置两个按钮，然后添加到默认按钮绑定中，以便在获得焦点并按下回车时调用任一按钮的命令。

```
tkconfigure(ok_button, command = runTTest)
tkconfigure(cancel_button,
             command = function() tkdestroy(window))
tkbind("TButton", "<Return>", function(W) tcl(W, "invoke"))
```

此时我们的 GUI 已完成，但我们希望它能反映影响其显示的底层 R 环境的任何变化。为此，我们定义一个函数 `update_ui`，它执行两项基本操作：它搜索新数据框，并根据当前状态调整控件。工作比较繁琐，因为需要三种不同的方式来禁用小部件。

```
update_ui <- function() {
  dfName <- tclvalue(e$dataset)
  curDfs <- ProgGUIinR:::avail_dfs()
  tkconfigure(data_combo, values = curDfs)
  if (!dfName %in% curDfs) {
    dfName <- ""
    tclvalue(e$data) <- ""
  }

  if (dfName == "") {
    ## 3 ways to disable needed!!
    x <- list(x_combo, factor_combo, mu_combo,
              conf_level_scale, var_equal_check, ok_button)
    sapply(x, function(W) tcl(W, "state", "disabled"))
    sapply(as.character(tkwinfo("children", rb_frame)),
           function(W) tcl(W, "state", "disabled"))
    tkconfigure(conf_level_spin, state = "disabled")
  } else {
    ## enable univariate, ok
    sapply(list(x_combo, mu_combo, conf_level_scale, ok_button),
           function(W) tcl(W, "state", "disabled"))
    sapply(as.character(tkwinfo("children", rb_frame)),
           function(W) tcl(W, "state", "disabled"))
    tkconfigure(conf_level_spin, state = "normal")
  }

  DF <- get(dfName, envir = .GlobalEnv)
```





```r
numVars <- get_numeric.vars(DF)
tkconfigure(x_combo, values = numVars)
if(! tclvalue(e$x) %in% numVars)
    tclvalue(e$x) <- " "
# bivariate
avail_factors <- get_two_level_factor(DF)
supply(list(factor_combo, var_equal_check),
    function(W) {
    val <- if(length(avail_factors)) "!" else " "
    tcl(W, "state", sprintf("%sdisabled", val))
    })
tkconfigure(factor_combo, values = avail_factors)
if(!tclvalue(e$f) %in% avail_factors)
    tclvalue(e$f) <- " "
}
    })
update_ui()
tkbind(data_combo, "<<ComboboxSelected>>", update_ui)
```

此函数可以绑定到“刷新”按钮，或者我们可以安排在后台调用它。使用 after 命令，我们可以定期检查新的数据帧，使用任务回调。每次发出新命令时都可以调用此函数。由于调用可能代价高昂，我们仅在可用数据帧发生变化时才调用。以下是一种安排方式：

```r
require(digest)
create_function <- function() {
    .DFs <- digest(ProgGUIinR:::avail_dfs())
    f <- function(...) {
    if((val <- digest(ProgGUIinR:::avail_dfs())) != .DFs) {
    .DFs <- val
    update_ui()
    }
    return(TRUE)
    }
}
```

然后，要创建任务回调，我们有：

```r
id <- addTaskCallback(create_function())
```

## Tcl/Tk：文本、树和画布小部件

本章主要介绍 Tk 中几个较复杂的小部件，主要是文本小部件、树视图小部件和画布小部件。

### 20.1 滚动条

Tk 有几个可滚动的小部件——即使用滚动条的小部件。接受滚动条（无需太多额外步骤）的小部件具有 xscrollcommand 和 yscrollcommand 选项。对于这些小部件，在 tcltk 中使用滚动条需要两个步骤：必须构建滚动条并将其绑定到某个小部件，并且必须告知该小部件它有一个滚动条。这样，对小部件的更改可以更新滚动条，反之亦然。假设 purpose 是一个容器小部件，而 widget 具有这些选项，则以下代码将同时设置水平和垂直滚动条。

```r
xscr <- ttkscrollbar(parent, orient = "horizontal",
command = function(...) tkview(widget, ...))
yscr <- ttkscrollbar(parent, orient = "vertical",
command = function(...) tkyview(widget, ...))
```

tkxview 和 tkyview 函数设置小部件显示的部分。要将小部件链接回滚动条，set 命令用于滚动命令的回调中。在本示例中，我们在构建小部件后配置选项，但也可以在构建时完成。同样，命令采用标准形式：

```r
tkconfigure(widget,
xscrollcommand = function(...) tkset(xscr, ...),
yscrollcommand = function(...) tkset(yscr, ...))
```

虽然滚动条可以出现在任何位置，但常规位置是在父容器的右侧和下方。以下使用 grid 管理器添加滚动条。下面的权重和粘性组合将在调整窗口大小时使滚动条按预期扩展。

```r
tkgrid(widget, row = 0, column = 0, sticky = "news")
tkgrid(yscr, row = 0, column = 1, sticky = "ns")
tkgrid(xscr, row = 1, column = 0, sticky = "ew")
tkgrid.columnconfigure(parent, 0, weight = 1)
tkgrid.rowconfigure(parent, 0, weight = 1)
```

这有点繁琐，但它确实为程序员在安排滚动条时提供了一些灵活性。在后续使用中，我们将上述内容转化为函数 addScrollbars（未显示）。在基础 Tk 中，当不需要滚动条时没有简单的方法来隐藏它们，尽管 tcltk2 包中有一些可用于此目的的代码。

### 20.2 多行文本小部件

tktext 小部件创建一个多行文本编辑小部件。如果仅带有父容器构建而没有选项，则用户可以向其中输入文本：

```r
window <- tkToplevel()
tkwm.title(window, "Simple tktext example")
txt.widget <- tktext(window)
addScrollbars(window, txt.widget)
```

文本小部件不是主题小部件；因此它有许多参数来调整其外观。我们在此提及其中几个，其余留待在手册页中发现（还有许多其他内容）。参数 width 和 height 用于设置初始大小，值指定字符数和行数（不是像素；转换请参见第 17.3 节）。实际大小取决于字体，默认值为 80 乘 24 个字符。wrap 参数，其值为 "none"、"char" 或 "word"，指示是否发生换行，如果发生，是任意字符处还是仅在单词边界处。undo 参数采用逻辑值，指示是否应使用撤销机制。如果是，可以使用 control-z 键盘快捷键或子命令 tktext edit 来撤销更改。

### 插入文本

可以通过 tktext insert 子命令插入文本。这展示了如何使用 \n 添加新行：

```r
tkinsert(txt.widget,
         "1.0",
         paste("Lorem ipsum dolor",
               "sit amet,", sep = "\n"))
```

图像和其他窗口可以添加到文本缓冲区，但我们在此不讨论。值 "1.0" 是一个索引（如下所述），标记缓冲区的开头。

### 获取文本

`tktext get` 子命令用于检索缓冲区中的文本。我们使用索引指定应返回文本缓冲区的哪一部分。以下展示了如何检索缓冲区的全部内容：

```r
value <- tkget(txt_widget, "1.0", "end")
as.character(value)    # wrong way
```

```r
[1] "Lorem" "ipsum" "dolor" "sit"   "amet,"
```

```r
tclvalue(value)
```

```r
[1] "Lorem ipsum dolor\nsit amet,\n"
```

返回值的类为 tclObj。上述示例表明，强制转换为字符应使用 tclvalue 而不是 as.character，以保留空格和换行符之间的区别。

### 索引

与输入小部件一样，多个命令采用索引来指定文本缓冲区中的位置。不过，对于多行小部件，在某些情况下既需要行号也需要字符号。这些索引可以以多种方式指定。我们可以使用由句点分隔的行号和字符号，模式为 line.char。行号从 1 开始；列号从 0 开始（例如 1.0 表示从第一行第一个字符开始）。通常，我们可以指定该行上的任何行号和字符，并使用关键字 end 来引用该行上的最后一个字符。

文本缓冲区可能带有临时标记。预定义标记包括 end，用于指定缓冲区的末尾；insert，用于跟踪文本缓冲区中用户开始输入时的插入点；以及 current，它跟踪鼠标位置最近的字符。

规范

```r
value <- tkget(txt_widget, "1.0", "end")
```

使用索引 1.0 引用缓冲区的开头，并使用标记 "end" 引用末尾之后的字符。

同样，文本片段可以打上标签。格式 tag.first 和 tag.last 索引标签 tag 的范围。标记和标签将在下文进一步说明。如果已知位置的 x-y 坐标（例如通过百分比替换），则可以按位置指定索引，如 x.y。

索引也可以相对于上述规范进行调整。这种调整可以按字符数（chars）、索引位置（indices）或行数进行。例如，insert + 1 lines 指插入点下方的一行。还可使用 linestart、lineend、wordstart 和 wordend 值。因此，insert linestart 指从插入点开始的行首，end -1 wordstart 指缓冲区中最后一个单词的开头，end - 1 chars wordend 指缓冲区中最后一个单词的结尾。（end 索引指换行符后的字符，因此我们需要回退两步。）

### 删除文本

可以使用 tkdelete 删除两个索引之间的文本，例如 tkdelete(text_widget, "1.0", "end") 将清除整个缓冲区的内容。

### 平移缓冲区：tksee

插入文本后，缓冲区的可见部分可能不是所需部分。tktext see 子命令用于将缓冲区定位到指定索引，其唯一参数。

### 标签

标签是为文本缓冲区中的字符分配名称的一种手段。标签可用于调整标记字符的前景、背景和字体属性，以区别于构建小部件时全局指定的属性或之后配置的属性。插入文本时可以通过追加到参数列表来设置标签，如下所示：

```r
tkinsert(text_widget, "end", "last words", "lastWords",)
```

文本添加后，可以通过 tktext tag add 子命令设置标签，使用索引指定位置。以下使用 first_word 标签标记第一个单词：

```r
tktag.add(text_widget, "first_word", "1.0 wordstart", "1.0 wordend")
```

tktext tag configure 可用于配置标记字符的属性。例如：

```r
tktag.configure(text_widget, "first_word", foreground = "red", font = "helvetica 12 bold")
```

标签还有几个其他配置选项。在 R 会话中，不带配置值调用子命令 tktext tag configure 可以生成一个晦涩的列表。

### 选择

当前选择（如果有）由 sel 标签指示，sel.first 和 sel.last 提供引用选择的索引（假设选项 exportSelection 未被修改）。这些标签可以与 tkget 一起用于检索当前选定的文本。如果没有当前选择，将抛出错误。要检查是否存在当前选择，可以使用以下代码：

```r
has_selection <- function(W) {
  ranges <- tclvalue(tcl(W, "tag", "ranges", "sel"))
  length(ranges) > 1 || ranges != ""
}
```





## 剪切、复制和粘贴

剪切、复制和粘贴命令通过 Tk 函数 tk_textCut、tk_textCopy 和 tk_textPaste 实现。它们的唯一参数是文本小部件。这些命令使用当前选择和插入点。例如，要剪切当前选择，我们有：

```
tcl("tk_textCut", text_widget)
```

## 标记

标记用于标记缓冲区中的字符；标记表示缓冲区中可以修改的位置。例如，标记 insert 和 current 分别指光标位置和鼠标当前位置。此类信息可用于提供上下文相关的弹出菜单，如以下代码示例所示：

```
popup_context <- function(w, x, y) {
  # or use sprintf("%s%s%s", x, y) for "current"
  cur <- tkget(W, "current wordstart", "current wordend")
  cur <- tclvalue(cur)
  popup_context_menu_for(cur, x, y) # some function
}
```

要分配一个新标记，我们使用 tktext mark set 子命令，通过索引指定名称和位置。标记指字符之间的空格。标记的重力可以是左或右。当它是右（默认值）时，新插入的文本位于标记的左侧。例如，要跟踪初始插入点和当前插入点，可以使用以下命令标记初始点（下文标记为 leftlimit）：

```
tkmark.set(text_widget, "leftlimit", "insert")
tkmark.gravity(text_widget, "leftlimit", "left") # keep on left
tkinsert(text_widget, "insert", "new text")
tkget(text_widget, "leftlimit", "insert")
```

```
<Tcl> new text
```

使用 tktext mark gravity 子命令是为了使标记附着到插入点处的最左字符。随着更多文本的插入，最右字符会发生变化，因此在这里选择它不是一个好主意。

## 编辑命令

tktext edit 子命令可用于撤销文本。同样，它可以用于测试缓冲区是否已被修改，如下所示：

```
tcl(text_widget, "edit", "undo") # no output
tcl(text_widget, "edit", "modified") # 1 = TRUE
```

```
<Tcl> 1
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_418_0.png)

图 20.1: 用于显示格式化 R 命令及其输出的文本小部件。

## 事件

文本小部件有几个重要事件。小部件定义了虚拟事件 <<Modified>> 和 <<Selection>>，分别指示缓冲区被修改或选择发生变化时。与单行文本小部件类似，事件 <<KeyPress>> 和 <<KeyRelease>> 指示按键活动。百分号替换 k 给出键码，K 以字符串形式给出键符号（N 是十进制数）。

## 示例 20.1：在文本缓冲区中显示命令

本示例展示了如何使用文本缓冲区显示 R 命令的输出，采用的是从 Sweave 修改而来的方法。我们将其设想为更大 GUI 的一部分，该 GUI 生成要评估的命令。不过，对于本示例，我们构建了一个简单的 GUI（图 20.1）。

```
w <- tktoplevel(); tkwm.title(w, "Text buffer example")
f <- tkframe(w, padding = c(3,3,12,12))
tkpack(f, expand = TRUE, fill = "both")
txt <- tktext(f, width = 80, height = 24) # default size
addScrollbars(f, txt)
```

为了区分命令及其输出，我们定义了以下标记：

```
tktag.configure(txt, "commandTag", foreground = "blue",
                font = "courier 12 italic")
tktag.configure(txt, "outputTag", font = "courier 12")
tktag.configure(txt, "errorTag", foreground = "red",
                font = "courier 12 bold")
```

以下函数用于评估命令块，然后将值插入文本缓冲区，使用上面指定的不同标记标签来区分命令和输出。

```
eval_cmd_chunk <- function(txt, cmds) {
  cmd_chunks <- try(parse(text = cmds), silent = TRUE)
  if(inherits(cmd_chunks,"try-error")) {
    tkinsert(txt, "end", "Error", "errorTag") # add markup tag
  }

  for(cmd in cmd_chunks) {
    cutoff <- 0.75 * getOption("width")
    dcmd <- deparse(cmd, width.cutoff = cutoff)
    command <-
      paste(getOption("prompt"),
            paste(dcmd, collapse = "\n"),
            getOption("continue"), sep = ""),
    sep = "", collapse = "")
    tkinsert(txt, "end", command, "commandTag")
    tkinsert(txt, "end", "\n")
    ## output should clear code for errors in eval!
    output <- capture.output(eval(cmd, envir = .GlobalEnv))
    output <- paste(output, collapse = "\n")
    tkinsert(txt, "end", output, "outputTag")
    tkinsert(txt, "end", "\n")
  }
}
```

其用法如下。

```
eval_cmd_chunk(txt, "2 + 2; lm(mpg ~ wt, data = mtcars)")
```

### 20.3 菜单

Tk 中的菜单栏和弹出菜单使用 tkmenu 构建。父参数取决于菜单的用途。顶级菜单栏（例如出现在窗口顶部的菜单栏）以顶级窗口为父；菜单栏的子菜单使用父菜单；弹出菜单使用小部件。

Tk 中的菜单小部件有一个“撕离”选项。此功能曾在 GUI 中很常见，但现在很少见，因此建议禁用此选项。tearoff 选项可在构建时用于覆盖默认行为。否则，以下命令可全局禁用：

```
tcl("option","add","*tearOff", 0) # disable tearoff menus
```

顶级菜单栏使用 tkconfigure 附加到顶级窗口，以设置窗口的菜单选项。对于 Mac OS X 的 aqua Tk 库，当窗口获得焦点时，此菜单将出现在顶部菜单栏上。对于其他操作系统，它出现在窗口顶部。对于 Mac OS X，如果未为顶级窗口提供菜单，将显示一个与您的应用程序无关的默认菜单栏。可通过以下函数测试原生 Mac OS X：

```
using <- function()
as.character(tcl("tk", "windowingsystem")) == "aqua"
```

tkpopup 函数有助于创建弹出菜单。此函数有用于菜单栏的参数，以及用于菜单弹出位置的参数。例如，以下事件代码将弹出菜单 pmb（尚未定义）绑定到按钮 b 的右键单击事件。由于 Mac OS X 可能没有第三个鼠标按钮，即使有，其称呼也不同，因此回调会有条件地绑定到不同的事件。

```
doPopup <- function(X, Y) tkpopup(pmb, X, Y) # define callback
if (using()) {
  tkbind(button, "<Button-2>", doPopup) # right click
  tkbind(button, "<Control-1>", doPopup) # Control + click
} else {
  tkbind(button, "<Button-3>", doPopup)
}
```

## 添加子菜单和操作项

菜单显示操作项的层次结构视图。通过 tkmenu add 子命令将项添加到菜单。菜单的嵌套结构是通过将 tkmenu 对象作为项，使用 tkmenu add cascade 子命令来实现的。label 选项用于标记菜单，menu 选项用于指定子菜单。

相似项的分组可以通过嵌套完成，也可以通过视觉分隔完成。后者通过 tkmenu add separator 子命令实现。

可以添加几种不同类型的操作项：

### 命令

操作项是与命令关联的一项。最简单的代理是菜单中的按钮，在用鼠标选择时激活命令。tkmenu add command 允许我们指定标签、命令，并可选地指定带有 compound 值的图像以调整其布局。操作命令可能针对不同的小部件调用，因此使用百分号替换会有问题。我们还可以通过 accelerator 选项指定显示键盘快捷键，但必须有单独的回调来监听此组合。

### 复选框

操作项也可以由复选框代理。要创建一个，使用 tkmenu add checkbutton 子命令。可用参数包括 label（用于指定文本）、variable（用于指定存储状态的 Tcl 变量）、onvalue 和 offvalue（用于向 Tcl 变量指定状态），以及 command（用于在切换选中状态时指定回调）。初始状态由 Tcl 变量中的值设置。

### 单选按钮

此外，操作项可以通过单选按钮组呈现。这些使用 tkmenu add radiobutton 子命令指定。label 选项用于标识条目，variable 用于设置文本变量并对添加的按钮进行分组，command 用于在选择该条目时指定命令。

操作项也可以放置在某个项之后，而不是放在末尾，使用 tkmenu insert command index 子命令。索引可以按数字指定，0 为菜单中的第一个项。更方便的是，可以通过指定与菜单当前标签匹配的模式来确定索引。

### 设置状态

state 选项用于获取和设置菜单项的当前状态。此值通常为 normal 或 disabled，后者表示该项不可用。状态可以在添加项时设置，也可以事后通过 tkmenu entryconfigure 命令进行配置。此函数需要指定菜单栏，并将项指定为索引或与标签匹配的模式。

## 示例 20.2：简单菜单示例

本示例展示了如何使用文本输入小部件制作一个非常简单的代码编辑器。我们使用 svMisc 包，因为它定义了我们使用的几个 GUI 辅助函数。

```
library(svMisc)      # for some helpers
showCmd <- function(cmd) {
  writeLines(captureAll(parseText(cmd)))
}
```

我们从一个简单的 GUI 开始，该 GUI 包含一个顶级窗口，其中包含文本输入小部件。

```
window <- tktoplevel()
tkwm.title(window, "Simple code editor")
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
text_buffer <- tktext(frame, undo = TRUE)
addScrollbars(frame, text_buffer)
```





使用 tkmenu，我们创建一个顶级菜单栏 menu_bar，并将其附加到我们的顶级窗口。随后，我们创建“file”和“edit”子菜单。

```r
menu_bar <- tkmenu(window)
tkconfigure(window, menu = menu_bar)
#
file_menu <- tkmenu(menu_bar)
tkadd(menu_bar, "cascade", label = "File", menu = file_menu)
#
edit_menu <- tkmenu(menu_bar)
tkadd(menu_bar, "cascade", label = "Edit", menu = edit_menu)
```

向这些子菜单栏添加操作项。首先，我们创建一个命令来评估缓冲区的内容：

```r
tkadd(file_menu, "command", label = "Evaluate buffer",
      command = function() {
        cur_val <- tclvalue(tkget(text_buffer, "1.0", "end"))
        showCmd(cur_val)
      })
```

然后创建一个命令来仅评估当前选区：

```r
tkadd(file_menu, "command", label = "Evaluate selection",
      state = "disabled",
      command = function() {
        cur_sel <- tclvalue(tkget(text_buffer,
                                  "sel.first", "sel.last"))
        showCmd(cur_sel)
      })
```

最后，我们用分隔符和退出操作结束 file 菜单：

```r
tkadd(file_menu, "separator")
tkadd(file_menu, "command", label = "Quit",
      command = function() tkdestroy(window))
```

edit 菜单包含撤销和重做项。为说明目的，我们向撤销项添加一个图标。

```r
img <- system.file("images","up.gif", package = "gWidgets")
tkimage.create("photo", "::img::undo", file = img)
tkadd(edit_menu, "command", label = "Undo",
      image = "::img::undo", compound = "left",
      state = "disabled",
      command = function() tcl(text_buffer, "edit", "undo"))
tkadd(edit_menu, "command", label="Redo", state = "disabled",
      command = function() tcl(text_buffer, "edit", "redo"))
```

为了更新 GUI，我们希望配置菜单项以反映当前缓冲区是否有选区或可以撤销或重做。要检查

```r
tkbind(text_buffer, "<<Selection>>", function(W) {
hasSelection <- function(W) {
    ranges <- tclvalue(tcl(W, "tag", "ranges", "sel"))
    length(ranges) > 1 || ranges != ""
}
# configure using an index
sel_state <- ifelse(hasSelection(W), "normal", "disabled")
tkentryconfigure(file_menu, 2, state = sel_state)
})
```

要检查重做和撤销，我们绑定到 Modified 虚拟事件。

```r
tkbind(text_buffer, "<<Modified>>", function(W) {
# not really can_undo/can_redo but nothing suitable
can_undo <- as.logical(tcl(W,"edit","modified"))
undo_state <- ifelse(can_undo, "normal", "disabled")
sapply(c("Undo", "Redo"), function(i) # match pattern
    tkentryconfigure(edit_menu, i, state = undo_state))
})
```

我们向菜单栏添加一个快捷方式条目，并为“撤销”的键盘快捷键向顶级窗口添加绑定。

```r
if(using.Mac()) {
tkentryconfigure(edit_menu, "Undo", accelerator="Cmd-z")
tkbind(window, "<Option-z>", function() {
    tcl(text_buffer, "edit", "undo")
})
} else {
tkentryconfigure(edit_menu, "Undo", accelerator="Control-u")
tkbind(window, "<Control-u>", function() {
    tcl(text_buffer, "edit", "undo")
})
}
```

为说明弹出菜单，我们在文本小部件中定义一个菜单，它将获取所有可补全当前单词的函数，使用 svMisc 包中的 completion 函数来提供补全。下面使用 current wordstart 和 current wordend 来查找插入点处的单词对于 R 来说并不完全正确，因为它会在句点处停止，但我们不打算修复此问题。

```r
do_popup <- function(W, X, Y) {
cur <- tclvalue(tkget(W, "wordstart",
    "current wordend"))
tcl(W, "tag", "add", "popup", "current wordstart",
    "current wordend")
possible_vals <- head(completion(cur)[,1, drop=TRUE], n=20)
if(length(possible_vals) > 1) {
popup <- tkmenu(text_buffer) # create menu for popup
sapply(possible_vals, function(i) {
    tkadd(popup, "command", label=i, command = function() {
        tcl("w", "replace", "popup.first", "popup.last", i)
    })
})
tkpopup(popup, X, Y)
}
}
```

对于弹出菜单，我们为底层窗口系统设置适当的绑定。对于 OS X 中的第二个鼠标按钮绑定，我们清除剪贴板。否则，文本将被粘贴进去，因为此鼠标操作已经为文本小部件设置了默认绑定。

```r
if (!using_Mac()) {
    tkbind(text_buffer, "<Button-3>", do_popup)
} else {
    tkbind(text_buffer, "<Button-2>", function(W,X,Y) {
        # UNIX legacy re mouse-2 click for selection copy
        tcl("clipboard","clear","displayof" = W)
        do_popup(W,X,Y)
    }) # right click
    tkbind(text_buffer, "<Control-1>", do_popup) # Ctrl+click
}
```

### 20.4 Treeview 小部件

主题化的 treeview 小部件可用于显示矩形数据（如数据框）或层次数据（如列表）。用法相似，只是有一个小变化以指示层次结构。

### 矩形数据

tktreeview 构造函数创建树小部件。与 GTK+ 或 Qt 不同，此小部件没有单独的模型，但有一种方法可以调整显示内容。参数 columns 用于指定列的内部名称并指示列数。除非需要显式名称，否则 1:n 的值即可。参数 display-columns 用于控制实际显示哪些列。默认值为 "all"，但可以给出索引或名称的向量。
小部件的大小有两种指定方式。height 参数用于调整可见行数。小部件的请求宽度由每个列的组合宽度决定，其调整将在后面提及。
如果 frame 是一个框架，则以下调用将创建一个 treeview 小部件，每次显示一列和 25 行，类似于 Tk 中较旧的非主题化列表框小部件。

```r
treeview <-
tktreeview(frame,
           columns = 1,      # column identifier is "1"
           show = "headings", # not "#0"
           height = 25)
addScrollbars(frame, treeview) # our scroll bar function
```

treeview 小部件有一个用于显示树状数据的初始列。该列由 #0 引用。show 参数控制是否显示此列。值 "tree" 仅显示此列；"headings" 将显示其他列，但不显示第一列；组合值 "tree headings" 将显示两者（默认值）。此外，treeview 是可滚动的小部件，因此它有 xscrollcommand 和 yscrollcommand 参数来指定滚动条。

### 添加值

矩形数据具有行和列结构。在 R 中，数据框在内部按列向量存储，因此每个列可能有自己的类型。treeview 小部件不同：它将所有数据作为字符数据存储，并且我们逐行与数据交互。

Values can be added to the widget through the tktreeview insert parent item [text] [values] subcommand. This requires the specification of a parent (always the root "" for rectangular data) and an index for specifying the location of the new child among the previous children. The special value "end" indicates placement after all other children, as would a number larger than the number of children. A value of 0 or a negative value would put it at the beginning.

在示例中，我们可以这样将可能的 CRAN 镜像列表添加到 treeview 显示中。

```r
x <- getCRANmirrors()
Host <- x$Host
shade <- c("none", "gray")    # tag names
for(i in seq_along(Host)) {
  ID <- tkinsert(treeview, "", "end",
                  values = as.tclObj(Host[i]),
                  tag = shade[i %% 2 + 1]) # none or gray
}
tktag.configure(treeview, "gray", background = "gray95")
```

为填充每行的内容，使用 values 选项。如果只有一列，如当前示例，添加值时需要小心。对 as.tclObj 的调用可防止小部件在第一个空格后丢弃值。1 否则，我们可以传递适当长度的字符向量。

每行还有许多其他选项。如果存在列 #0，则 text 选项用于指定树行的文本，以及

1将值包含在大括号内也是如此。





可以使用 image 选项指定要放置在文本值左侧的图像。最后，我们提到 insert 的 tag 选项，可用于为插入的行指定标签。这允许使用子命令 `ttktreeview` tag configure 来配置背景颜色。此外，我们可以调整项目的前景颜色、字体或图像。

## 列属性

列可以按列单独配置。列可以通过 columns 参数指定的名称或从 1 开始的编号来引用，其中 "#0" 引用树列。列标题可以通过 `ttktreeview` heading 子命令设置。标题类似于按钮小部件，可以是文本、图像或两者兼有。标题的文本位置可以通过 anchor 选项进行定位。例如，此命令将使第一列的文本标题居中：

```
tcl(treeview, "heading", 1, text = "Host", anchor = "center")
```

`ttktreeview` column 子命令可用于调整列的属性，包括列的大小。width 选项用于指定列的像素宽度（默认值较大）；由于小部件可能会调整大小，我们可以通过 minwidth 选项指定最小列宽。当分配给树小部件的空间超过列所请求的空间时，stretch 选项指定为 TRUE 的列会调整大小以填充可用空间。在每个列中，单元格内每个条目的位置由 anchor 选项控制，使用罗盘点（方位点）。

例如，此命令将调整 treeview 的唯一列的属性：

```
tcl(treeview, "column", 1, width = 400, stretch = TRUE, anchor = "w")
```

## 示例 20.3: 用于填充表格的便捷函数

我们将上述命令整合到一个便捷函数中，以便后续使用。以下假设 `m` 是一个字符矩阵。它返回一个包含外部框架和 treeview 对象的列表。

```
populate_rectangular_treeview <- function(parent, m) {
  enc_frame <- ttkframe(parent)
  frame <- ttkframe(enc_frame)
  tkpack(frame, expand = TRUE, fill = "both")
  treeview <- ttkTreeview(
  columns = seq_len(ncol(m)),
  show = "headings")
  addScrollbars(frame, treeview)
  tkpack.propagate(enc_frame, FALSE) # size from frame
}
```

```
## headings ,widths
font_measure <- tcl("font","measure","TkTextFont","0")
charwidth <- as.integer(tclvalue(font_measure))
sapply(seq_len(ncol(m)), function(i) {
  tcl(treeview, "heading", i, text = colnames(m)[i])
  tcl(treeview, "column", i,
       width = 10 + charwidth*max(apply(m, 2, nchar)))
})
tcl(treeview, "column", ncol(m), stretch = TRUE)
## values
if(ncol(m) == 1) m <- as.matrix(paste("", m, " ", sep=""))
apply(m, 1, function(vals)
  tcl(treeview, "insert", "", "end", values = vals))
## return(list(treeview = treeview, frame = enc_frame))
}
```

使用 tkpack.propagate 允许我们通过配置外部框架的大小来控制外部组件的大小。否则，在请求大小的计算中，treeview 小部件将返回由其列宽计算出的宽度。但是，我们使用水平滚动条来避免这种情况。

要使用此功能，我们需要配置可滚动框架小部件的大小。

例如：

```
window <- tktoplevel()
m <- sapply(mtcars, as.character)
a <- populate_rectangular_treeview(window, m)
tkconfigure(a$treeview, selectmode = "extended") # multiple
tkconfigure(a$frame, width = 300, height = 200) # frame size
tkpack(a$frame, expand = TRUE, fill = "both")
```

## 项目 ID

每行都有一个由小部件在添加行时生成的唯一项目 ID。基础 ID 是 ""（这就是之前为矩形数据的 parent 值指定它的原因）。对于矩形显示，所有 ID 的列表可以通过 tktreeview children 子命令找到，我们将在下一节中描述它。这里我们看到它被用于查找根的子项。此外，我们展示了 tktreeview index 命令如何返回行索引。

```
children <- tcl(treeview, "children", "")
(children <- head(as.character(children))) # as.character
```

```
[1] "I001" "I002" "I003" "I004" "I005" "I006"
```

```
sapply(children, function(i) tclvalue(tkindex(treeview, i)))
```

```
I001 I002 I003 I004 I005 I006
"0" "1" "2" "3" "4" "5"
```

## 检索值

`ttk::treeview item` 子命令可用于获取每行存储的值和其他属性。我们指定项目和相应的选项：

```
x <- tcl(treeview, "item", children[1], "-values") # no tkitem
as.character(x)
```

```
[1] "Universidad Nacional de La Plata"
```

从 `item` 命令返回的值可能难以解析，因为 Tcl 会在带有空格的值周围放置大括号。通过 as.character 进行的强制转换在提取各个列方面效果好得多。使用 item 命令的一个可能替代方案是保留原始数据框，并使用项目的索引从原始数据中提取值。

## 移动和删除项目

`ttk::treeview move` 子命令可用于替换子项。与 `insert` 命令一样，需要指定父项以及新子项在现有子项中的位置索引。要移动的项目通过其 ID 引用。`ttk::treeview delete` 和 `ttk::treeview detach` 可用根据其 ID 从显示中移除项目。后者命令允许项目在稍后重新插入。

## 选择

用户可以使用鼠标选择一行或多行，这由 selectmode 选项控制。默认值 "extended" 允许选择多行，"browse" 限制为仅选择单行，如果设置为 none 则无法进行选择。

`ttk::treeview` select 命令将返回当前选择。如果 selectmode 参数设置为 "extended"，当前选择将标记零个、一个或多个项目。如果使用 as.character 转换为字符串，这将是所选项目 ID 的字符向量。此外，set、add、remove 和 toggle 子命令可用于以编程方式调整选择。

例如，要选择前六个子项，我们有：

```
tkselect(treeview, "set", children)
```

要切换选择，我们有：

```
tkselect(treeview, "toggle", tcl(treeview, "children", ""))
```

最后，所选 ID 通过以下方式返回：

```
IDs <- as.character(tkselect(treeview))
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_429_0.png)

图 20.2: 使用 tktreeview 显示各种 CRAN 站点。此插图添加了一个类似搜索的框，以筛选显示用于选择的存储库。

## 事件和回调

除了键盘事件 <KeyPress> 和 <KeyRelease>，以及鼠标事件 <ButtonPress>、<ButtonRelease> 和 <Motion> 之外，当选择更改时，会生成虚拟事件 <<TreeviewSelect>>。

在键盘或鼠标事件回调中，可以通过位置识别点击的列和行，如以下示例回调所示。

```
callback_example <- function(w, x, y) {
    col <- as.character(tkidentify(w, "column", x, y))
    row <- as.character(tkidentify(w, "row", x, y))
    ## now do something ...
}
```

## 示例 20.4: 筛选表格

我们通过一个略有改进的用于选择 CRAN 镜像的 GUI 来说明上述内容。这添加了一个文本框，用于筛选可能很大的项目显示，以避免滚动浏览长列表。

```
DF <- getCRANmirrors()[, c(1,2,5,4)]
```

我们使用文本输入小部件，允许用户在输入时填充显示中的值。

```
frame_0 <- ttkframe(frame); tkpack(frame_0, fill = "x")
label <- tklabel(frame_0, text = "filter:")
tkpack(label, side = "left")
filter_var <- tclVar("")
filter_entry <- tkentry(frame_0, textvariable = filter_var)
tkpack(filter_entry, side = "left")
```

treeview 只会显示数据框的前三列，尽管我们存储了包含 URL 的第四列。





```r
frame_1 <- ttkframe(frame)
tkpack(frame_1, expand = TRUE, fill = "both")
treeview <- ttktreeview(frame_1, columns = 1:ncol(DF),
             displaycolumns = 1:(ncol(DF) - 1),
             show = "headings", # not "tree"
             selectmode = "browse") # single selection
addScrollbars(frame_1, treeview)
```

我们按如下方式配置列宽和标题：

```r
widths <- c(100, 75, 400)  # hard coded
nns <- names(DF)
for (i in 1:3) {
  tcl(treeview, "heading", i, text = nns[i])
  tcl(treeview, "column", i, width = widths[i],
      stretch = TRUE, anchor = "w")
}
```

treeview 小部件不执行内部过滤。因此，在过滤时我们将替换所有值。以下辅助函数用于使用数据框中的值填充小部件。

```r
fillTable <- function(treeview, DF) {
  children <- as.character(tcl(treeview, "children", ""))
  for(i in children)
    tcl(treeview, "delete", i)    # out with old
  shade <- c("none", "gray")
  for(i in seq_len(nrow(DF)))
    tcl(treeview, "insert", "", "end", tag = shade[i %% 2],
        text = "",
        values = unlist(DF[i,]))    # in with new
  tktag.configure(treeview, "gray", background = "gray95")
}
```

初始调用使用整个数据框填充表格。

```r
fillTable(treeview, DF)
```

过滤通过将用户输入与主机值进行 grep 匹配来工作。我们绑定到 <KeyRelease>（而不是 <KeyPress>），以便捕获最后一次按键。

```r
cur_ind <- 1:nrow(DF)
tkbind(filter_entry, "<KeyRelease>", function(W, K) {
  val <- tclvalue(tkget(W))
  pass_vals <- apply(DF, 1, function (...) 
    paste(..., collapse = " "))
  ind <- grep(val, pass_vals)
}
```

2. GTK+ 和 Qt 的模型-视图-控制器架构使这项任务更容易，因为它允许使用中间代理模型。

![](img/b954c997605e3b9e63bd4fa3699aae4a_431_0.png)

图 20.3：用于对数据框进行子集化的对话框。该示例引入了一个引用类，用于包含未知数量的项目，所有项目均为项目类的实例。

```r
if(length(ind) == 0) ind <- 1:nrow(DF)
fillTable(treeview, DF[ind,])
)
```

此绑定用于通过双击事件捕获用户的选择。在回调中，我们设置 CRAN 选项然后撤回窗口。

```r
tkbind(treeview, "<Double-Button-1>", function(w, x, y) {
  sel <- as.character(tcl(w, "identify", "row", x, y))
  vals <- tcl(w, "item", sel, "values")
  URL <- as.character(vals)[4]
  repos <- getOption("repos") # not tclvalue
  repos["CRAN"] <- gsub("/$", "", URL[1L])
  options(repos = repos)
  tkwm.withdraw(tkwinfo("toplevel", w))
})
```

## 示例 20.5：用于对数据框进行子集化的对话框

这个较长的示例创建了一个框架，用于显示长度不确定的相似项目列表。此类框架有多种用途。例如，公式 GUI 可能有由 + 值之间的术语给出的项目，或者 ggplot2 GUI 可能有表示图表单独级别的项目。在这里，我们使用该框架为 subset 函数的 subset 参数创建一个对话框。该参数将任意数量的产生逻辑值的语句组合起来，以生成数据框的逻辑索引。对于我们的框架，每个项目将生成其中一个逻辑语句，我们的列表将保存这些项目。

要实现此功能，我们首先创建一个 FilterList 类。我们的类有几个属性：DF 用于保存数据框；l 用于保存列表项目；id 用于保存内部计数器以引用列表项目；以及 `frame` 用于保存 `ttkframe` 实例，即每个项目的父容器。

3. 作者想感谢 Liviu Andronic 为本示例提供的相关想法。

```r
setOldClass("tkwinn")
setOldClass("tclVar")
FilterList <- setRefClass("FilterList",
   fields = list(
     DF = "data.frame",
     l = "list",
     id = "ANY",
     frame = "tkwinn"
   ))
```

过滤列表的主界面有限。为了管理，我们定义了一个添加列表项目的方法和一个删除列表项目的方法。我们还需要一个方法（get_value）来分析项目并生成用于对数据框进行子集化的逻辑向量。除此之外，我们还有设置 GUI 的方法、用于查看当前子集化的预览方法，以及从数据框中选择变量的方法。

首先，我们定义一个设置 GUI 的方法。在这里，我们将一个框架（enc_frame）打包到传入的父容器中，以保存 GUI 的各个部分。这些部分包括一个保存项目的框架和一个保存按钮的框架。我们使用 tkgrid 布局管理器，它允许我们根据需要扩展顶部框架，同时让按钮获得额外的扩展空间。

```r
FilterList$methods(
  setup_gui = function(parent) {
    enc_frame <- ttkframe(parent, padding = 5)
    tkpack(enc_frame, expand = TRUE, fill = "both")
    frame <- ttkframe(enc_frame)
    button_frame <- ttkframe(enc_frame)
    ## use grid to manage these
    tkgrid(frame, sticky = "news")
    tkgrid(button_frame, sticky = "new")
    tkgrid.rowconfigure(enc_frame, 1, weight = 1)
    tkgrid.columnconfigure(enc_frame, 0, weight = 1)
    ##
    add_button <-
      ttkbutton(button_frame, text = "Add",
                command = function() .self$add())
    preview_button <-
      ttkbutton(button_frame, text = "Preview",
                command = function() .self$preview())
    ##
    sapply(list(add_button, preview_button), tkpack,
           side = "left", padx = 5)
  }
)
```

这意味着需要使用 tkpack 来管理此父容器的任何其他子项。另一种方法是返回封装框架对象，以便用户按需管理。

initialize 方法只是初始化我们的字段，然后设置 GUI。由于目的是过滤数据框，DF 参数没有默认值且必须指定。

```r
FilterList$methods(
  initialize = function(DF, parent, ...) {
    initFields(DF = DF, l = list(), id = 0L)
    setup_gui(parent)
    callSuper(...)
  }
)
```

在显示过滤器之前，我们强制用户选择用于过滤的变量。此选择涉及从可能的许多选项中选择一个。表格是此目的的绝佳选择，因为它能优雅地处理许多值。此便捷方法在模态对话框窗口中提供一个表格选择小部件。当用户选择表格中的某一行时，会发生选择。

```r
FilterList$methods(
  select_variable = function() {
    "Return a variable name from the data frame"
    x <- sapply(DF, function(i) class(i)[1])
    m <- cbind(Variables = names(x), Type = x)
    window <- tktoplevel()
    fr <- ttkframe(window, padding = c(3,3,3,12))
    tkpack(fr, expand = TRUE, fill = "both")
    ##
    a <- populate_rectangular_treeview(fr, m)
    tkconfigure(a$frame, width = 300, height = 200)
    tkpack(a$frame, expand = TRUE, fill = "both")
    ## select a value, store in out
    out <- NA
    tkbind(a$ttl, "<<TreeviewSelect>>", function(w) {
      sel <- tcl(w, "selection")
      val <- tcl(w, "item", sel, "-values")
      assign("out", as.character(val)[1],
             inherits = TRUE)
      tkdestroy(window)
    })
    tkwait.window(window)
    return(out)
  }
)
```

我们自己的 add 方法有几个任务：选择变量、创建新的过滤器项目、创建容器、执行内部簿记，最后调用项目的 make_gui 方法。newFilterItem 调用是一个 S3 泛型，用作工厂方法，以找到正确的过滤器项目引用类，为变量生成适当的过滤器。

```r
FilterList$methods(
  add = function(variable_name, ...) {
    if (missing(variable_name))
      variable_name <- select_variable()
    x <- get(variable_name, DF)
    ## new item
    id <- .id + 1
    item <- newFilterItem(x, variable_name, id, .self)
    ## make frame
    enc_frame <- ttkframe(frame)
    tkpack(enc_frame,
           expand = TRUE, fill = "both", pady = 2)
    l[[as.character(id)]] <- list(frame = enc_frame,
                                  item = item)
    item$make_gui(enc_frame)
  }
)
```

要删除对象，我们需要从内部列表和 GUI 中将其删除。我们使用 tkpack 来管理项目，因此使用 tkpack.forget 来删除项目。在 add 方法中，我们存储封装框架以简化此任务。

```r
FilterList$methods(
  remove=function(id_obj, ...) {
    "Remove: id is character or item object"
    if(is.character(id_obj))
      id.obj <- id_obj$id
    tkpack.forget(l[[id_obj]]$frame)
    l[[id_obj]] <- NULL
  }
)
```

在这里，我们查询所有项目并将它们组合以创建逻辑索引向量。下面描述的项目接口将提供其自身的 get_value 方法，因此此任务是合并每次调用的结果。我们在这里使用 all，但如果我们想扩展此 GUI，一个领域是允许用户在每个项目之间指定“and”或“or”。

```r
FilterList$methods(
  get_value = function() {
    "Return logical value for all filter items"
    if(length(l) == 0)
      return(rep(TRUE, length=nrow(DF)))
    ##
    out <- sapply(l, function(i) i$item$get_value())
    out[is.na(out)] <- FALSE ## coerce NA to FALSE
  }
)
```





```
apply(out, 1, all)
})
```

`get_value()` 方法使得提供预览方法以显示子集当前状态变得容易。基本上，我们只需创建想要显示的字符矩阵，然后使用之前定义的 `populate_rectangular_treeview()` 函数。

```
FilterList$methods(
  preview = function() {
    "Preview data frame"
    ind <- get_value()
    if(!any(ind)) {
      message("No matches")
      return()
    }
    ## coerce to character
    m <- DF[ind,]
    for(i in seq_along(m))
      m[,i] <- as.character(m[,i])
    ##
    window <- tktoplevel()
    fr <- ttkframe(window, padding = c(3,3,3,12))
    tkpack(fr, expand = TRUE, fill = "both")
    a <- populate_rectangular_treeview(fr, m)
    tkconfigure(a$frame, width = 400, height = 300)
    tkpack(a$frame, expand = TRUE, fill = "both")
    ##
    button <- ttkbutton(fr, text = "dismiss",
      command=function() tkdestroy(window))
    tkpack(button, anchor = "sw")
    tkwait.window(window)
  }
)
```

要使用这个新类，我们将把它集成到对话框中。所需的基本调用大致如下：

```
window <- tktoplevel()
require(MASS)
filter_list <- FilterList$new(DF = Cars93, parent = window)
```

但在此之前生效，我们需要定义筛选项类。

## 筛选项

如前所述，我们使用 S3 泛型来选择引用类以提供适当的筛选项。这些仍需定义，但我们展示默认选择。

```
newFilterItem <- function(x, nm = deparse(substitute(x)), id,
list_ref) UseMethod("newFilterItem")
```

```
newFilterItem.default <- function(x,nm=deparse(substitute(x)),
                                      id, list_ref) {
  FilterItemNumeric$new(x = x, nm = nm, id = id,
                        list_ref = list_ref)
}
```

筛选项需要生成用于索引的逻辑向量。至少，我们需要几个属性：x 用于存储我们正在考虑的变量的数据；nm 用于存储此变量的名称；id 用于存储此项在筛选列表中存储的位置的 id；以及 list_ref 用于存储对筛选列表的引用。

```
FilterItem <- setRefClass("FilterItem",
  fields = list(
    x = "ANY",
    nm = "character",
    id = "character",
    list_ref = "ANY"
  ))
```

筛选项接口并不复杂。最重要的方法是 get_value，用于返回逻辑变量。该方法由筛选列表同名的 get_value 方法调用。此外，我们在筛选列表中调用项的 make_gui 方法。最后一个方法只是一个 remove 方法，它会回调到项的父筛选列表的 remove 方法。

```
FilterItem$methods(
  initialize = function(...) {
    initFields(...)
    .self
  },
  get_value = function() {
    "Return logical value of length x"
    stop("Must be subclassed")
  },
  remove = function() list_ref$remove(.self),
  make_gui = function(parent, ...) {
    "Set up GUI, including defining widgets"
    remove_button <- ttkbutton(parent, text="remove",
                               command = function() {
                                 .self$remove()
                               })
    tkpack(remove_button, side = "right")
  })
```

有趣的事情发生在子类中。对于数值，我们添加了两个新属性来帮助我们的 get_value 方法：一个用于存储不等式运算符，另一个用于存储用户可以输入的表达式。

```
FilterItemNumeric <- setRefClass("FilterItemNumeric",
contains = "FilterItem",
fields = list(
ineq_variable = "tclVar",
value_variable = "tclVar"
))
```

有了这两个属性，我们的 get_value 方法就变成了拼接表达式然后对其求值的问题。我们在数据框内对其求值，以便 value_variable 可以使用数据框中的变量名。

```
FilterItemNumeric$methods(
get_value = function() {
xpr <- paste(nm, tclvalue(ineq_variable),
tclvalue(value_variable))
eval(parse(text = xpr),
envir = list_ref$DF, parent.frame())
})
```

我们的 GUI 有三个小部件：一个标签、一个用于不等式的组合框，以及一个用于输入值的输入小部件。我们可以简化它，例如使用滑块来滑动可能的值，但使用输入小部件在规范上提供了更多灵活性。我们看到，我们只是将这些小部件打包到传递给方法调用的父级中。

```
FilterItemNumeric$methods(
make_gui = function(parent) {
## standard width for label
label_width <- max(sapply(names(list_ref$DF), nchar))
label <- tklabel(parent, text=nm, width=label_width)
## ineq combo
vals <- c("=", ">", "==", "!=", "<", "<=")
ineq_variable <- tclVar("<")
ineq <- tkcombobox(parent, values = vals,
textvariable = ineq_variable, width = 4)
## entry
value_variable <- tclVar(max(x, na.rm = TRUE))
val <- tkentry(parent, textvariable = value_variable)
##
sapply(list(label, ineq, val), tkpack, side = "left",
padx = 5)
callSuper(parent)
})
```

字符选择类（也用于因子）更为复杂。我们的 get_value 方法基本上是 x %in% cur_vals，其中 cur_vals 是从所有可能值中选择的值。我们可能想在这里使用一组复选框，但当选择超过几个时，这会变得难以管理。我们改为选择表格选择小部件。这会占用垂直屏幕空间。为了避免这种情况，我们使用一个显示当前选定值的按钮，并且可以单击它打开对话框来调整这些值。为了保持这些按钮的一致水平大小，我们在 ellipsize 方法中“ellipsize”按钮的文本。某些图形工具包（但不是 Tk）具有内置的“ellipsize”方法，在使用翻译时控制空间分配时很有用，因为翻译所需的字符数可能差异很大。

对于我们的新子类，我们有四个额外属性：用于选择的树视图、按钮，以及存储可能值和当前选定值的向量。

```
FilterItemCharacter <-
setRefClass("FilterItemCharacter",
           contains = "FilterItem",
           fields = list(
             tr = "tkwm",
             button = "tkwm",
             poss_vals = "character",
             cur_vals = "character"
           ))
```

如前所述，我们的 get_value 方法易于定义：

```
FilterItemCharacter$methods(
  get_value = function() {
    x %in% cur_vals
  }
)
```

主要工作在于下面定义的 select_values_dialog。我们使用以下辅助函数在打开对话框时预设当前选定的值。

```
sel_by_name <- function(tr, nms) {
  all_ind <- as.character(tcl(tr, "children", ""))
  vals <- sapply(all_ind, function(i) {
    as.character(tcl(tr, "item", i, "-values"))
  })
  ind <- names(vals[vals %in% nms])
  sapply(ind, function(i) tcl(tr, "selection", "add", i))
  sapply(setdiff(all_ind, ind),
         function(i) tcl(tr, "selection", "remove", i))
}
```

这里是我们之前提到的便捷方法，通过“ellipsizing”按钮的标签来使按钮大小统一。

5 也可以使用复选框表格，但 tcltk 的 treeview 小部件不直接支持这一点。有胆量的人可以为每一行设置 image 属性，以根据状态显示勾选或未勾选。

```
FilterItemCharacter$methods(ellipsize = function() {
    tmp <- paste(cur_vals, collapse = ", ")
    if((N <- nchar(tmp)) > 50)
        tmp <- sprintf("%s...%s", substr(tmp, 1, 15),
                       substr(tmp, N-11, N))
    sprintf("%s%s", tmp)
})
```

这是用于选择值的主对话框。在这里，通过在单击项目时按住 shift 和 control 键来扩展选择，从而实现多重选择。

```
FilterItemCharacter$methods(
    select_values_dialog = function() {
        window <- tktoplevel()
        fr <- ttkframe(window, padding = c(3,3,12,12))
        tkpack(fr, expand = TRUE, fill = "both")
        tkpack(tklabel(fr,
            text = "Select values by extending selection"))
        ## selection
        m <- matrix(poss_vals)
        colnames(m) <- "Values"
        a <- populate_rectangular_treeview(fr, m)
        tkconfigure(a$str, selectmode = "extended")
        tkconfigure(a$frame, width = 200, height = 300)
        tkpack(a$frame, expand = TRUE, fill = "both")

        sel_by_name(a$str, cur_vals)   # see above

        tkbind(a$str, "<<TreeviewSelect>>", function() {
            ind <- as.character(tcl(a$str, "selection"))
            cur <- sapply(ind, function(i) {
                as.character(tcl(a$str, "item", i, "-values"))
            })
        })
        if(length(cur) == 0)
            cur <- character(0)
        cur_vals <- cur
    })
    ## buttons
    frame_1 <- ttkframe(fr)
    tkpack(frame_1)
    toggle_button <- ttkbutton(frame_1, text="toggle",
        command=function() toggle_sel(a$str))
    set_button <- ttkbutton(frame_1, text = "set",
        command=function() tkdestroy(window))
    sapply(list(toggle_button, set_button), tkpack,
        side = "left", padx = 5)
    ## make modal
```



tkwait.window(window)
tkconfigure(button, text = ellipsis())
))

我们的字符或因子项的主GUI随后包含三个小部件：用于名称和%in%运算符的标签以及一个按钮。

```
FilterItemCharacter$methods(make_gui = function(parent) {
  pass.vals <- sort(unique(as.character(x)))
  cur_vals <- pass_vals
  ## label, ineq, val
  l_width <- max(sapply(names(list_ref$DF), nchar))
  label <- tklabel(parent, text = nm,
                   width = l_width)
  ##
  in_label <- tklabel(parent, text = "%in%")
  ##
  button <- ttkbutton(parent, text = ellipsis(),
                      command = .self$select_values_dialog)
  ##
  sapply(list(label, in_label), tkpack,
         side = "left", padx = 5)
  tkpack(button,
         expand = TRUE, fill = "x", side = "left")
  callSuper(parent)
})
```

将为逻辑变量或日期变量添加子类的工作留给读者作为练习。

## 可编辑的数据表

不存在用于编辑表格数据单元格的原生小部件，不像数据框的 edit 方法所提供的那样。tktable 小部件（http://tktable.sourceforge.net/）为基础 Tk 提供了此类附加功能。我们在此不演示其用法，因为我们坚持使用 Tk 提供的核心函数集。tcltk2 包（tk2edit）为这个 Tcl 包提供了一个接口。gWidgetstcltk 的 gdf 函数基于此。

## 层次数据

指定树状或层次数据与为 tktreeview 小部件指定矩形数据几乎相同。该小部件提供列 #0 来显示此额外结构。如果某个项（根项除外）有子项，则会显示一个用于展开树的触发图标。这还包括任何指定的文本和/或图标。子项以缩进的方式显示，以指示它们相对于根具有的祖先层级。

![](img/b954c997605e3b9e63bd4fa3699aae4a_441_0.png)

图 20.4：使用 ttk.treeview 小部件显示使用 XML 包解析 HTML 文档所返回的层次数据的示例。

要将层次数据插入小部件，使用相同的 `ttktreeview insert` 子命令，只不过不是使用根项 `""` 作为父项，而是使用所需父项对应的项 ID。如果向 insert 子命令指定了选项 `open=TRUE`，则该项的子项将显示；如果为 `FALSE`，用户可以单击触发图标以查看子项。程序员可以使用 `ttktreeview` 项来配置此状态。当父项被打开或关闭时，将发出虚拟事件 `<<TreeviewOpen>>` 和 `<<TreeviewClose>>`。

### 遍历

构建树后，程序员可以使用子命令 `ttktreeview parent item` 获取项的父项 ID；使用 `ttktreeview prev item` 和 `ttktreeview next item` 获取项的直接兄弟项；以及使用 `ttktreeview children item` 返回项的子项。同样，后者在使用 `as.character` 强制转换为字符时，会生成子项 ID 的字符向量。

## 示例 20.6：使用 treeview 小部件显示 XML 文件

本示例展示了如何使用树小部件显示 XML 文档的层次结构。

我们使用 XML 库来解析来自互联网的文档。本示例仅使用了该库中的几个函数：`(htmlTreeParse)`（类似于 `xmlInternalTreeParse`）用于解析文件，`xmlRoot` 用于查找基节点，`xmlName` 用于获取节点名称，`xmlValue` 用于获取关联值，以及 `xmlChildren` 用于返回节点的任何子节点。

```
library(XML)
```

```
file_name <- "http://www.omegahat.org/RXML/shortIntro.html"
doc <- htmlTreeParse(file_name, useInternalNodes = TRUE,
                     error = function (...) {})
root <- xmlRoot(doc)
```

我们的 GUI 很原始，仅添加了一个 treview 实例。

```
treview <- tktreeview(frame, displaycolumns = "#all",
                      columns = 1)
addScrollbars(frame, treview)
```

我们配置列标题并设置最小宽度如下。请记住，树列被指定为 "#0"。

```
tcl(treview, "heading", "#0", text = "Name")
tcl(treview, "column", "#0", minwidth = 20)
tcl(treview, "heading", 1, text = "value")
tcl(treview, "column", 1, minwidth = 20)
```

为了将 XML 文档的树状结构映射到小部件中，我们定义了以下函数以递归方式添加到 treview 实例。仅当节点没有子项时，我们才通过 values 选项向值列添加内容。我们出于方便使用 do.call，以避免构建两个不同的 insert 子命令调用。

```
insertChild <- function(treview, node, parent = "") {
  l <- list(treview, "insert", parent, "end",
            text = xmlName(node))
  children <- xmlChildren(node)
  if(length(children) == 0)    # add in values
    values <- paste(xmlValue(node), sep = ",", collapse = " ")
  l$values <- as.tclObj(values)  # avoid split on spaces
  tree_path <- do.call("tcl", l)
  if(length(children))
    for(i in children) insertChild(treview, i, tree_path)
  tree_path
}
insertChild(treview, root)
```

此时，GUI 将允许我们探索 XML 文件的标记结构。我们继续本示例以展示两个普遍感兴趣的事项，但对于本示例来说它们确实很人为。

拖放 首先，我们展示如何引入拖放来重新排列行。我们首先定义两个全局变量，用于存储正在拖动的行以及一个标志以指示拖放事件是否正在进行。

```
.selected_id <- ""    # globals
.dragging <- FALSE
```

我们为三个事件提供回调：鼠标单击、鼠标移动和鼠标释放。第一个回调在鼠标单击时设置所选行。

```
tkbind(treeview, "<Button-1>", function(w, x, y) {
  .selected_id <<- as.character(tcl(w, "identify", "row", x, y))
})
```

移动回调配置光标以指示拖放事件并设置拖动标志。我们也可以添加代码来高亮显示任何放置区域。

```
tkbind(treeview, "<B1-Motion>", function(w, x, y, X, Y) {
  tkconfigure(w, cursor = "diamond_cross")
  .dragging <<- TRUE
})
```

释放鼠标按钮时，我们检查所在的小部件是否确实是树小部件。如果是，则移动行。我们不能将父项移动为其自身子项的子项，因此将 `tktreeview` 移动子命令包装在 try 中。移动命令将新值作为其被放置的项的第一个子项放置。如果需要不同的操作，则需要修改下面的 "0"。

```
tkbind(treeview, "<ButtonRelease-1>", function(w, x, y, X, Y) {
  if(.dragging && .selected_id != "") {
    w <- tkwinfo("containing", X, Y)
    if(as.character(w) == as.character(treeview)) {
      dropID <- as.character(tcl(w, "identify", "row", x, y))
      try(tkmove(w, .selected_id, dropID, "0"), silent = TRUE)
    }
  }
  .dragging <<- FALSE; .selected_id <<- "" # reset
})
```

### 遍历树

我们最后一个普遍感兴趣的事项是一个函数，它展示了一种遍历 treeview 小部件结构以生成表示数据结构的列表的方法。这的一个潜在用途是允许用户通过拖放重新排列 XML 文档。子命令 `tktreeview children` 在这里很有用，因为它用于识别层次结构。当有子项时，会进行递归调用。

```
tree_to_list <- function(treeview) {
  l <- list()
  walk_tree <- function(child, l) {
    l$name <- tclvalue(tcl(treeview,"item", child, "-text"))
    l$value <- as.character(tcl(treeview,"item", child,
                                "-values"))
    children <- as.character(tcl(treeview, "children", child))
    if(length(children)) {
      l$children <- list()
      for(i in children)
        l$children[[i]] <- walk_tree(i, list()) # recurse
    }
    return(l)
  }
  walk_tree("", l)
}
```

### 20.5 画布小部件

画布小部件提供一个用于显示线条、形状、图像和小部件的区域。画布小部件相当复杂，我们仅描述其可能性的一个子集。有关如何使用它为 R 提供有用 GUI 的出色示例，请参见 Waddell 和 Oldford 的 RnavGraph 包。

如其手册页所述，画布小部件实现了结构化图形，显示任意数量的各种类型的项或对象。存在用于创建、移动和删除这些对象的方法，使画布小部件成为创建交互式 GUI 的基础。该小部件的构造函数 tkcanvas 是一个不可主题化的小部件，具有许多参数，包括这些标准参数：width、height、background、xscrollcommand 和 yscrollcommand。

### create 命令

子命令 tkcanvas create type [options] 用于向画布添加新项。选项因项类型而异。我们可以添加的基本形状类型有 "line"、"arc"、"polygon"、"rectangle" 和 "oval"。它们的选项使用 x 和 y 坐标指定大小。其他选项允许我们指定颜色等。完整列表在画布手册页中介绍，我们将读者引向该手册页，因为描述很长。在示例中，我们展示了如何使用 "line" 类型显示图形，以及如何使用 "oval" 类型向画布添加一个点。此外，我们可以通过 "text" 类型添加文本项。第一个选项是 x 和 y 坐标，text 选项指定文本。其他标准文本选项也是可能的（例如，font、justify、anchor）。

类型也可以是图像对象或小部件（窗口对象）。图像通过指定 x 和 y 位置、可能的锚位置、"image" 选项的值，以及可选地用于状态依赖显示的 "activeimage" 和 "disabledimage" 值来添加。"state" 选项用于指定当前状态。窗口对象在定位方面以类似方式添加，并附带用于



"width" 和 "height"。窗口本身是通过 "window" 选项添加的。示例展示了如何添加一个框架小部件。

## 项目和标签

tkcanvas.create 函数返回一个项目 ID。这可以用于在后续阶段引用该项目。可选地，标签可用于将项目分组到常见组中。创建项目时，"tags" 选项可与 tkcreate 一起使用，或可使用 tkcanvas addtag 子命令。调用 tkaddtag(canvas, tagName, "withtag", item) 会将标签 "tagName" 添加到由 tkcreate 返回的项目中。（"withtag" 是几种搜索规范之一。）同样，如果通过鼠标单击添加标签，则可使用调用 tkaddtag(w, tagName, "closest", x, y)，其中 w、x 和 y 来自百分比替换。标签可通过 tkcanvas dtag tag 子命令删除。

可以通过标签或项目 ID 对项目调用多个子命令。例如，tkcanvas itemcget 和 tkcanvas itemconfigure 子命令允许我们获取和设置给定项目的选项。tkcanvas delete tag_or_ID 子命令可用于删除项目。项目可以移动和缩放，但不能旋转。tkcanvas move tag_or_ID x y 子命令实现增量移动（其中 x 和 y 指定以像素为单位的水平和垂直偏移量）。子命令 tkcanvas tag_or_ID [coordinates] 允许我们重新指定项目的坐标。tkcanvas scale 命令用于重新缩放项目。除窗口对象外，项目可以通过 tkcanvas raise item_or_ID 子命令提升到其他项目之上。

## 绑定

通常，可以通过 tkbind 为画布整体指定绑定。然而，绑定也可以通过子命令 tkcanvas bind tag_or_ID event function（或使用 tkitembind）设置在特定项目上。这允许将绑定放置在共享标签名称的项目上，而无需对所有项目进行绑定。仅鼠标、键盘或虚拟事件可以具有此类绑定。

## 示例 20.7：使用画布创建可滚动框架

本示例展示了如何使用画布小部件创建一个盒子容器，当添加的项目超过显示区域所能容纳的数量时，该容器会滚动。基本思路是使用 tkcanvas create window 子命令将配备滚动条的框架添加到画布中。

<Configure> 事件有两个绑定。第一个更新画布小部件的滚动区域以包含整个画布，画布会随着向框架中添加项目而增长。第二个绑定确保当画布小部件调整大小时子窗口具有适当的宽度。高度不进行调整，因为这是由滚动控制的。

6 本示例修改自 http://mail.python.org/pipermail/python-list/1999-June/005180.html 中的一个示例。

```
scrollable_frame <- function(parent, width=300, height=300) {
  canvas_widget <-
    tkcanvas(parent,
             borderwidth = 0, highlightthickness = 0,
             width = width, height = height)
  addScrollbars(parent, canvas_widget)
  #
  frame <- ttkframe(canvas_widget, padding = c(0,0,0,0))
  frame_id <- tkcreate(canvas_widget, "window", 0, 0,
                       anchor = "nw", window = frame)
  tkitemconfigure(canvas_widget, frame_id, width = width)
  ## update scroll region
  tkbind(frame, "<Configure>", function() {
    bbox <- tcl(canvas_widget, "bbox", "all")
    tcl(canvas_widget, "config", scrollregion = bbox)
  })
  ## adjust "window" width when canvas is resized.
  tkbind(canvas_widget, "<Configure>", function(W) {
    width <- as.numeric(tkwinfo("width", W))
    frame_width <- as.numeric(tkwinfo("width", frame))
    if(frame_width != width)
      tkitemconfigure(canvas_widget, frame_id, width = width)
  })
  return(frame)
}
```

要使用此功能，我们按如下方式创建一个简单的 GUI：

```
window <- tktoplevel()
tkwm.title(window, "Scrollable frame example")
frame <- ttkframe(window)
tkpack(frame, expand = TRUE, fill = "both")
scroll_frame <- scrollable_frame(frame, 300, 300)
```

要显示可用字体集合，需要一个小部件或容器，可能显示数百个相似的值。可滚动框架很好地服务于此目的（参见图 17.3）。以下展示了如何向框架添加一个标签，其字体与标签文本相同。可用字体由 tkfont.families 返回。

```
# font_families <- as.character(tkfont.families())
## skip odd named ones
font_families <- font_families[grep("^[[:alpha:]]",
                                    font_families)]
for(i in seq_along(font_families)) {
  font_name <- sprintf(":font::%s", i)
  try(tkfont.create(font_name, family = font_families[i],
                    size = 14),
      silent = TRUE)
  l <- tklabel(scroll_frame, text = font_families[i],
               font = font_name)
  tkpack(l, side = "top", anchor = "w")
}
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_447_0.png)

图 20.5：使用 tkgrid 组织的显示中嵌入迷你图的示例。使用 tkcanvas 小部件显示图形。

## 示例 20.8：使用画布对象显示迷你图

Edward Tufte 在其著作《优美的证据》[11]中，主张使用迷你图——小型、强烈、简单的数据词——在有限的可视空间中展示大量数据。本示例展示了如何使用 tkcanvas 对象通过线条对象显示迷你图。7 本示例还使用 tkgrid 以表格形式布局信息。我们本可以花更多时间对数值进行格式化并提取数据下载，但将此类改进留作练习。

```
ml <- function(label) { # save some typing
  if (is.numeric(label))
    label <- sprintf("%.2f", label)
  tklabel(frame, text = label, justify = "right")
}
```

此函数只是缩短了我们对 tklabel 的调用。我们使用全局框架（一个 tkframe）作为父级。

我们首先制作表格标题以及顶部分隔线。

```
tkgrid(ml(""), ml("2000-01-01"), ml("-- until --"),
       ml("today"), ml("low"), ml("high"))
tkgrid(ttkseparator(frame), row = 1, columnspan = 5,
       sticky = "we")
```

此函数向表格添加一个迷你图。这里的迷你图只是一个线条项目，但需要进行一些工作，以将值缩放以适应分配的空间。7 sparkTable 包为文档和网页创建迷你图。

[11] Edward R. Tufte. 《优美的证据》. Graphics Press, 2006.

本示例使用股票市场值，因为我们可以方便地使用 tseries 包中的 get.hist.quote 函数来获取有趣的数据。

```
add_sparkline <- function(label, symbol = "MSFT") {
  width <- 100; height = 15    # fix width, height
  y <- get.hist.quote(instrument=symbol, start = "2000-01-01",
                      quote = "C", provider = "yahoo",
                      retclass = "zoo")$Close
  min <- min(y); max <- max(y)
  ##
  start <- y[1]; end <- tail(y,n = 1)
  rng <- range(y)
  ##
  spark_line_canvas <- tkcanvas(frame,
                                width=width, height = height)
  x <- 0:(length(y)-1) * width/length(y)
  if(diff(rng) != 0) {
    y1 <- (y - rng[1])/diff(rng) * height
    y1 <- height - y1 # adjust to canvas coordinates
  } else {
    y1 <- height/2 + 0 * y
  }
  ## make line with: pathName create line x1 y1... xn yn
  l <- list(spark_line_canvas, "create","line")
  apply(seq_along(x), function(i) {
    l[[2*i + 2]] <- c(x[i])
    l[[2*i + 3]] <- c(y1[i])
  })
  do.call("tcl", l)
  tkgrid(ml(label),ml(start), spark_line_canvas,
         ml(end), ml(min), ml(max), pady = 2, sticky = "e")
}
```

然后我们可以按如下方式向表格添加一些行：

```
add_sparkline("Microsoft", "MSFT")
add_sparkline("General Electric", "GE")
add_sparkline("Starbucks", "SBUX")
```

## 示例 20.9：捕获鼠标移动

本示例是随 tcltk 包附带的 tkcanvas.R 演示的精简版。该示例显示带有回归线的散点图。用户可以移动点并查看这对散点图的影响。这里我们专注于在画布小部件上移动对象。我们假设在变量 canvas 中有这样一个小部件。




以下代码使用椭圆对象向画布添加一个点。我们将"point"标签添加到此项，以便后续使用。显然，此代码可以修改以添加更多点。

```
x <- 200; y <- 150; r <- 6
item <- tkcreate(canvas, "oval", x - r, y - r, x + r, y + r,
                 width = 1, outline = "black",
                 fill = "blue")
tkaddtag(canvas, "point", "withtag", item)
```

为了向用户指示某点处于活动状态（某种意义上），当鼠标悬停在点上时，以下代码会更改点的填充颜色。我们使用tkbind添加此绑定，使其仅应用于所有点项。

```
tkbind(canvas, "point", "<Any-Enter>", function()
  tkitemconfigure(canvas, "current", fill = "red"))
tkbind(canvas, "point", "<Any-Leave>", function()
  tkitemconfigure(canvas, "current", fill = "blue"))
```

移动对象需要两个关键绑定。首先，当鼠标单击点时，我们会为被选中的点项添加标签，并更新当前选中点的最后位置。

```
last_pos <- numeric(2)    # global to track position
tag_selected <- function(W, x, y) {
  tkaddtag(W, "selected", "withtag", "current")
  tkitemraise(W, "current")
  last_pos <<- as.numeric(c(x, y))
}
tkbind(canvas, "point", "<Button-1>", tag_selected)
```

当鼠标移动时，我们使用tkmove使当前选中的点也随之移动。由于tkmove按差值参数化，我们跟踪记录的最后位置与当前位置之间的差值。

```
move_selected <- function(W, x, y) {
  pos <- as.numeric(c(x,y))
  tkmove(W, "selected", pos[1] - last_pos[1],
         pos[2] - last_pos[2])
  last_pos <<- pos
}
tkbind(canvas, "<B1-Motion>", move_selected)
```

还会为<ButtonRelease-1>事件添加进一步绑定，以便在释放点后执行某些操作。在原始示例中，会删除旧的回归线并绘制新线。此处我们仅删除"selected"标签。

```
tkbind(canvas, "<ButtonRelease-1>",
       function(W) tkdtag(W, "selected"))
```

## 概念索引

- GUI概念
- 剪贴板, 200, 413
- 数据帧模型, 165, 293
- 对话框, 5, 263
- 拖放, 99, 162, 288, 365
- 事件处理程序, 1, 30, 235, 360, 361
- 事件循环, 113
- 硬件事件, 236
- 键盘快捷键, 337
- 按键事件, 57, 132
- 模态对话框, 2, 32, 124, 265, 389
- 属性, 234
- 选择, 300
- 信号, 1, 235, 361
- 标准图标, 54, 138, 264
- 文本标记, 141
- 文本选择, 330
- 顶级窗口, 5, 39, 115, 369
- 验证, 3, 57, 144, 282, 398
- 小部件层次结构, 19, 28, 117, 357
- GUI布局
- 对齐, 375
- 盒布局, 21, 42, 119, 254, 373
- 网格布局, 22, 46, 133, 255, 380
- 调整大小, 3, 21
- 空间分配, 43, 118, 252, 375, 380
- 间距, 255, 374
- 弹簧, 376
- 弹簧, 21, 44, 140, 255
- 拉伸, 254
- 支撑, 44, 160, 255
- 顶级窗口大小, 115
- 编程概念
- 类结构, 35, 104, 232, 349
- 命令模式, 218
- 封装, 109, 218
- 枚举, 112, 237
- 字符串求值, 57, 60, 98, 202, 417, 433
- 事件处理程序, 363
- 垃圾回收, 118, 295
- 接口, 105, 293
- 迭代, 60
- 迭代器, 169, 320
- 方法分派, 35, 108
- 模型-视图-控制器, 165, 293
- 观察者模式, 77
- 重载, 233
- 属性, 109
- R的面向对象表示法, 108, 229
- 引用, 107, 169
- 反射, 105, 232, 373
- 子类, 221, 237
- 任务回调, 242, 408
- 模板模式, 80
- 计时器, 243, 364
- 变量作用域, 3, 107, 231
- 窗口管理器事件, 363

## 类和方法索引

- 添加
  - 锚点, 47
  - 标签, 48
- add3rdMousePopupmenu, 89
- 容器, 19
- 枚举, 112
- 事件处理程序, 2
- gaction, 52, 86
  - action, 86
  - enabled<-, 86
  - handler, 86
  - icon, 86
  - key.accel, 86
  - label, 86
  - parent, 86
  - value<-, 86
  - tooltip, 86
- galert, 34
- gbasicdialog, 34, 41
  - dispose, 41
  - do.buttons, 41
  - title, 41
- gbutton, 51, 52
  - action, 51, 86
  - addHandlerClicked, 51
  - handler, 51
  - value<-, 51
  - svalue<-, 52
  - svalue, 52
  - text, 51
- gcalendar, 52, 68
  - coerce.with, 69
  - format, 69
  - svalue, 69
  - text, 69
- gcheckbox, 52
  - [, 62
  - checked, 61
  - svalue<-, 62
  - svalue, 62
  - text, 61
  - use.togglebutton, 61
- gcheckboxgroup, 52, 63
  - [, 64
  - checked, 63
  - horizontal, 63
  - items, 63
  - length, 64
  - svalue<-, 63
  - svalue, 63
- gclass
  - .private, 223
  - .protected, 223
  - .public, 223
- gcombobox, 52, 64
  - [, 65
  - addHandlerClicked, 65
  - addHandlerKeystroke, 65
  - coerce.with, 64
  - editable, 64
  - items, 64
  - length, 65
  - svalue<-, 65
  - svalue, 65
- gcommandline, 91, 100
  - svalue<-, 100
- gconfirm, 34, 35
- gdf, 52, 91, 96
  - [<-, 97
  - [, 97
  - addHandlerChanged, 97
  - addHandlerClicked, 97
  - addHandlerColumnClicked, 97
  - addHandlerColumnDoubleclick, 97
  - addHandlerColumnRightclick, 97
  - addHandlerDoubleclick, 97
  - dnames<-, 97
  - dnames, 97
  - items, 96
  - length, 97
  - names<-, 97
  - names, 97
  - svalue<-, 97
  - svalue, 97
- gdfedit, 70, 96
- gdfnotebook, 91, 97
- gdroplist, 64
- gedit, 52, 56, 57
  - [<-, 57
  - addHandlerKeystroke, 57
  - coerce.with, 56
  - initial.msg, 56
  - svalue<-, 56
  - svalue, 56
  - text, 56
  - visible, 57
  - width, 56
- gexpandgroup, 41
  - visible<-, 46
- gfile, 34, 68
  - filter, 68
- gfilebrowse, 52, 68
- gformlayout, 91
- gframe, 41, 45
  - names<-, 45
  - pos, 45
  - text, 45
- ggenericwidget, 91
- graphics, 52, 91, 94
  - addHandlerChanged, 91, 96
  - addHandlerClicked, 91
  - dpi, 91
  - height, 91
  - ps, 91
  - visible<-, 91
  - width, 91
- ggraphicsnotebook, 91
- ggroup, 41, 42
  - addSpace, 44
  - addSpring, 44, 94
  - add, 43, 44
  - delete, 44
  - horizontal, 42
  - size<-, 45
  - spacing, 44
  - svalue, 44
  - use.scrollwindow, 45
- ghelp, 99
  - add, 99
  - dispose, 100
- ghelpbrowser, 100
- html, 52, 53
- gimage, 52, 54, 56
  - dirname, 54
  - filename, 54
  - size, 54
  - svalue<-, 54
- ginput, 34, 35
- glabel, 52, 53
  - editable, 53
  - font<-, 53
  - markup, 53
  - svalue<-, 53
  - svalue, 53
  - text, 53
- glayout, 41, 46, 59
  - homogeneous, 47
  - spacing, 47
- gmenu
  - action, 89
  - add, 88
  - menulist, 89
  - svalue<-, 88
  - svalue, 88
- gmenubar, 52
- gmessage, 34
  - icon, 34
  - message, 34
  - parent, 34
  - title, 34
- gnotebook, 41, 48
  - add, 48
  - closebuttons, 48
  - dispose, 48
  - dontCloseThese, 48
  - length, 49
  - names, 49
  - svalue<-, 48
  - svalue, 48
  - tab.pos, 48
- GObject
  - [, 118
  - $, 108
  - getChildren, 118
  - getPropInfo, 109
  - get, 109
  - set, 109
- gnpeditgroup, 41, 47
  - horizontal, 47
  - svalue<-, 48
- gParamSpec
  - s.type, 223
  - type, 223
- gradio, 52, 62, 64
  - [<-, 63
  - horizontal, 62
  - items, 62
  - selected, 62
  - svalue<-, 63
  - svalue, 63
- gseparator, 46, 52
- gSignalConnect
  - after, 111
  - data, 111
  - f, 110
  - obj, 110
  - signal, 110
  - user.data.first, 111
- gslider, 52, 67, 68
  - [<-, 67
  - by, 67
  - from, 67
  - horizontal, 67
  - svalue, 67
  - to, 67
  - value, 67
- gspinbutton, 52, 68
  - digits, 68
- gstatusbar, 52, 53
  - svalue<-, 54
  - text, 54
- gsvg, 52, 56
- gtable, 52, 63, 70, 94
  - [<-, 71
  - [, 71
  - add3rdMousePopupMenu, 72
  - addHandlerClick, 72
  - addHandlerDoubleclick, 72
  - addHandlerRightclick, 72
  - chosenol, 71
  - dim, 72
  - filter.FUN, 74, 76
  - filter.column, 74
  - filter.labels, 75
  - font.attr, 58
  - icon.FUN, 71
  - items, 71
  - length, 72
  - multiple, 71
  - names<-, 72
  - names, 72
  - svalue, 71
  - visible<-, 75, 94
- gtk, 52, 56, 58
  - addHandlerKeystroke, 59
  - dispose, 58
  - font<-, 58
  - insert, 58
  - svalue<-, 58
  - svalue, 58
  - text, 58
- GTK枚举
  - GdkDragAction, 163
  - GtkAssistantPageType, 151
  - GtkPositionType, 129, 149
  - GtkResponseType, 125
  - GtkToolbarStyle, 211
  - GtkWindowPosition, 117
  - GtkWindowType, 112
- gtkAction, 205
  - label, 205
  - name, 205
  - stock_id, 205
  - tooltip, 205
- GtkActivatable
  - setRelatedAction, 206
- GtkAssistant
  - appendPage, 151
  - insertPage, 151
  - prependPage, 151
  - setForwardPageFunc, 153
  - setPageComplete, 151
  - setPageType, 151
- GtkBox
  - packEnd, 120, 139
  - packStart, 120-122, 134
  - reorderChild, 123
- gtkBoxPackStart
  - expand, 121, 122, 134, 254
  - fill, 120-122, 134
  - homogeneous, 121, 122
  - padding, 122
- GtkBuilder
  - connectsSignals, 114
  - getObject, 114
- gtkButton, 137, 138, 143
  - label, 138
  - stock_id, 138
- gtkButtonNewWithMnemonic, 138
- gtkCellRendererToggle, 184
- gtkColorButton, 212
- GtkComboBox
  - active, 147
  - getActiveIter, 190
  - getActiveText, 147
  - getActive, 190
  - getModel, 190
  - setActiveIter, 190
  - setActive, 190
  - setModel, 190
  - setWrapWidth, 148
- gtkComboBox, 190
- gtkComboBoxEntry, 191
- gtkComboBoxNewText, 147
- GtkContainer
  - add, 116, 210
  - getChildren, 118
  - remove, 208
- GtkDialog
  - run, 124, 126
- gtkDialog, 125
- gtkDialogNewWithButtons, 125
- gtkDragDestSet
  - flags, 164
- gtkDragSourceSet
  - actions, 163
  - start_button_mask, 163
- GtkEditable
  - deleteText, 144
  - insertText, 144
- GtkEntry
  - getText, 143
  - setCompletion, 193
  - setMaxLength, 144
  - setText, 143




### GtkEntry
- max, 144

### GtkEntryCompletion
- setMatchFunc, 193
- setModel, 193
- GtkEntryCompletion, 193

### GtkExpander
- getExpanded, 128
- setExpanded, 128

### GtkFileChooser
- getFilenames, 127
- getFilename, 127
- setFilenames, 127
- setFolder, 127
- GtkFileFilter, 127

### GtkFrame
- setLabelAlign, 128
- GtkFrame, 128

### GtkHBox
- homogeneous, 120
- spacing, 122

### GtkHPaned
- GtkHPaned, 132

### GtkHScale
- GtkHScale, 149, 150

### GtkImage
- setFromFile, 142
- GtkImage, 142, 143
- size, 106
- stock, 106

### GtkLabel
- getLabel, 140
- getText, 140
- setEllipsize, 141
- setLabel, 140
- setLineWrap, 141
- setMarkup, 141
- setMnemonicWidget, 141
- setText, 140
- setWidthChars, 141
- GtkLabel, 140

### GtkListStore
- getValue, 189

### GtkMenuShell
- append, 208
- insert, 208
- prepend, 208

### GtkMessageDialog
- buttons, 124
- flags, 124
- type, 124
- GtkMessageDialog, 124

### GtkNotebook
- insertPageWithCloseButton, 130
- nextPage, 129
- pageNum, 129
- page, 129
- prevPage, 129
- removePage, 129
- reorderChild, 129
- setTabReorderable, 129
- tab-pos, 129
- GtkNotebook, 128

### GtkPaned
- add1, 132
- add2, 132
- getChild1, 133
- getChild2, 133
- pack1, 133
- pack2, 133
- setPosition, 133

### GtkRadioButton
- getGroup, 147
- GtkRadioButtonNewWithLabelFromWidget, 147

### GtkScale
- format_value, 221
- max, 149
- min, 149
- step, 149

### GtkScrolledWindow
- addWithViewport, 131
- setPolicy, 132

### GtkSpinButton
- GtkSpinButton, 149
- climb_rate, 149
- digits, 149
- max, 149
- min, 149

| | |
|---|---|
| step, 149 | forwardWordEnd, 198 |
| GtkStatusbar | getChar, 197 |
| pop, 213 | getText, 197 |
| push, 213 | insideWord, 198 |
| GtkStatusbar, 213 | GtkTextView |
| GtkTable | addChildAtAnchor, 200 |
| attach, 134 | cursor.visible, 195 |
| GtkTableAttach | editable, 195 |
| bottom.attach, 134 | getBuffer, 194 |
| left.attach, 134 | setBuffer, 194 |
| right.attach, 134 | setWrapMode, 195 |
| top.attach, 134 | GtkTextView, 194 |
| GtkTextBuffer | GtkToolbar |
| copyClipboard, 200 | insert, 210 |
| createChildAnchor, 200 | GtkTreeModel |
| createTag, 199 | getIterFromString, 170 |
| cutClipboard, 200 | getIter, 170 |
| delete, 198 | getPath, 170 |
| getBounds, 196 | get, 170 |
| getEndIter, 196 | iterChildren, 189 |
| getIterAtLineOffset, 197 | iterParent, 189 |
| getIterAtLine, 197 | GtkTreeModelFilter |
| getModified, 196 | setVisibleColumn, 174 |
| getSelectionBounds, 197 | GtkTreeModelFilter |
| getStartIter, 196 | setVisibleFunc, 174 |
| getText, 200 | GtkTreePath |
| insertAtCursor, 195 | getIndices, 169 |
| insertPixbuf, 200 | toString, 169 |
| insert, 198 | GtkTreePathNewFromIndices, 169 |
| pasteClipboard, 200 | GtkTreePathNewFromString, 169 |
| selectRange, 200 | GtkTreeSelection |
| setModified, 196 | getSelectedRows, 171 |
| setText, 195 | getSelected, 171 |
| GtkTextBufferCreateMark | setMode, 171 |
| left.gravity, 199 | GtkTreeSortable |
| GtkTextFilter | setSortFunc, 173 |
| backwardChar, 198 | GtkTreeStore |
| backwardSentenceStart, 198 | append, 188 |
| backwardWordStart, 198 | clear, 189 |
| backwardChars, 198 | insertAfter, 188 |
| forwardChars, 198 | insertBefore, 188 |
| forwardChar, 198 | insert, 188 |
| forwardSentenceEnd, 198 | iterNext, 170 |

### GtkTreeStore
- moveAfter, 189
- moveBefore, 189
- remove, 189
- reorder, 189
- setValue, 188, 189
- set, 189
- swap, 189
- GtkTreeStore, 188

### GtkTreeView
- getColumns
- getColumns, 168
- getIterAtLocation, 197
- getModel, 167
- getSelection, 171
- insertColumnWithAttributes, 167, 168
- insertColumn, 168
- moveColumnAfter, 168
- removeColumn, 168
- setCursor, 177
- setModel, 167
- setSearchEntry, 169
- GtkTreeView, 167

### GtkTreeViewColumn
- setCellDataFunc, 187
- setVisible, 168

### GtkUIManager
- getWidget, 217

### GtkVPaned
- GtkVPaned, 132

### GtkVScale
- GtkVScale, 149

### GtkWidget
- destroy, 108, 116
- getChild, 118
- getParent, 108
- grabDefault, 139
- hideAll, 115
- hide, 108, 115, 118
- modifyFg, 109
- modifyFont, 196
- remove, 118
- reparent, 118
- setNoShowAll, 214
- setSizeRequest, 115, 119
- setTooltipText, 179
- showAll, 115, 214
- show, 108, 115

### GtkWindow
- getTitle, 109, 115
- setDefaultSize, 115
- setTitle, 109
- setTransientFor, 117
- GtkWindow, 115
- height, 115
- setTitle, 115
- width, 115

### gtoolbar
- gtoolbar, 52, 87
- style, 88

### gttooltip
- gttooltip, 52

### gtree
- gtree, 52, 83
- [, 84
- addHandlerDoubleclick, 84
- col.types, 84
- hasOffspring, 83
- icon.FUN, 84
- multiple, 84
- offspring.data, 83
- offspring, 83
- svalue, 84
- update, 84

### guiWidget
- $, 30
- size<-, 56

### gvarbrowser
- gvarbrowser, 76, 91
- action, 97
- handler, 97
- update, 98

### gWidgets
- enabled<-, 52

### gwindow
- gwindow, 39, 41, 82, 87
- addHandlerUnrealize, 40
- dispose, 40
- handler, 40
- height, 39
- parent, 39
- size, 39
- title, 39
- visible<-, 39
- visible, 39
- width, 39

### insert
- font.attr, 59
- where, 58

### 接口
- interface, 105

### 布局管理器
- layout manager, 19

### 观察者模式
- observer pattern, 77

### pack
- propagate, 377

### Pango
- Pango, 141

### pasteClipboard
- default.editable, 200
- override.location, 200

### 百分替换
- percent substitution, 364

### 属性
- properties, 234

### QAbstractButton
- checked, 277

### QAbstractItemModel
- setData, 300, 306
- sort, 304
- supportedDragActions, 312
- supportedDropActions, 312

### QAbstractItemView
- dragEnabled, 312
- model, 295
- selectionMode, 319

### QAbstractScrollArea
- setCornerWidget, 261

### QAbstractSlider
- pageStep, 279
- value, 280

### QBoxLayout
- addWidget, 254
- direction, 254

### QButtonGroup
- buttons, 276
- checkedButton, 277
- exclusive, 275
- removeButton, 276

### QCheckBox
- checkState, 274
- checked, 274
- tristate, 274

### QComboBox
- addItems, 278
- currentIndex, 278
- currentText, 278
- editable, 279

### qconnect
- qconnect, 235

### user.data
- user.data, 236

### qdataFrame
- qdataFrame, 294

### QDataWidgetMapper
- addMapping, 326

### QDialog
- exec, 265

### QDialogButtonBox
- addButton, 268

### QDockWidget
- floating, 342

### QDrag
- exec, 289
- setPixmap, 289

### QFileDialog
- selectedFiles, 272

### QFont
- setBold, 245
- setFamily, 245
- setStrikeout, 245
- setUnderline, 245

### QFontDatabase
- families, 245
- pointSizes, 245
- styles, 245

### QFormLayout
- addRow, 251
- itemAt, 258
- setSpacing, 258

### QGridLayout
- columnCount, 257
- itemAtPosition, 257
- rowCount, 257
- setColumnMinimumWidth, 257
- setColumnStretch, 257
- setHorizontalSpacing, 257
- setVerticalSpacing, 257

### QGroupBox
- alignment, 258
- checkable, 258
- title, 258

### QHeaderView
- defaultAlignment, 294
- defaultSectionSize, 297
- resizeMode, 297
- setSectionSize, 297
- setMovable, 294
- setResizeMode, 297

### QItemSelection
- select, 303

### QItemSelectionModel
- select, 302

### QLabel
- alignment, 272
- indent, 272
- margin, 272
- textFormat, 272
- text, 272, 326
- wordWrap, 272

### QLayout
- addLayout, 251
- addWidget, 229, 251, 254
- itemAt, 251
- removeItem, 252, 257
- removeWidget, 252, 257
- setAlignment, 253
- spacing, 257

### QLayoutItem
- widget, 257

### QLineEdit
- dragEnabled, 281
- echoMode, 281
- maxLength, 282
- text, 281

### QListWidget
- addItems, 318
- addItem, 319
- clear, 319
- insertItem, 319
- item, 319
- selectedItems, 319
- takeItem, 319

### QListWidgetItem
- checkedState, 320

### QMenu
- addAction, 338, 339
- addMenu, 338, 339
- addSeparator, 338

### QMessageBox
- detailedText, 264
- informativeText, 264
- setWindowModality, 265

### QMetaObject
- connectSlotsByName, 248

### qmethods
- qmethods, 233

### QModelIndex
- row, 303

### QObject
- blockSignals, 236
- disconnect, 236

### qsetClass
- constructor, 238

### qsetMethod
- access, 239

### qsetMethodProperty
- notify, 241, 242
- read, 240
- type, 240
- write, 240

### qsetSignal
- access, 239

### QSlider
- value, 280

### QSortFilterProxyModel
- lessThan, 304

### QSplitter
- addWidget, 262
- setOrientation, 262
- setSizes, 262

### QStandardItemModel
- setHorizontalHeaderNames, 308

### QStatusBar
- clearMessage, 341

### QStringListModel
- stringList, 298

### Qt 枚举
- Alignment, 237
- CustomContextMenu, 339
- Policy, 237

### QAbstractItemView::EditTrigger
- QAbstractItemView::EditTrigger, 312

### QAbstractItemView::SelectionMode
- QAbstractItemView::SelectionMode, 300

### QDialogButtonBox::ButtonRole
- QDialogButtonBox::ButtonRole, 268

### QDialogButtonBox::StandardButton
- QDialogButtonBox::StandardButton, 268

### QInputDialog::InputDialogOption
- QInputDialog::InputDialogOption, 267

### QItemSelectionModel::SelectionFlags
- QItemSelectionModel::SelectionFlags, 302

### QKeySequence::StandardKey
- QKeySequence::StandardKey, 337

### QMessageBox::Icon
- QMessageBox::Icon, 264

### QMessageBox::StandardButton
- QMessageBox::StandardButton, 264

### QPalette::ColorRole
- QPalette::ColorRole, 245

### QSizePolicy
- QSizePolicy, 253

### QStyle::StandardPixmap
- QStyle::StandardPixmap, 273

### QTextCursor::MoveMode
- QTextCursor::MoveMode, 331

### QTextCursor::MoveOperation
- QTextCursor::MoveOperation, 330

### QTextDocument::FindFlag
- QTextDocument::FindFlag, 333

### QTextEdit::LineWrapMode
- QTextEdit::LineWrapMode, 331

### Qt::AlignmentFlag
- Qt::AlignmentFlag, 307

### Qt::Alignment
- Qt::Alignment, 332

### Qt::CheckState
- Qt::CheckState, 274, 307

### Qt::ItemDataRole
- Qt::ItemDataRole, 305

### Qt::DisplayRole
- Qt::DisplayRole, 305

### QTableView
- setColumnHidden, 304
- setRowHidden, 304
- showGrid, 295
- wordWrap, 297

### QTabWidget
- addTab, 259
- currentIndex, 259
- tabPosition, 259

### QTextCursor
- movePosition, 331
- selectedText, 330
- setPosition, 330

### QTextEdit
- append, 329
- createStandardContextMenu, 333
- find, 332, 333
- lineWrapColumnOrWidth, 332
- lineWrapMode, 331
- setAlignment, 332
- setCurrentFont, 332
- setDocument, 329
- setFontFamily, 332
- setFontWeight, 332
- setHTML, 329
- setPlainText, 329
- setTextCursor, 330
- toHtml, 329
- toPlainText, 329
- undo, 329

### QToolBar
- addAction, 340
- addSeparator, 340
- addWidget, 340
- orientation, 341

### QUiLoader
- load, 247

### QValidator
- validate, 230, 231

### QWebPluginFactory
- create, 287
- plugins, 287




## QWebView
- history, 286
- setUrl, 259

## QWidget
- acceptDrops, 290
- contextMenuEvent, 339
- dragEnterEvent, 290
- dragLeaveEvent, 290
- enabled, 244
- focusPolicy, 244
- focus, 244
- font, 245
- hide, 243
- mouseEventHandler, 289
- palette, 245
- raise, 244
- resize, 244
- setFocus, 244
- setParent, 252
- show, 230, 243, 244
- sizeHint, 252
- sizePolicy, 252
- size, 244
- statusTip, 244
- styleSheet, 245
- toolTip, 244
- visible, 243
- whatsthis, 244
- windowTitle, 232

## QWizard
- exec, 270

## R Package
- Cairo, 221
- EBImage, 61, 62
- GNOME, 221
- GObject, 104, 105, 221, 224
- GStreamer, 221
- GTK+ 2.0, 103
- Glade, 114
- JGR, 16, 17
- MASS, 75, 275
- ProgGUIinRv, xv, 65, 148, 157, 180, 218, 383
- QtDesigner, 247
- QtScript, 240
- Rgtk2Extras, 70, 96, 100, 177
- Rgtk2, xiv, xv, 25, 26, 35-37, 43, 45, 100, 103, 104, 106, 108-110, 112-114, 142, 156-158, 221, 228, 229, 233, 235, 303, 365
- Rgtk, 103
- RKWard, xiv
- Rcmdr, xv, 16, 345, 346
- RnavGraph, 440
- Sweave, 414
- XFCE, 221
- XML, 437
- biocp, xiv
- cairoDevice, 91, 127, 131, 142, 156, 157, 180, 288
- cranvas, 228
- digest, 241
- evaluate, 57, 58, 202
- exploreRase, xiv
- fgui, xiv, 100
- gWidgets, 44, 64, 70, 91
- gWidgetsRGtk2, 35, 43, 44, 54, 56, 67, 70, 88, 91, 96
- gWidgetstcltk, 25
- gWidgetsWWW, 26
- gWidgetstcltk, 36, 39, 44, 54, 56, 70, 92, 96, 436
- gWidgetstcltk, 44
- gWidgets, xiv, 25-37, 41, 43, 51-54, 56, 59, 61, 70, 86, 87, 91, 93, 96, 98-100, 241, 382
- ggplot2, 273, 427
- grid, 55, 180, 273
- helpr, 99, 179
- iWidgets, 25
- lattice, 228
- latticist, xiv
- limmaGUI, xiv
- manipulate, 157, 158, 160
- methods, 3
- mosaicManip, xiv
- mosaic, 228
- objectProperties, 77-79
- objectSignals, 77, 78
- party, 84, 86
- playwith, xiv
- qtbase, xiv, xv, 25, 26, 36, 37, 45, 223, 228-231, 237, 244, 245, 261, 293, 296, 298, 365
- qtpaint, 228
- qtutils, 91, 228, 273, 288, 332
- rJava, xv, 25
- sparkTable, 443
- svDialogs, xiv
- svMisc, 58, 417, 419
- tcltk2, 345, 348, 410, 436
- tcltk, xv, 11, 14, 17, 21, 25, 26, 36, 37, 40, 43-45, 100, 166, 228, 229, 345-350, 352, 354, 356, 359, 363-365, 369, 383, 392, 394, 398, 402, 409, 434, 444
- teachingDemos, xiv
- tkplot, 43, 92, 360
- traitr, 100
- tseries, 444
- utils, 184

## RGtkDataFrame
- [~, 166
- [, 166
- appendColumns, 166
- appendRows, 166
- as.data.frame, 166
- dim, 166
- setFrame, 166
- rGtkDataFrame, 166

## setData
- role, 306

## SubClass
- property, 240

## subset
- subset, 427

## super
- 238, 239

## svalue
- 29

## tk_chooseColor
- initialcolor, 392
- parent, 392
- title, 392

## tkcanvas
- 389, 440
- addtag, 441
- background, 440
- bind, 441
- coords, 441
- create window, 441
- create, 440
- delete, 411
- dtag, 441
- height, 440
- itemcget, 441
- itemconfigure, 441
- move, 441
- raise, 441
- scale, 441
- width, 440
- xscrollcommand, 440
- yscrollcommand, 440

## tkchooseDirectory
- 390

## tkconfigure
- style, 397

## tkfont
- create, 358

## tkfont.create
- overstrike, 358
- size, 358
- slant, 358
- underline, 358
- weight, 358

## tkgetOpenFile
- 390
- filetypes, 391
- initialdir, 390
- initialfile, 390
- parent, 390

## tkgetSaveFile
- 390
- defaultextension, 391

## tkgrid
- rowconfigure, 380
- colspan, 380
- column, 380
- ipadx, 381
- ipady, 381
- padx, 381
- rowspan, 380
- row, 380
- sticky, 381

## tkgrid.columnconfigure
- weight, 380

## tkimage.create
- file, 360

## tkmenu
- 415
- add cascade, 416
- add checkbutton, 416
- add command, 416
- add radiobutton, 417
- add separator, 416
- add, 416
- entryconfigure, 417
- insert command index, 417
- tearoff, 415

## tkmessageBox
- 389
- detail, 389
- icon, 389
- message, 389
- parent, 389
- title, 389
- type, 389

## tkpack
- 373
- after, 373
- anchor, 375
- before, 373
- expand, 375
- fill, 375
- forget, 375
- info, 373
- ipadx, 374
- ipady, 374
- padx, 374
- pady, 374
- side, 373
- slaves, 373

## tkscale
- 402
- resolution, 402

## tkspinbox
- 404
- from_, 404
- increment, 404
- state, 404
- textvariable, 404
- to, 404
- values, 404
- wrap, 404

## tktext
- 389, 410
- edit, 410, 413
- get, 411
- height, 410
- mark gravity, 413
- mark set, 413
- tag add, 412
- tag config, 412
- undo, 410
- width, 410
- wrap, 410

## tktoplevel
- 350
- menu, 369
- wm overrideredirect, 370

## tkwinfo
- children, 357
- exists, 357
- geometry, 357
- height, 357
- ismapped, 357
- parent, 357
- toplevel, 357
- viewable, 357
- width, 357
- x, 357
- y, 357

## tkbutton
- invoke, 354

## tkcheckbutton
- 392
- command, 393
- compound, 393
- textvariable, 392
- text, 393

## ttkcombobox
- 400
- current, 401
- get, 401
- justify, 400
- set, 401
- state, 400
- textvariable, 400
- values, 400

## ttkentry
- 395, 405
- delete, 396
- icursor, 396
- insert, 395
- justify, 395
- selection clear, 396
- selection present, 396
- selection range, 396
- show, 395
- textvariable, 395
- validate, 400
- width, 395

## ttkframe
- borderwidth, 372
- height, 372
- padding, 372
- relief, 372
- width, 372

## ttklabel
- compound, 360
- configure, 349
- image, 360
- padding, 351
- relief, 351

## ttklabelframe
- 372
- labelfanchor, 372
- text, 372

## ttknotebook
- 386
- add, 386
- compound, 387
- image, 387
- insert, 387
- padding, 387
- sticky, 387
- text, 387
- underline, 388

## ttkpanedwindow
- 385
- add, 385
- forget, 386
- height, 385
- orient, 385
- sashpos, 386
- width, 385

## ttkradiobutton
- 394
- compound, 394
- image, 394
- text, 394
- variable, 394

## ttkscale
- 402
- from, 402
- get, 403
- length, 402
- orient, 402
- set, 403
- to, 402
- value, 403
- variable, 403

## ttkseparator
- 372
- orient, 372

## ttksizegrip
- 370

## ttktext
- insert, 410
- see, 412

## ttktreeview
- 389, 420
- children, 423, 437, 439
- columns, 420
- column, 422
- delete, 424
- detach, 424
- displaycolumns, 420
- heading, 422
- height, 420
- index, 423
- insert, 421, 437
- item, 424, 437
- move, 424, 439
- next, 437
- parent, 437
- prev, 437
- selectmode, 424
- select, 424
- show, 421
- tag configure, 422
- xscrollcommand, 421
- yscrollcommand, 421

## wm
- geometry, 377

## WSWatcher
- objects, 242

## XtabsWidget
- initLayout, 316
- initWidgets, 316

