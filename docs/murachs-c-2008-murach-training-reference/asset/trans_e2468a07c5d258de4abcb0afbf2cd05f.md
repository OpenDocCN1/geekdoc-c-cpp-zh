

## Perspective

如果你能编写并测试本章介绍的发票总额项目，那么你已经学到了很多关于 C++ 编程的知识。你知道如何输入使界面按你想要的方式工作的事件处理程序代码。你知道如何生成和测试项目。你还了解一些简单的调试技术。

另一方面，你还有很多东西要学。首先，你需要学习 C++ 语言。因此，在接下来的六章中，你将学习 C++ 语言的基础知识。然后，在第 11 章中，你将学习一些可用于更高级代码的调试技术。

## Terms

- object-oriented programming
- object-oriented language
- object
- class
- instance
- instantiation
- property
- method
- event
- member
- arrow operator
- scope resolution operator
- static member
- event-driven application
- event handler
- event wiring
- method declaration
- method name
- statement
- block of code
- comment
- single-line comment
- delimited comment
- comment out a line
- bookmark
- collapse
- expand
- build a project
- run a project
- syntax error
- build error
- test a project
- runtime error
- exception
- bug
- debug
- break mode
- data tip

## Exercise 3-1 Code and test the Invoice Total form

在这个练习中，你将为在练习 2-1 中设计的发票总额窗体添加代码。然后，你将生成并测试项目以确保其正确运行。你还将尝试调试并查看一些帮助信息。

## Copy and open the Invoice Total application

- 1. 使用资源管理器将你为第 2 章创建的发票总额项目从 C:\C++ 2008\Chapter 02 目录复制到 C:\C++ 2008\Chapter 03 目录。
- 2. 打开现在位于 C:\C++ 2008\Chapter 03\InvoiceTotal 目录中的发票总额解决方案 (InvoiceTotal.sln)。

## Add code to the form

- 3. 在窗体设计器中显示发票总额窗体，双击“计算”按钮以打开代码编辑器并生成该对象 Click 事件的方法声明。然后，按图 3-5 所示输入此方法的代码。
- 4. 返回窗体设计器，双击“退出”按钮以生成该对象 Click 事件的方法声明。为该事件处理程序输入图 3-5 中所示的语句。

## Test the application

- 5. 按 F5 生成并运行项目。如果显示一个询问是否要生成项目的对话框，选择“不再显示此对话框”选项，然后单击“是”按钮。生成应成功，发票总额窗体应出现。如果没有，你需要使用图 3-11 所示的错误列表窗口来更正错误。然后，你可以再次按 F5 运行项目。
- 6. 在第一个文本框中输入有效的数值，并单击“计算”按钮或按 Enter 键以激活此按钮。假设计算正常，单击“退出”按钮或按 Esc 键以结束应用程序。如果这两种方法中的任何一种无法正常工作，当然，你需要调试问题并再次测试应用程序。

## Enter invalid data and display data tips in break mode

- 7. 再次启动应用程序。这次，为小计输入“xx”。然后，单击“计算”按钮。这将导致 Visual Studio 显示未处理的异常窗口，如图 3-12 所示。
- 8. 注意左侧箭头指向的语句，并阅读未处理的异常窗口中显示的消息。然后，单击未处理的异常窗口中的“中断”按钮以关闭窗口并进入中断模式。
- 9. 将鼠标指针移动到语句中无法执行的变量上以显示其值。然后，将鼠标指针移动到该语句中关联属性的对象上并定位该属性以查看其值。这表明该应用程序的代码需要增强，以便检查无效数据。你将在第 7 章中学习如何做到这一点。但是，目前，单击调试工具栏中的“停止调试”按钮以结束应用程序。

## Create a syntax error and see how it affects the IDE

- 10. 接下来，将小计文本框的名称从 txtSubTotal 更改为 txtSubTotal。由于大小写与文本框的 Name 属性所用的大小写不匹配，这将创建一个错误。
- 11. 尝试运行应用程序，当 Visual Studio 告诉你生成有错误并询问是否要继续使用上次成功的生成时，单击“否”。
- 12. 按图 3-11 所述打开错误列表窗口。如果需要，单击此窗口顶部指示错误数量的按钮以显示错误。然后，双击错误，更正导致错误的语句，并再次运行应用程序以确保问题已修复。

## Generate and delete an event handler

- 13. 显示发票总额窗体的窗体设计器，并双击窗体上的空白区域。这应生成窗体 Load 事件的事件处理程序。
- 14. 删除窗体 Load 事件的事件处理程序。然后，运行应用程序。当你这样做时，你将收到一个生成错误，指示窗体不包含此事件处理程序的定义。
- 15. 双击错误。这将打开窗体的头文件并跳转到连接事件处理程序的语句。删除此语句以更正错误。
- 16. 如果你好奇，请查看存储在此简单窗体头文件中的生成代码。然后，单击名为“Windows Form Designer generated code”的区域左侧的减号以折叠此区域。
- 17. 运行窗体以确保其正常工作。当你返回到代码编辑器时，关闭窗体的头文件。

## Experiment with the Help feature

- 18. 要查看上下文相关帮助的工作原理，请将插入点放在第一个事件处理程序最后一条语句的 Focus 方法上，然后按 F1。这应打开一个帮助窗口，告诉你有关此方法的更多信息。
- 19. 在左窗格中，选择“索引”选项卡以显示索引窗口。在此窗口的“查找”框中键入“format specifiers”以查看列在此主题下的条目。接下来，如果“筛选方式”下拉列表中未选择 Visual C++（或 Visual C++ Express Edition），请选择它以仅显示 C++ 的主题。然后，单击一个或多个主题，如“numeric format strings”和“standard numeric format strings”以显示它们。
- 20. 继续尝试索引、内容、帮助收藏夹和搜索功能以了解它们的工作原理，并尝试使用 Web 工具栏中的一些按钮以了解它们的工作原理。然后，关闭帮助窗口。

## Exit from Visual Studio

- 21. 单击 Visual Studio 窗口的“关闭”按钮以退出此应用程序。如果你做了一切并使应用程序正常运行，你已经取得了长足进步！

## The C++ language essentials

在第 1 节中，你了解了 C++ 编程。特别是，你学习了如何使用 Visual Studio 设计 Windows 窗体、为该窗体输入代码以及测试该代码。但是，你并没有实际学习编写 C++ 语句的细节。

现在，在本节中，你将学习 C++ 语言基础知识。例如，在第 4 章中，你将学习如何编写算术运算。在第 5 章中，你将学习如何编写选择和迭代语句。在第 6 章中，你将学习如何编写自己的方法。在第 7 章中，你将学习如何检查用户的输入以确保其有效。在第 8 章中，你将学习如何使用数组和集合。在第 9 章中，你将学习如何处理日期和字符串。这能让你有一个良好的开端。

之后，第 10 章介绍了一些开发 Windows 窗体应用程序的更多技能。这些技能扩展了你在第 2 章和第 3 章中学到的技能，并需要许多你在第 4 章到第 9 章中学到的语言技能。为了完成对这些基础知识的掌握，第 11 章介绍了更多 Visual Studio 调试功能，你在第 3 章中已经了解过这些功能。

