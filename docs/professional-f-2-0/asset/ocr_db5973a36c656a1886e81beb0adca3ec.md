```
}
List.iter
(fun (p) ->
match p with
| (fn, ln, _) ->
System.Console.WriteLine("() (1)", fn, ln)
| ->
failwith "Unexpected value"
)
people
```

Code snippet PatternMatching.fs

The match expression itself doesn't just have to be a variable, and frequently serves as a way to make values easier to match inside of match clauses:

```
let p = new Person("Ken", "Sipe", 45)
let lastName = match (p.FirstName, p.LastName, p.Age) with
| ("Ken", "Sipe", _) -> p.LastName
| _ -> ""
```

> Many of the examples in this chapter reference the Person class, which is defined in Chapter 8.

In this case, the match expression is a three-part tuple, built from the three properties of the Person type (FirstName, LastName, and Age). Thus, only if p.FirstName matches against the constant value "Ken", p.LastName matches against "Sipe", and p.Age matches against any value (because of the use of the wildcard _) will the expression to the right side of the arrow be evaluated. If the match isn't made, the second match clause, the wildcard expression, will be matched, yielding an empty string.

Just because Person has three properties on it doesn't mean we have to use all those properties; because we don't care about the age of the Person p, the above expression could have been written more simply as:

```
let p = new Person("Ken", "Sipe", 45)
let lastName = match (p.FirstName, p.LastName) with
| ("Ken", "Sipe") -> p.LastName
| _ -> ""
```

Again, the match is defining a tuple out of p.FirstName and p.LastName and then matching it against possible expression types and values to find a block of code to execute.

This capability to match a variety of possible types and values and bind those values into local variables for later use makes pattern-matching a valuable construct for performing data-manipulation tasks against a collection, such as a list:

```
let people = [
new Person("Ted", "Neward", 38)
new Person("Ken", "Sipe", 43)
new Person("Michael", "Neward", 16)
new Person("Matthew", "Neward", 9)
```