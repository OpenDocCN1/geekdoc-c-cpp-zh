# Array Access

Accessing the members of the array, as shown earlier in the discussion of looping through the list to initialize its members, is done through the [] method on the array:

```
let people = [|
    ("Ted", "Neward", 38, "Redmond", "WA")
    ("Mark", "Richards", 45, "Boston", "MA")
    ("Rachel", "Appel", 27, "Pittsburgh", "PA")
    ("Neal", "Ford", 43, "Atlanta", "GA")
    ("Maeem", "Wilson", 35, "Seattle", "WA")
|]
let thirdPerson = people.[2]
```

Note that the "dot" in the usage here is required — the F# language wants to be consistent, and so treats the [] as a method invocation, to keep it in line with the other methods, such as those inherited from System.Array, that are accessible. (Fortunately, the F# compiler will "do the right thing" with this expression, turning it into a single-opcode expression when emitting the bytecode, so no performance is lost by doing so.)

Modifying the contents of the array is as easy as putting the access expression on the left side of the assignment operator:

```
// Happy Birthday, Mark!
people.[2] <- ("Mark", "Richards", 46, "Boston", "MA")
```

As with any use of arrays on the .NET platform, this modifies the array by storing a new reference to an object and has no effect on the object originally referenced.

# Array Functions

The Array module provides a large number of methods that can operate on arrays and provides a much richer set of functionality for arrays than that provided by the BCL. Using them typically requires nothing more than to provide the array instance on which to operate and any parameters needed by the operation (such as the function to apply to each of the array elements). For example, to iterate over an array and display its contents, the C# or Visual Basic programmer may be tempted to write the iteration loop manually:

```
let array = Array.create 10 0
for i = 0 to array.Length - 1 do
    System.Console.WriteLine(array.[i])
```

Doing this requires the developer to extract the element out of the array using the integer index and can be awkward in certain situations. Like C# and Visual Basic, F# permits a form of for to handle the details of iteration internally and simply provide the element to the body of the loop for processing:

```
for p in array do
    System.Console.WriteLine(p)
```

However, functional programmers find this more easily done by passing a (typically anonymous) function containing the "operation" code (the body of the loop, in this case) directly to the