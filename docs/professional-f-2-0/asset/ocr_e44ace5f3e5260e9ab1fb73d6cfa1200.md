Now, in C# you would wisely implement `ICloneable` and a generic `List<T>`. `DeepClone()` extension method to make this easier on yourself. However, the vast majority of the .NET framework is composed of `structs` and sealed classes that do not implement `ICloneable`. For this reason, separate deep clone extension methods for each `List-DataType` combination must be created.

```
let deepClone (list : List<List<Data>>) =
    let newList = new List<List<Data>>()
    list.ForEach ( fun data ->
        newList.Add( new ListData( data.Number, data.Name ) ) )
    newList
```

Thankfully, F# comes with a number of immutable data structures that, when used, eliminate these problems. Now, take a look at similar code that uses `F#` lists instead (for more information on `F#` lists see Chapter 5).

```
> let initialList = [ new ListData(1, "Johnny");
    new ListData(5, "Lisa");
    new ListData(3, "Mark") ];
val initialList : ListData list =
  [Number: 1, Name: Johnny; Number: 5, Name: Lisa; Number: 3, Name: Mark]
> let sortedList =
    let numberSelector (d: ListData) = d.Number in
    List.sortBy numberSelector initialList
val sortedList : ListData list =
  [Number: 1, Name: Johnny; Number: 3, Name: Mark; Number: 5, Name: Lisa]
> let reversedList = List.rev initialList
val reversedList : ListData list =
  [Number: 3, Name: Mark; Number: 5, Name: Lisa; Number: 1, Name: Johnny]
```

Notice that, after being constructed, you can always be confident about the contents of an `F#` list instance. It will never be unexpectedly changed by a call. Coupled with immutable list members, this makes it easy to reason about exactly what your code will do even before writing a test or walking through it in a debugger.

To further this ability to reason about code, functional programs are constructed with a different approach than those that are object oriented. As you may have noticed, instead of using classes to create black boxes, you are using immutable data structures and functions that return new data. This practice ensures that when viewing code it is easy to tell exactly what is being done and exactly where those effects are applied, even in the face of out-of-scope code changes.

# DATA MUTATION

One of the advantages of `F#` is that, although it encourages immutability, it is not a pure functional programming language. That is, `F#` allows for the mutation of data. This difference frees programmers to use the most expressive paradigm for the algorithm they are implementing, instead of being forced to use convoluted or inefficient code.