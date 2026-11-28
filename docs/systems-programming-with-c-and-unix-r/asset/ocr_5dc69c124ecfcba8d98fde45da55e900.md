# Table 7.1 Shell commands used to alter how a program is run.

| Command/key stroke | Effect |
|---|---|
| CTRL-C | terminate process currently connected to stdin |
| & | run program in background; stdin stream is disconnected |
| CTRL-Z | suspend process currently connected to stdin |
| bg | restart suspended process; stdin still disconnected |
| fg | reconnect suspended/background process to stdin |
| kill # | terminate the given process ID |

connects its stdin stream. To demonstrate these commands, consider the following code:

```
main()
{
while (1);
}
```

This program executes an endless loop. Assuming the code is stored in a file named loop.c, then it can be compiled and executed as follows:

```
ahoover@video> gcc -o loop loop.c
ahoover@video> loop
[]
```

The square brackets represent the cursor, and the fact that the program is running indefinitely. It can now be suspended by pressing CTRL-Z:

```
ahoover@video> loop
[]
[CTRL-Z]
Suspended
ahoover@video>
```

The program is still in the process table, but it has been paused:

```
ahoover@video> ps
PID TTY        TIME CMD
15461 pts/3    00:00:00 tcsh
16904 pts/3    00:00:01 loop
16905 pts/3    00:00:00 ps
ahoover@video>
```