

## WF 4.0 中的流程图

现在，让我们创建一个基于流程图的工作流，用于检查整数是否为质数。虽然这不是工作流的典型应用，但此示例在学习 Flowchart 活动时可能会有所帮助。

创建一个新的工作流控制台应用程序，并将其命名为 PrimeWorkflow。向项目添加一个新代码文件，将其命名为 TestResult.cs，并定义以下枚举类型：

```
namespace PrimeWorkflow
{
    public enum TestResult
    {
        NotTested,
        Prime,
        NonPrime
    }
}
```

如果输入参数大于 10 亿，算法将返回 NotTested。如果小于 10 亿，则根据测试结果返回 Prime 或 NonPrime。立即生成项目——这在后续步骤中很重要。

检查非常简单。让我们尝试用几个质数（从 2 到 31）来除这个数字。如果该数字可以被质数整除且没有余数，那么它就不是质数。为了演示目的，工作流将被扩展以计算除参数的不同质数的数量，并将根据此计数器显示一些消息。

## 向工作流添加流程图

打开 Workflow1.xaml 文件，将 Flowchart 活动（位于 Flowchart 选项卡中）拖动到设计图面上。此活动将显示一个简单的 Start 状态，表示此活动的入口点。

向工作流添加一个 Int32 输入参数，并将其命名为 NumberToTest。添加一个输出参数，并将其命名为 IsPrime。单击 Argument Type 列，在下拉列表中选择“Browse for Types”。将弹出一个新对话框。展开 <Current project> 节点及其子节点，直到找到 TestResult 节点，然后选择它并关闭对话框。如果您之前没有生成项目，则无法在那里找到 TestResult 类型。

算法将使用两个变量。添加类型为 Int32 的 divisorsCount 变量，以及另一个名为 primeDividers、类型为 Int32[] 的变量。对于后一个变量，从 Variable type 列中选择“Array of [T]”，然后从弹出的对话框中选择 Int32。

## 添加 FlowDecision 活动

将 FlowDecision 活动拖动到流程图中 Start 点下方。将其属性设置为以下值：

- Condition: NumberToTest > 1000000000
- FalseLabel: Testable
- TrueLabel: Too big to test

将两个 Assign 活动拖放到流程图中，并将其相应属性设置为以下值：

- (第一个活动) To: IsPrime; Value: TestResult.NotTested
- (第二个活动) To: IsPrime; Value: TestResult.Prime

现在，您可以在 Start 点、FlowDecision 和两个 Assign 活动之间绘制流程。当将鼠标移到 Start 点上方时，该活动的每一侧会出现四个控点。将鼠标移到 Start 点下方的控点上，单击鼠标，并将线拖动到 FlowDecision 活动上方。当 FlowDecision 所属的控点出现时，将鼠标按钮在其中一个控点上方释放。将绘制一条箭头，连接 Start 点与 FlowDecision。这就是在流程图的设计图面上绘制已放置活动之间连接的方式。

当将鼠标移到 FlowDecision 上方时，控点会显示其自身的标签（您之前已通过 FalseLabel 和 TrueLabel 属性设置它们）。将 Too big to test 标签与第一个 Assign 活动连接，然后将 Testable 标签与第二个 Assign 活动连接。

图 11-9 显示了 Flowchart 活动。您的绘图应具有类似的拓扑结构。

![](img/82380937858cf194794c233587bd3c1e_542_0.png)

图 11-9：FlowDecision 与 Start 点和两个 Assign 活动相连

现在，向流程图添加两个额外的 Assign 活动和三个额外的 WriteLine 活动。表 11-1 总结了如何设置它们的属性。

| 活动 | 属性值 |
| :--- | :--- |
| Assign | DisplayName: 初始化质数数组 |
| | To: primeDividers |
| | 值: {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31} |
| Assign | DisplayName: 重置计数器 |
| | To: divisorsCount |
| | 值: 0 |
| WriteLine | Text: "此数字只有一个质数除数!" |
| WriteLine | Text: "此数字必须是质数!" |
| WriteLine | Text: "此数字有多个质数除数!" |

