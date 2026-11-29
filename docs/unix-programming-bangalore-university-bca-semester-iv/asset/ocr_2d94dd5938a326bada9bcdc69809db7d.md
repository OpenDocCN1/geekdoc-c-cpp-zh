Termination of a process prematurely is called killing. Killing a foreground process is straightforward. This is done by using either the DEL key or the BREAK key. However, to kill a background process the kill command is used as shown in example1.

More than one process can be terminated using a single kill command as shown in example2.

```
Example 2: $kill 344 334 566 #here 344, 334, 566 are process id's.
```

A kill command, when invoked, sends a termination signal to the process being killed. When used without any option, it sends 15 as its default signal number. This signal number is 15 is known as the software termination signal and is ignored by many processes. For example, the shell process sh, ignores signal 15, i.e., signal 15 does not guarantee the killing of all processes. At such times, one can use signal number 9, the sure kill signal, to terminate a process forcibly as shown in the following example3.

```
Example 3: $kill -9 444 # 444 is the id number of the process
```

All the processes of a user (except his login shell) can be terminated by using a 0(zero) as the argument of the kill command as shown in the following example4.

```
Example 4: $kill 0 #kill all the processes except the login shell
```

However using 9 as option and 0(zero) as the argument, all processes including the shell can be killed as shown in the following example 5.

```
Example 5: $kill -9 -0 #kills all processes including the login shell.
```

There are processes which cannot be killed even by the sure kill signal. For example, the system processes like sched or vhand cannot be killed using the sure kill signal. Because, if these processes get killed the entire Unix OS would collapse.

Another important point, you can kill only your processes and not those fired by other users. Only Superuser can kill any of the user's processes easily.

> Note: If your terminal has hung, then to kill a process in your terminal login once again through another terminal (yes a user can login from several terminals simultaneously). Then run the who command and tty command to figure out the number of the terminal which has hung. Next use the command ps -t ttynumber to find out the PID number and the sure kill signal terminate the sh process. Next moment, the hung terminal would spring back and would once again show the login prompt.

# CHANGING PROCESS PRIORITIES

The priority of a process is decided by a number associated with it. This number is called 'nice' value of the process. Higher the nice value of a process lower is its