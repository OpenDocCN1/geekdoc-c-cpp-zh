bash:

```
sudo pacman -S gdb
```

# Compiling Programs for Debugging with GDB

When compiling your program for debugging with GDB, it's essential to include the `-g` flag. This flag instructs the compiler to include debugging information within the executable, which GDB can use to provide better information during debugging.

For instance, if you're using the gcc compiler to compile a program written in C, you would use:

bash:

```
gcc -g -o myprogram myprogram.c
```

# Using GDB

To start GDB, you can type `gdb` in your terminal. To open a program within GDB, you can use the `file` command followed by the executable name:

bash:

```
gdb
(gdb) file myprogram
```

Alternatively, you can start GDB with your program as an argument:

bash:

```
gdb myprogram
```