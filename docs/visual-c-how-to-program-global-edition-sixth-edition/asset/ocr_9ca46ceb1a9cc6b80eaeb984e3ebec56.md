cussed in Section 13.8) and a two-argument constructor for creating a new exception using an existing one. The parameterless constructor sets the default error message while the other two constructors set custom error messages.

```
```csharp
// Fig. 20.6: FullStackException.cs
// FullStackException indicates a stack is full.
using System;
public class FullStackException : Exception
{
   // parameterless constructor
   public FullStackException() : base("Stack is full")
   { // empty constructor
   }
   // one-parameter constructor
   public FullStackException(string exception) : base(exception)
   { // empty constructor
   }
   // two-parameter constructor
   public FullStackException(string exception, Exception inner)
      : base(exception, inner)
   { // empty constructor
   }
}
```
```

# Fig. 20.6 | FullStackException indicates a stack is full.

```
```csharp
// Fig. 20.7: EmptyStackException.cs
// EmptyStackException indicates a stack is empty.
using System;
public class EmptyStackException : Exception
{
   // parameterless constructor
   public EmptyStackException() : base("Stack is empty")
   { // empty constructor
   }
   // one-parameter constructor
   public EmptyStackException(string exception) : base(exception)
   { // empty constructor
   }
}
```
```

# Fig. 20.7 | EmptyStackException indicates a stack is empty. (Part 1 of 2.)