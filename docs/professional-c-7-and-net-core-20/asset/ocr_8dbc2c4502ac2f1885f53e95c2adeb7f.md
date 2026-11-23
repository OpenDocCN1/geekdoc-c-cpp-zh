```
new Account("Matthias", 2400,
    new Account("Katharina", 3800,
    });
```

A traditional way to accumulate all Account objects is by looping through them with a foreach statement, as shown here. Because the foreach statement uses the IEnumerable interface to iterate the elements of a collection, the argument of the AccumulateSimple method is of type IEnumerable. The foreach statement works with every object implementing IEnumerable. This way, the AccumulateSimple method can be used with all collection classes that implement the interface IEnumerable<Account>. In the implementation of this method, the property Balance of the Account object is directly accessed (code file GenericMethods/Algorithms.cs):

```
public static class Algorithms
{
    public static decimal AccumulateSimple(IEnumerable<Account> source)
    {
        decimal sum = 0;
        foreach (Account a in source)
        {
            sum += a.Balance;
        }
        return sum;
    }
}
```

The AccumulateSimple method is invoked like this:

```
decimal amount = Algorithms.AccumulateSimple(accounts);
```

# Generic Methods with Constraints

The problem with the first implementation is that it works only with Account objects. This can be avoided by using a generic method.

The second version of the Accumulate method accepts any type that implements the interface IAccount. As you saw earlier with generic classes, you can restrict generic types with the where clause. You can use the same clause with generic methods that you use with generic classes. The parameter of the Accumulate method is changed to IEnumerable<T>, a generic interface that is implemented by generic collection classes (code file GenericMethods/Algorithms.cs):

```
public static decimal Accumulate<T>(IEnumerable<TAccount> source)
    where TAccount : IAccount
{
    decimal sum = 0;
    foreach (TAccount a in source)
    {
        sum += a.Balance;
    }
    return sum;
}
```

The Account class is now refactored to implement the interface IAccount (code file GenericMethods/Account.cs):

```
public class Account : IAccount
{
    //...
}
```

The IAccount interface defines the read-only properties Balance and Name (code file GenericMethods/IAccount.cs):

```
public interface IAccount
{
```