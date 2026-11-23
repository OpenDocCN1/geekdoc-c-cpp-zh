In some cases, your first inclination might be to check the order of that list as a precondition. However, ensuring the correct ordering of a list is an O(n) operation. As previously shown, you could just rule the list each time the function is called, but this is an O(nLog(n)) operation. Wouldn’t it be better if you could somehow encode the ordering of the list in its type?

As you’ll see in this section, by leveraging discriminated unions you can both enforce these states for function inputs and label the state of your function outputs.

# ## Option as an Example

A great place to start when thinking about the F# type system is the option type. As discussed in Chapter 5, “Composite Types,” the option type allows you to encode the lack of a value in a much more type safe way than null. The reason the option type is such a great place to start is that this same idea of encoding meaning in the type system can be used in many other ways.

```
```
let getFormattedWebData url =
    let webData = getWebData url
    match webData with
    | Some(data) ->> formatData data
    | None ->> None
```
```

Option wraps another type and must be explicitly unwrapped later to be used. The returned information about the state must be dealt with before the data can be touched. As `Option<T>` must be explicitly checked before being opened, you are forced to verify its contents before trying to perform any computation with it. The great value in this is that when you have instances of types that aren’t options, you can be sure that they contain a value. This is in contrast with null, which may always be present and so must repeatedly be checked for, thus littering your code with frequent precondition checks and potentially causing unexpected runtime null reference exceptions.

Now, it is important to know that when dealing with standard CLR libraries you may still encounter null in F#. In these cases it is always best to wrap these calls to return an option type immediately. However, when using with the F# specific libraries, the option type is used by default and this need not be a consideration.

# ## Encapsulating State in Types

You just learned about how the option type gives you the advantage of no longer having to perform runtime precondition null checks on data’s state as your checks are instead being enforced by the type system. This same idea can be extended beyond simply replacing null. In actuality, it can be used to encode and enforce any discretely identifiable piece of state information.

As a trivial example, consider an ordered list. With some algorithms the difference between having an appropriately ordered data set or an unordered data set can be the difference between O(n) and possible O(n^2) performance. Others, which are written to depend on ordering, will not function at all.

One example of the later is the removal of duplicates. With a sorted list this is a simple O(n) operation. Without ordering, this process requires a completely different, and much more complex, algorithm.