common prefix of every two outputs it is going to have to merge, and then makes the necessary merges.

The first thing we need to be able to check is if two state outputs are identical (or one is \(\perp\)). Formally, we can use Algorithm OSTIA-OUTPUTS (18.3) for this.

# **Algorithm 18.3: OSTIA-OUTPUTS.**

```
Input: \(w, w' \in \widehat{\mathbf{f}}^*\)
Output: a string
if \(w = \perp\) then return \(w'\)
else if \(w' = \perp\) then return \(w\)
else if \(w = w'\) then return \(w\)
else return fail
```

# 18.3.1 Pushing back

Yet sometimes, we might miss some possible merges because of the onward process. The idea is then that if we can have another symmetrical process (called *pushing back*) that will somehow differ the outputs, a merge may still be feasible.

We first describe the idea using the simple example represented in Figure 18.7.

Typically \(\perp\) just absorbs any pushed-back suffix. This corresponds to running Algorithm OSTIA-PUSHBACK (18.4).

Let us explain a little about Algorithm OSTIA-PUSHBACK. It takes as inputs two transitions both labelled by the same symbol \(a\) (one starting in state \(q_1\) and the other in state \(q_2\)) and returns a transducer equivalent to the initial one in which the output has been unified. This is done by *pushing back* whatever uncommon suffixes the algorithm finds. There are cases where, due to loops, the result is that we don't have \(\tau_1(q_1, a) = \tau_2(q_2, a)\).

![](bbox=[0.1, 0.68, 0.9, 0.8])

(a) Before pushing back, \(q_1\) and \(q_2\) can't be merged.

(b) After pushing back on \((q_2, ., 0, q_4)\), String 0 has been pushed back, \(q_1\) and \(q_2\) can now be merged.