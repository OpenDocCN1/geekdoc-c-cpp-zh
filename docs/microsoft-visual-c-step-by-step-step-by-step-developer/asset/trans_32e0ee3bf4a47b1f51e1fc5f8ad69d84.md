

```csharp
public bool IsSearching
{
    get => this.editMode == EditMode.Searching;
    private set
    {
        if (value)
        {
            this.editMode = EditMode.Searching;
        }
        this.OnPropertyChanged(nameof(IsBrowsing));
        this.OnPropertyChanged(nameof(IsSearching));
    }
}
```

- 5. 在 IsSearching 属性之后，添加接下来所示的 CanBrowse 和 CanSearch 属性。这些属性检查 ViewModel 的模式以及 Customers 集合是否有效：

```csharp
public bool CanBrowse
{
    get => this.IsBrowsing &&
           this.client is not null;
}

private bool CanSearch
{
    get => this.IsSearching;
}
```

> 注意 严格来说，CanSearch 属性是多余的，因为它只是返回 IsSearching 属性返回的值。但是，保持 ViewModel 中的属性正交是良好的做法，因为这有助于在以后维护代码时使意图更加清晰。

- 6. 在 ViewModel 构造函数中，初始化 SearchCustomers、RunQuery 和 CancelSearch 命令。Search、View 和 Cancel 是你将要创建的方法。请注意，只有当 ViewModel 处于适当模式时，命令才会启用。

```csharp
public ViewModel()
{
    ...this.IsAtEnd = false;
    this.SearchCustomers = new Command(this.Search,
        () => this.CanBrowse);
    this.RunQuery = new Command(this.View,
        () => this.CanSearch);
    this.CancelSearch = new Command(this.Cancel,
        () => this.CanSearch);
    this.NextCustomer = new Command(this.Next,
        () => this.customers is not null && this.customers.Count > 1 && this.IsAtEnd);
    ...
}
```

- 7. 更新 NextCustomer、PreviousCustomer、FirstCustomer、LastCustomer、MoreCustomers 和 Reset 命令，使它们仅在 ViewModel 处于浏览模式时启用：

```csharp
this.NextCustomer = new Command(this.Next,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 1 && this.IsAtEnd);
this.PreviousCustomer = new Command(this.Previous,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtStart);
this.FirstCustomer = new Command(this.First,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtStart);
this.LastCustomer = new Command(this.Last,
    () => this.CanBrowse &&
    this.customers is not null && this.customers.Count > 0 && this.IsAtEnd);
this.MoreCustomers = new Command(async () => await this.More(),
    () => this.CanBrowse && this.client is not null);
this.ResetCommand = new Command(async () =>
{
    this.customers = null!;
    await this.GetDataAsync(0, MainPage.BatchSize);
}, () => this.CanBrowse && this.client is not null);
```

- 8. 创建接下来所示的 FindCustomersAsync 方法。将此方法添加到 ViewModel 类中，位于构造函数之后：

```csharp
public async Task FindCustomersAsync(Customer pattern)
{
    try
    {
        this.IsBusy = true;
        var response = await this.client.GetAsync(
            $"api/customers/find?title={pattern.Title ?? \"\"}" +
            $"&firstName={pattern.FirstName ?? \"\"}&lastName={pattern.LastName ?? \"\"}" +
            $"&email={pattern.EmailAddress ?? \"\"}&phone={pattern.Phone ?? \"\"}");
        if (response.IsSuccessStatusCode)
        {
            var customersJsonString = await response.Content.ReadAsStringAsync();
            customers = JsonSerializer.Deserialize<List<Customer>>(customersJsonString,
            options);
            this.First();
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
    }
}
```

此方法与您之前实现的 GetDataAsync 方法类似。主要区别如下：

- 此方法将 Customer 对象作为其参数。该对象将包含用户提供的搜索条件。

- 代码调用 HttpClient 对象的 GetAsync 方法，向 Web 服务的 /api/customers/find 终结点发送请求。传递给请求的参数从 Customer 对象中检索。如果任何字段为 null，则改为发送通配符字符 %。

- 9. 在 FindCustomersAsync 方法之后，按如下定义 Search 方法：

