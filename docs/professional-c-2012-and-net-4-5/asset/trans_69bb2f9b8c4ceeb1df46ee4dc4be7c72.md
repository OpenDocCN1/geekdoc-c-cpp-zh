

int iterationCount = 0;
bool looping = true;
while ( looping )
{
    try
    {
        // Execute the activity here
        looping = false;
    }
    catch ( Exception ex )
    {
        iterationCount += 1;
        if ( iterationCount >= maxRetries )
            rethrow;
    }
}

你需要将前面的代码复制为一个活动，并在注释所在位置插入你想要执行的活动。你可以考虑将所有这些都放在自定义活动的 Execute 方法中。但是，还有另一种方法：你可以使用其他活动来编写全部内容。创建一个自定义活动，其中包含一个“孔”，最终用户可以将要重试的活动放入其中，然后定义一个最大重试次数属性。下面的代码展示了如何做到这一点（代码文件 04_CustomActivities/Activities/Retry.cs）：

```
public class Retry : Activity
{
    public Activity Body { get; set; }

    [RequiredArgument]
    public InArgument<int> NumberOfRetries { get; set; }

    public Retry()
    {
        Variable<int> iterationCount =
            new Variable<int> ( "iterationCount", 0 );
        Variable<bool> looping = new Variable<bool> ( "looping", true );
        this.Implementation = () =>
        {
            return new While
            {
                Variables = { iterationCount, looping },
                Condition = new VariableValue<bool> { Variable = looping },
                Body = new TryCatch
                {
                    Try = new Sequence
                    {
                        Activities =
                        {
                            this.Body,
                            new Assign
                            {
                                To = new OutArgument<bool> ( looping ),
                                Value = new InArgument<bool> ( Expression = false )
                            }
                        },
                    },
                    Catches =
                    {
                        new Catch<Exception>
                        {
                            Action = new ActivityAction<Exception>
                            {
                                Handler = new Sequence
                                {
                                    Activities =
                                    {
                                        new Assign
                                        {
                                            To = new OutArgument<int>(iterationCount),
                                            Value = new InArgument<int>
                                            {
                                                (ctx => iterationCount.Get(ctx) + 1)
                                            }
                                        },
                                        new If
                                        {
                                            Condition = new InArgument<bool>
                                            {
                                                env => iterationCount.Get(env) >=
                                                NumberOfRetries.Get(env)
                                            },
                                            Then = new Sequence()
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
            };
        };
    }
}
```

哎呀！

首先，你定义了一个类型为 Activity 的 Body 属性，它是在重试循环中执行的活动。然后定义 RetryCount 属性，用于定义操作将尝试的次数。

这个自定义活动直接派生自 Activity 类，并以函数的形式提供实现。当执行包含此活动的工作流时，它实际上会执行该函数，从而提供与前面定义的伪代码类似的运行时执行路径。在构造函数中，创建活动使用的局部变量，然后构建一组与伪代码匹配的活动。此示例的代码也可在 04_CustomActivities 解决方案中找到。

从前面的代码可以推断，你可以在没有 XAML 的情况下创建工作流——没有设计体验（也就是说，你无法拖放活动来生成代码）。但是，如果你更喜欢代码，那么没有理由不使用代码而使用 XAML。

现在你有了自定义复合活动，还需要定义一个设计器。这里需要的是一个带有占位符的活动，你可以将另一个活动拖放到其中。如果你查看其他标准活动，会发现有几个表现出类似行为，例如 If 和 Pick 活动。理想情况下，你希望该活动的工作方式与内置活动类似，因此是时候查看它们的实现了。

如果你使用 Reflector 在工作流库内部查看，你会发现明显缺少任何设计器 XAML。这是因为它们已作为一组资源编译到程序集中。你可以使用 Reflector 查看这些资源，当前版本（v7.5）包括反编译 BAML 资源的功能，以便你可以读取它们。

在 Reflector 中，加载 System.Activities.Presentation 程序集，然后在树视图中导航到 Resources 节点并打开 System.Activities.Presentation.g.resources。这将向你展示当前加载的程序集中所有 BAML 资源的列表，然后你可以查看适当的示例来了解示例 XAML。

作者使用这种方法了解内置活动所使用的 XAML，这有助于构建图 45-11 中所示的 Retry 活动示例。

![](img/9fdff676649c44eb6299d9627f96c2c3_1471_0.png)

图 45-11

这个活动的关键是 WorkflowItemPresenter 类，它在 XAML 中用于定义子活动的占位符。定义如下：

```
<sap:WorkflowItemPresenter InDefaultContainer="True"
AllowedItemTypes="{x:Type sa:Activity}"
HintText="Drop an activity here" MinWidth="100" MinHeight="60"
Item="{Binding Path=ModelItem.Body, Mode=TwoWay}"
Grid.Column="1" Grid.Row="1" Margin="3">
```

此控件绑定到 Retry 活动的 Body 属性，而 HintText 定义了在控件中未添加子活动时显示的帮助文本。XAML 还包括一些用于显示设计器展开或收缩版本的样式——这确保了活动的工作方式与内置活动相同。此示例的所有代码和 XAML 均可在 04_CustomActivities 解决方案中找到。

## 工作流

到目前为止，本章一直专注于活动，但尚未讨论工作流。工作流只是活动列表，实际上工作流只是另一种类型的活动。使用此模型简化了运行时引擎，因为引擎只需要知道如何执行一种类型的对象——即任何派生自 Activity 类的对象。

你已经见过 WorkflowInvoker 类，它可以同步执行工作流，但如前所述，这只是执行工作流的一种方式。有三种不同的执行工作流的选项，每种都有不同的功能。在深入了解其他执行工作流的方法之前，你必须深入研究参数和变量。

## 参数和变量

工作流可以被视为一个程序，而任何编程语言的一个方面是能够创建变量并将参数传入和传出该程序。自然地，WF 支持这两种结构，本节将向你展示如何定义参数和变量。

首先，假设工作流处理保险单，因此可能传递给工作流的参数是保单 ID。要定义工作流的参数，需要进入设计器并单击左下角的 Arguments 按钮。这将显示为工作流定义的参数列表，如图 45-12 所示，在这里你也可以添加自己的参数。

| 名称 | 方向 | 参数类型 | 默认值 |
|---|---|---|---|
| PolicyId | In | Int32 | 输入 VB 表达式 |
| 创建参数 | | | |

图 45-12

要定义参数，需要指定名称、方向（可以是 In、Out 或 InOut）以及该参数的数据类型。你可以选择性地指定默认值，如果未提供参数，将使用该默认值。

参数的方向用于定义该参数是作为工作流的输入、工作流的输出，还是在 InOut 方向的情况下同时作为输入和输出。

本章的第一部分描述了使用 WorkflowInvoker 类执行工作流。你可以使用 Invoke 方法的多个重载将参数传递给工作流。它们作为名称/值对的字典传递，名称必须与参数的名称完全匹配——此匹配是

