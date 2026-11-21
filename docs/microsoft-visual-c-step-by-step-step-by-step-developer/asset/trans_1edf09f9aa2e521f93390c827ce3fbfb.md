

- 8. POST、PUT 和 DELETE 按钮允许你针对 Web 服务测试插入、更新和删除操作。随意尝试这些按钮。

- 9. 完成后，关闭 Web 浏览器，关闭“调试控制台”窗口，然后返回到 Visual Studio。

即便如此，虽然 Web API 功能完全正常，但它并不是最具可扩展性的服务。例如，如果你的数据库包含数千个客户，你真的希望 GET 操作检索所有客户吗？这可能需要时间并消耗大量资源。在这种情况下，大多数现代应用程序会每次分块检索数据，每块大约 100 行。用户仍然可以根据需要获取和浏览每一行，但如果他们真的只对前几十行感兴趣，那么检索每个客户就是一种浪费。

此外，Web API 允许用户使用客户 ID 搜索客户，但在许多情况下，按其他属性（例如姓名甚至电子邮件地址）检索客户会更有用。在接下来的练习中，你将修改 Web API 以满足这些要求。

## 检索客户数据块

- 1. 在 CustomersController.cs 文件中，查找 GetCustomers 方法。

- 2. 将此方法的签名更改为接受两个参数：偏移量和计数。该方法将从数据库中偏移量行开始检索 count 个客户。

```
[HttpGet]
public async Task<ActionResult<IEnumerable<CustomerModel>>> GetCustomers(
    int offset, int count)
{
    ...
}
```

- 3. 如下所示，修改方法体中的代码（加粗部分）：

```
[HttpGet]
public async Task<ActionResult<IEnumerable<CustomerModel>>> GetCustomers(
    int offset, int count)
{
    if (offset < 0 || count < 0)
    {
        return BadRequest();
    }

    return await context.Customers.
        OrderBy(r => r.CustomerID).
        Skip(offset).
        Take(count).ToListAsync();
}
```

这段代码会快速检查偏移量和计数值是否为负数。如果参数有效，该方法将使用 Entity Framework 检索数据。Skip 方法会跳过指定的行数，而 Take 方法会获取所需的行。关系型数据库（例如 SQL Server）中行的存储顺序不一定有保障，因此从位置 offset 开始检索 count 行可能会返回一组随机的客户。为解决此问题，OrderBy 方法会先确保数据按 CustomerID 排序。

## 实现增强搜索

- 1. 在 CustomersController 类中创建另一个名为 FindCustomers 的方法。该方法应返回客户列表，并接受一组定义搜索条件的参数。该方法将返回匹配这些条件的所有客户。搜索条件的默认值为 %。此字符是 SQL 通配符字符。如果用户省略任何参数，则将其视为匹配任何值。

```
// GET: api/Customers/find
[HttpGet("find")]
public async Task<ActionResult<IEnumerable<CustomerModel>>> FindCustomers(
    string title = "%", string firstName = "%", string lastName = "%",
    string email = "%", string phone = "%")
{
```

请注意，该函数具有相对 URL 为 "find" 的 HttpGet 特性。用户通过在 Web 服务中使用 api/Customers/find 地址来调用此函数。

- 2. 将以下加粗代码添加到 FindCustomers 方法的方法体中：

```
public async Task<ActionResult<IEnumerable<CustomerModel>>> FindCustomers(
    string title = "%", string firstName = "%", string lastName = "%",
    string email = "%", string phone = "%")
{
    var query = from c in context.Customers
                where EF.Functions.Like(c.Title, title) &&
                EF.Functions.Like(c.FirstName, firstName) &&
                EF.Functions.Like(c.LastName, lastName) &&
                EF.Functions.Like(c.EmailAddress, email) &&
                EF.Functions.Like(c.Phone, phone)
                select c;
    return await query.ToListAsync();
}
```

这段代码运行一个 LINQ 查询，该查询使用 Entity Framework 库提供的静态 Like 函数来查找与作为参数传递的条件匹配的所有行。Like 函数是 Entity Framework 库中静态 EF 类的一部分。

- 3. 在“生成”菜单上，选择“重新生成解决方案”。验证 Web 服务在没有任何错误或警告的情况下重新生成。

