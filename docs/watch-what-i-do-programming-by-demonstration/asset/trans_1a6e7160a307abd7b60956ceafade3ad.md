

## Figure 2-k

![](img/51caaf34f55bf35295cd6b52b928f8ff_160_0.png)

接下来，设计师将一个对勾图标居中放置在其中一个框内（Figure 2-j）。这将用于显示哪些项目被选中。为了演示这应该可以通过鼠标选择，使用了“模拟鼠标”图标（参见 Figure 2-k）。真实鼠标无法使用，因为它用于发出 Peridot 命令。模拟鼠标的鼻子放在对勾上并按下中键，并发出 MOUSEDependent 命令，这会导致 Peridot 开始猜测鼠标的依赖关系。由于此示例中只有一个活动值（Selected-Props），Peridot 推测对勾应该依赖于这个活动值。由于该活动值的示例值是一个列表，Peridot 推测允许多个项目，并且列表中的每个项目都应该出现一个对勾。如果活动值的示例值包含单个项目，那么 Peridot 会推测只允许单选。设计师被要求在提示窗口中确认这些推测。然后 Peridot 显示斜体和下划线旁边框中的对勾，因为这些是 Selected-Props 的当前值。最后，设计师被问及按下中键应该切换、设置还是清除所选对象，设计师输入 t 表示切换。用户界面现在已完成，可以使用模拟鼠标进行测试，或者将 Peridot 置于“运行模式”并使用真实鼠标。要设置函数的返回值，选择活动值并执行 Add-Return-Stmt 命令。

The PropSheet procedure that has been created can now be used outside of Peridot as part of application programs. It is parameterized as to the list of items that are displayed, so it can be called with an entirely different list of strings, even if that list has a different number of elements (Figure 2-1), and the return value will be a list of the string selected.

已创建的 PropSheet 过程现在可以作为应用程序的一部分在 Peridot 外部使用。它根据要显示的项目列表进行参数化，因此可以使用完全不同的字符串列表调用它，即使该列表的元素数量不同（Figure 2-1），返回值将是所选字符串的列表。

As shown in the example, Peridot requires that the designer provide examples of typical values for the parameters and active values of the procedure. These values are used to display the user interface while it is being designed. In addition, Peridot automatically guesses from the examples the appropriate graphical constraints and control structures, and how actions depend on the mouse.

如示例所示，Peridot 要求设计师为过程的参数和活动值提供典型值的示例。这些值在设计用户界面时用于显示界面。此外，Peridot 会自动从示例中推断出适当的图形约束和控制结构，以及操作如何依赖于鼠标。

Allowing the designer to work on example data while developing an interface with Peridot is a crucial component, and one of the primary contributors to its success. Otherwise, the designer could not see what the interface would look like. (What would be displayed while designing a menu if there was no list of strings?) The examples allow Peridot to use direct manipulation techniques so the design process is concrete, rather than abstract. The interface seems more like a drawing program, such as Apple MacDraw, than a programming system.

允许设计师在使用 Peridot 开发界面时使用示例数据工作是一个关键组成部分，也是其成功的主要贡献因素之一。否则，设计师将无法看到界面的外观。（如果没有字符串列表，在设计菜单时会显示什么？）示例允许 Peridot 使用直接操作技术，使设计过程具体而非抽象。该界面更像是一个绘图程序，例如 Apple MacDraw，而不是编程系统。

The motivation for this style is that people make fewer errors when dealing with specific examples rather than abstract ideas [Smith 75]. The programmer does not need to try to keep in mind the large and complex state of the system at each point of the computation if it is displayed on the screen. In addition, errors are usually visible immediately.

这种风格的动机是，人们在处理具体示例而非抽象概念时会犯更少的错误 [Smith 75]。如果系统状态在屏幕上显示，程序员不需要试图在计算的每个点上记住系统庞大而复杂的状态。此外，错误通常会立即显现。

This section discusses in detail how Peridot uses Programming by Example.

本节详细讨论了 Peridot 如何使用基于示例的编程。

## How examples are used

Many PBE systems require the user to provide multiple examples in order to generate code. In some cases Peridot infers code from single examples. This is possible because the designer is required to explicitly give a command to cause Peridot to perform the inferencing. For example, the designer issues the MOUSEDependent

## Figure 2-1

- [ ] 自动重复
- [ ] 边缘铃声
- [x] 键击声
- [x] XON/XOFF
- [ ] 自动换行
- [x] 新行
- [ ] 奇偶校验
- [ ] 本地回显
- [x] 屏幕保护
- [ ] 平滑滚动

command to tell Peridot to look at the mouse position and infer the generalization for the operation. For iterations, however, the designer is required to give two examples, and Peridot can therefore usually infer the need for an iteration without an explicit command from the user. For example, in Figure 2-h, Peridot guessed that an iteration was needed since there were two sets of buttons, and two elements of the parameter Items had been used.

command 来告诉 Peridot 查看鼠标位置并为操作推断概括。然而，对于迭代，设计师需要提供两个示例，因此 Peridot 通常可以在没有用户明确命令的情况下推断出迭代的必要性。例如，在 Figure 2-h 中，Peridot 推测需要迭代，因为有两组按钮，并且参数 Items 的两个元素已被使用。

Peridot also allows the designer to demonstrate conditionals that display special graphics and serve as exceptions to the normal way the mouse dependencies work. For example, some items of the menu might be shown in gray if they are illegal, and horizontal lines might replace certain items (as in Figure 3). The designer can demonstrate that special actions should happen when the mouse is over these areas. For example, the reverse video feedback rectangle in Figure 3 will not appear over the items shown in gray or over the lines. These are sometimes called “negative examples” since they show the system what not to do. The conditions under which these exceptions can happen in Peridot are fairly limited, but the graphical response that is shown for exceptions is totally under the control of the designer.

Peridot 还允许设计师演示条件语句，这些条件语句显示特殊图形，并作为鼠标依赖关系正常工作方式的例外。例如，如果菜单中的某些项目非法，可能会显示为灰色，并且水平线可能会替换某些项目（如 Figure 3 所示）。设计师可以演示当鼠标位于这些区域上时应发生特殊操作。例如，Figure 3 中的反馈黑色矩形不会出现在显示为灰色的项目或线条上方。这些有时被称为“负示例”，因为它们向系统展示了不应该做什么。在 Peridot 中，这些例外可能发生的条件相当有限，但为例外显示的图形响应完全由设计师控制。

## How inferencing is used

In order to make Peridot easier to use, it automatically guesses certain relationships. This frees the designer from having to know when and how to specify these relationships. Peridot uses simple condition-action rules [Charniak 85] to implement these guesses. This approach is called “Plausible Inferencing” or “Abduction” in the Artificial Intelligence literature. The condition part of the rules determines whether the rule seems to apply in the current context. As shown in the example, if the condition passes, then the designer is asked whether to apply the rule or not using an English message attached to the rule. If the designer answers “yes” then the action part of the rule is applied, which changes the code of the procedure to add a graphical constraint.

## 推断的使用方式

为了使 Peridot 更易于使用，它会自动推测某些关系。这使设计师无需了解何时以及如何指定这些关系。Peridot 使用简单的条件-动作规则 [Charniak 85] 来实现这些推测。这种方法在人工智能文献中被称为“合理推断”或“溯因”。规则的条件部分确定规则是否似乎适用于当前上下文。如示例所示，如果条件通过，则设计师将被问及是否应用规则，使用附加到规则上的英文消息。如果设计师回答“是”，则应用规则的动作部分，这会更改过程的代码以添加图形约束。

![](img/51caaf34f55bf35295cd6b52b928f8ff_163_0.png)

Figure 3. A menu created using Peridot. The horizontal dotted lines and the gray items are exceptions to the normal way the text is displayed. The feedback black rectangle will not appear over the gray item “Enlarge” or over the dotted lines.

Figure 3. 使用 Peridot 创建的菜单。水平虚线和灰色项目是文本显示正常方式的例外。反馈黑色矩形不会出现在灰色项目“Enlarge”上方或虚线上方。

The rules in Peridot are simple; much simpler than those used in typical artificial intelligence systems. Furthermore, there are only about 60 rules used in all of Peridot. The goal was to see if simple mechanisms would be sufficient, which seems to be true.

Peridot 中的规则很简单；比典型人工智能系统中使用的规则简单得多。此外，Peridot 总共只使用了大约 60 条规则。目标是看看简单机制是否足够，看来确实如此。

Peridot uses rule-based inferencing in four ways: to infer the graphical constraints that relate one object to another, to infer when control structures are appropriate, to differentiate variables from constants, and to infer how the mouse should affect the user interface. The complete set of rules is provided in [Myers 88].

Peridot 以四种方式使用基于规则的推断：推断一个对象与另一个对象之间的图形约束、推断何时适合使用控制结构、区分变量和常量，以及推断鼠标应如何影响用户界面。完整的规则集在 [Myers 88] 中提供。

## Inferring graphical constraints

Peridot infers how the various graphical objects are related to each other. Previous systems that have used constraints, such as Thinglab [Borning 81] and Juno [Nelson 85], have required that the constraints be explicitly specified by the user. This has made these systems difficult to use. Previous picture beautification systems, such as PED [Pavlidis 85], automatically infer a form of constraints, but these systems are not popular because they guess wrong too often, and because it is difficult to determine what the program has done and to repair any damage. One reason that Peridot is more successful is that it guesses correctly more frequently since it only needs to deal with the relationships that are typical in user interfaces, rather than all possible relationships that might be used in a general drawing. If the designer wants other relationships, they can be explicitly specified or, if they occur frequently, a programmer can easily add them to the rule set. Another reason for Peridot's success is that it assumes that guesses will occasionally be wrong. Therefore, it always reports to the designer the rule that it is planning to apply and allows the designer to confirm or prevent its application. This gives the designer confidence that the system is not mysteriously doing strange and possibly erroneous things. In addition, the results of the inferences are always immediately visible (the objects redraw themselves after every rule is applied), so the designer can view the results and see whether they were correct or not.

## 推断图形约束

Peridot 推断各种图形对象之间的关系。以前使用过约束的系统，例如 Thinglab [Borning 81] 和 Juno [Nelson 85]，都要求用户显式指定约束。这使得这些系统难以使用。以前的图片美化系统，例如 PED [Pavlidis 85]，会自动推断一种约束，但这些系统不受欢迎，因为它们经常猜错，而且很难确定程序做了什么以及修复任何损坏。Peridot 更成功的一个原因是它猜对的频率更高，因为它只需要处理用户界面中典型的关系，而不是通用绘图中可能使用的所有可能关系。如果设计师想要其他关系，可以显式指定，或者如果它们经常出现，程序员可以轻松将它们添加到规则集中。Peridot 成功的另一个原因是它假设猜测偶尔会出错。因此，它始终向设计师报告它计划应用的规则，并允许设计师确认或阻止其应用。这使设计师相信系统不是在神秘地做奇怪且可能出错的事情。此外，推断的结果始终立即可见（对象在应用每条规则后会自行重绘），因此设计师可以查看结果并查看它们是否正确。

Another benefit of inferring graphical constraints is that they allow the designer to draw the picture quickly and sloppily and then have Peridot automatically “beautify” it by enforcing the constraints. This technique seems to be faster than using gridding or explicitly specifying constraints, even though Peridot occasionally guesses wrong. The designers that have used Peridot felt that this benefit outweighed the time to answer the questions and correct the occasional erroneous inferences.

推断图形约束的另一个好处是，它们允许设计师快速且粗略地绘制图片，然后让 Peridot 通过强制执行约束自动“美化”它。这种技术似乎比使用网格或显式指定约束更快，即使 Peridot 偶尔会猜错。使用过 Peridot 的设计师认为，这一好处超过了回答问题和纠正偶尔错误推断所花费的时间。

The rules that Peridot applies are specific to the types of the objects drawn. For example, it is more likely for a string to be centered at the top of a rectangle than it is for another rectangle to be. Some of the rules specify all of the geometric properties of an object. Examples of these are that a rectangle is nested inside another rectangle with an even border all around, or that a string is centered vertically to the right of a rectangle. Other rules only constrain some of the properties of an object. For example, one rule might cause the width and left of a rect-

Peridot 应用的规则特定于所绘制对象的类型。例如，字符串居中于矩形顶部的可能性，比另一个矩形居中于顶部的可能性更大。一些规则指定对象的所有几何属性。这些规则的示例是：一个矩形嵌套在另一个矩形内部，四周有均匀的边框；或者一个字符串在矩形右侧垂直居中。其他规则只约束对象的一些属性。例如，一条规则可能会导致矩形的宽度和 left of a rect-

