
## Pattern Matching

### WHAT'S IN THIS CHAPTER?

- Understanding patterns and pattern-matching
- Using pattern matching types
- Applying pattern guards
- Using active patterns

More so than any other construct thus far explored, pattern matching is what distinguishes F# from the other languages in the .NET family. Pattern-matching is a hallmark of the functional language, and its power is something that is rapidly finding its way (in various guises) into other languages.

### BASICS

Fundamentally, pattern-matching looks, on the surface, like a variation on the switch/case construct from the C-family of languages: A value is tested, and depending on its contents, one of several different "branches" of code is evaluated:

```
let x = 12
match x with
| 12 -> System.Console.WriteLine("It's 12")
| _ -> System.Console.WriteLine("It's not 12")
```

The syntax is somewhat similar to the switch/case of C#; broken down, a pattern-match consists of the following:

- The match keyword, preceding the expression to be evaluated
- The with keyword, indicating the start of one or more various values to compare against
- The vertical pipe character (|) at the start of each match clause to evaluate against
- A match clause, which can take one of several different forms as described later in this chapter
- The arrow (->), separating the match clause from the expression to execute if the match clause succeeds

As is consistent with F#'s syntax, the underscore (_) character acts as a wildcard when used: anything that doesn't match against preceding clauses will match against this one.

Note that unlike the switch/case from imperative languages, the pattern-match is an expression, meaning that it, too, yields a value when evaluated:

```
let y = match x with
  | 12 -> 24
  | _ -> 36
```

This means that the various clauses in the pattern-match must all yield compatibly typed values, just as with the if/then construct (see Chapter 4 for details).

Leaving the discussion there, however, you miss out on all the other fun things that pattern-matching can do, such as value extraction into local variable bindings:

```
let people = [
  ("Ted", "Neward", 38)
  ("Mark", "Richards", 45)
  ("Naomi", "Wison", 38)
  ("Ken", "Sipe", 43)
]
List.iter
  (fun (p) ->
    match p with
    | (fn, ln, a) ->
      System.Console.WriteLine("() ()*", fn, ln)
    | _ ->
      failwith "Unexpected value"
  )
people
```

Code snippet PatternMatching.fs

In the preceding code, the List.iter function executes the anonymous function against each of the string/string/int tuples in the list. (For more on lists and tuples, see Chapter 5; for more on anonymous functions, see Chapter 13.) The important part of this example is the first match clause: If the value matched is a three-part tuple — which F# infers because the match clause uses a three-part tuple syntax ((fn, ln, a)) — then the individual elements of the tuple are each bound to the local variables fn, ln, and a, respectively. Because the previous example never actually uses the third part of the tuple, we can again leverage the wildcard pattern to indicate that it is irrelevant to the remainder of the expression:

```
let people = [
  ("Ted", "Neward", 38)
  ("Mark", "Richards", 45)
  ("Naomi", "Wison", 38)
  ("Ken", "Sipe", 43)
]
List.iter
  (fun (p) ->
    match p with
    | (fn, ln, _) ->
      System.Console.WriteLine("() ()*", fn, ln)
    | _ ->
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
  new Person("Mark", "Richards", 45)
  new Person("Naomi", "Wilkson", 18)
  new Person("Amanda", "Sipe", 18)
]
List.iter
  (fun (p : Person) ->
    match (p.FirstName, p.LastName) with
    | (fn, "Sipe") ->
      System.Console.WriteLine("Hello, {0}!", fn)
    | (fn, "Richards") ->
      System.Console.WriteLine("Go away, {0}!", fn)
    | _ ->
      System.Console.WriteLine("Who the heck are you?")
  )
people
```

Code snippet PatternMatching.fs

Using pattern-matching to sift through a collection of data (such as the preceding Persons list) is a common idiom in F#, as is pattern-matching using the Option type to avoid null dereferences (and the subsequent exception) when searching through a collection of data. Of all the syntactic constructs in the F# language, pattern-matching is likely the most valuable — and thus the most important — to learn.

## PATTERN TYPES

A variety of different match constructs are available for use in the body of the match expression. Note that any of these can be combined with any other of the pattern types, allowing F# developers to “mix and match” as the mood suits them. This can sometimes create some surprising effects and can potentially lead to some surprising results — remember that matches are evaluated in a top-down fashion, and to help out, where possible, the F# compiler will assist as best it can in finding matches that will never allow any further match to succeed, or when the pattern-match leaves some particular value or range of values out. The compiler isn’t perfect, however, and when it detects an unmatched construct at runtime, a MatchFailure exception will be generated and thrown.

### Constant Patterns

As already demonstrated, a pattern-match can match against constant values in a manner entirely similar to that of the switch/case construct from any C-family language:

```
let x = (new System.Random()).Next(5)
let message = match x with
| 0 -> "zero"
| 1 -> "one"
| 2 -> "two"
| 3 -> "three"
| 4 -> "four"
| 5 -> "five"
| _ -> "Unknown: " + x.ToString()
```

![](img/1a8325e3442402ea66a50047eacf6e46_93_0.png)

Code snippet PatternMatching.fs

As might well be expected, the match only works if the value stored in x is equal to the value in an individual match clause, such that if x holds the value 3, the corresponding result for message will be "three". Officially, this evaluation of equality is done using the F# method FSharp.Core.Operators. (=) (defining operator methods is described in more detail in Chapter 8).

Note that null is an acceptable constant value to match against, though F# code in general frowns on the use of null, preferring to use Option types (see Chapter 5) instead, using None to represent no value.

Unlike the switch/case, multiple constants can be matched, allowing easy construction of state machines or truth tables:

![](img/1a8325e3442402ea66a50047eacf6e46_94_0.png)

```
let x = (new System.Random()).Next(2)
let y = (new System.Random()).Next(2)
let quadrant = match x, y with
| 0, 0 -> "(0,0)"
| 0, 1 -> "(0,1)"
| 0, 2 -> "(0,2)"
| 1, 0 -> "(1,0)"
| 1, 1 -> "(1,1)"
| 1, 2 -> "(1,2)"
| 2, 0 -> "(2,0)"
| 2, 1 -> "(2,1)"
| 2, 2 -> "(2,2)"
System.Console.WriteLine("We got {0}", quadrant)
```

Code snippet PatternMatching.fs

In the preceding code, the F# compiler will emit a warning about possible unmatched cases, because it cannot determine that the ranges of x and y are limited to 0 and 2. This is F# trying to help avoid a runtime exception, because it can't determine that the values of x and y will be limited to the range 0 to 2 (as defined by the Random.Next() method call).

### Variable-Binding ("Named") Patterns

If the match clause consists of a name beginning with a lowercase letter, then it is a variable-binding pattern, and it introduces a new local variable into which the value is bound for use in the expression to the right of the arrow:

```
let p = new Person("Rachel", "Reese", 25)
let message = match p.FirstName with
| fn -> "Hello, " + fn
System.Console.WriteLine("We got {0}", message)
```

Admittedly, this particular example is a bit contrived, because we could just as easily have obtained said value by simply the FirstName property on the Person object, but this will become much more useful when combined with some of the other patterns, such as tuple or list patterns. When combined with constant patterns, it allows for a useful "default" case:

```
let p = new Person("Rachel", "Apple", 25)
let message = match p.FirstName with
| "Rachel" -> "It's one of the Rachii!"
| fn -> "Alas, you are not a Rachii, " + fn
System.Console.WriteLine("We got {0}", message)
```
