# global variable

Global variables, also known as external variables and as global external variables, refer to variables that are common across programs and which programs may access without the variable being passed as an argument.

The variables you create interactively are global variables. Even so, programs cannot access those variables without engaging in another step, and global variables can be created without your creating them interactively.

To access (and create if necessary) global external variables, you declare the variable in the body of your program:

```
function myfunction(...)
{
    external real scalar globalvar
    ...
}
```

See Linking to external globals in [M-2] declarations.

There are other ways of creating and accessing global variables, but the declaration method is recommended. The alternatives are crexternal(). findexternal(), and rnexternal() is documented in [M-5] findexternal() and valofexternal() documented in [M-5] valofexternal().

# hashing, hash functions, and hash tables

Hashing refers to a technique for quickly finding information corresponding to an identifier. The identifier might be a name, a Social Security number, fingerprints, or anything else on which the information is said to be indexed. The hash function returns a many-to-one mapping of identifiers onto a dense subrange of the integers. Those integers, called hashes, are then used to index a hash table. The selected element of the hash table specifies a list containing identifiers and information. The list is then searched for the particular identifier desired. The advantage is that rather than searching a single large list, one need only search one of K smaller lists. For this to be fast, the hash function must be quick to compute and produce roughly equal frequencies of hashes over the range of identifiers likely to be observed.

# Hermitian matrix

Matrix A is Hermitian if it is equal to its conjugate transpose; A = A'; see transpose. This means that each off-diagonal element aij must equal the conjugate of aji, and that the diagonal elements must be real. The following matrix is Hermitian:

![](bbox=[0.4, 0.77, 0.6, 0.82])

The definition A = A' is the same as the definition for a symmetric matrix, although usually the word symmetric is reserved for real matrices and Hermitian for complex matrices. In this manual, we use the word symmetric for both; see symmetric matrices.