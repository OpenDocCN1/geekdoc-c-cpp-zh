In this example, `CalculationDelegate` defines a delegate type that can reference methods with the signature `(int a, int b)`. We assign `calc.Add` and `calc.Subtract` methods to delegates and invoke them dynamically.

# Events in C#:

Events build upon delegates to implement the observer pattern, where an object (event source) can notify multiple subscribers (event handlers) about specific occurrences or changes. Events provide a structured way to handle notifications and decoupled components.

# Example 2: Implementing Events

```
```csharp
public class StockMarket
{
    public event EventHandler<StockChangedEventArgs> StockChanged;

    public void UpdateStockPrice(string stockSymbol, decimal newPrice)
    {
        // Update stock price logic...
```
```