# # Tips and Common Problems

For best effect assertions should be used in combination with other testing and debugging tools. When combined with an interactive debugger, a back-trace of functions called, and logging and printing of errors and warnings, a programmer can very rapidly diagnose, follow, and reason about problems in even very complex code with many people contributing to it.

+   * For small projects assertions may be all you need, but for production code, assertions should not be your only code tests. It is common to see studios pair heavy use of in-code assertions with an automated "smoke & build" test, or automated fuzz testing.

+   * When an assertion fails it also prints the expression that failed. You can exploit this to add a string of text to the output.

```
assert( name != NULL && "name parameter was NULL" );
```

+   * You can define NDEBUG when compiling to remove all the assert calls from a build, e.g.

```
gcc -DNDEBUG main.c.
```

+   * Don't call any functions, or put any code that changes program state, inside the assertion: e.g. assert( render() ). Release builds often define NDEBUG, which will remove the assertion macros, including any code called inside assert() parentheses!

+   * Code inside an assert expression can also cause a Heisenbug - a bug that goes away when you run a debugger to find it - when NDEBUG is not set.

+   * If you want a special assert() that also works reliably in release builds you can create your own macro that tests an input and calls abort().

+   * I have even heard of studios that leave assertions in shipped code, to force