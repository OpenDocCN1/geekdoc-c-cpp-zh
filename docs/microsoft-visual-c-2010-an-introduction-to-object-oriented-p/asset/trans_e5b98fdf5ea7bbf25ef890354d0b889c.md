

- 5. a. 为赖特斯敦医院账单部门创建一个 Patient 类。包括患者 ID 号、姓名、年龄和应付医院金额的自动实现属性，并包括你需要的任何其他方法。重写 ToString() 方法以返回患者的所有详细信息。编写一个应用程序，提示用户输入五个患者的数据。按患者 ID 号顺序对它们进行排序并全部显示，包括应付总金额。将程序保存为 PatientDemo.cs。

- b. 以 Patient 类为基础，派生一个 InsuredPatient 类。InsuredPatient 包含 Patient 的所有数据，加上用于保存保险公司名称和保险公司将支付的医院账单百分比的字段。保险付款基于以下表格：

| 保险公司 | 保险公司支付的账单比例（%） |
| :--- | :--- |
| Wrightstown Mutual | 80 |
| Red Umbrella | 60 |
| 所有其他公司 | 25 |

创建一个包含五个 InsuredPatient 对象的数组。提示用户输入所有患者数据，以及保险公司名称；保险公司设置访问器确定支付的百分比。重写父类 ToString() 方法以包含保险公司名称、支付的百分比以及应用保险后的应付金额。按 ID 号顺序对所有记录进行排序，并显示所有投保患者的应付总金额。将程序保存为 PatientDemo2.cs。

- c. 编写一个为 Patient 类使用扩展方法的应用程序。该方法计算并返回患者的季度保险付款（年保费的四分之一）。该应用程序应允许用户输入五个患者的数据，然后显示每个患者的所有数据，包括季度付款。将程序保存为 PatientDemo3.cs。

- 6. 创建一个名为 GeometricFigure 的抽象类。每个图形包括高度、宽度和面积。除了面积外，为每个字段提供 get 和 set 访问器；面积是计算得出的且为只读。包含一个名为 ComputeArea() 的抽象方法，用于计算 GeometricFigure 的面积。创建三个其他类：

- 矩形（Rectangle）是一个 GeometricFigure，其面积由宽度乘以高度确定。
- 正方形（Square）是一个宽度和高度相同的 Rectangle。提供一个接受高度和宽度的构造函数，如果它们不相等则强制使其相等。提供第二个构造函数，仅接受一个尺寸并将其用于高度和宽度。Square 类使用 Rectangle 的 ComputeArea() 方法。
- 三角形（Triangle）是一个 GeometricFigure，其面积由宽度乘以高度的一半确定。

编写一个应用程序来演示创建每个类的对象。每个对象创建后，将其传递给一个接受 GeometricFigure 参数的方法，在该方法中显示图形的数据。更改一些图形的尺寸，并再次将每个对象传递给显示方法。将程序保存为 ShapesDemo.cs。

- 7. 创建一个名为 IRecoverable 的接口。它包含一个名为 Recover() 的单一方法。创建名为 Patient、Furniture 和 Football 的类；每个类都实现 IRecoverable。为每个类创建 Recover() 方法以显示适当的消息。例如，Patient 的 Recover() 方法可能会显示 "I am getting better."。编写一个程序，声明每种类型的一个对象并使用其 Recover() 方法。将文件保存为 RecoveringDemo.cs。

- 8. 创建一个名为 ITurnable 的接口。它包含一个名为 Turn() 的单一方法。创建名为 Page、Corner、Pancake 和 Leaf 的类；每个类都实现 ITurnable。为每个类创建 Turn() 方法以显示适当的消息。例如，Page 的 Turn() 方法可能会显示 "You turn a page in a book."。编写一个程序，声明每种类型的一个对象并使用其 Turn() 方法。将文件保存为 TurningDemo.cs。

- 9. 创建一个名为 Salesperson 的抽象类。字段包括名和姓；Salesperson 构造函数要求这两个值。为字段包含属性。包含一个方法，返回一个字符串，其中包含 Salesperson 的全名——名和姓之间用空格分隔。然后执行以下任务：

- 创建 Salesperson 的两个子类：RealEstateSalesperson 和 GirlScout。RealEstateSalesperson 类包含以美元计的总销售额和总佣金字段（两者均初始化为 0），以及类构造函数所需的佣金率字段。GirlScout 类包括一个用于保存售出的饼干盒数的字段，该字段初始化为 0。为每个字段包含属性。

- 创建一个名为 ISellable 的接口，它包含两个方法：SalesSpeech() 和 MakeSale()。在 RealEstateSalesperson 和 GirlScout 类中，实现 SalesSpeech() 以显示类对象可以使用的适当的一句或两句销售话术。在 RealEstateSalesperson 类中，实现 MakeSale() 方法以接受一个表示房屋美元价值的整数，将该值添加到 RealEstateSalesperson 的总销售额中，并计算总佣金。在 GirlScout 类中，实现 MakeSale() 方法以接受一个表示售出的饼干盒数的整数，并将其添加到总字段中。

- 编写一个程序，实例化一个 RealEstateSalesperson 对象和一个 GirlScout 对象。使用每个对象演示 SalesSpeech() 方法，然后对每个对象使用 MakeSale() 方法两次或三次。显示每个对象数据字段的最终内容。将文件保存为 SalespersonDemo.cs。

## 调试练习

可下载学生文件的第 10 章文件夹中的以下每个文件都有语法和/或逻辑错误。在每种情况下，确定问题并修复程序。在更正错误后，使用带有 Fixed 前缀的相同文件名保存每个文件。例如，DebugTen01.cs 将变为 FixedDebugTen01.cs。

- a. DebugTen01.cs
- b. DebugTen02.cs
- c. DebugTen03.cs
- d. DebugTen04.cs

## 讨论话题

- 1. 在本章中，你学习了 public、private 和 protected 类成员之间的区别。为什么有些程序员反对将类成员分类为 protected？你同意他们的观点吗？

- 2. 研究表明，玩电脑游戏会增加人脑中的多巴胺水平。这种物质的高水平与药物成瘾有关。假设你为一家制造游戏的公司工作，该公司决定研究其游戏如何能在玩家大脑中产生更多的多巴胺。你会支持公司的决定吗？

- 3. 如果你正在完成本书中的所有编程练习，你知道编写和测试可运行的程序需要花费大量时间。专业程序需要更多的工作。在工作场所，程序通常必须在严格的截止日期前完成——例如，计算税务的程序必须在年底前完成，或者广告网站必须在产品发布前完成。程序员经常发现自己需要在晚上或周末工作以完成工作中的紧急项目。你对不得不这样做有什么感受？什么样的补偿会让你觉得额外的工作时间值得？

## 异常处理

在本章中，你将：

- 了解异常、Exception 类以及生成 SystemExceptions
- 了解传统和面向对象的错误处理方法
- 使用 Exception 类的 ToString() 方法和 Message 属性
- 捕获多个异常
- 使用 finally 块
- 处理从外部方法抛出的异常
- 通过调用堆栈跟踪异常
- 创建自己的异常类
- 重新抛出异常

