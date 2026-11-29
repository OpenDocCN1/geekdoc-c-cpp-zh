![](bbox=[0.19, 0.12, 0.76, 0.35])

# **Figure 10-9. Renode monitor window**

Typing help at the monitor prompt will list the available commands. Typing in help <some command> will provide some help information about that command, for example:

```
start [ s ]
starts the emulation.
Usage:
start - starts the whole emulation
start @path - executes the script and starts the emulation
```

The Renode CLI shell has features such as

+   * Printing a help string for a command when incorrect or incomplete arguments are used.
+   * Basic autocompletion
+     * Pressing the Tab key once completes the current command.
+     * Pressing the Tab key will show all available suggestions.
+   * When providing file arguments, the @ sign represents a path to a file, for example, @/path/to/script.resc.