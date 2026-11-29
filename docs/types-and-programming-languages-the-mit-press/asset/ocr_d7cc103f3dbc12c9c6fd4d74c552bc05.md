![](bbox=[0.41, 0.09, 0.73, 0.36])

x in the support graph. This suggests an algorithmic strategy for checking whether x is in vF: enumerate all elements reachable from x via the support function; return failure if an unsupported element occurs in the enumeration; otherwise, succeed. Observe, however, that there can be cycles of reachability between the elements, and the enumeration procedure must take some precautions against falling into an infinite loop. We will pursue this idea for the remainder of this section.

# 21.5.5 DEFINITION: Suppose F is an invertible generating function. Define the boolean-valued function gfp_F (or just gfp) as follows:

```
gfp(X) = if support(X) ↑, then false
       else if support(X) ⊆ X, then true
       else gfp(support(X) ∪ X).
```

Intuitively, gfp starts from X and keeps enriching it using support until either it becomes consistent or else an unsupported element is found. We extend gfp to individual elements by taking gfp(x) = gfp({x}).

21.5.6 EXERCISE [*]: Another observation that can be made from Figure 21-2 is that an element x of vF is not a member of μF if x participates in a cycle in the support graph (or if there is a path from x to an element that participates in a cycle). Is the converse also true—that is, if x is a member of vF but not μF, is it necessarily the case that x leads to a cycle?

The remainder of the section is devoted to proving the correctness and termination of gfp. (First-time readers may want to skip this material and