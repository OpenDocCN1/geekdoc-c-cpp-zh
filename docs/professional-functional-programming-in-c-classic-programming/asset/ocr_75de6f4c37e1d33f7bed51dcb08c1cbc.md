A style of programming that uses only persistent data structures has a lot of practical advantages. To begin with, code is easier to write if no provision has to be made for the case where unexpected things happen in the middle of an algorithm. Simpler code structures result in fewer programming errors, better maintainability, stronger encapsulation, and easier and more error-proof debugging and testing. The whole idea of side-effect free programming, as favored by functional programming in general, is brilliantly supported by the idea of immutable data, and as a result, functions that use immutable data and persistent data structures exclusively are a pleasure to parallelize and modularize without any concern for execution order, locking, and similar typical consequences of imperative programming.

The following sample code shows a typical, albeit simple, implementation of two data container classes, MutableProduct and MutableOrderLine:

```
public class MutableProduct {
    public string Name { get; set; }
    public decimal Price { get; set; }
}

public class MutableOrderLine {
    public MutableProduct Product { get; set; }
    public int Count { get; set; }

    public decimal GetValue() {
        return Product.Price * Count;
    }
}

[TestFixture]
public class EphemeralTests {
    [Test]
    public void TestOrderLineValue() {
        var product = new MutableProduct { Name = "Rubber boat", Price = 16.99m };
        var line = new MutableOrderLine { Product = product, Count = 3 };
        Assert.AreEqual(50.97m, line.GetValue());
    }
}
```

There is also a simple unit test, which checks that for a given combination of object values, the business logic function MutableOrderLine.GetValue() returns the correct result. The example is much simpler than in real business applications, but the details are similar.

# FALSE ASSUMPTIONS

The interesting thing about the test in this example is that an assumption is made: “while the process of calculating the MutableOrderLine value is in progress, the values of MutableProduct .Price and MutableOrderLine.Count are not going to change.” Within the context of this simple test, the assumption is correct, but outside such an artificial context, this cannot easily be guaranteed. The data structures are declared in such a way that the data contained within them could change at any time. Of course this can only happen in reality if the data is shared across threads running in parallel. In Microsoft’s documentation of .NET Framework data types, there is a section that states whether each data type is to be regarded thread safe or not. The data structures