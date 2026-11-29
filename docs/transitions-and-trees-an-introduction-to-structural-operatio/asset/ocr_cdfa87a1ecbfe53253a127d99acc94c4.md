# 5.6 Concurrency

As our final example we shall have a brief look at non-communicating parallelism – as opposed to the kind of channel-based concurrency that is found in e.g. CSP (Hoare, 1988) and CCS (Milner, 1989) and is the focus of Chapter 8. In Bims we introduce the par-statement as follows:

```
S ::= ... | S1 par S2.
```

The intended meaning of S1 par S2 is that S1 and S2 are executed in parallel.

By this we mean that the executions of the two statements are interleaved. This means that the statement

```
x:=1 par (x:=2; x:= x+3)
```

may give us three distinct values of x, namely 1, 4 and 5. If we first execute the statement x:=1, we eventually get that the value of x is 5. If, on the other hand, we execute x:= 2, then x:=1 and finally x:= x+3, we get 4.

# A moment's thought 5.18

How can we get 1 as the final value of x? We can capture this by the small-step transition rules of Table 5.5. The rules [PAR-1sss] and [PAR-2sss] cover the case where the parallel component on the left, S1, makes a step. If the component terminates in one step, it disappears. The rules [PAR-3sss] and [PAR-4sss] are analogous, applying to the component on the right.

# Example 5.19

We can use the rules of Table 5.5 to find the transition sequences

```
<x:= 1 par (x:=2; x:= x+3), s> => (<x:=2; x:= x+3), s[x↦ 1]>
=> (x:= x+3, s[x↦ 2])
=> s[x↦ 5]
```

and

```
<x:= 1 par (x:=2; x:= x+3), s> => (x:= 1 par (x:= x+3), s[x↦ 2])
=> (x:= x+3, s[x↦ 1])
=> s[x↦ 4]
```

and

```
<x:= 1 par (x:=2; x:= x+3), s> => (x:= 1 par (x:= x+3), s[x↦ 2])
=> (x:= 1, s[x↦ 5])
=> s[x↦ 1].
```