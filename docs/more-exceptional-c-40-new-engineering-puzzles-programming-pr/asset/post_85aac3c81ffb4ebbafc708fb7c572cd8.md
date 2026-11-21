
(impossible, because it's empty and won't allow anything) or to call terminate(). terminate(), in turn, immediately aborts the program.8 In automobile terms: screech, crunch.

## Summary

A C++ object's lifetime begins only after its constructor completes successfully. Therefore, throwing an exception from a constructor always means (and is the only way of reporting) that construction failed. There is no way to recover from failed construction of a base or member subobject, so if construction of any base or member subobject fails, the whole object's construction must fail.

Avoid function try blocks, not because they're evil but because they offer few or no benefits over plain try blocks—and when you're hiring, you'll find that more people understand the latter than the former. This follows the principles of picking the simplest solution that's effective, and of writing for clarity first. Constructor function try blocks are useful only to translate exceptions emitted from base or member constructors. All other function try blocks are rarely if ever useful at all.

Finally, as pointed out repeatedly in Exceptional C++ Items 8 to 19, use owning objects and "resource acquisition is initialization" to manage resources, and you'll usually avoid having to write try and catch at all in your code, never mind in function try blocks.

## Item 19: Uncaught Exceptions DIFFICULTY: 6

> What is the standard function uncaught_exception(), and when should it be used? The answer given here isn't one that most people expect.

- 1. What does std::uncaught_exception() do?

- 2. Consider the following code:

```
T::~T()
{
    if ( std::uncaught_exception() )
    {
        // ... code that could throw ...
    }
    else
    {
        // ... code that won't throw ...
    }
}
```

8. You can use set_unexpected() and set_terminate() to get your own handlers invoked, which gives you a chance to do a bit of extra logging or cleanup, but they'll end up doing much the same things.

Is this a good technique? Present arguments for and against.

- 3. Is there any other good use for uncaught_exception()? Discuss and draw conclusions.

## SOLUTION

### Recapping uncaught_exception()

- 1. What does std::uncaught_exception() do?

The standard std::uncaught_exception() function provides a way of knowing whether there is an exception currently active. An important thing to note is that this is not the same thing as knowing whether it is safe to throw an exception. To quote directly from the standard (15.5.3/1):

> The function bool uncaught_exception() returns true after completing evaluation of the object to be thrown until completing the initialization of the exception-declaration in the matching handler. This includes stack unwinding. If the exception is rethrown, uncaught_exception() returns true from the point of rethrow until the rethrown exception is caught again.

As it turns out, this specification is deceptively close to being useful.

### Background: The Problem with Throwing Destructors

If a destructor throws an exception, Bad Things can happen. Specifically, consider code like the following:

```
// Example 19-1: The problem
// class X {
// public:
//   ~X() { throw 1; }
// };

void f() {
  X x;
  throw 2;
} // calls X::~X (which throws), then calls terminate()
```

If a destructor throws an exception while another exception is already active (that is, during stack unwinding), the program is terminated. This is usually not a good thing.

For more information, see also *Exceptional C++* [Sutter00] Item 16, which discusses “Destructors That Throw and Why They’re Evil.”

### The Wrong Solution

“Aha,” many people, including many experts, have said, “let’s use uncaught_exception() to figure out whether we can throw!” And that’s where the code in Question 2 comes from. It’s an attempt to solve the illustrated problem:

- 2. Consider the following code:

```
// Example 19-2: The wrong solution
//
T::~T()
{
    if( std::uncaught_exception() )
    {
        // ... code that could throw ...
    }
    else
    {
        // ... code that won't throw ...
    }
}
```

Is this a good technique? Present arguments for and against.

In short: No, this is not a good technique, even though it attempts to solve a problem. There are technical grounds why this technique shouldn’t be used. But I’m more interested in arguing against this idiom on moral grounds.

The idea behind the idiom in Example 19-2 is simple: We’ll use the path that could throw as long as it’s safe to throw. This philosophy is wrong on two counts. First, this code doesn’t do that. Second (and more important, in my opinion), the philosophy itself is in error. Let’s investigate these two points separately.

### Why the Wrong Solution Is Unsound

The first problem is that the idiom in Example 19-2 won’t actually work as intended in some situations. That’s because it can end up using the path that doesn’t throw even when it would be safe to throw.

```
// Example 19-2(a): Why the wrong solution is wrong
//
U::~U()
{
    try
    {
        T t;
        // do work
    }
    catch( ... )
    {
        // clean up
    }
}
```

If a U object is destroyed because of stack unwinding during exception propagation, T::~T() will fail to use the "code that could throw" path even though it safely could. T::~T() doesn't know that in this case it's already protected by a catch(...) block external to itself, up in U::~U().

Note that none of this is materially different from the following:

```
// Example 19-3: Variant, another wrong solution
//
Transaction::~Transaction()
{
    if( uncaught_exception() )
    {
        RollBack();
    }
    else
    {
        // ...
    }
}
```

Again, note that this doesn't do the right thing if a transaction is attempted in a destructor that might be called during stack unwinding:

```
// Example 19-3(a): Why the variant wrong solution
// is still wrong
U::~U()
{
    try
    {
        Transaction t( /*...*/ );
        // do work
    }
    catch( ... ) {
        // clean up
    }
}
```

So Example 19-2 doesn't work the way it's intended to work. That's fine, but it's not the main issue.

### Why the Wrong Solution Is Immoral

The second and more fundamental problem with this solution is not technical, but moral. It is poor design to give T::~T() two different "modes" of operation for its error reporting semantics. The reason is that it is always poor design to allow an operation to report the same error in two different ways. Making the interface not merely modal, but modal in a way that the calling code can't easily control or account for, has two major failings. It complicates the interface and the semantics. And it makes the caller's life harder because the caller must be able to handle both flavors of error reporting—and this when far too many programmers don't check errors well in the first place.

Sometimes, when I'm driving my car, I find myself behind another driver who's partly in one lane and partly in the next. After several seconds have passed and the driver is still (from my point of view) behaving erratically, I feel the urge to roll down the window and call out, in a loud, but kind, thoughtful, and caring voice: "C'mon, buddy! Pick a lane! Any lane!" As long as the other driver continues to straddle the line, I have to be ready to handle the possibility of his moving into either lane at any time. This is not only annoying, but it slows down my own progress.

Sometimes, when we're writing code, we find ourselves using another programmer's class or function that has a schizophrenic interface, such as indecisively trying to report the same failure in more than one way, instead of just picking one set of semantics and running with those semantics consistently. We should all feel the urge to walk over to the offender's office or cube and help this poor unenlightened person to make a decision that would simplify life for us and other users.

### The Right Solution

The right answer to the Example 19-1 problem is much simpler:

```
// Example 19-4: The right solution
//
T::~T() /* throw() */
{
    // ... code that won't throw ...
}
```

Example 19-4 demonstrates how to make a design decision instead of waffling.

Note that the throw() throws-nothing exception specification is only a comment. That's the style I've chosen to follow, in part because it turns out that exception specifications confer a lot less benefit than they're worth. Whether or not you decide to actually write the specification is a matter of taste. The important thing is that this function won't emit an exception. For a discussion about the possibility of exceptions thrown by destructors of members of T, turn to Item 18.
