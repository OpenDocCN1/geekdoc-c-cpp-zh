# # Using Core Dumps and JIT Debugging

The down-side to the above method of getting a backtrace is that you need to successfully crash the program again.

With Visual Studio you can enable JIT (Just In Time) Debugging in the project properties settings. When the program crashes it will pop up a dialogue asking if you'd like to jump to a debugger. This takes you to the line that crashed, where you'd have a stack trace and can inspect the variables at the time of the crash. That should give you enough detail to find most crashing bugs.

On Linux and macOS you can enable core dumps in the terminal. When a program crashes it will then write a file containing all the program data at the time of the crash. By default the size limit for crash dumps is set to 0. To find the current limit enter `ulimit -c`. Set this to `unlimited` to enable core dumps.

```
ulimit -c unlimited
```

These can be very large files. You'll need to clean them up or disable core dump writing when you're no longer testing programs.

```
$ ./my_program
Segmentation fault: 11 (core dumped)
```

On macOS these files are written into /cores/, and you can start a GDB or LLDB session with your core dump. My core dump was called /cores/core.4287. Once in the debugger you can get a backtrace. It will also tell you the signal fired when the program crashed.

```
$ lldb ./my_program -c /cores/core.4287
```