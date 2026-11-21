```
if (!CustomerExists(id)
{
    return NotFound();
}
else
{
    throw;
}
}
return NoContent();
}
```

```
// POST: api/Customers
// To protect from overposting attacks, see https://go.microsoft.com/
fwlink/?linkid=2123754
[HttpPost]
public async Task<ActionResult<CustomerModel>> PostCustomer(
    CustomerModel customerModel)
{
    _context.Customers.Add(customerModel);
    await _context.SaveChangesAsync();

    return CreatedAtAction("GetCustomerModel",
        new { id = customerModel.CustomerID }, customerModel);
}
```

```
// DELETE: api/Customers/5
[HttpDelete("{id}")]
public async Task<ActionResult> DeleteCustomer(int id)
{
    var customerModel = await _context.Customers.FindAsync(id);
    if (customerModel == null)
    {
        return NotFound();
    }

    _context.Customers.Remove(customerModel);
    await _context.SaveChangesAsync();

    return NoContent();
}
```

```
private bool CustomerExists(int id)
{
    return _context.Customers.Any(e => e.CustomerID == id);
}
}
```

The GetCustomers method handles requests to retrieve all customers. It satisfies these requests by simply returning the entire Customers collection (DbSet) from the Entity Framework data model that you created previously. Behind the scenes, the Entity Framework fetches all the customers from the database and uses this information to populate the Customers collection. This method is invoked if an app sends an HTTP GET request to the api/Customers URL in this web service.