# R801: new shall be used only during startup.

Reason: Not predictable.

Exception: Placement-new (with the standard meaning) may be used for memory allocated from stacks.

# R802: delete shall not be used.

Reason: Not predictable; can cause fragmentation.

# R803: dynamic_cast shall not be used.

Reason: Not predictable (assuming common implementation technique).

# R804: The standard library containers, except std::array, shall not be used.

Reason: Not predictable (assuming common implementation technique).

# Critical systems rules

# R900: Increment and decrement operations shall not be used as sub-expressions.

Example:

```
int x = v[++i]; // violation
```

Example:

```
++i;
int x = v[i]; // OK
```

Reason: Such an increment might be overlooked.

# R901: Code should not depend on precedence rules below the level of arithmetic expressions.

Example:

```
x = a*b+c; // OK
```

Example:

```
if (a&b || c<=d) // violation: parenthesize a<b and c<=d.
```

Reason: Confusion about precedence has been repeatedly found in code written by programmers with a weak C/C++ background.

We left gaps in the numbering so that we could add new rules without changing the numbering of existing ones and still have the general classification recognized