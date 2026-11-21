4. Write another Edit controller method to receive the form postback. The form itself is already set to post back to the controller. In this case, you mark the Edit method with the HttpPost attribute to indicate that the method should be called for a postback. The method signature can take a Customer instance. MVC will handle mapping the postback data to the Customer parameter. The following shows the method signature.

Click here to view code image

```
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Edit(Customer
customer)
{
```

5. We now need to call the service to update the given customer. The code to call the service is again similar to the code shown to call the other two services thus far. The big difference is that this code calls the Web API PUT method; we therefore use the HttpClient call PutAsJsonAsync. Listing 19.11 shows the full method.

LISTING 19.11 The Edit (customer) Method in the Customer Controller to Call the Web API Put ([FromBody]Customer customer) Web Method Using HttpClient

Click here to view code image

```
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Edit(Customer
customer)
{
    if (ModelState.IsValid)
    {
        using (var hClient = new HttpClient())
        {
            hClient.BaseAddress = new Uri(baseUri);
            hClient.DefaultRequestHeaders.Accept.Clear();
            hClient.DefaultRequestHeaders.Accept.Add(
            new MediaTypeWithQualityHeaderValue("application/json"));
            //Post customer to the Web API service.
            HttpResponseMessage response =
            await hClient.PutAsJsonAsync("api/customer",
            customer);
            //Check response.
            if (response.IsSuccessStatusCode)
            {
            return RedirectToAction("Index");
            }
            else
            {
```