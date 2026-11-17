```
List<Customer> customers = new List<Customer>();
while (reader.Read())
{
    Customer customer = new Customer
    {
        Id = reader.GetInt32(0),
        Name = reader.GetString(1),
        // Other properties
    };
    customers.Add(customer);
}
connection.Close();
return customers;
```