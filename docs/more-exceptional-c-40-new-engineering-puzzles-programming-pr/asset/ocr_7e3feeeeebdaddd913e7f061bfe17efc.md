```
try
 : A ( /*.* / ) // optional initialization list
 , B_( /*.* / )
 {
 }
 catch( ... )
 {
 // We get here if either A::A() or B::B() throws.
 // If A::A() succeeds and then B::B() throws, the
 // language guarantees that A::~A() will be called
 // to destroy the already-created base subobject
 // before control reaches this catch block.
 }
```

The more interesting question, though, is: Why would you want to do this? That question brings us to the first of two key points in this Item.

# Object Lifetimes and What a Constructor Exception Means

In a moment, we'll consider the question of whether the above C constructor can, or should, absorb an A or B constructor exception and emit no exception at all. But before we can answer that question correctly, we need to make sure we fully understand object lifetimes' and what it means for a constructor to throw an exception.

+   2. Consider the following code:

```
// Example 17-2
//
{
 Parrot p;
 }
```

When does the object's lifetime begin? When does it end? Outside the object's lifetime, what is the status of the object? Finally, what would it mean if the constructor threw an exception?

Let's take the questions one at a time:

Q: When does an object's lifetime begin?
A: When its constructor completes successfully and returns normally. That is, when control reaches the end of the constructor body or completes an earlier return statement.

Q: When does an object's lifetime end?

1. For simplicity, I'm speaking only of the lifetime of an object of class type that has a constructor.