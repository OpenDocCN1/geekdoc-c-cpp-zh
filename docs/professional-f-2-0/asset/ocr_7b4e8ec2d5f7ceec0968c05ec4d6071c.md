For those situations where a developer wants to smash two lists together, F# provides the @ (concatenation) operator, which takes lists and produces a new list out of the combined contents:

```
let concatList = listOfIntegers @ concatList
// [ [ 1; 2; 3; 4; 1; 2; 3; 4; ]
```

In each of these cases, the resulting list is a list of a single type, whether int, string or the tuple type (string * string * int * string * string).

Because lists are so common in F# code, the language provides a particular type syntax for describing lists, that of appending the list element type with the suffix “list.” Thus, the respective types of the lists viewed so far would be described by F# as:

```
listOfIntegers : int list
listOfStrings : string list
listOfPeopleTuples : (string*string*int*string*string) list
listOfFloatsToTen : float list
condensed : int list
forBuiltList : int list
concatList : int list
```

In certain scenarios, it will be helpful (or necessary) to create a list that contains more than one type, but trying the naive approach fails miserably:

```
let notWorthyApproach = [ 1; "2"; 3.0; ]
```

This is because the compiler looks at the first element of the list, an int, and assumes that the rest of the list should also be int values, which the successive two values clearly are not.

For those situations demanding a “list of everything,” the F# language allows for an “object list,” though the syntax will often require a type descriptor to force the compiler to see it as such:

```
let objectList : obj list = [
(1 >: obj)
("2" >: obj)
(3.0 >: obj)
]
```

The “upcast” operators are required here for the F# compiler to see them in their obj form (instead of assuming them, as it would naturally, to be literals of their declared type — int, string, and float, respectively), and the parentheses around the upcast is necessary to see it all as one expression. (The awkwardness here is arguably a deliberate decision, because F# would much rather programmers figure out more strongly typed ways of interacting with lists.)

# List Access

When initialized, elements of a list can be accessed using a variety of approaches.

The first approach is to use the Head and Tail properties on the list instance itself, which returns the first object in the list and the remainder of the list (as a list), respectively:

```
let people = [
("Ted", "Neward", 38)
("Mark", "Richards", 45)
```