- 4. 在“解决方案资源管理器”中，右键单击 AdventureWorksService 项目，指向“调试”，然后选择“启动新实例”。

- 5. 当 Swagger 页面出现时，选择 /api/Customers 操作的 GET 按钮，然后选择“试用”。

- 6. 将 offset 参数设置为 10，将 count 参数设置为 5。然后选择 **执行**。该操作应返回五个客户。

- 7. 向下滚动 Swagger 页面，为 /api/Customers/find 操作选择 **GET**，然后选择 **试用**。

- 8. 在 firstName 字段中键入 **O%**，在 lastName 字段中键入 **%a%**，将其他字段保留在默认值 (%)，然后选择 **执行**。此搜索应返回所有名字以 O 开头且姓氏中某处包含 **a** 的客户。该查询应返回三个客户，其 ID 为 348、452 和 29511。

- 9. 尝试更多你自己的搜索。完成后，关闭 Web 浏览器，关闭“调试控制台”窗口，然后返回到 Visual Studio。

Web API 目前正在你的计算机上使用 IISExpress 运行。要使其可供其他用户使用，你应该将其部署到 Azure。你可以使用 Visual Studio 2022 中提供的发布向导来执行此操作，如下一个练习中所述。

## 将 Web 服务部署到云端

- 1. 在“解决方案资源管理器”中，右键单击 **AdventureWorksService** 项目，然后选择 **发布**。

- 2. 在发布向导的“目标”页面上，选择 **Azure**，然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_771_0.png)

- 3. 在“特定目标”页面上，选择 **Azure 应用服务 (Windows)**。然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_772_0.png)

- 4. 在“应用服务”页面上，如果提示，请登录到你的 Azure 帐户。然后选择你的 Azure 订阅。在 **“应用服务实例”** 框上方，选择加号图标 (+) 以创建新的 Azure 应用服务。

![](img/9e8943a8ec32fe260d556824a524bdf0_772_1.png)

- 5. 在“应用服务 (Windows)”对话框中，接受默认应用名称，选择你的订阅，并将资源组设置为 **awgroup**（你之前已使用 Azure 门户创建此资源组）。然后接受默认托管计划名称，并选择 **创建**。

![](img/9e8943a8ec32fe260d556824a524bdf0_773_0.png)

应用服务为你的 Web 服务提供托管环境。在幕后，Microsoft 将你的 API 应用托管在 Web 服务器上。

- 6. 返回发布向导，验证 **“应用服务实例”** 框是否列出了你的新应用服务实例，然后选择 **下一步**。

![](img/9e8943a8ec32fe260d556824a524bdf0_774_0.png)

- 7. 在“API 管理”页面上，选择“跳过此步骤”，然后选择“完成”。

![](img/9e8943a8ec32fe260d556824a524bdf0_774_1.png)

- 8. 等待向导完成。然后，在 Visual Studio 的“发布”页面上，选择 **发布**。

![](img/9e8943a8ec32fe260d556824a524bdf0_775_0.png)

Web 服务部署完成后，你的 Web 浏览器将启动，并且很可能会显示类似于下图所示的错误页面。此错误的原因是 Web 服务的默认地址上没有可用资源；你通过 api/Customers URI 访问所有数据。

![](img/9e8943a8ec32fe260d556824a524bdf0_775_1.png)

- 9. 在 Web 浏览器的地址栏中，追加文本 /api/Customers/5，然后按 Enter。这会向 Web 服务发送 GET 请求，以检索客户 ID 为 5 的客户数据。结果将显示为 JSON 字符串：

![](img/9e8943a8ec32fe260d556824a524bdf0_776_0.png)

- 10. 在地址栏中，将 URI 更改为 /api/Customers/?offset=20&count=15 并按 Enter。此 URI 会向接受 offset 和 count 参数的方法发送 GET 请求。结果应为 15 行数据，从数据库中找到的第 20 个客户开始（该客户的实际客户 ID 为 29）。

![](img/9e8943a8ec32fe260d556824a524bdf0_776_1.png)

- 11. 关闭 Web 浏览器并返回到 Visual Studio。

