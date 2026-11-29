# Commentary

Storage allocation for objects having a variably modified type differs from storage allocation for objects having other types in that it requires internal implementation housekeeping code to be executed, when its definition is encountered during program execution, for it to occur (storage for objects having other types can be reserved at translation time). Similarly, storage deallocation requires housekeeping code to be executed when the lifetime of an object having a variably modified type ends (implementation techniques that have no dependency between execution of an objects definition and the termination of its lifetime discussed elsewhere); storage deallocation for objects having other types does not require any execution time actions.

This constraint, along with an equivalent one for the switch statement, provides a guarantee to implement mentations that if the storage deallocation code is executed, then the storage allocation code will have been previous executed (i.e., there is no way to bypass it in a conforming program). Jumping from outside of the scope of an identifier denoting such an object to inside the scope of that identifier bypasses execution of its definition. Bypassing the definition might be thought to be harmless if the object is never referenced. However, storage for the object has to be deallocated when its lifetime terminates, which is never (implicit reference to the object).

This constraint does not require the identifier to be visible at the jumped to label, only that the label be within the scope of the identifier. Also, there is no constraint prohibiting the block containing the goto statement from containing an object defined to have a variably modified type and the destination of the jump to be outside of that block.

# C90

Support for variably modified types is new in C99.

# C++

Support for variably modified types is new in C99 and they are not specified in the C++ Standard. However, the C++ Standard contains the additional requirement that (the wording in a subsequent example suggests that being visible rather than in scope more accurately reflects the intent):

> > A program that jumps(77) from a point where a local variable with automatic storage duration is not in scope to a point where it is in scope is ill-formed unless the variable has POD type (3.9) and is declared without an initializer (8.5).

A C function that performs a jump into a block that declares an object with an initializer will cause a C++ translator to issue a diagnostic.

```
void f(void)
{
    goto lab;    // strictly conforming
    goto lab;    // ill-formed
    int loc = 1;
lab: ;
}
```

# Semantics

1789 A goto statement causes an unconditional jump to the statement prefixed by the named label in the enclosing function.

# Commentary

Unless prefixed by a label, statements appearing after a goto statement, in the same block, are dead code.

# Other Languages

Some languages (e.g., Pascal) support jumping to statements contained within other functions.