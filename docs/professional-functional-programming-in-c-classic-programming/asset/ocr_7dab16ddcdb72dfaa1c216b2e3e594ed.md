# # Shades of Grey

In C#, and perhaps in F#, the question really needs to be what disciplines to use for particular areas of your code, or how strictly to adhere to certain ideas. These considerations are not new, but perhaps more attention must be paid in these days of hybrid languages and programming environments.

In the past, a consideration might have been about typing. Generally, C# aims to be a strictly typed language, and with the advent of generics this focus became even more pronounced. Nevertheless, there are situations when it seems like a good idea to work with an untyped list of objects, perhaps as implemented by the `ArrayList` type. In .NET 4.0 times, this may overlap with scenarios where the use of dynamic programming features, or even direct interfacing with DLR (Dynamic Language Runtime) is considered.

With functional programming, you need to make similar decisions. Object orientation and functional programming are not enemies, but sometimes they are at cross purposes. Object orientation tries to encapsulate behavior, often together with its related data. Functional programming doesn’t say this is wrong, but if, for instance, functional programming is used as a means to facilitate parallelization, a very strong encapsulation pattern may be in the way of that.

Classes and objects are generally very useful to model real-world information. Think of a business scenario — there are customers and projects and employees and invoices. These are often concrete “things” with certain properties. Object orientation suggests that these elements should have their own behavior. Perhaps the `Invoice` class knows how to `Send` an instance of itself to somebody, or the `Project` can `MarkCompleted` itself.

It seems to make sense to encapsulate all the little bits of information, which make up a `Project` in its entirety, in a class. But the real-world analogy breaks with the inclusion of behavior. After all, in the real world it’s not the project that marks itself completed, it’s a separate person who does this. It’s not the invoice that sends itself out, and it’s certainly not the `Employee` that promotes herself. These are actions that are carried out from outside the object in reality.

For that reason, encapsulation is often handled quite flexibly when it comes to business logic implementation of any significant size. You might introduce an additional helper class, which contains all the logic implementations for “things that can be done with a `Customer`.” This is a cleaner approach as well because it provides a good location for the related “things that can be done with collections of `Customers`” as well as “things that can be done with `Customers` and `Projects`.”

Imagine this scenario:

```
```csharp
public enum Position {
    Worker,
    Suit,
    BigBoss
}

public class Customer {
    public string Name { get; set; }
```
```