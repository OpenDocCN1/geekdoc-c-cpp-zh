To be straightforward about it, any case where a traditional object-oriented developer would consider using a Composite pattern (from Design Patterns: Elements of Reusable Object-Oriented Software by Erich Gamma, Richard, Helm, Ralph Johnson, and John Vlissides, also known as the Gang-of-Four book) can most likely be replaced by a discriminated union and result in a much smaller code base.

Discriminated unions also make the State pattern (again, from the Gang-of-Four book) trivial to code and implement:

```
type State =
  | New
  | Opened
  | Closed
member s.Open() =
  match s with
  | New => Opened
  | Opened => Opened
      failwith "Error to Open an Opened state"
  | Closed => Opened
member s.Close() =
  match s with
  | New =>
      failwith "Error to Close a New state"
  | Opened => Closed
  | Closed => Closed
```

And again, thanks to the compiler-checking the F# compiler can do in the pattern-matching constructs, if a new state is added to the discriminated union, any pattern-matching code that fails to incorporate that new state immediately triggers a compiler error.

# STRUCTS

Structs, also known within the .NET lexicon as “value types,” are not objects in the traditional sense. Instead, value types are types that intend to be hosted inside other objects, or are simple enough that they represent a real, tangible value, à la numbers. All the .NET primitive types are value types — this was a deliberate design decision on the part of the .NET team, specifically so that the .NET environment can avoid the bifurcated type system that Java has, yet still avoid the overhead (such as garbage collection) that accompanies full objects.

> For more on .NET value types, see http://msdn.microsoft.com/en-us/library/34dy8tws(VS.71).aspx.

To create a value type in F#, the type keyword again comes into play, like so, for a value type that intends to represent a Cartesian point on a 2D graph:

```
{<Struct>}
type Point =
  member this.X = 0
  member this.Y = 0
```