![](bbox=[0.305, 0.055, 0.745, 0.255])

Figure 1710.1: Number of function definitions containing a given number of compound-statements. Based on the translated form of this book's benchmark programs.

ordinary identifiers with block scope, are evaluated and the values are stored in the objects (including storing an indeterminate value in objects without an initializer) each time the declaration is reached in the order of execution, as if it were a statement, and within each declaration in the order that declarators appear.

# Commentary

Both declarations and compound literals can create objects having automatic storage duration and an initializer. Storage for objects that have automatic storage duration, and non-VLA type, will have been created at the start of their lifetime (when the block that declares them has been entered). As well as performing initialization, the evaluation of a declaration for an object having a variable length array type also allocates storage for it.

The indeterminate value stored in an object is a conceptual value in the sense that no pattern of bits need be stored in the object by an implementation (because no predictable behavior is required to occur, should this value be accessed).

In one particular case, overlapping initializers, the evaluation of the initializers need not occur as if they were a sequence of assignment statements.

# C90

Support for variable length array types is new in C99.

# C++

Support for variable length array types is new in C99 and they are not specified in the C++ Standard.

# Other Languages

This initialization behavior is found in the majority of programming languages (although many do not support the mixing of statements declarations).

# Common Implementations

The indeterminate value stored in an object may be affected by the initialization of other objects defined in the same block. For instance, if a several objects are initialized to the same value it may be more efficient to initialize a block of storage, which may include space allocated to uninitialized objects, using a loop rather than individual stores.

# Coding Guidelines

The evaluation of variable length array declarators can generate side effects. However, because the expression appearing between [ and ] is not a full expression there is no sequence point after its evaluation (there is a sequence point at the end of the full declarator that contains it). For this reason the guideline given for the evaluation of full expressions is not applicable here. However, until the use of variable length arrays becomes more common and the ordering of side effects in their evaluation becomes an issue worth addressing a guideline recommendation is not cost effective.