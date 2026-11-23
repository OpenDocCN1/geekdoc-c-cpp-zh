

```
return errorsForProperty;
}
private bool hasErrors = false;
public bool HasErrors
{
    get { return hasErrors; }
    protected set
    {
        if (SetProperty(ref hasErrors, value))
        {
            OnErrorsChanged(propertyName: null);
        }
    }
}

protected void OnErrorsChanged([CallerMemberName] string propertyName = null)
{
    var errorsChanged = ErrorsChanged;
    if (errorsChanged != null)
    {
        errorsChanged(this, new DataErrorsChangedEventArgs(propertyName));
    }
}
}
```

SomeDataWithNotifications 类是绑定到 XAML 代码的数据对象。
该类派生自基类 NotifyDataErrorInfoBase，以继承接口 INotifyDataErrorInfo 的实现。属性 Vall 会异步验证。在验证时，属性设置后会调用方法 CheckVall。该方法会对方法 ValidationSimulator.Validate 进行异步调用。调用该方法后，UI 线程可以返回去处理其他事件；一旦返回结果，如果返回了错误，就会调用基类的 SetError 方法。你可以轻松地将异步调用更改为调用 Web 服务或执行其他异步活动（代码文件 ValidationDemo/SomeDataWithNotifications.cs）：

```csharp
using System.Runtime.CompilerServices;
using System.Threading.Tasks;

namespace ValidationDemo
{
    public class SomeDataWithNotifications : NotifyDataErrorInfoBase
    {
        private int vall;
        public int Vall
        {
            get { return vall; }
            set
            {
                SetProperty(ref vall, value);
                CheckVall(vall, value);
            }
        }

        private async void CheckVall(int oldValue, int newValue,
            [CallerMemberName] string propertyName = null)
        {
            ClearErrors(propertyName);

            string result = await ValidationSimulator.Validate(newValue, propertyName);
            if (result != null)
            {
                SetError(result, propertyName);
            }
        }
    }
}
```

ValidationSimulator 的 Validate 方法在检查值之前会有三秒钟的延迟，如果值大于 50，则返回一条错误消息：

```csharp
public static class ValidationSimulator
{
    public static Task<string> Validate(int val,
        [CallerMemberName] string propertyName = null)
    {
        return Task<string>.Run(async () =>
        {
            await Task.Delay(3000);
            if (val > 50) return "bad value";
            else return null;
        });
    }
}
```

使用数据绑定时，只需将 ValidatesOnNotifyDataErrors 属性设置为 True，即可使用接口 INotifyDataErrorInfo 的异步验证（XAML 文件 ValidationDemo/NotificationWindow.xaml）：

```xml
<TextBox Grid.Row="0" Grid.Column="1" Text="{Binding Value, ValidatesOnNotifyDataErrors=True}" Margin="8" />
```

运行应用程序，输入错误后三秒钟，你可以看到文本框被默认的红色矩形框围住。以不同的方式显示错误信息可以采用你之前见过的相同方式——使用错误模板和访问验证错误的触发器。

## 自定义验证规则

要对验证进行更多控制，你可以实现一个自定义验证规则。实现自定义验证规则的类需要派生自基类 ValidationRule。在前两个示例中，也使用了验证规则。派生自抽象基类 ValidationRule 的两个类是 DataErrorValidationRule 和 ExceptionValidationRule。DataErrorValidationRule 通过设置属性 ValidatesOnDataErrors 来激活，并使用接口 IDataErrorInfo。ExceptionValidationRule 处理异常，并通过设置属性 ValidatesOnExceptions 来激活。

在以下示例中，实现了一个验证规则来验证正则表达式。类 RegularExpressionValidationRule 派生自基类 ValidationRule，并重写基类定义的抽象方法 Validate。通过该实现，使用命名空间 System.Text.RegularExpressions 中的 Regex 类来验证由 Expression 属性定义的表达式：

