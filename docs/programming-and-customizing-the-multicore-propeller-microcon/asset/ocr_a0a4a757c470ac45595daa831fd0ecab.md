```
repeat until not lockset(semID)       ' Set lock on time variables
longmove(@m, @minutes, 3)           ' Copy values received
lockclr(semID)                      ' Clear lock on time variables
```

```
PUB GetTime(minAddr)                ' Get current timestamp
({Get the current timestamp.
Parameters:
minAddr   - address of the caller's minutes variable
```

IMPORTANT: Caller must declare long variables in this sequence:
minutes, seconds, milliseconds)

```
repeat until not lockset(semID)     ' Set lock on time variables
longmove(minAddr, @m, 3)            ' Copy times to caller's vars
lockclr(semID)                      ' Clear lock on time variables
```

```
PRI TimerMs
```

```
t := cnt                            ' Current clock counter
dt := clkfreq/1000                  ' Ticks in 1ms
repeat                              ' Infinite loop
  waitcnt(t+=dt)                    ' Wait for the next ms
  repeat until not lockset(semID)   ' Set lock
    ms++                            ' Add 1 to millisecond count
    if ms == 1000                   ' If milliseconds = 1000
      ms := 0                       ' Set milliseconds to 0
      s++                           ' Increment seconds
    if s == 60                      ' If seconds = 60
      s := 0                        ' Set seconds to 0
      m++                           ' Increment minutes
    if m == 60                      ' If minutes = 60
      m := 0                        ' Set minutes to 0
    lockclr(semID)
```

# DEVELOPMENT WITH VIEWPORT

ViewPort has a code view that provides an IDE-style debugger for the top-level object. You can use ViewPort to monitor variable values, set breakpoints, run, pause, and step. You can also use it to modify variable values before continuing from a breakpoint. In addition, ViewPort makes it possible to look at variable behavior graphically with oscilloscope, logic analyzer, spectrum analyzer, and other tools. For analysis of the timekeeping application, the oscilloscope can provide graphical verifications that the timekeeping object functions as intended.

Note: New ViewPort functions and features are on the horizon at the time of this writing. To check for updated versions of code examples from this section that are compatible with the latest version of ViewPort, go to ftp.parallax-chip.