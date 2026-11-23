# ldd (Linux)

To get a list of all of the dependencies of your binary, and their dependencies, you can run ldd. It's more helpful to split the output by direct dependencies, and dependencies of dependencies. You can also find this information, and more details, with readelf or objdump.

```
ldd -v ./my_program
readelf -d ./my_program
objdump -x ./my_program
```

You will find the direct dependencies of your program under the first sections of each command's output.

```
anton: ~/projects/books/ctest/book/Testing/ldd_so> ldd ./my_program
linux-vdso.so.1 (0x00007ffd7f99e000)
libsecond.so => not found
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f1fc47b8e000)
/lib64/ld-linux-x86-64.so.2 (0x00007f71c481d000)
```

Figure 12.4. ldd reports that my_program directly depends on a local library (that it can't find) called libsecond.so.

To have your binary look for shared object libraries in a local subdirectory, rather than a system directory, you can:

+   1. Create a build script that sets the LD_RUN_PATH environment variable before compiling.

```
export LD_RUN_PATH=\${ORIGIN}/my_libs/
gcc -o my_program main.c -lmyilib -Lmy_libs/
```

The \${ORIGIN} part means "relative to the location of the binary". Otherwise it will look for my_libs/ relative to your current working directory, which isn't as useful.

+   2. Or create a run script that users will run instead of your binary. This will