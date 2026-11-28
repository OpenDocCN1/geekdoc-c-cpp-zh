
One option in this case is to catch the exception, check for certain conditions and handle the things you want, and then rethrow anything left over:

```
try
{
    throw new Exception("Message");
}
catch(Exception e)
{
    if (e.Message == "Message") { Console.WriteLine("I caught an exception."); }
    else { throw; }
}
```

The above is called “rethrowing the exception.” It allows you to throw the exact same exception that was caught, but with one limitation. The exception’s stack trace has now been moved away from the original place it was thrown (the third line in the sample above) and the system now thinks it was thrown at the site of the rethrow (the second to last line in the sample). That can be a little frustrating. It makes it more difficult to track down where a problem really originated.

In C# 6.0, there’s a better way: exception filters.

Exception filters allow you to add a bit of code to a catch block that can be used to filter whether an exception is actually caught or not. The syntax looks like the if-statements we introduced in Chapter 10 and have been using ever since:

```
try
{
    throw new Exception("Message");
}
catch(Exception e) if(e.Message == "Message")
{
    Console.WriteLine("I caught an exception.");
}
```

This approach is preferable to filtering by placing an if-statement inside of the catch block. The exception filter syntax is usually clearer, and it also avoids the problem we had in the earlier version where the stack trace was changed.

## Some Rules about Throwing Exceptions

When you are throwing exceptions, there are a few guiding principles that you should try to follow. Throwing exceptions can really do some crazy things to the flow of execution in your program, and so we want to take care to prevent bad things from happening when you do so.

At a bare minimum, you should not leave resources open that were opened before the exception was thrown. They should be closed first. This can usually be handled in a finally clause. But at a minimum, make sure that your program is still in a safe state.

Second, you want to revert back to the way things were before the problem occurred, so that once the error has been handled, people know the system is still in a valid state. A finally block can do this too.

Lastly, if you can avoid throwing an exception in the first place, that is what you should do.

## Delegates

### In a Nutshell

- A delegate is essentially a way to treat a method like an object, allowing you to store it in a variable, pass it as a parameter to a method, or return it from another method.
- To create a delegate, you use the **delegate** keyword, like this: `public delegate float MathDelegate(float a, float b);`. This delegate can now be used to keep track of any method with the same return type and the same parameter list.
- You can then use a delegate in a way that is very similar to a variable: `MathDelegate mathOperation = Add;`
- You can also call the method that is being stored in the delegate variable: `float result = mathOperation(5, 7);`

### Delegates: Treating Methods like Objects

We've done just about everything you can think of with variables. We've put numbers in them, words in them, and true/false values in them. We've created enumerations to define all possible values a variable can take on, and we've created structs and classes to store complicated variables with multiple parts, including methods to operate on that data.

Now we're going to take it a step further. What if we had a type of variable that we could put a method in? What if we could assign a method to a variable and pass it around, just like we've done with all of our other types of data? C# has this feature, and it is called a *delegate*. Treating methods like data may seem kind of strange at first, but there are many good uses for it.

### Creating a Delegate

Having laid out the background, it is time to take a look at how you'd actually create a delegate. Not all methods are interchangeable with others. With regular data, when we have this problem, we simply use different data types. That's why we have all of the built-in types and can create our own types when those aren't enough. Methods have the same kind of limitations, and delegates will have to account for that. When we create a delegate, we're going to say, "This type of delegate can store any method that has these parameters, and this return type."

Setting up a delegate is relatively straightforward. Delegates are typically created directly inside of a namespace, just like we've done before with classes, structs, and enums. As such, it is also pretty typical to put them in their own file.

This will probably make more sense with an example, so let's do that by creating a **MathDelegate**, which can be used to keep track of any method that can take two **ints** as input, and return an **int**. This could be used for things like an **Add** method, which takes two numbers, adds them together, and returns the result. Or a **Multiply** method, which takes the two numbers and multiplies them.

So to start, we'd create a brand new file for our delegate with a matching name. (If we're going to call our delegate **MathDelegate**, we'd call the file MathDelegate.cs, like usual.) In that file, to create a delegate, we'd simply put something like the following in there:

```
public delegate int MathDelegate(int a, int b);
```

So our whole MathDelegate.cs file should look something like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Delegates
{
    public delegate int MathDelegate(int a, int b);
}
```

Looking at this, you can probably see that this has a lot of similarities to declaring a method, with the exception of adding in the **delegate** keyword. As we'll soon see, we'll be able to create variables that use this delegate type (**MathDelegate**) to store any method that has this same parameter list and return type. (That is, requires two **int** parameters and returns an **int**.

### Using Delegates

The first thing we need to actually use delegates is some methods that match the delegate's requirements: two **int** parameters and returns an **int**. I've gone back to my main **Program** class, where the **Main** method is located, and created these three methods, all of which match the requirements of the delegate:

```
public static int Add(int a, int b)
{
    return a + b;
}

public static int Subtract(int a, int b)
{
    return a - b;
}

public static int Power(int baseNumber, int exponent)
{
    return (int)Math.Pow(baseNumber, exponent);
}
```

To create a delegate-typed object, we simply create a variable with a delegate type, like the MathDelegate type we just created. Like with a normal variable, we can assign it a value, but in this case, that value will be the name of a method that matches the delegate:

```
MathDelegate mathOperation = Add;

int a = 5;
int b = 7;

int result = mathOperation(a, b);
```

On the last line, you see we can also use the variable, calling whatever method it happens to be storing at that particular point in time. Doing this looks like a normal method call, except that it “delegates to” or hands off execution to whatever method happened to be stored in the delegate variable at the time.

If you’ve never seen anything like this before, it may look kind of strange. But I hope you can start to imagine how delegates could be helpful, allowing you to dynamically change which method is called at runtime. As we move through the next few chapters, we’ll see how they can be used as a part of events (Chapter 31), lambda expressions (Chapter 35), and query expressions (Chapter 36). They will be the foundation for a lot of really powerful features in C#.

### The Delegate and MulticastDelegate Classes

Now that we’ve got a basic understanding of C#’s syntax when dealing with delegates, it’s time to look under the hood and see what the C# compiler does with a delegate that you define. This will help explain some of the nuances of delegates, and should help you see delegates from another perspective.

A delegate is just syntactic sugar around a class. The .NET Framework defines a Delegate class. When you create a delegate, the C# compiler will turn it into a class that is derived from Delegate. Specifically, it will be derived from MulticastDelegate, which is derived from Delegate.

You are not allowed to create a class that directly derives from either of these manually (class MyClass : MulticastDelegate is not legal code). Only the compiler is allowed to derive from these special classes.

The Delegate and MulticastDelegate classes define the core functionality of delegates. On top of that, the C# language itself heaps a thick slab of magic and a pile of syntactic sugar on top to provide programmers with cleaner syntax for working with delegates.

The key thing to learn from this is that it’s just a class, like the many other classes that we’ve now dealt with. This has several implications that are worthy of mention:

- You can declare a new delegate type anywhere you can declare a new class.
- A variable that stores a delegate can contain null.
- Before invoking the delegate, you should check for null first if there is any possibility that the variable actually contains a null reference.
