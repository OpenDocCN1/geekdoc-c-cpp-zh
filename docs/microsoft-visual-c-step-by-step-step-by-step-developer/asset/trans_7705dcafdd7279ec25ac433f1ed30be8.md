

这段代码创建一个字符串列表，包含客户可以拥有的有效头衔。然后代码将两个标题 ComboBox 控件的 ItemsSource 属性设置为引用此列表。（请记住，每个视图都有一个 ComboBox 控件。）

![](img/9e8943a8ec32fe260d556824a524bdf0_726_0.png)

> 注意 在商业应用中，您最有可能从数据库或其他数据源（而不是像本示例中那样的硬编码列表）检索 ComboBox 控件显示的值列表。

此代码的位置很重要。它必须在设置 MainPage 窗体 DataContext 属性的语句之前运行，因为正是该语句触发窗体上控件的数据绑定。

- 3. 在设计视图窗口中显示 MainPage.xaml 文件。
- 4. 修改标题和 cTitle ComboBox 控件的 XAML 标记，如下所示（粗体部分）：

```
<Grid x:Name="customersTabularView" ...>
    ...
    <ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" ...
        SelectedValue="{Binding Title, Mode=TwoWay}">
    </ComboBox>
    ...
</Grid>
<Grid x:Name="customersColumnarView" ...>
    ...
    <ComboBox Grid.Row="1" Grid.Column="1" x:Name="cTitle" ...
        SelectedValue="{Binding Title, Mode=TwoWay}">
    </ComboBox>
</Grid>
```

请注意，每个控件的 ComboBoxItem 元素列表已被删除，并且 SelectedValue 属性已配置为使用与 Customer 对象中的 Title 字段进行数据绑定。

- 5. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。
- 6. 验证客户头衔的值是否显示正确（应为 Mr）。选择 ComboBox 控件的下拉箭头，并验证其是否包含 Mr、Mrs、Ms 和 Miss 的值。
- 7. 调整窗口大小以在窄视图中显示应用程序，并执行相同的检查。请注意，您可以更改头衔，当切换回宽视图时，将显示新头衔。
- 8. 返回 Visual Studio 并停止调试。

## 创建 ViewModel

您现在已了解如何配置数据绑定以将数据源连接到用户界面中的控件，但您一直使用的数据源非常简单，仅包含单个客户。在现实世界中，数据源可能要复杂得多，包含不同类型对象的集合。

请记住，在 MVVM 术语中，数据源通常由模型提供，UI（视图）仅通过 ViewModel 对象间接与模型通信。这种方法的原理是，模型和显示模型提供的数据的视图应该相互独立；如果修改了用户界面，您不应该更改模型，同样，如果底层模型发生更改，也不应该调整 UI。

ViewModel 在视图和模型之间提供连接，还为应用程序实现业务逻辑。同样，此业务逻辑应与视图和模型相互独立。ViewModel 通过实现命令集合将业务逻辑公开给视图。UI 可以根据用户在应用程序中的导航方式触发这些命令。

在以下练习中，您将通过实现包含 Customer 对象列表的模型以及创建提供命令的 ViewModel 来扩展 Customers 应用程序，用户可以使用这些命令在视图中在客户之间移动。

## 创建用于管理客户信息的 ViewModel

- 1. 打开 Customers 解决方案，它位于您的“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 26\\ViewModel 文件夹中。此项目包含上一组练习中 Customers 应用程序的完成版本；如果您愿意，可以继续使用自己的项目版本。
- 2. 在“解决方案资源管理器”中，右键单击 Customers 项目，指向“添加”，然后选择“类”。
- 3. 在“添加新项 – Customers”对话框中，在“名称”框中键入 ViewModel.cs，然后选择“添加”。

您将使用此类提供一个包含 Customer 对象集合的基本 ViewModel。用户界面将绑定到此 ViewModel 公开的数据。

- 4. 在显示 ViewModel.cs 文件的“代码和文本编辑器”窗口中，将类标记为 public，并将以下示例中粗体显示的代码添加到 ViewModel 类中：

```
public class ViewModel
{
    private List<Customer> customers;

    public ViewModel()
    {
        this.customers = new List<Customer>()
        new Customer
        {
            CustomerID = 1,
            Title = "Mr.",
            FirstName="John",
            LastName="Sharp",
            EmailAddress="john@contoso.com",
            Phone="111-1111"
        },
        new Customer
        {
            CustomerID = 2,
            Title = "Mrs.",
            FirstName="Diana",
            LastName="Sharp",
            EmailAddress="diana@contoso.com",
            Phone="111-1112"
        },
        new Customer
        {
            CustomerID = 3,
            Title = "Ms.",
            FirstName="Francesca",
            LastName="Sharp",
            EmailAddress="frankie@contoso.com",
            Phone="111-1113"
        }
    }
}
```

