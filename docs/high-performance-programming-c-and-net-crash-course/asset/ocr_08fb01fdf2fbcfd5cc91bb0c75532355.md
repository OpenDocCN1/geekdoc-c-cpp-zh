```
```csharp
{
    List<Order> orders = new List<Order>();
    while (await reader.ReadAsync())
    {
        // Map reader data to Order objects
        Order order = new Order { /* Map properties */ };
        orders.Add(order);
    }
    return orders;
}
}
}
...
```
```