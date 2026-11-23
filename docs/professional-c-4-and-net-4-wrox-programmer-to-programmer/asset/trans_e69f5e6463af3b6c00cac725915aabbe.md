

```
assembly=System.Activities.Presentation"
>
<sap:ActivityDesigner.Resources>
    <sad:ArgumentToExpressionConverter x:Key="argConverter"/>
</sap:ActivityDesigner.Resources>
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
    <TextBlock Text="Message" Margin="0, 0, 5, 0" />
    <sap:ExpressionTextBox Expression="{Binding ModelItem.Message, Mode=TwoWay,
        Converter={StaticResource argConverter},
        ConverterParameter=In}"
        OwnerActivity="{Binding ModelItem}"/>
</Grid>
</sap:ActivityDesigner>
```

我们在文件中添加了一个新的命名空间 — System.Activities.Presentation.View。这包括用于在屏幕上的表达式与活动的 Message 属性之间进行转换的转换器 — 这就是 ArgumentToExpressionConverter，它已添加到 XAML 文件的资源中。

然后我们用 ExpressionTextBox 控件替换了标准 TextBox 控件。此控件允许用户输入表达式以及简单文本，因此 DebugWrite 活动可以包含一个结合运行工作流中多个值的表达式，而不仅仅是一个简单的文本字符串。做出这些更改后，该活动的行为更像内置活动。

## 自定义复合活动

使用活动时的一个常见需求是创建复合活动 — 即包含其他子活动的活动。您已经见过一些示例，例如 Pick 活动和 Parallel 活动。复合活动的执行完全取决于程序员 — 例如，您可以创建一个仅调度其一个子活动的随机活动，或者根据当前星期几跳过某些子活动的活动。最简单的执行模式是执行所有子活动，但作为开发者，您可以决定如何执行子活动以及您的活动何时完成。

我们创建的第一种复合活动是“重试”活动。尝试一个操作，如果失败，则在最终失败前重试若干次，这种情况非常常见。此活动的伪代码如下：

```
int iterationCount = 0;
bool looping = true;
while ( looping )
{
    try
    {
        // Execute the activity here
    }
    looping = false;
}
catch (Exception ex)
{
    iterationCount += 1;
    if ( iterationCount >= maxRetries )
    rethrow;
}
```

我们希望做的是将前面的代码复制为一个活动，并在注释所在位置插入我们希望执行的活动。您可能会考虑在自定义活动的 Execute 方法中完成所有这些操作。但是，还有另一种方法 — 您可以使用其他活动来编写整个逻辑。我们需要做的是创建一个自定义活动，其中包含一个“洞”，最终用户可以在其中放置要重试的活动，然后添加一个最大重试次数属性。以下代码展示了如何实现这一点。

```
public class Retry : Activity
{
    public Activity Body { get; set; }

    [RequiredArgument]
    public InArgument<int> NumberOfRetries { get; set; }

    public Retry()
    {
        Variable<int> iterationCount =
            new Variable<int> { "iterationCount", 0 };
        Variable<bool> looping = new Variable<bool> { "looping", true };

        this.Implementation = () =>
        {
            return new While
            {
                Variables = { iterationCount, looping },
                Condition = new VariableValue<bool>
                { Variable = looping },
                Body = new TryCatch
                {
                    Try = new Sequence
                    {
                        Activities =
                        {
                            this.Body,
                            new Assign
                            {
                                To = new OutArgument<bool> { looping },
                                Value = new InArgument<bool>
                                { Expression = false }
                            }
                        }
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
                                            To = new OutArgument<int>
                                            { Variable = iterationCount },
                                            Value = new InArgument<int>
                                            (ctx => iterationCount.Get(ctx) + 1)
                                        },
                                        new If
                                        {
                                            Condition = new InArgument<bool>
                                            (env => iterationCount.Get(env) >= NumberOfRetries.Get(env)),
                                            Then = new Rethrow()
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

呼！

首先，我们定义了 Activity 类型的 Body 属性 — 这将是在重试循环中执行的活动。然后我们定义了 RetryCount 属性，用于定义操作将尝试的次数。

此自定义活动直接继承自 Activity 类，并将实现作为函数提供。当包含此活动的工作流执行时，它将有效地执行该函数，从而提供与先前定义的伪代码类似的运行时执行路径。在构造函数中，我们创建活动使用的局部变量，然后构建一组与伪代码匹配的活动。此示例的代码也可在 04_CustomActivities 解决方案中找到。

从前面的内容，您还可以推断出可以在不使用 XAML 的情况下创建工作流 — 没有设计体验（也就是说，您无法拖放活动来生成代码）；但是，如果您更喜欢代码，那么没有理由不使用代码来代替 XAML。

现在您有了自定义复合活动，还需要定义一个设计器。这里需要的是一个带有占位符的活动，您可以将另一个活动拖放到其中。如果您查看其他标准活动，会发现有几个表现出类似行为，例如 If 和 Pick 活动。理想情况下，您希望该活动的工作方式与内置活动类似，因此是时候查看它们的实现了。

如果您使用 Reflector 在工作流库中查看，您会发现明显缺少任何设计器 XAML。这是因为它已作为一组资源编译到程序集中。您可以使用 Reflector 查看这些资源，但首先需要下载 BAML 查看器插件。它将反编译二进制 BAML 格式并生成文本，因此您可以使用它来查看标准活动使用的 XAML。要查找 BAML 查看器，请在线搜索 "Reflector BAML viewer"，您很快就会找到它。

在 Reflector 中加载该插件后，加载 System.Activities.Presentation 程序集，然后单击工具菜单上的 BAML Viewer 项。这将向您显示当前加载的程序集中所有 BAML 资源的列表，然后您可以查看适当的示例以查看一些示例 XAML。

![](img/70ec1e507fa16a933b9a183760a019c9_1382_0.png)

图 44-11

我使用这种方法了解了内置活动使用的 XAML，这帮助我构建了图 44-11 中所示的 Retry 活动示例。

此活动的关键是 WorkflowItemPresenter 类，它在 XAML 中用于定义子活动的占位符。定义如下：

```
<ns:WorkflowItemPresenter x:DefaultContainer="True"
 AllowItemType="x:Type sa:Activity"
 HintText="Drop an activity here" MinWidth="100" MinHeight="60"
 Item="{Binding Path=ModelItem.Body, Mode=TwoWay}"
 Grid.Column="1" Grid.Row="1" Margin="2">
```

