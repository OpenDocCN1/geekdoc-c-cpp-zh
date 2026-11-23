
```
var getRelevantSalesVolumes = Functional.Compose(getOrderedSalesVolumes, take);
```

The resulting function, getRelevantSalesVolumes, takes a sequence of Customer objects and returns a new function, which, given an int parameter, returns a sequence of at most n elements, consisting of the top SalesVolumes from the sequence of Customers. In other words, getRelevantSalesVolumes is a curried-format function that takes two parameters, a sequence of Customer objects and an int value n, and returns a sequence of at most the highest n SalesVolume values from the Customer objects.

By uncurrying getRelevantSalesVolumes, a function can be created that has exactly the right signature:

```
var uncurriedGetRelevantSalesVolumes = Functional.Uncurry(getRelevantSalesVolumes);
```

Finally, composition can be used again, to combine uncurriedGetRelevantSalesVolumes with avgCalculator. avgCalculator needs an argument that is a sequence of decimal values to calculate an average over, and that's exactly what uncurriedGetRelevantSalesVolumes delivers. Here's the result:

```
var salesVolumeAverage = Functional.Compose(uncurriedGetRelevantSalesVolumes, avgCalculator);
```

That's the final result. salesVolumeAverage is now a function that conforms exactly to the call syntax previously discussed:

```
var avg = salesVolumeAverage(getCustomers(), 3);
```

## SUMMARY

This chapter has taken the techniques that are available for function construction to the limit and beyond. Composition and partial application are the tools that enable you to treat functions as building blocks, and while they compare to object oriented techniques with similar purposes, they have their own priorities and advantages. It depends on your work environment and team, your projects and tasks, as well as many other factors, to which extent you'll find yourself using the language techniques described in this chapter. But whatever you decide, you know your options now, and you know where the limits are.

## 15

## Optional Values

### WHAT'S IN THIS CHAPTER?

- Expressing the lack of values
- The implementation of an Option type

Programmers of languages derived from C have long been familiar with null as a representation of “nothing.” In spite of common disadvantages that date back as long as the keyword null itself, the concept is still around today. Functional languages have a different heritage when it comes to expressing “nothing” and the approaches used there can also be mirrored in C#.

### THE MEANING OF NOTHING

When dealing with data in computers, there is always the dilemma of representing “nothing.” This problem is indeed special because in working with data outside the computing world, it’s rarely much of an issue. Imagine a printed form on paper, with fields for values. Simply doing nothing — not filling in any one of the fields — results in the field representing nothing, automatically. There are no additional steps to be taken to make it obvious to anybody who reads the form that this field has not been filled in.

For computers, the situation is different, and this goes back to the fact (without going into the physics of it) that any byte in a computer’s memory always has a value. That value might start out being quite random, and depending on the memory management system you’re working with, it might have a standard default value when it is made available to you as a programmer. But the point remains: there’s always a value. There is no built-in way of saying, “This byte contains nothing.”

Many imperative languages, and especially those with elements that go back to C, have singled out the value 0 (zero) for the purpose of meaning “nothing.” Of course such a value must be distinguishable from all other values that mean “something.” I’m sure many of you remember writing algorithms where some integer variable was assigned a magic value of –1 (or something similar) at the start, as a default or starting value. Very generally speaking, the zero value seemed like a good idea under the assumption that memory locations would regularly store pointers to other memory locations, and because a pointer to zero is not a valid pointer in most memory models, it seems quite safe to use for the “nothing” case. To account for those architectures in which zero is, in fact, a valid pointer, the C language introduced the keyword null to represent that empty pointer — of course, it wouldn’t actually have to be equal to zero on every single platform targeted by the C language, but the concept is the same.

For many use cases the value null is obviously less useful. If computers only ever stored pointers to memory locations in all their memory locations, where would that leave you with regard to data? There have to be other data types available to programmers, where bytes are interpreted differently. C had only very few of those, but many later languages came along with lots of data types. The problem of those data types not having a language-supported official value for “nothing” was typically not solved by the language designers.

In C# 2.0 and .NET 2.0, Microsoft introduced nullable types. These are essentially a solution to the preceding problem, and they are very similar to the option type implementation that is going to be the subject of the rest of this chapter. Nevertheless, the option type is a slightly more unified approach to the problem, and it also reflects a mechanism that exists in many functional languages. It moves the understanding of “nothing” away from the C-derived null value, which is really quite meaningless in a managed language anyway. In contrast to nullable types, option<T> can be used with reference types as well as value types — there is some potential for confusion in these cases, but the advantages of having a unified system seem to outweigh those.

It should be mentioned that there is a type Option<T> in F#, which has been used to an extent as a template for the C# implementation. But to prevent any complaints about copied code, the C# type has been implemented from scratch, to support a similar public API.

### IMPLEMENTING OPTION(AL) VALUES

The basic structure of the class Option<T> is obvious: in addition to a value of type T, it stores a flag that says whether the value has been set. The type is immutable, so it is during construction that this decision is made: does the new instance represent an actual value or “nothing”?

It doesn’t make much sense to create loads of new instances of Option<T> that all represent “nothing” for any given type T. So the “nothing” case is covered by a single instance of the class, which is made available through a public field called None. Here’s what the class may look like at this point (this is not what is actually in FCSlib; read on for that):

```
public sealed class Option<T>
{
    private readonly T value;
    public T Value
    {
        get { return value; }
    }
    private readonly bool hasValue;
    public bool HasValue {
        get { return hasValue; }
    }
    public bool IsSome {
        get { return hasValue; }
    }
    public bool IsNone {
        get { return !hasValue; }
    }

    public Option(T value) {
        this.value = value;
        this.hasValue = true;
    }

    private Option() {
    }

    public static readonly Option<T> None = new Option<T>() {
    };
}
```

To create an option type instance, the code would look like this now:

```
var intVal = new Option<int>(42);
var intValNothing = Option<int>.None;
```

In both cases it is necessary to specify the actual value type explicitly because type inference doesn't work in these scenarios. It is possible, though, to create a helper function to create instances of Option<T>, and if this uses a generic type parameter on the method instead of the class, it can benefit from type inference. Here's a first version of the class Option (non-generic), incorporating such a helper method:

```
public sealed class Option {
    public static Option<T> Some<T>(T value) {
        return new Option<T>(value);
    }
}
```

This allows you to create instances of Option<T>, which contain values, like this:

```
var intVal = Option.Some(42);
var doubleVal = Option.Some(37.5);
var boolVal = Option.Some(false);
```

With the implementation up to this point, there are still some usability issues. For example, value equality isn't what it should be. Look at this piece of code:

```
var intVal = Option.Some(5);
var intVal2 = Option.Some(5);

if (intVal == intVal2)
    Console.WriteLine("Values are equal");
```
