```
```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Edit(Customer customer)
{
    if (ModelState.IsValid)
    {
        using (var hClient = new HttpClient())
        {
            hClient.BaseAddress = new Uri(baseUri);
            hClient.DefaultRequestHeaders.Accept.Clear();
            hClient.DefaultRequestHeaders.Accept.Add(
                new MediaTypeWithQualityHeaderValue("application/json"));
        }

        //Post customer to the Web API service.
        HttpResponseMessage response =
            await hClient.PutAsJsonAsync("api/customer", customer);

        //Check response.
        if (response.IsSuccessStatusCode)
        {
            return RedirectToAction("Index");
        }
    }
}
```
```