```
// PUT api/customer/1 to update a customer.
[HttpPut]
public void Put([FromBody]Customer customer)
{
    //Get customer to be updated.
    var customerToUpdate = _customers.FirstOrDefault(x => x.Id == customer.Id);

    if (customerToUpdate == null || !ModelState.IsValid)
    {
        //Send 400 - bad request.
        Context.Response.StatusCode = 400;
    }
    else
    {
        //Simulate updating the customer values.
        customerToUpdate.Name = customer.Name;
        customerToUpdate.Notes = customer.Notes;
        customerToUpdate.Email = customer.Email;
        customerToUpdate.OptInEmail += customer.OptInEmail;

        //Send 201 - created code.
        Context.Response.StatusCode = 201;
    }
}
```