For instance the command

```
(x:= 1) par atomic (x:=2; x:= x+3) end
```

can now only give rise to either 1 or 5 as the final value of x. Provide the atomic-statement with a small-step semantics without invoking the big-step semantics of Bims and without referring to the transitive closure =>* in your new rules. Hint: Try to capture a definition of =>* in your new rules.

Of course our understanding of parallel computation as mere interleaving has its limitations, since it simply states that we reduce parallel computation to nondeterminism. If we had both par and or in Bims, we would have that

```
x:= 1 par (x:=2; x:= x+3) ~_sss
```

+   - (x:=1;x:=2;x:=x+3)
+   - or (x:=2;x:=1;x:=x+3)
+   - or (x:=2;x:=x+3;x:=1).

Note, however, that we cannot always explain away parallel compositions in this way. To see this, consider e.g. the command

```
(while b1 do S1) par (while b2 do S2).
```

# **A moment's thought 5.21**

Use the ideas hinted at above to try to find a statement with or-constructs but no par-constructs that is semantically equivalent to

```
(while (0 = 0) do x := x + 4) par (while (17 = 17) do y := y + 3).
```

What do you observe?

# **Problem 5.22**

Suggest an alternative small-step semantics of the par-statement that will allow parallel components to make simultaneous steps. Discuss how updates of shared variables should be dealt with.