a destroyer three, and a submarine two. To check whether a vessel is sunk by an attack, find out whether find out if the ship ocu

```
sunk :: Attack -> Ship -> State -> Bool
sunk (row,column) (positions,earlierHits) Battleship
sunk (row,column) Frigate
sunk (row,column) Submarine
sunk (row,column) Destroyer
```

# 5.2

There are lots of other things to be said. E.g., you should not shout 'hit' as a response to an attack when this is not true (Quality). You should not keep quiet as a response to an attack (Quantity). You should not mumble something incomprehensible as a response to an attack (Mode of Expression). When voicing an attack, you should speak up loud and clear (Mode of Expression). In short, the Gricean maxims tell you to play the game according to the rules, and they also tell you a thing or two about how to interpret the rules.

# 5.3

+   (1) V+(¬p ∨ p) = 1,
+   (2) V+(p ∧ ¬p) = 0,
+   (3) V+(¬(p ∨ ¬p)) = 0
+   (4) V+(¬(p ∧ ¬p)) = 1,
+   (5) V+(p ∨ (q ∧ r)) = 1.

# 5.4

A tautology is a formula that is true for any valuation. If you negate a tautology you get a formula that is false for any valuation. By definition, this is a contradiction. Vice versa the same holds, so any negated contradiction is a tautology.

# 5.5

+   (1) p ∧ ¬q is satisfied by p ↦ 1, q ↦ 0.
+   (2) p ∧ ¬p is not satisfiable.
+   (3) p → ¬p is satisfied by p ↦ 0.

# 5.6