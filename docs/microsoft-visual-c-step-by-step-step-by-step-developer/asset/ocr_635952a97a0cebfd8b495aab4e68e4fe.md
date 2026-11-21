![](bbox=[0.186, 0.053, 0.752, 0.372])

19. Return to the Visual Studio 2022 programming environment and stop debugging.

# # Pattern-matching with properties

C# includes pattern-matching capabilities that can take advantage of property values in a type. For example, suppose you're modeling bank accounts in an application. You define the following interface:

```
interface IBankAccount
{
    decimal Balance { get; }
    decimal OverdraftLimit { get; }
    void Deposit(decimal amount);
    decimal Withdraw(decimal amount);
}
```

You implement several types of bank accounts, each with varying limitations and interest rates:

```
class CurrentAccount : IBankAccount
{
    // Implementation details not shown
}
...
class DepositAccount : IBankAccount
{
    // Implementation details not shown
}
...
class HighInterestSavingsAccount : IBankAccount
{
    // Implementation details not shown
}
...
```