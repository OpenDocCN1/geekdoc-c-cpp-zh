The Action data type is derived from the underlying data type CompoundTerm that is derived from Term. It represents an immutable type whose values are actions.

The main methods to use and create accessible actions are the following. The same methods can also be used for the CompoundTerm type but are most relevant when manipulating actions.

# Create(string, params IComparable[])

Static method that creates an action with the given string name and an array of .NET values. Values that are not terms are converted into terms.

For example, Action.Create("A", 5, new Set<string>({"c", "b"})) creates the action A(5,Set<string>({"c", "b"})).

# Parse(string)

Static method that parses the given string into an action.

For example, Action.Parse("A(5,Set<string>({"c","b"})") creates the action A(5,Set<string>({"c", "b"})).

# Name

Returns the name of (the function symbol of) the action.

For example, given an action a as above, a.Name is the string "A".

# this[int]

An action has an indexer that, for each valid argument position k of an action a, takes the kth subterm of a and returns the underlying .NET value as an IComparable. If the kth subterm of a does not have a valid, context independent, interpretation as a .NET value, then the returned value is the term itself.

For example, given a as above, (int)a[0] is the integer 5, (Set<string>)a[1] is the set containing the strings "c" and "b", a[2] throws an InvalidOperationException.

As another example, let a be the action Foo(bar(3), "baz"), then (Term)a[0] is the term bar(3) and (string)a[1] is the string "baz".