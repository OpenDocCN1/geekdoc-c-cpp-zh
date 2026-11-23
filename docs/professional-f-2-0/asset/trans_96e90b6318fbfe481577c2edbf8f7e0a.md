

in every pixel in the equivalent of a 20MP image, my tests saw only a 10% performance improvement. Also, it's important to always keep in mind that value types are copied when passed unless they are inside an array or another reference type. This means that when you mutate them the changes will not show up in any parent function or method.

## SUMMARY

As you saw in this chapter, F# gives you the tools to mitigate many of the problems inherent in object-oriented programming by providing a set of useful data constructs. Data immutability helps make your programs safe, parallelizable, and easy to understand.

However, F# neither enforces your use of immutable data structures nor good mutation practices. Without proper application F# code can be just as buggy, rigid, and difficult to maintain as any other language. This especially goes for the optimizations mentioned in the performance considerations section of this chapter. As the benefits only rarely outweigh the risks, it is best to always optimize only after your profiler has shown a problem. If you take only one thing away from this chapter, make it the careful consideration of all variables mutable.

## Data Types

### WHAT'S IN THIS CHAPTER?

- Understanding ambiguously defined data
- Encapsulating state in types
- Leveraging discriminated unions
- Defining recursive data types

Specifying types is often thought of as merely a way to tell your computer how to handle the contents of some location in memory. However, as time has progressed, it has been discovered that data types actually can do much more. Beyond telling the compiler which operations to perform on binary data, types can provide a powerful way to label the conceptual meaning of your data. In effect, they become contracts about the semantic meaning of that data. Both data and functions labeled in this way are easier to reason about and can help to ensure the correctness of your code.

### AMBIGUOUSLY TYPED DATA

A problem rife in current mainstream design methodologies is the frequent use of ambiguously typed data. A bool, a double, an exception and a null are all very general. They each carry no meaning other than that which is given to them by their surrounding context. The compiler can do nothing to check if your method inputs, and their internal uses are valid.

What's stopping you from passing a double that represents a probability into a method that wants a specific scalar measurement? Even NASA, with its legendary software QA, has experienced defects of this type. One of these failures has even caused the failure of a very expensive mission. You may be surprised to learn that null references and mishandled exceptions are exactly the same class of defect. They are both caused by inadequately constrained inputs and outputs. They both also cost countless hours wasted bug-fixing time each year.

To combat this, F# has two features: units of measure (See Chapter 3, “Primitive Types”) and discriminated unions (See Chapter 7, “Composite Types”). Units of measure allow you to give semantic meaning to basic types and ensure that they are not allowed in places they don’t belong. Discriminated unions allow you to do the same but for any type of function inputs and outputs. In leveraging these constructs you can greatly reduce the number of bugs in your programs.

### FAILING FAST

The fail fast methodology applies well to all types of programming. When a program is designed to fail fast, computation isn’t wasted, incorrect state changes are not made, and you are left in a better situation to correctly compensate for the specific type of failure right when it happens.

In using object-oriented design, you often think of failing fast as most important because incorrect state changes must be avoided at all costs. However, in statically checked functional programming, you think of failing fast to prevent incorrect programs from ever executing in the first place. Compile time is the fastest time of failure, the easiest to correct, and has the least impact on your users. The more classes of error that your compiler can protect you from, the more likely your code is to be correct after the first successful compilation.

### SPECIFICITY

As mentioned in the chapter overview, using runtime preconditions to constrain data is a less than ideal solution. This practice greatly increases the chance of runtime failure from untested edge cases or errors introduced by the modification of code. If instead you can encode the specific meaning and constraints implied by that meaning into your types, you can easily avoid most of these types of errors. F#’s powerful type system allows you to do just that, and without a significant increase in the size of your code, a decrease in its performance or an increased maintenance cost.

In the data safety section of Chapter 14, “Immutable Data,” you saw how immutability can help enhance your ability to reason about code. However, although it is easier to reason about the state of an immutable list, immutability in no way constrains its contents. That is, you can still pass an unordered list into a function that requires an ordered one.

![](img/1a8325e3442402ea66a50047eacf6e46_245_0.png)

```
let nLargestNumbers n sortedNumbers =
    let rec nFirstElements n list =
        match n with
        | 0 -> []
        | _ -> match list with
                | [] -> []
                | h::t -> [ h ] @ nFirstElements (n - 1) t
nFirstElements n sortedNumbers
```

*Code snippet nLargestNumbers.fs*

In some cases, your first inclination might be to check the order of that list as a precondition. However, ensuring the correct ordering of a list is an O(n) operation. As previously shown, you could just sort the list each time the function is called, but this is an O(nLog(n)) operation. Wouldn’t it be better if you could somehow encode the ordering of the list in its type?

As you’ll see in this section, by leveraging discriminated unions you can both enforce these states for function inputs and label the state of your function outputs.

### Option as an Example

A great place to start when thinking about the F# type system is the option type. As discussed in Chapter 5, “Composite Types,” the option type allows you to encode the lack of a value in a much more type safe way than null. The reason the option type is such a great place to start is that this same idea of encoding meaning in the type system can be used in many other ways.

```
let getFormattedWebData url =
    let webData = getWebData url
    match webData with
    | Some(data) -> formatData data
    | None -> None
```

Option wraps another type and must be explicitly unwrapped later to be used. The returned information about the state must be dealt with before the data can be touched. As `Option<T>` must be explicitly checked before being opened, you are forced to verify its contents before trying to perform any computation with it. The great value in this is that when you have instances of types that aren’t options, you can be sure that they contain a value. This is in contrast with null, which may always be present and so must repeatedly be checked for, thus littering your code with frequent precondition checks and potentially causing unexpected runtime null reference exceptions.

Now, it is important to know that when dealing with standard CLR libraries you may still encounter null in F#. In these cases it is always best to wrap these calls to return an option type immediately. However, when using with the F# specific libraries, the option type is used by default and this need not be a consideration.

### Encapsulating State in Types

You just learned about how the option type gives you the advantage of no longer having to perform runtime precondition null checks on data’s state as your checks are instead being enforced by the type system. This same idea can be extended beyond simply replacing null. In actuality, it can be used to encode and enforce any discretely identifiable piece of state information.

As a trivial example, consider an ordered list. With some algorithms the difference between having an appropriately ordered data set or an unordered data set can be the difference between O(n) and possible O(n^2) performance. Others, which are written to depend on ordering, will not function at all.

One example of the latter is the removal of duplicates. With a sorted list this is a simple O(n) operation. Without ordering, this process requires a completely different, and much more complex, algorithm.

