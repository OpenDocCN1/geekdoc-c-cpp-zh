```
"12 Chicago", 42000000));
listView.Items.Add (new Order("0191019141",
    "12/Nov/2020", "X.Dell Machine Corporation",
    "12 Los Angles", 32000000));
}
```

The following demo shows the usage of the buttonLoad_Click handler to call ShowOrders method.

![](bbox=[0.164, 0.303, 0.879, 0.602])

As you've seen in the ShowOrders () method, there are many "Order" objects created, the following example will show the specification of this class.

# Order class specification - C# Code

```
public class Order
{
    //Declare 5 readonly properties for Order class
    public string OrderNo { get; }
    public string OrderDate { get; }
    public string ClientName { get; }
    public string Address { get; }
```