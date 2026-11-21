```
```csharp
public async Task<IActionResult> Edit(int? id)
{
    //Verify id parameter.
    if (id == null)
    {
        return new HttpStatusCodeResult(400); //bad request
    }

    //Call web service (/api/customer) and return result (view).
    using (var hClient = new HttpClient())
    {
        hClient.BaseAddress = new Uri(baseUri);
        hClient.DefaultRequestHeaders.Accept.Clear();
        hClient.DefaultRequestHeaders.Accept.Add(
            new MediaTypeWithQualityHeaderValue("application/json"));
```
```