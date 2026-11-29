

图 5. 自动测试生成器的伪代码

![](img/cb34da926220bc9a2225f5ac7bf373c8_209_0.png)

覆盖率度量反映了测试活动的质量。UIG 为我们提供了一个确定此类覆盖率的框架。在捕获或重放脚本期间，XTester 会跟踪用户操作及其对单个对象的影响。这些信息在测试活动结束时可在 .stt 文件中查看。目前，.stt 中关于特定对象的捕获信息包括其创建、映射、取消映射和销毁的次数。它还累积了在对象上按下或释放鼠标按钮或键盘键的次数。这些信息有助于用户定位应用程序中任何未被创建、销毁、映射、取消映射或未接收到用户事件的特定对象。这些统计信息还可用于在可能的情况下，通过删除对相同特征的重复测试来提高测试套件的效率。图 6 显示了 XTester 在重放针对 Xman 的某个测试套件后创建的文件。图例显示在文件顶部，用于描述各种操作的缩写。图例后的下一行提供表格的标题。表格中的每一行提供关于特定对象的统计信息。例如，表格的第一行提供了关于 Xman 主窗口（名为 Xman）的统计信息。这一行显示，名为 Xman 的对象被创建了一次，从未被销毁，在屏幕上被映射了两次并被取消映射了一次，由相应的测试脚本执行。它还显示，相应的测试套件从未在 Xman 对象上执行按钮按下/释放或键盘按下/释放事件。可以开发工具从 .stt 文件中提取信息。分析工具会读取 .uid 文件来构建被测应用程序的 UIG，并读取 .stt 文件以获取特定测试运行中收集的统计信息。该工具将收集的统计信息映射到对象层次结构上，并生成带注释的图。可以在此带注释的图上运行查询，以确定测试套件的有效性。例如，可以查看对象层次结构中有多少节点和弧未被此特定测试套件覆盖，或者查看对象和对象间弧，以确定未接收到预期用户操作的对象。同样，可以过滤掉未接收到预期用户事件的对象，以创建满足特定标准的带注释图。

## 测试数据失效

XTester 将信息作为两个实体捕获，即脚本命令和验证数据，并分别将其保存在不同的文件中，即 .scr 和 .img。本节描述了创建的测试脚本可能失败并需要重新捕获或重写的场景。以下场景会使部分已捕获的脚本失效：

- 应用程序以更改顶级窗口 WM_NAME 属性的方式进行修改。此修改仅影响未使用规范捕获且与 WM_NAME 属性发生更改的窗口相关的脚本。使用正式规范捕获的脚本不受影响，前提是相关规范也已相应修改以反映应用程序的变更。

- 应用程序发生变更，导致特定节点的子项顺序或数量发生变化。未使用规范捕获且针对修改后层次结构中对象的脚本受到影响，需要重新捕获或调整。但是，使用正式规范捕获的脚本不受影响，前提是规范也已相应修改。XTester 提供构建全名或短对象名称的选项。如果应用程序修改导致层次结构深度发生变化，则属于该层次结构的所有完全限定名称将不再是有效名称，需要修改以反映变化。但是，相对于其直接父项的短名称仍然有效。

- 如果对象信息已作为图像捕获，那么在与捕获图像的工作站不兼容的另一台工作站上尝试重放脚本将产生误报。脚本在多个平台上运行良好，但是，在图像的情况下，验证数据是特定于平台的。为新硬件平台创建验证数据的更简单方法是在更新模式下重放所有脚本，以用新可用的验证数据替换当前验证数据。

## 结论与未来方向

在本文中，我们提出了在规划图形用户界面（GUI）测试活动时有用的指导原则。我们还介绍了一种测试 GUI 的方法论，无论被测应用程序的规范是否不可用，还是提供了此类规范或可用源代码来构建此类规范。本文还演示了如何使用所提方法论测试示例 X 应用程序 Xman，无论是否有规范。它还说明了该模型在自动测试生成和覆盖率分析中的帮助。最后，我们描述了 XTester 捕获的脚本变得无效的情况。

本文讨论的方法论和底层 UIG 框架可以非常有效地用于建模和测试网站和 Web 应用程序。我们正在积极努力扩展此所提方法论，以用于测试基于 Web 的应用程序和语义 Web 应用程序。

图 6. XTester 创建的统计文件

![](img/cb34da926220bc9a2225f5ac7bf373c8_211_0.png)

## 参考文献

Berstel, J., Reghizzi, S. C., Roussel, G., & San Pietro, P. (2001). A scalable formal method for design and automatic checking of user interfaces. In Proceedings of the 23rd International Conference on Software Engineering, (pp. 453-462).

Campos J., & Harrison, M. (2001). Model checking interactor specifications. Automated Software Engineering, 3(8), 275-310.

Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1995). Design patterns. Addison Wesley Publishers.

Horowitz, E. & Singhera, Z. (1993). Graphical user interface testing. In proceedings of the Eleventh Annual Pacific Northwest Software Quality Conference.

Horowitz, E. & Singhera, Z. (1993). XTester – A System for Testing X Applications. Technical Report No. USC-CS-93-549, Department of Computer Science, University of Southern California, Los Angeles, CA.

Technical Report CS-93-183, Carnegie Mellon University, School of Computer Science.

Horowitz, E. & Singhera, Z. (1993). A Graphical User Interface Testing Methodology. Technical Report No. USC-CS-93-550, Department of Computer Science, University of Southern California, Los Angeles, CA.

Myers, B. A., Olsen, D. R., Jr., & Bonar, J. G. (1993). User interface tools. In proceedings of ACM INTERCHI'93 Conference on Human Factors in Computing Systems, Adjunct Proceedings, Tutorials, (p. 239).

Harold, M. J., Gupta, R., & Soffa, M. L. (1993). A methodology for controlling the size of a test suite. ACM Transactions on Software Engineering and Methodology, 2(3), 270-285.

Sommerville, I. (2001). Software engineering (6th ed.) Addison Wesley Publishers.

Mercury Interactive, Mountain View, CA., http://www.mercury.com

Segue Software Inc., Newton, MA, http://www.segue.com

Myers, B. A. (1993). Why are human-computer interfaces difficult to design and implement?

Wittel, W. I., Jr. & Lewis, T. G. (1991). Integrating the mvc paradigm into an object-oriented framework to accelerate gui application development. Technical Report 91-60-D6, Department of Computer Science, Oregon State University.

This work was previously published in International Journal of Information Technology and Web Engineering, Vol. 3, Issue 2, edited by G. Alkhatib and D. Rine. pp. 1–18, copyright 2008 by IGI Publishing (an imprint of IGI Global).

