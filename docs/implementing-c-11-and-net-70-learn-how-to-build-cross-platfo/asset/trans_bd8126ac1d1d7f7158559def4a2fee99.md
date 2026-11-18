

![img](img/265a42bff2d6586a2228a1507e329219_184_0.png)

图 6.6: 从 EF 模型生成视图和控制器

然后，您需要选择适当的数据库上下文类（**FactoryManagerContext**，在我们的示例中），以及实体模型（**Employee**），为视图选择所有选项，并确保控制器的名称为 **EmployeesController**，如图 6.7 所示：

![img](img/265a42bff2d6586a2228a1507e329219_184_1.png)

图 6.7: 配置要生成架构的项目

生成架构过程可能需要一段时间，但完成后，您应该在项目的 **Controllers** 文件夹中看到 **EmployeesController.cs** 文件。您还应该在 **Views** 文件夹中看到 **Employees** 文件夹，其中包含一堆 **CSHTML** 文件，如图 6.8 所示：

![img](img/265a42bff2d6586a2228a1507e329219_185_0.png)

图 6.8: 新创建的控制器和视图

如果您未使用 Visual Studio 2022，我们可以手动添加控制器和视图。我们将首先向 **Controllers** 文件夹添加 **EmployeesController.cs** 文件，并用以下内容填充它：

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Data;
using MvcDataApp.Models;

namespace MvcDataApp.Controllers;

public class EmployeesController : Controller
{
    private readonly FactoryManagerContext _context;

    public EmployeesController(FactoryManagerContext context)
    {
        _context = context;
    }

    private bool EmployeeExists(int id)
    {
```

```csharp
    return (_context.Employees?.Any(e => e.Id == id)).GetValueOrDefault();
}
}
```

然后，我们将添加 **Index** 操作方法，它将为我们提供列出数据库中所有 **Employees** 实体的视图：

```csharp
public async Task<IActionResult> Index()
{
    var factoryManagerContext = _context.Employees.Include(e => e.Job);
    return View(await factoryManagerContext.ToListAsync());
}
```

然后，我们将添加 **Details** 操作方法，它将根据其 **Id** 显示特定 **Employee** 实体的详细信息：

```csharp
public async Task<IActionResult> Details(int? id)
{
    if (id == null || _context.Employees == null)
    {
        return NotFound();
    }

    var employee = await _context.Employees
        .Include(e => e.Job)
        .FirstOrDefaultAsync(m => m.Id == id);
    if (employee == null)
    {
        return NotFound();
    }

    return View(employee);
}
```

我们还将添加两个操作方法，使我们能够创建新的 **Employee** 实体。其中一个将通过 **GET** 请求访问，并为我们提供创建表单。另一个将通过 **POST** 请求访问，允许我们提交表单：

```csharp
public IActionResult Create()
{
    ViewData["JobId"] = new SelectList(_context.Jobs, "JobId", "JobId");
    return View();
}
```

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Create(
    [Bind("StartDate,JobId,Id,FirstName,LastName,DateOfBirth")]
    Employee employee)
{
    if (ModelState.IsValid)
    {
        _context.Add(employee);
        await _context.SaveChangesAsync();
        return RedirectToAction(nameof(Index));
    }
    ViewData["JobId"] =
        new SelectList(_context.Jobs, "JobId", "JobId", employee.JobId);
    return View(employee);
}
```

然后，我们将添加 GET 和 POST 操作方法，使我们能够编辑现有的 Employee 实体。请注意，操作端点默认可通过 GET HTTP 动词访问。如果我们需要应用不同的动词，需要向方法添加特性，例如 HttpPost 或 HttpDelete。

```csharp
public async Task<IActionResult> Edit(int? id)
{
    if (id == null || _context.Employees == null)
    {
        return NotFound();
    }

    var employee = await _context.Employees.FindAsync(id);
    if (employee == null)
    {
```