```csharp
public class RegularExpressionValidationRule : ValidationRule
{
    public string Expression { get; set; }
    public string ErrorMessage { get; set; }

    public override ValidationResult Validate(object value,
        CultureInfo cultureInfo)
    {
        ValidationResult result = null;
        if (value == null)
        {
            var regex = new Regex(Expression);
            bool isMatch = regex.IsMatch(value.ToString());
            result = new ValidationResult(isMatch, isMatch ? null : ErrorMessage);
            return result;
        }
    }
}
```

> 注意 正则表达式在第 9 章“字符串和正则表达式”中进行说明。

不再使用 Binding 标记扩展，现在绑定作为 TextBox.Text 元素的子元素进行。绑定对象定义了一个 Email 属性，该属性使用简单属性语法实现。UpdateSourceTrigger 属性定义何时更新源。更新源的可能选项如下：

- 属性值更改时，即用户输入的每个字符
- 失去焦点时
- 显式

ValidationRules 是 Binding 类的一个属性，包含 ValidationRule 元素。此处使用的验证规则是自定义类 RegularExpressionValidationRule，其中 Expression 属性设置为一个正则表达式，用于验证输入是否为有效的电子邮件地址；ErrorMessage 属性在 TextBox 中输入的数据无效时输出错误消息：

```xml
<Label Margin="5" Grid.Row="2" Grid.Column="0">Email:</Label>
<TextBox Margin="5" Grid.Row="2" Grid.Column="1">
    <TextBox.Text>
        <Binding Path="Email" UpdateSourceTrigger="LostFocus">
            <Binding.ValidationRules>
                <err:RegularExpressionValidationRule
                    Expression="^([\w-]+\.)*([\w-]+)@([\w-]+\.)+[a-zA-Z]{2,4}$"
                    ErrorMessage="[0-9]{3}[3] is not valid" />
            </Binding.ValidationRules>
        </Binding>
    </TextBox.Text>
</TextBox>
```

## 树视图

TreeView 控件用于显示层次结构数据。绑定到 TreeView 与你之前看到的 ListBox 绑定非常相似。不同之处在于层次结构数据的显示——可以使用 HierarchicalDataTemplate。

下一个示例显示层次结构和 DataGrid 控件。Formula1 示例数据库通过 ADO.NET Entity Framework 访问。使用的映射如图 36-16 所示。Race 类包含有关比赛日期的信息，并与 Circuit 类关联。Circuit 类包含有关国家和比赛赛道名称的信息。Race 还与 RaceResult 关联。RaceResult 包含有关 Racer 和 Team 的信息。

![](img/9fdff676649c44eb6299d9627f96c2c3_1199_0.png)

图 36-16

> 注意 ADO.NET Entity Framework 在第 33 章“ADO.NET Entity Framework”中进行介绍。

使用 XAML 代码声明一个 TreeView。TreeView 派生自基类 ItemsControl，可以使用 ItemsSource 属性绑定到列表。ItemsSource 绑定到数据上下文。数据上下文在代码隐藏文件中分配，如你接下来将看到的。当然，这也可以通过 ObjectDataProvider 完成。要为层次结构数据定义自定义显示，使用 HierarchicalDataTemplate 元素。此处的数据模板是使用 DataType 属性为特定数据类型定义的。第一个 HierarchicalDataTemplate 元素定义为 Country 类，并将 Country 类的 Name 属性定义为 ItemsSource 属性的模板属性，以将数据模板本身的数据绑定到数据层次结构中的下一级。如果 Championship 类的 Races 属性返回一个集合，则直接将 ItemsSource 属性绑定到 Races。但是，因为该属性返回一个 Lazy<T> 对象，因此绑定到 Races.Value。Lazy<T> 类的优势将在本章后面讨论。

第二个 HierarchicalDataTemplate 元素定义 P1Race 类的模板，并绑定该类的 Country 和 Date 属性。使用 Date 属性时，在绑定中定义了 StringFormat。层次结构的下一级是通过将 ItemsSource 绑定到 Results.Value 来定义的。

P1RaceResult 类没有子集合，因此层次结构在此处停止。对于此数据类型，定义了一个普通 DataTemplate 来绑定 Position、Racer 和 Car 属性（XAML 文件 Formula1Demo/TreeUC.xaml）：

```xml
<UserControl x:Class="Formula1Demo.TreeUC"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
```