```csharp
private void Search()
{
    Customer searchPattern = new Customer { CustomerID = 0 };
    this.customers.Insert(currentCustomer, searchPattern);
    this.IsSearching = true;
    this.OnPropertyChanged(nameof(Current));
}
```

此方法创建一个新的 Customer 对象，并在将 ViewModel 置于搜索模式之前将其设为 Customers 列表中的当前客户。此操作会导致客户在页面上显示。然后，用户可以使用页面提供值并填充 Customer 对象。

- 10. 在 Search 方法之后，创建接下来所示的 View 方法：

```csharp
private void View()
{
    _ = FindCustomersAsync(Current);
    this.IsBrowsing = true;
    this.LastError = String.Empty;
}
```

此代码使用用户在其中输入搜索条件的 Customer 对象调用 FindCustomersAsync 方法。然后，ViewModel 重新置于浏览模式，以使用户能够查看结果。

- 11. 在 View 方法之后添加 Cancel 方法：

```csharp
private void Cancel()
{
    this.customers.Remove(this.Current);
    this.OnPropertyChanged(nameof(Current));
    this.IsBrowsing = true;
    this.LastError = String.Empty;
}
```

Cancel 方法从 Customers 集合中删除正在用于输入搜索条件的 Customer 对象，并将 ViewModel 重新置于浏览模式。

- 12. 重新生成解决方案。它应该在没有任何错误或警告的情况下编译。

最后阶段是更新用户界面，并在应用栏中添加按钮，以在搜索模式和浏览模式之间切换。

## 更新用户界面

- 1. 在设计视图窗口中打开 MainPage.xaml 文件，并移动到页面末尾附近的 Page.TopAppBar 控件。

- 2. 将接下来所示的 AppBarButton 控件和 AppBarSeparator 添加到 CommandBar 控件的开头。AppBarButton 控件连接到 ViewModel 对象中的 Command 对象。

```xml
<Page.TopAppBar>
<CommandBar>
<AppBarButton x:Name="searchCustomers" Icon="Find"
Label="Search" Command="{Binding Path=SearchCustomers}" />
<AppBarButton x:Name="runQuery" Icon="View"
Label="View Results" Command="{Binding Path=RunQuery}" />
<AppBarButton x:Name="cancelSearch" Icon="Cancel"
Label="Cancel" Command="{Binding Path=CancelSearch}" />
<AppBarSeparator />
<...>
</CommandBar>
</Page.TopAppBar>
```

- 3. 在“调试”菜单上，选择“开始调试”。

- 4. 当应用启动时，在顶部应用栏中，选择“搜索”按钮（带有放大镜图标的那个）。请注意，除了“查看结果”和“取消”按钮外，所有按钮都已禁用。

![](img/9e8943a8ec32fe260d556824a524bdf0_791_0.png)

- 5. 在“名”字段中，键入 o%。此模式匹配名中第二个字母为 o 的所有客户。

- 6. 按 Tab 键切换到“姓”字段。然后，在应用栏中，选择“搜索”按钮。查询应返回 136 行。您可以使用“下一条”、“上一条”、“第一条”和“最后一条”按钮浏览匹配的客户。

![](img/9e8943a8ec32fe260d556824a524bdf0_792_0.png)

> 注意 在选择“搜索”之前，从“名”字段切换焦点非常重要。如果不离开该字段，页面不会将文本注册为已更改，查询将改为搜索所有记录，返回 840 行。但是，有方法可以绕过此功能。例如，您可以使用 TextChanging 事件捕获字段中发生的每次按键。但是，此技术超出了本章的范围。

- 7. 再次选择“搜索”，并在多个字段中输入搜索条件。当您选择“查看结果”时，只会返回匹配所有字段的记录。

- 8. 再次选择“搜索”，然后选择“取消”。页面应返回到浏览模式。

- 9. 完成后，关闭应用并返回到 Visual Studio。

## 通过 REST Web 服务插入、更新和删除数据

除了让用户能够查询和显示数据之外，许多应用还允许用户插入、更新和删除信息。ASP.NET Web API 实现了一个模型，该模型通过使用 HTTP PUT、POST 和 DELETE 请求来支持这些操作。通常，PUT 请求

