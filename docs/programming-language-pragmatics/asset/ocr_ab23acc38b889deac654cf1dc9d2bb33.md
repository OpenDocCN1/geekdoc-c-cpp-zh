provide more than one option for comparison. Scheme, for example, has three general-purpose equality-testing functions:

```
```scheme
(eq? a b)       ; do a and b refer to the same object?
(eqv? a b)      ; are a and b known to be semantically equivalent?
(equal? a b)    ; do a and b have the same recursive structure?
```
```

Both eq? and eqv? perform a shallow comparison. The former may be faster for certain types in certain implementations; in particular, eqv? is required to detect the equality of values of the same discrete type, stored in different locations; eq? is not. The simpler eqv? behaves as one would expect for Booleans, symbols (names), and pairs (things built by cons), but can have implementation-defined behavior on numbers, characters, and strings:

```
```scheme
(eq? #t #t)     => #t (true)
(eq? 'foo 'foo) => #t
(eq? '(a b) '(a b)) => #f (false); created by separate cons-es
(let ((p '(a b))) => #t; created by the same cone
  (eq? p p))
(eqv? 2 2)      => #t; implementation dependent
(eq? "foo" "foo") => implementation dependent
```
```

In any particular implementation, numeric, character, and string tests will always work the same way: if (eq? 2 2) returns true, then (eqv? 37 37) will return true also. Implementations are free to choose whichever behavior results in the fastest code.

The exact rules that govern the situations in which eqv? is guaranteed to return true or false are quite involved. Among other things, they specify that eqv? should behave as one might expect for numbers, characters, and nonempty strings, and that two objects will never test true for eqv? if there are any circumstances under which they would behave differently. (Conversely, however, eqv? is allowed to return false for certain objects—functions, for example—that would behave identically in all circumstances.)7 The eqv? predicate is “less discriminating” than eq?, in the sense that eqv? will never return false when eq? returns true.

For structures (lists), eq? returns false if its arguments refer to different root cons cells. In many programs this is not the desired behavior. The equal? predicate recursively traverses two lists to see if their internal structure is the same and their leaves are eqv?. The equal? predicate may lead to an infinite loop if the programmer has used the imperative features of Scheme to create a circular list.