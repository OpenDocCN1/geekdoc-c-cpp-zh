built on top of.

To get file, function name, and line information added to the output, you can run your program with llvm-symbolizer (if you have it installed).

```
ASAN_SYMBOLIZER_PATH=/usr/bin/llvm-symbolizer ./my_program
```

+   - If you do not see line numbers beside error reports, check that you have compiled your program with the debug flag -g.

+   - If llvm-symbolizer is not on your system check that you have installed the main (meta) llvm package in addition to a specific, numbered, version of llvm.