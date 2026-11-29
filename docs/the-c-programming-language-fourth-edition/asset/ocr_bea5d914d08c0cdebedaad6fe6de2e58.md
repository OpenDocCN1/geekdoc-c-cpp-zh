+   Many more mathematical matrix operations

+   Specialized matrices (e.g., diagonal and triangular matrices)

+   Sparse **Matrix** support

+   Support for parallel execution of **Matrix** operations

However valuable those properties are, they go beyond what is needed to present basic programming techniques.

```
ptg10564057
```

To provide this, I use a combination of several language features and programming techniques:

+   Classes (of course)

+   Parameterization with numbers and types

+   Move constructors and assignments (to minimize copying)

+   RAII (relying on constructors and destructors)