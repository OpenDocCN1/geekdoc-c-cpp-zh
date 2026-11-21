

这是一个异步方法，将向 Web 服务的 GET 操作发送请求，该操作接受 offset 和 count 参数。此方法的目的是检索一组客户并将其添加到 Customers 列表中。

- 9. 在 GetDataAsync 方法中，实现使用 Web 服务检索客户信息的逻辑，如下面粗体所示：

```csharp
public async Task GetDataAsync(int offset, int count)
{
    this.offset = offset;
    this.count = count;
    try
    {
        this.IsBusy = true;
        var response = await this.client.GetAsync($"api/customers?offset={offset}&count={count}");
        if (response.IsSuccessStatusCode)
        {
            var customersJsonString = await response.Content.ReadAsStringAsync();
            var customersData = JsonSerializer.Deserialize<List<Customer>>(customersJsonString, options);
            if (this.customers is null)
            {
                this.customers = customersData;
                this.customers.First();
            }
            else
            {
                this.customers.AddRange(customersData);
            }
        }
        else
        {
            this.LastError = response.ReasonPhrase;
        }
    }
    catch (Exception e)
    {
        this.LastError = e.Message;
    }
    finally
    {
        this.OnPropertyChanged(nameof(CustomerListCount));
        this.IsBusy = false;
    }
}
```

此代码的关键点如下：

- 将 ViewModel 类的状态设置为 Busy。此操作会导致页面显示 ProgressRing 控件。
- client 对象的 GetAsync 方法向 Web 服务发送 HTTP GET 请求。请求发送到 api/customers 终结点。请求的 offset 和 count 参数使用传递给 GetDataAsync 方法的值填充。
- 如果 client 对象的 GetAsync 方法成功，则 Web 服务返回的数据将从 JSON 字符串反序列化为 Customer 对象集合。
- 如果 customers 集合当前为 null，则将其分配为此 Customer 对象集合；否则，将此集合中的数据追加到 customers 集合。
- 如果发生错误，则将错误消息分配给 LastError 属性，该属性将在页面上显示。
- 在 finally 块中，重置 Busy 状态（ProgressRing 控件将消失），并更新记录计数以在页面底部应用栏中显示。

- 10. 在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件。
- 11. 在 MainPage 类旁边添加 BatchSize 常量。此值将用于指示每次从 Web 服务检索多少行。

```csharp
public sealed partial class MainPage : Page
{
    internal const int BatchSize = 100;
}
```

- 12. 在 MainPage 构造函数中，通过调用 GetDataAsync 方法填充 ViewModel 对象。将 offset 参数设置为 0（从开头开始），将 count 参数设置为 BatchSize。

```csharp
public MainPage()
{
    ...
    ViewModel viewModel = new ViewModel();
    ...
    = viewModel.GetDataAsync(0, BatchSize);
    this.DataContext = viewModel;
}
```

- 13. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。应用程序启动时，在检索数据期间，您应短暂地看到 ProgressRing 控件，然后第一个客户应出现。
- 14. 选择顶部应用栏中的按钮以在客户之间移动。请注意，底部应用栏中的计数指示您当前所在的行。

![](img/9e8943a8ec32fe260d556824a524bdf0_784_0.png)

- 15. 浏览完数据后，关闭应用并返回到 Visual Studio。

Customers 应用获取并显示前 100 个客户，但如果您想查看更多客户怎么办？在下一个练习中，您将向应用添加此功能。您可以使用 GetDataAsync 方法来实现此目的，并提供适当的 offset 来获取下一组客户。您还需要更新 UI 并添加一个 More 按钮。

## 显示更多客户并添加 More 按钮

- 1. 在“代码和文本编辑器”窗口中打开 ViewModel.cs 文件。
- 2. 将下面粗体显示的 MoreCustomers 和 Reset 命令添加到 ViewModel 类的命令列表中：

```csharp
public class ViewModel : INotifyPropertyChanged
{
    ...
    public Command LastCustomer { get; private set; }
    public Command MoreCustomers { get; private set; }
    public Command Reset { get; private set; }
    ...
}
```

- 3. 将下面显示的 More 方法添加到 ViewModel 类中，位于 Last 方法之后。此方法使用 GetDataAsync 方法从当前块记录的末尾获取下一组 count 条记录。该代码更新 ViewModel 对象的状态，以确保导航按钮继续正确运行：

```csharp
private async Task More()
{
    await this.GetDataAsync(this.offset + this.count, this.count);
    this.currentCustomer = this.customers.Count > offset ? offset : this.customers.Count - 1;
    this.OnPropertyChanged(nameof(Current));
    this.IsStart = this.currentCustomer == 0;
    this.IsAtEnd = (this.customers.Count == 0) || this.customers.Count - 1 == this.currentCustomer;
}
```

- 4. 在 ViewModel 构造函数中，初始化 MoreCustomers 命令以运行 More 方法。仅当有可用于检索数据的有效 HttpClient 对象时，才启用该命令。

