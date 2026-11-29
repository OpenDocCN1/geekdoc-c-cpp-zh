```
public class Invoice
{
...
public Money getValue() {
 Money total = itemsSum();
 if (billingDate.after(Date.yearEnd(openingDate))) {
 if (originator.getState().equals("NY") | |
 originator.getState().equals("NY"))
 total.add(getLocalShipping());
 }
 else
 total.add(getDefaultShipping());
 }
 else
 total.add(getSpanishingShipping());
 total.add(getTax());
 return total;
 }
...
}
```

We need to change the way that we calculate shipping costs for New York. The legislature just added a tax that affects our shipping operation there, and, unfortunately, we have to pass the cost on to the consumer. In the process, we are going to extract the shipping cost logic into a new class called ShippingPricer. When we're done, the code should look like this:

```
public class Invoice
{
 public Money getValue() {
 Money total = itemsSum();
 total.add(shippingPricer.getPrice());
 total.add(getTax());
 return total;
 }
}
```

All of that work that was done in getValue is done by a ShippingPricer. We'll have to alter the constructor for Invoice also to create a ShippingPricer that knows about the invoice dates.

To find our interception points, we have to start tracing effects forward from our change points. The getValue method will have a different result. It turns out that no methods in Invoice use getValue, but getValue is used in another class: The makeStatement method of a class named BillingStatement uses it. This is shown in Figure 12.1.