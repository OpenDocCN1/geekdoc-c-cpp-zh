
Code contracts will result in code running within the encapsulating method, and so contracts are inherited. If you have a class, let's say MyClass, code contracts defined and checked there will also be checked in direct or indirect descendants of MyClass.

## Preconditions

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
    throw new ArgumentNullException("order");
    if (order.CustomerName == null)
    throw new ArgumentNullException("order.CustomerName");
    Contract.EndContractBlock();
    if (order.CustomerName.Length == 0)
    order.CustomerName = "<none>";
    // ...
}
```

In this case, tools (for instance Cccheck.exe) take the first two if statements into account as a negated precondition, but not the third one, because it is preceded by the Contract.EndContractBlock method. However, this form of precondition is highly restricted. It must be written as shown here. There are no else clauses, and the body of the then clause must be a single throw statement.

## Postconditions

Postconditions are contracts on the state of a method when it terminates. In other words, the condition may be checked just prior to exiting a method. Unlike preconditions, members with less visibility may be mentioned in a postcondition. There are two kinds of postconditions:

- Normal — These express a condition that must hold on normal termination of the method.

- Exceptional — These express a condition when a particular exception is raised by the method, as a part of its contract.

These conditions can be described by the Contract.Ensures and Contract.EnsuresOnThrow<TException>, respectively. In the latter case, TException is the type of exception thrown (the exception can also be a subtype of TException). Here are a few examples:

```
Contract.Ensures(order.CustomerID != 0);
Contract.EnsuresOnThrow<ArgumentException>(!(transactionCompleted));
```

Because of the nature of postconditions, it is normal to make conditions for the return value or output values of a method. The Contract class provides several special methods that may be used to access these values. There is no language element in C# or Visual Basic to refer to the return value, so you can refer to it in a postcondition with the Contract.Result<T> method, where T is the type of the return value. For example, you can express that the returned integer should be between 100 and 200:

```
Contract.Ensures(Contract.Result<int>() >= 100 && Contract.Result<int>() <= 200);
```

Output parameters may not be set before the code contract line where they are used in a postcondition; otherwise, the compiler would raise an error. To avoid this situation, you can use the Contract.ValueAtReturn<T>(out T t) method, where T is the type of the output value. For example, you can express that the output string cannot be longer than 64 characters:

```
public void HashText(string text, out string hash)
{
    Contract.Ensures(Contract.ValueAtReturn<string>(out hash).Length <= 64);
    // ...
}
```

> You can also use the Contract.OldValue<T> method to refer to a pre-state in a postcondition, and two quantifiers (Contract.Exists<T>, Contract.ForAll<T>) are also supported. You can read details of using them in the reference documentation of the Contract class.

## Object Invariants

Object invariants are object-wide contracts about a condition that is guaranteed to always hold. They can be thought of as postconditions on every single public member of the object.

Because invariants characterize the object type, related contracts should be put into a separate method. This method must not have any parameters, and should return void. You can use any name for this method (a suggested practice is to use the ObjectInvariant name), and it must be marked with the ContractInvariantMethod attribute. Here is an example:

```csharp
public class Stock
{
    public int ProductId { get; set; }
    public int InStock { get; set; }
    // ...
    [ContractInvariantMethod]
    protected void ObjectInvariant()
    {
        Contract.Invariant(InStock >= 0);
        // ...
    }
}
```

As you can see, individual invariants within invariant methods are specified using the Contract.Invariant method. The method can contain no other code than a sequence of calls to Contract.Invariant.

## Interface Contracts

Many design patterns use interfaces as contracts among communicating components, and obviously that is the place where code contracts should be put. However, many programming languages (including C# and Visual Basic) do not allow putting method bodies into the interface definition. Writing contracts for interface methods requires creating a separate contract class to hold them, and linking the contract class with the interface by a pair of attributes.

The contract class must exactly mirror the signatures of members, as the following example shows:

```csharp
[ContractClass(typeof(IStockHandlerContract))]
interface IStockHandler
{
    void AddToStock(int amount);
    int CurrentStock { get; }
}

[ContractClassFor(typeof(IStockHandler))]
sealed class IStockHandlerContract : IStockHandler
{
    void IStockHandler.AddToStock(int amount)
    {
        Contract.Requires(amount >= 0);
    }

    int IStockHandler.CurrentStock
    {
        get
        {
            Contract.Ensures(Contract.Result<int>() >= 0);
            return default(int);
        }
    }
}
```

The original interface must be marked with the ContractClass attribute pointing to the class describing the code contracts, and this class must point back to the interface type with the ContractClassFor attribute. The contract class is expected to use explicit implementation of the contracted interface. Within the members, you can describe code contracts just as if they belonged to the class.

The contract class is intended to be used only for contract checks. It is always a good practice to declare it as an internal sealed class. For non-void methods and properties, the contract class must return values; otherwise, the code would not compile. The best practice is to return a dummy value with the default operator.

## Code Contract Tools in Visual Studio

As mentioned earlier, Code Contract tools are not the part of either .NET Framework 4.0 or Visual Studio 2010. They can be downloaded from the Code Contracts site on DevLabs (http://msdn.microsoft.com/en-us/devlabs/dd491992.aspx). After downloading, you can immediately install the tools. It is very easy, and takes only a few minutes.

The next time you start Visual Studio 2010, you will see a new Code Contracts property page accessible by right-clicking on Properties in the Solution Explorer when a project node is selected. Figure 10-21 shows this new page.

![](img/82380937858cf194794c233587bd3c1e_502_0.png)

FIGURE 10-21: Code Contracts property page
