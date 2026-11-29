Forward references: the goto statement (6.8.6.1), the switch statement (6.8.4.2).

# 6.8.2 Compound statement

```
compound-statement:
    { block-item-list_opt }
block-item-list:
    block-item
    block-item-list block-item
block-item:
    declaration
    statement
```

# Commentary

Compound statements are commonly used to group together a sequence of statements that are required to be executed under the same set of conditions. While compound statements also provide a mechanism to limit the scope of declared identifiers and the lifetime of objects, developers do not often make use of this functionality (see Figure 408.1).

# C90

The C90 syntax required that declarations occur before statements and the two not be intermixed.

```
compound-statement:
    { declaration-list_opt statement-list_opt }
declaration-list:
    declaration
    declaration-list declaration
statement-list:
    statement
    statement-list statement
```

# C++

The C++ Standard uses the C90 syntax. However, the interpretation is the same as the C99 syntax because C++ classifies a declaration as a statement.

# Other Languages

Many languages use the keywords begin/end instead of a pair of braces. While Fortran, prior to the 1995 standard, did not provide any syntactic mechanism for grouping statements together in blocks, Subroutines were the only explicit statement grouping construct. Developers used conditional and unconditional jumps to create groups of statements.

Some languages (e.g., Pascal) do not allow declarations to occur within nested blocks.

In some languages (e.g., Ada). So it need not occur after the last statement in a compound statement. But it may need to occur after the compound statement.

+   1. A := B;
+   2. begin C := D end;
+   3. E := F

In C the semicolon is part of the syntax of certain statements. The syntax for compound statement does not include a semicolon.