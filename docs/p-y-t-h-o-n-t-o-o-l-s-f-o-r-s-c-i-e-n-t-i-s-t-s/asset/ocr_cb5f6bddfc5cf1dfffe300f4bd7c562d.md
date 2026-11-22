# Table 3-2: Common Line Magic Commands

| Command | Description |
| :--- | :--- |
| %cd | Change the current working directory |
| %cls (or %clear) | Clear the screen |
| %conda | Run the conda package manager within the current kernel |
| %load | Load code into current frontend |
| %lsmagic | List the currently available magic functions (ESC to exit) |
| %matplotlib qt | Display Matplotlib plots in interactive Qt window versus inline |
| %pprint | Toggle pretty printing on/off |
| %precision | Set floating-point precision for pretty printing |
| %pwd | Return the current working directory path |
| %quickref | Display reference material for magic functions (ESC to exit) |
| %reset | Remove all variables from the session memory |
| %timeit | Time the execution of a Python statement or expression |
| %*MAGIC*? | Adding a "?" behind a magic command displays its docstring |

# Multiline Editing

Multiline editing is a useful feature that's not available in terminals but is supported by Qt console. It lets you enter multiple lines without executing them by using CTRL-ENTER in place of ENTER.

> **NOTE** This book uses Windows conventions. macOS users should substitute the COMMAND key for CONTROL, and the OPTION key for ALT when using keyboard shortcuts.

If you look closely at the code in Figure 3-1, you'll notice that Line 4 looks odd. The second line is not numbered; instead, it's three dots precede it:

```
In [4]: chart = sns.FacetGrid(tips, row='day', ...
    ...: chart.map(sns.kdeplot, 'tip');
```

Because I pressed CTRL-ENTER after typing Line 4, the line didn't execute. As a result, I was able to fully define the chart before drawing it. Had I entered and executed each of these lines independently, I would've gotten the unacceptable results shown in Figure 3-7.