this saves time adding and removing the assembly debugging functionality. The leftmost apostrophes can be removed to comment out the debugging code, or added back to uncomment them. For example, this code is not commented:

```
' {
dbg.start(31, 30, @entry) ' debugger
' }
```

Now, it's commented:

```
' {
' dbg.start(31, 30, @entry) ' debugger
' }
```

Also, an apostrophe following each brace makes it possible to use a couple of find or replace sessions to quickly uncomment and comment the debugger code.

Timestamp Dev (ASM).spin is a test program for an assembly routine that performs the same function as the TimerMs method in Timestamp Object.spin. In fact, the required changes to substitute the assembly routine for the TimerMs method in the Timestamp Object would be minimal. The cognew command would have to be modified to launch the assembly code, and the stack variable array could be removed since assembly language does not require stack space in Main RAM that cogs executing Spin code use for expression calculations, method parameters, return addresses, and return values.

```
" Timestamp Dev (ASM).spin
" Supplies minutes, seconds, milliseconds timestamp upon request.

CON ' Constant declarations
_clkmode = xtall + pll16x ' System clock settings
_xinfreq = 5_000_000

VAR ' Variable declarations
long cog, m, s, ms, dt, semID ' Counting variables

OBJ ' Object declarations
' {
dbg : "PASDebug" '<--- Add for Debugger
' }

PUB TestStart ' TestStart method
m := 10 ' Initialize Spin Vars
s := 59
ms := 999
dt := clkfreq/1000
```