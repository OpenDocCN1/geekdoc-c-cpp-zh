semantics for Aexp allows us to find the right-hand side of the first assignment statement – we get that s'' ↦ x + i ↦ a 11 (check that this is indeed the case!). So using the axiom [ASSBSS] we then get that

```
⟨x := x + i, s''⟩ → ⟨x ↦ 11⟩
```

and from this we now see that s^(4) = s''[x ↦ 11] = s[i ↦ 6, x ↦ 11]. Using our new knowledge of s^(4), we get from [ASSBSS] and the big-step semantics of Aexp, which tells us that s^(4) ↦ i - 2 ↦ a 4, that

```
⟨i := i - 2, s^(4)⟩ → s^(4)[i ↦ 4]
```

and consequently that s^(3) = s^(4)[i ↦ 4] = s[i ↦ 4, x ↦ 11].

We now look at the transition (4.5); this transition must have been concluded using [WHILE-TRUEBSS] or [WHILE-FALSEBSS]. Here the big-step semantics of Bexp tells us that s^(3) ↦ i ≠ 0 ↦ tt and therefore we know that we must have applied [WHILE-TRUEBSS].

```
⟨x := x + i; i := i - 2, s^(3)⟩ → s^(5)
⟨while i ≠ 0 do (x := x + i; i := i - 2), s^(3)⟩ → s'
⟨while i ≠ 0 do (x := x + i; i := i - 2), s^(3)⟩ → s'
```

So now we must determine how the transitions

```
⟨x := x + i; i := i - 2, s^(3)⟩ → s^(5) (4.6)
```

and

```
⟨while i ≠ 0 do (x := x + i; i := i - 2), s^(5)⟩ → s', (4.7)
```

were concluded. First, we consider (4.6). This transition must have been concluded using [COMPBSS]:

```
⟨x := x + i, s^(3)⟩ → s^(6) (i := i - 2, s^(6)) → s^(5)
⟨x := x + i; i := i - 2, s^(3)⟩ → s^(5)
```

where s^(6) is a new intermediate state to be found. The two premises must both have been concluded using [ASSBSS] and the big-step semantics of Aexp, so we first get that

```
⟨x := x + i, s^(3)⟩ → s^(3)[x ↦ 15],
```

from which we see that s^(6) = s^(3)[x ↦ 15] and next discover that

```
⟨i := i - 2, s^(6)⟩ → s^(6)[i ↦ 2].
```

We get s^(5) = s^(6)[i ↦ 2] = s^(3)[x ↦ 15, i ↦ 2] = s[x ↦ 15, i ↦ 2]. Here we used our knowledge of s^(3).