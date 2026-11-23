

包含活动的程序集所在位置。程序集中的所有活动都将添加到工具箱中。目前，该活动完全可用；但是，还有几个方面需要解决，以使其更加用户友好。如前一章中所见的 CodeActivity，它有一些强制属性，如果未定义，会在设计图面上产生错误图标。要使你的活动表现出相同的行为，你需要构建一个从 ActivityValidator 派生的类，并将此类与你的活动关联。

![](img/70ec1e507fa16a933b9a183760a019c9_1824_0.png)

## 活动验证

当活动放置到设计图面上时，工作流设计器会查找该活动上的特性，该特性定义用于对该活动执行验证的类。要验证你的活动，你需要检查 Message 属性是否已设置。

自定义验证器会接收活动实例，并由此你可以确定哪些强制属性（如果有）未被定义，并向设计器使用的 ValidationErrorCollection 添加错误。然后由工作流设计器读取此集合，集合中发现的任何错误都会导致向活动添加图标，并可选择将每个错误链接到需要关注的属性。

```
using System;
using System.Workflow.ComponentModel.Compiler;
namespace SimpleActivity
{
    public class WriteLineValidator : ActivityValidator
    {
        public override ValidationErrorCollection Validate(
            ValidationManager manager, object obj)
        {
            if (null == manager)
                throw new ArgumentNullException("manager");
            if (null == obj)
                throw new ArgumentNullException("obj");
            ValidationErrorCollection errors = base.Validate(manager, obj);
            // Coerce to a WriteLineActivity
            WriteLineActivity act = obj as WriteLineActivity;
            if (null != act)
            {
                if (null != act.Parent)
                {
                    // Check the Message property
                    if (string.IsNullOrEmpty(act.Message))
                        errors.Add(ValidationError.GetNotSetValidationError("Message"));
                }
            }
            return errors;
        }
    }
}
```

设计器在活动的任何部分更新时以及活动被拖放到设计图面上时会调用 Validate 方法。设计器调用 Validate 方法，并将活动作为未类型化的 obj 参数传递。在此方法中，首先验证传入的参数，然后调用基类 Validate 方法以获取 ValidationErrorCollection。虽然在这里并非严格必要，但如果你从具有一系列也需要验证的属性的活动派生，调用基类方法将确保这些属性也被检查。

然后，代码将传入的 obj 参数强制转换为 WriteLineActivity 实例，并检查活动是否有父级。此测试是必要的，因为 Validate 函数在编译活动期间被调用（如果该活动位于工作流项目或活动库中），此时尚未定义父活动。如果没有此检查，你将无法实际生成包含活动和验证器的程序集。如果项目类型是类库，则不需要此额外步骤。

最后一步是检查 Message 属性是否已设置为非空字符串的值。这使用了 ValidationError 类的静态方法，用于构造指定属性未定义的错误。

要为你的 WriteLineActivity 添加验证支持，最后一步是向活动添加 ActivityValidation 特性，如以下代码片段所示：

```
[ActivityValidation(typeof(WriteLineValidator))]
public class WriteLineActivity : Activity
{
}
```

如果编译应用程序，然后将 WriteLineActivity 拖放到工作流上，你应该会看到一个验证错误，如图 57-9 所示；单击此错误将带你进入属性网格中的该属性。

如果为 Message 属性输入一些文本，验证错误将被删除，然后你可以编译并运行应用程序。

现在你已完成活动验证，接下来要做的是更改活动的呈现行为，为该活动添加填充颜色。为此，你需要定义 ActivityDesigner 类和 ActivityDesignerTheme 类，如下一节所述。

![](img/70ec1e507fa16a933b9a183760a019c9_1825_0.png)

## 主题和设计器

活动的屏幕呈现是通过使用 ActivityDesigner 类执行的，该类也可以使用 ActivityDesignerTheme。

主题类用于对工作流设计器中活动的呈现行为进行简单更改：

```
public class WriteLineTheme : ActivityDesignerTheme
{
    // <summary>
    // Construct the theme and set some defaults
    // </summary>
    // <param name="theme">Workflow theme</param>
    public WriteLineTheme(WorkflowTheme theme)
        : base(theme)
    {
        this.BackColorStart = Color.Yellow;
        this.BackColorEnd = Color.Orange;
        this.BackgroundStyle = LinearGradientMode.ForwardDiagonal;
    }
}
```

主题派生自 ActivityDesignerTheme，其构造函数接收一个 WorkflowTheme 参数。在构造函数中，设置活动的起始颜色和结束颜色，然后定义一个线性渐变画笔，用于绘制背景。

设计器类用于重写活动的呈现行为。在此情况下，无需重写，因此以下代码足够了：

```
[ActivityDesignerTheme(typeof(WriteLineTheme))]
public class WriteLineDesigner : ActivityDesigner
{
}
```

请注意，主题已通过 ActivityDesignerTheme 特性与设计器关联。

最后一步是使用设计器特性装饰活动：

```
[ActivityValidator(typeof(WriteLineValidator))]
public class WriteLineActivity : Activity
{
}
```

设置这些后，活动将如图 57-10 所示呈现。

![](img/70ec1e507fa16a933b9a183760a019c9_1826_0.png)

添加设计器和主题后，活动现在看起来更加专业。主题上还有许多其他属性可用——例如用于呈现边框的画笔、边框颜色和边框样式。

通过重写 ActivityDesigner 类的 OnPaint 方法，你可以完全控制活动的呈现。请务必在此保持克制，因为你可能会过度发挥，创建一个与工具箱中任何其他活动都不相似的活动。

ActivityDesigner 类上的另一个有用重写是 Verbs 属性。这允许你向活动的上下文菜单添加菜单项。ParallelActivity 的设计器使用它将“添加分支”菜单项插入到活动的上下文菜单以及工作流菜单中。你还可以通过重写设计器的 PreFilterProperties 方法来更改活动公开的属性列表——这就是 CallExternalMethodActivity 的方法参数如何显示到属性网格中的方式。如果你需要对设计器进行此类扩展，应该运行 Red Gate 的 Reflector（可从 http://reflector.red-gate.com 获得），并将工作流程序集加载到其中，以查看 Microsoft 如何定义某些扩展属性。

此活动几乎完成了，但现在你需要定义呈现活动时使用的图标，以及与活动关联的工具箱项。

## ActivityToolboxItem 和图标

要完成自定义活动，你需要添加一个图标。你可以选择创建一个从 ActivityToolboxItem 派生的类，用于在 Visual Studio 的工具箱中显示活动时使用。

![](img/70ec1e507fa16a933b9a183760a019c9_1826_1.png)

要为活动定义图标，请创建一个 16x16 像素的图像并将其包含在项目中。包含后，将图像的生成操作设置为嵌入资源。这将把图像包含在程序集的清单资源中。你可以向项目中添加一个名为 Resources 的文件夹，如图 57-11 所示。

