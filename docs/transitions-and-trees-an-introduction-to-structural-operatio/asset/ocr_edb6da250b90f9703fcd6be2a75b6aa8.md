Next, we consider (4.7). This transition must have been concluded using [WHILE-TRUE_BSS] or [WHILE-FALSE_BSS]. Here the big-step semantics of **Bexp** tells us that s^(5) |- i != 0 ->_b tt, so again we must be dealing with an application of [WHILE-TRUE_BSS]:

```
<x:= x + i; i:= i-2, s^(5)> -> s^(7)
-----------------------------------------
<while i != 0 do (x:= x + i; i:= i-2), s^(7)> -> s'
<while i != 0 do (x:= x + i; i:= i-2), s^(5)> -> s'
```

This time we have to find derivation trees for the transitions

<x:= x + i; i:= i-2, s^(5)> -> s^(7) (4.8)

and

<while i != 0 do (x:= x + i; i:= i-2), s^(7)> -> s'. (4.9)

As before, we first consider (4.8). In this case, too, we are looking at a transition that must have been concluded using [COMP_BSS]. Here we have that

```
<x:= x+i, s^(5)> -> s^(8)   <i:= i-2, s^(8)> -> s^(7)
---------------------------------------------------
      <x:= x+i; i:= i-2, s^(5)> -> s^(7)
```

where s^(8) is an intermediate state. From [ASS_BSS] and the big-step semantics of **Aexp**, which tells us that s^(5) |- x+i ->_a 17, we see that

<x:= x+i, s^(5)> -> s^(5)[x -> 17]

and from this, since we can now conclude that s |- i-2 ->_a 0, we see that

<i:= i-2, s^(8)> -> s^(8)[i -> 0]

and hence s^(7) = s^(5)[x -> 17, i -> 0]. Now consider the transition (4.9). Since here s^(7) |- i != 0 ->_b ff, the transition (4.9) must have been concluded using [WHILE-FALSE_BSS]. This lets us conclude that

<while i != 0 do (x:= x + i; i:= i-2), s^(7)> -> s^(7).

In other words, s' = s^(7) and therefore s' = s^(5)[x -> 17, i -> 0] = s[x -> 17, i -> 0]. This concludes the construction of the derivation tree and we thus have the transition

<S, s> -> s[x -> 17, i -> 0].

**Problem 4.5** (Important!) Draw the derivation tree that we just constructed. Where do the states appear?