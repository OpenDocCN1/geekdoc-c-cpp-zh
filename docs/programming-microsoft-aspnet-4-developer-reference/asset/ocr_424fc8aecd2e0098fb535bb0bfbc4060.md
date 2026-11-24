The presenter has two dependencies—on the view and on the quote service. Your goal is to test the logic in the presenter class; you don't want to test the view here and the service. These will possibly be the subject of other tests. On the other hand, you still need to provide a view and a service. Thankfully, you used a bit of dependency injection pattern in the design of the presenter class; therefore, you can now obtain a test double object and pass that in.

A test double is an object that looks like another one without providing the same behavior. A test double is typically coded in either of two ways—as a fake or a mock. A fake is an object with a hard-coded behavior and no state; a mock is an object with a dynamically defined behavior. You typically code the fake yourself as a custom class in the project and use ad hoc frameworks for mocks. Moq is one of these frameworks.

> Important Overall, there are four main types of test doubles: dummy objects, fakes, stubs, and mocks. A general consensus about what each test double object does exists for dummy objects and mocks only. A dummy object has no behavior and exists just to fill in a parameter list. A mock object is what I described above.
> 
> What about fakes and stubs, then? You might read subtly different definitions for each term and even find out that various authors use the term fake to indicate what another author classifies as a stub, and vice versa. My pragmatic approach is that it would be much simpler if we limit ourselves to two types of doubles: mocks and another, simpler, type of double you name the way you like. In this context, I prefer the term fake. As far as this chapter is concerned, feel free to replace fake with stub if that makes your reading easier in any way.

Here are some sample test doubles for the view and quote service:

```
```csharp
public class FakeDefaultView : IDefaultView
{
    private readonly string _symbols;
    public FakeDefaultView(string fakeSymbols)
    {
        _symbols = fakeSymbols;
    }

    public IList<StockInfo> Quotes { get; set; }
    public string Message { get; set; }

    public string Symbols
    {
        get { return _symbols; }
        set { }
    }
}
```
```

```
```csharp
public class FakeQuoteService : IQuoteServices
{
    public IList<StockInfo> GetQuotes(string symbols)
    {
        var stocks = symbols.Split(',');
        return stocks.Select(s => new StockInfo()
        {
            Change = "0%",
            Company = s,
```
```