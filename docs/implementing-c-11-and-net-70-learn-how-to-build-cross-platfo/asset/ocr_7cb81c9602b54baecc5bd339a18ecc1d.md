```
public IActionResult Create()
{
    ViewData["JobId"] = new SelectList(_context.Jobs, "JobId", "JobId");
    return View();
}
```

```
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

Then, we will add GET and POST action methods to give us the ability to edit the existing Employee entities. Please note that the action endpoints are accessible via a GET HTTP verb by default. If we need to apply a different verb, we need to add an attribute to the method, such as HttpPost or HttpDelete.

```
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