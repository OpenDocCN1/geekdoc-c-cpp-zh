Code contracts will result in code running within the encapsulating method, and so contracts are inherited. If you have a class, let's say MyClass, code contracts defined and checked there will also be checked in direct or indirect descendants of MyClass.

# Preconditions

Preconditions describe a particular condition that must be true upon entry to the method (checking the method input). In other words, preconditions are contracts on the state of the world when a method is invoked.

Preconditions are expressed using Contract.Requires or Contract.Requires<TException> methods. Here are a few examples:

```
Contract.Requires(customer.Name != null);
Contract.Requires(order.TotalAmount >= 0, "Amount cannot be a negative number");
Contract.Requires<ArgumentNullException>(customer.Name != null);
Contract.Requires<ArgumentException>(order.ItemID.Length == 6,
"ID must be exactly 6 characters");
```

The arguments of Requires are a predicate defining the precondition, and an optional message to use at run-time when the condition is not met. There is an important restriction on the predicate — all members mentioned in preconditions must be at least as accessible as the method itself. When you use the generic form of Requires<TException>, a TException is raised at run-time if the precondition is evaluated to false.

> Requires<TException> is always compiled (even if you do not use the CONTRACTS_FULL symbol), so use of this method entails a hard dependency on the tools. You should decide if you want that before using this method.

Your legacy code (any code written before .NET 4) may contain many preconditions by means of checking method inputs. Tools also can use if statements and recognize them as legacy forms of code contracts, if you help with the EndContractBlock method call, as the sample shows:

```
public void QueueOrder(Order order)
{
    if (order == null)
    throw new ArgumentNullException("order*");
    if (order.CustomerName == null)
    throw new ArgumentNullException("order.CustomerName*");
    Contract.EndContractBlock();
    if (order.CustomerName.Length == 0)
    order.CustomerName = "<none>";
    // ...
}
```