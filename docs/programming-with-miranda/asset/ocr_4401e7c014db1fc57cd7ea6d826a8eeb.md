By contrast, it is not possible to substitute accumulate for reduce in the divall example, nor reduce for accumulate in the following definition of myreverse:

```
myreverse = accumulate (swap ()) []
```

Note that the above user-defined version is directly equivalent to the definition of the built-in function reverse, as presented in Section 28 of the Miranda on-line manual:

```
reverse = foldl (converse ()) []
```

# Comparing reduce and accumulate

The reason why reduce cannot be substituted for accumulate in the above definition of reverse is best illustrated through a diagrammatic comparison of the two functions. The following example compares the distribution of the infix + operator across the list [1,2,3], with a default value of 0. If the reduce function is used then this may be considered diagrammatically as placing the default value at the right-hand end of the list and bracketing the expression from the right (hence the alternative name foldr):

```
1 : 2 : 3 : []
↓   ↓   ↓
1 + (2 + (3 + 0))
```

By contrast, if the accumulate function is used then this may be considered diagrammatically as placing the default value at the left-hand end and bracketing the expression from the left (hence the alternative name foldl):

```
1 : 2 : 3 : []
↓   ↓   ↓
((0 + 1) + 2) + 3
```

Of course, reduce and accumulate are defined to take curried, prefix functions rather than infix operators and so the actual diagrams would be slightly more complex. For example, (reduce (+) 0 [1,2,3]) would produce ((+) 1 ((+) 2 ((+) 3 0))) and (accumulate (+) 0 [1,2,3]) would produce ((+) ((+) ((+) 0 1) 2) 3). However, the above two diagrams provide a better visual mnemonic.

In general, it is only safe to substitute one of the fold functions with the other if the function ff is associative and also commutative (at least with its identity). As explained in Chapter 1, an infix operator ⊕ is associative if the following holds for all possible values of x, y and z:

```
x ⊕ (y ⊕ z) = (x ⊕ y) ⊕ z
```