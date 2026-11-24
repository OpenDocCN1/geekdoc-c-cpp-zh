```
A = { true, false, null, nm, ... }      Atoms
X = { self, name, here, x, y, z, ... }  Variables
M = { migrate, m, m, 0, ... }           Message names
U = { u0, u1, ... }                     Universal actor names
L = { s, s0, s1, ... }                  Actor locations
V ::= A | X | D | T | U | L             Values
E ::= ...
      | new B(E,...,E) at (U, L)       Universal actor creation
      | reference U                     Get reference from UAN
```

Figure 9.16 MFS language syntax.

```
E_r ::= ...
      | new B(V,...,V) at (U, L)       Actor creation
      | reference U                     Get reference
R ::= ...
      | new B(V,...,V, R, E,...,E) at (U, L) Actor creation
      | reference R                     Get reference
```

Figure 9.17 MFS redexes and reduction contexts.

sequential computation (labeled [seq]), message sending (labeled [snd]), and end of message processing (labeled [ret]), all of which are not affected by the actor's name and location. We modify two rules: the actor creation (labeled [new]) and the message reception (labeled [rcv]) rules. And we create two new rules: one for actor migration (labeled [mig]), and one for obtaining actor references from universal actor names (labeled [ref]).

The actor creation rule (labeled [new]) specifies universal actor creation with behavior B(v) named n' at location s'. The actor map sigma is updated with a new actor d'. The new actor name, d', and the programmer-given universal actor name, n', must be fresh, i.e., forall d in dom(sigma) U {a} : ((a' != d_a) ^ ((n' = n_m) v sigma(a_d) = epsilon_t down_t @(n_t, s_t)) => n' != n_t)). Anonymous actors use m to denote that they have no name. Furthermore, the location s' must be valid, i.e., s' in L. In the creating actor (the actor in focus), the redex gets replaced by the new actor name, d'.

The actor migration rule (labeled [mig]) specifies actor migration from location s to location s'. It is activated when the actor in focus is ready with behavior B(v) and