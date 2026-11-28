
Console.WriteLine(message);
}

Many *C#* programmers prefer expression bodies when possible because they are shorter and easier to understand, at least once you get comfortable with the expression syntax.

## XML DOCUMENTATION COMMENTS

### SIDE QUEST

In Level 4, we covered adding comments with `//` and `/* ... */`. Let's look at the third approach: XML Documentation Comments.

Methods are an excellent tool for building reusable code. Some code is meant to be used by many people, even worldwide. **Console** and **Convert** are examples of that. People have written tools to dig through C# source code to automatically harvest comments connected to methods and other elements to generate documentation about their use. To allow these tools to be automatic, comments must be written in a specific format so that the tools can find and interpret them. This is the problem XML Documentation Comments solve.

The simplest way to start using XML Documentation Comments is to go to the line immediately before a method and type three forward slashes: `///`. When you type `///`, Visual Studio expands that into several comment lines that serve as a template for a documentation comment, allowing you to fill in the details. For example, I have added a simple XML documentation comment to the **Count** method:

```
/// <summary>
/// Counts to the given number, starting at 1 and including the number provided.
/// </summary>
void Count(int numberToCountTo)
{
    for (int index = 1; index <= numberToCountTo; index++)
        Console.WriteLine(index);
}
```

These documentation comments build on XML, which is why you see things written the way they are. If you are not familiar with XML, it is worth looking into someday. Filling this out allows tools to use these comments in the documentation, including Visual Studio.

| Challenge | Taking a Number | 100 XP |
|---|---|---|

Many previous tasks have required getting a number from a user. To save time writing this code repeatedly, you have decided to make a method to do this common task.

Objectives:

- Make a method with the signature `int AskForNumber(string text)`. Display the **text** parameter in the console window, get a response from the user, convert it to an **int**, and return it. This might look like this: `int result = AskForNumber("What is the airspeed velocity of an unladen swallow?");`.
- Make a method with the signature `int AskForNumberInRange(string text, int min, int max)`. Only return if the entered number is between the **min** and **max** values. Otherwise, ask again.
- Place these methods in at least one of your previous programs to improve it.

## THE BASICS OF RECURSION

Methods can call other methods as needed. Sometimes, it even makes sense for a method to call itself. When a method calls itself, it is called *recursion*. A simple but broken example is this:

```csharp
void MethodThatUsesRecursion()
{
    MethodThatUsesRecursion();
}
```

The above code shows why recursion is dangerous and requires extra caution. This code will never finish! When **MethodThatUsesRecursion** is called, we do the same things we always do when a method is called. We record where we are so we can return to the correct location, make room for any variables that the method has (none, in this case), and then shift execution over to the new method. However, that begins a second call to **MethodThatUsesRecursion**, which begins a third, a fourth, and so on. The computer will eventually run out of memory to store each method call's information. This code ultimately crashes instead of running forever.

But recursion can work if we can guarantee that we eventually stop going deeper and start to come back out. We need some situation where we do not keep diving deeper—the *base case*—and each time we call the method recursively, we must always get closer to that base case.

An example is the *factorial* math operator, represented with an exclamation point. The factorial of a number is the multiplication of all integers smaller than it. $3!$ is $3×2×1$. $5!$ is $5×4×3×2×1$. We could also think of $5!$ as $5×4!$ since $4!$ is $4×3×2×1$. We could use recursion to make a **Factorial** method:

```csharp
int Factorial(int number)
{
    if (number == 1) return 1;
    return number * Factorial(number - 1);
}
```

The first line is our base case. When we reach 1, we are done. For larger numbers, we use recursion to compute the factorial of the number smaller than it and then multiply it by the current number. Because we're always subtracting one, we will get one step closer to the base case each time we call **Factorial** recursively. Eventually, we will hit the base case and begin returning. (This code assumes you don't pass in 0 or a negative number.)

Recursion is tricky and easy to get wrong. It requires thinking about a problem at different levels at the same time. Don't worry if all you take away from this section is that methods can call themselves but require caution. It takes time to master recursion, but it is worth knowing it exists.

## Challenge Countdown 100 XP

> **Note:** This challenge requires reading *The Basics of Recursion* side quest to attempt.

The Council of French has summoned ye. New writing has appeared on the Tomb of Algol the Wise, the last True Programmer to wander this land. The writing strikes fear and awe into the hearts of the loop-loving people of French: "The next True Programmer shall be able to write any looping code with a method call instead." The senior Counselor, scared of a world without loops, asks you to put your skill to the test and rewrite the following code, which counts down from 10 to 1, with no loops:

```csharp
for (int x = 10; x > 0; x--)
    Console.WriteLine(x);
```

As you consider the words on the Tomb of Algol the Wise, you begin to think it might be correct and that you might be able to write this code using recursion instead of a loop.

## Objectives:

- Write code that counts down from 10 to 1 using a recursive method.
- **Hint:** Remember that you must have a base case that ends the recursion and that every time you call the method recursively, you must be getting closer and closer to that base case.

## LEVEL 14

### MEMORY MANAGEMENT

### Speedrun

- When you get done using memory, it needs to be cleaned up.
- The stack: When a method is called, enough space is reserved for its local variables and parameters (its stack frame). When you return from a method, space is reclaimed and reused. The stack's memory management strategy is most straightforward when data is always a known size.
- The heap: When data is needed, a free spot in memory is found. A reference is used to keep track of objects placed on the heap.
- The garbage collector has the task of inspecting things on the heap to see if they are still in use. If not, it lets the heap memory be reused.
- Some types are value types: they store their data in the variable's location in memory. All the numeric types (int, double, long, etc.), bool, and char are value types.
- Some types are reference types: string and arrays.
- Value semantics means two things are equal if their data elements are equal. Reference semantics means two things are equal if they're the same location in memory.

Now that we have learned about methods, and before we move on to object-oriented programming, it is time to look at how C# stores data for your variables in depth. This topic touches on some complex stuff, and I've taken a few shortcuts to keep things simple, but what is shown here is generally correct, mainly ignoring things like optimizations.

The concepts covered here are critical for all C# programmers to understand. Without this, you may find yourself creating subtle bugs with no knowledge of important conceptual ideas that would allow you even to attempt fixing them, unable to fix a problem right in front of you. Because of this topic's complexity and importance, I recommend reading this level more than once. Perhaps back-to-back, or maybe now and then after Part 2.