## 添加 ForEach<T> 活动

将 ForEach<T> 活动添加到设计图面。此活动遍历元素集合。T 类型参数表示集合中元素的类型。默认情况下，它是 System.Int32，而现在您正好需要此类型。将此活动的 DisplayName 属性设置为“Check Each Divisor”。

将 FlowDecision 的 Testable 分支上的 Assign 活动连接到 Init Primes Array，然后将该活动连接到 Reset Counter，再将其连接到 Check Each Divisor。工作流的拓扑结构应类似于图 11-10。

![](img/82380937858cf194794c233587bd3c1e_543_0.png)

图 11-10：向工作流添加了更多活动

现在，双击 Check Each Divisor 活动以编辑其属性和嵌套活动。设计图面会发生变化并缩放到此活动。在设计窗格顶部，您可以看到 Workflow → Prime Number Test → Check Each Divisor 路径，指示您当前在工作流中的位置。

在 ForEach 标签附近的文本框中，将循环变量名设置为 divider，然后在下一个文本框中将集合表达式设置为 primeDividers。（您也可以通过 Values 属性设置后一个字段。）结果，此活动将遍历 primeDividers 的元素，并使当前值可通过 body 活动中的 divider 变量访问。

将 If 活动拖动到 ForEach 的主体中，并将 Condition 设置为 `(NumberToTest Mod divider = 0) And (NumberToTest < divider)`。此条件将检查 NumberToTest 是否可以被当前除数整除，且该数字本身不是除数（在后一种情况下，NumberToTest 是质数）。

将 Sequence 拖动到 If 活动的 Then 分支中，并向其主体添加两个 Assign 活动，属性如下：

- (第一个活动) To: IsPrime; Value: TestResult.NonPrime
- (第二个活动) To: divisorsCount; Value: divisorsCount + 1

Check Each Divisor 活动现在应类似于图 11-11。此活动将在 NumberToTest 不是质数时观察到这一点，并计算其不同质数除数的数量。

![](img/82380937858cf194794c233587bd3c1e_544_0.png)

图 11-11：Check Each Divisor 活动

## 添加 FlowSwitch 活动

返回 Prime Number Test 活动（单击设计器窗格顶部标记为 Flowchart 的相关链接）。从工具箱拖动一个 FlowSwitch 活动，并将其放置在 Check Each Divisor 和 WriteLine 活动之间的空白处。此活动是 C# 中 switch 语句（Visual Basic 中的 Case）的表示形式。在弹出的窗口中，保留默认 Value 为 Int32，然后将其 Expression 属性设置为 divisorsCount。此活动将根据此表达式的当前值进行分支。

将 Switch 连接到文本为“This number must be a prime Number”的 WriteLine。单击连接箭头并查看其属性。取消选中 IsDefaultCase 属性并将 Case 设置为 0。现在，将 Switch 连接到说“This number has only one prime divider”的 WriteLine 活动，并将链接的 Case 属性设置为 1。最后，将 Switch 连接到第三个 WriteLine 活动，在此情况下，保留 IsDefaultCase 属性被选中。结果，如果 divisorsCount 变量不同于 0 和 1，则执行此分支——此 WriteLine 活动。图 11-12 显示了完成的工作流。

![](img/82380937858cf194794c233587bd3c1e_545_0.png)

图 11-12：完成的工作流

## 运行流程图工作流

如清单 11-4 所示，更改 PrimeWorkflow 项目的 Program.cs 文件。

```
LISTING 11-4: Program.cs (PrimeWorkflow)
using System;
using System.Activities;
using System.Collections.Generic;

namespace PrimeWorkflow
{
    class Program
    {
        static void Main(string[] args)
        {
            var arguments = new Dictionary<string, object>
            {

```

