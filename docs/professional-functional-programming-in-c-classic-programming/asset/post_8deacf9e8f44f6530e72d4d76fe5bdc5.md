
## Shades of Grey

In C#, and perhaps in F#, the question really needs to be what disciplines to use for particular areas of your code, or how strictly to adhere to certain ideas. These considerations are not new, but perhaps more attention must be paid in these days of hybrid languages and programming environments.

In the past, a consideration might have been about typing. Generally, C# aims to be a strictly typed language, and with the advent of generics this focus became even more pronounced. Nevertheless, there are situations when it seems like a good idea to work with an untyped list of objects, perhaps as implemented by the `ArrayList` type. In .NET 4.0 times, this may overlap with scenarios where the use of dynamic programming features, or even direct interfacing with DLR (Dynamic Language Runtime) is considered.

With functional programming, you need to make similar decisions. Object orientation and functional programming are not enemies, but sometimes they are at cross purposes. Object orientation tries to encapsulate behavior, often together with its related data. Functional programming doesn’t say this is wrong, but if, for instance, functional programming is used as a means to facilitate parallelization, a very strong encapsulation pattern may be in the way of that.

Classes and objects are generally very useful to model real-world information. Think of a business scenario — there are customers and projects and employees and invoices. These are often concrete “things” with certain properties. Object orientation suggests that these elements should have their own behavior. Perhaps the `Invoice` class knows how to `Send` an instance of itself to somebody, or the `Project` can `MarkCompleted` itself.

It seems to make sense to encapsulate all the little bits of information, which make up a `Project` in its entirety, in a class. But the real-world analogy breaks with the inclusion of behavior. After all, in the real world it’s not the project that marks itself completed, it’s a separate person who does this. It’s not the invoice that sends itself out, and it’s certainly not the `Employee` that promotes herself. These are actions that are carried out from outside the object in reality.

For that reason, encapsulation is often handled quite flexibly when it comes to business logic implementation of any significant size. You might introduce an additional helper class, which contains all the logic implementations for “things that can be done with a `Customer`.” This is a cleaner approach as well because it provides a good location for the related “things that can be done with collections of `Customers`” as well as “things that can be done with `Customers` and `Projects`.”

Imagine this scenario:

```csharp
public enum Position {
    Worker,
    Suit,
    BigBoss
}

public class Customer {
    public string Name { get; set; }
    public Position Position { get; set; }
}

public static class CustomerLogic {
    public static void Promote(this Customer customer) {
        switch (customer.Position) {
            case Position.Worker:
                customer.Position = Position.Suit;
                break;
            case Position.Suit:
                customer.Position = Position.BigBoss;
                break;
        }
    }
}
```

This is an implementation of business logic in a separate class. This even looks rather functional, with the Promote method being static. Calling the Promote method is just as easy as if the method lived inside the Customer class because the use of this keyword makes it an extension method.

Some people may argue that Promote belongs inside the Customer class, because its purpose is to modify a field inside the Customer class. But then, what about this implementation, which is even functionally pure:

```csharp
public static Customer PromotePure(this Customer customer) {
    switch (customer.Position) {
        case Position.Worker:
            return new Customer { Name = customer.Name, Position = Position.Suit };
        case Position.Suit:
            return new Customer { Name = customer.Name, Position = Position.BigBoss };
    }
}
```

This uses the principles of immutable data to create a new Customer instance that differs in part from the original one. It doesn’t modify anything inside the original Customer. So where does it belong?

This chapter (this book in fact) can’t give you the definitive answers about the best placement of business logic code. In reality, there are probably no such perfect answers. But many programmers today choose to keep business logic implementation outside the classes that store the data, for many different reasons. No matter why that decision is made in the first place, it is very much compatible with the ideas of functional programming.

The decision to “do functional programming” is not one between black and white.

## Using What's There

There are situations where decisions about the particular style of programming to be used come more easily: when the code that is being written must interface with code that has already been written. This may be code written by others on the same project, but it can also apply to the code that has been written for the programming platform you are working on. The .NET Framework has been written as an object oriented framework, and often it’s the easiest to be object oriented as well if you need to interact with it directly. And interact you will, because otherwise why are you using it?

Everything in the .NET Framework is a class, very few things are immutable, and very few functions are pure. Parts of the framework are made for extensibility, and the technical mechanisms that were chosen are those supplied by object orientation: classes you can derive from, interfaces you can implement. In C# there’s no way to implement an interface functionally, so the feature set of the language defines the approach you will have to take. (“Implementing the interface” refers to the C# technique of doing so — adding all the relevant members to a class, or using explicit implementation syntax — not to the implementation of the individual members themselves.)

On the other hand, there are parts of the framework that implement APIs that are inherently functional. An example of that are Web requests. Web requests are in themselves stateless. They don’t necessarily have the requirement of being implemented in a pure way, but on a low level, a Web request closely resembles a function call. Newer developments on the Microsoft platform, like ASP.NET MVC, make this more obvious.

Systems like ASP.NET Web Forms put a thick layer on top of the basic HTTP request system, implementing complex state preservation and automated state recovery and the page and control rendering cycles. But even in this complex framework, there are still places where you need to write pieces of code that are very functional in nature: take a few parameters and return something that will be used as part of the output.

## SUMMARY

There is a prejudice among programmers, especially those who have never programmed anything in functional languages, that 99% of the time you are going to use functional programming ideas in scientific scenarios. And because those same programmers tend to work on typical business application scenarios more than on other types of development, they conclude that functional ideas are not interesting to themselves.

It is hard to argue with that mindset, and it is hard to come up with examples that just happen to fit what any particular programmer does in her daily work. There are lots of examples out there, as well as in the previous chapters, but you have to keep an open mind and think about them creatively. LINQ was recently mentioned to me as proof that functional programming is of great practical use. That was certainly true, but in reality LINQ is just a package full of old ideas in a brilliant shiny new wrapper — it’s great and you just have to like it, but it can also be used as proof of how great things can sometimes be neglected by many, for a long time.

The last section of this chapter has tried to apply some broad considerations to common topics of object orientation in business application scenarios.

To apply functional programming requires thinking outside the box, assuming your box is object orientation. Functional programming isn’t always the best thing to do, but neither is any other approach.
