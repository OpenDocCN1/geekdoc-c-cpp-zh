In fact, these functions are used much less in ML than their equivalents in Scheme, because ML's pattern-matching ability makes them unnecessary. In ML, if we want to identify the head and tail of a list L, we simply need to write h::t for the list. ML will then extract h as the head and t as the tail by matching the pattern against the list L. If L is empty, the pattern will not match, and the following warning will be generated:

```
> val h::t = [1,2,3];
Warning: binding not exhaustive
    h :: t :: ...
val h = 1 : int
val t = [2,3] : int list
```

Pattern matching is more typically used in function definitions and in case expressions. For example, a list append function in ML can be defined as follows:³

```
> fun append ([], L) = L
  | append (h :: t, L) = h :: append (t, L);
val append = fn : 'a list * 'a list -> 'a list
```

This is equivalent to the following definition using a case expression:

```
> fun append (x,y) =
  case x of
    [] => y
  | (h::t) => h :: append (t,y);
```

Pattern matching can be used in virtually all function definitions where a case analysis is called for, and it can eliminate most uses of if expressions. For example, the recursive factorial function defined previously can also be written using pattern matching:

```
fun fact 0 = 1 | fact n = n * fact (n - 1);
```

Here the second pattern—the variable n—matches anything, but its position as the second pattern implies that it must not be zero; if it were, the first pattern (the integer literal 0) would have matched.

Patterns in ML can also contain wildcards, written as the underscore character. Wildcards are patterns that match anything, but whose contents we don't care about. For example, we could define our own version of the hd function as follows:

```
fun hd (h:_) = h;
```

In fact, this definition will generate a warning message (“match nonexhaustive”), since we have not included a definition of what hd is to do in the case of the empty list. A better definition is the following, which is essentially exactly what the predefined hd does:

```
fun hd (h:_) = h | hd [] = raise Empty;
```