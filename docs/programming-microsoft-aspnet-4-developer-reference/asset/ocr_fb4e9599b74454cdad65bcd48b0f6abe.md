```
CurrentQuote = "1.1",
Date = DateTime.Today.ToString(),
Time = DateTime.Now.ToString()
}).ToList();
}
}
```

Finally, here's the unit test:

```
[TestMethod]
public void TestIfQuotesAreBeingReturnedForEverySymbol()
{
    // Arrange
    const string testData = "XXX,YYY,ZZZ";
    var inputSymbols = testData.Split(',').ToList();
    var view = new FakeDefaultView(testData);
    var presenter = new DefaultPresenter(view, new FakeQuoteService());

    // Act
    presenter.Refresh();

    // Assert
    Assert.AreEqual(view.Quotes.Count, inputSymbols.Count);
    foreach (var quote in view.Quotes)
    {
        Assert.IsTrue(inputSymbols.Contains(quote.Company));
    }
}
```

Ideally, a unit test is articulated in three main blocks: prepare the ground for executing the method under test, execute the method, and then check results against assertions.

# Testing Presenters in Isolation

A relevant benefit that MVP provides is isolating the presenter code from the rest of the world. To be precise, MVP gives you guidance on how to isolate the presenter from the view, but it says nothing specific about the rest of the system. This means that keeping the presenter isolated from the middle tier is your responsibility.

When you test a method, you want to focus only on the code within *that* method. All that you want to know is whether *that* code provides the expected results in the tested scenarios. To get this, you need to get rid of all dependencies the method might have. If the method, say, invokes another class, you assume that the invoked class will always return correct results. In this way, you eliminate at the root the risk that the method fails under test because a failure occurred down the call stack. If you test method A and it fails, the reason has to be found *exclusively* in the source code of method A and not in any of its dependencies.

Achieving isolation is far easier if you apply dependency injection to the design of classes. For presenters, this means being injected with the view object and also any service layer component the presenter needs to work with. When this happens, testing methods on the presenter is really a piece of cake. (See Figure 15-12)