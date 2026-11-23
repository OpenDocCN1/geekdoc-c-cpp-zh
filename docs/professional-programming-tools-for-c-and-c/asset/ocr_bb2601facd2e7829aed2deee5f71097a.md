# # Scan-Build

Scan-build sneakily replaces your compiler with its own stand-in Clang compiler that looks for various problems in your code.

+   - Is part of the LLVM project
+     (https://clang-analyzer.llvm.org/scan-build.html)
+   - It's a Perl script, so on Windows you need to install Perl first.
+   - scan-build takes your regular build command as an argument.

If I build the following program with GCC it doesn't complain.

```
int main() {
    int array[3] = { 10, 11, 12 };
    printf( "array[4] = %i\n", array[4] );
    return 0;
}
```

We can have scan-build comb over it to help find the mistake.

```
$ scan-build gcc main.c
scan-build: Using '/usr/lib/llvm-8/bin/clang' for static analysis
main.c:5:2: warning: 2nd function call argument is an uninitialized value
    printf( "array[4] = %i\n", array[4] );
    ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
1 warning generated.
scan-build: 1 bug found.
scan-build: Run 'scan-view'
```