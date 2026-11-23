```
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

```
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

# Using What's There

There are situations where decisions about the particular style of programming to be used come more easily: when the code that is being written must interface with code that has already been written. This may be code written by others on the same project, but it can also apply to the code that