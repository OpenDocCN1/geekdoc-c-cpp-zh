![](bbox=[0.3, 0.05, 0.7, 0.25])

Figure 1748.2: Number of case/default labels having s given number of statements following them (statements from any nested switch statements did not contribute to the count). Based on the visible form of the .c files.

# Commentary

The declaration of an identifier having variable modified type can occur in one of the sequence of statements labeled by a case or default, provided it appears within a compound statement that does not contain any other case or default labels associated with that switch statement, or it appear after the last case or default label in the switch statement. In the compound statement case the variably modified type will not be within the scope of any case or default labels (its lifetime terminates at the end of the compound statement).

The wording of the requirement is overly strict in that it prohibits uses that might be considered well behaved. For instance:

```
switch (i){
    case 1:
        int x[n];
        /* ... x ... */
        break;
    case 2: /* Statements that don't access x. */
    }
```

Attempting to create wording to support such edge cases was considered to be a risk (various ambiguities may later be found in it) that was not worth the benefit. Additional rationale for this requirement is discussed elsewhere.

# C90

Support for variably modified types is new in C99.

# C++

Support for variably modified types is new in C99 and is not specified in the C++ Standard.

The C++ Standard contains the additional requirement that (the wording in a subsequent example suggests that be visible rather than in scope is more accurate terminology):

> It is possible to transfer into a block, but not in a way that bypasses declarations with initialization. A program that jumps[77] from a point where a local variable with automatic storage duration is not in scope to a point where it is in scope is ill-formed unless the variable has POD type (3.9) and is declared without an initializer (8.5).