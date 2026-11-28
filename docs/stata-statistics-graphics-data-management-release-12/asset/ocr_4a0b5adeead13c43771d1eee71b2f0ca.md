# [M-5] stata() — Execute Stata command

# Syntax

```
void    stata(cmd)
void    stata(cmd, nooutput)
void    stata(cmd, nooutput, nomacroexpand)

real scalar   _stata(cmd)
real scalar   _stata(cmd, nooutput)
real scalar   _stata(cmd, nooutput, nomacroexpand)

where
    cmd:              string scalar
    nooutput:         real scalar
    nomacroexpand:    real scalar
```

# Description

stata(cmd) executes the Stata command contained in the string scalar cmd. Output from the command appears at the terminal, and any macros contained in cmd are expanded.

stata(cmd, nooutput) does the same thing, but if nooutput != 0, output produced by the execution is not displayed. stata(cmd, 0) is equivalent to stata(cmd).

stata(cmd, nooutput, nomacroexpand) does the same thing, but before execution, suppresses expansion of any macros contained in cmd if nomacroexpand != 0. stata(cmd, 0, 0) is equivalent to stata(cmd).

_stata() repeats the syntaxes of stata(). The difference is that, whereas stata() aborts with error if the execution results in a nonzero return code, _stata() returns the resulting return code.

# Remarks

The command you execute may invoke a process that causes another instance of Mata to be invoked. For instance, Stata program A calls Mata function m1(), which executes stata() to invoke Stata program B, which in turn calls Mata function m2(), which ....

stata(cmd) and _stata(cmd) execute cmd at the current run level. This means that any local macros refer to local macros in the caller's space. Consider the following: