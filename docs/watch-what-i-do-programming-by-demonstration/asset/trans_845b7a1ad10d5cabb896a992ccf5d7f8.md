

移动，并且拱元素的厚度与原始状态成比例。

![](img/51caaf34f55bf35295cd6b52b928f8ff_372_0.png)

图 11. 应用 Arch 操作前后

## 分镜图：程序代码的图形表示

许多之前的编程演示系统存在的一个问题是，如何向用户反馈系统通过记录操作所学到的内容。编程演示系统会用一种编程语言生成代码，但图形界面的用户不希望将这段代码视为新命令的定义。这段代码令人困惑，因为用户并非亲自编写了这段代码。

我们从动画和多媒体设计中借用了分镜图的概念。分镜图是移动图像状态快照的图表，时间沿水平轴排列。分镜图可以是一维的，或一维半的，半维是离散的“轨道”。在不同轨道上垂直对齐出现的事件在时间上是同步的。分镜图之所以有效，是因为它们提供了动态过程的静态视图，并帮助用户可视化事件随时间展开的方式。

程序的执行，如同动画一样，是随时间展开的一系列事件。如果事件是与图形界面的交互，这表明分镜图可以是可视化程序状态的一种有效手段。传统编程语言中程序文本真正重要的是，它提供了程序执行这一动态过程的静态描述。分镜图也可以提供这种静态视图，但以图形而非文本的方式。

Mondrian 的分镜图是屏幕状态微缩快照的序列。每个快照表示调用命令前屏幕的状态。这些分镜图可以被视为前后多米诺图标的“扩展”，以包含中间状态。通过 shift-单击图标来显示分镜图。分镜图完全由用户在交互过程中见过的图像组成，因此每个图像都作为用户在该时间点意图的视觉提醒。分镜图的每一帧都标记有所调用操作的名称及其图标的微缩版本。这意味着快照“代表”了在该上下文中使用该操作。

![](img/51caaf34f55bf35295cd6b52b928f8ff_373_0.png)

图 12. Arch 的分镜图

当将 Tinker（参见 Tinker 章节）中具有的多示例功能等安装到 Mondrian 时，分镜图将由多个轨道组成，每个展示的示例对应一个轨道。条件语句需要分支，这使得完全线性的分镜图不合适。我们打算用大多数适合浏览和编辑程序代码的操作来增强分镜图界面：分层细节级别控制、编辑器、可逆步进器、跟踪器等。

用于编程的分镜图表示出现在 [Fineblum 91] 中，用于图形编辑的则出现在 [Kurlander 90] 中。动画图标，例如“micons”[Brondmo 90] 以及 [Baeker 91] 中描述的图标，是一种动态分镜图。

应向用户提供某种反馈，说明系统如何解释用户的操作。理想情况下，这种反馈应在用户执行操作时或不久之后实时给出，以便用户轻松纠正误解。然而，我们不希望反馈具有干扰性，并将用户的注意力从绘图任务上吸引开。如果我们弹出一个窗口并逐行打印反馈，用户的注意力就会从绘图表面上分散。

语音通道非常适合提供不干扰视觉操作的反馈。Mondrian 使用语音合成软件，对系统对用户操作的解释提供连续评论。Mondrian 有一个非常简单的自然语言生成器，它会“朗读”系统生成的代码。它从与生成的抽象相关联的模板中拼接出完整的句子。Mondrian 口头描述的示例见图 13。

图 13. Mondrian 对 Arch 过程的叙述

```
Start the definition of Arch.
Draw a rectangle from the left top corner of the first argument
to a point on the first argument, and call it Rectangle 3.
Draw a rectangle from the left top corner of Rectangle 3 to a point
on the first argument, and call it Rectangle 5.
Draw a rectangle from the right top corner of Rectangle 5 to a point
on the first argument, and call it Rectangle 7.
Delete the first argument.
Make a group out of Rectangle 3 and Rectangle 5 and Rectangle 7.
End the definition of Arch.
```

拱的模板简单地称为“第一个参数”。系统会为交互过程中引入的对象生成名称。我们还将允许用户提供的名称，这些名称随后将用于系统的评论中。

我们正在考虑的另一种方法是使用采样语音，为文本中的“预制”部分使用预定义样本，并在交互过程中数字化用户对变量名称的发音。这将比当前低质量的语音合成器更易于理解。

## Mondrian 生成了什么代码？

尽管向用户展示的外部表示是图形分镜图，但泛化程序的内部表示是一个 Lisp 函数。图 14 显示了 Mondrian 为 Arch 示例生成的 Lisp 代码。

```
(DEFUN ARCH (INTERACTOR SELECTION)
  (RECTANGLE-COMMAND (LEFT-TOP (NTH 0 SELECTION)))
  (POINT-ON-OBJECT (NTH 0 SELECTION) 12/95 1)
  INTERACTOR
  'RECTANGLE-5)
(RECTANGLE-COMMAND (LEFT-TOP (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-5)))
  (POINT-ON-OBJECT (NTH 0 SELECTION) 93/95 8/51)
  INTERACTOR
  'RECTANGLE-6)
(RECTANGLE-COMMAND (POINT-ON-OBJECT (FIND-OBJECT-NAMED INTERACTOR
  'RECTANGLE-6)
  76/91
  1/14))
  (RIGHT-BOTTOM (NTH 0 SELECTION)))
  INTERACTOR
  'RECTANGLE-7)
(REMOVE-OBJECT INTERACTOR (NTH 0 SELECTION))
(GROUP-COMMAND (LIST (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-5)
  (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-6)
  (FIND-OBJECT-NAMED INTERACTOR 'RECTANGLE-7))
  INTERACTOR
  'GROUP-8))
```

图 14. Arch 的 Lisp 代码

函数 ARCH 接受两个参数：表示图形编辑器的对象 [INTERACTOR] 和参数列表 [SELECTION]。它包含五个函数调用，每个调用对应于单个交互命令的动作例程，即三个 RECTANGLE、一个 DELETE 和一个 GROUP。以第一个矩形为典型案例，其左上角是第一个参数的左上角 [(LEFT-TOP (NTH 0 SELECTION))]，而其右下角是第一个参数上一个点，该点横向只占很小一部分，纵向一直到底部。

生成新对象的命令的最后一个参数是新对象的名称。当该对象随后被选为另一个命令的参数时，就会使用此名称来引用该对象，就像三个新矩形被选为最终 GROUP 命令的参数一样。

## 泛化启发法：依赖关系

Mondrian 生成的代码，除了形式之外，与手工编写可能生成的代码差别不大。具体来说，没有绝对屏幕坐标或其他常数仅仅作为交互的偶然产物出现。出现的唯一数字是表示拱组件比例的比率。

通过在 Arch 操作的输入模板中内接矩形，我们向 Mondrian 指示新绘制矩形的尺寸依赖于输入模板。Mondrian 解释用户操作的一种方式是，在绘制对象的特征与输入参数之间查找显著关系。Mondrian 假设选择输入参数是因为它们对于所需泛化具有显著性，因此涉及参数对象的关系被赋予优先级。

显著关系的选择取决于图形对象的性质。在 Mondrian 的矩形情况下，我们识别 LEFT、RIGHT、TOP、BOTTOM、CENTER、ABOVE、BELOW 等关系。特定用户操作如何被解释，取决于用户界面在给定时刻期望的输入类型。单次鼠标单击可能被解释为指示一个点、可见矩形对象之一、命令调用等，具体取决于上下文。

对于点，会记录其与角点和中心等特殊点的重合情况。位于可见矩形对象上但不在特殊位置的点，会通过其在该对象上的相对位置来记录。作为正在定义的过程输入参数的对象是重要的，其他对象则通过其与参数对象的关系（如果有的话）来表示。关注参数对象有助于防止可能发生的意外匹配。否则没有特殊关系的点或其他对象会通过绝对引用来记录；即它们的名称（如果有）或坐标。按名称引用的对象相当于传统语言中的全局变量。