```csharp
public ViewModel()
{
    ...
    this.LastCustomer = new Command(this.Last, ...);
    this.MoreCustomers = new Command(async () => await this.More(),
        () => this.client is not null);
    ...
}
```

- 5. 同样，初始化 Reset 命令以丢弃 Customers 集合中的现有数据，并再次获取第一组客户：

```csharp
public ViewModel()
{
    ...
    this.MoreCustomers = new Command(...);
    this.Reset = new Command(async () =>
    {
        this.customers = null!;
        await this.GetDataAsync(0, MainPage.BatchSize);
    }, () => this.client is not null);
    ...
}
```

- 6. 在“设计视图”窗口中打开 MainPage.xaml 文件。然后将以下 AppBarSeparator 和 AppBarButton 控件添加到 TopAppBar 控件的末尾。用户可以单击或轻触按钮以获取下一组客户，或将页面重置为原始状态。AppBarSeparator 将应用栏中的控件分组。

```xml
<Page.TopAppBar>
    <CommandBar>
        <AppBarButton x:Name="lastCustomer" .../>
        <AppBarSeparator/>
        <AppBarButton x:Name="more" Icon="More" Label="More"
            Command="{Binding Path=MoreCustomers}"/>
        <AppBarButton x:Name="reset" Icon="Rotate" Label="Reset"
            Command="{Binding Path=Reset}"/>
    </CommandBar>
</Page.TopAppBar>
```

- 7. 在调试模式下生成并运行应用程序。

顶部应用栏现在应包含 More 和 Reset 按钮。每次选择 More 时，将检索额外的 100 行。如果选择 Reset，则会丢弃现有的客户列表，并再次检索前 100 行。请注意，每次选择 More 时，底部应用栏中的计数都会更新以指示已检索了多少行。

![](img/9e8943a8ec32fe260d556824a524bdf0_786_0.png)

- 8. 返回到 Visual Studio 并停止调试。

## 在 Customers 应用中搜索数据

Customers 应用允许您浏览客户记录，但有时您需要更精细的功能来定位特定客户或一组客户。许多应用实现查询窗体（QBF）功能来满足此要求。使用 QBF，您在页面上的字段中输入搜索条件，然后选择“查找”按钮来查找所有匹配的行。AdventureWorks Web 服务通过您之前创建的 api/customers/find 终结点支持 QBF。在本节中，您将了解如何在 Customers 应用中实现 QBF。

最初，应用用于浏览数据。我将此称为 *浏览模式*。但是，QBF 要求您将应用置于另一种模式，为了讨论方便，我将其称为 *搜索模式*。在此模式下，页面数据会被清除，用户需要输入指示搜索条件的值。例如，用户可能在页面上的 FirstName 字段中输入 0%。当用户完成搜索条件的输入后，应用程序可以调用 Web 服务中的 api/customers/find 终结点来检索匹配客户列表，客户随后可以浏览该列表。

为了支持搜索，您需要添加指示页面处于浏览模式还是搜索模式的属性。在浏览模式下，用户可以使用 Next、Previous、First、Last、More 和 Reset 按钮在 customers 集合中导航。用户也可以请求进入搜索模式。在搜索模式下，页面会被清除。然后，用户可以输入用于查找匹配客户的数据，并选择“查找”按钮来实际查找数据。此时，应用返回到浏览模式，以允许用户检查数据。在以下练习中，您将实现浏览和搜索模式，并添加使用户能够搜索数据的按钮。

## 在 ViewModel 中实现浏览和搜索模式

- 1. 在 Customers 项目中，在“代码和文本编辑器”窗口中打开 ViewModel 类。
- 2. 将下面粗体显示的以下 Command 对象添加到 ViewModel 类顶部的列表中。这些命令将使用户能够进入浏览模式、运行查询并返回浏览模式，或者只是取消搜索模式：

```csharp
public int CurrentCustomerIndex { get => currentCustomer + 1; }
public Command SearchCustomers { get; private set; }
public Command RunQuery { get; private set; }
public Command CancelSearch { get; private set; }
public Command NextCustomer { get; private set; }
```

- 3. 在 Move 方法之后，添加下面显示的枚举和字段。枚举指定 ViewModel 支持的模式，EditMode 字段将指示当前模式：

```csharp
private enum EditMode { Browsing, Searching };
private EditMode editMode;
```

- 4. 在 EditMode 字段之后，添加以下 IsBrowsing 和 IsSearching 属性。这些属性获取和设置 ViewModel 的模式：

```csharp
public bool IsBrowsing
{
    get => this.editMode == EditMode.Browsing;
    private set
    {
        if (value)
        {
            this.editMode = EditMode.Browsing;
        }
        this.OnPropertyChanged(nameof(IsBrowsing));
        this.OnPropertyChanged(nameof(IsSearching));
    }
}
```

