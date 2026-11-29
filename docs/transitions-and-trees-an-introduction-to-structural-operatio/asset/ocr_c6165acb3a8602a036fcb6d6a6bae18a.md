The third case, where sx < 0, is similar.

# Problem 14.15 Prove the case where sx < 0.

# Problem 14.16 (Important) Show that f2 also satisfies (14.3).

So which state transformation should we choose? f1 or f2? Intuitively while = (x=0) do x:= x-1 corresponds to the following: if we start out in a state where x has a non-negative value, we end up in a state where x has the value 0, whereas if we start in a state where x has a negative value, then the final state is undefined, since the execution of the loop never terminates. So f1 is the best choice for the denotation of while ¬(x=0) do x:= x-1. The other state transformations 'say too much'.

Therefore, while there may in general be more than one transformation that satisfies (14.3), we should always choose the one which is minimal in the sense that it does not provide unnecessary information.

The equation (14.3) can be viewed differently. Let us define a function F : (States → States) → (States → States) defined by

```
F = λf.λs.if (B[[b]]s = tt) then f ∘ S[[s]]s else s.
```

Asking for a solution to (14.3) is tantamount to asking for an f such that f = F(f).

In mathematics, when given a function g : D → D, we call an x such that x = g(x) a fixed point of g. So our denotation of while b do S should be a fixed point of F and it should be a minimal function, where we need a good definition of 'minimal'.

If we can set up reasonable definitions and conditions that will guarantee that F does indeed have such a fixed point, then we can define the semantics of while-loops as such a fixed point.

Setting up the necessary mathematical apparatus for this is the topic of the following chapter.

# 14.5 Further reading

There are some older books whose main focus is denotational semantics. Stoy, who worked with Christopher Strachey at Oxford University, was the first to write a book about the subject (Stoy, 1977). A few years later, Gordon wrote a fairly short text (Gordon, 1979), whose emphasis is on applications and does not describe the mathematical underpinnings. Two more technically oriented accounts were given by Schmidt (1986) and Allison (1987).