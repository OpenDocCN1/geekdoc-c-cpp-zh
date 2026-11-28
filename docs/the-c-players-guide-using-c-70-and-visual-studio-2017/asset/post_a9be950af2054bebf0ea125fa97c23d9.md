
public delegate TResult Func<in T1, in T2, in T3, out TResult>(T1 arg1, T2 arg2, T3 arg3);

The three generic type arguments that are used as inputs (**T1**, **T2**, and **T3**) all are marked with the **in** keyword, making them contravariant. The one that is used as an output (**TResult**) is marked with **out**, making it covariant.

To further illustrate the variance point, what this means is that if you have a variable of type like this:

```
private Func<Ship, Ship, GameObject> shipMuxer;
```

You can assign it any of the following functions as a value:

```
private GameObject DoStuff(Ship a, Ship b, Ship c) { /* ... */ }
private Ship ReturnAShip(Ship a, Ship b, Ship c) { /* ... */ }
private GameObject ExpectGameObjects(GameObject a, GameObject b, GameObject c) { /* ... */ }
private Ship ExpectAndReturnAShip(object a, object b, object c) { /* ... */ }
```

## Advanced Namespace Management

In Chapter 27 we discussed namespaces in depth. There are a few weird corner cases that we ignored in that chapter, simply because they have few practical uses. But since they are a part of the language, these corner cases are worth a brief mention here in this chapter.

In certain cases where names of classes and namespaces get reused, the C# compiler may get confused about what you're referring to. For example, while we're familiar with the **Console** class in the **System** namespace, imagine if you made a class called **System** that had a method called **Console** in it. At this point, **System.Console** is ambiguous.

The first rule here is, “Don’t do that.” Avoid name collisions between classes and namespaces whenever possible. It’s not just confusing to the compiler, but to humans as well. So avoid it wherever possible.

On the other hand, sometimes the mess was caused by the exact wrong combination of third-party libraries, and you have no choice.

To resolve these scenarios, use the **global** keyword with the namespace alias operator (:) shown below:

```
global::System.Console.WriteLine("Hello World!");
```

The **global::** indicates that the compiler should start searching for names (namespaces or type names) starting all the way up at the top of the system. (This top level is called the global namespace.)

On a related note, there are a few occasions in which you need to reference two versions of the same assembly or dependency. This, too, should be avoided whenever possible.

But when it’s unavoidable, the way to deal with it is with an *external alias*. An external alias allows you to bring in the code in a DLL under a separate “root” namespace, alongside the global namespace, with a different name of your own choosing.

To do this, you must do two things. First, you must apply a namespace alias to the DLL that you’re referencing. This is not hard to do:

- 1. In the Solution Explorer, in your project, under the References element, find the assembly that you want to give an alias to.
- 2. Right-click on it and select **Properties**.
- 3. Look for the property called **Aliases**. By default, this will say “global”. Simply change this to another value. For example, “MyAlias”.

In code files that want to use this alias, put code similar to the following at the very top of the file:

```
extern alias MyAliases;
```

Note that extern aliases must go before anything else in the file, including the rest of your using directives.

At this point, everything in your new aliased namespace is accessible like you're used to, with your alias prepended to the front. So you can add using directives for it, reference types in it with fully qualified names, etc.

Additionally, you can access stuff in this namespace using the namespace alias operator (::) as well: MyAlias::My.Namespace.MyClass. This helps illustrate that your extern alias is not under the global namespace, but is at the root level beside it.

Remember, these are situations that are best avoided. If you have a different way around needing to use the global:: namespace reference or extern alias, you should. But it is good to know that things are in place to work through the problem if it becomes unavoidable.

## Checked and Unchecked Contexts

In Chapter 9 we discussed overflow errors. To recap, when you do some math that causes your integral numbers to go beyond their allowed limits, you run into overflow. By default, the value is “truncated” and the number wraps around. For example, the following code outputs -2147483648, which is int.MinValue.

```
int x = int.MaxValue;
x++;
Console.WriteLine(x);
```

The code above, by default, wraps around when we exceed the maximum value. (Note that this does not apply to floating point numbers. They just become infinity instead.)

Most scenarios won't push you into overflow at all. If it's a threat, you do upgrade to a larger data type, like using long instead of int, or int instead of short. In other cases, if you do wrap around, it's not that big of a deal. But in some cases, wrapping around causes huge problems. Suddenly the number goes from a big number to a small one. If that the balance of your bank account, you're going to be sad that it changed like that without you even being told.

This is because by default, C# code runs in an unchecked context. That is a way of saying the runtime doesn't care if something overflows. It doesn't even check for it. It just allows the bits to be reinterpreted as the truncated value.

On the other hand, you can specify in your C# code that some math operation should be ran in a checked context instead.

```
int x = int.MaxValue;
checked
{
    x++;
}
Console.WriteLine(x);
```

If you do this, then instead of wrapping around, an OverflowException will be thrown. When this happens, you can optionally catch it and handle it however you feel you need to, as we discussed back in Chapter 30.

Likewise, you can also specify that a section of code should always be done in an unchecked context:

```
int x = int.MaxValue;
unchecked
{
    x++;
}
Console.WriteLine(x);
```

Unchecked is the default. So why have a keyword that specifies this?

It turns out you can set the entire application to be either checked or unchecked by default by setting an option on the compiler. If you have set up the application to be checked by default, then being able to specify that a certain computation must be unchecked is useful.

To specify that an application (or a single project) should be checked, you can either add the `/checked+` compiler command line argument (or `/checked-` to turn it off) or if you prefer to do this in the UI itself:

- - Right-click on a particular project in your Solution Explorer.
- - Choose Properties.
- - Select the Build tab.
- - Push the Advanced button.
- - In the Advanced Build Settings dialog that comes up, check or uncheck the box that is labelled “Check for arithmetic overflow/underflow”.

Whether something is checked or unchecked is not usually something you need to worry about. Usually you don’t care because you won’t run into a place where overflow can even happen or you don’t care that it wraps around as the default behavior. But in cases where it matters, it is nice to know that you have options to control it.

## Volatile Fields

In this section, we are going to talk about C#’s volatile keyword and some related concepts that help to paint a picture of what it does and why.

This topic is another one of those dark corners of C#, and of programming in general.

## Program Order and Out-of-Order Execution

The first point of interest here is to describe two closely related concepts called program order of instructions and out-of-order execution. When you look at a chunk of source code like the following, you make the assumption that things will happen in the order you see it:

```
int x = 3;
x += 7;
int z = 10;
```

This is a key tenet of procedural programming. Things happen one after the next.

As it so happens, sometimes either the compiler or the hardware itself is able to see that it can get more things done faster if it can rearrange the order of some of the instructions, or run the instructions in parallel. The last line in the above code is a good example of this. The int z = 10; could actually be completed (or at least started) before the x += 7 completes.

The value in allowing the hardware to rearrange instructions or interleave instructions is clearer when you recall that each line of C# code that you write tends to compile down to multiple binary instructions.

The ability for hardware to reorder instructions is called out-of-order execution. It is a key way that hardware can run code more quickly. When performing out-of-order execution, the hardware still guarantees that any changes it makes will still appear as though it were executed in program order.
