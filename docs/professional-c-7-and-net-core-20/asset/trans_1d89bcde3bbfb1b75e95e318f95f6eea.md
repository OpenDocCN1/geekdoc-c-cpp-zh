

public async Task<IEnumerable<MenuCard>> GetMenuCardsAsync()
{
    await EnsureDatabaseCreatedAsync();
    var menuCards = _menuCardsContext.MenuCards;
    return await menuCards.ToArrayAsync();
}

public async Task<Menu> GetMenuByIdAsync(int id) =>
    await _menuCardsContext.Menu.SingleOrDefaultAsync(m => m.Id == id);

public async Task AddMenuAsync(Menu menu)
{
    await _menuCardsContext.Menus.AddAsync(menu);
    await _menuCardsContext.SaveChangesAsync();
}

public async Task UpdateMenuAsync(Menu menu)
{
    _menuCardsContext.Menus.Update(menu);
    await _menuCardsContext.SaveChangesAsync();
}

public async Task DeleteMenuAsync(int id)
{
    Menu menu = await _menuCardsContext.Menu.SingleAsync(m => m.Id == id);
    _menuCardsContext.Menu.Remove(menu);
    await _menuCardsContext.SaveChangesAsync();
}

private async Task EnsureDatabaseCreatedAsync()
{
    var init = new MenuCardsDatabaseInitializer(_menuCardsContext);
    await init.CreateAndSeedDatabaseAsync();
}
}

要使服务可通过依赖注入使用，该服务使用 AddScoped 方法注册到服务集合中（代码文件 MenuPlanner/Startup.cs）：

```
public void ConfigureServices(IServiceCollection services)
{
    //...
    services.AddScoped<IMenuCardsService, MenuCardsService>();
    //...
}
```

## 创建控制器

ASP.NET Core MVC 提供脚手架，用于创建可直接访问数据库的控制器。你可以在解决方案资源管理器中选择控制器文件夹，并从上下文菜单中选择 Add ➤ Controller。将打开添加脚手架对话框。在添加脚手架对话框中，你可以选择使用 Entity Framework 的 MVC 控制器视图。单击添加按钮将打开图 31-15 所示的添加 MVC 控制器对话框。使用此对话框，你可以选择 Menu 模型类和 Entity Framework 数据上下文 MenuCardsContext，配置生成视图，并为控制器命名。创建带有视图的控制器以查看生成的代码（包括视图）。

![](img/f39ef1cbdb002552be11a83e02969baf_1083_0.png)

本书示例并不直接从控制器使用数据上下文，而是在中间加入一个服务。这样做提供了更大的灵活性。你可以从不同的控制器使用该服务，也可以从 ASP.NET Core Web API 等服务中使用该服务。

> 注意 ASP.NET Core Web API 在第 32 章“ASP.NET Web API”中讨论。

使用以下示例代码，ASP.NET Core MVC 控制器通过构造函数注入注入菜单卡服务（代码文件 MenuPlanner/Controllers/MenuAdminController.cs）：

```
public class MenuAdminController : Controller
{
    private readonly IMenuCardsService _service;

    public MenuAdminController(IMenuCardsService service) =>
        _service = service;

    //...
}
```

Index 方法是当仅通过 URL 引用控制器而不传递操作方法时调用的默认方法。在此方法中，从数据库创建所有 Menu 项并将其传递给 Index 视图。Details 方法返回 Details 视图，并传递从服务中找到的菜单。请注意错误处理。当未向 Details 方法传递 ID，并且菜单在数据库中未找到时，将使用 NotFound 方法返回 HTTP 未找到（404 错误响应）。该方法定义在控制器的基类 ControllerBase 中（代码文件 MenuPlanner/Controllers/MenuAdminController.cs）：

```
public async Task<IActionResult> Index() =>
    View(await _service.GetMenuAsync());

public async Task<IActionResult> Details(int? id = 0)
{
    if (id == null)
    {
        return NotFound();
    }
    Menu menu = await _service.GetMenuByIdAsync(id.Value);
    if (menu == null)
    {
        return NotFound();
    }
    return View(menu);
}
```

当用户创建新菜单时，在客户端发出 HTTP GET 请求后，将调用第一个 Create 方法。使用此方法，ViewBag 信息将传递给视图。此 ViewBag 包含以 SelectList 形式的菜单卡信息。SelectList 允许用户选择一项。因为 MenuCardCollection 被传递给 SelectList，用户可以为新创建的菜单选择一个菜单卡（代码文件 MenuPlanner/Controllers/MenusAdminController.cs）：

```
public async Task<IActionResult> Create()
{
    IEnumerable<MenuCard> cards = await service.GetMenuCardsAsync();
    ViewBag.MenuCardId = new SelectList(cards, "Id", "Name");
    return View();
}
```

