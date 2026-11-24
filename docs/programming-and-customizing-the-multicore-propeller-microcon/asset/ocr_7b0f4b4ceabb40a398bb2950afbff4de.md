keep in mind that all the methods except TimerMs are executed by the same cog that's executing the Test Timestamp Object's methods. In other words, the same cog that's executing the repeat loop in the Test Timestamp object makes a call to time. GetTime, executes the code in the Timestamp Object's GetTime method and returns. Meanwhile, the Timestamp Object's TimerMs method is executed by a different cog. The Timestamp Object's GetTime and SetTimer methods both use the memory access approach shown in Fig. 3-4, and they rely on the TimerMs method executed by another cog to keep the m, s, and ms variables updated with the current time.

```
" Timestamp Object.spin
" Supplies minutes, seconds, milliseconds timestamp upon request.
```

# VARR

+   long stack[40]       ' Ample stack for prototyping
+   long t, dt, m, s, ms ' Timekeeping variables
+   long semID, cog      ' Semaphore ID and cog variables

# PUB Start(minutes, seconds, milliseconds) : success

+   ({Start timekeeping in a new cog.
+   Parameters:
+     minutes - starting minutes count
+     seconds - starting seconds count
+     milliseconds - starting milliseconds count
+   Returns : 0 if failed to start or nonzero if it succeeded})

```
longmove(@m, @minutes, 3)   ' Copy local -> global variables
' If checked out lock and launched new cog, return nonzero, else
' return zero.
if not semID := locknew     ' If checked out a lock
  Stop                      ' Stop if already running
  ' Launch process into new cog and return nonzero if successful
  success := (cog := cognew(TimerMs, @stack) + 1)
```

# PUB Stop

```
' Stop timekeeping.
if cog                      ' If cog is not zero
  lockret(semID)            '
  cogstop(cog - 1)          ' Stop cog & set cog to zero
```

# PUB SetTimer(minutes, seconds, milliseconds)

+   ({Set the timer.
+   Parameters:
+     minutes - minutes count
+     seconds - seconds count
+     milliseconds - milliseconds count})