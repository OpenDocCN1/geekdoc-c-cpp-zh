# Carries-A-Dependency Relationships

+   For two operations A and B performed in the same thread, A is said to carry a dependency to B if the result of A is used as an operand for B (ignoring some special cases).

+   Example: In the code below, statement A carries a dependency to statement B but not statement C.

```
x = 42;    // A
y = x + 1; // B
z = 0;     // C
```

+   Note that “carries a dependency to” is a subset of “is sequenced before” (i.e., the former implies the latter).

+   The carries-a-dependency-to relationship is transitive (i.e., if A carries a dependency to B and B carries a dependency to C then A carries a dependency to C).

+   Example: In the code below, statement A carries a dependency to statement B; and B carries a dependency to statement C. Therefore, transitively, A carries a dependency to C.

```
x = 42;    // A
y = x + 1; // B
z = 2 * y; // C
```