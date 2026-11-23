# # Clang-Tidy

Clang-tidy (https://clang.llvm.org/extra/clang-tidy/) is another very good linter from the LLVM project. It can also be used to check if code style conforms to particular guidelines. It's integrated into some IDEs to provide in-source warnings and errors to lines that it finds break its set of rules.

```
$ clang-tidy my_src/* -- -Imy_include/ -DMY_DEFINES > tidy_output.txt
```

![](bbox=[0.03, 0.35, 0.9, 0.65])

Clang-tidy will find typical linter problems.

+   - Dead code and unused variables that you can remove.
+   - Code where a division by zero is possible.
+   - Insecure strings copies that can be replaced by size-bounded equivalents.
+   - Use of uninitialised arguments to functions.
+   - Logic branches and loops with bad assumptions - "bath paths".
+   - Use of unknown type names (I often write export instead of the correct C keyword extern).