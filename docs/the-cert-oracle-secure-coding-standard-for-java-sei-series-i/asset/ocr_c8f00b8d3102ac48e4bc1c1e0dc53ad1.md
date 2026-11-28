# Risk Assessment Summary

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| OBJ00-J | medium | likely | medium | P12 | L1 |
| OBJ01-J | medium | likely | medium | P12 | L1 |
| OBJ02-J | medium | probable | high | P4 | L3 |
| OBJ03-J | low | probable | medium | P4 | L3 |
| OBJ04-J | low | likely | medium | P6 | L2 |
| OBJ05-J | high | probable | medium | P12 | L1 |
| OBJ06-J | medium | probable | high | P4 | L3 |
| OBJ07-J | medium | probable | medium | P8 | L2 |
| OBJ08-J | medium | probable | medium | P8 | L2 |
| OBJ09-J | high | unlikely | low | P9 | L2 |
| OBJ10-J | medium | probable | medium | P8 | L2 |
| OBJ11-J | high | probable | medium | P12 | L1 |

# OBJ00-J. Limit extensibility of classes and methods with invariants to trusted subclasses only

Many methods offer invariants, which can be any or all of the guarantees made about what the method can do, requirements about the required state of the object when the method is invoked, or guarantees about the state of the object when the method completes. For instance, the % operator, which computes the remainder of a number, provides the invariant that

```
0 <= abs(a % b) < abs(b), for all integers a, b where b != 0
```

Many classes also offer invariants, which are guarantees made about the state of their objects' fields upon the completion of any of their methods. For instance, classes whose member fields may not be modified once they have assumed a value are called immutable classes. An important consequence of immutability is that the invariants of instances of these classes are preserved throughout their lifetimes.

A fundamental principle of object-oriented design is that a subclass that extends a superclass must preserve the invariants provided by the superclass. Unfortunately, design