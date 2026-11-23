IEnumerable<Account>. In the implementation of this method, the property Balance of the Account object is directly accessed:

```
public static class Algorithm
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

code snippet GenericMethods/Algorithm.cs

The AccumulateSimple() method is invoked this way:

```
decimal amount = Algorithm.AccumulateSimple(accounts);
```

# Generic Methods with Constraints

The problem with the first implementation is that it works only with Account objects. This can be avoided by using a generic method.

The second version of the Accumulate() method accepts any type that implements the interface IAccount. As you've seen earlier with generic classes, generic types can be restricted with the where clause. The same clause is used with generic classes can be used with generic methods. The parameter of the Accumulate() method is changed to IEnumerable<T>. IEnumerable<T> is a generic interface that is implemented by generic collection classes:

```
public static decimal Accumulate<TAccount>(IEnumerable<TAccount> source)
    where TAccount: IAccount
{
    decimal sum = 0;
    foreach (TAccount a in source)
    {
        sum += a.Balance;
    }
    return sum;
}
```

code snippet GenericMethods/Algorithm.cs

The Account class is now re-factored to implement the interface IAccount:

```
public class Account: IAccount
{
    //...
}
```

code snippet GenericMethods/Account.cs

The IAccount interface defines the read-only properties Balance and Name:

```
public interface IAccount
{
    decimal Balance { get; }
    string Name { get; }
}
```

code snippet GenericMethods/IAccount.cs