Once your program is loaded, you can use the `run` command to start it:

bash:

```
(gdb) run
```

# Setting Breakpoints

To halt execution at a certain point in your code, you can set breakpoints. This is done using the `break` command, followed by a function name or a line number:

bash:

```
(gdb) break main
```

or

bash:

```
(gdb) break myprogram.c:24
```

# Inspecting Program State

Once a breakpoint is hit, you can inspect the state of your program. For instance, you can use the `print` command to inspect the value of a variable:

bash:

```
(gdb) print myVariable
```

or use the `backtrace` command to see the stack trace:

bash: