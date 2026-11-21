```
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
  customerToUpdate.OptInEmail = customer.OptInEmail;

  //Send 201 - created code.
  Context.Response.StatusCode = 201;
}
}
```

> **Note**
> 
> You can actually indicate a method that allows multiple HTTP verbs access. To do so, you use the attribute class AcceptVerbs and pass the verbs you want the method to accept. This would enable you to accept both PUT and POST on a single method, for example.

# Delete a Customer (HttpDelete)

To delete an item using our service, we will leverage the HTTP DELETE verb. We do so by decorating the method with HttpDelete. The method takes an id parameter to indicate the customer to be deleted. We again constrain the parameter to an int value using the attribute definition at the top of the method. All that is left is to find the customer in the collection and remove it. Listing 19.7 shows the code. Notice that the code does not return anything. Instead, we just add the appropriate HTTP status code to the response. We will look at calling this method (along with POST and PUT) when we create a service client in an upcoming section.

LISTING 19.7 The Delete() Method to Delete a Customer from the Collection

Click here to view code image

```
//DELETE api/customer/1.
[HttpDelete("{id:int}")]
public void Delete(int id)
{
  var customer = _customers.FirstOrDefault(x => x.Id
  == id);
  if (customer == null)
  {
    //Send 404 - not found.
    Context.Response.StatusCode = 404;
  }
}
```