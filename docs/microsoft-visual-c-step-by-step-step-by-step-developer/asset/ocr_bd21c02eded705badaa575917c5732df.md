```
if (this.AuditProcessingComplete is not null)
{
    this.AuditProcessingComplete($"Audit record written for Order
{order.OrderID}");
}
}
```

8. In the DeliveryService project, open the Shipper.cs file in the Code and Text Editor window.

9. Add a public delegate called ShippingCompleteDelegate to the Shipper class. This delegate
should specify a method that takes a string parameter called message and that returns a void.
The code in bold in the following example shows the definition of this delegate:

```
public class Shipper
{
    public delegate void ShippingCompleteDelegate(string message);
    ...
}
```

10. Add a public event called ShipProcessingComplete to the Shipper class, based on the
ShippingCompleteDelegate delegate as shown in bold in the following code:

```
public class Shipper
{
    public delegate void ShippingCompleteDelegate(string message);
    public event ShippingCompleteDelegate ShipProcessingComplete;
    ...
}
```

11. Find the doShipping method, which is the method that performs the shipping logic. In the
method, after the catch block, add a finally block that raises the ShipProcessingComplete
event, as shown here in bold:

```
private async void doShipping(Order order)
{
    try
    {
        ...
    }
    catch (Exception ex)
    {
        ...
    }
    finally
    {
        if (this.ShipProcessingComplete is not null)
        {
            this.ShipProcessingComplete($"Dispatch note generated for Order
{order.OrderID}");
        }
    }
}
```