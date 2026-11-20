# The main Function

+   entry point to program is always function called main

+   has return type of int

+   can be declared to take either no arguments or two arguments as follows (although other possibilities may also be supported by implementation):

```
int main();
int main(int argc, char* argv[]);
```

+   two-argument variant allows arbitrary number of C-style strings to be passed to program from environment in which program run

+   argc: number of C-style strings provided to program

+   argv: array of pointers to C-style strings

+   argv[0] is name by which program invoked

+   argv[argc] is guaranteed to be 0 (i.e., null pointer)

+   argv[1], argv[2], ..., argv[argc - 1] typically correspond to command line options