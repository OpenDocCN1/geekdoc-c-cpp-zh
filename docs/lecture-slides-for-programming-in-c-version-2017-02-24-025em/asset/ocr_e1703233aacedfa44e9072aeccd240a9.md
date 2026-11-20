+   * translation unit: basic unit of compilation in C++ (i.e., single source code file plus all of its directly and indirectly included header files)

+   * extern keyword used to declare object/function in separate translation unit

+   * example:

```
extern int evil_global_variable;
// declaration only
// actual definition in another file
```