用户填写表单并将带有新菜单的表单提交到服务器后，将从 HTTP POST 请求调用第二个 Create 方法。此方法使用模型绑定将表单数据传递给 Menu 对象，并将 Menu 对象添加到数据上下文中，以将新创建的菜单写入数据库（代码文件 MenuPlanner/Controllers/MenusAdminController.cs）：

```
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<ActionResult> Create(
    [Bind("Id", "MenuCardId", "Text", "Price", "Active", "Order", "Type", "Day")]
    Menu menu)
{
    if (ModelState.IsValid)
    {
        await service.AddMenuAsync(menu);
        return RedirectToAction("Index");
    }
    IEnumerable<MenuCard> cards = await service.GetMenuCardsAsync();
    ViewBag.MenuCards = new SelectList(cards, "Id", "Name", menu.MenuCardId);
    return View(menu);
}
```

> 注意 防伪令牌和 ValidateAntiForgeryToken 特性在第 24 章“安全性”中解释。

要编辑菜单卡，定义了两个名为 Edit 的操作方法——一个用于 GET 请求，另一个用于 POST 请求。第一个 Edit 方法返回单个菜单项；第二个在模型绑定成功完成后调用服务的 UpdateMenuAsync 方法：

```
public async Task<IActionResult> Edit(int? id)
{
    if (id == null)
    {
        return NotFound();
    }
    Menu menu = await _service.GetMenuByIdAsync(id.Value);
    if (menu == null)
    {
        return NotFound();
    }
    IEnumerable<MenuCard> cards = await _service.GetMenuCardsAsync();
    ViewBag.MenuCardId = new SelectList(cards, "Id", "Name", menu.MenuCardId);
    return View(menu);
}
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Edit(int id,
    [Bind("Id", "MenuCardId", "Text", "Price", "Order", "Type", "Day")]
    Menu menu)
{
    if (id != menu.Id)
    {
        return NotFound();
    }
    if (ModelState.IsValid)
    {
        await _service.UpdateMenuAsync(menu);
        return RedirectToAction("Index");
    }
    IEnumerable<MenuCard> cards = await _service.GetMenuCardsAsync();
    ViewBag.MenuCardId = new SelectList(cards, "Id", "Name", menu.MenuCardId);
    return View(menu);
}
```

控制器实现的最后部分包括 Delete 方法。由于两个方法具有相同的参数（这在 C# 中是不可能的），因此第二个方法命名为 DeleteConfirmed。但是，第二个方法可以通过与第一个 Delete 方法相同的 URL 链接访问，但第二个方法使用 HTTP POST 而非 GET 进行访问，并使用 ActionName 特性。此方法调用服务的 DeleteMenuAsync 方法：

```
public async Task<IActionResult> Delete(int? id)
{
    if (id == null)
    {
        return NotFound();
    }
    Menu menu = await _service.GetMenuByIdAsync(id.Value);
    if (menu == null)
    {
        return NotFound();
    }
    return View(menu);
}
```

```
[HttpPost, ActionName("Delete")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> DeleteConfirmed(int id)
{
    Menu menu = await _service.GetMenuByIdAsync(id);
    await _service.DeleteMenuAsync(menu.Id);
    return RedirectToAction("Index");
}
```

注意 使用 Web API 时，删除资源通常使用 HTTP DELETE 动词。有关 Web API 的信息，请阅读第 32 章“Web API”。浏览器访问页面的情况并非如此。DeleteConfirmed 方法使用 HTTP POST 动词请求（由 HttpPost 特性定义）。

## 创建视图

现在是创建视图的时候了。视图在 Views/MenuAdmin 文件夹中创建。你可以在解决方案资源管理器中选择 MenuAdmin 文件夹，并从上下文菜单中选择 Add -> View。这将打开添加 MVC 视图对话框，如图 31-16 所示。使用此对话框，你可以选择 List、Details、Create、Edit、Delete 模板，这些模板相应地排列 HTML 元素。你在此对话框中选择的模型类定义了视图所基于的模型。

![](img/f39ef1cbdb002552be11a83e02969baf_1086_0.png)

图 31-16

定义 HTML 表格的 Index 视图以 Menu 集合作为其模型。对于表格的标题元素，使用带有 HTML 帮助程序 DisplayNameFor 的 HTML 元素 label 来访问用于显示的属性名称。对于显示项，使用 @foreach 遍历菜单集合，并使用针对输入元素的 HTML 帮助程序访问每个属性值。针对锚元素的 Tag Helper 为 Edit、Details 和 Delete 页面创建链接（代码文件 MenuPlanner/Views/MenuAdmin/Index.cshtml）：

```
@model IEnumerable<MenuPlanner.Models.Menu>
@{
    ViewData["Title"] = "Index";
}
<h2>Index</h2>
<p>
    <a asp-action="Create">Create New</a>
</p>
<table class="table">
    <thead>
        <tr>
            <th>
                @Html.DisplayNameFor(model => model.Text)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Price)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Active)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Order)
            </th>
```