ViewModel 类使用 List<Customer> 对象作为其模型，构造函数用一些示例数据填充此列表。严格来说，此数据应保存在单独的 Model 类中，但为了本练习的目的，我们将使用这些示例数据。

- 5. 将以下代码中粗体显示的私有变量 currentCustomer 添加到 ViewModel 类，并在构造函数中将此变量初始化为零：

```
class ViewModel
{
    private List<Customer> customers;
    private int currentCustomer;

    public ViewModel()
    {
        this.currentCustomer = 0;
        this.customers = new List<Customer>
        {
            ...
        }
    }
}
```

ViewModel 类将使用此变量来跟踪视图当前正在显示哪个 Customer 对象。

- 6. 将此处粗体显示的 Current 属性添加到 ViewModel 类中，位于构造函数之后：

```
class ViewModel
{
    ...
    public ViewModel()
    {
        ...
    }

    public Customer Current
    {
        get => this.customers.Count > 0 ? this.customers[currentCustomer] : null;
    }
}
```

Current 属性提供对模型中当前 Customer 对象的访问。如果没有客户，它将返回 null 对象。

> 注意 提供对数据模型的受控访问是良好做法；只有 ViewModel 应该能够修改模型。但是，此限制并不妨碍视图更新 ViewModel 呈现的数据；它只是无法切换模型并使其引用不同的数据源。

- 7. 在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件。
- 8. 在 MainPage 构造函数中，删除创建 Customer 对象的代码，并将其替换为创建 ViewModel 类实例的语句。更改设置 MainPage 对象 DataContext 属性的语句，使其引用新的 ViewModel 对象，如下所示（粗体部分）：

```
public MainPage()
{
    ...
    this.Title.ItemsSource = titles;
    ViewModel = new ViewModel();
    this.DataContext = viewModel;
}
```

- 9. 在设计视图窗口中打开 MainPage.xaml 文件。
- 10. 在 XAML 窗格中，修改 TextBox 和 ComboBox 控件的数据绑定，以通过 ViewModel 呈现的 Current 对象引用属性，如以下代码中粗体所示：

```
<Grid x:Name="customersTabularView" ...>
    <TextBox Grid.Row="1" Grid.Column="1" x:Name="id" ...
        Text="{Binding Current.CustomerID, Mode=TwoWay}" .../>
    <TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" ...
        Text="{Binding Current.FirstName, Mode=TwoWay}" .../>
    <TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" ...
        Text="{Binding Current.LastName, Mode=TwoWay}" ... />
    <ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" ...
        SelectedValue="{Binding Current.Title, Mode=TwoWay}" />
    ...
    <TextBox Grid.Row="3" Grid.Column="3" ... x:Name="email" ...
        Text="{Binding Current.EmailAddress, Mode=TwoWay}" ... />
    ...
    <TextBox Grid.Row="5" Grid.Column="3" ... x:Name="phone" ...
        Text="{Binding Current.Phone, Mode=TwoWay}" ... />
</Grid>
```

```
<Grid x:Name="customersColumnarView" Margin="20,10,20,10" ...>
    <TextBox Grid.Row="0" Grid.Column="1" x:Name="cid" ...
        Text="{Binding Current.CustomerID, Mode=TwoWay}" ... />
    <TextBox Grid.Row="2" Grid.Column="1" x:Name="firstName" ...
        Text="{Binding Current.FirstName, Mode=TwoWay}" ... />
    <TextBox Grid.Row="3" Grid.Column="1" x:Name="lastName" ...
        Text="{Binding Current.LastName, Mode=TwoWay}" ... />
    <ComboBox Grid.Row="1" Grid.Column="1" x:Name="title" ...
        SelectedValue="{Binding Current.Title, Mode=TwoWay}" />
    ...
    <TextBox Grid.Row="4" Grid.Column="1" ... x:Name="email" ...
        Text="{Binding Current.EmailAddress, Mode=TwoWay}" ... />
    ...
    <TextBox Grid.Row="5" Grid.Column="1" ... x:Name="phone" ...
        Text="{Binding Current.Phone, Mode=TwoWay}" ... />
</Grid>
```

- 11. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。
- 12. 验证应用程序是否显示 John Sharp（客户列表中的第一个客户）的详细信息。更改客户的详细信息并在视图之间切换，以证明数据绑定仍然正常工作。
- 13. 返回 Visual Studio 并停止调试。

ViewModel 通过 Current 属性提供对客户信息的访问，但目前，它不提供在客户之间导航的方式。您可以实现递增和递减 currentCustomer 变量的方法，以便 Current 属性检索不同的客户，但应以不将视图与 ViewModel 绑定的方式执行此操作。

最常被接受的技术是使用命令模式。在此模式中，ViewModel 以命令形式公开视图可以调用的方法。诀窍是避免在视图的代码中显式按名称引用这些方法。为此，XAML 使您能够以声明方式将命令绑定到 UI 中控件触发的操作，您将在下一节的练习中看到这一点。