```csharp
        return NotFound();
    }
    ViewData["JobId"] =
        new SelectList(_context.Jobs, "JobId", "JobId", employee.JobId);
    return View(employee);
}

[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Edit(int id,
    [Bind("StartDate,JobId,Id,FirstName,LastName,DateOfBirth")] Employee employee)
{
    if (id != employee.Id)
    {
        return NotFound();
    }

    if (ModelState.IsValid)
    {
        try
        {
            _context.Update(employee);
            await _context.SaveChangesAsync();
        }
        catch (DbUpdateConcurrencyException)
        {
            if (!EmployeeExists(employee.Id))
            {
                return NotFound();
            }
            else
            {
                throw;
            }
        }
    }
}
```

```csharp
        return RedirectToAction(nameof(Index));
    }
    ViewData["JobId"] =
        new SelectList(_context.Jobs, "JobId", "JobId", employee.JobId);
    return View(employee);
}
```

最后，我们将添加 GET 和 POST 操作方法来删除 Employee 实体：

```csharp
public async Task<IActionResult> Delete(int? id)
{
    if (id == null || _context.Employees == null)
    {
        return NotFound();
    }

    var employee = await _context.Employees
        .Include(e => e.Job)
        .FirstOrDefaultAsync(m => m.Id == id);
    if (employee == null)
    {
        return NotFound();
    }

    return View(employee);
}
```

```csharp
[HttpPost, ActionName("Delete")]
[ValidateAntiForgeryToken]
public async Task<IActionResult> DeleteConfirmed(int id)
{
    if (_context.Employees == null)
    {
        return Problem("Entity set 'FactoryManagerContext.Employees' is null.");
    }
    var employee = await _context.Employees.FindAsync(id);
    if (employee != null)
    {
```

```csharp
        _context.Employees.Remove(employee);
    }

    await _context.SaveChangesAsync();
    return RedirectToAction(nameof(Index));
}
```

现在，我们需要为添加到控制器中的每个 GET 操作方法创建 Razor 视图。为此，我们将在 Views 文件夹中创建 Employees 文件夹。我们将插入的第一个文件是 Index.cshtml，其第一部分如下所示：

```razor
@model IEnumerable<MvcDataApp.Models.Employee>

@{
    ViewData["Title"] = "Index";
}

<h1>Index</h1>

<p>
    <a asp-action="Create">Create New</a>
</p>
<table class="table">
    <thead>
        <tr>
            <th>
                @Html.DisplayNameFor(model => model.StartDate)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.Job)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.FirstName)
            </th>
            <th>
                @Html.DisplayNameFor(model => model.LastName)
            </th>
```

```razor
            </th>
            <th>
                @Html.DisplayNameFor(model => model.DateOfBirth)
            </th>
        </tr>
    </thead>
    <tbody>
```

然后，为了构建表格的行，我们可以执行以下 foreach 循环：

```razor
@foreach (var item in Model) {
    <tr>
        <td>
            @Html.DisplayFor(modelItem => item.StartDate)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.Job.JobId)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.FirstName)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.LastName)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.DateOfBirth)
        </td>
        <td>
            <a asp-action="Edit" asp-route-id="@item.Id">Edit</a> |
            <a asp-action="Details" asp-route-id="@item.Id">Details</a> |
            <a asp-action="Delete" asp-route-id="@item.Id">Delete</a>
        </td>
    </tr>
}
</tbody>
</table>
```

然后，我们将插入 Create.cshtml 文件，其内容如下：

```razor
@model MvcDataApp.Models.Employee

@{
    ViewData["Title"] = "Create";
}

<h1>Create</h1>

<h4>Employee</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form asp-action="Create">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div class="form-group">
                <label asp-for="StartDate" class="control-label"></label>
                <input asp-for="StartDate" class="form-control" />
                <span asp-validation-for="StartDate" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="JobId" class="control-label"></label>
                <select asp-for="JobId" class="form-control" asp-items="ViewBag.JobId"></select>
            </div>
            <div class="form-group">
                <label asp-for="FirstName" class="control-label"></label>
                <input asp-for="FirstName" class="form-control" />
                <span asp-validation-for="FirstName" class="text-danger"></span>
            </div>
            <div class="form-group">
                <label asp-for="LastName" class="control-label"></label>
```

