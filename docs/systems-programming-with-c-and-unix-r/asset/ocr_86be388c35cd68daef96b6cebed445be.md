Using the bg command, the program can be moved to the background with execution resumed:

```
ahoover@video> bg
[1]   loop &
ahoover@video> ps
  PID TTY          TIME CMD
15461 pts/3   00:00:00 tcsh
16904 pts/3   00:00:06 loop
16906 pts/3   00:00:00 ps
ahoover@video>
```

The program can be moved back to the foreground and have its stdin stream reconnected to the keyboard, by issuing the fg command:

```
ahoover@video> fg
loop
[]
[CTRL-C]
ahoover@video>
```

The last command shown, CTRL-C, terminates a program currently running in the foreground. For a program running in the background, it must either be moved to the foreground, or be terminated using the kill command. For example:

```
ahoover@video> loop
[]
CTRL-Z
Suspended
ahoover@video> bg
[1]   loop &
ahoover@video> ps
  PID TTY          TIME CMD
15461 pts/3   00:00:00 tcsh
16974 pts/3   00:00:06 loop
16975 pts/3   00:00:00 ps
ahoover@video> kill 16974
ahoover@video>
[1] + Terminated      loop
ahoover@video> ps
  PID TTY          TIME CMD
15461 pts/3   00:00:00 tcsh
16976 pts/3   00:00:00 ps
ahoover@video>
```