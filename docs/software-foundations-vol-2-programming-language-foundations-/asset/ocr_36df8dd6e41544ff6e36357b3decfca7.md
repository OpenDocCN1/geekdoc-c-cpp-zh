an application.

```
Definition tseq t1 t2 :=
  app (abs "x" Unit t2) t1.
```

# References and Aliasing

It is important to bear in mind the difference between the _reference_ that is bound to some variable `r` and the _cell_ in the store that is pointed to by this reference.

If we make a copy of `r`, for example by binding its value to another variable `s`, what gets copied is only the _reference_, not the contents of the cell itself.

For example, after reducing

```
let r = ref 5 in
let s = r in
s := 82;
(!r)+1
```

the cell referenced by `r` will contain the value 82, while the result of the whole expression will be 83. The references `r` and `s` are said to be _aliases_ for the same cell.

The possibility of aliasing can make programs with references quite tricky to reason about. For example, the expression

```
r := 5; r := !s
```

assigns 5 to `r` and then immediately overwrites it with `s`'s current value; this has exactly the same effect as the single assignment

```
r := !s
```

_unless_ we happen to do it in a context where `r` and `s` are aliases for the same cell!!

# Shared State

Of course, aliasing is also a large part of what makes references useful. In particular, it allows us to set up "implicit communication channels" — shared state — between different parts of a program. For example, suppose we define a reference cell and two functions that manipulate its contents:

```
let c = ref 0 in
let incc = \_:Unit. (c := succ (!c); !c) in
let decc = \_:Unit. (c := pred (!c); !c) in
...
```

Note that, since their argument types are `Unit`, the arguments to the abstractions in the definitions of `incc` and `decc` are not providing any useful information to the bodies of these functions (using the wildcard `_` as the name of the bound variable is a reminder of this). Instead, their purpose of these abstractions is to "slow down" the execution of the function bodies. Since function abstractions are values, the two `let`s are executed simply by binding these functions to the names `incc` and `decc`, rather than by actually incrementing or decrementing `c`. Later, each call to one of these functions results in its body being executed once and performing the