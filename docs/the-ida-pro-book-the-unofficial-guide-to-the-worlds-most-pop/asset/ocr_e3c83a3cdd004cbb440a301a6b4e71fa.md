into the buffer until you can control various variables within the function’s
stack frame, including the function’s saved return address. IDA’s default stack
frame displays can answer all of these questions if you are willing to do a little
math. The distance between any two variables in the stack can be computed
by subtracting the stack offsets of the two variables. The following stack frame
includes a buffer that can be overflowed when input to the corresponding
function is carefully controlled:

```
-0000009C result        dd ?
-00000098 buffer_132    db 132 dup(?)
-00000014 p_buf         dd ?                  ; this can be overflowed
-00000010 num_bytes     dd ?                  ; pointer into buffer_132
-0000000C total_read    dd ?                  ; bytes read per loop

-00000008              db ? ; undefined
-00000007              db ? ; undefined
-00000006              db ? ; undefined
-00000005              db ? ; undefined
-00000004              db ? ; undefined
-00000003              db ? ; undefined
-00000002              db ? ; undefined
-00000001              db ? ; undefined
+00000000 s             db 4 dup(?)
+00000004 r             db 4 dup(?)           ; save return address
+00000008 filedes       dd ?                  ; socket descriptor
```

The distance from the beginning of the vulnerable buffer (buffer_132)
to the saved return address is 156 bytes (4 - -98h, or 4 - -152). You can also
see that after 132 bytes (-14h - -98h), the contents of p_buf will start to get
overwritten, which may or may not cause problems. You must clearly under-
stand the effect of overwriting variables that lie beyond the end of the buffer
in order to prevent the target application from crashing before the exploit
can be triggered. In this example, filedes (a socket descriptor) might be
another problematic variable. If the vulnerable function expects to use the
socket descriptor after you have finished overflowing the buffer, then you
need to take care that any overwriting of filedes will not cause the function
to error out unexpectedly. One strategy for dealing with variables that will be
overwritten is to write values into these variables that make sense to the pro-
gram so that the program continues to function normally until your exploit
is triggered.

For a slightly more readable breakdown of a stack frame, we can modify
the stack buffer-scanning code from Listing 22-3 to enumerate all members
of a stack frame, compute their apparent size, and display the distance from
each member to the saved return address. Listing 22-4 shows the resulting
script.

```
func = ScreenEA()  #process function at cursor location
frame = GetFrame(func)
if frame != -1:
    Message("Enumerating stack for %s\n" % GetFunctionName(func))
    eip_loc = GetFrameVarSize(func) + GetFrameRgsSize(func)
```